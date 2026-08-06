# Modern C++ — Complete Course Notes

# Part 13 — Appendices (Finale)

> The capstone of the course. Parts 1–12 *taught* modern C++ from source-to-executable through engineering at scale; this part is the **revision and reference toolkit** — the thing to reread before an interview or reach for when memory fails. It collects: a **glossary** of every key term; the **tricky-questions chapter** (the hardest puzzles in the language, fully worked with memory diagrams and the compiler's reasoning); consolidated **interview-question** and **output-prediction** banks; a **comparison-table compendium**; the **C++98 → C++26 feature timeline**; **complexity cheat sheets**; the **modern-C++ / production / code-review checklists**; and a closing distillation of common mistakes, memory tricks, and key takeaways. Everything here points back to the full treatment in earlier parts (cited as "Part N §M"), so this is an index as much as a reference.

---

## How to use this part

- **Before an interview**: read §128 (tricky questions) and §130 (output prediction) closely — these are exactly the "predict the output / explain the bug" problems interviewers love. Skim §129 (the question bank) to find gaps, then revisit the cited part.
- **As a desk reference**: §131 (comparison tables), §132 (timeline — "what standard is this from?"), §133 (complexity), §134 (checklists for code review / production readiness).
- **For revision**: §127 (glossary) and §135 (mistakes, tricks, takeaways) are the rapid-recall layer.

## Table of contents (Part 13)

127. [Glossary of Key Terms](#127-glossary-of-key-terms)
128. [The Tricky-Questions Chapter](#128-the-tricky-questions-chapter)
129. [Interview Question Bank](#129-interview-question-bank)
130. [Output-Prediction Bank](#130-output-prediction-bank)
131. [Comparison-Table Compendium](#131-comparison-table-compendium)
132. [Language-Feature Timeline (C++98 → C++26)](#132-language-feature-timeline-c98--c26)
133. [Complexity Cheat Sheets](#133-complexity-cheat-sheets)
134. [Checklists](#134-checklists)
135. [Common Mistakes, Memory Tricks & Key Takeaways](#135-common-mistakes-memory-tricks--key-takeaways)
136. [Closing](#136-closing)

---

# 127. Glossary of Key Terms

**ABI (Application Binary Interface)** — the binary contract between compiled code: name mangling, calling conventions, class layout, vtable structure. Changing it breaks already-compiled clients. (Part 1 §9)

**ADL (Argument-Dependent Lookup)** — name lookup that also searches the namespaces of a function's arguments; why `swap(a, b)` finds a type's custom `swap`. (Part 3 §31)

**Aggregate** — a class/array with no user-declared constructors, no private/protected non-static data, no virtuals; initializable with `{}`. (Part 4 §35)

**Amortized complexity** — average cost per operation over a sequence; `vector::push_back` is amortized O(1) despite O(n) reallocations. (Part 9 §88)

**Atomic** — an operation/type whose access is indivisible and synchronizing; the lock-free tool for simple shared state. (Part 10 §100)

**CTAD (Class Template Argument Deduction)** — C++17 deduction of class template arguments from the constructor (`std::vector v{1,2,3}`). (Part 7 §67)

**Copy elision / RVO / NRVO** — omitting copy/move on return; mandatory for prvalues (C++17), optional for named locals. (Part 8 §82)

**Concept** — a named compile-time predicate on types constraining templates (C++20); replaces SFINAE, gives readable errors. (Part 7 §70)

**`constexpr` / `consteval` / `constinit`** — compile-time-evaluable / must-be-compile-time / constant-initialized. (Part 7 §71)

**CRTP (Curiously Recurring Template Pattern)** — a base templated on its derived class, giving static polymorphism with no vtable. (Part 12 §117)

**Dangling pointer/reference** — points to memory that's been freed or an object that's been destroyed; using it is UB. (Part 2 §17–18)

**Data race** — unsynchronized concurrent access where ≥1 is a write; **undefined behavior**. (Part 10 §97)

**Dependency injection (DI)** — passing dependencies (ideally interfaces) in rather than creating them internally; enables testing. (Part 12 §117–118)

**Forwarding (universal) reference** — `T&&` where `T` is deduced; binds to both lvalues and rvalues; pairs with `std::forward`. (Part 8 §80)

**Glvalue / prvalue / lvalue / xvalue / rvalue** — value categories: glvalue = has identity; rvalue = movable; lvalue = identity-not-movable; xvalue = identity-and-movable; prvalue = pure temporary. (Part 8 §76)

**Happens-before** — the memory-model relation guaranteeing one operation's effects are visible to another; built from sequenced-before + synchronizes-with. (Part 10 §99)

**Iterator invalidation** — when a container operation makes existing iterators/pointers/references invalid; varies by container/operation. (Part 9 §88–90)

**LSP (Liskov Substitution Principle)** — subtypes must be behaviorally substitutable for their base. (Part 6 §64, Part 12 §118)

**Lvalue / rvalue reference** — `T&` binds lvalues; `T&&` binds rvalues; `const T&` binds both. A *named* rvalue reference is an lvalue. (Part 8 §77)

**Mangling** — encoding a function's name + signature into a unique linker symbol (enables overloading). (Part 1 §9)

**Memory model** — the standard's contract for what multithreaded programs mean, given reordering. DRF ⇒ SC. (Part 10 §99)

**Move semantics** — transferring resources from an rvalue source instead of copying. (Part 4 §38, Part 8 §79)

**`noexcept`** — a promise not to throw; violating it calls `std::terminate`. Enables vector-move-on-growth. (Part 11 §107)

**ODR (One Definition Rule)** — exactly one definition per entity across the program (inline/templates exempt with identical definitions). (Part 1 §7, Part 3 §30)

**PImpl (Pointer to Implementation)** — hiding implementation behind `unique_ptr<Impl>` for compile firewall + ABI stability. (Part 12 §123)

**POD / trivial / standard-layout** — types with C-compatible layout / trivial special members; affect memcpy-ability. (Part 2 §15)

**RAII (Resource Acquisition Is Initialization)** — tie a resource's lifetime to an object's; release in the destructor. C++'s signature idiom. (Part 4 §40)

**Reference collapsing** — the rule (`& &`→`&`, `&& &&`→`&&`, else `&`) that makes forwarding references work. (Part 8 §80)

**RTTI (Run-Time Type Information)** — type data (in the vtable) used by `dynamic_cast`/`typeid`. (Part 6 §59)

**Rule of Zero / Three / Five** — design no special members (compose RAII), or all three/five together. (Part 4 §39)

**SFINAE (Substitution Failure Is Not An Error)** — failed template substitution removes a candidate rather than erroring; the pre-concepts constraint mechanism. (Part 7 §70)

**Slicing (object slicing)** — copying a derived object into a base value, losing the derived part and polymorphism. (Part 6 §62)

**SSO (Small String Optimization)** — storing short strings inline in the `std::string` object, avoiding heap allocation. (Part 2 §22)

**Stack unwinding** — destroying automatic objects (running destructors) as an exception propagates; the basis of exception safety. (Part 4 §40, Part 11 §107)

**Strict weak ordering** — the comparator requirement for sorting/ordered containers (irreflexive, consistent); violating it is UB. (Part 9 §89, §93)

**TU (Translation Unit)** — a `.cpp` plus everything it includes, post-preprocessing; the unit of compilation. (Part 1 §7)

**Type erasure** — hiding a concrete type behind a uniform interface with value semantics (`std::function`, `std::any`). (Part 12 §117)

**UB (Undefined Behavior)** — the standard imposes no requirements; the compiler assumes it never happens and optimizes accordingly. (Part 11 §110)

**Vtable / vptr** — per-class table of virtual function pointers / per-object pointer to it; the dynamic-dispatch mechanism. (Part 6 §60)

**Zero-overhead principle** — you don't pay for what you don't use; abstractions cost no more than the hand-written equivalent. (Part 1 §1)

---

# 128. The Tricky-Questions Chapter

> The hardest, most instructive puzzles in C++ — the ones that separate deep understanding from pattern-matching. Each has the answer, the *why*, and where relevant a memory diagram and the compiler's reasoning. These are the crown jewels of interview preparation.

### TQ1 — The most vexing parse

```cpp
struct Widget {};
Widget w();                                          // (A)
struct Timer { Timer(int); };
Timer t(Timer(5));                                   // (B)
```

**What happens:** (A) declares a *function* `w` returning `Widget` taking no args — **not** a `Widget` object! (B) is even subtler: `Timer t(Timer(5))` can be parsed as declaring a function `t` taking a `Timer`-returning-function parameter.

**Why:** C++'s grammar resolves "anything that *could* be a declaration *is* a declaration" (the **most vexing parse**). `Widget w()` looks like a variable with `()` initialization but is grammatically a function declaration.

**Fix:** use braces (uniform initialization, Part 4 §35), which can't be a function declaration: `Widget w{};` and `Timer t{Timer{5}};`. **Compiler reasoning:** the parser prefers the function-declaration interpretation; `{}` disambiguates because a function parameter list can't use braces.

### TQ2 — `vector(10)` vs `vector{10}`

```cpp
std::vector<int> a(10);     // (A)
std::vector<int> b{10};     // (B)
std::vector<int> c(10, 5);  // (C)
std::vector<int> d{10, 5};  // (D)
```

**Answer:** (A) ten elements, all 0. (B) **one** element with value 10. (C) ten elements, all 5. (D) **two** elements: 10 and 5.

**Why:** `{}` *prefers an `initializer_list` constructor* if one is viable (Part 4 §35). `vector` has `vector(initializer_list<int>)`, so `{10}` calls it (one element = 10), and `{10, 5}` calls it (two elements). With `()`, the `initializer_list` ctor isn't considered, so `(10)` calls `vector(size_t)` (ten default elements) and `(10, 5)` calls `vector(size_t, const int&)` (ten 5s).

**Compiler reasoning:** brace-init overload resolution gives the `initializer_list` constructor *priority* over all others when the braced list's elements are convertible to the list's element type — a deliberate, sometimes-surprising rule.

### TQ3 — A named rvalue reference is an lvalue

```cpp
void sink(std::string&&) { std::cout << "move\n"; }
void sink(const std::string&) { std::cout << "copy\n"; }
void relay(std::string&& s) { sink(s); }     // what does sink print?
```

**Answer:** `copy`. (Part 8 §77)

**Why:** `s`'s *type* is `std::string&&`, but the *expression* `s` (a named variable) is an **lvalue** — it has identity/a name. Overload resolution on lvalue `s` selects `sink(const std::string&)`. To get the move overload: `sink(std::move(s))`.

**Memory model of the trap:**
```
 s : type std::string&&   (binds only to rvalues)
 expression `s`           → lvalue (has a name) → selects const& overload → COPY
 expression `std::move(s)`→ xvalue (rvalue)     → selects && overload     → MOVE
```

**Compiler reasoning:** value category is a property of the *expression*, not the declared type. The rule exists for safety — preventing accidental multiple moves from a named reference.

### TQ4 — `return std::move(local)` pessimization

```cpp
std::string f() { std::string s = build(); return std::move(s); }   // bad
std::string g() { std::string s = build(); return s; }              // good
```

**Answer:** `f` is a **pessimization**; `g` is correct. (Part 8 §82)

**Why:** `return s;` enables **NRVO** (zero copies/moves) or, if NRVO doesn't apply, an **implicit move** (the local is treated as an rvalue in the return). `return std::move(s);` *disables* NRVO (the return expression is no longer the name of a local) and *forces* a move — turning a possible zero-cost elision into a guaranteed move. Compilers warn (`-Wpessimizing-move`).

**When `std::move` on return IS needed:** when returning a *member* or *subobject* (which doesn't get implicit move — only locals/parameters do), or when the return type differs from the local's type. E.g. `return std::move(member_);`.

### TQ5 — Virtual call in a constructor

```cpp
struct Base { Base() { init(); } virtual void init() { std::cout << "Base\n"; } };
struct Derived : Base { void init() override { std::cout << "Derived\n"; } };
Derived d;   // prints?
```

**Answer:** `Base`. (Part 6 §59)

**Why:** during `Base`'s constructor, the `Derived` part doesn't exist yet (construction is base-first, Part 6 §57). The object's dynamic type is *currently* `Base`, so the vptr points to `Base`'s vtable, and `init()` dispatches to `Base::init`.

**Memory diagram (during Base ctor):**
```
 d under construction:  [vptr → Base's vtable]   ← vptr set to Base's vtable during Base()
                        [Derived part: NOT yet constructed]
 init() → looks up Base's vtable → Base::init   (Derived::init would touch uninitialized members)
```

**Compiler reasoning:** the vptr is updated to each class's vtable *as that class's constructor runs* — so virtual dispatch during a base ctor uses the base's vtable by design.

### TQ6 — Object slicing through a value parameter

```cpp
struct Shape { virtual double area() const { return 0; } };
struct Circle : Shape { double area() const override { return 3.14; } };
void print(Shape s) { std::cout << s.area() << '\n'; }   // by VALUE
Circle c; print(c);   // prints?
```

**Answer:** `0` (Shape's area), not `3.14`. (Part 6 §62)

**Why:** passing `Circle` by value to a `Shape` parameter **slices** — only the `Shape` subobject is copied, the parameter's vptr is `Shape`'s, and `area()` dispatches to `Shape::area`. Fix: `void print(const Shape& s)` (reference preserves the dynamic type).

**Memory diagram:**
```
 Circle c: [vptr→Circle][r_]      print(Shape s):  [vptr→Shape]  ← only Shape part copied; vptr is Shape's
                              ──slice──►            (the Circle-ness is gone)
```

### TQ7 — The diamond and virtual base construction

```cpp
struct A { A() { std::cout << "A"; } };
struct B : virtual A { B() { std::cout << "B"; } };
struct C : virtual A { C() { std::cout << "C"; } };
struct D : B, C { D() { std::cout << "D"; } };
D d;   // prints?
```

**Answer:** `ABCD` — `A` constructed **once**, first, by the most-derived class `D`. (Part 6 §63)

**Why:** with **virtual** inheritance, `D` has a *single shared* `A` subobject, constructed exactly once by the most-derived class before the intermediate bases `B` and `C`. Without `virtual`, you'd get two `A`s (`ABAC...`).

**Memory diagram (D's layout):**
```
 D: [B part (vbase ptr→)]──┐
     [C part (vbase ptr→)]─┼─► [shared A subobject]   ← ONE A, both B and C point to it
     [D's own members]     ┘
 Construction order: A (once, by D) → B → C → D
```

### TQ8 — `sizeof` with a vptr

```cpp
struct Empty {};
struct OneInt { int x; };
struct WithVirtual { int x; virtual ~WithVirtual() = default; };
// sizeof each on a 64-bit system?
```

**Answer (typical 64-bit):** `sizeof(Empty)==1`, `sizeof(OneInt)==4`, `sizeof(WithVirtual)==16`. (Part 6 §60, Part 2 §15)

**Why:** `Empty` is 1 (objects need a unique address — no zero-size objects). `OneInt` is 4 (just the int). `WithVirtual` adds a hidden **vptr** (8 bytes) + the int (4) + 4 padding to align to 8 → 16. The *first* virtual function adds the vptr; the int + padding fill out the alignment.

### TQ9 — Iterator invalidation: vector reallocation

```cpp
std::vector<int> v = {1, 2, 3};
int* p = &v[0];
v.push_back(4);     // may reallocate (size was 3)
std::cout << *p;    // safe?
```

**Answer:** **UB** if reallocation occurred (`p` dangles). (Part 9 §88)

**Why:** if `push_back` exceeds capacity, the vector allocates a new buffer, moves elements, and frees the old — so `p` (into the old buffer) dangles. *Any* potentially-reallocating vector op (`push_back`, `insert`, `resize`) invalidates **all** iterators/pointers/references. Contrast: node-based containers (`list`, `map`, `unordered_*`) keep references stable; unordered rehash invalidates only *iterators*, not references (Part 9 §90).

### TQ10 — `map::operator[]` silently inserts

```cpp
std::map<std::string, int> m{{"a", 1}};
if (m["b"] == 0) { /* ... */ }
std::cout << m.size();   // ?
```

**Answer:** `2` — checking `m["b"]` **inserted** "b" with value 0. (Part 9 §89)

**Why:** `operator[]` value-inserts a missing key and returns a reference to it. Querying via `[]` mutates the map. Use `m.find("b")` / `m.contains("b")` (C++20) / `m.at("b")` to look up without inserting. (And `operator[]` can't be used on a `const map`.)

### TQ11 — Signed overflow UB vs unsigned wrap

```cpp
int x = INT_MAX; std::cout << (x + 1 > x) << '\n';        // (A)
unsigned u = UINT_MAX; std::cout << (u + 1 < u) << '\n';  // (B)
```

**Answer:** (A) **UB** — often prints `1` at `-O2` (compiler assumes signed overflow can't happen) and `0` at `-O0` (wraps to INT_MIN). (B) prints `1` — unsigned overflow is *defined* to wrap (modulo 2ⁿ), so `u+1` is `0 < UINT_MAX`. (Part 11 §110)

**Why:** signed integer overflow is **undefined behavior**; the compiler may assume `x+1 > x` is always true and optimize accordingly — the classic "different result with optimization" UB signature. Unsigned arithmetic is modular and well-defined.

### TQ12 — Signed/unsigned comparison and the reverse-loop trap

```cpp
std::cout << (-1 < 1u) << '\n';                          // (A)
std::vector<int> v = {1, 2, 3};
for (unsigned i = v.size() - 1; i >= 0; --i) use(v[i]);  // (B)
```

**Answer:** (A) prints `0` (false!). (B) is an **infinite loop** (and then UB). (Part 2 §14)

**Why:** (A) in `-1 < 1u`, the `-1` (int) is converted to `unsigned` → a huge value (`UINT_MAX`), which is *not* < 1, so `false`. (B) `i` is `unsigned`, so `i >= 0` is *always true* (unsigned can't be negative); when `i` reaches 0 and decrements, it wraps to `UINT_MAX` → `v[UINT_MAX]` is out-of-bounds UB. Use signed indices or iterators, or `for (auto it = v.rbegin(); ...)`.

### TQ13 — Dangling `string_view` / lifetime extension limits

```cpp
std::string make() { return "hello world"; }
std::string_view sv = make();          // (A) — dangling?
const std::string& r = make();         // (B) — dangling?
std::string_view sv2 = std::string("x").substr(0, 1);  // (C)
```

**Answer:** (A) **dangling** — UB to use `sv`. (B) **safe** — lifetime extended. (C) **dangling**. (Part 2 §17, §22)

**Why:** (B) binding a `const&` to a temporary *extends the temporary's lifetime* to the reference's scope. But (A) `string_view` is *not* a reference — it just stores a pointer+length into the temporary, which is destroyed at the end of the full expression → `sv` dangles. (C) `substr` returns a new temporary `std::string`; the `string_view`... actually `substr` returns `std::string`, and binding a `string_view` to it dangles. Lifetime extension applies only to *references* bound directly to a temporary, not to views or to references obtained through function returns.

### TQ14 — `std::move` on a `const` object silently copies

```cpp
const std::string cs = "data";
std::string s = std::move(cs);   // moves or copies?
std::cout << cs;                  // still valid?
```

**Answer:** **copies**; `cs` is unchanged (still `"data"`). (Part 8 §78)

**Why:** `std::move(cs)` produces a `const std::string&&`, which *cannot* bind to the move constructor `string(string&&)` (non-const rvalue ref) but *can* bind to the copy constructor `string(const string&)`. So it silently copies, and `cs` (being const) is untouched. **Lesson:** `const` and move are incompatible; don't make objects you intend to move `const`.

### TQ15 — Order of evaluation of function arguments

```cpp
int f() { std::cout << "f"; return 1; }
int g() { std::cout << "g"; return 2; }
void h(int, int) {}
h(f(), g());   // prints "fg" or "gf"?
```

**Answer:** **unspecified** — could be `fg` or `gf` (the standard doesn't mandate argument evaluation order). (Part 11 §110)

**Why:** the order of evaluation of *function arguments* is **unspecified** (not UB — both are valid; the compiler just doesn't have to document which). This bites with side effects: `v[i] = i++` and `f(i++, i++)` are classic bugs. (C++17 *did* tighten some operator evaluation orders — e.g. `a = b` evaluates `b` before `a` — but function argument order remains unspecified.) **Don't write code that depends on argument evaluation order.**

### TQ16 — `shared_ptr` reference cycle leak

```cpp
struct Node { std::shared_ptr<Node> next; };
auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b; b->next = a;   // cycle!
// a and b go out of scope...
```

**Answer:** **memory leak** — neither `Node` is ever destroyed. (Part 5 §51)

**Why:** `a` and `b` each hold a `shared_ptr` to the other, so each control block's count never reaches 0 even after the local `a`/`b` are destroyed (count drops from 2 to 1, not 0). The cycle keeps them alive forever. **Fix:** make one direction a `std::weak_ptr` (a non-owning reference that doesn't contribute to the count).

**Diagram:**
```
 a ──shared──► [Node X] ──next(shared)──► [Node Y] ──next(shared)──► [Node X]  (cycle)
 b ──shared──────────────────────────────► [Node Y]
 After a,b destroyed: X.count=1 (from Y.next), Y.count=1 (from X.next) → never 0 → LEAK
```

### TQ17 — `static_cast` vs `dynamic_cast` downcast

```cpp
struct Base { virtual ~Base() = default; };
struct Derived : Base { void f(); };
struct Other : Base {};
Base* b = new Other;
Derived* d1 = static_cast<Derived*>(b);    // (A)
Derived* d2 = dynamic_cast<Derived*>(b);   // (B)
```

**Answer:** (A) compiles but is **UB** to use `d1` (it's not really a `Derived`); `d1->f()` is UB. (B) `d2` is **`nullptr`** (the runtime check fails). (Part 6 §59)

**Why:** `static_cast` does no runtime check — it *assumes* you're right; downcasting a `Base*` that's actually `Other` to `Derived*` yields a bad pointer (UB on use). `dynamic_cast` checks the actual type via RTTI at runtime and returns `nullptr` (pointer form) on failure. Use `dynamic_cast` for checked downcasts; `static_cast` only when you're certain.

### TQ18 — Capturing `this` in a lambda that outlives the object

```cpp
struct Widget {
    int value = 42;
    auto getCallback() { return [this]{ return value; }; }   // captures 'this' pointer
};
std::function<int()> cb;
{ Widget w; cb = w.getCallback(); }   // w destroyed here
cb();   // ?
```

**Answer:** **UB** — `cb` holds a dangling `this` pointer. (Part 7 §73)

**Why:** `[this]` captures the *pointer* `this`, not a copy of the object. When `w` is destroyed, the captured `this` dangles; calling `cb()` dereferences it → UB (accessing `value` through a destroyed object). **Fix:** `[*this]` (C++17 — captures a *copy* of the object), or capture only what you need by value (`[value]`), or ensure the lambda doesn't outlive the object.

### TQ19 — `emplace_back` and the initializer-list surprise

```cpp
std::vector<std::vector<int>> vv;
vv.emplace_back(3, 5);          // (A) — what's added?
vv.push_back({3, 5});           // (B) — what's added?
```

**Answer:** (A) a vector of **three** 5s (`{5,5,5}`). (B) a vector of **two** elements (`{3,5}`). (Part 8 §81, Part 4 §35)

**Why:** `emplace_back(3, 5)` *forwards* `3, 5` to `vector<int>`'s constructor → calls `vector(size_t, value)` → `{5,5,5}`. `push_back({3, 5})` constructs a `vector<int>` from the braced `initializer_list` → `{3, 5}`. This is the TQ2 `()` vs `{}` distinction surfacing through perfect forwarding: `emplace` uses `()`-style construction, so the `initializer_list` ctor isn't preferred.

### TQ20 — Self-move and self-assignment

```cpp
std::vector<int> v = {1, 2, 3};
v = std::move(v);   // self-move — what state is v in?
```

**Answer:** **valid but unspecified** — `v` might be empty or unchanged; don't rely on its contents (but it's safe to destroy/reassign). (Part 8 §79)

**Why:** self-move-assignment is allowed for standard types but leaves the object in a valid-but-unspecified state (it may have moved from itself). A hand-written move-assignment should guard (`if (this != &o)`) or be written to tolerate self-move. **Lesson:** don't write `v = std::move(v)`; and guard self-assignment in custom move/copy assignment (Part 4 §37).

---

# 129. Interview Question Bank

> ~180 questions organized by topic, spanning easy → hard. Answers are in the cited parts — use this to find gaps and drill. (★ = high-frequency / classic.)

### Compilation, linking, build (Part 1)
1. ★What are the four stages of compilation?
2. What does the preprocessor do, and why are macros dangerous?
3. ★Why must template definitions be in headers?
4. What's the difference between a declaration and a definition?
5. ★What is the ODR?
6. What's the difference between static and dynamic linking?
7. ★What is name mangling, and why does C++ need it?
8. What does `extern "C"` do?
9. What is an ABI, and what breaks it? 
10. ★What causes "undefined reference" vs "multiple definition" linker errors? 
11. What is a translation unit? 
12. Why does CMake use a target-centric model (`PUBLIC`/`PRIVATE`/`INTERFACE`)? 
13. What problem do `#include` guards / `#pragma once` solve?

### Objects, memory, types (Part 2)

14. ★Stack vs heap — differences, costs, lifetimes? 
15. What is object alignment and padding? 
16. ★Why is reading an uninitialized variable UB? 
17. What's the difference between a pointer and a reference? 
18. ★When does a reference/pointer dangle? 
19. What is `const` correctness, and logical vs bitwise const? 
20. ★Signed vs unsigned: the comparison/overflow traps? 
21. Why use `enum class` over plain `enum`? 
22. ★What is SSO (small string optimization)? 
23. What does `std::string_view` view, and what's its lifetime trap? 
24. Stack overflow — cause? 
25. What is `nullptr` and why is it better than `NULL`/`0`? 
26. Why is `int` size implementation-defined; what are fixed-width types?

### Functions & namespaces (Part 3)
27. ★How does overload resolution work? 
28. What is ADL? 
29. ★How to pass parameters (by value/ref/const ref/rvalue ref)? 
30. What does `inline` actually mean (ODR, not "inline this")? 
31. What are default arguments' pitfalls (with virtuals)? 
32. `[[nodiscard]]`, `explicit` — purposes? 
33. What is the sink idiom (take by value, move)?

### Classes & lifetime (Part 4)
34. ★Rule of Zero/Three/Five? 
35. ★What is RAII? 
36. ★When do you need a virtual destructor? 
37. Copy vs move constructor? 
38. What's the static initialization order fiasco, and the Meyers-singleton fix? 
39. ★Why mark moves `noexcept`? 
40. What does `= default` / `= delete` do? 
41. When is a constructor `explicit`? 
42. What's the difference between `{}` and `()` initialization? 
43. The three-way comparison `<=>`?

### Memory & ownership (Part 5)
44. ★`unique_ptr` vs `shared_ptr` vs `weak_ptr`? 
45. ★Why `make_unique`/`make_shared` over `new`? 
46. ★How does `shared_ptr`'s control block / ref counting work? 
47. Is `shared_ptr` thread-safe (count vs object)? 
48. ★What causes a `shared_ptr` cycle leak, and the fix? 
49. What is a custom deleter? 
50. What is false sharing? 
51. When is a raw pointer acceptable? 
52. What's the cost of `shared_ptr` vs `unique_ptr`?

### Inheritance & polymorphism (Part 6)
53. ★Virtual functions — how does dynamic dispatch work (vtable/vptr)? 
54. ★What is object slicing? 
55. ★`override` and `final` — purposes? 
56. Why does a virtual call in a constructor not dispatch to the derived? 
57. ★The diamond problem and virtual inheritance? 
58. `static_cast` vs `dynamic_cast` for downcasting? 
59. Abstract class / pure virtual / NVI idiom? 
60. ★Composition vs inheritance — when each? 
61. `sizeof` with a vptr? 
62. What's the cost of a virtual call?

### Generic programming (Part 7)
63. ★How do templates differ from Java generics (codegen vs erasure)? 
64. ★What are concepts, and what problem do they solve? 
65. What is SFINAE? 
66. Full vs partial specialization (and why functions can't partial-specialize)? 
67. ★Variadic templates and fold expressions? 
68. ★`constexpr` vs `consteval` vs `constinit`? 
69. What does `if constexpr` do? 
70. How are type traits implemented? 
71. ★Lambda captures — value vs reference, the dangling trap? 
72. ★`std::function` — what is it, and why isn't it zero-overhead? 
73. What is CTAD?

### Value semantics (Part 8)
74. ★Value categories (lvalue/xvalue/prvalue)? 
75. ★What does `std::move` actually do (it's a cast)? 
76. ★Why is a named rvalue reference an lvalue? 
77. ★`std::move` vs `std::forward`? 
78. ★Reference collapsing and forwarding references? 
79. ★Perfect forwarding — the pattern and why? 
80. ★RVO vs NRVO; why is `return std::move(local)` bad? 
81. What happens when you `std::move` a const object? 
82. The moved-from state?

### STL (Part 9)
83. ★`vector` vs `list` vs `deque` — internals, complexity, when each? 
84. ★Why is `vector::push_back` amortized O(1)? 
85. ★`map` (tree) vs `unordered_map` (hash) — when each? 
86. ★Iterator invalidation rules per container? 
87. ★Why can't you `std::sort` a `list`? 
88. The iterator categories? 
89. ★`map::operator[]` insertion behavior? 
90. The erase-remove idiom (and C++20 `std::erase`)? 
91. ★`optional` vs `variant` vs `any`? 
92. `priority_queue` — max or min by default? 
93. Why is `vector<bool>` weird? 
94. ★What does `std::sort` use (introsort), and what comparator requirement? 
95. C++20 ranges — views, laziness, composition? 
96. What does `reserve` do (vector and unordered)?

### Concurrency (Part 10)
97. ★What is a data race, and why is it UB? 
98. ★Concurrency vs parallelism? 
99. ★`std::thread` join/detach rule; `jthread`? 
100. ★What is the memory model (happens-before, DRF⇒SC)? 
101. ★`std::atomic` — what does it guarantee; memory orderings? 
102. What is CAS (compare-exchange)? 
103. ★Mutex + RAII locks (`lock_guard`/`unique_lock`/`scoped_lock`)? 
104. ★What is deadlock, and how to prevent it? 
105. ★Condition variable — why the predicate form (spurious wakeups)? 
106. ★`future`/`promise`/`async`; the `std::async` gotchas? 
107. Atomics vs mutexes — when each? 
108. Coroutines — `co_await`/`co_yield`/`co_return`, the mental model?

### Robustness & tooling (Part 11)
109. ★Exception model; throw by value, catch by reference? 
110. ★The four exception-safety guarantees? 
111. ★Copy-and-swap for the strong guarantee? 
112. `noexcept` — what happens if violated? 
113. ★What is undefined behavior; why does the compiler exploit it? 
114. ★Exceptions vs error codes vs `optional`/`expected`? 
115. The as-if rule; what does the optimizer do? 
116. ★Why does "works in debug, break in release" happen? 
117. ★AddressSanitizer / ThreadSanitizer / UBSan — what each catches? 
118. Sanitizers vs Valgrind? 
119. ★Profile before optimizing — why? 
120. What is LTO / PGO?

### Engineering at scale (Part 12)
121. ★Which design patterns does modern C++ make obsolete? 
122. CRTP / type erasure? 
123. ★SOLID principles? 
124. ★Dependency injection and testability? 
125. CMake target model deep dive? 
126. vcpkg vs Conan vs FetchContent? 
127. ★Unit testing + mocking (and the DIP link)? 
128. ★PImpl — benefits and the destructor gotcha? 
129. C++20 modules — benefits over headers? 
130. Why prefer composition + DI over singletons?

### Rapid-fire / one-liners (mix)
131. Difference between `delete` and `delete[]`? 
132. What is `decltype`? 
133. What is `std::tie`/structured bindings? 
134. `const T*` vs `T* const`? 
135. What is `mutable`? 
136. Difference between `class` and `struct`? 
137. What is a functor? 
138. `static` — its many meanings? 
139. What is `volatile` (and what it's NOT for)? 
140. Default member initializers? 
141. What is `std::initializer_list`? 
142. Trailing return type? 
143. What is a deleter? 
144. `emplace` vs `push`? 
145. ★What is `std::span`? 
146. `constexpr` function vs `const` variable? 
147. What is `[[likely]]`? 
148. What does `final` on a class mean? 
149. `using` vs `typedef`? 
150. What is an inline namespace (versioning)? ... *(and the topic questions above — ~180 total)*

---

# 130. Output-Prediction Bank

> Fresh puzzles beyond those embedded in Parts 1–12. Predict the output, then check. These exercise the trickiest mechanics. (Answers below each.)

**OP1.**
```cpp
int i = 0; std::cout << i++ << ++i;   // ?
```
**A:** Unspecified ordering issues aside, this is **UB** (modifying `i` twice between sequence points / unsequenced). Don't rely on any output. (Part 11 §110)

**OP2.**
```cpp
std::vector<int> v{5}; std::vector<int> w(5);
std::cout << v.size() << ' ' << w.size();   // ?
```
**A:** `1 5`. `{5}` = one element (initializer_list); `(5)` = five elements. (TQ2)

**OP3.**
```cpp
auto f = [x = 10]() mutable { return x++; };
std::cout << f() << f() << f();   // ?
```
**A:** `101112`. `mutable` lets the captured `x` persist and increment across calls (post-increment returns old value). (Part 7 §73)

**OP4.**
```cpp
std::string s = "abc";
std::string t = std::move(s);
std::cout << '[' << s << "][" << t << ']';   // ?
```
**A:** `[][abc]` (typical) — `s` moved-from (usually empty), `t` has the data. (Part 8 §79)

**OP5.**
```cpp
struct B { virtual void f() { std::cout << "B"; } };
struct D : B { void f() override { std::cout << "D"; } };
B b; D d; B& r = d;
b.f(); d.f(); r.f();   // ?
```
**A:** `BDD`. `b.f()`→B; `d.f()`→D; `r.f()` (ref to D)→virtual dispatch→D. (Part 6 §59)

**OP6.**
```cpp
int a[] = {1,2,3,4,5};
std::cout << *(a+2) << a[3] << 4[a];   // ?
```
**A:** `345`. `*(a+2)`=3; `a[3]`=4; `4[a]`≡`*(4+a)`=`a[4]`=5 (subscript is commutative!). (Part 2 §20)

**OP7.**
```cpp
std::shared_ptr<int> p = std::make_shared<int>(42);
std::shared_ptr<int> q = p;
std::cout << p.use_count() << ' ';
q.reset();
std::cout << p.use_count();   // ?
```
**A:** `2 1`. Two owners, then `q` releases → count 1. (Part 5 §49)

**OP8.**
```cpp
std::map<int,int> m;
m[1] = 10; m[2];
std::cout << m.size() << ' ' << m[3] << ' ' << m.size();   // ?
```
**A:** `2 0 3`. `m[2]` inserts (size 2); `m[3]` inserts 0 (size becomes 3). (Part 9 §89)

**OP9.**
```cpp
template <typename T> void f(T x)  { std::cout << "val"; }
template <typename T> void f(T* x) { std::cout << "ptr"; }
int n = 5; f(n); f(&n);   // ?
```
**A:** `valptr`. `f(n)` → `T=int` (value overload); `f(&n)` → the more-specialized `T*` overload. (Part 7 §68)

**OP10.**
```cpp
std::vector<int> v = {1,2,3,4,5};
v.erase(std::remove_if(v.begin(), v.end(), [](int x){ return x%2==0; }), v.end());
for (int x : v) std::cout << x;   // ?
```
**A:** `135`. erase-remove deletes evens. (Part 9 §93)

**OP11.**
```cpp
constexpr int sq(int x) { return x*x; }
int arr[sq(3)]; std::cout << sizeof(arr)/sizeof(int);   // ?
```
**A:** `9`. `sq(3)` evaluated at compile time → array of 9. (Part 7 §71)

**OP12.**
```cpp
int x = 10; auto& r = x; auto v = x;
r = 20; v = 30;
std::cout << x;   // ?
```
**A:** `20`. `r` is a reference (alias for x → x becomes 20); `v` is a copy (changing it doesn't touch x). (Part 2 §13/§17)

**OP13.**
```cpp
std::optional<int> o;
std::cout << o.value_or(-1) << ' ';
o = 5;
std::cout << o.value_or(-1);   // ?
```
**A:** `-1 5`. Empty → default; then holds 5. (Part 9 §92)

**OP14.**
```cpp
struct A { A(){std::cout<<"A";} ~A(){std::cout<<"~A";} };
int main() { A a; { A b; } std::cout<<"|"; }   // ?
```
**A:** `AA~A|~A`. `a` then `b` constructed; `b` destroyed at inner scope end (`~A`), then `|`, then `a` at main's end (`~A`). (Part 4 §41)

**OP15.**
```cpp
unsigned char c = 255; c++;
std::cout << (int)c;   // ?
```
**A:** `0`. Unsigned wraps (255+1 mod 256 = 0) — defined behavior. (Part 2 §14)

**OP16.**
```cpp
std::variant<int, std::string> v = 42;
std::cout << std::holds_alternative<int>(v) << ' ';
v = "hi";
std::cout << v.index();   // ?
```
**A:** `1 1` (`true`, then index 1 = string). (Part 9 §92)

**OP17.**
```cpp
template<typename... A> int sum(A... a) { return (a + ... + 0); }
std::cout << sum(1,2,3) << ' ' << sum();   // ?
```
**A:** `6 0`. Fold with init 0; empty pack → 0. (Part 7 §69)

**OP18.**
```cpp
int x = 5;
int& f() { static int s = 0; return s; }
f() = 10; std::cout << f();   // ?
```
**A:** `10`. `f` returns a reference to a static; assigning through it persists. (Part 3 §25, Part 4 §41)

**OP19.**
```cpp
std::string s = "hello";
std::string_view sv = s;
s = "world!!!!!!!!!!!!!!";    // may reallocate
std::cout << sv;   // ?
```
**A:** **UB** — reassigning `s` may invalidate `sv`'s pointer (it views the old buffer). (Part 2 §22)

**OP20.**
```cpp
int arr[3] = {};
std::cout << arr[0] << arr[1] << arr[2];   // ?
```
**A:** `000`. `= {}` value-initializes all elements to 0 (contrast: no initializer = indeterminate → UB to read). (Part 2 §13)

*(Plus the ~20 output-prediction questions embedded one-per-chapter in Parts 1–12 — together a bank of ~50+ worked problems.)*

---

# 131. Comparison-Table Compendium

### Smart pointers (Part 5)
| | `unique_ptr` | `shared_ptr` | `weak_ptr` |
|---|---|---|---|
| Ownership | exclusive | shared (ref-counted) | none (observes) |
| Copyable | no (movable) | yes | yes |
| Overhead | ~zero | control block + atomic count | — |
| Use | default owner | genuine shared ownership | break cycles, caches |

### Containers (Part 9)
| Container | Lookup | Insert | Ordered | Invalidation (insert) |
|---|---|---|---|---|
| `vector` | O(1) idx | back amortized O(1) | by position | realloc → **all** |
| `deque` | O(1) idx | both ends O(1) | by position | ends: iters only |
| `list` | O(n) | anywhere O(1) | by position | none but erased |
| `map`/`set` | O(log n) | O(log n) | **sorted** | none |
| `unordered_*` | O(1) avg | O(1) avg | no | rehash: iters only |

### `move` vs `forward` (Part 8)
| | `std::move` | `std::forward<T>` |
|---|---|---|
| Cast | unconditional → rvalue | conditional (rvalue iff T says) |
| Use with | rvalue refs | forwarding refs only |
| Means | "definitely move" | "preserve category" |

### Memory orderings (Part 10)
| Ordering | Guarantee | Cost |
|---|---|---|
| `seq_cst` | global total order | high |
| `acquire`/`release` | happens-before edge | medium |
| `relaxed` | atomicity only | low |

### Error handling (Part 11)
| | Visible? | Cost | Ignorable? |
|---|---|---|---|
| Exceptions | no (hidden flow) | zero/throw-expensive | no |
| Error codes | yes | none | yes (use `[[nodiscard]]`) |
| `optional`/`expected` | yes (in type) | none | no |

### `const`/`constexpr`/`consteval`/`constinit` (Part 7)
| | Compile-time? | const? |
|---|---|---|
| `const` | no | yes |
| `constexpr` | if possible | var: yes / fn: no |
| `consteval` | always | n/a |
| `constinit` | init only | no |

### Polymorphism (Part 6/7)
| | Static (templates) | Dynamic (virtual) |
|---|---|---|
| Resolved | compile time | run time |
| Cost | zero | vtable indirection |
| Extensible at runtime | no | yes |

### Casts (Part 2 §14, Part 6 §59)
| Cast | Use | Checked? |
|---|---|---|
| `static_cast` | related-type, numeric | no |
| `dynamic_cast` | polymorphic downcast | **yes** (RTTI) |
| `const_cast` | add/remove const (red flag) | no |
| `reinterpret_cast` | bit reinterpretation (red flag) | no |

---

# 132. Language-Feature Timeline (C++98 → C++26)

| Standard | Year | Headline features |
|----------|------|-------------------|
| **C++98** | 1998 | The first ISO standard: templates, the STL (containers/iterators/algorithms), exceptions, namespaces, RTTI. |
| **C++03** | 2003 | Bug-fix release (value initialization clarified). |
| **C++11** | 2011 | ★The transformative release: `auto`, **move semantics & rvalue references**, **lambdas**, **smart pointers** (`unique`/`shared`/`weak`), `nullptr`, range-`for`, `constexpr`, **variadic templates**, the **threading library & memory model** (`thread`/`mutex`/`atomic`/`future`), `array`/`unordered_*`/`forward_list`, `override`/`final`/`=default`/`=delete`, `enum class`, `static_assert`, `decltype`, uniform `{}` init, `std::function`/`tuple`, `noexcept`, user-defined literals. |
| **C++14** | 2014 | Generic lambdas, lambda init-captures, `auto` return deduction, variable templates, relaxed `constexpr`, **`make_unique`**, `_t` trait aliases, binary literals. |
| **C++17** | 2017 | **Structured bindings**, **`if constexpr`**, **CTAD**, **fold expressions**, **`optional`/`variant`/`any`/`string_view`**, **`filesystem`**, parallel algorithms, inline variables, `[[nodiscard]]`/`[[maybe_unused]]`, **guaranteed copy elision**, `if`/`switch` init, `scoped_lock`, `shared_mutex`, `_v` trait aliases, `[*this]` capture. |
| **C++20** | 2020 | ★**Concepts**, **Ranges**, **Modules**, **Coroutines**, **three-way comparison `<=>`**, designated initializers, **`consteval`/`constinit`**, **`span`**, **`format`**, **`jthread`/`stop_token`**, `atomic<shared_ptr>`, latches/barriers/semaphores, constexpr `vector`/`string`, `[[likely]]`/`[[unlikely]]`, `using enum`, abbreviated function templates, chrono calendar/timezones. |
| **C++23** | 2024 (ISO/IEC 14882:2024, pub. Oct 19, 2024) | **`std::expected`**, **`import std;`**, **`std::generator`**, **`mdspan`**, `flat_map`/`flat_set`, ranges additions (`zip`, `enumerate`), **`std::print`/`println`**, **deducing `this`** (explicit object parameter), `if consteval`, `std::stacktrace`, multidimensional `[]`, `move_only_function`. |
| **C++26** | technical work completed by WG21 on 2026-03-28 | **Contracts** (`pre`/`post`/`contract_assert`), compile-time **Reflection**, **`std::execution`** (senders/receivers), **`std::simd`**, **`#embed`**, constexpr exceptions, **`std::inplace_vector`**, hazard pointers/RCU. *(Post-this-course's Jan-2026 knowledge cutoff; verify exact final contents and compiler support.)* |

> **Interview value:** knowing *which standard introduced a feature* is a common question and signals depth. The mega-milestones to remember: **C++11** (move/lambdas/smart pointers/threading — "modern C++ begins"), **C++17** (`optional`/`variant`/`string_view`/structured bindings/`if constexpr`), **C++20** (concepts/ranges/modules/coroutines — "the second revolution"), **C++23** (`expected`/`import std`), **C++26** (contracts/reflection).

---

# 133. Complexity Cheat Sheets

### Container operations (Part 9)
| Operation | `vector` | `deque` | `list` | `map`/`set` | `unordered_*` |
|-----------|----------|---------|--------|-------------|---------------|
| Random access `[i]` | O(1) | O(1) | — | — | — |
| Insert/erase **front** | O(n) | **O(1)** | O(1) | — | — |
| Insert/erase **back** | amort O(1) | O(1) | O(1) | — | — |
| Insert/erase **middle** | O(n) | O(n) | **O(1)**† | O(log n) | O(1) avg |
| Find by value/key | O(n) | O(n) | O(n) | O(log n) | **O(1) avg** |
| Memory locality | excellent | good | poor | poor | poor |

† given the iterator; finding the position is O(n) for `list`.

### Algorithms (Part 9 §93)
| Algorithm | Complexity | Notes |
|-----------|-----------|-------|
| `sort` | O(n log n) | introsort; not stable; needs random-access |
| `stable_sort` | O(n log n) | stable; extra memory |
| `partial_sort` / `nth_element` | O(n log k) / **O(n)** avg | top-k / median |
| `find` / `count` / `for_each` | O(n) | linear scan |
| `binary_search` / `lower_bound` | O(log n) | **sorted range** required |
| `accumulate` / `reduce` | O(n) | `reduce` parallelizable |
| heap ops (`push`/`pop_heap`) | O(log n) | `make_heap` O(n) |
| `unique` / `reverse` / `rotate` | O(n) | |

### Smart-pointer costs (Part 5)
- `unique_ptr`: zero overhead (same as raw pointer).
- `shared_ptr`: control-block allocation (one with `make_shared`), atomic increment/decrement per copy/destroy, 2× pointer size.
- Virtual call (Part 6): ~2 loads + indirect call, usually defeats inlining.

---

# 134. Checklists

### Modern C++ habits checklist
- [ ] **RAII** for every resource; no manual `new`/`delete`, `lock`/`unlock` (Part 4 §40, Part 5).
- [ ] **Rule of Zero** — compose RAII members; write special members only in resource wrappers (Part 4 §39).
- [ ] **`unique_ptr` by default**, `shared_ptr` only for genuine shared ownership, raw pointers non-owning only (Part 5).
- [ ] **`make_unique`/`make_shared`** instead of bare `new` (Part 5 §48/§50).
- [ ] **`const` correctness** everywhere it applies (Part 2 §19).
- [ ] **Return by value** (trust RVO); never `return std::move(local)` (Part 8 §82).
- [ ] **`noexcept`** on moves, destructors, swaps (Part 8 §79, Part 11 §107).
- [ ] **Algorithms/ranges** over raw loops (Part 9 §93–94).
- [ ] **`optional`/`expected`** for expected failures; exceptions for the exceptional (Part 11 §109).
- [ ] **`override`** on every override; **`final`** where appropriate (Part 6 §59).
- [ ] **`enum class`**, named casts (not C-casts), no macros where `constexpr`/templates work (Part 2 §14, Part 7).
- [ ] **`std::move` only on rvalue refs / done-with lvalues**; **`std::forward` only on forwarding refs** (Part 8 §81).

### Production readiness checklist
- [ ] Builds with **`-Wall -Wextra -Werror`** (warnings as errors).
- [ ] Tests run under **ASan + UBSan** and (if concurrent) **TSan** in CI (Part 11 §113).
- [ ] **Static analysis** (clang-tidy) and **formatting** (clang-format) gated.
- [ ] **Unit tests** with adequate coverage; mocks via interfaces + DI (Part 12 §121).
- [ ] **Dependencies pinned** (manifest/lock files committed) (Part 12 §120).
- [ ] **No data races** (Part 10) — shared mutable state synchronized; locks RAII-managed and consistently ordered.
- [ ] **No UB** — no signed overflow, OOB, uninitialized reads, lifetime violations (Part 11 §110).
- [ ] **Exception safety** documented (which guarantee); no leaks on throw paths (Part 11 §108).
- [ ] **Logging** with levels; no hot-path logging (Part 12 §122).
- [ ] **Reproducible builds** (CMake presets, pinned toolchain) (Part 12 §119–120).

### Code-review checklist
- [ ] **Ownership & lifetime**: who owns each resource? Any dangling/use-after-free/raw owning pointers? (Part 2 §17, Part 5)
- [ ] **Exception safety**: guarantee provided? Leak on throw? Moves/destructors `noexcept`? (Part 11 §108)
- [ ] **Thread safety**: shared mutable data synchronized? Data race? Deadlock-safe lock ordering? (Part 10)
- [ ] **UB**: overflow, OOB, uninitialized, lifetime, strict-aliasing? (Part 11 §110)
- [ ] **`const` correctness** and **parameter passing** appropriate? (Part 2 §19, Part 3 §26)
- [ ] **API design**: clear ownership in signatures, `[[nodiscard]]`, `explicit`, self-documenting? (Part 3, Part 4 §35)
- [ ] **Slicing / virtual destructor** if polymorphic? (Part 6 §36/§62)
- [ ] **Tests** included and passing under sanitizers?

---

# 135. Common Mistakes, Memory Tricks & Key Takeaways

### The most common C++ mistakes (and the fix)
1. Forgetting a **virtual destructor** on a polymorphic base → `delete base*` is UB. *Fix: `virtual ~Base() = default;`* (Part 4 §36)
2. **Dangling references/pointers** — returning a reference to a local, a `string_view` over a temporary. *Fix: ownership discipline; understand lifetime.* (Part 2 §17)
3. `return std::move(local)` — **pessimizes** RVO. *Fix: `return local;`.* (Part 8 §82)
4. **Iterator invalidation** — using an iterator/pointer after `vector` reallocation. *Fix: `reserve`, or re-acquire.* (Part 9 §88)
5. `map[key]` to **check** a value — silently inserts. *Fix: `find`/`contains`.* (Part 9 §89)
6. **Forgetting `std::move`** in a move constructor (named rvalue ref is lvalue → copies). *Fix: `std::move` members, or Rule of Zero.* (Part 8 §77)
7. **`shared_ptr` cycles** → leak. *Fix: `weak_ptr` for back-references.* (Part 5 §51)
8. **Non-`noexcept` moves** → `vector` copies on growth. *Fix: mark moves `noexcept`.* (Part 8 §79)
9. **Signed/unsigned** comparison and reverse-loop bugs. *Fix: consistent signedness, iterators.* (Part 2 §14)
10. **Data races** — unsynchronized shared mutable state. *Fix: atomics/mutexes; run TSan.* (Part 10 §97)
11. **`std::move` on a `const`** — silently copies. *Fix: don't `const` what you'll move.* (Part 8 §78)
12. **`{}` vs `()`** init surprise (`vector{10}` ≠ `vector(10)`). *Fix: know the initializer_list preference.* (Part 4 §35)
13. **Slicing** — passing/storing polymorphic objects by value. *Fix: reference/pointer/`unique_ptr`.* (Part 6 §62)
14. **Capturing `[&]`/`[this]`** in a lambda that outlives the scope/object. *Fix: capture by value / `[*this]`.* (Part 7 §73)
15. **Catch by value** — slices exceptions. *Fix: `catch (const E&)`.* (Part 11 §107)

### Memory tricks (mnemonics)
- **"Rule of Zero"** — the best Rule of Five is no Rule of Five.
- **"`std::move` moves nothing"** — it's a cast (`rvalue_cast`); the move ctor does the work.
- **"Named rvalue ref = lvalue"** — once it has a name, you must `move` it again.
- **"`move` on rvalue refs, `forward` on forwarding refs."**
- **"lvalue-ref wins"** — reference collapsing: only `&& &&` → `&&`.
- **"`map[]` inserts"** — use `find`/`contains` to peek.
- **"`vector` realloc kills all iterators"**; node containers keep references.
- **"A data race is UB, not a wrong value."**
- **"Works in debug, breaks in release ⇒ UB."**
- **"Prefer composition over inheritance; inherit interfaces, compose implementation."**
- **"Sort needs random access"** — that's why not on `list`.
- **"`std::greater` ⇒ min-heap"** (it inverts the ordering).
- **"Profile before optimizing"** (Knuth).

### Key takeaways (the soul of the course)
1. **C++'s core bargain**: maximal control + zero-overhead abstraction, paid for with responsibility (UB exists because you opted out of safety checks for speed). (Part 1 §1, Part 11 §110)
2. **RAII is the master idea** — tie resources to lifetimes; it underlies smart pointers, locks, exception safety, the Rule of Zero. If you internalize one thing, it's this. (Part 4 §40)
3. **Modern C++ pushes correctness into the type system and tooling** — smart pointers (can't leak), `const` (can't mutate), concepts (readable errors), sanitizers (catch UB) — so you don't rely on remembering. *That's the shift from competitive-programming C++ to production C++ this course set out to teach.* (Part 12 §124)
4. **Value semantics + move** make C++ efficient *and* safe — return by value freely (RVO), move what you're done with, and understand that `move`/`forward` are casts. (Part 8)
5. **The STL is a coherent design** (containers + algorithms + iterators), not a grab-bag — once you see the iterator as the glue, it's legible. (Part 9 §86)
6. **Undefined behavior is the recurring villain** — understand that the compiler *weaponizes* it, eliminate it (don't tolerate it), and let sanitizers catch it. (Part 11 §110, §113)
7. **Prefer composition over inheritance; depend on abstractions** (SOLID/DIP) — design for change and testability. (Part 6 §64, Part 12 §118)

---

# 136. Closing

You began this course as a competitive programmer who knew C++ *syntax* — who could solve LeetCode but hadn't built the conceptual and production depth that industrial C++ demands. Across thirteen parts and 130+ chapters, the course traced the full arc:

- **Parts 1–3** — *from source to running code*: how compilation, linking, and the object model actually work; what memory *is*; how functions and overloading resolve.
- **Parts 4–5** — *lifetime and ownership*: RAII, the Rule of Zero, and smart pointers — the heart of C++'s resource discipline.
- **Parts 6–8** — *the two polymorphisms and value semantics*: inheritance and vtables; templates and concepts; the rigorous mechanics of move and perfect forwarding.
- **Part 9** — *the STL*: the cathedral built from those bricks.
- **Parts 10–11** — *concurrency and robustness*: the memory model, the synchronization toolkit, and the rigorous theory of undefined behavior plus the tooling that catches it.
- **Part 12** — *engineering at scale*: patterns, SOLID, build systems, testing, and the production discipline.
- **Part 13** — *this* — the consolidated reference and revision toolkit.

The throughline, restated one final time: **modern C++ is the art of getting maximal performance and control while pushing correctness into the type system and the tooling**, so that the things you used to have to *remember* (free this, unlock that, don't read freed memory, synchronize that access) become things the language and your build pipeline *enforce*. RAII, smart pointers, `const`, concepts, value semantics, sanitizers — each is a way to make a class of bug *impossible* or *automatically caught*, rather than merely *avoided by being careful*.

That is the bridge from competitive C++ to production C++. You now have the map. The rest is building — read real codebases (LLVM, the standard library implementations, well-regarded open source), write code that exercises these ideas, run it under sanitizers, and let the compiler and the tooling teach you the rest. Keep the references in this part close, and revisit the cited chapters whenever a concept feels thin.

> *"C++ is a language for people who know what they are doing... and who are willing to learn what that means."*
> — paraphrasing the spirit of **Bjarne Stroustrup**, who has often emphasized that C++ rewards understanding: it gives you the tools and trusts you to use them well. This course has been about earning that trust.

**End of the Modern C++ Complete Course — Parts 1 through 13.**

---

> **The complete series:** Part 1 (Source to Executable) · Part 2 (Object Model & Values) · Part 3 (Functions & Namespaces) · Part 4 (Classes & Lifetime) · Part 5 (Memory & Ownership) · Part 6 (Inheritance & Polymorphism) · Part 7 (Generic Programming) · Part 8 (Value Semantics) · Part 9 (The STL) · Part 10 (Concurrency) · Part 11 (Robustness & Tooling) · Part 12 (Engineering at Scale) · Part 13 (Appendices). Use Part 13 as your standing reference; revisit the cited parts for depth.
