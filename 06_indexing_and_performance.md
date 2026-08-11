# PART 6 — Indexing & Performance

> Prerequisite: Parts 1–5 (JOINs, GROUP BY, transactions, design).
> This Part is where "works fine in dev" meets production reality: why queries slow down as data grows, how indexes work, and how to read execution plans.

---

## 1. What You Will Learn

- Why indexes work (and when they don't): B-trees, hash, composite, covering, unique, partial, expression indexes; selectivity.
- How queries execute: parsing, planning, optimization, execution plans, scans, join algorithms.
- Reading and acting on `EXPLAIN` / `EXPLAIN ANALYZE`: cost, cardinality, join order, predicate pushdown, sargability, statistics.
- Performance engineering: slow-query diagnosis, N+1, big joins/aggregations, pagination, index tuning, caching, connection pooling.

After this Part you can take a slow query, explain *why* it's slow, and make it faster with evidence.

---

## 2. Why This Matters in the Real World

Every database horror story follows the same arc: it worked in staging, then the `orders` table hit 50 million rows and the app "suddenly" became slow. Nothing changed in the code. What changed is that the query plan flipped from "index lookup" to "full table scan".

The difference between an engineer who guesses ("add an index") and a senior engineer is the difference between trial and error and a systematic loop: **observe → measure → inspect the plan → change one thing → measure again**. This Part gives you the loop.

---

## 3. Mental Model

```text
Query text
   ↓ parse
   ↓ rewrite (optimizer transformations)
   ↓ plan (choose access paths + join order, using statistics)
   ↓ execute (scans, joins, sorts)
   ↓ rows out
```

An index is a sorted structure that lets the database answer "give me rows WHERE col = X" without reading every row. Think of a book's index vs reading the whole book.

```text
Without index: read all 50M rows, keep the ones that match     = seq scan
With index:    jump to the matching entries in sorted order    = index scan
```

---

## 4. Concepts

### 4.1 Why Indexes Work

A **B-tree index** on `orders(customer_id)` stores `(customer_id, row location)` sorted. Finding customer 42 costs O(log n) comparisons — a few dozen for millions of rows — instead of O(n).

```text
B-tree (simplified)
               [ 25 | 50 | 75 ]
              /     |     |     \
        [1..24] [26..49] [51..74] [76..]
        ↑ seek customer 42 → down the middle branch → leaf: (42, row ptr)
```

- **Index scan:** seek + read only matching rows.
- **Index-only scan:** the index itself contains everything the query needs (covering index) — no table access at all.
- **Bitmap scan:** the planner uses an index to build a bitmap of matching pages, then reads them (cheap when many rows match but still selective).

#### When indexes do NOT help

- Low selectivity: `WHERE status = 'pending'` where 80% of rows are pending → reading 80% of the table via index is *slower* than a seq scan (random I/O). The planner knows — that's why it chooses a seq scan. "Why isn't my index used?" → because it's cheaper not to.
- Functions on the column (non-sargable, below).
- Tables so small the planner ignores indexes (fine — no harm).
- Pattern searches with leading wildcard: `LIKE '%laptop%'` can't use a B-tree (needs trigram/full-text, Part 7).

### 4.2 Index Types

| Index | Use for | Notes |
|---|---|---|
| B-tree (default) | equality, ranges, ordering, prefix matching | the workhorse |
| Hash | equality only | rarely better than B-tree; B-tree does equality too |
| Composite | multi-column filters/ordering | column order matters |
| Covering | queries that need only the indexed columns | `INCLUDE` extra columns (PG) |
| Unique | enforce uniqueness + fast lookup | auto-created for PK/UNIQUE |
| Partial | index a subset of rows | `WHERE deleted_at IS NULL`, hot rows |
| Expression | index `LOWER(email)`, `(price * qty)` | must match the expression in the query |

### 4.3 Composite Indexes — column order is everything

```sql
CREATE INDEX idx_orders_cust_date ON orders (customer_id, order_date DESC);
```

Which queries can use it?

```sql
WHERE customer_id = 42                       -- ✓ prefix
WHERE customer_id = 42 AND order_date >= '2026-01-01'  -- ✓ prefix + range
ORDER BY customer_id, order_date             -- ✓ supplies the sort
WHERE order_date >= '2026-01-01'             -- ✗ can't use (skips first column)
```

**Rules:** put equality columns first, then the range/sort column; leading column(s) must be constrained. `(a, b)` index does NOT serve `WHERE b = ...`. When in doubt, remember: index columns read left to right like a phone book — you can't jump to the "B" section without the surname.

### 4.4 Covering Indexes

```sql
CREATE INDEX idx_orders_cust_total ON orders (customer_id) INCLUDE (total_amount);
```

If a query only needs `customer_id` and `total_amount`, the index alone answers it — **index-only scan**, zero table I/O. Especially valuable for frequently-run aggregation queries.

### 4.5 Unique, Partial, Expression Indexes

```sql
CREATE UNIQUE INDEX idx_products_name ON products (name);          -- uniqueness
CREATE UNIQUE INDEX idx_active_customers_email ON customers (email) WHERE deleted_at IS NULL;  -- partial
CREATE INDEX idx_products_lower_name ON products (LOWER(name));    -- expression
-- query must use LOWER(name) to hit it
```

Partial indexes shrink the index (faster, smaller) and enable "unique only among active rows". Expression indexes fix non-sargable queries *by indexing the expression* — but only when you control the query.

### 4.6 Index Selectivity

**Selectivity** = fraction of rows matched. High selectivity (few rows) → index wins. Low selectivity (many rows) → seq scan wins.

```text
WHERE customer_id = 42      -- 1 of 50M rows:  high selectivity → index
WHERE status = 'pending'    -- 30M of 50M rows: low selectivity → seq scan
```

Cardinality (distinct values) drives selectivity: `status` with 3 values is low-cardinality; `email` with millions of distinct values is high. The planner estimates all this from **statistics** (`ANALYZE`-collected histograms) — stale statistics produce bad plans (Part 7).

### 4.7 Query Execution Pipeline

1. **Parsing:** text → syntax tree.
2. **Rewriting:** views/CTEs expanded, rules applied.
3. **Planning:** for each table, candidate access paths (seq scan vs each index); for the join, candidate join orders and algorithms; cost each with statistics.
4. **Execution:** run the chosen plan.

The planner is an **optimizer**, not an oracle — it optimizes estimated cost. Wrong estimates (stale stats, correlated columns, unusual data) → wrong plans.

### 4.8 Scans

| Scan | When chosen |
|---|---|
| Seq scan | most rows match, small table, no useful index |
| Index scan | selective predicate |
| Index-only scan | covering index satisfies the query |
| Bitmap index scan | moderately selective (many index hits, avoids random I/O) |

### 4.9 Join Algorithms

| Algorithm | How | When |
|---|---|---|
| Nested Loop | for each outer row, probe inner (via index) | small outer × indexed inner — the common OLTP case |
| Hash Join | hash the smaller side, probe with the larger | equality joins on big unindexed sets |
| Merge Join | sort both sides, walk together | pre-sorted inputs, range joins |

```text
100 customers × 1,000 orders each:
  nested loop with index on orders.customer_id → 100 index probes (fast)
  hash join without index → build hash of customers (fast)
  nested loop without index → 100 × 100,000 scans (catastrophic)
```

**The insight:** "joins are slow" is wrong. *Unindexed* nested-loop joins are slow. The planner picks an algorithm based on estimates — your job is giving it the right indexes and statistics.

### 4.10 EXPLAIN

The tool that ends guessing:

```sql
EXPLAIN SELECT ... ;
-- shows the plan and estimated costs, does NOT run the query

EXPLAIN ANALYZE SELECT ... ;
-- actually runs it, shows real times + row counts vs estimates
```

Example output (simplified):

```text
Hash Join  (cost=100.00..2500.00 rows=50000 width=12)  (actual time=0.5..120.3 rows=50000)
  Hash Cond: (o.customer_id = c.customer_id)
  ->  Seq Scan on orders o  (cost=0.00..1500.00 rows=50000 width=8)
        Filter: (status = 'shipped')
  ->  Hash  (cost=50.00..50.00 rows=2000 width=8)
        ->  Seq Scan on customers c
```

Reading order: **bottom-up, right-to-left** — inner nodes feed outer nodes. What to look for:

1. `Seq Scan` on a big table with a selective `Filter` → missing index.
2. `actual rows` wildly different from `rows` (estimate) → stale statistics / correlated columns → `ANALYZE` or a different index strategy.
3. `Nested Loop` without an inner index → missing index on the join column.
4. `Sort` on a large result → might be avoidable with an index supplying order.
5. **Planning vs execution time** — planning time high: complex query, consider restructuring.

#### Cost estimation and cardinality

The `cost=` numbers are planner units (disk page reads + CPU work). What matters most is `rows=` — the estimate. A plan's correctness *as a plan* is only as good as its cardinality estimates.

**The classic interview question:** your `EXPLAIN` shows the planner picked a seq scan for `WHERE email = 'x'` despite the index. Possible causes: (a) statistics say almost all emails match (stale or wrong), (b) the table is small, (c) the column has a type mismatch (`::text` comparison), (d) the index isn't on the exact expression used.

### 4.11 Predicate Pushdown, Projection Pruning, Sargability

- **Predicate pushdown:** the planner pushes `WHERE` filters as early as possible (into scans, into joins) so fewer rows flow through. You can't force it directly — but you write filters that *can* be pushed (don't hide them in functions).
- **Projection pruning:** only reading the columns needed — which is why explicit column lists beat `SELECT *` (also at the storage level, especially columnar).
- **Sargability:** can a predicate use an index? A predicate is sargable when the column stands alone on one side of the comparison:

```sql
-- NOT sargable (function on column):
WHERE DATE(order_date) = '2026-02-11'
WHERE LOWER(name) = 'laptop'
WHERE price * 2 > 100

-- Sargable:
WHERE order_date >= '2026-02-11' AND order_date < '2026-02-12'
WHERE name = 'Laptop'
WHERE price > 50
```

The rule from Part 1, now with the *why*: the B-tree can only seek on the raw column values; wrapping the column hides the seek key.

### 4.12 Statistics

The planner's eyes. `ANALYZE` samples the table and stores distinct-count + histogram + most-common-values per column. Consequences:

- New big loads without `ANALYZE` → planner guesses → bad plans.
- Autovacuum runs ANALYZE periodically; heavy production loads sometimes need manual `ANALYZE` after bulk imports.
- Correlated columns (`country` strongly correlated with `region`) fool single-column statistics — extended statistics (`CREATE STATISTICS`) exist in modern PG for exactly this.

### 4.13 Query Rewriting

When the plan is bad despite good indexes and stats, rewrite the query to match reality:

- Replace `OR` across different columns with `UNION ALL` of two sargable predicates.
- Replace `NOT IN` with `NOT EXISTS`.
- Pre-aggregate in a CTE/derived table before joining (fan-out fix, Part 2).
- Replace scalar subqueries with joins where the plan shows repeated evaluation.
- Break one monster query into staged CTEs that the planner can handle — **measure** before and after; rewrite only with evidence.

