> **[◀ Index](00-index.md)** · Module **III of X** · **Prev:** [Module II](module-2-digital-logic-to-microoperations.md) · **Next:** [Module IV](module-4-instruction-set-architecture.md)

---

# MODULE III — BASIC COMPUTER ORGANIZATION & CONTROL

> **Where we are.** Modules I–II gave us data representation, gates, registers, RTL, buses, and micro-operations. Now we assemble them into a *complete, programmable computer* and answer the question that defines the CPU: **how does a machine fetch a binary instruction from memory and turn it into the right sequence of micro-operations?** We use Morris Mano's **basic computer** — a deliberately minimal 16-bit machine — because it is small enough to understand *completely* yet contains every essential idea (registers, instruction formats, the fetch–decode–execute cycle, and both styles of control unit). Master this one toy machine and every real CPU becomes "this, but wider and overlapped."

---

## 22. Basic Computer Organization

### Concept Overview

#### Definition and why a "basic computer"

The **basic computer** (Mano) is a pedagogical 16-bit stored-program machine with **4096 words × 16 bits** of memory (so a **12-bit address**, 2¹² = 4096), one accumulator, and a tiny instruction set. Its value is *completeness*: unlike a real CPU (billions of transistors), you can hold the *entire* machine in your head and trace every wire. Everything in Modules IV–VII is a generalization of it.

#### The register set (memorize this table — it is the machine)

| Register | Bits | Name | Role |
|---|---|---|---|
| **AC** | 16 | Accumulator | the working register; arithmetic/logic results land here |
| **DR** | 16 | Data Register | holds the memory **operand** just read/to be written |
| **AR** | 12 | Address Register | holds the **address** for memory access (→ address bus) |
| **PC** | 12 | Program Counter | address of the **next** instruction |
| **IR** | 16 | Instruction Register | holds the **current** instruction being executed |
| **TR** | 16 | Temporary Register | scratch for the control unit |
| **INPR** | 8 | Input Register | byte from input device |
| **OUTR** | 8 | Output Register | byte to output device |
| **SC** | 4 | Sequence Counter | generates timing signals T0..T15 (control, not programmer-visible) |
| **E** | 1 | Extended carry (flip-flop) | carry-out / extra bit for AC (shifts, add) |
| **I** | 1 | Indirect-mode flip-flop | addressing mode of current instruction |

> Note the **12-bit AR/PC vs 16-bit data registers**: addresses span 4096 words (12 bits) while data words are 16 bits. This asymmetry — *address width ≠ data width* — is universal and is exactly Topic 17's "address-bus width sets the address space, data-bus width sets the word size."

#### The single-bus organization (how it all connects)

Mano's basic computer wires every register to **one common bus** (Topic 17) selected by a 3-bit select code, plus the ALU (around AC) and memory. One transfer source drives the bus per clock:

```
                 ┌──────────────── COMMON BUS (16 bits) ──────────────┐
                 │      ▲       ▲      ▲      ▲      ▲      ▲          │
   select(S2S1S0)│      │       │      │      │      │      │          │
        ┌────────┴─┐  ┌─┴─┐  ┌──┴─┐  ┌─┴─┐  ┌─┴─┐  ┌─┴──┐  ┌┴───┐      │
 Memory │ M[AR]    │  │ AR│  │ PC │  │ DR│  │ AC│  │ IR │  │ TR │      │
        └──────────┘  └───┘  └────┘  └───┘  └───┘  └────┘  └────┘      │
              ▲                          ▲     ▲                       │
              │ addr from AR             │     │ ALU (add/and/etc.)    │
              └──────────────────────────┘     └───────────────────────┘
   (only ONE source drives the bus per clock; destinations load from it)
```

The ALU sits at the AC: it takes AC and DR (or INPR) and writes AC, also setting **E**. This is the literal hardware behind the micro-operations of Topics 19–21.

#### Real-world analogy

The basic computer is a **single-room workshop with one workbench (AC), one delivery slot to the warehouse (AR/DR ↔ memory), a clipboard holding the current job (IR), and a to-do list pointer (PC)** — connected by **one shared aisle (the bus)** so only one item moves at a time. It's slow and serial, but you can watch every motion. Real CPUs are factories with many aisles and many benches working at once; the *operations* are the same.

#### Trade-offs / applications

