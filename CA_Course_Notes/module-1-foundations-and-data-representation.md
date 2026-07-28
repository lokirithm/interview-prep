> **[◀ Index](00-index.md)** · Module **I of X** · **Next:** [Module II → Digital Logic → Micro-operations](module-2-digital-logic-to-microoperations.md)

---

# MODULE I — FOUNDATIONS & DATA REPRESENTATION

---

## 1. Introduction to Computer Architecture

### Concept Overview

#### Definition

**Computer architecture** is the set of rules and methods that describe a computer's behavior *as seen by a programmer* — the instruction set, the registers, the memory model, the way data is represented, and how I/O and interrupts appear — together with the deeper *implementation* and *physical* decisions that make that behavior real in silicon. The classic formulation comes from the people who literally invented the term:

> "Computer architecture, like other architecture, is the art of determining the needs of the user of a structure and then designing to meet those needs as effectively as possible within economic and technological constraints."
> — **Gerrit Blaauw and Frederick Brooks**, IBM, who coined "computer architecture" while designing the **IBM System/360** (early 1960s; the term appears in their 1964 papers and is developed fully in their 1997 book *Computer Architecture: Concepts and Evolution*).

That origin is not trivia — it is the single most important idea in the field. The System/360 was a *family* of machines (Model 30 through Model 75) with wildly different price and performance, yet they all ran **the same programs**. To pull that off, IBM had to separate two things that everyone before had tangled together:

- the **architecture** — what the machine *promises* to a program (the contract); and
- the **implementation** — how a particular machine *keeps* that promise (the engineering).

This is the same separation as an API versus its implementation, or a chess rulebook versus a particular grandmaster's playing style. Hold onto it; Topic 2 makes it precise.

#### A modern three-level refinement

