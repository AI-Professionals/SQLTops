# PART 1 — SQL Foundations

> This is the first file of a 15-part course. It defines the **shared example database** used by every later Part, so the schema below is worth skimming even if you already know some SQL.

---

## 1. What You Will Learn

This Part covers the absolute ground floor:

- What a database, a DBMS, and an RDBMS are — and why we bother.
- Tables, rows, columns, primary/foreign keys, relationships, schemas, constraints.
- OLTP vs OLAP — the two fundamentally different workloads.
- The core SQL statement structure and the first five clauses: `SELECT`, `FROM`, `WHERE`, `ORDER BY`, `LIMIT`.
- Data types, `NULL`, and casting.
- Filtering and expressions: comparison, logic, `IN`, `BETWEEN`, `LIKE`, regex, `CASE`, and common functions.

**Where this fits:** this is the beginner layer. Every later Part assumes you can read and write a basic `SELECT`. By the end you'll be able to explore any table in a real database and answer simple questions about its data.

---

## 2. Why This Matters in the Real World

Every application you've ever used — an online store, a bank app, a social feed — is backed by a database. When you click "checkout", the app doesn't keep your order in memory; it writes a row into an `orders` table. When the dashboard shows "3,412 orders today", it runs a query that counts rows.

The problem: data is messy, large, and shared. Thousands of users read and write the same rows at the same time, and the system must not lose or corrupt anything. SQL is the language humans use to talk to databases — and it is the single most transferable technical skill in the industry. This Part makes sure you can *read* the language before you learn to *think* in it.

---

## 3. Mental Model

Think of a relational database as a set of **spreadsheets that reference each other**.

```text
Your app (Python/Java/JS/...)
        |
        |  sends SQL text
        v
   SQL statement
        |
        v
  DBMS (PostgreSQL, MySQL, ...)
        |  parses, plans, executes
        v
   Tables (data on disk)
```

A table is a spreadsheet:

| customer_id | name  | email              | country |
|-------------|-------|--------------------|---------|
| 1           | Alice | alice@example.com  | US      |
| 2           | Bob   | bob@example.com    | DE      |

The magic of *relational* databases is that `orders` doesn't copy Alice's name — it stores her `customer_id` and you *join* to find the name. One fact, one place. That is the core idea you'll build on for the whole course.

---

## 4. The Shared Example Database

All examples in this course use one e-commerce database. Here is the schema (PostgreSQL syntax):

```sql
CREATE TABLE categories (
    category_id   SERIAL PRIMARY KEY,
    name          TEXT NOT NULL UNIQUE,
    description   TEXT
);

CREATE TABLE products (
    product_id    SERIAL PRIMARY KEY,
    category_id   INT NOT NULL REFERENCES categories(category_id),
    name          TEXT NOT NULL,
    price         NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    stock         INT NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE customers (
    customer_id   SERIAL PRIMARY KEY,
    name          TEXT NOT NULL,
    email         TEXT NOT NULL UNIQUE,
    country       TEXT,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    order_id      SERIAL PRIMARY KEY,
    customer_id   INT NOT NULL REFERENCES customers(customer_id),
    order_date    TIMESTAMPTZ NOT NULL DEFAULT now(),
    status        TEXT NOT NULL DEFAULT 'pending',
    total_amount  NUMERIC(12,2) NOT NULL DEFAULT 0
);

CREATE TABLE order_items (
    order_id      INT NOT NULL REFERENCES orders(order_id),
    product_id    INT NOT NULL REFERENCES products(product_id),
    quantity      INT NOT NULL CHECK (quantity > 0),
    unit_price    NUMERIC(10,2) NOT NULL,
    PRIMARY KEY (order_id, product_id)
);

CREATE TABLE payments (
    payment_id    SERIAL PRIMARY KEY,
    order_id      INT NOT NULL REFERENCES orders(order_id),
    amount        NUMERIC(12,2) NOT NULL,
    paid_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    method        TEXT NOT NULL
);

CREATE TABLE departments (
    department_id SERIAL PRIMARY KEY,
    name          TEXT NOT NULL UNIQUE
);

CREATE TABLE employees (
    employee_id   SERIAL PRIMARY KEY,
    department_id INT REFERENCES departments(department_id),
    name          TEXT NOT NULL,
    manager_id    INT REFERENCES employees(employee_id),  -- self-reference
    salary        NUMERIC(10,2) NOT NULL,
    hired_at      DATE NOT NULL
);

CREATE TABLE suppliers (
    supplier_id   SERIAL PRIMARY KEY,
    name          TEXT NOT NULL,
    country       TEXT
);

CREATE TABLE reviews (
    review_id     SERIAL PRIMARY KEY,
    product_id    INT NOT NULL REFERENCES products(product_id),
    customer_id   INT NOT NULL REFERENCES customers(customer_id),
    rating        INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    comment       TEXT,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
    CATEGORIES ||--o{ PRODUCTS : has
    ORDERS ||--o{ PAYMENTS : paid_by
    DEPARTMENTS ||--o{ EMPLOYEES : employs
    EMPLOYEES ||--o{ EMPLOYEES : manages
    PRODUCTS ||--o{ REVIEWS : reviewed_by
    CUSTOMERS ||--o{ REVIEWS : writes
```

