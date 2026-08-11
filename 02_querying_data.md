# PART 2 — Querying Data

> Prerequisite: Part 1 — SQL Foundations (clause order, NULL, `IN`/`BETWEEN`/`LIKE`, basic `SELECT`).
> This Part is the heart of everyday SQL: sorting, pagination, aggregation, JOINs, subqueries, and set operations.

---

## 1. What You Will Learn

- Multi-column sorting, NULL ordering, and pagination (offset vs keyset).
- Aggregation: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`.
- All JOIN types and when each one is the right tool.
- Subqueries: scalar, correlated, `EXISTS`/`NOT EXISTS`, derived tables.
- Set operations: `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`.

After this Part you can answer most real-world data questions — "who are our best customers", "what products have never sold", "monthly revenue" — in a single well-formed query.

---

## 2. Why This Matters in the Real World

Your product manager asks: *"Show me the top 5 products by revenue, but only in categories that sold more than 10 units, and also give me customers who have never placed an order."* None of these are single-table questions. They all require combining multiple tables correctly and aggregating without losing rows or inventing duplicates.

The skills here are also where correctness failures live: a `LEFT JOIN` that silently becomes an `INNER JOIN`, a `GROUP BY` that double-counts, a `HAVING` vs `WHERE` mixup, a pagination query that skips or duplicates rows. If you master the semantics in this Part, you will write correct queries for the rest of your career.

---

## 3. Mental Model

```text
FROM both tables
        |
        v
   JOIN (combine rows per join condition)
        |
        v
   WHERE (filter rows)
        |
        v
   GROUP BY (collapse rows into groups)
        |
        v
   HAVING (filter groups)
        |
        v
   SELECT (compute columns/expressions)
        |
        v
   ORDER BY → LIMIT (shape the result)
```

Two ideas carry everything here:

1. **JOINs multiply**: an INNER JOIN returns every *combination* of rows that satisfies the condition. Wrong join condition → duplicate rows. This is the root of almost all "wrong numbers" bugs.
2. **GROUP BY collapses**: after grouping, you can only reference group columns and aggregate functions. Everything else must go through an aggregate.

---

## 4. Concepts

### 4.1 Multi-Column Sorting

#### What Is It?

Sorting by several columns: primary sort, then tie-breakers.

```sql
SELECT name, price, stock
FROM products
ORDER BY price DESC, stock ASC;
```

Products with equal price are ordered by stock ascending. Each column gets its own direction.

#### Example

```sql
SELECT order_id, customer_id, status, order_date
FROM orders
ORDER BY status, order_date DESC;
```

Orders grouped by status, newest first within each status. This is the everyday pattern: "all pending orders, newest on top".

#### Performance Note

Sorting is done in memory (or spilled to disk) unless an index already provides the order. A sort on an unindexed large table is expensive — Part 6.

---

### 4.2 NULL Ordering

#### What Is It?

Where NULLs go in a sort — and it differs per engine.

| Dialect | Default |
|---|---|
| PostgreSQL | NULLs **last** on ASC, **first** on DESC |
| MySQL | NULLs **first** on ASC |
| SQL Server | NULLs **first** on ASC |
| Oracle | NULLs **last** on ASC |

**Rule: never rely on the default.** Write it:

```sql
SELECT name, stock
FROM products
ORDER BY stock ASC NULLS LAST;   -- PostgreSQL
```

---

### 4.3 Pagination: OFFSET vs Keyset

#### What Is It?

Splitting results into pages.

**Offset pagination** (simple, everyone's first instinct):

```sql
SELECT order_id, total_amount
FROM orders
ORDER BY order_id
LIMIT 20 OFFSET 0;   -- page 1

