# PART 4 — Database Design

> Prerequisite: Parts 1–3 (keys, constraints, JOINs, data modification).
> This Part covers the design decisions that determine whether your database stays fast, correct, and migratable for years: modeling, normalization, constraints, and schema patterns.

---

## 1. What You Will Learn

- Entities, attributes, relationships, cardinality, ER diagrams.
- Surrogate vs natural keys, composite keys.
- Normalization: 1NF → 2NF → 3NF → BCNF, functional dependencies, and when to stop.
- Constraints & data integrity: PK, FK, UNIQUE, CHECK, NOT NULL, referential actions, cascades.
- Schema design patterns: one-to-one, one-to-many, many-to-many, hierarchies, temporal data, audit tables, soft deletes, polymorphic relationships, multi-tenant schemas.

After this Part you can design a schema from a requirements list — and defend it.

---

## 2. Why This Matters in the Real World

Schema mistakes are the most expensive mistakes in software. You can refactor code in an afternoon; migrating 40 million rows because you modeled `orders.customer_email` instead of `customer_id` takes weeks and risks production incidents. The cost curve:

```text
Wrong query   → minutes to fix
Wrong index   → hours to fix
Wrong schema  → days to weeks to fix (data migration)
Wrong model   → months (rewrite the domain)
```

Designing well the first time is a senior skill. This Part gives you the toolkit.

---

## 3. Mental Model

```text
Requirements ("customers place orders containing products")
        ↓
Entities (nouns: customer, order, product)
        ↓
Attributes (properties: name, price, quantity)
        ↓
Relationships + cardinality (1:N, M:N)
        ↓
Keys (surrogate PKs, FKs)
        ↓
Normalize → constraints → patterns → final schema
```

The goal of *design* is not "perfect 3NF" — it's **one fact, one place, no ambiguity**, plus a schema that matches how the data is queried. Normalization is the tool; denormalization is a deliberate, documented exception.

---

## 4. Concepts

### 4.1 Entities, Attributes, Relationships

- **Entity**: a thing we store data about — `customers`, `orders`, `products`. Usually a table.
- **Attribute**: a property of an entity — `price`, `order_date`. Usually a column.
- **Relationship**: how entities connect — "customer places order". Expressed via keys, not links.

Design heuristic: nouns become tables, adjectives/properties become columns, verbs ("places", "contains") become foreign keys (or junction tables).

### 4.2 Cardinality

How many of each side participate:

| Cardinality | Example | Modeled by |
|---|---|---|
| 1:1 | employee → employee profile | FK + UNIQUE on one side |
| 1:N | customer → orders | FK on the many side |
| N:M | products ↔ orders | junction table (`order_items`) |

