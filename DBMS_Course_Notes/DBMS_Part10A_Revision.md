# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 10A) — Revision: Tricky-Questions Bank, Cheat Sheets, Glossary, Mnemonics

> **Continues from Part 9 and concludes the technical arc.** Throughout Parts 1–9, traps and edge cases were *deferred* to "the final tricky-questions bank" — this is it. Section numbering continues from Part 9's §102, so the tricky bank is **§103**. Part 10B (next) delivers the four big question sets (100 interview / 50 viva / 50 SQL / 50 one-liner).
>
> **How to use this part.** The tricky bank (§103) is organized by *category* (as the syllabus requested) and each item states the **trap** (the answer most people give) before the **correct answer** — because knowing the trap is what inoculates you against it. The cheat sheets (§104) compress the whole course into reference tables. Read §103 the night before an interview; keep §104 open during practice.

---

## 103. The Tricky-Questions Bank

> Every entry: the question, the **Trap** (the seductive wrong answer), and the **Answer**. Cross-references point back to the full treatment.

### 103.1 SQL Traps

**T1. What does `SELECT COUNT(*) FROM t` return if `t` is empty? And `SELECT COUNT(salary) FROM t`? And `SELECT SUM(salary) FROM t`?**
- *Trap:* "All return 0."
- *Answer:* `COUNT(*)` and `COUNT(salary)` return **0**, but `SUM(salary)` returns **NULL** (not 0) — aggregates over an empty set return NULL *except* `COUNT`, which returns 0. This bites in `WHERE total > (SELECT SUM(...) ...)` when the subquery is empty. (Part 2 §18.2)

**T2. `DELETE FROM t` vs `TRUNCATE TABLE t` — both empty the table, so they're equivalent?**
- *Trap:* "Yes, just pick the faster one."
- *Answer:* No. `TRUNCATE` resets identity/auto-increment counters, doesn't fire `DELETE` triggers, is minimally logged, and — critically — its **rollback behavior is vendor-specific** (transactional in PostgreSQL, implicit-commit/non-rollback in Oracle and MySQL). `DELETE` is row-by-row, fires triggers, is fully logged, and is always rollback-able. (Part 2 §19.4)

**T3. `WHERE salary * 12 AS annual ... WHERE annual > 100000` — why does this error?**
- *Trap:* "The alias should work, it's defined right there."
- *Answer:* `WHERE` is evaluated *before* `SELECT` (logical query processing order, Part 2 §21.2), so the alias `annual` doesn't exist yet. Repeat the expression in `WHERE`, or use the alias in `ORDER BY` (which runs *after* `SELECT`). (Part 2 §21.2)

**T4. `UNION` vs `UNION ALL` — does it matter if I'm sure there are no duplicates?**
- *Trap:* "No, same result, use whichever."
- *Answer:* Same *result*, but `UNION` still pays for a **deduplication pass** (sort/hash) on every execution even when there are no duplicates to remove. `UNION ALL` skips it and is faster. Default to `UNION ALL` when you know the inputs are disjoint. (Part 2 §23.1)

**T5. Can a window function go in the `WHERE` clause? e.g., `WHERE ROW_NUMBER() OVER(...) <= 3`?**
- *Trap:* "Yes, to get top-3."
- *Answer:* No — window functions are computed in the `SELECT`/output phase (step 6), *after* `WHERE` (step 3). Wrap it in a subquery/CTE and filter the outer query: `WITH r AS (SELECT *, ROW_NUMBER() OVER(...) rn FROM t) SELECT * FROM r WHERE rn <= 3`. (Part 6 §26 / Part 2 §21)

### 103.2 NULL Behavior

**N1. `SELECT * FROM t WHERE col NOT IN (1, 2, NULL)` — why might this return zero rows?**
- *Trap:* "It returns rows where col isn't 1, 2, or NULL."
- *Answer:* It returns **nothing**. `NOT IN (..., NULL)` expands to `col <> 1 AND col <> 2 AND col <> NULL`; the last term is `UNKNOWN`, so the whole `AND` is at best `UNKNOWN`, and `WHERE` keeps only `TRUE` rows. *The single most consequential NULL trap.* Use `NOT EXISTS` or filter NULLs from the subquery. (Part 2 §18.2, §24.3)