Sample data used throughout the course:

| customer_id | name  | email             | country |
|-------------|-------|-------------------|---------|
| 1           | Alice | alice@example.com | US      |
| 2           | Bob   | bob@example.com   | DE      |
| 3           | Carol | carol@example.com | FR      |

| product_id | category_id | name          | price   | stock |
|------------|-------------|---------------|---------|-------|
| 1          | 1           | Laptop        | 999.00  | 12    |
| 2          | 1           | Mouse         | 29.99   | 100   |
| 3          | 2           | Coffee Mug    | 12.50   | 0     |
| 4          | 2           | Desk Lamp     | 45.00   | 33    |

| order_id | customer_id | order_date           | status  | total_amount |
|----------|-------------|----------------------|---------|--------------|
| 101      | 1           | 2026-01-05 10:00:00  | shipped | 1028.99      |
| 102      | 1           | 2026-02-11 14:30:00  | pending | 29.99        |
| 103      | 2           | 2026-02-15 09:15:00  | shipped | 57.50        |
| 104      | 3           | 2026-03-01 20:00:00  | pending | 12.50        |

You don't need to memorize this. You need to *recognize* it, because every example in the course refers back to it.

---

## 5. Concepts

### 5.1 Databases, DBMS, RDBMS

#### What Is It?

- **Database**: a collection of stored data.
- **DBMS (Database Management System)**: software that stores, organizes, and serves that data — PostgreSQL, MySQL, SQL Server, Oracle, SQLite.
- **RDBMS (Relational DBMS)**: a DBMS that stores data in tables with defined relationships between them.

#### Why Does It Exist?

Files (CSV, JSON) fail at scale: no concurrent access, no crash safety, no query language, no consistency rules. The DBMS adds all of that.

#### Mental Model

| Capability            | CSV file                  | RDBMS                  |
|-----------------------|---------------------------|------------------------|
| Write 2 users at once | Last write wins, corruption | Handled via locking/transactions |
| Ask a question        | You write a script        | `SELECT ... WHERE ...` |
| Enforce rules         | Nothing                   | Constraints            |
| Survive a crash       | Maybe                     | Yes (via logs)         |

#### Real-World Use

Every serious system uses a DBMS. SQLite in a mobile app, PostgreSQL behind a SaaS, Oracle in a bank.

---

### 5.2 Tables, Rows, Columns

#### What Is It?

- **Table** — a named collection of records (the spreadsheet).
- **Row** — one record (one customer, one order).
- **Column** — one attribute of a record (name, price, date).

#### Mental Model

A column has a *type* and a *name*; a row is one set of values for those columns. A table is defined by its columns plus the *constraints* on them.

#### Syntax

```sql
CREATE TABLE orders (
    order_id     INT PRIMARY KEY,
    customer_id  INT NOT NULL,
    total_amount NUMERIC(12,2)
);
```

---

### 5.3 Primary and Foreign Keys

#### What Is It?

- **Primary key (PK)**: the column(s) that uniquely identify a row. `order_id` for orders.
- **Foreign key (FK)**: a column that references the primary key of another table. `orders.customer_id → customers.customer_id`.

#### Why Does It Exist?

Without keys, you cannot tell rows apart, and tables cannot reference each other safely. A FK guarantees that an order always points at a *real* customer.

#### Example — a broken insert is rejected

```sql
-- Fails: customer 999 does not exist
INSERT INTO orders (customer_id, total_amount)
VALUES (999, 10.00);
```

#### Common Mistakes

- Using the wrong column as a PK (see Part 4 — surrogate vs natural keys).
- Forgetting FK constraints "because they slow inserts" (they barely do; data corruption is worse).
- Naming FKs inconsistently (`customer_id` vs `customer_ref` vs `cust`).

#### DO