Reading the shared schema (Part 1) as ER:

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
    CATEGORIES ||--o{ PRODUCTS : has
```

`||` = exactly one, `o{` = zero or many. This notation (crow's foot) is worth knowing — you'll read it in every design document and interview.

### 4.3 ER Diagrams

Entity–Relationship diagrams are the blueprint. Rules of thumb:

- Boxes = entities; diamonds/lines = relationships; `1`, `N`, `M` on the ends = cardinality.
- Draw the diagram *before* writing `CREATE TABLE` — it forces you to decide cardinality and keys on paper, where mistakes are free.

### 4.4 Surrogate vs Natural Keys

- **Natural key**: a real-world identifier — `email`, `national_id`, `SKU`.
- **Surrogate key**: an artificial identifier the database assigns — `SERIAL`/`IDENTITY`/`UUID` — with no meaning outside the database.

```sql
-- Natural key as PK: email is real but changes, is long, and may be reused
CREATE TABLE customers (email TEXT PRIMARY KEY, ...);

-- Surrogate as PK, natural key as a UNIQUE constraint: the standard choice
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    email TEXT NOT NULL UNIQUE,
    ...
);
```

| | Surrogate | Natural |
|---|---|---|
| Immutable | Yes (by design) | No (emails change, SSNs are reused after death) |
| Size | Small (int/uuid) | Varies, often long |
| Meaning | None | Readable |
| Join cost | Low | Higher when long |
| Privacy | None | May leak (SSN as FK everywhere) |

**The standard practice:** surrogate PK + `UNIQUE` constraint on the natural key. You get both: stable FK targets and enforced real-world uniqueness. Never use a mutable column as a PK — every FK referencing it must change too.

### 4.5 Composite Keys

A PK made of multiple columns:

```sql
CREATE TABLE order_items (
    order_id   INT NOT NULL REFERENCES orders(order_id),
    product_id INT NOT NULL REFERENCES products(product_id),
    quantity   INT NOT NULL,
    PRIMARY KEY (order_id, product_id)   -- one row per (order, product)
);
```

Used for junction tables and "membership" tables. Rules: column order matters for index usage (`(order_id, product_id)` supports lookups by `order_id` efficiently, and by both; looking up by `product_id` alone needs the second index — Part 6); every part is NOT NULL by definition.

### 4.6 Functional Dependencies

The concept underneath normalization. A **functional dependency** `A → B` means: given A, B is determined — every row with the same A has the same B.

```text
customer_id → name, email          (each customer has one name/email)
(order_id, product_id) → quantity  (each order-item line has one quantity)
product_id → category_id           (each product belongs to one category)
```

Normalization is the process of eliminating dependencies that shouldn't exist — where a non-key attribute depends on only *part* of the key or on *another* non-key attribute. Those are the smells below.

### 4.7 Normalization: 1NF → 2NF → 3NF → BCNF

#### What Is It?

A sequence of rules for structuring tables to eliminate redundancy and the anomalies it causes (update one place and forget another; insert that's impossible; delete that destroys data).

**First Normal Form (1NF):** atomic values — no lists, no arrays, one value per cell.

```sql
-- NOT 1NF: phone numbers as a comma list
CREATE TABLE customers (customer_id INT PRIMARY KEY, phones TEXT);  -- '555-1,555-2'

-- 1NF: separate table, one row per phone
CREATE TABLE customer_phones (customer_id INT REFERENCES customers, phone TEXT, PRIMARY KEY (customer_id, phone));
```

**Second Normal Form (2NF):** 1NF + every non-key column depends on the **whole** composite key, not part of it. The classic violation: a table keyed by `(order_id, product_id)` that also stores `product_name` — product_name depends only on `product_id`.

```sql
-- NOT 2NF: product_name depends only on product_id (part of the key)
CREATE TABLE order_items (
    order_id INT, product_id INT, quantity INT,
    product_name TEXT,               -- move to products
    PRIMARY KEY (order_id, product_id)
);
```

**Third Normal Form (3NF):** 2NF + no non-key column depends on another non-key column (no transitive dependency).

```sql
-- NOT 3NF: country depends on ... well, customer; but consider
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    customer_email TEXT   -- transitive: order_id → customer_id → customer_email
);
```

If Alice changes her email, every historical order now shows a different address. One fact (email) should live in one place (customers).

**Boyce-Codd Normal Form (BCNF):** the strict version of 3NF — every determinant must be a candidate key. Edge cases where 3NF still allows redundancy (e.g., overlapping composite keys) are fixed by BCNF. For practical engineering, 3NF is the target; BCNF is the correctness tightening.

#### When does normalization "stop"?

When the cost of joins outweighs the cost of redundancy — **or** when the workload is analytical and read-optimized. The interview answer:

- OLTP: normalize to 3NF (write integrity, single source of truth).
- OLAP/data warehouse: denormalize deliberately (star schema, Part 10).
- Hot paths: denormalize specific fields *with a mechanism to keep them consistent* (triggers, app code, scheduled sync).

#### Denormalization

Copying data across tables for speed, with a documented consistency story:

| Denormalized | Kept consistent by | Cost |
|---|---|---|
| `orders.total_amount` (sum of items) | Trigger or app write | Stale if a bug |
| `products.review_count` | Trigger on insert/delete | Writes get slower |
| Read model table | ETL/sync job | Eventual consistency window |

Senior rule: **normalize by default; denormalize by decision.** Every duplicated fact is a future inconsistency bug — so the duplication must earn its keep (measured query speedup, not vibes).

### 4.8 Constraints & Data Integrity

#### The full toolkit (from Part 1, now with design reasoning)

| Constraint | Design question it answers |
|---|---|
| `PRIMARY KEY` | How do we identify one row? |
| `FOREIGN KEY` | Can this row reference a nonexistent row? |
| `UNIQUE` | Can this value repeat? |
| `CHECK` | Are illegal values possible (negative price, rating > 5)? |
| `NOT NULL` | Is missing data meaningful? |
| `DEFAULT` | What's the sensible starting value? |

```sql
ALTER TABLE orders ADD CONSTRAINT orders_amount_nonneg CHECK (total_amount >= 0);
```

#### Referential Actions and Cascades

What happens to referencing rows when the referenced row is deleted or updated:

| Action | On delete of parent |
|---|---|
| `ON DELETE RESTRICT` (default in PG) | Block the delete if children exist |
| `ON DELETE CASCADE` | Delete children too |
| `ON DELETE SET NULL` | Set children's FK to NULL (FK must be nullable) |
| `ON DELETE SET DEFAULT` | Set children to a default value |
| `ON DELETE NO ACTION` | Block (same as RESTRICT, checked later in some engines) |

```sql
CREATE TABLE order_items (
    order_id INT REFERENCES orders(order_id) ON DELETE CASCADE,
    ...
);
```

**Cascade discipline:** CASCADE on composition relationships (order → items: an order's items have no life of their own). **Never** CASCADE on a relationship where children have independent meaning (order → customer: deleting a customer must not silently delete their orders and payments). Accidental CASCADE is how companies lose data. `RESTRICT` is the safe default; add `ON DELETE SET NULL` deliberately (e.g., `orders.assigned_employee_id` → SET NULL on employee departure).

Multi-row cascade also takes locks on all affected rows (Part 5) — a cascade that touches 2M rows is a production event, not a convenience.

#### Business-Rule Enforcement

Constraint vs app validation — a layered answer:

```text
Application validation:  friendly error messages, UX
Database constraints:    the invariant that can never be violated, by any code path
```

Put invariants (rating 1–5, price ≥ 0, unique email) in the **database**. App-only validation fails under concurrency and forgotten code paths. But don't put *workflow policy* (status transitions, time limits) in CHECK constraints — those change too often and are better as application logic or triggers (Part 8).

---

### 4.9 Schema Design Patterns

#### One-to-One

Rarely needed in the same table? Splitting is justified when: a column subset is rarely read (large blobs), columns are optional (profile info), or access must be restricted (salary). Model: FK + UNIQUE.

```sql
CREATE TABLE employee_profiles (
    employee_id INT PRIMARY KEY REFERENCES employees(employee_id),  -- PK = FK = 1:1
    bio TEXT,
    avatar_url TEXT
);
```

#### One-to-Many

The default relationship — FK on the many side, indexed (Part 6):

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
```

