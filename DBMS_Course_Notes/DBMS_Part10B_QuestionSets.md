# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 10B) — Final Question Sets

> **Concludes the document.** This is the rapid-fire exam-cram layer: **100 interview questions**, **50 viva questions**, **50 SQL query questions** (with the actual SQL), and **50 one-liners**. Answers are deliberately *crisp* — the deep, tiered Q&A with full explanations lives in Parts 1–9; this is the consolidated drill set. Section numbering continues from Part 10A's §107, so the interview set is **§108**.

---

## 108. 100 Most-Asked DBMS Interview Questions

### Fundamentals (1–15)

1. **What is a DBMS?** Software that defines, stores, retrieves, secures, and manages concurrent access to databases.
2. **DBMS vs file system?** DBMS adds controlled redundancy, declarative querying, integrity enforcement, concurrency control, recovery, and security — the file system has none of these built in.
3. **Three-schema architecture?** External (views) / conceptual (logical schema) / internal (physical storage), with two mappings enabling data independence.
4. **Data independence?** Logical (change conceptual schema without touching apps) and physical (change storage without touching the conceptual schema); physical is easier to achieve.
5. **DBMS languages?** DDL (define), DML (modify), DQL (`SELECT`), DCL (`GRANT`/`REVOKE`), TCL (`COMMIT`/`ROLLBACK`).
6. **Schema vs instance?** Schema is the structure (rarely changes); instance is the data at a moment (changes constantly).
7. **Metadata / data dictionary?** The catalog storing descriptions of tables, columns, types, constraints — makes the database self-describing.
8. **DBA responsibilities?** Schema definition, storage/index design, authorization, integrity, backup/recovery, performance tuning.
9. **Types of database users?** Naïve (app UI), application programmers, sophisticated (ad-hoc SQL), specialized, and the DBA.
10. **Components of a DBMS?** Query processor (parser/optimizer/executor) + storage manager (buffer, transaction, lock, recovery managers).
11. **Data models?** Conceptual (ER/EER), representational (relational/network/hierarchical), physical, semi-structured (JSON/XML).
12. **Why did the relational model win?** It relates data by value (not pointers), is declarative, and delivers data independence.
13. **Two/three-tier architecture?** Two-tier = client↔DB; three-tier = client↔app server↔DB (the web standard; isolates the DB).
14. **Advantages of DBMS?** Reduced redundancy, integrity, sharing, security, recovery, data independence.
15. **Disadvantages of DBMS?** Cost/complexity, overhead, single point of failure, vendor lock-in, impedance mismatch.

### ER, Relational Model & Keys (16–28)

16. **Entity vs attribute vs relationship?** Object / property of an object / association among objects.
17. **Weak entity?** An entity that can't be identified by its own attributes; depends on an owner via an identifying relationship (key = owner PK + partial key).
18. **Cardinality vs participation?** Cardinality = 1:1/1:N/M:N ratio; participation = total (mandatory) vs partial (optional).
19. **Specialization vs generalization?** Top-down (split into subclasses) vs bottom-up (unify into a superclass) — same is-a hierarchy.
20. **ER-to-relational, where does the FK go for 1:N?** On the "many" side, referencing the "one" side.
21. **How is M:N mapped?** A junction table with both PKs as a composite key + any relationship attributes.
22. **Super key vs candidate key?** Super = any unique attribute set; candidate = a minimal super key.
23. **Candidate vs primary key?** All candidates uniquely identify; the primary is the chosen one (one per table).
24. **Primary key vs unique key?** PK = unique + NOT NULL, one per table; UNIQUE allows NULLs, many per table.
25. **Foreign key?** An attribute referencing another relation's key; enforces referential integrity.
26. **Surrogate vs natural key?** System-generated meaningless ID (stable) vs real-world meaningful value (can change).
27. **Integrity constraints?** Domain, entity (no NULL in PK), referential (FK matches or is NULL), key, semantic.
28. **Degree vs cardinality of a relation?** Degree = number of attributes; cardinality = number of tuples.

### Relational Algebra & SQL Basics (29–35)