**N2. Does `WHERE col = NULL` find rows where col is null?**
- *Trap:* "Yes."
- *Answer:* No — it returns *nothing*, always. `= NULL` evaluates to `UNKNOWN`. Use `IS NULL`. (Part 2 §18.2)

**N3. Over `{1000, NULL, 3000}`, what is `AVG(x)`?**
- *Trap:* "≈1333 (treats NULL as 0)."
- *Answer:* **2000** — aggregates *ignore* NULLs, so `AVG` = (1000+3000)/2, dividing by the count of *non-null* values. NULL is not zero. (Part 2 §18.2)

**N4. `NULL = NULL` — true or false?**
- *Trap:* "True (a thing equals itself)."
- *Answer:* **UNKNOWN** — two unknowns can't be asserted equal. This is why `UNIQUE` columns can hold multiple NULLs (per the standard; SQL Server allows only one). (Part 2 §16.3, §18.2)

**N5. `SELECT COUNT(col) FROM t` where col has 3 values and 2 NULLs (5 rows) — result?**
- *Trap:* "5."
- *Answer:* **3** — `COUNT(col)` counts non-NULL values; only `COUNT(*)` counts all rows (5). (Part 2 §18.2)

### 103.3 JOIN Puzzles

**J1. A `LEFT JOIN` query worked, then I added `WHERE right_table.col = 'X'` and the preserved (unmatched) rows vanished. Why?**
- *Trap:* "The WHERE just filters, the LEFT JOIN should still preserve rows."
- *Answer:* A `WHERE` predicate on the *right* table's column converts the outer join into an **inner join**: for unmatched left rows, `right.col` is NULL, and `NULL = 'X'` is UNKNOWN, so `WHERE` discards them. Put the condition in the **`ON`** clause (evaluated *during* the join, before NULL-padding) to keep the outer-join semantics. (Part 2 §22.6)

**J2. How many rows does `A CROSS JOIN B` produce if A has 100 rows and B has 0?**
- *Trap:* "100."
- *Answer:* **0** — Cartesian product is `|A| × |B| = 100 × 0 = 0`. An empty input annihilates the result. (Part 2 §22)

**J3. Find rows in A with no match in B — `NOT IN` or `LEFT JOIN ... IS NULL`?**
- *Trap:* "`NOT IN` is cleanest."
- *Answer:* Prefer `LEFT JOIN B ... WHERE B.key IS NULL` or `NOT EXISTS` — both are NULL-safe. `NOT IN` silently breaks if B's key column contains any NULL (T/N1 trap). (Part 2 §22.4, §24.3)

**J4. Does `INNER JOIN` ever return MORE rows than either input table?**
- *Trap:* "No, joins filter, so it's ≤ the smaller table."
- *Answer:* **Yes** — if the join key isn't unique on the matched side, a row can match many rows (one-to-many or many-to-many), producing *more* rows than either input. This silent **row multiplication** inflates `SUM`/`COUNT` aggregates — a classic data bug. (Part 1 §16.1, Part 2 §22)

### 103.4 Transaction Anomalies