#### Many-to-Many

Junction table, always. The order_items table is the canonical example. Extra attributes of the relationship (quantity, unit_price) live on the junction — that's what makes it a *table*, not just a link.

#### Hierarchical Data

| Pattern | How | Best for |
|---|---|---|
| Adjacency list | `parent_id` column (employees.manager_id) | Small-medium depth; simple |
| Recursive CTE walk | `WITH RECURSIVE` (Part 3) | Traversals at query time |
| Closure table | `(ancestor, descendant, depth)` pairs table | Deep trees, fast reads, expensive writes |
| Nested sets | left/right numbers | Read-heavy, write-light trees |
| Materialized path | `'1/3/7'` path column | Path queries, ordering |

Start with adjacency list + recursive CTE. Move to closure table only when measured tree queries are a bottleneck.

#### Temporal Data

"Valid from / valid to" — history-aware data:

```sql
CREATE TABLE product_prices (
    product_id  INT NOT NULL REFERENCES products(product_id),
    price       NUMERIC(10,2) NOT NULL,
    valid_from  DATE NOT NULL,
    valid_to    DATE,                      -- NULL = currently valid
    CHECK (valid_to IS NULL OR valid_to > valid_from)
);
```

Query "price on 2026-02-01": `WHERE valid_from <= date AND (valid_to IS NULL OR valid_to > date)`. PostgreSQL 14+ has full SQL:2011 temporal support (`FOR SYSTEM_TIME`, `PERIOD`) — but the two-date pattern is portable and understood everywhere. Interval-overlap bugs are the classic failure — always use half-open intervals `[valid_from, valid_to)`.

#### Audit Tables

Record who changed what, when:

```sql
CREATE TABLE orders_audit (
    audit_id    BIGSERIAL PRIMARY KEY,
    order_id    INT NOT NULL,
    changed_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    changed_by  TEXT NOT NULL,
    action      TEXT NOT NULL CHECK (action IN ('INSERT','UPDATE','DELETE')),
    old_row     JSONB,
    new_row     JSONB
);
```

Populated by triggers (Part 8) or by the app in the same transaction. Decide *why* you audit (compliance, debugging, security) before choosing granularity — auditing every column of every table is expensive. Store old/new as JSONB snapshots: compact, flexible, queryable with `@>`.

