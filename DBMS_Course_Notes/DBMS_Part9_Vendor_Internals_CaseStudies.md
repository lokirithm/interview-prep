# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 9) — Vendor Internals & Design Case Studies

> **Continues from Part 8.** Parts 1–8 built the concepts; this part grounds them in **real systems** (how seven major engines actually implement those concepts) and in **real designs** (15 worked schema case studies). Section numbering continues from Part 8's §94, so PostgreSQL internals begin at **§95**.
>
> **Why internals matter for interviews.** Every engine implements the *same* textbook concepts — MVCC, WAL, B+ trees, locking, replication — but makes *different* concrete choices, and those differences are exactly what senior interviews probe ("how does PostgreSQL's MVCC differ from Oracle's?", "why does MySQL clustering matter for secondary indexes?"). This part is structured around the **distinctive design decision** of each engine — the one thing that explains most of its behavior.
>
> **A note on the case studies.** Mechanically producing full DDL + sample data + ten subsections for all 15 designs would be repetitive and add little. So three (**Library, E-commerce, Banking**) get full treatment as exemplars spanning the spectrum (simple / complex-relational / transactional), and the other twelve get a **compact, pattern-focused design** — core entities, the distinctive modeling challenge, key schema, and a signature query — which is where the actual interview value lives.

---

## 95. PostgreSQL Internals

**The distinctive decision: MVCC by keeping old row versions *in the table itself* (no undo log), plus a process-per-connection model and deep extensibility.**

### 95.1 Architecture

- **Process-based, not thread-based.** A supervisor process (`postmaster`) forks **one backend process per client connection**. This is robust (a crashing backend can't corrupt others' memory) but makes connections relatively heavyweight — hence connection pooling (PgBouncer) is standard. Shared state lives in **shared memory** (the shared buffer pool, WAL buffers, lock tables).
- **Storage:** heap tables (unordered, Part 5 §63) plus *separate* indexes (B-tree default, also GiST, GIN, BRIN, SP-GiST, hash). PostgreSQL relies on the **OS page cache** in addition to its own `shared_buffers`. Large values are offloaded via **TOAST** (The Oversized-Attribute Storage Technique).

### 95.2 MVCC the PostgreSQL way — and why VACUUM exists

PostgreSQL's MVCC (Part 4 §52) stores **every row version directly in the heap**. Each tuple carries `xmin` (the transaction that created it) and `xmax` (the transaction that deleted/superseded it). A reader sees a tuple if its snapshot finds `xmin` committed and `xmax` not-yet-committed-to-it.

```text
   UPDATE creates a NEW tuple version and marks the old one's xmax — the old version stays
   physically in the table as a "dead tuple." DELETE just sets xmax.
   → Dead tuples accumulate → BLOAT. VACUUM reclaims them; AUTOVACUUM does it automatically.
   This is THE defining operational characteristic of PostgreSQL: no undo log (unlike Oracle/
   InnoDB), so old versions live in-table and must be garbage-collected by VACUUM.
```

Consequences worth knowing: a heavily-updated table bloats if autovacuum can't keep up; `VACUUM FULL` rewrites the table (locking); the **visibility map** enables index-only scans (an index lacks visibility info, so PostgreSQL checks the visibility map to know if a heap visit can be skipped); the **HOT** (Heap-Only Tuple) optimization avoids index updates when an update doesn't change indexed columns and fits on the same page.

### 95.3 Isolation & extensibility

Default isolation **READ COMMITTED**; **REPEATABLE READ** = true snapshot isolation (prevents most phantoms — stronger than ANSI); **SERIALIZABLE** = SSI (catches write skew, Part 4 §54). Extensibility is a hallmark: custom types, operators, and index access methods, plus the extension ecosystem (PostGIS for geospatial, **pgvector** for AI embeddings — Part 8 §93).

---

## 96. MySQL / InnoDB Internals

**The distinctive decision: a pluggable storage-engine architecture, with InnoDB clustering the table on its primary key.**

### 96.1 Two-layer architecture

MySQL uniquely splits into a **server layer** (connection handling, parser, optimizer) and a **pluggable storage-engine layer**. The dominant engine is **InnoDB** (transactional, ACID, row-level locking, the default); the legacy **MyISAM** is non-transactional with table-level locks. (The old **query cache** was removed in MySQL 8.0 — a common "gotcha" fact.) Connections are **thread-per-connection**.

### 96.2 InnoDB clustering — the most consequential fact

InnoDB **stores the table *as* its primary-key B+ tree** — the table data *is* the leaves of the clustered index (Part 2 §30.3, Part 6 §67). This has a critical knock-on effect:

```text
   Because the table is clustered on the PRIMARY KEY:
     • a PK lookup goes straight to the row (fast).
     • a SECONDARY index does NOT store a row pointer — it stores the PRIMARY KEY value.
       → a secondary-index lookup is a DOUBLE lookup: secondary index → PK → clustered index.
     • therefore a LARGE primary key (e.g., a long string / UUID) bloats EVERY secondary index
       (each stores the PK) → prefer a small PK (this is why auto-increment INT/BIGINT PKs are
       conventional, and why random UUID PKs hurt — Part 2 §30.3).
```

### 96.3 The logs and buffers