LIMIT 20 OFFSET 20;  -- page 2
```

**Keyset (seek) pagination** (production-grade):

```sql
SELECT order_id, total_amount
FROM orders
WHERE order_id > :last_seen_id    -- last id of the previous page
ORDER BY order_id
LIMIT 20;
```

#### Why keyset wins

| | OFFSET | Keyset |
|---|---|---|
| Page 1000 of 1M rows | Must scan and discard 20,000 rows | Index seek straight to the key |
| New rows inserted while paging | Page shifts; duplicates/skips | Stable — anchored to last seen row |
| New rows inserted at the front | Page shifts; duplicates/skips | Stable — anchored to last seen row |
| Random access to "page 500" | Easy | Hard (only forward/backward) |

**Step-by-step (keyset):** the index on `order_id` is used to seek directly to `:last_seen_id`, then read the next 20 rows. Total work is constant per page — O(page size), not O(page number × page size).

**The trade-off:** OFFSET is fine for small tables and admin UIs; keyset is what you want for API endpoints and deep pages. Multi-column keysets need a composite sort key (`WHERE (a, b) > (:a, :b)`) — the tuple comparison syntax works in PostgreSQL; other engines need `a > :a OR (a = :a AND b > :b)`.

---

### 4.4 COUNT, SUM, AVG, MIN, MAX

#### What Is It?

Aggregate functions collapse many rows into one value.

| Function | Meaning | NULL behavior |
|---|---|---|
| `COUNT(*)` | number of rows | counts everything |
| `COUNT(col)` | number of non-NULL values | skips NULLs |
| `SUM(col)` | total | skips NULLs; NULL if all NULL |
| `AVG(col)` | mean | skips NULLs; NULL if all NULL |
| `MIN(col)` / `MAX(col)` | extremes | ignores NULLs |
| `COUNT(DISTINCT col)` | distinct non-NULL count | skips NULLs |

```sql
SELECT
    COUNT(*)                 AS total_orders,
    COUNT(DISTINCT customer_id) AS distinct_customers,
    SUM(total_amount)        AS revenue,
    AVG(total_amount)        AS avg_order_value,
    MIN(order_date)          AS first_order,
    MAX(order_date)          AS last_order
FROM orders;
```

| total_orders | distinct_customers | revenue | avg_order_value | first_order | last_order |
|---|---|---|---|---|---|
| 4 | 3 | 1128.98 | 282.245 | 2026-01-05 | 2026-03-01 |

#### Common Mistakes

- `AVG` on money stored as float (Part 1).
- Forgetting that `SUM` over zero rows returns NULL, not 0 — `COALESCE(SUM(x), 0)` when the app expects a number.
- `COUNT(1)` vs `COUNT(*)`: identical; pick `COUNT(*)` for readability.

---

### 4.5 GROUP BY

#### What Is It?

Splits rows into groups, then applies aggregates **per group**.

```sql
SELECT country, COUNT(*) AS customer_count
FROM customers
GROUP BY country;
```

| country | customer_count |
|---|---|
| US | 1 |
| DE | 1 |
| FR | 1 |

#### Why does it exist?

"Revenue per month", "orders per customer", "average price per category" — every per-something question is a GROUP BY.

#### The Rule That Saves You

> After `GROUP BY`, every column in the `SELECT` list must be either a **group column** or wrapped in an **aggregate**.

```sql
-- WRONG: which order_id? there are several per group
SELECT customer_id, order_id, SUM(total_amount)
FROM orders
GROUP BY customer_id;

