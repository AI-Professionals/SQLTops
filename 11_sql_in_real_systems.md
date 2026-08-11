# PART 11 — SQL in Real Systems

> Prerequisite: Parts 1–10. This Part is the "software engineering" view of SQL: how applications talk to databases, the query patterns production code actually uses, how to observe a database, and how to evolve schemas without downtime.

---

## 1. What You Will Learn

- Application–database architecture: ORMs vs raw SQL, query builders, prepared statements, connection pooling, transactions across services.
- Production query patterns: pagination, search, filtering, sorting, bulk operations, upserts, idempotency, auditability.
- Observability: query logging, slow-query logs, metrics, tracing, lock/connection/replication monitoring.
- Migration & schema evolution: versioning, backward-compatible changes, zero-downtime migrations, expand-and-contract, large-table migrations.

---

## 2. Why This Matters in the Real World

Two failure modes define this Part:

1. **The ORM trap:** a framework hides the SQL so well that nobody knows the queries it generates — until a `SELECT *` with a 4-table join fires on every page load at 1M users.
2. **The migration trap:** "add a NOT NULL column to orders" — a one-liner in dev, but on a 500 GB table it locks writes for an hour. Production schema changes are *operations*, not code edits.

Plus: you cannot fix what you cannot see. Observability is how a slow query becomes a five-minute fix instead of a two-day fire.

---

## 3. Mental Model

```text
Application (service/API)
   │  ORM / query builder / raw SQL
   │  prepared statements + connection pool
   ▼
Database
   │  transactions, indexes, constraints
   │  ← observability: logs, metrics, plans, wait events
   ▼
Schema evolution: migrate version 1 → 2 → 3 without downtime
```

Two contracts matter: **the app's contract with the DB** (queries, transactions, pool behavior) and **the DB's contract with time** (migrations that never break running code).

---

## 4. Concepts

### 4.1 ORM vs Raw SQL

| | ORM | Raw SQL |
|---|---|---|
| Productivity | fast CRUD, no SQL written | slower, full control |
| Performance | unpredictable queries, N+1 risk | you write exactly what runs |
| Complexity | hides joins/transactions | explicit |
| Safety | parameterizes by default | your responsibility |
| Best for | standard CRUD apps | hot paths, analytics, complex queries |

The production reality is a **hybrid**: ORM for CRUD, raw SQL (or query builder) for the 5% of queries that matter. The senior rule: every query that appears in the slow-query log or touches hot data deserves a look at what's actually being executed — enable query logging and read the generated SQL.

**N+1 (from Part 6), now concretely:** ORM lazy loading fires one query per related object. Fixes: eager loading (`select_related`/`prefetch_related`), `JOIN` in a custom query, or `IN` batching. Detect via logs: a burst of 200 identical queries.

### 4.2 Query Builders

A middle layer (SQLAlchemy Core, Knex, jOOQ): SQL expressed in code, generated safely, without the ORM's object magic. Good for dynamic filters (search endpoints) while keeping parameterization. Still code — review what it generates.

### 4.3 Prepared Statements

Send the statement once, then parameters:

```text
PREPARE:  "SELECT * FROM orders WHERE customer_id = ?"   (compiled once)
EXECUTE:  with (42)   → reused plan
```

- Server-side prepared statements avoid re-parsing/re-planning every call.
- **The trap:** with bind parameters, the planner can't use the *value* to estimate selectivity → it may choose a generic plan that's wrong for specific values (the classic `WHERE customer_id = 1` vs `= 999999` problem). Most pools/ORM use "client-side prepared + inline", or PG 12+ auto-prepares after repeated calls.
- SQL injection defense is a side benefit, but the *performance* reason is plan caching.

### 4.4 Connection Pools

From Part 6: opening connections is expensive; pools reuse them. Production rules:

- Pool *above* the database (app-side pool, then PgBouncer/ProxySQL in front of the DB).
- Size pools to `max_connections` carefully — each connection is a backend process (PG) or thread (MySQL) with memory cost.
- Watch for **connection leaks** (unreleased connections → pool exhaustion → app outage) — always `try/finally` release.
- `idle in transaction` sessions (opened, never committed) pin MVCC versions (Part 5) and block vacuum — kill or timeout them.

### 4.5 Transactions Across Services

A transaction cannot span multiple databases/services — the DB transaction only covers one database. Patterns for multi-service consistency:

- **Outbox pattern** (from Part 9): write the event in the *same* transaction as the data change; a relay publishes it. Atomic locally, reliable eventually.
- **Sagas:** per-service transactions with compensating actions; document the failure paths.
- **Idempotency keys:** the caller sends a key; the service processes the operation once even if retried (see below).

**The senior principle:** never hold a DB transaction open while waiting on external calls (HTTP, message broker) — a remote call inside a transaction extends lock/MVCC-version lifetime to the network timeout.

### 4.6 Production Query Patterns

#### Pagination (recap, applied)

- API: keyset/seek pagination (Part 2) with the composite index — the cursor IS the last row's sort key.
- Admin UIs / small tables: offset is fine.

#### Search

- `ILIKE '%x%'` → trigram GIN index (Part 7).
- Full-text (`to_tsvector`/`@@`) for real search; consider dedicated search engines (Elasticsearch, Typesense) only when relevance/scale demands it — the DB is often enough.
- Always: pagination, ranking, and highlighting decisions before scaling up.

#### Filtering and Sorting

- Dynamic filters (API query params) are the classic query-builder case; always parameterize, always allow-list sortable columns (never interpolate a column name from user input into ORDER BY — injection via identifiers).
- Sorts need index support or a bounded result; sorting an unindexed 10M-row set on every request is a design bug.

#### Bulk Operations

- Multi-row INSERT/COPY (Part 3) with batching; single-statement updates with `WHERE ... IN (batch)`.
- **Chunked processing for big tables:** process in batches of e.g. 5,000 with a keyset-style cursor inside the loop — long-running single transactions are dangerous (locks, bloat, vacuum blocking).

#### Upserts (recap)

- `INSERT ... ON CONFLICT DO UPDATE` with `IS DISTINCT FROM` guards (Part 3); idempotent by key.

#### Idempotency

The property that re-running an operation produces the same result. Patterns:

- **Unique constraint as the guard:** insert with a natural key / client-generated idempotency key; `ON CONFLICT DO NOTHING` or update.
- **Exactly-once via DB:** `INSERT INTO payments (idempotency_key, ...) VALUES (:key, ...) ON CONFLICT (idempotency_key) DO NOTHING RETURNING ...` — retries of a network failure return the original row, not a duplicate payment.
- Idempotency is how you make retries safe — and retries are how you survive flaky networks. Every endpoint that *writes* should be idempotent in production.

#### Auditability

- Who/what/when on every write: audit tables via triggers (Part 4), `created_by`/`updated_by` columns, or event logs.
- Compliance wants: append-only audit trails, tamper-evident storage, retention policy.
- Production debugging wants: the ability to answer "what changed this row, when, and why" — without it, incident post-mortems stall.

### 4.7 Observability

You can't tune what you can't see. The observability stack:

#### Query Logging

- PostgreSQL `log_statement` (all/some/ddl) — expensive at full volume, so scope it: `log_min_duration_statement` logs only slow statements.
- Application-side query logging (ORM SQL logs in dev; sample in prod).

#### Slow-Query Logs

The #1 tool:

```sql
-- PostgreSQL
ALTER SYSTEM SET log_min_duration_statement = 1000;   -- log queries > 1s
```

Then: triage queue — read the slow query, EXPLAIN ANALYZE it, fix the index/query, verify, monitor. A slow-query log without a review process is just noise.

#### Metrics

The golden signals per database: queries/sec, latency percentiles (p50/p95/p99), connections in use, active vs idle transactions, lock waits, deadlocks, replication lag, cache hit ratio, WAL generation rate, disk I/O and space. Collect with Prometheus + postgres_exporter (or cloud equivalents) — alert on the *symptoms of danger*, not just CPU.

#### Query Tracing

Correlate app requests with DB queries: OpenTelemetry instrumentation across the stack (trace IDs propagated into DB sessions via `SET application_name`/session variables). The trace answers "which endpoint caused that 4-second query?" — without it, slow queries float around with no owner.

#### Lock Monitoring

```sql
-- PostgreSQL: who is blocking whom
SELECT pid, state, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE state <> 'idle';
```

Lock storms look like "the database is slow"; they're a *blocking* problem (Part 5). Alert on `wait_event_type = 'Lock'` durations.

#### Connection & Replication Monitoring

- Connections: pool saturation, leaked connections, idle-in-transaction.
- Replication: `replay_lag` (Part 9) — alert on it, or dashboards silently lie.

