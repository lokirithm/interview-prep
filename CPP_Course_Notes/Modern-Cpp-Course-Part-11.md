# Modern C++ — Complete Course Notes

# Part 11 — Robustness & Tooling

> Continues from **Part 10 — Concurrency**. Every prior part has gestured at a villain — *"that's undefined behavior"* — without giving it a full theory. This part pays that debt and more. It covers how programs *fail safely* (exceptions and the exception-safety guarantees, built directly on Part 4's RAII; the error-handling strategies including C++23's `std::expected`), what **undefined behavior actually is and why the compiler weaponizes it** (the recurring villain, finally explained rigorously), how the optimizer transforms your code (and why UB + optimization produces "works in debug, breaks in release"), and the **tooling** that finds the bugs — debuggers, the game-changing sanitizers (ASan/UBSan/TSan), Valgrind, and profilers. This is the most directly job-relevant practical part of the course: it's the difference between writing code that compiles and shipping code that survives production.

---

## How to read this part

Two intertwined themes:

1. **Failing safely.** Real programs encounter errors (a file won't open, memory runs out, input is malformed). Robust C++ has *strategies* for this — exceptions, error returns, `std::expected` — and a precise vocabulary for *how much* a function promises when something goes wrong (the **exception-safety guarantees**). RAII (Part 4 §40) is the engine that makes most of this work: stack unwinding cleaning up on the way out is *why* C++ can be exception-safe at all.

2. **Finding the bugs.** C++ gives you raw power and, with it, the ability to invoke **undefined behavior** — the standard's "all bets are off." UB is not an abstraction; it's the root cause behind the dangling pointers (Part 2), use-after-free (Part 5), and data races (Part 10) we've met. This part explains UB rigorously, shows *why the optimizer exploits it* (turning latent UB into spectacular misbehavior), and then arms you with the tooling — sanitizers above all — that catches it.

We proceed: **§107–109** cover failing safely (exceptions → safety guarantees → strategy choice). **§110** is the rigorous UB treatment — the conceptual center of the part. **§111** explains optimization and its dangerous interaction with UB. **§112–114** are the toolkit: debugging, sanitizers, profiling.

> **Prerequisites we lean on heavily:** Part 4 §40 (RAII, stack unwinding — the foundation of exception safety), §36 (destructors must not throw), §37 (copy-and-swap → strong guarantee); Part 8 §79 (`noexcept` moves); Part 10 §97 (data races as UB — TSan catches them); Part 2 §13/§18 (uninitialized reads, dangling — ASan/MSan catch them); Part 9 §92 (`optional`/`expected`).

## Table of contents (Part 11)

107. [Exception Handling](#107-exception-handling)
108. [Exception Safety Guarantees](#108-exception-safety-guarantees)
109. [Error Handling Strategies](#109-error-handling-strategies)
110. [Undefined Behavior](#110-undefined-behavior)
111. [Compiler Optimizations](#111-compiler-optimizations)
112. [Debugging](#112-debugging)
113. [Sanitizers & Dynamic Analysis](#113-sanitizers--dynamic-analysis)
114. [Profiling](#114-profiling)
115. [Part 11 Cheat Sheet](#115-part-11-cheat-sheet)
116. [Sources & Further Reading](#116-sources--further-reading)

---

# 107. Exception Handling

## Concept overview

### The model

An **exception** is a way to signal and propagate an error from where it's *detected* to where it can be *handled*, automatically unwinding everything in between. You `throw` an exception object; it propagates up the call stack until a matching `catch` handles it (or the program terminates if none does).

```cpp
double divide(int a, int b) {
    if (b == 0) throw std::invalid_argument("division by zero");   // detect & signal
    return static_cast<double>(a) / b;
}
try {
    double r = divide(10, 0);          // exception thrown here, propagates up
} catch (const std::invalid_argument& e) {
    std::cerr << "Error: " << e.what() << '\n';   // handled here; e.what() → the message
}
```

### Stack unwinding — the RAII payoff (Part 4 §40 recap)

When an exception is thrown, the runtime performs **stack unwinding**: it destroys, in reverse order, every automatic (stack) object between the `throw` and the matching `catch`, running their destructors. *This is the whole reason RAII makes C++ exception-safe.* Locks release, files close, memory frees — automatically, on the error path — with no `finally` block and no manual cleanup:

```cpp
void process() {
    std::lock_guard lock(mtx_);            // RAII
    auto buf = std::make_unique<char[]>(1024);   // RAII
    parse(buf.get());                      // if THIS throws...
}   // ...unwinding runs lock's and buf's destructors → mutex unlocked, memory freed. Automatically.
```

### Throw by value, catch by `const` reference

The idiomatic rule, each part with a reason:
- **Throw by value** (`throw MyError(...)`) — the runtime manages the exception object's lifetime; throwing a pointer leaks (who deletes it?) and throwing a reference dangles.
- **Catch by `const` reference** (`catch (const std::exception& e)`) — catching *by value* **slices** the exception (Part 6 §62 — a derived exception caught as a base value loses its derived part and polymorphic `what()`); catching by reference preserves the dynamic type and avoids a copy.

```cpp
catch (const std::exception& e)   // CORRECT: by const reference, no slicing, polymorphic what()
catch (std::exception e)          // BUG: by value → SLICES a derived exception to base
catch (MyError* e)                // C-style, leaks/dangles — don't
```

### The `std::exception` hierarchy

Standard exceptions derive from `std::exception` (whose virtual `what()` returns a `const char*` message). The hierarchy lets you catch broadly or specifically:

```
 std::exception
 ├── std::logic_error          (bugs detectable before run — preconditions violated)
 │   ├── std::invalid_argument
 │   ├── std::out_of_range      (e.g. vector::at, map::at)
 │   ├── std::length_error
 │   └── std::domain_error
 ├── std::runtime_error        (errors detectable only at run time)
 │   ├── std::overflow_error / underflow_error / range_error
 │   └── std::system_error      (carries an error_code — OS/system failures)
 ├── std::bad_alloc            (new failed)
 ├── std::bad_cast             (failed dynamic_cast<ref> — Part 6 §59)
 └── std::bad_variant_access, std::bad_optional_access, ...
```

Custom exceptions should derive from the most appropriate standard base (usually `std::runtime_error` or `std::logic_error`). Catch order matters: more-derived handlers must precede base ones (the first matching `catch` wins, by base-or-derived match, not best match). A bare `throw;` inside a `catch` **rethrows** the current exception (preserving its type); `catch (...)` catches anything.

### `noexcept` — the promise not to throw

`noexcept` declares that a function will **not** throw. It's both a contract and an optimization enabler:

```cpp
void cleanup() noexcept;            // promises no exception escapes
int size() const noexcept;          // common on simple accessors
T(T&& o) noexcept;                  // move ops SHOULD be noexcept (Part 8 §79 — vector growth)
```

> **If a `noexcept` function *does* throw (an exception tries to escape it), the program calls `std::terminate`** — immediately, with no unwinding past that point. So `noexcept` is a *hard promise*, not a hint. Why it matters: (1) move operations must be `noexcept` or `std::vector` copies instead of moving on growth (Part 8 §79); (2) **destructors are implicitly `noexcept`** (Part 4 §36 — a throwing destructor during unwinding terminates the program); (3) the compiler can omit exception-unwinding machinery for `noexcept` functions, and callers can optimize knowing no exception escapes.

### The cost model — "zero-cost" exceptions

On modern ABIs (the Itanium C++ ABI, Part 1 §9), exceptions use **table-based unwinding**: the *non-throwing* (happy) path has **zero runtime cost** — no checks, no overhead, the code runs exactly as if exceptions didn't exist. The cost is paid *only when an exception is actually thrown* (the slow path: looking up unwinding tables, running destructors), which is expensive.

> **The design consequence: exceptions are for *exceptional* situations, not control flow.** Because throwing is slow but not-throwing is free, exceptions are ideal for genuine errors that should rarely happen (and propagate far) and terrible for routine, expected outcomes (use a return value / `optional` / `expected` for those, §109). Using exceptions as flow control (e.g., throwing to break out of a loop, or to signal "not found" on every lookup) is a real performance and clarity anti-pattern.

### Where exceptions don't work well

- **Across ABI/DLL boundaries** (Part 1 §9): exception propagation is ABI-specific; don't let exceptions cross a C interface or a boundary between code compiled with different compilers/runtimes. Expose `extern "C"` interfaces that report errors via return codes.
- **In `noexcept` contexts** (destructors, move ops, `swap`) — these must not throw.
- **In hard-real-time / embedded** where the throw path's nondeterministic cost is unacceptable — such code often compiles with `-fno-exceptions` (§109).

## Bad → Better → Best

**Bad** — throw by pointer, catch by value (slices, leaks), exceptions as control flow:
```cpp
catch (std::exception e) { }              // SLICES; loses derived type
throw new MyError();                       // leaks (who deletes?)
for (...) { try { ... } catch(NotFound&){ continue; } }   // exceptions as a loop control → slow
```

**Better** — throw by value, catch by const reference:
```cpp
throw MyError("context");
catch (const std::exception& e) { log(e.what()); }
```

**Best** — RAII for cleanup, `noexcept` where appropriate, exceptions only for the exceptional:
```cpp
class Resource { /* RAII; releases in destructor */ };
void doWork() {                            // no try/catch needed for cleanup — RAII handles it
    Resource r;                            // freed automatically on any exception
    if (auto v = parse(input)) use(*v);    // routine failure → std::optional (§109), not an exception
    else throw ParseError(input);          // truly exceptional → throw
}
```

## Real-world relevance

- **RAII + exceptions** is the standard error-handling model in much of modern C++ (and the entire standard library's strong-guarantee machinery, §108).
- **The exceptions-vs-no-exceptions divide** is real: Google's style guide historically banned them; game engines and embedded often `-fno-exceptions`; most general application and library code uses them. (More in §109.)
- **`noexcept` correctness** materially affects container performance (Part 8 §79) and is enforced in code review.
- **Throwing across a C boundary** is a real crash source in plugin/FFI code (Part 1 §9).

## Interview relevance

#### Easy

- Why throw by value and catch by const reference?
- What happens if a `noexcept` function throws?

#### Medium

- How does stack unwinding interact with RAII to make code exception-safe?
- Why are exceptions described as "zero-cost" — and what does that imply about when to use them?

#### Hard

- Explain the full exception model: throw-by-value/catch-by-reference (and why catch-by-value slices), the `std::exception` hierarchy, `noexcept` as a hard contract (terminate on violation, why moves/destructors need it), and the table-based zero-cost model that makes exceptions suitable for *exceptional* cases but not control flow. Then explain why exceptions shouldn't cross ABI boundaries.

##### Output prediction question

```cpp
#include <iostream>
#include <stdexcept>
struct Guard { ~Guard() { std::cout << "cleanup "; } };
void inner()  { Guard g; throw std::runtime_error("boom"); std::cout << "unreached "; }
void middle() { Guard g; inner(); std::cout << "after-inner "; }
int main() {
    try { middle(); }
    catch (const std::exception& e) { std::cout << "caught:" << e.what(); }
    std::cout << '\n';
}
```

**Expected output:**
```
cleanup cleanup caught:boom
```

**Reasoning.** `inner` constructs `g`, then throws. Unwinding begins: `inner`'s `g` is destroyed (`cleanup`), `"unreached"` never runs. Propagating into `middle`: its `g` is destroyed (`cleanup`), `"after-inner"` never runs (the call to `inner` threw). The exception reaches `main`'s `catch` → `caught:boom`. So two `cleanup`s (one per `Guard` unwound) then the catch. **Common mistake:** expecting `"after-inner"` or `"unreached"` to print. **Interview tip:** stack unwinding runs destructors for every fully-constructed automatic object between throw and catch, in reverse order — that's RAII cleaning up automatically on the error path.

---

# 108. Exception Safety Guarantees

## Concept overview

### What a function promises when it throws

When an operation *might* throw, callers need to know **what state things are left in** if it does. Dave Abrahams formalized this into four levels — the **exception-safety guarantees** — that precisely describe a function's behavior under failure. Knowing which guarantee a function provides (and providing the right one in your own code) is a hallmark of robust C++.

| Guarantee | Promise if an exception is thrown |
|-----------|-----------------------------------|
| **No-throw (nothrow)** | The operation **never throws**. Always succeeds. |
| **Strong** | If it throws, **state is unchanged** — as if the operation never happened (commit-or-rollback / transactional). |
| **Basic** | If it throws, **no resources leak and invariants hold** — the object is in *some* valid (but unspecified) state. |
| **No guarantee** | Anything may happen — leaks, corruption, broken invariants. *Avoid.* |

### No-throw guarantee

The strongest. Required for operations that *must* succeed, especially during cleanup and recovery:
- **Destructors** (Part 4 §36 — implicitly `noexcept`).
- **`swap`** (the basis of the copy-and-swap strong guarantee, below).
- **Move operations** (Part 8 §79 — mark them `noexcept` so containers use them).
- **Memory deallocation**.

Mark these `noexcept` (§107). If a no-throw operation can't guarantee no-throw, the strong guarantee built atop it collapses.

### Basic guarantee — what RAII gives you almost for free

The **basic guarantee** says: if an operation throws, *nothing leaks* and the object remains *usable* (in a valid, if unspecified, state). The beautiful thing: **RAII (Part 4 §40) provides the basic guarantee almost automatically** — because every resource is owned by an RAII object, stack unwinding frees everything on the throw path, so leaks are impossible. Code that uses smart pointers and containers instead of raw `new`/`delete` is basic-guarantee by construction:

```cpp
void load(Config& cfg) {
    auto data = std::make_unique<Buffer>(readFile());   // if readFile() throws, nothing allocated yet
    cfg.buffer = std::move(data);                        // if anything above threw, no leak (RAII)
}   // basic guarantee for free — no manual cleanup, no leaks on any throw
```

### Strong guarantee — copy-and-swap (Part 4 §37 recap)

The **strong guarantee** (commit-or-rollback) is the gold standard for important operations: if it throws, the object is *exactly as it was before* — the caller can retry safely. The canonical technique is **copy-and-swap** (Part 4 §37): do all the *potentially-throwing* work on a *copy/temporary*, and only when it has fully succeeded, **swap** it into place with a `noexcept` swap. Since the swap can't throw, the operation either completes fully (commit) or throws before touching the original (rollback):

```cpp
void Widget::update(const Data& d) {                    // STRONG guarantee
    Widget temp(*this);          // 1. copy (may throw — but only 'temp' is affected)
    temp.applyChanges(d);        // 2. do all throwing work on the COPY
    swap(*this, temp);           // 3. noexcept swap — commit. Can't throw → *this is fully updated
}                                // if step 1 or 2 threw, *this is UNTOUCHED → rollback
```

The pattern: **isolate the failure-prone work on a copy; commit with a no-throw operation.** This is exactly why move operations and `swap` must be `noexcept` — the strong guarantee depends on the commit step not throwing.

### How the standard library uses these

The STL documents its guarantees, and they're worth knowing:
- **`std::vector::push_back`** provides the **strong guarantee**: if reallocation throws (e.g., the element's copy/move throws), the vector is unchanged. *But* — this requires the element's move to be `noexcept`, or the vector falls back to copying to preserve the guarantee (Part 8 §79). A non-`noexcept`, throwing move would break the strong guarantee, so the vector won't use it.
- **`std::vector::insert` in the middle** provides only the **basic guarantee**.
- **Most single-element operations** (`at`, `operator[]`, `size`) are no-throw or strong.

> **The practical synthesis:** aim for at least the **basic guarantee** in all your code (RAII gives it nearly free), and the **strong guarantee** for operations where partial failure would be catastrophic (financial transactions, state mutations that other code depends on). Provide **no-throw** for destructors, swaps, and moves. Document which guarantee each non-trivial function provides.

## Bad → Better → Best

**Bad** — partial mutation leaves a broken object on throw (no guarantee):
```cpp
void update(Data d) {
    members_.clear();           // mutate in place...
    members_ = process(d);      // ...if process() throws, members_ is already cleared → broken state
}
```

**Better** — basic guarantee via RAII (no leak, valid-but-unspecified):
```cpp
void update(Data d) {
    auto processed = process(d);   // if this throws, members_ untouched (good — accidentally strong here)
    members_ = std::move(processed);
}
```

**Best** — explicit strong guarantee via copy-and-swap for critical operations:
```cpp
void update(Data d) {
    auto newMembers = process(d);     // all throwing work on a temporary
    members_.swap(newMembers);        // noexcept commit — strong guarantee (rollback if process threw)
}
```

## Real-world relevance

- **The strong guarantee** matters in financial, database, and stateful systems where a half-applied operation corrupts data — copy-and-swap (or transactional patterns) is the standard technique.
- **RAII-based basic guarantee** is why modern C++ rarely leaks even on error paths — it's the default outcome of using smart pointers and containers.
- **The `noexcept`-move requirement for vector's strong guarantee** is a concrete, performance-relevant reason to mark moves `noexcept` (Part 8 §79).

## Interview relevance

#### Easy

- Name the four exception-safety guarantees.
- Which guarantee does RAII give you almost for free, and why?

#### Medium

- What is the strong exception guarantee, and how does copy-and-swap provide it?
- Why does `std::vector::push_back`'s strong guarantee depend on the element's move being `noexcept`?

#### Hard

- Explain the four exception-safety guarantees and how each is achieved (no-throw via `noexcept`, basic via RAII, strong via copy-and-swap, with the commit step being no-throw). Then explain why a strong-guarantee operation must do its throwing work on a copy and commit with a no-throw swap, and connect this to `std::vector`'s move-vs-copy decision.

---

# 109. Error Handling Strategies

## Concept overview

C++ offers *several* error-handling mechanisms, and choosing wisely per situation is a senior skill. There's no one right answer — there's a famous, ongoing debate — but there are clear guidelines.

### The options

| Strategy | How | Pros | Cons |
|----------|-----|------|------|
| **Exceptions** (§107) | `throw` / `catch` | clean happy path; auto-propagation; can't be silently ignored; carries rich info | invisible control flow; slow on throw; ABI issues; some domains ban them |
| **Error codes** (C-style) | return an `int`/enum | explicit; no overhead; works everywhere | easy to ignore; pollutes return value; manual propagation up every level |
| **`std::error_code`** | return/throw `error_code` | structured system errors; non-throwing option | verbose; mostly for system/library errors |
| **`std::optional<T>`** (C++17) | "value or nothing" | type-safe "maybe"; no error info needed | no *reason* for failure (just "absent") |
| **`std::expected<T, E>`** (C++23) | "value **or** error" | typed value-or-error; explicit; composable; no throw cost | newer (needs C++23); manual-ish propagation |
| **Assertions** | `assert` / contracts | catch *programmer bugs* early | for bugs, not runtime errors; disabled in release (`assert`) |

### `std::expected<T, E>` (C++23) — the modern typed-error return

The most significant recent addition. `std::expected<T, E>` holds *either* a value of type `T` *or* an error of type `E` — combining the explicitness of error codes with the ability to carry both a result *and* rich error information, plus **monadic composition** that chains operations without nested `if`s:

```cpp
#include <expected>
std::expected<int, std::string> parsePositive(const std::string& s) {
    int v;
    if (!tryParse(s, v))  return std::unexpected("not a number");   // return an ERROR
    if (v <= 0)           return std::unexpected("not positive");
    return v;                                                        // return a VALUE
}

auto r = parsePositive("42");
if (r) use(*r);                       // operator bool / operator* (like optional, but with error info)
else   log(r.error());                // .error() gives the E

// Monadic chaining (no nested ifs, error short-circuits):
auto result = parsePositive(input)
    .transform([](int x){ return x * 2; })          // apply if value present
    .and_then([](int x){ return validate(x); })      // chain another expected-returning op
    .or_else([](auto e){ return fallback(); });       // recover on error
```

`expected` is the C++ answer to Rust's `Result<T, E>` / Haskell's `Either` — a values-and-errors-as-data approach that makes the error path *visible in the type* without exception machinery. It's ideal for **expected, recoverable failures** (parse errors, validation, "not found") that the immediate caller should handle — exactly the cases where exceptions are overkill.

### The exceptions debate — and the guideline

The C++ community genuinely disagrees on exceptions:
- **For exceptions**: clean separation of error/happy paths, can't be accidentally ignored, propagate automatically across many layers, the standard library uses them.
- **Against exceptions**: invisible control flow (any call might throw), nondeterministic cost on throw, binary-size and ABI concerns, hard to use across boundaries. **Game engines, HFT, embedded, and some large codebases (historically Google) compile with `-fno-exceptions`** and use error returns / `expected`.

The pragmatic synthesis most experienced engineers converge on:

> - **Exceptions** for *truly exceptional, hard-to-recover-locally* errors that should propagate far (out of memory, unrecoverable corruption, deep-nested failures the immediate caller can't handle) — and where the happy path dominates so the throw cost rarely matters.
> - **`std::expected`/`std::optional`** for *expected, recoverable* failures the caller should handle right here (parse failure, lookup miss, validation) — visible in the type, no throw cost, composable.
> - **Assertions/contracts** for *programmer bugs* — precondition violations that indicate a defect, not a runtime condition. These should *never* happen in correct code.
> - **Error codes** at *ABI/C boundaries* (Part 1 §9) where exceptions can't cross.

### Assertions and Contracts

- **`assert(condition)`** (`<cassert>`): checks a condition at runtime; aborts with a diagnostic if false. **Disabled when `NDEBUG` is defined** (release builds) — so it's for catching *bugs during development*, never for validating runtime input (which is still present in release). Don't put side effects in `assert`.
- **`static_assert(condition, msg)`** (Part 7 §72): compile-time check — fails the build if false. For type/template constraints.
- **Contracts (C++26)** — verified as a headline C++26 feature (Part 1): language-level **`pre`** (preconditions), **`post`** (postconditions), and **`contract_assert`** that formalize the assertion idea into the function interface, checkable by the compiler/runtime. They aim to replace ad-hoc `assert` with first-class, tooling-visible contracts. (Adopted amid notable debate; treat as forthcoming and verify compiler support before relying on them.)

## Bad → Better → Best

**Bad** — error code that's easy to ignore; exceptions for routine "not found":
```cpp
int readValue(const std::string& key, int& out);   // returns error code; caller forgets to check
int find(Key k) { /* ... */ if (!found) throw NotFound(); }   // exception on every miss → slow, noisy
```

**Better** — `std::optional` for "maybe a value"; exceptions for the genuinely exceptional:
```cpp
std::optional<int> find(Key k);                     // "maybe" — caller checks
[[nodiscard]] Status process();                     // [[nodiscard]] forces the caller to check
```

**Best** — `std::expected` for recoverable errors with info; exceptions for the unrecoverable; assertions for bugs:
```cpp
std::expected<Config, ParseError> loadConfig(std::string_view path);   // value-or-error, composable
void writeFile(...);                                 // throws on disk-full (rare, can't fix locally)
void apply(int idx) { assert(idx >= 0 && idx < size_); /* ... */ }      // precondition = bug if violated
```

## Real-world relevance

- **`std::expected`** is rapidly becoming the idiomatic way to handle recoverable errors in C++23+ code, mirroring Rust's success with `Result`.
- **The exceptions-vs-codes choice** is a real architectural decision — many performance/embedded codebases ban exceptions; library and application code often embraces them.
- **`[[nodiscard]]`** (Part 3 §25) on error-returning functions prevents the "ignored error code" bug that plagues C-style error handling.
- **Assertions** catch bugs in development; **contracts (C++26)** aim to make them a first-class, checkable part of interfaces.

## Interview relevance

#### Easy

- Name three error-handling strategies in C++ and one trade-off of each.
- What's the difference between `std::optional` and `std::expected`?

#### Medium

- When would you use exceptions vs `std::expected` vs an assertion?
- Why is `assert` unsuitable for validating runtime user input?

#### Hard

- Compare exceptions, error codes, `std::optional`, and `std::expected` across visibility, cost, composability, and "can it be ignored." Give the guideline for choosing each (exceptional-and-far vs expected-and-local vs programmer-bug vs ABI-boundary). Then explain `std::expected`'s monadic operations and how they replace nested error-checking.

---

# 110. Undefined Behavior

## Concept overview

> This is the conceptual center of the part — the rigorous treatment of the villain every prior chapter has named. Understanding UB deeply is what separates engineers who write *correct* C++ from those whose code "happens to work."

### What undefined behavior is

**Undefined behavior (UB)** means the C++ standard imposes **no requirements whatsoever** on the program's behavior. A program that executes UB is, at that point, *not a valid C++ program* — and the standard permits *anything*: it might crash, produce wrong results, appear to work, corrupt unrelated data, or (the running joke) "make demons fly out of your nose" (nasal demons). There is no "the value is garbage but bounded" — there are *no bounds*.

### UB vs unspecified vs implementation-defined

Three distinct categories, often confused:

| Category | Meaning | Example |
|----------|---------|---------|
| **Undefined behavior** | no requirements; anything may happen | signed overflow, out-of-bounds access, use-after-free, data race |
| **Unspecified behavior** | several valid options; the impl picks, need not document | order of evaluation of function arguments |
| **Implementation-defined** | the impl picks *and documents* a consistent choice | `sizeof(int)`, whether `char` is signed (Part 2 §14) |

UB is the dangerous one — the program is simply broken. Unspecified and implementation-defined are *defined*, just not by the standard alone.

### Why UB exists — the two reasons

UB isn't an oversight; it's a deliberate design choice serving two goals:

**1. Performance (the big one).** The compiler is allowed to **assume UB never happens** and optimize on that assumption. This enables aggressive optimization that would be impossible if every operation had to be defined:
- Signed integer overflow is UB → the compiler can assume `x + 1 > x` always (so it can optimize loops, hoist bounds checks). If signed overflow were defined to wrap, this optimization would be illegal.
- Out-of-bounds access is UB → the compiler need not insert bounds checks (you opt into them with `.at()`).
- Dereferencing a pointer implies it's non-null → the compiler can assume it and remove redundant null checks.

**2. Portability/hardware diversity.** Mandating behavior the hardware can't cheaply provide would penalize everyone. Leaving it undefined lets each platform do what's natural (e.g., not specifying what happens on out-of-bounds lets the hardware fault or not, as it does).

### The killer insight: the compiler weaponizes UB

This is the part people miss, and it's *crucial*. UB doesn't just "do something weird *at the point of the UB*." Because the compiler **assumes UB cannot happen**, it can make code *around and even before* the UB behave impossibly — including **deleting safety checks** and "time-traveling" effects:

```cpp
int* p = getPointer();
int x = *p;                  // dereference p → compiler now ASSUMES p is non-null (else UB)
if (p == nullptr) {          // ...so the compiler may DELETE this check entirely (p "can't" be null)
    handleNull();            //    → handleNull() is removed; if p WAS null, you get a crash with
}                            //      no diagnostic instead of the intended handling
```

This is not hypothetical — it's exactly the famous **Linux kernel CVE-2009-1897**: a function dereferenced a pointer, *then* checked it for null; the compiler, seeing the dereference, assumed the pointer non-null and **removed the null check**, opening an exploitable vulnerability. The UB (deref-before-check) caused the compiler to delete the protective check.

> **The mental model: UB is a *promise you make to the compiler* that a condition never occurs.** When you write code with UB, you've lied to the compiler, and it optimizes based on your lie. The misbehavior can appear far from the UB itself, can change between optimization levels (hence "works in `-O0`, breaks in `-O2`"), and gives no diagnostic. *You cannot reason about a program that has UB* — the only fix is to *not have UB*.

### The canonical UB catalog

The UB you'll actually meet (each flagged in prior parts):

| UB | Where introduced |
|----|------------------|
| **Signed integer overflow** | (unsigned wraps — defined; signed is UB) |
| **Out-of-bounds array/container access** | Part 2 §20, Part 9 |
| **Use-after-free / double-free / dangling pointer** | Part 2 §18, Part 5 |
| **Dereferencing null or invalid pointer** | Part 2 §18 |
| **Reading an uninitialized variable** | Part 2 §13 |
| **Data race** (unsynchronized concurrent access) | Part 10 §97 |
| **Returning/using a reference to a destroyed object** | Part 2 §17, Part 4 |
| **Violating strict aliasing** (accessing an object through an incompatible type) | — |
| **Invalid `static_cast` downcast** (vs checked `dynamic_cast`) | Part 6 §59 |
| **Shifting by ≥ the bit width** (`x << 32` for 32-bit) | — |
| **Modifying a `const` object** (after casting away const) | Part 2 §19 |
| **Calling a virtual function in a ctor/dtor expecting derived** | (defined, but a different trap — Part 6 §59) |
| **Signed overflow in `INT_MIN / -1` or `% -1`** | — |
| **Infinite loop with no side effects** | (the compiler may assume it terminates) |

### Defending against UB

You can't make UB safe — you avoid it. The toolkit:
1. **Sanitizers** (§113): UBSan catches many UBs at runtime (signed overflow, null deref, bad shifts); ASan catches memory UB (out-of-bounds, use-after-free).
2. **Warnings**: `-Wall -Wextra` (and `-Wpedantic`) catch many UB-prone constructs at compile time.
3. **Safe abstractions** (the whole point of modern C++): `.at()` instead of `[]` for checked access, smart pointers (Part 5) instead of raw `new`/`delete`, `std::span`/`std::string_view` (Part 2) with their views, RAII (Part 4) for lifetimes, atomics/mutexes (Part 10) for races. *Modern C++'s safer defaults exist largely to eliminate UB-prone patterns.*
4. **`constexpr` evaluation** (Part 7 §71): UB in a `constexpr` context is a *compile error* — the compiler must diagnose it, so compile-time-evaluating code catches some UB.

## Bad → Better → Best

**Bad** — UB lurking, "works" until the optimizer or platform changes:
```cpp
int sum(const std::vector<int>& v) {
    int total = 0;
    for (int i = 0; i <= v.size(); ++i) total += v[i];   // <= → out-of-bounds on last iter → UB
    return total;                                          // also: int index vs size_t (Part 2 §14)
}
```

**Better** — correct bounds, checked access in debug:
```cpp
int sum(const std::vector<int>& v) {
    int total = 0;
    for (std::size_t i = 0; i < v.size(); ++i) total += v.at(i);   // .at() throws on OOB; correct bound
    return total;
}
```

**Best** — safe abstractions that make UB structurally impossible; run under sanitizers:
```cpp
int sum(const std::vector<int>& v) {
    return std::accumulate(v.begin(), v.end(), 0);   // no indices at all → no OOB possible (Part 9 §93)
}
// build/test with: -fsanitize=address,undefined -Wall -Wextra
```

## Real-world relevance

- **UB is the root cause** behind a huge fraction of C++ security vulnerabilities (buffer overflows, use-after-free are the top exploited classes) and "impossible" bugs.
- **The "works in debug, breaks in release"** phenomenon is almost always latent UB that `-O0` happened to tolerate and `-O2`'s optimizations exposed.
- **The Linux kernel null-check removal** and signed-overflow loop bugs are famous real cases where the optimizer's UB exploitation caused security holes.
- **The industry response** — sanitizers, safer language subsets, and recently the push for memory-safety profiles (and competition from Rust) — is fundamentally about reducing UB.

## Interview relevance

This is among the most important conceptual topics in all of C++.

#### Easy

- What is undefined behavior? How does it differ from unspecified and implementation-defined behavior?
- Give five examples of UB.

#### Medium

- Why does UB exist? (Performance + portability.)
- Why can UB cause misbehavior *before* the point of the UB, or delete a safety check?

#### Hard

- Explain UB rigorously: what the standard says (no requirements), why it exists (the compiler assumes it never happens, enabling optimization), and the "killer insight" that the compiler weaponizes UB — including the Linux kernel null-check-removal example. Then explain why "works in debug, breaks in release" is a UB signature, and how modern C++'s safe abstractions and sanitizers defend against it.

##### Output prediction question (conceptual)

```cpp
#include <iostream>
#include <climits>
int main() {
    int x = INT_MAX;
    std::cout << (x + 1 > x) << '\n';   // signed overflow in x + 1
}
```

**Expected output:** **Undefined behavior.** With optimization, the compiler may print `1` (assuming `x + 1 > x` is *always* true since signed overflow "can't happen"); without, it may print `0` (wrap-around to `INT_MIN`, which is < x). Either is "valid" — the program has UB.

**Reasoning.** `x + 1` where `x == INT_MAX` is **signed integer overflow → UB**. The compiler is allowed to assume signed overflow never occurs, so it may optimize `x + 1 > x` to the constant `true` (`1`) — *even though* the actual arithmetic would wrap to `INT_MIN` (giving `0`) on typical hardware. So `-O0` might print `0` and `-O2` might print `1` — the classic "works differently with optimization" UB signature. **Common mistake:** assuming it wraps to a defined value (that's *unsigned* overflow, which is well-defined; *signed* overflow is UB). **Interview tip:** the answer is "UB," and the deeper point is that the compiler optimizes *assuming* overflow can't happen, so the result isn't even consistent across builds.

---

# 111. Compiler Optimizations

## Concept overview

### The as-if rule

The compiler may transform your code *however it likes*, as long as the **observable behavior** of a *conforming, UB-free* program is preserved — the **as-if rule** (Part 8/10). "Observable behavior" means I/O, volatile accesses, and program termination; *everything else* (how variables are stored, the order of independent operations, whether a function is inlined) is fair game. This is what lets abstractions cost nothing (Part 1 §1, the zero-overhead principle) — the optimizer strips away the abstraction's machinery, leaving only the work.

### Optimization levels

```bash
g++ -O0 prog.cpp    # no optimization — fast compile, easy debugging, slow code (DEBUG builds)
g++ -O1 prog.cpp    # basic optimization
g++ -O2 prog.cpp    # the standard RELEASE level — aggressive, safe (most common)
g++ -O3 prog.cpp    # O2 + more aggressive (vectorization, inlining) — sometimes faster, sometimes not
g++ -Os prog.cpp    # optimize for SIZE (embedded)
g++ -Ofast prog.cpp # O3 + breaks strict IEEE float (fast-math) — can change results! Use with caution
g++ -g prog.cpp     # include debug symbols (combine with -O0 for debugging, or -Og)
```

> **`-O2` is the default release choice.** `-O3` isn't always faster (more inlining can bloat code and hurt the instruction cache); measure. `-Ofast` enables `-ffast-math`, which lets the compiler reorder/simplify floating-point in ways that **violate IEEE 754** (Part 2 §14) — it can change numerical results, so never use it where float precision matters.

### What the optimizer does

A non-exhaustive tour of transformations:
- **Inlining** — replace a call with the function body (eliminating call overhead, enabling further optimization across the boundary). The single most impactful optimization; it's why small functions and templates (Part 7) are zero-cost. (`inline` is *not* what triggers it — Part 3 §30.)
- **Constant folding/propagation** — compute constant expressions at compile time (`3 * 4` → `12`), propagate known values.
- **Dead-code elimination** — remove code whose result is never used (and code after UB, §110!).
- **Loop optimizations** — unrolling, hoisting invariants out, **vectorization** (turning scalar loops into SIMD, Part 5 §54).
- **Common subexpression elimination** — compute a repeated expression once.
- **Register allocation** — keep hot variables in registers instead of memory.
- **Devirtualization** (Part 6 §59) — resolve a virtual call statically when the type is known (`final`), enabling inlining.
- **(N)RVO** (Part 8 §82) — elide return-value copies.

### LTO and PGO — whole-program optimization

- **LTO (Link-Time Optimization, `-flto`)**: defers some optimization to link time so the optimizer can work *across translation units* (Part 1 §7) — inlining a function from another `.cpp`, devirtualizing across the whole program. Without LTO, each TU is optimized in isolation (the §86 decoupling has a cost). LTO can yield significant speedups at the price of longer link times.
- **PGO (Profile-Guided Optimization)**: compile an instrumented build, run it on representative input to gather a *profile* (which branches are taken, which functions are hot), then recompile using that profile to guide decisions (inline the hot paths, lay out code for the common case). Used by performance-critical software (browsers, compilers) for meaningful gains.

### The dangerous interaction: optimization + UB (§110 connection)

This is the practically vital link. Optimizations are **justified by assuming the program has no UB** (§110). So:
- **UB + optimization = surprising, build-dependent behavior.** Latent UB that `-O0` tolerated (because it did no clever transformation) gets *exposed* by `-O2`'s optimizations — the compiler exploits the UB assumption, deletes a check, reorders, or constant-folds an "impossible" branch. This is the mechanism behind **"works in debug, breaks in release."**
- Conversely, *correct* (UB-free) code behaves *identically* at all optimization levels (by the as-if rule) — only faster. **If your program behaves differently at `-O0` vs `-O2`, you almost certainly have UB.** That's a diagnostic heuristic: run under UBSan/ASan (§113) to find it.

### Verifying zero-overhead

The honest way to confirm an abstraction costs nothing is to *look at the assembly* (Compiler Explorer / godbolt.org, referenced throughout this course). Paste a `std::unique_ptr` usage, a ranges pipeline (Part 9 §94), or a `std::move` (Part 8) at `-O2` and watch it compile to the same instructions as the hand-written version. This is how you *prove* (rather than hope) that the abstraction is free.

## Real-world relevance

- **`-O2` + LTO** is the standard release configuration; **PGO** gives browsers and compilers their last few percent.
- **"Works in debug, breaks in release"** is a daily real-world phenomenon, and the diagnosis is almost always UB exposed by optimization — sanitizers are the fix.
- **`-Ofast`/`-ffast-math` changing results** has caused real numerical bugs in scientific code that assumed IEEE semantics.
- **Verifying zero-overhead on godbolt** is routine practice for performance-conscious library authors.

## Interview relevance

#### Easy

- What is the as-if rule?
- What does `-O2` mean, and why is `-Ofast` risky?

#### Medium

- Name five things the optimizer does. Why is inlining so impactful?
- What is LTO, and what does it enable that per-TU optimization can't?

#### Hard

- Explain the relationship between optimization and UB: why optimizations are justified by the no-UB assumption, why this causes "works in debug, breaks in release," and why UB-free code behaves identically (only faster) across optimization levels. Then explain LTO and PGO and what each adds beyond `-O2`.

---

# 112. Debugging

## Concept overview

### The debugger

A **debugger** lets you inspect a running (or crashed) program: pause it, examine variables, walk the call stack, and step through execution. The major ones:
- **GDB** (GNU Debugger) — Linux/cross-platform, command-line.
- **LLDB** (LLVM Debugger) — macOS default, similar to GDB.
- **Visual Studio Debugger** — Windows, integrated, graphical.
- IDE-integrated front-ends (VS Code, CLion) wrap GDB/LLDB.

**Compile with debug info** (`-g`) and ideally low optimization (`-O0` or `-Og`) — optimized code is hard to debug because the optimizer reorders/eliminates/inlines, so variables may be "optimized out" and line stepping jumps around.

### Core debugger operations

```
 break main / break file.cpp:42    # set a breakpoint (pause execution there)
 break foo if x > 100              # conditional breakpoint
 run                               # start the program
 next (n)                          # execute the next line (step OVER calls)
 step (s)                          # step INTO a function call
 continue (c)                      # resume until the next breakpoint
 print x / p obj.member            # inspect a variable/expression
 backtrace (bt)                    # show the call stack (how we got here)
 frame N / up / down               # move between stack frames
 watch x                           # break when x changes (watchpoint)
 info locals                       # all local variables
```

### Reading a crash

The two most common runtime crashes:

- **Segmentation fault (SIGSEGV)** — an invalid memory access. Causes: dereferencing a null/dangling pointer (Part 2 §18, Part 5), buffer overflow, use-after-free, stack overflow (deep recursion, Part 2 §16). The OS kills the process. Under a debugger, the program stops at the faulting instruction; `backtrace` shows *where* — but the *cause* (e.g., the dangling pointer) is often *earlier*, which is where sanitizers (§113) shine.
- **Abort (SIGABRT)** — `std::terminate` (uncaught exception, `noexcept` violation — §107, unjoined thread — Part 10 §98), failed `assert`, or library detection of corruption.

A **core dump** is a snapshot of the crashed process's memory; load it into the debugger (`gdb prog core`) to do a post-mortem `backtrace` even without reproducing the crash live.

### Reading compiler errors

C++ error messages — especially template errors (Part 7) — are notorious. Strategies:
1. **Read the *first* error, not the cascade.** One real error often triggers dozens of downstream ones; fix the first and recompile.
2. **Find the location and the "required from here" chain** — template errors show the instantiation context; the *bottom* of the chain (your call) is usually where the mistake is, even though the error is reported *inside* the template.
3. **`note: candidate function not viable`** — overload resolution failed (Part 3 §28); the notes list each candidate and *why* it didn't match (wrong arg count, no conversion).
4. **Use concepts (C++20, Part 7 §70)** — they turn "200 lines of `__gnu_cxx` internals" into "constraint not satisfied: `T` is not `sortable`" at your call site. This is one of concepts' biggest practical wins.

### The debugging mindset

Effective debugging is a *method*, not random poking:
1. **Reproduce** reliably (the hardest part for concurrency/UB bugs — they're often nondeterministic).
2. **Isolate** — narrow down via binary search (comment out halves; `git bisect` to find the breaking commit).
3. **Hypothesize** — form a specific theory of the cause.
4. **Test** the hypothesis (a targeted print, a breakpoint, a sanitizer run).
5. **Rubber-duck** — explaining the problem aloud often reveals it.

`printf`/`std::cerr` debugging is fine for quick checks, but a debugger (and sanitizers) scales far better for complex bugs — and for *memory* and *concurrency* bugs, **sanitizers (§113) are usually more effective than a debugger**, because they pinpoint the *root cause* (the exact bad access) rather than the *symptom* (the eventual crash).

## Real-world relevance

- **Reading a `backtrace`** from a crash/core dump is a fundamental production-debugging skill.
- **The "first error" rule** and **concept-improved diagnostics** save enormous time on template-heavy code.
- **`git bisect`** is the standard way to find which commit introduced a regression.
- **Optimized-build debugging** (release crashes) is hard precisely because the optimizer rearranged the code — which is why release builds often ship with separate debug symbols.

## Interview relevance

#### Easy

- What does `-g` do? Why debug at `-O0` rather than `-O2`?
- What is a segmentation fault, and what commonly causes it?

#### Medium

- How do you read a multi-page template error? (First error, instantiation chain, concepts.)
- What's the difference between `step` and `next` in a debugger?

#### Hard

- Walk through diagnosing a segfault: using `backtrace` to find *where* it crashed, why the *cause* is often earlier than the crash site (e.g., a dangling pointer used later), and why a sanitizer often finds the root cause faster than a debugger. Then describe the systematic debugging method (reproduce, isolate via bisect, hypothesize, test).

---

# 113. Sanitizers & Dynamic Analysis

## Concept overview

### The modern revolution in C++ bug-finding

**Sanitizers** are the most important practical tool in modern C++ for catching the exact bugs this course has warned about — UB, memory errors, data races. They work by **compile-time instrumentation**: you add a `-fsanitize=...` flag, the compiler injects checks into the binary, and at runtime the program *detects and reports* the bug *at the moment it happens*, with a precise diagnostic and stack trace. This is transformative because these bugs (use-after-free, data races, UB) are otherwise nondeterministic and surface as crashes *far* from their cause (§112).

### AddressSanitizer (ASan) — the essential one

```bash
g++ -fsanitize=address -g prog.cpp && ./a.out
```
Catches **memory errors**: heap/stack/global **buffer overflows**, **use-after-free**, **use-after-return**, **use-after-scope**, **double-free**, **invalid free**, and (with LeakSanitizer, included) **memory leaks**. When it detects one, it prints the exact location, the access type, and where the memory was allocated/freed. ~2× slowdown and ~3× memory — cheap enough to run all your tests under it.

> **ASan is the single highest-value tool for the memory bugs from Parts 2 and 5** (dangling pointers, use-after-free, buffer overflows). It turns "mysterious crash three function calls later" into "use-after-free of the object freed at line 47, accessed at line 92." *Run your test suite under ASan.*

### UndefinedBehaviorSanitizer (UBSan)

```bash
g++ -fsanitize=undefined -g prog.cpp && ./a.out
```
Catches many **undefined behaviors** (§110): **signed integer overflow**, **null pointer dereference**, **misaligned access**, **out-of-bounds shifts** (`x << 32`), **invalid enum/bool values**, **division by zero**, **invalid casts**. Low overhead — often combinable with ASan (`-fsanitize=address,undefined`). The direct runtime defense against the §110 villain.

### ThreadSanitizer (TSan) — for concurrency

```bash
g++ -fsanitize=thread -g prog.cpp && ./a.out
```
Catches **data races** (Part 10 §97 — the UB at the heart of concurrency bugs) and some **deadlocks**. It tracks the happens-before relationships (Part 10 §99) and reports when two threads access the same memory without synchronization, one writing. ~5–15× slowdown and high memory — but *indispensable* for concurrent code, because data races are otherwise nearly impossible to find (nondeterministic, timing-dependent). TSan is *the* answer to "my multithreaded code works in testing but corrupts data in production."

### MemorySanitizer (MSan)

```bash
clang++ -fsanitize=memory -g prog.cpp && ./a.out   # Clang only
```
Catches **reads of uninitialized memory** (Part 2 §13). Clang-only and requires *all* code (including the standard library) to be instrumented, which limits its use — but uniquely catches uninitialized-read bugs ASan misses.

> **You can't combine ASan, TSan, and MSan** (they're mutually exclusive — each instruments memory differently). ASan + UBSan combine well. The typical workflow: run tests under (ASan + UBSan) *and* separately under TSan.

### Valgrind — the older alternative

```bash
valgrind --leak-check=full ./prog       # Memcheck: leaks, invalid access, uninitialized reads
valgrind --tool=helgrind ./prog         # Helgrind: data races / lock-order errors
```
**Valgrind (Memcheck)** predates sanitizers and works by **dynamic binary instrumentation** — it runs your *unmodified* binary in a virtual machine, so **no recompilation needed**, catching leaks, invalid accesses, and uninitialized reads. The trade-off: it's *much* slower (~10–50×) and its diagnostics are sometimes less precise than ASan's.

> **Sanitizers vs Valgrind:** sanitizers are usually preferred today — faster, more precise, and they catch some bugs Valgrind misses (stack overflows, use-after-return). Valgrind's edge: no recompile (useful for binaries you can't rebuild) and it catches some leaks/uninitialized cases without source access. Many shops use both. **The non-negotiable practice: run your tests under sanitizers in CI** — it's the most effective bug-prevention measure available for C++.

| Tool | Catches | Recompile? | Slowdown |
|------|---------|-----------|----------|
| **ASan** | use-after-free, buffer overflow, leaks | yes (`-fsanitize=address`) | ~2× |
| **UBSan** | signed overflow, null deref, bad shifts, etc. | yes (`-fsanitize=undefined`) | low |
| **TSan** | data races, some deadlocks | yes (`-fsanitize=thread`) | ~5–15× |
| **MSan** | uninitialized reads | yes (Clang only) | ~3× |
| **Valgrind** | leaks, invalid access, uninit, races | **no** | ~10–50× |

## Bad → Better → Best

**Bad** — ship without dynamic analysis; chase nondeterministic crashes in production:
```bash
g++ -O2 prog.cpp && ./a.out    # passes... then segfaults intermittently in production
```

**Better** — run under ASan + UBSan during development:
```bash
g++ -fsanitize=address,undefined -g prog.cpp && ./a.out   # catches the memory/UB bug at its source
```

**Best** — sanitizers in CI; TSan for concurrent code; the full matrix:
```bash
# CI runs the test suite under multiple sanitizer configurations:
g++ -fsanitize=address,undefined -g tests.cpp && ./tests   # memory + UB
g++ -fsanitize=thread -g tests.cpp && ./tests              # data races (separate build)
```

## Real-world relevance

- **Sanitizers in CI** are standard at every serious C++ shop — Google, LLVM, Chromium run massive sanitizer fleets continuously; they've found tens of thousands of bugs.
- **ASan and TSan** are the primary defenses against the two scariest C++ bug classes (memory corruption and data races) — the ones that cause security vulnerabilities and production outages.
- **Fuzzing + sanitizers** (libFuzzer/AFL feeding inputs to an ASan/UBSan build) is the industry-standard way to find security bugs in parsers and protocol handlers.

## Interview relevance

#### Easy

- What does AddressSanitizer catch? How do you enable it?
- Which sanitizer finds data races?

#### Medium

- Why are sanitizers better than a debugger for finding use-after-free or data races? (Root cause vs symptom.)
- What's the trade-off between sanitizers and Valgrind?

#### Hard

- Describe the sanitizer suite (ASan, UBSan, TSan, MSan): what each catches (mapping to the bug classes from Parts 2, 5, 10, and §110), their overheads, which combine, and why running tests under sanitizers in CI is the single most effective C++ bug-prevention practice. Then contrast with Valgrind's instrumentation approach.

---

# 114. Profiling

## Concept overview

### Measure, don't guess

The cardinal rule of optimization, from Donald Knuth:

> "Premature optimization is the root of all evil. Yet we should not pass up our opportunities in that critical 3%."
> — **Donald Knuth**, *Structured Programming with go to Statements* (1974)

The point isn't "never optimize" — it's **profile first to find the actual hotspot**, because programmers are notoriously bad at guessing where time goes. Typically a tiny fraction of code (the "critical 3%," or the 80/20 rule) dominates runtime; optimizing anything else is wasted effort that adds complexity for no gain. **Profile → find the hotspot → optimize it → measure again.**

### Profiler types

- **Sampling profilers** (statistical): periodically interrupt the program and record the current stack. Low overhead (run on production-like loads), gives a statistical picture of where time is spent. Tools: **`perf`** (Linux — the standard), **Instruments** (macOS), **Intel VTune**, **Visual Studio Profiler**, `gprof` (older).
- **Instrumentation profilers** (exact): inject counters at function entry/exit for precise call counts and timings. Higher overhead (perturbs timing). Tool: **Callgrind** (Valgrind) — exact, but slow.

```bash
perf record ./prog        # sample the program
perf report               # interactive breakdown of where time went
perf stat ./prog          # summary: cycles, cache misses, branch mispredictions
```

### Flame graphs

A **flame graph** (Brendan Gregg) visualizes profiling data: the x-axis is the proportion of samples (wider = more time), the y-axis is stack depth. You instantly see which call paths dominate. It's the standard way to read sampled profiles — find the widest boxes near the top and you've found your hotspots.

### Beyond time: cache and branches

Modern performance is often dominated not by instruction count but by **memory access patterns** (Part 2 §15–16, Part 5 §54). `perf stat` exposes hardware counters:
- **Cache misses** — accessing memory not in cache (hundreds of cycles each). The reason `vector` beats `list` (Part 9 §88) and struct layout matters (Part 2 §15). A cache-miss-bound loop won't speed up by reducing instructions — you must improve *locality*.
- **Branch mispredictions** — when the CPU guesses a branch wrong (pipeline flush). Data-dependent branches in hot loops hurt; sometimes branchless code or sorting data helps.
- **False sharing** (Part 5 §54) — shows up as unexpected cache-coherency traffic in multithreaded profiles.

### Microbenchmarking — and its pitfalls

For measuring small pieces of code, use a framework like **Google Benchmark** rather than ad-hoc `chrono` timing, because naive benchmarks are riddled with traps:
- **The compiler optimizes the benchmark away** — if the result isn't used, dead-code elimination (§111) removes the code you're timing. (Benchmark frameworks provide `DoNotOptimize`/`ClobberMemory` to prevent this.)
- **Warmup / cold cache** — the first run is slower (cold cache, branch predictor untrained); measure steady state.
- **Noise** — run many iterations, report statistics, control for CPU frequency scaling and other processes.

```cpp
#include <benchmark/benchmark.h>
static void BM_Sort(benchmark::State& state) {
    for (auto _ : state) {                  // the framework times this loop, handles warmup/iterations
        auto v = makeData(state.range(0));
        std::sort(v.begin(), v.end());
        benchmark::DoNotOptimize(v);        // prevent the optimizer from eliding the work
    }
}
BENCHMARK(BM_Sort)->Range(8, 8<<10);
```

### The optimization workflow

1. **Establish a baseline** measurement (and a representative workload).
2. **Profile** to find the hotspot (don't guess).
3. **Optimize** the hotspot — algorithm first (a better Big-O beats micro-tuning), then data layout/cache, then micro-optimizations.
4. **Measure again** to confirm the gain (and that you didn't regress elsewhere).
5. **Verify zero-overhead** of abstractions on godbolt (§111) where relevant.

## Real-world relevance

- **`perf` + flame graphs** are the standard Linux performance workflow; every performance-sensitive team uses them.
- **The "measure first" discipline** prevents the rampant waste of optimizing non-hotspots — a constant real-world failure mode.
- **Cache-miss profiling** drives data-oriented design in games/HPC (Part 2/5) — the dominant performance lever once algorithms are sound.
- **Microbenchmark pitfalls** (dead-code elimination, warmup) cause real "my optimization made no difference / impossible 0ns result" confusion — Google Benchmark exists to handle them.

## Interview relevance

#### Easy

- Why profile before optimizing?
- What's the difference between a sampling and an instrumentation profiler?

#### Medium

- What does a flame graph show? How do you read it?
- Why might a hot loop not speed up when you reduce its instruction count? (Cache-bound — memory, not compute.)

#### Hard

- Describe the optimization workflow (baseline → profile → optimize hotspot → re-measure), why "measure don't guess" matters (the 80/20 reality), the role of cache misses and branch mispredictions beyond raw instruction count, and the microbenchmarking pitfalls (dead-code elimination, warmup) that a framework like Google Benchmark addresses.

---

# 115. Part 11 Cheat Sheet

### Exceptions

- `throw` by value, `catch` by **const reference** (by-value catch *slices*). `std::exception` hierarchy (`logic_error`/`runtime_error`/`bad_alloc`/…); `what()` is the message. Bare `throw;` rethrows; `catch(...)` catches all.
- **Stack unwinding** runs destructors of all automatic objects between throw and catch (reverse order) → RAII makes cleanup automatic (no `finally` needed).
- **`noexcept`** = hard promise; throwing from it → `std::terminate`. Destructors implicitly `noexcept`; moves *should* be (Part 8 §79). Modern ABIs = **zero-cost on the happy path**, expensive on throw → use exceptions for *exceptional* cases, not control flow. Don't throw across ABI/C boundaries.

### Exception safety guarantees

- **No-throw** (destructors, swap, moves — mark `noexcept`) > **Strong** (commit-or-rollback; via **copy-and-swap**) > **Basic** (no leaks, valid state; **RAII gives it free**) > **No guarantee** (avoid).
- `vector::push_back` = strong guarantee (needs `noexcept` move, else copies — Part 8 §79).

### Error handling

- **Exceptions** (exceptional, far-propagating, can't-ignore) | **error codes** (ABI boundaries; use `[[nodiscard]]`) | **`std::optional`** (maybe-a-value) | **`std::expected<T,E>`** (C++23 — value-or-error, composable `and_then`/`or_else`/`transform`) | **`assert`** (programmer bugs; off in release via `NDEBUG`) | **Contracts** (C++26 `pre`/`post`/`contract_assert`).
- Guideline: exceptions for the exceptional & unrecoverable-locally; `expected`/`optional` for expected/recoverable failures; assertions for bugs.

### Undefined behavior

- **UB = no requirements; anything may happen.** ≠ unspecified (impl picks, undocumented) ≠ implementation-defined (impl picks, documented).
- Exists for **performance** (compiler assumes UB never happens → optimizes) + **portability**. **Killer insight:** the compiler *weaponizes* UB — it deletes "impossible" checks, time-travels effects (Linux null-check-removal CVE). UB causes "works in `-O0`, breaks in `-O2`."
- Canonical: signed overflow (unsigned wraps — defined), OOB access, use-after-free, null deref, uninitialized read, **data race** (Part 10), dangling ref, strict-aliasing violation, bad shifts. **Defend:** sanitizers, `-Wall -Wextra`, safe abstractions (`.at()`, smart ptrs, span, RAII), `constexpr` (UB → compile error).

### Optimization

- **As-if rule**: any transform legal if observable behavior of a *UB-free* program is unchanged → zero-overhead abstractions.
- `-O0` (debug) / **`-O2`** (standard release) / `-O3` (not always faster) / `-Os` (size) / `-Ofast` (breaks IEEE float!). Inlining, const folding, DCE, vectorization, devirtualization, RVO. **LTO** (`-flto`, cross-TU) + **PGO** (profile-guided).
- **UB + optimization = build-dependent misbehavior**; UB-free code behaves identically across `-O` levels (only faster) — different behavior across levels ⇒ you have UB.

### Debugging

- `-g` for symbols, debug at `-O0`/`-Og`. **GDB**/**LLDB**/VS. `break`/`run`/`step`(into)/`next`(over)/`continue`/`print`/`backtrace`/`watch`. **Segfault (SIGSEGV)** = bad memory (null/dangling/OOB/stack overflow); cause often *earlier* than crash → sanitizers find the root. Read the **first** compiler error; concepts (Part 7 §70) fix template-error spew. Method: reproduce → isolate (`git bisect`) → hypothesize → test.

### Sanitizers & profiling

- **ASan** (use-after-free, overflow, leaks; ~2×) + **UBSan** (signed overflow, null deref, …; low) — combine & run in CI. **TSan** (data races — Part 10; ~5–15×). **MSan** (uninit reads; Clang). **Valgrind** (no recompile, ~10–50×). Can't combine ASan/TSan/MSan. *Run tests under sanitizers in CI — the #1 bug-prevention practice.*
- **Profile before optimizing** (Knuth's "premature optimization…"). Sampling (`perf` + flame graphs) vs instrumentation (Callgrind). Watch **cache misses**/branch mispredictions (often dominate, not instruction count). Microbench with Google Benchmark (`DoNotOptimize`; beware dead-code elimination/warmup). Workflow: baseline → profile → optimize hotspot (algorithm > layout > micro) → re-measure.

### Frequently forgotten facts

- Catch by value slices; throw by value. `noexcept` violation → terminate (not catchable).
- RAII gives the basic guarantee free; copy-and-swap gives the strong guarantee.
- Signed overflow is UB; unsigned wraps. UB can delete code *before* it and break safety checks.
- "Works in debug, breaks in release" ⇒ almost certainly UB → run UBSan/ASan.
- Run tests under sanitizers in CI. Profile before optimizing; cache misses often dominate.

---

# 116. Sources & Further Reading

### Primary / authoritative

- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **E** (error handling — E.1–E.30, exceptions, RAII, the guarantees, `noexcept`), **E.6** (RAII for exception safety), and the discussion of exceptions vs error codes; **Per** (performance — measure first, don't optimize prematurely).
- **Herb Sutter**, *Exceptional C++* and *More Exceptional C++* — the definitive treatment of exception safety guarantees and the copy-and-swap technique (Dave Abrahams' guarantees are formalized here).
- **cppreference.com**: `.../language/exceptions`, `.../error/exception`, `.../language/noexcept`, `.../utility/expected` (C++23), `.../language/ub`, `.../language/as_if`, `.../language/contracts` (C++26).

### Undefined behavior & optimization (essential)

- **Chris Lattner**, *"What Every C Programmer Should Know About Undefined Behavior"* (LLVM blog, 3 parts) — *the* canonical explanation of why the compiler exploits UB, with the null-check-removal and signed-overflow examples (the source material for §110).
- **John Regehr**, *"A Guide to Undefined Behavior in C and C++"* (blog series) — exhaustive, rigorous, the definitive deep dive.
- **CppCon**: *"Garbage In, Garbage Out: Arguing about Undefined Behavior"* (Chandler Carruth) and *"Optimizing the compiler"* talks.

### Tooling

- **Google Sanitizers documentation** (`https://github.com/google/sanitizers`) — ASan, TSan, MSan, UBSan official docs.
- **Valgrind manual** (`https://valgrind.org/docs/`) — Memcheck, Helgrind, Callgrind.
- **Brendan Gregg**, *Systems Performance* and his flame-graph work (`https://www.brendangregg.com/`) — the definitive resource for `perf` and profiling.
- **Google Benchmark** (`https://github.com/google/benchmark`) — microbenchmarking done right.
- **GDB/LLDB** documentation; **Compiler Explorer** (`https://godbolt.org/`) — verify optimization/zero-overhead (referenced throughout this course).

### Books & talks

- **Scott Meyers**, *Effective Modern C++* — Item 14 (`noexcept`), and the move/exception-safety interactions (Part 8).
- **CppCon — "Back to Basics" track**: *"Exception Handling," "Error Handling," "Undefined Behavior," "Debugging," "Sanitizers," "Practical Performance."*

### Standards background (from Part 1)

- Exceptions, `noexcept`, `static_assert`, the exception hierarchy: **C++11** (`noexcept`) / earlier (exceptions = C++98). `std::optional`: **C++17**. **`std::expected`: C++23.** **Contracts (`pre`/`post`/`contract_assert`): C++26** (forthcoming — verify compiler support). Sanitizers, Valgrind, `perf`, optimization levels are compiler/tooling features, not standard library — check your toolchain.

---

> **End of Part 11.** Next — the final stretch. **Part 12: Engineering at Scale** — design patterns in modern C++, the SOLID principles, a CMake deep dive, package managers, unit testing, logging, and large-codebase organization (PImpl, modules, dependency management). Then **Part 13: Appendices** — the glossary, the consolidated interview-question banks, the output-prediction bank, the tricky-questions chapter, cheat sheets, the language-feature timeline, and the production/code-review checklists. Say the word for Part 12.
