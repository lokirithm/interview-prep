# Modern C++ — Complete Course Notes

> A textbook + interview handbook for engineers who already write C++ for algorithms but want to write it for *software*.
> Targets C++17 / C++20 / C++23, with notes on C++26 where finalized.

---

## About this series

This is **Part 1** of a multi-part course. A faithful, no-summaries treatment of everything you listed is a full-length book, so it is delivered as deep, self-contained installments rather than one shallow pass. Each part is written to be read linearly and kept as a reference.

**Part 1 — From Source to Executable** (this document) covers the layer that competitive programming never forces you to learn, and that production C++ punishes you for not knowing:

1. History of C++
2. Evolution of C++
3. The C++ Standards (C++98 → C++26)
4. The Compilation Pipeline
5. Source Files
6. Header Files
7. Translation Units
8. Linking
9. Name Mangling
10. Build Systems

> **Why start here and not with `vector`?** Because you already *use* `vector`. What you have probably never had to reason about is *why* `#include` is dangerous, what a "translation unit" is, why the linker — not the compiler — emits `undefined reference to ...`, and why the same code links on your machine and not on CI. These are the questions that separate "I can solve LeetCode Hard" from "I can be trusted with a 2-million-line codebase." Every later part (objects, templates, STL internals, concurrency) sits on top of this mental model.

### Master table of contents (full series)

This part fully covers chapters 1–10. The remaining chapters are listed so you can see the spine of the whole course; they will be delivered in subsequent parts.

- **Part 1 — From Source to Executable** (this file): History, Evolution, Standards, Compilation Pipeline, Source Files, Headers, Translation Units, Linking, Name Mangling, Build Systems
- **Part 2 — The Object Model & Values**: Variables, Types, Memory Layout, Stack vs Heap, References, Pointers, `const` Correctness, Arrays, Strings, `std::string`
- **Part 3 — Functions & Namespaces**: Parameter Passing, Overloading, Default Arguments, `inline`, Namespaces, Overload Resolution
- **Part 4 — Classes & Lifetime**: Classes, Objects, Constructors, Destructors, Copy/Move special members, Rule of 0/3/5, RAII, Object Lifetime, Operator Overloading, `friend`
- **Part 5 — Memory & Ownership**: Dynamic memory, Smart pointers, `make_unique`/`make_shared`, control blocks, custom allocators, alignment
- **Part 6 — Inheritance & Polymorphism**: Inheritance, Virtual functions, VTables, Abstract classes, Slicing, Diamond/virtual inheritance
- **Part 7 — Generic Programming**: Templates, Specialization, Variadics, Concepts, `constexpr`/`consteval`/`constinit`, Type Traits
- **Part 8 — Value Semantics Deep Dive**: Value categories, `std::move`, `std::forward`, Universal references, Perfect forwarding, Copy elision / RVO, Move semantics traps
- **Part 9 — The STL**: Containers, Iterators, Algorithms, Allocators, Ranges, with internals and complexity
- **Part 10 — Concurrency**: Memory model, Threads, Atomics, Mutexes, Condition variables, Futures, `async`, coroutines
- **Part 11 — Robustness & Tooling**: Exceptions & error handling, Undefined Behavior, Optimizations, Debugging, Profiling, Sanitizers
- **Part 12 — Engineering at Scale**: Design patterns, SOLID in C++, CMake deep dive, package managers, unit testing, logging, codebase organization
- **Part 13 — Appendices**: Glossary, interview-question banks, output-prediction banks, cheat sheets, the tricky-questions chapter

---

## Table of contents (Part 1)

