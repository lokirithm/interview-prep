# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 5) — Recovery & Storage

> **Continues from Part 4.** Part 4 promised, repeatedly, that "the log enables atomicity and durability" and deferred the mechanism here. This part delivers it. Section numbering continues from Part 4's §54, so Failure Classification begins at **§55**.
>
> **The single problem this part solves.** A transaction commits; the system loses power one millisecond later; some of that transaction's changes were still sitting in volatile RAM, never written to disk; meanwhile, some *other* transaction's half-finished changes *had* been flushed to disk to make room in memory. On restart, the database is a mess — committed work missing, uncommitted work present. **Recovery is the discipline of reconstructing a correct, durable state from this wreckage**, and it rests on one idea: *write down what you're about to do, in a safe place, before you do it.* That idea is the **write-ahead log**, and everything here is its elaboration.
>
> **Why storage sits alongside recovery.** Recovery is only meaningful against a model of *where data lives and how slow it is to get there*. So this part also covers the storage hierarchy, buffer management, and file organization — the physical substrate (the *internal schema* of Part 1 §9) that recovery protects and that query processing (Part 6) optimizes over.

---

## 55. Failure Classification & the Recovery Problem

### 55.1 The kinds of failure

Recovery techniques are designed against a *classification* of failures, because each kind needs a different response:

| Failure type | What happens | Lost? | Recovery response |
|--------------|--------------|-------|-------------------|
| **Transaction failure** | One transaction can't complete: a *logical error* (bad input, constraint violation, division by zero) or a *system-enforced abort* (deadlock victim, §53) | That transaction's work | **Undo** the transaction (roll back via the log) |
| **System crash** | Power loss, OS panic, hardware fault — **volatile memory (RAM, buffer pool) is lost**; non-volatile disk survives | Everything in RAM: uncommitted work *and* committed-but-unflushed work | **Redo** committed transactions, **undo** uncommitted ones (the main job, §60) |
| **Media failure** | Disk itself fails — non-volatile storage is corrupted/lost | The data files themselves | Restore from **backup/archive** + replay the **archived log**; or rely on **replication/RAID** (Part 8) |

The **system crash** is the central case the log-based recovery machinery targets. Media failure is handled at a different layer (backups, RAID, replicas) because the log itself may be on the failed disk.

### 55.2 The fundamental difficulty, stated precisely

The reason recovery is *hard* is the gap between **the buffer pool (volatile)** and **the disk (non-volatile)**, combined with two performance-driven realities:

1. To run fast, the buffer manager (§62) sometimes writes an **uncommitted** transaction's dirty page to disk to free a memory frame (the **steal** policy). So *uncommitted changes can be on disk*.
2. To make `COMMIT` fast, the system does **not** force all of a transaction's data pages to disk at commit — it only forces the *log* (the **no-force** policy). So *committed changes can be missing from disk*.

After a crash, disk is therefore an unreliable mixture: it may contain changes that should be erased (uncommitted, stolen) and lack changes that should be present (committed, not forced). Recovery must fix *both* — which is exactly why it needs *both* **undo** and **redo**. §58 makes this precise.

> **Real-world analogy.** Think of the buffer pool as a cluttered desk and the disk as a filing cabinet. To clear desk space you sometimes file away a half-finished form (steal → uncommitted on disk). To leave the office quickly you only update your *to-do list* (the log), not refile everything (no-force → committed not on disk). If the building burns down (crash), your to-do list — kept in a fireproof box (stable storage) — is what lets you reconstruct exactly which forms were truly finished and which were abandoned.

---

#### Interview Questions — Failure & the Recovery Problem

##### EASY — *Name the three classes of failure and the basic response to each.* (≈2 min)

Transaction failure (undo the one transaction), system crash (redo committed transactions and undo uncommitted ones — volatile memory is lost but disk survives), and media failure (restore from backup and replay the archived log, or rely on replication/RAID since the disk itself is gone).

##### HARD — *Why does a system crash require both undo and redo, rather than just one?* (≈6 min)

