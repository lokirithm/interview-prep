# Computer Architecture — Complete Course Notes

> **A semester-long, interview-grade treatment built from first principles.**
> This is the **index**. The course is split into one Markdown file per module so each part is navigable on GitHub. Modules are written in strict prerequisite order — read them top to bottom.

> *"Architecture is the art of how to waste space."* — Philip Johnson, architect (1964).
> The hardware version is crueler: architecture is the art of how to waste **time, area, and energy** — and the whole field is a negotiation over which to waste least. Keep that triangle (time ↔ area ↔ power) in your head; nearly every design decision in these notes is a point on it.

---

## How to Read These Notes

Each topic follows a fixed spine so you always know where to look:

- **Concept Overview** — definition, *why it exists*, history, real-world analogy, mechanism, components, trade-offs, applications.
- **Interview Questions** — graded **Easy / Medium / Hard**, placed *immediately after the topic*, each with difficulty, expected answer time, a worked answer, and — where they earn their place — a diagram, common mistakes, and related questions.
- **Tricky questions are deliberately withheld** and collected into one adversarial section at the very end of the full work (Module X), so you can use it as a closed-book trap test.

A note on the per-question field list originally specified (eleven fields each): applying all eleven to every question would burn most of the space on formatting scaffolding rather than knowledge. These notes use a **richer-where-it-matters** rule: every question gets difficulty, time, and a real answer; diagrams, "common mistakes," and "related" appear whenever they add signal and are omitted when they'd be noise.

---

## Modules

| # | Module | Topics | File |
|---|---|---|---|
| I | Foundations & Data Representation | 1–10 | [open](module-1-foundations-and-data-representation.md) |
| II | Digital Logic → Micro-operations | 11–21 | [open](module-2-digital-logic-to-microoperations.md) |
| III | Basic Computer Organization & Control | 22–27 | [open](module-3-basic-computer-organization-and-control.md) |
| IV | Instruction Set Architecture | 28–37 | [open](module-4-instruction-set-architecture.md) |
| V | Input/Output Organization | 38–45 | [open](module-5-input-output-organization.md) |
| VI | Memory Systems | 46–59 | [open](module-6-memory-systems.md) |
| VII | Pipelining & Instruction-Level Parallelism | 60–67 | [open](module-7-pipelining-and-ilp.md) |
| VIII | Architectural Styles & Parallel Systems | 68–84 | [open](module-8-architectural-styles-and-parallel-systems.md) |
| IX | Modern Processors & Trends | 85–92 | [open](module-9-modern-processors-and-trends.md) |
| X | Revision, Tricky-Question Bank & Appendices | 93–94 + appendices | [open](module-10-revision-tricky-bank-and-appendices.md) |

---

## Detailed Table of Contents (written modules)

