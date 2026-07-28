> **[◀ Index](00-index.md)** · Module **X of X** · **Prev:** [Module IX](module-9-modern-processors-and-trends.md) · **Next:** — (final module)

---

# MODULE X — REVISION, TRICKY-QUESTION BANK & APPENDICES

> **Where we are — the finale.** Modules I–IX built the complete arc: from bits and gates (I–II), through the basic computer and its instruction set (III–IV), I/O and memory (V–VI), pipelining and parallelism (VII–VIII), to the modern industry (IX). Module X **consolidates** all of it for revision and mastery. It has two final curriculum topics — **Revision/Synthesis (93)** and **Future Directions (94)** — followed by the **appendices** that are the practical heart of exam/interview preparation: a **master cheat sheet**, a **formula sheet**, **mnemonics**, a **glossary**, the long-promised **Tricky/Adversarial Question Bank** (the hardest, most counterintuitive questions — the ones that separate *understanding* from *memorization*), and the **100 / 50 / 50 question banks**, ending on the course's **key takeaways**. The deep treatments live in Modules I–IX; this module is the **scaffold for recall and the crucible for true understanding**.

---

## 93. Revision — The Through-Lines of Computer Architecture

### Concept Overview

#### Definition

This topic is the **synthesis** of the course's recurring ideas — the **through-lines** that appeared again and again across modules. Computer architecture is **not a list of facts** but a small set of **deep principles** that recur at every level, from a single adder to a global AI data center. If you internalize these through-lines, you can **reason about any design** (including ones not yet invented — Topic 94) rather than memorizing specifics. This is the most important revision content in the course: the **mental models** beneath everything.

#### The great through-lines (the course in a dozen ideas)

**1. "Where does complexity live?" — the movable hardware/software boundary.** Complexity can sit in **hardware** (microcode, OoO scheduling), the **compiler** (RISC, VLIW, scheduling), or **software/runtime**. The right place depends on **where the needed information lives** and **when the cost is paid**. RISC pushed *instruction* complexity to the compiler (compile-time, once); OoO put *scheduling* complexity in hardware (runtime, because cache/branch behavior is only known then); VLIW failed for general code by pushing scheduling to a compiler that lacked runtime information. *Appears in:* microprogramming (III), RISC/CISC (VIII), VLIW & OoO (VII–VIII).

**2. "Hide latency, don't reduce it."** You usually can't make a slow operation fast, but you can **overlap it with useful work** so its cost is hidden. Caches hide memory latency with locality; pipelining/OoO hide it with independent instructions; prefetching hides it by starting early; vectors hide it with declared independence; GPUs hide it with massive multithreading. *Appears in:* memory hierarchy (VI), pipelining/OoO (VII), vectors/GPUs (VIII).

**3. The wall sequence — every era hits a new bottleneck.** **Power wall** (end of Dennard, ~2005) → **ILP wall** (single-thread parallelism exhausted) → **memory wall** (memory slow vs compute) → **communication wall** (moving data between parallel units) → **the economics of Moore's Law itself** (transistor scaling no longer cheap). Each wall **forced a pivot**: to multicore, to specialization, to high-bandwidth/near memory, to chiplets. *Appears in:* I, VI, VII, VIII, IX.

**4. Latency vs throughput — and "bandwidth is buyable, latency is not."** These are **different** metrics; optimizing one often trades the other. You can add bandwidth (wider buses, more banks, more channels, parallel units) but latency is bounded by physics (speed of light, distance). Pipelining and parallelism raise **throughput** without lowering **latency**. *Appears in:* memory (VI), pipelining (VII), interconnects (VIII).

**5. Locality is the foundation of the memory hierarchy.** Programs exhibit **temporal** (reuse soon) and **spatial** (nearby-access) locality, which is **why caching works at all**. Every level of the hierarchy (registers → cache → RAM → disk) bets on locality. *Appears in:* memory (VI), and implicitly everywhere data is staged.

**6. "Make the common case fast" (Amdahl applied to design).** Optimize the **frequent** path; don't spend effort on rare cases. RISC's whole philosophy; cache design; branch prediction. Amdahl's Law formalizes it: improving a large fraction pays off, a small fraction can't. *Appears in:* RISC (VIII), Amdahl (VIII), all optimization.

**7. Abstractions have costs and leak.** Each abstraction layer (ISA as contract, virtual memory, the cache, the "squashed speculation is invisible" assumption) **hides complexity but adds indirection and can leak**. The ISA ossifies (compatibility); virtual memory needs the TLB; **speculation's microarchitectural traces leaked into Spectre**. *Appears in:* ISA (IV), virtual memory (VI), Spectre (IX).

**8. Trade-offs are universal — there is no free lunch.** Performance vs **power** vs **area/cost** vs **flexibility** vs **security** vs **complexity** vs **determinism**. Every design choice trades some of these. Chiplets trade communication latency for yield; speculation trades security for speed; caches trade cost for latency; specialization trades generality for efficiency. *Appears in:* everywhere — the essence of engineering.

**9. Three kinds of parallelism, and their limits.** **ILP** (within one instruction stream — pipelining, superscalar, OoO), **DLP** (same op on many data — SIMD, vectors, GPUs), **TLP** (many threads — multicore, multiprocessors). Each is bounded: ILP by dependencies/the ILP wall, DLP by data-parallelism/divergence, TLP by **Amdahl's serial fraction and communication**. *Appears in:* VII (ILP), VIII (DLP, TLP).

**10. The fundamental quantitative laws.** A handful of equations govern everything: the **iron law** (Time = IC × CPI × T_clock), **AMAT** (hit time + miss rate × miss penalty), **Amdahl's Law** (speedup ≤ 1/(1−p)), **pipeline speedup** (→ #stages), and the **roofline** (min of compute and bandwidth×intensity). Know these and you can analyze any performance claim. *Appears in:* VI, VII, VIII (Topics 82–83).

**11. Compatibility/ecosystem lock-in vs technical merit.** An ISA is a **contract** whose value is its **ecosystem**, so the *better* design doesn't automatically win — **lock-in** (x86) can beat merit (RISC), until a market without lock-in (mobile, AI accelerators) lets the better/cheaper/open option win. Outcomes are **market-by-market**. *Appears in:* ISA (IV), RISC/CISC/ARM/x86 (VIII), Intel/AMD/Apple/RISC-V (IX).

**12. Specialization vs generality (the post-Moore lever).** When general scaling stalls, **build hardware tailored to important workloads** (GPUs, NPUs, accelerators) for efficiency, trading generality. The defining move of the current era. *Appears in:* IX (Topics 86, 91).

#### How to use these for revision

When you face **any** question — exam, interview, or a real new chip — **map it to the through-lines** rather than recalling a memorized fact: *Which wall does this address? What latency is being hidden? Where does the complexity live? What's the trade-off? Which quantitative law applies? Is this about lock-in or merit?* This converts memorization into **reasoning**, which is robust to forgetting and generalizes to new material. The Tricky-Question Bank (Appendix E) is built precisely to test this skill.

#### Exam & interview strategy (practical)

- **Always reason from first principles**, then give the specific answer — examiners reward *why*, not just *what*.
- **Use the iron law / AMAT / Amdahl** to structure any performance question quantitatively.
- For "compare X and Y," give a **table of trade-offs** and end with **"it depends on the workload/constraint"** — the honest, high-scoring answer.
- For "why is X designed this way," name the **wall/constraint** it answers.
- **Show worked numericals step by step** (cache, Booth, Amdahl, pipeline) — partial credit lives in the steps.
- Beware **single-number traps** (GHz, MIPS, peak FLOPS) — invoke the iron law/roofline to expose them.
- State **assumptions** explicitly; acknowledge **trade-offs and uncertainty** — it signals understanding.

---

### Interview Questions — Topic 93

#### EASY

##### Q93.1 — Name the "wall sequence" and what each wall forced.
- **Difficulty:** Easy · **Time:** ~1–2 min
- **Answer:** **Power wall** (end of Dennard scaling) → forced **multicore + performance-per-watt focus**; **ILP wall** (single-thread parallelism exhausted) → reinforced the **multicore pivot**; **memory wall** (memory slow vs compute) → forced **deep cache hierarchies + high-bandwidth/near memory**; **communication wall** (data movement between parallel units) → forced **better interconnects + locality-aware design**; **end of Moore's economics** → forced **specialization (accelerators) + chiplets/packaging**. Each bottleneck triggered the next architectural era.

##### Q93.2 — State the iron law, AMAT, and Amdahl's Law from memory.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Iron law:** CPU Time = Instruction Count × CPI × Clock Period. **AMAT:** Average Memory Access Time = Hit Time + Miss Rate × Miss Penalty. **Amdahl's Law:** Speedup = 1 / ((1−p) + p/N), with maximum 1/(1−p) as N→∞ (p = parallelizable fraction).

#### MEDIUM

##### Q93.3 — Explain "hide latency, don't reduce it" with three different examples from the course.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** The principle: you often **can't make a slow operation faster**, but you can **overlap it with useful work** so its cost is hidden. **Examples:** (1) **Caches** (Module VI) don't make DRAM faster — they hide its latency by keeping reused data close, betting on **locality**. (2) **Out-of-order execution** (Module VII) doesn't speed up a cache miss — it **finds independent instructions to execute while the miss is outstanding**, hiding the latency behind useful work. (3) **GPUs** (Module VIII) don't reduce memory latency — they **switch to another warp** when one stalls, hiding latency with **massive multithreading**. (Also: prefetching starts the access early; vectors declare independent work; pipelining overlaps instruction stages.) In every case, the slow thing stays slow, but its latency is **masked by concurrency** — and notably, this often **converts a latency problem into a bandwidth demand** (the hidden cost).

#### HARD

##### Q93.4 — Pick any one through-line and trace it across at least four modules, showing how the same principle recurs at different scales.
- **Difficulty:** Hard · **Time:** ~5–6 min
- **Answer:** *(Example: "Where does complexity live?" — the movable hardware/software boundary.)* This single principle — that complexity can be placed in **hardware, the compiler, or software**, and the right place depends on **where the needed information lives and when the cost is paid** — recurs throughout the course at escalating scales: **(1) Module III (microprogramming):** the **control unit** can be **hardwired** (complexity in fixed logic — fast, rigid) or **microprogrammed** (complexity in a microcode ROM — flexible, slower). This is the boundary at the *control-unit* scale: Wilkes's microcode moved control complexity into an easily-modified microprogram, trading speed for design flexibility — the same trade-off, in miniature, that the whole RISC/CISC debate later replayed. **(2) Modules VII–VIII (RISC vs CISC):** at the *ISA* scale, **CISC put complexity in hardware** (microcoded complex instructions interpreting rich operations at runtime, every execution), while **RISC put it in the compiler** (simple instructions composed and scheduled at compile time, once). RISC won because paying the cost **once at compile time** (when you can also schedule for the pipeline) beats paying it **every execution in hardware** — *provided compilers got good enough*, which they did in the 1980s. The principle predicts RISC's victory: put complexity where the cost is paid least often and the information is available. **(3) Module VII (VLIW vs OoO):** at the *scheduling* scale, the boundary moved the **other way**. VLIW tried to put **scheduling complexity in the compiler** (static), but **failed for general code** because the compiler **lacks runtime information** (cache hits/misses, branch outcomes are unknowable at compile time). **OoO put scheduling complexity back in hardware** (dynamic) precisely because **the information it needs only exists at runtime**. So the *same* principle that sent *instruction* complexity to the compiler (RISC) sent *scheduling* complexity to hardware (OoO) — because the deciding factor is **where the information lives**, and they differ. **(4) Module IX (specialization & modern SoCs):** at the *system* scale, the boundary appears as **general-purpose hardware (flexible, software does the work) vs specialized accelerators (complexity baked into hardware for one workload)**. The post-Moore era pushes complexity *into specialized hardware* (NPUs, GPUs) for important workloads — accepting less generality because, with Moore's Law stalled, you can't get the efficiency from software on general hardware anymore. Again the same trade: put complexity where it buys the most efficiency given the constraints. **The recurrence reveals the depth:** at every scale — control unit (III), ISA (VII–VIII), scheduling (VII), system (IX) — architects face the **same fundamental question** ("where should this complexity live?") and answer it by the **same logic** ("where the needed information is, and when the cost is paid"). The *answer* changes with technology (compilers improving sent instruction complexity to software; runtime-only information kept scheduling in hardware; the end of Moore pushed workload complexity into specialized silicon), but the *question and the reasoning* are invariant. This is why understanding the **principle** (not the specific answers) is durable: a new technology shift will move the boundary again (e.g., AI compilers, new accelerators), and you'll be able to **predict which way** by asking the same question. A through-line traced across modules shows that computer architecture is **a few deep ideas applied repeatedly at different scales** — master the ideas, and the specifics become derivable rather than memorizable. *(Other through-lines — "hide latency," the wall sequence, latency-vs-throughput, lock-in-vs-merit — can be traced similarly, each recurring across many modules.)*
- **Related:** Microprogramming (III), RISC/CISC (VIII), VLIW/OoO (VII), specialization (IX); and the other through-lines above.

##### Further Reading — Topic 93
- Hennessy & Patterson, *A Quantitative Approach* — Ch. 1 ("Fundamentals of Quantitative Design and Analysis") is essentially this synthesis.
- Patterson & Hennessy, *COD* — the "Eight Great Ideas in Computer Architecture" (a similar through-line list).

---

## 94. Future Directions & Open Problems

### Concept Overview

#### Definition

This final curriculum topic looks **forward**: the **emerging paradigms and open problems** that may shape computer architecture beyond the mid-2020s. Unlike the rest of the course (settled theory) and even Module IX (current industry), this topic is **inherently speculative** — it concerns research and bets whose outcomes are **genuinely unknown**. I'll mark clearly what is **established trajectory** vs **speculative research** vs **open question**, and resist confident prediction where none is warranted. The honest stance: **the future of architecture is uncertain, shaped by which of several research directions pan out** against the constraints the course identified.

#### The driving problems (why new paradigms are sought)

