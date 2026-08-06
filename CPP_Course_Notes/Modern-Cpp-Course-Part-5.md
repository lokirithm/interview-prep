# Modern C++ — Complete Course Notes

# Part 5 — Memory & Ownership

> Continues from **Part 4 — Classes & Lifetime**. Part 4 ended on a promise: the **Rule of Zero** (§39) and **RAII** (§40) say *don't manage resources by hand — compose objects that manage themselves*. This part delivers the objects that make that promise practical for the hardest resource of all: **heap memory**. We start at the raw layer (`new`/`delete`) so you understand what the tools automate, then build up `unique_ptr`, `shared_ptr` and its control block, `weak_ptr` for breaking cycles, the `make_` functions and *why* they beat raw `new`, custom deleters for non-memory resources, and finally allocators and alignment — the lowest-level controls over *where* and *how* memory comes from.

---

## How to read this part

The single organizing question of this entire part is **ownership**: *who is responsible for destroying this object, and when?* In C the answer is "you, manually, and good luck." Modern C++ encodes the answer *in the type*:

- `std::unique_ptr<T>` says **"exactly one owner."**
- `std::shared_ptr<T>` says **"shared ownership; destroyed when the last owner releases."**
- `std::weak_ptr<T>` says **"I observe but do not own."**
- a raw `T*` says **"I observe; I am NOT responsible for destruction."** (This is the modern role of raw pointers — never owning.)

Once ownership lives in the type, leaks, double-frees, and use-after-frees (Part 2 §18) become *compile-time-shaped* problems instead of runtime catastrophes. That is the whole game.

> **Prerequisites we lean on:** Part 2 §16 (stack vs heap), §18 (raw pointers, dangling/use-after-free/double-free — the bugs this part eliminates); Part 4 §36 (destructors), §38 (move — `unique_ptr` is move-only), §39 (Rule of Zero — smart pointers are *how* you achieve it), §40 (RAII — smart pointers *are* RAII for heap memory). Forward link to Part 9 (containers, which use allocators) and Part 10 (concurrency — where `shared_ptr` thread-safety and `alignas` false-sharing matter).

## Table of contents (Part 5)

