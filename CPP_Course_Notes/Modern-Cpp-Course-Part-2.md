# Modern C++ — Complete Course Notes

# Part 2 — The Object Model & Values

> Continues from **Part 1 — From Source to Executable**. You now know how `.cpp` files become a running program (translation units, the ODR, linking, mangling, build systems). This part goes *inside* that running program: what a variable physically is, how the type system works from the ground up, where every byte lives, and the reference / pointer / `const` / array / string machinery that *every* later chapter (objects, templates, the STL, concurrency) silently depends on.

---

## How to read this part

If Part 1 was "the program as an artifact the toolchain builds," Part 2 is "the program as a region of memory the CPU executes." The throughline is a single question: **where does this value live, how long does it live, who is allowed to touch it, and what does it cost?** Variables, types, the stack/heap split, references, pointers, and `const` are all different answers to that question. Strings get their own treatment at the end because `std::string` is the perfect worked example of every idea in the part — storage duration, ownership, layout, and the modern `string_view` "borrow" pattern.

> **Prerequisite recap from Part 1 you'll lean on here:** *storage duration & linkage* (a variable's lifetime and cross-TU visibility), and *the ODR* (definitions vs declarations). We'll connect to them directly when we hit `static`, `extern`, and `constexpr`.

## Table of contents (Part 2)

