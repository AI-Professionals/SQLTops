# PART 8 — Production SQL

> Prerequisite: Parts 1–7 (SQL, design, transactions, indexes, internals).
> This Part is the first "operations" layer: stored logic, security, backups/recovery, and high availability. The transition from "I write SQL" to "I operate a database".

---

## 1. What You Will Learn

- Views, materialized views, stored procedures, user-defined functions, triggers — and when to keep logic in SQL vs application code.
- Security: users, roles, privileges, GRANT/REVOKE, row-level security, SQL injection, parameterized queries, least privilege, encryption, secrets, auditing.
- Backup & recovery: logical vs physical backups, full/incremental, point-in-time recovery, RPO/RTO, disaster recovery.
- High availability: replication, primary/replica architecture, read replicas, failover, split-brain, quorum.

---

## 2. Why This Matters in the Real World

Production incidents come in three flavors, and this Part is the defense against all of them:

1. **"The database was dropped/corrupted — how recent are we?"** → backup/recovery discipline (RPO/RTO).
2. **"Our data was stolen / a query dumped the whole customer table"** → security: least privilege, injection, row-level security.
3. **"The primary server died at 3 AM"** → high availability: replication + failover, with the split-brain trap explained.

Also: every team eventually needs logic that *must* live in the database (aggregations shipped to the server, invariants enforced under concurrency) and logic that *must not*. The views/triggers/procedures section draws that line.

---

## 3. Mental Model

```text
Application
   │  queries + writes (parameterized!)
   ▼
Database ──► users & roles (least privilege)
   │          row-level security (per-row access)
   │          stored logic (views, procedures, triggers)
   ▼
Storage ──► WAL ──► backups (logical/physical) ──► restore = your RPO
   │
   └──► replicas (HA) ──► failover (RTO)
```

Two numbers define your recovery posture:

- **RPO** — Recovery Point Objective: maximum acceptable data loss (e.g., 5 minutes).
- **RTO** — Recovery Time Objective: maximum acceptable downtime (e.g., 1 hour).

Every backup/replication decision is a trade against these numbers.

---

## 4. Concepts

### 4.1 Views

#### What Is It?

A named query — a saved SELECT you can query like a table.

```sql
CREATE VIEW v_customer_totals AS
SELECT c.customer_id, c.name, COUNT(o.order_id) AS orders, SUM(o.total_amount) AS spent
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.name;
```

Then: `SELECT * FROM v_customer_totals WHERE spent > 100;`

#### Why Does It Exist?

- **Abstraction:** hide joins/complexity from callers; change the underlying query without breaking consumers.
- **Security:** expose only needed columns/rows.
- **Consistency:** everyone uses the same definition of "revenue".

#### What It Is NOT

A view is **not** a stored copy (unless materialized) — it's expanded into the caller's query. No performance benefit by itself; the planner folds the view into the query and optimizes the whole thing.

#### Common Mistakes

