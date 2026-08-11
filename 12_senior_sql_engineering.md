# PART 12 — Senior SQL Engineering

> Prerequisite: Parts 1–11. This Part is where you stop solving *queries* and start solving *systems*: hard problems, performance architecture, database architecture, reliability, and engineering trade-offs.

---

## 1. What You Will Learn

- Advanced query problem solving: complex joins, recursive/graph-like queries, temporal and hierarchical queries, deduplication, slowly changing data, complex business rules.
- Performance architecture: workload analysis, read/write optimization, index strategy, plan stability, capacity planning, caching, bottleneck analysis.
- Database architecture: single DB, read/write separation, replication, distributed, sharding, multi-region, multi-tenant.
- Reliability engineering: failure modes, failover, disaster recovery, consistency, backup validation, recovery testing, zero-downtime operations.
- Senior-level data modeling: modeling for scale, analytics, transactions, temporal/event-based modeling, data lifecycle, retention.
- SQL engineering trade-offs: normalize vs denormalize, SQL vs app logic, SQL vs NoSQL, OLTP vs OLAP, vertical vs horizontal, strong vs eventual, read vs write optimization, simplicity vs performance.

---

## 2. Why This Matters in the Real World

Senior engineers are paid for **judgment**: knowing which problem is real, which trade-off is worth it, and which architecture survives contact with production. The queries in this Part are the hard ones teams actually meet (hierarchies, temporal logic, dedup at scale, business rules that don't fit a JOIN). The architecture sections are about the *reasoning* behind choices you'll defend in design reviews and interviews.

---

## 3. Mental Model

```text
Junior:  "Can SQL do this?"        → writes the query
Mid:     "What's the best query?"  → plans, indexes, EXPLAIN
Senior:  "Should this be SQL at all?
          What's the workload?
          What breaks at 100×?
          What's the failure mode?" → designs the system
```

Every problem in this Part has a *process*: state the constraint, enumerate options, pick by measured evidence, document the trade-off.

---

## 4. Concepts

### 4.1 Advanced Query Problem Solving

#### Complex Joins

When the answer needs multiple fan-outs, pre-aggregate at the right grain (Part 2's fan-out lesson, now automatic): aggregate the fact side first, then join.

```sql
-- "Revenue and item count per customer for 2026" — no double counting
SELECT c.name,
       COALESCE(f.revenue, 0) AS revenue,
       COALESCE(f.items, 0)   AS items
FROM customers c
LEFT JOIN (
    SELECT o.customer_id,
           SUM(oi.quantity * oi.unit_price) AS revenue,
           SUM(oi.quantity)                 AS items
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_date >= '2026-01-01' AND o.order_date < '2027-01-01'
    GROUP BY o.customer_id
) f ON f.customer_id = c.customer_id;
```

#### Recursive & Graph-like Queries

Trees and graphs via recursive CTEs (Part 3). Senior extensions:

- **Cycle safety:** carry a path array, check `node = ANY(path)` to stop loops.
- **Ordered traversal:** post-order/DFS via the depth and ordering columns.
- **Graph queries beyond trees:** adjacency recursion with direction, shortest-path via `WITH RECURSIVE` + breadth-first (`ORDER BY depth`), or `pgRouting`/`age` extensions for real graph workloads.

```sql
WITH RECURSIVE org AS (
    SELECT employee_id, name, manager_id, 1 AS depth, ARRAY[employee_id] AS path
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.employee_id, e.name, e.manager_id, org.depth + 1, org.path || e.employee_id
    FROM employees e
    JOIN org ON e.manager_id = org.employee_id
    WHERE NOT e.employee_id = ANY(org.path)   -- cycle guard
)
SELECT * FROM org;
```

#### Temporal Queries

Three temporal problems, one toolkit (half-open intervals from Part 4):

1. **Point-in-time state:** "price on Feb 11" — `valid_from <= :d AND (valid_to IS NULL OR valid_to > :d)`.
2. **Overlap detection:** "appointments that overlap" — the interval overlap predicate `a.start < b.end AND a.end > b.start`; the classic "if they overlap, find all pairs" query.
3. **State at the time of each fact:** join facts to the SCD version valid at the fact's date (Part 10).

#### Hierarchical Queries

Adjacency list + recursive CTE covers most. Senior considerations: materialized paths for deep trees, closure tables for heavy-read trees (Part 4), and **the depth limit** — unbounded recursion is a correctness and performance question, not just a syntax one.

#### Deduplication at Scale

Beyond the ROW_NUMBER pattern (Part 10): fuzzy/near-duplicate detection (customers "John Smith" vs "J Smith" at the same address) uses canonicalization + grouping:

```sql
-- Canonical key: normalized email
SELECT LOWER(TRIM(email)) AS canon_email, COUNT(*), ARRAY_AGG(customer_id)
FROM customers
GROUP BY canon_email
HAVING COUNT(*) > 1;
```

Fuzzy matching (Levenshtein, `pg_trgm` similarity, `soundex`) is a *candidate-generation* problem: block by an exact-ish key (zip code, birthdate), then score within blocks — never O(n²) against the whole table.

#### Slowly Changing Data

SCD 1 vs 2 decisions (Part 10) plus the operational question: **who owns the "current" view?** Common pattern: `dim_customers` with `is_current` flag + partial unique index (`UNIQUE (customer_key) WHERE is_current`), keeping the history rows joinable.

#### Complex Business Rules

Rules that resist declarative expression (approval chains, credit limits, seat availability) live in a stack:

```text
Constraints (never violated)  ← hard invariants
Triggers (rare, atomic rules) ← enforced on every write path
App logic (flows, workflows)  ← policy, state machines
```

The senior question is always *where does the rule live*, decided by volatility and criticality, not by "the DB can do it".

### 4.2 Performance Architecture

#### Workload Analysis

Before tuning anything: classify the workload.

| Dimension | Question |
|---|---|
| Read vs write ratio | 95/5 vs 50/50 changes everything (indexes vs write path) |
| Query mix | few hot queries vs long tail (index for the few) |
| Concurrency | many small vs few huge |
| Freshness | real-time vs batch-report tolerances |
| Growth | 10× data in a year? plan the plan, not the index |

#### Read/Write Optimization

- Read-heavy: covering indexes, materialized views, read replicas, caches.
- Write-heavy: fewer indexes, batching, avoiding pointless rewrites (`IS DISTINCT FROM` guards), partition/archive hot tables, `work_mem` for sorts.
- Mixed: separate the read path (replicas/marts) from the write path instead of compromising both.

#### Index Strategy

The strategy is a *portfolio*, not a pile:

1. List the top queries by frequency × cost (from slow-query logs + metrics).
2. Design indexes for the top of the list; each index serves ≥1 hot query.
3. Drop unused indexes (`pg_stat_user_indexes`).
4. Revisit quarterly as the workload drifts.

#### Query-Plan Stability

Plans that flip with statistics cause "it was fine yesterday" incidents. Levers: keep statistics fresh (autovacuum/ANALYZE discipline), avoid letting one skewed value dominate (`WHERE customer_id = 1` = giant customer → planner picks seq scan → app crawls), use `SET LOCAL`/`plan_cache_mode` deliberately, and for truly volatile cases, pin plans (Oracle outlines, PG hints via extensions — **last resort**, with review).

#### Capacity Planning

Project: rows/GB per table, growth rate, index growth, WAL rate, disk, connections, replica lag headroom. The output is a *date* ("at this growth, disk runs out 2026-09-14") — then decisions (partition, archive, bigger disk) happen calmly, not in an incident.

#### Caching Strategy

Cache layers: app-memory, Redis, materialized views, CDN. Rules: cache reads you've *measured* expensive; invalidate explicitly; keep the cache consistent enough for the freshness contract (Part 11); never cache to hide a query you could fix; always design for cache misses (cold start = DB absorbs the load).

#### Bottleneck Analysis

```text
CPU?   → expression eval, sorts, hash joins, plan issues
I/O?   → seq scans on cold data, bloat, WAL, checkpoint spikes
Lock?  → blocking queries, hot rows, long transactions
Memory?→ work_mem spills, buffer cache misses
Network?→ chatty apps, N+1, unbatched loads
```

Measure first (`pg_stat_database`, `pg_stat_activity` wait events, OS metrics), then fix the *actual* bottleneck — fixing the second bottleneck first changes nothing.

### 4.3 Database Architecture

The architecture menu, in order of complexity — each rung is a *decision with evidence*, not a ladder to climb:

| Architecture | When | Costs |
|---|---|---|
| Single database | most systems, forever | none beyond tuning |
| Read replicas | reads outgrow one node | lag, read-after-write complexity |
| Partitioning | table too big to manage | pruning discipline, partition maintenance |
| Replicated + partitioned | big OLTP | ops surface |
| Sharding | capacity beyond one server | key design, cross-shard tax |
| Distributed SQL | need scale + strong consistency | engine complexity, cost |
| Multi-region | global latency/DR requirements | replication strategy, physics |

**Multi-tenant architecture** (from Part 4/8): shared schema + tenant_id + RLS for most SaaS; schema/database-per-tenant for high-value tenants with isolation/compliance needs; hybrid (a tier of dedicated tenants) as a pragmatic middle.

**Multi-region:** reads local (async replicas per region), writes primary-region (or per-region leaders with conflict policy), failover region with RPO/RTO declared (Part 9).

### 4.4 Reliability Engineering

#### Failure Modes

Enumerate what can actually happen — then design for each:

| Failure | Design |
|---|---|
| Server dies | replicas, failover (Part 8) |
| Disk fills / corrupts | monitoring, backups, RAID/managed disks |
| Bad migration / DROP | PITR, delayed replica, runbook |
| Slow query / lock storm | timeouts, queue, kill-switch |
| Traffic spike | read replicas, caching, load shedding |
| Region outage | multi-region replicas/backups |

#### Failover & DR Discipline

- **Backup validation** is scheduled, not aspirational: restore to scratch monthly.
- **Recovery testing** (game days): kill the primary, measure RTO; restore from backup, verify RPO; document the results and the gaps.
- **Consistency:** after any recovery, verify row counts, checksums/`amcheck`, and spot-check business invariants before resuming traffic.

#### Zero-Downtime Operations

- Deploys: expand-and-contract migrations (Part 11), rolling code deploys, feature flags for risky behavior.
- Maintenance: index rebuilds via CONCURRENTLY, vacuum scheduling, partition attach/detach off-peak.
- The culture: every operation is reversible or has a runbook; nothing is "just run this".

### 4.5 Senior-Level Data Modeling

- **For scale:** shard/partition keys chosen for the top queries (Part 9); write path free of hot rows.
- **For analytics:** star-schema marts fed from a raw layer (Part 10); time as first-class (SCD, valid intervals).
- **For transactions:** 3NF + constraints as the invariant layer (Part 4); short transactions; no remote calls inside them.
- **Temporal modeling:** history is a requirement, not an afterthought — the "current state" table plus a history table, or SCD 2, decided per entity by who queries history.
- **Event-based modeling:** events as the source of truth (append-only `events` table), current state as a projection (materialized/derived) — the event-sourcing view that makes analytics, auditing, and replay natural.
- **Data lifecycle:** retention classes (hot/archive/delete) with automation, not ad-hoc cleanup; archival to object storage with the restore path *tested*.

### 4.6 SQL Engineering Trade-offs

Every decision is a trade — name the thing you're giving up:

| Trade-off | Decision rule |
|---|---|
| Normalize vs denormalize | 3NF default; denormalize specific hot reads with a sync mechanism (Part 4) |
| SQL vs app logic | invariants → SQL; policy/flow → app (Part 8) |
| SQL vs NoSQL | relational integrity + flexible queries → SQL; extreme write scale, flexible documents, no joins → NoSQL (but most "NoSQL needed" cases aren't) |
| OLTP vs OLAP | separate systems for separate workloads (Part 10) |
| Vertical vs horizontal scale | vertical first (simpler); horizontal when provably needed (Part 9) |
| Strong vs eventual consistency | money/inventory → strong; content/counters → eventual; per-operation (Part 9) |
| Read vs write optimization | index strategy, replicas vs write path; you can't win both on one schema |
| Simplicity vs performance | default to simple; optimize only with evidence — complexity is a tax you pay forever |

**The senior test for any proposal:** what breaks? what does it cost to operate? what happens at 10× the data? what's the rollback?

---

## 5. Common Mistakes — Part 12

### Senior Mistakes (the whole class is about them)

- Solving a workload problem with a query when it's an architecture problem (and vice versa).
- Premature sharding/distributed SQL before replicas/partitioning were exhausted.
- Capacity planning as an incident, not a trend.
- Backup "strategy" with no restore drill.
- Optimizing the read path while the write path silently rots (or the reverse).
- Choosing a "simple" single server while the workload requires it — simplicity is a *choice with a price*, not a default virtue.

---

## 6. Real-World Scenarios

### Scenario 1 — The hierarchy that broke the ORM

SaaS org chart with 50k employees, 12 levels deep, "show my whole reporting line and everyone under me". ORM recursive calls = 50k queries. Fix: recursive CTE + index on `manager_id`; response built in one query; cycle guard added because a data import once created a loop. Measurement: 2,000 queries → 1.

### Scenario 2 — Plan flip at 2 PM

`WHERE customer_id = 1` (the mega-tenant) flipped to seq scan after ANALYZE updated stats. Impact: 12 s p95. Fixes: statistics kept fresh; the hot tenant's queries use the tenant-scoped index path; plan pinned via `SET LOCAL enable_seqscan = off` for that one query with a review note — the pragmatic "plan stability" play (documented, scoped, monitored).

### Scenario 3 — The capacity date

Monthly disk growth trend says 100% in 9 weeks. Decision before the incident: partition `events` by month (drops old months), archive 2025 to object storage, add a disk alert at 70%. No incident occurred — that's the point of the discipline.

### Scenario 4 — Game day

Monthly drill: promote replica → app reconnects → RTO 90 s measured; restore from backup to a timestamp → RPO 12 min measured (WAL archiving gap found and fixed). The drill found the gap *before* the incident.

---

## 7. Interview Questions

**Q1 (Intermediate).** Write a query for "find all pairs of orders from the same customer where one was placed within 7 days of another". What's the complexity and how would you index it?

**Q2 (Advanced).** Your query is slow only for one customer (the largest one). Diagnose and give three mitigation options with their trade-offs.

**Q3 (Advanced).** Model "a product's price at any historical moment" and write the query for revenue in a month using the then-valid prices.

**Q4 (Senior).** Walk through designing a multi-tenant SaaS database for 10M users from scratch — schema, indexing, isolation, scaling path, and the two most likely failure modes.

**Q5 (Senior).** When do you reject a "just add an index" fix, and what do you propose instead?

### What a Strong Answer Should Mention

- **Q1:** self-join on `o1.customer_id = o2.customer_id AND o2.order_date BETWEEN o1.order_date AND o1.order_date + 7` with `o1.order_id < o2.order_id` to halve pairs; index `(customer_id, order_date)`; O(pairs per customer), which is bounded by the join selectivity, not O(n²) on all orders.
- **Q2:** selectivity skew — the planner's histogram can't predict the giant customer; options: extended statistics, plan pinning (hints) scoped to the query, separate handling of the hot tenant (dedicated route), or shard/partition redesign; each with its cost, chosen by measurement.
- **Q3:** `product_prices` SCD 2 (valid_from/valid_to); revenue join: `oi.date BETWEEN pp.valid_from AND COALESCE(pp.valid_to - 1, ...)` — a real half-open join, careful with NULL valid_to; mention index `(product_id, valid_from)`.
- **Q4:** shared schema + tenant_id + RLS; leading-tenant indexes; outbox for events; replicas → partitioning → sharding by tenant as the scale path; failure modes: cross-tenant leak (RLS + tests) and one giant tenant (shard-key skew, capacity per tenant).
- **Q5:** when the plan shows the query is fine and the problem is locking, stats, network, or architecture — the index is a hypothesis, and the answer must come from the plan and the workload, not habit.

---

## 8. Practice

**Level 1 — Understand.** Classify the workload of an e-commerce checkout system (queries per second, read/write ratio, freshness needs) and name the first three bottlenecks to watch.

**Level 2 — Apply.** Write the overlap-detection query: appointments `(appointment_id, customer_id, start_time, end_time)` — find all pairs of appointments for the same customer that overlap.

**Level 3 — Think.** Design an index strategy for "top 20 products by revenue per category per week" on a 500M-row order_items table. What's aggregated where, and what's the query shape?

**Level 4 — Production.** A 2 AM incident: the DB is at 100% I/O, `pg_stat_activity` shows one query scanning a 2 TB table. You're on call. Write your runbook steps in order.

### Solutions

**L1:** checkout = write-heavy OLTP with hot rows (products.stock), short transactions, low freshness tolerance; bottlenecks: hot-row contention on stock, write amplification from indexes, lock waits around checkout, replica lag if reads split. First three monitors: lock waits/deadlocks, write latency p95, stock-row contention.

**L2:**

```sql
SELECT a1.appointment_id, a2.appointment_id, a1.customer_id
FROM appointments a1
JOIN appointments a2
  ON a1.customer_id = a2.customer_id
 AND a1.appointment_id < a2.appointment_id
 AND a1.start_time < a2.end_time
 AND a1.end_time > a2.start_time;
```

Index `(customer_id, start_time)`; the overlap predicate `a.start < b.end AND a.end > b.start` is the standard interval test.

**L3:** the report pre-aggregates in a nightly job: `INSERT INTO mart_weekly (category_id, week, product_id, revenue) SELECT ... GROUP BY category_id, week, product_id` (star-schema mart); query `ORDER BY revenue DESC LIMIT 20` per category uses the mart's `(category_id, week, revenue DESC)` index. The 500M-row source is scanned once nightly, never by the live query. This is the answer the interviewer wants: don't index your way out of a scan you can avoid — build the mart.

**L4:** (1) confirm scope — check `pg_stat_activity` for the query and its duration; (2) decide: cancel the query (`pg_cancel_backend`) if it's a runaway, after checking it isn't a critical report; (3) if it was a legitimate query, reduce its impact — statement timeout, work_mem, throttle; (4) investigate root cause after the fire: EXPLAIN ANALYZE the query, check stats freshness, check for a missing index or a plan flip; (5) fix with one change and re-measure; (6) write the post-mortem: detection gap (why did we find out at 2 AM?), prevention (alert on scan-heavy queries), and the monitoring change.

---

## 9. Knowledge Check

1. What does "pre-aggregate before joining" prevent?
2. How do you make a recursive CTE cycle-safe?
3. What is the standard interval-overlap predicate?
4. Why is the shard key "the architecture" in a sharded system?
5. Name the four bottleneck classes and one fix each.
6. What is plan stability and why does it matter?
7. What does a capacity plan produce (concretely)?
8. Why is backup validation a scheduled activity?
9. What is the difference between modeling for analytics and modeling for transactions?
10. Give the decision rule for "normalize vs denormalize" and "SQL vs NoSQL".

### Answers

1. The fan-out/double-counting bug — aggregating the fact side to one row per key before joining.
2. A `path` array accumulated per branch, checked with `NOT node = ANY(path)`.
3. `a.start < b.end AND a.end > b.start`.
4. Every hot query's fate — single-shard vs fan-out — is decided by whether it includes the shard key; wrong keys mean permanent cross-shard taxes.
5. CPU (fewer expressions, better plans), I/O (indexes, bloat control), locks (shorter transactions, timeouts), memory (work_mem, buffer cache).
6. The property that a query's plan stays efficient as statistics change; flips cause sudden slowdowns; maintained with fresh stats and deliberate plan control.
7. A projection with a date: "at this growth, disk/CPU/connections run out on <date>" — the trigger for calm capacity decisions.
8. Because untested restores are broken restores — the drill is the only way to know RPO/RTO actually hold.
9. Transactions: 3NF, constraints, short writes. Analytics: denormalized star marts, time-versioned dimensions, scan-friendly partitioning.
10. Normalize by default, denormalize specific hot reads with a sync mechanism; choose SQL when integrity/joins/flexible queries matter and NoSQL only for genuinely different workloads (extreme scale, document models) — with evidence.

---

## 10. Cheat Sheet

**Hard problems:** pre-aggregate before joining; recursive CTEs + cycle guards; half-open intervals for all temporal logic; overlap = `a.start < b.end AND a.end > b.start`; dedup via canonical keys + block-then-score; rules live in constraints → triggers → app, in that order.

**Performance architecture:** classify the workload first; index strategy = portfolio for the top queries; plan stability via fresh stats (hints last resort); capacity = trend → date; cache measured-expensive reads; bottleneck first (CPU/I/O/lock/memory), measured not guessed.

**Architecture menu:** single → replicas → partitioning → sharding → distributed → multi-region; each rung needs evidence; multi-tenant = shared schema + RLS for most.

**Reliability:** enumerate failure modes; restore drills on a schedule; game days measure RTO/RPO; zero-downtime = reversible operations + runbooks.

**Trade-offs:** state what you give up — every choice has a price; default to simple, optimize with evidence.

**Senior takeaways:** the question isn't "can SQL do this" but "should this system be built this way"; architecture decisions are trade-offs with owners and dates; the best engineers prevent incidents with discipline (drills, capacity trends, plan stability) rather than heroics.

> Next: Part 13 — SQL Dialects & Ecosystem: PostgreSQL, MySQL, SQL Server, Oracle, SQLite, and cloud warehouses.
