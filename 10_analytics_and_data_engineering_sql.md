# PART 10 — Analytics & Data Engineering

> Prerequisite: Parts 1–3 (windows, CTEs, aggregation) and 7 (internals).
> This Part switches sides: from serving transactions (OLTP) to understanding data at scale (OLAP) — analytical SQL patterns, ETL/ELT pipelines, and data warehousing.

---

## 1. What You Will Learn

- Analytical SQL: cohorts, retention, funnels, time series, gap-and-island, sessionization, deduplication, top-N.
- ETL / ELT: extract, transform, load — batch, incremental, full refresh, change data capture, slowly changing dimensions.
- Data warehousing: star/snowflake schemas, fact/dimension tables, data marts, lakehouse.
- Advanced analytical SQL: CTE pipelines, complex windowing, recursive analytics, statistical functions, percentiles, approximate aggregation, JSON/semi-structured analytics.

After this Part you can build the analytical queries teams live on — "who comes back, what do they do, when do they leave" — and understand the pipelines that feed them.

---

## 2. Why This Matters in the Real World

OLTP databases answer "what happened a second ago"; analytics answer "what *is happening* across millions of events". The tools differ:

- Transactional queries are point lookups; analytical queries scan and aggregate.
- The data often lives in a **warehouse** (Snowflake, BigQuery, Redshift) with columnar storage, where *scanning is cheap and indexes are rare* — the opposite of OLTP tuning.
- Every company's growth questions are SQL: retention, funnel conversion, LTV, churn prediction inputs.

The gap between "can write a JOIN" and "can build a retention cohort" is exactly this Part.

---

## 3. Mental Model

```text
OLTP (production)                     OLAP (analytics)
orders, events, user actions    →    extraction
        │
        ▼
   ETL / ELT pipeline (batch or streaming, CDC)
        │
        ▼
   Warehouse: facts (measures) + dimensions (context)
        │
        ▼
   Analytical SQL: cohorts, funnels, retention, time series
        │
        ▼
   Dashboards, reports, ML feature tables
```

Key shift: OLTP optimizes *single-row* access; warehouses optimize *columnar scans* — write the same query, but the tuning levers are different (clustering/partitioning keys, not indexes).

---

## 4. Concepts

### 4.1 Analytical SQL Patterns

#### Cohort Analysis

Group users by their *start date*, then measure their behavior over time:

```sql
WITH first_orders AS (
    SELECT customer_id, DATE_TRUNC('month', MIN(order_date)) AS cohort_month
    FROM orders
    GROUP BY customer_id
),
monthly_activity AS (
    SELECT o.customer_id,
           DATE_TRUNC('month', o.order_date) AS activity_month
    FROM orders o
    JOIN first_orders f ON f.customer_id = o.customer_id
    GROUP BY o.customer_id, activity_month
)
SELECT
    f.cohort_month,
    DATE_PART('month', a.activity_month - f.cohort_month) AS month_offset,
    COUNT(DISTINCT a.customer_id) AS active
FROM first_orders f
JOIN monthly_activity a ON a.customer_id = f.customer_id
GROUP BY f.cohort_month, month_offset
ORDER BY f.cohort_month, month_offset;
```

Each row: "of customers who started in January, 40 were active 3 months later". Cohort analysis is *the* retention tool — every SaaS runs a version of this.

#### Retention Analysis

Retention = cohort behavior viewed as a *rate*:

```sql
-- % of each cohort still active per month
COUNT(DISTINCT active) / (SELECT COUNT(DISTINCT customer_id) FROM first_orders) ...
```

Two definitions matter and are often confused:
- **Cohort retention:** of users who joined in month M, how many were active in each later month (denominator = cohort size).
- **Rolling retention:** of users who did X ever, did they do X again within N days — the "did they come back at all" measure.

Always state the denominator. Retention numbers that "don't match" between teams are almost always denominator disagreements.

#### Funnel Analysis

Measure conversion through steps:

```sql
WITH steps AS (
    SELECT
        COUNT(*) FILTER (WHERE event = 'view_product')  AS viewed,
        COUNT(*) FILTER (WHERE event = 'add_to_cart')   AS carted,
        COUNT(*) FILTER (WHERE event = 'checkout')      AS checked_out,
        COUNT(*) FILTER (WHERE event = 'purchase')      AS purchased
    FROM events
    WHERE event_time >= '2026-01-01'
)
SELECT viewed, carted, checked_out, purchased,
       ROUND(100.0 * carted / NULLIF(viewed, 0), 1)     AS view_to_cart,
       ROUND(100.0 * purchased / NULLIF(carted, 0), 1)  AS cart_to_purchase
FROM steps;
```