- Every table gets a PK.
- Every FK references a PK (or a `UNIQUE` column).
- Name FK columns after the referenced table: `customer_id`.

#### DON'T

- Don't use a PK column that can change (e.g., email address).
- Don't delete rows without thinking about what references them.

#### Senior Insight

The PK/FK structure *is* the schema's documentation. A well-named schema can be read like a sentence: `orders.customer_id REFERENCES customers(customer_id)` reads "an order belongs to a customer". Design for that readability.

---

### 5.4 Relationships

#### What Is It?

The way tables connect: **one-to-one**, **one-to-many**, **many-to-many**. In SQL, relationships are always expressed with keys, not with links.

| Relationship | How it's modeled |
|---|---|
| One-to-many (customer → orders) | FK on the "many" side (`orders.customer_id`) |
| One-to-one (employee → locker) | FK + `UNIQUE` constraint |
| Many-to-many (product ↔ order) | Junction table (`order_items`) |

This is covered deeply in Part 4. For now: the `1 : N` arrow always points to the table holding the foreign key.

---

### 5.5 Schemas

#### What Is It?

Two meanings, both worth knowing:

1. **Logical schema** (general term): the structure of tables, columns, and constraints — the *shape* of the data. What we just defined.
2. **Namespace** (PostgreSQL/SQL Server): a container inside a database, e.g. `public`, `analytics`, `audit`. Fully qualified: `analytics.revenue_daily`.

#### Why Does It Exist?

You need to organize tables, and applications need a stable contract: "the `orders` table has these columns, of these types". The schema is that contract. Changes to it (Part 11) are a serious engineering activity.

---

### 5.6 Constraints

#### What Is It?

Rules the database enforces automatically:

| Constraint  | Enforces                                        |
|-------------|-------------------------------------------------|
| `PRIMARY KEY` | Uniqueness + not null, one per table          |
| `FOREIGN KEY` | Value must exist in the referenced table      |
| `UNIQUE`     | No duplicate values                            |
| `CHECK`      | Arbitrary condition, e.g. `price >= 0`         |
| `NOT NULL`   | Column must have a value                       |
| `DEFAULT`    | Value used when none is provided               |

#### Why Does It Exist?

Application code forgets, races, and has bugs. The database is the last line of defense. Put the rule *in the database* so no code path can violate it.

#### Example

```sql
-- Rejected: negative price
INSERT INTO products (category_id, name, price) VALUES (1, 'Free item', -5.00);
-- Rejected: duplicate email
INSERT INTO customers (name, email) VALUES ('Dup', 'alice@example.com');
```

#### Common Mistakes

- Enforcing rules only in the application layer ("we always validate in the API").
- Over-constraining: a `CHECK` that encodes business policy that changes weekly (see Part 4 — when normalization should stop).

---

### 5.7 OLTP vs OLAP

#### What Is It?

Two different jobs for databases:

- **OLTP (Online Transaction Processing)**: many small, fast, frequent reads/writes. Your app's day-to-day: create order, update stock, read one customer. Row-oriented storage, indexed lookups.
- **OLAP (Online Analytical Processing)**: few, huge, read-only queries that scan millions of rows and aggregate them. "Revenue per country this year." Column-oriented storage in data warehouses.

| | OLTP | OLAP |
|---|---|---|
| Query shape | `WHERE order_id = 123` | `SUM(...) GROUP BY ...` |
| Rows touched | 1–100 | millions–billions |
| Writes | Constant | Batch loads |
| Typical engine | PostgreSQL, MySQL | Snowflake, BigQuery, Redshift |
| Latency goal | milliseconds | seconds–minutes |

#### Why Does It Matter Now?

Every design decision in this course — indexes, normalization, partitioning, replication — makes sense only if you know which side of this divide you're on. Part 10 covers the OLAP world in depth.

---

### 5.8 SQL Syntax and Statement Structure

#### What Is It?

SQL is a **declarative** language: you say *what* you want, not *how* to get it. The DBMS decides the how (Part 6).

```sql
SELECT column1, column2      -- 1. which columns
FROM   table_name            -- 2. from which table
WHERE  condition             -- 3. filter rows first
GROUP BY column1             -- 4. group (Part 2)
HAVING condition             -- 5. filter groups (Part 2)
ORDER BY column1             -- 6. sort the result
LIMIT n;                     -- 7. cap the result
```

**Order of writing** ≠ **order of execution**. Conceptually, the database executes in this order:

```text
FROM  →  WHERE  →  GROUP BY  →  HAVING  →  SELECT  →  ORDER BY  →  LIMIT
```