-- RIGHT
SELECT customer_id, COUNT(*), SUM(total_amount)
FROM orders
GROUP BY customer_id;
```

(PostgreSQL 9.1+ is lenient here — it picks an arbitrary row. Other engines reject it. Either way, it's a bug.)

#### Grouping by multiple columns

```sql
SELECT status, DATE_TRUNC('month', order_date) AS month, COUNT(*) AS orders
FROM orders
GROUP BY status, month
ORDER BY month, status;
```

Groups by the *combination*: every distinct `(status, month)` pair is one group.

#### Performance Note

GROUP BY without an index on the group columns forces a full scan + sort (or hash). For the `(customer_id, order_date)` index question from interviews: `GROUP BY customer_id` can use that index; `GROUP BY order_date` cannot.

---

### 4.6 HAVING

#### What Is It?

`WHERE` for groups — filters **after** aggregation.

```sql
SELECT customer_id, COUNT(*) AS order_count, SUM(total_amount) AS spent
FROM orders
GROUP BY customer_id
HAVING COUNT(*) >= 2;
```

| customer_id | order_count | spent |
|---|---|---|
| 1 | 2 | 1058.98 |

#### The classic mixup

- `WHERE` filters rows **before** grouping → cannot use aggregates.
- `HAVING` filters groups **after** → can use aggregates, cannot use non-aggregate columns that aren't grouped.

```sql
-- Filtering customers first (rows), then grouping:
SELECT customer_id, COUNT(*)
FROM orders
WHERE status = 'shipped'          -- drops pending rows before grouping
GROUP BY customer_id;

-- Filtering groups:
SELECT customer_id, COUNT(*)
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 1;              -- drops customers with one order
```

These answer different questions. Mixing them up is the #1 aggregation interview mistake. Rule of thumb: if the condition is about a *row* (`status = 'shipped'`), use WHERE; if it's about a *group* ("more than 2 orders", "sum > 100"), use HAVING.

---

### 4.7 Aggregate + NULL Behavior

Repeated from the table above because it's the source of wrong reports:

- Aggregates skip NULLs (`SUM`/`AVG`/`COUNT(col)`).
- `AVG` of `(10, NULL, 20)` is 15, **not** 10 — NULL rows are ignored, not treated as zero.
- If you *want* zeros to participate, decide explicitly: `AVG(COALESCE(quantity, 0))`.
- `SUM` of all NULLs = NULL. `COUNT(*)` of NULL rows counts them.

---

### 4.8 JOINs

#### What Is It?

JOINs combine rows from two tables based on a condition. The mental model is nested loops: for each row in the left table, find matching rows in the right table, and decide what to keep based on the join type.

```text
INNER JOIN   keep only matches
LEFT JOIN    keep all left rows, NULL-pad right side when no match
RIGHT JOIN   mirror image of LEFT
FULL JOIN    keep everything from both sides, NULL-pad the missing side
CROSS JOIN   every left row × every right row (no condition)
```

#### INNER JOIN

```sql
SELECT o.order_id, c.name
FROM orders o
INNER JOIN customers c ON c.customer_id = o.customer_id;
```

| order_id | name |
|---|---|
| 101 | Alice |
| 102 | Alice |
| 103 | Bob |
| 104 | Carol |

A customer who never ordered appears **zero** times. Orders without a matching customer (shouldn't exist with a FK) would be dropped.

#### LEFT JOIN

```sql
SELECT c.name, COUNT(o.order_id) AS orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
GROUP BY c.name;
```

Every customer appears at least once; those without orders get NULL and count as 0.

#### The two classic LEFT JOIN bugs

**Bug 1 — the WHERE nullification.** Putting a condition on the *right* table's column in `WHERE` converts LEFT JOIN to INNER JOIN:

```sql
-- WRONG: this drops customers without shipped orders
SELECT c.name, o.status
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'shipped';

-- RIGHT: filter inside the ON clause
SELECT c.name, o.status
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.customer_id
   AND o.status = 'shipped';
