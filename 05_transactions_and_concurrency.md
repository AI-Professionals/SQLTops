# PART 5 — Transactions & Concurrency

> Prerequisite: Parts 1–4 (basic SQL, data modification, constraints).
> This Part answers: what happens when two users (or two services) touch the same data at the same time — and how the database keeps the result sane.

---

## 1. What You Will Learn

- ACID and why transactions exist.
- `BEGIN`, `COMMIT`, `ROLLBACK`, savepoints.
- Concurrency problems: lost updates, dirty/non-repeatable/phantom reads.
- Isolation levels and what each one guarantees.
- MVCC (the engine that makes PostgreSQL's concurrency work) and locking.
- Deadlocks: how they happen, how they're detected, how to prevent them.
- Optimistic vs pessimistic concurrency control.

After this Part you can reason about "who wins when two transactions race" — the question behind most production data-loss bugs.

---

## 2. Why This Matters in the Real World

Two customers buy the last item in stock at the same moment. Two API calls update the same profile. A money transfer moves funds between accounts. A report runs while a nightly batch updates rows.

Without concurrency control you get: oversold inventory, lost profile edits, double-charged cards, and reports that don't add up. The database's answer is the **transaction**: a group of operations that either all happen or none do — plus rules about what concurrent transactions can see of each other.

---

## 3. Mental Model

```text
Transaction T1                    Transaction T2
     |                                  |
 BEGIN                                BEGIN
     |                                  |
 UPDATE stock SET stock = stock - 1     SELECT stock   -- sees what?
     |                                  |
 UPDATE orders SET status='paid'        ...
     |                                  |
 COMMIT  (make it permanent)            COMMIT
```

The database must decide, for every concurrent read/write:

```text
Can T2 see T1's uncommitted change?     → isolation
What if both write the same row?        → locking / last-writer policy
What if T1 crashes mid-way?             → rollback (atomicity)
What if the server dies after COMMIT?   → durability (WAL)
```

---

## 4. Concepts

### 4.1 ACID

| Letter | Meaning | The guarantee, in plain words |
|---|---|---|
| **A**tomicity | All-or-nothing | A transaction is indivisible: every statement applies, or none do |
| **C**onsistency | Rules hold | Constraints (FK, CHECK, UNIQUE) hold before and after |
| **I**solation | Concurrent invisibility | Concurrent transactions behave as if run one after another (per isolation level) |
| **D**urability | Survives crashes | Committed data survives power loss (via the write-ahead log) |

**Consistency note:** "C" is really *the application's* job — the database enforces declared constraints; the app must ensure business invariants (e.g., "stock never negative") via CHECKs and correct transactions.

### 4.2 BEGIN, COMMIT, ROLLBACK

```sql
BEGIN;

UPDATE products SET stock = stock - 1 WHERE product_id = 1;

INSERT INTO order_items (order_id, product_id, quantity, unit_price)
VALUES (105, 1, 1, 999.00);

COMMIT;    -- all of it becomes permanent, atomically
```

If anything fails or the app decides to abort:

```sql
ROLLBACK;  -- none of it happened
```

**Key facts:**

- `COMMIT` makes the whole transaction visible to others at once — no partial states.
- `ROLLBACK` undoes everything (uncommitted work is discarded; the data files are untouched).
- A crash mid-transaction rolls back automatically — atomicity is *guaranteed*, not best-effort.
- Multi-statement changes that must be all-or-nothing **must** be in one transaction. This is the #1 correctness bug in app code: "I'll just run three separate queries".

#### Savepoints

Partial rollback:

```sql
BEGIN;
INSERT INTO orders (...) VALUES (...) RETURNING order_id;  -- oops, wrong values

SAVEPOINT before_correction;
UPDATE orders SET total_amount = 99999 WHERE ...;
ROLLBACK TO SAVEPOINT before_correction;   -- undo only the update

COMMIT;  -- the insert survives
```

Use savepoints for batch jobs that should keep good rows when one row fails — instead of aborting the entire batch.

### 4.3 Concurrency Problems

Four classic anomalies — every isolation level is defined by which of these it allows.

| Anomaly | What happens | Real-world example |
|---|---|---|
| **Lost update** | Two transactions read the same value, both modify it, last write silently wins | Two support agents both decrement stock: 10 − 1 − 1 = 9, not 8 |
| **Dirty read** | Reading another transaction's *uncommitted* change | T1 adds a row, T2 counts it, T1 rolls back — the count was fiction |
| **Non-repeatable read** | Same row read twice in one transaction gives different values (another committed in between) | T1 reads balance 100, T2 commits 50, T1 re-reads → 50 |
| **Phantom read** | The *set* of matching rows changes between reads (rows inserted/deleted) | T1 counts orders twice; T2 inserts an order in between → different counts |

### 4.4 Isolation Levels

SQL standard defines four. In practice two matter:

| Level | Dirty read | Non-repeatable | Phantom | Standard |
|---|---|---|---|---|
| Read Uncommitted | possible | possible | possible | never use |
| Read Committed | no | possible | possible | **PostgreSQL default** |
| Repeatable Read | no | no | possible (but PG blocks it — see below) | **MySQL default** |
| Serializable | no | no | no | strongest, most expensive |

- **Read Committed (PostgreSQL default):** each statement sees a fresh snapshot; the transaction sees commits from *other* transactions only after they commit, and each statement re-snapshots. Two SELECTs in the same transaction can return different results.
- **Repeatable Read (MySQL default; PG's RR is stricter):** one snapshot for the *whole transaction* — repeated reads are stable. In PostgreSQL, Repeatable Read *also* prevents phantoms (snapshot-based); in MySQL it uses locks and can still allow some anomalies (and is what makes `SELECT ... FOR UPDATE` behave like serializable under some engines).
- **Serializable:** transactions run as if strictly one after another. PostgreSQL implements it with predicate locks and may abort a transaction with `could not serialize access due to concurrent update` — the app must retry.

```sql
-- Set the level for the current transaction:
BEGIN ISOLATION LEVEL REPEATABLE READ;
```

**The mental model that matters:** PostgreSQL's MVCC means *readers never block writers and writers never block readers*. The cost is that two *writers* of the same row conflict, and you get `ERROR: could not serialize access due to concurrent update` under REPEATABLE READ/SERIALIZABLE.

### 4.5 MVCC (Multi-Version Concurrency Control)

#### What Is It?

Instead of locking rows for reading, each write creates a **new version** of the row; readers see the version that matches their snapshot.

```text
Row 42 versions (time →)
  v1 (Alice, $100)  -- committed, visible to snapshots before t3
  v2 (Alice, $90)   -- written by T1, committed at t3
  v3 (Alice, $80)   -- written by T2, uncommitted — visible only to T2
```

A reader whose snapshot is at t2 sees v1. T2's own writes are visible to T2. Nobody blocks anybody.

#### Why does it exist?

Read-heavy systems (most systems) would collapse if every read required exclusive locks. MVCC is the engineering answer: readers get consistency (a stable snapshot) *and* concurrency.

#### How it works (PostgreSQL)

- Each row version carries `xmin`/`xmax` (creating/deleting transaction IDs); visibility = "is that transaction committed before my snapshot?".
- Updates are really `insert new version + mark old version dead`.
- Dead versions accumulate → **bloat** → reclaimed by `VACUUM` (Part 7). High write rates need vacuum to keep up, or the table grows unboundedly.
- `txid_current()` / `pg_current_snapshot()` are the debugging tools.

#### Trade-offs

- Storage: old versions cost space until vacuumed (bloat).
- Write amplification: an UPDATE touches the table, indexes, and the WAL.
- Long-running transactions pin old versions and can block vacuum → bloat explosion. **A transaction left open for hours is a production incident waiting to happen.**

### 4.6 Locks

#### What Is It?

The mechanism that serializes conflicting operations. Row-level locks in PostgreSQL:

| Lock | Taken by | Blocks |
|---|---|---|
| `FOR SHARE` | `SELECT ... FOR SHARE` | writers |
| `FOR UPDATE` | `SELECT ... FOR UPDATE`, UPDATE/DELETE | writers (and FOR SHARE) |
| `FOR NO KEY UPDATE` | UPDATE that doesn't change key columns | fewer things blocked (advisory) |

Row locks are held until the transaction **commits or rolls back** — not until the statement ends.

#### The classic read-modify-write race

```sql
-- Two transactions, both do:
SELECT stock FROM products WHERE product_id = 1;   -- both read 10
UPDATE products SET stock = 9 WHERE product_id = 1; -- both write 9
-- Lost update: sold two, stock dropped by one
```

**Fix — atomic statement** (the database does read+write under one lock):

```sql
UPDATE products SET stock = stock - 1 WHERE product_id = 1 AND stock > 0;
```

The `AND stock > 0` also handles oversell. Atomic UPDATEs with predicates are the standard way to avoid lost updates — no SELECT, no app-side arithmetic.

**Fix — explicit locking** (when you must read first, e.g., build a row, then write):

```sql
BEGIN;
SELECT * FROM orders WHERE order_id = 101 FOR UPDATE;   -- lock the row now
-- ... read values, compute ...
UPDATE orders SET total_amount = ... WHERE order_id = 101;
COMMIT;
```

`SELECT ... FOR UPDATE` locks the row so no other transaction can modify it until you commit — the pessimistic pattern.

**Table-level locks** (`LOCK TABLE`, `ALTER TABLE`): heavier; `ALTER TABLE` in PostgreSQL takes `ACCESS EXCLUSIVE` — blocks everything. That's why zero-downtime migrations (Part 11) avoid locking DDL on hot tables.

#### Lock waits and timeouts

```sql
-- PostgreSQL: how long a lock wait is allowed before erroring
SET lock_timeout = '5s';
```

A statement waiting on a lock forever is a **blocked query** — the "database is slow" symptom that is actually "someone else holds a lock". Monitoring: `pg_locks`, `pg_stat_activity` (Part 11).

### 4.7 Deadlocks

#### What Is It?

Two transactions each hold a lock the other needs:

```text
T1: UPDATE orders  WHERE order_id=101  (holds lock on order 101)
    UPDATE customers WHERE id=1        (wants lock on customer 1)

T2: UPDATE customers WHERE id=1        (holds lock on customer 1)
    UPDATE orders  WHERE order_id=101  (wants lock on order 101)

Neither can proceed. The database detects the cycle and aborts one:
ERROR: deadlock detected
```

#### Why does it exist? (Why can't the DB just wait?)

Waiting forever helps nobody — the cycle will never resolve on its own. The database must break it: detect the wait cycle and kill one participant (the one that has done the least work, typically). PostgreSQL's deadlock detector runs continuously; the victim gets an error and must retry.

#### Prevention — lock ordering

The single most effective fix: **every transaction acquires locks in the same global order**. If both T1 and T2 always touch `orders` before `customers` (or sort their UPDATEs), the cycle can't form.

```sql
-- Same order everywhere → no cycle
BEGIN;
UPDATE orders   SET ... WHERE order_id = 101;
UPDATE customers SET ... WHERE customer_id = 1;
COMMIT;
```

Other techniques:

- Keep transactions short (fewer overlapping locks).
- Avoid user input inside transactions (a human deciding between BEGIN and COMMIT is a deadlock generator).
- Use `lock_timeout` so stuck transactions fail fast instead of hanging.
- Retry on deadlock (the victim is safe to re-run — nothing committed).
- Indexes reduce lock scope: a seq scan locks many rows that a targeted index scan wouldn't.

#### Row-level vs table-level locks

Row locks = concurrency, but more bookkeeping and deadlock surface; table locks = simplicity, but serializes the table. Choose row-level for OLTP hot rows; table-level for bulk maintenance where concurrency is irrelevant anyway.

### 4.8 Optimistic vs Pessimistic Concurrency

| | Optimistic | Pessimistic |
|---|---|---|
| Idea | Assume no conflict; verify before commit | Assume conflict; lock first |
| Mechanism | Version column / `WHERE ... AND version = :v`; abort if changed | `SELECT ... FOR UPDATE` / row locks |
| Retry | Yes — detect conflict, re-read, redo | No — you held the lock |
| Best when | Low contention, mostly reads | High contention on shared resources, money movement |
| Risk | Retry storms under high contention | Long-held locks → blocked queries |

**Optimistic in SQL** — the version-column pattern:

```sql
UPDATE products
SET price = :new_price, version = version + 1
WHERE product_id = :id AND version = :expected_version;
-- 0 rows updated → someone changed it → re-read and retry in the app
```

**Pessimistic** — `SELECT ... FOR UPDATE` as shown above.

The senior rule: **optimistic for most reads-heavy flows, pessimistic for money/stock where the conflict itself is the problem**, and always prefer atomic single-statement updates (`UPDATE ... SET x = x - 1 WHERE ...`) over read-modify-write when the computation permits.

---

## 5. Common Mistakes — Part 5

### Beginner Mistakes

- Three separate app queries where one transaction was needed.
- Forgetting `COMMIT` (locks held forever, other users blocked).
- Assuming `SELECT` never blocks anything — it doesn't block *writers* in PG, but `SELECT ... FOR UPDATE` blocks readers/writers of the row.
- Comparing `= NULL` again (it's not concurrency, but it comes up).

### Intermediate Mistakes

- Read-modify-write loops instead of atomic UPDATEs → lost updates.
- Setting isolation to SERIALIZABLE and not handling serialization-failure retries.
- Long transactions "to be safe" — pinning old MVCC versions, blocking vacuum, and locking rows for minutes.
- Mixing optimistic and pessimistic patterns in the same flow without a consistent story.

### Senior Mistakes

- Ignoring lock ordering until the first deadlock incident in production.
- Not setting `lock_timeout`/`statement_timeout`, so a deadlock-ish wait turns into an outage instead of a fast error.
- Treating "works in tests" as "correct under concurrency" — tests run serially; production doesn't.
- Choosing SERIALIZABLE globally "for safety" without measuring throughput loss.

---

## 6. Real-World Scenarios

### Scenario 1 — Selling the last item (lost update, fixed)

Before (broken under concurrency):

```sql
-- App code: two requests both read stock=1, both ship:
SELECT stock FROM products WHERE product_id = 1;      -- both see 1
UPDATE products SET stock = 0 WHERE product_id = 1;   -- both succeed
```

After (atomic + guarded):

```sql
UPDATE products
SET stock = stock - 1
WHERE product_id = 1 AND stock > 0;
-- If 0 rows updated → sold out → return "out of stock" to the second buyer
```

### Scenario 2 — Money transfer (atomicity + consistency)

```sql
BEGIN;

UPDATE accounts SET balance = balance - 100.00 WHERE account_id = 10;
UPDATE accounts SET balance = balance + 100.00 WHERE account_id = 20;

COMMIT;   -- both legs happen or neither (atomicity)
```

No partial transfers — ever. Note the check for insufficient funds belongs either in a CHECK constraint (`balance >= 0`) or an app-level guard *inside* the same transaction.

### Scenario 3 — Deadlock in an order pipeline, fixed by ordering

Before: service A does `UPDATE orders; UPDATE customers;`, service B does `UPDATE customers; UPDATE orders;`. After: a shared rule — always `customers` → `orders` → `order_items` — plus `lock_timeout = '5s'` and a deadlock-retry wrapper.

### Scenario 4 — Optimistic profile edit

```sql
UPDATE customers
SET name = :new_name, version = version + 1
WHERE customer_id = :id AND version = :seen_version;
```

Two editors open the same profile; the second one's save reports "conflict — reload" instead of silently clobbering the first.

---

## 7. Interview Questions

**Q1 (Beginner).** What is ACID? Give a real-world transaction that needs each property.

**Q2 (Intermediate).** What's the difference between Read Committed and Repeatable Read? What anomaly does each allow?

**Q3 (Intermediate).** Explain MVCC to a non-database engineer. Why do readers not block writers in PostgreSQL?

**Q4 (Advanced).** Two transactions update the same row: T1 then T2. What happens to T2 under Read Committed? What if both read it first, then update?

**Q5 (Senior).** Your stock-decrement `UPDATE products SET stock = stock - 1 WHERE product_id = :id` occasionally oversells under load. Diagnose. Then: a customer reports a deadlock between two services. Walk through detection and prevention.

### What a Strong Answer Should Mention

- **Q1:** transfer = atomicity; FK/balance constraints = consistency; concurrent withdrawals = isolation; post-crash survival = durability.
- **Q2:** RC re-snapshots per statement (non-repeatable reads possible); RR uses one snapshot for the transaction (stable reads); phantoms blocked in PG's RR, not fully in MySQL's.
- **Q3:** versions + snapshots; readers see a consistent old version, writers make new versions; nobody waits on a reader; garbage collected by VACUUM.
- **Q4:** T2 blocks on T1's row lock until T1 commits; then T2 applies to the *new* version (no lost update, but a "last writer wins" ordering); if both did read-then-write without locking, that's a lost update — fix with atomic UPDATE or FOR UPDATE.
- **Q5:** oversell without `stock > 0` guard is a read-modify-write lost update — the `AND stock > 0` predicate fixes it. Deadlock: detect via `pg_stat_activity`/logs (two sessions waiting on each other's locks), victim gets the error; prevent with global lock ordering, shorter transactions, timeouts, retries.

---

## 8. Practice

**Level 1 — Understand.** Write the SQL for "transfer 50 from account 1 to account 2" with a CHECK guaranteeing balances never go negative.

**Level 2 — Apply.** The `orders` table's `total_amount` is maintained by summing order_items. Write the transaction that inserts an order with two items and sets the total, using RETURNING.

**Level 3 — Think.** Explain why this can lose an update, then fix it in one statement: "two inventory clerks simultaneously set stock = stock - quantity for the same product".

**Level 4 — Production.** Design the concurrency strategy for a seat-booking system (10 seats, 1,000 concurrent bookers): which isolation level, which locking, how do you prevent overbooking, and what does the app do on deadlock/serialization errors?

### Solutions

**L1:**

```sql
BEGIN;
UPDATE accounts SET balance = balance - 50.00 WHERE account_id = 1;
UPDATE accounts SET balance = balance + 50.00 WHERE account_id = 2;
COMMIT;
-- plus: CHECK (balance >= 0) on accounts
```

**L2:**

```sql
BEGIN;
INSERT INTO orders (customer_id, status) VALUES (1, 'pending') RETURNING order_id;
-- (capture order_id in the app, then:)
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (:order_id, 1, 1, 999.00),
    (:order_id, 4, 2, 45.00);
UPDATE orders SET total_amount = 999.00 + 2*45.00 WHERE order_id = :order_id;
COMMIT;
```

(In practice you'd compute the total in SQL: `(SELECT SUM(quantity*unit_price) FROM order_items WHERE order_id = :order_id)`.)

**L3:** Two `SELECT stock` reads race; both compute `stock - quantity` from the same stale value. Fix with a single atomic statement:

```sql
UPDATE products SET stock = stock - :quantity
WHERE product_id = :id AND stock >= :quantity;
```

If 0 rows update, the seat/item is gone — report and retry with fresh state.

**L4:** atomic seat claim: `UPDATE seats SET status='booked', booked_by=:user WHERE seat_id=:id AND status='available'` (0 rows → taken); wrap the whole booking (claim + order + payment) in one transaction at READ COMMITTED; add `lock_timeout`; retry on deadlock with backoff; seats that fail payment are released by the same transaction's ROLLBACK — no double-booking possible because the UPDATE predicate is the gate. Mention that SERIALIZABLE is overkill here and hurts throughput.

---

## 9. Knowledge Check

1. What is atomicity, concretely?
2. How long are row locks held?
3. Name the four isolation levels and the anomaly each allows.
4. What is a dirty read? Which level prevents it?
5. What is MVCC and what does it buy you?
6. Why can a long transaction cause table bloat?
7. What does `SELECT ... FOR UPDATE` do?
8. How does the database resolve a deadlock?
9. What is the single best deadlock-prevention technique?
10. Optimistic vs pessimistic: when each?

### Answers

1. All statements in a transaction apply, or none — an aborted/crashed transaction leaves no partial effect.
2. Until the transaction commits or rolls back.
3. Read Uncommitted (dirty), Read Committed (non-repeatable), Repeatable Read (phantoms, in MySQL), Serializable (none).
4. Reading another transaction's uncommitted write; prevented by Read Committed and above.
5. Multiple row versions + snapshots so readers see a consistent view without blocking writers.
6. Old versions can't be reclaimed while a transaction's snapshot might still need them; VACUUM waits, bloat grows.
7. Acquires a row lock that blocks other writers until your transaction ends — pessimistic locking.
8. Detects the wait cycle and aborts one transaction (the victim) with a deadlock error.
9. Consistent global lock ordering across all transactions.
10. Optimistic (version checks, retries) for low contention; pessimistic (FOR UPDATE / atomic UPDATE) for high-contention shared resources and money flows.

---

## 10. Cheat Sheet

**Transaction anatomy:** `BEGIN → statements → COMMIT | ROLLBACK`; savepoints for partial rollback; crash = automatic rollback; multi-statement writes must be transactional.

**ACID:** atomicity (all-or-nothing), consistency (constraints hold), isolation (concurrent isolation per level), durability (survives crashes via WAL).

**Isolation:** RC = per-statement snapshot (PG default); RR = per-transaction snapshot (MySQL default; PG blocks phantoms too); Serializable = strongest, may abort with retryable errors.

**MVCC:** versions + snapshots; readers never block writers; bloat needs VACUUM; keep transactions short.

**Locking:** row locks till COMMIT; `SELECT ... FOR UPDATE` for read-modify-write; atomic `UPDATE ... WHERE stock >= qty` beats SELECT-then-UPDATE; `lock_timeout` to fail fast.

**Deadlocks:** cycle of waits; DB aborts a victim; prevent with global lock order, short transactions, retries.

**Optimistic vs pessimistic:** version column + `WHERE version = :v` (retry on conflict) vs FOR UPDATE (hold the lock); money and stock prefer atomic statements.

**Senior takeaways:** the lost update is the most common silent data bug — fix with atomic predicates; deadlock prevention is an engineering discipline (lock ordering), not a database setting; concurrency bugs never appear in serial tests — design for the race from the start.

> Next: Part 6 — Indexing & Performance: why queries slow down at 10M rows and how to make them fast again.
