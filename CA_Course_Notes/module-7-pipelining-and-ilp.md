> **[◀ Index](00-index.md)** · Module **VII of X** · **Prev:** [Module VI](module-6-memory-systems.md) · **Next:** [Module VIII](module-8-architectural-styles-and-parallel-systems.md)

---

# MODULE VII — PIPELINING & INSTRUCTION-LEVEL PARALLELISM

> **Where we are.** Module III built the instruction cycle and noticed it is *wasteful*: in any single sub-phase (fetch, decode, execute…), most of the datapath sits idle. Module IV gave us a clean RISC-style instruction set and ended at **precise exceptions** and the **reorder buffer**; Module VI gave us the **memory hierarchy** and the doctrine "**hide latency, don't reduce it**," plus non-blocking caches and memory-level parallelism. Module VII is where all of that converges. We **overlap computation** the way the hierarchy overlaps memory: first with the **pipeline** (an assembly line for instructions), then by confronting the three **hazards** that overlap creates, then by extracting more parallelism — **ILP**, **superscalar** issue, and **out-of-order execution** — and finally by studying the two classic dynamic-scheduling engines, **scoreboarding** and **Tomasulo's algorithm**, that make modern out-of-order cores possible. The reorder buffer that Modules IV and VI kept pointing to is built here.

---

## 60. Pipeline Processing

### Concept Overview

#### Definition

**Pipelining** overlaps the execution of multiple instructions by splitting instruction processing into a sequence of **stages**, each handled by dedicated hardware, so that **different instructions occupy different stages simultaneously** — exactly like an assembly line. While instruction *i* is being executed, instruction *i+1* is being decoded and instruction *i+2* is being fetched. It is the single most important throughput technique in processor design and the foundation of every modern CPU.

#### The motivation — the serial cycle wastes hardware

Module III's instruction cycle is **sequential**: fetch, then decode, then execute, then write back — one phase at a time. During fetch, the ALU is idle; during execute, the fetch logic is idle. At any moment, **most of the processor is doing nothing**. Pipelining fixes this by keeping **every stage busy on a different instruction**, turning idle hardware into throughput — the same insight as a factory line where each worker repeats one specialized task rather than one worker building each car end-to-end.

#### The classic 5-stage RISC pipeline

The canonical (MIPS/textbook) pipeline divides instruction processing into five stages, separated by **pipeline registers** that latch each stage's results for the next:

| Stage | Name | Work |
|---|---|---|
| **IF** | Instruction Fetch | read instruction from I-cache; increment PC |
| **ID** | Instruction Decode / register read | decode opcode; read source registers; sign-extend immediates |
| **EX** | Execute / address calc | ALU operation, or compute memory address, or evaluate branch |
| **MEM** | Memory access | load/store data cache access (only loads/stores use it) |
| **WB** | Write Back | write result to the register file |

```
 Space-time (Gantt) diagram — one instruction enters per cycle:

 cycle:    1    2    3    4    5    6    7    8    9
 I1:      IF   ID   EX   MEM  WB
 I2:           IF   ID   EX   MEM  WB
 I3:                IF   ID   EX   MEM  WB
 I4:                     IF   ID   EX   MEM  WB
 I5:                          IF   ID   EX   MEM  WB
                          ↑ steady state: all 5 stages busy, 1 instr completes/cycle
```

#### Latency vs throughput — the crucial distinction

Pipelining **does not make a single instruction faster** — instruction I1 still takes 5 stages (in fact slightly *longer*, due to pipeline-register overhead). What it improves is **throughput**: once the pipeline is full, **one instruction completes every cycle** (ideal CPI = 1), versus one every 5 cycles unpipelined. This is the same latency-vs-bandwidth distinction as Module VI's memory system: **you overlap many in-flight operations to raise the completion rate, without shortening any single operation.** A car wash doesn't wash your car faster, but it processes far more cars per hour.

#### Speedup analysis (the canonical numericals)

**Cycle-count model:** for a **k-stage** pipeline executing **n** instructions, the first instruction takes k cycles to fill the pipe, then one completes each subsequent cycle:
$$ T_{pipe} = k + (n-1) \text{ cycles}, \qquad T_{unpipe} = n \times k \text{ cycles} $$
$$ \text{Speedup} = \frac{nk}{k + n - 1} \xrightarrow[n \to \infty]{} k $$
**Worked:** k = 5, n = 1000 → T_pipe = 5 + 999 = 1004; T_unpipe = 5000; **speedup = 5000/1004 ≈ 4.98 ≈ 5** (≈ number of stages, for large n). The **fill/drain overhead** (the "+k−1") is negligible when n is large but matters for short instruction runs (e.g., between branches).

**Clock-period model (why speedup < k in reality):** if the unpipelined cycle does everything in 5 ns, an ideal 5-stage pipeline would clock at 1 ns — *but* each stage adds **pipeline-register (latch) overhead** (setup + propagation, say 0.2 ns), so the pipelined cycle is ~1.2 ns:
$$ \text{Speedup} = \frac{5\,\text{ns}}{1.2\,\text{ns}} \approx 4.17 \;(\text{not } 5). $$
This is why **you can't pipeline infinitely deep**: register overhead becomes a larger fraction of each ever-shorter stage, and **imbalanced stages** (the pipeline clock is set by the *slowest* stage) waste time — so stages must be balanced, and there's an optimal depth past which deeper pipelining *hurts* (more overhead, worse hazard penalties — Topic 61).

#### Real-world analogy

**Doing laundry for four loads** with a washer (30 min), dryer (40 min), and folding (20 min). **Sequential:** finish load 1 completely (90 min) before starting load 2 → 4 × 90 = 360 min. **Pipelined:** as soon as load 1 leaves the washer, load 2 goes in; while load 1 dries, load 2 washes, etc. — all three machines run on different loads at once. Total drops to roughly the time to fill the pipe plus one stage per remaining load. The *single* load still takes 90 minutes (latency unchanged), but **loads-per-hour (throughput) soars**. And the rhythm is set by the **slowest machine** (the 40-min dryer = the slowest stage sets the clock), and an extra basket-swap between machines is the **pipeline-register overhead**.

#### Trade-offs / applications

