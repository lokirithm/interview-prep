# Database Management Systems — Complete Course & Interview Notes

## Continuation (Part 3) — Normalization & Dependency Theory

> **Continues from Part 2.** Parts 1–2 built the relational model, keys, and SQL. This part is the *theory of good schema design*: given a set of facts and the rules among them (functional dependencies), how do we mechanically decide whether a schema is well-formed, and how do we fix it without losing information or rules? Section numbering continues from Part 2's §31, so Functional Dependencies begins at **§32**.
>
> **Why this unit feels different.** Everything here is an *algorithm with a proof obligation*. Normalization is not a matter of taste — it is a sequence of decidable tests (closure, lossless-join, dependency-preservation) applied to a set of dependencies. So this part is built around **worked dry-runs**: every algorithm is run by hand on a concrete example, because in exams and interviews you will be asked to *execute* them, not describe them. Read with paper.
>
> **The one-sentence thesis.** Normalization removes *redundancy* so that each fact is stored exactly once; the cost is more tables and more joins; the discipline is doing it *losslessly* and, where possible, *dependency-preservingly*. Hold that sentence; everything below is its elaboration.

---

## 32. Functional Dependencies

### 32.1 The definition, and why it is the atom of design theory

A **functional dependency (FD)** `X → Y` ("X functionally determines Y," or "Y depends on X") holds on a relation `R` if, **in every legal instance**, any two tuples that agree on all attributes of `X` also agree on all attributes of `Y`. Formally: for tuples `t1, t2 ∈ R`, if `t1[X] = t2[X]` then `t1[Y] = t2[Y]`.

The phrase *"in every legal instance"* is the crux and the most common misunderstanding. An FD is a statement about the **semantics of the data** — a business rule — **not** a coincidence in the current rows. If `roll → name` holds, it means *the enterprise guarantees* a roll number identifies exactly one name; observing that today's data happens to have no two equal rolls with different names does **not** establish the FD. You cannot read FDs *off* an instance; you can only *refute* a claimed FD with a counterexample instance. FDs are given to you (by the problem, the requirements, the domain expert); your job is to compute their consequences.

> **Real-world analogy.** A functional dependency is a *function* in the mathematical sense: `name = f(roll)`. Just as `f(3)` can't be both 9 and 10, one `roll` can't map to two `name`s. The FD `roll → name` says "the mapping from roll to name is a well-defined function." Everything in this part is reasoning about such functions.

### 32.2 The deep "why": FDs are how redundancy is *detected*

Redundancy — the same fact stored many times — is the disease normalization cures, and FDs are the *diagnostic instrument*. Consider:

```text
   Enrollment(roll, name, course, grade)
   ┌──────┬───────┬────────┬───────┐
   │ roll │ name  │ course │ grade │
   ├──────┼───────┼────────┼───────┤
   │ 101  │ Alice │ CS305  │ A     │  ← "Alice" stored here
   │ 101  │ Alice │ CS210  │ B     │  ← "Alice" stored AGAIN  (redundant!)
   │ 102  │ Bob   │ CS305  │ A     │
   └──────┴───────┴────────┴───────┘
```

Why is `Alice` duplicated? Because `roll → name` holds but `{roll}` is **not** the whole key (`{roll, course}` is). The name depends on only *part* of the key, so it repeats for every course Alice takes. That repetition is exactly a **partial dependency** (§38.3), and it causes three anomalies:

- **Update anomaly.** Correct Alice's name → you must update *every* row, or the table becomes inconsistent (the §1.2 file-system disease, reborn inside a single table).
- **Insertion anomaly.** Want to record a new student with no enrollment yet? You can't — there's no course to complete the key (unless you allow NULLs in the key, violating entity integrity).
- **Deletion anomaly.** Delete Alice's last enrollment → you lose the fact that Alice exists at all.

**The entire machinery of normalization exists to detect, via FDs, exactly these mismatches between what determines what and what the key is — and to split tables so every non-key fact depends on the *whole* key and *nothing but* the key.** (The famous mnemonic, attributed to a riff on the U.S. courtroom oath: *every non-key attribute must depend on "the key, the whole key, and nothing but the key, so help me Codd."* That single line encodes 2NF, 3NF, and BCNF respectively.)

### 32.3 Trivial, non-trivial, completely non-trivial

- **Trivial FD:** `X → Y` where `Y ⊆ X`. Always holds, carries no information (`{roll, name} → roll`).
- **Non-trivial FD:** `X → Y` where `Y ⊄ X` (at least one attribute of Y is outside X).
- **Completely non-trivial:** `X → Y` where `X ∩ Y = ∅`.

Only non-trivial FDs constrain the design; trivial ones are logical tautologies.

### 32.4 A note on the closure of an FD *set* — `F⁺`