---

## 5. SQL Performance Engineering

### 5.1 The Investigation Loop

```text
1. Observe      — which query, which environment, when
2. Measure      — EXPLAIN ANALYZE, timings, slow-query log
3. Reproduce    — same data volume, same parameters
4. Inspect plan — where do the rows go, what's the estimate vs actual
5. Identify     — scan? sort? N+1? lock? network?
6. Change ONE thing
7. Measure again
8. Verify correctness (same results!)
9. Monitor in production (did it stay fixed?)
```

### 5.2 Slow-Query Diagnosis

The diagnosis checklist:

- **Is it the query or the lock?** Check `pg_stat_activity` for `state = 'active'` vs `wait_event` — a "slow query" that's actually blocked on a lock needs a concurrency fix (Part 5), not an index.
- **Is it I/O or CPU?** A seq scan of a cold table is I/O; a giant sort is CPU/memory; check your monitoring.
- **Is the plan stable?** Same query, different plans across runs → statistics problem.
- **What changed?** Data volume? A new index that made writes slower? A new migration?

### 5.3 N+1 Queries

The ORM disease:

```text
1 query for 100 customers
+ 100 queries for each customer's orders   = 101 round trips (slow)
vs
1 query joining orders to customers        = 1 round trip (fast)
```

Detect: slow-query logs show hundreds of identical small queries in a burst. Fix: `JOIN`/`IN`/`GROUP BY` at the SQL level, or ORM `select_related`/`prefetch_related` — but the *correct* fix is usually a single aggregation query (Part 2–3). The network round-trip per query is the killer: 1 ms query × 100 round trips = 100 ms minimum, plus latency.

### 5.4 Large Joins and Aggregations