29. **Relational algebra vs calculus?** Algebra is procedural (operations + order); calculus is declarative (describe the result); equivalent in power.
30. **Fundamental RA operators?** σ (select), π (project), ∪, −, × , ρ (rename).
31. **What's a JOIN in RA terms?** σ applied to a Cartesian product on the join condition.
32. **DELETE vs TRUNCATE vs DROP?** Remove rows (logged, rollback) / remove all rows fast (resets identity) / remove table + schema.
33. **WHERE vs HAVING?** WHERE filters rows before grouping; HAVING filters groups after, can use aggregates.
34. **UNION vs UNION ALL?** Removes duplicates (costly dedup) vs keeps them (faster).
35. **GROUP BY rule?** Every selected column must be grouped or aggregated.

### SQL (36–48)

36. **INNER vs OUTER JOIN?** Inner keeps only matches; outer preserves unmatched rows padded with NULLs.
37. **Self join?** A table joined to itself (e.g., employee↔manager), using two aliases.
38. **Correlated subquery?** A subquery referencing the outer query; conceptually re-evaluated per outer row.
39. **IN vs EXISTS?** IN tests value membership; EXISTS tests whether any row exists (NULL-safe; prefer over `NOT IN` on nullable columns).
40. **Find duplicates?** `GROUP BY col HAVING COUNT(*) > 1`.
41. **CTE vs subquery?** A `WITH` named result — readable, reusable, and (recursively) traverses hierarchies.
42. **Window functions?** Per-row computation over a related window without collapsing rows (`SUM() OVER`, `RANK()`).
43. **RANK vs DENSE_RANK vs ROW_NUMBER?** Ties skip / ties no-skip / always unique.
44. **NULL handling?** `NULL = x` is UNKNOWN; use `IS NULL`, `COALESCE`, `NULLIF`; aggregates ignore NULLs.
45. **View?** A virtual table from a stored query, recomputed on access; provides abstraction and security.
46. **Materialized view?** A stored, refreshable query result — fast reads, possibly stale.
47. **Trigger?** Code auto-run on a DML event (BEFORE/AFTER/INSTEAD OF; row/statement).
48. **Stored procedure vs function?** Procedure: invoked via `CALL`, can modify data; function: returns a value, usable in queries, should be side-effect-free.

### Normalization (49–58)

49. **What is normalization?** Structuring relations to minimize redundancy and eliminate update/insert/delete anomalies.
50. **Functional dependency?** X→Y: X uniquely determines Y in every legal instance (a business rule, not an observation).
51. **1NF?** All attribute values atomic; no repeating groups.
52. **2NF?** 1NF + no partial dependency (non-prime attr on part of a candidate key).
53. **3NF?** 2NF + no transitive dependency (for FD X→A: X superkey or A prime).
54. **BCNF?** Every non-trivial FD's determinant is a superkey (stricter than 3NF).
55. **Why is 3NF the practical target?** Lossless + dependency-preserving + 3NF is always achievable; BCNF sometimes isn't.
56. **Lossless decomposition?** Rejoining the parts reproduces the original exactly (test: R1∩R2 → R1 or R2).
57. **Dependency preservation?** All original FDs remain checkable on individual relations.
58. **4NF / 5NF?** 4NF removes multivalued-dependency redundancy; 5NF removes join-dependency redundancy (rare).

### Transactions & Concurrency (59–73)

59. **What is a transaction?** A logical unit of work that's atomic — all-or-nothing.
60. **ACID?** Atomicity, Consistency, Isolation, Durability.
61. **Transaction states?** Active → Partially Committed → Committed | → Failed → Aborted.
62. **Schedule?** An interleaving of operations from concurrent transactions preserving each one's order.
63. **Serializability?** A schedule equivalent to some serial order — the correctness criterion.
64. **Conflict serializability?** Tested by an acyclic precedence graph; conflicts = different txns, same item, ≥1 write.
65. **View serializability?** More permissive (allows blind writes); NP-complete to test.
66. **Recoverable schedule?** A txn commits only after the txn whose data it read commits.
67. **Cascadeless / strict?** Read only committed data / neither read nor write uncommitted data.
68. **Concurrency anomalies?** Lost update, dirty read, non-repeatable read, phantom, write skew.
69. **Two-phase locking (2PL)?** Growing (acquire) then shrinking (release); guarantees conflict serializability; can deadlock.
70. **Strict 2PL?** Hold exclusive locks until commit → cascadeless + easy recovery (the industry default).
71. **Timestamp ordering?** Order conflicts by transaction timestamps; deadlock-free but starvation-prone.
72. **Isolation levels?** READ UNCOMMITTED / READ COMMITTED / REPEATABLE READ / SERIALIZABLE (by anomalies allowed).
73. **Deadlock handling?** Detect (wait-for-graph cycle → abort victim) or prevent (wait-die / wound-wait).