This is the single most important mental model in SQL. Example: you **cannot** use a column alias from `SELECT` in `WHERE` (WHERE runs first), but you **can** use it in `ORDER BY`.

```sql
-- This works:
SELECT name, price * 1.2 AS price_with_tax
FROM products
ORDER BY price_with_tax DESC;

-- This fails: WHERE runs before SELECT, so the alias doesn't exist yet
SELECT name, price * 1.2 AS price_with_tax
FROM products
WHERE price_with_tax > 100;
```

Every later Part builds on this ordering. If a query "doesn't make sense", almost always the fix is remembering clause order.

---

### 5.9 SELECT, FROM, WHERE

#### What Is It?

- `SELECT` picks columns (and computes expressions).
- `FROM` names the table(s).
- `WHERE` filters rows *before* any grouping or ordering.

#### Example 1 — Beginner

```sql
SELECT name, price
FROM products;
```

| name       | price  |
|------------|--------|
| Laptop     | 999.00 |
| Mouse      | 29.99  |
| Coffee Mug | 12.50  |
| Desk Lamp  | 45.00  |

#### Example 2 — Intermediate

```sql
SELECT name, price
FROM products
WHERE price < 100
  AND stock > 0;
```

| name      | price |
|-----------|-------|
| Mouse     | 29.99 |
| Desk Lamp | 45.00 |

**Step-by-step:** read `products` → keep only rows where price < 100 *and* stock > 0 → return the two columns. Coffee Mug is excluded (stock = 0), Laptop is excluded (price ≥ 100).

#### Common Mistakes

- `SELECT *` in production — returns columns you don't need, breaks apps when columns change. Fine for exploration, not for code.
- Filtering in the wrong place: `WHERE` can't use aggregations or aliases (see clause order above).

#### DO

- List columns explicitly in production SQL.
- Put the most selective conditions first when you read a query — it documents intent (the planner decides order anyway).

---

### 5.10 ORDER BY

#### What Is It?

Sorts the result. Default is ascending (`ASC`), use `DESC` for descending.

```sql
SELECT product_id, name, price
FROM products
ORDER BY price DESC;
```

| product_id | name       | price  |
|------------|------------|--------|
| 1          | Laptop     | 999.00 |
| 4          | Desk Lamp  | 45.00  |
| 2          | Mouse      | 29.99  |
| 3          | Coffee Mug | 12.50  |

#### Common Mistakes

- Forgetting that `ORDER BY` on text sorts alphabetically (not by some "natural" order): `'100'` sorts before `'9'` in text.
- Sorting on a column without an index in large tables — see Part 6.
- NULL placement differs by engine (PostgreSQL: NULLs last by default ASC; SQL Server: NULLs first; MySQL: NULLs first ASC). Be explicit: `ORDER BY col ASC NULLS LAST`.

---

### 5.11 DISTINCT

#### What Is It?

Removes duplicate rows from the result.

```sql
SELECT DISTINCT country
FROM customers;
```

| country |
|---------|
| US      |
| DE      |
| FR      |

`DISTINCT` applies to the *whole row*: `SELECT DISTINCT country, name` removes rows where both columns repeat, not just `country`. For "unique values of one column", use `GROUP BY` (Part 2).

---

### 5.12 LIMIT / TOP / FETCH

#### What Is It?

Caps how many rows are returned.

| Dialect | Syntax |
|---|---|
| PostgreSQL, MySQL, SQLite | `LIMIT 10` |
| SQL Server | `TOP (10)` |
| SQL Server, PostgreSQL, Oracle | `OFFSET 5 ROWS FETCH NEXT 10 ROWS ONLY` (SQL Server); `LIMIT 10 OFFSET 5` (PostgreSQL) |

```sql
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 2;
```

| name      | price  |
|-----------|--------|
| Laptop    | 999.00 |
| Desk Lamp | 45.00  |

**Real-world use:** "top N" lists, paged UIs. Warning: plain `LIMIT/OFFSET` gets slow on deep pages — the keyset pattern in Part 2 is the production answer.

---

### 5.13 Aliases

#### What Is It?

Rename a table or column for the duration of a query.

```sql
SELECT p.name AS product_name,
       p.price AS unit_price
FROM products AS p;
```

- Table aliases: short, often single letters (`o` for orders). Required when joining (Part 2).
- Column aliases: rename output; also reusable in `ORDER BY` (not in `WHERE`).
- The `AS` keyword is optional in most dialects — but write it; it's clearer.

#### Common Mistakes