#### Soft Deletes

Marking rows deleted (`deleted_at TIMESTAMPTZ`) instead of DELETE:

```sql
UPDATE customers SET deleted_at = now() WHERE customer_id = 5;
```

| Pro | Con |
|---|---|
| Recoverable, audit-friendly | Every query needs `WHERE deleted_at IS NULL` |
| FKs keep pointing at the row | UNIQUE constraints ignore the tombstone (email reuse problem) |
| | Table grows forever; indexes bloat |

Best practice when you must: add the filter via a view, partition by `deleted_at IS NOT NULL`, use partial unique indexes (`CREATE UNIQUE INDEX ... WHERE deleted_at IS NULL`). But the honest answer in many cases is a real DELETE + audit table + backup. Decide per-table, not per-team-policy.

#### Polymorphic Relationships

One FK that can point to different tables (comments on products *or* reviews *or* orders):

```sql
-- Anti-pattern (no real FK, unenforceable):
CREATE TABLE comments (
    comment_id BIGSERIAL PRIMARY KEY,
    target_type TEXT,          -- 'product' | 'review'
    target_id  BIGINT,         -- points anywhere, nothing enforces it
    body TEXT
);
```

Alternatives:

1. **Separate FK columns per target** (`product_id`, `review_id`, both NULL, CHECK exactly one set) — enforceable, but N columns.
2. **Separate tables per target** — clean, more tables.
3. **Shared supertype table** (all commentable entities have an id in one `comment_targets` table) — the full relational answer, more moving parts.

The "type + id" design is common and pragmatic but has *no referential integrity* — orphaned comments are guaranteed eventually. If you use it, enforce with triggers and clean up orphans in maintenance.

#### Multi-Tenant Schemas

Several customers (tenants) sharing one database. The three approaches:

| Approach | Data isolation | Row count risk | Complexity |
|---|---|---|---|
| Database per tenant | Strong | None | Ops-heavy |
| Schema per tenant | Strong | None | Ops-heavy |
| **Shared schema + tenant_id column** | Logical (via queries/RLS) | High (all tenants in one table) | Low |

The shared-schema design is the default for SaaS. Two correctness requirements:

1. **Every** table gets `tenant_id`, and **every** query filters on it (or you leak data across tenants — the scariest bug in SaaS). Row-level security (Part 8) enforces this at the database so one forgotten WHERE can't leak.
2. Indexes must lead with `tenant_id` (`(tenant_id, order_date)`), because queries are scoped per tenant.

---

## 5. Common Mistakes — Part 4

### Beginner Mistakes

- Natural keys as PKs (mutable emails, personal data as FK).
- Arrays/comma-separated strings for multi-valued attributes (1NF).
- No UNIQUE on natural keys.
- Every column `NOT NULL` by reflex — NULL is information.

### Intermediate Mistakes

- 2NF/3NF violations copied from "quick" schemas: `orders.customer_email`, `order_items.product_name` — then a data-cleanup project later.
- CASCADE used carelessly; deleting a parent silently deletes children.
- Soft deletes on every table without a cleanup strategy; UNIQUE constraints break (email reuse), queries forget the filter.
- No index on FK columns (joins from the child side scan the whole table).

### Senior Mistakes

- Normalizing into the ground: 12-way joins for a read-heavy hot path, then denormalizing in a panic without a consistency plan.
- Over-constraining: business *policy* in CHECK constraints that must be migrated quarterly.
- Not modeling history (no temporal pattern) and reconstructing "what was the price then" from logs.
- Polymorphic "type + id" everywhere, losing all referential integrity.

---

## 6. Real-World Scenarios

### Scenario 1 — Design a reviews feature (start to finish)

Requirements: users review products once per purchase, rating 1–5, text, flag for moderation.

```sql
CREATE TABLE reviews (
    review_id     BIGSERIAL PRIMARY KEY,
    product_id    INT NOT NULL REFERENCES products(product_id) ON DELETE CASCADE,
    customer_id   INT NOT NULL REFERENCES customers(customer_id) ON DELETE CASCADE,
    order_id      INT REFERENCES orders(order_id) ON DELETE SET NULL,   -- provenance, survives
    rating        INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    body          TEXT,
    moderated     BOOLEAN NOT NULL DEFAULT FALSE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (product_id, customer_id, order_id)   -- one review per purchase
);
CREATE INDEX idx_reviews_product ON reviews(product_id, created_at DESC);
```