### Recovery & Storage (74–80)

74. **WAL (Write-Ahead Logging)?** Log the change (before-image + after-image) before applying it; enables undo + redo.
75. **Undo vs redo?** Undo rolls back uncommitted (atomicity); redo reapplies committed-but-unflushed (durability).
76. **Checkpoint?** A recorded point bounding how far back recovery must scan; fuzzy checkpoints avoid stalls.
77. **ARIES?** Analysis → Redo (repeat history) → Undo (with CLRs) — the standard recovery algorithm.
78. **Shadow paging?** No-log recovery via copy-on-write + atomic page-table swap; lost to WAL (fragmentation, concurrency).
79. **Buffer manager?** Caches disk pages in RAM; the most performance-critical component; LRU suffers sequential flooding.
80. **MVCC?** Multi-version concurrency — readers see a snapshot, don't block writers (PostgreSQL/Oracle/InnoDB).

### Indexing & Query Processing (81–88)

81. **What is an index?** A structure mapping search-key values to record locations, avoiding full scans.
82. **B-tree vs B+ tree?** B+ keeps data only in linked leaves → higher fanout, shorter tree, great range scans.
83. **Clustered vs non-clustered index?** Clustered orders the data physically (≤1/table); non-clustered points to it.
84. **Dense vs sparse index?** Entry per value (any file) vs entry per block (sorted file only).
85. **When is an index NOT used?** Low selectivity (many matches) → a sequential scan is cheaper; also writes pay index cost.
86. **Hash vs B+ tree index?** Hash ~O(1) equality but no ranges; B+ O(log N) + ranges.
87. **Join algorithms?** Nested-loop, block-nested-loop, index-nested-loop, sort-merge, hash join.
88. **Query optimization?** Heuristic rewrites (selection pushdown) + cost-based plan search (System R DP, statistics).

### NoSQL, Distribution & Modern (89–100)

89. **SQL vs NoSQL?** Relational/ACID/schema-on-write vs flexible/scalable/often-eventual-consistency.
90. **NoSQL families?** Key-value, document, wide-column, graph.
91. **CAP theorem?** Under a partition, choose consistency or availability (P is mandatory).
92. **BASE?** Basically Available, Soft state, Eventual consistency — the NoSQL model.
93. **ACID vs BASE?** Correctness/strong consistency vs availability/eventual consistency — a spectrum.
94. **Sharding vs partitioning?** Sharding = horizontal partitioning across machines.
95. **Replication: sync vs async?** Consistent/slower vs fast/stale (data-loss window).
96. **2PC vs consensus?** 2PC blocks on coordinator failure; Raft/Paxos use majority quorum and survive failures.
97. **OLTP vs OLAP?** Short transactional writes (row store, normalized) vs big analytical scans (column store, star schema).
98. **Data warehouse / star schema?** Integrated historical analytics store; central fact table + dimension tables.
99. **NewSQL?** ACID + SQL at horizontal scale (Spanner, CockroachDB) via consensus + clever clocks.
100. **Vector database?** Stores embeddings; ANN/HNSW similarity search; powers RAG for LLMs.

---

## 109. 50 Viva Questions