InnoDB implements Part 5's machinery concretely: a **redo log** (WAL for durability), **undo logs** (rollback segments — also used for **MVCC**, reconstructing old row versions on read, unlike PostgreSQL's in-table versions), a **buffer pool**, a **doublewrite buffer** (guards against torn pages), a **change buffer** (defers secondary-index maintenance for non-unique indexes), and an **adaptive hash index** (auto-builds hash indexes for hot B-tree pages). Default isolation **REPEATABLE READ**, implemented with **next-key locking** (gap locks) to prevent phantoms. Replication is **binlog**-based (statement/row/mixed, GTID), async by default.

---

## 97. Oracle Architecture

**The distinctive decision: a heavily process-and-memory-structured "Instance vs Database" model, with read consistency via undo segments and a multitenant container architecture.**

### 97.1 Instance vs Database

Oracle sharply separates the **instance** (memory + background processes, in RAM) from the **database** (the physical files on disk):

```text
   INSTANCE (volatile):
     SGA (System Global Area, shared memory):
        • Shared Pool — library cache (parsed SQL/plans), data-dictionary cache
        • Database Buffer Cache — the buffer pool (Part 5 §62)
        • Redo Log Buffer — buffers redo before LGWR writes it
     PGA (Program Global Area) — private memory per server process
     BACKGROUND PROCESSES:
        DBWn (Database Writer — flushes dirty buffers), LGWR (Log Writer — writes redo),
        CKPT (Checkpoint), SMON (System Monitor — crash recovery), PMON (Process Monitor),
        ARCn (Archiver — archives redo logs for PITR)
   DATABASE (persistent):
     data files, control files, online redo log files (+ archived redo logs)
```

### 97.2 Read consistency via undo; multitenant