Decisions visible here: CASCADE on composition (delete product → delete its reviews), SET NULL on provenance (keep the review if the order disappears), UNIQUE for the business rule, composite index for the "recent reviews for a product" query.

### Scenario 2 — Redesign a denormalized legacy table

Before (one table, 3NF violations everywhere):

```sql
CREATE TABLE orders_legacy (
    order_id INT PRIMARY KEY,
    customer_name TEXT, customer_email TEXT, customer_country TEXT,
    product_name TEXT, product_price NUMERIC, quantity INT,
    category_name TEXT
);
```

After: `customers`, `products`, `categories`, `orders`, `order_items` — the shared schema. Every fact in one place. The migration is the hard part (Part 11 — expand-and-contract), not the schema.

### Scenario 3 — Multi-tenant order table

```sql
CREATE TABLE orders (
    order_id    BIGSERIAL PRIMARY KEY,
    tenant_id   INT NOT NULL REFERENCES tenants(tenant_id),
    customer_id INT NOT NULL,
    ...
    UNIQUE (tenant_id, order_id)   -- hmm, order_id already unique; see below
);
CREATE INDEX idx_orders_tenant_date ON orders(tenant_id, order_date DESC);
```

Note: with a global `BIGSERIAL`, `order_id` is already globally unique, so no composite UNIQUE is needed. What matters is the leading-tenant index and enforced tenant scoping (RLS, Part 8).

---

## 7. Interview Questions

**Q1 (Beginner).** Difference between a natural and a surrogate key? Which do you prefer and when?

**Q2 (Intermediate).** Explain 2NF and 3NF with an example from an e-commerce schema. What anomaly does each fix?

**Q3 (Advanced).** Your team stores `orders.customer_email` "for performance". Walk through what can break and how you'd fix it properly.

**Q4 (Senior).** Design the schema for a system where users can comment on products, reviews, and orders, with a single comments feature. Compare the polymorphic "type + id" approach vs alternatives — which do you pick and why?

**Q5 (Senior).** When do you *stop* normalizing? Give a concrete decision procedure.

### What a Strong Answer Should Mention