- Large joins: ensure join columns are indexed on the inner (probed) side; give the planner good stats; avoid joining at a finer grain than needed (aggregate first).
- Large aggregations: `GROUP BY` on a high-cardinality column does a sort or hash — a matching index can supply the order; pre-aggregate in the app/dw for repeated reports.
- Anything scanned repeatedly (same base table in multiple CTEs) → consider materialization or a temp table when the planner doesn't do it well.

### 5.5 Pagination Performance

- OFFSET is O(page × size) — deep pages degrade. Keyset (Part 2) is O(page size) with the right composite index: `WHERE (order_date, order_id) < (:d, :id) ORDER BY order_date DESC, order_id DESC LIMIT 20`, index `(order_date DESC, order_id DESC)`.
- "OFFSET with a large offset on an indexed column" is the #1 pagination surprise: the planner can use the index for ORDER BY but still walks and discards N rows.

### 5.6 Index Tuning

```text
Add index when:  WHERE/join/ORDER BY column, high selectivity, read-heavy
Don't add when:  table is small, column rarely filtered, write-heavy hot table
```

Every index costs: write amplification on INSERT/UPDATE/DELETE, storage, planner decision surface. 3–10 well-chosen indexes per OLTP table is normal; 30 is usually a smell. Use `pg_stat_user_indexes` (PG) to find unused indexes and drop them.

### 5.7 Query Caching

Layers: application cache (Redis), materialized views (Part 8), result caching (some DWs). Rules: cache *expensive stable* results, invalidate explicitly, never cache per-user volatile data blindly, and know that caching masks — rather than fixes — bad queries. The senior move: fix the query first, cache second.

### 5.8 Connection Pooling

Each open connection costs memory and backend resources; opening connections is expensive. Pools (PgBouncer, pgbouncer in transaction mode) reuse connections:

- Default `max_connections` (e.g., 100 in PG) is exhausted by 200 app instances × 5 connections each.
- Pool at the *application* layer (SQLAlchemy/HikariCP pools) and at the *server* layer (PgBouncer) for many small apps.
- Watch for: connection leaks (pool exhaustion), `idle in transaction` sessions (Part 5 — they pin old MVCC versions), and `max_connections` exhaustion symptoms.

### 5.9 Memory, CPU, I/O Bottlenecks

- **Memory:** `work_mem` per sort/hash — too low → sorts spill to disk (visible in EXPLAIN: `Sort Method: external merge Disk`). Too high across many concurrent queries → OOM risk. Right-size per workload, not per query.
- **CPU:** heavy expression evaluation, giant sorts/hashes, plan re-optimization.
- **I/O:** seq scans of cold data, index bloat, WAL-heavy writes. `shared_buffers` sizing matters; so does storage type (NVMe vs spinning disks) — "the database is slow" is often "the disk is slow".

---

## 6. Common Mistakes — Part 6

### Beginner Mistakes

- Adding indexes randomly until something "feels" faster.
- Indexing low-selectivity columns (`status`, `is_active`).
- Believing an index is used just because it exists.
- `SELECT *` everywhere (defeats covering indexes, transfers junk).

### Intermediate Mistakes

- Ignoring column order in composite indexes.
- Non-sargable predicates and wondering why the index is ignored.
- Not running `EXPLAIN ANALYZE` (estimates vs actual) and trusting cost numbers alone.
- Forgetting statistics after bulk loads.

### Senior Mistakes

- Indexing for every query the app "might" run → write slowdowns everywhere.
- Optimizing without measuring (the plan is the evidence).
- Caching to hide a bad query instead of fixing it.
- Not checking for lock waits when "queries are slow".
- Tuning for today's data volume instead of the plan's sensitivity to growth.

---

## 7. Real-World Scenarios

### Scenario 1 — Diagnose: "orders page went from 10 ms to 4 s"

```sql
EXPLAIN ANALYZE
SELECT order_id, total_amount
FROM orders
WHERE customer_id = 42
ORDER BY order_date DESC
LIMIT 20;
```

Plan shows `Seq Scan on orders (Filter: customer_id = 42)` + `Sort`. Fix:

```sql
CREATE INDEX idx_orders_customer_date ON orders (customer_id, order_date DESC);
```

Now: `Index Scan using idx_orders_customer_date` → index satisfies the WHERE *and* the ORDER BY → no sort, ~1 ms. One change, measured.

### Scenario 2 — Before vs After: monthly revenue

Before:

```sql
SELECT DATE_TRUNC('month', order_date), SUM(total_amount)
FROM orders
WHERE status = 'shipped'
GROUP BY 1;
```