The *conditional* funnel ("of those who viewed, what % purchased") needs per-user step sequences (Part 12) — the naive count-based funnel over-counts users who skipped steps. Senior-grade funnels use `FIRST_VALUE`/`LEAD` per session or a sessionized event stream.

#### Time-Series Analysis

```sql
SELECT DATE_TRUNC('day', order_date) AS day,
       SUM(total_amount) AS revenue,
       SUM(total_amount) - LAG(SUM(total_amount)) OVER (ORDER BY DATE_TRUNC('day', order_date))
           AS day_over_day_change
FROM orders
WHERE status <> 'cancelled'
GROUP BY 1
ORDER BY 1;
```

Time-series gotchas: **missing periods** (no orders on a day → no row → LAG skips to the previous *existing* day). Fix by generating the calendar:

```sql
SELECT d.day, COALESCE(r.revenue, 0) AS revenue
FROM generate_series('2026-01-01'::date, '2026-01-31'::date, '1 day') AS d(day)
LEFT JOIN (
    SELECT DATE_TRUNC('day', order_date) AS day, SUM(total_amount) AS revenue
    FROM orders WHERE status <> 'cancelled' GROUP BY 1
) r ON r.day = d.day;
```

#### Gap-and-Island Problems

Find contiguous ranges — "consecutive days a product was in stock", "streaks":

```sql
-- Islands: consecutive days with orders, using ROW_NUMBER difference trick
WITH days AS (
    SELECT DISTINCT order_date::date AS day FROM orders
),
numbered AS (
    SELECT day,
           day - ROW_NUMBER() OVER (ORDER BY day)::int AS grp   -- magic: gaps change the diff
    FROM days
)
SELECT MIN(day) AS island_start, MAX(day) AS island_end, COUNT(*) AS days
FROM numbered
GROUP BY grp
ORDER BY island_start;
```

**How the trick works:** within a run of consecutive days, `day - row_number` is constant; when a day is missing, the difference jumps — so each contiguous run gets its own group. Classic interview topic; also used for consecutive-login streaks, subscription gaps.

#### Sessionization

Group events into sessions (a visit, bounded by inactivity):

```sql
WITH events AS (
    SELECT user_id, event_time,
           LAG(event_time) OVER (PARTITION BY user_id ORDER BY event_time) AS prev_time
    FROM events_raw
),
sessions AS (
    SELECT user_id, event_time,
           SUM(CASE WHEN event_time - prev_time > INTERVAL '30 minutes' THEN 1 ELSE 0 END)
               OVER (PARTITION BY user_id ORDER BY event_time) AS session_id
    FROM events
)
SELECT user_id, session_id,
       MIN(event_time) AS session_start, MAX(event_time) AS session_end,
       COUNT(*) AS events_in_session
FROM sessions
GROUP BY user_id, session_id;
```

Session boundaries = gap detection again (the island trick with a threshold). Standard answer: a new session starts when the gap to the previous event exceeds the timeout.

#### Deduplication

Analytical dedup: keep one row per key — newest, first, or highest priority:

```sql
WITH ranked AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY customer_id, product_id
                              ORDER BY created_at DESC) AS rn
    FROM reviews
)
SELECT * FROM ranked WHERE rn = 1;   -- newest review per customer+product
```

#### Top-N Problems

"Top 3 products per category by revenue" (from Part 3) — the RANK/ROW_NUMBER + CTE filter pattern. Senior extension: **per-user top-N with ties** uses `RANK()`; **deterministic top-N** adds a tie-breaker to `ORDER BY`. For large data, per-group LIMIT is cheaper than ranking everything (LATERAL, Part 12).

### 4.2 ETL / ELT

#### The Pipeline, and ELT vs ETL

```text
ETL: Extract → Transform (before load, in the pipeline) → Load
ELT: Extract → Load (raw) → Transform (in the warehouse, in SQL)
```

Modern warehouses made **ELT** dominant: load raw data cheaply (columnar warehouses store it fine), then transform with SQL — the same language analysts already know, re-runnable, audit-friendly. ETL survives where transformation must happen before the warehouse can store it (strict schemas, streaming pre-aggregation).

| | ETL | ELT |
|---|---|---|
| Transform engine | pipeline (Python, Spark, dbt) | warehouse SQL |
| Storage cost | processed only | raw + processed |
| Re-runnable | re-transform pipeline | re-run SQL |
| Freshness | batch/stream | same |
| Best for | legacy DWs, heavy enrichment | modern cloud DWs |

