# Operating Systems — Complete Course Notes & Interview Compendium
### Part 1 of a multi-part series · Foundations + Process Management + Concurrency

> **Scope of Part 1.** This part covers the foundational unit and the entire process/concurrency core: Introduction, Evolution, Types, Architecture, System Calls, OS Services, User vs Kernel mode, Interrupts/Traps/Exceptions, Boot Process, Process Management, Threads, CPU Scheduling, Synchronization, and Deadlocks. Memory management, file systems, I/O, security, virtualization, containers, distributed/real-time OS, and the Linux/Windows internals + appendices arrive in subsequent parts (each beginning with a `## Continuation (Part N)` marker, no repeated content).
>
> **How to read this.** Each topic moves from *why it exists* → *the core insight* → *how it actually works* → *trade-offs* → *interview questions graded Easy/Medium/Hard*. Tricky/trap questions for the whole syllabus are deliberately deferred to a single final section in the last part, exactly as a good interviewer would: traps land hardest after you think you understand.
>
> **A note on sources.** OS fundamentals are stable, well-established knowledge. Where I cite, I lean on the canonical texts — Silberschatz/Galvin/Gagne *Operating System Concepts* (the "dinosaur book"), Tanenbaum *Modern Operating Systems*, Arpaci-Dusseau *Operating Systems: Three Easy Pieces* (OSTEP, free online), and Bryant & O'Hallaron *Computer Systems: A Programmer's Perspective* (CSAPP) — plus primary sources (Dijkstra's papers, the Linux kernel docs, POSIX) where a specific claim deserves them. I distinguish **fact** from **interpretation** and flag genuine debates.

---

## Table of Contents

- [1. Introduction to Operating Systems](#1-introduction-to-operating-systems)
- [2. Evolution of Operating Systems](#2-evolution-of-operating-systems)
- [3. Types of Operating Systems](#3-types-of-operating-systems)
- [4. Operating System Architecture](#4-operating-system-architecture)
- [5. System Calls](#5-system-calls)
- [6. Operating System Services](#6-operating-system-services)
- [7. User Mode vs Kernel Mode](#7-user-mode-vs-kernel-mode)
- [8. Interrupts, Traps, and Exceptions](#8-interrupts-traps-and-exceptions)
- [9. The Boot Process](#9-the-boot-process)
- [10. Process Management](#10-process-management)
- [11. Threads](#11-threads)
- [12. CPU Scheduling](#12-cpu-scheduling)
- [13. Process Synchronization](#13-process-synchronization)
- [14. Deadlocks](#14-deadlocks)
- [Roadmap for Parts 2+](#roadmap-for-parts-2)

---

## 1. Introduction to Operating Systems

### 1.1 What an OS actually is — from first principles

Start with the bare machine. A modern computer is a pile of indifferent hardware: a CPU that blindly fetches and executes instructions, a hierarchy of memories with wildly different speeds, and a zoo of devices (disks, NICs, GPUs, keyboards) each speaking its own electrical dialect. Left alone, this hardware has no notion of a "program," a "file," or a "user." It only knows voltages and clock edges.

An **operating system** is the software layer that turns that indifferent hardware into something programmable, shareable, and safe. Two definitions, both correct, capture the two halves of its job:

- **Resource manager (bottom-up view).** The OS arbitrates access to the CPU, memory, and devices among competing programs, deciding *who gets what, when, and for how long*. This is Tanenbaum's preferred framing.
- **Extended/virtual machine (top-down view).** The OS hides ugly hardware behind clean abstractions — a process instead of a raw CPU, an address space instead of physical RAM, a file instead of disk sectors. Programs talk to these abstractions and never touch hardware directly.

> **The single deepest idea in all of OS.** Almost every OS concept is one of two things: a **virtualization** (make one physical resource look like many private ones — CPU → processes, RAM → address spaces) or a **protection boundary** (stop one program from corrupting another or the OS itself). If you remember only one sentence from this entire document, make it that one. OSTEP organizes its whole curriculum around three pillars — *virtualization, concurrency, persistence* — and the first is the load-bearing one.

#### Real-world analogy

Think of an OS as the **operating staff of a busy restaurant kitchen**. The raw kitchen (hardware) has ovens, counters, and ingredients but no coordination. The head chef (scheduler) decides which cook gets the stove next; the expediter (memory manager) makes sure two cooks aren't grabbing the same cutting board; the pass (system-call interface) is the only window through which the dining room (user programs) may request anything. Diners never walk into the kitchen and grab a pan — that boundary is exactly the user/kernel divide.

### 1.2 Why we need one — the motivation

Without an OS, every application would have to:

1. Talk to each disk model's controller directly (thousands of device variants).
2. Manually avoid stepping on other programs' memory.
3. Time-share the CPU cooperatively and hope no one cheats.
4. Re-implement file systems, networking stacks, and security from scratch.

This is not hypothetical. Early machines (1940s–early 1950s) genuinely had *no* OS — programmers booked the whole machine, loaded programs via switches or punched cards, and a single bug meant a wasted multi-hour slot. The OS exists because **abstraction, multiplexing, and protection are too expensive and too dangerous to leave to each application**.

### 1.3 The three core responsibilities

| Responsibility | What it virtualizes / protects | Key abstraction | Covered in |
|---|---|---|---|
| **Process / CPU management** | The single CPU | Process, thread | §10–§12 |
| **Memory management** | Physical RAM | Virtual address space | Part 2 |
| **Storage / I/O management** | Disks & devices | File, device file | Part 2 |

Concurrency (correctly sharing all of the above) and security (enforcing the protection boundary) cut across all three.

### 1.4 Where the OS sits — the layered picture

```
        +---------------------------------------------------+
        |     User Applications (browser, gcc, bash...)      |  user mode
        +---------------------------------------------------+
        |   Libraries / runtime (libc, glibc, Win32 API)    |  user mode
        +======================= syscall boundary ==========+  <-- the protection line
        |                Operating System Kernel            |  kernel mode
        |  scheduler | VM/memory | file systems | drivers   |
        +---------------------------------------------------+
        |                   Hardware (CPU, RAM, devices)    |
        +---------------------------------------------------+
```

The `=====` line is the most important line in computer security. Everything above it is *untrusted* and runs with limited privilege; everything below runs with full hardware access. We will return to this boundary in §5, §7, and §8.

### 1.5 Advantages, disadvantages, applications

- **Advantages:** hardware abstraction (write once, run on many devices), safe multiplexing (many programs/users share one machine), protection and isolation, resource utilization (a blocked program yields the CPU), and a consistent programming model.
- **Disadvantages / costs:** overhead (every syscall, context switch, and page fault costs cycles), complexity (the Linux kernel is ~30+ million lines and a huge attack surface), and the OS itself is a single point of failure — a kernel bug can crash everything.
- **Applications:** literally every general-purpose computing device — servers, laptops, phones (Android = Linux kernel; iOS = Darwin/XNU), routers, cars, satellites, and the microcontroller in your microwave (often a tiny RTOS).

---

#### Interview Questions — Introduction

##### Easy

> **Q1. Define an operating system in one sentence, then give the two classical viewpoints.** · *Difficulty: Easy · ~1 min*
>
> **Answer.** An OS is the software layer between hardware and applications that manages resources and provides abstractions. The two viewpoints: **resource manager** (arbitrates CPU/memory/I/O among programs) and **extended machine** (hides hardware behind clean abstractions like processes and files).
>
> **Common mistake.** Saying "an OS is software like Windows/Linux" — that names instances, not the concept. Interviewers want the *function*, not examples.

> **Q2. Name three resources an OS manages and the abstraction it offers for each.** · *Easy · ~1 min*
>
> **Answer.** CPU → process/thread; RAM → virtual address space; disk → file. (Bonus: NIC → socket.)

##### Medium

> **Q3. Why can't applications just talk to hardware directly? Give a concrete failure mode.** · *Medium · ~3 min*
>
> **Answer & explanation.** Two reasons: **portability** (each app would need driver code for every disk/NIC model) and **protection** (a buggy or malicious app could overwrite another's memory or the OS itself, or monopolize the CPU). Concrete failure: without a protection boundary, a wild pointer write in one program could corrupt the page tables, taking down the whole machine — exactly the situation on cooperative, unprotected systems like classic Mac OS (pre-OS X) and Windows 9x, where one app's crash routinely froze everything.
>
> **Interview framing.** Tie it back to the two OS jobs: direct hardware access defeats both *abstraction* and *protection*.

##### Hard

> **Q4. The OS is "just another program." How does it gain privileges that user programs don't, and what stops a user program from simply granting itself those privileges?** · *Hard · ~5–7 min*
>
> **Answer.** Privilege is enforced **in hardware**, not by software honor system. The CPU has a *mode bit* (or privilege rings — x86 rings 0–3). In kernel mode, privileged instructions (modify page tables, mask interrupts, perform raw I/O, change the mode bit) are legal; in user mode, executing any of them traps to the kernel. A user program cannot flip the mode bit because *the instruction to flip it is itself privileged* — attempting it from user mode causes a fault that the kernel handles. The only sanctioned way to gain kernel privilege is the controlled doorway of a **system call / trap**, which jumps to a *kernel-chosen* entry point, not an address of the attacker's choosing. This is the architectural foundation of all OS protection; we dissect it in §5 and §7.
>
> **Why this is the "hard" version.** It forces you to articulate that protection is rooted in hardware (mode bit + privileged instruction trapping), and that the syscall entry point is fixed by the kernel — the two facts that close the obvious "why can't I just escalate myself?" loophole.

##### Further reading — Introduction
- Silberschatz, *Operating System Concepts*, Ch. 1.
- Tanenbaum, *Modern Operating Systems*, Ch. 1.
- Arpaci-Dusseau, *OSTEP*, "A Dialogue on the Book" + "Introduction to Operating Systems" (free: https://pages.cs.wisc.edu/~remzi/OSTEP/).
- MIT 6.1810 (Operating System Engineering) lecture 1.

---

## 2. Evolution of Operating Systems

> History here is not trivia — each OS feature was a *response to a specific economic or technical pain*. Knowing the pain makes the feature unforgettable.

### 2.1 The generations, and the problem each solved

**Phase 0 — No OS / bare machine (1945–~1955).** Programmers operated machines like the ENIAC by plugboard/switches, later by punched cards. The CPU sat idle while a human loaded the next job. *Pain: human setup time dwarfed compute time; the most expensive resource (the machine) was mostly idle.*

**Phase 1 — Batch systems (mid-1950s).** A human operator collected jobs onto a tape; a small **resident monitor** (the proto-OS) loaded and ran them one after another with no human between jobs. *Solved:* setup idle time. *New pain:* still serial — while a job waits on slow I/O (card reader, tape), the CPU idles.

**Phase 2 — Multiprogramming (1960s).** Keep *several* jobs in memory at once. When the running job blocks on I/O, the OS switches the CPU to another ready job. This is the birth of the **scheduler** and of **memory protection** (jobs must not corrupt each other). IBM's OS/360 is the canonical example. *Solved:* CPU idle during I/O. *New pain:* batch turnaround is still slow for interactive work — you submit and wait.

**Phase 3 — Time-sharing (mid-1960s onward).** Multiprogramming + rapid switching gives each interactive user the *illusion* of a private machine. CTSS (MIT, ~1961) pioneered it; **Multics** (MIT/Bell Labs/GE, started ~1965) was the ambitious follow-on. *Solved:* interactivity for many simultaneous users. Introduced the need for serious **scheduling fairness**, **virtual memory**, and **file system protection**.

**Phase 4 — UNIX and the minicomputer era (1969→).** Ken Thompson and Dennis Ritchie at Bell Labs, having left the bloated Multics project, built **UNIX** in 1969 on a PDP-7 — small, elegant, and (after being rewritten in C in 1973) *portable*, which was revolutionary: an OS that wasn't welded to one machine. UNIX's design (everything is a file, small composable tools, the fork/exec model) underpins Linux, macOS, Android, and the BSDs to this day.

**Phase 5 — Personal computers & GUIs (late 1970s–1990s).** CP/M, then MS-DOS (1981), then GUI systems (Apple Lisa/Macintosh 1983–84, drawing on Xerox PARC; Windows). Early PC OSes *regressed* on protection (DOS and Windows 9x had little memory isolation) because hardware was cheap and single-user — a reminder that OS features track economics, not just elegance.

**Phase 6 — Networked, distributed, mobile, cloud (1990s→now).** Networking moved into the kernel; then virtualization (VMware 1999, hardware virt extensions mid-2000s) let one machine host many OSes; then containers (cgroups + namespaces in Linux, popularized by Docker, 2013) sliced isolation finer; then mobile (iOS/Android, 2007–08) and cloud reshaped what "the machine" even means.

### 2.2 Timeline at a glance

| Year(s) | Milestone | Driving problem |
|---|---|---|
| ~1955 | Resident monitor / batch | Eliminate human setup between jobs |
| ~1961 | CTSS time-sharing | Interactive use by many users |
| ~1964–65 | Multics begins | A "computing utility" with VM + security |
| **1969** | **UNIX created (Thompson, Ritchie, Bell Labs)** | A simpler, portable OS |
| 1973 | UNIX rewritten in C | Portability across hardware |
| 1981 | MS-DOS | Cheap single-user PCs |
| 1984 | Macintosh GUI | Usability for non-experts |
| 1991 | Linux kernel (Torvalds) | Free UNIX-like kernel for the 386 |
| 1993 | Windows NT | Protected, multi-user PC OS |
| 2007–08 | iOS / Android | Pocket-sized, power-constrained computing |
| 2013 | Docker popularizes containers | Lightweight, fast, dense isolation |

> **Anecdote.** The name "UNIX" was a pun on "Multics" — where Multics tried to do *everything*, UNIX deliberately did *one user thing well* ("UNICS", uniplexed vs multiplexed). The lesson — *worse is better*, simplicity beats completeness — became a guiding philosophy of systems design, later crystallized by Richard Gabriel in his 1991 essay *"Worse Is Better."*

---

#### Interview Questions — Evolution

##### Easy

> **Q1. What problem did multiprogramming solve over simple batch processing?** · *Easy · ~1 min*
>
> **Answer.** It kept the CPU busy during a job's I/O waits by switching to another ready job in memory. Batch ran one job to completion (CPU idle during its I/O); multiprogramming overlapped computation of one job with I/O of another.

> **Q2. Who created UNIX, where, and in what year?** · *Easy · ~30 sec*
>
> **Answer.** Ken Thompson and Dennis Ritchie at Bell Labs, 1969.

##### Medium

> **Q3. Time-sharing and multiprogramming both keep multiple jobs in memory. What's the real difference?** · *Medium · ~3 min*
>
> **Answer.** Multiprogramming optimizes for **throughput/CPU utilization** — it switches only when the running job blocks. Time-sharing optimizes for **response time/interactivity** — it switches *frequently and pre-emptively* (on a timer) so every user feels responsive, even if the running job hasn't blocked. Time-sharing = multiprogramming + preemptive timer switching + interactivity goals. The added machinery: a timer interrupt, preemption, and fairness-oriented scheduling.

##### Hard

> **Q4. Why was rewriting UNIX in C (1973) more historically significant than any single feature it had?** · *Hard · ~4 min*
>
> **Answer.** Before C, OSes were written in machine-specific assembly, so an OS was effectively married to one hardware family. Writing UNIX in a portable high-level language meant the *same* OS source could be recompiled for new machines with modest effort. This decoupled OS from hardware — enabling UNIX (and its descendants) to spread across architectures and making the OS a portable platform rather than a hardware accessory. It's arguably the moment "the OS" became an independent industry. The deeper principle: *portability is an architectural property won by abstraction (a language), not a feature you bolt on later.*

##### Further reading — Evolution
- Ritchie & Thompson, "The UNIX Time-Sharing System," *CACM*, 1974 (primary source).
- Tanenbaum, *Modern Operating Systems*, Ch. 1.2 (History).
- Richard Gabriel, "Worse Is Better," 1991.

---

## 3. Types of Operating Systems

### 3.1 The taxonomy and *why each exists*

Different workloads have different cost functions. An OS "type" is really a *set of design choices tuned to optimize a particular metric*.

| Type | Optimizes for | Core mechanism | Example |
|---|---|---|---|
| **Batch** | Throughput | Queue jobs, no interaction | Old mainframe payroll runs |
| **Multiprogramming** | CPU utilization | Switch on I/O block | OS/360 |
| **Time-sharing / multitasking** | Response time | Preemptive timer slices | UNIX, Linux desktop |
| **Real-time (RTOS)** | *Predictability* (deadlines) | Bounded, often priority-based scheduling | VxWorks, FreeRTOS, QNX |
| **Distributed** | Scale / transparency | Multiple networked machines as one | Plan 9, Google's internal stack |
| **Network** | Resource sharing across machines | Each node keeps its own OS | Novell NetWare, server Linux |
| **Embedded** | Footprint / power | Minimal kernel, fixed function | RTOS in cars, IoT |
| **Mobile** | Power + responsiveness + security | Aggressive power mgmt, sandboxing | Android, iOS |

> **Crucial RTOS distinction.** "Real-time" does **not** mean "fast." It means **predictable** — the system *guarantees* a response within a bounded time. A **hard** RTOS treats a missed deadline as total failure (airbag deployment, flight control); a **soft** RTOS tolerates occasional misses with degraded quality (video streaming, VoIP). A blazing-fast general-purpose OS that *occasionally* pauses for 200 ms (say, for garbage collection or a page fault) is *worse* for hard real-time than a slower OS that *never* exceeds its bound. This is the single most-tested misconception about RTOS.

### 3.2 Distributed vs Network OS — the subtle one

- **Network OS:** each machine runs its own independent OS; you *explicitly* reach across the network (`ssh`, mounting a remote share). The user is aware of multiple machines.
- **Distributed OS:** the collection of machines presents itself as a *single* system — **transparency**. You run a program and it might execute on any node; you don't know or care which. True distributed OSes (Amoeba, Plan 9) are rare in pure form; today the idea survives in distributed *runtimes* and orchestration layers (Kubernetes) rather than a single distributed kernel.

---

#### Interview Questions — Types of OS

##### Easy

> **Q1. What does an RTOS guarantee that a normal OS doesn't?** · *Easy · ~1 min*
>
> **Answer.** A bounded, predictable response time — it meets deadlines deterministically. Not speed; *timing guarantees*.

##### Medium

> **Q2. Differentiate hard and soft real-time with an example of each.** · *Medium · ~2 min*
>
> **Answer.** Hard RT: missing a deadline is catastrophic — anti-lock braking, pacemaker, flight control. Soft RT: missing is undesirable but tolerable — video playback dropping a frame, a VoIP packet arriving late. The OS design differs: hard RT forbids unbounded operations (no demand paging in the critical path, bounded interrupt latency); soft RT can use best-effort scheduling with priorities.

##### Hard

> **Q3. Why is general-purpose Linux (stock) unsuitable for hard real-time, and what changes the answer?** · *Hard · ~5 min*
>
> **Answer.** Stock Linux optimizes average throughput and fairness, not worst-case latency. Sources of unbounded latency: non-preemptible kernel sections, interrupt handlers that run with interrupts disabled for variable durations, priority inversion, and demand paging (a page fault can stall for milliseconds). For hard RT you need *bounded worst-case* everything. The fix: the **PREEMPT_RT** patch set (now substantially merged into mainline) makes nearly all kernel code preemptible, converts most interrupt handlers into schedulable threads, and adds priority inheritance to mutexes to bound priority inversion — trading some average throughput for bounded latency. The principle: real-time is a *worst-case* property, and you buy it by making everything preemptible and bounding every operation, at the cost of average-case efficiency.

##### Further reading — Types
- Tanenbaum, *Modern OS*, Ch. 1.4.
- Linux PREEMPT_RT wiki (kernel.org real-time documentation).

---

## 4. Operating System Architecture

### 4.1 The central design tension

Every kernel architecture answers one question: **how much code runs in privileged kernel mode?** More in the kernel → faster (no boundary crossings) but less robust and harder to maintain. Less in the kernel → safer and more modular but slower (more boundary crossings / IPC). This single trade-off generated decades of debate.

### 4.2 Monolithic kernel

All core services — scheduler, memory manager, file systems, **device drivers**, network stack — run together in one address space in kernel mode.

```
        user processes
   ---------------------------- syscall boundary
   |   one big kernel address space            |
   |  sched | mem | fs | drivers | net | ipc   |  <- all in kernel mode
   ----------------------------
            hardware
```

- **Pros:** fast (intra-kernel calls are ordinary function calls — no IPC, no mode switches), mature, high performance.
- **Cons:** a bug in *any* driver can crash the whole kernel; huge, tightly coupled codebase; adding/updating a component traditionally meant rebuilding the kernel.
- **Examples:** classic UNIX, **Linux** (technically monolithic, but *modular* — see §4.5), the BSDs.

### 4.3 Microkernel

Keep only the bare minimum in kernel mode — typically just **IPC, basic scheduling, and low-level address-space management**. Everything else (file systems, drivers, network stack) runs as ordinary **user-space server processes** that communicate via message passing.

```
   FS server   driver server   net server   (all USER mode processes)
        \           |             /
         \          |            /   messages (IPC)
   ------------------------------------- 
   |    microkernel: IPC + sched + VM  |   <- tiny kernel
   -------------------------------------
            hardware
```

- **Pros:** robustness/isolation (a crashed driver kills only its server, which can be restarted — true in QNX, MINIX 3, seL4), modularity, smaller trusted computing base (seL4 is *formally verified* — a landmark proving a microkernel can be mathematically guaranteed correct).
- **Cons:** **performance** — what was a function call in a monolith becomes a message round-trip with context switches. Mach (the 1980s microkernel) was famously slower, which colored the debate for years. Modern microkernels (L4 family) cut IPC cost dramatically, largely answering the performance objection.
- **Examples:** QNX (cars, medical devices), MINIX 3, seL4, the Mach core inside macOS/iOS (though XNU is a hybrid).

> **The Tanenbaum–Torvalds debate (1992).** Andrew Tanenbaum (author of MINIX, a microkernel teaching OS) publicly argued that Linux's monolithic design was "obsolete" and that microkernels were the future. Linus Torvalds defended the monolith on pragmatic performance and simplicity grounds. History rendered a split verdict: Linux's monolith *won the market* on performance and momentum, but microkernel ideas (isolation, formal verification, driver restartability) won many *high-assurance* niches and influenced everyone. A perfect illustration that "best architecture" is workload-dependent, not absolute.

### 4.4 Hybrid kernel

A pragmatic middle: a monolithic-style kernel that borrows microkernel structuring, or a microkernel that pulls performance-critical servers back into kernel space.

- **Windows NT** (and all modern Windows): often called hybrid — it has a microkernel-influenced layered design (the "Executive," HAL, kernel) but runs major subsystems and most drivers in kernel mode for speed.
- **XNU (macOS/iOS):** Mach microkernel core + a BSD layer + I/O Kit, all sharing the kernel address space — microkernel heritage, monolithic performance posture.

### 4.5 Modular / loadable-module kernels

Linux is the key example: monolithic at runtime, but device drivers and many subsystems are **loadable kernel modules (LKMs)** that can be inserted (`insmod`/`modprobe`) and removed (`rmmod`) at runtime *without rebuilding or rebooting*. This captures much of the modularity benefit (don't ship every driver in the core image; load on demand) while keeping monolithic performance (a loaded module runs in kernel space as a function call, not over IPC).

### 4.6 Other structuring ideas

- **Layered (THE system, Dijkstra, 1968):** the kernel as strictly ordered layers, each using only the layer below. Clean and verifiable but rigid and slow (every cross-layer call has overhead); pure layering is rarely used today but the *idea* of disciplined dependency ordering survives everywhere.
- **Exokernel (MIT, 1990s):** push abstraction *out* of the kernel — the kernel only securely *multiplexes* raw hardware, and applications link "library OSes" that implement their own abstractions. Radical; influenced unikernels and modern research on application-specialized OSes.
- **Unikernel:** compile a single application *together with* just the OS functionality it needs into one bootable image — tiny, fast, secure attack surface, popular in some cloud/edge niches.

### 4.7 Comparison table — kernel architectures

| Dimension | Monolithic | Microkernel | Hybrid | Modular |
|---|---|---|---|---|
| Code in kernel mode | Almost all | Minimal (IPC/sched/VM) | Most | Core + loaded modules |
| Inter-component comms | Function calls | Message passing (IPC) | Mixed | Function calls |
| Performance | High | Lower (IPC overhead) | High | High |
| Fault isolation | Weak (one bug → crash) | Strong (restartable servers) | Medium | Weak |
| Trusted computing base | Large | Tiny | Large | Large |
| Examples | Linux, BSD | QNX, seL4, MINIX 3 | Windows NT, XNU | Linux (LKMs) |

---

#### Interview Questions — OS Architecture

##### Easy

> **Q1. In one line, what distinguishes a microkernel from a monolithic kernel?** · *Easy · ~1 min*
>
> **Answer.** A microkernel keeps only essentials (IPC, scheduling, basic VM) in kernel mode and pushes drivers/FS/network into user-space servers; a monolithic kernel runs all of those in kernel mode.

##### Medium

> **Q2. Is Linux a monolithic or a microkernel? Defend your answer.** · *Medium · ~2 min*
>
> **Answer.** Monolithic — drivers, file systems, and the network stack all run in kernel address space and call each other as functions. It is *modular* (loadable kernel modules), which gives runtime flexibility, but modularity ≠ microkernel: a loaded module still runs in kernel mode, not as an isolated user-space server. The classic trap is to call Linux a microkernel because it's "modular." It isn't.

##### Hard

> **Q3. Why are microkernels traditionally slower, and quantify where the cost comes from. How did L4 address it?** · *Hard · ~6 min*
>
> **Answer.** In a monolith, the file system calling a disk driver is a plain function call — a few nanoseconds. In a microkernel, the same interaction is: trap into the microkernel, copy/transfer the message, context-switch to the driver server, run it, context-switch back, return the reply. Each crossing costs a mode switch and often a TLB/cache disturbance; the context switches add scheduler and cache-pollution cost. On 1980s Mach, IPC was hundreds of cycles to microseconds, and chatty subsystems made many such calls per operation, so the overhead dominated. **L4** (Jochen Liedtke, 1990s) attacked this by making IPC the *one* thing the kernel optimizes to the metal — minimal message copying, register-based transfer for small messages, careful cache/TLB management — cutting IPC to tens of cycles and largely refuting "microkernels are inherently slow." The deeper lesson: the slowness was an *implementation* property of early microkernels, not a *fundamental* one — but it's only cheap if IPC is ruthlessly optimized and subsystems are designed to minimize crossings.
>
> **Common mistake.** Claiming microkernels are *inherently* slow. The L4 family disproves "inherent"; the cost is real but bounded by good IPC design.

##### Further reading — Architecture
- Liedtke, "On µ-Kernel Construction," SOSP 1995 (primary, L4).
- Klein et al., "seL4: Formal Verification of an OS Kernel," SOSP 2009.
- The 1992 Tanenbaum–Torvalds Usenet debate (comp.os.minix), widely archived.
- Silberschatz, Ch. 2.

---

## 5. System Calls

### 5.1 The problem: how does untrusted code ask the kernel for help?

A user program needs to read a file, allocate memory, or send a network packet — all of which require privileged operations. But the program runs in user mode and *cannot* execute privileged instructions. It also must not be allowed to jump to arbitrary kernel code (that would let an attacker run kernel logic of their choosing). The **system call** is the carefully designed, narrow, kernel-controlled doorway that resolves this.

> **Core insight.** A system call is the *only* sanctioned way to cross from user mode into kernel mode. It is a **controlled mode transition to a kernel-chosen entry point**. The "controlled" and "kernel-chosen" are what make it safe: the user supplies a *number* identifying which service it wants, not an *address* to jump to.

### 5.2 Mechanism — what actually happens on a syscall

Take `read(fd, buf, count)` on Linux/x86-64:

1. **Library wrapper.** Your code calls the C library function `read()`. glibc is the *wrapper*; the real work is a syscall.
2. **Set up arguments.** The wrapper places the **syscall number** in register `rax` (e.g. `read` = 0 on x86-64 Linux) and arguments in `rdi, rsi, rdx, r10, r8, r9` per the calling convention.
3. **Trap instruction.** It executes the dedicated instruction **`syscall`** (modern x86-64; older systems used `int 0x80`, a software interrupt). This atomically switches the CPU to kernel mode and jumps to a *fixed* address the kernel registered at boot (in the `LSTAR` MSR for `syscall`).
4. **Kernel entry / dispatch.** The kernel's entry stub saves user registers, switches to the kernel stack, and uses `rax` as an index into the **system call table** (`sys_call_table`) to find the right handler (`sys_read`).
5. **Validate & execute.** The handler **validates every argument** — crucially, it checks that `buf` points into the caller's *own* address space (never trust a user pointer), then performs the privileged work (reads from the file's buffer/disk).
6. **Return.** The result (bytes read, or a negative error) goes back in `rax`; the kernel restores user registers and executes `sysret`, dropping back to user mode at the instruction after `syscall`. glibc translates a negative return into `errno`.

```
  user                              kernel
  -----                             ------
  read(fd,buf,n)
    -> glibc wrapper
       mov rax, 0   ; syscall number for read
       mov rdi, fd
       ...
       syscall  ----------------->  [hardware: mode=kernel, jump to LSTAR]
                                    entry_SYSCALL_64:
                                      save user regs, switch to kstack
                                      call sys_call_table[rax]  -> sys_read
                                        validate buf (access_ok)
                                        copy_to_user(buf, ...)   <- the actual I/O
                                      result in rax
       <----------------- sysret    restore regs, mode=user
    return value
```

### 5.3 Why a *number*, not a function pointer?

If the user passed an address to jump to, they could jump anywhere in the kernel and bypass entry checks. Passing an *index* means the kernel fully controls the mapping from "what you asked for" to "code that runs," and can validate before doing anything. This indirection is the security crux.

### 5.4 Categories of system calls

| Category | Examples (POSIX) | Examples (Windows) |
|---|---|---|
| Process control | `fork`, `exec`, `exit`, `wait`, `kill` | `CreateProcess`, `ExitProcess`, `WaitForSingleObject` |
| File management | `open`, `read`, `write`, `close`, `lseek` | `CreateFile`, `ReadFile`, `WriteFile` |
| Device management | `ioctl`, `read`, `write` | `DeviceIoControl` |
| Information / maintenance | `getpid`, `time`, `gettimeofday` | `GetCurrentProcessId`, `GetSystemTime` |
| Communication (IPC) | `pipe`, `shmget`, `mmap`, `socket`, `send` | `CreatePipe`, `CreateFileMapping` |
| Protection | `chmod`, `chown`, `umask` | `SetSecurityInfo` |

### 5.5 System call vs library call vs API — a constant source of confusion

| Term | Where it runs | Crosses to kernel? | Example |
|---|---|---|---|
| **API** | Spec/contract | N/A (definition) | POSIX, Win32 |
| **Library call** | User mode | Not necessarily | `strlen`, `printf` (buffers, *then* may call `write`) |
| **System call** | Enters kernel | Yes | `read`, `write`, `fork` |

`printf` is a *library* function that formats a string in user space and *then* invokes the `write` *system* call to actually emit bytes. `strlen` never enters the kernel at all. Knowing that `printf ≠ syscall` but *uses* one is a classic interview discriminator.

> **Why syscalls are expensive (and why we minimize them).** Each syscall costs a mode switch, register save/restore, cache/TLB effects, and kernel-side validation — often hundreds of nanoseconds to low microseconds. That's why high-performance code *batches* I/O (large `read`/`write` instead of byte-at-a-time), uses buffered I/O (stdio buffers so one `write` flushes many `printf`s), and uses mechanisms like `io_uring` (Linux, 2019) that let user space submit many I/O requests with few or zero syscalls via shared ring buffers.

---

#### Interview Questions — System Calls

##### Easy

> **Q1. What is a system call and why can't a program just call kernel functions directly?** · *Easy · ~1 min*
>
> **Answer.** A system call is the controlled entry point through which a user-mode program requests a privileged service from the kernel. A program can't call kernel functions directly because (a) it runs in user mode and can't execute privileged instructions, and (b) jumping to arbitrary kernel addresses would bypass protection — the syscall mechanism forces entry through a fixed, validated dispatch point.

##### Medium

> **Q2. Is `printf` a system call? Walk through what really happens.** · *Medium · ~3 min*
>
> **Answer.** No. `printf` is a C *library* function. It formats the arguments into a string in a user-space buffer (stdio's buffer), and only when the buffer flushes (full, newline on a line-buffered terminal, or `fflush`/exit) does it invoke the `write` *system call* to actually send bytes to the file descriptor. So `printf` *uses* a syscall but is not itself one — and many `printf`s can collapse into a single `write`, which is why buffered I/O is faster.

> **Q3. Why does a syscall pass a number rather than a kernel function address?** · *Medium · ~2 min*
>
> **Answer.** Security and stability. A number is an index into the kernel-controlled syscall table, so the kernel fully decides what code runs and can validate arguments first. An address would let a caller jump to arbitrary kernel code, defeating the protection boundary. Indirection through an index is the safety mechanism.

##### Hard

> **Q4. After `syscall` switches to kernel mode, the kernel handler receives a user pointer `buf`. What must it do, and what attack does this prevent?** · *Hard · ~5 min*
>
> **Answer.** The kernel must **never dereference a user pointer directly**. It validates the pointer (Linux: `access_ok` checks the range lies in user space, not kernel space) and copies data using guarded primitives (`copy_from_user` / `copy_to_user`) that handle faults gracefully. Without this, a malicious program could pass a pointer into *kernel* memory; if the kernel naively read/wrote through it, the program could read kernel secrets (an info leak) or corrupt kernel state (privilege escalation) — a classic "confused deputy" attack where the privileged kernel is tricked into acting on the attacker's behalf. Modern CPUs add hardware help (SMAP/SMEP on x86) that *faults* if the kernel accidentally accesses user memory outside the sanctioned copy routines, catching such bugs. The principle: **across a trust boundary, every input is hostile until validated** — user pointers, lengths, and file descriptors are all attacker-controlled.
>
> **Common mistake.** Assuming the kernel can trust arguments because "it's the kernel now." The *mode* is privileged; the *data* still came from an untrusted source.

##### Further reading — System Calls
- `man 2 syscall`, `man 2 intro` (Linux manual, primary).
- Linux kernel source: `arch/x86/entry/entry_64.S`, `sys_call_table`.
- CSAPP, Ch. 8 (Exceptional Control Flow).
- Robert Love, *Linux Kernel Development*, Ch. 5 (System Calls).

---

## 6. Operating System Services

### 6.1 What services the OS provides, grouped by beneficiary

Services exist for two audiences: **the user/programs** (helpful abstractions) and **the system itself** (efficient, fair operation).

**For users and programs:**
- **Program execution** — load a program into memory and run it, then end it normally or abnormally.
- **I/O operations** — programs can't do raw device I/O safely, so the OS provides it via syscalls.
- **File-system manipulation** — create/read/write/delete files and directories, with permissions.
- **Communication** — between processes on one machine (shared memory, message passing/pipes) or across a network (sockets).
- **Error detection & handling** — detect CPU/memory errors, device failures, illegal operations; respond (kill the offending process, log, halt).
- **Protection & security** — control access; authenticate users; isolate processes.

**For efficient operation of the system itself:**
- **Resource allocation** — divide CPU, memory, I/O among concurrent users/jobs (scheduling, memory allocation).
- **Logging / accounting** — track resource usage (for billing, tuning, or capacity planning).

### 6.2 How users reach these services — three interfaces

1. **Command-line interface (CLI / shell):** `bash`, `zsh`, PowerShell, `cmd`. A shell is just a user program that reads commands and invokes syscalls (`fork`+`exec`).
2. **Graphical user interface (GUI):** windows, icons, pointer — ultimately translating clicks into the same syscalls.
3. **Application Programming Interface (API):** how *programs* (not humans) request services — POSIX on UNIX-likes, Win32/Win64 on Windows. Most programs target the API, not raw syscalls, for portability.

> **Why programs target an API, not syscalls directly.** Raw syscall numbers and conventions differ across kernels and even kernel versions, and are tedious. The API (implemented by a library like glibc) gives a stable, portable, ergonomic contract; the library handles the messy syscall details underneath. This is the same abstraction principle as everything else in OS: stable interface over volatile mechanism.

---

#### Interview Questions — OS Services

##### Easy

> **Q1. List four services an OS provides to running programs.** · *Easy · ~1 min*
>
> **Answer.** Program execution, I/O operations, file-system manipulation, inter-process communication. (Also: error detection, protection.)

##### Medium

> **Q2. A shell like bash — is it part of the kernel? How does it run a command like `ls`?** · *Medium · ~3 min*
>
> **Answer.** No — the shell is an ordinary *user-mode* program, not part of the kernel. To run `ls`, it typically `fork()`s a child process, the child `exec()`s the `ls` binary (replacing its image), and the parent `wait()`s for the child to finish. All three (`fork`, `exec`, `wait`) are system calls. This fork/exec/wait pattern is the heart of UNIX process creation and is examined in detail in §10.

##### Hard

> **Q3. Distinguish API, system call, and the OS service behind it, using `ReadFile`/`read` as the example.** · *Hard · ~4 min*
>
> **Answer.** Three layers: the **API** is the documented contract (`ReadFile` on Win32, `read` semantics in POSIX) that programs code against for portability and stability. The **system call** is the actual kernel-entry mechanism the API's library implementation invokes (`NtReadFile` via the syscall dispatcher on Windows; the `read` syscall on Linux) — version- and kernel-specific. The **OS service** is the underlying capability the kernel performs: locating the file's data (cache or disk), enforcing permissions, scheduling the device I/O, and copying bytes into the caller's validated buffer. The layering exists so applications depend on the stable API while kernels are free to change syscall numbers, dispatch, and internal mechanics between releases.

##### Further reading — Services
- Silberschatz, Ch. 2.1–2.3.
- POSIX.1-2017 specification (IEEE Std 1003.1).

---

## 7. User Mode vs Kernel Mode

### 7.1 The hardware foundation of protection

Protection is not enforced by polite software — it's enforced by the **CPU itself** via a privilege level (a "mode bit," or on x86, *protection rings* 0–3, where ring 0 = kernel and ring 3 = user; rings 1–2 are largely unused by mainstream OSes).

- **Kernel mode (privileged, ring 0):** all instructions legal — modify page tables, mask/unmask interrupts, execute I/O instructions, change the privilege level, halt the CPU.
- **User mode (unprivileged, ring 3):** only ordinary instructions legal. Any attempt to execute a privileged instruction (or access memory outside the process's allowed range) **traps** to the kernel — the hardware refuses and transfers control to a kernel handler.

```
   Privilege
   level
   ring 0  |  KERNEL: page tables, IDT, I/O, HLT, CLI/STI, all memory
           |  ------------------------------------------------
   ring 3  |  USER: arithmetic, branches, own memory only
           |  privileged instr here  ==>  #GP fault  ==> kernel
```

### 7.2 Why exactly two (really)?

You need *at least* two levels: one that can do anything (to manage the machine) and one that can't (to be safely given to untrusted code). The mode bit is the linchpin of every protection guarantee — memory isolation, controlled I/O, and the integrity of the kernel itself all rest on the fact that user code *cannot* turn off these protections, because the instructions to do so are themselves privileged.

### 7.3 Transitions between modes — only via controlled doorways

You go **user → kernel** only through:
- a **system call** (deliberate request, §5),
- a **hardware interrupt** (device needs attention, §8),
- an **exception/trap** (the running instruction faulted — divide by zero, page fault, illegal instruction).

You go **kernel → user** via the return path (`sysret`/`iret`), which restores the saved user context and lowers privilege. The user code never *chooses* the kernel entry address — the hardware uses kernel-registered vectors (the IDT / `LSTAR`). That's the whole game.

### 7.4 Cost and the "mode switch ≠ context switch" point

A **mode switch** (user↔kernel within the *same* process) is relatively cheap — save/restore registers, switch stacks — and does *not* by itself change which process is running or flush the address space. A **context switch** (switch from process A to process B) is more expensive: it additionally swaps the address space (new page-table root → TLB flush, the big cost), scheduler bookkeeping, and cache pollution. Confusing these two is one of the most common interview errors.

| | Mode switch | Context switch |
|---|---|---|
| What changes | Privilege level (user↔kernel) | The running process/thread |
| Same process? | Yes | No (different process) |
| Address space change? | No | Yes (page-table root, TLB flush) |
| Triggered by | syscall, interrupt, exception | scheduler decision |
| Relative cost | Lower | Higher (esp. TLB/cache effects) |

Note: a syscall is a mode switch that may or may not lead to a context switch (it does if the kernel blocks the caller and schedules another process).

---

#### Interview Questions — User vs Kernel Mode

##### Easy

> **Q1. What is the "mode bit" and what are the two modes?** · *Easy · ~1 min*
>
> **Answer.** A CPU status bit indicating privilege: kernel mode (privileged — all instructions legal) and user mode (unprivileged — privileged instructions trap). On x86 it's generalized to protection rings (0 = kernel, 3 = user).

##### Medium

> **Q2. Give three events that switch the CPU from user to kernel mode.** · *Medium · ~2 min*
>
> **Answer.** (1) A system call (deliberate service request), (2) a hardware interrupt (device signals the CPU), (3) an exception/trap (the current instruction faulted — page fault, divide-by-zero, illegal instruction). All three transfer control to kernel-registered handlers, never to a user-chosen address.

##### Hard

> **Q3. Is a mode switch the same as a context switch? If a process makes a `getpid()` syscall, which occur?** · *Hard · ~4 min*
>
> **Answer.** No. A **mode switch** changes privilege within the same process; a **context switch** changes which process runs and swaps the address space (incurring a TLB flush — the dominant cost). `getpid()` causes a **mode switch** into the kernel and back, but typically **no context switch**: the kernel reads the PID from the current process's control block and returns immediately, never blocking or rescheduling. (In fact `getpid` is so cheap that Linux at times served it via the **vDSO** — a kernel page mapped read-only into user space — avoiding even the full syscall in some cases.) A context switch only happens if the syscall blocks (e.g., `read` on data not yet available) and the scheduler picks another process. The trap: assuming every syscall reschedules. Most don't.
>
> **Common mistake.** Equating "entering the kernel" with "switching processes." Entering the kernel is a mode switch; switching processes is a separate, costlier event that only sometimes follows.

##### Further reading — Modes
- CSAPP, Ch. 8.
- Intel SDM Vol. 3, "Protection" (rings, privileged instructions) — primary.
- Silberschatz, Ch. 1.5.

---

## 8. Interrupts, Traps, and Exceptions

### 8.1 The unifying concept: exceptional control flow

Normally the CPU executes instructions in sequence (plus branches/calls the program chose). But the system must also react to events the program *didn't* plan: a disk finished, a timer fired, an instruction divided by zero, a memory access touched an unmapped page. The mechanism for all of these is the same family — an **interrupt** in the broad sense — and CSAPP names the whole family *exceptional control flow*. The distinctions below are about *source* and *timing*, not mechanism.

### 8.2 The taxonomy (and why each name matters)

| Term | Source | Synchronous? | Intentional? | Example |
|---|---|---|---|---|
| **(Hardware) Interrupt** | External device | **Asynchronous** (any time) | Device-initiated | Disk-done, NIC packet, **timer** |
| **Trap** | Software, deliberate | **Synchronous** | Yes (intended) | **System call**, breakpoint (`int3`) |
| **Fault** | Instruction error, *recoverable* | Synchronous | No | **Page fault**, divide-by-zero (sometimes) |
| **Abort** | Instruction error, *unrecoverable* | Synchronous | No | Hardware/machine-check error |

- **Asynchronous (interrupt):** caused by something *outside* the current instruction stream — could arrive between any two instructions. Devices use these so the CPU needn't poll.
- **Synchronous (trap/fault/abort, collectively "exceptions"):** caused *by* the currently executing instruction. They occur at a deterministic point relative to the program.

> **Terminology warning.** Textbooks disagree on these words. Intel calls the synchronous category *exceptions* (subdivided into traps/faults/aborts) and the asynchronous category *interrupts*. Some OS books use "trap" loosely for any synchronous event including faults. In an interview, *state your taxonomy first* ("by trap I mean a deliberate synchronous software-generated event like a syscall"), then answer — this preempts the examiner's pet definition.

### 8.3 Key behavioral difference: where execution resumes

- A **fault** re-executes the *faulting* instruction after the handler fixes the cause. Page fault is the canonical example: the handler loads the missing page, then the *same* `mov` re-runs and now succeeds. (The instruction "failed and will be retried.")
- A **trap** resumes at the instruction *after* the trap. A syscall returns to the line after the trap instruction. (The instruction "completed; continue.")
- An **abort** does not resume — the situation is unrecoverable.

This "retry vs continue" distinction is a favorite hard question.

### 8.4 The interrupt-handling flow (hardware interrupt)

```
  Device raises IRQ ----> Interrupt controller (APIC) ----> CPU
                                                             |
   1. CPU finishes current instruction
   2. CPU saves minimal state (PC, flags) on (kernel) stack
   3. CPU switches to kernel mode
   4. CPU looks up handler in IDT (Interrupt Descriptor Table) by vector #
   5. Jumps to Interrupt Service Routine (ISR)
        - acknowledge device, do the urgent work fast
        - (Linux: minimal "top half"; defer rest to "bottom half"/softirq/tasklet)
   6. Restore saved state, iret -> resume interrupted program
```

> **Top half / bottom half (Linux).** An ISR must be fast because it often runs with interrupts disabled and the rest of the system stalls meanwhile. So Linux splits handling: the **top half** (the actual ISR) does the bare minimum — acknowledge the device, grab the data — then schedules a **bottom half** (softirq, tasklet, or workqueue) to do heavier processing later with interrupts enabled. This keeps interrupt latency low. It's a beautiful instance of the general principle: *do the minimum urgently, defer the rest.*

### 8.5 Why interrupts beat polling

The alternative to interrupts is **polling** — the CPU repeatedly asks each device "are you done yet?" Polling wastes CPU when devices are idle (busy-checking) and adds latency when they're busy (you only notice on the next poll). Interrupts invert this: the CPU does useful work and the device *tells* it when something happens. Polling still wins in two niches: ultra-high-rate devices where interrupt overhead would dominate (modern NICs use NAPI — interrupt, then *poll* under load — to get the best of both), and tight real-time loops.

### 8.6 The timer interrupt — the heartbeat of multitasking

A programmable timer raises an interrupt at fixed intervals (the "tick," historically ~100–1000 Hz; modern Linux can be "tickless"). This timer interrupt is what lets the OS *preempt* a running process — without it, a CPU-bound program that never makes a syscall could hog the CPU forever (cooperative multitasking's fatal flaw). The timer interrupt is therefore the hardware basis of preemptive scheduling (§12).

---

#### Interview Questions — Interrupts, Traps, Exceptions

##### Easy

> **Q1. What's the difference between a synchronous and an asynchronous event?** · *Easy · ~1 min*
>
> **Answer.** Synchronous events (traps, faults) are caused by the currently executing instruction and occur at a deterministic point. Asynchronous events (hardware interrupts) come from external devices and can arrive between any two instructions, independent of what the program is doing.

> **Q2. Is a system call an interrupt, a trap, or a fault?** · *Easy · ~1 min*
>
> **Answer.** A trap — a deliberate, synchronous, software-generated event that enters the kernel.

##### Medium

> **Q3. Why does the OS split interrupt handling into top and bottom halves?** · *Medium · ~3 min*
>
> **Answer.** The interrupt service routine often runs with interrupts disabled (or at high priority), so while it runs, other interrupts are delayed and latency suffers. To keep interrupt latency low, the **top half** does only the urgent minimum (acknowledge the device, copy critical data) and quickly returns, scheduling a **bottom half** (softirq/tasklet/workqueue) to do the heavier processing later with interrupts re-enabled. This bounds the time the system is unresponsive to other interrupts.

##### Hard

> **Q4. After a page fault is handled, the instruction re-executes; after a syscall trap, execution continues at the next instruction. Explain why, mechanically.** · *Hard · ~5 min*
>
> **Answer.** It comes down to *what the saved return address points to* and the *semantics* of the event. A **page fault** is a **fault**: the instruction could not complete because a needed page was absent, so the CPU saves the address of the *faulting* instruction itself as the return point. The handler maps in the page, and on return the *same* instruction re-executes — now the memory access succeeds. The instruction's effect happens exactly once, after the fix. A **syscall** is a **trap**: the `syscall`/`int` instruction *did* complete its job (it requested a service); resuming it would re-request the service redundantly. So the CPU saves the address of the *next* instruction, and execution continues forward. The general rule baked into the hardware: faults save the current instruction's address (retry semantics); traps save the next instruction's address (continue semantics); aborts save nothing useful (no return). This is precisely why page faults can be *transparent* to the program — the program never knows its `mov` was paused, fixed, and retried.
>
> **Common mistake.** Saying a page fault is an error that the program must handle. It's usually *not* an error at all — it's the normal mechanism by which demand paging works (§ memory, Part 2). The "fault" is recoverable and invisible.

> **Q5. Without a timer interrupt, could the OS still implement preemptive multitasking? Why or why not?** · *Hard · ~4 min*
>
> **Answer.** No. Preemption means forcibly taking the CPU from a process that hasn't voluntarily yielded. The only way the OS regains control from a running user process that makes *no* system calls is an asynchronous interrupt — and the timer interrupt is exactly the periodic, program-independent signal that returns control to the scheduler. Without it, you're stuck with **cooperative** multitasking, where a process keeps the CPU until it chooses to yield (or blocks on a syscall) — and a buggy or malicious CPU-bound loop hangs the entire machine. This is precisely why Windows 3.x and classic Mac OS (cooperative) were so fragile, and why every modern OS relies on a timer interrupt as the hardware foundation of preemption.

##### Further reading — Interrupts
- CSAPP, Ch. 8 (the cleanest treatment of the taxonomy).
- Intel SDM Vol. 3, Ch. 6 (Interrupt and Exception Handling) — primary.
- Bovet & Cesati, *Understanding the Linux Kernel*, Ch. 4 (Interrupts and Exceptions).

---

## 9. The Boot Process

### 9.1 The bootstrapping problem

When you press power, RAM is empty and the CPU has no OS to run — yet *something* must run to load the OS. This chicken-and-egg is solved by **firmware in non-volatile memory** that the CPU is hardwired to execute first. The whole sequence is a chain of progressively more capable loaders, each loading the next — hence "bootstrapping" (pulling yourself up by your own bootstraps).

### 9.2 The chain (modern x86 with UEFI; classic BIOS noted)

```
  Power on
     |
  1. CPU starts executing firmware from a fixed address (reset vector)
     |        BIOS (legacy) or UEFI (modern)
  2. POST  (Power-On Self-Test): check CPU, RAM, devices
     |
  3. Firmware finds a bootable device + bootloader
     |   - Legacy BIOS: reads MBR (first 512 bytes) -> stage-1 bootloader
     |   - UEFI: reads an EFI executable from the EFI System Partition (FAT)
     |
  4. Bootloader (GRUB / Windows Boot Manager / systemd-boot)
     |   - presents menu, loads the KERNEL image + initramfs into RAM
     |
  5. Kernel initialization
     |   - set up memory management, interrupts (IDT), scheduler, drivers
     |   - mount initramfs (a temporary root FS with drivers needed to find
     |     the real root device)
     |
  6. Mount real root filesystem; start the first user-space process
     |   - Linux: PID 1 = init / systemd
     |   - it starts all other services (daemons), reaching the login prompt
     |
  Running system
```

### 9.3 Why each stage exists

- **Firmware (BIOS/UEFI):** the only code guaranteed present at power-on; small, in ROM/flash; just enough to test hardware and find a bootloader.
- **Bootloader:** firmware is too dumb to understand modern file systems or kernel formats fully; the bootloader bridges firmware to the kernel, handles multi-boot menus, and loads the kernel + **initramfs**.
- **initramfs (initial RAM filesystem):** a chicken-and-egg fix — the kernel needs a driver to read the root disk, but the driver lives *on* the root disk. So a minimal in-RAM filesystem ships the needed drivers, lets the kernel mount the real root, then pivots to it.
- **init / PID 1 (systemd, etc.):** the first user-space process; ancestor of every other process; brings up services in dependency order and reaps orphaned processes (it inherits orphans — relevant to zombies in §10).

### 9.4 BIOS vs UEFI

| Aspect | Legacy BIOS | UEFI |
|---|---|---|
| Age / origin | 1980s (IBM PC) | 2000s (Intel EFI) |
| Boot data | MBR, 512-byte boot sector | EFI System Partition (FAT), EFI apps |
| Disk size limit | ~2 TB (MBR partitioning) | huge (GPT partitioning) |
| Mode | 16-bit real mode | 32/64-bit |
| Security | none | **Secure Boot** (signature checks) |
| Interface | text, minimal | richer, drivers, network boot |

> **Secure Boot, briefly.** UEFI Secure Boot verifies the bootloader/kernel signatures against trusted keys, preventing a "bootkit" from injecting malicious code before the OS loads. It's the first link in a *chain of trust*: firmware vouches for the bootloader, which vouches for the kernel, etc. Controversial in the Linux world for key-control reasons, but a genuine security advance against pre-OS malware.

---

#### Interview Questions — Boot Process

##### Easy

> **Q1. What runs first when you power on a computer, and why can't the OS run first?** · *Easy · ~1 min*
>
> **Answer.** Firmware (BIOS/UEFI) runs first, from a fixed reset-vector address in non-volatile memory. The OS can't run first because at power-on RAM is empty and nothing has loaded the OS yet — firmware exists precisely to test hardware and load a bootloader that loads the OS.

##### Medium

> **Q2. What is initramfs and what problem does it solve?** · *Medium · ~3 min*
>
> **Answer.** initramfs is a small, temporary root filesystem loaded into RAM by the bootloader alongside the kernel. It solves a bootstrapping paradox: to mount the *real* root filesystem, the kernel needs the right storage/filesystem drivers — but those drivers live *on* that very filesystem. initramfs carries just enough drivers and tools so the kernel can find and mount the real root, then it pivots (`switch_root`) to the real root and continues. It also lets a single generic kernel boot diverse hardware by loading the appropriate drivers at boot rather than compiling them all in.

##### Hard

> **Q3. Trace the chain of trust in a Secure Boot system and explain what it defends against.** · *Hard · ~5 min*
>
> **Answer.** Each stage cryptographically verifies the next before transferring control: UEFI firmware (rooted in keys stored in firmware, ultimately the Platform Key and the Microsoft/OEM keys in the db) verifies the bootloader's signature; the (signed) bootloader verifies the kernel (and on Linux, often via `shim` to allow distro keys); the kernel can verify modules (signed modules) and, with measured boot/TPM, extend a hash chain into PCRs. This defends against **pre-OS malware** — bootkits and rootkits that install themselves *before* the OS loads, where traditional OS-level antivirus can't see them. By refusing to run unsigned/altered code at each link, the chain ensures that if any link is tampered with, the boot halts. The limitation/critique: it centralizes trust in a few key-holders, and a compromised signing key or a vulnerable signed component (a "boothole") breaks the chain — so it raises the bar without being absolute.

##### Further reading — Boot
- UEFI Specification (uefi.org) — primary.
- "BIOS Boot vs UEFI Boot," Arch Linux wiki (practical, accurate).
- Linux kernel `Documentation/admin-guide/` boot docs.

---

## 10. Process Management

### 10.1 Program vs Process — the foundational distinction

A **program** is a passive entity: a file on disk containing instructions (the `ls` binary). A **process** is a program *in execution* — an active entity with its own state: a copy of the code, current values of the program counter and registers, a stack, a heap, and OS bookkeeping. The relationship is one-to-many: run `ls` three times and you have one program but three processes. This passive/active distinction is the most basic process question and people still fumble it.

> **Analogy.** A program is a recipe (passive text). A process is the act of cooking it — with a specific cook, specific ingredients on the counter, and a current step. Two cooks can follow the same recipe simultaneously: same program, two processes, each with its own progress and its own pots.

### 10.2 The anatomy of a process — its address space

When a process runs, the OS gives it a private **virtual address space**, conventionally laid out like this (Linux/typical):

```
   high addresses
   +----------------------+
   |     Stack            |  grows DOWN; local vars, return addrs, args
   |        |             |
   |        v             |
   |                      |
   |   (unmapped gap)     |  <- stack/heap grow toward each other
   |                      |
   |        ^             |
   |        |             |
   |     Heap             |  grows UP; malloc/new dynamic memory
   +----------------------+
   |  BSS (uninit data)   |  zero-initialized globals
   +----------------------+
   |  Data (init data)    |  initialized globals/statics
   +----------------------+
   |  Text (code)         |  the instructions; read-only, shareable
   +----------------------+
   low addresses
```

- **Text:** the machine code; read-only (so it can be shared between processes running the same program) and protected from accidental writes.
- **Data / BSS:** global and static variables (initialized vs zero-initialized — BSS takes no file space, just a size).
- **Heap:** dynamically allocated memory (`malloc`/`new`), grows upward as you allocate.
- **Stack:** function call frames, locals, return addresses; grows downward; each thread gets its own stack (§11).

### 10.3 The Process Control Block (PCB) — the OS's record of a process

The kernel tracks each process in a **PCB** (`task_struct` in Linux). It holds everything needed to pause and later resume the process:

- **Process state** (running, ready, waiting, …).
- **Process ID (PID)** and parent PID.
- **Program counter** and **CPU registers** (saved on context switch).
- **CPU-scheduling info** (priority, queue pointers).
- **Memory-management info** (page-table base, segment/region info).
- **Accounting** (CPU time used, limits).
- **I/O status** (open file descriptors, devices).

The PCB *is* the process from the kernel's perspective. A **context switch** = save the running process's registers/PC into its PCB, then load the next process's from *its* PCB.

### 10.4 Process states and transitions

```
                       admitted                  dispatch
        [NEW] ------------------> [READY] ------------------> [RUNNING]
                                    ^   ^                       |  |
                                    |   |  interrupt/preempt    |  |
                                    |   +-----------------------+  |
                       I/O or event |                             | exit
                       completion   |          I/O or wait        |
                                 [WAITING] <----------------------+    --> [TERMINATED]
```

- **New:** being created.
- **Ready:** able to run, waiting only for a CPU.
- **Running:** currently executing on a CPU.
- **Waiting/Blocked:** cannot proceed until some event (I/O completion, signal, lock).
- **Terminated:** finished; PCB lingers briefly until the parent collects the exit status.

Key transitions: **dispatch** (ready→running, scheduler picks it), **preempt** (running→ready, timer or higher-priority arrival), **block** (running→waiting, requests I/O), **wakeup** (waiting→ready, event done). Note running→ready (preempt) and running→waiting (block) are *different*: a preempted process is still runnable; a blocked one is not.

### 10.5 Process creation: `fork()` and `exec()` — the UNIX model

UNIX splits process creation into two orthogonal operations, which is unusual and elegant:

- **`fork()`** creates a near-identical **copy** of the calling process. The child gets a copy of the parent's address space, file descriptors, etc. It returns **twice**: in the parent it returns the child's PID; in the child it returns **0**. That's how the same code after `fork()` distinguishes who it is.
- **`exec()`** family **replaces** the current process's memory image with a *new* program. It does *not* create a new process — same PID, brand-new program. On success it never returns (there's nothing to return to; the old image is gone).

The idiom: `fork()` then in the child `exec()` the desired program. The split lets the child, *between* fork and exec, adjust its environment (redirect stdout, change directory, set up pipes) before the new program starts — which is exactly how shells implement redirection and pipelines.

```c
pid_t pid = fork();
if (pid < 0) {
    perror("fork failed");
} else if (pid == 0) {
    // CHILD: optionally tweak env (e.g., redirect I/O), then run new program
    execlp("ls", "ls", "-l", (char *)NULL);
    perror("exec failed");   // only reached if exec fails
    _exit(1);
} else {
    // PARENT
    int status;
    waitpid(pid, &status, 0); // collect child's exit status (avoid zombie)
    printf("child %d finished\n", pid);
}
```

> **Copy-on-write (COW) — the optimization that makes fork cheap.** Naively, `fork()` copying the entire address space would be wasteful, especially when the child immediately `exec()`s and throws it all away. Modern kernels use **copy-on-write**: parent and child initially *share* the same physical pages, marked read-only. Only when either writes to a page does the kernel trap (a write to a read-only page → page fault), make a private copy for the writer, and continue. So fork copies only page *tables*, not data, and pages are duplicated lazily, only as modified. This is a beautiful, frequently-asked example of laziness as an optimization, and it's why `fork`+`exec` is efficient despite the apparent full copy.

### 10.6 Process termination, orphans, and zombies

When a process calls `exit()`, it becomes a **zombie** until its parent calls `wait()`/`waitpid()` to read its exit status. The PCB must persist that long so the parent can learn *how* the child ended — the kernel can't discard it prematurely.

- **Zombie process:** finished execution but its exit status hasn't been collected by the parent. It holds no memory/CPU — only a PCB entry (and a PID). A few zombies are harmless; *many* indicate a buggy parent that never `wait()`s, and they can exhaust the PID table. The fix is in the *parent's* code (call `wait`), not killing the zombie (you can't kill what's already dead).
- **Orphan process:** a process whose parent terminated *first*. The orphan is **re-parented to init/PID 1** (or a subreaper), which periodically `wait()`s, so orphans are reaped properly. Orphans are normal and benign (this is how daemons are made — "double fork" so the daemon is orphaned and adopted by init).

> **The asymmetry to memorize.** A *zombie* is a dead child whose parent hasn't cleaned up (problem lives in the parent). An *orphan* is a live child whose parent died (handled gracefully by init adoption). Zombie = bad parent; orphan = dead parent.

### 10.7 Inter-Process Communication (IPC) — overview

Processes are isolated by design, so they need explicit channels to cooperate. Two paradigms:

| Paradigm | How | Examples | Trade-off |
|---|---|---|---|
| **Shared memory** | Map a common memory region into both address spaces | POSIX `shm_open`+`mmap`, System V `shmget` | *Fastest* (no kernel copy after setup) but you must synchronize access yourself (§13) |
| **Message passing** | Kernel-mediated send/receive | Pipes, FIFOs, message queues, sockets, signals | Easier/safer (kernel handles sync) but slower (data copied through kernel) |

- **Pipe:** a unidirectional byte stream between related processes (`ls | grep foo` — the shell wires `ls`'s stdout to `grep`'s stdin via a pipe). Named pipes (FIFOs) work between unrelated processes.
- **Sockets:** bidirectional, work across machines (network) or locally (UNIX domain sockets).
- **Signals:** asynchronous notifications (`SIGINT` from Ctrl-C, `SIGKILL`, `SIGSEGV`) — minimal "messages" that interrupt the target.

The shared-memory-vs-message-passing trade-off (speed vs simplicity/safety) recurs throughout systems design.

---

#### Interview Questions — Process Management

##### Easy

> **Q1. Difference between a program and a process?** · *Easy · ~1 min*
>
> **Answer.** A program is a passive set of instructions stored on disk; a process is a program in execution, with its own state (PC, registers, stack, heap, address space). One program can spawn many processes.

> **Q2. What is a PCB and name four things it stores.** · *Easy · ~1 min*
>
> **Answer.** The Process Control Block is the kernel's data structure per process. It stores: process state, PID, saved program counter and registers, scheduling info (priority), memory-management info (page tables), open file descriptors, and accounting data.

##### Medium

> **Q3. `fork()` returns twice. Explain, and what does each return value mean?** · *Medium · ~3 min*
>
> **Answer.** `fork()` creates a child that is a copy of the parent, so after the call *both* processes continue from the same point — hence it "returns twice," once in each. In the **parent**, it returns the **child's PID** (a positive number). In the **child**, it returns **0**. On failure (no parent created), it returns **-1** in the parent only. Code uses this to branch: `if (pid==0)` is the child's path, `else` the parent's. The child gets its real PID via `getpid()` if needed; 0 is just the sentinel telling it "you are the child."

> **Q4. Difference between a zombie and an orphan process? How do you get rid of each?** · *Medium · ~3 min*
>
> **Answer.** A **zombie** has finished executing but its parent hasn't called `wait()` to collect its exit status, so its PCB lingers. You remove it by fixing the *parent* to `wait()` (or by the parent exiting, after which init reaps the zombie). An **orphan** is still running but its parent has died; the OS re-parents it to init (PID 1), which will `wait()` for it when it ends — so orphans are handled automatically. Memorize: zombie = dead child + negligent parent; orphan = live child + dead parent.

##### Hard

> **Q5. After `fork()`, does the child get a full copy of the parent's memory? Explain copy-on-write and what happens on the first write.** · *Hard · ~6 min*
>
> **Answer.** Logically yes (the child sees an identical, independent address space), but physically *no* — modern kernels use **copy-on-write (COW)**. At fork, the kernel copies only the parent's *page tables*, not the data pages, and marks all shared writable pages **read-only** in both processes. Both then point at the *same* physical frames. Execution continues with no data copied. The moment *either* process writes to a COW page, the CPU raises a **protection fault** (write to read-only page); the kernel's fault handler recognizes it as a COW page, allocates a fresh physical frame, copies the page's contents into it, remaps the writer's page table entry to the new frame as writable, and re-executes the write. Now each process has its own private copy of just that page. The payoff: fork is O(page-table size), not O(address-space size), and if the child immediately `exec()`s (discarding the whole image), almost nothing was ever copied. The cost: the first write to each page incurs a fault + copy. COW also underlies efficient process snapshotting and, conceptually, redis-style persistence forks.
>
> **Follow-up they love.** "What if the parent's address space is huge but the child only `exec`s?" → COW makes that nearly free; without COW, classic UNIX used `vfork()` (child borrows parent's space, parent suspended) as a hack precisely to avoid the copy before exec.

> **Q6. A program does `fork()` inside a loop that runs 3 times (`for(i=0;i<3;i++) fork();`). How many processes exist at the end (including the original)?** · *Hard · ~4 min*
>
> **Answer.** **8.** Each `fork()` doubles the number of processes, and the loop executes the fork 3 times along *every* lineage. Start with 1; after iteration 1 → 2; after iteration 2 → 4; after iteration 3 → 8. In general, *n* forks in a straight-line loop yield 2^n processes (here 2³ = 8), so 7 children are created plus the original. The trap: people count 3 (thinking only the original forks 3 children) or 4. The key realization is that children *also* execute the remaining loop iterations and fork further. Drawing the binary tree of depth 3 makes it obvious: 2³ leaves' worth of total processes.
>
> ```
> i=0:        P
>            / \
> i=1:      P   C1
>          /|   |\
> i=2:    P C  C  C        -> 4 processes now each fork once more
>        /|/| /| /|
>      8 processes total
> ```

##### Further reading — Processes
- Silberschatz, Ch. 3.
- OSTEP, "Process API" and "Process" chapters (free).
- `man 2 fork`, `man 2 execve`, `man 2 wait` — primary.
- CSAPP, Ch. 8.4 (Process Control).

---

## 11. Threads

### 11.1 Why threads exist — the problem with processes-only

Processes are heavyweight and isolated: separate address spaces mean creating one is expensive (even with COW), and sharing data between them requires explicit IPC. But many programs are naturally *one application doing several things at once* over *shared* data — a web server handling many clients over the same cache, a browser rendering while downloading, a word processor spell-checking while you type. For these, you want **multiple flows of execution that share one address space**. That is a **thread**.

> **Core insight.** A process bundles two things that don't have to be bundled: a *resource container* (address space, open files) and a *thread of execution* (PC, registers, stack). Threads decouple them — one resource container, many threads of execution sharing it. This decoupling is the whole idea.

### 11.2 What threads share and what they don't

| Per process (shared by all its threads) | Per thread (private) |
|---|---|
| Address space (code, data, heap) | Program counter |
| Open files / descriptors | Registers |
| Global variables | **Stack** (each thread its own) |
| Process ID, signals (mostly) | Thread ID |
| Working directory, user/group | Thread-local storage (TLS) |

Threads share the heap and globals (so they can communicate by just reading/writing shared variables — fast, but dangerous without synchronization, §13) but each has its own **stack** (because each is in the middle of its own function-call chain) and its own **registers/PC** (each is at a different instruction).

```
   ONE PROCESS
   +-------------------------------------------+
   |  Code | Data | Heap   (SHARED)            |
   |-------------------------------------------|
   |  Thread1: PC,regs,Stack                   |
   |  Thread2: PC,regs,Stack                   |
   |  Thread3: PC,regs,Stack                   |
   +-------------------------------------------+
```

### 11.3 Benefits and dangers

- **Benefits:** *responsiveness* (one thread blocks on I/O, others keep running — UI stays alive), *resource sharing* (no IPC needed; shared memory by default), *economy* (creating/switching threads is cheaper than processes — same address space, no TLB flush on switch between threads of the same process), *scalability* (use multiple CPU cores in one program).
- **Dangers:** shared mutable state means **race conditions**, **deadlocks**, and subtle bugs (§13–§14). With great sharing comes great responsibility. Also, in some languages, a single global lock can throttle parallelism (Python's GIL).

### 11.4 User-level vs kernel-level threads, and mapping models

- **Kernel-level threads:** the kernel knows about and schedules each thread. Blocking one thread (on I/O) doesn't block the others; threads can run on different cores truly in parallel. Cost: thread operations are syscalls (more overhead). Linux (NPTL), Windows use these.
- **User-level threads:** managed entirely by a user-space library; the kernel sees only the *process*. Very fast to create/switch (no kernel involvement), but if one thread makes a blocking syscall, the *whole process* blocks (the kernel doesn't know other threads exist), and they can't use multiple cores in parallel.

**Mapping models:**

| Model | Mapping | Pros | Cons | Used by |
|---|---|---|---|---|
| **Many-to-one** | many user threads → 1 kernel thread | fast, portable | one block stalls all; no multicore | old green threads |
| **One-to-one** | each user thread → its own kernel thread | true parallelism, no global stall | more overhead per thread | **Linux, Windows** |
| **Many-to-many** | M user threads ↔ N kernel threads | flexible, scalable | complex to implement | Solaris (historic), Go's runtime (goroutines ≈ M:N over OS threads) |

> **Go's goroutines** are a modern M:N revival: millions of cheap user-space goroutines multiplexed by the Go runtime onto a small pool of OS threads, with the runtime handling blocking by parking goroutines and reusing the OS thread. This sidesteps the per-OS-thread cost while keeping true parallelism — a pragmatic answer to "user threads can't use multiple cores."

### 11.5 Process vs Thread — the comparison table (very high-frequency)

| Dimension | Process | Thread |
|---|---|---|
| Address space | Own, isolated | Shared with peer threads |
| Creation cost | High (even with COW) | Low |
| Context-switch cost | High (TLB flush, page-table swap) | Low (same address space) |
| Communication | IPC (pipes, shm, sockets) | Shared memory directly |
| Isolation / fault containment | Strong (one crash ≠ others) | Weak (one thread's bad write can corrupt all) |
| Data sharing | Explicit, hard | Implicit, easy (and risky) |
| Parallelism unit | Yes | Yes (lighter) |

> **The fault-isolation trade-off, made concrete.** Chrome uses *multiple processes* (one per tab, roughly) rather than threads precisely for isolation: a crash or exploit in one tab's renderer can't directly read another tab's memory or take down the browser. The cost is higher memory use (each process has its own heap/structures). A threaded design would be lighter but a single bad pointer could compromise everything. This is the process-vs-thread trade-off as a real product decision.

---

#### Interview Questions — Threads

##### Easy

> **Q1. What do threads of the same process share, and what is private to each?** · *Easy · ~1 min*
>
> **Answer.** Shared: address space (code, data, heap), open files, globals. Private: program counter, registers, stack, thread ID. The private stack and registers exist because each thread is at a different point in its own call chain.

##### Medium

> **Q2. Why is a context switch between two threads of the same process cheaper than between two processes?** · *Medium · ~3 min*
>
> **Answer.** Threads of one process share the same address space, so switching between them does **not** require changing the page-table root or flushing the TLB — the most expensive parts of a process switch. You only save/restore the registers, PC, and stack pointer. A process switch additionally swaps the address space (new page-table base → TLB flush, cold caches), which dominates the cost. So intra-process thread switches avoid the memory-management overhead entirely.

> **Q3. In a many-to-one (user-level) threading model, what happens when one thread makes a blocking system call?** · *Medium · ~3 min*
>
> **Answer.** The **entire process blocks**, freezing all the other user threads. Because the kernel only sees one schedulable entity (the process) and doesn't know the user-level threads exist, when that one kernel-visible entity blocks on the syscall, none of the sibling threads can run — even on a multicore machine. This is the central weakness of pure user-level threading and why one-to-one (kernel) threading dominates today. (Mitigations historically included "async I/O" wrappers and scheduler activations.)

##### Hard

> **Q4. Python has a Global Interpreter Lock (GIL). What is it, why does it exist, and what's the consequence for CPU-bound vs I/O-bound multithreaded Python?** · *Hard · ~6 min*
>
> **Answer.** The GIL is a single mutex in CPython that allows only **one thread to execute Python bytecode at a time**, even on a multicore machine. It exists because CPython's memory management (reference counting) isn't thread-safe; the GIL is a coarse, simple way to protect interpreter internals without per-object locking, which historically gave good single-threaded performance and simple C-extension semantics. **Consequence:** CPU-bound multithreaded Python sees *no* speedup from multiple cores — threads serialize on the GIL, so a 4-thread number-crunching program runs roughly as fast (or slightly slower, due to lock contention) than 1 thread. **But I/O-bound** multithreading *does* benefit, because a thread releases the GIL while blocked on I/O (and periodically), letting another thread run during the wait — so overlapping many network/disk waits scales fine. The standard escapes for CPU-bound work: use `multiprocessing` (separate processes, separate GILs, real parallelism via IPC), use native extensions (NumPy) that release the GIL during heavy C computation, or — recently — the experimental "free-threaded" / no-GIL CPython builds (PEP 703) that remove the GIL at the cost of added per-object locking complexity. This is a perfect illustration that *threads do not guarantee parallelism* — parallelism also requires the runtime/kernel to actually let threads run simultaneously.
>
> **Common mistake.** "Just add threads to make Python faster." For CPU-bound work, the GIL defeats this; you need processes or native code.

> **Q5. Why does Chrome use processes per tab instead of threads, given threads are cheaper?** · *Hard · ~4 min*
>
> **Answer.** **Fault and security isolation.** With separate processes, each tab/renderer has its own address space, so (a) a crash in one tab can't corrupt or crash others or the main browser, and (b) an exploited renderer can't directly read another tab's memory (passwords, cookies) — the OS's process isolation becomes a security boundary, reinforced by sandboxing each renderer with reduced privileges. Threads, sharing one address space, offer none of this: one bad write or exploit compromises everything. The deliberate cost is higher memory consumption (per-process overhead, duplicated structures) and more IPC between the browser process and renderers. It's a textbook case of trading the efficiency of threads for the robustness of processes — the right call when running untrusted code (web pages) is the whole job.

##### Further reading — Threads
- Silberschatz, Ch. 4.
- OSTEP, "Concurrency: An Introduction" and "Thread API."
- The Go scheduler design docs (goroutines / M:N).
- PEP 703 (free-threaded CPython) for the GIL discussion.

---

## 12. CPU Scheduling

### 12.1 The problem and the vocabulary

With multiprogramming, several processes are *ready* at once but there are fewer CPUs than processes. The **scheduler** decides which ready process runs next. Good scheduling is what makes a machine feel fast and fair. But "good" is multi-objective and the objectives *conflict* — you cannot maximize everything at once, which is why there are many algorithms.

**The metrics (memorize precisely — interviewers test the exact definitions):**

| Metric | Definition | Want to... |
|---|---|---|
| **Arrival time (AT)** | When the process enters the ready queue | — |
| **Burst time (BT)** | CPU time the process needs in one run | — |
| **Completion time (CT)** | When the process finishes | — |
| **Turnaround time (TAT)** | CT − AT (total time in system) | minimize |
| **Waiting time (WT)** | TAT − BT (time spent waiting in ready queue) | minimize |
| **Response time (RT)** | First time it gets the CPU − AT | minimize (interactivity) |
| **Throughput** | Processes completed per unit time | maximize |
| **CPU utilization** | Fraction of time the CPU is busy | maximize |

> **The relationships to never forget:** `TAT = CT − AT` and `WT = TAT − BT = CT − AT − BT`. Response time ≠ waiting time: response time measures the wait until the process *first* runs (matters for interactivity); waiting time is the *total* time in the ready queue across its life.

**Preemptive vs non-preemptive:** a **non-preemptive** scheduler, once it gives the CPU to a process, lets it run until it blocks or finishes. A **preemptive** scheduler can forcibly take the CPU back (on a timer tick or when a higher-priority/shorter job arrives). Preemption enables responsiveness and fairness but costs context switches and introduces synchronization hazards (a process can be interrupted mid-update of shared data — §13).

### 12.2 The conflict that drives everything

You cannot simultaneously optimize throughput, fairness, and response time. Favoring short jobs (great average turnaround) starves long jobs. Strict fairness (round robin) hurts average turnaround. Favoring interactivity (low response time) adds switching overhead. Every algorithm below is a *point in this trade-off space*. Naming the trade-off out loud is what separates a strong answer from a memorized one.

---

### 12.3 FCFS — First-Come, First-Served

- **Concept:** run processes in arrival order. Non-preemptive. A simple FIFO queue.
- **Pseudocode:**
  ```
  sort ready processes by arrival time (ties: by arrival/PID)
  for each process in order:
      run it to completion
  ```
- **Complexity:** O(n log n) to sort (or O(n) if already ordered); trivial dispatch.

**Worked example.** Processes (all arrive at t=0 for clarity):

| Process | AT | BT |
|---|---|---|
| P1 | 0 | 24 |
| P2 | 0 | 3 |
| P3 | 0 | 3 |

Gantt chart:
```
| P1            | P2 | P3 |
0              24   27   30
```
Completion: P1=24, P2=27, P3=30.
TAT (CT−AT): P1=24, P2=27, P3=30 → avg = (24+27+30)/3 = **27**.
WT (TAT−BT): P1=0, P2=24, P3=27 → avg = (0+24+27)/3 = **17**.

Now reverse the order (P2, P3, P1):
```
| P2 | P3 | P1            |
0    3    6              30
```
WT: P2=0, P3=3, P1=6 → avg = **3**. *Same processes, same total work, but average waiting dropped from 17 to 3* — just by ordering short jobs first.

> **The Convoy Effect.** That gap *is* the FCFS pathology: one long CPU-bound process at the front makes every short process behind it wait, like a single slow truck holding up a line of cars on a one-lane road. Throughput craters because short I/O-bound jobs can't get to their I/O. This single example motivates SJF.

- **Advantages:** simplest possible; no starvation (everyone eventually runs); fair in the "first come" sense.
- **Disadvantages:** poor average waiting time; **convoy effect**; bad for interactivity (a long job blocks responsiveness); non-preemptive.
- **Interview tip:** FCFS is the baseline you compare everything against, and the convoy effect is the reason it's almost never used alone for interactive systems.

---

### 12.4 SJF — Shortest Job First (non-preemptive)

- **Concept:** among the processes that have *arrived*, run the one with the smallest burst time. Non-preemptive once started.
- **Why it's special:** SJF is **provably optimal for minimizing average waiting time** among non-preemptive algorithms (a classic result — given a fixed set of jobs, ordering by shortest burst minimizes mean waiting time). Intuition: a short job placed before a long one helps the short job a lot and delays the long one only a little.
- **The catch:** you must *know* burst times in advance — generally impossible. Real systems **estimate** the next burst using exponential averaging of past bursts:
  ```
  τ(n+1) = α · t(n) + (1−α) · τ(n)
  ```
  where t(n) is the actual last burst, τ the prediction, and α∈[0,1] weights recent history. This is a tested formula.

**Worked example:**

| Process | AT | BT |
|---|---|---|
| P1 | 0 | 7 |
| P2 | 2 | 4 |
| P3 | 4 | 1 |
| P4 | 5 | 4 |

At t=0 only P1 has arrived → run P1 (0–7, non-preemptive). At t=7 the arrived/ready set is {P2(4), P3(1), P4(4)}; pick shortest → P3(1) runs 7–8. Then {P2(4), P4(4)} → tie, pick lower PID P2 (8–12), then P4 (12–16).
```
| P1          | P3 | P2     | P4     |
0            7    8    12      16
```
CT: P1=7, P2=12, P3=8, P4=16.
TAT (CT−AT): P1=7, P2=10, P3=4, P4=11 → avg = 32/4 = **8.0**.
WT (TAT−BT): P1=0, P2=6, P3=3, P4=7 → avg = 16/4 = **4.0**.

- **Advantages:** minimal average waiting time (provably); great when burst times are known/predictable.
- **Disadvantages:** requires knowing/predicting burst times; **starvation** of long jobs if short jobs keep arriving; non-preemptive (a newly-arrived shorter job must wait).
- **Failure mode:** in a system flooded with short jobs, a long job may *never* run (starvation). Aging (gradually raising a waiting job's priority) is the cure.

---

### 12.5 SRTF — Shortest Remaining Time First (preemptive SJF)

- **Concept:** the preemptive version of SJF. At every arrival, compare the new process's burst with the *remaining* time of the running process; if the newcomer is shorter, **preempt**.
- **Decision points:** every time a process arrives (and on completion).

**Worked example (same data as SJF above):**

| Process | AT | BT |
|---|---|---|
| P1 | 0 | 7 |
| P2 | 2 | 4 |
| P3 | 4 | 1 |
| P4 | 5 | 4 |

- t=0: only P1 → run P1. Remaining: P1=7.
- t=2: P2 arrives (4). Running P1 remaining = 5. 4 < 5 → **preempt P1**, run P2. (P1 rem=5)
- t=4: P3 arrives (1). P2 remaining = 4−2 = 2. 1 < 2 → **preempt P2**, run P3. (P2 rem=2)
- t=5: P3 has 0 left? P3 ran 4→5 = 1 unit, done at t=5. Also P4 arrives (4) at t=5. Ready: P1(5), P2(2), P4(4) → shortest = P2(2), run P2 (5→7). (P2 done at 7)
- t=7: ready P1(5), P4(4) → shortest P4(4), run P4 (7→11).
- t=11: run P1(5) (11→16).
```
| P1 | P2 | P3 | P2 | P4    | P1        |
0    2    4    5    7      11          16
```
CT: P3=5, P2=7, P4=11, P1=16.
TAT (CT−AT): P1=16, P2=5, P3=1, P4=6 → avg = 28/4 = **7.0**.
WT (TAT−BT): P1=9, P2=1, P3=0, P4=2 → avg = 12/4 = **3.0**.

Compare to non-preemptive SJF on the same data (avg WT 4.0): **SRTF improved average waiting to 3.0** by letting short newcomers cut ahead. That's the payoff of preemption — at the cost of more context switches and more starvation risk for P1 (note P1's waiting jumped to 9).

- **Advantages:** lowest average waiting time among these (optimal in the preemptive, known-burst idealization).
- **Disadvantages:** needs burst prediction; **frequent context switches** (overhead); worst starvation for long jobs.

---

### 12.6 Round Robin (RR)

- **Concept:** time-sharing's workhorse. Each process gets a fixed **time quantum** (time slice); when it expires, the process is preempted and moved to the back of the ready queue. Preemptive, FCFS-within-the-queue.
- **The quantum is everything:**
  - Quantum **too large** → RR degenerates into FCFS (each job finishes within its slice; convoy returns).
  - Quantum **too small** → excessive context-switch overhead (you spend more time switching than computing).
  - Rule of thumb: ~80% of CPU bursts should be shorter than the quantum; typical values 10–100 ms.

**Worked example (quantum = 4):**

| Process | AT | BT |
|---|---|---|
| P1 | 0 | 5 |
| P2 | 0 | 3 |
| P3 | 0 | 8 |

Queue starts [P1,P2,P3].
- P1 runs 0–4 (rem 1), requeue → [P2,P3,P1]
- P2 runs 4–7 (rem 0, done) → [P3,P1]
- P3 runs 7–11 (rem 4), requeue → [P1,P3]
- P1 runs 11–12 (rem 0, done) → [P3]
- P3 runs 12–16 (rem 0, done)
```
| P1   | P2  | P3   | P1| P3   |
0      4     7     11  12     16
```
CT: P1=12, P2=7, P3=16.
TAT: P1=12, P2=7, P3=16 → avg = 35/3 = **11.67**.
WT (TAT−BT): P1=7, P2=4, P3=8 → avg = 19/3 = **6.33**.
Response time (first CPU − AT): P1=0, P2=4, P3=7 → avg = **3.67** (RR's strength: bounded, low response time).

- **Advantages:** fair (everyone gets regular turns), **bounded response time** (no starvation — you wait at most (n−1)·quantum for your next turn), great for time-sharing/interactive systems.
- **Disadvantages:** higher average turnaround than SJF; performance hinges on quantum tuning; context-switch overhead.
- **Interview tip:** RR optimizes *response time and fairness*, not average turnaround. If asked "best for interactive systems?", RR (or MLFQ) is the answer.

---

### 12.7 Priority Scheduling

- **Concept:** each process has a priority; the CPU goes to the highest-priority ready process. Can be preemptive or non-preemptive. (Convention varies — sometimes lower number = higher priority; *state your convention*.)
- **SJF is a special case** of priority scheduling where priority = inverse of next burst length.
- **The killer problem — starvation:** a steady stream of high-priority jobs can starve low-priority ones forever. Legend: when MIT's IBM 7094 was shut down in 1973, a low-priority job submitted in 1967 was found still waiting. (Often-repeated systems lore; treat as illustrative anecdote rather than rigorously documented fact.)
- **The cure — aging:** gradually increase a waiting process's priority over time, so any job eventually becomes high-priority enough to run.

**Worked example (preemptive, lower number = higher priority):**

| Process | AT | BT | Priority |
|---|---|---|---|
| P1 | 0 | 4 | 2 |
| P2 | 1 | 3 | 1 (highest) |
| P3 | 2 | 1 | 3 |

- t=0: only P1 → run P1.
- t=1: P2 (pri 1) arrives, higher than P1 (pri 2) → preempt, run P2 (1→4).
- t=4: P2 done. Ready P1(rem 3, pri2), P3(1, pri3) → P1 higher → run P1 (4→7).
- t=7: run P3 (7→8).
```
| P1 | P2     | P1     | P3 |
0    1    4        7    8
```
CT: P1=7, P2=4, P3=8. TAT: P1=7, P2=3, P3=6 → avg ≈ **5.33**. WT: P1=3, P2=0, P3=5 → avg ≈ **2.67**.

- **Advantages:** flexible; lets the system express importance (real-time tasks, system daemons).
- **Disadvantages:** starvation (needs aging); priority inversion (a high-priority task blocked on a lock held by a low-priority task — see the Mars Pathfinder case in §13).

---

### 12.8 Multilevel Queue (MLQ)

- **Concept:** partition the ready queue into **several separate queues** by process *class* (e.g., system, interactive, batch), each with its **own scheduling algorithm**, and a fixed scheduling policy *between* queues (usually strict priority: run lower queues only when higher ones are empty).
- **Example layout:**
  ```
  Queue 0: System processes      (Round Robin)     <- highest priority
  Queue 1: Interactive processes (Round Robin)
  Queue 2: Batch processes       (FCFS)            <- lowest priority
  ```
- **Key property:** a process is **permanently assigned** to one queue (no movement). This is rigid: it can't adapt if a process changes behavior.
- **Problem:** lower queues can starve when higher queues stay busy (mitigate with time-slicing *between* queues — e.g., 80% CPU to queue 0, 20% to queue 1).

---

### 12.9 Multilevel Feedback Queue (MLFQ)

- **Concept:** MLQ's flexible cousin and the basis of real schedulers. Processes **move between queues** based on observed behavior. The scheduler *learns* whether a process is interactive (short bursts) or CPU-bound (long bursts) without being told.
- **The rules (Arpaci-Dusseau formulation):**
  1. If Priority(A) > Priority(B), A runs.
  2. If equal priority, they round-robin.
  3. A **new** job starts at the **highest** priority (assume it's interactive).
  4. If a job uses its **entire** time slice (CPU-bound behavior), **demote** it (lower priority, longer quantum).
  5. If a job **gives up** the CPU before the slice ends (I/O — interactive behavior), it **stays** at its level.
  6. **Periodic priority boost:** every period S, move *all* jobs to the top queue (prevents starvation and adapts to phase changes).

```
  Q0 (quantum 8, high pri)   <- new & interactive jobs
       | uses full slice -> demote
  Q1 (quantum 16)
       | uses full slice -> demote
  Q2 (quantum 32, FCFS, low) <- CPU-bound jobs sink here
       ^
       |  periodic boost lifts everyone back to Q0
```

- **Why it's brilliant:** it approximates SJF *without knowing burst times* — short/interactive jobs naturally float to the top (low response time), long jobs sink to the bottom (still progress, but don't hog responsiveness). It self-tunes. Rules 4–5 are the "feedback." Rule 6 prevents starvation and handles a CPU-bound job that *becomes* interactive.
- **Used by:** the spirit of MLFQ underlies the schedulers in classic UNIX, older Windows, and the FreeBSD ULE scheduler. (Modern Linux uses **CFS** — Completely Fair Scheduler, based on virtual runtime / red-black tree — and since 6.6, **EEVDF**; these are weighted-fair-share schedulers rather than strict MLFQ, but solve the same interactivity-vs-fairness problem differently.)

- **Advantages:** adaptive, no burst-time prediction needed, low response time for interactive jobs, no permanent starvation (with boosting), general-purpose.
- **Disadvantages:** many tunable parameters (number of queues, quanta, boost interval) — hard to get right; gameable (a process could issue a token I/O just before its slice ends to stay high-priority — real schedulers account for total CPU used, not just per-slice behavior, to defeat this).

### 12.10 Scheduling algorithms — master comparison

| Algorithm | Preemptive? | Optimizes | Starvation? | Needs burst time? | Best for |
|---|---|---|---|---|---|
| FCFS | No | simplicity | No | No | batch, simple |
| SJF | No | avg waiting (optimal) | **Yes** | Yes (estimate) | known/predictable bursts |
| SRTF | Yes | avg waiting (best) | **Yes** | Yes | minimizing waiting |
| Round Robin | Yes | response time, fairness | No | No | **time-sharing/interactive** |
| Priority | Either | importance ordering | **Yes** (without aging) | No | mixed-importance |
| MLQ | Usually | class separation | possible | No | distinct job classes |
| MLFQ | Yes | adaptivity (approx SJF) | No (with boost) | **No** | **general-purpose** |

---

#### Interview Questions — CPU Scheduling

##### Easy

> **Q1. Define turnaround time and waiting time, and give the formulas.** · *Easy · ~1 min*
>
> **Answer.** Turnaround time = Completion − Arrival (total time in system). Waiting time = Turnaround − Burst = time spent in the ready queue. So WT = CT − AT − BT.

> **Q2. What is the convoy effect and which algorithm exhibits it?** · *Easy · ~1 min*
>
> **Answer.** The convoy effect is when one long CPU-bound process at the front of the queue forces many short processes to wait, tanking average waiting time and throughput. It's the classic flaw of **FCFS**.

##### Medium

> **Q3. SJF gives minimal average waiting time — why isn't it used in practice as-is?** · *Medium · ~3 min*
>
> **Answer.** Because it requires knowing each process's *next CPU burst length* in advance, which is generally impossible. Real schedulers can only *estimate* it (exponential averaging of past bursts), and the estimate can be wrong. SJF also **starves** long jobs when short jobs keep arriving. Practical schedulers (MLFQ, CFS) approximate SJF's benefit — letting short/interactive jobs run sooner — without needing the burst length, by observing behavior instead of predicting it.

> **Q4. How does the time quantum affect Round Robin? What happens at the two extremes?** · *Medium · ~3 min*
>
> **Answer.** The quantum trades responsiveness against overhead. **Too large** → RR degenerates into FCFS (most jobs finish within one slice, so the convoy effect returns and response time worsens). **Too small** → context-switch overhead dominates (the CPU spends a large fraction of time saving/restoring state instead of doing work). The sweet spot keeps the quantum large enough that switching overhead is a small fraction, but small enough for good response time — typically a quantum that ~80% of bursts fit within, often 10–100 ms.

##### Hard

> **Q5. Given AT/BT for 4 processes, compute average waiting time under SRTF. Show the Gantt chart.** · *Hard · ~7 min*
>
> Processes: P1(AT 0, BT 8), P2(AT 1, BT 4), P3(AT 2, BT 9), P4(AT 3, BT 5).
>
> **Answer.**
> - t=0: P1 runs (only arrival). rem: P1=8.
> - t=1: P2 arrives (4) < P1 rem(7) → preempt, run P2. rem: P1=7,P2=4.
> - t=2: P3 arrives (9); P2 rem=3 is smallest → keep P2.
> - t=3: P4 arrives (5); P2 rem=2 smallest → keep P2.
> - t=5: P2 done. Ready: P1(7), P3(9), P4(5) → P4 smallest → run P4 (5→10).
> - t=10: ready P1(7), P3(9) → P1 → run P1 (10→17).
> - t=17: run P3 (17→26).
>
> ```
> | P1 | P2       | P4    | P1        | P3        |
> 0    1    5         10          17          26
> ```
> CT: P1=17, P2=5, P3=26, P4=10.
> TAT (CT−AT): P1=17, P2=4, P3=24, P4=7 → sum 52.
> WT (TAT−BT): P1=9, P2=0, P3=15, P4=2 → sum 26 → **avg WT = 26/4 = 6.5**.
>
> **Common mistakes:** (a) forgetting that preemption decisions happen at *every arrival*, (b) comparing new burst to the running job's *original* burst instead of its *remaining* time, (c) mishandling ties (define a rule — typically the running process keeps the CPU on a tie to avoid needless switches).

> **Q6. Explain how MLFQ approximates SJF without knowing burst times, and how it prevents the gaming and starvation problems.** · *Hard · ~7 min*
>
> **Answer.** MLFQ infers job type from behavior. New jobs start at the top priority. A job that *uses its whole quantum* is acting CPU-bound, so it's demoted to a lower, longer-quantum queue; a job that *yields early* (for I/O) is acting interactive, so it stays high. Over time, short/interactive jobs cluster at the top (run quickly → low response time, like SJF favoring short jobs) while long jobs sink to the bottom (still make progress with big quanta, but don't block responsiveness). This reproduces SJF's "short jobs first" effect *using observed behavior as a proxy for burst length* — no prediction required. **Gaming:** a sneaky job could issue a trivial I/O right before its quantum expires to appear interactive and never get demoted. The fix is **accounting total CPU time used at a level** rather than per-slice behavior — once a job consumes its time budget at a level (regardless of how it spreads it), it's demoted; this defeats the "relinquish-just-in-time" trick. **Starvation:** if high queues stay busy, bottom jobs never run. The fix is a **periodic priority boost** — every interval S, move all jobs back to the top queue, guaranteeing every job periodically gets high-priority treatment and also adapting to a CPU-bound job that later turns interactive. These two refinements (CPU-time accounting + boosting) turn the naive MLFQ into a robust, real-world scheduler.

> **Q7. Can the average waiting time under preemptive scheduling ever be *worse* than non-preemptive for the same workload? Reason carefully.** · *Hard · ~5 min*
>
> **Answer.** For the *idealized* metric (ignoring switch cost), SRTF is optimal, so it's never worse than SJF on average waiting. But in **practice, yes** — preemption adds context-switch overhead (saving/restoring state, cache/TLB pollution) that the idealized Gantt-chart calculation ignores. With many preemptions and a workload of similar-length jobs, the accumulated switch cost can make real wall-clock waiting/turnaround worse than a non-preemptive run that switches rarely. Also, *poorly chosen* preemptive policies (e.g., RR with a tiny quantum) can have worse *average turnaround* than FCFS even in the idealized model, because frequent rotation delays every job's completion. So the precise answer: in the cost-free theoretical model SRTF ≤ SJF for average waiting, but once you account for switching overhead, or compare RR-style fairness policies on turnaround, preemption can lose. This is why the right answer to "which scheduler is best?" is always "best *for which metric*, and at what overhead?"

##### Further reading — Scheduling
- OSTEP, "Scheduling: Introduction," "Scheduling: The Multi-Level Feedback Queue" (the clearest MLFQ treatment, free).
- Silberschatz, Ch. 5.
- Linux CFS / EEVDF documentation (`Documentation/scheduler/` in the kernel tree) — primary.
- Arpaci-Dusseau MLFQ chapter for the gaming/boosting rules.

---

## 13. Process Synchronization

### 13.1 The problem: shared mutable state under concurrency

When multiple threads/processes share data and run concurrently, the *interleaving* of their operations becomes nondeterministic. The classic disaster is the **race condition**: the outcome depends on the unpredictable order of execution. Consider two threads both doing `counter++` on a shared `counter` starting at 5:

`counter++` is **not atomic** — it compiles to three steps:
```
  LOAD  reg, counter      ; read
  ADD   reg, 1            ; modify
  STORE counter, reg      ; write
```
A bad interleaving:
```
  T1: LOAD reg=5
  T2: LOAD reg=5          (T1 was preempted before storing)
  T1: ADD -> 6 ; STORE counter=6
  T2: ADD -> 6 ; STORE counter=6
  Result: counter = 6   (should be 7!)  -- a "lost update"
```
The increment was lost because both threads read the old value before either wrote. This is *the* foundational concurrency bug, and it's invisible most of the time — it only manifests on the rare unlucky interleaving, which is what makes concurrency bugs so vicious (Heisenbugs).

### 13.2 The critical section and the three requirements

A **critical section** is the code region that accesses shared data and must not be executed by more than one thread at a time. Any correct solution to the critical-section problem must satisfy three properties (Dijkstra):

1. **Mutual exclusion:** at most one thread in the critical section at a time.
2. **Progress:** if no one is in the critical section and some threads want in, the selection of who enters can't be postponed indefinitely (no thread outside the CS may block others).
3. **Bounded waiting:** there's a limit on how many times others can enter before a waiting thread gets its turn (no starvation).

> A solution that gives mutual exclusion but allows starvation (violates #3) or can deadlock (violates #2) is *wrong*, even though it "works" most of the time. All three are required.

### 13.3 The synchronization toolkit, from low to high level

**1. Disabling interrupts (uniprocessor only).** The original blunt hammer: turn off interrupts so no preemption can occur mid-critical-section. Works on a single CPU but is useless on multiprocessors (other cores keep running) and dangerous (a long CS with interrupts off stalls the whole system). Only the kernel can do it. Used for very short kernel critical sections.

**2. Atomic hardware instructions.** Modern CPUs provide atomic read-modify-write instructions — **Test-and-Set**, **Compare-and-Swap (CAS)**, **Fetch-and-Add** — that the hardware guarantees execute indivisibly. These are the bedrock on which all higher-level primitives are built. Example spinlock with test-and-set:
```c
// TestAndSet(lock) atomically sets *lock = 1 and returns the OLD value
while (TestAndSet(&lock) == 1)   // spin until we observe it was 0
    ;                            // busy-wait
/* critical section */
lock = 0;                        // release
```
This is a **spinlock**: it busy-waits ("spins"), burning CPU. Good when the wait is expected to be *very short* (shorter than a context switch) and on multiprocessors; terrible for long waits (wasted cycles) and on a uniprocessor (the spinner holds the only CPU the holder needs to release the lock).

**3. Mutex (mutual-exclusion lock).** A lock with two operations, `lock()`/`unlock()`. Crucially, a mutex has an **owner** — only the thread that locked it may unlock it. If the lock is held, a blocking mutex puts the waiter to *sleep* (yields the CPU) rather than spinning, and wakes it when the lock frees. Use for protecting a critical section.

**4. Semaphore (Dijkstra, 1965).** An integer counter with two atomic operations:
```
  wait(S)   { while (S <= 0) ; S--; }   // P() / down / acquire
  signal(S) { S++; }                    // V() / up / release
```
(Real implementations block instead of busy-waiting.)
- A **binary semaphore** (counts 0/1) can act like a lock.
- A **counting semaphore** (starts at N) allows up to N concurrent accesses — e.g., a pool of N identical resources (N database connections).
- Semaphores also do **signaling/ordering** between threads, not just mutual exclusion — e.g., "thread B must wait until thread A produces an item" (producer signals, consumer waits). This is the key capability a mutex *lacks*.

**5. Monitors & condition variables.** A higher-level construct (Hoare/Brinch Hansen) that bundles shared data + the procedures that operate on it + automatic mutual exclusion, with **condition variables** for waiting/signaling on logical conditions (`wait`/`signal`/`broadcast`). Java's `synchronized`/`wait`/`notify` and `pthread` condition variables embody this. Monitors make correct synchronization easier by structuring it, reducing the chance of forgetting an unlock.

### 13.4 Mutex vs Semaphore vs Binary Semaphore — the high-frequency comparison

| Aspect | Mutex | Binary Semaphore | Counting Semaphore |
|---|---|---|---|
| Value range | locked/unlocked | 0/1 | 0..N |
| Ownership | **Yes** (only locker unlocks) | **No** (any thread can signal) | No |
| Primary purpose | Mutual exclusion | Mutual exclusion *or* signaling | Manage N resources / signaling |
| Can signal between threads? | No (not its job) | Yes | Yes |
| Priority inheritance | Often supported | Usually not | Usually not |

> **The crucial distinction.** A **mutex is for locking** (it has an owner; it's a key one thread holds and returns). A **semaphore is for signaling/counting** (no owner; any thread can post). Using a binary semaphore *as* a mutex works mechanically but loses ownership semantics and priority-inheritance support — and lets a bug in thread B "unlock" a critical section thread A is in. Choose the primitive that matches the *intent*: protecting a resource → mutex; coordinating order or counting resources → semaphore.

### 13.5 Classic problems (know these by name)

- **Producer–Consumer (bounded buffer):** producers add items, consumers remove them, from a fixed-size buffer. Needs a mutex (protect the buffer) plus two counting semaphores (`empty` slots and `full` slots) for signaling. The canonical demonstration that you often need *both* mutual exclusion and signaling.
- **Readers–Writers:** many readers may read concurrently, but a writer needs exclusive access. Variants trade off reader vs writer priority (and risk starving one side).
- **Dining Philosophers (Dijkstra, 1965):** five philosophers, five forks, each needs two adjacent forks to eat. The illustration of **deadlock** (all grab the left fork simultaneously → circular wait) and its prevention (impose fork ordering, allow at most 4 to sit, or pick up both forks atomically). It's the bridge from synchronization to §14.

### 13.6 Priority inversion — and the Mars Pathfinder story

**Priority inversion:** a high-priority task is blocked waiting for a lock held by a low-priority task — and a *medium*-priority task (which doesn't need the lock) preempts the low-priority holder, so the holder can't run to release the lock, so the high-priority task is stuck indefinitely behind a *medium* task. Priorities are effectively inverted.

> **The famous case.** In 1997, NASA's **Mars Pathfinder** lander began experiencing system resets on Mars. The cause was textbook priority inversion: a high-priority bus-management thread blocked on a mutex held by a low-priority meteorological thread, while medium-priority tasks kept preempting the low-priority one. A watchdog timer, seeing the high-priority task starved, reset the system. The fix, uploaded *from Earth to Mars*, enabled **priority inheritance** on the mutex (the low-priority holder temporarily inherits the high priority of the waiter, so it runs, finishes, and releases the lock). This is the most famous concurrency bug in history and the standard motivation for priority-inheritance protocols. (Source: Glenn Reeves' widely-cited account, JPL, 1997.)

---

#### Interview Questions — Synchronization

##### Easy

> **Q1. What is a race condition?** · *Easy · ~1 min*
>
> **Answer.** A bug where the program's result depends on the nondeterministic timing/interleaving of concurrent threads accessing shared data. The classic example is a lost update when two threads do a non-atomic `counter++` and both read the old value before either writes.

> **Q2. What is a critical section?** · *Easy · ~1 min*
>
> **Answer.** A region of code that accesses shared resources and must be executed by only one thread at a time to avoid race conditions.

##### Medium

> **Q3. Difference between a mutex and a semaphore?** · *Medium · ~3 min*
>
> **Answer.** A **mutex** is a locking mechanism with **ownership** — only the thread that locked it can unlock it — used for mutual exclusion of a critical section. A **semaphore** is a signaling/counting mechanism with **no ownership** — any thread can call `wait`/`signal` — used both for mutual exclusion (binary) and, more importantly, for *coordination/counting* (a counting semaphore manages N resources; signaling lets one thread tell another to proceed). Rule of thumb: protect a resource → mutex; signal an event or count resources → semaphore. A binary semaphore can mimic a mutex but lacks ownership and priority-inheritance, so it's not a true substitute.

> **Q4. What are the three requirements any critical-section solution must satisfy?** · *Medium · ~2 min*
>
> **Answer.** (1) Mutual exclusion — at most one thread inside at a time; (2) Progress — if the CS is free and some threads want in, one must be allowed in without indefinite delay; (3) Bounded waiting — a thread can't be made to wait forever while others repeatedly enter (no starvation). All three are required; a solution that only provides mutual exclusion can still be wrong.

##### Hard

> **Q5. Explain priority inversion, why it's dangerous, and how priority inheritance fixes it. Reference a real incident.** · *Hard · ~6 min*
>
> **Answer.** Priority inversion occurs when a high-priority task H is blocked waiting on a lock held by a low-priority task L, and a medium-priority task M (needing no lock) preempts L. Now L can't run to release the lock, H stays blocked, and effectively M (medium) is running while H (high) waits — the priority ordering is inverted. It's dangerous in real-time systems because H can miss its deadline indefinitely. **Priority inheritance** fixes it: while L holds a lock that H wants, L *temporarily inherits H's priority*, so L can't be preempted by M; L runs, finishes its critical section, releases the lock (reverting to its own priority), and H proceeds. The famous case is the 1997 **Mars Pathfinder**, which kept resetting on Mars due to exactly this — a high-priority bus thread blocked on a mutex held by a low-priority weather thread while medium tasks ran; engineers remotely enabled priority inheritance on the mutex (a VxWorks option) to fix it. An alternative is the **priority ceiling protocol** (a lock is assigned the highest priority of any task that may use it; whoever holds it runs at that ceiling), which also prevents inversion and can prevent certain deadlocks.

> **Q6. Implement a producer–consumer bounded buffer using semaphores. Why do you need both semaphores AND a mutex?** · *Hard · ~7 min*
>
> **Answer.**
> ```
> semaphore empty = N;   // counts empty slots (producers wait on this)
> semaphore full  = 0;   // counts filled slots (consumers wait on this)
> mutex     m;           // protects buffer structure
>
> Producer:                          Consumer:
>   wait(empty);   // slot available?   wait(full);    // item available?
>   wait(m);       // exclusive access   wait(m);
>     add item to buffer                   remove item from buffer
>   signal(m);                          signal(m);
>   signal(full);  // one more item      signal(empty); // one more free slot
> ```
> **Why both:** the **mutex** provides *mutual exclusion* on the shared buffer data structure (two producers must not corrupt the buffer by inserting simultaneously). The **counting semaphores** provide *signaling/synchronization*: `empty` makes a producer block when the buffer is full (it can't just spin or overwrite), and `full` makes a consumer block when the buffer is empty (nothing to take). A mutex alone can't express "wait until there's a free slot" — that's a counting condition, not mutual exclusion. So you need mutual exclusion (mutex) *and* condition signaling (semaphores) — two distinct concerns. **Critical detail:** the order matters — `wait(empty)` must come *before* `wait(m)` in the producer. If you reversed them (`wait(m)` then `wait(empty)`), a producer could grab the mutex and then block on a full buffer while *holding* the mutex, so no consumer could ever acquire the mutex to remove an item → **deadlock**. This ordering subtlety is exactly the kind of thing interviewers probe.

##### Further reading — Synchronization
- Dijkstra, "Cooperating Sequential Processes," 1965/68 (primary — semaphores).
- OSTEP, "Locks," "Condition Variables," "Semaphores."
- Silberschatz, Ch. 6–7.
- Glenn Reeves, "What really happened on Mars?" (JPL, 1997) — the Pathfinder account.

---

## 14. Deadlocks

### 14.1 What a deadlock is — first principles

A **deadlock** is a state in which a set of processes are each blocked, waiting for a resource that another process in the set holds — so *none* can ever proceed. It's a permanent, circular standoff. The dining philosophers grabbing all-left-forks-at-once is the canonical picture: each holds one fork and waits forever for its neighbor's.

> **Analogy.** Four cars reach a four-way intersection simultaneously, each edges forward into the box, and now each is blocked by the car to its right. No one can move because no one will back up. That gridlock *is* a deadlock — and notice it required all four cars to commit before anyone yielded.

### 14.2 The Coffman conditions — all four must hold

A deadlock can occur **only if all four** of these hold simultaneously (Coffman et al., 1971). Break any one and deadlock is impossible — this is the key to prevention.

1. **Mutual exclusion:** at least one resource is non-shareable (only one process can use it at a time).
2. **Hold and wait:** a process holds at least one resource while waiting to acquire others.
3. **No preemption:** a resource can't be forcibly taken; it's released only voluntarily.
4. **Circular wait:** there exists a cycle of processes P1→P2→…→Pn→P1, each waiting for a resource held by the next.

> Memorize the four (mnemonic: **M**utual exclusion, **H**old-and-wait, **N**o preemption, **C**ircular wait → "**M**y **H**old **N**ever **C**ircular"). Circular wait *implies* the other three are present, but you need all four stated; circular wait is the one most strategies attack.

### 14.3 The four strategies for handling deadlock

| Strategy | Idea | Cost | Used by |
|---|---|---|---|
| **Prevention** | Structurally negate one Coffman condition so deadlock *can't* arise | Often low resource utilization / inconvenient | Specialized systems |
| **Avoidance** | Allow conditions but only grant requests that keep the system in a *safe* state (Banker's algorithm) | Needs max-claims in advance; runtime overhead | Rare in practice |
| **Detection & recovery** | Let deadlocks happen, detect them (cycle search), then recover (kill/preempt) | Detection overhead; recovery is disruptive | Databases (deadlock victim) |
| **Ignore ("ostrich algorithm")** | Pretend they don't happen; reboot if one does | Zero overhead; occasional hang | **Linux, Windows** (general-purpose) |

> **Why general-purpose OSes use the ostrich algorithm.** Deadlocks among *user* processes competing for OS resources are rare enough, and prevention/avoidance costly/inconvenient enough, that mainstream OSes mostly *ignore* the possibility and rely on the user/admin to kill a hung process or reboot. Tanenbaum named this the "ostrich algorithm" (head in the sand). Databases, by contrast, *do* detect-and-recover (they pick a "victim" transaction to roll back) because deadlocks there are common and rollback is cheap and clean.

### 14.4 Prevention — negating each condition

- **Negate mutual exclusion:** make resources shareable (e.g., read-only files; spooling printers). Often impossible — some resources are inherently exclusive.
- **Negate hold-and-wait:** require a process to request *all* resources at once before starting (or release everything before requesting more). Hurts utilization (resources held but unused) and risks starvation.
- **Negate no-preemption:** allow the OS to preempt resources (take them back). Works for CPU/memory (save/restore state) but not for things like a half-written file or a printer mid-job.
- **Negate circular wait:** impose a **total ordering** on resource types and require each process to request resources in increasing order. This is the most practical prevention technique — used widely in kernel lock-ordering disciplines (always acquire lock A before lock B, never the reverse). The dining philosophers' "make one philosopher pick up the right fork first" fix is exactly this.

### 14.5 Avoidance — the Banker's Algorithm (Dijkstra)

**Idea:** like a banker who won't grant a loan that could leave them unable to satisfy other customers, the OS grants a resource request only if doing so leaves the system in a **safe state** — a state where there exists *some* ordering of processes such that each can obtain its maximum needs and finish. If granting would risk an unsafe state, the process waits even though resources are free.

**Data structures (m resource types, n processes):**
- `Available[m]` — units of each resource currently free.
- `Max[n][m]` — each process's maximum claim.
- `Allocation[n][m]` — what each currently holds.
- `Need[n][m] = Max − Allocation` — what each may still request.

**Safety algorithm** (is the current state safe?):
```
Work = Available;  Finish[i] = false for all i
repeat:
  find i such that Finish[i]==false AND Need[i] <= Work (componentwise)
  if found:  Work = Work + Allocation[i];  Finish[i] = true   // i can finish, returns its resources
  else: break
if all Finish[i]==true -> SAFE (the order found is a safe sequence)
else -> UNSAFE
```

**Worked example.** 5 processes (P0–P4), 3 resource types A(10), B(5), C(7). Snapshot:

| Process | Alloc (A B C) | Max (A B C) | Need = Max−Alloc |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

Total allocated A = 0+2+3+2+0 = 7, B = 1+0+0+1+0 = 2, C = 0+0+2+1+2 = 5.
Available = Total − Allocated = (10−7, 5−2, 7−5) = **(3 3 2)**.

Run safety with Work = (3 3 2):
- Need(P1)=(1 2 2) ≤ (3 3 2)? Yes → finish P1. Work += Alloc(P1)=(2 0 0) → Work=(5 3 2).
- Need(P3)=(0 1 1) ≤ (5 3 2)? Yes → finish P3. Work += (2 1 1) → (7 4 3).
- Need(P4)=(4 3 1) ≤ (7 4 3)? Yes → finish P4. Work += (0 0 2) → (7 4 5).
- Need(P0)=(7 4 3) ≤ (7 4 5)? Yes → finish P0. Work += (0 1 0) → (7 5 5).
- Need(P2)=(6 0 0) ≤ (7 5 5)? Yes → finish P2. Work += (3 0 2) → (10 5 7).
- All finished → **SAFE**, with safe sequence **⟨P1, P3, P4, P0, P2⟩**.

**Resource-request check.** Suppose P1 now requests (1 0 2). Steps:
1. Request ≤ Need(P1)=(1 2 2)? (1 0 2)≤(1 2 2) yes.
2. Request ≤ Available=(3 3 2)? (1 0 2)≤(3 3 2) yes.
3. *Pretend* to grant: Available=(2 3 0), Alloc(P1)=(3 0 2), Need(P1)=(0 2 0). Run safety on this new state — it turns out safe (sequence ⟨P1,P3,P4,P0,P2⟩ still works), so **grant** the request.

If the safety check had failed, P1 would **wait** and the pretend-grant is rolled back — even though the resources were physically available. That's avoidance: refusing safe-looking-but-unsafe grants.

- **Limitations:** requires each process to declare its **maximum** resource claim up front (rarely known), assumes a fixed number of processes/resources, and runs an O(n²·m) safety check per request (overhead). These make it largely theoretical for general OSes, though the *concept* (safe states) is foundational.

### 14.6 Detection and recovery

- **Detection (single instance per resource type):** build a **wait-for graph** (processes as nodes; edge P→Q means P waits for a resource Q holds). A **cycle = deadlock**. Run cycle detection periodically.
- **Detection (multiple instances):** use a variant of the Banker's safety algorithm on current allocations (no Max needed — if no process can finish with what's available, the unfinished ones are deadlocked).
- **Recovery:** (a) **abort** processes — all deadlocked ones (drastic) or one at a time until the cycle breaks (pick a low-cost "victim"); (b) **preempt** resources — roll a process back to a safe checkpoint and take its resources. Databases choose a victim transaction and roll it back — minimal, clean.

### 14.7 Deadlock vs Starvation vs Livelock — the comparison

| Concept | What happens | Can it resolve on its own? |
|---|---|---|
| **Deadlock** | Processes blocked in a circular wait; *none* progress | No — permanent without intervention |
| **Starvation** | A process waits indefinitely while *others* keep progressing (e.g., low priority forever skipped) | Possibly (luck/aging); not guaranteed |
| **Livelock** | Processes are *active* (not blocked) but keep responding to each other and make no progress (two people stepping aside in a hallway, repeatedly, in sync) | Possibly, with randomization/backoff |

> **Livelock vs deadlock — the trap.** In deadlock, processes are *blocked* (doing nothing). In livelock, they're *busy* — running, changing state — but collectively going nowhere. CPU usage looks high in livelock, zero (for those processes) in deadlock. The fix for livelock is often randomized backoff (like Ethernet's exponential backoff) to break the lockstep.

---

#### Interview Questions — Deadlocks

##### Easy

> **Q1. What is a deadlock?** · *Easy · ~1 min*
>
> **Answer.** A situation where a set of processes are each blocked waiting for a resource held by another process in the set, so none can ever proceed — a permanent circular standoff.

> **Q2. Name the four Coffman conditions.** · *Easy · ~1 min*
>
> **Answer.** Mutual exclusion, hold-and-wait, no preemption, and circular wait. All four must hold simultaneously for a deadlock to occur.

##### Medium

> **Q3. How does the circular-wait prevention technique work, and where is it used in real systems?** · *Medium · ~3 min*
>
> **Answer.** Impose a global **total ordering** on resource types and require every process to acquire resources strictly in increasing order. A cycle requires some process to request a lower-numbered resource while holding a higher-numbered one, which the ordering forbids — so no cycle can form. In real systems this is the **lock-ordering discipline** used pervasively in kernels and concurrent code: e.g., "always acquire the inode lock before the page lock," documented and enforced (sometimes by tools like Linux's lockdep). It's the most practical prevention method because it doesn't waste resources like the hold-and-wait or all-at-once approaches.

> **Q4. Deadlock vs starvation vs livelock — distinguish them.** · *Medium · ~3 min*
>
> **Answer.** **Deadlock**: processes are blocked in a circular dependency; none can proceed, permanently. **Starvation**: a particular process waits indefinitely while *others* make progress (e.g., a low-priority job perpetually skipped) — the system advances, just not for the starved process. **Livelock**: processes are *not* blocked — they keep executing and changing state in response to each other — but make no net progress (two people repeatedly stepping the same way to pass in a hallway). Key tells: deadlock = blocked + circular; starvation = others progress, victim doesn't; livelock = everyone busy, no one advances.

##### Hard

> **Q5. Given a Banker's-algorithm snapshot, determine if the state is safe and find a safe sequence.** · *Hard · ~8 min*
>
> Use the §14.5 example. **Answer.** Available = (3 3 2). Apply the safety algorithm: P1's Need (1 2 2) fits → finish, Work=(5 3 2); P3 (0 1 1) → Work=(7 4 3); P4 (4 3 1) → Work=(7 4 5); P0 (7 4 3) → Work=(7 5 5); P2 (6 0 0) → Work=(10 5 7). All finish → **SAFE**, sequence **⟨P1, P3, P4, P0, P2⟩**. (Other valid sequences may exist; one is enough to prove safety.)
>
> **Common mistakes:** (a) comparing the request to `Max` instead of `Need`; (b) forgetting to *add back* a finished process's `Allocation` to `Work`; (c) declaring unsafe too early — you must keep scanning, because a process that didn't fit now may fit after others release resources.

> **Q6. The Banker's algorithm refuses some requests even when the resources are physically available. Why, and what's the practical objection to using it?** · *Hard · ~6 min*
>
> **Answer.** Banker's enforces *avoidance*: it grants a request only if the resulting state is **safe** — meaning there exists at least one ordering in which *every* process can still obtain its declared maximum and finish. A request can be physically satisfiable yet lead to an **unsafe** state, where some future combination of (legal) maximum requests could deadlock with no rescue ordering. By refusing such grants, Banker's guarantees deadlock can never occur — trading some immediate utilization for safety. The **practical objections**: (1) it requires every process to declare its **maximum** resource needs *in advance*, which is usually unknown or wildly conservative; (2) it assumes a fixed set of processes and resources (processes don't come and go, devices don't fail) — false in a real dynamic OS; (3) the safety check is O(n²·m) and runs on *every* request, adding latency. Because of these, mainstream OSes don't use it for general resource management (they use the ostrich algorithm or, for specific subsystems, prevention via lock ordering). Its enduring value is conceptual: the *safe vs unsafe state* distinction and the proof that avoidance is possible.
>
> **Subtlety to mention:** unsafe ≠ deadlocked. An unsafe state has not deadlocked yet — it merely *could*, in the worst case. Banker's is conservative: it avoids unsafe states even though many of them would, in practice, never actually deadlock.

##### Further reading — Deadlocks
- Coffman, Elphick, Shoshani, "System Deadlocks," *ACM Computing Surveys*, 1971 (primary — the four conditions).
- Dijkstra's Banker's algorithm (EWD manuscripts).
- Silberschatz, Ch. 8.
- OSTEP, "Common Concurrency Problems" (deadlock + non-deadlock bugs).

---

## Roadmap for Parts 2+

Part 1 deliberately went deep rather than wide. To complete the syllabus at this same depth, the remaining parts are organized as coherent units (each will open with `## Continuation (Part N)` and add no repeated content):

- **Part 2 — Memory:** Memory Management foundations, Contiguous allocation & fragmentation, Paging, Segmentation, Virtual Memory, Demand Paging, Page-Replacement Algorithms (FIFO, Optimal, LRU, LRU-approximations, with Belady's anomaly worked out), TLB & Effective Access Time numericals, Address translation numericals, Thrashing & the working-set model. *Includes:* Paging vs Segmentation, Virtual vs Physical memory comparison tables; full EAT/TLB/page-replacement numericals.
- **Part 3 — Storage & I/O:** File Systems (inodes, FAT, journaling, ext4/NTFS), Directory Structures, Disk Scheduling (FCFS/SSTF/SCAN/C-SCAN/LOOK/C-LOOK with worked head-movement numericals), I/O Systems, Device Management & drivers, RAID.
- **Part 4 — Protection, Security & Virtualization:** Protection vs Security, access control, authentication, common attacks/defenses, Virtualization (hypervisor types, hardware virt), Containers (namespaces + cgroups, containers vs VMs).
- **Part 5 — Advanced & Case Studies:** Distributed OS, Real-Time OS deep dive, Modern OS trends, Linux internals (scheduler CFS/EEVDF, VFS, memory subsystem), Windows internals (Executive, object manager), case studies.
- **Part 6 — Revision & Appendices:** the consolidated **Tricky/Trap questions** for the *entire* syllabus (deferred here by design), 100 most-asked interview Qs, 50 viva Qs, 50 one-liners, glossary, formula sheet, mnemonic tricks, Linux/Windows command references, and the one-page cheat sheet.

> Tell me to continue and I'll generate Part 2 next, picking up exactly at Memory Management with no overlap.

---

*End of Part 1. Foundations, process management, threads, scheduling, synchronization, and deadlocks — covered at interview/exam depth. Sources are cited per topic above; primary sources (Dijkstra, Coffman, Liedtke, Ritchie & Thompson, the kernel docs and POSIX) are preferred where a specific claim warrants them, and genuine debates (Tanenbaum–Torvalds, microkernel performance, the no-GIL transition) are flagged as such rather than presented as settled.*
