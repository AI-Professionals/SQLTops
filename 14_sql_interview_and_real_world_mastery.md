# PART 14 — Senior-Level SQL Interview & Real-World Mastery

> Prerequisite: Parts 1–13. This Part is case-based: the patterns, troubleshooting scenarios, design problems, and system-design exercises that separate "knows SQL" from "is a senior SQL engineer".

---

## 1. What You Will Learn

- The SQL patterns every senior engineer should know cold.
- Performance troubleshooting cases, database design cases, concurrency cases, data modeling cases, analytics cases.
- Production incident cases and large-scale database design cases.
- SQL optimization challenges, architecture trade-off problems, end-to-end database system design.

---

## 2. Why This Matters in the Real World

Interviews and real incidents reward the same skill: **structured reasoning under pressure**. Given a vague problem ("orders are slow", "design the database for X"), a senior engineer:

1. Asks clarifying questions (volume, workload, consistency).
2. States the constraint and the failure modes.
3. Produces a solution with trade-offs named.
4. Defends it against "what if" attacks.

This Part trains exactly that loop with the cases you'll actually meet.

---

## 3. Mental Model

```text
Every case follows the same shape:

  PROBLEM (observe)  →  ASK (volume? workload? freshness? consistency?)
      →  HYPOTHESIS (with the mechanism, not just the fix)
      →  VERIFY (EXPLAIN, metrics, logs — evidence)
      →  CHANGE ONE THING → MEASURE → VERIFY CORRECTNESS → MONITOR
```

For system design:

```text
REQUIREMENTS → schema → indexing → transaction/concurrency → scaling path
    → reliability/security → failure modes → what we'd monitor → what breaks at 100×
```

---

## 4. Concepts

### 4.1 SQL Patterns Every Senior Engineer Should Know

| Pattern | The trick | Where it was introduced |
|---|---|---|
| Keyset pagination | seek by `(col, id) < (:v, :id)` | Part 2 |
| Top-N per group | ROW_NUMBER in CTE, filter outside | Part 3 |
| Running totals / moving averages | window frames | Part 3 |
| Dedup / keep-newest | ROW_NUMBER per key | Part 3/10 |
| Anti-join (no match) | NOT EXISTS | Part 2 |
| Fan-out-safe aggregation | pre-aggregate before joining | Part 2 |
| Conditional aggregation | `COUNT(*) FILTER (WHERE ...)` | Part 3 |
| Gap-and-island | `value - ROW_NUMBER` groups | Part 10 |
| Calendar anchor | generate_series + LEFT JOIN | Part 10 |
| Overlap detection | `a.start < b.end AND a.end > b.start` | Part 12 |
| Half-open intervals | `[valid_from, valid_to)` | Part 4/12 |
| Recursive hierarchies | anchor + recursive term + cycle guard | Part 3/12 |
| Safe upsert | ON CONFLICT + `IS DISTINCT FROM` guard | Part 3 |
| Exactly-once | idempotency key + unique constraint | Part 11 |
| Sargable date range | `>=` and `<` on the raw column | Part 1/6 |

Internalize these 15; they answer 90% of the SQL asked in interviews and meet most real queries.

### 4.2 SQL Performance Troubleshooting Cases

**Case A — "The report was fast, now it's slow."**

Procedure: (1) what changed — data volume, schema, stats, indexes, workload? (2) `EXPLAIN ANALYZE` now vs the old plan (if logged); (3) check `actual vs estimated rows` — stats stale? correlated columns? (4) check `wait_event` — is it even CPU? (5) fix one thing; measure.

Likely answers: stale statistics (ANALYZE), plan flip (extended stats / hint), bloat (vacuum), new data distribution (skewed value), or a migration that dropped an index.

**Case B — "Same query, different speed per value."**

`WHERE customer_id = :id` fast for most, 60 s for one customer. Mechanism: selectivity skew — the giant customer matches 30% of rows, so the planner's generic plan (or the one-size plan) is wrong. Fixes: separate handling of the hot tenant, extended statistics, plan pinning scoped to the query, or accept a different access path for huge customers.

**Case C — "The database is slow at the same time every day."**

Check the schedule: a nightly batch, a checkpoint, a backup job, an index rebuild, or a report everyone runs at 9 AM. Evidence: metrics (I/O spikes, lock waits, WAL rate) correlate with the clock. Fix: stagger jobs, chunk the batch, move heavy work off-peak, or throttle.

**Case D — "Adding an index made it slower."**

