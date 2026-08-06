# Modern C++ — Complete Course Notes

# Part 10 — Concurrency

> Continues from **Part 9 — The STL**. Until now, "correctness" meant a single thread of execution doing the right thing. This part adds *time* and *simultaneity*, and with them a new and brutal failure mode: the **data race**, which in C++ is not "you get a stale value" but **undefined behavior** — the compiler may do *anything*. Three earlier threads pay off here: Part 4's **RAII** becomes the lock guard that releases a mutex on every exit path (including exceptions); Part 5 §49's "the `shared_ptr` *count* is thread-safe but the *object* is not" becomes a daily discipline; and Part 5 §54's **false sharing** becomes a real performance killer. We'll build from "what is a data race and why is it UB" up through threads, the **C++ memory model** (the contract that makes multithreaded programs *mean* anything), atomics and their memory orderings, mutexes and RAII locks, condition variables, futures/`async`, and a proportionate look at C++20 coroutines.

---

## How to read this part

The single most important sentence in concurrent C++: **a data race is undefined behavior.** Not a wrong number — UB. The entire discipline of this part exists to *avoid data races*, and the payoff (the memory model's central promise) is: *if your program is data-race-free, it behaves as if sequentially consistent* — i.e., you can reason about it the intuitive way, as an interleaving of indivisible steps, and ignore the terrifying reality of compiler/CPU reordering. So everything here — atomics, mutexes, condition variables — is a tool for establishing the synchronization that turns racy shared access into well-defined, ordered access.

We proceed bottom-up:
- **§97** defines the problem (data races, concurrency vs parallelism).
- **§98** covers `std::thread`/`jthread` — how to create concurrency.
- **§99** is the **memory model** — the foundational contract (reordering, happens-before, the data-race-free → sequential-consistency guarantee). This is the conceptual spine; the rest are tools that build on it.
- **§100–102** cover the synchronization toolkit: **atomics** (lock-free shared state + memory orderings), **mutexes & RAII locks** (mutual exclusion for complex invariants), and **condition variables** (waiting for conditions).
- **§103** covers the *task-level* abstractions — **futures/promises/`async`** — which hide threads behind "a value that will be ready later."
- **§104** introduces **coroutines** conceptually.

> **Prerequisites we lean on heavily:** Part 4 §40 (RAII — lock guards are RAII), §36 (destructors — `jthread`/lock cleanup); Part 5 §49 (`shared_ptr` atomic count vs unsynchronized object), §54 (alignment, false sharing, `hardware_destructive_interference_size`); Part 7 §73 (lambdas/captures — thread functions, the dangling-capture trap is *worse* with threads); Part 11 forward (exceptions — `future` carries them across threads).

## Table of contents (Part 10)

97. [The Concurrency Landscape & Data Races](#97-the-concurrency-landscape--data-races)
98. [`std::thread` and `std::jthread`](#98-stdthread-and-stdjthread)
99. [The C++ Memory Model](#99-the-c-memory-model)
100. [`std::atomic`](#100-stdatomic)
101. [Mutexes & RAII Locks](#101-mutexes--raii-locks)
102. [Condition Variables](#102-condition-variables)
103. [Futures, Promises & `async`](#103-futures-promises--async)
104. [Coroutines (C++20)](#104-coroutines-c20)
105. [Part 10 Cheat Sheet](#105-part-10-cheat-sheet)
106. [Sources & Further Reading](#106-sources--further-reading)

---

# 97. The Concurrency Landscape & Data Races

## Concept overview

### Concurrency vs parallelism

Two words people conflate, and the distinction matters:

- **Concurrency** is a *structuring* concept: dealing with multiple tasks that overlap in time (they may interleave on one core). It's about *composition of independently executing things*.
- **Parallelism** is an *execution* concept: literally doing multiple things *simultaneously* on multiple cores/hardware units.

> Rob Pike's framing: *"Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once."* You can have concurrency without parallelism (cooperative tasks on one core) and you write *concurrent* code that the hardware may *parallelize*. C++ gives you both: threads for parallelism, plus higher-level task abstractions for concurrency.

### The data race — the defining hazard

A **data race** occurs when:
1. Two or more threads access the **same memory location**,
2. at least one access is a **write**, and
3. there is **no synchronization** ordering the accesses (no happens-before relationship, §99).

**In C++, a data race is undefined behavior** ([intro.races] in the standard). This is the single most important fact in concurrent programming, and it's stronger than newcomers expect:

```cpp
int counter = 0;                          // shared, unsynchronized
void worker() { for (int i = 0; i < 100000; ++i) ++counter; }   // ++counter on shared int

std::thread t1(worker), t2(worker);
t1.join(); t2.join();
std::cout << counter;                     // NOT 200000 — and not even "some value": it's UNDEFINED BEHAVIOR
```

> **Why UB, not just "a wrong number"?** Because `++counter` is *not atomic* — it's read-modify-write (load, increment, store), and two threads can interleave so updates are lost (the obvious bug). But it's worse: the *compiler* is allowed to optimize assuming **no other thread touches `counter`** — it may cache `counter` in a register, reorder accesses, or fuse the loop into `counter += 100000`, none of which is valid if another thread is concurrently writing. The standard declares the conflict UB precisely so the compiler can keep making those single-threaded optimizations. So a data race doesn't just produce a wrong count — it can produce *anything*, including crashes, torn values, or "impossible" states. **You cannot reason about a program with a data race; you must eliminate it.**

### Data race vs race condition

Related but distinct (an interview clarification):
- A **data race** is the specific UB-causing memory conflict above (unsynchronized concurrent access, one a write).
- A **race condition** is a broader logic bug where the *outcome depends on timing/ordering* — it can exist even in fully synchronized, well-defined code (e.g., a check-then-act that another thread invalidates between the check and the act). All data races are problems; not all race conditions are data races.

```cpp
// Race condition WITHOUT a data race (all accesses synchronized, but logic is timing-dependent):
if (account.balance() >= amount)    // thread A checks (locked, fine)
    account.withdraw(amount);       // ...but thread B withdrew in between → overdraft
                                    // no UB, but a real concurrency BUG (the check-then-act gap)
```

### The plan of attack

The whole rest of the part is about establishing **synchronization** so concurrent shared access is well-defined: atomics (§100) for simple shared state, mutexes (§101) for complex invariants, condition variables (§102) for waiting, and the memory model (§99) for the rules underneath. The guiding principle: **share immutable data freely; for mutable shared data, synchronize every access (or don't share it at all).**

## Real-world relevance

- **Data races are among the hardest production bugs** — nondeterministic, timing-dependent, often invisible in testing and appearing only under load. ThreadSanitizer (Part 11) exists specifically to detect them.
- **"It worked in testing"** is the data-race signature — the race manifests rarely, then corrupts a server in production.
- **The shift to multicore** (mid-2000s onward) made concurrency mandatory for performance — single-thread speed stopped scaling, so exploiting cores via correct concurrency is now a core competency.

## Interview relevance

#### Easy

- What is a data race? What does the C++ standard say happens when one occurs?
- What's the difference between concurrency and parallelism?

#### Medium

- Why is a data race undefined behavior rather than just "a stale or torn value"?
- Distinguish a data race from a race condition with an example of a race condition that isn't a data race.

#### Hard

- Explain precisely why the C++ standard declares data races UB (in terms of the compiler's single-threaded optimization assumptions — register caching, reordering, loop fusion), and why this means you must *eliminate* races rather than tolerate "approximately right" results.

##### Output prediction question

```cpp
#include <iostream>
#include <thread>
int counter = 0;
void inc() { for (int i = 0; i < 100000; ++i) ++counter; }   // unsynchronized ++ on shared int
int main() {
    std::thread a(inc), b(inc);
    a.join(); b.join();
    std::cout << counter << '\n';
}
```

**Expected output:** **Undefined behavior.** In practice it often prints some value *less than* 200000 (e.g., 137492) due to lost updates — but the program has a data race, so the standard permits *any* behavior.

**Reasoning.** `++counter` is read-modify-write, not atomic; two threads interleave their load/increment/store, losing updates → typically < 200000. But more fundamentally, the unsynchronized concurrent write is a **data race → UB**, so the answer isn't "a number near 200000" — it's "undefined; any output (or a crash) is conforming." **Interview tip:** the *correct* answer names UB; the fix is `std::atomic<int>` (§100) or a mutex (§101), which makes the increment indivisible and synchronized → guaranteed 200000.

---

# 98. `std::thread` and `std::jthread`

## Concept overview

### Creating a thread

`std::thread` (C++11) starts a new thread of execution *immediately* upon construction, running the callable you give it:

```cpp
#include <thread>
void task(int id) { std::cout << "thread " << id << '\n'; }

std::thread t(task, 42);     // starts NOW, running task(42) on a new OS thread
t.join();                    // wait for t to finish before continuing
```

Arguments are **copied (decayed) into the thread by default** — a subtle but important rule. To pass by reference you must wrap in `std::ref`; to move a move-only argument, use `std::move`:

```cpp
void modify(int& x);
int n = 0;
std::thread t1(modify, n);            // BUG: passes a COPY of n; modify can't affect the caller's n
std::thread t2(modify, std::ref(n));  // correct: passes a reference
```

### The join-or-detach rule (a footgun)

Every `std::thread` must be either **`join()`ed** (the caller waits for it to finish) or **`detach()`ed** (the thread runs independently, abandoned) *before the `std::thread` object is destroyed*. If a joinable `std::thread` is destroyed without either, the program calls **`std::terminate`** (crashes):

```cpp
{
    std::thread t(task, 1);
    // ... if we forget t.join() or t.detach() here ...
}   // t's destructor runs while still joinable → std::terminate() → program aborts
```

This is a deliberate, harsh design choice: silently joining (blocking) or detaching (abandoning) at destruction could each hide bugs, so the standard makes forgetting an immediate crash. But it means *every* `std::thread` needs careful lifecycle management on every path — exactly the kind of manual bookkeeping RAII should handle (Part 4 §40).

### `std::jthread` (C++20) — the RAII fix

`std::jthread` ("joining thread") is the modern, strictly-preferable replacement. It is RAII over a thread: its **destructor automatically joins** (no `terminate` footgun), and it supports **cooperative cancellation** via a `std::stop_token`:

```cpp
#include <thread>
void worker(std::stop_token st) {
    while (!st.stop_requested()) {       // cooperatively check for a stop request
        doWork();
    }
}
{
    std::jthread t(worker);               // jthread passes a stop_token automatically
    // ... use t ...
    t.request_stop();                     // ask the thread to stop (cooperative)
}   // t's destructor REQUESTS STOP and JOINS automatically — no terminate, no manual join
```

> **Prefer `std::jthread` over `std::thread`** in all new C++20 code. It applies RAII to thread lifetime (auto-join on destruction, including during stack unwinding from an exception, Part 4 §40) and adds first-class cooperative cancellation. Raw `std::thread`'s manual join/detach is the same kind of liability as raw `new`/`delete` (Part 5) — error-prone and unnecessary. *Cancellation is cooperative*: there is no safe way to forcibly kill a thread in C++ (it could leave locks held, memory corrupted); the thread must periodically check its `stop_token` and exit cleanly.

### Threads are expensive — don't spawn thousands

An OS thread carries real cost: a stack (often 1–8 MB, Part 2 §16), kernel scheduling overhead, and creation/teardown latency. Spawning a thread per task in a high-throughput system exhausts memory and thrashes the scheduler. The standard answer is a **thread pool**: a fixed set of worker threads pulling tasks from a queue (a classic mini-project, and what `std::async` / higher-level frameworks provide). `std::thread::hardware_concurrency()` hints at the number of hardware threads to size a pool.

### The dangling-capture trap, intensified (Part 7 §73)

A lambda thread function that captures by reference is *especially* dangerous, because the thread may outlive the captured variables:

```cpp
void start() {
    int local = 42;
    std::thread t([&local]{ use(local); });   // captures local BY REFERENCE
    t.detach();
}   // 'local' is destroyed here, but the detached thread may still be running → DANGLING → UB
```

For threads, **capture by value** (or ensure the captured data outlives the thread, e.g., via `shared_ptr`). This is the §73 trap with higher stakes — the lifetimes are genuinely concurrent.

## Bad → Better → Best

**Bad** — raw `std::thread`, manual join, by-ref capture into a detached thread:
```cpp
std::thread t([&data]{ process(data); });   // dangling-capture risk
t.detach();                                  // abandoned; if we'd forgotten → terminate on destroy
```

**Better** — `std::thread` with a join on all paths (still manual):
```cpp
std::thread t([data]{ process(data); });    // capture by value (safe lifetime)
// ... must ensure t.join() runs on every path, including exceptions ...
t.join();
```

**Best** — `std::jthread` (RAII auto-join + cancellation), value capture:
```cpp
std::jthread t([data](std::stop_token st){ process(data, st); });   // auto-joins on destruction
// nothing to remember; exception-safe; cancellable via t.request_stop()
```

## Real-world relevance

- **`jthread` + `stop_token`** is the modern pattern for cancellable background work (a server's worker loop, a polling task).
- **Thread pools** back essentially every server, game engine, and parallel framework — per-task threads don't scale.
- **The forgotten-join `terminate`** and **dangling-capture-in-thread** bugs are common real-world crashes; `jthread` and value-capture are the standard preventions.

## Interview relevance

#### Easy

- What must you do with a `std::thread` before it's destroyed? What happens if you don't?
- How are arguments passed to a thread — by value or reference? How do you pass a reference?

#### Medium

- What does `std::jthread` add over `std::thread`, and why prefer it?
- Why is capturing by reference in a thread lambda dangerous? What should you do instead?

#### Hard

- Explain the join-or-detach rule and why the standard makes forgetting it call `std::terminate`. Then explain how `std::jthread` applies RAII to fix this, how cooperative cancellation via `stop_token` works, and why C++ provides no way to forcibly kill a thread.

##### Output prediction question

```cpp
#include <iostream>
#include <thread>
int main() {
    std::cout << "start\n";
    std::thread t([]{ std::cout << "working\n"; });
    // forgot t.join() or t.detach()
    std::cout << "end\n";
}   // t destroyed while joinable
```

**Expected output (typical):**
```
start
working      (may or may not appear, depending on timing)
end
terminate called ... / Aborted
```

**Reasoning.** `main` prints `start`, spawns `t` (which prints `working` at some point — possibly interleaved or after `end`, timing-dependent), prints `end`, then reaches `}` where `t` is destroyed **while still joinable** (never joined or detached) → `std::thread`'s destructor calls **`std::terminate`** → the program **aborts**. The `working` line may or may not have printed before the abort. **Common mistake:** assuming it cleanly prints all three lines. **Interview tip:** a joinable `std::thread` destroyed without `join()`/`detach()` terminates the program — `std::jthread` would instead auto-join and run to completion cleanly.

---

# 99. The C++ Memory Model

## Concept overview

### Why a memory model exists

Before C++11, the language *had no notion of threads at all* — concurrency was bolted on via platform libraries (pthreads, Win32), and what a multithreaded program *meant* was undefined by the standard. **C++11 introduced a formal memory model**: a precise contract specifying what values a thread may observe, in the presence of concurrency, given how operations are synchronized. It's the foundation everything else rests on.

### The core problem: reordering

The model exists because **compilers and CPUs reorder memory operations** for performance:
- **Compilers** reorder/eliminate/cache operations under the **as-if rule** (any transformation is legal as long as a *single-threaded* observer can't tell). E.g., caching a variable in a register, hoisting a load out of a loop.
- **CPUs** reorder loads and stores (store buffers, out-of-order execution, per-core caches) — a write by one core may become visible to another core *later* or *out of order*.

In a single thread, reordering is invisible (the as-if rule guarantees the observable result is unchanged). **Across threads, reordering becomes visible** — one thread can see another's operations in an order that contradicts the source:

```cpp
// Thread 1:           // Thread 2:
x = 1;                 if (y == 1)
y = 1;                     assert(x == 1);   // CAN FAIL without synchronization!
// ^ Thread 1 wrote x THEN y. But Thread 2 might see y==1 while x is still 0,
//   because the writes were reordered (by compiler or CPU) or not yet visible.
```

Without synchronization, there is *no guarantee* that Thread 1's writes become visible to Thread 2 in program order. The memory model is the set of rules for when such guarantees *do* hold.

### Happens-before — the central relation

The model is built on the **happens-before** relationship: if operation A *happens-before* B, then A's effects are guaranteed visible to B. Happens-before is composed from:
- **Sequenced-before**: ordering *within a single thread* (statement order, mostly).
- **Synchronizes-with**: ordering *across threads*, established by synchronization operations — a mutex unlock synchronizes-with a subsequent lock of the same mutex; an atomic release-store synchronizes-with an atomic acquire-load that reads it (§100).

When you `unlock` a mutex in Thread 1 and `lock` it in Thread 2, the unlock *synchronizes-with* the lock, creating a happens-before edge — so everything Thread 1 did before the unlock is visible to Thread 2 after the lock. **That's how synchronization makes shared data visible and ordered.**

### The central promise: data-race-free ⇒ sequential consistency

Here is the payoff, and the one thing to remember from this chapter:

> **If your program contains no data races, it behaves as if it were sequentially consistent (DRF-SC).** "Sequentially consistent" means: there exists a single total order of all operations, consistent with each thread's program order, and every thread sees that order. In other words — *if you synchronize properly (no data races), you can reason about your program the simple, intuitive way: as some interleaving of indivisible steps, exactly as if reordering didn't exist.*

This is profound: the terrifying reality of compiler/CPU reordering is *entirely hidden from you* as long as you avoid data races. You don't have to think about store buffers and cache coherency — you think about interleavings. The memory model's complexity (memory orderings, §100) only becomes visible when you deliberately opt out of sequential consistency for performance with relaxed atomics. **For the vast majority of code: avoid data races (use mutexes/atomics correctly), and reason sequentially.**

### Memory orderings (preview of §100)

Atomics let you choose *how much* ordering you pay for:
- **`seq_cst`** (sequential consistency, the default): the strongest, most intuitive — a single global order. Most expensive.
- **`acquire`/`release`**: a happens-before edge between a release-store and the acquire-load that reads it, without a global order. Cheaper.
- **`relaxed`**: atomicity only, *no* ordering guarantees. Fastest, for cases where order genuinely doesn't matter (e.g., a statistics counter).

Most code should use the default (`seq_cst`); relaxed orderings are an expert optimization that's easy to get catastrophically wrong.

## Real-world relevance

- **The DRF-SC guarantee** is *why* most concurrent C++ programmers never think about reordering — they use mutexes/seq_cst atomics and reason about interleavings. It's the abstraction that makes concurrency tractable.
- **Reordering bugs** appear when people try lock-free programming with weak orderings without understanding the model — a leading source of "works on x86, breaks on ARM" bugs (x86 has a stronger hardware memory model than ARM, so weak-ordering bugs hide on x86).
- **The memory model standardized concurrency** — before C++11, portable multithreaded C++ was essentially impossible by the standard.

## Interview relevance

#### Easy

- Why does the C++ memory model exist? What problem does reordering create across threads?
- What is the happens-before relationship?

#### Medium

- Explain how a mutex unlock/lock (or atomic release/acquire) establishes happens-before and makes one thread's writes visible to another.
- State the data-race-free ⇒ sequential-consistency guarantee and why it matters.

#### Hard

- Explain the memory model from first principles: why compilers and CPUs reorder (the as-if rule, hardware store buffers), why this is invisible single-threaded but visible across threads, how happens-before (sequenced-before + synchronizes-with) restores order, and why DRF-SC means you can reason about race-free programs as simple interleavings. Then explain why a weak-ordering bug might pass on x86 but fail on ARM.

---

# 100. `std::atomic`

## Concept overview

### What an atomic provides

`std::atomic<T>` makes operations on `T` **indivisible** (no torn reads/writes — a reader sees either the old or new value, never a half-written one) **and synchronizing** (establishing happens-before, §99). It's the lightweight tool for *simple* shared state — flags, counters, pointers — where a full mutex would be overkill.

```cpp
#include <atomic>
std::atomic<int> counter{0};
void inc() { for (int i = 0; i < 100000; ++i) ++counter; }   // ++ on an atomic is indivisible + synchronized
// Now two threads incrementing → guaranteed 200000, NO data race, NO UB (contrast §97).
```

`++counter` on an `std::atomic<int>` compiles to an atomic read-modify-write instruction (e.g., `lock xadd` on x86) — the load, increment, and store happen as one indivisible unit, so no updates are lost and there's no data race.

### Lock-free (mostly)

For small types (`atomic<bool>`, `atomic<int>`, `atomic<T*>`), atomic operations are typically **lock-free** — implemented with single CPU instructions, no mutex involved, so they don't block or deadlock. Larger types may use an internal lock. Check with `is_lock_free()` / the compile-time `is_always_lock_free`:

```cpp
std::atomic<int> a;        std::cout << a.is_lock_free();          // typically true
struct Big { double x[10]; };
std::atomic<Big> b;        std::cout << b.is_lock_free();          // typically false (uses a lock internally)
static_assert(std::atomic<int>::is_always_lock_free);              // compile-time check
```

### The atomic operations

```cpp
std::atomic<int> a{0};
a.store(5);                          // atomic write
int x = a.load();                    // atomic read
int old = a.exchange(10);            // atomically set to 10, return the old value
int prev = a.fetch_add(3);           // atomic read-modify-write: a += 3, returns the OLD value
// Compare-and-swap (CAS) — the foundation of lock-free algorithms:
int expected = 10;
bool ok = a.compare_exchange_strong(expected, 20);
//  if a == expected (10): set a = 20, return true.
//  else: set expected = a's actual value, return false. (Atomically.)
```

**Compare-exchange (CAS)** is the primitive behind nearly all lock-free data structures: "atomically, *if* the value is still what I expect, update it; otherwise tell me what it actually is so I can retry." The `_weak` variant may fail spuriously (so use it in a retry loop); `_strong` doesn't.

### Memory orderings — paying only for the ordering you need

Every atomic operation takes an optional **memory order** controlling the synchronization strength (§99). The default is the strongest and most intuitive; weaker ones trade reasoning-difficulty for speed:

| Ordering | Guarantee | Cost | Use for |
|----------|-----------|------|---------|
| `seq_cst` (default) | global total order; fully intuitive | highest | almost everything — the safe default |
| `acquire` (loads) / `release` (stores) | release-store synchronizes-with the acquire-load that reads it (happens-before edge), but no global order | medium | producer/consumer handoff, lock implementations |
| `acq_rel` | both acquire and release (for RMW ops) | medium | read-modify-write in lock-free structures |
| `relaxed` | **atomicity only — NO ordering/synchronization** | lowest | counters/stats where order is irrelevant |

```cpp
// Release-acquire handoff (publish data, then a flag; reader sees the data once it sees the flag):
data = compute();                              // (1) plain write
ready.store(true, std::memory_order_release);  // (2) release: everything before (incl. (1)) is published
// other thread:
if (ready.load(std::memory_order_acquire))     // (3) acquire: if it sees true, it sees (1) too
    use(data);                                  // safe — happens-before via release/acquire

std::atomic<int> hits{0};
hits.fetch_add(1, std::memory_order_relaxed);  // a stat counter: we only care about the final count
```

> **Use the default `seq_cst` unless you've measured a need and proven correctness.** Relaxed/acquire-release atomics are an *expert* optimization — they're how lock-free libraries squeeze out performance, but getting the orderings wrong produces subtle, platform-dependent UB that may only manifest on weakly-ordered hardware (ARM, §99). The C++ Core Guidelines are emphatic: prefer mutexes and `seq_cst` atomics; reach for relaxed orderings only with deep understanding and tooling.

### Atomics vs mutexes — when each

| | `std::atomic` | `std::mutex` |
|---|---------------|--------------|
| Protects | a single variable / simple operation | an arbitrary block of code / multiple variables (an invariant) |
| Blocks? | no (lock-free) | yes (waiting threads sleep) |
| Cost | low (single instruction) | higher (potential context switch) |
| Composability | hard (can't atomically update *two* atomics) | easy (lock guards a whole critical section) |
| Use for | flags, counters, single pointers | complex invariants spanning multiple variables |

> **The rule:** use an atomic when one variable needs synchronized access and the operation is simple (a flag, a counter, a single pointer swap). Use a mutex when you must keep *several* variables consistent together, or the critical section is non-trivial — you cannot atomically update two separate atomics, so an invariant across them needs a mutex. (Part 5 §49 callback: a `shared_ptr`'s *count* is atomic, but protecting the *object* it points to needs a mutex.)

## Bad → Better → Best

**Bad** — unsynchronized shared counter (data race, §97):
```cpp
int counter = 0;
void inc() { ++counter; }   // UB under concurrency
```

**Better** — `std::atomic` (correct, simple):
```cpp
std::atomic<int> counter{0};
void inc() { ++counter; }   // atomic RMW; no race, default seq_cst ordering
```

**Best** — relaxed ordering *only* where order is provably irrelevant (a pure counter), default elsewhere:
```cpp
std::atomic<long> requestsServed{0};
void onRequest() { requestsServed.fetch_add(1, std::memory_order_relaxed); }   // stats: order doesn't matter
// but for a flag that GATES access to data, use release/acquire or seq_cst — never relaxed
```

## Real-world relevance

- **Atomic counters/flags** are everywhere: reference counts (Part 5's `shared_ptr`), statistics, spin-flags, lock-free queues.
- **CAS (compare-exchange)** is the foundation of lock-free data structures (Michael-Scott queue, lock-free stacks) used in low-latency systems where a mutex's blocking is unacceptable.
- **Memory-ordering bugs** are a notorious class of "works on x86, fails on ARM" defects — Apple Silicon and ARM servers exposed many latent weak-ordering bugs that x86's stronger model had hidden.
- **`std::atomic<std::shared_ptr>`** (C++20) safely shares a reassignable `shared_ptr` across threads (Part 5 §49).

## Interview relevance

#### Easy

- What does `std::atomic` guarantee? Why does it fix the §97 counter race?
- What does "lock-free" mean?

#### Medium

- What is compare-and-swap (CAS), and why is it the foundation of lock-free programming?
- What's the difference between `seq_cst` and `relaxed` memory ordering? When is `relaxed` acceptable?

#### Hard

- Explain the release-acquire pattern: how a release-store synchronizes-with an acquire-load to create happens-before, and how it safely publishes data behind a flag. Then explain when to use an atomic vs a mutex (single variable vs multi-variable invariant), and why getting memory orderings wrong produces platform-dependent UB.

##### Output prediction question

```cpp
#include <iostream>
#include <thread>
#include <atomic>
int main() {
    std::atomic<int> counter{0};
    auto work = [&]{ for (int i = 0; i < 100000; ++i) counter.fetch_add(1); };
    std::thread a(work), b(work);
    a.join(); b.join();
    std::cout << counter.load() << '\n';
}
```

**Expected output:**
```
200000
```

**Reasoning.** `counter` is `std::atomic<int>`, and `fetch_add(1)` is an atomic read-modify-write — indivisible and synchronized. Two threads each adding 100000 produce exactly **200000** with **no data race and no lost updates**, guaranteed (the default `seq_cst` ordering applies). **Contrast §97**, where `++counter` on a plain `int` was UB and typically lost updates. **Interview tip:** the atomic makes the increment indivisible (no interleaving can lose an update) *and* race-free (well-defined under the memory model) — this is the minimal correct fix for a shared counter.

---

# 101. Mutexes & RAII Locks

## Concept overview

### The mutex

A **`std::mutex`** ("mutual exclusion") ensures only one thread at a time executes a **critical section** — the region of code accessing shared data. A thread `lock()`s it (blocking if another thread holds it), does its work, and `unlock()`s it.

```cpp
std::mutex mtx;
int shared = 0;
void increment() {
    mtx.lock();          // acquire — blocks if another thread holds it
    ++shared;            // critical section — exclusive access
    mtx.unlock();        // release
}
```

> **A mutex protects *data*, not *code*.** Think "this mutex guards these variables," and ensure *every* access to that data — read and write — goes through the same mutex. A read that skips the lock while another thread writes under the lock is still a data race. The mutex establishes happens-before (§99): the unlock synchronizes-with the next lock, so writes under one lock are visible after the next lock.

### Never call `lock()`/`unlock()` directly — use RAII

The manual `lock()`/`unlock()` above is **wrong in practice** because it's not exception-safe and breaks on early returns — exactly the Part 4 §40 problem:

```cpp
void bad() {
    mtx.lock();
    doWork();            // if this THROWS, unlock() never runs → mutex stays locked FOREVER → deadlock
    mtx.unlock();
}
```

The fix is **RAII lock guards** — apply Part 4 §40's idiom to locks. The lock is acquired in the guard's constructor and released in its destructor, on *every* exit path including exceptions:

```cpp
void good() {
    std::lock_guard<std::mutex> lock(mtx);   // locks now; unlocks at scope end, ALWAYS (RAII)
    doWork();                                 // even if this throws, the destructor unlocks
}                                             // mutex released here, guaranteed
```

### The lock types — choosing the right guard

| Guard | Capabilities | Use when |
|-------|--------------|----------|
| **`std::lock_guard`** | locks in ctor, unlocks in dtor; nothing else | simple critical section (the default) |
| **`std::unique_lock`** | lock_guard + deferred locking, manual unlock/relock, movable, timed locks | with condition variables (§102); when you need to unlock early or transfer ownership |
| **`std::scoped_lock`** (C++17) | locks **multiple** mutexes at once, deadlock-free | acquiring 2+ mutexes together |
| `std::shared_lock` (C++17) | shared (read) lock for `shared_mutex` | reader in a reader/writer scenario |

```cpp
std::scoped_lock lock(mtxA, mtxB);   // C++17: locks BOTH, in a deadlock-avoiding order
```

> **`std::lock_guard` for the common case; `std::unique_lock` when you need flexibility (condition variables require it); `std::scoped_lock` whenever you take more than one mutex.** `unique_lock` is slightly heavier (it tracks whether it owns the lock), so don't use it where `lock_guard` suffices.

### Deadlock — and how to avoid it

**Deadlock**: two (or more) threads each hold a lock the other needs, and both wait forever. The classic:

```cpp
// Thread 1:                    // Thread 2:
std::lock_guard la(mtxA);       std::lock_guard lb(mtxB);
std::lock_guard lb(mtxB);  ✗    std::lock_guard la(mtxA);  ✗
//  T1 holds A, waits for B; T2 holds B, waits for A → DEADLOCK
```

Prevention strategies:
1. **Consistent lock ordering** — always acquire multiple mutexes in the *same global order* (e.g., by address). Then a cycle can't form.
2. **`std::scoped_lock`** (C++17) — locks multiple mutexes using a deadlock-avoidance algorithm (`std::lock`), eliminating the ordering burden. **Use it whenever you need two or more locks.**
3. **Hold locks for the shortest time** and avoid calling unknown code (callbacks, virtual functions) while holding a lock (it might try to lock something else).
4. **Avoid nested locks** where possible; prefer lock-free or single-lock designs.

```cpp
// Deadlock-free regardless of which thread runs first:
void transfer(Account& a, Account& b, int amount) {
    std::scoped_lock lock(a.mtx, b.mtx);   // locks both atomically, no ordering issue
    a.balance -= amount; b.balance += amount;
}
```

### Other mutex flavors

- **`std::recursive_mutex`**: can be locked multiple times by the *same* thread (needed if a locked function calls another that locks the same mutex). Usually a design smell — prefer restructuring.
- **`std::shared_mutex`** (C++17): a reader-writer lock — many concurrent readers *or* one exclusive writer. Use `std::shared_lock` for readers, `std::unique_lock`/`lock_guard` for writers. Good when reads vastly outnumber writes.
- **`std::timed_mutex`**: `try_lock_for`/`try_lock_until` — give up after a timeout instead of blocking forever.

### The `mutable mutex` idiom for `const` methods (Part 2 §19 recap)

A `const` getter that locks needs a `mutable` mutex (locking modifies the mutex, but the *logical* state is unchanged — logical vs bitwise constness, Part 2 §19):

```cpp
class ThreadSafeCounter {
    mutable std::mutex mtx_;          // mutable: lockable even in const methods
    int value_ = 0;
public:
    int get() const {
        std::lock_guard lock(mtx_);   // locking a mutable mutex in a const method — the standard idiom
        return value_;
    }
    void increment() { std::lock_guard lock(mtx_); ++value_; }
};
```

## Bad → Better → Best

**Bad** — manual lock/unlock (leaks the lock on exceptions/early return):
```cpp
mtx.lock();
if (cond) return;        // BUG: returns without unlocking → deadlock
process();
mtx.unlock();
```

**Better** — RAII lock guard:
```cpp
{
    std::lock_guard lock(mtx);   // unlocks on every exit, including the early return and exceptions
    if (cond) return;
    process();
}
```

**Best** — `scoped_lock` for multiple mutexes; minimize the critical section:
```cpp
void transfer(Account& from, Account& to, int amt) {
    std::scoped_lock lock(from.mtx, to.mtx);   // deadlock-free multi-lock
    from.balance -= amt; to.balance += amt;     // keep the locked region small
}
```

## Real-world relevance

- **RAII lock guards are universal** in production C++ — manual `lock()`/`unlock()` is a code-review red flag (same as raw `new`/`delete`).
- **Deadlocks** are a top real-world concurrency bug; `std::scoped_lock` and consistent lock ordering are the standard preventions, and lock-ordering policies are enforced in large codebases.
- **`shared_mutex`** backs read-heavy concurrent caches and configuration stores.
- **The `mutable std::mutex`** idiom is the standard way to make `const` methods thread-safe.

## Interview relevance

#### Easy

- What does a mutex do? Why should you never call `lock()`/`unlock()` directly?
- What's the difference between `lock_guard` and `unique_lock`?

#### Medium

- What is a deadlock? Give the classic two-mutex scenario and two ways to prevent it.
- Why does a `const` method that locks need a `mutable` mutex?

#### Hard

- Explain why a mutex "protects data, not code," how lock/unlock establishes happens-before (§99), and why RAII lock guards are essential (exception safety). Then explain deadlock, the lock-ordering and `std::scoped_lock` solutions, and why holding a lock while calling unknown code is dangerous.

##### Output prediction question

```cpp
#include <iostream>
#include <thread>
#include <mutex>
int main() {
    std::mutex mtx;
    int sum = 0;
    auto work = [&]{
        for (int i = 0; i < 100000; ++i) {
            std::lock_guard<std::mutex> lock(mtx);
            ++sum;
        }
    };
    std::thread a(work), b(work);
    a.join(); b.join();
    std::cout << sum << '\n';
}
```

**Expected output:**
```
200000
```

**Reasoning.** Every `++sum` is inside a critical section guarded by `lock_guard` on the shared `mtx`. Only one thread increments at a time, with the unlock/lock establishing happens-before (§99), so no updates are lost and there's no data race → exactly **200000**. **Note:** this is correct but *slower* than the atomic version (§100) — the mutex serializes every increment with lock/unlock overhead, whereas an atomic `fetch_add` is a single lock-free instruction. **Interview tip:** for a simple counter, prefer `std::atomic`; use a mutex when you need to keep *multiple* variables consistent together (which an atomic can't do).

---

# 102. Condition Variables

## Concept overview

### The problem: waiting for a condition without busy-waiting

Sometimes a thread must *wait until something becomes true* — a queue becomes non-empty, work becomes available, a result is ready. Naively, you could **busy-wait** (spin in a loop checking the condition), but that wastes CPU. A **`std::condition_variable`** lets a thread *sleep* until another thread *notifies* it that the condition may have changed.

```cpp
std::mutex mtx;
std::condition_variable cv;
std::queue<int> tasks;
bool done = false;

// Consumer: wait until there's a task (or we're done)
void consumer() {
    while (true) {
        std::unique_lock<std::mutex> lock(mtx);          // condition_variable requires unique_lock
        cv.wait(lock, []{ return !tasks.empty() || done; });  // sleep until predicate is true
        if (done && tasks.empty()) return;
        int t = tasks.front(); tasks.pop();
        lock.unlock();                                    // release before processing (don't hold while working)
        process(t);
    }
}
// Producer: add a task and notify
void producer(int t) {
    { std::lock_guard lock(mtx); tasks.push(t); }         // modify the shared state under the lock
    cv.notify_one();                                      // wake one waiting consumer
}
```

### How `wait` works (and why the predicate is mandatory)

`cv.wait(lock, predicate)` does something subtle and important, **atomically**:
1. It checks the predicate; if already true, returns immediately.
2. Otherwise it **atomically releases the lock and puts the thread to sleep** (so a producer can acquire the lock and change the condition).
3. When **notified** (or spuriously woken), it **reacquires the lock** and **rechecks the predicate**; if false, it sleeps again.

> **Always use the predicate form `wait(lock, pred)`, never the bare `wait(lock)`.** Two reasons: (1) **Spurious wakeups** — a condition variable is permitted to wake a thread *without any notification* (a hardware/OS reality). Without rechecking the predicate, the thread would proceed as if the condition held when it doesn't → bug. The predicate form loops internally (`while (!pred()) wait(lock);`), so a spurious wakeup just re-sleeps. (2) **Lost wakeups / the check** — the predicate also handles the case where the condition was *already* true before `wait` was called. The bare `wait(lock)` is almost always wrong.

### The mutex + condition-variable + predicate trio

The three pieces work together and must be used correctly:
- The **mutex** protects the shared condition state (the queue, the flag) — *both* the waiter and the notifier modify/read it under the lock.
- The **condition variable** is the sleep/wake mechanism.
- The **predicate** is the actual condition, rechecked on every wake to survive spurious wakeups.

The notifier must modify the shared state **under the lock** *before* notifying (so the waiter, when it reacquires and rechecks, sees the change). Notifying without holding the lock (or before updating the state) risks a **lost wakeup**: the notification fires in the gap between the waiter checking the predicate and going to sleep, so the waiter sleeps forever.

### `notify_one` vs `notify_all`

- **`notify_one`**: wakes *one* waiting thread. Use when one waiter can handle the change (e.g., one task → one consumer).
- **`notify_all`**: wakes *all* waiting threads (they then contend for the lock and recheck predicates). Use when the change might satisfy multiple waiters, or different waiters wait on different predicates.

## Bad → Better → Best

**Bad** — busy-wait (burns CPU) or bare `wait` (spurious-wakeup bug):
```cpp
while (tasks.empty()) { }                 // BUSY-WAIT: pegs a core at 100%
// or:
std::unique_lock lock(mtx);
cv.wait(lock);                             // BARE wait → spurious wakeup proceeds with false condition → bug
```

**Better** — condition variable with the predicate form:
```cpp
std::unique_lock lock(mtx);
cv.wait(lock, []{ return !tasks.empty(); });   // sleeps efficiently; survives spurious wakeups
```

**Best** — proper producer/consumer: modify under lock, notify, predicate handles done-flag and shutdown:
```cpp
// producer:
{ std::lock_guard lock(mtx); queue.push(item); }
cv.notify_one();
// consumer:
std::unique_lock lock(mtx);
cv.wait(lock, [&]{ return !queue.empty() || shuttingDown; });
```

## Real-world relevance

- **Producer/consumer queues** (thread pools, work queues, pipelines) are *the* canonical condition-variable use — workers sleep until tasks arrive.
- **The spurious-wakeup bug** (bare `wait` without a predicate) is a classic real-world concurrency defect — intermittent, timing-dependent, hard to reproduce.
- **Lost wakeups** (notifying without updating state under the lock) cause threads to hang forever — a notorious deadlock-adjacent bug.
- **`std::counting_semaphore`/`latch`/`barrier`** (C++20) provide higher-level alternatives for some of these coordination patterns.

## Interview relevance

#### Easy

- What problem does a condition variable solve (vs busy-waiting)?
- Why must you use a `unique_lock` (not `lock_guard`) with a condition variable?

#### Medium

- Why must you always use the predicate form of `wait`? (Spurious wakeups.)
- What's the difference between `notify_one` and `notify_all`?

#### Hard

- Explain how `cv.wait(lock, pred)` works step by step (atomic unlock-and-sleep, reacquire-and-recheck on wake), why the predicate is mandatory (spurious wakeups), and why the notifier must update the shared state under the lock before notifying (lost-wakeup avoidance). Then sketch a correct producer/consumer queue.

##### Output prediction question (conceptual)

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
int main() {
    std::mutex m; std::condition_variable cv;
    bool ready = false; int result = 0;
    std::thread producer([&]{
        { std::lock_guard lk(m); result = 42; ready = true; }   // set under lock
        cv.notify_one();
    });
    std::thread consumer([&]{
        std::unique_lock lk(m);
        cv.wait(lk, [&]{ return ready; });   // wait until ready
        std::cout << result << '\n';
    });
    producer.join(); consumer.join();
}
```

**Expected output:**
```
42
```

**Reasoning.** The consumer acquires the lock and calls `cv.wait(lk, [&]{return ready;})`, which atomically releases the lock and sleeps while `ready` is false. The producer locks, sets `result = 42` and `ready = true` *under the lock*, releases, and notifies. The consumer wakes, reacquires the lock, rechecks the predicate (`ready` is now true → proceeds), and reads `result` → `42`. The happens-before edge from the producer's unlock to the consumer's reacquire guarantees the consumer sees `result == 42` (no data race). **Even if the consumer happened to start after the producer finished**, the predicate would already be true and `wait` returns immediately. **Interview tip:** setting the condition state under the lock + predicate-form `wait` makes this correct regardless of thread timing — that's the point of the pattern.

---

# 103. Futures, Promises & `async`

## Concept overview

### A value that will be ready later

Raw threads are low-level — you spawn one, it runs, and getting a *result* back (or an *exception*) requires manual shared state + synchronization. The **future/promise** machinery raises the abstraction: a **`std::future<T>`** is a handle to a result that *will become available later*, and `get()` blocks until it's ready.

```cpp
std::future<int> fut = computeAsync();   // kicks off work; returns a handle to the eventual result
// ... do other work ...
int result = fut.get();                  // blocks until the result is ready, then returns it
```

### The pieces

- **`std::promise<T>`** — the *producing* end. A thread computes a value and calls `set_value()` (or `set_exception()` on failure). `promise.get_future()` gives the paired `future`.
- **`std::future<T>`** — the *consuming* end. `get()` blocks until the promise is fulfilled, then returns the value (or **rethrows** the stored exception). `get()` can be called only **once**.
- **`std::packaged_task<Sig>`** — wraps a callable so its return value automatically feeds a future. Useful for queuing tasks (thread pools).
- **`std::async`** — the convenience launcher: run a callable and get a future, without managing a promise yourself.

```cpp
// promise/future: manual hand-off across threads
std::promise<int> p;
std::future<int> f = p.get_future();
std::thread t([&p]{ p.set_value(compute()); });   // producer fulfills the promise
int r = f.get();                                    // consumer waits for it
t.join();

// std::async: the easy way
std::future<int> fut = std::async(std::launch::async, compute);   // runs compute on a new thread
int r2 = fut.get();
```

### Exceptions propagate across threads (a key benefit)

If the task throws, the exception is *stored* in the shared state and **rethrown when the consumer calls `get()`** — so errors cross the thread boundary cleanly, unlike raw threads (where an uncaught exception in a thread calls `std::terminate`). This is a major reason to prefer futures over manual thread + shared-result:

```cpp
std::future<int> fut = std::async([]{ throw std::runtime_error("boom"); return 0; });
try {
    int x = fut.get();          // the exception thrown in the task is RETHROWN here
} catch (const std::exception& e) {
    std::cerr << e.what();      // "boom" — caught in the consumer's thread
}
```

### The `std::async` gotchas (interview-grade)

`std::async` has two notorious surprises:

**1. The default launch policy is implementation-defined.** Calling `std::async(f)` without a policy lets the implementation choose `std::launch::async` (run on a new thread) *or* `std::launch::deferred` (run *lazily*, on the calling thread, only when `get()` is called). With `deferred`, the task **doesn't run until you call `get()`** — and never runs at all if you don't. Always specify the policy explicitly:

```cpp
std::async(std::launch::async, f);     // guaranteed to run on a new thread now
std::async(std::launch::deferred, f);  // guaranteed lazy — runs on get(), on the caller's thread
std::async(f);                         // implementation chooses → unpredictable; AVOID
```

**2. The future returned by `std::async` (with `async` policy) has a *blocking destructor*.** When such a future is destroyed, its destructor **blocks until the task completes** — which can cause surprising serialization:

```cpp
std::async(std::launch::async, longTask);   // TEMPORARY future destroyed at the ';' → BLOCKS here!
std::async(std::launch::async, otherTask);  // doesn't start until the first finishes → accidental serial
```

This is a deliberate (if controversial) design to prevent dangling references, but it means a discarded `std::async` future serializes execution. (Note: this blocking-destructor behavior is *specific to futures from `std::async`*; futures from `std::promise`/`packaged_task` don't block on destruction.) Always capture the future in a named variable and be aware of when it's destroyed.

### Where futures fit

`std::async`/futures are good for **one-shot asynchronous results** — "compute this in the background, give me the answer later." For ongoing concurrency (servers, pipelines), you want thread pools, queues, and condition variables (§102), or coroutines (§104) / the C++26 `std::execution` framework. Futures are higher-level than raw threads but lower-level than a full async framework.

## Bad → Better → Best

**Bad** — raw thread + manual shared result, no exception handling:
```cpp
int result; bool done = false;
std::thread t([&]{ result = compute(); done = true; });   // manual sync, exceptions → terminate
// ... busy-wait or manual cv to know when done ...
t.join();
```

**Better** — `std::async` with explicit policy:
```cpp
auto fut = std::async(std::launch::async, compute);   // runs now; exceptions propagate via get()
int result = fut.get();
```

**Best** — explicit policy, named future, exception handling:
```cpp
std::future<int> fut = std::async(std::launch::async, computeMayThrow);
try {
    int result = fut.get();           // rethrows any exception from the task
    use(result);
} catch (const std::exception& e) {
    handleError(e);
}
// 'fut' named → its lifetime is clear; no accidental blocking-destructor serialization
```

## Real-world relevance

- **Futures model one-shot async results** — a network fetch, a background computation whose answer you need later.
- **`packaged_task`** is a building block of thread pools (wrap each queued job, hand back a future).
- **The `std::async` default-policy and blocking-destructor gotchas** are classic real-world bugs (tasks silently not running, or accidental serialization) and frequent interview questions.
- **Higher-level frameworks** (folly futures, C++26 `std::execution` senders/receivers) build on these ideas for composable async.

## Interview relevance

#### Easy

- What is a `std::future`, and what does `get()` do?
- How do exceptions from an async task reach the caller?

#### Medium

- What's the relationship between `std::promise` and `std::future`?
- What are the two main gotchas of `std::async`? (Default policy; blocking destructor.)

#### Hard

- Explain the promise/future/`packaged_task`/`async` family and how each produces a future. Then explain `std::async`'s two pitfalls — the implementation-defined default launch policy (async vs deferred) and the blocking destructor of an `async`-launched future — with examples of the bugs each causes and how to avoid them.

##### Output prediction question

```cpp
#include <iostream>
#include <future>
int main() {
    auto f = std::async(std::launch::deferred, []{
        std::cout << "computing ";
        return 42;
    });
    std::cout << "before ";
    int result = f.get();              // deferred task runs HERE
    std::cout << "after " << result << '\n';
}
```

**Expected output:**
```
before computing after 42
```

**Reasoning.** The launch policy is `std::launch::deferred`, so the task does **not** run when `std::async` is called — it runs **lazily on the calling thread when `f.get()` is invoked**. So `"before "` prints first, then `get()` triggers the task (`"computing "`), which returns 42, then `"after 42"`. **Common mistake:** expecting `"computing"` to print first (as it would with `std::launch::async` on a separate thread, where timing would be nondeterministic). **Interview tip:** `deferred` = run synchronously on `get()`; `async` = run on a new thread immediately. The default (no policy) lets the implementation pick — which is why you should always specify.

---

# 104. Coroutines (C++20)

## Concept overview

> Coroutines are a large, low-level feature whose *library* support only matured in C++23 (`std::generator`) and C++26 (`std::execution`). This section gives the conceptual model and the *why*, proportionate to how much you'll actually hand-write coroutine machinery (rarely — you use library types built on it).

### What a coroutine is

A **coroutine** is a function that can **suspend** its execution (pausing, saving its state) and later **resume** from where it left off — unlike an ordinary function, which runs to completion in one go. C++20 added three keywords; using *any* of them makes a function a coroutine:

- **`co_await`** — suspend until some operation completes (the basis of async).
- **`co_yield`** — produce a value and suspend (the basis of generators/lazy sequences).
- **`co_return`** — finish the coroutine, optionally returning a value.

```cpp
// A generator coroutine (conceptual — needs a Generator type, e.g. std::generator in C++23):
std::generator<int> fibonacci() {
    int a = 0, b = 1;
    while (true) {
        co_yield a;            // produce 'a' and SUSPEND; resumes here on the next request
        auto next = a + b; a = b; b = next;
    }
}
for (int x : fibonacci() | std::views::take(5))   // 0 1 1 2 3 — computed lazily, one at a time
    std::cout << x << ' ';
```

### The mental model: a resumable state machine

Conceptually, the compiler transforms a coroutine into a **state machine** whose state lives in a heap-allocated **coroutine frame** (it may be elided when the lifetime is provably bounded). Suspension saves the local variables and the resume point into the frame; resumption restores them and continues. This is why a coroutine can `co_yield` inside a loop and pick up exactly where it left off — its locals persist in the frame across suspensions. C++ coroutines are **stackless** (only the coroutine's own frame is saved, not the whole call stack), which makes them lightweight compared to thread-based concurrency.

### Two killer applications

1. **Generators / lazy sequences**: `co_yield` produces values on demand without computing or storing the whole sequence — an infinite or large sequence consumed lazily (like Python generators, or the ranges views of Part 9 §94). The Fibonacci example above computes each number only when pulled.

2. **Asynchronous code without callbacks**: `co_await` lets you write async I/O that *reads like synchronous code* but doesn't block a thread. Instead of nested callbacks ("callback hell") or blocking, the coroutine *suspends* at each `co_await`, freeing the thread to do other work, and *resumes* when the awaited operation completes:

```cpp
// Conceptual async (needs an async framework providing awaitables):
Task<std::string> fetchUser(int id) {
    auto conn = co_await openConnection();    // suspend until connected (thread not blocked)
    auto data = co_await conn.query(id);      // suspend until the query returns
    co_return parse(data);                    // reads top-to-bottom like sync code, runs async
}
```

### The catch: machinery vs library

This is the honest, interview-relevant caveat. **C++20 delivered the coroutine *language machinery* but almost no *library types*.** To write a coroutine you needed a `promise_type` (controls the coroutine's behavior), an *awaitable* (what `co_await` operates on), and a `coroutine_handle` — low-level plumbing most developers shouldn't hand-write. The standard didn't ship ready-to-use coroutine types in C++20, so you depended on third-party libraries (cppcoro, Boost.Asio's coroutine support) or wrote your own. **C++23 added `std::generator`** (the first standard coroutine type — usable lazy sequences). **C++26's `std::execution`** (senders/receivers, Part 1 — verified as a headline C++26 feature) provides the standard async framework coroutines plug into. So: coroutines are powerful and increasingly usable, but until very recently you consumed library coroutine types rather than building the machinery yourself.

> **The practical takeaway for 2026:** understand the *concept* (suspend/resume, the frame, generators vs async) and recognize `co_await`/`co_yield`/`co_return`. Use `std::generator` (C++23) for lazy sequences and library/`std::execution` (C++26) types for async — don't hand-roll `promise_type`s unless you're writing such a library. Coroutines are the future of async C++, but the ecosystem is still consolidating.

## Real-world relevance

- **Generators** model lazy/infinite sequences, streaming parsers, and pull-based pipelines — increasingly via `std::generator` (C++23).
- **`co_await` async** is transforming network/server code — frameworks (Boost.Asio, Seastar, libunifex, and C++26 `std::execution`) use coroutines to write non-blocking I/O that reads sequentially, replacing callback chains.
- **Game engines and high-performance servers** use coroutines for cooperative tasks and async I/O where thread-per-task doesn't scale.

## Interview relevance

#### Easy

- What is a coroutine? What three keywords make a function one?
- What's the difference between `co_yield` and `co_return`?

#### Medium

- What are the two main use cases for coroutines? (Generators and async.)
- Why are C++ coroutines called "stackless," and what is the coroutine frame?

#### Hard

- Explain the coroutine mental model (compiler-generated resumable state machine, the heap-allocated frame, suspend/resume) and the two applications (lazy generators via `co_yield`, callback-free async via `co_await`). Then explain the C++20 "machinery without library types" situation and how C++23 (`std::generator`) and C++26 (`std::execution`) addressed it.

---

# 105. Part 10 Cheat Sheet

### The core fact

- **A data race is undefined behavior** (unsynchronized concurrent access, ≥1 write). Not "a wrong value" — full UB (the compiler optimizes assuming no other thread touches the data). Eliminate races; don't tolerate them.
- **DRF ⇒ SC**: a data-race-free program behaves as if **sequentially consistent** → reason about it as simple interleavings, ignore reordering. *This is the whole payoff.*
- Data race (UB memory conflict) ≠ race condition (timing-dependent logic bug, can exist in race-free code).

### Threads

- `std::thread` starts immediately; args **copied** (use `std::ref`/`std::move`); must `join()` or `detach()` before destruction or `std::terminate`. **Prefer `std::jthread`** (C++20): RAII auto-join + cooperative cancellation via `stop_token`. Capture **by value** in thread lambdas (dangling risk). Threads are expensive → use thread pools.

### Memory model

- Compilers/CPUs **reorder** (invisible single-threaded via as-if rule; visible across threads). **Happens-before** = sequenced-before (within thread) + synchronizes-with (across threads, via mutex unlock/lock or atomic release/acquire). Synchronization makes writes visible & ordered.

### Atomics

- `std::atomic<T>`: indivisible + synchronizing operations; lock-free for small types (`is_lock_free`). Ops: `load`/`store`/`exchange`/`fetch_add`/**`compare_exchange`** (CAS — foundation of lock-free).
- Orderings: **`seq_cst`** (default, global order, safe) > **`acquire`/`release`** (happens-before edge, medium) > **`relaxed`** (atomicity only, no ordering — experts/counters). **Default to `seq_cst`.**
- Atomic for *one* variable/simple op; mutex for *multi-variable* invariants.

### Mutexes & RAII locks

- `std::mutex` protects **data, not code** — lock *every* access. **Never call `lock()`/`unlock()` directly** → RAII guards (Part 4 §40): `lock_guard` (simple), `unique_lock` (flexible, needed by condition_variable), **`scoped_lock`** (multiple mutexes, deadlock-free). `shared_mutex` (reader/writer, C++17).
- **Deadlock**: cyclic lock waits. Prevent via consistent lock ordering or `std::scoped_lock`; hold locks briefly; don't call unknown code under a lock. `mutable std::mutex` for const methods.

### Condition variables

- Wait for a condition without busy-waiting. `cv.wait(lock, predicate)` with **`unique_lock`** — atomically unlocks + sleeps, reacquires + rechecks on wake. **Always use the predicate form** (spurious wakeups!). Modify the condition state **under the lock** before `notify_one`/`notify_all` (lost-wakeup avoidance). Producer/consumer is the canonical use.

### Futures / promises / async

- `future<T>` = handle to a later result; `get()` blocks (once), **rethrows** task exceptions. `promise<T>` = producing end (`set_value`/`set_exception`). `packaged_task` wraps a callable. `std::async` launches + returns a future.
- **Gotchas**: default launch policy is impl-defined (specify `std::launch::async` or `deferred`); an `async`-launched future's **destructor blocks**. Always name the future and pick the policy.

### Coroutines (C++20)

- Functions that suspend/resume: `co_await` (async), `co_yield` (generators), `co_return`. Stackless; state in a heap **frame**. Uses: lazy generators, callback-free async. **C++20 = machinery only**; **C++23 `std::generator`** (lazy sequences); **C++26 `std::execution`** (async framework). Use library types; don't hand-roll `promise_type`.

### Frequently forgotten facts

- A data race is UB, not a torn value.
- `std::thread` not joined/detached → `terminate`; `jthread` auto-joins.
- Always use `cv.wait`'s predicate form (spurious wakeups).
- `std::async` without an explicit policy is unpredictable; its future's destructor blocks.
- A mutex protects data, not code — lock every access, reads included.
- `shared_ptr`'s count is atomic; the object is not (Part 5 §49). Cache-line-pad concurrently-written data (false sharing, Part 5 §54).

---

# 106. Sources & Further Reading

### Primary / authoritative

- **Anthony Williams**, *C++ Concurrency in Action*, 2nd ed. — **the** definitive book on this entire part: threads, the memory model, atomics and orderings, mutexes/locks, condition variables, futures, and lock-free programming. If you read one source, read this.
- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **CP** (concurrency & parallelism) — CP.1–CP.3 (assume code runs concurrently), CP.20 (use RAII locks, never bare lock/unlock), CP.21 (`scoped_lock` for multiple mutexes), CP.22 (don't call unknown code under a lock), CP.42 (`wait` with a predicate), CP.100–111 (lock-free guidance — "don't, unless expert").
- **cppreference.com**: `.../thread/thread`, `.../thread/jthread`, `.../atomic/atomic`, `.../atomic/memory_order`, `.../thread/mutex` and the lock types, `.../thread/condition_variable`, `.../thread/future` / `promise` / `async`, `.../language/coroutines`, `.../coroutine/generator` (C++23).

### Deep dives & talks

- **Herb Sutter**, *"atomic<> Weapons"* (CppCon) — the canonical deep dive on the memory model and atomics; *"Lock-Free Programming"* talks.
- **Hans Boehm** (a memory-model designer) — papers and talks on the C++ memory model and why data races are UB (the formal foundation of §99).
- **CppCon — "Back to Basics" track**: search *"Concurrency" (Arthur O'Dwyer / Mike Shah), "The C++ Memory Model," "Atomics," "Mutexes and Locks," "Concurrency Fundamentals."* For coroutines: Gor Nishanov's foundational talks and *"Understanding Coroutines."*
- **Eric Niebler / Sean Parent** on `std::execution` (senders/receivers) — the C++26 async framework coroutines plug into.
- **ThreadSanitizer (TSan)** documentation (Part 11) — the tool that detects data races at runtime; indispensable for verifying concurrent code.
- **Compiler Explorer** (`https://godbolt.org/`): see `std::atomic` compile to `lock`-prefixed instructions; observe different memory orderings emit different fences; inspect a coroutine's generated state machine.

### Standards background (from Part 1)

- **The memory model, `std::thread`, `std::mutex`/locks, `std::atomic`, `std::condition_variable`, `std::future`/`promise`/`async`: C++11** (the foundational concurrency release). `std::shared_mutex` (read/write), `std::scoped_lock`, parallel STL algorithms (Part 9 §93): **C++17**. **`std::jthread`, `stop_token`, coroutines (`co_await`/`co_yield`/`co_return`), `std::atomic<shared_ptr>`, latches/barriers/semaphores, `std::atomic_ref`: C++20**. `std::generator`: **C++23**. `std::execution` (senders/receivers): **C++26**.

---

> **End of Part 10.** Next — **Part 11: Robustness & Tooling** — how programs *fail safely* and how you *find the bugs*: the exception model and exception safety (the strong/basic/nothrow guarantees, building on RAII from Part 4), error-handling strategies including `std::expected` (C++23), a rigorous treatment of **undefined behavior** (the recurring villain of this whole course — what it is, why the compiler exploits it, and the canonical examples), compiler optimizations, and the debugging/profiling toolkit (GDB/LLDB, the sanitizers — ASan/UBSan/TSan — and Valgrind). Say the word for Part 11.
