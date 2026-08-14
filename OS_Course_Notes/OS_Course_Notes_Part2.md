# Operating Systems — Complete Course Notes & Interview Compendium
### Part 2 of a multi-part series · Memory Management & Virtual Memory

## Continuation (Part 2)

> **Scope of Part 2.** Everything about *memory*: why memory management exists at all, contiguous allocation and the fragmentation it breeds, the two great abstractions that replaced it — **paging** and **segmentation** — and the idea that ties them to the disk, **virtual memory** via **demand paging**. We work the page-replacement algorithms (FIFO, Optimal, LRU and its approximations) by hand, prove **Belady's anomaly** with an actual trace, grind through **TLB / Effective-Access-Time** and **address-translation** numericals the way an exam or GATE paper will demand, and close with **thrashing** and the **working-set model**. This part assumes Part 1 (processes, the address space, context switches, the kernel/user split) and builds directly on it.
>
> **Continuity note.** Part 1 ended at deadlocks. Nothing here repeats it. Where a memory concept leans on a Part-1 idea (e.g., the process address-space layout from §10, or mode switches from §7), I point back rather than re-explain.
>
> **Sources.** Same canon as Part 1: Silberschatz/Galvin/Gagne (*Operating System Concepts*), Tanenbaum (*Modern Operating Systems*), Arpaci-Dusseau (*OSTEP* — its "Virtualizing Memory" pieces are the clearest free treatment in existence), and Bryant & O'Hallaron (*CSAPP*, Ch. 9 on virtual memory is superb). Primary sources (Denning's working-set papers, Belady's 1969 anomaly paper, the Intel SDM, Linux kernel docs) are cited where a specific claim earns it. Facts are flagged apart from interpretation, and genuine debates are named as such.

---

## Table of Contents — Part 2

