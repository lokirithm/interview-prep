# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 7) — Programmability: Views, Triggers, Procedures, Functions, Cursors

> **Continues from Part 6.** Parts 1–6 covered the engine — the model, SQL, design theory, transactions, recovery, and the query processor. This part covers the **programmability layer**: the database objects that let you *store logic and abstractions inside the database itself* rather than only in application code. Section numbering continues from Part 6's §74, so Views begin at **§75**.
>
> **The single tension running through this part.** Every object here moves logic *into* the database. That buys real things — abstraction, security, integrity the engine enforces, fewer network round-trips — but it also costs real things — hidden control flow, vendor lock-in (procedural dialects are non-portable, Part 2 §18), harder testing and version control, and performance traps. So the recurring question is never "can I?" but "*should* this logic live in the database or in the application?" Each section weighs that.
>
> **Two threads from earlier parts converge here.** Views are the concrete mechanism of **logical data independence** (Part 1 §10) and fine-grained **security** (Part 1 §1.2). Materialized views and triggers are **denormalization done safely** and **integrity beyond `CHECK`** (Part 3 §41, §31). Cursors are the procedural anti-pattern that fights the **set-oriented** nature of the relational model (Part 1 §16). Watch those connections.

---

## 75. Views

### 75.1 What a view is

A **view** is a named, *virtual* table defined by a stored query. It holds **no data of its own** — it's a saved `SELECT` that is re-evaluated every time the view is referenced. Querying a view is, mechanically, querying its underlying definition.

```sql
CREATE VIEW HighEarners AS
    SELECT emp_id, name, dept_id, salary
    FROM   Employee
    WHERE  salary > 100000;

SELECT name FROM HighEarners WHERE dept_id = 10;   -- queries the view like a table
```

### 75.2 View resolution (query modification)

When you query a view, the engine performs **view resolution** (a.k.a. *view expansion* or *query modification*): it merges the view's definition into your query, producing one combined query over the *base* tables, which the optimizer (Part 6 §74) then plans as a whole.

```text
   Your query:        SELECT name FROM HighEarners WHERE dept_id = 10;
   After resolution:  SELECT name FROM Employee WHERE salary > 100000 AND dept_id = 10;
                      → the optimizer sees ONE query and can push BOTH predicates down,
                        use an index on dept_id, etc. The view adds no runtime overhead
                        beyond what the equivalent expanded query would cost.
```

### 75.3 Why views exist — three real purposes

1. **Logical data independence (Part 1 §10).** Applications query views, not base tables. When the DBA refactors the schema (splits a table, renames columns), the *view definition* is adjusted to preserve the old appearance — and applications keep working untouched. This is the §10 example made concrete.
2. **Security / least privilege (Part 1 §1.2).** A view can expose a *subset* of columns and rows. Grant `SELECT` on a `EmployeeDirectory(name, dept)` view to interns without granting access to `Employee.salary`. This is column- and row-level security implemented declaratively (and `GRANT`ed via DCL, Part 2 §27).
3. **Simplification / reuse.** Encapsulate a gnarly multi-join, aggregation, or business definition once (`ActiveCustomers`, `MonthlyRevenue`) and reference it everywhere, so the logic is defined in exactly one place.

### 75.4 Updatable vs non-updatable views

Can you `INSERT`/`UPDATE`/`DELETE` *through* a view? Only if the engine can **unambiguously translate** the modification into operations on the base table(s). A view is generally **updatable** only if it's "simple":

```text
   Updatable (usually): single base table, no DISTINCT, no GROUP BY / HAVING,
                        no aggregate functions, no set operations (UNION etc.),
                        and (for INSERT) it must include all NOT-NULL columns
                        that lack a default.
   NOT directly updatable: views with JOINs, aggregation, DISTINCT, GROUP BY —
                        because the engine can't tell which base rows a change
                        should map to (e.g., updating an AVG is meaningless;
                        a joined row's update is ambiguous across base tables).
```

For non-updatable views, you make them updatable with an **`INSTEAD OF` trigger** (§77) that defines exactly how an insert/update/delete on the view should affect the base tables.

### 75.5 `WITH CHECK OPTION`

A subtle but important clause: it ensures rows modified *through* a view still **satisfy the view's `WHERE`** afterward — preventing you from updating a row "out of" the view.

```sql
CREATE VIEW HighEarners AS
    SELECT * FROM Employee WHERE salary > 100000
    WITH CHECK OPTION;

UPDATE HighEarners SET salary = 50000 WHERE emp_id = 7;  -- REJECTED:
   -- 50000 fails the view's WHERE (salary > 100000), so the row would vanish
   -- from the view. WITH CHECK OPTION forbids that.
```
Without `WITH CHECK OPTION`, that update would succeed and the row would silently disappear from the view — usually a bug.

