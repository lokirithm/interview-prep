# Modern C++ — Complete Course Notes

# Part 12 — Engineering at Scale

> Continues from **Part 11 — Robustness & Tooling**. You can now write *correct* C++. This part is about writing *maintainable* C++ — the practices, patterns, and tooling that let a codebase grow to millions of lines and dozens of engineers without collapsing. It synthesizes the whole course: RAII and the Rule of Zero (Part 4) become design discipline; Part 6's "prefer composition over inheritance" becomes the SOLID principles; Part 1's headers and linking become PImpl and C++20 modules; Part 11's sanitizers become a CI gate. We cover **design patterns reimagined for modern C++** (and which ones modern features made obsolete), **SOLID**, a **CMake deep dive**, **package managers**, **unit testing**, **logging**, **large-codebase organization** (PImpl, modules, header hygiene), and the **production practices and code-review discipline** that tie it all together. This is the part that bridges "I can solve LeetCode" to "I can be trusted with a production codebase" — exactly the gap this course set out to close.

---

## How to read this part

Two questions organize professional C++ engineering: *"How do I structure code so it's correct, flexible, and changeable?"* (patterns, SOLID, organization) and *"How do I build, test, and ship it reliably?"* (CMake, package managers, testing, logging, CI). The throughline is **managing change and complexity**: a design that's easy to extend without breaking, a build that recompiles only what changed, tests that catch regressions, and conventions that let many people work on one codebase.

A recurring theme: **modern C++ changed the answers.** Many classic patterns (Gang of Four, 1994) were workarounds for the limitations of 1990s C++/Java OOP; templates, lambdas, `std::function`, `variant`, and smart pointers make several of them trivial or unnecessary. Likewise, modern CMake, package managers, and modules address pain points (build complexity, dependency hell, slow compiles) that plagued earlier C++. So this part is as much about *what to stop doing* as what to do.

We proceed: **§117–118** (design — patterns, SOLID), **§119–120** (build & dependencies — CMake, package managers), **§121–122** (quality — testing, logging), **§123** (organization — PImpl, modules, layering), **§124** (the synthesis — production practices & code review).

> **Prerequisites we lean on heavily:** Part 1 §5–10 (headers, TUs, linking, ABI, build systems — the foundation of organization and CMake), Part 4 §39–40 (Rule of Zero, RAII — the master patterns), Part 5 (smart pointers — Factory returns, PImpl), Part 6 §58–64 (polymorphism, interfaces, composition-over-inheritance, LSP — the basis of patterns and SOLID), Part 7 (templates/concepts/lambdas — modern pattern implementations), Part 11 §113 (sanitizers — the CI gate).

## Table of contents (Part 12)