46. [Dynamic Memory: `new` and `delete`](#46-dynamic-memory-new-and-delete)
47. [`std::unique_ptr`](#47-stdunique_ptr)
48. [`std::make_unique` (and why it beats `new`)](#48-stdmake_unique-and-why-it-beats-new)
49. [`std::shared_ptr` and the Control Block](#49-stdshared_ptr-and-the-control-block)
50. [`std::make_shared` (and the `weak_ptr` caveat)](#50-stdmake_shared-and-the-weak_ptr-caveat)
51. [`std::weak_ptr` (breaking cycles)](#51-stdweak_ptr-breaking-cycles)
52. [Custom Deleters](#52-custom-deleters)
53. [Allocators & Memory Pools](#53-allocators--memory-pools)
54. [Alignment](#54-alignment)
55. [Part 5 Cheat Sheet](#55-part-5-cheat-sheet)
56. [Sources & Further Reading](#56-sources--further-reading)

---

# 46. Dynamic Memory: `new` and `delete`

## Concept overview

### What `new` actually does (it's two operations, not one)

This is the foundational misunderstanding to clear up first. A `new` expression does **two distinct things**:

1. **Allocates raw memory** by calling the function `operator new(size_t)` (conceptually `malloc`).
2. **Constructs an object** in that memory by invoking a constructor.

And `delete` does the reverse two things:

1. **Destroys the object** by calling its destructor (Part 4 §36).
2. **Deallocates the memory** by calling `operator delete(void*)` (conceptually `free`).

```cpp
Widget* p = new Widget(42);
//          └─────┬──────┘
//   (1) operator new(sizeof(Widget)) gets raw memory
//   (2) Widget::Widget(42) constructs the object in it
delete p;
//   (1) p->~Widget() runs the destructor
//   (2) operator delete(p) returns the memory
```

Understanding this split is the key to *everything* in this part: smart pointers automate step-pairing; placement `new` separates the two; allocators (§53) replace step 1; vectors (Part 9) construct into pre-allocated raw memory using exactly this separation.

### `new[]` / `delete[]` — and the mismatch UB

Arrays need their own forms, and **mixing them is undefined behavior**:

```cpp
int* arr = new int[10];     // allocates + default-initializes 10 ints
delete[] arr;               // CORRECT: delete[] runs 10 destructors then frees

int* bad = new int[10];
delete bad;                 // UB! Used delete (not delete[]) on an array
Widget* w = new Widget;
delete[] w;                 // UB! Used delete[] on a single object
```

> **Why the mismatch is UB — the "array cookie":** when you `new[]` an array of objects *with non-trivial destructors*, the implementation must remember *how many* elements to destroy. It typically stores that count in a hidden header ("cookie") just before the returned pointer. `delete[]` reads the cookie to run the right number of destructors; `delete` doesn't know about it → it runs one destructor and frees from the wrong offset → heap corruption. This is one more reason to never write `new[]`/`delete[]` by hand — use `std::vector` or `std::unique_ptr<T[]>`.

### `new` throws; `nothrow new` returns null

By default, if allocation fails, `new` throws `std::bad_alloc` — it never returns a null pointer. (This is a deliberate design: checking every `new` for null, like C's `malloc`, is error-prone.) If you specifically want the C-style null-on-failure behavior:

```cpp
Widget* p = new Widget;                  // throws std::bad_alloc on failure
Widget* q = new (std::nothrow) Widget;   // returns nullptr on failure (must check)
if (!q) { /* handle out-of-memory without exceptions */ }
```

### Placement `new` — construct without allocating

**Placement `new`** performs *only* step 2 (construction) in memory you already have. It's the mechanism behind containers, allocators, and `std::optional`/`std::variant` (Part 9):

```cpp
#include <new>
alignas(Widget) char buffer[sizeof(Widget)];   // raw, properly-aligned storage (§54)
Widget* p = new (buffer) Widget(42);            // CONSTRUCT in 'buffer' — no allocation happens
// ... use p ...
p->~Widget();                                   // MUST manually call the destructor — no delete!
                                                // (the storage 'buffer' is not heap-allocated)
```

Because placement `new` didn't allocate, you must **not** `delete` — you call the destructor explicitly and let the underlying storage be reclaimed however it was obtained. This separation of "construct here" from "get memory" is exactly how `std::vector` constructs elements into its raw capacity buffer one at a time.

### `malloc`/`free` vs `new`/`delete` — never mix

| | `new` / `delete` | `malloc` / `free` |
|---|------------------|-------------------|
| Constructs/destroys objects | **yes** (calls ctor/dtor) | **no** (raw bytes only) |
| Returns | typed `T*` | `void*` (must cast) |
| On failure | throws `std::bad_alloc` | returns `NULL` |
| Overridable | `operator new`/`delete` | no (it's a C function) |
| Size | computed from type | you compute it |

You must never `free` something allocated with `new`, nor `delete` something from `malloc` — `malloc` didn't run a constructor, and `free` won't run a destructor, so the object's invariants and resources are mishandled → UB.

### Why raw `new`/`delete` is discouraged

Everything from Part 4 §40 applies: a raw `new` not immediately wrapped in RAII leaks if an exception is thrown before the matching `delete`, and pairing `new` with `delete` correctly on every code path is exactly the manual bookkeeping RAII eliminates. **In modern C++, you should rarely type `new` and almost never type `delete`.** They appear in this course for two reasons: to understand the internals, and to *implement the RAII tools themselves* (smart pointers, containers, allocators).

## Bad → Better → Best

**Bad** — raw `new`, leak on the throwing path, manual `delete`:
```cpp
void f() {
    Widget* w = new Widget;
    mayThrow();             // throws → delete never runs → LEAK
    delete w;
}
```

**Better** — RAII wrapper (Part 4 §40), or at least guarantee delete:
```cpp
void f() {
    Widget* w = new Widget;
    try { mayThrow(); } catch (...) { delete w; throw; }   // exception-safe but verbose
    delete w;
}
```

**Best** — never write raw `new`; let a smart pointer own it (§47–48):
```cpp
void f() {
    auto w = std::make_unique<Widget>();   // owns it; frees on any exit, exception-safe, no delete
    mayThrow();
}
```

## Real-world relevance

- **`operator new`/`delete` overriding** is how custom allocators, leak detectors, and memory profilers hook every allocation in a process (game engines and embedded systems frequently replace global `operator new`).
- **Placement `new`** is the backbone of `std::vector`, `std::optional`, `std::variant`, small-buffer optimizations, and every allocator.
- **`new[]`/`delete[]` mismatch** and `new`/`free` mixing are classic heap-corruption bugs that AddressSanitizer (Part 11) is designed to catch.

## Interview relevance

#### Easy

- What two operations does a `new` expression perform? What does `delete` do?
- What happens when `new` fails to allocate?

#### Medium

- Why is mixing `new` with `delete[]` (or `new[]` with `delete`) undefined behavior?
- What is placement `new`, and why must you manually call the destructor afterward?

#### Hard

- Explain the two-step nature of `new`/`delete` and how `std::vector` exploits the separation (placement `new` into raw capacity) to construct elements lazily. Then explain the "array cookie" and why it makes `new[]`/`delete[]` matching mandatory.

##### Output prediction question

```cpp
#include <iostream>
#include <new>
struct Loud {
    Loud()  { std::cout << "ctor "; }
    ~Loud() { std::cout << "dtor "; }
};
int main() {
    alignas(Loud) char buf[sizeof(Loud)];
    Loud* p = new (buf) Loud;     // placement new
    p->~Loud();                   // manual destructor
    std::cout << "| ";
    Loud* q = new Loud;           // normal new
    delete q;                     // normal delete
    std::cout << '\n';
}
```

**Expected output:**
```
ctor dtor | ctor dtor 
```

**Reasoning.** Placement `new (buf) Loud` runs *only* the constructor (`ctor`) into the stack buffer — no allocation. The explicit `p->~Loud()` runs the destructor (`dtor`). For `q`, normal `new` allocates + constructs (`ctor`), and `delete q` destroys + deallocates (`dtor`). **Common mistake:** calling `delete p` on the placement-new pointer — that's UB (it would try to free stack memory). **Interview tip:** placement `new` separates construction from allocation; you pair it with an explicit destructor call, never `delete`.

---

# 47. `std::unique_ptr`

## Concept overview

### The workhorse of modern C++ ownership

`std::unique_ptr<T>` (C++11) expresses **exclusive ownership**: exactly one `unique_ptr` owns the object at a time, and when that `unique_ptr` is destroyed, it deletes the object (RAII, Part 4 §40). It is **move-only** — you cannot copy it (that would create two owners), but you can *transfer* ownership by moving (Part 4 §38). This is the smart pointer you should reach for **by default**; `shared_ptr` is for the rarer case of genuinely shared ownership.

```cpp
#include <memory>
std::unique_ptr<Widget> a = std::make_unique<Widget>(42);   // 'a' owns the Widget
// std::unique_ptr<Widget> b = a;      // ERROR: copy is deleted (would be two owners)
std::unique_ptr<Widget> b = std::move(a);   // OK: ownership TRANSFERRED to b; a is now nullptr
// using a now (a->...) would dereference null
```

### Zero overhead — it really is free

A crucial, interview-grade fact: **a `unique_ptr` with the default deleter is exactly the same size as a raw pointer** and compiles to the same code. There is no reference count, no allocation, no indirection — just a raw pointer whose destructor calls `delete`. The deleter (an empty type by default) is stored via the **empty base optimization**, costing zero bytes. So you get RAII safety for *free*; there is no performance reason to prefer a raw owning pointer.

```cpp
static_assert(sizeof(std::unique_ptr<int>) == sizeof(int*));   // true with default deleter
```

(With a *stateful* deleter — like a function pointer or a lambda with captures — the deleter must be stored, so the `unique_ptr` grows. §52.)

### The interface

```cpp
auto p = std::make_unique<Widget>();
p->method();          // operator-> : access members like a raw pointer
*p;                   // operator*  : dereference to the object
if (p) { }            // operator bool : true if it owns something (non-null)
Widget* raw = p.get();// get the raw pointer WITHOUT releasing ownership (for observing / C APIs)
p.reset();            // destroy the owned object, become null
p.reset(new Widget);  // destroy the old, take ownership of a new one
Widget* r = p.release();  // RELINQUISH ownership: return the raw pointer, become null.
                          // YOU are now responsible for deleting r. (Rarely needed.)
```

> **`get()` vs `release()` — a critical distinction:** `get()` returns the raw pointer but `unique_ptr` *still owns it* (use this to pass a non-owning observer to a function, or to a C API). `release()` *gives up* ownership — the `unique_ptr` becomes null and the caller must now delete it. Confusing these causes either double-frees (`delete`-ing a `get()` result) or leaks (ignoring a `release()` result).

### Arrays: `unique_ptr<T[]>`

There's a specialization for arrays that correctly uses `delete[]`:

```cpp
auto arr = std::make_unique<int[]>(100);   // owns int[100], uses delete[] automatically
arr[5] = 42;                               // operator[] is provided for the array form
// (but prefer std::vector for dynamic arrays — it also tracks size and can grow)
```

### The canonical use: factory functions and sink parameters

`unique_ptr` shines at expressing ownership *transfer* across function boundaries:

```cpp
// Factory: caller receives ownership, unambiguously.
std::unique_ptr<Connection> connect(const Config& cfg) {
    return std::make_unique<Connection>(cfg);   // move/elision out — caller owns it
}

// Sink: function takes ownership of the argument.
void store(std::unique_ptr<Widget> w);   // signature SAYS "I will own this"
store(std::move(myWidget));              // caller explicitly transfers ownership

// Observer: function just looks, doesn't own → take a raw pointer or reference.
void inspect(const Widget* w);           // "I observe, I do not own" (Part 5 intro)
inspect(myWidget.get());
```

The *signature alone* documents the ownership contract — a `unique_ptr<T>` parameter means "transferring ownership," a `T*`/`const T&` parameter means "just looking." This is self-documenting ownership, the central virtue of the part.

### `unique_ptr` replaced the broken `auto_ptr`

For historical context (you'll see it in old code): pre-C++11 had `std::auto_ptr`, which tried to express exclusive ownership but did it through *copy* operations that secretly transferred ownership — so copying an `auto_ptr` would *null out the source*, wreaking havoc in containers and function calls. It was deprecated in C++11 and removed in C++17. `unique_ptr` fixed it by being honestly *move-only* (made possible by C++11 move semantics, Part 4 §38). If you see `auto_ptr`, the code predates modern C++.

## Bad → Better → Best

**Bad** — raw owning pointer; unclear ownership, leak-prone:
```cpp
Widget* createWidget();        // does the caller own the result? Who deletes it? Unclear.
void use() { Widget* w = createWidget(); /* ...must remember to delete... */ }
```

**Better** — `unique_ptr` makes ownership explicit and automatic:
```cpp
std::unique_ptr<Widget> createWidget();   // caller clearly owns the result
void use() { auto w = createWidget(); }   // freed automatically at scope end
```

**Best** — distinguish own vs observe in every signature:
```cpp
std::unique_ptr<Widget> createWidget();      // produces ownership
void configure(Widget& w);                   // borrows (no ownership)
void take(std::unique_ptr<Widget> w);        // consumes ownership
void use() {
    auto w = createWidget();
    configure(*w);                           // borrow
    take(std::move(w));                      // hand off; w is now null
}
```

## Real-world relevance

- **`unique_ptr` is the default heap-ownership type** in modern codebases (LLVM, Chromium use it pervasively, often as the return type of factory functions and the storage in PImpl, Part 1 §6).
- **PImpl idiom** (compile-firewall, Part 1 §6) is typically implemented with `std::unique_ptr<Impl>`.
- **Polymorphic ownership**: `std::unique_ptr<Base>` owning a `Derived` is the standard way to hold a polymorphic object by value-like semantics (works *because* of the virtual destructor rule, Part 4 §36 / Part 6).
- **Factory patterns** across all of C++ return `unique_ptr` to transfer ownership cleanly.

## Interview relevance

#### Easy

- What ownership model does `unique_ptr` express? Why can't you copy it?
- What's the difference between `get()` and `release()`?

#### Medium

- Why is `unique_ptr` (with the default deleter) the same size as a raw pointer? What language feature makes the deleter free?
- How do you transfer ownership of a `unique_ptr` into a function, and how do you just let a function observe the object?

#### Hard

- Explain how `unique_ptr` parameter and return types make ownership self-documenting across an API. Then explain what was broken about the pre-C++11 `auto_ptr` and how `unique_ptr` + move semantics fixed it.

##### Output prediction question

```cpp
#include <iostream>
#include <memory>
int main() {
    auto p = std::make_unique<int>(10);
    auto q = std::move(p);                 // ownership transferred
    std::cout << (p == nullptr) << ' ';    // is p null now?
    std::cout << *q << ' ';
    q.reset();                             // destroy the int
    std::cout << (q == nullptr) << '\n';
}
```

**Expected output:**
```
1 10 1
```

**Reasoning.** `std::move(p)` transfers ownership to `q`, leaving `p` null → `p == nullptr` is `1` (true). `q` now owns the int, `*q` is `10`. `q.reset()` destroys the int and makes `q` null → `q == nullptr` is `1`. **Common mistake:** thinking `p` still points to the int after the move (it's been zeroed — moved-from `unique_ptr` is guaranteed null, stronger than the general "valid but unspecified" from Part 4 §38). **Interview tip:** moved-from `unique_ptr` is *specifically* null, which is why checking it after a move is safe and well-defined.

---

# 48. `std::make_unique` (and why it beats `new`)

## Concept overview

### What it is

`std::make_unique<T>(args...)` (C++14) constructs a `T` on the heap with the given arguments and returns a `std::unique_ptr<T>` owning it. It's the *preferred* way to create a `unique_ptr`.

```cpp
auto p = std::make_unique<Widget>(42, "name");   // == unique_ptr<Widget>(new Widget(42,"name"))
```

> **The famous C++11 gap (Part 1 §3):** C++11 shipped `make_shared` but *forgot* `make_unique`; it was added in C++14. So in C++11-only code you'll see `std::unique_ptr<T>(new T(...))` — that's the historical reason, not a stylistic choice.

### Why prefer `make_unique` over `unique_ptr<T>(new T)` — three real reasons

**1. No repeated type name (DRY).** Compare:
```cpp
std::unique_ptr<Widget> a(new Widget());     // "Widget" written twice
auto a = std::make_unique<Widget>();         // written once; less to get wrong
```

**2. Exception safety in function-argument expressions** — the subtle and important one. Consider calling a function with two arguments, one of which is a freshly-`new`ed object:
```cpp
void process(std::unique_ptr<Widget> w, int priority);
int computePriority();   // may throw

process(std::unique_ptr<Widget>(new Widget), computePriority());   // POTENTIAL LEAK (pre-C++17)
```
The danger: the compiler may evaluate the arguments in an *interleaved* order — it could (1) call `new Widget`, then (2) call `computePriority()`, then (3) construct the `unique_ptr`. If `computePriority()` *throws* between steps 1 and 3, the raw `Widget` from step 1 has been allocated but never wrapped in the `unique_ptr` → **leak**. `make_unique` closes the gap because the allocation and the `unique_ptr` construction happen together inside one function call:
```cpp
process(std::make_unique<Widget>(), computePriority());   // SAFE: no unmanaged raw pointer ever exists
```
(Note: C++17 tightened evaluation-order rules so each argument is fully evaluated before the next begins, which mitigates the *specific* interleaving above — but `make_unique` is still the right habit, and the reasoning is a perennial interview topic.)

**3. No raw `new` in your code at all.** This is the cultural payoff: if `make_unique`/`make_shared` are used everywhere, a code reviewer can treat *any* literal `new` as a red flag worth investigating. A grep for `new` should return almost nothing in modern application code.

### The one thing `make_unique` *can't* do

`make_unique` doesn't support **custom deleters** (§52) or initializing from an existing raw pointer — for those you construct the `unique_ptr` directly:
```cpp
auto fp = std::unique_ptr<FILE, decltype(&std::fclose)>(std::fopen("f","r"), &std::fclose);
```

## Bad → Better → Best

**Bad** — raw `new` in an argument list (potential leak) + repeated type:
```cpp
schedule(std::unique_ptr<Task>(new Task("backup")), getDeadline());   // leak risk + repetition
```

**Better** — `make_unique`, exception-safe and DRY:
```cpp
schedule(std::make_unique<Task>("backup"), getDeadline());
```

**Best** — `make_unique` everywhere; reserve direct construction only for custom deleters:
```cpp
auto task = std::make_unique<Task>("backup");
schedule(std::move(task), getDeadline());
// direct construction only when a custom deleter is genuinely needed (§52)
```

## Real-world relevance

- **"No naked `new`"** is a standard rule in modern style guides; `make_unique`/`make_shared` are how it's achieved.
- **The argument-evaluation leak** is a real bug that shipped in pre-C++17 code and is exactly the scenario `make_*` was designed to prevent (Herb Sutter and Scott Meyers both document it).

## Interview relevance

#### Easy

- Why prefer `make_unique` over `unique_ptr<T>(new T)`?
- Which standard introduced `make_unique`, and why not C++11?

#### Medium

- Explain the exception-safety reason for `make_unique` in a function-argument context.
- When *can't* you use `make_unique`?

#### Hard

- Walk through the interleaved-evaluation leak: `f(unique_ptr<T>(new T), mayThrow())`. Explain exactly when the leak occurs, why `make_unique` prevents it, and how C++17's evaluation-order changes affect the analysis.

##### Output prediction question

```cpp
#include <iostream>
#include <memory>
struct Tracked {
    static inline int live = 0;
    Tracked()  { ++live; }
    ~Tracked() { --live; }
};
int main() {
    {
        auto a = std::make_unique<Tracked>();
        auto b = std::make_unique<Tracked>();
        std::cout << Tracked::live << ' ';
        auto c = std::move(a);
        std::cout << Tracked::live << ' ';   // does moving change the count?
    }
    std::cout << Tracked::live << '\n';
}
```

**Expected output:**
```
2 2 0
```

**Reasoning.** Two `make_unique` calls create two `Tracked` objects → `live == 2` (first print). `std::move(a)` transfers ownership from `a` to `c` — **no object is created or destroyed**, just ownership moves — so `live` is still `2` (second print). At the block's `}`, `b` and `c` are destroyed (each owns a live object; `a` is null and owns nothing) → both `Tracked`s destroyed → `live == 0`. **Common mistake:** thinking the move creates or destroys an object. **Interview tip:** moving a `unique_ptr` transfers a pointer; it never touches the pointed-to object's lifetime.

---

# 49. `std::shared_ptr` and the Control Block

## Concept overview

### Shared ownership via reference counting

`std::shared_ptr<T>` expresses **shared ownership**: multiple `shared_ptr`s can own the same object, and the object is destroyed when the **last** one is destroyed or reset. It works by **reference counting** — a counter tracks how many owners exist; each copy increments it, each destruction decrements it, and reaching zero triggers deletion.

```cpp
auto a = std::make_shared<Widget>();   // Widget created, reference count = 1
{
    auto b = a;                        // COPY → count = 2 (both own the same Widget)
    std::cout << a.use_count();        // 2
}                                      // b destroyed → count = 1
                                       // a still alive → Widget NOT destroyed
// when a is destroyed → count = 0 → Widget deleted
```

> **Use `shared_ptr` only when ownership is *genuinely* shared** — when multiple independent parts of the program legitimately need to keep the object alive and no single one can be designated the owner. The default should be `unique_ptr` (§47); `shared_ptr` is heavier (it allocates and atomically counts) and over-using it muddies the ownership story. A common interview-grade opinion: "if you can't say *why* ownership is shared, it isn't — use `unique_ptr`."

### The control block — what makes `shared_ptr` work

A `shared_ptr` is **two pointers**: one to the managed object, and one to a separately-tracked **control block**. The control block holds the bookkeeping:

```
   shared_ptr a            shared_ptr b
 ┌──────────────┐        ┌──────────────┐
 │ ptr ─────────┼───┐    │ ptr ─────────┼───┐
 │ ctrl ────────┼─┐ │    │ ctrl ────────┼─┐ │
 └──────────────┘ │ │    └──────────────┘ │ │
                  │ └────────┬─────────────┘ │
                  │          ▼               │
                  │   ┌──────────────┐       ▼
                  └──►│ CONTROL BLOCK │   ┌────────────┐
                      │ strong count=2│   │   Widget    │  ← the managed object
                      │ weak count = 0│   │   (data)    │
                      │ deleter       │   └────────────┘
                      │ allocator     │
                      └──────────────┘
```

The control block contains:
- **Strong reference count** — number of `shared_ptr`s owning the object. At 0, the object is destroyed.
- **Weak reference count** — number of `weak_ptr`s (§51) observing it. The control block itself survives until *both* counts hit 0.
- **The deleter** (§52) — type-erased, so a custom deleter doesn't change the `shared_ptr<T>` type (unlike `unique_ptr`).
- **The allocator** — for the control block's own memory.

### Cost: bigger and atomic

`shared_ptr` is *not* free, and you should know why:
- **Size**: two pointers (object + control block), so `sizeof(shared_ptr<T>) == 2 * sizeof(void*)` — twice a raw pointer.
- **Atomic counting**: the reference count operations are **atomic** (thread-safe increments/decrements, Part 10), because two threads might copy/destroy `shared_ptr`s to the same object concurrently. Atomic operations are more expensive than plain increments — every copy and destruction of a `shared_ptr` pays this cost. (Hence: don't pass `shared_ptr` by value gratuitously; pass `const shared_ptr&` if you don't need to extend ownership, or just a raw `T*`/reference if you're only observing.)

### The thread-safety nuance everyone gets wrong

A precise statement, because this is *the* `shared_ptr` interview trap:

> **The reference count is thread-safe; the managed object is NOT.** Multiple threads can safely *copy and destroy* `shared_ptr`s to the same object simultaneously (the control block's atomic count handles it). But concurrent *access to the pointed-to object* (e.g., calling a mutating method from two threads) is **not** synchronized by `shared_ptr` — you need your own mutex (Part 10). Also, copying/reassigning *the same `shared_ptr` instance* from multiple threads is itself a data race (the instance's pointers aren't atomic unless you use `std::atomic<shared_ptr>`, C++20).

### The double-control-block bug

A dangerous mistake: constructing **two** `shared_ptr`s from the **same raw pointer** creates **two independent control blocks**, each thinking it's the sole owner → the object is deleted *twice* → UB.

```cpp
Widget* raw = new Widget;
std::shared_ptr<Widget> a(raw);   // control block #1, count 1
std::shared_ptr<Widget> b(raw);   // control block #2, count 1 — DISASTER
// when a and b both die, each deletes 'raw' → DOUBLE FREE
```
The fix: never build a `shared_ptr` from a raw pointer that another `shared_ptr` already owns. Use `make_shared` (§50), or *copy* an existing `shared_ptr` (which shares the *same* control block). This is also why `enable_shared_from_this` exists:

### `enable_shared_from_this`

If an object needs to hand out `shared_ptr`s to *itself* (e.g., to register callbacks), it can't just do `shared_ptr<This>(this)` — that would create a *second* control block (the bug above). Instead it inherits from `std::enable_shared_from_this<T>`, which lets it access the *existing* control block:

```cpp
class Session : public std::enable_shared_from_this<Session> {
public:
    void start() {
        auto self = shared_from_this();   // gets a shared_ptr sharing the EXISTING control block
        registerCallback([self]{ self->onComplete(); });   // keeps 'this' alive during the callback
    }
    void onComplete();
};
auto s = std::make_shared<Session>();   // MUST be owned by a shared_ptr before shared_from_this()
s->start();
```

> **The `shared_from_this` precondition:** the object must *already* be owned by a `shared_ptr` before you call `shared_from_this()`. Calling it on a stack object or before any `shared_ptr` owns it is UB (throws `std::bad_weak_ptr` in C++17). This pattern is everywhere in async networking code (Boost.Asio sessions) where an operation must keep its object alive until a callback fires.

## Bad → Better → Best

**Bad** — `shared_ptr` from a raw pointer twice (double control block), `shared_ptr` where `unique_ptr` would do:
```cpp
Widget* raw = new Widget;
std::shared_ptr<Widget> a(raw), b(raw);   // two control blocks → double free
std::shared_ptr<int> counter(new int(0)); // single-owner — should be unique_ptr
```

**Better** — single source of truth, copy to share:
```cpp
auto a = std::make_shared<Widget>();      // one control block
auto b = a;                               // shares the SAME control block (count 2)
```

**Best** — `unique_ptr` by default; `shared_ptr` only for true shared ownership; observe via raw/`const&`:
```cpp
auto resource = std::make_shared<Texture>();    // genuinely shared by many materials
void render(const std::shared_ptr<Texture>&);   // observe without bumping the atomic count
void useDirectly(const Texture&);                // observe via reference if no ownership needed
```

## Real-world relevance

- **Shared caches, observer graphs, and async callbacks** are the legitimate homes of `shared_ptr` — multiple subscribers keeping a resource alive.
- **`enable_shared_from_this`** is foundational in asynchronous I/O (Boost.Asio, networking libraries) to keep a connection object alive across asynchronous operations.
- **The atomic-count cost** is a real performance concern in hot paths; senior engineers avoid passing `shared_ptr` by value in tight loops and reach for `unique_ptr` or raw observers where ownership isn't shared.
- **`std::atomic<std::shared_ptr>`** (C++20) replaced the error-prone free-function atomic operations on `shared_ptr` for concurrent reassignment.

## Interview relevance

This is dense, high-value interview territory.

#### Easy

- How does `shared_ptr` know when to delete the object?
- How big is a `shared_ptr` compared to a raw pointer, and why?

#### Medium

- What's in the control block? Why does a custom deleter not change the `shared_ptr<T>` type (unlike `unique_ptr`)?
- Explain the thread-safety guarantee of `shared_ptr` precisely — what *is* and *isn't* thread-safe.

#### Hard

- Explain the double-control-block bug: why constructing two `shared_ptr`s from one raw pointer causes a double-free, and how `enable_shared_from_this` lets an object safely produce a `shared_ptr` to itself. State the precondition for `shared_from_this()`.

##### Output prediction question

```cpp
#include <iostream>
#include <memory>
int main() {
    auto a = std::make_shared<int>(7);
    std::cout << a.use_count() << ' ';     // (1)
    {
        auto b = a;
        auto c = a;
        std::cout << a.use_count() << ' ';  // (2)
        c.reset();
        std::cout << a.use_count() << ' ';  // (3)
    }
    std::cout << a.use_count() << '\n';     // (4)
}
```

**Expected output:**
```
1 3 2 1
```

**Reasoning.** (1) Only `a` owns the int → count 1. (2) `b` and `c` are copies sharing the same control block → count 3. (3) `c.reset()` releases `c`'s ownership → count 2. (4) At the block's `}`, `b` is destroyed (`c` was already reset) → count back to 1. The int is never deleted because `a` keeps it alive throughout. **Common mistake:** miscounting the reset or forgetting that copies share one control block. **Interview tip:** `use_count()` is the strong count; each copy +1, each destruction/reset −1, deletion at 0.

---

# 50. `std::make_shared` (and the `weak_ptr` caveat)

## Concept overview

### One allocation instead of two

`std::make_shared<T>(args...)` constructs the object *and* its control block in a **single heap allocation**, returning a `shared_ptr<T>`. Constructing a `shared_ptr` from a raw `new` requires **two** allocations — one for the object (your `new`) and one for the control block (`shared_ptr` allocates it separately).

```cpp
std::shared_ptr<Widget> a(new Widget);     // TWO allocations: Widget, then control block
auto b = std::make_shared<Widget>();       // ONE allocation: Widget + control block together
```

```
 new + shared_ptr ctor (2 allocations):       make_shared (1 allocation):
 ┌────────────┐   ┌──────────────┐            ┌─────────────────────────────┐
 │  Widget    │   │ control block │            │ control block │   Widget     │
 └────────────┘   └──────────────┘            └─────────────────────────────┘
   heap block A      heap block B                       one heap block
```

The benefits:
- **Performance**: one allocation instead of two — fewer trips to the allocator (which can lock and search, Part 2 §16).
- **Cache locality**: the control block and object are adjacent, so touching one warms the other.
- **Exception safety**: same argument as `make_unique` (§48) — no unmanaged raw pointer ever exists.
- **No naked `new`**: cultural consistency.

### The `weak_ptr` caveat — when *not* to use `make_shared`

Here's the subtlety that makes this its own chapter. Because `make_shared` puts the object *and* control block in **one** block, that block can only be freed when *both* the strong count *and* the weak count reach zero. Recall (§49) that the control block outlives the object — it must survive while `weak_ptr`s exist (to answer "is the object still alive?"). With `make_shared`:

> **The object's *memory* (not just the control block) is held hostage by lingering `weak_ptr`s.** When the strong count hits 0, the object's *destructor* runs — but its *storage* isn't reclaimed until the last `weak_ptr` also expires, because the storage is fused with the control block in one allocation.

So if you have a **large** object and **long-lived `weak_ptr`s** to it, `make_shared` keeps that large block of memory allocated long after the object is logically dead. With separate allocation (`new`), the object's memory frees immediately when the strong count hits 0; only the small control block lingers for the `weak_ptr`s.

| | `make_shared` | `shared_ptr(new T)` |
|---|---------------|---------------------|
| Allocations | **one** | two |
| Cache locality | better (fused) | worse (separate) |
| Object memory freed when | strong **and** weak count = 0 | strong count = 0 (control block lingers separately) |
| Custom deleter | **not supported** | supported |
| Default recommendation | **yes** | only when you need a custom deleter or want weak_ptrs to not pin a large object's memory |

> **The rule:** prefer `make_shared` (it's faster and safer) *unless* (a) you need a custom deleter (§52 — `make_shared` can't take one), or (b) the object is large *and* you expect `weak_ptr`s to outlive it significantly, in which case separate allocation lets the big object's memory free promptly.

## Bad → Better → Best

**Bad** — two allocations, naked `new`, exception-unsafe in arg lists:
```cpp
std::shared_ptr<Image> img(new Image(4096, 4096));   // two allocations, naked new
```

**Better** — `make_shared`, one allocation:
```cpp
auto img = std::make_shared<Image>(4096, 4096);
```

**Best** — `make_shared` by default; separate allocation only for the documented exceptions:
```cpp
auto small = std::make_shared<Node>();               // default: fast, safe
// custom deleter case → must construct directly (§52):
auto file = std::shared_ptr<FILE>(std::fopen("f","r"), &std::fclose);
// large object + long-lived weak_ptrs → separate allocation so memory frees with the object:
std::shared_ptr<HugeBuffer> big(new HugeBuffer);     // intentional, documented
```

## Real-world relevance

- **`make_shared` is the default** for creating `shared_ptr`s in production code, for the allocation/locality/safety wins.
- **The `weak_ptr` memory-retention caveat** is a genuine concern in cache implementations and observer systems that hold `weak_ptr`s to large objects — a subtle memory-bloat bug that surprises even experienced engineers.
- **The custom-deleter limitation** forces direct construction for RAII over C resources (§52).

## Interview relevance

#### Easy

- What's the main advantage of `make_shared` over `shared_ptr(new T)`?
- Can `make_shared` take a custom deleter?

#### Medium

- Why does `make_shared` use one allocation while `shared_ptr(new T)` uses two? What are the consequences for performance and cache locality?
- When would you deliberately *avoid* `make_shared`?

#### Hard

- Explain the `weak_ptr` memory-retention caveat of `make_shared`: why the object's *storage* (not just the control block) is held alive by lingering `weak_ptr`s, when this matters, and how separate allocation changes the picture.

##### Output prediction question

```cpp
#include <iostream>
#include <memory>
struct Big {
    char data[1024];
    ~Big() { std::cout << "~Big "; }
};
int main() {
    std::weak_ptr<Big> w;
    {
        auto sp = std::make_shared<Big>();
        w = sp;
        std::cout << "in scope: expired=" << w.expired() << ' ';
    }   // sp destroyed here
    std::cout << "after scope: expired=" << w.expired() << '\n';
}
```

**Expected output:**
```
in scope: expired=0 ~Big after scope: expired=1
```

**Reasoning.** Inside the block, `sp` owns the `Big`; `w` is a weak observer, so `w.expired()` is `0` (false — object alive). At the block's `}`, `sp` is destroyed → strong count hits 0 → `Big`'s **destructor runs** (`~Big`) even though `w` still exists. After the scope, `w.expired()` is `1` (the object is gone). **The make_shared subtlety (not visible in output):** the 1024-byte storage block isn't *deallocated* until `w` is also destroyed (end of `main`), because make_shared fused the object and control block — but the *object* is correctly destroyed at strong-count-zero. **Interview tip:** distinguish "object destroyed" (at strong count 0) from "memory deallocated" (at strong+weak count 0, and with make_shared they're the same block).

---

# 51. `std::weak_ptr` (breaking cycles)

## Concept overview

### The problem: cyclic references leak

Reference counting has one fatal flaw: **cycles**. If object A holds a `shared_ptr` to B, and B holds a `shared_ptr` back to A, then each keeps the other's count at ≥ 1 *forever* — even when nothing else references either. Their counts never reach 0, their destructors never run, and the memory **leaks**. This is the Achilles' heel of reference counting (and why garbage collectors, which trace reachability, don't have it).

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::shared_ptr<Node> prev;   // ← back-pointer creates a cycle
    ~Node() { std::cout << "~Node\n"; }
};
auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;    // b's count = 2 (b, and a->next)
b->prev = a;    // a's count = 2 (a, and b->prev)
// when a and b go out of scope: a's count → 1 (b->prev still holds it),
//                               b's count → 1 (a->next still holds it)
// NEITHER reaches 0 → NEITHER destructor runs → LEAK. (No "~Node" prints.)
```

### The solution: `weak_ptr` observes without owning

`std::weak_ptr<T>` is a **non-owning** reference to an object managed by `shared_ptr`. It does **not** increment the strong count, so it doesn't keep the object alive. To use the object, you must "upgrade" the `weak_ptr` to a `shared_ptr` via `lock()`, which gives you a valid `shared_ptr` if the object is still alive, or a null one if it's been destroyed.

```cpp
struct Node {
    std::shared_ptr<Node> next;
    std::weak_ptr<Node>   prev;   // ← weak: observes, doesn't own → NO cycle
    ~Node() { std::cout << "~Node\n"; }
};
auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;    // b's STRONG count = 2
b->prev = a;    // a's strong count stays 1 (weak_ptr doesn't bump it)
// when a and b go out of scope: a's count → 0 → a destroyed → a->next released
//                               → b's count → 0 → b destroyed. Both "~Node" print. NO leak.
```

```
 Cycle with two shared_ptrs (LEAK):        Broken with weak_ptr (no leak):
   A ──shared──► B                            A ──shared──► B
   A ◄──shared── B   (counts stuck at 1)      A ◄──weak──── B   (A's count can reach 0)
```

### The `weak_ptr` interface

```cpp
std::weak_ptr<Widget> w = somSharedPtr;   // observe (no strong-count change)
if (auto sp = w.lock()) {                 // lock() → shared_ptr (null if object gone)
    sp->use();                            // safe: while sp lives, the object is guaranteed alive
}                                         // sp released → back to weak observation
bool gone = w.expired();                  // true if the object has been destroyed
long n = w.use_count();                   // the object's STRONG count (0 if expired)
```

> **Why `lock()` and not just dereference?** Because between checking "is it alive?" and "use it," another thread could destroy the object. `lock()` atomically does "if alive, give me a strong reference that keeps it alive while I use it." This is the thread-safe, race-free way to access a possibly-expired object — you either get a `shared_ptr` that *guarantees* the object stays alive for as long as you hold it, or you get null. Checking `expired()` then dereferencing separately is a race (the object could die in between).

### The canonical use cases

1. **Breaking ownership cycles**: parent→child via `shared_ptr` (parent owns children), child→parent via `weak_ptr` (child observes parent without owning it). Trees, graphs, doubly-linked structures.
2. **Caches**: a cache holds `weak_ptr`s so it doesn't keep entries alive itself — entries live only as long as *real* owners hold them; the cache `lock()`s to retrieve, and naturally drops expired entries.
3. **The observer pattern**: subjects hold `weak_ptr`s to observers so a destroyed observer doesn't leak or get a dangling callback — `lock()` returns null and the observer is skipped/removed.

## Bad → Better → Best

**Bad** — `shared_ptr` both directions → cyclic leak:
```cpp
struct Widget { std::shared_ptr<Widget> partner; };   // mutual ownership → leak
```

**Better** — one direction `weak`:
```cpp
struct Widget {
    std::shared_ptr<Widget> owns;     // owning link
    std::weak_ptr<Widget>   observes; // non-owning back-link → no cycle
};
```

**Best** — model ownership deliberately; observers use `weak_ptr` + `lock()`:
```cpp
class Subject {
    std::vector<std::weak_ptr<Observer>> observers_;   // observe, don't own
public:
    void notify() {
        for (auto& w : observers_)
            if (auto obs = w.lock())   // skip expired observers automatically
                obs->onEvent();
    }
};
```

## Real-world relevance

- **Cyclic-reference leaks** are a top real-world `shared_ptr` pitfall — any bidirectional relationship (parent/child, node/neighbor, subject/observer) risks one if both sides own.
- **`weak_ptr`-based caches** are standard in resource managers (texture/asset caches in game engines load on demand and let assets die when unused).
- **Async observer/callback systems** use `weak_ptr` so a destroyed listener can't be invoked (the `lock()` returns null) — preventing use-after-free in event-driven code.

## Interview relevance

#### Easy

- What problem does `weak_ptr` solve? Does it affect the reference count?
- How do you access the object a `weak_ptr` observes?

#### Medium

- Show a cyclic-reference leak with two `shared_ptr`s and fix it with `weak_ptr`. Explain why the counts never reach zero in the broken version.
- Why use `lock()` instead of checking `expired()` and then dereferencing?

#### Hard

- Explain why reference counting (and thus `shared_ptr`) cannot reclaim cycles, contrast with tracing garbage collection, and design a parent/child tree where ownership and observation are split correctly between `shared_ptr` and `weak_ptr`. Address the thread-safety of accessing a possibly-expired object.

##### Output prediction question

```cpp
#include <iostream>
#include <memory>
struct Node {
    int id;
    std::shared_ptr<Node> next;
    std::weak_ptr<Node>   prev;
    Node(int i) : id(i) {}
    ~Node() { std::cout << "~" << id << ' '; }
};
int main() {
    auto a = std::make_shared<Node>(1);
    auto b = std::make_shared<Node>(2);
    a->next = b;
    b->prev = a;
    std::cout << "a strong=" << a.use_count() << " b strong=" << b.use_count() << '\n';
}
```

**Expected output:**
```
a strong=1 b strong=2
~1 ~2 
```

**Reasoning.** `a`'s strong count is 1 — only the local `a` owns it; `b->prev` is a `weak_ptr` and doesn't count. `b`'s strong count is 2 — the local `b` *and* `a->next` (a `shared_ptr`) own it. At `main`'s end: `b` (local) is destroyed first (reverse order, Part 4 §41) → b's count drops to 1 (`a->next` still holds it). Then `a` is destroyed → a's count → 0 → `~1` runs, which destroys `a->next` → b's count → 0 → `~2` runs. Both destructors fire — **no leak**. **Common mistake:** thinking the `weak_ptr` back-link still causes a leak (it doesn't — that's the whole point). **Interview tip:** count only the *strong* (shared) references; weak ones never pin the object.

---

# 52. Custom Deleters

## Concept overview

### Why smart pointers need custom deleters

Smart pointers manage *resources*, and not all resources are freed with `delete`. A `FILE*` is closed with `fclose`, a socket with `close`, a C-library handle with its own free function, a memory-mapped region with `munmap`. A **custom deleter** lets a smart pointer apply RAII (Part 4 §40) to *any* resource, not just `new`-ed objects — turning the smart pointer into a universal RAII wrapper.

```cpp
// RAII over a C FILE* using unique_ptr with a custom deleter:
auto closer = [](std::FILE* f) { if (f) std::fclose(f); };
std::unique_ptr<std::FILE, decltype(closer)> file(std::fopen("data.txt", "r"), closer);
// when 'file' goes out of scope, 'closer' runs fclose — automatically, exception-safe.
```

### The key difference: `unique_ptr` vs `shared_ptr` deleters

This is a frequently-tested distinction rooted in §47 and §49:

**`unique_ptr`'s deleter is part of its type** — `unique_ptr<T, Deleter>`. The deleter type is a template parameter, so two `unique_ptr<FILE, ...>` with different deleters are *different types*. A stateless deleter (empty lambda/struct) adds zero size (empty base optimization); a stateful one (function pointer, capturing lambda) grows the `unique_ptr`.

```cpp
std::unique_ptr<int, void(*)(int*)> p1(...);          // deleter is a function pointer → p1 is bigger
std::unique_ptr<int, MyEmptyDeleter> p2(...);         // empty deleter → p2 is pointer-sized (EBO)
```

**`shared_ptr`'s deleter is type-erased in the control block** — `shared_ptr<T>` is *always* the same type regardless of deleter. The deleter is stored in the control block (§49) and called when the count hits zero. This means you can put `shared_ptr<FILE>` in a `vector<shared_ptr<FILE>>` even if each has a different deleter — they're all `shared_ptr<FILE>`.

```cpp
std::shared_ptr<std::FILE> f(std::fopen("x", "r"), &std::fclose);   // deleter hidden in control block
std::vector<std::shared_ptr<std::FILE>> files;                       // all same type — works
files.push_back(f);
```

| | `unique_ptr` deleter | `shared_ptr` deleter |
|---|----------------------|----------------------|
| Part of the type? | **yes** (`unique_ptr<T, D>`) | **no** (type-erased in control block) |
| Affects sizeof | yes (unless stateless via EBO) | no (always 2 pointers) |
| Can mix in a container | no (different types) | **yes** (same `shared_ptr<T>`) |
| Specified | template parameter | constructor argument |
| `make_unique`/`make_shared` support it | no | no |

> **The trade-off:** `unique_ptr`'s type-embedded deleter is *zero-overhead* when stateless (the common case) but rigid; `shared_ptr`'s type-erased deleter is *flexible* (uniform type, mixable) but always costs the control-block indirection. Neither `make_unique` nor `make_shared` supports custom deleters, which is why custom-deleter smart pointers are constructed directly (§48, §50).

### A reusable RAII handle

For a clean, named type, wrap the deleter in a struct:

```cpp
struct FileCloser { void operator()(std::FILE* f) const { if (f) std::fclose(f); } };
using FilePtr = std::unique_ptr<std::FILE, FileCloser>;   // a clean, named RAII file handle

FilePtr open(const char* path) { return FilePtr(std::fopen(path, "r")); }
// usage:
auto f = open("config.txt");
if (f) { /* read from f.get() */ }   // closed automatically on scope exit
```

`FileCloser` is an empty struct, so `FilePtr` is exactly pointer-sized (EBO) — zero-overhead RAII over a C resource.

## Bad → Better → Best

**Bad** — manual `fopen`/`fclose`, leaks the file on exceptions:
```cpp
void read() {
    std::FILE* f = std::fopen("data", "r");
    parse(f);                  // throws → fclose never runs → file handle leaked
    std::fclose(f);
}
```

**Better** — `unique_ptr` with a deleter, exception-safe:
```cpp
void read() {
    auto closer = [](std::FILE* f){ if (f) std::fclose(f); };
    std::unique_ptr<std::FILE, decltype(closer)> f(std::fopen("data", "r"), closer);
    parse(f.get());            // file closed on any exit
}
```

**Best** — a named, reusable, zero-overhead RAII handle:
```cpp
struct FileCloser { void operator()(std::FILE* f) const noexcept { if (f) std::fclose(f); } };
using FilePtr = std::unique_ptr<std::FILE, FileCloser>;
void read() {
    FilePtr f(std::fopen("data", "r"));
    parse(f.get());
}
```

## Real-world relevance

- **Wrapping C libraries** is the dominant use: OpenSSL contexts, SQLite handles, OS handles, GPU resources — all get `unique_ptr`/`shared_ptr` with custom deleters for RAII.
- **`shared_ptr`'s type-erased deleter** enables heterogeneous containers of resources and is why `shared_ptr<void>` (with a deleter) can manage *any* resource type-erased — used in some plugin and scripting bridges.
- **Zero-overhead RAII handles** (stateless-deleter `unique_ptr`) are the idiomatic modern replacement for hand-written resource-wrapper classes (the Part 4 §39 Rule-of-Five wrappers).

## Interview relevance

#### Easy

- Why would a smart pointer need a custom deleter?
- Can you use `make_unique`/`make_shared` with a custom deleter?

#### Medium

- How does the deleter differ between `unique_ptr` and `shared_ptr` regarding the *type*? What are the consequences for storing them in containers?
- Why is a `unique_ptr` with a stateless custom deleter still pointer-sized?

#### Hard

- Compare the type-embedded (`unique_ptr`) vs type-erased (`shared_ptr`) deleter designs across size, flexibility, and container-uniformity, and explain the trade-off each makes. Then write a zero-overhead RAII wrapper for a C resource using a stateless deleter.

##### Output prediction question

```cpp
#include <iostream>
#include <memory>
struct Counter { int closes = 0; };
int main() {
    Counter c;
    auto deleter = [&c](int* p) { ++c.closes; delete p; };
    {
        std::unique_ptr<int, decltype(deleter)> a(new int(1), deleter);
        std::unique_ptr<int, decltype(deleter)> b(new int(2), deleter);
    }   // both destroyed here
    std::cout << "closes=" << c.closes << '\n';
}
```

**Expected output:**
```
closes=2
```

**Reasoning.** Each `unique_ptr` owns an `int` and a copy of the capturing `deleter` (which references `c`). At the block's `}`, `b` then `a` are destroyed (reverse order); each runs the deleter, incrementing `c.closes` and `delete`-ing its int. Two destructions → `closes == 2`. **Note:** the capturing lambda makes the deleter *stateful*, so each `unique_ptr` is larger than a raw pointer (it stores the deleter). **Interview tip:** the deleter runs exactly once per owned object, at the moment the owning smart pointer is destroyed or reset — that's RAII applied through a custom release function.

---

# 53. Allocators & Memory Pools

## Concept overview

### Why allocators exist

Every STL container (Part 9) needs memory, and by default it gets it from `new`/`delete` (via `std::allocator`). But sometimes the general-purpose allocator is *wrong* for the job:

- **Performance**: the global allocator searches free lists, may lock (thread contention), and fragments (Part 2 §16). A container that allocates millions of small nodes (`std::map`, `std::list`) pays this repeatedly.
- **Determinism**: real-time systems (audio, embedded, robotics) cannot tolerate the unpredictable latency of a general allocator — they need bounded, predictable allocation.
- **Special memory**: shared memory, GPU memory, NUMA-local memory, memory-mapped regions — none of which `new` knows about.
- **Locality**: keeping a container's nodes adjacent in memory improves cache behavior.

An **allocator** is a pluggable policy that controls *where and how* a container gets memory. Containers are templated on it (`std::vector<T, Allocator>`), so you can swap the strategy without changing the container.

### The classic allocator model (and its pain)

The pre-C++11 allocator interface was notoriously awkward — it required `rebind`, `construct`/`destroy`, and a tangle of typedefs, making custom allocators hard to write correctly. C++11 simplified this with `std::allocator_traits`, which provides sensible defaults so a minimal allocator only needs `allocate`, `deallocate`, and a `value_type`:

```cpp
template <class T>
struct MyAllocator {
    using value_type = T;
    MyAllocator() = default;
    template <class U> MyAllocator(const MyAllocator<U>&) {}
    T* allocate(std::size_t n) { return static_cast<T*>(::operator new(n * sizeof(T))); }
    void deallocate(T* p, std::size_t) noexcept { ::operator delete(p); }
};
std::vector<int, MyAllocator<int>> v;   // a vector that uses MyAllocator
```

But there's a fundamental annoyance: **the allocator is part of the container's type**. `std::vector<int>` and `std::vector<int, MyAllocator<int>>` are *different types* — you can't pass one where the other is expected. This rigidity motivated the C++17 redesign.

### C++17 PMR — polymorphic memory resources

`std::pmr` (polymorphic memory resource) decouples the *allocation strategy* from the *container type* using runtime polymorphism. A `std::pmr::vector<int>` uses a `std::pmr::memory_resource*` chosen at *runtime* — so all `pmr::vector<int>` are the *same type* regardless of their allocation strategy. You get pluggable allocation without the type explosion:

```cpp
#include <memory_resource>
#include <vector>

char buffer[1 << 20];                                       // 1 MB stack/static buffer
std::pmr::monotonic_buffer_resource pool{buffer, sizeof(buffer)};   // allocate FROM the buffer
std::pmr::vector<int> v{&pool};                             // this vector allocates from 'pool'
v.reserve(1000);                                            // grabs memory from 'buffer', not the heap
// no individual deallocations — monotonic_buffer_resource frees EVERYTHING at once when destroyed
```

The standard provides several memory resources:
- **`monotonic_buffer_resource`**: allocate-only, never frees individual blocks; releases everything at once on destruction. Blazingly fast (just bump a pointer) — perfect for per-request/per-frame allocation.
- **`unsynchronized_pool_resource` / `synchronized_pool_resource`**: pool allocators that recycle fixed-size blocks (the latter is thread-safe).
- **`new_delete_resource()`**: the default, wraps `new`/`delete`.
- **`null_memory_resource()`**: throws on any allocation (for asserting "no heap allocation here").

### Memory pools / arenas — the core idea

A **memory pool** (or **arena**) is the pattern underneath much of this: allocate one large block up front, then hand out pieces from it with trivial bookkeeping (often just a bump pointer), and free the whole block at once. It wins because:
- **Allocation is O(1)** with no search (bump a pointer).
- **No per-object deallocation** (free everything together) — ideal when objects share a lifetime (all freed at end of a request, frame, or parse).
- **No fragmentation** within the arena.
- **Cache-friendly** (objects are contiguous).

This is exactly what `monotonic_buffer_resource` implements, and it's the pattern behind per-request allocators in web servers, per-frame allocators in games, and per-parse allocators in compilers/JSON parsers.

```
 Arena (one big block); allocation just bumps a pointer:
 ┌──────────────────────────────────────────────────────┐
 │ [obj1][obj2][obj3][........ free .........]            │
 └──────────────────────────────────────────────────────┘
            ▲ bump pointer moves right on each allocate
   On reset/destroy: the whole arena is freed in one operation — no per-object work.
```

## Bad → Better → Best

**Bad** — millions of small heap allocations through the global allocator in a hot path:
```cpp
std::vector<int> tmp;          // default allocator
for (auto& request : requests)
    process(request, tmp);     // repeated heap traffic, fragmentation, lock contention
```

**Better** — reserve to cut reallocations (Part 9), reducing allocator trips:
```cpp
std::vector<int> tmp;
tmp.reserve(maxSize);          // one allocation instead of many growth reallocations
```

**Best** — a per-iteration arena via PMR (zero heap allocations in the loop):
```cpp
#include <memory_resource>
char scratch[64 * 1024];
for (auto& request : requests) {
    std::pmr::monotonic_buffer_resource arena{scratch, sizeof(scratch)};
    std::pmr::vector<int> tmp{&arena};       // allocates from 'scratch' — no heap, no locks
    process(request, tmp);
}   // arena reset each iteration; everything reclaimed instantly
```

## Real-world relevance

- **Game engines** use per-frame arena allocators so all temporary allocations of a frame are wiped in one operation at frame end — eliminating per-object frees and fragmentation in the hot loop.
- **Web servers / RPC frameworks** use per-request arenas (Google's Protocol Buffers has an arena allocator) so an entire request's allocations free together when the request completes.
- **Compilers/parsers** (Clang's `BumpPtrAllocator`) allocate AST nodes from arenas — they all share the compilation's lifetime.
- **HFT / real-time** systems use pool allocators to make allocation latency deterministic and lock-free.
- **`std::pmr`** brought these patterns into the standard library, making composable custom allocation far more accessible than the old allocator model.

## Interview relevance

#### Easy

- Why would you use a custom allocator instead of the default `new`/`delete`?
- What is a memory pool / arena, and why is allocation from it fast?

#### Medium

- What problem does C++17 `std::pmr` solve compared to the classic allocator model? (Type rigidity.)
- What is a `monotonic_buffer_resource` good for, and what's its key limitation?

#### Hard

- Explain why the classic STL allocator being part of the container's type is a problem, and how `std::pmr`'s runtime-polymorphic memory resources fix it. Then describe an arena/bump allocator: its allocation strategy, why it's O(1), why it doesn't free individual objects, and a real domain where this trade-off is ideal.

##### Output prediction question (conceptual)

```cpp
#include <memory_resource>
#include <vector>
#include <iostream>
int main() {
    std::pmr::vector<int> a;                                  // uses default resource (new/delete)
    char buf[1024];
    std::pmr::monotonic_buffer_resource pool{buf, sizeof(buf)};
    std::pmr::vector<int> b{&pool};                           // uses the buffer
    std::cout << std::boolalpha
              << (typeid(a) == typeid(b)) << '\n';            // same type?
}
```

**Expected output:**
```
true
```

**Reasoning.** Both `a` and `b` are `std::pmr::vector<int>` — the *same type* — even though `a` allocates from the default `new`/`delete` resource and `b` allocates from a `monotonic_buffer_resource`. That's the entire point of PMR: the allocation strategy is chosen at *runtime* (via a `memory_resource*`), not baked into the type. With the classic model, `std::vector<int>` and `std::vector<int, PoolAllocator<int>>` would be *different* types and `typeid` would differ. **Interview tip:** PMR trades a small runtime indirection (virtual calls on the memory resource) for type uniformity and composability — the opposite trade-off from the zero-overhead-but-rigid classic allocator.

---

# 54. Alignment

## Concept overview

### What alignment is (recap from Part 2 §15, completed)

Every type has an **alignment requirement**: its address must be a multiple of `alignof(T)`. This exists because hardware accesses memory most efficiently (sometimes *only* correctly) at aligned addresses — a 4-byte `int` wants a 4-byte-aligned address; an 8-byte `double` wants 8-byte alignment. The compiler inserts padding (Part 2 §15) to satisfy this. `alignof(T)` queries it; `alignas(N)` forces it.

```cpp
alignof(int);          // typically 4
alignof(double);       // typically 8
struct alignas(16) Vec4 { float x, y, z, w; };   // forced 16-byte alignment (for SIMD)
alignof(Vec4);         // 16
```

### Over-aligned types

Some types need alignment *stronger* than the platform's default maximum (`alignof(std::max_align_t)`, usually 16). These are **over-aligned types**:
- **SIMD types**: `__m256` (AVX) needs 32-byte alignment; `__m512` needs 64.
- **Cache-line alignment**: 64 bytes on most modern CPUs (to control false sharing, below).

The problem historically: plain `new` only guaranteed alignment up to `max_align_t`, so `new Vec4_aligned_to_32` could return *under-aligned* memory → UB on SIMD loads. **C++17 fixed this**: `new` now respects over-alignment by calling an aligned `operator new(size_t, std::align_val_t)`:

```cpp
struct alignas(32) Avx { float data[8]; };
Avx* p = new Avx;       // C++17: correctly 32-byte aligned (pre-C++17: possibly under-aligned → UB)
```

For raw aligned allocation: `std::aligned_alloc(alignment, size)` (C++17, from `<cstdlib>`) or `operator new(size, std::align_val_t{N})`.

### False sharing — alignment as a concurrency tool

Here's where alignment becomes a *performance* weapon (full context in Part 10). CPUs move memory in **cache lines** (typically 64 bytes). If two threads write to two *different* variables that happen to sit on the *same* cache line, the hardware's cache-coherency protocol forces the line to bounce between the cores' caches on every write — even though the variables are logically independent. This is **false sharing**, and it can slow a multithreaded program by an order of magnitude.

```cpp
// BAD: counters likely share a cache line → false sharing kills performance
struct Counters { std::atomic<long> a; std::atomic<long> b; };   // a and b within 64 bytes

// GOOD: force each onto its own cache line
struct Counters {
    alignas(64) std::atomic<long> a;     // own cache line
    alignas(64) std::atomic<long> b;     // own cache line — no false sharing
};
```

C++17 added `std::hardware_destructive_interference_size` (the cache-line size to *separate* by, to avoid false sharing) and `std::hardware_constructive_interference_size` (the size to *keep within*, to share a line on purpose), in `<new>`:

```cpp
#include <new>
struct Counters {
    alignas(std::hardware_destructive_interference_size) std::atomic<long> a;
    alignas(std::hardware_destructive_interference_size) std::atomic<long> b;
};
```

```
 False sharing (BAD):                       Padded (GOOD):
 cache line (64B): [a][b][.....]            line 1: [a][...pad...]
   thread1 writes a, thread2 writes b        line 2: [b][...pad...]
   → line bounces between cores              → independent; no bouncing
```

> **The trade-off:** `alignas(64)` padding *wastes memory* (each counter now occupies a full cache line). You apply it surgically to *concurrently-written* hot fields, not everywhere — it's a targeted fix for a measured false-sharing problem (the profiler shows cache-coherency stalls), not a default.

## Bad → Better → Best

**Bad** — over-aligned SIMD type allocated with pre-C++17 assumptions; concurrent counters falsely sharing:
```cpp
struct alignas(32) Mat { float m[8]; };
void* raw = std::malloc(sizeof(Mat));   // malloc only guarantees max_align_t → maybe under-aligned → UB
```

**Better** — let C++17 aligned `new` handle over-alignment:
```cpp
struct alignas(32) Mat { float m[8]; };
auto p = std::make_unique<Mat>();       // C++17: correctly 32-byte aligned
```

**Best** — pad concurrently-written data to cache lines using the standard constant:
```cpp
#include <new>
struct Stats {
    alignas(std::hardware_destructive_interference_size) std::atomic<long> hits{0};
    alignas(std::hardware_destructive_interference_size) std::atomic<long> misses{0};
};
```

## Real-world relevance

- **SIMD code** (graphics, signal processing, ML kernels) requires aligned data for vectorized loads/stores; misalignment is a correctness *and* performance issue.
- **False-sharing elimination** via cache-line padding is a standard optimization in high-performance concurrent data structures (lock-free queues, per-thread counters, thread pools — Part 10).
- **C++17 aligned `new`** removed a long-standing footgun where over-aligned heap objects were silently under-aligned.

## Interview relevance

#### Easy

- What is alignment, and what does `alignas(N)` do?
- What is an over-aligned type? Give an example.

#### Medium

- What problem did C++17 solve regarding `new` and over-aligned types?
- What is false sharing, and how does `alignas(64)` fix it?

#### Hard

- Explain false sharing from the cache-coherency level: why two independent variables on one cache line cause cross-core traffic, how cache-line-aligning each fixes it, what `std::hardware_destructive_interference_size` is, and the memory trade-off the fix imposes.

##### Output prediction question

```cpp
#include <iostream>
struct alignas(16) A { char c; };          // forced 16-byte alignment
struct B { char c; double d; char e; };
int main() {
    std::cout << sizeof(A) << ' ' << alignof(A) << ' '
              << sizeof(B) << ' ' << alignof(B) << '\n';
}
```

**Expected output (typical 64-bit):**
```
16 16 24 8
```

**Reasoning.** `A`: `alignas(16)` forces both alignment 16 *and* size to be a multiple of the alignment (so arrays stay aligned) → `sizeof(A) == 16`, `alignof(A) == 16`, even though it holds one `char`. `B`: `c` at offset 0, 7 bytes padding so `d` (alignof 8) lands at offset 8, `d` occupies 8–15, `e` at 16, then 7 bytes trailing padding so size is a multiple of 8 → `sizeof(B) == 24`, `alignof(B) == 8` (the largest member alignment). **Common mistake:** answering `sizeof(A)==1` (forgetting that `alignas` rounds size up too) or miscounting B's padding. **Interview tip:** `alignas` sets alignment *and* forces size to a multiple of it; a struct's alignment is the max of its members' alignments (unless overridden).

---

# 55. Part 5 Cheat Sheet

### Ownership in the type

| Type | Means | Copyable? | Size |
|------|-------|-----------|------|
| `unique_ptr<T>` | one owner | move-only | == raw ptr (default deleter) |
| `shared_ptr<T>` | shared owners (ref-counted) | yes (atomic) | 2 pointers |
| `weak_ptr<T>` | observer, no ownership | yes | 2 pointers |
| raw `T*` / `T&` | observe, **not** responsible for delete | — | 1 pointer |

### `new`/`delete`

- `new` = allocate (`operator new`) **+** construct. `delete` = destruct **+** deallocate. `new` throws `bad_alloc` (use `new(std::nothrow)` for null-on-fail).
- Match `new`/`delete` and `new[]`/`delete[]` — mismatch = UB (array cookie). Never mix `new`/`free` or `malloc`/`delete`.
- Placement `new (ptr) T(...)` constructs only → call `p->~T()` manually, never `delete`.
- **Don't write naked `new`/`delete`** — use `make_unique`/`make_shared`.

### `unique_ptr`

- Default; move-only; zero-overhead (EBO deleter). `get()` (observe, still owns) vs `release()` (give up ownership). `reset()`, `*`, `->`, `bool`. `unique_ptr<T[]>` for arrays. Signatures self-document ownership.

### `make_unique` (C++14) / `make_shared` (C++11)

- Prefer over `ptr(new T)`: DRY, exception-safe in arg lists, no naked `new`. **`make_shared` = one allocation** (object + control block fused) → faster, cache-local.
- Neither supports **custom deleters** → construct directly for those.
- `make_shared` caveat: lingering `weak_ptr`s keep the *whole block* (object storage + control block) allocated until weak count hits 0.

### `shared_ptr` & control block

- Control block holds **strong count, weak count, deleter (type-erased), allocator**. Object freed at strong=0; control block survives until strong=0 **and** weak=0.
- **Counts are atomic (thread-safe); the object is NOT** — synchronize object access yourself.
- **Double-control-block bug**: two `shared_ptr`s from one raw pointer → double free. Copy a `shared_ptr` (shares the block) or use `make_shared`. `enable_shared_from_this` + `shared_from_this()` to make a `shared_ptr` to `this` (object must already be `shared_ptr`-owned).

### `weak_ptr`

- Breaks **cyclic references** (ref counting can't reclaim cycles). Doesn't bump the strong count. `lock()` → `shared_ptr` (null if expired) — the race-free way to access. `expired()`. Use for parent back-pointers, caches, observers.

### Custom deleters

- `unique_ptr<T, D>`: deleter is part of the **type** (zero-size if stateless via EBO; bigger if stateful). `shared_ptr<T>`: deleter **type-erased** in control block → same type regardless, mixable in containers.

### Allocators & pools

- Default `std::allocator` = `new`/`delete`. Custom allocators for performance, determinism, special memory, locality. Classic model: allocator is part of the container **type** (rigid). **C++17 `std::pmr`**: runtime-polymorphic `memory_resource` → `pmr::vector<int>` is one type regardless of strategy. `monotonic_buffer_resource` = bump-pointer arena (O(1) alloc, frees all at once). Used for per-frame/per-request/per-parse allocation.

### Alignment

- `alignof(T)` / `alignas(N)`. Over-aligned types (SIMD 32/64B). **C++17**: `new` respects over-alignment (was UB-prone before). **False sharing**: independent vars on one 64B cache line → cross-core thrashing; fix with `alignas(std::hardware_destructive_interference_size)` (costs memory; apply surgically).

### Frequently forgotten facts

- `unique_ptr` with default deleter is pointer-sized; `shared_ptr` is always two pointers.
- Moved-from `unique_ptr` is *specifically null* (stronger than the general moved-from guarantee).
- `shared_ptr`'s atomic count is thread-safe; the object is not.
- `make_shared` can't take a custom deleter; `make_*` reasoning prevents the arg-list leak.
- Cycles of `shared_ptr` leak — break them with `weak_ptr`.
- Reference counting (shared_ptr) ≠ garbage collection: it can't reclaim cycles.

---

# 56. Sources & Further Reading

### Primary / authoritative

- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **R** (resource management) — R.10–R.11 (avoid `malloc`/`new`), R.20–R.24 (`unique_ptr`/`shared_ptr`/`weak_ptr` and when to use each), R.30 (take smart pointers as parameters only to express lifetime), R.37 (don't pass a pointer from an aliased smart pointer).
- **Scott Meyers**, *Effective Modern C++* — **Items 18–22** are the definitive smart-pointer treatment: 18 (`unique_ptr`), 19 (`shared_ptr`), 20 (`weak_ptr`), 21 (`make_unique`/`make_shared`, including the exception-safety and single-allocation arguments), 22 (PImpl with `unique_ptr`).
- **cppreference.com**: `.../memory/unique_ptr`, `.../memory/shared_ptr`, `.../memory/weak_ptr`, `.../memory/make_unique`, `.../memory/make_shared`, `.../memory/enable_shared_from_this`, `.../memory/new/operator_new`, `.../header/memory_resource` (PMR), `.../language/object#Alignment`, `.../types/hardware_destructive_interference_size`.

### Deep dives & talks

- **Herb Sutter**, *GotW* and *"Leak-Freedom in C++... By Default"* (CppCon) — the canonical talk on owning everything with `unique_ptr`/`shared_ptr` and never leaking.
- **CppCon — "Back to Basics" track**: search *"Smart Pointers" (Rainer Grimm / Arthur O'Dwyer), "RAII and the Rule of Zero," "Allocators," "Memory Model"* and *"std::pmr"*.
- **Pablo Halpern / John Lakos** — talks on PMR and allocator design (the rationale behind C++17 `std::pmr`).
- **"What Every Programmer Should Know About Memory"** (Ulrich Drepper) — the authoritative source for the cache-line / false-sharing material in §54.
- **Compiler Explorer** (`https://godbolt.org/`): confirm `sizeof(unique_ptr<int>) == sizeof(int*)`; watch `make_shared` emit one allocation vs `shared_ptr(new T)` emitting two; see atomic instructions on `shared_ptr` copy.

### Standards background (from Part 1)

- `unique_ptr`, `shared_ptr`, `weak_ptr`, `make_shared`, move semantics: **C++11**. `make_unique`: **C++14**. Aligned `new` for over-aligned types, `std::pmr`, `std::aligned_alloc`, `hardware_*_interference_size`: **C++17**. `std::atomic<std::shared_ptr>`: **C++20**.

---

> **End of Part 5.** Next — **Part 6: Inheritance & Polymorphism** — where the `virtual` destructor rule from Part 4 §36 finally gets its full explanation. We'll cover inheritance, virtual functions and the **vtable/vptr** machinery (with memory diagrams), abstract classes and interfaces, **object slicing** (and why `std::unique_ptr<Base>` from this part avoids it), `override`/`final`, and the **diamond problem** with virtual inheritance. After that, Part 7 opens templates and generic programming. Say the word for Part 6.