Given a set `F` of FDs, the **closure `F⁺`** is the set of *all* FDs logically implied by `F`. We almost never enumerate `F⁺` (it's exponentially large); instead we test membership ("does `F` imply `X → Y`?") via **attribute closure** (§34), which is the efficient, practical tool. Keep `F⁺` as a concept; use closure as the algorithm.

---

#### Interview Questions — Functional Dependencies

##### EASY — *Define a functional dependency.* (≈2 min)

`X → Y` holds on `R` if, in every valid instance, any two tuples agreeing on `X` also agree on `Y` — i.e., `X` uniquely determines `Y`. It's a semantic/business rule about the data, not an observation about current rows.

##### MEDIUM — *Can you infer an FD by looking at a table instance? Explain.* (≈4 min)

No — not *confirm* one. An instance can only **disprove** a claimed FD (find two tuples that agree on `X` but differ on `Y`, and `X → Y` is refuted). It can never **prove** one, because the FD is a constraint over *all possible legal instances*, and the current rows are just one sample; tomorrow's insert could violate a pattern that holds today. FDs come from understanding the domain ("a roll number identifies one student"). This distinction matters in interviews: candidates who say "I see no duplicates, so `X → Y` holds" reveal they've confused a constraint with a coincidence.

##### HARD — *Explain precisely how a single FD produces update, insertion, and deletion anomalies, using a concrete table.* (≈6 min)

Take `Enrollment(roll, name, course, grade)` with key `{roll, course}` and the FD `roll → name`. Because `name` depends on only *part* of the key (`roll`), Alice's name is physically repeated once per course she takes. (1) **Update anomaly:** changing Alice's name requires modifying every row with `roll = 101`; miss one and the relation simultaneously asserts two names for one roll — an inconsistency the schema *permits*. (2) **Insertion anomaly:** you cannot record a student who hasn't enrolled in anything, because `course` is part of the primary key and can't be NULL (entity integrity, Part 1 §16.2) — so a fact about a student is hostage to an unrelated fact about enrollment. (3) **Deletion anomaly:** deleting Alice's only enrollment row also erases the only record that Alice exists — you can't delete one fact without collateral loss of another. The root cause in all three is the *partial dependency* `roll → name`: the fix is to split `name` into a `Student(roll, name)` table where `roll` is the whole key, so the name is stored once and the three anomalies vanish. The depth signal: tying each anomaly to the *same* structural cause (a non-key fact not depending on the whole key) rather than treating them as three unrelated problems.

---

## 33. Armstrong's Axioms

To compute the consequences of FDs, we need **inference rules** that are *sound* (derive only true FDs) and *complete* (derive *all* implied FDs). **W. W. Armstrong (1974)** gave exactly such a set — three primitive axioms, proven sound and complete for FDs.

### 33.1 The three primitive axioms

| Axiom | Rule | Meaning |
|-------|------|---------|
| **Reflexivity** | If `Y ⊆ X`, then `X → Y` | A set determines its own subsets (generates all trivial FDs) |
| **Augmentation** | If `X → Y`, then `XZ → YZ` | You can add the same attributes to both sides |
| **Transitivity** | If `X → Y` and `Y → Z`, then `X → Z` | Determination chains |

These three suffice to derive every implied FD. Reflexivity and augmentation are sometimes called "trivial-generating"; transitivity is the workhorse.

### 33.2 The three derived rules (convenient shortcuts)

| Rule | Statement | Derived from |
|------|-----------|--------------|
| **Union** | If `X → Y` and `X → Z`, then `X → YZ` | augmentation + transitivity |
| **Decomposition** | If `X → YZ`, then `X → Y` and `X → Z` | reflexivity + transitivity |
| **Pseudo-transitivity** | If `X → Y` and `WY → Z`, then `WX → Z` | augmentation + transitivity |

> **Decomposition + Union together** justify why we can freely treat FDs with composite right-hand sides as a *bundle of single-attribute FDs* — which is exactly what step 1 of canonical-cover computation exploits (§36). And **pseudo-transitivity** is the engine behind attribute-closure's iterative expansion (§34).

### 33.3 A short derivation (showing the axioms in action)

Given `A → B` and `BC → D`, prove `AC → D`:

```text
  1. A → B                    (given)
  2. AC → BC                  (augmentation of 1 with C)
  3. BC → D                   (given)
  4. AC → D                   (transitivity of 2 and 3)   ∎
```

This is also just pseudo-transitivity applied directly (`A→B`, `BC→D` ⟹ `AC→D`), but the step-by-step form is what an exam wants when it says "prove using Armstrong's axioms."

---

#### Interview Questions — Armstrong's Axioms

##### EASY — *Name Armstrong's three primitive axioms.* (≈1 min)

Reflexivity, augmentation, transitivity. (Union, decomposition, and pseudo-transitivity are *derived* rules, not primitives.)

##### MEDIUM — *What does it mean that Armstrong's axioms are "sound and complete"?* (≈4 min)

**Sound** = they never derive a false FD: anything you can prove with the axioms is genuinely implied by the given set `F` (it holds in every instance satisfying `F`). **Complete** = they derive *every* implied FD: if `X → Y` is logically implied by `F`, you *can* prove it using only the three axioms. Together, soundness + completeness mean the axioms exactly characterize logical implication for FDs — the syntactic notion (provable from axioms) coincides with the semantic notion (true in all models). This is what licenses us to *compute* with FDs: attribute closure (§34) is essentially a fast procedure that, by these axioms, finds precisely the implied FDs, no more and no less.

##### HARD — *Prove the decomposition rule (`X → YZ ⟹ X → Y`) from the primitive axioms.* (≈5 min)

```text
  1. X → YZ          (given)
  2. YZ → Y          (reflexivity, since Y ⊆ YZ)
  3. X → Y           (transitivity of 1 and 2)   ∎
```
The key insight is using **reflexivity** to manufacture the trivial FD `YZ → Y`, then chaining with **transitivity**. The symmetric argument with `YZ → Z` gives `X → Z`. This little proof is itself a good test of whether a candidate understands that the "derived" rules are conveniences, not new power — the three primitives already generate everything.

---

## 34. Closure of an Attribute Set (X⁺)

This is *the* central algorithm of the whole unit. Almost everything else — testing FD implication, finding candidate keys, checking lossless join, computing canonical cover — is built on it.

### 34.1 Definition and purpose

The **closure of an attribute set `X` under `F`**, written `X⁺`, is the set of *all* attributes functionally determined by `X` given the FDs in `F`. Intuitively: "starting from knowing `X`, what else can I figure out?"

Two immediate, heavily-used consequences:
- **`X → Y` is implied by `F` if and only if `Y ⊆ X⁺`.** (This is how you test FD membership without enumerating `F⁺`.)
- **`X` is a superkey of `R` if and only if `X⁺ = R`** (X determines every attribute). (This is how you find keys, §35.)

### 34.2 The algorithm

```text
Algorithm CLOSURE(X, F):
    result ← X
    repeat
        for each FD  A → B  in F:
            if A ⊆ result and B ⊄ result:
                result ← result ∪ B
    until result stops changing
    return result
```
Complexity: linear-ish in the size of `F` with the right data structures; for hand computation, just iterate until a full pass adds nothing.

### 34.3 Worked dry-run

`R(A, B, C, D, E)`, with `F = { A → B,  BC → D,  D → E,  E → A }`. Compute `{A, C}⁺`.

```text
  result = {A, C}                              (start with X)

  Pass 1:
    A → B    : A ∈ result?  yes  → add B    → result = {A, B, C}
    BC → D   : B,C ∈ result? yes → add D    → result = {A, B, C, D}
    D → E    : D ∈ result?  yes  → add E    → result = {A, B, C, D, E}
    E → A    : A already in result, no change

  Pass 2: no FD adds anything new → STOP

  {A, C}⁺ = {A, B, C, D, E} = R
```

**Interpretation.** Since `{A,C}⁺ = R`, the set `{A,C}` is a **superkey**. Is it a *candidate* key (minimal)? Check its proper subsets: `{A}⁺ = {A,B}` (only `A→B` fires; `BC→D` needs `C`) — not all attributes. `{C}⁺ = {C}` — nothing fires. Since neither single attribute is a superkey, `{A,C}` is minimal → **`{A,C}` is a candidate key.**

### 34.4 Using closure to test an FD

Does `F` imply `AC → E`? Compute `{A,C}⁺ = {A,B,C,D,E}` (above); `E ∈ {A,C}⁺` → **yes**, `AC → E` is implied. Does `F` imply `D → C`? `{D}⁺ = {D, E, A, B}` (`D→E`, `E→A`, `A→B`; `BC→D` needs `C` which we don't have) — `C ∉ {D}⁺` → **no**.

---

#### Interview Questions — Attribute Closure

##### EASY — *What does `X⁺` tell you about whether `X` is a superkey?* (≈2 min)

`X` is a superkey iff `X⁺` equals the full set of attributes `R` — i.e., `X` functionally determines every attribute. If `X⁺ ⊂ R`, `X` is not a superkey.

##### MEDIUM — *Compute `{A}⁺` for `F = {A→B, B→C, C→D}` and state what it proves.* (≈3 min)

`{A}⁺`: start `{A}`; `A→B` adds `B`; `B→C` adds `C`; `C→D` adds `D` → `{A,B,C,D}`. Since this is all of `R`, `{A}` is a superkey, and being a single attribute it's trivially minimal, so `{A}` is *the* candidate key. It also proves, e.g., that `A → D` is implied (transitively), without us ever writing `A→D` explicitly.

##### HARD — *Why do we use attribute closure instead of computing `F⁺` directly to test implication?* (≈5 min)

Because `F⁺` — the set of *all* implied FDs — can be **exponentially large** in the number of attributes (every subset of attributes can appear on each side, so the count blows up combinatorially), making its enumeration intractable and pointless for a yes/no implication question. Attribute closure sidesteps this entirely: to test whether `F ⊨ X → Y`, we don't need all of `F⁺`; we only need to know whether `Y ⊆ X⁺`, and `X⁺` is computable in time roughly **linear** in the size of `F` (one fixpoint iteration that each pass either grows `result` or terminates, bounded by the number of attributes). So closure converts an exponential enumeration problem into a small fixpoint computation. This is the recurring theme of the unit — **we never materialize `F⁺`; we answer every question (implication, keys, lossless join, redundancy) through targeted closures** — and articulating *why* (the exponential blowup vs. the linear fixpoint) is the depth the question is probing.

---

## 35. Finding Candidate Keys

A candidate key is a *minimal* superkey (Part 1 §16.3). With attribute closure in hand, finding all candidate keys becomes systematic. The naïve approach (test the closure of every attribute subset) is exponential; the **partition method** prunes the search dramatically.

### 35.1 The partition heuristic

Classify each attribute of `R` by where it appears in `F`'s FDs:

| Class | Appears... | Consequence for keys |
|-------|-----------|----------------------|
| **L** (essential) | only on the **L**eft side (or in no FD) | **Must** be in *every* candidate key |
| **R** | only on the **R**ight side | **Cannot** be in *any* candidate key |
| **B** (both) | on **B**oth sides | *May* be in some candidate keys |
| **N** (neither) | in no FD at all | Like L — must be in every key |

**Procedure:**
1. Let `L` = the must-include attributes (classes L and N). Compute `L⁺`.
2. If `L⁺ = R`, then `L` is the *unique* candidate key. Done.
3. Otherwise, add attributes from class **B** (one at a time, then pairs, …), recompute closures, and keep every minimal combination whose closure is `R`.

### 35.2 Worked dry-run (a "cycle" example with many keys)

`R(A, B, C, D, E, F)`, `F = { AB → C,  C → D,  D → E,  E → F,  F → A }`.

**Classify:**
```text
  RHS attributes: C, D, E, F, A         (these appear on some right side)
  LHS attributes: A, B, C, D, E, F
  Only-on-LHS (essential, class L): B    (B never appears on any RHS)
  Only-on-RHS (class R, excluded):  none all of A,C,D,E,F also appear on LHS
  Both (class B): A, C, D, E, F
```
So **`B` must be in every candidate key.** Compute `{B}⁺ = {B}` — not all of `R`, so `B` alone is not a key; we must combine `B` with class-B attributes.

**Test `B` + each class-B attribute:**
```text
  {A,B}⁺ : AB→C(C), C→D(D), D→E(E), E→F(F), F→A(have)  → {A,B,C,D,E,F} = R  ✔ superkey
           minimal? {A}⁺={A}, {B}⁺={B} → neither is a key → {A,B} is a CANDIDATE KEY
  {B,C}⁺ : C→D(D),D→E(E),E→F(F),F→A(A), now A,B → AB→C(have) → R  ✔
           minimal? {C}⁺={C,D,E,F,A} (missing B) → {B,C} is a CANDIDATE KEY
  {B,D}⁺ : D→E→F→A, then AB→C → R  ✔  ;  {D}⁺={D,E,F,A} missing B → CANDIDATE KEY
  {B,E}⁺ : E→F→A, AB→C, ... → R  ✔  ;  {E}⁺={E,F,A} missing B → CANDIDATE KEY
  {B,F}⁺ : F→A, AB→C, ... → R  ✔  ;  {F}⁺={F,A} missing B → CANDIDATE KEY
```

**Candidate keys: `{AB, BC, BD, BE, BF}`.** The pattern: `A, C, D, E, F` form a *determination cycle* (`C→D→E→F→A`, and `AB→C` closes it through `B`), so combining the essential `B` with *any one* of them yields a key.

**Prime attributes** (appear in some candidate key): `A, B, C, D, E, F` — all six. **Non-prime:** none. (Useful for 2NF/3NF checks later.)

### 35.3 A second dry-run (with non-prime attributes — needed for normalization)

`R(A, B, C, D)`, `F = { AB → C,  C → D,  D → A }`.

```text
  Only-on-LHS (essential): B            (B never on RHS)
  {B}⁺ = {B}  → not a key
  {A,B}⁺ : AB→C(C), C→D(D), D→A(have) → {A,B,C,D} = R ✔ ; {A}⁺={A} → CANDIDATE KEY
  {B,C}⁺ : C→D(D), D→A(A), AB→C(have) → R ✔ ; {C}⁺={C,D,A} missing B → CANDIDATE KEY
  {B,D}⁺ : D→A(A), AB→C(C) → R ✔ ; {D}⁺={D,A} missing B → CANDIDATE KEY

  Candidate keys: {AB, BC, BD}
  Prime attributes: A, B, C, D  (A∈AB, B∈all, C∈BC, D∈BD) → again all prime here
```

> **Teaching note.** In both examples all attributes turned out prime, which is common when FDs form cycles. For a clean *non-prime* attribute (needed to *see* a 2NF/3NF violation), use `R(A,B,C,D)` with `F = {AB → C, AB → D, A → C}`: here the only candidate key is `{A,B}` (B is essential, `{A,B}⁺ = R`), `C` and `D` are non-prime, and `A → C` is a **partial dependency** (C depends on part of the key) — the textbook 2NF violation we dissect in §38.

---

#### Interview Questions — Candidate Keys

##### EASY — *An attribute appears only on the right-hand side of every FD. Can it be part of a candidate key?* (≈2 min)

No. If an attribute never appears on any left-hand side, nothing in the FDs lets it *help determine* other attributes — adding it to a key set never enlarges the closure, so it can be removed without losing superkey status, meaning a minimal key never needs it. (It's still determined *by* the key, just not part of it.)

##### MEDIUM — *Find all candidate keys of `R(A,B,C,D)` with `F = {AB→C, C→D, D→A}`.* (≈5 min)

See §35.3: `B` is essential (only on LHS). `{B}⁺={B}`, so combine. `{A,B}⁺=R`, `{B,C}⁺=R`, `{B,D}⁺=R`, each minimal → candidate keys are **`{AB, BC, BD}`**. The reasoning to *show* the interviewer: identify the essential attribute first (huge pruning), then test minimal combinations, confirming minimality by checking that dropping any attribute shrinks the closure below `R`.

##### HARD — *Give an algorithm to find candidate keys and explain why testing every subset is wasteful.* (≈6 min)

The principled algorithm: (1) **Partition** attributes — those appearing only on FD left sides (or in no FD) are *essential* and belong to **every** candidate key; those appearing only on right sides belong to **none**; the rest are "optional." (2) Compute the closure of the essential set; if it's already `R`, that's the unique candidate key. (3) Otherwise, extend the essential set with the smallest combinations of optional attributes whose closure is `R`, keeping only **minimal** such sets. Why brute force (closure of all `2ⁿ` subsets) is wasteful: it ignores the structure FDs impose. The partition step often *fixes* most of the key immediately (essential attributes) and *eliminates* others entirely (right-only attributes), collapsing the search space from `2ⁿ` to combinations over just the "optional" middle class — frequently a handful of attributes. There's also a correctness subtlety worth voicing: you must still check minimality (a superkey isn't a candidate key if a proper subset is also a superkey), and there can be exponentially many candidate keys in pathological cases (cyclic FDs, as in §35.2), so "find *all* candidate keys" is genuinely hard in the worst case — but the partition heuristic makes the typical case fast. The depth being tested is recognizing that FD structure (which side an attribute lives on) is what prunes the search.

---

## 36. Equivalence of FD Sets & Canonical (Minimal) Cover

### 36.1 Equivalence

Two FD sets `F` and `G` are **equivalent** (`F ≡ G`) if `F⁺ = G⁺` — they imply exactly the same FDs. Practically, you test equivalence with closures: `F ≡ G` iff **every FD in `F` is implied by `G`** *and* **every FD in `G` is implied by `F`** (check each `X→Y` in one set by computing `X⁺` under the *other* set and confirming `Y ⊆ X⁺`). If `F ⊆ G⁺` and `G ⊆ F⁺`, they're equivalent. `F` **covers** `G` if `G ⊆ F⁺`.

### 36.2 Canonical / minimal cover — definition and motivation

A **canonical cover (minimal cover) `Fc`** of `F` is an equivalent FD set (`Fc ≡ F`) that is *minimal* in three precise senses:

1. **Every right-hand side is a single attribute.**
2. **No left-hand side has an extraneous attribute** (no attribute on a LHS can be removed while preserving equivalence).
3. **No FD is redundant** (no whole FD can be removed while preserving equivalence).

*Why we want it:* the canonical cover is the **smallest, cleanest representation of the same constraints**, and it is the required input to the **3NF synthesis algorithm** (§39) — using a non-minimal cover there produces redundant tables. It also reveals the "true" dependencies after stripping derivable clutter.

> **Important:** the canonical cover is **not unique** — different orders of eliminating extraneous attributes/FDs can yield different (but equivalent) minimal covers. Any valid one is acceptable.

### 36.3 The algorithm

```text
1. SPLIT right-hand sides:  replace  X → AB  with  X → A,  X → B   (decomposition rule)
2. REMOVE extraneous LHS attributes:
      for each  X → A  with |X| > 1, for each attribute b in X:
          if  A ∈ (X − b)⁺  computed under the CURRENT set,
          then b is extraneous → replace  X → A  with  (X − b) → A
3. REMOVE redundant FDs:
      for each FD  X → A  in the set:
          if  A ∈ X⁺  computed under (current set MINUS this FD),
          then  X → A  is redundant → remove it
```
Order matters operationally; do step 1 fully, then 2, then 3 (re-checking under the *evolving* set).

### 36.4 Worked dry-run

`F = { A → BC,  B → C,  A → B,  AB → C,  AC → D }`. Find a canonical cover.

**Step 1 — singleton RHS:**
```text
  A → B,  A → C,  B → C,  A → B (dup),  AB → C,  AC → D
  remove the duplicate A → B  →  { A→B, A→C, B→C, AB→C, AC→D }
```

**Step 2 — remove extraneous LHS attributes** (only FDs with multi-attribute LHS: `AB→C`, `AC→D`):
```text
  AB → C:  test if A extraneous → compute {B}⁺ = {B,C} (via B→C). C ∈ {B}⁺ → A is extraneous.
           AB→C  becomes  B→C  (already present → it collapses to a duplicate / redundancy).
  AC → D:  test if C extraneous → compute {A}⁺ under current set:
              A→B(B), A→C(C), B→C(have), AC→D needs A,C: both now present → D!
              {A}⁺ = {A,B,C,D}  ⇒  D ∈ {A}⁺ ⇒ C is extraneous.
           AC→D  becomes  A→D.
  Working set now:  { A→B, A→C, B→C, A→D }   (AB→C absorbed as redundant)
```

**Step 3 — remove redundant FDs:**
```text
  A→C redundant? remove it, compute {A}⁺ under {A→B, B→C, A→D}:
       A→B(B), B→C(C), A→D(D) → {A,B,C,D} ⊇ {C}  ⇒  A→C IS redundant → remove.
  Set:  { A→B, B→C, A→D }
  A→B redundant? remove, {A}⁺ under {B→C, A→D} = {A,D} ⊉ {B}  ⇒  NOT redundant → keep.
  B→C redundant? remove, {B}⁺ under {A→B, A→D} = {B} ⊉ {C}  ⇒  NOT redundant → keep.
  A→D redundant? remove, {A}⁺ under {A→B, B→C} = {A,B,C} ⊉ {D} ⇒ NOT redundant → keep.
```

**Canonical cover: `Fc = { A → B,  B → C,  A → D }`.**

You can verify equivalence: under `Fc`, `{A}⁺ = {A,B,C,D}` — the same as under the original `F`, so all original FDs are still implied.

---

#### Interview Questions — Canonical Cover

##### EASY — *What are the three minimality conditions of a canonical cover?* (≈2 min)

(1) Every FD's right-hand side is a single attribute; (2) no left-hand side contains an extraneous attribute; (3) no FD is redundant (derivable from the others). All while remaining equivalent to the original set.

##### MEDIUM — *Is the canonical cover unique? Why does that matter for 3NF synthesis?* (≈4 min)

No, it's not unique — the order in which you remove extraneous LHS attributes and redundant FDs can lead to different but equivalent minimal sets. It matters for 3NF synthesis (§39) because that algorithm creates one relation per FD (grouped by LHS) in the cover, so *different* canonical covers can yield *different* (though all valid, lossless, dependency-preserving, 3NF) decompositions. The takeaway: the resulting schema isn't canonical, but every canonical-cover-derived schema satisfies the guarantees; you just shouldn't expect *the* answer, only *a* correct answer.

##### HARD — *Why must you re-compute closures "under the current (evolving) set" during minimization, not the original set?* (≈6 min)

Because each removal *changes what is derivable*, and using the original set would give wrong verdicts in both directions. When removing redundant FDs, you must test redundancy against the set *minus the FD under test* — if you tested against the original (which still contains that FD), the attribute would trivially be in the closure and you'd never remove anything. Conversely, the order of removals interacts: removing one FD can make a *second* FD non-redundant that *looked* redundant earlier (it was only derivable *through* the now-removed FD), so you can over-delete if you batch decisions using stale closures. The correct procedure tests one change at a time against the current working set and commits before evaluating the next — a greedy fixpoint. The subtle consequence is exactly why the cover is non-unique: different commit orders explore different valid endpoints. The depth signal is understanding that minimization is a *sequential* process over a mutating set, and that "extraneous/redundant" is always relative to *what currently remains*, never to the original `F`. A classic mistake — checking all FDs for redundancy simultaneously against `F` — can produce a *non-equivalent* set by removing two FDs that were each only redundant in the *presence* of the other.

---

## 37. Decomposition: Lossless Join & Dependency Preservation

When we split a relation `R` into `R1, R2, …` to remove anomalies, we must guarantee two things or the cure is worse than the disease.

### 37.1 Lossless-join (non-additive) decomposition — the non-negotiable property

A decomposition of `R` into `R1, …, Rn` is **lossless** if joining the pieces back reconstructs **exactly** `R` — no more, no fewer tuples:

```text
   R1 ⋈ R2 ⋈ … ⋈ Rn  =  R     (for every legal instance)
```

If a decomposition is **lossy**, the natural join produces *spurious* extra tuples — information is *gained* (which is paradoxically *worse*: you can no longer tell true facts from fabricated ones). The name "lossless" is about losing the ability to reconstruct, not about losing rows.

#### A concrete lossy decomposition (so you feel the danger)

```text
   R(name, street, city)              decompose badly into:
   ┌───────┬─────────┬───────┐        R1(name, city)        R2(street, city)
   │ name  │ street  │ city  │        ┌───────┬───────┐     ┌─────────┬───────┐
   │ Alice │ Oak St  │ Pune  │        │ Alice │ Pune  │     │ Oak St  │ Pune  │
   │ Bob   │ Elm St  │ Pune  │        │ Bob   │ Pune  │     │ Elm St  │ Pune  │
   └───────┴─────────┴───────┘        └───────┴───────┘     └─────────┴───────┘

   R1 ⋈ R2 (join on city) yields FOUR rows:
     (Alice, Oak St, Pune), (Alice, Elm St, Pune),     ← spurious!
     (Bob,   Oak St, Pune), (Bob,   Elm St, Pune)      ← spurious!
   We can no longer tell which street is Alice's. Information LOST via fabrication.
```
The decomposition is lossy because the common attribute `city` determines neither side's other attributes (`city` is not a key of `R1` or `R2`).

#### The binary lossless-join test (memorize this)

A decomposition of `R` into **two** relations `R1` and `R2` is lossless **if and only if** their common attributes form a key for at least one of them:

```text
   (R1 ∩ R2) → R1     OR     (R1 ∩ R2) → R2      (under F⁺)
```
i.e., the intersection functionally determines all of `R1`, or all of `R2`.

**Worked check.** `R(A,B,C,D)`, `F = {A→B, A→C}`. Decompose into `R1(A,B,C)`, `R2(A,D)`. Common attribute = `{A}`. Is `A → R1` or `A → R2`? `{A}⁺ = {A,B,C}` ⊇ `R1 = {A,B,C}` ✔ — so `A → R1` holds → **lossless**. (Also `A → R2 = {A,D}`? `{A}⁺` lacks `D`, so that branch fails, but one branch suffices.)

#### General (n-way) test — the chase / tableau method (brief)

For more than two relations, use the **chase**: build a matrix with one column per attribute of `R` and one row per `Ri`; put a "distinguished" symbol `aⱼ` in row `i`, column `j` if attribute `j ∈ Ri`, else a distinct `bᵢⱼ`. Repeatedly apply each FD `X→Y`: if two rows agree on `X`, equate their `Y` symbols (prefer the `a` symbol). The decomposition is lossless **iff** some row becomes all `a`'s. (Full worked chase deferred to the algorithms appendix; the binary test covers most exam cases.)

### 37.2 Dependency preservation — the desirable (but sometimes sacrificable) property

A decomposition is **dependency-preserving** if the union of the FDs that can be *checked locally on individual relations* still implies all original FDs:

```text
   (F1 ∪ F2 ∪ … ∪ Fn)⁺  =  F⁺
```
where `Fi` is the projection of `F` onto `Ri`'s attributes. If a decomposition is *not* dependency-preserving, then enforcing some original FD requires **joining tables on every update** to check it — expensive and often impractical — so the constraint effectively cannot be enforced cheaply.

> **The hierarchy of importance.** Lossless join is **mandatory** — a lossy decomposition corrupts data, full stop. Dependency preservation is **strongly desirable** but occasionally impossible to keep alongside BCNF (the famous tension in §38.5). When forced to choose, you keep lossless + as-high-a-normal-form-as-preserves-dependencies (usually 3NF), because you can *always* get lossless + dependency-preserving + 3NF, but *not always* lossless + dependency-preserving + BCNF.

---

#### Interview Questions — Decomposition Properties

##### EASY — *What does "lossless join" mean, and why is a lossy decomposition bad?* (≈3 min)

Lossless means rejoining the decomposed relations reproduces exactly the original relation. A lossy decomposition is bad because the rejoin produces **spurious extra tuples** — fabricated combinations that weren't true — so you can no longer distinguish real data from artifacts of the bad split. You don't lose rows; you lose *trustworthiness*.

##### MEDIUM — *State and apply the binary lossless-join test for `R(A,B,C,D)`, `F={A→B,A→C}`, split into `R1(A,B,C)` and `R2(A,D)`.* (≈4 min)

Test: the decomposition is lossless iff the common attributes determine at least one whole piece, i.e. `(R1∩R2)→R1` or `(R1∩R2)→R2`. Here `R1∩R2={A}`. Compute `{A}⁺={A,B,C}`, which contains all of `R1={A,B,C}`, so `A→R1` holds → **lossless**. (The `A→R2` branch would need `D∈{A}⁺`, which fails, but one satisfied branch is enough.)

##### HARD — *Can a decomposition be lossless but not dependency-preserving? Give the canonical example.* (≈6 min)

Yes — and this is the central tension of normalization. The canonical example is `R(Student, Course, Instructor)` with FDs `{Student, Course} → Instructor` and `Instructor → Course` (each instructor teaches exactly one course). Candidate keys are `{Student, Course}` and `{Student, Instructor}`. The FD `Instructor → Course` violates BCNF (`Instructor` isn't a superkey), so BCNF decomposition splits into `R1(Instructor, Course)` and `R2(Student, Instructor)`. This is **lossless** (common attribute `Instructor` is a key of `R1` since `Instructor→Course`). But it is **not dependency-preserving**: the FD `{Student, Course} → Instructor` references attributes now split across *both* tables (`Student, Instructor` in `R2`, `Course` in `R1`), so it cannot be checked on either table alone — enforcing it requires joining `R1` and `R2` on every insert. So we achieved BCNF and losslessness but lost the ability to *cheaply* enforce a real business rule. The resolution in practice: stay at **3NF** here (the original relation is already 3NF, because `Course` is a prime attribute, so 3NF's "or the RHS is prime" clause forgives `Instructor→Course`), keeping all dependencies checkable, and accept the residual redundancy. The deep lesson: **lossless + dependency-preserving + BCNF is not always simultaneously achievable; lossless + dependency-preserving + 3NF always is** — which is the theoretical reason 3NF, not BCNF, is the practical default target.

---

## 38. Normalization & the Normal Forms (1NF → BCNF)

Now we assemble the pieces. **Normalization** is the process of structuring relations to minimize redundancy and eliminate anomalies, by progressively satisfying stricter *normal forms*, each of which forbids a specific kind of bad dependency.

### 38.1 The ladder at a glance

| Normal form | Forbids | Informal rule |
|-------------|---------|---------------|
| **1NF** | Non-atomic values (multivalued/composite/repeating groups) | "Cells hold single values" |
| **2NF** | Partial dependency (non-prime depends on *part* of a candidate key) | "...depend on the **whole** key" |
| **3NF** | Transitive dependency (non-prime depends on non-prime) | "...and **nothing but** the key" |
| **BCNF** | *Any* non-trivial FD whose LHS isn't a superkey | "Every determinant is a key" |
| **4NF** | Non-trivial **MVD** whose LHS isn't a superkey | (multivalued facts; §40) |
| **5NF** | **Join dependency** not implied by candidate keys | (join facts; §40) |

Each form *implies* the ones above it: BCNF ⊂ 3NF ⊂ 2NF ⊂ 1NF (a BCNF relation is automatically 3NF, etc.). The "depend on the key, the whole key, and nothing but the key" mnemonic maps to 1NF/2NF/3NF respectively.

### 38.2 First Normal Form (1NF) — atomicity

A relation is in **1NF** if every attribute value is **atomic** — no sets, lists, nested relations, or repeating groups. This is essentially Codd's *domain constraint* (Part 1 §16.2).

```text
   NOT 1NF (phone is multivalued):          1NF (atomic; one fact per row):
   ┌──────┬──────────────────┐              ┌──────┬─────────┐
   │ roll │ phones           │              │ roll │ phone   │
   ├──────┼──────────────────┤              ├──────┼─────────┤
   │ 101  │ {9991, 9992}     │   ──split──► │ 101  │ 9991    │
   └──────┴──────────────────┘              │ 101  │ 9992    │
                                            └──────┴─────────┘
```
> **Nuance.** Modern engines support array/JSON columns that *violate* textbook 1NF deliberately for pragmatic reasons (PostgreSQL arrays/JSONB). Purists (C. J. Date) argue these can be acceptable if treated as atomic *values* of a complex domain, not as hidden repeating groups to be searched into. The exam answer is "1NF requires atomic values"; the engineering answer is "it depends on whether you query *inside* the structure."

### 38.3 Second Normal Form (2NF) — no partial dependencies

A relation is in **2NF** if it is 1NF **and** no non-prime attribute is functionally dependent on a *proper subset* of any candidate key (no **partial dependency**). 2NF only bites when there is a **composite** candidate key (with a single-attribute key, no proper subset exists, so 1NF ⇒ 2NF automatically).

**Worked example.** `R(roll, course, name, grade)`, candidate key `{roll, course}`, FDs:
```text
  roll  → name        ← PARTIAL: name depends on roll, only PART of the key  ✗ violates 2NF
  {roll, course} → grade   ← full dependency, fine
```
`name` is non-prime and depends on `roll` (a proper subset of the key). Decompose by pulling out each partial dependency into its own relation keyed on the determinant:
```text
  Student(roll, name)            -- roll → name, now roll is the WHOLE key
  Enrollment(roll, course, grade) -- {roll, course} → grade
  (lossless: common attr roll is a key of Student)
```

### 38.4 Third Normal Form (3NF) — no transitive dependencies

A relation is in **3NF** if it is 2NF **and** no non-prime attribute is transitively dependent on a candidate key — equivalently, for **every** non-trivial FD `X → A`:

```text
   X is a superkey,   OR   A is a prime attribute (part of some candidate key).
```
The "or A is prime" escape hatch is what distinguishes 3NF from BCNF, and it's exactly what lets 3NF always be achieved dependency-preservingly.

**Worked example.** `R(emp_id, dept_id, dept_location)`, candidate key `{emp_id}`, FDs:
```text
  emp_id  → dept_id           (fine: LHS is the key)
  dept_id → dept_location     ← TRANSITIVE: emp_id → dept_id → dept_location,
                                 and dept_id is non-prime, dept_location non-prime  ✗ violates 3NF
```
`dept_location` depends on `emp_id` only *through* `dept_id`. Anomalies: every employee in a department repeats the department's location (update anomaly); a department with no employees can't have its location recorded (insertion anomaly). Decompose:
```text
  Employee(emp_id, dept_id)          -- emp_id → dept_id
  Department(dept_id, dept_location) -- dept_id → dept_location, now dept_id is the key
  (lossless: common attr dept_id is the key of Department; dependency-preserving)
```

### 38.5 Boyce–Codd Normal Form (BCNF) — every determinant is a key

A relation is in **BCNF** if for **every** non-trivial FD `X → A`, **`X` is a superkey** — no exceptions, no "prime attribute" escape hatch. BCNF is strictly stronger than 3NF.

**The canonical 3NF-but-not-BCNF example** (the §37.2 hard answer, now in its home section): `R(Student, Course, Instructor)`:
```text
  FDs:  {Student, Course} → Instructor      (a student in a course has one instructor)
        Instructor → Course                 (each instructor teaches exactly one course)
  Candidate keys: {Student, Course} and {Student, Instructor}
  Prime attributes: Student, Course, Instructor (all appear in some candidate key)

  Is it 3NF?  Check Instructor → Course:  Instructor is not a superkey, BUT Course is PRIME
              → 3NF's escape hatch forgives it → relation IS in 3NF.
  Is it BCNF? Instructor → Course with Instructor not a superkey → ✗ NOT BCNF.
```
BCNF decomposition (on the violating FD `Instructor → Course`, with `Instructor⁺ = {Instructor, Course}`):
```text
  R1 = Instructor⁺                = (Instructor, Course)
  R2 = Instructor ∪ (R − R1)      = (Instructor, Student)
  Lossless ✔ (common attr Instructor is key of R1).
  Dependency-preserving? NO — {Student,Course}→Instructor spans both tables (§37.2).
```
**This is the textbook reason BCNF is not always "better."** Decomposing to BCNF here *loses* the enforceable FD `{Student,Course}→Instructor`. So the standard guidance:

> **Practical target: 3NF.** It eliminates the anomalies that matter most while *guaranteeing* both lossless join and dependency preservation. Push to BCNF only when it doesn't cost dependency preservation (which is most of the time — the conflict requires overlapping candidate keys). When BCNF and dependency preservation conflict, **most practitioners stay at 3NF.**

### 38.6 A full worked normalization (1NF → 3NF)

Start with an un-normalized order table:
```text
  Order(order_id, cust_id, cust_name, {(product, qty, unit_price)})   -- repeating group
```
- **→ 1NF:** flatten the repeating group; key becomes `{order_id, product}`:
  `Order(order_id, cust_id, cust_name, product, qty, unit_price)`
- **→ 2NF:** partial dependencies on the composite key `{order_id, product}`:
  `order_id → cust_id, cust_name` (cust info depends on order only); `product → unit_price` (price depends on product only). Split:
  `Orders(order_id, cust_id, cust_name)`, `Products(product, unit_price)`, `LineItems(order_id, product, qty)`.
- **→ 3NF:** transitive dependency in `Orders`: `order_id → cust_id → cust_name`. Split:
  `Orders(order_id, cust_id)`, `Customers(cust_id, cust_name)`, plus `Products`, `LineItems` from before.

Final 3NF schema: `Customers`, `Orders`, `Products`, `LineItems` — each fact stored once, anomalies gone, all decompositions lossless and dependency-preserving.

---

#### Interview Questions — Normal Forms (1NF–BCNF)

##### EASY — *What does 2NF eliminate, and when is a 1NF relation automatically in 2NF?* (≈3 min)

2NF eliminates *partial dependencies* — a non-prime attribute depending on only part of a composite candidate key. A 1NF relation is automatically in 2NF when its candidate key is a *single attribute* (or, more generally, when every candidate key has no proper subset that determines a non-prime attribute), because then no "part of the key" exists to depend on.

##### MEDIUM — *A relation is in 3NF but not BCNF. What must be true about it?* (≈4 min)

It must contain a non-trivial FD `X → A` where `X` is *not* a superkey but `A` is a *prime* attribute (part of some candidate key) — that's the only situation 3NF permits but BCNF forbids. This requires the relation to have **multiple, overlapping candidate keys** (otherwise the prime-attribute escape hatch can't apply), which is exactly the structure of the `(Student, Course, Instructor)` example. The practical implication: decomposing it to BCNF risks losing dependency preservation, which is why 3NF is often the stopping point.

##### HARD — *Give a complete normalization of `R(A,B,C,D)` with `F = {A→B, B→C, A→D}` to BCNF, checking losslessness at each step.* (≈7 min)

First find the key: `A` is essential (only on LHS); `{A}⁺ = {A,B,C,D} = R`, so `{A}` is the sole candidate key; prime = `{A}`, non-prime = `{B,C,D}`. Now test forms. **2NF:** key is single-attribute → automatically 2NF (no partial dependency possible). **3NF/BCNF:** examine each FD's LHS for superkey-ness. `A→B` and `A→D`: LHS `A` is the key ✔. `B→C`: LHS `B` is *not* a superkey (`{B}⁺={B,C}≠R`), and `C` is non-prime → this **violates both 3NF and BCNF** (it's a transitive dependency `A→B→C`). Decompose on `B→C` (`{B}⁺={B,C}`): `R1=(B,C)`, `R2=(A,B,D)` [= `B ∪ (R−{B,C})` = `B ∪ {A,D}`]. **Losslessness:** common attribute `{B}`; is `B` a key of `R1=(B,C)`? `{B}⁺⊇{B,C}=R1` ✔ → lossless. Now check each piece: `R1(B,C)` with `B→C` — `B` is the key → BCNF ✔. `R2(A,B,D)` with FDs `A→B, A→D` (projected) — key is `{A}` (`{A}⁺={A,B,D}=R2`); both determinants are `A` = key → BCNF ✔. **Final BCNF schema:** `R1(B,C)`, `R2(A,B,D)`, both lossless-joinable back to `R`, and here also dependency-preserving (`A→B`, `A→D` in `R2`; `B→C` in `R1` — all three original FDs checkable locally). The full-marks answer narrates: find key → confirm 2NF → locate the violating FD → decompose using its closure → verify losslessness via the binary test → re-check each fragment until all are BCNF → confirm dependencies survived.