- Assuming views are faster (they're a macro).
- Nesting views 6 deep → unreadable, hard-to-plan monster queries.
- Updatable views: simple views can be written through; complex ones can't — don't pretend they're tables.

### 4.2 Materialized Views

#### What Is It?

A view whose result is **stored** as a real table, refreshed on demand.

```sql
CREATE MATERIALIZED VIEW mv_monthly_revenue AS
SELECT DATE_TRUNC('month', order_date) AS month, SUM(total_amount) AS revenue
FROM orders WHERE status <> 'cancelled'
GROUP BY 1;

-- Refresh (PostgreSQL: CONCURRENTLY avoids blocking reads but needs a unique index)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_monthly_revenue;
```

#### When to use

- Expensive to compute (big scans) and queried constantly.
- Results need not be live (dashboard, report, cache layer).
- Data changes in batches (nightly ETL) — refresh right after the load.

#### When NOT to

- When freshness matters (reads would return stale data).
- When the base data changes constantly and you'd refresh every minute anyway.

#### Trade-offs

Storage cost, staleness window, refresh locking (non-concurrent refresh takes a lock that blocks reads — use CONCURRENTLY with an index, or build-and-swap). Snowflake/BigQuery materialized views auto-refresh — check your engine (Part 13).

### 4.3 Stored Procedures vs User-Defined Functions

| | Function (UDF) | Stored Procedure |
|---|---|---|
| Returns | a value / table | anything, can run multi-statement logic |
| Used in SQL | yes, anywhere an expression is | no — CALLed |
| Transactions inside | limited | can manage transactions |
| Typical role | reusable computation | batch logic, ETL steps, multi-step ops |

```sql
-- PostgreSQL function returning a value
CREATE FUNCTION order_total(o_id INT) RETURNS NUMERIC LANGUAGE sql AS
$$ SELECT SUM(quantity * unit_price) FROM order_items WHERE order_id = o_id $$;

-- Procedure doing work (PostgreSQL)
CREATE PROCEDURE archive_old_orders(cutoff DATE) LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO orders_archive SELECT * FROM orders WHERE order_date < cutoff;
    DELETE FROM orders WHERE order_date < cutoff;
END $$;

CALL archive_old_orders('2025-01-01');
```

#### Why use them at all?

- **Ship the computation to the data** — avoids pulling millions of rows into the app.
- **Enforce a single implementation** of a rule across all clients.
- **Atomic multi-step logic** that must run close to the data.

#### Why NOT?

- Versioning and testing in the database is harder than in app code.
- Language portability (PL/pgSQL vs T-SQL vs PL/SQL).
- Ops teams may not want app logic in the DB. A middle ground: keep complex logic in the app, use functions only for well-defined computations that the app *and* other DB paths need.

**Senior rule:** stored logic is justified when it's (a) a reusable computation, (b) an invariant enforced at the data layer, or (c) an operation that must be atomic near the data. Everything else stays in the application where it's testable and version-controlled normally.

### 4.4 Triggers

#### What Is It?

Code the database runs automatically on INSERT/UPDATE/DELETE.

```sql
CREATE FUNCTION maintain_audit() RETURNS trigger AS $$
BEGIN
    INSERT INTO orders_audit(order_id, changed_by, action, old_row, new_row)
    VALUES (NEW.order_id, current_user, TG_OP, row_to_json(OLD), row_to_json(NEW));
    RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER trg_orders_audit
AFTER INSERT OR UPDATE OR DELETE ON orders
FOR EACH ROW EXECUTE FUNCTION maintain_audit();
```

#### Use cases

- Audit logging (Part 4's audit table).
- Denormalized counters: keep `products.review_count` in sync.
- Cascading logic that must never be missed by any code path.
- Enforcing rules that constraints can't express (e.g., "no more than 3 pending orders per customer" — needs a check *at write time*).

#### Costs and dangers

- Runs **inside the transaction** — adds latency to every write; a slow trigger makes the whole write slow.
- Hidden behavior: the app layer doesn't see the trigger; bugs are hard to find.
- Recursion/loops, row-level vs statement-level (`FOR EACH STATEMENT` for batch efficiency).
- Trigger-heavy writes under load = classic "writes suddenly slow" incident.

**Decision procedure:** can a CHECK/UNIQUE/FK enforce it? Do that. Do you need it *always*, regardless of code path, with low complexity? Consider a trigger. Otherwise: application code.

### 4.5 When to Keep Logic in SQL vs Application

| Situation | Prefer |
|---|---|
| Invariant (uniqueness, ranges, references) | Constraints — always |
| Complex filter/aggregate over big data | SQL (shipped to the DB) |
| One-off business flow | Application code |
| Rule shared by many clients/services | SQL (view/function) |
| Rapidly changing policy | Application code |
| Needs testing, versioning, code review | Application (with tests) |
| Must be atomic with the write, every path | Trigger (rare, deliberate) |

---

### 4.6 Security

#### Users and Roles

Roles = groups of privileges; users = roles that can log in. Structure by least privilege:

```sql
CREATE ROLE app_readonly;
GRANT CONNECT ON DATABASE shop TO app_readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO app_readonly;
CREATE USER report_bot WITH PASSWORD '...';
GRANT app_readonly TO report_bot;
```

Best practice: roles for *capabilities* (`app_readwrite`, `report_reader`, `migration_owner`), users *inherit* roles. Never grant a user more than its job needs.

#### Privileges: GRANT / REVOKE

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON orders TO app_rw;
REVOKE DELETE ON orders FROM app_rw;   -- app may not delete orders
GRANT EXECUTE ON FUNCTION order_total(INT) TO app_rw;
```

Key insight: **defaults are restrictive in modern PG (no public schema access), permissive in MySQL** — know your engine. Use `REVOKE ... ON ... FROM PUBLIC` to close holes explicitly.

#### Row-Level Security (RLS)

Row-level access control *inside* a table:

```sql
CREATE POLICY tenant_isolation ON orders
USING (tenant_id = current_setting('app.tenant_id')::int)
WITH CHECK (tenant_id = current_setting('app.tenant_id')::int);

ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
```

- `USING` filters reads; `WITH CHECK` validates writes — a write that would *create* a row violating the policy fails.
- This is the database-level enforcement for multi-tenant isolation (Part 4). App code still filters — defense in depth.
- Admin roles bypass with `BYPASSRLS` — keep those few and audited.

#### SQL Injection — the #1 vulnerability

```python
# INSECURE — never build SQL by string concatenation:
query = f"SELECT * FROM customers WHERE email = '{email}'"
# email = "x' OR '1'='1"  →  returns every customer
# email = "'; DROP TABLE customers; --"  →  data loss
```

The fix is always **parameterized queries / prepared statements**:

```python
cursor.execute("SELECT * FROM customers WHERE email = %s", (email,))
```

```sql
-- Server side: PREPARE
PREPARE find_customer(text) AS SELECT * FROM customers WHERE email = $1;
EXECUTE find_customer('alice@example.com');
```

- Parameters are sent as *data*, never parsed as SQL — injection is structurally impossible.
- ORMs parameterize by default — but raw queries, `EXEC`, dynamic SQL in procedures, and string-built queries are where injections leak in. Also: don't put user input in identifiers (table/column names), ORDER BY clauses, or `LIKE` patterns without escaping (`LIKE` needs `\` escaping — the `ESCAPE` clause or `quote_literal`).

#### Least Privilege

- App connects with an app role that can only do what the app does (no `DROP`, no `pg_read_all_data` where avoidable).
- Migrations use a separate, elevated role — the app never holds it.
- Background jobs get scoped roles.
- Regularly review grants; audit `pg_roles` for unexpected superusers.

#### Encryption

Three layers, three questions:

| Layer | What | Where it matters |
|---|---|---|
| In transit | TLS between app and DB, replicas, backups | Always — non-negotiable |
| At rest | disk/volume encryption | The storage layer handles it (cloud-managed or LUKS) |
| Column-level | sensitive fields (SSN, card) | Only when you must protect against DB-readers with access; keys managed separately (KMS/vault), not in the table |

Application-side encryption (app encrypts before insert) protects against DB-level access but kills search/filtering — only for fields you truly never query.

#### Secrets Management

- Never in code, config files in git, or env dumps.
- Use a vault/KMS (AWS Secrets Manager, HashiCorp Vault); rotate credentials; use short-lived tokens where possible.
- Connection strings in application configs should reference the vault, not contain the password.

#### Auditing

- Database-level: log DDL (`log_statement = 'ddl'`), log slow queries, enable `pg_audit`-style extensions for compliance.
- Application-level: audit tables (Part 4) for who-changed-what with old/new values.
- Access logs for privileged roles (who ran `DROP`?).

---

### 4.7 Backup & Recovery

#### Logical Backups

Dump SQL/text: `pg_dump`, `mysqldump`, `sqlite .dump`.

| Pro | Con |
|---|---|
| Portable across versions/engines | Slow for big databases |
| Fine-grained (table/schema) | No PITR |
| Good for small DBs, migrations | Restore = replay SQL |

#### Physical Backups

Copy the raw files: `pg_basebackup`, volume snapshots (EBS), `xtrabackup`.

| Pro | Con |
|---|---|
| Fast, point-in-time-able | Version-locked to the engine |
| Restores the whole instance | Larger, needs same filesystem layout |

#### Full, Incremental, Differential

- **Full**: everything (baseline).
- **Incremental**: changes since the last *incremental* (chain).
- **Differential**: changes since the last *full* (simpler restore, more space).

#### Point-in-Time Recovery (PITR)

The gold standard: full base backup + continuous WAL archiving → restore to any moment:

```text
base backup (midnight) + WAL archive (every second of changes)
   → restore base + replay WAL to '2026-02-11 14:32:07' exactly
```

PostgreSQL: `pg_basebackup` + `archive_mode = on` + `restore_command`. This is how you recover from "someone dropped a table at 14:32" with minutes of data loss instead of a day.

**Backup validation is the actual discipline:** an un-tested backup is a wish. Restore *to a scratch instance* on a schedule; check the restore works and the data is queryable.

#### RPO / RTO

```text
RPO: how much data you can afford to lose
     (no backups = RPO ∞; nightly full = up to 24h; WAL archiving = minutes)
RTO: how long you can afford to be down
     (restore-from-tape = hours; warm standby + failover = minutes)
```

Every choice trades cost vs these numbers. Decide them *before* the incident, and design backups to meet them.

#### Disaster Recovery

- Backups in a different region/account than the primary (a datacenter fire takes both otherwise).
- 3-2-1 rule: 3 copies, 2 media, 1 off-site.
- Documented, rehearsed recovery runbook — the "test the backup" drill, upgraded.

#### Replication-Based Recovery

Replicas are not backups! A replica is a *live copy* — a logical error (bad migration, dropped table) replicates to the replica too. Use replicas for HA and read scaling (below); use backups for recovery. Some teams additionally use **delayed replicas** (replay lag set to e.g. 1 hour) — a safety net against bad deployments propagating.

---

### 4.8 High Availability

#### Replication Architectures

| Mode | How | Trade-off |
|---|---|---|
| Synchronous | Primary waits for replica ack before COMMIT | Zero loss, but primary stalls if replica lags |
| Asynchronous | Primary doesn't wait | Replica can lag / lose recent commits on failover |
| Logical | Row-level changes replayed via SQL-like streams | Version-flexible, can filter, more overhead |
| Physical | Same byte-level WAL stream | Fast, simple, version-locked |

```text
Primary (writes) ──WAL stream──► Replica 1 (hot standby, reads)
                  └───────────► Replica 2 (also a failover candidate)
```

- **Primary/replica (leader/follower):** writes go to the primary; replicas serve reads and take over on failure.
- **Read replicas:** scale reads — route SELECT traffic to replicas; watch **replication lag** (replica may be seconds behind — dashboards reading replicas show stale data).
- **Read/write splitting:** app/connection-pooler routes reads to replicas, writes to primary. Session consistency needs care: a write-then-read must hit the primary (or wait for lag) — a classic distributed-systems bug ("I just created this order and it's not in my list!").

#### Failover

- **Manual:** operator promotes a replica (`pg_ctl promote` / `SELECT pg_promote()`). Deliberate, but downtime = operator speed (RTO measured in minutes).
- **Automatic:** a monitor (Patroni, etcd+consul-based) detects primary failure, promotes the best replica, and repoints the app. RTO measured in seconds; requires quorum to avoid split-brain.

#### Split-Brain — the HA boogeyman

**Split-brain:** the old primary didn't actually die — it lost network contact — so *both* the old primary and the promoted replica accept writes. Two databases diverging = corrupted data, unresolvable except by restoring from backup.

```text
Primary ──(network partition)── Replica
  "I'm fine, keep writing"       "Primary is gone, promote me"
      └────────── BOTH accept writes ──────────┘  ← split-brain
```

**Prevention — quorum:** a promotion decision requires a **majority** of the cluster's nodes (the "vote"). In a 3-node cluster, one node alone can't form a majority — it stands down instead of self-promoting. Fencing (STONITH — shoot the other node in the head) physically kills the old primary so it can't write. Never rely on "the network will come back and sort itself out".

#### Quorum Concepts

- Nodes vote on who's the primary; majority = ≥ N/2+1.
- Even-numbered clusters are dangerous (2 nodes: no majority possible — 1 vs 1); add an odd tie-breaker (witness/arbiter node).
- Quorum protects against split-brain at the cost of availability: lose the majority → the cluster stops writes rather than risk divergence (the correct failure mode).

---

## 5. Common Mistakes — Part 8

### Beginner Mistakes

- No backups at all (the classic "we didn't think we needed them").
- Backups that have never been restored (they're broken).
- SQL built by string concatenation, even "just for a quick script".
- Granting the app role `SUPERUSER`/broad privileges.

### Intermediate Mistakes

- Treating replicas as backups (they aren't).
- Async replication with no lag monitoring — "reads were 3 hours stale and nobody knew".
- RLS enabled but `USING` vs `WITH CHECK` confused → writes bypassing policy.
- Triggers doing heavy work inside hot write transactions.

### Senior Mistakes

- No RPO/RTO decision at all — everything is "best effort" until the incident.
- Automatic failover without quorum/fencing → split-brain in a real outage.
- Backups in the same region/account as production.
- Secrets in application configs, rotating nothing.
- Stored procedures as the team's hidden business logic with no tests.

---

## 6. Real-World Scenarios

### Scenario 1 — The injection that wasn't (the fix)

Before (insecure): `SELECT * FROM customers WHERE email = '` + user_input + `'`.

After:

```python
cursor.execute("SELECT * FROM customers WHERE email = %s", (email,))
```

Plus: least-privilege app role that cannot DROP, RLS scoping tenants, and a monitoring alert on unexpected DDL.

### Scenario 2 — PITR recovery drill

1. `pg_basebackup` nightly to object storage.
2. WAL archiving continuous (`archive_mode=on`, `archive_command` to object storage).
3. Monthly drill: spin a scratch instance, `restore_command` replays WAL to a chosen timestamp, verify data, tear down. RPO = minutes, RTO = restore time.

### Scenario 3 — Failover design for a 3-node PostgreSQL cluster

- 3 nodes: primary + 2 replicas; synchronous commit to 1 replica (no loss), async to the other.
- Patroni + etcd (quorum): automatic failover requires 2-of-3 votes.
- Fencing/STONITH on the old primary before promoting the replica.
- App connects via a proxy/hostname that follows the leader; read traffic splits to replicas with lag thresholds.

### Scenario 4 — Materialized view for the dashboard

```sql
CREATE MATERIALIZED VIEW mv_orders_by_country AS
SELECT c.country, COUNT(*) AS orders, SUM(o.total_amount) AS revenue
FROM orders o JOIN customers c ON c.customer_id = o.customer_id
GROUP BY c.country;

CREATE UNIQUE INDEX ON mv_orders_by_country (country);
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_orders_by_country;  -- hourly job
```

Dashboard reads this; the OLTP path is untouched.

---

## 7. Interview Questions

**Q1 (Beginner).** What is the difference between a view and a materialized view?

**Q2 (Intermediate).** Explain SQL injection and the one technique that prevents it. Why is `LIKE` with user input still risky even with parameters?

**Q3 (Advanced).** RPO vs RTO: define both, and explain how WAL archiving improves RPO.

**Q4 (Senior).** Design high availability for PostgreSQL with a 2-node cluster — explain why that's dangerous and what you'd add.

**Q5 (Senior).** "Our replica is also our backup." Respond — is that ever acceptable?

### What a Strong Answer Should Mention

- **Q1:** a view is a saved query (expanded into the caller's query, no stored data); a materialized view stores the result and refreshes on demand.
- **Q2:** injection = user input parsed as SQL via concatenation; parameterized queries send values as data. `LIKE` patterns need escaping (`%`, `_`, `\`) or the wildcard characters themselves become injection-adjacent — plus ORDER BY/identifiers can't be parameterized and need allow-listing.
- **Q3:** RPO = acceptable data loss (time), RTO = acceptable downtime; WAL archiving turns nightly-only recovery into minute-granular PITR, shrinking RPO.
- **Q4:** 2 nodes = no quorum possible (1 vs 1 during partition → either split-brain or total stand-down); add a third witness/arbiter to form majority; add fencing; synchronous commit for zero loss.
- **Q5:** a replica protects against *hardware* failure, not logical errors (bad migration, `DROP`, corruption replicate too); backups protect against those; acceptable only as an explicitly understood additional copy, never the sole recovery path; mention delayed replicas as the middle ground.

---

## 8. Practice

**Level 1 — Understand.** Write the RLS policy that lets a user see and modify only their own orders (user maps to customer via `customers.user_id`), with `USING` and `WITH CHECK`.

**Level 2 — Apply.** Design the backup scheme for a 200 GB OLTP database with an RPO of 15 minutes and an RTO of 2 hours. Name the components and the drill.

**Level 3 — Think.** A trigger maintains `products.review_count`. A bulk import inserts 1M reviews and takes 40 minutes. Diagnose and fix.

**Level 4 — Production.** Your team wants automatic failover. Design the full system for a 3-node PostgreSQL cluster including quorum, replication modes, fencing, and the application's reconnection story. What are the first two things you'd test in a game day?

### Solutions

**L1:**

```sql
CREATE POLICY user_orders ON orders
USING (customer_id = (SELECT customer_id FROM customers WHERE user_id = current_user))
WITH CHECK (customer_id = (SELECT customer_id FROM customers WHERE user_id = current_user));

ALTER TABLE orders ENABLE ROW LEVEL SECURITY;
```

**L2:** nightly `pg_basebackup` to another region + continuous WAL archiving (RPO minutes); automated restore drill monthly to verify RTO ≤ 2h; runbook with exact commands; alerting on archive failures (a silent archive gap silently destroys RPO).

**L3:** the trigger fires per row — 1M rows × per-row work inside one transaction = hours. Fix: statement-level trigger or drop the trigger for bulk imports and recompute the counter once: `UPDATE products p SET review_count = (SELECT COUNT(*) FROM reviews r WHERE r.product_id = p.product_id);` — plus consider disabling the trigger during loads (session-level `session_replication_role` or explicit batching).

**L4:** 3 nodes; sync commit to one replica (or quorum commit via `synchronous_standby_names = 'ANY 1 (...)'`); async to the third; Patroni + etcd for quorum and promotion; fencing the old primary; app connects to a VIP/proxy that follows the leader; read routing with lag guards. Game-day tests #1 and #2: kill the primary and confirm clean promotion + no writes lost; partition the primary away from the rest and confirm it *fences itself* (no split-brain) rather than continuing to write.

---

## 9. Knowledge Check

1. When is a view *not* faster than the query it wraps?
2. How does `REFRESH MATERIALIZED VIEW CONCURRENTLY` differ from the plain version?
3. What is the difference between a function and a procedure?
4. Give two situations where a trigger is the right call and two where it isn't.
5. What does `USING` vs `WITH CHECK` enforce in RLS?
6. Why are parameterized queries the *only* robust defense against injection?
7. Logical vs physical backup: which supports PITR and why?
8. What is RPO? What is RTO?
9. What is split-brain and what prevents it?
10. Why is a replica not a backup?

### Answers

1. A view adds nothing by itself — it's inlined into the query; performance comes from indexes/stats on the underlying tables (a materialized view is the stored version).
2. CONCURRENTLY refreshes without blocking reads but requires a unique index and does the swap atomically; plain refresh takes a lock blocking concurrent reads during rebuild.
3. Functions return values and are usable in SQL expressions; procedures run statements (can manage transactions) and are invoked with CALL.
4. Right: audit logging on every write path; denormalized counters that must never desync. Wrong: heavy computation inside hot write transactions; business logic that changes often and needs normal app testing.
5. USING filters which existing rows are visible; WITH CHECK validates that writes (insert/update) only create rows the policy allows.
6. Because values are transmitted separately from the SQL text — they can never be parsed as part of the statement, making injection structurally impossible.
7. Physical (files + WAL) — continuous WAL replay enables restoring to an arbitrary point; logical dumps are point-in-time snapshots.
8. RPO = max acceptable data loss; RTO = max acceptable downtime.
9. Two nodes accepting writes after a partition, diverging data; prevented by quorum majority (and fencing).
10. A replica faithfully replays the primary's changes — including bad migrations, deletes, and corruption — so it can't recover you from logical damage; backups are the recovery path (delayed replicas partially mitigate).

---

## 10. Cheat Sheet

**Stored logic:** views = saved queries (no perf gain); materialized views = stored results (refreshed; CONCURRENTLY + unique index); functions = reusable computations; procedures = multi-step logic (CALL); triggers = last-resort enforcement, kept tiny, tested.

**SQL vs app logic:** invariants → constraints; heavy computation → SQL; policy → app; shared rules → views/functions; atomic-with-write → triggers.

**Security:** roles for capabilities, users inherit; least privilege; RLS with USING (reads) + WITH CHECK (writes); parameterized queries always; `LIKE`/identifiers need escaping/allow-lists; TLS everywhere; keys in a vault; audit DDL and privileged actions.

**Backups:** logical (portable, slow) vs physical (fast, PITR); base + WAL = PITR; 3-2-1; restore drills; RPO/RTO decided up front; replicas ≠ backups.

**HA:** sync replication (zero loss, stalls) vs async (lag); read replicas (watch lag); failover manual vs automatic; split-brain prevented by quorum + fencing; odd node counts; delayed replicas as a logical-error net.

**Senior takeaways:** security and backups are disciplines, not features — the drill is the deliverable; HA without quorum is a data-loss machine; every stored-logic decision is a testability and ops decision.

> Next: Part 9 — Scaling SQL: replication at scale, sharding, and distributed databases.
