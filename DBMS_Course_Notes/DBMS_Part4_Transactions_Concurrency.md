# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 4) — Transactions & Concurrency Control

> **Continues from Part 3.** Parts 1–3 covered the relational model, SQL, and schema-design theory — all of which assume a *single, well-behaved* stream of operations. This part confronts the messy reality: **many transactions run at once, and machines crash mid-operation.** Section numbering continues from Part 3's §41, so the Transaction Concept begins at **§42**.
>
> **The two problems, stated once.** Everything in this part defends against exactly two threats: (1) **failure** — a transaction (or the whole system) can die halfway, leaving the database in a half-updated, illegal state; and (2) **interference** — concurrent transactions reading and writing the same data can corrupt each other's results. ACID names the guarantees we want; *recovery* (Part 5) handles threat (1); *concurrency control* (this part) handles threat (2). Hold those two threats in mind and every protocol below has an obvious purpose.
>
> **This part pays off a debt.** Part 2 §28.2 previewed isolation levels and promised that "the names are standardized, the behavior is not." §54 here cashes that promise by grounding each level in the actual mechanisms (locking, MVCC) that implement it.

---

## 42. The Transaction Concept

### 42.1 Definition and the canonical example

A **transaction** is a *unit of work* — a sequence of database operations (reads and writes) that the DBMS treats as a single, indivisible logical action. It either happens **completely** or **not at all**; there is no "halfway."

The example that motivates the entire field is the **bank transfer**:

```sql
BEGIN;
   UPDATE Account SET balance = balance - 500 WHERE id = 1;   -- debit Alice
   UPDATE Account SET balance = balance + 500 WHERE id = 2;   -- credit Bob
COMMIT;
```

Consider what happens if the system crashes *between* the two updates. Alice has lost ₹500; Bob never received it; ₹500 has simply vanished. The database is in an *illegal* state — money was destroyed. A transaction's job is to make this impossible: either *both* updates take effect, or *neither* does. The `BEGIN ... COMMIT` boundary (Part 2 §28) declares "treat everything inside as one indivisible action."

### 42.2 The abstract read/write model

For reasoning about transactions formally, we strip away SQL and model each transaction as a sequence of two primitives on data items:

- **`read(X)`** — copy data item `X` from the database (disk/buffer) into a local variable.
- **`write(X)`** — write the local variable's value back to `X` in the database.

The transfer above becomes:
```text
   T1:  read(A); A := A − 500; write(A); read(B); B := B + 500; write(B); commit
```
We typically abbreviate to just the conflict-relevant operations: `r1(A) w1(A) r1(B) w1(B)`. This notation — subscript = transaction number, letter = data item — is the language of *schedules* (§45) and *serializability* (§46).

### 42.3 Why "logical unit of work" is the right abstraction

The power of the transaction abstraction is that it lets application programmers reason about *one* transaction at a time, as if it ran *alone* on a *reliable* machine — even though in reality dozens run concurrently on hardware that fails. The DBMS upholds that illusion. This is the same "abstraction that hides a hard reality" pattern as data independence (Part 1 §10): the programmer writes simple correct code; the system does the hard work of making the simple model true.

---

#### Interview Questions — The Transaction Concept

##### EASY — *What is a transaction?* (≈2 min)

A logical unit of work — a group of database operations executed as a single indivisible action that either completes entirely (commits) or has no effect at all (aborts/rolls back). The bank transfer (debit one account, credit another) is the canonical example: both updates must happen together or neither does.

##### MEDIUM — *Why can't we just rely on the application to "do both updates"? What does the transaction add?* (≈4 min)

The application can issue both `UPDATE`s, but it cannot, on its own, guarantee *atomicity under failure* or *isolation under concurrency*. If the process crashes (or the network drops, or the power fails) between the two updates, application code has no way to undo the first update — the partial change is already in the database. And if two transfers touch overlapping accounts simultaneously, application code can't prevent them from interleaving destructively. The transaction abstraction adds engine-enforced guarantees: the DBMS logs enough to *undo* a partial transaction on crash (atomicity via recovery, Part 5) and serializes concurrent access (isolation via concurrency control) — both of which require coordination *inside* the engine that application code simply cannot replicate from the outside.

---

## 43. ACID Properties

