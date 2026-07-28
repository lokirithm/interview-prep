> **[◀ Index](00-index.md)** · Module **II of X** · **Prev:** [Module I](module-1-foundations-and-data-representation.md) · **Next:** [Module III](module-3-basic-computer-organization-and-control.md)

---

# MODULE II — DIGITAL LOGIC → RTL → MICRO-OPERATIONS

> **Where we are.** Module I ended with *bits and what they mean* (data representation). Module II is about *bits that do work* — the gates that compute, the flip-flops that remember, and the notation (RTL) and primitive operations (micro-operations) that let us describe a CPU's internal choreography precisely. This is the bridge from "what a number is" to "how a machine manipulates numbers cycle by cycle." Everything in Modules III–VII (control units, ISA execution, pipelines) is written in the vocabulary built here.

---

## 11. Boolean Algebra

### Concept Overview

#### Definition

**Boolean algebra** is the algebra of two values — call them {0, 1} or {false, true} — with three operations: **AND** (·, logical product), **OR** (+, logical sum), and **NOT** (′ or overbar, complement). It is the mathematical foundation on which *all* digital logic rests: every combinational circuit is a Boolean function, and minimizing that function minimizes gates, delay, and power.

#### History — the two-step that created the digital age

This is one of the great "theory meets engineering" stories, and it's interview-worthy:

1. **George Boole**, an English mathematician, published *An Investigation of the Laws of Thought* in **1854**, formalizing logic as algebra. For ~80 years it was pure mathematics with no machine in sight.
2. **Claude Shannon**, in his **1937 MIT master's thesis** *"A Symbolic Analysis of Relay and Switching Circuits,"* showed that Boole's algebra exactly describes networks of electrical switches: a switch is a Boolean variable, series = AND, parallel = OR. This thesis — often called **the most important master's thesis of the 20th century** — is the moment logic became hardware. Every gate you'll ever design is Shannon's insight cashed out.

> *"It just happened that no one else was familiar with both fields at the same time."* — Claude Shannon, on why the relay–Boolean connection went unnoticed for decades. The lesson for engineers: the biggest wins live at the seams between fields.

#### The axioms and the essential theorems (the toolkit you must own)

Boolean algebra is defined by **Huntington's postulates** (closure, identity, commutativity, distributivity, complement). From them flow the theorems you'll use constantly:

| Law | AND form | OR form |
|---|---|---|
| Identity | A · 1 = A | A + 0 = A |
| Null / Dominance | A · 0 = 0 | A + 1 = 1 |
| Idempotent | A · A = A | A + A = A |
| Complement | A · A′ = 0 | A + A′ = 1 |
| Involution | (A′)′ = A | — |
| Commutative | A · B = B · A | A + B = B + A |
| Associative | A·(B·C) = (A·B)·C | A+(B+C) = (A+B)+C |
| Distributive | A·(B+C)=A·B+A·C | A+(B·C)=(A+B)·(A+C) |
| Absorption | A·(A+B)=A | A+(A·B)=A |
| **De Morgan** | (A·B)′ = A′ + B′ | (A+B)′ = A′ · B′ |
| Consensus | A·B + A′·C + B·C = A·B + A′·C | (dual exists) |

> **De Morgan's theorems are the most-used in practice.** They are *why* NAND and NOR are universal (Topic 12) and *how* you push bubbles around a schematic. Memorize them as: **"break the bar, change the sign"** — complement the whole, and AND↔OR flips while each variable complements.

#### Duality — a two-for-one principle

Every Boolean identity has a **dual**, obtained by swapping AND↔OR and 0↔1. The two columns of the table above are duals of each other. This halves what you must memorize and underlies the symmetry between **SOP** and **POS** forms below.

#### Canonical forms — minterms and maxterms

Any Boolean function can be written canonically two ways:

- **Sum of Products (SOP) / minterms (Σm):** OR of AND-terms, one per row where output = 1. A **minterm** is a product where every variable appears (true or complemented). Example for f(A,B): `f = A′B + AB′` = Σm(1,2) = XOR.
- **Product of Sums (POS) / maxterms (ΠM):** AND of OR-terms, one per row where output = 0.

SOP maps directly to a **two-level AND-OR (or NAND-NAND) circuit**; POS maps to **OR-AND (or NOR-NOR)**. This is why two-level logic is the canonical hardware target.

#### Simplification — algebra vs Karnaugh maps

Fewer literals → fewer/smaller gates → less delay, area, power. Two routes:

1. **Algebraic** — apply the laws (especially absorption, consensus, De Morgan). Powerful but error-prone and unguided.
2. **Karnaugh map (K-map)** — a 2D truth table arranged in **Gray code order** (adjacent cells differ by one bit) so that adjacent 1s can be **grouped** into power-of-two rectangles; each group eliminates the variable that changes within it. K-maps are the standard hand method for up to ~4–6 variables.

**Worked K-map — simplify f(A,B,C) = Σm(1,3,5,7):**
```
        BC=00  BC=01  BC=11  BC=10
A=0       0      1      1      0
A=1       0      1      1      0
```
All the 1s sit in the two BC=01 and BC=11 columns → one group of four where **C=1** regardless of A,B. So **f = C**. (Indeed, m1,3,5,7 are exactly the odd minterms = C=1.) Algebra would take several steps; the K-map makes it visual.

> Beyond hand methods, the **Quine–McCluskey** algorithm minimizes any function deterministically (good for software/automation), and real tools use **Espresso** heuristics and BDDs for large functions. K-maps are for humans and exams; algorithms are for chips.

#### Real-world analogy

A **light controlled by two switches at the top and bottom of a stairway** (a real wiring problem) is the function XOR: the light is on when the switches *disagree*. Writing its truth table and minimizing it is doing Boolean algebra with your house wiring — exactly Shannon's 1937 point.

#### Trade-offs / why it matters

Minimization is a genuine engineering lever, but **minimum literal count ≠ minimum delay or area** in real CMOS (gate sharing, fan-in limits, and technology mapping complicate it). Two-level minimization can also blow up gate fan-in. So Boolean minimization is necessary foundation, but real synthesis tools optimize a richer cost model.

#### Applications

Every combinational block (Topic 13), control-signal generation in hardwired control units (Module III), address decoders, and the logic-minimization stage of every chip's synthesis flow.

---

### Interview Questions — Topic 11

#### EASY

##### Q11.1 — State both De Morgan's theorems.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** (A·B)′ = A′ + B′ and (A+B)′ = A′·B′. Verbally: the complement of a product is the sum of complements, and vice versa.

##### Q11.2 — Who connected Boolean algebra to switching circuits, and when?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Claude Shannon**, in his **1937 MIT master's thesis** — showing series switches = AND, parallel switches = OR, making Boole's 1854 algebra the language of digital hardware.

#### MEDIUM

##### Q11.3 — Simplify F = A·B + A·B′ + A′·B using algebra, and verify with a K-map.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Algebra: A·B + A·B′ = A·(B + B′) = A·1 = A. So F = A + A′·B. By absorption variant (A + A′B = A + B), **F = A + B** (OR). K-map: minterms are AB(11), AB′(10), A′B(01) → three 1s, only A′B′(00) is 0 → that's the OR function. ✓

##### Q11.4 — Why is two-level (AND-OR) logic the canonical target, and what's its cost?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Any function has a **sum-of-products** form mapping to one level of AND gates feeding one OR gate — **minimum logic depth = minimum propagation delay** (two gate delays, ignoring fan-in). The cost is **wide fan-in** (an AND/OR with many inputs is slow or must be decomposed) and potentially many product terms (exponential in the worst case). Real designs trade depth for fan-in by going multi-level.

#### HARD

##### Q11.5 — Explain the consensus theorem and why the consensus term matters for hazard-free design.
- **Difficulty:** Hard · **Time:** ~3–4 min
- **Answer:** Consensus: `A·B + A′·C + B·C = A·B + A′·C` — the term **B·C is logically redundant** (covered by the other two). You can *remove* it without changing the function. **But** in real circuits with nonzero gate delays, removing it can introduce a **static-1 hazard**: as A switches, there's a brief window where both A·B and A′·C are momentarily 0 and the output glitches to 0 even though it should stay 1. **Keeping the redundant consensus term B·C bridges that gap** — it holds the output at 1 during the transition. So minimum-literal logic and **glitch-free logic** can conflict; for asynchronous or clock-gating logic you sometimes *add back* redundancy on purpose. This is a beautiful case where "optimal" depends on whether you care about steady-state correctness or transient behavior.
- **Common mistake:** Treating logical equivalence as physical equivalence. Two circuits with identical truth tables can differ in glitches and timing.
- **Related:** Combinational hazards (Topic 13), timing/clocking (Topic 14).

##### Further Reading — Topic 11
- Shannon, "A Symbolic Analysis of Relay and Switching Circuits" (1937).
- Mano & Ciletti, *Digital Design*, Ch. 2–3 (Boolean algebra, K-maps).
- Boole, *An Investigation of the Laws of Thought* (1854).

---

## 12. Logic Gates

### Concept Overview

#### Definition

A **logic gate** is a physical device (today, a small network of transistors) implementing a Boolean function of one or more inputs. Gates are the *atoms* of digital hardware — the place where Boolean algebra becomes voltage.

#### The seven gates and their truth tables

```
NOT (inverter)      AND               OR
 A | Y               A B | Y           A B | Y
 0 | 1               0 0 | 0           0 0 | 0
 1 | 0               0 1 | 0           0 1 | 1
                     1 0 | 0           1 0 | 1
                     1 1 | 1           1 1 | 1

NAND = NOT(AND)     NOR = NOT(OR)      XOR (≠)          XNOR (=)
 A B | Y             A B | Y           A B | Y           A B | Y
 0 0 | 1             0 0 | 1           0 0 | 0           0 0 | 1
 0 1 | 1             0 1 | 0           0 1 | 1           0 1 | 0
 1 0 | 1             1 0 | 0           1 0 | 1           1 0 | 0
 1 1 | 0             1 1 | 0           1 1 | 0           1 1 | 1
```

- **XOR = "different"** (1 when inputs differ) → the heart of adders and parity/comparison.
- **XNOR = "same"** → equality detection.

#### Universality — the single most important gate fact

**NAND and NOR are each *functionally complete*: any Boolean function can be built from NAND gates alone (or NOR gates alone).** Proof sketch for NAND:
- NOT: tie both NAND inputs together → `(A·A)′ = A′`.
- AND: NAND then invert → `((A·B)′)′ = A·B`.
- OR: invert both inputs then NAND → `(A′·B′)′ = A + B` (De Morgan!).