#### Extract

Sources: OLTP databases (via **CDC** — change data capture), APIs, logs, files, SaaS tools. CDC reads the transaction log (Debezium for PostgreSQL/MySQL) and streams row changes — far cheaper and more reliable than "SELECT * FROM t WHERE updated_at > last_run" polling.

#### Transform

Clean, type, join, aggregate, dedupe, model. Tooling: dbt (SQL-in-warehouse, the modern standard), SQL scripts, Spark. The transform layer owns: naming, schema contracts, tests, and idempotency.

#### Load — full refresh vs incremental

- **Full refresh:** rebuild the whole target (small tables, slow-changing, cheap at small scale).
- **Incremental loading:** append/upsert only new/changed rows — required at scale.

```sql
-- Incremental upsert pattern (warehouse equivalent of ON CONFLICT)
MERGE INTO dim_customers t
USING staging_customers s ON t.customer_id = s.customer_id
WHEN MATCHED AND t.updated_at < s.updated_at THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT ...;
```

The core correctness questions: **idempotency** (re-running a load must not corrupt/duplicate — dedupe by a stable key), **watermarks** (where did the last run stop?), and **backfills** (a bug fix that needs history recomputed — make every transform re-runnable from scratch).

#### Change Data Capture (CDC)

- Captures inserts/updates/deletes from the source log, streams them (Kafka/Postgres logical replication, Part 9).
- Enables: near-real-time warehouse, event-driven architecture, replicas to other stores.
- Gotchas: schema changes in the source (add column mid-stream), ordering (per-key ordering matters), exactly-once vs at-least-once semantics.

#### Slowly Changing Dimensions (SCDs)

