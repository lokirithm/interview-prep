# Modern C++ — Complete Course Notes

# Part 8 — Value Semantics Deep Dive

> Continues from **Part 7 — Generic Programming**. Three earlier promises come due here. Part 4 §38 introduced move *operations* but deferred the machinery. Part 7 §69 wrote `std::forward<Args>(args)...` and said "the full mechanics are Part 8." And throughout, "rvalue," "temporary," and "value category" were used loosely. This part makes all of it rigorous: **what an expression's value category actually is**, what `std::move` and `std::forward` *really do* (they are casts — they move and forward *nothing*), how **forwarding references** and **reference collapsing** enable **perfect forwarding**, why **copy elision / RVO** makes returning big objects by value free, and the **move-semantics traps** that bite even experienced engineers. This is the most subtle region of the core language, and getting it precisely right is what separates "I use `std::move`" from "I know exactly what `std::move` does and when it silently does nothing."

---

## How to read this part

The whole part rests on one distinction the language draws about *expressions* (not types, not variables — **expressions**):

- Some expressions name a persistent object you could take the address of — an **lvalue** ("I have identity").
- Some expressions are about-to-disappear values — **rvalues** ("I'm a temporary; feel free to gut me").

Move semantics is, at its core, *"if the source is an rvalue (about to die), steal its guts instead of copying them."* So before you can understand `std::move`, moves, or forwarding, you must be able to look at any expression and say "lvalue or rvalue?" — and understand that `std::move` is just a **cast that says 'treat this as an rvalue.'** Everything else follows.

We build strictly bottom-up:
- **§76–77** define the value-category taxonomy and rvalue references (what binds to what).
- **§78–79** explain `std::move` (a cast) and the move operations it enables, completing Part 4 §38.
- **§80–81** add the *generic* layer: forwarding references, reference collapsing, and `std::forward` — finishing Part 7's `make_unique` pattern.
- **§82** explains copy elision/RVO (why return-by-value is free).
- **§83** collects the traps — including the one almost everyone commits (`return std::move(local)`).

> **Prerequisites we lean on heavily:** Part 2 §17 (references — lvalue/`const&` binding, lifetime extension), Part 4 §37–38 (copy/move special members, the moved-from state, `noexcept` moves and vector growth), §39 (Rule of Five), Part 7 §67–69 (template deduction, variadics — forwarding references *are* deduction).

## Table of contents (Part 8)