```

Rows with no matching shipped order now have `o.status = NULL`, and the LEFT JOIN keeps them. `WHERE` filters rows **after** the join; `ON` decides matching **during** the join.

**Bug 2 — the fan-out.** Joining to a table with multiple matches per key multiplies rows:

```sql
-- Customer 1 has 2 orders × 2 payments = 4 rows for one customer
SELECT c.name, o.order_id, p.amount
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
JOIN payments p ON p.order_id = o.order_id;
```

If you then `SUM(p.amount)`, you get the right total *per payment* but if you `SUM(o.total_amount)` you double-count the order. **Aggregate before joining many-to-many chains** (subquery/CTE, Part 3), or join the order-level aggregation:

```sql
SELECT c.name, SUM(p.amount) AS paid
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
JOIN payments p ON p.order_id = o.order_id
GROUP BY c.name;
```

#### RIGHT JOIN

Symmetric to LEFT. Almost nobody writes RIGHT JOINs — same result by swapping table order. If you find yourself writing one, consider whether the query reads better the other way.

#### FULL OUTER JOIN

Keeps both sides; unmatched rows on either side get NULLs on the other. Use cases: comparing two lists for differences (e.g., products vs a target catalog, finding rows present in only one), reconciling systems.

```sql
SELECT p.name, s.name AS supplier
FROM products p
FULL OUTER JOIN suppliers s ON ... ;
```

#### CROSS JOIN

Every row of A × every row of B. Use deliberately: generating a calendar × category grid, test data, combinations. Accidentally (missing ON clause) it produces a **cartesian explosion** — a classic production incident ("the join suddenly returned 40 million rows").

#### Self Join

Joining a table to itself. The `employees.manager_id` self-reference is the canonical example:

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.employee_id = e.manager_id;
```

(LEFT so the CEO — who has no manager — still appears.) Self joins appear in hierarchies, date ranges, and "compare each row to the previous one" problems.

#### Multiple Joins and Join Order

```sql
SELECT c.name, p.name AS product, oi.quantity
FROM orders o
JOIN customers c     ON c.customer_id  = o.customer_id
JOIN order_items oi  ON oi.order_id    = o.order_id
JOIN products p      ON p.product_id   = oi.product_id
WHERE o.order_id = 101;
```

The *written* order is logical, not executional — the planner reorders freely (Part 6). What matters for correctness: the join *conditions* must form a connected path so you don't accidentally create a cartesian product.

#### Join Cardinality

Before writing a join, predict the row count:

| Pattern | Result rows |
|---|---|
| 1 customer, 2 orders, no match | INNER: 0, LEFT: 1 (NULLs) |
| 1 customer, 2 orders | 2 rows |
| 1 order, 2 items, 2 payments per order | 4 rows (fan-out) |
| no join condition | rows(A) × rows(B) |

Predict cardinality → you'll catch fan-out bugs before they corrupt reports.

#### Anti-Joins and Semi-Joins

These are *patterns*, not keywords — done with `NOT EXISTS`/`EXISTS` or `NOT IN` (see subqueries below):

- **Semi-join**: "rows from A that have *at least one* match in B" (no duplication even if many matches).
- **Anti-join**: "rows from A with *no* match in B" — customers who never ordered.

```sql
-- Anti-join: customers who never ordered
SELECT c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

**Why EXISTS over IN:** `NOT IN` misbehaves when the subquery contains NULLs — if the inner list contains a NULL, `NOT IN` returns *no rows at all* (every comparison is NULL/unknown). `NOT EXISTS` has no such trap. Senior engineers default to `EXISTS`/`NOT EXISTS`.

---

### 4.9 Subqueries

#### Scalar Subquery

Returns exactly one value (one row, one column). Usable anywhere a value is.

```sql
SELECT
    name,
    price,
    (SELECT AVG(price) FROM products) AS avg_price