The field today usually splits the subject into three layers (this layering is the spine of Hennessy & Patterson's *Computer Architecture: A Quantitative Approach*):

| Layer | Question it answers | Visible to | Example artifacts |
|---|---|---|---|
| **Instruction Set Architecture (ISA)** | *What* can software ask the hardware to do? | Programmers, compilers | x86-64, ARMv8-A (AArch64), RISC-V, MIPS |
| **Microarchitecture (organization)** | *How* does one chip realize that ISA? | CPU designers | Pipelining, caches, branch predictors, reorder buffers |
| **Physical / circuit / RTL** | *In what gates and transistors?* | Circuit & physical-design engineers | Logic gates, standard cells, layout, clock trees |

> **Why this matters in interviews:** When someone says "x86 is CISC and slow," the correct reflex is "x86 is an *ISA*; modern x86 *implementations* (Intel/AMD) decode CISC instructions into RISC-like micro-ops and execute them out-of-order — so the ISA's CISC-ness is mostly a front-end concern." That single sentence separates someone who understands the layering from someone who memorized slogans.

#### Why the field exists — the motivation

Software's appetite for computation is effectively unbounded; physics and economics are not. Computer architecture exists to **convert a fixed budget of transistors, joules, and nanoseconds into the maximum useful work**, while keeping a *stable contract* so that software written today still runs tomorrow. Every chapter in this course is one front in that war:

- caches exist because DRAM is ~100× slower than the core (the **memory wall**);
- pipelining exists because doing one instruction start-to-finish before starting the next wastes most of the hardware most of the time;
- branch prediction exists because pipelines stall when they don't know where control goes next;
- multicore exists because we hit the **power wall** (~2004–2006) and could no longer simply raise clock speed.

#### Real-world analogy

Think of a **restaurant kitchen**.

- The **menu** is the ISA: the contract the customer (software) relies on. "I can order a burger" is an instruction.
- The **kitchen layout, number of cooks, prep stations, and workflow** are the microarchitecture: invisible to the customer but decisive for throughput and latency.
- The **stoves, knives, and wiring** are the circuit level.

Two restaurants can offer the identical menu (same ISA) yet one serves 10 covers an hour and the other 500 (different organization). And a famous restaurant can renovate its entire kitchen overnight without changing one item on the menu — exactly what Intel and AMD do across CPU generations.

#### Strengths, weaknesses, trade-offs of the architecture/implementation split

- **Strength — binary compatibility.** Decades of x86 software runs on chips whose internals share *nothing* with the 1978 Intel 8086.
- **Strength — parallel innovation.** Compiler writers target a stable ISA while hardware teams reinvent the microarchitecture independently.
- **Weakness — ISA ossification.** A widely deployed ISA accumulates legacy baggage that can never be removed (x86's real-mode, segment registers, and the A20 gate are museum pieces still wired into modern silicon).
- **Trade-off — abstraction tax.** A clean contract sometimes hides performance cliffs (e.g., the ISA says memory is flat and uniform; the cache hierarchy says otherwise, and naïve code pays).

#### Applications

Every digital device is an exercise in computer architecture: a $0.20 microcontroller in a toothbrush, the M-series chip in a laptop, the thousands of GPUs in a training cluster, and the custom accelerators (TPUs, NPUs) now reshaping the field. Architecture is also the foundation of **system design** interviews — you cannot reason about latency, throughput, or caching at the datacenter level if you don't understand it at the chip level.

---

### Interview Questions — Topic 1

#### EASY

##### Q1.1 — Define computer architecture in one sentence, then say what distinguishes it from "just building a computer."
- **Difficulty:** Easy · **Expected time:** ~1 min
- **Answer:** Computer architecture is the design of a computer's programmer-visible behavior (the ISA) together with the implementation and physical structure that realize it. What distinguishes it from ad-hoc building is the deliberate **separation of a stable contract (architecture) from a free-to-change implementation**, enabling compatibility and independent innovation.
- **Common mistake:** Equating "architecture" only with the ISA. Architecture spans the contract *and* its realization; "organization/microarchitecture" is the implementation slice of it.

##### Q1.2 — Who coined the term "computer architecture," and on which machine?
- **Difficulty:** Easy · **Expected time:** ~30 sec
- **Answer:** Blaauw and Brooks at IBM, during the **System/360** project (early 1960s). The /360 was the first deliberate *family* sharing one architecture across many implementations.

#### MEDIUM

##### Q1.3 — Two CPUs run the same program and produce identical results, but one is 5× faster. What can and cannot differ between them?
- **Difficulty:** Medium · **Expected time:** ~2–3 min
- **Answer:** Since the same binary runs and yields identical architectural results, they must share the same **ISA** (architecture / contract). They almost certainly differ in **microarchitecture** — clock frequency, pipeline depth and width (superscalar issue), cache sizes, branch prediction, memory bandwidth, out-of-order vs in-order execution. They may also differ in process technology (e.g., 7 nm vs 28 nm) at the physical level.
- **Why it's a good question:** It forces you to articulate the architecture/organization boundary using a concrete observable.

##### Q1.4 — Give a concrete reason a clean ISA can still produce slow programs.
- **Difficulty:** Medium · **Expected time:** ~2 min
- **Answer:** The ISA presents memory as a flat, uniform array, hiding the cache hierarchy. Code with poor **locality** (e.g., column-major traversal of a row-major array) is architecturally identical to good code but can be an order of magnitude slower because it thrashes the cache. The abstraction is honest about *correctness*, silent about *performance*.

#### HARD

##### Q1.5 — Modern x86 chips are often described as "CISC outside, RISC inside." Defend or refute this precisely.
- **Difficulty:** Hard · **Expected time:** ~4–5 min
- **Answer:** **Largely defensible, with caveats.** The x86 *ISA* is CISC: variable-length instructions (1–15 bytes), memory operands in arithmetic instructions, complex addressing. Modern Intel (since the P6/Pentium Pro, 1995) and AMD implementations **decode** these macro-instructions into one or more fixed-format internal **micro-operations (µops)** that resemble RISC operations, then execute them in a deeply pipelined, out-of-order, superscalar core with register renaming. A **µop cache** even skips re-decoding hot code.
  **Caveats / refutation points:** (1) The internal µops are *not* a clean RISC ISA — they carry x86-specific semantics (flags, segment behavior). (2) Some complex instructions are handled by a **microcode sequencer**, not simple decode. (3) The slogan undersells how much die area and power the *decode* stage costs precisely because the ISA is CISC — a real, ongoing disadvantage versus fixed-length ISAs like ARM/RISC-V.
- **Common mistake:** Claiming the internal µops *are* RISC instructions you could program. They are a private, undocumented, model-specific representation.
- **Related:** RISC vs CISC (Module VIII), Microprogrammed Control (Module III).

##### Further Reading — Topic 1
- Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*, 6th ed. — Ch. 1.
- Blaauw & Brooks, *Computer Architecture: Concepts and Evolution* (1997).
- Patterson & Hennessy, *Computer Organization and Design* (RISC-V edition) — Ch. 1.
- MIT 6.004; CMU 18-447 lecture notes (publicly available).

---

## 2. Computer Organization vs Computer Architecture

### Concept Overview

#### Definition and the core distinction

This is the most over-asked and under-understood comparison in the entire syllabus, so we'll nail it with the canonical authority. Stallings (*Computer Organization and Architecture*) puts it exactly:

- **Computer architecture** = *attributes of a system visible to a programmer* — those that have a direct effect on the logical execution of a program. **The "what."**
- **Computer organization** = *the operational units and their interconnections* that realize the architectural specifications. **The "how."**

A litmus test: ask *"Does a correct program need to know this to produce the right answer?"*

- If **yes**, it's **architecture** (e.g., "is there a multiply instruction?", "how many general-purpose registers?", "is memory byte- or word-addressable?", "what's the address space size?").
- If **no — it only affects speed/area/power**, it's **organization** (e.g., "is multiply done by a fast array multiplier or a slow shift-add loop?", "is there an L2 cache?", "how deep is the pipeline?").

#### The illuminating historical example (memorize this)

> The **IBM System/360** family shared **one architecture** but had **many organizations**. A program written for the /360 ran on the cheap Model 30 and the expensive Model 75 identically. The Model 30 might *not* have hardware multiply at all — it could **emulate** multiply in microcode — while a higher model had a fast multiplier. Same architecture (the multiply instruction exists in the contract); different organization (how it's executed). — Stallings, recounting the /360 design.

This is the cleanest demonstration in computing history of why the two concepts are distinct, and it is the example interviewers want to hear.

#### Why the distinction exists (first principles)

Because **contracts must outlive implementations**. Hardware reinvents itself every 18–24 months; software investments last decades. If every faster chip required recompiling (or rewriting) all software, progress would collapse under porting costs. By freezing the *architecture* and letting *organization* race ahead, the industry gets compounding hardware gains "for free" to existing software. The cost is the **ISA ossification** noted in Topic 1.

#### Real-world analogy

A **car's controls** are its architecture: steering wheel turns right → car goes right; brake pedal stops it. That contract is identical across a 1990 sedan and a 2025 EV — you can drive both without retraining. The **engine, transmission, and electronics** are the organization: combustion vs electric, 4 vs 8 cylinders, regenerative braking. The driver (software) needs only the contract; the engineering underneath is free to be revolutionized.

#### Comparison Table — the deliverable interviewers love

| Aspect | Computer Architecture | Computer Organization |
|---|---|---|
| **Question answered** | *What* the computer does (logical/functional) | *How* it does it (physical/operational) |
| **Visibility** | Visible to programmer / compiler | Hidden from programmer; transparent |
| **Decided by** | System architects (the "design") | Hardware/logic designers (the "implementation") |
| **Affects** | Correctness & program behavior | Performance, cost, power, area |
| **Examples of concerns** | ISA, addressing modes, data types, registers (count & roles), instruction formats, addressing model | Control signals, cache size, pipeline depth, multiplier type, bus width, clock circuitry |
| **Changes** | Rarely (stability is the point) | Frequently (every generation) |
| **Analogy** | The menu / API / car controls | The kitchen / implementation / engine |
| **Canonical example** | IBM /360 *architecture* (one) | IBM /360 *models 30–75* (many organizations) |

> **Note (the gray zone):** The boundary is *design-dependent*, not absolute. Whether instruction set details belong to architecture and whether a feature like "presence of a multiply unit" is architectural is a *design decision*. Stallings explicitly notes that for some designs the line is drawn differently. Don't claim the boundary is universal and crisp — that nuance is itself an interview signal.

#### Strengths/weaknesses of treating them separately

- **Strength:** clean reasoning, compatibility, division of labor.
- **Weakness/failure mode:** leaky abstractions — organizational facts (cache line size, NUMA, false sharing) *do* bleed into performance and force architecturally-aware programming, contradicting the tidy "programmer needn't care" story.

#### Applications

The distinction governs everything from *why your old software runs on a new laptop* to *why a "spec sheet" lists clock and cache (organization) separately from instruction set (architecture)*, and underpins virtualization and emulation (e.g., Apple's Rosetta 2 translating x86-64 *architecture* to run on Apple Silicon's ARM *implementation*).

---

### Interview Questions — Topic 2

#### EASY

##### Q2.1 — One-line distinction.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** Architecture = the programmer-visible contract (*what*); Organization = the implementation that realizes it (*how*).

##### Q2.2 — Classify each as architecture or organization: (a) number of GP registers, (b) cache size, (c) presence of a divide instruction, (d) pipeline depth, (e) byte vs word addressing.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** (a) **Architecture**, (b) **Organization**, (c) **Architecture**, (d) **Organization**, (e) **Architecture**. Rule: if a correct program's behavior depends on it → architecture; if only its speed/cost → organization.
- **Common mistake:** Calling register *count* organization. The number of programmer-visible registers is architectural; how they're physically implemented (and renamed) is organizational.

#### MEDIUM

##### Q2.3 — Explain, using the IBM /360, how the same multiply instruction can be both "present" and "absent" depending on the model.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** The multiply *instruction* is part of the /360 **architecture**, so every model must execute it correctly. A low-end model may lack a hardware multiplier and instead **emulate** multiply via microcoded shift-and-add (slow but correct); a high-end model has a dedicated multiplier (fast). The architecture (instruction exists) is constant; the organization (how it's executed) varies. The program is none the wiser except in timing.

##### Q2.4 — Apple's Rosetta 2 lets x86-64 apps run on Apple Silicon. Frame this in architecture/organization terms.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** The app targets the **x86-64 architecture (ISA)**. Apple Silicon implements the **ARMv8 architecture** with its own organization. Rosetta 2 **translates** one architecture's binary into the other's — mostly ahead-of-time. This is possible precisely because architecture is a contract independent of organization; what's hard is that the *two architectures differ*, so translation (not mere recompilation of organization) is required. (Apple also added hardware support for x86's memory-ordering model to make this efficient — an organizational concession to a foreign architecture.)

#### HARD

##### Q2.5 — Argue that the architecture/organization boundary is not absolute, with two examples where the "same" feature lands on different sides depending on design choices.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** The boundary is a *design decision*, per Stallings.
  - **Example 1 — Delay slots.** Early MIPS exposed a **branch delay slot** (the instruction after a branch always executes) in the *architecture* — a pipeline (organizational) detail that *leaked into the contract* to simplify hardware. Later ISAs (and MIPS revisions) hid pipelining entirely, keeping it organizational. Same underlying pipeline concept; opposite classification.
  - **Example 2 — Register windows.** SPARC made register windows architectural (programs see overlapping windows); most ISAs keep the physical register file (much larger via renaming) purely organizational. Whether "more physical registers" is visible is a design choice.
  - **Takeaway:** When organizational realities are exposed to gain performance or simplify hardware, they migrate *into* the architecture — and become permanent baggage.
- **Related:** ISA design (Module IV), Pipeline hazards / delay slots (Module VII), RISC philosophy (Module VIII).

##### Further Reading — Topic 2
- Stallings, *Computer Organization and Architecture*, Ch. 1 (the architecture/organization distinction and the /360 example).
- Hennessy & Patterson, *Computer Organization and Design*, Ch. 1.

---

## 3. Functional Units of a Computer

### Concept Overview

#### Definition

At the coarsest useful granularity, **every stored-program computer is five cooperating functional units** (the decomposition is due to **John von Neumann**, *First Draft of a Report on the EDVAC*, 1945):

1. **Input unit** — gets data/instructions into the machine.
2. **Memory unit** — stores instructions *and* data (the radical idea: programs are just data in memory).
3. **Arithmetic and Logic Unit (ALU)** — performs computation.
4. **Control unit** — orchestrates everything by issuing control signals.
5. **Output unit** — delivers results to the outside world.

The ALU + Control Unit + a small set of fast registers together form the **Central Processing Unit (CPU)**, the "brain." Modern usage adds **registers** and the **system bus** as first-class structural elements.

#### The two organizing architectures

##### Von Neumann (Princeton) architecture

A **single memory and a single bus** hold *both* instructions and data.

```
        +------------------------------------------------+
        |                  CPU                            |
        |   +-----------+        +-------------------+    |
        |   |  Control  |<------>|       ALU         |    |
        |   |   Unit    |        +-------------------+    |
        |   +-----------+        +-------------------+    |
        |        ^               |    Registers      |    |
        |        |               +-------------------+    |
        +--------|------------------------|--------------+
                 |        single bus       |
                 v                         v
          +----------------------------------------+
          |   MEMORY  (instructions + data)         |
          +----------------------------------------+
                 ^                         ^
                 |                         |
            +---------+              +-----------+
            |  INPUT  |              |  OUTPUT   |
            +---------+              +-----------+
```

- **Strength:** simple, flexible, cheap — one memory to build and manage; programs and data share space (enables self-modifying code, JIT compilers, loaders).
- **Weakness — the von Neumann bottleneck:** instructions and data compete for the *same* bus; the CPU often stalls waiting on memory. The term and critique are from **John Backus's 1977 Turing Award lecture**, where he lamented that the architecture forces us to push words back and forth through a narrow "tube."

##### Harvard architecture

**Separate memories and buses** for instructions and data.

```
   +-------------------+      I-bus      +------------------+
   |  INSTRUCTION       |<--------------->|                  |
   |  MEMORY            |                 |       CPU        |
   +-------------------+                  |  (Control+ALU+   |
                                          |   Registers)     |
   +-------------------+      D-bus       |                  |
   |  DATA MEMORY       |<--------------->|                  |
   +-------------------+                  +------------------+
```

- **Strength:** instruction fetch and data access happen **simultaneously** → higher throughput; the two memories can have different widths/technologies (common in DSPs and microcontrollers, e.g., many PIC, AVR, and ARM Cortex-M cores).
- **Weakness:** rigid; harder to treat code as data; duplicated memory plumbing.

##### The modern reality: "Modified Harvard"

Mainstream CPUs are **von Neumann at the architecture/main-memory level but Harvard at the L1 cache level** — separate **L1 instruction cache** and **L1 data cache** backed by a *unified* L2/L3 and main memory. This captures Harvard's parallel-fetch benefit where it matters most (the hot inner loop) while keeping von Neumann's flexibility (one address space). This "modified Harvard" structure is the dominant design today.

#### Datapath vs control — the deepest functional split

Inside the CPU, two roles recur at every level of the course:

- **Datapath** — the highways and workshops: registers, ALU, multiplexers, buses. It *moves and transforms* bits.
- **Control** — the traffic system: generates the signals (which mux to select, when to write a register, which ALU op) that steer the datapath through time.

> **Mnemonic:** *Datapath does the work; control decides the work.* Nearly every CPU diagram in this course is "datapath drawn solid, control drawn dashed."

#### Real-world analogy

A **factory**: input dock (input unit), warehouse (memory), machines on the floor (ALU), the foreman with a clipboard of the day's plan (control unit issuing signals), and the shipping dock (output). The **bus** is the conveyor/forklift network. A von Neumann plant has one shared corridor for raw materials *and* the instruction sheets; a Harvard plant gives instructions their own private corridor.

#### Applications

- **Von Neumann / modified Harvard:** general-purpose CPUs (x86, ARM application cores).
- **Pure Harvard:** DSPs, deeply embedded microcontrollers, where deterministic, simultaneous code+data access matters and self-modifying code is undesirable (also a security plus — code memory can be non-writable).

---

### Interview Questions — Topic 3

#### EASY

##### Q3.1 — Name the five functional units and which form the CPU.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Input, Memory, ALU, Control Unit, Output. The **ALU + Control Unit (+ registers)** constitute the **CPU**.

##### Q3.2 — What is the "stored-program concept"?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Instructions are stored in the *same read/write memory as data* and fetched, decoded, and executed sequentially — von Neumann's central idea (EDVAC, 1945). It makes programs malleable (loadable, compilable, modifiable) rather than wired-in (as in the plugboard-programmed ENIAC).

#### MEDIUM

##### Q3.3 — Von Neumann vs Harvard: give the defining difference and one consequence each.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer (table):**

| | Von Neumann | Harvard |
|---|---|---|
| Memory/bus | One shared for code & data | Separate for code & data |
| Consequence | Simple & flexible, but **bottleneck** (fetch and data access serialize) | Parallel fetch + access (faster), but rigid & duplicated |
| Code-as-data | Easy (JIT, loaders, self-modifying) | Hard/forbidden |
| Typical use | General CPUs | DSPs, MCUs (Cortex-M, AVR) |

##### Q3.4 — Why are modern CPUs called "modified Harvard" if main memory is unified?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Because they split the **L1 cache** into separate **I-cache and D-cache** (Harvard at the cache level) so the front-end can fetch an instruction while the load/store unit accesses data in the same cycle — capturing Harvard's parallelism on the hot path — while **main memory and lower caches remain a single unified address space** (von Neumann), preserving flexibility. Best of both.

#### HARD

##### Q3.5 — Explain the von Neumann bottleneck quantitatively and list three architectural techniques that attack it.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** The bottleneck is that the CPU's instruction-and-data throughput is capped by the **single memory port's bandwidth**, and worse, by its **latency**: a core today executes an op in well under a nanosecond, but a main-memory access can cost 60–100+ ns (~hundreds of cycles). So the CPU spends most cycles *waiting* unless the data is closer. Attacks:
  1. **Caches & the memory hierarchy** (Module VI) — keep hot data/instructions in fast SRAM near the core; exploit *temporal* and *spatial* locality. The split L1 (modified Harvard) widens effective fetch bandwidth.
  2. **Pipelining + ILP** (Module VII) — overlap many instructions so memory latency is hidden behind useful work; out-of-order execution finds independent work to do while a load is outstanding.
  3. **Prefetching & wide/burst memory + multiple channels** — predict future accesses and bring data in early; increase bus width and channels (DDR, HBM) to raise bandwidth.
  Backus's deeper point in 1977 was philosophical: the *programming model* itself is word-at-a-time, which he argued (controversially) limits us — motivating functional programming. For our purposes the architectural fixes above are the operative answer.
- **Related:** Memory hierarchy (Module VI), Pipelining (Module VII), Bus architecture (Module II).

##### Further Reading — Topic 3
- von Neumann, *First Draft of a Report on the EDVAC* (1945).
- Backus, "Can Programming Be Liberated from the von Neumann Style?" *CACM* (1978; 1977 Turing lecture).
- Patterson & Hennessy, *Computer Organization and Design*, Ch. 1 & 4 (datapath/control).

---

## 4. Evolution of Computer Systems

### Concept Overview

#### Why study history here

Because **every weird thing in modern hardware is a fossil** of a past constraint. Segment registers, the 8086's 16-bit roots, the persistence of CISC, the move to multicore — none make sense without the evolutionary pressure that produced them. We'll trace the standard **generations**, then the laws that govern the trajectory.

#### The generations (standard taxonomy)

| Gen | Era (approx.) | Switching technology | Hallmark machines | Defining trait |
|---|---|---|---|---|
| **0 (Mechanical/Electromech.)** | pre-1940s | Gears, relays | Babbage's Analytical Engine (design, 1837); Zuse Z3 (1941, relays) | Programmable in principle; the *ideas* precede the electronics |
| **1st** | 1940s–~1956 | **Vacuum tubes** | ENIAC (1945), EDVAC, UNIVAC I | Huge, hot, kW power; programmed in machine code / plugboards |
| **2nd** | ~1956–1963 | **Transistors** (invented 1947, Bell Labs) | IBM 7090, PDP-1 | Smaller, cooler, more reliable; assembly & early HLLs (FORTRAN 1957, COBOL) |
| **3rd** | ~1964–1971 | **Integrated Circuits** (Kilby/Noyce, 1958–59) | **IBM System/360**, PDP-8 | Families & compatibility; multiprogramming OSes |
| **4th** | ~1971–present | **Microprocessors / VLSI** | Intel **4004** (1971, first commercial µP), 8080, 8086, x86, ARM | Whole CPU on one chip; the PC and mobile revolutions |
| **5th** | ~present/future | Massive parallelism, accelerators, AI | GPUs, TPUs/NPUs, multicore, quantum (experimental) | Parallelism, specialization, "post-Moore" |

> **Anecdote worth keeping:** The word "bug" predates electronics, but its computing fame is the **moth** taped into the Harvard Mark II logbook by Grace Hopper's team in 1947 with the note "First actual case of bug being found." Hopper also championed high-level languages and the idea that machines should adapt to humans, not vice-versa — a thread that runs straight to modern compilers.

#### The two governing "laws"

##### Moore's Law (an economic observation, not physics)

**Gordon Moore (Intel co-founder), 1965** (*Electronics* magazine), revised 1975: the number of transistors economically placed on a chip **doubles roughly every ~2 years**. This is *not* a law of nature — it's a self-fulfilling industry roadmap that held for ~50 years and drove exponential improvement.

> **Status (debated):** Many argue Moore's Law in its classic form has slowed or "ended" as transistor scaling hits atomic and economic limits; others say it continues in modified form (3D stacking, chiplets, new transistor structures like GAA/nanosheet). Treat "is Moore's Law dead?" as a *live debate*, not a settled fact — the honest answer is "the easy density-and-cost doublings have slowed; raw transistor counts still climb, but cost-per-transistor improvements have stalled."

##### Dennard Scaling (the one that actually broke first)

**Robert Dennard, 1974:** as transistors shrink, **power density stays roughly constant** because voltage and current scale down with size. This is what let us *raise clock frequency for free* for decades. **Dennard scaling broke down around 2004–2006** (leakage current and voltage couldn't keep falling), producing the **power wall**. That breakdown — not Moore's Law's end — is the proximate cause of the **multicore turn**: unable to keep cranking GHz, designers spent the still-growing transistor budget on *more cores* instead.

> **The interview-grade causal chain:** Dennard scaling ends (~2005) → can't raise frequency without melting the chip (power wall) → use extra transistors (still provided by Moore's Law) for **multiple cores** → burden shifts to software to be **parallel** → rise of multicore, then specialization (GPUs/accelerators) as even general-purpose parallelism hits diminishing returns (Amdahl's Law, Module VIII).

#### Three walls (memorize the trio)

- **Power wall** — can't dissipate more heat per area (post-Dennard).
- **Memory wall** — memory latency improves far slower than compute (motivates caches; Module VI).
- **ILP wall** — diminishing returns from extracting more instruction-level parallelism from a single thread (motivates multicore/SIMD; Modules VII–VIII).

#### Real-world analogy

City growth. First a few mansions (mainframes), then suburban houses (minicomputers), then mass tract housing (microcomputers/PCs), then dense apartment towers (multicore) once you can't expand outward (power/area limits) — you build *up and parallel* instead.

#### Applications / why it still matters

The evolutionary lens explains current strategy: **chiplets** (AMD), **3D stacking / HBM**, **big.LITTLE heterogeneous cores** (ARM, Apple, Intel hybrid), and **domain-specific accelerators** are all responses to the post-Dennard, post-easy-Moore world.

---

### Interview Questions — Topic 4

#### EASY

##### Q4.1 — Match the generation to its switching device: tubes, transistors, ICs, microprocessors.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** 1st = vacuum tubes; 2nd = transistors; 3rd = integrated circuits; 4th = microprocessors/VLSI.

##### Q4.2 — What was the first commercial microprocessor and when?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** The **Intel 4004**, 1971 (4-bit). It marks the start of the 4th generation.

#### MEDIUM

##### Q4.3 — State Moore's Law and explain why it is *not* a law of physics.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Moore's Law (1965/75) observes that the economically optimal transistor count per chip doubles roughly every two years. It's not physics but an **economic/empirical observation that became an industry roadmap** — a target the whole supply chain organized around, making it partly self-fulfilling. It can and (arguably) has slowed as physical and cost limits bite.

#### HARD

##### Q4.4 — Why did the industry pivot to multicore around 2005? Be precise about which "law" failed.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** The pivot is due to the **breakdown of Dennard scaling (~2004–2006)**, *not* the end of Moore's Law. Dennard scaling kept power density constant as transistors shrank, letting frequency rise "for free." When it failed (leakage and a floor on voltage), pushing clock higher meant unmanageable power/heat — the **power wall**. Since Moore's Law still delivered more transistors, designers spent them on **multiple cores** rather than a hotter single core. This shifted the performance burden to software parallelism, governed thereafter by **Amdahl's Law** (serial fractions cap speedup) and later by specialization (GPUs, accelerators) as single-thread ILP also hit diminishing returns.
- **Common mistake:** Blaming "the end of Moore's Law." Moore's Law (transistor *count*) largely continued; it was *Dennard scaling* (power per area) that broke and ended the free-frequency era.
- **Related:** Amdahl's Law, Multicore (Module VIII); Power as the third axis of the time/area/power triangle.

##### Q4.5 — Name the three "walls" and the architectural response to each.
- **Difficulty:** Hard · **Time:** ~3 min
- **Answer:** **Power wall** → multicore + power gating + heterogeneous (big.LITTLE) cores; **Memory wall** → deep cache hierarchies, prefetching, HBM/wide memory; **ILP wall** → thread-level parallelism (multicore/SMT), data-level parallelism (SIMD/vector/GPU), and domain-specific accelerators (TPUs/NPUs).

##### Further Reading — Topic 4
- Moore, "Cramming more components onto integrated circuits," *Electronics* (1965).
- Dennard et al., "Design of ion-implanted MOSFETs with very small physical dimensions," *IEEE JSSC* (1974).
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 1 (trends, walls); their 2017 Turing lecture, "A New Golden Age for Computer Architecture."

---

## 5. Number Systems

### Concept Overview

#### Definition and the positional principle

A **number system** (radix/base-*b* positional system) represents a value as a weighted sum of digit symbols, where each position carries a weight equal to a power of the base *b*:

$$ N = \sum_{i=-m}^{n-1} d_i \cdot b^{\,i}, \qquad 0 \le d_i < b $$

The bases that matter in architecture:

| Base | Name | Digits | Why it exists in computing |
|---|---|---|---|
| 2 | Binary | 0,1 | Matches two stable transistor states (on/off) → noise-immune, cheap |
| 8 | Octal | 0–7 | Compact binary shorthand (1 octal digit = 3 bits); historical (PDP machines) |
| 10 | Decimal | 0–9 | Human-facing |
| 16 | Hexadecimal | 0–9,A–F | Compact binary shorthand (1 hex digit = **4 bits** = 1 nibble); dominant today |

#### Why binary — the first-principles reason

We could build base-10 hardware (and people tried — ENIAC was decimal). Binary won because:

- **Noise immunity:** distinguishing two voltage levels (0 vs Vdd) is vastly more reliable than distinguishing ten. A transistor as a switch is naturally binary.
- **Algebraic foundation:** **Boolean algebra** (Topic 11) operates on two values; logic gates implement it directly.
- **Simplicity:** binary arithmetic tables are trivial (1-bit add/multiply), shrinking hardware.

The cost is verbosity — humans hate reading `11010110` — which is exactly why **hex** and **octal** exist: they group bits (4 or 3) into single readable digits *without changing the underlying binary*.

#### Conversions (the mechanical core)

**Any base → decimal:** expand by positional weights.
`1011.101₂ = 1·8 + 0·4 + 1·2 + 1·1 + 1·½ + 0·¼ + 1·⅛ = 8+2+1+0.5+0.125 = 11.625₁₀`

**Decimal integer → base-b:** repeated division by *b*, read remainders **bottom-up**.

```
156 → binary:
156 / 2 = 78 r 0
 78 / 2 = 39 r 0
 39 / 2 = 19 r 1
 19 / 2 =  9 r 1
  9 / 2 =  4 r 1
  4 / 2 =  2 r 0
  2 / 2 =  1 r 0
  1 / 2 =  0 r 1
Read up:  1 0 0 1 1 1 0 0  → 10011100₂   (check: 128+16+8+4 = 156 ✓)
```

**Decimal fraction → base-b:** repeated *multiplication* by *b*, read integer parts **top-down** (may not terminate — the seed of the floating-point inexactness in Topic 9):

```
0.625 → binary:
0.625 × 2 = 1.25  → 1
0.25  × 2 = 0.5   → 0
0.5   × 2 = 1.0   → 1   (stop)
Read down: .101₂  → 0.101₂  (check: 0.5+0.125 = 0.625 ✓)
```

**Binary ↔ hex/octal (the fast path):** group bits — **4 per hex digit**, **3 per octal digit** — from the radix point outward.

```
1011 0110 . 1010 1₂
   B    6     A    8 (pad last group: 10000? no — pad fraction on the RIGHT)
= B6.A8?  Let's do it carefully:
  Integer 10110110 → 1011 0110 → B 6  → 0xB6
  Fraction .10101 → group by 4 from left, pad right: 1010 1000 → A 8 → .A8
  Result: B6.A8₁₆
```

> **Why hex dominates:** modern word sizes (8/16/32/64 bits) are all multiples of 4, so a hex digit maps cleanly to a nibble and addresses/masks read naturally (`0xFF`, `0xDEAD_BEEF`). Octal survives mainly in Unix file permissions (`chmod 755`) because permission triples are 3 bits each.

#### Real-world analogy

A car odometer is base-10 positional: each wheel rolls 0→9 then *carries* to the next wheel. Binary is the same machine with wheels that only show 0 and 1, so they carry ten times as often — more carries, but each wheel is dead simple to build.

#### Applications

Addressing (hex), bit masks and flags (binary/hex), color codes (`#RRGGBB` hex), Unix permissions (octal), and the substrate for *all* arithmetic in Topics 6–9.

---

### Interview Questions — Topic 5

#### EASY

##### Q5.1 — Convert 0x2F to decimal and to binary.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** 0x2F = 2·16 + 15 = **47**. Binary: 2=0010, F=1111 → **0010 1111**.

##### Q5.2 — Why is hexadecimal preferred over octal today?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Word sizes are powers of two that are multiples of 4 (8/16/32/64), so a hex digit = exactly one nibble (4 bits) and maps cleanly; octal's 3-bit grouping doesn't align with byte boundaries. Octal lingers mostly in Unix permissions.

#### MEDIUM

##### Q5.3 — Convert 0.1₁₀ to binary and explain what you observe.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Repeated ×2: 0.1→0.2(0)→0.4(0)→0.8(0)→1.6(1)→1.2(1)→0.4(0)→0.8(0)→… it **repeats** `0.0001100110011…₂` forever. Observation: **0.1 has no finite binary representation**, so it can't be stored exactly in fixed- or floating-point — the root cause of `0.1 + 0.2 ≠ 0.3` in IEEE 754 (Topic 9). A clean decimal fraction can be an infinite binary fraction.

##### Q5.4 — How many bits to represent N distinct values? How many distinct values in n bits?
- **Difficulty:** Medium · **Time:** ~1 min
- **Answer:** Bits needed = ⌈log₂N⌉. Values in n bits = 2ⁿ. (E.g., 1000 distinct values need ⌈log₂1000⌉ = 10 bits; 10 bits hold 1024 values.) This underlies address-line and opcode-width calculations throughout the course.

#### HARD

##### Q5.5 — A memory has 64 KB capacity and is byte-addressable. How many address lines are needed, and why? Generalize.
- **Difficulty:** Hard · **Time:** ~2–3 min
- **Answer:** 64 KB = 2¹⁶ bytes, and byte-addressable means each byte has a unique address, so we need **16 address lines** (2¹⁶ addresses). **General rule:** for a byte-addressable memory of size 2ᵏ bytes, address lines = k = log₂(capacity in bytes). If instead it were *word*-addressable with W-byte words, addresses = capacity/W, so lines = log₂(capacity/W) = k − log₂W. **Common mistake:** confusing capacity in *bits* vs *bytes*, or forgetting addressability granularity (byte vs word) — the single most frequent error in memory-sizing problems (revisited in Module VI).
- **Related:** Memory size calculations, address translation (Module VI), instruction formats (Module IV).

##### Further Reading — Topic 5
- Mano, *Digital Logic and Computer Design*, Ch. 1.
- Patterson & Hennessy, *Computer Organization and Design*, Ch. 2 & 3.

---

## 6. Binary Arithmetic

### Concept Overview

#### Definition and scope

**Binary arithmetic** is addition, subtraction, multiplication, and division performed in base 2. Because the digit set is {0,1}, the per-bit operations are trivial; the *art* is in handling **carries, borrows, overflow, and efficiency** — which is where hardware design (carry-lookahead adders, Booth multiplication) lives. We treat *unsigned* arithmetic here; signed arithmetic (two's complement) is Topic 7, and the algorithms (Booth, restoring/non-restoring division, CLA) get full worked dry-runs in Module II where the hardware is built — here we establish the operations and intuition.

#### Binary addition — the 1-bit truth table is the whole story

```
  A B | Sum Carry
  0 0 |  0    0
  0 1 |  1    0
  1 0 |  1    0
  1 1 |  0    1     ← "1+1 = 10₂": write 0, carry 1
```

Sum = A ⊕ B (XOR); Carry = A · B (AND). This is the **half-adder**. Chain them with carry-in and you get the **full adder** (Sum = A⊕B⊕Cin; Cout = AB + Cin(A⊕B)) — the atom of all arithmetic hardware (built in Module II).

**Worked example — 1101 + 1011:**

```
   carries: 1 1 1 1
            1 1 0 1   (13)
          + 1 0 1 1   (11)
          ---------
          1 1 0 0 0   (24)  ✓
```

#### Binary subtraction — two roads

1. **Direct (borrow) method** — like decimal, borrowing 2 instead of 10. Pedagogically clear, hardware-hostile (a separate subtractor).
2. **Complement method (what hardware actually does):** compute `A − B = A + (−B)` using the **two's complement** of B (Topic 7). This is the killer insight: **build only an adder; do subtraction by negating and adding.** One circuit, both operations.

**Worked example — 1010 − 0011 via direct borrow:**

```
   1 0 1 0   (10)
 - 0 0 1 1   (3)
 ---------
   0 1 1 1   (7)  ✓
```

#### Binary multiplication — shift-and-add

Multiplying by 2 is a **left shift**; multiplication is the sum of shifted multiplicand copies wherever the multiplier bit is 1 (the "long multiplication" you learned, but each partial product is either 0 or a shifted copy of the multiplicand — no multiplication table needed):

```
      1 0 1 1   (11)
    × 1 1 0     (6)
    ---------
    0 0 0 0     (×0, shift 0)
   1 0 1 1      (×1, shift 1)
  1 0 1 1       (×1, shift 2)
  -----------
  1 0 0 0 0 1 0  (66)  ✓
```

This is the basis of the **add-and-shift multiplier** and, with sign handling, **Booth's algorithm** (full dry-run in Module II). Hardware speeds it up with **Wallace/Dadda trees** (parallel partial-product reduction) and **Booth recoding** (fewer partial products).

#### Binary division — shift-and-subtract

The inverse: repeatedly subtract shifted divisor, recording quotient bits. The hardware algorithms are **restoring** and **non-restoring division** (full worked dry-runs in Module II). Division is the slowest of the four operations and the one designers most often make multi-cycle or even hand to software.

#### Real-world analogy

Binary addition is **base-10 column addition with a twitchy carry**: because each column maxes out at 1, you carry far more often, but each carry decision is a single AND gate. The whole edifice of fast adders is just "how do we stop waiting for carries to ripple all the way across?" (answer: carry-lookahead — Module II).

#### Trade-offs / failure modes

- **Overflow:** fixed-width registers can't hold a result that exceeds their range; the carry-out of the top bit signals unsigned overflow. (Signed overflow is subtler — Topic 7.)
- **Carry latency:** naïve ripple-carry addition is O(n) in delay; this is *the* motivation for carry-lookahead and other fast adders.
- **Division cost:** inherently sequential and slow; a frequent performance trap (e.g., replacing integer `/` and `%` by powers of two with shifts/masks).

#### Applications

Literally every arithmetic the machine performs; address computation; loop counters; the inner loops of cryptography and graphics. Understanding shift-equals-multiply-by-2 underlies countless optimizations (`x << 3` for `x*8`).

---

### Interview Questions — Topic 6

#### EASY

##### Q6.1 — Compute 1111 + 0001 in 4 bits. What happens?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** 1111 (15) + 0001 (1) = 1**0000**; the result needs 5 bits but only 4 are available → result wraps to **0000** with a **carry-out of 1** → **unsigned overflow**.

##### Q6.2 — How do you multiply a binary number by 8 cheaply?
- **Difficulty:** Easy · **Time:** ~20 sec
- **Answer:** **Left-shift by 3** (`x << 3`). Each left shift multiplies by 2; three shifts = ×8. (Compilers do this automatically; it's far cheaper than a multiplier.)

#### MEDIUM

##### Q6.3 — Why does hardware implement subtraction as "add the two's complement" instead of building a subtractor?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** To **reuse one adder for both add and subtract**, saving area and design effort. A − B = A + (two's complement of B) = A + (~B) + 1. In hardware: feed B through inverters and set carry-in = 1 when subtracting (a single control bit selects add vs subtract). This unification is one of the main *reasons two's complement is the dominant signed encoding* (Topic 7).

##### Q6.4 — Multiply 1101 × 0101 using shift-and-add; show partial products.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** 13 × 5 = 65.

```
        1 1 0 1     (13)
      × 0 1 0 1     (5)
      ---------
      1 1 0 1       (bit0=1, shift0)
    0 0 0 0         (bit1=0)
  1 1 0 1           (bit2=1, shift2)
0 0 0 0             (bit3=0)
-------------
1 0 0 0 0 0 1       (65)  ✓
```

#### HARD

##### Q6.5 — Ripple-carry addition is O(n) delay. Explain the bottleneck and the key idea behind carry-lookahead.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** In a ripple-carry adder, bit *i*'s carry-out depends on bit *i*'s carry-in, which depends on bit *i−1*, … so the carry must **propagate serially** across all n bits → worst-case delay ∝ n. **Carry-lookahead (CLA)** breaks the dependency by computing, for each bit, **generate** `Gi = Ai·Bi` (this bit makes a carry regardless) and **propagate** `Pi = Ai⊕Bi` (this bit passes an incoming carry). Then `C(i+1) = Gi + Pi·Ci`, which **expands into a flat Boolean expression of the inputs** — carries are computed in parallel, in O(log n) depth (with tree structures), trading more gates for far less delay. Full hardware build and worked example in Module II.
- **Related:** Carry-lookahead adder, full adder (Module II); pipeline timing depends on adder latency.

##### Further Reading — Topic 6
- Mano, *Computer System Architecture*, Ch. 3 & 10 (arithmetic).
- Patterson & Hennessy, *COD*, Ch. 3 (arithmetic for computers).

---

## 7. Signed Number Representation

### Concept Overview

#### The problem statement

Registers store only patterns of 0s and 1s — there's no minus sign in hardware. So we must **encode** negativeness into the bit pattern itself. Four schemes were tried historically; one won decisively, and *why* it won is a top-tier interview topic.

#### The four encodings (for an n-bit number)

##### 1. Sign-Magnitude

MSB = sign (0=+, 1=−); remaining n−1 bits = magnitude.

```
+5 (4-bit) = 0 101
-5 (4-bit) = 1 101
```

- **Range:** −(2ⁿ⁻¹−1) … +(2ⁿ⁻¹−1).
- **Fatal flaws:** **two zeros** (+0 = 0000, −0 = 1000) and **arithmetic is ugly** — you must compare magnitudes and signs; no single adder works. Survives only inside **floating-point** (Topic 9 uses a sign bit) where its simplicity for the *sign alone* is convenient.

##### 2. One's Complement

Negate by **flipping all bits**.

```
+5 = 0101
-5 = 1010   (flip)
```

- **Flaws:** still **two zeros** (0000 and 1111) and addition needs an **end-around carry** (the carry-out is added back in). Cleaner than sign-magnitude but still awkward. Historically used (CDC machines).

##### 3. Two's Complement — the winner

Negate by **flipping all bits and adding 1** (equivalently: `−x ≡ 2ⁿ − x mod 2ⁿ`).

```
+5 = 0101
-5: flip → 1010, +1 → 1011
check: 0101 + 1011 = 1 0000 → drop carry → 0000 ✓ (so 1011 = -5)
```

- **Range:** **−2ⁿ⁻¹ … +(2ⁿ⁻¹−1)** — asymmetric (one extra negative value, e.g., 4-bit: −8…+7).
- **Why it wins (first principles):**
  - **One zero** (0000 only) — no −0 ambiguity.
  - **Addition and subtraction use the *same* adder** as unsigned — the hardware doesn't even need to know the sign. `−5 + 3`: `1011 + 0011 = 1110 = −2` ✓. This is the decisive reason: it makes the ALU a single circuit.
  - **The MSB is a *weighted* bit** with weight −2ⁿ⁻¹: value = −2ⁿ⁻¹·bₙ₋₁ + Σ 2ⁱ·bᵢ. This is the cleanest mental model — it's just positional notation with a negative weight on the top bit.

##### 4. Excess-K / Biased

Store `value + K` as an unsigned number; subtract bias K to read. Used for **floating-point exponents** (Topic 9, bias 127 for single precision) precisely because **biased numbers sort in the same order as unsigned integers**, so a plain integer comparator can compare exponents/floats.

#### Comparison Table

| Scheme | Negate by | # of zeros | Add/Sub hardware | Range (n bits) | Used today in |
|---|---|---|---|---|---|
| Sign-Magnitude | flip MSB | 2 (±0) | complex | ±(2ⁿ⁻¹−1) | FP sign bit |
| One's Complement | flip all bits | 2 (±0) | adder + end-around carry | ±(2ⁿ⁻¹−1) | (historical) |
| **Two's Complement** | flip all + 1 | **1** | **one shared adder** | −2ⁿ⁻¹ … 2ⁿ⁻¹−1 | **all integer ALUs** |
| Excess-K | add bias K | 1 | compare-friendly | depends on K | FP exponents |

#### Overflow detection in two's complement (a classic exam point)

Overflow occurs **only when both operands have the same sign and the result's sign differs**:
- (+) + (+) = (−) → overflow; (−) + (−) = (+) → overflow.
- Mixed-sign additions **can never overflow**.
- Hardware rule: **overflow = carry-into-MSB ⊕ carry-out-of-MSB**. (Note this differs from *unsigned* overflow, which is simply carry-out of the MSB. Same bits, two different overflow conditions — a favorite trick question, see the final tricky bank.)

**Example (4-bit):** `0100 (+4) + 0101 (+5) = 1001 (−7?!)` — both inputs +, result −, → **signed overflow**; true answer +9 doesn't fit in [−8,+7].

#### Sign extension

To widen a two's-complement number, **replicate the sign bit**: `1011` (−5 in 4 bits) → `1111 1011` (−5 in 8 bits). Zero-extension (pad with 0s) is for *unsigned*. Mixing these up corrupts values — another classic bug.

#### Real-world analogy

Two's complement is a **clock (modular) arithmetic**. On a 12-hour clock, "−3 hours" = "+9 hours" — going back 3 is the same as going forward 9 because they're congruent mod 12. Two's complement is the same trick mod 2ⁿ: `−x` is represented by `2ⁿ − x`, so subtraction becomes addition that "wraps around the clock." Draw the 4-bit number wheel: 0000→…→0111 (+0..+7) then jumps to 1000 (−8)→…→1111 (−1)→back to 0000.

#### Applications

Every integer in every mainstream CPU is two's complement (it's even mandated by modern C/C++ standards as of C23/C++20). Biased representation lives in IEEE 754 exponents. Sign-magnitude lives in the IEEE 754 sign bit.

---

### Interview Questions — Topic 7

#### EASY

##### Q7.1 — Give the two's complement of 0110 0101 (8-bit).
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** Flip → 1001 1010, +1 → **1001 1011**. (Original = +101; result = −101.)

##### Q7.2 — What is the range of an 8-bit two's-complement number?
- **Difficulty:** Easy · **Time:** ~20 sec
- **Answer:** **−128 to +127** (−2⁷ to 2⁷−1). Asymmetric: one more negative than positive.

#### MEDIUM

##### Q7.3 — Why did two's complement beat one's complement and sign-magnitude?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Two decisive reasons: (1) **a single representation of zero** (no ±0), avoiding comparison ambiguity; (2) **addition and subtraction reuse the ordinary unsigned adder** — no end-around carry (one's complement) and no sign/magnitude comparison logic (sign-magnitude). This collapses the ALU to one circuit, the dominant cost-and-correctness consideration. The price is a slightly asymmetric range (−2ⁿ⁻¹ has no positive twin), a minor wart.

##### Q7.4 — Distinguish unsigned overflow from signed overflow for the same addition.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Same bit pattern, two interpretations:
  - **Unsigned overflow** = there is a **carry-out of the MSB**.
  - **Signed (two's-complement) overflow** = **carry-in to MSB ≠ carry-out of MSB** (equivalently, same-sign operands yield opposite-sign result).
  Example (4-bit) `1000 + 1000`: carry-out = 1 → *unsigned* overflow; carry-in to MSB = 0, carry-out = 1, they differ → *signed* overflow too. But `0100 + 0100 = 1000`: carry-out = 0 (no unsigned overflow), yet +4++4 = −8 → *signed* overflow. The CPU computes *both* flags (CF and OF on x86); software/compiler decides which matters.
- **Common mistake:** Assuming "overflow" is one thing. It depends entirely on the *interpretation* of the bits.

#### HARD

##### Q7.5 — Prove that in two's complement, `A − B` can be computed as `A + (~B) + 1`, and explain how one adder does both ops with a single control bit.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** Two's complement of B is `(~B) + 1 = −B (mod 2ⁿ)`. Therefore `A + (−B) = A + (~B) + 1`, which equals `A − B` modulo 2ⁿ — and modular arithmetic is exactly what a fixed-width adder performs (it discards the carry beyond bit n−1, i.e., reduces mod 2ⁿ). **Hardware:** route B through a row of XOR gates controlled by a `SUB` signal. When `SUB=0`, XOR passes B unchanged and carry-in=0 → computes A+B. When `SUB=1`, XOR inverts B (giving ~B) and carry-in is set to 1 → computes A + ~B + 1 = A − B. One adder, one control bit, both operations. This is *the* reason ALUs are compact.
- **Related:** Binary subtraction (Topic 6), ALU design / arithmetic micro-operations (Module II), the number-wheel/modular intuition.

##### Further Reading — Topic 7
- Mano, *Computer System Architecture*, Ch. 3.
- Patterson & Hennessy, *COD*, Ch. 2 (signed numbers, overflow).
- Two's complement now mandated: ISO C23 / C++20 standards.

---

## 8. Fixed-Point Arithmetic

### Concept Overview

#### Definition and motivation

**Fixed-point** representation places the radix (binary) point at a **fixed, agreed-upon position** within the bits, splitting them into an integer part and a fraction part — *without storing the point*. A `Qm.n` format means *m* integer bits and *n* fraction bits; the stored integer is the real value scaled by 2ⁿ.

> Why it exists: before cheap FPUs, and still today on **microcontrollers, DSPs, and FPGAs without a floating-point unit**, fixed-point gives **fractional arithmetic using only the integer ALU** — fast, deterministic, and area-cheap. It's the pragmatic middle ground between integers (no fractions) and floating-point (fractions but costly hardware and nondeterministic rounding).

#### Mechanism — it's just scaled integers

A `Q8.8` (16-bit) value `x` represents the real number `x / 2⁸ = x / 256`.

- Store 3.5 → `3.5 × 256 = 896` → bit pattern of 896 (`0000 0011 1000 0000`), with an implied point after bit 8.
- **Addition/subtraction:** identical to integer add/sub (same scale) — *free*.
- **Multiplication:** integer-multiply, then **shift right by n** to rescale (because `(a·2ⁿ)(b·2ⁿ) = (ab)·2²ⁿ`, one factor of 2ⁿ too many). Beware: the product needs *double width* before the shift to avoid overflow.
- **Division:** **shift left by n** first (or scale), then integer-divide, to keep the fraction.

**Worked example — Q4.4 (8-bit): 2.5 × 1.5**
```
2.5 → 2.5×16 = 40   (0010 1000)
1.5 → 1.5×16 = 24   (0001 1000)
product (full width) = 40 × 24 = 960
rescale: 960 >> 4 = 60
interpret: 60 / 16 = 3.75  ✓   (2.5 × 1.5 = 3.75)
```

#### Range vs precision trade-off (the heart of it)

For a fixed total width, **every bit you give the integer part is a bit taken from the fraction part**. `Q8.8` spans roughly −128…+127.996 with step 1/256; `Q1.15` spans only ±1 but with step 1/32768 (high precision). You choose the split based on your signal's known dynamic range — and if you choose wrong, you get **overflow** (too few integer bits) or **quantization error** (too few fraction bits). This *static* trade-off is exactly what floating-point trades away by making the point *float* (Topic 9).

#### Comparison: Fixed-Point vs Floating-Point

| Aspect | Fixed-Point | Floating-Point |
|---|---|---|
| Radix point | Fixed, implicit | Floats (encoded in exponent) |
| Hardware | Integer ALU (cheap) | Dedicated FPU (costly) |
| Speed | Fast, deterministic latency | Often slower / more area; great on FPUs |
| Range | Narrow (static) | Enormous (dynamic) |
| Precision | Uniform absolute step | Uniform *relative* precision |
| Determinism | Exact, reproducible | Rounding, platform quirks |
| Typical use | DSP, MCUs, audio, finance(scaled), graphics fractions | Scientific computing, ML, general FP |

#### Real-world analogy

Money. Banks often store cents as **integers** (`$3.57` → `357` cents) — a `Q?.2`-style fixed-point in base 10 — to get **exact** arithmetic and avoid floating-point's `0.1+0.2` surprises. The "point" is fixed two digits from the right by convention; the stored value is just an integer count of cents.

#### Trade-offs / failure modes

- **Overflow** if a sum/product exceeds the integer range (must analyze worst case).
- **Quantization / rounding error** from too few fraction bits.
- **Programmer burden:** you must track scaling factors manually; a forgotten `>> n` after a multiply is a classic bug. Languages/libraries (e.g., DSP intrinsics, `_Fract` types) help.

#### Applications

DSP filters (FIR/IIR on fixed-point DSPs), audio codecs, sensor processing on Cortex-M MCUs, retro and embedded graphics, deterministic game physics/lockstep networking, and financial systems (scaled-integer money).

---

### Interview Questions — Topic 8

#### EASY

##### Q8.1 — In Q8.8 format, what real value does the stored integer 384 represent?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** 384 / 2⁸ = 384/256 = **1.5**.

##### Q8.2 — Why use fixed-point at all when floating-point exists?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** It runs on the **integer ALU** (no FPU needed), is **fast and deterministic**, and gives **exact, reproducible** results — ideal for low-cost MCUs/DSPs and for money. The cost is limited, statically-fixed range/precision.

#### MEDIUM

##### Q8.3 — After multiplying two Q4.4 values, why must you shift right by 4, and why use a wider accumulator?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Each operand is the real value × 2⁴. Their integer product is (real×2⁴)(real×2⁴) = (realresult)×2⁸, i.e., scaled by **2⁸** instead of 2⁴ — so you **>> 4** to return to Q?.4 scaling. You need a **wider (≥ double-width) accumulator** because the raw integer product of two 8-bit values can be up to 16 bits; truncating before the shift would overflow and corrupt the high bits.

##### Q8.4 — Contrast the precision characteristic of fixed-point with floating-point.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Fixed-point has **uniform absolute precision** — the step between representable values is constant (2⁻ⁿ everywhere). Floating-point has **uniform *relative* precision** — the step grows with magnitude (fine near 0, coarse for large numbers) because the exponent scales the gap. So fixed-point is better when values share a similar magnitude and you need consistent absolute resolution; floating-point is better across a huge dynamic range.

#### HARD

##### Q8.5 — You're implementing an audio biquad filter on a Cortex-M0 (no FPU). Walk through choosing a Q-format and the overflow risks.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** Audio samples are typically normalized to [−1, +1), so coefficients and signals favor a **fractional format like Q1.15** (1 sign/integer bit, 15 fraction bits) to maximize precision in that range. Steps and risks:
  1. **Coefficient range:** biquad coefficients can exceed ±1 (e.g., feedback terms up to ±2), so coefficients may need **Q2.14** or pre-scaling — a mismatch between sample and coefficient formats must be reconciled by tracking scale explicitly.
  2. **Multiply:** Q1.15 × Q1.15 → Q2.30 in a **32-bit accumulator**; the M0 has a 32×32→32 multiply, but you want the full 64-bit product (or careful 32-bit handling) and then **shift right by 15** to return to Q1.15.
  3. **Accumulation overflow:** summing several products (the biquad has ~5 taps) can overflow Q2.30; use a **wider (e.g., 64-bit) accumulator** and **saturate** rather than wrap on final rounding to avoid audible clicks.
  4. **Rounding:** add a half-LSB before the down-shift to round-to-nearest, reducing DC bias and quantization noise.
  Net: the design is a constant negotiation between **range (avoid overflow), precision (enough fraction bits), and the MCU's multiply/accumulate width** — the fixed-point engineer's daily life. (On a Cortex-M4F with an FPU and DSP extensions, you'd likely just use single-precision float or the SIMD MAC instructions instead.)
- **Related:** DSP architecture (Module IX/embedded), saturation arithmetic, IEEE 754 (Topic 9).

##### Further Reading — Topic 8
- Yates, "Fixed-Point Arithmetic: An Introduction" (Digital Signal Labs technical note).
- ARM Cortex-M / CMSIS-DSP documentation (fixed-point Q formats and intrinsics).
- Oppenheim & Schafer, *Discrete-Time Signal Processing* (quantization effects).

---

## 9. Floating-Point Arithmetic (IEEE 754)

### Concept Overview

#### The problem statement

Fixed-point forces a **static** range/precision split (Topic 8). Scientific and general computing needs to represent **both** Avogadro's number (~6×10²³) **and** the charge of an electron (~1.6×10⁻¹⁹) in the *same* format. The answer is **scientific notation in binary** — let the radix point **float** by storing an exponent. Before standardization (pre-1985) every vendor had its own incompatible float format with different ranges, rounding, and bugs; the same program gave different answers on different machines. **IEEE 754 (1985, revised 2008 and 2019)** fixed this. **William Kahan** (UC Berkeley) led the design and won the **1989 Turing Award** largely for it; the standard's careful handling of rounding, infinities, and NaNs is one of computing's great engineering achievements.

#### The format — sign, exponent, mantissa

A float is `(−1)^sign × 1.mantissa × 2^(exponent − bias)`.

| Format | Total bits | Sign | Exponent | Mantissa (fraction) | Bias | ~Decimal digits |
|---|---|---|---|---|---|---|
| **Single (`float`)** | 32 | 1 | 8 | 23 | 127 | ~7 |
| **Double (`double`)** | 64 | 1 | 11 | 52 | 1023 | ~15–16 |
| Half (`float16`) | 16 | 1 | 5 | 10 | 15 | ~3 |
| (bonus) bfloat16 | 16 | 1 | **8** | 7 | 127 | ~2–3 |

> **The two design tricks that make IEEE 754 elegant:**
> 1. **Implicit leading 1 (the "hidden bit").** Normalized binary scientific notation always has the form `1.xxxx × 2^e` (the leading digit is necessarily 1 in binary). So we *don't store it* — we get 24 bits of precision from 23 stored mantissa bits, for free.
> 2. **Biased exponent (excess-K), not two's complement.** Storing `exponent + bias` as an unsigned field means **the bit patterns of positive floats sort in the same order as unsigned integers** — so hardware can compare floats with an *integer* comparator (after handling the sign). This is a beautiful, deliberate choice (cf. Topic 7's Excess-K).

#### Worked conversion — encode −6.25 as IEEE 754 single

```
1. Sign: negative → s = 1
2. |6.25| in binary: 6 = 110, 0.25 = .01 → 110.01₂
3. Normalize: 1.1001 × 2²   (move point left 2 places)
4. Exponent field = 2 + bias(127) = 129 = 1000 0001₂
5. Mantissa = fraction after the implicit 1 = 1001, pad to 23 bits:
   1001000 00000000 00000000
6. Assemble: s | exp(8) | mantissa(23)
   1 10000001 10010000000000000000000
   = 0xC0C8 0000
```
Decode reverses this: read sign, subtract bias from exponent, prepend the hidden 1 to the mantissa.

#### The special encodings (the part that separates novices from experts)

The exponent field's two extreme values are **reserved**:

| Exponent field | Mantissa | Meaning |
|---|---|---|
| all 0s | 0 | **±0** (sign-magnitude zero — yes, +0 and −0 both exist) |
| all 0s | ≠ 0 | **Subnormal (denormal)** — gradual underflow; *no* hidden 1, value = `0.mantissa × 2^(1−bias)` |
| 1…254 (normal) | any | **Normalized** numbers (hidden 1) |
| all 1s | 0 | **±∞** |
| all 1s | ≠ 0 | **NaN** (Not a Number): `0/0`, `√−1`, `∞−∞`, etc. |

Key behaviors interviewers probe:
- **NaN ≠ NaN** — by design, every comparison with NaN (except `!=`) is false. This is why `x != x` is a (hacky) NaN test.
- **Subnormals** give **gradual underflow** — instead of snapping tiny results to 0, precision degrades smoothly. They're correct but can be *very slow* in hardware (a real performance trap; some code sets "flush-to-zero").
- **+0 == −0** is true, but `1/+0 = +∞` while `1/−0 = −∞` — the sign of zero carries information.

#### Why floating-point is *inexact* — and the famous example

Because most decimal fractions are **infinite in binary** (Topic 5: 0.1₁₀ = 0.0001100110011…₂), they get **rounded** to fit the mantissa. Hence:

```python
>>> 0.1 + 0.2
0.30000000000000004
>>> 0.1 + 0.2 == 0.3
False
```

This is **not a bug** — it's the correct rounded result of representing 0.1, 0.2, 0.3 in binary double precision. **Never compare floats with `==`;** compare within an epsilon. (This single fact is asked constantly.)

#### Rounding modes (IEEE 754 defines five; default is the subtle one)

- **Round to nearest, ties to even** (default — "banker's rounding"; ties go to the even last digit to avoid statistical bias),
- ties away from zero, toward 0 (truncate), toward +∞, toward −∞.

#### Real-world analogy

Scientific notation you already use: `6.022 × 10²³`. The **mantissa** (6.022) carries precision; the **exponent** (23) carries range; the **point floats** to wherever the magnitude demands. IEEE 754 is exactly this in base 2 with a fixed bit budget — so as numbers get bigger, the *gaps between representable values* get bigger (uniform *relative* precision), just like you'd only quote a galaxy's mass to a few significant figures.

#### Trade-offs / failure modes

- **Rounding error accumulation** (summing many small numbers into a large one loses the small ones — motivates **Kahan summation**).
- **Catastrophic cancellation** (subtracting nearly-equal numbers annihilates significant digits).
- **Non-associativity:** `(a+b)+c ≠ a+(b+c)` in general — which is why parallel/SIMD reductions can give different bit-results, a real reproducibility headache in HPC and ML.
- **Subnormal slowdowns**, NaN propagation surprises, and the `==` trap.

#### Applications

All scientific computing, graphics (often single precision), and machine learning — where the trend is toward **lower precision** (FP16, bfloat16, FP8) to fit more compute/memory, accepting more rounding error because neural nets tolerate it. The **bfloat16** format keeps single precision's 8-bit exponent (same range, avoids overflow in training) while slashing mantissa to 7 bits — a deliberate range-over-precision choice born in Google's TPUs.

---

### Interview Questions — Topic 9

#### EASY

##### Q9.1 — Name the three fields of an IEEE 754 number and the single-precision bit split.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Sign (1) | Exponent (8) | Mantissa/Fraction (23)** for single precision; bias = 127. Double is 1 | 11 | 52, bias 1023.

##### Q9.2 — Why does `0.1 + 0.2 == 0.3` return false?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** 0.1, 0.2, 0.3 are **infinite repeating fractions in binary**, so each is **rounded** to fit 52 mantissa bits. The rounded 0.1 + rounded 0.2 sums to a value microscopically different from rounded 0.3 (`0.3000…04`). Correct behavior, not a bug. Compare floats with an epsilon tolerance instead.

#### MEDIUM

##### Q9.3 — What is the purpose of the *implicit leading 1*, and when does it *not* apply?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Normalized binary scientific notation is always `1.xxx × 2^e`, so the leading 1 is **redundant and omitted**, buying an extra bit of precision (24 effective from 23 stored in single). It **does not apply to subnormals** (exponent field all zeros), which use an implicit leading **0** and a fixed exponent `1−bias`, enabling gradual underflow toward zero.

##### Q9.4 — Why are exponents stored *biased* rather than in two's complement?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** With excess-K (bias) encoding, the **lexicographic order of the raw bit patterns matches numeric order** for positive floats (and with a sign flip trick, for all floats). That lets hardware **compare floating-point magnitudes using an ordinary unsigned-integer comparator**, simplifying sorting and comparison. Two's-complement exponents would scramble that ordering. (Same Excess-K idea as Topic 7.)

#### HARD

##### Q9.5 — Explain catastrophic cancellation with a concrete example, and why floating-point addition isn't associative.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:**
  **Cancellation:** Subtracting two nearly-equal numbers destroys precision because the leading equal digits cancel, promoting rounding error in the trailing digits to prominence. Example (single precision, ~7 digits): `1234567.0 − 1234566.0` should be `1.0`, but if each operand was itself the rounded result of earlier computation carrying ±0.5 ulp error, the difference's *relative* error explodes — the true few significant bits drown in noise. Classic real case: the quadratic formula `(−b + √(b²−4ac))/(2a)` when `b² ≫ 4ac` cancels catastrophically; the fix is the numerically stable variant using `c/(a·other_root)`.
  **Non-associativity:** Each `+` rounds its result to the nearest representable value. Consider `(1e20 + 1) − 1e20`: `1e20 + 1` rounds back to `1e20` (the `1` is below the ulp of 1e20), so the result is `0`. But `1e20 + (1 − 1e20)`... reorder to `1 + (1e20 − 1e20) = 1`. Different groupings → different results. Hence `(a+b)+c ≠ a+(b+c)` in general. **Consequences:** parallel/SIMD/GPU reductions that re-order additions are **not bit-reproducible**; compilers must not freely reassociate FP without `-ffast-math`; HPC and ML pursue deterministic reductions or Kahan/compensated summation to control error.
- **Common mistake:** Assuming FP math obeys real-number algebra (associativity, distributivity). It approximately does, but the rounding at each step breaks exact identities — the source of countless subtle bugs.
- **Related:** Rounding modes, Kahan summation, SIMD/vector reproducibility (Module VIII), bfloat16/FP8 in ML (Module IX).

##### Further Reading — Topic 9
- IEEE 754-2019 standard (and the 1985 original).
- Goldberg, "What Every Computer Scientist Should Know About Floating-Point Arithmetic," *ACM Computing Surveys* (1991) — the canonical reference.
- Kahan's lectures and notes (UC Berkeley), Turing Award 1989.
- Patterson & Hennessy, *COD*, Ch. 3.

---

## 10. Error Detection and Correction Codes

### Concept Overview

#### The problem statement

Bits get corrupted — by cosmic rays flipping a DRAM cell, noise on a bus, scratches on a disk, or interference on a wire. A stored or transmitted `1` can arrive as `0`. **Error detection** asks "did corruption happen?"; **error correction** asks "and can we fix it without retransmitting?" The entire field rests on one idea: **add controlled redundancy** so that valid codewords are "spread out" and corruption is detectable (or repairable) because it lands between valid codewords.

#### The unifying concept: Hamming distance

Named for **Richard Hamming** (Bell Labs), who, frustrated that weekend batch jobs aborted on a single error with no operator present, invented the first error-*correcting* code (published 1950). The **Hamming distance** between two codewords is the number of bit positions in which they differ. For a code with minimum distance *d* between any two valid codewords:

- to **detect** up to *k* bit errors, you need **d ≥ k + 1**;
- to **correct** up to *t* bit errors, you need **d ≥ 2t + 1**.

> **Intuition:** if valid codewords are at least distance 3 apart, a single flip lands strictly closer to the original than to any other valid word — so you can correct it by "snapping to nearest valid codeword." Distance 2 only lets you *detect* a single error (you know it's invalid but can't tell which neighbor it came from). This single inequality governs *every* code below.

#### The schemes, from simplest to real-world

##### 1. Parity bit (detect 1 error; d=2)

Append one bit so the total number of 1s is even (**even parity**) or odd (odd parity).

```
data 1011001 (four 1s, even) → even-parity bit = 0 → 10110010
data 1011000 (three 1s, odd) → even-parity bit = 1 → 10110001
```
- **Detects** any **odd** number of bit flips (1, 3, …). **Misses even** numbers of flips (two flips restore parity). **Cannot correct.** Cheapest possible scheme; used on old serial links and as a building block.

##### 2. Hamming (7,4) SEC code (correct 1 error; d=3)

Encode 4 data bits into 7 bits using **3 parity bits** placed at power-of-two positions (1, 2, 4); each parity bit covers a specific subset of positions (those whose index has a particular bit set). On reception, recomputing the parities yields a **syndrome** whose *binary value is the position of the erroneous bit* — an astonishingly elegant trick.

**Worked example — encode data `1011` (Hamming(7,4), even parity):**
```
Positions:   1   2   3   4   5   6   7
Layout:      p1  p2  d1  p3  d2  d3  d4
Data 1011 →  p1  p2  1   p3  0   1   1

p1 covers positions 1,3,5,7: bits (?,1,0,1) → need even → p1 = 0
p2 covers positions 2,3,6,7: bits (?,1,1,1) → three 1s → p2 = 1
p3 covers positions 4,5,6,7: bits (?,0,1,1) → two 1s → p3 = 0

Codeword: 0 1 1 0 0 1 1   (positions 1..7)
```
**Decode with an injected error** (flip position 5): received `0 1 1 0 1 1 1`.
```
Check c1 (pos 1,3,5,7): 0,1,1,1 → odd → 1  (LSB of syndrome)
Check c2 (pos 2,3,6,7): 1,1,1,1 → even → 0
Check c3 (pos 4,5,6,7): 0,1,1,1 → odd → 1  (MSB)
Syndrome = c3 c2 c1 = 1 0 1 = 5 → error is at position 5. Flip it back. ✓
```
The syndrome literally *names the broken bit*. Hamming(7,4) **corrects any single-bit error**.

##### 3. SECDED — Hamming + an overall parity (correct 1, detect 2; d=4)

Add one more overall parity bit (e.g., Hamming(8,4)) to reach distance 4: now you can **Single-Error-Correct and Double-Error-Detect**. This is the workhorse of **ECC memory** in servers — it silently corrects the common single-bit DRAM upset and flags (uncorrectable) double-bit errors instead of returning garbage.

##### 4. CRC (Cyclic Redundancy Check) — powerful *detection* for streams

Treat the message as the coefficients of a polynomial over GF(2); divide by a fixed **generator polynomial**; append the remainder (the CRC). The receiver redivides — a zero remainder means (very probably) no error. CRCs are excellent at catching **burst errors** (consecutive flips, common on disks/networks) and are cheap in hardware (a shift register + XORs). Used in **Ethernet (CRC-32), disk sectors, ZIP, USB, etc.** CRC **detects** but does not correct.

##### 5. Beyond (context, not exam-core)

**Reed–Solomon** (CDs/DVDs, QR codes, deep-space) corrects *burst* errors over symbols; **LDPC** and **Turbo codes** approach the Shannon limit and dominate modern wireless (5G) and storage (SSDs). These build on the same distance principle at larger scale.

#### Comparison Table

| Scheme | Distance d | Detect | Correct | Cost | Typical use |
|---|---|---|---|---|---|
| Parity | 2 | 1 (odd #) | 0 | 1 bit | legacy links, RAM parity |
| Hamming(7,4) SEC | 3 | up to 2* | 1 | 3 bits/4 | teaching, simple ECC |
| SECDED (Ham+1) | 4 | 2 | 1 | ~log n +1 | **server ECC DRAM** |
| CRC-n | varies | strong (bursts) | 0 | n bits | Ethernet, disks, USB |
| Reed–Solomon | 2t+1 (symbol) | many | t symbols | configurable | CD/DVD/QR/space |

\* a code can be operated to either correct *t* or detect more; you trade correction for detection power.

#### Real-world analogy

Spelling redundancy in language. If I write "recieve," you instantly detect *and correct* it to "receive" because English words are spread far apart in "letter-distance" — most single-letter changes don't produce another valid word, so your brain snaps to the nearest real one. A code with small Hamming distance is like a language where "cat," "cot," and "bat" all differ by one letter — a single typo could be any of them, so you can detect a typo but not reliably fix it.

#### Trade-offs / failure modes

- **Redundancy costs bits/bandwidth/area** — more correcting power means more overhead (the fundamental rate-vs-protection trade-off, bounded by Shannon).
- **Parity's blind spot:** even numbers of errors. **Hamming(7,4)'s blind spot:** it *miscorrects* a double-bit error into a wrong single-bit "fix" (why SECDED exists).
- **CRC is detection only** — great for "ask for retransmit" channels, useless when retransmission is impossible (deep space → use Reed–Solomon/LDPC instead).

#### Applications

ECC memory (data centers, where cosmic-ray bit flips at scale are routine — Google's studies found DRAM errors far more common than once assumed), storage (RAID parity, SSD LDPC), networking (Ethernet/Wi-Fi/5G), optical media, QR codes, and spacecraft telemetry.

---

### Interview Questions — Topic 10

#### EASY

##### Q10.1 — What can a single parity bit detect and not detect?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** It **detects any odd number** of bit flips (1, 3, 5…) and **cannot detect an even number** (2, 4…) because they restore the parity. It **cannot correct** anything (no way to locate the error). Hamming distance = 2.

##### Q10.2 — State the relationship between minimum Hamming distance and error detection/correction.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Detect up to *k* errors: **d ≥ k+1**. Correct up to *t* errors: **d ≥ 2t+1**. (So d=3 corrects 1; d=4 = SECDED corrects 1 / detects 2.)

#### MEDIUM

##### Q10.3 — In Hamming(7,4), why are parity bits placed at positions 1, 2, 4 (powers of two)?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** So that the **syndrome equals the binary index of the faulty bit**. Each position number's binary form indicates which parity checks cover it: parity bit at position 2ᵏ checks exactly those positions whose index has bit *k* set. Placing parity bits at the pure powers of two means each parity bit appears in exactly one check, so recomputed parities, read as a binary number, **directly point to the corrupted position** (and 000 = no error). It's a self-locating address scheme.

##### Q10.4 — Why does server memory use SECDED rather than plain Hamming SEC?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** Plain SEC (d=3) **silently miscorrects** a double-bit error — it "fixes" it to the wrong value, returning corrupt data the system trusts. SECDED (d=4) adds an overall parity bit so it can **distinguish** a single error (correct it) from a double error (flag it as uncorrectable, so the system halts or retries instead of trusting garbage). At datacenter scale, undetected silent corruption is far worse than a flagged failure.

#### HARD

##### Q10.5 — Why are CRCs preferred for network frames and disk sectors over Hamming codes, despite Hamming being able to *correct*?
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** Several reasons rooted in the *error model* and the *channel*:
  1. **Error type:** network/disk errors are typically **bursts** (many consecutive bits, e.g., a scratch or a noise spike), not isolated single-bit flips. CRCs are mathematically excellent at detecting bursts up to the generator's degree, whereas a simple Hamming code corrects only **one isolated** bit and would be overwhelmed by a burst.
  2. **Retransmission is available:** on a network or disk, if an error is *detected*, you can **ask for the data again** (ARQ) — so cheap, strong *detection* beats expensive *correction*. Correction overhead is wasted when retransmission is essentially free.
  3. **Hardware cost & coverage:** CRC is a tiny shift-register + XOR circuit yet detects a huge class of errors over long frames with low overhead per bit; per-bit Hamming correction across a large frame is far more expensive and less robust to bursts.
  4. **Layering:** When correction *is* wanted at this layer (no retransmit possible, like wireless or storage), the field uses stronger codes (Reed–Solomon, LDPC), not basic Hamming. CRC handles the "detect-and-retransmit" job; advanced FEC handles "correct-in-place."
- **Common mistake:** Thinking "correction is strictly better than detection." It's only better when **retransmission is impossible or costly**; otherwise detection + retransmit is cheaper and stronger against bursts.
- **Related:** Reed–Solomon/LDPC, Shannon limit, RAID parity, ECC DRAM (this topic), bus/serial communication (Module V).

##### Further Reading — Topic 10
- Hamming, "Error Detecting and Error Correcting Codes," *Bell System Technical Journal* (1950).
- Shannon, "A Mathematical Theory of Communication," *BSTJ* (1948) — the channel-capacity foundation.
- Tanenbaum, *Computer Networks*, Ch. 3 (parity, Hamming, CRC).
- Stallings / Mano on ECC memory; Google's DRAM-errors-in-the-wild study (Schroeder et al., 2009).

---

You now have **Topics 1–10** at full depth: the architecture/organization contract, the five functional units and the von Neumann/Harvard/modified-Harvard spectrum, the evolutionary forces (Moore vs Dennard, the three walls) that explain *why modern hardware looks the way it does*, and the complete data-representation stack — number systems → binary arithmetic → signed (two's complement) → fixed-point → IEEE 754 → error codes — each motivated from first principles, with worked examples, comparison tables, ASCII diagrams, and graded interview questions.

**Up next:**

- **Module II — Digital Logic → RTL → Micro-operations (Topics 11–21):** Boolean algebra & gates, combinational circuits (incl. the **carry-lookahead adder** built and dry-run), sequential circuits, Register Transfer Language, bus & memory transfer, and arithmetic/logic/shift micro-operations — plus the full worked dry-runs of **Booth's multiplication** and **restoring / non-restoring division** that Topic 6 deferred.

Then Modules III–X follow in curriculum order, ending with the dedicated **Tricky-Question Adversarial Bank**, the **100/50/50 question sets**, and all the **formula/cheat sheets**.

> *"There are two ways of constructing a software design: one way is to make it so simple that there are obviously no deficiencies, and the other way is to make it so complicated that there are no obvious deficiencies."* — **C. A. R. Hoare**, 1980 Turing Award lecture. The same is true of hardware. Everything ahead is the field's long argument with that sentence.

---
---

## Continuation (Part 2)

---

## Navigation

| ◀ Previous | Up | Next ▶ |
|---|---|---|
| — | [Index](00-index.md) | [Module II — Digital Logic → Micro-operations](module-2-digital-logic-to-microoperations.md) |