1. **Define a relation.** A set of tuples over the same attributes (a table).
2. **What is a tuple?** A row — one member of a relation.
3. **What is a domain?** The set of permissible atomic values for an attribute (its type).
4. **What is the entity-integrity rule?** No part of a primary key may be NULL.
5. **What is referential integrity?** A foreign key must match an existing key or be wholly NULL.
6. **What is a composite key?** A key consisting of more than one attribute.
7. **What is a prime attribute?** An attribute that is part of some candidate key.
8. **What does NULL represent?** An unknown, missing, or inapplicable value.
9. **What is the closure of an attribute set?** All attributes it functionally determines.
10. **What is Armstrong's axiom of transitivity?** If X→Y and Y→Z then X→Z.
11. **What is a trivial FD?** X→Y where Y ⊆ X.
12. **What is a canonical cover?** A minimal equivalent set of FDs (singleton RHS, no extraneous LHS, no redundant FD).
13. **What is a partial dependency?** A non-prime attribute depending on part of a candidate key.
14. **What is a transitive dependency?** A non-prime attribute depending on the key via another non-prime attribute.
15. **What is denormalization?** Deliberately adding redundancy to speed reads.
16. **What is a multivalued dependency?** X↠Y: for each X, the set of Y values is independent of the rest.
17. **What is conflict equivalence?** Two schedules with the same order of all conflicting operations.
18. **What is a precedence graph?** A digraph of conflict orderings; acyclic ⇔ conflict-serializable.
19. **What is a dirty read?** Reading data written by an uncommitted transaction.
20. **What is a phantom read?** A re-run range query seeing newly inserted rows.
21. **What is a lock?** A control granting access (shared for read, exclusive for write) to a data item.
22. **What is the lock-compatibility rule?** Multiple S locks coexist; X locks are exclusive of everything.
23. **What is a savepoint?** A named intermediate point to which a transaction can partially roll back.
24. **What is the difference between COMMIT and ROLLBACK?** Make changes permanent vs discard them.
25. **What is a checkpoint?** A logged point limiting how much of the log recovery must process.
26. **What is the difference between a clustered and a heap file?** Clustered = ordered by a key; heap = unordered.
27. **What is a slotted page?** A page layout with a slot directory enabling variable-length records.
28. **What is fanout?** The number of children per internal node in a tree index.
29. **What is selectivity?** The fraction of rows a predicate passes.
30. **What is a cursor?** A structure to traverse a result set row by row.
31. **What is a stored procedure?** Precompiled SQL stored in the DB, invoked by CALL.
32. **What is a view?** A virtual table defined by a query.
33. **What is the difference between DDL and DML?** Define structure vs manipulate data.
34. **What is a transaction log?** The sequential record of changes (WAL) used for recovery.
35. **What is atomicity?** All operations of a transaction happen or none do.
36. **What is durability?** Committed changes survive crashes.
37. **What is isolation?** Concurrent transactions don't interfere; each appears to run alone.
38. **What is the difference between strong and eventual consistency?** Immediate agreement vs convergence over time.
39. **What is consistent hashing?** Hashing onto a ring so adding/removing a node moves minimal data.
40. **What is a quorum?** The majority of replicas required to agree.
41. **What is a coordinator in 2PC?** The node orchestrating prepare/commit across participants.
42. **What is the difference between a fact and a dimension table?** Measures vs descriptive context (star schema).
43. **What is ETL?** Extract-Transform-Load — moving data from sources into a warehouse.
44. **What is an aggregate function?** A function collapsing many rows to one value (SUM, AVG, COUNT).
45. **What is the difference between CHAR and VARCHAR?** Fixed-length (padded) vs variable-length.
46. **What is the difference between DELETE and DROP?** Remove rows vs remove the table itself.
47. **What is a deadlock?** A cycle of transactions each waiting for a lock the next holds.
48. **What is normalization's goal?** Eliminate redundancy and the resulting anomalies.
49. **What is a candidate key vs a foreign key?** A minimal local identifier vs a reference to another relation's key.
50. **What is the relational model based on?** Set theory and first-order predicate logic.

---

## 110. 50 SQL Query Questions

*(ANSI SQL; assume `Emp(emp_id, name, salary, dept_id, manager_id, hire_date)`, `Dept(dept_id, dept_name)` unless noted.)*