The future is driven by the **unresolved walls** (Topic 93): **(1) the end of Moore/Dennard** (no more cheap transistor scaling), **(2) the memory and communication walls** (data movement dominates performance *and energy*), **(3) the energy/sustainability crisis** (computing — especially AI — consumes enormous and growing power; data-center electricity is a real constraint), and **(4) the security-performance tension** (Spectre-class issues). New paradigms are attempts to get **performance/efficiency by fundamentally different means** when the old means (shrink transistors, raise clocks) are exhausted.

#### Established trajectories (high confidence — continuations of Module IX trends)

- **More specialization / domain-specific architectures** — ever more tailored accelerators (AI, but also for other domains), the "**New Golden Age**" Hennessy & Patterson described. **Confidence: high** (already happening).
- **Chiplets + advanced packaging deepening** — 3D stacking, hybrid bonding, standardized chiplet ecosystems (UCIe), more "system-level" integration. **Confidence: high.**
- **Near/in-memory and high-bandwidth memory growth** — HBM, and bringing compute closer to memory to fight the memory/energy wall. **Confidence: high** for continued investment.
- **Heterogeneous integration as the norm** — CPUs + GPUs + NPUs + specialized blocks, increasingly disaggregated and composable. **Confidence: high.**

#### Emerging/speculative paradigms (genuine research — uncertain outcomes)

- **Processing-in-memory / near-data computing:** since **data movement dominates energy** (moving a number costs far more than computing on it), do the **computation where the data is** (in or near the memory) rather than hauling data to the CPU. Attacks the memory/energy wall at its root. **Status: active research, some commercial products; not yet mainstream.** *Significance if it works: could substantially cut the energy and latency of data-intensive (esp. AI) workloads.*
- **Optical / photonic computing and interconnects:** use **light** instead of electrons — most promising **near-term for interconnects** (optical links for the communication wall, esp. in AI data centers, where moving data between thousands of accelerators is the bottleneck — Module VIII Topic 81), with **optical *computation*** more speculative. **Status: optical interconnects advancing; optical computing research-stage.**
- **Neuromorphic computing:** hardware that **mimics the brain's structure** (spiking neurons, event-driven, massively parallel, ultra-low-power) — potentially very efficient for certain AI/sensory workloads. **Status: long-running research (Intel Loihi, IBM TrueNorth lineage); not mainstream; unclear if/when it breaks through.**
- **Quantum computing:** exploits **superposition and entanglement** to solve *specific* problems (factoring, certain simulations, optimization) potentially exponentially faster — but is **not a general-purpose replacement** for classical computers (it's a specialized accelerator for particular problem classes). **Status: real progress but still early — error correction, qubit count/quality, and decoherence are major unsolved challenges; practical broad advantage is uncertain and likely years-to-decades away for most applications. Be deeply skeptical of hype in either direction.**
- **New memory technologies:** non-volatile memories (MRAM, ReRAM, phase-change) that blur the storage/memory line, potentially reshaping the hierarchy (Module VI). **Status: niche/emerging; could matter for specific tiers.**
- **Memory disaggregation / CXL:** standards (like **CXL — Compute Express Link**) that let memory be **pooled and shared across machines** over a fast interconnect — flexible memory allocation in data centers, attacking memory capacity/cost. **Status: emerging, real industry traction.**

#### The enduring open problems (likely to persist)

- **The energy/sustainability problem** — computing's (especially AI's) **energy appetite** is growing faster than efficiency gains; this may become *the* binding constraint, making **performance-per-watt and total energy** the dominant concerns. **Likely the defining challenge.**
- **Programming parallel/heterogeneous systems** — turning many cores and diverse accelerators into usable performance remains **genuinely hard** (Amdahl, concurrency bugs, the difficulty of exploiting specialized hardware — Module VIII Topic 75). **Unsolved; arguably harder as systems diversify.**
- **The security-performance tension** — Spectre-class issues (Module IX Topic 91) have **no clean resolution**; designing fast *and* secure speculation is open.
- **The end-of-scaling endgame** — what carries computing forward when chiplets/packaging/specialization also saturate? Whether a **fundamentally new paradigm** (quantum, neuromorphic, optical) matures in time is **the deepest open question**.

#### Real-world analogy

The future of architecture is like **medicine after antibiotics' golden age**: the easy, universal wins (transistor scaling = antibiotics) are largely spent, so progress shifts to **specialized, targeted therapies** (domain-specific accelerators = precision medicine), **new modalities** still proving themselves (quantum/neuromorphic/optical = gene therapy, immunotherapy — promising, uncertain, not universal cures), and an overriding concern with **sustainability and side effects** (energy use, security = managing costs and complications). No single magic bullet replaces the old golden age; instead, a **diversified portfolio** of approaches, each suited to particular problems, advances the field — and **which bets pay off is genuinely unknown**.

#### Trade-offs / applications

- The future is a **portfolio of bets** against the same constraints the course taught: specialization (established), packaging/memory (established), and the **speculative frontier** (in/near-memory, optical, neuromorphic, quantum, new memories, disaggregation) — each attacking a specific wall (energy, memory, communication, the end of scaling), each with **uncertain payoff**. **Intellectual honesty demands acknowledging the uncertainty**: some of these will matter enormously, some will disappoint, and the timeline is unpredictable.
- **The durable point:** whatever comes, it will be **judged by the same fundamentals** — does it improve performance, efficiency (especially energy), or cost; what does it trade; which wall does it address; how is it programmed; is it secure? The course's principles (Topic 93) are the **lens for evaluating any future paradigm**, which is exactly why understanding them — not memorizing today's products — is what lasts. **The weather will change; the climate (the principles) endures.**

---

### Interview Questions — Topic 94

#### EASY

##### Q94.1 — Why is quantum computing not a general-purpose replacement for classical computers?
- **Difficulty:** Easy · **Time:** ~1–2 min
- **Answer:** Because quantum computers offer (potential) speedups only for **specific problem classes** (e.g., factoring, certain simulations and optimization) that map to quantum algorithms exploiting superposition/entanglement — they are a **specialized accelerator**, not a faster general computer. For most everyday computation they offer no advantage (and are slower/harder). They also face major unsolved challenges (error correction, decoherence, qubit quality/count), so practical broad advantage remains **uncertain and likely far off**. Think "special-purpose co-processor for particular problems," not "the next CPU."

##### Q94.2 — What single problem motivates processing-in-memory and optical interconnects alike?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Data movement** — moving data costs far more time and **energy** than computing on it (the memory and communication walls). **Processing-in-memory** computes where the data already is (avoiding moving it to the CPU); **optical interconnects** move data faster and more efficiently (light vs electrons) when it must move. Both attack the dominance of **data-movement cost** in modern performance and energy.

#### MEDIUM

##### Q94.3 — Why might energy become the defining constraint on future computing, and how does that reframe architecture?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Because **computing's energy demand is growing rapidly** (especially AI/data centers), while **efficiency gains have slowed** (end of Dennard/Moore — Modules I, IX), so total energy consumption and **performance-per-watt** are becoming the binding limits — data-center electricity (and cooling, water, grid capacity) are real, increasingly scarce resources, and **moving data dominates energy** (Module VIII Topic 81). This **reframes architecture** from "maximize performance" to "**maximize performance per joule**" and "**minimize data movement**": it favors **specialization** (accelerators do a task with far less energy than general hardware), **near/in-memory computing** (don't pay to move data), **locality-aware design** (keep data close), and **heterogeneity** (use the most efficient unit for each task). It elevates energy from a secondary concern to **the primary design objective** — arguably the central architectural challenge of the coming era. Performance is increasingly **constrained by energy, not transistors**.

#### HARD

##### Q94.4 — Evaluate the claim "a new computing paradigm (quantum/neuromorphic/optical) will soon replace classical architecture." Use the course's principles to give a disciplined, honest assessment.
- **Difficulty:** Hard · **Time:** ~5–6 min
- **Answer:** The claim is **almost certainly false as stated** ("soon replace"), and a disciplined assessment — grounded in the course's principles and intellectual honesty about uncertainty — explains why, while still taking the paradigms seriously. **Why "replace" is the wrong frame:** the course showed (Modules VIII–IX) that modern computing is already **heterogeneous** — different engines (CPU, GPU, NPU) for different workloads, each where it's best. New paradigms fit this pattern as **specialized accelerators for particular problem classes, not general replacements**: **Quantum** helps only specific problems (factoring, some simulation/optimization) and is **terrible at general computation** — it's a co-processor for a narrow domain, not a CPU; even in its domain, **error correction, decoherence, and qubit scaling are major unsolved problems**, so practical broad advantage is **uncertain and likely years-to-decades away** for most uses. **Neuromorphic** may be very efficient for **certain sensory/AI workloads** (event-driven, sparse) but is **not general-purpose** and has been "promising" for years without mainstream breakthrough — its niche and timeline are unclear. **Optical** is most credible **near-term for interconnects** (attacking the communication wall — Module VIII Topic 81), with optical *computation* far more speculative. So the realistic future is **classical architecture augmented by specialized paradigms where they excel** — exactly the heterogeneity trajectory (Module IX Topic 86), not replacement. **Why skepticism (in both directions) is warranted:** (1) **The ecosystem/software lock-in lesson (Module VIII Topic 71)** — classical architecture has **decades of software, tools, and trained people**; even a technically superior paradigm faces **enormous switching costs** and would win only where there's no incumbent lock-in or a decisive advantage (the same market-by-market logic as ISA competition). A "replacement" would have to overcome this, which is slow and partial at best. (2) **The "sufficiently smart X" trap** — like VLIW's "sufficiently smart compiler" (Module VII) that never fully materialized, paradigm hype often assumes breakthroughs (error-free qubits, neuromorphic algorithms, optical logic) that **remain unsolved**; betting on unproven breakthroughs is how predictions fail. (3) **The fundamentals still judge everything (Topic 93)** — any new paradigm must deliver **real performance/efficiency/cost wins, with acceptable trade-offs, that can be programmed and secured**; many promising technologies fail not on peak capability but on **programmability, integration, cost, or reliability** (recall why VLIW and Itanium failed despite elegant ideas). A paradigm can be physically impressive and still lose on these practical axes. (4) **But over-skepticism is also a trap** — dismissing new paradigms entirely ignores that **the old scaling is genuinely exhausted** (Module IX Topic 91), creating real pressure and opportunity for alternatives; some *will* matter (optical interconnects already do; specialization already dominates). The honest stance is **calibrated uncertainty**: take the paradigms seriously as **potential specialized accelerators for specific domains**, expect them to **augment rather than replace** classical heterogeneous systems, **don't predict timelines confidently** (the history of these predictions is littered with failures in both directions), and **judge each by the fundamentals** (efficiency, programmability, cost, security, and which wall it addresses) rather than by hype. **The course-grounded conclusion:** computing's future is most likely **continued heterogeneity** — classical architecture (CPUs/GPUs/NPUs, chiplets, near-memory) as the backbone, **augmented by specialized paradigms (quantum, neuromorphic, optical, in-memory) where they offer decisive advantages for particular problems**, with **energy as the increasingly dominant constraint** and **no single paradigm "replacing" the others**. Whether and when any frontier paradigm matures broadly is **genuinely unknown** — and the intellectually honest answer to "will X replace classical computing soon?" is **"almost certainly not 'replace,' possibly 'augment in specific domains,' on an uncertain timeline — and the fundamentals will decide which, as they always have."** This calibrated humility — taking possibilities seriously without succumbing to hype, and judging everything by durable principles — is itself the **final lesson of the course**: architecture is a discipline of **reasoning under constraints and uncertainty**, not of prophecy. *(All forward-looking claims here are inherently uncertain; treat them as reasoned possibilities, not predictions.)*
- **Related:** Heterogeneity & specialization (Module IX Topics 86, 91), ecosystem lock-in (Module VIII Topic 71), the VLIW/Itanium cautionary tale (Module VII), energy as constraint (Module I, Topic 94), the through-lines (Topic 93).

##### Further Reading — Topic 94
- Hennessy & Patterson, "A New Golden Age for Computer Architecture," *CACM* (2019).
- Reputable surveys on quantum computing, neuromorphic computing, processing-in-memory, and CXL (2024–2026) — *treat all forward-looking claims with calibrated skepticism.*

---

# APPENDICES

> The appendices are **revision and reference tools**. The deep explanations live in Modules I–IX; here everything is **condensed for rapid recall, drill, and self-testing**. Use the cheat sheet and formula sheet for quick review, the mnemonics to anchor memory, the **Tricky Bank (Appendix E)** to test true understanding, and the question banks (F–H) for exam/viva drill.

---

## Appendix A — Master Cheat Sheet (per-module essentials)

**Module I — Foundations & Data Representation**
- Positional number systems; base conversion; **unsigned n-bit range [0, 2ⁿ−1]**, **two's-complement range [−2ⁿ⁻¹, 2ⁿ⁻¹−1]** (asymmetric — one extra negative).
- Two's complement: **negate = invert all bits + 1**; subtraction = add the negative; **no separate −0**; overflow when carry-in ≠ carry-out of sign bit.
- **IEEE 754:** value = (−1)ˢ × 1.mantissa × 2^(exp−bias); **bias 127 (single/32-bit), 1023 (double/64-bit)**; special values (0, ∞, NaN, denormals).
- Character codes (ASCII, Unicode); **Moore's Law** (transistors ~2×/2yr) & **Dennard scaling** (ended ~2005 → power wall).

**Module II — Digital Logic → Micro-operations**
- Boolean algebra, gates, **K-maps** (minimization), combinational vs sequential logic.
- Adders (ripple-carry, carry-lookahead), multiplexers, decoders, flip-flops, registers, counters.
- **Booth's algorithm** (signed multiply), **restoring & non-restoring division** (know the dry-runs).
- Register transfer language; micro-operations.

**Module III — Basic Computer Organization & Control**
- Von Neumann model; **Mano's basic computer** (AC, PC, AR, IR, DR, TR); instruction cycle (fetch-decode-execute).
- **Hardwired control** (fast, rigid) vs **microprogrammed control** (flexible, microcode ROM — Wilkes).

**Module IV — Instruction Set Architecture (ISA)**
- ISA = **hardware/software contract**; addressing modes; instruction formats; 0/1/2/3-address; **load-store (RISC) vs memory operands (CISC)**.
- Stack, subroutines (stack enables **recursion/reentrancy**), **interrupts → precise exceptions → reorder buffer**.
- **ISA ossification** (compatibility locks the ISA in).