117. [Design Patterns in Modern C++](#117-design-patterns-in-modern-c)
118. [SOLID Principles](#118-solid-principles)
119. [CMake Deep Dive](#119-cmake-deep-dive)
120. [Package Managers & Dependency Management](#120-package-managers--dependency-management)
121. [Unit Testing](#121-unit-testing)
122. [Logging](#122-logging)
123. [Large Codebase Organization](#123-large-codebase-organization)
124. [Production Practices & Code Review](#124-production-practices--code-review)
125. [Part 12 Cheat Sheet](#125-part-12-cheat-sheet)
126. [Sources & Further Reading](#126-sources--further-reading)

---

# 117. Design Patterns in Modern C++

## Concept overview

### Patterns, reconsidered

**Design patterns** (codified by the "Gang of Four" — Gamma, Helm, Johnson, Vlissides — in *Design Patterns*, 1994) are reusable solutions to recurring design problems. But that book targeted *1990s* C++/Smalltalk-style OOP, and modern C++ (templates, lambdas, `std::function`, `std::variant`, smart pointers, move semantics) **changed the answers**. Some patterns became one-liners; others remain essential but are implemented differently. The senior skill isn't memorizing 23 patterns — it's knowing *which problems each solves* and *which modern feature makes which pattern unnecessary*.

### Patterns modern C++ makes trivial or obsolete

| Classic pattern | Modern C++ replacement |
|-----------------|------------------------|
| **Strategy** (pluggable algorithm via a class hierarchy) | a `std::function`, a template parameter, or a lambda — no hierarchy |
| **Command** (encapsulate a request as an object) | a lambda / `std::function` |
| **Iterator** (traverse a collection) | STL iterators / ranges (Part 9) |
| **Observer** (notify dependents) | still useful, but callbacks are lambdas + `weak_ptr` |

```cpp
// Classic Strategy: a hierarchy of strategy classes (verbose, 1990s style)
struct SortStrategy { virtual void sort(std::vector<int>&) = 0; virtual ~SortStrategy() = default; };
struct QuickSort : SortStrategy { /* ... */ };
// ... a class hierarchy + a context holding a SortStrategy* ...

// Modern Strategy: just pass a callable (a lambda, std::function, or template param). Done.
void process(std::vector<int>& v, std::function<void(std::vector<int>&)> strategy) {
    strategy(v);
}
process(data, [](auto& v){ std::sort(v.begin(), v.end()); });   // no hierarchy, no boilerplate
```

> **The lesson:** when a pattern exists to make *behavior* pluggable (Strategy, Command), modern C++ gives you that for free with **callables** (lambdas/`std::function`/templates). Reaching for a class hierarchy where a lambda suffices is a 1990s reflex.

### Patterns that remain essential

**RAII (Part 4 §40)** — arguably C++'s *signature* pattern and its greatest contribution. "Tie a resource to an object's lifetime." Everything else (smart pointers, locks, the Rule of Zero) is RAII. If you internalize one pattern, it's this.

**Factory** — create objects (especially polymorphic ones) without the caller naming the concrete type. In modern C++, a factory returns a `std::unique_ptr<Base>` (Part 5/6 — owns a derived through a base, no slicing):

```cpp
std::unique_ptr<Shape> makeShape(std::string_view kind) {   // factory function
    if (kind == "circle")  return std::make_unique<Circle>();
    if (kind == "square")  return std::make_unique<Square>();
    return nullptr;
}
auto s = makeShape("circle");   // caller gets a Shape, doesn't know/care it's a Circle
```

**Observer** — objects (observers) subscribe to be notified of a subject's events. The modern twist (Part 5 §51): hold observers as `std::weak_ptr` so a destroyed observer doesn't dangle, and `lock()` before notifying:

```cpp
class Subject {
    std::vector<std::weak_ptr<Observer>> observers_;
public:
    void notify() {
        for (auto& w : observers_)
            if (auto obs = w.lock()) obs->onEvent();   // skip expired observers automatically
    }
};
```

**PImpl (Pointer to Implementation)** — hide a class's implementation behind a pointer to keep it out of the header (compile firewall + ABI stability). Covered fully in §123 (it ties Part 1 §6 headers + Part 5 `unique_ptr`).

**CRTP (Curiously Recurring Template Pattern)** — a base class templated on its *derived* class, giving **static polymorphism** (compile-time, zero vtable cost — Part 6 §58, Part 7) and reusable mixin behavior:

```cpp
template <typename Derived>
struct Comparable {
    bool operator!=(const Derived& o) const {                       // define != in terms of ==
        return !static_cast<const Derived&>(*this).operator==(o);   // calls Derived's ==, no virtual
    }
};
struct Point : Comparable<Point> {       // CRTP: Point derives from Comparable<Point>
    int x, y;
    bool operator==(const Point& o) const { return x == o.x && y == o.y; }
};
// Point now has != for free, with NO virtual dispatch — resolved at compile time.
```

CRTP injects behavior via the base while the derived type is known statically — no vtable, fully inlinable. Used for mixins, static interfaces, and (historically) before C++20's `<=>` (Part 4 §42) and ranges.

**Type erasure** — the *modern* alternative to inheritance for "I want different types treated uniformly, but with value semantics, not pointers." `std::function` is type erasure (it holds any callable behind one type, Part 7 §73); `std::any` is too (Part 9 §92). You can build custom type erasure to get "duck typing with value semantics" — an object behaves polymorphically without the caller dealing in `unique_ptr<Base>`:

```cpp
// std::function IS type erasure: holds ANY callable matching int(int) behind one value type:
std::vector<std::function<int(int)>> ops = {
    [](int x){ return x + 1; },
    [](int x){ return x * 2; },        // different lambda TYPES, stored uniformly via type erasure
};
```

Type erasure (the technique behind `std::function`, `std::any`, and libraries like `std::move_only_function`, `dyno`) is increasingly preferred over inheritance hierarchies because it gives polymorphism *with value semantics* — no manual heap allocation, no slicing risk, regular copy/move.

**Visitor** — process a heterogeneous set of types. The modern, type-safe form is `std::variant` + `std::visit` (Part 9 §92) — *vastly* cleaner than the classic double-dispatch visitor:

```cpp
using Shape = std::variant<Circle, Square, Triangle>;
double area(const Shape& s) {
    return std::visit([](const auto& shape){ return shape.area(); }, s);   // type-safe visitation
}
```

**Singleton** — exactly one instance, globally accessible. The C++ idiom is the **Meyers singleton** (function-local static, thread-safe since C++11, Part 4 §41):

```cpp
class Config {
public:
    static Config& instance() { static Config c; return c; }   // constructed once, thread-safe
private:
    Config() = default;
};
```

> **But singletons are widely considered an anti-pattern** — they're global mutable state in disguise, which makes testing hard (you can't substitute a mock — DIP, §118), hides dependencies, and creates initialization/destruction-order hazards (Part 4 §41). Prefer **dependency injection** (pass dependencies in) over reaching for a singleton. When you genuinely need one (a logger, a hardware resource), the Meyers form is correct — but reach for it last, not first.

**Dependency Injection (DI)** — don't have a class *create* its dependencies; *pass them in* (via constructor/parameter, ideally as an interface — DIP §118). This is the key to testability (you can inject a mock, §121) and the antidote to singletons:

```cpp
// Bad: hidden dependency, untestable (creates its own logger/db)
class Service { Logger log_; Database db_; /* hard-wired */ };
// Good: dependencies injected → can pass mocks in tests, swap implementations
class Service {
    ILogger& log_; IDatabase& db_;
public:
    Service(ILogger& log, IDatabase& db) : log_(log), db_(db) {}   // injected
};
```

## Real-world relevance

- **RAII** is everywhere (it *is* modern C++). **Factory + `unique_ptr<Base>`** is the standard way to create polymorphic objects (plugin systems, parsers, UI).
- **CRTP** powers high-performance static-polymorphism libraries (Eigen's expression templates, many embedded frameworks) where vtable cost is unacceptable.
- **Type erasure** (`std::function`, and custom forms) is increasingly the modern idiom over inheritance — value-semantic polymorphism in libraries like LLVM and many modern C++ codebases.
- **`variant` + `visit`** is the modern Visitor in AST processing, state machines, and message handling.
- **Dependency injection** is foundational to testable architecture across the industry; singletons are flagged in code review as global-state smells.

## Interview relevance

#### Easy

- Which classic patterns does modern C++ make trivial, and how? (Strategy/Command → lambdas.)
- What is the Factory pattern, and what does a modern factory return?

#### Medium

- What is CRTP, and how does it give polymorphism without a vtable?
- Why are singletons often considered an anti-pattern, and what's the alternative?

#### Hard

- Explain how modern C++ features reshape design patterns: callables replacing Strategy/Command, `variant`+`visit` replacing Visitor, type erasure (`std::function`) replacing some inheritance hierarchies, and CRTP for static polymorphism. Then explain dependency injection vs singletons in terms of testability and the Dependency Inversion Principle.

---

# 118. SOLID Principles

## Concept overview

The **SOLID** principles (Robert C. Martin) are five guidelines for designing maintainable, flexible object-oriented systems. They're language-agnostic but map cleanly onto C++ (interfaces → pure abstract classes or concepts; abstraction → polymorphism or templates). Several connect directly to Part 6.

### S — Single Responsibility Principle (SRP)

> A class should have **one reason to change** — one responsibility.

A class that parses *and* validates *and* logs *and* persists has four reasons to change; a bug in any concern risks the others. Split responsibilities into focused classes. The test: "can you describe what this class does without using 'and'?"

```cpp
// Bad: God class — parsing, validation, persistence all tangled (4 reasons to change)
class UserManager { void parse(); void validate(); void save(); void sendEmail(); };
// Good: each class one responsibility
class UserParser   { /* parse */ };
class UserValidator{ /* validate */ };
class UserRepository{ /* persist */ };
```

### O — Open/Closed Principle (OCP)

> Software entities should be **open for extension, closed for modification.**

You should be able to add new behavior *without editing existing, tested code* — by adding new types/functions, not by editing a growing `switch`. This is exactly the runtime-polymorphism payoff from Part 6 §58 (add a `Shape` subclass, the area-summing loop is untouched) or static polymorphism via templates:

```cpp
// Violates OCP: adding a shape means editing this function (and every such switch)
double area(const Shape& s) {
    switch (s.type) { case CIRCLE: ...; case SQUARE: ...; }   // edit to add a type
}
// Satisfies OCP: add a new Shape subclass; this code never changes (Part 6 §58)
double area(const Shape& s) { return s.area(); }   // virtual dispatch; new shapes just work
```

### L — Liskov Substitution Principle (LSP) (Part 6 §64 recap)

> Subtypes must be **substitutable** for their base types — a `Derived` must honor everything callers expect of the `Base`, *behaviorally*, not just syntactically.

This is the §64 `Square`/`Rectangle` lesson: a `Square` *is-a* `Rectangle` linguistically but *violates* LSP behaviorally (setting width independently of height breaks for a square), so inheritance is wrong there. **Public inheritance is a promise of substitutability**; if a subclass can't keep it (throws on operations the base supports, weakens guarantees, strengthens preconditions), the hierarchy is broken. LSP is *the* discipline that makes OCP's polymorphism actually safe.

### I — Interface Segregation Principle (ISP)

> Clients shouldn't be forced to depend on methods they don't use — prefer **many small, focused interfaces** over one fat one.

A "fat" interface (a `IMachine` with `print()`, `scan()`, `fax()`, `staple()`) forces a simple printer to implement (or stub) methods it doesn't support. Split it (Part 6 §61 — small pure-virtual interfaces):

```cpp
// Bad: fat interface — a simple printer must stub scan/fax it can't do
struct IMultiFunction { virtual void print()=0; virtual void scan()=0; virtual void fax()=0; };
// Good: segregated interfaces — implement only what you support
struct IPrinter { virtual void print() = 0; virtual ~IPrinter() = default; };
struct IScanner { virtual void scan()  = 0; virtual ~IScanner() = default; };
class AllInOne : public IPrinter, public IScanner { /* implements both */ };   // MI of interfaces (Part 6 §63)
```

### D — Dependency Inversion Principle (DIP)

> High-level modules shouldn't depend on low-level modules; **both should depend on abstractions.** Depend on interfaces, not concretions.

A business-logic class shouldn't hard-wire `MySqlDatabase`; it should depend on an `IDatabase` *interface*, with the concrete database *injected* (DI, §117). This **inverts** the usual dependency direction (high-level → low-level becomes high-level → abstraction ← low-level), enabling substitution, testing (inject a mock, §121), and swapping implementations:

```cpp
struct IDatabase { virtual void save(const Record&) = 0; virtual ~IDatabase() = default; };
class OrderService {                       // HIGH-level: depends on the ABSTRACTION, not MySQL
    IDatabase& db_;
public:
    explicit OrderService(IDatabase& db) : db_(db) {}   // injected (DI)
    void placeOrder(const Order& o) { db_.save(toRecord(o)); }
};
// In production: inject MySqlDatabase. In tests: inject a MockDatabase. Same OrderService.
```

> **DIP is the principle that makes code testable.** By depending on interfaces and injecting implementations, you can substitute a mock in tests (§121) — which is impossible if `OrderService` hard-codes `MySqlDatabase` (or fetches a singleton). It's why §117 prefers DI over singletons.

### How SOLID connects to modern C++

SOLID is OOP-flavored (interfaces, polymorphism), but modern C++ offers *two* ways to satisfy it: **runtime** (pure abstract classes + virtual dispatch — Part 6) and **compile-time** (templates + concepts — Part 7). DIP via templates: a class templated on a `Database` *concept* (Part 7 §70) "depends on an abstraction" with zero runtime cost — the static-polymorphism dual of the interface approach. Choose based on whether you need runtime substitutability (interfaces) or zero overhead (templates).

## Real-world relevance

- **SOLID is the vocabulary of architecture reviews** across the industry — these terms are how engineers discuss design quality.
- **DIP + DI** is the foundation of testable, modular systems everywhere — and the reason hexagonal/clean architectures work.
- **OCP via polymorphism** is how extensible frameworks (plugin systems, rendering backends, parsers) add features without destabilizing the core.
- **LSP violations** (Part 6 §64) are a real, subtle source of bugs in inheritance hierarchies.

## Interview relevance

#### Easy

- What does each letter of SOLID stand for?
- What is the Single Responsibility Principle?

#### Medium

- How does the Open/Closed Principle relate to polymorphism? Give a `switch`-vs-virtual example.
- What is the Dependency Inversion Principle, and why does it enable testing?

#### Hard

- Walk through all five SOLID principles with C++ examples, connecting LSP to the Square/Rectangle problem (Part 6 §64), DIP to dependency injection and testability, and explaining how each can be satisfied via *either* runtime polymorphism (interfaces) *or* compile-time polymorphism (templates/concepts).

---

# 119. CMake Deep Dive

## Concept overview

> Builds on Part 1 §10 (the build-system fundamentals, the two-layer meta-build/executor model, and the target-centric `PUBLIC`/`PRIVATE`/`INTERFACE` usage-requirements model). Here we go deeper into the features you need for real projects.

### Recap: the target-centric model (Part 1 §10)

Modern CMake is **target-based**: everything is a target (executable or library) carrying *usage requirements* that propagate to consumers via `PUBLIC` (me + consumers), `PRIVATE` (just me), `INTERFACE` (just consumers). You attach properties with `target_*` commands — *never* the old global `include_directories`/`link_libraries`, which pollute everything.

```cmake
add_library(core src/core.cpp)
target_include_directories(core PUBLIC include)      # consumers inherit include/
target_compile_features(core PUBLIC cxx_std_20)      # consumers inherit the C++20 requirement
target_link_libraries(core PUBLIC fmt::fmt)          # consumers inherit fmt too
```

### Library target kinds

```cmake
add_library(mylib STATIC src.cpp)     # static (.a/.lib) — code copied into consumers (Part 1 §8)
add_library(mylib SHARED src.cpp)     # shared (.so/.dll) — loaded at runtime (Part 1 §8)
add_library(mylib INTERFACE)          # HEADER-ONLY: no compiled code, only usage requirements
target_include_directories(mylib INTERFACE include)   # header-only libs use INTERFACE
add_library(MyProj::mylib ALIAS mylib)# ALIAS: a namespaced name (mimics find_package's My::lib)
```

An **`INTERFACE` library** is how you package a header-only library (Part 7 — templates are header-only) — it has no sources, just propagated include dirs and flags. **ALIAS targets** (`MyProj::mylib`) give the namespaced `Namespace::target` form so your in-tree usage matches how external consumers `find_package` you.

### `find_package` — Module vs Config mode

`find_package(X)` locates an installed dependency. Two mechanisms:
- **Module mode**: CMake (or your project) provides a `FindX.cmake` script that hunts for the library. Older; needed for libraries that don't ship CMake config.
- **Config mode** (preferred): the library installed its *own* `XConfig.cmake` (via `install(EXPORT ...)`, below), which defines proper imported targets (`X::X`) with all usage requirements baked in. This is the modern, robust way — you `target_link_libraries(app PRIVATE X::X)` and inherit everything.

```cmake
find_package(fmt REQUIRED)                  # finds fmt's config, provides fmt::fmt target
target_link_libraries(app PRIVATE fmt::fmt) # link + inherit fmt's includes/flags automatically
```

### `FetchContent` — dependencies without an external tool

`FetchContent` (CMake built-in) downloads and builds a dependency *from source* at configure time — no separate package manager needed. Great for header-only or small dependencies, and for reproducible source-based builds:

```cmake
include(FetchContent)
FetchContent_Declare(googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.14.0)                        # pin a version for reproducibility
FetchContent_MakeAvailable(googletest)      # downloads + adds it as a subproject
target_link_libraries(tests PRIVATE GTest::gtest_main)
```

### `install` / `export` — making your library findable

To let *others* `find_package` your library, you `install` its targets and *export* a config (this is what produces the `XConfig.cmake` for Config mode):

```cmake
install(TARGETS mylib EXPORT mylibTargets
        ARCHIVE DESTINATION lib LIBRARY DESTINATION lib RUNTIME DESTINATION bin)
install(EXPORT mylibTargets NAMESPACE MyProj:: DESTINATION lib/cmake/MyProj)
install(DIRECTORY include/ DESTINATION include)
# now consumers can: find_package(MyProj) → target_link_libraries(app PRIVATE MyProj::mylib)
```

This is the "make my library a good citizen" step — without it, others can't cleanly depend on you.

### `CMakePresets.json` — standardizing build configurations

`CMakePresets.json` (CMake 3.19+) lets you define named configure/build/test presets in a file checked into the repo — so everyone builds the same way without memorizing long command lines:

```json
{
  "version": 3,
  "configurePresets": [{
    "name": "release", "generator": "Ninja", "binaryDir": "build/release",
    "cacheVariables": { "CMAKE_BUILD_TYPE": "Release", "CMAKE_CXX_STANDARD": "20" }
  }, {
    "name": "asan", "generator": "Ninja", "binaryDir": "build/asan",
    "cacheVariables": { "CMAKE_CXX_FLAGS": "-fsanitize=address,undefined -g" }
  }]
}
```
```bash
cmake --preset release && cmake --build --preset release   # everyone uses the same config
cmake --preset asan && cmake --build --preset asan && ctest --preset asan   # sanitizer build (Part 11)
```

### Generator expressions (briefly)

`$<...>` **generator expressions** are evaluated at *generate* time, enabling per-configuration/per-platform logic that can't be a plain `if`:

```cmake
target_compile_options(app PRIVATE $<$<CONFIG:Debug>:-Og>)   # -Og only in Debug builds
target_link_libraries(app PRIVATE $<$<PLATFORM_ID:Linux>:pthread>)   # pthread only on Linux
```

### The modern CMake principles (synthesis)

1. **Everything is a target** with usage requirements; use `target_*`, never global commands.
2. **`PUBLIC`/`PRIVATE`/`INTERFACE`** express what propagates to consumers (Part 1 §10).
3. **Namespaced imported targets** (`Lib::Lib`) — `find_package` Config mode or ALIAS targets.
4. **Out-of-source builds** (`cmake -S . -B build`), **presets** for reproducible configs.
5. **Pin dependency versions** for reproducibility (FetchContent `GIT_TAG`, package-manager lock files §120).

## Bad → Better → Best

**Bad** — global commands, hard-coded paths, no namespacing:
```cmake
include_directories(/usr/local/include)        # global — pollutes everything
link_libraries(fmt)                            # global, unscoped, fragile link order (Part 1 §8)
add_executable(app main.cpp)
```

**Better** — target-based with usage requirements (Part 1 §10):
```cmake
find_package(fmt REQUIRED)
add_executable(app main.cpp)
target_link_libraries(app PRIVATE fmt::fmt)    # scoped, namespaced, correct propagation
target_include_directories(app PRIVATE include)
```

**Best** — full modern setup: targets, presets, FetchContent for deps, install/export:
```cmake
cmake_minimum_required(VERSION 3.21)
project(MyApp LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
find_package(fmt REQUIRED)
add_library(core src/core.cpp)
target_include_directories(core PUBLIC include)
target_link_libraries(core PUBLIC fmt::fmt)
add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE core)
# + CMakePresets.json for reproducible release/asan/debug builds, + install/export rules
```

## Real-world relevance

- **CMake is the de-facto standard** (Part 1 §10) — LLVM, KDE, OpenCV, and most open-source C++ ship `CMakeLists.txt`. Fluency is effectively a job requirement.
- **`find_package` Config mode + `install(EXPORT)`** is how the entire CMake dependency ecosystem interoperates.
- **`FetchContent`** is increasingly popular for self-contained, reproducible builds (especially test frameworks).
- **`CMakePresets.json`** standardizes builds across a team and CI — including dedicated sanitizer presets (Part 11 §113).

## Interview relevance

#### Easy

- What's the difference between an `INTERFACE` library and a `STATIC` one?
- What does `find_package(X REQUIRED)` do?

#### Medium

- What's the difference between `find_package` Module mode and Config mode?
- What is `FetchContent`, and when would you use it over `find_package`?

#### Hard

- Explain the modern CMake principles (target-centric, usage requirements, namespaced imported targets, install/export for consumability) and how `find_package` Config mode + `install(EXPORT)` + ALIAS targets create a coherent dependency ecosystem. Then explain how you'd set up reproducible release and sanitizer builds with presets.

---

# 120. Package Managers & Dependency Management

## Concept overview

### The historical gap (Part 1 §10 recap)

C++ long lacked a *standard* package manager — unlike Rust's Cargo, Python's pip, or Node's npm. For decades, "adding a dependency" meant manually downloading, building, and wiring up libraries — a notorious pain point ("dependency hell"). Two tools emerged to fill the gap (plus CMake's built-in `FetchContent`).

### The options

**vcpkg** (Microsoft, source-based, CMake-integrated):
```bash
vcpkg install fmt spdlog            # classic mode: install globally
# OR manifest mode (preferred): declare deps in vcpkg.json, committed to the repo
```
```json
// vcpkg.json — declarative, reproducible, per-project
{ "dependencies": ["fmt", "spdlog", "gtest"] }
```
You point CMake at vcpkg's toolchain file (`-DCMAKE_TOOLCHAIN_FILE=.../vcpkg.cmake`), and `find_package` just works. **Manifest mode** (a `vcpkg.json` per project, version-pinned) is the modern, reproducible approach.

**Conan** (decentralized, binary + source, profiles):
```python
# conanfile.txt or conanfile.py
[requires]
fmt/10.1.1
spdlog/1.12.0
```
Conan distributes *prebuilt binaries* (with source fallback), uses **profiles** to describe the build environment (compiler, arch, build type), and supports private registries — strong for enterprise where building everything from source is too slow and binary caching matters.

**FetchContent** (CMake built-in, §119) — fetch and build from source, no external tool. Best for a few small/header-only deps and fully self-contained builds.

**System package managers** (`apt`, `brew`, `yum`) — simplest, but **unversioned and unreproducible**: you get whatever version the OS ships, builds differ across machines, and you can't pin. Fine for quick local experiments, unsuitable for portable/reproducible projects.

| | vcpkg | Conan | FetchContent | System (apt/brew) |
|---|-------|-------|--------------|-------------------|
| Source/binary | source (binary caching) | **binary** + source | source | system binaries |
| CMake integration | toolchain file + `find_package` | generator + `find_package` | native | `find_package` |
| Reproducible/pinned | yes (manifest + versions) | yes (lockfiles, profiles) | yes (`GIT_TAG`) | **no** |
| Best for | cross-platform, many deps | enterprise, binary reuse | few small deps | quick local use |

### Dependency-management strategy

> **The core concern is reproducibility:** *the same source must build the same way on every machine and in CI, today and in a year.* That means **pinning exact versions** (manifest files, lock files, `GIT_TAG`), not "latest." Unpinned dependencies cause "works on my machine," CI flakiness, and supply-chain surprises (a dependency's new release breaking your build).

Practical guidance:
- **A few small/header-only deps** → `FetchContent` (no external tooling, self-contained).
- **Many deps / cross-platform / a team** → vcpkg (manifest mode) or Conan, with versions pinned and the manifest/lockfile committed.
- **Always pin versions** and commit the manifest/lock; treat dependency updates as deliberate, reviewed changes.
- **Audit dependencies** — each one is attack surface (supply-chain) and maintenance burden; "do we really need this?" is a valid question.

## Real-world relevance

- **vcpkg and Conan** are the two dominant C++ package managers; most modern projects use one (or FetchContent for small needs).
- **Reproducible builds** are a hard requirement in regulated industries (finance, automotive, aerospace) and for security (supply-chain integrity, SBOMs).
- **Dependency pinning + lock files** prevent the "a transitive dependency updated and broke prod" class of incident that has hit major ecosystems.
- **The lack of a standard manager** remains a recognized C++ weakness vs Rust/Go; vcpkg/Conan are the community's answer.

## Interview relevance

#### Easy

- Why did C++ need third-party package managers? Name two.
- What's wrong with using `apt`/`brew` for project dependencies?

#### Medium

- Compare vcpkg and Conan (source vs binary, integration).
- Why is pinning dependency versions important?

#### Hard

- Explain the C++ dependency-management landscape (vcpkg, Conan, FetchContent, system) and how each integrates with CMake. Then explain why reproducibility (version pinning, lock files, committed manifests) matters, and the trade-offs in choosing a strategy for a small project vs a large cross-platform team.

---

# 121. Unit Testing

## Concept overview

### Why and what

**Unit tests** verify small pieces of code (a function, a class) in isolation, automatically. They catch regressions (a change that breaks existing behavior), document intent (a test shows how code is meant to be used), and enable fearless refactoring (Part 11 §111 — change with confidence the tests will catch breakage). For C++, where bugs can be subtle UB (Part 11 §110), an automated test suite — *run under sanitizers* (Part 11 §113) — is a primary quality gate.

### The frameworks

- **GoogleTest (gtest)** + **GoogleMock (gmock)** — the most widely used; rich assertions, fixtures, mocking, parameterized/typed tests.
- **Catch2** — header-only (easy to adopt), expressive `REQUIRE`/`CHECK` macros, BDD-style sections.
- **doctest** — like Catch2 but extremely fast to compile (tests can live in the same file as code).
- **Boost.Test** — comprehensive, part of Boost.

### Test anatomy (GoogleTest)

The standard structure is **Arrange-Act-Assert**:

```cpp
#include <gtest/gtest.h>

TEST(StackTest, PushIncreasesSize) {        // TEST(SuiteName, TestName)
    Stack<int> s;                            // ARRANGE: set up
    s.push(42);                              // ACT: perform the operation
    EXPECT_EQ(s.size(), 1);                  // ASSERT: verify (EXPECT_* continues on failure)
    EXPECT_EQ(s.top(), 42);
}

TEST(StackTest, PopOnEmptyThrows) {
    Stack<int> s;
    EXPECT_THROW(s.pop(), std::out_of_range); // assert it throws the right exception
}
```

`EXPECT_*` reports a failure but continues the test; `ASSERT_*` aborts the test on failure (use when later assertions would crash). Assertions: `EXPECT_EQ/NE/LT/...`, `EXPECT_TRUE/FALSE`, `EXPECT_THROW/NO_THROW`, `EXPECT_NEAR` (floats — Part 2 §14, never `==`), `EXPECT_THAT` (matchers).

### Fixtures — shared setup

A **fixture** (`TEST_F`) shares setup/teardown across tests via a class:

```cpp
class DatabaseTest : public ::testing::Test {
protected:
    void SetUp() override { db_.connect(); }     // runs before each test
    void TearDown() override { db_.disconnect(); } // runs after each test (RAII-like, Part 4)
    Database db_;
};
TEST_F(DatabaseTest, InsertThenQuery) {          // gets a fresh db_ per test
    db_.insert({1, "x"});
    EXPECT_EQ(db_.query(1), "x");
}
```

### Mocking — testing in isolation (the DIP payoff §118)

To test a class *in isolation* from its dependencies (a real database, network), you inject **mock objects** (gmock) — fake implementations of an interface whose behavior you script and whose calls you verify. This requires the code to be written against *interfaces* and use *dependency injection* (§118 DIP) — testability is *why* DIP matters:

```cpp
class MockDatabase : public IDatabase {        // mock implements the interface (DIP §118)
public:
    MOCK_METHOD(void, save, (const Record&), (override));   // gmock generates a fake save()
};
TEST(OrderServiceTest, PlaceOrderSaves) {
    MockDatabase mockDb;
    EXPECT_CALL(mockDb, save(testing::_)).Times(1);   // EXPECT: save() called exactly once
    OrderService service(mockDb);                      // inject the mock (DI §117/§118)
    service.placeOrder(someOrder);                     // verifies save was called, with no real DB
}
```

Mocks let you test logic without slow/flaky/external dependencies — *if* your design injects abstractions (§118). Untestable code is usually code with hard-wired dependencies (singletons, `new`ing concretions internally).

### TDD and CMake/CTest integration

**Test-Driven Development (TDD)** — write a failing test first (red), make it pass (green), then refactor (red-green-refactor). It drives testable design and ensures every behavior is covered. Even without strict TDD, writing tests alongside code is standard.

Integrate with **CTest** (CMake's test runner, Part 1 §10) so tests run in the build:

```cmake
enable_testing()
add_executable(tests test_stack.cpp test_order.cpp)
target_link_libraries(tests PRIVATE core GTest::gtest_main GTest::gmock)
include(GoogleTest)
gtest_discover_tests(tests)        # registers each TEST with CTest automatically
```
```bash
ctest --output-on-failure          # run all tests
ctest --preset asan                # run them under sanitizers (Part 11 §113) — catch UB in tests!
```

> **Run your tests under sanitizers in CI** (Part 11 §113) — this is where unit testing and dynamic analysis combine into the most effective C++ quality gate: tests exercise the code paths, sanitizers catch the UB/memory/race bugs those paths trigger. Also enable **coverage** (`gcov`/`llvm-cov`) to find untested code, and consider **fuzzing** (Part 11) for parsers/protocol code.

## Real-world relevance

- **GoogleTest** is ubiquitous (it's Google's, used across the industry and in much open source); Catch2/doctest popular for their easy adoption.
- **The test-suite-under-sanitizers-in-CI** combination is the standard quality gate at serious C++ shops.
- **Mocking + DIP** is foundational to testable architecture — untestable legacy code is usually code that didn't inject dependencies.
- **TDD and high coverage** are common requirements in regulated/safety-critical software (automotive ISO 26262, avionics DO-178C).

## Interview relevance

#### Easy

- Why write unit tests? What's the Arrange-Act-Assert structure?
- What's the difference between `EXPECT_*` and `ASSERT_*` in GoogleTest?

#### Medium

- What is a test fixture, and what problem does it solve?
- How does mocking relate to dependency injection and the DIP? Why is hard-wired-dependency code hard to test?

#### Hard

- Explain how unit testing, mocking (via interfaces + DI), and sanitizers combine into a C++ quality gate. Walk through testing a class with an external dependency using a mock, why this requires DIP-style design (§118), and how CTest + sanitizer presets (Part 11) run the suite in CI.

---

# 122. Logging

## Concept overview

### Why a logging library (not `std::cout`)

In production, you need to record what a program is doing — for debugging, monitoring, and forensics. `std::cout` is inadequate: no severity levels, no timestamps/context, not thread-safe by default (interleaved output under concurrency, Part 10), no control over destinations, and slow if used carelessly in hot paths. A **logging library** provides levels, formatting, thread-safety, multiple sinks, and performance.

### The libraries

- **spdlog** — the most popular modern C++ logger: very fast, header-only option, async mode, multiple sinks (console, rotating files, syslog), `{fmt}`-style formatting (Part 9 / `std::format`). The common default.
- **glog** (Google), **Boost.Log**, and platform loggers are alternatives.

### Log levels

Severity levels let you control verbosity and filter:

| Level | Use |
|-------|-----|
| `trace` | extremely detailed, per-step (usually compiled out in release) |
| `debug` | diagnostic detail for development |
| `info` | normal operational events ("server started") |
| `warn` | something unexpected but recoverable |
| `error` | an operation failed |
| `critical` | the program may not be able to continue |

```cpp
#include <spdlog/spdlog.h>
spdlog::set_level(spdlog::level::info);         // filter: drop trace/debug in production
spdlog::info("Server listening on port {}", port);     // {fmt}-style, type-safe (Part 9)
spdlog::warn("Retrying connection, attempt {}/{}", n, max);
spdlog::error("Failed to open {}: {}", path, err);
```

### Performance considerations

Logging can become a bottleneck if abused — important in hot paths (HFT, game loops, servers):
- **Compile-time level filtering**: macros that compile out below-threshold logs entirely (`SPDLOG_DEBUG` becomes nothing in a release build) — zero cost for disabled levels.
- **Lazy argument evaluation**: don't compute expensive log arguments if the level is filtered. spdlog defers formatting until it knows the message will be emitted.
- **Asynchronous logging**: a background thread does the actual I/O (formatting, file writes) so the calling thread isn't blocked on disk — spdlog's async mode uses a lock-free queue (Part 10).
- **Avoid logging in tight inner loops** — even cheap logging adds up at millions of calls.

### Structured logging

For machine-parseable logs (essential for log aggregation systems like ELK/Splunk), emit **structured** key-value/JSON rather than free text:

```cpp
// Instead of: log.info("user 42 placed order 1001 for $59.99")  ← hard to parse/query
// Structured: log.info({{"event","order"},{"user",42},{"order",1001},{"amount",59.99}})  ← queryable
```

### Mini-project: a thread-safe RAII logger

Tying together RAII (Part 4), mutexes (Part 10), and levels — a minimal logger illustrating the concepts (in production, use spdlog):

```cpp
class Logger {
    std::mutex mtx_;                                  // protects the output stream (Part 10 §101)
    std::ofstream out_;                               // RAII: file closed in destructor (Part 4)
    Level threshold_;
public:
    explicit Logger(const std::string& path, Level t = Level::Info)
        : out_(path), threshold_(t) {}
    template <typename... Args>                       // variadic (Part 7 §69)
    void log(Level lvl, std::format_string<Args...> fmt, Args&&... args) {
        if (lvl < threshold_) return;                 // level filter (cheap early-out)
        std::lock_guard lock(mtx_);                   // RAII lock — thread-safe (Part 10 §101)
        out_ << '[' << toString(lvl) << "] "
             << std::format(fmt, std::forward<Args>(args)...) << '\n';   // perfect forward (Part 8)
    }
    // No destructor needed — out_ and mtx_ clean themselves up (Rule of Zero, Part 4 §39)
};
```

This one class touches RAII, mutexes, variadic templates, perfect forwarding, `std::format`, and the Rule of Zero — a microcosm of the course.

## Real-world relevance

- **spdlog** is a near-default in modern C++ projects; structured logging feeds observability pipelines (ELK, Splunk, Datadog) in every production service.
- **Async logging** is essential in latency-sensitive systems (servers, games, HFT) so logging I/O doesn't block the hot path.
- **Log levels + compile-time filtering** let one codebase ship verbose debug builds and lean release builds.
- **Logging is forensic infrastructure** — when production fails at 3 AM, logs are often the only evidence.

## Interview relevance

#### Easy

- Why use a logging library instead of `std::cout`?
- Name the common log levels and what each is for.

#### Medium

- How do you make logging cheap when a level is disabled? (Compile-time filtering, lazy evaluation.)
- Why is asynchronous logging valuable, and what does it trade off?

#### Hard

- Design a thread-safe logger (levels, formatting, sinks) and explain how it uses RAII (file/lock), a mutex (thread safety, Part 10), variadic templates + perfect forwarding (Part 7/8), and level filtering for performance. Then explain async logging and structured logging and when each matters.

---

# 123. Large Codebase Organization

## Concept overview

### The two enemies at scale: compile times and coupling

As a codebase grows to millions of lines, two forces threaten productivity: **compile times** (Part 1 §4 — the preprocessor copying headers into every TU; Part 7 — template instantiation) and **coupling** (changes rippling across the codebase). The techniques here fight both.

### PImpl — the compile firewall (Part 1 §6 + Part 5)

The **PImpl idiom** (Pointer to IMPLementation) hides a class's private implementation in a separate `Impl` struct, held via a `std::unique_ptr<Impl>` in the header. The public header exposes *only* the interface and an opaque pointer:

```cpp
// widget.hpp — the PUBLIC header; clients see only this
#include <memory>
class Widget {
public:
    Widget();
    ~Widget();                                  // MUST be declared (and defined out-of-line) — see below
    Widget(Widget&&) noexcept;                  // and the move ops, since dtor suppresses them (Part 4 §38)
    Widget& operator=(Widget&&) noexcept;
    void doSomething();
private:
    struct Impl;                                // forward declaration only — Impl is INCOMPLETE here
    std::unique_ptr<Impl> pimpl_;               // opaque pointer to the hidden implementation
};
```
```cpp
// widget.cpp — the implementation; clients never see this or its #includes
#include "widget.hpp"
#include <vector>          // these heavy includes stay OUT of the public header
#include "huge_engine.hpp"
struct Widget::Impl {       // the real implementation, fully defined here
    std::vector<int> data;
    HugeEngine engine;
    void doSomething() { /* ... */ }
};
Widget::Widget() : pimpl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;                    // defined HERE, where Impl is complete (crucial!)
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;
void Widget::doSomething() { pimpl_->doSomething(); }
```

The benefits:
1. **Compile firewall** (Part 1 §6): changing `Impl` (adding a member, changing implementation includes) recompiles *only* `widget.cpp`, not the hundreds of files that include `widget.hpp`. Build times stay bounded.
2. **ABI stability** (Part 1 §9): the public `Widget` is *always* just one pointer, so its size/layout never changes — you can change the implementation in a shared library without breaking binary compatibility with already-compiled clients.
3. **Reduced header dependencies**: `widget.hpp` doesn't `#include <vector>`/`huge_engine.hpp`, so clients don't pay for them transitively.

> **The PImpl gotchas** (interview-grade): (1) **the destructor must be declared in the header and *defined* in the `.cpp`** — `unique_ptr<Impl>` needs the *complete* `Impl` type to destroy it, which isn't available where the header's implicit destructor would be generated. (2) Declaring a destructor *suppresses the implicit move operations* (Part 4 §38), so you must declare/define those out-of-line too. (3) The costs: an extra indirection (`pimpl_->`) and a heap allocation per object. PImpl trades runtime cost for build-time and ABI benefits — use it for stable public API classes and compile-time-hot headers, not everywhere.

### C++20 Modules — replacing textual `#include`

**Modules** (C++20) are the long-awaited replacement for the textual `#include` model (Part 1 §6) and its problems (re-parsing headers in every TU → slow compiles; macro leakage; include-order fragility; the include-guard ceremony). A module is compiled *once* into a binary interface that other TUs *import*:

```cpp
// math.cppm (or .ixx) — a module interface unit
export module math;                  // declares the module 'math'
export int add(int a, int b) { return a + b; }   // 'export' makes it visible to importers
int helper() { return 42; }          // NOT exported — internal to the module
```
```cpp
// main.cpp
import math;                         // import the module — NO textual inclusion, NO re-parsing
int main() { return add(2, 3); }
```

And the headline convenience — **`import std;`** (C++23) imports the *entire* standard library as a module, parsed once instead of re-parsing thousands of lines of headers in every TU:

```cpp
import std;                          // C++23: the whole standard library, fast
int main() { std::cout << "hello\n"; }
```

Module benefits over headers:
- **Faster compiles**: the module interface is parsed/compiled *once*, not re-textually-included and re-parsed in every TU (Part 1 §4's core slowness).
- **No macro leakage**: macros don't cross module boundaries (a header's `#define` can't poison an importer).
- **Explicit interfaces**: `export` precisely controls what's visible — no accidental exposure.
- **No include guards** needed; no include-order dependencies.

> **The 2026 adoption caveat (honest):** C++20 modules are a major improvement, but **build-system and tooling support has lagged** — historically CMake, package managers, and IDEs had incomplete or awkward module support, and `import std;` (C++23) needs a recent compiler/standard-library build. As of 2026, support is solidifying (CMake has experimental-to-stable module support, major compilers ship `import std;`), but adoption is gradual and many codebases still use headers. Understand modules conceptually and use them where your toolchain supports them well; don't assume they're drop-in everywhere yet.

### Header hygiene (Part 1 §6 recap)

Until modules are universal, disciplined header use is essential:
- **Forward-declare** instead of `#include` when you only need a pointer/reference (Part 1 §6) — breaks dependency chains.
- **Include what you use** (and *only* that) — tooling (`include-what-you-use`) enforces it.
- **Keep heavy includes in `.cpp`** files, not headers (a heavy header is a tax on every includer, Part 1 §6).
- **Minimize public-header dependencies** — they ripple to all consumers' build times.

### Layering and dependency direction

A large codebase should have a **clear layering** with dependencies pointing one way (no cycles):
- **High-level modules depend on abstractions** (DIP §118), not low-level concretions.
- **No circular dependencies** between components (they couple everything, prevent independent building/testing, and are a design smell).
- **Physical design** (John Lakos' *Large-Scale C++*): organize files/libraries so dependencies form a DAG; lower levels don't know about higher ones. This enables independent compilation, testing, and reasoning.

### Build-time management at scale (Part 1 §4 recap)

- **Precompiled headers (PCH)**: compile common heavy headers once, reuse — speeds builds (CMake `target_precompile_headers`).
- **Unity/jumbo builds**: combine multiple `.cpp` files into one TU to reduce per-TU overhead (faster full builds, but worse incrementality).
- **`ccache`**: cache compilation results so unchanged files aren't recompiled.
- **Distributed builds** (`distcc`, Bazel remote execution, goma) — Part 1 §4 — spread compilation across machines.
- **`extern template`** (Part 7 §67) — confine template instantiation to one TU.

## Bad → Better → Best

**Bad** — heavy public header, everything coupled, slow incremental builds:
```cpp
// engine.hpp — includes the world; every change recompiles everyone
#include <vector>
#include "physics.hpp"
#include "renderer.hpp"
class Engine { std::vector<Body> bodies_; Physics physics_; Renderer renderer_; /* exposed */ };
```

**Better** — forward declarations, heavy includes in the `.cpp`:
```cpp
// engine.hpp
#include <memory>
class Physics; class Renderer;          // forward-declare (Part 1 §6)
class Engine { /* ... pointers/refs to forward-declared types ... */ };
```

**Best** — PImpl for the stable API + compile firewall (or a module where supported):
```cpp
// engine.hpp — minimal, ABI-stable, fast for clients to include
class Engine {
public:
    Engine(); ~Engine(); Engine(Engine&&) noexcept; Engine& operator=(Engine&&) noexcept;
    void step(double dt);
private:
    struct Impl; std::unique_ptr<Impl> pimpl_;   // implementation entirely hidden
};
```

## Real-world relevance

- **PImpl** is pervasive in libraries with stable APIs (Qt uses it extensively as "d-pointer") for ABI stability and compile firewalling.
- **Modules** are the future of C++ compilation; major projects are beginning migration as tooling matures (2026).
- **Build-time engineering** is a first-class concern at scale (Chromium, LLVM, Google) — PCH, unity builds, ccache, distributed compilation, and strict header hygiene are mandatory because builds otherwise take hours.
- **Layered physical design** (Lakos) is how massive codebases (financial systems, OSes) stay buildable and comprehensible.

## Interview relevance

#### Easy

- What is the PImpl idiom, and what two main benefits does it give?
- What problem do C++20 modules solve that headers don't?

#### Medium

- Why must a PImpl class's destructor be defined in the `.cpp` (not defaulted in the header)?
- How does forward-declaring instead of `#include`ing reduce build times and coupling?

#### Hard

- Explain PImpl fully: how it provides a compile firewall and ABI stability (connecting to Part 1 §6/§9), the destructor/move-operation gotchas (`unique_ptr` to incomplete type, Part 4 §38), and its runtime costs. Then explain how C++20 modules address the textual-`#include` model's problems and the 2026 adoption reality.

##### Output prediction question

```cpp
// gadget.hpp
#include <memory>
class Gadget {
public:
    Gadget();
    // ~Gadget();   // <-- intentionally MISSING (no out-of-line destructor declared)
    void use();
private:
    struct Impl;
    std::unique_ptr<Impl> pimpl_;
};
// gadget.cpp defines Gadget::Impl and Gadget::Gadget(), Gadget::use()
// main.cpp: #include "gadget.hpp"; int main(){ Gadget g; }   // <-- what happens?
```

**Expected result:** a **compile error** in `main.cpp` (where `Gadget`'s implicit destructor is instantiated), something like *"invalid application of sizeof/delete to an incomplete type 'Gadget::Impl'."*

**Reasoning.** Because no destructor is declared, the compiler generates `Gadget`'s destructor *implicitly at the point of use* (in `main.cpp`). That destructor must destroy `pimpl_`, which requires `delete`-ing a `unique_ptr<Impl>` — but `Impl` is only *forward-declared* (incomplete) in the header `main.cpp` sees. Deleting an incomplete type is an error (`unique_ptr`'s destructor `static_assert`s the type is complete). **The fix:** declare `~Gadget();` in the header and **define it in `gadget.cpp`** (`Gadget::~Gadget() = default;`), where `Impl` is complete. **Interview tip:** this is *the* canonical PImpl gotcha — the destructor (and, because declaring it suppresses moves, the move operations) must be defined where `Impl` is complete.

---

# 124. Production Practices & Code Review

## Concept overview

This chapter synthesizes the whole course into the *habits* of professional C++ — the defaults, the tooling, and the review discipline that produce robust, maintainable code. (The consolidated checklists are in Part 13's appendix; this is the reasoning behind them.)

### The modern-C++ defaults (the synthesis)

Everything the course has argued for, as a set of *defaults* you adopt unless you have a specific reason not to:

- **RAII for all resources** (Part 4 §40) — no manual `new`/`delete`, `lock`/`unlock`, `open`/`close`.
- **Rule of Zero** (Part 4 §39) — compose RAII members; write special members only in resource wrappers.
- **Smart pointers, never raw owning pointers** (Part 5) — `unique_ptr` by default, `shared_ptr` for genuine shared ownership, raw pointers only as non-owning observers.
- **`const` correctness everywhere** (Part 2 §19) — mark everything that doesn't mutate.
- **Value semantics and move** (Part 8) — return by value (RVO), pass appropriately (Part 3 §26), `noexcept` moves.
- **Algorithms and ranges over raw loops** (Part 9 §93–94).
- **`std::optional`/`std::expected` for expected failures; exceptions for the exceptional** (Part 11 §109).
- **Strong typing** — avoid primitive obsession; use `enum class` (Part 2 §14), strong typedefs, and types that make invalid states unrepresentable.

And the things to **avoid**: raw `new`/`delete` (except teaching/implementing RAII tools), macros (prefer `constexpr`/templates/`enum`, Part 7), C-style casts (use named casts, Part 2 §14), `reinterpret_cast`/`const_cast` (red flags), global mutable state and singletons (§117), and anything that invites UB (Part 11 §110).

### Defensive coding and contracts

- **Validate at boundaries**: check inputs where untrusted data enters (API edges, deserialization, user input) — not in every internal function (which bloats and slows the core). Trust internal invariants once established.
- **Fail fast**: detect programmer errors early with assertions (Part 11 §109) / contracts (C++26); don't let a bad state propagate silently.
- **Narrow contracts, documented preconditions**: state what a function requires; assert preconditions in debug.
- **Make invalid states unrepresentable**: use the type system (a `NonEmptyVector`, a `ValidatedEmail`) so bad states can't be constructed, rather than checking everywhere.

### The CI quality gate

Production C++ is gated by automation (Part 11):
- **Warnings as errors**: `-Wall -Wextra -Werror` (and `-Wpedantic`) — treat warnings as bugs; they catch UB-prone code (Part 11 §110).
- **Sanitizers in CI** (Part 11 §113) — run the test suite under ASan+UBSan and TSan. *The single highest-value practice.*
- **Static analysis**: `clang-tidy` (catches bugs, modernization opportunities, style), `cppcheck`, commercial tools (Coverity, PVS-Studio).
- **Formatting**: `clang-format` with a committed config — consistent style, no bikeshedding in review.
- **Unit tests** (§121) — run on every commit, gating merges.
- **A style guide**: Google C++ Style Guide, LLVM's, or the C++ Core Guidelines — a shared baseline.

### Code review — what to look for

Code review is where many of this course's lessons get *enforced*. The high-value things reviewers check (a de-facto C++ review checklist):
- **Ownership & lifetime**: who owns each resource? Any dangling references (Part 2 §17), use-after-free (Part 5), or raw owning pointers? Are smart pointers used correctly?
- **Exception safety** (Part 11 §108): what guarantee does this provide? Any leak on the throw path? Are moves/destructors `noexcept`?
- **Thread safety** (Part 10): is shared mutable data synchronized? Any data race? Are locks RAII-managed and ordered consistently (deadlock)?
- **UB** (Part 11 §110): any signed overflow, out-of-bounds, uninitialized read, lifetime violation?
- **`const` correctness** (Part 2 §19) and appropriate **parameter passing** (Part 3 §26).
- **API design**: clear ownership in signatures, `[[nodiscard]]` on important returns, `explicit` constructors (Part 4 §35), self-documenting interfaces.
- **Tests**: is the change tested? Do tests run under sanitizers?

### The professional mindset

The synthesis of the whole course: **modern C++ is about pushing correctness into the type system and the tooling** so humans don't have to remember. RAII means you can't forget to release; smart pointers mean you can't double-free; `const` means the compiler catches mutations; concepts mean readable errors; sanitizers mean UB gets caught. The expert C++ engineer doesn't rely on being careful — they *structure code so carelessness is caught*, and they let the tools do the vigilance. That shift — from "remember to..." to "the type system / tooling enforces..." — *is* the difference between competitive-programming C++ and production C++ that this course set out to teach.

## Real-world relevance

- **The modern defaults** (RAII, smart pointers, const correctness, algorithms) are mandated by essentially every serious C++ style guide and enforced in review.
- **The CI gate** (warnings-as-errors + sanitizers + static analysis + tests) is standard at Google, LLVM, Chromium, and any mature C++ shop.
- **Code review focused on ownership/lifetime/thread-safety/UB** is how teams catch the bugs that compile fine but fail in production.
- **"Make invalid states unrepresentable"** and strong typing are increasingly emphasized (and are core to why Rust gained traction — C++ is responding with safety profiles).

## Interview relevance

#### Easy

- Name five modern-C++ defaults you'd adopt in production code.
- What should `-Wall -Wextra -Werror` accomplish, and why use it?

#### Medium

- What's the single highest-value automated quality practice for C++? (Sanitizers in CI.)
- What do you look for when reviewing C++ code? (Ownership, exception safety, thread safety, UB.)

#### Hard

- Synthesize the production-C++ discipline: the modern defaults (RAII, Rule of Zero, smart pointers, const correctness, value semantics, algorithms, optional/expected) and the things to avoid, the CI quality gate (warnings-as-errors, sanitizers, static analysis, tests), and the code-review focus areas. Then articulate the underlying mindset — pushing correctness into the type system and tooling rather than relying on human carefulness.

---

# 125. Part 12 Cheat Sheet

### Design patterns (modern C++)

- **Modern features replace patterns**: Strategy/Command → lambdas/`std::function`/templates; Iterator → STL/ranges; Visitor → `variant`+`visit`.
- **Still essential**: **RAII** (the master pattern), **Factory** (returns `unique_ptr<Base>`), **Observer** (`weak_ptr` to avoid dangling), **PImpl** (compile firewall), **CRTP** (static polymorphism, no vtable), **type erasure** (`std::function` — value-semantic polymorphism), **DI** (inject dependencies — testability).
- **Singleton** = anti-pattern (global state, untestable); use the Meyers form only when truly needed, prefer DI.

### SOLID

- **S**RP: one reason to change. **O**CP: extend without modifying (polymorphism/templates — Part 6 §58). **L**SP: subtypes substitutable *behaviorally* (Square/Rectangle, Part 6 §64). **I**SP: small focused interfaces (Part 6 §61). **D**IP: depend on abstractions, inject concretions → testability. Satisfiable via runtime (interfaces) *or* compile-time (concepts/templates) polymorphism.

### CMake (deep)

- Target-centric; `PUBLIC`/`PRIVATE`/`INTERFACE` usage requirements (Part 1 §10). `INTERFACE` lib = header-only; `ALIAS` for `Ns::target`. `find_package` Config mode (preferred) vs Module mode. `FetchContent` (source deps, no external tool). `install(EXPORT)` to be consumable. `CMakePresets.json` for reproducible configs (incl. sanitizer presets). Generator expressions `$<...>`. **Use `target_*`, never global `include_directories`/`link_libraries`.**

### Package managers

- C++ historically lacked a standard one. **vcpkg** (source, manifest mode `vcpkg.json`), **Conan** (binary+source, profiles), **FetchContent** (CMake built-in, small deps), system (`apt`/`brew` — unversioned, avoid for projects). **Pin versions; commit manifests/lockfiles for reproducibility.**

### Unit testing

- **GoogleTest**(+gmock)/Catch2/doctest. Arrange-Act-Assert; `TEST`/`TEST_F` (fixtures); `EXPECT_*` (continue) vs `ASSERT_*` (abort); `EXPECT_THROW`/`EXPECT_NEAR`. **Mocking** (gmock) requires interfaces + DI (DIP §118) → testability. CTest + `gtest_discover_tests`; **run tests under sanitizers in CI** (Part 11 §113). TDD: red-green-refactor.

### Logging

- Use a library (spdlog) not `cout`: levels (trace→critical), thread-safety, sinks, `{fmt}` formatting. Performance: compile-time level filtering, lazy arg eval, **async logging**, avoid hot-path logging. Structured (JSON/kv) logging for aggregation.

### Large codebase organization

- **PImpl**: `unique_ptr<Impl>` in header → compile firewall + ABI stability (Part 1 §6/§9). Gotcha: **destructor (and moves) must be defined in the `.cpp` where `Impl` is complete** (Part 4 §38). Cost: indirection + heap alloc.
- **C++20 Modules**: replace `#include` → faster compiles (parse once), no macro leakage, explicit `export`. `import std;` (C++23). Tooling support maturing in 2026 — adopt where well-supported.
- **Header hygiene**: forward-declare, include-what-you-use, heavy includes in `.cpp`. **Layering**: dependencies form a DAG, point toward abstractions (DIP), no cycles (Lakos). Build-time: PCH, unity builds, `ccache`, distributed builds (Part 1 §4).

### Production practices

- **Defaults**: RAII, Rule of Zero, smart pointers (no raw owning), const correctness, value semantics + `noexcept` moves, algorithms/ranges, optional/expected, strong typing. **Avoid**: raw `new`/`delete`, macros, C-casts, `reinterpret_cast`/`const_cast`, global mutable state, UB.
- **CI gate**: `-Wall -Wextra -Werror`, **sanitizers** (Part 11 §113 — highest value), clang-tidy/clang-format, unit tests, a style guide.
- **Code review**: ownership/lifetime, exception safety, thread safety, UB, const correctness, API design, tests.
- **Mindset**: push correctness into the type system & tooling — don't rely on remembering.

### Frequently forgotten facts

- Lambdas/`std::function` replace Strategy/Command; `variant`+`visit` replaces Visitor.
- PImpl destructor must be out-of-line (incomplete type); declaring it suppresses implicit moves.
- `import std;` is C++23; module tooling support is still maturing (2026).
- DIP/dependency injection is *why* code is testable (you can inject mocks).
- Pin dependency versions; sanitizers in CI is the top quality practice.

---

# 126. Sources & Further Reading

### Primary / authoritative

- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): the entire document is the modern-practices reference — especially **C** (classes/hierarchies), **R** (resources/RAII), **I** (interfaces), **Per** (performance), and the philosophy sections. The single best free source for §117–124.
- **John Lakos**, *Large-Scale C++ Software Design* (and the modern *Large-Scale C++ Volume I*) — the definitive work on physical design, layering, dependency management, and compile-time scaling (§123).
- **Robert C. Martin**, *Clean Architecture* / *Agile Software Development* — the source of SOLID (§118) and dependency-inversion architecture.

### Patterns & design

- **Gamma, Helm, Johnson, Vlissides**, *Design Patterns* (the "Gang of Four", 1994) — the classic catalog (read it knowing modern C++ changes the implementations, §117).
- **Fedor Pikus**, *Hands-On Design Patterns with C++* — patterns specifically in *modern* C++ (CRTP, type erasure, the modern reinterpretations).
- **Klaus Iglberger**, *C++ Software Design* — the modern, authoritative book on design in current C++ (SOLID, type erasure, value semantics over inheritance, the std::function/std::variant patterns). Highly recommended.

### Build, dependencies, testing, modules

- **Craig Scott**, *Professional CMake: A Practical Guide* — the definitive CMake reference (§119), covering targets, presets, install/export, FetchContent.
- **vcpkg** (`https://vcpkg.io/`), **Conan** (`https://conan.io/`) documentation (§120).
- **GoogleTest/GoogleMock** docs (`https://google.github.io/googletest/`), **Catch2** docs (§121).
- **spdlog** (`https://github.com/gabime/spdlog`) (§122).
- **cppreference** modules page (`https://en.cppreference.com/w/cpp/language/modules`) and **`import std;`** (C++23) — for §123.

### Talks

- **CppCon**: Klaus Iglberger's *"Breaking Dependencies"* / *"The Power of Type Erasure"* / *"Design Patterns"* series; Mathieu Ropert and others on *"Modern CMake"*; *"What Modules Can Do for You"* (modules); Kris Jusiak / others on *"Testing"* and dependency injection.
- **Google C++ Style Guide** (`https://google.github.io/styleguide/cppguide.html`) and **LLVM Coding Standards** — real-world style guides (§124).
- **Compiler Explorer** (`https://godbolt.org/`): verify CRTP and type erasure compile to efficient code; inspect PImpl's indirection.

### Standards background (from Part 1)

- The patterns and SOLID are language-agnostic, realized with C++11+ features (lambdas, `unique_ptr`, `variant`/`visit` C++17, concepts C++20). **CMake/vcpkg/Conan/GoogleTest/spdlog** are tooling, not standard. **Modules: C++20**; **`import std;`: C++23** (tooling support maturing through 2026).

---

> **End of Part 12.** Next — the finale. **Part 13: Appendices** — the consolidated reference material you asked for: a glossary of key terms, the **tricky-questions chapter** (the hardest puzzles — UB, lifetime, overload resolution, slicing, the diamond, move traps — collected with full explanations), banks of interview questions and output-prediction problems, comparison-table compendium, the **language-feature timeline (C++98 → C++26)**, container/algorithm complexity cheat sheets, and the **modern C++ / production / code-review checklists**. This ties the whole course together into a revision and reference toolkit. Say the word for Part 13.
