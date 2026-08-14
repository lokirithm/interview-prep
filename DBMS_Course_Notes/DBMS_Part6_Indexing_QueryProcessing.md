# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 6) — Indexing & Query Processing

> **Continues from Part 5.** Part 5 established the physical substrate — disk cost, the buffer pool, file organization — and ended on the fact that *random I/O is ~170× costlier than sequential I/O*. This part is the direct consequence: **how do we avoid touching the disk more than necessary?** Section numbering continues from Part 5's §63, so Indexing Fundamentals begins at **§64**.
>
> **The two questions this part answers.** (1) *How do we find a few rows among millions without scanning all of them?* → **indexing** (B+ trees, hashing). (2) *Given a declarative SQL query, how does the engine turn it into an efficient sequence of physical operations?* → **query processing and optimization** (join algorithms, cost estimation, plan selection). The first is a data-structures problem; the second is a search-and-estimation problem. Both are governed by one currency: **block accesses** (Part 5 §56).
>
> **Why this is the interview heart.** "Why is my query slow?" is the most common real-world database question, and its answer almost always lives here — a missing index, a bad join algorithm, a cardinality misestimate. Everything in this part is hand-run on concrete examples, because you'll be asked to *trace a B+ tree split* or *compute a join cost*, not describe them.

---

## 64. Indexing Fundamentals

### 64.1 What an index is and the problem it solves

Without an index, finding the rows where `roll = 101` in a million-row table means a **full table scan** — reading every block (Part 5 §63, heap file, O(n)). An **index** is an auxiliary data structure that maps **search-key values** to the **locations** of matching records, so the engine can jump near-directly to the data instead of scanning.

```text
   Index entry:  <search-key value, pointer-to-record(s)>
   The pointer is a RID (record id) = (page-id, slot-number)  — recall Part 5 §63 slotted pages.
```

> **Terminology trap.** The **search key** of an index is *the attribute(s) it's built on* — and it need **not** be a candidate key of the relation. You can index `dept` (many rows share a value) just as easily as `roll` (unique). Don't conflate "search key (of an index)" with "key (of a relation)." A favorite viva gotcha.

### 64.2 The two families and the core trade-off

| Family | Structure | Strength | Weakness |
|--------|-----------|----------|----------|
| **Ordered index** | B+ tree (sorted) | Equality **and range** queries; ordered retrieval | Slightly slower point lookup than hash |
| **Hash index** | Hash table | **O(1)** equality lookup | **No range queries** (order destroyed) |

**The fundamental cost of indexing:** an index speeds *reads* but slows *writes* — every `INSERT`/`UPDATE`/`DELETE` must also maintain the index. So indexes are a **read/write trade-off**, and over-indexing a write-heavy table is a real anti-pattern. *Index the columns you filter, join, and sort on; don't index everything.*

---

#### Interview Questions — Indexing Fundamentals

##### EASY — *What is an index, and what's the trade-off in adding one?* (≈2 min)

An index is an auxiliary structure mapping search-key values to record locations, so the engine can find matching rows without a full table scan. The trade-off: it speeds up reads (lookups, range scans, joins, sorts) but slows down writes, because every insert, update, or delete must also update the index — and it consumes extra storage. So you index selectively, on the columns actually used in `WHERE`, `JOIN`, and `ORDER BY`.

##### MEDIUM — *Is the "search key" of an index the same as the "key" of the relation?* (≈3 min)

No. The **search key** of an index is simply the attribute(s) the index is built on; it can be *any* column or set of columns, unique or not — you can index `department` where thousands of rows share a value. The **key** of a relation (candidate/primary key) is a uniqueness constraint on the *data model*. They coincide only when you happen to index a unique column (like a primary-key index). Conflating them leads to the wrong mental model — e.g., assuming an index implies uniqueness, which it doesn't unless declared `UNIQUE`.

---

## 65. Index Classification

Indexes are classified along three independent axes. Keeping them straight is essential — and heavily tested.

### 65.1 Dense vs sparse

```text
   DENSE index: an index entry for EVERY search-key value present in the file.
       can be built on ANY attribute (sorted or not).
   SPARSE index: an index entry for only SOME values (typically one per data block).
       requires the file to be SORTED on the search key (so you can find a record
       by going to the nearest preceding index entry and scanning forward).
```

```text
   Sparse index over a file SORTED by roll (one entry per block):
        index               data file (sorted)
        ┌──────┐            ┌──────────────────┐
        │ 101  │──────────► │ 101 102 103 104   │  block 0
        │ 105  │──────────► │ 105 106 107 108   │  block 1
        │ 109  │──────────► │ 109 110 ...       │  block 2
        └──────┘            └──────────────────┘
   To find 103: go to ≤103 entry (101) → its block → scan forward to 103.
   Smaller index (fewer entries) but only works on a sorted file.
```

**Trade-off:** sparse indexes are *smaller* (fewer entries → fewer index blocks → fewer I/Os to search the index) but require a sorted file and can't find a value without scanning within a block. Dense indexes are larger but work on unsorted files and can answer "does this value exist?" from the index alone.

### 65.2 Primary (clustering) vs secondary (non-clustering)

```text
   PRIMARY / CLUSTERING index: built on the attribute by which the data file is
       PHYSICALLY ORDERED. At most ONE per table (a file can be sorted one way).
       → can be SPARSE; range scans are sequential (great).
   SECONDARY / NON-CLUSTERING index: built on a NON-ordering attribute.
       → MUST be DENSE (the file isn't sorted by it, so you can't infer missing entries).
       → range scans require many RANDOM I/Os (one per matching record), so a secondary
         index can be WORSE than a full scan when many rows match (low selectivity).
```

> **The clustered-index insight (Part 2 §30.3, now grounded).** A clustering index makes range queries fast because matching rows are *physically contiguous* (sequential I/O — Part 5 §56). A secondary index points to rows scattered across the file, so reading 10,000 matches means up to 10,000 *random* I/Os — which is why the optimizer often *ignores* a secondary index and scans the whole table when selectivity is low. "An index isn't always faster" is a direct consequence.

### 65.3 Single-level vs multilevel — the road to B+ trees

If an index itself is large (many blocks), searching it (even by binary search) costs `log₂(index blocks)` I/Os. A **multilevel index** builds *an index on the index*: the outer level is sparse over the inner level, recursively, until the top level fits in one block.

```text
   Level 2 (top, 1 block) ──► Level 1 (sparse index) ──► Data file
   Search = one I/O per level. If we keep splitting/balancing this structure
   dynamically as data changes, we GET a B+ TREE (§67). A B+ tree IS a dynamic,
   self-balancing multilevel index — that's the conceptual bridge.
```

---

#### Interview Questions — Index Classification

##### EASY — *Why must a secondary index be dense?* (≈2 min)

Because the data file is *not* physically sorted on the secondary index's attribute. A sparse index relies on sortedness — it stores only some values and finds others by scanning forward from the nearest preceding entry — but with an unsorted file there's no "nearest preceding block" to scan, so every search-key value needs its own entry. Hence secondary indexes are dense.

##### MEDIUM — *When is a secondary index slower than a full table scan, and why?* (≈4 min)

When the query matches a *large fraction* of the table (low selectivity). A secondary index points to rows scattered randomly across the data file, so retrieving each matching row is a separate, possibly *random*, block I/O. If 30% of a million-row table matches, that's ~300,000 random I/Os via the index — far more expensive than one *sequential* full scan of the whole table (which reads each block once, in order). The crossover depends on the random-vs-sequential cost ratio (Part 5 §56, ~170×) and the rows-per-block; optimizers estimate it via selectivity (§73) and switch to a sequential scan past a threshold (often roughly when more than a few percent of rows match). This is the concrete reason "having an index doesn't guarantee it'll be used."