**Module V — Input/Output Organization**
- **Programmed I/O** (polling — CPU busy-waits), **interrupt-driven I/O**, **DMA** (device ↔ memory directly, CPU freed).
- DMA modes: **burst, cycle-stealing, transparent**; **DMA cache-coherence problem** (stale data).
- I/O interfaces; parallel vs serial; buses; memory-mapped vs isolated I/O.

**Module VI — Memory Systems**
- **Hierarchy** (registers → L1/L2/L3 → RAM → disk): faster+smaller+costlier at top. Built on **locality** (temporal, spatial).
- **Cache mapping:** direct / set-associative / fully associative; **address = tag | index | offset**; replacement (LRU, etc.); write policies (**write-through vs write-back**, write-allocate).
- **AMAT = hit time + miss rate × miss penalty.** **3 C's:** compulsory, capacity, conflict (+ coherence = 4th C).
- **SRAM** (fast, 6T, no refresh — cache) vs **DRAM** (dense, 1T+capacitor, **needs refresh** — main memory); ROM/flash; CAM.
- **Virtual memory** (paging, segmentation), **TLB** (caches translations), **MMU**; page faults.

**Module VII — Pipelining & ILP**
- Pipeline = assembly line; **throughput up, latency not down**; **speedup → #stages**; CPI_ideal = 1.
- **Hazards:** structural, **data (RAW true; WAR/WAW false/name)**, control (branch). Fixes: forwarding (RAW), renaming (WAR/WAW), prediction (control).
- **ILP** & its wall; **superscalar** (IPC>1); **VLIW** (compiler-scheduled, failed for general code).
- **Out-of-order:** execute when ready, **commit in order (ROB)** → precise exceptions; **register renaming**.
- **Branch prediction** (1-bit → 2-bit → correlating → TAGE; BTB, RAS); **scoreboarding** (no renaming, stalls WAR/WAW) vs **Tomasulo** (reservation stations + CDB + renaming).

**Module VIII — Architectural Styles & Parallel Systems**
- **RISC** (simple, fixed-length, load-store, compiler-heavy) vs **CISC** (complex, variable-length, microcode); **modern x86 = CISC ISA, RISC engine** (µops).
- **ARM** (RISC, perf/watt, licensing) vs **x86** (CISC, compatibility, decode tax).
- **Flynn:** SISD, **SIMD** (data parallel — vectors, GPUs), MISD (rare), **MIMD** (multicore, clusters).
- **SIMD/vectors/GPUs** (data-level parallelism; GPU = throughput, SIMT/warps, divergence); **multiprocessors/multicore** (TLP); **shared (UMA/NUMA, needs coherence) vs distributed (message-passing, scales) memory**.
- **Cache coherence** (snooping vs directory); **MESI** (Modified/Exclusive/Shared/Invalid; E avoids needless invalidate; false sharing); **interconnects** (bus→ring→mesh→fat-tree; bisection bandwidth).
- **Iron law:** Time = IC × CPI × T_clock; **roofline** (min of compute, BW×intensity); **Amdahl** (max speedup 1/(1−p)); **Gustafson** (weak scaling).

**Module IX — Modern Processors & Trends** *(mid-2026 snapshot — volatile)*
- **Embedded** (ARM Cortex-M/RISC-V; edge AI); **modern SoC** = heterogeneous (P/E cores + GPU + NPU + chiplets).
- **Intel** (x86 IDM, 18A/RibbonFET/PowerVia, foundry pivot); **AMD** (x86 fabless + chiplets, Zen, TSMC); **Apple Silicon** (ARM, vertical integration, unified memory); **RISC-V** (open, royalty-free, sovereignty).
- **Trends:** end of Moore → **chiplets + packaging (CoWoS, UCIe) + HBM + specialization (AI accelerators)**; **AI** as structural driver; **Spectre/Meltdown** = speculation's security tax.

---

## Appendix B — Formula & Quantitative Reference Sheet

**Number representation**
- Unsigned n-bit range: **0 to 2ⁿ − 1**. Two's-complement n-bit range: **−2ⁿ⁻¹ to 2ⁿ⁻¹ − 1**.
- Two's-complement of X (n bits): **2ⁿ − X** = (invert bits) + 1.
- IEEE 754 value: **(−1)ˢ × (1 + mantissa) × 2^(exponent − bias)**; bias = **127** (32-bit), **1023** (64-bit).
- Hamming code (SEC): **2ʳ ≥ m + r + 1** (r = parity bits, m = data bits).

**Performance (the iron law and friends)**
- **CPU Time = Instruction Count (IC) × CPI × Clock Period = IC × CPI / Clock Rate.**
- **MIPS = Clock Rate / (CPI × 10⁶)** — *misleading metric; don't compare across ISAs.*
- **Speedup = Performance_new / Performance_old = Time_old / Time_new.**
- **Parallel efficiency = Speedup / N** (N = processors).
- Means: **arithmetic** (for times: Σtᵢ/n), **harmonic** (for rates: n/Σ(1/rᵢ)), **geometric** (for ratios: (Πrᵢ)^(1/n) — used by SPEC).

**Amdahl's & Gustafson's Laws**
- **Amdahl (strong scaling):** Speedup = **1 / ((1−p) + p/N)**; max (N→∞) = **1/(1−p)**. (p = parallelizable fraction.)
- **Gustafson (weak scaling):** Scaled Speedup ≈ **N − (1−p)(N−1)**.

**Pipelining**
- **Speedup = (n × k) / (k + n − 1)** → **k** (number of stages) as n→∞. (n = instructions, k = stages.)
- **CPI = CPI_ideal (=1) + stall cycles per instruction.**
- **Branch CPI penalty = branch frequency × misprediction rate × misprediction penalty.**

**Cache & memory**
- **AMAT = Hit Time + Miss Rate × Miss Penalty.** Multi-level: **AMAT = HitTime_L1 + MissRate_L1 × (HitTime_L2 + MissRate_L2 × MissPenalty_L2)**.
- Address breakdown: **offset bits = log₂(block size)**; **index bits = log₂(number of sets)**; **tag bits = address bits − index − offset**.
- **Number of sets = Cache Size / (Block Size × Associativity)**; **Number of blocks (lines) = Cache Size / Block Size**.
- **Effective access time (2-level) = H₁·T₁ + (1−H₁)·(T₂ ...)**; generalize down the hierarchy.

**Roofline (data-parallel performance)**
- **Attainable Performance = min( Peak Compute, Peak Memory Bandwidth × Arithmetic Intensity )**; Arithmetic Intensity = **FLOPs / byte of memory traffic**. Ridge point separates **memory-bound** (low intensity) from **compute-bound** (high intensity).

**Power (context)**
- **Dynamic power ∝ Capacitance × Voltage² × frequency** (P ∝ C·V²·f) — why frequency and voltage scaling hit the power wall.

---

## Appendix C — Mnemonics & Memory Aids

- **Pipeline stages (5-stage RISC):** *"**I**nstructors **D**on't **EX**plain **MEM**ory **W**ell"* → **IF, ID, EX, MEM, WB**.
- **Data-hazard types:** **RAW, WAR, WAW** — *only **RAW** is a "true" dependency; **WAR/WAW** are "false" (name) — removed by **renaming**.* (Mnemonic: **R**AW is **R**eal.)
- **Cache miss "3 C's":** **C**ompulsory (cold), **C**apacity, **C**onflict (+ **C**oherence = the 4th C in multicore).
- **MESI states:** **M**odified, **E**xclusive, **S**hared, **I**nvalid — *"**M**y **E**xclusive **S**hared **I**nvalidations."* (E = clean & sole copy → can write silently.)
- **Flynn's taxonomy:** **SISD, SIMD, MISD, MIMD** = (Single/Multiple Instruction) × (Single/Multiple Data). *Mnemonic: instruction-streams first, data-streams second.*
- **DMA transfer modes:** **B**urst (block-at-once), **C**ycle-stealing (one word, give bus back), **T**ransparent (only when CPU idle). *"**B**ig **C**hunks, **T**iny steals, **T**ransparent stealth."*
- **DRAM vs SRAM:** *"**D**RAM is **D**ynamic → needs **refresh** (capacitor leaks); **S**RAM **S**tays **S**et (latch, no refresh)."* DRAM = dense/cheap/slow (main memory); SRAM = fast/expensive (cache).
- **RISC vs CISC:** *RISC = **R**educed (simple, **R**egister-register, compiler does work); CISC = **C**omplex (memory operands, micro**C**ode).*
- **Write policies:** **Write-through** (write to cache *and* memory — simple, more traffic) vs **Write-back** (write to cache only, flush later — less traffic, needs dirty bit).
- **Amdahl's intuition:** *"**Nine women can't make a baby in one month**"* — the serial fraction can't be parallelized; **max speedup = 1/(serial fraction)**.
- **Iron law:** *"**Time = I·C·T**"* → **I**nstruction count × **C**PI × clock **T**ime. (All three matter — never judge by one.)
- **Two's complement negate:** *"**Flip and add one.**"*
- **Endianness:** *"**Little**-endian: **little** (least-significant) byte at the **little** (lowest) address."*
- **Locality:** **T**emporal (**T**ime — reused soon) & **S**patial (**S**pace — nearby accessed soon).
- **Hide latency, don't reduce it** — the one-line soul of the memory hierarchy, OoO, vectors, and GPUs.
- **The wall sequence:** *Power → ILP → Memory → Communication → Moore's economics* ("**P**lease **I**gnore **M**y **C**onstant **M**oaning").

---

## Appendix D — Glossary of Key Terms

- **AMAT (Average Memory Access Time):** Hit Time + Miss Rate × Miss Penalty — the headline metric for a memory level.
- **Addressing mode:** how an instruction specifies its operand's location (immediate, register, direct, indirect, indexed, etc.).
- **Amdahl's Law:** speedup from parallelism is capped by the serial fraction; max speedup = 1/(1−p).
- **Associativity:** how many cache lines a given memory block may occupy (direct-mapped = 1, fully associative = all, set-associative = k).
- **Backside power delivery:** routing power on the back of the die (e.g., Intel PowerVia) to cut congestion/improve efficiency.
- **Bandwidth:** data transferred per unit time (throughput of a link/memory). *Buyable; contrast latency.*
- **Bisection bandwidth:** bandwidth across the narrowest cut splitting a network in half — a key scalability metric.
- **Booth's algorithm:** efficient signed-multiplication algorithm encoding runs of 1s.
- **Branch prediction:** guessing branch outcomes/targets to keep a pipeline full (bimodal, correlating, TAGE; BTB, RAS).
- **Cache:** small fast memory holding recently/likely-used data, exploiting locality.
- **Cache coherence:** keeping multiple cached copies of a memory location consistent across cores (snooping or directory).
- **CAM (Content-Addressable Memory):** memory searched by content, not address (used in TLBs, fully-associative caches).
- **Chiplet:** a small die combined with others via advanced packaging to form one processor (better yield/cost/scalability).
- **CISC (Complex Instruction Set Computer):** rich, variable-length, microcoded instructions (e.g., x86).
- **CPI (Cycles Per Instruction):** average clock cycles per instruction; a microarchitecture metric in the iron law.
- **CDB (Common Data Bus):** in Tomasulo's algorithm, broadcasts results to all waiting reservation stations/registers.
- **Control hazard:** pipeline stall risk from not knowing the next instruction after a branch until it resolves.
- **Data hazard:** pipeline dependency where an instruction needs a not-yet-produced result (RAW true; WAR/WAW name/false).
- **Dennard scaling:** historical trend that power density stayed constant as transistors shrank; **ended ~2005 → the power wall.**
- **Directory (coherence):** a structure tracking which caches hold each block, enabling scalable (non-broadcast) coherence.
- **DMA (Direct Memory Access):** device transfers data to/from memory without per-word CPU involvement.
- **DRAM:** dense, cheap main memory (1 transistor + capacitor per bit); **must be refreshed**; slower than SRAM.
- **Endianness:** byte ordering of multi-byte values (little-endian = least-significant byte at lowest address).
- **Flynn's taxonomy:** SISD, SIMD, MISD, MIMD — classifying architectures by instruction × data streams.
- **Forwarding (bypassing):** routing a result directly to a dependent instruction before write-back, eliminating most RAW stalls.
- **FLOPS:** floating-point operations per second; meaningful for numeric/AI workloads (peak FLOPS overstates real performance).
- **GPU:** throughput-oriented processor with thousands of simple cores; hides latency via massive multithreading (SIMT).
- **Hazard:** any condition that prevents the next instruction issuing in its intended cycle (structural/data/control).
- **HBM (High-Bandwidth Memory):** stacked DRAM on an interposer giving very high bandwidth for AI/HPC accelerators.
- **Hit / Miss:** whether requested data is found (hit) or not (miss) at a cache level.
- **ILP (Instruction-Level Parallelism):** parallelism among independent instructions in one stream (exploited by pipelining/superscalar/OoO).
- **Interrupt:** asynchronous signal diverting the CPU to a handler; basis of interrupt-driven I/O.
- **IPC (Instructions Per Cycle):** = 1/CPI; >1 for superscalar processors.
- **ISA (Instruction Set Architecture):** the hardware/software contract — the programmer-visible interface (registers, instructions, modes).
- **Iron law:** CPU Time = Instruction Count × CPI × Clock Period.
- **Locality:** programs tend to reuse recent data (temporal) and access nearby data (spatial) — the basis of caching.
- **LRU (Least Recently Used):** common cache replacement policy evicting the longest-unused line.
- **MESI:** snooping coherence protocol with Modified/Exclusive/Shared/Invalid states (write-invalidate).
- **Memory wall:** the growing gap between fast CPUs and slow memory; the central memory-system challenge.
- **MIMD:** multiple processors, each with its own instruction & data stream (multicore, clusters) — thread-level parallelism.
- **MMU (Memory Management Unit):** hardware performing virtual-to-physical address translation and protection.
- **Moore's Law:** transistor count per chip ~doubles every ~2 years (now dramatically slowed).
- **Multicore:** multiple CPU cores on one chip — the answer to the power/ILP walls.
- **NUMA (Non-Uniform Memory Access):** shared-memory system where local memory is faster than remote; scales better than UMA.
- **NPU (Neural Processing Unit):** accelerator for AI/ML inference (matrix/tensor ops), now standard in SoCs.
- **Out-of-order (OoO) execution:** execute instructions when operands are ready (not program order); commit in order via the ROB.
- **Page fault:** trap when an accessed virtual page isn't in physical memory; OS fetches it from disk.
- **Paging:** virtual-memory scheme dividing address space into fixed-size pages mapped to physical frames.
- **Pipeline:** overlapping instruction execution in stages (assembly line) — raises throughput, not single-instruction latency.
- **Precise exception:** the guarantee that, on a fault, architectural state reflects exactly the in-order prefix of executed instructions (enabled by the ROB).
- **Programmed I/O:** CPU directly polls/transfers I/O data (busy-waiting) — simple but CPU-wasteful.
- **RAW / WAR / WAW:** Read-After-Write (true), Write-After-Read (anti), Write-After-Write (output) dependencies.
- **Register renaming:** mapping architectural registers to a larger physical set to remove WAR/WAW false dependencies (enables OoO).
- **Reservation station:** per-functional-unit buffer in Tomasulo's algorithm holding an instruction and its operands/tags (implements renaming).
- **RISC (Reduced Instruction Set Computer):** simple, fixed-length, load-store instructions; complexity in the compiler.
- **RISC-V:** an open, royalty-free, modular RISC ISA (the "third pillar" alongside x86 and ARM).
- **ROB (Reorder Buffer):** buffers in-flight instructions to enforce in-order commit (precise exceptions) atop OoO execution.
- **Roofline model:** performance = min(peak compute, bandwidth × arithmetic intensity); shows memory- vs compute-bound regimes.
- **Scoreboarding:** dynamic-scheduling technique (CDC 6600) enabling OoO **without** renaming (stalls on WAR/WAW).
- **SIMD:** one instruction operating on many data elements (data-level parallelism — SSE/AVX/NEON, vectors, GPUs).
- **SIMT (Single Instruction, Multiple Threads):** GPU model — threads programmed independently, executed SIMD-style in warps.
- **SMT (Simultaneous Multithreading):** running multiple threads on one core to fill idle issue slots (e.g., Hyper-Threading).
- **SRAM:** fast, low-density memory (≈6 transistors/bit), no refresh — used for caches.
- **Speculation:** executing instructions before knowing they're needed/correct (e.g., past a predicted branch); squashed if wrong.
- **Spectre / Meltdown:** speculative-execution side-channel vulnerabilities leaking data via microarchitectural (cache-timing) traces.
- **Superscalar:** issuing/executing more than one instruction per cycle (IPC > 1).
- **TLB (Translation Lookaside Buffer):** cache of recent virtual-to-physical address translations (a CAM-like structure).
- **Tomasulo's algorithm:** dynamic scheduling with reservation stations + CDB + implicit renaming (ancestor of modern OoO cores).
- **Throughput:** work completed per unit time (contrast latency = time per single operation).
- **Two's complement:** the standard signed-integer representation; negate = invert + 1; subtraction via addition.
- **UMA (Uniform Memory Access):** shared-memory system with equal memory latency for all processors (SMP); limited scalability.
- **Vector processor:** executes operations on whole arrays via pipelined units with vector registers (Cray; ARM SVE, RISC-V V).
- **Virtual memory:** abstraction giving each process a large private address space mapped to physical memory + disk.
- **VLIW (Very Long Instruction Word):** compiler packs parallel operations into one wide instruction (failed for general code).
- **Von Neumann architecture:** stored-program model with shared memory for instructions and data (and its "bottleneck").
- **Warp:** a group of GPU threads (e.g., 32) executing one instruction in lockstep (SIMD under SIMT).
- **Write-back / Write-through:** cache write policies — update memory lazily on eviction (write-back) vs immediately (write-through).