FROM products;
```

If it returns more than one row → runtime error. If it returns nothing → NULL.

#### Correlated Subquery

A subquery that references the outer query — runs *once per outer row* conceptually.

```sql
-- Products whose price is above their category's average
SELECT p.name, p.price
FROM products p
WHERE p.price > (
    SELECT AVG(price) FROM products p2 WHERE p2.category_id = p.category_id
);
```

Correlated subqueries are often rewritten as JOINs on derived tables (below). Understand both — the interview asks for both.

#### EXISTS / NOT EXISTS

```sql
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.customer_id
      AND o.status = 'shipped'
);
```

`EXISTS` only cares whether *at least one* row matches — the `SELECT 1` is a convention. It stops at the first match, which makes it fast. **Never** select columns inside EXISTS.

#### IN vs EXISTS

| Situation | Prefer |
|---|---|
| Small static list from the query | `IN` |
| Large subquery / NULLs possible | `EXISTS` |
| "Has at least one match" | `EXISTS` (semi-join) |
| "No match" | `NOT EXISTS` (anti-join) |
| Comparing scalar values from a subquery | `IN` fine (no NULLs) |

Modern optimizers often rewrite IN with a subquery into a semi-join anyway — but `NOT IN` + NULLs is a *semantic* bug you must never ship.

#### Derived Tables

A subquery in `FROM` — must have an alias:

```sql
SELECT c.name, rev.total_spent
FROM customers c
JOIN (
    SELECT customer_id, SUM(total_amount) AS total_spent
    FROM orders
    GROUP BY customer_id
) rev ON rev.customer_id = c.customer_id;
```

This is the canonical fix for the fan-out problem: **aggregate in a subquery first, then join** — the derived table has exactly one row per customer.

---

### 4.10 Set Operations

#### What Is It?

Vertically combine *result sets* (same column count, compatible types): `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`.

| Operation | Meaning | Duplicates |
|---|---|---|
| `UNION` | rows from A or B | removed |
| `UNION ALL` | rows from A or B | kept (faster — no sort/dedup) |
| `INTERSECT` | rows in both | removed |
| `EXCEPT` / `MINUS` (Oracle) | rows in A not in B | removed |

```sql
SELECT customer_id FROM orders
EXCEPT
SELECT customer_id FROM payments;
```

Customers with orders but no payments — a reconciliation query, exactly what EXCEPT is for.

```sql
-- Combine data from two periods (same shape)
SELECT customer_id, total_amount, '2026-Q1' AS period
FROM orders WHERE order_date < '2026-04-01'
UNION ALL
SELECT customer_id, total_amount, '2026-Q2' AS period
FROM orders WHERE order_date >= '2026-04-01';
```

#### Rules

- Both sides must have the **same number of columns** with **compatible types**.
- Column names come from the first query.
- `ORDER BY`/`LIMIT` go at the **very end**, applying to the whole set.
- `UNION` performs a distinct — expensive on big sets. Use `UNION ALL` unless you need dedup.
- Don't use set operations where a JOIN answers the question. "Customers and orders" is a JOIN; "all customers + all suppliers" is a UNION.

#### Example — INTERSECT

```sql
-- Products that appear in at least one shipped order
SELECT product_id FROM order_items
INTERSECT
SELECT product_id FROM order_items oi
JOIN orders o ON o.order_id = oi.order_id AND o.status = 'shipped';
```

(Realistically you'd write this with EXISTS — INTERSECT shines when comparing whole result sets, e.g. two test environments' data.)

---

## 5. Common Mistakes — Part 2

### Beginner Mistakes

- `GROUP BY` with non-grouped, non-aggregated columns.
- `WHERE` on the right table of a LEFT JOIN (nullification).
- `NOT IN` with NULLs in the subquery → empty result.
- Forgetting table aliases in multi-table queries → ambiguous column errors.

### Intermediate Mistakes

- Fan-out: joining one-to-many to one-to-many and summing the wrong side.
- Aggregating after joining (double counting) instead of in a derived table.
- `UNION` instead of `UNION ALL` — silently paying for a sort you don't need.
- OFFSET pagination on deep pages.

### Senior Mistakes

- Choosing EXISTS vs IN based on folklore instead of reading the plan.
- Not predicting cardinality before writing joins.
- Treating "correct for this dataset" as "correct for all datasets" — GROUP BY semantics (NULL grouping, duplicate keys) must be verified against *edge cases*, not happy paths.

---

## 6. Real-World Scenarios

### Scenario 1 — E-commerce: monthly revenue with a breakdown

```sql
SELECT
    DATE_TRUNC('month', o.order_date) AS month,
    c.country,
    COUNT(DISTINCT o.order_id)          AS orders,
    SUM(oi.quantity * oi.unit_price)    AS revenue   -- from items, not orders.total
