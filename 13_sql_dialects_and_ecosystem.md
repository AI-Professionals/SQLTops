# PART 13 — SQL Dialects & Ecosystem

> Prerequisite: Parts 1–12. Everything so far used PostgreSQL-style SQL. This Part maps the same concepts onto the other major engines and cloud warehouses — so you can move between them without relearning SQL.

---

## 1. What You Will Learn

- The major engines: PostgreSQL, MySQL, SQL Server (T-SQL), Oracle (PL/SQL), SQLite.
- Cloud data warehouses: Snowflake, BigQuery, Redshift, Databricks SQL.
- Dialect differences across the board: data types, functions, pagination, upserts, JSON, window functions, transactions, indexing, stored procedures.

---

## 2. Why This Matters in the Real World

SQL is one language with ten accents. Every company has a stack; most engineers touch at least two engines in a career, and interviews expect you to name the differences. The skill is not memorizing syntax — it's knowing **which concepts are universal** (JOINs, GROUP BY, NULL semantics) and **which are dialect-specific** (pagination syntax, upsert keywords, JSON operators, isolation defaults). This Part draws that line once and for all.

---

## 3. Mental Model

```text
Universal core (everything covered in Parts 1–3):
  SELECT/FROM/WHERE/GROUP BY/HAVING/ORDER BY/LIMIT-ideas
  JOINs, subqueries, CTEs (mostly), aggregation

Dialect layer:
  syntax details   → LIMIT vs TOP vs FETCH vs ROWNUM
  features         → MERGE vs ON CONFLICT vs ON DUPLICATE KEY
  defaults         → isolation levels, NULL ordering, case sensitivity
  ecosystem        → extensions, replication, managed services
```

Learn the universal core once; learn each dialect's *table of differences* when you touch it.

---

## 4. Concepts

### 4.1 PostgreSQL

The reference of this course. Strengths:

- Standards-compliant, feature-rich: `jsonb`, arrays, `FILTER`, window functions, `RETURNING`, `ON CONFLICT`, partial/expression indexes, `CREATE INDEX CONCURRENTLY`, RLS, extensions (PostGIS, pg_trgm, timescaledb).
- MVCC, WAL, logical/physical replication, vacuum discipline (Parts 5–8).
- Ecosystem: managed (RDS, Aurora, Cloud SQL), self-hosted, thousands of extensions.

**Watch out:** vacuum/autovacuum is *your* discipline; bloat is the failure mode (Part 7). `SERIAL` vs `IDENTITY` (standard) — prefer `GENERATED ... AS IDENTITY` in new code.

### 4.2 MySQL

The most-deployed OLTP engine (default for LAMP/WordPress, InnoDB).

Key differences from PostgreSQL:

| Topic | MySQL (InnoDB) | PostgreSQL |
|---|---|---|
| Storage | clustered by PK (rows ordered by PK) | heap + indexes |
| Transactions | default REPEATABLE READ (locking-based) | READ COMMITTED (MVCC snapshots) |
| `AUTO_INCREMENT` | per-table counter | `SERIAL`/`IDENTITY` sequence |
| Case sensitivity | table/column names: OS-dependent; string comparison depends on collation (often case-insensitive!) | identifiers lowercased; strings case-sensitive (`=`) |
| JSON | `JSON` type (text-backed, valid JSON) | `jsonb` (binary, indexable) |
| Upsert | `INSERT ... ON DUPLICATE KEY UPDATE` | `INSERT ... ON CONFLICT DO UPDATE` |
| Indexes | B-tree, FULLTEXT, spatial; no partial/expression indexes (functional indexes via generated columns) | everything incl. partial/expression/BRIN/GIN/GiST |
| Full outer join | not supported (simulate with UNION) | supported |
| CTEs/windows | supported 8.0+ | fully supported |