---

## Appendix E — The Tricky / Adversarial Question Bank

> **The crown jewel — deliberately withheld until now.** These are the **counterintuitive, misconception-exposing, synthesis-demanding** questions — the ones that **separate memorization from understanding**. Each presents an apparent paradox or trap; the answer reveals the deeper principle. If you can answer these from reasoning (not recall), you understand computer architecture. Try each *before* reading the answer.

---

**T1. If caches make memory access faster, why not just build *all* of main memory from cache technology (SRAM) and eliminate the hierarchy entirely?**

Because **speed, density, cost, and power trade off against each other**, and SRAM loses on the latter three. **SRAM uses ~6 transistors per bit** (a latch) — it's fast and needs no refresh, but it's **expensive, low-density, and power-hungry**. **DRAM uses ~1 transistor + 1 capacitor per bit** — far denser and cheaper, so you get **gigabytes** affordably, at the cost of speed and refresh. Building, say, 32 GB of SRAM would be **astronomically expensive, physically enormous, and power-prohibitive** — and, subtly, **a huge SRAM would itself be slow**, because access time grows with array size (longer wires, bigger decoders, more capacitance): a giant SRAM wouldn't have L1's latency anyway. The hierarchy exists **precisely because no single memory technology is simultaneously fast, large, cheap, and low-power** — so you use a *little* fast SRAM (cache) backed by a *lot* of cheap DRAM, and **locality** makes the small fast tier serve most accesses. The hierarchy isn't a workaround; it's the **optimal response to a fundamental materials/physics/economics trade-off**. *(Principle: trade-offs are universal; the memory hierarchy is the resolution of the speed-capacity-cost-power tension, enabled by locality.)*

---

**T2. A program runs *slower* after you increase the cache size. How is that possible?**

Several ways, each revealing that **"bigger cache" is not unconditionally better**: **(1) Higher hit latency** — a larger cache is **physically slower to access** (bigger array → longer wires/decode → higher hit time). By AMAT = **hit time** + miss rate × miss penalty, if the workload already had a high hit rate, the **increased hit time can outweigh the slightly reduced miss rate**, raising AMAT. **(2) Lower clock frequency** — a bigger cache may **lengthen the critical path**, forcing a lower clock that slows the *entire* processor (iron law: clock period up). **(3) Different geometry side effects** — if "bigger" came with changed associativity or line size, it could worsen conflict/pollution behavior for a particular access pattern. **(4) Workload doesn't benefit** — a **streaming** workload (no reuse) gets ~nothing from more capacity but still pays any added latency. So a bigger cache helps **only if the reduced miss rate outweighs the increased hit time/clock cost for that workload** — and for already-cache-friendly or streaming code, it can be a net loss. *(Principle: AMAT is a balance; optimizing one term — capacity/miss rate — can worsen another — hit time/clock; "more" isn't free.)*

---

**T3. You double the clock frequency, but the program speeds up by only ~10%. Why didn't performance double?**

Because **frequency is only one factor in the iron law** (Time = IC × CPI × Clock Period), and the others don't improve — in fact, **CPI gets worse** when you raise frequency without fixing memory. The dominant reason is the **memory wall**: a cache miss costs a **fixed amount of *time*** (DRAM latency in nanoseconds), so at double the clock it costs **twice as many *cycles*** — i.e., **CPI rises** because stalls now span more cycles. If the program spends much of its time **stalled on memory** (as many do), doubling the clock speeds up only the **compute portion**, while the **memory-bound portion is unchanged in wall-clock time** — a direct application of **Amdahl's Law** (the memory-stall fraction is the "serial"/unaccelerated part). So overall speedup is far below 2×. (This is exactly why the **megahertz race ended** and why **memory bandwidth/latency often matters more than clock speed**.) *(Principle: the iron law + memory wall + Amdahl — clock is one factor; memory-bound time doesn't shrink with clock, so CPI rises and speedup is capped by the non-compute fraction.)*

---

**T4. Adding a second (or hundredth) processor to a *parallel* program makes it run *slower*. How can more hardware reduce performance?**

Because **parallelism has overheads that can exceed the benefit**: **(1) Communication/synchronization cost** — coordinating processors (locks, barriers, message-passing) takes time that **grows with processor count**; past a point, you spend more time coordinating than computing. **(2) Cache-coherence traffic** (Module VIII) — more cores sharing data generate **invalidations and coherence misses** that consume interconnect bandwidth and stall cores; **false sharing** can make this catastrophic even without real sharing. **(3) Contention** — cores fight over shared resources (memory bandwidth, a hot lock, the interconnect, the LLC); adding cores **increases contention**, which can slow everyone. **(4) Amdahl + overhead** — Amdahl already caps speedup by the serial fraction; **add real-world overhead** (which *grows* with N) and the speedup curve can **turn downward** — beyond an optimal N, more processors yield *negative* returns. **(5) Load imbalance** — poorly divided work leaves some cores idle while others are overloaded. So parallel speedup is **not monotonic**: there's an optimal processor count, and exceeding it (especially for a problem too small to amortize the overhead) makes things **worse**. *(Principle: parallelism is bounded by Amdahl AND by communication/coherence/contention overhead that grows with N — "hide latency → bandwidth/communication demand," and the communication wall.)*

---

**T5. Two's-complement representation has *one more negative number than positive*. Why — and what real, dangerous bug does this asymmetry cause?**

**Why:** in n bits there are **2ⁿ** patterns. Zero takes **one** pattern, and it's grouped with the non-negatives. That leaves **2ⁿ − 1** patterns for nonzero values, split as **2ⁿ⁻¹ negatives** (−1 down to −2ⁿ⁻¹) and **2ⁿ⁻¹ − 1 positives** (1 up to 2ⁿ⁻¹ − 1) — so there's **one extra negative** (the most-negative number −2ⁿ⁻¹ has **no positive counterpart**). E.g., 8-bit: range −128…+127; **+128 doesn't exist**. **The dangerous bug:** **negating the most-negative number overflows** — `−(−2ⁿ⁻¹)` would be `+2ⁿ⁻¹`, which **isn't representable**, so `−INT_MIN == INT_MIN` (the negation "wraps" back to itself!). Likewise `abs(INT_MIN)` is **negative** (or undefined), and `INT_MIN / −1` overflows. This causes **real security and correctness bugs** (e.g., an `abs()` returning a negative value bypassing a bounds check, or signed-overflow undefined behavior). The asymmetry is a direct, unavoidable consequence of representing zero once among 2ⁿ patterns — and a classic interview/CTF gotcha. *(Principle: representation has edge cases with real consequences; two's complement's elegance — one zero, addition-based subtraction — comes with the most-negative-number asymmetry.)*

---

**T6. Why does `0.1 + 0.2` not exactly equal `0.3` on essentially every computer?**

Because **IEEE 754 floating point is binary**, and **0.1, 0.2, and 0.3 have no exact finite binary representation** — just as **1/3 has no exact finite *decimal*** (0.333…), **1/10 has no exact finite *binary*** (0.0001100110011… repeating). So 0.1 and 0.2 are stored as the **nearest representable binary values** (slightly off), and their **sum rounds to a value slightly different from the nearest representable 0.3**. The tiny rounding errors don't cancel, so `0.1 + 0.2` yields something like `0.30000000000000004`, which `≠` the stored `0.3`. This isn't a bug — it's the **fundamental nature of finite-precision binary floating point**: most "nice" decimal fractions are **non-terminating in binary** and must be rounded. The lessons: **never compare floats for exact equality** (use a tolerance/epsilon), and understand that floating point trades exactness for enormous range/efficiency. *(Principle: representation is finite and base-dependent; binary floating point can't exactly represent most decimal fractions, so rounding error is intrinsic, not accidental.)*

---

**T7. A RISC machine executes *more* instructions than a CISC machine for the same program (a CISC instruction does more per instruction). Yet RISC machines are often *faster*. Isn't that a contradiction?**

No — it's the **iron law** resolving an apparent paradox. **Performance = IC × CPI × Clock Period**, the *product* of three factors. RISC **raises IC** (more, simpler instructions for the same work) but **lowers CPI** (simple instructions pipeline cleanly toward ~1 cycle each, with hazards forwarded/predicted) **and raises clock frequency** (simple fixed-length instructions enable a short critical path and easy decode). CISC **lowers IC** (rich instructions) but historically **raises CPI** (complex multi-cycle microcoded instructions) **and lowers clock** (complex decode/microcode lengthens the critical path). The **net product** can favor RISC: the IC increase is **more than offset** by the CPI and clock improvements. This is also why **MIPS (instructions/second) is a misleading metric** — it rewards high IC, so RISC can post higher MIPS *and* finish faster, or the comparison can mislead either way. The only honest metric is **total execution time** (the iron-law product on a real workload). *(Principle: never judge by one factor — the iron law is a product; RISC trades more instructions for lower CPI and higher clock, and the product is what matters.)*

---

**T8. Modern branch predictors are ~99% accurate. Why does the remaining 1% of mispredictions matter so much?**

Because the **misprediction penalty is large** (it scales with **pipeline depth** — a flush discards all the wrongly-fetched, in-flight instructions), and branches are **frequent**, so even a small misprediction *rate* produces a meaningful **CPI penalty**: **CPI_penalty = branch frequency × misprediction rate × penalty**. On a **deep, wide modern pipeline** the penalty might be ~15–20 cycles. With ~20% branches and a 15-cycle penalty: at **99%** accuracy the penalty is 0.20 × 0.01 × 15 = **0.03 CPI**, but at **95%** it's 0.20 × 0.05 × 15 = **0.15 CPI** — a **5× difference** in lost performance for a 4-percentage-point accuracy change. Because deep pipelines amplify each miss so heavily, the **last fractions of a percent of accuracy are worth enormous hardware investment** (hence TAGE, perceptron predictors). It also explains why **deeper pipelines demand near-perfect prediction** to be worthwhile — the penalty grows with depth, so a deep pipeline with a mediocre predictor is a disaster. *(Principle: penalty × frequency, amplified by pipeline depth; rare events with large, frequent penalties dominate — the same "small fraction, big effect" logic as Amdahl.)*

---

**T9. Pipelining *increases* the latency of every single instruction (extra pipeline-register delays). So how can it possibly make a computer faster?**