Problem: seq scan of all orders, sort/hash for GROUP BY. After (index + covering):

```sql
CREATE INDEX idx_orders_status_date_total
    ON orders (status, order_date) INCLUDE (total_amount);

SELECT DATE_TRUNC('month', order_date), SUM(total_amount)
FROM orders
WHERE status = 'shipped'
GROUP BY 1;
```

Now: index-only scan (the index contains status, order_date, total_amount), grouped order preserved. The conditions: `status = 'shipped'` filters the scan; the group key `order_date` is the second column. Measure both to confirm.

### Scenario 3 — N+1 in the wild

App code: 100 products → 100 queries `SELECT COUNT(*) FROM reviews WHERE product_id = :p`. Fix:

```sql
SELECT product_id, COUNT(*) AS review_count
FROM reviews
GROUP BY product_id;
```

1 query. Index `(product_id)` makes the group-by scan small.

### Scenario 4 — The pagination trap

```sql
-- Deep page: OFFSET 900000 LIMIT 20  → 900,020 rows walked
SELECT ... FROM orders ORDER BY order_date DESC, order_id DESC LIMIT 20 OFFSET 900000;

-- Keyset: seeks straight to the anchor
WHERE (order_date, order_id) < (:d, :id) ORDER BY order_date DESC, order_id DESC LIMIT 20;
```

---

## 8. Interview Questions

**Q1 (Beginner).** What is an index and why does it make lookups faster?

**Q2 (Intermediate).** You have `INDEX (a, b)`. Which of these can use it: `WHERE a = 1`, `WHERE b = 1`, `WHERE a = 1 AND b > 5`, `ORDER BY a, b`? Explain.

**Q3 (Intermediate).** Why does the planner sometimes ignore an index? Give three reasons.

**Q4 (Advanced).** What is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`? You see `rows=100` estimate but `actual rows=1000000`. What's wrong and what do you do?

**Q5 (Senior).** A write-heavy table has 25 indexes. Sales drops when a new bulk import job runs. Diagnose, and design the fix (import strategy + index policy).

### What a Strong Answer Should Mention

- **Q1:** sorted lookup structure (B-tree); O(log n) seek instead of O(n) scan; trade-off of write overhead + storage.
- **Q2:** `WHERE a=1` ✓ (prefix); `WHERE b=1` ✗ (skips leading column); `WHERE a=1 AND b>5` ✓; `ORDER BY a,b` ✓ (supplies order). Then discuss adding a second index for b-only queries.
- **Q3:** low selectivity (planner prefers seq scan), non-sargable predicate, stale statistics, small table, type mismatch, expression mismatch.
- **Q4:** EXPLAIN plans only (estimates); ANALYZE runs and shows actuals. Estimate ≪ actual → bad statistics (run ANALYZE), correlated columns, or a missing index changing the assumed path; check what changed since stats were collected.
- **Q5:** indexes multiply write cost — each INSERT touches every index; the import multiplied writes. Fix: batch with COPY + drop/recreate non-essential indexes around big loads, use partial indexes, prune unused indexes (pg_stat_user_indexes), and keep indexes that serve the top queries only.

---

## 9. Practice

**Level 1 — Understand.** Write the CREATE INDEX statements for these three queries, explaining your composite choices:

```sql
SELECT * FROM orders WHERE customer_id = :c ORDER BY order_date DESC LIMIT 10;
SELECT * FROM order_items WHERE product_id = :p;
SELECT country, COUNT(*) FROM customers GROUP BY country;
```

**Level 2 — Apply.** Write the `EXPLAIN ANALYZE` diagnosis loop for "reports get slower every month, but only after the 1st of the month".

**Level 3 — Think.** `WHERE price * quantity > 1000` never uses the index on `(price, quantity)`. Why? Rewrite sargably, or explain the correct index (expression index) and its caveats.

**Level 4 — Production.** A search endpoint paginates with OFFSET 50000. Redesign with keyset pagination: the exact query, the index, and the API contract change.

### Solutions

**L1:**

```sql
CREATE INDEX idx_orders_cust_date ON orders (customer_id, order_date DESC);
CREATE INDEX idx_order_items_product ON order_items (product_id);
CREATE INDEX idx_customers_country ON customers (country);
```

The first serves the filter and the sort (no separate Sort step); the others match the join/filter and group keys. `GROUP BY country` can use the index to avoid the sort.

**L2:** observe that reports run right after the monthly batch load. Measure with EXPLAIN ANALYZE. Likely findings: (a) stats stale after the big load → `ANALYZE`; (b) plan flipped to seq scan because the table grew past the planner's index threshold → verify stats, possibly add/refresh extended stats; (c) bloat from the load → `VACUUM (ANALYZE)` after load. Change one thing, measure, monitor next month.

**L3:** the predicate wraps both columns in an expression — the B-tree can't seek on the computed value. Options: expression index `(price * quantity)` (query must match exactly; index grows with expression complexity), or rewrite the query so the filter is on a single indexed column (`WHERE price > 1000/quantity` — usually not useful), or store a precomputed `line_total` column (denormalization with a maintenance story, Part 4). The interview-winning answer: recognize the expression index and its exact-match requirement.

**L4:**

```sql
-- Query:
SELECT order_id, order_date
FROM orders
WHERE (order_date, order_id) < (:last_date, :last_id)
ORDER BY order_date DESC, order_id DESC
LIMIT 20;

