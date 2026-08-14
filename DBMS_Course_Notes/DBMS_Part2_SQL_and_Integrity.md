# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 2) — SQL & Integrity

> **Continues from Part 1.** Part 1 built the foundations (file-vs-DBMS, three-schema architecture, data independence, ER/EER design, ER→relational mapping, the relational model and keys hierarchy, relational algebra and calculus). This part assumes all of that. Section numbering continues from Part 1's §17, so SQL Fundamentals begins at **§18**. Cross-references like "(§16.3)" point into Part 1. Trap/edge-case questions remain deferred to the final tricky-questions bank; forward-links mark where each thread is picked up there.
>
> **Reading order inside Part 2.** SQL is taught here in *execution-pipeline order*, not alphabetical order, because almost every SQL surprise — why `WHERE` can't see a `SELECT` alias, why `HAVING` differs from `WHERE`, why `NOT IN` breaks on NULLs — is a consequence of *the order the clauses are evaluated in*. We establish that order once (§21.2) and then everything else falls out of it.

---

## 18. SQL Fundamentals

### 18.1 What SQL is, and what it is not

SQL (Structured Query Language) is the standard language for relational databases. It descends from IBM System R's **SEQUEL** (Structured English Query Language), renamed for trademark reasons, and was standardized by **ANSI in 1986** and **ISO in 1987**, with major revisions roughly every few years (SQL-92 is the baseline most people mean by "standard SQL"; SQL:1999 added recursion, triggers, and user-defined types; SQL:2003 added window functions and `MERGE`; SQL:2016 added JSON and row-pattern matching).

Three properties define its character:

1. **Declarative, not procedural.** You describe the *result you want*; the query optimizer (Part 6) decides the procedure. This is the §2.4 / §17.2 inheritance from relational *calculus* — though SQL borrows operator names from the *algebra*.
2. **Set/multiset-oriented.** SQL operates on whole relations at once, not row-by-row (the "cursor" mindset of §66 is the exception, not the rule). Critically, SQL is a **bag (multiset)**, not a pure set (§16.1) — duplicates are allowed unless forbidden, and this single fact explains a huge fraction of SQL's gotchas.
3. **Relationally complete and then some.** It can express everything in relational algebra (§17.2's Codd equivalence) *plus* aggregation, grouping, ordering, recursion, and analytic windows — features beyond the basic algebra.

> **Note — "SQL is not one language."** There is the *standard*, and there are *dialects*. T-SQL (SQL Server), PL/SQL (Oracle), PL/pgSQL (PostgreSQL), and MySQL's dialect agree on the core but diverge constantly on procedural extensions, functions, `LIMIT` syntax, identifier quoting, and edge-case semantics. This document writes **ANSI SQL first** and flags dialect deviations explicitly. Treat "portable SQL" as a discipline, not a default.

### 18.2 Three-valued logic and NULL — the concept that breaks everyone

Before any clause, you must internalize SQL's logic, because it is **not** ordinary Boolean logic. SQL has **three truth values: TRUE, FALSE, and UNKNOWN**, the last arising whenever `NULL` participates in a comparison.

`NULL` means *"no value"* — unknown, inapplicable, or missing. It is **not** zero, **not** the empty string, and crucially **not equal to itself**:

```sql
NULL = NULL      -- evaluates to UNKNOWN, not TRUE
NULL <> 5        -- UNKNOWN
NULL + 10        -- NULL (arithmetic with NULL is NULL)
```

The decisive rule: **`WHERE` keeps a row only when its predicate is TRUE.** Rows evaluating to FALSE *or* UNKNOWN are discarded. This is the source of countless bugs.

#### The truth tables you must know

```text
  A AND B               A OR B                NOT A
  ┌──────┬─────┬─────┬─────┐  ┌──────┬─────┬─────┬─────┐  ┌──────┬─────┐
  │ A\B  │ T   │ F   │ U   │  │ A\B  │ T   │ F   │ U   │  │  A   │ ¬A  │
  ├──────┼─────┼─────┼─────┤  ├──────┼─────┼─────┼─────┤  ├──────┼─────┤
  │  T   │ T   │ F   │ U   │  │  T   │ T   │ T   │ T   │  │  T   │ F   │
  │  F   │ F   │ F   │ F   │  │  F   │ T   │ F   │ U   │  │  F   │ T   │
  │  U   │ U   │ F   │ U   │  │  U   │ T   │ U   │ U   │  │  U   │ U   │
  └──────┴─────┴─────┴─────┘  └──────┴─────┴─────┴─────┘  └──────┴─────┘
```

Read the AND table's `F AND U = F`: even if one operand is unknown, a single FALSE forces the conjunction FALSE. And `T OR U = T`: one TRUE forces the disjunction TRUE. These short-circuit rules matter for query correctness.

#### How you actually test for NULL

Because `= NULL` is always UNKNOWN, you **must** use `IS NULL` / `IS NOT NULL`:

```sql
SELECT * FROM Employee WHERE manager_id = NULL;     -- WRONG: returns zero rows, always
SELECT * FROM Employee WHERE manager_id IS NULL;    -- RIGHT
```

#### NULL-handling functions (ANSI + vendor)

| Goal | ANSI / portable | Notes |
|------|-----------------|-------|
| First non-NULL of a list | `COALESCE(a, b, c)` | Standard; variadic |
| Return NULL if two values equal | `NULLIF(a, b)` | Standard; handy to avoid divide-by-zero: `a / NULLIF(b,0)` |
| Two-arg "replace NULL" | `COALESCE(a, b)` | Oracle has `NVL(a,b)`; SQL Server has `ISNULL(a,b)` — both non-standard; prefer `COALESCE` |
| Aggregate treatment | aggregates **ignore** NULLs | except `COUNT(*)`, which counts rows |

#### The `COUNT` distinction — a perennial interview item

```sql
COUNT(*)            -- counts ROWS (including rows that are all-NULL)
COUNT(column)       -- counts NON-NULL values in that column
COUNT(DISTINCT col) -- counts distinct non-NULL values
```

`AVG(col)` divides the sum of non-NULL values by the *count of non-NULL values* — so a NULL is not treated as zero. This means `AVG(salary)` over `{1000, NULL, 3000}` is `2000`, not `1333`. Misunderstanding this silently skews reports.

> **Forward-link.** The `NOT IN (subquery with a NULL)` trap, and why `LEFT JOIN ... IS NULL` differs from `NOT IN`, are collected in the final tricky-questions bank. The mechanism is entirely the three-valued logic above.

---

#### Interview Questions — SQL Fundamentals & NULL

##### EASY — *Is `NULL = NULL` true?* (≈1 min)

No — it evaluates to **UNKNOWN**, because NULL represents an unknown value and two unknowns can't be asserted equal. Use `IS NULL` to test for null-ness.

##### MEDIUM — *What's the difference between `COUNT(*)`, `COUNT(col)`, and `COUNT(DISTINCT col)`?* (≈3 min)

`COUNT(*)` counts all rows regardless of NULLs. `COUNT(col)` counts only rows where `col` is non-NULL. `COUNT(DISTINCT col)` counts the distinct non-NULL values of `col`. So on a column `{5, 5, NULL}`: `COUNT(*) = 3`, `COUNT(col) = 2`, `COUNT(DISTINCT col) = 1`.

##### HARD — *Why does `SELECT * FROM T WHERE col NOT IN (1, 2, NULL)` return zero rows even when T has matching data?* (≈6 min)

Because `NOT IN` expands to a chain of `<>` ANDed together: `col <> 1 AND col <> 2 AND col <> NULL`. The last term, `col <> NULL`, is always **UNKNOWN**. By the AND truth table, `TRUE AND TRUE AND UNKNOWN = UNKNOWN`, and `WHERE` discards non-TRUE rows — so *no* row can ever satisfy the predicate, even rows whose `col` is clearly not 1 or 2. The fix is to either filter NULLs out of the subquery (`WHERE x IS NOT NULL`) or rewrite with `NOT EXISTS`, which uses existential semantics and is NULL-safe here. This is the single most consequential NULL trap in production SQL: an analytics query silently returns empty because one stray NULL crept into the IN-list's source. The depth signal is connecting `NOT IN` → expansion to `<>` → three-valued logic → `WHERE` keeping only TRUE.

---

## 19. SQL DDL — Data Definition Language

DDL defines and evolves the *schema* (the conceptual + internal structure of Part 1's §9). It writes to the catalog.

### 19.1 `CREATE TABLE` — the anatomy

```sql
CREATE TABLE Employee (
    emp_id      INT          GENERATED ALWAYS AS IDENTITY,  -- ANSI surrogate key
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(255) UNIQUE,
    dept_id     INT,
    salary      NUMERIC(12,2) DEFAULT 0 CHECK (salary >= 0),
    hired_on    DATE          DEFAULT CURRENT_DATE,
    CONSTRAINT pk_employee PRIMARY KEY (emp_id),
    CONSTRAINT fk_dept     FOREIGN KEY (dept_id)
                           REFERENCES Department(dept_id)
                           ON DELETE SET NULL ON UPDATE CASCADE
);
```

Two ways to declare constraints (covered fully in §29): **column-level** (inline, e.g., `salary NUMERIC(12,2) CHECK (...)`) and **table-level** (named `CONSTRAINT ...`, required for multi-column keys). Always name constraints in production — anonymous constraints get random names that make `ALTER`/error messages opaque.

#### Common data types (ANSI core + vendor reality)

| Category | ANSI types | Vendor notes |
|----------|-----------|--------------|
| Exact numeric | `INTEGER`, `SMALLINT`, `BIGINT`, `NUMERIC(p,s)`, `DECIMAL(p,s)` | Use `NUMERIC` for money — **never** `FLOAT` (binary float can't represent `0.10` exactly) |
| Approximate numeric | `REAL`, `DOUBLE PRECISION`, `FLOAT` | For scientific data, not currency |
| Character | `CHAR(n)` (fixed, space-padded), `VARCHAR(n)` (variable) | PostgreSQL has `TEXT` (unbounded); MySQL `VARCHAR` max length depends on row/charset limits |
| Temporal | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMP WITH TIME ZONE`, `INTERVAL` | Oracle's `DATE` includes a time component (a classic surprise); store UTC `TIMESTAMPTZ` in PostgreSQL |
| Boolean | `BOOLEAN` | Oracle had no native BOOLEAN in SQL until 23c; MySQL aliases `BOOL`→`TINYINT(1)` |
| Identity/serial | `GENERATED ALWAYS AS IDENTITY` (SQL:2003) | PostgreSQL `SERIAL`/`IDENTITY`; MySQL `AUTO_INCREMENT`; SQL Server `IDENTITY`; Oracle sequences / `IDENTITY` (12c+) |
| Semi-structured | `JSON`/`XML` | PostgreSQL `JSONB` (binary, indexable) is the gold standard; MySQL has `JSON`; Oracle/SQL Server have JSON support |

> **Vendor note — `CHAR` vs `VARCHAR`.** `CHAR(10)` always stores 10 characters, padding with spaces; comparisons may ignore trailing spaces per the standard's `PAD SPACE` collation, leading to `'a' = 'a    '` being true in some engines. `VARCHAR` stores only what you put in. Use `VARCHAR` unless the value is genuinely fixed-width (country codes, hashes).

### 19.2 `ALTER TABLE` — evolving the schema (logical data independence in action, §10)

```sql
ALTER TABLE Employee ADD COLUMN phone VARCHAR(20);
ALTER TABLE Employee ALTER COLUMN salary SET DEFAULT 1000;     -- ANSI; syntax varies
ALTER TABLE Employee DROP COLUMN phone;
ALTER TABLE Employee ADD CONSTRAINT chk_email
      CHECK (email LIKE '%@%');
ALTER TABLE Employee RENAME COLUMN name TO full_name;          -- not in all dialects
```

> **Vendor note.** Adding a `NOT NULL` column with a default used to rewrite the whole table (locking it) in older PostgreSQL/MySQL; modern versions (PostgreSQL 11+, MySQL 8 with `INSTANT` algorithm) make many `ADD COLUMN` operations metadata-only and near-instant. On large production tables this difference is the gap between a 5-millisecond change and a multi-hour outage — a real DBA concern (§7).

### 19.3 `DROP`, `TRUNCATE`, `RENAME`

```sql
DROP TABLE Employee;                 -- removes table AND its definition
DROP TABLE IF EXISTS Employee;       -- guard clause (PostgreSQL/MySQL/SQL Server)
TRUNCATE TABLE Employee;             -- removes all ROWS, keeps the table
ALTER TABLE Employee RENAME TO Staff;
```

### 19.4 The canonical comparison: `DELETE` vs `TRUNCATE` vs `DROP`

| Aspect | `DELETE` | `TRUNCATE` | `DROP` |
|--------|----------|------------|--------|
| Language class | DML | DDL (conventionally) | DDL |
| Removes | Selected rows (`WHERE` allowed) | **All** rows (no `WHERE`) | Table **and** its schema |
| Table structure after | Remains | Remains (empty) | Gone |
| `WHERE` filter | Yes | No | N/A |
| Speed on large tables | Slow (row-by-row, fully logged) | Fast (deallocates pages, minimal log) | Fast |
| Logging | Full (each row logged) | Minimal | Minimal |
| Fires `DELETE` triggers | Yes | No | No |
| Resets identity/auto-increment | No | Usually yes | N/A (table gone) |
| Rollback-able | Yes (within a transaction) | **Vendor-dependent** — see note | **Vendor-dependent** |
| Affected by FK references | Blocked if rows referenced (unless cascading) | Blocked if table is FK-referenced (most engines) | Blocked if referenced (unless `CASCADE`) |

> **Vendor note — the rollback trap.** In **PostgreSQL**, `TRUNCATE` and even `DROP TABLE` are **transactional** and can be rolled back inside a transaction block. In **Oracle**, `TRUNCATE` and `DROP` are DDL and cause an **implicit commit** (Part 1, §11.3), so they cannot be undone with `ROLLBACK`. **SQL Server** can roll back `TRUNCATE` if it's inside an explicit transaction. **MySQL** (InnoDB) treats DDL as auto-committing, so `TRUNCATE`/`DROP` are not rollback-able. *Never assume; know your engine.* This is the most-tested edge case in this topic — deferred trap details are in the final bank.

---

#### Interview Questions — SQL DDL

##### EASY — *Which removes the table structure: `DELETE`, `TRUNCATE`, or `DROP`?* (≈1 min)

`DROP`. `DELETE` and `TRUNCATE` both leave the (now-empty or filtered) table in place.

##### MEDIUM — *You need to empty a 500-million-row staging table nightly. `DELETE` or `TRUNCATE`, and why?* (≈4 min)

`TRUNCATE`, decisively. `DELETE FROM` would log every one of the 500M row removals (bloating the transaction log / WAL, potentially filling disk), hold locks for a long time, fire row triggers, and run far slower because it processes rows individually. `TRUNCATE` deallocates the data pages wholesale with minimal logging and resets the identity counter, finishing in near-constant time. The only reasons to prefer `DELETE` here would be: you need a `WHERE` filter (truncate is all-or-nothing), you depend on `DELETE` triggers firing, or your engine forbids truncating an FK-referenced table and you can't drop the constraint. For a nightly full wipe of staging data, none of those apply.

##### HARD — *Explain why `TRUNCATE` can be rolled back in PostgreSQL but not in Oracle.* (≈6 min)

It comes down to how each engine treats DDL within transactions. **PostgreSQL** implements DDL transactionally: `TRUNCATE` works by, in effect, creating a new empty file (relfilenode) for the table's storage and recording the change in the same MVCC/WAL-protected transaction as everything else, so a `ROLLBACK` simply discards the change and reverts to the old storage — it's atomic like any other operation. **Oracle**, by design, wraps every DDL statement in an *implicit commit* before and after (Part 1, §11.3): the moment `TRUNCATE` runs, Oracle commits, deallocates the table's extents, and updates the data dictionary, with no undo segment retained for the bulk deallocation — there is simply nothing to roll back to because the surrounding transaction was already committed. The architectural root cause is the *transactional-DDL* design choice: PostgreSQL chose to make schema changes participate in transactions (a deliberate, somewhat unusual feature prized for safe migrations); Oracle chose implicit-commit DDL for simpler dictionary locking and recovery. The lesson for portable code: never rely on rolling back DDL, and wrap destructive operations in tested migration tooling rather than ad-hoc `ROLLBACK`.

---

## 20. SQL DML — Data Manipulation Language

DML changes the *data* (instances), leaving the schema untouched.

### 20.1 `INSERT`

```sql
-- Single row, explicit columns (preferred — resilient to column reordering)
INSERT INTO Employee (name, dept_id, salary) VALUES ('Alice', 10, 60000);

-- Multiple rows in one statement (ANSI; far faster than N separate inserts)
INSERT INTO Employee (name, dept_id, salary) VALUES
   ('Bob',   20, 55000),
   ('Carol', 10, 72000);

-- INSERT ... SELECT: bulk-copy from a query
INSERT INTO Employee_Archive (emp_id, name)
SELECT emp_id, name FROM Employee WHERE hired_on < DATE '2010-01-01';
```

> **Performance note.** A single multi-row `INSERT` (or `INSERT ... SELECT`) is dramatically faster than a loop of single-row inserts, because each statement incurs parse/plan/transaction overhead and (often) a network round-trip. For very large loads, vendors provide bulk paths: PostgreSQL `COPY`, MySQL `LOAD DATA INFILE`, SQL Server `BULK INSERT`/`bcp`, Oracle SQL\*Loader / external tables.

### 20.2 `UPDATE` and `DELETE`

```sql
UPDATE Employee SET salary = salary * 1.10 WHERE dept_id = 10;   -- 10% raise for dept 10

DELETE FROM Employee WHERE hired_on < DATE '2000-01-01';
```

> **The most expensive mistake in DML.** Forgetting the `WHERE` clause: `UPDATE Employee SET salary = 0;` zeroes *every* salary; `DELETE FROM Employee;` empties the table. Mitigations: run inside an explicit transaction so you can `ROLLBACK`, write the `WHERE` first, and use "safe update mode" (MySQL Workbench refuses key-less updates by default). This is a discipline question interviewers genuinely care about.

### 20.3 `MERGE` / UPSERT — insert-or-update

The need: "insert this row, but if a row with the same key exists, update it instead." ANSI provides `MERGE` (SQL:2003); vendors also offer shorthand.

```sql
-- ANSI MERGE (Oracle, SQL Server, PostgreSQL 15+, recent MySQL)
MERGE INTO Inventory AS tgt
USING (SELECT 'SKU123' AS sku, 5 AS qty) AS src
ON (tgt.sku = src.sku)
WHEN MATCHED THEN UPDATE SET qty = tgt.qty + src.qty
WHEN NOT MATCHED THEN INSERT (sku, qty) VALUES (src.sku, src.qty);
```

```sql
-- PostgreSQL idiomatic UPSERT
INSERT INTO Inventory (sku, qty) VALUES ('SKU123', 5)
ON CONFLICT (sku) DO UPDATE SET qty = Inventory.qty + EXCLUDED.qty;

-- MySQL idiomatic UPSERT
INSERT INTO Inventory (sku, qty) VALUES ('SKU123', 5)
ON DUPLICATE KEY UPDATE qty = qty + VALUES(qty);
```

> **Concurrency note (preview of Part 4).** UPSERT is *deceptively* tricky under concurrency: a naïve "SELECT then INSERT-or-UPDATE" in application code has a race window where two sessions both see "not present" and both insert, violating the key. The atomic `ON CONFLICT` / `MERGE` form pushes the check-and-act into a single engine operation that the concurrency-control layer serializes correctly. This is a concrete case where doing it in SQL beats doing it in the app.

---

#### Interview Questions — SQL DML

##### EASY — *Difference between `DELETE` and `UPDATE`?* (≈1 min)

`DELETE` removes whole rows; `UPDATE` modifies column values within existing rows. Both are DML, both take a `WHERE`, both are rollback-able within a transaction.

##### MEDIUM — *Write a query to give a 5% raise only to employees earning below the company average.* (≈4 min)

```sql
UPDATE Employee
SET    salary = salary * 1.05
WHERE  salary < (SELECT AVG(salary) FROM Employee);
```
A subtlety worth voicing: the subquery `AVG(salary)` is evaluated against the table's state at the *start* of the statement, so all qualifying employees are raised relative to the *original* average — the update doesn't "chase its own tail" as the average shifts. (Engines guarantee statement-level consistency for this.)

##### HARD — *Why is application-side "check-then-insert" unsafe for UPSERT, and how does `ON CONFLICT` fix it?* (≈6 min)

The application pattern is: `SELECT` to check existence → branch → `INSERT` or `UPDATE`. Between the `SELECT` and the `INSERT`, another concurrent session can insert the same key (a *time-of-check-to-time-of-use* race). Both sessions saw "absent," both attempt `INSERT`, and one fails on the unique/primary-key violation (or, worse, with a poorly chosen isolation level, you get a phantom and a duplicate). Wrapping it in a higher isolation level reduces but complicates this (serializable retries). The atomic `INSERT ... ON CONFLICT DO UPDATE` (PostgreSQL) or `MERGE` performs the existence check and the write as a *single* statement that the storage engine's concurrency control treats atomically — under the covers it attempts the insert, detects the unique-index conflict at the index level, and falls through to the update without a user-visible race. The deep point: pushing a check-and-act into one SQL statement lets the engine's locking/MVCC machinery (Part 4) enforce atomicity that application code can't easily replicate. (Even `ON CONFLICT` has subtle interactions with concurrent deletes; that nuance is in the final tricky bank.)

---

## 21. SQL DQL — Querying with `SELECT`

This is where you'll spend most interview time. The whole topic becomes intuitive once you fix the *evaluation order*.

### 21.1 The full `SELECT` skeleton

```sql
SELECT   [DISTINCT] select_list
FROM     table_refs [JOIN ...]
WHERE    row_predicate
GROUP BY grouping_columns
HAVING   group_predicate
ORDER BY sort_columns
LIMIT    n OFFSET m;          -- ANSI: OFFSET m ROWS FETCH NEXT n ROWS ONLY
```

### 21.2 Logical query processing order — the master key

You *write* SQL in one order, but the engine *logically evaluates* it in another. Memorize this; it explains nearly every "why doesn't this work" question:

```text
   WRITTEN ORDER                    LOGICAL EVALUATION ORDER
   ─────────────                    ────────────────────────
   SELECT      ┐                    1. FROM / JOIN   → build the row source
   FROM        │                    2. ON            → join condition
   WHERE       │   reordered        3. WHERE         → filter individual rows
   GROUP BY    │   by the engine →   4. GROUP BY      → form groups
   HAVING      │                    5. HAVING        → filter groups
   ORDER BY    │                    6. SELECT        → compute output columns,
   LIMIT       ┘                                       aliases, window functions
                                    7. DISTINCT      → remove duplicate output rows
                                    8. ORDER BY      → sort the result
                                    9. LIMIT/OFFSET  → slice
```

Three consequences fall straight out of this:

1. **`WHERE` cannot reference a `SELECT` alias.** `WHERE` (step 3) runs *before* `SELECT` (step 6), so the alias doesn't exist yet:
   ```sql
   SELECT salary * 12 AS annual FROM Employee WHERE annual > 1000000;  -- ERROR in standard SQL
   SELECT salary * 12 AS annual FROM Employee WHERE salary * 12 > 1000000;  -- correct
   ```
   *Vendor note:* MySQL leniently allows aliases in some clauses; PostgreSQL/SQL Server/Oracle follow the standard and reject it.
2. **`ORDER BY` *can* reference a `SELECT` alias**, because sorting (step 8) runs *after* `SELECT` (step 6): `ORDER BY annual` is fine.
3. **`HAVING` filters groups, `WHERE` filters rows** — see §21.4.

### 21.3 Aggregates and `GROUP BY`

Aggregate functions collapse many rows into one value: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` (ANSI), plus statistical/string-agg functions per vendor.

```sql
SELECT   dept_id, COUNT(*) AS headcount, AVG(salary) AS avg_pay
FROM     Employee
WHERE    salary > 0                 -- row filter, BEFORE grouping
GROUP BY dept_id
HAVING   COUNT(*) > 5               -- group filter, AFTER grouping
ORDER BY avg_pay DESC;
```

> **The single-value rule.** Every column in the `SELECT` list of a grouped query must be either (a) a grouping column, or (b) inside an aggregate. Otherwise the engine can't decide *which* row's value to show for a group. Standard SQL rejects `SELECT dept_id, name, COUNT(*) ... GROUP BY dept_id` (name isn't grouped or aggregated). *Vendor note:* old MySQL (before `ONLY_FULL_GROUP_BY` became default in 5.7+) silently returned an arbitrary `name` — a notorious correctness footgun; modern MySQL rejects it like the standard.

### 21.4 `WHERE` vs `HAVING` — the canonical comparison

| | `WHERE` | `HAVING` |
|---|---------|----------|
| Filters | Individual **rows** | **Groups** |
| Evaluated | *Before* `GROUP BY` (step 3) | *After* `GROUP BY` (step 5) |
| Can use aggregates? | **No** (groups don't exist yet) | **Yes** (`HAVING SUM(x) > 100`) |
| Can use non-aggregated columns? | Yes | Only grouping columns or aggregates |
| Performance | Reduces rows early → cheaper | Runs on already-grouped data |

**Rule of thumb:** filter as much as possible in `WHERE` (it shrinks the data *before* the expensive grouping); use `HAVING` only for conditions that inherently depend on aggregates.

```sql
-- "Departments where the average salary exceeds 50000, considering only active employees"
SELECT   dept_id, AVG(salary) AS avg_pay
FROM     Employee
WHERE    active = TRUE              -- WHERE: per-row condition, cheap, runs first
GROUP BY dept_id
HAVING   AVG(salary) > 50000;       -- HAVING: per-group condition on an aggregate
```

### 21.5 `ORDER BY`, `LIMIT`/`OFFSET`, pagination

```sql
-- ANSI standard pagination
SELECT name, salary FROM Employee
ORDER BY salary DESC
OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY;

-- PostgreSQL/MySQL/SQLite shorthand
SELECT name, salary FROM Employee ORDER BY salary DESC LIMIT 10 OFFSET 20;

-- SQL Server (older): TOP / newer: OFFSET-FETCH; Oracle (12c+): FETCH FIRST; older Oracle: ROWNUM
```

> **Pagination performance trap (forward-link to tricky bank).** `OFFSET 1000000 LIMIT 10` is slow because the engine must *generate and discard* the first million rows before returning ten. **Keyset pagination** (`WHERE id > :last_seen_id ORDER BY id LIMIT 10`) is far faster on large tables because it seeks directly via an index. Interviewers love this distinction.

> **Determinism note.** Without `ORDER BY`, result order is **undefined** (Part 1, §16.1 — relations are unordered). `LIMIT` without `ORDER BY` returns an *arbitrary* slice that can change between runs. Always pair `LIMIT` with a deterministic `ORDER BY`, including a tiebreaker (e.g., `ORDER BY salary DESC, emp_id`).

---

#### Interview Questions — SQL DQL

##### EASY — *Can you use a column alias defined in `SELECT` inside the `WHERE` clause?* (≈2 min)

No, in standard SQL — because `WHERE` is evaluated *before* `SELECT`, so the alias doesn't exist yet. You must repeat the expression. `ORDER BY` *can* use the alias, since sorting happens after `SELECT`.

##### MEDIUM — *Find the second-highest salary. Give two approaches.* (≈5 min)

```sql
-- Approach 1: correlated/sub-query (portable, handles ties as "distinct values")
SELECT MAX(salary) FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);

-- Approach 2: window function (more general — Nth highest)
SELECT salary FROM (
   SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rk
   FROM Employee
) t WHERE rk = 2;
```
Voice the subtlety: Approach 1 returns the second-highest *distinct* salary and returns `NULL` cleanly if there's no such value. Approach 2 with `DENSE_RANK` also treats ties as one rank (so multiple people can be "rank 2"); switching to `ROW_NUMBER` would pick exactly one arbitrary row. Stating which tie semantics you want is what separates a strong answer.

##### MEDIUM — *Rewrite this so the early filter is in the right clause: "departments whose total payroll over only full-time staff exceeds 1M."* (≈4 min)

```sql
SELECT   dept_id, SUM(salary) AS payroll
FROM     Employee
WHERE    employment_type = 'FULL_TIME'   -- per-row filter → WHERE (cheap, pre-grouping)
GROUP BY dept_id
HAVING   SUM(salary) > 1000000;          -- aggregate condition → HAVING
```
Putting `employment_type = 'FULL_TIME'` in `HAVING` would be wrong (it's not an aggregate and not a grouping column) and, even where tolerated, wasteful — it must filter rows *before* the sum is computed.

##### HARD — *Why is `LIMIT 10 OFFSET 1000000` slow, and what's the fix?* (≈6 min)

`OFFSET n` does not let the engine "jump" to row n+1; the relational/SQL model has no row addresses to seek to. The engine must actually *produce* the first 1,000,000 ordered rows (scanning and sorting, or walking an index) and then *throw them away*, returning only the next 10 — so cost grows linearly with the offset, and deep pages get progressively slower. The fix is **keyset (a.k.a. seek-method) pagination**: remember the sort key of the last row you showed and ask for rows *after* it — `WHERE (salary, emp_id) < (:last_salary, :last_id) ORDER BY salary DESC, emp_id DESC LIMIT 10`. With an index on `(salary, emp_id)`, the engine seeks directly to the boundary and reads ten rows in roughly constant time regardless of how deep you are. The trade-offs: keyset pagination can't jump to an arbitrary page number (only next/prev), and requires a stable, unique sort key — but for "infinite scroll" and large datasets it's the correct pattern, and OFFSET is fine only for shallow pages.

---

## 22. JOINs

Joins are how the value-based relational model (Part 1, §2.4) reassembles data that normalization deliberately split apart. This is the densest SQL interview area; understand the *semantics* of each join, not just the syntax.

### 22.1 The join family

```text
   CROSS JOIN        every row of A paired with every row of B   (Cartesian product, §17)
   INNER JOIN        only rows where the ON condition matches
   LEFT OUTER JOIN   all of A; matched B columns, or NULLs where no B match
   RIGHT OUTER JOIN  all of B; matched A columns, or NULLs where no A match
   FULL OUTER JOIN   all of A and all of B; NULLs where either side lacks a match
   SELF JOIN         a table joined to itself (alias it twice)
   NATURAL JOIN      auto-join on all same-named columns (use with caution)
```

### 22.2 Worked example with output tables

Given:

```text
  Employee                         Department
  ┌────────┬────────┬─────────┐    ┌─────────┬───────────┐
  │ emp_id │ name   │ dept_id │    │ dept_id │ dept_name │
  ├────────┼────────┼─────────┤    ├─────────┼───────────┤
  │ 1      │ Alice  │ 10      │    │ 10      │ Sales     │
  │ 2      │ Bob    │ 20      │    │ 20      │ Eng       │
  │ 3      │ Carol  │ NULL    │    │ 30      │ Legal     │   ← no employees
  └────────┴────────┴─────────┘    └─────────┴───────────┘
                        ▲ Carol has no department
```

**INNER JOIN** — only matches (Carol dropped, Legal dropped):

```sql
SELECT e.name, d.dept_name
FROM Employee e JOIN Department d ON e.dept_id = d.dept_id;
```
```text
  ┌───────┬───────────┐
  │ name  │ dept_name │
  ├───────┼───────────┤
  │ Alice │ Sales     │
  │ Bob   │ Eng       │
  └───────┴───────────┘   ← Carol (no dept) and Legal (no employee) both excluded
```

**LEFT OUTER JOIN** — keep *all* employees, even unmatched (Carol appears with NULL dept):

```sql
SELECT e.name, d.dept_name
FROM Employee e LEFT JOIN Department d ON e.dept_id = d.dept_id;
```
```text
  ┌───────┬───────────┐
  │ name  │ dept_name │
  ├───────┼───────────┤
  │ Alice │ Sales     │
  │ Bob   │ Eng       │
  │ Carol │ NULL      │   ← preserved from the LEFT table, NULL filled in
  └───────┴───────────┘
```

**FULL OUTER JOIN** — keep everything from both sides (Carol *and* Legal appear):

```text
  ┌───────┬───────────┐
  │ name  │ dept_name │
  ├───────┼───────────┤
  │ Alice │ Sales     │
  │ Bob   │ Eng       │
  │ Carol │ NULL      │   ← employee with no department
  │ NULL  │ Legal     │   ← department with no employees
  └───────┴───────────┘
```
*Vendor note:* MySQL has **no** `FULL OUTER JOIN` keyword; you emulate it with `LEFT JOIN ... UNION ... RIGHT JOIN`.

### 22.3 INNER vs OUTER — the canonical comparison

| | INNER JOIN | OUTER JOIN (LEFT/RIGHT/FULL) |
|---|-----------|------------------------------|
| Unmatched rows | Dropped | **Preserved**, padded with NULLs |
| Result size vs inputs | ≤ Cartesian; can be smaller than either input | ≥ the preserved side's row count |
| NULLs from join | Only from existing data | Introduced where no match exists |
| Typical use | "rows that relate" | "all of X, with related Y if any" (find missing matches) |
| Finding "orphans" | Can't directly | `LEFT JOIN ... WHERE right.key IS NULL` |

### 22.4 The "anti-join" pattern (finding what's missing)

```sql
-- Employees with NO department (the orphan-finding idiom):
SELECT e.name
FROM   Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id
WHERE  d.dept_id IS NULL;          -- the LEFT JOIN produced a NULL → no match existed
```
This is semantically an *anti-join* and is often more efficient (and always NULL-safe) than `WHERE dept_id NOT IN (SELECT dept_id FROM Department)` — recall the `NOT IN`/NULL trap from §18.2.

### 22.5 Self join

```sql
-- "Each employee and their manager's name" (manager_id references emp_id in the same table)
SELECT e.name AS employee, m.name AS manager
FROM   Employee e
LEFT JOIN Employee m ON e.manager_id = m.emp_id;   -- LEFT keeps the CEO (no manager)
```
The table is referenced twice under different aliases (`e`, `m`); conceptually you're joining two *copies*. `LEFT` matters: the CEO has `manager_id IS NULL`, and an inner join would silently drop them.

### 22.6 A note on join *execution* (bridge to Part 6)

The keywords above describe *what* a join means; the optimizer chooses *how* to execute it — **nested-loop join** (good when one side is tiny or well-indexed), **hash join** (good for large equi-joins with no useful index), or **sort-merge join** (good when inputs are already sorted or for range joins). The same `INNER JOIN` can run any of these depending on data size and indexes. Full algorithm treatment, with cost models and dry-runs, is in Part 6.

---

#### Interview Questions — JOINs

##### EASY — *What does an `INNER JOIN` return that a `CROSS JOIN` doesn't filter?* (≈2 min)

A `CROSS JOIN` returns every possible pairing (the Cartesian product, `|A| × |B|` rows). An `INNER JOIN` is a `CROSS JOIN` followed by keeping only the pairs that satisfy the `ON` condition — so it's a filtered Cartesian product.

##### MEDIUM — *How do you find rows in table A that have no matching row in table B?* (≈4 min)

The anti-join idiom: `LEFT JOIN` B onto A, then keep rows where B's key came back NULL.
```sql
SELECT a.*
FROM A LEFT JOIN B ON A.k = B.k
WHERE B.k IS NULL;
```
Alternatives are `NOT EXISTS` (NULL-safe, often well-optimized) and `NOT IN` (avoid if B's key can be NULL — see §18.2). Prefer `LEFT JOIN ... IS NULL` or `NOT EXISTS` in production.

##### HARD — *A `LEFT JOIN` query "loses" the rows it was supposed to preserve when you add a condition on the right table. Why, and how do you fix it?* (≈6–8 min)

This is the classic *"a `LEFT JOIN` with a `WHERE` on the right table silently becomes an `INNER JOIN`"* bug. Consider:
```sql
SELECT e.name, d.dept_name
FROM Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id
WHERE d.location = 'NYC';        -- BUG
```
For an employee with no department, the `LEFT JOIN` produces `d.location = NULL`; the predicate `NULL = 'NYC'` is **UNKNOWN**, so `WHERE` discards the row — undoing the outer join's whole purpose. The fix depends on intent: if the condition should apply *only to matched rows* (still keep unmatched employees), move it into the `ON` clause, which is evaluated *during* the join, before NULL-padding:
```sql
SELECT e.name, d.dept_name
FROM Employee e
LEFT JOIN Department d ON e.dept_id = d.dept_id AND d.location = 'NYC';
```
Now non-NYC or non-existent departments simply yield `NULL` dept columns but the employee row survives. The deep principle being tested: **`ON` conditions filter what gets matched (before NULL-padding); `WHERE` conditions filter the final result (after NULL-padding)** — and any `WHERE` predicate that requires a right-side column to be non-NULL effectively converts the outer join to an inner one. Knowing *where* to place a predicate (ON vs WHERE) on an outer join is one of the truest signals of SQL fluency.

---

## 23. Set Operations

These implement Part 1's relational-algebra set operators (§17.1) directly, and they're where SQL's bag-vs-set duality (§16.1) is most visible.

| SQL | RA operator | Semantics | Duplicates |
|-----|-------------|-----------|------------|
| `UNION` | ∪ | Rows in either query | **Removed** (set) |
| `UNION ALL` | (bag union) | Rows in either query | **Kept** (multiset) |
| `INTERSECT` | ∩ | Rows in both | Removed |
| `EXCEPT` (Oracle: `MINUS`) | − | Rows in first, not second | Removed |

All require the two queries to be **union-compatible**: same number of columns, with positionally compatible types (names come from the first query).

### 23.1 `UNION` vs `UNION ALL` — the comparison that matters for performance

```sql
SELECT city FROM Customers
UNION ALL                      -- keeps duplicates, NO dedup pass → faster
SELECT city FROM Suppliers;

SELECT city FROM Customers
UNION                          -- removes duplicates → engine must sort or hash → slower
SELECT city FROM Suppliers;
```

| | `UNION` | `UNION ALL` |
|---|--------|-------------|
| Duplicates | Eliminated | Preserved |
| Cost | Higher — requires a sort/hash dedup pass | Lower — just concatenates |
| When to use | You genuinely need distinct rows | You know there are no dupes, or you want them (and for speed) |

> **Practical rule.** Default to `UNION ALL` and only use `UNION` when deduplication is actually required. Many developers reflexively write `UNION` and pay an unnecessary sort on every execution — a real, measurable cost on large result sets. (Whether `UNION ALL` *can* produce duplicates in your data is something you must reason about; if the two sources are provably disjoint, `UNION ALL` is both correct and faster.)

> **Vendor note.** Oracle spells set-difference `MINUS`; everyone else uses the ANSI `EXCEPT`. MySQL only added `INTERSECT`/`EXCEPT` in 8.0.31 — older MySQL lacked them entirely and required `EXISTS`/`NOT EXISTS` workarounds.

---

#### Interview Questions — Set Operations

##### EASY — *Difference between `UNION` and `UNION ALL`?* (≈1 min)

`UNION` removes duplicate rows (and pays for a dedup pass); `UNION ALL` keeps all rows including duplicates and is therefore faster. Use `UNION ALL` unless you specifically need distinct results.

##### MEDIUM — *Two queries return different column counts but you want to stack them. What's required, and how do you fix a mismatch?* (≈3 min)

Set operations require **union compatibility**: identical column count and positionally compatible types. If counts differ, pad the shorter query with placeholder columns of a compatible type — e.g., `SELECT id, name, NULL AS extra FROM A UNION ALL SELECT id, name, note FROM B`. Column names in the combined result come from the *first* query. Type mismatches in a position cause an error (or implicit coercion in lenient engines), so align types explicitly with `CAST`.

---

## 24. Subqueries & Correlated Subqueries

A subquery is a `SELECT` nested inside another statement. The crucial split is **non-correlated** (runs once, independent) vs **correlated** (references the outer query, conceptually re-runs per outer row).

### 24.1 Forms of subquery

```sql
-- Scalar subquery (returns exactly one row, one column) — usable where a value is expected
SELECT name, salary,
       (SELECT AVG(salary) FROM Employee) AS company_avg     -- non-correlated scalar
FROM Employee;

-- IN subquery (set membership)
SELECT name FROM Employee
WHERE dept_id IN (SELECT dept_id FROM Department WHERE location = 'NYC');

-- EXISTS subquery (correlated; tests for "at least one matching row")
SELECT d.dept_name FROM Department d
WHERE EXISTS (SELECT 1 FROM Employee e WHERE e.dept_id = d.dept_id);  -- depts that HAVE employees
```

### 24.2 Correlated subqueries — the mental model

A correlated subquery refers to a column from the outer query, so it cannot be evaluated independently — *conceptually* it re-executes for each candidate outer row (optimizers often rewrite it into a join, so don't assume literal row-by-row execution).

```sql
-- "Employees earning more than their own department's average"
SELECT e.name, e.salary
FROM   Employee e
WHERE  e.salary > (SELECT AVG(e2.salary)
                   FROM   Employee e2
                   WHERE  e2.dept_id = e.dept_id);   -- e.dept_id is the correlation
```

### 24.3 `IN` vs `EXISTS` — semantics and the NULL angle

| | `IN (subquery)` | `EXISTS (subquery)` |
|---|-----------------|---------------------|
| Tests | Whether a value is in a returned set | Whether the subquery returns *any* row |
| NULL behavior | `NOT IN` is unsafe if the set contains NULL (§18.2) | `EXISTS`/`NOT EXISTS` are NULL-safe |
| Correlation | Usually non-correlated | Usually correlated |
| Short-circuits | Must (logically) build the set | Stops at the first matching row |

> **The portable safety rule:** prefer `NOT EXISTS` over `NOT IN` whenever the subquery's column can be NULL, because `NOT EXISTS` uses existential logic that isn't poisoned by NULLs. (Performance between `IN` and `EXISTS` is usually equalized by modern optimizers; correctness is the deciding factor.)

### 24.4 `ANY`/`ALL`

```sql
WHERE salary > ALL (SELECT salary FROM Employee WHERE dept_id = 10)  -- > every dept-10 salary
WHERE salary > ANY (SELECT salary FROM Employee WHERE dept_id = 10)  -- > at least one
```
`> ALL (set)` equals `> MAX(set)`; `> ANY (set)` equals `> MIN(set)` — a useful simplification, and another spot where an empty or NULL-containing set produces surprising truth values (deferred to the tricky bank).

---

#### Interview Questions — Subqueries

##### EASY — *What is a correlated subquery?* (≈2 min)

A subquery that references a column from the outer query, so it cannot be run on its own — it logically depends on (and conceptually re-evaluates for) each outer row. Contrast a non-correlated subquery, which runs once independently.

##### MEDIUM — *Find employees who earn more than the average salary of their own department.* (≈4 min)

See §24.2 — a correlated subquery comparing each employee's salary to the average over `e2.dept_id = e.dept_id`. Voice that the correlation column (`e.dept_id`) is what makes the inner average "per department" rather than company-wide, and that a window-function alternative (`AVG(salary) OVER (PARTITION BY dept_id)`) computes all the per-department averages in a single pass and is usually faster (§26).

##### HARD — *When does `NOT IN` give a different result from `NOT EXISTS`, and why?* (≈6 min)

They diverge precisely when the `NOT IN` subquery returns at least one **NULL**. `x NOT IN (subquery)` is logically `x <> v1 AND x <> v2 AND ... AND x <> NULL`; the `x <> NULL` term is UNKNOWN, dragging the whole conjunction to UNKNOWN for *every* `x` (AND truth table), so `NOT IN` returns *nothing* — even rows that obviously aren't in the list. `NOT EXISTS`, by contrast, asks "is there no matching row?" using existential semantics: a NULL in the subquery simply fails to match the correlation predicate and is ignored, so it behaves intuitively. The practical guidance: treat `NOT IN` against a nullable column as a latent bug; either guarantee non-NULL (filter `WHERE col IS NOT NULL` in the subquery) or use `NOT EXISTS`/anti-join. This is the same three-valued-logic root as §18.2's trap, applied to subqueries — and a favorite because it's a *silent* wrong answer, not an error.

---

## 25. Common Table Expressions (CTEs) & Recursive Queries

A CTE (`WITH` clause, SQL:1999) names a temporary result set for the duration of one statement — improving readability and enabling *recursion*, which plain `SELECT` cannot express.

### 25.1 Plain CTE — readability and reuse

```sql
WITH dept_avg AS (
    SELECT dept_id, AVG(salary) AS avg_pay
    FROM   Employee
    GROUP BY dept_id
)
SELECT e.name, e.salary, da.avg_pay
FROM   Employee e
JOIN   dept_avg da ON da.dept_id = e.dept_id
WHERE  e.salary > da.avg_pay;
```
The CTE `dept_avg` reads top-to-bottom like a pipeline, replacing a nested subquery and letting you reference it multiple times.

> **Optimization note.** Whether a CTE is *materialized* (computed once into a temp result) or *inlined* (folded into the main query) is engine-dependent. Historically PostgreSQL **always materialized** CTEs (an "optimization fence"), which could hurt performance; since **PostgreSQL 12** it inlines non-recursive, single-reference CTEs by default (override with `MATERIALIZED`/`NOT MATERIALIZED`). SQL Server and Oracle generally inline. Know your engine before assuming a CTE is "free."

### 25.2 Recursive CTE — querying hierarchies and graphs

This is the headline feature: traversing parent-child trees (org charts, bill-of-materials, category trees) and graph reachability — things relational algebra famously *cannot* do (transitive closure is beyond first-order RA, §17), which is why SQL:1999 added recursion explicitly.

```sql
-- Org chart: everyone in Alice's reporting tree, with their depth
WITH RECURSIVE org AS (
    -- anchor member: the root
    SELECT emp_id, name, manager_id, 1 AS depth
    FROM   Employee
    WHERE  name = 'Alice'

    UNION ALL

    -- recursive member: people who report to someone already in `org`
    SELECT e.emp_id, e.name, e.manager_id, o.depth + 1
    FROM   Employee e
    JOIN   org o ON e.manager_id = o.emp_id
)
SELECT depth, name FROM org ORDER BY depth, name;
```

**How it executes (the mental model):**

```text
  Iteration 0 (anchor):   { Alice (depth 1) }
  Iteration 1:            join Employee to {Alice} → Alice's direct reports (depth 2)
  Iteration 2:            join Employee to depth-2 set → their reports (depth 3)
  ...                     repeat until the recursive member returns no new rows
  Result = UNION ALL of every iteration's output
```

> **Safety note.** A cycle in the data (A manages B manages A) makes a naïve recursive CTE loop forever. Guard with a depth limit (`WHERE depth < 100`) or cycle detection (PostgreSQL's `CYCLE` clause; SQL Server `MAXRECURSION` hint defaults to 100). *Vendor note:* Oracle historically used proprietary `CONNECT BY ... START WITH` for hierarchies before adopting the standard recursive CTE.

---

#### Interview Questions — CTEs & Recursion

##### EASY — *What does `WITH` give you that a subquery doesn't?* (≈2 min)

Readability (a named, top-to-bottom pipeline), the ability to reference the same intermediate result multiple times by name, and — with `WITH RECURSIVE` — recursion, which lets you traverse hierarchies and compute transitive closures that a non-recursive query cannot express.

##### HARD — *Write a recursive CTE to compute the total bill-of-materials quantity for a product assembled from sub-components, and explain the termination condition.* (≈7 min)

```sql
WITH RECURSIVE bom AS (
    SELECT component_id, quantity            -- anchor: direct children of the top product
    FROM   Assembly
    WHERE  parent_id = :top_product

    UNION ALL

    SELECT a.component_id, b.quantity * a.quantity   -- multiply quantities down the tree
    FROM   Assembly a
    JOIN   bom b ON a.parent_id = b.component_id
)
SELECT component_id, SUM(quantity) AS total_qty
FROM   bom
GROUP BY component_id;
```
The recursion *terminates* because each iteration's recursive member joins the *previous* iteration's new rows against `Assembly`; once it reaches **leaf components** (parts that are not themselves parents of anything in `Assembly`), the join produces **no new rows**, and a recursive CTE halts when the recursive member yields an empty set. The quantity-multiplication (`b.quantity * a.quantity`) accumulates the product of quantities along each path from the top product down to each part — so a part used 3-per-subassembly in a subassembly used 4-per-product contributes 12. The two things being tested: (1) the structural pattern (anchor + recursive member joined to the prior step), and (2) understanding that **termination is data-driven** (empty recursive result), which is also why cyclic data needs an explicit guard.

---

## 26. Window Functions

Window functions (SQL:2003) compute a value *per row* using a "window" of related rows — *without* collapsing rows the way `GROUP BY` does. They are the single biggest expressiveness leap modern SQL added, and a frequent senior-interview discriminator.

### 26.1 The core idea

`GROUP BY` reduces each group to one row. A window function keeps every row but lets each one *see* an associated set of rows (its window) to compute things like running totals, ranks, and "compare to the group average" — all in one pass.

```sql
SELECT name, dept_id, salary,
       AVG(salary) OVER (PARTITION BY dept_id)            AS dept_avg,
       RANK()      OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rank_in_dept,
       SUM(salary) OVER (PARTITION BY dept_id ORDER BY salary
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM Employee;
```

Anatomy of `OVER(...)`:
- **`PARTITION BY`** — split rows into independent windows (like `GROUP BY`, but rows are retained).
- **`ORDER BY`** — order *within* the window (required for ranking and running aggregates).
- **frame** (`ROWS`/`RANGE BETWEEN ...`) — which subset of the ordered partition each row sees.

### 26.2 The ranking functions — the trio you must distinguish

```text
  salaries: 100, 90, 90, 80         ROW_NUMBER   RANK   DENSE_RANK
  ───────────────────────────       ──────────   ────   ──────────
  100                               1            1      1
   90                               2            2      2
   90                               3            2      2      ← tie
   80                               4            4      3
                                                 ▲ gap   ▲ no gap
```

- **`ROW_NUMBER()`** — unique sequential number; ties broken arbitrarily (or by extra `ORDER BY` keys).
- **`RANK()`** — ties share a rank; the next rank *skips* (1,2,2,4).
- **`DENSE_RANK()`** — ties share a rank; the next rank does *not* skip (1,2,2,3).
- **`NTILE(n)`** — distribute rows into `n` buckets (quartiles, percentiles).
- **`LAG()`/`LEAD()`** — access a previous/next row's value (for period-over-period deltas).

### 26.3 Why this beats self-joins

Before window functions, "each row vs its group's average" required a correlated subquery or a self-join — O(n²)-ish in the worst case and verbose. `AVG(salary) OVER (PARTITION BY dept_id)` does it in a single ordered/partitioned pass. Likewise, "top 3 earners per department" is a one-liner with `ROW_NUMBER()` filtered in an outer query, versus a gnarly correlated count before. This is both a performance and a clarity win.

```sql
-- Top 3 paid employees in each department
SELECT * FROM (
   SELECT name, dept_id, salary,
          ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
   FROM Employee
) t
WHERE rn <= 3;
```
(You can't put the window function in `WHERE` directly because — recall §21.2 — window functions are computed in step 6, *after* `WHERE` in step 3; hence the subquery/CTE wrapper.)

---

#### Interview Questions — Window Functions

##### MEDIUM — *Difference between `RANK()`, `DENSE_RANK()`, and `ROW_NUMBER()`?* (≈3 min)

All assign an ordinal within an ordered partition, differing in tie handling. `ROW_NUMBER()` always gives distinct numbers (ties broken arbitrarily). `RANK()` gives ties the same number but then *skips* (1,2,2,4). `DENSE_RANK()` gives ties the same number with *no gap* (1,2,2,3). Pick `ROW_NUMBER` when you need exactly one row per position (e.g., dedup), `DENSE_RANK` for "distinct value ranking," `RANK` for competition-style standings.

##### HARD — *Why can't you filter on a window function in `WHERE`, and how do you get "top N per group"?* (≈6 min)

Because of logical query processing order (§21.2): `WHERE` is evaluated at step 3, but window functions are computed at step 6 (during/after `SELECT`), so the window result doesn't exist when `WHERE` runs — referencing it there is a scoping error. The standard idiom is to compute the window value in a subquery or CTE (where it becomes an ordinary column of the derived table) and filter it in the *outer* query:
```sql
WITH ranked AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn
  FROM Employee
)
SELECT * FROM ranked WHERE rn <= 3;
```
The deeper point being probed: a window function is *not* an aggregate and *not* a row filter — it's an output-phase computation, so any condition on its result must happen in a later phase, which in SQL means a separate query level. Bonus depth: choose `ROW_NUMBER` vs `RANK`/`DENSE_RANK` deliberately depending on whether ties should all be included in the "top N" — with `RANK`, "top 3" might return more than three rows if there are ties at rank 3, which is sometimes what you want and sometimes a bug.

---

## 27. SQL DCL — Data Control Language

DCL governs *who can do what* — the authorization layer that answers Part 1's §1.2 "security" problem. Full security/authentication treatment is in Part 8; here is the SQL surface.

### 27.1 `GRANT` and `REVOKE`

```sql
GRANT SELECT, INSERT ON Employee TO analyst;          -- privileges on an object
GRANT SELECT ON Employee TO analyst WITH GRANT OPTION; -- analyst may re-grant to others
REVOKE INSERT ON Employee FROM analyst;
REVOKE SELECT ON Employee FROM analyst CASCADE;        -- also revoke from those analyst granted
```

- **Object privileges:** `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `REFERENCES`, `EXECUTE`, etc., on tables/views/procedures (possibly column-scoped: `GRANT UPDATE(salary) ON Employee TO ...`).
- **System privileges:** `CREATE TABLE`, `CREATE USER`, etc. (vendor-specific names).
- **`WITH GRANT OPTION`** lets the grantee pass the privilege on — and **`REVOKE ... CASCADE`** then chases that chain (revoking transitively granted privileges).

### 27.2 Roles — privileges in bundles

Granting privileges to individual users doesn't scale. **Roles** (named privilege bundles, SQL:1999) are the standard answer:

```sql
CREATE ROLE reporting;
GRANT SELECT ON Employee, Department TO reporting;
GRANT reporting TO alice, bob;        -- both inherit all of reporting's privileges
```
This is **Role-Based Access Control (RBAC)**: manage permissions by job function, not per person — when someone changes roles, you regrant a role, not dozens of object privileges. PostgreSQL unifies users and roles (a user *is* a role with `LOGIN`); Oracle and SQL Server have explicit role objects.

> **Principle of least privilege.** Grant the minimum needed. A reporting app should hold `SELECT` only; the schema-migration account is separate and holds DDL rights. This limits blast radius if credentials leak — a security fundamental that DCL operationalizes.

---

#### Interview Questions — DCL

##### EASY — *What do `GRANT` and `REVOKE` do?* (≈1 min)

`GRANT` gives a user or role specific privileges on database objects; `REVOKE` takes them away. They implement the DBMS's authorization system.

##### MEDIUM — *What does `WITH GRANT OPTION` do, and what's the danger?* (≈4 min)

It lets the grantee re-grant the same privilege to *other* users. The danger is loss of central control: privileges propagate in a tree you didn't directly authorize, so an over-trusted user can widen access beyond intent. `REVOKE ... CASCADE` exists precisely to clean this up by transitively revoking everything that flowed from the original grant — but if some downstream grantee independently received the privilege from another path, behavior gets subtle. Best practice in tightly governed systems is to avoid `WITH GRANT OPTION` for end users and centralize granting through roles managed by the DBA.

---

## 28. SQL TCL — Transaction Control Language

TCL marks transaction boundaries — the *interface* to the ACID machinery covered fully in Part 4. Here is the SQL surface and just enough semantics to use it correctly.

### 28.1 The statements

```sql
BEGIN;                          -- start a transaction (START TRANSACTION in ANSI/MySQL)
   UPDATE Account SET balance = balance - 500 WHERE id = 1;
   SAVEPOINT after_debit;       -- a named intermediate point
   UPDATE Account SET balance = balance + 500 WHERE id = 2;
   -- ROLLBACK TO after_debit;  -- undo back to the savepoint, keeping the debit
COMMIT;                         -- make all changes durable and visible (atomicity)
-- ROLLBACK;                    -- discard the entire transaction
```

- **`COMMIT`** — make the transaction's effects permanent and visible to others (the *Durability* + visibility moment).
- **`ROLLBACK`** — undo everything since the transaction began (or since a savepoint).
- **`SAVEPOINT` / `ROLLBACK TO SAVEPOINT`** — partial rollback within a transaction, useful for "try a step, undo just that step on failure."
- **`SET TRANSACTION ISOLATION LEVEL ...`** — choose how strongly this transaction is isolated from concurrent ones.

### 28.2 Isolation levels — the preview (full treatment in Part 4)

The ANSI standard defines four isolation levels by which **read anomalies** they permit:

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|-----------------|------------|---------------------|--------------|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented | Possible* |
| SERIALIZABLE | Prevented | Prevented | Prevented |

> **Vendor note (a major trap, expanded in Part 4 and the tricky bank).** The *names* are standardized; the *behavior* is not. PostgreSQL's default is READ COMMITTED, and its REPEATABLE READ (snapshot isolation) actually *also* prevents phantoms in most cases — stronger than the standard requires. MySQL/InnoDB's default is REPEATABLE READ, implemented with next-key locking that prevents many phantoms. Oracle offers READ COMMITTED and SERIALIZABLE (no READ UNCOMMITTED). So "REPEATABLE READ" means materially different things across engines. Never reason about isolation by name alone; know your engine's concrete guarantees.

### 28.3 Autocommit — the silent default

Most client tools run in **autocommit** mode: each statement is its own transaction, committed immediately. That's why a single `UPDATE` "just works" without `BEGIN`/`COMMIT`. To group statements atomically you must explicitly open a transaction (or disable autocommit). Forgetting this is why a multi-step "transfer" can leave money debited but not credited if it isn't wrapped in `BEGIN ... COMMIT` — the textbook atomicity failure (Part 4).

---

#### Interview Questions — TCL

##### EASY — *What's the difference between `COMMIT` and `ROLLBACK`?* (≈1 min)

`COMMIT` makes all changes in the current transaction permanent and visible to others; `ROLLBACK` discards them, restoring the state as if the transaction never ran.

##### MEDIUM — *What is a `SAVEPOINT` and when is it useful?* (≈3 min)

A savepoint is a named marker inside a transaction that you can roll back *to* without aborting the whole transaction. It's useful for "attempt a sub-step, and if it fails, undo only that sub-step while keeping earlier work" — e.g., in a batch import, you set a savepoint before each record, and on a bad record you `ROLLBACK TO` the savepoint, log the error, and continue, rather than losing the entire batch. It gives fine-grained recovery within one atomic unit.

---

## 29. SQL Constraints

Constraints are declarative rules the engine enforces on every write, from every client (Part 1, §4 — "the DBMS enforces integrity, not the app"). They are how *integrity constraints* (§31) are actually expressed in SQL.

### 29.1 The constraint types

| Constraint | Guarantees | Notes |
|------------|------------|-------|
| `NOT NULL` | Column can't be NULL | The only constraint that *must* be column-level |
| `UNIQUE` | No duplicate values | Allows NULLs (multiple, per standard — see §16.3 vendor split) |
| `PRIMARY KEY` | Unique **and** NOT NULL | At most one per table; the chosen identifier (entity integrity) |
| `FOREIGN KEY` | Value references an existing key elsewhere (or is NULL) | Referential integrity; supports referential actions |
| `CHECK` | A boolean predicate holds for each row | `CHECK (salary >= 0)`; row-level (mostly) |
| `DEFAULT` | A value used when none supplied | Strictly a *default*, not a constraint, but declared alongside |

### 29.2 Column-level vs table-level

```sql
CREATE TABLE OrderLine (
    order_id   INT,
    line_no    INT,
    qty        INT NOT NULL CHECK (qty > 0),        -- column-level CHECK
    PRIMARY KEY (order_id, line_no),                -- table-level (multi-column key REQUIRES this)
    CONSTRAINT fk_order FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    CONSTRAINT chk_pair CHECK (line_no >= 1)        -- table-level, named
);
```
Multi-column constraints (composite PK/FK, cross-column CHECK) *must* be table-level. Always **name** table-level constraints — the name appears in violation errors and lets you `ALTER ... DROP CONSTRAINT` cleanly.

### 29.3 `FOREIGN KEY` referential actions — what happens when the parent changes

```sql
FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
   ON DELETE CASCADE      -- delete child rows when the parent is deleted
   ON UPDATE CASCADE      -- propagate a key change to children
```

| Action | On parent DELETE/UPDATE, the child... |
|--------|----------------------------------------|
| `CASCADE` | is deleted / updated to match |
| `SET NULL` | has its FK set to NULL (column must be nullable) |
| `SET DEFAULT` | has its FK set to its declared default |
| `RESTRICT` | operation is **rejected immediately** if children exist |
| `NO ACTION` | operation is rejected, **checked at end of statement** (allows deferred fix-up) |

> **`RESTRICT` vs `NO ACTION` — the subtle one.** Both forbid orphaning, but `NO ACTION` defers the check to the end of the statement (or transaction, if deferrable), so a single statement that deletes a parent *and* its children in the right order can succeed; `RESTRICT` checks immediately and would reject mid-statement. *Vendor note:* **MySQL/InnoDB treats them identically and doesn't truly defer**; **PostgreSQL** honors the distinction and supports `DEFERRABLE INITIALLY DEFERRED` constraints checked only at `COMMIT` — invaluable for inserting mutually-referencing rows.

### 29.4 `CHECK` constraints — and a vendor caution

```sql
CREATE TABLE Account (
    balance NUMERIC(12,2) CHECK (balance >= 0),
    type    CHAR(1)       CHECK (type IN ('S','C'))
);
```
> **Vendor note.** **MySQL silently ignored `CHECK` constraints until version 8.0.16** — it parsed them but didn't enforce them, a notorious source of "my constraint isn't working" bugs on older MySQL. PostgreSQL, Oracle, and SQL Server have long enforced them. Standard `CHECK` constraints generally can't reference *other rows* or run subqueries (that's what `ASSERTION`s were for in the standard, but almost no engine implements assertions — cross-row rules are done with triggers, Part 7).

---

#### Interview Questions — Constraints

##### EASY — *Name the difference between `UNIQUE` and `PRIMARY KEY`.* (≈2 min)

`PRIMARY KEY` = `UNIQUE` + `NOT NULL`, and there can be at most one per table (it's the chosen identifier). `UNIQUE` allows NULLs (multiple, per the standard) and you can have several per table. (Full table in §30.)

##### MEDIUM — *What's the difference between `ON DELETE CASCADE` and `ON DELETE SET NULL`, and when would you choose each?* (≈4 min)

`CASCADE` deletes the child rows when their parent is deleted — appropriate when children *cannot meaningfully exist* without the parent (delete an order → its order-lines should go too; delete a weak entity's owner → the weak entity must go, Part 1 §13). `SET NULL` keeps the child rows but nulls out the reference — appropriate when the child is *independently meaningful* and merely loses an optional association (delete a department → keep the employees but null their `dept_id` until reassigned). The choice encodes a business rule about existence dependency; choosing `CASCADE` where you meant `SET NULL` can silently delete data you wanted to keep, so it's a decision to make deliberately, not by default.

##### HARD — *You need to insert two rows that reference each other via foreign keys (e.g., a circular `employee.mentor_id`/`mentor.protege_id`). How?* (≈6 min)

The problem: whichever row you insert first violates its FK because the other row doesn't exist yet — an immediate-check FK rejects it. There are three standard escapes. (1) **Make one FK nullable**, insert both rows with that FK NULL, then `UPDATE` to wire them together — always works but requires a nullable column. (2) **Deferrable constraints** (PostgreSQL, Oracle): declare the FK `DEFERRABLE INITIALLY DEFERRED` so referential checks are postponed to `COMMIT`; then insert both rows inside one transaction in any order and let the check pass at commit time, when both exist. This is the cleanest solution and exactly what deferred constraints were designed for. (3) For a true *self-reference* you can sometimes insert with the FK pointing to the row's own to-be-assigned key if the engine assigns it first, but that's fragile. The depth signal is knowing that **constraint check *timing*** is itself configurable (immediate vs deferred), that this differs sharply by vendor (MySQL/InnoDB doesn't support deferrable FKs, forcing approach 1), and that deferral is the principled answer to chicken-and-egg referential dependencies. This ties back to §29.3's `RESTRICT` vs `NO ACTION` timing distinction.

---

## 30. Keys — Full Treatment

Part 1, §16.3 established the key *hierarchy* (super ⊇ candidate ⊇ primary). Here we complete it with the comparisons interviewers drill and the surrogate-vs-natural debate.

### 30.1 Consolidated key reference

| Key | One-line definition | NULLs? | How many per table |
|-----|---------------------|--------|--------------------|
| Super key | Any uniquely-identifying attribute set | n/a | Many |
| Candidate key | A *minimal* super key | components not NULL by intent | Possibly several |
| Primary key | The chosen candidate key | **No** (entity integrity) | Exactly one |
| Alternate key | A candidate key not chosen as PK | per UNIQUE rules | The remaining candidates |
| Composite key | A key spanning ≥ 2 columns | per column rules | — |
| Foreign key | References another relation's key | **Yes** (or wholly NULL) | Many |
| Surrogate key | System-generated artificial identifier | No | Typically one (the PK) |
| Natural key | A key with real-world meaning (SSN, ISBN) | No | — |

### 30.2 Primary Key vs Unique Key — the canonical comparison

| | PRIMARY KEY | UNIQUE |
|---|-------------|--------|
| Uniqueness | Enforced | Enforced |
| NULLs allowed | **No** | **Yes** (multiple, per standard; SQL Server allows only one) |
| Count per table | At most one | Many |
| Semantics | *The* identifier (entity integrity) | An additional uniqueness rule |
| Auto-creates index | Yes (clustered by default in SQL Server/MySQL-InnoDB) | Yes (non-clustered) |
| Can be referenced by FK | Yes | Yes (any candidate key can) |

### 30.3 Surrogate vs Natural keys — a real engineering debate

A **natural key** uses existing meaningful data (an ISBN for a book, a country code). A **surrogate key** is a meaningless system-generated number (`SERIAL`/`IDENTITY`/`AUTO_INCREMENT`/UUID).

| | Natural key | Surrogate key |
|---|-------------|---------------|
| Meaning | Carries real-world semantics | None (opaque) |
| Stability | Can change (a person's email, a renamed code) | Never changes |
| Joins/FKs | Wider, can be composite → bigger indexes | Narrow, single-column → smaller, faster |
| Privacy | May leak PII into FK columns everywhere | No leakage |
| Simplicity | No extra column | Extra column to manage |
| Risk | If the "natural" value changes, FKs cascade pain | Need a separate UNIQUE on the natural attribute to prevent dupes |

> **The pragmatic consensus** (interpretation, not law): use a **surrogate primary key** for stability and join efficiency, *and* add a **`UNIQUE` constraint on the natural key** to preserve the real-world uniqueness rule. This gives you stable FKs without losing the business invariant. The dissent (notably from relational purists like C. J. Date) argues surrogates add a meaningless column and can mask poor modeling — a legitimate position worth acknowledging in a senior interview rather than presenting the consensus as settled.

> **UUID vs auto-increment surrogate (modern wrinkle).** Auto-increment integers are compact and index-friendly but reveal row counts and require a central sequence (a bottleneck in distributed/sharded systems, Part 8). UUIDs are globally unique without coordination (great for distributed inserts and client-generated IDs) but are larger and, if random (UUIDv4), cause index fragmentation and poor locality; time-ordered variants (UUIDv7, ULID) restore locality. This trade-off is increasingly a system-design interview topic.

---

#### Interview Questions — Keys (Full)

##### EASY — *Can a table have more than one primary key?* (≈1 min)

No — exactly one primary key per table (though it may be *composite*, spanning multiple columns). A table can have multiple `UNIQUE` constraints / candidate keys, but only one is designated primary.

##### MEDIUM — *Argue for using a surrogate key over a natural key for a `Customer` table.* (≈4 min)

Three arguments. (1) **Stability:** natural identifiers change — emails get updated, "natural" codes get reassigned — and if that value is the PK, every FK referencing it must change too, a cascading nightmare; a surrogate never changes. (2) **Join/index efficiency:** a single narrow integer (or compact UUID) key produces smaller indexes and faster joins than a wide or composite natural key copied into every child table. (3) **Privacy:** using, say, an SSN as a PK splatters PII across every referencing table and log. The counter-discipline: still add a `UNIQUE` constraint on the genuine natural key (email, customer code) so the real-world uniqueness rule isn't lost — the surrogate handles identity-for-the-machine while the unique natural key handles identity-for-humans.

##### HARD — *In SQL Server, the primary key is clustered by default. Explain what that means and one case where you'd deliberately choose a non-clustered PK.* (≈6 min)

A **clustered index** determines the *physical order* of the table's rows on disk — the table's data pages *are* the leaf level of the clustered index, sorted by the clustering key. SQL Server (and MySQL/InnoDB, which clusters on the PK) makes the PK the clustered key by default, so rows are stored in PK order and PK range scans are very fast. The deliberate-override case: if your PK is a **random UUID** but your dominant access pattern is *range queries on a different column* (say, `ORDER BY created_at` for time-series reads), clustering on the random UUID is doubly bad — random inserts fragment the table (each insert lands at a random page, causing page splits and poor write locality) *and* your hot range queries can't use the clustering order. The fix: make the PK **non-clustered** and instead create the **clustered index on `created_at`** (or a monotonically increasing key), so physical order matches your read pattern and inserts append to the end. This trades fast PK lookups (now one indirection through the non-clustered index) for fast range scans and healthy insert locality. The depth being tested: understanding that clustering is a *physical* decision (internal schema, Part 1 §9) decoupled from the *logical* primary-key choice, and that the right clustering key follows the dominant query/insert pattern, not dogma. (B+-tree mechanics behind all this are in Part 6.)

---

## 31. Integrity Constraints

Integrity constraints are the *rules that keep data meaningful*. Part 1, §16.2 introduced Codd's relational integrity rules; here we organize the full taxonomy and connect each to its SQL enforcement.

### 31.1 The taxonomy

```text
  INTEGRITY CONSTRAINTS
  ├── Domain constraints      → values come from the attribute's domain, and are atomic
  │     SQL: data types, CHECK, NOT NULL
  ├── Key constraints         → uniqueness of identifying attributes
  │     SQL: PRIMARY KEY, UNIQUE
  ├── Entity integrity        → no part of a primary key is NULL
  │     SQL: PRIMARY KEY (implies NOT NULL)
  ├── Referential integrity   → FK matches an existing key or is wholly NULL
  │     SQL: FOREIGN KEY (+ referential actions)
  └── Semantic / business     → application-specific rules ("a manager's salary ≥ their reports'")
        SQL: CHECK (single-row), TRIGGERS / ASSERTIONS (cross-row) — Part 7
```

### 31.2 Why integrity belongs in the schema, not the app (the recurring theme)

This restates Part 1's §4 with teeth: a rule enforced by the engine holds *unconditionally* — for every application, every language, every ad-hoc DBA query, every bulk load. A rule enforced only in application code holds *only* on the code paths that remember to check it, and breaks the moment a new service, a data-migration script, or a hotfix bypasses that path. Integrity constraints centralize truth at the one place all data must pass through. The cost — constraint checking adds write-time overhead and can complicate bulk loads (sometimes you disable/defer constraints during a load and re-validate after) — is real but almost always worth paying for data you care about.

### 31.3 Static vs dynamic constraints

- **Static (state) constraints** restrict valid *states*: `balance >= 0`, `gender IN (...)`. Checked on every write.
- **Dynamic (transition) constraints** restrict valid *changes between states*: "salary may only increase, never decrease," "an order can go PENDING→SHIPPED but not SHIPPED→PENDING." These can't be expressed with `CHECK` (which sees only the new value) and require **triggers** (Part 7) comparing old and new values.

---

#### Interview Questions — Integrity Constraints

##### EASY — *State the entity integrity rule.* (≈1 min)

No attribute that is part of the primary key may take a NULL value — because a NULL key component would make a tuple non-identifiable, defeating the key's purpose.

##### MEDIUM — *Give an example of a business/semantic constraint that a `CHECK` constraint cannot enforce, and say how you'd enforce it.* (≈4 min)

"An employee's salary must not exceed their manager's salary." A `CHECK` constraint operates on a *single row's* columns and (in practice) can't reference another row, so it can't compare an employee's salary to a *different* row's (the manager's). You'd enforce it with a **trigger** (Part 7) that, on `INSERT`/`UPDATE` of a salary, looks up the manager's salary and raises an error if violated — or, for transition rules ("salary may only increase"), a trigger comparing `OLD.salary` to `NEW.salary`. The standard's `ASSERTION` (a schema-level multi-row constraint) was meant for exactly this but is essentially unimplemented in real engines, so triggers are the practical tool.

##### HARD — *Bulk-loading 100M rows with all constraints enabled is painfully slow. What do you do, and what's the risk?* (≈6 min)

The standard technique is to **disable or defer integrity checking during the load and re-validate afterward**: drop/disable foreign keys, unique indexes, and check constraints (or mark them `NOT VALID`/disabled per vendor), load the data in bulk via the fast path (`COPY`, `LOAD DATA INFILE`, `bcp`), then **re-enable and validate** the constraints and rebuild the indexes in one pass. This is far faster because (a) per-row constraint checks and index maintenance dominate the cost of a naïve load, and (b) building an index once over sorted data beats incrementally maintaining it across 100M individual inserts. *Vendor specifics:* PostgreSQL — load then `ALTER TABLE ... ADD CONSTRAINT`, optionally `NOT VALID` then `VALIDATE CONSTRAINT` to avoid a long exclusive lock; Oracle — `ALTER TABLE ... DISABLE CONSTRAINT` + direct-path `INSERT /*+ APPEND */` / SQL\*Loader, then `ENABLE VALIDATE`; SQL Server — disable constraints, `BULK INSERT`, then `WITH CHECK CHECK CONSTRAINT`. **The risk** is the whole point of the question: while constraints are off, the database can accept *invalid* data (duplicate keys, orphaned FKs, out-of-range values), and the post-load `VALIDATE` will then **fail**, leaving you to find and fix the bad rows — or, worse, if you re-enable *without* validation (`ENABLE NOVALIDATE`/`NOCHECK`), the engine trusts the existing data and you've silently admitted corruption that future queries and optimizer assumptions will trip over. So the disciplined version is: stage and clean the data first, load with checks off for speed, and **always re-validate** (not merely re-enable) before declaring success. This connects load performance (Part 6) to the §31.2 principle that integrity is non-negotiable for data you care about — you may *defer* the check, but you don't get to *skip* it.

---

## Further Reading (Part 2)

**Standards & references**
- ISO/IEC 9075 (the SQL standard) — authoritative but dense; most people use vendor docs as the practical reference.
- *SQL and Relational Theory* by C. J. Date — the rigorous treatment of why SQL deviates from the relational model (NULLs, bags, ordering); pairs directly with §16/§18.
- *SQL Performance Explained* by Markus Winand (and his site use-the-index-luke.com) — the best practical resource on indexes, joins, and the pagination/keyset material in §21.5.

**Official docs (for the vendor notes throughout)**
- PostgreSQL: "SQL Commands," "Data Definition," "Functions and Operators (Conditional/Window)," "Concurrency Control" (isolation).
- MySQL: "Data Definition Statements," "SELECT Syntax," "Constraints," and the `ONLY_FULL_GROUP_BY` and `CHECK`-constraint version notes.
- Oracle: "SQL Language Reference"; "Database Concepts" (transactions, constraints).
- SQL Server (Microsoft Learn): "Transact-SQL Reference"; clustered/non-clustered index docs for §30.3.
- SQLite: "Query Language Understood by SQLite."

**Courses**
- CMU 15-445 lectures on SQL and on query execution map onto §21–§22 and the join-execution preview.
- Stanford / Jennifer Widom's SQL and relational-algebra units reinforce §17→§22 continuity.

---

### Key Takeaways from Part 2

1. **NULL and three-valued logic underlie most SQL surprises** — `= NULL` is UNKNOWN, `WHERE` keeps only TRUE, `NOT IN` breaks on NULLs, aggregates ignore NULLs (except `COUNT(*)`). Master §18.2 and half the trick questions evaporate.
2. **Logical query processing order (§21.2) is the master key** — it explains `WHERE` vs `HAVING`, why aliases work in `ORDER BY` but not `WHERE`, and why window functions can't be filtered in `WHERE`.
3. **`ON` filters matches; `WHERE` filters results** — putting a right-table predicate in `WHERE` silently turns an outer join into an inner one (§22.6). The truest single test of SQL fluency.
4. **SQL's bag semantics drive `UNION` vs `UNION ALL`, `DISTINCT`, and duplicate-count bugs** (§16.1 carried into §23) — default to `UNION ALL`, opt into deduplication deliberately.
5. **Prefer `NOT EXISTS`/anti-joins over `NOT IN` on nullable columns** (§24.3) — correctness, not just performance.
6. **Constraints belong in the schema** because the engine enforces them unconditionally; check *timing* (immediate/deferred) and referential *actions* (CASCADE/SET NULL/RESTRICT/NO ACTION) are configurable and vendor-divergent (§29).
7. **Surrogate PK + UNIQUE natural key** is the pragmatic default; clustering is a *physical* choice that should follow the dominant access pattern, not the logical PK (§30).
8. **Isolation-level names are standardized; behavior is not** (§28.2) — a trap that Part 4 will fully unpack.

---

> **End of Part 2.** Part 3 (Normalization & dependency theory — functional/multivalued/join dependencies, Armstrong's axioms, attribute-closure and candidate-key algorithms with full dry-runs, canonical cover, lossless-join and dependency-preservation tests, and 1NF→2NF→3NF→BCNF→4NF→5NF with worked decompositions) continues the section numbering from §31 without repeating anything above. Say the word and I'll build it at this depth — it's the most algorithm-heavy unit, so it will lean hard on worked numerical examples.