---

#### Interview Questions — Views

##### EASY — *Does a view store data?* (≈2 min)

No. A (regular) view stores only its defining query; it holds no data of its own and is recomputed from the base tables every time it's queried. (A *materialized* view, §76, is the exception — it physically stores the result.)

##### MEDIUM — *How does a view provide both logical data independence and security?* (≈4 min)

**Logical data independence:** applications query the view rather than base tables, so when the schema underneath changes (a table is split, columns renamed/relocated), the DBA rewrites the *view definition* to reconstruct the old shape, and the applications — which only ever named the view — keep working unchanged. The view absorbs the schema change (Part 1 §10). **Security:** a view can project only a subset of columns and filter to a subset of rows, so you grant access to the *view* instead of the underlying table — e.g., a directory view exposing `(name, department)` but not `salary`, granted to low-privilege users. This implements column- and row-level access control declaratively, without the application enforcing it. Both benefits come from the same property: the view is an *indirection layer* between users and the physical tables, which is exactly what an abstraction boundary buys.

##### HARD — *Why are views with joins or aggregation usually not updatable, and how do you make them updatable anyway?* (≈6 min)

They're not directly updatable because the engine cannot **unambiguously map** a modification on the view back to base-table operations. Consider a view joining `Order` and `Customer`: if you `UPDATE` a column in a joined row, does the change belong to the `Order` table, the `Customer` table, or both? If you `DELETE` a joined row, should it delete the order, the customer, or the relationship? There's no single correct answer — the mapping is ambiguous. Aggregation is even worse: a view of `AVG(salary) GROUP BY dept` exposes a *derived* value that doesn't correspond to any single base row, so "update the average to 60000" has no well-defined base-table action (which salaries change, and by how much?). `DISTINCT` and `UNION` similarly destroy the one-to-one row correspondence updatability requires. So the engine refuses rather than guess. To make such a view updatable, you attach an **`INSTEAD OF` trigger** (§77): instead of attempting the impossible automatic translation, the engine fires *your* code, which you write to perform whatever base-table operations the view-level modification *should* mean — you supply the disambiguation the engine couldn't infer. For example, an `INSTEAD OF INSERT` on a customer-order view could insert into `Customer` if new, then insert into `Order`. The depth signal: explaining *why* the ambiguity exists (lost row correspondence through joins/aggregation), and that `INSTEAD OF` triggers resolve it by letting the developer define the mapping the engine can't derive — connecting back to §77's trigger semantics.

---

## 76. Materialized Views

### 76.1 The fundamental difference from a view

A **materialized view** physically *stores* the precomputed result of its query as a real table on disk. Where a regular view is recomputed on every access (cheap to maintain, expensive to read for complex queries), a materialized view is the opposite: **cheap to read** (the answer is already computed) but it must be **refreshed** to stay current with the base tables.

```text
   View:               query stored → recomputed every read.  Always fresh, read-expensive.
   Materialized view:  RESULT stored → read directly.         Read-cheap, can be STALE.
```

This is precisely **denormalization done safely** (Part 3 §41): you accept controlled redundancy (a stored copy of a derived result) to speed reads, while keeping the base tables normalized and authoritative — and crucially, the *system* maintains the redundancy via refresh, rather than the application duplicating data by hand.

### 76.2 Refresh strategies (what to recompute)

```text
   COMPLETE (full) refresh:  recompute the ENTIRE materialized view from scratch.
                             Simple, always correct, but expensive on large views.
   INCREMENTAL (fast) refresh: apply only the DELTAS — the changes to base tables since
                             the last refresh — using "materialized view logs" that record
                             base-table changes. Far cheaper, but only possible for queries
                             the engine can incrementally maintain (restrictions apply).
```

### 76.3 Refresh timing (when to recompute) — the staleness/cost trade-off

```text
   ON COMMIT:   refresh synchronously whenever a base-table transaction commits.
                → always FRESH, but adds overhead to every base-table write (slower commits).
   ON DEMAND:   refresh only when explicitly asked (e.g., REFRESH MATERIALIZED VIEW).
                → cheap writes, but the view is STALE between refreshes.
   SCHEDULED:   refresh periodically (nightly, hourly).
                → bounded staleness, predictable load.
```

The choice is a **freshness-vs-cost dial**: `ON COMMIT` for data that must be current (at the cost of write throughput); scheduled/on-demand for reporting and analytics where a few minutes/hours of staleness is fine (the typical OLAP case — Part 8).