**Watch out:** `REPEATABLE READ` + `SELECT ... FOR UPDATE` behaves like serializable-ish in some cases; the infamous `SELECT ... FOR UPDATE` gap locks and deadlocks under `DELETE ... WHERE range`; string comparison depends on **collation** (don't assume case behavior); full-text defaults differ (InnoDB FULLTEXT with its own syntax).

### 4.3 SQL Server (T-SQL)

Microsoft's enterprise OLTP engine.

| Topic | T-SQL |
|---|---|
| Pagination | `OFFSET n ROWS FETCH NEXT m ROWS ONLY` (ORDER BY required); older: `TOP` |
| Upsert | `MERGE` (be careful — known bugs) or separate `UPDATE`/`INSERT` |
| Identity | `IDENTITY(1,1)`; `SEQUENCE` objects |
| Strings | `LEN` (excludes trailing spaces), `CHARINDEX`, `REPLACE`, `LEFT/RIGHT`, `+` concat |
| Dates | `GETDATE()`, `SYSDATETIME()`, `DATEDIFF`, `DATEADD`, `FORMAT` |
| Top-N | `SELECT TOP (10) ...` |
| Windows | full support (standard syntax) |
| `NULL` ordering | NULLs first on ASC by default — set explicitly |
| Schemas | namespaces standard (`dbo` default) |
| Temp tables | `#temp` (session), `##global`, table variables `@t` — a big part of T-SQL culture |

**Watch out:** `MERGE` has documented bugs (unexpected unique violations, trigger misfires, plan problems) — many DBAs forbid it in favor of explicit UPDATE/INSERT; `GETDATE()` vs `SYSDATETIME()` precision; `VARCHAR` vs `NVARCHAR` (Unicode) decisions; snapshot isolation is optional (off by default) — the MVCC-ish behavior isn't automatic.

### 4.4 Oracle (PL/SQL)

The enterprise heavyweight (banks, telcos, government).

| Topic | Oracle |
|---|---|
| Pagination | `OFFSET n ROWS FETCH NEXT m ROWS ONLY` (12c+); older: `ROWNUM` (applied before ORDER BY — the classic trap: filter after sorting via subquery) |
| Upsert | `MERGE` |
| Identity | `IDENTITY` (12c+) or sequences + triggers (legacy) |
| Strings | `||` concat (NULL = empty-ish behavior), `INSTR`, `SUBSTR`, `NVL`/`NVL2`/`COALESCE` |
| Dates | `SYSDATE`, `SYSTIMESTAMP`, `TO_DATE`, date arithmetic in *days* |
| NULL ordering | NULLs last on ASC by default |
| Dual | `SELECT ... FROM dual` for expressions without a table |
| PL/SQL | blocks `BEGIN ... END;`, packages, `EXCEPTION WHEN ...` |
| Hints | `/*+ INDEX(t idx) */` optimizer hints are mainstream culture |

**Watch out:** date semantics — a `DATE` column includes time-of-day, and `TO_DATE('2026-02-11','YYYY-MM-DD')` compares at midnight; `VARCHAR2` treats empty string as NULL; `ROWNUM` pagination is a classic interview trap; optimizer hints are common because the cost-based optimizer is notoriously quirky; `SELECT ... FOR UPDATE` + `NOWAIT` culture.

### 4.5 SQLite

The embedded, file-based engine — in every phone and browser.

| Topic | SQLite |
|---|---|
| Model | one file, zero server, embedded library |
| Types | **dynamic typing** — a column can hold any type (affinity, not strict) |
| Transactions | ACID with locking; single writer (WAL mode allows concurrent readers) |
| Pagination | `LIMIT ... OFFSET` |
| Upsert | `INSERT ... ON CONFLICT DO UPDATE` (3.24+) |
| Dates | no date/time type — TEXT/INTEGER (unix epoch)/REAL conventions |
| ALTER | limited — no DROP COLUMN/ALTER TYPE (older versions); table rebuild needed |
| Concurrency | not a server: it's for embedded/local, not high concurrency |

**Watch out:** dynamic typing means "it worked with a string where I expected a number" bugs; no concurrent writers; use it where it shines (local storage, tests, tools, prototypes) and don't push it to server workloads. This course's SQL runs fine in SQLite for practice — a great way to experiment locally.

### 4.6 Cloud Data Warehouses

All are columnar, massively parallel, and charge for compute + storage. SQL differences are real but follow the same OLAP logic (Part 10).

#### Snowflake

- Separate storage (object store) and compute (virtual warehouses) — pause/resume, auto-scaling.
- SQL: ANSI-ish with `LATERAL FLATTEN` for semi-structured, `QUALIFY` (filter window results directly!), `COPY INTO` for loads, time travel (`AT (TIMESTAMP => ...)`), zero-copy cloning.
- `QUALIFY` is worth knowing — it removes the CTE-wrap for top-N:

```sql
SELECT product_id, revenue,
       ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY revenue DESC) AS rn
FROM fact_sales
QUALIFY rn <= 3;
```

#### BigQuery

- Serverless, petabyte-scale, Google storage + Dremel/BigQuery engine.
- SQL: `UNNEST` for arrays, `STRUCT`/`JSON` types, `PARTITION BY` (physical, on a date) + `CLUSTER BY` (physical sort), `APPROX_*` aggregates, `#legacySQL` (deprecated — use standard SQL), big JOIN/SELECT policies.
- **Cost model:** you pay for bytes *scanned* — `SELECT *` is financially punished; partition/cluster pruning is money, not just speed.

```sql
SELECT user_id, event.name, event.ts
FROM `project.dataset.events`,
UNNEST(events) AS event
WHERE DATE(event.ts) >= '2026-01-01';
```

#### Redshift

- PostgreSQL-derived, MPP (leader + compute nodes), columnar.
- SQL: mostly Postgres-flavored with differences (no `ON CONFLICT`, `MERGE` semantics via `DELETE/INSERT`, `UNLOAD`/`COPY` from S3, `SORTKEY`/`DISTKEY` design — the pre-`CLUSTER BY` way to optimize scans).
- Design culture: **distribution keys** (like sharding) + **sort keys** (like clustering) are decided at table creation; choosing them is the Redshift equivalent of index design.

#### Databricks SQL

- Lakehouse (Delta Lake) — SQL over data in object storage with ACID.
- SQL: Spark SQL-ish; `MERGE INTO` for upserts (Delta), `OPTIMIZE`/`ZORDER BY` for layout, `GENERATE`/`REFRESH` for materialized views (Databricks SQL), `%sql` notebooks.
- The lakehouse pitch: one copy of data, both warehouse SQL and data-engineering workloads.

### 4.7 Dialect Differences — The Master Table

| Topic | PostgreSQL | MySQL | SQL Server | Oracle | SQLite | Snowflake | BigQuery | Redshift |
|---|---|---|---|---|---|---|---|---|
| Limit/pagination | `LIMIT/OFFSET` | `LIMIT/OFFSET` | `TOP` / `OFFSET..FETCH` | `OFFSET..FETCH` / `ROWNUM` | `LIMIT/OFFSET` | `LIMIT/OFFSET` | `LIMIT/OFFSET` | `LIMIT/OFFSET` |
| Upsert | `ON CONFLICT` | `ON DUPLICATE KEY UPDATE` | `MERGE` | `MERGE` | `ON CONFLICT` | `MERGE` | `MERGE` | `MERGE` (or delete+insert) |
| JSON | `jsonb`, `@>`, `->>` | `JSON`, `->`, `->>` | `JSON`, `JSON_VALUE/OPENJSON` | `JSON_VALUE/JSON_TABLE` | `JSON1` ext | `VARIANT`, `:` | `JSON`/`STRUCT`, `UNNEST` | `SUPER`, `JSON_EXTRACT_PATH_TEXT` |
| Windows | full | 8.0+ | full | full | 3.25+ | full | full | full |
| Transaction default | READ COMMITTED | REPEATABLE READ | READ COMMITTED | READ COMMITTED | serialized per-writer | (DML on tables) | (MVCC, snapshot) | READ COMMITTED-ish |
| NULL sort (ASC) | last | first | first | last | first | last | last | last |
| Case-sensitive strings | yes (`=` collation-aware) | collation-dependent (often insensitive) | collation-dependent | yes (binary?) | yes (BINARY) | yes (collation) | yes | collation-aware |
| Stored logic | PL/pgSQL | stored procedures | T-SQL | PL/SQL | (app-side) | SQL/JS | SQL/JS (UDF) | PL/pgSQL-ish |
| Concat | `\|\|` | `CONCAT` | `+` | `\|\|` | `\|\|` | `\|\|`/`CONCAT` | `CONCAT` | `\|\|`/`CONCAT` |
| `ILIKE` | yes | `LOWER(col) LIKE` | no (`COLLATE`) | no | no | `ILIKE` | no | no |
| Generate series | `generate_series` | recursive CTE | recursive CTE | `CONNECT BY` / recursive | recursive CTE | `GENERATOR` | `GENERATE_ARRAY`/`UNNEST` | `generate_series`-ish |
| Approx distinct | `COUNT(DISTINCT)` / HLL ext | `COUNT(DISTINCT)` | `APPROX_COUNT_DISTINCT` | `APPROX_COUNT_DISTINCT` | `COUNT(DISTINCT)` | `APPROX_COUNT_DISTINCT` | `APPROX_COUNT_DISTINCT` | `APPROX_COUNT_DISTINCT` |

**Data types differ too:** integer families (`INT`/`BIGINT` everywhere), money (`NUMERIC`/`DECIMAL` standard), text (`TEXT`/`VARCHAR`/`NVARCHAR`), booleans (`BOOLEAN` in PG/Snowflake/Redshift, `TINYINT(1)`/`BOOL` in MySQL, `BIT` in SQL Server), timestamps (`TIMESTAMPTZ` vs `DATETIMEOFFSET` vs `TIMESTAMP WITH TIME ZONE`), UUIDs (`UUID` in PG; `UNIQUEIDENTIFIER` in SQL Server; `UUID` string-ish elsewhere).

**Function names differ** (`LENGTH` vs `LEN`, `SUBSTRING` vs `SUBSTR`, `NOW()` vs `CURRENT_TIMESTAMP` vs `SYSDATE`) — but the *concepts* from Part 1 (date arithmetic, string manipulation, casting) transfer directly.

---

## 5. Common Mistakes — Part 13

### Beginner Mistakes

- Assuming `LIMIT` exists everywhere (Oracle pre-12c, SQL Server `TOP`).
- Assuming string comparison behaves the same (MySQL collations are case-insensitive by default!).
- `ROW_NUMBER() OVER ()` without ORDER BY — legal but arbitrary in most engines.

### Intermediate Mistakes

- Porting a query character-for-character instead of translating concepts (e.g., MySQL `LIMIT` → SQL Server `OFFSET..FETCH` needs ORDER BY).
- Forgetting per-engine isolation defaults (MySQL RR vs PG RC) when reasoning about a concurrency bug.
- Redshift `DISTKEY`/`SORTKEY` designed like PostgreSQL indexes (they're physical layout, chosen at creation).

### Senior Mistakes

- Choosing an engine for features rather than operational model (a bank choosing MySQL for "speed", a startup choosing Oracle for "maturity").
- Designing for the engine's defaults instead of its *documented behaviors* (MySQL without knowing RR; SQL Server without snapshot isolation; Oracle without understanding the CBO).
- Ignoring the managed-service reality: cloud features (auto-scale, backups, point-in-time) often matter more than dialect details.

---

## 6. Real-World Scenarios

### Scenario 1 — Porting pagination from PostgreSQL to SQL Server

```sql
-- PostgreSQL
SELECT * FROM orders ORDER BY order_id LIMIT 20 OFFSET 40;
-- SQL Server (ORDER BY is mandatory for OFFSET..FETCH)
SELECT * FROM orders ORDER BY order_id OFFSET 40 ROWS FETCH NEXT 20 ROWS ONLY;
```

The keyset pattern (Part 2) is dialect-agnostic — one more reason it's the production default.

### Scenario 2 — The upsert translation

```sql
-- PostgreSQL
INSERT INTO products (...) VALUES (...) ON CONFLICT (product_id) DO UPDATE SET price = EXCLUDED.price;
-- MySQL
INSERT INTO products (...) VALUES (...) ON DUPLICATE KEY UPDATE price = VALUES(price);
-- SQL Server / Oracle
MERGE INTO products t USING (SELECT :pid AS product_id, :price AS price) s
ON t.product_id = s.product_id
WHEN MATCHED THEN UPDATE SET price = s.price
WHEN NOT MATCHED THEN INSERT (...) VALUES (...);
```

### Scenario 3 — Top-N in Snowflake vs the CTE everywhere else

```sql
-- Everywhere else: CTE + ROW_NUMBER + outer filter (Part 3)
-- Snowflake: QUALIFY removes the wrapper
SELECT ..., ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY revenue DESC) AS rn
FROM fact_sales
QUALIFY rn <= 3;
```

### Scenario 4 — Redshift physical design

```sql
-- Distribution: customer_id spreads rows across slices; orders join customers on it
CREATE TABLE orders (
    ...
) DISTKEY (customer_id) SORTKEY (order_date);
```

`DISTKEY` = the shard key (Part 9) — joins on the distkey are local; `SORTKEY` = physical order enabling range pruning. Decided at creation, painful to change.

---

## 7. Interview Questions

**Q1 (Beginner).** How do you limit results in PostgreSQL, SQL Server, and Oracle?

**Q2 (Intermediate).** Your app runs on MySQL; a query's results "look wrong" because `WHERE name = 'Alice'` also returns 'alice'. Explain and fix.

**Q3 (Intermediate).** What is the default isolation level in MySQL vs PostgreSQL, and why does it matter for a deadlock investigation?

**Q4 (Advanced).** You're porting a `LEFT JOIN ... WHERE right_col IS NULL` anti-join from PostgreSQL to MySQL — anything to watch? And `FULL OUTER JOIN`?

**Q5 (Senior).** Choose a database for: (a) a bank's core ledger, (b) a mobile app's local cache, (c) a petabyte analytics platform, (d) a 10k-user SaaS. Justify each choice in one or two sentences.

### What a Strong Answer Should Mention

- **Q1:** `LIMIT` (PG/MySQL/SQLite), `TOP (n)` (SQL Server), `OFFSET n ROWS FETCH NEXT m ROWS ONLY` (SQL Server/Oracle 12c+), legacy Oracle `ROWNUM` (and its ordering trap).
- **Q2:** collation — MySQL default collations are case-insensitive; fix with a case-sensitive collation (`utf8mb4_bin`), `BINARY`, or design decision (case-insensitive emails may be intended).
- **Q3:** MySQL = REPEATABLE READ (locking; gap locks under range scans — deadlock-prone patterns), PostgreSQL = READ COMMITTED (MVCC); a deadlock investigation must account for the engine's locking model (gap locks in MySQL vs row locks + vacuum in PG).
- **Q4:** `NOT IN` + NULLs is broken everywhere (Part 2) — use `NOT EXISTS`; MySQL lacks `FULL OUTER JOIN` — simulate with `LEFT JOIN UNION RIGHT JOIN`; also MySQL's derived tables materialize (older versions) affecting plan quality.
- **Q5:** (a) Oracle/SQL Server/PostgreSQL — mature ACID, PL/SQL-T-SQL, audit features; (b) SQLite — embedded, zero-server; (c) Snowflake/BigQuery/Redshift — columnar MPP, petabyte scale; (d) PostgreSQL — full features, operational maturity at modest scale, easy growth to replicas. The reasoning (transactional integrity vs embedded simplicity vs analytical scale vs operational fit) matters more than the pick.

---

## 8. Practice

**Level 1 — Understand.** Translate this query into SQL Server and Oracle (12c+): `SELECT * FROM orders ORDER BY order_date DESC LIMIT 10;`

**Level 2 — Apply.** Given MySQL's `INSERT ... ON DUPLICATE KEY UPDATE` and PostgreSQL's `ON CONFLICT`, write both for "update stock if exists, insert otherwise" on `(product_id)`.

**Level 3 — Think.** Explain the `ROWNUM` pagination trap: why does `SELECT * FROM t WHERE ROWNUM <= 10 ORDER BY x` not return the top-10 by x, and what's the correct old-Oracle pattern?

**Level 4 — Production.** You're choosing between PostgreSQL and MySQL for a new multi-tenant SaaS with complex reporting queries (JSON filters, window functions, full-text) and 50/50 read-write. Write your evaluation criteria and your pick.

### Solutions

**L1:**

```sql
-- SQL Server
SELECT TOP (10) * FROM orders ORDER BY order_date DESC;
-- SQL Server (standard) / Oracle 12c+
SELECT * FROM orders ORDER BY order_date DESC OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;
```

**L2:**

```sql
-- PostgreSQL
INSERT INTO products (product_id, stock) VALUES (:pid, :qty)
ON CONFLICT (product_id) DO UPDATE SET stock = EXCLUDED.stock;

-- MySQL
INSERT INTO products (product_id, stock) VALUES (:pid, :qty)
ON DUPLICATE KEY UPDATE stock = VALUES(stock);
```

**L3:** `ROWNUM` is assigned *as rows are produced*, before ORDER BY — so it numbers rows in scan order, then sorts; you get 10 arbitrary rows, not the top-10. Correct pattern: subquery sorts first, then the outer query applies ROWNUM:

```sql
SELECT * FROM (SELECT * FROM orders ORDER BY order_date DESC) WHERE ROWNUM <= 10;
```

**L4:** criteria — JSON query ergonomics (`jsonb` vs `JSON` text), window/full-text support, upsert quality, isolation model fit (RC vs RR), operational maturity (vacuum discipline vs simpler ops), extension ecosystem, managed-service availability, team familiarity, cost. Pick: PostgreSQL for the JSON/window/full-text depth and flexibility; MySQL acceptable if the team ops-fit and managed service dominate; the written evaluation (with reasons tied to the actual workload) is what's being tested.

---

## 9. Knowledge Check

1. Name the pagination syntax for five engines.
2. What is the classic MySQL↔PostgreSQL default isolation difference?
3. Why is `MERGE` controversial on SQL Server?
4. What does `QUALIFY` let you do in Snowflake?
5. What are Redshift `DISTKEY` and `SORTKEY`?
6. What is SQLite's typing model and its main consequence?
7. What does `ROWNUM` actually number?
8. Why is `SELECT *` financially meaningful in BigQuery?
9. `VARCHAR2` empty string vs NULL — which engine and what's the behavior?
10. What is a collation and why does it change query results?

### Answers

1. PostgreSQL/MySQL/SQLite: `LIMIT n OFFSET m`; SQL Server: `TOP (n)` or `OFFSET..FETCH`; Oracle 12c+: `OFFSET..FETCH`, legacy `ROWNUM`.
2. MySQL defaults to REPEATABLE READ with locking (gap locks); PostgreSQL defaults to READ COMMITTED with MVCC snapshots.
3. Documented bugs under concurrency (unique violations), trigger quirks, and plan issues — many shops ban it.
4. Filter on window function results directly, removing the CTE-wrap for top-N queries.
5. Physical layout choices: DISTKEY spreads rows across compute slices (joins on it are local), SORTKEY orders data within slices for pruning — chosen at creation.
6. Dynamic typing/affinity — a column can store any type, so type bugs surface at query time, not write time.
7. Row numbers assigned in scan/join order *before* ORDER BY — the source of the classic wrong pagination.
8. Cost is based on bytes scanned — selecting every column scans and bills for all of them; partition/cluster pruning and column selection are both money.
9. Oracle `VARCHAR2` — empty string is stored as NULL, a classic porting bug.
10. The rules for string comparison/ordering (case sensitivity, accents) per language — it decides what `WHERE name = 'alice'` matches.

---

## 10. Cheat Sheet

**Universal (learn once):** SELECT/FROM/WHERE/GROUP BY/HAVING/ORDER BY, JOINs, subqueries, CTEs, aggregation, NULL logic — identical everywhere.

**Pagination:** `LIMIT` (PG/MySQL/SQLite/Snowflake/BigQuery/Redshift), `TOP`/`OFFSET..FETCH` (SQL Server), `OFFSET..FETCH`/`ROWNUM` (Oracle).

**Upsert:** `ON CONFLICT` (PG/SQLite), `ON DUPLICATE KEY UPDATE` (MySQL), `MERGE` (SQL Server/Oracle/Snowflake/BigQuery/Redshift/Databricks).

**Defaults to verify per engine:** isolation level, NULL sort order, string case sensitivity (collations!), JSON operator syntax, `ILIKE` availability, concat operator, date/time types.

**Warehouses:** columnar + MPP; tune with partitioning/clustering (BigQuery), DISTKEY/SORTKEY (Redshift), virtual warehouses + QUALIFY (Snowflake), ZORDER/MERGE (Databricks); `SELECT *` costs money.

**Senior takeaways:** the universal core is what you master; the dialect table is what you check when you switch; engine choice is an operational decision (managed services, isolation model, ecosystem) as much as a SQL decision.

> Next: Part 14 — SQL Interview & Real-World Mastery: the case-based layer.