1. [History of C++](#1-history-of-c)
2. [Evolution of C++](#2-evolution-of-c)
3. [The C++ Standards](#3-the-c-standards)
4. [The Compilation Pipeline](#4-the-compilation-pipeline)
5. [Source Files](#5-source-files)
6. [Header Files](#6-header-files)
7. [Translation Units](#7-translation-units)
8. [Linking](#8-linking)
9. [Name Mangling](#9-name-mangling)
10. [Build Systems](#10-build-systems)
11. [Part 1 Cheat Sheet](#11-part-1-cheat-sheet)
12. [Sources & Further Reading](#12-sources--further-reading)

---

# 1. History of C++

## Concept overview

### The one-sentence version

C++ is what you get when you take C — a language designed to be a portable assembler — and ask, *"Can we keep all of C's speed and direct access to the machine, but also express ideas at the level a human thinks in?"*

### The problem that existed before

In the late 1970s a systems programmer had a brutal choice:

- **Assembly / C**: fast, close to the hardware, zero runtime cost — but with no language support for organizing large programs. A 100,000-line C program is a flat sea of functions and structs; the compiler does nothing to stop you from passing the wrong struct to the wrong function.
- **Simula 67 / Smalltalk**: rich abstractions — classes, inheritance, the very idea of an "object" — but built on runtime machinery (garbage collection, dynamic dispatch everywhere) that made them too slow for an operating system kernel or a network stack.

Bjarne Stroustrup hit this wall personally. For his 1979 PhD work at Cambridge he wrote a simulator in Simula and loved its class-based structure, then had to rewrite it in BCPL (a C ancestor) for speed and *hated* losing the abstractions. The lesson he drew was not "pick one"; it was **"the abstraction penalty is a tooling failure, not a law of nature."**

> "C makes it easy to shoot yourself in the foot; C++ makes it harder, but when you do, it blows your whole leg off."
> — **Bjarne Stroustrup**, creator of C++ (widely attributed; he has acknowledged the quip). It captures the bargain exactly: more power, more rope.

### The core insight

Stroustrup's founding design rule — repeated in his writing for forty years — is **zero-overhead abstraction**:

> "What you don't use, you don't pay for. And what you do use, you couldn't hand-code any better."
> — **Bjarne Stroustrup**, *The Design and Evolution of C++* (1994)

This is the single most important sentence in the entire language. It explains nearly every design decision you will meet in this course:

- Why C++ has no mandatory garbage collector (you'd pay for it even when you don't allocate).
- Why a `std::vector` is exactly a pointer + size + capacity, with no hidden header (it's as cheap as the array you'd write by hand).
- Why virtual functions are *opt-in* via the `virtual` keyword, not the default like in Java (you only pay for the vtable indirection when you ask for runtime polymorphism).
- Why templates generate specialized code at compile time rather than boxing everything into a common `Object` type.

Keep "zero-overhead" in your pocket. When a later chapter asks *"why is C++ like this?"*, the answer is usually this principle plus backward compatibility with C.

## Timeline of the origin

| Year | Event | Significance |
|------|-------|--------------|
| 1979 | Stroustrup begins **"C with Classes"** at Bell Labs | Adds classes, basic inheritance, inlining, default arguments to C |
| 1982 | Work begins on a true successor language | "C with Classes" was a preprocessor; the successor would be a real compiler (`Cfront`) |
| 1983 | The name **C++** is coined (by Rick Mascitti) | `++` is C's increment operator: "C, incremented." A pun and a thesis statement |
| 1985 | First commercial release; *The C++ Programming Language*, 1st ed. published | The language reaches the public; `Cfront` compiles C++ to C, then to machine code |
| 1989 | C++ 2.0 (multiple inheritance, abstract classes, `protected`) | The OOP feature set matures |
| 1990 | *The Annotated C++ Reference Manual* ("the ARM") | The de-facto spec before ISO standardization; templates and exceptions described |
| 1998 | **ISO/IEC 14882:1998** — C++ is standardized | C++ stops being "whatever Stroustrup's compiler does" and becomes an international standard |

> **A historical anecdote worth remembering.** The very first C++ compiler, `Cfront`, did not generate machine code at all — it *translated C++ into C*, then handed that C to the platform's C compiler. This is why so much of C++ is shaped to coexist with C, and it is also a beautiful illustration of a recurring engineering pattern: when you can't get the world to adopt your new thing directly, **compile down to something the world already supports.** (TypeScript→JavaScript and many others rediscovered this trick decades later.)

## Why this matters in real software

The "C compatibility + zero overhead" DNA is exactly why C++ ended up everywhere that performance is non-negotiable and you cannot afford a runtime you don't control:

- **Operating systems**: parts of Windows, large parts of macOS frameworks, device drivers.
- **Browsers**: Chromium (the engine behind Chrome and Edge) and Firefox's core are C++.
- **Game engines**: Unreal Engine and Unity's native core are C++.
- **Databases**: MySQL, MongoDB, ClickHouse.
- **Compilers/toolchains**: LLVM and GCC are themselves written in C++.
- **High-frequency trading**: where a microsecond is money, and a garbage-collection pause is unthinkable.
- **Embedded & automotive**: firmware, robotics, autonomous-vehicle stacks.

When you see job postings for these domains demand "deep C++," they are really asking for the mental model this course builds — not for the syntax you already know.

## Interview relevance

This is rarely asked directly, but it earns you credibility. If asked "why C++ over Java/Go for this service?", the *senior* answer is some version of: deterministic performance and memory control with zero-overhead abstractions, and direct interop with existing C/C++ libraries — at the cost of safety guarantees you must provide yourself.

#### Easy questions

- Who created C++, and what was it originally called?
- What does the `++` in "C++" refer to?

#### Medium questions

- Explain "zero-overhead abstraction" and give one concrete example of a C++ design decision it motivated.
- Why did C++ choose to remain backward-compatible with C, and name one cost of that decision.

#### Hard questions

- The first C++ compiler emitted C, not assembly. What constraints did that place on early C++ language features, and can you name a feature that is hard precisely *because* C++ must coexist with C? (Hint: think about how C++ exceptions interact with C functions on the call stack, or how `extern "C"` exists at all.)

---

# 2. Evolution of C++

## Concept overview

C++ did not appear fully formed. It accreted in distinct waves, each solving the pain of the previous era. Understanding the *waves* lets you read any C++ codebase and place it in time — "ah, this code is pre-C++11, that's why it's full of raw `new`/`delete` and manual loops."

### The four eras

```
            "C with Classes"            Modern C++              "Safe-ish, expressive C++"
   1979 ───────────────► 1998 ──────────────► 2011 ──────────────────────► 2026+
   |  OOP bolted onto C  |  standardized,     |  move semantics, RAII as    |  ranges, concepts,
   |  Cfront, templates  |  STL, exceptions   |  default, smart pointers,   |  coroutines, modules,
   |  exceptions added   |  but "manual" C++  |  auto, lambdas              |  reflection (C++26)
```

**Era 1 — Pre-standard (1979–1998).** OOP is added to C. The Standard Template Library (STL), proposed by **Alexander Stepanov and Meng Lee in 1994**, is the seismic event: it brings *generic programming* — containers and algorithms decoupled by iterators — and reshapes the standard library forever. (Per the ISO working group's own history, the STL's container/iterator/algorithm model became the spine of the standard library.)

**Era 2 — Standardized but manual (1998–2011).** C++ has classes, templates, exceptions, and the STL, but resource management is still by hand: you `new`/`delete`, you write copy constructors carefully, you fear leaks on every exception path. This is the C++ that gave the language its scary reputation.

**Era 3 — "Modern C++" (2011 onward).** C++11 is so transformative that Stroustrup said it "feels like a new language." Move semantics, `unique_ptr`/`shared_ptr`, `auto`, range-based `for`, lambdas, and `nullptr` arrive together. The idioms flip: manual memory management becomes a code smell; **RAII** and smart pointers become the default.

**Era 4 — Expressive and increasingly safe (2020+).** Concepts make template errors readable, ranges make algorithms composable, coroutines make async code linear, modules attack the `#include` model itself, and C++26 adds compile-time reflection and contracts.

### A worked illustration: the same loop across eras

Summing a vector — watch the abstraction climb while the machine code stays essentially identical (zero-overhead!).

```cpp
// Era 2 (C++98): index-based, manual
int sum = 0;
for (size_t i = 0; i < v.size(); ++i)
    sum += v[i];

// Era 2.5 (C++98 STL): iterators, but verbose
int sum = 0;
for (std::vector<int>::const_iterator it = v.begin(); it != v.end(); ++it)
    sum += *it;

// Era 3 (C++11): auto + range-for — the noise disappears
int sum = 0;
for (const auto& x : v)
    sum += x;

// Era 3 (C++11): algorithm, intent made explicit
int sum = std::accumulate(v.begin(), v.end(), 0);

// Era 4 (C++20 ranges): composable, no .begin()/.end() ceremony
int sum = std::ranges::fold_left(v, 0, std::plus{});   // (fold_left is C++23)
```

Each line says "add up the elements." The later versions say it more *honestly* — they encode intent, not mechanism — and a good optimizer compiles all of them to the same handful of instructions.

## Why the evolution matters

When you open an unfamiliar repository, the *vintage of the idioms* tells you how it will behave and where the bugs hide:

- Sees `std::auto_ptr`, raw `new`, `0` instead of `nullptr`, hand-rolled copy ctors → pre-2011 code; expect manual lifetime bugs.
- Sees `unique_ptr`, `= default`, `override`, lambdas → modern; trust the ownership story more.
- Sees concepts, ranges, `co_await`, `import std;` → bleeding edge; check your compiler version before you even build.

## Interview relevance

A favorite opener: *"What does 'Modern C++' mean to you?"* The strong answer is not a feature list — it's **a shift in defaults**: from manual resource management to RAII; from raw pointers to smart pointers and references; from `for`-index loops to algorithms and ranges; from "the programmer must remember" to "the type system enforces."

#### Easy questions

- What library did Stepanov and Lee contribute, and what is its core idea?
- Name three features introduced in C++11.

#### Medium questions

- Why is C++11 often described as "a new language"? Argue for and against the claim.
- Rewrite a C++98 iterator loop in two more modern styles and explain what each makes clearer.

#### Hard questions

- "Modern C++ is mostly about changing defaults, not adding capabilities." Defend or attack this thesis with concrete examples (RAII, move semantics, `enable_if` → concepts).

---

# 3. The C++ Standards

## Concept overview

### Why a *standard* exists at all

Before 1998, "C++" meant "whatever your compiler accepted." Code that built under Borland might not build under Sun's compiler. An **ISO standard** turns C++ into a contract: a precise document that says what every conforming compiler must accept and what each construct *means*. The standard is produced by **ISO/IEC JTC1/SC22/WG21**, the C++ working group, which meets several times a year and now ships a new revision every three years.

> **Important distinction.** The standard defines the *language and the standard library*. It does **not** ship a compiler. GCC, Clang/LLVM, and MSVC are independent *implementations* that race to support each new standard — often partially, and at different speeds. This is why "C++20 is done" and "my compiler fully supports C++20" are two very different statements, and why you will spend real time checking [cppreference's compiler-support tables](https://en.cppreference.com/w/cpp/compiler_support).

### The version macro

Every conforming compiler defines `__cplusplus` to the standard it's compiling for. This is how portable code adapts:

```cpp
#include <iostream>
int main() {
#if __cplusplus >= 202302L
    std::cout << "C++23 or later\n";
#elif __cplusplus >= 202002L
    std::cout << "C++20\n";
#elif __cplusplus >= 201703L
    std::cout << "C++17\n";
#elif __cplusplus >= 201402L
    std::cout << "C++14\n";
#elif __cplusplus >= 201103L
    std::cout << "C++11\n";
#else
    std::cout << "C++98/03 (or compiler not in standard mode)\n";
#endif
}
```

> **Gotcha that bites people on MSVC:** historically MSVC reported `__cplusplus == 199711L` regardless of the actual standard, unless you pass `/Zc:__cplusplus`. If a portability check "doesn't work on Windows," this is usually why.

## The standards, in order

The naming convention: the number is **the year the technical work was completed**, which can differ from the ISO publication year. The macro value `YYYYMM` reflects the *technical completion* (e.g., C++23 → `202302L`, finalized February 2023).

| Standard | ISO designation | Published | `__cplusplus` | One-line character |
|----------|-----------------|-----------|---------------|--------------------|
| **C++98** | ISO/IEC 14882:1998 | 1998 | `199711L` | The first standard: classes, templates, exceptions, STL |
| **C++03** | ISO/IEC 14882:2003 | 2003-10-16 | `199711L`* | Bug-fix/Technical Corrigendum; value-initialization fixes |
| **C++11** | ISO/IEC 14882:2011 | 2011-09 | `201103L` | The "new language": move semantics, `auto`, lambdas, smart pointers |
| **C++14** | ISO/IEC 14882:2014 | 2014-12 | `201402L` | Polish: generic lambdas, `make_unique`, variable templates |
| **C++17** | ISO/IEC 14882:2017 | 2017-12 | `201703L` | `optional`/`variant`/`any`, structured bindings, `if constexpr`, `filesystem` |
| **C++20** | ISO/IEC 14882:2020 | 2020-12 | `202002L` | The "big four": concepts, ranges, coroutines, modules; plus `<=>` |
| **C++23** | ISO/IEC 14882:2024 | 2024-10-19 | `202302L` | `expected`, `print`, `mdspan`, deducing `this`, ranges fills-in |
| **C++26** | (forthcoming) | shipped by WG21 2026-03-28; ISO publication to follow | `202602L` (expected) | Reflection, Contracts, `std::execution`, `std::simd`, `#embed` |

> \*Note: C++03 kept the same `__cplusplus` value as C++98 because it was a corrigendum, not a feature release. This is a genuine trivia trap.

### What each release actually gave you (the parts you will use)

**C++11 — the watershed.** If you learn one historical fact, learn this one. C++11 introduced, among much else: `auto` type deduction, range-based `for`, lambdas, **rvalue references and move semantics**, `std::unique_ptr` / `std::shared_ptr`, `nullptr`, `enum class`, `constexpr`, variadic templates, `std::thread`/`<mutex>`/`<atomic>`, uniform initialization with `{}`, and `= default`/`= delete`. Per Stroustrup, this is where C++ programming style fundamentally shifted.

**C++14 — the smoothing pass.** `std::make_unique` (C++11 shipped `make_shared` but *forgot* `make_unique` — a famous oversight), generic lambdas (`[](auto x){}`), `constexpr` function relaxations, variable templates, binary literals `0b1010`, digit separators `1'000'000`.

**C++17 — quality of life.** `std::optional`, `std::variant`, `std::any`, `std::string_view`, structured bindings (`auto [a, b] = pair;`), `if constexpr`, guaranteed copy elision, `std::filesystem`, parallel algorithms, inline variables, fold expressions.

**C++20 — the big four + ergonomics.**
- **Concepts**: named constraints on templates → readable template errors.
- **Ranges**: composable, lazy algorithm pipelines (`v | views::filter(...) | views::transform(...)`).
- **Coroutines**: `co_await`/`co_yield`/`co_return` for async and generators.
- **Modules**: a replacement for textual `#include`.
- Plus: the spaceship operator `<=>` (one operator generates all six comparisons), `std::span`, `std::format`, calendar/timezone in `<chrono>`, designated initializers, `constinit`/`consteval`.

**C++23 — fill in the gaps.** `std::expected<T,E>` (typed error returns without exceptions), `std::print`/`std::println` (finally, `printf`-like formatting that's type-safe), `std::mdspan` (multidimensional array views), **deducing `this`** (explicit object parameter — kills a whole category of CRTP boilerplate), `import std;` (the whole standard library as a module), ranges additions like `fold_left`, `zip`, `enumerate`.

**C++26 — the next leap.** Per Herb Sutter's March 2026 committee trip report and the WG21 ship announcement, the headliners are:
- **Static reflection** — compile-time introspection of types/members via the `^^` operator; Sutter called it the biggest upgrade since templates.
- **Contracts** — `pre`/`post` conditions and `contract_assert` as language features (adopted despite a notably non-unanimous vote and public concern from Stroustrup and others).
- **`std::execution`** (senders/receivers) — a unified async/parallel execution framework.
- **`std::simd`**, **`std::inplace_vector`**, **`#embed`** (embed binary files into source), **expansion statements**, and **`constexpr` exceptions**.

> Treat C++26 as *forthcoming*: technical work is complete and it shipped from WG21, but compiler support in mid-2026 is partial and evolving. Verify before relying on any C++26 feature in production.

## How to *choose* a standard in practice

This is a real engineering decision, not a "pick the newest" reflex:

| Constraint | Practical choice |
|------------|------------------|
| Legacy enterprise codebase, old toolchain | Often pinned at C++11 or C++14 |
| New service, modern Clang/GCC | C++20 is the sweet spot in 2026 (concepts + ranges, broad support) |
| Embedded / certified (automotive, aerospace) | Frequently C++14/17; certification lags the standard by years |
| Bleeding-edge / library author | C++23, experimenting with C++26 |

You usually select it in your build system (e.g. CMake `set(CMAKE_CXX_STANDARD 20)` or compiler flag `-std=c++20`). More on that in §10.

## Interview relevance

You will be asked *which standard a feature came from* surprisingly often, because it's a quick proxy for how current your knowledge is. The high-value mapping to memorize: **move semantics & smart pointers & lambdas = C++11**; **`make_unique` = C++14**; **`optional`/`string_view`/structured bindings/`if constexpr` = C++17**; **concepts/ranges/coroutines/modules = C++20**; **`expected`/`print`/deducing `this` = C++23**; **reflection/contracts = C++26**.

#### Easy questions

- Which standard introduced `auto`, lambdas, and move semantics?
- What does the macro `__cplusplus` tell you?

#### Medium questions

- `make_shared` shipped in C++11 but `make_unique` only in C++14. Why is that historically notable, and what's the practical lesson?
- Name the "big four" features of C++20 and what problem each solves.

#### Hard questions

- Your team's automotive product is certified against a toolchain that supports up to C++17. A new hire wants to use C++20 concepts. Walk through how you'd reason about whether and how to adopt a newer standard in this context.

##### Output prediction question

```cpp
#include <iostream>
int main() {
    long v = __cplusplus;
    std::cout << (v >= 201703L ? "modern" : "old") << ' ' << v << '\n';
}
```

**Expected output (when compiled with `-std=c++20` on GCC/Clang):**
```
modern 202002
```

**Reasoning.** `__cplusplus` is replaced by the preprocessor with the standard's macro value (`202002L` for C++20). The comparison `>= 201703L` is true, so `"modern"` prints. **Common mistake:** assuming this reflects the *compiler version* — it reflects the *standard mode you compiled in*, set by `-std=`. **MSVC tip:** without `/Zc:__cplusplus`, MSVC may print `199711` regardless — a classic "works on Linux, fails on Windows" surprise.

---

# 4. The Compilation Pipeline

## Concept overview

### The mental model you must internalize

In competitive programming you hit "Run" and code appears to execute. In reality, turning a `.cpp` file into a running program is a **multi-stage pipeline**, and every stage has its own error messages, its own failure modes, and its own tools. The single most useful thing this chapter gives you is the ability to read an error and know *which stage* produced it — because that tells you what kind of fix is even possible.

```
   foo.cpp                                                       a.out / foo.exe
      │                                                                 ▲
      ▼                                                                 │
 ┌─────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────────┐
 │ PREPROCESSOR │ → │   COMPILER   │ → │  ASSEMBLER   │ → │      LINKER      │
 │  (cpp stage) │   │ (front+back) │   │  (as stage)  │   │   (ld stage)     │
 └─────────────┘   └──────────────┘   └──────────────┘   └──────────────────┘
   #include            type-checking     text asm →           combine .o files,
   #define             optimization      machine code         resolve symbols,
   #ifdef              codegen           (object file .o)      pull in libraries
      │                    │                  │                     │
   foo.ii              foo.s              foo.o                  executable
 (preprocessed)        (assembly)        (object)
```

> The compiler driver (`g++`, `clang++`) hides this by running all stages for you. But each stage is separable, and learning to run them by hand is the fastest way to *understand* the language.

### Stage 1 — The Preprocessor

The preprocessor is a **dumb text-substitution engine** that runs *before* the compiler sees a single C++ token. It does not understand types, scopes, or expressions. It only obeys directives that start with `#`:

- `#include <x>` / `#include "x"` — literally paste the contents of the file here.
- `#define MAX 100` — find-and-replace `MAX` with `100`.
- `#ifdef` / `#ifndef` / `#if` / `#endif` — conditionally keep or delete text.
- `#pragma` — compiler-specific instructions (e.g. `#pragma once`).

This text-only nature is the root of most `#include` pain. Consider:

```cpp
#define SQUARE(x) x * x
int a = SQUARE(2 + 3);   // expands to: 2 + 3 * 2 + 3  ==  11, NOT 25!
```

The preprocessor doesn't know `x` is "a number." It pastes `2 + 3` into the text, and operator precedence does the rest. (Modern fix: use a `constexpr` function or template, not a macro — more in Part 7.) See the expansion yourself:

```bash
g++ -E foo.cpp -o foo.ii   # -E = stop after preprocessing
```

The output `foo.ii` is pure C++ with every `#include` inlined — often tens of thousands of lines, because `#include <iostream>` drags in a huge tree of headers. This is *the* reason C++ compiles slowly, and the motivation for modules (§6, Part 12).

### Stage 2 — The Compiler

Now real C++ begins. The compiler takes the preprocessed text (one **translation unit**, §7) and:

1. **Lexes & parses** it into an abstract syntax tree.
2. **Performs semantic analysis**: type checking, overload resolution, template instantiation, name lookup. *This* is where `error: no matching function for call to ...` and `error: 'x' was not declared in this scope` come from.
3. **Optimizes** an intermediate representation (in Clang/GCC: many passes — inlining, dead-code elimination, vectorization).
4. **Emits assembly** for the target architecture.

```bash
g++ -S foo.cpp -o foo.s   # -S = stop after compilation, emit assembly
g++ -S -O2 -masm=intel foo.cpp -o foo.s   # optimized, Intel-syntax asm
```

> **Key truth:** the compiler processes **one translation unit at a time, in isolation.** It does *not* see your other `.cpp` files. It will happily compile a call to a function it has only seen *declared*, trusting the linker to find the *definition* later. Hold onto this — it explains the entire next two chapters.

### Stage 3 — The Assembler

The assembler is a near-mechanical translator from textual assembly to binary machine code, producing an **object file** (`.o` on Unix, `.obj` on Windows). An object file contains machine code plus a **symbol table**: a list of names this unit *defines* and names it *needs from elsewhere*.

```bash
g++ -c foo.cpp -o foo.o    # -c = compile + assemble, but DO NOT link
nm foo.o                   # inspect the symbol table
```

### Stage 4 — The Linker

The linker (`ld`, invoked for you by `g++`/`clang++`) takes all the `.o` files plus libraries and stitches them into one executable. Its job is **symbol resolution**: for every "I need symbol `X`" in one object file, find the object file that says "I define `X`," and wire them together. The infamous `undefined reference to 'foo'` is the linker saying *"you used `foo` but nobody defined it."* Crucially, this error comes from the **linker, not the compiler** — which immediately tells you the problem is *missing definition / missing library / wrong build setup*, not *bad syntax*. (Full treatment in §8.)

## A complete hand-driven example

The clearest way to feel the pipeline is to drive each stage yourself.

```bash
# Given: main.cpp uses a function defined in math.cpp

g++ -c math.cpp -o math.o     # compile math TU → object file (no linking)
g++ -c main.cpp -o main.o     # compile main TU → object file (no linking)
g++ math.o main.o -o app      # LINK the two objects → executable
./app
```

If you misspell the function in `main.cpp`, you get a **compiler** error (it can't parse/resolve within the TU... actually it resolves the *declaration*). If you *declare* it correctly in `main.cpp` but never *define* it in any `.o`, you get a **linker** error. Internalizing which is which is a genuine skill — see the output-prediction question below.

## Bad → Better → Best: build hygiene

**Bad** — one giant compile-everything-every-time command (works for toy programs, agony at scale):
```bash
g++ a.cpp b.cpp c.cpp d.cpp -o app   # change one line, recompile ALL
```

**Better** — separate compilation, so editing one file only recompiles that one:
```bash
g++ -c a.cpp -o a.o   # only re-run the ones that changed
g++ -c b.cpp -o b.o
g++ a.o b.o c.o d.o -o app
```

**Best** — let a build system track dependencies and do the minimal rebuild for you (CMake/Make/Ninja; §10). You almost never invoke the linker by hand in real projects.

## Real-world relevance

- **Build times** are a first-class engineering concern. Google, Chromium, and LLVM invest enormously in distributed compilation (`distcc`, `goma`, Bazel remote execution) precisely because of this pipeline's cost — the preprocessor copying headers into every TU multiplies work.
- **Compiler Explorer (godbolt.org)** is the industry-standard playground for stage 2: paste C++, see the assembly, prove to yourself that an abstraction compiled to nothing. Strong C++ engineers live on it.
- Understanding stages is what lets you diagnose "compiles locally, fails on CI": a *compiler* error means the source differs or a flag differs; a *linker* error usually means a library is present on one machine and not the other.

## Useful flags reference

| Flag (`g++`/`clang++`) | Stops after | Output |
|------------------------|-------------|--------|
| `-E` | Preprocessing | `.ii` (expanded source) |
| `-S` | Compilation | `.s` (assembly) |
| `-c` | Assembly | `.o` (object file) |
| *(none)* | Linking | executable |
| `-O0`/`-O2`/`-O3` | — | optimization level |
| `-g` | — | include debug info |
| `-Wall -Wextra` | — | enable warnings (always do this) |

## Interview relevance

A classic screening question: *"Walk me through what happens when you compile and run a C++ program."* The four stages, with the key insight that **the compiler works on one translation unit in isolation and the linker resolves cross-unit symbols afterward**, is exactly the answer that signals real understanding.

#### Easy questions

- Name the four stages of the build pipeline in order.
- What does `g++ -c` do, and what does it *not* do?

#### Medium questions

- `undefined reference to 'foo'` — which stage produced this, and what are the three most likely causes?
- Why does `#include <iostream>` slow down compilation so much?

#### Hard questions

- Explain why the macro `SQUARE(x) x*x` invoked as `SQUARE(2+3)` gives 11. Then explain why this class of bug *cannot* occur with a `constexpr` function, in terms of which pipeline stage handles each.

##### Output prediction question

You have two files:

```cpp
// util.cpp
int triple(int x) { return x * 3; }     // definition exists, but...
```
```cpp
// main.cpp
int tripple(int);                        // note the typo: "tripple"
int main() { return tripple(5); }
```
Built with: `g++ -c util.cpp main.cpp && g++ util.o main.o -o app`

**Expected output:** a **linker** error, e.g.
```
undefined reference to `tripple(int)'
```

**Step-by-step reasoning.**
1. `main.cpp` compiles *successfully* on its own — `tripple` is properly *declared*, and the compiler trusts the linker to find its definition. No compiler error.
2. `util.cpp` compiles fine; it defines `triple` (correct spelling).
3. At link time, the linker looks for a definition of `tripple` (the misspelling) and finds none — `util.o` only offers `triple`. **Undefined reference.**

**Why this is the whole lesson of §4.** The bug is a *typo*, which feels like it should be a "compiler" problem, but because the compiler handles each TU in isolation and only needs a *declaration* to compile a call, the mismatch surfaces at *link* time. **Interview tip:** if you can explain *why this is a linker error and not a compiler error*, you've demonstrated the core mental model. **Note:** because of name mangling (§9), the linker error shows the *demangled* signature `tripple(int)`, confirming C++ encodes the parameter types into the symbol.

---

# 5. Source Files

## Concept overview

### What a source file *is*, formally

A C++ **source file** (`.cpp`, `.cc`, `.cxx`, `.C`) is the input the *compiler driver* is pointed at. After the preprocessor runs (pasting in all `#include`d files and expanding macros), the result is a single **translation unit** (§7). So: *one source file → one translation unit → one object file*. This 1:1:1 relationship is the backbone of how C++ projects are physically organized.

> **Terminology precision (interviewers care):** the things you `#include` (headers) are *not* themselves compiled. Only `.cpp` files are fed to the compiler. Headers get *pulled into* `.cpp` files by the preprocessor and are compiled *as part of* the including translation unit. A header that nobody includes is never compiled at all.

### File extension conventions

| Extension | Meaning | Where you'll see it |
|-----------|---------|---------------------|
| `.cpp` | C++ source | Most common, default in most tooling |
| `.cc` | C++ source | Google style, LLVM, Chromium |
| `.cxx`, `.C` | C++ source | Older/Unix conventions |
| `.h` | header | C and C++ both; ambiguous |
| `.hpp` | C++ header | Signals "C++ only" |
| `.ixx`, `.cppm` | module interface | C++20 modules (compiler-specific) |

These are conventions, not rules — the compiler decides language by flag or by extension table. Teams enforce one style for sanity.

### The "one definition, declared everywhere" split

The defining structural idiom of C++ — the thing you never needed in single-file competitive code — is splitting code into a **header (`.hpp`) that declares** and a **source (`.cpp`) that defines**:

```cpp
// geometry.hpp  — the DECLARATION (the promise / the interface)
#pragma once
double area_of_circle(double radius);   // "this function exists somewhere"
```
```cpp
// geometry.cpp  — the DEFINITION (the implementation)
#include "geometry.hpp"
constexpr double PI = 3.14159265358979;
double area_of_circle(double radius) {  // the actual body
    return PI * radius * radius;
}
```
```cpp
// main.cpp — the USE
#include "geometry.hpp"               // sees the declaration, can call it
#include <iostream>
int main() {
    std::cout << area_of_circle(2.0) << '\n';
}
```

Why split like this? Because the compiler only needs the **declaration** to compile a *call* (it needs to know the name, parameter types, and return type to type-check). It needs the **definition** exactly once across the whole program, supplied by *one* `.cpp` at link time. This separation is what lets a 10,000-file project recompile only the files that changed (§4 "Better"). The full reasoning lives in §6 and §7.

## Bad → Better → Best

**Bad** — putting everything (including function *bodies*) in a header and including it from many `.cpp` files:
```cpp
// math.hpp  — BAD: a non-inline definition in a header
int add(int a, int b) { return a + b; }   // included by 3 .cpp files → 3 definitions
```
This violates the **One Definition Rule (ODR)** — the linker finds three `add` definitions and errors with "multiple definition." (Why it's three and not one: each `.cpp` is a separate TU, each gets its own copy.)

**Better** — declare in header, define in *one* source file:
```cpp
// math.hpp
int add(int a, int b);          // declaration only
// math.cpp
int add(int a, int b) { return a + b; }   // single definition
```

**Best (for tiny functions you *want* inlined)** — mark it `inline`, which tells the linker "multiple identical definitions are fine, merge them":
```cpp
// math.hpp
inline int add(int a, int b) { return a + b; }   // OK in a header, included anywhere
```
(The real meaning of `inline` is "ODR-exempt / may be defined in multiple TUs," not "please inline this" — covered fully in Part 3.)

## Real-world relevance

In any serious codebase (LLVM, Chromium, a bank's risk engine), this header/source split is *the* organizing principle. It controls:
- **Build incrementality** — touch a `.cpp`, rebuild one object; touch a widely-included `.hpp`, rebuild the world (which is why minimizing header dependencies is a senior skill).
- **Encapsulation** — the header is your *public API*; the `.cpp` hides implementation. Consumers compile against the header without seeing your code.
- **Compile firewalls** — patterns like the **PImpl idiom** (Part 4) exist specifically to keep implementation details out of headers so editing them doesn't trigger massive rebuilds.

## Interview relevance

#### Easy questions

- What's the difference between a source file and a header file?
- How many object files does one `.cpp` typically produce?

#### Medium questions

- Why do we declare functions in headers but define them in source files? What does each give the compiler?
- You put `int add(int,int){...}` in a header included by two `.cpp` files and got a "multiple definition" linker error. Explain and give two fixes.

#### Hard questions

- A function defined directly in a header builds fine when only one `.cpp` includes it, but fails to link once a second `.cpp` includes it. Walk through the per-translation-unit reasoning, then explain precisely why `inline` (or moving it to a `.cpp`) fixes it and what tradeoff each fix makes.

---

# 6. Header Files

## Concept overview

### Why headers exist at all

The compiler processes one translation unit at a time and needs to know about every name *before* it's used (C++ requires declaration-before-use). If `main.cpp` calls a function living in `geometry.cpp`, how does `main.cpp`'s translation unit learn that function's signature? It can't see the other `.cpp`. The answer: a shared text file — the **header** — that both `.cpp` files `#include`, so each translation unit gets an identical *declaration*.

A header is therefore a **shared declaration sheet**, pasted into every file that needs it. That "pasted" word matters: `#include` is the preprocessor doing literal text insertion (§4). The header isn't linked or imported in any clever sense; its bytes are copied into your file before compilation.

### What belongs in a header vs a source file

| Put in the **header** (`.hpp`) | Put in the **source** (`.cpp`) |
|--------------------------------|--------------------------------|
| Function *declarations* | Function *definitions* (bodies) |
| Class *definitions* (the layout/members) | Out-of-line member function bodies |
| `template` definitions (must be visible to instantiate) | Implementation-only helpers |
| `inline` / `constexpr` functions | Anything you want to hide / change without recompiling clients |
| `using` aliases, `enum`s, constants meant to be shared | File-local statics, anonymous-namespace helpers |

> **Subtlety that surprises people:** a *class definition* (its data members and member function signatures) lives in the **header**, because any code creating an object of that class must know its size and layout to lay it out on the stack. Yet the member function *bodies* usually live in the `.cpp`. The class is "declared and laid out" in the header; "implemented" in the source. Templates are the big exception — their definitions must be in the header (Part 7 explains why).

### The Include Guard: solving the double-inclusion problem

Because headers include other headers, the same header can get pasted into one translation unit twice (diamond of includes). If that header defines a `struct`, you now have two definitions in one TU → compile error. The fix is an **include guard**:

```cpp
// vector3.hpp
#ifndef VECTOR3_HPP        // if this token is NOT yet defined...
#define VECTOR3_HPP        // ...define it (so a second pass skips the body)
struct Vector3 { double x, y, z; };
#endif // VECTOR3_HPP
```

Walk through the mechanism, because it's a great preprocessor exercise:

```
First time vector3.hpp is pasted:
    VECTOR3_HPP not defined → enter the block → define VECTOR3_HPP → keep struct.
Second time it's pasted (same TU):
    VECTOR3_HPP IS now defined → skip everything to #endif → struct seen once. ✔
```

Modern shorthand — most compilers support `#pragma once`, which does the same thing without the symbol dance:

```cpp
// vector3.hpp
#pragma once
struct Vector3 { double x, y, z; };
```

| | Classic include guard | `#pragma once` |
|---|----------------------|----------------|
| Standard? | Yes (pure C++) | No, but ~universally supported |
| Risk of name collision | Yes, if two files pick the same macro | No |
| Risk with symlinks/copies of same header | None (name-based) | Can mis-fire if the same file appears under two paths |
| Verbosity | 3 lines | 1 line |
| Common modern practice | Still seen, very portable | Very common; some style guides prefer it |

> **Why guards are needed but `inline`/templates still cause issues:** an include guard prevents *double inclusion within one TU*. It does **nothing** across *different* TUs — each `.cpp` is preprocessed independently and re-pastes the header fresh. That's why a non-`inline` function *definition* in a guarded header *still* causes a multiple-definition **linker** error across TUs. Guards solve the compile-time duplicate; ODR/`inline` solve the link-time duplicate. Conflating these two is one of the most common misunderstandings in all of C++.

### The dependency-cost of headers

Every `#include` in a header is a tax paid by *everyone* who includes that header, transitively. `#include <iostream>` can drag in hundreds of thousands of lines. This is why:

- You **forward-declare** instead of `#include` when you only need a pointer/reference to a type (you don't need its full definition to hold a `Foo*`):
  ```cpp
  class Foo;            // forward declaration — enough for Foo* / Foo&
  void use(Foo* p);     // OK without #include "foo.hpp"
  ```
- You keep headers lean; heavy includes go in `.cpp` files.
- The **PImpl idiom** and, ultimately, **modules** (C++20) exist to break this transitive-include cost.

## `<...>` vs `"..."` includes

```cpp
#include <vector>        // angle brackets: search system/standard include paths first
#include "myheader.hpp"  // quotes: search the current file's directory first, then system
```
The difference is *search order*, not magic: quotes look locally first (for your own project headers), angle brackets look in configured include directories first (for the standard library and installed third-party libraries). Mixing them up is why "cannot open include file" appears.

## Bad → Better → Best

**Bad** — heavy includes in a widely-shared header, no guard:
```cpp
// widget.hpp  — every includer now pays for <vector>, <string>, <map>, and risks double-def
#include <vector>
#include <string>
#include "huge_engine.hpp"
struct Widget { /* ... */ };
```

**Better** — guard it, and include only what the header truly needs:
```cpp
#pragma once
#include <string>           // genuinely used in the interface below
class Engine;               // forward-declare; full definition not needed here
struct Widget {
    std::string name;
    Engine* engine;         // a pointer only needs the forward declaration
};
```

**Best** — minimal interface header + put heavy implementation includes in the `.cpp`; consider PImpl when implementation churns:
```cpp
// widget.hpp
#pragma once
#include <memory>
class Widget {
public:
    Widget(); ~Widget();
    void render();
private:
    struct Impl;                  // hidden implementation type
    std::unique_ptr<Impl> pimpl;  // clients never see Impl's includes
};
// widget.cpp pulls in <vector>, huge_engine.hpp, etc. — clients don't.
```

## Real-world relevance

- **Build-time engineering:** at Google/Chromium scale, "include-what-you-use" tooling and strict header hygiene are mandatory because a careless `#include` in a core header can add minutes to every build. Header dependency graphs are literally monitored.
- **API design:** your header *is* your published interface. Stable libraries (Boost, Qt, the standard library) put enormous care into what their headers expose.
- **Modules (C++20)** were designed specifically to kill the textual-include model: `import std;` parses the standard library once instead of re-pasting and re-parsing it in every TU. Adoption is still maturing in 2026 due to build-system and tooling support.

## Interview relevance

#### Easy questions

- What is an include guard and why is it needed?
- What's the difference between `#include <x>` and `#include "x"`?

#### Medium questions

- Does an include guard prevent multiple-definition *linker* errors across translation units? Explain.
- When can you forward-declare a class instead of including its header, and when can't you?

#### Hard questions

- Your team's build went from 4 minutes to 11 minutes after someone added `#include "database.hpp"` (which transitively includes 200 headers) into a core utility header used by 800 files. Explain the mechanism, and propose three concrete fixes ranked by effort vs payoff.

##### Output prediction question

```cpp
// point.hpp  (NO include guard, NO inline)
struct Point { int x, y; };

// a.cpp
#include "point.hpp"
#include "point.hpp"   // included twice in the SAME translation unit
int main() { Point p{1,2}; return p.x; }
```

**Expected output:** a **compiler** error — redefinition of `struct Point` within translation unit `a.cpp`.

**Reasoning.** Without a guard, the preprocessor pastes the `struct Point` definition twice into one TU. C++ forbids defining the same type twice in one TU (a within-TU ODR violation), so the *compiler* (not linker) rejects it. **Fix:** add `#pragma once` or an include guard. **Contrast it with the §5/§8 case:** if instead a *function definition* in a guarded header were included by two *different* `.cpp` files, the guard would not help and you'd get a *linker* multiple-definition error. Same word "multiple definition," two completely different stages and fixes — interviewers love probing whether you can tell them apart.

---

# 7. Translation Units

## Concept overview

### The precise definition

A **translation unit (TU)** is *the source file after the preprocessor has finished with it* — i.e., a `.cpp` file with every `#include` recursively pasted in and every macro expanded. It is the unit of work the compiler actually compiles, and it produces exactly one object file. The C++ standard's whole notion of "separate compilation" is built on the TU: each TU is compiled **independently**, knowing nothing about any other TU.

```
   string.cpp ─┐
   <string>  ──┤  preprocessor    ┌──────────────────┐    compiler     ┌────────┐
   <vector>  ──┼───────────────►  │ ONE translation  │ ──────────────► │ foo.o  │
   "util.hpp"──┘  (paste & expand)│ unit (all text)  │                 └────────┘
```

> **Why "independently" is the crux of everything.** Because each TU is compiled in isolation, the compiler in `main.cpp`'s TU has no idea what's in `geometry.cpp`'s TU. It only knows what the *headers* told it (declarations). This is *why* headers exist, *why* you get linker errors for missing definitions, and *why* the same global name in two TUs must be reconciled by rules (the ODR) rather than by the compiler simply "seeing both."

### The One Definition Rule (ODR) — the law that governs TUs

The ODR is the single most important rule connecting translation units. Stated practically:

1. **Within a single TU**, every entity (variable, function, class, template) may be *defined at most once*.
2. **Across the whole program**, every non-`inline` function and every (non-`inline`) global variable that is *used* must be *defined exactly once* — no more, no less.
3. **Classes, `inline` functions, and templates** may be defined in *multiple* TUs, **but every definition must be token-for-token identical** (because each TU needs its own copy, and they'd better agree).

Violations split by who catches them:

| Violation | Caught by | Typical message |
|-----------|-----------|-----------------|
| Defined twice in one TU | **Compiler** | "redefinition of 'X'" |
| Non-inline function/global defined in two TUs | **Linker** | "multiple definition of 'X'" |
| Used but never defined | **Linker** | "undefined reference to 'X'" |
| Class/inline/template defined differently in two TUs | **Nobody** (often) → **Undefined Behavior** | silent, possibly a crash — the nastiest kind |

That last row is genuinely dangerous: if two TUs see *different* definitions of the same `struct` (say, because a `#define` changed a member's type before the include in one file), the program may compile and link and then corrupt memory at runtime. This is a classic, brutal ODR-violation bug.

### `extern` and sharing a global across TUs

To share *one* global variable across TUs, you declare it `extern` in a header (declaration — "exists somewhere") and define it in exactly one `.cpp`:

```cpp
// config.hpp
#pragma once
extern int g_verbosity;     // declaration: visible to every includer

// config.cpp
int g_verbosity = 0;        // THE single definition (no extern)

// main.cpp
#include "config.hpp"
int main() { return g_verbosity; }   // uses the shared global; linker wires it up
```

Forget the definition in `config.cpp` → "undefined reference." Define it in `config.hpp` *without* `extern` → every includer defines it → "multiple definition." This little trio (`extern` decl in header, one def in source, use anywhere) is the canonical way to share state, and a frequent interview probe.

### Internal vs external linkage (the visibility of names across TUs)

Each name in a TU has a **linkage** that decides whether other TUs can refer to it:

- **External linkage** — the name is visible to other TUs (can be referenced via a matching declaration). Default for non-`const` globals and free functions.
- **Internal linkage** — the name is private to its TU. Achieved with `static` at namespace scope, or (preferred) an **anonymous namespace**:
  ```cpp
  // helpers.cpp
  namespace {                  // anonymous namespace → internal linkage
      int secret_helper() { return 42; }   // invisible to other TUs
  }
  static int counter = 0;      // also internal linkage (older C-style way)
  ```
- **No linkage** — local variables; not referable by name from anywhere else.

Why this matters: two TUs can each define their *own* `secret_helper` with no clash, because internal linkage makes each private. This is how you avoid polluting the global namespace and how you prevent accidental ODR collisions. (Anonymous namespaces are the modern, more powerful replacement for file-scope `static`; covered more in Part 3.)

## A concrete multi-TU walkthrough

```cpp
// counter.hpp
#pragma once
extern int g_count;     // shared global (declaration)
void increment();       // function declaration
```
```cpp
// counter.cpp   → TU #1
#include "counter.hpp"
int g_count = 0;                 // the one definition of the global
void increment() { ++g_count; }  // the one definition of the function
```
```cpp
// main.cpp      → TU #2
#include "counter.hpp"
#include <iostream>
int main() {
    increment(); increment();
    std::cout << g_count << '\n';   // prints 2
}
```

```
 TU #1 (counter.o)              TU #2 (main.o)
 ┌────────────────────┐        ┌──────────────────────────┐
 │ DEFINES g_count     │◄───────┤ NEEDS g_count (extern)   │
 │ DEFINES increment() │◄───────┤ NEEDS increment()        │
 └────────────────────┘  link   └──────────────────────────┘
            └────────── linker resolves the two NEEDs ──────────┘  → ./app prints 2
```

Each TU compiled alone; the *linker* married TU #2's "needs" to TU #1's "defines." That is the entire model.

## Real-world relevance

- **Incremental builds** are *defined* by TUs: change one `.cpp`, only its TU recompiles. Architecting code so that "hot" files have few/small TUs (and don't drag huge headers) is a direct lever on developer productivity at scale.
- **ODR violations** are a notorious source of heisenbugs in large C++ programs, especially across shared libraries compiled with different flags or macro settings. Tools like the linker's ODR checks, `-fsanitize=...`, and gold/lld diagnostics exist to catch them.
- **Anonymous namespaces** are everywhere in well-written libraries (LLVM uses them heavily) to keep implementation helpers private to a TU.

## Interview relevance

This is *premium* interview material because it cleanly separates people who've only done single-file coding from people who've built software.

#### Easy questions

- Define "translation unit." How many object files does one TU produce?
- What does `extern` do for a global variable?

#### Medium questions

- State the One Definition Rule. Give one violation caught by the compiler and one caught by the linker.
- What is the difference between internal and external linkage, and how do you give a function internal linkage in modern C++?

#### Hard questions

- Two source files each `#include` a header that contains `struct Config { int a; };`, but one of them does `#define int long` before the include (contrived, but illustrative). The program compiles, links, and then crashes. Explain in ODR terms why this is *undefined behavior* and why neither the compiler nor the linker is obligated to catch it.

##### Output prediction question

```cpp
// a.cpp
#include <iostream>
namespace { int helper() { return 1; } }   // internal linkage
int from_a() { return helper(); }

// b.cpp
#include <iostream>
namespace { int helper() { return 2; } }   // a DIFFERENT helper, also internal
int from_b() { return helper(); }

// main.cpp
#include <iostream>
int from_a(); int from_b();
int main() { std::cout << from_a() << from_b() << '\n'; }
```

**Expected output:**
```
12
```

**Reasoning.** Each anonymous-namespace `helper` has **internal linkage**, so it is *private to its own translation unit*. There is no ODR violation and no clash: `a.cpp`'s `from_a` calls *its* `helper` (returns 1), `b.cpp`'s `from_b` calls *its* `helper` (returns 2). Output is `1` then `2` → `12`. **Common mistake:** assuming "two functions with the same name and signature must collide." They only collide if they have *external* linkage. **Interview tip:** this is exactly why anonymous namespaces are the idiomatic way to write TU-local helpers — name reuse is free and safe.

---

# 8. Linking

## Concept overview

### What the linker is for

The compiler produces object files full of machine code, but with *holes*: places that say "call the function `foo`, whose address I don't know yet." The **linker** fills those holes. Its job is **symbol resolution** (match every "I need symbol X" to exactly one "I define symbol X") and **relocation** (assign final addresses and patch the references). It then produces an executable or a library.

```
   main.o                math.o               libfmt.a (static lib)
 ┌────────────┐        ┌────────────┐        ┌──────────────────┐
 │ defines: main│      │ defines:    │        │ defines: fmt::...│
 │ needs:  area │─────►│   area      │        │                  │
 │ needs:  fmt  │──────┼─────────────┼───────►│                  │
 └────────────┘        └────────────┘        └──────────────────┘
        └──────────────── L I N K E R ──────────────────┘
                              │
                              ▼
                       executable (all holes filled)
```

### Two flavors of error, revisited and completed

The linker emits exactly the two errors that haunt new C++ engineers:

1. **`undefined reference to 'X'`** — you *used* X, but no object file or library *defines* it. Causes: forgot to compile/link the `.cpp` that defines it; signature mismatch (so the mangled name differs — §9); forgot to link a library (`-lfmt`); declared but never defined.
2. **`multiple definition of 'X'`** — two object files both *define* X (a non-`inline` function or global in a header included by multiple TUs, or the same `.cpp` linked twice). Fix: `inline`, move definition to one `.cpp`, or anonymous namespace.

### Static vs dynamic linking

This distinction is huge in real software, and a common interview question.

| | **Static linking** | **Dynamic linking** |
|---|--------------------|--------------------|
| What it is | Library code is *copied into* your executable at link time | Library stays separate (`.so`/`.dll`/`.dylib`), loaded at run time |
| File suffix | `.a` (Unix), `.lib` (Windows) | `.so` (Linux), `.dll` (Windows), `.dylib` (macOS) |
| Executable size | Larger (carries the code) | Smaller (just references) |
| Startup | No load step for the lib | Loader (`ld.so`) resolves & maps libs at launch |
| Updates | Must relink to get library bug-fixes | Swap the shared lib, no relink (a security-patch win) |
| Deployment | Self-contained binary | Must ship/locate the libs ("DLL hell", `LD_LIBRARY_PATH`) |
| Memory | Each process has its own copy | One copy of the lib shared across processes |
| Performance | Slightly faster calls (no PLT indirection) | Tiny per-call indirection cost |

```
STATIC:                                   DYNAMIC:
┌──────────────────────────────┐         ┌────────────────┐   ┌──────────────┐
│ executable                   │         │ executable     │──►│ libssl.so    │ (loaded
│  ┌── your code               │         │  your code     │   │ (one shared  │  at run
│  └── COPY of libssl code     │         │  + references  │──►│  copy)       │  time)
└──────────────────────────────┘         └────────────────┘   └──────────────┘
```

> **Real-world stakes.** Linux distributions overwhelmingly favor *dynamic* linking so a single security patch to, say, OpenSSL fixes every program that links it without rebuilding them all. Conversely, statically-linked binaries (and Go's whole philosophy) prize *deployment simplicity*: one file, no "missing .so" surprises. HFT shops sometimes static-link aggressively to remove the loader's indirection and lock down exactly what's in the binary.

### Link order matters (a classic Unix footgun)

The GNU linker processes libraries left-to-right and, for static libraries, only pulls in what's *already* been requested by something to its left. So:

```bash
g++ main.o -lmath -o app    # WRONG if main needs math: math is seen before its need is known? 
g++ -lmath main.o -o app    # WRONG: library before the object that needs it
g++ main.o -lmath -o app    # RIGHT: objects first, then the libraries they need
```
A surprising number of "undefined reference" errors are really *link-order* errors, not missing-library errors. The rule of thumb: **put libraries after the objects/libraries that depend on them.**

## Inspecting symbols (do this to learn)

```bash
nm -C main.o            # list symbols; -C demangles C++ names (see §9)
nm -C main.o | grep ' U '   # 'U' = Undefined (needed from elsewhere)
nm -C main.o | grep ' T '   # 'T' = defined in the text (code) section
ldd ./app               # which shared libraries the executable needs (Linux)
objdump -d ./app        # disassemble
readelf -d ./app        # dynamic section, needed libraries
```

`nm` showing a symbol as `U` (undefined) in your final binary that *isn't* provided by a shared lib is the smoking gun for an "undefined reference."

## Bad → Better → Best

**Bad** — fragile manual link line, wrong order, missing lib:
```bash
g++ -lssl main.o crypto.o -o app   # ssl before the objects that need it → maybe undefined refs
```

**Better** — correct order, explicit:
```bash
g++ main.o crypto.o -lssl -lcrypto -o app
```

**Best** — describe dependencies declaratively and let the build system compute link order and flags:
```cmake
# CMakeLists.txt (excerpt)
add_executable(app main.cpp crypto.cpp)
target_link_libraries(app PRIVATE OpenSSL::SSL OpenSSL::Crypto)
```
CMake (with `find_package(OpenSSL)`) knows the right libraries, include paths, and order. You stop fighting the linker by hand. (§10.)

## Real-world relevance

- **`undefined reference to 'vtable for X'`** is a famous specific case: it usually means a class with virtual functions has a non-inline virtual (often the first declared one, or the destructor) that you *declared but never defined*. The compiler emits the vtable in the TU that defines the "key function"; if that definition is missing, the vtable is never emitted → link error. (You'll meet vtables in Part 6; file the symptom now.)
- **`extern "C"`** controls linking between C++ and C: it disables name mangling so a C++ symbol can be found by a C linker (and vice versa). This is *the* mechanism behind every C library you call from C++. (§9.)
- **Shared-library ABI stability** is a multi-billion-dollar concern: changing a class's layout in a `.so` without bumping its version breaks every program that linked it — the source of many production outages.

## Interview relevance

#### Easy questions

- What two error messages does the linker produce, and what does each mean?
- What's the difference between a `.a` and a `.so` file?

#### Medium questions

- Compare static and dynamic linking across binary size, updates, startup, and deployment.
- You're sure the library is installed and the function exists, yet you still get "undefined reference." Name three causes other than "library not installed."

#### Hard questions

- Explain `undefined reference to 'vtable for Shape'`. Why does it mention a vtable, which function's absence typically triggers it, and why is it a *link*-time and not compile-time error?

##### Output prediction question

Files and command:
```cpp
// lib.cpp
int square(int x) { return x * x; }
```
```cpp
// main.cpp
extern "C" int square(int);     // declared with C linkage!
int main() { return square(5); }
```
Built with: `g++ -c lib.cpp main.cpp && g++ lib.o main.o -o app`

**Expected output:** a **linker** error: `undefined reference to 'square'`.

**Reasoning.** `lib.cpp` compiles `square` with **C++ linkage**, so its symbol is *mangled* (e.g. `_Z6squarei`). `main.cpp` declares `square` as `extern "C"`, so it looks for the *unmangled* C symbol `square`. The two names don't match → the linker can't resolve the reference. **Fix:** make both sides agree — either remove `extern "C"`, or wrap the definition in `extern "C"` too. **Interview tip:** this is the cleanest demonstration that *linking is purely about symbol-name matching*, and that name mangling (next section) is the bridge between the type system and the linker. **Common mistake:** thinking the function "is right there in `lib.o`" — it is, but under a *different name*.

---

# 9. Name Mangling

## Concept overview

### The problem it solves

C++ has features C does not: function overloading (`f(int)` and `f(double)` coexist), namespaces, classes with member functions, templates. But the **linker is a simple, old, language-agnostic tool** that only matches *symbol names* (strings). If both overloads were just called `f`, the linker couldn't tell them apart, and `std::vector<int>` vs `std::vector<double>` would collide.

**Name mangling** is the compiler's solution: it **encodes the full signature — namespace, class, function name, parameter types, const-ness, template arguments — into a single unique symbol string.** This lets the dumb linker keep working unchanged while C++ gets overloading and namespaces "for free."

> This is a textbook instance of the zero-overhead philosophy meeting pragmatism: rather than invent a new linker that understands C++ types, C++ *encodes its rich type information into the existing string-matching machinery.*

### What it looks like

```cpp
namespace geo { int area(int w, int h); }
int area(int w, int h);
double area(double r);
```
Under the Itanium C++ ABI (used by GCC and Clang on Linux/macOS), these mangle roughly to:

| Source declaration | Mangled symbol (Itanium ABI) |
|--------------------|------------------------------|
| `int area(int, int)` | `_Z4areaii` |
| `double area(double)` | `_Z4aread` |
| `geo::area(int, int)` | `_ZN3geo4areaEii` |

Decode `_Z4areaii`: `_Z` = "this is a mangled C++ name", `4area` = a 4-letter identifier "area", `ii` = two `int` parameters. `_ZN3geo4areaEii`: `N...E` brackets a nested name, `3geo` = namespace "geo", `4area` = "area", then `ii`. You don't memorize this — you recognize it, and you let tools demangle it:

```bash
echo '_ZN3geo4areaEii' | c++filt    # → geo::area(int, int)
nm -C app                            # -C auto-demangles
```

> **MSVC uses a completely different (and uglier) scheme**, e.g. `?area@geo@@YAHHH@Z`. Demangle with `undname` or by reading the linker's diagnostics. The *concept* is identical; only the encoding differs — which is precisely why object files from MSVC and GCC are not link-compatible (different ABI).

### `extern "C"` — turning mangling off

Because C has no overloading, C symbols are **unmangled** (`area` stays `area`). To call C from C++ (or expose a C++ function to C), you wrap declarations in `extern "C"`, which tells the compiler "use C linkage — do not mangle this name":

```cpp
extern "C" {
    int c_library_init(int);     // symbol stays "c_library_init"
    void c_library_shutdown();
}

extern "C" int my_plugin_entry();  // single-declaration form
```

This is *the* glue for the entire C ecosystem: every time you `#include <cstdio>` and call `printf`, or load a C plugin, `extern "C"` is what makes the names match. It's also why you saw the §8 output-prediction failure: mismatched mangling = unresolved symbol.

### Why you actually need to understand mangling

You will *read* mangled names in the wild:
- **Linker errors** print them (often demangled now, but not always, especially on older toolchains or with templates).
- **Stack traces / crash dumps** sometimes show raw mangled frames.
- **Profilers and `perf`** may show mangled symbols.
- **ABI debugging** — "why won't this `.so` from another compiler link?" — is fundamentally a mangling/ABI mismatch.

Being able to glance at `_ZNSt6vectorIiSaIiEE9push_backEOi` and think "that's `std::vector<int>::push_back`" is a real, time-saving skill.

## ABI: the bigger picture mangling belongs to

**ABI (Application Binary Interface)** is the contract for compiled code: name mangling scheme, how arguments are passed (registers vs stack), struct layout/padding, how exceptions propagate, vtable layout. Two compilers/versions are **ABI-compatible** only if all of these agree. Name mangling is the most *visible* part of the ABI, but a subtle layout difference can let things link and then crash. The **Itanium C++ ABI** is the de-facto standard on Linux/macOS (GCC + Clang deliberately agree on it, which is why you can mix GCC- and Clang-compiled objects); MSVC has its own. This is why precompiled C++ libraries are distributed per-compiler and why C++ is much harder to ship as a binary plugin interface than C — and why plugin systems often expose a **C** ABI (`extern "C"`) precisely to dodge the mangling/ABI problem.

## Real-world relevance

- **Plugin systems** (game engines, DAWs, browsers' NPAPI-era plugins) expose `extern "C"` entry points so any compiler can load them.
- **Foreign function interfaces** — calling C++ from Python (pybind11), Rust, etc. — wrestle constantly with mangling/ABI.
- **`std::abi`-sensitive bugs**: the libstdc++ "dual ABI" episode around `std::string`/`std::list` (the `_GLIBCXX_USE_CXX11_ABI` flag) caused real-world `undefined reference` storms when objects built with different `string` ABIs were linked — pure mangling/ABI in action.

## Interview relevance

#### Easy questions

- What is name mangling and what problem does it solve?
- What does `extern "C"` do?

#### Medium questions

- Why can C++ support function overloading at the linker level when C cannot?
- How do you demangle a symbol like `_Z4areaii`?

#### Hard questions

- You have a C++ library compiled with GCC and an application compiled with MSVC. They won't link. Explain, in terms of mangling and ABI, why, and describe the standard workaround used by cross-compiler plugin systems.

##### Output prediction question

```cpp
// In one file:
#include <iostream>
int f(int)    { return 1; }
int f(double) { return 2; }
extern "C" int g(int) { return 3; }   // C linkage
int main() {
    std::cout << f(1) << f(1.0) << g(1) << '\n';
}
```

**Expected output:**
```
123
```

**Reasoning.** `f(1)` selects `f(int)` → 1; `f(1.0)` selects `f(double)` → 2 (overload resolution picks the exact match). `g(1)` calls the `extern "C"` function → 3. The program runs fine because all definitions exist in this single TU. **The teaching point:** the two `f`s coexist *only because mangling gives them distinct symbols* (`_Z1fi` and `_Z1fd`); `g` has the bare symbol `g`. **Trap:** you cannot have *two* `extern "C"` overloads — `extern "C" int g(int)` and `extern "C" int g(double)` would both want the symbol `g` and fail to compile, because C linkage forbids overloading. A favorite follow-up: *"why can't you overload an `extern "C"` function?"* — because without mangling, both need the identical symbol name.

---

# 10. Build Systems

## Concept overview

### Why build systems exist

Once a project has more than a handful of files, driving `g++` by hand is untenable:
- You must recompile **only** the files that changed (and everything that depends on them) — recompiling everything wastes minutes to hours.
- You must get **link order, include paths, library flags, and standard version** right, consistently, on every machine and CI runner.
- You must produce **debug and release** builds, run on Linux/Windows/macOS, and find third-party libraries.

A **build system** automates this: you *declare* what to build and what depends on what; the tool figures out the minimal set of commands and runs them, ideally in parallel.

### The two layers (a distinction people constantly conflate)

```
   ┌──────────────────────────────────────────────────────────────┐
   │  META-BUILD / GENERATOR layer:  CMake, Meson, Premake          │
   │  - portable description of targets & dependencies              │
   │  - generates files for the layer below                         │
   └───────────────────────────┬──────────────────────────────────┘
                                │ generates
                                ▼
   ┌──────────────────────────────────────────────────────────────┐
   │  LOW-LEVEL BUILD EXECUTOR:  Make, Ninja, MSBuild, Xcode         │
   │  - actually runs the compiler/linker commands                  │
   │  - tracks file timestamps / dependency graph                   │
   └──────────────────────────────────────────────────────────────┘
```

- **Make** is the grandfather: a `Makefile` lists targets, their prerequisites, and the commands to build them; it rebuilds a target when a prerequisite is newer. Powerful but its syntax is arcane and it's not portable across platforms.
- **Ninja** is a *fast, minimal* low-level executor — not meant to be written by hand; it's generated by CMake/Meson. Optimized purely for speed of incremental builds.
- **CMake** is the de-facto industry standard **meta-build**: you write platform-independent `CMakeLists.txt`, and CMake *generates* Makefiles, Ninja files, Visual Studio solutions, or Xcode projects. "CMake is not a build system; it generates build systems."
- **Bazel** (Google), **Meson**, **build2**, **Premake**, **xmake** are alternatives, each with a philosophy (Bazel: hermetic, reproducible, massive-monorepo scale).

### The smallest useful CMake project

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.20)
project(MyApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)            # use C++20
set(CMAKE_CXX_STANDARD_REQUIRED ON)  # error (don't silently downgrade) if unavailable

add_executable(myapp
    src/main.cpp
    src/geometry.cpp
)
target_include_directories(myapp PRIVATE include)
```

Building it (the canonical "out-of-source" flow that keeps generated junk out of your source tree):

```bash
cmake -S . -B build -G Ninja        # CONFIGURE: generate build files into ./build
cmake --build build                 # BUILD: run the actual compiler/linker
./build/myapp                        # run
cmake --build build --target clean   # clean
```

> **Two-step model to internalize:** *configure* (CMake reads `CMakeLists.txt`, finds compilers/libraries, generates build files) then *build* (Ninja/Make runs the commands). Most "CMake confusion" comes from not realizing these are distinct phases — editing `CMakeLists.txt` requires re-running configure (CMake usually auto-detects this).

### Targets and the modern "usage requirements" model

Modern CMake is **target-centric**: everything is a target (executable or library), and you attach properties to targets. The killer feature is **transitive usage requirements** via `PUBLIC` / `PRIVATE` / `INTERFACE`:

```cmake
add_library(mathlib STATIC src/math.cpp)
target_include_directories(mathlib PUBLIC include)   # users of mathlib get include/ too
target_compile_features(mathlib PUBLIC cxx_std_20)   # users inherit the C++20 requirement

add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE mathlib)           # app gets mathlib's PUBLIC include dirs automatically
```

- **`PRIVATE`** — needed to *build this target*, not propagated to consumers.
- **`PUBLIC`** — needed to build this target *and* by anyone who links it.
- **`INTERFACE`** — not needed to build this target, but required by consumers (e.g., header-only libraries).

This "describe each library's requirements once; consumers inherit them automatically" model is why modern CMake scales — you stop manually threading include paths and flags through the whole project.

### Finding and consuming third-party libraries

```cmake
find_package(fmt REQUIRED)               # locate an installed library + its CMake config
target_link_libraries(app PRIVATE fmt::fmt)   # link it (and inherit its includes/flags)
```
Combined with a **package manager** (next), this is how real projects pull in dependencies without hand-coding `-I`/`-L`/`-l` flags.

### Package managers (the layer above the build system)

| Tool | Style | Notes |
|------|-------|-------|
| **vcpkg** (Microsoft) | source-based, integrates with CMake | `vcpkg install fmt`; very popular cross-platform |
| **Conan** | binary + source, decentralized | strong for enterprise, versioning, binary caching |
| System package manager (`apt`, `brew`) | OS-level | simple but version-uncontrolled, not portable |

C++ historically *lacked* a standard package manager (a long-standing community pain point versus Rust's Cargo or Python's pip). vcpkg and Conan emerged to fill the gap; both plug into CMake's `find_package`.

## Bad → Better → Best

**Bad** — a brittle shell script that recompiles everything every time:
```bash
#!/bin/sh
g++ -std=c++20 src/*.cpp -Iinclude -o app   # no incremental build, no library handling
```

**Better** — a hand-written Makefile with proper dependency tracking (works, but platform-specific and verbose):
```makefile
CXX := g++
CXXFLAGS := -std=c++20 -Iinclude -Wall -Wextra -O2
SRCS := $(wildcard src/*.cpp)
OBJS := $(SRCS:.cpp=.o)
app: $(OBJS)
	$(CXX) $(OBJS) -o $@
%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@   # rebuilds only changed .cpp files
clean:
	rm -f $(OBJS) app
```

**Best** — declarative CMake that's portable, finds dependencies, and generates fast Ninja builds:
```cmake
cmake_minimum_required(VERSION 3.20)
project(MyApp LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
find_package(fmt REQUIRED)
add_executable(myapp src/main.cpp src/geometry.cpp)
target_include_directories(myapp PRIVATE include)
target_link_libraries(myapp PRIVATE fmt::fmt)
target_compile_options(myapp PRIVATE -Wall -Wextra)
```
```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

## Real-world relevance

- **CMake is the lingua franca** of open-source C++: LLVM, KDE, OpenCV, and countless libraries ship `CMakeLists.txt`. Knowing CMake is effectively a job requirement for C++ roles.
- **Bazel** powers Google's monorepo and is adopted where *hermetic, reproducible, cached* builds at enormous scale matter.
- **Build performance is a competitive advantage**: Chromium's build infrastructure (GN + Ninja + distributed compilation) exists because their build is otherwise prohibitively slow; entire teams optimize it.
- **CI/CD** (GitHub Actions, GitLab CI) invokes your build system; a clean CMake setup is what makes "it builds on every platform automatically" possible.

## Interview relevance

Build-system depth is usually probed in *senior* and *infra* interviews more than new-grad ones, but everyone should know the conceptual shape.

#### Easy questions

- What problem does a build system solve that calling `g++` directly does not?
- Is CMake a build system? (Trick: it's a build-system *generator*.)

#### Medium questions

- Explain CMake's `PUBLIC` vs `PRIVATE` vs `INTERFACE` for `target_link_libraries`.
- What's the difference between the "configure" step and the "build" step?

#### Hard questions

- Your CMake project links `fmt` privately into library `core`, and an executable links `core`. The executable fails to compile because it can't find `fmt`'s headers, but `core` builds fine. Diagnose using the PUBLIC/PRIVATE model and fix it.

##### Output prediction question

Given this CMake fragment:
```cmake
add_library(util STATIC util.cpp)
target_include_directories(util PRIVATE third_party/json)   # note: PRIVATE
add_executable(app main.cpp)        # main.cpp does #include <json.hpp>
target_link_libraries(app PRIVATE util)
```

**Expected result:** `app` **fails to compile** with `fatal error: json.hpp: No such file or directory`.

**Reasoning.** `util` declared its `third_party/json` include directory as **`PRIVATE`**, meaning "I need this to build *myself*, but I do **not** propagate it to consumers." So when `app` links `util` and tries to `#include <json.hpp>`, it never inherits that include path → compiler can't find the header. **Fix:** change `PRIVATE` to `PUBLIC` (if `app` legitimately needs the header through `util`'s interface), or have `app` declare its own dependency on the json library. **Interview tip:** this is the single most common modern-CMake bug, and explaining it correctly demonstrates you understand *transitive usage requirements*, the heart of modern CMake.

---

# 11. Part 1 Cheat Sheet

### The pipeline in one glance

```
.cpp ──preprocess(-E)──► .ii ──compile(-S)──► .s ──assemble(-c)──► .o ──link──► executable
       (paste includes,        (parse, type-      (asm → machine     (resolve symbols,
        expand macros)          check, optimize)   code + symbols)     pull libraries)
```

### Which stage produced my error?

| Symptom | Stage | Real cause |
|---------|-------|-----------|
| `'x' was not declared in this scope` | Compiler | missing declaration / forgot `#include` / typo |
| `no matching function for call to 'f(...)'` | Compiler | overload resolution failed; wrong arg types |
| `redefinition of 'X'` | Compiler | defined twice in one TU (missing include guard) |
| `undefined reference to 'X'` | **Linker** | used but not defined; forgot to link `.o`/lib; mangling/`extern "C"` mismatch; wrong link order |
| `multiple definition of 'X'` | **Linker** | non-`inline` def in a header included by 2+ TUs; same `.o` linked twice |
| Silent crash / corruption | Runtime / UB | ODR violation across TUs; mismatched definitions |

### Key compiler flags

`-E` stop after preprocess · `-S` stop after compile (emit asm) · `-c` compile to `.o`, no link · `-std=c++20` set standard · `-O2` optimize · `-g` debug info · `-Wall -Wextra` warnings (always) · `-I dir` add include path · `-L dir` add library path · `-lfoo` link `libfoo`

### Standards memory hooks

`auto`/lambdas/move/`unique_ptr` = **C++11** · `make_unique` = **C++14** · `optional`/`string_view`/structured bindings/`if constexpr` = **C++17** · concepts/ranges/coroutines/modules/`<=>` = **C++20** · `expected`/`print`/deducing `this` = **C++23** · reflection/contracts/`std::execution` = **C++26**

### ODR in one breath

> Define non-`inline` functions/globals **exactly once** across the whole program. Classes, `inline` functions, and templates may be defined in many TUs **only if every definition is identical**. Compiler catches within-TU duplicates; linker catches cross-TU duplicates and missing definitions; mismatched definitions are silent UB.

### Linker survival kit

`nm -C file.o` list/demangle symbols (`U`=undefined, `T`=defined) · `c++filt _Z...` demangle a name · `ldd app` shared-lib dependencies · put **libraries after** the objects that need them · `extern "C"` to match C symbols · static (`.a`) copies code in, dynamic (`.so`) loads at runtime.

### CMake survival kit

`cmake -S . -B build -G Ninja` configure · `cmake --build build -j` build · target-centric: `target_link_libraries`, `target_include_directories`, with `PUBLIC` (me + consumers), `PRIVATE` (just me), `INTERFACE` (just consumers) · `find_package(X REQUIRED)` + `target_link_libraries(app PRIVATE X::X)` to consume libs.

### Frequently forgotten facts

- C++03 has the *same* `__cplusplus` value as C++98 (`199711L`).
- An include guard stops *within-TU* double inclusion; it does **nothing** across TUs.
- `inline` really means "ODR-exempt; may appear in multiple TUs," not "please inline."
- The compiler sees **one TU at a time** and never your other `.cpp` files.
- `undefined reference` is a **linker** message → think *missing definition/library/ABI*, not *syntax*.
- You can't overload an `extern "C"` function (no mangling → identical symbol).
- GCC and Clang share the Itanium ABI (objects interlink); MSVC does not.

---

# 12. Sources & Further Reading

### Primary / authoritative

- **Bjarne Stroustrup**, *The Design and Evolution of C++* (Addison-Wesley, 1994) — the definitive account of *why* the language is the way it is; source of the "zero-overhead" and "C with Classes" history.
- **Bjarne Stroustrup**, *The C++ Programming Language*, 4th ed. — the canonical reference by the language's creator.
- **ISO/IEC 14882** — the standard itself; near-final public drafts are freely available via the WG21 site: `https://www.open-std.org/jtc1/sc22/wg21/`.
- **isocpp.org** — "Standard C++" foundation site; `https://isocpp.org/std/the-standard` confirms the current standard (C++23 = ISO/IEC 14882:2024, published 2024-10-19).
- **C++ Core Guidelines** (Stroustrup & Sutter) — `https://isocpp.github.io/CppCoreGuidelines/` — best-practice rules referenced throughout this course.

### Reference & current status

- **cppreference.com** — `https://en.cppreference.com/` — the practical day-to-day reference; its compiler-support tables tell you what your toolchain actually implements.
- **Herb Sutter's trip reports** — `https://herbsutter.com/` — authoritative committee news; the March 2026 report confirming C++26 was completed/shipped on 28 March 2026 (Croydon, London) with Reflection, Contracts, and `std::execution` as headline features.
- **Compiler Explorer** — `https://godbolt.org/` — paste C++, see the assembly; indispensable for verifying "zero-overhead" claims yourself.

### Books for the engineering mindset (used across later parts)

- **Scott Meyers**, *Effective Modern C++* (covers C++11/14 idioms; still essential).
- **Scott Meyers**, *Effective C++* / *More Effective C++* (classic best practices).
- **Anthony Williams**, *C++ Concurrency in Action*, 2nd ed. (the concurrency bible — Part 10).
- **Nicolai Josuttis**, *The C++ Standard Library* and *C++ Move Semantics: The Complete Guide*.

### Build & tooling

- **CMake documentation** — `https://cmake.org/cmake/help/latest/` — especially "cmake-buildsystem" and target usage requirements.
- **"Professional CMake: A Practical Guide"** by Craig Scott — the practical CMake reference.
- **vcpkg** (`https://vcpkg.io/`) and **Conan** (`https://conan.io/`) — package managers that integrate with CMake.

### Talks (CppCon, freely on YouTube)

- Search CppCon for: *"Back to Basics: The Linker,"* *"Back to Basics: Compiling and Linking,"* and any year's *"C++ Standard Update"* keynote.
- **C++ Weekly** (Jason Turner) — short, focused videos; excellent for individual features.

---

> **End of Part 1.** Next up — **Part 2: The Object Model & Values** — variables, the type system, memory layout, stack vs heap, references vs pointers, `const` correctness, arrays, and strings, building directly on the translation-unit and linkage model you now hold. Tell me when you want it and whether you'd like the same depth (recommended) or a faster pace.