**X1. Is a serializable schedule automatically recoverable?**
- *Trap:* "Yes — serializable means correct."
- *Answer:* **No** — serializability (isolation) and recoverability (failure-safety) are *independent* axes. A schedule can be serializable yet non-recoverable (e.g., T2 reads T1's write and commits before T1 aborts). A correct system needs *both*. (Part 4 §47)

**X2. Two transactions each read a shared set and update *different* rows; both commit on snapshot isolation; an invariant is violated. What anomaly, and why didn't SI prevent it?**
- *Trap:* "Snapshot isolation prevents anomalies, so this can't happen."
- *Answer:* **Write skew.** SI's first-committer-wins only detects *write-write* conflicts on the *same* item; here the two write *different* items, so there's no conflict to catch. SI prevents dirty/non-repeatable reads and many phantoms but **not write skew**. True serializability (SSI) is needed. (Part 4 §45.3, §52)

**X3. Does Two-Phase Locking (2PL) prevent deadlocks?**
- *Trap:* "Yes, 2PL is the locking protocol, so it's safe."
- *Answer:* **No.** 2PL guarantees conflict *serializability*, not deadlock-freedom — two transactions can each hold a lock the other needs. Deadlocks are handled separately (detection via wait-for graph, or prevention via wait-die/wound-wait). (Part 4 §50.3)

**X4. A schedule is view-serializable but its precedence graph has a cycle. Contradiction?**
- *Trap:* "A cycle means not serializable, so it can't be view-serializable."
- *Answer:* No contradiction — the **precedence graph tests *conflict* serializability**, which is *stricter* than view serializability. Schedules with **blind writes** can be view-serializable despite a conflict cycle. (Part 4 §46.5)

### 103.5 Isolation-Level Tricks

**I1. Oracle's `SERIALIZABLE` isolation — is it truly serializable?**
- *Trap:* "Yes, the name says so."
- *Answer:* **No** — Oracle's `SERIALIZABLE` is actually *snapshot isolation*, which permits **write skew**. It is not equivalent to the textbook serializable. (PostgreSQL's `SERIALIZABLE` uses SSI and *is* genuinely serializable.) (Part 4 §54)

**I2. Two databases both set to `REPEATABLE READ` behave differently on phantoms. Bug?**
- *Trap:* "One of them is broken."
- *Answer:* No — isolation-level *names* specify a minimum (which anomalies are forbidden), not an implementation. PostgreSQL's RR (snapshot) and MySQL's RR (next-key locks) both exceed the ANSI minimum, in different ways. Reason from the engine's mechanism, never the name. (Part 4 §54)

**I3. Which anomaly does READ COMMITTED still allow?**
- *Trap:* "None — it's 'committed', so it's consistent."
- *Answer:* **Non-repeatable reads and phantoms.** READ COMMITTED only prevents *dirty* reads (reading uncommitted data); re-reading a row can still yield a different committed value. (Part 4 §54)

### 103.6 Indexing Misconceptions

**IX1. Adding an index always speeds up a query?**
- *Trap:* "Yes, indexes make things faster."
- *Answer:* No. (a) An index slows *writes* (must be maintained). (b) For *low-selectivity* queries (many matching rows), a secondary index causes many *random* I/Os and the optimizer correctly prefers a *sequential full scan*. (c) The index must match the query (leading-column rule for composite indexes). (Part 6 §65.2, §71)

**IX2. A B+ tree index makes every lookup O(1)?**
- *Trap:* "Like a hash, yes."
- *Answer:* No — B+ tree lookup is **O(log N)** (tree height, typically 3–4 disk accesses). *Hash* indexes give ~O(1) for equality but **can't do ranges**; B+ trees give O(log N) plus excellent range scans. (Part 6 §64, §67)

**IX3. A composite index on `(a, b)` helps a query filtering only on `b`?**
- *Trap:* "Yes, b is in the index."
- *Answer:* Generally **no** — a B+ tree composite index is ordered by `a` first, so it can't efficiently seek by `b` alone (the *leftmost-prefix* rule). It helps queries on `a`, or `a AND b`, but not `b` alone. (Part 6 §65)

**IX4. In MySQL/InnoDB, a tiny change to the primary key only affects the PK index?**
- *Trap:* "Yes, just the one index."
- *Answer:* No — InnoDB clusters the table on the PK and **every secondary index stores the PK value**, so a large PK bloats *all* secondary indexes and makes secondary lookups a double traversal. (Part 9 §96)

### 103.7 Normalization Myths

**NM1. You should always normalize to the highest possible normal form (5NF/BCNF)?**
- *Trap:* "Higher is always better."
- *Answer:* No. **3NF is the practical default**; BCNF can cost dependency preservation, and 4NF/5NF are rarely needed. And read-heavy/analytical systems deliberately *denormalize* for performance (star schemas, Part 8 §88). Normalize for correctness, denormalize *measuredly* for speed. (Part 3 §38.5, §41)

**NM2. If I see no duplicate values, the functional dependency holds?**
- *Trap:* "The data confirms it."
- *Answer:* No — an instance can only *refute* an FD (with a counterexample), never *confirm* one. FDs are semantic business rules over *all* legal states, not observations of current data. (Part 3 §32)