Because two independent performance optimizations leave the disk in a *mixed* incorrect state after a crash, and each optimization creates the need for one of the two operations. (1) The **steal** buffer policy lets the buffer manager evict and write an *uncommitted* transaction's dirty page to disk before that transaction commits — necessary so that a long transaction doesn't monopolize memory. Consequently, after a crash the disk may contain changes from transactions that never committed, and these must be **undone** (rolled back to their before-images). (2) The **no-force** commit policy means that when a transaction commits, the system flushes only its *log records* to disk, not its modified data pages (which may stay in the buffer pool) — necessary so that `COMMIT` is fast (a sequential log write, not scattered random data-page writes). Consequently, after a crash the disk may be *missing* changes from transactions that *did* commit, and these must be **redone** (reapplied from the log's after-images). So undo cleans up the steal policy's residue (uncommitted-on-disk), and redo recovers the no-force policy's omission (committed-not-on-disk). If a system used **no-steal + force** instead, it would need *neither* undo nor redo — but it would pay brutal performance costs (memory pressure from pinning all dirty pages until commit, plus a storm of random writes at every commit). Real systems universally choose **steal + no-force** for performance and therefore *must* implement both undo and redo, which is precisely what ARIES does (§60). The depth signal: tying each of undo/redo to the specific buffer/commit policy that necessitates it, and recognizing the policy choice is a deliberate performance trade-off, not an accident.

---

## 56. Storage Hierarchy, Stable Storage & Disk Access Cost

Recovery and query processing both reason about *where data lives* and *how expensive it is to reach*. This is the physical foundation.

### 56.1 The memory hierarchy

```text
        FASTER, SMALLER, COSTLIER, more VOLATILE
   ▲    ┌──────────────────────────────────────────────┐
   │    │ CPU registers        ~1 ns      volatile      │
   │    │ L1/L2/L3 cache        ns         volatile      │
   │    │ Main memory (RAM)    ~100 ns     volatile      │  ← buffer pool lives here
   │    ├──────────────────────────────────────────────┤
   │    │ Flash / SSD          ~10–100 µs  NON-volatile  │  ← data + log
   │    │ Magnetic disk (HDD)  ~5–10 ms    NON-volatile  │  ← data + log + archive
   │    │ Optical / Tape        seconds    NON-volatile  │  ← backups, archive log
   ▼    └──────────────────────────────────────────────┘
        SLOWER, LARGER, CHEAPER, more PERSISTENT
```

Three categories matter for recovery:
- **Volatile storage** (RAM, cache) — fast, but contents vanish on power loss. The buffer pool is here.
- **Non-volatile storage** (SSD, HDD) — survives a crash, but a single device can still *fail* (media failure).
- **Stable storage** — a *logical idealization*: storage that survives **any** single failure, approximated in practice by **replicating** each block across multiple independent non-volatile devices (e.g., RAID-1 mirroring, or writing the log to redundant disks). The log must live on (something approximating) stable storage, or recovery itself could be lost.

### 56.2 Magnetic disk geometry and the access-cost model

A spinning disk is organized as platters → **tracks** (concentric rings) → **sectors** (the smallest addressable unit), with vertically-aligned tracks forming a **cylinder**. The DBMS reads/writes in units of **blocks (pages)** — typically 4 KB–16 KB — never single bytes.

The time to access one block is the sum of three components:

```text
   Disk access time  =  SEEK time      (move the arm to the right track)
                     +  ROTATIONAL latency (wait for the sector to spin under the head)
                     +  TRANSFER time  (read the block's bytes)
```

**Worked numerical (memorize the method).** Suppose: average seek = 4 ms; disk spins at 7200 RPM; transfer rate = 100 MB/s; block size = 4 KB.

```text
   Rotational latency (average) = half a rotation.
       7200 RPM  →  60/7200 s per rotation = 8.33 ms per rotation
       average rotational latency = 8.33 / 2 ≈ 4.17 ms
   Transfer time for one 4 KB block = 4 KB / 100 MB/s = 4096 / (100×10⁶) s ≈ 0.04 ms

   Time for ONE random block ≈ 4 + 4.17 + 0.04 ≈ 8.21 ms
```

Now the decisive lesson — **random vs sequential I/O**:

```text
   Reading 1000 blocks RANDOMLY scattered:
       1000 × (seek + rot + transfer) ≈ 1000 × 8.21 ms ≈ 8210 ms  (≈ 8.2 seconds)

   Reading 1000 blocks SEQUENTIALLY (contiguous):
       one seek + one rotational latency + 1000 transfers
       ≈ 4 + 4.17 + (1000 × 0.04) ≈ 48 ms  (≈ 0.05 seconds)

   Sequential is ~170× faster here.
```

> **Why this number governs everything downstream.** The colossal gap between random and sequential disk I/O is *the* reason for almost every physical-design decision in a DBMS: why indexes are **B+ trees** (shallow, few random seeks — Part 6), why the **log is sequential** (append-only → no seeks → fast commits — §57), why the buffer pool exists (avoid touching disk at all — §62), why query optimizers count *block accesses* not CPU ops (Part 6), and why columnar storage prizes sequential scans (§63). When a cost model says "minimize I/O," it means "minimize *random* I/O" first of all. SSDs shrink seek time toward zero (no moving parts) but introduce their own asymmetries (writes slower than reads, erase-before-write, write amplification), so sequentiality still matters, just less dramatically.

---

#### Interview Questions — Storage & Access Cost

##### EASY — *What are the three components of disk access time?* (≈2 min)

Seek time (moving the read/write head to the correct track), rotational latency (waiting for the desired sector to rotate under the head), and transfer time (reading/writing the block's bytes). Seek and rotational latency dominate for random access; transfer dominates for large sequential reads.

##### MEDIUM — *Why do database cost models count "block accesses" instead of CPU instructions?* (≈4 min)

Because for disk-resident data, the bottleneck is overwhelmingly I/O, not computation: a single random block access (~8 ms on an HDD) is roughly *millions* of CPU cycles, so the number of blocks read from disk dwarfs everything the CPU does in between. Counting CPU instructions would optimize the wrong thing. By making the *block access* the unit of cost, the optimizer (Part 6) focuses on what actually determines query latency — how many pages must be fetched, and whether they're fetched sequentially or randomly. (On in-memory or SSD-resident workloads this assumption weakens, which is why modern in-memory engines re-introduce CPU-cycle and cache-miss accounting — Part 8.)

##### HARD — *Estimate the time difference between reading a 1 GB table fully sequentially versus as 250,000 random 4 KB blocks, and explain what design choices this justifies.* (≈6 min)

With 4 KB blocks, 1 GB ≈ 262,144 blocks (call it ~250,000 for the random case). Using the §56.2 figures (seek 4 ms, avg rotational latency ~4.17 ms, transfer ~0.04 ms/block): **Sequential** = one seek + one rotational latency + all transfers ≈ 4 + 4.17 + (262,144 × 0.04 ms) ≈ 4 + 4.17 + 10,486 ms ≈ **~10.5 seconds** (transfer-dominated, as it should be for a big scan). **Random** = 250,000 × (4 + 4.17 + 0.04) ms ≈ 250,000 × 8.21 ms ≈ 2,052,500 ms ≈ **~34 minutes**. The random pattern is on the order of *200× slower*, because each access pays the full seek + rotational penalty that the sequential read amortizes across the whole run. This single fact justifies: (1) **B+-tree indexes** with high fanout and shallow height, so a point lookup costs only ~3–4 random seeks instead of a full scan, and so range scans walk *sequentially* along leaf pages (Part 6); (2) the **write-ahead log being append-only/sequential**, making the commit-time durability write cheap (§57); (3) **clustering** related rows physically together so range queries become sequential (Part 2 §30.3); (4) the **buffer pool**, to avoid disk entirely for hot pages (§62); and (5) optimizer heuristics that prefer a sequential scan over an index when a query touches a large fraction of a table — because at high selectivity, many random index lookups lose to one big sequential scan (the "index isn't always faster" lesson, Part 6). The depth signal: doing the arithmetic to get the order-of-magnitude, attributing the gap to the per-access seek/rotational fixed cost, and connecting it to the concrete structures (B+ trees, sequential log, clustering, buffer pool) that exist *because* of it.

---

## 57. Log-Based Recovery: The Log & Write-Ahead Logging

### 57.1 The log and its records

The **log** is an append-only sequence of records, kept on stable storage, recording every change to the database *before* the change is applied. Each **update log record** captures enough to both **undo** and **redo** the change:

```text
   <Ti, X, old_value, new_value>
     │    │     │          └── after-image (for REDO: reapply the new value)
     │    │     └── before-image (for UNDO: restore the old value)
     │    └── the data item changed
     └── the transaction id
```
Plus control records: `<Ti, START>`, `<Ti, COMMIT>`, `<Ti, ABORT>`, and (in ARIES) `<CHECKPOINT ...>` and compensation records (§60).

### 57.2 The Write-Ahead Logging (WAL) protocol — the one rule

WAL is the single principle that makes log-based recovery work. It has two parts:

```text
   WAL RULE:
     (1) The log record for an update must reach stable storage
         BEFORE the corresponding data page is written to disk.
              → guarantees UNDO is always possible (the before-image is safe on disk
                before any uncommitted change can land on disk)
     (2) All of a transaction's log records (through its COMMIT record) must reach
         stable storage BEFORE the COMMIT is acknowledged to the user.
              → guarantees DURABILITY/REDO (the after-images of a committed txn are
                safely logged, so they can be replayed even if the data pages weren't flushed)
```

The deep elegance: WAL lets the system be **lazy about flushing data pages** (slow, random) while being **strict about flushing the log** (fast, sequential, append-only). Commit waits only for a sequential log write, not for scattered data-page writes — which is why WAL is what makes the high-performance **steal + no-force** policy *safe*.

> **This is the resolution of the Part 4 §43.5 hard question.** One append-only log, holding old-and-new values, simultaneously enables undo (atomicity) and redo (durability). The WAL ordering rule is the linchpin: log-before-data and log-before-commit-ack.

### 57.3 Why the log is sequential (tying back to §56)

The log is *append-only*: every record is written at the end. On disk, this means **no seeks** — the head stays on the log's track and writes contiguously. Per §56.2's numbers, this makes log writes ~170× cheaper than random data writes, so forcing the log at commit is affordable while forcing data pages would not be. The append-only design is not incidental; it's *why* WAL is fast enough to use on every commit.

---

#### Interview Questions — Log & WAL

##### EASY — *What does a single update log record contain, and why both old and new values?* (≈2 min)

It contains the transaction id, the data item, its **old value** (before-image), and its **new value** (after-image). The old value is needed for **undo** (restoring state if the transaction aborts or didn't commit); the new value is needed for **redo** (reapplying the change if the transaction committed but its data page wasn't yet flushed). Both are required because real systems use steal + no-force and thus need both operations.

##### HARD — *State the write-ahead logging rule and explain precisely what breaks if you violate each half of it.* (≈6 min)

WAL has two ordering requirements. **(1) Log-before-data:** the log record describing an update must be on stable storage *before* the modified data page is written to disk. If violated — a dirty (possibly uncommitted) data page reaches disk *before* its log record — then after a crash, that uncommitted change is sitting in the data file but there's *no log record containing its before-image*, so recovery has no way to undo it; the uncommitted change becomes permanently embedded in the database, violating atomicity. **(2) Log-before-commit-acknowledgment:** all of a transaction's log records, including its COMMIT record, must be on stable storage *before* the system tells the user "committed." If violated — the user is told a transaction committed but its log records are still in volatile memory — then a crash at that instant loses those records; on restart, recovery sees no evidence the transaction committed (or only partial evidence), so it *won't* redo the committed changes, and a transaction the user was *promised* was durable silently vanishes, violating durability. So the first half protects **undo/atomicity** (you always have the before-image on disk before any uncommitted data can be on disk), and the second protects **redo/durability** (you always have the after-images and the commit decision on disk before promising the user). The unifying insight: WAL decouples the *fast, mandatory* log flush from the *slow, deferrable* data-page flush — and the two ordering rules are exactly what make that decoupling safe. The depth signal: identifying that each half guards a *different* ACID property and naming the concrete corruption that results from each violation.

---

## 58. Steal/No-Force, Undo/Redo, and Deferred vs Immediate Update

### 58.1 The buffer-policy matrix that determines recovery work

The recovery operations a system needs follow directly from two independent buffer-management choices:

```text
   STEAL?  — may an UNCOMMITTED transaction's dirty page be written to disk
             (to free a buffer frame)?
       STEAL    → uncommitted changes can reach disk → must be able to UNDO
       NO-STEAL → uncommitted changes never on disk  → no UNDO needed

   FORCE?  — are all of a transaction's dirty pages forced to disk at COMMIT?
       FORCE    → committed changes always on disk → no REDO needed
       NO-FORCE → committed changes may not be on disk → must be able to REDO
```

| Policy | UNDO needed? | REDO needed? | Performance |
|--------|--------------|--------------|-------------|
| **No-Steal + Force** | No | No | **Worst** — memory pressure (pin all dirty pages) + commit storm (force scattered writes) |
| **No-Steal + No-Force** | No | Yes | Moderate |
| **Steal + Force** | Yes | No | Moderate |
| **Steal + No-Force** | **Yes** | **Yes** | **Best** — flexible buffer use + fast commits (log-only force) |

**Real systems choose Steal + No-Force** for performance, and therefore implement *both* undo and redo — which is exactly why ARIES (§60) is an undo/redo algorithm. The "no undo, no redo" corner (No-Steal + Force) sounds attractive but is performance-prohibitive in practice.

### 58.2 Deferred vs immediate update (two classical recovery styles)

Before ARIES unified everything, textbooks distinguished two simpler update disciplines:

- **Deferred update (NO-UNDO/REDO).** All writes are buffered and *deferred* — nothing is written to the database (disk) until the transaction commits; only after the COMMIT log record is durable are the changes applied. Since no uncommitted change ever reaches the database, **undo is never needed**; but committed changes might not be applied yet at crash time, so **redo is needed**. Corresponds to *no-steal*. Simple, but limits transaction size (all changes held until commit).
- **Immediate update (UNDO/REDO).** Writes are applied to the database (buffer, possibly flushed to disk) *as they happen*, before commit. So uncommitted changes can reach disk → **undo needed**; and committed changes might not be flushed → **redo needed**. Corresponds to *steal + no-force*. More flexible, the basis of real systems.

> **The throughline:** "deferred vs immediate" is just the textbook framing of "no-steal vs steal," and the undo/redo requirement falls out mechanically. Don't memorize four cases as unrelated facts — derive them from the two policy questions.

---

#### Interview Questions — Buffer Policies & Update Styles

##### EASY — *Which buffer policy combination requires neither undo nor redo, and why isn't it used?* (≈3 min)

**No-Steal + Force.** No-steal means uncommitted dirty pages are never written to disk (so nothing uncommitted to undo); force means all of a transaction's pages are flushed at commit (so committed changes are always on disk — nothing to redo). It isn't used because both halves are performance-killers: no-steal pins dirty pages in memory until commit (memory pressure, can't handle large transactions), and force triggers a storm of random data-page writes at every commit (slow commits). Real systems prefer Steal + No-Force and pay for it with an undo/redo recovery algorithm.

##### MEDIUM — *Explain why "immediate update" needs both undo and redo.* (≈4 min)

Immediate update applies a transaction's writes to the database (buffer, and potentially flushed to disk by the steal policy) *before* the transaction commits. This means: (a) an *uncommitted* transaction's changes can be on disk when a crash hits, so recovery must **undo** them to restore atomicity; and (b) because commit doesn't force all data pages (no-force), a *committed* transaction's changes might still be only in the (now-lost) buffer pool at crash time, so recovery must **redo** them from the log to restore durability. Immediate update is the steal + no-force combination, so it inherits both requirements — which is the realistic, high-performance choice and the reason ARIES is an undo/redo algorithm.

---

## 59. Checkpoints

### 59.1 The problem checkpoints solve

Without checkpoints, recovery after a crash would have to scan the *entire* log from the beginning of time — redoing and undoing across the whole history — which is intractable for a long-running system. A **checkpoint** is a periodically-recorded point that *bounds how far back recovery must look*.

### 59.2 Simple (consistent) checkpoint

```text
   1. Stop accepting new transactions; let active ones quiesce.
   2. Force ALL dirty buffer pages to disk.
   3. Force the log (including a <CHECKPOINT> record listing active transactions) to disk.
   4. Resume.
```
After this, every change before the checkpoint is guaranteed on disk, so recovery need not redo anything before it. **But** the quiesce-and-flush-everything stalls the whole system — unacceptable for high-throughput databases.

### 59.3 Fuzzy checkpoint (what real systems use)

A **fuzzy checkpoint** avoids the stall by *not* flushing all dirty pages and *not* quiescing:

```text
   1. Write a <BEGIN_CHECKPOINT> record.
   2. Snapshot the Transaction Table (active txns) and the Dirty Page Table
      (pages dirty in the buffer + their earliest-dirtying LSN) into the log.
   3. Write an <END_CHECKPOINT> record.  (Normal transaction processing continues throughout.)
   4. The dirty pages are flushed LAZILY in the background, not synchronously.
```
The checkpoint records the *bookkeeping* (which transactions were active, which pages were dirty) so that recovery's **analysis pass** (§60) can reconstruct the state and know where redo must start — without the system ever halting. ARIES uses fuzzy checkpoints; this is the modern standard.

---

#### Interview Questions — Checkpoints

##### EASY — *What problem does a checkpoint solve?* (≈2 min)

It bounds how much of the log recovery must process. Without checkpoints, recovery would scan the entire log from the start; a checkpoint records a recent known-good point so recovery only needs to consider activity from around the last checkpoint onward.

##### MEDIUM — *Why do high-performance systems use fuzzy checkpoints instead of consistent (simple) checkpoints?* (≈4 min)

A simple/consistent checkpoint must *quiesce* the system (stop new work, let active transactions settle) and **force every dirty page to disk** before recording the checkpoint — which stalls the entire database for the duration, unacceptable under high throughput. A **fuzzy checkpoint** instead just records the *metadata* needed for recovery (the active-transaction table and the dirty-page table, with the earliest log positions that dirtied each page) between a begin- and end-checkpoint record, while normal transaction processing continues uninterrupted and dirty pages are flushed lazily in the background. Recovery's analysis pass uses that recorded metadata to reconstruct where to begin redo, so correctness is preserved without ever halting the system. The trade-off: fuzzy checkpoints make recovery slightly more involved (it must reconcile the snapshot with subsequent log activity), but they eliminate the throughput-destroying stall — a worthwhile exchange that ARIES embraces.

---

## 60. ARIES — The Algorithm Real Databases Use

**ARIES** (Algorithm for Recovery and Isolation Exploiting Semantics), developed by **C. Mohan and colleagues at IBM (≈1992)**, is the recovery algorithm that underlies most production engines' design (DB2, and conceptually SQL Server, and the WAL designs of others). It implements **steal + no-force** with **fuzzy checkpoints**, and it is the canonical "hard" recovery topic.

### 60.1 The three guiding principles

1. **Write-Ahead Logging (§57)** — log before data; log-through-commit before commit-ack.
2. **Repeating history during redo** — on restart, ARIES **first reapplies *all* logged updates** (even those of transactions that will ultimately be undone), reconstructing the database to its *exact state at the moment of the crash*, and *then* undoes the losers. This counterintuitive "redo everything, then undo" approach is ARIES's signature, and it's what makes recovery clean and idempotent under steal + no-force.
3. **Logging changes during undo (Compensation Log Records)** — when undoing an update, ARIES writes a **CLR** recording the undo action, so that if recovery *itself* crashes mid-undo, the restart doesn't redo-then-re-undo the same work; CLRs make undo **restartable** and guarantee each action is undone exactly once.

### 60.2 The data structures

```text
   Per log record:  LSN (Log Sequence Number) — monotonically increasing, unique, the record's address.
   Per data page:   pageLSN — the LSN of the most recent log record whose update is reflected on this page.
                     (Used in redo to skip already-applied changes → idempotent redo.)
   Transaction Table (TT): one entry per active transaction → its lastLSN (most recent log record)
                           and status (running / committing).
   Dirty Page Table (DPT): one entry per page dirty in the buffer → its recLSN
                           (the LSN that FIRST dirtied it since it was last flushed to disk).
```

### 60.3 The three passes

```text
   ┌───────────────────────────────────────────────────────────────────────────┐
   │ PASS 1 — ANALYSIS  (scan FORWARD from the last checkpoint)                   │
   │   • Rebuild the Transaction Table and Dirty Page Table as of the crash.      │
   │   • Identify WINNERS (committed) and LOSERS (active/uncommitted at crash).   │
   │   • Compute RedoLSN = smallest recLSN in the DPT → where the redo pass starts.│
   └───────────────────────────────────────────────────────────────────────────┘
   ┌───────────────────────────────────────────────────────────────────────────┐
   │ PASS 2 — REDO  (scan FORWARD from RedoLSN)  — "repeat history"               │
   │   • For each update log record, REAPPLY it to the page UNLESS already        │
   │     reflected: skip if the page's pageLSN ≥ the record's LSN, or the page    │
   │     isn't in the DPT, or recLSN > LSN.                                        │
   │   • Redo applies to WINNERS AND LOSERS alike → DB now matches the crash state.│
   └───────────────────────────────────────────────────────────────────────────┘
   ┌───────────────────────────────────────────────────────────────────────────┐
   │ PASS 3 — UNDO  (scan BACKWARD)                                                │
   │   • Undo the updates of LOSER transactions only, in reverse LSN order.        │
   │   • For each undo, write a CLR (with undoNextLSN pointing to the next record  │
   │     to undo for that txn) → makes undo restartable & exactly-once.            │
   │   • Continue until all losers are fully rolled back; write <END> records.     │
   └───────────────────────────────────────────────────────────────────────────┘
```

### 60.4 Why "repeat history" (redo *everything* first) is the clever part

Naïvely, you'd want to undo losers and redo only winners. ARIES instead redoes *everything* — including changes by transactions it's about to undo — first. The reason: under **steal**, a loser's change might be on disk, *and* a later winner's change to the *same page* might depend on the page being in its post-loser state. By **reconstructing the exact crash state first** (repeating all history), every page is brought to a known, consistent point, and *then* losers are cleanly rolled back with proper before-images and CLRs. This sidesteps a tangle of edge cases that arise if you try to be selective about what to redo, and it makes the algorithm robust to repeated crashes *during* recovery (idempotent redo via pageLSN; restartable undo via CLRs).

### 60.5 Compensation Log Records (CLRs) in one picture

```text
   During UNDO of loser T:  for each update <T, X, old, new> being undone,
       write a CLR:  <T, X, restored old, undoNextLSN = LSN of T's PREVIOUS update>
   If recovery crashes mid-undo and restarts:
       redo replays the CLRs (they are redo-only), and undo resumes from the
       undoNextLSN of the last CLR — never re-undoing already-undone work.
   → Each update is undone exactly once, even across multiple recovery crashes.
```

---

#### Interview Questions — ARIES

##### EASY — *What are the three passes of ARIES, in order?* (≈2 min)

Analysis (scan forward from the last checkpoint to rebuild the transaction and dirty-page tables and identify winners/losers and where redo starts), Redo (scan forward reapplying all logged changes to reconstruct the crash-time state), and Undo (scan backward rolling back the loser transactions). The order is fixed: analyze, then redo *everything*, then undo losers.

##### MEDIUM — *What is the purpose of the pageLSN and the Dirty Page Table in ARIES?* (≈4 min)

The **pageLSN** stored on each data page is the LSN of the most recent logged update already reflected on that page; during redo, ARIES compares each log record's LSN to the page's pageLSN and **skips the redo if pageLSN ≥ LSN**, meaning the change is already present — this makes redo **idempotent**, so it's safe to replay and safe even if recovery crashes and reruns. The **Dirty Page Table (DPT)** tracks which pages were dirty in the buffer (not yet flushed) and, for each, the `recLSN` — the earliest log record that dirtied it since its last flush. The smallest recLSN across the DPT tells ARIES the earliest point in the log where an unflushed change might exist, so redo can **start there** rather than at the beginning of the log, bounding the work. Together they make redo both *correct* (don't reapply what's already applied) and *efficient* (don't scan or reapply more of the log than necessary).

##### HARD — *Explain ARIES's "repeat history" principle and why it (counterintuitively) redoes changes of transactions it is about to undo.* (≈7 min)

"Repeat history" means that in the redo pass, ARIES reapplies **every** logged update from the redo start point forward — including updates made by *loser* transactions (those uncommitted at the crash, which will be rolled back in the undo pass) — to reconstruct the database to its **exact physical state at the instant of the crash**, before undoing anything. This seems wasteful (why redo work you're about to undo?), but it's the key to correctness and simplicity under the **steal + no-force** policy. Here's the reasoning: under steal, a loser's dirty page may have been flushed to disk, *or* may have been lost in the buffer — recovery can't easily tell which pages reflect which changes. Worse, a *winner's* update and a *loser's* update may have touched the *same page* in an interleaved order, and the on-disk page may reflect some arbitrary subset. If ARIES tried to be selective — redoing only winners and skipping losers — it would have to reason about these tangled partial states page by page, an error-prone mess with many special cases. Instead, by **first replaying all history**, ARIES guarantees every page is brought to a single, well-defined state (the crash state) regardless of what was or wasn't flushed; the pageLSN check makes this idempotent (already-applied changes are skipped). *Then* the undo pass can roll back losers cleanly, because each loser's updates are now definitely present and their before-images (from the log) apply correctly, and each undo writes a **CLR** so the rollback is itself logged and restartable. The deeper payoff is **robustness to crashes during recovery**: because redo is idempotent (pageLSN) and undo is restartable (CLRs with undoNextLSN), ARIES can crash and restart any number of times mid-recovery and still converge to the correct final state, undoing each loser action exactly once. So "repeat history" trades a little redundant work for a uniform, idempotent, crash-proof recovery procedure — a hallmark of robust systems design. The depth signal: connecting repeat-history to the steal policy's tangled on-disk state, to redo idempotence (pageLSN), and to recovery-restartability (CLRs).

---

## 61. Shadow Paging

Shadow paging is the principal **alternative** to log-based recovery — a *no-log* (or minimal-log) approach. Knowing it sharpens *why* WAL won.

### 61.1 The mechanism

The database is accessed through a **page table** mapping logical page numbers to physical disk pages. Shadow paging keeps **two** page tables during a transaction:

```text
   • SHADOW page table  — frozen, points to the database state as of the transaction's START.
   • CURRENT page table — used during the transaction.

   On WRITE to page P (copy-on-write):
       - allocate a NEW physical page, write the new contents there
       - update the CURRENT page table to point P at the new page
       - the SHADOW page table still points P at the OLD page (untouched)

   On COMMIT:
       - atomically switch: make the CURRENT page table the new SHADOW
         (a single pointer write to the table's disk location)  ← the atomic commit
   On ABORT / crash:
       - simply discard the CURRENT page table; the SHADOW still describes
         the pre-transaction state → automatic rollback, NO undo/redo needed.
```

```text
        SHADOW table         CURRENT table
        P1 → [old page A]     P1 → [old page A]        (P1 unchanged)
        P2 → [old page B]     P2 → [NEW page B']       (P2 was written → copy-on-write)
                ▲                      │
          frozen "safe" view     working view; commit = swap pointer
```

### 61.2 Why it's elegant — and why it lost

**Advantages:** conceptually simple; **no undo/redo log** for the basic scheme; recovery is trivial (use the shadow table); commit is a single atomic pointer switch.

**Fatal disadvantages** (why high-performance systems use WAL instead):
- **Data fragmentation / loss of locality.** Copy-on-write scatters updated pages all over the disk, destroying the physical contiguity that makes sequential scans fast (§56.2). Over time the database becomes a maze of relocated pages.
- **Garbage collection.** Old (shadow) pages must be reclaimed after commit — extra bookkeeping.
- **Poor concurrency.** The page table is a global structure; the atomic commit-swap essentially **serializes commits**, and supporting many concurrent transactions each with their own page-table view is awkward. WAL, by contrast, lets many transactions interleave freely with fine-grained logging.
- **Commit cost on large transactions.** A transaction touching many pages relocates all of them; the page table itself can be large to copy.

> **The verdict.** Shadow paging was used in early **System R**, but WAL displaced it because WAL supports **steal + no-force** (flexible buffering, fast commits), preserves **physical locality** (in-place updates), and handles **high concurrency** — exactly the properties §56–§60 show a fast multi-user database needs. Shadow paging survives conceptually in copy-on-write filesystems and some specialized stores, but not as the recovery method of mainstream RDBMSs.

---

#### Interview Questions — Shadow Paging

##### EASY — *How does shadow paging achieve atomicity without a log?* (≈3 min)

It keeps a frozen "shadow" page table describing the database at the transaction's start and a "current" page table for in-progress work; writes go to brand-new pages (copy-on-write) referenced only by the current table. Commit is a single atomic switch making the current table the new shadow; abort or crash simply discards the current table, leaving the shadow (the pre-transaction state) intact — so rollback is automatic, with no undo/redo needed.

##### HARD — *Shadow paging needs no undo/redo log, which sounds strictly better. Why did write-ahead logging win in practice?* (≈6 min)

Because the "no log" advantage is dwarfed by shadow paging's costs along the dimensions that actually determine database performance and concurrency. (1) **Locality destruction:** WAL updates pages *in place*, preserving the physical contiguity that makes sequential scans and range queries fast (§56.2's 170× sequential-vs-random gap). Shadow paging's copy-on-write relocates every modified page to a new disk location, progressively *fragmenting* the database so that logically adjacent data becomes physically scattered — catastrophic for scan-heavy workloads. (2) **Buffer-management flexibility:** WAL enables **steal + no-force**, letting the buffer manager evict any page anytime and letting commits flush only the (sequential, cheap) log — so commit is fast and memory is used flexibly. Shadow paging ties durability to the page-table swap and to writing relocated pages, making commit heavier for large transactions and constraining buffer behavior. (3) **Concurrency:** WAL's per-record logging lets many transactions interleave with fine-grained locking/MVCC; shadow paging centers on a global page table whose atomic commit-swap effectively *serializes commits* and makes per-transaction page-table views awkward to maintain for many concurrent writers. (4) **Garbage collection:** shadow paging must reclaim superseded old pages, adding bookkeeping WAL avoids. So while shadow paging elegantly eliminates the undo/redo log, it sacrifices physical locality, fast flexible commits, and high concurrency — the exact properties a high-throughput multi-user RDBMS is built around. WAL keeps the log (a modest, sequential, append-only cost) precisely to *buy* in-place updates, steal+no-force, and concurrency. The depth signal: recognizing that "no log" is the wrong axis to optimize, and that WAL's win is about locality + buffer flexibility + concurrency, with the log being a cheap price for those. Historically: System R used shadow paging; the field moved to WAL/ARIES for these reasons.

---

## 62. Buffer Management

The **buffer manager** mediates between the slow disk and the fast CPU by caching disk pages in a region of RAM called the **buffer pool**. It is, per Part 1 §8.1, often the single most performance-critical component, because nearly every operation either hits or misses the buffer pool.

### 62.1 Structure and bookkeeping

```text
   Buffer pool = array of fixed-size FRAMES, each holding one disk PAGE.
   A hash table maps  page-id → frame  (is this page cached? where?).
   Each frame carries:
       • pin count  — how many requesters are currently using the page
                      (a pinned page may NOT be evicted)
       • dirty bit  — has the cached page been modified since it was read in?
                      (a dirty page must be written back before eviction)
       • reference bit / usage info — for the replacement policy
```

A request for a page: if **hit** (in the pool), pin and return it; if **miss**, choose a victim frame (via the replacement policy), write the victim back if dirty (respecting **WAL** — §57 — the log must be flushed first), read the requested page in, pin, and return.

### 62.2 Replacement policies

| Policy | Idea | Strength | Weakness |
|--------|------|----------|----------|
| **LRU** | Evict the least-recently-used page | Good for temporal locality | **Sequential flooding** — one big scan evicts the whole working set |
| **MRU** | Evict the most-recently-used page | Good for repeated full scans | Bad for typical workloads |
| **CLOCK (second-chance)** | Approximate LRU with a reference bit and a sweeping hand | Near-LRU quality, far cheaper | Still scan-vulnerable without tuning |
| **LRU-K** | Track the last *K* references; evict by Kth-most-recent | Distinguishes hot from one-shot pages → scan-resistant | More bookkeeping |

### 62.3 Sequential flooding — the canonical buffer pitfall

```text
   Buffer pool holds 100 pages, all "hot" (frequently reused).
   A query scans a 1,000,000-page table ONCE under plain LRU:
       each newly-scanned page is "most recent" → LRU evicts the older HOT pages
       → after the scan, the entire hot working set is gone (zero reuse benefit)
       → and the scanned pages won't be reused either (it was a one-time scan).
   Net effect: a single large scan TRASHES the cache for everyone. This is "sequential flooding."
```
**Fixes used in real systems:** scan-resistant policies (LRU-K, CLOCK variants), and **dedicated ring buffers** for large sequential scans so they don't pollute the main pool (PostgreSQL uses a small ring buffer for big sequential scans and `VACUUM` exactly for this reason).

### 62.4 The recovery interaction (don't forget WAL)

Before the buffer manager writes any dirty page to disk, it must ensure the corresponding **log records are already on stable storage** (the WAL rule, §57). So buffer eviction and recovery are coupled: the buffer manager cannot independently decide to flush a dirty page; it coordinates with the log manager. This coupling is *why* the steal policy is safe — eviction of an uncommitted page is permitted *only because* its undo information is guaranteed to be logged first.

### 62.5 A small buffer numerical (hit ratio)

```text
   Suppose 1,000,000 page requests; buffer hit ratio = 95%.
   Misses = 5% × 1,000,000 = 50,000 disk reads.
   At ~8 ms per random read (§56.2):  50,000 × 8 ms = 400,000 ms ≈ 400 s of I/O.
   Raise the hit ratio to 99%:  misses = 10,000 → 80 s of I/O — a 5× reduction
   from a 4-percentage-point cache improvement. This is why a few extra GB of buffer
   pool can transform throughput, and why "increase shared_buffers / buffer cache" is
   the first DBA tuning lever.
```

---

#### Interview Questions — Buffer Management

##### EASY — *What do the "pin count" and "dirty bit" of a buffer frame mean?* (≈2 min)

The **pin count** is how many requesters are currently using the page; a page with a nonzero pin count cannot be evicted (someone still needs it). The **dirty bit** indicates the cached page has been modified since it was read in, so it must be written back to disk (after the WAL log is flushed) before its frame can be reused.

##### MEDIUM — *What is sequential flooding, and how do databases mitigate it?* (≈4 min)

Sequential flooding is when a single large sequential scan, under a naïve **LRU** replacement policy, evicts the entire hot working set from the buffer pool: each freshly scanned page becomes "most recently used," so LRU discards the genuinely hot pages to make room — even though the scanned pages themselves won't be reused (it's a one-time scan). The cache ends up full of useless one-shot pages and the reusable data is gone, hurting every other query. Mitigations: **scan-resistant replacement policies** like LRU-K (which distinguishes pages referenced *repeatedly* from pages touched *once*) or tuned CLOCK variants; and **dedicated ring buffers** for large scans, which confine the scan's pages to a small reserved region so they can't pollute the main pool — PostgreSQL does exactly this for big sequential scans and for `VACUUM`. The underlying lesson: LRU's assumption (recently used ⇒ soon reused) is wrong for sequential scans, so real buffer managers detect or contain that access pattern.

##### HARD — *Why can't the buffer manager evict and flush a dirty page whenever it likes? What must it coordinate with, and why does that make the steal policy safe?* (≈6 min)

Because flushing a dirty page to disk can write an *uncommitted* transaction's change into the data files (under the steal policy), and recovery must be able to **undo** that change if the transaction later aborts or the system crashes before it commits. Undo requires the page's **before-image** to be safely recorded in the **write-ahead log on stable storage** *before* the dirty page hits disk — this is the first half of the WAL rule (§57). Therefore the buffer manager cannot autonomously flush a dirty page; it must **coordinate with the log manager** to ensure all log records up to the page's most recent update (its pageLSN) are durable *first*. This coordination is precisely *what makes the steal policy safe*: stealing (evicting an uncommitted dirty page) would be reckless on its own — you'd have uncommitted changes on disk with no way to reverse them — but because WAL guarantees the undo information is logged before the page is written, recovery can always roll the change back. So the apparent freedom "evict any page to free memory" is real *only* under the WAL constraint "log-before-page"; the buffer manager and recovery subsystem are deliberately coupled so that aggressive buffer reuse (great for performance) never compromises atomicity. The depth signal: identifying the specific coupling (flush a dirty page ⇒ first flush its log records), tying it to undo/before-images, and explaining that this coupling is the *enabling condition* for steal, not a limitation of it.

---

## 63. File Organization & Record Layout

Finally, the lowest level: how tuples are physically arranged in files and pages — the *internal schema* (Part 1 §9) that everything above sits on.

### 63.1 Record and page layout

- **Fixed-length records** are trivial to address (record *i* starts at offset `i × size`), but waste space for variable data and complicate deletion.
- **Variable-length records** (e.g., `VARCHAR`) need a way to find field boundaries — typically a record header with field offsets, or length-prefixed fields.
- **Slotted page** (the standard layout): a page has a **header**, a **slot directory** growing from one end, and the records growing from the other; each slot points to a record's offset within the page. This lets records be variable-length, lets the page compact free space, and lets a record move within the page without changing its external identifier (the slot index stays stable).

```text
   Slotted page:
   ┌───────────────────────────────────────────────────────────────┐
   │ header │ slot0 slot1 slot2 → → →   …free…   ← ← ← rec2 rec1 rec0 │
   │        │ (slot directory)                       (records)        │
   └───────────────────────────────────────────────────────────────┘
   A record is addressed as (page-id, slot-number); slot holds the in-page offset.
```

### 63.2 File organization strategies

| Organization | Layout | Insert | Point lookup | Range scan | Best for |
|--------------|--------|--------|--------------|-----------|----------|
| **Heap (unordered)** | Records appended anywhere with free space | **O(1)** (append) | **O(n)** (full scan) | O(n) | Write-heavy; when most queries scan everything anyway |
| **Sequential / sorted** | Records kept ordered by a search key | O(n) (insert in order; needs overflow/reorg) | O(log n) (binary search) | **Excellent** (contiguous) | Range queries; ordered retrieval |
| **Hashed** | Record placed by `hash(key) → bucket` | O(1) average | **O(1) average** | **Poor** (order destroyed) | Equality lookups; not ranges |

Real tables are usually **heap files plus separate indexes** (Part 6): the base data is a heap (cheap inserts), and B+-tree/hash indexes provide the fast lookups — decoupling storage from access paths, which is *physical data independence* (Part 1 §10) in action.

### 63.3 Row-store vs column-store (NSM vs DSM)

A pivotal modern distinction:

```text
   ROW STORE (N-ary Storage Model, NSM):  store whole rows contiguously.
       Page: [r1: a,b,c][r2: a,b,c][r3: a,b,c] …
       → fetch a full row cheaply (one page) → great for OLTP (point reads/writes).

   COLUMN STORE (Decomposition Storage Model, DSM):  store each column contiguously.
       Col a: [r1.a, r2.a, r3.a, …]   Col b: [r1.b, r2.b, …]   …
       → scan one column over millions of rows reading only that column's pages,
         with excellent compression (similar values adjacent) → great for OLAP (aggregates over few columns).
```

| | Row store | Column store |
|---|-----------|--------------|
| Fetch whole row | Cheap (contiguous) | Expensive (gather from many column files) |
| Scan one column over all rows | Reads all columns' data | Reads only that column → far less I/O |
| Compression | Modest | **Excellent** (homogeneous columns) |
| Write/update a row | Cheap | Expensive (touch every column) |
| Fit | **OLTP** (transactional) | **OLAP** (analytics) — Part 8 |

This is why analytics systems (data warehouses, Parquet, ClickHouse, Redshift, columnar features in PostgreSQL/SQL Server) use columnar storage, while transactional systems use row storage — the *physical layout follows the workload*, the same principle as clustering (Part 2 §30.3) and the index-vs-scan trade-off (Part 6).

### 63.4 RAID — reliability and parallelism at the storage layer (brief)

**RAID** (Redundant Array of Independent Disks) combines multiple disks for reliability and/or speed:
- **RAID 0** — striping (data spread across disks): faster I/O, **no** redundancy.
- **RAID 1** — mirroring (full copy on a second disk): survives one disk failure; this is a practical realization of *stable storage* (§56.1).
- **RAID 5** — striping + distributed parity: survives one failure, space-efficient, but write-penalty (parity recompute).
- **RAID 6** — dual parity: survives two failures.
- **RAID 10** — mirrored stripes: speed + redundancy, at 2× storage cost; common for databases.

RAID addresses **media failure** (§55) at the hardware layer, complementing the log (which addresses crashes) and backups (which address catastrophes).

---

#### Interview Questions — File Organization

##### EASY — *Compare heap and sorted file organization for inserts and range queries.* (≈3 min)

A **heap** file appends records wherever there's free space, so inserts are O(1) (fast), but range queries (and even point lookups without an index) require an O(n) full scan. A **sorted/sequential** file keeps records ordered by a key, so range queries and ordered retrieval are excellent (contiguous, binary-searchable), but inserts are expensive — you must place the record in sorted position, typically needing overflow pages or periodic reorganization. So heap favors write-heavy workloads; sorted favors range-read-heavy ones.

##### MEDIUM — *Why does an analytics workload prefer columnar storage while a transactional workload prefers row storage?* (≈5 min)

Because the storage layout should match the dominant access pattern, and the two workloads access data oppositely. **OLTP (transactional)** operations read and write *whole rows* a few at a time (fetch one customer, update one order), so a **row store** — which keeps each row's columns contiguous — lets you read or write a complete row by touching a single page; columnar storage would force gathering the row's fields from many separate column files, and updating a row would touch every column's storage. **OLAP (analytics)** queries scan *a few columns over millions of rows* (e.g., `SUM(revenue) GROUP BY region`), so a **column store** — which keeps each column contiguous — reads only the columns the query needs (skipping the dozens it doesn't), dramatically cutting I/O, and stores homogeneous values together which **compresses far better** (run-length, dictionary encoding), shrinking I/O further. So columnar wins for wide-table, few-column, read-mostly aggregation; row wins for point reads/writes of complete records. This is the same "physical layout follows workload" principle behind clustering and the index-vs-scan decision; it's also why data warehouses (Part 8) are columnar and the same data may be stored *both* ways in an HTAP system. The depth signal: framing it as I/O minimization (read only what you need) plus compression, tied to the row-vs-column access mismatch.