### 76.4 Query rewrite (transparent use)

A sophisticated optimizer feature: the engine can **transparently rewrite** a query written against the *base tables* to use a matching materialized view instead, if doing so is cheaper — the application doesn't even need to know the MV exists. (Oracle supports this; it's how data-warehouse aggregate tables accelerate queries automatically.)

### 76.5 Vendor reality (a real divergence)

| Engine | Materialized view support |
|--------|---------------------------|
| **Oracle** | Rich: complete *and* fast (incremental) refresh, `ON COMMIT`/`ON DEMAND`/scheduled, automatic **query rewrite** |
| **PostgreSQL** | `MATERIALIZED VIEW` exists, but **complete refresh only** (`REFRESH MATERIALIZED VIEW [CONCURRENTLY]`); no built-in incremental or automatic refresh, no automatic query rewrite |
| **SQL Server** | **Indexed views** — materialized via a clustered index, **automatically maintained synchronously** by the engine (strict restrictions), and the optimizer can use them automatically |
| **MySQL** | **No native** materialized views — emulated with a real table refreshed via triggers or scheduled events |

> **Don't assume portability.** "Materialized view" means very different things across engines — Oracle's incremental + rewrite, PostgreSQL's manual full refresh, SQL Server's auto-maintained indexed views. This is a classic interview/portability trap.

---

#### Interview Questions — Materialized Views

##### EASY — *What's the core difference between a view and a materialized view?* (≈2 min)

A regular view stores only its query and recomputes the result on every access (always fresh, but read-expensive for complex definitions). A materialized view stores the *computed result* physically, so reads are fast, but it can become **stale** and must be **refreshed** to reflect base-table changes.

##### MEDIUM — *When would you use a materialized view, and what trade-off are you accepting?* (≈4 min)

Use one when an expensive query — a heavy multi-table join or an aggregation over millions of rows — is read **frequently** but its underlying data changes **infrequently** (or some staleness is acceptable), typically reporting/dashboard/analytics workloads. You precompute the result once and serve many fast reads from it. The trade-off you accept is **staleness + storage + refresh cost**: the stored result lags the base tables until refreshed (so it may be slightly out of date), it consumes disk space, and refreshing — whether full or incremental, on-commit or scheduled — costs work. You're trading *write-time freshness* for *read-time speed*. This is "denormalization done safely" (Part 3 §41): the redundancy is system-maintained and the base tables remain the authoritative, normalized source — far safer than the application duplicating data by hand. The key tuning decision is the refresh *timing* (on-commit for freshness vs. scheduled for cheap writes), set by how stale the consumers can tolerate.

##### HARD — *Compare complete vs incremental refresh, and explain why incremental refresh isn't always available.* (≈6 min)

**Complete (full) refresh** discards the stored result and recomputes the entire materialized view from the base tables — simple and always correct, but its cost is proportional to the *whole* view, so refreshing a billion-row aggregate is expensive even if only one base row changed. **Incremental (fast) refresh** instead computes only the *effect of the changes* since the last refresh: the engine records base-table modifications in **materialized-view logs** (delta records), and at refresh time it applies just those deltas to the stored result — cost proportional to the *change volume*, not the view size, which is dramatically cheaper for large, slowly-changing views. The reason incremental refresh **isn't always available** is that it requires the engine to be able to *algebraically determine* how a given base-table change propagates to the view's result — and this is only tractable for certain query shapes. For example, an incremental `SUM` is easy (add the delta of inserted rows, subtract deleted rows); but `MAX`/`MIN` are problematic on deletes (if you delete the current maximum, you must rescan to find the new one — there's no local delta), `DISTINCT` and many subqueries are hard to maintain incrementally, and arbitrary joins or non-aggregatable expressions may have no efficient delta rule at all. So engines impose **restrictions** on which queries qualify for fast refresh (Oracle's fast-refresh requirements are famously specific: presence of certain aggregates, `ROWID`s or keys in the log, no unsupported constructs). When a view's definition falls outside those bounds, the engine can only offer complete refresh. The deeper principle is **incremental view maintenance** — a whole research area about computing `Δview` from `Δbase` — and the practical takeaway is that *aggregation and join shape determine refresh efficiency*, which is itself a reason to design materialized views around simple, maintainable aggregates. The depth signal: explaining that incremental refresh = delta propagation, that it requires a computable delta rule (easy for SUM/COUNT, hard/impossible for MAX-on-delete/DISTINCT/complex joins), and that engine restrictions follow directly from which deltas are computable.

---

## 77. Triggers

### 77.1 What a trigger is