**NM3. A decomposition that joins back to the original is always good?**
- *Trap:* "It's lossless if I can rejoin."
- *Answer:* Watch the direction: a **lossy** decomposition's rejoin produces *extra spurious* rows (more, not fewer) — you "lose" the ability to reconstruct the original exactly. Test losslessness with `(R1 ∩ R2) → R1 or R2`. (Part 3 §37.1)

**NM4. Every relation is in 3NF but not BCNF requires what?**
- *Trap:* "It's just a stricter version."
- *Answer:* It requires a non-trivial FD `X→A` where X isn't a superkey but A *is prime* — which needs **overlapping candidate keys**. (The `(Student, Course, Instructor)` case.) (Part 3 §38.5)

### 103.8 Query-Optimization Traps

**QO1. `OFFSET 1000000 LIMIT 10` is fast because it jumps to row 1,000,001?**
- *Trap:* "Yes, it skips directly."
- *Answer:* No — the engine must **generate and discard** the first million rows; cost grows with the offset. Use **keyset pagination** (`WHERE id > :last ORDER BY id LIMIT 10`). (Part 6 §21.5)

**QO2. The optimizer always picks the best plan?**
- *Trap:* "It's smart, trust it."
- *Answer:* No — it picks the *cheapest-estimated* plan, and **cardinality estimates** (built on uniformity + independence assumptions) are often wrong, with errors *compounding* through joins. Stale statistics, correlated columns, and skew routinely cause bad plans. (Part 6 §73)

**QO3. A correlated subquery executes once per outer row, so it's always slow?**
- *Trap:* "Yes, it's a loop."
- *Answer:* Not necessarily — optimizers frequently **rewrite** correlated subqueries into joins or use semi-join strategies, so the literal "re-execute per row" is a *mental model*, not the actual execution. (Part 6 §24.2)

### 103.9 Execution-Plan Puzzles

**EP1. A query was 50ms, now 30s, with no code change. The plan switched from index scan to sequential scan. Most likely cause?**
- *Trap:* "The index got dropped."
- *Answer:* Most often **stale statistics** — after a data-distribution change, the optimizer's estimates are off and it mis-chooses the access path. Run `ANALYZE`/`UPDATE STATISTICS`. (Also check for dropped/invalid indexes, lock contention, cache pressure.) (Part 2 §7, Part 6 §73)

**EP2. `EXPLAIN` shows a nested-loop join over two large tables. Good or bad?**
- *Trap:* "Nested loop is the simple/default join, fine."
- *Answer:* Usually **bad** for two *large* unindexed inputs — nested-loop is O(rows × rows-ish) and likely means a **cardinality underestimate** led the optimizer to expect a tiny inner input. A hash join would be far cheaper; investigate the estimate. (Part 6 §72, §73)

**EP3. A sort step in the plan "spilled to disk." Why does it matter?**
- *Trap:* "It still sorted, so it's fine."
- *Answer:* It means the sort exceeded available memory and used **external merge sort** (extra passes = extra I/O, Part 6 §70) — a sign to increase work memory or reduce the rows sorted (filter earlier, or avoid an unnecessary `ORDER BY`/`DISTINCT`). (Part 6 §70, §71.2)

### 103.10 Vendor-Specific Edge Cases

**V1. `CHECK (salary >= 0)` silently does nothing on my MySQL?**
- *Answer:* MySQL **parsed but ignored `CHECK` constraints until version 8.0.16**. On older MySQL the constraint is accepted syntactically but never enforced. (Part 2 §29.4)

**V2. I ran some DML, then a `CREATE TABLE`, then `ROLLBACK` — but my DML wasn't undone (Oracle)?**
- *Answer:* Oracle issues an **implicit COMMIT before and after every DDL**, so the `CREATE TABLE` committed your earlier DML. PostgreSQL, by contrast, makes DDL transactional/rollback-able. (Part 2 §11.3, §19.4)