##### HARD — *Explain how a B+ tree is the natural endpoint of the multilevel-index idea, and what problem it solves that a static multilevel index doesn't.* (≈6 min)

A single-level index over a large file can be many blocks, so searching it still costs `log₂(index_blocks)` accesses. The multilevel idea reduces that: build a *sparse* index over the index (level 2), then over *that* (level 3), recursively, until the top level fits in one block — turning the search cost into "one I/O per level," and the number of levels is `log_fanout(N)`, which is tiny because each index block holds many entries (high fanout). So a multilevel index already gives logarithmic, high-fanout search. The problem a *static* multilevel index doesn't solve is **dynamic maintenance under inserts and deletes**: as data changes, a static sorted structure requires overflow chains (which degrade search back toward linear as they grow) or expensive periodic full reorganization, and it can become unbalanced (some paths longer than others). The **B+ tree** solves exactly this by being a *self-balancing* multilevel index: on insert, a full node **splits** and pushes a separator up (possibly growing the tree by one level at the root); on delete, an under-full node **merges or redistributes** with a sibling (possibly shrinking the tree) — and these local operations keep *every* root-to-leaf path the *same length* at all times, with every node guaranteed at least half-full (bounding space and height). So the B+ tree preserves the multilevel index's logarithmic, high-fanout search *while* supporting efficient, balanced updates — which static multilevel indexes can't. The depth signal: framing the B+ tree not as a novel structure but as "a multilevel index made dynamic and self-balancing," and naming the specific failure of the static version (overflow-chain degradation / rebalancing cost) that splits-and-merges fix.

---

## 66. B-Trees

### 66.1 Structure and properties

A **B-tree** (Bayer & McCreight, 1972) is a balanced, multiway search tree. In a B-tree of order *m*:
- Every node has at most *m* children and at least ⌈m/2⌉ children (except the root).
- A node with *k* children holds *k − 1* keys, in sorted order, interleaved with child pointers.
- **All leaves are at the same level** (perfectly height-balanced).
- **Crucially, every key carries a data pointer** (to the actual record), and **keys appear exactly once** in the entire tree — they may be in internal nodes or leaves.

### 66.2 The defining trait: data pointers in internal nodes

Because a B-tree stores `<key, record-pointer>` at *every* level, a search can **terminate early** at an internal node if it finds the key there. But this comes at a cost: each internal node holds record pointers, so **fewer keys fit per node** → lower fanout → **taller tree** → more disk I/Os on average.

### 66.3 Short insertion dry-run (to contrast with B+ tree)

B-tree, max 3 keys per node; on overflow (4 keys), the **median moves up** (it leaves the node). Insert 10, 20, 30, 40, 50:

```text
   insert 10,20,30 → [10 20 30]          (full, 3 keys)
   insert 40 → [10 20 30 40] overflow → split, MOVE median 30 up:
                     [30]
                    /    \
                [10 20]  [40]            ← 30 is now ONLY in the root (moved, not copied)
   insert 50 → goes right → [40 50]
                     [30]
                    /    \
                [10 20]  [40 50]
```
Note **30 lives in exactly one place** (the root). This is the structural difference from a B+ tree, where 30 would *also* appear in a leaf.

---

## 67. B+ Trees — The Index of Real Databases

The B+ tree is the workhorse index of essentially every relational database (PostgreSQL, MySQL/InnoDB, Oracle, SQL Server). Understand it deeply; it appears in nearly every database interview.

### 67.1 How a B+ tree differs from a B-tree (the four differences)

```text
   1. DATA POINTERS ONLY IN LEAVES. Internal nodes hold ONLY keys (as routing
      "separators") + child pointers — NO record pointers.
   2. KEYS MAY BE DUPLICATED. A separator key in an internal node ALSO appears in a leaf.
   3. LEAVES ARE LINKED. Leaf nodes form a (doubly) linked list → range scans walk
      leaf-to-leaf SEQUENTIALLY without revisiting internal nodes.
   4. EVERY SEARCH GOES TO A LEAF (no early termination), but the tree is so shallow
      it doesn't matter.
```

**Why these differences win** (and the single most important index fact):
- Internal nodes carry *no* record pointers → **more keys per node → higher fanout → shorter tree → fewer disk I/Os.** A B+ tree of fanout ~hundreds reaches billions of records in just **3–4 levels** (≈3–4 I/Os per lookup, mostly served from the buffer pool).
- Linked leaves make **range queries excellent** — find the start, then walk leaves sequentially (the sequential-I/O win of Part 5 §56). This is why `WHERE x BETWEEN a AND b` and `ORDER BY x` love B+ trees.

| | B-tree | **B+ tree** |
|---|--------|-------------|
| Record pointers | In all nodes | **Leaves only** |
| Keys in internal nodes | Carry data | **Routing only (no data)** |
| Fanout | Lower (data crowds nodes) | **Higher → shorter tree** |
| Range scan | Awkward (in-order traversal across levels) | **Excellent (linked leaves)** |
| Search cost | Variable (early termination possible) | Uniform (always to a leaf), but fewer levels |
| Used in practice | Rarely | **Almost universally** |

### 67.2 Insertion dry-run (full, verified)

**Convention** (stated to avoid ambiguity — conventions vary by textbook): order 4 → **max 3 keys per node**. On **leaf** overflow (4 keys): split into two leaves of 2 keys; **copy** the right leaf's smallest key up. On **internal** overflow (4 keys): split; **move** the lower-median key up (left internal keeps 1 key, right keeps 2). Insert: **10, 20, 30, 40, 50, 60, 70, 80, 90, 100**.

```text
   ins 10,20,30:   [10 20 30]                                  (leaf, full)

   ins 40: leaf→[10 20 30 40] OVERFLOW → split [10 20]|[30 40], COPY UP 30
                 [30]
                /    \
            [10 20] [30 40]

   ins 50: 50≥30 → right leaf [30 40 50]                       (OK)
   ins 60: [30 40 50 60] OVERFLOW → split [30 40]|[50 60], COPY UP 50
                 [30 50]
                /   |   \
          [10 20][30 40][50 60]

   ins 70: → [50 60 70]                                        (OK)
   ins 80: [50 60 70 80] OVERFLOW → split [50 60]|[70 80], COPY UP 70
                 [30 50 70]
                /   |   |   \
          [10 20][30 40][50 60][70 80]                         (root full: 3 keys)

   ins 90: → [70 80 90]                                        (OK)
   ins 100: leaf [70 80 90 100] OVERFLOW → split [70 80]|[90 100], COPY UP 90
            → root would be [30 50 70 90] = 4 keys → INTERNAL OVERFLOW
            split internal: MOVE UP lower-median 50; left=[30], right=[70 90]
                       [50]
                     /      \
                  [30]      [70 90]
                 /    \     /   |    \
           [10 20][30 40][50 60][70 80][90 100]
```

**Verify the search invariant:** root `[50]` → left subtree < 50 (10,20,30,40 ✓), right ≥ 50 (50…100 ✓). Internal `[30]` → <30 → [10 20], ≥30 → [30 40] ✓. Internal `[70 90]` → <70 → [50 60], 70≤x<90 → [70 80], ≥90 → [90 100] ✓. Tree is balanced (all leaves at depth 2). The tree grew a level *at the root* — B+ trees grow upward, which is how they stay balanced.

