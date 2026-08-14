## Continuation (Part 4)

> **Operating Systems — Complete Course Notes**
> **Part 4 of 6 — Protection · Security · Authentication · Classic Attacks · Virtualization · Containers**
>
> Parts 1–3 built the machine from the metal up: processes and threads, scheduling, synchronization and deadlock (Part 1); the entire memory hierarchy from address translation to thrashing (Part 2); and the storage and I/O stack from the inode to RAID 6 (Part 3). Those parts answered *how the OS makes the machine usable*. Part 4 answers a different and increasingly central question: **how the OS makes the machine safe to share** — among programs that may be buggy, users who may be careless, and adversaries who are actively hostile. We then turn to **virtualization and containers**, the technologies that let one physical machine pretend to be many, which is the foundation of every cloud you have ever used.
>
> As before: deep first-principles prose, comparison tables, ASCII diagrams, worked examples, and Easy/Medium/Hard interview questions after each topic. **All "tricky/trap" questions remain deferred to the consolidated section in Part 6**, by design.

---

## Table of Contents — Part 4

- [31. Protection](#31-protection)
- [32. Access Control Models — Access Matrix, ACLs, Capabilities](#32-access-control-models--access-matrix-acls-capabilities)
- [33. Security](#33-security)
- [34. Authentication](#34-authentication)
- [35. Classic Attacks and Defenses](#35-classic-attacks-and-defenses)
- [36. Virtualization](#36-virtualization)
- [37. Containers](#37-containers)
- [Roadmap for Parts 5–6](#roadmap-for-parts-56)

---

## 31. Protection

### 31.1 Protection vs. Security — the distinction that frames everything

These two words are used interchangeably in casual speech, and conflating them is one of the most common things an interviewer will catch. The textbook distinction (Silberschatz, *Operating System Concepts*, Ch. 17–18; Tanenbaum, *Modern Operating Systems*, Ch. 9) is precise and worth internalizing:

- **Protection** is an *internal* problem. It concerns the mechanisms that control the access of **processes and users to the resources defined by the computer system** — memory, CPU, files, devices. Protection is about *enforcing* a policy that has already been decided. It assumes the principals are identified; the question is only "is this access allowed?" The threat model is largely *accidental*: a buggy process that strays out of its memory, a program that tries to use a file handle it shouldn't.
- **Security** is an *external*, adversarial problem. It concerns defending the system against **malicious, intelligent threats** — including threats that operate *outside* the computer's formal model entirely: a person who guesses a password, an attacker who tricks a user via social engineering, someone who steals the disk. Security asks "can a determined adversary subvert the policy or its enforcement?"

A clean way to hold the two apart: **protection mechanisms enforce the rules; security worries about whether the rules (and their enforcement) can be defeated by someone who is *trying*.** Protection is necessary for security but nowhere near sufficient — you can have perfect protection mechanisms and still be insecure because the password was "1234" or because a microarchitectural side channel (Spectre, Meltdown) leaks data the protection model believed was isolated.

> **One-line interview answer:** *Protection is internal — controlling which processes/users may touch which resources, enforcing an already-decided policy, defending mostly against accident. Security is external and adversarial — defending the whole system, including its human and physical surroundings, against intelligent attackers.*

| Dimension | Protection | Security |
|---|---|---|
| **Scope** | Internal to the OS/computer | Whole system + environment (humans, network, physical) |
| **Adversary model** | Mostly accidental misuse, buggy programs | Intelligent, malicious, adaptive |
| **Core question** | "Is this access permitted by policy?" | "Can the policy or its enforcement be subverted?" |
| **Typical mechanisms** | Dual-mode, memory protection bits, access matrix, file permissions | Authentication, encryption, auditing, intrusion detection, threat modeling |
| **Example failure** | Process reads memory it shouldn't → segfault prevents it | Attacker guesses credentials, exploits a buffer overflow, social-engineers an admin |
| **Relationship** | Provides the *mechanism* | Decides and defends the *policy*, including against attacks on the mechanism |

### 31.2 Why protection exists — first principles

Go back to the founding tension of an operating system: it **multiplexes one set of physical resources among many principals that do not trust each other** (recall the resource-manager view from Part 1, §1). The moment two programs share a CPU, a memory, and a disk, you need an answer to: *what stops program A from reading program B's secrets, corrupting B's memory, monopolizing the CPU, or deleting B's files?*

Without protection, a single buggy or malicious program could take down everything — which is exactly the world of early single-program batch systems and of MS-DOS, where any program could write to any memory address or any I/O port. Protection is the OS's answer to **fault isolation** and **controlled sharing** simultaneously: contain the blast radius of a bug, while still allowing deliberate, policy-governed sharing.

The deepest principle underlying all of it, stated once and reused everywhere:

> **Mechanism vs. policy separation.** The protection *mechanism* (e.g., "the page table can mark a page read-only") should be independent of the protection *policy* (e.g., "this particular page should be read-only for this process"). A good mechanism enforces *any* policy you hand it; the policy can then change without rebuilding the mechanism. This is one of the oldest and most durable ideas in OS design, articulated in the Hydra system (Wulf et al., 1974) and repeated in every OS textbook since.

This separation is *why* the access matrix (next section) is described as a mechanism that is policy-neutral: the matrix can express any assignment of rights; deciding what the entries *should be* is policy.

### 31.3 The Principle of Least Privilege — the single most important idea in this entire unit

If you remember one sentence from Parts 4's protection material, make it this one, from Saltzer and Schroeder's foundational 1975 paper:

> *"Every program and every privileged user of the system should operate using the least amount of privilege necessary to complete the job."*
> — Jerome Saltzer & Michael Schroeder, *"The Protection of Information in Computer Systems,"* Proceedings of the IEEE, 1975

The intuition is the blast-radius argument again, sharpened: if a component has only the privileges it strictly needs, then *when* it is compromised (assume it will be), the damage is bounded by those privileges. A web server that needs to bind to port 80 needs that *one* privilege — it does **not** need to run as root for its entire lifetime, which is why well-designed servers bind the port as root and then immediately **drop privileges** to an unprivileged user. The setuid mechanism, container capability dropping, seccomp filters, and the entire microkernel philosophy (Part 1, §4) are all expressions of least privilege.

Saltzer & Schroeder gave eight design principles in that paper; they are *still* the canonical checklist forty years later, and naming a few of them in an interview signals real depth:

1. **Economy of mechanism** — keep the design small and simple enough to be verified. (Complexity is the enemy of security.)
2. **Fail-safe defaults** — base decisions on *permission*, not exclusion: the default is *no access*, and you explicitly grant. (A firewall that denies by default and allows specific traffic, vs. one that allows by default.)
3. **Complete mediation** — every access to every object must be checked. No caching of "they were allowed last time" that could be stale. (This is exactly why the MMU checks *every* memory access — Part 2.)
4. **Open design** — security must not depend on the secrecy of the *mechanism* (Kerckhoffs's principle), only of the *keys*. "No security through obscurity."
5. **Separation of privilege** — require more than one condition/key to grant access (two-person rule, multi-factor auth).
6. **Least privilege** — as above.
7. **Least common mechanism** — minimize mechanisms shared by multiple users, because shared mechanisms are channels for unintended interaction (this principle is, remarkably, exactly what side-channel attacks like Spectre exploit: a *shared* cache is a least-common-mechanism violation).
8. **Psychological acceptability** — if security is too painful, users route around it. The human is part of the system. (Password-rotation policies that drove people to write passwords on sticky notes were an acceptability failure.)

### 31.4 The domain of protection

The formal model: a process executes within a **protection domain**, which defines the set of objects it may access and the operations it may perform on each. Formally, a domain is a collection of **access rights**, each an ordered pair:

```
< object-name , rights-set >
```

For example, a domain might contain `<file F, {read, write}>` and `<printer P, {print}>`. A process running in that domain can read and write F and print to P, and nothing else.

Domains can be associated with:

- **Users** — switching user = switching domain (Unix: your UID determines your domain).
- **Processes** — switching process = switching domain (one process cannot touch another's address space).
- **Procedures** — switching procedure = switching domain (the most fine-grained; local variables of a procedure form a domain accessible only within it).

In Unix, the domain is tied to the **(user-id, group-id)** of the process. A **domain switch** happens via the **setuid/setgid** mechanism: when you run `passwd`, a program owned by root with the setuid bit set, your process temporarily switches into root's domain so it can edit `/etc/shadow` — then (in well-written code) drops back. This is precisely a controlled, policy-governed domain switch, and it is also, historically, a fountain of security bugs (see §35).

```
   Domain D1                 Domain D2                Domain D3
 +-----------+            +-----------+            +-----------+
 | F1: {r,w} |            | F1: {r}   |            | F2: {r,w} |
 | F2: {r}   |            | P1:{print}|            | F3: {x}   |
 +-----------+            +-----------+            +-----------+
        \                      |                       /
         \                     |                      /
          process can switch domains only via controlled gates
          (e.g., setuid program, system call into kernel domain)
```

### 31.5 The hardware that makes protection possible

Protection is not magic software — it rests on a small number of hardware features we have already met across Parts 1–2. Worth consolidating here because interviewers love "what hardware support does protection require?":

- **Dual-mode operation (user/kernel bit)** — Part 1, §7. Privileged instructions (halt, set the page-table base register, mask interrupts, do raw I/O) trap if attempted in user mode. Without this single bit, *nothing* else holds.
- **Memory protection** — Part 2. Base/limit registers, or page-table permission bits (valid, read/write, user/supervisor, no-execute). Every access is checked by the MMU (complete mediation, in hardware).
- **CPU protection (the timer)** — Part 1. A countdown timer raises an interrupt so the kernel always regains control; without it a process could spin forever and monopolize the CPU. Only the kernel can reset the timer (it's a privileged operation).

These three together are the *mechanism* substrate; everything in this part — access matrices, capabilities, containers — is built on top of them.

### 31.6 Interview questions — Protection

##### Easy

> **Q1. What is the difference between protection and security?** · *Easy · ~2 min*
>
> **Answer.** Protection is the internal OS mechanism that controls which processes and users may access which resources, enforcing an already-decided policy and defending mainly against accidental misuse. Security is the broader, adversarial concern of defending the whole system — including its human and physical environment — against intelligent, malicious attackers. Protection provides mechanisms; security defends policies (and the mechanisms themselves) against deliberate subversion.

> **Q2. State the principle of least privilege in one sentence and give an example.** · *Easy · ~2 min*
>
> **Answer.** Every component should run with the minimum privileges needed to do its job, so that a compromise causes minimal damage. Example: a web server binds to port 80 as root, then drops to an unprivileged user for the rest of its life — if later exploited, the attacker inherits only the unprivileged account, not root.

##### Medium

> **Q3. Why is the separation of mechanism and policy considered good design in protection systems?** · *Medium · ~4 min*
>
> **Answer.** Because policies change far more often than mechanisms, and because a single general mechanism can enforce many policies. If the page table merely *provides* read-only marking (mechanism), the OS can decide *which* pages are read-only for *which* process (policy) and change that decision freely without touching the hardware or the page-table code. Coupling the two would mean every policy change requires re-engineering the enforcement, and would make the mechanism harder to verify. The access matrix is the canonical example: it is a policy-neutral mechanism that can express any assignment of rights. This mirrors the broader OS theme (Part 1) that the kernel should provide flexible mechanisms and push policy decisions outward.

##### Hard

> **Q4. What minimal hardware support is required for an OS to enforce memory and CPU protection, and what fails if each piece is missing?** · *Hard · ~6 min*
>
> **Answer.** Three pieces. (1) **A mode bit (dual-mode operation):** distinguishes user from kernel mode so that privileged instructions — setting the page-table base, masking interrupts, raw I/O, halting — trap when attempted in user mode. Without it, any program could execute privileged instructions and there is no protection of any kind; the entire edifice collapses. (2) **Memory-protection hardware (base/limit registers or an MMU with per-page permission bits):** the MMU checks *every* memory reference against the current process's translation and permissions, faulting on out-of-bounds or permission violations (complete mediation in hardware). Without it, any process can read or corrupt any other's memory and the kernel's. (3) **A hardware timer:** generates a periodic interrupt so the kernel reliably regains the CPU, enabling preemptive scheduling and preventing a runaway process from monopolizing the machine. Without it, a process that never yields (an infinite loop with interrupts disabled, or a cooperative-scheduling holdout) freezes the system. Note the recurring theme: each mechanism works because the *privileged* operation that would disable it (changing the mode bit, reprogramming the MMU, resetting the timer) is itself only available in kernel mode — the protections are self-reinforcing.

> **Further reading — Protection.** Saltzer & Schroeder, *"The Protection of Information in Computer Systems"* (Proc. IEEE, 1975) — the foundational paper, still essential. Silberschatz et al., *Operating System Concepts*, Ch. 17 (Protection). Wulf et al., *"HYDRA: The Kernel of a Multiprocessor Operating System"* (CACM, 1974) for mechanism/policy separation. MIT 6.566 / MIT 6.858 (Computer Systems Security) lecture notes (OCW).

---

## 32. Access Control Models — Access Matrix, ACLs, Capabilities

### 32.1 The access matrix — the unifying abstraction

Butler Lampson's 1971 paper *"Protection"* gave the field its master diagram. Model the entire protection state of a system as a matrix:

- **Rows** = **domains** (subjects — users, processes, roles).
- **Columns** = **objects** (files, devices, even *other domains*).
- **Entry `A[i, j]`** = the set of **rights** that domain *i* holds over object *j* (e.g., `{read, write, execute}`).

```
                 OBJECTS  ------------------------------------------>
              | File F1   | File F2   | Printer P | Domain D2     |
        ------+-----------+-----------+-----------+---------------+
  D     D1    | read      | read,write|           | switch        |
  O     ------+-----------+-----------+-----------+---------------+
  M     D2    | read,write|           | print     |               |
  A     ------+-----------+-----------+-----------+---------------+
  I     D3    | execute   | read      | print     | switch        |
  N     ------+-----------+-----------+-----------+---------------+
   |
   v
```

The matrix is a **mechanism, not a policy** (recall §31.2): it can represent *any* assignment of rights; what the entries *should be* is policy. Two refinements make it a complete model of how protection *evolves*, not just its static state:

- **Objects can be domains.** The `switch` right in column "Domain D2" means a process in D1 may switch into domain D2. This is how the matrix models the setuid domain-switch and the user→kernel transition.
- **Rights over the matrix itself.** Special rights — `copy` (a domain can copy one of its rights to another domain), `owner` (a domain can add/remove rights in an object's column), `control` (a domain can remove rights from another domain's row) — let the matrix describe *how it is allowed to change*. This is what makes it a model of dynamic protection, and it's why questions like "can right *r* ever leak to domain *X*?" become formal — the **safety problem**, which Harrison, Ruzzo, and Ullman proved in 1976 is **undecidable** in the general case (the HRU result). That undecidability is the deep reason real systems use *restricted* models rather than the full matrix.

### 32.2 The matrix is too big to store — so you slice it

A real system might have thousands of domains and millions of objects. Storing the full matrix is absurd — it is enormous and overwhelmingly **sparse** (most entries empty). Nobody stores it whole. Instead you slice it one of two ways, and *this single choice is one of the most important fork-in-the-road decisions in all of security*:

- **Slice by column → Access Control List (ACL).** For each *object*, store the list of (domain, rights) pairs that have access to it. The list "lives with the object."
- **Slice by row → Capability List.** For each *domain*, store the list of (object, rights) pairs it may access. The list "lives with the subject." Each entry is a **capability** — an unforgeable token that both *names* an object and *grants* rights to it.

```
ACL view (slice columns):                Capability view (slice rows):

 File F1's ACL:                           Domain D1's C-list:
   D1 -> {read}                             F1 -> {read}
   D2 -> {read,write}                       F2 -> {read,write}
   D3 -> {execute}                          D2 -> {switch}

 (the object knows who can touch it)      (the subject carries its keys)
```

The physical analogy that makes it stick: an **ACL is a guest list** at the door of a club — the bouncer (object) checks whether *you* are on the list. A **capability is a ticket** — you hold it, and possession itself is proof of the right; the door just checks the ticket is genuine, not who you are.

### 32.3 ACLs vs. capabilities — the trade-offs (a perennial interview question)

These dualize the matrix, so each is naturally good at exactly what the other is bad at:

| Question | ACL (per-object list) | Capability (per-subject list) |
|---|---|---|
| **"Who can access object X?"** | **Easy** — read X's ACL directly | **Hard** — must scan *every* domain's C-list |
| **"What can subject S access?"** | **Hard** — must scan *every* object's ACL | **Easy** — read S's C-list directly |
| **Per-access check cost** | Search the ACL for the subject (O(list length)) | Possession of the capability *is* the right — fast | 
| **Revoking one subject's right to one object** | **Easy** — delete that entry from the object's ACL | **Hard** — the capability is "out there"; you must find and invalidate it (often via indirection/generation counters) |
| **Revoking *all* access to an object** | Easy — clear the ACL | Hard (same diffusion problem) |
| **Delegation** (passing a right to another) | Harder — must edit the object's ACL | **Natural** — just hand over a copy of the capability |
| **Confused-deputy resistance** | Vulnerable (see §32.5) | Resistant — the right travels *with* the request |
| **Where it's used** | Unix file modes, POSIX ACLs, Windows DACLs | seL4, KeyKOS/EROS, CHERI hardware, Unix file descriptors(!), OAuth bearer tokens |

The **revocation asymmetry** is the heart of it: ACLs make revocation easy because there is one authoritative place (the object's list) to edit; capabilities make revocation hard because the right has been *distributed* and may have been copied. Capability systems solve this with indirection — capabilities point to an entry in a table the kernel controls, and the kernel can invalidate the entry (the "Redell amplification/revocation" technique) — but it is fundamentally bolted on, whereas in ACLs it is free.

> **A subtlety worth knowing:** the humble Unix **file descriptor is a capability.** When `open()` returns fd 3, that integer is an unforgeable token (you can't fabricate a valid kernel fd) that names an open file *and* carries the rights you opened it with. You can pass it to a child via `fork` (Part 1) or to an unrelated process over a Unix-domain socket (`SCM_RIGHTS`) — that is capability delegation. Yet Unix *file permissions* (the `rwx` bits) are an ACL. So Unix is a **hybrid**: ACLs govern the *open*, capabilities govern *subsequent use*. This is also why the classic check-then-use race (TOCTOU, §35) exists: the ACL is checked once at open, then the capability is used many times.

### 32.4 What real systems actually do

The full per-(user,object) ACL is itself often too big, so Unix **compresses** it to three classes — **owner / group / other**, each with **read / write / execute** — the nine `rwxrwxrwx` bits plus setuid/setgid/sticky. That is a coarse ACL chosen for compactness (it fits in the inode, Part 3, §26.4). When three classes aren't enough, **POSIX ACLs** (`setfacl`/`getfacl`) and Windows **DACLs** (discretionary ACLs, a full list of access-control entries per object, plus **SACLs** for auditing) provide the fine-grained list.

Three broad **policy models** sit on top of these mechanisms — know the acronyms:

| Model | Who sets the rules | Mechanism | Example |
|---|---|---|---|
| **DAC** — Discretionary Access Control | The object's *owner* decides (at their discretion) who gets access | ACLs / Unix mode bits | You `chmod` your own files |
| **MAC** — Mandatory Access Control | A *central policy* (set by the system/admin) overrides owner wishes; users cannot loosen it | Security labels + a fixed lattice | SELinux, military classification (Secret/Top-Secret), iOS sandbox |
| **RBAC** — Role-Based Access Control | Permissions attach to *roles*; users are assigned roles | Indirection: user→role→permission | "Billing-admin" role; AWS IAM; enterprise systems |

MAC exists because DAC has a fatal flaw for high-assurance settings: if you *own* a secret file, DAC lets *you* choose to share it — including with someone (or some Trojan-horse program running as you) who shouldn't have it. MAC removes that discretion. The two classic MAC lattice models:

- **Bell–LaPadula (1973) — confidentiality.** "No read up, no write down." A subject may not read data *above* its clearance (obviously), and may not *write* data *below* its level (to prevent leaking secrets downward). The mnemonic is **"read down, write up."** Designed for the military; the goal is to keep secrets from flowing to the uncleared.
- **Biba (1977) — integrity.** The *dual*: "No write up, no read down." A subject may not *write* data *above* its integrity level (so low-integrity inputs can't corrupt high-integrity data), and may not *read* data *below* its level. Mnemonic **"read up, write down."** Designed to protect *integrity* (e.g., system files) rather than *secrecy*.

| | Bell–LaPadula | Biba |
|---|---|---|
| **Protects** | Confidentiality (secrecy) | Integrity (trustworthiness) |
| **Read rule** | No read **up** (can't read above clearance) | No read **down** (can't read below your level) |
| **Write rule** | No write **down** (can't leak to lower) | No write **up** (can't corrupt higher) |
| **Mnemonic** | Read down, write up | Read up, write down |
| **Year / author** | 1973, Bell & LaPadula | 1977, Biba |

They are **exact mirror images** because confidentiality and integrity are dual concerns — one controls the *downward* flow of secrets, the other the *upward* flow of corruption. That duality is a beautiful interview point.

### 32.5 The confused deputy — why capabilities exist

The single most illuminating argument *for* capabilities is the **confused-deputy problem**, named by Norm Hardy in a 1988 note describing a real bug in a compiler on a 1970s system. The shape of it:

A **compiler** service runs with the privilege to write to a special **billing file** `BILL` (so it can log who compiled what). A user invokes it: `compile myprog.c -o OUTPUT`. The compiler, holding its own authority to write `BILL`, also writes the user's `OUTPUT`. Now a malicious user runs `compile myprog.c -o BILL`. The compiler — using *its own* authority, which includes write access to `BILL` — happily overwrites the billing file. The user never had permission to write `BILL`; the *compiler did*, and was *tricked* into wielding that authority on the user's behalf. The deputy (compiler) was *confused* about whose authority it was acting under.

This is endemic to **ambient-authority** systems — systems where a program's rights come from *who it is* (its ACL-granted identity), applied automatically to whatever object name it's handed. ACLs *cause* this: the check is "does the compiler have write on BILL?" (yes), not "did the *requester* supply authority for BILL?" (no). **Capabilities fix it structurally:** if the user had to *hand the compiler a capability* for the output file, they could only hand one they themselves possessed — they have no capability for `BILL`, so the attack is simply unrepresentable. The right travels *with the request*, so the deputy can't accidentally use authority the requester didn't supply. This is why capability advocates (and the object-capability/ocap community) argue capabilities are the more secure default, and why modern designs — seL4, Fuchsia's Zircon, WebAssembly's WASI, browser security models — lean capability-ward. (CSRF attacks on the web are confused-deputy attacks: your browser is the confused deputy wielding your cookies.)

### 32.6 Interview questions — Access Control

##### Easy

> **Q1. What are the two ways to decompose the access matrix, and where does each list "live"?** · *Easy · ~2 min*
>
> **Answer.** By column → **Access Control List (ACL)**: each *object* stores the list of subjects and their rights; the list lives with the object. By row → **Capability list**: each *subject* stores the list of objects it may access and the rights; the list lives with the subject (each entry an unforgeable capability). ACL = guest list at the door; capability = ticket you carry.

##### Medium

> **Q2. You need to answer two questions frequently: "who can access this file?" and "what can this user access?" Which representation suits each, and what is the cost of the other?** · *Medium · ~4 min*
>
> **Answer.** "Who can access this file?" is answered directly by the file's **ACL** — read one list. With capabilities you'd have to scan every subject's capability list looking for that object — O(number of subjects). "What can this user access?" is answered directly by the user's **capability list**. With ACLs you'd have to scan every object's ACL — O(number of objects). The matrix dualizes, so each representation is efficient for exactly the axis it's indexed on and expensive on the other. Real systems often keep ACLs (because per-object queries and per-object revocation are the common admin operations) and accept that "what can this user touch?" requires a scan or a separate index.

##### Hard

> **Q3. Explain the confused-deputy problem and why capabilities prevent it while ACLs do not.** · *Hard · ~7 min*
>
> **Answer.** A confused deputy is a privileged program tricked into misusing *its own* authority on behalf of a less-privileged caller. Classic example: a compiler authorized to write a billing file `BILL` also writes user output; a user invokes it with `-o BILL`, and the compiler, using its *own* write-authority over `BILL`, overwrites it — even though the user has no such right. The root cause is **ambient authority**: under ACLs, the access check asks "does the *deputy* (by identity) have this right?" — and it does — rather than "did the *requester* supply this authority?". The right is attached to the deputy's identity and applied automatically to any object name handed in. **Capabilities** eliminate this because authority must be *presented*, not ambient: the caller would have to hand the compiler a *capability* for the output file, and a user can only pass capabilities they themselves hold. They hold no capability for `BILL`, so the malicious request is unrepresentable — the deputy cannot exercise authority the requester didn't provide, because authority travels with the request. This generalizes: web CSRF is a confused-deputy attack (the browser wields your cookies on an attacker's request), and it's why modern secure designs — seL4, WASI, object-capability languages — prefer capabilities and avoid ambient authority. The trade-off, as always, is that capabilities make revocation and "who has access to X?" harder, which is why mainstream OSes still lean on ACLs and mitigate confused-deputy cases ad hoc.

> **Q4. Contrast Bell–LaPadula and Biba. Why are their rules mirror images?** · *Hard · ~5 min*
>
> **Answer.** Bell–LaPadula (1973) enforces **confidentiality**: *no read up* (you can't read above your clearance) and *no write down* (you can't write secrets to a lower level where uncleared subjects could read them) — "read down, write up." Biba (1977) enforces **integrity**: *no read down* (don't ingest lower-integrity, possibly-corrupt data) and *no write up* (don't pollute higher-integrity data) — "read up, write down." They are exact mirrors because confidentiality and integrity are dual: confidentiality must prevent high-sensitivity information from flowing *down* to the unauthorized, while integrity must prevent low-trust information from flowing *up* into the trusted. One controls downward flow of secrets; the other controls upward flow of contamination. A system needing both can't simply run both lattices naively (their write rules conflict in direction), which is why real high-assurance systems use more nuanced combined models — but the dual structure is the elegant core interviewers are listening for.

> **Further reading — Access Control.** Lampson, *"Protection"* (1971; reprinted ACM SIGOPS OSR, 1974). Harrison, Ruzzo & Ullman, *"Protection in Operating Systems"* (CACM, 1976) — the undecidability of safety. Hardy, *"The Confused Deputy"* (ACM SIGOPS OSR, 1988). Bell & LaPadula (MITRE, 1973); Biba (MITRE, 1977). Saltzer & Schroeder (1975). Miller et al., *"Capability Myths Demolished"* (2003) for the modern capability defense.

---

## 33. Security

### 33.1 The CIA triad — what "secure" even means

Before you can defend a system you must say *what property you are defending*. The canonical decomposition is the **CIA triad** — three orthogonal goals that, between them, cover most of what "security" means:

- **Confidentiality** — information is disclosed only to those authorized to see it. Violated by eavesdropping, theft of a disk, a memory-disclosure bug (Heartbleed), a side channel (Spectre).
- **Integrity** — information is modified only by those authorized, and only in authorized ways. Violated by tampering, unauthorized writes, a corrupted update, a man-in-the-middle altering data in transit.
- **Availability** — the system and its data are usable when needed by authorized users. Violated by denial-of-service (DoS/DDoS), ransomware, or simply deleting data.

These map almost one-to-one onto the threat taxonomy textbooks list. Silberschatz frames security violations as:

| Violation category | Triad property attacked | Example |
|---|---|---|
| **Breach of confidentiality** | Confidentiality | Stealing credit-card numbers, reading another user's files |
| **Breach of integrity** | Integrity | Modifying source code, altering a bank balance |
| **Breach of availability** | Availability | Defacing/destroying data, crashing a service |
| **Theft of service** | (a hybrid) | Installing a cryptominer on someone else's servers |
| **Denial of service (DoS)** | Availability | Flooding a server so legitimate users can't connect |

A useful sharpening: many real incidents trade off the three. Encryption protects confidentiality but, done wrong (lost key), can destroy availability. Aggressive integrity checking (refuse anything slightly malformed) can reduce availability. **Ransomware is interesting because it attacks confidentiality *and* availability simultaneously** — it encrypts your data (you lose availability) and threatens to publish it (you lose confidentiality) — which is exactly why it's so effective.

Some add a fourth and fifth: **Authenticity** (the data/principal is who it claims to be) and **Non-repudiation** (a party cannot later deny an action) — these matter enormously in distributed and financial systems and are usually achieved with cryptographic signatures.

### 33.2 Levels at which security must hold — the weakest-link principle

A system is secure only if it is secure at **every** level, because an attacker chooses the *weakest* one. Silberschatz enumerates four; the lesson is that they form a chain and the chain breaks at its weakest link:

1. **Physical** — if an attacker can walk off with the server or boot from a USB stick, no software protection matters. ("If an attacker has physical access, it's not your computer anymore.")
2. **Human** — social engineering, phishing, bribery, careless admins. Consistently the *most* exploited level, because humans are the least patchable component. Kevin Mitnick, the famous social engineer, titled his book *"The Art of Deception"* and argued the human is almost always the easiest way in.
3. **Operating system** — the OS must protect itself and isolate processes; a kernel bug (privilege escalation) defeats everything above it. This is the level Parts 1–4 are about.
4. **Network** — data in transit can be intercepted or altered; most modern attacks arrive over the network.

> **Interview-grade framing:** *Security is a chain, and the attacker tests every link. A flawless cryptographic protocol over the network is worthless if the OS has a privilege-escalation bug, which is worthless if an admin can be phished, which is worthless if someone can steal the drive. This is why "defense in depth" — overlapping, independent controls so that breaching one layer doesn't breach the system — is the governing strategy, and why threat modeling starts by asking "who is my adversary and what can they reach?" rather than "what cool defense can I build?"*

### 33.3 Program, system, and network threats — a working vocabulary

You should be able to name the major threat classes crisply:

- **Trojan horse** — code that does something useful (or appears to) while secretly doing harm; relies on the victim *running* it voluntarily. The confused-deputy and many supply-chain attacks are Trojans.
- **Trap door / backdoor** — a hidden entry point left (maliciously or "for debugging") in code. Ken Thompson's 1984 Turing Award lecture *"Reflections on Trusting Trust"* is the immortal demonstration: he showed a compiler could be hacked to insert a backdoor into `login` *and* into any recompiled compiler, so the backdoor persists even though it appears in *no* source code. The lesson — *"You can't trust code you did not totally create yourself"* — reframes the entire supply-chain-security field and is one of the most-cited talks in computing.
- **Logic bomb** — malicious code that triggers on a condition (a date, a missing employee's name in payroll).
- **Virus** — self-replicating code that attaches to a host program; spreads when the host runs.
- **Worm** — self-replicating *and* self-propagating across the network with no host needed. The **Morris Worm (1988)**, written by a Cornell grad student, was the first to gain mass attention — it exploited a buffer overflow in `fingerd` and a backdoor in `sendmail`, infected thousands of machines, and led to the first CERT and the first U.S. felony conviction under the Computer Fraud and Abuse Act. It's the historical bridge between §33 (threats) and §35 (buffer overflows).
- **Denial of service** — overwhelm a resource. Distributed (DDoS) when sourced from a botnet.
- **Side channel** — leak information through a *physical/implementation* artifact the formal model ignored: timing, power draw, cache state, electromagnetic emanation. **Spectre and Meltdown (2018)** are the landmark cases — they leak protected memory via the CPU's *speculative execution* leaving traces in the cache, defeating the OS's memory protection without violating any architectural rule. They are the purest modern illustration that *protection mechanisms can be perfect at the model level and still leak below it* (a least-common-mechanism violation, §31.3).

### 33.4 Interview questions — Security

##### Easy

> **Q1. What is the CIA triad?** · *Easy · ~2 min*
>
> **Answer.** The three core security goals: **Confidentiality** (only authorized parties can read data), **Integrity** (only authorized parties can modify data, and only in authorized ways), and **Availability** (data and services are accessible to authorized users when needed). Most security violations can be classified as attacks on one or more of these.

> **Q2. Difference between a virus and a worm?** · *Easy · ~2 min*
>
> **Answer.** A **virus** attaches itself to a host program and spreads only when that host is executed — it needs a carrier and usually some user action. A **worm** is self-contained and self-propagating: it spreads across the network on its own, exploiting vulnerabilities without needing a host program or user action. The 1988 Morris Worm is the classic example.

##### Medium

> **Q3. Why is the human level often considered the weakest link in security, and what does "defense in depth" do about it?** · *Medium · ~4 min*
>
> **Answer.** Humans can be deceived, bribed, rushed, or simply careless in ways that no software patch fixes — phishing and social engineering exploit trust and habit, not code. Since an attacker attacks the *weakest* link, the strongest cryptography and kernel are moot if an admin can be tricked into revealing credentials or running a Trojan. **Defense in depth** responds by layering independent controls so that breaching one does not breach the system: even if a user is phished, multi-factor authentication, least-privilege accounts, network segmentation, monitoring/auditing, and the OS's process isolation each impose another barrier. The goal is that no single failure — human or technical — is catastrophic, and that breaches are *detected* and *contained* even when prevention fails.

##### Hard

> **Q4. Spectre/Meltdown defeated OS memory protection without violating any architectural rule. Explain how that's possible and what it says about the limits of protection mechanisms.** · *Hard · ~7 min*
>
> **Answer.** The OS's memory protection is defined at the **architectural** level: the MMU forbids a user process from reading kernel or another process's memory, and any such instruction faults (Part 2). Meltdown and Spectre exploit the gap between the *architectural* model and the *microarchitectural* implementation. Modern CPUs execute instructions **speculatively** and **out of order** for performance: when a load's permission check is still pending, or when a branch's direction is being predicted, the CPU may execute *ahead* on a guessed path. If that speculative path reads forbidden memory and uses the value to index a memory access, the access *leaves a trace in the cache* — and although the CPU eventually discovers the violation and *discards the architectural results* (no register is updated, a fault is raised correctly), the **cache state change persists**. The attacker then times cache accesses to infer which line was touched, recovering the secret byte by byte. No architectural rule was broken — the permission check *did* fault — yet data leaked through a **side channel** (the cache). The lesson is profound: a protection mechanism can be *provably correct in its formal model and still leak below the model* through a shared physical resource. This is precisely Saltzer & Schroeder's **least-common-mechanism** principle (§31.3) coming back to bite us — the cache is a mechanism shared across the security boundary, and any shared mechanism is a potential channel. The mitigations (KPTI/page-table isolation, microcode fences, restricting speculation) all amount to *un-sharing* or *serializing* the mechanism, at real performance cost — a direct, expensive trade-off between speed and isolation. It also reframes what "secure" requires: correctness of the abstract model is necessary but not sufficient; you must also reason about the *implementation substrate* the model rests on.

> **Further reading — Security.** Thompson, *"Reflections on Trusting Trust"* (Turing Award lecture, CACM 1984). Spafford, *"The Internet Worm Program: An Analysis"* (1989) on the Morris Worm. Kocher et al., *"Spectre Attacks"* and Lipp et al., *"Meltdown"* (both 2018). Anderson, *Security Engineering* (3rd ed.) — the definitive modern text. Silberschatz, Ch. 16.

---

## 34. Authentication

### 34.1 The three factors — first principles

Authentication answers "**are you who you claim to be?**" (distinct from *authorization* — "are you *allowed* to do this?", which §32 covered). There are exactly three fundamental *factors*, and every real scheme is a combination:

1. **Something you know** — a password, PIN, passphrase, answer to a "security question."
2. **Something you have** — a physical token, smart card, phone running an authenticator app, hardware key (YubiKey).
3. **Something you are** — a biometric: fingerprint, face, iris, voice, gait.

**Multi-factor authentication (MFA)** combines factors from *different categories* — that's the crucial part. Two passwords are still single-factor (both "something you know"); a password + a phone code is genuinely two-factor, because compromising both requires two unrelated attacks (knowing the secret *and* possessing the device). This is **separation of privilege** (Saltzer & Schroeder, §31.3) made concrete: requiring more than one independent condition.

Each factor has a characteristic failure mode worth naming: knowledge can be *guessed, phished, or reused* across sites; possession can be *stolen or cloned*; biometrics can be *spoofed* and, fatally, **cannot be revoked** — you can change a leaked password but not a leaked fingerprint, which is why biometrics are best used as a *convenience factor* gating a revocable secret, not as the sole secret.

### 34.2 How to store passwords — the canonical "what's wrong with this code?" interview topic

This is one of the most reliable practical security questions, and the answer is a layered story where each layer fixes the previous one's flaw.

**Layer 0 — store plaintext. WRONG.** If the database leaks (and databases leak), every password is exposed instantly — and because people reuse passwords, you've compromised their *other* accounts too. *Never store the password itself.*

**Layer 1 — store a hash, `H(password)`.** Store the output of a one-way function; at login, hash the supplied password and compare. A leak now reveals only hashes, and hashes can't be trivially inverted. **But two problems remain:**

- **Identical passwords produce identical hashes.** If two users both have hash `5f4dcc…`, you know they share a password — and an attacker who cracks one cracks both.
- **Rainbow tables.** An attacker can *precompute* `H(x)` for billions of common passwords once, store the table, and then crack *any* leaked hash by lookup. The expensive work is done ahead of time and amortized across all victims.

**Layer 2 — add a per-user random salt: store `(salt, H(salt ‖ password))`.** The salt is a random value, unique per user, stored *alongside* the hash (it need not be secret). Now:

- Identical passwords hash *differently* (different salts), so equal-hash inference dies.
- **Rainbow tables are defeated.** A precomputed table is built for a *specific* input; with a unique salt per user, the attacker would need a *separate* table per salt — i.e., per user — which destroys the precomputation advantage entirely. They're forced back to attacking each hash individually.

> **Worked intuition for why salt matters so much.** Suppose an attacker precomputes hashes for the 10 billion (≈2³³) most likely passwords — a one-time cost. Against *unsalted* hashes, cracking N leaked accounts costs ≈ N table *lookups* (microseconds each): a 100-million-row breach falls in seconds. Add a unique 128-bit salt per user and that single table is useless — to keep the precomputation benefit the attacker would need 2¹²⁸ tables (one per possible salt), which is physically impossible. They must now recompute the 2³³ guesses *separately for each user's salt*. Salt converts a one-time cost amortized over all victims into a per-victim cost — that's the whole game.

**Layer 3 — make the hash deliberately *slow* (key-stretching).** Even salted, if `H` is fast (like raw SHA-256, billions/sec on a GPU), an attacker can still brute-force *one* user's password quickly. So use a hash *designed to be slow and resource-hungry*: **bcrypt** (1999, Provos & Mazières, with a tunable cost factor), **scrypt** (2009, deliberately *memory*-hard to resist GPU/ASIC parallelism), **PBKDF2** (many iterations), and the modern winner of the 2015 Password Hashing Competition, **Argon2** (memory-hard and tunable on time, memory, and parallelism). The tunable cost lets you *scale defense with Moore's law*: as hardware speeds up, raise the cost factor so a single guess still takes ~100 ms — tolerable for one honest login, ruinous across billions of guesses.

**Layer 4 (optional) — a secret "pepper."** A site-wide secret added to the hash input and stored *separately* from the database (e.g., in an HSM or app config, not the DB). If only the database leaks, the pepper is still missing, raising the bar further. Unlike salt, the pepper *is* secret and *not* per-user.

So the modern answer to "how do you store passwords?" is: **never plaintext; never a fast unsalted hash; use a unique per-user salt and a deliberately slow, memory-hard function (Argon2/bcrypt/scrypt) with a tuned cost factor; optionally add a secret pepper.**

### 34.3 Where Unix actually keeps this

Historically Unix stored hashes in **`/etc/passwd`** — but that file must be world-readable (many programs read it for username↔UID mapping), which meant *anyone* could grab everyone's password hashes and crack offline. The fix, universal since the 1980s–90s, was to split it: `/etc/passwd` keeps the world-readable account info (username, UID, GID, home, shell) with an `x` placeholder where the hash used to be, and the actual salted hashes move to **`/etc/shadow`**, readable *only by root*. This is least privilege applied to a file: expose the minimum, restrict the secret. The hash field in `/etc/shadow` encodes the algorithm, cost, salt, and hash together (e.g., `$6$` = SHA-512-crypt, `$y$` = yescrypt) so the system knows how to verify.

### 34.4 Challenge–response and public-key authentication — never send the secret

Sending even a hashed password over a network invites replay (capture it, resend it). **Challenge–response** fixes this: the server sends a random **nonce** (challenge); the client returns a function of `(nonce, secret)`; the server verifies. The secret never crosses the wire, and the nonce makes each exchange unique so a captured response can't be replayed. **Public-key authentication** (as in SSH keys) goes further: the client proves possession of a *private* key by signing a challenge, and the server checks with the *public* key — the secret (private key) *never leaves the client at all*. This is why SSH key-based login is both more convenient and more secure than passwords, and why it underpins essentially all modern machine-to-machine auth.

### 34.5 Interview questions — Authentication

##### Easy

> **Q1. What are the three authentication factors, and what makes authentication "multi-factor"?** · *Easy · ~2 min*
>
> **Answer.** Something you *know* (password/PIN), something you *have* (token/phone/hardware key), and something you *are* (biometric). It's multi-factor only when factors come from *different* categories — a password plus a phone code is two-factor; two passwords is still one-factor, since both are "something you know" and one attack (phishing/guessing) can capture both.

##### Medium

> **Q2. Why must passwords be salted, and what specific attack does salting defeat?** · *Medium · ~4 min*
>
> **Answer.** A salt is a unique random value per user, combined with the password before hashing and stored alongside the hash. It defeats two things. First, **rainbow-table (precomputation) attacks**: an attacker who precomputes hashes of common passwords can crack *unsalted* leaked hashes by table lookup, amortizing one expensive computation over all victims; a unique per-user salt means the attacker would need a separate precomputed table *per salt* (effectively per user), which destroys the precomputation advantage and forces a fresh brute-force against each account. Second, it hides the fact that **two users share a password** — without salt, identical passwords hash identically, leaking that relationship and letting one crack apply to many. Salting alone isn't enough, though: the hash must also be *slow* (bcrypt/scrypt/Argon2) so per-account brute force is still expensive.

##### Hard

> **Q3. Walk through the evolution from "store the password" to a modern password-storage scheme, naming the flaw each step fixes.** · *Hard · ~7 min*
>
> **Answer.** (1) **Plaintext** — a DB leak exposes every password directly, and because users reuse passwords, their other accounts too; fatal. Fix: don't store the password. (2) **Plain hash `H(pw)`** — one-way, so a leak reveals only hashes; but identical passwords yield identical hashes (leaks sharing, and one crack breaks many), and **rainbow tables** let an attacker precompute `H(common passwords)` once and crack any unsalted hash by lookup. Fix: add salt. (3) **Salted hash `H(salt‖pw)` with unique per-user salt** — identical passwords now hash differently, and precomputed tables become useless because each user effectively needs its own table; the attacker is forced into per-account brute force. But if `H` is *fast* (raw SHA-256: billions/sec on a GPU), brute-forcing one account is still cheap. Fix: slow it down. (4) **Slow, memory-hard KDF (bcrypt/scrypt/Argon2/PBKDF2) with a tunable cost** — each guess deliberately costs ~100 ms and lots of memory, so one honest login is fine but billions of guesses are infeasible; the cost factor is raised over time to track hardware improvements. (5) optionally a **secret pepper** stored separately from the DB, so a database-only leak still lacks an input needed to verify guesses. Modern best practice = unique salt + memory-hard slow hash (Argon2id) + tuned cost, never plaintext or a fast unsalted hash. The throughline is least privilege and raising attacker cost: every layer either limits what a leak reveals or makes each guess more expensive.

> **Further reading — Authentication.** Provos & Mazières, *"A Future-Adaptable Password Scheme"* (bcrypt; USENIX 1999). Percival, *"Stronger Key Derivation via Sequential Memory-Hard Functions"* (scrypt; 2009). Biryukov, Dinu & Khovratovich, *Argon2* (PHC winner, 2015). Morris & Thompson, *"Password Security: A Case History"* (CACM, 1979) — the paper that introduced salting, by the same Thompson of "Trusting Trust." OWASP Password Storage Cheat Sheet (current).

---

## 35. Classic Attacks and Defenses

This section is where protection theory meets the bare metal of Parts 1–2. The **stack buffer overflow** is the canonical OS-security attack — it has been the engine of countless real exploits since the 1980s, and understanding it requires everything you learned about the process address space, the stack, and the calling convention. The defenses, in turn, are a beautiful arms race.

### 35.1 The setup — process memory and the call stack

Recall the process address space (Part 1, §10): code (text), data, heap growing up, and the **stack growing down** from high addresses. Each function call pushes a **stack frame** containing the function's local variables, **saved registers**, the **saved frame/base pointer**, and — critically — the **return address**: the instruction to jump back to when the function returns. On x86, `call` pushes the return address; `ret` pops it into the instruction pointer.

The fatal combination is this: in C, **arrays (buffers) on the stack grow toward higher addresses, but the stack itself grows toward lower addresses — so a buffer overflow writes *upward, toward the saved return address.*** And C does *no bounds checking* on array writes (a deliberate "trust the programmer" design choice from the 1970s, when it bought speed and simplicity). Put those two facts together and you have the vulnerability.

```
   HIGH addresses
   +-------------------------+
   |  ... caller's frame ... |
   +-------------------------+
   |   function arguments    |
   +-------------------------+
   |   RETURN ADDRESS        |  <--- the prize: overwrite this and you
   +-------------------------+        control where the CPU jumps on ret
   |   saved base pointer    |
   +-------------------------+
   |   local var: int x      |
   +-------------------------+
   |   local var:            |
   |   char buf[8]           |  <--- gets() / strcpy() writes here...
   |   [0][1][2][3]...       |       ...and keeps writing UPWARD if input
   +-------------------------+       is longer than 8 bytes
   LOW addresses
        ^
        |  buffer fills this way (increasing address) ----> toward RETURN ADDRESS
```

### 35.2 The attack — "Smashing the Stack"

The technique was folklore in the 1980s (the Morris Worm used it in 1988, §33.3) but was canonized by **Aleph One's 1996 Phrack article *"Smashing the Stack for Fun and Profit"*** — one of the most influential security papers ever written, and required reading. The recipe:

1. Find a function that copies attacker-controlled input into a fixed-size stack buffer *without bounds checking* — the classic culprits are `gets()`, `strcpy()`, `sprintf()`, `scanf("%s")`.
2. Supply input *longer* than the buffer. The excess overwrites, in order, other locals, the saved base pointer, and finally the **return address**.
3. Craft the input so the overwritten return address points back **into the buffer itself**, where the attacker has also placed **shellcode** — a small chunk of machine code that, e.g., executes `/bin/sh`.
4. When the function executes `ret`, instead of returning to the caller it jumps to the attacker's shellcode. If the vulnerable program was **setuid root** (§31.4), the attacker now has a *root shell* — full privilege escalation.

```
   Normal input "ABCD":              Malicious input (overflow):
   +----------------+                +----------------+
   | ret -> caller  |                | ret -> &buf    | <-- now points into buf!
   +----------------+                +----------------+
   | saved bp       |                | AAAA (junk)    |
   +----------------+                +----------------+
   | buf: A B C D \0|                | buf: <shellcode: exec /bin/sh> |
   +----------------+                +----------------+
   ret -> back to caller, normal     ret -> jumps to shellcode -> root shell
```

The deep lesson: in the von Neumann architecture, **code and data share the same memory** (Part 1). A buffer is "data," but if the CPU can be tricked into setting its instruction pointer there, that data *becomes code*. Every defense below is, at bottom, an attempt to re-impose a boundary between code and data that the hardware doesn't natively enforce.

### 35.3 The defenses — an arms race in four moves

**Move 1 — Stack canaries (StackGuard, Cowan et al., 1998).** Place a known random value (the "canary," after the canary in a coal mine) on the stack *between* the local buffers and the saved return address. Before `ret`, the function checks the canary is intact. A linear buffer overflow that reaches the return address *must* overwrite the canary first, so the corrupted canary is detected and the program aborts (`*** stack smashing detected ***`) before the poisoned return executes. **Cost:** a few instructions per function; **bypass:** overflows that *don't* go through the canary (e.g., overwriting a function pointer directly, or an exact-targeted write), and leaking the canary value first.

**Move 2 — Non-executable stack / NX / DEP / W^X.** Mark the stack (and heap) pages **no-execute** using the page-table NX bit (Part 2 — the per-page permission bits the MMU enforces). Now even if the attacker redirects execution into the buffer, the CPU faults when trying to *execute* data there. The principle is **W^X — "write xor execute"**: a page may be writable *or* executable, never both. This directly re-imposes the code/data boundary. **Cost:** near zero (hardware bit). **Bypass:** don't inject code at all — reuse code already present (next move).

**Move 3 — the attacker's counter: return-to-libc and Return-Oriented Programming (ROP).** If you can't execute *injected* code, execute code that's *already there and already executable*. **Return-to-libc** overwrites the return address to point at an existing library function (e.g., `system("/bin/sh")`). **ROP** (Shacham, 2007) generalizes this brilliantly: find short instruction sequences ending in `ret` ("gadgets") scattered throughout existing executable code, and chain them by laying a series of addresses on the stack — each `ret` jumps to the next gadget. With enough gadgets you achieve **Turing-complete computation using only pre-existing code**, completely sidestepping NX. ROP is why "just make the stack non-executable" was not the end of the story.

**Move 4 — Address Space Layout Randomization (ASLR).** Randomize the *base addresses* of the stack, heap, libraries, and (with PIE) the executable itself at each run. ROP and return-to-libc both require the attacker to *know* the addresses of gadgets/functions; ASLR makes those addresses unpredictable, so the attacker must first *leak* an address (via a separate info-disclosure bug) before they can build a reliable exploit. **Cost:** small; **bypass:** information-disclosure vulnerabilities that leak a pointer (defeating randomization), and brute force on 32-bit systems where entropy is low. Modern defense therefore *combines* canaries + NX + ASLR + **Control-Flow Integrity (CFI)** (verify that indirect jumps/returns go only to legitimate targets) + shadow stacks (hardware-backed, e.g., Intel CET) — defense in depth (§33.2) applied to a single bug class.

The whole arms race in one table:

| Move | Defense / Attack | Core idea | Defeated by |
|---|---|---|---|
| Attack | Stack smashing (Aleph One, 1996) | Overflow buffer → overwrite return addr → run injected shellcode | Canaries, NX |
| Defense 1 | Stack canary (1998) | Random value before return addr; check before `ret` | Pointer overwrite, canary leak |
| Defense 2 | NX / DEP / W^X | Stack/heap pages non-executable | Code reuse (ret2libc, ROP) |
| Attack 2 | ret2libc / ROP (2007) | Chain existing executable "gadgets"; inject no code | ASLR, CFI |
| Defense 3 | ASLR | Randomize memory layout so gadget addresses unknown | Info-leak bugs, low entropy (32-bit) |
| Defense 4 | CFI / shadow stacks (CET) | Restrict indirect control flow to valid targets | Sophisticated data-only / advanced attacks |

And the *real* fix, increasingly adopted: **use a memory-safe language** (Rust, Go, Java, etc.) that bounds-checks or otherwise makes the original overflow impossible. Microsoft and Google have both reported that **~70% of their serious security vulnerabilities are memory-safety bugs** — overflows, use-after-free, and the like — which is the empirical case behind the industry-wide push toward Rust for new systems code. The arms race above is what you do when you *can't* rewrite the C; memory safety is how you stop playing the game.

### 35.4 TOCTOU — the other classic OS attack

A different and equally classic OS-level bug: **Time-Of-Check to Time-Of-Use (TOCTOU)**, a race condition (Part 1, §13) in privileged programs. A setuid-root program wants to be careful, so it *checks* whether the *real* (unprivileged) user is allowed to access a file:

```c
if (access("/tmp/userfile", W_OK) == 0) {  // CHECK: is the real user allowed?
    fd = open("/tmp/userfile", O_WRONLY);  // USE: open it (as root)
    write(fd, data, len);
}
```

Between the `access()` **check** and the `open()` **use**, there is a window. If the attacker, in that window, replaces `/tmp/userfile` with a **symlink to `/etc/passwd`**, then the check passed (on the innocent file) but the use operates on `/etc/passwd` *with root's authority*. The deputy was confused (§32.5) via a *race*. The fix is to **eliminate the check-then-use gap** — operate on a file descriptor (a capability! §32.3) obtained once with the right privileges (`open` then `fstat`/`fchmod` on the *same fd*, or drop privileges before opening, or use `openat` with `O_NOFOLLOW`), so there is no name to swap out between check and use. TOCTOU is the practical reason "use a capability, not a re-resolved name" is good security advice.

### 35.5 Interview questions — Classic Attacks

##### Easy

> **Q1. What is a buffer overflow, and which property of C makes it possible?** · *Easy · ~3 min*
>
> **Answer.** A buffer overflow happens when a program writes more data into a fixed-size buffer than it can hold, so the excess overwrites adjacent memory. C makes it possible because it performs **no automatic bounds checking** on array/buffer writes (a deliberate speed/simplicity choice), and unsafe functions like `gets`, `strcpy`, and `sprintf` copy input without limit. On the stack, because buffers fill toward higher addresses while the stack grows toward lower ones, the overflow can reach the saved **return address** and let an attacker redirect execution.

##### Medium

> **Q2. Explain why a non-executable stack (NX/DEP) stops classic stack smashing but not return-oriented programming.** · *Medium · ~5 min*
>
> **Answer.** Classic stack smashing injects **shellcode** *into the buffer* and overwrites the return address to jump to it. NX marks stack/heap pages non-executable (using the MMU's per-page NX bit), so when the CPU tries to *execute* the injected bytes it faults — the injected code never runs. This enforces W^X: a page is writable or executable, not both. **ROP** sidesteps this entirely by **not injecting any code**: it reuses instruction sequences ("gadgets") that already exist in the program's *executable* pages (libraries, the binary), each ending in `ret`. The attacker overwrites the stack with a chain of gadget addresses; each `ret` pops the next address and jumps to the next gadget, stitching together arbitrary behavior from pre-existing, already-executable code. Since nothing is executed from a writable page, NX is never triggered. Defeating ROP needs a *different* defense — ASLR (hide gadget addresses) and CFI/shadow stacks (forbid jumping into the middle of code or returning to illegitimate targets).

##### Hard

> **Q3. Describe the full defense-in-depth stack against memory-corruption exploits, the bypass each defense provoked, and why the industry now favors memory-safe languages.** · *Hard · ~8 min*
>
> **Answer.** It's an arms race. (1) **Stack canaries**: a random guard value placed between locals and the return address, checked before `ret`; a linear overflow must clobber it first, so corruption is detected and the program aborts. Bypassed by overwriting a function pointer directly (not crossing the canary) or by *leaking* the canary first. (2) **NX/DEP (W^X)**: mark stack/heap non-executable via the page-table NX bit, so injected shellcode can't run. Bypassed by **code reuse** — return-to-libc and **ROP**, which chain existing executable gadgets and inject no code. (3) **ASLR**: randomize the base addresses of stack, heap, libraries, and the PIE executable, so the attacker can't predict gadget/function addresses needed for ROP/ret2libc. Bypassed by **information-disclosure bugs** that leak a runtime pointer (de-randomizing the layout), and by brute force where entropy is low (32-bit). (4) **CFI and shadow stacks** (e.g., Intel CET): constrain indirect calls/jumps to valid targets and keep a protected copy of return addresses, blocking the control-flow hijack ROP depends on; bypassed only by more advanced data-only or target-confusion attacks. Each layer raises attacker cost but none is complete, so real systems stack *all* of them — defense in depth for a single bug class. The deeper point: all of these are mitigations for a root cause they can't remove — C/C++ permit out-of-bounds and use-after-free access at all. Microsoft and Google independently report that ~70% of their critical vulnerabilities are memory-safety bugs, so the durable fix is to write new systems code in **memory-safe languages** (notably Rust) that make the original corruption *impossible* (bounds checks, ownership, no dangling pointers) rather than merely *hard to exploit*. Mitigations are what you deploy when you can't rewrite the code; memory safety is how you stop needing them.

> **Q4. What is a TOCTOU vulnerability, why are setuid programs especially prone to it, and how do file descriptors fix it?** · *Hard · ~6 min*
>
> **Answer.** TOCTOU (Time-Of-Check to Time-Of-Use) is a race condition where a program checks a condition about a resource and then acts on it, and an attacker changes the resource in the gap between check and use. Setuid-root programs are especially exposed because they run with elevated privilege but often want to act *on behalf of* a less-privileged real user, so they check the *real* user's permission (e.g., `access()` on a path) and then operate (e.g., `open()`), running the operation as root. If between the check and the use the attacker swaps the path — typically by replacing a file with a **symlink** to a sensitive target like `/etc/passwd` — the check validated the innocent file but the privileged use hits the sensitive one, a privilege escalation. The root cause is that the program re-resolves a **name** twice, and names can be repointed. The fix is to operate on a **file descriptor** — a capability (§32.3) — obtained once: open the file a single time and then do all checks and operations on that *same fd* (`fstat`, `fchmod`, `write`), since the fd refers to the underlying file object regardless of later path changes; or drop privileges to the real user *before* opening so the kernel's own permission check (not a separate `access()`) governs; or use `openat`/`O_NOFOLLOW` to refuse symlink trickery. The unifying principle: don't check a name and then use the name — bind to the object once (capability) and use that, eliminating the window.

> **Further reading — Classic Attacks.** Aleph One, *"Smashing the Stack for Fun and Profit"* (Phrack 49, 1996). Cowan et al., *"StackGuard"* (USENIX Security, 1998). Shacham, *"The Geometry of Innocent Flesh on the Bone: Return-into-libc without Function Calls"* (CCS, 2007) — the ROP paper. PaX Team on ASLR. Bittau et al., *"Hacking Blind"* (BROP; Oakland 2014). Microsoft Security Response Center, *"A proactive approach to more secure code"* (2019) and Google's Project Zero on the 70% memory-safety figure.

---

## 36. Virtualization

### 36.1 What it is and why it exists — first principles

**Virtualization** is the act of presenting a software-created abstraction that behaves like real hardware, so that an entire **guest operating system** can run, unmodified and unaware, on top of it — believing it owns the machine while in fact it shares the physical hardware with other guests. The software that creates this illusion is the **hypervisor** or **Virtual Machine Monitor (VMM)**.

Notice the recursion: an OS already virtualizes the machine for its *processes* (Parts 1–2 — each process thinks it has its own CPU and its own flat memory). A hypervisor does the same trick one level up: it virtualizes the machine for entire *operating systems*. The process sees a virtual CPU and virtual address space; the guest OS sees a virtual *machine* — virtual CPU(s), virtual memory, virtual disks, virtual NICs.

Why do this? The motivations are exactly the ones that built the cloud:

- **Consolidation / utilization.** A physical server sitting at 10% load is wasted money and power. Run ten VMs on it and you reach 80–90% utilization. This single economic fact — *turning capital hardware into a finely divisible, rentable resource* — is the foundation of Infrastructure-as-a-Service (AWS EC2, Azure, GCP).
- **Isolation.** Each VM is a strong fault and security boundary (a guest crash or compromise is contained to that VM, far stronger isolation than between processes — see §36.6). Multiple distrusting tenants can share one machine.
- **Encapsulation & mobility.** A VM is *just files* (a memory image + virtual disk). You can snapshot it, clone it, and **live-migrate** a running VM to another physical host with milliseconds of downtime — impossible with a bare-metal OS.
- **Hardware independence & legacy support.** Run an old OS that needs old "hardware" on modern machines; run Windows and Linux side by side; test across OSes on one laptop.

### 36.2 The history — virtualization is older than you think

This is not a 2000s invention. **IBM built it in the 1960s.** The CP-40 and then **CP/CMS**, and the famous **VM/370 (1972)**, ran multiple single-user CMS operating systems on one System/370 mainframe, each in its own complete virtual machine. Mainframe virtualization has run continuously, in production, for over fifty years — when the x86 world "discovered" virtualization around 2000, IBM engineers had been doing it since before Unix existed. The theory was nailed down in the same era by **Gerald Popek and Robert Goldberg's 1974 paper**, which remains the formal foundation (§36.3).

The x86 revival came because commodity servers were cheap and underutilized, but x86 was *not designed to be virtualizable* (§36.4). **VMware** cracked that in 1999 with binary translation; **Xen** brought paravirtualization in 2003; **Intel (VT-x, 2005)** and **AMD (AMD-V)** then added hardware support that made it clean again — closing the loop back to the mainframe model, now in silicon everyone could buy.

### 36.3 The Popek–Goldberg theorem — the formal heart

Popek and Goldberg asked: *under what conditions can you build an efficient VMM for an architecture?* They first defined three properties a VMM must provide:

1. **Equivalence (fidelity)** — a program running under the VMM behaves *essentially identically* to running on bare hardware (modulo timing and resource availability).
2. **Resource control (safety)** — the VMM has *complete control* of the physical resources; the guest can never escape its allocation or affect the VMM/other guests.
3. **Efficiency (performance)** — *the vast majority* of guest instructions execute *directly* on the real CPU with no VMM intervention. (This is what rules out pure emulation/interpretation, which satisfies 1 and 2 but is hopelessly slow.)

The mechanism that delivers all three is **trap-and-emulate**: run the guest directly on the CPU but in *user mode* (de-privileged). Innocent instructions run at native speed. When the guest tries to execute a **privileged** instruction (it thinks it's the kernel, but it's actually in user mode), the CPU **traps** to the VMM; the VMM then **emulates** that instruction against the guest's *virtual* state and resumes the guest. The guest never knows it was intercepted.

To classify when this works, they defined two instruction sets:

- **Privileged instructions** — trap if executed in user mode (e.g., load page-table base, halt, disable interrupts). These are exactly the ones dual-mode operation (Part 1, §7) protects.
- **Sensitive instructions** — those that either (a) **change** the configuration of resources (control-sensitive: e.g., modify interrupt tables, switch modes) or (b) **behave differently depending on** the configuration (behavior-sensitive: e.g., read the current privilege level and act on it). These are the instructions a VMM *must* intercept to maintain the illusion.

**The Popek–Goldberg theorem (1974):**

> *A VMM satisfying all three properties (via trap-and-emulate) can be constructed for an architecture **if the set of sensitive instructions is a subset of the set of privileged instructions.***

The intuition is exact and beautiful: **every instruction the VMM needs to intercept (sensitive) must be one that the hardware will automatically trap on in user mode (privileged).** If a sensitive instruction is *not* privileged, then when the guest executes it in user mode, the CPU **does not trap** — it just runs, silently doing the wrong thing against real (not virtual) state — and the VMM never gets a chance to emulate it. The illusion breaks, undetectably. Such instructions are called **"sensitive but unprivileged,"** and they are precisely the obstacle to classic virtualization.

### 36.4 Why x86 was a nightmare — the 17 instructions

x86 (the IA-32 architecture) **violated the Popek–Goldberg condition.** In a careful 2000 analysis, **John Scott Robin and Cynthia Irvine** identified **17 sensitive instructions that were *not* privileged** on x86 — they executed without trapping in user mode but behaved differently or revealed privileged state. The textbook example is **`POPF`** (pop flags): it can modify the interrupt-enable flag (IF), a sensitive operation — but when executed in user mode, instead of trapping, x86 *silently ignores* the attempt to change IF. A VMM relying on trap-and-emulate would never see it, and the guest's interrupt state would silently diverge from what it asked for. Others let a guest *read* the real current privilege level (CPL) via `SGDT`/`SIDT`/`SLDT`/`SMSW`/`PUSHF`, so a guest could *notice* it wasn't running at ring 0 and break the equivalence illusion.

So classic trap-and-emulate was **impossible** on x86 as it stood. Three families of solutions emerged:

**(A) Full virtualization via binary translation (VMware, 1998–99).** The breakthrough that made x86 virtualization commercially real, by Mendel Rosenblum's group (the founders of VMware). Instead of running guest *kernel* code directly and hoping it traps, the VMM **scans and rewrites the guest kernel's instruction stream on the fly**, translating each block of code into a safe equivalent: dangerous sensitive-but-unprivileged instructions are replaced with calls into the VMM that emulate them correctly. User-mode guest code still runs directly (it's already harmless), so the cost is confined to kernel code. Pros: runs **unmodified** guest OSes. Cons: complex, and translation has overhead (mitigated by caching translated blocks). Adams and Agesen's 2006 ASPLOS paper *"A Comparison of Software and Hardware Techniques for x86 Virtualization"* is the definitive deep-dive — and famously showed that *early* hardware support was sometimes *slower* than mature binary translation.

**(B) Paravirtualization (Xen, 2003).** A different bargain: **modify the guest OS** so it *cooperates* with the hypervisor. Instead of executing sensitive instructions and needing them intercepted, the guest is patched to call the hypervisor directly via **hypercalls** (the VM equivalent of a system call — guest→hypervisor instead of process→kernel). The guest *knows* it's virtualized and asks the hypervisor politely to do privileged things. Pros: much lower overhead (no trapping or translation guesswork), elegant. Cons: you must **change the guest OS** — fine for open-source Linux/BSD, impossible for closed-source Windows of the era. The term and the production design come from **Barham et al., *"Xen and the Art of Virtualization"* (SOSP 2003)**, one of the most-cited systems papers of the 2000s. (The title is a pun on *Zen and the Art of Motorcycle Maintenance*.)

**(C) Hardware-assisted virtualization (Intel VT-x 2005, AMD-V/SVM).** The clean, durable fix: change the *hardware* so trap-and-emulate works again. The CPUs added a new **dimension of privilege** orthogonal to rings: **root mode** (for the hypervisor) and **non-root mode** (for guests), each with its own full ring 0–3. The guest OS runs in non-root *ring 0* — it really *is* ring 0 from its own perspective, so it doesn't get confused — while the hypervisor sits in root mode beneath it. Sensitive operations in non-root mode cause a **VM-exit** (a hardware trap into the hypervisor), and the hypervisor resumes the guest with **VM-entry**. All the guest/host state is saved/restored through a hardware structure, the **VMCS** (VM Control Structure) on Intel / **VMCB** on AMD, which also lets the hypervisor configure *exactly which* events cause exits. This effectively makes the previously-troublesome instructions trappable, restoring Popek–Goldberg compliance in silicon. Modern hypervisors (KVM, ESXi, Hyper-V, Xen-HVM) all build on this.

**The MMU problem and its hardware fix.** Virtualizing the CPU is only half the battle; you must also virtualize **memory translation**, because now there are *two* levels of address translation: guest-virtual→guest-physical (the guest's own page tables, Part 2) and guest-physical→host-physical (the hypervisor's mapping). Early VMMs handled this in software with **shadow page tables** — the VMM maintains a hidden combined table mapping guest-virtual directly to host-physical, and traps every guest page-table edit to keep the shadow in sync. Correct but expensive (every guest paging operation traps). The hardware fix is **nested/second-level paging — Intel EPT (Extended Page Tables) / AMD NPT (Nested Page Tables / RVI)** — a *second* hardware-walked page table for guest-physical→host-physical, so the MMU walks *both* levels itself with no VMM traps for normal paging. This was as important as VT-x for making virtualization fast.

| Approach | Guest OS modified? | Mechanism | Pros | Cons | Example |
|---|---|---|---|---|---|
| **Full virt (binary translation)** | No | Rewrite guest kernel instructions on the fly | Runs unmodified OSes | Complex; translation overhead | VMware (early) |
| **Paravirtualization** | **Yes** | Guest makes hypercalls to cooperate | Low overhead, elegant | Needs source access to guest | Xen (PV) |
| **Hardware-assisted** | No | VT-x/AMD-V root/non-root modes; VMCS; EPT/NPT | Clean, fast, unmodified guests | Needs CPU support (universal now) | KVM, ESXi, Hyper-V, Xen-HVM |

### 36.5 Type-1 vs. Type-2 hypervisors

The other classic dichotomy (terminology from Goldberg's 1970s taxonomy):

- **Type-1 (bare-metal / native).** The hypervisor runs **directly on the hardware**, *as* the privileged layer; there is no host OS beneath it. Guests run on top. Used in production/cloud for performance and a smaller trusted computing base. Examples: **VMware ESXi, Xen, Microsoft Hyper-V**. (Hyper-V is subtle — even when you "install" it on Windows, it inserts itself *beneath* Windows, demoting Windows to a privileged guest. KVM is also effectively Type-1: it turns the Linux kernel itself into a hypervisor.)
- **Type-2 (hosted).** The hypervisor runs **as an application on top of a conventional host OS**, using the host for device drivers, scheduling, etc. Easier to install on a desktop; lower performance and larger TCB. Examples: **VMware Workstation/Fusion, Oracle VirtualBox, QEMU** (without KVM).

```
   TYPE-1 (bare-metal)              TYPE-2 (hosted)
   +--------+ +--------+            +--------+ +--------+
   | Guest  | | Guest  |            | Guest  | | Guest  |
   |  OS    | |  OS    |            |  OS    | |  OS    |
   +--------+ +--------+            +--------+ +--------+
   |  HYPERVISOR (VMM) |            |   Hypervisor (app) |
   +-------------------+            +--------------------+
   |     HARDWARE      |            |     HOST OS         |
   +-------------------+            +--------------------+
                                    |     HARDWARE        |
                                    +--------------------+
   No host OS; VMM is the           VMM is an ordinary process
   most privileged layer.           on a normal OS.
```

The trade-off is the usual one: Type-1 gives better performance and isolation (fewer layers, smaller attack surface) at the cost of convenience; Type-2 gives convenience (runs as an app on your existing desktop) at the cost of performance and a larger trusted base (the whole host OS is now in your security boundary).

### 36.6 Interview questions — Virtualization

##### Easy

> **Q1. What is a hypervisor, and what is the difference between Type-1 and Type-2?** · *Easy · ~3 min*
>
> **Answer.** A hypervisor (VMM) is software that creates and runs virtual machines, presenting each guest OS with virtual hardware while sharing the real hardware and keeping guests isolated. **Type-1 (bare-metal)** runs directly on the hardware as the most privileged layer with no host OS (ESXi, Xen, Hyper-V) — used in production for performance and a smaller trusted base. **Type-2 (hosted)** runs as an application on top of a normal host OS (VirtualBox, VMware Workstation) — easier on a desktop but with more overhead and a larger attack surface (the whole host OS is trusted).

##### Medium

> **Q2. What is "trap-and-emulate," and what are the three properties Popek and Goldberg require of a VMM?** · *Medium · ~5 min*
>
> **Answer.** Trap-and-emulate runs the guest directly on the CPU but **de-privileged** (in user mode). Ordinary instructions execute natively at full speed; when the guest attempts a **privileged** instruction (believing it's the kernel), the CPU **traps** to the VMM, which **emulates** the instruction against the guest's *virtual* machine state and resumes — the guest never realizing it was intercepted. Popek and Goldberg require: **equivalence** (the guest behaves as it would on real hardware), **resource control** (the VMM has complete, inescapable control of physical resources), and **efficiency** (the overwhelming majority of instructions run directly on the CPU, not interpreted). Trap-and-emulate satisfies all three because innocent instructions run native (efficiency + equivalence) while every privileged action is mediated (resource control).

##### Hard

> **Q3. State the Popek–Goldberg theorem and explain precisely why classic x86 violated it and how the industry worked around the violation.** · *Hard · ~8 min*
>
> **Answer.** The theorem: a trap-and-emulate VMM (satisfying equivalence, resource control, efficiency) can be built for an architecture **if its sensitive instructions are a subset of its privileged instructions**. *Sensitive* instructions are those that change resource configuration or behave differently based on it — exactly what a VMM must intercept. *Privileged* instructions are those that trap when executed in user mode. The condition says: everything the VMM needs to intercept must automatically trap in user mode, so that running the guest de-privileged guarantees the VMM gets control at every sensitive point. **x86 violated this:** Robin and Irvine (2000) found 17 instructions that were sensitive but *not* privileged — they ran in user mode *without trapping* yet did something sensitive. The canonical example is `POPF`: it can change the interrupt-enable flag (sensitive), but in user mode x86 silently *ignores* the change instead of trapping, so a VMM would never see it and the guest's interrupt state would silently diverge. Others (`SGDT`, `SIDT`, `SMSW`, `PUSHF`) let a guest *read* privileged state and notice it isn't really at ring 0, breaking the equivalence illusion. Because these don't trap, classic trap-and-emulate is impossible on bare x86. Three workarounds: **(1) Binary translation** (VMware): rewrite the guest kernel's instruction stream on the fly, replacing the dangerous instructions with calls that emulate them correctly — runs unmodified guests at the cost of translation complexity. **(2) Paravirtualization** (Xen): modify the guest OS to replace privileged operations with explicit **hypercalls** to the hypervisor — very efficient but requires source access to the guest, so it couldn't virtualize closed-source Windows. **(3) Hardware-assisted virtualization** (Intel VT-x, AMD-V): add a new privilege dimension (root/non-root modes), letting the guest run in its own genuine ring 0 in non-root mode while sensitive events cause a **VM-exit** into the hypervisor in root mode, with state managed via the VMCS — restoring trap-and-emulate in silicon and making the troublesome instructions effectively trappable. Hardware also fixed MMU virtualization with nested paging (EPT/NPT), replacing slow software shadow page tables. Modern hypervisors (KVM, ESXi, Hyper-V) build on (3), sometimes combined with paravirtualized drivers for I/O.

> **Q4. Why is virtualizing memory harder than virtualizing the CPU, and how does hardware solve it?** · *Hard · ~6 min*
>
> **Answer.** Because virtualization adds a *second* level of address translation. Normally there's one mapping: virtual→physical, via the guest OS's page tables walked by the MMU (Part 2). Under a hypervisor the guest's "physical" memory is itself virtual — so you need guest-virtual→guest-**physical** (the guest's page tables, which the guest manages believing it owns RAM) *and* guest-physical→host-physical (the hypervisor's allocation of real RAM to that guest). The MMU only knows how to walk one table, so something must compose the two. The software approach, **shadow page tables**, has the VMM build a hidden table mapping guest-virtual directly to host-physical and keep it consistent by **trapping every guest modification to its own page tables** — correct but very expensive, since paging is frequent. The hardware fix is **nested/second-level paging (Intel EPT, AMD NPT)**: a second hardware-walked page table for guest-physical→host-physical, so on a TLB miss the MMU walks *both* levels itself (a two-dimensional page walk) with no hypervisor traps for ordinary paging. This removed one of the largest sources of virtualization overhead and, together with VT-x/AMD-V for the CPU, is why modern VMs run within a few percent of native for most workloads. The trade-off is a more expensive page-table walk on a miss (more memory references), mitigated by larger TLBs and huge pages.

> **Further reading — Virtualization.** Popek & Goldberg, *"Formal Requirements for Virtualizable Third Generation Architectures"* (CACM, 1974). Robin & Irvine, *"Analysis of the Intel Pentium's Ability to Support a Secure Virtual Machine Monitor"* (USENIX Security, 2000). Barham et al., *"Xen and the Art of Virtualization"* (SOSP, 2003). Adams & Agesen, *"A Comparison of Software and Hardware Techniques for x86 Virtualization"* (ASPLOS, 2006). Intel SDM Vol. 3 (VMX/VT-x). Silberschatz, Ch. 18.

---

## 37. Containers

### 37.1 The core idea — virtualize the OS, not the machine

A VM virtualizes the **hardware**: each guest carries its *own full operating system*, kernel and all. That is powerful but heavy — every VM duplicates a kernel, boots for tens of seconds, and consumes hundreds of MB to GB of RAM just to exist. A **container** asks a sharper question: *what if the applications could be isolated from each other without each one dragging along a whole kernel?*

The answer is **OS-level virtualization**: all containers **share the single host kernel**, but the kernel gives each container its own *isolated view* of the system — its own process tree, its own filesystem root, its own network stack, its own user IDs — so that processes inside a container *believe* they have the machine to themselves, while in reality they're just ordinary host processes wearing blinders the kernel imposed. There is **no guest OS, no hypervisor, no hardware emulation** — just one kernel handing out isolated slices of itself.

The payoff is dramatic: a container starts in **milliseconds** (it's just `fork`/`exec` with some isolation flags — Part 1), adds near-zero memory overhead beyond the application itself, and packs far more densely than VMs. The cost is the central trade-off (§37.4): **a weaker isolation boundary**, because everyone shares one kernel.

### 37.2 The Linux primitives — namespaces + cgroups (this is the whole trick)

There is no single "container" object in the Linux kernel. A container is an **emergent abstraction** assembled from two independent kernel features (plus some supporting ones). Knowing this — that "containers" are a *userspace convention built from kernel primitives*, not a kernel feature — is the single most important thing an interviewer wants to hear.

**(1) Namespaces — isolation of *what a process can see*.** A namespace wraps a global system resource so that processes *inside* the namespace see their own isolated instance. Each namespace type virtualizes one resource:

| Namespace | Isolates | Effect inside the container |
|---|---|---|
| **PID** | Process IDs | Container's first process is PID 1; can't see host processes |
| **Mount (mnt)** | Filesystem mount points | Own root filesystem and mount table (the modern `chroot`) |
| **Network (net)** | Network stack | Own interfaces, IP addresses, routing table, ports |
| **UTS** | Hostname & domain | Own hostname |
| **IPC** | System V IPC, POSIX message queues | Own IPC objects; can't see host's |
| **User** | UID/GID mappings | Can be root (UID 0) *inside* while mapped to an unprivileged UID *outside* — key to rootless containers |
| **Cgroup** | Cgroup root | Hides the host's cgroup hierarchy |
| **Time** | System clock offsets | Own view of boot/monotonic time |

So when you run `ps` inside a container and see only your own processes, that's the **PID namespace**; when you have your own `eth0` and IP, that's the **net namespace**; when `/` is the container's image and not the host's, that's the **mount namespace**. The user namespace is the security crown jewel: it lets a process be **root inside the container but unprivileged on the host**, so even if it escapes its other confinements it inherits no real privilege — least privilege (§31.3) made structural.

**(2) Control groups (cgroups) — limiting *how much a process can use*.** Namespaces control *visibility*; cgroups control *resource consumption*. A cgroup is a kernel mechanism to **meter, limit, and prioritize** CPU time, memory, block-I/O bandwidth, and the number of processes (PIDs) for a group of processes. Without cgroups, a container could see only its own processes (namespaces) but still consume *all* the host's CPU and RAM, starving its neighbors. Cgroups enforce "this container gets at most 2 CPUs and 4 GB" and will throttle or OOM-kill it if it tries to exceed that. Together: **namespaces give isolation; cgroups give resource control** — and you'll note those are *exactly* Popek and Goldberg's first two properties (§36.3), achieved at the OS level instead of the hardware level.

Two more pieces complete a real container:

- **Union/overlay filesystem (OverlayFS).** Container images are built in read-only **layers** stacked with a thin writable layer on top, so many containers share the same base-image layers on disk and in page cache (huge density win) while each gets a private copy-on-write top layer (Part 2's COW idea, again). This is why pulling a second image that shares a base layer is nearly instant.
- **Capabilities + seccomp.** Linux **capabilities** split root's monolithic power into ~40 distinct privileges (`CAP_NET_BIND_SERVICE`, `CAP_SYS_ADMIN`, …) so a container can be granted a *few* rather than all-or-nothing root (least privilege again). **seccomp-bpf** filters which *system calls* a container may make at all, shrinking the kernel attack surface (§37.4).

```
   A "container" = a normal process, plus:
   +------------------------------------------------------+
   |  namespaces  -> what it can SEE   (pid/mnt/net/...)   |
   |  cgroups     -> how MUCH it can USE (cpu/mem/io/pids) |
   |  capabilities-> which root powers it HAS              |
   |  seccomp     -> which syscalls it may CALL            |
   |  overlayfs   -> layered, COW root filesystem          |
   +------------------------------------------------------+
              all enforced by the ONE shared host kernel
```

### 37.3 The history — fifty years of narrowing the box

Containers feel new (Docker, 2013) but the lineage is long, each step tightening isolation:

- **`chroot` (1979, Unix V7; into BSD 1982).** Change a process's apparent root directory — the first filesystem isolation. Famously *not* a security boundary (a root process can escape it), but the seed of the idea.
- **FreeBSD Jails (2000).** chroot done seriously: isolate filesystem *and* processes *and* networking into a "jail" — the first real OS-level virtualization meant for security.
- **Solaris Zones / Containers (2004).** A polished, production commercial implementation with resource controls.
- **Linux: cgroups (2007, from Google's "process containers") + namespaces (added incrementally 2002–2013).** The two primitives that made Linux containers possible, built by Google to pack its own datacenters.
- **LXC (2008).** The first complete, usable Linux container toolset wrapping those primitives.
- **Docker (2013).** Didn't invent the primitives — it invented the *developer experience*: a simple CLI, the **image** format with layered builds (`Dockerfile`), and a **registry** to share images. By making "build once, run anywhere" trivial, Docker triggered the container explosion. The format was later standardized as the **OCI (Open Container Initiative)**, with `runc`/`containerd` as the low-level runtimes.
- **Kubernetes (2015, from Google's internal *Borg*).** Orchestrates containers across fleets of machines — scheduling, scaling, healing, networking — and is now the de facto cloud operating layer.

The poetic arc: from `chroot`'s single fence in 1979 to a kernel that can carve itself into thousands of mutually-blind, resource-capped slices — *the OS learned to virtualize itself.*

### 37.4 Containers vs. VMs — the trade-off that matters most

This is the highest-value comparison in the whole part.

| Dimension | Virtual Machine | Container |
|---|---|---|
| **What's virtualized** | Hardware (each has its own kernel) | The OS (all share the host kernel) |
| **Guest OS** | Full OS per VM | None — just the app + its libraries |
| **Isolation boundary** | **Hardware-enforced** (hypervisor, VT-x); very strong | **Kernel-enforced** (namespaces/cgroups); weaker |
| **Startup time** | Seconds to minutes (full boot) | **Milliseconds** (just process start) |
| **Overhead / size** | Hundreds of MB–GB; full kernel each | MB; shares kernel and image layers |
| **Density per host** | Tens | Hundreds to thousands |
| **Run a different OS/kernel?** | **Yes** — Windows VM on a Linux host | **No** — Linux containers need a Linux kernel |
| **Attack surface** | Small, well-defined (the hypervisor interface) | **Large** — the *entire* host syscall interface (~350 syscalls) |
| **Blast radius of an escape** | Contained to the VM | A kernel exploit can compromise the **host and all containers** |

The crux is the **security trade-off**. A VM's boundary is the narrow, hardware-backed hypervisor interface; a guest kernel bug stays in the guest. A container's boundary is the *entire Linux system-call surface*, because container processes call the host kernel directly — so a single **kernel** vulnerability reachable via *any* syscall can become a container escape that compromises the host and every sibling container. That is why containers are said to provide *isolation* but a weaker *security boundary* than VMs, and why high-security multi-tenant settings reach for hybrids:

- **Kata Containers / Firecracker (AWS Lambda) — "microVMs."** Wrap each container (or function) in a tiny, fast-booting VM, so you get the container's image/UX *and* the VM's hardware-enforced boundary. Firecracker boots a microVM in ~125 ms with a deliberately minimal device model to shrink the attack surface — the industry's answer to "I want container density with VM isolation."
- **gVisor (Google).** A user-space *application kernel* that intercepts container syscalls and services most of them itself, so the container rarely touches the real host kernel — a software-sandbox middle ground.

> **The interview throughline:** *VMs and containers are not competitors so much as different points on the isolation-vs-efficiency curve. VMs virtualize hardware and give a strong, hardware-enforced boundary at the cost of a full kernel per guest; containers virtualize the OS and give millisecond startup and huge density at the cost of sharing one kernel — a weaker boundary. The cloud uses both, often nested (containers inside VMs, or microVMs per function), choosing the point on the curve the workload's trust model demands.*

### 37.5 Interview questions — Containers

##### Easy

> **Q1. What is the fundamental difference between a container and a virtual machine?** · *Easy · ~3 min*
>
> **Answer.** A VM virtualizes **hardware**: each VM runs its own complete OS including its own kernel, on top of a hypervisor. A container virtualizes the **operating system**: all containers **share the host's single kernel**, and the kernel gives each an isolated view (own processes, filesystem, network) plus resource limits. So a container has no guest OS or hypervisor — it's just isolated host processes — making it far lighter (MB vs GB) and faster to start (milliseconds vs seconds), but with a weaker isolation boundary because the kernel is shared. A VM can run a different OS than the host; a Linux container cannot — it needs a Linux kernel.

##### Medium

> **Q2. What two Linux kernel features make containers possible, and what does each provide?** · *Medium · ~5 min*
>
> **Answer.** **Namespaces** and **cgroups**. *Namespaces* provide **isolation of what a process can see** — there are several types (PID, mount, network, UTS/hostname, IPC, user, cgroup, time), each giving the container its own private instance of a global resource: its own process tree (PID 1 inside), its own root filesystem (mount), its own network interfaces and IP (net), and so on, so the processes believe they own the machine. *cgroups* (control groups) provide **resource control** — metering and limiting how much CPU, memory, block-I/O, and how many processes a group may consume, so one container can't starve the others. Namespaces without cgroups would isolate visibility but allow resource hogging; cgroups without namespaces would limit usage but expose everything. Together — isolation plus resource control — they reproduce, at the OS level, exactly the first two properties a hypervisor provides. (Real containers add capabilities, seccomp, and an overlay filesystem on top.) Crucially, "container" is not a kernel object; it's a userspace convention assembled from these primitives.

##### Hard

> **Q3. Why is a container considered a weaker security boundary than a VM, and what hybrid technologies address this?** · *Hard · ~7 min*
>
> **Answer.** Because of **attack surface and a shared kernel.** Container processes make system calls directly to the *host* kernel — the same kernel every other container and the host itself runs on. The isolation boundary is therefore the *entire* Linux syscall interface (hundreds of calls, an enormous and complex codebase), and a single exploitable **kernel** bug reachable through *any* syscall can let a container break its namespaces and compromise the host and every sibling container. A VM, by contrast, has a much narrower, hardware-enforced boundary: the guest talks to a *virtual* hardware interface mediated by the hypervisor and CPU virtualization extensions (VT-x), so a guest *kernel* bug stays inside the guest — escaping requires defeating the far smaller, more scrutinized hypervisor interface. So VMs trade efficiency for a stronger boundary; containers trade boundary strength for density and speed. Mitigations narrow the gap: drop Linux **capabilities** to the minimum, apply **seccomp** filters to forbid most syscalls (shrinking the reachable kernel surface), enable **user namespaces** so container-root maps to an unprivileged host UID, and add MAC (SELinux/AppArmor) profiles. For genuine multi-tenant isolation the industry uses **hybrids**: **microVMs** like AWS **Firecracker** (and **Kata Containers**) wrap each container/function in a minimal, fast-booting VM to regain a hardware-enforced boundary while keeping container UX and ~125 ms startup; and **gVisor** interposes a user-space application kernel that handles most syscalls itself so the container rarely touches the real host kernel. The decision is a trust-model question: same-tenant workloads often run as plain containers; untrusted multi-tenant code (serverless, CI for arbitrary code) gets a microVM. They're points on one isolation-vs-efficiency curve, and modern clouds nest them — containers inside VMs — to get both.

> **Further reading — Containers.** Kelsey Hightower et al. and the OCI/runc specifications. Merkel, *"Docker: Lightweight Linux Containers..."* (Linux Journal, 2014). Agache et al., *"Firecracker: Lightweight Virtualization for Serverless Applications"* (NSDI, 2020). Young et al. on **gVisor**. The Linux kernel `namespaces(7)`, `cgroups(7)`, `capabilities(7)`, and `seccomp(2)` man pages — primary and authoritative. Burns et al., *"Borg, Omega, and Kubernetes"* (ACM Queue, 2016) for orchestration lineage.

---

## Roadmap for Parts 5–6

Part 4 completed the **protection & security** unit and the **virtualization** unit: protection vs. security and least privilege; the access matrix and the ACL-vs-capability duality, DAC/MAC/RBAC, Bell–LaPadula and Biba, and the confused deputy; the CIA triad and threat taxonomy; authentication from salting through Argon2; the buffer-overflow arms race (canaries → NX → ROP → ASLR → CFI) plus TOCTOU; the Popek–Goldberg theorem and how x86 was tamed (binary translation, paravirtualization, VT-x/EPT) across Type-1/Type-2 hypervisors; and containers as namespaces + cgroups, with the container-vs-VM security trade-off and the microVM hybrids. Remaining (each opening `## Continuation (Part N)`, no repeats):

- **Part 5 — Advanced Topics & Case Studies:** Distributed Operating Systems (transparency, RPC, clocks and the ordering problem, the CAP intuition), Real-Time OS (hard vs soft real time, **Rate-Monotonic** and **Earliest-Deadline-First** scheduling with the utilization-bound numericals, priority inversion revisited from Part 1), modern OS trends, **Linux internals** (the CFS→EEVDF scheduler, the VFS layer tying back to Part 3, the mm subsystem tying back to Part 2), **Windows internals** (the Executive, the Object Manager, the HAL), and integrative case studies.
- **Part 6 — Revision & Appendices:** the consolidated **Tricky/Trap questions** spanning the *entire* syllabus (deferred here by design), the **100 most-asked interview questions**, **50 viva questions**, **50 rapid-fire one-liners**, a **glossary**, a **formula sheet** (EAT, page-table sizing, disk-scheduling, scheduling metrics, RM/EDF bounds), **mnemonic tricks**, **Linux/Windows command references**, and the single-page **cheat sheet**.

> Tell me to continue and I'll generate Part 5 next, opening at Distributed Operating Systems with no overlap.

---

*End of Part 4. The safety and sharing layer of the operating system — from the principle of least privilege to the confused deputy, from salted Argon2 hashes to the ROP arms race, from the Popek–Goldberg theorem to namespaces and cgroups — at exam and interview depth. Claims are tied to their primary sources (Saltzer & Schroeder 1975, Lampson 1971, Popek & Goldberg 1974, Robin & Irvine 2000, Barham et al. 2003, Aleph One 1996), the genuine engineering debates are flagged as debates (binary translation vs. early hardware virt; container vs. VM isolation), and the recurring throughline — that every safety mechanism is a deliberate trade of performance or convenience for a stronger boundary, built on the same dual-mode, MMU, and timer hardware from Parts 1–2 — is made explicit rather than left implicit.*