Indexes tax writes and enlarge the planner's decision space; a redundant index can be picked over a better one, or the write path (with its index maintenance) became the bottleneck. Verify with metrics and `pg_stat_user_indexes` — then drop unused ones.

### 4.3 Database Design Cases

**Case — design the schema for a social network's "posts, comments, likes".**

- Posts (id, author, body, created_at); comments (id, post_id FK CASCADE, author, body); likes (user_id, post_id, PK composite) — a junction table, part of the PK blocks duplicates naturally.
- Indexes: `(post_id, created_at DESC)` for feeds; `(author_id, created_at DESC)` for profiles.
- Hot rows: a viral post's likes/comments are write-contended — short transactions, `INSERT` only (no UPDATE of a post-level counter without reasoning), consider materialized counters (Part 4) or tolerate eventual counts.
- Scale path: cache the feed, partition comments by post, replicate reads.

The senior layer: name the *contention points* and the *consistency choices* — not just the tables.

### 4.4 Concurrency & Transaction Cases

**Case A — double-booking seats.** Fix by atomic conditional UPDATE (`WHERE status = 'available'`), one transaction, READ COMMITTED, retry on deadlock. Never read-then-write.

**Case B — balance transfer under load.** Single transaction, atomic `UPDATE ... SET balance = balance - x WHERE id = 1 AND balance >= x` (0 rows → insufficient funds), second UPDATE credit, COMMIT; idempotency key so retries don't double-charge.

**Case C — "Deadlocks started after we added a new feature."** The new code acquires locks in a different order (Part 5). Fix: global lock ordering; also check for user input inside transactions (a prompt between BEGIN and COMMIT).

### 4.5 Data Modeling Cases

**Case A — "price history for reporting".** SCD 2 with half-open intervals; join facts on the interval; partial unique index `(product_id, valid_from)`; decide retention of old versions.

**Case B — "a product has multiple categories now".** 1NF violated the moment you add a second category column — restructure to a junction `product_categories(product_id, category_id)`. The senior answer connects this to the general rule: multi-valued attributes = a table, discovered *when the second value appears*.

**Case C — "events with heterogeneous payloads".** JSONB payload column + typed core columns; GIN index on the payload for filtering; or a type-discriminated child table for fields you must enforce with CHECKs. Name the trade: flexibility (JSONB) vs integrity (typed columns).

### 4.6 Analytics Cases

**Case A — retention definition dispute.** "Our retention dropped 20%!" — check the denominator and the definition (cohort vs rolling, active = order vs any event). Most disputes are definitional, not real. The senior move: one documented metric definition, owned by data engineering, with the SQL in reviewable models.

**Case B — funnel shows 110% conversion.** Over-counting: users counted at multiple steps or steps not sequenced (Part 10). Fix: per-user session-ordered step progression, `COUNT(DISTINCT user_id)`.

**Case C — "the dashboard is 3 hours stale".** Warehouse pipeline lag; decide freshness contract (T+1 vs real-time), then fix: incremental models, CDC, or streaming — with the *contract* agreed first.

### 4.7 Production Incident Cases

**Incident 1 — "customer table is gone".** Don't panic: stop writes, check for a delayed replica or PITR point; restore from backup to the last safe timestamp; verify counts/checksums; run the post-mortem (who had DROP, why no RLS/least privilege, why backups/RPO didn't protect the blast radius).

**Incident 2 — "every query is slow, nothing is at 100% CPU".** Classic lock storm or I/O saturation — check `pg_stat_activity` wait events, then `pg_locks` for the blocker; kill/rollback the blocker (carefully), add `lock_timeout`, then find why the blocker held locks (long transaction, remote call inside transaction).

**Incident 3 — "reads are inconsistent after adding replicas".** Read-after-write: routing fixed (pin sessions, route writes+recent reads to primary); lag monitored; the fix documented in the app's consistency contract.

**Incident 4 — "migration took 3 hours and locked the table".** The NOT NULL/ALTER TYPE trap (Part 11). Post-incident: expand-and-contract, CONCURRENTLY, NOT VALID+VALIDATE, chunked backfills as the permanent process.

### 4.8 Large-Scale Database Design Cases

**Case — design for 1 billion rows of orders (write-heavy, 10k QPS, read after write).**