---

## 39. Decomposition Algorithms (BCNF & 3NF)

The normal-form *definitions* tell you whether a schema is good; these *algorithms* mechanically produce a good schema.

### 39.1 BCNF decomposition algorithm

```text
Algorithm BCNF-DECOMPOSE(R, F):
    result ← { R }
    while some relation Ri in result is NOT in BCNF:
        find a non-trivial FD  X → Y  in Ri  where X is not a superkey of Ri
        replace Ri in result with:
            R_a = X⁺   (computed within Ri)
            R_b = X ∪ (Ri − X⁺)
    return result
```
- **Guarantee:** always **lossless** (the split point `X` is, by construction, the common attribute and a key of `R_a`).
- **Caveat:** may **not preserve dependencies** (§38.5). Different choices of violating FD can yield different decompositions.

### 39.2 3NF synthesis algorithm (Bernstein) — the dependency-preserving one

```text
Algorithm 3NF-SYNTHESIS(R, F):
    1. compute Fc  ← a canonical (minimal) cover of F        (§36)
    2. for each FD  X → A  in Fc:
          create a relation schema  (X ∪ A)
       (combine FDs with the SAME left-hand side into one schema:  X → A, X → B  ⇒  (X,A,B))
    3. if NO created schema contains a candidate key of R:
          add one relation that IS a candidate key of R
    4. remove any schema that is a SUBSET of another
    return the schemas
```
- **Guarantees (all three at once):** lossless join, **dependency preservation**, and 3NF. This trifecta is *always* achievable — which is the formal reason 3NF is the practical default (§37.2).

