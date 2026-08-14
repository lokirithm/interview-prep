# Database Management Systems — Complete Course & Interview Notes

> **What this document is.** A semester-length, exam-and-interview-grade treatment of relational database systems, written to be read front-to-back like a textbook but indexed like a reference. It is being built in installments. **This is Part 1**, covering the foundational block (Units 1–17). The full 100-topic plan is fixed in the [Master Table of Contents](#master-table-of-contents) below; topics not yet written are marked *(forthcoming)*.
>
> **How to read it.** Each major topic follows the same arc — *what came before → what problem forced the idea → the core insight → how it actually works → the trade-offs → where it stands today*. Interview questions sit immediately after the topic they test. Tricky/trap questions are collected into one section at the very end of the finished document, not scattered here.
>
> **A note on rigor.** Historical and bibliographic claims are attributed inline. Where something is a matter of interpretation, convention, or vendor-specific behavior rather than settled fact, it is flagged as such. SQL is written in ANSI form first, with vendor deviations called out.

---

## Master Table of Contents

**Part 1 — Foundations (this document)**

1. [Introduction to Database Systems](#1-introduction-to-database-systems)
2. [Evolution of Database Systems](#2-evolution-of-database-systems)
3. [File Systems vs Database Systems](#3-file-systems-vs-database-systems)
4. [Characteristics of a DBMS](#4-characteristics-of-a-dbms)
5. [Advantages and Disadvantages of a DBMS](#5-advantages-and-disadvantages-of-a-dbms)
6. [Database Users](#6-database-users)
7. [The Database Administrator (DBA)](#7-the-database-administrator-dba)
8. [Database System Architecture](#8-database-system-architecture)
9. [The Three-Schema Architecture](#9-the-three-schema-architecture)
10. [Data Independence](#10-data-independence)
11. [Database Languages (DDL, DML, DCL, TCL, DQL)](#11-database-languages)
12. [Data Models](#12-data-models)
13. [The Entity–Relationship (ER) Model](#13-the-entityrelationship-er-model)
14. [The Enhanced ER (EER) Model](#14-the-enhanced-er-eer-model)
15. [ER-to-Relational Mapping](#15-er-to-relational-mapping)
16. [The Relational Model](#16-the-relational-model)
17. [Relational Algebra & Relational Calculus](#17-relational-algebra--relational-calculus)

**Part 2 — SQL & Integrity** *(forthcoming)*: SQL fundamentals, DDL, DML, DCL, TCL, constraints, keys, integrity constraints.

**Part 3 — Design Theory** *(forthcoming)*: functional / multivalued / join dependencies, Armstrong's axioms, attribute closure, candidate-key finding, canonical cover, lossless decomposition, dependency preservation, 1NF→BCNF→4NF→5NF.

**Part 4 — Transactions & Concurrency** *(forthcoming)*: transactions, ACID, transaction states, schedules, conflict & view serializability, recoverability, lock-based protocols, 2PL, timestamp ordering, validation, deadlocks.

**Part 5 — Recovery & Storage** *(forthcoming)*: log-based recovery, ARIES, shadow paging, checkpoints, buffer management, storage management, file organization.

**Part 6 — Indexing & Query Processing** *(forthcoming)*: indexing, B-trees, B+ trees, hash indexing, query processing, query optimization, cost estimation, join algorithms, external sort.

**Part 7 — Programmability** *(forthcoming)*: views, materialized views, triggers, stored procedures, functions, cursors.

**Part 8 — Beyond the Relational Core** *(forthcoming)*: NoSQL, CAP theorem, BASE, distributed/parallel databases, data warehousing, OLTP vs OLAP, data mining basics, security/authorization/authentication/encryption, backup/replication/sharding/partitioning, cloud databases, NewSQL, in-memory, graph, time-series, vector databases, modern trends.

**Part 9 — Vendor Internals & Case Studies** *(forthcoming)*: PostgreSQL, MySQL, Oracle, SQL Server, MongoDB, Cassandra, Redis internals; 15 design case studies.

**Part 10 — Revision** *(forthcoming)*: tricky-question bank, cheat sheets, formula sheets, glossary, 100/50/50/50 question sets, mnemonics.

---

# Part 1 — Foundations

---

## 1. Introduction to Database Systems

### 1.1 What we are actually talking about

Strip away the vocabulary and a database is one idea: **a shared, persistent, structured collection of facts, plus a body of software whose entire job is to keep those facts correct, consistent, and reachable while many people and programs use them at once.** Everything in this course is a consequence of taking that one sentence seriously.

Three terms get conflated constantly, so pin them down early:

| Term | Precise meaning | Analogy |
|------|-----------------|---------|
| **Data** | Raw, uninterpreted symbols. `42`, `'Mumbai'`, `2024-01-15`. | Ink on a page. |
| **Database** | A self-describing, organized collection of *related* data with a known structure. | The bound book. |
| **DBMS** | The software layer that defines, stores, retrieves, protects, and manages concurrent access to one or more databases. | The librarian + the library's rules. |
| **Database system** | DBMS + the database(s) + the applications + the people. | The whole library institution. |

> **Note.** "Self-describing" is doing real work in that definition. A DBMS stores not only your data but also a *description of the structure* of that data — the **catalog** or **data dictionary** (table names, column types, constraints, indexes). This is the structural difference from a pile of files, and we return to it in §3. (Elmasri & Navathe, *Fundamentals of Database Systems*, on the self-describing nature of the database approach.)

### 1.2 Why this exists at all — the first-principles motivation

Imagine you must keep track of every student, course, and enrollment for a university, and you reach for the obvious tool: files. A C or Python program opens `students.dat`, parses it, does its work, writes it back. For a week this is fine. Then reality arrives:

- The registrar's office and the fees office both write programs against the same file, in different languages, with subtly different ideas of what a "record" looks like.
- A student appears in `students.dat` with department `"CSE"` and in `dept.dat` the department is spelled `"CS"`. Which is right? Nobody knows.
- Two clerks save the file at the same time; one overwrites the other; an enrollment vanishes.
- The disk fills mid-write and you are left with half a file.
- A new requirement — "list students with GPA > 8 who have not paid fees" — needs a new program written from scratch, because the old programs hard-coded both the file format *and* the access logic.

Every one of these failures is a *category* of problem, and the DBMS is the historical answer to all of them simultaneously:

- **Redundancy & inconsistency** → controlled, ideally eliminated, by central schema design (this is the deep "why" behind [normalization](#part-3--design-theory-forthcoming)).
- **Difficulty of access** → solved by a declarative [query language](#11-database-languages) (you say *what* you want, not *how* to fetch it).
- **Data isolation** (data scattered across incompatible formats) → solved by a single integrated catalog.
- **Integrity problems** → solved by [integrity constraints](#part-2--sql--integrity-forthcoming) the system enforces, not the application.
- **Atomicity / crash failures** → solved by [transactions](#part-4--transactions--concurrency-forthcoming) and [recovery](#part-5--recovery--storage-forthcoming).
- **Concurrent-access anomalies** → solved by [concurrency control](#part-4--transactions--concurrency-forthcoming).
- **Security** → solved by an [authorization](#part-8--beyond-the-relational-core-forthcoming) system.

This list — the "purpose of a database system" — is essentially the opening argument of Silberschatz, Korth & Sudarshan's *Database System Concepts*, and it is worth memorizing because **most DBMS exam and interview questions are, in disguise, asking which of these problems a given feature solves.**

### 1.3 A small concrete example

The same fact — "Alice (roll 101) is enrolled in CS305" — looks like this in three worlds:

```text
File world (CSV, two unrelated files):
  students.csv:   101,Alice,CSE,8.7
  enroll.csv:     101,CS305,2024

Relational world (normalized, related by key):
  Student(roll=101, name='Alice', dept='CSE', gpa=8.7)
  Enrollment(roll=101, course='CS305', year=2024)   -- roll is a FOREIGN KEY → Student
```

```sql
-- The query that was a "write a new program" problem in the file world
-- is one declarative statement here:
SELECT s.name, e.course
FROM   Student    AS s
JOIN   Enrollment AS e ON e.roll = s.roll
WHERE  s.gpa > 8.0;
```

The DBMS *figures out* how to execute that join efficiently. You never wrote a loop. That gap — between *what* and *how* — is the productivity revolution databases delivered, and it is no accident that it arrived with the [relational model](#16-the-relational-model).

### 1.4 Where you meet databases (applications)

Banking ledgers, airline/railway reservations, e-commerce catalogs and carts, university records, telecom call-detail records, social-graph storage, healthcare/EHR systems, search-engine and recommendation backends, blockchain state stores, and the metadata layer of nearly every cloud service. The common thread: **shared state that must survive crashes, stay consistent under concurrency, and be queryable.**

---

#### Interview Questions — Introduction

##### EASY — *Define data, information, database, and DBMS.* (≈2 min)

**Answer.** *Data* are raw uninterpreted facts; *information* is data processed into a meaningful, usable form; a *database* is an organized, self-describing collection of related data; a *DBMS* is the software that creates, manages, and controls access to databases.

*Common mistake:* using "database" and "DBMS" interchangeably — the DBMS is the *engine*; the database is the *content*. MySQL/PostgreSQL/Oracle are DBMSs; `university_db` is a database.

##### MEDIUM — *List the major problems with the file-processing approach that a DBMS solves.* (≈4 min)

**Answer.** Data redundancy and inconsistency; difficulty accessing data (every new query needs new code); data isolation across incompatible formats; integrity problems pushed into application code; atomicity failures on crashes; concurrent-update anomalies; and weak/ad-hoc security. The DBMS centralizes structure, declarative access, constraint enforcement, transactions, concurrency control, recovery, and authorization.

*Interview tip:* don't just recite the list — for each problem, name the *DBMS feature* that answers it. That demonstrates you understand cause and cure, which is exactly what §1.2 sets up.

##### HARD — *A startup says "we'll just use JSON files on disk, it's simpler." When is that actually defensible, and where does it break?* (≈6–8 min)

**Answer.** It is defensible when: the dataset is small and fits in memory, there is effectively one writer, durability requirements are loose, and access patterns are fixed and simple (e.g., a single config file, a static site's content). It breaks the moment you need *any* of: concurrent writers (you now must build your own locking and crash recovery — i.e., reinvent a DBMS, badly), declarative ad-hoc queries (you'll write bespoke scan code repeatedly), referential integrity across files, or partial-write safety on crash. The honest framing for an interviewer: "a DBMS is an amortized investment — you pay setup complexity up front to avoid building atomicity, concurrency, indexing, and recovery yourself later." This is the same trade-off SQLite's own documentation makes when it positions itself as a replacement for `fopen()`, not as a replacement for a client–server RDBMS.

---

## 2. Evolution of Database Systems

> History here is not decoration. The reason the relational model *looks the way it does* is that it was a deliberate reaction against the two models that preceded it. You cannot fully appreciate "why keys, why no pointers" without seeing what came before.

### 2.1 The pre-database era: flat files (1950s–60s)

Data lived in sequential files on tape, then disk. Applications and data structure were welded together. Every change to the file layout meant rewriting programs. This is the world §1.2 describes.

### 2.2 The hierarchical model — IBM IMS (late 1960s)

IBM's **Information Management System (IMS)**, built around 1966–1968 in connection with NASA's Apollo program, organized data as a **tree**: each record has exactly one parent (a 1\:N parent–child link). Navigation was *procedural* — you followed parent/child pointers.

```text
        DEPARTMENT
        /        \
   EMPLOYEE     PROJECT
      |
  DEPENDENT
```

- **Strength:** very fast for queries that follow the tree's natural shape (get a department, then its employees).
- **Fatal weakness:** many-to-many relationships don't fit a tree, so they were faked with duplicated subtrees → redundancy. And the application had to *know the physical navigation path*.

IMS is not a museum piece — it still runs core banking and reservation workloads today, which is itself a lesson in how durable infrastructure becomes.

### 2.3 The network model — CODASYL / DBTG (1969–1971)

**Charles Bachman**'s work and the **CODASYL Data Base Task Group** report generalized the tree to a **graph**: a record could participate in multiple "sets" (owner–member relationships), so a record could have many parents. This handled M\:N better than hierarchies. Bachman received the **1973 Turing Award** for this work — the first Turing Award given for database work.

- **Strength:** more flexible than hierarchical; efficient pointer-following.
- **Weakness:** *even more* procedural. The programmer manually navigated "currency pointers" (`FIND`, `GET`, `FIND NEXT WITHIN SET`). Changing the structure broke programs. The mental model was a pointer-chasing maze.

> **The crucial pattern.** Both hierarchical and network models tied logical data to physical access paths. To get data you navigated pointers you had to know about. This *physical-data-dependence* is precisely the chain Codd set out to break.

### 2.4 The relational revolution — Codd (1970)

**Edgar F. Codd**, a mathematician at IBM San Jose, published *"A Relational Model of Data for Large Shared Data Banks"* in *Communications of the ACM* (Vol. 13, No. 6, June 1970). The radical proposals:

1. Represent **all** data as **relations** (tables) — sets of tuples — and nothing else. No visible pointers.
2. Relate data by **values** (shared key values), not by physical links. To connect a student to an enrollment, you match `roll` values; you do not follow an address.
3. Give users a **declarative**, set-oriented language grounded in **first-order logic and set theory** (this becomes [relational algebra and calculus](#17-relational-algebra--relational-calculus)).

The payoff is **data independence**: because users manipulate logical relations and never physical structures, the storage engine can change indexes, reorganize files, and add access paths *without breaking a single query*. Codd received the **1981 Turing Award** for the relational model.

IBM's research project **System R** (1974 onward) proved the model could be made fast and introduced **SEQUEL**, later renamed **SQL**. In parallel, **Michael Stonebraker** and Eugene Wong built **INGRES** at UC Berkeley (with the QUEL language); INGRES's academic lineage led directly to **POSTGRES → PostgreSQL**. Larry Ellison's company commercialized a relational system as **Oracle** (one of the first commercially shipped relational DBMSs).

### 2.5 Standardization and the modern branching (1980s →)

SQL was standardized by **ANSI in 1986** and **ISO in 1987**, with major revisions roughly every few years (SQL-92, SQL:1999 adding recursion and triggers, SQL:2003 adding window functions and XML, SQL:2016 adding JSON and row-pattern matching, etc.).

From the late 1990s, two pressures cracked the "relational is the only answer" consensus:

- **Object-oriented / object-relational** systems tried to close the "impedance mismatch" between OO programs and tables (PostgreSQL's extensibility is partly this lineage).
- **The web-scale era (≈2007–2010)** produced **NoSQL** — key-value (Dynamo), document (MongoDB, CouchDB), wide-column (Bigtable, Cassandra, HBase), and graph (Neo4j) stores — trading some of the relational guarantees (notably strong consistency and joins) for horizontal scalability and flexible schemas, governed by the [CAP theorem](#part-8--beyond-the-relational-core-forthcoming).
- **NewSQL** (Google Spanner, CockroachDB, VoltDB) then tried to reclaim ACID + SQL *at* horizontal scale, arguing the trade-off NoSQL accepted was not fundamental.

### 2.6 Timeline at a glance

```text
1960s        1970        1974        1976         1979       1986/87      ~2007→        ~2012→
  |           |           |           |            |            |            |             |
Flat/IMS   Codd's     System R    Chen's ER     Oracle      SQL std    NoSQL wave    NewSQL/cloud
hierarchy  rel. model SEQUEL/SQL  model paper   (commercial) ANSI/ISO  (CAP-driven)  (Spanner etc.)
& CODASYL  (CACM)     INGRES/QUEL
network
```

---

#### Interview Questions — Evolution

##### EASY — *Name the three classical data models in historical order.* (≈1 min)

Hierarchical (IMS, tree), then network (CODASYL, graph), then relational (Codd, tables related by value).

##### MEDIUM — *Why did the relational model displace hierarchical and network models?* (≈4 min)

Because both predecessors tied logical data to *physical access paths* — programmers navigated pointers and had to know the physical structure, so any structural change broke programs (no physical data independence), and many-to-many relationships were awkward. Codd's model relates data by *values*, exposes only logical relations, and offers a *declarative* language, delivering data independence and dramatically reducing application coupling. The cost — the system must now plan query execution — turned out to be worth paying.

##### HARD — *NoSQL was once pitched as "the death of SQL." Two decades on, what actually happened, and why?* (≈6–8 min)

**Answer.** The "death of SQL" framing was wrong; the durable lesson was *specialization*. NoSQL correctly identified that the strict relational + strong-consistency package is overkill (and a scaling bottleneck) for some workloads — high-write-volume, schema-fluid, geographically distributed data where eventual consistency is acceptable. But three things happened: (1) relational systems absorbed the genuinely good NoSQL ideas — PostgreSQL and MySQL added first-class JSON types and indexing, reclaiming the schema-flexibility argument; (2) NoSQL systems re-added the things they'd dropped because users missed them — secondary indexes, transactions (MongoDB added multi-document ACID transactions), and SQL-like query layers; and (3) NewSQL (Spanner, CockroachDB) demonstrated that ACID + SQL at horizontal scale was *engineering-hard but not impossible*, undermining the claim that the trade-off was fundamental. The mature 2020s position is **polyglot persistence**: pick the store per workload, and SQL remains the default for transactional, integrity-critical data because the relational guarantees are *expensive to rebuild correctly* in application code — exactly the §1.2 argument, now battle-tested.

---

## 3. File Systems vs Database Systems

This is the single most asked comparison in DBMS interviews, and the temptation is to memorize a table. Don't — *derive* it. Every row of the table is one of the §1.2 problems.

### 3.1 The core distinction

In **file processing**, the *structure of the data* and the *logic to access it* live inside each application program. In a **database system**, the structure lives in the DBMS's catalog and access goes through a declarative interface. The DBMS is *self-describing* and *program–data independent*; the file system is neither.

### 3.2 The comparison, with the *reason* for each row

| Dimension | File-Processing System | Database System | The underlying reason |
|-----------|------------------------|-----------------|------------------------|
| Structure description | Embedded in each program | Stored centrally in the catalog | Self-describing nature → independence |
| Program–data dependence | High (format change → recompile) | Low ([data independence](#10-data-independence)) | Logical/physical separation |
| Redundancy | High (each app keeps its own copy) | Controlled / minimized | Central schema design |
| Consistency | Hard to enforce | Enforced by constraints | Integrity constraints |
| Querying | Write a new program each time | Declarative ad-hoc queries | Query language + optimizer |
| Concurrency | Manual/none; corruption likely | Managed (locks, MVCC) | Concurrency control |
| Atomicity on crash | App's problem; partial writes | All-or-nothing transactions | Recovery + logging |
| Security | Coarse (OS file permissions) | Fine-grained (per-table/column/row) | Authorization subsystem |
| Data sharing | Awkward across apps | Native, multi-user | The whole point |
| Setup cost & overhead | Low | Higher (the trade-off) | You pay for the guarantees |

> **Important note.** The last row is the honest one. A DBMS is *not* free — it adds CPU, memory, licensing, and administrative overhead. The right question is never "DBMS or files?" in the abstract but "do my problems include redundancy, concurrency, integrity, recovery, or ad-hoc querying?" If yes, the DBMS amortizes; if genuinely no, files (or SQLite, the middle ground) win.

### 3.3 The middle ground worth knowing

SQLite is instructive precisely because it blurs this line: it is a full relational engine (ACID, SQL, B-trees) embedded as a *library* writing to a *single file*, with no server. Its own marketing line is that it competes with `fopen()`, not with PostgreSQL — i.e., it gives you the database guarantees at the file system's deployment simplicity. Knowing this prevents the false binary in interviews.

---

#### Interview Questions — File vs Database

##### EASY — *Give two concrete drawbacks of file systems that a DBMS removes.* (≈2 min)

Uncontrolled redundancy/inconsistency, and the inability to do ad-hoc queries without writing new programs. (Either of: poor concurrency, no atomic crash recovery, weak security also accepted.)

##### MEDIUM — *Explain "program–data dependence" with an example.* (≈4 min)

In a file system, a COBOL/C program contains the record layout (offsets, field widths) in its code. If you add a phone-number field, every program that reads that file must be edited and recompiled, even ones that don't use phone numbers — they still parse the changed layout. In a DBMS, the layout is in the catalog; adding a column (`ALTER TABLE ... ADD COLUMN`) leaves existing queries untouched. That decoupling is *logical data independence* (§10).

##### HARD — *Is a key-value store like Redis "a database" or "a file system replacement"? Defend your classification.* (≈6 min)

It's a database, but a deliberately minimal one along several of the §3 dimensions. It provides concurrency control (single-threaded command execution serializes access), optional durability (RDB snapshots + AOF logging), and a query/command interface — so it is *self-describing-enough* and *program–data independent* in that clients don't know Redis's internal memory layout. But it intentionally drops rich querying (no joins, limited secondary indexing), strong relational integrity, and (by default) strict durability, in exchange for sub-millisecond in-memory speed. The honest classification: it's a database optimized for a narrow point in the trade-off space (latency-critical caching, counters, queues), not a file replacement and not a general RDBMS. The interviewer is testing whether you treat "database" as a binary label or as a *bundle of guarantees you can buy à la carte*.

---

## 4. Characteristics of a DBMS

These are the defining properties that make something *a DBMS* rather than a glorified file. Each is a direct consequence of the §1.2 motivation.

1. **Self-describing nature.** The catalog/data dictionary stores metadata (schemas, types, constraints). The database describes itself; tools can introspect it (`information_schema` in standard SQL, `pg_catalog` in PostgreSQL, `USER_TABLES`/`ALL_TAB_COLUMNS` in Oracle).
2. **Insulation between programs and data (program–data independence).** Storage changes don't ripple into applications. (§10.)
3. **Data abstraction.** Users see a conceptual view; physical detail is hidden behind the [three-schema architecture](#9-the-three-schema-architecture).
4. **Support for multiple views.** Different users see different tailored slices of the same data (§9, external schemas).
5. **Multi-user concurrent access with control.** Many transactions run "simultaneously" with the *illusion* of running alone (serializability — Part 4).
6. **Transaction management.** ACID guarantees (Part 4).
7. **Integrity and constraint enforcement.** Keys, foreign keys, checks — enforced by the engine, not the app.
8. **Security and authorization.** Fine-grained `GRANT`/`REVOKE`.
9. **Backup and recovery.** The system can restore a consistent state after failure (Part 5).

> **Mnemonic.** *"SIMV-TICS B"* is ugly; better to remember the *causal chain*: self-describing → abstraction → views; multi-user → transactions → integrity → security → recovery. Memorize the story, not the acronym.

---

#### Interview Questions — Characteristics

##### EASY — *What is the data dictionary / catalog?* (≈2 min)

It's the DBMS's store of *metadata* — descriptions of tables, columns, types, constraints, indexes, users, and privileges. It's what makes the database self-describing. In ANSI SQL you query it via `INFORMATION_SCHEMA`.

##### MEDIUM — *Why is "the DBMS enforces integrity, not the application" considered a strength?* (≈4 min)

Because integrity rules placed in application code are only as reliable as *every* application that touches the data — one buggy or forgotten path and the invariant breaks. Putting `FOREIGN KEY`, `CHECK`, and `NOT NULL` in the schema makes the rule *unconditional*: the engine rejects any violating write from any client in any language, including a DBA typing raw SQL. It centralizes truth and removes a whole class of "we forgot to validate here" bugs.

---

## 5. Advantages and Disadvantages of a DBMS

Balanced honesty matters here; interviewers notice candidates who only know the upside.

### 5.1 Advantages

- **Controlled redundancy** and resulting consistency.
- **Data sharing** across users/applications with a single source of truth.
- **Enforced standards** (naming, formats, access) via the central schema.
- **Integrity and security** enforced uniformly.
- **Backup/recovery** as a built-in service.
- **Faster development** of new applications (declarative queries, no bespoke access code).
- **Data independence** isolating apps from storage change.

### 5.2 Disadvantages / costs

- **Cost & complexity.** Licensing (Oracle/SQL Server can be expensive), powerful hardware, and skilled DBAs.
- **Overhead.** General-purpose machinery (locking, logging, optimization) costs CPU/memory; a hand-tuned file format can beat it for a single narrow workload.
- **Single point of failure / centralization risk.** If the database is down, *everything* depending on it is down — mitigated, not eliminated, by replication (Part 8).
- **Migration & lock-in.** Once schemas, stored procedures, and vendor-specific features accumulate, moving vendors is painful.
- **Impedance mismatch** with application object models (the gap that ORMs and object-relational features try to bridge).

> **Interview framing.** "When would you *not* use a DBMS?" is a real question. Good answers: tiny single-writer config data; throwaway scripts; bulk analytical scans over immutable data better served by columnar files (Parquet) on object storage; ultra-low-latency caches (Redis). The disadvantage list tells you exactly when the overhead isn't repaid.

---

## 6. Database Users

A DBMS serves several distinct human roles, and exam questions often ask you to match a role to its interface.

| User type | What they do | Typical interface |
|-----------|--------------|-------------------|
| **Naïve / end users** | Use canned application screens (ATM, booking app); never write SQL | Application UI |
| **Application programmers** | Write the programs the naïve users run; embed SQL via APIs | Host language + SQL (JDBC, ODBC, embedded SQL) |
| **Sophisticated users** | Analysts/scientists writing ad-hoc queries directly | SQL console, BI tools |
| **Specialized users** | Build complex apps with special data types (CAD, GIS, time-series) | Specialized languages/extensions |
| **DBA** | Administers the whole system (§7) | DDL/DCL, admin tools |

There is also the **database designer**, who gathers requirements and produces the conceptual/logical schema before the system goes live, and the **system analyst / system designer** who specifies requirements for the application programmers.

---

#### Interview Questions — Users

##### EASY — *Difference between a naïve user and a sophisticated user?* (≈2 min)

A naïve user interacts only through pre-built application interfaces and never writes queries (e.g., a bank teller using a screen). A sophisticated user writes their own ad-hoc SQL directly against the database (e.g., a data analyst).

##### MEDIUM — *Where does an application programmer's SQL "live," and how does it reach the engine?* (≈4 min)

It lives inside host-language code (Java, Python, C#). It reaches the engine through a database connectivity layer — a driver implementing a standard API such as **ODBC** or **JDBC**, or via embedded/precompiled SQL. The driver opens a connection, ships the SQL string (or a *prepared statement* with bind parameters) over the wire protocol to the server, and returns a result set. Using prepared/parameterized statements rather than string concatenation is also the primary defense against SQL injection — a point that bridges into security (Part 8).

---

## 7. The Database Administrator (DBA)

The DBA is the human (or team) with central control over both the data and the programs accessing it. The role is worth its own section because **a large fraction of "operational" interview questions are really DBA-responsibility questions.**

**Core responsibilities:**

1. **Schema definition** — the original conceptual schema and its evolution (`CREATE`/`ALTER`).
2. **Storage & access-method definition** — choosing physical structures, indexes, partitioning.
3. **Authorization & security** — granting/revoking privileges, defining roles, auditing.
4. **Integrity-constraint specification** — encoding business rules as constraints.
5. **Routine maintenance** — backups, restore drills, applying patches, capacity planning, monitoring.
6. **Performance tuning** — reading execution plans, adding/removing indexes, updating statistics, configuring the buffer pool.
7. **Liaison with users** — managing accounts, responding to requirements changes.

> **Note on the modern DBA.** In cloud-native shops the line between DBA and SRE/DevOps has blurred; managed services (Amazon RDS/Aurora, Azure SQL, Cloud SQL) automate backups, patching, and failover, so the human role shifts from "babysitting the box" toward schema design, query/index tuning, cost management, and reliability engineering. The *responsibilities* above persist; the *automation level* changed.

---

#### Interview Questions — DBA

##### EASY — *Name three DBA responsibilities.* (≈1 min)

Schema definition, authorization/security management, and backup/recovery (plus performance tuning, integrity specification — any three).

##### MEDIUM — *A query that ran in 50 ms last month now takes 30 s, with no code change. As DBA, what do you check first?* (≈5 min)

A structured answer earns the point: (1) Has data volume or distribution changed so the optimizer's **statistics are stale**? (`ANALYZE` / `UPDATE STATISTICS` to refresh.) (2) Look at the **execution plan** (`EXPLAIN`/`EXPLAIN ANALYZE`) — did it switch from index scan to sequential scan, or pick a bad join order? (3) Was an **index dropped** or invalidated, or is index bloat/fragmentation hurting? (4) Is there **lock contention or blocking** from concurrent transactions, or buffer-cache pressure causing disk reads that used to be cache hits? The discipline of "stats → plan → indexes → contention → resources" is what's being tested, not a single magic answer.

---

## 8. Database System Architecture

Before the famous three-schema picture (§9), understand the *component* architecture: what pieces actually sit inside a DBMS and how a query flows through them. This is the skeleton onto which Parts 4–6 hang.

### 8.1 The functional components

```text
        ┌──────────────────────────────────────────────────────────────┐
        │                      USERS / APPLICATIONS                      │
        │  naive users   app programmers   sophisticated users    DBA    │
        └───────┬──────────────┬──────────────────┬──────────────┬──────┘
                │              │                   │              │
        ┌───────▼──────┐ ┌─────▼───────┐  ┌────────▼──────┐ ┌─────▼──────┐
        │ App interfaces│ │ Embedded/   │  │ Query tools   │ │ Admin /    │
        │ (forms)       │ │ host+SQL    │  │ (interactive) │ │ DDL tools  │
        └───────┬───────┘ └─────┬───────┘  └────────┬──────┘ └─────┬──────┘
                └───────────────┴───────┬───────────┴──────────────┘
                                        │  SQL / requests
        ┌───────────────────────────────▼──────────────────────────────┐
        │                       QUERY PROCESSOR                          │
        │   DDL interpreter │ DML compiler │ Parser → Optimizer →        │
        │                                    Execution engine            │
        └───────────────────────────────┬──────────────────────────────┘
        ┌───────────────────────────────▼──────────────────────────────┐
        │                       STORAGE MANAGER                          │
        │  Authorization & integrity manager │ Transaction manager       │
        │  Buffer manager │ File manager │ Lock manager │ Recovery mgr    │
        └───────────────────────────────┬──────────────────────────────┘
        ┌───────────────────────────────▼──────────────────────────────┐
        │                          DISK STORAGE                          │
        │  Data files │ Data dictionary (catalog) │ Indices │ Log │      │
        │  Statistical data                                              │
        └────────────────────────────────────────────────────────────────┘
```

- **Query processor.** The DDL interpreter compiles schema definitions into catalog updates. The DML compiler/parser turns a query into an internal form, the **optimizer** chooses an efficient execution plan using catalog statistics (Part 6), and the **execution engine** runs it.
- **Storage manager.** Mediates between the high-level queries and the raw data on disk. Its sub-managers:
  - **Authorization & integrity manager** — checks privileges and constraints.
  - **Transaction manager** — ensures ACID, coordinating with…
  - **Lock manager** (concurrency) and **recovery manager** (durability/atomicity via logging).
  - **Buffer manager** — caches disk pages in memory; *the* performance-critical component (Part 5).
  - **File manager** — allocation and data-structure layout on disk.
- **Disk storage** holds the data files, the **catalog**, **indices**, the **write-ahead log**, and **statistics** the optimizer reads.

### 8.2 Physical deployment architectures

| Architecture | Description | Example |
|--------------|-------------|---------|
| **Centralized** | DBMS on one machine, users via terminals | Legacy single-server |
| **Client–Server** | Server holds the DBMS; clients connect over a protocol | PostgreSQL, MySQL, Oracle (typical) |
| **Two-tier** | Application talks directly to the DB server | Desktop app + DB |
| **Three-tier** | Client → application server → DB server | Most web apps (browser → app server → DB) |
| **Distributed** | Data partitioned/replicated across nodes | Cassandra, Spanner (Part 8) |

> **Note.** Three-tier dominates web systems because it isolates the database behind an application layer: the browser never holds DB credentials, business logic is centralized, and the DB connection pool is managed server-side. This separation is also a security boundary.

---

#### Interview Questions — Architecture

##### MEDIUM — *Trace what happens, component by component, when you run `SELECT name FROM Student WHERE roll = 101;`.* (≈5–6 min)

1. The SQL string reaches the **query processor**; the **parser** checks syntax and resolves `Student`/`name`/`roll` against the **catalog** (do they exist? right types? does the user have SELECT privilege — checked by the authorization manager?).
2. The **optimizer** considers plans: a sequential scan vs. an **index** lookup on `roll`. Using catalog **statistics** (table size, index selectivity) it estimates costs and picks, say, an index seek.
3. The **execution engine** runs the plan; it asks the **buffer manager** for the needed pages. If a page is cached, it's returned from memory; otherwise the **file manager** reads it from disk into the buffer pool.
4. Because this is a read, the **transaction manager**/lock manager apply the relevant isolation rules (e.g., MVCC snapshot in PostgreSQL — no shared-read locks needed).
5. The matching tuple's `name` is projected and the result set streamed back to the client. The point being tested: a query is *planned*, not just executed, and the storage manager — not the app — handles caching, locking, and I/O.

##### HARD — *Why is the buffer manager often called the most performance-critical component, and what policy decisions does it make?* (≈6–8 min)

Because the speed gap between RAM and disk (even SSD) is enormous, and *almost every* operation either hits or misses the buffer pool; a higher hit ratio directly multiplies throughput. The buffer manager decides: (1) **replacement policy** — which page to evict when the pool is full (LRU is naïve for databases because a single large sequential scan can flush hot pages — *sequential flooding* — so real systems use LRU-K, CLOCK, or scan-resistant variants like PostgreSQL's clock-sweep and dedicated ring buffers for big scans); (2) **prefetching** — reading ahead for sequential access; (3) **dirty-page write-back** ordering, which must respect **write-ahead logging** (the log record must hit disk *before* the data page, or recovery breaks — Part 5); and (4) **pinning** pages in use so they aren't evicted mid-operation. The depth signal here is connecting buffer eviction to *WAL ordering* and to *scan resistance*.

---

## 9. The Three-Schema Architecture

This is the conceptual heart of "what data independence buys you," proposed by the **ANSI/SPARC** committee in **1975**. The idea: separate the user's view of data from its conceptual organization, and both from its physical storage — three levels, two mappings.

```text
   ┌─────────────────────────────────────────────────────────────┐
   │  EXTERNAL LEVEL (Views)                                        │
   │  View A: (name, gpa)   View B: (roll, fees_due)   View C: ...  │   ← what each user sees
   └───────────────┬───────────────┬──────────────────────────────┘
                   │  external/conceptual mapping
   ┌───────────────▼──────────────────────────────────────────────┐
   │  CONCEPTUAL LEVEL (Logical schema)                             │
   │  Student(roll, name, dept, gpa)   Fees(roll, amount, paid)     │   ← the whole logical DB,
   │  Enrollment(roll, course, year)   + all constraints            │     community view, no physics
   └───────────────┬──────────────────────────────────────────────┘
                   │  conceptual/internal mapping
   ┌───────────────▼──────────────────────────────────────────────┐
   │  INTERNAL LEVEL (Physical schema)                              │
   │  B+-tree on roll; heap files; page layout; compression;        │   ← how bytes sit on disk
   │  block size; index structures                                  │
   └────────────────────────────────────────────────────────────────┘
```

- **External (view) level** — *many* schemas, each a tailored window for a user group; hides irrelevant or sensitive data. (A view exposing only `(name, gpa)` hides fees and department.)
- **Conceptual (logical) level** — *one* schema describing the entire database's entities, relationships, types, and constraints, with **no physical detail**. This is what the [relational model](#16-the-relational-model) and [ER design](#13-the-entityrelationship-er-model) operate at.
- **Internal (physical) level** — *one* schema describing how data is actually stored: file organization, indexes, compression, page format.

The two **mappings** are the magic: external↔conceptual and conceptual↔internal. As long as the DBMS maintains these mappings, you can change one level and only the mapping (not the levels above) needs adjusting — which is exactly [data independence](#10-data-independence).

> **Real-world anchor.** When you `CREATE VIEW honor_students AS SELECT name, gpa FROM Student WHERE gpa > 9;`, you are defining an *external schema*. When the DBA adds an index on `gpa`, that's an *internal schema* change. The view and every query using it keep working untouched — the architecture's promise made concrete.

---

#### Interview Questions — Three-Schema Architecture

##### EASY — *Name the three levels.* (≈1 min)

External (views), conceptual (logical schema), internal (physical schema).

##### MEDIUM — *At which level do constraints like `FOREIGN KEY` live, and why there?* (≈3 min)

At the **conceptual level**, because constraints describe *logical* truths about the whole community's data ("every enrollment must reference a real student") independent of who is viewing it (external) or how it's stored (internal). Putting them at the conceptual level means they hold for all views and survive any physical reorganization.

##### HARD — *Distinguish "schema" from "instance," and explain why the three-schema architecture is about schemas, not instances.* (≈5 min)

A **schema** is the *description/structure* (the column definitions, the design) — it changes rarely. An **instance** is the *actual data* at a moment in time — it changes with every insert/update/delete. (Analogy: schema is the class/type; instance is the object/value.) The three-schema architecture partitions the *description* into three layers of abstraction precisely so that the *structural* description can vary at one level without disturbing others; instances simply flow through whatever the current schemas and mappings dictate. Confusing the two ("the database changed" — schema or data?) is a classic viva slip.

---

## 10. Data Independence

Data independence is the *payoff* of the three-schema architecture, and Codd's original motivation (§2.4). It comes in two flavors, and you must keep them straight.

### 10.1 The two kinds

| | **Logical data independence** | **Physical data independence** |
|---|---|---|
| Definition | Ability to change the **conceptual schema** without altering **external schemas/applications** | Ability to change the **internal (physical) schema** without altering the **conceptual schema** |
| Example change | Add a column; split/merge a table; add an entity | Add/drop an index; change file organization; repartition; compress |
| Which mapping absorbs it | External/conceptual mapping | Conceptual/internal mapping |
| How hard to achieve | **Harder** — logical changes can ripple into views/apps that depend on the changed structure | **Easier** — physical changes are well-hidden by the optimizer |

> **The asymmetry is the exam point.** Physical data independence is largely *achieved* in practice — adding an index never breaks a query. Logical data independence is *harder*: if you split `Student` into `Student` and `StudentContact`, a view selecting both old columns still works *only if* the DBMS can recompose them via the mapping (e.g., redefine the view as a join). The closer an application is glued to the exact logical structure, the less logical independence it enjoys — which is why disciplined teams insulate apps behind views and stable APIs.

### 10.2 Concrete demonstration

```sql
-- Application depends on this view, never on the base tables:
CREATE VIEW StudentProfile AS
  SELECT roll, name, dept, gpa FROM Student;

-- LOGICAL change: DBA splits the table for normalization.
ALTER TABLE Student DROP COLUMN dept;          -- dept moves out
CREATE TABLE StudentDept (roll INT, dept VARCHAR(10));

-- Restore logical independence by REDEFINING the view to hide the change:
CREATE OR REPLACE VIEW StudentProfile AS
  SELECT s.roll, s.name, d.dept, s.gpa
  FROM   Student s JOIN StudentDept d ON d.roll = s.roll;
-- The application's query  SELECT * FROM StudentProfile  is UNCHANGED.
```

```sql
-- PHYSICAL change: pure optimization, zero impact on view or app.
CREATE INDEX idx_student_gpa ON Student(gpa);
```

---

#### Interview Questions — Data Independence

##### EASY — *Define physical data independence.* (≈2 min)

The capacity to change the physical/internal storage (indexes, file organization, partitioning) without having to change the conceptual schema or any application.

##### MEDIUM — *Why is logical data independence harder to achieve than physical?* (≈4 min)

Because applications and views are written against the *logical* structure (which tables exist, which columns they have), so a logical change can directly contradict what an application asked for, breaking it unless the external/conceptual mapping can be rewritten to reconstruct the old appearance. Physical changes, by contrast, are invisible above the conceptual level by design — the optimizer simply uses the new access path — so the conceptual schema (and everything above it) is automatically insulated. Independence is "free" downward (physical) and "earned" upward (logical).

##### HARD — *Modern microservices wrap each database behind a service API. How does that relate to data independence, and what does it trade off?* (≈6 min)

It is logical data independence *enforced at the architecture level*: by forbidding other services from touching the tables directly and routing all access through an API, the owning team can refactor its schema freely as long as the API contract holds — exactly the §10.1 "insulate behind a stable interface" principle, scaled to organizations. The trade-offs: (1) you lose cross-service joins and database-enforced referential integrity *across* service boundaries (integrity becomes the application's job again, partly re-incurring a §1.2 problem), (2) you pay network latency and serialization cost for what was once an in-database join, and (3) distributed transactions across services are hard (sagas, eventual consistency). So microservice data independence is real but *purchased* with weaker cross-service integrity and consistency — a recurring theme that the [CAP theorem](#part-8--beyond-the-relational-core-forthcoming) formalizes.

---

## 11. Database Languages

A DBMS exposes several sub-languages, traditionally grouped by *what they manipulate*. In SQL these are all syntactically one language, but the categories are conceptually distinct and heavily examined.

### 11.1 The categories

| Sub-language | Purpose | Core statements | Operates on |
|--------------|---------|-----------------|-------------|
| **DDL** — Data Definition | Define/alter the *schema* | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | Catalog (structure) |
| **DML** — Data Manipulation | Change/read *data* | `INSERT`, `UPDATE`, `DELETE`, `MERGE` (and `SELECT`) | Tuples (data) |
| **DQL** — Data Query | Retrieve data | `SELECT` | Tuples (read-only) |
| **DCL** — Data Control | Permissions | `GRANT`, `REVOKE` | Privileges |
| **TCL** — Transaction Control | Transaction boundaries | `COMMIT`, `ROLLBACK`, `SAVEPOINT`, `SET TRANSACTION` | Transaction state |

> **Note on classification disputes.** Textbooks disagree on details: many treat `SELECT` as part of DML (since it's a manipulation operation in Codd's sense); others carve it out as **DQL**. `TRUNCATE` is usually classed as **DDL** (it's a metadata-level operation that resets the table and typically can't be rolled back in many engines) even though it "removes data" — this is a favorite trap question, covered fully in the [tricky section](#part-10--revision-forthcoming). Treat these groupings as *useful conventions, not a standard*. The SQL standard itself does not formally use the DDL/DML/DCL/TCL taxonomy; it's pedagogical.

### 11.2 Declarative vs procedural

SQL's DQL is **declarative**: you state the desired result; the optimizer derives the procedure. This is the §2.4 breakthrough. Contrast the predecessors' **procedural** navigation (CODASYL's `FIND NEXT`). [Relational algebra](#17-relational-algebra--relational-calculus) is *procedural* (you specify an order of operations); [relational calculus](#17-relational-algebra--relational-calculus) is *declarative* — SQL is closer in spirit to the calculus, though it borrows operators from the algebra.

### 11.3 Examples across categories

```sql
-- DDL: define structure
CREATE TABLE Account (
    acc_no   INT PRIMARY KEY,
    holder   VARCHAR(100) NOT NULL,
    balance  NUMERIC(12,2) NOT NULL CHECK (balance >= 0)
);

-- DML / DQL: change and read data
INSERT INTO Account VALUES (1001, 'Alice', 5000.00);
UPDATE Account SET balance = balance - 200 WHERE acc_no = 1001;
SELECT acc_no, balance FROM Account WHERE balance > 1000;   -- DQL

-- TCL: make the change durable, or undo it
BEGIN;                              -- (PostgreSQL/MySQL); Oracle starts implicitly
  UPDATE Account SET balance = balance - 200 WHERE acc_no = 1001;
  UPDATE Account SET balance = balance + 200 WHERE acc_no = 1002;
COMMIT;                             -- both or neither (atomicity)

-- DCL: control who can do what
GRANT SELECT ON Account TO analyst_role;
REVOKE UPDATE ON Account FROM intern_user;
```

> **Vendor note.** `BEGIN`/`START TRANSACTION` exists in PostgreSQL and MySQL (InnoDB); Oracle has no explicit `BEGIN` for a transaction — a transaction starts implicitly with the first DML and ends at `COMMIT`/`ROLLBACK` (and DDL in Oracle causes an *implicit commit*, another classic trap). SQLite wraps each statement in an automatic transaction unless you open one explicitly.

---

#### Interview Questions — Database Languages

##### EASY — *Classify `CREATE`, `INSERT`, `GRANT`, `COMMIT`.* (≈1 min)

DDL, DML, DCL, TCL respectively.

##### MEDIUM — *Is `TRUNCATE` DDL or DML, and how does it differ from `DELETE`?* (≈4 min)

It's conventionally **DDL**. `DELETE` is a DML operation that removes rows one at a time, can carry a `WHERE` clause, fires row-level triggers, is fully logged, and is rollback-able within a transaction. `TRUNCATE` deallocates the table's data pages wholesale, can't filter rows, generally doesn't fire `DELETE` triggers, resets identity/auto-increment counters, and is minimally logged — making it far faster on large tables but blunt and (in many engines) effectively non-undoable. *Vendor nuance:* in PostgreSQL `TRUNCATE` **is** transactional and can be rolled back; in Oracle and SQL Server it implicitly commits / is not normally recoverable via rollback. The full `DELETE` vs `TRUNCATE` vs `DROP` table is built in Part 2.

##### HARD — *Why does Oracle issue an implicit COMMIT around DDL, and what bug does that cause for the unwary?* (≈5 min)

Oracle treats DDL as auto-committing: the moment you run `CREATE`/`ALTER`/`DROP`, Oracle commits any pending transaction *before* and *after* the DDL. The historical reason is that DDL changes the data dictionary, and Oracle's recovery/locking model for dictionary objects is simpler if such changes are isolated and immediately durable rather than tangled inside long user transactions. The bug it causes: a developer runs some DML, then runs a `CREATE TABLE` to stage results, expecting they can still `ROLLBACK` everything — but the implicit commit already made the earlier DML permanent. The portable lesson: don't interleave DDL inside a logical DML transaction if you rely on rollback, and know that this behavior differs sharply from PostgreSQL, where DDL is transactional and rollback-able.

---

## 12. Data Models

A **data model** is a collection of conceptual tools for describing data, relationships, semantics, and constraints. It is the *language in which a schema is written*. Choosing a data model is choosing what's easy to express and what's awkward.

### 12.1 The families

| Category | Models | What they emphasize |
|----------|--------|---------------------|
| **High-level / conceptual** | Entity–Relationship (ER), Enhanced ER | Closeness to how users think; used for *design* |
| **Representational / implementation** | Relational, Network, Hierarchical | A bridge users can grasp and machines can store |
| **Low-level / physical** | Internal record/page formats, indexes | How bytes sit on disk (internal schema) |
| **Self-describing / semi-structured** | JSON, XML, document models | Schema travels with the data; flexible shape |
| **Other** | Object-oriented, object-relational, graph, key-value, wide-column, vector | Specialized expressiveness |

### 12.2 The design pipeline (why ER then relational)

```text
 Requirements ──► CONCEPTUAL design ──► LOGICAL design ──► PHYSICAL design
   (English)        (ER / EER model)     (Relational model)   (indexes, files)
                    "what entities &       "tables, keys,       "B+-trees, page
                     relationships"         constraints"         layout, partitions"
```

You design *conceptually* in the ER model because it matches human thinking and is implementation-neutral; you then mechanically [map it to relations](#15-er-to-relational-mapping) for a relational DBMS; finally you choose physical structures. This separation is itself an application of the three-schema philosophy to the *design process*.

---

#### Interview Questions — Data Models

##### EASY — *What is a data model?* (≈2 min)

A set of concepts for describing the structure of a database — the data, their relationships, semantics, and constraints — i.e., the language in which schemas are expressed.

##### MEDIUM — *Why design in ER first and only then in the relational model?* (≈4 min)

Because the two serve different masters. The ER model is *conceptual* and human-centric: it lets designers and stakeholders agree on entities, attributes, and relationships without worrying about tables, foreign keys, or storage — minimizing miscommunication early, when mistakes are cheapest to fix. The relational model is *implementation-oriented*: precise, mathematically grounded, and directly storable. Designing conceptually first and then mapping mechanically to relations (§15) keeps the human-facing design clean while still producing a rigorous, normalizable schema. Skipping ER and "designing tables directly" tends to bake in structural mistakes that surface as anomalies later.

---

## 13. The Entity–Relationship (ER) Model

Introduced by **Peter Pin-Shan Chen** in *"The Entity-Relationship Model—Toward a Unified View of Data"* (*ACM Transactions on Database Systems*, Vol. 1, No. 1, March 1976), the ER model gives a small, intuitive vocabulary for conceptual design. It is *the* most-tested design topic.

### 13.1 The building blocks

- **Entity** — a distinguishable real-world object or concept (a specific student, a specific course). An **entity set** is the collection of all entities of a type (`STUDENT`). Drawn as a **rectangle**.
- **Attribute** — a property of an entity (name, gpa). Drawn as an **ellipse**. Variants:
  - **Key attribute** — uniquely identifies an entity (underlined).
  - **Composite** — decomposes into parts (`Name → First, Last`).
  - **Multivalued** — can hold a set (a person's phone numbers); double ellipse.
  - **Derived** — computable from others (age from DOB); dashed ellipse.
- **Relationship** — an association among entities (a student *enrolls in* a course). An **entity set** participates in a **relationship set**. Drawn as a **diamond**.
- **Weak entity** — an entity that cannot be identified by its own attributes alone and depends on an **owner/identifying entity** via an **identifying relationship**. Its key is a **partial (discriminator) key** combined with the owner's key. Drawn with **double rectangle**; identifying relationship with **double diamond**. (Classic example: `DEPENDENT` weak to `EMPLOYEE` — two employees may both have a dependent named "Sam".)

### 13.2 Structural constraints: cardinality and participation

- **Cardinality ratio** of a binary relationship: `1:1`, `1:N`, `N:1`, `M:N`.
- **Participation constraint:**
  - **Total** (existence dependency) — every entity *must* participate (drawn as a double line). Every `LOAN` must be related to a `CUSTOMER`.
  - **Partial** — participation is optional (single line).

These two together are the **(min, max)** notation: `(1,1)`, `(0,N)`, etc., where `min ≥ 1` means total participation.

### 13.3 A worked ER diagram (university)

```text
        ┌──────────┐                                  ┌──────────┐
   ─────┤ name     │                             ┌─────┤ title    │
        └────┬─────┘                             │     └──────────┘
   (roll)    │            M          N           │   (course_id)
  ╔══════════▼═╗      ╔════════╗            ╔════▼═════════╗
  ║  STUDENT   ╠══════╣ ENROLLS╠════════════║   COURSE     ║
  ╚════════════╝══════╚════╤═══╝            ╚══════════════╝
        ║                  │
        ║ (total)      ┌───▼────┐
        ║              │ year   │   ← attribute OF the relationship (descriptive attribute)
        ║              └────────┘
   ┌────▼────────┐   identifying
   ║ DEPENDENT   ║◇══ relationship ══►  (weak entity owned by STUDENT)
   ╚═════════════╝
   (partial key: dep_name)

  Legend:  rectangle = entity   double rectangle = weak entity
           diamond = relationship   ellipse = attribute
           double line ═══ = total participation
           M..N over ENROLLS = many-to-many cardinality
```

Reading it: a `STUDENT` *enrolls in* many `COURSE`s and a course has many students (`M:N`), and the *year* of enrollment is an attribute of the **relationship**, not of either entity — a subtlety beginners miss. `DEPENDENT` is a weak entity identified only in combination with its owning `STUDENT`.

### 13.4 Why descriptive attributes on relationships matter

The `year` of enrollment cannot sit on `STUDENT` (a student enrolls in many courses, in different years) nor on `COURSE` (many students, different years) — it belongs to the *pairing*. In an `M:N` relationship this is exactly the attribute that, on mapping, lands in the junction table (§15). Recognizing relationship attributes is a frequent design-interview discriminator.

---

#### Interview Questions — ER Model

##### EASY — *Differentiate an entity, an entity set, and an attribute.* (≈2 min)

An entity is one real-world thing (student #101). An entity set is the collection of all entities of the same type (all students). An attribute is a property describing entities (name, gpa).

##### MEDIUM — *What is a weak entity, and how is it identified?* (≈4 min)

A weak entity has no key of its own sufficient to identify it; it depends for identity on an owner (strong) entity through an *identifying relationship*. It carries a **partial key** (discriminator) that is unique only *within* a given owner. Its full identifier is the owner's primary key **plus** the partial key. Example: `DEPENDENT(dep_name)` is weak to `EMPLOYEE(ssn)`; its key is `(ssn, dep_name)`, because `dep_name` alone repeats across employees. Total participation in the identifying relationship is mandatory by definition — a dependent cannot exist without its employee.

##### MEDIUM — *Where does a descriptive attribute on an `M:N` relationship end up after mapping to tables?* (≈3 min)

In the **junction (associative) table** that represents the relationship. For `STUDENT —M:N— COURSE` with relationship attribute `year`, you create `Enrollment(roll, course_id, year)` with `(roll, course_id)` as the primary key and both columns as foreign keys. It cannot live on either entity table without introducing redundancy or being unrepresentable.

##### HARD — *You're modeling "a USER can FOLLOW many USERs." How do you ER-model and then relationally map a recursive/self M:N relationship, and what's the gotcha?* (≈6 min)

ER: a single entity set `USER` participates *twice* in one relationship set `FOLLOWS` — a **recursive (unary) relationship**, requiring **role names** to disambiguate the two participations (`follower` and `followee`). Mapping: create a junction table `Follows(follower_id, followee_id)` where *both* columns are foreign keys back to `User(user_id)`, with the pair as the primary key. The gotchas: (1) you must name the roles or the schema is ambiguous; (2) you usually want a `CHECK (follower_id <> followee_id)` to forbid self-follows; (3) directionality matters — `(A,B)` ≠ `(B,A)` — so it's an *ordered* pair, unlike a symmetric "friendship" relationship, which is the same structure but where you'd either store both directions or enforce a canonical ordering. Interviewers use this to see whether you handle self-referencing relationships and the symmetric-vs-directed distinction cleanly.

---

## 14. The Enhanced ER (EER) Model

As designs grew (especially with object-oriented influence in the 1980s), plain ER lacked vocabulary for "is-a" hierarchies and shared substructure. **EER** adds four concepts.

### 14.1 The additions

1. **Specialization / Generalization (is-a).** A superclass (`EMPLOYEE`) and subclasses (`MANAGER`, `ENGINEER`) sharing attributes via inheritance. *Specialization* is top-down (split a superclass into subclasses); *generalization* is bottom-up (unify common subclasses into a superclass). Drawn with a triangle labeled "ISA".
2. **Attribute/relationship inheritance.** Subclasses inherit all attributes and relationships of the superclass plus their own specific ones.
3. **Constraints on specialization:**
   - **Disjointness:** *disjoint (d)* — an entity belongs to at most one subclass; *overlapping (o)* — it may belong to several.
   - **Completeness:** *total* — every superclass entity must be in some subclass (double line); *partial* — it may belong to none.
4. **Categories / Union types (UNION).** A subclass whose members are a *union* of entities from *different* superclasses (e.g., `OWNER` = `PERSON` ∪ `COMPANY`). Drawn with a "∪" in a circle. (Contrast with shared subclasses from a single hierarchy.)
5. **Aggregation.** Treating a relationship (with its participating entities) as a higher-level entity so it can itself participate in another relationship — used when "a relationship among entities" must relate to a further entity.

### 14.2 Diagram of a generalization

```text
                ┌─────────────────────────────┐
                │          EMPLOYEE            │  (superclass: ssn, name, salary)
                └───────────────┬─────────────┘
                              ╱ ISA ╲   ← disjoint, total  (d, double line)
                  ┌──────────╱───────╲──────────┐
          ┌───────▼───────┐     ┌──────▼────────┐
          │   MANAGER     │     │   ENGINEER    │
          │ (+ bonus,     │     │ (+ specialty) │
          │  dept_managed)│     └───────────────┘
          └───────────────┘
   "every employee is exactly one of {manager, engineer}" = total + disjoint
```

### 14.3 Why it matters for mapping

The three classic strategies to map a generalization into tables (single-table, table-per-subclass, table-per-concrete-class) carry real trade-offs (NULLs vs joins vs duplication), covered in §15.4. EER is where conceptual modeling meets the awkward reality that relational tables have no native inheritance.

---

#### Interview Questions — EER

##### EASY — *Difference between specialization and generalization?* (≈2 min)

Same structure, opposite direction: specialization is top-down (defining subclasses of an existing superclass); generalization is bottom-up (recognizing a common superclass over existing entity types). Both produce an is-a hierarchy.

##### MEDIUM — *Explain disjoint vs overlapping and total vs partial with an example.* (≈4 min)

For `ACCOUNT` specialized into `SAVINGS` and `CURRENT`: **disjoint** means an account is exactly one type (no account is both) — overlapping would allow it to be both. **Total** means every account must be either savings or current (no "bare" account) — partial would permit an account belonging to neither subclass. The four combinations (disjoint-total, disjoint-partial, overlapping-total, overlapping-partial) each imply different validation and mapping choices.

##### HARD — *When would you use a category (union type) rather than a normal superclass, and why is it tricky to map?* (≈6 min)

Use a category when a single subclass's members are drawn from *several distinct superclasses that share no common superclass* — e.g., a `VEHICLE_OWNER` who may be either a `PERSON` or a `COMPANY`. A normal generalization assumes one superclass; a category models a *union* of unrelated types. It's tricky to map because the subclass's foreign key must reference *one of several different parent tables* depending on the member — relational FKs can't natively be "a key into table A *or* table B." The usual workarounds: a **surrogate key** generated for the union (each parent also stores this surrogate, so the category references one uniform key), or a **type discriminator + nullable FKs** (one FK column per possible parent, with a `type` column and a check that exactly one is non-null). Both are compromises; the difficulty is exactly why categories are the most-forgotten EER construct — and a good signal of design depth when handled cleanly.

---

## 15. ER-to-Relational Mapping

This is a *mechanical algorithm* — memorize the seven steps and you can convert any ER/EER diagram to a relational schema, which is both an exam staple and a common live-coding interview task.

### 15.1 The seven-step algorithm

1. **Strong (regular) entity → table.** One table per strong entity set; include all *simple* attributes (decompose composites into their parts); choose a primary key from a key attribute.
2. **Weak entity → table including owner's PK.** Create a table with the weak entity's attributes *plus* the owning entity's primary key as a foreign key; the primary key is `{owner PK + partial key}`. Set the FK to `ON DELETE CASCADE` (a weak entity can't outlive its owner).
3. **1:1 relationship → foreign key on one side.** Put the FK in the table of the entity with *total* participation (it can't have a NULL FK). If both total, you may merge into one table.
4. **1:N relationship → FK on the N side.** The entity on the "many" side gets a foreign key referencing the "one" side. (A department has many employees → `Employee.dept_id` references `Department`.) Any relationship attributes go to the N-side table too.
5. **M:N relationship → junction table.** Create a new table whose primary key is the combination of both participating entities' primary keys (each a foreign key), plus any *descriptive attributes* of the relationship.
6. **Multivalued attribute → its own table.** Create a table holding the attribute plus the owning entity's PK; primary key = `{owner PK + the attribute}`.
7. **N-ary relationship (degree ≥ 3) → table** with the primary keys of all participating entities as foreign keys, plus relationship attributes.

### 15.2 Worked example (the §13 university model)

```sql
-- Step 1: strong entities
CREATE TABLE Student (
    roll  INT PRIMARY KEY,
    name  VARCHAR(100) NOT NULL
);
CREATE TABLE Course (
    course_id VARCHAR(10) PRIMARY KEY,
    title     VARCHAR(150) NOT NULL
);

-- Step 5: M:N "Enrolls" with descriptive attribute "year" → junction table
CREATE TABLE Enrollment (
    roll      INT,
    course_id VARCHAR(10),
    year      INT NOT NULL,
    PRIMARY KEY (roll, course_id),
    FOREIGN KEY (roll)      REFERENCES Student(roll)    ON DELETE CASCADE,
    FOREIGN KEY (course_id) REFERENCES Course(course_id) ON DELETE CASCADE
);

-- Step 2: weak entity DEPENDENT owned by STUDENT
CREATE TABLE Dependent (
    roll      INT,
    dep_name  VARCHAR(100),
    relation  VARCHAR(30),
    PRIMARY KEY (roll, dep_name),                 -- owner PK + partial key
    FOREIGN KEY (roll) REFERENCES Student(roll) ON DELETE CASCADE
);
```

### 15.3 Why the FK goes on the N side (the intuition)

A foreign key is single-valued in a row. On the "N" side of a `1:N`, each entity relates to exactly *one* "1"-side entity, so a single FK column suffices. If you tried to put the relationship on the "1" side, one department row would need to reference *many* employees — impossible in a single-valued column without violating [first normal form](#part-3--design-theory-forthcoming). So the structure of the relationship *forces* the FK's placement. This "follow the single-valued side" reasoning is the durable takeaway, not the rote rule.

### 15.4 Mapping EER generalization (three options)

| Strategy | How | Pros | Cons |
|----------|-----|------|------|
| **Single table (one table for the whole hierarchy)** | One table with all sub/superclass attributes + a `type` discriminator | No joins; simplest queries | Many NULLs (subclass-specific cols are NULL for other types); weak constraints |
| **Table per subclass** | Superclass table + one table per subclass sharing the PK (FK to superclass) | Normalized, no NULLs | Queries need joins to assemble a full object |
| **Table per concrete class** | One independent table per (leaf) subclass, duplicating superclass columns | No joins for a single type | Duplication; querying "all employees" needs a `UNION` |

Choosing among these is a real performance/normalization trade-off (covered again under denormalization in Part 3 and ORM inheritance strategies in practice).

---

#### Interview Questions — ER-to-Relational Mapping

##### EASY — *Where does the foreign key go for a 1:N relationship?* (≈1 min)

On the "many" (N) side, referencing the "one" side.

##### MEDIUM — *Map a many-to-many relationship "Author writes Book (with attribute royalty_share)" to tables.* (≈4 min)

```sql
CREATE TABLE Author (author_id INT PRIMARY KEY, name VARCHAR(100));
CREATE TABLE Book   (isbn VARCHAR(13) PRIMARY KEY, title VARCHAR(200));
CREATE TABLE Writes (                       -- junction table
    author_id     INT,
    isbn          VARCHAR(13),
    royalty_share NUMERIC(4,3),             -- descriptive attribute of the relationship
    PRIMARY KEY (author_id, isbn),
    FOREIGN KEY (author_id) REFERENCES Author(author_id),
    FOREIGN KEY (isbn)      REFERENCES Book(isbn)
);
```
The composite PK `(author_id, isbn)` enforces that a given author–book pair appears once; `royalty_share` necessarily lives here because it's a property of the *pairing*.

##### HARD — *A 1:1 relationship between `Employee` and `ParkingSpace` where every employee may or may not have a space, but every space must belong to exactly one employee. Where does the FK go and why, and what constraint enforces 1:1?* (≈6 min)

Put the foreign key on the side with **total participation** — here `ParkingSpace`, since every space must belong to an employee (so `ParkingSpace.emp_id` is `NOT NULL`), whereas an employee may have no space (partial, so we avoid a nullable FK on `Employee`). To enforce *1:1* (not 1:N), add a **`UNIQUE` constraint** on `ParkingSpace.emp_id` — without it, the schema would permit one employee owning several spaces (1:N). So:
```sql
CREATE TABLE ParkingSpace (
    space_id INT PRIMARY KEY,
    emp_id   INT NOT NULL UNIQUE,            -- NOT NULL = total; UNIQUE = enforces 1:1
    FOREIGN KEY (emp_id) REFERENCES Employee(emp_id)
);
```
The depth signal: recognizing that a foreign key alone gives 1:N, and a *uniqueness* constraint is what collapses it to 1:1 — and tying placement to which side has total participation to dodge nullable FKs.

---

## 16. The Relational Model

Now we reach the model the rest of the course lives in. Everything above (ER design, mapping) exists to *produce* a good relational schema; everything below (SQL, normalization, transactions, indexing) operates *on* one.

### 16.1 The formal vocabulary

Codd defined the model in set-theoretic terms; the precise vocabulary is examined relentlessly:

| Formal term | Informal term | Definition |
|-------------|---------------|------------|
| **Relation** | Table | A set of tuples sharing the same attributes |
| **Tuple** | Row / record | An ordered\* member of a relation |
| **Attribute** | Column / field | A named component of a tuple |
| **Domain** | Type | The set of allowed atomic values for an attribute (e.g., `INTEGER`, `DATE`) |
| **Relation schema** | Table definition | `R(A1, A2, …, An)` — the structure |
| **Relation instance** | Table contents | The actual set of tuples at a moment |
| **Degree (arity)** | — | Number of attributes (columns) |
| **Cardinality** | — | Number of tuples (rows) |

\* In the *pure* model a relation is a **set**, so tuples are unordered and duplicate-free, and attribute order is irrelevant (they're accessed by name). **SQL deviates here**: SQL tables are **multisets (bags)** — duplicate rows are allowed unless a key or `DISTINCT` forbids them, and column order is significant in some contexts. This set-vs-bag gap is the root of many [tricky questions](#part-10--revision-forthcoming) (e.g., `UNION` vs `UNION ALL`).

### 16.2 The relational integrity rules (Codd)

1. **Domain constraint.** Every attribute value must be atomic and from the attribute's domain. (This is the essence of [first normal form](#part-3--design-theory-forthcoming): no repeating groups, no nested relations.)
2. **Key constraint (entity integrity).** Every relation has a primary key; **no part of a primary key may be NULL**. Rationale: a NULL primary-key component would mean a tuple you can't uniquely identify — a contradiction.
3. **Referential integrity.** A foreign-key value must either match an existing primary-key value in the referenced relation **or be wholly NULL**. Rationale: you can't reference a row that doesn't exist.

### 16.3 Keys — the precise hierarchy

This terminology is *the* most common viva failure point. Build it bottom-up:

```text
SUPER KEY ⊇ CANDIDATE KEY ⊇ PRIMARY KEY
   (any set        (minimal       (the one chosen
    that is         super key)     candidate key)
    unique)
```

| Key | Definition | Example on `Student(roll, email, name, dept)` |
|-----|------------|------------------------------------------------|
| **Super key** | Any attribute set that uniquely identifies a tuple | `{roll}`, `{roll, name}`, `{email, dept}`, `{roll, email, name}` … |
| **Candidate key** | A *minimal* super key (remove any attribute and uniqueness is lost) | `{roll}`, `{email}` |
| **Primary key** | The candidate key the designer *chooses* as the principal identifier | `{roll}` |
| **Alternate key** | Candidate keys *not* chosen as primary | `{email}` |
| **Composite key** | A key with more than one attribute | `(roll, course_id)` in `Enrollment` |
| **Foreign key** | An attribute set referencing another relation's PK (or candidate key) | `Enrollment.roll → Student.roll` |
| **Surrogate key** | A system-generated artificial key (no business meaning) | `id SERIAL` / `IDENTITY` / `AUTO_INCREMENT` |

> **The crisp distinctions interviewers want:**
> - **Super key vs candidate key:** every candidate key is a super key, but a super key with any redundant attribute is *not* candidate. Minimality is the discriminator.
> - **Candidate key vs primary key:** all candidate keys are equally valid identifiers; the primary key is just the *one we elected*. There can be many candidate keys but exactly one primary key per relation.
> - **Primary key vs unique key:** both enforce uniqueness, but a primary key also enforces `NOT NULL` and there is at most one per table; a `UNIQUE` constraint permits NULLs (and, per the SQL standard, *multiple* NULLs, since `NULL ≠ NULL`) and you can have several per table. (Full table in Part 2.)

### 16.4 Worked key-finding example

Given `R(A, B, C, D)` with functional dependencies (preview of Part 3) `A → B`, `B → C`, `C → D`: is `{A}` a candidate key? Compute the **attribute closure** `A⁺`: start `{A}`; `A→B` adds `B` → `{A,B}`; `B→C` adds `C` → `{A,B,C}`; `C→D` adds `D` → `{A,B,C,D}` = all attributes. Since `A⁺` = `R`, `{A}` is a super key, and since it's a single attribute it's trivially minimal → **`{A}` is a candidate key (and the natural primary key).** (The full closure/candidate-key algorithm with multiple candidate keys is in Part 3; this is the teaser that links keys to dependencies.)

### 16.5 The relational model as a table

```text
        Student  (relation schema: Student(roll, name, dept, gpa))
   ┌────────┬─────────┬───────┬──────┐    ← attributes (degree = 4)
   │ roll   │ name    │ dept  │ gpa  │
   ├────────┼─────────┼───────┼──────┤
   │ 101    │ Alice   │ CSE   │ 8.7  │ ┐
   │ 102    │ Bob     │ ECE   │ 7.9  │ ├ tuples (cardinality = 3)
   │ 103    │ Carol   │ CSE   │ 9.1  │ ┘
   └────────┴─────────┴───────┴──────┘
     ▲ domain of gpa = NUMERIC in [0,10]; every cell atomic (1NF)
     ▲ primary key {roll}: no two rows share it, none is NULL (entity integrity)
```

---

#### Interview Questions — Relational Model

##### EASY — *Define degree and cardinality of a relation.* (≈1 min)

Degree (arity) = number of attributes (columns). Cardinality = number of tuples (rows). Degree is a property of the *schema*; cardinality changes with the *instance*.

##### EASY — *State the three relational integrity rules.* (≈2 min)

Domain constraint (atomic values from the right domain), entity integrity (no primary-key component is NULL), and referential integrity (a foreign key matches an existing referenced key or is entirely NULL).

##### MEDIUM — *Difference between a candidate key and a super key, with an example.* (≈3 min)

A super key is *any* attribute set guaranteeing uniqueness; a candidate key is a *minimal* super key — drop any attribute and it stops being unique. On `Student(roll, email, name)`, `{roll, name}` is a super key (unique because `roll` is) but not candidate, since `{roll}` alone already suffices, so `name` is redundant. `{roll}` and `{email}` are candidate keys. Every candidate key is a super key; not every super key is candidate.

##### MEDIUM — *Why can't a primary-key column be NULL, but a UNIQUE column can?* (≈4 min)

Entity integrity demands every tuple be *identifiable* by its primary key; a NULL means "unknown/inapplicable," so a NULL key component would yield a row you cannot reliably distinguish from another — defeating the key's purpose. A `UNIQUE` constraint exists only to forbid *duplicate non-null values*; since `NULL = NULL` evaluates to *unknown* (not true) under SQL's three-valued logic, two NULLs aren't considered "equal," so the standard permits multiple NULLs in a unique column. *Vendor nuance:* SQL Server historically allows only a *single* NULL in a unique index (deviating from the standard), while PostgreSQL, MySQL, and Oracle allow multiple — a real portability trap.

##### HARD — *The pure relational model says a relation is a set; SQL tables are multisets. Name three concrete consequences of that gap.* (≈6–8 min)

(1) **Duplicate rows.** A pure relation can't contain duplicates; a SQL table can (unless a key forbids it), so `SELECT dept FROM Student` may return `CSE` twice — you need `DISTINCT` to recover set semantics, and `SELECT COUNT(*)` vs `COUNT(DISTINCT dept)` diverge. (2) **`UNION` vs `UNION ALL`.** `UNION` enforces set semantics by deduplicating (and pays a sort/hash cost to do so); `UNION ALL` keeps multiset semantics and is cheaper — the difference is *only* meaningful because SQL is a bag. (3) **Optimizer freedom and ordering.** Because a relation is unordered, `SELECT` results have *no guaranteed order* without `ORDER BY`; relying on "natural" order is a bug, and the optimizer may reorder/deduplicate operations differently for bag vs set operators. A deeper fourth point: aggregate correctness — `AVG`, `SUM`, and `COUNT(*)` depend on multiset cardinality, so accidental duplicates from a careless join silently inflate sums, one of the most common real-world data bugs. The interviewer is checking that you know SQL is *inspired by* but not *faithful to* the relational model, and that the deviation has teeth.

---

## 17. Relational Algebra & Relational Calculus

These are the formal query languages underlying SQL. Two reasons they matter beyond exams: (1) the **algebra is the optimizer's internal language** — SQL is translated into an algebra expression tree, then rewritten for efficiency (Part 6); (2) understanding the calculus clarifies *why* SQL is declarative.

### 17.1 Relational Algebra — a procedural language

RA takes one or two relations and produces a relation (closure property → operators compose). There are **six primitive (fundamental) operators** and several derived ones.

#### The fundamental operators

| Operator | Symbol | Meaning | SQL analogue |
|----------|--------|---------|--------------|
| **Selection** | σ (sigma) | Pick *rows* matching a predicate | `WHERE` |
| **Projection** | π (pi) | Pick *columns* (and dedupe — set!) | `SELECT DISTINCT cols` |
| **Union** | ∪ | Rows in either (union-compatible) | `UNION` |
| **Set difference** | − | Rows in first but not second | `EXCEPT` / `MINUS` |
| **Cartesian product** | × | Every pairing of rows | `CROSS JOIN` |
| **Rename** | ρ (rho) | Rename relation/attributes | `AS` |

> **Union compatibility:** for ∪ and −, both relations must have the *same degree* and *attribute domains in matching positions*. SQL relaxes the name requirement (matches by position) but enforces type compatibility.

#### Key derived operators

| Operator | Symbol | Defined as | SQL |
|----------|--------|-----------|-----|
| **Intersection** | ∩ | `R ∩ S = R − (R − S)` | `INTERSECT` |
| **Natural join** | ⋈ | `σ(matching common attrs)(R × S)`, dropping duplicate cols | `NATURAL JOIN` / `JOIN ... USING` |
| **Theta join** | ⋈θ | `σθ(R × S)` (join on arbitrary condition) | `JOIN ... ON θ` |
| **Division** | ÷ | "tuples in R related to *all* tuples in S" | (no single keyword; emulated) |

#### Worked algebra → the same SQL

For schemas `Student(roll, name, dept, gpa)` and `Enrollment(roll, course_id)`:

> "Names of CSE students enrolled in `CS305`."

```text
Relational algebra (one valid expression):

  π_name (
     σ_(dept = 'CSE' ∧ course_id = 'CS305') (
        Student ⋈_(Student.roll = Enrollment.roll) Enrollment
     )
  )
```

```sql
-- The equivalent SQL
SELECT DISTINCT s.name
FROM   Student    s
JOIN   Enrollment e ON e.roll = s.roll
WHERE  s.dept = 'CSE' AND e.course_id = 'CS305';
```

#### Why operator *order* matters — the optimizer's first lesson

The expression above first joins, then filters. An equivalent but *cheaper* expression pushes the selection *below* the join (**selection pushdown**), so fewer rows are joined:

```text
  π_name (
     ( σ_(dept='CSE') Student )  ⋈  ( σ_(course_id='CS305') Enrollment )
  )
```

Both yield the same answer (selection and join commute when the predicate references only one input) but the second materializes far smaller intermediate relations. This algebraic equivalence is *exactly* the rule a query optimizer applies (Part 6) — relational algebra isn't academic ceremony; it's the rewrite calculus your database runs on every query.

#### Division — the "for all" operator (the hard one)

`R ÷ S` returns tuples in `R` associated with *every* tuple in `S`. Canonical use: "students enrolled in **all** courses offered by the CSE department."

```text
   Enrollment(roll, course_id)  ÷  CSE_Courses(course_id)
     = { roll : for every course_id in CSE_Courses, (roll, course_id) ∈ Enrollment }
```

Division has no direct SQL keyword; it's expressed with **double negation** ("there is no CSE course that this student is *not* enrolled in") using `NOT EXISTS`, which is the single most elegant demonstration that SQL embodies the *calculus*:

```sql
SELECT s.roll
FROM   Student s
WHERE  NOT EXISTS (                         -- there is no...
    SELECT 1 FROM CSE_Courses c
    WHERE NOT EXISTS (                      -- ...CSE course such that...
        SELECT 1 FROM Enrollment e
        WHERE e.roll = s.roll AND e.course_id = c.course_id   -- ...the student isn't enrolled
    )
);
```

### 17.2 Relational Calculus — a declarative language

Where algebra says *how* (a sequence of operations), calculus says *what* (a logical description of the desired tuples). Two flavors:

- **Tuple Relational Calculus (TRC).** Variables range over *tuples*.
  `{ t | t ∈ Student ∧ t.gpa > 8 }` — "the set of tuples `t` from `Student` with gpa > 8."
- **Domain Relational Calculus (DRC).** Variables range over *domain values* (individual attribute values).
  `{ ⟨n⟩ | ∃ r, d, g ( ⟨r, n, d, g⟩ ∈ Student ∧ g > 8 ) }` — "the set of names `n` such that there exist values forming a Student tuple with gpa > 8."

Both use first-order logic: `∃` (exists), `∀` (for all), `∧ ∨ ¬`, and predicates.

#### Safety — a subtlety worth knowing

A calculus expression can be **unsafe** — describing an *infinite* result, e.g., `{ t | ¬(t ∈ Student) }` ("all tuples not in Student") which is unbounded. A **safe** expression restricts variables to values appearing in the database. SQL is designed to only express safe queries, which is part of why SQL is a *restricted, decidable* fragment rather than full first-order logic.

#### Codd's equivalence theorem

**Codd proved that relational algebra, safe tuple relational calculus, and safe domain relational calculus are equivalent in expressive power** — anything expressible in one is expressible in the others. This is the theoretical bedrock for calling a query language **"relationally complete."** SQL is relationally complete *and then some* (it adds aggregation, grouping, ordering, recursion — features beyond the basic algebra).

### 17.3 Algebra vs Calculus — the comparison

| | Relational Algebra | Relational Calculus |
|---|--------------------|--------------------|
| Nature | **Procedural** (specify operations + order) | **Declarative** (specify result properties) |
| Expresses | *How* to compute | *What* to retrieve |
| Closer to | Query optimizer's internal form | SQL's user-facing spirit |
| Variables | None (operates on whole relations) | Tuple vars (TRC) / domain vars (DRC) |
| Safety issue | None (always finite) | Can be unsafe (infinite) → restrict to safe |
| Expressive power | = safe calculus (Codd) | = algebra (Codd) |

---

#### Interview Questions — Relational Algebra & Calculus

##### EASY — *Which RA operator corresponds to SQL's `WHERE`, and which to column selection?* (≈1 min)

Selection (σ) corresponds to `WHERE` (it filters *rows*); projection (π) corresponds to choosing columns (`SELECT col1, col2`), and π additionally removes duplicates because algebra is set-based.

##### MEDIUM — *Write the relational algebra for "titles of all courses with no enrollments."* (≈4 min)

You need courses whose `course_id` does **not** appear in `Enrollment`:
```text
  π_title (
     Course ⋈ ( π_course_id(Course) − π_course_id(Enrollment) )
  )
```
i.e., subtract the set of enrolled course ids from all course ids (set difference), then join back to `Course` to fetch titles. In SQL:
```sql
SELECT title FROM Course
WHERE course_id NOT IN (SELECT course_id FROM Enrollment);
-- (or LEFT JOIN ... WHERE e.course_id IS NULL)
```

##### MEDIUM — *Why does projection in relational algebra remove duplicates, but SQL's `SELECT` does not?* (≈3 min)

Because RA relations are **sets**, so π by definition cannot produce duplicates — duplicate elimination is intrinsic. SQL tables are **multisets**, so `SELECT col` preserves duplicates for performance (deduplication requires an expensive sort or hash) and because users often *want* the duplicates (e.g., for `COUNT`/`AVG`). You opt into set semantics with `SELECT DISTINCT`. This is the §16.1 set-vs-bag gap surfacing again.

##### HARD — *Explain why relational division maps to a double-`NOT EXISTS` in SQL, deriving it from logic.* (≈7 min)

Division answers a **universally quantified** question: "find `x` such that for *all* `y` in `S`, the pair `(x, y)` is in `R`." SQL has no `FOR ALL` quantifier — it only has `EXISTS` (existential). But first-order logic gives the bridge: `∀y P(y)` is logically equivalent to `¬∃y ¬P(y)` ("for all y, P" = "there is no y for which not-P"). Applying it: "the student is enrolled in *all* CSE courses" = "there is *no* CSE course in which the student is *not* enrolled." Each negation becomes a `NOT EXISTS`, and the universal collapses into the nested existential of §17.1's query. The depth being tested is twofold: (1) recognizing division as universal quantification, and (2) knowing the `∀ = ¬∃¬` transformation that lets a purely existential language express it. As a bonus, mention the alternative *count-based* formulation — "group by student, having count of distinct matching courses = total number of CSE courses" — which is often faster than correlated `NOT EXISTS` in practice and is what you'd actually ship.

```sql
-- The count-based division (often the performant real-world choice):
SELECT e.roll
FROM   Enrollment e
JOIN   CSE_Courses c ON c.course_id = e.course_id
GROUP  BY e.roll
HAVING COUNT(DISTINCT e.course_id) = (SELECT COUNT(*) FROM CSE_Courses);
```

---

## Further Reading (applies to all of Part 1)

**Foundational papers**
- E. F. Codd, *"A Relational Model of Data for Large Shared Data Banks,"* Communications of the ACM, 13(6), 1970 — the founding document; read it once in full.
- P. P. Chen, *"The Entity-Relationship Model—Toward a Unified View of Data,"* ACM TODS, 1(1), 1976.

**Textbooks (the standard three)**
- Silberschatz, Korth & Sudarshan, *Database System Concepts* (the "Sailboat book"). Chapters 1–2, 6–7 cover Part 1's material; companion site at db-book.com.
- Elmasri & Navathe, *Fundamentals of Database Systems* — the most thorough on ER/EER and mapping (Chapters 3, 8, 9).
- Ramakrishnan & Gehrke, *Database Management Systems* ("the Cow book").
- C. J. Date, *An Introduction to Database Systems* — strongest on relational theory and the algebra/calculus equivalence.

**Free courses**
- CMU 15-445/645 *Database Systems* (Andy Pavlo) — lectures and notes are the gold standard for internals; openly available.
- MIT OCW 6.830 *Database Systems*.
- Stanford's database course materials (Jennifer Widom) — especially strong on relational algebra and design.
- NPTEL *Database Management System* (IIT lectures) — aligned to Indian university/GATE syllabi.

**Official documentation (for vendor notes)**
- PostgreSQL: postgresql.org/docs — see "SQL Language," "Data Definition," "Indexes."
- MySQL: dev.mysql.com/doc — Reference Manual, especially the InnoDB chapters.
- Oracle: docs.oracle.com — Database Concepts guide.
- SQL Server: learn.microsoft.com/sql.
- SQLite: sqlite.org/docs.html — note "Appropriate Uses For SQLite" for the file-vs-DB framing in §3.

---

### Key Takeaways from Part 1

1. **Everything is a reaction to file-system pain.** Every DBMS feature answers one of Codd/Silberschatz's seven file-processing problems (§1.2). When stuck on "why does X exist?", map X to its problem.
2. **The relational model won by removing pointers.** Relating data by *value* instead of physical link gave *data independence* — the property that lets storage evolve without breaking queries (§2.4, §10).
3. **Three-schema → data independence → maintainability.** External/conceptual/internal separation, with two mappings, is the structural reason applications survive change (§9–10). Physical independence is largely free; logical independence is earned by insulating behind views/APIs.
4. **Design conceptually (ER/EER), implement relationally.** Map via the seven-step algorithm; FK placement is forced by the single-valued side of a relationship (§13–15).
5. **Keys form a strict hierarchy:** super ⊇ candidate ⊇ primary, with minimality and choice as the discriminators (§16.3).
6. **SQL is a *bag*, the relational model is a *set*** — and almost every "tricky" SQL behavior traces back to that one deviation (§16.1, §17).
7. **Relational algebra is the optimizer's language;** the calculus explains SQL's declarativeness; Codd proved them equivalent — the foundation of "relational completeness" (§17).

---

> **End of Part 1.** Part 2 (SQL fundamentals, DDL/DML/DCL/TCL in depth, constraints, the full keys/integrity treatment with every comparison table) continues from here without repeating any content above. Tell me to proceed and I'll build it at this same depth — or reorder if you'd rather jump to Normalization or Transactions next.
