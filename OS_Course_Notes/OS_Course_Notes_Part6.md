## Continuation (Part 6)

> **Operating Systems — Complete Course Notes**
> **Part 6 of 6 — Revision & Appendices**
>
> This final part is pure consolidation — the night-before-the-exam, morning-of-the-interview compendium. It opens with the promised payload that was deliberately withheld throughout Parts 1–5: the **consolidated Tricky & Trap questions** spanning the *entire* syllabus, where the goal is not to teach a topic fresh but to inoculate you against the specific *misconceptions* and *gotchas* that interviewers and examiners use to separate surface knowledge from real understanding. After that come the rapid-revision appendices: 100 most-asked interview questions, 50 viva questions, 50 one-liners, a glossary, a formula sheet, mnemonics, command references, and a single-page cheat sheet.
>
> Everything here cross-references the deep treatment in Parts 1–5 rather than repeating it; the format is deliberately terser because this is *revision*, not first exposure. Where a numerical appears, it is consistent with the worked, verified examples in the earlier parts.

---

## Table of Contents — Part 6

- [43. Tricky and Trap Questions (Whole Syllabus)](#43-tricky-and-trap-questions-whole-syllabus)
- [Appendix A — 100 Most-Asked Interview Questions](#appendix-a--100-most-asked-interview-questions)
- [Appendix B — 50 Viva Questions](#appendix-b--50-viva-questions)
- [Appendix C — 50 Rapid-Fire One-Liners](#appendix-c--50-rapid-fire-one-liners)
- [Appendix D — Glossary](#appendix-d--glossary)
- [Appendix E — Formula Sheet](#appendix-e--formula-sheet)
- [Appendix F — Mnemonics](#appendix-f--mnemonics)
- [Appendix G — Linux and Windows Command Reference](#appendix-g--linux-and-windows-command-reference)
- [Appendix H — One-Page Cheat Sheet](#appendix-h--one-page-cheat-sheet)

---

## 43. Tricky and Trap Questions (Whole Syllabus)

These are the questions designed to *catch you out* — where the obvious answer is wrong, a definition has a subtle exception, or a widely-held belief is a myth. Each states the **trap** explicitly, then the **correct** understanding. They are grouped by the Part they draw on.

### 43.1 Processes, Threads & IPC (Part 1)

> **T1. "How many processes (total) exist after this code, including the original?"**
> ```c
> fork(); fork(); fork();
> ```
> **Trap:** people answer 3 (one per `fork`) or 6. **Correct:** **2³ = 8.** Each `fork` *doubles* the number of processes, because *every* existing process (parent and all children created so far) executes the next `fork`. After n calls: 2ⁿ processes total, of which 2ⁿ − 1 are children. (See Part 1 §10 for the tree.)

> **T2. "Does `fork()` return twice?"**
> **Trap:** it looks like one call. **Correct:** `fork()` is called **once** but **returns twice** — once in the parent (returning the child's PID, > 0) and once in the child (returning 0). That single double-return is the entire mechanism by which the two processes discover which one they are. (`-1` on failure, returning only once.)

> **T3. "An orphan and a zombie — which one is the problem?"**
> **Trap:** the scary-sounding "zombie" must be the orphan's fate. **Correct:** they're different. An **orphan** is a *live* child whose parent died; it is immediately **re-parented to `init`/`systemd` (PID 1)**, which will reap it — orphans are harmless. A **zombie** is a child that has *terminated* but whose parent has *not yet called `wait()`*; it lingers in the process table holding its exit status. Zombies are the leak — if a long-running parent never reaps, zombies accumulate. (Part 1 §10.)

> **T4. "Is `volatile` in C/Java enough to make a shared counter thread-safe?"**
> **Trap:** `volatile` sounds like it means "synchronized." **Correct:** **No.** In C, `volatile` only prevents the *compiler* from caching the value in a register/optimizing away reads — it provides **no atomicity and no memory ordering** across threads, so `count++` (a read-modify-write) still races. You need atomics or a lock. (Java's `volatile` is stronger — it gives visibility and ordering — but still **not atomicity** for compound operations like `++`.) This is one of the most common concurrency misconceptions. (Part 1 §13.)

> **T5. "Peterson's algorithm guarantees mutual exclusion, so it just works on a modern multicore, right?"**
> **Trap:** it's proven correct, so it must run correctly. **Correct:** Peterson's proof assumes **sequential consistency** — that memory operations execute in program order. Real CPUs and compilers **reorder** memory operations, so without explicit **memory barriers/fences**, Peterson's (and Dekker's) can *break* on modern hardware. The algorithm is correct; the *assumed memory model* isn't what real machines provide. (Part 1 §13.)

> **T6. "A context switch between two threads of the same process is the same cost as between two processes."**
> **Trap:** a switch is a switch. **Correct:** switching between threads of the *same* process is **cheaper** — they share an address space, so the page tables and (critically) the **TLB don't need to be flushed**; only registers/stack pointer change. Switching between different *processes* changes the address space, forcing a TLB flush (or relying on ASIDs/PCIDs to avoid it), which is much costlier. (Parts 1 §11, 2.)

### 43.2 CPU Scheduling (Part 1)

> **T7. "SJF gives the minimum average waiting time, so it's the best scheduler."**
> **Trap:** optimal = best. **Correct:** SJF is **provably optimal for minimizing *average* waiting time** — but only if you *know burst lengths in advance* (you don't, in general, so it's approximated by prediction), and it can **starve** long jobs indefinitely under a steady stream of short ones. Optimality on one metric (average wait) does **not** mean best overall — it sacrifices fairness and predictability. (Part 1 §12.)

> **T8. "Lower priority number means lower priority."**
> **Trap:** "lower number = lower" feels natural. **Correct:** **Convention-dependent, and usually the opposite.** In most systems (and Unix `nice`), a *lower* number = *higher* priority (priority 0 is very high; `nice -20` is the most favorable). Always state your convention. (Part 1 §12.)

> **T9. "Round Robin with a very small time quantum is ideal — maximum responsiveness."**
> **Trap:** smaller quantum = more responsive = better. **Correct:** As the quantum → 0, **context-switch overhead dominates** and throughput collapses (you spend all your time switching, not computing). As the quantum → ∞, RR **degenerates into FCFS**. The quantum is a trade-off that must be large relative to context-switch cost but small enough for responsiveness. (Part 1 §12.)

### 43.3 Synchronization & Deadlock (Part 1)

> **T10. "A spinlock is always faster than a mutex because it doesn't sleep."**
> **Trap:** no syscall, no sleep, so it's faster. **Correct:** A spinlock **busy-waits**, burning CPU. It wins *only* when the expected wait is **shorter than the cost of a context switch** and you're on a multiprocessor (so the holder can run on another core). If the critical section is long, or you're on a uniprocessor (where spinning *prevents the lock-holder from running at all* → guaranteed waste), a blocking mutex is far better. Spinning on a uniprocessor for a held lock is a deadlock-like waste. (Part 1 §13.)

> **T11. "Double-checked locking is a safe optimization for lazy singletons."**
> **Trap:** check, lock, check again — looks airtight. **Correct:** It is **broken without proper memory ordering.** Another thread can see a *non-null but not-yet-fully-constructed* object because the write publishing the pointer can be reordered before the writes initializing the object. It needs `volatile` (Java 5+ semantics) / atomics with acquire-release ordering / fences to be correct. A classic "looks right, is subtly wrong" trap. (Part 1 §13.)

> **T12. "A cycle in the resource-allocation graph means deadlock."**
> **Trap:** cycle ⟹ deadlock. **Correct:** A cycle is **necessary but not sufficient** when resources have **multiple instances**. With single-instance resources, a cycle *does* mean deadlock; with multiple instances, a cycle is only a *possibility* of deadlock — another process holding a second instance might release it and break the cycle. (Part 1 §14.)

> **T13. "A 'safe state' in Banker's Algorithm means no deadlock can ever happen."**
> **Trap:** safe = deadlock-proof forever. **Correct:** A safe state means there **exists at least one ordering** in which *all* processes can complete *if they request up to their declared maximum*. It guarantees deadlock can be **avoided from here**, not that deadlock is impossible in principle — and it relies on processes declaring max needs up front and finishing. An *unsafe* state is not necessarily deadlocked either; it just *might* lead to deadlock. Safe/unsafe ≠ deadlocked/not-deadlocked. (Part 1 §14.)

> **T14. "Deadlock, livelock, and starvation are the same thing."**
> **Trap:** all "stuck." **Correct:** **Deadlock** = processes blocked forever, each waiting on another (no one moves). **Livelock** = processes *actively change state* in response to each other but make *no progress* (two people stepping side-to-side in a hallway). **Starvation** = a process *could* run but is *perpetually denied* the resource (e.g., low-priority job under constant high-priority arrivals) — others *are* making progress, just not this one. (Part 1 §§13–14.)

### 43.4 Memory & Virtual Memory (Part 2)

> **T15. "More page frames always means fewer page faults."**
> **Trap:** more memory = better, obviously. **Correct:** **Belady's anomaly** — under **FIFO** replacement, adding frames can *increase* faults (the verified example in Part 2 §21: the string 1 2 3 4 1 2 5 1 2 3 4 5 gives **9** faults with 3 frames but **10** with 4). It happens because FIFO isn't a *stack algorithm* — its set of pages in memory isn't guaranteed to grow with frame count. (Part 2 §21.)

> **T16. "LRU can also suffer Belady's anomaly."**
> **Trap:** if FIFO can, surely LRU can. **Correct:** **No.** LRU and OPT are **stack algorithms** — they satisfy the *inclusion property* (the set of pages in N frames is always a subset of the set in N+1 frames), which *mathematically guarantees* more frames ⟹ no more faults. Belady's anomaly is impossible for them. (Part 2 §21.)

> **T17. "Paging causes external fragmentation; segmentation causes internal."**
> **Trap:** easy to swap them. **Correct:** **Exactly backwards.** **Paging** → **internal** fragmentation (the last page of a process is rarely full; the slack inside the allocated page is wasted) and **zero external** fragmentation (any free frame fits any page). **Segmentation** → **external** fragmentation (variable-size segments leave unusable gaps between allocations) and **no internal** fragmentation (segments are sized to fit). (Part 2 §§16, 18.)

> **T18. "Bigger pages are strictly better — fewer page-table entries."**
> **Trap:** smaller page table = win. **Correct:** A trade-off. **Larger pages** → smaller page tables, better TLB reach, fewer faults for sequential access — **but more internal fragmentation** and more wasted I/O when only part of a large page is needed. **Smaller pages** → less waste, finer granularity — but bigger page tables and more TLB pressure. There's no universally best size; that's why systems support *multiple* sizes (huge pages). (Part 2 §17.)

> **T19. "Virtual memory makes programs run faster."**
> **Trap:** it's an optimization, so faster. **Correct:** Virtual memory's purpose is to let programs use **more (and isolated, simplified) address space than physical RAM**, not to be faster. It usually makes things *slightly slower* per access (translation overhead) and can make them **catastrophically slower** under **thrashing** (Part 2 §23). Its win is *capability and isolation*, not speed. (Part 2 §§15, 23.)

> **T20. "If CPU utilization is low, add more processes to keep the CPU busy."**
> **Trap:** idle CPU → load it up. **Correct:** If the low utilization is caused by **thrashing**, adding processes makes it **dramatically worse** — more processes → fewer frames each → more page faults → more waiting on disk → *even lower* CPU utilization, a vicious spiral. The counterintuitive fix is to *reduce* the multiprogramming level (suspend/swap out processes). This is the famous thrashing cliff. (Part 2 §23.)

> **T21. "`fork()` copies the entire parent address space."**
> **Trap:** new process = full copy. **Correct:** Modern `fork()` uses **copy-on-write (COW)** — parent and child *share* physical pages marked read-only, and a page is only *actually copied* when one of them *writes* to it. A `fork` immediately followed by `exec` copies almost nothing. (Parts 1 §10, 2 §16.)

### 43.5 File Systems & Disk (Part 3)

> **T22. "Deleting a file that a running process has open frees the disk space immediately."**
> **Trap:** `rm` = space back. **Correct:** **No.** `unlink` removes the *directory entry* (the name), decrementing the inode's link count, but the space is freed only when **both** the link count reaches 0 **and** no process holds the file open. A file open by a daemon but `rm`-ed keeps consuming space until the daemon closes it (or exits) — the classic "disk full but `du` shows nothing" mystery, fixed by `lsof`. (Part 3 §25.)

> **T23. "A hard link and a symbolic link are basically the same."**
> **Trap:** both are "links." **Correct:** A **hard link** is another *directory entry pointing to the same inode* — equal in every way to the original; deleting the "original" leaves the file fully intact (the data lives until the *last* hard link is removed). A **symbolic link** is a *separate small file containing a path string*; delete the target and the symlink **dangles** (points to nothing). Hard links can't cross filesystems or link directories; symlinks can do both. (Part 3 §25.)

> **T24. "The inode stores the file's name."**
> **Trap:** the inode is "the file," so it has the name. **Correct:** **No** — the inode stores metadata (permissions, owner, size, timestamps, data-block pointers) but **not the name**. The *name* lives in the **directory entry**, which maps name → inode number. That's precisely *why* hard links work (many names, one inode) and why renaming is cheap (edit a directory entry, not the inode). (Part 3 §§25–26.)

> **T25. "Disk scheduling algorithms like SCAN/SSTF improve SSD performance."**
> **Trap:** they're "disk" schedulers, SSDs are disks. **Correct:** Those algorithms minimize **seek time** — the physical movement of a read/write head — which **SSDs don't have** (no moving parts, uniform access latency). On SSDs, seek-minimizing schedulers are pointless; the relevant concerns shift to parallelism across flash channels, write amplification, and wear leveling. Linux even offers a `none`/`noop` scheduler for fast flash. (Part 3 §27.)

> **T26. "SSTF is a great default disk scheduler."**
> **Trap:** shortest seek = efficient = good. **Correct:** SSTF minimizes average seek but can **starve** requests for far-away cylinders if nearby requests keep arriving — same starvation flaw as SJF in CPU scheduling. SCAN/LOOK (elevator) avoid this by sweeping in one direction, trading a bit of average efficiency for bounded waiting. (Part 3 §27.)

> **T27. "Journaling means my file *data* is always crash-safe."**
> **Trap:** journaling protects everything. **Correct:** Most filesystems journal **metadata only by default** (e.g., ext4's default `ordered` mode journals metadata and only orders data writes before metadata commit). Full **data journaling** exists but is slower (data written twice), so it's off by default — meaning recently-written *data* can still be lost on a crash even though the filesystem *structure* stays consistent. (Part 3 §24.)

### 43.6 Protection, Security & Virtualization (Part 4)

> **T28. "Hashing is a kind of encryption."**
> **Trap:** both scramble data. **Correct:** **No.** Encryption is **reversible** (with the key you recover the plaintext); hashing is a **one-way** function with **no key and no inverse** — you cannot recover the input from the hash. Passwords are *hashed* (you never need to recover them, only verify), data is *encrypted* (you need it back). Calling password hashing "encryption" in an interview is a red flag. (Part 4 §34.)

> **T29. "A salt must be kept secret."**
> **Trap:** it protects passwords, so it's a secret. **Correct:** A **salt is NOT secret** — it's stored in plaintext right next to the hash. Its job is to be *unique per user* so identical passwords hash differently and precomputed (rainbow) tables are useless. The *secret* added value (stored separately) is a **pepper** — a different thing. Confusing salt and pepper is a classic slip. (Part 4 §34.)

> **T30. "A non-executable stack (NX/DEP) stops all buffer-overflow exploits."**
> **Trap:** can't run injected code = safe. **Correct:** NX stops *code injection*, but attackers responded with **return-oriented programming (ROP)** and return-to-libc, which inject **no code** — they chain together snippets of *existing, already-executable* code ("gadgets"). NX is necessary but far from sufficient; it must be combined with ASLR, stack canaries, and CFI. (Part 4 §35.)

> **T31. "An ACL and a capability are just two names for the same access-control list."**
> **Trap:** both are lists of rights. **Correct:** They're **duals of the access matrix**. An **ACL** is stored *with the object* (lists which subjects may access it) — easy to answer "who can touch X?" and easy to revoke per-object. A **capability** is held *by the subject* (an unforgeable token granting rights) — easy to answer "what can S touch?" and easy to delegate, but **hard to revoke**. They have *opposite* strengths. (Part 4 §32.)

> **T32. "A container is just a lightweight VM."**
> **Trap:** both isolate workloads, so same idea. **Correct:** Fundamentally different. A **VM virtualizes hardware** and runs its **own full kernel** on a hypervisor — strong, hardware-enforced isolation. A **container virtualizes the OS**: all containers **share the host's single kernel**, isolated only by namespaces + cgroups. Consequences: a container **can't run a different OS** than the host (a Linux host can't run a Windows container natively), and its **security boundary is weaker** (a host-kernel exploit escapes the container). (Part 4 §§36–37.)

> **T33. "x86 was always easy to virtualize."**
> **Trap:** virtualization is old, x86 is everywhere. **Correct:** Classic x86 was a **nightmare** to virtualize — it had **17 "sensitive but unprivileged" instructions** that didn't trap when executed in user mode, violating the Popek–Goldberg condition for trap-and-emulate. That's *why* VMware invented binary translation and Xen used paravirtualization, until Intel VT-x / AMD-V added hardware support (2005–06) to make trap-and-emulate work again. (Part 4 §36.)

### 43.7 Distributed & Real-Time (Part 5)

> **T34. "By CAP, you pick any two of Consistency, Availability, Partition-tolerance."**
> **Trap:** "two of three" — so CA is a valid choice. **Correct:** On a real network, **partitions will happen**, so **partition tolerance is not optional** — you can't choose CA. The real meaning: *during a partition*, you must trade **C** against **A**. When there's no partition, you can have both. "Pick any two" is the most-repeated CAP error. (Part 5 §38.)

> **T35. "Just retry the request until it succeeds — that gives exactly-once execution."**
> **Trap:** retry = eventually-once. **Correct:** Retrying gives **at-least-once**, which can execute the operation **multiple times** (the original may have succeeded but the *ack* was lost). True **exactly-once** requires **idempotency** (making repeats harmless) or distributed transactions — retries alone risk double-charging the customer. (Part 5 §38.)

> **T36. "A real-time OS is just a very fast OS."**
> **Trap:** real-time = high performance. **Correct:** An RTOS is about **predictability/determinism**, not speed. Correctness *includes the deadline*: a right answer delivered late is **wrong**. An RTOS often has *lower average throughput* than a GPOS, trading it for **guaranteed worst-case** timing. Slower-but-predictable beats faster-but-jittery. (Part 5 §39.)

> **T37. "The Rate-Monotonic utilization bound (U ≤ n(2^(1/n)−1)) is the exact schedulability test."**
> **Trap:** fail the bound ⟹ unschedulable. **Correct:** The LL bound is **sufficient, not necessary** — passing it guarantees schedulability, but **failing it is inconclusive**. The verified Example A in Part 5 (U = 0.833 > 0.828 for n=2) *fails* the bound yet *is* schedulable by exact response-time analysis. Always fall back to exact analysis before declaring a set unschedulable. (Part 5 §39.)

> **T38. "EDF is strictly better than RM because it reaches 100% utilization."**
> **Trap:** higher utilization = better. **Correct:** EDF *is* optimal and reaches U ≤ 1, but it has higher runtime overhead and, crucially, **behaves badly under overload** — once U > 1 it can suffer a **"domino effect"** where tasks cascade into missing deadlines unpredictably. RM degrades **predictably** (lowest-priority tasks miss first), which safety-critical systems prefer. "Better" depends on whether you value peak utilization or predictable failure. (Part 5 §39.)

> **T39. "Priority inversion just means a high-priority task waits a bit — no big deal."**
> **Trap:** some waiting is normal. **Correct:** *Unbounded* priority inversion is the danger: a medium-priority task can preempt the low-priority lock-holder, delaying the high-priority waiter **indefinitely** — it nearly killed Mars Pathfinder (1997). The fix (priority inheritance / priority ceiling) **bounds** the inversion to a critical-section length. (Parts 1 §13, 5 §39.)

> **T40. "Adding the timestamps of two events tells you which happened first in a distributed system."**
> **Trap:** smaller logical timestamp = earlier. **Correct:** Lamport's clocks guarantee `a → b ⟹ C(a) < C(b)`, but the **converse is false**: `C(a) < C(b)` does **not** imply `a` happened before `b` — they may be **concurrent** (no causal relationship). A scalar clock can't detect concurrency; that needs **vector clocks**. (Part 5 §38.)

> **The meta-lesson of §43:** almost every trap is one of four shapes — (1) **optimal-on-one-metric mistaken for best overall** (SJF, SSTF, EDF); (2) **a sufficient condition mistaken for necessary** (RM bound, RAG cycle); (3) **a definition swapped with its dual or opposite** (paging/segmentation fragmentation, ACL/capability, salt/pepper, hashing/encryption); or (4) **"more of a good thing is always better"** (frames → Belady, processes → thrashing, small quantum, big pages). Recognizing the *shape* of a trap is the fastest way to avoid it.

---

## Appendix A — 100 Most-Asked Interview Questions

Compact Q→A for rapid review. Depth for any of these is in Parts 1–5; the answers here are the crisp version you'd give first, then expand if asked.

**Fundamentals & Architecture**

1. **What is an operating system?** Software that manages hardware resources and provides services/abstractions (processes, files, memory) to programs, acting as an intermediary between applications and hardware. It's a resource manager and an extended/virtual machine.
2. **Kernel vs. OS?** The kernel is the core privileged component (scheduling, memory, IPC, drivers); the OS is the kernel plus surrounding system software (shell, utilities, libraries).
3. **User mode vs. kernel mode?** A hardware mode bit: kernel mode can execute privileged instructions and access all memory; user mode cannot. Crossing into the kernel happens via system calls, interrupts, and exceptions.
4. **What is a system call?** The controlled entry point by which a user program requests a kernel service (e.g., `read`, `fork`). It traps into kernel mode, runs the service, and returns.
5. **Monolithic vs. microkernel?** Monolithic runs all services in one kernel address space (fast, less isolated — Linux); microkernel keeps the kernel minimal and runs services as user-space servers communicating by IPC (isolated, more robust, IPC overhead — QNX, seL4).
6. **What is a hypervisor?** Software creating/running VMs. Type-1 runs on bare metal (ESXi, Xen); Type-2 runs atop a host OS (VirtualBox).
7. **Interrupt vs. trap vs. exception?** Interrupt = asynchronous, hardware-generated (device). Trap = synchronous, intentional (system call). Exception = synchronous, error-driven (divide-by-zero, page fault).
8. **What happens during a context switch?** Save the running process's CPU state (registers, PC) into its PCB, load the next process's state, switch address space if needed (TLB flush/ASID). Pure overhead — no useful work.
9. **What is the boot process?** Firmware (BIOS/UEFI) → bootloader (GRUB) → loads kernel into memory → kernel initializes → starts `init`/`systemd` (PID 1) → user space.
10. **What is a PCB?** Process Control Block — the kernel data structure holding all info about a process: PID, state, registers, memory maps, open files, scheduling info.

**Processes & Threads**

11. **Process vs. program?** A program is passive code on disk; a process is a program in execution with its own address space, registers, and resources.
12. **Process vs. thread?** A process has its own address space; threads within a process share the address space, code, and open files but have private stacks and registers. Threads are cheaper to create/switch.
13. **What does `fork()` do?** Creates a child process duplicating the parent (copy-on-write); returns the child PID to the parent and 0 to the child.
14. **`fork()` vs. `exec()`?** `fork` creates a new process (a copy); `exec` replaces the current process image with a new program. The fork-then-exec pattern launches new programs.
15. **Zombie vs. orphan?** Zombie = terminated child not yet reaped by `wait()`. Orphan = live child whose parent died, re-parented to `init`.
16. **User-level vs. kernel-level threads?** User threads are managed by a library, invisible to the kernel (fast, but one blocking call blocks all; can't use multiple cores in pure form). Kernel threads are scheduled by the OS (true parallelism, costlier).
17. **What is the GIL?** CPython's Global Interpreter Lock — only one thread executes Python bytecode at a time, so CPU-bound Python threads don't parallelize (I/O-bound ones still benefit). Use multiprocessing for CPU parallelism.
18. **IPC mechanisms?** Pipes, named pipes (FIFOs), message queues, shared memory (fastest), sockets, signals.
19. **What is a daemon?** A background process with no controlling terminal, usually providing a service (e.g., `sshd`).
20. **Cooperative vs. preemptive scheduling?** Cooperative: a process runs until it yields (one bad process hangs the system). Preemptive: the OS forcibly interrupts via the timer (responsive, needs synchronization).

**CPU Scheduling**

21. **Goals of CPU scheduling?** Maximize CPU utilization & throughput; minimize turnaround, waiting, and response time; ensure fairness. Some conflict.
22. **Turnaround vs. waiting vs. response time?** Turnaround = completion − arrival. Waiting = turnaround − burst (time in ready queue). Response = first-run − arrival.
23. **FCFS drawback?** The convoy effect: short jobs stuck behind a long one, inflating average waiting time. Non-preemptive.
24. **Is SJF optimal?** It minimizes *average* waiting time, but needs known burst times and can starve long jobs.
25. **SRTF?** Preemptive SJF — preempts the running job if a shorter one arrives.
26. **Round Robin trade-off?** Time quantum: too small → context-switch overhead; too large → degenerates to FCFS.
27. **Priority scheduling problem & fix?** Starvation of low-priority jobs; fixed by **aging** (gradually raising waiting jobs' priority).
28. **What is MLFQ?** Multi-Level Feedback Queue — multiple queues with different priorities/quanta; jobs move between queues based on behavior, approximating SJF without knowing burst times and favoring interactive jobs.
29. **Convoy effect?** Many short processes waiting behind one long process holding the CPU/resource.
30. **What scheduler does Linux use?** Historically O(1), then CFS (Completely Fair Scheduler, vruntime + red-black tree), now EEVDF (since 6.6) for better latency.

**Synchronization**

31. **What is a race condition?** When the result depends on the unpredictable interleaving of concurrent accesses to shared data.
32. **Critical section?** Code accessing shared resources that must not be executed by more than one thread at a time.
33. **Requirements for a critical-section solution?** Mutual exclusion, progress, bounded waiting.
34. **Mutex vs. semaphore?** A mutex is a locking mechanism (ownership; one holder) for mutual exclusion. A semaphore is a signaling counter (no ownership) — a counting semaphore allows N concurrent holders; a binary semaphore resembles a mutex but without ownership semantics.
35. **What is a deadlock?** A set of processes each blocked waiting for a resource held by another in the set — none can proceed.
36. **Spinlock vs. mutex?** Spinlock busy-waits (good for very short critical sections on multiprocessors); mutex blocks/sleeps (good for longer waits, uniprocessors).
37. **Producer–consumer problem?** Coordinating a bounded buffer between producers and consumers using semaphores (empty, full) + a mutex.
38. **Readers–writers problem?** Allow concurrent readers but exclusive writers; risk of starving writers (or readers) depending on policy.
39. **Dining philosophers?** Classic deadlock illustration; solved by resource ordering, allowing at most N−1 to grab, or an arbitrator.
40. **What is priority inversion?** A high-priority task waits on a resource held by a low-priority task; fixed by priority inheritance/ceiling.

**Deadlock**

41. **Four Coffman conditions?** Mutual exclusion, hold-and-wait, no preemption, circular wait — all four must hold for deadlock.
42. **Deadlock-handling strategies?** Prevention (negate a condition), avoidance (Banker's algorithm), detection & recovery, or ignore it (ostrich algorithm — what most OSes do).
43. **How does deadlock *prevention* work?** Break one of the four conditions, e.g., require all resources up front (no hold-and-wait) or impose a global lock ordering (no circular wait).
44. **Banker's algorithm?** A deadlock-*avoidance* algorithm: grant a request only if the resulting state is "safe" (some sequence lets all processes finish). Needs max claims declared in advance.
45. **Safe vs. unsafe state?** Safe = a completion ordering exists. Unsafe = no such guarantee (may, not must, lead to deadlock).
46. **Deadlock vs. starvation?** Deadlock: everyone in the set is permanently blocked. Starvation: one process is perpetually denied while others progress.
47. **How to detect deadlock?** Maintain a resource-allocation/wait-for graph and look for cycles (single-instance) or run a detection algorithm (multi-instance).
48. **Recovery from deadlock?** Kill processes (one by one or all) or preempt resources/roll back to a checkpoint.
49. **Why do most OSes ignore deadlock?** Deadlocks are rare; prevention/avoidance is costly and restrictive. The "ostrich algorithm" — reboot if it happens — is cheaper overall.
50. **Livelock?** Processes keep changing state in response to each other but make no progress (vs. deadlock where they're blocked).

**Memory Management**

51. **Logical vs. physical address?** Logical (virtual) is generated by the CPU/program; physical addresses actual RAM. The MMU translates one to the other at runtime.
52. **What is the MMU?** Memory Management Unit — hardware that translates virtual to physical addresses and checks permissions on every access.
53. **Internal vs. external fragmentation?** Internal = wasted space *inside* an allocated block (paging). External = wasted space *between* blocks (segmentation/contiguous).
54. **First-fit vs. best-fit vs. worst-fit?** First-fit: first hole big enough (fast). Best-fit: smallest adequate hole (leaves tiny fragments). Worst-fit: largest hole (leaves usable remainders). First-fit is usually best in practice.
55. **What is paging?** Dividing virtual memory into fixed-size pages and physical memory into frames; a page table maps pages to frames, eliminating external fragmentation.
56. **What is a page table?** A per-process structure mapping virtual page numbers to physical frame numbers plus permission/valid/dirty bits.
57. **What is a TLB?** Translation Lookaside Buffer — a small fast cache of recent page-table translations, avoiding a full table walk on a hit.
58. **Multi-level page tables — why?** A single flat table for a large address space is huge and mostly empty; multi-level tables only allocate sub-tables for used regions, saving memory.
59. **What is segmentation?** Dividing memory into variable-size, logically meaningful segments (code, stack, heap); addresses are (segment, offset). Causes external fragmentation.
60. **Paging vs. segmentation?** Paging: fixed size, internal fragmentation, no external, invisible to programmer. Segmentation: variable size, external fragmentation, visible logical structure.

**Virtual Memory**

61. **What is virtual memory?** An abstraction letting processes use an address space larger than physical RAM by keeping only active pages in memory and the rest on disk (backing store).
62. **What is demand paging?** Load pages into memory only when first accessed (a page fault triggers the load), rather than all at once.
63. **What is a page fault?** A trap when a referenced page isn't in physical memory; the OS fetches it from disk and resumes the instruction.
64. **EAT for demand paging?** EAT = (1 − p)·(memory access) + p·(page-fault service time), where p is the fault rate. Even tiny p hugely inflates EAT because faults cost milliseconds.
65. **Page-replacement algorithms?** FIFO, Optimal (OPT, theoretical), LRU, LRU approximations (Clock/second-chance), LFU/MFU.
66. **What is Belady's anomaly?** Under FIFO, adding more frames can *increase* page faults. LRU/OPT (stack algorithms) are immune.
67. **Why is OPT not usable?** It requires knowing future references; it's only a benchmark for comparing real algorithms.
68. **What is the Clock algorithm?** An efficient LRU approximation using a reference bit and a circular pointer — gives a page a "second chance" before eviction.
69. **What is thrashing?** Excessive paging where the system spends more time swapping pages than executing; CPU utilization collapses. Caused by over-multiprogramming / too few frames per process.
70. **Working-set model?** The set of pages a process is actively using in a time window; allocate enough frames to hold the working set to avoid thrashing.

**File Systems**

71. **What is an inode?** A structure holding a file's metadata and data-block pointers (but not its name).
72. **Where is the filename stored?** In the directory entry (name → inode mapping), not in the inode.
73. **File allocation methods?** Contiguous (fast, fragmentation), linked (no random access), indexed/inode (index block of pointers; multi-level for large files).
74. **Hard link vs. symbolic link?** Hard link = another name for the same inode (same filesystem, not directories). Symlink = a file containing a path; can dangle, can cross filesystems.
75. **What is journaling?** Writing intended changes to a log (journal) before applying them, so a crash can be recovered to a consistent state. Usually metadata-only by default.
76. **What is a file descriptor?** A small integer index into a per-process table referring to an open file; it's effectively a capability carrying the access mode and current offset.
77. **What is VFS?** Virtual File System — a kernel abstraction giving a uniform interface (open/read/write) over different filesystems via function-pointer tables.
78. **FAT vs. inode-based?** FAT uses a file-allocation table (linked-list of clusters); inode-based (ext, UFS) uses per-file index structures with direct/indirect blocks.
79. **What is mounting?** Attaching a filesystem to a point in the directory tree so its contents appear there.
80. **What causes "disk full but du shows nothing"?** A deleted-but-still-open file holding space until the holding process closes it.

**Disk & I/O**

81. **Disk scheduling algorithms?** FCFS, SSTF, SCAN (elevator), C-SCAN, LOOK, C-LOOK — minimize seek time by ordering requests.
82. **SSTF drawback?** Can starve far-away requests (like SJF).
83. **SCAN vs. C-SCAN?** SCAN sweeps back and forth; C-SCAN sweeps one direction then jumps back to the start, giving more uniform wait times.
84. **Do these matter for SSDs?** No — SSDs have no seek time; seek-minimizing schedulers are irrelevant.
85. **Polling vs. interrupts vs. DMA?** Polling: CPU repeatedly checks (wastes cycles). Interrupts: device notifies CPU. DMA: a controller transfers data directly to/from memory, freeing the CPU during bulk transfer.
86. **What is DMA?** Direct Memory Access — hardware that moves data between device and memory without per-byte CPU involvement, interrupting only at completion.
87. **Memory-mapped vs. port-mapped I/O?** MMIO maps device registers into the address space (use normal load/store); PMIO uses special I/O instructions and a separate I/O address space.
88. **Block vs. character device?** Block: addressable fixed-size blocks, buffered, random access (disks). Character: byte stream, sequential (keyboard, serial).
89. **What is RAID?** Redundant Array of Independent Disks — combines disks for performance and/or redundancy. RAID 0 (striping), 1 (mirroring), 5 (striping + distributed parity), 6 (double parity), 10 (mirror + stripe).
90. **Is RAID a backup?** No — it protects against disk hardware failure, not deletion, corruption, or ransomware, which propagate to all copies.

**Security, Virtualization & Misc**

91. **Protection vs. security?** Protection = internal control of resource access (mostly accidental threats). Security = defending the whole system against intelligent, malicious attackers.
92. **Principle of least privilege?** Every component should run with the minimum privileges needed, bounding the damage of a compromise.
93. **ACL vs. capability?** ACL stored with the object (who can access it); capability held by the subject (an unforgeable token granting rights). Opposite strengths in revocation vs. delegation.
94. **How should passwords be stored?** Never plaintext; use a unique per-user salt plus a slow, memory-hard hash (bcrypt/scrypt/Argon2), optionally a separate pepper.
95. **What is a buffer overflow?** Writing past a buffer's bounds (C has no bounds checking), potentially overwriting the return address to hijack control flow.
96. **Defenses against buffer overflows?** Stack canaries, NX/DEP, ASLR, CFI — and ultimately memory-safe languages.
97. **Container vs. VM?** VM virtualizes hardware (own kernel, strong isolation, heavy); container virtualizes the OS (shares host kernel via namespaces+cgroups, lightweight, weaker isolation).
98. **What makes containers possible on Linux?** Namespaces (isolate what a process sees) + cgroups (limit what it can use).
99. **What is the CAP theorem?** A distributed store can't simultaneously guarantee Consistency, Availability, and Partition tolerance; since partitions are unavoidable, you trade C vs. A during a partition.
100. **Hard vs. soft real-time?** Hard: missing a deadline is a system failure (must always be met). Soft: deadlines are best-effort; misses degrade quality but are tolerated.

---

## Appendix B — 50 Viva Questions

Short, oral-exam-style questions where the examiner wants a crisp one-or-two-sentence answer. These probe whether you *understand*, not whether you memorized.

1. **Why can't user programs execute privileged instructions directly?** Because the CPU's mode bit traps them in user mode — only the kernel may execute them, preventing programs from bypassing the OS.
2. **What makes a system call different from an ordinary function call?** It crosses the user/kernel boundary via a trap, switching privilege level, rather than just jumping within the same address space.
3. **Why is a context switch pure overhead?** No user work happens during it — only saving and restoring state — yet it's necessary for multiprogramming.
4. **Why does `fork` return 0 in the child?** So the two identical processes can tell which one they are; the parent gets the child's PID, the child gets 0.
5. **Can a thread exist without a process?** No — threads execute within a process's address space; the process is the container.
6. **Why are threads called lightweight?** They share the process's address space and resources, so creation and switching avoid the cost of setting up new memory maps.
7. **What problem does the GIL solve and cause?** It simplifies CPython's memory management (one lock) but prevents CPU-bound threads from running in parallel.
8. **Why is shared memory the fastest IPC?** After setup, processes read/write memory directly with no kernel involvement per access.
9. **What is the convoy effect?** Short jobs piling up behind a long one under FCFS, raising average waiting time.
10. **Why can't we always use SJF?** We don't know future burst times, and it can starve long jobs.
11. **What does aging prevent?** Starvation in priority scheduling, by gradually raising a waiting job's priority.
12. **Why does Round Robin need a well-chosen quantum?** Too small wastes time switching; too large makes it behave like FCFS.
13. **What is a race condition in one sentence?** A bug where the outcome depends on the timing/interleaving of concurrent accesses to shared data.
14. **Mutual exclusion, progress, bounded waiting — which does a deadlock violate?** None directly; deadlock is a failure of progress arising from how locks are acquired, not the CS solution itself.
15. **Difference between a binary semaphore and a mutex?** A mutex has ownership (only the locker unlocks); a binary semaphore is just a 0/1 signal anyone can post.
16. **Why is busy-waiting sometimes acceptable?** When the expected wait is shorter than a context switch and another core holds the resource (spinlocks).
17. **Name the four Coffman conditions.** Mutual exclusion, hold-and-wait, no preemption, circular wait.
18. **Is a cycle sufficient for deadlock?** Only with single-instance resources; with multiple instances it's necessary but not sufficient.
19. **What does Banker's algorithm require in advance?** Each process's maximum resource claim.
20. **Safe state — guaranteed no deadlock?** It guarantees a completion ordering *exists*; an unsafe state only *might* deadlock.
21. **What is the ostrich algorithm?** Ignoring deadlock and handling it by rebooting — what most general OSes do.
22. **Logical vs. physical address — who translates?** The MMU, at runtime, on every memory access.
23. **Which fragmentation does paging cause?** Internal — the unused tail of the last page.
24. **Why are multi-level page tables used?** To avoid allocating a huge flat table for a sparse address space.
25. **What does the TLB cache?** Recent virtual-to-physical translations, to skip page-table walks.
26. **What triggers a page fault?** Accessing a page not currently in physical memory (valid bit clear).
27. **Why does a small page-fault rate hurt so much?** Because a fault costs milliseconds (disk) vs. nanoseconds (RAM) — a huge multiplier.
28. **Which algorithms avoid Belady's anomaly?** Stack algorithms — LRU and OPT.
29. **Why is OPT only theoretical?** It needs knowledge of future references.
30. **What does the working set measure?** The pages a process is actively using in a recent time window.
31. **What is thrashing in one sentence?** When the system pages so much it does almost no useful work.
32. **Counterintuitive fix for thrashing?** Reduce the degree of multiprogramming (run fewer processes).
33. **Does the inode store the filename?** No — the directory entry does.
34. **What happens to data blocks when you delete one of two hard links?** Nothing — data survives until the last link is removed.
35. **Does a symlink survive deleting its target?** The symlink remains but dangles (points to nothing).
36. **What does journaling protect by default?** Filesystem metadata consistency (not necessarily recent data).
37. **Why is a file descriptor like a capability?** It's an unforgeable token granting specific access to a specific open file.
38. **Why is SSTF unfair?** It can indefinitely starve requests far from the head.
39. **Why don't disk schedulers help SSDs?** SSDs have no seek time to minimize.
40. **What does DMA free the CPU from?** Per-byte involvement in bulk data transfer.
41. **Is RAID a backup?** No — it guards against disk failure, not deletion or corruption.
42. **Protection vs. security in a phrase?** Protection is internal mechanism; security is defense against malicious attackers.
43. **State least privilege.** Run every component with the minimum privileges it needs.
44. **Is hashing reversible?** No — it's one-way; encryption is reversible.
45. **Is a salt secret?** No — only the pepper is; salt just needs to be unique.
46. **Does NX stop ROP?** No — ROP reuses existing executable code, injecting none.
47. **Can a Linux host run a Windows container natively?** No — containers share the host kernel, so the OS must match.
48. **Why is P mandatory in CAP?** Network partitions are unavoidable on real networks.
49. **Is a real-time OS the same as a fast OS?** No — it's about predictable timing, not speed.
50. **Why does safety-critical work prefer RM over EDF?** RM degrades predictably under overload; EDF can cascade (domino effect).

---

## Appendix C — 50 Rapid-Fire One-Liners

Definition ⟶ meaning. For flash-card-style review.

1. **Process** — a program in execution with its own address space.
2. **Thread** — an independently schedulable execution stream sharing its process's memory.
3. **Kernel** — the privileged core of the OS.
4. **System call** — a program's request for a kernel service.
5. **Context switch** — saving one process's state and loading another's.
6. **PCB** — kernel record of everything about a process.
7. **Scheduler** — chooses which ready process runs next.
8. **Dispatcher** — performs the actual context switch to that process.
9. **Preemption** — forcibly taking the CPU from a running process.
10. **Starvation** — indefinite denial of a resource to a process.
11. **Aging** — raising waiting processes' priority to prevent starvation.
12. **Convoy effect** — short jobs delayed behind a long one.
13. **Race condition** — outcome depends on timing of concurrent access.
14. **Critical section** — code needing exclusive access to shared data.
15. **Mutex** — a lock with ownership for mutual exclusion.
16. **Semaphore** — a counter for signaling/limiting concurrent access.
17. **Spinlock** — a lock that busy-waits instead of sleeping.
18. **Deadlock** — processes permanently blocked waiting on each other.
19. **Livelock** — processes active but making no progress.
20. **Banker's algorithm** — deadlock avoidance via safe-state checking.
21. **MMU** — hardware translating virtual to physical addresses.
22. **TLB** — cache of recent address translations.
23. **Page** — fixed-size unit of virtual memory.
24. **Frame** — fixed-size unit of physical memory.
25. **Page fault** — access to a page not in RAM.
26. **Demand paging** — load pages only when first accessed.
27. **Thrashing** — excessive paging that stalls useful work.
28. **Working set** — pages a process is actively using.
29. **Belady's anomaly** — more frames, more faults (FIFO only).
30. **Internal fragmentation** — wasted space inside an allocation.
31. **External fragmentation** — wasted space between allocations.
32. **Segmentation** — variable-size, logical memory divisions.
33. **Inode** — file metadata + data pointers (no name).
34. **Directory entry** — name-to-inode mapping.
35. **Hard link** — another name for the same inode.
36. **Symbolic link** — a file containing a path to another file.
37. **Journaling** — logging changes before applying them for crash recovery.
38. **File descriptor** — integer handle to an open file (a capability).
39. **VFS** — uniform kernel interface over many filesystems.
40. **Seek time** — time to move the disk head to a track.
41. **DMA** — device-to-memory transfer without per-byte CPU work.
42. **RAID** — multiple disks combined for speed/redundancy.
43. **Hypervisor** — software running virtual machines.
44. **Namespace** — isolates what a process can see (containers).
45. **cgroup** — limits what a process can use (containers).
46. **Capability** — unforgeable token granting specific rights.
47. **ASLR** — randomizing memory layout to thwart exploits.
48. **Salt** — per-user random value making password hashes unique.
49. **CAP theorem** — consistency vs. availability under partition.
50. **EDF** — scheduling the task with the nearest deadline first.

---

## Appendix D — Glossary

Alphabetical reference of key terms used across Parts 1–6.

- **Address binding** — associating program addresses with memory locations (compile-time, load-time, or execution-time).
- **Aging** — incrementally increasing the priority of long-waiting processes to prevent starvation.
- **ASID/PCID** — Address-Space ID / Process-Context ID; tags TLB entries so they needn't be flushed on every context switch.
- **ASLR** — Address Space Layout Randomization; randomizes memory regions to hinder exploits.
- **Banker's algorithm** — deadlock-avoidance algorithm that grants requests only if the resulting state is safe.
- **Belady's anomaly** — increasing page frames increases faults under FIFO replacement.
- **Capability** — an unforgeable token held by a subject granting specific rights to an object.
- **cgroups** — Linux control groups; meter and limit resource usage (CPU, memory, I/O) for process groups.
- **Context switch** — saving the state of one process/thread and restoring another's.
- **Copy-on-write (COW)** — sharing pages until one party writes, then copying lazily.
- **Critical section** — code that accesses shared data and must run exclusively.
- **Deadlock** — a set of processes each waiting for a resource held by another in the set.
- **Demand paging** — bringing pages into memory only on first access.
- **Dispatcher** — the component that performs the context switch to the scheduled process.
- **DMA** — Direct Memory Access; device-memory transfer bypassing per-byte CPU work.
- **EAT** — Effective Access Time; the average memory-access time accounting for TLB hits/misses or page faults.
- **EDF** — Earliest-Deadline-First; dynamic-priority real-time scheduler.
- **Exception** — a synchronous CPU-detected error (e.g., divide-by-zero, page fault).
- **External fragmentation** — free memory split into unusable gaps between allocations.
- **File descriptor** — a per-process integer handle to an open file (a capability).
- **Frame** — a fixed-size block of physical memory.
- **GIL** — Global Interpreter Lock; serializes Python bytecode execution in CPython.
- **HAL** — Hardware Abstraction Layer; isolates the OS from hardware specifics (Windows).
- **Hard link** — an additional directory entry referencing the same inode.
- **Hypervisor/VMM** — software that creates and runs virtual machines.
- **Inode** — on-disk structure holding a file's metadata and block pointers (not its name).
- **Internal fragmentation** — wasted space within an allocated block.
- **Interrupt** — an asynchronous hardware-generated signal to the CPU.
- **IPC** — Inter-Process Communication (pipes, shared memory, message queues, sockets, signals).
- **Journaling** — logging intended changes before applying them for crash recovery.
- **Kernel mode** — privileged CPU mode allowing all instructions and memory access.
- **Least privilege** — granting each component only the privileges it needs.
- **Livelock** — processes change state in response to each other but make no progress.
- **LRU** — Least Recently Used page-replacement policy.
- **MLFQ** — Multi-Level Feedback Queue scheduler.
- **MMU** — Memory Management Unit; performs virtual-to-physical translation.
- **Monolithic kernel** — all OS services run in one kernel address space.
- **Microkernel** — minimal kernel; most services run as user-space servers.
- **Mutex** — a mutual-exclusion lock with ownership.
- **Namespace** — Linux mechanism isolating a process's view of a global resource.
- **NX/DEP** — No-eXecute / Data Execution Prevention; marks memory non-executable.
- **OPT** — the optimal (clairvoyant) page-replacement benchmark.
- **Orphan** — a live process whose parent has terminated (re-parented to init).
- **Page** — a fixed-size block of virtual memory.
- **Page fault** — a trap caused by accessing a page not in physical memory.
- **Page table** — maps virtual pages to physical frames.
- **Paging** — fixed-size memory management eliminating external fragmentation.
- **PCB** — Process Control Block; the kernel's per-process record.
- **Priority inversion** — a high-priority task delayed by a lower-priority lock-holder.
- **Process** — a program in execution with its own address space.
- **RAID** — Redundant Array of Independent Disks.
- **Race condition** — timing-dependent incorrect behavior on shared data.
- **RM** — Rate-Monotonic; fixed-priority real-time scheduler (shorter period = higher priority).
- **ROP** — Return-Oriented Programming; exploit technique chaining existing code gadgets.
- **Salt** — per-user random value added before hashing a password (not secret).
- **Pepper** — a secret value (stored separately) added before hashing (secret).
- **Segmentation** — variable-size, logically meaningful memory divisions.
- **Semaphore** — a counter used for signaling and limiting concurrent access.
- **Spinlock** — a lock that busy-waits.
- **Starvation** — perpetual denial of a resource to a process.
- **Symbolic link** — a file containing a path to another file.
- **System call** — a controlled request from user space for a kernel service.
- **Thrashing** — excessive paging that collapses useful throughput.
- **Thread** — an execution stream sharing its process's address space.
- **TLB** — Translation Lookaside Buffer; caches recent address translations.
- **Trap** — a synchronous, intentional transfer to the kernel (e.g., a system call).
- **VFS** — Virtual File System; uniform interface over multiple filesystems.
- **Virtual memory** — an address space abstraction larger than physical RAM.
- **Working set** — the set of pages a process actively uses in a time window.
- **Zombie** — a terminated process whose exit status has not yet been reaped.

---

## Appendix E — Formula Sheet

The quantitative core, with the verified worked references from Parts 1–5.

**Scheduling metrics**

```
Turnaround time = Completion time − Arrival time
Waiting time    = Turnaround time − Burst (CPU) time
Response time   = First-CPU time − Arrival time
Throughput      = (number of processes completed) / (time interval)
CPU utilization = (busy time) / (total time)
Average X       = (sum over all processes of X) / (number of processes)
```

**Memory / address translation**

```
Number of pages           = (virtual address space size) / (page size)
                          = 2^(virtual_addr_bits) / 2^(offset_bits) = 2^(page_number_bits)
Number of frames          = (physical memory size) / (frame size)
Offset bits               = log2(page size)
Single-level page table   = (number of pages) × (page-table-entry size)
   e.g. 32-bit VA, 4KB pages, 4-byte PTE: 2^20 entries × 4 B = 4 MB per process
Virtual address           = (page number, offset)
Physical address          = (frame number × frame size) + offset
```

**Effective Access Time (EAT) — paging with a TLB**

```
EAT = (TLB hit ratio) × (TLB access + memory access)
    + (TLB miss ratio) × (TLB access + page-table access(es) + memory access)

Simplified two-term form (hit ratio h, memory time m, negligible TLB time):
EAT = h × m + (1 − h) × 2m          (one extra memory ref to walk a 1-level table)
   e.g. h = 0.8, m = 100 ns: EAT = 0.8×100 + 0.2×200 = 120 ns
```

**Effective Access Time — demand paging**

```
EAT = (1 − p) × (memory access time) + p × (page-fault service time)
   where p = page-fault rate
   e.g. m = 100 ns, fault = 8 ms = 8,000,000 ns, p = 0.001:
        EAT = 0.999×100 + 0.001×8,000,000 ≈ 8100 ns  (~80× slowdown from a 0.1% fault rate)
```

**Page-replacement reference results (verified in Part 2)**

```
Reference string 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 1 7 0 1, 3 frames:
   FIFO = 15 faults,  LRU = 12 faults,  OPT = 9 faults
Belady's anomaly (FIFO), string 1 2 3 4 1 2 5 1 2 3 4 5:
   3 frames = 9 faults,  4 frames = 10 faults   (more frames, more faults)
```

**Disk performance**

```
Disk access time = Seek time + Rotational latency + Transfer time
Average rotational latency = (1 / (2 × rotations-per-second)) = half a revolution
   e.g. 7200 RPM → 7200/60 = 120 rps → avg latency = 1/(2×120) s = 4.17 ms
Total head movement = sum of |consecutive head positions| over the service order
```

**Disk-scheduling reference totals (verified in Part 3)**

```
Queue {98,183,37,122,14,124,65,67}, head = 53, range 0–199:
   FCFS = 640,  SSTF = 236,  SCAN = 331,  C-SCAN = 382,  LOOK = 299,  C-LOOK = 322
   (head movement in cylinders)
```

**Real-time scheduling (verified in Part 5)**

```
Task utilization:        U_i = C_i / T_i      Total: U = Σ U_i
Rate-Monotonic bound:    U ≤ n(2^(1/n) − 1)   (sufficient, not necessary)
   n=1 →1.000, n=2 →0.828, n=3 →0.780, n=4 →0.757, n=5 →0.743, n→∞ → ln2 ≈ 0.693
EDF schedulability:      U ≤ 1                (exact: necessary AND sufficient, D = T)
Response-time analysis:  R_i = C_i + Σ_(j higher prio) ⌈R_i / T_j⌉ × C_j   (iterate to fixpoint)
   Verified example: τ1(C=2,T=5), τ2(C=4,T=7): U=0.971;
      RM → τ2 response time R=8 > deadline 7 ⇒ MISS;  EDF (U≤1) ⇒ all deadlines met.
```

**RAID capacity / fault tolerance**

```
RAID 0 (stripe):   usable = N disks,        tolerates 0 failures
RAID 1 (mirror):   usable = N/2,            tolerates 1 (per mirror pair)
RAID 5 (1 parity): usable = N−1 disks,      tolerates 1 failure
RAID 6 (2 parity): usable = N−2 disks,      tolerates 2 failures
RAID 10:           usable = N/2,            tolerates ≥1 (one per mirror)
Parity (RAID 5):   P = D1 ⊕ D2 ⊕ … ⊕ Dn ;   lost block = XOR of survivors with parity
```

---

## Appendix F — Mnemonics

Memory aids for the things people most often forget under pressure.

- **Four Coffman (deadlock) conditions → "MHNC" / "Must Have No Choice":** **M**utual exclusion, **H**old-and-wait, **N**o preemption, **C**ircular wait. *All four* required.
- **Deadlock handling strategies → "PAD-I":** **P**revention, **A**voidance, **D**etection (& recovery), **I**gnore (ostrich).
- **Process states → "NRRWT":** **N**ew → **R**eady → **R**unning → **W**aiting → **T**erminated.
- **Scheduling metrics you want to *minimize* → "WRT":** **W**aiting, **R**esponse, **T**urnaround. (Maximize utilization & throughput.)
- **Bell–LaPadula (confidentiality) → "Read Down, Write Up" (no read up, no write down).** It protects *secrets*, so secrets can't flow *down*.
- **Biba (integrity) → "Read Up, Write Down" (no read down, no write up).** The mirror of BLP; it protects *integrity*, so dirt can't flow *up*. (BLP and Biba are opposites — remember one, flip it for the other.)
- **Paging vs. segmentation fragmentation → "PI-SE":** **P**aging → **I**nternal; **SE**gmentation → **E**xternal (and external is the one with gaps *between* things, like seats in a theater).
- **Stack-algorithm (Belady-immune) replacers → "LO":** **L**RU and **O**PT. FIFO is *not* in the club, so FIFO *can* misbehave.
- **CIA triad → Confidentiality, Integrity, Availability.** (And the attacks mirror them: disclosure, tampering, denial-of-service.)
- **Disk-scheduling family → "F-S-S-C-L-L":** FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK. SCAN = elevator; the "C" ones jump back to start; LOOK variants don't go to the disk edge.
- **fork doubling → "2 to the n":** n forks ⇒ 2ⁿ processes. (Picture a binary tree of depth n.)
- **RR quantum → "Goldilocks":** too small = overhead, too big = FCFS, just right = responsive.
- **Salt vs. pepper → "Salt's on the table (public, per-user); pepper's in the cupboard (secret, site-wide)."**
- **RM priority rule → "Faster heartbeat, higher priority":** shorter period ⇒ higher fixed priority.
- **Type-1 vs Type-2 hypervisor → "1 is closer to the metal":** Type-1 sits directly on hardware; Type-2 sits on a host OS.

---

## Appendix G — Linux and Windows Command Reference

Practical commands that demonstrate the concepts — useful for labs, vivas, and "have you actually used this?" interview moments.

**Linux — processes & scheduling**

```
ps aux / ps -ef         list all processes
top / htop              live process/resource monitor
pstree                  process hierarchy (see parent/child, init as root)
kill -9 PID             send SIGKILL (uncatchable terminate)
kill -15 PID            send SIGTERM (graceful, default)
nice -n 10 cmd          start a process with lower priority (higher nice = lower prio)
renice -n -5 -p PID     change a running process's priority
taskset -c 0,1 cmd      pin a process to CPUs 0 and 1 (affinity)
&  /  jobs  /  fg  /  bg  job control (background/foreground)
strace -p PID           trace the system calls a process makes
```

**Linux — memory**

```
free -h                 total/used/free memory and swap
vmstat 1                virtual-memory + paging stats each second (si/so = swap in/out)
cat /proc/meminfo       detailed memory info
cat /proc/PID/maps      a process's virtual address-space layout
pmap PID                memory map of a process
```

**Linux — files & disk**

```
ls -li                  list with inode numbers (-i) and permissions
stat file               full inode metadata (size, links, timestamps)
ln target hardlink      create a hard link
ln -s target symlink    create a symbolic link
df -h                   filesystem disk usage
du -sh dir              size of a directory tree
lsof                    list open files (find the deleted-but-open space hog)
mount / umount          attach/detach filesystems
iostat -x 1             per-device I/O statistics
```

**Linux — containers / namespaces / cgroups**

```
lsns                    list namespaces
unshare --pid --fork    run a process in a new PID namespace
cat /proc/PID/cgroup    show a process's cgroups
docker ps / docker run  manage containers
nsenter -t PID -n       enter another process's namespace
```

**Windows — equivalents**

```
tasklist                list processes (≈ ps)
taskkill /PID n /F      force-kill a process (≈ kill -9)
Get-Process             PowerShell process list
Get-Process | Sort CPU  sort by CPU
wmic process list       process details
perfmon / resmon        Performance Monitor / Resource Monitor (≈ top)
systeminfo              memory and system summary
Get-Counter             live performance counters (PowerShell)
icacls file             view/edit a file's ACL (DACL)
fsutil                  filesystem utilities (e.g., hardlink create)
mklink /H link target   hard link;  mklink link target  → symbolic link
```

> **Interview tip:** being able to say "I'd run `vmstat 1` and watch the `si`/`so` columns — sustained swap-in/swap-out means thrashing" or "`lsof | grep deleted` finds the deleted-but-still-open file eating my disk" turns textbook knowledge into demonstrated competence.

---

## Appendix H — One-Page Cheat Sheet

Everything compressed to the absolute essentials — the single page to scan minutes before walking in.

**Modes & entry:** mode bit (user/kernel); enter kernel via **system call (trap)**, **interrupt** (async, hardware), **exception** (sync, error). Privileged instructions trap in user mode.

**Process = address space + PCB.** States: New→Ready→Running→Waiting→Terminated. `fork` (COW copy, returns twice: child PID / 0), `exec` (replace image), `wait` (reap). **Zombie** = dead, unreaped; **Orphan** = parent dead, adopted by init. **Thread** shares address space; cheaper switch (no TLB flush).

**Scheduling:** FCFS (convoy effect) · SJF/SRTF (optimal avg wait, starves, needs burst times) · RR (quantum: too small = overhead, too big = FCFS) · Priority (starvation → **aging**) · MLFQ (adaptive, favors interactive). Metrics: turnaround = completion−arrival; waiting = turnaround−burst; response = first run−arrival. Linux: O(1)→CFS(vruntime+RB-tree)→EEVDF.

**Sync:** race condition on shared data → need **mutual exclusion + progress + bounded wait**. Mutex (ownership) vs semaphore (counter). Spinlock = busy-wait (short CS, multicore only). `volatile` ≠ thread-safe.

**Deadlock:** four conditions **(mutual exclusion, hold-and-wait, no preemption, circular wait)** — all required. Handle: Prevent / Avoid (**Banker's**, needs max claims, checks **safe state**) / Detect+recover / Ignore (ostrich). Cycle ⇒ deadlock only for single-instance resources.

**Memory:** MMU translates virtual→physical every access; **TLB** caches translations. **Paging** (fixed; **internal** fragmentation; no external; multi-level tables for sparse spaces). **Segmentation** (variable; **external** fragmentation). Fit: first/best/worst (first usually wins).

**Virtual memory:** **demand paging** (load on first access; **page fault** → fetch from disk). EAT = (1−p)·m + p·fault; tiny p → huge slowdown (fault ≈ ms vs RAM ≈ ns). Replacement: FIFO (Belady's anomaly!), OPT (benchmark), LRU & OPT = **stack algorithms** (anomaly-immune), Clock (LRU approx). **Thrashing** = all paging, no work → fix by *reducing* multiprogramming; **working set** = active pages.

**File systems:** **inode** = metadata + block pointers (NOT name); name lives in **directory entry**. Allocation: contiguous / linked / **indexed (inode: direct + single/double/triple indirect)**. **Hard link** = same inode; **symlink** = path (can dangle). **Journaling** = log before write (metadata by default). **fd** = capability. **VFS** = uniform interface over filesystems. Deleted-but-open file keeps its space.

**Disk:** access = seek + rotational latency + transfer. Scheduling: FCFS / **SSTF** (starves) / **SCAN** (elevator) / C-SCAN / LOOK / C-LOOK — minimize seek (**irrelevant on SSDs**). Reference (head=53): FCFS 640, SSTF 236, SCAN 331, C-SCAN 382, LOOK 299, C-LOOK 322.

**I/O:** polling → interrupts → **DMA** (bulk transfer, frees CPU). MMIO vs port-mapped. **RAID**: 0 stripe (no redundancy), 1 mirror, 5 distributed parity (1 fault, small-write problem), 6 double parity (2 faults), 10 mirror+stripe. *RAID ≠ backup.*

**Security:** **protection** (internal mechanism) vs **security** (vs. attackers). **Least privilege.** Access matrix → **ACL** (with object; easy revoke) vs **capability** (with subject; easy delegate). DAC/MAC/RBAC; Bell-LaPadula (confidentiality, no read-up/write-down) vs Biba (integrity, mirror). **CIA triad.** Passwords: never plaintext → hash → **+ unique salt** (kills rainbow tables) → **slow memory-hard** (bcrypt/scrypt/Argon2) → +pepper. Hashing ≠ encryption (one-way). Buffer overflow → defenses: canary, **NX** (but ROP bypasses), ASLR, CFI → memory-safe languages.

**Virtualization:** **Popek-Goldberg**: trap-and-emulate works iff sensitive ⊆ privileged. x86 violated it (17 sensitive-but-unprivileged) → binary translation (VMware) / paravirt (Xen) / **hardware VT-x/AMD-V** + EPT/NPT. **Type-1** (bare-metal) vs **Type-2** (hosted). **Containers** = namespaces (isolate view) + cgroups (limit usage), share host kernel — lighter than VMs, weaker boundary, can't run a different OS.

**Distributed:** no shared memory / no global clock / partial failure. **RPC** (hides plumbing; leaks via partial failure & latency). **Lamport clocks** (a→b ⇒ C(a)<C(b); converse false → vector clocks). **CAP** (P mandatory; trade C vs A under partition). **FLP** (no guaranteed async consensus with 1 failure).

**Real-time:** predictability > speed; **hard** (miss = failure) vs **soft**. **RM** (fixed priority, shorter period = higher; bound U ≤ n(2^(1/n)−1) → ln2; predictable overload). **EDF** (dynamic, nearest deadline; exact U ≤ 1; domino under overload). **Priority inversion** → priority inheritance/ceiling (Mars Pathfinder).

---

*End of Part 6 — and of the complete course. This final installment consolidated the whole syllabus: forty Tricky/Trap questions targeting the precise misconceptions examiners exploit (each reduced to one of four recognizable shapes), 100 interview questions, 50 viva questions, 50 one-liners, a full glossary, a formula sheet whose every number matches the verified worked examples in Parts 1–5 (the page-fault counts, the disk-scheduling totals, the RM/EDF bounds and the τ₂-misses-at-8 example), mnemonics, real Linux/Windows commands, and a single-page cheat sheet. Across the six parts the throughline has been constant — the operating system exists to multiplex scarce hardware safely among programs that don't trust each other, and almost every mechanism in it is a deliberate trade of one good thing (speed, simplicity, utilization) for another (safety, isolation, predictability). Understanding the trade, not memorizing the term, is what turns these notes into knowledge. Good luck in the exam and the interview.*