A **trigger** is procedural code the database **automatically executes** in response to a DML event (`INSERT`, `UPDATE`, `DELETE`) on a table — without any explicit call. It's "event-condition-action": *when* this event occurs, *if* this condition holds, *do* this action.

### 77.2 The three dimensions of trigger semantics

```text
   TIMING:        BEFORE      — fires before the change; can validate or MODIFY the new row
                  AFTER       — fires after the change; for auditing, cascading actions
                  INSTEAD OF  — replaces the operation entirely (used on VIEWS, §75.4)

   GRANULARITY:   ROW-level (FOR EACH ROW)  — fires ONCE PER affected row
                  STATEMENT-level           — fires ONCE per statement, regardless of row count

   EVENT:         INSERT / UPDATE / DELETE  (and in some engines: DDL, login, etc.)
```

### 77.3 `OLD` and `NEW` — the transition values

Inside a trigger you reference the row's before- and after-images:
- **`NEW`** — the new row values (available for `INSERT` and `UPDATE`).
- **`OLD`** — the old row values (available for `UPDATE` and `DELETE`).

```sql
-- Enforce a TRANSITION constraint a CHECK cannot (Part 3 §31): salary may only increase.
CREATE TRIGGER no_pay_cut
BEFORE UPDATE OF salary ON Employee
FOR EACH ROW
WHEN (NEW.salary < OLD.salary)          -- the condition
BEGIN
    RAISE EXCEPTION 'salary may not decrease (% → %)', OLD.salary, NEW.salary;
END;
```
This is exactly the §31 example: a `CHECK` constraint sees only the *new* value, so it cannot express "the new value must exceed the old one." A trigger, having both `OLD` and `NEW`, can.

### 77.4 What triggers are good for

- **Complex / cross-row integrity** that `CHECK` can't express (transition rules like the above; cross-table invariants like "a manager's salary ≥ each report's" — Part 3 §31).
- **Auditing / logging** — automatically record every change to a sensitive table in an audit log (an `AFTER` trigger).
- **Maintaining derived/denormalized data** — keep a summary column or an emulated materialized view (§76) in sync (e.g., update `Account.total_orders` whenever an order is inserted).
- **Cascading actions** beyond what foreign-key referential actions cover.

### 77.5 The dangers — why triggers are controversial

```text
   HIDDEN CONTROL FLOW: a simple INSERT silently fires code an app developer can't see in
                        the SQL — surprising behavior, hard to debug ("why did this row change?").
   PERFORMANCE:         row-level triggers fire once PER ROW; a bulk update of a million rows
                        runs the trigger a million times.
   CASCADING / RECURSION: a trigger that modifies a table can fire ANOTHER trigger (or itself)
                        → cascades, possibly infinite loops. Engines impose recursion limits/flags.
   ORDERING:            when multiple triggers fire on the same event, the firing ORDER is
                        vendor-defined (some let you specify it; relying on implicit order is fragile).
```

### 77.6 Vendor divergences (notably the Oracle "mutating table" trap)

| Engine | Trigger characteristics |
|--------|--------------------------|
| **PostgreSQL** | BEFORE/AFTER/INSTEAD OF; row & statement level; transition tables (`REFERENCING ... TABLE`) since v10; trigger body in PL/pgSQL or other languages |
| **Oracle** | Rich; **mutating-table error** — a row-level trigger may *not* query/modify the very table it fires on; solved with **compound triggers** or statement-level logic |
| **SQL Server** | `AFTER`/`INSTEAD OF`; **statement-level by default**, exposing `inserted`/`deleted` pseudo-tables (no native row-level `FOR EACH ROW`) |
| **MySQL** | BEFORE/AFTER, **row-level only**, historically one trigger per timing/event; no statement-level triggers |

> **The mutating-table trap (Oracle).** A `FOR EACH ROW` trigger on `Employee` that tries to `SELECT ... FROM Employee` raises `ORA-04091: table is mutating` — because the table is mid-modification and its state is inconsistent, so the trigger can't reliably read it. The fix is a **compound trigger** (collect rows in a row-level section, act in a statement-level section) — a classic Oracle interview gotcha.

---

#### Interview Questions — Triggers

##### EASY — *What is the difference between a `BEFORE` and an `AFTER` trigger?* (≈2 min)

A `BEFORE` trigger fires before the row change is applied, so it can validate or even modify the incoming (`NEW`) values before they're written. An `AFTER` trigger fires once the change is already done, so it's used for actions that depend on the committed change — auditing, logging, or cascading updates to other tables. (`INSTEAD OF` is a third kind that replaces the operation, used to make views updatable.)