- Schema: normalized core (Part 4), surrogate keys, constraints.
- Indexes: few, purposeful; `(customer_id, order_date DESC)` for the hot "my orders" query; no index bloat (partial indexes where possible).
- Partitioning: by month (Part 7) for manageability + pruning + fast archival.
- Concurrency: short transactions, atomic stock updates, idempotency keys on payment endpoints.
- Scale: primary + read replicas (writes stay single-source); read-after-write handled by routing rules; materialized marts for reporting (never run reports on the OLTP).
- Reliability: WAL archiving (RPO minutes), replicas (RTO seconds), restore drills, capacity trend for disk/WAL.
- What breaks at 100×: sharding becomes necessary — the shard key is `customer_id` (or `tenant_id`), designed *before* it's needed, because retrofitting shards is the most expensive migration in the book.

### 4.9 SQL Optimization Challenges

**Challenge 1 — "find duplicates in 100M rows".** GROUP BY canonical key + HAVING COUNT(*) > 1; for true duplicates on all columns, `GROUP BY col1, col2, ... HAVING COUNT(*) > 1`. Cost: one scan + hash/sort — unavoidable at that volume; sample first if you only need a rate.

**Challenge 2 — "top 3 per category, efficiently".** The ROW_NUMBER + CTE pattern ranks everything; for huge tables, per-group LIMIT via `LATERAL` (PostgreSQL) touches only the needed rows:

```sql
SELECT c.name AS category, p.name, p.price
FROM categories c
CROSS JOIN LATERAL (
    SELECT name, price FROM products
    WHERE category_id = c.category_id
    ORDER BY price DESC LIMIT 3
) p;
```

Index `(category_id, price DESC)` makes each LATERAL a small index seek.

**Challenge 3 — "delete 500M stale rows without downtime".** Chunked DELETE (keyset cursor, e.g., 50k per chunk, small transactions, throttle), with index bloat handled afterward (VACUUM); or partition-by-time + DROP PARTITION (Part 7) when the staleness is time-shaped; or archive-then-delete with a restore path.

### 4.10 Architecture Trade-off Problems

**Problem 1 — "normalize or not for our new orders API?"** 3NF default; denormalize only the *measured* hot read (e.g., precomputed `orders.total_amount` maintained in the write transaction — one place, atomic).

**Problem 2 — "SQL or NoSQL for our catalog?"** Relational integrity (categories, suppliers, products with variant hierarchies) + flexible queries → SQL (JSONB for the flexible parts). NoSQL justified only by genuinely different needs (write volume, schema-free documents at scale) with the trade-offs stated (no joins, eventual consistency).

**Problem 3 — "strong or eventual consistency for notifications?"** Counters/feeds: eventual is fine (define the staleness bound). Money/inventory: strong, always. The answer names *which operations* get which, not a blanket choice.

### 4.11 End-to-End Database System Design

The full design exercise — the "design Uber's database" of SQL. The framework:

1. **Requirements:** users, volume, read/write ratio, latency, consistency, geography, compliance.
2. **Schema:** entities → ER → 3NF → constraints → temporal/audit decisions.
3. **Indexes:** from the top-10 queries.
4. **Concurrency:** transactions, atomic updates, isolation needs, idempotency.
5. **Scale path:** replicas → partitioning → sharding, with the key chosen now.
6. **Reliability:** RPO/RTO, backups + drills, failover.
7. **Security:** least privilege, RLS, encryption, injection posture.
8. **Observability:** the metrics and alerts that would have caught today's incident.
9. **Failure modes:** name five things that can break and your mitigation.
10. **The 100× test:** what breaks, what's the plan?

---

## 5. Real-World Scenarios

### Scenario 1 — The 2 AM pager

Orders API p95 jumps to 9 s. Runbook: (1) check metrics — is it CPU/I/O/lock/network? (2) `pg_stat_activity`: one query in `wait_event = 'Lock'`, blocked by an idle-in-transaction session that has an open HTTP call inside it; (3) kill the idle session; (4) p95 recovers in seconds; (5) permanent fix: the app must not call HTTP inside transactions; add `idle_in_transaction_session_timeout` and a lock-wait alert. The lesson: the query wasn't slow — the *architecture* was.

### Scenario 2 — The report that returns different numbers than the finance team

Root cause: two definitions of "revenue" (status filters, cancelled handling, refunds, SCD join vs current price). Fix: one owned definition with the SQL in a versioned model, tests on both numbers, and a reconciliation query comparing the two paths daily until they converge.

### Scenario 3 — The migration that must not fail

Contract: zero downtime, 2 TB, rollback plan. Design: expand-and-contract (Part 11), CONCURRENTLY indexes, chunked backfill with `FOR UPDATE SKIP LOCKED`, NOT VALID + VALIDATE, feature-flag the new code path, monitor locks/lag, rollback = revert the flag + drop the new column. Game-day the migration on staging at production scale first.