**V3. A `UNIQUE` column rejected my second NULL on SQL Server but allowed it on PostgreSQL?**
- *Answer:* Per the SQL standard, `UNIQUE` permits *multiple* NULLs (since `NULL ≠ NULL`); PostgreSQL/MySQL/Oracle follow this, but **SQL Server historically allows only one NULL** in a unique index. (Part 2 §16.3)

**V4. Old MySQL returned a value for a non-grouped column in a `GROUP BY` query without complaint?**
- *Answer:* Before `ONLY_FULL_GROUP_BY` became default (MySQL 5.7+), MySQL silently returned an *arbitrary* row's value for non-aggregated, non-grouped columns — a correctness footgun; standard SQL (and modern MySQL) rejects it. (Part 2 §21.3)

**V5. My PostgreSQL table keeps growing on disk even though row count is steady?**
- *Answer:* **Bloat** — PostgreSQL MVCC leaves dead tuples in-table on update/delete; if **autovacuum** can't keep up, the table grows. (Part 9 §95.2)

---

## 104. Cheat Sheets

### 104.1 SQL Syntax Sheet

```sql
-- DDL
CREATE TABLE t (id INT PRIMARY KEY, name VARCHAR(100) NOT NULL, ...);
ALTER TABLE t ADD COLUMN c TYPE;  ALTER TABLE t DROP COLUMN c;
DROP TABLE t;  TRUNCATE TABLE t;

-- DML / DQL
INSERT INTO t (cols) VALUES (...), (...);          -- multi-row
UPDATE t SET c = v WHERE ...;   DELETE FROM t WHERE ...;
SELECT cols FROM t
  WHERE pred GROUP BY g HAVING agg_pred
  ORDER BY c [DESC] LIMIT n OFFSET m;               -- eval: FROM→WHERE→GROUP→HAVING→SELECT→ORDER→LIMIT

-- JOINS
A JOIN B ON A.k=B.k          -- inner
A LEFT JOIN B ON A.k=B.k     -- keep all A
A CROSS JOIN B               -- Cartesian

-- SET OPS (union-compatible)
q1 UNION [ALL] q2 | q1 INTERSECT q2 | q1 EXCEPT q2   -- Oracle: MINUS

-- SUBQUERY / CTE / WINDOW
WHERE x IN (SELECT ...) | EXISTS (SELECT 1 ...)
WITH cte AS (SELECT ...) SELECT ... FROM cte;
WITH RECURSIVE r AS (anchor UNION ALL recursive) SELECT ...;
SELECT c, RANK() OVER (PARTITION BY p ORDER BY o) FROM t;

-- DCL / TCL
GRANT SELECT ON t TO role;  REVOKE ... ;
BEGIN; ... SAVEPOINT s; ... COMMIT | ROLLBACK [TO s];
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

### 104.2 Normalization Summary

| NF | Eliminates | Rule (one line) |
|----|-----------|-----------------|
| 1NF | Non-atomic values | Atomic cells; no repeating groups |
| 2NF | Partial dependency | No non-prime attr depends on *part* of a candidate key |
| 3NF | Transitive dependency | For every FD `X→A`: X is superkey **or** A is prime |
| BCNF | Any non-superkey determinant | For every FD `X→A`: X is a superkey |
| 4NF | Multivalued dependency | For every non-trivial MVD `X↠Y`: X is a superkey |
| 5NF | Join dependency | Every JD is implied by candidate keys |

**Algorithms (one line each):**
- **Attribute closure `X⁺`:** start with X; repeatedly add RHS of any FD whose LHS ⊆ X⁺; until stable. X is superkey iff `X⁺ = R`.
- **Candidate keys:** essential attrs (only-on-LHS / in-no-FD) ∈ every key; extend with optional attrs to minimal sets whose closure = R.
- **Canonical cover:** singleton RHS → remove extraneous LHS attrs → remove redundant FDs (test against the *evolving* set).
- **Lossless (binary):** `(R1 ∩ R2) → R1` or `→ R2`.
- **Dependency-preserving:** `(F1 ∪ … ∪ Fn)⁺ = F⁺`.
- **3NF synthesis (Bernstein):** one relation per canonical-cover FD (grouped by LHS) + a candidate-key relation if none contains one. *(Guarantees lossless + dependency-preserving + 3NF.)*
- **BCNF decomposition:** on a violating FD `X→Y`, split into `X⁺` and `X ∪ (R − X⁺)`. *(Lossless; may lose dependencies.)*

### 104.3 Transaction & Isolation Summary

```text
   ACID:  Atomicity (recovery/undo) · Consistency (constraints + app) ·
          Isolation (concurrency control) · Durability (WAL/redo)
   States: Active → Partially Committed → Committed | → Failed → Aborted
   Serializability: conflict (acyclic precedence graph; cheap) ⊂ view (NP-complete; blind writes)
   Recoverability:  Strict ⊂ Cascadeless(ACA) ⊂ Recoverable ⊂ All schedules
   2PL: growing (acquire) then shrinking (release). Strict 2PL = hold X-locks to commit.
        Guarantees conflict serializability; does NOT prevent deadlock.