- **Q1:** natural = real-world identifier (mutable, meaningful), surrogate = system-assigned (stable, opaque); default to surrogate PK + UNIQUE on natural; use natural keys for lookup tables and reference data.
- **Q2:** 2NF — non-key column depends on part of a composite key (product_name in order_items); 3NF — non-key depends on another non-key (customer_email in orders). Anomalies: update (change email in one row, not others), insert (can't record a customer without an order), delete (deleting the order deletes the customer data).
- **Q3:** email changes don't propagate; joins back to customers still needed for other attributes anyway; uniqueness not enforced; a proper design has customer_id + a join, and if the hot path truly needs the email denormalized, use a trigger-maintained copy with a documented consistency window.
- **Q4:** compare type+id (no FK integrity, orphans, but simple), separate tables (clean, more code), supertype table (fully relational). Strong answer picks based on integrity requirements and shows the trigger or FK solution for the chosen one.
- **Q5:** procedure — normalize to 3NF; identify hot read paths with measured plans; denormalize only specific, justified fields; every duplication gets a maintenance mechanism and is reviewed; OLAP workloads switch to star-schema denormalization deliberately.

---

## 8. Practice

**Level 1 — Understand.** Given `employees` (with `manager_id` self-FK), identify its normalization level and any anomalies.

**Level 2 — Apply.** Normalize this table to 3NF: `invoice_lines(invoice_no, line_no, product_id, product_name, category_name, quantity, unit_price)`.

**Level 3 — Think.** A products table needs historical prices for "price on any past date". Design it. What are the two failure modes with date ranges, and how does half-open `[valid_from, valid_to)` avoid them?

**Level 4 — Production.** Design a multi-tenant SaaS schema for orders where a bug once leaked tenant A's orders to tenant B. Explain the schema-level and query-level defenses (indexes, constraints, RLS).

### Solutions

**L1:** The self-FK adjacency list is fine — `manager_id` is an FK to the same table's PK; no partial or transitive dependencies. Normalized. (Depth traversal is a query-time concern — Part 3 recursive CTEs.)

**L2:**

```sql
-- products(product_id PK, product_name, category_name → move to categories)
CREATE TABLE categories (category_id SERIAL PRIMARY KEY, name TEXT UNIQUE);
CREATE TABLE products (product_id INT PRIMARY KEY, category_id INT REFERENCES categories, name TEXT);
CREATE TABLE invoice_lines (
    invoice_no INT, line_no INT, product_id INT REFERENCES products,
    quantity INT, unit_price NUMERIC,
    PRIMARY KEY (invoice_no, line_no)
);
```

product_name depends on product_id (2NF violation); category_name depends on product_name (3NF violation).

**L3:**

```sql
CREATE TABLE product_prices (
    product_id INT NOT NULL REFERENCES products(product_id),
    price NUMERIC(10,2) NOT NULL,
    valid_from DATE NOT NULL,
    valid_to DATE,          -- NULL = open-ended
    CHECK (valid_to IS NULL OR valid_to > valid_from)
);
```

Failure modes: overlapping ranges (two prices "valid" on the same date) and gaps (no price recorded). Half-open `[valid_from, valid_to)` plus a UNIQUE index on `(product_id, valid_from)` prevents overlaps; a CHECK or trigger can prevent gaps. Query with `valid_from <= :d AND (valid_to IS NULL OR valid_to > :d)`.

**L4:** every table has `tenant_id NOT NULL` with FK to tenants; all primary access paths lead with tenant (`(tenant_id, order_date)` indexes); no query touches a table without a tenant predicate — enforced at the database with row-level security (`CREATE POLICY ... USING (tenant_id = current_setting('app.tenant_id'))`, Part 8); application enforces it too (defense in depth); tests include a cross-tenant probe that must return zero rows.

---

## 9. Knowledge Check

1. What is a functional dependency? Give one from the shared schema.
2. What does 1NF prohibit?
3. 2NF applies only to tables with what kind of key?
4. What anomaly does 3NF's transitive-dependency rule prevent?
5. Surrogate key vs natural key: what goes in the PK and why?
6. What does `ON DELETE CASCADE` do? When is it appropriate vs dangerous?
7. Name three ways to model a hierarchy.
8. Why does temporal data use half-open intervals?
9. What is the shared-schema multi-tenant pattern and its two correctness requirements?
10. When is denormalization justified?

### Answers

1. A → B: knowing A determines B, e.g., `customer_id → email`.
2. Non-atomic (multi-valued) attributes — no lists/arrays in cells.
3. A composite key — 2NF says every non-key column must depend on the whole key.
4. Update anomalies where a fact must be changed in many rows (email in orders).
5. Surrogate PK (stable, opaque) with UNIQUE on the natural key; natural keys make FKs fragile.
6. Deleting the parent deletes children; appropriate for composition (order→items), dangerous for independent entities (customer→orders).
7. Adjacency list + recursive CTE, closure table, nested sets, materialized path.
8. Overlapping ranges and gaps are the failure modes; half-open `[from, to)` makes "valid on date d" a clean single comparison and lets a UNIQUE on `(id, valid_from)` block overlaps.
9. One schema, `tenant_id` on every table; every query must filter tenant (enforce with RLS), and indexes lead with tenant_id.
10. Only when measured read performance requires it and each duplication has an explicit maintenance mechanism.

---

## 10. Cheat Sheet

**Modeling:** nouns → tables, properties → columns, verbs → FKs/junctions; draw the ER diagram before CREATE TABLE.

**Keys:** surrogate PK + UNIQUE natural key; FK named `<table>_id`; junction tables use composite PKs; never mutate PKs.

**Normalization:** 1NF atomic cells → 2NF whole-key dependency → 3NF no transitive dependency → BCNF for edge cases; target 3NF for OLTP, denormalize for OLAP and measured hot paths.

**Integrity:** PK/FK/UNIQUE/CHECK/NOT NULL/DEFAULT; RESTRICT default, CASCADE only for composition, SET NULL deliberately; business invariants in the DB, workflow policy in the app.

**Patterns:** 1:N = FK; M:N = junction; hierarchy = adjacency list + recursive CTE first; temporal = half-open `[valid_from, valid_to)`; audit = JSONB snapshot table + trigger; soft delete = deliberate, with partial unique indexes and cleanup; polymorphic = understand the integrity loss of type+id; multi-tenant = tenant_id everywhere + RLS + leading-tenant indexes.

**Senior takeaways:** schema changes are the most expensive changes — design for the questions you'll ask in year 3; every denormalization is a debt with an interest rate (consistency bugs); constraints are the database's promise to future you.

> Next: Part 5 — Transactions & Concurrency: what happens when 1,000 users write at once, and how ACID keeps it sane.