##### MEDIUM — *Give an integrity rule a trigger can enforce but a `CHECK` constraint cannot, and explain why.* (≈4 min)

A **transition constraint** like "an employee's salary may only increase, never decrease." A `CHECK` constraint evaluates a predicate over a *single row's current column values* — it sees only the `NEW` salary and has no access to the *previous* value, so it literally cannot express a rule comparing new-to-old. A trigger can, because inside a trigger both `OLD` (pre-update) and `NEW` (post-update) row images are available, so the condition `NEW.salary < OLD.salary` is checkable and the trigger raises an error if violated. The same applies to **cross-row/cross-table** rules ("a manager's salary ≥ each direct report's") — a `CHECK` can't query other rows, but a trigger can. The standard's `ASSERTION` was meant for cross-row constraints but is essentially unimplemented (Part 3 §31), so triggers are the practical tool for any integrity rule beyond a single row's own current values.

##### HARD — *What is the mutating-table problem, and more generally, why are triggers considered risky despite being powerful?* (≈6 min)

The **mutating-table problem** (Oracle-specific in name, but conceptually general) is that a *row-level* trigger fires *while the triggering statement is still in the middle of modifying the table*, so the table is in an inconsistent, half-updated state; if the trigger tries to query or modify that same table, it would see an undefined/ partial state, so Oracle forbids it with `ORA-04091: table ... is mutating`. The fix is a **compound trigger** (or statement-level logic): collect the needed information during the per-row phase into a collection, then perform the table-wide query/action in an `AFTER STATEMENT` phase when the table is consistent again. More **generally**, triggers are risky for several reasons that all stem from their defining feature — *invisible, automatic execution*: (1) **Hidden control flow** — a developer issuing a plain `INSERT` may have no idea that triggers are silently firing, modifying other tables, raising errors, or rewriting the row; debugging "why did this value change / why did my insert fail?" becomes a hunt through trigger definitions not visible in the application code, violating the principle of least surprise. (2) **Performance** — row-level triggers execute *once per affected row*, so a bulk operation on a million rows runs the trigger body a million times, often turning a fast set-based statement into a slow row-by-row one (the same anti-pattern as cursors, §80). (3) **Cascading and recursion** — a trigger that writes to a table can fire *another* table's triggers, which fire more, potentially forming long chains or infinite loops; engines impose recursion-depth limits, but reasoning about the full cascade is hard. (4) **Non-deterministic ordering** — when multiple triggers attach to the same event, the firing order is often engine-defined, so logic that depends on order is fragile and non-portable. (5) **Testing and maintainability** — trigger logic is harder to unit-test and version-control than application code, and it scatters business rules between the app and the database. The balanced view: triggers are the *right* tool for engine-enforced integrity and reliable auditing that must hold regardless of which client writes the data (the §31 argument that integrity belongs in the database), but they should be used *sparingly and visibly*, with awareness of per-row cost and cascade behavior — not as a general place to stash business logic. The depth signal: explaining the mutating-table cause (mid-statement inconsistency), and tying the broader risk to the *invisibility* of automatic execution plus per-row performance and cascade/ordering hazards.

---

## 78. Stored Procedures

### 78.1 What and why

A **stored procedure** is a named, precompiled collection of SQL and procedural statements stored *inside* the database and invoked explicitly with `CALL`. Unlike a trigger (automatic), a procedure runs only when called.

```sql
CREATE PROCEDURE transfer(IN from_id INT, IN to_id INT, IN amount NUMERIC)
BEGIN
    START TRANSACTION;
        UPDATE Account SET balance = balance - amount WHERE id = from_id;
        UPDATE Account SET balance = balance + amount WHERE id = to_id;
    COMMIT;
END;

CALL transfer(1, 2, 500);     -- one round-trip executes the whole logic
```

Parameters come in three modes: **`IN`** (input only), **`OUT`** (returns a value to the caller), **`INOUT`** (both).

### 78.2 The benefits

```text
   • FEWER NETWORK ROUND-TRIPS: one CALL executes many statements server-side,
     instead of the app sending each statement and awaiting each result. Big win for
     chatty multi-statement logic over a network.
   • ENCAPSULATION & REUSE: business logic defined once, callable from many apps/languages.
   • SECURITY: GRANT EXECUTE on the procedure WITHOUT granting direct table access —
     callers run the logic but can't touch the tables directly (Part 2 §27, least privilege).
   • PERFORMANCE: the plan can be parsed/compiled/cached once and reused across calls.
```

### 78.3 The costs