- **Single bus → simplicity but serialization:** many micro-operations that *could* be parallel must be split across cycles (Topic 16's structural limit). Real CPUs add buses/ports to parallelize.
- **One accumulator → simple but a bottleneck:** every result funnels through AC (an "accumulator architecture"). Modern ISAs have many general-purpose registers (Module IV) precisely to avoid this serialization and to expose parallelism.
- **Applications:** the basic computer is the conceptual core of every CPU exam, GATE control-unit questions, and the mental model you extend when reasoning about pipelines and out-of-order machines.

---

### Interview Questions — Topic 22

#### EASY

##### Q22.1 — Why is the address register 12 bits while the data register is 16 bits?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Memory is 4096 = 2¹² words, so an **address** needs 12 bits (AR, PC). Each word is 16 bits wide, so **data** registers (DR, AC, IR, TR) are 16 bits. Address width ↔ address space; data width ↔ word size — independent quantities.

##### Q22.2 — What is the accumulator (AC) and why is the machine called an "accumulator architecture"?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** AC is the single working register where arithmetic/logic results accumulate. The machine is an "accumulator architecture" because **one implicit register (AC) is an operand and the destination of most operations**, so instructions need only specify a memory address (the other operand is always AC) — compact encoding, but everything serializes through AC.

#### MEDIUM

##### Q22.3 — On a single-bus machine, why can't `DR ← M[AR]` and `AC ← AC + DR` happen in the same clock?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** `DR ← M[AR]` drives the bus with the **memory output** to load DR. `AC ← AC + DR` needs **DR's contents** as an ALU input — but DR only gets its new value *at the clock edge ending this cycle*, so the addition would use the **old** DR. Also both want bus/ALU resources in a conflicting way. Hence they're sequenced across two cycles (e.g., ADD uses T4 to load DR, T5 to add) — a direct consequence of the single-bus, one-transfer-per-cycle limit (structural hazard, Topic 16).

#### HARD

##### Q22.4 — How does the accumulator-architecture bottleneck motivate the register-rich designs of modern ISAs?
- **Difficulty:** Hard · **Time:** ~3–4 min
- **Answer:** With a single AC, **every** computation reads and writes AC, so independent operations cannot proceed in parallel and intermediate values must be repeatedly stored to and loaded from memory (slow, memory-traffic-heavy). Modern ISAs provide **many general-purpose registers** (e.g., 16 in x86-64, 31 in ARMv8/RISC-V) so that: (1) multiple **independent** values live in registers simultaneously, exposing **instruction-level parallelism** the hardware can exploit (Module VII); (2) the compiler can keep hot variables in registers, slashing memory traffic (register allocation); and (3) out-of-order engines **rename** these architectural registers onto a larger physical file to break false dependencies. The single AC is the *minimal* case; the whole history of ISA design (accumulator → register → load/store RISC) is about **widening the working set the CPU can juggle at once**. The trade-off is encoding cost — more registers means more bits per instruction to name them — which interacts with instruction-format design (Module IV).
- **Related:** Register-reference vs memory-reference instructions (Topic 23), ISA evolution & register renaming (Modules IV, VII).

##### Further Reading — Topic 22
- Mano, *Computer System Architecture*, Ch. 5 (Basic Computer Organization and Design).

---

## 23. Instruction Codes

### Concept Overview

#### Definition

An **instruction code** is the binary pattern that encodes an operation and its operands. In the basic computer it's a **16-bit word** split into fields. The *format* — how those 16 bits are carved into opcode, mode, and address — is the contract between the programmer/compiler and the control unit. (This topic is the seed of the full **instruction-format** discussion in Module IV.)

#### The basic computer's instruction format

```
 15 14 13 12 11 ............................ 0
 ┌──┬───────┬─────────────────────────────────┐
 │ I│ opcode│            address                │
 └──┴───────┴─────────────────────────────────┘
   1    3                  12 bits
```
- **Bit 15 = I** (addressing **mode**): 0 = direct, 1 = indirect (for memory-reference instructions).
- **Bits 14–12 = opcode** (3 bits → 8 codes).
- **Bits 11–0 = address** (12-bit operand address).

#### Three instruction *types* from one format (an elegant encoding trick)

With only a 3-bit opcode you'd expect 8 instructions. Mano gets **25** by overloading opcode `111`:

| Type | Condition | What bits 11–0 mean | # instr |
|---|---|---|---|
| **Memory-reference (MRI)** | opcode = 000–110 | a memory **address** | 7 |
| **Register-reference** | opcode = 111, **I = 0** | a **register operation** code (one-hot bits) | 12 |
| **Input/Output** | opcode = 111, **I = 1** | an **I/O operation** code | 6 |

So `111` is an **escape code**: it says "this isn't a memory instruction; the low bits *are* the operation." This is the same idea real ISAs use for extension/prefix opcodes — a finite opcode space stretched by escaping.

##### The 7 memory-reference instructions

| Opcode | Mnemonic | Operation |
|---|---|---|
| 000 | **AND** | AC ← AC ∧ M[addr] |
| 001 | **ADD** | AC ← AC + M[addr], E ← carry |
| 010 | **LDA** | AC ← M[addr] (load) |
| 011 | **STA** | M[addr] ← AC (store) |
| 100 | **BUN** | PC ← addr (branch unconditional) |
| 101 | **BSA** | M[addr] ← PC, PC ← addr+1 (branch & save return — subroutine call!) |
| 110 | **ISZ** | M[addr] ← M[addr]+1; if result = 0, skip next (PC←PC+1) |

> **BSA is the whole subroutine mechanism in one instruction** (Module IV): it stores the return address at `addr` and jumps to `addr+1`. Return is `BUN addr` indirect. Primitive, but it's exactly *call/return* before stacks.

##### Register-reference (opcode 111, I=0) — one-hot operation bits

Each of the low 12 bits selects an operation on AC/E: **CLA** (clear AC), **CLE** (clear E), **CMA** (complement AC), **CME**, **CIR/CIL** (circular shift right/left through E), **INC** (increment AC), **SPA/SNA/SZA/SZE** (skip on positive/negative/zero AC / zero E), **HLT** (halt). These are pure Topic 19–21 micro-operations exposed as instructions.

##### I/O (opcode 111, I=1)

**INP** (input → AC), **OUT** (AC → output), **SKI/SKO** (skip on input/output flag), **ION/IOF** (interrupt on/off). The hooks for Module V.

#### Direct vs indirect addressing (the I bit)

```
Direct  (I=0):  effective address = bits 11-0           ; operand at M[addr]
Indirect(I=1):  effective address = M[bits 11-0]         ; operand at M[M[addr]]
```
Indirect adds a level of pointer dereference — enabling pointers and arrays — at the cost of an **extra memory read** (an extra cycle at T3). This is the embryo of the **addressing modes** of Module IV.

#### Real-world analogy

The instruction word is a **pre-printed form**: a checkbox (I) for "is this address a P.O. box that forwards?" (indirect), a 3-bit "department code" (opcode), and a 12-digit "locker number" (address). And department `111` is the special form that says "ignore the locker number — the rest of this form *is* the request."

#### Trade-offs / applications

- **Opcode width vs instruction count:** 3 opcode bits is stingy; the `111`-escape trick recovers expressiveness without widening the word — the perennial **encoding density vs decode complexity** trade-off that dominates ISA design (CISC's variable-length encoding is this trick taken to the extreme; Module VIII).
- **Indirect addressing:** flexibility (pointers) vs latency (extra memory access) and a security/complexity cost.
- **Applications:** every machine-code program is a stream of such encoded words; assemblers translate mnemonics into them; disassemblers reverse it.

---

### Interview Questions — Topic 23

#### EASY

##### Q23.1 — How does a 3-bit opcode encode 25 instructions?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Opcodes 000–110 give **7 memory-reference** instructions. Opcode **111 is an escape**: with I=0 the low bits encode **12 register-reference** ops; with I=1 they encode **6 I/O** ops. Total 7+12+6 = 25, from 3 opcode bits plus the I bit and operand-field reuse.

##### Q23.2 — What's the difference between direct and indirect addressing here?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Direct (I=0): the operand is at the address in bits 11–0. Indirect (I=1): bits 11–0 point to a memory word that *contains* the operand's address (one extra dereference, one extra memory cycle).

#### MEDIUM

##### Q23.3 — Explain how BSA implements a subroutine call and how return works.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** `BSA addr` does `M[addr] ← PC` (save the **return address** — the address after the call — into the first word of the subroutine) and `PC ← addr + 1` (jump to the subroutine body, which starts one word after the saved return address). To **return**, the subroutine ends with an **indirect BUN addr** (`PC ← M[addr]`), jumping back to the saved return address. This is call/return *without a stack* — which is why it **can't handle recursion or reentrancy** (a second call overwrites the single saved return slot), motivating stack-based calling conventions (Module IV).

#### HARD

##### Q23.4 — The `111` escape code lets a tiny opcode field address many operations. Connect this to how real ISAs (x86, ARM, RISC-V) manage their opcode space, with the trade-offs.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** The `111`-escape is **opcode-space extension**: when the primary opcode field is exhausted, designate one codepoint as "look further" and use other bits to disambiguate. Real ISAs do exactly this at scale:
  - **x86 (CISC):** uses **prefix bytes** and multi-byte opcode **escape maps** (`0F`, `0F 38`, etc.) plus a ModR/M byte, giving a huge, dense, *variable-length* encoding. Trade-off: maximal code density and extensibility but **brutal decode complexity** (variable length, prefixes) — the front-end cost we noted in Module I.
  - **ARMv8 / RISC-V (RISC):** **fixed-length** (32-bit; RISC-V also 16-bit compressed) with regular field positions. They carve the opcode space into **major opcode + funct fields** (RISC-V's `opcode`/`funct3`/`funct7`) — a structured escape that keeps decode trivial and parallel, at the cost of some density and a finite, carefully-budgeted encoding space (RISC-V reserves opcode regions for extensions). Trade-off: simple, fast, parallel decode (decode N instructions at once because boundaries are known) vs less density and occasional encoding pressure.
  The universal tension is **encoding density & extensibility (favoring escapes/variable length) vs decode simplicity & parallelism (favoring fixed, regular formats)** — the technical heart of the RISC/CISC debate (Module VIII). Mano's single `111` escape is the smallest possible instance of a decision every ISA designer wrestles with forever.
- **Related:** Instruction formats (Module IV), RISC vs CISC, fixed vs variable length decode (Module VIII).

##### Further Reading — Topic 23
- Mano, *Computer System Architecture*, Ch. 5.
- RISC-V Unprivileged ISA Specification (opcode map, funct fields).

---

## 24. Instruction Cycle

### Concept Overview

#### Definition

The **instruction cycle** is the repeating sequence the CPU executes for *every* instruction: **Fetch → Decode → (fetch operand) → Execute**, then repeat. In the basic computer it is expressed as **RTL micro-operations sequenced by timing signals T0, T1, T2, …** (from the sequence counter SC) — making it the perfect payoff for Module II's RTL.

#### The cycle as RTL (read this slowly — it's the heartbeat of the machine)

##### Fetch and decode (common to all instructions)

```
T0:  AR ← PC                         ; address register gets next-instruction address
T1:  IR ← M[AR],  PC ← PC + 1         ; read instruction; advance PC (concurrent!)
T2:  D0..D7 ← decode IR(14-12),       ; decode the opcode
     AR ← IR(11-0),  I ← IR(15)        ; extract address field and mode bit
```
At T2 the opcode decoder lights up exactly one of D0..D7 (D7 means opcode=111).

##### T3 — branch by instruction type (the decision point)

```
D7' I  T3:  AR ← M[AR]                 ; INDIRECT memory-ref: dereference once
D7' I' T3:  (nothing)                  ; DIRECT memory-ref: AR already correct
D7  I' T3:  execute REGISTER-reference instruction, SC ← 0
D7  I  T3:  execute I/O instruction,   SC ← 0
```
- If it's a **register-reference or I/O** instruction (D7=1), it **executes entirely at T3** in one cycle and resets SC (back to T0). These are fast.
- If it's a **memory-reference** instruction (D7=0), T3 only handles indirection; the actual execute happens at T4+ (below).

##### T4–T6 — memory-reference execution (one row per opcode)

```
AND: D0 T4: DR ← M[AR];  D0 T5: AC ← AC ∧ DR, SC ← 0
ADD: D1 T4: DR ← M[AR];  D1 T5: AC ← AC + DR, E ← Cout, SC ← 0
LDA: D2 T4: DR ← M[AR];  D2 T5: AC ← DR, SC ← 0
STA: D3 T4: M[AR] ← AC, SC ← 0
BUN: D4 T4: PC ← AR, SC ← 0
BSA: D5 T4: M[AR] ← PC, AR ← AR+1;  D5 T5: PC ← AR, SC ← 0
ISZ: D6 T4: DR ← M[AR];  D6 T5: DR ← DR+1;  D6 T6: M[AR] ← DR,
            if (DR=0) PC ← PC+1, SC ← 0
```

> **Observe the variable cycle count:** a register-reference instruction finishes at **T3** (4 clocks total incl. fetch), STA/BUN at **T4**, ADD/LDA/AND/BSA at **T5**, ISZ at **T6**. **Instructions take different numbers of cycles** — the origin of the concept of **CPI (cycles per instruction)** (Module VIII) and the reason CISC instructions vary so wildly in cost. This single observation underlies all performance math later.

```
        ┌──────── FETCH ────────┐ ┌─ DECODE ─┐ ┌──── EXECUTE ────┐
  ──►  T0: AR←PC   T1: IR←M[AR]    T2: decode    T3..T6: per-opcode  ──┐
       ▲           PC←PC+1                                            │
       └──────────────────── SC←0 restarts the cycle ◄───────────────┘
```

#### The interrupt cycle (a third phase)

A real cycle is **Fetch → Execute → (check interrupt)**. If an interrupt is pending (and enabled), instead of fetching the next instruction the CPU runs an **interrupt cycle**: save PC (e.g., to address 0), disable interrupts, and branch to the handler (Module V details this). Mano models it with an interrupt flip-flop R: `R: AR ← 0, M[AR] ← PC, PC ← 1, R ← 0, IEN ← 0`. This is the seed of all exception/interrupt handling.

#### Real-world analogy

A worker repeatedly: (1) **walks to the in-tray and reads the next job slip** (fetch, advancing the "next slip" pointer), (2) **figures out what kind of job it is** (decode), and (3) **does it** — a quick job (register op) takes one step, a job needing a part from the warehouse (memory op) takes a few extra trips. Between jobs they **glance at the emergency phone** (interrupt check) and, if it's ringing, drop everything to handle it, noting where they left off.

#### Trade-offs / applications

- **Serial, one-instruction-at-a-time:** the basic cycle completes each instruction before starting the next — wasting the fetch hardware during execute and vice versa. **Pipelining** (Module VII) overlaps these phases across instructions — *the* single biggest performance idea, and it only makes sense once you've seen the non-overlapped cycle here.
- **Variable cycle counts → CPI:** motivates performance equations (Module VIII) and influenced the RISC goal of (near) one-cycle execution.
- **Applications:** this fetch–decode–execute loop is *every* CPU's core; debuggers single-step it; the program counter is its bookmark.

---

### Interview Questions — Topic 24

#### EASY

##### Q24.1 — List the phases of the instruction cycle.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Fetch → Decode → (operand fetch) → Execute**, with an **interrupt check** between cycles. Repeats indefinitely.

##### Q24.2 — Why is PC incremented during T1 (fetch), not later?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Because by T1 the instruction's address is already safely in AR, so PC can be advanced to point at the **next** instruction immediately. Doing it early (concurrently with the fetch read) costs nothing extra and leaves PC correct for the next cycle; branches later **overwrite** PC if they need to redirect.

#### MEDIUM

##### Q24.3 — Trace why ISZ takes more cycles than LDA, and what each cycle does.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** **LDA** (T0–T5): fetch (T0,T1), decode (T2), indirection check (T3), `DR←M[AR]` (T4), `AC←DR` (T5) — done. **ISZ** (T0–T6): same fetch/decode/T3, then `DR←M[AR]` (T4), `DR←DR+1` (T5, the increment), `M[AR]←DR` and conditional `PC←PC+1` (T6, the write-back + skip test). ISZ does a **read-modify-write plus a conditional skip**, which is three execute steps vs LDA's two — hence one extra cycle. This is why different instructions have different **CPI**.

##### Q24.4 — How does the control distinguish, at T3, between a register-reference instruction and an indirect memory-reference?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** By the decoded opcode bit **D7** and the **I** bit. `D7=1, I=0` → register-reference (execute at T3, SC←0). `D7=1, I=1` → I/O (execute at T3). `D7=0, I=1` → indirect memory-ref (`AR←M[AR]` at T3, execute continues at T4+). `D7=0, I=0` → direct memory-ref (nothing at T3, execute at T4+). So the **same timing signal T3 triggers different micro-operations depending on D7 and I** — exactly how control logic is built (Topic 26).

#### HARD

##### Q24.5 — The basic computer executes one instruction fully before fetching the next. Identify every form of hardware under-utilization this causes and how pipelining addresses each.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** In the serial cycle, at any instant **only one functional stage is active**:
  - During **fetch** (T0–T2), the ALU/AC datapath sits idle.
  - During **execute** (T4+), the instruction-fetch path (memory read of instructions, PC increment) sits idle.
  - The **memory port** is used in bursts (fetch read, then maybe operand read/write) with idle gaps.
  So each piece of hardware works a fraction of the time → low **throughput** (instructions/second), even though **latency** per instruction is "fine." **Pipelining** (Module VII) fixes this by **overlapping the phases of *different* instructions**: while instruction *n* executes, instruction *n+1* is decoded and *n+2* is fetched — so fetch, decode, and execute hardware are *all busy every cycle*. Ideal speedup ≈ number of stages. The cost is new problems that don't exist in the serial machine: **structural hazards** (two instructions wanting the same resource — e.g., the single memory port for fetch and data, which motivates the **split I/D cache** = modified Harvard, Module I), **data hazards** (instruction *n+1* needs *n*'s result before it's written — solved by forwarding/stalls), and **control hazards** (a branch like BUN/BSA changes PC, so the already-fetched next instructions are wrong — solved by branch prediction, Module VII). The serial basic computer has *none* of these hazards precisely *because* it doesn't overlap — which is exactly why studying it first makes the hazards comprehensible: **every pipeline hazard is the price of curing a specific under-utilization seen here.**
- **Common mistake:** Conflating latency and throughput. Pipelining barely improves (often slightly worsens) single-instruction latency; it dramatically improves throughput.
- **Related:** Pipelining, hazards (Module VII); CPI and performance equations (Module VIII); split caches (Module I/VI).

##### Further Reading — Topic 24
- Mano, *Computer System Architecture*, Ch. 5 (instruction cycle, RTL of each instruction).
- Patterson & Hennessy, *COD*, Ch. 4 (single-cycle then pipelined datapath — the direct sequel).

---

## 25. Timing and Control Unit

### Concept Overview

#### Definition and role

The **control unit (CU)** is the part of the CPU that **generates control signals** — the load enables, bus selects, ALU operation codes, read/write strobes — that drive the datapath through the right micro-operations at the right clock, for the instruction in IR. If the datapath is the orchestra, the CU is the **conductor**: it produces no music itself but determines *who plays what, when*. **Timing** refers to how the CU sequences these signals across clock cycles.

#### The timing source: sequence counter + decoder

The basic computer's timing comes from a **4-bit sequence counter (SC)** feeding a **4×16 decoder** that produces mutually exclusive timing signals **T0, T1, …, T15** — exactly one active per clock:

```
   clock ─► [ SC (4-bit counter) ] ─► [ 4×16 decoder ] ─► T0,T1,...,T15 (one-hot)
                  ▲                                          │
            SC←0 (clear) or SC←SC+1 (increment)              ▼
            decided by control logic         control logic uses Ti × Di × (flags) → signals
```
- SC **increments** each clock (advancing T0→T1→T2→…) and is **cleared (SC←0)** by the control logic when an instruction finishes (returning to T0). That `SC←0` is why register-reference instructions restart the cycle right after T3, while ISZ runs to T6.

#### How a control signal is born

A control signal is a **Boolean function of timing signals (Ti), decoded opcodes (Di), the mode bit (I), and status flags (E, AC sign, etc.)**. Example — the load-enable for AR comes from *every* micro-operation that writes AR:

```
LD(AR) = R'T0 + R'T2 + (D7' I T3)        ; T0: AR←PC; T2: AR←IR(11-0); T3 indirect: AR←M[AR]
                                          ; (R' = not in interrupt cycle)
```
The control unit is, in essence, a big block of combinational logic computing dozens of such expressions, plus the SC sequencer — i.e., a **finite state machine** (Topic 14) whose state is (SC, IR, flags).

#### Two ways to build the CU (the headline of this module)

1. **Hardwired control (Topic 26):** implement those Boolean expressions directly in **fixed gates/PLA** + the SC. Fast, but rigid.
2. **Microprogrammed control (Topic 27):** store the control-signal patterns as **microinstructions in a control memory (ROM)** and step through them. Flexible, but slower.

These are the two great schools of control design, and the choice ripples all the way up to **RISC (hardwired) vs CISC (microcoded)** (Module VIII).

#### Real-world analogy

The CU is a **player-piano mechanism**. Hardwired control is a **music box** — the tune is fixed in a metal cylinder's pins (gates): fast, cheap, but to change the song you re-machine the cylinder. Microprogrammed control is a **player piano reading a paper roll** (control memory): to change or add a song, you just swap the roll — slower (reading the roll adds a step) but wonderfully flexible.

#### Trade-offs / applications

- **Speed vs flexibility** is the eternal CU trade-off (quantified in Topic 26–27's comparison).
- The CU's complexity scales with the **instruction set's complexity** — simple, regular ISAs (RISC) yield small fast hardwired CUs; rich, irregular ISAs (CISC) historically needed microcode to be tractable.
- **Applications:** every CPU has a CU; modern x86 chips use a *hybrid* — hardwired/decoder logic for common simple instructions and a **microcode ROM/sequencer** for complex or rare ones (and for patchable **microcode updates** that fix CPU bugs in the field, e.g., the Spectre/Meltdown-era patches).

---

### Interview Questions — Topic 25

#### EASY

##### Q25.1 — What does the control unit do, and what does it *not* do?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** It **generates the control signals** (load enables, bus selects, ALU op, read/write) that steer the datapath through micro-operations in the correct order/timing. It does **not** itself store or compute the program's data — that's the datapath (registers/ALU/memory). Conductor, not musician.

##### Q25.2 — What produces the timing signals T0..T15?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** A **sequence counter (SC)** that increments each clock, feeding a **decoder** that asserts exactly one Ti at a time. Clearing SC (SC←0) restarts at T0.

#### MEDIUM

##### Q25.3 — Why is the control unit fundamentally a finite state machine?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Its behavior each cycle depends on **state** (the sequence counter value, the instruction in IR, and status flags) and **inputs** (the instruction bits, flags), producing **outputs** (control signals) and a **next state** (SC←SC+1 or SC←0, possibly a branch). State + next-state logic + output logic = an FSM (Topic 14). Hardwired control realizes this FSM in gates; microprogrammed control realizes it as a sequence of stored microinstructions — two implementations of the same state machine.

#### HARD

##### Q25.4 — Derive the control expression for a signal, e.g., when PC is loaded, and explain how status flags enter control.
- **Difficulty:** Hard · **Time:** ~3–4 min
- **Answer:** PC is written by several micro-operations: BUN (`D4T4: PC←AR`), BSA (`D5T5: PC←AR`), ISZ's conditional skip (`D6T6` when DR=0: `PC←PC+1`), the fetch increment (`T1: PC←PC+1`), interrupt return paths, and skip instructions (register-reference SPA/SNA/SZA/SZE). So the **load-PC** and **increment-PC** controls are ORs of these terms, e.g. (schematically):
  ```
  PC_load  = D4 T4 + D5 T5 + (interrupt term) ...
  PC_incr  = R'T1 + D6 T6 (DR=0) + (register-ref skip terms) ...
  ```
  **Status flags enter as additional ANDed conditions** on the timing/opcode terms: ISZ's `PC←PC+1` is gated by `(DR=0)`; a `SPA` (skip if positive) contributes `D7 I' T3 · B(...) · AC(15)'` (AC sign bit = 0). Thus control signals are **products of (timing × decoded-opcode × mode × flags) summed over all micro-operations that assert them** — a textbook two-level (AND-OR / PLA) Boolean function (Topic 11). This is *literally* how a hardwired CU is built (Topic 26): enumerate every micro-operation that drives each control line, write the sum-of-products, minimize, and synthesize. The dependence on flags (AC sign, zero, E, DR=0) is how **conditional control flow** (branches/skips) is implemented in hardware — the flags computed by arithmetic micro-operations (Topic 19) feed straight back into the control logic.
- **Related:** Hardwired control (Topic 26), status flags (Topic 19), Boolean minimization (Topic 11), conditional branches (Module IV).

##### Further Reading — Topic 25
- Mano, *Computer System Architecture*, Ch. 5 & 7 (timing & control, microprogramming).

---

## 26. Hardwired Control Unit

### Concept Overview

#### Definition

A **hardwired control unit** implements the control logic as **fixed combinational circuitry** — gates, decoders, and a sequence counter — directly computing each control signal as a Boolean function of (timing, opcode, mode, flags), exactly as derived in Topic 25. "Hardwired" = the control behavior is *literally wired into the gates*; changing the instruction set means **redesigning the circuit**.

#### Components

```
        ┌──────────────────────────────────────────────┐
  IR ──►│ 3×8 opcode decoder ──► D0..D7                  │
        │                                                │
  SC ──►│ 4×16 timing decoder ──► T0..T15                │──► CONTROL SIGNALS
flags─► │                                                │    (LD(AR), bus-sel,
  I  ──►│      CONTROL LOGIC GATES (AND-OR / PLA)         │     ALU op, R/W, SC clear...)
        │      = Σ (Ti · Dj · mode · flag) per signal     │
        └──────────────────────────────────────────────┘
                 ▲ next-state: SC←SC+1 or SC←0
```
The "control logic gates" are a two-level (or multi-level) network — often a **Programmable Logic Array (PLA)** — that realizes the sum-of-products for every control line. The SC + decoder provide the sequencing (the FSM's state).

#### Mechanism — design procedure (this is an exam procedure)

1. **Write the RTL** for every instruction's micro-operations across timing steps (Topic 24).
2. **For each control signal**, collect *every* (Ti, Dj, flags) term where it must be asserted.
3. **Form the sum-of-products** expression for that signal.
4. **Minimize** (K-map / Boolean algebra, Topic 11) to reduce gates/delay.
5. **Synthesize** into gates/PLA; wire the SC sequencer (increment vs clear logic).

This is a *direct* translation from RTL to gates — no stored program, no lookup.

#### Why it's fast (and rigid)

Because a control signal is just a few gate delays from the inputs (timing/opcode/flags), hardwired control is **as fast as combinational logic allows** — no memory access in the control path. But that same directness makes it **inflexible**: adding/altering an instruction means re-deriving expressions, re-minimizing, and **re-fabricating the chip**. For a small, stable ISA (RISC!) this is a fantastic trade; for a large, evolving, irregular ISA (CISC) it becomes a combinational nightmare.

#### Real-world analogy

A **mechanical music box**: the song is encoded in the physical pins on a rotating cylinder. Playback is instantaneous and reliable (no "reading" step), but the song is *frozen in metal* — a new tune requires machining a new cylinder. Hardwired control is logic "machined" into silicon.

#### Trade-offs / applications

- **Pros:** **fastest** control (critical for high clock speeds), minimal control-path latency, area-efficient for **small/regular** instruction sets.
- **Cons:** **inflexible** (ISA changes → redesign), **hard to design/debug** for complex ISAs (the SOP expressions explode), no field patching.
- **Applications:** **RISC processors** (ARM, MIPS, RISC-V, SPARC) overwhelmingly use hardwired control because their **simple, regular, fixed-length** instructions yield compact, fast control logic — this is a *core enabler* of the RISC performance story (Module VIII). Modern x86 uses hardwired decoders for the common simple instructions and microcode only for the complex tail.

---

### Interview Questions — Topic 26

#### EASY

##### Q26.1 — What does "hardwired" mean for a control unit?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** The control signals are produced by **fixed combinational logic (gates/PLA) + a sequence counter**, with each signal a Boolean function of timing/opcode/flags. The behavior is wired into the hardware; changing it requires redesigning the circuit (no stored microprogram).

##### Q26.2 — Why is hardwired control fast?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** Control signals come straight from gates a few delays from the inputs — **no control-memory read** in the path — so the control path adds minimal latency, enabling high clock rates.

#### MEDIUM

##### Q26.3 — Outline the procedure to design a hardwired control unit from RTL.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** (1) Write each instruction's micro-operations per timing step (RTL). (2) For each control signal, gather all (Ti·Dj·flag) terms that assert it. (3) OR them into a sum-of-products. (4) Minimize with K-maps/Boolean algebra. (5) Synthesize to gates/PLA and build the SC sequencer (increment/clear logic). It's a mechanical RTL→Boolean→gates translation.

#### HARD

##### Q26.4 — Explain why hardwired control pairs naturally with RISC and microprogramming with CISC, in terms of control-logic complexity.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** Hardwired control's cost grows with the **number and irregularity of micro-operation sequences**. For a **RISC** ISA — few instructions, **fixed length**, **regular formats**, mostly **single-cycle** execution, **load/store** (only loads/stores touch memory) — the control FSM is small and uniform, so the sum-of-products for each signal is compact and *fast*; hardwired control is both feasible and optimal, and its speed directly enables RISC's high clock and shallow pipelines. For a **CISC** ISA — hundreds of instructions, **variable length**, **many addressing modes**, **multi-cycle, memory-to-memory operations** (e.g., a single x86 string instruction that loops over memory) — the number of distinct micro-operation sequences explodes; expressing all of that as minimized combinational logic would be enormous, error-prone, and unmaintainable. **Microprogramming** (Topic 27) tames this by storing each complex instruction's micro-op sequence as a little **routine in control memory**, so adding/fixing an instruction is "edit the microcode," not "re-derive and re-fab the logic." Historically this is exactly why the **IBM System/360 used microcode** (Module I): it let one architecture run on many implementations, with cheap models microcoding complex instructions that expensive models did in hardware. The **RISC insight (Patterson, Ditzel, ~1980)** was partly a *reaction*: if you **shrink the ISA** so it fits **fast hardwired control** and exposes the micro-op-level work to the **compiler** instead of microcode, you get higher clocks and easier pipelining — trading microcode's flexibility for raw speed. So the CU choice and the ISA philosophy are two sides of one coin: **complexity must live *somewhere*** — in microcode (CISC) or in the compiler + simple hardware (RISC). Modern x86 famously does **both**: hardwired decode for common instructions (RISC-like speed), microcode for the complex tail (CISC compatibility) — the "CISC outside, RISC inside" of Module I.
- **Common mistake:** Treating hardwired-vs-microprogrammed as merely a speed knob. It's really about *where complexity is managed* and how *changeable* the design must be.
- **Related:** Microprogrammed control (Topic 27), RISC vs CISC (Module VIII), IBM /360 microcode (Module I).

##### Further Reading — Topic 26
- Mano, *Computer System Architecture*, Ch. 5.
- Patterson & Ditzel, "The Case for the Reduced Instruction Set Computer," *ACM SIGARCH* (1980).

---

## 27. Microprogrammed Control Unit

### Concept Overview

#### Definition and history

A **microprogrammed control unit** stores the control signals as **microinstructions in a special memory (the control memory, usually ROM)**; executing a machine instruction means **stepping through a microprogram** (a sequence of microinstructions), each of which emits a set of control signals for one clock. The idea is **Maurice Wilkes (Cambridge), 1951** — he proposed microprogramming as a *systematic, disciplined* way to design control units (treating control as "programming in the small"), first realized in **EDSAC 2 (1958)**. It became the dominant control technique of the CISC era, above all in the **IBM System/360**.

> *"The best way to design the control unit is to regard it as a small computer in its own right."* — the spirit of Wilkes's 1951 proposal. Microprogramming is **a computer inside the computer**: the control memory is its program, the microinstruction is its instruction, the datapath is what it controls.

#### Components (Mano's model)

```
              ┌──────────────────────────────────────────────┐
   opcode ───►│ MAPPING logic ─► initial control address       │
              │                                                │
              │   ┌─────────┐    ┌──────────────────────────┐  │
              │   │  CAR    │───►│  CONTROL MEMORY (ROM)      │  │
              │   │ (Control│    │  holds microinstructions   │  │
              │   │ Address │    └───────────┬──────────────┘  │
              │   │ Register)│                │ microinstruction │
              │   └────▲────┘                 ▼                  │
              │        │            ┌──────────────────┐         │
   status ───►│   NEXT-ADDRESS  ◄───│ control fields    │──► CONTROL SIGNALS
   flags      │   GENERATOR     │   │ (F1 F2 F3 CD BR AD)│    (to datapath)
              │   (sequencer)   │   └──────────────────┘         │
              └──────────────────────────────────────────────┘
```
- **Control Memory:** ROM (or writable for *dynamic microprogramming*) storing microinstructions.
- **CAR (Control Address Register):** points to the *current* microinstruction (the microprogram's "PC").
- **CBR (Control Buffer Register):** optionally holds the fetched microinstruction.
- **Sequencer / Next-address generator:** computes the next CAR — increment, branch (conditional on status), call/return, or **MAP** the machine opcode to a microroutine start address.
- **Mapping logic:** converts the machine instruction's opcode into the control-memory address of its microroutine (so opcode → microprogram).

#### Microinstruction format (Mano's 20-bit example)

```
 ┌─────┬─────┬─────┬─────┬─────┬──────────┐
 │ F1  │ F2  │ F3  │ CD  │ BR  │   AD      │
 │ 3   │ 3   │ 3   │ 2   │ 2   │   7 bits  │
 └─────┴─────┴─────┴─────┴─────┴──────────┘
```
- **F1, F2, F3:** three micro-operation fields; each 3-bit field selects **one of 7** micro-operations (e.g., F1 might encode `AC←AC+DR`, `AC←0`, `AR←PC`, …). Three fields → up to **3 micro-ops per microinstruction** (those that don't conflict on the bus/ALU).
- **CD (Condition):** which status to test for a branch — U (unconditional), I (indirect bit), S (AC sign), Z (AC zero).
- **BR (Branch):** how to sequence — JMP, CALL, RET, MAP.
- **AD (Address):** target address within control memory for jumps/calls.

This is **encoded (vertical) microprogramming**: fields are *codes* decoded into signals — compact, but with a decode step.

#### Horizontal vs vertical microprogramming (a key comparison)

| | **Horizontal** | **Vertical** |
|---|---|---|
| Encoding | One bit (almost) per control signal | Fields are **encoded** codes, decoded to signals |
| Microinstruction width | **Wide** (many bits) | **Narrow** |
| Parallelism | High — many micro-ops at once | Low — fewer per microinstruction |
| Decoding | Little/none (fast) | Needs decoders (extra delay) |
| Control memory | Wide × shallow | Narrow × deep (more microinstructions) |
| Analogy | VLIW-like, explicit | Compact opcode-like |

Real machines pick a point on this spectrum; **nanoprogramming** (a two-level scheme, e.g., Motorola 68000) adds a second memory to deduplicate repeated horizontal patterns, saving area.

#### Mechanism — executing one machine instruction

1. **MAP** the opcode → CAR = start address of that instruction's microroutine.
2. **Fetch** the microinstruction at CAR from control memory into CBR.
3. **Emit** its control signals (F1/F2/F3 decoded) to the datapath for this clock → micro-operations happen.
4. **Sequencer** computes next CAR: increment (next micro-op), or branch per CD/BR/AD (conditional micro-flow), or RET (end of routine → fetch next machine instruction).
5. Repeat until the microroutine ends.

So **one machine instruction = one microprogram run**; complex instructions are just longer microroutines.

#### Real-world analogy

The control memory is a **recipe book**, each machine instruction an entry. Executing "ADD" means **looking up the ADD recipe (MAP), then following its steps line by line (fetch microinstruction, do micro-ops, advance)**, with "if the soufflé is flat, jump to step 7" being conditional micro-branches. Want a new dish (instruction)? **Write a new recipe** — no rebuilding the kitchen (vs hardwired's "re-machine the music box").

#### Trade-offs / applications

- **Pros:** **flexible** (change/add instructions by editing microcode), **simpler design** for complex/irregular ISAs, **field-patchable** (writable control store → microcode updates fix CPU errata in deployed chips — a real, important capability), enables **emulation** (microcode one architecture on another's hardware — IBM /360 ran older machines' code via microcode).
- **Cons:** **slower** (each micro-op requires a control-memory fetch — an extra access in the control path), more area for the control ROM, and the sequencing overhead.
- **Applications:** classic **CISC** machines (IBM /360, DEC VAX, early x86, Motorola 68000); today, the **microcoded tail** of x86/modern CPUs (complex/legacy/rare instructions, and patch mechanisms). RISC machines mostly avoid it (hardwired).

#### The grand comparison: Hardwired vs Microprogrammed

| Aspect | **Hardwired** | **Microprogrammed** |
|---|---|---|
| Control logic | Fixed gates/PLA + sequence counter | Microinstructions in control memory + sequencer |
| Speed | **Faster** (no control-memory fetch) | Slower (control-memory read per micro-op) |
| Flexibility | Rigid (redesign to change) | **Flexible** (edit microcode) |
| Design effort for complex ISA | Very hard (SOP explosion) | **Manageable** (write microroutines) |
| Field patchable | No | **Yes** (writable control store) |
| Area | Smaller for simple ISA | Larger (control ROM) |
| Emulation | No | **Yes** |
| Best for | **RISC** (simple, regular ISA) | **CISC** (complex, irregular ISA) |
| Examples | ARM, MIPS, RISC-V cores | IBM /360, VAX, 68000; x86 complex-instruction tail |

---

### Interview Questions — Topic 27

#### EASY

##### Q27.1 — Where are control signals stored in a microprogrammed CU, and who proposed the idea?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** In a **control memory (ROM)** as **microinstructions**; the CPU steps through them via the **Control Address Register (CAR)** and a sequencer. The idea is **Maurice Wilkes (1951)**, first built in EDSAC 2 (1958).

##### Q27.2 — What does the MAP operation do?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** It **converts the machine instruction's opcode into the starting address** of that instruction's microroutine in control memory, so the sequencer can jump there and begin executing the right micro-program.

#### MEDIUM

##### Q27.3 — Horizontal vs vertical microprogramming — compare and give the trade-off.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** **Horizontal:** wide microinstructions with (nearly) one bit per control signal → high parallelism, little/no decoding (fast), but **wide, area-hungry** control memory. **Vertical:** narrow microinstructions with **encoded fields** decoded into signals → compact memory and easy-to-write microcode, but **fewer micro-ops per step** and a **decode delay**. Trade-off: **width/parallelism/speed (horizontal) vs density/fewer-bits/needs-decoding (vertical)**. Nanoprogramming adds a second level to get horizontal's parallelism with less duplication.

##### Q27.4 — Give two capabilities microprogramming enables that hardwired control cannot.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** (1) **Field microcode updates** — with a writable control store, manufacturers ship **microcode patches** to fix CPU bugs/errata or mitigate security flaws *after* chips are deployed (impossible with fixed gates). (2) **Emulation** — microcode can implement a *different* architecture's instructions on this hardware (e.g., IBM /360 microcoding older machines, enabling backward compatibility). Both stem from control being **soft (data in memory)** rather than **hard (wired gates)**.

#### HARD

##### Q27.5 — A microprogrammed control unit is "a computer inside a computer." Develop this analogy fully and explain the performance cost it implies.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** The microengine mirrors the main machine at a smaller scale:

  | Main computer | Microengine |
  |---|---|
  | Program in main memory | Microprogram in **control memory** |
  | Instruction (machine code) | **Microinstruction** |
  | Program Counter (PC) | **Control Address Register (CAR)** |
  | Instruction register | **Control Buffer Register (CBR)** |
  | Fetch–decode–execute | Fetch microinstruction → emit control signals |
  | Branches/calls (BUN/BSA) | Microbranch / microcall (BR field, CD condition) |
  | Opcode decode | **MAP** (opcode → microroutine address) |

  Executing a machine instruction = **running a microprogram**; complex instructions are longer microroutines, looping/branching at the micro level. **Performance cost:** every micro-operation now requires a **control-memory fetch** (read CAR's microinstruction) *before* the datapath can act — an extra memory access *in series* on the control path each cycle, versus hardwired control's "signals straight from gates." This adds latency to the control loop and caps clock frequency, which is precisely why **microprogrammed control is slower** and why high-frequency, pipeline-friendly designs (RISC) prefer **hardwired** control. Microcode also tends to make instruction *latencies* longer and *variable*, complicating pipelining. The historical resolution: **cache the microcode / use hardwired fast paths** for common instructions and reserve microcode for the complex tail — exactly the modern x86 hybrid (fast hardwired decode of frequent instructions into µops, microcode sequencer for the rest, plus a **µop cache** to skip re-decoding hot code). So the "computer inside a computer" is elegant and flexible, but the indirection (another fetch layer) is the tax you pay — the same **flexibility-costs-a-level-of-indirection** lesson seen in interpreters vs compilers, virtual memory's page-table walk, and indirect addressing (Topic 23).
- **Common mistake:** Thinking microcode is "emulation" in the slow software sense — it's hardware-level, but it *does* add a control-memory access per micro-step, which is the real cost.
- **Related:** Hardwired control (Topic 26), RISC vs CISC and µop caches (Modules I, VIII), indirect addressing's extra-fetch parallel (Topic 23).

##### Further Reading — Topic 27
- Wilkes, "The Best Way to Design an Automatic Calculating Machine" (1951) — the origin of microprogramming.
- Mano, *Computer System Architecture*, Ch. 7 (Microprogrammed Control).
- Hennessy & Patterson, *A Quantitative Approach*, Appendix on control (microcode vs hardwired).

---

You now have the **complete basic computer and its control (Topics 22–27)**: the register set and single-bus organization; the 16-bit instruction code with its elegant `111`-escape yielding memory-reference, register-reference, and I/O instructions; the **fetch–decode–execute instruction cycle written entirely in RTL** (T0–T6 per opcode), including the interrupt cycle; the **timing/control unit as an FSM** generating control signals from (timing × opcode × mode × flags); and the two great schools of control — **hardwired** (fast, rigid, RISC-friendly) vs **microprogrammed** (flexible, patchable, CISC-enabling, "a computer inside a computer") — with the full comparison that foreshadows the RISC/CISC war.

Three through-lines now in place for the rest of the course: **(1)** variable cycles-per-instruction (CPI) seen in the instruction cycle → performance math (Module VIII); **(2)** the serial cycle's hardware under-utilization → pipelining and its hazards (Module VII); **(3)** "where does complexity live — microcode or compiler?" → RISC vs CISC (Module VIII).

**Up next:**

- **Module IV — Instruction Set Architecture (Topics 28–37):** ISA design, **addressing modes** (generalizing Topic 23's direct/indirect), **instruction formats** (0/1/2/3-address machines), the four instruction classes (data-transfer, arithmetic, logical, program-control), **stack organization**, **subroutines** (generalizing BSA into proper stack-based calls with recursion), and **interrupts** (generalizing the interrupt cycle).

> *"Architecture is the things that stay the same; everything else is just implementation."* — a paraphrase of the Blaauw–Brooks doctrine from Module I. Module IV is where we design those "things that stay the same" — the instruction set that a thousand future chips must honor.

---

## Navigation

| ◀ Previous | Up | Next ▶ |
|---|---|---|
| [Module II — Digital Logic → Micro-operations](module-2-digital-logic-to-microoperations.md) | [Index](00-index.md) | [Module IV — Instruction Set Architecture](module-4-instruction-set-architecture.md) |