-- Index:
CREATE INDEX idx_orders_date_id ON orders (order_date DESC, order_id DESC);

-- API: response includes the last row's (order_date, order_id) as the next cursor;
-- no page numbers; backward pagination mirrors with > and ASC.
```

---

## 10. Knowledge Check

1. Why is a seq scan sometimes *faster* than using an index?
2. What does "leading column" mean for a composite index?
3. What is an index-only scan and what makes it possible?
4. What is sargability? Give a sargable and non-sargable form of "orders on 2026-02-11".
5. What do the `rows=` numbers in EXPLAIN represent, and why do they matter?
6. Name the three join algorithms and when each shines.
7. What is the N+1 problem?
8. Why does every index slow down writes?
9. What is `work_mem` and what happens when it's too small?
10. You see `wait_event` on a query instead of CPU time — what does that tell you?

### Answers

1. If a large fraction of rows match (low selectivity), the index's random I/O costs more than a linear scan; the planner estimates this.
2. Queries must constrain columns from the left of the index definition to use it.
3. A scan that reads only the index because it contains all needed columns (covering index, INCLUDE columns).
4. A predicate the index can seek on, i.e., the raw column on one side; `WHERE order_date >= '2026-02-11' AND order_date < '2026-02-12'` vs `WHERE DATE(order_date) = '2026-02-11'`.
5. Planner's estimated row counts (cardinality); the whole plan quality hangs on them.
6. Nested loop (small outer + indexed inner), hash join (equality on big unindexed sets), merge join (pre-sorted inputs).
7. One query plus a query per row of the result — usually from ORM lazy loading; fixed with joins/aggregation.
8. Every write must maintain the index structure (extra I/O + CPU); more indexes = more write amplification.
9. Per-operation memory budget for sorts/hashes; too small → spills to disk (external merge), much slower.
10. It's not CPU-bound — it's blocked (lock wait) or waiting on I/O/network; investigate locking and storage before touching the query.

---

## 11. Cheat Sheet

**Investigation loop:** observe → measure (EXPLAIN ANALYZE) → reproduce → inspect plan → change one thing → measure → verify → monitor.

**Index design:** equality columns first, then range/sort; composite `(a, b)` ≠ `(b, a)`; covering indexes with INCLUDE; partial for hot subsets; expression indexes must match the query exactly; check selectivity before indexing.

**Plan reading:** bottom-up, right-to-left; Seq Scan + Filter on big table = missing index; actual ≫ estimate = stale stats; Nested Loop without index = index the join column; Sort = consider index-supplied order; look at `wait_event` first (lock vs I/O vs CPU).

**Sargability:** keep the column alone; `WHERE col >= x AND col < y` over `DATE(col) = x`; `NOT IN` → `NOT EXISTS`.

**Writes & indexes:** every index taxes writes; prune with `pg_stat_user_indexes`; bulk loads → COPY, consider dropping indexes during massive imports.

**Scaling reality:** 10k rows — anything works; 10M — design matters; 1B — architecture (Part 9, 12). Optimize with data, not intuition.

**Senior takeaways:** the planner is only as smart as its statistics; "add an index" is a hypothesis, EXPLAIN is the evidence; measure twice, change once.

> Next: Part 7 — Advanced Database Internals: storage engines, WAL, MVCC internals, vacuum, advanced index types, and partitioning.
