# PART 3 — Intermediate SQL

> Prerequisite: Parts 1–2 (clause order, NULL, aggregation, JOINs, subqueries).
> This Part is where "I can write SQL" becomes "I can write *real* SQL": CTEs, window functions, advanced expressions, and data modification.

---

## 1. What You Will Learn

- CTEs: basic, multiple, recursive — and when they're free vs when they cost you.
- Window functions: `OVER`, `PARTITION BY`, `ORDER BY`, ranking, `LAG`/`LEAD`, running totals, moving averages, percentiles, frames.
- Advanced aggregation: conditional aggregation, `ROLLUP`, `CUBE`, `GROUPING SETS`, statistical aggregates.
- Advanced expressions: nested `CASE`, `COALESCE`, `NULLIF`, `GREATEST`/`LEAST`, date arithmetic, string manipulation, JSON, arrays.
- Data modification: `INSERT`, `UPDATE`, `DELETE`, `MERGE`/UPSERT, bulk operations, `RETURNING`, safe patterns.

After this Part you can write the analytical queries that appear in production daily: rankings, deltas between rows, running totals, dedup, and safe writes.

---

## 2. Why This Matters in the Real World

Three questions every team asks weekly:

- "What was our month-over-month growth per country?" — *needs window functions* (compare each row to a previous one without collapsing rows).
- "Who are our top 3 sellers per category?" — *needs ranking within groups*.
- "We need to load 500k rows into a table with dedup and a conflict policy" — *needs MERGE/UPSERT and bulk patterns*.

Without this Part, engineers answer these with application code (slow, error-prone) or nested subqueries (unreadable). The queries here also change how you *structure* data — `RETURNING` alone deletes an entire class of "fetch-then-write" race conditions.

---

## 3. Mental Model

```text
Base tables
    |
    v
CTEs (named intermediate results — think "variables" for queries)
    |
    v
Main query (JOIN / GROUP BY / WHERE ...)
    |
    v
Window functions (computed AFTER grouping, across rows)
    |
    v
Result
```

Key distinction that unlocks everything:

- **Aggregate (GROUP BY):** collapses rows → one row per group. You lose the individual rows.
- **Window function:** keeps all rows, computes a value *across a window of related rows* for each row.

```sql
-- Aggregate: one row per customer
SELECT customer_id, SUM(total_amount) FROM orders GROUP BY customer_id;

-- Window: same math, but every order row stays, annotated with its customer's total
SELECT order_id, customer_id, total_amount,
       SUM(total_amount) OVER (PARTITION BY customer_id) AS customer_total
FROM orders;
```

---

## 4. Concepts

### 4.1 Common Table Expressions (CTEs)

#### What Is It?

A named subquery defined at the top of the statement:

```sql
WITH
revenue AS (
    SELECT customer_id, SUM(total_amount) AS total
    FROM orders
    WHERE status <> 'cancelled'
    GROUP BY customer_id
)
SELECT c.name, r.total
FROM customers c
JOIN revenue r ON r.customer_id = c.customer_id
WHERE r.total > 100;
```

#### Why Does It Exist?

Readability (the query reads top-down instead of inside-out), reuse of an intermediate result, and recursion (see below).

#### Multiple CTEs

```sql
WITH
shipped AS (
    SELECT order_id FROM orders WHERE status = 'shipped'
),
paid AS (
    SELECT DISTINCT order_id FROM payments
)
SELECT COUNT(*) FROM shipped s WHERE NOT EXISTS (SELECT 1 FROM paid p WHERE p.order_id = s.order_id);
```

#### CTE vs Subquery

