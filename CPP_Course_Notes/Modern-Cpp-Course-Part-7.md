# Modern C++ — Complete Course Notes

# Part 7 — Generic Programming

> Continues from **Part 6 — Inheritance & Polymorphism**. Part 6 gave you *runtime* polymorphism (virtual dispatch — flexible, but costs an indirection and defeats inlining). This part gives you the other kind: **compile-time, zero-overhead polymorphism** via templates. It is the most distinctive and powerful region of C++ — the thing that lets `std::sort` work on any container with no runtime cost, that makes the STL possible, and that pulls C++ decisively ahead of inheritance-only languages. We'll build from the fundamental idea (templates as compile-time code generation) up through specialization, variadics, **concepts** (C++20's answer to a decade of unreadable template errors), compile-time computation (`constexpr`/`consteval`/`constinit`), type traits, and the callables — function objects and lambdas — that all of generic programming runs on.

---

## How to read this part

The single mental model that unlocks everything here: **a template is not code — it is a pattern from which the compiler generates code, once per set of type arguments, at compile time.** Java generics erase types to a common `Object`; C++ templates do the opposite — they *stamp out a fresh, fully-typed, fully-optimizable copy* for each instantiation. That choice is the source of all of templates' power (zero overhead, works with any type that has the right operations) and all of their costs (code bloat, slow compiles, historically dreadful error messages).

We proceed in dependency order:
- **§67–69** build the core machinery: templates, specialization (customizing for specific types), and variadics (templates over arbitrarily many arguments).
- **§70** confronts the historical pain — unconstrained templates produce errors *inside* the instantiation, not at the bad call — and shows how **SFINAE** (the old hack) and **concepts** (the C++20 fix) constrain templates and make errors readable.
- **§71–72** cover *compile-time computation* (`constexpr` and friends) and the type-level computation (**type traits**) that generic code uses to inspect and transform types.
- **§73** covers **lambdas and function objects** — the callables that templates and STL algorithms (Part 9) are fed.

> **Prerequisites we lean on:** Part 1 §7 (the ODR and why template definitions live in headers), Part 3 §28 (overload resolution — templates participate in it), Part 6 §58 (static vs dynamic polymorphism — this part *is* static polymorphism). Forward links to Part 8 (perfect forwarding — variadic templates + forwarding references) and Part 9 (the STL — the cathedral built from these bricks).

## Table of contents (Part 7)