- **Pros:** dramatically higher throughput (ideal CPI → 1), better hardware utilization, higher clock (shorter stages). **Cons:** **hazards** (Topic 61) break the ideal 1-CPI; **register overhead** and **stage imbalance** cap depth; **branch/flush penalties** grow with depth; increased complexity and power. There is an **optimal pipeline depth** (empirically ~10–20 stages for general-purpose cores; the Pentium 4's ~20–31 stages overreached, hurting per-clock efficiency and power — a cautionary tale).
- **Applications:** every modern CPU is pipelined (from simple 3-stage microcontrollers to ~14–20-stage high-performance cores); GPUs, DSPs, and even non-CPU dataflow hardware pipeline aggressively. Pipelining is also the conceptual basis for the superscalar/OoO machinery in the rest of this module.

---

### Interview Questions — Topic 60

#### EASY

##### Q60.1 — Does pipelining reduce the latency of a single instruction? What does it improve?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **No** — a single instruction still passes through all stages (and takes slightly *longer* due to pipeline-register overhead). Pipelining improves **throughput**: once the pipe is full, **one instruction completes per cycle** (ideal CPI = 1) instead of one every k cycles. It raises the completion *rate*, not per-instruction speed — the latency-vs-throughput distinction.

##### Q60.2 — Name the five stages of the classic RISC pipeline.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **IF** (Instruction Fetch), **ID** (Instruction Decode / register read), **EX** (Execute / ALU / address calc), **MEM** (Memory access), **WB** (Write Back).

#### MEDIUM

##### Q60.3 — A 4-stage pipeline runs 500 instructions. Give cycle count and speedup vs unpipelined; then explain why real speedup is less than 4.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** T_pipe = k + (n−1) = 4 + 499 = **503 cycles**; T_unpipe = n×k = 500×4 = **2000 cycles**; **speedup = 2000/503 ≈ 3.98 ≈ 4**. Real speedup is **less than 4** because: (1) **pipeline-register overhead** — each stage adds latch setup/propagation, so the pipelined clock period is more than (unpipelined)/4; (2) **stage imbalance** — the clock is set by the *slowest* stage, so unequal stages waste time; (3) **hazards** (Topic 61) insert stall cycles, raising CPI above 1; (4) **fill/drain overhead** for short runs. The "+k−1" fill cost is the visible part here (503 vs ideal 500).

#### HARD

##### Q60.4 — Why is there an optimal pipeline depth — why doesn't deeper always mean faster?
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** Deeper pipelining shortens each stage (raising clock frequency) but runs into three compounding costs that eventually dominate:
  - **(1) Pipeline-register overhead becomes a larger fraction.** Each stage boundary needs a latch with fixed setup + clock-to-Q + clock-skew overhead (say ~0.1–0.2 ns). If useful logic per stage is 1 ns, overhead is ~15%; split that stage in two (0.5 ns each) and overhead is now ~30% of each stage — you're increasingly clocking the *latches*, not doing work. As depth → ∞, the clock period approaches the per-stage overhead and frequency gains vanish (**diminishing returns**), while power (clocking all those registers) keeps rising.
  - **(2) Hazard penalties scale with depth.** A **branch misprediction** flushes the pipeline, and the penalty ≈ **pipeline depth** (Topic 65) — a 30-stage pipe loses ~30 cycles per misprediction vs ~3 for a 5-stage. **Load-use and dependency stalls** also stretch as latencies span more stages. So deeper pipelines have **higher CPI** from hazards, partly canceling the higher clock. The CPU's performance is freq/CPI (roughly IPC×freq), and deepening trades **more frequency for worse CPI** — past a point, CPI degrades faster than frequency improves.
  - **(3) Power and complexity.** Higher frequency raises dynamic power (P ∝ f·V²·C) and demands higher voltage (worsening V² and leakage), and the deeper machine needs more forwarding paths, bigger branch predictors, and deeper speculation/recovery — more area, power, and design risk.
  The result is a **U-shaped (really inverted-U for performance) curve**: performance rises with depth, peaks, then *falls*. Empirically the optimum for general-purpose cores is roughly **10–20 stages** (the exact number depends on workload branch behavior and circuit technology — studies like Hartstein & Puzak put the optimum around 10–15 effective stages for typical workloads, higher for throughput-tuned ones). The **canonical cautionary tale is the Intel Pentium 4 (NetBurst)**: its ~20-stage (later ~31-stage "Prescott") pipeline chased clock frequency (marketed as GHz), but mispredictions and stalls cost so many cycles, and power/heat rose so steeply, that **per-clock efficiency suffered** — Intel ultimately abandoned NetBurst and returned to a **shorter, wider, more efficient pipeline** (the Core microarchitecture, derived from the Pentium-M/P6 lineage). This is a direct architectural lesson: **frequency is not performance; performance is frequency ÷ CPI ÷ work-per-instruction**, and deep pipelining sacrifices CPI and power for frequency, so there is a real optimum. (It also helped end the "GHz race" and pivot the industry toward multicore — Module VIII.)
- **Common mistake:** Equating higher clock frequency with higher performance. The Pentium 4 had high GHz but mediocre IPC; performance is the *product* of frequency and IPC, and deep pipelines trade one for the other.
- **Related:** Branch misprediction penalty (Topic 65), hazards (Topic 61), power wall & the multicore pivot (Module I, Module VIII), CPI/performance equation.

##### Further Reading — Topic 60
- Patterson & Hennessy, *COD*, Ch. 4 (the processor: pipelining).
- Hennessy & Patterson, *A Quantitative Approach*, App. C & Ch. 3.
- Hartstein & Puzak, "The Optimum Pipeline Depth for a Microprocessor," ISCA 2002.

---

## 61. Pipeline Hazards

### Concept Overview

#### Definition

A **hazard** is a situation that **prevents the next instruction from executing in its designated clock cycle**, breaking the ideal one-instruction-per-cycle flow and forcing **stalls (bubbles)** that raise CPI above 1. Hazards are the *price of overlap*: by running instructions concurrently, we create conflicts that a purely serial machine never faced. There are three classes, each arising from a specific kind of overlap.

#### 1. Structural hazards — resource conflicts

Two instructions need the **same hardware resource in the same cycle**. Classic example: a **single, unified memory port** — in cycle 4 of the diagram, I1 is in MEM (accessing memory for a load) while I4 is in IF (fetching from the same memory). One must stall.
- **Fix:** **duplicate the resource** — separate **instruction and data caches** (a *Harvard* split inside the core, Module I), multiple register-file write ports, pipelined functional units. Most structural hazards are designed away by replication; where replication is too costly (e.g., a single divider), the pipeline **stalls**.

#### 2. Data hazards — dependency conflicts

An instruction needs a value that a **prior, still-in-flight instruction hasn't produced yet**. Three dependency types (named by the order of the conflicting accesses):

| Hazard | Pattern | Meaning | In simple in-order pipeline? |
|---|---|---|---|
| **RAW** (Read After Write) | I2 reads what I1 writes | **true (flow) dependence** — real data need | **Yes** — the main hazard |
| **WAR** (Write After Read) | I2 writes what I1 reads | **anti-dependence** — name reuse | No (only with reordering/OoO) |
| **WAW** (Write After Write) | I2 writes what I1 writes | **output dependence** — name reuse | No (only with reordering/OoO) |

> **In a simple in-order pipeline, only RAW matters** (instructions read and write in program order). **WAR and WAW are "false"/name dependencies** that appear only when instructions are **reordered** (out-of-order, Topic 64) — and they're removable by **register renaming** (Topics 64, 67). This distinction is central to the whole module.

**Example (RAW):**
```
 add R1, R2, R3   ; I1 produces R1 in its WB (cycle 5)
 sub R4, R1, R5   ; I2 needs R1 in its EX (cycle 3) — but R1 isn't written until cycle 5!
```
**Solutions to RAW:**
- **Forwarding / bypassing:** route the ALU result **directly from where it's produced (end of EX) to where it's needed (start of the next EX)**, *before* it's written back. This eliminates most RAW stalls — the result exists in the pipeline registers; just forward it.
  ```
  add R1,..  IF ID EX→──┐ MEM WB
  sub ..R1.. IF ID  ┌─→ EX  MEM WB      (forward EX/MEM result into sub's EX — no stall)
  ```
- **The load-use hazard (forwarding's limit):** a **load** produces its value only after **MEM** (cycle 4), but the following instruction needs it in **EX** (cycle 4 of *its* timeline = the load's MEM). Forwarding can't send data *backward in time*, so **one stall (bubble) is unavoidable** even with full forwarding:
  ```
  lw  R1, 0(R2)  IF ID EX MEM→──┐ WB
  add R3, R1, R4 IF ID  ⊗ (stall) EX MEM WB   (1 bubble; then forward MEM→EX)
  ```
  Compilers **schedule an independent instruction into the load-delay slot** to fill the bubble.
- **Stalling:** when forwarding can't help, insert bubbles until the value is ready.

#### 3. Control hazards (branch hazards) — the next-PC problem

After a **branch**, the pipeline doesn't know **which instruction to fetch next** until the branch is resolved (in EX or later), but it must fetch *something* every cycle. Guessing wrong means the speculatively-fetched instructions must be **flushed (squashed)** — the **misprediction penalty ≈ number of stages between fetch and branch resolution**.
- **Solutions:** (1) **stall** until resolved (simple, costly); (2) **branch prediction** (Topic 65) — guess and speculate, flush on miss (the dominant solution); (3) **delayed branch / branch delay slot** — the ISA defines the instruction *after* the branch to always execute (the compiler fills it); a historical MIPS trick that exposed pipeline depth in the ISA and **aged badly** (it assumes a fixed depth, breaking on deeper/superscalar machines — a cautionary ISA-leakage example, cf. Module IV); (4) **resolve branches earlier** (move comparison to ID) to shrink the penalty.

#### CPI with hazards (the quantitative payoff)

$$ \text{CPI} = \text{CPI}_{ideal}\,(=1) + \text{stalls per instruction} $$
**Worked:** 30% loads, half causing a 1-cycle load-use stall → +0.30×0.5×1 = 0.15. 20% branches, 10% mispredicted, 3-cycle penalty → +0.20×0.10×3 = 0.06. 
$$ \text{CPI} = 1 + 0.15 + 0.06 = \textbf{1.21}. $$
So hazards turned an ideal CPI of 1 into 1.21 — a ~21% throughput loss, *entirely* from stalls. This is why forwarding, prediction, and scheduling matter: each term is a target for optimization.

#### Real-world analogy

On the laundry line (Topic 60): a **structural hazard** is two loads needing the **one** dryer at once. A **data hazard** is needing to fold a shirt (later instruction) that's **still in the dryer** (result not ready) — you either **wait** (stall) or grab it the instant it's tumbling-done and hand it straight to the folder (**forwarding**). A **control hazard** is **not knowing whether the next load is whites or colors until you finish the current one** — you **guess** and pre-load the washer (speculation); if you guessed wrong, you must **pull it back out** (flush) and reload correctly (misprediction penalty).

#### Trade-offs / applications

- Hazards are the fundamental tax on overlap; the entire rest of this module is, in a sense, **techniques to pay less hazard tax**: forwarding (RAW), renaming (WAR/WAW), prediction (control), and OoO (work around stalled instructions). Each technique adds hardware/complexity to recover CPI.
- **Applications:** forwarding networks and hazard-detection units are in every pipelined CPU; load-delay scheduling is a standard compiler optimization; branch prediction is one of the largest hardware investments in modern cores; the RAW/WAR/WAW taxonomy is the language of all dynamic scheduling (Topics 64, 66, 67).

---

### Interview Questions — Topic 61

#### EASY

##### Q61.1 — Name the three classes of pipeline hazards.
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Structural** (resource conflicts), **Data** (dependencies — RAW/WAR/WAW), and **Control** (branch / next-PC) hazards.

##### Q61.2 — What is forwarding (bypassing) and which hazard does it address?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Forwarding** routes a result **directly from where it's produced (e.g., end of EX) to where a later instruction needs it (start of EX)**, before it's written back to the register file. It addresses **RAW data hazards**, eliminating most stalls by supplying the value from a pipeline register instead of waiting for write-back.

#### MEDIUM

##### Q61.3 — Why does a load-use hazard cause a stall even with full forwarding, while an ALU-result RAW does not?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** An **ALU result** is available at the **end of EX**, and the dependent instruction needs its operand at the **start of its EX** — which is the *next* cycle — so forwarding (EX→EX) supplies it **just in time, no stall**. A **load** produces its value only at the **end of MEM** (one stage *later* than EX), but the dependent instruction needs it at the **start of its EX**, which occurs in the **same cycle as the load's MEM** — the data isn't ready yet. Forwarding can't send data *backward in time*, so **one bubble is unavoidable**; after that stall, the loaded value can be forwarded (MEM→EX). Compilers hide this by scheduling an independent instruction into the load-delay slot.

#### HARD

##### Q61.4 — Explain why WAR and WAW hazards don't occur in a simple in-order pipeline but do under out-of-order execution, and how register renaming eliminates them.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** **Why they're absent in-order:** in a simple in-order pipeline, instructions **read their operands and write their results in program order** (reads in ID, writes in WB, and instructions enter/leave stages in sequence). A **WAR hazard** (instruction B writes a register that earlier instruction A still needs to read) can't manifest because A reads **before** B writes — program order guarantees it. A **WAW hazard** (B writes the same register A writes, and B's write must not land before A's) can't manifest because writes happen in order. So only **RAW** (a true data flow: B genuinely needs A's not-yet-produced value) is a real hazard. **Why they appear out-of-order:** once instructions **execute and complete in a different order than program order** (Topic 64), these orderings break. If B is allowed to write its result *before* A reads the old value of that register → **WAR violation** (A reads B's new value, wrong). If B writes before A writes the same register → **WAW violation** (the final value is A's, but it should be B's, the program-later writer). Crucially, **WAR and WAW are not real data dependencies** — B doesn't *need* A's data; they merely **reuse the same register *name***. They're **name (false) dependencies**, artifacts of having a **limited set of architectural register names** that the compiler recycles. **How renaming eliminates them:** give the machine a **large pool of physical registers** and **rename** each architectural-register *write* to a **fresh physical register**, updating a map from architectural→physical names. Now A's "R1" and B's "R1" become **different physical registers** (say P12 and P37), so B writing P37 can't clobber A's read of P12 (WAR gone) and the two writes target different physical registers with the map deciding the final visible value (WAW gone). Only **RAW** survives — and it must, because it's a genuine data flow (B reads the *physical* register A produces). This is why **register renaming is the enabling trick of out-of-order execution**: it strips away the false dependencies that program-order naming imposed, exposing the *true* dataflow and letting independent instructions execute in any ready order. **Tomasulo's algorithm (Topic 67)** implements renaming implicitly via **reservation-station tags**; modern cores use explicit **physical register files** with a rename map. The deep point: **architectural registers are a naming abstraction with too few names; renaming restores the abundance the dataflow actually needs** — converting a 1960s scarcity (few registers) into a non-problem, and revealing that WAR/WAW were never about data at all, only about recycled names. (This also connects to compilers: good register allocation *minimizes* false dependencies in-order, but hardware renaming makes the point moot for OoO.)
- **Common mistake:** Calling WAR/WAW "data hazards" without qualification. They're **name/false dependencies**, removable by renaming — fundamentally different from true RAW dependencies, which renaming cannot remove.
- **Related:** Out-of-order execution (Topic 64), register renaming, Tomasulo (Topic 67), dependence types (Topic 62).

##### Further Reading — Topic 61
- Patterson & Hennessy, *COD*, Ch. 4 (hazards, forwarding, stalls).
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 & App. C.

---

## 62. Instruction-Level Parallelism (ILP)

### Concept Overview

#### Definition

**Instruction-Level Parallelism (ILP)** is the degree to which the instructions of a program can be **executed simultaneously** because they are **independent** of one another. It's a property of the program (its dependency structure) that hardware and compilers try to **exploit** to do more work per cycle. Pipelining exploits ILP by *overlapping* instructions; superscalar and out-of-order execution exploit *more* of it by issuing several at once and reordering them.

#### Why ILP exists and what limits it

Consecutive instructions are often **independent** (computing different things), so in principle they could run in parallel. But four kinds of **dependence** constrain how much parallelism is actually available:

1. **True data dependence (RAW):** instruction B reads what A produces — B **must** wait for A. This is **fundamental** and cannot be removed (it's the actual computation). The chain of true dependences forms the **critical path / dataflow limit** — the theoretical floor on execution time no matter how much hardware you have.
2. **Name dependences (WAR, WAW):** B reuses a register/memory *name* A uses, without needing A's data. **Removable by renaming** (Topic 61) — not a real limit given enough physical registers.
3. **Control dependence:** an instruction's execution depends on a **branch** outcome. Handled by **branch prediction + speculation** (Topic 65) — speculatively execute past branches, squash if wrong. So control dependence is *softened* but not free.
4. **Resource / structural limits:** finite functional units, issue width, register ports, cache bandwidth — practical ceilings.

> **The dataflow limit:** even with infinite hardware, perfect prediction, and unlimited renaming, a program can't run faster than its **longest chain of true (RAW) dependences**. ILP is bounded by this critical path. A long dependent chain (e.g., `a = a+1` repeated, each needing the previous) has **ILP ≈ 1** regardless of hardware; a wide set of independent operations (e.g., summing independent partial sums) has high ILP.

#### Two ways to exploit ILP — hardware vs software

| Approach | Who finds the parallelism | Examples |
|---|---|---|
| **Dynamic (hardware)** | the CPU **at runtime** | superscalar issue, **out-of-order execution**, dynamic branch prediction, speculation (Topics 63–67) |
| **Static (software)** | the **compiler** at compile time | instruction scheduling, **loop unrolling**, software pipelining, **VLIW** (compiler packs parallel ops) |

Real machines combine both: compilers schedule to expose ILP; hardware extracts more dynamically. **VLIW** (Topic 63) bets entirely on the compiler; superscalar OoO bets on hardware; most mainstream CPUs are hardware-dynamic because runtime information (cache misses, branch outcomes) is unavailable to the compiler.

#### Exposing ILP: loop unrolling (a concrete example)

A loop's body often has limited ILP *within one iteration* but high ILP *across iterations* (different iterations are independent). **Unrolling** replicates the body to expose that cross-iteration parallelism and amortize loop overhead:
```
 Original (low exposed ILP, much overhead):       Unrolled ×4 (more independent work per branch):
   for i in 0..N:                                   for i in 0..N step 4:
     a[i] = a[i] + s                                  a[i]   = a[i]   + s   ┐
     (1 add + loop branch + counter per element)      a[i+1] = a[i+1] + s   │ 4 INDEPENDENT adds
                                                       a[i+2] = a[i+2] + s   │ → overlap freely;
                                                       a[i+3] = a[i+3] + s   ┘ 1 branch per 4 elems
```
Unrolling (1) **exposes independent operations** the hardware/compiler can overlap, (2) **amortizes loop overhead** (one branch+counter update per 4 elements instead of per element), and (3) enables **software pipelining** (overlapping the load of iteration i+1 with the compute of iteration i to hide load latency). Cost: **code bloat** (I-cache pressure) and more registers needed → unroll factor is a trade-off.

#### The ILP wall (a pivotal limitation)

Decades of research (and ever-wider OoO machines) hit **diminishing returns**: real programs have **limited extractable ILP**. Classic limit studies (e.g., David Wall, 1991) found that with realistic (even generous) hardware, sustainable ILP is often only a **handful of instructions per cycle** — and pushing wider/deeper costs **quadratically more hardware and power** for marginal gains (wider issue needs more ports, bigger windows, more complex dependency checks — the **complexity wall**). Combined with the **power wall** (Module I), this is *the* reason the industry **pivoted from extracting more ILP from one thread to running many threads/cores** — **thread-level parallelism (multicore)** and **data-level parallelism (SIMD/GPU)** — the subject of Module VIII. ILP didn't die, but its growth stalled, redirecting the field.

#### Real-world analogy

ILP is like **how many cooking tasks in a recipe can be done at once**. Some steps are **truly dependent** (you can't ice the cake before it bakes — RAW, the critical path), and no number of cooks helps. Others just **reuse the same bowl** (name dependence — get another bowl = renaming, problem gone). Some depend on a **taste-test decision** ("if too bland, add salt" — control dependence — guess and proceed = speculation). With enough cooks (functional units) and prep (renaming/prediction), you parallelize everything *except* the unavoidable bake-then-ice chain — and beyond a few cooks, the kitchen just gets crowded (diminishing returns / complexity wall), so you open a **second kitchen** (another core) instead.

#### Trade-offs / applications

- **ILP is real but bounded** — exploitable up to the dataflow limit, then blocked by true dependences and practical resource/complexity/power limits. Aggressive ILP extraction (wide OoO) yields steadily diminishing returns at steeply rising cost — the reason single-thread performance growth slowed and multicore took over.
- **Applications:** every superscalar OoO core (Topics 63–64) is an ILP-extraction engine; compilers expose ILP via scheduling/unrolling; VLIW/DSPs push static ILP; and the *limits* of ILP directly motivated multicore, SIMD, and GPUs (Module VIII). Understanding ILP and its ceiling explains the entire post-2005 trajectory of computing.

---

### Interview Questions — Topic 62

#### EASY

##### Q62.1 — What is instruction-level parallelism?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** The degree to which a program's instructions can execute **simultaneously because they are independent**. It's a property of the program's dependency structure that pipelining, superscalar issue, and out-of-order execution exploit to do more work per cycle.

##### Q62.2 — Which dependence type fundamentally limits ILP and cannot be removed?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **True data dependence (RAW)** — a genuine flow of data from a producer to a consumer. It forms the **critical path / dataflow limit** and can't be eliminated (it's the actual computation), unlike name dependences (WAR/WAW), which renaming removes, or control dependences, which prediction softens.

#### MEDIUM

##### Q62.3 — How does loop unrolling expose ILP, and what does it cost?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Different loop iterations are often **independent**, but within a single iteration there's little parallelism and a lot of overhead (branch + counter update per element). **Unrolling** replicates the body (e.g., ×4) so several **independent iterations' operations sit together**, which the hardware/compiler can **overlap freely**, while the **loop overhead is amortized** (one branch per 4 elements) and **load latency can be hidden** via software pipelining (prefetch next iteration's data while computing this one). **Costs:** **code bloat** (more instructions → I-cache pressure), **higher register pressure** (more live values), and reduced benefit if iteration count isn't a multiple of the unroll factor (cleanup code). So the unroll factor is a tuned trade-off.

#### HARD

##### Q62.4 — What is the "ILP wall," and how did hitting it reshape processor design?
- **Difficulty:** Hard · **Time:** ~5 min
- **Answer:** The **ILP wall** is the empirical finding that **the amount of instruction-level parallelism extractable from a single thread is limited** — and that pushing past a few instructions per cycle costs **disproportionately (super-linearly) more hardware and power for shrinking returns**. **Why it exists:** (1) **True dependences** cap parallelism at the dataflow critical path — many real programs (pointer chasing, dependent arithmetic, control-heavy code) have inherently low ILP (often ~1–2 sustained IPC) no matter the hardware. (2) **Branch limits** — even 95–98% prediction means mispredictions every ~20–50 instructions, bounding how far ahead you can usefully speculate. (3) **The complexity wall** — extracting more ILP requires **wider issue** (more decoders, more functional units), a **larger instruction window** (to find independent instructions farther ahead), and **more register ports and forwarding paths**; critically, the **dependency-checking and wakeup/select logic scales roughly quadratically with issue width and window size**, so doubling width far more than doubles the area, power, and timing pressure — and may *lower* the clock. (4) **The power wall** (Module I) — all that speculative machinery burns energy, much of it on **wrong-path (squashed) work** that does nothing useful. **Limit studies** (notably David Wall, "Limits of Instruction-Level Parallelism," 1991, and others) showed that even with aggressive/idealized hardware, **sustainable ILP for general code is modest** (single digits), and real machines achieve less. **How it reshaped design:** once **single-thread performance via ILP** showed steeply diminishing returns *and* Dennard scaling ended (Module I) so you couldn't just clock higher, the industry **pivoted around 2004–2006 to explicit parallelism**: (a) **multicore / thread-level parallelism (TLP)** — put many cores on a die and run multiple threads/programs, shifting the burden of finding parallelism from hardware (per-thread ILP) to software (parallel programming) (Module VIII); (b) **simultaneous multithreading (SMT/Hyper-Threading)** — fill an OoO core's unused ILP slots with instructions from *another* thread, converting hard-to-find ILP into easier-to-find TLP; (c) **data-level parallelism (SIMD/vector, GPUs)** — exploit the abundant parallelism in data-parallel workloads (graphics, ML, HPC) with wide lockstep execution rather than discovering ILP per instruction (Module VIII). So the ILP wall is one of the two great inflection points (with the power wall) that **ended the "free lunch" of automatically-faster single threads** and **launched the multicore/heterogeneous era** — famously captured by Herb Sutter's 2005 essay *"The Free Lunch Is Over."* Importantly, ILP techniques didn't vanish — every core is still a wide OoO ILP engine — but ILP **stopped being the growth axis**, and parallelism the *programmer* must expose (threads, vectors) took over. The deep lesson: **there's only so much hidden parallelism in a sequential instruction stream; beyond it, you must change the programming model to expose explicit parallelism** — hardware can't conjure ILP that the algorithm's dataflow doesn't contain.
- **Related:** The power wall & Dennard scaling (Module I), multicore/SMT/SIMD (Module VIII), out-of-order complexity (Topic 64), Amdahl's Law (Module VIII).

##### Further Reading — Topic 62
- Wall, "Limits of Instruction-Level Parallelism," ASPLOS 1991 (DEC WRL TN-15).
- Sutter, "The Free Lunch Is Over," *Dr. Dobb's Journal* (2005).
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 (ILP).

---

## 63. Superscalar Processors

### Concept Overview

#### Definition

A **superscalar** processor **issues and executes more than one instruction per clock cycle** by replicating pipeline resources — multiple fetch/decode slots and multiple parallel **functional units** — so it can sustain **IPC > 1** (equivalently **CPI < 1**). Where a scalar pipeline (Topic 60) completes at most one instruction per cycle, a 4-wide superscalar can complete up to four. It is the hardware width dimension of exploiting ILP (Topic 62).

#### Mechanism — width everywhere

To issue *w* instructions per cycle, **every stage must be widened**:
```
 scalar (1-wide):           superscalar (e.g., 4-wide):
  IF  → ID → EX → MEM → WB    IF ┌─ ID ─ rename ─┐  ┌ ALU1 ┐
                              (fetch  ─ ID ────────┤ issue├─ ALU2 ┤ → ... → commit
                               4 at   ─ ID ────────┤ queue│  LSU  │
                               once)  ─ ID ────────┘  └────┘  FPU  ┘
```
- **Wide fetch** — fetch a *block* of instructions per cycle (bounded by I-cache bandwidth and branches; a taken branch may truncate the fetch block — motivating good branch prediction and BTBs, Topic 65).
- **Parallel decode/rename** — decode and (in OoO) rename multiple instructions at once.
- **Multiple functional units** — several ALUs, one or more **load/store units (LSU)**, **FP units**, **branch units** — so independent instructions execute simultaneously.
- **Dependency checking across the issue group** — hardware must detect dependences *among the w instructions issued together* (intra-group hazards) plus against in-flight instructions.
- **More register-file ports and forwarding paths** — w instructions reading 2 operands each need ~2w read ports, plus w write ports and a denser bypass network.

#### Static vs dynamic, and the VLIW alternative

| Style | Parallelism found by | Reordering | Examples |
|---|---|---|---|
| **In-order superscalar** | hardware (issue width) | none (issue in order, stall on hazard) | early Pentium, some efficiency cores |
| **Out-of-order superscalar** | hardware (Topic 64) | yes (dynamic scheduling) | virtually all high-performance CPUs |
| **VLIW** (Very Long Instruction Word) | **compiler** | static (compiler schedules) | Itanium (EPIC), many DSPs, some GPUs/TPUs |

**VLIW** packs several independent operations into **one wide instruction word**, making the **compiler** responsible for finding parallelism and avoiding hazards — simplifying hardware (no dynamic scheduling) but **exposing the machine's width/latencies in the ISA** (brittle: code must be recompiled for a new width, and the compiler can't see runtime info like cache misses). **Superscalar** instead discovers parallelism **in hardware at runtime**, keeping a clean sequential ISA and adapting to runtime behavior — which is why **mainstream CPUs are superscalar (often OoO), and VLIW thrives mainly in DSPs/accelerators** where workloads are regular and recompilation is acceptable. (Intel's **Itanium/EPIC** famously bet on VLIW-style compiler-managed parallelism for general-purpose computing and largely failed — the compiler couldn't extract enough static ILP and runtime stalls dominated; a major cautionary tale paralleling the ILP wall.)

#### Worked example — IPC and efficiency

A 4-wide superscalar core ideally completes 4 instructions/cycle (IPC = 4, CPI = 0.25). In practice, dependences, branches, cache misses, and resource limits reduce this. If a workload sustains **IPC = 2.1**:
$$ \text{Issue efficiency} = \frac{2.1}{4} \approx 52\%. $$
Roughly half the issue slots go unused (filled with bubbles) — a typical figure, illustrating the **ILP wall** (Topic 62): going from 4-wide to 8-wide rarely doubles IPC because the *program* lacks the parallelism, while the *hardware* cost (ports, window, wakeup logic) grows super-linearly. This is why mainstream cores plateaued around **4–6 wide** for years (recent wide designs like Apple's reach ~8 decode, exploiting large windows — Module IX).

#### Real-world analogy

A scalar pipeline is a **single-lane assembly line**; a superscalar is a **multi-lane highway with several toll booths (functional units) open at once** — many cars pass per minute. But the gains are limited by **how many cars can actually travel side-by-side without colliding** (independent instructions): if cars keep needing to merge behind one another (dependences), extra lanes sit empty. And building more lanes (wider issue) costs **far more** than linearly — interchanges, signage, and merge logic (dependency checking) balloon — so past a point you add lanes nobody can use (diminishing returns).

#### Trade-offs / applications

- **Pros:** IPC > 1 — the primary lever for single-thread performance beyond pipelining. **Cons:** hardware cost (ports, units, wide decode) grows **super-linearly with width**; gains are **capped by program ILP** (Topic 62) — wide cores often run half-empty; power scales with all that machinery. **VLIW** trades hardware simplicity for compiler burden and ISA brittleness.
- **Applications:** essentially every performance CPU is superscalar (and OoO, Topic 64); efficiency/embedded cores may be narrower in-order superscalar (or scalar) for power; VLIW persists in DSPs, some GPUs/NPUs, and accelerators with regular workloads. Superscalar width plus OoO scheduling plus branch prediction together constitute the modern high-performance core.

---

### Interview Questions — Topic 63

#### EASY

##### Q63.1 — What defines a superscalar processor?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** It **issues/executes more than one instruction per clock cycle** (IPC > 1, CPI < 1) using multiple parallel functional units and wide fetch/decode — unlike a scalar pipeline, which completes at most one per cycle.

##### Q63.2 — Superscalar vs VLIW: who finds the parallelism?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Superscalar:** the **hardware** discovers parallelism dynamically at runtime (clean sequential ISA). **VLIW:** the **compiler** finds parallelism statically and packs independent operations into one wide instruction (simpler hardware, but the machine's width/latencies leak into the ISA, making code brittle).

#### MEDIUM

##### Q63.3 — A 6-wide core sustains IPC 2.4 on a workload. Compute issue efficiency and explain why it's not higher.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Efficiency = sustained IPC / issue width = 2.4 / 6 = **40%** — 60% of issue slots are idle (bubbles). It's not higher because the **program's ILP is limited** (Topic 62): true data dependences (critical path), branch mispredictions limiting how far ahead useful work exists, cache misses stalling dependents, and resource limits all prevent finding 6 independent ready instructions every cycle. Widening the machine doesn't create parallelism the *code* lacks — the classic diminishing return that capped mainstream issue width and pushed the industry toward multicore/SMT.

#### HARD

##### Q63.4 — Why did VLIW (e.g., Itanium/EPIC) largely fail for general-purpose computing while succeeding in DSPs/accelerators?
- **Difficulty:** Hard · **Time:** ~5 min
- **Answer:** **VLIW's bet:** move the burden of finding parallelism and avoiding hazards from hardware to the **compiler**, which packs independent operations into fixed wide instruction words; the hardware then just executes the slots in lockstep, staying simple (no dynamic scheduling, no big OoO machinery), ideally enabling wide, fast, power-efficient execution. **Why it failed for general-purpose code (Itanium/EPIC):** (1) **Static scheduling can't see runtime behavior** — the compiler must schedule *at compile time*, but the dominant performance events are **runtime-dependent and unpredictable**: whether a load **hits or misses in cache** (a 4-cycle vs 200-cycle difference, Module VI), and which way **branches** go. The compiler must assume *something*, and when reality differs (a cache miss it scheduled as a hit), the rigid VLIW schedule **stalls the whole issue word** — it can't dynamically find other work the way an OoO machine does. (2) **Insufficient static ILP in general code** — control-heavy, pointer-chasing, irregular general-purpose programs simply **don't expose enough parallelism at compile time** for the compiler to fill wide instruction words; slots go empty (NOPs), wasting code space and issue width. EPIC added features (predication, speculative loads, explicit dependence bits) to help, but they couldn't overcome the fundamental information gap. (3) **ISA brittleness / no binary compatibility across widths** — VLIW exposes the machine's width and operation latencies *in the instruction encoding*, so code compiled for one implementation **doesn't run optimally (or at all) on a different-width successor** — breaking the binary-compatibility contract that general-purpose computing depends on (Module IV's ISA-ossification point). Each new chip needs recompilation, anathema to a software ecosystem. (4) **Code bloat** — NOP-padded wide instructions inflate code size, pressuring the I-cache. (5) **Compiler complexity** — extracting and proving the needed static parallelism (especially across memory aliasing and branches) proved extraordinarily hard; the "sufficiently smart compiler" never fully materialized. Meanwhile **out-of-order superscalar** quietly won by doing the same job **dynamically in hardware**, adapting to actual cache/branch behavior, preserving a clean sequential ISA and full binary compatibility — at the cost of complex hardware that Moore's Law could afford. **Why VLIW *succeeds* in DSPs/accelerators (GPUs, some NPUs/TPUs, signal processors):** those domains have the opposite characteristics — **regular, statically-analyzable, data-parallel workloads** (filters, FFTs, matrix kernels) with **predictable memory access and few data-dependent branches**, so the compiler **can** extract and schedule abundant parallelism reliably; the **workloads are recompiled for each device anyway** (no general binary-compatibility demand); and the **power/area savings from simple in-order lockstep hardware are decisive** for throughput-per-watt. So VLIW's failure was **domain-specific**: it's a poor fit for unpredictable, control-heavy, compatibility-bound general computing, but an excellent fit for regular, recompilable, data-parallel acceleration. The overarching lesson mirrors Topic 62's ILP wall: **the compiler's static view is fundamentally weaker than hardware's runtime view for irregular code**, so general-purpose CPUs keep parallelism-finding in hardware (superscalar OoO), while domain accelerators, where static analysis suffices, push it to the compiler (VLIW). (Itanium is the canonical example taught alongside the Pentium 4 as a cautionary "elegant idea defeated by runtime reality and ecosystem constraints.")
- **Related:** ILP limits (Topic 62), out-of-order execution (Topic 64), cache miss latency (Module VI), ISA compatibility (Module IV), GPUs/accelerators (Modules VIII–IX).

##### Further Reading — Topic 63
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 (multiple issue, VLIW/EPIC).
- Schlansker & Rau, "EPIC: Explicitly Parallel Instruction Computing," *IEEE Computer* (2000).

---

## 64. Out-of-Order Execution

### Concept Overview

#### Definition

**Out-of-order (OoO) execution** (dynamic scheduling) lets the processor **execute instructions as soon as their operands are ready, rather than in strict program order**, so that an instruction stalled on a slow operand (a cache miss, a long divide) **doesn't block independent younger instructions behind it**. Crucially, results are still **committed (retired) in program order** to preserve **precise exceptions** (Modules IV, VI) — so the machine *executes* out of order but *appears* in order to software.

#### The problem with in-order execution

In an in-order pipeline (even superscalar), instructions issue and execute **in program order**, so **a single stalled instruction blocks everything behind it**, even unrelated work:
```
 lw  R1, 0(R2)   ; CACHE MISS — 200-cycle stall
 add R3, R1, R4  ; depends on R1 — must wait (true RAW, unavoidable)
 mul R5, R6, R7  ; INDEPENDENT of the load — but in-order, it WAITS too! (wasted)
 sub R8, R9, R10 ; also independent — also stalled. The whole machine idles.
```
With a 200-cycle cache miss (Module VI), an in-order core **wastes 200 cycles** during which the independent `mul` and `sub` could have executed. OoO's entire purpose is to **find and run that independent work** to hide the latency — the dynamic, hardware version of "hide latency, don't reduce it."

#### Mechanism — the OoO pipeline

OoO adds machinery between decode and execution to **track dependencies, rename away false ones, buffer waiting instructions, and reorder commit**:
```
 Fetch → Decode → RENAME → Dispatch → [ISSUE QUEUE / reservation stations]
                    │                         │ (instructions wait here until operands ready)
                    │                         ▼ wake up when ready, select for execution
                    │                    EXECUTE (out of order, multiple FUs)
                    │                         ▼
                    │                    WRITEBACK (broadcast results)
                    └──────────────► [REORDER BUFFER] → COMMIT (in program order)
```
Key components:
- **Register renaming** (Topic 61): map architectural registers to a large **physical register** pool, eliminating **WAR/WAW** false dependencies so only true RAW dependences constrain ordering.
- **Issue queue / reservation stations:** buffers where decoded-and-renamed instructions **wait for their operands**; an instruction is **woken** when its sources become available and **selected** to execute when a functional unit is free. This **wakeup-and-select** logic is the heart (and the complexity/power cost) of OoO.
- **Reorder Buffer (ROB):** holds all in-flight instructions **in program order**; results are written to architectural state only when an instruction reaches the **head of the ROB** and commits — guaranteeing **in-order retirement** and thus **precise exceptions** (Modules IV/VI). Speculative results live in physical registers/ROB, invisible architecturally until commit.
- **Load/store queue (LSQ):** tracks memory operations for ordering and **memory disambiguation** (can this load bypass that store? do their addresses alias?), enabling **store-to-load forwarding** and speculative loads.

#### Speculation — combining OoO with branch prediction

OoO becomes far more powerful when combined with **branch prediction** (Topic 65): the core **speculatively executes past predicted branches**, filling the window with work from the predicted path. If the prediction was **wrong**, the speculative instructions (sitting in the ROB, not yet committed) are **squashed/flushed** — their effects never reach architectural state — and fetch restarts on the correct path. The ROB's in-order commit is exactly what makes this safe: **nothing speculative becomes permanent until it's known correct.** (This very mechanism — speculative execution leaving microarchitectural traces in the cache before squashing — is the basis of **Spectre/Meltdown**, Module IX.)

#### Why "execute OoO, commit in order" is the master pattern

This split is the key reconciliation of the module: **execution order is optimized for performance** (run whatever's ready), while **commit order is preserved for correctness** (precise exceptions, debuggability, restartable faults, memory consistency). The ROB is the bridge. It's the same idea as a restaurant kitchen cooking dishes **in whatever order is fastest** (OoO execution) but **serving each table its courses in the right sequence** (in-order commit) — efficiency underneath, correct appearance on top.

#### Real-world analogy

In-order execution is a **single checkout line where one customer fumbling for their wallet (cache miss) freezes everyone behind them**, even those ready to pay. OoO is a smart store that **lets ready customers step around the fumbling one and check out at other registers (functional units)**, while a **manager (ROB) still hands everyone their receipts in arrival order** so the books balance (in-order commit / precise state). The fumbling customer's delay is **hidden** by serving others — exactly latency hiding via independent work.

#### Trade-offs / applications

- **Pros:** hides latency (cache misses, long ops) by extracting ILP dynamically at runtime — the single biggest single-thread performance technique; adapts to actual runtime behavior (unlike static/VLIW scheduling). **Cons:** **enormous hardware/power cost** — renaming, large issue windows, wakeup/select (scales ~quadratically), ROB, LSQ, and recovery logic; much energy spent on **speculative/squashed work**; and **security side effects** (speculative execution attacks). Bounded by the **ILP wall** (Topic 62).
- **Applications:** every high-performance CPU core (Intel, AMD, Apple, high-end ARM) is OoO; efficiency cores may stay in-order for power. The OoO engine is implemented via the dynamic-scheduling algorithms of the next two topics — **scoreboarding** (Topic 66, no renaming) and **Tomasulo** (Topic 67, with renaming), the latter being the ancestor of all modern OoO cores.

---

### Interview Questions — Topic 64

#### EASY

##### Q64.1 — What is the core idea of out-of-order execution?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Execute instructions **as soon as their operands are ready** rather than in program order, so a stalled instruction (e.g., on a cache miss) doesn't block independent younger instructions. Results are still **committed in program order** (via the reorder buffer) to keep exceptions precise.

##### Q64.2 — What does the reorder buffer (ROB) guarantee?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **In-order commit (retirement)** — instructions update architectural state strictly in program order even though they executed out of order — which guarantees **precise exceptions** and enables safe **speculation** (squash speculative instructions before they commit).

#### MEDIUM

##### Q64.3 — Why does out-of-order execution require register renaming to be effective?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Reordering instructions exposes **WAR and WAW false (name) dependencies** (Topic 61): if instructions write registers out of program order, they can clobber values other instructions still need or leave the wrong final value — purely because they **reuse the same architectural register names**, not because of real data flow. **Register renaming** maps each architectural-register write to a **fresh physical register**, so these name collisions disappear and **only true RAW dependences remain** to constrain ordering. Without renaming, the machine would stall on every false dependency (as scoreboarding does, Topic 66), drastically limiting how much it could reorder — so renaming is what *unlocks* OoO's parallelism.

#### HARD

##### Q64.4 — Walk through how an OoO core hides a cache miss, and explain the roles of the issue queue, ROB, and commit.
- **Difficulty:** Hard · **Time:** ~5 min
- **Answer:** Consider a load that **misses in cache** (200-cycle latency) followed by both dependent and independent instructions:
  1. **Fetch/decode/rename:** instructions stream in; each is **renamed** (architectural → physical registers), removing WAR/WAW hazards, and allocated a **ROB entry** (in program order) and an **issue-queue/reservation-station slot**.
  2. **Dispatch to issue queue:** the load and following instructions wait in the issue queue. The load is sent to the **load/store unit**; it **misses** → its result (the loaded value's physical register) won't be ready for ~200 cycles.
  3. **Out-of-order issue (the latency hiding):** instructions **dependent** on the load (RAW) stay in the queue, not yet woken (their source physical register isn't ready). But **independent** instructions — whose operands *are* ready — are **woken and selected** for execution on free functional units, **executing while the miss is outstanding**. With a large enough **issue window/ROB**, the core finds dozens of independent instructions to execute during the 200 cycles, **overlapping useful work with the miss** (this is **memory-level parallelism** too: multiple independent misses can be outstanding via non-blocking caches/MSHRs, Module VI). The independent `mul`/`sub` from the earlier example run *now*, not after the miss.
  4. **Writeback:** as instructions finish (possibly out of order), they **broadcast results** to waiting instructions (waking dependents) and write their **physical registers**; they mark their ROB entry "complete." The dependent instructions on the load remain incomplete.
  5. **In-order commit (ROB):** the **ROB commits from its head in program order**. Even though younger independent instructions *finished* early, they **cannot commit** until all older instructions (including the slow load and its program-order predecessors) commit first. When the load's data finally arrives, the load completes, its dependents wake and execute, and the ROB drains in order. **Architectural state updates only at commit**, so at any moment the visible state is exactly the in-order prefix — **precise**.
  **Roles:**
  - **Issue queue / reservation stations:** the **out-of-order engine** — holds waiting instructions and performs **wakeup (mark ready when a source arrives) and select (pick ready instructions for free FUs)**. This is where independence is exploited; its size (the **window**) determines how far ahead the core can look for independent work (bigger window → more latency hidden, but quadratically more wakeup/select cost — the complexity wall, Topic 62).
  - **ROB:** the **in-order backbone** — tracks all in-flight instructions in program order, enabling **precise exceptions** (squash everything after a faulting/ mispredicted instruction) and **speculation recovery**. It decouples *when results are computed* (out of order) from *when they become visible* (in order).
  - **Commit:** the **only point** architectural state (architectural registers, memory via the store queue) is updated — strictly in order — making all the out-of-order, speculative machinery **invisible and safe** to software.
  **The payoff:** the 200-cycle miss is largely **hidden** behind independent work, so effective CPI stays low — this is *the* reason OoO cores tolerate the memory wall (Module VI) far better than in-order cores, and why server/desktop performance cores are all OoO. **The catch (Module IX):** the speculative, out-of-order execution leaves **microarchitectural traces** (cache state) from instructions that get squashed — exploited by **Spectre/Meltdown** to leak data across protection boundaries, since the *architectural* state was precise but the *microarchitectural* state was not cleaned up. So the very mechanism that hides latency created a class of security vulnerabilities — a profound, ongoing tension between performance and security.
- **Related:** Non-blocking caches/MSHRs & MLP (Module VI), precise exceptions/ROB (Module IV), Tomasulo (Topic 67), branch speculation (Topic 65), Spectre/Meltdown (Module IX).

##### Further Reading — Topic 64
- Smith & Pleszkun, "Implementing Precise Interrupts in Pipelined Processors," ISCA 1985 (the ROB).
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 (dynamic scheduling, speculation).

---

## 65. Branch Prediction

### Concept Overview

#### The problem

Control hazards (Topic 61) are devastating in deep, wide pipelines: a branch's outcome (taken/not-taken) and target aren't known until it executes (several stages after fetch), but the fetch unit must supply instructions **every cycle**. In a deep OoO machine, **dozens of instructions** may be fetched speculatively before a branch resolves — so the core **must guess** the branch direction and target, and guess *well*, or pay a flush penalty proportional to pipeline depth. Since branches are ~**15–25% of instructions**, accurate prediction is one of the highest-leverage features in a modern CPU.

#### Misprediction penalty (why accuracy is everything)

When a prediction is wrong, all speculatively-fetched instructions (down the wrong path) must be **squashed**, and fetch restarts on the correct path — losing roughly **(pipeline depth to branch resolution)** cycles.
$$ \text{CPI}_{\text{branch}} = \text{BranchFreq} \times \text{MispredictRate} \times \text{Penalty} $$
**Worked (deep pipeline):** 20% branches, 15-cycle penalty.
- At **95%** accuracy: 0.20 × 0.05 × 15 = **0.15 CPI** added.
- At **98%** accuracy: 0.20 × 0.02 × 15 = **0.06 CPI** added.
- At **99%** accuracy: 0.20 × 0.01 × 15 = **0.03 CPI** added.
Going from 95%→99% accuracy cuts the branch penalty **5×** — on a deep pipeline this is the difference between a sluggish and a fast core. This is why CPUs spend enormous transistor budgets on prediction, and why deep pipelines (Topic 60) demand near-perfect prediction to be worthwhile.

#### Static prediction (compile-time)

- **Always-taken / always-not-taken** — simple, ~60–70% accurate.
- **BTFN (Backward-Taken, Forward-Not-taken)** — backward branches (loops) are usually taken, forward branches (if-skips) often not → a good cheap heuristic.
- **Compiler hints** — encode a likely direction in the branch (used by some ISAs).

#### Dynamic prediction (runtime, history-based)

The workhorse — learn each branch's behavior at runtime:

- **1-bit predictor:** remember the **last outcome**; predict it'll repeat. **Flaw:** a loop branch taken N times then not-taken (exit) **mispredicts twice per loop**: once at the exit (predicted taken, was not) and once on **re-entry** (now predicts not-taken, but it's taken).
- **2-bit saturating counter (bimodal):** a 4-state FSM (Strongly/Weakly Taken, Weakly/Strongly Not-taken) that **requires two consecutive misses to flip** its prediction. This **tolerates a single anomaly** (the loop exit) without flipping, so a loop branch mispredicts only **once per loop** (at the exit), not twice — a major improvement. Indexed by branch PC in a **Branch History Table (BHT)**.
  ```
   2-bit FSM:  [Strong T]⇄[Weak T] ─miss→ [Weak NT]⇄[Strong NT]
               predict TAKEN              predict NOT-TAKEN
               (one stray outcome doesn't flip a strong prediction)
  ```
- **Correlating / two-level predictors:** many branches **correlate** with the outcomes of *recent other branches* (e.g., `if (x>0)... if (x>0 && ...)`). A **global history register** (recent branch outcomes) indexes a **pattern history table** of 2-bit counters. **gshare** XORs global history with the PC to index — capturing correlation cheaply.
- **Tournament predictors:** run **multiple predictors** (e.g., a local/per-branch and a global/correlating one) plus a **meta-predictor (chooser)** that learns, per branch, which sub-predictor is more accurate — getting the best of both.
- **Modern state-of-the-art: TAGE** (TAgged GEometric history length — multiple tables indexed by geometrically increasing history lengths) and **perceptron predictors** (a neural-net-like weighted sum of history bits) achieve **>99%** accuracy on many workloads, and are used in current high-performance cores.

#### Predicting the target, not just the direction

Knowing a branch is *taken* isn't enough — you need **where to**:
- **Branch Target Buffer (BTB):** a cache mapping branch PC → **predicted target address**, so fetch can redirect *in the fetch stage* (before decode) — essential for zero-bubble taken branches.
- **Return Address Stack (RAS):** a small hardware stack that **pushes the return address on a call and pops it on a return**, predicting function-return targets near-perfectly (returns are indirect and otherwise hard to predict, but obey stack discipline).
- **Indirect branch predictors:** for `switch`/virtual calls/function pointers (target varies) — harder, use history-based target tables.

#### Real-world analogy

A branch predictor is a **commuter guessing which way traffic will flow at a fork they hit daily**. A **1-bit** guesser just repeats yesterday's choice — fooled every time the pattern breaks (the weekly road closure). A **2-bit** guesser needs to be wrong **twice running** before changing habits — so a one-off detour doesn't make them abandon a usually-good route (handling the loop-exit anomaly). A **correlating** guesser notices "if it rained this morning *and* it's Monday, the bridge is jammed" — using recent related events. And the **return-address stack** is like always remembering exactly which office you came from so you head back correctly after each meeting.

#### Trade-offs / applications

- **Accuracy vs cost:** better predictors (TAGE, perceptron, large BTBs) cost area, power, and access latency, and need warm-up; but on deep/wide pipelines their accuracy gains pay off enormously (the 95→99% example). **Misprediction is unavoidable** for truly data-dependent branches → motivates **predication/CMOV** (Module IV) to remove hard-to-predict branches entirely.
- **Applications:** every pipelined CPU predicts branches; it's foundational to making deep pipelines (Topic 60), superscalar width (Topic 63), and OoO speculation (Topic 64) actually pay off. And speculation-driven prediction is the entry point for **Spectre** (Module IX), where mis-speculated paths leak data via cache side channels — so branch prediction sits at the center of both modern performance *and* modern security.

---

### Interview Questions — Topic 65

#### EASY

##### Q65.1 — Why do pipelined processors need branch prediction?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Because a branch's outcome isn't known until it executes (several stages after fetch), but the pipeline must fetch an instruction **every cycle**. Without prediction, it would **stall** after every branch; with prediction, it **guesses and speculates**, paying a flush penalty only on mispredictions — essential for keeping deep/wide pipelines full.

##### Q65.2 — How does a 2-bit predictor improve on a 1-bit predictor for loops?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** A **1-bit** predictor mispredicts a loop branch **twice per loop** (at the exit, and again on re-entry). A **2-bit saturating counter** needs **two consecutive wrong outcomes to flip**, so a single anomaly (the loop exit) doesn't change a strong prediction — the loop branch mispredicts only **once per loop** (at the exit). It tolerates one-off deviations.

#### MEDIUM

##### Q65.3 — A core has 20% branches, a 12-cycle misprediction penalty, and 96% prediction accuracy. Compute the CPI added by mispredictions; then by what factor does 99.5% accuracy reduce it?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Added CPI = BranchFreq × MispredictRate × Penalty = 0.20 × 0.04 × 12 = **0.096 CPI**. At **99.5%** accuracy: 0.20 × 0.005 × 12 = **0.012 CPI**. Reduction factor = 0.096 / 0.012 = **8×** — improving accuracy from 96% to 99.5% cuts the misprediction penalty eightfold, showing why the last fractions of a percent of accuracy are worth large hardware investments on deep pipelines.

#### HARD

##### Q65.4 — Explain how a correlating (two-level) predictor captures patterns a bimodal predictor misses, and why a return-address stack is needed despite good direction prediction.
- **Difficulty:** Hard · **Time:** ~5 min
- **Answer:**
  **Correlating predictors:** a **bimodal (per-PC 2-bit)** predictor learns each branch's behavior *in isolation* — it tracks "branch at address X tends to be taken." But many branches' outcomes **correlate with the recent history of *other* branches**, which bimodal can't see. Classic example:
  ```
   if (x == 0)  ...        // branch B1
   if (y == 0)  ...        // branch B2
   if (x == y)  ...        // branch B3  — its outcome is DETERMINED by B1 and B2!
  ```
  If B1 (x==0) and B2 (y==0) both taken, then x==y is *certainly* true → B3 taken. A bimodal predictor sees only B3's own past (which may look random as x,y vary), but a **correlating predictor** keys its prediction on the **recent global branch history** (the outcomes of B1, B2, …) in addition to (or instead of) the PC. **Mechanism (two-level):** a **global history register (GHR)** shifts in the taken/not-taken bit of each branch as it resolves, holding the last *k* outcomes; this history (often **XORed with the branch PC**, as in **gshare**) indexes a **Pattern History Table (PHT)** of 2-bit counters. Now the *same* branch can have *different* predictions depending on the **path that led to it** — so B3 is predicted correctly once the predictor learns the (B1,B2)→B3 correlation. This captures (1) **inter-branch correlation** (as above), (2) **path-dependent behavior**, and (3) **patterned sequences** (e.g., a branch taken in a repeating T-T-N-T-T-N rhythm) that a single per-PC counter can't represent. **Tournament/TAGE** predictors extend this with multiple history lengths and a chooser, pushing accuracy past 99%. The cost is table size, history management, and aliasing (different histories colliding in the PHT — mitigated by tagging, as in TAGE). **Why a Return-Address Stack (RAS) is still needed:** direction prediction (taken/not-taken) and even a BTB (which caches *a* target per branch PC) handle most branches, but **function returns are special**: a `ret` instruction's **target depends on *who called the function*** — the same return instruction in a subroutine jumps to **different addresses** depending on the call site. A BTB caches only the *last* target for that return PC, so if function `foo` is called from many places, the BTB's single cached target is **wrong most of the time** (it predicts the previous caller's return point). The behavior isn't random — it follows **stack (LIFO) discipline**: each `call` will eventually `ret` to the instruction after it. So the **RAS** exploits this structure directly: on every **call**, push the return address (call PC + instruction length) onto a small hardware stack; on every **return**, **pop** it and predict that as the target. This predicts returns **near-perfectly** (limited only by RAS depth for very deep recursion, where it wraps/overflows). Without a RAS, deeply-called functions would mispredict their returns constantly, and since calls/returns are extremely common (every function invocation), the penalty would be severe. **The unifying insight:** different branch *types* have different *structure* — conditional branches benefit from **history/correlation** (PHT), and returns benefit from **stack structure** (RAS) — so modern front-ends use **specialized predictors per branch type** (direction predictor + BTB + RAS + indirect-branch predictor) rather than one mechanism, because each exploits a different regularity in control flow. (Indirect branches — virtual calls, jump tables — get yet another predictor.) This decomposition by control-flow structure is why a modern branch-prediction unit is several cooperating predictors, collectively achieving the >99% accuracy that deep OoO pipelines require.
- **Related:** Control hazards (Topic 61), deep-pipeline penalty (Topic 60), speculation (Topic 64), predication to avoid hard branches (Module IV), Spectre exploiting prediction (Module IX).

##### Further Reading — Topic 65
- Yeh & Patt, "Two-Level Adaptive Branch Prediction," MICRO 1991.
- Seznec & Michaud, "A case for (partially) TAgged GEometric history length branch prediction (TAGE)," *JILP* 2006.
- McFarling, "Combining Branch Predictors" (gshare/tournament), DEC WRL 1993.

---

## 66. Scoreboarding

### Concept Overview

#### Definition

**Scoreboarding** is the earliest dynamic-scheduling technique for out-of-order execution, introduced in the **CDC 6600 (1964, Seymour Cray)**. A centralized hardware unit — the **scoreboard** — tracks the status of every instruction, functional unit, and register, and **issues instructions out of order** when their operands and a functional unit are available, **without register renaming**. It allows OoO execution but **stalls on name dependences (WAR/WAW)** because it lacks renaming — its key limitation and the gap Tomasulo later closed.

#### What the scoreboard tracks

Three status tables, updated every cycle:
1. **Instruction status** — which of the four stages (Issue, Read Operands, Execute, Write Result) each instruction is in.
2. **Functional-unit status** — for each FU: busy?, the operation, destination register (Fi), source registers (Fj, Fk), the FUs producing those sources (Qj, Qk), and ready flags (Rj, Rk).
3. **Register result status** — for each register, **which FU (if any) will write it** (so consumers know whom to wait for).

#### The four stages (replacing simple EX)

Scoreboarding splits execution into four steps, with **hazard checks** gating progress:

| Stage | Action | Hazard check (stall condition) |
|---|---|---|
| **1. Issue** | decode; allocate an FU | stall if the **FU is busy (structural)** OR another active instruction writes the same destination (**WAW hazard**) |
| **2. Read Operands** | read source registers when both available | wait until **no RAW hazard** — both sources have been written by their producers (Rj, Rk true) |
| **3. Execute** | the FU computes | (multi-cycle; FU signals when done) |
| **4. Write Result** | write to the register file | stall if a **WAR hazard** exists — an earlier instruction still needs to *read* a register this one writes (don't overwrite until that read completes) |

> **The two tell-tale stalls:** scoreboarding stalls at **Issue on WAW** and at **Write Result on WAR** — precisely the **name (false) dependences** that **register renaming would eliminate**. It handles **RAW** correctly (by waiting in Read Operands) but pays full price for WAR/WAW because it has **no renaming** — instructions are tracked by their *real* register names. This is the fundamental weakness Tomasulo fixes.

#### Other limitations (vs Tomasulo)

- **No renaming** → WAR/WAW cause stalls (above).
- **Centralized** scoreboard → a single structure all instructions consult; can become a bottleneck and limits scaling.
- **Operands read from the register file** (not forwarded directly between FUs) → results must go *through* registers, adding latency vs Tomasulo's direct FU-to-FU forwarding over the CDB.
- **Limited window** — the CDC 6600 scoreboard handled a modest number of in-flight instructions.

#### Real-world analogy

A scoreboard is a **central dispatcher with a big whiteboard** tracking every job, every machine, and who's producing each part. A job starts only when a machine is free *and* no one else is already slated to produce the same labeled part (WAW check at issue). It begins work once all its input parts exist (RAW wait). And it can't stamp its finished part with a label until everyone who needed the *old* part with that label has already grabbed it (WAR check at write). Because parts are tracked by **fixed labels (register names)**, two jobs wanting to reuse the same label must **take turns** — there's no way to just hand out a fresh label (no renaming), so they stall on each other even when their *data* is unrelated.

#### Trade-offs / applications

- **Pros:** enables out-of-order execution with modest, centralized hardware; historically proved dynamic scheduling works (CDC 6600 was the fastest machine of its era). **Cons:** **WAR/WAW stalls** (no renaming), centralized bottleneck, register-file-mediated operand delivery — all improved by Tomasulo.
- **Applications:** primarily of **historical and pedagogical** importance — it's the conceptual stepping-stone to Tomasulo and modern OoO. Some simpler/in-order-ish or GPU schedulers use scoreboard-like dependency tracking, but high-performance CPUs use Tomasulo-style renaming. Understanding scoreboarding's WAR/WAW stalls is the clearest way to appreciate **why renaming matters** (Topic 67).

---

### Interview Questions — Topic 66

#### EASY

##### Q66.1 — What machine introduced scoreboarding, and what does it enable?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** The **CDC 6600 (1964)**. Scoreboarding enables **out-of-order execution** — issuing instructions when their operands and a functional unit are available, rather than strictly in program order — via a centralized status-tracking unit, but **without register renaming**.

##### Q66.2 — Which hazards does scoreboarding stall on that renaming would avoid?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **WAR** (stalls at Write Result) and **WAW** (stalls at Issue) — the **name/false dependences**. Scoreboarding has no renaming, so it must stall on these; Tomasulo's renaming eliminates them.

#### MEDIUM

##### Q66.3 — Describe the four stages of scoreboarding and the hazard each guards against.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** **(1) Issue** — decode and allocate a functional unit; stalls on a **structural hazard** (FU busy) or a **WAW hazard** (another active instruction writes the same destination). **(2) Read Operands** — read source registers once available; waits to resolve **RAW hazards** (both sources produced). **(3) Execute** — the FU computes (possibly multiple cycles). **(4) Write Result** — write the destination register; stalls on a **WAR hazard** (an earlier instruction hasn't yet read a register this one overwrites). So Issue guards structural+WAW, Read Operands guards RAW, and Write Result guards WAR.

#### HARD

##### Q66.4 — Compare scoreboarding and Tomasulo's algorithm; what specifically does Tomasulo add, and why does it matter?
- **Difficulty:** Hard · **Time:** ~5 min
- **Answer:** Both enable **out-of-order execution** by tracking dependences dynamically, but differ fundamentally:
  - **Register renaming.** **Scoreboarding has none** — it tracks instructions by their **actual architectural register names**, so **WAR and WAW (name) dependences cause real stalls** (WAW stalls Issue; WAR stalls Write Result). **Tomasulo renames implicitly via reservation-station tags** (Topic 67): each instruction's operands are tracked by *which reservation station will produce them*, not by register name, so **WAR and WAW simply disappear** — two instructions reusing the same architectural register get different RS tags, and there's nothing to stall on. This is the single biggest difference and the main reason Tomasulo extracts more parallelism: it removes false-dependency stalls entirely.
  - **Control: centralized vs distributed.** Scoreboarding uses a **single centralized scoreboard** that all instructions consult and that arbitrates hazards — a structural bottleneck. Tomasulo **distributes** control into **reservation stations at each functional unit** plus a **Common Data Bus (CDB)**; there's no central arbiter, which scales better.
  - **Operand delivery.** In scoreboarding, results are written **back to the register file**, and waiting instructions **re-read them from the register file** — adding a round-trip through registers. In Tomasulo, a completed result is **broadcast on the CDB directly to all reservation stations (and registers) waiting for it**, so dependent instructions **receive operands directly FU-to-FU** without waiting for a register-file write/read — effectively built-in forwarding, reducing latency.
  - **WAR/WAW handling cost.** Scoreboarding **stalls**; Tomasulo **eliminates** them — so on code with heavy register reuse (common, since compilers recycle a limited register set), Tomasulo keeps executing where scoreboarding repeatedly stalls.
  **Why it matters:** Tomasulo's renaming + CDB broadcast is the **direct ancestor of every modern out-of-order core**. The crucial conceptual leap — **track data by its *producer*, not by its *register name*** — is exactly **register renaming**, which (as Topic 61/64 showed) is what *unlocks* aggressive reordering by stripping away false dependencies, leaving only the true dataflow to constrain execution. Scoreboarding proved OoO was possible (CDC 6600, 1964); **Tomasulo (IBM 360/91, 1967) made it *good*** by solving the name-dependence problem, and when later combined with a **reorder buffer** for precise exceptions and **branch prediction** for speculation (Topic 64), it became the template for the OoO superscalar cores that have dominated for 30+ years. The historical irony: Tomasulo's algorithm was designed for *one* functional unit's floating-point hazards on a 1967 mainframe, yet its core idea (tag-based renaming + result broadcast) scaled into the heart of billions of modern processors. **In short:** scoreboarding = OoO without renaming (stalls on WAR/WAW, centralized, register-mediated); Tomasulo = OoO *with* renaming (no WAR/WAW, distributed, CDB-forwarded) — and renaming is the whole difference that mattered.
- **Related:** Register renaming (Topics 61, 64), Tomasulo (Topic 67), reorder buffer & precise exceptions (Topic 64, Module IV), CDC 6600 / IBM 360/91 history.

##### Further Reading — Topic 66
- Thornton, *Design of a Computer: The Control Data 6600* (1970) — the scoreboard.
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 & App. C (scoreboarding).

---

## 67. Tomasulo's Algorithm

### Concept Overview

#### Definition

**Tomasulo's algorithm** (Robert Tomasulo, **IBM System/360 Model 91, 1967**) is a dynamic-scheduling technique that enables out-of-order execution while **eliminating WAR and WAW hazards through register renaming**, implemented via **reservation stations** and a **Common Data Bus (CDB)**. It is the conceptual foundation of essentially **all modern out-of-order processors** — its central idea, *track operands by their producer rather than their register name*, **is** register renaming.

#### The three key innovations

1. **Reservation stations (RS):** small buffers attached to each functional unit that **hold an instruction and its operands** (or tags for not-yet-ready operands) until it can execute. There are more reservation stations than architectural registers, providing the **extra "names"** that renaming needs. An instruction waits in its RS until both operands are available, then executes — decoupling instruction issue from operand availability.
2. **Register renaming via RS tags (the core trick):** when an instruction issues, each source operand is either (a) **already available** → its **value** is copied into the RS, or (b) **not yet produced** → the RS records the **tag of the reservation station that will produce it** (the producer's ID), *not* the register name. The **register status table (Qi)** records, for each architectural register, **which RS will write it** (or "ready" if it holds a real value). Because operands are tracked by **producer tag**, two instructions reusing the same architectural register get **different tags** → **WAR and WAW vanish automatically** (no name to conflict over).
3. **Common Data Bus (CDB):** when a functional unit finishes, it **broadcasts (result value + its RS tag)** on the CDB. **Every reservation station and register waiting on that tag grabs the value simultaneously** — distributed, broadcast-based forwarding that delivers results **directly producer-to-consumer** without a register-file round-trip.

#### The three stages

| Stage | Action |
|---|---|
| **1. Issue** | take the next instruction in program order; if a matching **RS is free**, issue it there. Read each operand: if the register **has a value (or its producer already broadcast)**, copy the **value** into the RS; else copy the **producer's tag (Qi)**. Set the destination register's status to **this RS's tag** (this is the rename). If no RS is free → **structural stall** (only stall reason — note: no WAR/WAW stalls!). |
| **2. Execute** | when **both operands are available** in the RS (tags resolved to values via CDB), and the FU is free, **execute**. Monitor the CDB to capture operands as producers broadcast them. (Delaying execute until operands are ready preserves RAW.) |
| **3. Write Result** | broadcast (result, tag) on the **CDB**; the register file (if this RS is still its latest producer) and all RSs waiting on this tag **capture the value**; free the RS. |

```
            ┌──────── Common Data Bus (CDB): broadcasts (tag, value) ────────┐
            ▼                          ▼                         ▼            │
   ┌─ Reg File / Status (Qi) ─┐  ┌─ Reservation Stations ─┐  ┌─ Reservation ─┐│
   │ each reg: value or tag    │  │  Add/Sub RS  (tags+vals)│  │  Mul/Div RS   ││
   └──────────┬───────────────┘  └──────┬─────────────────┘  └──────┬────────┘│
              │ issue (rename)          ▼ execute when ready          ▼ execute │
              └────────────────────►  [ FP Adder ]                [ FP Mult ]──┘
                                       results broadcast back on CDB ↑
```

#### Worked sketch (renaming in action)

```
 I1: MUL F0, F2, F4   ; issues to Mult-RS#1; F0's status ← tag "Mult1"
 I2: ADD F6, F0, F8   ; needs F0 (RAW on I1): F0 not ready → ADD-RS records source tag "Mult1"
                      ;   (waits; will grab F0's value off the CDB when Mult1 broadcasts)
 I3: ADD F0, F10, F12 ; WRITES F0 again — WAW with I1, WAR with I2 in a naive machine!
                      ;   Tomasulo: I3 issues to ADD-RS#2; F0's status ← tag "Add2"
                      ;   I2 still waits on tag "Mult1" (I1's result), UNAFFECTED by I3.
                      ;   No stall: I3's reuse of F0 is just a new tag. WAR/WAW GONE.
```
I2 correctly gets I1's `F0` (via the `Mult1` tag) even though I3 also writes `F0` — because I2 tracks the **producer tag**, not the register name. I3 proceeds immediately. This is renaming eliminating false dependences with zero stalls — the whole point.

#### Adding the reorder buffer — speculative Tomasulo (the modern core)

Original Tomasulo had **imprecise exceptions** (results write registers as they complete, out of order). Modern cores add a **Reorder Buffer (ROB)** (Topic 64, Module IV): results are buffered and **committed in program order**, the destination is renamed to a **ROB entry/physical register**, and the CDB broadcasts to the ROB. This yields **precise exceptions** and enables **speculation** (squash mis-speculated ROB entries). **Tomasulo + ROB + branch prediction = the canonical modern out-of-order superscalar core** — the architecture inside virtually every high-performance CPU since the 1990s (Intel P6/Pentium Pro onward, AMD, Apple, ARM big cores).

#### Real-world analogy

Imagine a kitchen where, instead of dishes fighting over **named bowls** (registers) and waiting their turn (scoreboarding's WAR/WAW stalls), every cook gets a **fresh numbered ticket** for whatever they're producing (a reservation-station tag = renaming). A cook needing "the sauce from ticket #37" just **waits for #37 to be called out over the kitchen PA (the CDB)** and grabs it the instant it's announced — no matter who else is also making sauce in a differently-numbered bowl. Two cooks both "using the sauce bowl" never collide, because they hold **different tickets**. The PA announcement (CDB broadcast) delivers each result **straight to everyone waiting for that ticket**, all at once — no trip back to a central pantry (register file). The result: maximum overlap, limited only by who genuinely needs whose output (true dependences).

#### Trade-offs / applications

- **Pros:** **eliminates WAR/WAW** (renaming) → far more ILP than scoreboarding; **distributed** control (reservation stations + CDB) avoids a central bottleneck; **direct result forwarding** (CDB) cuts latency; the basis of all modern OoO. **Cons:** hardware cost (reservation stations, CDB arbitration — a single CDB is a bottleneck, so real cores use **multiple result buses**); CDB broadcast and associative tag-matching scale with window size (the complexity wall, Topic 62); original form lacks precise exceptions (fixed by the ROB).
- **Applications:** the **direct ancestor of every modern out-of-order superscalar core**. Combined with the ROB (precise exceptions/speculation), physical register files (explicit renaming), branch prediction (Topic 65), and wide superscalar issue (Topic 63), Tomasulo's tag-based renaming + broadcast forwarding is the beating heart of the high-performance CPUs that have powered computing for three decades — a 1967 mainframe FP-unit algorithm scaled to billions of chips.

---

### Interview Questions — Topic 67

#### EASY

##### Q67.1 — What two hardware structures are central to Tomasulo's algorithm, and what does it eliminate?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Reservation stations** (per-FU buffers holding instructions and operands/tags) and the **Common Data Bus (CDB)** (broadcasts results to all waiting stations). Via **register renaming** (RS tags), it **eliminates WAR and WAW hazards**.

##### Q67.2 — In Tomasulo, what is the only reason an instruction stalls at Issue?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **No free reservation station** for its functional-unit type (a structural hazard). Unlike scoreboarding, it does **not** stall on WAR or WAW — renaming via RS tags removes those — and RAW is handled by waiting in the RS for operands, not by stalling Issue.

#### MEDIUM

##### Q67.3 — How does Tomasulo rename registers, and how does that eliminate WAW/WAR?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** When an instruction issues, its destination register's status is set to the **tag of the reservation station** that will produce the result (not left as the register name), and consumers record the **producer's tag** for any not-yet-ready source (rather than the register name). So each *write* to an architectural register creates a **new producer tag**; an instruction that reused that register earlier still references the **old tag** and is unaffected. **WAW** disappears because two writes to the same architectural register simply set the register status to **different tags** in sequence (the later one wins for future consumers) with no ordering stall. **WAR** disappears because a consumer captured either the **value** or the **producer tag** of the *old* writer at issue, so a *later* instruction overwriting that register (a new tag) **can't clobber** what the consumer already tracks. Operands are tracked by **producer, not by name**, so name reuse is harmless.

#### HARD

##### Q67.4 — Trace how Tomasulo handles `MUL F0,F2,F4; ADD F6,F0,F8; SUB F0,F10,F12`, identifying the dependences and showing why no false-dependence stall occurs; then explain what the ROB adds.
- **Difficulty:** Hard · **Time:** ~5–6 min
- **Answer:**
  **Dependences:** I2 (`ADD F6,F0,F8`) has a **true RAW** on I1's `F0`. I3 (`SUB F0,F10,F12`) has a **WAW with I1** (both write F0) and a **WAR with I2** (I2 reads F0, I3 writes F0) — both are **false/name** dependences on the register F0.
  **Trace:**
  1. **I1 issues** to a Mult reservation station, say **Mult1**. Operands F2, F4 are ready → their **values** are copied into Mult1. The **register status of F0 is set to tag "Mult1"** (F0 will be produced by Mult1). I1 begins executing (multiply latency, say several cycles).
  2. **I2 issues** to an Add reservation station, **Add1**. It needs F0 (RAW on I1): F0's status is **"Mult1"** (not ready), so Add1 records **source tag = Mult1** for that operand; F8 is ready → its value is copied in. I2's destination F6 status ← **"Add1"**. I2 now **waits in Add1** for Mult1's result on the CDB. (No stall at issue — it just parks with a tag.)
  3. **I3 issues** to another Add reservation station, **Add2**. Its operands F10, F12 are ready → values copied in. I3's destination **F0 status ← "Add2"** (renaming F0 *again*, now to Add2). **Critically, I2 in Add1 still holds source tag "Mult1"** — it is *not* watching F0's register status, it's watching the **CDB for tag Mult1** — so I3 overwriting F0's status to "Add2" **does not affect I2 at all**. I3 can **execute immediately** (operands ready, Add FU free) — possibly **before** I1 finishes, fully out of order, **with no WAW or WAR stall**.
  4. **I1 (Mult1) completes** → broadcasts **(tag Mult1, value)** on the **CDB**. I2 in Add1 **sees tag Mult1, captures the value** as its F0 operand → I2 now has both operands and **executes**. The register file updates F0 **only if its status is still "Mult1"** — but it's now "Add2", so the register file does *not* take Mult1's value for F0 (I3 is the newer writer); I2 still got the correct (I1's) value via the tag. This is renaming ensuring **I2 reads I1's F0** while **F0's final architectural value will be I3's** — exactly correct, with no stalls.
  5. **I3 (Add2) completes** → broadcasts (tag Add2, value); F0's register status is "Add2", so the **register file captures it** → F0's final value is I3's, as program order demands.
  **Why no false-dependence stall:** because operands are tracked by **producer tag, not register name**, I3's reuse of F0 is just "a new tag," invisible to I2 (which already committed to tag Mult1) — so **WAW and WAR never cause a stall** (contrast scoreboarding, which would stall I3's issue on WAW and its write on WAR, Topic 66). Only the **true RAW** (I2 waiting for I1) constrains anything, and it's resolved by **CDB forwarding**, not a register-file round-trip.
  **What the ROB adds:** original Tomasulo writes results to registers **as they complete (out of order)**, giving **imprecise exceptions** — if I1 raised an exception *after* I3 already wrote F0, the architectural state would be inconsistent and unrecoverable (Module IV). Adding a **Reorder Buffer** makes each instruction commit **in program order**: results are held in ROB entries (the destination is renamed to a ROB entry/physical register), broadcast on the CDB to consumers as usual, but the **architectural register/memory is updated only at commit, in order**. So I1, I2, I3 **commit in program order** regardless of completion order, yielding **precise exceptions** and enabling **speculation** (if I1 were after a mispredicted branch, its ROB entry and all younger ones are squashed before commit, Topic 64). **Tomasulo (renaming + CDB) + ROB (in-order commit) + branch prediction (speculation) = the modern out-of-order superscalar core.** The trace shows the essence: **rename to expose true dataflow, forward results by broadcast, and commit in order for correctness** — three ideas, from 1967 and 1985, that still define how high-performance processors work.
- **Related:** Register renaming & WAR/WAW (Topics 61, 64, 66), reorder buffer & precise exceptions (Topic 64, Module IV), speculation/Spectre (Topic 64, Module IX), scoreboarding comparison (Topic 66).

##### Further Reading — Topic 67
- Tomasulo, "An Efficient Algorithm for Exploiting Multiple Arithmetic Units," *IBM Journal of R&D* (1967).
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 (Tomasulo, speculation, ROB).
- Smith & Pleszkun, "Implementing Precise Interrupts," ISCA 1985 (ROB).

---

## End of Module VII

You now have the **complete pipelining/ILP layer (Topics 60–67)** — the story of how a processor **overlaps computation** to turn the wasteful serial instruction cycle (Module III) into a high-throughput engine. The arc: the **pipeline** (assembly line, throughput-not-latency, speedup = stages, the optimal-depth trade-off); the three **hazards** (structural/data/control) as the price of overlap, cured by forwarding (RAW), renaming (WAR/WAW), and prediction (control); **ILP** and its hard ceiling (the dataflow limit and the ILP wall that pushed the field to multicore); **superscalar** width (IPC > 1, and why VLIW lost the general-purpose battle); **out-of-order execution** (execute when ready, commit in order, the ROB reconciling performance with precise exceptions); **branch prediction** (bimodal → correlating → TAGE, BTB, RAS — making deep speculation pay off); and the two dynamic-scheduling engines — **scoreboarding** (OoO without renaming, stalling on name dependences) and **Tomasulo** (OoO *with* renaming via reservation-station tags and CDB broadcast, the ancestor of every modern core).

Recurring threads paid off here: **hide latency, don't reduce it** (Module VI) became OoO's reason for being; **precise exceptions** and the **reorder buffer** (Module IV) are finally built; **the power/ILP walls** (Module I) explain why this module is the *end* of the single-thread performance road. The grand synthesis — **rename to expose true dataflow, broadcast results, commit in order, speculate past branches** — is the modern CPU core in one sentence.

Hooks for later modules: **(1)** the ILP wall + power wall → **multicore, SMT, and data-level parallelism** (Module VIII), the field's answer when single-thread ILP ran out; **(2)** speculative out-of-order execution leaving cache traces → **Spectre/Meltdown** (Module IX), where this module's performance machinery becomes a security liability; **(3)** Tomasulo + ROB + prediction → the **real processor case studies** (Intel, AMD, Apple, RISC-V) of Module IX.

**Up next:**

- **Module VIII — Architectural Styles & Parallel Systems (Topics 68–84):** the largest remaining module. RISC vs CISC (finally, in full — the philosophy this course has referenced since Module I), ARM and x86 as case studies, then the pivot the ILP wall forced: **data-level parallelism** (SIMD, vector, GPU basics) and **thread-level parallelism** (multiprocessors, multicore, shared vs distributed memory), the **cache coherence** problem (the DMA/write-back hazards of Modules V–VI generalized) and **MESI**, interconnects, and the laws that bound it all — **Amdahl's Law** and **Flynn's taxonomy**.

> *"The number of transistors... but what do we DO with them?"* — the implicit question of the mid-2000s. Modules I–VII spent them making **one** instruction stream faster until ILP and power said *no more*. Module VIII spends them on **many** streams at once.

---

## Navigation

| ◀ Previous | Up | Next ▶ |
|---|---|---|
| [Module VI — Memory Systems](module-6-memory-systems.md) | [Index](00-index.md) | [Module VIII — Styles & Parallel Systems](module-8-architectural-styles-and-parallel-systems.md) |