```

| Isolation level | Dirty read | Non-repeatable | Phantom |
|-----------------|------------|----------------|---------|
| READ UNCOMMITTED | ✗ | ✗ | ✗ |
| READ COMMITTED | ✓ | ✗ | ✗ |
| REPEATABLE READ | ✓ | ✓ | ✗* |
| SERIALIZABLE | ✓ | ✓ | ✓ |

(✓ = prevented; *snapshot-based RR prevents most phantoms. Names ≠ implementations — Part 4 §54. Snapshot isolation additionally allows **write skew**.)

**Deadlock:** detect via wait-for-graph cycle (abort victim); prevent via **wait-die** (older waits, younger dies — non-preemptive) or **wound-wait** (older wounds, younger waits — preemptive). Both: waits in one timestamp direction → no cycle; original timestamp on restart → no starvation.

### 104.4 Consolidated Comparison Tables

**Storage / recovery**
```text
   Random vs sequential I/O: random ~170× slower (seek+rotation dominate).
   Steal+No-Force (real systems) → need UNDO + REDO. No-Steal+Force → neither (but slow).
   WAL rule: log-before-data (undo/atomicity) + log-before-commit-ack (redo/durability).
   ARIES: Analysis → Redo (repeat history, idempotent via pageLSN) → Undo (CLRs, restartable).
```

**Indexing / joins**
| | B-tree | B+ tree |
|---|--------|---------|
| Data pointers | all nodes | leaves only |
| Range scan | poor | excellent (linked leaves) |
| Fanout/height | lower/taller | higher/shorter ✔ |

| Join | Cost | Best when |
|------|------|-----------|
| Block nested-loop | `B_R + ⌈B_R/(M−2)⌉·B_S` | small outer; any join type |
| Index nested-loop | `B_R + T_R·c` | inner indexed on join key |
| Sort-merge | sorts + `B_R + B_S` | inputs sorted / sorted output |
| Hash | `≈ 3(B_R + B_S)` | large equi-join, no index |

**Distribution**
```text
   CAP: under partition choose C or A (P mandatory). PACELC: else choose L or C.
   ACID/CP/strong  ←——————————————→  BASE/AP/eventual
   2PC blocks on coordinator failure → use consensus (Raft/Paxos, majority quorum).
   Sharding key: high cardinality + even distribution + no monotonic hotspot + co-locate co-accessed.
   OLTP: row store, normalized, short txns.  OLAP: column store, star schema, big scans.
```

### 104.5 Formula Sheet

```text
   Disk access time      = seek + rotational latency + transfer
   Rotational latency    = (60 / RPM) / 2   (average = half rotation)
   External merge sort   = 2B × (1 + ⌈log_(M−1) ⌈B/M⌉⌉)        (two-pass if M ≥ √B)
   Selectivity(A = v)    = 1 / V(A,R)        → rows ≈ n_R / V(A,R)
   Selectivity(A > v)    = (max − v)/(max − min)
   Selectivity(P1 ∧ P2)  = s1 × s2           (independence assumption)
   Selectivity(P1 ∨ P2)  = s1 + s2 − s1·s2
   Join size  |R ⋈ S|    = (n_R × n_S) / max(V(A,R), V(A,S))
   Strong consistency (tunable, e.g. Cassandra): W + R > N  (replication factor N)
   Min keys, B+ tree order n: leaf ⌈(n−1)/2⌉, internal ⌈n/2⌉−1
