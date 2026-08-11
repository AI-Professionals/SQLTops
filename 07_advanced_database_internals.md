# PART 7 — Advanced Database Internals

> Prerequisite: Parts 5–6 (transactions/MVCC, indexes, plans).
> This Part goes under the hood: how data is stored, how the engine survives crashes, how MVCC is implemented, how advanced index types work, and how partitioning scales tables.

---

## 1. What You Will Learn

- Storage engines: pages, blocks, heap storage, B-trees, write-ahead logging, buffer management.
- Database internals: the optimizer, transaction logs, checkpoints, MVCC internals, vacuum/garbage collection, statistics, background workers.
- Advanced indexing: clustered, bitmap, full-text, spatial, BRIN, GIN/GiST, index-only scans.
- Partitioning: range, list, hash, composite, pruning, maintenance, partitioning vs sharding.

After this Part you understand *why* databases behave the way they do — bloat, checkpoints, index types — and can make informed storage/index/partition decisions.

---

## 2. Why This Matters in the Real World

Three production mysteries that are *only* explainable with internals:

1. "We deleted half the table but it didn't get smaller" — MVCC + vacuum bloat.
2. "The database stalls for a few seconds every day at the same time" — checkpoint spikes.
3. "A 10 GB table with the right index still scans everything" — heap/index organization and how `SELECT *` forces table access.

Senior engineers don't just write SQL — they understand what the database does with it, so they can predict behavior instead of being surprised by it.

---

## 3. Mental Model

```text
SQL query
   → planner (statistics + cost model)
   → executor (scans via buffer cache)
        ↓
Storage: heap (row data) + indexes (B-trees) + WAL (crash safety)
        ↓
Background: vacuum, autovacuum, checkpointer, stats collector, WAL writer
```

```text
                ┌─────────────┐
                │  Buffer cache │ ← shared memory, hot pages live here
                └──────┬──────┘
                       │ eviction
                ┌──────▼──────┐
                │   Heap       │  row data in 8 KB pages (PostgreSQL)
                │   Indexes    │  B-trees: key → row pointer
                │   WAL        │  append-only log, fsync'd on COMMIT
                └─────────────┘
```

---

## 4. Concepts

### 4.1 Storage Engine Concepts

#### Pages and Blocks

- Data is stored in fixed-size **pages** (8 KB in PostgreSQL; 16 KB in MySQL InnoDB default) — read and written as a unit. A table = a sequence of pages.
- Every page has a header and row slots; rows live inside pages, possibly spanning via TOAST for large values (PostgreSQL stores big values out-of-line automatically).

#### Heap Storage

- Tables are **heaps**: rows are appended, not ordered. The heap is what a seq scan reads page by page.
- Indexes point to rows via `(page, offset)` — **item pointers**. When a row is updated under MVCC, the heap keeps both versions; an index entry may be updated to point at the new version.

#### B-trees (index side)

- The index B-tree stores (key, item pointer) sorted. Balanced: all leaves at the same depth → O(log n) lookup, range scans via leaf linkage.
- Updates that change the indexed key delete + insert index entries (write amplification). The *fill factor* leaves slack for in-place updates.

#### Write-Ahead Logging (WAL)

The durability machinery:

```text
COMMIT → append the transaction's changes to WAL → fsync WAL → reply "committed"
        (only then can the data page be dirty in memory, flushed later)
```

- If the server crashes, replay WAL to restore all committed work — **durability** (Part 5).
- WAL is sequential append → fast even on slow disks; data pages get written later in batches.
- PostgreSQL WAL is also the basis of streaming replication (Part 9).

#### Buffer/Cache Management

- Shared buffer cache: recently used pages live in memory; the executor reads through it. Cache hit = no disk I/O.
- Cache misses → read from OS/page cache/disk; cache eviction → dirty pages written back.
- **Tuning insight:** `shared_buffers` too small → more physical I/O; too large → swapping. `work_mem` (Part 6) is separate and per-operation. Sequential scans can be cached (or use `effective_io_concurrency` for parallel prefetch).

### 4.2 Database Internals

#### Query Optimizer Internals

- Enumerates plans: access paths × join orders × join algorithms, pruned by cost estimates from statistics (Part 6).
- **Join order:** the planner picks orders by estimated size (smallest first usually) — it can reorder your written order freely.
- Limits: cost model approximations, single-column stats (unless extended stats), no correlation awareness by default. That's why weird data → weird plans.