- [15. Memory Management — Foundations](#15-memory-management--foundations)
- [16. Contiguous Allocation & Fragmentation](#16-contiguous-allocation--fragmentation)
- [17. Paging](#17-paging)
- [18. Segmentation](#18-segmentation)
- [19. Virtual Memory](#19-virtual-memory)
- [20. Demand Paging](#20-demand-paging)
- [21. Page-Replacement Algorithms](#21-page-replacement-algorithms)
- [22. TLB, Effective Access Time & Address-Translation Numericals](#22-tlb-effective-access-time--address-translation-numericals)
- [23. Thrashing & the Working-Set Model](#23-thrashing--the-working-set-model)
- [Roadmap for Parts 3+](#roadmap-for-parts-3)

---

## 15. Memory Management — Foundations

### 15.1 The problem, from first principles

A CPU can only compute on data that lives in registers, and it loads those registers from **main memory** (RAM) by *address*. So every running program must have its code and data sitting in physical RAM at addresses the CPU can name. The instant you want **more than one** program resident at once — which multiprogramming (Part 1, §2) demanded so the CPU isn't idle during I/O — you collide with three brutal facts:

1. **RAM is finite and shared.** Two programs cannot both own the same physical byte. Someone must hand out non-overlapping regions and reclaim them on exit.
2. **Programs don't know where they'll land.** A compiler emits an instruction like `jmp 0x400` long before the OS decides whether the program loads at physical address 0, or 0x8000, or 0x40000000. The address the program *thinks* in must somehow be reconciled with the address the hardware *actually uses*.
3. **Programs must not be able to touch each other's memory.** A bug (or an attack) in program A that writes to program B's data, or to the kernel's, would destroy the isolation that makes a multi-user, multi-process system viable at all.

**Memory management is the OS subsystem (with heavy hardware help) that solves all three: allocation, address binding/relocation, and protection.** Every scheme in this part — contiguous partitions, paging, segmentation, virtual memory — is an answer to those three pressures, and each trades them off differently.

> **The one insight that unlocks everything below:** introduce a *level of indirection* between the addresses a program uses and the addresses the hardware uses. Call the program's addresses **logical** (or **virtual**) and the hardware's **physical**. A piece of hardware — the **Memory Management Unit (MMU)** — translates one to the other on *every single memory reference*, at hardware speed. Once you have that indirection, relocation becomes trivial (change the mapping, not the program), protection becomes enforceable (refuse illegal mappings), and — the grand prize — a program's logical address space can be *larger than physical RAM* (virtual memory). David Wheeler's adage fits perfectly: *"All problems in computer science can be solved by another level of indirection."* Memory management is the canonical proof.

### 15.2 Address binding: when does a name become a number?

A program's journey from source to execution offers three moments where a symbolic/logical address can be bound to a physical one:

| Binding time | Where it happens | Relocatable later? | Example |
|---|---|---|---|
| **Compile time** | Compiler picks absolute addresses | No — must recompile to move | MS-DOS `.COM` programs (loaded at fixed segment) |
| **Load time** | Loader fixes addresses when program is placed | Only by reloading | Classic relocatable code |
| **Execution time** | Address translated on every reference by the MMU | Yes — can move mid-run | All modern OSes (paging/segmentation) |

Execution-time binding is what every general-purpose OS uses, precisely because it permits a process to be swapped out and brought back at a *different* physical location, and because it is the foundation for paging. The cost is that you need the MMU in the loop on every access — which is why translation is done in hardware, not software.

### 15.3 Logical vs physical address space

- **Logical address** (a.k.a. *virtual address*): generated by the CPU as the program runs. The set of all logical addresses a process can generate is its **logical address space**.
- **Physical address**: the address presented to the RAM chips on the memory bus.
- The **MMU** maps the former to the latter at runtime.

The simplest possible MMU is a single **relocation (base) register**: physical = logical + base. Add a **limit register** and you get protection for free — the hardware checks `logical < limit` before adding the base, and traps otherwise. This base-and-limit scheme is the seed from which segmentation grows.

```
 CPU emits logical address L
            |
            v
   +-----------------+      L >= limit?  ---> TRAP (addressing error)
   |  limit register | --------------------\
   +-----------------+                      \
            |                                v
            |  L < limit                  to OS
            v
   +-----------------+
   |  base register  | ---> physical = base + L ---> to RAM
   +-----------------+
```

> **Note (why protection lives in hardware).** The base/limit check must run on *every* reference at memory-bus speed; a software check per access would be catastrophically slow. This is a recurring theme: the OS *sets the policy* (loads the base/limit, or the page-table pointer) in privileged mode, and the *hardware enforces it* on every access. Policy in software, mechanism in hardware.

### 15.4 Swapping — the crude predecessor of virtual memory

Before paging made it elegant, the way to run more processes than fit in RAM was **swapping**: copy an entire process's image out to a backing store (disk/swap area) to free its RAM, and copy it back later. It works, but the granularity is the *whole process*, so swap time is dominated by transfer cost (a 100 MB process at 50 MB/s = 2 s out + 2 s in = 4 s of pure overhead per swap). Swapping survives today only in a refined, page-granular form (we *page out* individual pages on demand — §20), and as the "swap space" that backs anonymous memory under pressure.

---

### 15.5 Interview questions — Memory Management Foundations

##### Easy

> **Q1. What is the difference between a logical and a physical address?** · *Easy · ~2 min*
>
> **Answer.** A logical (virtual) address is the address the CPU generates as a program executes — it lives in the program's own coordinate system and means nothing to the RAM chips directly. A physical address is the actual location on the memory bus. The MMU translates logical → physical on every access. In compile-time and load-time binding the two can coincide; in execution-time binding (every modern OS) they differ and the mapping can change while the process runs.

> **Q2. What does the MMU do?** · *Easy · ~2 min*
>
> **Answer.** The Memory Management Unit is the hardware that translates logical addresses to physical addresses on every memory reference, and enforces protection (raising a fault on illegal accesses). It is the piece that makes execution-time binding, relocation, and ultimately virtual memory possible at speed.

##### Medium

> **Q3. Why is execution-time address binding necessary for swapping and virtual memory?** · *Medium · ~4 min*
>
> **Answer.** Both features require a process to be moved — to a different physical location after a swap-in, or to have only *some* of its pages resident while the rest live on disk. If addresses were bound at compile or load time, the program would carry hardcoded physical addresses that break the moment it lands somewhere else. Execution-time binding defers the logical→physical decision to *each access*, performed by the MMU against a mapping the OS controls. The OS can therefore relocate the process (update the mapping) or leave pages absent (mark them invalid and fault them in) transparently to the program.

##### Hard

> **Q4. With only a base and a limit register, can you support more than relocation? What's the fundamental limitation that pushes designers toward paging/segmentation?** · *Hard · ~6 min*
>
> **Answer.** Base+limit gives you relocation (add base) and protection (check against limit) for a *single contiguous region* per process. That's the whole limitation: the process's memory must be **one contiguous physical block**. You cannot grow the heap and stack independently without reserving the worst-case gap between them; you cannot share a single physical copy of a library between two processes at different logical addresses; and you cannot place pieces of the process wherever free RAM happens to be — you need one hole big enough for everything, which breeds external fragmentation (§16). Segmentation generalizes base+limit to *several* contiguous regions (one per logical segment), and paging abandons contiguity entirely by chopping memory into fixed-size frames, which is what finally kills external fragmentation and enables fine-grained sharing and demand paging.

---

## 16. Contiguous Allocation & Fragmentation

### 16.1 The scheme

Give each process **one contiguous block** of physical RAM, tracked by its base and limit. The OS maintains a list of free **holes**. When a process of size *s* arrives, pick a hole ≥ *s*, carve off *s*, and return the remainder to the free list. On exit, the block becomes a hole again and is coalesced with adjacent holes.

The only interesting decision is **which hole to pick**, and the classic placement policies are:

| Policy | Rule | Tendency |
|---|---|---|
| **First Fit** | First hole large enough, scanning from the start | Fast; leaves debris near the front |
| **Next Fit** | Like first fit but resume scanning where you left off | Spreads usage; can be worse than first fit |
| **Best Fit** | Smallest hole that fits | Minimizes wasted bytes per allocation but **produces many tiny unusable slivers** |
| **Worst Fit** | Largest hole | Leaves large leftover holes; empirically poor |

> **Counter-intuitive but well-established result:** simulations (Knuth, *The Art of Computer Programming*, Vol. 1; and Wilson et al.'s 1995 allocator survey) consistently show **first fit and best fit outperform worst fit**, and first fit is often as good as best fit while being faster. "Best fit" sounds best and isn't — a classic interview trap.

### 16.2 The two fragmentations

This is the concept the whole section exists to teach, and it's tested constantly:

- **External fragmentation:** free memory exists in *total*, but it's scattered in pieces too small to satisfy a request. You have 100 MB free, but as ten 10 MB holes, and a 15 MB process can't be placed. The memory is wasted *outside* any allocation.
- **Internal fragmentation:** memory is allocated in fixed chunks larger than requested, and the unused tail *inside* the allocation is wasted. Ask for 5 KB, get a 4 KB-multiple of 8 KB, lose 3 KB *inside* the block.

```
EXTERNAL FRAGMENTATION (contiguous allocation)
+------+--------+------+--------+------+--------+
| P1   | hole   | P2   | hole   | P3   | hole   |   total holes = 30MB
| 20MB | 10MB   | 20MB | 8MB    | 20MB | 12MB   |   but no single 30MB hole
+------+--------+------+--------+------+--------+
  -> a 30MB process cannot be placed though 30MB is "free"

INTERNAL FRAGMENTATION (fixed-block allocation)
+-----------------------------+
|  requested 5KB  | wasted 3KB |   block size 8KB
+-----------------------------+
  -> 3KB lost INSIDE the block, unusable by anyone
```

**Contiguous allocation suffers external fragmentation; fixed-partition and paging schemes suffer internal fragmentation.** Paging trades the former for the latter deliberately, because internal fragmentation is *bounded* (at most one page per allocation) while external fragmentation is unbounded and unpredictable.

### 16.3 Compaction — and why it's a poor cure

You can defeat external fragmentation by **compaction**: slide all processes to one end of memory so the holes merge into one big hole. It works only with execution-time binding (you're physically moving processes), and it's *expensive* — it stops everything and copies large amounts of RAM. The 50-percent rule (Knuth) quantifies the disease: under first fit, for N allocated blocks, roughly 0.5N blocks are lost to fragmentation on average, so about one-third of memory can be wasted. Compaction treats the symptom periodically; paging cures the disease structurally.

### 16.4 Interview questions — Contiguous Allocation & Fragmentation

##### Easy

> **Q1. Define internal and external fragmentation in one sentence each.** · *Easy · ~2 min*
>
> **Answer.** Internal fragmentation is space wasted *inside* an allocated block because the block is larger than the request; external fragmentation is free space wasted *outside* allocations because it's split into pieces too small to use.

> **Q2. Which fragmentation does paging eliminate, and which does it introduce?** · *Easy · ~2 min*
>
> **Answer.** Paging eliminates **external** fragmentation (any free frame can hold any page — no contiguity needed) and introduces a bounded amount of **internal** fragmentation (the last page of a process is usually only partly used, wasting up to nearly one page).

##### Medium

> **Q3. First fit vs best fit — which would you choose and why?** · *Medium · ~4 min*
>
> **Answer.** First fit, in most cases. Best fit *sounds* optimal because it wastes the fewest bytes per individual allocation, but by always carving the snuggest hole it leaves behind a swarm of tiny slivers that can never be reused — and it's slower because it must scan the whole free list to find the smallest fit. First fit is faster (stops at the first adequate hole) and, per Knuth's simulations and decades of allocator research, yields comparable or better overall utilization. Worst fit is the genuinely bad one. The lesson: local optimality (smallest waste now) ≠ global optimality (best long-run utilization).

##### Hard

> **Q4. A system uses contiguous allocation. Memory holes (in order) are 100K, 500K, 200K, 300K, 600K. Processes of 212K, 417K, 112K, 426K arrive in that order. Where does each go under First Fit, Best Fit, and Worst Fit?** · *Hard · ~8 min*
>
> This is a GATE-style staple. Track the holes as each process is placed.
>
> **First Fit** (first hole that fits, top to bottom):
> - 212K → 500K hole (100K too small) → 500K becomes 288K. Holes: 100, **288**, 200, 300, 600.
> - 417K → 600K hole (100, 288, 200, 300 all too small) → 600 becomes 183. Holes: 100, 288, 200, 300, **183**.
> - 112K → 288K hole (100 too small) → 288 becomes 176. Holes: 100, **176**, 200, 300, 183.
> - 426K → no remaining hole ≥ 426 (max is 300) → **426K must wait / fails.**
>
> **Best Fit** (smallest adequate hole each time):
> - 212K → smallest hole ≥212 is 300K → 300 becomes 88. Holes: 100, 500, 200, **88**, 600.
> - 417K → smallest ≥417 is 500K → 500 becomes 83. Holes: 100, **83**, 200, 88, 600.
> - 112K → smallest ≥112 is 200K → 200 becomes 88. Holes: 100, 83, **88**, 88, 600.
> - 426K → smallest ≥426 is 600K → 600 becomes 174. **All four placed.** Holes: 100, 83, 88, 88, **174**.
>
> **Worst Fit** (largest hole each time):
> - 212K → largest is 600K → 600 becomes 388. Holes: 100, 500, 200, 300, **388**.
> - 417K → largest is 500K → 500 becomes 83. Holes: 100, **83**, 200, 300, 388.
> - 112K → largest is 388K → 388 becomes 276. Holes: 100, 83, 200, 300, **276**.
> - 426K → largest remaining is 300 → too small; no hole ≥426 → **426K fails.**
>
> **Verdict for this trace:** Best Fit places all four; First Fit and Worst Fit each strand the 426K process. This is the textbook case where Best Fit wins — but note it's *trace-dependent*; the general empirical result (First Fit ≈ Best Fit, both ≫ Worst Fit over many workloads) still holds. Always show the hole list evolving; that's where the marks (and interview credibility) are.
>
> **Common mistakes:** (a) not updating the hole sizes after each placement; (b) for Best/Worst fit, re-sorting mentally and losing track of which physical hole is which; (c) forgetting that a "fits" comparison is `hole ≥ request`, not strictly greater.

---

## 17. Paging

### 17.1 The core idea

Paging is the single most important memory-management idea in modern operating systems, and the insight is disarmingly simple: **stop insisting that a process occupy contiguous physical memory.** Chop the logical address space into fixed-size blocks called **pages**, chop physical memory into blocks of the *same* size called **frames**, and let *any* page map to *any* frame. The mapping is recorded in a per-process **page table**. Because any free frame works for any page, external fragmentation vanishes entirely — there are no "holes too small," because every hole is exactly one frame and every page needs exactly one frame.

Typical page size is **4 KB** (the x86 default since the 386, in 1985). Larger "huge pages" (2 MB, 1 GB on x86-64) exist to reduce translation overhead for big workloads — more on that under TLB (§22).

### 17.2 How an address is translated

A logical address under paging is split into two fields by simple bit-slicing — *no arithmetic*, just take the high bits as the page number and the low bits as the offset:

```
logical address (say 32 bits, page size 4KB = 2^12)
+---------------------------+------------------+
|   page number  p (20 bits)| offset d (12 bits)|
+---------------------------+------------------+
        |                            |
        |  index into page table     | copied unchanged
        v                            |
   +-----------+                     |
   | page table|  PTE[p] = frame f   |
   +-----------+                     |
        |                            |
        v                            v
   physical address = (f << 12) | d
   +---------------------------+------------------+
   |  frame number f           | offset d         |
   +---------------------------+------------------+
```

**Why the offset is copied unchanged:** pages and frames are the same size, so a byte at offset *d* within a page sits at offset *d* within whatever frame holds it. Only the *block* moves; the position inside the block is invariant. This is why page size must be a power of two — the split is a free bit-mask, costing nothing.

**Key sizing relations (memorize these — every numerical uses them):**
- Page size = 2^d bytes ⟹ offset is *d* bits.
- Logical address space = 2^m bytes ⟹ logical address is *m* bits, and page number is (m − d) bits, so there are 2^(m−d) pages.
- Physical address space = 2^n bytes ⟹ frame number is (n − d) bits, so there are 2^(n−d) frames.
- Number of entries in a single-level page table = number of pages = 2^(m−d).

### 17.3 The page table and the PTE

The page table maps page number → frame number, plus per-page control bits packed into each **Page Table Entry (PTE)**:

| PTE bit | Meaning |
|---|---|
| **Valid/Invalid (Present)** | Is this page currently in a frame? (Invalid ⟹ page fault — §20) |
| **Protection** (R/W/X) | Read/write/execute permissions; violation ⟹ protection fault |
| **User/Supervisor** | Can user mode touch this page, or kernel only? |
| **Dirty (Modified)** | Has the page been written since load? (Decides if it must be written back on eviction — §21) |
| **Accessed (Referenced)** | Has the page been used recently? (Drives LRU-approximation — §21) |
| **Frame number** | The physical frame this page maps to |

The page table lives in physical memory; a hardware register — the **Page Table Base Register (PTBR)**, called **CR3** on x86 — points at the current process's page table. A context switch (Part 1, §10) reloads CR3, which is exactly what swaps one process's address space for another's.

### 17.4 The problem paging *creates*, and the fixes

Paging is beautiful but expensive in two dimensions:

**(a) Speed: every reference now needs two memory accesses.** To read one byte, the MMU must first read the PTE from the page table (one memory access), then read the actual byte (a second). That doubles effective memory latency. **Fix:** the **TLB** — a small associative cache of recent page→frame translations, covered in depth in §22. With a high TLB hit rate, the page-table access is usually skipped.

**(b) Space: the page table can be enormous.** A 32-bit address space with 4 KB pages has 2^20 ≈ 1 million PTEs; at 4 bytes each that's **4 MB of page table per process**. For 64-bit address spaces a flat table is utterly impossible (2^52 entries). Three structural fixes:

- **Hierarchical (multi-level) page tables.** Page the page table itself. A 32-bit address splits into (10-bit outer index)(10-bit inner index)(12-bit offset): the outer table points to inner tables, and *inner tables for unused regions simply don't exist*. Since real processes use a tiny, clustered fraction of their address space, most inner tables are absent, slashing memory. x86-64 uses a **4-level** table (PML4 → PDPT → PD → PT), and recently a 5-level option for very large memories.

```
32-bit two-level translation (10/10/12)
 +--------+--------+------------+
 |  p1=10 |  p2=10 | offset=12  |
 +--------+--------+------------+
     |        |          |
     v        |          |
 +---------+  |          |
 | outer   |--+          |
 | (PD)    |  |          |
 +---------+  v          |
          +---------+    |
          | inner   |    |
          | (PT)    |----+--> frame f
          +---------+         physical = f:offset
```

- **Hashed page tables.** Hash the page number into a table of chains; common for address spaces > 32 bits (e.g., on some 64-bit architectures).
- **Inverted page table (IPT).** One entry *per physical frame*, not per virtual page — so its size is bounded by RAM, not by virtual-address-space size. Each entry holds ⟨pid, page-number⟩. Translation searches for the matching ⟨pid, p⟩ to find the frame index. This saves vast space (one table for the whole machine) but makes translation a *search* rather than an *index*, so a hash is added to make it fast, and sharing memory becomes awkward (a frame maps back to one ⟨pid,p⟩). The PowerPC and IA-64 used inverted tables.

### 17.5 Paging trade-offs

**Strengths:** no external fragmentation; simple, fast (bit-slice) translation; clean foundation for sharing (map the same frame into two page tables — shared libraries, COW from Part 1 §10), protection (per-page bits), and virtual memory (invalid PTEs that fault in from disk).

**Weaknesses / failure modes:** internal fragmentation (the last page is partly empty — average waste = half a page per process); page tables consume memory and must themselves be managed; translation overhead (mitigated by the TLB but never free); a TLB miss on a deep multi-level table costs several memory accesses (a *page-table walk*).

### 17.6 Interview questions — Paging

##### Easy

> **Q1. What is a page, a frame, and a page table?** · *Easy · ~2 min*
>
> **Answer.** A *page* is a fixed-size block of the logical address space; a *frame* is a same-size block of physical memory; the *page table* is the per-process structure mapping each page number to the frame that currently holds it (plus control bits). Pages and frames being equal in size is what lets translation copy the offset unchanged.

> **Q2. Does paging cause internal or external fragmentation?** · *Easy · ~2 min*
>
> **Answer.** Internal only. Any free frame fits any page, so there are no unusable external holes; but a process's final page is usually only partly filled, wasting up to (page size − 1) bytes inside that frame — on average about half a page per process.

##### Medium

> **Q3. Why does paging double the number of memory accesses, and how is that fixed?** · *Medium · ~4 min*
>
> **Answer.** Without help, each logical access requires reading the PTE from the in-memory page table (access 1) and then the actual datum (access 2). The fix is the **TLB**, a small fully/highly-associative cache holding recent page→frame mappings. On a TLB *hit*, translation is essentially free and only the data access remains; the page-table read happens only on a TLB *miss*. With hit rates of 99%+ (typical, thanks to locality), the average is close to one access. See §22 for the EAT arithmetic.

> **Q4. Why use a multi-level page table instead of a single flat one?** · *Medium · ~5 min*
>
> **Answer.** A flat table needs one entry per page of the *entire* address space, allocated whether or not the process uses that region — 4 MB per process for 32-bit/4 KB, and astronomically impossible for 64-bit. Real processes use a small, clustered slice of their address space (code low, stack high, a big unused gap between). A multi-level table only allocates *inner* tables for regions actually touched; the outer table's entries for untouched regions are simply marked absent, so the unused gap costs nothing. The price is more memory accesses per translation on a TLB miss (one per level — the "page-table walk"), which is why deep tables lean heavily on the TLB.

##### Hard

> **Q5. Compare hierarchical, hashed, and inverted page tables. When is each appropriate?** · *Hard · ~7 min*
>
> **Answer.**
> - **Hierarchical:** index-based (fast), space-efficient when the address space is sparse and *clustered*; cost grows with the number of levels (deeper = more walk steps). Ideal and dominant for 32- and 64-bit general-purpose CPUs (x86-64's 4/5 levels).
> - **Hashed:** the page number is hashed into a bucket chain. Handles large, *sparse, scattered* address spaces well (no requirement that usage be clustered), but collisions add chain-walk variability and it's less cache-friendly. Used on some 64-bit RISC designs.
> - **Inverted:** one entry per *physical frame*, so total size is bounded by RAM regardless of how many processes or how large their virtual spaces — a huge space win on machines with many processes. The cost: translation becomes a search keyed by ⟨pid, page⟩ (made tractable with a hash), and *shared memory is hard* because each frame records a single ⟨pid,page⟩ owner. Used by PowerPC, IA-64.
>
> **The trade-off in one line:** hierarchical optimizes the common clustered case with index speed; inverted optimizes total memory at the cost of search and sharing; hashed handles scatter at the cost of cache behavior.

> **Q6. A process has logical address space 2^32 bytes, page size 4 KB, and each PTE is 4 bytes. (a) How big is a single-level page table? (b) If we use two-level paging with a 4 KB page-table page, how many bits index each level?** · *Hard · ~6 min*
>
> **Answer.**
> (a) Offset = log2(4 KB) = 12 bits ⟹ page number = 32 − 12 = 20 bits ⟹ 2^20 = 1,048,576 PTEs × 4 B = **4 MB** per process.
> (b) An inner page-table page is 4 KB and holds 4 KB / 4 B = 1024 = 2^10 PTEs ⟹ the inner index is **10 bits**. That leaves 20 − 10 = **10 bits** for the outer index. So the split is **10 / 10 / 12** — the classic 32-bit two-level layout. The outer table also has 2^10 entries × 4 B = 4 KB, conveniently one page itself.
>
> **Common mistakes:** confusing *number of pages* (2^20) with *page size*; forgetting that the inner table's entry count is set by (page size / PTE size); and reporting the table size in entries instead of bytes.

---

## 18. Segmentation

### 18.1 The idea, and the human reason for it

Paging is invisible to the programmer — the address space is one flat 0..2^m run of bytes, sliced arbitrarily into pages that ignore where code ends and data begins. **Segmentation** takes the opposite stance: it makes memory match the *programmer's mental model*. A program isn't a flat array of bytes; it's a collection of logically distinct units — a code segment, a global-data segment, a heap, a stack, a symbol table, each library. Segmentation gives each its own variable-length segment with its own base and limit.

A logical address under pure segmentation is a pair **⟨segment number s, offset d⟩**. The MMU looks up segment *s* in the **segment table** to get its base and limit, checks `d < limit`, and computes `physical = base + d`:

```
 logical address  <s, d>
        |   \
        |    \  d
        v     \
   +-------------+
   | segment tbl |   STBR -> table base
   | s: base,lim |
   +-------------+
        |  base, limit
        v
   d < limit ?  --no--> TRAP (segmentation fault)
        | yes
        v
   physical = base + d
```

Notice this is just **base+limit (§15.3) replicated per segment**. Segmentation is the natural generalization of the single relocation/limit register to several regions.

### 18.2 Why segmentation matters even though pure segmentation died

Pure segmentation has a fatal flaw — segments are *variable-length* and contiguous, so it reintroduces **external fragmentation**, the exact disease paging cured. That's why no mainstream OS uses pure segmentation today. But the *concept* survives and matters for three reasons:

1. **Protection and sharing are naturally per-segment.** Marking the code segment read-only/execute and sharing it between processes is semantically clean — you're sharing a *logical unit*, not an arbitrary page boundary. The very word "**segmentation fault**" — the error every C programmer meets — is a fossil of this model: it means an access violated a segment's bounds/permissions.
2. **x86 was segmented to its core.** The 8086 used segment registers (CS, DS, SS, ES) because 16-bit registers couldn't address more than 64 KB; segments extended the reach. The 80386 introduced **segmentation + paging combined** (segment → linear address → paging → physical), the model that defined PC memory for decades. (In x86-64 long mode, segmentation is largely neutered — most segment bases are forced to 0 — and paging does the real work, an interesting case of one abstraction quietly winning.)
3. **Segmented paging** — the hybrid — is the practical synthesis: divide the address space into segments for the *logical/protection* benefits, then **page each segment** so the underlying allocation is frame-based and free of external fragmentation. This is the model the 386 popularized.

### 18.3 Paging vs Segmentation — the comparison table interviewers love

| Aspect | Paging | Segmentation |
|---|---|---|
| **Block size** | Fixed (page = frame) | Variable (logical unit) |
| **Address form** | Single number, bit-sliced into ⟨page, offset⟩ | Pair ⟨segment, offset⟩ |
| **Visible to programmer?** | No (transparent, flat) | Yes (reflects program structure) |
| **External fragmentation** | None | **Yes** (variable-length blocks) |
| **Internal fragmentation** | Yes (last page partial) | None (segments sized to need) |
| **Sharing / protection** | Per page (boundaries arbitrary) | Per segment (matches logical units — cleaner) |
| **Table** | Page table (large, indexed) | Segment table (small — one per segment) |
| **Translation** | page→frame via index | base+limit, with bounds check |
| **Used today** | Universally | Only as segmented-paging / vestigial in x86-64 |

> **Interview tell:** the crisp one-liner is *"paging splits by size (transparent, fixed blocks, no external fragmentation but internal); segmentation splits by meaning (programmer-visible, variable blocks, external fragmentation but cleaner sharing/protection); modern systems combine them — segment for logic, page for allocation."*

### 18.4 Interview questions — Segmentation

##### Easy

> **Q1. What is a segment, and what does a logical address look like under segmentation?** · *Easy · ~2 min*
>
> **Answer.** A segment is a variable-length, logically coherent region of a program (code, data, stack, heap, a library). A segmented logical address is a pair ⟨segment number, offset within segment⟩; the segment table supplies the segment's base and limit, the hardware checks the offset against the limit, and adds the base to get the physical (or linear) address.

> **Q2. What does "segmentation fault" actually refer to?** · *Easy · ~2 min*
>
> **Answer.** Historically, an access whose offset exceeded a segment's limit or violated its permissions — the hardware bounds/permission check failing. On modern paged systems the term is inherited: the OS reports SIGSEGV when a process touches an address that is unmapped or for which it lacks permission (e.g., dereferencing NULL or a wild pointer). The name is a fossil from segmented architectures.

##### Medium

> **Q3. Why did pure segmentation lose to paging?** · *Medium · ~4 min*
>
> **Answer.** Because segments are variable-length and contiguous, segmentation suffers **external fragmentation** — exactly the problem paging was invented to eliminate. Over time, free memory fragments into holes that don't fit the next segment, forcing compaction or refusal. Paging's fixed blocks make any frame usable for any page, so external fragmentation is structurally impossible. Segmentation's *advantages* (logical structure, per-segment protection/sharing) were preserved by combining it with paging rather than using it alone.

##### Hard

> **Q4. Describe segmented paging and explain precisely what each level buys you.** · *Hard · ~6 min*
>
> **Answer.** In segmented paging the logical address is ⟨segment, offset⟩; the segment table entry, instead of a physical base, points to a **per-segment page table**. The offset is then split into ⟨page, page-offset⟩ and translated through that page table to a frame. So the flow is: segment number → segment's page table → page → frame → physical.
> - The **segmentation layer** buys logical structure and clean per-segment protection/sharing (each segment carries its own permissions and can be a sharing unit), and lets each segment grow independently.
> - The **paging layer** buys freedom from external fragmentation (segments are stored as scattered frames, not one contiguous block) and enables demand paging of segment contents.
> The cost is translation depth — more table lookups — again mitigated by the TLB. This hybrid is what the Intel 80386 introduced and what dominated PCs; x86-64 keeps the mechanism but flattens segmentation to near-no-op, letting paging carry the load.

---

## 19. Virtual Memory

### 19.1 The grand idea

Everything so far assumed a process's pages all live in RAM while it runs. **Virtual memory** breaks that assumption and, in doing so, delivers the most consequential abstraction in operating systems: **a process can have a logical address space larger than physical RAM, with only the actively-used portion resident and the rest parked on disk, faulted in on demand.**

The enabling observation is the **principle of locality** (Denning, 1968–70): programs don't touch their whole address space uniformly; over any short interval they cluster references in a small *working set* of pages — loops re-execute the same code, data structures are accessed near recently-accessed elements. **Temporal locality** (a byte used now is likely used again soon) and **spatial locality** (neighbors of a used byte are likely used soon) together mean that keeping just the working set in RAM suffices to run with few faults, even if the full address space dwarfs RAM.

> **Why this is revolutionary.** Before virtual memory, a program that didn't fit in RAM either couldn't run or had to be manually carved into **overlays** — the programmer explicitly choreographed which pieces shared the same memory at different times. This was error-prone drudgery. Virtual memory automated overlays into invisibility. Fotheringham's 1961 Atlas machine and the Atlas "one-level store" pioneered it; by the 1970s it was standard. As Denning put it, virtual memory let programmers *"act as though the machine they were programming had a much larger memory."*

### 19.2 The mechanism in one paragraph

Each PTE has a **valid/present** bit. Pages currently in RAM have valid=1 and a real frame number; pages residing on disk (or never yet touched) have valid=0. When the CPU references a page whose PTE is invalid, the MMU raises a **page fault** — a trap into the OS (Part 1, §8). The OS finds the page on the backing store, loads it into a free frame (evicting another page if none is free — §21), updates the PTE to valid, and restarts the faulting instruction. The instruction now succeeds as if the page had been there all along. The whole dance is invisible to the program.

### 19.3 Virtual vs Physical memory — comparison

| Aspect | Virtual (logical) memory | Physical memory (RAM) |
|---|---|---|
| **What it is** | The address space a process *sees* | The actual RAM hardware |
| **Size** | Can exceed RAM (bounded by address bits + backing store) | Fixed by installed DRAM |
| **Per-process** | Each process has its own | One, shared by all via mappings |
| **Backed by** | RAM (resident pages) + disk (swapped/file-backed pages) | Itself |
| **Managed via** | Page tables + page faults | Frame allocator |
| **Contiguity** | Appears contiguous to the program | Scattered frames |

### 19.4 What virtual memory buys beyond "bigger than RAM"

This is under-appreciated and a great interview differentiator. Virtual memory's indirection enables, almost for free:

- **Copy-on-write (COW)** — Part 1, §10: `fork()` shares frames read-only and copies only on write. Pure VM mechanism.
- **Memory-mapped files (`mmap`)**: map a file's bytes directly into the address space; reads/writes become page faults that the OS serves from the file. This unifies file I/O and memory access.
- **Shared memory & shared libraries**: map one physical copy of `libc` into every process's address space at (possibly different) virtual addresses.
- **Demand-zero pages**: the BSS / freshly-`malloc`'d memory maps to a single shared zero frame, copied only when written — so allocating 1 GB you don't touch costs almost nothing.
- **Lazy loading**: a program's pages load only as execution reaches them, so startup touches only the entry path.

### 19.5 Interview questions — Virtual Memory

##### Easy

> **Q1. What is virtual memory in one sentence?** · *Easy · ~2 min*
>
> **Answer.** A technique that lets a process use a logical address space larger than physical RAM by keeping only the actively-used pages resident and faulting the rest in from disk on demand, transparently to the program.

> **Q2. What property of programs makes virtual memory practical?** · *Easy · ~2 min*
>
> **Answer.** Locality of reference — programs concentrate their accesses on a small working set of pages over any short interval (temporal + spatial locality), so keeping just that set in RAM yields few faults even when the full address space far exceeds memory.

##### Medium

> **Q3. How does a page fault get resolved, step by step?** · *Medium · ~5 min*
>
> **Answer.** (1) CPU references a page whose PTE has valid=0; the MMU raises a page-fault trap. (2) The OS handler checks whether the reference is legal (within a mapped region with proper permissions) — if not, it's a real fault → SIGSEGV. (3) If legal, find a free frame (or evict a victim via the replacement algorithm, writing it back if dirty). (4) Schedule a disk read to bring the page into the frame; the process blocks meanwhile and the CPU runs someone else. (5) On I/O completion, update the PTE (valid=1, frame number, permissions) and the TLB. (6) Restart the faulting instruction, which now completes normally.

##### Hard

> **Q4. Name three OS features that are really just virtual-memory mechanisms in disguise, and explain one in detail.** · *Hard · ~6 min*
>
> **Answer.** Copy-on-write `fork()`, memory-mapped files (`mmap`), and shared libraries / demand-zero allocation are all VM mechanisms.
> Detailing **COW**: on `fork()`, instead of copying the parent's pages, the kernel maps the same physical frames into both parent and child page tables, marks every shared writable page **read-only** in both, and flags it COW. As long as both only read, they share one physical copy — `fork()` is nearly free. When either writes, the MMU traps (write to read-only page); the handler recognizes the COW flag, allocates a fresh frame, copies the page, makes it writable in the writer's table, and resumes. Pages never written are never duplicated. This turns the historically expensive `fork` into an O(page-table) operation and is why `fork`+`exec` is cheap even for huge processes — the address space is discarded by `exec` before most copies would ever happen.

---

## 20. Demand Paging

### 20.1 Definition and the laziness principle

**Demand paging** is the policy of bringing a page into memory **only when it is referenced**, never speculatively. It's the concrete implementation of virtual memory. The governing principle is *laziness*: do no work until forced to. A program starts with *no* pages resident (**pure demand paging**) — even the first instruction fetch faults — and the resident set grows organically as execution touches pages. The alternative, **prepaging** (loading pages you predict will be needed), risks wasting I/O on pages never used; most systems do mostly demand paging with light prefetching heuristics (e.g., readahead for sequential file access).

### 20.2 The page-fault path, and why a faulting instruction must be *restartable*

When a referenced page is absent, the hardware faults *mid-instruction* and the OS must, after fetching the page, **restart the instruction from the beginning**. This imposes a subtle hardware requirement: instructions must be restartable even if they had partial side effects. The classic horror case is a `MOV` that auto-increments a register and crosses a page boundary, faulting on the second page after already modifying the register or partially writing the first. CPUs handle this either by checking all touched pages before any modification, or by saving enough microarchitectural state to undo/redo. This is a real constraint that shaped instruction-set design — a great "deep hardware" interview point.

```
Reference page  --> PTE valid? --yes--> access proceeds (fast path)
       |                  
       no (page fault trap)
       v
  OS: legal reference?  --no--> SIGSEGV (terminate)
       | yes
       v
  free frame?  --no--> run page-replacement: pick victim,
       |                 if dirty write it back to disk,
       | yes             invalidate victim's PTE
       v
  read needed page from backing store into frame  (process BLOCKED on I/O)
       v
  update PTE (valid=1, frame, perms), update TLB
       v
  RESTART the faulting instruction  (now succeeds)
```

### 20.3 Effective Access Time (EAT) under demand paging

This is a guaranteed numerical. Let:
- *ma* = memory access time (e.g., 200 ns),
- *p* = page-fault rate (probability a reference faults),
- *page-fault service time* = time to handle a fault (disk I/O dominated, e.g., 8 ms = 8,000,000 ns).

Then:
```
EAT = (1 − p) × ma  +  p × (page-fault service time)
```

**Worked example.** ma = 200 ns, fault service = 8 ms = 8,000,000 ns.
- If p = 0 (no faults): EAT = 200 ns.
- If p = 0.001 (1 fault per 1000 accesses):
  EAT = 0.999 × 200 + 0.001 × 8,000,000 = 199.8 + 8000 = **8199.8 ns** — a **40× slowdown** from a mere 0.1% fault rate.
- To keep slowdown under 10% (EAT ≤ 220 ns): 220 ≥ 200 + p × 8,000,000 ⟹ p ≤ 20 / 8,000,000 = **0.0000025**, i.e. **fewer than one fault per 400,000 accesses**.

> **The lesson interviewers want:** because disk service is ~40,000× slower than RAM, the page-fault rate must be *extraordinarily* low for demand paging to perform well. This is the entire justification for caring about (a) good page-replacement algorithms and (b) avoiding thrashing (§23). The arithmetic also explains why SSDs and especially persistent memory change the calculus — a 50 µs SSD fault is 160× cheaper than an 8 ms disk fault, relaxing the required hit rate dramatically.

### 20.4 Interview questions — Demand Paging

##### Easy

> **Q1. What is demand paging?** · *Easy · ~2 min*
>
> **Answer.** Loading a page into RAM only when it is actually referenced (signaled by a page fault), rather than loading the whole program up front. It's the mechanism that realizes virtual memory; pure demand paging starts a process with no resident pages at all.

> **Q2. What is a page fault?** · *Easy · ~2 min*
>
> **Answer.** A trap raised by the MMU when a process references a page whose PTE is marked invalid/not-present. If the reference is legal, the OS fetches the page from disk into a frame, updates the PTE, and restarts the instruction; if illegal, it delivers a fault (SIGSEGV). Note: not every page fault is an error — most are the normal way absent pages get loaded.

##### Medium

> **Q3. Compute EAT given memory access 100 ns, fault service 10 ms, fault rate 1 in 10,000.** · *Medium · ~4 min*
>
> **Answer.** p = 1/10,000 = 0.0001; fault service = 10 ms = 10,000,000 ns.
> EAT = (1 − 0.0001) × 100 + 0.0001 × 10,000,000 = 99.99 + 1000 = **1099.99 ns** ≈ 1100 ns — an **11× slowdown** versus the 100 ns no-fault baseline, from one fault in ten thousand. Reinforces how punishing disk latency is.

##### Hard

> **Q4. Why must the hardware guarantee instruction restartability for demand paging, and give a concrete instruction that makes this hard?** · *Hard · ~6 min*
>
> **Answer.** A page fault can occur partway through executing a single instruction — for example, after the instruction has already read its operands or modified a register, but before it completes — because the page it needs next isn't resident. After the OS pages it in, it must re-execute the instruction from scratch, so any partial side effects must be either prevented or undone; otherwise the re-execution would double them. A hard case is a block-move or string instruction (e.g., x86 `MOVS`/`REP MOVS`, or a `MOV` with auto-increment addressing) that spans two pages and updates index/count registers as it goes: if it faults on the second page after partially writing the destination and bumping the pointers, naive restart would re-copy and re-increment. CPUs solve this by either pre-checking that all pages an instruction will touch are present before committing any change, or by maintaining restart state that lets the instruction resume/redo cleanly. The requirement genuinely constrained ISA design — some early machines had instructions that were simply not safely restartable, which complicated their virtual-memory support.

---

## 21. Page-Replacement Algorithms

### 21.1 The problem

When a page fault occurs and **no free frame exists**, the OS must evict a resident page to make room. *Which* page it evicts is the **page-replacement algorithm**, and the choice matters enormously because (per §20's EAT arithmetic) every avoidable fault costs ~8 ms. The goal is to evict the page **least likely to be needed soon** — a prediction problem. We measure algorithms by **page-fault count** on a given **reference string** (the sequence of page numbers a process touches).

If the victim page is **dirty** (modified bit set), it must first be written back to disk before its frame is reused; a clean page can be discarded instantly because its disk copy is still current. This is why the dirty bit (§17.3) exists — it halves the average eviction cost.

We'll trace every algorithm on the canonical Silberschatz reference string with **3 frames**:

```
reference string:  7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1
```

### 21.2 FIFO — First-In, First-Out

**Idea:** evict the page that has been in memory longest (a simple queue). **Intuition:** old pages are probably done. **Reality:** "oldest" is a poor proxy for "least useful" — a heavily-used page that loaded early gets evicted despite constant use.

**Dry run (3 frames), `*` marks a fault:**

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
|-----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| f0  | 7 | 7 | 7 | 2 | 2 | 2 | 2 | 4 | 4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 7 |
| f1  |   | 0 | 0 | 0 | 0 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 1 | 1 | 1 | 1 | 1 | 0 | 0 |
| f2  |   |   | 1 | 1 | 1 | 1 | 0 | 0 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 1 |
| flt | * | * | * | * |   | * | * | * | * | * | * |   |   | * | * |   |   | * | * | * |

**Total: 15 faults.**

**FIFO's fatal flaw — Belady's anomaly:** for FIFO, *adding more frames can increase faults* — a deeply counter-intuitive result. Demonstrated below (§21.6). This alone disqualifies FIFO for serious use, but it's beloved in exams precisely because of the anomaly.

### 21.3 Optimal (OPT / MIN / Belady's algorithm)

**Idea:** evict the page that will **not be used for the longest time in the future**. Proven optimal (Belady, 1966) — it yields the minimum possible faults. **Catch:** it requires knowing the future, so it's **unimplementable** in practice. Its value is as a **benchmark**: how close does a real algorithm get to OPT?

**Dry run (3 frames):**

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
|-----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| f0  | 7 | 7 | 7 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 7 | 7 | 7 |
| f1  |   | 0 | 0 | 0 | 0 | 0 | 0 | 4 | 4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| f2  |   |   | 1 | 1 | 1 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| flt | * | * | * | * |   | * |   | * |   |   | * |   |   | * |   |   |   | * |   |   |

**Total: 9 faults** — the floor for this string. (E.g., at ref 2 we evict 7, because 7 isn't needed again until the very end, the farthest future use.)

### 21.4 LRU — Least Recently Used

**Idea:** approximate OPT by looking *backward* instead of forward — evict the page **least recently used**, betting (via temporal locality) that the recent past predicts the near future. This is the workhorse approximation: in practice LRU's fault count is usually close to OPT.

**Dry run (3 frames):**

| Ref | 7 | 0 | 1 | 2 | 0 | 3 | 0 | 4 | 2 | 3 | 0 | 3 | 2 | 1 | 2 | 0 | 1 | 7 | 0 | 1 |
|-----|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| f0  | 7 | 7 | 7 | 2 | 2 | 2 | 2 | 4 | 4 | 4 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| f1  |   | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 3 | 3 | 3 | 3 | 3 | 0 | 0 | 0 | 0 | 0 |
| f2  |   |   | 1 | 1 | 1 | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 2 | 7 | 7 | 7 |
| flt | * | * | * | * |   | * |   | * | * | * | * |   |   | * |   | * |   | * |   |   |

**Total: 12 faults** — better than FIFO (15), worse than OPT (9). Squarely in between, as expected.

**The implementation problem with LRU:** doing it *exactly* requires recording the time of every access — either a counter written to the PTE on each reference (a memory write per access — ruinous) or a stack of pages reordered on each access. Both are too expensive in hardware for every reference. So real systems use **approximations**.

### 21.5 LRU approximations — what real kernels actually do

- **Reference (accessed) bit:** hardware sets a per-page bit on access. The OS periodically clears all of them; pages with the bit still 0 haven't been used in the last interval → good eviction candidates. Cheap, coarse.
- **Second-Chance (Clock) algorithm:** FIFO, but before evicting the head, check its reference bit. If 1, clear it and move the page to the back (give it a "second chance"); if 0, evict it. Arranged as a circular buffer with a "clock hand," this is *the* classic practical algorithm — it approximates LRU at FIFO-like cost. Linux and many kernels use enhanced clock variants.

```
CLOCK / Second-Chance
        hand
         |
         v
   [P1:0]-->[P2:1]-->[P3:1]-->[P4:0]-->(back to P1)
   evict P1 (bit 0).  If P1 had been 1: clear to 0, advance hand, repeat.
```

- **Enhanced second-chance:** consider the (reference, dirty) pair as a 2-bit class — prefer evicting (0,0) "not used, clean" over (0,1) "not used but dirty" (saves a write-back), etc.
- **Counting algorithms — LFU/MFU:** LFU (Least Frequently Used) evicts the page with the smallest access count; MFU evicts the *most* frequently used (arguing a high count means it's been around and is "done"). Both are mediocre in practice and rarely used — LFU clings to pages that were hot long ago; MFU is just odd. Worth knowing as named distractors.

### 21.6 Belady's anomaly — worked proof

**Claim (Belady, 1969):** for FIFO, increasing the number of frames can *increase* the number of page faults. Demonstrated on the famous string:

```
reference string:  1 2 3 4 1 2 5 1 2 3 4 5
```

**FIFO with 3 frames:**

| Ref | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
|-----|---|---|---|---|---|---|---|---|---|---|---|---|
| f0  | 1 | 1 | 1 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 5 | 5 |
| f1  |   | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 1 | 3 | 3 | 3 |
| f2  |   |   | 3 | 3 | 3 | 2 | 2 | 2 | 2 | 2 | 4 | 4 |
| flt | * | * | * | * | * | * | * |   |   | * | * |   |

**3 frames → 9 faults.**

**FIFO with 4 frames:**

| Ref | 1 | 2 | 3 | 4 | 1 | 2 | 5 | 1 | 2 | 3 | 4 | 5 |
|-----|---|---|---|---|---|---|---|---|---|---|---|---|
| f0  | 1 | 1 | 1 | 1 | 1 | 1 | 5 | 5 | 5 | 5 | 4 | 4 |
| f1  |   | 2 | 2 | 2 | 2 | 2 | 2 | 1 | 1 | 1 | 1 | 5 |
| f2  |   |   | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 2 | 2 | 2 |
| f3  |   |   |   | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 3 | 3 |
| flt | * | * | * | * |   |   | * | * | * | * | * | * |

**4 frames → 10 faults.** More memory, *more* faults. That's the anomaly.

> **Why it happens (the deep point):** FIFO is **not a stack algorithm**. A *stack algorithm* (Mattson et al., 1970) guarantees that the set of pages resident with *n* frames is always a **subset** of the set resident with *n+1* frames — the "inclusion property." Algorithms with this property (LRU, OPT) *cannot* exhibit Belady's anomaly: more frames can only help. FIFO violates inclusion — with 4 frames it can keep around different pages than the 3-frame run, and that different set can happen to be worse for the upcoming references. **LRU and OPT are stack algorithms; FIFO is not. This is the precise, examinable reason FIFO has the anomaly and LRU/OPT never do.** (Verified: for this same string, LRU gives 10 faults at 3 frames and 8 at 4 — monotonic; OPT gives 7 then 6 — monotonic.)

### 21.7 Summary comparison

| Algorithm | Evicts | Optimal? | Implementable? | Belady's anomaly? | Faults on Silberschatz string (3 frames) |
|---|---|---|---|---|---|
| **OPT** | Page used farthest in future | Yes (provably) | No (needs future) | No (stack) | 9 |
| **LRU** | Least recently used | Near-optimal | Exact is costly; approximated | No (stack) | 12 |
| **Clock / 2nd-chance** | FIFO victim with ref bit 0 | Good approx of LRU | Yes (cheap) | Possible (FIFO-based) | ~LRU-ish |
| **FIFO** | Oldest loaded | No | Yes (trivial) | **Yes** | 15 |
| **LFU/MFU** | Least/most frequently used | No | Yes | Possible | Poor |

### 21.8 Interview questions — Page Replacement

##### Easy

> **Q1. Why can't we just always use the Optimal algorithm?** · *Easy · ~2 min*
>
> **Answer.** Optimal evicts the page that won't be used for the longest time in the *future*, which requires knowing the future reference string — impossible at runtime. It's used only as a theoretical lower bound to judge real algorithms; LRU is the practical stand-in because the recent past approximates the near future under locality.

> **Q2. What is the dirty bit's role in page replacement?** · *Easy · ~2 min*
>
> **Answer.** It records whether a resident page has been modified since it was loaded. On eviction, a dirty page must be written back to disk first (expensive); a clean page can be discarded immediately because its disk copy is still valid. Replacement algorithms (e.g., enhanced second-chance) prefer evicting clean pages to avoid the write-back.

##### Medium

> **Q3. Explain the Clock (second-chance) algorithm and why it's preferred over exact LRU.** · *Medium · ~5 min*
>
> **Answer.** Clock arranges resident pages in a circular list with a hand. To evict, inspect the page under the hand: if its reference bit is 0, evict it; if 1, clear the bit (giving a "second chance") and advance the hand, repeating until a 0 is found. The hardware sets the reference bit on access for free. This approximates LRU — recently-used pages have their bit set and survive a sweep — at roughly FIFO cost. Exact LRU is avoided because it would require updating a timestamp or reordering a list on *every* memory reference, which is far too expensive to do in hardware on the critical path. Clock gets most of LRU's benefit for a tiny fraction of the cost, which is why real kernels (Linux's page reclaim, BSD) use clock variants.

##### Hard

> **Q4. State Belady's anomaly precisely, give the standard example, and explain exactly why LRU is immune.** · *Hard · ~8 min*
>
> **Answer.** *Belady's anomaly:* for some reference strings, FIFO replacement produces *more* page faults with *more* frames. Standard example: string `1 2 3 4 1 2 5 1 2 3 4 5` gives 9 faults with 3 frames but 10 with 4 (worked above). *Why LRU is immune:* LRU is a **stack algorithm**, meaning it satisfies the **inclusion property** — for any reference prefix, the set of pages LRU keeps in *n* frames is always a subset of what it keeps in *n+1* frames. Intuitively, the *n* most-recently-used pages are always among the *n+1* most-recently-used. Because the larger configuration's resident set is a superset of the smaller's, every page the smaller keeps (and thus every hit it gets) the larger also keeps — so the larger can never fault where the smaller hit, and faults are monotonically non-increasing in frames. OPT is also a stack algorithm. FIFO is *not*: eviction order depends on load time, not on the recency that defines the resident set, so adding a frame can reshuffle *which* pages survive into a worse set. That structural absence of the inclusion property is the exact reason FIFO can misbehave and LRU/OPT cannot.

> **Q5. A reference string causes thrashing under LRU with k frames. Would switching to OPT eliminate it? Would adding frames?** · *Hard · ~6 min*
>
> **Answer.** Switching to OPT *reduces* faults (OPT ≤ LRU always) and may relieve thrashing if the workload was marginal, but it can't manufacture memory — if the working set genuinely exceeds k frames, even OPT must keep faulting on the pages it's forced to evict, so OPT alone may not eliminate thrashing. Adding frames is the real cure: thrashing is fundamentally a *capacity* problem (resident frames < working-set size — §23). Once frames ≥ working set, faults drop sharply for any reasonable algorithm. The algorithm choice changes the constant; the frame count changes whether you're above or below the locality cliff. (And note: with LRU/OPT, adding frames *always* helps — no anomaly to worry about; with FIFO you must even be wary that adding frames could backfire.)

---

## 22. TLB, Effective Access Time & Address-Translation Numericals

### 22.1 The TLB — why it exists

Recall paging's speed tax (§17.4): every reference needs a page-table read *before* the data read, doubling memory latency. The fix is the **Translation Lookaside Buffer (TLB)** — a small, very fast, fully- or highly-associative hardware cache that stores recent **page-number → frame-number** translations (plus permission bits). It sits inside the MMU and is consulted *in parallel* with address generation.

```
 CPU -> logical addr -> [ split into page#, offset ]
                              |
                page# --> TLB lookup (parallel, ~1 cycle)
                         /            \
                    HIT                MISS
                     |                   |
            frame from TLB        walk page table in memory
                     |             (1+ extra memory accesses),
                     |             load translation into TLB
                     \                  /
                      v                v
                  physical = frame:offset -> access data
```

The TLB works for the same reason all caches work: **locality**. A handful of pages (the working set) serves the vast majority of references, so a small TLB (typically 64–1536 entries) achieves **hit ratios of 99%+**. On a hit, translation is essentially free; only the rare miss pays the page-table walk.

**TLB and context switches — a real cost.** TLB entries belong to a specific address space. On a naïve context switch you must **flush** the TLB (else the new process would translate using the old process's mappings — a catastrophe). The flush means the new process starts cold and suffers a burst of TLB misses. Modern CPUs mitigate this with **ASIDs / PCIDs** (Address-Space IDs) tagging each entry with its owner, so entries from multiple processes coexist and switches need no full flush. This is also why the Meltdown-era **KPTI** (kernel page-table isolation) mitigation hurt performance — it forced extra TLB flushes on kernel/user transitions.

### 22.2 Effective Access Time with a TLB

The exam formula. Let:
- *ε* = TLB lookup time, *m* = main-memory access time, *h* = TLB hit ratio.
- On a **hit**: pay TLB lookup + one memory access (data) = ε + m.
- On a **miss** (single-level page table): pay TLB lookup + page-table read + data read = ε + 2m.

```
EAT = h·(ε + m) + (1 − h)·(ε + 2m)
    = ε + m + (1 − h)·m            [algebraically tidied]
```

**Worked example 1.** ε = 20 ns, m = 100 ns, h = 0.80.
EAT = 0.8·(20+100) + 0.2·(20+200) = 0.8·120 + 0.2·220 = 96 + 44 = **140 ns**.
(Versus 100 ns if translation were free → 40% overhead; the low 80% hit ratio is doing the damage.)

**Worked example 2 (realistic hit ratio).** TLB lookup negligible, m = 100 ns, h = 0.98.
EAT ≈ 0.98·100 + 0.02·200 = 98 + 4 = **102 ns** → only **2% overhead**. This is why real systems tolerate paging: a 98–99% TLB hit ratio makes translation nearly free.

**Multi-level twist.** With a *k*-level page table, a TLB miss costs *k* memory accesses for the walk (one per level) plus the data access: miss cost = ε + (k+1)·m. So deeper tables make misses more expensive, raising the premium on a high TLB hit ratio — and motivating **huge pages** (a 2 MB page covers 512× more address range per TLB entry, so far fewer TLB entries cover the working set, slashing misses for large-memory workloads like databases).

### 22.3 Address-translation numerical (paging)

> **Problem.** Logical address space = 64 KB, physical memory = 32 KB, page size = 4 KB. A process's page table is: page 0→frame 5, page 1→frame 2, page 2→frame 1, page 3→frame 6. Translate logical address **6144**.
>
> **Solution.**
> - Page size 4 KB = 2^12 ⟹ offset = 12 bits.
> - 6144 = 0x1800. page number = 6144 ÷ 4096 = **1** (integer division); offset = 6144 mod 4096 = **2048**.
> - Page 1 → frame 2 (from table). Physical = frame × page-size + offset = 2 × 4096 + 2048 = 8192 + 2048 = **10240**.
> - Check: physical 10240 < 32 KB (32768) ✓, valid.
>
> **The mechanical recipe (memorize):** `page# = logical ÷ pagesize`, `offset = logical mod pagesize`, look up frame, `physical = frame × pagesize + offset`. With power-of-two page sizes this is pure bit-slicing: low 12 bits = offset, the rest = page number.

### 22.4 Interview questions — TLB & EAT

##### Easy

> **Q1. What is a TLB and what does it cache?** · *Easy · ~2 min*
>
> **Answer.** The Translation Lookaside Buffer is a small, fast associative cache in the MMU that stores recent page-number → frame-number translations (with permission bits). On a TLB hit, address translation skips the page-table memory access entirely; only TLB misses pay the page-table walk. It exploits locality to keep paging fast.

> **Q2. What must happen to the TLB on a context switch, and how do modern CPUs avoid the cost?** · *Easy · ~3 min*
>
> **Answer.** Naïvely, the TLB must be flushed because its entries belong to the outgoing process's address space and would mistranslate for the incoming one. Modern CPUs tag entries with an address-space identifier (ASID/PCID) so entries from different processes coexist; switching address spaces then needs no full flush, avoiding the cold-start miss burst.

##### Medium

> **Q3. TLB lookup 10 ns, memory access 80 ns, hit ratio 95%, single-level page table. Compute EAT.** · *Medium · ~4 min*
>
> **Answer.** Hit cost = 10 + 80 = 90 ns; miss cost = 10 + 80 + 80 = 170 ns.
> EAT = 0.95·90 + 0.05·170 = 85.5 + 8.5 = **94 ns**. (Overhead vs the 80 ns ideal ≈ 17.5%, mostly the unavoidable 10 ns TLB lookup; raising the hit ratio toward 99% would shrink the miss contribution further.)

##### Hard

> **Q4. Why do huge pages improve TLB performance, and what's the trade-off?** · *Hard · ~6 min*
>
> **Answer.** Each TLB entry maps one page. With 4 KB pages, a 64-entry TLB covers only 256 KB of address range — a database with a multi-GB working set misses constantly, and each miss on a 4-level table costs ~4 extra memory accesses. A 2 MB huge page lets *one* TLB entry cover 512× the range, so the same TLB covers 128 MB, collapsing the miss rate for large contiguous regions. The trade-offs: (1) **internal fragmentation** — a partly-used 2 MB page wastes far more than a 4 KB one; (2) **coarser granularity** for paging out, COW, and protection (you move/copy/protect 2 MB at a time); (3) allocation needs 2 MB of *physically contiguous* free memory, which fragmentation can make scarce. So huge pages are a targeted optimization for large, hot, contiguous workloads, not a universal default — hence Linux's *transparent huge pages* (THP) that opportunistically promote/demote, and the option to reserve them explicitly for databases/VMs.

---

## 23. Thrashing & the Working-Set Model

### 23.1 What thrashing is

**Thrashing** is the pathological state where a system spends more time **paging** (servicing faults — shuttling pages between RAM and disk) than doing useful computation. CPU utilization collapses toward zero even though the CPU is technically "busy" — busy waiting on disk. It is the single most dramatic failure mode of demand-paged virtual memory, and understanding it ties together everything in this part.

**The mechanism — a vicious feedback loop (this is the key narrative):**
1. The OS, seeing low CPU utilization, concludes it can run *more* processes and admits more (increasing the **degree of multiprogramming**).
2. More processes compete for the *same* fixed frames, so each gets fewer frames than its working set needs.
3. Starved of frames, each process faults constantly — every fault blocks the process on disk I/O.
4. With everyone blocked on paging, CPU utilization drops *further*.
5. The OS, misreading the low utilization, admits *even more* processes — step 1 again, but worse.

The system spirals into a state where the disk is saturated and the CPU is idle. This is why a thrashing machine feels frozen: the cursor stutters, the disk light is solid, and adding load makes it worse, not better.

```
CPU
util
 |          _______
 |        /         \         <- peak: degree of multiprogramming
 |      /            \           matched to available frames
 |    /               \
 |  /                  \____________   <- THRASHING: utilization
 | /                        collapse      collapses as too many
 |/                                        processes contend
 +----------------------------------> degree of multiprogramming
```

> **The counter-intuitive cure:** when a system is thrashing, the fix is to *reduce* the degree of multiprogramming — **suspend** (swap out entirely) some processes so the survivors get enough frames to hold their working sets. Doing *less* concurrently gets *more* done. This is exactly what the working-set model formalizes.

### 23.2 The Working-Set Model (Denning, 1968)

Peter Denning's working-set model is the theoretical foundation for both understanding and preventing thrashing. Definitions:

- The **working set** of a process at time *t*, written **W(t, Δ)**, is the set of distinct pages referenced in the most recent **Δ** references (the *working-set window*). It is a moving estimate of the process's current locality.
- **|W(t, Δ)|** = the working-set *size* = the number of frames the process *currently* needs to run without thrashing.

The model's prescription:
- Sum the working-set sizes across all runnable processes: **D = Σ |W(t, Δ)|** = total **demand** for frames.
- If **D ≤ available frames** → fine. If **D > available frames** → thrashing is imminent; **suspend a process** to bring demand back under capacity.
- A process should be admitted/run only if its working set fits; this directly controls the degree of multiprogramming by *capacity*, not guesswork.

Choosing Δ matters: too small and it misses the true locality (under-allocates, causing faults); too large and it includes pages from a previous locality the process has moved past (over-allocates, wasting frames). The window should span roughly one locality phase.

### 23.3 Page-Fault Frequency (PFF) — the practical control

Tracking exact working sets is expensive, so real systems often use **Page-Fault Frequency (PFF)**, a direct feedback controller on the very symptom that matters:

- Set an acceptable fault-rate band [low, high].
- If a process's fault rate **exceeds the upper bound**, it doesn't have enough frames → **give it more**.
- If it drops **below the lower bound**, it has more than it needs → **take some away** (give to others).
- If fault rates are high *and no frames are free to give*, **suspend a process** — the same thrashing cure, triggered by the measured fault rate instead of an estimated working set.

PFF is elegant because it controls the outcome (fault rate → EAT) directly, sidestepping the need to estimate Δ.

### 23.4 Why locality is what makes any of this work

Both models rest on the **locality principle** (§19.1): a process's references cluster into phases, each touching a stable, modest set of pages, with occasional transitions between phases. Without locality, working sets would be unbounded and demand paging would be hopeless — every reference would be a coin-flip across the whole address space, the TLB and page cache would be useless, and EAT would approach disk latency. Locality is the empirical gift that makes virtual memory, caching, the TLB, and prefetching all pay off. As Denning wrote, locality is *"a property of the way programs are written and data is organized,"* not an accident — programmers naturally produce loops, sequential scans, and clustered data structures.

### 23.5 Interview questions — Thrashing & Working Set

##### Easy

> **Q1. What is thrashing?** · *Easy · ~2 min*
>
> **Answer.** A state in which a demand-paged system spends most of its time servicing page faults rather than executing instructions, because resident frames are insufficient for the active processes' working sets. CPU utilization collapses even though the disk is saturated — the machine appears frozen while frantically paging.

> **Q2. What is a working set?** · *Easy · ~2 min*
>
> **Answer.** The set of distinct pages a process has referenced within the most recent Δ memory references (the working-set window). Its size estimates how many frames the process currently needs to run without excessive faulting; the sum over all processes is the total frame demand.

##### Medium

> **Q3. A system detects falling CPU utilization and responds by increasing the degree of multiprogramming, after which utilization falls further. Diagnose and fix.** · *Medium · ~5 min*
>
> **Answer.** This is classic thrashing with the *wrong* control response. The low utilization isn't from too few processes — it's because the existing processes can't get enough frames for their working sets, so they all block on paging. Admitting more processes worsens the frame shortage, deepening the spiral. The correct fix is the opposite: *reduce* the degree of multiprogramming by suspending (swapping out) one or more processes so the rest get frames ≥ their working sets, restoring real progress. The deeper lesson: an OS must drive multiprogramming by *memory demand* (working-set sizes / page-fault frequency), never by CPU utilization alone, which is a misleading signal during thrashing.

##### Hard

> **Q4. Contrast the working-set model with page-fault-frequency control. When would you prefer each?** · *Hard · ~6 min*
>
> **Answer.** Both prevent thrashing by matching frame allocation to demand, but differ in *what they measure*.
> - **Working-set model** estimates demand *prospectively* from reference behavior: track distinct pages in the window Δ, allocate that many frames, suspend processes when summed demand exceeds capacity. Strength: it captures locality directly and can act *before* faults spike. Weakness: accurately tracking the working set requires per-reference bookkeeping (or sampling reference bits over intervals), and the result is sensitive to the choice of Δ.
> - **PFF** controls demand *reactively* from the measured fault rate: too-high fault rate → add frames; too-low → reclaim; high with no frames free → suspend. Strength: cheap (just count faults) and it regulates the quantity you actually care about (faults → EAT). Weakness: it's a lagging signal — it reacts after faults rise, and a sudden locality shift can cause a fault burst before the controller responds.
> In practice, real kernels lean toward PFF-like reactive reclaim (it's cheaper and directly tied to the symptom) augmented with working-set-style aging (the accessed bit, clock) to decide *which* pages to reclaim. You'd prefer pure working-set accounting where predictability matters (some real-time or admission-controlled systems); PFF where simplicity and direct outcome control matter (general-purpose OSes).

---

## Roadmap for Parts 3+

Part 2 completed the **memory** unit at exam/interview depth: foundations, fragmentation, paging, segmentation, virtual memory, demand paging, page replacement (with Belady's anomaly proven), TLB/EAT numericals, and thrashing/working-set. The remaining parts (each opening with `## Continuation (Part N)`, no repeated content):

- **Part 3 — Storage & I/O:** File Systems (file concept, allocation methods — contiguous/linked/indexed/inode, FAT vs ext4 vs NTFS, journaling), Directory Structures, Disk Scheduling (FCFS/SSTF/SCAN/C-SCAN/LOOK/C-LOOK with worked head-movement numericals), I/O Systems (polling/interrupt/DMA), Device Management & drivers, RAID levels.
- **Part 4 — Protection, Security & Virtualization:** Protection vs Security, access matrices/ACLs/capabilities, authentication, classic attacks/defenses, Virtualization (Type-1/Type-2 hypervisors, trap-and-emulate, hardware-assisted virt), Containers (namespaces + cgroups, containers vs VMs).
- **Part 5 — Advanced & Case Studies:** Distributed OS, Real-Time OS (scheduling: RM, EDF), Modern OS trends, Linux internals (CFS/EEVDF, VFS, mm subsystem), Windows internals (Executive, object manager), case studies.
- **Part 6 — Revision & Appendices:** the consolidated **Tricky/Trap questions** for the entire syllabus, 100 most-asked interview Qs, 50 viva Qs, 50 one-liners, glossary, formula sheet, mnemonic tricks, Linux/Windows command references, and the one-page cheat sheet.

> Tell me to continue and I'll generate Part 3 next, picking up at File Systems with no overlap.

---

*End of Part 2. The memory unit — from the base/limit register to the working-set model — covered at the depth an interviewer, examiner, or GATE paper will demand. Every numerical above (page-replacement fault counts, Belady's anomaly, EAT figures) was computed and verified, not estimated. Primary sources (Denning's working-set papers, Belady's anomaly result, Mattson et al. on stack algorithms, the Intel SDM for TLB/PCID behavior) are preferred where a specific claim warrants them.*
