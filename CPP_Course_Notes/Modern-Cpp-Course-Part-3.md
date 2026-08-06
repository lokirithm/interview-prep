# Modern C++ — Complete Course Notes

# Part 3 — Functions & Namespaces

> Continues from **Part 2 — The Object Model & Values**. You now know what a variable is, where bytes live (stack/heap), and how references, pointers, and `const` behave. This part is where those ideas get *applied*: how you hand data to a function (and what it costs), how the compiler picks among same-named functions, what `inline` *actually* means (it is not what the name says), and how namespaces organize symbols — including **ADL**, the lookup rule that quietly powers `std::cout << x` and that surprises nearly everyone the first time they meet it.

---

## How to read this part

Functions are the unit of behavior; namespaces are the unit of naming. The connective tissue is **name lookup and overload resolution** — the multi-stage process by which `f(x)` in your source becomes a specific function in the binary. Most "why did it call *that* one?!" mysteries, most subtle template errors (Part 7), and a surprising number of interview traps live in that process. We build it up piece by piece:

- **§25–26** establish the function and the single most practically important decision you make constantly: *how to pass parameters* (grounded directly in Part 2's references/`const`/value semantics).
- **§27–28** cover overloading and then the *machinery* of overload resolution — the part most people use by intuition and get wrong under pressure.
- **§29 (default arguments)** and **§30 (`inline`)** each carry a famous trap: default args bind *statically* even through virtual calls, and `inline` means *ODR-exemption*, not "please inline" — connecting straight back to Part 1's One Definition Rule.
- **§31 (namespaces)** ends with **ADL/Koenig lookup**, which you cannot fully understand operators or the STL without.

> **Prerequisites we lean on:** Part 2 §17–19 (references, pointers, `const`), Part 1 §7 (translation units, internal/external linkage, the ODR). Part 8 (value categories, move, perfect forwarding) is where rvalue-reference parameters get their full treatment — here we set up the hooks.

## Table of contents (Part 3)

25. [Functions](#25-functions)
26. [Parameter Passing](#26-parameter-passing)
27. [Function Overloading](#27-function-overloading)
28. [Overload Resolution](#28-overload-resolution)
29. [Default Arguments](#29-default-arguments)
30. [Inline Functions](#30-inline-functions)
31. [Namespaces (and ADL)](#31-namespaces-and-adl)
32. [Part 3 Cheat Sheet](#32-part-3-cheat-sheet)
33. [Sources & Further Reading](#33-sources--further-reading)

---

# 25. Functions

## Concept overview

### What a function is, mechanically

A **function** is a named, reusable unit of code with a typed interface: a list of parameter types, a return type, and a body. From Part 1 you already know the runtime picture — calling a function pushes a **stack frame** (parameters, locals, return address) and returning pops it. From the type system's view, a function has a **signature**, and that signature is what the compiler, the overload-resolution machinery, and the name mangler (Part 1 §9) all operate on.

A function's **signature** is: its name, its parameter types (in order), the namespace/class it belongs to, and — for member functions — its `const`/`volatile`/ref-qualifiers. Crucially, **the return type is *not* part of the signature** for overloading purposes (we'll see why this matters in §27).

### Declaration vs definition (the function version)

Mirroring Part 1's variable rules:

```cpp
int add(int a, int b);              // DECLARATION (a "prototype"): name + signature, no body
int add(int a, int b) { return a + b; }   // DEFINITION: provides the body
```

A function may be *declared* many times (identically) across TUs — that's what headers do — but *defined* exactly once across the program unless it is `inline` or a template (§30, Part 7). This is the ODR applied to functions, and it is exactly why putting a non-`inline` function *body* in a header causes "multiple definition" linker errors (Part 1 §5/§8).

### Return types: trailing return and deduced return

Modern C++ added two ways to write return types that matter for generic code:

```cpp
// Classic
int square(int x) { return x * x; }

// Trailing return type (C++11) — return type written AFTER the parameters with ->
auto multiply(int a, int b) -> int { return a * b; }

// Why trailing return exists: the return type can DEPEND on the parameters,
// which aren't in scope in the leading position:
template <class A, class B>
auto add(A a, B b) -> decltype(a + b) { return a + b; }   // needs a, b in scope

// Deduced return type (C++14) — compiler infers it from the return statements
auto cube(int x) { return x * x * x; }   // deduced: int
```

> **When you actually need these:** trailing return types are essential when the return type is computed from the parameter types (template metaprogramming, Part 7). `auto` return deduction is convenient but be careful — all `return` statements must deduce to the *same* type, and a function with `auto` return can't be *declared* in a header and *defined* in a `.cpp` (the caller needs the body to know the type). For public APIs, spelling the return type explicitly is often clearer.

### `[[nodiscard]]`, `noexcept`, and other function annotations (preview)

Modern function declarations carry attributes that document and enforce intent:

```cpp
[[nodiscard]] int compute();   // C++17: warn if the caller ignores the return value
void cleanup() noexcept;       // C++11: promises not to throw (Part 11) — enables optimizations
constexpr int twice(int x) { return 2 * x; }   // usable at compile time (Part 7)
```

`[[nodiscard]]` is genuinely valuable: it turns "I forgot to check the error code / use the result" into a warning. `noexcept` is both a promise and an optimization enabler (move operations and containers behave differently for `noexcept` types — Part 8). We give each full treatment later; flag them now so you recognize them.

### `main` is special

`main` is the program entry point and has unusual rules: it can't be overloaded, can't be called recursively (in standard C++), can't be `inline`/`static`/`constexpr`, and if you fall off the end without a `return`, it implicitly `return 0;` (the *only* function with that courtesy). Its signature is `int main()` or `int main(int argc, char* argv[])`.

## Real-world relevance

- **Function signatures are your API contract** — every header you publish (Part 1 §6) is essentially a list of function declarations clients compile against.
- **`[[nodiscard]]`** on factory functions and error-returning APIs (`std::expected`, Part 11) prevents whole classes of "ignored result" bugs in production.
- **Trailing return / `decltype`** is the backbone of generic library code (the STL, Boost) where return types are computed.

## Interview relevance

#### Easy

- What's the difference between a function declaration and a definition?
- Is the return type part of a function's signature?

#### Medium

- Why does trailing return type (`auto f() -> T`) exist? Give a case where you *need* it.
- What does `[[nodiscard]]` do and when would you use it?

#### Hard

- A function with `auto`-deduced return type is declared in a header and defined in a `.cpp`. Explain why callers in other translation units fail to compile, in terms of what the caller needs to know.

##### Output prediction question

```cpp
#include <iostream>
auto pick(bool b) {
    if (b) return 1;
    else   return 2;       // both returns are int — OK
}
int main() { std::cout << pick(true) << pick(false) << '\n'; }
```

**Expected output:**
```
12
```

**Reasoning.** `auto` return deduction succeeds because both `return` statements yield `int` — they agree, so the deduced return type is `int`. `pick(true)` → 1, `pick(false)` → 2 → `12`. **Trap variant:** if one branch returned `1` and another returned `1.5`, deduction would **fail to compile** ("inconsistent deduction for auto return type"), because `auto` return requires all returns to deduce to the *same* type. **Interview tip:** unlike a function with an explicit return type (which would convert `1.5` to `1`), `auto` return does not pick a "common type" — it demands agreement.

---

# 26. Parameter Passing

## Concept overview

This is the decision you make for *every parameter of every function you write*, and getting it right is one of the clearest markers of a C++ engineer versus a C++ user. It's entirely built on Part 2: a parameter is just a variable, and how you declare it controls whether the caller's object is **copied**, **aliased**, or **consumed**.

### The mechanisms

```cpp
void byValue(std::string s);          // COPY: s is the function's own copy of the argument
void byRef(std::string& s);           // ALIAS: s refers to the caller's object (can modify it)
void byConstRef(const std::string& s);// READ-ONLY ALIAS: no copy, can't modify (binds temporaries!)
void byPointer(std::string* s);       // ADDRESS: nullable alias; caller writes &arg or nullptr
void bySink(std::string&& s);         // CONSUME: takes an rvalue, intends to move from it (Part 8)
```

What each *costs* and *means*:

| Mechanism | Copies the argument? | Can modify caller's object? | Can take a temporary/literal? | Can be null? |
|-----------|:---:|:---:|:---:|:---:|
| by value `T` | **yes** (or moved, Part 8) | no (only its own copy) | yes | n/a |
| by ref `T&` | no | **yes** | **no** (lvalue only) | no |
| by const ref `const T&` | no | no | **yes** (lifetime-extended) | no |
| by pointer `T*` | no | yes | via `&temp` (careful) | **yes** |
| by rvalue ref `T&&` | no | yes (about to move) | yes (rvalues only) | no |

> **The `const T&` superpower (from Part 2 §17):** a `const&` parameter copies nothing *and* binds to temporaries/literals. `byConstRef("hello")` materializes a temporary `std::string`, binds the reference to it, and the temporary lives for the whole call. This is *the* default way to pass any non-trivial read-only argument.

### The modern decision matrix

This is the practical heart of the chapter — internalize it. Guidance distilled from the C++ Core Guidelines and Herb Sutter:

| Your intent | Pass as | Why |
|-------------|---------|-----|
| **Read-only**, cheap to copy (`int`, `double`, small POD, a pointer, `string_view`, `span`) | **by value** `T` | copying is trivial; avoids indirection; lets the optimizer keep it in a register |
| **Read-only**, expensive to copy (`std::string`, `std::vector`, big class) | **by `const T&`** | zero copy, binds temporaries, can't mutate |
| **Modify the caller's object** in place (in/out) | **by `T&`** | the caller sees the change; no copy |
| **Take ownership / keep your own copy** ("sink") | **by value `T`** then `std::move` it where you store it | one copy from lvalues, one *move* from rvalues — optimal (Part 8) |
| **Optional** input (may be absent) | **`T*`** or **`std::optional<T>`** / `optional<const T&>`-style | null/absent is expressible |
| **Output only** | **return by value** | RVO makes it free (Part 8); clearer than out-params |
| **Forward to another function** (generic) | **`T&&`** (forwarding reference) | preserves value category — perfect forwarding (Part 8) |

> **"For small, cheap types, by value beats by `const&`."** Passing an `int` by `const int&` adds a pointer indirection and defeats register allocation for *no* benefit. The rough rule of thumb: if a type is ≤ 2 words and trivially copyable, pass by value. `std::string_view` and `std::span` (Part 2) are *designed* to be passed by value — they're already just a pointer + length "borrow."

### The "sink" idiom explained (preview of Part 8)

When a function needs to *keep* a copy of its argument (e.g., a setter that stores the value), the modern pattern is **take by value, then move**:

```cpp
class Widget {
    std::string name_;
public:
    void setName(std::string name) {        // take by VALUE
        name_ = std::move(name);            // MOVE it into the member (Part 8)
    }
};

Widget w;
std::string n = "hello";
w.setName(n);                 // n is an lvalue → ONE copy into the parameter, then a cheap move
w.setName("hello");           // rvalue → constructed directly into the parameter, then a cheap move
w.setName(std::move(n));      // rvalue → MOVE into the parameter, then a cheap move (zero copies)
```

This single overload handles lvalues (one copy) and rvalues (zero copies) optimally. The older alternative — writing both `const std::string&` and `std::string&&` overloads — is twice the code for the same effect. (Full mechanics in Part 8; recognize the pattern now.)

## Bad → Better → Best

**Bad** — pass a big object by value for read-only use (gratuitous copy), and use an out-parameter pointer for the result:
```cpp
void describe(std::vector<int> data, std::string* out) {   // copies the whole vector!
    *out = "size=" + std::to_string(data.size());          // out could be null → crash
}
```

**Better** — `const&` for read-only input, return the result by value:
```cpp
std::string describe(const std::vector<int>& data) {       // no copy, no null risk
    return "size=" + std::to_string(data.size());          // RVO: the returned string is free
}
```

**Best** — match each parameter to intent; sink-by-value where you store:
```cpp
class Report {
    std::string title_;
public:
    void setTitle(std::string t) { title_ = std::move(t); }            // sink
    std::string summarize(const std::vector<int>& data) const;        // read-only in, value out
};
```

## Real-world relevance

- **Accidental copies** of large containers passed by value are a top *silent* performance bug in real codebases — profilers (Part 11) routinely reveal a hot function copying a vector on every call because someone forgot the `&`.
- **`const&` parameters** are the overwhelming default across the STL and every serious library.
- **Sink-by-value-then-move** is the idiom in every modern setter, constructor, and `emplace`/`push` (Part 9).
- **Out-parameters via pointer** persist in C-style APIs and performance code; modern C++ prefers return-by-value (RVO) or `std::tuple`/structured bindings for multiple returns.

## Interview relevance

#### Easy

- When do you pass by `const&` versus by value?
- Why can a `const&` parameter accept a literal like `"hello"` but a `T&` parameter cannot?

#### Medium

- Give the decision matrix for passing a parameter that is (a) read-only and large, (b) modified in place, (c) stored as a copy, (d) optional.
- Why is passing an `int` by `const int&` usually worse than by value?

#### Hard

- Explain the "take by value, then move" sink idiom. Show how it optimally handles both lvalue and rvalue arguments, and compare it to writing separate `const T&` and `T&&` overloads.

##### Output prediction question

```cpp
#include <iostream>
void byValue(int x)        { x = 100; }
void byRef(int& x)         { x = 200; }
void byPtr(int* x)         { *x = 300; }
int main() {
    int a = 1, b = 2, c = 3;
    byValue(a);
    byRef(b);
    byPtr(&c);
    std::cout << a << ' ' << b << ' ' << c << '\n';
}
```

**Expected output:**
```
1 200 300
```

**Reasoning.** `byValue` modifies its *own copy* of `a` → caller's `a` unchanged (1). `byRef` aliases `b` → assignment writes through to the caller (200). `byPtr` dereferences the address of `c` and writes (300). **Common mistake:** thinking `byValue` changes `a`. **Interview tip:** this is the cleanest demonstration of the copy-vs-alias distinction from Part 2 — by value gives the function a private copy; references and pointers give it access to the original.

---

# 27. Function Overloading

## Concept overview

### What overloading is and why it exists

**Overloading** lets multiple functions share one name, distinguished by their parameter lists. The motivation is *conceptual unity*: `print(int)`, `print(double)`, and `print(const std::string&)` all *do the same thing* (print), so forcing the caller to remember `printInt`, `printDouble`, `printString` is needless friction. Overloading lets the *name* express the operation and the *arguments* select the implementation.

```cpp
void print(int n)                 { std::cout << "int: " << n; }
void print(double d)              { std::cout << "double: " << d; }
void print(const std::string& s)  { std::cout << "string: " << s; }

print(42);        // calls print(int)
print(3.14);      // calls print(double)
print("hello");   // calls print(const std::string&)  (after a user-defined conversion)
```

This is *the* feature that name mangling (Part 1 §9) exists to support — each overload gets a distinct mangled symbol (`_Z5printi`, `_Z5printd`, ...) so the linker can tell them apart.

### What you CAN overload on

Overloads must differ in their **parameter list** — number of parameters, or their types:

```cpp
void f(int);
void f(int, int);          // OK: different arity
void f(double);            // OK: different type
void f(int*);
void f(const int*);        // OK: low-level const differs (pointer-to-const vs pointer-to-non-const)
void f(int&);
void f(const int&);        // OK: const reference differs from non-const reference
```

### What you CANNOT overload on (the traps)

These are guaranteed interview material because they violate naive intuition:

**1. Return type alone.** The return type is *not* part of the signature (§25):
```cpp
int    g();
double g();   // ERROR: redefinition — differs only in return type
```
*Why:* at a call site like `g();` (result discarded) or `auto x = g();`, the compiler would have no way to choose. Overload selection happens *before* the result is used, so the return type can't drive it.

**2. Top-level `const` on a by-value parameter.** Top-level `const` is ignored when forming the signature:
```cpp
void h(int);
void h(const int);   // ERROR: same function! Top-level const on a value param is ignored.
                     // (The caller can't tell the difference — both get a copy.)
```
But **low-level** const (on the pointee/referent) *does* distinguish, as shown above. The mnemonic: const that the *caller* can observe (pointer-to-const, const-reference) counts; const that only affects the function's *private copy* doesn't.

**3. Pass-by-value vs pass-by-reference of the same type** (creates ambiguity, not an error at declaration):
```cpp
void k(int);
void k(int&);   // both declarable, but k(someInt) is AMBIGUOUS — neither is "better"
```

### Overloading and member function `const`/ref-qualifiers (preview of Part 4)

Member functions can overload on the `const`-ness of the object:
```cpp
class Buf {
    char* data_;
public:
    char&       at(size_t i)       { return data_[i]; }   // called on non-const Buf
    const char& at(size_t i) const { return data_[i]; }   // called on const Buf
};
```
This `const`/non-`const` pair is everywhere in the STL (e.g., `vector::operator[]`). Member functions can even overload on the *value category* of the object (`&` and `&&` ref-qualifiers) — full treatment in Part 4/8.

## Real-world relevance

- **The entire STL leans on overloading** — `std::to_string`, `std::abs`, `std::max`, stream `operator<<`, and the const/non-const accessor pairs in every container.
- **API ergonomics**: a well-overloaded `connect(...)` or `parse(...)` lets callers pass whatever they have without name juggling.
- **The const/non-const accessor idiom** is how containers return mutable references from mutable containers and const references from const ones — a pattern you'll write constantly.

## Interview relevance

#### Easy

- What is function overloading and what must overloads differ in?
- Can you overload functions that differ only in return type?

#### Medium

- Why does top-level `const` on a value parameter *not* create a distinct overload, while `const` on a pointer's pointee does?
- Show the const/non-const member accessor pattern and explain when each is selected.

#### Hard

- Explain precisely why return type can't participate in overload resolution, referencing what the compiler knows (and doesn't) at the call site. Then explain why low-level const distinguishes overloads but top-level const does not, from the caller's observable perspective.

##### Output prediction question

```cpp
#include <iostream>
void f(int)         { std::cout << "int\n"; }
void f(const char*) { std::cout << "cstr\n"; }
void f(bool)        { std::cout << "bool\n"; }
int main() {
    f(0);
    f("hi");
    f('a');
}
```

**Expected output:**
```
int
cstr
int
```

**Reasoning.** `f(0)`: `0` is an `int` → exact match `f(int)`. `f("hi")`: a string literal is `const char[3]`, which decays (Part 2 §20) to `const char*` → exact match `f(const char*)`. `f('a')`: `'a'` is a `char`; there's no `f(char)`, so among the candidates `char`→`int` is an *integral promotion* (rank: promotion) while `char`→`bool` is a *boolean conversion* (rank: standard conversion, worse). Promotion beats conversion → `f(int)` wins. **Common mistake:** expecting `f('a')` to call `f(bool)`. **Interview tip:** this previews §28 — the winner is decided by *ranking the conversion sequences*, and promotion outranks conversion.

---

# 28. Overload Resolution

## Concept overview

This is the algorithm the compiler runs to turn a call `f(args)` into a specific function. Most engineers use it by intuition; understanding it explicitly is what lets you *predict* surprising calls, *diagnose* "ambiguous call" and "no matching function" errors, and *reason* about template-vs-non-template selection (Part 7). It's a top-tier interview topic precisely because it's invisible until it bites.

### The four-step process

```
   Call: f(args)
        │
        ▼
 ┌──────────────────────────────────────────────────────────────┐
 │ 1. NAME LOOKUP: find all functions named f that are visible    │
 │    (ordinary scope lookup + ADL, §31). → the "candidate set"   │
 ├──────────────────────────────────────────────────────────────┤
 │ 2. VIABLE FUNCTIONS: keep only candidates that COULD be called │
 │    with these args (right arity counting defaults; each arg    │
 │    has a valid implicit conversion to the parameter type).     │
 ├──────────────────────────────────────────────────────────────┤
 │ 3. BEST VIABLE FUNCTION: rank each viable function by the      │
 │    QUALITY of its argument→parameter conversion sequences.     │
 │    One must be strictly better than all others on at least one │
 │    argument and not worse on any.                              │
 ├──────────────────────────────────────────────────────────────┤
 │ 4. RESULT: exactly one best → call it. Zero viable → "no       │
 │    matching function". Tie → "ambiguous call". (Both are       │
 │    COMPILE errors, not runtime.)                               │
 └──────────────────────────────────────────────────────────────┘
```

### The conversion ranking (the heart of step 3)

When comparing how well an argument matches a parameter, conversions are ranked from best to worst. **Better-ranked conversions win.**

| Rank | Category | Examples |
|------|----------|----------|
| 1 (best) | **Exact match** | identity; lvalue→rvalue; array→pointer decay; function→pointer; adding top-level `const` |
| 2 | **Promotion** | `char`/`short`→`int`; `float`→`double`; `bool`→`int`; unscoped enum→`int` |
| 3 | **Standard conversion** | `int`→`double`; `double`→`int`; `Derived*`→`Base*`; anything→`bool`; `int`→`unsigned` |
| 4 | **User-defined conversion** | via a converting constructor or conversion operator (one allowed) |
| 5 (worst) | **Ellipsis** `...` | matches anything; always the last resort |

So in `f('a')` from §27: `char`→`int` is a *promotion* (rank 2), `char`→`bool` is a *standard conversion* (rank 3). Rank 2 beats rank 3 → `f(int)`.

> **Key rule:** a *promotion* always beats a *conversion*. And a non-template function beats a template function when the conversion sequences are otherwise equally good (Part 7). And a more-specialized template beats a less-specialized one (partial ordering, Part 7).

### Ambiguity — when no single best exists

If two candidates each win on a *different* argument (so neither dominates), or both require an equally-ranked conversion, the call is **ambiguous**:

```cpp
void f(int, double);
void f(double, int);
f(1, 1);   // AMBIGUOUS:
           // candidate 1: arg2 int→double (conversion);  candidate 2: arg1 int→double (conversion)
           // each is "better" on one arg, neither dominates → error
```

```cpp
void g(long);
void g(double);
g(5);      // AMBIGUOUS: int→long and int→double are BOTH rank-3 standard conversions; tie → error
```

The fix is usually an explicit cast (`g(5L)` or `g(5.0)`) or adding an exact-match overload (`g(int)`).

### A complete worked example

```cpp
void show(int);        // (1)
void show(double);     // (2)
void show(long);       // (3)

show(42);     // arg is int → (1) is EXACT match (rank 1); (2),(3) need conversions. → (1)
show(42L);    // arg is long → (3) is exact; others need conversion. → (3)
show(42.0);   // arg is double → (2) is exact. → (2)
show(42.0f);  // arg is float → float→double is PROMOTION (rank 2); float→int and float→long are
              //   conversions (rank 3). Promotion wins → (2) show(double).
show('a');    // char → int is promotion (rank 2) to (1); char→double/long are conversions.
              //   → (1) show(int).
```

> **How to *answer* an overload-resolution question in an interview:** (1) list the visible candidates, (2) for each, name the conversion each argument needs and its rank, (3) pick the candidate whose conversions are no worse on every arg and strictly better on at least one. If two tie → ambiguous. Saying this *process out loud* is what demonstrates mastery, not just guessing the winner.

## Real-world relevance

- **"Ambiguous call" and "no matching function for call to..."** are among the most common compiler errors in real C++ work; knowing the four steps turns a wall of template-spew into a diagnosable problem.
- **Library design** hinges on overload sets: the STL carefully arranges overloads so the "right" one wins (e.g., `std::vector`'s `(count, value)` vs `(iterator, iterator)` constructors — a famous historical ambiguity that needed SFINAE/concepts to fix, Part 7).
- **Implicit-conversion surprises** (a stray converting constructor pulling an unexpected overload in) are a real source of bugs — which is why `explicit` (Part 4) exists.

## Interview relevance

#### Easy

- What are the steps of overload resolution at a high level?
- Rank these conversions: exact match, promotion, standard conversion, user-defined conversion.

#### Medium

- Why does `f('a')` call `f(int)` rather than `f(bool)` when both exist? (Promotion vs conversion.)
- Construct a call that is ambiguous and explain why no single overload dominates.

#### Hard

- Walk through, step by step, how the compiler resolves `show(42.0f)` given overloads `show(int)`, `show(double)`, `show(long)`. Name each conversion and its rank, and state the rule that breaks the tie.

##### Output prediction question

```cpp
#include <iostream>
struct S { S(int) { std::cout << "S(int)\n"; } };   // converting constructor (implicit!)
void use(S)   { std::cout << "use(S)\n"; }
void use(double) { std::cout << "use(double)\n"; }
int main() {
    use(5);     // which overload?
}
```

**Expected output:**
```
use(double)
```

**Reasoning.** Candidates: `use(S)` and `use(double)`. For the argument `5` (an `int`): matching `use(double)` needs `int`→`double`, a **standard conversion** (rank 3). Matching `use(S)` needs `int`→`S` via the converting constructor `S(int)`, a **user-defined conversion** (rank 4). Rank 3 beats rank 4, so `use(double)` wins. **Common mistake:** assuming the exact-looking `S(int)` constructor makes `use(S)` preferred — but *any* standard conversion outranks *any* user-defined conversion. **Interview tip:** this is also the motivation for marking single-argument constructors `explicit` (Part 4) — to stop them from silently participating in overload resolution like this.

---

# 29. Default Arguments

## Concept overview

### What they are and why they exist

A **default argument** lets the caller omit trailing arguments, which then take a specified value. The motivation is API ergonomics: one function can serve many call patterns without a forest of overloads.

```cpp
void connect(const std::string& host, int port = 443, int timeout = 30) { /* ... */ }

connect("example.com");              // port=443, timeout=30
connect("example.com", 8080);        // timeout=30
connect("example.com", 8080, 5);     // all explicit
```

### The rules (each with a reason)

**1. Only *trailing* parameters can have defaults.** Once a parameter has a default, all parameters to its right must too:
```cpp
void f(int a, int b = 2, int c = 3);   // OK
void g(int a = 1, int b);              // ERROR: can't have a defaulted param before a non-defaulted
```
*Why:* arguments are matched left-to-right positionally; you can't "skip" a middle argument.

**2. The default is specified *once*, typically in the declaration (header), not the definition.** A common pattern and a common error:
```cpp
// widget.hpp
void resize(int w, int h = 100);   // default lives in the header (visible to callers)
// widget.cpp
void resize(int w, int h) { /* ... */ }   // do NOT repeat the default here
```
*Why:* the default must be visible at the *call site* to be applied, so it belongs in the declaration callers see. Repeating it in both header and source is a compile error ("redefinition of default argument").

**3. Defaults are evaluated at the *call site*, each call.** A default like `= getNext()` calls `getNext()` on every call that omits the argument — not once.

### The big trap: default arguments + virtual functions

This is one of the most famous "predict the output" interview questions, and it exposes a deep truth: **default arguments are resolved using the *static* type, but the virtual function dispatched is chosen by the *dynamic* type.** They use different binding times.

```cpp
struct Base {
    virtual void greet(int n = 1) { std::cout << "Base " << n << '\n'; }
};
struct Derived : Base {
    void greet(int n = 2) override { std::cout << "Derived " << n << '\n'; }
};

Base* p = new Derived;
p->greet();   // prints "Derived 1"  — NOT "Derived 2"!
```

Walk through why:
- The call `p->greet()` is *virtual*, so the **body** that runs is chosen by `p`'s dynamic type (`Derived`) → `Derived::greet`.
- But the **default argument** `n` is filled in by the compiler at the call site using `p`'s *static* type (`Base*`) → it uses `Base`'s default `n = 1`.
- Result: `Derived`'s body runs with `Base`'s default → `"Derived 1"`. A genuinely confusing mismatch.

> **The lesson and the rule:** never give a virtual function a default argument that differs across the hierarchy — it produces exactly this surprise. The Core Guidelines say: avoid default arguments on virtual functions entirely. The deeper principle: **default arguments are a static, compile-time, caller-side substitution; virtual dispatch is a dynamic, runtime, callee-side decision.** They don't interact the way intuition expects.

### Default arguments vs overloading

Often you can achieve the same effect either way:
```cpp
// With defaults:
void log(const std::string& msg, int level = 0);
// With overloads:
void log(const std::string& msg)            { log(msg, 0); }
void log(const std::string& msg, int level);
```
Defaults are more concise but: they bake the default into the caller (changing it requires recompiling callers), they can't express "different *behavior* for the omitted case" as cleanly, and they have the virtual-function trap. Overloads are more flexible but more verbose. Prefer defaults for simple value defaults; prefer overloads when the omitted case needs distinct logic.

## Bad → Better → Best

**Bad** — default on a virtual function (the trap), and default duplicated in header + source:
```cpp
// shape.hpp
struct Shape { virtual void draw(int layer = 0); };
// shape.cpp
void Shape::draw(int layer = 0) { /* ... */ }   // ERROR: redefinition of default; also a trap
```

**Better** — default only in the declaration, not on a virtual:
```cpp
// shape.hpp
struct Shape { virtual void draw(int layer); };   // no default on the virtual
void render(const Shape& s, int layer = 0);       // default on a free function instead
// shape.cpp
void Shape::draw(int layer) { /* ... */ }
```

**Best** — explicit, no surprises; overload when the default case differs in behavior:
```cpp
void render(const Shape& s);                 // common case
void render(const Shape& s, int layer);      // explicit layer
```

## Real-world relevance

- **Defaults are ubiquitous** in configuration-style APIs (constructors with optional settings, `std::vector`'s allocator parameter, stream formatting).
- **The virtual + default-arg bug** has shipped in real production code and is a staple of code-review checklists and static analyzers (clang-tidy flags it).
- **ABI consideration**: because defaults are baked into callers, changing a default argument in a shared library does *not* affect already-compiled clients — a subtle versioning gotcha tied to Part 1's linking model.

## Interview relevance

#### Easy

- Where should a default argument be specified — declaration or definition? Why?
- Can a non-trailing parameter have a default? Why not?

#### Medium

- When would you prefer overloading over default arguments?
- Are default arguments evaluated once or on every call? Demonstrate with `= getNext()`.

#### Hard

- Explain the virtual-function + default-argument trap. State precisely which part uses the static type and which uses the dynamic type, and give the rule that avoids the problem.

##### Output prediction question

```cpp
#include <iostream>
struct Animal {
    virtual void speak(std::string s = "Animal") { std::cout << s << '\n'; }
};
struct Dog : Animal {
    void speak(std::string s = "Dog") override { std::cout << s << "!\n"; }
};
int main() {
    Animal* a = new Dog;
    a->speak();
    Dog d;
    d.speak();
    delete a;
}
```

**Expected output:**
```
Animal!
Dog!
```

**Reasoning.** For `a->speak()`: `a` is statically `Animal*`, so the default argument is taken from `Animal::speak` → `"Animal"`. But dispatch is virtual on the dynamic type `Dog`, so `Dog::speak`'s **body** runs (appends `"!"`) → `"Animal!"`. For `d.speak()`: `d`'s static type is `Dog`, so the default `"Dog"` is used, and `Dog::speak` runs → `"Dog!"`. **Common mistake:** predicting `"Dog!"` for the first call. **Interview tip:** "default argument from static type, body from dynamic type" — say it explicitly.

---

# 30. Inline Functions

## Concept overview

### The single most misunderstood keyword in C++

`inline` does **not** mean "please copy this function's body into the call site." That meaning is *historical and advisory only* — modern compilers decide inlining (the optimization) entirely on their own cost models, and routinely inline functions *not* marked `inline` and *don't* inline functions that are. **What `inline` actually means today is: "this entity may be defined in multiple translation units, and all definitions must be identical — the linker should merge them into one."** It is an **exemption from the One Definition Rule** (Part 1 §7).

This reframing explains everything confusing about `inline`.

### Why `inline` exists — the header problem it solves

Recall from Part 1 §5/§7: a non-`inline` function *defined* in a header included by multiple `.cpp` files produces a "multiple definition" **linker** error, because each translation unit gets its own copy and the linker sees duplicates. But sometimes you *want* the definition in the header — for tiny functions you want available everywhere, and especially for member functions defined inside a class.

`inline` is the escape hatch: it tells the linker "yes, you'll see this definition in many object files; that's intentional; pick one, they're all identical."

```cpp
// math.hpp
inline int add(int a, int b) { return a + b; }   // OK in a header, included by ANY number of TUs
```

Without `inline`, this would be a multiple-definition error the moment two `.cpp` files include `math.hpp`. *With* `inline`, the linker merges the copies. **That** is the function `inline` performs.

### The implicit `inline` cases

Some things are `inline` automatically, which is why you've used the behavior without the keyword:
- **Member functions defined inside the class body** are implicitly `inline`:
  ```cpp
  struct Point {
      int x, y;
      int sum() const { return x + y; }   // implicitly inline — that's why it's legal in a header
  };
  ```
- **`constexpr` functions** are implicitly `inline`.
- **Templates** are effectively ODR-exempt in the same spirit (they must be in headers, Part 7).

This is why class definitions full of member-function bodies live happily in headers included everywhere: those bodies are implicitly `inline`, hence ODR-exempt.

### `inline` variables (C++17) — solving the header-global problem

Before C++17, you could not define a global *variable* in a header (it would violate the ODR across TUs, just like functions). You needed the `extern`-in-header / define-in-one-`.cpp` dance (Part 2 §13 / Part 1 §7). C++17 added **`inline` variables**, applying the same ODR-exemption to variables:

```cpp
// config.hpp  (header-only, no .cpp needed)
inline int g_maxConnections = 100;          // ONE shared definition across all TUs
struct Registry {
    static inline int counter = 0;          // inline static member — define IN the header!
};
```

This is a big deal for **header-only libraries** (Boost-style, single-header releases): you can now put global state and `static` data members entirely in headers without a separate source file. Before C++17, `static` data members *required* an out-of-class definition in some `.cpp`; `inline static` removes that.

### The advisory (optimization) meaning, in proportion

Marking a function `inline` *does* still weakly hint to the optimizer, but:
- Compilers inline based on size, call frequency, and `-O` level — not the keyword.
- `[[gnu::always_inline]]` / `__forceinline` are the *real* "force it" knobs (rarely needed).
- Over-inlining bloats code size, hurts instruction cache, and can *slow* a program — which is exactly why you should let the compiler decide.

> **The interview-grade summary:** "`inline` is primarily a *linkage* directive (ODR exemption allowing a definition in multiple TUs), and only secondarily and weakly an *optimization* hint that modern compilers largely ignore in favor of their own analysis." If you can say that, you've separated yourself from everyone who thinks `inline` means "go fast."

## Bad → Better → Best

**Bad** — believing `inline` forces inlining; sprinkling it for "speed":
```cpp
inline void hugeFunction() { /* 500 lines */ }   // compiler won't inline this anyway;
                                                  // the keyword just permits multi-TU definition
```

**Better** — use `inline` for its real purpose: small functions you want defined in a header:
```cpp
// in a header:
inline bool isPowerOfTwo(unsigned x) { return x && !(x & (x - 1)); }
```

**Best** — let the compiler optimize; use `inline`/`inline static` for header-only definitions and shared header globals; reach for `[[gnu::always_inline]]` only with profiling evidence:
```cpp
// header-only utility + shared config, no .cpp required:
inline constexpr double kPi = 3.14159265358979;        // inline (implicitly via constexpr too)
inline std::string& globalLog() { static std::string s; return s; }
```

## Real-world relevance

- **Header-only libraries** (fmt before its compiled mode, nlohmann/json, many Boost components) depend entirely on `inline`/templates to be includable everywhere without link errors.
- **`inline static` data members (C++17)** dramatically simplified library code by killing the out-of-class definition boilerplate.
- **Misusing `inline` for speed** is a classic junior mistake; senior engineers reach for the profiler (Part 11) and `[[likely]]`/PGO instead.

## Interview relevance

#### Easy

- What does `inline` *actually* mean in modern C++?
- Why are member functions defined inside the class body allowed in headers without `inline`?

#### Medium

- How does `inline` relate to the One Definition Rule? What linker error does it prevent?
- What problem do C++17 `inline` variables solve for header-only libraries?

#### Hard

- "`inline` is a linkage directive, not an optimization command." Defend this with the ODR mechanism and explain what *actually* drives the compiler's inlining decisions, and how you'd genuinely force inlining when measurement justifies it.

##### Output prediction question

```cpp
// header.hpp
#pragma once
inline int counter() { static int n = 0; return ++n; }   // inline function with a static local

// a.cpp
#include "header.hpp"
int fromA() { return counter(); }

// b.cpp
#include "header.hpp"
int fromB() { return counter(); }

// main.cpp
#include <iostream>
int fromA(); int fromB();
int main() {
    std::cout << fromA() << fromB() << fromA() << '\n';
}
```

**Expected output:**
```
123
```

**Reasoning.** Because `counter` is `inline`, all three TUs share **one** merged definition (ODR exemption), and therefore **one** `static int n` — not three. So the calls increment the *same* counter: `fromA()`→1, `fromB()`→2, `fromA()`→3 → `123`. **The subtle point:** an `inline` function's `static` local is shared across all TUs (the standard guarantees one entity). **Common mistake:** thinking each TU gets its own `n` (predicting `112` or similar). **Interview tip:** this demonstrates that `inline` is about *one shared definition*, which is precisely the linkage meaning — and why header-only counters/loggers work.

---

# 31. Namespaces (and ADL)

## Concept overview

### Why namespaces exist

In a large program (or when combining libraries), two pieces of code may legitimately want the same name — `Logger`, `init`, `Vector`. Without a partitioning mechanism, these collide at link time (Part 1: external-linkage names must be unique). **Namespaces** provide hierarchical name partitioning, so `audio::Buffer` and `graphics::Buffer` coexist peacefully.

```cpp
namespace audio    { struct Buffer { /* ... */ }; }
namespace graphics { struct Buffer { /* ... */ }; }

audio::Buffer    ab;     // fully qualified
graphics::Buffer gb;
```

This is the macro-scale version of the internal/external linkage story from Part 1 — namespaces organize the *external* names; anonymous namespaces (below) hide names from other TUs entirely.

### Using namespaces: qualification, `using`-declarations, `using`-directives

```cpp
namespace longlib { void doThing(); int value = 42; }

longlib::doThing();              // (a) full qualification — always unambiguous, sometimes verbose

using longlib::doThing;          // (b) using-DECLARATION: bring ONE name into scope
doThing();                       // now usable unqualified

using namespace longlib;         // (c) using-DIRECTIVE: bring EVERYTHING into scope
value;                           // now usable unqualified — convenient but pollutes
```

> **The cardinal rule: never put `using namespace X;` (a using-directive) in a header.** A header is `#include`d into every TU that uses it (Part 1 §6); a `using namespace std;` in a header silently dumps the *entire* `std` namespace into every file that transitively includes it, causing surprising ambiguities and collisions far from the header. In a `.cpp` (especially function-local), it's tolerable; in a header it's a defect. Using-*declarations* (one name) are far safer than using-*directives* (everything).

### Nested namespaces and the C++17 shorthand

```cpp
// Pre-C++17: nested braces
namespace company { namespace product { namespace detail {
    void helper();
}}}

// C++17: compact form
namespace company::product::detail {
    void helper();
}
```

A common convention: a `detail` (or `impl`) nested namespace holds implementation helpers that are technically public but signal "not part of the API" — you'll see `std::__detail`, `boost::detail`, etc. everywhere.

### Anonymous (unnamed) namespaces — recap and completion

From Part 1 §7: an **anonymous namespace** gives its contents **internal linkage** — they're private to the translation unit, invisible to the linker from other TUs. This is the modern replacement for file-scope `static`:

```cpp
// parser.cpp
namespace {                          // anonymous → internal linkage
    int tokenCount = 0;              // private to this TU; no clash with other TUs
    bool isWhitespace(char c) { return c == ' ' || c == '\t'; }
}
```

Two TUs can each have their own `isWhitespace` with zero conflict (Part 1's output-prediction example). Prefer anonymous namespaces over `static` because they also work for *types* (you can't make a type `static`).

### Inline namespaces — versioning and ABI

An **inline namespace** (C++11) makes its members appear as if they're in the *enclosing* namespace, while still being technically nested. The killer use case is **library versioning**:

```cpp
namespace mylib {
    inline namespace v2 {      // v2 is the "current" version, transparently in mylib
        void api();            // callers write mylib::api(), get v2::api()
    }
    namespace v1 {             // old version still reachable as mylib::v1::api()
        void api();
    }
}
mylib::api();        // resolves to mylib::v2::api() because v2 is inline
mylib::v1::api();    // explicitly the old one
```

This lets a library bump its default version while keeping the old one accessible, and — because the inline namespace name is part of the *mangled* symbol (Part 1 §9) — it provides **ABI versioning**: `v1::api` and `v2::api` have different mangled names, so binaries can't accidentally link the wrong one. (This is exactly the mechanism behind libstdc++'s `std::__cxx11` ABI tag from the COW→SSO string story in Part 2 §22 / Part 1 §9.)

### ADL — Argument-Dependent Lookup (Koenig lookup)

This is the rule that surprises *everyone*, and you cannot fully understand operators or the STL without it. **ADL: when you call a function with an unqualified name, the compiler also searches the namespaces associated with the *types of the arguments*, not just the current scope.**

The motivating example you use every day:

```cpp
#include <iostream>
std::cout << "hello";      // operator<<(std::cout, "hello") — but operator<< is in namespace std!
```

You did **not** write `std::operator<<(std::cout, "hello")`, and you (usually) don't have `using namespace std;`. So how is `operator<<` found? **ADL.** Because one argument (`std::cout`) has type `std::ostream` which lives in namespace `std`, the compiler *also* looks in `std` for `operator<<` — and finds it. Without ADL, every stream insertion would need explicit qualification. ADL exists precisely to make operators and "free functions that belong with a type" usable naturally.

```cpp
namespace geo {
    struct Point { int x, y; };
    void print(const Point& p) { std::cout << p.x << ',' << p.y; }   // free function in geo
}
geo::Point pt{1, 2};
print(pt);     // WORKS unqualified! ADL finds geo::print because pt's type is geo::Point.
```

### The `std::swap` two-step (the ADL customization idiom)

ADL underpins a critical generic-programming pattern. Generic code that wants to swap two objects should write:

```cpp
using std::swap;     // (1) bring std::swap into scope as a fallback
swap(a, b);          // (2) UNQUALIFIED call — ADL finds a custom swap() in a's namespace if one
                     //     exists (often far faster), otherwise falls back to std::swap
```

If you wrote `std::swap(a, b)` (qualified), you'd *force* the generic `std::swap` and miss any optimized custom `swap` the type provides. The "`using std::swap;` then unqualified `swap`" dance lets ADL pick the best available — this is the standard **customization point** technique, used throughout the STL and now formalized further by C++20 `std::ranges` customization-point objects.

> **The ADL summary for interviews:** "Unqualified function calls also search the namespaces of the argument types. It's what makes `cout << x` and unqualified `swap`/`begin`/`end` work without qualification, and it's the basis of the customization-point idiom. Its downside is occasional surprise — an unexpected overload getting pulled in from an argument's namespace."

## Bad → Better → Best

**Bad** — `using namespace std;` in a header; everything in the global namespace:
```cpp
// utils.hpp  — pollutes every includer
using namespace std;            // DON'T: leaks all of std into every TU that includes this
string greet();
```

**Better** — qualify in headers, scope `using` narrowly in sources:
```cpp
// utils.hpp
#include <string>
std::string greet();            // fully qualified in the header
// utils.cpp
#include "utils.hpp"
std::string greet() {
    using std::string;          // narrow, function-local using-declaration if desired
    return string("hi");
}
```

**Best** — organize with namespaces, hide helpers in anonymous namespaces, use ADL deliberately:
```cpp
// json.hpp
namespace json {
    class Value { /* ... */ };
    void swap(Value&, Value&) noexcept;   // free swap in json:: → ADL-discoverable
}
// json.cpp
namespace json {
    namespace { /* internal helpers, internal linkage */ }
    void swap(Value& a, Value& b) noexcept { /* optimized */ }
}
// generic code elsewhere:
using std::swap; swap(x, y);              // ADL picks json::swap for json::Value
```

## Real-world relevance

- **Every large library is namespaced** (`std`, `boost`, `folly`, `absl`, `Qt`'s `Q`-prefix as a pre-namespace relic). Namespacing is mandatory for libraries that coexist.
- **Anonymous namespaces** fill `.cpp` files in LLVM, Chromium, and every clean codebase to keep helpers TU-private.
- **Inline namespaces** are how standard libraries and big projects version their ABI without breaking source compatibility (libstdc++ `__cxx11`, Abseil's `absl::lts_...`).
- **ADL** is *the* reason the STL's free-function design (`begin`, `end`, `swap`, operators) works ergonomically — and the occasional source of baffling "where did *that* overload come from?" bugs that senior engineers diagnose by reasoning about argument namespaces.

## Interview relevance

#### Easy

- Why do namespaces exist? What problem do they solve?
- Why should you never put `using namespace std;` in a header?

#### Medium

- What's the difference between a using-declaration and a using-directive?
- What is an anonymous namespace and why prefer it over file-scope `static`?

#### Hard

- Explain ADL. Use it to explain why `std::cout << x` works without qualifying `operator<<`, and describe the `using std::swap; swap(a,b);` customization-point idiom and why qualifying as `std::swap(a,b)` would be inferior.

##### Output prediction question

```cpp
#include <iostream>
namespace lib {
    struct Widget { int id; };
    void process(const Widget& w) { std::cout << "lib::process " << w.id << '\n'; }
}
void process(int x) { std::cout << "::process " << x << '\n'; }

int main() {
    lib::Widget w{7};
    process(w);     // (A) unqualified, argument is lib::Widget
    process(42);    // (B) unqualified, argument is int
}
```

**Expected output:**
```
lib::process 7
::process 42
```

**Reasoning.** (A) `process(w)` is unqualified; ordinary lookup finds `::process(int)` in the global scope, **and ADL** adds `lib::process` because the argument `w` has type `lib::Widget` (associated namespace `lib`). Among the candidates, `lib::process(const Widget&)` is the exact match (the global `process(int)` isn't viable for a `Widget`), so it's called → `lib::process 7`. (B) `process(42)`: the argument is `int`, whose "namespace" is global, so ADL adds nothing; `::process(int)` matches → `::process 42`. **Common mistake:** thinking `process(w)` can't find `lib::process` without qualification — ADL is exactly what finds it. **Interview tip:** name ADL explicitly and note it's *additive* to ordinary lookup, not a replacement.

---

# 32. Part 3 Cheat Sheet

### Functions

- Signature = name + parameter types (+ class + cv/ref-qualifiers for members). **Return type is NOT part of the signature.**
- Declare many times (headers), define **once** (ODR) unless `inline`/template.
- `auto` return (C++14) needs all returns to deduce the *same* type and can't be split across header/`.cpp`. Trailing return `-> T` needed when the return type depends on parameters.
- `[[nodiscard]]` warns on ignored results; `noexcept` promises no-throw and enables optimizations.

### Parameter passing — the matrix

| Intent | Pass as |
|--------|---------|
| read-only, cheap (`int`, `string_view`, `span`) | by value `T` |
| read-only, expensive | `const T&` |
| modify in place | `T&` |
| keep a copy ("sink") | by value `T`, then `std::move` |
| optional | `T*` / `std::optional` |
| output | return by value (RVO) |
| forward (generic) | `T&&` (Part 8) |

> `const&` binds to temporaries (zero copy). For ≤2-word trivially-copyable types, by value beats `const&`.

### Overloading

- Overloads differ in **parameter list** (count/types). **Cannot** overload on return type alone, nor on top-level `const` of a value parameter (`f(int)`≡`f(const int)`). **Can** overload on low-level const (`int*` vs `const int*`, `int&` vs `const int&`) and on member `const`/ref-qualifiers.

### Overload resolution

1. Name lookup (ordinary + **ADL**) → candidates. 2. Viable functions (callable with the args). 3. Best by **conversion rank**: exact > promotion > standard conversion > user-defined conversion > ellipsis. 4. One best → call; none → "no matching function"; tie → "ambiguous call". (All compile-time.)
> Promotion beats conversion (`char`→`int` beats `char`→`bool`). Non-template beats equally-good template.

### Default arguments

- Trailing only; specify in the **declaration** (header), not the definition; evaluated **at the call site each call**.
- **Virtual + default-arg trap:** default arg from the **static** type, function body from the **dynamic** type. Never default-arg a virtual function.

### `inline`

- Real meaning = **ODR exemption**: may be defined in multiple TUs (identical), linker merges to one. *Not* a command to inline; compilers decide inlining themselves.
- Member functions defined in-class, `constexpr` functions, and templates are implicitly ODR-exempt.
- **`inline` variables (C++17)** + `inline static` members → header-only globals/statics, no `.cpp` needed.

### Namespaces & ADL

- Namespaces partition external names. **Never `using namespace X;` in a header.** Prefer using-*declarations* (one name) over using-*directives* (everything).
- Anonymous namespace → internal linkage (modern replacement for file `static`; works for types too).
- Inline namespace → transparent member access + **ABI versioning** (mangled name carries the version; e.g. libstdc++ `__cxx11`).
- **ADL:** unqualified calls also search the **argument types' namespaces**. Powers `cout << x` and the `using std::swap; swap(a,b);` customization idiom. Additive to ordinary lookup; occasional surprise.

### Frequently forgotten facts

- You can't overload on return type, but you *can* on const/ref-qualification of the object (members) and of reference/pointer parameters.
- Top-level const on a value parameter is invisible to overloading.
- A promotion always outranks a conversion in overload resolution.
- Default args are caller-side static substitution → they don't follow virtual dispatch and aren't seen by already-compiled clients of a shared lib.
- `inline` is about *one definition across TUs*, not speed.
- `cout << x` works because of ADL, not because `operator<<` is in scope.

---

# 33. Sources & Further Reading

### Primary / authoritative

- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **F** (functions: parameter passing F.15–F.21, `[[nodiscard]]`, return-by-value), **C.140** (no default args on virtuals), **SF** (source files & namespaces: SF.6–SF.7 on `using`), **ES.20** etc.
- **cppreference.com**: `.../language/overload_resolution`, `.../language/default_argument`, `.../language/inline`, `.../language/namespace`, `.../language/adl` (argument-dependent lookup), `.../language/function`.
- **Bjarne Stroustrup**, *The C++ Programming Language*, 4th ed. — chapters on functions, namespaces, and the rationale for ADL and overloading.

### Deep dives & talks

- **Herb Sutter**, *GotW* (Guru of the Week) — especially the parameter-passing guidance ("in/in-out/out/sink") and the "Almost Always Auto" companion; also classic GotW entries on overload resolution and ADL surprises.
- **Scott Meyers**, *Effective C++* — Item on never redefining inherited default parameter values (the virtual + default-arg trap); *Effective Modern C++* on `std::move`/`std::forward` (the sink idiom's foundation, Part 8).
- **CppCon — "Back to Basics" track**: search for *"Overload Resolution," "Function Overloading," "Argument Dependent Lookup (ADL),"* and *"Default Arguments."* Arthur O'Dwyer and others have excellent ADL talks.
- **"What is ADL?"** discussions and the `std::swap` customization-point writeups (Eric Niebler's range/CPO articles extend this to C++20).
- **Compiler Explorer** (`https://godbolt.org/`): paste an overload set and watch which is selected; observe that `inline` doesn't change whether the body is inlined (compare `-O0` vs `-O2`); inspect mangled names of inline-namespace members.

### Standards background (from Part 1)

- Trailing return types, `auto`-deduced lambdas, anonymous-namespace preference, inline namespaces: **C++11**; `auto` return type deduction, generic context: **C++14**; `[[nodiscard]]`, **`inline` variables**, nested-namespace shorthand `a::b::c`: **C++17**; `[[nodiscard("reason")]]`, ranges customization-point objects (ADL-based): **C++20**.

---

> **End of Part 3.** Next — **Part 4: Classes & Lifetime**, the centerpiece where everything so far converges: classes and objects, constructors/destructors, the copy/move special members, the Rule of 0/3/5, **RAII** (the idea that ties stack-based lifetime from Part 2 to exception-safe resource management), object lifetime, operator overloading (now that you understand overload resolution and ADL), and `friend`. This is the chapter that turns "I can write a class" into "I understand what the compiler generates and why." Say the word for Part 4.