Oracle pioneered MVCC-style **read consistency**: readers never block writers because a reader needing an older version *reconstructs* it from the **undo segments** (the before-images), getting a consistent snapshot as of statement/transaction start. (Recall from Part 4 §54 that Oracle's "SERIALIZABLE" is actually snapshot isolation, vulnerable to write skew.) Since 12c, Oracle uses a **multitenant** architecture: a **CDB** (container database) hosts multiple **PDBs** (pluggable databases), enabling consolidation and easy PDB migration. Note Oracle's DDL **implicitly commits** (Part 2 §11.3) — a portability trap.

---

## 98. SQL Server Architecture

**The distinctive decision: SQLOS (an in-process OS abstraction for scheduling/memory), clustered-index-as-table, and row-versioning in tempdb for snapshot isolation.**

### 98.1 The layered engine

- **SQLOS** — a thin OS-abstraction layer handling **scheduling** (cooperative, non-preemptive scheduling of worker threads onto schedulers) and **memory management**, so SQL Server manages its own resources rather than leaning on the OS scheduler.
- **Relational engine** (query processor: parser, cost-based optimizer, executor) over the **storage engine** (buffer pool, transaction log, access methods).
- **Pages are 8 KB**, grouped into **extents** (8 pages = 64 KB).

### 98.2 Clustered index and isolation

Like InnoDB, SQL Server makes the **clustered index *be* the table** (leaf level = data rows in clustered-key order); a table without a clustered index is a **heap** (rows addressed by RID). Non-clustered indexes point to the clustered key (or RID for heaps). Durability via the **transaction log** (WAL). Concurrency: lock-based by default (**READ COMMITTED**), but it supports **row-versioning** isolation (**snapshot** and **read-committed snapshot / RCSI**) where old versions live in a **tempdb version store** — its MVCC mechanism. **SERIALIZABLE** uses range (key) locks.

---

## 99. MongoDB Architecture

**The distinctive decision: documents (BSON) as the unit of storage, with replica-set replication and shard-key-based horizontal scaling — a document store that added ACID transactions later.**

### 99.1 Documents, storage, indexes

Data is **collections of BSON documents** (binary JSON) — flexible, nested, schema-on-read (Part 8 §81). The default storage engine is **WiredTiger** (since MongoDB 3.2), which provides **document-level concurrency** (MVCC), compression, and B-tree indexing. Indexes are B-trees on document fields (including compound, multikey on arrays, text, geospatial).

### 99.2 Replication and sharding

```text
   REPLICA SET:  one PRIMARY (takes writes) + SECONDARIES (replicate via the OPLOG, an
                 operations log). Automatic FAILOVER via a Raft-like election if the primary
                 dies. Tunable consistency via WRITE CONCERN (how many nodes must ack a write)
                 and READ PREFERENCE / READ CONCERN (read from primary vs secondaries; how fresh).
   SHARDING:     horizontal scale across shards by a SHARD KEY (Part 8 §87). A `mongos` ROUTER
                 directs queries; CONFIG SERVERS hold the chunk→shard metadata; data is split
                 into CHUNKS that the balancer moves to keep shards even.
```

MongoDB added **multi-document ACID transactions** in 4.0 (replica sets) / 4.2 (sharded clusters) — closing the gap with relational systems for the cases that need them (the §81 "NoSQL re-added what it dropped" convergence). Idiomatically, you often *embed* related data in one document (avoiding joins) — the document-model version of denormalization.

---

## 100. Cassandra Architecture

**The distinctive decision: a masterless peer-to-peer ring (no single point of failure), tunable consistency, and an LSM-tree write path optimized for massive write throughput — the AP archetype.**

### 100.1 The ring and tunable consistency

Cassandra (Dynamo + Bigtable lineage) is **masterless**: all nodes are equal peers arranged in a **ring**, with data placed by **consistent hashing** (Part 8 §87) on the partition key, and each partition **replicated** to N nodes (the replication factor). Any node can act as the **coordinator** for a request. There is **no single point of failure** — the defining availability property.

```text
   TUNABLE CONSISTENCY (per query): choose how many replicas must respond.
     WRITE + READ consistency levels (ONE, QUORUM, ALL, ...) let you trade consistency vs latency.
     If  (write replicas acknowledging) + (read replicas consulted) > replication factor,
         you get STRONG consistency for that operation (e.g., QUORUM writes + QUORUM reads).
     Otherwise EVENTUAL consistency (Part 8 §83). This is CAP/PACELC made a per-query DIAL.
```

### 100.2 The LSM write path and query-first modeling

Cassandra's storage is an **LSM-tree** (Log-Structured Merge tree), which makes it **write-optimized**:

```text
   WRITE:  append to the COMMITLOG (durability) + insert into an in-memory MEMTABLE.
           When the memtable fills, FLUSH it to an immutable on-disk SSTABLE (sequential write!).
   READ:   may consult multiple SSTables + memtable (merged) → reads can be costlier than writes.
   COMPACTION:  periodically merges SSTables, discarding overwritten/tombstoned data.
   → Writes are sequential appends (fast, no in-place update); the cost is read amplification
     and compaction overhead. The OPPOSITE optimization from a B+ tree's in-place updates.
```

Consequences: **query-first data modeling** — Cassandra has *no joins* and limited ad-hoc querying, so you **denormalize and design one table per query pattern**, choosing partition + clustering keys to match exactly how you'll read. Membership uses a **gossip** protocol; consistency repair uses **hinted handoff, read repair, and anti-entropy**. Queries use **CQL** (SQL-like, but no joins/agg-across-partitions). Tombstones (deletion markers) and their cleanup are a known operational concern.

---

## 101. Redis Overview

**The distinctive decision: keep everything in RAM, expose rich data structures, and execute commands single-threaded so each command is atomic.**

### 101.1 In-memory data structures

Redis is an **in-memory** key-value store (Part 8 §93) whose values are **rich data structures**: strings, lists, sets, sorted sets (with scores — great for leaderboards), hashes, streams, bitmaps, HyperLogLog (approximate cardinality), and geospatial indexes. This is why it's more than a cache — the data structures map directly to use cases (sorted set → leaderboard, list → queue, set → unique visitors).

### 101.2 Single-threaded execution and persistence

```text
   SINGLE-THREADED command execution: commands run one at a time on one core, so EACH command
     is ATOMIC (no inter-command race) and there are no locks needed — simple and predictable.
     (Modern Redis adds I/O threads for network, but command execution stays serialized.)
   PERSISTENCE (so a crash doesn't lose everything — durability for an in-memory store):
     RDB — periodic point-in-time SNAPSHOTS (compact, fast restart, but loses data since last snap)
     AOF — Append-Only File logging every write op (more durable, replayed on restart, larger)
     (often used together: AOF for durability + RDB for fast restart)
```

High availability via **replication** (primary-replica) + **Sentinel** (monitoring/automatic failover); horizontal scale via **Redis Cluster** (sharding across 16,384 hash slots). Also offers pub/sub, Lua scripting, pipelining, and `MULTI`/`EXEC` transactions (which queue commands and execute atomically, but **without rollback** — not full ACID). Use cases: caching, sessions, rate limiting, queues, leaderboards, real-time analytics.

---

### Vendor comparison at a glance

| Engine | Type | Concurrency model | MVCC mechanism | Distinctive trait |
|--------|------|-------------------|----------------|-------------------|
| **PostgreSQL** | Relational | Process-per-conn; MVCC | Old versions **in-table** → VACUUM | Extensibility; no undo log |
| **MySQL/InnoDB** | Relational | Thread-per-conn; MVCC | **Undo logs** | Pluggable engines; PK-clustered table |
| **Oracle** | Relational | Process; MVCC | **Undo segments** | Instance/DB split; multitenant CDB/PDB |
| **SQL Server** | Relational | SQLOS scheduling; lock + versioning | **tempdb version store** | SQLOS; clustered-index table |
| **MongoDB** | Document | Doc-level (WiredTiger MVCC) | WiredTiger snapshots | BSON docs; replica sets; sharding |
| **Cassandra** | Wide-column | Masterless, tunable | (LSM, last-write-wins) | Ring; LSM write path; query-first modeling |
| **Redis** | In-memory KV | Single-threaded (atomic cmds) | n/a | RAM-resident; rich data structures |

---

#### Interview Questions — Vendor Internals

##### MEDIUM — *How does PostgreSQL's MVCC differ from MySQL/InnoDB's and Oracle's, and what's the operational consequence?* (≈5 min)

All three provide MVCC (readers don't block writers via multiple versions), but they *store* old versions differently. **PostgreSQL** keeps every row version **directly in the table heap** — an update writes a *new* tuple and marks the old one dead — so there's *no separate undo log*, but dead tuples accumulate in the table and must be garbage-collected by **VACUUM/autovacuum**; the operational consequence is **table bloat** if vacuuming falls behind, and the need to tune autovacuum on write-heavy tables. **InnoDB and Oracle** keep only the *current* version in the table and store old versions in **undo logs / undo segments**; a reader needing an older version *reconstructs* it from the undo data. The consequence there is that the undo space must be sized/managed (and very long-running readers can cause "snapshot too old" errors in Oracle, or undo growth in InnoDB), but the table itself doesn't bloat with dead row versions the same way. So the trade-off: PostgreSQL's in-table versioning is simpler (no undo subsystem) but pushes cleanup into VACUUM and risks bloat; InnoDB/Oracle's undo approach keeps tables compact but requires undo management and makes long readers costly. This is the single most important PostgreSQL-vs-the-others internals distinction, and "why does PostgreSQL need VACUUM?" is a classic interview question whose answer is exactly this design choice.

##### HARD — *In MySQL/InnoDB, why does the choice of primary key affect the size and performance of every secondary index?* (≈6 min)

Because InnoDB **clusters the table on its primary key** — the table's actual row data is stored *as the leaf level of the primary-key B+ tree*, in PK order. Given that, InnoDB cannot have secondary indexes store a direct physical pointer to a row, because rows can *move* physically as the clustered index reorganizes (splits, etc.), which would invalidate fixed pointers. So instead, **every secondary index stores the primary-key value** as its "pointer" to the row. Two consequences follow. **(1) Size:** since each secondary-index entry includes the full PK value, a *large* primary key (a long `VARCHAR`, a 16-byte random UUID, or a wide composite key) is *copied into every entry of every secondary index* — so a table with several secondary indexes and a fat PK wastes substantial space across all of them, inflating index size, reducing how many entries fit per page, lowering fanout, and increasing I/O. A small PK (a 4-byte `INT` or 8-byte `BIGINT` auto-increment) keeps every secondary index compact. **(2) Performance — the double lookup:** a query that uses a secondary index first finds the matching PK value(s) in the secondary index, then performs a *second* lookup in the clustered (PK) index to fetch the actual row — so a secondary-index access is *two* B+ tree traversals, not one (unless the secondary index is *covering*, i.e., contains all the columns the query needs, in which case the second lookup is skipped). Additionally, a *random* PK (UUIDv4) causes **insert fragmentation**: because the table is physically ordered by PK, random PK values insert rows at random positions in the clustered index, causing page splits and poor write locality — whereas a monotonically increasing PK appends to the end (sequential, locality-friendly). This is exactly why the MySQL convention is a small, monotonic, auto-increment integer primary key, and why using a random UUID as the InnoDB PK is a known anti-pattern (mitigated by time-ordered UUIDv7/ULID or by keeping the UUID as a secondary unique key with an integer PK). The depth signal: explaining clustered-table → secondary-indexes-store-PK → both the size blowup (PK copied everywhere) *and* the double-lookup cost, plus the random-PK insert-fragmentation effect — all flowing from the single clustering decision. (Compare Part 2 §30.3 and Part 6 §67.)

---

## 102. Database Design Case Studies

### 102.1 The design methodology (the recipe applied below)

Every case study follows the pipeline from Part 1 §12: **requirements → conceptual (ER) design → logical (relational) design + normalization → physical (indexes/transactions)**. The full exemplars show all stages; the compact ones focus on the *distinctive design challenge* of each domain — which is what design interviews actually test.

---

### 102.2 FULL CASE STUDY 1 — Library Management System

**Requirements.** Track books (with multiple physical copies), members, and loans. A member borrows copies; each loan has issue/due/return dates and possible fines. A book has authors (many-to-many) and a category.

**ER model (key decisions).**

```text
   BOOK (book_id PK, title, category_id FK, isbn)         — the catalog ENTRY (the "title")
   BOOK_COPY (copy_id PK, book_id FK, status)             — a PHYSICAL copy (weak-ish: many per book)
   AUTHOR (author_id PK, name)
   WROTE (book_id FK, author_id FK)                       — M:N junction (Part 1 §15)
   MEMBER (member_id PK, name, email, join_date)
   LOAN (loan_id PK, copy_id FK, member_id FK, issue_date, due_date, return_date, fine)
   CATEGORY (category_id PK, name)

   The key modeling insight: separate BOOK (the title — one row per distinct book) from
   BOOK_COPY (physical copies — N per title). A loan references a COPY, not a book, because
   you lend a physical object. Beginners wrongly merge these and can't model multiple copies.
```

**Schema (normalized to 3NF — Part 3).**
```sql
CREATE TABLE Category (category_id INT PRIMARY KEY, name VARCHAR(50) NOT NULL);
CREATE TABLE Book (
    book_id INT PRIMARY KEY, title VARCHAR(200) NOT NULL,
    isbn VARCHAR(13) UNIQUE, category_id INT REFERENCES Category(category_id));
CREATE TABLE Author (author_id INT PRIMARY KEY, name VARCHAR(100) NOT NULL);
CREATE TABLE Wrote (
    book_id INT REFERENCES Book(book_id),
    author_id INT REFERENCES Author(author_id),
    PRIMARY KEY (book_id, author_id));               -- M:N
CREATE TABLE BookCopy (
    copy_id INT PRIMARY KEY, book_id INT REFERENCES Book(book_id),
    status VARCHAR(10) CHECK (status IN ('AVAILABLE','LOANED','LOST')));
CREATE TABLE Member (member_id INT PRIMARY KEY, name VARCHAR(100), email VARCHAR(255) UNIQUE,
    join_date DATE DEFAULT CURRENT_DATE);
CREATE TABLE Loan (
    loan_id INT PRIMARY KEY,
    copy_id INT REFERENCES BookCopy(copy_id),
    member_id INT REFERENCES Member(member_id),
    issue_date DATE NOT NULL, due_date DATE NOT NULL,
    return_date DATE, fine NUMERIC(8,2) DEFAULT 0);
```

**Signature queries.**
```sql
-- Currently overdue loans with member and title
SELECT m.name, b.title, l.due_date
FROM Loan l JOIN BookCopy c ON c.copy_id = l.copy_id
            JOIN Book b ON b.book_id = c.book_id
            JOIN Member m ON m.member_id = l.member_id
WHERE l.return_date IS NULL AND l.due_date < CURRENT_DATE;

-- How many copies of each title are available
SELECT b.title, COUNT(*) FILTER (WHERE c.status = 'AVAILABLE') AS available
FROM Book b JOIN BookCopy c ON c.book_id = b.book_id
GROUP BY b.title;
```
**Indexes:** `Loan(member_id)`, `Loan(copy_id)`, `Loan(return_date, due_date)` for the overdue query, `BookCopy(book_id, status)`. **Transactions:** issuing a book = (insert Loan + set copy status `LOANED`) in one transaction (atomicity, Part 4). **Optimization:** the overdue query benefits from a partial index `WHERE return_date IS NULL`.

---

### 102.3 FULL CASE STUDY 2 — E-Commerce System

**Requirements.** Customers browse products (with categories, inventory), place orders containing multiple items, and pay. Capture price *at time of order* (prices change). Handle stock decrement under concurrency.

**ER model (key decisions).**
```text
   CUSTOMER (customer_id PK, ...)
   PRODUCT (product_id PK, name, current_price, stock_qty, category_id FK)
   CATEGORY (category_id PK, name, parent_id FK)        — self-referencing (category tree!)
   "ORDERS" (order_id PK, customer_id FK, order_date, status, total)
   ORDER_ITEM (order_id FK, product_id FK, quantity, unit_price_at_order)  — M:N + descriptive attr
   PAYMENT (payment_id PK, order_id FK, amount, method, status, paid_at)

   THE critical modeling decision: ORDER_ITEM stores unit_price_at_order, NOT a reference to
   Product.current_price. Prices change over time, so an order must FREEZE the price it was
   bought at — otherwise re-reading an old order shows today's price (a correctness bug).
   This is a deliberate, justified DENORMALIZATION (Part 3 §41): copy the price into the order line.
   Also note CATEGORY is self-referencing (parent_id) → a hierarchy (recursive CTE to query, Part 2 §25).
```

**Schema (highlights).**
```sql
CREATE TABLE Product (
    product_id INT PRIMARY KEY, name VARCHAR(200), current_price NUMERIC(10,2) CHECK (current_price >= 0),
    stock_qty INT NOT NULL CHECK (stock_qty >= 0), category_id INT REFERENCES Category(category_id));
CREATE TABLE Orders (
    order_id INT PRIMARY KEY, customer_id INT REFERENCES Customer(customer_id),
    order_date TIMESTAMP DEFAULT now(), status VARCHAR(20) DEFAULT 'PENDING', total NUMERIC(12,2));
CREATE TABLE OrderItem (
    order_id INT REFERENCES Orders(order_id),
    product_id INT REFERENCES Product(product_id),
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price_at_order NUMERIC(10,2) NOT NULL,        -- FROZEN price (the key decision)
    PRIMARY KEY (order_id, product_id));
```

**Signature query + the concurrency challenge.**
```sql
-- Top 5 best-selling products by revenue (using the frozen price)
SELECT p.name, SUM(oi.quantity * oi.unit_price_at_order) AS revenue
FROM OrderItem oi JOIN Product p ON p.product_id = oi.product_id
GROUP BY p.name ORDER BY revenue DESC LIMIT 5;
```
```sql
-- Placing an order: decrement stock SAFELY under concurrency (Part 4) — atomic check-and-decrement
BEGIN;
  UPDATE Product SET stock_qty = stock_qty - :qty
  WHERE product_id = :pid AND stock_qty >= :qty;      -- the WHERE guards against overselling
  -- if 0 rows updated → insufficient stock → ROLLBACK
  INSERT INTO OrderItem (...) VALUES (...);
COMMIT;
```
**The concurrency insight:** two customers buying the last unit simultaneously is a lost-update risk (Part 4 §45). The atomic `UPDATE ... WHERE stock_qty >= :qty` (or `SELECT ... FOR UPDATE`) ensures only one succeeds — the row lock serializes the decrement. **Indexes:** `OrderItem(product_id)`, `Orders(customer_id, order_date)`. **Optimization:** a materialized view (Part 7 §76) or summary table for "best-sellers" if that query is hot (OLAP-style, Part 8 §88).

---

### 102.4 FULL CASE STUDY 3 — Banking System

**Requirements.** Customers hold accounts; accounts have balances; money transfers move funds between accounts atomically; every transaction is recorded immutably for audit. **Correctness is non-negotiable** (money must be conserved).

**ER model + the ledger decision.**
```text
   CUSTOMER (customer_id PK, ...)
   ACCOUNT (account_id PK, customer_id FK, balance, type, status)
   TRANSACTION (txn_id PK, account_id FK, amount, type, txn_time, related_txn_id)  — the LEDGER

   THE design decision: model money movement as an IMMUTABLE LEDGER of transactions, not just
   a mutable balance. Each transfer writes TWO ledger entries (debit + credit) that must both
   commit or neither (atomicity). The balance can even be DERIVED from the ledger (sum of entries),
   or kept as a maintained column reconciled against the ledger. Never UPDATE a balance without a
   corresponding immutable ledger entry — this is how real banking systems achieve auditability.
```

**The transfer — the canonical ACID example (Part 4 §42).**
```sql
BEGIN;  -- SERIALIZABLE isolation, or row locks via SELECT ... FOR UPDATE in a fixed order
  -- lock both accounts in a CONSISTENT ORDER (by account_id) to avoid deadlock (Part 4 §53)
  SELECT balance FROM Account WHERE account_id = LEAST(:from,:to) FOR UPDATE;
  SELECT balance FROM Account WHERE account_id = GREATEST(:from,:to) FOR UPDATE;

  UPDATE Account SET balance = balance - :amt WHERE account_id = :from AND balance >= :amt;
  -- if 0 rows → insufficient funds → ROLLBACK
  UPDATE Account SET balance = balance + :amt WHERE account_id = :to;

  INSERT INTO Transaction (account_id, amount, type) VALUES (:from, -:amt, 'TRANSFER_OUT');
  INSERT INTO Transaction (account_id, amount, type) VALUES (:to,  +:amt, 'TRANSFER_IN');
COMMIT;  -- atomicity: both balances + both ledger entries, or nothing
```
**The two design insights:** (1) **Atomicity is the whole point** — the transfer must be all-or-nothing (Part 4 §42); a crash mid-transfer must not destroy money, which the transaction + WAL (Part 5) guarantees. (2) **Deadlock avoidance by ordered locking** — always lock accounts in a consistent order (e.g., ascending `account_id`), or two simultaneous opposite transfers (A→B and B→A) deadlock (Part 4 §53). **Isolation:** use `SERIALIZABLE` or explicit `FOR UPDATE` row locks; a `CHECK (balance >= 0)` constraint backstops the application logic. **Optimization:** the ledger table is append-only and grows forever → partition by time (Part 8 §87) and archive old partitions.

---

### 102.5 COMPACT CASE STUDIES (the distinctive challenge each)

For the remaining twelve, here is the **core entity model, the distinctive design challenge, and a signature query** — the design-interview essentials.

> **4 — College / University Management.** Entities: `Student, Course, Faculty, Department, Enrollment (M:N student↔course with grade), Section`. **Challenge:** the `Enrollment` junction carries a *descriptive attribute* (grade) and you must prevent a student enrolling twice in the same section (composite PK `(student_id, section_id)`); prerequisites are a *self-referencing M:N on Course* (`Prerequisite(course_id, prereq_course_id)`). **Signature:** `GPA per student = weighted avg of grade × credits` (a `GROUP BY student` with a join to course credits).

> **5 — Hospital Management.** Entities: `Patient, Doctor, Appointment, Department, Prescription, MedicalRecord, Admission`. **Challenge:** an `Appointment` is a *ternary-ish* relationship (patient + doctor + time slot) that must prevent double-booking a doctor's slot — enforce with a `UNIQUE(doctor_id, slot_time)`. Medical history is *append-only* (like the bank ledger) for auditability. **Signature:** "find all available slots for a doctor on a date" (anti-join of all slots against booked appointments).

> **6 — Railway Reservation.** Entities: `Train, Route, Station, Schedule, Passenger, Booking, Seat`. **Challenge:** the hardest classic concurrency problem — **two passengers booking the last seat simultaneously** (the §102.3 oversell problem, intensified). Seat allocation must be atomic (`SELECT ... FOR UPDATE` on the seat/quota row); waitlist + RAC (reservation-against-cancellation) add state machines. Fare depends on `(source, destination, class)` along a route. **Signature:** "seats available on train T for date D between stations X and Y" — requires reasoning about *segment* availability (a seat freed at an intermediate station can be re-sold).

> **7 — Hotel Management.** Entities: `Hotel, Room, RoomType, Guest, Reservation, Payment`. **Challenge:** prevent **overlapping reservations** for the same room — a *date-range overlap* constraint (`NOT (new.checkout <= existing.checkin OR new.checkin >= existing.checkout)`), enforced via an exclusion constraint (PostgreSQL `EXCLUDE USING gist`) or application-level locking. **Signature:** "rooms available for date range [in, out]" = rooms with *no* overlapping reservation (anti-join on the overlap predicate).

> **8 — Social Media.** Entities: `User, Post, Comment, Like, Follow (self-referencing M:N on User), Message`. **Challenge:** the **self-referencing M:N "follows"** (Part 1 §13 hard question — `Follow(follower_id, followee_id)` with both FKs to `User`, a `CHECK` against self-follow), and the **feed generation** scaling problem (fan-out-on-write vs fan-out-on-read — the "celebrity problem" / skew of Part 8 §85). Counts (likes/followers) are often *denormalized* (BASE-style, Part 8 §83) since exact real-time accuracy isn't critical. **Signature:** "timeline = posts from everyone I follow, newest first" (join `Follow` → `Post`, order by time — the query whose scaling defines the architecture).

> **9 — Food Delivery.** Entities: `Customer, Restaurant, MenuItem, Order, OrderItem, DeliveryAgent, Delivery`. **Challenge:** a **multi-party state machine** — order status flows `PLACED → ACCEPTED → PREPARING → PICKED_UP → DELIVERED`, and you must assign an available agent (a matching/dispatch problem with geospatial proximity). Menu prices freeze per order (like §102.3). **Signature:** "live orders for a restaurant in PREPARING state" + "nearest available agents to a restaurant" (geospatial index, e.g., PostGIS / geohash).

> **10 — Ride Sharing.** Entities: `Rider, Driver, Ride, Vehicle, Location, Payment, Rating`. **Challenge:** **real-time geospatial matching** — find the nearest available drivers to a rider (geospatial index; drivers' locations update constantly → a high-write `DriverLocation` table, often a specialized store like Redis geo or a time-series DB, Part 8 §93). Surge pricing depends on live supply/demand per area. **Signature:** "available drivers within 3 km of (lat,lng)" (geospatial radius query) — the core matchmaking query.

> **11 — Inventory Management.** Entities: `Product, Warehouse, Stock (product↔warehouse with qty), Supplier, PurchaseOrder, StockMovement`. **Challenge:** **`Stock` is the M:N junction** of product↔warehouse carrying quantity; every change is an immutable `StockMovement` (in/out/transfer) — an append-only ledger (like banking) so stock levels are *auditable and reconcilable*. Reorder triggers when stock < threshold. **Signature:** "current stock per product per warehouse" (sum of movements, or the maintained `Stock.qty` reconciled against movements).

> **12 — Online Examination.** Entities: `Exam, Question, Option, Student, Attempt, Answer, Result`. **Challenge:** modeling **questions with multiple options and correct answer(s)** (`Question 1:N Option`, with a `is_correct` flag — and multi-correct questions need care); an `Attempt` captures *which options a student chose* (`Answer(attempt_id, question_id, chosen_option_id)`), and scoring compares chosen vs correct. Time limits and auto-submit add a temporal dimension. **Signature:** "score an attempt" = count of questions where the student's chosen option(s) exactly match the correct option(s).

> **13 — Payroll System.** Entities: `Employee, Salary, Payslip, Deduction, Allowance, Department, Attendance`. **Challenge:** a `Payslip` must **freeze a snapshot** of salary components for that pay period (salaries change; an old payslip must reflect what was paid *then* — the §102.3 freezing pattern again), and net pay = base + Σ allowances − Σ deductions (a computed aggregate). **Signature:** "generate payslip for employee E, month M" = base salary joined with that period's allowances/deductions, summed.

> **14 — ATM System.** Entities: `Account, Card, ATM, Transaction, Customer`. **Challenge:** essentially the **banking transfer (§102.4) under stricter constraints** — a withdrawal must atomically (debit balance + dispense + log) with **no overdraft** (`balance >= amount` guard), survive network/power failure mid-transaction (the canonical atomicity motivation, Part 4 §42), and handle daily-limit checks. **Signature:** the atomic withdrawal transaction (check balance → debit → record → "dispense"), all-or-nothing.

> **15 — Messaging / Chat App.** Entities: `User, Conversation, Participant (M:N user↔conversation), Message, MessageStatus (delivered/read per recipient)`. **Challenge:** modeling **group conversations** (M:N participants) and **per-recipient delivery/read status** (a `MessageStatus(message_id, user_id, status)` row per recipient — so "read receipts" work in groups); messages are append-only and ordered (time + sequence). This is a *write-heavy, read-heavy, time-ordered* workload often backed by a wide-column store (Cassandra, §100) partitioned by conversation. **Signature:** "latest N messages in a conversation, newest first" (the dominant query — drives partitioning by `conversation_id`, clustered by time).

---

#### Interview Questions — Design Case Studies

##### MEDIUM — *In an e-commerce schema, why store the price on the order line instead of just referencing the product's current price?* (≈4 min)

Because an order must record the price **at the time of purchase**, and product prices change over time. If the order line merely referenced `Product.current_price`, then re-reading a historical order (for a receipt, a refund, an accounting report, a dispute) would show *today's* price, not what the customer actually paid — a correctness and auditability failure (the customer paid ₹500 last month; the product is ₹600 now; the order must still say ₹500). So you **freeze** the price into the order line as `unit_price_at_order` at the moment the order is placed. This is a deliberate, justified **denormalization** (Part 3 §41): you accept storing a "copy" of the price (redundant with the product table *at the moment of order*) because the order line and the product price are *semantically different facts* — one is "what this product costs now," the other is "what this customer paid then" — and the latter must be immutable. The same freezing pattern recurs across domains: payroll payslips freeze salary components, invoices freeze tax rates, contracts freeze terms. The general principle: **when a value's historical state must be preserved independently of its current state, copy (freeze) it rather than reference it.**

##### HARD — *Walk through designing the concurrency-safe "book the last train seat" / "buy the last item" operation, and the failure modes if done naively.* (≈6 min)

The naive (broken) approach is application-side check-then-act: `SELECT available_seats` → if > 0, `UPDATE ... SET available_seats = available_seats - 1`. The **failure mode** is a classic **lost update / race** (Part 4 §45): two concurrent passengers both `SELECT` and see "1 seat left," both pass the check, both `UPDATE` decrementing from 1, and you've sold the same seat twice (or driven the count to −1) — overselling. The window between the read and the write is where two transactions interleave destructively. The **correct designs** all push the check-and-act into a single atomic, properly-isolated operation: **(1) Conditional atomic update** — `UPDATE Seat SET status='BOOKED', booked_by=:p WHERE seat_id=:s AND status='AVAILABLE'` and check the *affected row count*: exactly one transaction's update matches the `status='AVAILABLE'` predicate and succeeds (1 row affected → booking confirmed); the other finds the row no longer `AVAILABLE` (0 rows affected → "seat taken, choose another"). The row-level lock the `UPDATE` takes serializes the two attempts so only one can transition the seat. **(2) `SELECT ... FOR UPDATE`** — explicitly lock the seat (or the train's seat-quota counter) row first; the second transaction blocks until the first commits, then re-reads and sees it's gone. **(3) Serializable isolation** — let the engine detect the conflict and abort one transaction (which retries). All three eliminate the race by ensuring the check and the decrement happen as one indivisible, serialized step rather than two separable ones. Additional failure modes to handle: **deadlock** if a booking locks multiple resources (seat + payment + quota) in inconsistent orders across transactions — fix by locking in a consistent order (Part 4 §53, like the banking transfer); **atomicity across steps** — booking the seat, charging payment, and issuing the ticket must be one transaction (or a saga with compensation if payment is a separate service, Part 4 §44) so a failure doesn't leave a seat marked booked with no payment; and **the segment subtlety** for trains specifically — a "seat" is really available *per route segment*, so the availability check must consider which stations the journey spans (a seat freed at an intermediate stop can be re-sold for a later segment), making the "is it available?" predicate a range-overlap check rather than a simple flag. The depth signal: identifying the read-then-write race as the core danger, giving the atomic-conditional-update (with affected-row-count check) as the primary fix plus `FOR UPDATE`/serializable alternatives, and layering in deadlock-ordered-locking, transaction atomicity across the booking steps, and the segment-availability nuance.

---

## Further Reading (Part 9)

**Vendor internals (authoritative)**
- PostgreSQL: the "Internals" chapters of the official docs + *The Internals of PostgreSQL* (Suzuki, free online) — MVCC, VACUUM, WAL, the process model.
- MySQL: the InnoDB chapters of the Reference Manual — clustered index, buffer pool, redo/undo, locking.
- Oracle: *Oracle Database Concepts* guide — SGA/PGA, background processes, undo, multitenant.
- SQL Server: Microsoft Learn "SQL Server Database Engine" architecture; Bob Ward, *Pro SQL Server Internals*.
- MongoDB: the "Replication," "Sharding," and "WiredTiger" sections of the manual.
- Cassandra: the Apache Cassandra "Architecture" docs (ring, LSM, consistency); the Dynamo and Bigtable papers for lineage.
- Redis: redis.io docs ("Persistence," "Replication," "Cluster," data-type references).

**Design**
- Hoffer, Ramesh & Topi, *Modern Database Management* — full worked design case studies.
- Fowler/Sadalage, *NoSQL Distilled* — query-first / aggregate-oriented modeling (for the Cassandra-style cases).
- Kleppmann, *Designing Data-Intensive Applications* — the scaling challenges behind the social-media/messaging/ride-sharing cases.

---

### Key Takeaways from Part 9

1. **Each engine's behavior follows from one core decision:** PostgreSQL — in-table MVCC versions (→ VACUUM/bloat); MySQL/InnoDB — pluggable engines + PK-clustered table (→ secondary indexes store the PK); Oracle — instance/DB split + undo-based read consistency; SQL Server — SQLOS + clustered-index table + tempdb versioning; MongoDB — BSON docs + replica sets + sharding; Cassandra — masterless ring + LSM + query-first modeling; Redis — in-RAM + rich structures + single-threaded atomic commands (§95–§101).
2. **PostgreSQL vs InnoDB/Oracle MVCC:** in-table dead tuples (VACUUM) vs undo-log reconstruction — the source of "why does PostgreSQL need VACUUM?" (§95–§97).
3. **InnoDB clustering** makes the PK choice affect every secondary index (size + double lookup + insert locality) — prefer small monotonic PKs (§96).
4. **Cassandra's LSM write path** optimizes writes (sequential appends) at the cost of read amplification + compaction, and forces query-first denormalized modeling (no joins) (§100).
5. **Design pipeline:** requirements → ER → normalized schema → indexes/transactions. Recurring patterns across domains: **freeze historical values** (order price, payslip, fare); **immutable ledgers** (banking, inventory, medical records) for auditability; **atomic check-and-decrement** for scarce resources (stock, seats); **self-referencing M:N** (follows, prerequisites, category trees); **range-overlap constraints** (hotel/appointment bookings); and **state machines** (orders, deliveries) (§102).
6. **The hardest design problems are concurrency (overselling the last unit) and scale (feed fan-out)** — solved by atomic conditional updates / locking and by architecture choices (denormalization, specialized stores, partitioning) respectively (§102).

---

> **End of Part 9.** Part 10 — the final revision layer — continues from here: the consolidated **tricky-questions bank** (every SQL/NULL/JOIN/transaction/isolation/indexing/normalization trap collected, as promised throughout Parts 1–8), **cheat sheets** (SQL syntax, normalization summary, transaction/isolation summary, all the comparison tables in one place), a **glossary**, **mnemonics**, and the **100 interview / 50 viva / 50 SQL / 50 one-liner** question sets. Say the word and I'll build the capstone.