### 67.3 Deletion dry-run (full, verified)

**Min keys per leaf** (order 4) = ⌈(4−1)/2⌉ = 2; **min keys per internal** = ⌈4/2⌉ − 1 = 1. From the tree above, **delete 10**:

```text
   leaf [10 20] → remove 10 → [20]   (1 key < 2 → UNDERFLOW)
   sibling [30 40] has exactly 2 (min) → can't lend → MERGE.
   merge [20] + [30 40] → [20 30 40]; drop separator 30 from parent [30].
   parent internal [30] → now [] (0 keys < 1 → INTERNAL UNDERFLOW)

   fix internal underflow via REDISTRIBUTION with right sibling [70 90] through root [50]:
     • pull root's separator 50 DOWN into the empty node → it becomes [50]
     • push sibling's leftmost key 70 UP to the root → root becomes [70]
     • move sibling's leftmost child [50 60] over to the refilled node
   Result:
                       [70]
                     /      \
                  [50]      [90]
                 /    \     /    \
        [20 30 40][50 60][70 80][90 100]
```

**Verify:** root `[70]` → <70 left, ≥70 right ✓. Left internal `[50]` → <50 → [20 30 40], ≥50 → [50 60] ✓. Right internal `[90]` → <90 → [70 80], ≥90 → [90 100] ✓. Every leaf has ≥2 keys ✓. (Had the sibling been *more* than half-full, we'd have *redistributed* at the leaf level instead of merging; the rule is: **try to borrow from a sibling first; merge only if no sibling can spare a key.**)

> **The takeaway from both dry-runs:** B+ trees self-balance via **split (on insert overflow)** and **merge/redistribute (on delete underflow)**, keeping every leaf at the same depth and every node at least half-full — guaranteeing O(log N) operations forever, with no degradation, which is exactly the dynamic property §65.3 said static multilevel indexes lack.

---

#### Interview Questions — B+ Trees

##### EASY — *Where are the record pointers in a B+ tree, and why does that matter?* (≈3 min)

Only in the **leaf nodes**; internal nodes hold just routing keys and child pointers. This matters because removing record pointers from internal nodes lets each internal node pack many more keys, raising the **fanout** and lowering the tree's **height** — so a lookup costs fewer disk accesses. It also means *all* searches descend to a leaf (uniform cost), and the leaves can be **linked** for fast sequential range scans.

##### MEDIUM — *Why do databases use B+ trees instead of B-trees for indexes?* (≈4 min)

Two reasons, both about disk I/O. (1) **Shorter trees:** B-trees store record pointers in *every* node, which crowds out keys and lowers fanout, making the tree taller; B+ trees keep data only in leaves, so internal nodes hold far more keys, raising fanout and cutting the height to 3–4 levels even for billions of rows — fewer levels means fewer disk accesses per lookup. (2) **Fast range scans:** B+ tree leaves are linked in a sorted list, so a range query (`BETWEEN`, `ORDER BY`, `>`) finds the start leaf and then walks sequentially leaf-to-leaf — *sequential* I/O, which is dramatically cheaper (Part 5 §56). A B-tree would have to do an awkward in-order traversal bouncing between internal and leaf levels. Since database workloads are dominated by disk cost and frequently do range/ordered access, the B+ tree's higher fanout and linked leaves make it the clear winner — which is why virtually every RDBMS uses it.

##### HARD — *Trace the insertion of a key that causes the B+ tree to grow in height, and explain why B+ trees grow at the root rather than the leaves.* (≈6 min)

Take the §67.2 tree just before inserting 100: root `[30 50 70]` with four leaves. Inserting 100 lands in leaf `[70 80 90]`, making it `[70 80 90 100]` — an overflow. The leaf splits into `[70 80]` and `[90 100]`, and the smallest key of the new right leaf, **90, is copied up** to the parent (the root). But the root was already full at `[30 50 70]`; adding 90 makes it `[30 50 70 90]` — four keys, an *internal* overflow. So the root itself must split: with the convention "move up the lower median," the root splits into a left internal `[30]` and a right internal `[70 90]`, and the median **50 is moved up** to form a *brand-new root* `[50]` whose two children are those internals. The tree's height increased by one. **Why growth happens at the root, not the leaves:** a B+ tree maintains the invariant that *every root-to-leaf path has identical length* (perfect balance). If the tree grew by extending one leaf path downward, that path would become longer than the others — destroying balance. Instead, overflow propagates *upward*: a leaf split pushes a key into its parent, which may overflow and split, pushing into *its* parent, and so on. The only node with no parent is the root; when the root overflows, there's nowhere to push the median *except* a freshly created node above it — so a new root is born and **every** path simultaneously gets one level deeper, preserving balance for all paths at once. This is the elegant reason B+ trees (and B-trees) grow upward: it's the unique way to add a level while keeping all leaves equidistant from the root. Deletion is the mirror image — when the root ends up with a single child, that child becomes the new root and the tree shrinks by a level. The depth signal: tracing the *upward propagation* of the split and articulating that root-growth is the only height-increasing operation consistent with the all-paths-equal-length invariant.

---

## 68. Hash Indexing

For pure **equality** lookups, hashing can beat B+ trees (O(1) vs O(log N)). The catch: hashing destroys order, so it **cannot do range queries**.

### 68.1 Static hashing and its flaw

A hash function `h(key)` maps a search key to one of *B* fixed **buckets** (blocks). Lookup = compute `h(key)`, read that bucket — ideally one I/O.

```text
   h(key) = key mod 4 → buckets 0..3
   The flaw: the number of buckets is FIXED. As data grows, buckets overflow,
   requiring OVERFLOW CHAINS (extra blocks linked off a full bucket):
       bucket 0 → [a b] → [c d] → [e]   ← search degrades to scanning the chain
   Long overflow chains turn O(1) lookups into O(chain length). Rebuilding with more
   buckets requires rehashing EVERYTHING. → Static hashing doesn't handle growth.
```

### 68.2 Extendible hashing (dynamic) — with dry-run

**Extendible hashing** grows gracefully by using a **directory** of `2^d` pointers (d = **global depth**) indexed by the **last d bits** of `h(key)`. Each bucket has a **local depth** (how many bits actually distinguish its contents). On bucket overflow:
- If **local depth < global depth**: split just that bucket (others unaffected) — no directory growth.
- If **local depth = global depth**: **double the directory** (d += 1), then split the bucket.

```text
   Setup: bucket capacity = 2 records; index by LAST d bits of the key (binary).
   Start: d = 1; dir[0]→A(ld1), dir[1]→B(ld1).

   ins 5 (…1): B={5}        ins 6 (…0): A={6}        ins 9 (…1): B={5,9} (full)
   ins 7 (…1): B overflow, local depth(B)=1 = d=1 → DOUBLE directory to d=2.
        split B by last 2 bits: 5=…01, 9=…01, 7=…11
        → bucket for 01 = {5,9} (ld2), bucket for 11 = {7} (ld2)
        A keeps ld1 (covers suffix 0 → entries 00 and 10 both point to A)
        Directory (d=2):
            00 → A {6}     (ld 1)
            01 → B {5,9}   (ld 2)
            10 → A         (ld 1, shared)
            11 → C {7}     (ld 2)
   ins 13 (…01): bucket B={5,9,13} overflow, ld(B)=2 = d=2 → DOUBLE to d=3.
        split B by last 3 bits: 5=…101, 13=…101, 9=…001
        → bucket for 101 = {5,13} (ld3), bucket for 001 = {9} (ld3)
        Directory (d=3): 000,010,100,110 → A;  011,111 → C;  101 → B;  001 → D{9}
```
**Why it's better than static:** only the overflowing bucket splits (and the directory doubles only when forced), so growth is *incremental* — no global rehash. The directory is small (just pointers) and usually fits in memory. **Cost:** a lookup is *two* I/Os (directory, then bucket) unless the directory is cached; pathological key distributions can bloat the directory.

### 68.3 Linear hashing (brief)

**Linear hashing** grows one bucket at a time *without a directory*: buckets split in a fixed round-robin order (tracked by a "split pointer") whenever a load-factor threshold is exceeded, regardless of which bucket overflowed. It avoids the directory entirely (saving the extra I/O) at the cost of occasionally splitting a bucket that wasn't the one that overflowed. Used where directory overhead matters.

---

#### Interview Questions — Hash Indexing

##### EASY — *Why can't a hash index answer range queries?* (≈2 min)

Because a hash function deliberately *scatters* keys across buckets to distribute them evenly, destroying any ordering — keys 100 and 101 likely land in completely different, non-adjacent buckets. A range query (`BETWEEN 100 AND 200`) would have to probe essentially every bucket, with no way to "scan forward in order." Range queries need an order-preserving structure like a B+ tree.

##### HARD — *Explain how extendible hashing avoids the global rehash that cripples static hashing, and what its costs are.* (≈6 min)

Static hashing fixes the number of buckets up front; as data grows, buckets overflow into linked **overflow chains** that degrade lookups from O(1) toward O(chain length), and the only real fix — increasing the bucket count — requires **rehashing every record** (a full, expensive, often offline reorganization). Extendible hashing avoids this with a level of indirection: a **directory** of `2^d` pointers indexed by the last *d* bits of the hash (`d` = global depth), where multiple directory entries can point to the *same* bucket, and each bucket tracks a **local depth** (how many bits actually distinguish its contents). When a bucket overflows, the response is *local*: if the bucket's local depth is less than the global depth, only *that* bucket is split (its local depth increments, its records redistribute by one more bit) and *no other bucket is touched*; only when an overflowing bucket's local depth *equals* the global depth must the **directory double** (global depth +1) before splitting — and even then, doubling the directory just copies pointers (cheap, the buckets themselves aren't rehashed). So growth is **incremental** — you split one bucket's worth of records at a time, never rehashing the whole file — which is the decisive advantage. The **costs**: (1) an extra I/O per lookup to consult the directory before reaching the bucket (mitigated by caching the directory, which is small since it's just pointers); (2) the directory can grow large or become *sparse* under skewed/pathological key distributions (many entries pointing to few buckets, or vice versa), wasting space; and (3) implementation complexity versus a plain hash table. The depth signal: identifying that the directory + local/global depth scheme localizes splits (no global rehash), that directory doubling is cheap pointer-copying not record-rehashing, and naming the concrete costs (extra directory I/O, possible directory bloat under skew). Linear hashing is the directory-free alternative that trades some split precision to eliminate the directory I/O.

---

## 69. The Query Processing Pipeline

We now switch from "how to find rows" to "how to execute a whole query." A declarative SQL statement passes through a pipeline that turns it into an efficient physical plan.

```text
   ┌─────────┐   ┌──────────────┐   ┌───────────────┐   ┌──────────────┐   ┌─────────┐
   │  SQL    │──►│ PARSER &      │──►│ QUERY         │──►│ OPTIMIZER     │──►│ EXEC    │──► results
   │  query  │   │ TRANSLATOR    │   │ REWRITE       │   │ (cost-based)  │   │ ENGINE  │
   └─────────┘   └──────────────┘   └───────────────┘   └──────────────┘   └─────────┘
        │              │                   │                   │                 │
   "what I want"  check syntax,      relational-algebra   enumerate physical  run the chosen
                  resolve names      expression +         plans, estimate     plan (operators
                  vs catalog,        logical rewrites     cost via stats,     pull/push tuples)
                  type-check         (e.g., view expand)  pick the cheapest
```

1. **Parsing & translation** — verify syntax, resolve table/column names against the catalog, check types and privileges, and translate into an internal **relational-algebra** expression (Part 1 §17 — the algebra is the optimizer's language, as promised there).
2. **Logical rewrite** — apply equivalence-preserving transformations (expand views, simplify predicates, flatten subqueries).
3. **Optimization** — generate alternative *physical* plans (which index? which join algorithm? which join order?), estimate each plan's **cost** using catalog **statistics**, and pick the cheapest (§74).
4. **Execution** — the engine runs the chosen plan, typically as a tree of **physical operators** (scan, sort, join, aggregate) that pass tuples to one another (the **iterator/Volcano model**: each operator exposes `open()`, `next()`, `close()` and pulls tuples from its children on demand).

> **The same query has many plans.** `SELECT ... FROM A JOIN B JOIN C WHERE ...` can be executed as different join orders, with different join algorithms, using different indexes — all returning the *same answer* at *wildly different costs*. The optimizer's job is to find a good plan without evaluating all of them (the space is exponential). This is the heart of §73–§74.

---

#### Interview Questions — Query Processing Pipeline

##### MEDIUM — *Walk through the stages a SQL query passes through before producing results.* (≈4 min)

(1) **Parsing & translation:** the SQL text is checked for syntax, names are resolved against the catalog (do the tables/columns exist? does the user have privileges? are types compatible?), and it's translated into an internal relational-algebra expression. (2) **Logical rewriting:** equivalence-preserving transformations are applied — expanding views, flattening subqueries, simplifying predicates. (3) **Optimization:** the optimizer enumerates alternative *physical* plans (which access paths/indexes, which join algorithms, which join order), estimates each one's cost from catalog statistics (table sizes, index selectivity, value distributions), and selects the cheapest. (4) **Execution:** the engine runs the chosen plan as a tree of physical operators (scans, sorts, joins, aggregations) that stream tuples to each other, usually via the iterator model (`open/next/close`). The key insight: SQL says *what*, and this pipeline decides *how*, choosing among many equivalent plans with very different costs.

---

## 70. External Merge Sort

Sorting is a building block for `ORDER BY`, `GROUP BY`, duplicate elimination, and the sort-merge join (§72). When data is **too large to fit in memory**, we use **external merge sort** — the canonical external algorithm.

### 70.1 The algorithm

```text
   Let B = number of blocks in the file; M = number of buffer pages available.

   PHASE 0 — RUN GENERATION (1 pass):
       repeatedly read M blocks, sort them in memory, write out a sorted "RUN".
       → produces  ⌈B / M⌉  sorted runs.

   PHASE 1..k — MERGING (each pass):
       merge (M − 1) runs at a time (1 buffer reserved for output),
       producing fewer, longer runs each pass.
       → number of merge passes = ⌈ log_(M−1) ( ⌈B/M⌉ ) ⌉

   TOTAL I/O COST = 2B × (number of passes)         [each pass reads + writes all B blocks]
                  = 2B × ( 1 + ⌈ log_(M−1) ⌈B/M⌉ ⌉ )
```

### 70.2 Worked dry-run

```text
   B = 100 blocks, M = 5 buffer pages.

   Pass 0 (run generation): ⌈100/5⌉ = 20 sorted runs (5 blocks each).   I/O = 2×100 = 200
   Pass 1: merge (M−1)=4 runs at a time → ⌈20/4⌉ = 5 runs.              I/O = 200
   Pass 2: merge 4 at a time → ⌈5/4⌉ = 2 runs.                          I/O = 200
   Pass 3: merge 2 → 1 sorted run (done).                               I/O = 200

   Merge passes = ⌈ log_4(20) ⌉ = ⌈2.16⌉ = 3.
   TOTAL I/O = 2×100 × (1 + 3) = 800 block accesses.
```

> **The lever is M.** More buffer pages → higher merge fan-in `(M−1)` → fewer passes → less I/O. With enough memory that `⌈B/M⌉ ≤ M−1`, sorting completes in just **two passes** (one run-generation + one merge) — `2B × 2 = 4B`. This is why sort/hash operators are so memory-sensitive, and why the optimizer accounts for available memory when costing them. (The same "partition until it fits, then process" pattern reappears in hash join, §72.)

---

#### Interview Questions — External Merge Sort

##### MEDIUM — *Why can't we just use quicksort for a 100 GB table on a machine with 16 GB RAM, and what do we do instead?* (≈4 min)

Quicksort (and any in-memory sort) assumes the data fits in RAM with random access; a 100 GB dataset on 16 GB RAM doesn't, so you'd thrash — paging blocks in and out of memory with random disk I/O, which is catastrophically slow (Part 5 §56). Instead we use **external merge sort**, which is designed for exactly this: first read the data in memory-sized chunks, sort each chunk in RAM, and write them back as sorted **runs** (run-generation pass); then repeatedly **merge** groups of runs (using a fan-in of `M−1` buffers, sequentially streaming each run) into fewer, longer runs until one sorted run remains. It accesses disk almost entirely *sequentially* (reading/writing runs in order) and bounds total I/O to `2B × (number of passes)`, where passes grow only *logarithmically* with the data size — so even huge datasets sort in a handful of passes. The memory determines the merge fan-in, so more RAM means fewer passes.

##### HARD — *Compute the I/O cost of externally sorting a 1000-block file with 11 buffer pages, and explain how the cost would change if you doubled the memory.* (≈6 min)

With B = 1000, M = 11: **Run generation** produces ⌈1000/11⌉ = ⌈90.9⌉ = **91 sorted runs**, costing 2×1000 = 2000 I/O. **Merge passes:** each merges M−1 = 10 runs at a time, so the number of merge passes = ⌈log₁₀(91)⌉ = ⌈1.96⌉ = **2 passes**. (Pass 1: ⌈91/10⌉ = 10 runs; Pass 2: ⌈10/10⌉ = 1 run — done.) Total passes = 1 (run-gen) + 2 (merge) = 3, so **total I/O = 2×1000×3 = 6000 block accesses**. Now **double the memory to M = 22:** run generation produces ⌈1000/22⌉ = ⌈45.5⌉ = 46 runs (cost 2000); merge fan-in is now M−1 = 21, so merge passes = ⌈log₂₁(46)⌉ = ⌈1.26⌉ = **2 passes** (Pass 1: ⌈46/21⌉ = 3 runs; Pass 2: ⌈3/21⌉ = 1 run). Total passes = 3 again → **total I/O = 6000**, *unchanged*. The instructive subtlety: doubling memory here did **not** reduce passes, because both 11 and 22 buffers land in the same "needs 2 merge passes" regime — the cost is a *step function* of `log_(M−1)(⌈B/M⌉)`, so it only drops when more memory crosses a threshold that eliminates an entire pass. To get this sort down to the **two-pass minimum** (one run-gen + one merge = 4000 I/O), you'd need `⌈B/M⌉ ≤ M−1`, i.e., roughly `M ≥ √B ≈ 32` buffers — then the single merge pass handles all runs at once. The depth signal: doing the ceiling arithmetic correctly, recognizing that I/O cost is a *discrete step function* of memory (not smoothly proportional), and identifying the `M ≥ √B` threshold for two-pass sorting — which is exactly the kind of reasoning a query optimizer encodes when it decides how much memory to grant a sort operator.

---

## 71. Selection, Projection & Index Cost

The simplest operations, but their costs set up the join costs (§72) and the optimizer's choices (§74).

### 71.1 Selection (σ) cost — the access-path decision

```text
   Find rows matching a predicate. Options and their costs (B = data blocks):
     • Full (linear) scan:           B            — always applicable
     • Binary search (sorted file):  ⌈log₂ B⌉ + (matching blocks)
     • Primary/clustering B+ index:  height + (matching blocks, SEQUENTIAL)
     • Secondary (unclustered) index: height + (matching RECORDS, often RANDOM)  ← can be huge
     • Hash index (equality only):    ~1–2 (bucket access)
```

The **access-path selection** problem: given several ways to evaluate a selection, the optimizer picks the cheapest *for the estimated number of matches* (selectivity, §73). For high selectivity (few matches), an index wins; for low selectivity (many matches), a full **sequential scan** wins because it avoids per-row random I/O — the §65.2 lesson, now in cost form.

### 71.2 Projection (π) cost

Projection itself is cheap (drop columns during a scan). The expense is **duplicate elimination** when projecting away the key (since SQL π keeps duplicates unless `DISTINCT` — Part 2 §17): dedup requires either **sorting** (then removing adjacent duplicates, cost = external sort) or **hashing** (build a hash set). This is why `SELECT DISTINCT` can be markedly more expensive than `SELECT`.

---

## 72. Join Algorithms

Joins are the most expensive common operation and where optimization matters most. There are four core algorithms; the optimizer picks among them based on data sizes, indexes, and sortedness. **Notation:** `B_R`, `B_S` = blocks of R, S; `T_R`, `T_S` = tuples; `M` = buffer pages. Convention: R is the **outer** relation.

### 72.1 Nested-Loop Join (NLJ) — the baseline

```text
   for each tuple r in R:
       for each tuple s in S:
           if r.key == s.key: output (r,s)

   Cost (tuple-at-a-time, worst case) = B_R + (T_R × B_S)
   → For each of T_R outer tuples, re-scan all of S. Catastrophic for large inputs.
```

### 72.2 Block Nested-Loop Join (BNLJ) — the practical refinement

```text
   for each BLOCK (or chunk of M−2 blocks) of R:    ← read big chunks of outer
       for each block of S:                          ← scan inner once per chunk
           join all tuple pairs in the in-memory blocks

   Cost (one outer block at a time)        = B_R + (B_R × B_S)
   Cost (using M−2 buffer blocks for R)    = B_R + ⌈ B_R / (M−2) ⌉ × B_S
   → Choose the SMALLER relation as the OUTER (R) to minimize the inner re-scans.
```

**Worked example.** `B_R = 100`, `B_S = 500`, `M = 12` (so chunk = M−2 = 10 outer blocks):
```text
   inner re-scans = ⌈100/10⌉ = 10 → cost = 100 + 10×500 = 100 + 5000 = 5100 I/O.
   If we'd used S (500 blocks) as outer instead: 500 + ⌈500/10⌉×100 = 500 + 5000 = 5500.
   → smaller-as-outer saves I/O (5100 vs 5500). With more memory the gap widens.
```

### 72.3 Index Nested-Loop Join (INLJ) — when the inner side is indexed

```text
   for each tuple r in R:
       probe an INDEX on S's join attribute to fetch only matching S tuples

   Cost = B_R + ( T_R × c )   where c = cost of one index probe
                                 (≈ index height + matching-record fetches)
   → Excellent when S has a B+/hash index on the join key and R is small.
```

### 72.4 Sort-Merge Join (SMJ) — for sorted inputs / sorted output

```text
   1. Sort R and S on the join attribute (external sort, §70) IF not already sorted.
   2. Merge: advance two pointers in lockstep, matching equal keys.

   Cost = (sort R) + (sort S) + (B_R + B_S)    [merge is one sequential pass each]
        = B_R + B_S            IF both already sorted (e.g., a clustering index exists)
   → Great when inputs are already sorted, or the query needs sorted output anyway
     (ORDER BY on the join key). Handles equi-joins (and naturally extends to some band joins).
```

### 72.5 Hash Join (HJ) — the workhorse for large equi-joins

```text
   GRACE / partitioned hash join:
   1. PARTITION phase: hash BOTH R and S on the join key into k partitions
      (chosen so each partition of the smaller relation fits in memory).
   2. PROBE phase: for each partition pair, BUILD an in-memory hash table on the
      smaller partition, then PROBE it with the larger partition's tuples.

   Cost ≈ 3 × (B_R + B_S)
          (read both during partition + write both partitions + read both during probe)
        = B_R + B_S   for a simple in-memory hash join if the smaller relation fits in M.
   → The default for large EQUI-joins with no useful index/sort. Equality only
     (a hash gives no help for < or >). Sensitive to memory and to hash skew.
```

### 72.6 Choosing among them — the decision the optimizer makes

| Algorithm | Best when | Join types | Needs |
|-----------|-----------|------------|-------|
| **BNLJ** | One relation is small; no index/sort | any (incl. `<`, `≠`) | just memory |
| **Index NLJ** | Inner has an index on the join key; outer small | equi (and index-supported ranges) | an index |
| **Sort-Merge** | Inputs already sorted, or sorted output needed | equi (+ some band) | sort or sorted input |
| **Hash** | Large equi-join, no index/sort, enough memory | **equi only** | memory; equality |

> **The recurring principle:** there is no universally best join; the optimizer estimates each algorithm's cost from statistics and chooses. A hash join may beat a nested-loop by orders of magnitude on large unindexed inputs, but for a tiny outer table against an indexed inner table, index-nested-loop wins. Picking the join algorithm (and order, §74) is *the* lever in query performance.

---

#### Interview Questions — Join Algorithms

##### EASY — *In a block nested-loop join, which relation should be the outer one, and why?* (≈3 min)

The **smaller** relation should be the outer one. In BNLJ, the inner relation is scanned once per chunk of the outer relation, so the number of inner re-scans is `⌈B_outer / (M−2)⌉`. Making the *smaller* relation the outer minimizes the outer's block count, which minimizes how many times the (larger) inner must be re-read — reducing total I/O. (Conversely, putting the big relation outer forces many re-scans of the inner.)

##### MEDIUM — *Compute the cost of a block nested-loop join with B_R=200, B_S=1000, M=22, and say when you'd prefer a hash join instead.* (≈5 min)

With M=22, the chunk size for the outer is M−2 = 20 blocks. Choosing the **smaller** relation R (200 blocks) as outer: inner re-scans = ⌈200/20⌉ = 10, so cost = B_R + 10×B_S = 200 + 10×1000 = **10,200 I/O**. (If S were outer: 1000 + ⌈1000/20⌉×200 = 1000 + 50×200 = 11,000 — worse, confirming smaller-as-outer.) A **hash join** would cost ≈ 3×(B_R + B_S) = 3×1200 = **3,600 I/O** — about 3× cheaper here — so for this large *equi-join* with no useful index, hash join is clearly preferable. You'd stick with BNLJ instead when: the join is *not* an equi-join (hash join can't do `<`/`≠`), memory is too small for hash partitions to fit, the inputs are tiny (BNLJ's simplicity wins), or hash skew would make partitions wildly uneven. The general rule: for large equi-joins without indexes or useful sort orders, hash join's ~3(B_R+B_S) usually beats BNLJ's B_R + ⌈B_R/(M−2)⌉×B_S.

##### HARD — *Given two relations, walk through how you'd decide which join algorithm the optimizer should pick, and what statistics drive the decision.* (≈7 min)

The optimizer estimates the cost of each viable algorithm from catalog **statistics** and picks the cheapest, reasoning roughly as follows. First, **is there a usable index on a join key?** If the inner relation has a B+/hash index on the join column *and* the outer relation is small (or highly filtered), **index-nested-loop** is often the winner: cost ≈ `B_outer + T_outer × (index_probe_cost)`, which is tiny when `T_outer` is small — so the optimizer needs the *outer cardinality* (after applying any selection predicates, via selectivity estimates, §73) and the *index height/clustering*. Second, **are the inputs already sorted** on the join key (e.g., a clustering index exists), or does the query need sorted output anyway (`ORDER BY` / a later merge)? If so, **sort-merge join** is attractive because the sort cost is already "paid" or reusable; cost ≈ `B_R + B_S` if sorted, or plus external-sort cost if not — so the optimizer checks for *interesting orders* (sort orders useful elsewhere in the plan). Third, for a **large equi-join with no helpful index or sort**, **hash join** (≈ `3(B_R + B_S)`) is usually best, *provided* there's enough memory for the smaller relation's partitions to fit and the join keys aren't badly skewed — so the optimizer needs *relation sizes* (`B_R`, `B_S`), *available memory* (M), and ideally *value-distribution* info to anticipate skew. Fourth, **block-nested-loop** is the fallback when nothing else applies — non-equi joins (`<`, `≠`), or one relation small enough that `B_R + ⌈B_R/(M−2)⌉×B_S` is competitive. Crucially, the *join ordering* and *join algorithm* choices interact: the optimizer doesn't choose them in isolation but searches over combinations (§74), because the output size of one join (estimated via *join cardinality* = `T_R × T_S / max(V(A,R), V(A,S))`, §73) becomes the input size of the next, and a misestimate cascades. The statistics that drive all of this: relation cardinalities and block counts, the number of distinct values per join column (`V(A,R)`) for cardinality estimation, index existence/height/clustering, value histograms for skew and selectivity, and available buffer memory. The depth signal: recognizing the decision is *cost-based*, naming the specific statistics each algorithm's cost formula consumes, and noting that join-algorithm choice can't be fully separated from join-order choice because intermediate-result sizes (cardinality estimates) feed forward.

---

## 73. Cost & Cardinality Estimation

The optimizer can't *measure* a plan's cost (that would mean running it); it must **estimate** from **statistics**. This is the optimizer's most fragile component — and a deep interview topic.

### 73.1 The statistics the optimizer keeps

For each relation/index, the catalog stores: number of tuples `n_R`, number of blocks `b_R`, number of **distinct values** per attribute `V(A, R)`, the min/max of attributes, and increasingly **histograms** of value distributions. These are refreshed by `ANALYZE` / `UPDATE STATISTICS` (Part 2 §7 — stale stats are a top cause of sudden slow queries).

### 73.2 Selectivity formulas (under the uniformity assumption)

**Selectivity** = the fraction of rows a predicate passes. Estimated result size = `n_R × selectivity`.

```text
   σ(A = v):        selectivity ≈ 1 / V(A,R)          (uniform: each value equally likely)
                    estimated rows ≈ n_R / V(A,R)
   σ(A > v):        selectivity ≈ (max(A) − v) / (max(A) − min(A))
   σ(A < v):        selectivity ≈ (v − min(A)) / (max(A) − min(A))
   AND (P1 ∧ P2):   selectivity ≈ s1 × s2             (INDEPENDENCE assumption)
   OR  (P1 ∨ P2):   selectivity ≈ s1 + s2 − s1×s2
   JOIN R⋈S on A:   estimated size ≈ (n_R × n_S) / max( V(A,R), V(A,S) )
```

### 73.3 Worked estimation

```text
   Employee: n = 100,000 rows; V(dept, Employee) = 50 distinct departments;
             salary range [20000, 200000].

   σ(dept = 'Sales')         → 100000 / 50 = 2000 rows
   σ(salary > 150000)        → (200000−150000)/(200000−20000) = 50000/180000 ≈ 0.278
                              → 100000 × 0.278 ≈ 27,800 rows
   σ(dept='Sales' AND salary>150000) → 0.02 × 0.278 ≈ 0.00556 → ≈ 556 rows (independence)
```

### 73.4 Histograms — escaping the uniformity lie

The uniformity assumption (every value equally common) is often false — real data is **skewed** (a few departments hold most employees). **Histograms** record the actual distribution:
- **Equi-width:** divide the value range into equal-width buckets, store the count per bucket.
- **Equi-depth (equi-height):** divide so each bucket holds (roughly) the *same number of rows* — better for skew, because it gives fine resolution where data is dense.

With histograms, `σ(salary > 150000)` reads the relevant buckets' counts rather than assuming uniform spread — dramatically improving estimates on skewed data, which is why all serious optimizers use them.

### 73.5 Why estimation is "the Achilles' heel"

Errors **compound** through a multi-join plan: a 10× underestimate of the first join's output becomes the (wrong) input size for the second join's cost, which misleads the third, and so on — so a small early error can balloon into a catastrophically bad plan choice. The independence and uniformity assumptions are frequently violated (correlated columns — `city` and `zip` — break independence). This is *the* reason production queries sometimes pick terrible plans despite a "smart" optimizer, and why features like multi-column statistics, query hints, and adaptive/runtime re-optimization exist.

---

#### Interview Questions — Cost Estimation

##### EASY — *What does "selectivity" mean, and how is it used?* (≈2 min)

Selectivity is the fraction of a relation's rows that a predicate passes — e.g., a selectivity of 0.02 means ~2% of rows match. The optimizer multiplies it by the table's row count to estimate the result size, which it then uses to choose access paths (index vs. scan) and join algorithms/orders. Lower selectivity (fewer matches) favors indexes; higher selectivity favors scans.

##### HARD — *Why is cardinality estimation called the "Achilles' heel" of query optimization?* (≈6 min)

Because the optimizer's plan choice is only as good as its row-count estimates, and those estimates rest on assumptions that are routinely wrong *and* whose errors *compound multiplicatively* through a plan. Two foundational assumptions drive the formulas: **uniformity** (every value of an attribute is equally common) and **independence** (predicates on different attributes are uncorrelated, so combined selectivity = product). Real data violates both: distributions are **skewed** (a few values dominate), and columns are often **correlated** (`city` and `zip_code`, `make` and `model`) so that `selectivity(city='X' AND zip='Y')` is far higher than `s(city)×s(zip)` would predict. Histograms fix the uniformity problem for single columns but don't capture cross-column correlation by default. The truly damaging part is **error propagation in multi-join queries**: the optimizer estimates the output cardinality of the first join, uses *that* as the input size to cost the second join, and so on up the tree — so if the first estimate is off by 10×, every downstream cost is computed on a wrong input size, and the compounded error can be orders of magnitude by the time several joins stack. Since join-order and join-algorithm decisions are made *on these estimates*, a large compounded error leads the optimizer to confidently pick a plan that's catastrophically slow (e.g., choosing nested-loop because it underestimated the inner cardinality, then iterating over millions of rows). And the optimizer has no feedback at planning time — it commits to the plan before seeing real cardinalities. This is why estimation, not the search algorithm, is usually the weakest link, and why mitigations exist: multi-column/extended statistics (capture correlation), sampling, query hints (let humans override), and **adaptive query execution** that re-optimizes mid-flight when actual row counts diverge from estimates (modern Spark, Oracle, SQL Server). The depth signal: identifying both flawed assumptions (uniformity *and* independence), explaining the *multiplicative compounding* through join trees, connecting it to concrete bad-plan outcomes, and naming the real-world mitigations.

---

## 74. Query Optimization

The final stage: choosing a good physical plan from the exponentially many equivalent ones. Two complementary approaches.

### 74.1 Heuristic (rule-based) optimization — relational-algebra rewriting

Apply equivalence-preserving transformations that are *almost always* beneficial, without costing (Part 1 §17 showed selection pushdown as the optimizer's "first lesson"):

```text
   1. PUSH SELECTIONS DOWN (selection pushdown): apply σ as early as possible
      (before joins) → smaller intermediate relations → cheaper joins.
   2. PUSH PROJECTIONS DOWN: drop unneeded columns early → narrower tuples.
   3. CONVERT  σ over ×  INTO joins: σ_θ(R × S) → R ⋈_θ S (use a real join algorithm).
   4. Reorder joins so the MOST RESTRICTIVE (smallest-output) joins happen first.
   5. Combine cascades of σ and π; evaluate common subexpressions once.
```

```text
   Before (naïve): π_name( σ_(dept='CSE' ∧ course='CS305')( Student × Enrollment ) )
                   → forms the ENTIRE Cartesian product first (huge), then filters.
   After (rewritten):
       π_name( ( σ_dept='CSE'(Student) ) ⋈ ( σ_course='CS305'(Enrollment) ) )
       → filter each input FIRST (tiny), then join the small results.
   Same answer, orders of magnitude cheaper. This is the algebra of Part 1 §17 in action.
```

### 74.2 Cost-based optimization — the System R approach

Heuristics aren't enough for **join ordering** (the dominant cost factor), so optimizers enumerate plans and cost them. The landmark technique is **System R's dynamic-programming join enumeration** (Selinger et al., 1979):

```text
   • Search space: the order in which to join n relations (n! orderings for left-deep trees;
     even more for bushy trees) — exponential, can't try all.
   • Dynamic programming: compute the best plan for every SUBSET of relations bottom-up:
       best plan for {A,B}, {A,C}, {B,C}  →  best for {A,B,C}  →  …  →  best for all.
     Reuses optimal sub-plans (optimal substructure) → prunes the exponential space to ~2ⁿ.
   • Restrict to LEFT-DEEP trees (each join's right input is a base relation) → pipelines well,
     smaller search space; modern optimizers also consider bushy trees for some queries.
   • INTERESTING ORDERS: keep a plan that produces a useful sort order (for a later
     merge join or ORDER BY) even if it's not the cheapest, because it may save a sort later.
   • Access-path selection: for each relation, cost scan vs each applicable index (§71).
   • Choose the join ALGORITHM per join (§72) as part of costing each sub-plan.
```

### 74.3 The two approaches together

Real optimizers (PostgreSQL, Oracle, etc.) combine them: heuristic rewrites simplify and normalize the query *logically*, then cost-based search selects the *physical* plan (join order, algorithms, access paths). For very many joins, the DP space still explodes, so optimizers fall back to **greedy** heuristics or **genetic** algorithms (PostgreSQL's GEQO kicks in past a join-count threshold).

> **Reading the result — `EXPLAIN`.** The plan the optimizer chose is visible via `EXPLAIN` / `EXPLAIN ANALYZE` (Part 2 §7). This is the single most important practical skill in database performance: a slow query's plan reveals the culprit — a sequential scan where an index was expected (stale stats? missing index?), a nested-loop on large inputs (a cardinality underestimate?), or a sort that spilled to disk (insufficient memory). Diagnosing from the plan is exactly the §73 estimation theory meeting reality.

---

#### Interview Questions — Query Optimization

##### EASY — *What is "selection pushdown" and why does it help?* (≈2 min)

Selection pushdown moves filtering predicates (`σ` / `WHERE` conditions) as early as possible in the query plan — applying them *before* joins rather than after. It helps because filtering first shrinks the relations that feed into the (expensive) join, so the join processes far fewer rows. Same result, much lower cost — it's the first and most reliable heuristic rewrite.

##### MEDIUM — *Why can't the optimizer just try every possible join order?* (≈4 min)

Because the number of join orders grows **factorially/exponentially** with the number of relations — *n!* orderings for left-deep trees alone, and many more for bushy trees — so for even a dozen-table join the space is astronomically large and exhaustively costing every plan would take longer than running the query. Instead, optimizers use **dynamic programming** (the System R approach): they compute the best plan for each *subset* of relations bottom-up, reusing optimal sub-plans (optimal substructure), which prunes the space to roughly 2ⁿ — still exponential but tractable for moderate join counts. They further restrict the shape (often to left-deep trees) and, when the join count is very high, fall back to **greedy or genetic** heuristics that find a good-enough plan without full enumeration (e.g., PostgreSQL's GEQO). The point: optimization itself must be cheap relative to execution, so the optimizer trades guaranteed-optimal for good-and-fast.

##### HARD — *Explain how System R's dynamic-programming optimizer prunes the join-ordering search space, and what "interesting orders" are for.* (≈7 min)

System R's insight is that join-order optimization has **optimal substructure**: the cheapest way to join a set of relations can be built from the cheapest ways to join its subsets. So instead of enumerating all *n!* orderings, it builds plans **bottom-up by subset size**: first cost the best access path for each single relation (scan vs. each index); then, for every *pair* of relations, find the cheapest plan to join them (trying each join algorithm and using the single-relation plans as inputs); then for every *triple*, find the cheapest by combining a best-2-subset plan with the remaining relation; and so on, up to the full set. Because the best plan for `{A,B,C,D}` is found by extending the already-computed best plans for its 3-relation subsets, each subset's optimal plan is computed *once* and reused, collapsing the cost from factorial to roughly **2ⁿ** (the number of subsets) — a dramatic pruning that makes ~10–15-way joins feasible. Restricting to **left-deep trees** (every join's right operand is a base relation, not another join result) shrinks the space further and produces plans that **pipeline** well (the outer relation streams through a chain of joins without materializing big intermediate results). The subtlety that makes the DP *correct* is **interesting orders**: naïvely, you'd keep only the single cheapest plan for each subset, but a *slightly more expensive* plan that happens to produce its output **sorted on a useful column** (a join key needed later, or the query's `ORDER BY`/`GROUP BY` column) can be globally cheaper because it lets a *later* operator use a **sort-merge join** or skip a sort entirely. So the optimizer keeps, for each subset, not just the cheapest plan but also the cheapest plan *for each interesting sort order* — pruning dominated plans (a plan is discarded only if another plan for the same subset is cheaper *and* has an equally-or-more-useful order). This preserves optimality across the whole tree while still pruning aggressively. The depth signal: explaining optimal-substructure → subset DP → 2ⁿ pruning, why left-deep trees are favored (pipelining + smaller space), and why interesting orders must be tracked separately (a locally suboptimal but well-ordered plan can win globally by saving a downstream sort) — this last point being the genuinely subtle part that distinguishes a deep answer.

---

## Further Reading (Part 6)

**Foundational work**
- R. Bayer & E. McCreight, "Organization and Maintenance of Large Ordered Indices" (1972) — the B-tree.
- D. Comer, "The Ubiquitous B-Tree" (1979) — the classic survey (and the source of much B+-tree exposition).
- P. Selinger et al., "Access Path Selection in a Relational Database Management System" (1979) — the System R optimizer paper; the origin of cost-based DP join ordering and interesting orders.
- R. Fagin et al., "Extendible Hashing — A Fast Access Method for Dynamic Files" (1979).

**Textbooks**
- Silberschatz, Korth & Sudarshan, *Database System Concepts* — "Indexing and Hashing," "Query Processing," "Query Optimization" use exactly this notation (cost formulas, B+-tree operations, join algorithms).
- Ramakrishnan & Gehrke, *Database Management Systems* — outstanding on join-algorithm cost analysis and external sort.
- Garcia-Molina, Ullman & Widom, *Database Systems: The Complete Book* — the most thorough on optimization and estimation.

**Practical**
- Markus Winand, *SQL Performance Explained* / use-the-index-luke.com — the best practitioner resource on indexes, clustering, and reading execution plans.
- CMU 15-445 lectures on storage indexes, sorting, joins, and query optimization (Andy Pavlo).
- PostgreSQL docs: "Indexes," "Using EXPLAIN," "Planner/Optimizer," and "Genetic Query Optimizer."

---

### Key Takeaways from Part 6

1. **An index trades read speed for write cost** — index what you filter/join/sort on; the search key need not be a relation key (§64).
2. **Three index axes:** dense/sparse, primary(clustering)/secondary, single/multilevel. Secondary indexes must be dense and can be *slower than a scan* at low selectivity (random I/O) (§65).
3. **B+ trees beat B-trees** for databases: data only in linked leaves → higher fanout → shorter tree (3–4 I/Os) → and excellent *sequential* range scans (§66–67).
4. **B+ trees self-balance** by splitting on insert and merging/redistributing on delete, growing/shrinking *at the root* to keep all paths equal length — guaranteeing O(log N) forever (§67).
5. **Hashing gives O(1) equality but no ranges;** extendible hashing grows incrementally (directory + local/global depth) without the global rehash that cripples static hashing (§68).
6. **The pipeline turns declarative SQL into a physical plan** (parse → algebra → rewrite → cost-based optimize → execute); the same query has many plans of wildly different cost (§69).
7. **External merge sort** costs `2B × (1 + ⌈log_(M−1)⌈B/M⌉⌉)` — a *step function* of memory; the `M ≥ √B` threshold gives the two-pass minimum (§70).
8. **Four join algorithms**, each with a cost formula: BNLJ (`B_R + ⌈B_R/(M−2)⌉·B_S`, smaller-as-outer), index-NLJ (indexed inner), sort-merge (sorted inputs), hash (`≈3(B_R+B_S)`, large equi-joins). No universal winner — the optimizer costs them (§72).
9. **Cost/cardinality estimation is the fragile core** — selectivity from statistics/histograms under uniformity+independence assumptions; errors **compound** through joins, the "Achilles' heel" (§73).
10. **Optimization = heuristic rewrites (pushdown) + cost-based search** (System R DP join ordering, left-deep trees, interesting orders); read the result with `EXPLAIN` (§74).

---

> **End of Part 6.** Part 7 (Programmability — views and the view-resolution/materialized-view distinction with refresh strategies, triggers and their firing semantics, stored procedures and functions, and cursors) continues the numbering from §74, before Part 8 moves beyond the relational core (NoSQL, CAP, distribution). Say the word and I'll build it at this depth.