```text
   • VENDOR LOCK-IN: procedural dialects (PL/SQL, T-SQL, PL/pgSQL) are NON-portable
     (Part 2 §18) — moving vendors means rewriting all procedures.
   • SPLIT LOGIC / MAINTAINABILITY: business rules live partly in the app, partly in the DB —
     harder to find, test, and reason about; weaker tooling for version control and debugging.
   • SCALABILITY: heavy logic on the DB server competes for the database's (hard-to-scale)
     CPU; application servers scale out more easily than the database does.
```

---

#### Interview Questions — Stored Procedures

##### EASY — *How does a stored procedure differ from a trigger?* (≈2 min)

A stored procedure runs only when **explicitly called** (`CALL`), whereas a trigger runs **automatically** in response to a data-modification event. Procedures are invoked logic; triggers are reactive logic. Procedures also take explicit parameters and can return values via `OUT` parameters.

##### MEDIUM — *Give two strong reasons to use a stored procedure and two reasons to avoid one.* (≈4 min)

**For:** (1) **Reduced network round-trips** — a single `CALL` executes a whole multi-statement operation on the server, rather than the application shipping each statement across the network and waiting on each, which is a major latency win for chatty logic. (2) **Security via least privilege** — you can `GRANT EXECUTE` on the procedure without granting any direct table access, so callers can perform the intended operation but can't read or modify the tables arbitrarily (plus encapsulation/reuse and cached plans). **Against:** (1) **Vendor lock-in** — procedural languages (PL/SQL, T-SQL, PL/pgSQL) are non-portable, so logic in procedures ties you to one database and must be rewritten to migrate. (2) **Split, hard-to-maintain logic** — business rules end up scattered between application code and the database, with weaker testing, debugging, and version-control tooling, and the database server's CPU (which scales out poorly compared to stateless app servers) becomes a contention point. The judgment call is whether the round-trip/security benefits outweigh the portability and maintainability costs for the specific logic.

---

## 79. Functions

### 79.1 Functions vs procedures — the precise distinctions

A **function** returns a value and can be used *inside* SQL expressions; a procedure performs actions and is invoked standalone. The differences are exact and frequently tested:

| | **Function** | **Procedure** |
|---|--------------|---------------|
| Returns a value | **Must** return one | Optional (uses `OUT` params if any) |
| Usable in SQL expressions | **Yes** (`SELECT f(x)`, `WHERE f(x) > 0`) | **No** (invoked via `CALL`) |
| Side effects (DML) | Traditionally **should not** modify data | **Yes** — can `INSERT`/`UPDATE`/`DELETE` |
| Transaction control | Usually **cannot** `COMMIT`/`ROLLBACK` | **Can** manage transactions |
| Typical use | Compute and return a value within a query | Perform a multi-step operation |

```sql
CREATE FUNCTION annual_salary(monthly NUMERIC) RETURNS NUMERIC
   DETERMINISTIC
   RETURN monthly * 12;

SELECT name, annual_salary(salary) AS yearly FROM Employee;   -- used IN a query
```

### 79.2 Why functions used in queries must be side-effect-free

If a function appears in a `SELECT`/`WHERE`, the optimizer may call it **any number of times, in any order**, on any subset of rows (depending on the plan it chooses). If the function had side effects (e.g., wrote to a table), those side effects would happen an unpredictable number of times — a correctness disaster. So **functions used inside queries must be pure** (deterministic, no DML), which is *why* the side-effect restriction exists — it's what lets the optimizer treat the function as a mathematical value it can freely reorder and cache.

### 79.3 Determinism