FROM orders o
JOIN order_items oi  ON oi.order_id   = o.order_id
JOIN customers c     ON c.customer_id = o.customer_id
WHERE o.status IN ('shipped', 'completed')
GROUP BY month, c.country
ORDER BY month, revenue DESC;
```

Note the `COUNT(DISTINCT ...)` — because joining items multiplies order rows, a plain `COUNT(o.order_id)` would over-count. Revenue is summed from the item level (the source of truth), not `orders.total_amount`.

### Scenario 2 — Support: customers with open issues who ordered recently

```sql
SELECT c.name, c.email
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
              AND o.order_date >= now() - INTERVAL '90 days')
  AND c.country = 'US';
```

### Scenario 3 — Inventory: products never sold

```sql
SELECT p.name
FROM products p
WHERE NOT EXISTS (SELECT 1 FROM order_items oi WHERE oi.product_id = p.product_id);
```

---

## 7. Interview Questions

**Q1 (Beginner).** Difference between `WHERE` and `HAVING`? Give a query using both.

**Q2 (Intermediate).** `LEFT JOIN` returns 10 rows. Add a condition on the right table in `WHERE` — how many rows now, and why?

**Q3 (Intermediate).** Why does `NOT IN` with a NULL-containing subquery return nothing? How do you fix it?

**Q4 (Advanced).** You have `customers` (1M) and `orders` (10M). Write the fastest query for "customers who placed an order this year". IN, EXISTS, or JOIN — and why? What does the planner likely do?

**Q5 (Senior).** A report sums revenue by joining `orders` to `order_items` to `payments` and gets numbers that are too high. Diagnose without seeing the data.

### What a Strong Answer Should Mention

- **Q1:** WHERE before grouping, HAVING after; example: `SELECT country, COUNT(*) FROM customers WHERE created_at > '2025-01-01' GROUP BY country HAVING COUNT(*) > 10`.
- **Q2:** Fewer or zero — the WHERE filter runs after the join and drops the NULL-padded rows; fix by putting the condition in ON.
- **Q3:** NULL comparisons are unknown → no rows satisfy "not equal to NULL"; fix with NOT EXISTS or `NOT IN (...)` over a subquery guaranteed non-NULL.
- **Q4:** EXISTS typically becomes a semi-join; JOIN can fan out; IN with subquery usually rewritten to semi-join too — mention reading EXPLAIN (Part 6) instead of guessing, and that `COUNT(DISTINCT)` fixes fan-out if you must JOIN.
- **Q5:** Cardinality bug — joining two one-to-many tables multiplies rows; sum at the leaf level (items) or pre-aggregate in derived tables; explain the fan-out principle.

---

## 8. Practice

**Level 1 — Understand.** List all products with their category name (INNER JOIN), sorted by category then price.

**Level 2 — Apply.** Monthly revenue per country (Scenario 1 above) — write it, then explain why `COUNT(DISTINCT o.order_id)` is required.

**Level 3 — Think.** Find customers who ordered in January 2026 but NOT in February 2026, using (a) NOT EXISTS, (b) EXCEPT. Which reads better, and when might results differ?

**Level 4 — Production.** A paged API for orders sorted by `order_date DESC` uses `LIMIT 20 OFFSET :n`. It starts duplicating rows. Explain why and rewrite using keyset pagination. What column(s) does the keyset need to be stable?

### Solutions

**L1:**

```sql
SELECT p.name, c.name AS category, p.price
FROM products p
JOIN categories c ON c.category_id = p.category_id
ORDER BY c.name, p.price;
```

**L2:** see Scenario 1. The DISTINCT is required because each order appears once per item row after the items join; without it, an order with 3 items counts 3 times.

**L3:**

```sql
-- (a)
SELECT DISTINCT o.customer_id
FROM orders o
WHERE o.order_date >= '2026-01-01' AND o.order_date < '2026-02-01'
  AND NOT EXISTS (SELECT 1 FROM orders o2
                  WHERE o2.customer_id = o.customer_id
                    AND o2.order_date >= '2026-02-01' AND o2.order_date < '2026-03-01');