67. [Templates](#67-templates)
68. [Template Specialization](#68-template-specialization)
69. [Variadic Templates](#69-variadic-templates)
70. [Concepts (and the SFINAE it replaced)](#70-concepts-and-the-sfinae-it-replaced)
71. [`constexpr`, `consteval`, `constinit`](#71-constexpr-consteval-constinit)
72. [Type Traits](#72-type-traits)
73. [Function Objects & Lambdas](#73-function-objects--lambdas)
74. [Part 7 Cheat Sheet](#74-part-7-cheat-sheet)
75. [Sources & Further Reading](#75-sources--further-reading)

---

# 67. Templates

## Concept overview

### The fundamental idea

A **template** is a blueprint for generating functions or classes parameterized by types (or values). You write the algorithm *once*, abstracted over the type, and the compiler **instantiates** a concrete version for each type you actually use.

```cpp
template <typename T>           // T is a type parameter
T maximum(T a, T b) {
    return (a > b) ? a : b;
}

int    x = maximum(3, 7);       // compiler INSTANTIATES maximum<int>(int, int)
double y = maximum(2.5, 1.5);   // and a SEPARATE maximum<double>(double, double)
std::string s = maximum(std::string("a"), std::string("b"));  // and maximum<std::string>
```

From one template, the compiler generates three distinct, fully-typed functions — each as efficient as if you'd hand-written it for that type. This is **generic programming**: write the logic once, get it for every type that supports the required operations (here, `operator>`).

### Templates vs Java/C# generics — a defining contrast

This is a frequent interview question and the key to understanding C++'s design:

| | **C++ templates** | **Java/C# generics** |
|---|-------------------|----------------------|
| Mechanism | **code generation** (one copy per type) | **type erasure** (one copy, types erased to a common base) |
| When resolved | compile time | mostly compile-time checks, runtime sharing |
| Overhead | **zero** (specialized code, fully optimizable) | boxing, casts, indirection |
| Works with | any type supporting the used operations (duck typing) | only types satisfying declared bounds |
| Cost | code bloat, slow compiles, (historically) bad errors | smaller code, faster compiles |

Because C++ generates real, specialized code, `maximum<int>` compiles to a single `cmp`/`cmov` — no boxing, no virtual call, no type tag. The compiler can inline it and optimize it as if you wrote it by hand. That zero-overhead property (Part 1 §1) is *why* the STL is fast and *why* C++ templates can do compile-time metaprogramming that erasure-based generics simply cannot.

### Function templates and argument deduction

For function templates, the compiler **deduces** the type arguments from the call — you rarely specify them:

```cpp
template <typename T>
void print(const T& value);

print(42);            // deduces T = int
print(3.14);          // deduces T = double
print<long>(42);      // explicit: T = long (override deduction)
```

Deduction uses the same rules as `auto` (Part 2 §13) — that's not a coincidence; `auto` is *defined* in terms of template argument deduction. (Like `auto`, plain deduction strips top-level `const` and references unless the parameter is a reference.)

### Class templates and CTAD

Class templates parameterize a whole type:

```cpp
template <typename T>
class Box {
    T value_;
public:
    explicit Box(T v) : value_(std::move(v)) {}
    const T& get() const { return value_; }
};

Box<int> b1(42);          // explicit type argument (always worked)
Box b2(42);               // C++17 CTAD: deduces Box<int> from the constructor argument
```

> **Class Template Argument Deduction (CTAD, C++17)** lets you omit the type arguments for class templates when they're deducible from the constructor, mirroring what function templates always did. It's why `std::vector v{1,2,3};` (deducing `vector<int>`) and `std::pair p{1, 2.5};` (deducing `pair<int,double>`) now work without spelling the types. Before C++17 you needed `std::vector<int>` or helper functions like `std::make_pair`.

### Non-type template parameters (NTTP)

Templates can be parameterized by *values*, not just types — the basis of `std::array<T, N>`:

```cpp
template <typename T, std::size_t N>     // N is a VALUE parameter (a compile-time constant)
class FixedArray {
    T data_[N];
public:
    constexpr std::size_t size() const { return N; }   // N known at compile time
};
FixedArray<int, 10> a;     // N = 10, baked into the type
```

NTTPs must be compile-time constants (integers, enums, pointers, and since C++20, certain literal class types). They're how the type system can encode sizes, dimensions, and configuration *in the type itself* — enabling compile-time bounds and zero-overhead fixed-size containers.

### The practical consequence: templates live in headers

Here is the single most important *practical* fact about templates, and it connects straight to Part 1's ODR. **A template is not compiled until it is instantiated, and instantiation requires the full definition to be visible at the point of use.** The compiler can't generate `maximum<std::string>` unless it can see the *body* of `maximum`. Therefore:

> **Template definitions must be in headers** (not split declaration-in-`.hpp` / definition-in-`.cpp` like normal functions, Part 1 §5). If you put a template's body in a `.cpp`, other translation units can't instantiate it → "undefined reference" linker errors (Part 1 §8). This is why the entire STL is header-only, why heavy template use slows compilation (every TU re-parses and re-instantiates), and why templates are ODR-exempt (like `inline`, Part 3 §30 — each TU instantiates its own copy, and the linker merges identical instantiations).

(The escape hatch — **explicit instantiation** in a `.cpp` plus an `extern template` declaration — lets you confine instantiation to one TU for compile-time control, but it requires knowing the types up front.)

### Two-phase lookup and dependent names (the `typename`/`template` disambiguators)

Templates are checked in two phases: non-dependent names (those not depending on `T`) are looked up at *definition* time; dependent names (those depending on `T`) at *instantiation* time. This causes two famous syntactic requirements:

```cpp
template <typename T>
void f() {
    typename T::value_type x;       // 'typename' REQUIRED: T::value_type is a dependent name;
                                    // without it, the compiler assumes it's a value, not a type
    T obj;
    obj.template get<int>();        // 'template' REQUIRED: tells the parser get is a member template
}
```

The reason: when the compiler parses the template *before* knowing `T`, it can't tell whether `T::value_type` is a type or a static member, so you must annotate it with `typename`. Similarly `template` disambiguates a member template call from a `<` comparison. These keywords are a frequent source of confusion in template-heavy code.

## Bad → Better → Best

**Bad** — copy-paste the same function for each type (no genericity, maintenance nightmare):
```cpp
int    maxInt(int a, int b)       { return a > b ? a : b; }
double maxDouble(double a, double b) { return a > b ? a : b; }  // duplicated logic
```

**Better** — a function template:
```cpp
template <typename T>
T maximum(T a, T b) { return a > b ? a : b; }
```

**Best** — generic, constrained (C++20 concept, §70), and `constexpr` (§71):
```cpp
template <std::totally_ordered T>          // concept: T must support comparison
constexpr T maximum(const T& a, const T& b) { return a > b ? a : b; }   // usable at compile time
```

## Real-world relevance

- **The entire STL** (containers, algorithms, iterators) is templates — generic, zero-overhead, header-only.
- **Compile-time configuration** via NTTPs is used in embedded systems (fixed-size buffers), graphics (matrix dimensions in the type), and units libraries (dimensional analysis in the type system).
- **Header-only libraries** (Eigen, fmt, nlohmann/json, much of Boost) are header-only *because* they're template-heavy — directly the ODR consequence above.
- **Template-induced compile times** are a major engineering concern at scale (Chromium, LLVM); `extern template`, precompiled headers, and (now) modules (Part 12) exist to fight it.

## Interview relevance

#### Easy

- What is a template, and what does "instantiation" mean?
- Why must template definitions be in header files?

#### Medium

- How do C++ templates differ from Java/C# generics? What does each trade off?
- What is CTAD, and what problem does it solve?

#### Hard

- Explain why templates are header-only in terms of the ODR and instantiation, and what consequences this has for compile time and linkage. Then explain two-phase lookup and why `typename`/`template` disambiguators are needed for dependent names.

##### Output prediction question

```cpp
#include <iostream>
#include <typeinfo>
template <typename T>
T add(T a, T b) { return a + b; }
int main() {
    std::cout << add(3, 4) << ' ';
    std::cout << add(2.5, 1.5) << ' ';
    // std::cout << add(3, 4.5);   // would this compile?
    std::cout << add<double>(3, 4.5) << '\n';
}
```

**Expected output:**
```
7 4 7.5
```

**Reasoning.** `add(3,4)` deduces `T=int` → 7. `add(2.5,1.5)` deduces `T=double` → 4.0, printed as `4`. The commented `add(3, 4.5)` would **fail to compile**: the first argument deduces `T=int`, the second `T=double` — *conflicting deductions* for the same `T`, so deduction fails (the compiler won't silently pick one). `add<double>(3, 4.5)` explicitly sets `T=double`, so `3` converts to `3.0` and the result is `7.5`. **Common mistake:** expecting `add(3, 4.5)` to work via conversion — plain deduction requires *exact* agreement, like the Part 3 §25 `auto`-return rule. **Interview tip:** deduction never converts to reconcile conflicting arguments; you must specify the type or make the arguments agree.

---

# 68. Template Specialization

## Concept overview

### Why specialize

A template gives *one* implementation for all types. Sometimes a specific type (or family of types) needs *different* behavior — a more efficient algorithm, or correct handling of an edge case. **Specialization** provides an alternative implementation for particular template arguments while keeping the generic version for everything else.

### Full (explicit) specialization

You provide a complete, dedicated implementation for one specific set of arguments:

```cpp
template <typename T>
struct Serializer {                                  // PRIMARY template (generic)
    static std::string serialize(const T& v) { return std::to_string(v); }
};

template <>                                          // FULL specialization for bool
struct Serializer<bool> {
    static std::string serialize(bool v) { return v ? "true" : "false"; }   // custom for bool
};

Serializer<int>::serialize(42);     // "42"   — uses primary
Serializer<bool>::serialize(true);  // "true" — uses the bool specialization
```

The classic real example is `std::vector<bool>` — a *full specialization* that packs booleans into bits (one bit per element instead of one byte) rather than storing actual `bool`s. (It's also a famous cautionary tale, §72/Part 9 — it doesn't behave like a normal `vector`.)

### Partial specialization (class templates only)

You specialize for a *pattern* of arguments, not one exact type — "any pointer," "any `vector`," "any two types where the second is `int`":

```cpp
template <typename T>
struct TypeInfo {                                    // primary
    static constexpr const char* name() { return "unknown"; }
};

template <typename T>
struct TypeInfo<T*> {                                // PARTIAL specialization: any pointer
    static constexpr const char* name() { return "pointer"; }
};

template <typename T>
struct TypeInfo<std::vector<T>> {                    // PARTIAL specialization: any vector
    static constexpr const char* name() { return "vector"; }
};

TypeInfo<int>::name();          // "unknown" (primary)
TypeInfo<int*>::name();         // "pointer" (T* partial spec, T=int)
TypeInfo<std::vector<double>>::name();   // "vector"
```

Partial specialization is essentially **compile-time pattern matching on type structure** — the compiler picks the most specific matching specialization. It's the engine behind most type traits (§72).

### The critical rule: function templates can't be partially specialized

A guaranteed interview gotcha: **function templates support *full* specialization but NOT *partial* specialization.** If you need "partial specialization-like" behavior for functions, you **overload** instead:

```cpp
template <typename T> void process(T v);            // primary
// template <typename T> void process(T* v);        // ERROR: can't PARTIALLY specialize a function
template <typename T> void process(T* v) { }        // OK: this is an OVERLOAD, not a specialization
```

Moreover, even *full* function-template specialization is discouraged because it interacts confusingly with overload resolution (the **Dimov/Abrahams problem**): overload resolution first picks the best *base template* (or non-template), and *only then* applies any specialization of *that* template — so a specialization you wrote can be silently bypassed if a different overload is selected first. **The guidance: prefer overloading over function-template specialization.** Overloads participate cleanly in overload resolution (Part 3 §28); specializations don't.

### Tag dispatch (the pre-concepts way to select implementations)

A widely-used technique to pick an implementation based on a type *property*, using overload resolution on "tag" types:

```cpp
template <typename Iter>
void advance_impl(Iter& it, int n, std::random_access_iterator_tag) { it += n; }  // O(1)
template <typename Iter>
void advance_impl(Iter& it, int n, std::forward_iterator_tag) { while (n--) ++it; } // O(n)

template <typename Iter>
void advance(Iter& it, int n) {
    advance_impl(it, n, typename std::iterator_traits<Iter>::iterator_category{});  // dispatch on tag
}
```

This is exactly how `std::advance` chooses O(1) vs O(n) based on the iterator category (Part 9). It's the classic mechanism `if constexpr` (§71) and concepts (§70) now often replace, but it pervades existing code.

## Bad → Better → Best

**Bad** — function-template "partial specialization" (doesn't compile / silently wrong):
```cpp
template <typename T> std::string fmt(T v);
template <typename T> std::string fmt<T*>(T* p);   // ERROR: no partial spec for functions
```

**Better** — overload for the pointer case:
```cpp
template <typename T> std::string fmt(T v)  { return std::to_string(v); }
template <typename T> std::string fmt(T* p) { return p ? fmt(*p) : "null"; }   // overload
```

**Best** — `if constexpr` (§71) or a concept (§70) to branch in one function:
```cpp
template <typename T>
std::string fmt(const T& v) {
    if constexpr (std::is_pointer_v<T>)        // compile-time branch (§71/§72)
        return v ? fmt(*v) : "null";
    else
        return std::to_string(v);
}
```

## Real-world relevance

- **Type traits** (`std::is_pointer`, `std::remove_reference`, etc., §72) are almost entirely implemented via partial specialization.
- **`std::vector<bool>`** is the famous full specialization (bit-packing) — and a lesson in when specialization surprises users.
- **`iterator_traits` + tag dispatch** powers the STL's ability to pick optimal algorithms per iterator category (Part 9).
- **Optimized overloads** for specific types (e.g., a fast path for trivially-copyable types) are pervasive in performance libraries.

## Interview relevance

#### Easy

- What's the difference between full and partial specialization?
- Can function templates be partially specialized?

#### Medium

- Why can't you partially specialize a function template, and what do you do instead?
- Why is full function-template specialization discouraged in favor of overloading?

#### Hard

- Explain partial specialization as compile-time pattern matching, give an example for "any pointer type," and contrast with the function-template restriction. Then explain tag dispatch and how `std::advance` uses iterator-category tags to pick O(1) vs O(n).

##### Output prediction question

```cpp
#include <iostream>
template <typename T> struct Kind { static const char* what() { return "value"; } };
template <typename T> struct Kind<T*> { static const char* what() { return "pointer"; } };
template <typename T> struct Kind<T&> { static const char* what() { return "reference"; } };
int main() {
    std::cout << Kind<int>::what()  << ' '
              << Kind<int*>::what() << ' '
              << Kind<int&>::what() << '\n';
}
```

**Expected output:**
```
value pointer reference
```

**Reasoning.** `Kind<int>` matches only the primary template → `"value"`. `Kind<int*>` matches the `T*` partial specialization (T=int) → `"pointer"`. `Kind<int&>` matches the `T&` partial specialization → `"reference"`. The compiler selects the *most specialized* matching template. **Interview tip:** partial specialization lets a class template pattern-match the *structure* of its argument (pointer, reference, container) — the foundation of type-trait metaprogramming.

---

# 69. Variadic Templates

## Concept overview

### Templates over arbitrarily many arguments

A **variadic template** accepts any number of template arguments via a **parameter pack**. This is what makes `std::make_unique`, `std::tuple`, `printf`-style type-safe formatting, and `emplace_back` possible — functions that take a varying number of differently-typed arguments, all type-checked.

```cpp
template <typename... Args>          // Args is a TYPE parameter pack ("zero or more types")
void printAll(Args... args) {        // args is a FUNCTION parameter pack
    // ... expand the pack ...
}
printAll();                          // Args = <>            (empty)
printAll(1);                         // Args = <int>
printAll(1, 2.5, "hi");              // Args = <int, double, const char*>
```

`sizeof...(args)` gives the number of arguments in the pack.

### Pack expansion

You "unpack" a parameter pack with the `...` expansion operator. `args...` becomes a comma-separated list; a *pattern* containing the pack is expanded element-wise:

```cpp
template <typename... Args>
void forwardToConstructor(Args... args) {
    Widget w(args...);               // expands to Widget w(arg1, arg2, arg3)
}
template <typename... Args>
auto makeTuple(Args... args) {
    return std::tuple<Args...>(args...);   // Args... expands the type list; args... the values
}
```

### The classic recursive pattern (pre-C++17)

Before fold expressions, you processed a pack by peeling off the first argument and recursing on the rest — a head/tail recursion that bottoms out at a base case:

```cpp
void print() { std::cout << '\n'; }                 // base case: empty pack

template <typename First, typename... Rest>
void print(First first, Rest... rest) {             // peel off 'first', recurse on 'rest'
    std::cout << first << ' ';
    print(rest...);                                  // recursive call with one fewer argument
}
print(1, 2.5, "hi");   // prints: 1 2.5 hi   (via print(1,...) → print(2.5,...) → print("hi") → print())
```

Each recursive call instantiates a *new* function with a smaller pack — elegant but verbose, and it generates many template instantiations (compile-time cost).

### Fold expressions (C++17) — the clean way

C++17 added **fold expressions**, which apply a binary operator across an entire pack in one expression — no recursion, no base case:

```cpp
template <typename... Args>
auto sum(Args... args) {
    return (args + ...);             // UNARY RIGHT fold: arg1 + (arg2 + (arg3 + ...))
}
sum(1, 2, 3, 4);                     // 10

template <typename... Args>
void printAll(Args... args) {
    ((std::cout << args << ' '), ...);   // fold over the comma operator → print each
    std::cout << '\n';
}
printAll(1, 2.5, "hi");              // 1 2.5 hi
```

The four fold forms:

| Form | Syntax | Expands to |
|------|--------|-----------|
| Unary right fold | `(pack op ...)` | `a1 op (a2 op (... op aN))` |
| Unary left fold | `(... op pack)` | `((a1 op a2) op ...) op aN` |
| Binary right fold | `(pack op ... op init)` | `a1 op (... op (aN op init))` |
| Binary left fold | `(init op ... op pack)` | `((init op a1) op ...) op aN` |

(Empty packs are only allowed for `&&` → true, `||` → false, and `,` → void; otherwise you need a binary fold with an `init`.)

### The connection to perfect forwarding (Part 8 preview)

Variadic templates shine combined with **forwarding references** (`Args&&...`) and `std::forward` — the pattern behind `make_unique`, `emplace`, and every modern "forward arbitrary arguments to a constructor" facility:

```cpp
template <typename T, typename... Args>
std::unique_ptr<T> my_make_unique(Args&&... args) {       // forwarding refs + variadic pack
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));   // perfect-forward each arg
}
```

`std::forward<Args>(args)...` expands to perfectly forward *each* argument preserving its value category (lvalue/rvalue) — so a `T` constructed from an rvalue gets moved, from an lvalue gets copied. The full mechanics are Part 8; recognize the shape now, because it's *everywhere* in modern generic code.

## Bad → Better → Best

**Bad** — fixed-arity overloads to fake variadic (combinatorial explosion):
```cpp
void log(const std::string& a);
void log(const std::string& a, const std::string& b);
void log(const std::string& a, const std::string& b, const std::string& c);   // ...endless
```

**Better** — variadic with recursion (works, but verbose, many instantiations):
```cpp
void log() {}
template <typename First, typename... Rest>
void log(const First& f, const Rest&... rest) { std::cout << f; log(rest...); }
```

**Best** — fold expression (concise, single instantiation):
```cpp
template <typename... Args>
void log(const Args&... args) { (std::cout << ... << args); }   // binary-ish left fold over <<
```

## Real-world relevance

- **`std::make_unique`/`make_shared`, `emplace_back`, `std::tuple`, `std::format` (C++20)** are all built on variadic templates + perfect forwarding.
- **Type-safe replacements for `printf`** (`std::format`, fmt library) use variadics to accept arbitrary arguments while checking types at compile time — eliminating `printf`'s format-string mismatch bugs.
- **Signal/slot systems, event dispatchers, and factory functions** forward arbitrary argument lists via variadic + forwarding.

## Interview relevance

#### Easy

- What is a parameter pack? How do you get its size?
- What is a fold expression, and which standard introduced it?

#### Medium

- Show how to sum a variadic pack with (a) recursion and (b) a fold expression. What does the fold version save?
- How do variadic templates combine with forwarding references in `make_unique`?

#### Hard

- Explain the four fold-expression forms and when each is needed (including the empty-pack restriction). Then explain how `make_unique`'s `Args&&... args` + `std::forward<Args>(args)...` perfectly forwards an arbitrary argument list to a constructor.

##### Output prediction question

```cpp
#include <iostream>
template <typename... Args>
auto countAndSum(Args... args) {
    std::cout << "count=" << sizeof...(args) << " sum=";
    return (args + ... + 0);          // binary right fold with init 0 (works for empty packs too)
}
int main() {
    std::cout << countAndSum(1, 2, 3, 4) << '\n';
    std::cout << countAndSum() << '\n';
}
```

**Expected output:**
```
count=4 sum=10
count=0 sum=0
```

**Reasoning.** First call: pack is `{1,2,3,4}`, `sizeof...(args)` is 4, and `(args + ... + 0)` folds to `1+(2+(3+(4+0)))` = 10. Second call: empty pack, `sizeof...(args)` is 0, and the binary fold with init `0` yields just `0` (the `+0` init makes the empty case well-defined — a plain `(args + ...)` would be ill-formed for an empty pack over `+`). **Interview tip:** use a binary fold with an identity init (`0` for `+`, `1` for `*`) when the pack might be empty; `sizeof...` is the compile-time element count.

---

# 70. Concepts (and the SFINAE it replaced)

## Concept overview

### The problem: unconstrained templates lie about where errors are

A template like `template <typename T> T maximum(T a, T b) { return a > b ? a : b; }` works for any type with `operator>`. But what happens when you pass a type *without* `operator>`?

```cpp
struct NoCompare {};
maximum(NoCompare{}, NoCompare{});   // ERROR — but WHERE does it point?
```

Pre-C++20, the error pointed *deep inside* the template body (`error: no match for 'operator>' (operand types are 'NoCompare' and 'NoCompare')` at the `return` line), with a wall of instantiation context — not at your *call site* where the real mistake is. For a complex STL call, this produced the legendary multi-screen template error messages that gave C++ its fearsome reputation. The template's *requirements* on `T` were *implicit* — encoded only in which operations the body happened to use — so there was no way for the compiler to say "you called this wrong" at the call.

### SFINAE — the old, powerful, unreadable workaround

Before concepts, the way to *constrain* a template (restrict which types it accepts, and select among overloads by type properties) was **SFINAE**: *"Substitution Failure Is Not An Error."* The rule: if substituting a template's arguments produces an invalid type *in the function's signature* (not its body), that template is silently **removed from the overload set** rather than causing a hard error. `std::enable_if` weaponizes this:

```cpp
#include <type_traits>
// Only enabled when T is integral; otherwise this overload silently disappears
template <typename T,
          typename = std::enable_if_t<std::is_integral_v<T>>>   // SFINAE constraint
T half(T x) { return x / 2; }

half(10);     // OK — int is integral
// half(3.14); // this overload is removed (double isn't integral) → "no matching function"
```

SFINAE *worked* — the entire pre-C++20 standard library used it (`std::enable_if`, `void_t`, expression SFINAE) — but it was **write-only code**: cryptic, hard to compose, and the error messages (when nothing matched) were still terrible. It expressed constraints *indirectly*, as "make this overload vanish if a type expression is invalid."

### Concepts (C++20) — named, readable constraints

A **concept** is a named, reusable compile-time predicate on types. It lets you state a template's requirements *directly and by name*, the compiler *checks them at the call site*, and violations produce *readable* errors that say which requirement failed.

```cpp
#include <concepts>

template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;   // a named requirement

template <Numeric T>                          // constrain directly with the concept
T average(T a, T b) { return (a + b) / 2; }

average(4, 6);        // OK
// average("hi", "x"); // ERROR: "constraint not satisfied: Numeric<const char*> is false"
                       //        — points at the CALL, names the failed concept. Readable!
```

### Ways to apply constraints

```cpp
// 1. As a "type" in the template parameter list (cleanest):
template <std::integral T> void f(T x);

// 2. With a 'requires' clause:
template <typename T> requires std::integral<T>  void g(T x);

// 3. Abbreviated function template (C++20) — concept replaces 'auto':
void h(std::integral auto x);

// 4. A 'requires' EXPRESSION defines ad-hoc requirements (does this compile?):
template <typename T>
concept Addable = requires(T a, T b) {
    { a + b } -> std::same_as<T>;     // "a + b must be valid and yield T"
    a.size();                          // "a.size() must be valid"
};
```

> **The `requires` clause vs `requires` expression distinction** (a common point of confusion): a `requires` *clause* introduces a constraint (`template<typename T> requires SomeConcept<T>`); a `requires` *expression* (`requires(T a){ ... }`) is a compile-time boolean that's true if the listed operations are valid. You often see `requires requires` — the first is the clause, the second is an inline expression. It reads oddly but is correct.

### The standard concepts library

`<concepts>` provides foundational concepts you compose from: `std::integral`, `std::floating_point`, `std::same_as<T,U>`, `std::convertible_to<From,To>`, `std::derived_from<D,B>`, `std::equality_comparable`, `std::totally_ordered`, `std::invocable`, `std::movable`, `std::copyable`, and more. The ranges library (Part 9) is built on richer ones (`std::sortable`, `std::ranges::range`).

### Why concepts are a landmark feature

1. **Readable errors** — the single biggest practical win. A constraint failure says *which named requirement* failed, *at the call site*, instead of vomiting instantiation internals.
2. **Self-documenting interfaces** — `template <std::sortable Range>` tells a reader exactly what the function needs, far better than a comment or an `enable_if` soup.
3. **Better overload selection** — concepts have a *subsumption* ordering (a more-constrained overload is preferred over a less-constrained one), giving cleaner, more predictable overload resolution than SFINAE tricks.
4. **They replace most SFINAE** — `enable_if`/`void_t` gymnastics collapse into a named concept.

## Bad → Better → Best

**Bad** — unconstrained template; cryptic error deep in the body when misused:
```cpp
template <typename T> T smallest(T a, T b) { return a < b ? a : b; }   // requirement is implicit
```

**Better** — SFINAE constraint (works, but unreadable; legacy style):
```cpp
template <typename T, std::enable_if_t<std::totally_ordered<T>, int> = 0>
T smallest(T a, T b) { return a < b ? a : b; }
```

**Best** — concept (readable, self-documenting, great errors):
```cpp
template <std::totally_ordered T>
constexpr T smallest(const T& a, const T& b) { return a < b ? a : b; }
```

## Real-world relevance

- **The C++20 ranges library** (Part 9) is *defined* in terms of concepts (`range`, `view`, `sortable`) — they're not optional decoration but the foundation.
- **Library error messages** improved dramatically with concepts — a misused `std::sort` now says "your iterator isn't `random_access`" instead of 200 lines of `__gnu_cxx` internals.
- **Legacy codebases** are full of `enable_if`/`void_t` SFINAE; reading and migrating it to concepts is real modernization work.
- **API contracts** in modern libraries are expressed as concepts, making them part of the documented, compiler-enforced interface.

## Interview relevance

#### Easy

- What problem do concepts solve? What's the headline benefit?
- What does SFINAE stand for, and what does it do?

#### Medium

- Show three ways to constrain a template with a concept.
- What's the difference between a `requires` clause and a `requires` expression?

#### Hard

- Explain why pre-C++20 template errors pointed inside the template body rather than at the call site, how SFINAE/`enable_if` constrained templates (and why it was unreadable), and how concepts fix both the error messages and overload selection (subsumption). Write a concept for "a type that supports `+` returning the same type."

##### Output prediction question

```cpp
#include <iostream>
#include <concepts>
template <std::integral T>      void f(T)        { std::cout << "integral\n"; }
template <std::floating_point T> void f(T)        { std::cout << "floating\n"; }
template <typename T>            void f(T)        { std::cout << "generic\n"; }
int main() {
    f(42);
    f(3.14);
    f("hello");
}
```

**Expected output:**
```
integral
floating
generic
```

**Reasoning.** `f(42)`: `int` satisfies `std::integral`, so the most-constrained matching overload (`integral`) wins over the unconstrained generic one (concept subsumption: more-constrained is preferred). `f(3.14)`: `double` satisfies `std::floating_point` → `floating`. `f("hello")`: `const char*` satisfies neither numeric concept, so only the unconstrained `generic` template is viable → `generic`. **Interview tip:** when multiple constrained overloads match, the *more constrained* is preferred; an unconstrained template is the fallback — this is cleaner and more predictable than the equivalent SFINAE overload set.

---

# 71. `constexpr`, `consteval`, `constinit`

## Concept overview

### The big idea: moving computation to compile time

A central modern-C++ theme is doing work at *compile time* instead of runtime — computing constants, validating inputs, generating tables — so the program does less (or nothing) at runtime. This trades compile time for runtime speed and enables compile-time correctness checks. The keywords `constexpr`, `consteval`, and `constinit` (plus `if constexpr`) are the toolkit, and distinguishing them is a frequent interview topic.

### `constexpr` — *may* be evaluated at compile time

`constexpr` (C++11, vastly expanded since) marks a variable or function as usable in **constant expressions** — evaluable at compile time *if the inputs are compile-time constants*. A `constexpr` function called with runtime arguments simply runs at runtime; called with compile-time arguments, it runs during compilation.

```cpp
constexpr int square(int x) { return x * x; }   // CAN run at compile time

constexpr int a = square(5);     // computed at COMPILE time → a is a compile-time constant (25)
int n = readInput();
int b = square(n);               // computed at RUNTIME (n isn't a constant) — same function, fine

int arr[square(4)];              // OK: square(4) is a compile-time constant (16)
static_assert(square(3) == 9);   // compile-time check
```

`constexpr` functions grew steadily more capable: C++11 allowed only a single `return`; C++14 added loops, branches, local variables; C++17 added `if constexpr`; C++20 allowed `try`/`catch`, `new`/`delete`, `std::vector`/`std::string` in constexpr context, and virtual `constexpr` functions. A `constexpr` variable is implicitly `const`; a `constexpr` function is implicitly `inline` (Part 3 §30).

### `if constexpr` (C++17) — compile-time branching that discards a branch

This is one of the most impactful template tools. Ordinary `if` evaluates both branches' *validity* at compile time even if only one runs. `if constexpr` **discards the untaken branch entirely** — it isn't instantiated, so it need not even be valid for the given type. This replaces tag dispatch (§68) and SFINAE for many cases:

```cpp
template <typename T>
std::string describe(const T& v) {
    if constexpr (std::is_pointer_v<T>) {        // compile-time condition
        return v ? "ptr to " + describe(*v) : "null";   // this branch only instantiated for pointers
    } else if constexpr (std::is_integral_v<T>) {
        return "int " + std::to_string(v);
    } else {
        return "other";
    }
}
```

Without `if constexpr`, a plain `if (std::is_pointer_v<T>)` with `*v` inside would fail to compile for *non*-pointer `T` (because `*v` is ill-formed for an `int`), even though that branch never runs at runtime. `if constexpr` discards the dead branch, so `*v` is never instantiated for an `int`. This makes one function adapt its body to the type — generic code's bread and butter.

### `consteval` (C++20) — *must* be evaluated at compile time

`consteval` declares an **immediate function**: it can *only* be called in contexts where the result is a compile-time constant. If you try to call it with runtime arguments, it's a compile error. Use it when an operation makes sense *only* at compile time (e.g., building a value that must be known at compile time, or compile-time validation).

```cpp
consteval int factorial(int n) {                 // MUST run at compile time
    int r = 1; for (int i = 2; i <= n; ++i) r *= i; return r;
}
constexpr int f5 = factorial(5);    // OK — 120, at compile time
int n = readInput();
// int bad = factorial(n);          // ERROR: consteval can't take a runtime argument
```

> **`constexpr` vs `consteval`:** `constexpr` = "compile-time *if possible*, runtime otherwise" (flexible). `consteval` = "compile-time *always*, or it's an error" (strict). Reach for `consteval` when running at runtime would be a *bug* — e.g., a function that builds a compile-time lookup table or enforces a compile-time precondition.

### `constinit` (C++20) — guaranteed constant *initialization* (not const)

`constinit` applies to variables with static or thread storage duration and guarantees they are **constant-initialized** — initialized at compile time, with *no runtime initialization*. Crucially, it does **not** make the variable `const`; the variable can change afterward. Its purpose is to *eliminate runtime static initialization*, which both improves startup and — key — **defends against the static initialization order fiasco** (Part 4 §41): a `constinit` variable is guaranteed initialized before any dynamic initialization runs, so cross-TU ordering can't catch it uninitialized.

```cpp
constinit int counter = 0;          // guaranteed compile-time initialization; but MUTABLE
// counter = 5;                     // OK — constinit doesn't mean const

constinit Config cfg = makeConfig(); // ERROR if makeConfig() isn't a constant expression
                                     // → catches "this looked constant but isn't" at compile time
```

### The four keywords side by side

| Keyword | Meaning | Compile-time? | `const`? | Since |
|---------|---------|---------------|----------|-------|
| `const` | won't be modified | not necessarily | yes | C++98 |
| `constexpr` | usable in constant expressions | *if possible* (else runtime) | variable: yes; function: no | C++11 |
| `consteval` | immediate function | **always** (or error) | n/a (functions) | C++20 |
| `constinit` | constant initialization of a static/thread var | initialization yes | **no** | C++20 |

## Bad → Better → Best

**Bad** — runtime computation of a value that's actually constant; magic numbers:
```cpp
double circleArea(double r) { return 3.14159265358979 * r * r; }   // pi recomputed, not a constant
int table[100]; for (int i=0;i<100;++i) table[i] = i*i;            // runtime table fill
```

**Better** — `constexpr` constants and functions:
```cpp
constexpr double kPi = 3.14159265358979;
constexpr double circleArea(double r) { return kPi * r * r; }   // can be compile-time
```

**Best** — compile-time tables and validation; `if constexpr` for type-adaptive logic:
```cpp
consteval auto makeSquares() {                       // built entirely at compile time
    std::array<int, 100> t{};
    for (int i = 0; i < 100; ++i) t[i] = i * i;
    return t;
}
constexpr auto kSquares = makeSquares();             // a compile-time array — zero runtime cost
```

## Real-world relevance

- **Compile-time lookup tables** (CRC tables, sine tables, parsing tables) are generated with `constexpr`/`consteval` — zero runtime initialization, baked into `.rodata` (Part 2 §15).
- **`if constexpr`** is pervasive in modern generic libraries, replacing tag dispatch and SFINAE to write one adaptive function.
- **`constinit`** is used for globals that must avoid the static-init fiasco and runtime initialization (embedded, performance-sensitive startup).
- **Compile-time validation** (`static_assert` with `constexpr`) catches configuration errors at build time rather than in production.

## Interview relevance

#### Easy

- What's the difference between `const` and `constexpr`?
- What does `if constexpr` do that a regular `if` doesn't?

#### Medium

- When would you use `consteval` instead of `constexpr`?
- What does `constinit` guarantee, and what does it *not* guarantee?

#### Hard

- Distinguish `const`, `constexpr`, `consteval`, and `constinit` precisely (compile-time-ness, const-ness, function vs variable). Then explain why `if constexpr` lets one template function contain branches that would be ill-formed for some instantiating types, in terms of branch instantiation.

##### Output prediction question

```cpp
#include <iostream>
#include <type_traits>
template <typename T>
auto process(T x) {
    if constexpr (std::is_integral_v<T>) {
        return x * 2;                       // integral branch
    } else {
        return x + "!";                     // string-ish branch (x + "!" only valid for some T)
    }
}
int main() {
    std::cout << process(21) << ' ';
    std::cout << process(std::string("hi")) << '\n';
}
```

**Expected output:**
```
42 hi!
```

**Reasoning.** For `process(21)` (`T=int`), `is_integral_v<int>` is true, so only the *first* branch is instantiated → `21*2 = 42`; the `else` branch (`x + "!"`) is **discarded and never instantiated** for `int` (which is good, since `int + "!"` would be ill-formed). For `process(std::string("hi"))`, the condition is false, so only the `else` branch is instantiated → `"hi" + "!"` = `"hi!"`; the `x * 2` branch is discarded. **Interview tip:** with a *regular* `if`, both branches would have to compile for *both* types, and `int + "!"` / `string * 2` would break it — `if constexpr` discards the dead branch per instantiation, which is exactly why it's essential for type-adaptive templates.

---

# 72. Type Traits

## Concept overview

### Computing with types at compile time

**Type traits** (`<type_traits>`) are compile-time **metafunctions**: templates that *query* properties of types (`is_integral`, `is_pointer`, `is_polymorphic`) or *transform* types (`remove_reference`, `add_const`, `decay`). They are how generic code *inspects and manipulates types* — the type-level computation that powers concepts, `if constexpr`, SFINAE, and the STL's internal optimizations.

```cpp
#include <type_traits>
std::is_integral<int>::value;        // true  (a "value trait" — yields a bool)
std::is_integral_v<int>;             // true  (C++17 _v helper — shorter)
std::is_pointer_v<int*>;             // true
std::is_same_v<int, int>;            // true
std::remove_reference<int&>::type;   // int   (a "type trait" — yields a type)
std::remove_reference_t<int&>;       // int   (C++14 _t helper)
std::decay_t<const int&>;            // int   (strips ref + cv, array→ptr — like a by-value param)
```

The `_v` (value) and `_t` (type) suffixes (C++14/17) are convenience aliases that save the verbose `::value`/`typename ...::type`. Always prefer them.

### How traits work — specialization-based metaprogramming

A trait is "just" a class template plus partial specializations (§68). Here's `is_pointer` from first principles:

```cpp
template <typename T> struct is_pointer       { static constexpr bool value = false; };  // primary
template <typename T> struct is_pointer<T*>   { static constexpr bool value = true;  };  // for T*
// is_pointer<int>::value  → false (primary)
// is_pointer<int*>::value → true  (the T* partial specialization matches)
```

And a transformation like `remove_reference`:

```cpp
template <typename T> struct remove_reference      { using type = T; };   // primary
template <typename T> struct remove_reference<T&>  { using type = T; };   // strip lvalue ref
template <typename T> struct remove_reference<T&&> { using type = T; };   // strip rvalue ref
// remove_reference<int&>::type → int
```

That's the whole trick: **partial specialization pattern-matches the type's structure, and the matching specialization reports a `value` or defines a `type`.** This is compile-time computation over types — "template metaprogramming."

### The commonly-used traits

| Category | Examples |
|----------|----------|
| **Primary categories** | `is_integral`, `is_floating_point`, `is_pointer`, `is_array`, `is_class`, `is_enum`, `is_function` |
| **Properties** | `is_const`, `is_polymorphic`, `is_abstract`, `is_trivially_copyable`, `is_empty`, `is_final` |
| **Relationships** | `is_same<T,U>`, `is_base_of<B,D>`, `is_convertible<From,To>` |
| **Transformations** | `remove_reference`, `remove_const`, `remove_cv`, `add_pointer`, `decay`, `conditional<B,T,F>`, `common_type` |
| **Construction** | `is_constructible`, `is_default_constructible`, `is_nothrow_move_constructible` (the last drives the §38 vector-growth decision!) |

### Using traits: `static_assert`, `if constexpr`, concepts

```cpp
template <typename T>
void requireTrivial() {
    static_assert(std::is_trivially_copyable_v<T>, "T must be trivially copyable");  // compile-time check
}

template <typename T>
void store(T value) {
    if constexpr (std::is_trivially_copyable_v<T>)
        std::memcpy(buffer_, &value, sizeof(T));     // fast path for trivial types
    else
        new (buffer_) T(std::move(value));           // proper construction otherwise
}
```

Traits + `static_assert` give *compile-time contracts*; traits + `if constexpr` give *type-adaptive code*; and concepts (§70) are largely *named bundles of traits* with nicer syntax and better errors. In fact, modern code increasingly prefers **concepts** over raw traits for constraints, and `if constexpr` over trait-based tag dispatch — but the traits remain the foundation everything is built on.

> **`std::is_trivially_copyable` is more than trivia** — it's the trait that lets containers `memcpy` instead of running copy constructors element-by-element, and `std::is_nothrow_move_constructible` is what `std::vector` checks to decide whether to move or copy on reallocation (Part 4 §38). Traits aren't academic; they drive real optimization decisions in the standard library.

## Bad → Better → Best

**Bad** — runtime type checks / casts where compile-time knowledge exists:
```cpp
template <typename T>
void serialize(const T& v) {
    if (typeid(T) == typeid(int)) { /* runtime type check — wasteful, can't optimize away */ }
}
```

**Better** — compile-time traits + `if constexpr`:
```cpp
template <typename T>
void serialize(const T& v) {
    if constexpr (std::is_integral_v<T>) { /* integral path, dead branches discarded */ }
    else                                  { /* other path */ }
}
```

**Best** — concepts for constraints, traits for transformations, `static_assert` for contracts:
```cpp
template <std::integral T>                       // concept (built on is_integral)
void serializeInt(T v) {
    static_assert(sizeof(T) <= 8, "unsupported integer width");   // compile-time contract
    /* ... */
}
```

## Real-world relevance

- **The standard library uses traits everywhere internally** to pick optimal implementations (memcpy vs element copy, move vs copy on vector growth, empty-base optimization decisions).
- **Concepts (C++20) are defined in terms of traits** — `std::integral` is essentially `is_integral_v`.
- **Library authors** (Boost, Eigen, fmt) lean heavily on traits to write code that adapts to any type's capabilities.
- **`static_assert` with traits** documents and enforces type requirements at compile time across production codebases.

## Interview relevance

#### Easy

- What are type traits? Give three examples.
- What do the `_v` and `_t` suffixes mean?

#### Medium

- How is a trait like `is_pointer` or `remove_reference` implemented? (Partial specialization.)
- How do traits relate to concepts and `if constexpr`?

#### Hard

- Implement `remove_reference` and `is_pointer` from scratch using partial specialization, and explain how the compiler selects the right specialization. Then explain how `std::is_nothrow_move_constructible` drives `std::vector`'s move-vs-copy decision during reallocation (connecting to Part 4 §38).

##### Output prediction question

```cpp
#include <iostream>
#include <type_traits>
int main() {
    std::cout << std::boolalpha;
    std::cout << std::is_same_v<int, int>                              << ' ';   // (1)
    std::cout << std::is_same_v<int, const int>                        << ' ';   // (2)
    std::cout << std::is_same_v<int, std::remove_const_t<const int>>   << ' ';   // (3)
    std::cout << std::is_same_v<int&, std::remove_reference_t<int&>>   << '\n';  // (4)
}
```

**Expected output:**
```
true false true false
```

**Reasoning.** (1) `int` and `int` are the same → `true`. (2) `int` and `const int` are *different* types → `false` (cv-qualifiers are part of the type). (3) `remove_const_t<const int>` is `int`, same as `int` → `true`. (4) `remove_reference_t<int&>` is `int`, compared to `int&` — they differ → `false`. **Common mistake:** thinking `int` and `const int` are "the same" — they're distinct types to the trait. **Interview tip:** `is_same` is exact (cv- and ref-sensitive); the transformation traits (`remove_const`, `remove_reference`) strip those qualifiers, which is why you often `decay` or strip before comparing.

---

# 73. Function Objects & Lambdas

## Concept overview

### Function objects (functors)

A **function object** (or **functor**) is any object you can call like a function — a class that overloads `operator()`. Unlike a plain function, a functor can carry **state** and, because its type is known at compile time, the compiler can **inline** the call (a function *pointer* usually can't be inlined — it's an indirect call). This is *the* reason STL algorithms take functors/lambdas by template parameter rather than function pointers.

```cpp
struct Multiplier {
    int factor;                                 // STATE
    int operator()(int x) const { return x * factor; }   // callable
};
Multiplier times3{3};
times3(10);                                     // 30 — called like a function

std::vector<int> v = {1, 2, 3};
std::transform(v.begin(), v.end(), v.begin(), Multiplier{10});   // inlinable, stateful
```

### Lambdas — syntactic sugar for functors

A **lambda** (C++11) is shorthand that makes the compiler generate a unique, unnamed functor (a **closure type**) for you. `[captures](params) -> ret { body }`.

```cpp
auto add = [](int a, int b) { return a + b; };   // a closure object; 'auto' because its type is unnamed
add(2, 3);                                        // 5

int factor = 3;
auto scale = [factor](int x) { return x * factor; };   // captures 'factor' by value
```

Under the hood, `scale` is *exactly* equivalent to a generated functor like `Multiplier` above, with `factor` as a member. The lambda is pure convenience — same zero-overhead, inlinable result.

### Captures — the crucial, bug-prone part

Captures control how the lambda accesses variables from the enclosing scope. **A by-value capture copies the variable *at the point the lambda is created*** (not when it's called):

```cpp
int x = 10;
auto byValue = [x]()        { return x; };   // copies x NOW (10), frozen
auto byRef   = [&x]()       { return x; };   // refers to x; reads its CURRENT value when called
auto byAll_v = [=]()        { return x; };   // capture everything used, BY VALUE
auto byAll_r = [&]()        { return x; };   // capture everything used, BY REFERENCE
auto init    = [y = x * 2]() { return y; };  // C++14 INIT capture: create a new member 'y'
x = 99;
byValue();   // 10 — captured the old value
byRef();     // 99 — sees the updated x
```

> **The dangling-capture trap (a serious, common bug):** capturing **by reference** a variable that doesn't outlive the lambda → the lambda holds a dangling reference (Part 2 §17), and calling it later is UB. This bites hardest when a lambda is *stored* (in a `std::function`, a callback, a task queue) and outlives the scope it captured from:
> ```cpp
> std::function<int()> makeCounter() {
>     int count = 0;
>     return [&count] { return ++count; };   // BUG: count dies when makeCounter returns → dangling
> }                                           // fix: capture by VALUE [count] or [=]
> ```
> **Rule of thumb:** for lambdas that outlive the current scope (callbacks, stored tasks, async), capture **by value** (or by an `init` capture that moves/copies what you need). Capture by reference only for lambdas used *immediately and locally* (e.g., passed straight to an algorithm). Capturing `[&]` carelessly in stored lambdas is a top real-world source of use-after-free.

### `mutable`, `this`, and generic lambdas

```cpp
auto counter = [n = 0]() mutable { return ++n; };  // 'mutable' allows modifying by-value captures
counter(); counter();   // 1, 2 — the captured n persists in the closure and is modifiable

struct S {
    int data = 5;
    auto getReader() { return [this] { return data; }; }   // [this] captures the pointer (beware lifetime!)
    auto getCopy()   { return [*this] { return data; }; }  // C++17 [*this] captures a COPY of the object
};

auto generic = [](auto a, auto b) { return a + b; };   // C++14 GENERIC lambda → templated operator()
generic(1, 2);       // int
generic(1.5, 2.5);   // double — one lambda, many types (like a template)
```

A **generic lambda** (`auto` parameters) generates a *templated* `operator()` — it's a lambda that's also a template, instantiated per argument type. **Capturing `[this]`** stores a raw pointer to the enclosing object — convenient but a lifetime hazard if the lambda outlives the object; `[*this]` (C++17) captures a *copy* to avoid that.

### `std::function` — type erasure for callables

A lambda's type is *unique and unnameable*, so you can't declare a variable of "lambda type" without `auto`, and you can't store *different* lambdas in the same container. `std::function<R(Args...)>` solves this: it's a **type-erased** wrapper that can hold *any* callable matching a signature — lambdas, functors, function pointers — behind a uniform type.

```cpp
std::function<int(int)> op;          // can hold ANY int(int) callable
op = [](int x) { return x + 1; };    // a lambda
op = Multiplier{2};                  // wait — wrong signature; needs int(int): op = [](int x){return x*2;};
std::vector<std::function<void()>> callbacks;   // heterogeneous callables in one container
```

> **`std::function` is NOT zero-overhead** — and this is the key trade-off. To hold *any* callable behind one type, it uses **type erasure**: typically a heap allocation (unless the callable is small enough for its small-buffer optimization) plus a virtual-call-like indirection on every invocation. That defeats inlining. So: use a **template parameter** (or `auto`) when you know the callable type at compile time (the zero-overhead path — what STL algorithms do); use `std::function` only when you genuinely need to *store heterogeneous callables* or cross an ABI/type boundary (callbacks stored in a container, plugin interfaces). Reaching for `std::function` as a default "function type" is a common performance mistake.

### Callables compared

| | Function pointer | Functor / lambda | `std::function` | Template param |
|---|------------------|------------------|-----------------|----------------|
| Can carry state | no | **yes** | yes | yes |
| Inlinable | usually no (indirect) | **yes** | no (type-erased) | **yes** |
| Uniform/storable type | yes | no (each unique) | **yes** | no |
| Overhead | indirect call | **none** | heap + indirection | **none** |
| Use when | C API callbacks | local/algorithm use | heterogeneous storage | generic, compile-time-known |

## Bad → Better → Best

**Bad** — `std::function` as a default, by-reference capture in a stored lambda (dangling):
```cpp
std::function<int(int)> transform = [](int x) { return x * 2; };   // needless type erasure
auto makeTask() { int n = compute(); return [&n]{ return n; }; }    // dangling capture → UB
```

**Better** — template/`auto` for known callables, value capture for stored lambdas:
```cpp
template <typename F> void apply(F f, int x) { f(x); }              // zero-overhead, inlinable
auto makeTask() { int n = compute(); return [n]{ return n; }; }     // captures by value → safe
```

**Best** — pick the tool by need; `std::function` only for heterogeneous storage:
```cpp
template <std::invocable<int> F> int run(F&& f, int x) { return f(x); }   // concept-constrained generic
std::vector<std::function<void()>> handlers;   // std::function justified: store varied callbacks
handlers.push_back([state = loadState()] { use(state); });   // init capture moves state in → safe
```

## Real-world relevance

- **Every STL algorithm** (`sort`, `transform`, `find_if`, `accumulate`) takes a callable; lambdas are how you supply comparators/predicates inline (Part 9).
- **Callbacks, event handlers, async continuations, thread pool tasks** (Part 10) are stored as lambdas (often in `std::function`) — and the dangling-capture trap is a leading real-world bug in exactly these stored-lambda contexts.
- **`std::function`'s overhead** is a known performance concern; high-performance code uses templates or `function_ref`-style non-owning views instead.
- **Generic lambdas** enable concise, type-flexible callbacks and are ubiquitous in modern code.

## Interview relevance

#### Easy

- What is a function object (functor)? How does a lambda relate to it?
- What's the difference between capturing by value `[x]` and by reference `[&x]`?

#### Medium

- When does a by-value capture take its snapshot — at lambda creation or at call? Give a dangling-capture example with a stored lambda.
- What is `std::function`, and why isn't it zero-overhead?

#### Hard

- Explain what the compiler generates for a lambda (closure type + `operator()`, captures as members), why functors/lambdas inline but function pointers and `std::function` often don't, and the precise trade-off between a template callable parameter and a `std::function`. Then explain the dangling-capture bug and the rule for value-vs-reference capture in stored lambdas.

##### Output prediction question

```cpp
#include <iostream>
int main() {
    int x = 10;
    auto byValue = [x]()  { return x; };
    auto byRef   = [&x]() { return x; };
    auto counter = [n = 0]() mutable { return ++n; };
    x = 100;
    std::cout << byValue() << ' ' << byRef() << ' ';
    std::cout << counter() << counter() << counter() << '\n';
}
```

**Expected output:**
```
10 100 123
```

**Reasoning.** `byValue` captured `x` *by value at creation* — frozen at 10, so it returns `10` even though `x` later became 100. `byRef` captured by reference — it reads `x`'s *current* value (100) when called → `100`. `counter` has a `mutable` by-value capture `n` starting at 0; each call increments and returns the persistent member: `1`, `2`, `3` → printed as `123`. **Common mistake:** expecting `byValue()` to return 100 (it captured the old value), or thinking `counter` resets each call (the captured `n` persists in the closure object). **Interview tip:** by-value captures snapshot at *creation*; `mutable` lets the closure modify its own captured copy across calls.

---

# 74. Part 7 Cheat Sheet

### Templates

- A template = compile-time **code generation** (one specialized copy per type) — zero overhead, unlike Java/C# type erasure. Cost: code bloat, slow compiles, (historically) bad errors.
- Function templates **deduce** type args (same rules as `auto`); class templates get **CTAD** (C++17). **NTTPs** parameterize by value (`array<T,N>`).
- **Template definitions must be in headers** (instantiation needs the full body → ODR; templates are ODR-exempt like `inline`). This is why the STL is header-only.
- Dependent names need `typename` (types) / `template` (member templates) — two-phase lookup.

### Specialization

- **Full** specialization: dedicated impl for one type (`template<> struct X<int>`). **Partial** (class templates only): pattern-match type structure (`X<T*>`) — compile-time pattern matching.
- **Function templates can't be partially specialized** → **overload** instead. Even full function-template specialization is discouraged (Dimov/Abrahams) — prefer overloads. Tag dispatch selects impls by type property (e.g. `std::advance`).

### Variadic templates

- Parameter packs (`typename... Args`, `Args... args`); `sizeof...(args)`; pack expansion `args...`.
- Pre-C++17: head/tail recursion. **C++17 fold expressions**: `(args + ...)` etc. (4 forms; empty pack only for `&&`/`||`/`,` or with a binary init).
- Pairs with forwarding refs + `std::forward<Args>(args)...` (Part 8) → `make_unique`, `emplace`, `tuple`, `std::format`.

### Concepts (C++20) & SFINAE

- **SFINAE** (legacy): substitution failure removes an overload silently; `enable_if`/`void_t` constrain templates — powerful but write-only, terrible errors.
- **Concepts**: named, reusable type predicates. Apply via `template<Concept T>`, `requires` clause, abbreviated `Concept auto`, or `requires`-expression. **Wins:** readable errors at the call site, self-documenting interfaces, subsumption-based overload selection (more-constrained preferred). Standard: `std::integral`, `std::sortable`, `std::same_as`, …

### `constexpr` / `consteval` / `constinit`

| Keyword | Compile-time? | const? |
|---------|---------------|--------|
| `const` | not necessarily | yes |
| `constexpr` | if possible, else runtime | var: yes / fn: no |
| `consteval` | **always** (immediate fn) | n/a |
| `constinit` | initialization yes | **no** |

- **`if constexpr`** (C++17): discards the untaken branch (not instantiated) → type-adaptive bodies; replaces much tag dispatch/SFINAE. `constexpr` fn implicitly `inline`; `constexpr` var implicitly `const`. `constinit` defends against the static-init fiasco (Part 4 §41).

### Type traits

- `<type_traits>`: compile-time metafunctions to **query** (`is_integral`, `is_pointer`, `is_same`) and **transform** (`remove_reference`, `decay`, `conditional`) types. Use `_v`/`_t` helpers.
- Implemented via **partial specialization** (pattern-match type structure). Drive real library optimizations (`is_trivially_copyable` → memcpy; `is_nothrow_move_constructible` → vector move-vs-copy on growth, Part 4 §38). Use with `static_assert`, `if constexpr`; concepts are largely named trait bundles.

### Function objects & lambdas

- **Functor** = class with `operator()` (stateful, inlinable). **Lambda** = compiler-generated unnamed functor; `[captures](params){body}`.
- **Captures**: `[x]` by value (snapshot at **creation**), `[&x]` by reference (current value at call), `[=]`/`[&]` defaults, `[y=expr]` init capture (C++14), `[this]`/`[*this]`. `mutable` to modify by-value captures. Generic lambda `[](auto x)` (C++14).
- **Dangling-capture trap**: by-reference capture in a *stored*/outliving lambda → UB; capture by value for stored/async lambdas.
- **`std::function`**: type-erased callable (heap + indirection, **not** zero-overhead) — use only for heterogeneous storage / ABI boundaries; prefer template/`auto` for known callables (zero-overhead, inlinable).

### Frequently forgotten facts

- Template arg deduction never converts to reconcile conflicting args (`add(3, 4.5)` fails to deduce).
- You can't partially specialize a function template — overload instead.
- `if constexpr` discards the dead branch per instantiation (so it needn't compile for that type).
- `int` and `const int` are *different* types to `is_same`.
- By-value lambda captures snapshot at creation, not at call.
- `std::function` is not free; a template/`auto` callable is.

---

# 75. Sources & Further Reading

### Primary / authoritative

- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **T** (templates & generic programming) — T.1–T.10 (use templates, concepts), T.11–T.25 (concept usage), T.40–T.83 (template definitions, specialization, variadics), **F.50–F.52** (lambdas vs functions, capture rules), **ES.28** (lambdas for complex init).
- **cppreference.com**: `.../language/templates`, `.../language/partial_specialization`, `.../language/parameter_pack`, `.../language/fold`, `.../language/constraints` (concepts & requires), `.../language/constexpr`, `.../language/consteval`, `.../language/constinit`, `.../header/type_traits`, `.../language/lambda`, `.../utility/functional/function`.
- **Bjarne Stroustrup**, *The C++ Programming Language*, 4th ed. — templates, generic programming, the design philosophy of templates over erasure.

### Deep dives & talks

- **David Vandevoorde, Nicolai Josuttis, Douglas Gregor**, *C++ Templates: The Complete Guide*, 2nd ed. — *the* definitive reference for everything in §67–69 and §72 (the canonical source on instantiation, specialization, variadics, and trait metaprogramming).
- **Scott Meyers**, *Effective Modern C++* — Items 1–4 (template/`auto` deduction, `decltype`), 5–6 (`auto`), 23–30 (`std::move`/`std::forward`/forwarding refs — bridges to Part 8), 31–34 (lambdas and captures, the dangling-capture warnings).
- **CppCon — "Back to Basics" track**: search *"Templates" (Bob Steagall / Andreas Fertig), "Concepts," "constexpr," "Lambdas," "Type Traits and Metaprogramming."* Also Walter Brown's classic *"Modern Template Metaprogramming"* talks.
- **Andreas Fertig**, *Programming with C++20* and **cppinsights.io** — paste a lambda/template and see *exactly* what the compiler generates (the closure type, the instantiations) — invaluable for §67 and §73.
- **Compiler Explorer** (`https://godbolt.org/`): watch a `constexpr` function vanish into a compile-time constant; see a lambda inline to nothing vs `std::function`'s indirection; observe template instantiation in the symbol table (Part 1 §9 mangled names).

### Standards background (from Part 1)

- Templates, specialization, basic `constexpr`: **C++11** (variadic templates, `static_assert`, lambdas all C++11). **C++14**: relaxed `constexpr`, generic lambdas, init captures, `_t` trait aliases, variable templates. **C++17**: `if constexpr`, CTAD, fold expressions, `_v` trait aliases, `constexpr` lambdas, `[*this]` capture. **C++20**: **concepts**, `consteval`, `constinit`, constexpr `vector`/`string`/`new`, abbreviated function templates, template lambdas.

---

> **End of Part 7.** Next — **Part 8: Value Semantics Deep Dive** — the rigorous foundation under the move semantics we previewed in Part 4 §38 and the perfect forwarding we kept gesturing at in this part: **value categories** (lvalue/xvalue/prvalue), `std::move` and `std::forward` (what they *really* are — casts), **universal/forwarding references** and reference collapsing, **perfect forwarding**, **copy elision / RVO** (why returning by value is free), and the **move-semantics traps** that bite even experienced engineers. This is the part that makes the `Args&&... args` + `std::forward` pattern fully click. Say the word for Part 8.