13. [Variables](#13-variables)
14. [Types](#14-types)
15. [Memory Layout](#15-memory-layout)
16. [Stack vs Heap](#16-stack-vs-heap)
17. [References](#17-references)
18. [Pointers](#18-pointers)
19. [`const` Correctness](#19-const-correctness)
20. [Arrays](#20-arrays)
21. [Strings (C-strings)](#21-strings-c-strings)
22. [`std::string`](#22-stdstring)
23. [Part 2 Cheat Sheet](#23-part-2-cheat-sheet)
24. [Sources & Further Reading](#24-sources--further-reading)

---

# 13. Variables

## Concept overview

### What a variable *actually* is

Strip away the syntax and a variable is **a name bound to a typed region of storage**. Three independent properties define every variable, and almost every bug and interview question in this chapter comes from getting one of them wrong:

1. **Type** — how many bytes the region occupies and how the bit pattern is *interpreted* (an `int` and a `float` of the same bits mean wildly different numbers).
2. **Storage duration** — *when* the storage is allocated and freed (its lifetime).
3. **Linkage** — *which translation units* can refer to the name (from Part 1: external, internal, or none).

The C++ standard formalizes this with the term **object**: a region of storage with a type and a lifetime. (Note: "object" in C++ does *not* mean "instance of a class" — a plain `int` is an object. This trips up people coming from Java.)

### Declaration vs definition (recap, sharpened)

From Part 1: a **declaration** introduces a name; a **definition** also allocates storage / provides a body. For variables:

```cpp
extern int g;     // declaration only — "g exists somewhere" (no storage here)
int g;            // definition — allocates storage for g
int x = 5;        // definition + initialization
```

The ODR consequence (Part 1, §7) is concrete here: a non-`inline` namespace-scope variable must be *defined* in exactly one TU; declare it `extern` in a header, define it once in a `.cpp`.

### Storage duration — the four kinds

This is the single most important table in the chapter. It determines lifetime, which determines correctness.

| Storage duration | Lives from / until | How you get it | Where (typically) |
|------------------|--------------------|----------------|-------------------|
| **Automatic** | entering / leaving its scope | ordinary local variable | **stack** |
| **Static** | program start / program end | `static` or namespace-scope variable | **data / BSS segment** |
| **Thread** | thread start / thread end | `thread_local` | per-thread storage |
| **Dynamic** | `new` / `delete` (or smart-ptr) | `new`, `make_unique`, etc. | **heap** |

```cpp
int g = 1;                  // static duration (global): alive whole program
void f() {
    int a = 2;              // automatic: alive only during this call to f
    static int s = 3;       // static duration, but LOCAL scope (init once, persists)
    thread_local int t = 4; // one independent copy per thread
    int* p = new int(5);    // dynamic: alive until you delete p (you own its lifetime)
    delete p;
}
```

> **The `static` local subtlety** (a perennial interview favorite): `static int s = 3;` inside a function is initialized **exactly once**, on first control-flow reach, and retains its value across calls. Since C++11 this initialization is also **thread-safe** (the "magic statics" guarantee) — the compiler inserts a guard so two threads racing into `f` the first time won't double-initialize `s`. Pre-C++11 this was a classic data race.

### Scope vs lifetime — not the same thing

- **Scope** is a *compile-time* region of source text where a name is visible.
- **Lifetime** is a *runtime* span during which storage is valid.

They usually coincide for locals, but a `static` local has *function scope* yet *whole-program lifetime* — and a heap object has *whole-program-capable lifetime* but its *pointer* has ordinary scope. Confusing the two is the root of dangling-pointer bugs (§18).

## The initialization minefield

C++ initialization is notoriously baroque — there are (depending how you count) about six forms, and the differences are not cosmetic. This is one of the highest-yield topics for OA "predict the output" questions.

```cpp
int a;            // DEFAULT initialization — for a local: INDETERMINATE value (garbage!)
int b = 5;        // COPY initialization
int c(5);         // DIRECT initialization
int d{5};         // LIST (brace) initialization  — C++11
int e{};          // VALUE initialization via braces — guaranteed 0
int f = {};       // also value initialization — 0
int g = int();    // value initialization — 0
```

The critical, bug-causing facts:

- **A local `int a;` is uninitialized** — it holds whatever garbage was on the stack. Reading it is undefined behavior. (A *global* `int a;` is zero-initialized, because static-duration objects are always zero-initialized first. This asymmetry is a classic trap.)
- **Brace initialization `{}` forbids narrowing.** `int x{3.5};` is a *compile error* (double→int loses data), whereas `int x = 3.5;` silently truncates to 3. This is *why* modern C++ prefers braces — it turns a silent bug into a compile error.

```cpp
int x = 3.5;   // OK, x == 3   (silent narrowing — dangerous)
int y{3.5};    // ERROR: narrowing conversion — caught at compile time (good!)
```

### The Most Vexing Parse

The single most famous C++ syntax trap, and it lives right here in initialization:

```cpp
struct Timer {};
struct Widget { Widget(Timer); };

Widget w(Timer());   // You THINK: construct w from a temporary Timer.
                     // C++ SEES: declare a FUNCTION w returning Widget,
                     //           taking a (pointer to function returning Timer).
```

Because anything that *can* be parsed as a declaration *is* parsed as a declaration, `Widget w(Timer());` declares a function, not a variable. The fix is braces — which can't be a function declaration:

```cpp
Widget w{Timer{}};   // unambiguous: w is a Widget. (Another reason to love braces.)
```

> **Bjarne Stroustrup's own framing**, on why `{}` initialization was added in C++11: it provides "a uniform and general way" to initialize anything — fixing both the narrowing hole and the most-vexing-parse. (Paraphrased from *The C++ Programming Language*, 4th ed.) This is the "uniform initialization" pitch — though in practice `auto x{...}` and `vector<int> v{...}` have their own quirks (the `initializer_list` hijack), so "always use braces" is good advice with footnotes.

## `auto` — let the compiler write the type

`auto` (C++11) deduces a variable's type from its initializer, using the same rules as template argument deduction (Part 7). It's not dynamic typing — the type is fixed at compile time; you just don't spell it.

```cpp
auto i = 42;             // int
auto d = 42.0;           // double
auto s = "hi";           // const char*  (NOT std::string — string literals are char arrays!)
auto v = std::vector<int>{1,2,3};
for (auto it = v.begin(); it != v.end(); ++it) { /* it is the verbose iterator type */ }
```

Two deduction facts that cause real bugs:

- **`auto` strips top-level `const` and references by default.** `const int& r = x; auto a = r;` makes `a` a *plain `int` copy*, not a `const int&`. To preserve them: `auto& a = r;` or `decltype(auto)`.
- **`auto` with `{}` is special**: `auto x{1};` is `int` (since C++17), but `auto x = {1};` is `std::initializer_list<int>` — a genuine gotcha.

> **Best practice (Herb Sutter's "Almost Always Auto"):** prefer `auto` for locals where the type is obvious or verbose, because it guarantees initialization (you can't write `auto x;`) and avoids implicit conversions. Use explicit types where the reader needs the type spelled out for clarity.

## Bad → Better → Best

**Bad** — uninitialized local read; silent narrowing; vexing-parse risk:
```cpp
int count;                 // garbage
total += count;            // UB: reading an indeterminate value
int pixels = 3.99 * dpi;   // silent truncation
```

**Better** — always initialize; use the value explicitly:
```cpp
int count = 0;
int pixels = static_cast<int>(3.99 * dpi);   // intent of truncation is explicit
```

**Best** — braces to catch narrowing, `auto` to guarantee initialization:
```cpp
auto count = 0;            // can't be left uninitialized
int pixels{static_cast<int>(3.99 * dpi)};    // narrowing-checked, explicit cast
```

## Real-world relevance

- **Uninitialized-read bugs** are a top source of nondeterministic crashes ("works in debug, fails in release") because debug builds often zero-fill the stack while release builds don't. AddressSanitizer/MemorySanitizer (Part 11) exist largely to catch these.
- **`static` locals** implement lazy singletons (the "Meyers singleton," Part 12) and one-time initialization across all of systems C++.
- **`thread_local`** backs per-thread caches, error-state (`errno`-like), and allocator arenas in high-performance servers.

## Interview relevance

#### Easy

- What are the four storage durations? Which uses the stack and which the heap?
- What's the difference between a declaration and a definition of a variable?

#### Medium

- Why does `int x{3.5};` fail to compile but `int x = 3.5;` succeed? Which do you prefer and why?
- Explain the "magic statics" guarantee for `static` local variables since C++11.

#### Hard

- Explain the Most Vexing Parse with an example, why the compiler resolves it the way it does, and two ways to avoid it.

##### Output prediction question

```cpp
#include <iostream>
int g;                         // global
int main() {
    int l;                     // local
    std::cout << g << '\n';    // line A
    std::cout << l << '\n';    // line B
}
```

**Expected output:** Line A prints `0`. Line B prints **an indeterminate value** (often 0 in debug, garbage in release) — and reading `l` is **undefined behavior**.

**Reasoning.** `g` has static storage duration → zero-initialized before `main`. `l` has automatic storage duration with default initialization → **no** zero-init for a fundamental type; it holds whatever was on the stack. **Interview tip:** the *correct* answer is not "it prints garbage" but "line B is UB; any output (including 0, or a crash) is permitted." Saying "UB" signals you understand the standard, not just the common behavior. **Common mistake:** assuming locals are zero-initialized like globals.

---

# 14. Types

## Concept overview

### Why a static type system at all

C++ is **statically and strongly typed**: every expression has a type known at compile time, and the compiler uses it to choose machine instructions, sizes, and operations. This is the foundation of the zero-overhead promise from Part 1 — because the compiler knows `x` is an `int32`, it emits a single `add` instruction with no runtime type check, no boxing, no dispatch. The price is rigidity; the payoff is speed and a large class of bugs caught before the program runs.

### The type taxonomy

```
                              C++ TYPES
            ┌───────────────────┴────────────────────┐
       FUNDAMENTAL                                 COMPOUND
   ┌────────┼─────────────┐            ┌───────┬──────┬────────┬───────┬──────┐
 void  arithmetic    nullptr_t      pointer  ref  array  function  enum  class/
        ┌────┴────┐                                                        struct/
   integral   floating                                                     union
   ┌────┴───┐  (float,
  bool char  double,
  short int   long double)
  long longlong
  (signed/unsigned)
```

### Integral types and the "at least" guarantee

C++ does **not** fix integer sizes; it fixes *minimum* sizes and a *relative ordering*. This is a portability landmine inherited from C's "run on any machine" goal.

| Type | Guaranteed *at least* | Typical on 64-bit Linux/x86-64 |
|------|-----------------------|-------------------------------|
| `char` | 1 byte (≥ 8 bits) | 1 byte |
| `short` | 16 bits | 2 bytes |
| `int` | 16 bits | 4 bytes |
| `long` | 32 bits | **8** bytes (Linux) / **4** bytes (Windows!) |
| `long long` | 64 bits | 8 bytes |

> **The `long` trap:** `long` is 8 bytes on 64-bit Linux/macOS but **4 bytes on 64-bit Windows** (LLP64 vs LP64 data models). Code that assumes `sizeof(long)==8` breaks silently when ported. This is why portable code uses fixed-width types.

The fix — **fixed-width integers** from `<cstdint>` (C++11):

```cpp
#include <cstdint>
std::int32_t  exactly_32_bits;   // exactly 32 bits, everywhere
std::uint64_t exactly_64_bits;   // exactly 64 bits, unsigned
std::int_fast32_t fast;          // "at least 32 bits, fastest such on this CPU"
std::size_t       n;             // unsigned, big enough to index any array (sizeof returns this)
```

### Signed/unsigned and the conversion rules that bite

The infamous bug that every C++ engineer eventually ships:

```cpp
std::vector<int> v = {1, 2, 3};
for (int i = 0; i < v.size() - 1; ++i) { /* ... */ }   // looks fine...
// v.size() is size_t (UNSIGNED). If v were empty, v.size()-1 == 0u - 1 == HUGE (e.g. 2^64-1)
// → loop runs ~forever / out of bounds.
```

When signed and unsigned mix in an expression, the signed value is **converted to unsigned** (under the usual arithmetic conversions), so `-1` becomes a giant positive number. Compilers warn with `-Wsign-compare`; modern code uses `std::ssize()` (C++20) or ranges to avoid the comparison entirely.

> **Integer promotion** is a related rule: types smaller than `int` (`char`, `short`, `bool`) are *promoted to `int`* before arithmetic. So `char a=100, b=100; a+b` is computed as `int` (200), no overflow — but assigning back to a `char` may overflow. This explains many "why is `std::cout << someChar + 0` an int?" surprises.

### Floating point — IEEE 754 and why `==` lies

`float` (32-bit) and `double` (64-bit) follow IEEE 754. The essential, bug-causing truth: **most decimal fractions are not representable exactly in binary.**

```cpp
#include <iostream>
int main() {
    std::cout << (0.1 + 0.2 == 0.3 ? "equal" : "NOT equal") << '\n';  // prints: NOT equal
    std::cout.precision(17);
    std::cout << 0.1 + 0.2 << '\n';   // 0.30000000000000004
}
```

`0.1`, `0.2`, `0.3` each round to the nearest representable `double`; the rounding errors don't cancel. **Never compare floats with `==`**; compare within a tolerance (epsilon) appropriate to your magnitudes. This is why money is never stored in `double` (use integer cents or a decimal type) — a lesson banks learned expensively.

### `char` and the text types

- `char` may be **signed or unsigned** — implementation-defined! `char`, `signed char`, `unsigned char` are *three distinct types*. For raw bytes, prefer `unsigned char` or `std::byte` (C++17).
- `char8_t` (C++20, UTF-8), `char16_t`, `char32_t` (C++11), `wchar_t` — the Unicode-aware character types.

### `enum` vs `enum class` (scoped enums)

```cpp
enum Color      { Red, Green, Blue };          // OLD: unscoped — leaks names, implicit int conversion
enum class Suit { Hearts, Spades, Clubs };     // C++11: scoped — safer

int x = Red;                  // OK (bad): unscoped enum converts to int implicitly
// int y = Suit::Hearts;      // ERROR: scoped enum does NOT implicitly convert — good!
Suit s = Suit::Hearts;        // must qualify with Suit::
```

`enum class` fixed two real problems: name collisions (two unscoped enums can't both have `Red`) and accidental integer conversions. **Always prefer `enum class`** in modern code.

| | unscoped `enum` | scoped `enum class` |
|---|----------------|---------------------|
| Names leak into enclosing scope | Yes (`Red` usable directly) | No (`Suit::Hearts` required) |
| Implicit conversion to `int` | Yes (dangerous) | No (must `static_cast`) |
| Can specify underlying type | C++11+ | Yes |
| Forward-declarable | only with explicit underlying type | Yes |

### Type conversions and the four named casts

Implicit conversions (promotions, standard conversions, user-defined) happen silently; explicit conversions use the four C++ casts, which **replace the dangerous C-style `(type)x` cast** by making *intent* explicit and *searchable*:

| Cast | Purpose | Safety |
|------|---------|--------|
| `static_cast<T>(x)` | well-defined conversions (numeric, up/down-cast in a known hierarchy, `void*`→`T*`) | compile-time checked; safe-ish |
| `const_cast<T>(x)` | add/remove `const`/`volatile` only | UB if you *write* through a cast-away of an originally-`const` object |
| `reinterpret_cast<T>(x)` | bit-pattern reinterpretation (pointer↔integer, unrelated pointer types) | **dangerous**, implementation-defined |
| `dynamic_cast<T>(x)` | safe downcast in a **polymorphic** hierarchy (uses RTTI) | runtime-checked; returns `nullptr`/throws on failure |

```cpp
double d = 3.9;
int i = static_cast<int>(d);          // 3 — explicit, searchable, intent clear

const int c = 5;
int& bad = const_cast<int&>(c);       // legal cast, but WRITING bad is UB (c is truly const)

void* raw = std::malloc(4);
int* p = reinterpret_cast<int*>(raw); // bit reinterpretation — you take responsibility
```

> **Why not the C cast `(int)d`?** Because `(T)x` silently tries `const_cast`, then `static_cast`, then `reinterpret_cast` in turn — so it can do something far more dangerous than you intended, and you can't grep for it. The named casts are a core-guideline rule: they make dangerous conversions *visible*.

### `decltype` — the type of an expression

```cpp
int x = 0;
decltype(x)   a;     // int
decltype((x)) b = x; // int&  — the extra parens make it an lvalue expression → reference!
decltype(auto) c = x;// follows decltype rules in deduction (preserves ref/const)
```

`decltype` is the precision tool for generic code where you must capture *exactly* the type (including reference-ness) of an expression — heavily used in templates (Part 7). The `decltype((x))` vs `decltype(x)` distinction (parenthesized name → reference) is a beloved interview trap.

## Real-world relevance

- **Fixed-width types** are mandatory in network protocols, file formats, and embedded registers — anywhere bytes have a defined meaning across machines.
- **`enum class`** models states/flags safely in state machines, protocol opcodes, error codes.
- **Float epsilon comparison** is core to graphics, physics engines, and scientific computing; "never `==` floats" is engraved on every game-engine math library.
- **The named casts** are how codebases stay auditable — security reviews grep for `reinterpret_cast` and `const_cast` as red flags.

## Interview relevance

#### Easy

- Is `int` guaranteed to be 4 bytes? What does the standard actually guarantee?
- Why is `0.1 + 0.2 == 0.3` false?

#### Medium

- Explain the four named casts and when to use each. Why are they preferred over C-style casts?
- What's the difference between `enum` and `enum class`, and why prefer the latter?

#### Hard

- Walk through the signed/unsigned bug in `for (int i = 0; i < v.size() - 1; ++i)` when `v` is empty. Explain the conversion rule that causes it and three idiomatic fixes.

##### Output prediction question

```cpp
#include <iostream>
int main() {
    unsigned int u = 1;
    int s = -1;
    std::cout << (s < u ? "s smaller" : "u smaller or equal") << '\n';
}
```

**Expected output:**
```
u smaller or equal
```

**Reasoning.** In `s < u`, the `int` `s` (-1) and `unsigned int` `u` (1) are compared. The usual arithmetic conversions convert the signed operand to **unsigned**, so `-1` becomes `4294967295` (2³²−1). That is **not** `< 1`, so the false branch prints. **Common mistake:** expecting `-1 < 1` to be true. **Interview tip:** name the rule ("usual arithmetic conversions promote the signed operand to unsigned") and mention `-Wsign-compare` / `std::cmp_less` (C++20) as the principled fixes.

---

# 15. Memory Layout

## Concept overview

### The process address space

When your executable (built in Part 1) runs, the OS gives the process a virtual address space carved into **segments**. Knowing this map turns abstract "where does it live?" questions into a picture.

```
 HIGH addresses
 ┌───────────────────────────┐
 │           STACK           │  automatic-duration locals, call frames, return
 │             │             │  addresses. GROWS DOWNWARD ↓
 │             ▼             │
 │                           │
 │            ...            │  ← unmapped gap; stack and heap grow toward each other
 │                           │
 │             ▲             │
 │             │             │  GROWS UPWARD ↑
 │           HEAP            │  dynamic-duration objects (new/malloc). free store.
 ├───────────────────────────┤
 │      BSS (.bss)           │  uninitialized / zero-initialized globals & statics
 ├───────────────────────────┤
 │  DATA (.data)             │  initialized globals & statics (with nonzero init)
 ├───────────────────────────┤
 │   RODATA (.rodata)        │  string literals, const data (read-only)
 ├───────────────────────────┤
 │   TEXT / CODE (.text)     │  the machine code itself (read-only, executable)
 └───────────────────────────┘
 LOW addresses
```

Mapping it back to storage duration (§13):

| Where a variable lives | Storage duration | Example |
|------------------------|------------------|---------|
| `.text` | n/a (it's code) | function bodies |
| `.rodata` | static | `const char*` string literal contents |
| `.data` | static | `int g = 42;` (nonzero init global) |
| `.bss` | static | `int g;` (zero/uninit global — costs no space in the file) |
| heap | dynamic | `new int(5)` |
| stack | automatic | local `int a;` |

> **Why `.bss` is separate from `.data`:** zero-initialized globals don't need their zeros stored in the executable file — the loader just maps a zeroed region. This is why a global `int big[1'000'000];` adds essentially nothing to your binary size, while `int big[1'000'000] = {1, ...};` would bloat the file. A real interview-grade detail.

### Object representation: `sizeof`, alignment, and padding

Every type has a **size** (`sizeof`) and an **alignment** (`alignof`) — the address must be a multiple of the alignment. The compiler inserts **padding** between members so each is properly aligned, which means `sizeof(struct)` is often *larger* than the sum of its members.

```cpp
struct Bad {
    char  a;      // 1 byte  at offset 0
    // 3 bytes PADDING here so the int aligns to a 4-byte boundary
    int   b;      // 4 bytes at offset 4
    char  c;      // 1 byte  at offset 8
    // 3 bytes PADDING so the struct's size is a multiple of its alignment (4)
};                // sizeof(Bad) == 12, NOT 6!

struct Good {
    int   b;      // 4 bytes at offset 0
    char  a;      // 1 byte  at offset 4
    char  c;      // 1 byte  at offset 5
    // 2 bytes padding
};                // sizeof(Good) == 8
```

```
 Bad layout (12 bytes):           Good layout (8 bytes):
 [a][pad][pad][pad]               [b ][b ][b ][b ]
 [b ][b ][b ][b ]                 [a][c][pad][pad]
 [c][pad][pad][pad]
```

> **The lesson with teeth:** ordering members **largest-to-smallest** minimizes padding. In a struct allocated millions of times (game entities, network packets, database rows), this is the difference between fitting in cache and not. This is *the* canonical "cache-friendliness" interview point. Use `alignas(N)` to force alignment (e.g., 64-byte cache-line alignment to avoid false sharing in concurrency, Part 10).

### Endianness

Multi-byte values can be stored little-endian (least-significant byte first — x86, ARM default) or big-endian (network byte order). It matters only when you reinterpret raw bytes — serialization, networking, file formats. `std::endian` (C++20) lets you query it; `std::byteswap` (C++23) flips it.

## Bad → Better → Best (struct layout)

**Bad** — interleaved sizes, fat struct, poor cache density:
```cpp
struct Particle { char flag; double x; char type; double y; };  // lots of padding
```

**Better** — group by size, smallest gaps:
```cpp
struct Particle { double x, y; char flag, type; };  // doubles first, chars packed
```

**Best** — measure, and align hot data to cache lines when it's accessed concurrently:
```cpp
struct alignas(64) HotCounter { std::atomic<long> value; };  // own cache line, no false sharing
```

## Real-world relevance

- **Data-oriented design** in game engines (DOTS in Unity, ECS architectures) is largely about controlling memory layout for cache efficiency — `sizeof`/padding/alignment is its bread and butter.
- **Network/file protocols** require *exact* byte layout — `#pragma pack` or manual serialization, never relying on default struct layout (which varies by ABI, Part 1 §9).
- **Embedded** memory-mapped hardware registers depend on precise layout and alignment.

## Interview relevance

#### Easy

- Name the segments of a process's address space.
- Why might `sizeof(struct)` be larger than the sum of its members' sizes?

#### Medium

- Why is `int g;` (uninitialized global) free in terms of file size but `int g = 5;` is not?
- How would you reorder struct members to minimize size, and why does it matter?

#### Hard

- Explain alignment and padding from first principles. Given a struct, compute its size, then reorder for minimum size. Where does cache-line alignment (`alignas(64)`) help and what problem does it solve?

##### Output prediction question

```cpp
#include <iostream>
struct A { char c; int i; char d; };
int main() { std::cout << sizeof(A) << '\n'; }
```

**Expected output (typical 4-byte-`int` ABI):**
```
12
```

**Reasoning.** `c` at offset 0 (1 byte), then 3 bytes padding so `i` aligns to 4 → `i` at offset 4 (4 bytes), `d` at offset 8 (1 byte), then 3 bytes trailing padding so the whole struct's size is a multiple of its alignment (4). Total 12. **Common mistake:** answering 6 (sum of members). **Interview tip:** state the alignment requirement (`int` needs 4-byte alignment) and note the *trailing* padding exists so arrays of `A` keep every element aligned.

---

# 16. Stack vs Heap

## Concept overview

This is the decision you make, explicitly or implicitly, for *every* object you create. Competitive programming hides it (everything's a local or a global container); production code lives and dies by it.

### The stack

The **call stack** is a region of memory managed automatically as a LIFO structure of **stack frames**. Each function call pushes a frame containing its parameters, local variables, saved registers, and the return address; returning pops it.

```
 Call sequence: main() → compute(3) → helper()

   ┌──────────────────────┐  ← stack pointer (top), grows DOWN
   │ helper() frame        │     locals of helper
   ├──────────────────────┤
   │ compute(3) frame      │     param x=3, locals, return addr → into main
   ├──────────────────────┤
   │ main() frame          │     argc, argv, locals
   └──────────────────────┘  ← base of stack
```

Properties: **allocation is nearly free** (just move the stack pointer — one instruction), deallocation is automatic on scope exit (this is the mechanism RAII rides on, Part 4), it's **cache-hot** (contiguous, recently used), but it's **small** (typically 1–8 MB) and its lifetime is rigidly tied to scope.

### The heap (free store)

The **heap** is a large pool from which you request memory at runtime via `new`/`malloc`. *You* control the lifetime — and that's both its power and its peril.

```cpp
int* p = new int(42);   // request 4 bytes on the heap; p (on the stack) holds the address
// ... use *p ...
delete p;               // YOU must release it; forget → leak; double-delete → UB
```

Properties: **large** (gigabytes), **flexible lifetime** (outlives the creating scope — essential for data structures that grow or are returned), but allocation is **slow** (the allocator searches for a free block, may lock, may call the OS), **fragmentation-prone**, and **manual** — every `new` needs exactly one `delete`, on every path including exceptions. (Modern C++ answer: *don't write raw `new`* — use smart pointers / containers, Part 4–5. The heap is still used; you just stop managing it by hand.)

### Fragmentation, illustrated

```
 After many new/delete of varied sizes the heap can look like:
 [USED][free][USED][free ][USED][f][USED]
 Total free might be 1 MB, but no single CONTIGUOUS 512 KB block exists
 → a 512 KB allocation FAILS despite "enough" free memory. That's fragmentation.
```

This is why long-running servers and games often use **custom allocators / memory pools** (Part 5) — they sidestep general-purpose-allocator fragmentation.

### The comparison table

| Dimension | **Stack** | **Heap** |
|-----------|-----------|----------|
| Allocation cost | ~1 instruction (move SP) | search free list / syscall; can lock |
| Deallocation | automatic on scope exit | manual (`delete`) or via smart ptr |
| Size | small (MBs) | large (GBs) |
| Lifetime | tied to scope | controlled by you; can outlive scope |
| Fragmentation | none | yes |
| Cache behavior | excellent (contiguous, hot) | variable (scattered) |
| Failure mode | stack overflow (deep recursion, huge locals) | bad_alloc / leak / fragmentation |
| Thread safety | each thread has its own stack | shared; allocator must synchronize |

### When to use which

- **Stack** by default: small, scope-bounded objects. Faster, safer (auto-cleanup), cache-friendly.
- **Heap** when: the object must **outlive** its creating scope (returned from a factory, stored in a long-lived container), the size is **large** (a 10 MB buffer would overflow the stack), or the size is **only known at runtime** and large.

> **Rule of thumb (modern):** prefer automatic (stack) storage; when you need dynamic lifetime, prefer a *container* (`std::vector`) or a *smart pointer* (`std::unique_ptr`) that puts the data on the heap but manages the lifetime automatically (RAII). Raw `new`/`delete` is a teaching tool and a legacy pattern, not a daily practice.

## Bad → Better → Best

**Bad** — raw heap with a leak on the exception path:
```cpp
void process() {
    int* buf = new int[1000];
    risky();                 // if this throws, buf LEAKS — delete never runs
    delete[] buf;
}
```

**Better** — automatic storage when it fits:
```cpp
void process() {
    int buf[1000];           // on the stack — auto-freed, exception-safe, no leak
    risky();
}                            // (fine for small/bounded sizes; 1000 ints is OK)
```

**Best** — heap when you need it, but lifetime managed by RAII (no manual delete, exception-safe):
```cpp
void process() {
    std::vector<int> buf(1000);   // heap storage, automatic cleanup even if risky() throws
    risky();
}
```

## Real-world relevance

- **Stack overflow** from deep recursion is a real production crash — and why systems code prefers iterative algorithms or bounded recursion, and why some embedded systems forbid recursion entirely.
- **HFT and game engines** obsess over avoiding heap allocations in hot paths (an allocation can cost hundreds of nanoseconds and is nondeterministic) — hence object pools, arena allocators, and `inplace_vector` (C++26).
- **Memory leaks** in long-running services accumulate until OOM; this is why RAII and smart pointers (Part 5) are non-negotiable in modern C++.

## Interview relevance

#### Easy

- What's the difference between stack and heap allocation?
- Which is faster to allocate, and why?

#### Medium

- When should an object go on the heap rather than the stack? Give three concrete reasons.
- What is heap fragmentation and why can an allocation fail even with "enough" free memory?

#### Hard

- A function returns a pointer to a large buffer it created. Show the wrong (stack) version that dangles, the raw-heap version that leaks on exceptions, and the modern version that is correct, and explain the lifetime reasoning for each.

##### Output prediction question

```cpp
#include <iostream>
int* makeStackPtr() {
    int x = 42;
    return &x;            // returning address of a LOCAL
}
int main() {
    int* p = makeStackPtr();
    std::cout << *p << '\n';   // ???
}
```

**Expected output:** **Undefined behavior** — `x`'s stack frame is destroyed when `makeStackPtr` returns, so `*p` reads freed stack memory. It may print `42`, garbage, or crash.

**Reasoning.** `x` has automatic storage duration; its lifetime ends at the function's `return`. The returned pointer **dangles** immediately. Whether it "happens to" still show 42 depends on whether that stack slot was overwritten yet — pure luck, not correctness. **Interview tip:** the right framing is "dangling pointer → UB," and the fix is to return by value (copy elision, Part 8, makes it free) or allocate with dynamic storage. **Common mistake:** "it prints 42" — sometimes true, never *correct*.

---

# 17. References

## Concept overview

### What a reference is — and isn't

A **reference is an alias**: another name for an existing object. Unlike a pointer, it is *not* (conceptually) a separate object holding an address — it *is* the object it refers to, for all syntactic purposes. The compiler usually implements it as a pointer under the hood, but the language semantics are "alias."

```cpp
int x = 10;
int& r = x;     // r is ANOTHER NAME for x
r = 20;         // changes x — there is no separate "r" to assign to
std::cout << x; // 20
```

The defining constraints, each with a reason:

- **Must be initialized.** `int& r;` is a compile error — an alias to nothing is meaningless.
- **Cannot be rebound.** Once `r` aliases `x`, `r = y` does **not** make `r` refer to `y`; it assigns `y`'s value *into* `x`. There is no way to repoint a reference. (This is the key difference from pointers.)
- **No null reference.** A reference must alias a real object (creating a "null reference" via `*(int*)nullptr` is UB). This is why references express "definitely present," and pointers express "maybe present."

### The three kinds of reference

```cpp
int x = 5;
int&        lref = x;            // lvalue reference — binds to a named, modifiable object
const int&  cref = x;            // const lvalue reference — read-only view
const int&  clit = 42;           // const ref CAN bind to a temporary/literal (lifetime extended!)
int&&       rref = 42;           // rvalue reference (C++11) — binds to temporaries (Part 8)
```

The **const-reference-binds-to-temporary** rule is one of the most useful in the language and powers efficient parameter passing:

```cpp
void print(const std::string& s);   // can be called with a temporary, NO copy made
print("hello");   // "hello" → temporary std::string, bound to const ref, lifetime extended
                  // to the duration of the call. Zero unnecessary copies.
```

> **Lifetime extension (a beautiful, subtle rule):** binding a temporary to a `const&` (or an rvalue ref) *extends the temporary's lifetime* to match the reference's. But this only works for the *direct* binding — `const int& r = makeVec().front();` does **not** extend the vector, only the returned `int`'s referent, and the vector dies → `r` dangles. A famous trap.

### References vs pointers — the canonical comparison

| | **Reference** | **Pointer** |
|---|--------------|-------------|
| Can be null | No | Yes (`nullptr`) |
| Must be initialized | Yes | No |
| Can be reseated/rebound | No | Yes |
| Has its own address/identity | No (it's an alias) | Yes (a real object holding an address) |
| Syntax to access target | direct (`r`) | dereference (`*p`) |
| Arithmetic | No | Yes (`p+1`) |
| Expresses | "definitely refers to something" | "maybe points somewhere, may change" |
| Use for | function params/returns, range-for, sane aliasing | optional/owning/reseatable, arrays, C interop |

> **Design guidance:** prefer references where the thing is always present and never changes target (function parameters, especially `const&`); use pointers (or, better, smart pointers / `std::optional`) when null or reseating is meaningful.

### Dangling references — the failure mode

A reference is only as valid as the object it aliases. Outlive that object and you have a **dangling reference** → UB:

```cpp
int& bad() {
    int local = 5;
    return local;       // returns a reference to a local that's about to die — DANGLING
}
const std::string& alsoBad = std::string("temp");  // OK at first (lifetime extended)...
// but returning such a reference, or storing one to a temporary in a member, dangles.
```

## Bad → Better → Best (passing parameters)

**Bad** — pass a big object by value (copies the whole thing):
```cpp
void render(std::vector<Vertex> mesh);   // copies potentially megabytes on every call
```

**Better** — pass by `const&` (no copy, read-only, binds to temporaries):
```cpp
void render(const std::vector<Vertex>& mesh);   // zero copy, can't accidentally mutate
```

**Best** — choose by intent: `const&` to read, `&` to modify in place, by value + move when you need your own copy (Part 8):
```cpp
void inspect(const std::vector<Vertex>& m);   // read only
void scale(std::vector<Vertex>& m, double k); // modify caller's object
std::vector<Vertex> build(std::vector<Vertex> seed);  // take ownership (move in)
```

## Real-world relevance

- **`const&` parameters** are the default for non-trivial types across all of C++ — passing strings, vectors, and class objects without copying.
- **Range-based for with `auto&` / `const auto&`** avoids copying each element: `for (const auto& row : matrix)`.
- **Reference members** appear in some designs but are discouraged because they make a class non-assignable (can't rebind) — a real design constraint.

## Interview relevance

#### Easy

- What's a reference, and how does it differ from a pointer in three ways?
- Can a reference be null? Can it be reseated?

#### Medium

- Why can a `const&` bind to a temporary but a non-`const` lvalue reference cannot? What does this enable?
- Explain lifetime extension and give an example where it does *not* save you.

#### Hard

- Walk through why returning a reference to a local is UB, why returning a `const&` to a member is fine, and why `const auto& x = obj.getVector().front();` may dangle.

##### Output prediction question

```cpp
#include <iostream>
int main() {
    int a = 1, b = 2;
    int& r = a;
    r = b;                 // does this rebind r to b, or assign b's value to a?
    b = 99;
    std::cout << a << ' ' << b << ' ' << r << '\n';
}
```

**Expected output:**
```
2 99 2
```

**Reasoning.** `r` is an alias for `a`. `r = b;` does **not** rebind `r` to `b` (references can't be reseated) — it assigns `b`'s current value (2) **into `a`**. So `a` becomes 2, and `r` (still an alias for `a`) reads 2. Later `b = 99` changes only `b`. Result: `a=2`, `b=99`, `r=2`. **Common mistake:** thinking `r = b` makes `r` track `b`, predicting `99`. **Interview tip:** "a reference, once bound, can never refer to a different object; assignment through it writes to the original referent."

---

# 18. Pointers

## Concept overview

### What a pointer is

A **pointer is an object whose value is a memory address**, with a type that says how to interpret what's at that address. Unlike a reference, a pointer is a *real object* — it has its own storage, its own address, and can be reassigned, made null, or do arithmetic.

```cpp
int x = 42;
int* p = &x;    // p holds the ADDRESS of x;  &x is "address-of x"
*p = 100;       // DEREFERENCE: write through p → x becomes 100
p = nullptr;    // reseat p to point at nothing
```

```
   x (an int)            p (a pointer to int)
 ┌──────────┐          ┌────────────────────┐
 │   100    │◄─────────│  0x7ffd...address  │
 └──────────┘          └────────────────────┘
   at 0x7ffd...           p holds x's address
```

### `nullptr` vs `NULL` vs `0`

```cpp
int* p = nullptr;   // C++11: a typed null-pointer literal (type std::nullptr_t)
int* q = NULL;      // legacy macro, usually expands to 0 — an INT, causing overload bugs
int* r = 0;         // works but conflates "null pointer" with "the integer zero"
```

Why `nullptr` exists — the bug it fixed:

```cpp
void f(int);
void f(char*);
f(NULL);     // NULL is 0 (an int) → calls f(int)!  Almost certainly NOT what you meant.
f(nullptr);  // calls f(char*) — nullptr is a pointer, resolves correctly.
```

**Always use `nullptr`.** It's type-safe and unambiguous in overload resolution.

### Pointer and `const` — the four combinations

This is a guaranteed interview question. Read declarations **right-to-left**:

```cpp
int x = 1, y = 2;
int*       p1 = &x;   // pointer to int          — can change *p1 AND p1
const int* p2 = &x;   // pointer to const int    — cannot change *p2, CAN change p2
int* const p3 = &x;   // const pointer to int    — CAN change *p3, cannot change p3
const int* const p4 = &x; // const pointer to const int — cannot change either
```

| Declaration | Change the *value* (`*p`) | Change *where it points* (`p`) | Mnemonic |
|-------------|:---:|:---:|----------|
| `int* p` | ✅ | ✅ | mutable everything |
| `const int* p` | ❌ | ✅ | "pointer to const" (low-level const) |
| `int* const p` | ✅ | ❌ | "const pointer" (top-level const) |
| `const int* const p` | ❌ | ❌ | both locked |

> **Reading trick:** find the `*`. Everything *left* of `*` describes the pointed-to type; `const` *right* of `*` (before the name) makes the pointer itself const. `const int*` and `int const*` are identical (const binds to `int`).

### Pointer arithmetic and array decay

Pointers support arithmetic *scaled by the pointed-to type's size*:

```cpp
int arr[5] = {10, 20, 30, 40, 50};
int* p = arr;        // ARRAY DECAY: arr becomes a pointer to its first element
std::cout << *p;     // 10
std::cout << *(p+2); // 30 — p+2 advances by 2*sizeof(int) bytes
std::cout << p[3];   // 40 — p[i] is literally *(p+i)
```

**Array-to-pointer decay** (§20) is why `arr[i]` and `*(arr+i)` are the same, and why `3[arr]` compiles (it's `*(3+arr)` — a fun party trick, never write it).

### The dangerous trio: dangling, use-after-free, double-free

```cpp
int* p = new int(5);
delete p;            // memory freed; p now DANGLES (still holds the old address)
*p = 10;             // USE-AFTER-FREE — UB (may corrupt the heap)
delete p;            // DOUBLE-FREE — UB (corrupts allocator metadata)
p = nullptr;         // defensive: after delete, null it so reuse is a clean crash, not UB
```

These three — plus leaks (forgetting `delete`) — are the entire reason smart pointers (Part 5) exist. Raw owning pointers are a liability; the modern stance is *raw pointers may observe, but should never own*.

### Function pointers and `void*`

```cpp
int add(int a, int b) { return a + b; }
int (*fp)(int, int) = add;     // pointer to a function — the ugliest C++ syntax
std::cout << fp(2, 3);         // 5  (calls through the pointer)

void* anything = &add;         // void* — typeless address; must cast back before use
```

Function pointers underlie C callbacks (`qsort`, signal handlers, plugin tables); in modern C++ they're often replaced by `std::function` / lambdas (Part 7) for type safety and capture.

## Bad → Better → Best (ownership)

**Bad** — raw owning pointer; leak/double-free hazards everywhere:
```cpp
Widget* w = new Widget();
configure(w);
if (error) return;       // LEAK: delete never runs
delete w;
```

**Better** — null after delete, single owner, careful paths (still error-prone):
```cpp
Widget* w = new Widget();
// ...must ensure exactly one delete on every path, including exceptions — hard.
delete w; w = nullptr;
```

**Best** — express ownership in the type; raw pointer only as a non-owning observer:
```cpp
auto w = std::make_unique<Widget>();   // owns; auto-deletes (Part 5)
observe(w.get());                      // pass a raw pointer ONLY to observe, not to own
```

## Real-world relevance

- **`nullptr` checks** guard every C-API boundary and optional resource in production code.
- **Pointer-to-const parameters** (`const T*`) are the C-style equivalent of `const T&`, ubiquitous in C interop.
- **Use-after-free** is among the most exploited security vulnerability classes (browsers, kernels); mitigations (ASan, sanitizers, smart pointers, and newer "safety profiles" in C++26) target exactly this.
- **Function pointers** remain the backbone of OS callbacks, interrupt vectors (embedded), and C plugin ABIs (Part 1 §9).

## Interview relevance

#### Easy

- What's the difference between `nullptr`, `NULL`, and `0`?
- What does dereferencing a pointer mean?

#### Medium

- Explain the four `const`/pointer combinations and how to read them.
- What are use-after-free and double-free, and how do smart pointers prevent them?

#### Hard

- Why was `nullptr` added in C++11? Show an overload-resolution bug that `NULL` causes and `nullptr` fixes, and explain the type of `nullptr`.

##### Output prediction question

```cpp
#include <iostream>
int main() {
    int arr[] = {10, 20, 30, 40};
    int* p = arr;
    p += 2;
    std::cout << *p << ' ' << p[-1] << ' ' << *(arr + 3) << '\n';
}
```

**Expected output:**
```
30 20 40
```

**Reasoning.** `arr` decays to a pointer to `arr[0]`. `p += 2` advances by `2*sizeof(int)` → points at `arr[2]` (30). `p[-1]` is `*(p-1)` → `arr[1]` (20). `*(arr+3)` → `arr[3]` (40). **Common mistake:** treating `p += 2` as "+2 bytes" rather than "+2 elements." **Interview tip:** emphasize that pointer arithmetic is *scaled by the element size*, and that `p[i]` is defined as `*(p+i)` (which is why negative indices and `i[p]` both "work").

---

# 19. `const` Correctness

## Concept overview

### Why `const` exists — three payoffs

`const` declares "this will not be modified through this name." It's not just documentation — the compiler *enforces* it, which delivers:

1. **Correctness / contracts** — a `const&` parameter promises the caller "I won't change your object." The compiler rejects code that breaks the promise. This is how you encode intent in the type system.
2. **Optimization** — knowing a value can't change lets the compiler cache it in a register, avoid reloads, and reason about aliasing.
3. **Interface clarity** — `const`-qualified methods document which operations are observers vs mutators, and let `const` objects be used at all.

**Const correctness** is the discipline of applying `const` everywhere something *isn't* meant to change. It's a hallmark of professional C++ and a frequent code-review gate.

### `const` on variables, pointers, and references

We saw pointer/`const` combos in §18. Summarizing the toolkit:

```cpp
const int ci = 5;             // ci can never change
const int& r = ci;            // read-only alias
const int* p = &ci;           // pointer through which you can't write
void log(const std::string& s); // promise: log won't modify the caller's string
```

### `const` member functions

A method marked `const` promises not to modify the object's observable state, and is the *only* kind callable on a `const` object:

```cpp
class Account {
    double balance_ = 0;
public:
    double balance() const { return balance_; }   // const: observer, callable on const Account
    void deposit(double x) { balance_ += x; }      // non-const: mutator
};

void report(const Account& a) {
    a.balance();    // OK — const method
    // a.deposit(5); // ERROR — can't call a non-const method on a const reference
}
```

Inside a `const` method, `this` is a pointer-to-const, so all members are treated as `const` — you can read but not write them. This is **bitwise constness** as enforced by the compiler.

### `mutable` — the deliberate escape hatch

Sometimes a member should change even in a logically-const operation — e.g., a cache or a mutex. `mutable` exempts a member from `const`:

```cpp
class Lookup {
    mutable std::unordered_map<int,int> cache_;   // mutable: writable even in const methods
    int compute(int key) const;
public:
    int get(int key) const {            // logically const: doesn't change observable result
        if (auto it = cache_.find(key); it != cache_.end()) return it->second;
        int v = compute(key);
        cache_[key] = v;                // writes a mutable member — allowed
        return v;
    }
};
```

This is the distinction between **logical constness** (the object's *meaning* doesn't change) and **bitwise constness** (no bits change). `mutable` lets you keep an interface logically const while caching internally — the standard pattern for memoization and thread-safe lazy init (the `mutable std::mutex` idiom).

### Top-level vs low-level `const`

A precise distinction that explains `auto` deduction and overloads:

- **Top-level const**: the object itself is const (`const int x`, `int* const p` — the *pointer* is const).
- **Low-level const**: what's *pointed/referred to* is const (`const int* p` — the *pointee* is const).

`auto` strips *top-level* const (you get a mutable copy) but preserves *low-level* const (a copied pointer still points to const). This is exactly the §13 rule, now named.

### `const` vs `constexpr` (brief — full treatment in Part 7)

| | `const` | `constexpr` |
|---|---------|-------------|
| Meaning | "won't be modified" (read-only) | "computable at compile time" |
| Value known when? | possibly only at runtime | must be a compile-time constant |
| Usable as array size / template arg? | only if also a compile-time constant | yes, always |

```cpp
const int a = readFromFile();   // const, but value known only at runtime
constexpr int b = 10 * 60;      // computed at COMPILE time; usable as array size
int arr[b];                     // OK; int arr[a]; would be ill-formed (a isn't constexpr)
```

## Bad → Better → Best

**Bad** — nothing is const; callers can't tell observers from mutators; needless copies:
```cpp
double balance(Account a) { return a.getBalance(); }   // copies Account; no const guarantees
```

**Better** — `const&` param, but method not marked const so it can't be called on const:
```cpp
double balance(const Account& a) { return a.getBalance(); }  // getBalance() must be const too!
```

**Best** — const-correct end to end:
```cpp
class Account { public: double getBalance() const; /* ... */ };
double balance(const Account& a) { return a.getBalance(); }  // no copy, no mutation, clear intent
```

## Real-world relevance

- **Const correctness is a code-review requirement** at most serious C++ shops (Google's style guide, LLVM) — APIs are expected to mark observers `const` and pass read-only inputs by `const&`.
- **`mutable std::mutex`** is the canonical pattern for thread-safe `const` methods (Part 10) — locking inside a logically-const getter.
- **Retrofitting `const`** into a non-const-correct legacy codebase is famously painful (it propagates virally), which is exactly why you do it from the start.

## Interview relevance

#### Easy

- What does a `const` member function guarantee?
- What's the difference between `const int* p` and `int* const p`?

#### Medium

- What is `mutable` for? Give a legitimate use.
- Distinguish logical constness from bitwise constness.

#### Hard

- Explain top-level vs low-level const and use it to predict what `auto` deduces from `const int* const`. Then explain why const correctness is "viral" and hard to add to a legacy codebase.

##### Output prediction question

```cpp
#include <iostream>
class Counter {
    int n_ = 0;
    mutable int reads_ = 0;
public:
    int value() const { ++reads_; return n_; }   // const method mutates 'reads_'
    void inc() { ++n_; }
    int reads() const { return reads_; }
};
int main() {
    Counter c;
    c.inc(); c.inc();
    const Counter& cr = c;
    cr.value(); cr.value();
    std::cout << cr.value() << ' ' << cr.reads() << '\n';
}
```

**Expected output:**
```
2 3
```

**Reasoning.** Two `inc()` calls set `n_ = 2`. `value()` is `const` but increments the **`mutable`** member `reads_`, which is allowed even through a `const` reference `cr`. It's called three times → `reads_ = 3`; the third call returns `n_` = 2. So output is `2 3`. **Common mistake:** thinking `value()` can't compile because it modifies a member in a const method — `mutable` is precisely the exemption. **Interview tip:** name "logical vs bitwise constness" and give caching as the motivating use case.

---

# 20. Arrays

## Concept overview

### C-style arrays — what you inherited from C

A C array is a **contiguous, fixed-size block of elements of one type**, with no stored size and no bounds checking:

```cpp
int a[5];                 // 5 ints, contiguous; a[5] or a[-1] is UB, NOT an error
int b[] = {1, 2, 3};      // size deduced: 3
int m[2][3] = {{1,2,3},{4,5,6}};  // 2D: row-major contiguous in memory
```

```
 int a[5] in memory (contiguous):
 ┌────┬────┬────┬────┬────┐
 │a[0]│a[1]│a[2]│a[3]│a[4]│   each 4 bytes, addresses increase →
 └────┴────┴────┴────┴────┘
```

The three inherited hazards:

1. **No bounds checking** — `a[10]` compiles and silently reads/writes out of bounds (UB; the root of countless buffer-overflow exploits).
2. **Decay to pointer** — passing an array to a function passes a *pointer to its first element*; the size is **lost**:
   ```cpp
   void f(int arr[]) { /* sizeof(arr) is sizeof(int*), NOT the array size! */ }
   ```
   This is why C functions take a separate `size` parameter (`f(int* arr, size_t n)`).
3. **No value semantics** — you can't copy or compare arrays with `=`/`==` directly; `==` on arrays compares *addresses*.

### Array-to-pointer decay, precisely

In almost every expression, an array's name **decays** into a pointer to its first element. `sizeof` and `&` are the notable exceptions where it does *not* decay:

```cpp
int a[5];
int* p = a;            // decay: p = &a[0]
sizeof(a);             // 20 (5*4) — NO decay; gives the real array size
sizeof(p);             // 8 — p is just a pointer
int (*pa)[5] = &a;     // &a is "pointer to array of 5 ints" — NO decay
```

This decay is *why* arrays lose their size at function boundaries and *why* you should reach for `std::array`.

### `std::array` (C++11) — the array you should use

`std::array<T, N>` is a thin, zero-overhead wrapper that fixes every C-array flaw while staying exactly as fast (it's still a contiguous stack block — no heap, no indirection):

```cpp
#include <array>
std::array<int, 5> a = {1, 2, 3, 4, 5};
a.size();              // 5 — knows its size!
a.at(10);              // throws std::out_of_range (checked access)
for (int x : a) { }    // works with range-for and all STL algorithms
auto b = a;            // value semantics: real copy
if (a == b) { }        // element-wise comparison
std::sort(a.begin(), a.end());   // STL-compatible
```

| | C array `int a[5]` | `std::array<int,5>` | `std::vector<int>` |
|---|--------------------|---------------------|--------------------|
| Size known at compile time | yes | yes | no (runtime) |
| Stores its size | no (decays) | yes (`.size()`) | yes |
| Storage | stack (or where declared) | stack | **heap** |
| Bounds-checked option | no | yes (`.at()`) | yes (`.at()`) |
| Copyable / comparable | no | yes | yes |
| Resizable | no | no | yes |
| Overhead vs C array | — | **zero** | small (heap ptr + bookkeeping) |
| STL-algorithm friendly | via pointers | yes | yes |

> **Rule:** fixed compile-time size → `std::array`. Runtime/variable size → `std::vector` (Part 9). Raw C arrays only for C interop or learning. The standard library essentially never gives you a reason to declare a raw array anymore.

## Bad → Better → Best

**Bad** — C array decays, size lost, no checking:
```cpp
void sum(int* a, int n);          // caller must pass size separately; easy to get wrong
int data[100];
sum(data, 100);                   // magic number; off-by-one and overflow lurk
```

**Better** — `std::array` carries its size and works with the STL:
```cpp
template <std::size_t N>
int sum(const std::array<int, N>& a) {
    return std::accumulate(a.begin(), a.end(), 0);   // size implicit, bounds-safe
}
```

**Best** — accept a `std::span` (C++20) to work uniformly over arrays, `std::array`, and `vector` without copying:
```cpp
#include <span>
int sum(std::span<const int> a) {            // a non-owning view that knows its size
    return std::accumulate(a.begin(), a.end(), 0);
}
sum(data);                                   // C array → span (size deduced)
sum(std::array<int,3>{1,2,3});               // std::array → span
sum(std::vector<int>{1,2,3});                // vector → span. One function, all sources.
```

`std::span` is the modern answer to "pass a contiguous range without copying and without losing the size" — it replaces the `(pointer, size)` pair with one type-safe object.

## Real-world relevance

- **Buffer overflows** from unchecked C arrays are the historical #1 security vulnerability class; `std::array`/`std::vector`/`std::span` with `.at()` and bounds-aware iteration are the standard mitigation.
- **`std::span`** is now pervasive in modern APIs (graphics, audio, parsing) as the "view over contiguous data" type.
- **Fixed-size buffers** in embedded/real-time code use `std::array` (no heap) over `std::vector` to keep allocation deterministic.

## Interview relevance

#### Easy

- What's array-to-pointer decay? Name two contexts where it does *not* happen.
- Why does `sizeof(array)` inside a function not give the array's size?

#### Medium

- Compare `int a[5]`, `std::array<int,5>`, and `std::vector<int>` across size knowledge, storage, and overhead.
- What problem does `std::span` solve?

#### Hard

- Explain why `std::array` has zero overhead versus a C array while fixing copyability, comparability, and size-tracking. Then design an API that accepts contiguous data from C arrays, `std::array`, and `vector` without copying or templating on size.

##### Output prediction question

```cpp
#include <iostream>
void f(int arr[]) {
    std::cout << "in f: " << sizeof(arr) << '\n';
}
int main() {
    int a[10];
    std::cout << "in main: " << sizeof(a) << '\n';
    f(a);
}
```

**Expected output (64-bit, 4-byte int, 8-byte pointer):**
```
in main: 40
in f: 8
```

**Reasoning.** In `main`, `a` is a real array of 10 ints → `sizeof(a)` = 40, no decay (`sizeof` is an exception to decay). When passed to `f`, the parameter `int arr[]` is *adjusted to* `int* arr` — the array decays to a pointer, so `sizeof(arr)` = `sizeof(int*)` = 8. **Common mistake:** expecting 40 in `f`. **Interview tip:** "an array parameter is a lie — it's silently a pointer; the size is gone. Use `std::array`/`std::span` to keep it."

---

# 21. Strings (C-strings)

## Concept overview

### What a C-string is

A **C-string** is a `char` array terminated by a null character `'\0'`. There is no length stored — the terminator *is* the length signal. Everything painful about C strings flows from this one design choice.

```cpp
const char* s = "hello";   // a string LITERAL: 6 chars in .rodata → 'h','e','l','l','o','\0'
char buf[6] = "hello";     // a writable copy on the stack
```

```
 "hello" in memory:
 ┌───┬───┬───┬───┬───┬────┐
 │ h │ e │ l │ l │ o │ \0 │   length is found by SCANNING to '\0' — O(n)
 └───┴───┴───┴───┴───┴────┘
```

### Why C-strings are dangerous

- **`strlen` is O(n)** — it scans for `'\0'` every time. Repeatedly calling it in a loop is a classic accidental O(n²).
- **No bounds safety** — `strcpy(dst, src)` writes until it hits `src`'s `'\0'`, overflowing `dst` if it's too small. This is *the* mechanism behind decades of buffer-overflow exploits (the Morris worm, countless CVEs).
- **String literals are `const`** — modifying a literal is UB: `char* s = "hi"; s[0] = 'H';` may crash (literals live in read-only `.rodata`, §15). Always use `const char*` for literals.
- **Manual everything** — concatenation, comparison (`strcmp`, not `==`), and memory management are all by hand.

```cpp
char dst[4];
std::strcpy(dst, "hello");   // OVERFLOW: "hello" is 6 bytes incl. '\0', dst holds 4 → UB
if (s1 == s2) { }            // compares POINTERS, not contents — almost always a bug
```

### Why this section exists

You'll meet C-strings at every C-API boundary (OS calls, legacy libraries, `main`'s `argv`) and in interview questions. But in your *own* C++ code, you use `std::string` / `std::string_view` — which exist precisely to abolish these hazards.

## Real-world relevance

- **`char* argv[]`** in `main`, file paths in POSIX/Win32 APIs, and most C libraries traffic in C-strings — you must interoperate (`.c_str()`).
- **Security**: `strcpy`/`gets`/`sprintf` are banned in modern secure-coding standards (CERT, MISRA) in favor of bounded versions (`strncpy`, `snprintf`) or, better, `std::string`.

## Interview relevance

#### Easy

- How is the length of a C-string determined? What's the complexity?
- Why is modifying a string literal undefined behavior?

#### Medium

- Why is `strcpy` dangerous, and what's the safer pattern?
- Why does `==` on two `const char*` not compare the text?

#### Hard

- Explain how the null-terminator design makes both `strlen` O(n) and buffer overflows possible, and how `std::string`'s stored length fixes both.

##### Output prediction question

```cpp
#include <iostream>
#include <cstring>
int main() {
    const char* a = "cat";
    const char* b = "cat";
    std::cout << (a == b) << ' ' << (std::strcmp(a, b) == 0) << '\n';
}
```

**Expected output (commonly):**
```
1 1
```
…but the first value is **implementation-defined**.

**Reasoning.** `a == b` compares *pointers*. Many compilers pool identical string literals so `a` and `b` point to the *same* `.rodata` bytes → `1`. But this is not guaranteed; with literal pooling off you could get `0`. `strcmp` compares *contents* and reliably returns 0 (equal) → the comparison is `1`. **Interview tip:** the lesson is "never use `==` to compare C-string contents; the pointer comparison's result is an accident of literal pooling." **Common mistake:** assuming `a == b` always means "same text."

---

# 22. `std::string`

## Concept overview

### What `std::string` is and why it exists

`std::string` is a **dynamically-sized, owning, value-semantic sequence of characters** — the RAII (Part 4) wrapper that abolishes every C-string hazard. It stores its length, manages its own heap buffer, grows automatically, copies and compares by value, and frees itself. It's `std::basic_string<char>`; `std::wstring`, `std::u8string`, etc. are the same template over other char types.

```cpp
#include <string>
std::string s = "hello";
s.size();              // O(1) — length is STORED, not scanned
s += " world";         // grows automatically, manages memory
if (s == "hello world") { }   // compares CONTENTS
std::string t = s;     // real value copy (its own buffer)
const char* c = s.c_str();    // null-terminated view for C APIs
```

### Internal layout and the Small String Optimization (SSO)

A typical `std::string` is **three words**: a pointer to the character buffer, a size, and a capacity.

```
 std::string (heap-backed, long string):
 ┌──────────┬──────┬──────────┐         heap buffer:
 │  ptr ────┼ size │ capacity │ ───────►[h][e][l][l][o]...[\0]
 └──────────┴──────┴──────────┘
```

But here's the crucial optimization: most strings are *short*. Allocating heap memory for `"OK"` would be wasteful (an allocation costs far more than the data). So implementations use **Small String Optimization (SSO)**: short strings (typically ≤ 15 chars on 64-bit libstdc++/libc++) are stored **inline inside the string object itself**, reusing the buffer/capacity words — **no heap allocation at all**.

```
 std::string (SSO, short string "hi"):
 ┌────────────────────────────────────┐
 │ [h][i][\0]...inline buffer...│ size │   NO heap allocation — data lives IN the object
 └────────────────────────────────────┘
```

> **Why SSO matters enormously:** in real programs the overwhelming majority of strings are short (names, keys, tokens). SSO makes those *free* of heap traffic — a massive, measurable performance win. It's also why `sizeof(std::string)` is ~32 bytes (not the size of a single pointer): that space is the inline buffer. This is a top-tier interview topic because it shows you understand library internals, not just the API.

> **Historical note — COW is dead:** pre-C++11, some implementations (notably old libstdc++) used **Copy-On-Write** (share one buffer until a write happens). C++11's iterator/reference rules effectively *banned* COW for `std::string` because it made thread-safety guarantees impossible. The `_GLIBCXX_USE_CXX11_ABI` saga (Part 1 §9 — the dual-ABI `undefined reference` storms) was exactly the migration from COW to SSO strings. Modern `std::string` is SSO, never COW.

### Operations and complexity

| Operation | Complexity | Notes |
|-----------|-----------|-------|
| `size()` / `length()` | O(1) | stored |
| `operator[]` / `at()` | O(1) | `at()` bounds-checks (throws) |
| `+=` / `append` | amortized O(1) | doubles capacity like `vector` |
| `+` (concatenation) | O(n+m) | allocates a new string |
| `find` | O(n·m) worst | substring search |
| `substr` | O(len) | **allocates a copy** — beware in loops |
| `c_str()` | O(1) | returns null-terminated buffer |
| comparison `==`, `<` | O(n) | lexicographic |

> **The `substr` allocation trap:** `s.substr(i, n)` creates a *new* `std::string` (heap allocation + copy). Parsing a large buffer with `substr` in a loop allocates constantly. The C++17 fix is `std::string_view` (below), which gives you a substring *view* with zero allocation.

### `std::string_view` (C++17) — borrow, don't own

`std::string_view` is a **non-owning view** into existing character data: just a pointer + length, no allocation, no copy. It's to strings what `std::span` (§20) is to arrays — the "borrow" type.

```cpp
#include <string_view>
void log(std::string_view sv);   // accepts std::string, const char*, literal — NO copy

std::string big = load();
std::string_view first_word = std::string_view(big).substr(0, big.find(' '));
// ^ substr on a string_view is O(1) — just adjusts pointer/length, NO allocation
```

```
 std::string_view over part of an existing string — owns NOTHING:
   big:  [T][h][e][ ][q][u][i][c][k]...
          ▲           ▲
   sv ────┘ ptr       │ ptr+len   (sv = {ptr=&big[0], len=3})  → "The"
```

> **The lifetime trap (critical):** a `string_view` does **not** own its data — if the underlying string dies, the view dangles. **Never return a `string_view` to a temporary**, and never store one longer than the data it views. `std::string_view sv = std::string("temp");` dangles immediately (the temporary `std::string` is destroyed at the semicolon). Use `string_view` for *parameters* and *short-lived* views; use `std::string` when you need ownership.

| | `std::string` | `std::string_view` | C-string `const char*` |
|---|---------------|--------------------|-----------------------|
| Owns its data | yes | **no** (borrows) | no |
| Stores length | yes | yes | no (scan for `\0`) |
| Allocates | yes (unless SSO) | never | n/a |
| `substr` cost | O(n) + alloc | **O(1)**, no alloc | manual |
| Null-terminated | yes | **not guaranteed** | yes |
| Use for | owning/storing strings | read-only parameters, parsing | C interop |

## Bad → Better → Best

**Bad** — C-string juggling, overflow risk, manual length:
```cpp
char name[32];
std::strcpy(name, getUserName());   // overflow if name > 31 chars
```

**Better** — `std::string`, safe and automatic, but copies on every call:
```cpp
void greet(std::string name) { /* ... */ }   // copies the whole string in
greet(user.fullName());
```

**Best** — `const std::string&` to avoid copies when storing/owning is needed; `std::string_view` for read-only parameters:
```cpp
void greet(std::string_view name);    // zero copy, accepts string/literal/char*
std::string store(std::string s) { return s; }  // take by value + move when you must OWN (Part 8)
```

> **Parameter-passing guidance for strings:** read-only and not stored → `std::string_view`. Read-only but you call C APIs needing null-termination → `const std::string&`. You need to keep your own copy → take `std::string` by value and `std::move` it in (Part 8).

## Real-world relevance

- **SSO** is why `std::string`-heavy code (JSON parsers, loggers, key-value stores) is fast — most keys/tokens never touch the heap.
- **`std::string_view`** revolutionized parsing performance (compilers, JSON/protobuf, HTTP header processing) by eliminating per-token allocations.
- **The COW→SSO ABI break** caused real, widely-felt production link errors when mixing libraries built against different libstdc++ ABIs — a Part 1 §9 ABI story made concrete.
- **`std::string` is `std::vector<char>` with extra string operations and SSO** — understanding one illuminates the other (Part 9).

## Interview relevance

This is *premium* material: SSO, `string_view` lifetime, and the COW history separate library-aware engineers from API users.

#### Easy

- How does `std::string` know its length in O(1) while `strlen` is O(n)?
- What is `std::string_view` and when do you use it?

#### Medium

- Explain the Small String Optimization and why `sizeof(std::string)` is ~32 bytes.
- Why is `s.substr(...)` in a tight loop a performance problem, and how does `string_view` fix it?

#### Hard

- Explain the SSO/COW history of `std::string` and how it connects to the libstdc++ dual-ABI `undefined reference` problem. Then explain the `string_view` lifetime trap with a dangling example and state the rule for when to use `string_view` vs `const string&` vs by-value `string`.

##### Output prediction question

```cpp
#include <iostream>
#include <string>
#include <string_view>
int main() {
    std::string s = "hello world";
    std::string_view sv = s;
    sv.remove_prefix(6);                 // advance the view past "hello "
    std::cout << sv << ' ' << sv.size() << ' ' << s.size() << '\n';
}
```

**Expected output:**
```
world 5 5
```

**Reasoning.** `sv` views all of `s` ("hello world", 11 chars). `remove_prefix(6)` just *advances the view's pointer and shrinks its length* — **no modification of `s`, no allocation**. The view now spans `"world"` (5 chars). `s` itself is unchanged (still 11 chars). Output: `world 5 5`. **Common mistake:** thinking `remove_prefix` mutates `s` (it doesn't — `sv` is a non-owning view). **Interview tip:** stress that `string_view` operations are O(1) pointer/length adjustments and touch no underlying storage — and that this only works because `s` outlives `sv`.

---

# 23. Part 2 Cheat Sheet

### Storage duration → where it lives

| Duration | Lifetime | Memory |
|----------|----------|--------|
| automatic | scope | stack |
| static | whole program | data/BSS |
| thread | thread | per-thread |
| dynamic | `new`/`delete` (or smart ptr) | heap |

> Local fundamental types are **uninitialized** (garbage); globals are **zero-initialized**. Reading an uninitialized local is **UB**.

### Initialization

- `int x{...}` braces → **narrowing is a compile error** (preferred). `int x = ...` → silent narrowing.
- `auto` guarantees initialization; strips top-level `const`/ref; `auto x{1}` is `int` but `auto x = {1}` is `initializer_list`.
- Most Vexing Parse: `T v(U());` declares a function → use `T v{U{}};`.

### Types

- Sizes are "at least" only; **`long` is 4 bytes on Win64, 8 on Linux64** → use `<cstdint>` (`int32_t`, `uint64_t`, `size_t`).
- Mixed signed/unsigned → signed converts to **unsigned** (the `v.size()-1` empty-vector bug).
- `0.1+0.2 != 0.3` — never `==` floats; never store money in `double`.
- Prefer `enum class` (scoped, no implicit int, no name leak).
- Casts: `static_cast` (safe conversions), `dynamic_cast` (polymorphic downcast), `const_cast` (add/remove const), `reinterpret_cast` (bit reinterpret — dangerous). Avoid C casts.
- `decltype(x)` vs `decltype((x))` → second is a **reference** (parens make it an lvalue expression).

### Memory layout

- Segments low→high: text/code, rodata, data, BSS, heap↑ … ↓stack.
- Padding/alignment make `sizeof(struct)` ≥ sum of members; order members **largest→smallest** to shrink. `alignas(64)` for cache lines.

### Stack vs heap

- Stack: free alloc, auto-free, small, cache-hot, scope-bound. Heap: slow alloc, manual lifetime, large, fragmentable.
- Default to stack; use heap for outliving-scope / large / runtime-sized — via `vector`/`unique_ptr`, not raw `new`.

### References vs pointers

- Reference = alias: must init, can't rebind, never null. Pointer = address object: nullable, reseatable, arithmetic.
- `const&` binds to temporaries and extends their lifetime → cheap read-only params.
- Returning a reference/pointer to a local = **dangling = UB**.

### Pointers & const

- Use `nullptr`, never `NULL`/`0`.
- `const int* p` = pointer to const (can't write `*p`); `int* const p` = const pointer (can't reseat). Read right-to-left.
- After `delete`, null the pointer. Use-after-free / double-free / leaks → why smart pointers exist (Part 5).

### Arrays & strings

- C arrays decay to pointers (lose size); `sizeof` and `&` don't decay. Prefer `std::array` (compile-time size, zero overhead) / `std::vector` (runtime) / `std::span` (view).
- C-strings: null-terminated, O(n) length, overflow-prone. Use `std::string` (stores length, SSO, owns) and `std::string_view` (non-owning view, O(1) substr — watch lifetime).
- `sizeof(std::string)` ≈ 32 bytes because of the inline SSO buffer. Modern `std::string` is SSO, never COW.

### Frequently forgotten facts

- A reference can never be rebound; assignment through it writes the referent.
- `auto` drops top-level const & references; use `auto&`/`decltype(auto)` to keep them.
- `string_view`/`span` are *borrows* — they dangle if the source dies; never return one to a temporary.
- `substr` on `std::string` allocates; on `string_view` it's O(1).
- `int g;` (global) is zero; `int l;` (local) is garbage.

---

# 24. Sources & Further Reading

### Primary / authoritative

- **Bjarne Stroustrup**, *The C++ Programming Language*, 4th ed. — the object model, types, initialization, and the rationale for uniform `{}` initialization.
- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`) — sections **ES** (expressions & statements: initialization, casts, `const`), **R** (resource management: stack vs heap, ownership), **Con** (constants & immutability), and **SL.str** (strings, `string_view`).
- **cppreference.com** — `https://en.cppreference.com/w/cpp/language/storage_duration`, `.../language/initialization`, `.../string/basic_string`, `.../string/basic_string_view`, `.../container/array`, `.../utility/span`.

### Deep dives & talks

- **Scott Meyers**, *Effective Modern C++* — Item 5–6 (`auto`), Item 7 (braced init), Item 8 (`nullptr`), Item 11 (`= delete`); essential for the initialization and type-deduction material here.
- **Herb Sutter**, *"Almost Always Auto"* (`https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/`) — the case for `auto` locals.
- **CppCon — "Back to Basics" track**: search for *"Pointers and References,"* *"const and constexpr,"* *"Lvalues, Rvalues, and Value Categories,"* and *"std::string and std::string_view."*
- **What Every Programmer Should Know About Memory** by Ulrich Drepper — the definitive (if dense) reference for the §15/§16 cache/layout material.
- **Compiler Explorer** (`https://godbolt.org/`) — paste a struct and inspect `sizeof`/layout; watch `std::array` compile to the same code as a C array (zero overhead) and SSO strings avoid `operator new`.

### Standards background (from Part 1)

- The fixed-width types and `enum class` here are **C++11**; `string_view`, `std::byte`, structured-binding-friendly types are **C++17**; `std::span`, `std::endian`, `char8_t` are **C++20**; `std::byteswap` is **C++23**.

---

> **End of Part 2.** Next — **Part 3: Functions & Namespaces** — parameter passing (now grounded in references/`const`/value semantics you just learned), overloading and overload resolution, default arguments, `inline` (the real meaning, connecting back to the ODR from Part 1), and namespaces (with ADL, the lookup rule that surprises everyone). After that, Part 4 opens the door to classes and the special member functions, where stack/heap, RAII, and `const` correctness all converge. Say the word for Part 3.