---

## Further Reading (Part 5)

**Foundational work**
- C. Mohan et al., "ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging" (1992) — the ARIES paper; dense but definitive for §60.
- Härder & Reuter (1983) — already cited in Part 4; introduces the steal/force, undo/redo taxonomy.
- The System R papers — for the historical shadow-paging approach (§61) and why WAL displaced it.

**Textbooks**
- Silberschatz, Korth & Sudarshan, *Database System Concepts* — the "Recovery System" and "Storage and File Structure" chapters use exactly this notation (log records, deferred/immediate, checkpoints, ARIES sketch).
- Ramakrishnan & Gehrke, *Database Management Systems* — excellent on buffer management, file/page layout, and ARIES.
- Hellerstein, Stonebraker & Hamilton, "Architecture of a Database System" (2007, free) — a superb systems-level overview connecting buffer, log, and storage.

**Courses & docs**
- CMU 15-445 lectures on storage, buffer pools, and logging/recovery (Andy Pavlo) — the clearest modern treatment, with real-engine details.
- PostgreSQL docs: "Reliability and the Write-Ahead Log," and the storage/page-layout internals chapter.

---

### Key Takeaways from Part 5

1. **The recovery problem is the volatile/non-volatile gap** plus two performance policies (steal, no-force) that leave the disk a mix of uncommitted-present and committed-missing changes after a crash (§55, §58).
2. **Random vs sequential I/O (≈170×) governs physical design** — it's why the log is append-only, why B+ trees are shallow, why the buffer pool exists, and why optimizers count block accesses (§56).
3. **Write-ahead logging is the one rule:** log-before-data (enables undo/atomicity) and log-through-commit before commit-ack (enables redo/durability). One append-only log serves both (§57).
4. **Undo/redo requirements fall out of steal/no-force** — real systems pick steal + no-force (best performance) and therefore need both, i.e., "immediate update" (§58).
5. **Checkpoints bound recovery work; fuzzy checkpoints avoid the stall** by recording metadata (transaction + dirty-page tables) without quiescing (§59).
6. **ARIES = WAL + repeat-history-redo + CLR-logged-undo,** in three passes (analysis, redo, undo). Repeat-history reconstructs the exact crash state first (idempotent via pageLSN), then undoes losers (restartable via CLRs) — robust even to crashes during recovery (§60).
7. **Shadow paging needs no log but lost** to WAL because it fragments data, serializes commits, and hampers concurrency — WAL buys locality + steal/no-force + concurrency for the small price of a sequential log (§61).
8. **The buffer manager is performance-critical;** LRU suffers sequential flooding (fixed by LRU-K / ring buffers), and it must coordinate with WAL before flushing dirty pages — which is what makes steal safe (§62).
9. **File organization follows the workload:** heap (write-heavy) vs sorted (ranges) vs hashed (equality); row store (OLTP) vs column store (OLAP); RAID handles media failure at the hardware layer (§63).

---

> **End of Part 5.** Part 6 (Indexing & Query Processing — dense vs sparse and clustered vs unclustered indexes, multilevel indexes, B-trees and B+ trees with full insertion/deletion dry-runs, hash indexing including extendible/linear hashing, the query-processing pipeline, the join algorithms (nested-loop, block-nested-loop, sort-merge, hash join) with cost formulas and dry-runs, external merge sort, selectivity/cost estimation, and query optimization with relational-algebra rewriting) continues the numbering from §63. It is the performance heart of the course and leans heavily on tree-operation dry-runs and cost arithmetic. Say the word and I'll build it at this depth.