ACID (a term coined by **Theo Härder and Andreas Reuter in 1983**, building on Jim Gray's earlier work on transactions) names the four guarantees a transaction provides. Crucially, *each maps to a specific subsystem* — knowing which property is enforced by which mechanism is the difference between a memorized answer and an understood one.

### 43.1 The four properties, with their enforcers

| Property | Guarantee | Enforced by |
|----------|-----------|-------------|
| **Atomicity** | All operations happen, or none do ("all-or-nothing") | **Recovery manager** — the log + undo (Part 5) |
| **Consistency** | A transaction takes the DB from one valid state to another (no constraint violated) | **Integrity constraints** (Part 2 §31) + correct application logic |
| **Isolation** | Concurrent transactions don't interfere; each appears to run alone | **Concurrency-control manager** — locks / timestamps / MVCC (this part) |
| **Durability** | Once committed, effects survive any subsequent crash | **Recovery manager** — write-ahead log force at commit (Part 5) |

### 43.2 Atomicity — "all or nothing"

If a transaction fails partway (crash, error, explicit `ROLLBACK`), the DBMS must **undo** every change it made, as if it never started. This requires the system to *remember the old values* — which is precisely what the **log** (Part 5) records before each write. On the bank transfer, if the credit fails after the debit, the recovery manager reads the log and restores Alice's balance.

### 43.3 Consistency — "valid → valid"

The database satisfies all defined integrity constraints (keys, FKs, checks) and application invariants before *and* after the transaction (during, it may temporarily violate them — e.g., between the debit and credit, total money is "wrong"). Consistency is the *joint responsibility* of the DBMS (which enforces declared constraints) and the programmer (who must write a transaction that, run alone, preserves invariants the schema can't express — like "total money is conserved"). This is the *only* ACID property the system can't fully guarantee alone.

### 43.4 Isolation — "as if alone"

Concurrent transactions must not see each other's intermediate, uncommitted states. The strongest form, **serializability**, guarantees the concurrent execution produces the *same result as some serial (one-at-a-time) execution* (§46). Weaker isolation levels (§54) relax this for performance, permitting specific anomalies. Isolation is the entire subject of §45–§54.

### 43.5 Durability — "committed means permanent"

Once `COMMIT` returns success, the change is permanent even if the server loses power one millisecond later. The mechanism is **write-ahead logging (WAL)**: the log record describing the change is forced to *stable storage* (disk/SSD) *before* `COMMIT` is acknowledged, so recovery can **redo** the change even if the actual data page hadn't yet been flushed (Part 5). Durability is why a `COMMIT` can feel "slow" — it waits for a physical disk sync (`fsync`).

> **The A/D connection.** Atomicity and Durability are *both* the recovery manager's job and *both* powered by the log — one uses **undo** (roll back the incomplete), the other uses **redo** (replay the committed-but-not-yet-flushed). This is why Part 5 (recovery) is the natural sequel to this part.

---

#### Interview Questions — ACID

##### EASY — *Expand ACID and give a one-line meaning for each.* (≈2 min)

Atomicity (all-or-nothing), Consistency (valid state to valid state, no constraint violated), Isolation (concurrent transactions don't interfere), Durability (committed changes survive crashes).

##### MEDIUM — *Which ACID property is the application programmer partly responsible for, and why?* (≈4 min)

**Consistency.** The DBMS enforces *declared* constraints (primary keys, foreign keys, checks), but many real invariants can't be declared — "the sum of all account balances after a transfer equals the sum before," for instance, isn't a single-row check. The programmer must write the transaction so that, executed alone, it preserves such invariants (debit and credit by equal amounts). The system guarantees that *whatever* the transaction does happens atomically, in isolation, and durably — but it can't guarantee the logic is *correct*. So consistency = system-enforced constraints + programmer-written correct logic. The other three properties are entirely the engine's responsibility.

##### HARD — *Atomicity and Durability seem opposite — one undoes, one persists. How can the same log serve both?* (≈6 min)

They're complementary, not opposed, and the log serves both because it records, before any data page is modified, *both* the old value (for undo) and the new value (for redo) of each change — this is the essence of **write-ahead logging**. Atomicity uses **undo**: if a transaction aborts or the system crashes before it commits, recovery scans the log and reverses its writes using the old values, erasing the partial effect — "all or nothing." Durability uses **redo**: a transaction may `COMMIT` (its log records forced to disk) while its actual modified data pages are still sitting in the volatile buffer pool, not yet written to the data files; if the system crashes at that instant, recovery replays the committed log records' new values, reconstructing the changes that were promised but not yet physically persisted — "committed means permanent." The single rule that makes both work is the **WAL protocol**: the log record must reach stable storage *before* (a) the corresponding data page is flushed (enables undo — you always have the old value to roll back to) and *before* (b) the commit is acknowledged (enables redo — you always have the new value to replay). So one append-only log, holding old-and-new values, is simultaneously the undo source (atomicity) and the redo source (durability). The depth signal is recognizing that durability does *not* require flushing data pages at commit — only the *log* — and that this decoupling (fast sequential log writes vs. slow random data-page writes) is what makes committing affordable. Full mechanics, checkpoints, and ARIES are Part 5.

---

## 44. Transaction States

A transaction moves through a well-defined lifecycle. Knowing the state diagram explains *when* a transaction can still be undone, *when* its effects become permanent, and *what* "partially committed" means.

### 44.1 The state diagram

```text
                          ┌──────────────────────────────────────┐
                          │                                       │
       begin              │      read/write           commit-req  ▼
   ●────────────►  ┌────────────┐  operations   ┌──────────────────────┐
                   │   ACTIVE   │──────────────►│ PARTIALLY COMMITTED  │
                   └─────┬──────┘                └──────────┬───────────┘
                         │                                  │ all log records
                         │ error /                          │ forced to disk
                         │ failure                          ▼
                         │                          ┌──────────────┐
                         ▼                          │  COMMITTED   │──► ● (done; durable)
                   ┌────────────┐                   └──────────────┘
                   │   FAILED   │
                   └─────┬──────┘
                         │ rollback / undo complete
                         ▼
                   ┌────────────┐
                   │  ABORTED   │──► ● (done; either restart or kill)
                   └────────────┘
```

### 44.2 The states, precisely

- **Active** — the normal running state; the transaction is executing reads and writes (which may be only in the buffer/local copies, not yet durable).
- **Partially committed** — the *final* statement has executed; the transaction has done everything it intends, but its changes may still be in volatile memory and not yet forced to disk. **It can still fail here** (e.g., a disk error while flushing the log) and be rolled back.
- **Committed** — the commit succeeded: all log records are on stable storage, durability is guaranteed. **This is the point of no return** — a committed transaction can never be undone (only compensated by a *new* transaction).
- **Failed** — normal execution can't continue (a constraint violation, a deadlock victim selection, a system error).
- **Aborted** — the transaction has been rolled back and the database restored to its pre-transaction state. From here the system may **restart** the transaction (if the failure was transient, like a deadlock) or **kill** it (if it was a logical error).

> **The critical line is "partially committed → committed."** Everything before it is reversible; everything after it is permanent. That boundary *is* the durability guarantee, and it's why a transaction holding locks until it crosses that line (strict 2PL, §50) is what makes recovery clean.

---

#### Interview Questions — Transaction States

##### EASY — *What's the difference between "partially committed" and "committed"?* (≈2 min)

In *partially committed*, the transaction has finished all its operations but its changes may still be only in memory — it can still fail (e.g., a disk error during the final log flush) and be rolled back. In *committed*, the log is durably on disk; the changes are permanent and can never be undone. The transition between them is the moment durability is achieved.

##### MEDIUM — *Once a transaction is committed, can it ever be rolled back? How do real systems "reverse" a committed transaction?* (≈4 min)

No — by definition, commit is the point of no return; durability guarantees the change survives, which is incompatible with later automatic rollback. To *reverse* the effect of a committed transaction, you run a new, **compensating transaction** that logically undoes it (e.g., a refund transaction that re-credits the debited account). This is a fundamental pattern in long-running and distributed workflows (the **saga** pattern), precisely because you can't `ROLLBACK` something already committed — you can only post a corrective entry. The distinction matters: rollback operates on *uncommitted* state via the log; compensation operates on *committed* state via new business operations.

---

## 45. Schedules and the Need for Concurrency Control

### 45.1 Why run transactions concurrently at all?

If transactions are atomic units, why not just run them one at a time (a **serial schedule**), sidestepping all interference? Two reasons force concurrency:

1. **Throughput / resource utilization.** A transaction waiting on a slow disk read leaves the CPU idle; interleaving another transaction's CPU work fills that gap. Serial execution wastes the machine.
2. **Latency / response time.** A short transaction stuck behind a long one (a big report) would wait minutes. Interleaving lets the short one make progress.

So we *want* concurrency for performance, but concurrency *creates interference* — and the whole field is "get the performance of concurrency with the correctness of serial execution."

### 45.2 Schedules — the formal object

A **schedule** is a sequence that lists the operations of several transactions in the order they execute, *preserving each transaction's internal order*. A **serial schedule** runs transactions one after another with no interleaving; a **concurrent (non-serial) schedule** interleaves them.

```text
   Serial (T1 then T2):          Concurrent (interleaved):
   r1(A) w1(A) r1(B) w1(B)       r1(A) r2(A) w1(A) w2(A)
   r2(A) w2(A) r2(B) w2(B)       r1(B) ...
```

### 45.3 The concurrency anomalies (what goes wrong without control)

These are the *bugs* concurrency control prevents. Each is a named pattern, and isolation levels (§54) are defined by *which of these they permit*.

**(a) Lost Update** — two transactions read the same value, both modify it, and one overwrites the other's change:
```text
   T1: read(A)=100                       balance is 100
                    T2: read(A)=100
   T1: A := A+50; write(A)=150
                    T2: A := A+30; write(A)=130   ← T1's +50 is LOST
   Final A = 130, but should be 180.
```

**(b) Dirty Read (uncommitted dependency)** — a transaction reads data written by another that *hasn't committed* and later aborts:
```text
   T1: write(A)=999  (uncommitted)
                    T2: read(A)=999   ← reads dirty data
   T1: ABORT  (A reverts to old value)
                    T2: uses 999 — a value that NEVER officially existed
```

**(c) Non-repeatable Read** — a transaction reads the same row twice and gets different values, because another committed an update in between:
```text
   T1: read(A)=100
                    T2: write(A)=200; COMMIT
   T1: read(A)=200   ← same query, different answer within one transaction
```

**(d) Phantom Read** — a transaction re-runs a *range/predicate* query and finds *new rows* that another transaction inserted:
```text
   T1: SELECT COUNT(*) FROM Emp WHERE dept=10  → 5
                    T2: INSERT INTO Emp(dept=10); COMMIT
   T1: SELECT COUNT(*) FROM Emp WHERE dept=10  → 6   ← a "phantom" row appeared
```
Phantoms differ from non-repeatable reads: they involve *new rows matching a predicate*, not changes to *existing* rows — which is why they need *range/predicate* locking (or serializable isolation) to prevent, not just row locks.

**(e) Write Skew** (a snapshot-isolation anomaly, beyond the ANSI list) — two transactions read an overlapping set, then each writes a *different* item, jointly violating a constraint neither violates alone:
```text
   Rule: at least one doctor must be on-call.   On-call: {Alice, Bob}
   T1 (Alice): read → 2 on call, ok to go off → set Alice off-call
   T2 (Bob):   read → 2 on call, ok to go off → set Bob   off-call
   Both commit on their own snapshot → ZERO on call → rule violated.
```
Write skew is important because it slips past **snapshot isolation** (§52), which is why "REPEATABLE READ" in MVCC engines isn't truly serializable.

---

#### Interview Questions — Schedules & Anomalies

##### EASY — *What is a serial schedule, and why isn't it enough?* (≈2 min)

A serial schedule runs transactions one completely after another, with no interleaving — it's automatically correct (no interference) but wastes resources: the CPU sits idle during I/O waits, and short transactions get stuck behind long ones. We need *concurrency* for throughput and response time, which reintroduces the interference that concurrency control must then manage.

##### MEDIUM — *Distinguish a non-repeatable read from a phantom read.* (≈4 min)

Both involve a transaction seeing different data on a second read, but the *cause* differs. A **non-repeatable read** is when an *existing row* you already read gets *updated* (or deleted) and committed by another transaction, so re-reading that same row yields a different value. A **phantom read** is when another transaction *inserts new rows* that match a *range or predicate* your query uses, so re-running the same `WHERE` clause returns *additional rows* that weren't there before. The practical consequence is in how they're prevented: a non-repeatable read is stopped by locking (or version-pinning) the *rows you read*; a phantom can't be — there's no existing row to lock — so it requires *predicate/range locking* (e.g., MySQL's next-key locks) or full serializable isolation that locks the *gap* where new rows could appear. This is exactly why the ANSI isolation table lists them as separate anomalies (§54).

##### HARD — *Explain write skew and why snapshot isolation permits it despite preventing dirty/non-repeatable reads and even some phantoms.* (≈7 min)

Write skew occurs when two concurrent transactions each read an overlapping dataset, make decisions based on that read, and then write to *disjoint* items, such that the combination violates an invariant that *neither transaction alone* would violate. The on-call example: an invariant "≥1 doctor on call," currently satisfied by two doctors; transaction T1 reads "2 on call, fine" and sets doctor A off; transaction T2 *concurrently* reads the *same snapshot* "2 on call, fine" and sets doctor B off; both commit, and now zero doctors are on call. Snapshot isolation (SI) permits this because of *how* it provides isolation: each transaction reads from a **consistent snapshot** taken at its start, and SI's only write conflict rule is **first-committer-wins on the same item** — it aborts a transaction only if it tries to write an item *another* concurrent transaction already wrote. But in write skew the two transactions write *different* items (doctor A vs. doctor B), so there's *no write-write conflict to detect*; each sees a valid snapshot, each writes a different row, both commit cleanly. SI prevents dirty reads (you only see committed data), non-repeatable reads (your snapshot is frozen), and many phantoms (your snapshot doesn't show concurrent inserts) — but it *cannot* see the *read-write* dependency cycle that write skew forms, because it never checks whether what you *read* was invalidated by another transaction's *write*. True serializability requires detecting those read-write conflicts; PostgreSQL's **Serializable Snapshot Isolation (SSI)** does exactly this by tracking read-write dependencies and aborting a transaction when a dangerous cycle is detected, which is why PostgreSQL's `SERIALIZABLE` prevents write skew while its `REPEATABLE READ` (plain SI) does not. The depth being tested: understanding that SI's correctness gap is specifically *read-write* dependencies (not write-write), that this manifests as write skew, and that the fix is conflict-cycle detection (SSI), not stronger locking. This is one of the most important practical isolation facts and directly explains the §54 vendor behavior.

---

## 46. Serializability

Serializability is the **gold-standard correctness criterion** for concurrent schedules: a concurrent schedule is *correct* if it is **equivalent to some serial schedule**. The question "equivalent how?" gives two definitions — *conflict* serializability (the practical, testable one) and *view* serializability (more permissive, but intractable to test).

### 46.1 Conflicting operations

Two operations **conflict** if **all three** hold: (1) they belong to **different** transactions, (2) they access the **same** data item, and (3) at least one is a **write**. The three conflict types:

```text
   read–write   (RW):  Ti reads X, Tj writes X   → conflict
   write–read   (WR):  Ti writes X, Tj reads X   → conflict
   write–write  (WW):  Ti writes X, Tj writes X  → conflict
   read–read    (RR):  both read X               → NO conflict (order doesn't matter)
```
The intuition: swapping the order of two *non-conflicting* operations never changes the final result, but swapping two *conflicting* ones can. So the *order of conflicting operations* is all that matters for correctness.

### 46.2 Conflict serializability and the precedence graph

A schedule is **conflict-serializable** if it can be transformed into *some* serial schedule by swapping *only non-conflicting adjacent operations*. We don't actually do the swapping; we test it with the **precedence graph (serialization graph)**:

```text
Algorithm CONFLICT-SERIALIZABLE(S):
    build a directed graph G:
        - one node per transaction
        - add edge Ti → Tj  if an operation of Ti conflicts with and
                               comes BEFORE a conflicting operation of Tj
    S is conflict-serializable  ⟺  G is ACYCLIC.
    If acyclic, any TOPOLOGICAL SORT of G gives an equivalent serial order.
```

### 46.3 Dry-run 1 — a conflict-serializable schedule

```text
   S1 = r1(A) w1(A) r2(A) w2(A) r1(B) w1(B) r2(B) w2(B)

   Find conflicting pairs (different txn, same item, ≥1 write):
     w1(A) before r2(A)  → T1 → T2
     w1(A) before w2(A)  → T1 → T2
     r1(A) before w2(A)  → T1 → T2
     w1(B) before r2(B)  → T1 → T2
     (… all conflicts on A and B point T1 → T2)

   Precedence graph:        ┌────┐        ┌────┐
                            │ T1 │ ─────► │ T2 │      (no edge back)
                            └────┘        └────┘

   ACYCLIC  →  conflict-serializable.  Equivalent serial order: T1, T2.
```

### 46.4 Dry-run 2 — a NON-conflict-serializable schedule (lost update)

```text
   S2 = r1(A) r2(A) w1(A) w2(A)        (the classic lost-update interleaving)

   Conflicts:
     r1(A) before w2(A)  → T1 → T2
     r2(A) before w1(A)  → T2 → T1
     w1(A) before w2(A)  → T1 → T2

   Precedence graph:        ┌────┐  ───►  ┌────┐
                            │ T1 │        │ T2 │
                            └────┘  ◄───  └────┘      ← edge BOTH ways

   CYCLE (T1 → T2 → T1)  →  NOT conflict-serializable.
   (This is exactly the schedule that loses an update — the graph proves it incorrect.)
```

### 46.5 View serializability — the more permissive cousin

Two schedules are **view-equivalent** if they agree on three things:
1. **Initial reads:** for each data item, the transaction that reads its *initial* value is the same in both.
2. **Reads-from (WR) relationships:** if `Ti` reads a value written by `Tj` in one schedule, the same holds in the other.
3. **Final writes:** for each data item, the transaction that performs the *last* write is the same in both.

A schedule is **view-serializable** if it's view-equivalent to some serial schedule.

**The relationship:** every conflict-serializable schedule is view-serializable, but **not** vice versa. The schedules that are view- but not conflict-serializable are exactly those containing **blind writes** (a write not preceded by a read of the same item in that transaction).

### 46.6 Dry-run 3 — view-serializable but NOT conflict-serializable

```text
   S3 = r1(Q) w2(Q) w1(Q) w3(Q)     (T2 and T3 do BLIND writes — write Q without reading)

   Conflict test (precedence graph):
     r1(Q) before w2(Q) → T1 → T2
     w2(Q) before w1(Q) → T2 → T1     ← creates a cycle with the above
     ... → CYCLE  →  NOT conflict-serializable.

   View test (is it view-equivalent to serial T1, T2, T3?):
     - Initial read:  r1(Q) reads the initial value of Q in S3;
                      in serial T1,T2,T3, T1 also reads Q first. ✓
     - Reads-from:    only r1(Q) exists, reading the initial value, same in both. ✓
     - Final write:   last write in S3 is w3(Q);
                      in serial T1,T2,T3, T3 writes last. ✓
     → view-equivalent to T1,T2,T3  →  VIEW-serializable.

   So S3 is view-serializable but NOT conflict-serializable.
   The blind writes (w2, w3) are what make this possible.
```

> **Why we use conflict serializability in practice.** Testing *view* serializability is **NP-complete** (you essentially have to search over candidate serial orders). Testing *conflict* serializability is a cheap cycle check on a small graph. So real concurrency-control protocols (2PL, timestamp ordering) all guarantee the *stronger, cheaper-to-enforce* conflict serializability, accepting that they reject a few correct-but-blind-write schedules they could in principle have allowed. The theory is permissive; the engineering is conservative-but-fast.

---

#### Interview Questions — Serializability

##### EASY — *When do two operations conflict?* (≈2 min)

When they're from different transactions, access the same data item, and at least one is a write (the three cases: write-read, read-write, write-write). Two reads never conflict. Only the relative order of conflicting operations affects the outcome.

##### MEDIUM — *How do you test whether a schedule is conflict-serializable?* (≈4 min)

Build the **precedence graph**: one node per transaction, and a directed edge `Ti → Tj` whenever an operation of `Ti` conflicts with and precedes a conflicting operation of `Tj` (same item, at least one write). The schedule is conflict-serializable **if and only if the graph has no cycle**. If it's acyclic, a topological sort of the graph yields an equivalent serial order. A cycle means the conflicting orderings are mutually contradictory (some transaction must come both before and after another), so no serial order reproduces the schedule. It's a linear-time cycle check — cheap and exact.

##### HARD — *Give a schedule that is view-serializable but not conflict-serializable, and explain what structural feature makes that possible and why we still use conflict serializability.* (≈7 min)

The schedule `S = r1(Q) w2(Q) w1(Q) w3(Q)` (with T2 and T3 performing **blind writes** — writing Q without first reading it). Its precedence graph has `T1→T2` (r1 before w2) and `T2→T1` (w2 before w1), forming a cycle, so it is **not conflict-serializable**. Yet it is **view-equivalent** to the serial order `T1, T2, T3`: the initial read `r1(Q)` reads Q's initial value (as T1 would first in the serial order), there are no reads-from another transaction to match, and the final write `w3(Q)` is last (as T3 would be in the serial order) — all three view conditions hold, so it's **view-serializable**. The structural feature that creates this gap is the **blind write**: because w2 and w1 both write Q without their values being read by anyone in between, their *relative order doesn't affect any later read* — conflict serializability conservatively treats the w2/w1 ordering as a conflict that matters, but view serializability recognizes that since nothing reads the intermediate value, only the *final* writer matters. So blind writes are exactly where the two notions diverge: every conflict-serializable schedule is view-serializable, and the extra view-serializable-only schedules all contain blind writes. We still build real protocols (2PL, timestamp ordering) around **conflict** serializability because testing view serializability is **NP-complete** — there's no efficient general algorithm — whereas conflict serializability is a fast acyclicity check, and protocols can *enforce* it cheaply online. The trade-off is that we reject a few schedules (the blind-write ones) that are actually correct, sacrificing a little concurrency for an enormous gain in checkability. The depth signal: connecting blind writes → the divergence, plus the NP-completeness reason for the engineering choice.

---

## 47. Recoverability

Serializability ensures *isolation correctness*, but it says nothing about *failures*. A schedule can be perfectly serializable yet leave the database corrupt if a transaction aborts after another read its data. **Recoverability** properties classify schedules by how safely they handle aborts.

### 47.1 The three nested classes

**Recoverable schedule.** If `Tj` reads a value written by `Ti`, then `Ti` must **commit before** `Tj` commits. (Otherwise `Tj` could commit based on data that `Ti` later rolls back — an uncorrectable disaster, since a committed transaction can't be undone.) Recoverability is the **minimum** acceptable property.

```text
   NON-recoverable (forbidden):
     T1: write(A)
                    T2: read(A); ... ; COMMIT   ← T2 commits...
     T1: ABORT                                   ← ...but T1 aborts! T2 committed on bad data.
                                                   Now we can't fix T2 (it's committed). DISASTER.
```

**Cascadeless schedule (Avoids Cascading Aborts, ACA).** A transaction may read a data item **only after** the transaction that last wrote it has **committed**. This prevents *cascading rollback* — where aborting one transaction forces aborting every transaction that read its uncommitted data, which can cascade through many:

```text
   Cascading abort (allowed by merely-recoverable, prevented by cascadeless):
     T1: write(A)
                    T2: read(A); write(A)         ← read uncommitted A
                                      T3: read(A) ← read T2's uncommitted A
     T1: ABORT  →  must abort T2  →  must abort T3   (cascade!)
```

**Strict schedule.** A transaction may **neither read nor write** a data item until the transaction that last wrote it has committed or aborted. Strictness makes recovery trivial: to undo a transaction, you simply restore the *before-image* of each item it wrote (no other transaction could have touched it in between).

### 47.2 The containment hierarchy

```text
   ┌──────────────────────────────────────────────────────────┐
   │  ALL SCHEDULES                                             │
   │   ┌──────────────────────────────────────────────────┐   │
   │   │  RECOVERABLE                                       │   │
   │   │   ┌──────────────────────────────────────────┐   │   │
   │   │   │  CASCADELESS (ACA)                         │   │   │
   │   │   │   ┌──────────────────────────────────┐   │   │   │
   │   │   │   │  STRICT                            │   │   │   │
   │   │   │   └──────────────────────────────────┘   │   │   │
   │   │   └──────────────────────────────────────────┘   │   │
   │   └──────────────────────────────────────────────────┘   │
   └──────────────────────────────────────────────────────────┘
   Strict ⊂ Cascadeless ⊂ Recoverable ⊂ All schedules
```
Stricter = safer for recovery but *less* concurrency. Most real systems implement **strict** schedules (via **Strict 2PL**, §50) because the recovery simplicity is worth the concurrency cost.

> **Serializability ⟂ recoverability.** These are *independent* axes. A schedule can be serializable but not recoverable, or recoverable but not serializable. A correct system needs **both**: serializable (for isolation) *and* at least recoverable, usually strict (for safe failure handling). Conflating them is a classic exam error.

---

#### Interview Questions — Recoverability

##### EASY — *What makes a schedule "recoverable"?* (≈2 min)

If a transaction `Tj` reads data written by `Ti`, then `Ti` must commit before `Tj` commits. This ensures `Tj` never commits based on data that could later be rolled back — because once `Tj` is committed, it can't be undone, so the data it depended on must already be permanent.

##### MEDIUM — *What is a cascading abort, and which property prevents it?* (≈4 min)

A cascading abort is when aborting one transaction forces aborting others that read its *uncommitted* data, which may in turn force aborting still others — a potentially long, expensive chain of rollbacks triggered by a single failure. It's prevented by a **cascadeless** schedule (ACA), which requires that a transaction read a data item only *after* the transaction that wrote it has committed — so no transaction ever depends on uncommitted data, and thus no abort can cascade. The cost is reduced concurrency (you must wait for writers to commit before reading their items), which is why it's a deliberate trade-off.

##### HARD — *Are serializability and recoverability the same thing? Give a schedule that is serializable but not recoverable.* (≈6 min)

No — they're **independent** correctness axes addressing different threats: serializability is about *isolation* (concurrent transactions producing a serial-equivalent result), recoverability is about *failure handling* (no transaction committing on data that later vanishes). A schedule can satisfy one without the other. Example that is serializable but **not** recoverable: `S = w1(A) r2(A) w2(A) c2 a1` — i.e., T1 writes A, T2 reads it and writes its own, T2 commits, then T1 aborts. This is *conflict-serializable* (equivalent to the serial order T1 then T2 by the conflict edges) — isolation is fine. But it is **not recoverable**: T2 read A from T1 and *committed before* T1's fate was decided, then T1 aborted — so T2 is now a committed transaction whose computation was based on a value (T1's write of A) that has been rolled back, and we cannot undo T2 because it's committed. The database is corrupt. This proves the two properties are orthogonal, and that a real system must guarantee *both* — it needs a concurrency-control protocol that produces schedules which are serializable *and* (at least) recoverable, which is exactly why **strict 2PL** is the workhorse: it delivers conflict serializability *and* strictness simultaneously. The classic mistake the question screens for is assuming "serializable" implies "safe under failure" — it doesn't.

---

## 48. Concurrency Control — Overview

We now have the *criteria* (serializability + recoverability). **Concurrency control** is the set of *protocols* that produce schedules meeting those criteria, automatically, online, without seeing the future. Three major families:

| Family | Core idea | Optimistic/Pessimistic | Representative |
|--------|-----------|------------------------|----------------|
| **Lock-based** | Transactions acquire locks before accessing data; conflicting locks block | Pessimistic | Two-Phase Locking (§50) |
| **Timestamp-based** | Each transaction gets a timestamp; conflicts resolved by timestamp order | Pessimistic (ordering) | Timestamp Ordering (§51) |
| **Validation/optimistic** | Run freely on local copies; check for conflicts only at commit | Optimistic | OCC (§52) |
| **Multiversion (MVCC)** | Keep multiple versions; readers see a consistent snapshot | Hybrid | PostgreSQL, Oracle (§52–53) |

**Pessimistic** protocols assume conflicts are likely and prevent them up front (locks). **Optimistic** protocols assume conflicts are rare and check after the fact (validation). The right choice depends on the **contention level** of the workload — a theme we return to repeatedly.

---

## 49. Lock-Based Protocols

### 49.1 Lock modes and compatibility

The basic tool is a **lock** a transaction must hold to access a data item. Two modes:

- **Shared (S) lock** — for reading. Multiple transactions can hold S locks on the same item simultaneously (concurrent reads don't conflict).
- **Exclusive (X) lock** — for writing. Only one transaction can hold an X lock, and no S locks may coexist with it.

```text
   Lock Compatibility Matrix
                 requested
              ┌──────┬──────┐
              │  S   │  X   │
       ┌──────┼──────┼──────┤
   held │  S  │ YES  │  NO  │      S–S compatible (concurrent reads OK)
       ├──────┼──────┼──────┤
       │  X  │  NO  │  NO  │      X conflicts with everything
       └──────┴──────┴──────┘
```
A transaction requesting an incompatible lock **blocks** (waits) until the holder releases it. (Some systems add an **upgrade** S→X and modes like *update* and *intent* locks for hierarchical/multi-granularity locking — covered briefly in §49.3.)

### 49.2 Locking alone is not enough

Simply locking each item before use does **not** guarantee serializability. Consider releasing a lock too early:
```text
   T1: lock-X(A); read(A); write(A); unlock(A);    ← released A too soon!
                    T2: lock-X(A); read(A); write(A); unlock(A);
                    T2: lock-X(B); read(B); write(B); unlock(B);
   T1: lock-X(B); read(B); write(B); unlock(B);
   This can produce a non-serializable schedule even though every access was locked.
```
The *discipline of when you may acquire and release* is what matters — which is the point of **Two-Phase Locking**.

### 49.3 Multi-granularity & intent locks (brief)

Real engines lock at multiple granularities (row, page, table) and use **intent locks** (IS, IX, SIX) so that a transaction wanting a table-level lock can quickly tell whether any conflicting row-level lock exists below it, without scanning every row. This is an efficiency layer on top of S/X; the serializability theory is unchanged.

---

## 50. Two-Phase Locking (2PL)

### 50.1 The protocol and why it works

**Two-Phase Locking** requires every transaction to obey two phases:

```text
   ┌──────────────────────────────────────────────────────────────┐
   │  PHASE 1 — GROWING:   may ACQUIRE locks, may NOT release any   │
   │  PHASE 2 — SHRINKING: may RELEASE locks, may NOT acquire any   │
   └──────────────────────────────────────────────────────────────┘

   #locks
   held │        ___________ (lock point = peak, end of growing phase)
        │       /           \
        │      /             \
        │     /               \____
        └────┴─────────────────────┴──── time
           growing            shrinking
```

The single rule — **once you release any lock, you can never acquire another** — is what guarantees conflict serializability. **Theorem:** every 2PL schedule is conflict-serializable; the serialization order is the order of the transactions' **lock points** (the moment each reaches its maximum locks).

### 50.2 The variants (and what each fixes)

| Variant | Rule | Guarantees | Cost |
|---------|------|-----------|------|
| **Basic 2PL** | Growing then shrinking | Conflict serializable | Can have *cascading aborts* and *deadlock* |
| **Strict 2PL** | Hold **all exclusive (write) locks until commit/abort** | Serializable + **strict** (cascadeless) | More waiting on write locks |
| **Rigorous 2PL** | Hold **all locks (S and X) until commit/abort** | Serializable + strict; serialization order = commit order | Most waiting; simplest to reason about |
| **Conservative (Static) 2PL** | Acquire **all** locks *before* starting (no growing phase mid-run) | **Deadlock-free** | Impractical — must predeclare all locks; low concurrency |

> **Why Strict 2PL is the industry default.** Basic 2PL is serializable but allows a transaction to release locks before commit, so another transaction can read its uncommitted writes → cascading aborts (and non-recoverable schedules). **Strict 2PL** holds write locks until commit, so no one reads uncommitted data → schedules are **strict** (the safest recoverability class, §47), making recovery trivial *and* preventing cascades, while still allowing read locks to release a bit earlier. It's the sweet spot of correctness vs. concurrency, and it's what most lock-based engines (e.g., SQL Server, MySQL under locking reads) effectively implement.

### 50.3 The cost: 2PL can deadlock

2PL guarantees serializability but **not** freedom from deadlock — two transactions can each hold a lock the other needs:
```text
   T1: lock-X(A) ✓                          T2: lock-X(B) ✓
   T1: lock-X(B) … blocks (T2 holds B)      T2: lock-X(A) … blocks (T1 holds A)
   → T1 waits for T2, T2 waits for T1 → DEADLOCK
```
Handling deadlock is §53. (Conservative 2PL avoids it but is impractical; in practice we *detect and resolve* deadlocks rather than prevent them.)

---

#### Interview Questions — Two-Phase Locking

##### EASY — *What are the two phases of 2PL?* (≈2 min)

A **growing** phase, during which a transaction may acquire locks but release none, and a **shrinking** phase, during which it may release locks but acquire none. The rule "no lock acquisition after the first release" is what guarantees conflict serializability.

##### MEDIUM — *Does 2PL prevent deadlocks? Does it guarantee serializability? Does it guarantee recoverability?* (≈4 min)

2PL **guarantees conflict serializability** (that's its theorem) but does **not** prevent deadlocks — two transactions can each hold a lock the other needs and wait forever. Basic 2PL also does **not** guarantee recoverability — releasing locks before commit lets others read uncommitted data, risking cascading and non-recoverable schedules. To get recoverability/strictness you need **Strict 2PL** (hold write locks until commit). So the precise answer: serializability yes, deadlock-freedom no, recoverability only with the strict variant. Conflating these three is the common error.

##### HARD — *Explain why holding write locks until commit (Strict 2PL) gives both strictness and prevents cascading aborts, and what concurrency you sacrifice versus basic 2PL.* (≈6 min)

In Strict 2PL, a transaction keeps every **exclusive (write) lock** it acquires until it commits or aborts. The consequence: no *other* transaction can read or write an item that an uncommitted transaction has written, because doing so would require a conflicting lock that's still held. This directly produces a **strict schedule** (§47): no item is read or written until its last writer has terminated. Strictness in turn eliminates **cascading aborts** — since you can never read *uncommitted* data, no transaction's fate ever depends on another transaction that might still roll back, so one abort can't force others to abort. It also makes recovery trivial: to undo an aborted transaction, you just restore the before-image of each item it wrote, knowing no one else touched those items in the interim. The **concurrency sacrificed** versus basic 2PL: basic 2PL could release a write lock during its shrinking phase (before commit), letting a waiting transaction proceed earlier; Strict 2PL forces that waiter to block until the holder *commits*, lengthening lock-hold times and reducing throughput under contention. So Strict 2PL trades some concurrency for guaranteed safe, cascade-free, easily-recoverable execution — and that trade is almost always worth it, which is why it's the default. (Note it still doesn't prevent deadlock; that's orthogonal.) The depth signal: tracing the causal chain *hold-X-until-commit → strict schedule → no reading uncommitted data → no cascade → trivial recovery*, and naming the precise concurrency cost (longer write-lock hold times).

---

## 51. Timestamp-Based Ordering

An alternative to locking: instead of *blocking* conflicting transactions, **decide their order in advance by timestamp** and abort any transaction that tries to violate that order.

### 51.1 The mechanism

Each transaction `Ti` gets a unique **timestamp `TS(Ti)`** at start (e.g., the system clock or a counter); earlier timestamp = "older." Each data item `X` carries two timestamps:
- **`W-TS(X)`** — the largest timestamp of any transaction that *successfully wrote* `X`.
- **`R-TS(X)`** — the largest timestamp of any transaction that *read* `X`.

The protocol enforces that conflicting operations execute in **timestamp order** (as if the transactions ran serially in timestamp order):

```text
   Ti issues READ(X):
       if  TS(Ti) < W-TS(X):              ← a YOUNGER txn already wrote X; Ti is too late
            ROLLBACK Ti (and restart with a new timestamp)
       else:
            execute read;  R-TS(X) ← max(R-TS(X), TS(Ti))

   Ti issues WRITE(X):
       if  TS(Ti) < R-TS(X):              ← a younger txn already READ X; Ti's write is obsolete
            ROLLBACK Ti
       else if TS(Ti) < W-TS(X):          ← a younger txn already WROTE X
            ROLLBACK Ti                    (or, with Thomas's Write Rule, IGNORE the write)
       else:
            execute write;  W-TS(X) ← TS(Ti)
```

### 51.2 Thomas's Write Rule — a clever optimization

When `TS(Ti) < W-TS(X)` (a younger transaction already wrote `X`), `Ti`'s write is **obsolete** — it's writing a value that's already been superseded by a newer one. Instead of rolling `Ti` back, **Thomas's Write Rule simply ignores `Ti`'s write** (it would be overwritten anyway). This allows more concurrency and produces schedules that are **view-serializable** (it tolerates exactly the obsolete-blind-write case that view serializability permits, §46.5).

### 51.3 Properties and trade-offs

- **Guarantees conflict serializability** (in timestamp order) and is **deadlock-free** (no transaction ever waits — it either proceeds or aborts).
- **But:** can cause **starvation** (a long transaction repeatedly aborted by younger ones) and **cascading rollbacks** (basic T/O isn't strict — fixed by *strict timestamp ordering*, which delays reads/writes of an item until its writer commits).
- **No waiting** is the headline difference from locking: timestamp ordering trades *blocking* for *aborting*. Good when conflicts are rare; wasteful (many restarts) when contention is high.

---

#### Interview Questions — Timestamp Ordering

##### EASY — *In timestamp ordering, what happens when a transaction tries to do an operation "out of order"?* (≈2 min)

It is **rolled back** (and typically restarted with a new, larger timestamp). Timestamp ordering never makes a transaction *wait*; it either lets the operation proceed (if it respects timestamp order) or aborts the transaction (if it would violate it). This is the key contrast with locking, which blocks instead of aborting.

##### MEDIUM — *Is timestamp ordering deadlock-free? What problem does it have instead?* (≈4 min)

Yes — it's **deadlock-free**, because no transaction ever waits for a lock; conflicts are resolved by *aborting* the offending transaction rather than blocking it, so there can be no circular wait. The problem it has instead is **starvation** (and wasted work from restarts): a long-running transaction can be repeatedly aborted by a stream of younger transactions that keep updating the items it needs, so it never makes progress. (Basic timestamp ordering also isn't *strict*, risking cascading rollbacks, which strict T/O fixes by delaying access to an item until its writer commits.) So locking risks deadlock; timestamp ordering risks starvation — a classic trade-off between the two pessimistic families.

##### HARD — *Explain Thomas's Write Rule and why it produces view-serializable (not just conflict-serializable) schedules.* (≈6 min)

Thomas's Write Rule modifies the write handling in timestamp ordering: when transaction `Ti` issues `write(X)` but discovers `TS(Ti) < W-TS(X)` — meaning a *younger* transaction has already written `X` — basic timestamp ordering would roll `Ti` back, but Thomas's rule instead **ignores `Ti`'s write entirely** (a no-op) and lets `Ti` continue. The justification: `Ti` is attempting to install a value that is *already obsolete*, because a transaction that comes *after* `Ti` in timestamp order has already written a newer value to `X`; in any serial schedule in timestamp order, `Ti`'s write to `X` would be immediately overwritten by that younger transaction's write, so its effect is invisible — discarding it changes nothing about the final state. This is precisely a **blind-write / obsolete-write** situation, and it's exactly the case where **view serializability** is more permissive than conflict serializability (§46.5): conflict serializability would flag the `Ti`/younger-transaction write-write ordering as a conflict requiring rollback, but view serializability recognizes that since no one reads `Ti`'s discarded value and the *final* write is the younger transaction's, the schedule is view-equivalent to the timestamp-order serial schedule. By skipping obsolete writes rather than aborting, Thomas's rule *accepts* schedules that are view-serializable but not conflict-serializable, increasing concurrency (fewer rollbacks). The catch is that it only handles obsolete *writes* this way — it doesn't and can't ignore obsolete reads — and it requires care with recoverability. The depth signal: connecting "ignore obsolete write" → "blind write" → "the exact gap between conflict and view serializability" → "more concurrency via fewer aborts."

---

## 52. Validation (Optimistic) Concurrency Control & MVCC

### 52.1 Optimistic Concurrency Control (OCC) — three phases

Locking and timestamp ordering are **pessimistic** — they assume conflicts and prevent them up front, paying overhead even when conflicts never happen. **OCC** bets the opposite: conflicts are *rare*, so let transactions run unchecked and only verify at the end. Each transaction has three phases:

```text
   1. READ phase:     execute fully, but write to a PRIVATE local workspace
                      (no changes visible to others, no locks taken)
   2. VALIDATION phase: at commit, check whether this transaction conflicts with
                      any other that committed during its read phase
                      (using read-sets, write-sets, and timestamps)
   3. WRITE phase:    if validation passes, copy local writes into the database;
                      if it fails, DISCARD everything and restart the transaction
```

- **Strength:** zero locking overhead, no blocking, no deadlock — superb for **low-contention, read-heavy** workloads (most web traffic).
- **Weakness:** under **high contention**, validation fails often, and the wasted read-phase work plus restarts can make it *worse* than locking. The cost of being wrong about "conflicts are rare" is high.

### 52.2 Multiversion Concurrency Control (MVCC) — how real databases actually do it

The dominant approach in modern engines (**PostgreSQL, Oracle, MySQL/InnoDB, SQL Server snapshot**) is **MVCC**: instead of overwriting data, each write creates a **new version** of the row, tagged with the writing transaction's information. Readers see the version that was committed as of their transaction's start — a **consistent snapshot**.

```text
   Without MVCC (single version):  writers block readers, readers block writers.
   With MVCC (multiple versions):
       T_writer creates row version v2 (v1 still exists, marked superseded)
       T_reader (started before T_writer committed) still sees v1  ← no blocking!
   → "readers don't block writers, writers don't block readers"  (the MVCC slogan)
```

This is transformative for read-heavy workloads: a long analytical query reads a stable snapshot without blocking concurrent writers, and writers proceed without waiting for readers. The cost: **version storage and cleanup** — old versions accumulate and must be garbage-collected (PostgreSQL's `VACUUM`, Oracle's undo segments, InnoDB's purge thread). Bloat from un-vacuumed versions is a real operational concern (Part 9).

### 52.3 Snapshot Isolation and its gap

MVCC naturally provides **Snapshot Isolation (SI)**: each transaction reads a frozen snapshot and (under first-committer-wins) aborts only on write-write conflicts to the *same* item. SI prevents dirty reads, non-repeatable reads, and many phantoms — but **not write skew** (§45.3), because it doesn't detect *read-write* dependency cycles. PostgreSQL's `SERIALIZABLE` level adds **Serializable Snapshot Isolation (SSI)**, which tracks read-write dependencies and aborts transactions forming a dangerous cycle, closing the write-skew gap at the cost of some aborts.

---

#### Interview Questions — OCC & MVCC

##### EASY — *What are the three phases of optimistic concurrency control?* (≈2 min)

Read phase (run the transaction against a private workspace, no locks), validation phase (at commit, check for conflicts with transactions that committed meanwhile), and write phase (apply the private changes if validation passed, otherwise discard and restart).

##### MEDIUM — *What does the MVCC slogan "readers don't block writers, writers don't block readers" mean, and what's the cost?* (≈4 min)

It means a transaction *reading* data never waits for a transaction *writing* the same data, and vice versa — because writes create *new versions* rather than overwriting, so a reader simply reads the version that was committed as of its snapshot while a writer concurrently produces a newer version. This eliminates the read-write blocking that single-version locking suffers, hugely benefiting read-heavy and mixed workloads (a long report doesn't freeze out updates). The cost is **version management**: old row versions linger until no transaction can still need them and must be **garbage-collected** (PostgreSQL `VACUUM`, InnoDB purge, Oracle undo), which consumes I/O and, if it falls behind, causes **bloat** (wasted space and slower scans). So MVCC trades blocking for storage-and-cleanup overhead.

##### HARD — *When would optimistic concurrency control outperform locking, and when would it be a disaster? Tie it to MVCC and snapshot isolation.* (≈6 min)

OCC outperforms locking when **contention is low** — many transactions, but they rarely touch the *same* data (typical of read-mostly web workloads with scattered writes). There, locking pays constant overhead (acquiring/releasing locks, lock-table contention, occasional blocking) for conflicts that almost never materialize, while OCC runs lock-free and validation almost always succeeds, so the optimistic bet pays off with higher throughput and no deadlocks. OCC becomes a **disaster under high contention**: if many transactions hit the same hot rows, validation fails frequently, and each failure means the *entire read phase was wasted work* that must be redone — leading to a vicious cycle of repeated restarts (sometimes called *livelock*) where the system does enormous work but little of it commits, often performing *worse* than locking (which at least lets one transaction proceed while others simply wait). The connection to MVCC/SI: real systems blend these ideas — MVCC gives readers lock-free consistent snapshots (the optimistic benefit for reads) while still using locks or first-committer-wins for *write-write* conflicts (pessimism where it's needed). Snapshot isolation is essentially "optimistic for reads, conflict-detected for same-item writes," which is why it scales beautifully for read-heavy workloads but leaves the *write-skew* gap (§45.3) — and serializable SSI re-adds read-write conflict detection (more optimistic-style aborts) to close it, again trading throughput for correctness under contention. The unifying principle the question tests: **the optimal concurrency-control strategy is a function of the workload's contention level**, and modern engines pick optimistic mechanisms where conflicts are rare (reads) and pessimistic ones where they're likely (hot writes).

---

## 53. Deadlocks in Databases

Lock-based protocols (2PL) can deadlock (§50.3). A **deadlock** is a cycle of transactions each waiting for a lock held by the next. There are two strategic responses: **detect-and-recover** or **prevent**.

### 53.1 Deadlock detection — the wait-for graph

Maintain a **wait-for graph (WFG)**: a node per active transaction, and an edge `Ti → Tj` meaning "`Ti` is waiting for a lock held by `Tj`." A **cycle** in the WFG *is* a deadlock.

```text
   T1 holds A, wants B (held by T2)      Wait-for graph:
   T2 holds B, wants A (held by T1)          ┌────┐ ───► ┌────┐
                                             │ T1 │      │ T2 │
                                             └────┘ ◄─── └────┘
                                                  CYCLE → DEADLOCK
   Resolution: pick a VICTIM (cheapest to roll back — least work done,
               fewest locks, youngest) and ABORT it to break the cycle.
```
The system runs cycle detection periodically (or when a lock wait exceeds a threshold). **Victim selection** minimizes wasted work (roll back the transaction that's done the least, has the fewest locks, or is youngest), and must guard against **starvation** (a transaction repeatedly chosen as victim) by factoring in how many times it's already been rolled back.

### 53.2 Deadlock prevention — timestamp schemes

Instead of detecting cycles, *prevent* them by allowing waits in only one timestamp direction. Both schemes use transaction timestamps (older = smaller); when `Ti` requests a lock held by `Tj`:

```text
   WAIT–DIE (non-preemptive):
       if TS(Ti) < TS(Tj):   Ti is OLDER  → Ti WAITS
       else:                 Ti is YOUNGER→ Ti DIES (rolls back, restarts w/ same TS)
       Mnemonic: "older waits, younger dies."  A txn only waits for YOUNGER ones.

   WOUND–WAIT (preemptive):
       if TS(Ti) < TS(Tj):   Ti is OLDER  → Ti WOUNDS Tj (Tj rolls back)
       else:                 Ti is YOUNGER→ Ti WAITS
       Mnemonic: "older wounds, younger waits." A txn only waits for OLDER ones.
```

**Why both are deadlock-free:** in *wait-die*, every wait edge goes older→younger (lower TS → higher TS); in *wound-wait*, every wait edge goes younger→older. Either way, all wait edges point in **one consistent timestamp direction**, so the wait-for graph can never contain a cycle (a cycle would require edges going both ways). Both schemes favor **older** transactions (a rolled-back transaction keeps its original timestamp, so it eventually becomes the oldest and is guaranteed to finish — **no starvation**).

| | Wait-Die | Wound-Wait |
|---|----------|------------|
| Type | Non-preemptive (a txn only kills *itself*) | Preemptive (an older txn kills a younger holder) |
| Older txn requesting | Waits | Wounds (preempts) the holder |
| Younger txn requesting | Dies (rolls back) | Waits |
| Rollbacks | Tend to be more (younger dies on each conflict) | Tend to be fewer (younger waits) |
| Starvation | Prevented (keep original TS) | Prevented (keep original TS) |

### 53.3 Deadlock avoidance via timeouts (the pragmatic choice)

Many systems use neither full detection nor timestamp prevention but a simple **lock timeout**: if a transaction waits longer than a threshold, assume deadlock and abort it. Crude (it aborts some non-deadlocked transactions that were merely slow) but cheap and simple. Modern engines (PostgreSQL, MySQL/InnoDB) actually run real **wait-for-graph detection** and report the cycle, choosing a victim — InnoDB, for instance, rolls back the transaction that has modified the fewest rows.

---

#### Interview Questions — Deadlocks

##### EASY — *How is a deadlock detected using a wait-for graph?* (≈2 min)

Build a graph with a node per transaction and an edge `Ti → Tj` whenever `Ti` is blocked waiting for a lock held by `Tj`. A **cycle** in this graph means each transaction in the cycle is waiting on the next, forever — that's a deadlock. The system breaks it by aborting a victim transaction in the cycle.

##### MEDIUM — *Compare wait-die and wound-wait. Which is preemptive?* (≈4 min)

Both are timestamp-based prevention schemes (older = smaller timestamp). In **wait-die** (non-preemptive), when a transaction requests a lock held by another: if the requester is *older*, it **waits**; if *younger*, it **dies** (rolls back) — a transaction only ever aborts *itself*, never forcing another to abort. In **wound-wait** (preemptive), if the requester is *older*, it **wounds** (forces the rollback of) the younger holder; if *younger*, it **waits** — here an older transaction can *preempt* a younger one. So **wound-wait is the preemptive scheme**. Both are deadlock-free because waits go in a single timestamp direction (wait-die: older waits for younger; wound-wait: younger waits for older), so no cycle can form; and both prevent starvation by having a rolled-back transaction keep its original timestamp so it eventually becomes oldest. Wound-wait tends to cause fewer rollbacks (younger transactions wait rather than die).

##### HARD — *Prove that wait-die cannot produce a deadlock, and explain how it avoids starvation.* (≈6 min)

**No deadlock:** in wait-die, a transaction `Ti` is allowed to *wait* for a transaction `Tj` (holding a lock `Ti` wants) only when `TS(Ti) < TS(Tj)` — i.e., only when `Ti` is *older* than `Tj`. (If `Ti` were younger, it would *die* instead of waiting.) Therefore every "waits-for" edge `Ti → Tj` in the wait-for graph satisfies `TS(Ti) < TS(Tj)` — every edge points from a smaller timestamp to a larger one. A deadlock requires a **cycle** `Ti → Tj → ... → Ti`, which would mean `TS(Ti) < TS(Tj) < ... < TS(Ti)`, i.e., `TS(Ti) < TS(Ti)` — a contradiction. Since timestamps are a total order, no such cycle can exist, so wait-die is provably deadlock-free. (Wound-wait has the symmetric proof: all wait edges point from larger to smaller timestamp.) **No starvation:** the danger is that a transaction repeatedly dies and never finishes. Wait-die prevents this with one rule — **a transaction that is rolled back is restarted with its *original* timestamp**, not a fresh (larger) one. Because its timestamp never increases, the transaction grows *relatively older* over time as new transactions enter with larger timestamps; eventually it becomes the **oldest** transaction in the system, and an oldest transaction *never* dies under wait-die (it always waits, never aborts, since there's no transaction older than it to trigger the "younger dies" branch). So every transaction is guaranteed to eventually complete — no starvation. The depth signal: the cycle-impossibility argument via the strict timestamp ordering of wait edges, plus the original-timestamp-on-restart invariant that guarantees progress. This same reasoning, mirrored, explains wound-wait.

---

## 54. Isolation Levels Revisited — Paying Off the Part 2 Debt

Part 2 §28.2 listed the four ANSI isolation levels and warned that their *behavior* varies by engine. Now, with the mechanisms in hand, we can explain *why* each level permits what it does and *how* engines implement them.

### 54.1 The anomaly-vs-level table (the ANSI definition)

| Isolation level | Dirty read | Non-repeatable read | Phantom read | How achieved (typical) |
|-----------------|------------|---------------------|--------------|------------------------|
| **READ UNCOMMITTED** | ✗ allowed | ✗ allowed | ✗ allowed | No read locks / read latest version incl. uncommitted |
| **READ COMMITTED** | ✓ prevented | ✗ allowed | ✗ allowed | Read locks held briefly / read latest *committed* version per statement |
| **REPEATABLE READ** | ✓ prevented | ✓ prevented | ✗ allowed* | Hold read locks to commit / snapshot fixed at txn start |
| **SERIALIZABLE** | ✓ prevented | ✓ prevented | ✓ prevented | Range/predicate locks / SSI conflict detection |

The ANSI levels are defined *by which anomalies they forbid* — a behavioral, not mechanistic, definition, which is exactly why two engines can both claim "REPEATABLE READ" while doing different things underneath.

### 54.2 The vendor reality (the trap, finally explained)

- **PostgreSQL** default is **READ COMMITTED**. Its **REPEATABLE READ** is *snapshot isolation* — it freezes a snapshot at transaction start, which prevents non-repeatable reads *and most phantoms* (stronger than the ANSI minimum). Its **SERIALIZABLE** uses **SSI** to also catch write skew (§52.3). So PostgreSQL's RR is "stronger than the standard requires," and its SERIALIZABLE is genuinely serializable.
- **MySQL / InnoDB** default is **REPEATABLE READ**, implemented with MVCC snapshots *plus* **next-key (gap) locking** that prevents many phantoms — again, stronger than the bare ANSI RR. Its SERIALIZABLE essentially turns plain `SELECT`s into locking reads.
- **Oracle** offers **READ COMMITTED** (default) and **SERIALIZABLE** — and notably has **no READ UNCOMMITTED** (its MVCC means you never *need* dirty reads to avoid blocking). Oracle's "SERIALIZABLE" is actually *snapshot isolation*, so it can exhibit **write skew** — i.e., Oracle's SERIALIZABLE is *not* truly serializable in the textbook sense, a famous subtlety.
- **SQL Server** defaults to **READ COMMITTED** (lock-based) but offers **READ COMMITTED SNAPSHOT** (MVCC) and a separate **SNAPSHOT** isolation level; its **SERIALIZABLE** uses range locks.

> **The one sentence to remember:** *isolation-level names describe intended anomaly prevention, not implementation, and several engines' "SERIALIZABLE" is actually snapshot isolation (vulnerable to write skew) unless they specifically implement conflict-cycle detection like PostgreSQL's SSI.* Never reason about a concurrency bug from the level *name* alone — check the engine's concrete mechanism. (Detailed per-engine traps go in the final tricky-questions bank.)

---

#### Interview Questions — Isolation Levels

##### EASY — *Which anomaly does READ COMMITTED prevent that READ UNCOMMITTED does not?* (≈2 min)

Dirty reads — READ COMMITTED ensures you only ever read data that has been committed by other transactions, whereas READ UNCOMMITTED lets you read another transaction's uncommitted (possibly soon-to-be-rolled-back) changes.

##### MEDIUM — *Two databases both run at "REPEATABLE READ" but behave differently on a phantom-read test. How is that possible?* (≈4 min)

Because "REPEATABLE READ" is defined by *which anomalies it forbids* (the ANSI behavioral spec: no dirty or non-repeatable reads; phantoms *permitted*), not by a mandated implementation — so each engine is free to implement it differently as long as it meets that minimum, and engines routinely exceed the minimum in *different* ways. PostgreSQL implements RR as **snapshot isolation** (a frozen snapshot from transaction start), which incidentally also hides concurrent inserts, so it prevents phantoms beyond the ANSI requirement. MySQL/InnoDB implements RR with MVCC snapshots *plus* **next-key/gap locking**, which locks the gaps where new rows could appear, also preventing many phantoms — but via locking rather than snapshotting, with different blocking behavior. A stricter lock-based RR might prevent phantoms; a looser one might allow them. So two "REPEATABLE READ" engines legitimately diverge on phantoms because the standard only sets a floor, and the mechanisms (snapshot vs. gap-locking vs. plain read-locks) differ above that floor. The lesson: test against the actual engine, never reason from the level name.

##### HARD — *Oracle's "SERIALIZABLE" isn't truly serializable. Explain.* (≈6 min)

Oracle implements its `SERIALIZABLE` isolation level as **snapshot isolation (SI)**, not as true serializability. Under SI, each transaction reads from a consistent snapshot fixed at its start and, on commit, is aborted only if it attempts to modify a row that *another concurrent transaction has already modified and committed* (first-committer-wins on the *same* item). This prevents dirty reads, non-repeatable reads, and phantoms *as observed within a transaction's snapshot* — so it *looks* serializable for most workloads. But SI has a precise gap: it never checks whether the data a transaction *read* was invalidated by another transaction's *write* to a *different* item — i.e., it doesn't detect **read-write dependency cycles**. This permits **write skew** (§45.3): two transactions read an overlapping set, each writes a *different* row, neither conflicts on the same item, both commit, and together they violate an invariant that no serial execution would (the on-call-doctors example). A *truly* serializable execution would be equivalent to *some* one-at-a-time order, and no serial order produces the write-skew outcome — so Oracle's SI-based "SERIALIZABLE" admits non-serializable histories, making the label technically inaccurate by the textbook definition. (PostgreSQL closed this gap by adding **Serializable Snapshot Isolation**, which tracks read-write dependencies and aborts transactions that would form a dangerous cycle, achieving genuine serializability.) The practical upshot: on Oracle, if your correctness depends on preventing write skew, you must add explicit `SELECT ... FOR UPDATE` locking on the rows you read, because the isolation level alone won't catch it. The depth being tested: knowing that "SERIALIZABLE" is a *claimed guarantee* some engines under-deliver, identifying the specific failure (write skew from undetected read-write conflicts), and naming both the cause (SI's first-committer-wins only catches write-write) and the remedy (SSI, or manual `FOR UPDATE`).

---

## Further Reading (Part 4)

**Foundational work**
- Jim Gray, "The Transaction Concept: Virtues and Limitations" (1981) — the conceptual origin; readable and foundational.
- Theo Härder & Andreas Reuter, "Principles of Transaction-Oriented Database Recovery" (1983) — where the ACID acronym is introduced.
- K. P. Eswaran, J. Gray, R. Lorie, I. Traiger, "The Notions of Consistency and Predicate Locks in a Database System" (1976) — the System R paper that established 2PL and predicate locking.
- H. Berenson et al., "A Critique of ANSI SQL Isolation Levels" (1995) — the paper that exposed snapshot isolation and write skew; essential for §54.
- Cahill, Röhm, Fekete, "Serializable Isolation for Snapshot Databases" (2008) — the SSI work behind PostgreSQL's true serializable level.

**Textbooks**
- Silberschatz, Korth & Sudarshan, *Database System Concepts* — the transactions/concurrency chapters use exactly this notation (schedules, precedence graphs, 2PL variants, wait-die/wound-wait).
- Bernstein, Hadzilacos & Goodman, *Concurrency Control and Recovery in Database Systems* (free online) — the deepest single reference on this part.
- Elmasri & Navathe — clear treatment of recoverability classes and the schedule hierarchy.

**Courses & docs**
- CMU 15-445 lectures on concurrency control and MVCC (Andy Pavlo) — the best modern treatment of how real engines implement this.
- PostgreSQL docs, "Concurrency Control" chapter — the clearest vendor explanation of MVCC, snapshot isolation, and SSI.
- MySQL InnoDB "Locking and Transaction Model"; Oracle "Data Concurrency and Consistency."

---

### Key Takeaways from Part 4

1. **Two threats, two defenses:** failure → recovery (Part 5); interference → concurrency control (this part). ACID names the guarantees, each enforced by a specific subsystem (§43).
2. **A transaction is reversible until "committed"; after that, only compensation** (a new transaction) can undo it (§44).
3. **Concurrency anomalies** — lost update, dirty read, non-repeatable read, phantom, write skew — are the bugs concurrency control exists to prevent; isolation levels are defined by *which* they permit (§45, §54).
4. **Serializability is the correctness criterion.** Conflict serializability = acyclic precedence graph (cheap, exact); view serializability is more permissive but NP-complete to test; the gap is exactly *blind writes* (§46).
5. **Serializability ⟂ recoverability** — independent axes. Strict ⊂ cascadeless ⊂ recoverable; real systems want serializable *and* (usually) strict (§47).
6. **Strict 2PL** is the workhorse: conflict-serializable + strict (cascade-free, easy recovery), at the cost of longer write-lock holds; it can still deadlock (§50).
7. **Timestamp ordering** trades blocking for aborting (deadlock-free but starvation-prone); **Thomas's Write Rule** skips obsolete writes, reaching view-serializable schedules (§51).
8. **MVCC is how real databases scale reads** — "readers don't block writers" — providing snapshot isolation, whose gap is *write skew*, closed by SSI (§52, §54).
9. **Deadlocks:** detect via wait-for-graph cycles (abort a victim), or prevent via wait-die / wound-wait (waits in one timestamp direction → no cycle; original timestamp on restart → no starvation) (§53).
10. **Isolation-level names are a floor, not an implementation** — several engines' "SERIALIZABLE" is snapshot isolation (write-skew-prone) unless they add conflict-cycle detection (§54).

---

> **End of Part 4.** Part 5 (Recovery & Storage — failure classification, the log and write-ahead logging, deferred vs immediate update, undo/redo, the ARIES algorithm with its analysis/redo/undo passes, checkpoints, shadow paging, buffer management policies, and the storage hierarchy/file organization) continues the numbering from §54. It is the natural sequel: this part repeatedly deferred "how the log enables atomicity and durability" to Part 5, and Part 5 delivers it. Say the word and I'll build it at this depth.