Dimension attributes change over time (customer's country, product price). Types:

| Type | Behavior | Use |
|---|---|---|
| SCD 0 | keep original | immutable facts |
| SCD 1 | overwrite | history not needed |
| SCD 2 | new row with valid_from/valid_to (Part 4 temporal) | "what was the price in February?" |
| SCD 3 | keep current + previous | limited history |

```sql
-- SCD 2 upsert: close the old row, insert the new
UPDATE dim_customers SET valid_to = :today
WHERE customer_id = :id AND valid_to IS NULL;

INSERT INTO dim_customers (customer_id, name, country, valid_from, valid_to)
VALUES (:id, :new_name, :new_country, :today, NULL);
```

The classic SCD 2 questions: how do you find "the row valid on date X" (half-open interval query) and how do you join facts to the right version (`valid_from <= fact_date < valid_to`).

### 4.3 Data Warehousing

#### OLAP vs OLTP (recap from Part 1, now with design consequences)

Warehouse tables are **columnar** (store column values contiguously) → scans read only needed columns, compression works. That's why warehouses don't need indexes the way OLTP does — and why `SELECT *` is punished differently (reads every column).

#### Star Schema

```text
        ┌────────────── dim_customers ──────────────┐
        │                                           │
        ▼                                           ▼
   fact_orders ──► dim_products ──► dim_categories
        │
        ▼
   dim_date
```

- **Fact tables:** the measurements — `fact_order_items(order_id, customer_id, product_id, date_id, quantity, unit_price, revenue)`. Sparse-ish rows, many numeric columns, huge.
- **Dimension tables:** the context — `dim_customers`, `dim_products`, `dim_date` (denormalized: name, category, country all in one row — *denormalization is the point* in star schemas).
- The fact's FKs form a star with dimensions at the points — one-level joins, friendly to columnar scans and BI tools.

#### Snowflake Schema

Normalized dimensions (dim_product → dim_category as a separate table). Reduces redundancy, adds join hops. Fine, but star is the default: fewer joins, simpler queries, and storage is cheap in warehouses.

#### Fact vs Dimension — the test

| | Fact | Dimension |
|---|---|---|
| Answers | how much / how many | what / who / where / when |
| Changes | constantly (new rows) | slowly (attributes) |
| Example | order_items, events | customers, products, date |
| Contains | measures + FKs | attributes, keys |

If you're summing/aggregating a column → it's probably a fact. If you're filtering/grouping by it → it's probably a dimension.

#### Data Marts

A subject-area subset of the warehouse (finance mart, marketing mart) — star schemas scoped to one department, usually derived from a central "raw"/"core" layer. The layering: **raw (landing) → staging → core/marts → presentation**. Each hop is a SQL transformation; contracts and tests at each layer.

#### Lakehouse

Data lake (cheap object storage, any format) + warehouse features (SQL, ACID, schema) on top: Delta Lake, Iceberg, Hudi. The pattern: land everything in the lake, then create managed tables — the modern answer to "we don't know what we'll need yet, don't want to model upfront".

### 4.4 Advanced Analytical SQL

#### CTE Pipelines

Analytics queries are usually written as staged CTEs (raw → cleaned → aggregated → final). This is Part 3's readability pattern scaled up — a 10-stage pipeline reads top-to-bottom like a recipe. Keep stages small, name them as nouns (stages = states of data), and test intermediate stages.

#### Complex Windowing

Compose windows: per-user lifetime value *and* per-order share of it:

```sql
SELECT order_id, customer_id, total_amount,
       SUM(total_amount) OVER (PARTITION BY customer_id) AS ltv,
       ROUND(100.0 * total_amount /
             NULLIF(SUM(total_amount) OVER (PARTITION BY customer_id), 0), 2) AS share_of_ltv
FROM orders;
```

#### Recursive Analytics

Recursive CTEs over hierarchies (Part 3) used analytically: employee cost roll-up, BOM costing, "who influenced whom" referral trees with depth.

#### Statistical Functions

```sql
SELECT
    AVG(total_amount), STDDEV(total_amount), VARIANCE(total_amount),
    CORR(quantity, unit_price), COVARIANCE_SAMP(quantity, unit_price),
    REGR_SLOPE(unit_price, quantity), REGR_R2(unit_price, quantity)
FROM order_items;
```

(PostgreSQL `regr_*`, `corr`; MySQL has `STDDEV_POP`; BigQuery has `CORR`, `STDDEV`; Snowflake similar — check Part 13.)

#### Percentiles

```sql
-- Warehouse dialects
SELECT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY total_amount) AS median,
    PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY total_amount) AS p95
FROM orders;

-- BigQuery: APPROX_QUANTILES(total_amount, 100)[OFFSET(95)]
-- Snowflake: PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY total_amount) OVER ()
```

Median beats mean for skewed distributions (order values are skewed). P95/p99 are the standard service-level metrics.

#### Approximate Aggregation

For huge data, exact answers cost too much; approximations are tunable:

- `APPROX_COUNT_DISTINCT` (BigQuery), `HLL_COUNT_DISTINCT` (PostgreSQL extension) — HyperLogLog, ~1% error at a fraction of the memory of exact distinct.
- Quantile sketches for approximate percentiles.
- `TABLESAMPLE` / sampling for exploratory estimates.

When: dashboards, pre-aggregates, where "close enough with 1% error" beats "exact in 10 minutes". Never for money reconciliations.

#### JSON and Semi-Structured Analytics

Warehouses love JSON: `PARSE_JSON`, `JSON_EXTRACT_SCALAR` (BigQuery), `FLATTEN` (Snowflake), `jsonb` (PostgreSQL), `LATERAL FLATTEN` / `jsonb_array_elements`:

```sql
-- BigQuery: unnest an array of events
SELECT user_id, event.name, event.time
FROM users, UNNEST(events) AS event;

-- Snowflake
SELECT user_id, f.value:name::string AS event_name
FROM users, LATERAL FLATTEN(input => events) f;

-- PostgreSQL
SELECT customer_id, e.value->>'product_id' AS product_id
FROM events, jsonb_array_elements(payload -> 'items') AS e;
```

The recurring pattern: **unnest arrays into rows, then aggregate normally** — semi-structured data becomes relational at query time.

---

## 5. Common Mistakes — Part 10

### Beginner Mistakes

- Cohort/retention with the wrong denominator (counting activity, not dividing by cohort size).
- Time-series charts with missing periods (no calendar anchor).
- Naive funnel counts that include users who skipped steps.

### Intermediate Mistakes

- Full-refresh pipelines at scale (reload everything every night).
- SCD 1 when history is needed, SCD 2 without valid_to maintenance (both become wrong).
- No idempotency — re-running a load duplicates rows.
- `SELECT *` in warehouses where columnar pruning matters.

### Senior Mistakes

- Building the warehouse without raw-layer landing (reprocessing becomes impossible).
- Star schema with 10-level joins (that's a snowflake-shaped mess, not a decision).
- Percentiles computed with `ORDER BY`-everything rather than approximate sketches on huge tables.
- ETL transforms that only the pipeline author can re-run (no SQL, no dbt, no tests).

---

## 6. Real-World Scenarios

### Scenario 1 — The retention dashboard

Pipeline: CDC from PostgreSQL → raw events → dbt models: `stg_orders`, `int_user_monthly_activity`, `fct_cohort_retention`. Dashboard queries the mart. The SQL above IS the model — staged CTEs, tested (row counts, uniqueness of cohort-month keys).

### Scenario 2 — Rebuilding a broken pipeline (ELT the right way)

Problem: nightly Python ETL that can't backfill and keeps breaking. Fix: land raw CDC data in the warehouse (raw layer), rewrite transforms in SQL/dbt, add incremental models with a watermark, add tests (freshness, uniqueness, referential integrity between models), and make every model re-runnable for backfills.

### Scenario 3 — Funnel with proper step sequencing

```sql
-- Per-user step progression using LAG per session
WITH stepped AS (
    SELECT user_id, event_time, event,
           LAG(event) OVER (PARTITION BY user_id, session_id ORDER BY event_time) AS prev_event
    FROM sessionized_events
)
SELECT
    COUNT(*) FILTER (WHERE event='view'  AND (prev_event IS NULL OR prev_event <> 'cart')) AS views,
    COUNT(*) FILTER (WHERE event='cart'  AND prev_event = 'view') AS view_to_cart,
    COUNT(*) FILTER (WHERE event='buy'   AND prev_event = 'cart') AS cart_to_buy
FROM stepped;
```

### Scenario 4 — SCD 2 product pricing

`dim_product_price` with valid_from/valid_to; nightly upsert closes the current row and opens the new one; fact joins use the half-open interval. Historical revenue analysis is then exact.

---

## 7. Interview Questions

**Q1 (Beginner).** What is the difference between a fact and a dimension table?

**Q2 (Intermediate).** Explain ELT vs ETL and why warehouses made ELT the default.

**Q3 (Intermediate).** Write the SQL for "revenue per day for the last 30 days including days with no orders".

**Q4 (Advanced).** What is SCD type 2? Describe the schema and the join for "revenue as of February 2026 using the price valid then".

**Q5 (Senior).** Your nightly full-refresh ETL now takes 8 hours for a table with 4 billion events. Design the fix.

### What a Strong Answer Should Mention

- **Q1:** facts = measures + FKs (the numbers, growing), dimensions = attributes (the context, slowly changing); star schema centers facts with dimension spokes.
- **Q2:** ELT loads raw then transforms in the warehouse with SQL — cheap storage, re-runnable SQL, analyst-accessible; ETL transforms before load where the warehouse can't handle raw or streaming pre-aggregation is needed.
- **Q3:** `generate_series` calendar LEFT JOINed to the daily aggregation with COALESCE — missing days must appear as 0.
- **Q4:** history-preserving dimension — new row per change with valid_from/valid_to, close-then-insert on change; join facts on `fact.date >= dim.valid_from AND fact.date < dim.valid_to` (or valid_to NULL); mention surrogate keys per version and the "current row" flag for easy current-state queries.
- **Q5:** move to incremental (watermark/CDC), land raw + transform in SQL (dbt), partition by date with pruning, pre-aggregate where possible, use approximate aggregates for non-critical metrics, and test idempotency so backfills are possible.

---

## 8. Practice

**Level 1 — Understand.** Write the query for "revenue per month per country for 2026" using a CTE pipeline.

**Level 2 — Apply.** Build the gap-and-island query that finds every streak of 3+ consecutive days with at least one order, per customer.

**Level 3 — Think.** Design a funnel with exactly these steps (view → cart → checkout → buy) so that each user is counted at most once per step, in order. What breaks in the naive count approach?

**Level 4 — Production.** Design the full analytics stack for a SaaS: sources, extraction, raw layer, models, marts, scheduling, freshness targets, and how you'd backfill after a pricing bug.

### Solutions

**L1:**

```sql
WITH monthly AS (
    SELECT c.country,
           DATE_TRUNC('month', o.order_date) AS month,
           SUM(oi.quantity * oi.unit_price) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    JOIN customers c   ON c.customer_id = o.customer_id
    WHERE o.status <> 'cancelled'
    GROUP BY c.country, month
)
SELECT country, month, revenue
FROM monthly
ORDER BY country, month;
```

**L2:**

```sql
WITH order_days AS (
    SELECT customer_id, order_date::date AS day
    FROM orders
    GROUP BY customer_id, order_date::date
),
numbered AS (
    SELECT customer_id, day,
           day - ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY day)::int AS grp
    FROM order_days
),
streaks AS (
    SELECT customer_id, grp, MIN(day) AS start_day, MAX(day) AS end_day, COUNT(*) AS days
    FROM numbered
    GROUP BY customer_id, grp
)
SELECT * FROM streaks WHERE days >= 3
ORDER BY customer_id, start_day;
```

**L3:** naive counts count events, not users — a user who views 5 times and carts twice inflates "views" and may be counted as carted without having viewed in sequence. Fix: per-user-per-session ordered event sequence, `LAG`/`FIRST_VALUE` to enforce step adjacency, and `COUNT(DISTINCT user_id)` per step reached; optionally window/`LEAD` to verify the *next* step followed. The funnel is about the *progression of users*, not raw event volume.

**L4:** sources (PostgreSQL via CDC, app events via SDK → Kafka → object storage); raw landing layer (partitioned by date, immutable); dbt staging → core (dedup, typed) → marts (star schemas: orders, retention, funnel); incremental models with watermarks; freshness alerts (e.g., events mart ≤ 30 min, nightly marts by 6 AM); backfill = re-run dbt models over the affected date range against raw (raw must be immutable and retained — the reason the raw layer is non-negotiable).

---

## 9. Knowledge Check

1. What is a cohort, and what's the denominator in cohort retention?
2. ETL vs ELT: where does transformation happen in each?
3. What does `day - ROW_NUMBER() OVER (ORDER BY day)` accomplish?
4. What is CDC and why is it better than polling `updated_at`?
5. Name the SCD types and when you'd pick type 2.
6. What makes a column a fact vs a dimension?
7. What is a data mart?
8. Why do warehouses not need indexes like OLTP databases?
9. What is HyperLogLog used for and what's the trade-off?
10. How do you join a fact to an SCD 2 dimension for "value on date X"?

### Answers

1. Users grouped by start date (first order month); denominator = cohort size, retention = active members / cohort size per period.
2. ETL transforms before loading; ELT loads raw first, transforms in the warehouse with SQL.
3. Groups consecutive dates into "islands" — the difference is constant within a run and jumps at gaps.
4. CDC streams row changes from the transaction log — real-time, low overhead, captures deletes, no polling lag or missed windows.
5. 0 immutable, 1 overwrite, 2 versioned rows (history), 3 current+previous; type 2 whenever history matters (pricing, address, segmentation).
6. Aggregatable measures + FKs (facts) vs descriptive attributes used for filtering/grouping (dimensions).
7. A subject-area subset of the warehouse (finance, marketing marts) — usually a star schema derived from the core layer.
8. Columnar storage + partitioning + clustering make scans efficient; data volumes and query shapes favor scan-and-prune over random-access indexes.
9. Approximate distinct counting (cardinality) at ~1% error using far less memory than exact distinct — for huge cardinality dashboards where exactness isn't worth the cost.
10. `fact.date >= dim.valid_from AND (dim.valid_to IS NULL OR fact.date < dim.valid_to)`.

---

## 10. Cheat Sheet

**Analytical patterns:** cohorts (group by start, track over time, state denominator); retention (cohort rates vs rolling); funnels (sequence per user/session, not raw counts); time series (anchor a calendar — generate_series); gap-and-island (`day - row_number` trick); sessionization (gap > timeout = new session); dedup (ROW_NUMBER per key); top-N (rank in CTE, filter outside).

**Pipelines:** ELT is the default (raw → transform in SQL); incremental + watermark + idempotency + backfill-ability are non-negotiables; CDC from the source log; SCD 2 = valid_from/valid_to versions, join with half-open interval.

**Warehousing:** star schema (facts + dimension spokes), snowflake = normalized dims; facts = measures, dims = context; marts = subject subsets; lakehouse = lake + SQL/ACID on top; columnar storage → tune with partitioning/clustering, not indexes.

**Advanced SQL:** staged CTE pipelines; `PERCENTILE_CONT` (median/p95); `APPROX_COUNT_DISTINCT`/HLL for huge cardinalities; `LATERAL FLATTEN`/`jsonb_array_elements` to unnest semi-structured data then aggregate normally.

**Senior takeaways:** analytics correctness lives in denominators and join keys, not query complexity; every pipeline must be re-runnable (idempotent, backfill-able) or it's a liability; the raw layer is sacred — never transform data you can't reconstruct.

> Next: Part 11 — SQL in Real Systems: application–database architecture, production query patterns, observability, and migrations.