-- (b)
SELECT customer_id FROM orders
WHERE order_date >= '2026-01-01' AND order_date < '2026-02-01'
EXCEPT
SELECT customer_id FROM orders
WHERE order_date >= '2026-02-01' AND order_date < '2026-03-01';
```

Both deduplicate (EXCEPT removes duplicates; (a) uses DISTINCT). Results can differ only if you want *order counts* rather than distinct customers — then (a) is wrong and you'd need a different approach entirely.

**L4:** OFFSET pagination drifts when rows are inserted/deleted between page loads — the offset no longer corresponds to the same rows, causing skips and duplicates. Keyset:

```sql
WHERE (order_date, order_id) < (:last_date, :last_id)   -- newest-first pagination
ORDER BY order_date DESC, order_id DESC
LIMIT 20;
```

The keyset must include a unique tie-breaker (`order_id`) — otherwise two orders with the same timestamp make the comparison ambiguous and rows can repeat or vanish. Use a composite index `(order_date DESC, order_id DESC)` (Part 6).

---

## 9. Knowledge Check

1. What is the difference between INNER and LEFT JOIN, in terms of rows?
2. What does `GROUP BY status, month` produce?
3. Why can't you use `COUNT(*)` in WHERE?
4. What happens when you `SUM` a column that is all NULLs?
5. Name the four set operations and what each does about duplicates.
6. When would `UNION ALL` be faster than `UNION`?
7. What is a correlated subquery? Give one example.
8. Why is `NOT EXISTS` safer than `NOT IN`?
9. What is the fan-out problem? How do derived tables fix it?
10. CROSS JOIN with 1,000 × 2,000 rows produces how many rows?

### Answers

1. INNER keeps only matching pairs; LEFT keeps all left rows and NULL-pads unmatched right columns.
2. One group per distinct (status, month) combination.
3. WHERE runs before GROUP BY; aggregates don't exist yet.
4. NULL (not 0) — aggregate of zero non-NULL values is NULL.
5. UNION (dedup), UNION ALL (keeps all), INTERSECT (dedup), EXCEPT (dedup).
6. UNION ALL skips the sort/dedup pass — on large sets that's significant.
7. A subquery that references columns of the outer query, conceptually re-evaluated per outer row.
8. NULL inside the subquery makes every NOT IN comparison unknown → empty result; NOT EXISTS is immune.
9. Joining two one-to-many chains multiplies rows and double-counts; pre-aggregating into a derived table (one row per key) avoids it.
10. 2,000,000 rows.

---

## 10. Cheat Sheet

**Sorting:** multi-column `ORDER BY a, b DESC`; always write `NULLS FIRST/LAST` explicitly.

**Pagination:** OFFSET for small/admin use; keyset (`WHERE (col, id) < (:v, :id)`) for production APIs and deep pages.

**Aggregation:** GROUP BY columns must be grouped or aggregated; WHERE filters rows, HAVING filters groups; `COUNT(DISTINCT x)` for de-dup counts; `COALESCE(SUM(x),0)` for zero-friendly totals.

**JOINs:** INNER keeps matches; LEFT keeps left side (filter right side in ON, never WHERE); FULL keeps both; CROSS needs no condition — verify you meant it; predict cardinality before writing.

**Subqueries:** scalar = one value; correlated = references outer; EXISTS/NOT EXISTS = semi/anti-join; derived tables in FROM need aliases and fix fan-out.

**Set ops:** same shape required; `UNION` dedups, `UNION ALL` doesn't; ORDER BY/LIMIT at the very end; EXCEPT = "in A but not B".

**Senior takeaways:** the plan matters more than folklore (IN vs EXISTS); aggregate at the right granularity; LEFT JOIN semantics are "keep the anchor side" — filter in ON when you need to keep unmatched rows.

> Next: Part 3 — Intermediate SQL turns these building blocks into production-grade queries with CTEs, window functions, advanced expressions, and data modification.