Because performance is about **throughput, not single-instruction latency** — and pipelining trades a tiny latency increase for a huge throughput gain. A pipelined instruction passes through more stages (each adding register/latch overhead), so its **individual latency rises slightly**. But once the pipeline is **full**, **one instruction *completes* every cycle** instead of one every k cycles — so for a long instruction stream, **throughput approaches k× higher** (k = stages). Programs execute **billions of instructions**, so what matters is **instructions completed per second (throughput)**, not how long one instruction takes in isolation. It's the **assembly line / laundromat** insight: an assembly line doesn't build one car faster (latency unchanged or worse), but it builds **vastly more cars per hour** (throughput) by overlapping. The slight per-instruction latency penalty is **utterly dwarfed** by the throughput gain across a real workload. *(Principle: latency vs throughput are different; pipelining sacrifices a little latency for large throughput — the right trade when you run many operations.)*

---

**T10. Virtual memory means a single memory access can require *additional* memory accesses (walking the page table for translation). How is virtual memory not catastrophically slow?**

Because of the **TLB (Translation Lookaside Buffer)** — a small, fast **cache of recent virtual-to-physical translations** — plus, again, **locality**. Naively, every memory access would need a **page-table walk** (one or more extra memory accesses to translate the address before the actual access) — which *would* be catastrophic. But programs exhibit strong **locality** in their *page* accesses (they touch the same pages repeatedly), so the **TLB hits the vast majority of the time** (often >99%), supplying the translation **in ~1 cycle** with **no page-table access at all**. Only on a **TLB miss** (rare, thanks to locality) does the hardware/OS actually walk the page table — and that cost is amortized over the many subsequent hits to that page's translation. So virtual memory's translation overhead is **hidden by caching translations** — the **exact same locality-plus-caching trick** that makes the data memory hierarchy work, applied to address translation. (Modern CPUs further hide it with multi-level TLBs and hardware page-table walkers.) *(Principle: the same "cache it, rely on locality, hide the cost" pattern recurs — here the TLB caches translations so the page-table-walk cost is rarely paid.)*

---

**T11. A simple direct-mapped cache sometimes *outperforms* a fully-associative cache of the same capacity. How, when fully-associative has the lowest miss rate?**

Because **miss rate isn't the only thing that matters — hit time and complexity do too** (AMAT = **hit time** + miss rate × miss penalty). A **fully-associative** cache must **compare the tag against *every* line in parallel** (needing CAM-like hardware and complex LRU tracking), which makes it **slower to access (higher hit time), more power-hungry, and harder to clock fast**. A **direct-mapped** cache needs **only one comparison** (the block can be in exactly one place), so it has the **lowest hit time, simplest hardware, lowest power, and best clock-ability**. If a workload has **few conflict misses** (so associativity wouldn't help much anyway), the direct-mapped cache's **lower hit time wins** on AMAT, and its simplicity may enable a **higher clock** for the whole chip. Fully-associative reduces *conflict misses* but pays in *hit time/power/complexity* — a bad trade when conflicts are rare. This is exactly why **real caches are set-associative** (a middle ground): enough associativity to cut conflict misses, but not so much that hit time and power explode. *(Principle: AMAT balances hit time and miss rate; minimizing miss rate alone — full associativity — can lose on hit time/power/clock; the sweet spot is set-associative.)*

---

**T12. Why can't you simply release a patch that "fixes the bug" in speculative execution to eliminate Spectre once and for all?**

Because **Spectre is not a bug — it's a consequence of speculative execution working *as designed***, and speculation is **fundamental to modern performance**. The CPU correctly speculates past branches, and correctly **squashes** wrong-path instructions so they **never affect architectural state** (registers/memory). The leak is that **squashing doesn't undo *microarchitectural* side effects** — the speculatively-accessed data **left a trace in the cache**, observable via **timing**. To truly "fix" it you'd have to either **stop speculating** (which would **cripple performance** — speculation is essential to hiding branch and memory latency, Modules VI–VII) or **perfectly hide all microarchitectural side effects of speculation** (extremely hard, costly, and incomplete — the attack surface is the *entire* speculative machinery: caches, predictors, buffers). So mitigations are **partial and performance-costly** (restrict speculation in sensitive places, isolate page tables, flush predictors at boundaries) rather than a clean fix, and **new variants keep appearing** because the root cause — observable microarchitectural state from speculation — **can't be eliminated without eliminating speculation itself**. It's a **fundamental performance-vs-security tension**, not a patchable defect. *(Principle: abstractions leak with consequences; "squashed speculation is invisible" was false at the microarchitectural level, and the leak is structural — you can't patch away a core performance mechanism.)*

---

**T13. Amdahl's Law says that with just 5% serial code, maximum speedup is 20× *no matter how many processors*. So why does anyone build a 10,000-core supercomputer?**

Because **Amdahl assumes a *fixed problem size* (strong scaling), but supercomputers are used to solve *bigger problems* (weak scaling)** — and **Gustafson's Law** captures this. Amdahl asks "**how much faster** can I solve **this same problem**?" — and the answer is sharply capped by the serial fraction. But in practice, with 10,000 cores you don't run the *same small problem* — you run a **10,000× larger problem** (finer simulation grid, bigger model, more data). For many workloads, **as the problem grows, the parallel fraction grows while the serial part stays roughly fixed**, so the serial fraction becomes a **vanishing percentage** of a huge problem, and **useful speedup keeps scaling nearly linearly with cores** (Gustafson). Gustafson asks "**how much bigger** a problem can I solve in the **same time**?" — and the answer scales with processors. So weather/physics/AI-training supercomputers are worthwhile because they're in **Gustafson's weak-scaling regime** (solving ever-bigger problems), not Amdahl's strong-scaling regime (the same fixed problem). Both laws are correct — they **answer different questions**; which applies depends on whether your problem **grows with the machine**. *(Principle: Amdahl (fixed problem) vs Gustafson (growing problem) — massive parallelism pays off by scaling the problem, even though fixed-problem speedup is capped.)*

---

**T14. DRAM must be constantly refreshed and is slower than SRAM. So why is main memory built from DRAM instead of the faster SRAM?**

Because **density and cost dominate the main-memory decision**, and DRAM wins decisively there. **DRAM stores each bit in ~1 transistor + 1 capacitor**; **SRAM needs ~6 transistors** (a latch). So DRAM is **~4–6× denser and far cheaper per bit**, letting you build **many gigabytes** affordably — exactly what main memory needs (**capacity**). SRAM's speed advantage is real but comes with **low density, high cost, and high power**, making it suitable only for **small** memories (caches). The refresh requirement (capacitors leak, so DRAM must be periodically rewritten) is a manageable overhead, not a dealbreaker. The **memory hierarchy** is built precisely to exploit both: a **small amount of fast SRAM (cache)** to capture locality, backed by a **large amount of cheap dense DRAM (main memory)** for capacity — getting **most of SRAM's effective speed at most of DRAM's cost/capacity**. Using SRAM for all of main memory would be **prohibitively expensive, bulky, and power-hungry**; using DRAM for cache would be too slow. Each technology is placed **where its trade-off fits**. *(Principle: trade-offs and the hierarchy — DRAM for capacity/cost, SRAM for speed; the hierarchy combines them, and refresh is a worthwhile price for density.)*

---

**T15. A "64-bit" processor cannot actually address 2⁶⁴ bytes (16 exabytes) of memory. Why not — and what does "64-bit" really guarantee?**

Because **the full 64-bit address space is neither physically buildable nor fully implemented in hardware**. **(1) No such memory exists** — 2⁶⁴ bytes is **16 exabytes**, vastly more than any machine has or could have. **(2) Hardware doesn't wire up all 64 bits** — implementing address logic, page tables, and TLBs for a full 64-bit space would be **wasteful**, so real CPUs implement **fewer physical and virtual address bits** (e.g., commonly **48-bit canonical virtual addresses** historically, with extensions to 57 bits — far less than 64). The unused upper bits must follow a "canonical" rule, and physical addressing is smaller still. So "64-bit" does **not** mean "addresses 2⁶⁴ bytes." **What "64-bit" *does* guarantee:** the **register width and the width of addresses/integers the ISA operates on is 64 bits** — meaning **64-bit-wide registers and arithmetic** (handle 64-bit integers natively) and **64-bit-wide address *representation*** (pointers are 64 bits, so the *architectural* address space is huge and won't be exhausted like 32-bit's 4 GB limit). The practical win of 64-bit over 32-bit was **escaping the 4 GB (2³²) address-space ceiling** and enabling 64-bit-wide data — **not** literally addressing 16 EB. *(Principle: the ISA (architectural width) vs the implementation (actual address bits) — "64-bit" is about register/pointer width and escaping the 32-bit ceiling, not a literal 2⁶⁴ capacity.)*

---

**T16. Why does a load-use dependency stall the pipeline even *with* full forwarding, while an ALU-to-ALU (RAW) dependency does not?**

Because **forwarding can pass data sideways or backward in the pipeline, but not backward in *time*** — and the timing differs. For an **ALU result**, the value is ready at the **end of the EX stage**, and the dependent instruction needs its operand at the **start of *its* EX stage** — which is the **next cycle**. Forwarding (EX→EX) delivers it **just in time, no stall**. For a **load**, the value isn't ready until the **end of the MEM stage** (one stage *later* than EX). But the dependent instruction needs the operand at the **start of its EX**, which occurs in the **same cycle as the load's MEM** — the data **hasn't been read from memory yet**. Forwarding can't send the value **backward in time** to a cycle before it exists, so **one bubble (stall) is unavoidable**; after that stall, the loaded value can be forwarded (MEM→EX). The difference is purely **when each producer's result becomes available** relative to when the consumer needs it: ALU results are ready one stage earlier than load results, so the load-use case is "one cycle short." Compilers hide this by **scheduling an independent instruction into the load-delay slot**. *(Principle: forwarding eliminates stalls only when the result exists by the time it's needed; loads produce their value a stage later, creating an irreducible one-cycle gap.)*

---

**T17. How can an out-of-order processor execute instructions in a scrambled order yet *never* produce a wrong result or an imprecise exception?**

Because it **decouples execution order from commit order**: it **executes out of order** (for performance) but **commits (retires) in program order** (for correctness), using the **Reorder Buffer (ROB)** and **register renaming**. **Renaming** maps architectural registers to a large physical-register pool, eliminating **WAR/WAW false dependencies**, so the only ordering constraints left are **true (RAW) data dependencies** — and those are respected by waiting until operands are actually ready. Instructions then **execute whenever their operands are ready**, in any order, writing to **physical registers / ROB entries** — but these results are **speculative and invisible to architectural state**. The **ROB holds all in-flight instructions in program order**, and an instruction's results are **committed to architectural state only when it reaches the head of the ROB** (all older instructions already committed). So at any instant, the **architecturally-visible state reflects exactly the in-order prefix** of the program — which guarantees **precise exceptions** (on a fault, everything after the faulting instruction is simply squashed from the ROB before committing) and **correct results** (true dependencies were honored; false ones were renamed away; commit is in order). The processor thus **looks perfectly sequential to software** while running scrambled underneath. *(Principle: "execute OoO, commit in order" — the ROB + renaming reconcile performance (any ready order) with correctness (in-order architectural state); the master pattern of modern cores.)*

---

**T18. Larger cache lines exploit spatial locality better. So why not make cache lines enormous (e.g., 4 KB)?**

Because **oversized lines hurt more than they help**, via three effects: **(1) Wasted bandwidth and pollution** — a huge line fetches **lots of data on every miss**, much of which **isn't used** (if spatial locality doesn't extend that far), **wasting memory bandwidth** and **evicting useful data** to make room (cache pollution) — so the **miss penalty per line grows** and useful data gets displaced. **(2) Fewer lines → more conflict/capacity misses** — for a fixed cache size, bigger lines mean **fewer total lines**, so more distinct memory regions **compete for fewer slots**, raising **conflict and capacity misses** (you can hold fewer *distinct* things). **(3) Worse for non-sequential access and more false sharing** — programs that don't access data contiguously gain nothing from big lines but pay the cost; and in multicore, **larger lines increase false sharing** (Module VIII) — unrelated variables landing in the same big line ping-pong between cores. So there's an **optimal line size** (typically **64 bytes** in modern caches): big enough to exploit typical spatial locality and amortize miss overhead, but **small enough to avoid pollution, bandwidth waste, conflict misses, and false sharing**. Both too-small (no spatial benefit, high per-byte overhead) and too-large (the above) are worse. *(Principle: spatial locality is finite; line size is a balance — too large wastes bandwidth, pollutes, raises conflicts, and worsens false sharing.)*

---

**T19. Why does SPEC use the *geometric* mean to summarize benchmark scores, rather than the simpler arithmetic mean?**

Because SPEC reports each benchmark as a **ratio (speedup) relative to a reference machine**, and the **geometric mean is the only mean that gives a *consistent ranking regardless of which machine is chosen as the reference*.** With the **arithmetic mean of normalized ratios**, **changing the reference machine can change the relative ordering** of the machines being compared — an absurd, broken property for a fair benchmark (machine A could "beat" B with one baseline and "lose" with another). The **geometric mean** — the nth root of the product of the ratios — is **invariant under renormalization**: multiplying all ratios by any constant (i.e., switching reference) **scales the geometric mean by the same constant**, preserving the ranking. So it yields a **stable, reference-independent comparison**, which is exactly what a benchmark summary must do. The trade-off is that the geometric mean has **no direct physical-time interpretation** (unlike the arithmetic mean of raw times, which reflects total time) — so the rule is: **arithmetic mean for raw times, harmonic mean for rates, geometric mean for normalized ratios**. SPEC summarizes ratios, so geometric is correct. *(Principle: the right summary statistic depends on the quantity; ratios demand the geometric mean for reference-independence — a subtle but real correctness issue in performance reporting.)*

---

**T20. Intel's Pentium 4 had a much deeper pipeline and far higher clock speed than its rivals. Why did it *lose* to designs with shorter pipelines and lower clocks?**

