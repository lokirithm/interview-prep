> **[◀ Index](00-index.md)** · Module **IV of X** · **Prev:** [Module III](module-3-basic-computer-organization-and-control.md) · **Next:** [Module V](module-5-input-output-organization.md)

---

# MODULE IV — INSTRUCTION SET ARCHITECTURE

> **Where we are.** Module III built a *complete* computer (Mano's basic machine) with one accumulator, one bus, and 25 hardwired/microcoded instructions. That machine works — but its accumulator funnel and its single subroutine slot (BSA, which can't recurse) are exactly the limitations real ISAs were designed to escape. Module IV is where we design the **contract a thousand future chips must honor**: the data types, registers, addressing modes, instruction formats, operation classes, and the stack/subroutine/interrupt machinery that turn a toy into a programmable platform. Everything here is *architecture* in the Blaauw–Brooks sense (Module I) — the part that stays the same while implementations (Modules VI–IX) churn beneath it.

---

## 28. Instruction Set Architecture (ISA)

### Concept Overview

#### Definition

The **Instruction Set Architecture (ISA)** is the **complete, programmer-visible specification of a processor** — the precise contract between software and hardware. It defines *what* a program can express and *how* it is encoded, while saying nothing about *how fast* or *with what circuits* (that's microarchitecture, Module I). If you can write a correct program knowing only document X, then X is the ISA.

#### The components of an ISA (the full checklist)

An ISA is not just "the list of instructions." It specifies all of:

| Component | What it fixes | Example choices |
|---|---|---|
| **Data types** | sizes/formats the HW understands | 8/16/32/64-bit ints, IEEE 754 floats, SIMD vectors |
| **Registers** | count, width, roles | 16×64-bit GPR (x86-64); 31× (ARMv8); 32× (RISC-V) |
| **Memory model** | addressability, alignment, **endianness**, ordering | byte-addressable, little-endian, weak/strong ordering |
| **Addressing modes** | how operands are located | immediate, register, base+offset, PC-relative (Topic 29) |
| **Instruction set** | the operations | data-transfer, arithmetic, logical, control (Topics 31–34) |
| **Instruction formats** | bit-level encoding | fixed 32-bit (RISC) vs variable 1–15 byte (x86) (Topic 30) |
| **Execution/exception model** | interrupts, traps, privilege | vectored interrupts, user/supervisor modes (Topic 37) |
| **I/O model** | how devices are reached | memory-mapped vs port-mapped (Module V) |

#### Classification by where operands live (the great taxonomy)

This is *the* organizing axis of ISA history — it answers "for `A = B + C`, where do B, C, and A reside?":

| Class | Operands of an ALU op | `A = B + C` needs | Code density | Example |
|---|---|---|---|---|
| **Stack** | implicit (top of stack) | push B; push C; add; pop A | highest (0-address) | JVM bytecode, x87 FP, old HP calculators |
| **Accumulator** | one implicit (AC) + memory | load B; add C; store A | high (1-address) | Mano basic computer, early micros |
| **Register-memory** | register + memory | one op may touch memory | medium | **x86** (CISC) |
| **Register-register (load-store)** | registers only; memory only via load/store | load B; load C; add; store A | lower but **regular** | **ARM, RISC-V, MIPS** (RISC) |

> The arc of history runs **stack → accumulator → register-memory → load-store**, driven by one force: **expose more independent working state so compilers and out-of-order hardware can find parallelism** (the lesson from Topic 22's accumulator bottleneck). Modern general-purpose ISAs are **load-store with many registers**; stack ISAs survive in **virtual machines** (JVM, .NET CLR, WebAssembly) where code density and trivial portability matter more than raw speed.

#### Endianness — the byte-order schism

When a multi-byte value sits in byte-addressable memory, which byte goes at the lowest address?

```
0x12345678 stored at address 1000:

Little-endian (x86, ARM default, RISC-V):     Big-endian ("network order", SPARC, old PPC):
  1000: 78   (least-significant byte first)      1000: 12   (most-significant byte first)
  1001: 56                                        1001: 34
  1002: 34                                        1002: 56
  1003: 12                                        1003: 78
```

- **Little-endian:** the "backwards"-looking order, but arithmetic-friendly (the byte at the base address is always the LSB, simplifying multi-precision and casting a 32-bit to 8-bit). Dominant today (x86, most ARM).
- **Big-endian:** human-readable in a hex dump, and the historical **"network byte order"** (TCP/IP). Mostly legacy now.
- **Why it matters:** sending raw binary between machines of different endianness corrupts data unless byte-swapped — a real bug in networking, file formats, and embedded systems. The name itself is a Jonathan Swift joke: in *Gulliver's Travels* (1726), Lilliput went to war over which end of a boiled egg to crack — Danny Cohen borrowed it in his 1980 paper "On Holy Wars and a Plea for Peace," precisely to mock how arbitrary the choice is.

#### ISA design principles (what makes a *good* contract)

- **Regularity / orthogonality:** any operation works with any addressing mode and any register (fewer special cases → simpler compilers and decoders). RISC pursues this; x86 violates it constantly (legacy special-purpose registers).
- **Completeness:** enough operations to express any computation efficiently.
- **Code density vs decode simplicity:** the perennial tension (Topic 23/30) — variable-length CISC packs tightly but decodes painfully; fixed-length RISC decodes trivially but spends more bytes.
- **Compatibility:** once shipped, an ISA is nearly immortal (x86's 1978 baggage; Module I's "ISA ossification").

#### Real-world analogy

An ISA is the **published rulebook of a board game**. It states the pieces (data types), the board (memory/registers), the legal moves (instructions), and how moves are written down (encoding). Two manufacturers can produce wildly different physical sets (microarchitectures) — luxury wooden or cheap plastic — but both must obey the same rulebook so any player's strategy (program) works on either set.

#### Trade-offs / applications

The ISA is the **most consequential and most permanent decision** in computing: it determines the entire software ecosystem that can run, constrains every future implementation, and is almost impossible to change once adopted. Today's landscape: **x86-64** (PC/server incumbent, CISC, huge legacy), **ARMv8/v9** (mobile-to-server, RISC, licensable), and **RISC-V** (open, royalty-free, modular RISC — the rising challenger). The ISA wars are really **ecosystem wars**.

---

### Interview Questions — Topic 28

#### EASY

##### Q28.1 — Define ISA and name three things it specifies.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** The ISA is the programmer-visible hardware/software contract. It specifies (any three of): data types, registers (count/width/roles), addressing modes, the instruction set, instruction encoding/formats, the memory model (endianness/alignment), and the exception/I/O model. It does **not** specify implementation (clock, caches, pipeline).

##### Q28.2 — Little-endian vs big-endian for `0x12345678` at address 1000?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **Little-endian:** byte 78 at 1000, then 56, 34, 12 (LSB first). **Big-endian:** 12 at 1000, then 34, 56, 78 (MSB first). x86/most ARM are little-endian; network byte order is big-endian.

#### MEDIUM

##### Q28.3 — Classify ISAs by operand location and place x86 and ARM/RISC-V.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** **Stack** (operands implicit on TOS — JVM), **accumulator** (one implicit register — old micros), **register-memory** (ALU ops can name memory — **x86**, CISC), and **register-register / load-store** (ALU ops touch only registers; memory only via load/store — **ARM, RISC-V, MIPS**, RISC). The trend is toward load-store with many GPRs to expose parallelism and simplify pipelining.

#### HARD

##### Q28.4 — Why have stack ISAs survived in virtual machines (JVM, WebAssembly) even though physical CPUs abandoned them?
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** The qualities that make stack ISAs *bad for hardware* are exactly what makes them *good for VMs*. (1) **Code density & simplicity:** zero-address instructions (operands implicit on the stack) are tiny and trivially encoded — ideal for **compact, portable bytecode** shipped over networks or embedded in files. (2) **No register-allocation in the producer:** a compiler targeting a stack VM needn't do register allocation (the hardest part of code-gen) — it just emits a postfix evaluation, so **front-end compilers are simpler** and the bytecode is **machine-independent** (no commitment to a register count). (3) **Easy verification:** a stack discipline is easy to type-check/verify for safety (the JVM verifier, Wasm's validation). The downside — stack ISAs serialize operations through the top of stack, hiding parallelism — **doesn't matter** because the VM's **JIT compiler re-translates bytecode into the host's register-rich machine code at runtime**, recovering all the register/parallelism benefits on the actual hardware. So the stack form is a **portable, dense, verifiable intermediate representation**, and the JIT bridges to the load-store reality of the CPU. It's a clean separation: stack for *distribution*, registers for *execution*. WebAssembly explicitly chose a stack machine for these reasons (compactness, fast validation, simple producers) while expecting engines to compile it to native register code.
- **Common mistake:** Thinking stack ISAs are "obsolete." They lost the *hardware* battle but won the *portable-bytecode* niche decisively.
- **Related:** Instruction formats / 0-address machines (Topic 30), stack organization (Topic 35), JIT compilation, RISC load-store (Module VIII).

##### Further Reading — Topic 28
- Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*, Ch. 1 & App. A (ISA principles, classification).
- Cohen, "On Holy Wars and a Plea for Peace" (1980) — the endianness essay.
- RISC-V Unprivileged ISA Spec; Intel SDM Vol. 1; ARM Architecture Reference Manual.

---

## 29. Addressing Modes

### Concept Overview

#### Definition and motivation

An **addressing mode** is the rule by which an instruction's operand field is interpreted to produce the **effective address (EA)** — or the operand itself. Topic 23 gave us only two (direct/indirect); real ISAs offer a spectrum because different program patterns (constants, pointers, arrays, structs, stacks, position-independent code) want different access rules, and the *right* mode makes the code shorter and faster.

> The motivation is **expressiveness and density**: with rich addressing modes, common patterns (`array[i]`, `struct.field`, `*ptr++`, a PC-relative branch) become *single instructions* instead of multi-instruction address arithmetic. The cost is decode complexity and longer/variable instructions — the CISC trade-off again.

#### The full taxonomy (with EA computation)

| Mode | Operand / EA | Use case | Example (Intel-ish) |
|---|---|---|---|
| **Implied / Implicit** | operand fixed by the opcode | flag ops, AC ops | `CLC` (clear carry), `INC AC` |
| **Immediate** | operand *is* in the instruction | constants | `MOV AX, #5` |
| **Register** | operand in a register | fastest; locals | `MOV AX, BX` |
| **Register Indirect** | EA = (register) | pointers | `MOV AX, [BX]` |
| **Direct / Absolute** | EA = address in instruction | global/static var | `MOV AX, [1000]` |
| **Indirect (memory)** | EA = M[address in instr] | pointer to pointer | `MOV AX, [[1000]]` |
| **Displacement / Base+Offset** | EA = (register) + constant | struct fields, locals on frame | `MOV AX, [BX+8]` |
| **Indexed** | EA = (base) + (index) | array element | `MOV AX, [BX+SI]` |
| **Scaled Index** | EA = base + index×scale (+disp) | `array[i]` with element size | `MOV AX, [BX+SI*4+8]` |
| **PC-Relative** | EA = PC + signed offset | branches, **position-independent code** | `JMP label` |
| **Autoincrement** | EA = (reg); then reg += size | stack pop, stream read | `MOV AX, (R)+` (PDP-11) |
| **Autodecrement** | reg −= size; then EA = (reg) | stack push | `MOV −(R), AX` |

#### Worked effective-address examples

Assume `BX = 0x2000`, `SI = 0x0004`, element size 4, and memory word at `0x2018` holds `0x99`:
- **Displacement** `[BX+8]` → EA = 0x2000 + 8 = 0x2008.
- **Scaled index** `[BX + SI*4 + 8]` → EA = 0x2000 + (4×4) + 8 = 0x2000 + 0x10 + 8 = **0x2018** → operand = 0x99. This single mode computes `&array[i]` where `array=BX`, `i=SI`, element size 4 — *one instruction* does base + index×size + field-offset, the bread-and-butter of compiled C.

#### Why PC-relative is special (position-independent code)

If branches and data references are expressed as **offsets from the current PC** rather than absolute addresses, the code can be **loaded at any address and still work** — essential for **shared libraries (.so/.dll), ASLR security, and relocatable code**. PC-relative addressing is therefore a *security and flexibility* feature, not just convenience. RISC-V and ARM lean on it heavily (`auipc`, ADRP).

#### RISC vs CISC addressing philosophy

- **CISC (x86):** a *large* set including memory-indirect and complex scaled-index-displacement modes usable by most instructions — maximizes density and expressiveness, at decode cost.
- **RISC (ARM, RISC-V, MIPS):** a *small, regular* set — typically **register, immediate, base+offset (for loads/stores only), and PC-relative (for branches)**. Arithmetic instructions take only registers/immediates (load-store). This keeps instructions fixed-length and decode trivial, pushing complex address arithmetic into explicit, separately-scheduled instructions the compiler/pipeline can optimize.

#### Real-world analogy

Addressing modes are **ways of giving someone a location**:
- *Immediate:* "the number is 5" (no lookup).
- *Direct:* "go to house #1000."
- *Register indirect:* "go to whatever address is written on this sticky note (register)."
- *Base+offset:* "go to the building at this address, then room +8."
- *Indexed/scaled:* "the i-th locker: start at the bank, skip i×(locker width)."
- *PC-relative:* "20 steps from where you're standing" — works no matter where you start.
- *Autoincrement:* "take the next item and advance the pointer" — exactly reading a queue.

#### Trade-offs / applications

- **More modes → denser, more expressive code** but **harder decode, longer/variable instructions**, and more microarchitectural special cases. RISC bets that **fewer modes + a smart compiler** wins on clock speed and pipelineability (Module VIII).
- **Applications:** every pointer dereference (register indirect), array access (scaled index), struct field (displacement), function call/branch (PC-relative), and stack op (auto inc/dec). Knowing which mode the compiler emits is key to reading disassembly.

---

### Interview Questions — Topic 29

#### EASY

##### Q29.1 — What is an "effective address"?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** The actual memory address an instruction ultimately accesses, *after* applying its addressing mode (e.g., base+index×scale+displacement). The mode is the recipe; the EA is the result.

##### Q29.2 — Which mode puts the operand value directly in the instruction, and which is fastest to access?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Immediate** mode embeds the operand (a constant) in the instruction. **Register** mode is fastest at run time (no memory access — operand already in a register).

#### MEDIUM

##### Q29.3 — Compute the EA for `[BX + SI*4 + 8]` with BX=0x3000, SI=2, and say what high-level construct this matches.
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** EA = 0x3000 + (2×4) + 8 = 0x3000 + 8 + 8 = **0x3010**. This **scaled-index-plus-displacement** mode matches `base->array[i]` (or `struct.array[i]`) in C where `array` starts at `BX`, element size 4, index `SI`, and `8` is a field/struct offset — the canonical compiled array access in one instruction.

##### Q29.4 — Why is PC-relative addressing essential for shared libraries and ASLR?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** PC-relative references encode *offsets from the current instruction*, not absolute addresses, so the same machine code runs correctly **regardless of where it's loaded** (position-independent code, PIC). Shared libraries must be mappable at different addresses in different processes (and **ASLR** deliberately randomizes load addresses for security); absolute addressing would require costly relocation/patching at load time, whereas PC-relative code needs none. Hence ARM/RISC-V compute addresses with PC-relative instructions (`adrp`/`auipc`) for code and global data.

#### HARD

##### Q29.5 — Argue both sides of "rich addressing modes (CISC) vs few regular modes (RISC)," including the pipelining angle.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:**
  **For rich modes (CISC, x86):** (1) **Code density** — a complex memory-operand instruction replaces several RISC instructions, shrinking code (better I-cache footprint, fewer fetch bytes). (2) **Expressiveness** — `add eax, [ebx+ecx*4+8]` does address arithmetic, a memory load, and an add in *one* architectural instruction, convenient for hand-assembly and dense code. (3) Historically, when memory was tiny and expensive and compilers weak, density mattered enormously.
  **For few regular modes (RISC):** (1) **Decode simplicity & parallelism** — fixed-length instructions with at most one simple memory mode (base+offset) let the front-end decode *many* instructions per cycle with known boundaries; x86's variable-length, multi-mode encoding makes parallel decode hard and area-hungry (Module I's decode tax). (2) **Pipelining friendliness** — a load-store ISA cleanly separates the memory access (a load/store, in the MEM stage) from computation (ALU stage), so each instruction does *one* simple thing per pipeline stage; a CISC memory-operand-arithmetic instruction must internally do address-compute → load → ALU, i.e., it's **really several micro-ops**, which is precisely why modern x86 **cracks** such instructions into RISC-like µops before pipelining them (Module I). (3) **Predictable timing & scheduling** — uniform instructions give the compiler and out-of-order scheduler a clean cost model. (4) **Regularity** eases compiler code-gen and verification.
  **Resolution / modern reality:** the RISC view won the *implementation* argument — even x86 chips decode to RISC-like µops internally — while CISC's *density* advantage shrank as caches and memory grew. RISC-V/ARM keep the small-mode set; x86 keeps rich modes for compatibility but pays the decode cost. The deep principle (recurring since Topic 23/27): **complexity must live somewhere** — in rich addressing + hard decode (CISC) or in more instructions + smart compiler + simple fast hardware (RISC). For high-throughput pipelined/superscalar machines, the RISC placement has proven advantageous.