A **deterministic** function returns the same output for the same input every time (`annual_salary(5000)` is always `60000`). A **non-deterministic** one doesn't (`NOW()`, `RANDOM()`). Determinism matters because:
- Only deterministic functions can be used in **indexes on computed expressions** and in some **materialized-view** definitions (the engine must trust the value won't change between computations).
- Replication and query caching rely on deterministic results.

### 79.4 Scalar vs table-valued; the per-row performance trap

- **Scalar functions** return one value; **table-valued functions (TVFs)** return a result set you can `FROM`-join like a table.
- **The trap:** a scalar function called **per row** in a large query can be devastatingly slow — it's invoked once per row, often with its own internal query, defeating the engine's set-based optimization (the same **row-by-row** anti-pattern as triggers and cursors). SQL Server 2019 added *scalar UDF inlining* specifically to mitigate this; in general, prefer expressing logic set-based (in the query) over wrapping it in a per-row scalar function.

---

#### Interview Questions — Functions

##### EASY — *Name two differences between a function and a stored procedure.* (≈2 min)

A function must return a value and can be used inside SQL expressions (`SELECT f(x)`, `WHERE f(x) > 0`); a procedure need not return a value and is invoked standalone via `CALL`, not inside expressions. Also, procedures can modify data and manage transactions, whereas functions used in queries should be side-effect-free.

##### HARD — *Why must a function used in a `WHERE` clause be side-effect-free and ideally deterministic?* (≈6 min)

Because the query optimizer treats a function call in a query as a *value to be computed*, and it reserves the right to compute it **however and whenever is cheapest** — which means it may invoke the function a different number of times than you'd naïvely expect, in a different order, or skip it entirely for some rows. For instance, the optimizer might evaluate a `WHERE f(x) > 0` predicate on every row of a scan, or only on rows surviving an earlier filter, or reorder it relative to other predicates, or short-circuit it; with row reordering, caching of repeated inputs, and parallel execution, the *count and order* of calls is genuinely unpredictable and plan-dependent. **Side-effect-freeness:** if the function modified data (inserted a log row, incremented a counter), those side effects would then occur an *unpredictable, plan-dependent number of times and order* — so the same logical query could produce different side effects on different runs or after a plan change, which is a correctness catastrophe. Forbidding side effects is precisely what lets the optimizer treat the function as a *pure mathematical value* it can freely reorder, cache, parallelize, or elide. **Determinism** strengthens this: a deterministic function (same input → same output) can be safely *memoized* (computed once per distinct input and reused), used in *indexes on computed columns* (the engine can store the precomputed result, trusting it won't change), and relied upon for *replication* (a replica recomputing the function gets the same answer as the primary) — none of which is safe for a non-deterministic function like `NOW()` or `RANDOM()`, whose value differs per call. So the requirements aren't arbitrary rules: side-effect-freeness is what makes the function *safe* to call an arbitrary number of times, and determinism is what makes it *cacheable/indexable/replicable*. The deeper connection: this is the same reason the relational model favors *declarative, referentially-transparent* expressions (Part 1 §17) — purity is what gives the optimizer freedom to rewrite, and a function with hidden side effects is an opaque box the optimizer must (but here, can't safely) reason about. The depth signal: explaining that the optimizer's freedom to call the function any number of times in any order is what *necessitates* purity, and that determinism additionally unlocks memoization, indexing, and replication.

---

## 80. Cursors

### 80.1 What a cursor is

A **cursor** is a control structure that lets a program traverse a query's result set **one row at a time**, applying procedural logic per row — bridging the *set-oriented* world of SQL and the *row-at-a-time* world of procedural programming.

```sql
-- Explicit cursor lifecycle (conceptual; syntax varies by dialect)
DECLARE c CURSOR FOR SELECT emp_id, salary FROM Employee WHERE dept_id = 10;
OPEN c;
LOOP
    FETCH c INTO v_id, v_salary;        -- get the next row
    EXIT WHEN NOT FOUND;
    -- ... per-row procedural logic here ...
END LOOP;
CLOSE c;
```

### 80.2 Implicit vs explicit; cursor properties