#### Transaction Logs and Checkpoints

- WAL grows continuously; **checkpoints** flush all dirty buffers to disk and truncate old WAL.
- Checkpoint frequency is a trade-off: frequent → short crash recovery but more I/O spikes; infrequent → longer recovery, WAL grows.
- The "daily 2-second stall": a checkpoint dumping many dirty pages at once. Mitigations: tune `checkpoint_timeout`/`max_wal_size`, spread writes, faster storage, `full_page_writes` trade-offs.

#### MVCC Internals (PostgreSQL)

- Row versions carry `xmin` (creating tx) / `xmax` (deleting/updating tx) + a commit status (in `pg_xact`).
- Visibility: is the creating tx committed before my snapshot and the deleting tx not visible? → visible.
- **Vacuum/garbage collection:** dead row versions must be removed. `VACUUM` scans pages, removes versions invisible to *all* running snapshots, updates the free space map.
- **Autovacuum:** background worker that decides when to run (dead-tuple thresholds). If it falls behind → **bloat**: tables grow, seq scans get slower, `VACUUM FULL` (rewrites the table, exclusive lock) becomes necessary.
- Long transactions block vacuum from reclaiming (their snapshot may still need old versions) — Part 5's warning, now with mechanism.

#### Statistics Collection

- `ANALYZE` samples rows → per-column: distinct counts, most-common values, histogram bounds.
- Autovacuum runs ANALYZE after threshold-worthy changes. Extended statistics (`CREATE STATISTICS`) capture cross-column correlations when single-column stats mislead the planner.

#### Background Workers

PostgreSQL runs: autovacuum launcher/workers, checkpointer, WAL writer, background writer (proactive page flushes), stats collector, logical replication workers, parallel query workers. The set differs per engine — but every serious engine has its own equivalent crew, and "database does nothing" is never true: the crew is always working.

### 4.3 Advanced Indexing

#### Clustered Indexes