- **Related:** Instruction formats (Topic 30), RISC vs CISC and µop cracking (Modules I, VIII), pipelining (Module VII).

##### Further Reading — Topic 29
- Mano, *Computer System Architecture*, Ch. 8 (addressing modes).
- Hennessy & Patterson, App. A (operand addressing, measured mode frequencies).
- Intel SDM Vol. 2 (ModR/M, SIB scaled-index encoding); RISC-V ISA spec (addressing).

---

## 30. Instruction Formats

### Concept Overview

#### Definition

An **instruction format** is the bit-level layout of an instruction — how the fixed number of bits is partitioned into **opcode**, **operand/register specifiers**, **addressing-mode bits**, and **immediate/address fields**. Format design is a packing problem under two pressures: encode enough operations and operands, while keeping instructions decodable and (ideally) dense.

#### The address-count spectrum (the defining worked example)

The number of operand addresses an instruction names defines the machine's *style*. Compute **X = (A + B) × (C + D)** on each:

**3-address** (operands all explicit; RISC arithmetic):
```
ADD  R1, A, B      ; R1 ← A + B
ADD  R2, C, D      ; R2 ← C + D
MUL  X,  R1, R2    ; X  ← R1 × R2
```
→ **3 instructions**, each long (3 operand fields).

**2-address** (destination doubles as a source; x86 style):
```
MOV  R1, A         ; R1 ← A
ADD  R1, B         ; R1 ← R1 + B
MOV  R2, C
ADD  R2, D
MUL  R1, R2        ; R1 ← R1 × R2
MOV  X,  R1
```
→ **6 instructions**, each shorter (2 fields).