#### Capacity Monitoring

Growth of tables, indexes, bloat, disk space, WAL — the "we will run out of disk in 11 days" prediction is a simple query on `pg_stat_*` + a growth-rate calculation. Capacity is a *prediction* discipline: track the trend, not just the level.

### 4.8 Migration & Schema Evolution

#### Versioning

Migrations are ordered, versioned, repeatable-once files:

```text
001_create_customers.sql
002_create_orders.sql
003_add_orders_status_index.sql
```

Tools: Flyway, Liquibase, Alembic, Django migrations, Prisma. Rules: one migration = one atomic change; migrations are immutable once shipped (fix forward, never edit history); migrations run in CI and staging exactly as production.

#### Backward-Compatible Changes

The cardinal rule: **old code must keep working while new code deploys.** Deploys are rolling — both versions run simultaneously for minutes.

| Safe (additive) | Dangerous (breaking) |
|---|---|
| ADD column (nullable / with default) | ADD NOT NULL column to a big table |
| CREATE index (concurrently in PG) | DROP column still used by old code |
| CREATE new table | RENAME table/column |
| ADD new constraint (validate later) | CHANGE column type |
| INSERT-only new behavior | DELETE data |

#### Zero-Downtime Migrations — expand-and-contract

The canonical pattern:

```text
Phase 1 — EXPAND:
    add the new column (nullable), backfill it in batches,
    deploy code that writes BOTH old and new, reads new
Phase 2 — SWITCH:
    deploy code that reads/writes only the new column
Phase 3 — CONTRACT:
    drop the old column in a maintenance window (or never — see below)
```

```sql
-- Phase 1
ALTER TABLE orders ADD COLUMN customer_uuid UUID;         -- fast, nullable
-- backfill in batches (NOT one giant UPDATE):
UPDATE orders SET customer_uuid = u.uuid
FROM customers u WHERE u.customer_id = orders.customer_id
  AND orders.customer_uuid IS NULL
LIMIT 50000;   -- repeat until done (chunked!)
```

**The NOT NULL trap:**

```sql
-- DANGEROUS on a 500 GB table: PG 11+ rewrites the table; older versions lock
ALTER TABLE orders ALTER COLUMN customer_uuid SET NOT NULL;

-- SAFE: add the constraint without scanning existing rows, validate later
ALTER TABLE orders ADD CONSTRAINT orders_customer_uuid_nn
    CHECK (customer_uuid IS NOT NULL) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT orders_customer_uuid_nn;
-- VALIDATE scans but does NOT lock out writers
```

#### Large-Table Migrations

- **Indexes:** `CREATE INDEX CONCURRENTLY` (PG) — builds without blocking writes; never plain CREATE INDEX on hot tables.
- **Data backfills:** chunked, keyset-cursor loops with small transactions; sleep/throttle between chunks to keep the WAL and I/O sane; monitor progress.
- **Rewrites** (type changes, VACUUM FULL, CLUSTER): use `pg_repack`-style tools that swap the table under the hood with a log of concurrent changes — never `ALTER TYPE` on a hot 10 TB table without a strategy.
- **New column with default:** PG 11+ fast (no rewrite) for constant defaults; expressions still rewrite — avoid `ADD COLUMN x bigint DEFAULT nextval(...)` on huge tables.

#### Migration runbooks