- Aliasing a column and then using it in `WHERE` (see clause order — it doesn't exist yet).
- Ambiguous names in joins: always qualify columns once a query touches two tables.

---

### 5.14 Comments

```sql
-- single-line comment

/* multi-line
   comment */
```

Use comments to explain *why* a query does something unusual, never to restate the SQL.

---

### 5.15 Data Types

#### What Is It?

Every column has a type: a set of legal values plus operations. Types matter because they determine correctness, storage size, and query speed.

| Category | PostgreSQL | Notes |
|---|---|---|
| Integer | `SMALLINT`, `INTEGER`, `BIGINT` | `INT`/`INTEGER` is fine for most counts |
| Exact decimal | `NUMERIC(p,s)` / `DECIMAL` | Money! Never use float for money |
| Floating point | `REAL`, `DOUBLE PRECISION` | Approximate — scientific data, not currency |
| Character | `TEXT`, `VARCHAR(n)`, `CHAR(n)` | `TEXT` and `VARCHAR` behave the same in PG |
| Boolean | `BOOLEAN` | `TRUE`/`FALSE`/`NULL` |
| Date/time | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ` | See below |
| Binary | `BYTEA` | Blobs; usually store files in object storage instead |
| JSON | `JSON`, `JSONB` | `JSONB` = binary, indexable, preferred |
| Arrays | `TEXT[]`, `INT[]` | PostgreSQL-specific |
| UUID | `UUID` | Globally unique IDs |
| Enumerated | `ENUM` / `CREATE TYPE` | Use sparingly; a lookup table is more flexible |

#### Money: never use floating point

```sql
-- WRONG: 0.1 + 0.2 = 0.30000000000000004
SELECT 0.1::double precision + 0.2::double precision;

-- RIGHT: exact
SELECT NUMERIC '0.1' + NUMERIC '0.2';  -- 0.3
```

This is not a nitpick: floating-point rounding has caused real financial losses. Currency is `NUMERIC`.

#### Date/time — the most misunderstood type

- `TIMESTAMP` (without time zone): "local wall-clock time", no timezone info.
- `TIMESTAMPTZ` (with time zone): an absolute instant, stored UTC, displayed in your session's zone.

Rule: **store `TIMESTAMPTZ`** for events (order placed, payment received). Only use `DATE`/`TIMESTAMP` when timezone genuinely doesn't apply (birth date, a "date only" fact). This decision saves entire classes of bugs (a "March 1 00:00" that is really "Feb 28 in another timezone").

---

### 5.16 NULL

#### What Is It?

`NULL` means **unknown / missing / not applicable** — it is *not* zero, *not* empty string, *not* false. It is a third truth value.

This one concept causes more wrong queries than any other. Internalize the truth table:

| Expression | Result |
|---|---|
| `NULL = 0` | `NULL` (unknown) |
| `NULL = NULL` | `NULL` (unknown!) |
| `NULL IS NULL` | `TRUE` |
| `NULL IS NOT NULL` | `FALSE` |
| `NULL AND FALSE` | `FALSE` (short-circuit) |
| `NULL OR TRUE` | `TRUE` |
| `NULL + 5` | `NULL` |
| `SUM(x)` over rows with NULLs | skips NULLs |
| `COUNT(*)` | counts rows, even with NULLs |
| `COUNT(col)` | counts only non-NULL values |

#### The classic bug

```sql
-- A customer with no country (NULL) is NOT returned:
SELECT name FROM customers WHERE country = 'US';
```

The fix for "not equal" is the classic trap:

```sql
-- WRONG: excludes NULL countries
SELECT name FROM customers WHERE country <> 'US';

-- RIGHT: explicitly include unknown countries
SELECT name FROM customers WHERE country <> 'US' OR country IS NULL;
```

In SQL, `WHERE country <> 'US'` evaluates to `NULL` (unknown) for a NULL country, and `WHERE` keeps only rows that evaluate to `TRUE`. NULL is neither kept nor rejected — it's simply *unknown*.

#### DO

- Always ask: "can this column be NULL, and what should the query do then?"
- Use `IS NULL` / `IS NOT NULL` to test.
- Use `COALESCE` to supply a fallback (Part 3).

#### DON'T

- Don't compare with `= NULL` (the most common beginner error in SQL).
- Don't use a magic value like `0` or `''` to mean "no value" — use NULL.
- Don't put `NOT NULL` on every column by reflex: missing data is information too.

---

### 5.17 Type Conversion / Casting

#### What Is It?

Converting a value from one type to another.

```sql
-- PostgreSQL
SELECT '42'::int, 3.7::int, price::text FROM products LIMIT 1;

-- Standard
SELECT CAST('42' AS INT);
```

Rules:

- Casting text → number requires the text to actually be a number.
- `3.7::int` rounds (PostgreSQL rounds, not truncates: `3.7::int = 4`).
- Casting `TIMESTAMPTZ` → `DATE` drops the time; casting to `TEXT` formats per session settings.
- Implicit casting happens when it's safe (`int` → `bigint`); risky casts (text → int) are explicit.

---

### 5.18 Comparison Operators

| Operator | Meaning | NULL note |
|---|---|---|
| `=` `<>` | equal / not equal | both yield NULL on NULL input |
| `<` `>` `<=` `>=` | ordering | same |
| `BETWEEN` | inclusive range | `x BETWEEN 10 AND 20` = `x >= 10 AND x <= 20` |
| `IN (...)` | membership | `x IN (1,2,3)`; NULL behaves as unknown |
| `LIKE` / `ILIKE` | pattern match | `%` any chars, `_` one char; `ILIKE` case-insensitive (PG) |
| `~` | regex (PG) | `name ~ '^L'` |

```sql
SELECT name, price
FROM products
WHERE price BETWEEN 20 AND 100
  AND name ILIKE '%m%';      -- Mouse, Coffee Mug, Desk Lamp
```

**Sargability warning (important for Part 6):** wrapping a column in a function usually disables index use.

```sql
-- WRONG (can't use index on order_date efficiently):
WHERE DATE(order_date) = '2026-02-11'

-- RIGHT (index-friendly range):
WHERE order_date >= '2026-02-11' AND order_date < '2026-02-12'
```

---

### 5.19 Logical Operators

- `AND` — both sides TRUE.
- `OR` — at least one side TRUE.
- `NOT` — negation.
- Precedence: `NOT` > `AND` > `OR`. Use parentheses; don't rely on memory.

```sql
SELECT name
FROM products
WHERE (category_id = 1 OR price < 30)
  AND stock > 0;
```

The classic senior interview point: `IN (…)` with NULL inside — `x IN (1, NULL)` behaves as `x = 1 OR x = NULL`, so a NULL `x` never matches. If you need "x is NULL or in the list", write it explicitly.

---

### 5.20 IN, BETWEEN, LIKE

Covered above; here is the practical summary table:

| Use case | Construct | Example |
|---|---|---|
| Exact set membership | `IN` | `WHERE country IN ('US','DE')` |
| Inclusive numeric/date range | `BETWEEN` | `WHERE order_date BETWEEN '2026-01-01' AND '2026-03-31'` |
| Pattern with wildcards | `LIKE` | `WHERE email LIKE '%@company.com'` |
| Case-insensitive pattern | `ILIKE` (PG) | `WHERE name ILIKE '%laptop%'` |
| Complex patterns | regex | `WHERE email ~ '^[a-z]+@'` |

Notes: `BETWEEN` on dates includes both endpoints — many people forget that `'2026-03-31'` is included and accidentally include the next day at midnight. For timestamps prefer a half-open range (`>=` and `<`).

---

### 5.21 CASE

#### What Is It?

SQL's `if/else`. Evaluates conditions in order and returns the first match.

```sql
SELECT
    order_id,
    total_amount,
    CASE
        WHEN total_amount >= 100 THEN 'large'
        WHEN total_amount >= 30  THEN 'medium'
        ELSE 'small'
    END AS order_size
FROM orders;
```

| order_id | total_amount | order_size |
|----------|--------------|------------|
| 101      | 1028.99      | large      |
| 102      | 29.99        | small      |
| 103      | 57.50        | medium     |
| 104      | 12.50        | small      |

Two syntaxes:

```sql
-- Simple CASE: equality on one expression
CASE status WHEN 'shipped' THEN 1 ELSE 0 END

-- Searched CASE: arbitrary conditions (preferred)
CASE WHEN status = 'shipped' THEN 1 ELSE 0 END
```

If no `WHEN` matches and there's no `ELSE`, the result is NULL. `CASE` is an *expression*, so it can appear in `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY` — anywhere a value can.

**Real-world use:** "conditional aggregation" (count only shipped orders) is one of the most common production patterns — see Part 3.

---

### 5.22 String, Numeric, and Date Functions

A toolkit you'll reach for constantly (PostgreSQL names; other dialects differ — see Part 13):

**Strings**

```sql
SELECT
    UPPER(name),
    LOWER(name),
    LENGTH(name),
    SUBSTRING(name FROM 1 FOR 3),
    LEFT(name, 3),
    TRIM('  hi  '),
    CONCAT(first_name, ' ', last_name),   -- or name || ' ' || name
    REPLACE(email, '@example.com', '@corp.com'),
    POSITION('@' IN email),
    SPLIT_PART(email, '@', 1)
FROM customers;
```

**Numbers**

```sql
SELECT
    ROUND(price, 1),
    CEIL(price), FLOOR(price), ABS(-5),
    GREATEST(price, 50), LEAST(price, 50),
    MOD(quantity, 2),
    POWER(2, 10)
FROM products;
```

**Dates**

```sql
SELECT
    order_date + INTERVAL '7 days',
    order_date - order_date,                    -- interval
    EXTRACT(YEAR FROM order_date),
    DATE_TRUNC('month', order_date),
    AGE(order_date),                            -- interval since now
    NOW(), CURRENT_DATE, CURRENT_TIMESTAMP
FROM orders;
```

**Function-in-WHERE trap** (repeated because it's the #1 performance mistake beginners make): functions on the *column* kill index usage. Functions on the *constant* are fine and often the right fix:

```sql
-- slow-ish (function on column):
WHERE EXTRACT(YEAR FROM order_date) = 2026

-- index-friendly (function on constant):
WHERE order_date >= '2026-01-01' AND order_date < '2027-01-01'
```

---

## 6. Common Mistakes — Part 1

### Beginner Mistakes

- `WHERE col = NULL` instead of `IS NULL`.
- Forgetting `;` — most tools tolerate it, but it matters in scripts and multi-statement batches.
- Mixing up clause order and believing `WHERE` runs after `SELECT`.
- `SELECT *` everywhere.
- Storing money as float.
- Case-insensitive thinking about strings — `'alice' <> 'Alice'` unless you `ILIKE`/`LOWER`.

### Intermediate Mistakes

- Putting functions on columns and wondering why indexes aren't used.
- `BETWEEN` on timestamps including unintended midnight boundaries.
- Comparing text and number types and relying on implicit casting.
- Using `VARCHAR(n)` with a magic size instead of `TEXT`.

### Senior Mistakes

- Choosing an engine (or data type) for the wrong workload — see OLTP vs OLAP.
- Over-constraining the schema with business rules that change (constraints are hard to migrate).
- Under-constraining the schema and letting garbage into the data.
- Not thinking about timezones until the first production incident.

---

## 7. Interview Questions

**Q1 (Beginner).** What is the difference between `WHERE` and `HAVING`?

**Q2 (Intermediate).** `SELECT * FROM t WHERE x = NULL;` — how many rows does it return, and why?

**Q3 (Intermediate).** Why can you use a column alias in `ORDER BY` but not in `WHERE`?

**Q4 (Advanced).** Your query is `WHERE DATE(order_date) = '2026-02-11'` and the index on `order_date` isn't used. Why, and how would you rewrite it?

**Q5 (Senior).** You're choosing the data types for a new `payments` table that will store amounts in EUR. What types do you pick, and what's your reasoning? What about `paid_at`?

### What a Strong Answer Should Mention

- **Q1:** `WHERE` filters rows before grouping; `HAVING` filters groups after. Same syntax, different stage of execution.
- **Q2:** Zero. `x = NULL` is `NULL` (unknown), and `WHERE` keeps only `TRUE`. Must use `IS NULL`.
- **Q3:** Clause execution order: `WHERE` runs before `SELECT` computes aliases; `ORDER BY` runs after.
- **Q4:** The function makes the column expression non-sargable; rewrite as a half-open range on the raw column.
- **Q5:** `NUMERIC(18,2)`-style exact decimal for amounts (never float), `TIMESTAMPTZ` for timestamps, session/transaction info for auditability; mention storing currency code and discussing conversion rates rather than assuming one currency.

---

## 8. Practice

**Level 1 — Understand.** Write a query that returns the name and price of all products that cost more than $30, sorted by price descending.

**Level 2 — Apply.** Return the names and emails of all customers who are NOT from the US, using the shared database, and explain how NULLs would be handled.

**Level 3 — Think.** Using only `SELECT`/`WHERE`, return each order with a text label: `'big'` if `total_amount >= 100`, `'small'` otherwise. Now explain why you couldn't filter on that label in the same query's `WHERE`.

**Level 4 — Production.** A column `status` in a legacy table stores `'0'` and `'1'` as text, with some NULLs. Write one query that returns `status` as a proper boolean where `'1'` → `TRUE`, `'0'` → `FALSE`, NULL → NULL. What could go wrong if the data contains other values?

### Solutions

**L1:**

```sql
SELECT name, price
FROM products
WHERE price > 30
ORDER BY price DESC;
```

**L2:**

```sql
SELECT name, email
FROM customers
WHERE country <> 'US' OR country IS NULL;
```

The `OR country IS NULL` is needed because `country <> 'US'` is NULL (unknown) for NULL countries, and only TRUE rows are kept. Whether you *want* to include them is a business decision — state it.

**L3:**

```sql
SELECT order_id,
       CASE WHEN total_amount >= 100 THEN 'big' ELSE 'small' END AS size
FROM orders;
```

Aliases/expressions computed in `SELECT` aren't visible in `WHERE` because WHERE runs first. To filter on `size`, wrap in a subquery or CTE (Part 3).

**L4:**

```sql
SELECT
    CASE
        WHEN status = '1' THEN TRUE
        WHEN status = '0' THEN FALSE
        ELSE NULL
    END AS status_bool
FROM legacy_table;
```

The `ELSE NULL` branch is not optional: any rogue value (e.g. `'yes'`, whitespace) would otherwise silently become NULL and corrupt your analytics. This is exactly the "garbage in, garbage out" defense you build at the data boundary — and the reason `CHECK` constraints exist.

---

## 9. Knowledge Check

1. What does RDBMS stand for, and what makes it "relational"?
2. Order these clauses by execution: `ORDER BY`, `WHERE`, `SELECT`, `FROM`, `LIMIT`.
3. `x IN (1, 2, NULL)` — can `NULL IN (1,2,NULL)` be TRUE? Why not?
4. Why is float wrong for money?
5. `COUNT(*)` vs `COUNT(column)` — difference with NULLs?
6. What does a `FOREIGN KEY` guarantee?
7. `TIMESTAMP` vs `TIMESTAMPTZ`: which do you use for "order placed at" and why?
8. Write a query: products whose name contains "m", case-insensitive, price between 20 and 100.
9. What is the result of `NULL OR TRUE`? Of `NULL AND FALSE`?
10. Why is `SELECT *` discouraged in production?

### Answers

1. Relational Database Management System; data is stored in tables related by keys rather than in isolated files.
2. `FROM → WHERE → SELECT → ORDER BY → LIMIT` (GROUP BY/HAVING slot between WHERE and SELECT).
3. No. `IN` with NULL is a chain of `=` comparisons; any comparison with NULL is NULL (unknown), never TRUE.
4. Binary floating point cannot represent many decimals exactly (0.1 + 0.2 ≠ 0.3); financial math needs exact `NUMERIC`.
5. `COUNT(*)` counts rows; `COUNT(col)` counts non-NULL values of col.
6. Every value in the FK column must exist in the referenced PK column (or be NULL, if allowed).
7. `TIMESTAMPTZ` — "when" is an instant in time, independent of where the viewer sits.
8. `SELECT name, price FROM products WHERE name ILIKE '%m%' AND price BETWEEN 20 AND 100;`
9. `TRUE` (a TRUE side dominates); `FALSE` (a FALSE side dominates). This is why `WHERE col <> 'US' OR col IS NULL` works.
10. It returns unknown/extra columns, can break applications on schema change, transfers more data, and hides which columns a query actually needs.

---

## 10. Cheat Sheet

**Clause order (conceptual execution):** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`

**NULL rules:** `= NULL` never matches; use `IS NULL`; arithmetic with NULL is NULL; `COUNT(col)` skips NULLs; `COALESCE` for fallbacks.

**Types:** money = `NUMERIC`; events = `TIMESTAMPTZ`; identifiers = `INT`/`BIGINT`/`UUID`; flexible text = `TEXT`.

**Keys:** PK = one unique non-null row identifier; FK = reference to another table's PK; name it `<table>_id`.

**Constraints are free insurance:** PK, FK, UNIQUE, CHECK, NOT NULL, DEFAULT — enforce at the database, not only in app code.

**Filtering:** `IN`, `BETWEEN` (inclusive), `LIKE`/`ILIKE` (`%` `_`), regex `~`. Put functions on constants, not columns (sargability).

**CASE:** expression, usable anywhere a value is; missing ELSE → NULL.

**Senior takeaways:** know OLTP vs OLAP before designing anything; the schema is a contract and a documentation artifact; NULL is a third truth value, not a bug to be eliminated.

> Next: Part 2 — Querying Data builds on these basics with sorting, aggregation, JOINs, subqueries, and set operations.