Since {AND, OR, NOT} is complete and all three are expressible in NAND, NAND is complete. **Why this matters industrially:** fabricating one gate type simplifies the process; NAND is also the fastest/smallest gate in CMOS, so chips are heavily NAND/NOR-biased. This is De Morgan's theorem paying rent in silicon.

#### How a gate is actually built — CMOS in one breath

Modern gates are **CMOS** (Complementary MOS): a **pull-up network of PMOS** transistors (conducts to connect output to Vdd=1) and a **pull-down network of NMOS** (conducts to connect output to GND=0), wired as logical complements so that *exactly one network conducts* for any input. A CMOS inverter is one PMOS + one NMOS. Key properties: **near-zero static power** (no DC path in steady state — power is mostly dynamic, spent charging/discharging capacitance during switching), which is *why* CMOS won and why **switching activity = power** (the basis of clock gating and the power wall from Module I).

> A NAND in CMOS uses **2 PMOS in parallel + 2 NMOS in series** (4 transistors); AND needs NAND + inverter (6 transistors) — concrete reason NAND is "cheaper" than AND.

#### Real-world physical parameters (where theory meets reality)

- **Propagation delay (t_pd):** time from input change to output settling. Sets the clock period (Topic 14).
- **Fan-in:** number of inputs; high fan-in slows a gate (series transistors).
- **Fan-out:** number of gate inputs a single output can drive before degrading; exceeding it needs buffering.
- **Noise margin:** voltage slack between "definitely 0" and "definitely 1," giving the noise immunity that made binary win (Topic 5).

#### Real-world analogy

Plumbing valves. A **series** of two valves (both must be open for water to flow) is **AND**; **parallel** valves (either open suffices) is **OR**. A valve that's "open when the signal is off" is a **NOT**. Shannon's switches, literally.

#### Trade-offs / failure modes