---

## 6. Interview Questions

**Q1 (Intermediate).** Find all customers who ordered more than once in a single day, ordered by count descending. Write it two ways.

**Q2 (Advanced).** A query is fast on staging (1M rows) and slow in prod (1B rows) despite identical indexes. What are the five most likely causes, in order of probability, and how do you check each?

**Q3 (Advanced).** Design a "last N messages of a chat" query for a messaging system with 10M conversations. Schema, indexes, pagination, and the hot-path analysis.

**Q4 (Senior).** Your team wants to add a "recommendations" feature that does heavy computation per user. Walk through where that computation lives (SQL? app? separate service?), the consistency requirements, and the failure modes.

**Q5 (Senior).** Full system design: a ride-hailing app's database. Requirements: 1M riders, 100k drivers, 5M rides/month, city-scoped operations, real-time driver location, 99.95% availability.

### What a Strong Answer Should Mention

- **Q1:** GROUP BY `(customer_id, order_date::date)` + HAVING COUNT(*) > 1 ORDER BY count DESC; and a window variant (ROW_NUMBER over (customer, day)). Explain when GROUP BY vs DISTINCT vs window each fits.
- **Q2:** (1) stats stale → ANALYZE (check `reltuples`/last_analyze); (2) plan differs at scale (planner correctly picks a different plan — seq scan vs index is data-volume dependent); (3) bloat (n_dead_tup); (4) hardware (I/O, memory, work_mem spills — the 1B-row sort doesn't fit); (5) parameter sniffing/plan cache with skewed data. Evidence: EXPLAIN ANALYZE on prod, pg_stat_user_tables, pg_stat_activity during the run.
- **Q3:** `messages(conversation_id, message_id, sender_id, body, created_at)` PK `(conversation_id, message_id)` so the "last N" is a backward index seek on the PK — `WHERE conversation_id = :id ORDER BY message_id DESC LIMIT 20`; keyset cursor; the PK composite makes the hot query index-only-ish; partition messages by conversation_id if huge; the failure mode is a mega-conversation (hot partition) — plan for it.
- **Q4:** compute offline (batch, nightly/event-driven) into a precomputed recommendations table the app reads; consistency = eventual with a defined staleness; failure modes: stale recs (acceptable), compute pipeline lag, cold users (fallback recs), load spike from batch hitting the same DB (schedule/throttle); the senior answer never computes per-user recommendations synchronously in the request path.
- **Q5:** requirements → cities as the unit (drivers/rides/availability per city); schema: riders, drivers, rides, ride_events; hot path = ride creation (atomic claim of a driver, one transaction); driver location = high-frequency writes → separate store or batched updates (don't fight the DB with 1 Hz location writes per driver); analytics = warehouse (star schema on rides); scale: city-sharded or keyed by city (Part 9), replicas per region, failover with RPO/RTO; availability 99.95% = replicas + drills + monitoring; failure modes: hot city (capacity per city), driver claim race (atomic UPDATE), location stream backlog, region outage (multi-region). The quality is in naming the *contention and consistency choices*, not the table list.

---

## 7. Practice

**Level 1 — Understand.** Write the "customers with 2+ orders in one day" query (Q1 above) and explain the two approaches' differences.

**Level 2 — Apply.** Design the indexes for a chat system (Q3): the "last messages" query, the "unread count" query, and the "my conversations" query. Justify each index's column order.

**Level 3 — Think.** A deadlock report arrives: two transactions, both `UPDATE orders` then `UPDATE customers`. Reconstruct the interleaving that deadlocks, and explain the fix.

**Level 4 — Production.** Design the full solution for "inventory oversold during a flash sale" — schema, transaction, idempotency, capacity, and the monitoring that would alert you.

### Solutions

**L1:** (a) `SELECT customer_id, order_date::date AS day, COUNT(*) FROM orders GROUP BY customer_id, order_date::date HAVING COUNT(*) > 1 ORDER BY COUNT(*) DESC;` (b) window `ROW_NUMBER() OVER (PARTITION BY customer_id, order_date::date ORDER BY order_id)` then filter rn = 2. GROUP BY is the natural fit; the window version matters when you also need the row details.

**L2:** `(conversation_id, message_id)` composite PK serves last-N (backward seek + LIMIT); unread count = `WHERE conversation_id = :c AND message_id > :last_read` needs the same index (range on second column); "my conversations" = a `conversation_members(user_id, conversation_id, last_activity)` table with `(user_id, last_activity DESC)` index — never scan all messages. Column order follows the "equality first, then range/order" rule (Part 6).

**L3:** T1: `UPDATE orders WHERE order_id = 101` then `UPDATE customers WHERE customer_id = 1`; T2: `UPDATE customers WHERE customer_id = 1` then `UPDATE orders WHERE order_id = 101`. T1 holds the orders lock waiting for customers; T2 holds the customers lock waiting for orders — a cycle. Fix: global lock order (always customers → orders, or orders → customers everywhere) and `lock_timeout` + retry.

**L4:** flash sale = extreme contention on a few rows. Design: atomic conditional `UPDATE products SET stock = stock - :qty WHERE product_id = :id AND stock >= :qty` in a short transaction with the order insert; 0 rows → sold out, no oversell; idempotency key on the purchase so retries don't double-order; capacity: the hot row serializes by design — acceptable at flash-sale scale if the transaction is tiny (sub-ms), consider queueing per product or optimistic retry; monitoring: lock waits on products, deadlock rate, latency p95 of the purchase endpoint, sold-out rate; load test the flash scenario specifically. The senior layer: accept the serialization on the *single atomic statement* — it's the correct bottleneck — and measure whether it's fast enough.

---

## 8. Knowledge Check

1. Name the five steps of the performance loop.
2. Why does a giant customer make a query slow for that one value?
3. What is the correct way to model "price at the time of the sale"?
4. What is the atomic-statement pattern for seat booking, and why does it beat read-then-write?
5. What are the four bottleneck classes and their evidence sources?
6. What does the "100× test" ask?
7. Why does a viral post create a hot row, and what are three mitigations?
8. What is the fastest way to drop a month of a time-partitioned table?
9. Why does `idle in transaction` hurt production even when nothing is wrong?
10. What is the first thing to check when "the database is slow" and CPU is low?

### Answers

1. Observe → measure (EXPLAIN ANALYZE/metrics) → reproduce → identify (plan/wait events) → change one thing → measure → verify correctness → monitor.
2. Selectivity skew — the histogram can't represent it; the plan chosen for "one row" is wrong for "30% of the table"; needs stats, plan control, or tenant-specific handling.
3. SCD 2 dimension (valid_from/valid_to) joined with the half-open interval at the fact's date — never the current price.
4. `UPDATE ... SET stock = stock - :qty WHERE ... AND stock >= :qty` — the read+check+write happens atomically under one row lock; read-then-write races (lost updates).
5. CPU (plans, expressions), I/O (scans, bloat, WAL), lock (wait events, pg_locks), memory (work_mem spills, cache misses) — each verified with its own evidence.
6. What breaks when the data/workload grows 100× — and is there a plan (partition, shard, replicas) chosen *before* it breaks?
7. Millions of writes to one row serialize on its lock; mitigations: async/eventual counters (materialize separately), queue per post, partition by post, or accept and measure the serialization.
8. `DROP TABLE` / `DETACH` the partition — metadata-only, vs DELETE of millions of rows (WAL, locks, vacuum).
9. It pins MVCC versions (bloating the table, blocking vacuum) and holds locks — a hidden drag on the whole instance even when "idle".
10. Lock waits and I/O — check `pg_stat_activity` wait events before assuming a query problem; a "slow query" is often a *blocked* query.

---

## 9. Cheat Sheet

**The senior loop:** ask → hypothesize with mechanism → verify with evidence → change one thing → measure → verify correctness → monitor.

**The design framework:** requirements → schema → indexes → concurrency → scale path → reliability → security → observability → failure modes → 100× test.

**Patterns to know cold (15):** keyset pagination, top-N per group, running totals, dedup, anti-join, fan-out-safe aggregation, conditional aggregation, gap-and-island, calendar anchor, overlap detection, half-open intervals, recursive hierarchies, safe upsert, exactly-once, sargable ranges.

**Cases:** slow = changed-what + plan + wait events; per-value slowness = selectivity skew; daily slowness = schedule correlation; deadlocks = lock ordering; double-booking = atomic conditional UPDATE; history = SCD 2; funnel >100% = double counting; data "gone" = PITR + delayed replica + post-mortem; migration lock = NOT VALID/VALIDATE + CONCURRENTLY + chunks.

**Senior answers always name:** the mechanism, the evidence, the trade-off, and the failure mode — never just the fix.

> Next: Part 15 — Final Mastery: the end-to-end capabilities of a senior SQL engineer, plus the SQL Mastery Roadmap.