```

---

## 105. Glossary (quick definitions)

- **ACID** — Atomicity, Consistency, Isolation, Durability: the transaction guarantees.
- **Attribute closure (X⁺)** — all attributes functionally determined by X.
- **BASE** — Basically Available, Soft state, Eventual consistency: the NoSQL consistency model.
- **BCNF** — every non-trivial FD's determinant is a superkey.
- **Buffer pool** — in-memory cache of disk pages; the most performance-critical component.
- **Candidate key** — a minimal superkey.
- **CAP theorem** — under a network partition, choose consistency or availability.
- **Cardinality** — (relation) number of tuples; (estimation) the optimizer's row-count estimate.
- **Checkpoint** — a recorded point bounding how far back recovery must scan.
- **Clustering (primary) index** — index on the attribute the file is physically sorted by; ≤1 per table.
- **Conflict serializable** — equivalent to a serial schedule via swaps of non-conflicting ops; tested by an acyclic precedence graph.
- **CTE** — Common Table Expression (`WITH`), a named per-query subresult; recursive form traverses hierarchies.
- **Deadlock** — a cycle of transactions each waiting on a lock the next holds.
- **Dense/sparse index** — entry per value (any file) vs entry per block (sorted file only).
- **Determinant** — the left-hand side of a functional dependency.
- **Eventual consistency** — replicas converge given no new writes; reads meanwhile may be stale.
- **Functional dependency (X→Y)** — X uniquely determines Y, in every legal instance.
- **HTAP** — Hybrid Transactional/Analytical Processing (one system for both).
- **Index-only scan** — query answered from the index without visiting the table.
- **LSM-tree** — Log-Structured Merge tree; write-optimized (Cassandra, RocksDB).
- **Lossless decomposition** — the natural join of the parts reconstructs the original exactly.
- **Materialized view** — a stored, refreshable query result (vs a recomputed view).
- **MVCC** — Multi-Version Concurrency Control; readers see a consistent snapshot, don't block writers.
- **Normalization** — structuring relations to remove redundancy/anomalies via FDs.
- **OLTP / OLAP** — transactional (short writes) / analytical (big aggregating scans) workloads.
- **Partition / shard** — a piece of a split table / a horizontal partition on its own node.
- **Phantom read** — a re-run range query sees new rows inserted by another transaction.
- **Precedence graph** — directed graph of conflict orderings; acyclic ⇔ conflict-serializable.
- **Primary key** — the chosen candidate key; unique + NOT NULL; one per table.
- **Quorum** — a majority of replicas required to agree (consensus / tunable consistency).
- **Recoverable schedule** — no transaction commits on data written by an uncommitted transaction.
- **Replication** — copies of data on multiple nodes (sync = consistent/slow; async = fast/stale).
- **Selectivity** — fraction of rows a predicate passes.
- **Serializability** — concurrent execution equivalent to some serial order (the isolation gold standard).
- **Sharding** — horizontal partitioning across machines.
- **Surrogate key** — a system-generated, meaningless identifier.
- **Trigger** — code automatically run on a data-modification event.
- **Two-Phase Commit (2PC)** — atomic distributed commit (prepare → commit/abort); blocks on coordinator failure.
- **Two-Phase Locking (2PL)** — growing then shrinking lock phases; guarantees conflict serializability.
- **VACUUM** — PostgreSQL's reclamation of dead MVCC tuples.
- **View** — a virtual table defined by a stored query, recomputed on access.
- **WAL** — Write-Ahead Logging; log the change before applying it (enables undo + redo).
- **Write skew** — two transactions read overlapping data, write disjoint items, jointly break an invariant; slips past snapshot isolation.

---

## 106. Mnemonics & Memory Tricks

- **ACID** — the four transaction guarantees (and **BASE** is its cheeky chemistry-pun opposite for NoSQL).
- **Normalization oath** — *"the key, the whole key, and nothing but the key, so help me Codd"* → 1NF needs **a key**, 2NF the **whole key** (no partial dependency), 3NF **nothing but the key** (no transitive dependency).
- **Key hierarchy** — *Super ⊇ Candidate ⊇ Primary* (minimality narrows super→candidate; choice narrows candidate→primary).
- **CAP under partition** — "**P** is not a choice; pick **C or A**." PACELC adds "**E**lse, **L** or **C**."
- **Query processing order** — "**F**rom **W**here **G**roup **H**aving **S**elect **O**rder" (FWGHSO) — *the* key to WHERE-vs-HAVING and alias scoping.
- **Steal/Force → undo/redo** — *Steal needs Undo* (uncommitted on disk); *No-Force needs Redo* (committed not on disk). Real systems = Steal+No-Force = both.
- **ARIES** — **A**nalysis, **R**edo (repeat history), **U**ndo (with CLRs). "Redo everything, then undo losers."
- **Deadlock prevention** — *Wait-**D**ie*: older waits, younger **D**ies. *Wound-Wait*: older **W**ounds, younger waits. (Both favor the **older** transaction.)
- **B+ tree vs B-tree** — "**+** for **plus** data in leaves **plus** linked leaves" → B**+** trees keep data in leaves and link them (range-friendly).
- **Isolation anomalies** — Dirty → Non-repeatable → Phantom (progressively harder to prevent; each level stops one more).
- **`NOT IN` + NULL** — "**N**ULL in a **N**OT IN returns **N**othing" (the triple-N trap).

---

## 107. Frequently Forgotten Facts (rapid revision)

```text
   • SUM/AVG/MAX over an empty set = NULL; only COUNT = 0.
   • Aggregates IGNORE NULLs (AVG divides by non-null count); COUNT(*) counts rows.
   • = NULL is always UNKNOWN → use IS NULL. NULL = NULL is UNKNOWN, not true.
   • WHERE can't use SELECT aliases (eval order); ORDER BY can.
   • A WHERE on the right table turns a LEFT JOIN into an INNER JOIN.
   • UNION dedupes (costly); UNION ALL doesn't (faster). Relation = set; SQL table = bag.
   • Primary key = UNIQUE + NOT NULL, one per table; UNIQUE allows NULLs (multiple per standard).
   • TRUNCATE rollback is vendor-specific; Oracle DDL implicitly commits.
   • 3NF is the practical target (always lossless + dependency-preserving); BCNF may not preserve deps.
   • You cannot infer an FD from an instance — only refute it.
   • Lossless test (binary): R1 ∩ R2 → R1 or R2. Lossy decomposition adds SPURIOUS tuples.
   • Serializability ≠ recoverability (independent axes); need both.
   • 2PL gives serializability, NOT deadlock-freedom.
   • Snapshot isolation allows WRITE SKEW; many "SERIALIZABLE" levels are actually SI (Oracle).
   • Isolation-level NAMES are a floor; behavior differs by engine.
   • An index isn't always used — low selectivity favors a sequential scan; writes pay index cost.
   • Composite index obeys the LEFTMOST-PREFIX rule.
   • B+ tree lookup is O(log N) (not O(1)); hash is ~O(1) but no ranges.
   • OFFSET pagination is O(offset); use keyset pagination.
   • Cardinality estimation errors COMPOUND through joins — the optimizer's weak spot.
   • Functions in queries must be side-effect-free (and ideally deterministic).
   • Cursors (RBAR) are far slower than set-based SQL — think in sets.
   • CAP: P is mandatory; choose C or A under partition. 2PC blocks → use Raft/Paxos.
   • Shard key: high cardinality, even distribution, no monotonic hotspot, co-locate co-accessed.
   • Parameterize queries (not escaping) to stop SQL injection — separate code from data.
   • PostgreSQL needs VACUUM (in-table MVCC versions); InnoDB clusters on PK (secondary idx stores PK).
```

---

> **End of Part 10A.** Part 10B — the final question sets — delivers: **100 most-asked DBMS interview questions**, **50 viva questions**, **50 SQL query questions**, and **50 one-liners**, each with crisp answers, drawing the whole course (Parts 1–9) together into exam-ready form. Say the word and I'll build it to close out the document.