Because **frequency is not performance** — the **iron law** (Time = IC × CPI × Clock Period) is a product, and the Pentium 4's deep pipeline **raised the clock but wrecked CPI and power**. **(1) CPI degraded:** a deeper pipeline means a **larger branch-misprediction penalty** (more stages to flush) and **longer stalls** spanning more cycles, so **CPI rose sharply** — and the workloads' branches and memory stalls meant the higher clock was eaten by more stall *cycles*. The product (IC × CPI × clock-period) didn't improve as much as the raw GHz suggested, and per-clock efficiency (IPC) was poor. **(2) Power exploded:** higher frequency raises dynamic power (P ∝ C·V²·f) and demanded higher voltage, so the chip ran **hot and power-hungry** — hitting the **power wall** and limiting how high the clock could actually go. **(3) The market measured GHz, not work done** — the design chased a **misleading single number (clock speed)** that doesn't equal performance. Rivals (and Intel's own later **Core** line, derived from the efficient Pentium-M/P6 lineage) used **shorter pipelines with better IPC and lower power**, and **won on actual execution time and efficiency**. Intel abandoned the deep-pipeline NetBurst strategy — a canonical lesson that **there's an optimal pipeline depth**, and **performance = frequency ÷ CPI** (roughly), so trading CPI and power for frequency past the optimum **loses**. *(Principle: the iron law and the power wall — clock is one factor; deep pipelines trade CPI and power for frequency, and beyond the optimum the trade is a net loss. GHz ≠ performance.)*

---

**T21. GPUs have thousands of cores and enormous throughput. Why don't we run *everything* on the GPU and get rid of the CPU?**

Because GPUs are **throughput-optimized for regular, massively-parallel, control-convergent workloads**, and are **terrible at the serial, latency-sensitive, branchy code** that CPUs excel at — and most programs need both. **(1) Serial/latency-sensitive code** — a GPU's individual core is **simple and slow** (no big OoO/caches per thread); a **single thread runs much slower on a GPU than on a CPU's fast OoO core**. Code that's inherently sequential (Amdahl's serial fraction — OS kernels, control logic, pointer-chasing) runs **poorly** on a GPU. **(2) Control divergence** — GPUs execute threads in **lockstep warps (SIMT)**; **branchy, data-dependent code** causes **warp divergence** that serializes execution, collapsing throughput toward scalar speed. **(3) Irregular memory access** — GPUs need **coalesced, regular memory access** to feed their bandwidth; **irregular/scattered access** (linked lists, graphs, sparse data) wastes bandwidth and exposes latency the GPU can't hide. **(4) Needs massive parallelism to perform** — too few threads can't hide latency, so low-parallelism tasks run badly. **(5) Orchestration/OS** — something must run the OS, schedule work, handle I/O, manage the GPU itself — inherently CPU-style jobs. So the right design is **heterogeneous**: **CPU for the serial, control-heavy, latency-sensitive, irregular parts; GPU for the regular, data-parallel, throughput-heavy bulk** — each doing what its design point favors (exactly why modern systems pair CPUs and GPUs). *(Principle: latency vs throughput specialization — GPUs win on convergent data-parallel throughput, CPUs on serial/irregular latency-sensitive work; heterogeneity uses each where it's best.)*

---

**T22. Hardware subtraction is performed using only an *adder* — there's no separate subtractor circuit. How?**

Because in **two's complement**, **subtraction is addition of the negative**, and negating is cheap: **A − B = A + (−B) = A + (~B + 1)** = A + (bitwise NOT of B) + 1. So to subtract, the hardware **inverts B's bits** (trivial — invert each bit, often via XOR gates) and **adds 1** by setting the adder's **carry-in to 1** — then the **same adder** that does addition computes the difference. No dedicated subtractor is needed: an **adder plus a row of inverters (and a carry-in)** does both add and subtract, selected by a single control signal (subtract = invert-B + carry-in-1). This is one of the great elegances of two's complement: because it's a **modular (mod 2ⁿ) representation**, the *same* binary addition hardware correctly handles signed and unsigned, addition and subtraction, with the only difference being how overflow is interpreted. It's *why* two's complement won over sign-magnitude and one's complement — it **unifies the arithmetic hardware**. *(Principle: representation enables hardware simplicity — two's complement makes subtraction = addition-of-negative = invert + carry-in, so one adder suffices; elegance of design from a good representation choice.)*

---

**T23. Why is the *call stack* used for subroutine return addresses, instead of a single dedicated return-address register or a fixed memory location?**

Because a single register or fixed location **cannot handle nesting or recursion** — and the **stack's LIFO discipline exactly matches the nesting structure of calls**. If the return address lived in **one register/location**, then when subroutine A calls B, B's call would **overwrite A's return address** — and when B returns, A's return address is **lost** (A can never return correctly). This breaks any **nested call** (A→B→C…) and makes **recursion** (a function calling itself) impossible. The **stack** solves it perfectly: each call **pushes** its return address (and saved registers, local variables — the stack frame), and each return **pops** it. Because calls and returns nest in **last-in-first-out** order (the most recently called function returns first), the stack's LIFO behavior **naturally tracks arbitrarily deep nesting and recursion** — each invocation gets its **own frame**, so concurrent/nested invocations don't clobber each other. This is what enables **reentrancy** (a function safely callable while already active) and **recursion**. (Hardware *does* often have a "link register" for the *innermost* return to save a memory access — but it must be **spilled to the stack** before a nested call, so the stack remains the general mechanism.) *(Principle: the stack's LIFO structure matches the nesting of subroutine calls, enabling recursion and reentrancy that a single register/location cannot.)*

---

**T24. Write-back caches generate far less memory traffic than write-through. So why does write-through still exist — why ever pay the extra traffic?**

Because **write-through buys simplicity, consistency, and reliability** that write-back sacrifices — worthwhile in some contexts despite the traffic. **Write-through** (write to cache *and* memory on every write) keeps **memory always up to date**, which gives: **(1) Simpler coherence** — memory is always current, so other agents (other caches, **DMA devices**, I/O) reading memory **never get stale data** (no need to find and flush a dirty cache line first — recall the DMA-coherence problem, Module V). **(2) Reliability/fault tolerance** — if a cache or core fails, **memory has the latest data** (no dirty data lost in a volatile cache); important for some reliable/embedded systems. **(3) Simplicity** — no **dirty bits**, no write-back logic, no complex eviction handling. **Write-back** (write to cache only; flush to memory on eviction) wins on **traffic and performance** (coalesces multiple writes to a line into one memory write), which is why **most general-purpose caches use write-back** — but it requires **dirty-bit tracking, write-back-on-eviction logic, and careful coherence/DMA handling** (memory can be stale). So the choice is a **trade-off**: write-through for **simplicity/consistency/reliability** (and historically some L1s, and contexts with frequent external memory access), write-back for **performance/low traffic** (most caches). Often combined with write buffers to mitigate write-through's traffic. *(Principle: trade-offs — write-back optimizes traffic/performance but adds complexity and coherence/staleness burden; write-through optimizes simplicity/consistency/reliability at a traffic cost.)*

---

**T25. Increasing associativity reduces conflict misses. So why aren't all caches fully associative (zero conflict misses)?**

Because **higher associativity costs hit time, power, and complexity**, and the returns diminish — so full associativity is rarely worth it. Each increase in associativity means **more tag comparisons in parallel** (a k-way cache compares k tags per access) and **more complex replacement logic** (true LRU across many ways is expensive). This **raises hit time** (slower access — bad for AMAT's hit-time term and possibly the chip's clock), **increases power** (more comparators active per access), and **adds area/complexity**. Meanwhile, the **miss-rate benefit of associativity diminishes** — going from direct-mapped to 2-way or 4-way removes *most* conflict misses, but **8-way → 16-way → fully-associative yields steadily less improvement** (most conflicts are already gone). So beyond a modest associativity (commonly **4–16 way**), you **pay rising hit-time/power/complexity costs for negligible miss-rate gains** — a bad trade. **Fully associative** (compare *all* lines) has the lowest conflict misses but the **highest hit time, power, and complexity**, viable only for **small structures** (e.g., TLBs, victim caches). So real caches are **set-associative** — the **sweet spot** balancing conflict-miss reduction against hit time/power. *(Principle: AMAT and diminishing returns — associativity trades hit time/power/complexity for fewer conflict misses, with diminishing benefit; the optimum is moderate set-associativity, not full.)*

---

**T26. Adding the "Exclusive" state to a coherence protocol (MSI → MESI) doesn't change correctness at all. So why does it improve performance?**

Because the **E state eliminates a wasteful bus transaction on an extremely common access pattern: read-then-write of private data.** In **MSI** (states Modified/Shared/Invalid), when a core **reads a block that no other cache has**, it must mark it **Shared** — because MSI **cannot distinguish "I'm the only one" from "others might also have it."** Then if the core **writes** that block (very common — e.g., `x = x + 1`, or updating a thread's own private data), it must **broadcast an invalidate** to (potentially nonexistent) other sharers before writing — a **bus transaction that's pure waste** when no other copies actually exist. **MESI adds the Exclusive state:** a read that the protocol detects **finds no other sharers** loads the block as **E (clean, sole copy)**. Now a subsequent **write can silently upgrade E → M with no bus traffic at all** (there's nothing to invalidate — the core already knows it's the only holder). Since **read-then-write of private/unshared data is ubiquitous**, eliminating that needless invalidate broadcast **significantly reduces coherence traffic**, improving performance and scalability — for the cost of **one extra state** and the logic to detect "no other sharers" on a read. Correctness is identical (MSI was already correct); E is **purely a performance optimization** of the common case. *(Principle: optimize the common case — read-then-write-private is so frequent that adding the E state to skip its needless invalidate is a big, cheap win; coherence traffic is the scaling enemy, so reducing it matters.)*

---

**T27. A CPU with a *lower* clock speed beats a CPU with a *higher* clock speed on the same program. How? (The "megahertz myth.")**

Because **clock speed is only one factor in the iron law** (Time = IC × CPI × Clock Period), and the lower-clocked CPU can win by being **better on the other two**, especially **CPI/IPC**. The lower-clocked chip may have: **(1) Higher IPC (lower CPI)** — a **wider, more efficient microarchitecture** (better superscalar width, branch prediction, larger/faster caches, more execution units) that **does more work per cycle**, so even at fewer cycles/second it completes the program in fewer *total cycles* × a slightly longer cycle. **(2) Better caches/memory** — fewer stalls (lower effective CPI) because it hides memory latency better. **(3) Better compiler/ISA fit (lower IC)** — fewer instructions for the same work. The classic real example is the **Pentium 4** (high GHz, poor IPC) **losing to lower-clocked but higher-IPC designs** (T20). The "**megahertz myth**" is exactly the error of equating clock speed with performance: a chip at 3 GHz with **IPC 4** ( = 12 billion instructions/sec of effective work) beats a chip at 4 GHz with **IPC 2** ( = 8 billion). **Performance ≈ IPC × frequency** (÷ instruction count), so a lower frequency with sufficiently higher IPC **wins**. Only **execution time on the actual workload** is a valid comparison — never clock speed alone. *(Principle: the iron law — performance is the product IC × CPI × clock; a higher IPC (lower CPI) can more than compensate for a lower clock; GHz alone is meaningless.)*

---

**T28. If out-of-order/speculative execution is so beneficial, why do many processors (efficiency cores, embedded, real-time, GPUs) deliberately use *simple in-order* execution instead?**

Because **OoO/speculation buys single-thread performance at a steep cost in power, area, complexity, predictability, and security** — and for many use cases those costs aren't worth it (or are actively harmful). **(1) Power and area** — OoO machinery (register renaming, reservation stations, ROB, large instruction windows, wakeup/select logic) consumes **substantial power and die area**, and much energy goes to **speculative/squashed work** that does nothing useful. For **efficiency cores** (where performance-per-watt is the goal — Module VIII Topic 76) and **battery-powered embedded** devices, a **simple in-order core is far more power-efficient** for the throughput it delivers. **(2) Determinism** — **hard-real-time systems** (automotive, medical, control) need **bounded, predictable worst-case timing** to meet deadlines; **speculation and OoO make timing unpredictable** (data-dependent stalls, mispredictions, rollbacks), so real-time designs **deliberately forgo them for analyzable, deterministic timing** (Module IX Topic 85). **(3) The GPU approach** — GPUs hide latency with **massive multithreading** instead of per-core OoO (switch to another warp on a stall), so each core can be **simple and in-order**, spending the transistor budget on **many cores** rather than complex per-core scheduling — better for throughput workloads (Module VIII Topic 74). **(4) Security** — speculation is the **root of Spectre-class vulnerabilities** (Module IX); simple in-order cores **don't speculate**, so they're immune to those attacks (a growing consideration). **(5) Cost/complexity** — OoO is hard to design and verify. So the choice of OoO vs in-order is a **trade-off matched to the goal**: **OoO for maximum single-thread performance** (performance cores, desktops, servers); **in-order for power efficiency (E-cores, embedded), determinism (real-time), throughput-via-many-simple-cores (GPUs), and simplicity/security**. It's not that OoO is universally better — it's better **for a specific objective (peak single-thread speed)** and worse for others. *(Principle: trade-offs and fitness-for-purpose — OoO trades power/area/predictability/security for single-thread speed; in-order wins when efficiency, determinism, throughput-per-area, or simplicity/security matter more.)*

---

> **How to use the Tricky Bank:** if you can **derive** these answers from principles (the through-lines of Topic 93) rather than recalling them, you have **genuine understanding** — the goal of the entire course. Each tricky question is an apparent paradox that **dissolves once you apply the right fundamental** (the iron law, AMAT, Amdahl, latency-vs-throughput, trade-offs, locality, "hide latency," where complexity lives). That dissolving-of-paradox-by-principle **is** what it means to understand computer architecture.

---

## Appendix F — 100 Most-Asked Questions (rapid revision)

> Concise Q→A for drilling. Deep versions are in Modules I–IX. Format: **Q.** *A.*

**Foundations & Data Representation (Module I)**
1. **Q.** Why binary, not decimal, in computers? *Two stable states (on/off) are easy and reliable to build with transistors; binary maximizes noise margin and simplicity.*
2. **Q.** Range of an n-bit two's-complement number? *−2ⁿ⁻¹ to 2ⁿ⁻¹ − 1.*
3. **Q.** How do you negate a two's-complement number? *Invert all bits and add 1.*
4. **Q.** Why is two's complement preferred over sign-magnitude? *Single zero, and the same adder does addition and subtraction (subtract = add the negative).*
5. **Q.** How is subtraction done with an adder? *A − B = A + (~B) + 1 (invert B, carry-in 1).*
6. **Q.** What does the IEEE 754 bias do? *Stores the exponent as a non-negative value (actual = stored − bias), allowing simple magnitude comparison; bias 127 (32-bit), 1023 (64-bit).*
7. **Q.** Why is 0.1 not exact in floating point? *0.1 has no finite binary representation (like 1/3 in decimal), so it's rounded.*
8. **Q.** What is overflow in two's complement? *Result exceeds the representable range; detected when carry-in ≠ carry-out of the sign bit.*
9. **Q.** Little-endian vs big-endian? *Byte ordering: little-endian stores the least-significant byte at the lowest address; big-endian the most-significant.*
10. **Q.** What is Moore's Law? *Transistor count per chip ~doubles every ~2 years (now dramatically slowed).*
11. **Q.** What is Dennard scaling and why does it matter? *Power density stayed constant as transistors shrank; its end (~2005) caused the power wall and the multicore pivot.*
12. **Q.** Why can't clock frequency keep rising? *The power wall — dynamic power ∝ C·V²·f, so higher frequency/voltage means unsustainable power and heat.*

**Digital Logic → Micro-operations (Module II)**
13. **Q.** Combinational vs sequential logic? *Combinational output depends only on current inputs; sequential also depends on stored state (memory/flip-flops).*
14. **Q.** What does a K-map do? *Minimizes Boolean expressions by grouping adjacent 1s.*
15. **Q.** Ripple-carry vs carry-lookahead adder? *Ripple-carry is simple but slow (carry propagates serially); carry-lookahead computes carries in parallel for speed.*
16. **Q.** What is a multiplexer? *A selector that routes one of several inputs to the output based on select lines.*
17. **Q.** Difference between a latch and a flip-flop? *A latch is level-triggered; a flip-flop is edge-triggered.*
18. **Q.** What does Booth's algorithm do? *Efficient signed multiplication by encoding runs of 1s, reducing add/subtract operations.*
19. **Q.** Restoring vs non-restoring division? *Both are sequential division algorithms; non-restoring avoids the restore step, using add/subtract based on the remainder's sign.*
20. **Q.** What is a register? *A small, fast storage element (group of flip-flops) holding a word inside the CPU.*
21. **Q.** What is RTL (register transfer language)? *Notation describing operations as transfers between registers (e.g., R1 ← R2 + R3).*
22. **Q.** What is a micro-operation? *An elementary hardware operation (a single register transfer/ALU step) that composes an instruction's execution.*

**Basic Computer Organization & Control (Module III)**
23. **Q.** What is the von Neumann architecture? *A stored-program computer with a shared memory for both instructions and data.*
24. **Q.** What is the von Neumann bottleneck? *The single path between CPU and memory limits throughput (instructions and data share it).*
25. **Q.** Stages of the instruction cycle? *Fetch, decode, execute (and write-back / handle interrupts).*
26. **Q.** Role of the PC and IR? *PC (program counter) holds the address of the next instruction; IR (instruction register) holds the current instruction.*
27. **Q.** Hardwired vs microprogrammed control? *Hardwired = fixed logic (fast, rigid); microprogrammed = control signals from a microcode ROM (flexible, slower).*
28. **Q.** Who introduced microprogramming? *Maurice Wilkes (1951).*
29. **Q.** Why microprogramming? *Easier to design/modify complex control and add instructions, at some speed cost.*
30. **Q.** What is the accumulator? *A register holding intermediate ALU results in simple/accumulator-based architectures.*

**Instruction Set Architecture (Module IV)**
31. **Q.** What is an ISA? *The hardware/software contract — the programmer-visible interface (instructions, registers, addressing modes, data types).*
32. **Q.** Name common addressing modes. *Immediate, register, direct, indirect, register-indirect, indexed, base+offset, PC-relative.*
33. **Q.** Load-store vs memory-operand architecture? *Load-store (RISC) only loads/stores access memory; memory-operand (CISC) lets ALU instructions access memory directly.*
34. **Q.** 0-, 1-, 2-, 3-address instructions? *Number of explicit operands; e.g., stack machines (0), accumulator (1), x86 (2), RISC (3).*
35. **Q.** Why does subroutine call use a stack? *To support nesting and recursion — each call pushes its return address/frame (LIFO).*
36. **Q.** What is an interrupt? *An asynchronous signal that diverts the CPU to a handler, enabling responsive I/O and event handling.*
37. **Q.** Interrupt vs trap/exception? *Interrupts are asynchronous (external); traps/exceptions are synchronous (caused by an instruction, e.g., fault, syscall).*
38. **Q.** What is a precise exception? *A guarantee that on a fault, architectural state reflects exactly the in-order prefix of executed instructions.*
39. **Q.** What enables precise exceptions in OoO CPUs? *The reorder buffer (in-order commit).*
40. **Q.** What is ISA ossification? *Backward-compatibility locks an ISA in, accumulating legacy even when better designs exist.*
41. **Q.** RISC vs CISC instruction length? *RISC fixed-length; CISC variable-length.*
42. **Q.** Why is the ISA a "contract"? *Software targets it and hardware implements it, so it must stay stable for binary compatibility across generations.*

**Input/Output Organization (Module V)**
43. **Q.** Programmed I/O vs interrupt-driven I/O? *Programmed I/O polls (CPU busy-waits); interrupt-driven lets the device signal when ready, freeing the CPU.*
44. **Q.** What is DMA? *Direct Memory Access — a controller transfers data between device and memory without per-word CPU involvement.*
45. **Q.** Why use DMA? *To offload bulk transfers from the CPU, freeing it for computation.*
46. **Q.** DMA transfer modes? *Burst (whole block), cycle-stealing (one word at a time, releasing the bus), transparent (only when CPU idle).*
47. **Q.** What is the DMA cache-coherence problem? *DMA writes to memory can leave stale data in caches (and vice versa), so caches must be updated/invalidated.*
48. **Q.** Memory-mapped vs isolated (port-mapped) I/O? *Memory-mapped uses the memory address space for devices (normal load/store); isolated uses separate I/O instructions/address space.*
49. **Q.** Parallel vs serial communication? *Parallel sends multiple bits at once (more wires, skew issues); serial sends one bit at a time (fewer wires, scales to high speed).*
50. **Q.** Why has serial largely replaced parallel for high speed? *Serial avoids skew/crosstalk at high frequencies and uses fewer pins (e.g., PCIe, USB, SATA).*
51. **Q.** What is a device driver's role? *Software that manages a device, translating OS requests into device-specific operations.*
52. **Q.** What is an interrupt vector? *A table mapping interrupt sources to their handler addresses.*

**Memory Systems (Module VI)**
53. **Q.** Why a memory hierarchy? *No single technology is fast, large, cheap, and low-power; the hierarchy combines small-fast and large-cheap tiers, exploiting locality.*
54. **Q.** Temporal vs spatial locality? *Temporal: recently-accessed data is reused soon; spatial: nearby data is accessed soon.*
55. **Q.** What is AMAT? *Average Memory Access Time = hit time + miss rate × miss penalty.*
56. **Q.** Direct-mapped vs set-associative vs fully-associative? *How many cache slots a block can occupy: 1, k, or all — trading hit time/complexity against conflict misses.*
57. **Q.** How is a cache address split? *Tag | index | block offset (offset = log₂ block size, index = log₂ #sets).*
58. **Q.** The "3 C's" of cache misses? *Compulsory (cold), capacity, conflict (+ coherence = 4th C in multicore).*
59. **Q.** Write-through vs write-back? *Write-through writes to cache and memory (simple, more traffic); write-back writes to cache only, flushing dirty lines later (less traffic).*
60. **Q.** Write-allocate vs no-write-allocate? *On a write miss, fetch the block into cache (write-allocate) or write straight to memory (no-write-allocate).*
61. **Q.** SRAM vs DRAM? *SRAM: fast, ~6T/bit, no refresh (cache); DRAM: dense/cheap, 1T+capacitor, needs refresh (main memory).*
62. **Q.** Why does DRAM need refresh? *Its storage capacitors leak charge, so bits must be periodically read and rewritten.*
63. **Q.** What is virtual memory? *An abstraction giving each process a large private address space mapped to physical memory plus disk.*
64. **Q.** Paging vs segmentation? *Paging divides memory into fixed-size pages (no external fragmentation); segmentation uses variable-size logical segments.*
65. **Q.** What is a TLB? *A cache of recent virtual-to-physical address translations, avoiding repeated page-table walks.*
66. **Q.** What is a page fault? *A trap when an accessed page isn't in physical memory; the OS loads it from disk.*
67. **Q.** What does the MMU do? *Performs virtual-to-physical address translation and access-protection checks.*
68. **Q.** What is CAM? *Content-addressable memory — searched by content rather than address (used in TLBs, fully-associative caches).*

**Pipelining & ILP (Module VII)**
69. **Q.** What does pipelining improve — latency or throughput? *Throughput (instructions completed per unit time); single-instruction latency is unchanged or slightly worse.*
70. **Q.** The 5 classic RISC pipeline stages? *IF, ID, EX, MEM, WB.*
71. **Q.** Three types of pipeline hazards? *Structural, data, control.*
72. **Q.** RAW, WAR, WAW — which is a "true" dependency? *RAW (read-after-write) is true; WAR and WAW are false/name dependencies (removable by renaming).*
73. **Q.** What is forwarding? *Routing a result directly to a dependent instruction before write-back, eliminating most RAW stalls.*
74. **Q.** Why does a load-use hazard still stall with forwarding? *Load data is ready only after MEM, one stage too late for the next instruction's EX — one unavoidable bubble.*
75. **Q.** What is a superscalar processor? *One that issues/executes more than one instruction per cycle (IPC > 1).*
76. **Q.** Out-of-order execution in one line? *Execute instructions when operands are ready; commit in order via the ROB for precise exceptions.*
77. **Q.** What does register renaming eliminate? *WAR and WAW false dependencies, by mapping architectural registers to a larger physical pool.*
78. **Q.** Scoreboarding vs Tomasulo? *Both enable OoO; Tomasulo adds register renaming (reservation stations + CDB), so it avoids WAR/WAW stalls that scoreboarding suffers.*
79. **Q.** Why is branch prediction critical? *Deep/wide pipelines must keep fetching; a misprediction flushes the pipeline (penalty ∝ depth), so accuracy hugely affects CPI.*
80. **Q.** What is the ILP wall? *Diminishing returns from single-thread parallelism, which (with the power wall) drove the shift to multicore.*

**Architectural Styles & Parallel Systems (Module VIII)**
81. **Q.** Core idea of RISC? *Simple, fixed-length, load-store instructions; move complexity to the compiler; make the common case fast.*
82. **Q.** What is "CISC ISA, RISC engine"? *Modern x86 decodes complex instructions into RISC-like µops run by an internal OoO RISC core.*
83. **Q.** ARM's main advantage over x86? *Performance-per-watt (clean RISC decode, low-power heritage), plus its IP-licensing ecosystem.*
84. **Q.** Flynn's four classes? *SISD, SIMD, MISD, MIMD (instruction × data streams).*
85. **Q.** SIMD vs MIMD? *SIMD: one instruction on many data (data parallelism); MIMD: many independent instruction+data streams (task parallelism).*
86. **Q.** How do GPUs hide memory latency? *Massive multithreading — switch to another ready warp when one stalls (not caches/OoO).*
87. **Q.** UMA vs NUMA? *UMA: equal memory latency for all processors (limited scaling); NUMA: local memory fast, remote slower (scales better).*
88. **Q.** Shared vs distributed memory? *Shared: one address space, implicit communication, needs coherence, harder to scale; distributed: private memory, explicit messages, scales massively.*
89. **Q.** What is cache coherence? *Ensuring all cores see a consistent value for each memory location despite private caches (snooping or directory).*
90. **Q.** What do MESI's states mean? *Modified (dirty, sole), Exclusive (clean, sole), Shared (clean, maybe others), Invalid.*
91. **Q.** State the iron law. *CPU Time = Instruction Count × CPI × Clock Period.*
92. **Q.** State Amdahl's Law and its limit. *Speedup = 1/((1−p)+p/N); max = 1/(1−p) as N→∞ (p = parallel fraction).*

**Modern Processors & Trends (Module IX)**
93. **Q.** What is a modern processor, structurally? *A heterogeneous SoC: P/E CPU cores + GPU + NPU + memory hierarchy + interconnect, often across chiplets.*
94. **Q.** Why heterogeneous (P/E) cores? *Amdahl — fast cores for the serial fraction, efficient cores for the parallel bulk; best performance-per-watt.*
95. **Q.** Why chiplets? *Better yield/cost (small dies), node mixing, scalability, design reuse — the post-Moore scaling lever (cost: inter-chiplet latency).*
96. **Q.** IDM vs fabless? *IDM designs and manufactures (Intel); fabless designs only, using a foundry like TSMC (AMD, Apple, NVIDIA).*
97. **Q.** Why did losing process leadership hurt Intel? *Its IDM advantage was being its own best fab; once TSMC led, fabless rivals (AMD) gained a process edge.*
98. **Q.** What makes RISC-V different? *It's open and royalty-free — anyone can implement it without a license; wins where lock-in is weak, cost matters, or sovereignty is a concern.*
99. **Q.** Why is HBM a strategic bottleneck for AI? *AI is memory-bandwidth-bound; HBM provides the bandwidth but is supplied by few vendors with long lead times and shortages.*
100. **Q.** What are Spectre/Meltdown? *Speculative-execution side-channel attacks — squashed speculation leaves cache traces leaking data; can't be fully patched without sacrificing speculation's performance.*

---

## Appendix G — 50 Viva (Oral Exam) Questions

> Probing, conceptual questions an examiner asks face-to-face. Answer aloud, concisely, showing the *why*.

1. Why do computers use binary rather than decimal? — *Two stable states are reliable and simple to build; best noise margin.*
2. Why is two's complement the standard for signed integers? — *One zero; the same adder does add and subtract.*
3. Explain overflow detection in two's-complement addition. — *Carry into the sign bit ≠ carry out of it.*
4. Why can't floating point represent 0.1 exactly? — *It's a non-terminating fraction in binary.*
5. What ended Dennard scaling and what did that cause? — *Leakage/voltage limits ~2005; the power wall and the multicore era.*
6. Hardwired vs microprogrammed control — when use each? — *Hardwired for speed/simplicity (RISC); microprogrammed for flexible, complex instruction sets (CISC).*
7. What problem does the stack solve for subroutines? — *Nesting and recursion via LIFO frames.*
8. Why are precise exceptions important? — *Restartable faults, debuggability, correct OS handling — require in-order architectural state.*
9. What is the difference between an interrupt and a trap? — *Interrupts are asynchronous/external; traps are synchronous/instruction-caused.*
10. Why use DMA instead of programmed I/O? — *To offload bulk transfers and free the CPU.*
11. Explain the DMA coherence problem. — *DMA can bypass caches, leaving stale cached data; caches must be invalidated/updated.*
12. Why has serial replaced parallel for high-speed links? — *Avoids skew/crosstalk; fewer pins; scales to higher clocks.*
13. Why does a memory hierarchy work at all? — *Locality — programs reuse recent and nearby data.*
14. Define AMAT and explain each term. — *Hit time + miss rate × miss penalty — the average cost of a memory access at a level.*
15. Why are real caches set-associative rather than fully associative? — *Set-associative balances conflict-miss reduction against hit time/power.*
16. Write-back vs write-through — trade-offs? — *Write-back: less traffic, needs dirty bits/coherence care; write-through: simpler/consistent, more traffic.*
17. Why does DRAM need refresh but SRAM doesn't? — *DRAM stores charge in leaky capacitors; SRAM latches hold state.*
18. Why is virtual memory not cripplingly slow despite translation? — *The TLB caches translations; locality makes it hit almost always.*
19. Paging vs segmentation? — *Paging: fixed-size pages, no external fragmentation; segmentation: variable logical segments.*
20. What does pipelining improve, and what doesn't it improve? — *Improves throughput; not single-instruction latency.*
21. Name the three hazard types and a fix for each. — *Structural (duplicate resources), data (forwarding/renaming), control (branch prediction).*
22. Which dependencies are "false," and how are they removed? — *WAR and WAW (name dependencies); removed by register renaming.*
23. Why does deep pipelining have an optimal depth? — *Register overhead and misprediction penalty grow with depth, eventually outweighing the higher clock.*
24. Distinguish ILP, DLP, and TLP. — *Instruction-, data-, and thread-level parallelism (pipelining/superscalar; SIMD/vectors/GPU; multicore).*
25. Scoreboarding vs Tomasulo — key difference? — *Tomasulo adds register renaming (no WAR/WAW stalls) and CDB forwarding.*
26. Why is "execute out of order, commit in order" the master pattern? — *Performance from any ready order; correctness/precise state from in-order commit (ROB).*
27. Why did VLIW fail for general-purpose code? — *The compiler lacks runtime info (cache misses, branches), so static scheduling stalls.*
28. RISC vs CISC — who won, and at what layer? — *RISC won the microarchitecture; CISC (x86) won the market via compatibility — "CISC ISA, RISC engine."*
29. Why is MIPS a poor performance metric? — *It rewards instruction count, not work done; not comparable across ISAs.*
30. State the iron law and what sets each term. — *Time = IC (ISA/compiler) × CPI (microarchitecture) × clock period (process/depth).*
31. Why is the geometric mean used for SPEC? — *It gives reference-independent (consistent) rankings for normalized ratios.*
32. Explain Flynn's taxonomy. — *SISD/SIMD/MISD/MIMD by instruction × data streams.*
33. How does a GPU differ fundamentally from a CPU? — *Throughput- vs latency-oriented; many simple cores + multithreading vs few complex OoO cores.*
34. What is warp divergence and why does it hurt? — *Threads in a warp taking different branches force serialized masked execution, wasting lanes.*
35. Shared vs distributed memory — the core trade-off? — *Programmability (shared) vs scalability (distributed).*
36. What two properties define cache coherence? — *Write propagation and write serialization.*
37. Snooping vs directory coherence — why directories scale better? — *Directories send targeted messages to sharers instead of broadcasting to all.*
38. Why does MESI include the Exclusive state? — *To avoid a needless invalidate on read-then-write of private data.*
39. What is false sharing? — *Unrelated variables in one cache line ping-pong between cores due to line-granularity coherence.*
40. State Amdahl's Law; what does it imply about single-thread speed? — *Speedup ≤ 1/(1−p); the serial fraction (on one core) caps speedup, so fast cores still matter.*
41. Reconcile Amdahl with huge supercomputers. — *Gustafson — they solve bigger problems (weak scaling), where the parallel fraction grows.*
42. What is the roofline model's main lesson? — *Most kernels are memory-bound; performance is set by bandwidth × arithmetic intensity, not peak FLOPS.*
43. Why are modern chips heterogeneous SoCs? — *The walls force parallelism + specialization + heterogeneity for performance-per-watt.*
44. Why did AMD's chiplet strategy beat Intel's monolithic approach? — *Better yield/cost/scalability plus access to TSMC's leading process.*
45. IDM vs fabless — strategic trade-off? — *Vertical control + fab risk/cost (IDM) vs design focus + foundry dependence (fabless).*
46. What is Apple Silicon's deepest advantage? — *Vertical integration — co-designing chip, OS, and frameworks; perf/watt; unified memory.*
47. Why does RISC-V's openness change ISA competition? — *It removes the owner/gatekeeper, enabling cost/sovereignty/customization-driven adoption where lock-in is weak.*
48. Why can't Spectre be patched away? — *Speculation is fundamental to performance; the microarchitectural leak is structural, not a bug.*
49. Why might energy become the binding constraint on computing? — *AI/data-center demand grows faster than efficiency gains; performance-per-watt and data-movement energy dominate.*
50. What makes architectural understanding durable amid rapid change? — *The physics, math, economics, and trade-offs are invariant; products change, principles don't.*

---

## Appendix H — 50 One-Liners (rapid-fire facts)

1. Two's-complement n-bit range: −2ⁿ⁻¹ … 2ⁿ⁻¹−1.
2. Negate in two's complement: invert + 1.
3. IEEE 754 bias: 127 (32-bit), 1023 (64-bit).
4. Power: P ∝ C·V²·f (the power-wall equation).
5. Iron law: Time = IC × CPI × Clock Period.
6. AMAT = hit time + miss rate × miss penalty.
7. Amdahl max speedup = 1/(1−p).
8. Gustafson: scaled speedup ≈ N − (1−p)(N−1).
9. Pipeline speedup → number of stages (k).
10. CPI = ideal CPI + stalls per instruction.
11. Branch CPI penalty = freq × mispredict rate × penalty.
12. Cache offset bits = log₂(block size).
13. Cache index bits = log₂(number of sets).
14. Number of sets = cache size / (block size × associativity).
15. 5 RISC pipeline stages: IF, ID, EX, MEM, WB.
16. Only RAW is a true dependency; WAR/WAW are false (name) dependencies.
17. Register renaming removes WAR/WAW hazards.
18. ROB enables in-order commit → precise exceptions.
19. Tomasulo = reservation stations + CDB + renaming.
20. Scoreboarding = OoO without renaming (stalls on WAR/WAW).
21. 2-bit branch predictor needs two misses to flip.
22. SRAM ≈ 6 transistors/bit, no refresh; DRAM = 1T + capacitor, needs refresh.
23. The "3 C's": compulsory, capacity, conflict (+ coherence = 4th).
24. Write-back needs a dirty bit; write-through keeps memory current.
25. TLB caches virtual→physical translations.
26. MMU does address translation + protection.
27. Flynn: SISD, SIMD, MISD, MIMD.
28. GPUs hide latency with multithreading, not caches/OoO.
29. GPU threads run in lockstep warps (SIMT).
30. UMA = uniform latency; NUMA = local fast, remote slow.
31. Shared memory needs coherence; distributed memory needs message passing.
32. MESI: Modified, Exclusive, Shared, Invalid.
33. Snooping broadcasts; directories target sharers.
34. Bisection bandwidth measures network scalability.
35. RISC = fixed-length, load-store, compiler-heavy; CISC = variable-length, microcoded.
36. Modern x86 = CISC ISA, RISC µop engine.
37. ARM wins on performance-per-watt; x86 on compatibility.
38. RISC-V is open and royalty-free.
39. DMA frees the CPU from bulk transfers.
40. DMA modes: burst, cycle-stealing, transparent.
41. Programmed I/O = polling (busy-wait); interrupt-driven = device signals.
42. Roofline: performance = min(peak compute, BW × arithmetic intensity).
43. MIPS is a misleading metric (rewards instruction count).
44. Geometric mean for ratios (SPEC); arithmetic for times; harmonic for rates.
45. Dennard scaling ended ~2005 → power wall → multicore.
46. Chiplets improve yield/cost; cost is inter-chiplet latency.
47. HBM = stacked DRAM on an interposer for high bandwidth.
48. Spectre/Meltdown exploit speculation's cache side effects.
49. "Hide latency, don't reduce it" — the soul of caches, OoO, vectors, GPUs.
50. Performance ≈ frequency × IPC ÷ instruction count — never judge by clock alone.

---

## Appendix I — Key Takeaways (the big ideas of the whole course)

If you forget everything else, keep these:

1. **Computer architecture is a few deep principles applied repeatedly at every scale** — not a list of facts. Master the principles (Topic 93's through-lines) and you can reason about anything, including the not-yet-invented.
2. **Trade-offs are universal — there is no free lunch.** Every design balances performance vs power vs area/cost vs flexibility vs security vs complexity vs determinism. The art is choosing the balance for the goal.
3. **The iron law governs performance:** Time = IC × CPI × Clock Period. Never judge a design by one factor (especially not clock speed — the megahertz myth).
4. **Hide latency, don't reduce it.** You usually can't make slow things fast, but you can overlap them with useful work (caches, OoO, prefetch, vectors, GPU multithreading) — which converts latency problems into bandwidth/communication demands.
5. **Locality is why caching works** — temporal and spatial reuse make a small fast tier serve most accesses, enabling the entire memory hierarchy (and the TLB).
6. **Every era hits a wall, forcing a pivot:** power → ILP → memory → communication → Moore's economics. Each wall *is* the reason the next architectural era looks as it does.
7. **Parallelism is powerful but bounded** — by dependencies (ILP), divergence (DLP), and above all **Amdahl's serial fraction plus communication overhead** (TLP). More hardware isn't always more speed.
8. **"Where does complexity live?"** — the movable hardware/compiler/software boundary, placed where the needed information is and where the cost is paid least. RISC, microcode, VLIW, and OoO are all answers to this one question.
9. **An ISA is a contract whose value is its ecosystem** — so technical merit doesn't automatically win; lock-in can beat it, and outcomes are decided market-by-market (x86 vs ARM vs RISC-V).
10. **Abstractions have costs and leak** — the ISA ossifies; virtual memory needs the TLB; and "squashed speculation is invisible" leaked into Spectre. Performance and security are in fundamental tension.
11. **The post-Moore levers are parallelism, heterogeneity, specialization, packaging (chiplets), and near/high-bandwidth memory** — and increasingly, **energy efficiency is the master constraint**.
12. **Understand, don't memorize.** The Tricky Bank's paradoxes dissolve the moment you apply a fundamental. Specifics (this year's chips) are weather; the principles are climate. **Master the climate, and you can forecast any weather.**

---

## End of Module X — and the End of the Course

You have reached the end. Across **ten modules and 94 topics**, this course built computer architecture from the ground up and back down to the present:

- **I–II — Foundations:** bits, number systems, two's complement, IEEE 754, Boolean logic, gates, adders, Booth's and division algorithms, micro-operations. *The atoms.*
- **III–IV — The basic computer and its language:** von Neumann, the instruction cycle, hardwired vs microprogrammed control, the ISA as contract, addressing, the stack, interrupts, and precise exceptions. *The machine and how we speak to it.*
- **V–VI — Moving and storing data:** programmed/interrupt/DMA I/O, buses and interfaces; the memory hierarchy, caches (mapping, replacement, write policies), SRAM/DRAM/ROM, virtual memory, the TLB and MMU. *Feeding the machine.*
- **VII–VIII — Going fast and going parallel:** pipelining, hazards, ILP, superscalar, out-of-order execution, branch prediction, scoreboarding, Tomasulo; then RISC/CISC/ARM/x86, Flynn's taxonomy, SIMD/vectors/GPUs, multicore, shared/distributed memory, coherence, MESI, interconnects, performance evaluation, and Amdahl's Law. *Overlapping and multiplying the work.*
- **IX — The present:** embedded and edge AI, the heterogeneous SoC, Intel/AMD/Apple/RISC-V as living case studies, the end-of-Moore trends (chiplets, HBM, AI accelerators), and the Spectre security reckoning. *Theory meets the real industry.*
- **X — Consolidation:** the through-lines, future directions, cheat sheets, formulas, mnemonics, the glossary, the Tricky Bank, and the question banks. *Tying it all together.*

The recurring threads — **"where does complexity live," "hide latency don't reduce it," the wall sequence, latency vs throughput, locality, make-the-common-case-fast, trade-offs everywhere, lock-in vs merit, and the iron law / Amdahl / roofline / AMAT** — appeared at every scale, from a single adder to a global AI data center. That recurrence is the point: **computer architecture is not a catalog of products (those are obsolete by graduation) but a way of seeing** — a framework of timeless physics, mathematics, economics, and engineering trade-offs that **explains every present design and will explain the ones not yet invented.**

If you can pick up **any** new chip, ISA, accelerator, or trend and ask — *Which wall does it answer? What latency is it hiding? Where does its complexity live? What does it trade? Which law bounds it? Is this about lock-in or merit?* — and **derive** the answer from principles rather than recalling a fact, then the course has done its job. **The products are the weather; the principles are the climate. Master the climate, and you can forecast any weather.**

> *"There is no royal road to geometry."* — attributed to **Euclid**, replying to King Ptolemy I (c. 300 BCE), who had asked for an easier path to learning mathematics. There is likewise no royal road to computer architecture — only the steady building of principles, module by module, until the whole edifice stands clear. You have walked that road. Now you can build on it.

**— End of the Computer Architecture course (Modules I–X, Topics 1–94). —**

---

## Navigation

| ◀ Previous | Up | Next ▶ |
|---|---|---|
| [Module IX — Modern Processors & Trends](module-9-modern-processors-and-trends.md) | [Index](00-index.md) | — *(course complete)* |