- MySQL/InnoDB: the table *is* an index — rows physically ordered by the PK (a clustered index on PK). Secondary indexes store PK values as row pointers. One clustered index per table (that's the PK); secondary lookups are two-step (secondary → PK → row).
- PostgreSQL: no clustered tables (heap + indexes; `CLUSTER` is a one-time physical reorder, not maintained).
- Practical: choosing a PK affects write pattern — a random-UUID PK in InnoDB scatters inserts (page splits); sequential keys cluster writes. In PostgreSQL the effect is weaker (heap append), but index bloat on random keys still matters.

#### Bitmap Indexes

- One bit per row, per distinct value; used for low-cardinality multi-condition queries in analytical engines (Oracle, Redshift). PostgreSQL uses "bitmap scans" (a *technique* over B-trees, not a bitmap index type).

#### Full-Text Indexes

- `LIKE '%x%'` can't use a B-tree; full-text search is a different structure (inverted index):

```sql
-- PostgreSQL
CREATE INDEX idx_products_fts ON products USING GIN (to_tsvector('english', name || ' ' || COALESCE(description, '')));

SELECT name FROM products
WHERE to_tsvector('english', name || ' ' || COALESCE(description, ''))
      @@ to_tsquery('english', 'laptop & wireless');
```

- Normalizes words (stemming), supports ranking. For `LIKE '%...%'` on plain text, use `pg_trgm` GIN indexes (trigram matching) — the standard production answer for substring search.

#### Spatial Indexes

- GiST in PostgreSQL (R-tree style): `ST_DWithin(location, point, radius)` on `geometry` (PostGIS). Range/geometry queries that a B-tree can't express. K-nearest with `ORDER BY location <-> point`.

#### BRIN (Block Range Index)

- Stores min/max per block *range* instead of per row → tiny index, ideal for naturally sorted columns (time-series `created_at`):

```sql
CREATE INDEX idx_events_created_brin ON events USING BRIN (created_at);
```

- Huge win on append-only tables (logs, events, IoT): thousands of times smaller than B-tree, and range queries skip whole ranges. Wrong when data isn't physically correlated with the column order (random writes).

#### GIN / GiST-style indexes

- **GIN** (Generalized Inverted Index): for array/JSON containment, full-text, trigram — "value contains element" lookups (`metadata @> '{"tags":["sale"]}'`).
- **GiST**: for geometry, ranges, and general "similarity/overlap" predicates.
- Think of them as index *frameworks* — the operator class defines what's indexed and what queries can use it.

#### Index-Only Scans (recap with internals)

If the query needs only indexed columns, the executor reads index pages only. The heap visibility map (a per-page bitmap of "all versions visible") lets it skip heap checks — that's why `VACUUM` (which maintains the visibility map) also enables index-only scans.

### 4.4 Partitioning

#### What Is It?

Splitting one logical table into multiple physical storage units, queried as one.

```sql
-- Range partitioning (PostgreSQL declarative)
CREATE TABLE events (
    event_id   BIGSERIAL,
    event_time TIMESTAMPTZ NOT NULL,
    payload    JSONB
) PARTITION BY RANGE (event_time);

CREATE TABLE events_2026_01 PARTITION OF events FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE events_2026_02 PARTITION OF events FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');
-- ... one partition per month
```

| Type | Splits by | Best for |
|---|---|---|
| Range | value ranges (`RANGE (order_date)`) | time series, dates, numeric ranges |
| List | discrete values (`LIST (country)`) | regions, statuses, tenants |
| Hash | hash of the key (`HASH (customer_id)`) | evenly spreading writes across partitions |
| Composite | multiple dimensions (`RANGE (created_at) PARTITION BY LIST (region)`) | large multi-dimension tables |

#### Partition Pruning

The query planner skips partitions that can't contain matching rows:

```sql
SELECT * FROM events WHERE event_time >= '2026-02-01' AND event_time < '2026-03-01';
-- touches only events_2026_02
```

Pruning works when the partition key is constrained. Query without a partition-key filter → scans **all** partitions (worse than a single table — this is the #1 partitioning mistake).

#### Partition Maintenance

- **Fast drops:** `DROP TABLE events_2026_01` (or `DETACH`) deletes a month instantly — vs `DELETE` of 50M rows (long lock, bloat, WAL). This is the #1 reason to partition time series.
- **Rolling windows:** detach old partitions, archive them (storage layer), attach fresh ones.
- **Auto-creation:** monthly partitions must be created *before* data arrives — a scheduled job or cron; a missing partition = insert error.
- Constraints: partitioning doesn't replace indexes — each partition needs its own indexes (PG 11+ supports indexes on the parent that propagate).
- Locking: `ATTACH`/`DETACH` take locks; do maintenance outside peak hours or use `ATTACH PARTITION ... VALIDATE` patterns.

#### Partitioning vs Sharding

The two are constantly confused. They are orthogonal:

| | Partitioning | Sharding |
|---|---|---|
| What splits | a table within one database | the *database* across servers |
| Why | manageability, pruning, drops | scale beyond one machine |
| Query visibility | transparent — one table | app must route by shard key |
| Transactions | normal | cross-shard = distributed (Part 9) |
| When | 100M+ rows with a natural key | capacity beyond a single server |

```text
Partitioning: one server, many physical tables under one logical name
Sharding:    many servers, each holding a subset of rows (often partitioned too)
```

**The production sequence:** indexes → partitioning → read replicas → sharding. Most systems never need sharding; nearly all time-series systems need partitioning.

---

## 5. Common Mistakes — Part 7

### Beginner Mistakes

- Expecting a `DELETE` to shrink the file (MVCC → it grows until vacuum).
- Querying a partitioned table without the partition key in the WHERE (full scan of all partitions).
- Assuming "partitioning = performance" — it's mostly *manageability*; pruning is the performance part, and it requires the right filter.

### Intermediate Mistakes

- Forgetting to create future partitions (downtime at month rollover).
- BRIN on random-order data (useless).
- Indexes not created per-partition in older PG versions.
- Not running ANALYZE on new partitions (planner sees empty stats → bad plans).

### Senior Mistakes

- Choosing hash partitioning to "balance load" without a plan for pruning — hash partitions are *all* scanned when the key isn't constrained.
- Sharding before partitioning/replicas were exhausted (complexity is a cost).
- Ignoring autovacuum lag until bloat makes every query slow (monitor it!).

---

## 6. Real-World Scenarios

### Scenario 1 — Events table at 500M rows/year

```sql
-- Partition by month; BRIN on the time column within each partition; GIN on payload
CREATE TABLE events (...) PARTITION BY RANGE (event_time);
-- monthly partitions via cron (CREATE TABLE ... PARTITION OF ... FOR VALUES FROM ...)

-- Dropping a month = instant
DROP TABLE events_2025_12;

-- Queries always constrain event_time → pruning
SELECT COUNT(*) FROM events
WHERE event_time >= '2026-01-01' AND event_time < '2026-02-01';
```

### Scenario 2 — Diagnose "we deleted rows but the table is still huge"

Symptoms: `DELETE` of 80% of `orders`; size unchanged; seq scans slowing down. Mechanism: dead row versions + bloat; autovacuum lagging or blocked by long transactions. Fixes: let autovacuum catch up, or `VACUUM (FULL, ANALYZE)` in a maintenance window (rewrites the table; exclusive lock); then keep transactions short and monitor bloat (`pg_stat_user_tables.n_dead_tup`).

### Scenario 3 — Substring search on product names

```sql
CREATE EXTENSION pg_trgm;
CREATE INDEX idx_products_name_trgm ON products USING GIN (name gin_trgm_ops);

-- Now LIKE '%laptop%' uses the index
SELECT name FROM products WHERE name ILIKE '%laptop%';
```

### Scenario 4 — Pick the right index per query

| Query | Index |
|---|---|
| `WHERE customer_id = :c ORDER BY order_date` | B-tree `(customer_id, order_date)` |
| `WHERE created_at BETWEEN ...` on append-only table | BRIN `(created_at)` |
| `WHERE metadata @> '{"tags":["sale"]}'` | GIN `(metadata)` |
| `WHERE ST_DWithin(loc, :p, 5000)` | GiST `(loc)` |
| `WHERE name ILIKE '%foo%'` | GIN trgm `(name)` |

---

## 7. Interview Questions

**Q1 (Beginner).** Why does the database write to a log on COMMIT instead of just writing the data?

**Q2 (Intermediate).** You deleted 90% of a table and it's still slow. Explain with MVCC/vacuum, and list the fixes.

**Q3 (Intermediate).** What is partition pruning, and when does it not happen?

**Q4 (Advanced).** When would you choose BRIN over a B-tree index? What property of the data makes BRIN work?

**Q5 (Senior).** A 2 TB time-series table on one server is getting slow: 500M rows, 100M new/year, queries always filter `device_id` and time ranges. Design the fix — index strategy, partitioning, and maintenance — and explain the trade-offs.

### What a Strong Answer Should Mention

- **Q1:** data pages are written lazily and in arbitrary order; the WAL is a sequential, durable record of committed changes so a crash can replay them — cheap to fsync, guarantees durability.
- **Q2:** MVCC keeps dead versions; vacuum reclaims them; if long transactions blocked vacuum (or it lagged), bloat remains; fix with vacuum tuning, `VACUUM FULL`/`pg_repack` in a window, shorter transactions, monitoring `n_dead_tup`.
- **Q3:** the planner eliminates partitions whose ranges can't match — only when the partition key is constrained (and stats exist); unconstrained or function-wrapped keys scan everything.
- **Q4:** when data is physically ordered by the indexed column (append-only time series) and you mostly do range scans — a few KB index replaces GBs; useless for random insert order.
- **Q5:** partition by month; indexes `(device_id, event_time)` per partition (or a global index via parent); BRIN optional; rolling drop of old partitions; prune requires time filters; auto-create partitions ahead; consider read replicas for heavy analytics (Part 9); revisit sharding only beyond single-server capacity.

---

## 8. Practice

**Level 1 — Understand.** Explain in one paragraph why a table can grow even when you only update rows.

**Level 2 — Apply.** Design the partitioning for a `payments` table with 300M rows, queries by `paid_at` month and by `order_id` lookup. Write the DDL and the index plan.

**Level 3 — Think.** A colleague proposes hash-partitioning `orders` by `customer_id` "for even write distribution". Give two reasons this is usually the wrong move for an OLTP orders table.

**Level 4 — Production.** Your autovacuum can't keep up: bloat is growing monthly, vacuum runs during the day and causes I/O spikes. Design a maintenance strategy (tuning, scheduling, monitoring) without locking the app.

### Solutions

**L1:** an UPDATE in PostgreSQL inserts a new row version and marks the old one dead; the space is only reclaimed by vacuum, so frequent updates on a table that isn't vacuumed grow the file even though the live row count is stable.

**L2:**

```sql
CREATE TABLE payments (
    payment_id BIGSERIAL,
    order_id   INT NOT NULL,
    amount     NUMERIC(12,2) NOT NULL,
    paid_at    TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (paid_at);
-- monthly partitions: payments_2026_01, ...

CREATE INDEX idx_payments_month_order ON payments (order_id)  -- propagates to partitions in PG 11+
  WHERE paid_at >= '2026-01-01'; -- (partial per-partition; simpler: index (order_id) on parent)
```

Lookups by `order_id` need an index per partition (the parent-level index propagates in PG 11+); time-range analytics get pruning.

**L3:** (1) hash partitioning doesn't prune — a query by `order_id`/status without a customer filter scans every partition, so day-to-day OLTP queries that don't constrain the hash key get *slower*; (2) the write distribution benefit is small compared to the cost — writes are usually fine with a single table + indexes at this scale; partition when you need pruning or fast drops, not for "balance".

**L4:** raise autovacuum aggressiveness (`autovacuum_vacuum_scale_factor`, cost limits) and/or schedule an off-peak manual `VACUUM (ANALYZE)`; lower `autovacuum_cost_limit` during peak via `ALTER SYSTEM` + reload or run vacuum at night; monitor `n_dead_tup` and bloat query weekly; keep transactions short so vacuum isn't blocked; if bloat already exists, `VACUUM FULL`/`pg_repack` in the maintenance window — then keep the process, don't repeat it.

---

## 9. Knowledge Check

1. What is a page, and why do databases read in pages?
2. What exactly does the WAL guarantee at COMMIT time?
3. What is a checkpoint?
4. Why does a long transaction prevent vacuum from reclaiming space?
5. Name three index types beyond B-tree and the query shape each serves.
6. What makes an index-only scan possible?
7. What is partition pruning?
8. Range vs hash partitioning: when each?
9. Partitioning vs sharding: what actually differs?
10. Why is a `DROP PARTITION` cheaper than `DELETE FROM ... WHERE <old rows>`?

### Answers

1. Fixed-size storage unit (8 KB in PG) — the minimum unit of I/O and caching; rows live in pages.
2. All committed transactions' changes are durably on disk in the log, so they survive a crash even if data pages weren't flushed.
3. The point where dirty buffers are flushed to disk and old WAL is truncated — sets the crash-recovery boundary.
4. Its snapshot may still need old versions, so vacuum must keep them — dead tuples accumulate until it ends.
5. GIN (containment: JSON/array/full-text), GiST (geometry/ranges), BRIN (block-range stats on sorted data), plus full-text/trigram variants.
6. All needed columns are in the index and the visibility map says pages are all-visible (maintained by vacuum).
7. The planner skipping partitions whose ranges can't contain matching rows.
8. Range for time/numeric series (pruning + fast drops); hash to spread writes evenly when pruning is rarely possible.
9. Partitioning splits a table within one server (manageability/pruning); sharding splits the database across servers (scale) — orthogonal concepts, often combined.
10. DROP removes the partition's files directly; DELETE marks millions of rows dead, logs them in WAL, and waits on vacuum to reclaim — slow, heavy, lock-prone.

---

## 10. Cheat Sheet

**Storage:** pages (8 KB) → heap (rows) + B-tree indexes + WAL; COMMIT = WAL fsync; buffer cache makes hot reads free.

**Maintenance crew:** autovacuum (dead tuples + stats), checkpointer (flush + truncate WAL), WAL writer, background writer — monitor them, don't fight them.

**MVCC:** versions + xmin/xmax; bloat = vacuum falling behind; long transactions are vacuum blockers; `VACUUM FULL` rewrites (lock!) — use sparingly.

**Advanced indexes:** GIN (containment/full-text/trigram), GiST (spatial/ranges), BRIN (sorted append-only data), expression/partial/covering (Part 6), InnoDB clustered PK (write locality), index-only scans (covering + visibility map).

**Partitioning:** range (time) / list (category) / hash (spread) / composite; pruning requires the partition key in the query; drop old partitions instead of deleting; auto-create ahead; partition ≠ shard.

**Senior takeaways:** most "weird" database behavior (bloat, stalls, ignored indexes) is explainable from internals — learn the machinery and incidents become predictable; partitioning is a manageability tool that happens to help performance via pruning.

> Next: Part 8 — Production SQL: views, stored logic, security, and backup/recovery/high-availability operations.