Every migration: backup verified → tested on staging with production-sized data → monitored in prod → rollback plan (the expand phase is naturally reversible: drop the new column; the contract phase is not — that's why you contract last and only after old code is gone).

---

## 5. Common Mistakes — Part 11

### Beginner Mistakes

- ORM-generated queries never inspected (N+1, `SELECT *`).
- No connection pool, or a pool sized larger than `max_connections`.
- Migrations written and run only in dev.

### Intermediate Mistakes

- `ADD COLUMN ... SET NOT NULL` on a big table → hours of downtime.
- Backfilling 500M rows in one transaction (locks, bloat, WAL explosion).
- Slow-query logs enabled but nobody reads them.

### Senior Mistakes

- Remote calls inside DB transactions (locking everything while awaiting HTTP).
- Contracting (dropping old columns) before old code is fully gone.
- Migration history edited/rebased after shipping (irreproducible databases).
- No idempotency on write endpoints, then "retry" causes duplicate payments.

---

## 6. Real-World Scenarios

### Scenario 1 — Migrating `customer_id` → `customer_uuid` (expand-and-contract)

Phases as above: add nullable UUID column (fast), chunked backfill from customers, code deploys to write both/read new, validate constraint NOT VALID, switch reads, then contract in a window. Indexes built CONCURRENTLY. Rollback = stop at expand, drop column.

### Scenario 2 — The endpoint that double-charged

Payment API without idempotency; a timeout caused the client to retry; two payments created. Fix:

```sql
INSERT INTO payments (idempotency_key, order_id, amount, method)
VALUES (:idem_key, :order_id, :amount, :method)
ON CONFLICT (idempotency_key) DO NOTHING
RETURNING payment_id, amount;
```

Retries return the *original* payment row (RETURNING yields nothing on conflict — so the app re-SELECTs by idempotency key) → exactly-once semantics.

### Scenario 3 — "Database is slow" at 2 PM daily

Investigation: metrics show no CPU, but `pg_stat_activity` shows 40 sessions in `wait_event = 'Lock'`. Root cause: a 3 PM batch job updates `orders` while the app reads it; plus one app transaction does an HTTP call *inside* a transaction, holding locks for 30 seconds. Fixes: batch job chunks and uses `lock_timeout`; the app moves the HTTP call outside the transaction. Query was fine; the *architecture* was the bug — exactly why observability distinguishes lock waits from query slowness.

### Scenario 4 — Safe index for the hot table

```sql
-- Never: CREATE INDEX idx_orders_x ON orders(x);   -- blocks writes for minutes/hours
-- Always, in production:
CREATE INDEX CONCURRENTLY idx_orders_x ON orders(x);
```

---

## 7. Interview Questions

**Q1 (Beginner).** Why do applications use connection pools?

**Q2 (Intermediate).** Your ORM generates an N+1 query pattern. How do you detect and fix it?

**Q3 (Advanced).** Explain expand-and-contract with a concrete example and why the phases are ordered that way.

**Q4 (Advanced).** What makes a write endpoint idempotent, and how do you implement it in SQL?

**Q5 (Senior).** A migration must add a `NOT NULL` column with a default to a 2 TB table. Design the migration for zero downtime, and list the monitoring/rollback plan.

### What a Strong Answer Should Mention

- **Q1:** connection setup is expensive (handshake, backend memory); pools reuse connections, bound concurrency, protect `max_connections`; leaks and idle-in-transaction are the pool's failure modes.
- **Q2:** enable query logging / ORM SQL logging, see bursts of identical queries; fix with eager loading or a JOIN/aggregation; verify via logs after the change.
- **Q3:** expand (add nullable column + backfill + dual-write), switch (deploy code using new), contract (drop old) — ordered so every step is reversible and old code always works; contracting before old code is gone breaks rolling deploys.
- **Q4:** client sends a key; DB uniqueness enforces once-only: `ON CONFLICT DO NOTHING` + RETURNING or a re-select by key; retries become safe because the key pins the operation to its first outcome.
- **Q5:** add column without rewrite where possible (`ADD COLUMN ... DEFAULT` PG 11+ fast path, else nullable + chunked backfill + NOT VALID constraint + VALIDATE); build indexes CONCURRENTLY; monitor lock waits and replication lag; rollback = drop the column (expand phase is reversible); contract only after both code versions are gone.

---

## 8. Practice

**Level 1 — Understand.** List three things that happen on every `SELECT` when the app uses a pool + prepared statements.

**Level 2 — Apply.** Write the chunked backfill loop (pseudo-SQL) for setting `orders.customer_uuid` from `customers.uuid` on a 200M-row table.

**Level 3 — Think.** An endpoint updates a customer's address. Two rapid requests with the same payload arrive (network retry). Without idempotency, what can happen? Design the fix.

**Level 4 — Production.** Design the observability setup for a PostgreSQL-backed service: which metrics, which alerts, and the runbook for a slow-query alert.

### Solutions

**L1:** (1) the pool hands out a live connection (no new backend); (2) the statement is parsed/planned once (prepared) and executed with bind values; (3) the result rows return to the app, with the connection returned to the pool on completion.

**L2:**

```sql
-- Loop (in app or procedure), keyset-style:
SELECT o.order_id
FROM orders o
JOIN customers u ON u.customer_id = o.customer_id
WHERE o.customer_uuid IS NULL
  AND o.order_id > :last_id
ORDER BY o.order_id
LIMIT 50000
FOR UPDATE SKIP LOCKED;      -- skip rows another chunk is processing

UPDATE orders SET customer_uuid = u.uuid
FROM customers u
WHERE u.customer_id = orders.customer_id
  AND orders.customer_uuid IS NULL
  AND orders.order_id > :last_id
  AND orders.order_id <= :next_id;
-- small transactions, throttle between chunks, monitor lock waits
```

**L3:** both requests read the old address, both write their (identical) value — actually harmless here because payloads are equal, BUT if the first request also triggers a side effect (notification, downstream sync), it can fire twice. General answer: idempotency key + unique constraint + ON CONFLICT DO NOTHING; side effects must be tied to the same transaction (outbox) or gated by the idempotency check.

**L4:** metrics — QPS + latency percentiles per endpoint, connections in use vs max, active/idle-in-transaction, lock wait events, deadlocks, replication lag, cache hit ratio, WAL rate, disk growth trend. Alerts — p95 latency > 500ms for 5 min, connections > 80% of max, lock waits sustained, replication lag > 30s, disk > 80%. Slow-query runbook: read `log_min_duration_statement` output → EXPLAIN ANALYZE → classify (missing index / bad stats / lock wait / N+1) → one change → measure → verify correctness → monitor for regression.

---

## 9. Knowledge Check

1. When is raw SQL justified over an ORM?
2. What is N+1 and its three fixes?
3. What do prepared statements optimize, and what's their selectivity trap?
4. Why should you never hold a transaction open during a remote call?
5. What is an outbox pattern and what problem does it solve?
6. What is an idempotency key and how does SQL enforce it?
7. Name the four PostgreSQL wait/state categories you should monitor.
8. What does `CREATE INDEX CONCURRENTLY` do and when do you need it?
9. Why is `ADD COLUMN ... SET NOT NULL` dangerous on a large table, and what's the safe alternative?
10. Why must the contract phase come last?

### Answers

1. Hot paths, complex queries, or anywhere the ORM generates unpredictable SQL; the 5% of queries behind most latency.
2. One query per related row (lazy loading); fixes: eager loading, JOIN/custom query, IN batching.
3. Reuse parse/plan across executions; with bind params the planner can't use the specific value's selectivity, so a generic plan can be wrong for skewed values.
4. Locks and MVCC versions live until commit — a remote call inside a transaction holds them for the network timeout, blocking other writers and vacuum.
5. Writing an event to an outbox table in the *same transaction* as the data change, then a relay publishes it — reliable propagation without distributed transactions.
6. A client-supplied unique key; the DB enforces it with a unique constraint + ON CONFLICT DO NOTHING, making retries safe.
7. active (CPU/query), wait_event Lock (blocking), wait_event I/O (disk), idle in transaction (leaks/long snapshots).
8. Builds an index without taking a write-blocking lock — the standard way to index hot production tables.
9. Rewrites/locks the table (long write block); safe path: nullable column + chunked backfill + `ADD CONSTRAINT ... NOT VALID` + `VALIDATE`.
10. Dropping old columns/tables breaks still-running old code during rolling deploys — contract only after both versions are confirmed gone.

---

## 10. Cheat Sheet

**App–DB:** ORM for CRUD, raw SQL for hot paths; read generated SQL; prepared statements for plan reuse (mind value-skew); pools sized below `max_connections`; never remote-call inside a transaction; outbox for cross-service consistency.

**Query patterns:** keyset pagination; trigram/full-text for search; parameterize everything, allow-list identifiers; batch writes; upsert with `IS DISTINCT FROM` guards; idempotency keys + ON CONFLICT DO NOTHING for exactly-once writes; audit trails for who/what/when.

**Observability:** slow-query log → triage → fix → verify; metrics (latency percentiles, connections, locks, lag, cache hits, disk trend); tracing to tie queries to endpoints; lock monitoring distinguishes blocked from slow.

**Migrations:** versioned, immutable, tested; additive first; expand-and-contract for any breaking change; `CONCURRENTLY` for indexes; chunked backfills; NOT VALID + VALIDATE for NOT NULL; contract last, rollback first.

**Senior takeaways:** most production SQL problems are architecture problems (pools, transactions, idempotency) wearing query-shaped masks; the migration that succeeds quietly is the best kind — it's invisible because it was designed to be; observability turns incidents into tickets.

> Next: Part 12 — Senior SQL Engineering: advanced problem solving, performance architecture, and architecture trade-offs.