Functionally equivalent — the CTE is a readability construct. Some engines materialize CTEs (execute once, store); others inline them like a macro. **The danger:** in PostgreSQL (pre-12, and still for `MATERIALIZED` CTEs), a CTE referenced multiple times is executed **once** and stored — which can be a *good* thing (avoids repeated work) or a *trap* (the CTE loses the planner's freedom to push filters down, hurting join ordering). PostgreSQL 12+ inlines by default, with `MATERIALIZED`/`NOT MATERIALIZED` hints.

#### Example — the classic "stepwise" report

```sql
WITH monthly AS (
    SELECT DATE_TRUNC('month', order_date) AS month, SUM(total_amount) AS revenue
    FROM orders WHERE status <> 'cancelled'
    GROUP BY month
)
SELECT month,
       revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev_revenue,
       ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month)) / NULLIF(LAG(revenue) OVER (ORDER BY month), 0), 1) AS growth_pct
FROM monthly
ORDER BY month;
```

#### Recursive CTEs

The mechanism for walking trees and graphs:

```sql
WITH RECURSIVE org AS (
    -- Anchor: the top of the tree
    SELECT employee_id, name, manager_id, 1 AS depth
    FROM employees WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: children of what we've found so far
    SELECT e.employee_id, e.name, e.manager_id, org.depth + 1
    FROM employees e
    JOIN org ON e.manager_id = org.employee_id
)
SELECT name, depth FROM org ORDER BY depth, name;
```

Structure: **anchor** (starting rows) `UNION ALL` **recursive term** (references the CTE itself). The database repeatedly applies the recursive term until no new rows appear. Guards: a `depth` counter and a `WHERE` cap prevent infinite loops if data has cycles. Also used for: date-range expansion (`generate_series`-style), bill-of-materials, ancestor/descendant queries, gap detection.

#### Common Mistakes

- Treating a CTE as always-free. Inlined CTEs can be re-evaluated per reference; materialized CTEs block filter pushdown. Read the plan (Part 6).
- Recursive CTE without a termination guard → runaway.
- Using `UNION` instead of `UNION ALL` in the recursion (deduping every step, slower and subtly different).
- Nesting CTEs inside CTEs when multiple top-level CTEs would read better.

#### Performance Notes

- CTE ≠ optimization. Same plan quality as subqueries in modern engines, but materialization is a real cost.
- Recursive CTEs are inherently iterative — depth × work-per-level; index the recursion key (`manager_id`, `parent_id`).

#### Senior Insight

CTEs are *the* tool for making complex queries reviewable. A 300-line query with 6 named stages is reviewable; the same logic nested six deep is not. Senior engineers use CTEs for **clarity**, then check the plan to ensure materialization isn't hiding a problem.

---

### 4.2 Window Functions

#### What Is It?

A function whose input is a *window* of rows related to the current row, computed after grouping, **without collapsing rows**.

```sql
function(arg) OVER (
    PARTITION BY col   -- split rows into groups (optional)
    ORDER BY col       -- order rows within each group (optional)
    frame_spec         -- which rows relative to current (optional)
)
```

#### The four most important: ranking and offset

```sql
SELECT
    o.order_id, o.customer_id, o.total_amount,
    ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn,
    RANK()       OVER (PARTITION BY customer_id ORDER BY total_amount DESC) AS rk,
    DENSE_RANK() OVER (PARTITION BY customer_id ORDER BY total_amount DESC) AS drk,
    LAG(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS prev_amount,
    LEAD(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date) AS next_amount
FROM orders o;
```

| ROW_NUMBER | RANK | DENSE_RANK |
|---|---|---|
| unique 1,2,3... | ties share a rank, next rank skips (1,1,3) | ties share, next rank continues (1,1,2) |

`LAG(col)` = value from the *previous* row in the window order; `LEAD(col)` = next row. The workhorse for "compared to last month/week/order".

#### Example — Beginner: order history with per-customer sequence

```sql
SELECT customer_id, order_id, order_date,
       ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date) AS order_seq
FROM orders;
```

Every order gets its position within its customer's order history. Note rows are *not* collapsed — that's the point.

#### Example — Intermediate: top product per category

```sql
WITH ranked AS (
    SELECT p.name, c.name AS category, p.price,
           ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY p.price DESC) AS rn
    FROM products p
    JOIN categories c ON c.category_id = p.category_id
)
SELECT name, category, price FROM ranked WHERE rn = 1;
```

**The pattern:** compute rank in a CTE/window, then filter `rn <= 3` in the outer query. You **cannot** put a window function in `WHERE` (it's computed after WHERE).

#### Example — Advanced: running totals and moving averages

```sql
SELECT order_date,
       total_amount,
       SUM(total_amount)   OVER (ORDER BY order_date) AS running_total,
       AVG(total_amount)   OVER (ORDER BY order_date
                                 ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS moving_avg_7d
FROM orders
ORDER BY order_date;
```

Without a `PARTITION BY`, the window is the *whole result set*. The running total accumulates as `ORDER BY order_date` steps through rows. The frame `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` limits the moving average to the last 7 rows.

#### Window Frames — the precision tool

| Frame | Meaning |
|---|---|
| (default, with ORDER BY) | `RANGE UNBOUNDED PRECEDING TO CURRENT ROW` — running total |
| `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` | current row ±1 |
| `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` | from start to current |
| `ROWS BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING` | current to end |
| `RANGE BETWEEN ... INTERVAL '7 days' PRECEDING AND CURRENT ROW` | time-based window |

`ROWS` counts physical rows; `RANGE` counts by value (peers with equal ORDER BY values share the frame). The distinction matters with duplicate sort keys — a classic source of off-by-one analytics. PostgreSQL `RANGE` supports `INTERVAL` for time windows (rolling 7-day averages, not just 7 rows).

#### Percentiles

```sql
SELECT
    product_id, price,
    PERCENT_RANK() OVER (ORDER BY price) AS pct_rank,
    CUME_DIST()    OVER (ORDER BY price) AS cume_dist
FROM products;

-- Single-value percentiles (aggregates, not window):
SELECT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY price) AS median,
    PERCENTILE_CONT(0.9) WITHIN GROUP (ORDER BY price) AS p90,
    PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY price) AS median_exact
FROM products;
```

`PERCENTILE_CONT` interpolates (median of even counts is averaged); `PERCENTILE_DISC` returns an actual data value.

#### Common Mistakes

- `ROW_NUMBER()`/`RANK()` without `PARTITION BY` when you meant per-group.
- Forgetting that window functions run **after** WHERE and GROUP BY — filtering on the window result requires a CTE/subquery.
- Frames with ORDER BY present: the default is "running to current row", *not* "entire partition" — so `SUM(x) OVER (ORDER BY y)` is a running total, which surprises many people.
- `LAG` with missing rows: if a month has no orders, LAG returns the *previous existing* month, not "one calendar month back". For true monthly deltas, generate the calendar first (cross join with `generate_series`) then LEFT JOIN.

#### Performance Notes

- Window functions don't collapse rows but they do add a sort per `ORDER BY` (or hash per `PARTITION BY`). An index matching `(PARTITION BY col, ORDER BY col)` can supply that order for free.
- `ROW_NUMBER()` for dedup is the standard pattern, but it materializes all rows — "top N per group" alternatives exist (Part 12).

---

### 4.3 Advanced Aggregation

#### Conditional Aggregation

Aggregate with a `CASE` inside — the "pivot without PIVOT" pattern:

```sql
SELECT
    customer_id,
    COUNT(*) FILTER (WHERE status = 'shipped')  AS shipped_count,   -- PostgreSQL
    COUNT(CASE WHEN status = 'pending' THEN 1 END) AS pending_count, -- portable
    SUM(CASE WHEN status = 'cancelled' THEN total_amount ELSE 0 END) AS cancelled_value
FROM orders
GROUP BY customer_id;
```

PostgreSQL's `FILTER (WHERE ...)` is cleaner; the `CASE` form is portable everywhere. Both answer "count/sum *only some* rows per group".

#### ROLLUP, CUBE, GROUPING SETS

Subtotals in one query:

```sql
SELECT
    COALESCE(c.country, 'ALL') AS country,
    COALESCE(s.name, 'ALL') AS supplier,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi
JOIN orders o  ON o.order_id   = oi.order_id
JOIN customers c ON c.customer_id = o.customer_id
JOIN products p  ON p.product_id  = oi.product_id
JOIN suppliers s ON s.supplier_id = p.supplier_id   -- assume products.supplier_id exists
GROUP BY ROLLUP (c.country, s.name);
```

| GROUPING SETS form | Produces |
|---|---|
| `ROLLUP (a, b)` | totals for `(a,b)`, `(a)`, and grand total |
| `CUBE (a, b)` | every combination: `(a,b)`, `(a)`, `(b)`, grand total |
| `GROUPING SETS ((a), (b), ())` | exactly what you list |

**The NULL trap:** subtotal rows contain NULL in the rolled-up columns. Use `COALESCE(col, 'ALL')` in the SELECT, and if you need to distinguish "real NULL" from "subtotal NULL", use `GROUPING(col)` which returns 1 for subtotal rows.

#### Statistical Aggregates

```sql
SELECT
    AVG(price) AS mean,
    STDDEV(price) AS stddev,          -- sample standard deviation
    VARIANCE(price) AS variance,
    CORR(o.total_amount, oi.quantity) AS corr_amount_quantity,
    REGR_SLOPE(...), REGR_R2(...)     -- linear regression (PostgreSQL)
FROM products p
LEFT JOIN order_items oi ON oi.product_id = p.product_id
LEFT JOIN orders o ON o.order_id = oi.order_id;
```

Availability differs by engine — check your dialect (Part 13). These are the raw materials for data science *in the database*, avoiding exporting to Python for simple stats.

---

### 4.4 Advanced SQL Expressions

#### Nested CASE

```sql
SELECT name, price,
    CASE
        WHEN price >= 500 THEN
            CASE WHEN stock = 0 THEN 'premium, out of stock'
                 ELSE 'premium' END
        WHEN price >= 50 THEN 'mid-range'
        ELSE 'budget'
    END AS tier
FROM products;
```

Works, but if you nest more than two levels, extract a CTE or a lookup table — readability collapses fast.

#### COALESCE and NULLIF

The NULL toolkit:

```sql
-- First non-NULL value:
COALESCE(NULL, NULL, 'fallback')        -- 'fallback'

-- NULL if equal (the "avoid division by zero" trick):
100 * x / NULLIF(y, 0)                  -- NULL when y = 0

-- NULLIF is also "set to NULL when it equals sentinel":
NULLIF(status, 'unknown')
```

The division pattern is everywhere in analytics: `ROUND(100.0 * a / NULLIF(b, 0), 2)`.

#### GREATEST / LEAST

```sql
SELECT GREATEST(price, 50) AS at_least_50,   -- floors
       LEAST(stock, 100)  AS capped          -- caps
FROM products;
```

Note: they're multi-argument functions, not the same as `MAX(col)` aggregate. NULL handling differs by dialect — PostgreSQL treats NULL as ignored... actually, `GREATEST(a, NULL)` in PostgreSQL returns NULL if *any* argument is NULL. Wrap with COALESCE if needed.

#### Date Arithmetic and Intervals

```sql
SELECT
    order_date + INTERVAL '1 day',
    order_date - INTERVAL '3 months',
    order_date + (INTERVAL '1 day' * 30),
    order_date - TIMESTAMP '2026-01-01',           -- interval
    (order_date - TIMESTAMP '2026-01-01') / 7,     -- weeks
    EXTRACT(EPOCH FROM order_date),                -- unix seconds
    DATE_TRUNC('week', order_date),
    date_part('dow', order_date)                   -- 0 = Sunday (PG)
FROM orders;
```

Rules: `date + interval` = timestamptz; `timestamptz - timestamptz` = interval; `timestamp + timestamp` is **invalid**; multiplying intervals by integers is valid (`INTERVAL '1 day' * 30`). "Last 30 days" = `WHERE order_date >= now() - INTERVAL '30 days'` — always compare timestamps with timestamps.

#### String Manipulation

```sql
SELECT
    UPPER(name), LOWER(email),
    INITCAP('hello world'),
    LEFT(name, 3), RIGHT(name, 3),
    SUBSTRING(name FROM 2 FOR 4),
    POSITION('@' IN email),
    SPLIT_PART(email, '@', 1),         -- part before @
    REGEXP_REPLACE(email, '@.*$', ''),
    REGEXP_MATCHES(name, '[A-Za-z]+'),
    REPLACE(name, ' ', '_'),
    CONCAT_WS(' - ', name, country)    -- concat with separator, skips NULLs
FROM customers;
```

**The `||` NULL trap:** `'a' || NULL` is NULL in standard SQL/PostgreSQL. `CONCAT_WS` and `CONCAT` skip NULLs. If you're building display strings, choose deliberately.

#### JSON Querying

PostgreSQL `jsonb`:

```sql
-- Assume: products has a jsonb column metadata: {"color": "silver", "tags": ["sale","new"]}
SELECT
    name,
    metadata ->> 'color' AS color,              -- text value
    metadata -> 'tags' ->> 0 AS first_tag,      -- array element
    metadata @> '{"color":"silver"}' AS is_silver,  -- containment
    metadata ? 'color' AS has_color             -- key exists
FROM products
WHERE metadata @> '{"tags": ["sale"]}';         -- sargable with a GIN index (Part 7)
```

Key operators: `->` returns JSON, `->>` returns text, `@>` containment, `?` key exists, `#>`/`#>>` path access (`metadata #>> '{a,b}'`), `jsonb_array_elements` for unnesting. BigQuery/Snowflake have similar native JSON — Part 13.

#### Arrays (PostgreSQL)

```sql
SELECT ARRAY[1, 2, 3],  ARRAY['a','b'],
       ARRAY_AGG(name ORDER BY name) AS names,      -- aggregate rows → array
       UNNEST(ARRAY[1,2,3]) AS x,                    -- array → rows
       'a' = ANY(ARRAY['a','b'])                     -- membership
FROM customers
GROUP BY ...;
```

`ANY`/`ALL` (`x = ANY(array)`) are PostgreSQL's answer to "IN with a dynamic list". Arrays are also the escape hatch when relational modeling doesn't fit — but Part 4 explains why you should model relationally first.

---

### 4.5 Data Modification

#### INSERT

```sql
INSERT INTO customers (name, email, country)
VALUES ('Dana', 'dana@example.com', 'US');

-- Multiple rows, one statement (preferred over many single inserts):
INSERT INTO products (category_id, name, price, stock)
VALUES
    (1, 'Keyboard', 79.00, 40),
    (2, 'Monitor', 249.00, 10);

-- Insert from a query (ETL staple):
INSERT INTO revenue_daily (day, revenue)
SELECT DATE_TRUNC('day', order_date), SUM(total_amount)
FROM orders
GROUP BY 1;
```

#### UPDATE

```sql
UPDATE products
SET stock = stock - 1
WHERE product_id = 2;

-- Multi-column, expression-based:
UPDATE orders
SET status = 'cancelled',
    updated_at = now()
WHERE order_date < '2026-01-01' AND status = 'pending';
```

**Never** `UPDATE` without a `WHERE` unless you truly mean every row. `UPDATE ... RETURNING` returns affected rows (below).

#### DELETE

```sql
DELETE FROM order_items WHERE order_id = 999;
DELETE FROM reviews WHERE rating = 1 AND created_at < '2025-01-01';
```

Rule: **delete children before parents** (FK), or rely on `ON DELETE CASCADE` (Part 4) deliberately. Large deletes should be batched to avoid long locks and bloat — Part 7, Part 12.

#### MERGE / UPSERT

The "insert or update if exists" operation. Dialects:

```sql
-- PostgreSQL: INSERT ... ON CONFLICT
INSERT INTO products (product_id, category_id, name, price, stock)
VALUES (5, 1, 'Headset', 89.00, 25)
ON CONFLICT (product_id)
DO UPDATE SET price = EXCLUDED.price, stock = EXCLUDED.stock;

-- MySQL: INSERT ... ON DUPLICATE KEY UPDATE
-- SQL Server / Oracle: MERGE INTO ... USING ... WHEN MATCHED THEN UPDATE ...
-- SQLite: INSERT OR REPLACE / ON CONFLICT (UPSERT since 3.24)
```

Notes:
- `ON CONFLICT (unique_col)` targets a specific unique constraint/index; `ON CONFLICT DO NOTHING` is the "skip duplicates" mode.
- `EXCLUDED` refers to the row that *would have been inserted*.
- With `DO UPDATE`, add `WHERE` to avoid rewriting rows when nothing changed: `WHERE products.price IS DISTINCT FROM EXCLUDED.price` — prevents trigger/version churn.
- `MERGE` (SQL Server/Oracle) is notoriously buggy under concurrency (unique-constraint violations) and has known quirks — prefer ON CONFLICT where available.

#### Bulk Operations

```sql
-- COPY: the fastest way to load files (PostgreSQL)
COPY products FROM '/path/products.csv' WITH (FORMAT csv, HEADER true);

-- Multi-row INSERT is the SQL-side bulk tool (batches of 500–5,000 are typical)
-- NEVER loop one INSERT per row from application code (N+1 writes)
```

For application loads, batch inserts + a connection pool + prepared statements (Part 11). `COPY` is an order of magnitude faster than INSERT loops because it bypasses per-row parsing overhead.

#### RETURNING

Returns the affected rows:

```sql
INSERT INTO orders (customer_id, total_amount) VALUES (1, 99.00)
RETURNING order_id, total_amount;

UPDATE orders SET status = 'shipped' WHERE order_id = 101
RETURNING order_id, status, updated_at;

DELETE FROM reviews WHERE review_id = 42 RETURNING *;
```

**Why it matters:** it eliminates the read-after-write race. Without RETURNING you must `SELECT` the new id *after* the insert — but another transaction might modify or delete it in between, or you lose the exact row you wrote. RETURNING gives you the authoritative result atomically. This is a senior-level pattern: your app never needs "then SELECT what I just wrote".

#### Safe Data Modification

1. `BEGIN; ... COMMIT;` — see Part 5 (transactions). Multi-statement writes MUST be transactional.
2. Test on a copy or with `WHERE` you can verify first.
3. Prefer `RETURNING` over re-reading.
4. Use `SELECT ... FOR UPDATE` only when you truly need locking (Part 5).
5. Order writes to avoid deadlocks (consistent lock order — Part 5).
6. For table-wide changes, consider `TRUNCATE` (fast, non-logged-ish) instead of `DELETE` when you want to empty a table — but note it can't be filtered and needs care with FK references.

---

## 5. Common Mistakes — Part 3

### Beginner Mistakes

- Window function in `WHERE` (doesn't exist yet) — wrap in a CTE.
- `ROW_NUMBER()` with no `ORDER BY` — "arbitrary" order, non-deterministic results.
- Aggregating when you wanted windows (rows disappear).

### Intermediate Mistakes

- Forgetting the default frame turns `SUM(x) OVER (ORDER BY y)` into a running total.
- `LAG` over non-contiguous periods (missing months) — anchor a calendar.
- CTE assumed materialized (or assumed inlined) without checking the plan.
- `ON CONFLICT` without a `WHERE` causing needless row rewrites on every upsert.
- NULL in `GREATEST`/`LEAST` propagating NULL.

### Senior Mistakes

- Using CTEs for performance, not clarity, and getting surprised by materialization.
- Multi-row writes without transactions or deadlock ordering.
- Looping INSERTs in application code instead of COPY/batch insert — then wondering why loads take 40 minutes.
- MERGE for everything because it's "standard" — when the engine has a better primitive (ON CONFLICT).

---

## 6. Real-World Scenarios

### Scenario 1 — Growth analytics: month-over-month revenue per country

```sql
WITH monthly AS (
    SELECT
        c.country,
        DATE_TRUNC('month', o.order_date) AS month,
        SUM(oi.quantity * oi.unit_price) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    JOIN customers c   ON c.customer_id = o.customer_id
    WHERE o.status <> 'cancelled'
    GROUP BY c.country, month
)
SELECT
    country, month, revenue,
    LAG(revenue) OVER (PARTITION BY country ORDER BY month) AS prev_month,
    ROUND(100.0 * (revenue - LAG(revenue) OVER (PARTITION BY country ORDER BY month))
          / NULLIF(LAG(revenue) OVER (PARTITION BY country ORDER BY month), 0), 1) AS growth_pct
FROM monthly
ORDER BY country, month;
```

### Scenario 2 — Deduplicate reviews (keep the newest per customer-product)

```sql
WITH ranked AS (
    SELECT review_id,
           ROW_NUMBER() OVER (PARTITION BY product_id, customer_id ORDER BY created_at DESC) AS rn
    FROM reviews
)
DELETE FROM reviews r
USING ranked k
WHERE r.review_id = k.review_id AND k.rn > 1
RETURNING r.review_id;
```

(PostgreSQL `DELETE ... USING`; other engines use a subquery `WHERE review_id IN (SELECT review_id FROM ranked WHERE rn > 1)`.)

### Scenario 3 — Safe reorder: restore stock from cancelled orders

```sql
BEGIN;
UPDATE products p
SET stock = p.stock + oi.quantity
FROM order_items oi
JOIN orders o ON o.order_id = oi.order_id
WHERE oi.product_id = p.product_id
  AND o.status = 'cancelled'
  AND o.cancelled_at IS NOT NULL;
COMMIT;
```

### Scenario 4 — JSON analytics: product metadata

```sql
SELECT name,
       metadata ->> 'color' AS color,
       jsonb_array_length(metadata -> 'tags') AS tag_count
FROM products
WHERE metadata @> '{"tags": ["sale"]}';
```

---

## 7. Interview Questions

**Q1 (Beginner).** What is the difference between `GROUP BY` + aggregate and a window function with the same aggregate?

**Q2 (Intermediate).** `ROW_NUMBER()` vs `RANK()` vs `DENSE_RANK()` — differences? Give a query where you'd pick each.

**Q3 (Intermediate).** What is a window frame, and what is the default frame when `ORDER BY` is present in `OVER`?

**Q4 (Advanced).** Write a query for the top 3 products by revenue per category. Why can't the rank filter go in `WHERE`?

**Q5 (Senior).** A `MERGE`/`ON CONFLICT` statement "works in tests but sometimes throws unique-violation in production". What's happening, and what are your fixes? Also: when is `MERGE` on SQL Server known to be dangerous?

### What a Strong Answer Should Mention

- **Q1:** GROUP BY collapses rows to one per group; windows annotate each row with a group-computed value without collapsing.
- **Q2:** unique numbering vs shared rank with gaps vs shared rank without gaps; ROW_NUMBER for dedup/filtering, RANK for "top with ties" when you want all tied rows, DENSE_RANK for dense leaderboards.
- **Q3:** the set of rows the function sees relative to current row; default with ORDER BY is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (running window).
- **Q4:** window functions evaluate after WHERE; must rank in a CTE/subquery then filter `WHERE rn <= 3` outside.
- **Q5:** concurrent upserts of the same key race — two transactions both pass the "not exists" check, one commits, the other violates; fixes: retry on unique violation, serialize with advisory locks or `INSERT ... ON CONFLICT` retry loop, or design keys to avoid contention. SQL Server MERGE has documented bugs (concurrency, triggers, performance); prefer separate INSERT/UPDATE or ON CONFLICT where available.

---

## 8. Practice

**Level 1 — Understand.** Write a query that gives every product its rank by price within its category (ties share a rank).

**Level 2 — Apply.** Compute each customer's running total of spending over their order history, showing order_date alongside.

**Level 3 — Think.** Using a recursive CTE, find all employees who report (directly or transitively) to employee 3, plus their depth.

**Level 4 — Production.** A nightly job loads a CSV of product prices and must update existing products and insert new ones, without touching rows whose price didn't change. Write the statement(s) for PostgreSQL, and explain how you'd detect "unchanged" rows to avoid churn.

### Solutions

**L1:**

```sql
SELECT name, price,
       RANK() OVER (PARTITION BY category_id ORDER BY price DESC) AS price_rank
FROM products;
```

**L2:**

```sql
SELECT customer_id, order_date, total_amount,
       SUM(total_amount) OVER (PARTITION BY customer_id ORDER BY order_date
                               ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM orders
ORDER BY customer_id, order_date;
```

**L3:**

```sql
WITH RECURSIVE team AS (
    SELECT employee_id, name, manager_id, 1 AS depth
    FROM employees WHERE employee_id = 3
    UNION ALL
    SELECT e.employee_id, e.name, e.manager_id, team.depth + 1
    FROM employees e
    JOIN team ON e.manager_id = team.employee_id
)
SELECT name, depth FROM team ORDER BY depth;
```

**L4:**

```sql
INSERT INTO products (product_id, category_id, name, price, stock)
SELECT product_id, category_id, name, price, stock FROM staging_prices
ON CONFLICT (product_id)
DO UPDATE SET
    price = EXCLUDED.price,
    stock = EXCLUDED.stock
WHERE products.price IS DISTINCT FROM EXCLUDED.price
   OR products.stock IS DISTINCT FROM EXCLUDED.stock;
```

`IS DISTINCT FROM` treats NULL as a normal value (NULL vs NULL = not distinct). The `WHERE` means rows whose price and stock are unchanged aren't rewritten — no index churn, no `updated_at` bump, no trigger storms. Also note the load itself: `COPY` into a staging table, then this single statement — the classic production upsert pipeline.

---

## 9. Knowledge Check

1. What does `OVER (PARTITION BY x ORDER BY y)` compute per row?
2. `SUM(x) OVER (ORDER BY y)` — running total or partition total? Why?
3. Name three ranking functions and the tie behavior of each.
4. What is the difference between `ROWS` and `RANGE` frames?
5. What does `NULLIF(b, 0)` achieve in `a / NULLIF(b, 0)`?
6. What is `EXCLUDED` in `INSERT ... ON CONFLICT DO UPDATE`?
7. What does `RETURNING` solve that a follow-up SELECT doesn't?
8. Anchor + recursive term — what SQL construct is this, and why `UNION ALL`?
9. `ROLLUP(a, b)` produces which grouping sets?
10. What does `GROUPING(col)` return on a subtotal row?

### Answers

1. A per-row value computed across all rows sharing x's value, ordered by y.
2. Running total — with ORDER BY present, the default frame runs from the partition start to the current row (RANGE).
3. ROW_NUMBER: unique 1,2,3; RANK: ties share, gaps after; DENSE_RANK: ties share, no gaps.
4. ROWS uses physical row positions; RANGE uses value peers (equal ORDER BY values share the frame).
5. Yields NULL when b = 0, so the division returns NULL instead of an error — combine with COALESCE for a safe fallback.
6. The row that would have been inserted (used in DO UPDATE to reference incoming values).
7. Returns affected rows atomically with the write — no read-after-write race, no extra query.
8. Recursive CTE; UNION ALL avoids re-deduplicating rows at every level (correct for tree expansion and faster).
9. `(a, b)`, `(a)`, `()` grand total.
10. 1 — that's how you distinguish subtotal NULLs from data NULLs.

---

## 10. Cheat Sheet

**CTEs:** `WITH name AS (...) SELECT ...`; multiple CTEs comma-separated; `WITH RECURSIVE` = anchor UNION ALL recursive term; use for readability, verify materialization cost in the plan.

**Windows:** `f() OVER (PARTITION BY g ORDER BY o frame)`; computed after WHERE/GROUP BY → filter rank results via CTE; default frame with ORDER BY = running to current row; `ROWS` vs `RANGE`; `LAG`/`LEAD` for row-to-row deltas; `ROW_NUMBER` for dedup; `PERCENTILE_CONT/DISC`.

**Conditional aggregation:** `COUNT(*) FILTER (WHERE ...)` (PG) or `COUNT(CASE WHEN ... THEN 1 END)` (portable).

**Subtotals:** `GROUP BY ROLLUP/CUBE/GROUPING SETS (...)`; label with `COALESCE`; distinguish with `GROUPING()`.

**NULL/expr:** `COALESCE` first non-NULL; `NULLIF(a, b)` NULL when equal (division guard); `GREATEST`/`LEAST`; `CASE` nests but keep it shallow.

**Dates:** `ts + INTERVAL '1 day'`; compare timestamps to timestamps; `DATE_TRUNC` for grouping; half-open ranges for "last N days".

**JSON/arrays:** `->` JSON, `->>` text, `@>` containment, `?` key exists, `jsonb_array_elements`, `ARRAY_AGG`/`UNNEST`, `x = ANY(arr)`.

**Writes:** batch inserts; `INSERT ... ON CONFLICT (col) DO UPDATE SET ... WHERE col IS DISTINCT FROM EXCLUDED.col`; `COPY` for loads; `RETURNING` to avoid read-after-write; wrap multi-statement writes in transactions; delete children before parents; batch large DELETEs.

**Senior takeaways:** windows change how you *think* about reports (no more self-joins for "previous row"); CTEs make complex queries reviewable; safe writes are transactional, batched, and verified with RETURNING.

> Next: Part 4 — Database Design: modeling, normalization, constraints, and schema patterns that decide whether your queries stay fast and correct for years.