76. [Value Categories](#76-value-categories)
77. [Rvalue References](#77-rvalue-references)
78. [`std::move`](#78-stdmove)
79. [Move Semantics in Depth](#79-move-semantics-in-depth)
80. [Forwarding References & Reference Collapsing](#80-forwarding-references--reference-collapsing)
81. [Perfect Forwarding & `std::forward`](#81-perfect-forwarding--stdforward)
82. [Copy Elision, RVO, and NRVO](#82-copy-elision-rvo-and-nrvo)
83. [Move Semantics Traps](#83-move-semantics-traps)
84. [Part 8 Cheat Sheet](#84-part-8-cheat-sheet)
85. [Sources & Further Reading](#85-sources--further-reading)

---

# 76. Value Categories

## Concept overview

### Why value categories exist

Every **expression** in C++ has both a *type* (e.g., `int`) and a **value category**. The value category answers two orthogonal questions about the expression:

1. **Does it have identity?** — i.e., is it a distinguishable object with an address you could (in principle) take?
2. **Can it be moved from?** — i.e., is it a temporary/expiring value whose resources can be safely stolen?

These two yes/no questions generate the C++11 value-category taxonomy. The reason this matters at all: **overload resolution (Part 3 §28) uses value category to choose between copy and move** — an rvalue argument selects a move constructor, an lvalue selects a copy. So value categories *are* the mechanism by which move semantics is triggered.

### The taxonomy

```
                         expression
                        /          \
                  glvalue           rvalue
                 (has identity)   (movable)
                 /        \       /       \
            lvalue       xvalue          prvalue
          (identity,   (identity,       (no identity,
           not movable) movable)         movable)
                          \             /
                           (both are rvalues)
```

The three leaf categories, by the two properties:

| Category | Has identity? | Movable? | What it is |
|----------|:---:|:---:|------------|
| **lvalue** | yes | no | a named, persistent object — "locator value" |
| **xvalue** | yes | **yes** | an "eXpiring value" — has identity but is about to be moved from |
| **prvalue** | no | **yes** | a "pure rvalue" — a temporary/literal with no identity |

And the two umbrella categories:
- **glvalue** (generalized lvalue) = lvalue ∪ xvalue = *"has identity."*
- **rvalue** = xvalue ∪ prvalue = *"can be moved from."*

> **The practical takeaway:** when people say "rvalue," they mean "xvalue or prvalue" — the things that bind to `T&&` and trigger moves. When they say "lvalue," they mean "a named thing you can't (implicitly) move from." The middle category, **xvalue**, is the clever bit C++11 added: something that *has* a name/identity but that you've explicitly marked as movable. `std::move(x)` produces an xvalue — that's literally all `std::move` does (§78).

### How to identify an expression's category

You rarely need to recite the taxonomy; you need to *classify expressions on sight*. The practical rules:

**lvalues** (named, addressable):
```cpp
int x = 5;
x;            // lvalue — it's a named variable
*p;           // lvalue — dereference yields an lvalue
arr[i];       // lvalue — subscript of an lvalue array
++x;          // lvalue — PRE-increment returns an lvalue
"hello";      // lvalue — string literals are lvalues (they're char arrays with addresses!)
f();          // lvalue IF f returns T& (an lvalue reference)
```

**prvalues** (temporaries, literals, by-value results):
```cpp
42;           // prvalue — integer literal (string literals are the exception — they're lvalues)
x + y;        // prvalue — arithmetic result is a temporary
x++;          // prvalue — POST-increment returns the old value as a temporary
f();          // prvalue IF f returns T (by value)
std::string("hi");  // prvalue — a temporary object
this;         // prvalue — 'this' is a pointer rvalue
[]{};         // prvalue — a lambda expression
```

**xvalues** (expiring — have identity but marked movable):
```cpp
std::move(x);          // xvalue — the canonical way to make one
static_cast<T&&>(x);   // xvalue — what std::move expands to
f();                   // xvalue IF f returns T&& (an rvalue reference)
std::move(arr)[i];     // xvalue — subscript of an rvalue
```

> **The two famous surprises:** (1) **a string literal `"hello"` is an lvalue** (it's a `const char[6]` array living in `.rodata`, Part 2 §15 — it has an address), even though it "feels" like a temporary. (2) **post-increment `x++` is a prvalue** but **pre-increment `++x` is an lvalue** — `++x` returns the modified object itself (you can write `++x = 5`), while `x++` returns a temporary copy of the old value. These two appear constantly in "predict the category / which overload" interview questions.

### Why the category, not the type, decides moves

A critical subtlety that §77 builds on: **value category is a property of the *expression*, not the *type*.** The same variable can be an lvalue in one expression and an rvalue in another:

```cpp
std::string s = "hello";
foo(s);              // 's' here is an LVALUE expression → copy
foo(std::move(s));   // 'std::move(s)' is an XVALUE expression → move
//   ^ same variable s, but the EXPRESSION's category differs → different overload selected
```

This is *why* `std::move` is needed: a named variable is always an lvalue *as an expression* (even if its type is `std::string&&` — see §77's central surprise), so to get move behavior you must produce an rvalue expression from it, which `std::move` does by casting.

## Real-world relevance

- **Value categories drive every move-vs-copy decision** in your programs and in the STL — passing a temporary to `push_back` moves; passing a named variable copies (unless you `std::move` it).
- **Overload sets** (`const T&` vs `T&&`, e.g. `push_back(const T&)` and `push_back(T&&)`) select by value category — understanding categories explains *which* overload runs.
- **Compiler diagnostics** like "cannot bind rvalue reference to lvalue" are direct value-category errors; you can't fix them without understanding the categories.

## Interview relevance

#### Easy

- What are lvalues and rvalues, informally? What two questions define the value-category taxonomy?
- Is `"hello"` an lvalue or an rvalue?

#### Medium

- What is an xvalue, and how do you create one? How does it differ from a prvalue and an lvalue?
- Why is `++x` an lvalue but `x++` a prvalue?

#### Hard

- Explain the full value-category taxonomy (glvalue/prvalue, lvalue/xvalue/prvalue) in terms of identity and movability. Then explain why value category is a property of the *expression* rather than the *type*, and why that's exactly why `std::move` is necessary.

##### Output prediction question

```cpp
#include <iostream>
void f(int&)        { std::cout << "lvalue\n"; }
void f(int&&)       { std::cout << "rvalue\n"; }
int main() {
    int x = 5;
    f(x);              // (A)
    f(5);              // (B)
    f(x + 1);          // (C)
    f(++x);            // (D)
    f(x++);            // (E)
}
```

**Expected output:**
```
lvalue
rvalue
rvalue
lvalue
rvalue
```

**Reasoning.** (A) `x` is an lvalue → `f(int&)`. (B) `5` is a prvalue (rvalue) → `f(int&&)`. (C) `x + 1` is a prvalue (arithmetic temporary) → rvalue. (D) `++x` returns the modified object as an **lvalue** → `f(int&)`. (E) `x++` returns the old value as a **prvalue** → `f(int&&)`. **Common mistake:** swapping (D) and (E). **Interview tip:** pre-increment yields an lvalue (the object itself, assignable: `++x = 7`); post-increment yields a prvalue (a temporary copy of the old value).

---

# 77. Rvalue References

## Concept overview

### The binding rules

C++11 added **rvalue references** (`T&&`) to give us a way to bind to — and detect — rvalues, which is what enables move semantics. The complete binding picture (extending Part 2 §17):

```cpp
int x = 5;
int&        lref  = x;            // lvalue ref → binds to LVALUES only
// int&     bad   = 5;            // ERROR: can't bind non-const lvalue ref to an rvalue
const int&  clref = 5;            // const lvalue ref → binds to BOTH (and extends temporary lifetime)
int&&       rref  = 5;            // rvalue ref → binds to RVALUES only
// int&&    bad2  = x;            // ERROR: can't bind rvalue ref to an lvalue
int&&       rref2 = std::move(x); // OK: std::move(x) is an rvalue (xvalue)
```

| Reference type | Binds to lvalues? | Binds to rvalues? |
|----------------|:---:|:---:|
| `T&` (lvalue ref) | **yes** | no |
| `const T&` (const lvalue ref) | **yes** | **yes** (extends lifetime) |
| `T&&` (rvalue ref) | no | **yes** |

The point of `T&&`: it lets a function say "I'll only take temporaries/movable things" — which is exactly the signature of a move constructor (`T(T&&)`) and the "sink" half of an overload set.

### The central surprise: a named rvalue reference is an lvalue

This is the most important — and most counterintuitive — fact in the entire part, and it trips up nearly everyone:

> **An rvalue reference *variable* is itself an lvalue expression.** Once an rvalue reference has a *name*, using that name is an lvalue (it has identity — you can take its address), even though its *type* is `T&&`.

```cpp
void process(std::string&& s) {       // s is an rvalue reference (binds only to rvalues)
    // BUT inside here, the expression 's' is an LVALUE (it has a name!)
    other(s);                          // calls other(const std::string&) — COPIES, not moves!
    other(std::move(s));               // NOW it's an rvalue again → moves
}
```

Why does this matter so much? Because in a move constructor, the parameter `other` (type `T&&`) is an lvalue inside the body — so to actually *move* its members, you must `std::move` them again:

```cpp
class Buffer {
    std::vector<int> data_;
public:
    Buffer(Buffer&& other) noexcept
        : data_(std::move(other.data_)) {}   // WITHOUT std::move, data_ would be COPIED!
    //         ^^^^^^^^^ 'other' is named → lvalue → other.data_ is an lvalue → need std::move
};
```

The rationale is actually a *safety* feature: if a named rvalue reference were automatically treated as an rvalue, you could accidentally move from it multiple times (the first move would gut it, leaving the rest with garbage). By requiring an explicit `std::move` each time, the language forces you to acknowledge "I am moving from this *now*," and the variable stays a normal (lvalue) name everywhere else. **Identity is about whether the expression has a name; movability is something you opt into per-use with `std::move`.**

## Bad → Better → Best

**Bad** — move constructor that forgets to `std::move` members (silently copies):
```cpp
class Widget {
    std::string name_;
    std::vector<int> data_;
public:
    Widget(Widget&& o) noexcept
        : name_(o.name_), data_(o.data_) {}   // o is named → lvalue → these COPY, not move!
};
```

**Better** — `std::move` each member:
```cpp
Widget(Widget&& o) noexcept
    : name_(std::move(o.name_)), data_(std::move(o.data_)) {}   // actually moves
```

**Best** — Rule of Zero (Part 4 §39): don't write the move at all; let the compiler generate it correctly:
```cpp
class Widget {
    std::string name_;
    std::vector<int> data_;
    // No special members declared → compiler generates a correct move (it std::moves each member for you).
};
```

## Real-world relevance

- **The "named rvalue ref is an lvalue" rule** is *the* reason move constructors `std::move` their members, and the source of the classic "my move constructor secretly copies" bug.
- **Move-only types** (`unique_ptr`, `std::thread`, `std::future`) use `T&&` parameters to express "you must hand me a temporary or explicitly moved value."
- **The Rule of Zero** sidesteps the whole hazard by never hand-writing moves — which is why §79's best practice is "don't write special members unless you manage a raw resource."

## Interview relevance

#### Easy

- What does `T&&` bind to that `T&` doesn't?
- Why can `const T&` bind to a temporary but `T&` cannot?

#### Medium

- Why is a named rvalue reference an lvalue? Give the move-constructor consequence.
- Inside `void f(std::string&& s)`, does `other(s)` move or copy `s`? Why?

#### Hard

- Explain the rule "a named rvalue reference is an lvalue expression," why the language is designed this way (the multiple-move safety argument), and how it forces move constructors to `std::move` their members. Then show the bug that results from forgetting.

##### Output prediction question

```cpp
#include <iostream>
#include <string>
void sink(const std::string&) { std::cout << "copy\n"; }
void sink(std::string&&)      { std::cout << "move\n"; }
void relay(std::string&& s) {
    sink(s);                 // (A) — s is a named rvalue ref
    sink(std::move(s));      // (B)
}
int main() {
    relay("temp");           // pass a temporary (rvalue) to relay
}
```

**Expected output:**
```
copy
move
```

**Reasoning.** `relay("temp")` binds `s` (an `std::string&&`) to the temporary. Inside `relay`: (A) `sink(s)` — `s` is a **named** rvalue reference, so the expression `s` is an **lvalue** → selects `sink(const std::string&)` → `copy`. (B) `sink(std::move(s))` — `std::move` casts `s` back to an rvalue (xvalue) → selects `sink(std::string&&)` → `move`. **Common mistake:** expecting both to print `move` because `s`'s *type* is `std::string&&`. **Interview tip:** the type is `&&`, but the *expression* `s` is an lvalue because it has a name — you must `std::move` again to recover the rvalue category.

---

# 78. `std::move`

## Concept overview

### What `std::move` actually is

This is the single most-misunderstood function in C++, and the correction is liberating: **`std::move` does not move anything. It does not touch the object. It performs no work at runtime. It is purely a *cast* — it casts its argument to an rvalue reference (producing an xvalue), which then *allows* a move constructor or move assignment to be selected.** The actual moving (stealing of resources) is done by whatever move operation the cast then selects.

Its implementation is essentially:

```cpp
template <typename T>
constexpr std::remove_reference_t<T>&& move(T&& x) noexcept {
    return static_cast<std::remove_reference_t<T>&&>(x);   // that's the whole thing — a cast
}
```

So `std::move(obj)` ≡ `static_cast<RemoveRef<decltype(obj)>&&>(obj)` — a compile-time recategorization of the expression to an rvalue. At `-O0` it might emit a no-op function call; at any optimization level it vanishes entirely. **It is better named `rvalue_cast` or `move_if_you_can`** — Stroustrup and others have lamented the name precisely because it implies an action it doesn't perform.

```cpp
std::string a = "hello";
std::string b = std::move(a);   // std::move(a) is just (std::string&&)a — an rvalue expression.
                                // This rvalue selects string's MOVE constructor → b steals a's buffer.
                                // a is now valid-but-unspecified (Part 4 §38), typically empty.
```

### What it enables and what it doesn't

`std::move` *enables* a move by changing the expression's value category. But:
- **If the type has no move operations**, `std::move(x)` selects the *copy* operation (the rvalue still binds to `const T&`) — so `std::move` on a non-movable type silently copies. No error, no benefit.
- **If the object is `const`**, `std::move(constObj)` produces a `const T&&`, which **cannot** bind to a `T&&` move constructor (which takes a *non-const* rvalue ref) but **can** bind to a `const T&` copy constructor → it **copies**. This is the silent "moving a const object copies" trap (§83).

```cpp
const std::string cs = "data";
std::string s = std::move(cs);   // std::move(cs) is 'const std::string&&' → binds to COPY ctor.
                                 // SILENTLY COPIES. The const defeats the move. No warning.
```

### When to use `std::move`

Use `std::move` when you have an **lvalue** (named object) that you are **done with** and want to transfer its resources:

```cpp
std::vector<std::string> v;
std::string name = computeName();
v.push_back(std::move(name));    // we're done with 'name' → move it in (no copy of its buffer)
// don't read name's value after this (valid-but-unspecified)

// In a setter (the "sink" idiom from Part 3 §26):
void setName(std::string n) { name_ = std::move(n); }   // move the parameter into the member
```

**Do NOT** `std::move`:
- a `const` object (it copies — §83),
- something you'll use again (you'd leave it in an unspecified state),
- a local variable you're *returning* (it pessimizes RVO — the most common mistake, §82/§83),
- a forwarding reference (use `std::forward` instead — §81).

## Bad → Better → Best

**Bad** — copying when you're done with the source; `std::move` on a const (copies anyway):
```cpp
std::string name = make();
v.push_back(name);            // COPIES name's buffer needlessly (we never use name again)
const std::string c = make();
v.push_back(std::move(c));    // std::move on const → still COPIES (silent), and now misleading
```

**Better** — `std::move` a non-const lvalue you're done with:
```cpp
std::string name = make();
v.push_back(std::move(name)); // moves the buffer; name is now empty (fine, we're done)
```

**Best** — let RVO/sink handle it; only `std::move` genuine give-aways:
```cpp
void addName(std::string n) { names_.push_back(std::move(n)); }  // sink: move the by-value param in
addName(make());              // make()'s temporary moves into n (or elides), then moves into the vector
```

## Real-world relevance

- **`std::move` into containers** (`push_back`/`emplace_back`/`insert`) avoids copying large elements — a routine, important optimization.
- **The sink idiom** (Part 3 §26) — take by value, `std::move` into the member — is the standard modern setter/constructor pattern, built entirely on `std::move`.
- **The "`std::move` does nothing by itself" clarification** is the #1 conceptual correction in code review and interviews; people sprinkle `std::move` expecting magic speedups.

## Interview relevance

#### Easy

- Does `std::move` move anything? What does it actually do?
- When should you use `std::move`?

#### Medium

- What happens when you `std::move` a `const` object? Why?
- What happens when you `std::move` an object whose type has no move operations?

#### Hard

- Write `std::move` from scratch and explain each piece (`remove_reference`, the `static_cast` to `&&`, `noexcept`). Then explain three situations where `std::move` silently does nothing useful (const object, no-move type, returning a local) and what to do instead.

##### Output prediction question

```cpp
#include <iostream>
#include <string>
struct Tracker {
    std::string id;
    Tracker(std::string s) : id(std::move(s)) {}
    Tracker(const Tracker& o) : id(o.id) { std::cout << "copy\n"; }
    Tracker(Tracker&& o) noexcept : id(std::move(o.id)) { std::cout << "move\n"; }
};
int main() {
    Tracker a("x");
    Tracker b = std::move(a);          // (1)
    const Tracker c("y");
    Tracker d = std::move(c);          // (2)
}
```

**Expected output:**
```
move
copy
```

**Reasoning.** (1) `std::move(a)` casts `a` to a non-const rvalue → binds to the **move** constructor → `move`. (2) `std::move(c)` where `c` is **const** produces a `const Tracker&&`, which *cannot* bind to `Tracker(Tracker&&)` (non-const rvalue ref) but *can* bind to `Tracker(const Tracker&)` → the **copy** constructor runs → `copy`. **Common mistake:** expecting (2) to print `move` because `std::move` was written. **Interview tip:** `std::move` on a `const` object is a silent copy — `const` and move are incompatible, and the compiler quietly falls back to copy.

---

# 79. Move Semantics in Depth

## Concept overview

> This completes Part 4 §38 with the now-rigorous foundation of §76–78. The *what* (move operations transfer resources) was covered there; here is the *complete how and when*.

### When moves happen (the full list)

A move operation (move constructor or move assignment) is selected when the source expression is an **rvalue** (§76). Concretely, moves happen for:

1. **Temporaries**: `v.push_back(std::string("hi"))` — the temporary is a prvalue → moved in.
2. **Explicitly moved lvalues**: `v.push_back(std::move(name))` — `std::move` makes it an xvalue.
3. **Returned local variables** (when not elided): `return localString;` — the local is treated as an rvalue in the return statement (the "implicit move on return," §82).
4. **Function results returned by value** used to initialize: `std::string s = makeString();`.

### Writing a correct move operation

Building on Part 4 §38 and §77 (named rvalue refs are lvalues). The canonical pattern uses `std::exchange` for clarity:

```cpp
#include <utility>
class Buffer {
    int* data_ = nullptr;
    size_t size_ = 0;
public:
    // Move constructor: steal the source's resources, null out the source.
    Buffer(Buffer&& o) noexcept
        : data_(std::exchange(o.data_, nullptr)),   // take o.data_, set o.data_ = nullptr
          size_(std::exchange(o.size_, 0)) {}        // take o.size_, set o.size_ = 0

    // Move assignment: release ours, steal theirs, leave them empty.
    Buffer& operator=(Buffer&& o) noexcept {
        if (this != &o) {                            // guard self-move
            delete[] data_;                          // release our current resource
            data_ = std::exchange(o.data_, nullptr); // steal
            size_ = std::exchange(o.size_, 0);
        }
        return *this;
    }
    ~Buffer() { delete[] data_; }                    // deleting nullptr is safe → moved-from is fine
};
```

`std::exchange(obj, newVal)` sets `obj = newVal` and returns the *old* value — perfect for "take the old, reset to empty" in one expression.

### The moved-from state (precisely)

After being moved from, an object is in a **valid but unspecified** state. Precisely (Part 4 §38):
- It is still a *valid object* — its destructor will run correctly, and you may **assign** a new value to it.
- Its *value* is unspecified — don't rely on it (standard library types are typically left empty, but that's not guaranteed by the standard, only by convention/QoI).
- The *one guarantee you can rely on*: it's safe to **destroy** or **reassign**. Reading its value or calling operations with preconditions (e.g., `front()` on a possibly-empty container) is a bug.

> **`std::unique_ptr` is the exception** (Part 5 §47): a moved-from `unique_ptr` is *specifically* guaranteed null, stronger than the general rule. Most other types only promise "valid but unspecified."

### `noexcept` moves and the vector-growth decision (completing Part 4 §38)

Why move operations should be `noexcept`, now with the full mechanism: when `std::vector` reallocates (grows beyond capacity), it must move its elements to the new buffer. But it offers the **strong exception guarantee** — if anything throws mid-reallocation, the vector must be left unchanged. If an element's move constructor *can throw*, then a throw partway through moving would leave some elements moved (gutted) and the operation un-rollback-able. So:

> **`std::vector` will only *move* elements during reallocation if their move constructor is `noexcept`. Otherwise it *copies* them** (copies don't modify the source, so a throw is recoverable). It uses `std::is_nothrow_move_constructible` (Part 7 §72) to decide. The consequence: **a non-`noexcept` move constructor silently degrades your type to copy-on-grow inside every `std::vector`** — a real, measurable performance loss. Always mark moves `noexcept`.

```cpp
struct Slow { Slow(Slow&&) /* not noexcept */ { } };   // vector COPIES these on growth → slow
struct Fast { Fast(Fast&&) noexcept { } };             // vector MOVES these on growth → fast
```

### Moves don't always beat copies

A nuance worth stating: **move is only faster than copy when the type owns a separately-allocated resource** (a heap buffer, a handle). For a type that's just a bunch of `int`s (a `Point{x,y}`), there's nothing to "steal" — its move is identical to its copy (a memberwise copy of the ints). `std::move` on such a type is harmless but pointless. Move pays off for `std::string`, `std::vector`, `unique_ptr` — types where copying means a deep copy / allocation.

## Bad → Better → Best

**Bad** — non-`noexcept` move (vector copies on growth), no self-move guard:
```cpp
class Big {
    std::vector<int> d_;
public:
    Big(Big&& o) : d_(std::move(o.d_)) {}            // NOT noexcept → vector copies it on reallocation
    Big& operator=(Big&& o) { d_ = std::move(o.d_); return *this; }  // self-move? (vector handles it here)
};
```

**Better** — `noexcept` moves:
```cpp
class Big {
    std::vector<int> d_;
public:
    Big(Big&& o) noexcept : d_(std::move(o.d_)) {}
    Big& operator=(Big&& o) noexcept { d_ = std::move(o.d_); return *this; }
};
```

**Best** — Rule of Zero (Part 4 §39): all-RAII members → correct, `noexcept` moves for free:
```cpp
class Big {
    std::vector<int> d_;      // vector's move is noexcept → Big's generated move is noexcept too
    std::string name_;
    // No special members → compiler generates noexcept moves automatically. Nothing to get wrong.
};
```

## Real-world relevance

- **The `noexcept`-move/vector-growth interaction** is a top real-world performance subtlety — "why does my type copy when the vector grows?" is answered by a missing `noexcept`.
- **Move-only types** (`unique_ptr`, `thread`, `future`, `fstream`) are the backbone of resource management and concurrency (Part 5, Part 10).
- **The moved-from state** is a real correctness concern in generic algorithms that may move and then touch elements (e.g., `std::remove` leaves moved-from elements at the end of a range).

## Interview relevance

#### Easy

- When are move operations selected over copy operations?
- What state is an object left in after being moved from?

#### Medium

- Why should move operations be `noexcept`? What does `std::vector` do for throwing-move types and why?
- When is a move *not* faster than a copy?

#### Hard

- Write a correct move constructor and move assignment for a raw-resource-owning class (using `std::exchange`), explaining the self-move guard, the moved-from state, and why each is `noexcept`. Then explain the `is_nothrow_move_constructible` → vector-growth move-vs-copy decision and its performance impact.

##### Output prediction question

```cpp
#include <iostream>
#include <vector>
struct Loud {
    Loud() = default;
    Loud(const Loud&)            { std::cout << "C"; }   // copy
    Loud(Loud&&) noexcept        { std::cout << "M"; }   // move (noexcept)
};
int main() {
    std::vector<Loud> v;
    v.reserve(2);
    v.emplace_back();            // construct element 0 in place (no copy/move)
    v.emplace_back();            // element 1 in place
    std::cout << " | ";
    v.push_back(Loud{});         // capacity is 2, size becomes... wait, reserve(2), so this GROWS
}
```

**Expected output (typical):**
```
 | MMM
```
(or `| M` plus reallocation moves — see reasoning)

**Reasoning.** `reserve(2)` allocates capacity 2. Two `emplace_back()` calls construct elements 0 and 1 directly in place (no copy/move — nothing printed before `|`). The third insertion (`push_back(Loud{})`) exceeds capacity 2 → **reallocation**: the vector allocates a bigger buffer and must relocate the 2 existing elements. Because `Loud`'s move constructor is `noexcept`, it **moves** them (2 `M`s), then moves the new temporary `Loud{}` into the freed slot (1 more `M`) → `MMM`. **If the move were *not* `noexcept`**, the 2 existing elements would be **copied** (`CC`) to preserve the strong guarantee. **Interview tip:** the `noexcept` on the move is what makes the relocation use moves (`M`) rather than copies (`C`) — exactly the §38 decision.

---

# 80. Forwarding References & Reference Collapsing

## Concept overview

### The form that means something different than it looks

You've seen `T&&` meaning "rvalue reference" (§77). But there's a *second* meaning, and telling them apart is essential. **When `T&&` appears where `T` is a *deduced* template parameter (or `auto&&`), it is NOT an rvalue reference — it is a *forwarding reference* (Scott Meyers' term: "universal reference").** A forwarding reference binds to **both** lvalues and rvalues, deducing `T` differently for each.

```cpp
template <typename T>
void f(T&& x);          // FORWARDING reference (T is deduced) — binds to lvalues AND rvalues

void g(std::string&& x);// RVALUE reference (no deduction) — binds to rvalues only

template <typename T>
void h(std::vector<T>&& x);  // RVALUE reference (the && is not directly on a deduced T) — rvalues only

auto&& y = expr;        // FORWARDING reference (auto&&) — binds to anything
```

The form must be *exactly* `T&&` where `T` is being deduced *by this parameter*. `const T&&`, `std::vector<T>&&`, or `T&&` where `T` is a class template parameter (not deduced at the call) are all plain rvalue references.

### Reference collapsing — the mechanism that makes it work

How can one parameter `T&&` bind to both lvalues and rvalues? Through **reference collapsing**, the rule for what happens when a reference-to-a-reference would form (which only happens in deduction, typedefs, or `decltype`):

| You "form" | Collapses to |
|------------|--------------|
| `T&  &` | `T&` |
| `T&  &&` | `T&` |
| `T&& &` | `T&` |
| `T&& &&` | `T&&` |

The mnemonic: **"if either reference is an lvalue reference, the result is an lvalue reference; only `&& &&` yields `&&`."** (lvalue-ref is "infectious.")

Now watch how this makes a forwarding reference work. In `template <typename T> void f(T&& x)`:

- **Pass an lvalue** `std::string s; f(s);` → `T` is deduced as `std::string&` (lvalue ref). The parameter type `T&&` becomes `std::string& &&`, which *collapses to* `std::string&`. So `x` is an lvalue reference → bound to the lvalue. ✓
- **Pass an rvalue** `f(std::string("hi"));` → `T` is deduced as `std::string` (no ref). The parameter `T&&` becomes `std::string&&`. So `x` is an rvalue reference → bound to the rvalue. ✓

```cpp
template <typename T>
void f(T&& x) {
    // For an lvalue arg: T = U&,  so x's type is U&  (an lvalue ref)
    // For an rvalue arg: T = U,   so x's type is U&& (an rvalue ref)
}
std::string s;
f(s);                  // T = std::string&  → x is std::string&
f(std::move(s));       // T = std::string   → x is std::string&&
f("temp");             // T = const char(&)[5] ... → lvalue (string literals are lvalues, §76!)
```

> **The crucial diagnostic:** you can recover the caller's value category by inspecting `T`. If `T` is deduced as an lvalue reference (`U&`), the caller passed an lvalue; if `T` is a non-reference (`U`), the caller passed an rvalue. *This deduced-`T`-encodes-the-value-category fact is exactly what `std::forward` exploits to perfectly forward* (§81).

### Forwarding reference vs rvalue reference — why the distinction matters

Mistaking one for the other causes real bugs:

```cpp
// This is a FORWARDING reference (T deduced) — binds to both, and you should std::forward:
template <typename T> void wrapper(T&& x) { target(std::forward<T>(x)); }

// This is an RVALUE reference (concrete type) — binds to rvalues only, and you should std::move:
void wrapper(std::string&& x) { target(std::move(x)); }
```

Using `std::move` on a forwarding reference is a serious bug (it would move an lvalue the caller still owns — §83); using `std::forward` on a plain rvalue reference is at best pointless. The rule: **`std::forward` for forwarding references, `std::move` for rvalue references.**

## Real-world relevance

- **Every perfect-forwarding facility** (`make_unique`, `emplace_back`, `std::invoke`, `std::bind`, wrapper/decorator templates) uses forwarding references — they're how generic code accepts "whatever the caller has" without extra copies.
- **`auto&&`** in range-for and generic lambdas (`[](auto&& x){}`) is a forwarding reference — it binds to anything without copying, the safe default for "I don't know if this is an lvalue or rvalue."
- **The forwarding-vs-rvalue confusion** is a leading cause of subtle move bugs flagged in code review.

## Interview relevance

#### Easy

- What's the difference between an rvalue reference and a forwarding reference syntactically?
- What does a forwarding reference bind to?

#### Medium

- State the reference-collapsing rules. Why is `T& &&` an lvalue reference?
- How does reference collapsing let `T&&` (forwarding ref) bind to both lvalues and rvalues?

#### Hard

- Explain forwarding references and reference collapsing in full: how `T` is deduced for lvalue vs rvalue arguments, how collapsing produces the right reference type, and how the deduced `T` encodes the caller's value category (setting up `std::forward`). Then explain why `template<typename T> void f(std::vector<T>&& v)` is NOT a forwarding reference.

##### Output prediction question

```cpp
#include <iostream>
#include <type_traits>
template <typename T>
void inspect(T&& x) {
    std::cout << "lvalue-ref deduced? " << std::is_lvalue_reference_v<T> << '\n';
}
int main() {
    int a = 5;
    std::cout << std::boolalpha;
    inspect(a);              // (1) lvalue
    inspect(5);              // (2) rvalue
    inspect(std::move(a));   // (3) xvalue (rvalue)
}
```

**Expected output:**
```
lvalue-ref deduced? true
lvalue-ref deduced? false
lvalue-ref deduced? false
```

**Reasoning.** `inspect` takes a forwarding reference `T&&`. (1) `a` is an lvalue → `T` deduces to `int&` (an lvalue reference) → `is_lvalue_reference_v<T>` is `true`. (2) `5` is a prvalue → `T` deduces to `int` (no reference) → `false`. (3) `std::move(a)` is an xvalue (rvalue) → `T` deduces to `int` → `false`. **Interview tip:** for a forwarding reference, `T` is deduced as an *lvalue reference* when the argument is an lvalue, and as a *non-reference* when it's an rvalue — which is precisely the value-category information `std::forward<T>` uses to reconstruct the original category.

---

# 81. Perfect Forwarding & `std::forward`

## Concept overview

### The problem perfect forwarding solves

You're writing a wrapper that should pass its arguments *onward* to another function **exactly as it received them** — an lvalue stays an lvalue (gets copied), an rvalue stays an rvalue (gets moved). Naively, this is impossible with one function: a `const T&` parameter always forwards as an lvalue (loses rvalue-ness → forces a copy where a move was possible); a `T&&` non-forwarding parameter only accepts rvalues. You'd need to write *every combination* of overloads (2ⁿ for n parameters) to cover all lvalue/rvalue mixes — clearly untenable for variadic forwarding.

**Perfect forwarding** solves this with one variadic forwarding-reference function: accept arguments by `T&&...` (forwarding references, §80), and pass them on with `std::forward<T>(...)`, which *preserves each argument's original value category*.

### What `std::forward` actually is

Like `std::move`, `std::forward` is a **cast** — but a *conditional* one. Where `std::move` *unconditionally* casts to an rvalue, `std::forward<T>` casts to an rvalue **only if `T` indicates the original was an rvalue**; otherwise it leaves it as an lvalue. It uses the `T`-encodes-the-value-category fact from §80.

Its implementation is essentially:

```cpp
template <typename T>
constexpr T&& forward(std::remove_reference_t<T>& x) noexcept {
    return static_cast<T&&>(x);   // T&& collapses: if T is U&, this is U& (lvalue); else U&& (rvalue)
}
```

Walk through the magic via reference collapsing (§80):
- If the caller passed an **lvalue**, `T` was deduced as `U&`. Then `static_cast<T&&>` = `static_cast<U& &&>` = `static_cast<U&>` → returns an **lvalue** reference → forwards as an lvalue (copy). ✓
- If the caller passed an **rvalue**, `T` was deduced as `U`. Then `static_cast<T&&>` = `static_cast<U&&>` → returns an **rvalue** reference → forwards as an rvalue (move). ✓

So `std::forward<T>(x)` is "cast `x` back to whatever value category the caller's argument had, as recorded in `T`." **`std::forward` = move-if-it-was-an-rvalue, copy-if-it-was-an-lvalue.**

### The canonical pattern (completing Part 7 §69)

```cpp
template <typename T, typename... Args>
std::unique_ptr<T> make_unique(Args&&... args) {            // forwarding refs (variadic)
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));  // forward EACH, preserving category
}

std::string s = "hi";
make_unique<Widget>(s);              // s is lvalue → forwarded as lvalue → Widget COPIES it
make_unique<Widget>(std::move(s));   // rvalue → forwarded as rvalue → Widget MOVES it
make_unique<Widget>(std::string("x"));// temporary → forwarded as rvalue → MOVED
```

`std::forward<Args>(args)...` expands to forward *each* argument with *its own* preserved category — so a `Widget` constructed from an rvalue gets its move constructor, from an lvalue its copy constructor, all through *one* `make_unique`. This is why `emplace_back`, `std::make_*`, `std::invoke`, `std::thread`'s constructor, and every modern wrapper use this exact shape.

### `std::move` vs `std::forward` — the decisive comparison

| | `std::move` | `std::forward<T>` |
|---|-------------|-------------------|
| What it does | **unconditionally** casts to rvalue | **conditionally** casts (rvalue iff `T` says so) |
| Use with | rvalue references; lvalues you're done with | **forwarding references only** |
| Meaning | "I am definitely done with this; move it" | "preserve whatever the caller gave me" |
| Misuse | on a forwarding ref → moves an lvalue the caller keeps (bug) | on a plain value → usually pointless |

> **The rule, memorized:** **`std::move` on rvalue references** (you know it's an rvalue, move it). **`std::forward<T>` on forwarding references** (you don't know — preserve it). Mixing them is the classic forwarding bug (§83): `std::move` on a forwarding reference would steal from an lvalue argument the caller still intends to use.

## Bad → Better → Best

**Bad** — wrapper that forces copies (loses rvalue-ness) or needs combinatorial overloads:
```cpp
template <typename T> void wrap(const T& x) { target(x); }   // always lvalue → always copies; rvalues can't move
```

**Better** — forwarding reference + `std::forward`:
```cpp
template <typename T> void wrap(T&& x) { target(std::forward<T>(x)); }   // preserves category
```

**Best** — variadic perfect forwarding (the general facility):
```cpp
template <typename F, typename... Args>
decltype(auto) invokeWith(F&& f, Args&&... args) {
    return std::invoke(std::forward<F>(f), std::forward<Args>(args)...);   // forward everything
}
```

## Real-world relevance

- **`emplace_back` / `emplace`** forward constructor arguments directly into the container's storage (constructing in place, no temporary) — perfect forwarding is *why* `emplace` can beat `push_back`.
- **`std::make_unique`/`make_shared`, `std::thread`, `std::async`, `std::bind`, `std::function`** all forward arbitrary arguments.
- **Wrapper/decorator/proxy templates** (logging wrappers, timing wrappers, type-erased adapters) rely on perfect forwarding to be transparent.

## Interview relevance

#### Easy

- What problem does perfect forwarding solve?
- What's the difference between `std::move` and `std::forward`?

#### Medium

- What does `std::forward<T>` actually do, and how does it decide whether to cast to an rvalue?
- Why use `std::forward` (not `std::move`) with a forwarding reference?

#### Hard

- Implement `std::forward` and walk through, via reference collapsing, how it preserves an lvalue argument as an lvalue and an rvalue argument as an rvalue. Then explain the full `make_unique` pattern (`Args&&...` + `std::forward<Args>(args)...`) and why `std::move` there would be a bug.

##### Output prediction question

```cpp
#include <iostream>
#include <string>
void target(std::string&)       { std::cout << "lvalue\n"; }
void target(std::string&&)      { std::cout << "rvalue\n"; }
template <typename T> void fwd(T&& x)  { target(std::forward<T>(x)); }
template <typename T> void mov(T&& x)  { target(std::move(x)); }
int main() {
    std::string s = "hi";
    fwd(s);              // (1)
    fwd(std::move(s));   // (2)
    std::string t = "yo";
    mov(t);              // (3)
}
```

**Expected output:**
```
lvalue
rvalue
rvalue
```

**Reasoning.** (1) `fwd(s)`: `s` is an lvalue → `T` = `std::string&` → `std::forward<T>(x)` preserves it as an **lvalue** → `target(std::string&)` → `lvalue`. (2) `fwd(std::move(s))`: rvalue → `T` = `std::string` → forwarded as **rvalue** → `rvalue`. (3) `mov(t)`: `t` is an lvalue, but `std::move(x)` *unconditionally* casts to rvalue → `target(std::string&&)` → `rvalue` — **even though the caller passed an lvalue `t` it still owns!** This is the forwarding bug: `mov` would gut `t` despite the caller not expecting it. **Interview tip:** `std::forward` preserves; `std::move` forces — using `std::move` on a forwarding reference silently steals from lvalues.

---

# 82. Copy Elision, RVO, and NRVO

## Concept overview

### Why returning big objects by value is free

A foundational modern-C++ fact: **you can return large objects by value without fear of expensive copies**, because the compiler *elides* (omits) the copy/move entirely. This is **copy elision**, and it's the reason the functional style "compute a value and return it" is idiomatic and efficient in modern C++.

```cpp
std::vector<int> makeData() {
    std::vector<int> v(1'000'000);
    /* fill v */
    return v;                       // NO copy, NO move — the vector is built directly in the caller's slot
}
std::vector<int> result = makeData();   // 'result' IS the vector v constructed inside makeData — one object
```

### RVO vs NRVO

Two forms, with different guarantees (this distinction is the interview point):

**RVO (Return Value Optimization)** — returning a **prvalue** (an unnamed temporary): `return std::vector<int>(n);` or `return SomeType(args);`. **Since C++17, this is MANDATORY** ("guaranteed copy elision"): the prvalue is constructed *directly* in the caller's storage; no temporary is materialized, and the copy/move constructor is *not even required to exist*.

```cpp
std::vector<int> f() { return std::vector<int>(100); }   // C++17: guaranteed — one construction, zero copies

struct NonMovable {
    NonMovable() = default;
    NonMovable(const NonMovable&) = delete;
    NonMovable(NonMovable&&) = delete;          // no copy AND no move
};
NonMovable g() { return NonMovable{}; }          // C++17: COMPILES — guaranteed elision, no copy/move needed
NonMovable n = g();                              // works! (would be impossible without mandatory elision)
```

**NRVO (Named Return Value Optimization)** — returning a **named local variable**: `return v;` where `v` has a name. **NRVO is OPTIONAL** — the compiler is *permitted* to elide but not *required* to. When it doesn't elide, the language guarantees a fallback:

> **Implicit move on return:** when you `return localName;`, the local is treated as an **rvalue** for overload resolution in the return statement (since C++11), so if NRVO doesn't kick in, the object is **moved** (not copied) into the return value. So `return v;` for a named local is *either* elided (zero cost) *or* moved (cheap) — never an expensive copy (for a movable type).

```cpp
std::string make() {
    std::string s = "hello";
    return s;       // either NRVO (zero cost) OR implicit move (cheap). Never a copy. Don't std::move it!
}
```

### The complete picture

```
 return std::vector<int>(n);   →  prvalue  →  RVO (MANDATORY since C++17): zero copies/moves
 return localNamedVector;      →  named local → NRVO if compiler chooses (zero), ELSE implicit MOVE (cheap)
 return std::move(localVector);→  forces a move, DISABLES elision → ALWAYS a move (pessimization! §83)
```

### Why mandatory elision (C++17) matters

Before C++17, even RVO was *optional*, so a returned type needed an accessible copy or move constructor *just in case* the compiler didn't elide — and copy elision could "skip" side effects in copy constructors, which was allowed but surprising. C++17's **guaranteed copy elision for prvalues** changed the model: a prvalue doesn't *create a temporary that's then copied* — it directly *initializes the target*. Consequences:
- Returning/constructing from a prvalue requires **no** copy/move constructor — enabling factory functions for non-movable types (the `NonMovable` example above).
- `std::vector<T> v = std::vector<T>(...)` is *one* construction, guaranteed.
- It cleaned up a long-standing wart in the object model.

## Bad → Better → Best

**Bad** — `std::move` on a returned local (defeats elision — the most common mistake, §83):
```cpp
std::string make() {
    std::string s = build();
    return std::move(s);     // PESSIMIZATION: disables NRVO; forces a move where elision gave zero cost
}
```

**Better** — just return the local:
```cpp
std::string make() {
    std::string s = build();
    return s;                // NRVO (zero) or implicit move (cheap) — let the compiler optimize
}
```

**Best** — return prvalues directly where natural (guaranteed elision):
```cpp
std::string make() { return build(); }                 // guaranteed elision of the prvalue
std::vector<int> zeros(int n) { return std::vector<int>(n, 0); }   // RVO, zero copies/moves
```

## Real-world relevance

- **Return-by-value is the default in modern C++** precisely because of (N)RVO — factory functions, builder results, and computed containers are returned by value freely. Pre-C++11 codebases returned via out-parameters to avoid copies; that's now an anti-pattern.
- **Mandatory elision** enabled standard facilities and idioms that return non-movable types (some `std::lock_guard`-style and `std::in_place` constructions).
- **`return std::move(local)` pessimization** is one of the most common real-world performance/code-review issues; compilers warn with `-Wpessimizing-move`.

## Interview relevance

#### Easy

- What is copy elision? Why can you return big objects by value cheaply?
- What's the difference between RVO and NRVO regarding guarantees?

#### Medium

- Since C++17, what is guaranteed about returning a prvalue? What does that enable (non-movable types)?
- Why should you NOT write `return std::move(local);`?

#### Hard

- Explain the full return-value picture: mandatory prvalue elision (C++17), optional NRVO with the implicit-move-on-return fallback, and why `return std::move(local)` pessimizes. Then explain how guaranteed copy elision changed the object model (prvalues initialize the target directly rather than materializing a temporary) and what it enables.

##### Output prediction question

```cpp
#include <iostream>
struct Loud {
    Loud()                 { std::cout << "ctor "; }
    Loud(const Loud&)      { std::cout << "copy "; }
    Loud(Loud&&) noexcept  { std::cout << "move "; }
    ~Loud()                { std::cout << "dtor "; }
};
Loud makePrvalue() { return Loud{}; }          // returns a prvalue
Loud makeNamed()   { Loud x; return x; }       // returns a named local
int main() {
    std::cout << "[A] "; Loud a = makePrvalue(); std::cout << "\n";
    std::cout << "[B] "; Loud b = makeNamed();   std::cout << "\n";
}
```

**Expected output (C++17, typical compiler):**
```
[A] ctor 
[B] ctor 
dtor dtor 
```

**Reasoning.** [A] `makePrvalue` returns a prvalue `Loud{}` → **mandatory** elision (C++17): the object is constructed directly into `a` — just `ctor`, no copy/move. [B] `makeNamed` returns a named local → **NRVO** (which virtually all compilers perform): `x` is constructed directly as `b` → just `ctor`, no move. So neither `copy` nor `move` appears. At `main`'s end, `b` then `a` are destroyed → `dtor dtor`. **Note:** if NRVO were *disabled* (some compilers with `-fno-elide-constructors`), [B] would show `ctor move dtor` (implicit move on return) — *never* `copy`. **Interview tip:** prvalue return = guaranteed zero copies/moves; named-local return = NRVO (zero) or implicit move (cheap), never a copy.

---

# 83. Move Semantics Traps

## Concept overview

A consolidated tour of the ways move semantics bites — each a real bug or pessimization, several of which we've foreshadowed. Knowing these is what separates correct from merely-plausible move code.

### Trap 1: `return std::move(local)` — the pessimization

The most common mistake (§82). Writing `std::move` on a returned local *disables* NRVO/elision and *forces* a move where you'd otherwise get zero cost:

```cpp
std::string bad()  { std::string s = build(); return std::move(s); }  // forces move, no elision
std::string good() { std::string s = build(); return s; }             // NRVO (zero) or implicit move
```

The `std::move` "helps" in the programmer's imagination but actually *prevents* the better optimization. Compilers warn (`-Wpessimizing-move`). **Rule: never `std::move` a local of the return type in a `return`.** (Exception: returning a *member* or a *subobject*, or when the return type differs — those don't get implicit move, so an explicit `std::move` is correct there.)

### Trap 2: moving a `const` object silently copies (§78)

```cpp
const std::string cs = "data";
std::string s = std::move(cs);   // const std::string&& → can't bind move ctor → COPIES, silently
```
`const` and move are incompatible. `std::move` on a `const` object produces a `const T&&`, which binds to the copy constructor. **Don't make objects you intend to move `const`.**

### Trap 3: `std::move` on a forwarding reference (§81)

```cpp
template <typename T>
void wrapper(T&& x) {
    target(std::move(x));        // BUG: if caller passed an lvalue, this STEALS from it
}
std::string s = "important";
wrapper(s);                      // s is now gutted, though the caller never said "move it"!
```
Use `std::forward<T>(x)`, which only moves if the caller's argument was an rvalue.

### Trap 4: using a moved-from object's value (§79)

```cpp
std::vector<int> v = {1, 2, 3};
auto v2 = std::move(v);
std::cout << v.size();           // valid (won't crash) but UNSPECIFIED — don't rely on it
v.front();                       // UB if v is empty — moved-from has no guaranteed contents
```
A moved-from object is valid-but-unspecified: safe to destroy or **reassign**, unsafe to *use* its value or call precondition-bearing operations.

### Trap 5: forgetting `std::move` in a move constructor (§77)

```cpp
Widget(Widget&& o) noexcept : data_(o.data_) {}   // o is NAMED → lvalue → COPIES o.data_!
//                                  ^ need std::move(o.data_)
```
A named rvalue reference is an lvalue; you must `std::move` its members to actually move them. (Or use Rule of Zero and write no move at all.)

### Trap 6: self-move

```cpp
v = std::move(v);   // self-move-assignment — must be handled or it can corrupt
```
A move assignment that does `delete[] data_; data_ = o.data_;` without a `this != &o` guard would delete its own resource then read the deleted pointer. Standard types tolerate self-move (leaving the object valid-but-unspecified), but a hand-written move assignment should guard against it (§79).

### Trap 7: non-`noexcept` moves degrade `std::vector` (§79)

```cpp
struct T { T(T&&) /* throws? */ {} };   // not noexcept → vector COPIES on growth, silently slow
```
Always mark moves `noexcept` so containers move (not copy) on reallocation.

### Trap 8: moving doesn't help trivial types

```cpp
struct Point { int x, y; };
Point a; Point b = std::move(a);   // identical to a copy — nothing to steal. Harmless but pointless.
```
Move only pays off for types owning a separately-allocated resource. `std::move` on an `int` or a POD does nothing useful (it's just a copy).

### Trap 9: `push_back` of a moved object you still reference

```cpp
std::string s = "x";
v.push_back(std::move(s));
v.push_back(s);                  // s was moved from → this pushes an unspecified (likely empty) value
```
After moving `s` in, treat it as gone unless you reassign it.

> **The unifying lesson:** `std::move` and `std::forward` are *casts* that change which overload is selected. They don't check whether moving is *safe* or *intended* — that's on you. Most traps reduce to: (a) `std::move`/`std::forward` confusion, (b) forgetting that named rvalue refs are lvalues, (c) defeating elision, or (d) touching a moved-from value. Default to the Rule of Zero (Part 4 §39) and you avoid most of them entirely.

## Real-world relevance

- **`-Wpessimizing-move` and `-Wredundant-move`** (GCC/Clang) catch traps 1 and the redundant cases — enable them.
- **clang-tidy checks** (`performance-move-const-arg`, `bugprone-use-after-move`, `hicpp-move-const-arg`) catch traps 2, 3, 4, and 9 statically — standard in modern CI.
- **The forwarding-vs-move confusion (trap 3)** is among the most damaging real bugs because it *silently corrupts* caller data with no crash at the point of error.

## Interview relevance

#### Easy

- Why is `return std::move(local);` a mistake?
- What happens if you `std::move` a `const` object?

#### Medium

- Why is `std::move` on a forwarding reference a bug? What should you use instead?
- What can and can't you do with a moved-from object?

#### Hard

- Enumerate the major move-semantics traps (return pessimization, const-move-copies, move-vs-forward confusion, moved-from misuse, missing `std::move` in a move ctor, self-move, non-`noexcept` degradation) and for each give the failure mode and the fix. Then explain why the Rule of Zero prevents most of them.

##### Output prediction question

```cpp
#include <iostream>
#include <string>
#include <vector>
int main() {
    std::vector<std::string> v;
    std::string s = "hello";
    v.push_back(std::move(s));
    std::cout << "v[0]=" << v[0] << " s='" << s << "'\n";   // (1)
    v.push_back(s);                                          // (2) push the moved-from s
    std::cout << "v[1]='" << v[1] << "'\n";
    const std::string c = "world";
    v.push_back(std::move(c));                               // (3) move a const
    std::cout << "v[2]=" << v[2] << " c='" << c << "'\n";
}
```

**Expected output (typical):**
```
v[0]=hello s=''
v[1]=''
v[2]=world c='world'
```

**Reasoning.** (1) `std::move(s)` moves `s`'s buffer into `v[0]` (`hello`); `s` is left valid-but-unspecified — typically empty (`''`). (2) `v.push_back(s)` copies the now-empty `s` → `v[1]` is `''` (trap 9: pushing a moved-from value). (3) `std::move(c)` where `c` is `const` produces `const std::string&&` → binds to the **copy** constructor → `v[2]` is `world` *and `c` is unchanged* (`'world'`) because it was copied, not moved (trap 2). **Interview tip:** this one packs three traps — moved-from is (conventionally) empty, copying a moved-from value propagates the emptiness, and `std::move` on a `const` silently copies (leaving the source intact).

---

# 84. Part 8 Cheat Sheet

### Value categories

- Every **expression** has a value category. Two questions: **identity?** and **movable?**
- **lvalue** (identity, not movable): named vars, `*p`, `arr[i]`, `++x`, **string literals**, `f()` returning `T&`.
- **prvalue** (no identity, movable): literals (not string), `x+y`, `x++`, `f()` returning `T`, `this`, lambdas.
- **xvalue** (identity, movable): `std::move(x)`, `static_cast<T&&>(x)`, `f()` returning `T&&`.
- **glvalue** = lvalue+xvalue (identity); **rvalue** = xvalue+prvalue (movable). Category is a property of the **expression**, not the type → why `std::move` is needed.

### Rvalue references & the key surprise

- `T&` binds lvalues; `const T&` binds both; `T&&` binds rvalues only.
- **A named rvalue reference is an lvalue expression.** So inside a move ctor you must `std::move(o.member)` or it COPIES.

### `std::move`

- It is a **cast** to rvalue (`static_cast<remove_reference_t<T>&&>`). Moves **nothing** itself; just enables move-overload selection. Better named "rvalue_cast."
- `std::move(constObj)` → binds copy ctor → **silently copies**. `std::move` on a no-move type → copies. Use on non-const lvalues you're **done with**.

### Move semantics in depth

- Moves selected for rvalues: temporaries, `std::move`'d lvalues, returned locals (implicit move). Moved-from = **valid but unspecified** (safe to destroy/reassign; don't read value). (`unique_ptr` is specifically null.)
- Mark moves **`noexcept`** → `std::vector` *moves* (not copies) on growth (`is_nothrow_move_constructible`). Use `std::exchange` to write moves; guard self-move in move-assign. Move beats copy only for resource-owning types.

### Forwarding references & reference collapsing

- `T&&` is a **forwarding reference** ONLY when `T` is *deduced* (or `auto&&`); else it's an rvalue reference. Binds to **both** lvalue and rvalue.
- **Reference collapsing**: `& &`→`&`, `& &&`→`&`, `&& &`→`&`, `&& &&`→`&&` ("lvalue-ref wins; only `&& &&`→`&&`").
- Lvalue arg → `T` = `U&`; rvalue arg → `T` = `U`. So **`T` encodes the caller's value category** (used by `forward`).

### Perfect forwarding & `std::forward`

- `std::forward<T>(x)` = **conditional** cast: rvalue iff `T` says the original was an rvalue, else lvalue. Preserves value category.
- Pattern: `template<class...A> R f(A&&...a){ g(std::forward<A>(a)...); }` — `make_unique`, `emplace`, wrappers.
- **`std::move` on rvalue refs; `std::forward` on forwarding refs.** Mixing them = the classic forwarding bug.

### Copy elision / RVO / NRVO

- **RVO** (return a prvalue, `return T(...)`) = **mandatory** since C++17 (guaranteed; no copy/move ctor needed → enables returning non-movable types).
- **NRVO** (return a named local, `return x;`) = **optional**; if not elided, **implicit move** (never a copy for movable types).
- **`return std::move(local)` is a pessimization** — disables elision, forces a move. Just `return local;`. (Exception: returning a member/subobject, which doesn't get implicit move.)

### Traps

1. `return std::move(local)` → pessimization. 2. `std::move(const)` → silent copy. 3. `std::move` on forwarding ref → steals from lvalues (use `forward`). 4. Reading a moved-from value → unspecified. 5. Forgetting `std::move` in a move ctor → copies. 6. Self-move without a guard. 7. Non-`noexcept` move → vector copies on growth. 8. Move on trivial types → pointless. 9. Using a variable after moving it.
> Enable `-Wpessimizing-move`, clang-tidy `bugprone-use-after-move`/`performance-move-const-arg`. Rule of Zero avoids most traps.

### Frequently forgotten facts

- `std::move` and `std::forward` are casts; they perform no runtime work and move/forward nothing themselves.
- String literals are lvalues; `++x` is an lvalue, `x++` is a prvalue.
- A named `T&&` is an lvalue — `std::move` it again to move.
- `std::move` on a `const` copies; on a forwarding ref it's a bug.
- `return x;` already moves/elides — don't `std::move` it.
- C++17 made prvalue RVO mandatory (so non-movable types can be returned by value).

---

# 85. Sources & Further Reading

### Primary / authoritative

- **Scott Meyers**, *Effective Modern C++* — **the** definitive treatment of this entire part: Item 23 (`std::move`/`std::forward` are casts), 24 (distinguishing universal/forwarding refs from rvalue refs), 25 (`move` on rvalue refs, `forward` on forwarding refs — and the return-value rule), 26–27 (overloading on forwarding refs and its alternatives), 28 (reference collapsing), 29–30 (move limitations, perfect-forwarding failure cases).
- **Nicolai Josuttis**, *C++ Move Semantics: The Complete Guide* — a whole book on exactly this part; the most thorough single source on value categories, moves, forwarding, and the traps.
- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **F.18** (sink: take by value or `&&`), **F.19** (forward via `&&` + `std::forward`), **F.48** (don't `return std::move(local)`), **C.64/C.66** (move ops, `noexcept`), **ES.56** (use `std::move` only to explicitly move).
- **cppreference.com**: `.../language/value_category`, `.../language/reference` (collapsing), `.../utility/move`, `.../utility/forward`, `.../language/copy_elision`, `.../utility/exchange`.

### Deep dives & talks

- **CppCon — "Back to Basics" track**: Klaus Iglberger's *"Move Semantics"* (a multi-part classic — the best single talk on this material), plus *"Value Categories," "rvalue References," "Perfect Forwarding."*
- **Howard Hinnant** (move semantics co-designer) — his articles and the proposal history give the *why* behind the rules; his "Everything you ever wanted to know about move semantics" talk.
- **Arthur O'Dwyer's blog** — precise, example-driven posts on value categories, forwarding references, and elision corner cases.
- **cppinsights.io** — paste `std::move`/`std::forward`/a returned local and see *exactly* what the compiler does (the casts, which constructor is selected, whether elision happened) — invaluable for this part.
- **Compiler Explorer** (`https://godbolt.org/`): confirm `std::move` compiles to nothing; watch RVO eliminate constructor calls; toggle `-fno-elide-constructors` to see the implicit move that NRVO would have removed; observe `-Wpessimizing-move` fire on `return std::move(local)`.

### Standards background (from Part 1)

- Value categories (lvalue/xvalue/prvalue), rvalue references, `std::move`, `std::forward`, forwarding references, reference collapsing, move semantics, implicit move on return: **C++11**. **Guaranteed copy elision for prvalues (mandatory RVO): C++17.** `std::exchange`: C++14.

---

> **End of Part 8.** Next — **Part 9: The STL** — the cathedral built from Parts 4–8's bricks. Now that you understand RAII, ownership, templates, concepts, and value semantics, the standard library's design becomes legible: containers (with internals, complexity, and iterator invalidation), the iterator categories and how they shape algorithms, the algorithm library, allocators (Part 5's PMR in action), and the C++20 ranges that compose it all. This is the largest part, and the one most directly useful for interviews and daily work. Say the word for Part 9.