- **Implicit cursor** — the engine's internal cursor for an ordinary single statement (you don't declare it).
- **Explicit cursor** — declared by the programmer for row-by-row processing (above).
- **Properties** (vendor-dependent): **forward-only** vs **scrollable** (can move backward / jump); **sensitive** (sees other transactions' committed changes as it scans) vs **insensitive/static** (works off a stable snapshot).

### 80.3 The central lesson: cursors are usually the wrong tool

```text
   ROW-BY-ROW (cursor) vs SET-BASED (plain SQL):
   • A cursor processes one row per FETCH, with per-fetch overhead and procedural logic
     that the optimizer CANNOT optimize as a whole.
   • A single set-based statement lets the engine plan the entire operation — using indexes,
     parallelism, bulk I/O, and the join/sort algorithms of Part 6.
   → For the same task, set-based SQL is typically ORDERS OF MAGNITUDE faster.
   This anti-pattern is so common it has a nickname: RBAR — "Row By Agonizing Row."
```

```sql
-- BAD: cursor loop giving every dept-10 employee a 10% raise, row by row
-- (declare/open/fetch-loop/update-one/close)  → millions of round-the-loop iterations

-- GOOD: one set-based statement — the engine does it in bulk
UPDATE Employee SET salary = salary * 1.10 WHERE dept_id = 10;
```

### 80.4 When a cursor is actually justified

Cursors earn their place only when the logic is *inherently* sequential and *cannot* be expressed set-based: calling a per-row stored procedure that has complex side effects, processing rows in a strict order with state carried between rows that SQL can't express, or deliberately batching huge operations into chunks to limit lock duration and log growth (a controlled, pragmatic use). Otherwise: **think in sets, not loops** — which is the relational model's founding philosophy (Part 1 §16, §17).

---

#### Interview Questions — Cursors

##### EASY — *What is a cursor used for?* (≈2 min)

A cursor lets a program step through a query's result set one row at a time, applying procedural logic to each row — it bridges SQL's set-oriented results and a procedural program's row-at-a-time processing. The lifecycle is declare → open → fetch (in a loop) → close.

##### MEDIUM — *Why are cursors generally discouraged, and what should you use instead?* (≈4 min)

Because they force **row-by-row** processing ("RBAR" — row by agonizing row), which fights the engine's strengths. Each `FETCH` and per-row operation carries overhead, and — critically — the optimizer can't plan the operation *as a whole*: it can't apply set-based bulk I/O, indexes across the whole operation, parallelism, or the efficient join/sort algorithms of Part 6, because the logic is hidden inside a procedural loop. The result is typically *orders of magnitude* slower than the equivalent set-based statement. Instead, you should express the operation **set-based** — a single `UPDATE`/`INSERT`/`DELETE`/`SELECT` (often with joins, `CASE`, window functions, or a CTE) that tells the engine *what* you want and lets it figure out the efficient *how*. A cursor loop applying a 10% raise to a million rows should just be one `UPDATE ... WHERE`. This reflects the relational model's founding idea (Part 1 §16–§17): think in sets, not loops. Cursors are justified only when the logic is inherently sequential and genuinely inexpressible set-based (per-row procedure calls with side effects, ordered state-carrying logic, or deliberate batching to bound lock/log size).

---

## Further Reading (Part 7)

**Textbooks**
- Silberschatz, Korth & Sudarshan, *Database System Concepts* — the chapters on "Intermediate/Advanced SQL" cover views, materialized views, triggers, functions, and procedures with standard syntax.
- Elmasri & Navathe — clear treatment of views, view updatability rules, and active databases (triggers).

**Practical & vendor**
- PostgreSQL docs: "Materialized Views," "Triggers," "Server Programming (PL/pgSQL)," "Rules vs Triggers."
- Oracle docs: "Triggers" (incl. compound triggers and the mutating-table restriction), "Materialized Views" (fast refresh, query rewrite), "PL/SQL."
- SQL Server (Microsoft Learn): "Indexed Views," "DML Triggers," "User-Defined Functions" (and the scalar-UDF-inlining feature in SQL Server 2019).
- Joe Celko, *SQL for Smarties* — the definitive argument for set-based thinking over cursors (the RBAR critique).

---

### Key Takeaways from Part 7

1. **A view is a stored query, recomputed on access** (view resolution merges it into your query). It delivers logical data independence and column/row security — the abstraction-boundary payoff (§75).
2. **Views with joins/aggregation aren't directly updatable** (lost row correspondence); make them updatable with `INSTEAD OF` triggers. `WITH CHECK OPTION` stops updates that push rows out of the view (§75).
3. **A materialized view stores the result** — fast reads, but stale and needing refresh. It's denormalization done safely; tune the freshness-vs-cost dial via refresh *strategy* (complete/incremental) and *timing* (on-commit/scheduled) (§76).
4. **Incremental refresh needs a computable delta rule** — easy for `SUM`/`COUNT`, hard/impossible for `MAX`-on-delete/`DISTINCT`/complex joins — which is why engines restrict it (§76).
5. **Triggers are automatic event-driven code** (BEFORE/AFTER/INSTEAD OF; row/statement; OLD/NEW). They enforce integrity `CHECK` can't (transition and cross-row rules) but risk hidden control flow, per-row cost, cascades, and ordering surprises (§77).
6. **Stored procedures encapsulate logic server-side** — fewer round-trips, security via `EXECUTE`-only, cached plans — at the cost of vendor lock-in and split, harder-to-maintain logic (§78).
7. **Functions return values usable in SQL and must be side-effect-free (ideally deterministic)** — purity is what lets the optimizer call them freely; determinism unlocks memoization, indexing, and replication (§79).
8. **Cursors process row-by-row (RBAR) and are usually orders of magnitude slower than set-based SQL** — think in sets, not loops; reserve cursors for genuinely sequential logic (§80).

---

> **End of Part 7.** Part 8 (Beyond the Relational Core — NoSQL families, the CAP theorem and BASE, distributed and parallel databases, replication, sharding/partitioning, data warehousing and OLTP-vs-OLAP, NewSQL, in-memory/graph/time-series/vector databases, and modern trends) continues the numbering from §80 and is the big "modern systems" unit. Several of its topics (vector databases, NewSQL, cloud) are fast-moving, so I'll flag where current information should be verified. Say the word and I'll build it at this depth.