- **Delay vs fan-in:** wide gates are slow; you decompose into trees (e.g., a wide OR as a tree of 2-input ORs), trading depth for fan-in.
- **Power vs speed:** faster switching (higher frequency, bigger transistors) burns more dynamic power — the eternal triangle.
- **Glitches/hazards** from unequal path delays (Topic 11's consensus).

#### Applications

Literally all digital hardware. Standard-cell libraries (the LEGO bricks synthesis tools assemble) are catalogs of gates with characterized delay/area/power, and the synthesizer's job is to map your Boolean logic onto them ("technology mapping").

---

### Interview Questions — Topic 12

#### EASY

##### Q12.1 — Build a NOT, AND, and OR using only NAND gates.
- **Difficulty:** Easy · **Time:** ~2 min
- **Answer:** NOT(A) = NAND(A,A). AND(A,B) = NOT(NAND(A,B)) = NAND(NAND(A,B), NAND(A,B)). OR(A,B) = NAND(NOT A, NOT B) = NAND(NAND(A,A), NAND(B,B)). (Direct application of De Morgan.)

##### Q12.2 — What does XOR output, in words?
- **Difficulty:** Easy · **Time:** ~20 sec
- **Answer:** 1 when its inputs **differ**, 0 when they're the same. (Hence "inequality" detector; also single-bit add-without-carry.)

#### MEDIUM

##### Q12.3 — Why are chips built predominantly from NAND/NOR rather than AND/OR?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Two reasons. (1) **Functional completeness:** NAND (or NOR) alone implements everything, simplifying the cell library and fabrication. (2) **CMOS efficiency:** in CMOS, NAND/NOR are the *natural, smallest, fastest* gates (a NAND is 4 transistors; AND requires that NAND plus an inverter = 6). Building AND/OR means building NAND/NOR and then *un-inverting*, so designers keep the inversions and rebalance with De Morgan instead.

##### Q12.4 — Why does CMOS dissipate almost no static power, and what's the consequence for chip design?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** In steady state, a CMOS gate has **no continuous conducting path from Vdd to GND** — either the pull-up or pull-down network is off — so negligible DC current flows. Power is overwhelmingly **dynamic**: P ≈ α·C·V²·f (switching activity × capacitance × voltage² × frequency). **Consequence:** power scales with *activity* and *frequency*, motivating **clock gating** (stop the clock to idle blocks → α↓), **voltage scaling** (V² dominates), and **DVFS**. It's also why the **power wall** (Module I) appeared when voltage scaling stalled (Dennard) — you couldn't keep raising f without P exploding. (Leakage current later made *static* power non-negligible too, complicating the picture.)

#### HARD

##### Q12.5 — You need a wide 8-input AND. Discuss implementing it as one gate vs a tree, with the delay/fan-in trade-off.
- **Difficulty:** Hard · **Time:** ~3–4 min
- **Answer:** A single 8-input AND has **8 series NMOS** transistors (in the NAND core), which **degrades drive strength and increases delay** roughly with the number of series devices, and stresses noise margins — high fan-in is electrically slow. Alternative: a **balanced tree** of 2-input ANDs, depth ⌈log₂8⌉ = 3 levels. The tree has more gates (more area/power) but each gate is fast (low fan-in), and total delay ≈ 3 fast-gate delays, often **less than one giant 8-input gate's delay**. Trade-off: **fan-in (area, single-gate slowness) vs depth (number of gate delays)**. Synthesis tools choose automatically based on the technology library's characterized delays; for timing-critical paths they favor balanced trees, for area-critical non-critical paths they may tolerate wider gates. This is the gate-level instance of the universal time↔area trade-off.
- **Related:** Carry-lookahead vs ripple (Topic 13) is exactly this trade-off applied to carry logic.

##### Further Reading — Topic 12
- Weste & Harris, *CMOS VLSI Design* (CMOS gate construction, delay, power).
- Mano & Ciletti, *Digital Design*, Ch. 2.

---

## 13. Combinational Circuits

### Concept Overview

#### Definition

A **combinational circuit** has outputs that depend **only on the present inputs** — no memory, no feedback, no clock. Mathematically, output = f(inputs), a pure Boolean function. (Contrast Topic 14's sequential circuits, where output also depends on stored *state*.)

#### The standard building blocks (the combinational "vocabulary")

| Block | Function | Typical use |
|---|---|---|
| **Half adder** | adds 2 bits → sum, carry | LSB of an adder |
| **Full adder** | adds 3 bits (a, b, carry-in) → sum, carry-out | adder stages |
| **Ripple-carry adder** | chains full adders | simple n-bit add |
| **Carry-lookahead adder (CLA)** | parallel carry computation | fast add |
| **Multiplexer (MUX)** | selects 1 of 2ⁿ inputs via n select lines | datapath routing, function selection |
| **Demultiplexer / Decoder** | routes/activates 1 of 2ⁿ outputs | address decoding, instruction decode |
| **Encoder / Priority encoder** | 2ⁿ inputs → n-bit code | interrupt arbitration |
| **Comparator** | A<B, A=B, A>B | branches, sorting |
| **ALU** | selectable arithmetic/logic on operands | the CPU's compute core |

#### The full adder — the atom of arithmetic

```
Inputs: A, B, Cin     Outputs: Sum, Cout
Sum  = A ⊕ B ⊕ Cin
Cout = A·B + Cin·(A ⊕ B)      (carry if both inputs 1, OR a propagated carry)

       A ──┐
           ├─XOR─┐
       B ──┘     ├─XOR── Sum
      Cin ───────┘
       (carry logic in parallel) ── Cout
```

#### Worked build — the Carry-Lookahead Adder (deferred from Topic 6)

Ripple-carry's flaw: carry C_{i+1} waits for C_i, so delay ∝ n (Topic 6). **CLA** kills the dependency by precomputing, per bit:

- **Generate** `Gᵢ = Aᵢ · Bᵢ` — bit i makes a carry no matter what comes in.
- **Propagate** `Pᵢ = Aᵢ ⊕ Bᵢ` — bit i passes an incoming carry along.

Then the carry recurrence `C_{i+1} = Gᵢ + Pᵢ·Cᵢ` **expands into a flat function of only the inputs and C₀**:

```
C1 = G0 + P0·C0
C2 = G1 + P1·G0 + P1·P0·C0
C3 = G2 + P2·G1 + P2·P1·G0 + P2·P1·P0·C0
C4 = G3 + P3·G2 + P3·P2·G1 + P3·P2·P1·G0 + P3·P2·P1·P0·C0
```

**The payoff:** all Gᵢ, Pᵢ are computed in **1 gate delay** (from inputs), then *every* carry is a single **AND-OR (2 gate delays)** in parallel — so a CLA adds in **~3 gate delays regardless of width**, vs ripple's ~2n. Cost: the carry equations grow (fan-in and gate count balloon with width), so real adders use **hierarchical/block CLA** (lookahead within 4-bit blocks, lookahead between blocks) to balance the time↔area trade-off — the same tree idea as Q12.5.

```
Ripple delay:  C0 → C1 → C2 → ... → Cn   (serial, O(n))
CLA delay:     C0 ─┬─► C1
                   ├─► C2   (all parallel, O(1)~O(log n))
                   ├─► C3
                   └─► C4
```

#### Multiplexer — the universal selector (and a hidden truth)

An n-select MUX outputs one of 2ⁿ data inputs. Profound fact: **a 2ⁿ-to-1 MUX can implement *any* n-variable Boolean function** by wiring the truth-table values to the data inputs and the variables to the selects. So a MUX is a tiny lookup table — which is *exactly* how **FPGA logic cells** work (they're small LUTs ≈ MUX trees). The MUX is also the workhorse of CPU datapaths: every "choose operand A or the forwarded value" in a pipeline (Module VII) is a MUX.

#### Decoder — turning a code into an action

An n-to-2ⁿ decoder activates exactly the one output line matching its input code. This is **address decoding** (selecting which memory chip/row responds — Module VI) and **instruction decoding** (lighting up control signals from an opcode — Module III).

#### Hazards (the dark side of combinational logic)

Because real gates have delay, a combinational output can **glitch** transiently even when its final value is correct:
- **Static hazard:** output should stay constant but blips (the consensus-term fix, Topic 11).
- **Dynamic hazard:** output should change once but bounces multiple times.
Hazards are harmless if you only sample the output *after it settles* (which clocked/synchronous design guarantees — Topic 14), but dangerous for asynchronous logic. This is a core reason the industry standardized on **synchronous design**.

#### Real-world analogy

A combinational circuit is a **vending machine with no memory of past purchases**: press a code, get the corresponding item, every time, determined solely by the current button presses. A MUX is the selector dial; a decoder is the mechanism that drops *exactly* the chosen item.

#### Trade-offs / applications

The recurring theme is **depth (delay) vs width (fan-in/area)**, seen in ripple-vs-CLA and single-gate-vs-tree. Combinational blocks compose into the **datapath** (Module I): ALUs, address calculators, sign-extenders, and the muxes that steer data — all stateless, all between the registers that *do* hold state (Topic 14).

---

### Interview Questions — Topic 13

#### EASY

##### Q13.1 — Define combinational vs sequential in one line each.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** Combinational: output depends only on **current inputs** (no memory). Sequential: output depends on current inputs **and stored state** (has memory/feedback, usually clocked).

##### Q13.2 — Give the full-adder Sum and Cout equations.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Sum = A ⊕ B ⊕ Cin; Cout = A·B + Cin·(A ⊕ B). (Carry if both operand bits are 1, or if there's an incoming carry and the operand bits differ.)

#### MEDIUM

##### Q13.3 — How can a single 4-to-1 MUX implement any 2-variable function?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Wire the two variables to the **select lines**; wire the four **data inputs** to the truth-table output values (f(00), f(01), f(10), f(11)). The MUX then "looks up" the correct output for each input combination. Generalizes: a 2ⁿ:1 MUX is a programmable n-variable lookup table — the principle behind FPGA LUTs.

##### Q13.4 — Compare ripple-carry and carry-lookahead adders.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer (table):**

| | Ripple-Carry | Carry-Lookahead |
|---|---|---|
| Carry computation | Serial (each waits for previous) | Parallel (from G/P + C0) |
| Delay | O(n) — ~2n gate delays | O(1)–O(log n) — ~3 gate delays (block CLA: O(log n)) |
| Gate count / area | Low, regular | High, grows with width |
| Use | Small/non-critical adders | Wide, timing-critical adders (ALUs) |

The choice is the time↔area trade-off; real ALUs use hierarchical CLA or parallel-prefix adders (Kogge-Stone, Brent-Kung) to get near-log delay at manageable area.

#### HARD

##### Q13.5 — Explain Generate/Propagate and prove the CLA's carries are independent of width in depth.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** Define Gᵢ = Aᵢ·Bᵢ (this bit *generates* a carry) and Pᵢ = Aᵢ⊕Bᵢ (this bit *propagates* an incoming carry). The recurrence Cᵢ₊₁ = Gᵢ + Pᵢ·Cᵢ, unrolled, gives each carry as a **sum of product terms over the inputs and C₀** (shown above). Since Gᵢ and Pᵢ are computed in 1 gate delay (an AND and an XOR directly on the inputs), and each Cᵢ is then **one wide AND-OR (2 gate delays)** taking those G/P signals in parallel, **every carry settles in ~3 gate delays no matter how many bits** — the serial dependency is gone. The catch: Cₙ's expression has **n product terms with up to n literals each**, so fan-in and gate area grow with n; beyond ~4 bits you build **block lookahead** (CLA within blocks, a second lookahead level across blocks), yielding **O(log n)** depth — the practical sweet spot. This is the canonical demonstration that *parallelizing a serial dependency costs area but buys delay.*
- **Common mistake:** Claiming CLA is truly O(1) at any width — it's O(1) only ignoring fan-in; with realistic fan-in limits it's O(log n) via tree/block structures.
- **Related:** Parallel-prefix adders, ALU design (Topic 19), pipeline cycle time (Module VII).

##### Further Reading — Topic 13
- Mano & Ciletti, *Digital Design*, Ch. 4 (combinational logic, adders, MUX/decoder).
- Harris & Harris, *Digital Design and Computer Architecture*, Ch. 5 (arithmetic circuits, prefix adders).

---

## 14. Sequential Circuits

### Concept Overview

#### Definition

A **sequential circuit** has **memory**: its outputs depend on current inputs *and* on stored **state**, realized by feedback. The state is held in **latches and flip-flops**, and (in synchronous design) updated on a **clock** edge. If combinational logic is the "compute," sequential logic is the "remember" — and a CPU is just a giant sequential machine: state in registers, combinational logic between, advancing one clock at a time.

#### The hierarchy: latch → flip-flop → register → FSM

##### SR latch — the primitive memory cell

Cross-coupled NOR (or NAND) gates create **feedback** that holds a bit:
```
 S ──►┐
      NOR──┬──► Q
   ┌──────┘
   │   ┌────────┐
   └──►│        │
       NOR──┬──► Q'
 R ───────┘ │
            └── (feedback)
```
- S=1,R=0 → **Set** (Q=1); S=0,R=1 → **Reset** (Q=0); S=R=0 → **Hold**; **S=R=1 → forbidden** (both outputs 0, then a race on release — the latch's fatal flaw).

##### Gated latch → D latch — fixing the race

Add an **enable**; the **D latch** (data latch) ties D and D′ to S and R so the forbidden state can't occur: when enabled, Q follows D (**transparent**); when disabled, it holds. But a *level-sensitive* latch is transparent the whole time the enable is high — risky in pipelines.

##### Flip-flop — the edge-triggered workhorse

A **flip-flop** samples its input only at a **clock edge** (rising or falling), not a level. The **master-slave** construction (two latches in series, clocked on opposite phases) achieves this. Edge-triggering is what makes synchronous design clean: state changes at well-defined instants, and combinational glitches between edges are ignored.

| Flip-flop | Behavior on clock edge |
|---|---|
| **D (Data)** | Q ← D (the default; simplest, used everywhere) |
| **T (Toggle)** | T=1 → Q flips; T=0 → hold (counters) |
| **JK** | J=K=1 toggles; otherwise like SR but **no forbidden state** |
| **SR** | set/reset; forbidden S=R=1 (rarely used directly) |

> **D flip-flops dominate modern design** — register files, pipeline registers, and almost all state are banks of D-FFs. JK/T are mostly pedagogical or for compact counters.

##### Register and counter

A **register** is just n D-flip-flops sharing a clock — it stores an n-bit word (this is the "register" of "Register Transfer Language," Topic 15). A **counter** is flip-flops wired to increment state each clock (ripple counter = async; synchronous counter = all FFs clocked together for speed).

#### Timing: setup, hold, and why the clock has a maximum frequency

Flip-flops impose two timing constraints on the data at their inputs:
- **Setup time (t_su):** data must be stable *before* the clock edge.
- **Hold time (t_h):** data must remain stable *after* the clock edge.

The **maximum clock frequency** of a pipeline stage is set by the longest combinational path between two flip-flops:
```
T_clk ≥ t_cq(launch FF) + t_pd(combinational logic) + t_su(capture FF) + clock_skew
f_max = 1 / T_clk
```
This single inequality is **why deeper pipelines run faster clocks** (less logic per stage → smaller t_pd → smaller T_clk) — the foundational idea of Module VII pipelining. The **critical path** (slowest combinational path) determines the whole chip's clock.

#### Metastability — the gremlin every hardware engineer fears

If data changes *within* the setup/hold window (a **timing violation**, unavoidable when crossing clock domains or sampling asynchronous inputs like a button), the flip-flop can enter a **metastable** state — output hovering between 0 and 1 for an unbounded time before randomly resolving. You **cannot eliminate** metastability (it's physics), only make its probability vanishingly small with **synchronizer chains** (two+ flip-flops in series give the metastable state time to resolve, exponentially reducing failure probability — quantified by **MTBF**). Real bugs (and famous failures) come from forgetting synchronizers on asynchronous inputs.

#### FSMs: Mealy vs Moore (the control-logic abstraction)

A **finite state machine** = state register (flip-flops) + next-state logic + output logic. Two flavors:

| | **Moore** | **Mealy** |
|---|---|---|
| Output depends on | **State only** | **State + current inputs** |
| Output timing | Synchronous, glitch-free, lags one cycle | Reacts immediately (same cycle) |
| State count | Usually more | Usually fewer |
| Use | Safer, cleaner control | Faster response, fewer states |

Control units (Module III) are FSMs. Choosing Moore vs Mealy is choosing between **timing safety** and **latency/area**.

#### Real-world analogy

A **combination lock** is a sequential circuit: the same input (a number) does different things depending on *which digits you've already entered* (the state). A thermostat is a Moore machine (output = "heat on/off" depends on the state "too cold/ok"); a doorbell that rings the instant you press (and only while pressed) is Mealy-like.

#### Trade-offs / applications

- **Latch vs flip-flop:** latches are smaller/faster but level-sensitive (transparency hazards); flip-flops are edge-clean but ~2× the transistors. High-performance designs sometimes use latches deliberately (latch-based "time borrowing").
- **Synchronous vs asynchronous:** synchronous (one global clock) is the industry default — simple timing reasoning — at the cost of clock-distribution power and skew. Asynchronous (clockless) logic promises power savings but is fiendishly hard to verify.
- **Applications:** every register, cache line valid bit, program counter, pipeline latch, and control FSM in existence.

---

### Interview Questions — Topic 14

#### EASY

##### Q14.1 — Difference between a latch and a flip-flop?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** A **latch** is *level-sensitive* (transparent while its enable is at a given level). A **flip-flop** is *edge-triggered* (samples only at a clock edge). Flip-flops give clean, well-defined update instants, which is why synchronous designs are built from them.

##### Q14.2 — What does a D flip-flop do on a clock edge?
- **Difficulty:** Easy · **Time:** ~20 sec
- **Answer:** Q ← D (it captures and holds whatever D is at the active clock edge, then holds it until the next edge).

#### MEDIUM

##### Q14.3 — Derive the maximum clock frequency formula and explain why pipelining raises it.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** The clock period must cover, for the worst (critical) path: the launching FF's clock-to-Q delay, the combinational logic delay, and the capturing FF's setup time (plus skew): `T_clk ≥ t_cq + t_pd + t_su + t_skew`, so `f_max = 1/T_clk`. **Pipelining** inserts registers to **chop a long combinational path into shorter stages**, shrinking the *t_pd* per stage → smaller T_clk → higher f. (The cost: latency in cycles rises, and you add register overhead t_cq+t_su per stage — diminishing returns and the reason pipelines aren't infinitely deep; Module VII.)

##### Q14.4 — Moore vs Mealy machine: when would you pick each?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** **Moore** outputs depend only on state → **glitch-free, synchronous outputs** but react one cycle later and often need more states; pick it for safety-critical or clean control signals. **Mealy** outputs depend on state + inputs → **immediate (same-cycle) response and fewer states**, but outputs can glitch with input changes; pick it when latency or state count matters and you can tolerate combinational outputs. Many real controllers are hybrids.

#### HARD

##### Q14.5 — What is metastability, why can't it be eliminated, and how do you mitigate it?
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** **Metastability** occurs when a flip-flop's input violates **setup/hold** (e.g., sampling an asynchronous signal or crossing clock domains): the internal feedback node is balanced at an unstable equilibrium between 0 and 1, and the output can linger there for an **unbounded** time before randomly resolving high or low. It **can't be eliminated** because it's a fundamental consequence of a bistable element being driven to its metastable point — there's no input timing that guarantees avoidance for truly asynchronous events, and no upper bound on resolution time (only a probability that decays exponentially with allowed settling time). **Mitigation:** a **synchronizer** — two (or more) cascaded flip-flops clocked by the destination domain. The first FF may go metastable, but it's given (almost) a full clock period to resolve before the second FF samples it, **reducing the probability of propagating a bad value exponentially**. Engineers quantify residual risk as **MTBF** (mean time between failures), tuned by adding synchronizer stages, lowering frequency, or improving FF metastability characteristics. For multi-bit asynchronous crossings, single-bit synchronizers aren't enough — you need **gray-coded** counters or **handshake/FIFO** schemes to avoid sampling a multi-bit value mid-transition. **Famous lesson:** many real systems have failed intermittently from a missing synchronizer on a reset or button input — the bug is rare, non-reproducible, and maddening.
- **Common mistake:** Believing a "fast enough" or "good enough" flip-flop removes metastability. It only lowers probability; you must design synchronizers for any asynchronous input.
- **Related:** Clock domain crossing, FIFOs, reset synchronization (embedded/SoC design, Module IX).

##### Further Reading — Topic 14
- Mano & Ciletti, *Digital Design*, Ch. 5–6 (latches, flip-flops, FSMs).
- Harris & Harris, *Digital Design and Computer Architecture*, Ch. 3 (sequential logic, timing, metastability).
- Ginosar, "Metastability and Synchronizers: A Tutorial," *IEEE Design & Test* (2011).

---

## 15. Register Transfer Language (RTL)

### Concept Overview

#### Definition and motivation

Once we have registers (Topic 14) and combinational logic (Topic 13), we need a **precise, compact notation to describe what moves where, and when**, inside a digital system. **Register Transfer Language (RTL)** (a.k.a. Register Transfer Notation, popularized by **Morris Mano**) is that notation. It sits at the **microarchitecture** level — above gates, below assembly — describing operations as **transfers between registers governed by control signals and the clock**.

> Why it exists: gate-level schematics don't scale to describing a whole CPU, and assembly is too high (it hides the internal register shuffling). RTL is the *lingua franca* of the datapath — and modern **Hardware Description Languages (Verilog, VHDL)** are essentially industrial-strength RTL. (When chip engineers say "the RTL," they mean the Verilog/VHDL source — a direct descendant of Mano's notation.)

#### The notation (Mano conventions you must read fluently)

- **Registers** are named in capitals: `R1`, `MAR`, `PC`, `AC`.
- **Transfer** uses ←: `R1 ← R2` means "the contents of R2 are copied into R1" (R2 unchanged).
- **Individual bits / ranges:** `R1(0)`, `R2(7:0)` (bits 7 down to 0).
- **Concatenation:** `R3 ← R1 , R2` (R1 and R2 joined).
- **Conditional (control function)** uses a colon: `P : R1 ← R2` means "**if** control signal P = 1 (at the clock edge), **then** R1 ← R2." P is a **control function** — a Boolean condition produced by the control unit.
- **Memory:** `M[AR]` denotes the memory word at the address in register AR. `DR ← M[AR]` is a read; `M[AR] ← DR` is a write.
- **Multiple simultaneous transfers** (one clock) separated by commas: `T: R2 ← R1, R1 ← R2` — note these happen **concurrently** (a register swap in one cycle!), because all reads sample the *old* values before the edge writes the new ones. This concurrency is a frequent source of confusion and a favorite exam point.

#### Mechanism — RTL maps to hardware mechanically

Each RTL statement implies specific hardware:
- `R1 ← R2` requires a **path** from R2's output to R1's input (a bus or wire) and a **load-enable** on R1 asserted when the control function is true at the clock edge.
- `P : R1 ← R2` requires the load-enable to be `P · clock_edge`.
The control unit (Module III) generates the P's; the datapath provides the paths. **RTL is the contract between control and datapath.**

#### Real-world analogy

RTL is like a **stage director's cue sheet**: "On cue 3 (control signal P), Actor R2's line is delivered to Actor R1." It specifies *who does what on which beat (clock)*, leaving the physical stagecraft (wires, gates) to the crew (the datapath). Multiple cues on the same beat happen simultaneously — like several actors moving at once when the lights change.

#### Trade-offs / applications

RTL's power is **abstraction with precision** — you reason about cycle-by-cycle behavior without drowning in gates. Its descendants (Verilog/VHDL) are how *all* modern chips are designed: engineers write RTL, and **synthesis tools** compile it down to gates (just as compilers turn C into machine code). The limitation is that RTL describes *behavior per clock* — you still need timing analysis (Topic 14) to know if the clock is fast enough.

---

### Interview Questions — Topic 15

#### EASY

##### Q15.1 — What does `P: R1 ← R2` mean?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** If control function **P = 1**, then at the active clock edge the contents of R2 are copied into R1 (R2 unchanged). P is a control condition produced by the control unit.

##### Q15.2 — How is `M[AR]` interpreted?
- **Difficulty:** Easy · **Time:** ~20 sec
- **Answer:** The memory word located at the address currently held in register **AR** (the address register). `DR ← M[AR]` reads it; `M[AR] ← DR` writes it.

#### MEDIUM

##### Q15.3 — Explain how `T: R1 ← R2, R2 ← R1` swaps two registers in a single clock.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Both transfers are governed by the same control function T at the same clock edge, and registers update **simultaneously** from their inputs which were sampled from the **old** outputs. Before the edge, R1's input sees old R2 and R2's input sees old R1 (combinationally). At the edge, both flip-flop banks latch these old values simultaneously → R1 gets old R2 and R2 gets old R1 → a swap with **no temporary register**, in one cycle. (This works *because* flip-flops sample-then-update; with transparent latches it would race.)
- **Common mistake:** Reading RTL left-to-right like software (where R1←R2 then R2←R1 would lose data). RTL on one control line is **concurrent**, not sequential.

##### Q15.4 — How does RTL relate to Verilog/VHDL?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Verilog/VHDL are **machine-readable, synthesizable RTL**. Mano's `P: R1 ← R2` becomes, e.g., Verilog `always @(posedge clk) if (P) R1 <= R2;` — the non-blocking `<=` captures exactly the concurrent-transfer semantics above. The whole industry "writes RTL" (the HDL source) and lets **synthesis** turn it into gates, analogous to compiling C into assembly.

#### HARD

##### Q15.5 — Why is the concurrency of same-cycle RTL transfers safe in flip-flop-based design but dangerous with latches?
- **Difficulty:** Hard · **Time:** ~3 min
- **Answer:** Edge-triggered flip-flops have a clean **read-old / write-new** separation: throughout the cycle the outputs hold the *old* state (driving combinational paths), and *only at the edge* do all FFs simultaneously latch their inputs. So `R1←R2, R2←R1` reads both old values before either updates — atomic concurrency. With **level-sensitive latches**, the output changes *as soon as* the input does while the latch is transparent, creating a **feedback race**: R1 might update, then its new value flows into R2's input within the same transparent window, corrupting the swap (and possibly oscillating). This is precisely why synchronous, flip-flop-based RTL is the safe default and why HDL's non-blocking assignment (`<=`) models flip-flops while blocking (`=`) models combinational/sequential ordering — mixing them wrongly is a classic source of simulation-vs-synthesis mismatch bugs.
- **Related:** Setup/hold and transparency (Topic 14), bus transfers (Topic 17), HDL non-blocking vs blocking assignment.

##### Further Reading — Topic 15
- Mano, *Computer System Architecture*, Ch. 4 (Register Transfer and Microoperations).
- Any Verilog/VHDL text mapping RTL semantics to synthesis (e.g., Harris & Harris Ch. 4).

---

## 16. Register Transfer Operations

### Concept Overview

#### Definition and scope

Where Topic 15 gave the **notation**, this topic enumerates the **operations** RTL describes — the actual transfers and the hardware that realizes them. Mano groups micro-operations (the elementary operations executed on register data in one clock) into four families; the first (plain data transfer) is here, the other three are Topics 19–21:

1. **Register transfer** (move data between registers) — *this topic.*
2. **Arithmetic** micro-operations (Topic 19).
3. **Logic** micro-operations (Topic 20).
4. **Shift** micro-operations (Topic 21).

#### The plain register transfer and its hardware

`R1 ← R2` is realized by:
- **Parallel load register R1:** n D-flip-flops with a common **load** control. When `load=1` at the clock edge, R1 ← (its data inputs).
- **A data path** from R2 to R1's inputs — either a dedicated bus or selected through a multiplexer/tri-state bus (Topic 17).
- **Control:** the control function (e.g., P) asserts R1's load enable at the right cycle.

```
        ┌─────────┐   data    ┌─────────┐
        │   R2    │──────────►│   R1    │
        └─────────┘           └────▲────┘
                                    │ load = P · clk_edge
                              (from control unit)
```

#### Conditional transfers and timing variables

Real control uses **timing signals** T0, T1, T2,… (from a sequence counter, Module III) to schedule transfers across cycles:
```
T0: AR ← PC            (cycle 0: send PC to address register)
T1: DR ← M[AR], PC ← PC + 1   (cycle 1: read memory and bump PC — concurrent!)
T2: IR ← DR            (cycle 2: load instruction register)
```
This little sequence is, in fact, the **instruction fetch** (Module III) written in RTL — proof that RTL operations *are* how the CPU's behavior is specified.

#### Real-world analogy

Think of registers as **whiteboards** and transfers as a scribe copying one whiteboard onto another **only when the bell rings (clock)** and **only if told to (control function)**. The "operations" are the catalog of allowed scribe actions; this topic is the simplest — straight copying — and Topics 19–21 add "copy while adding," "copy while ANDing," and "copy while shifting."

#### Trade-offs / applications

The recurring design question is **how registers connect**: point-to-point wires (fast, but O(n²) wiring for n registers) vs a **shared bus** (cheap wiring, but only one transfer at a time — a structural bottleneck). That tension is exactly Topic 17. These micro-operations are the literal steps a control unit sequences to execute every machine instruction (Modules III–IV).

---

### Interview Questions — Topic 16

#### EASY

##### Q16.1 — What hardware does a register need to support `R1 ← R2`?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** R1 must be a **parallel-load register** (D-FFs with a load-enable), there must be a **data path** from R2 to R1's inputs, and the **control unit** must assert R1's load enable in the correct cycle. R2 is only read, so it needs no special hardware.

##### Q16.2 — What are T0, T1, T2 in RTL sequences?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Timing signals** from a sequence counter/decoder; exactly one is active per clock, sequencing micro-operations across cycles (T0 first, then T1, …).

#### MEDIUM

##### Q16.3 — Write the RTL for instruction fetch and explain the concurrency on cycle T1.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** `T0: AR ← PC` ; `T1: IR ← M[AR], PC ← PC + 1` ; (then decode). On T1, the memory read (using the address latched in AR) and the **PC increment** happen **in the same cycle** because they use independent hardware (memory port + an incrementer on PC) and don't conflict — RTL on one timing line is concurrent. Incrementing PC early is safe since AR already holds the fetch address. (Some texts split IR load into a later cycle via DR; the concurrency principle is the same.)

#### HARD

##### Q16.4 — Two micro-operations `R1 ← R3` and `R2 ← R3` are scheduled in the same cycle on a single-bus machine. Is this possible? What about `R1 ← R2` and `R3 ← R4`?
- **Difficulty:** Hard · **Time:** ~3 min
- **Answer:** On a **single shared bus**, `R1 ← R3` and `R2 ← R3` *are* possible simultaneously — there's **one source** (R3) driving the bus and **two destinations** (R1, R2) loading from it; a single source on the bus can fan out to many loaders. But `R1 ← R2` and `R3 ← R4` are **not** possible in one cycle on a single bus, because they need **two different sources** (R2 and R4) driving the bus at once — a **structural hazard** (bus contention). You'd need a **second bus** (multi-bus datapath) or you must **serialize** them into two cycles. This is the fundamental limitation that motivates multi-bus organizations and is the micro-architectural root of *structural hazards* in pipelines (Module VII).
- **Common mistake:** Assuming any set of transfers can be parallel. Parallelism is limited by **distinct hardware resources** (here, bus sources).
- **Related:** Bus architecture (Topic 17), structural hazards (Module VII).

##### Further Reading — Topic 16
- Mano, *Computer System Architecture*, Ch. 4.

---

## 17. Bus Architecture

### Concept Overview

#### Definition and motivation

A **bus** is a shared set of wires connecting multiple registers/units, allowing data to move between them without a dedicated wire for every pair. The motivation is **wiring economy**: connecting n registers point-to-point needs ~n² paths; a single common bus needs ~n connections. The cost is **serialization** — only one source may drive the bus at a time.

#### Two ways to build a common bus

##### 1. Multiplexer-based bus

Each bus line is the output of a **MUX** that selects which register drives it; **select lines** (from control) choose the source. For n registers of w bits, you need w MUXes each n-to-1.

```
 R0 ─┐
 R1 ─┤        ┌─────┐
 R2 ─┼──────► │ MUX │──► BUS (w bits) ──► to all register inputs
 R3 ─┘        └──▲──┘
            select (log2 n lines, from control)
```
- **Pros:** clean, no tri-state issues, easy to reason about. **Cons:** MUX grows with register count; all sources must route to the MUXes (wiring).

##### 2. Tri-state buffer-based bus

Each register drives the bus through a **tri-state buffer** that can be **enabled (drive 0/1) or high-impedance (Z, electrically disconnected)**. Control enables exactly **one** buffer at a time.
```
 R0 ─[TSB]─┐
 R1 ─[TSB]─┼──── BUS ──── (only one TSB enabled; others = Z)
 R2 ─[TSB]─┘
```
- **Pros:** scalable, bidirectional, fewer wires (registers tap a common line) — historically dominant for system/backplane buses. **Cons:** **bus contention** if two buffers are enabled at once (two drivers fighting → high current, possible damage), and floating-bus issues when none drive. Modern on-chip design has largely **moved away from tri-state to MUX-based** buses (easier to verify, no contention risk); tri-state survives mostly off-chip/legacy.

#### The system bus: three sub-buses

At the system level (CPU ↔ memory ↔ I/O), the bus splits by function:

| Sub-bus | Carries | Direction | Width determines |
|---|---|---|---|
| **Address bus** | which location to access | CPU → memory/IO (usually unidirectional) | addressable space (n lines → 2ⁿ locations) |
| **Data bus** | the actual data | bidirectional | word transfer size / bandwidth |
| **Control bus** | read/write, clock, interrupt, bus-grant, etc. | mixed | coordination |

> **Address-bus width sets the address space** (Topic 5's calculation): 32 address lines → 4 GB addressable, the famous limit of 32-bit machines. **Data-bus width × frequency = bandwidth.**

#### Bus arbitration — who gets the bus when several want it?

With multiple potential **masters** (CPU, DMA controller — Module V), you need **arbitration**:
- **Daisy chain** (serial priority): simple, few wires, but fixed priority and slow.
- **Polling**: controller checks each in turn.
- **Independent request / centralized arbiter**: each master has its own request/grant lines; fast, flexible, more wires.
Arbitration introduces **latency** and is a classic source of **starvation** (a low-priority master never served) — addressed by fairness/round-robin schemes.

#### Real-world analogy

A bus is a **conference-call line** (or a single-lane road with traffic control). Everyone shares one channel; **only one person speaks at a time** (one driver), and a **moderator (arbiter)** decides who talks when two want to. A point-to-point design would be giving every pair its own private phone line — fast but absurdly expensive.

#### Trade-offs / failure modes

- **Shared bandwidth bottleneck:** the bus serializes all traffic — the von Neumann bottleneck (Module I) is literally a shared-bus problem. Modern systems mitigate with **multiple buses, crossbars, point-to-point links (PCIe, Intel UPI, AMD Infinity Fabric), and networks-on-chip (NoC)**.
- **Contention/starvation** in arbitration.
- **Electrical limits:** long shared buses are slow (capacitance) and hard to clock fast → another reason for point-to-point serial links in modern systems.

#### Applications

Internal CPU datapath buses; the classic system bus; legacy expansion buses (ISA, PCI); evolving to point-to-point serial fabrics (PCIe, NVLink, CXL) and on-chip NoCs in many-core SoCs (Modules VIII–IX).

---

### Interview Questions — Topic 17

#### EASY

##### Q17.1 — Name the three sub-buses of a system bus and what each carries.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Address bus** (which location), **Data bus** (the data, bidirectional), **Control bus** (read/write, interrupts, timing, arbitration).

##### Q17.2 — If a CPU has 24 address lines and an 8-bit data bus, how much memory can it address?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** 2²⁴ = **16 MB** (16,777,216 byte locations). The data-bus width (8 bits) sets transfer size/bandwidth, **not** the address space.

#### MEDIUM

##### Q17.3 — Compare MUX-based and tri-state-based common buses.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer (table):**

| | MUX-based | Tri-state-based |
|---|---|---|
| Source selection | Select lines pick MUX input | Enable exactly one tri-state buffer |
| Contention risk | None (MUX picks one) | Yes (two enabled = fight) |
| Scalability | MUX grows with sources | Just add a buffer/tap |
| Verification | Easy | Harder (floating/contention states) |
| Modern use | **Preferred on-chip** | Legacy / off-chip backplanes |

##### Q17.4 — Why has on-chip design largely abandoned tri-state buses for MUX-based ones, and system-level design abandoned shared buses for point-to-point links?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** On-chip: tri-state buses risk **contention** (catastrophic if control glitches enable two drivers), are **hard to test/verify** (floating Z states), and don't fit standard-cell synthesis flows well; **MUXes are contention-free, easily synthesized, and statically analyzable**. System-level: a **shared bus serializes all traffic and is electrically slow** (high capacitance limits frequency), becoming a bandwidth bottleneck as core/device counts grow; **point-to-point serial links (PCIe, UPI, Infinity Fabric)** give each pair a dedicated high-speed channel, scale bandwidth with lanes, and avoid arbitration on the critical path — at the cost of more complex protocols and routing (and a NoC/crossbar to interconnect them).

#### HARD

##### Q17.5 — Describe daisy-chain arbitration, its failure modes, and a fairer alternative.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** **Daisy chain:** a single bus-grant signal passes serially from highest- to lowest-priority master; a master that wants the bus grabs the grant and blocks it from propagating; if it doesn't want it, it passes the grant on. **Pros:** minimal wires, simple. **Failure modes:** (1) **fixed priority** — the nearest master always wins, so distant/low-priority masters can **starve** under load; (2) **single point of failure** — a broken master in the chain blocks all downstream masters; (3) **slow** — the grant ripples serially (like ripple-carry!), so arbitration latency grows with chain length. **Fairer alternative — centralized arbiter with independent request/grant lines and round-robin (or rotating) priority:** each master has its own request and grant; the arbiter rotates which master has top priority each round, guaranteeing **no starvation** (every requester is served within bounded time) at the cost of more wiring and a more complex arbiter. Real systems use **fairness + QoS** policies (e.g., weighted round-robin) to balance latency-sensitive vs bandwidth-hungry masters. The daisy-chain-vs-arbiter trade-off (simple/serial/unfair vs complex/parallel/fair) recurs throughout the field, including in NoC routing and memory-controller scheduling.
- **Related:** DMA bus mastering (Module V), interconnection networks/NoC (Module VIII), memory controller scheduling.

##### Further Reading — Topic 17
- Mano, *Computer System Architecture*, Ch. 4 & 11 (bus, I/O).
- Stallings, *Computer Organization and Architecture*, Ch. 3 (bus interconnection, arbitration).

---

## 18. Memory Transfer

### Concept Overview

#### Definition

**Memory transfer** is the read/write micro-operation set that moves data between the CPU and memory. It introduces the two special registers that *every* CPU has at the memory interface:

- **MAR (Memory Address Register)** — holds the **address** to access; its output drives the **address bus**.
- **MDR / MBR (Memory Data/Buffer Register)** — holds the **data** going to or coming from memory; connects to the **data bus**.

(Mano's basic computer uses `AR` and `DR` for these roles; "MAR/MDR" is the more common modern naming.)

#### The two micro-operations

**Read:** place address, assert read, capture data.
```
   AR ← (address source)        ; load address register
   Read:  DR ← M[AR]            ; memory[AR] → data register
```
**Write:** place address and data, assert write.
```
   AR ← (address), DR ← (data)
   Write: M[AR] ← DR            ; data register → memory[AR]
```
In RTL, `M[AR]` is "the memory word addressed by AR." The **control bus** carries the Read/Write strobes; the **address bus** carries AR; the **data bus** carries DR (in for read, out for write).

```
   CPU                          MEMORY
 ┌───────┐   address bus   ┌──────────────┐
 │  MAR  │────────────────►│              │
 ├───────┤   control(R/W)  │   M[...]     │
 │  ...  │────────────────►│              │
 ├───────┤   data bus      │              │
 │  MDR  │◄───────────────►│              │
 └───────┘                 └──────────────┘
```

#### Why two registers (the buffering insight)

MAR and MDR **decouple the CPU's internal timing from memory's timing**. Memory is slow (Module I's memory wall); MDR **buffers** the data so the CPU can launch a request and the (slow) memory can respond when ready, with **handshaking** (e.g., a "memory function complete" / ready signal) bridging the speed gap. Without buffering, the CPU and memory would have to run in lockstep at memory's pace — disastrous. This buffering is the seed of everything in the memory hierarchy (Module VI): caches are elaborate buffers between fast CPU and slow DRAM.

#### Addressing granularity (ties back to Topic 5)

`M[AR]` returns a **word** whose size is the memory's word width. Whether AR addresses **bytes** or **words** is an architectural choice (Topic 2). The number of MAR bits sets the **address space** (2^(MAR bits) locations). MDR width sets the **word transfer size**.

#### Real-world analogy

A **library request slip**: you write the call number on a slip (MAR), hand it to the librarian (assert Read), and they place the book on the counter (MDR) when they've fetched it from the slow stacks (memory). You don't wait *at* the shelf; the slip + counter decouple your time from the librarian's walk. A write is leaving a book with a "shelve this here" slip.

#### Trade-offs / applications

- **Latency hiding:** the MAR/MDR + ready-signal protocol is the minimal mechanism; richer versions (split-transaction buses, multiple outstanding requests, MSHRs in caches) let many memory requests be in flight (Module VI) to hide the memory wall.
- **Applications:** every load/store instruction (Module IV) is ultimately these micro-operations; the fetch cycle (Module III) is a memory read of the instruction.

---

### Interview Questions — Topic 18

#### EASY

##### Q18.1 — What do MAR and MDR hold?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **MAR** holds the **address** to access (drives the address bus); **MDR** (a.k.a. MBR) holds the **data** being read from or written to memory (connects to the data bus).

##### Q18.2 — Write the RTL for a memory read and a memory write.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Read: `DR ← M[AR]`. Write: `M[AR] ← DR`. (Preceded by loading AR with the address, and DR with the data for a write.)

#### MEDIUM

##### Q18.3 — Why does the CPU need MDR/MAR rather than reading memory directly into a general register?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** To **decouple CPU speed from memory speed** and to provide a single, well-defined **interface point** to the bus. Memory access takes many CPU cycles (memory wall); MDR **buffers** the in-flight word so the CPU can issue the request and continue/handshake, with a **ready signal** indicating completion, rather than freezing every register in lockstep with slow DRAM. MAR similarly isolates the address-driving function. This buffering is the conceptual ancestor of caches and write buffers (Module VI).

#### HARD

##### Q18.4 — How does the MAR/MDR handshake generalize to hiding memory latency in modern CPUs?
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** The basic protocol — *latch address (MAR), assert read, wait for ready, capture data (MDR)* — assumes **one outstanding request** and stalls until ready. Modern CPUs generalize it on several axes to fight the memory wall: (1) **Caches** insert fast SRAM buffers so most accesses never reach DRAM (Module VI). (2) **Non-blocking caches with MSHRs** (Miss Status Holding Registers) allow **many outstanding misses** — effectively many MDR/MAR pairs in flight — so a load miss doesn't freeze the core; independent work proceeds (hit-under-miss, miss-under-miss). (3) **Split-transaction buses / memory controllers** decouple the request and response phases so the bus isn't held idle during DRAM latency, and **reorder** requests for bank/row efficiency. (4) **Out-of-order execution** (Module VII) finds independent instructions to run while loads are pending, and **prefetchers** issue MAR-style requests *speculatively* before the program asks. So the humble MAR/MDR pair scales into a whole subsystem whose entire purpose is to **overlap computation with memory latency** — the central performance battle of modern architecture.
- **Related:** Memory hierarchy and non-blocking caches (Module VI), out-of-order execution (Module VII), memory controllers (Module IX).

##### Further Reading — Topic 18
- Mano, *Computer System Architecture*, Ch. 4 & 12.
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 2 (memory hierarchy, MSHRs).

---

## 19. Arithmetic Micro-operations

### Concept Overview

#### Definition

**Arithmetic micro-operations** perform numeric operations on register contents in one clock: **add, subtract, increment, decrement, complement (negate), and add-with-carry**. They are realized by the **ALU's arithmetic section**, fed by the datapath buses (Topics 16–17).

#### The catalog (Mano)

| RTL | Operation | Hardware |
|---|---|---|
| `R3 ← R1 + R2` | Add | parallel adder |
| `R3 ← R1 + R2 + 1` | Add with carry-in | adder, Cin=1 |
| `R3 ← R1 + R2'` | R1 plus one's-complement of R2 | adder + inverters |
| `R3 ← R1 + R2' + 1` | **Subtract** (two's complement) | adder + inverters + Cin=1 |
| `R1 ← R1 + 1` | Increment | incrementer (or adder + Cin) |
| `R1 ← R1 − 1` | Decrement | adder with all-ones |
| `R2 ← R2'` | One's complement | inverters |
| `R2 ← R2' + 1` | **Two's complement (negate)** | inverters + 1 |

> The crucial realization (from Topic 7): **subtraction reuses the adder** — `R1 − R2 = R1 + R2' + 1`. So the arithmetic unit is essentially **one parallel adder** with input-conditioning logic (inverters and a controllable carry-in) plus selection control. This is the hardware embodiment of "build one adder, do everything."

#### The arithmetic circuit (one adder, many functions)

A single n-bit parallel adder with each B-input passed through logic that can select **B, B′, 0, or 1**, plus a controllable **Cin**, produces add, subtract, increment, decrement, transfer, etc., by control alone:

```
            ┌───────────────┐
  A ───────►│               │
            │  n-bit ADDER  │───► result
  B ─►[sel]►│               │
            └──────▲────────┘
              Cin (control)
  Control selects B-input form (B / B' / 0 / all-1) and Cin
  → one circuit yields A+B, A−B, A+1, A−1, A, etc.
```

| S1 S0 (B-select) | Cin=0 | Cin=1 |
|---|---|---|
| B | A + B (add) | A + B + 1 |
| B′ | A + B′ | A + B′ + 1 = **A − B** (subtract) |
| 0 | A (transfer) | A + 1 (**increment**) |
| 1 (all ones) | A − 1 (**decrement**) | A |

This compact table is a favorite GATE/exam artifact — *one adder, four B-selections, two carry-ins → eight functions.*

#### Status flags (a critical side effect)

Arithmetic micro-operations set **condition flags** consumed by branches (Module IV):
- **Z (Zero):** result == 0.
- **C (Carry):** carry-out of MSB (unsigned overflow/borrow).
- **S/N (Sign/Negative):** MSB of result.
- **V/O (Overflow):** signed overflow = carry-in(MSB) ⊕ carry-out(MSB) (Topic 7).
The distinction between **C (unsigned)** and **V (signed)** overflow (Topic 7's trick) lives here in hardware.

#### Real-world analogy

A **single multi-function calculator key** wired to add, but with switches that can flip the second number's sign or add one — so the same "=" mechanism does +, −, +1, −1 depending on switch settings. The arithmetic unit is that calculator key built from gates.

#### Trade-offs / applications

- **Speed** is dominated by the **adder's carry latency** (Topic 13's CLA), so adder choice (ripple vs CLA vs prefix) directly sets ALU clock period.
- **Multiply/divide** are *not* single-cycle micro-operations on simple machines — they're multi-cycle algorithms (Booth, restoring/non-restoring; dry-runs below) or pipelined units on big cores.
- **Applications:** address calculation, loop counters, the arithmetic of every program, and the flag-setting that drives all conditional control flow.

---

### Interview Questions — Topic 19

#### EASY

##### Q19.1 — How is subtraction implemented using the adder?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** `A − B = A + B′ + 1` — invert B (one's complement) and set carry-in = 1, feeding the same parallel adder. One circuit does both add and subtract via a control bit.

##### Q19.2 — Name the four common status flags.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Z** (zero), **C** (carry/unsigned overflow), **S/N** (sign/negative), **V/O** (signed overflow).

#### MEDIUM

##### Q19.3 — Using the one-adder arithmetic circuit, list the function for each (B-select, Cin) combination.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** With B-input forms {B, B′, 0, all-1} and Cin ∈ {0,1}: B/0 → A+B; B/1 → A+B+1; B′/0 → A+B′; B′/1 → A−B; 0/0 → A (transfer); 0/1 → A+1 (increment); all-1/0 → A−1 (decrement); all-1/1 → A. One adder, eight operations selected purely by control.

#### HARD

##### Q19.4 — Why aren't multiply and divide single-cycle arithmetic micro-operations on simple CPUs, and how do real CPUs handle them?
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** Add/subtract are essentially **one pass through an adder** (a few gate delays), but multiply is the **sum of n shifted partial products** and divide is **n shift-subtract steps** — naïvely O(n) sequential operations, far longer than one clock at a high frequency. Simple/embedded CPUs therefore implement them as **multi-cycle iterative algorithms** (shift-and-add multiply; restoring/non-restoring division — dry-runs below), or omit hardware divide entirely (software emulation). High-performance CPUs instead build **dedicated, often pipelined units**: multipliers use **Booth recoding** (halves partial products) + **Wallace/Dadda trees** (parallel partial-product reduction in O(log n) depth) to multiply in a few cycles, fully pipelined for throughput; dividers use **SRT division** (radix-4/8, several quotient bits per step) — though division remains the **slowest, least-pipelined** operation and a real performance trap (replace integer `/`,`%` by powers of two when possible). The asymmetry — add cheap, multiply moderate, divide expensive — directly shapes compiler optimization and algorithm design.
- **Common mistake:** Assuming all four arithmetic ops cost the same. Latencies typically rank add < multiply ≪ divide.
- **Related:** Booth/restoring/non-restoring dry-runs (below), CLA (Topic 13), execution-unit latencies (Module VII).

##### Further Reading — Topic 19
- Mano, *Computer System Architecture*, Ch. 4 & 10.
- Hennessy & Patterson, Appendix on arithmetic; Parhami, *Computer Arithmetic*.

---

### Deferred Algorithms (from Topic 6): Worked Dry-Runs

These three multi-cycle algorithms are the canonical "show me on paper" exam/interview problems. All use the **one-adder + shift** datapath of this module.

#### A. Booth's Multiplication Algorithm (signed, two's complement)

**Concept.** Booth (1951) multiplies signed numbers directly in two's complement by examining **bit pairs** `(Q0, Q-1)` and exploiting runs of 1s: a run `0111…1` equals `1000…0 − 1`, so instead of adding the multiplicand at every 1, you **subtract at the start of a run and add at the end** — fewer operations for long runs, and signedness handled for free.

**Rules** (examine current LSB `Q0` and the bit to its right `Q-1`, initialized 0):
- `00` or `11` → **arithmetic shift right** (no add/sub).
- `01` → `A ← A + M`, then ASR.
- `10` → `A ← A − M`, then ASR.

**Pseudocode:**
```
A = 0; Q = multiplier; Q_1 = 0; M = multiplicand; count = n
repeat count times:
    case (Q0, Q_1):
        01: A = A + M
        10: A = A - M       // = A + (two's comp of M)
        00,11: nothing
    arithmetic_shift_right(A, Q, Q_1)   // sign of A preserved
result = A : Q   (2n-bit product)
```

**Dry run: M = −5 (1011), Q = 2 (0010), n = 4, expected −10.**
`−M = 0101`.

| Step | Action (Q0 Q-1) | A | Q | Q-1 |
|---|---|---|---|---|
| init | — | 0000 | 0010 | 0 |
| 1 | 0 0 → ASR | 0000 | 0001 | 0 |
| 2 | 1 0 → A=A−M=0101, ASR | (0101→) 0010 | 1000 | 1 |
| 3 | 0 1 → A=A+M=1101, ASR | (1101→) 1110 | 1100 | 0 |
| 4 | 0 0 → ASR | 1111 | 0110 | 0 |

Result `A:Q = 1111 0110` = two's-complement **−10** ✓ (invert+1 → 0000 1010 = 10). **Interview tip:** state the run-length intuition first; examiners want to hear *why* Booth subtracts-then-adds, not just the table.

#### B. Restoring Division (unsigned)

**Concept.** Mimics long division: shift, **subtract divisor**, and if the result went negative, **restore** by adding the divisor back, recording a 0 quotient bit; else record 1.

**Pseudocode:**
```
A = 0; Q = dividend; M = divisor; count = n
repeat count times:
    left_shift(A, Q)          // A:Q << 1
    A = A - M
    if A < 0 (MSB=1):
        Q0 = 0; A = A + M     // RESTORE
    else:
        Q0 = 1
// quotient in Q, remainder in A
```

**Dry run: dividend = 7 (0111), divisor M = 3 (0011), n = 4 → quotient 2, remainder 1.**

| Step | After shift A\|Q | A−M | Sign | Q0 | After (restore?) A |
|---|---|---|---|---|---|
| 1 | 0000 \| 1110 | 1101 | − | 0 | restore → 0000 |
| 2 | 0001 \| 1100 | 1110 | − | 0 | restore → 0001 |
| 3 | 0011 \| 1000 | 0000 | + | 1 | 0000 |
| 4 | 0001 \| 0010 | 1110 | − | 0 | restore → 0001 |

**Quotient Q = 0010 = 2, Remainder A = 0001 = 1** ✓. Downside: a **restore addition on every negative step** wastes cycles.

#### C. Non-Restoring Division (unsigned)

**Concept.** Avoid the wasteful restore: if A went negative, **don't add back** — instead **add M on the next step** (and shift). One add/sub per step instead of up to two.

**Pseudocode:**
```
A = 0; Q = dividend; M = divisor; count = n
repeat count times:
    if A >= 0: left_shift(A,Q); A = A - M
    else:      left_shift(A,Q); A = A + M
    if A >= 0: Q0 = 1 else Q0 = 0
if A < 0: A = A + M     // final remainder correction
```

**Dry run: 7 / 3 (same operands), n = 4.** `−M = 1101`.

| Step | Rule | After shift A\|Q | A±M | Sign | Q0 |
|---|---|---|---|---|---|
| 1 | A≥0: −M | 0000 \| 1110 | 1101 | − | 0 |
| 2 | A<0: +M | 1011 \| 1100 | 1110 | − | 0 |
| 3 | A<0: +M | 1101 \| 1000 | 0000 | + | 1 |
| 4 | A≥0: −M | 0001 \| 0010 | 1110 | − | 0 |
| final | A<0 → +M | — | 0001 | + | — |

**Quotient Q = 0010 = 2, Remainder A = 0001 = 1** ✓ — same result as restoring, but **one operation per step** (no separate restore), so it's faster in hardware. **Interview tip:** the punchline is "non-restoring trades a guaranteed-correct intermediate remainder for fewer operations, fixing up the remainder once at the end."

---

## 20. Logic Micro-operations

### Concept Overview

#### Definition

**Logic micro-operations** perform **bitwise** Boolean operations on register contents: AND, OR, XOR, NOT (complement), and derived selective operations. Unlike arithmetic, there is **no carry between bit positions** — each bit is independent — which makes them simple, fast, and the basis of **bit manipulation** (masking, flags, packing).

#### The catalog and their *purposes*

| Micro-op | RTL | Bitwise effect | Primary use |
|---|---|---|---|
| Complement | `R ← R'` | flip all bits | one's complement; toggling |
| AND | `R ← R ∧ B` | clear where B=0 | **masking** (isolate fields) |
| OR | `R ← R ∨ B` | set where B=1 | **setting** bits/flags |
| XOR | `R ← R ⊕ B` | flip where B=1 | **toggling**; compare; cheap negate-test |
| Selective set | OR with mask | set chosen bits | flags on |
| Selective clear | AND with NOT-mask | clear chosen bits | flags off |
| Selective complement | XOR with mask | toggle chosen bits | flip flags |
| Mask (extract) | AND with field mask | keep a sub-field | parse packed data |
| Insert | clear field (AND) then OR new field | replace a sub-field | build packed words |

#### The three "selective" idioms (memorize — they appear everywhere)

- **Set bits** where mask=1: `R ← R ∨ mask` (OR sets).
- **Clear bits** where mask=1: `R ← R ∧ mask'` (AND with complemented mask clears).
- **Toggle bits** where mask=1: `R ← R ⊕ mask` (XOR flips).

> These are exactly the bit-twiddling idioms in C: `x |= (1<<k)` (set), `x &= ~(1<<k)` (clear), `x ^= (1<<k)` (toggle), `if (x & (1<<k))` (test). The hardware micro-operations and the C idioms are the *same operations* — register-level and language-level views of one thing.

**XOR's special powers:**
- `A ⊕ A = 0` and `A ⊕ 0 = A` → XOR is its own inverse → basis of the **XOR swap** (`a^=b; b^=a; a^=b;` swaps without a temp — cute but rarely worth it) and of **parity** (Topic 10) and lightweight encryption/checksums.
- `A ⊕ B == 0` iff `A == B` → equality test.

#### Masking and field insertion — worked example

Suppose a 16-bit register packs `[ flags(4) | id(8) | mode(4) ]` and you want the `id` field (bits 11:4):
```
mask = 0000 1111 1111 0000   (1s over the id field)
extracted = (R ∧ mask) >> 4   ; AND isolates, shift aligns
```
To **insert** a new 8-bit id without disturbing the others:
```
R ← (R ∧ mask') ∨ (new_id << 4)   ; clear field, then OR in new value
```
This **clear-then-OR insert** is the canonical way to update a sub-field, used constantly in device-register programming (Module V) and protocol parsing.

#### Hardware

A logic unit is just **one gate per bit, per operation**, with a MUX selecting which operation's result feeds the destination — trivially fast (one gate delay), no carry chain. That's why logic ops are often the cheapest instructions and why bit-parallel tricks are so efficient.

#### Real-world analogy

A **stencil (mask)** over a register: AND with the stencil keeps only the holes (isolates a field), OR paints through the holes (sets bits), XOR flips whatever shows through the holes (toggles). The mask decides *which* bits the operation touches, leaving the rest untouched.

#### Trade-offs / applications

- **No carry → no inter-bit dependency → fast and parallel**, the opposite of arithmetic's carry chain.
- **Applications:** flag/status registers, permission bits, packing multiple fields into one word (saving memory/bandwidth), graphics blitting (XOR cursors), hashing, cryptography, and device-control registers where individual bits mean individual hardware functions.

---

### Interview Questions — Topic 20

#### EASY

##### Q20.1 — Which logic op sets bits, which clears, which toggles?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **OR** sets bits (where mask=1), **AND with the complemented mask** clears bits, **XOR** toggles bits (where mask=1). In C: `|=`, `&= ~`, `^=`.

##### Q20.2 — What is `A ⊕ A` and why is it useful?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** `A ⊕ A = 0`. Useful because XOR is its own inverse — basis of parity, equality testing (`A⊕B==0` iff equal), and the XOR swap; also a fast way to zero a register (`xor eax, eax` on x86).

#### MEDIUM

##### Q20.3 — Show how to extract bits 11:4 of a register and then insert a new value there.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Extract: `(R & 0x0FF0) >> 4` — AND with a mask of 1s over the field to isolate it, shift down to align. Insert new 8-bit value `v`: `R = (R & ~0x0FF0) | ((v & 0xFF) << 4)` — **clear** the field with AND of the complemented mask, then **OR** in the shifted, masked new value. This clear-then-OR is the standard field-update idiom (and the reason masks are everywhere in device drivers).

#### HARD

##### Q20.4 — Why are logic micro-operations single-gate-delay fast while arithmetic ones aren't, and what does that imply for instruction latencies and bit-parallel algorithms?
- **Difficulty:** Hard · **Time:** ~3–4 min
- **Answer:** Logic ops are **bitwise independent** — bit i of the result depends only on bit i of the inputs, so there's **no carry chain**; the whole word computes in **one gate delay** in parallel. Arithmetic (add) has a **carry dependency** rippling across bits (Topic 13), so even with CLA it's several gate delays (O(log n)). **Implications:** (1) In an ALU, **logic operations typically have the shortest latency**, so on simple machines they're 1-cycle and never the critical path; the **adder sets the cycle time**. (2) **Bit-parallel algorithms** exploit the free word-wide parallelism of logic ops — e.g., **SWAR** ("SIMD within a register") techniques compute on many sub-fields at once with masks/shifts/XOR; **population count**, **bit reversal**, **Bloom filters**, **bitboards** in chess engines, and crypto permutations all lean on the fact that 64 bitwise operations cost the same as one. (3) It explains idioms like clearing a register via `xor reg,reg` (no operands to read, no carry) being preferred over `mov reg,0`. The deep point: **the absence of inter-bit dependency is a performance asset** the way the *presence* of carry dependency (in addition) is a performance cost — the same dependency-vs-parallelism theme as ripple-vs-CLA and serial-vs-pipelined.
- **Related:** SWAR/SIMD (Module VIII), popcount instructions, CLA carry chains (Topic 13).

##### Further Reading — Topic 20
- Mano, *Computer System Architecture*, Ch. 4.
- Warren, *Hacker's Delight* (the bible of bit-manipulation algorithms).

---

## 21. Shift Micro-operations

### Concept Overview

#### Definition

**Shift micro-operations** move all bits of a register left or right by one (or more) positions. They are the cheapest way to **multiply/divide by powers of two**, to **serialize/deserialize** data, and to **align fields**. Three flavors differ in *what fills the vacated bit and what happens to the shifted-out bit*:

| Type | Direction | Fills vacated bit with | Preserves | Effect on value |
|---|---|---|---|---|
| **Logical shift** | L or R | **0** | nothing | unsigned ×2 / ÷2 |
| **Arithmetic shift** | L or R | left: 0; **right: copy of sign bit** | **sign** | signed ×2 / ÷2 (floor) |
| **Circular (rotate)** | L or R | the bit shifted out the other end | all bits (no loss) | rotation, not scaling |

#### The three types in detail

##### Logical shift (LSL / LSR)

```
Logical Shift Left:   1011 0010  →  0110 0100   (in: 0 on right, top bit lost)
Logical Shift Right:  1011 0010  →  0101 1001   (in: 0 on left, bottom bit lost)
```
- **LSL by k = unsigned multiply by 2ᵏ**; **LSR by k = unsigned divide by 2ᵏ** (toward zero). Used for **unsigned** values and bit packing.

##### Arithmetic shift (ASL / ASR) — the sign-preserving one

```
Arithmetic Shift Right: 1011 0010 (−78) → 1101 1001 (−39)   (in: copy of sign bit '1')
                        0110 0010 (+98) → 0011 0001 (+49)   (in: '0')
```
- **ASR by k = signed divide by 2ᵏ** (floored toward −∞), because replicating the sign bit keeps the number negative. **ASL** = LSL (fill 0 on the right); they differ only on overflow detection.
- **The classic trap:** `−1 >> 1`. Logical: `1111…1 → 0111…1` = a huge positive number (wrong for signed). Arithmetic: `1111…1 → 1111…1` = −1 (correct: ⌊−1/2⌋ = −1). **Use arithmetic shift for signed division by powers of two** — and beware that C's `>>` on negative signed values was historically implementation-defined (now arithmetic in practice/most standards), a real portability footgun.

##### Circular shift / rotate (ROL / ROR)

```
Rotate Left:  1011 0010 → 0110 0101   (top bit wraps to bottom)
Rotate Right: 1011 0010 → 0101 1001   (bottom bit wraps to top)
```
- **No bits lost** — pure permutation. With a **carry flag**, *rotate-through-carry* (RCL/RCR) includes the carry bit in the loop, enabling **multi-word shifts** (shift a number wider than one register by chaining rotates through carry) and is heavily used in **cryptography** (e.g., the rotations in SHA, ChaCha) and **CRC** hardware.

#### Hardware: the barrel shifter

A naïve shifter does one position per clock (slow for large shifts). A **barrel shifter** shifts by **any amount in a single cycle** using a **tree of multiplexers** (log₂n MUX layers, each shifting by a power of two: 1, 2, 4, 8, …). It's a sizeable combinational block but essential for single-cycle variable shifts (and for the *funnel shifter* used in rotates and field extraction). This is the same **MUX-as-selector** idea from Topic 13, scaled up — and another instance of trading area (a MUX tree) for latency (single-cycle shift).

```
Barrel shifter (shift by S, 8-bit): 3 MUX layers
 layer0: shift 0 or 1   (S bit0)
 layer1: shift 0 or 2   (S bit1)
 layer2: shift 0 or 4   (S bit2)
 → any shift 0..7 in one pass
```

#### Real-world analogy

- **Logical shift:** a conveyor belt that drops items off one end and feeds **blanks** in the other.
- **Arithmetic right shift:** same belt, but it **clones the sign tag** at the feed end so the number's "negativeness" isn't lost.
- **Rotate:** a **circular carousel** — items leaving one side **re-enter** the other; nothing is lost.

#### Trade-offs / applications

- **Shift vs multiply/divide:** shifts are far cheaper than a multiplier/divider, so compilers replace `×2ᵏ`/`÷2ᵏ` (and `% 2ᵏ` via AND mask) with shifts — a fundamental optimization. But this only works for **powers of two**, and signed division by shifting needs care (rounding toward −∞ vs toward 0 differs from `/`'s truncation, so compilers add correction for negative operands).
- **Applications:** address scaling (`base + index*4` via shift), serial I/O (UART/SPI shift registers — Module V), Booth/restoring algorithms (above), big-integer arithmetic (rotate-through-carry), hashing and crypto (rotations), graphics (bit-plane shifts).

---

### Interview Questions — Topic 21

#### EASY

##### Q21.1 — What's the difference between logical and arithmetic right shift?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Logical right shift** fills the vacated MSB with **0** (for unsigned values). **Arithmetic right shift** fills it with a **copy of the sign bit**, preserving the sign so it correctly divides a **signed** number by 2 (floored). They produce different results for negative numbers.

##### Q21.2 — How do you multiply by 16 and divide an unsigned value by 8 using shifts?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** ×16 = **shift left by 4** (`<< 4`); unsigned ÷8 = **logical shift right by 3** (`>> 3`).

#### MEDIUM

##### Q21.3 — Why is `(-1) >> 1` dangerous, and which shift gives the "right" answer?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** −1 is all 1s (`111…1`). A **logical** right shift gives `011…1` — a large **positive** number, wrong for signed division. An **arithmetic** right shift gives `111…1` = −1, which matches ⌊−1/2⌋ = −1. So you must use **arithmetic shift for signed** values. In C, `>>` on signed negatives was historically implementation-defined (most compilers do arithmetic; C++20/modern C nail it down), so portable code either uses unsigned types deliberately or avoids relying on the behavior.

##### Q21.4 — What is a rotate-through-carry and why is it useful?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Rotate-through-carry (RCL/RCR) includes the **carry flag** as an extra bit in the rotation loop. It's useful for **multi-word (multi-register) shifts**: you shift the low word normally (the bit shifted out goes into carry), then rotate-through-carry the high word so the carry bit enters it — chaining arbitrary-width shifts across registers. Also used in some cryptographic and serialization routines.

#### HARD

##### Q21.5 — Explain a barrel shifter and why compilers prefer shifts to multiply/divide — including the catch for signed division.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** A **barrel shifter** performs a shift/rotate by **any amount in one cycle** using **log₂n layers of MUXes**, each layer optionally shifting by a fixed power of two (1, 2, 4, …); the shift amount's bits select each layer, so any 0..n−1 shift composes in one combinational pass. It's larger than a 1-bit shifter but avoids the n-cycle serial alternative — the familiar **area-for-latency** trade. **Why compilers prefer shifts:** a shift is one fast combinational op (often 1 cycle, never the critical path), whereas **multiply** is several cycles and **divide** is many cycles (Q19.4) — so `x * 8` becomes `x << 3`, `x / 16` becomes `x >> 4`, and `x % 8` becomes `x & 7`. **The signed catch:** integer division **truncates toward zero**, but **arithmetic right shift floors toward −∞**. For negative `x`, `x >> 3` ≠ `x / 8` (e.g., `−1 >> 3 = −1` but `−1 / 8 = 0`). So compilers, when replacing **signed** division by a power of two, insert a **bias/correction** (add `(2ᵏ − 1)` to negative operands before shifting, or use conditional rounding) to match `/`'s truncation semantics — `(x + ((x >> 31) & 7)) >> 3` style code. This is why decompiled "divide by 8" often looks like mysterious add-shift sequences. The lesson: **strength reduction (replacing expensive ops with cheap ones) must preserve exact semantics**, and signedness is where it bites.
- **Common mistake:** Assuming `x / 2ᵏ` is always just `x >> k`. True for unsigned; for signed it needs correction for negatives.
- **Related:** Strength reduction (compilers), Booth's algorithm and division (above), funnel shifters, SIMD shifts (Module VIII).

##### Further Reading — Topic 21
- Mano, *Computer System Architecture*, Ch. 4.
- Warren, *Hacker's Delight*, Ch. on division by constants & shifts.
- Harris & Harris, *Digital Design and Computer Architecture* (barrel shifter design).

---

You now have the full **digital-logic-to-micro-operations layer (Topics 11–21)**: Boolean algebra and Shannon's switching insight; gates and NAND/NOR universality; combinational blocks with the **carry-lookahead adder fully built**; sequential logic with flip-flop timing, the **f_max critical-path formula** (the seed of pipelining), and metastability; **RTL** notation and its concurrency semantics; bus architecture and arbitration; memory transfer (MAR/MDR and latency hiding); the three micro-operation families (**arithmetic / logic / shift**); and the deferred **Booth, restoring, and non-restoring** dry-runs.

These two modules together are the **vocabulary of the datapath**. From here, every higher topic is "control + datapath orchestrated to execute instructions."

**Up next:**

- **Module III — Basic Computer Organization & Control (Topics 22–27):** the basic computer model, instruction codes and the instruction cycle (fetch–decode–execute written in the RTL you just learned), the **timing & control unit**, and the great **hardwired vs microprogrammed control** showdown — which leads directly into RISC vs CISC later.

> *"Simplicity is prerequisite for reliability."* — **Edsger Dijkstra**, *EWD498* (1975). Watch this principle become the central argument of control-unit design (hardwired's lean speed vs microcode's flexible complexity) and, later, of the entire RISC revolution.

---
---

## Continuation (Part 3)

---

## Navigation

| ◀ Previous | Up | Next ▶ |
|---|---|---|
| [Module I — Foundations & Data Representation](module-1-foundations-and-data-representation.md) | [Index](00-index.md) | [Module III — Basic Computer Organization & Control](module-3-basic-computer-organization-and-control.md) |