1. **All employees in dept 10.** `SELECT * FROM Emp WHERE dept_id = 10;`
2. **Distinct departments.** `SELECT DISTINCT dept_id FROM Emp;`
3. **Count employees per department.** `SELECT dept_id, COUNT(*) FROM Emp GROUP BY dept_id;`
4. **Departments with >5 employees.** `SELECT dept_id FROM Emp GROUP BY dept_id HAVING COUNT(*) > 5;`
5. **Average salary per department.** `SELECT dept_id, AVG(salary) FROM Emp GROUP BY dept_id;`
6. **Highest salary.** `SELECT MAX(salary) FROM Emp;`
7. **Second-highest salary.** `SELECT MAX(salary) FROM Emp WHERE salary < (SELECT MAX(salary) FROM Emp);`
8. **Nth-highest salary (N=3).** `SELECT salary FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) r FROM Emp) t WHERE r = 3;`
9. **Find duplicate names.** `SELECT name, COUNT(*) FROM Emp GROUP BY name HAVING COUNT(*) > 1;`
10. **Delete duplicates, keep one.** `DELETE FROM Emp a USING Emp b WHERE a.emp_id > b.emp_id AND a.name = b.name;`
11. **Employees earning more than their manager.** `SELECT e.name FROM Emp e JOIN Emp m ON e.manager_id = m.emp_id WHERE e.salary > m.salary;`
12. **Each employee with manager name.** `SELECT e.name, m.name AS mgr FROM Emp e LEFT JOIN Emp m ON e.manager_id = m.emp_id;`
13. **Departments with no employees.** `SELECT d.dept_name FROM Dept d LEFT JOIN Emp e ON e.dept_id = d.dept_id WHERE e.emp_id IS NULL;`
14. **Top 3 earners per department.** `SELECT * FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) rn FROM Emp) t WHERE rn <= 3;`
15. **Running total of salary by hire order.** `SELECT name, SUM(salary) OVER (ORDER BY hire_date ROWS UNBOUNDED PRECEDING) FROM Emp;`
16. **Each salary vs department average.** `SELECT name, salary, AVG(salary) OVER (PARTITION BY dept_id) FROM Emp;`
17. **Employees hired in the last 30 days.** `SELECT * FROM Emp WHERE hire_date >= CURRENT_DATE - INTERVAL '30' DAY;`
18. **Count incl. departments with zero employees.** `SELECT d.dept_name, COUNT(e.emp_id) FROM Dept d LEFT JOIN Emp e ON e.dept_id = d.dept_id GROUP BY d.dept_name;`
19. **Employees with no manager.** `SELECT * FROM Emp WHERE manager_id IS NULL;`
20. **Names starting with 'A'.** `SELECT name FROM Emp WHERE name LIKE 'A%';`
21. **Total payroll per department, only >1M.** `SELECT dept_id, SUM(salary) FROM Emp GROUP BY dept_id HAVING SUM(salary) > 1000000;`
22. **Department-wise max salary employee.** `SELECT * FROM (SELECT *, RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) r FROM Emp) t WHERE r = 1;`
23. **Employees in depts where avg salary > 60k.** `SELECT * FROM Emp WHERE dept_id IN (SELECT dept_id FROM Emp GROUP BY dept_id HAVING AVG(salary) > 60000);`
24. **Pivot: count per dept as columns.** `SELECT COUNT(*) FILTER (WHERE dept_id=10) d10, COUNT(*) FILTER (WHERE dept_id=20) d20 FROM Emp;`
25. **Median salary.** `SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY salary) FROM Emp;`
26. **Employees with the same salary as someone else.** `SELECT * FROM Emp WHERE salary IN (SELECT salary FROM Emp GROUP BY salary HAVING COUNT(*) > 1);`
27. **3rd to 5th highest-paid (rows).** `SELECT * FROM Emp ORDER BY salary DESC OFFSET 2 ROWS FETCH NEXT 3 ROWS ONLY;`
28. **Update: 10% raise for dept 10.** `UPDATE Emp SET salary = salary * 1.10 WHERE dept_id = 10;`
29. **Swap salaries of two employees (single statement).** `UPDATE Emp SET salary = CASE emp_id WHEN 1 THEN (SELECT salary FROM Emp WHERE emp_id=2) WHEN 2 THEN (SELECT salary FROM Emp WHERE emp_id=1) END WHERE emp_id IN (1,2);`
30. **Employees earning above company average.** `SELECT name FROM Emp WHERE salary > (SELECT AVG(salary) FROM Emp);`
31. **Department with the highest average salary.** `SELECT dept_id FROM Emp GROUP BY dept_id ORDER BY AVG(salary) DESC LIMIT 1;`
32. **Count of distinct salaries.** `SELECT COUNT(DISTINCT salary) FROM Emp;`
33. **Employees whose salary is NULL.** `SELECT * FROM Emp WHERE salary IS NULL;`
34. **Concatenate name and dept.** `SELECT name || ' - ' || dept_id FROM Emp;`
35. **Employees grouped by salary band (CASE).** `SELECT name, CASE WHEN salary < 50000 THEN 'Low' WHEN salary < 100000 THEN 'Mid' ELSE 'High' END band FROM Emp;`
36. **Cumulative percent of total payroll.** `SELECT name, SUM(salary) OVER (ORDER BY salary) * 100.0 / SUM(salary) OVER () FROM Emp;`
37. **Previous employee's salary (LAG).** `SELECT name, salary, LAG(salary) OVER (ORDER BY hire_date) FROM Emp;`
38. **Difference from previous hire's salary.** `SELECT name, salary - LAG(salary) OVER (ORDER BY hire_date) AS diff FROM Emp;`
39. **Employees hired the same year.** `SELECT EXTRACT(YEAR FROM hire_date) y, COUNT(*) FROM Emp GROUP BY y;`
40. **All managers (employees who manage someone).** `SELECT DISTINCT m.* FROM Emp m JOIN Emp e ON e.manager_id = m.emp_id;`
41. **Employees who manage no one.** `SELECT * FROM Emp e WHERE NOT EXISTS (SELECT 1 FROM Emp x WHERE x.manager_id = e.emp_id);`
42. **Recursive: full management chain under emp 1.** `WITH RECURSIVE chain AS (SELECT emp_id, manager_id FROM Emp WHERE emp_id=1 UNION ALL SELECT e.emp_id, e.manager_id FROM Emp e JOIN chain c ON e.manager_id = c.emp_id) SELECT * FROM chain;`
43. **Latest hire per department.** `SELECT * FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY hire_date DESC) rn FROM Emp) t WHERE rn = 1;`
44. **Departments and employee count, sorted desc.** `SELECT dept_id, COUNT(*) c FROM Emp GROUP BY dept_id ORDER BY c DESC;`
45. **Employees earning more than dept average (correlated).** `SELECT name FROM Emp e WHERE salary > (SELECT AVG(salary) FROM Emp x WHERE x.dept_id = e.dept_id);`
46. **Min and max salary in one row.** `SELECT MIN(salary), MAX(salary) FROM Emp;`
47. **Employees NOT in dept 10 or 20 (NULL-safe).** `SELECT * FROM Emp WHERE dept_id NOT IN (10,20) AND dept_id IS NOT NULL;` *(or use `NOT EXISTS`)*
48. **Insert from another table.** `INSERT INTO Emp_Archive SELECT * FROM Emp WHERE hire_date < DATE '2010-01-01';`
49. **Common salaries across two tables.** `SELECT salary FROM Emp INTERSECT SELECT salary FROM Contractor;`
50. **Cross join (all employee-department pairs).** `SELECT e.name, d.dept_name FROM Emp e CROSS JOIN Dept d;`