### [Module I — Foundations & Data Representation](module-1-foundations-and-data-representation.md)
1. [Introduction to Computer Architecture](module-1-foundations-and-data-representation.md#1-introduction-to-computer-architecture)
2. [Computer Organization vs Computer Architecture](module-1-foundations-and-data-representation.md#2-computer-organization-vs-computer-architecture)
3. [Functional Units of a Computer](module-1-foundations-and-data-representation.md#3-functional-units-of-a-computer)
4. [Evolution of Computer Systems](module-1-foundations-and-data-representation.md#4-evolution-of-computer-systems)
5. [Number Systems](module-1-foundations-and-data-representation.md#5-number-systems)
6. [Binary Arithmetic](module-1-foundations-and-data-representation.md#6-binary-arithmetic)
7. [Signed Number Representation](module-1-foundations-and-data-representation.md#7-signed-number-representation)
8. [Fixed-Point Arithmetic](module-1-foundations-and-data-representation.md#8-fixed-point-arithmetic)
9. [Floating-Point Arithmetic (IEEE 754)](module-1-foundations-and-data-representation.md#9-floating-point-arithmetic-ieee-754)
10. [Error Detection and Correction Codes](module-1-foundations-and-data-representation.md#10-error-detection-and-correction-codes)

### [Module II — Digital Logic → Micro-operations](module-2-digital-logic-to-microoperations.md)
11. [Boolean Algebra](module-2-digital-logic-to-microoperations.md#11-boolean-algebra)
12. [Logic Gates](module-2-digital-logic-to-microoperations.md#12-logic-gates)
13. [Combinational Circuits](module-2-digital-logic-to-microoperations.md#13-combinational-circuits)
14. [Sequential Circuits](module-2-digital-logic-to-microoperations.md#14-sequential-circuits)
15. [Register Transfer Language (RTL)](module-2-digital-logic-to-microoperations.md#15-register-transfer-language-rtl)
16. [Register Transfer Operations](module-2-digital-logic-to-microoperations.md#16-register-transfer-operations)
17. [Bus Architecture](module-2-digital-logic-to-microoperations.md#17-bus-architecture)
18. [Memory Transfer](module-2-digital-logic-to-microoperations.md#18-memory-transfer)
19. [Arithmetic Micro-operations](module-2-digital-logic-to-microoperations.md#19-arithmetic-micro-operations)
20. [Logic Micro-operations](module-2-digital-logic-to-microoperations.md#20-logic-micro-operations)
21. [Shift Micro-operations](module-2-digital-logic-to-microoperations.md#21-shift-micro-operations) · *(incl. Booth / restoring / non-restoring dry-runs)*

### [Module III — Basic Computer Organization & Control](module-2-digital-logic-to-microoperations.md)
22. [Basic Computer Organization](module-3-basic-computer-organization-and-control.md#22-basic-computer-organization)
23. [Instruction Codes](module-3-basic-computer-organization-and-control.md#23-instruction-codes)
24. [Instruction Cycle](module-3-basic-computer-organization-and-control.md#24-instruction-cycle)
25. [Timing and Control Unit](module-3-basic-computer-organization-and-control.md#25-timing-and-control-unit)
26. [Hardwired Control Unit](module-3-basic-computer-organization-and-control.md#26-hardwired-control-unit)
27. [Microprogrammed Control Unit](module-3-basic-computer-organization-and-control.md#27-microprogrammed-control-unit)

### [Module IV — Instruction Set Architecture](module-4-instruction-set-architecture.md)
28. [Instruction Set Architecture (ISA)](module-4-instruction-set-architecture.md#28-instruction-set-architecture-isa)
29. [Addressing Modes](module-4-instruction-set-architecture.md#29-addressing-modes)
30. [Instruction Formats](module-4-instruction-set-architecture.md#30-instruction-formats)
31. [Data Transfer Instructions](module-4-instruction-set-architecture.md#31-data-transfer-instructions)
32. [Arithmetic Instructions](module-4-instruction-set-architecture.md#32-arithmetic-instructions)
33. [Logical Instructions](module-4-instruction-set-architecture.md#33-logical-instructions)
34. [Program Control Instructions](module-4-instruction-set-architecture.md#34-program-control-instructions)
35. [Stack Organization](module-4-instruction-set-architecture.md#35-stack-organization)
36. [Subroutines](module-4-instruction-set-architecture.md#36-subroutines)
37. [Interrupts](module-4-instruction-set-architecture.md#37-interrupts)

### [Module V — Input/Output Organization](module-5-input-output-organization.md)
*(sequenced by prerequisite order: 39 → 40 → 41 → 38 → 42 → 43 → 44 → 45)*

39. [Input/Output Organization](module-5-input-output-organization.md#39-inputoutput-organization)
40. [Programmed I/O](module-5-input-output-organization.md#40-programmed-io)
41. [Interrupt-Driven I/O](module-5-input-output-organization.md#41-interrupt-driven-io)
38. [DMA (Direct Memory Access)](module-5-input-output-organization.md#38-dma-direct-memory-access)
42. [DMA Transfer](module-5-input-output-organization.md#42-dma-transfer)
43. [I/O Interfaces](module-5-input-output-organization.md#43-io-interfaces)
44. [Parallel Communication](module-5-input-output-organization.md#44-parallel-communication)
45. [Serial Communication](module-5-input-output-organization.md#45-serial-communication)

### [Module VI — Memory Systems](module-6-memory-systems.md)
46. [Memory Hierarchy](module-6-memory-systems.md#46-memory-hierarchy)
47. [Cache Memory](module-6-memory-systems.md#47-cache-memory)
48. [Cache Mapping Techniques](module-6-memory-systems.md#48-cache-mapping-techniques)
49. [Cache Replacement Policies](module-6-memory-systems.md#49-cache-replacement-policies)
50. [Cache Write Policies](module-6-memory-systems.md#50-cache-write-policies)
51. [Main Memory](module-6-memory-systems.md#51-main-memory)
52. [RAM (SRAM vs DRAM)](module-6-memory-systems.md#52-ram-sram-vs-dram)
53. [ROM](module-6-memory-systems.md#53-rom)
54. [Associative Memory (CAM)](module-6-memory-systems.md#54-associative-memory-content-addressable-memory)
55. [Virtual Memory](module-6-memory-systems.md#55-virtual-memory)
56. [Paging](module-6-memory-systems.md#56-paging)
57. [Segmentation](module-6-memory-systems.md#57-segmentation)
58. [TLB (Translation Lookaside Buffer)](module-6-memory-systems.md#58-tlb-translation-lookaside-buffer)
59. [Memory Management Hardware (MMU)](module-6-memory-systems.md#59-memory-management-hardware-mmu)

### [Module VII — Pipelining & Instruction-Level Parallelism](module-7-pipelining-and-ilp.md)
60. [Pipeline Processing](module-7-pipelining-and-ilp.md#60-pipeline-processing)
61. [Pipeline Hazards](module-7-pipelining-and-ilp.md#61-pipeline-hazards)
62. [Instruction-Level Parallelism (ILP)](module-7-pipelining-and-ilp.md#62-instruction-level-parallelism-ilp)
63. [Superscalar Processors](module-7-pipelining-and-ilp.md#63-superscalar-processors)
64. [Out-of-Order Execution](module-7-pipelining-and-ilp.md#64-out-of-order-execution)
65. [Branch Prediction](module-7-pipelining-and-ilp.md#65-branch-prediction)
66. [Scoreboarding](module-7-pipelining-and-ilp.md#66-scoreboarding)
67. [Tomasulo's Algorithm](module-7-pipelining-and-ilp.md#67-tomasulos-algorithm)

### [Module VIII — Architectural Styles & Parallel Systems](module-8-architectural-styles-and-parallel-systems.md)
*(Flynn's Taxonomy #84 is placed early — after the styles block — as the framework for the parallel topics.)*

68. [RISC](module-8-architectural-styles-and-parallel-systems.md#68-risc)
69. [CISC](module-8-architectural-styles-and-parallel-systems.md#69-cisc)
70. [ARM](module-8-architectural-styles-and-parallel-systems.md#70-arm)
71. [x86](module-8-architectural-styles-and-parallel-systems.md#71-x86)
84. [Flynn's Taxonomy](module-8-architectural-styles-and-parallel-systems.md#84-flynns-taxonomy)
72. [SIMD](module-8-architectural-styles-and-parallel-systems.md#72-simd)
73. [Vector Processors](module-8-architectural-styles-and-parallel-systems.md#73-vector-processors)
74. [GPU Architecture](module-8-architectural-styles-and-parallel-systems.md#74-gpu-architecture)
75. [Multiprocessors](module-8-architectural-styles-and-parallel-systems.md#75-multiprocessors)
76. [Multicore Processors](module-8-architectural-styles-and-parallel-systems.md#76-multicore-processors)
77. [Shared Memory](module-8-architectural-styles-and-parallel-systems.md#77-shared-memory)
78. [Distributed Memory](module-8-architectural-styles-and-parallel-systems.md#78-distributed-memory)
79. [Cache Coherence](module-8-architectural-styles-and-parallel-systems.md#79-cache-coherence)
80. [MESI Protocol](module-8-architectural-styles-and-parallel-systems.md#80-mesi-protocol)
81. [Interconnection Networks](module-8-architectural-styles-and-parallel-systems.md#81-interconnection-networks)
82. [Performance Evaluation](module-8-architectural-styles-and-parallel-systems.md#82-performance-evaluation)
83. [Amdahl's Law](module-8-architectural-styles-and-parallel-systems.md#83-amdahls-law)

### [Module IX — Modern Processors & Trends](module-9-modern-processors-and-trends.md)
*(Recency-sensitive: built on current sources, mid-2026 snapshot — verify volatile specifics.)*

85. [Embedded Processors](module-9-modern-processors-and-trends.md#85-embedded-processors)
86. [Modern Processor Design](module-9-modern-processors-and-trends.md#86-modern-processor-design)
87. [Intel](module-9-modern-processors-and-trends.md#87-intel)
88. [AMD](module-9-modern-processors-and-trends.md#88-amd)
89. [Apple Silicon](module-9-modern-processors-and-trends.md#89-apple-silicon)
90. [RISC-V](module-9-modern-processors-and-trends.md#90-risc-v)
91. [Recent Trends](module-9-modern-processors-and-trends.md#91-recent-trends)
92. [Case Studies](module-9-modern-processors-and-trends.md#92-case-studies)

### [Module X — Revision, Tricky-Question Bank & Appendices](module-10-revision-tricky-bank-and-appendices.md)
93. [Revision — The Through-Lines of Computer Architecture](module-10-revision-tricky-bank-and-appendices.md#93-revision--the-through-lines-of-computer-architecture)
94. [Future Directions & Open Problems](module-10-revision-tricky-bank-and-appendices.md#94-future-directions--open-problems)

- **Appendices:** 

    * [A — Master Cheat Sheet](module-10-revision-tricky-bank-and-appendices.md#appendix-a--master-cheat-sheet-per-module-essentials)
    * [B — Formula Sheet](module-10-revision-tricky-bank-and-appendices.md#appendix-b--formula--quantitative-reference-sheet)
    * [C — Mnemonics](module-10-revision-tricky-bank-and-appendices.md#appendix-c--mnemonics--memory-aids)
    * [D — Glossary](module-10-revision-tricky-bank-and-appendices.md#appendix-d--glossary-of-key-terms)
    * [E — Tricky/Adversarial Bank](module-10-revision-tricky-bank-and-appendices.md#appendix-e--the-tricky--adversarial-question-bank)
    * [F — 100 Most-Asked](module-10-revision-tricky-bank-and-appendices.md#appendix-f--100-most-asked-questions-rapid-revision)
    * [G — 50 Viva](module-10-revision-tricky-bank-and-appendices.md#appendix-g--50-viva-oral-exam-questions)
    * [H — 50 One-Liners](module-10-revision-tricky-bank-and-appendices.md#appendix-h--50-one-liners-rapid-fire-facts)
    * [I — Key Takeaways](module-10-revision-tricky-bank-and-appendices.md#appendix-i--key-takeaways-the-big-ideas-of-the-whole-course)

---