**1-address** (accumulator implicit; Mano's machine):
```
LOAD  A            ; AC ← A
ADD   B            ; AC ← AC + B
STORE T            ; T  ← AC
LOAD  C
ADD   D
MUL   T            ; AC ← AC × T
STORE X
```
→ **7 instructions**, each tiny (1 field) — but extra loads/stores and a temp.

**0-address** (stack; operands implicit on TOS — uses **postfix**: `A B + C D + ×`):
```
PUSH A
PUSH B
ADD                ; pops A,B; pushes A+B
PUSH C
PUSH D
ADD                ; pushes C+D
MUL                ; pops both; pushes product
POP  X
```
→ **8 instructions**, but ADD/MUL carry **no operand bits at all** (maximal density per arithmetic op).

| Format | Instr count (this example) | Bits/instruction | Temps needed | Typical ISA |
|---|---|---|---|---|
| 3-address | 3 (fewest) | longest | none | RISC (reg-reg) |
| 2-address | 6 | medium | none/dest | x86 (CISC) |
| 1-address | 7 | short | yes (T) | accumulator |
| 0-address | 8 (most) | shortest arith | none (stack) | stack VMs |

> **The trade-off in one sentence:** more addresses per instruction → **fewer, longer** instructions; fewer addresses → **more, shorter** instructions. There's no free lunch — you pay in instruction *count* or instruction *width*. (And total *code size* is roughly count × width, which is why neither extreme dominates.)

#### Fixed vs variable length

| | **Fixed-length (RISC)** | **Variable-length (CISC)** |
|---|---|---|
| Size | every instruction same width (e.g., 32-bit) | 1–15 bytes (x86) |
| Decode | trivial, parallel (boundaries known) | sequential, complex (must parse to find next) |
| Density | lower (wasted bits in simple ops) | higher (tight packing) |
| Examples | ARM (A64), MIPS, RISC-V (+16-bit compressed) | x86, VAX, 68000 |

#### RISC format regularity — the MIPS/RISC-V example

RISC-V's 32-bit formats keep field positions **fixed across types** so the decoder can extract register specifiers *before* even knowing the full opcode:
```
R-type:  funct7 | rs2 | rs1 | funct3 | rd | opcode      (reg-reg ALU)
I-type:  imm[11:0]    | rs1 | funct3 | rd | opcode       (loads, immediates)
S-type:  imm | rs2 | rs1 | funct3 | imm | opcode         (stores)
B-type:  (S-like, imm rearranged) for branches
U/J:     big immediate + rd                              (lui/auipc, jal)
```
`rs1`, `rs2`, `rd` sit in the **same bit positions** in every format that uses them — a deliberate decode-speed choice. Contrast x86, where you must parse prefixes and a ModR/M byte to even learn the operands.

#### Expanding opcodes (squeezing more ops from few bits)

When some instructions need many operand bits (few opcodes) and others need few operand bits (many opcodes), you can **vary the opcode length**: short opcodes for instructions with big operand fields, longer opcodes (stealing operand bits) for instructions needing fewer operands. Mano's `111`-escape (Topic 23) is the minimal case; full **Huffman-like opcode assignment** maximizes use of a fixed instruction width. This is a classic exam computation ("design an expanding-opcode format for N₁ three-address, N₂ two-address, … instructions in W bits").

#### Real-world analogy

Instruction formats are **shipping-label standards**. A 3-address format is a big label with sender, recipient, *and* return address (lots of info per package, fewer packages). A 0-address stack format is a tiny "next in line" sticker (almost no info per item, but you need a strict queue and more stickers). Fixed-length is **uniform envelopes** (easy to sort by machine); variable-length is **custom-sized parcels** (space-efficient, but the sorter must measure each one).

#### Trade-offs / applications

- **Density (variable, more-address) vs decode speed/parallelism (fixed, regular).** The single most-cited concrete difference between CISC and RISC.
- **Applications:** assembler/disassembler design, compiler code-gen, and understanding why x86 needs huge decoders while ARM/RISC-V decode many instructions per cycle cheaply (Modules VII–VIII).

---

### Interview Questions — Topic 30

#### EASY

##### Q30.1 — What fields does a typical instruction format contain?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** An **opcode** (operation), zero or more **operand specifiers** (registers/immediates/addresses), often **addressing-mode bits**, and possibly **immediate/displacement** fields. Field count and width define the format (0/1/2/3-address, fixed/variable).

##### Q30.2 — In a stack (0-address) machine, why do ADD and MUL need no operands?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Their operands are **implicit**: they pop the top two stack elements and push the result. The stack pointer tracks location, so the instruction itself carries only the opcode — maximal density for arithmetic.

#### MEDIUM

##### Q30.3 — Evaluate X=(A+B)*(C+D) on a 3-address vs a stack machine; compare instruction counts and widths.
- **Difficulty:** Medium · **Time:** ~3 min
- **Answer:** **3-address:** `ADD R1,A,B / ADD R2,C,D / MUL X,R1,R2` — **3 instructions**, each wide (three operand fields). **Stack (postfix `A B + C D + *`):** `PUSH A / PUSH B / ADD / PUSH C / PUSH D / ADD / MUL / POP X` — **8 instructions**, but the arithmetic ones are operand-free (tiny). Trade-off: 3-address minimizes *count* at the cost of *width*; the stack minimizes *width* (esp. for arithmetic) at the cost of *count*. Total code size depends on count × average width.

#### HARD

##### Q30.4 — Design an expanding-opcode format: 15-bit instructions, with three 4-bit register operands. Support 7 three-register instructions, 63 two-register instructions, and as many zero-register instructions as possible.
- **Difficulty:** Hard · **Time:** ~5 min
- **Answer:** Total width = 15 bits; a register field is 4 bits.
  - **Three-register instructions** use 12 bits for operands → **3-bit opcode space**. We need 7, and 3 bits give 8 codes; reserve **one code (e.g., 111) as an escape** to longer opcodes, using codes 000–110 for the 7 three-register ops. Remaining capacity from the escape: the 3-bit prefix `111` plus the freed top register field (4 bits) → continue.
  - **Two-register instructions** use 8 bits for operands → **7-bit opcode space** total. With prefix `111` (3 bits) consumed, we have 15−8(operands)=7 opcode bits, of which 3 are the `111` prefix, leaving **4 bits** = 16 codes at this level; but we need 63 two-register instructions, so we must **also escape further** or allocate more prefix. Reworking cleanly: think in *opcode bits per class*:
    - 3-reg: opcode = 15−12 = **3 bits** → 8 patterns; use 7, leave **1** escape.
    - That 1 escape × 2⁴ (next 4 bits) wouldn't be enough for 63. So allocate **more** escapes: instead use 3-reg opcodes 0–6 (7 used), escape = pattern 7 (`111`). Under escape, 2-reg opcode field = bits beyond the two 4-bit register operands: 15 − 8 = 7 bits total opcode, of which 3 (`111`) are prefix → **4 remaining bits** = 16 two-reg codes per escape. To reach **63**, reserve enough: with one escape giving 16, we need ⌈63/?⌉… The standard clean assignment is: **2-reg opcode = 7 bits**, of which the top 3 are forced `111`, leaving lower 4 free → but to get 63 we let the 2-reg opcode use codes `111_0000` … `111_1110` (63 codes, reserving `111_1111` as a further escape).
    - **Zero-register instructions** then use the remaining 12 bits as opcode under the deepest escape (`111_1111_...`): with 12 bits available below that escape, up to **2¹² = 4096** zero-register instructions (minus any reserved escapes).
  - **Sanity count of total bit-patterns:** 15 bits = 32768 patterns. 3-reg: 7 × 2⁴ × 2⁴ = 7×256 = 1792. 2-reg: 63 × 2⁴ × 2⁴ = 63×256 = 16128. Remaining for 0-reg: 32768 − 1792 − 16128 = **14848** zero-register instructions possible. So the answer: **7 three-register + 63 two-register leaves room for ~14,848 zero-register instructions** (the exact figure depends on reserved escape codes). The technique: **spend opcode bits where operand bits are freed**, exactly like a prefix/Huffman code — short opcodes for operand-heavy instructions, long opcodes for operand-light ones, so no bit pattern is wasted.
- **Common mistake:** Counting opcodes without multiplying by the 2^(register-field bits) operand combinations — the *pattern* budget is what's conserved, not the opcode count.
- **Related:** Mano's `111` escape (Topic 23), opcode-space management in real ISAs (Topic 23 Q23.4), Huffman coding (information theory).

##### Further Reading — Topic 30
- Mano, *Computer System Architecture*, Ch. 8 (instruction formats, expanding opcodes).
- RISC-V Unprivileged ISA Spec (R/I/S/B/U/J formats); Intel SDM Vol. 2 (x86 encoding).

---

## 31. Data Transfer Instructions

### Concept Overview

#### Definition

**Data-transfer instructions** *move data without altering it* — between registers, between register and memory, and between CPU and I/O. They do **no arithmetic or logic**; they're the "plumbing" that positions operands for the instructions that *do* compute. In a load-store ISA they are the *only* instructions allowed to touch memory.

#### The canonical set

| Instruction | Action | Notes |
|---|---|---|
| **MOV** | copy reg↔reg or reg↔mem | most common instruction in real code |
| **LOAD (LD)** | memory → register | the "load" of load-store |
| **STORE (ST)** | register → memory | the "store" of load-store |
| **PUSH** | register → top of stack; SP adjust | stack (Topic 35) |
| **POP** | top of stack → register; SP adjust | stack |
| **XCHG / SWAP** | exchange two operands | atomic variants enable locks |
| **LEA** | compute an effective address (no memory access) | "load *address*, not data" — used for fast arithmetic too |
| **IN / OUT** | port-mapped I/O transfer | x86 device I/O (Module V) |
| **MOVZX / MOVSX** | move with zero/sign extension | width conversion (Topic 7 sign-extension) |

#### The load-store principle (architectural keystone)

In **RISC/load-store ISAs**, computation instructions (ADD, MUL…) operate **only on registers**; the **only** way data crosses between memory and the datapath is through **LOAD and STORE**. This separation is deliberate (Topic 29/30): it makes the pipeline regular (one well-defined MEM stage), simplifies hazard handling, and exposes memory latency explicitly so the scheduler can hide it. **CISC** breaks this — `ADD [mem], reg` both loads and computes — which is why such instructions get cracked into load+add µops internally (Module I).

#### Subtleties that bite

- **LEA computes addresses, not memory access:** `LEA EAX, [EBX+ECX*4+8]` puts the *address* `EBX+ECX*4+8` into EAX without reading memory — compilers exploit it as a **3-input add-and-shift** that doesn't touch flags. A favorite "what does this instruction *really* do" interview trap.
- **Zero- vs sign-extension on widening moves** must match signedness (Topic 7) or values corrupt — `MOVZX` for unsigned, `MOVSX` for signed.
- **Atomic exchange (XCHG / `xchg` with implicit lock):** the basis of spinlocks and mutexes — moving data *and* guaranteeing no other core interleaves (Module VIII coherence).

#### Real-world analogy

Data-transfer instructions are the **conveyor belts and forklifts** of the factory (Module I's analogy): they don't make anything, they position raw materials (operands) at the machines (ALU) and ship finished goods (results) to the warehouse (memory). LEA is the **dispatcher computing where a pallet *should* go** without actually moving it.

#### Trade-offs / applications

- In real programs, **MOV/LOAD/STORE dominate** the instruction mix (often 30–40%+), so their efficiency and the memory system behind them (Module VI) dominate performance — "it's the memory, stupid."
- The load-store discipline trades **more instructions** (explicit loads/stores) for **pipeline regularity and scheduling freedom** — a RISC bet that paid off.

---

### Interview Questions — Topic 31

#### EASY

##### Q31.1 — What distinguishes data-transfer instructions from arithmetic ones?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** Data-transfer instructions **only move/copy data** (reg↔reg, reg↔mem, CPU↔I/O) without changing its value or computing anything; arithmetic instructions transform data. In load-store ISAs, transfers (LOAD/STORE) are the only memory-touching instructions.

##### Q31.2 — In a load-store architecture, how does data get from memory into an arithmetic operation?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Explicitly: a **LOAD** brings the memory value into a register first; the arithmetic instruction then operates **register-to-register**; a **STORE** writes results back. ALU instructions never address memory directly.

#### MEDIUM

##### Q31.3 — What does `LEA EAX, [EBX + ECX*4 + 8]` do, and why do compilers love it?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** It **computes the address** `EBX + ECX*4 + 8` and stores that *value* in EAX — **without accessing memory**. Compilers love it because it performs a **3-input combination (base + index×{1,2,4,8} + displacement)** in one instruction, on the address-generation unit, **without affecting flags** — effectively a free multiply-by-small-constant + add. So `LEA` is often used for *arithmetic* (e.g., `EAX = EBX*5` via `[EBX+EBX*4]`), not addressing — a classic disassembly surprise.

#### HARD

##### Q31.4 — Why does separating memory access (load/store) from computation help pipelining and out-of-order execution?
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** Several compounding reasons: (1) **One job per stage** — a load-store instruction either *accesses memory* (a load/store, resolved in the MEM stage) or *computes* (an ALU op, in the EX stage), never both, so each pipeline stage has a single, well-bounded task and the datapath stays regular (no instruction needs *both* an address calc, a memory access, *and* an ALU op in sequence within one "instruction"). (2) **Explicit latency exposure** — because loads are separate instructions, the long, variable memory latency is *visible* to the scheduler/compiler, which can **hoist loads early** and fill the shadow with independent work (software pipelining, OoO load scheduling), rather than being hidden inside a compound instruction that stalls opaquely. (3) **Cleaner hazard logic** — dependencies are register-to-register and memory-to-register in simple, trackable forms; the out-of-order engine's **load/store queue** and **memory disambiguation** logic have a clear set of memory operations to reason about, instead of memory accesses buried inside arithmetic instructions. (4) **Non-blocking memory** — separate loads can be issued speculatively and out of order, with **MSHRs** tracking multiple in flight (Module VI/Topic 18), overlapping many misses. By contrast, a CISC `ADD [mem], reg` must internally be **cracked into load → add → store µops** anyway before the OoO core can schedule it (Module I) — so modern CISC implementations *recreate* the load-store separation under the hood. The RISC insight was to make that separation **architectural**, handing the scheduler/compiler a clean model from the start. The cost — more instructions — is cheap given large I-caches.
- **Related:** Pipelining and hazards (Module VII), non-blocking caches/MSHRs (Topic 18, Module VI), µop cracking (Module I), RISC vs CISC (Module VIII).

##### Further Reading — Topic 31
- Mano, *Computer System Architecture*, Ch. 8 (data transfer & manipulation).
- Hennessy & Patterson, *COD*, Ch. 2 (load-store, MIPS/RISC-V instructions).

---

## 32. Arithmetic Instructions

### Concept Overview

#### Definition

**Arithmetic instructions** perform numeric computation: **ADD, SUB, MUL, DIV, INC, DEC, NEG**, and the carry-aware variants **ADC (add with carry)** and **SBB (subtract with borrow)**, plus **CMP** (compare = subtract that sets flags but discards the result). They are the architectural exposure of Module II's arithmetic micro-operations (Topic 19) and rest on the same two's-complement adder (Topic 7).

#### The set and their flag effects

| Instruction | Operation | Flags typically set |
|---|---|---|
| ADD | dst ← dst + src | Z, S, C (unsigned ovf), V/O (signed ovf) |
| ADC | dst ← dst + src + Carry | for multi-precision |
| SUB | dst ← dst − src | Z, S, C (borrow), V |
| SBB | dst ← dst − src − Carry | multi-precision subtract |
| MUL/IMUL | unsigned/signed multiply | C/V if high half significant |
| DIV/IDIV | unsigned/signed divide | (may trap on /0) |
| INC/DEC | ±1 | Z, S, V (often *not* C — a trap, see below) |
| NEG | two's-complement negate | as subtract from 0 |
| CMP | compute dst − src, **discard**, set flags | Z, S, C, V — drives branches |

#### Signed vs unsigned: same bits, different instructions/flags (Topic 7 cashed in)

The adder is identical for signed and unsigned (Topic 7), but **interpretation differs**, so ISAs provide:
- **Separate multiply/divide** (`MUL` vs `IMUL`, `DIV` vs `IDIV`) because the high-order result bits and sign handling differ.
- **Two overflow flags:** **C (carry)** = unsigned overflow/borrow; **V/O (overflow)** = signed overflow (`carry-in(MSB) ⊕ carry-out(MSB)`). The CPU computes *both* every operation; the **branch** you choose afterward (e.g., `JC` vs `JO`, or unsigned `JA/JB` vs signed `JG/JL`) selects which interpretation matters. This is the hardware home of Topic 7's "unsigned vs signed overflow" distinction.

#### Multi-precision arithmetic (why ADC/SBB exist)

To add numbers wider than the register (e.g., 128-bit on a 64-bit machine), you **chain** adds through the carry flag:
```
; 128-bit add of (B_hi:B_lo) + (C_hi:C_lo) → (A_hi:A_lo), 64-bit registers
ADD  A_lo, B_lo, C_lo     ; low add; sets Carry if it overflowed
ADC  A_hi, B_hi, C_hi     ; high add PLUS that carry
```
`ADC` propagates the carry between words exactly as the full-adder propagates carry between bits (Topic 13) — the same idea one level up. Bignum libraries (crypto, arbitrary-precision math) are built on ADC/SBB.

#### The INC/DEC carry-flag subtlety (a real trap)

On x86, **INC/DEC update Z, S, V but deliberately leave the Carry flag (CF) unchanged** (so they can be used inside carry-chained loops without clobbering CF). This is a notorious gotcha: replacing `ADD reg,1` with `INC reg` can subtly change behavior of subsequent carry-dependent code, and historically caused **partial-flag-update stalls** on some microarchitectures. A genuine "looks equivalent but isn't" case.

#### Real-world analogy

Arithmetic instructions are the **machine tools** on the factory floor (Module I): the lathe (add/sub), the press (multiply), the slow specialized grinder (divide — Topic 19's "expensive op"). **CMP** is the **inspector** who measures two parts and sets a pass/fail tag (flags) without altering the parts — the next worker (a conditional branch) acts on the tag.

#### Trade-offs / applications

- **Latency hierarchy** (from Topic 19): add/sub cheap, multiply moderate, **divide expensive** and often non-pipelined — shaping compiler choices (strength reduction: replace `×`/`÷` by shifts/multiplies-by-reciprocal).
- **CMP + conditional branch** is the universal mechanism for `if`, loops, and comparisons — making arithmetic flags the bridge to control flow (Topic 34).
- **Applications:** all numeric code, address arithmetic, loop counters, bignum/crypto (ADC/SBB), and the flag-setting that every conditional decision depends on.

---

### Interview Questions — Topic 32

#### EASY

##### Q32.1 — What does CMP do?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** It computes `operand1 − operand2`, **discards the numeric result**, and **sets the condition flags** (Z, S, C, V) based on it. A following conditional branch reads those flags. It's a "subtract for comparison only."

##### Q32.2 — Why are there separate signed and unsigned multiply instructions?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Although addition/subtraction are sign-agnostic (two's complement), **multiplication's full result and sign handling differ** for signed vs unsigned operands (the high-order product bits and sign extension aren't the same), so ISAs provide `MUL` (unsigned) and `IMUL` (signed). Same for `DIV`/`IDIV`.

#### MEDIUM

##### Q32.3 — Show how to add two 128-bit numbers on a 64-bit machine, and explain the role of ADC.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Split each 128-bit value into high/low 64-bit halves. Add the low halves with **ADD** (which sets the **Carry flag** if they overflowed past 64 bits), then add the high halves with **ADC** (add-with-carry), which includes that carry: `ADD A_lo,B_lo,C_lo` then `ADC A_hi,B_hi,C_hi`. **ADC propagates the inter-word carry** exactly as a full-adder propagates the inter-bit carry — multi-precision arithmetic is just the carry-chain idea scaled from bits to words. Bignum/crypto code relies on this.

#### HARD

##### Q32.4 — Explain the two overflow flags (C and V) at the instruction level and how branch selection picks the right interpretation, with an example where they disagree.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** Every add/subtract/compare sets **both**: **CF (carry)** = there was a carry/borrow out of the MSB → signals **unsigned** overflow; **OF/V (overflow)** = `carry-in(MSB) ⊕ carry-out(MSB)` → signals **signed** (two's-complement) overflow. The hardware doesn't know whether *you* mean the bits as signed or unsigned — it computes both flags, and **the conditional branch you choose declares your intent**: after `CMP a,b`, use **unsigned** branches (`JA` above / `JB` below, which test CF/ZF) if a,b are unsigned, or **signed** branches (`JG` greater / `JL` less, which test SF/OF/ZF) if signed. **Disagreement example (8-bit):** `CMP 0x80, 0x01` (i.e., 128 vs 1). As **unsigned**, 128 > 1 → an unsigned "above" branch (`JA`) is taken. As **signed**, 0x80 = −128, and −128 < 1 → a signed "less" branch (`JL`) is taken. **Same bits, opposite branch outcomes**, because the same flags are *interpreted* differently by the chosen branch. This is the instruction-level form of Topic 7's signed/unsigned-overflow distinction and the reason picking the wrong branch flavor (signed vs unsigned comparison) is a classic, hard-to-spot bug — especially comparing a signed `int` with an unsigned `size_t` in C, where implicit conversion flips the comparison.
- **Common mistake:** Believing there's one "overflow" condition. There are two flags; the *branch* (not the arithmetic) decides which matters.
- **Related:** Signed representation & overflow (Topic 7), program-control/branches (Topic 34), C integer-promotion bugs.

##### Further Reading — Topic 32
- Intel SDM Vol. 1–2 (flag effects, signed/unsigned branches).
- Patterson & Hennessy, *COD*, Ch. 2–3 (arithmetic, overflow).
- Warren, *Hacker's Delight* (multi-precision, overflow detection).

---

## 33. Logical Instructions

### Concept Overview

#### Definition

**Logical instructions** perform **bitwise Boolean operations** — AND, OR, XOR, NOT — plus **shifts and rotates** (Module II's Topics 20–21 exposed as instructions) and **bit-test/manipulation** (TEST, BT/BTS/BTR). Each result bit depends only on the corresponding input bits (no carry chain), making these the fast, parallel "bit surgery" tools.

#### The set and their idioms (Topic 20 cashed in)

| Instruction | Effect | Idiom / use |
|---|---|---|
| **AND** | bitwise ∧ | **mask** (isolate fields): `x & 0x0F`; clear bits: `x & ~mask` |
| **OR** | bitwise ∨ | **set** bits/flags: `x \| (1<<k)` |
| **XOR** | bitwise ⊕ | **toggle** bits; `xor reg,reg` zeros a register; equality test |
| **NOT** | complement | one's complement |
| **TEST** | AND, **discard result**, set flags | check bits without altering operand (cf. CMP) |
| **SHL/SHR/SAR** | shifts (logical/arith) | ×/÷ by 2ᵏ, field align (Topic 21) |
| **ROL/ROR/RCL/RCR** | rotates (±carry) | crypto, multi-word shift (Topic 21) |
| **BT/BTS/BTR/BTC** | test/set/reset/complement a bit | bit arrays, flags |

#### TEST vs CMP — the parallel that clarifies both

- **CMP** = subtract-and-set-flags-discard (for **magnitude** comparisons → arithmetic flags).
- **TEST** = **AND**-and-set-flags-discard (for **bit presence** checks → logical flags).
`TEST EAX, EAX` is the idiomatic "is EAX zero/negative?" (sets ZF if zero, SF = sign bit) — cheaper than `CMP EAX, 0` on some encodings and a very common disassembly sight.

#### Why these are the cheapest instructions (Topic 20 link)

Bitwise ops have **no inter-bit dependency** → single-gate-delay, never the critical path (Topic 20 Q20.4). That's why `xor reg,reg` is the canonical zeroing idiom (no operand fetch, no carry, and on x86 it's recognized by the renamer as a **dependency-breaking zero** — it doesn't even use an execution port), and why **SWAR / bit-parallel algorithms** (popcount, bitboards, Bloom filters, crypto permutations) are so fast (Module II/VIII).

#### Real-world analogy

Logical instructions are **stencils, highlighters, and erasers** (Module II's mask analogy) applied to a row of switches: AND is a stencil that keeps only chosen switches, OR flips chosen ones on, XOR toggles whatever shows through, TEST is *peeking* through the stencil to see if anything's lit without touching the switches.

#### Trade-offs / applications

- **Fast and parallel** (no carry) — the workhorses of bit manipulation, flags, permissions, graphics, hashing, and cryptography.
- **Strength reduction:** compilers turn `x % 2ᵏ` into `x & (2ᵏ−1)` and `x * 2ᵏ` into `SHL` (Topic 21) — but *only for unsigned/positive* (the signed-shift trap, Topic 21 Q21.5).
- **Applications:** flag/status registers, packed-field parsing (Topic 20 insert/extract), set membership via bitmaps, and the dependency-breaking idioms OoO cores special-case.

---

### Interview Questions — Topic 33

#### EASY

##### Q33.1 — How do you set, clear, and toggle bit k of a register with logical instructions?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** Set: `x = x | (1<<k)` (OR). Clear: `x = x & ~(1<<k)` (AND with complemented mask). Toggle: `x = x ^ (1<<k)` (XOR). Test: `if (x & (1<<k))` (AND, check nonzero).

##### Q33.2 — What's the difference between TEST and CMP?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **CMP** does a **subtraction** (magnitude comparison) and sets flags, discarding the result. **TEST** does a bitwise **AND** (bit-presence check) and sets flags, discarding the result. CMP for "which is bigger"; TEST for "are these bits set / is it zero."

#### MEDIUM

##### Q33.3 — Why is `xor eax, eax` preferred over `mov eax, 0` to zero a register on x86?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** Several reasons: (1) **Encoding size** — `xor eax,eax` is 2 bytes vs `mov eax,0` being 5 (with a 32-bit immediate), saving I-cache/fetch bandwidth. (2) **Dependency breaking** — modern x86 renamers **recognize `xor reg,reg` (and `sub reg,reg`) as a zeroing idiom** and break the register's dependence on its previous value, setting it to zero *without* an execution-port operation (handled at rename). `mov reg,0` also has special handling on recent cores but historically created a dependency / used a port. (3) It sets flags as a side effect (sometimes useful). The net effect: the zeroing idiom is smaller and frees the out-of-order engine from a false dependency on the old value — a micro-optimization the compiler emits automatically. **Caveat:** `xor` modifies flags; if surrounding code needs flags preserved, `mov` is required.
- **Related:** Logic micro-ops (Topic 20), register renaming / dependency breaking (Module VII), code density.

#### HARD

##### Q33.4 — Bitwise ops have no carry chain. Explain how this property is exploited by SWAR techniques, with a concrete algorithm.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** Because each result bit depends only on its column (no carry between positions), a single 64-bit logical op effectively does **64 independent 1-bit operations in parallel for the cost of one** — the basis of **SWAR (SIMD Within A Register)**: treat one wide register as a vector of small lanes and operate on all lanes at once with masks, shifts, and adds. **Concrete example — population count (count set bits)** via the classic divide-and-conquer:
  ```
  x = x - ((x >> 1) & 0x5555...5555);              // sum bits in 2-bit fields
  x = (x & 0x3333...3333) + ((x >> 2) & 0x3333...); // sum into 4-bit fields
  x = (x + (x >> 4)) & 0x0F0F...0F0F;               // sum into 8-bit fields
  x = (x * 0x0101...0101) >> 56;                    // sum all bytes via one multiply
  ```
  Each step uses **masks (AND), shifts, and adds** to combine partial counts in *parallel lanes* of the same register — counting 64 bits in ~5 operations instead of a 64-iteration loop. The **AND-masks isolate non-interfering lanes** so that lane-wise additions don't carry into neighbors at the wrong time; the no-carry independence of the logical ops is what makes the lane separation clean. The same trick underlies **bit-reversal, byte-swapping, parallel prefix, Bloom-filter membership, chess bitboards** (one 64-bit word = the 8×8 board; legal-move generation via shifts/masks), and crypto S-box/permutation layers. Modern ISAs eventually added a dedicated **POPCNT** instruction (and ARM/AVX bit-manipulation extensions) precisely because this pattern is so common — but the SWAR formulation shows *why* logical instructions are the substrate of high-performance bit algorithms: **word-width parallelism for free**, the mirror image of arithmetic's carry-induced serialization (Topic 20 Q20.4).
- **Related:** Logic micro-operations (Topic 20), SIMD/vector (Module VIII), `Hacker's Delight`, popcount/POPCNT.

##### Further Reading — Topic 33
- Warren, *Hacker's Delight* (the canonical bit-manipulation reference).
- Mano, *Computer System Architecture*, Ch. 8.
- Intel SDM (TEST, BT family, POPCNT).

---

## 34. Program Control Instructions

### Concept Overview

#### Definition

**Program-control (control-transfer) instructions** alter the otherwise-sequential flow of the program counter: **unconditional jumps, conditional branches, subroutine call/return, and loop/compare** instructions. They are how `if`, `while`, `for`, `switch`, and function calls become machine code — and they are the source of **control hazards** in pipelines (Module VII), making branch behavior one of the most performance-critical aspects of modern CPUs.

#### The set

| Instruction | Action |
|---|---|
| **JMP** | unconditional `PC ← target` |
| **Jcc** (JE/JNE/JG/JL/JA/JB…) | conditional: branch if flags satisfy condition |
| **CALL** | call subroutine: save return address, `PC ← target` (Topic 36) |
| **RET** | return: restore saved return address into PC |
| **LOOP** | decrement counter, branch if not zero (x86) |
| **CMP / TEST** | set flags for a following Jcc (Topics 32–33) |
| **INT / SYSCALL** | software interrupt / system call (Topic 37) |

#### Two ways to do conditionals: condition codes vs compare-and-branch

| | **Condition-code (flags) model** | **Compare-and-branch model** |
|---|---|---|
| How | a CMP/arith sets flags; a separate Jcc tests them | a single instruction compares and branches |
| ISAs | x86, ARM (A32) | **MIPS, RISC-V** (`beq rs1,rs2,label`) |
| Pros | flags reusable by many branches; rich conditions | no global flag state → easier pipelining/OoO (no flag dependency) |
| Cons | **flags are a hidden shared register** → serialization, partial-flag stalls, harder renaming | fewer conditions per instruction; sometimes needs an extra `slt` (set-less-than) |

> **Why RISC-V dropped flags:** a global condition-code register is an **implicit dependency** every flag-setting instruction writes and every branch reads — it serializes and complicates out-of-order renaming (you must rename the flags). **Compare-and-branch** keeps the comparison's inputs explicit (two registers) and produces no global side effect, which is cleaner to pipeline and rename. This is a real, deliberate ISA-design divergence with microarchitectural consequences (Module VII).

#### PC-relative targets (Topic 29 link)

Branch/jump targets are usually **PC-relative** (signed offset added to PC) so code is **position-independent** and offsets are small (most branches are nearby — loops). Far jumps/calls may use absolute or register-indirect targets (e.g., `JMP EAX`, the basis of function pointers, vtables, and switch jump tables).

#### Predication — branchless conditionals (an alternative worth knowing)

Some ISAs allow **predicated/conditional execution**: an instruction carries a condition and executes (or is nullified) based on flags — e.g., ARM A32's `ADDEQ` (add if equal), or `CMOV` (conditional move) on x86. This **removes the branch entirely**, avoiding misprediction penalties for short if-then sequences — a trade of "always execute both paths' instructions" for "no branch to mispredict." Critical for hot, hard-to-predict branches (Module VII). ARM A64 reduced predication to mainly `CSEL`/`CSINC` (conditional select), since full predication wastes encoding bits.

#### Real-world analogy

Control instructions are the **"go to step N" and "if X, skip to step M"** lines in a recipe, plus "**call the sub-recipe for the sauce, then come back**" (CALL/RET). The condition-code model is "**check the thermometer (set a flag earlier), then later decide**"; compare-and-branch is "**if it's boiling now, jump**" in one breath. Predication is "**do both, but only keep the one that applied**."

#### Trade-offs / applications

- **Branches are expensive in pipelines:** the CPU fetches the *next* instruction before knowing a branch's outcome, so a wrong guess wastes the pipeline — motivating **branch prediction** (Module VII), which today exceeds ~95–99% accuracy on typical code. Control instructions are thus the single biggest reason modern CPUs invest enormous hardware in *guessing the future*.
- **Indirect branches** (function pointers, vtables, switch tables) are harder to predict (the *target* varies) → branch-target buffers and, infamously, the substrate of **Spectre** speculation attacks (Module IX).
- **Applications:** every conditional, loop, function call, polymorphic dispatch, and system call.

---

### Interview Questions — Topic 34

#### EASY

##### Q34.1 — What's the difference between a conditional and an unconditional branch?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Unconditional** (JMP/CALL) always transfers control. **Conditional** (Jcc) transfers control only if a tested condition holds (flags or a register comparison); otherwise execution falls through to the next instruction.

##### Q34.2 — How does an `if (a > b)` typically become machine code in the flags model?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** A **CMP a, b** sets the flags, then a **conditional branch** (e.g., `JLE else_label` to skip the if-body, or `JG then_label`) tests those flags and branches accordingly. The comparison and the branch are two separate instructions sharing the flags.

#### MEDIUM

##### Q34.3 — Why did RISC-V choose compare-and-branch over condition-code flags?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** A condition-code register is a **global, implicit operand**: every flag-setting instruction writes it and every conditional branch reads it, creating hidden dependencies that **serialize execution and complicate out-of-order renaming** (the flags must be renamed and tracked, and "partial flag updates" cause stalls). RISC-V's **compare-and-branch** (`beq`, `blt`, …) folds the comparison into the branch using **explicit register operands and produces no global side-effect**, so there's no shared flag state to rename or serialize on — cleaner and friendlier to deep pipelines and superscalar/OoO implementations. The trade-off is occasionally needing an extra `slt` (set-less-than) for complex conditions and fewer reusable conditions, which RISC-V judged worth it for microarchitectural simplicity.

#### HARD

##### Q34.4 — Explain predication/conditional execution and when it beats a branch, including the interaction with branch prediction.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** **Predication** attaches a condition to an instruction so it either executes normally or is **nullified** (treated as a NOP) based on a flag/predicate — e.g., ARM A32 `MOVEQ`/`ADDNE`, or the portable **conditional move** `CMOV`/`CSEL` (`dst = cond ? a : b` with no branch). It converts a **control dependency** (a branch) into a **data dependency** (a select), **eliminating the branch entirely**. **When it wins:** for **short, hard-to-predict** if-then(-else) sequences. A normal branch costs **~0 cycles when predicted correctly** but a **full misprediction penalty (~10–20+ cycles on deep OoO cores)** when wrong; if a branch is essentially random (e.g., data-dependent, ~50% taken), it mispredicts half the time, and predication's cost — **executing both possibilities and selecting** (a few extra cycles of always-paid work, no control transfer) — is *lower and constant*. **When it loses:** for **well-predicted** branches (loops, biased conditions at >95% accuracy), the predictor makes the branch nearly free, while predication **always pays** to compute the not-taken path (wasted work, extra register pressure, longer dependency chains) — so a predictable branch beats predication. Also, predication **lengthens the critical path** (the select waits on both inputs and the condition) and consumes issue slots. **Net guidance:** compilers/JITs use **profile-guided heuristics** — predicate (CMOV/CSEL) unpredictable short branches; keep real branches for predictable or long ones. This is why `gcc/clang` sometimes emit `cmov` and sometimes a branch for the *same* C `?:`, depending on optimization flags and profiling. The deeper theme: predication trades **branch-misprediction risk** for **guaranteed redundant computation** — good only when the risk is high. (ARM's move from pervasive A32 predication to A64's narrow `CSEL` reflects exactly this: full predication wasted encoding bits and helped less than good prediction.)
- **Common mistake:** "Branchless is always faster." It's faster only when the branch is poorly predicted; predictable branches are nearly free and predication's always-paid cost loses.
- **Related:** Branch prediction and misprediction penalty (Module VII), CMOV/CSEL, Spectre and speculative execution (Module IX).

##### Further Reading — Topic 34
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 (control, branches, predication).
- RISC-V ISA spec (branch instructions, no condition codes); ARM ARM (condition codes, CSEL).
- Mano, *Computer System Architecture*, Ch. 8.

---

## 35. Stack Organization

### Concept Overview

#### Definition

A **stack** is a **LIFO (Last-In-First-Out)** storage region accessed through a **stack pointer (SP)** with two primitives — **PUSH** (add to top) and **POP** (remove from top). In a CPU it's a region of memory (the **memory stack**, the common case) or a small set of registers (a **register stack**), and it's the substrate for **expression evaluation, subroutine linkage, parameter passing, local variables, and recursion**.

#### Mechanism — PUSH/POP and stack growth

Most architectures grow the stack **downward** (toward lower addresses), with SP pointing at the current top:
```
PUSH X:   SP ← SP − w ;  M[SP] ← X        (decrement-then-store: "pre-decrement")
POP  X:   X ← M[SP]  ;  SP ← SP + w        (load-then-increment: "post-increment")
   (w = word size; exact pre/post convention varies by ISA — see autoincrement, Topic 29)

higher addresses
   ┌──────────┐
   │  ...      │
   │  old data │
   ├──────────┤ ← SP grows DOWN as you push
   │  pushed3  │ ← SP (top of stack)
   │  pushed2  │
   │  pushed1  │
   └──────────┘
lower addresses
```
> Growing **downward** is convention (lets the stack and the heap grow toward each other from opposite ends of the address space, maximizing the range before they collide). The PUSH/POP micro-operations are just the **autoincrement/autodecrement addressing modes** of Topic 29 applied to a dedicated SP.

#### Stack machines and Reverse Polish Notation (RPN / postfix)

A **stack (0-address) machine** (Topic 30) evaluates expressions in **postfix** form, where operators follow operands and **no parentheses are needed**. Worked evaluation of infix `(A + B) × (C − D)`:

1. **Infix → postfix:** `A B + C D − ×`.
2. **Stack evaluation** (operands push; an operator pops its operands and pushes the result):
```
token   action                         stack (top → right)
  A     push A                          A
  B     push B                          A B
  +     pop B,A; push A+B               (A+B)
  C     push C                          (A+B) C
  D     push D                          (A+B) C D
  −     pop D,C; push C−D               (A+B) (C−D)
  ×     pop both; push product          (A+B)(C−D)   ✓
```
The stack discipline makes evaluation **order explicit and parenthesis-free** — which is exactly why **calculators (HP RPN), the JVM, .NET CLR, and WebAssembly** use stack evaluation, and why the **x87 FPU** was a register *stack* (Topic 28). Postfix is also trivial to generate from a parse tree (post-order traversal), so compilers love it as an intermediate form.

#### Register stack vs memory stack

| | **Memory stack** | **Register stack** |
|---|---|---|
| Where | RAM, addressed by SP | dedicated registers (finite) |
| Size | large (limited by memory) | small/fixed (e.g., x87's 8) |
| Speed | slower (memory access) | faster (register access) |
| Overflow | stack overflow on collision with heap | spills to memory when full |
| Example | every modern call stack | x87 FP stack, SPARC register windows (variant) |

#### Real-world analogy

A stack is a **spring-loaded plate dispenser** in a cafeteria: you can only add (push) or take (pop) the **top** plate. Postfix evaluation is **doing arithmetic with this dispenser**: lay down numbers as plates; when you hit an operator, lift the top two plates, combine them, and set the single result back on top. No need to write down "which sub-result goes where" — the dispenser's order *is* the bookkeeping.

#### Trade-offs / applications

- **Simplicity & no addressing** (operands implicit) vs **serialization** (everything funnels through the top — hides parallelism, the reason hardware moved to registers, Topic 28).
- **Applications:** expression evaluation, the **call stack** (return addresses, parameters, locals, saved registers — Topic 36), recursion (Topic 36), interrupt state saving (Topic 37), and stack-based VMs/bytecode (Topic 28). Stack **overflow** (runaway recursion) and **underflow** are classic failure modes, and the call stack is the target of **buffer-overflow / return-address-smashing** security attacks (mitigated by stack canaries, ASLR, NX, shadow stacks).

---

### Interview Questions — Topic 35

#### EASY

##### Q35.1 — What does LIFO mean, and what two operations define a stack?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **LIFO = Last-In-First-Out** (the most recently added item is removed first). The defining operations are **PUSH** (add to top) and **POP** (remove from top), via a **stack pointer (SP)**.

##### Q35.2 — Convert infix `A + B * C` to postfix.
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** `A B C * +` (× binds tighter than +, so B×C is computed first; postfix needs no parentheses).

#### MEDIUM

##### Q35.3 — Evaluate the postfix `A B + C D − *` on a stack, showing the stack at each step (A=2,B=3,C=10,D=4).
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** push 2 → [2]; push 3 → [2,3]; `+` → pop 3,2 push 5 → [5]; push 10 → [5,10]; push 4 → [5,10,4]; `−` → pop 4,10 push 6 → [5,6]; `*` → pop 6,5 push 30 → [30]. Result **30** = (2+3)×(10−4) ✓.

##### Q35.4 — Why does the stack typically grow downward (toward lower addresses)?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** By convention, the **stack grows down from the top of the address space while the heap grows up from the bottom**, so the two dynamic regions expand **toward each other** and can use the entire gap between them before colliding — maximizing flexibility without pre-partitioning memory. SP is decremented on PUSH, incremented on POP. (The direction is a convention, not a law; a few systems differ, but down-growing is near-universal.)

#### HARD

##### Q35.5 — Why did hardware abandon stack machines for register machines, yet stacks remain central to *every* CPU? Reconcile this.
- **Difficulty:** Hard · **Time:** ~4 min
- **Answer:** Two different uses of "stack" are being conflated, and that's the key. **(1) The stack as the *computational model* (stack ISA)** — where ALU operands are implicitly the top-of-stack — was abandoned for *execution* because it **serializes computation through one location (TOS)**, hiding the instruction-level parallelism that register machines expose (any of N registers can be a source/destination, enabling independent operations and out-of-order scheduling — Topic 28). So **as the operand model**, registers won. **(2) The stack as a *memory-management discipline* (the call stack)** remains universal because the **LIFO nesting of function calls is a perfect match for a LIFO structure**: a function's activation record (return address, saved registers, locals, parameters) is born on call and dies on return in exactly LIFO order, and recursion/reentrancy *requires* this (each call gets its own frame — Topic 36). No register file is large enough to hold unbounded nested call state, so it spills to a memory stack. **Reconciliation:** modern CPUs are **register machines for computation** (fast, parallel) that **use a memory stack for control/storage management** (call frames, spills, interrupt state). The stack ISA lost the *arithmetic* battle but the stack *data structure* is indispensable for the call/return discipline — which is why even RISC-V (no flags, load-store, register-rich) still has an SP convention (`x2`) and a call stack. They're orthogonal roles that happen to share a name. (And stack VMs like the JVM/Wasm keep the stack *model* for portable bytecode, then JIT to register code — Topic 28 — using both senses at once.)
- **Common mistake:** Treating "stacks are obsolete in hardware" and "every program has a call stack" as contradictory. They refer to two different things.
- **Related:** ISA operand classification (Topic 28), subroutines & stack frames (Topic 36), interrupts (Topic 37), security (stack smashing).

##### Further Reading — Topic 35
- Mano, *Computer System Architecture*, Ch. 8 (stack organization, RPN).
- Aho et al., *Compilers* ("Dragon Book") — postfix, expression evaluation.
- System V ABI / ARM AAPCS (stack layout & growth direction).

---

## 36. Subroutines

### Concept Overview

#### Definition and the problem with BSA

A **subroutine** (function/procedure) is a reusable block of code invoked by a **CALL** and returned from by a **RET**. Module III's basic computer had **BSA** (Topic 23), which stored the return address in a **single fixed memory slot** at the subroutine's entry. That works for simple, flat programs but has a **fatal flaw: it cannot handle recursion or reentrancy** — a second (nested or recursive) call **overwrites** the single saved return address, losing the way back. The fix is the **stack** (Topic 35): save each return address on a LIFO stack so arbitrarily nested calls each preserve their own.

#### Stack-based call/return (the modern mechanism)

```
CALL target:   PUSH PC_next        ; save return address on the stack
               PC ← target
RET:           POP PC              ; restore return address from the stack
```
Because the stack is LIFO and call/return nest in LIFO order, **each active call has its own saved return address** — recursion and reentrancy just work. (On ARM/RISC-V, CALL puts the return address in a **link register** — `LR`/`x30`, `ra`/`x1` — and the *callee* pushes it only if it makes further calls; see "leaf functions" below.)

#### The stack frame (activation record) — what a call really builds

Each call creates a **stack frame** holding everything that call needs:
```
higher addresses
   ┌────────────────────────┐
   │ caller's frame ...       │
   ├────────────────────────┤
   │ arguments (beyond regs)  │  ← pushed by caller (per ABI)
   │ return address           │  ← pushed by CALL
   │ saved frame pointer (FP) │  ← old FP, so we can restore
   ├────────────────────────┤  ← FP (base of current frame)
   │ saved callee registers   │
   │ local variables          │
   │ temporaries / spills      │
   └────────────────────────┘  ← SP (top of stack)
lower addresses
```
- **Frame pointer (FP/BP):** a stable anchor to the frame base, so locals/args are accessed at fixed offsets (`[FP−8]`, `[FP+16]`) even as SP moves. (Optimizers can omit FP — "frame-pointer omission" — using SP-relative offsets to free a register, at the cost of harder debugging/unwinding.)

#### Calling conventions (the ABI contract)

A **calling convention** (part of the **ABI** — Application Binary Interface) standardizes *who does what* so separately-compiled functions interoperate:

| Concern | Typical resolution |
|---|---|
| **Parameter passing** | first few args in **registers** (fast), rest on stack (e.g., System V AMD64: RDI,RSI,RDX,RCX,R8,R9; ARM64: X0–X7) |
| **Return value** | in a register (RAX / X0) |
| **Caller-saved (volatile)** | caller must save these if it needs them across a call (callee may clobber) |
| **Callee-saved (non-volatile)** | callee must preserve/restore these if it uses them |
| **Stack alignment** | e.g., 16-byte alignment at call boundaries |
| **Return address** | on stack (x86) or link register (ARM/RISC-V) |

> **Caller-saved vs callee-saved** is a classic interview topic: it's a **division of responsibility to minimize total saves**. Registers a function uses only briefly are caller-saved (the caller saves only if it cares); registers expected to survive calls are callee-saved (the callee saves only the ones it actually uses). Getting this wrong corrupts state across calls — and matching it is *mandatory* for linking against precompiled libraries.

#### Leaf vs non-leaf functions (an optimization)

A **leaf function** (calls no other function) on ARM/RISC-V can **keep the return address in the link register and never touch the stack** for it — saving a push/pop pair. A **non-leaf** function must save the link register (since a nested CALL would overwrite it) onto the stack. This is why simple helper functions are cheaper than they look.

#### Recursion worked example — factorial(3) and the stack

```
fact(n): if n<=1 return 1; else return n * fact(n-1)

Call fact(3):
  push frame fact(3) [ret=main, n=3]      stack: [f3]
    needs fact(2):
  push frame fact(2) [ret=f3,  n=2]        stack: [f3][f2]
      needs fact(1):
  push frame fact(1) [ret=f2,  n=1]        stack: [f3][f2][f1]
        n<=1 → return 1                    pop f1  → [f3][f2]   (f2 resumes)
      f2: 2 * 1 = 2 → return 2             pop f2  → [f3]       (f3 resumes)
    f3: 3 * 2 = 6 → return 6               pop f3  → []          (main resumes)
  result = 6
```
**Each invocation has its own frame** (its own `n` and return address) stacked LIFO — *exactly* what BSA's single slot could not provide. This is why **recursion is impossible without a stack** (or equivalent), and why the depth of recursion is bounded by stack size (→ **stack overflow** on runaway/infinite recursion).

#### Real-world analogy

Subroutine calls are **a chef following a recipe that says "make the sauce (sub-recipe), then continue."** With BSA, there's **one sticky note** for "where was I?" — fine until the sauce recipe *also* says "make a sub-sauce," which would overwrite the note and strand the chef. The **stack of sticky notes** (call stack) fixes this: each nested task gets its own note, removed in reverse order as each task finishes. The stack frame is the **clipboard** each task carries with its own ingredients (locals) and "return to" note.

#### Trade-offs / applications

- **Stack-based calls** enable recursion/reentrancy and clean separate compilation, at the cost of memory traffic (frame setup/teardown) — mitigated by register-based argument passing, leaf-function optimization, and inlining (the compiler eliminating the call entirely for small/hot functions).
- **Applications:** literally every function call; recursion (tree/graph algorithms, parsers, divide-and-conquer); reentrant code (interrupts, threads); and the security-critical attack surface of **return-address overwrites** (buffer overflows → ROP), defended by **stack canaries, ASLR, NX/DEP, and hardware shadow stacks (Intel CET, ARM PAC/BTI)**.

---

### Interview Questions — Topic 36

#### EASY

##### Q36.1 — How do CALL and RET use the stack?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** **CALL** pushes the **return address** (address of the instruction after the call) onto the stack and sets PC to the target. **RET** pops that return address back into PC. The LIFO stack lets nested calls each preserve their own return address.

##### Q36.2 — What is a stack frame?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** The per-call region of the stack holding that invocation's state: return address, saved frame pointer, saved (callee) registers, local variables, temporaries, and (often) arguments. It's created on call and destroyed on return.

#### MEDIUM

##### Q36.3 — Why can BSA-style single-slot return-address saving not support recursion, and how does the stack fix it?
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** BSA stores the return address in **one fixed location** per subroutine. If the subroutine calls itself (recursion) or is re-entered (reentrancy), the **second call overwrites the first's saved return address**, so the first call can never return correctly. A **stack** saves each call's return address (and frame) on a **LIFO** structure, so **every active invocation keeps its own** return address; returns pop them in reverse order. Since call/return nest in LIFO order, the stack is the natural fit — enabling arbitrary recursion depth (bounded only by stack size).

##### Q36.4 — Explain caller-saved vs callee-saved registers and why both exist.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** The ABI partitions registers: **caller-saved (volatile)** registers may be freely clobbered by a called function, so if the *caller* has a live value there across a call, the **caller** must save/restore it; **callee-saved (non-volatile)** registers must be preserved by the called function, so if the *callee* wants to use one, the **callee** saves/restores it. Both exist to **minimize total save/restore work**: registers holding short-lived values are caller-saved (saved only when actually live across a call); registers expected to persist are callee-saved (saved only by functions that actually use them). It's a negotiated split that, on average, reduces memory traffic versus saving everything. Mismatching it corrupts state — which is why it's a rigid ABI contract for linking.

#### HARD

##### Q36.5 — Trace the stack for `fact(3)` and explain why recursion depth is bounded; then describe how tail-call optimization can remove the bound.
- **Difficulty:** Hard · **Time:** ~4–5 min
- **Answer:** **Trace** (frames pushed on the way down, popped on the way up):
  ```
  fact(3): frame[n=3, ret=caller]            push → [f3]
   → fact(2): frame[n=2, ret=f3]             push → [f3][f2]
    → fact(1): frame[n=1, ret=f2]            push → [f3][f2][f1]
       n<=1 → return 1                       pop  → [f3][f2]
    fact(2) computes 2*1=2 → return 2        pop  → [f3]
   fact(3) computes 3*2=6 → return 6         pop  → []
  ```
  Each call **allocates a new frame** (its own `n`, return address, saved registers), so memory used grows **linearly with recursion depth**. **Why bounded:** the stack is a finite memory region; each non-returning nested call consumes a frame, so depth is capped by `stack_size / frame_size`. Exceeding it is **stack overflow** (a crash, or on some systems a guard-page fault) — which is why naïve deep/infinite recursion fails and why iterative or explicitly-stack-managed versions exist for very deep recursions.
  **Tail-call optimization (TCO):** when a function's **last action is a call whose result it returns directly** (a *tail call*), the current frame is **no longer needed** after the call — so the compiler can **reuse the current frame** (overwrite it / jump instead of call) rather than allocating a new one. This turns tail recursion into a **loop using O(1) stack**, removing the depth bound. Classic example — rewrite factorial with an accumulator so the recursive call is in tail position:
  ```
  fact_tc(n, acc): if n<=1 return acc; else return fact_tc(n-1, n*acc)   // tail call
  ```
  Here each call's result *is* the next call's result (nothing to do after), so frames need not stack — a TCO-capable compiler executes it in constant stack space. **Caveats:** the call must be in **true tail position** (no pending work after it — `n * fact(n-1)` is *not* a tail call because the multiply happens after the return), and not all languages/compilers guarantee TCO (Scheme mandates it; C/C++ may do it under optimization but don't guarantee it; the JVM historically didn't). This is why functional languages emphasize tail recursion and why some recursive algorithms must be manually converted to iterative + explicit stack to avoid overflow. The deep point: **recursion's stack cost is a consequence of needing to "come back and do more"; eliminate the "more," and you eliminate the frame.**
- **Common mistake:** Calling `n * fact(n-1)` tail-recursive. The multiplication is pending *after* the recursive call returns, so the frame is still needed — it's *not* a tail call.
- **Related:** Stack organization (Topic 35), calling conventions/ABI, compiler optimization, interrupts (reentrancy, Topic 37).

##### Further Reading — Topic 36
- Mano, *Computer System Architecture*, Ch. 8 (subroutines).
- System V AMD64 ABI; ARM AAPCS64; RISC-V calling convention (caller/callee-saved, arg registers).
- Abelson & Sussman, *SICP*, Ch. 1 (recursion, iteration, tail calls).

---

## 37. Interrupts

### Concept Overview

#### Definition and motivation

An **interrupt** is a mechanism by which an event — a device needing service, an error, or a software request — **diverts the CPU from its current program to a handler (ISR, Interrupt Service Routine)**, then resumes the original program as if nothing happened. It generalizes Module III's interrupt cycle (Topic 24). The motivation is **responsiveness without wasted polling**: instead of the CPU repeatedly *asking* "is the disk done yet?" (busy-waiting, Module V's programmed I/O), the device **tells** the CPU when it's ready — freeing the CPU to do useful work meanwhile. Interrupts are the foundation of multitasking, I/O efficiency, timekeeping, and the OS itself.

#### Taxonomy (the standard classification)

| Category | Source | Examples | Synchronous? |
|---|---|---|---|
| **Hardware interrupt (IRQ)** | external device | keyboard, disk, NIC, timer | asynchronous (any time) |
| → **Maskable** | device, can be disabled | most peripherals | async |
| → **Non-maskable (NMI)** | critical, cannot be disabled | power failure, hardware fault, watchdog | async |
| **Software interrupt / trap** | an instruction | `INT n`, `SYSCALL` (system calls) | synchronous |
| **Exception / fault** | instruction execution error | divide-by-zero, page fault, invalid opcode | synchronous |

> Terminology varies (Intel: *interrupts* = async external, *exceptions* = sync from instructions, subdivided into **faults** (re-executable, e.g., page fault — fix and retry), **traps** (report after, e.g., breakpoint), **aborts** (unrecoverable)). The unifying idea: **an event redirects control to a handler.**

#### The interrupt-handling sequence (generalizing Topic 24)

```
1. Device/condition raises interrupt request (or instruction faults).
2. CPU FINISHES the current instruction (for precise interrupts), then checks at the cycle boundary.
3. If enabled (not masked) and high enough priority:
     a. Save processor state: PC (return address) and PSW/flags → onto the stack (or special regs).
     b. Disable further interrupts (or set priority mask) to control nesting.
     c. Determine the source and fetch the handler address from the INTERRUPT VECTOR TABLE.
     d. PC ← handler address  (jump to ISR).
4. ISR runs: save any additional registers it uses, service the device, clear the request, restore registers.
5. IRET (return-from-interrupt): restore PC and PSW/flags from the stack → resume the interrupted program, re-enabling interrupts.
```
```
 Program running ──┐
                   │ <interrupt!>
   finish instr ───┤
   save PC,PSW ────┤
   vector lookup ──┤
   ┌────────────── ▼ ──────────────┐
   │      Interrupt Service Routine  │
   │  (save regs, service, restore)  │
   └────────────── │ ───────────────┘
   IRET: restore PC,PSW
                   │
 Program resumes ◄─┘  (as if nothing happened)
```

#### Vectored vs polled interrupts

| | **Vectored** | **Polled (non-vectored)** |
|---|---|---|
| How handler is found | device supplies a **vector** → index into a table of ISR addresses | CPU jumps to one common handler that **polls** devices to find the source |
| Speed | fast (direct) | slow (sequential polling) |
| Hardware | interrupt controller (e.g., x86 APIC, ARM GIC) | simpler |
| Use | modern systems | simple/embedded |

The **interrupt vector table** (IVT) / **interrupt descriptor table** (IDT on x86) maps each interrupt number to its handler's address — the fast indirection that makes vectored interrupts O(1).

#### Priority, masking, and nesting

Multiple interrupts can occur; the system needs **priority** (service the most urgent first) and **masking** (temporarily ignore lower-priority ones). **Nested interrupts** let a higher-priority interrupt preempt a running lower-priority ISR (which is why ISRs save state on a stack — reentrancy, Topic 36). **Maskable** interrupts can be deferred via an enable flag (x86 IF, the `CLI`/`STI` instructions); **NMIs cannot** (reserved for events too critical to ignore). Priority schemes mirror bus arbitration (Topic 17): daisy-chain, or a programmable controller (APIC/GIC).

#### Precise vs imprecise interrupts (the pipelining/OoO crux)

This is *the* hard, modern part and a top interview discriminator. An interrupt/exception is **precise** if, when the handler runs, the architectural state is **exactly as if all instructions before the faulting one completed and none after it started** — a clean, well-defined boundary. It's **imprecise** if instructions around the fault are in indeterminate states (some later ones partly done, some earlier ones not retired).

- **Why it's hard:** in a **pipelined / out-of-order / superscalar** CPU (Module VII), many instructions are in flight simultaneously and may **complete out of program order**. If instruction *k* faults, instructions *k+1, k+2…* may have already computed results, and *k−1* may not have finished. Naïvely, state is a mess (imprecise) — and an OS *cannot* restart cleanly from imprecise state (it can't know what to re-execute), breaking page-fault handling, debugging, and virtualization.
- **The fix:** modern CPUs enforce **precise exceptions** via **in-order retirement (commit)** — out-of-order execution is allowed, but results are **retired to architectural state strictly in program order** through a **reorder buffer (ROB)** (Module VII). When instruction *k* faults, the CPU **lets all instructions before *k* retire, squashes *k* and everything after** (discarding their speculative results), and reports a precise boundary at *k*. This is **essential** for restartable faults (page faults must re-execute the faulting instruction after the OS maps the page) and is one of the main reasons the ROB exists. Some historical machines allowed imprecise interrupts for *some* exceptions (e.g., certain FP traps) for speed, requiring elaborate software fix-up — universally regretted.

#### Real-world analogy

An interrupt is a **phone call while you're cooking**. A maskable interrupt is a call you can let go to voicemail if you're at a delicate step (interrupts disabled); an NMI is the **smoke alarm** — you *must* respond. When you take the call, you **bookmark exactly where you were** (save PC/PSW), handle it (ISR), then **resume the recipe at the exact step** (IRET to precise state). *Precise* interrupts mean you can always resume cleanly; *imprecise* would be like returning to the kitchen unsure which steps you'd already done — a recipe for disaster (sometimes literally).

#### Trade-offs / applications

- **Interrupts vs polling:** interrupts free the CPU (no busy-wait) but add latency/overhead per event and complexity (reentrancy, priority); polling is simple and low-latency for very high-rate events (which is why high-performance NICs sometimes switch to polling under load — Linux NAPI — to avoid interrupt storms). The choice is workload-dependent (Module V).
- **Precise-exception cost:** in-order retirement and the ROB add hardware and constrain the OoO engine — the price of a clean software model. Worth it.
- **Applications:** all I/O (Module V), preemptive multitasking (timer interrupts drive the scheduler), system calls (software interrupts cross the user/kernel boundary), debugging (breakpoints = trap), virtual memory (page faults), and error handling. The interrupt mechanism is also the entry point for the **timer tick** that makes time-sharing possible — arguably the single feature that turned computers from batch machines into interactive ones.

---

### Interview Questions — Topic 37

#### EASY

##### Q37.1 — What is an interrupt, and why is it better than polling for most I/O?
- **Difficulty:** Easy · **Time:** ~1 min
- **Answer:** An interrupt is an event-driven diversion of the CPU to a handler (ISR), after which the original program resumes. It beats polling for most I/O because the CPU **does useful work instead of busy-waiting**, and the device **signals** when ready — no wasted cycles repeatedly checking. (Polling can win only for very high-rate events where interrupt overhead would dominate.)

##### Q37.2 — Maskable vs non-maskable interrupt?
- **Difficulty:** Easy · **Time:** ~30 sec
- **Answer:** **Maskable** interrupts can be temporarily disabled/ignored via an enable flag (e.g., x86 IF). **Non-maskable (NMI)** cannot be disabled — reserved for critical events (power failure, hardware error) that must always be handled.

#### MEDIUM

##### Q37.3 — Walk through what the CPU does from interrupt request to resuming the program.
- **Difficulty:** Medium · **Time:** ~2–3 min
- **Answer:** (1) Request raised; (2) CPU finishes the current instruction and checks at the boundary; (3) if enabled and high-priority enough: **save PC and PSW/flags** (to stack/special regs), **disable/adjust interrupt masking**, **look up the handler** via the **interrupt vector table** using the source's vector, and **jump to the ISR**; (4) the ISR saves any registers it uses, services the device, clears the request, restores; (5) **IRET** restores PC and PSW and resumes the interrupted program, re-enabling interrupts. The key is that saved state lets execution resume transparently.

##### Q37.4 — What is an interrupt vector table, and how does vectored beat polled dispatch?
- **Difficulty:** Medium · **Time:** ~2 min
- **Answer:** The **interrupt vector table** (x86 IDT) maps each interrupt number/vector to the **address of its ISR**. In **vectored** interrupts, the device/controller supplies a vector that **indexes directly** into this table → the CPU jumps straight to the right handler (O(1)). In **polled** dispatch, the CPU jumps to a single common handler that must **interrogate each device in turn** to find who interrupted (O(devices), slower). Vectored is standard on modern systems (with controllers like the APIC/GIC); polled is simpler and used in minimal embedded designs.

#### HARD

##### Q37.5 — Define precise interrupts and explain why out-of-order CPUs go to great lengths to provide them.
- **Difficulty:** Hard · **Time:** ~5 min
- **Answer:** An interrupt/exception is **precise** if, at the moment the handler begins, the architectural state reflects that **every instruction before the faulting one has fully completed, the faulting one and all after it have had no effect**, and the saved PC points exactly at the faulting (or next) instruction — a single, clean program-order boundary. **Why it's hard on OoO/superscalar cores:** such cores have **many instructions in flight, executing and completing out of program order** (Module VII). When instruction *k* raises an exception, later instructions (*k+1*, *k+2*, …) may have **already computed results** and earlier ones may **not yet have finished** — so the raw machine state is *imprecise* (a jumble). **Why precision is mandatory:** the OS/handler must be able to **resume or restart cleanly** — e.g., a **page fault** must, after the OS loads the page, **re-execute the exact faulting instruction**; a **debugger** breakpoint must show consistent state; **virtualization** must trap-and-emulate at clean boundaries. Imprecise state makes correct resumption impossible (you can't know what to redo). **How OoO cores deliver precision:** they **execute out of order but retire (commit) in order** using a **Reorder Buffer (ROB)** — instructions complete execution whenever their operands are ready, but their results are written to **architectural state strictly in program order**, only when they reach the head of the ROB. Speculative results sit in the ROB/physical registers, unobservable architecturally until commit. When instruction *k* (at the ROB head) carries an exception, the CPU: **(a)** has already let all instructions before *k* commit (so prior state is complete), **(b)** **flushes/squashes** *k* and everything after it in the ROB (discarding their speculative results — they never touched architectural state), and **(c)** reports a precise boundary at *k*, saving the correct PC. Thus the ROB + in-order retirement is *the* mechanism reconciling out-of-order *performance* with precise-exception *correctness* — one of the central inventions of modern microarchitecture (Smith & Pleszkun, 1985, formalized this). The cost — buffering all in-flight results and committing in order — is accepted precisely because a clean software fault model is non-negotiable for real operating systems. (A few legacy designs permitted imprecise FP exceptions for speed and required painful software reconstruction; the industry converged on precise.)
- **Common mistake:** Thinking out-of-order *completion* means out-of-order *state updates*. The trick is that **architectural commit stays in order** even though execution doesn't.
- **Related:** Reorder buffer, in-order retirement, speculation (Module VII); page faults & virtual memory (Module VI); Tomasulo + ROB (Module VII); Spectre (speculative state that *should* be unobservable but leaks via caches — Module IX).

##### Further Reading — Topic 37
- Smith & Pleszkun, "Implementation of Precise Interrupts in Pipelined Processors" (1985) — the foundational paper.
- Hennessy & Patterson, *A Quantitative Approach*, Ch. 3 (exceptions, ROB, speculation).
- Mano, *Computer System Architecture*, Ch. 5 & 11 (interrupt cycle, I/O interrupts); Intel SDM Vol. 3 (interrupts/exceptions, IDT).

---

## End of Module IV

You now have the **complete Instruction Set Architecture layer (Topics 28–37)**: the ISA as the permanent hardware/software contract (with the operand-location taxonomy and endianness); the full **addressing-mode** spectrum and effective-address computation; **instruction formats** across the 0/1/2/3-address machines (with the `(A+B)×(C+D)` worked comparison and expanding opcodes); the four operation classes — **data-transfer** (load-store principle, LEA), **arithmetic** (two overflow flags, ADC multi-precision), **logical** (SWAR bit-parallelism), and **program-control** (flags vs compare-and-branch, predication); **stack organization** (RPN evaluation, growth direction); proper **stack-based subroutines** that fix BSA's no-recursion flaw (frames, calling conventions, leaf functions, tail-call optimization); and **interrupts** culminating in the **precise-exception** problem that the reorder buffer exists to solve.

Module IV closes the "what the programmer sees" arc. Three hooks now planted for later modules: **(1)** load-store + flags-free design → why RISC pipelines cleanly (Modules VII–VIII); **(2)** branches & predication → branch prediction and control hazards (Module VII); **(3)** precise interrupts → the reorder buffer and in-order retirement at the heart of out-of-order execution (Module VII), and the speculative-state leakage of Spectre (Module IX).

**Up next:**

- **Module V — Input/Output Organization (Topics 38–45):** how the CPU actually talks to the outside world — **programmed I/O** (polling), **interrupt-driven I/O** (generalizing Topic 37), and **DMA** (offloading bulk transfer entirely), plus I/O interfaces and the **parallel vs serial** communication trade-off that explains why modern high-speed links (PCIe, USB, SATA) all went serial.

> *"A computer is a machine for managing interruptions."* — a working systems-programmer's adage. Having built the interrupt mechanism here, Module V puts it to work moving real data between a fast CPU and a slow, messy world.

---

## Navigation

| ◀ Previous | Up | Next ▶ |
|---|---|---|
| [Module III — Basic Computer Organization & Control](module-3-basic-computer-organization-and-control.md) | [Index](00-index.md) | [Module V — Input/Output Organization](module-5-input-output-organization.md) |