---

## 111. 50 One-Liners

1. A relation is a set; a SQL table is a multiset (bag).
2. `NULL = NULL` is UNKNOWN, never true.
3. `WHERE` keeps only rows that evaluate to TRUE (not FALSE, not UNKNOWN).
4. Aggregates ignore NULLs; only `COUNT(*)` counts every row.
5. `SUM`/`AVG`/`MAX` over an empty set return NULL; `COUNT` returns 0.
6. Primary key = UNIQUE + NOT NULL; one per table.
7. A super key minus minimality may not be a candidate key.
8. The foreign key goes on the "many" side of a 1:N relationship.
9. An M:N relationship becomes a junction table.
10. You cannot confirm a functional dependency from data — only refute it.
11. 3NF allows a non-superkey determinant if the dependent is prime; BCNF does not.
12. 3NF is always achievable lossless + dependency-preserving; BCNF isn't.
13. A lossy decomposition adds spurious tuples on rejoin.
14. The attribute closure tells you if a set is a superkey (`X⁺ = R`).
15. ACID's "C" (consistency) ≠ CAP's "C" (linearizability).
16. Atomicity uses undo; durability uses redo; both ride the WAL.
17. Serializability ≠ recoverability — independent axes.
18. Strict ⊂ Cascadeless ⊂ Recoverable ⊂ All schedules.
19. 2PL guarantees conflict serializability but not deadlock-freedom.
20. A schedule is conflict-serializable iff its precedence graph is acyclic.
21. View serializability is more permissive (blind writes) and NP-complete to test.
22. Snapshot isolation permits write skew.
23. Many engines' "SERIALIZABLE" is actually snapshot isolation (e.g., Oracle).
24. Isolation-level names are a floor, not an implementation.
25. Wait-die: older waits, younger dies. Wound-wait: older wounds, younger waits.
26. WAL rule: log before data, and log (through commit) before acknowledging commit.
27. Steal needs undo; no-force needs redo; real systems use both.
28. ARIES repeats history (redo all) before undoing losers.
29. Random disk I/O is ~170× slower than sequential.
30. The buffer manager is the most performance-critical component.
31. LRU suffers sequential flooding on large scans.
32. B+ trees keep data only in linked leaves — great for range scans.
33. B+ tree lookup is O(log N); hash is ~O(1) but has no ranges.
34. A secondary index can be slower than a full scan at low selectivity.
35. Composite indexes obey the leftmost-prefix rule.
36. Hash join ≈ 3(B_R + B_S); pick the smaller relation as the outer in BNLJ.
37. External merge sort is two-pass when M ≥ √B.
38. Cardinality-estimation errors compound through joins.
39. OFFSET pagination is O(offset); use keyset pagination.
40. A `WHERE` on the right table turns a LEFT JOIN into an INNER JOIN.
41. `NOT IN` with a NULL in the list returns no rows.
42. `UNION` dedupes (costly); `UNION ALL` doesn't.
43. Functions used in queries must be side-effect-free.
44. Cursors (RBAR) are far slower than set-based SQL.
45. Under a CAP partition, you choose consistency or availability.
46. 2PC blocks on coordinator failure; consensus (Raft) doesn't.
47. Sharding is horizontal partitioning across machines.
48. OLTP uses row storage; OLAP uses columnar storage.
49. PostgreSQL needs VACUUM because it keeps dead MVCC versions in-table.
50. InnoDB clusters the table on the PK, so secondary indexes store the PK value.