### 39.3 Worked 3NF synthesis

`R(A,B,C,D)`, canonical cover `Fc = { A→B, B→C, A→D }` (from §36.4's result, reused).
```text
  Step 2 — one relation per LHS group:
     LHS A:  A→B, A→D   →  R1(A, B, D)
     LHS B:  B→C        →  R2(B, C)
  Step 3 — does some schema contain a candidate key? Key of R is {A} (since {A}⁺=R).
           R1(A,B,D) contains A ✔ → no extra relation needed.
  Step 4 — no schema is a subset of another.
  Result: R1(A,B,D), R2(B,C)   — 3NF, lossless, dependency-preserving.
```
(Note this matches the BCNF result of §38.6's worked hard question modulo attribute placement — here the schema happens to also be BCNF, because no overlapping-key pathology exists.)

---

#### Interview Questions — Decomposition Algorithms

##### MEDIUM — *Which decomposition algorithm guarantees dependency preservation, and which doesn't?* (≈3 min)

3NF synthesis (Bernstein) guarantees lossless join *and* dependency preservation *and* 3NF, all simultaneously. BCNF decomposition guarantees lossless join and BCNF but **may sacrifice dependency preservation**. This asymmetry is why 3NF synthesis is the go-to when you must keep all constraints locally enforceable.

##### HARD — *Why does 3NF synthesis guarantee dependency preservation "for free," while BCNF decomposition can't?* (≈6 min)

3NF synthesis is *built from the dependencies themselves*: it starts from a canonical cover and creates **one relation per FD** (grouped by left-hand side), so every FD in the cover lands *entirely inside* some relation `(X ∪ A)` and is therefore checkable on that single table — preservation is structural, by construction. BCNF decomposition works *against* dependencies instead: it repeatedly *splits* relations to destroy any FD whose determinant isn't a superkey, and a split can scatter the attributes of *some other* FD across two resulting tables, making that FD un-checkable without a join. The deeper reason the two diverge is the §38.5 theorem: when a relation has **overlapping candidate keys** with a prime attribute on the right of a non-superkey FD, BCNF *requires* removing that FD's structure (because BCNF forbids the non-superkey determinant), but the FD's information can only be preserved by keeping those attributes together — a genuine contradiction. 3NF's *prime-attribute escape hatch* exists precisely to permit keeping such FDs intact, which is why 3NF can always be reached losslessly *and* dependency-preservingly while BCNF sometimes cannot. So the guarantee difference isn't an implementation accident; it reflects a real expressiveness trade-off between "every determinant is a key" (BCNF, sometimes incompatible with preserving all FDs) and "every determinant is a key *or* the dependent is prime" (3NF, always compatible).

---

## 40. Higher Normal Forms: MVDs/4NF, JDs/5NF, DKNF

FDs capture single-valued facts. Some redundancy involves *multivalued* or *join* facts that FDs can't express — hence higher normal forms.

### 40.1 Multivalued Dependencies (MVD) and 4NF

A **multivalued dependency** `X ↠ Y` ("X multidetermines Y") holds when, for each `X` value, the set of associated `Y` values is *independent* of the other attributes `Z = R − X − Y`. Operationally: whenever two tuples share an `X` value, swapping their `Y` values yields tuples that must also be in the relation. MVDs always come in pairs (complementation): `X ↠ Y` iff `X ↠ Z`.

**The redundancy MVDs cause:**
```text
   CourseInfo(course, instructor, textbook)
   -- a course has several instructors AND several textbooks, INDEPENDENTLY
   course ↠ instructor   and   course ↠ textbook

   ┌────────┬────────────┬──────────┐
   │ course │ instructor │ textbook │
   ├────────┼────────────┼──────────┤
   │ DB     │ Smith      │ Korth    │   ┐
   │ DB     │ Smith      │ Date     │   │ every instructor must be paired
   │ DB     │ Jones      │ Korth    │   │ with every textbook → CARTESIAN
   │ DB     │ Jones      │ Date     │   ┘ blow-up of rows (redundancy)
   └────────┴────────────┴──────────┘
```
Two independent facts (who teaches DB; which books DB uses) are forced into a cross-product, exploding rows. **No FD is violated** (there's no single-valued determinant misbehaving), so 3NF/BCNF *can't see this problem* — we need a new form.

A relation is in **4NF** if it is BCNF and for every non-trivial MVD `X ↠ Y`, `X` is a superkey. The fix — **4NF decomposition** — splits the independent multivalued facts apart:
```text
   Teaches(course, instructor)      -- course ↠ instructor
   Uses(course, textbook)           -- course ↠ textbook
   (lossless; the cross-product is reconstructed by the join only when needed)
```

### 40.2 Join Dependencies (JD) and 5NF (Project-Join Normal Form)

A **join dependency** `*(R1, …, Rn)` holds on `R` if `R` is the lossless join of those projections — a generalization of MVD to *n*-way splits. A relation is in **5NF (PJNF)** if every non-trivial join dependency in it is *implied by its candidate keys* — equivalently, it cannot be losslessly decomposed into *smaller* relations except via its keys.

The hallmark of a genuine 5NF case: a relation that is **not** losslessly decomposable into *two* pieces, but **is** into *three*. The classic (Suppliers–Parts–Projects):
```text
   SPJ(supplier, part, project)
   business rule: IF a supplier supplies a part, AND that part is used in a project,
                  AND the supplier supplies to that project,
                  THEN the supplier supplies that part to that project.
   This cyclic rule is a 3-way join dependency *(SP, PJ, JS) that no SINGLE FD or
   binary split captures; the lossless reconstruction needs all three projections.
```
Decompose into `SP(supplier, part)`, `PJ(part, project)`, `JS(project, supplier)`.

> **Honest practitioner note.** 5NF and join dependencies are *real* but **rare in practice and hard to detect** (there's no simple "look at the FDs" test; the JD is an explicit semantic constraint). Most real schemas stop at 3NF/BCNF, occasionally 4NF when independent multivalued facts appear. Knowing 5NF *exists* and *why* (cyclic join constraints) is usually enough for interviews; being asked to *decompose to 5NF* is uncommon outside academic exams.

### 40.3 Domain-Key Normal Form (DKNF) — the theoretical ceiling

**DKNF (Fagin, 1981):** a relation is in DKNF if **every** constraint on it is a logical consequence of its *domain constraints* and *key constraints* alone. A DKNF relation is provably free of *all* insertion/deletion anomalies. It's the theoretical ideal — but there's no general algorithm to achieve it, and not every relation can be put in DKNF, so it remains a conceptual north star rather than a practical procedure.

---

#### Interview Questions — Higher Normal Forms

##### EASY — *What kind of dependency does 4NF address that BCNF can't?* (≈2 min)

Multivalued dependencies — independent multivalued facts about the same key forced into one relation, causing a Cartesian-product blow-up of rows. BCNF only reasons about functional (single-valued) dependencies, so it's blind to this redundancy; 4NF requires every non-trivial MVD's determinant to be a superkey.

##### MEDIUM — *Why does the `(course, instructor, textbook)` table cause redundancy even though it's in BCNF?* (≈4 min)

Because the redundancy comes from *two independent multivalued relationships* sharing a key (`course ↠ instructor` and `course ↠ textbook`), not from any functional dependency. There's no single-valued determinant violating BCNF — `{course, instructor, textbook}` is the only key and every FD is trivial — so BCNF is satisfied. Yet storing both facts together forces every instructor to be paired with every textbook (a cross-product), so adding one textbook means inserting a row for *each* instructor. The cure is 4NF: split into `(course, instructor)` and `(course, textbook)`, storing each independent fact once and reconstructing the cross-product by join only when actually needed.

##### HARD — *Construct a relation that is in 4NF but not 5NF, and explain what makes it irreducible to two relations.* (≈7 min)

Use the Suppliers–Parts–Projects relation `SPJ(supplier, part, project)` governed by the *cyclic* business rule: if supplier `s` supplies part `p`, part `p` is used in project `j`, and supplier `s` supplies *to* project `j`, then `s` supplies `p` for `j`. This rule is a genuine **3-way join dependency** `*(SP, PJ, JS)` — the relation equals the join of its three binary projections — but it is **not** implied by any candidate key (the only key is the full `{supplier, part, project}`), so the relation is *not* in 5NF. It *is* in 4NF (and BCNF), because there's no non-trivial FD or MVD with a non-superkey determinant — the constraint is intrinsically three-way and invisible to FD/MVD analysis. What makes it irreducible to *two* relations: any single binary split (say `SP` and `(P,J)` joined) is **lossy** — it produces spurious supplier-part-project triples that the cyclic rule doesn't actually license, because each binary projection alone loses the three-way correlation; only joining *all three* binary projections reconstructs exactly the legal tuples. So you can decompose to three relations losslessly but to no fewer — the defining signature of a true 5NF case. The depth being tested: recognizing that (1) the constraint is a join dependency, not an FD or MVD; (2) 5NF is about join dependencies being key-implied; and (3) the practical caveat that such cyclic constraints are rare and have no syntactic FD-style detection test, which is why 5NF is mostly of theoretical interest.

---

## 41. Normalization vs Denormalization

Normalization optimizes for *write correctness and storage efficiency* (each fact once). But reads then require *joins* to reassemble facts, and joins cost time. **Denormalization** deliberately reintroduces controlled redundancy to speed reads — accepting the anomaly risk in exchange for performance.

### 41.1 The comparison

| | Normalization | Denormalization |
|---|---------------|-----------------|
| Goal | Eliminate redundancy & anomalies | Speed up reads, avoid expensive joins |
| Storage | Less (each fact once) | More (duplicated facts) |
| Write performance | Faster, simpler, consistent | Slower/riskier (update many copies) |
| Read performance | Slower (joins to reassemble) | Faster (data pre-joined) |
| Anomaly risk | Low (the whole point) | High — must be managed by app/triggers |
| Typical fit | OLTP, transactional systems (Part 8) | OLAP, reporting, read-heavy caches, data warehouses |

### 41.2 When denormalization is the right call

- **Read-dominated, write-rare** workloads (analytics dashboards, reporting tables, star schemas in data warehouses — Part 8).
- **Hot joins** that are provably the bottleneck and can't be fixed by indexing.
- **Precomputed aggregates** (a `total_orders` column updated by trigger) when recomputing on every read is too costly.
- **Distributed systems** where cross-node joins are prohibitively expensive, so data is duplicated per node (Part 8's denormalized NoSQL document/column models are *deliberately* un-normalized for exactly this reason).

> **The disciplined stance.** *Normalize until it hurts, then denormalize until it works.* Start normalized (correctness by default), measure, and denormalize *specific* hotspots with eyes open — always documenting which redundancy you introduced and *how* its consistency is maintained (triggers, application logic, periodic rebuilds). Denormalizing prematurely re-imports the §1.2 update-anomaly disease the entire field was built to cure.

---

#### Interview Questions — Normalization vs Denormalization

##### EASY — *Why does normalization sometimes hurt read performance?* (≈2 min)

Because normalization splits related facts across multiple tables to avoid redundancy, so reassembling a complete picture for a query requires **joins**, which cost CPU and I/O. A single denormalized table answers the same query with no join — faster to read, at the cost of duplicated data and update complexity.

##### HARD — *Your normalized OLTP schema is fine for writes but a reporting query joins six tables and times out. Walk through your options before denormalizing.* (≈6–8 min)

Denormalization is the *last* resort, not the first — so the disciplined sequence is: (1) **Read the execution plan** (`EXPLAIN ANALYZE`) — is the slowness from missing indexes, a bad join order, or stale statistics? Often the "six-table join" is fine once the right indexes exist and the optimizer has fresh stats (Part 2 §7, Part 6). (2) **Index for the join and filter columns**, including covering indexes so the query is satisfied from the index without table lookups. (3) **Consider a materialized view** (Part 7) — it pre-computes and stores the join result, refreshed on a schedule or incrementally, giving denormalized read speed *while keeping the base tables normalized and authoritative* — this is usually the best of both worlds for reporting. (4) **Separate the workloads:** route reporting to a **read replica** (Part 8) or a dedicated **OLAP/data-warehouse** store (Part 8) shaped for analytics (star schema, columnar storage), so the OLTP schema stays clean and the analytics layer is denormalized *by design*. (5) **Only then**, if a specific hot path still can't meet latency, **denormalize that path deliberately** — e.g., add a redundant column or a summary table — and pair it with a *maintenance mechanism* (trigger, scheduled rebuild, or application write-through) plus documentation of the invariant. The depth signal is treating denormalization as a *managed trade-off* applied surgically after exhausting indexing, materialized views, and workload separation — and recognizing that materialized views and OLAP replicas often *are* "denormalization done safely," isolating the redundancy from the system of record. The anti-pattern the interviewer is screening for: reaching for "just duplicate the columns" before looking at the plan.

---

## Further Reading (Part 3)

**Foundational papers**
- E. F. Codd, "Further Normalization of the Data Base Relational Model" (1972) — introduces 2NF/3NF.
- W. W. Armstrong, "Dependency Structures of Data Base Relationships" (1974) — the axioms.
- R. Fagin, "Multivalued Dependencies and a New Normal Form for Relational Databases" (1977, 4NF) and "A Normal Form for Relational Databases That Is Based on Domains and Keys" (1981, DKNF).
- P. A. Bernstein, "Synthesizing Third Normal Form Relations from Functional Dependencies" (1976) — the 3NF synthesis algorithm.

**Textbooks**
- Silberschatz, Korth & Sudarshan, *Database System Concepts*, the chapter on "Relational Database Design" — closure, canonical cover, decomposition algorithms, all with the same notation used here.
- Elmasri & Navathe, *Fundamentals of Database Systems* — exceptionally clear on the anomaly→normal-form motivation and MVD/4NF.
- C. J. Date, *Database Design and Relational Theory: Normal Forms and All That Jazz* — the deepest (and most opinionated) treatment of BCNF/5NF and why "normalization is just common sense formalized."

**Courses**
- Stanford / Jennifer Widom's "Relational Design Theory" unit is the single best lecture series on this exact material (FDs, closure, BCNF/3NF decomposition).
- CMU 15-445 covers the practical side (when normalization meets storage and indexing).

---

### Key Takeaways from Part 3

1. **FDs are business rules, read from the domain, never inferred from an instance** — an instance can only *refute* a claimed FD (§32).
2. **Attribute closure `X⁺` is the universal tool** — it tests FD implication, finds keys, checks lossless join, and detects redundancy, all without ever building the exponential `F⁺` (§34).
3. **A candidate key is a minimal superkey; the partition method (essential / excluded / optional attributes) prunes the search** (§35).
4. **Canonical cover = singleton RHS + no extraneous LHS + no redundant FD, computed against the *evolving* set; it's not unique** (§36).
5. **Lossless join is mandatory** (a lossy split fabricates spurious tuples); **dependency preservation is desirable** (else FDs need joins to enforce) (§37).
6. **The normal-form ladder forbids successively worse dependencies:** 1NF (atomicity) → 2NF (no partial) → 3NF (no transitive) → BCNF (every determinant a key). Mnemonic: *the key, the whole key, and nothing but the key* (§38).
7. **3NF is the practical target** because lossless + dependency-preserving + 3NF is *always* achievable, while BCNF sometimes forces giving up dependency preservation (the `(Student,Course,Instructor)` case) (§37–39).
8. **4NF (MVDs) and 5NF (join dependencies)** handle multivalued and cyclic-join redundancy that FDs can't see — real but rare; DKNF is the unreachable theoretical ideal (§40).
9. **Denormalization is a managed trade-off applied *after* indexing/materialized-views/workload-separation fail** — controlled redundancy for read speed, with an explicit consistency-maintenance plan (§41).

---

> **End of Part 3.** Part 4 (Transactions & Concurrency — the transaction concept and ACID, transaction states, schedules, conflict & view serializability with precedence-graph dry-runs, recoverability and cascadelessness, lock-based protocols, two-phase locking and its variants, timestamp ordering, the validation/optimistic protocol, and deadlock handling) continues the numbering from §41. It re-grounds the isolation-level preview from Part 2 §28.2 in actual mechanisms. Say the word and I'll build it at this depth — it's heavy on schedule dry-runs and precedence graphs, so expect many worked ASCII diagrams.