---

## Document Conclusion

This completes the ten-part course. The arc, in one breath:

> A database exists to store shared facts correctly under concurrency and failure (**Part 1**). We query them declaratively in SQL, whose every surprise traces to NULLs, evaluation order, and bag-vs-set (**Part 2**). We design schemas by removing redundancy through functional dependencies, targeting 3NF (**Part 3**). We run many transactions at once via serializability and concurrency control (**Part 4**), and survive crashes via write-ahead logging and ARIES (**Part 5**). We make it fast with B+-tree indexes, join algorithms, and a cost-based optimizer (**Part 6**), and extend it with views, triggers, and procedures (**Part 7**). When one machine isn't enough, we go distributed and confront the CAP trade-off, choosing per workload across NoSQL, NewSQL, and specialized stores (**Part 8**). Real engines implement these ideas with distinctive choices, and real schemas reuse a handful of design patterns (**Part 9**). And the traps, cheat sheets, and drills consolidate it all for exam and interview (**Part 10**).

**The single thread through all of it:** every feature is an answer to a specific problem, and every system is a specific set of trade-offs. Learn the *why* behind each, and the *what* becomes obvious.

---

> **End of Part 10B — and of the complete document.** The full set: Part 1 (Foundations) · Part 2 (SQL & Integrity) · Part 3 (Normalization) · Part 4 (Transactions & Concurrency) · Part 5 (Recovery & Storage) · Part 6 (Indexing & Query Processing) · Part 7 (Programmability) · Part 8 (Beyond the Relational Core) · Part 9 (Vendor Internals & Case Studies) · Part 10A (Revision: traps, cheat sheets, glossary) · Part 10B (Question sets). Good luck with your exams and interviews.
