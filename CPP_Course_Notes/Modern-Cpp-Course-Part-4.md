# Modern C++ — Complete Course Notes

# Part 4 — Classes & Lifetime

> Continues from **Part 3 — Functions & Namespaces**. This is the part the whole course has been building toward. Everything converges here: the **stack-based lifetimes** from Part 2 become **RAII**; the **parameter-passing** and **overload-resolution** rules from Part 3 become the **special member functions** and **operator overloading**; the **ODR and linkage** from Part 1 explain why class definitions live in headers. The goal is to move you from "I can write a class" to "I know exactly what the compiler generates for me, when, and why — and I can predict construction, copy, move, and destruction order in my sleep."

---

## How to read this part

A class in C++ is not just "data + methods." It is a **user-defined type that participates in the same machinery as built-in types**: it has a size and layout (Part 2), it can be copied, moved, passed, and returned (Part 3), and — uniquely — it controls *its own lifetime* through constructors and destructors. That last property is the source of C++'s greatest idea, **RAII**, and of its most notorious bugs (double-free, slicing, the static-init fiasco).

We build it in dependency order:

- **§34–36** establish the class, then the two halves of lifetime: **construction** (how an object comes to be, in what order) and **destruction** (how it's torn down, in reverse).
- **§37–38** cover **copy** and **move** — the special members that decide what "`a = b`" and "return a vector" actually *do*. Move is previewed here at the special-member level; its full value-category machinery is Part 8.
- **§39 (Rule of 0/3/5)** synthesizes §35–38 into the single most important class-design rule, and **§40 (RAII)** is the crown jewel that ties destruction to deterministic, exception-safe resource management.
- **§41 (object lifetime)** nails down construction/destruction *order* (including the cross-TU static-init fiasco), and **§42–43** add operator overloading (now that you have overload resolution + ADL from Part 3) and `friend`.

> **Prerequisites we lean on heavily:** Part 2 §16 (stack vs heap), §17–18 (references & pointers), §19 (`const`); Part 3 §26 (parameter passing — the sink idiom), §28 (overload resolution — user-defined conversions), §31 (ADL — needed for symmetric operators); Part 1 §7 (ODR). Forward links to Part 5 (smart pointers — the tools that make Rule of Zero possible), Part 6 (inheritance, virtual destructors, slicing), and Part 8 (the deep mechanics of move).

## Table of contents (Part 4)

34. [Classes & Objects](#34-classes--objects)
35. [Constructors](#35-constructors)
36. [Destructors](#36-destructors)
37. [Copy Semantics](#37-copy-semantics)
38. [Move Semantics](#38-move-semantics)
39. [The Rule of Zero / Three / Five](#39-the-rule-of-zero--three--five)
40. [RAII](#40-raii)
41. [Object Lifetime](#41-object-lifetime)
42. [Operator Overloading](#42-operator-overloading)
43. [Friends](#43-friends)
44. [Part 4 Cheat Sheet](#44-part-4-cheat-sheet)
45. [Sources & Further Reading](#45-sources--further-reading)

---

# 34. Classes & Objects

## Concept overview

### What a class is, from first principles

A **class** is a blueprint for a user-defined type that bundles **data members** (state) with **member functions** (behavior) and controls **access** to them. An **object** is an instance — a concrete region of storage (Part 2 §13) laid out according to the class, with a lifetime bracketed by a constructor and a destructor.

The defining capability that separates a class from a C `struct` is **invariants enforced through encapsulation**: by making data private and exposing only controlled operations, a class can guarantee its state is *always* valid (a `Date` is never February 30th; a `Vector` always has `size <= capacity`). C gives you data aggregation; C++ gives you data aggregation *plus the ability to maintain truths about that data*.

```cpp
class BankAccount {
    double balance_;                       // private state — the invariant: balance_ >= 0
public:
    explicit BankAccount(double initial) : balance_(initial >= 0 ? initial : 0) {}
    void deposit(double amount) { if (amount > 0) balance_ += amount; }
    bool withdraw(double amount) {         // controlled mutation preserves the invariant
        if (amount > 0 && amount <= balance_) { balance_ -= amount; return true; }
        return false;
    }
    double balance() const { return balance_; }   // const observer (Part 2 §19)
};
```

No code outside `BankAccount` can set `balance_` to -1000. *That* is encapsulation: the invariant `balance_ >= 0` is structurally guaranteed, not merely hoped for.

### `class` vs `struct` — the only real difference

This is a guaranteed interview question with a surprisingly small answer: **the only difference is the default access level.** `struct` members are `public` by default; `class` members are `private` by default. That's it — both can have constructors, destructors, methods, inheritance, virtual functions, access specifiers, everything.

```cpp
struct S { int x; };          // x is public
class  C { int x; };          // x is private
// Equivalent:
class  C2 { public: int x; };
struct S2 { private: int x; };
```

| | `struct` | `class` |
|---|----------|---------|
| Default member access | `public` | `private` |
| Default inheritance access | `public` | `private` |
| Everything else | identical | identical |

> **The convention (not a rule):** use `struct` for *passive data aggregates* with no invariants (a `Point{x, y}`, a config bundle) where all members are public; use `class` when there are invariants to protect (private state + controlled access). This communicates intent: "`struct` = plain data," "`class` = encapsulated abstraction."

### `this` — the implicit object pointer

Every non-static member function receives a hidden parameter: `this`, a pointer to the object it was called on. `obj.method()` is, under the hood, roughly `method(&obj)`. Inside a `const` member function, `this` is a *pointer to const* (Part 2 §19), which is *why* you can't modify members there.

```cpp
class Counter {
    int n_ = 0;
public:
    Counter& increment() { ++n_; return *this; }   // return *this enables chaining
};
Counter c;
c.increment().increment().increment();   // each returns the same object by reference
```

Returning `*this` by reference is the basis of **method chaining** (fluent interfaces) and is required for a correct `operator=` (§37).

### Static members — one per class, not per object

A `static` data member belongs to the *class*, not to any object — there is exactly one, shared by all instances. A `static` member function has no `this` (it's not called on an object). These connect to storage duration (Part 2 §13: static members have static storage duration) and to `inline` variables (Part 3 §30: `inline static` lets you define them in the header).

```cpp
class Widget {
    static inline int count_ = 0;     // C++17: one shared counter, defined in-class (Part 3 §30)
public:
    Widget()  { ++count_; }
    ~Widget() { --count_; }
    static int liveCount() { return count_; }   // static method: no 'this', accesses static member
};
```

> **Pre-C++17 wrinkle (you'll see it in older code):** before `inline static`, a non-`const` static data member needed an *out-of-class definition* in exactly one `.cpp` (`int Widget::count_ = 0;`) to satisfy the ODR (Part 1 §7) — declaring it in the class was only a *declaration*. `inline static` (Part 3 §30) removed that boilerplate.

### Object layout recap

From Part 2 §15: an object's members are laid out in declaration order with padding for alignment; `sizeof(class)` is the total. Adding *non-virtual* member functions costs **zero** bytes per object (functions aren't stored in the object — they're shared code, called with the `this` pointer). Adding a `virtual` function adds a hidden vtable pointer (Part 6) — the *only* time a method changes object size.

## Real-world relevance

- **Encapsulation with invariants** is the foundation of every robust API — a `std::vector` guarantees `size() <= capacity()`; a database connection guarantees it's either open or cleanly closed.
- **`this`-returning chaining** powers builder patterns and fluent configuration APIs across modern C++ (and is how `cout << a << b` chains, §42).
- **Static counters/registries** track live instances, implement object pools, and back the singleton pattern (§41).

## Interview relevance

#### Easy

- What's the only difference between `struct` and `class` in C++?
- What is `this` and what's special about it in a `const` member function?

#### Medium

- What does it mean that a member function costs zero bytes per object but a `static` data member is shared? Where does each live?
- Why return `*this` by reference from a member function?

#### Hard

- Explain encapsulation in terms of class invariants. Design a small class whose invariant is structurally impossible to violate from outside, and explain what would break if the data were public.

##### Output prediction question

```cpp
#include <iostream>
class Thing {
    static inline int count_ = 0;
public:
    Thing()  { ++count_; }
    ~Thing() { --count_; }
    static int count() { return count_; }
};
int main() {
    Thing a;
    { Thing b, c; std::cout << Thing::count() << ' '; }   // line 1
    std::cout << Thing::count() << '\n';                  // line 2
}
```

**Expected output:**
```
3 1
```

**Reasoning.** `count_` is a single shared `static` member. `a` constructs → 1. Inside the block, `b` and `c` construct → 3 (line 1 prints `3`). At the block's `}`, `b` and `c` are destroyed (automatic storage, Part 2 §13) → back to 1 (line 2 prints `1`). **Common mistake:** thinking each object has its own `count_`. **Interview tip:** static members are per-*class*; the destructor decrement on scope exit is the RAII mechanism (§40) at work.

---

# 35. Constructors

## Concept overview

### What a constructor does

A **constructor** runs when an object is created, with one job: **establish the class invariant** — leave the object in a valid, usable state. It has the class's name, no return type, and can be overloaded (Part 3) on its parameters.

```cpp
class Point {
    int x_, y_;
public:
    Point() : x_(0), y_(0) {}                  // default constructor
    Point(int x, int y) : x_(x), y_(y) {}      // parameterized constructor
};
```

### The member initializer list — and why it's not optional advice

The `: x_(x), y_(y)` syntax is the **member initializer list**, and preferring it over assignment in the constructor body is one of the highest-value habits. The reason is mechanical: **members are *initialized* before the constructor body runs.** If you assign in the body, the member is first *default-initialized* and *then* assigned — two operations.

```cpp
class Bad {
    std::string name_;
public:
    Bad(const std::string& n) { name_ = n; }   // name_ is DEFAULT-constructed, THEN copy-ASSIGNED
};
class Good {
    std::string name_;
public:
    Good(const std::string& n) : name_(n) {}   // name_ is DIRECTLY copy-CONSTRUCTED — one step
};
```

For a `std::string` (or any non-trivial type), `Bad` does a default construction plus an assignment; `Good` does a single copy construction. For `const` and reference members, the init list is **mandatory** — you *cannot* assign to a `const` member in the body (it's already const), so it must be initialized in the list:

```cpp
class Config {
    const int version_;       // const member — MUST be in the init list
    std::ostream& out_;       // reference member — MUST be in the init list (can't be assigned)
public:
    Config(int v, std::ostream& o) : version_(v), out_(o) {}   // only way to initialize these
};
```

### The initialization-order trap

A genuinely dangerous subtlety, and a beloved interview question: **members are initialized in the order they are *declared* in the class, NOT the order they appear in the initializer list.** Writing the list out of declaration order is a bug magnet.

```cpp
class Range {
    int high_;
    int low_;
    int span_;
public:
    Range(int lo, int hi)
        : low_(lo), high_(hi), span_(high_ - low_) {}   // LOOKS fine, but...
    //   declaration order is: high_, low_, span_
    //   so span_ is computed using high_ (OK) and low_ — but low_ hasn't been
    //   initialized yet IF span_ were declared first! Here span_ is last, so it's
    //   actually fine — but reorder declarations and it silently breaks.
};
```

The canonical broken version:

```cpp
class Buf {
    int* data_;
    size_t size_;
public:
    Buf(size_t n)
        : size_(n), data_(new int[size_]) {}   // init list says size_ first...
    // ...but data_ is DECLARED first, so data_ is initialized FIRST, using size_
    // which is STILL GARBAGE → undefined behavior / wrong allocation size.
};
```

> **The rule and the fix:** always write the initializer list in **declaration order**, and enable `-Wreorder` (GCC/Clang warn when list order ≠ declaration order). The deeper lesson: the initializer-list order is *cosmetic*; declaration order is *authoritative*.

### In-class member initializers (C++11)

You can give members default values right where they're declared. The constructor's init list overrides them if it initializes that member.

```cpp
class Widget {
    int width_ = 100;        // in-class initializer (default)
    int height_ = 50;
    std::string name_ = "untitled";
public:
    Widget() = default;                                // uses all the in-class defaults
    Widget(int w) : width_(w) {}                       // overrides width_, keeps height_/name_
};
```

This reduces repetition (you don't repeat defaults across multiple constructors) and ensures members are never accidentally left uninitialized.

### Converting constructors and `explicit` — the §28 connection

A constructor callable with a single argument is a **converting constructor**: it defines an *implicit conversion* from the argument type to the class type. Recall from Part 3 §28 that user-defined conversions participate in overload resolution. This can cause surprising implicit conversions:

```cpp
class Meters {
    double value_;
public:
    Meters(double v) : value_(v) {}    // converting constructor: double → Meters (implicit!)
};
void travel(Meters m);
travel(5.0);     // COMPILES: 5.0 implicitly becomes Meters(5.0). Intended? Maybe not.
```

The fix is **`explicit`**, which disables the implicit conversion while still allowing explicit construction:

```cpp
class Meters {
    double value_;
public:
    explicit Meters(double v) : value_(v) {}
};
void travel(Meters m);
// travel(5.0);              // ERROR now — no implicit double → Meters
travel(Meters(5.0));         // OK — explicit
travel(Meters{5.0});         // OK — explicit
```

> **Best practice (Core Guidelines C.46):** make single-argument constructors `explicit` by default, unless you specifically *want* implicit conversion (rare — `std::string` from `const char*` is a deliberate exception). This prevents the whole class of "I didn't mean to convert that" bugs that §28's user-defined-conversion ranking enables. C++20 added `explicit(bool)` for conditional explicitness in generic code.

### Delegating constructors (C++11)

One constructor can call another, avoiding duplicated initialization logic:

```cpp
class Rect {
    int w_, h_;
public:
    Rect(int w, int h) : w_(w), h_(h) {}
    Rect(int side) : Rect(side, side) {}   // DELEGATES to Rect(int,int) — no duplicated logic
    Rect() : Rect(0, 0) {}                 // delegates to the two-arg ctor
};
```

### `= default` and `= delete`

```cpp
class Widget {
public:
    Widget() = default;                     // explicitly ask for the compiler-generated default ctor
    Widget(const Widget&) = delete;         // FORBID copying — any attempt is a compile error
};
```

`= default` requests the compiler's implicit version (clearer than an empty body, and sometimes keeps the type *trivial* for optimization). `= delete` removes a function entirely — most often used to make a type non-copyable (a `unique_ptr` is non-copyable this way) or to ban dangerous overloads.

### When constructors are implicitly generated

The compiler generates a **default constructor** *only if you declare no constructors at all*. The moment you declare *any* constructor (even a parameterized one), the implicit default constructor disappears:

```cpp
class A { };                          // gets an implicit default constructor → A a; works
class B { B(int) {} };                // declared a ctor → NO implicit default → B b; FAILS
class C { C() = default; C(int) {} }; // explicitly bring back the default → C c; works
```

## Bad → Better → Best

**Bad** — assignment in body, wrong init order, implicit converting ctor:
```cpp
class Temperature {
    double celsius_;
    double fahrenheit_;
public:
    Temperature(double c) {                 // implicit conversion from double — surprising
        fahrenheit_ = c * 9.0/5.0 + 32;     // assignment in body
        celsius_ = c;                       // both default-init'd then assigned
    }
};
```

**Better** — init list, explicit:
```cpp
class Temperature {
    double celsius_;
    double fahrenheit_;
public:
    explicit Temperature(double c)
        : celsius_(c), fahrenheit_(c * 9.0/5.0 + 32) {}   // declaration order, direct init
};
```

**Best** — in-class defaults, delegation, explicit, defaulted special members:
```cpp
class Temperature {
    double celsius_ = 0.0;
    double fahrenheit_ = 32.0;
public:
    Temperature() = default;
    explicit Temperature(double c)
        : celsius_(c), fahrenheit_(c * 9.0/5.0 + 32) {}
};
```

## Real-world relevance

- **Member initializer lists** are mandatory in performance-sensitive code — the default-then-assign waste of body assignment shows up in profilers for objects constructed in hot loops.
- **`explicit`** prevents real bugs in APIs that take strong-typed wrappers (`Meters`, `UserId`, `Milliseconds`) — without it, raw numbers silently slip through.
- **`= delete`** defines the non-copyable types at the heart of resource management (`unique_ptr`, `std::mutex`, `std::thread`).
- **The init-order trap** has caused real UB in production (`data_(new int[size_])` with `size_` uninitialized); `-Wreorder` is on by default in many CI setups because of it.

## Interview relevance

#### Easy

- Why prefer the member initializer list over assigning in the constructor body?
- What does `explicit` do, and when should a constructor be `explicit`?

#### Medium

- In what order are members initialized, and why is writing the init list out of declaration order dangerous?
- When does the compiler *not* generate a default constructor for you?

#### Hard

- Show a constructor where the initialization-order rule causes undefined behavior, explain precisely why, and give two fixes. Then explain how a single-argument non-`explicit` constructor interacts with the overload-resolution ranking from Part 3 §28.

##### Output prediction question

```cpp
#include <iostream>
class Order {
    int total_;
    int count_;
public:
    Order(int c) : count_(c), total_(count_ * 10) {}   // note the declaration order below
    int total() const { return total_; }
    int count() const { return count_; }
};
int main() {
    Order o(3);
    std::cout << o.total() << ' ' << o.count() << '\n';
}
```

**Expected output:** **Undefined behavior** — `total_` is likely garbage (often a large/negative number); `count_` is `3`.

**Reasoning.** Members are initialized in **declaration order**: `total_` is declared *first*, so it's initialized *first* — but its initializer `count_ * 10` reads `count_`, which **has not been initialized yet** (it's declared second). So `total_` is computed from an indeterminate `count_` → UB. Then `count_` is initialized to 3. The initializer list's order (`count_(c), total_(...)`) is *cosmetic and misleading*. **Common mistake:** predicting `30 3` by reading the init list left-to-right. **Interview tip:** "declaration order wins; the init list order is a lie" — and `-Wreorder` catches it.

---

# 36. Destructors

## Concept overview

### What a destructor does and when it runs

A **destructor** runs when an object's lifetime ends, with one job: **release whatever the object owns** (memory, file handles, locks, sockets). It's named `~ClassName`, takes no parameters, returns nothing, and **cannot be overloaded** — there's exactly one per class.

```cpp
class FileHandle {
    std::FILE* f_;
public:
    explicit FileHandle(const char* path) : f_(std::fopen(path, "r")) {}
    ~FileHandle() { if (f_) std::fclose(f_); }     // release the resource — automatically
};
```

When destructors run (this list *is* the RAII contract, §40):

| Object kind | Destructor runs when... |
|-------------|-------------------------|
| automatic (local) | it goes out of scope (the closing `}`) — Part 2 §13 |
| static / global | program termination (reverse order of construction) |
| heap (`new`) | you call `delete` (or a smart pointer does, Part 5) |
| member subobject | its enclosing object is destroyed |
| temporary | end of the full expression (unless lifetime-extended, Part 2 §17) |

**Destruction order is the reverse of construction order** — last constructed, first destroyed (it's a stack discipline, Part 2 §16). This matters enormously for dependencies: if `A` is constructed before `B`, then `B` is destroyed before `A`, so `B` can safely depend on `A` during its destruction.

### Why this is C++'s superpower

In garbage-collected languages (Java, Python, C#), you don't know *when* an object is reclaimed — finalizers run "eventually," nondeterministically. In C++, destruction is **deterministic**: it happens at a precise, predictable point. This is what makes RAII possible (§40) and is *why* C++ doesn't need a `finally` block — the destructor *is* the `finally`. A `std::lock_guard`'s destructor releasing a mutex at scope exit, on *every* path including exceptions, is more reliable than any hand-written `finally`.

### The virtual destructor — a Part 6 preview you need now

Here is a rule you must internalize before you ever write inheritance (Part 6): **if a class is meant to be used polymorphically (deleted through a base-class pointer), its destructor must be `virtual`.** Otherwise you get undefined behavior — only the base destructor runs, and the derived part leaks or corrupts.

```cpp
struct Base {
    ~Base() { std::cout << "~Base\n"; }              // NON-virtual — DANGER
};
struct Derived : Base {
    std::string data_ = std::string(1000, 'x');      // owns resources
    ~Derived() { std::cout << "~Derived\n"; }
};

Base* p = new Derived;
delete p;     // UB! Only ~Base runs. ~Derived never runs → data_ leaks.
              // (In practice: prints "~Base" only; the 1000-char string leaks.)
```

The fix:

```cpp
struct Base {
    virtual ~Base() { std::cout << "~Base\n"; }      // virtual → correct polymorphic deletion
};
// Now `delete p;` calls ~Derived then ~Base. Output: "~Derived\n~Base\n"
```

> **The rule, stated sharply:** *a base class destructor should be either `virtual` (and public) or `protected` (and non-virtual).* Public + non-virtual is the trap. We'll fully unpack vtables and dispatch in Part 6, but the *consequence* — leak/UB on polymorphic delete — must be in your reflexes now.

### Destructors and exceptions

A destructor should **never** throw an exception. If a destructor throws during stack unwinding (while another exception is already propagating, §40), the program calls `std::terminate` and dies. Since C++11, destructors are implicitly `noexcept` (Part 11). The rule: destructors clean up; they do not fail.

### When the destructor is implicitly generated

If you don't declare one, the compiler generates a public, non-virtual destructor that destroys each member in reverse declaration order. For a class whose members are all RAII types (smart pointers, containers), this implicit destructor is *exactly right* — which is the entire basis of the **Rule of Zero** (§39).

## Bad → Better → Best

**Bad** — manual resource release, non-virtual base destructor, leak on exception:
```cpp
class Logger {
    std::FILE* f_;
public:
    Logger(const char* p) : f_(std::fopen(p, "w")) {}
    void close() { std::fclose(f_); }    // caller must remember; leaks if they forget or throw
};
```

**Better** — destructor releases automatically:
```cpp
class Logger {
    std::FILE* f_;
public:
    explicit Logger(const char* p) : f_(std::fopen(p, "w")) {}
    ~Logger() { if (f_) std::fclose(f_); }   // RAII: released no matter how scope exits
};
```

**Best** — own nothing raw; let members manage themselves (Rule of Zero, §39):
```cpp
class Logger {
    std::ofstream out_;                  // std::ofstream's destructor closes the file
public:
    explicit Logger(const std::string& p) : out_(p) {}
    // No destructor needed — out_ cleans itself up. Copy/move handled correctly too.
};
```

## Real-world relevance

- **The non-virtual-destructor bug** is one of the most common real-world C++ leaks/UB, especially in plugin systems and class hierarchies; static analyzers and `-Wdelete-non-virtual-dtor` exist to catch it.
- **Deterministic destruction** is why C++ is chosen for systems where GC pauses are unacceptable (HFT, audio, games) — resources are freed exactly when scope ends.
- **Destructor-as-finally** underlies every RAII type in the standard library and beyond.

## Interview relevance

#### Easy

- When does a destructor run? In what order relative to construction?
- Can a destructor be overloaded? Take parameters?

#### Medium

- Why must a polymorphic base class have a `virtual` destructor? What happens if it doesn't?
- Why should destructors never throw?

#### Hard

- Explain why C++ doesn't need a `finally` block, connecting deterministic destruction to RAII and stack unwinding. Then state the precise rule for base-class destructors and the UB that the non-virtual case produces.

##### Output prediction question

```cpp
#include <iostream>
struct A { A(){std::cout<<"A";} ~A(){std::cout<<"~A";} };
struct B { B(){std::cout<<"B";} ~B(){std::cout<<"~B";} };
struct C {
    A a;
    B b;
    C(){std::cout<<"C";}
    ~C(){std::cout<<"~C";}
};
int main() { C c; std::cout << '\n'; }
```

**Expected output:**
```
ABC~C~B~A
```

**Reasoning.** Constructing `c`: members are constructed first, in **declaration order** — `a` (prints `A`), then `b` (prints `B`) — *then* the `C` constructor body runs (prints `C`). At `main`'s `}`, `c` is destroyed: the `C` destructor body runs first (prints `~C`), then members are destroyed in **reverse declaration order** — `b` (`~B`), then `a` (`~A`). So `ABC` then `~C~B~A`. **Common mistake:** putting `~C` last (after the members). The enclosing object's destructor *body* runs *before* its members are destroyed. **Interview tip:** "members built before the body, destroyed after it, in reverse order."

---

# 37. Copy Semantics

## Concept overview

### The two copy special members

When you write `T b = a;` or `b = a;`, you invoke one of two **copy operations**:

```cpp
class T {
public:
    T(const T& other);              // COPY CONSTRUCTOR: build a new T from an existing one
    T& operator=(const T& other);   // COPY ASSIGNMENT: overwrite an existing T from another
};
```

- **Copy constructor** runs when a *new* object is created from an existing one: `T b = a;`, `T b(a);`, passing by value, returning by value (modulo elision, Part 8).
- **Copy assignment** runs when an *already-constructed* object is overwritten: `b = a;`.

Distinguishing them is a common interview point: `T b = a;` is **construction** (copy ctor), not assignment, despite the `=` sign.

### Shallow vs deep copy — the disaster the compiler can't see

The compiler's implicitly-generated copy operations do a **memberwise copy**: each member is copied. For members that are values (`int`, `std::string`, `std::vector`), this is correct — each does its own deep copy. But for a **raw owning pointer**, memberwise copy copies the *pointer* (the address), not what it points to — a **shallow copy** — and now two objects believe they own the *same* heap block.

```cpp
class String {
    char* data_;
    size_t size_;
public:
    String(const char* s)
        : size_(std::strlen(s)), data_(new char[size_ + 1]) { std::strcpy(data_, s); }
    ~String() { delete[] data_; }     // each object deletes data_
    // NO user-defined copy → compiler generates a SHALLOW copy
};

void boom() {
    String a("hello");
    String b = a;       // shallow copy: b.data_ == a.data_ (SAME pointer!)
}                       // both destructors run: delete[] a.data_, then delete[] b.data_
                        // → DOUBLE FREE of the same block → UB / crash / heap corruption
```

```
 After the shallow copy:
   a.data_ ──┐
             ▼
          [h][e][l][l][o][\0]   ← ONE heap block
             ▲
   b.data_ ──┘
   Both destructors delete this block → double free.
```

The fix is a **deep copy**: allocate a *new* buffer and copy the contents, so each object owns its own.

```cpp
String(const String& other)
    : size_(other.size_), data_(new char[other.size_ + 1]) {   // OWN buffer
    std::strcpy(data_, other.data_);
}
```

> **This is the single most important reason the Rule of Three exists (§39):** if your destructor does `delete[]`, the *default* copy is wrong (double-free), so you *must* supply a deep copy too. The compiler will not warn you — it generates the shallow copy silently. This bug killed countless programs before smart pointers (Part 5) and value-type members (Rule of Zero) made manual buffers rare.

### Copy assignment — the three hazards

A correct copy assignment must handle three things the copy constructor doesn't:

1. **Self-assignment** (`a = a`): naively deleting `data_` then copying from `other` (which *is* `this`) reads freed memory.
2. **Releasing the old resource** before acquiring the new one (the target already owns something).
3. **Exception safety**: if allocation throws mid-assignment, the object shouldn't be left half-updated.

The elegant solution to all three is the **copy-and-swap idiom**:

```cpp
class String {
    char* data_;
    size_t size_;
    friend void swap(String& a, String& b) noexcept {   // friend (§43) for ADL (Part 3 §31)
        using std::swap;
        swap(a.data_, b.data_);
        swap(a.size_, b.size_);
    }
public:
    // ... constructor, destructor, copy constructor as above ...
    String& operator=(String other) {   // NOTE: take BY VALUE (makes a copy via the copy ctor)
        swap(*this, other);              // swap our guts with the copy; 'other's destructor
        return *this;                    // then frees what WE used to own. Done.
    }
};
```

Why copy-and-swap is beautiful: the parameter `other` is a *copy* made by the copy constructor (so if allocation throws, it throws *there*, before we've touched `*this` — **strong exception guarantee**); `swap` is `noexcept` (no throwing once we start mutating); self-assignment is automatically safe (you'd just swap with a copy of yourself); and the old resource is freed when `other` (now holding our old guts) is destroyed. One short function, all three hazards handled.

### When copy operations are implicitly generated

The compiler generates copy constructor and copy assignment (as memberwise copies) **unless** you declare a move operation (which deletes them) or, for copy assignment, declare a destructor or copy constructor (deprecated-but-allowed generation). The interaction matrix is in §39.

## Bad → Better → Best

**Bad** — owns a raw buffer, relies on the default shallow copy → double free:
```cpp
class Buffer { int* p_; public: Buffer(int n):p_(new int[n]){} ~Buffer(){delete[] p_;} };
Buffer a(10); Buffer b = a;   // double free at scope end
```

**Better** — provide a correct deep copy (Rule of Three):
```cpp
class Buffer {
    int* p_; size_t n_;
public:
    Buffer(size_t n) : p_(new int[n]), n_(n) {}
    Buffer(const Buffer& o) : p_(new int[o.n_]), n_(o.n_) { std::copy(o.p_, o.p_+n_, p_); }
    Buffer& operator=(Buffer o) { std::swap(p_, o.p_); std::swap(n_, o.n_); return *this; } // copy-and-swap
    ~Buffer() { delete[] p_; }
};
```

**Best** — don't own raw memory at all; use a value-type member (Rule of Zero, §39):
```cpp
class Buffer {
    std::vector<int> data_;     // vector handles deep copy, move, and cleanup correctly
public:
    explicit Buffer(size_t n) : data_(n) {}
    // No destructor, no copy, no assignment needed — all correct by default.
};
```

## Real-world relevance

- **Shallow-copy double-frees** were a defining bug class of pre-modern C++; the *entire* motivation for `std::unique_ptr`/`shared_ptr` (Part 5) and value containers is to make this category structurally impossible.
- **Copy-and-swap** is a textbook idiom you'll see in any well-written resource-owning class and in interview "implement a string class" questions.
- **Expensive accidental copies** (passing/returning owning types by value without moves) are a top performance issue — the move operations (§38) and Rule of Five exist to make those copies cheap.

## Interview relevance

#### Easy

- Distinguish the copy constructor from copy assignment. Which does `T b = a;` invoke?
- What's the difference between a shallow and a deep copy?

#### Medium

- Why does a class with a raw owning pointer and a destructor need a user-defined copy constructor? What happens if it doesn't have one?
- Explain the copy-and-swap idiom and the three problems it solves at once.

#### Hard

- Implement a copy-correct `String` class with a raw `char*` buffer (constructor, destructor, copy constructor, copy assignment). Explain the self-assignment and exception-safety hazards and how copy-and-swap addresses both.

##### Output prediction question

```cpp
#include <iostream>
struct Tracker {
    int id;
    Tracker(int i) : id(i) { std::cout << "ctor " << id << '\n'; }
    Tracker(const Tracker& o) : id(o.id) { std::cout << "copy " << id << '\n'; }
    Tracker& operator=(const Tracker& o) { id = o.id; std::cout << "assign " << id << '\n'; return *this; }
};
int main() {
    Tracker a(1);
    Tracker b = a;     // line X
    Tracker c(2);
    c = a;             // line Y
}
```

**Expected output:**
```
ctor 1
copy 1
ctor 2
assign 1
```

**Reasoning.** `Tracker a(1)` → `ctor 1`. Line X `Tracker b = a;` is **construction** of a new object → copy *constructor* → `copy 1` (not "assign"). `Tracker c(2)` → `ctor 2`. Line Y `c = a;` overwrites an existing object → copy *assignment* → `assign 1`. **Common mistake:** reading `b = a` (line X) as assignment because of the `=`. **Interview tip:** "`=` at the point of declaration is construction; `=` on an existing object is assignment."

---

# 38. Move Semantics

## Concept overview

> This is a special-member-level introduction. The deep machinery — value categories, `std::move`, `std::forward`, universal references, perfect forwarding, copy elision — is **Part 8**. Here we cover *what the move special members are and why they exist*, because they're part of the class-design story (Rule of Five, §39).

### The problem move solves

Copying is expensive when an object owns a large resource. Consider returning a million-element vector:

```cpp
std::vector<int> makeData() {
    std::vector<int> v(1'000'000);
    /* fill v */
    return v;
}
std::vector<int> result = makeData();   // pre-C++11: potentially COPY a million ints. Wasteful.
```

But the source `v` is about to be destroyed — it's a *temporary* from the caller's perspective. Why *copy* its million ints into `result` and then *delete* the originals, when we could just **transfer ownership** of the existing buffer? That transfer — stealing the guts of an expiring object instead of duplicating them — is **move semantics**, added in C++11.

### The two move special members

```cpp
class T {
public:
    T(T&& other) noexcept;              // MOVE CONSTRUCTOR: steal from a soon-to-die T
    T& operator=(T&& other) noexcept;   // MOVE ASSIGNMENT: release ours, steal from other
};
```

The `T&&` is an **rvalue reference** (Part 2 §17, fully explained in Part 8) — it binds to *temporaries* and *things you've marked movable*. A move operation transfers the resource and leaves the source in a **valid-but-unspecified state** (typically empty), so the source's destructor does no harm.

```cpp
class Buffer {
    int* data_;
    size_t size_;
public:
    // Move constructor: TAKE other's buffer, leave other empty.
    Buffer(Buffer&& other) noexcept
        : data_(other.data_), size_(other.size_) {   // steal the pointer (no allocation, no copy!)
        other.data_ = nullptr;                       // leave 'other' in a safe, destructible state
        other.size_ = 0;
    }
    ~Buffer() { delete[] data_; }                     // deleting nullptr is safe → moved-from is fine
};
```

```
 Before move:  src.data_ ──► [....big buffer....]      dst.data_ ──► nullptr
 After move:   src.data_ ──► nullptr                   dst.data_ ──► [....big buffer....]
 No bytes copied — just two pointers reassigned. O(1) instead of O(n).
```

A copy of a million-element vector is O(n) and allocates; a *move* is O(1) — it swaps a few pointers. That's the entire payoff.

### `std::move` is just a cast

A crucial clarification (full detail in Part 8): **`std::move` does not move anything.** It's a cast that turns an lvalue into an rvalue reference, *signaling* "you may move from this." The actual moving is done by the move constructor/assignment that the cast then selects.

```cpp
std::string a = "hello";
std::string b = std::move(a);   // std::move(a) casts a to rvalue → selects the MOVE ctor
                                // b steals a's buffer; a is now valid-but-unspecified (likely "")
// reading a's VALUE now is allowed but unspecified; assigning a a new value is fine.
```

### `noexcept` on moves — why it's not optional

Move operations should be marked `noexcept`. The reason is concrete and performance-critical: **`std::vector` will only *move* its elements during reallocation if their move constructor is `noexcept`; otherwise it *copies* them** (to preserve its strong exception guarantee). So a non-`noexcept` move silently degrades your type to copy-on-grow inside vectors — a real, measurable performance loss. (Part 8 / Part 9 detail this.)

### When move operations are implicitly generated — the suppression trap

The compiler generates move operations **only if** you declare *none* of: a destructor, a copy constructor, a copy assignment, or any move operation. This leads to a critical, surprising rule:

> **Declaring a destructor (even `= default`) suppresses the implicit move operations.** The class then falls back to *copying* where it could have moved — a silent performance regression.

```cpp
class Widget {
    std::vector<int> data_;
public:
    ~Widget() {}        // declared a destructor → NO implicit move ctor/assign generated!
};                      // now Widget copies its vector where it could have moved → slow
```

This is *the* reason the Rule of Five (§39) says "if you declare any of the five, consider all of them." The fix is usually to *not* declare the destructor (Rule of Zero) or to explicitly `= default` the move operations.

## Bad → Better → Best

**Bad** — owning type with a destructor but no move ops → silently copies:
```cpp
class Image {
    std::vector<uint8_t> pixels_;
public:
    ~Image() { /* log("destroyed") */ }    // declaring this killed the implicit moves → copies
};
```

**Better** — explicitly default all five so moves are restored:
```cpp
class Image {
    std::vector<uint8_t> pixels_;
public:
    ~Image() = default;
    Image(const Image&) = default;
    Image& operator=(const Image&) = default;
    Image(Image&&) noexcept = default;
    Image& operator=(Image&&) noexcept = default;
};
```

**Best** — Rule of Zero: don't declare *any* of them; the member's correct moves come free:
```cpp
class Image {
    std::vector<uint8_t> pixels_;     // vector is movable; Image is movable for free
public:
    explicit Image(size_t n) : pixels_(n) {}
    // No special members declared → compiler generates correct copy AND move automatically.
};
```

## Real-world relevance

- **Move semantics is why modern C++ returns big objects by value freely** — `std::vector<T> build()` returns are cheap (move + elision, Part 8), enabling a clean functional style that was unthinkably slow pre-C++11.
- **`noexcept` moves** materially affect `std::vector`/`std::string` performance during growth — library authors and performance engineers check this religiously.
- **The destructor-suppresses-move trap** causes real, hard-to-spot slowdowns; "why is my type copying?" is a common profiling discovery, and the answer is often a stray user-declared destructor.

## Interview relevance

#### Easy

- What problem does move semantics solve? How is a move cheaper than a copy?
- Does `std::move` move anything?

#### Medium

- Why should move operations be `noexcept`? What does `std::vector` do differently for `noexcept` vs throwing moves?
- What state is a moved-from object left in, and what are you allowed to do with it?

#### Hard

- Explain the rule for when the compiler implicitly generates move operations, including why declaring a destructor suppresses them. Show a class that silently copies because of this, and two ways to fix it.

##### Output prediction question

```cpp
#include <iostream>
#include <string>
#include <utility>
int main() {
    std::string a = "hello world this is long enough to avoid SSO games";
    std::string b = std::move(a);
    std::cout << "b=" << b << '\n';
    std::cout << "a.size()=" << a.size() << '\n';   // what is a's state now?
    a = "reborn";                                    // is this OK?
    std::cout << "a=" << a << '\n';
}
```

**Expected output (typical):**
```
b=hello world this is long enough to avoid SSO games
a.size()=0
a=reborn
```
…with the caveat that `a.size()` is **valid but unspecified** (commonly 0).

**Reasoning.** `std::move(a)` casts `a` to an rvalue, selecting `std::string`'s move constructor for `b`, which steals `a`'s buffer. `b` now holds the text. `a` is left **valid-but-unspecified** — in practice empty (size 0) for most implementations, but the standard only guarantees it's in a usable state, not specifically empty. Assigning `a = "reborn"` is perfectly fine — a moved-from object can be reassigned. **Common mistake:** thinking `a` is destroyed or unusable, or that `a.size()` is *guaranteed* 0. **Interview tip:** "moved-from = valid but unspecified; you may assign to it or destroy it; don't rely on its value."

---

# 39. The Rule of Zero / Three / Five

## Concept overview

This is the synthesis of §35–38 — the rule that tells you *which special members to write*. There are **six special members** the compiler may generate:

1. Default constructor
2. Destructor
3. Copy constructor
4. Copy assignment operator
5. Move constructor
6. Move assignment operator

The "Rules" govern the **last five** (the ones that deal with copying/moving/destroying resources).

### The Rule of Three (C++98)

> **If a class needs a user-defined destructor, copy constructor, *or* copy assignment operator, it almost certainly needs all three.**

The logic (from §37): if your destructor does something nontrivial (like `delete[] data_`), it's because the object *owns* a resource. But then the *default* copy operations do a shallow copy → double-free (§37). So owning a resource forces all three to be consistent. Needing one is a near-certain sign you need the others.

### The Rule of Five (C++11)

> **If you define any of the destructor, copy constructor, or copy assignment, you should also consider the move constructor and move assignment** — because declaring any of the "three" *suppresses* the implicit move operations (§38), silently degrading your type to copy-only.

So the modern complete set, when you manage a resource manually, is **five**: destructor, copy ctor, copy assignment, move ctor, move assignment.

### The special-member generation matrix

This is the precise (and genuinely tricky) interaction. "User-declared" means you wrote it — even `= default` or `= delete` counts as declaring.

| If you declare... | Default ctor | Destructor | Copy ctor | Copy assign | Move ctor | Move assign |
|-------------------|:---:|:---:|:---:|:---:|:---:|:---:|
| **nothing** | ✅ generated | ✅ | ✅ | ✅ | ✅ | ✅ |
| **any constructor** | ❌ suppressed | ✅ | ✅ | ✅ | ✅ | ✅ |
| **destructor** | ✅ | — | ✅ (deprecated) | ✅ (deprecated) | ❌ **suppressed** | ❌ **suppressed** |
| **copy ctor** | ❌ | ✅ | — | ✅ (deprecated) | ❌ suppressed | ❌ suppressed |
| **move ctor** | ❌ | ✅ | ❌ **deleted** | ❌ **deleted** | — | ❌ suppressed |
| **move assign** | ❌ | ✅ | ❌ deleted | ❌ deleted | ❌ suppressed | — |

Two takeaways that cause real bugs:
- **Declaring a destructor kills your moves** (the §38 trap) — your type still *copies*, just slower than it should.
- **Declaring any move operation *deletes* the copy operations** — your type becomes move-only (which is exactly what you want for `unique_ptr`-like types, but a surprise otherwise).

### The Rule of Zero (the modern best practice)

> **Design your classes so they need *none* of the five.** Use members that already manage their own resources correctly — `std::vector`, `std::string`, `std::unique_ptr`, `std::shared_ptr` (Part 5) — and the compiler-generated special members will be correct for free.

This is the goal you should aim for in 95% of classes:

```cpp
class Document {
    std::string title_;                          // manages its own memory
    std::vector<std::string> paragraphs_;        // manages its own memory
    std::unique_ptr<Metadata> meta_;             // manages its own lifetime (Part 5)
public:
    explicit Document(std::string title) : title_(std::move(title)) {}
    // ZERO special members declared. Compiler generates correct:
    //   destructor (destroys members), move ctor/assign (moves members),
    //   copy... wait — unique_ptr is move-only, so copy is auto-DELETED. Document is move-only,
    //   correctly, because one of its members can't be copied. The compiler got it right.
};
```

The Rule of Zero is the payoff of all of Part 4: by composing RAII members, you push *all* resource management into well-tested library types and write classes that are correct by construction. **Manual Rule-of-Five classes should be rare — they belong in low-level resource wrappers (the smart pointers and containers themselves), not in everyday application code.**

## Bad → Better → Best

**Bad** — Rule of Three violated (destructor only) → double-free *and* silent copies:
```cpp
class Texture {
    GLuint id_;
public:
    Texture() { glGenTextures(1, &id_); }
    ~Texture() { glDeleteTextures(1, &id_); }   // owns a resource, but no copy/move control
};                                               // copying → two objects delete the same id_
```

**Better** — full Rule of Five (correct, but verbose; appropriate for a true resource wrapper):
```cpp
class Texture {
    GLuint id_ = 0;
public:
    Texture() { glGenTextures(1, &id_); }
    ~Texture() { if (id_) glDeleteTextures(1, &id_); }
    Texture(const Texture&) = delete;                      // GL textures aren't trivially copyable
    Texture& operator=(const Texture&) = delete;
    Texture(Texture&& o) noexcept : id_(std::exchange(o.id_, 0)) {}   // steal, null the source
    Texture& operator=(Texture&& o) noexcept {
        if (this != &o) { if (id_) glDeleteTextures(1,&id_); id_ = std::exchange(o.id_, 0); }
        return *this;
    }
};
```

**Best** — Rule of Zero via a reusable RAII handle (write the wrapper once, then never again):
```cpp
// A generic move-only handle (the kind of thing that lives in a utility header):
struct TextureDeleter { void operator()(GLuint id) const { if (id) glDeleteTextures(1, &id); } };
// then:
class Material {
    UniqueHandle<GLuint, TextureDeleter> texture_;   // manages itself; Material needs NO special members
    std::string name_;
public:
    // Rule of Zero — correct move-only semantics inherited from the handle.
};
```

## Real-world relevance

- **The Rule of Zero is the dominant guidance** in modern codebases (Google, LLVM, the Core Guidelines) — application classes almost never write the five; they compose RAII members.
- **Manual Rule-of-Five wrappers** are exactly where you find `std::unique_ptr`, file handles, GPU resource handles, lock types — the thin layer between raw OS/hardware resources and the rest of the program.
- **The "destructor killed my moves" regression** is a frequent real-world performance bug; reviewers flag any user-declared destructor and ask "did you mean to disable moves?"

## Interview relevance

#### Easy

- State the Rule of Three and the Rule of Five.
- What is the Rule of Zero, and why is it the modern default?

#### Medium

- Why does declaring a destructor suppress the implicitly generated move operations? What's the consequence?
- Why does declaring a move constructor delete the copy operations?

#### Hard

- Walk through the special-member generation matrix for a class that declares only a destructor. Explain exactly which of the other five exist, which are suppressed, and the performance/correctness consequences. Then rewrite the class to follow the Rule of Zero.

##### Output prediction question

```cpp
#include <iostream>
#include <vector>
struct A {
    std::vector<int> v = std::vector<int>(1000);
    ~A() {}                                  // user-declared destructor (does nothing)
};
struct B {
    std::vector<int> v = std::vector<int>(1000);
    // no destructor declared
};
template <class T> T makeAndReturn() { T t; return t; }   // returns by value
int main() {
    A a = makeAndReturn<A>();   // is the inner vector moved or copied on return?
    B b = makeAndReturn<B>();
    std::cout << a.v.size() << ' ' << b.v.size() << '\n';
}
```

**Expected output:**
```
1000 1000
```
…but with a crucial *behavioral* difference the output alone hides.

**Reasoning.** Both print 1000 (the vectors have 1000 elements either way). The hidden difference: `A` declares a destructor, which **suppresses A's implicit move operations** (§38). So when `makeAndReturn<A>` returns (in cases where the compiler can't elide the copy, Part 8), `A` would *copy* its 1000-element vector. `B` declares no destructor, so `B` gets implicit move operations and would *move* the vector (O(1)). **Interview tip:** the *output* is identical, but `A` is silently slower — this is the classic "why is my type copying?" regression, and the answer is the empty user-declared destructor. (Note: in many real return scenarios, copy elision / NRVO from Part 8 hides even this; the point is that `A`'s *fallback* is a copy and `B`'s is a move.)

---

# 40. RAII

## Concept overview

### The crown jewel

**RAII — Resource Acquisition Is Initialization** — is the most important idiom in C++, and arguably C++'s single greatest contribution to programming. (Stroustrup coined the term; he has said the name is "terrible" but the technique is fundamental.) The idea is deceptively simple:

> **Tie a resource's lifetime to an object's lifetime. Acquire the resource in the constructor; release it in the destructor.** Then the resource is *automatically* and *deterministically* released when the object goes out of scope — on *every* exit path, including exceptions.

The name is about the *acquisition* half (acquire = initialize), but the *power* is in the *release* half: the destructor (§36) running automatically at scope exit (Part 2 §16) means **you cannot forget to release, and you cannot leak on an early return or an exception.**

### Why it's more than "destructors clean up"

The deep insight is the interaction with **stack unwinding**. When an exception is thrown, C++ *unwinds* the stack — it destroys, in reverse order, every automatic object between the `throw` and the `catch`. Because RAII objects release their resources in their destructors, **stack unwinding automatically releases every held resource as the exception propagates.** This is what makes exception-safe code *possible* without a `finally` block.

```cpp
void process() {
    std::lock_guard<std::mutex> lock(mtx_);   // acquire: locks mtx_ in the constructor
    auto file = std::ifstream("data.txt");    // acquire: opens the file
    auto buf  = std::vector<char>(1'000'000); // acquire: heap memory

    parse(file, buf);     // if THIS THROWS...
    validate(buf);        // ...or this...

}   // ...stack unwinding runs ALL THREE destructors in reverse: buf freed, file closed,
    // mtx_ UNLOCKED. No leaks, no deadlock, no matter what threw. Zero cleanup code written.
```

Compare to the manual alternative in a language without RAII (or pre-RAII C):

```cpp
// The error-prone manual version RAII eliminates:
mtx_.lock();
FILE* f = fopen("data.txt", "r");
char* buf = (char*)malloc(1000000);
if (!parse(f, buf)) { free(buf); fclose(f); mtx_.unlock(); return; }   // cleanup repeated...
if (!validate(buf)) { free(buf); fclose(f); mtx_.unlock(); return; }   // ...on EVERY path...
free(buf); fclose(f); mtx_.unlock();                                   // ...and easy to get wrong.
```

Every early return must repeat the cleanup; miss one and you leak or deadlock. RAII *deletes all of it.*

### RAII vs the alternatives

| Mechanism | Cleanup timing | Reliability | Cost |
|-----------|---------------|-------------|------|
| **RAII (C++)** | deterministic, at scope exit | automatic on all paths incl. exceptions | zero overhead |
| `try`/`finally` (Java/C#) | deterministic, but you must write `finally` | depends on programmer remembering | runtime |
| Garbage collection (Java/Go/C#) | nondeterministic ("eventually") | memory yes; *other* resources (files, locks) no | GC pauses |
| Manual (C) | wherever you write `free`/`close` | error-prone (every path) | zero, if correct |

> **The killer point about GC:** garbage collection reclaims *memory*, but does nothing deterministic for *other* resources — file handles, sockets, locks, database connections. That's why GC'd languages *still* need `try`/`finally` or `using`/`with` for non-memory resources. RAII handles *all* resources uniformly with one mechanism. This is a central reason C++ remains dominant where deterministic resource management matters.

### The standard library is built on RAII

You already use RAII constantly:

- `std::vector`, `std::string` — own heap memory; free it in their destructors.
- `std::unique_ptr`, `std::shared_ptr` (Part 5) — own heap objects; delete them.
- `std::lock_guard`, `std::unique_lock`, `std::scoped_lock` (Part 10) — own a mutex lock; release it.
- `std::fstream` — owns a file; closes it.
- `std::jthread` (C++20) — owns a thread; joins it.

Writing your own RAII wrapper for any resource (a C library handle, a GPU buffer, a network connection) is the idiomatic pattern, and it's exactly the Rule-of-Five/Rule-of-Zero work from §39.

### The scope-guard pattern

For ad-hoc cleanup that doesn't warrant a named class, the **scope guard** runs arbitrary code at scope exit:

```cpp
// Conceptually (a real one is a small template; std::experimental::scope_exit / many libs provide it):
auto guard = makeScopeExit([&]{ cleanup(); });   // cleanup() runs when guard is destroyed
// ... do work; on any return or throw, cleanup() runs exactly once.
```

## Bad → Better → Best

**Bad** — manual acquire/release, leaks on the throwing path:
```cpp
void f() {
    Resource* r = acquire();
    risky();              // throws → release() never called → LEAK
    release(r);
}
```

**Better** — RAII wrapper:
```cpp
class ResourceGuard {
    Resource* r_;
public:
    ResourceGuard() : r_(acquire()) {}
    ~ResourceGuard() { release(r_); }   // released on every path
    Resource* get() { return r_; }
    ResourceGuard(const ResourceGuard&) = delete;   // non-copyable (Rule of Five mindset)
};
void f() { ResourceGuard g; risky(); }   // exception-safe; release guaranteed
```

**Best** — use an existing RAII type, write nothing:
```cpp
void f() {
    auto r = std::make_unique<Resource>();   // Part 5: owns and frees automatically
    risky();
}                                            // r's destructor frees Resource on any exit
```

## Real-world relevance

- **RAII is non-negotiable in production C++** — every serious style guide mandates it; manual `new`/`delete`, `lock`/`unlock`, `open`/`close` pairs are code-review red flags.
- **Exception safety** in libraries (the STL's strong guarantees) is *built* on RAII + stack unwinding.
- **Lock management** via `lock_guard`/`scoped_lock` prevents deadlocks-on-exception, a real class of concurrency bugs (Part 10).
- **Game engines, browsers, databases** wrap every GPU buffer, socket, and transaction in RAII handles so resource leaks become structurally impossible.

## Interview relevance

This is among the most important interview topics in all of C++. Expect it everywhere.

#### Easy

- What does RAII stand for, and what's the core idea?
- Name three RAII types from the standard library.

#### Medium

- Why does C++ not need a `finally` block? Explain in terms of destructors and stack unwinding.
- Why is RAII better than garbage collection for managing *non-memory* resources like file handles and locks?

#### Hard

- Walk through what happens to three RAII objects (a lock, a file, a buffer) when an exception is thrown in the middle of a function. Explain stack unwinding, the order of destruction, and why this guarantees no leak or deadlock. Then contrast with the manual C-style cleanup it replaces.

##### Output prediction question

```cpp
#include <iostream>
#include <stdexcept>
struct Guard {
    const char* name;
    Guard(const char* n) : name(n) { std::cout << "acquire " << name << '\n'; }
    ~Guard() { std::cout << "release " << name << '\n'; }
};
void run() {
    Guard a("A");
    Guard b("B");
    throw std::runtime_error("boom");   // exception thrown here
    Guard c("C");                       // never reached
}
int main() {
    try { run(); }
    catch (const std::exception& e) { std::cout << "caught: " << e.what() << '\n'; }
}
```

**Expected output:**
```
acquire A
acquire B
release B
release A
caught: boom
```

**Reasoning.** `a` then `b` are constructed (`acquire A`, `acquire B`). The `throw` triggers **stack unwinding**: every fully-constructed automatic object in the current scope is destroyed in **reverse order** — `b` first (`release B`), then `a` (`release A`). `c` is never constructed (the throw precedes it), so it's never released. Control transfers to the `catch` → `caught: boom`. **Common mistake:** forgetting that destructors run *during* unwinding, or getting the order wrong. **Interview tip:** "stack unwinding destroys constructed automatics in reverse order as the exception propagates — that's RAII making the code exception-safe with zero cleanup code."

---

# 41. Object Lifetime

## Concept overview

We've touched lifetime throughout; here we consolidate the *order* rules and the famous cross-TU hazard.

### Construction and destruction order — the complete picture

For a single object, especially with inheritance (Part 6) and members:

**Construction order:**
1. Base class subobjects, in order of inheritance (Part 6).
2. Non-static data members, in **declaration order** (§35 — *not* init-list order).
3. The constructor body.

**Destruction order: the exact reverse:**
1. The destructor body.
2. Members, in reverse declaration order.
3. Base subobjects, in reverse inheritance order.

This guarantees that anything constructed *before* you can be relied upon *during* your destruction (it's destroyed *after* you).

### Temporaries and lifetime extension (recap + completion)

A **temporary** (an unnamed object, like `std::string("hi")` or the result of `a + b`) is destroyed at **the end of the full expression** that created it — the semicolon, roughly. The exception (Part 2 §17): binding a temporary to a `const&` or an rvalue reference **extends its lifetime** to that of the reference.

```cpp
std::string make();
const std::string& r = make();   // lifetime of the temporary EXTENDED to r's lifetime — OK
std::string_view sv = make();    // sv views a temporary that dies at the ';' → sv DANGLES (Part 2 §22)
```

The trap (from Part 2): extension only applies to the *direct* binding. Binding to a *subobject* of a temporary, or returning an extended reference, does not save you.

### The Static Initialization Order Fiasco

Here is the most infamous lifetime hazard, and it's a direct consequence of Part 1's translation-unit model. **Static-duration objects within a single TU are initialized in declaration order. But the initialization order of static objects *across different TUs* is unspecified.** If a static in `a.cpp` depends on a static in `b.cpp`, you have a 50/50 chance of using an object that hasn't been constructed yet → UB.

```cpp
// logger.cpp
Logger globalLogger;          // static-duration object in TU #1

// config.cpp
extern Logger globalLogger;
Config globalConfig;          // its constructor uses globalLogger... but is globalLogger
                              // constructed yet? UNSPECIFIED across TUs → maybe UB.
```

The standard fix is the **Construct-On-First-Use idiom** (a.k.a. the Meyers singleton), using a `static` *local* (Part 2 §13 — "magic statics," thread-safe since C++11):

```cpp
Logger& globalLogger() {
    static Logger instance;   // constructed on FIRST call, in a defined order, thread-safely
    return instance;          // any TU calling globalLogger() gets a guaranteed-initialized object
}
```

Because the `static` local is initialized on *first use* rather than at some unspecified pre-`main` time, the dependency is resolved deterministically: whoever calls it first triggers construction, and it's guaranteed done before the reference is used.

> **Why this works and the global doesn't:** the fiasco is about *when* (the unspecified cross-TU pre-`main` ordering). The Meyers idiom changes *when* to "the first time anyone asks," which is always after the dependency is reachable. It also gives lazy initialization for free. Its one caveat: destruction order of these is still reverse-of-first-use, which can bite at program shutdown (the "destruction order fiasco") — relevant for statics that reference each other during teardown.

## Real-world relevance

- **The static-init fiasco** has caused real, maddening "works in debug, crashes in release / works on Linux, crashes on Windows" bugs, because link order (Part 1 §8) can change the unspecified initialization order. The Meyers singleton is the universal fix.
- **Construction/destruction order** matters in any class with interdependent members (a connection pool whose logger member must outlive its workers).
- **Lifetime extension and its limits** are the root of dangling-reference and dangling-`string_view`/`span` bugs in modern code (Part 2).

## Interview relevance

#### Easy

- In what order are base classes, members, and the constructor body executed during construction? And destruction?
- When is a temporary normally destroyed?

#### Medium

- What is the static initialization order fiasco, and why does it arise from the translation-unit model?
- How does the Construct-On-First-Use (Meyers singleton) idiom fix it?

#### Hard

- Explain why the order of initialization of statics across translation units is unspecified, connect it to link order (Part 1 §8), and show how converting a global to a function-local static resolves the dependency. Then describe the *destruction*-order caveat that remains.

##### Output prediction question

```cpp
#include <iostream>
struct Tracer {
    Tracer(const char* m) : msg(m) { std::cout << "ctor " << msg << '\n'; }
    ~Tracer() { std::cout << "dtor " << msg << '\n'; }
    const char* msg;
};
Tracer global("global");                 // static duration
int main() {
    std::cout << "main start\n";
    Tracer local("local");
    {
        Tracer inner("inner");
    }
    std::cout << "main end\n";
}
```

**Expected output:**
```
ctor global
main start
ctor local
ctor inner
dtor inner
main end
dtor local
dtor global
```

**Reasoning.** `global` (static duration) is constructed *before* `main` runs → `ctor global`. Then `main start`. `local` constructs (`ctor local`); `inner` constructs in its block (`ctor inner`) and is destroyed at the block's `}` (`dtor inner`). `main end` prints. At `main`'s end, `local` is destroyed (`dtor local`). Finally, after `main` returns, the static `global` is destroyed (`dtor global`). **Common mistake:** placing `dtor global` before `main end`, or forgetting global constructs before `main`. **Interview tip:** statics construct before `main` and destruct after it, in reverse order; automatics follow scope.

---

# 42. Operator Overloading

## Concept overview

### Why it exists

**Operator overloading** lets user-defined types use built-in operator syntax (`+`, `==`, `<<`, `[]`, etc.), so your types read like the language's own. The goal is *expressiveness without surprise*: a complex-number type should support `a + b`; an iterator should support `++it` and `*it`; a smart pointer should support `*p` and `p->m`. Done well, it makes user types first-class citizens. Done badly (overloading `+` to mean subtraction), it's a readability disaster — hence the cardinal rule: **overload an operator only to mean the obvious analog of its built-in meaning.**

This is where Part 3's overload resolution (§28) and ADL (§31) pay off: operators are just functions with funny names (`operator+`, `operator==`), resolved by the same machinery.

### Member vs non-member (free function)

An operator can be a member (left operand is `*this`) or a free function (both operands explicit). The choice matters:

```cpp
class Vec2 {
    double x_, y_;
public:
    Vec2(double x, double y) : x_(x), y_(y) {}
    // Member: left operand must be a Vec2 (it's *this)
    Vec2& operator+=(const Vec2& o) { x_ += o.x_; y_ += o.y_; return *this; }
    double x() const { return x_; }
    double y() const { return y_; }
};

// Free function: SYMMETRIC — allows conversions on BOTH operands, found via ADL (Part 3 §31)
Vec2 operator+(const Vec2& a, const Vec2& b) {
    return Vec2(a.x() + b.x(), a.y() + b.y());
}
```

> **The symmetry rule:** prefer **non-member** for binary operators that should be symmetric (`+`, `==`, `<`), because a member operator forces the left operand to be exactly your type, blocking implicit conversion of the *left* side. With a free function, `2 * vec` and `vec * 2` can both work (if you allow the conversion); with a member `operator*`, only `vec * 2` would. A common idiom: implement `operator+=` as a member, then `operator+` as a free function in terms of it.

### `operator<<` *must* be a free function

The stream insertion operator's left operand is `std::ostream`, not your type — and you can't add a member to `std::ostream`. So it *must* be a non-member, and it usually needs `friend` access (§43) to read private members:

```cpp
class Vec2 {
    double x_, y_;
    friend std::ostream& operator<<(std::ostream& os, const Vec2& v) {   // friend free function
        return os << '(' << v.x_ << ", " << v.y_ << ')';
    }
public:
    Vec2(double x, double y) : x_(x), y_(y) {}
};
std::cout << Vec2(1, 2);   // works — and ADL (Part 3 §31) finds this operator<<
```

Note it returns `std::ostream&` (the stream, by reference) to enable chaining: `cout << a << b` parses as `(cout << a) << b`, so `cout << a` must yield the stream again.

### The spaceship operator `<=>` (C++20) — comparisons for free

Before C++20, giving a type the six comparison operators (`==`, `!=`, `<`, `<=`, `>`, `>=`) meant writing all six (tedious and error-prone). C++20's **three-way comparison operator `<=>`** ("spaceship") lets the compiler *generate all of them* from one defaulted declaration:

```cpp
#include <compare>
struct Version {
    int major, minor, patch;
    auto operator<=>(const Version&) const = default;   // generates <, <=, >, >=, and ==/!=
};
Version a{1, 2, 0}, b{1, 3, 0};
bool r = a < b;     // works — compiler synthesized operator< from the defaulted <=>
```

`= default` does **memberwise** lexicographic comparison in declaration order — exactly what you want for most value types. This is one of C++20's biggest ergonomic wins; it eliminated a huge category of boilerplate and bugs (forgetting to update one of six operators).

### Operators you should NOT overload

- **`&&`, `||`** — overloading them **loses short-circuit evaluation** (the built-ins guarantee the right operand isn't evaluated if the left decides the result; an overloaded version is a regular function call that evaluates both). This silently breaks correctness.
- **`,` (comma)** — overloading loses the sequencing guarantee; almost never sensible.
- **`&` (address-of)** — confuses everything that takes addresses.

The Core Guidelines say: don't overload these. The risk of surprise outweighs any benefit.

### The common overloadable operators

| Operator | Typical use | Member or free |
|----------|-------------|----------------|
| `+ - * /` (binary arithmetic) | math types | **free** (symmetric); implement via `+=` member |
| `+= -= *= /=` | compound assignment | **member** (mutates `*this`) |
| `== !=` (`<=>` in C++20) | equality/ordering | free / `= default` `<=>` |
| `<<` `>>` (stream) | I/O | **free** (often `friend`) |
| `[]` (subscript) | containers | **member** (often const + non-const pair, Part 3 §27) |
| `()` (call) | function objects / functors | **member** (Part 7) |
| `*` `->` (dereference) | smart pointers / iterators | **member** |
| `++ --` | iterators | **member** (pre/post forms) |
| `=` (assignment) | copy/move (§37–38) | **member** (always) |

## Bad → Better → Best

**Bad** — surprising semantics, member binary operator blocking symmetry, hand-written six comparisons:
```cpp
class Money {
    long cents_;
public:
    Money operator+(int c) { return Money{cents_ + c}; }   // member → 5 + money won't compile
    bool operator<(const Money& o) const { return cents_ < o.cents_; }
    bool operator>(const Money& o) const { return cents_ > o.cents_; }   // ...and four more, by hand
    Money(long c) : cents_(c) {}
};
```

**Better** — free symmetric operators, implement-in-terms-of:
```cpp
class Money {
    long cents_;
public:
    explicit Money(long c) : cents_(c) {}
    Money& operator+=(Money o) { cents_ += o.cents_; return *this; }
    long cents() const { return cents_; }
};
inline Money operator+(Money a, Money b) { a += b; return a; }   // free, symmetric
```

**Best** — C++20 spaceship for comparisons, free arithmetic, no boilerplate:
```cpp
#include <compare>
class Money {
    long cents_;
public:
    explicit Money(long c) : cents_(c) {}
    Money& operator+=(Money o) { cents_ += o.cents_; return *this; }
    auto operator<=>(const Money&) const = default;     // all six comparisons, generated
    bool operator==(const Money&) const = default;      // (== generated alongside)
    long cents() const { return cents_; }
};
inline Money operator+(Money a, Money b) { a += b; return a; }
```

## Real-world relevance

- **Math/geometry libraries** (Eigen, GLM, game-engine vector types) live and die by operator overloading — `a + b * c` for vectors/matrices.
- **Iterators** (Part 9) overload `*`, `->`, `++`, `==` to integrate with range-for and STL algorithms.
- **Smart pointers** (Part 5) overload `*` and `->` to behave like raw pointers.
- **`operator<=>`** has rapidly become standard practice for value types in modern code — a clear "this codebase is C++20" signal.

## Interview relevance

#### Easy

- Why might you overload an operator? What's the cardinal rule?
- Why must `operator<<` for your type be a free function, not a member?

#### Medium

- When should a binary operator be a member vs a free function? Why does symmetry favor free functions?
- What does the C++20 `<=>` operator do, and what does `= default` generate?

#### Hard

- Explain why overloading `&&` or `||` is dangerous. Then design a value type's full comparison and arithmetic interface using the modern idioms (free symmetric arithmetic via compound assignment, `<=>` for comparisons), explaining each choice.

##### Output prediction question

```cpp
#include <iostream>
struct Counter {
    int n;
    Counter& operator++()    { ++n; return *this; }            // pre-increment
    Counter  operator++(int) { Counter tmp = *this; ++n; return tmp; }  // post-increment
};
int main() {
    Counter c{5};
    std::cout << (++c).n << ' ';      // pre
    std::cout << (c++).n << ' ';      // post
    std::cout << c.n << '\n';
}
```

**Expected output:**
```
6 6 7
```

**Reasoning.** `++c` (pre-increment) increments `n` to 6 and returns `*this` (the modified object) → `.n` is 6. `c++` (post-increment) saves a copy of the *current* state (n=6) into `tmp`, increments `c.n` to 7, and returns the *old* copy `tmp` → `(c++).n` is 6. After both, `c.n` is 7. So `6 6 7`. **Common mistake:** expecting `(c++).n` to be 7. **Interview tip:** the `int` parameter is a dummy that distinguishes post from pre; post returns the *old* value by value (hence the temporary copy), which is *why* pre-increment is preferred for non-trivial types (no copy).

---

# 43. Friends

## Concept overview

### What `friend` does

A **`friend`** declaration grants a specific function or class access to the **private and protected** members of the class granting friendship. It's a deliberate, controlled breach of encapsulation — the class itself decides who gets privileged access.

```cpp
class Account {
    double balance_;
    friend class Auditor;                                   // Auditor can see balance_
    friend std::ostream& operator<<(std::ostream&, const Account&);  // this function can too
public:
    explicit Account(double b) : balance_(b) {}
};

std::ostream& operator<<(std::ostream& os, const Account& a) {
    return os << "$" << a.balance_;   // allowed: this function is a friend
}

class Auditor {
public:
    bool isOverdrawn(const Account& a) { return a.balance_ < 0; }   // allowed: Auditor is a friend
};
```

### Why it exists and when it's justified

`friend` exists because some operations are *conceptually part of a type's interface* but *cannot be members*:

1. **Symmetric binary operators and `operator<<`** (§42): `operator<<`'s left operand is a stream, so it must be a free function — but it needs to read your privates. `friend` is the clean grant.
2. **Tightly coupled classes**: an iterator and its container, a builder and its product — sometimes two classes are designed as a unit and legitimately need access to each other's internals.
3. **Operator implementations that need both operands' privates** symmetrically.

### The rules and the caution

- **`friend` is granted, not taken** — only the class itself can declare its friends; you can't declare yourself a friend of someone else.
- **Not transitive** — a friend of my friend is not my friend.
- **Not inherited** — friends of a base class are not automatically friends of a derived class.
- **Not symmetric** — if `A` declares `B` a friend, `B` can access `A`'s privates, but not vice versa.

> **The encapsulation caution:** `friend` is a *coupling* mechanism — it ties the friend tightly to the class's implementation, so changing the private layout may break friends. Use it sparingly and deliberately. A class with many friends has weak encapsulation. The legitimate uses (operator overloading, paired classes) are narrow; reaching for `friend` to "just get access" is usually a design smell suggesting the interface is missing a needed public method.

### The hidden-friend idiom (modern best practice)

Defining a `friend` function *inside* the class body (a "hidden friend") is a modern best practice for operators: it's only findable via ADL (Part 3 §31), which keeps it out of the global overload set (faster compiles, fewer surprising matches):

```cpp
class Vec2 {
    double x_, y_;
public:
    Vec2(double x, double y) : x_(x), y_(y) {}
    // Hidden friend: defined in-class, only found by ADL when an argument is a Vec2
    friend Vec2 operator+(const Vec2& a, const Vec2& b) {
        return Vec2(a.x_ + b.x_, a.y_ + b.y_);   // can access privates; symmetric; ADL-discoverable
    }
    friend std::ostream& operator<<(std::ostream& os, const Vec2& v) {
        return os << '(' << v.x_ << ", " << v.y_ << ')';
    }
};
```

This combines three Part 3/Part 4 ideas: it's a free function (symmetry, §42), it's a friend (private access), and it's ADL-only (Part 3 §31) — the cleanest way to write type-associated operators.

## Bad → Better → Best

**Bad** — making everything public to enable an external function (destroys encapsulation):
```cpp
class Point { public: int x, y; };   // all public just so operator<< can read them
```

**Better** — `friend` the specific function that needs access:
```cpp
class Point {
    int x_, y_;
    friend std::ostream& operator<<(std::ostream&, const Point&);
public:
    Point(int x, int y) : x_(x), y_(y) {}
};
```

**Best** — hidden friend (ADL-only, private access, symmetric):
```cpp
class Point {
    int x_, y_;
public:
    Point(int x, int y) : x_(x), y_(y) {}
    friend std::ostream& operator<<(std::ostream& os, const Point& p) {
        return os << p.x_ << ',' << p.y_;
    }
};
```

## Real-world relevance

- **`operator<<`/`operator>>`** for custom types are almost always `friend` functions — ubiquitous in any class with stream output.
- **Container/iterator pairs** in the STL and custom data structures use `friend` to let the iterator touch the container's internals.
- **The hidden-friend idiom** is increasingly standard in modern libraries (it speeds up compilation by shrinking overload sets) — a sign of a sophisticated codebase.

## Interview relevance

#### Easy

- What does `friend` grant access to? Who can declare a friend?
- Is friendship inherited? Transitive? Symmetric?

#### Medium

- Why does `operator<<` for a custom type typically need to be a `friend`?
- What's the downside of `friend`, and when is it justified?

#### Hard

- Explain the hidden-friend idiom: how it combines free-function symmetry, private access, and ADL-only discovery, and why it's preferred over a non-friend free function plus public accessors or a separately-declared friend.

##### Output prediction question

```cpp
#include <iostream>
class Box {
    int secret_ = 42;
    friend void reveal(const Box&);     // grants reveal() access
public:
    Box() = default;
};
void reveal(const Box& b) { std::cout << b.secret_ << '\n'; }   // OK: friend
// void peek(const Box& b) { std::cout << b.secret_; }          // would NOT compile: not a friend
int main() {
    Box box;
    reveal(box);
}
```

**Expected output:**
```
42
```

**Reasoning.** `reveal` is declared a `friend` of `Box`, so it may access the private member `secret_` → prints `42`. The commented-out `peek` would fail to compile because it's not a friend — it cannot touch `secret_`. **Interview tip:** `friend` is a per-function/per-class grant *by* the class; access is checked at compile time, and only the explicitly-named friend gets in.

---

# 44. Part 4 Cheat Sheet

### Classes & objects

- `struct` vs `class`: **only** default access differs (struct=public, class=private). Convention: `struct` for plain data, `class` for invariants.
- `this` = hidden pointer to the object; pointer-to-const in `const` methods. Return `*this` for chaining.
- `static` members: one per class (static storage); `inline static` (C++17) defines them in the header. Non-virtual methods cost 0 bytes/object.

### Constructors

- **Member init list** beats body assignment (direct-construct vs default-then-assign); **mandatory** for `const`/reference members.
- Members init in **declaration order**, not init-list order (`-Wreorder`). The init-list order is cosmetic.
- `explicit` on single-arg constructors by default (blocks the user-defined conversion from §28). C++20: `explicit(bool)`.
- Delegating ctors (`: OtherCtor(...)`), in-class initializers, `= default`/`= delete`. Declaring *any* ctor removes the implicit default ctor.

### Destructors

- One per class, no params, not overloadable. Runs at scope exit / `delete` / program end (statics). Destruction = **reverse** of construction.
- **Polymorphic base ⇒ `virtual` destructor** (else `delete base*` is UB). Destructors must be `noexcept` (never throw).

### Copy

- Copy ctor `T(const T&)` (new object); copy assign `T& operator=(const T&)` (existing object). `T b = a;` is **construction**, not assignment.
- Default copy is **memberwise (shallow)** → raw owning pointer ⇒ double-free. Provide **deep copy**.
- **Copy-and-swap**: `operator=(T other) { swap(*this, other); return *this; }` — self-assignment-safe, strong exception guarantee, frees old resource.

### Move (preview of Part 8)

- Move ctor `T(T&&) noexcept` / move assign — steal the resource (O(1)), leave source **valid-but-unspecified**.
- `std::move` is just a **cast** to rvalue; it moves nothing itself.
- Mark moves **`noexcept`** or `std::vector` copies instead of moving on growth.
- **Declaring a destructor suppresses implicit moves** → silent copies. Declaring a move **deletes** the copies.

### Rule of 0/3/5

- **Three** (C++98): need one of {dtor, copy ctor, copy assign} ⇒ need all three.
- **Five** (C++11): add move ctor + move assign (because dtor/copy suppress implicit moves).
- **Zero** (best): declare none — use RAII members (`vector`, `string`, `unique_ptr`) so generated specials are correct. Aim for this in ~95% of classes.

### RAII (the crown jewel)

- Acquire in ctor, release in dtor ⇒ automatic, deterministic cleanup on **every** path incl. exceptions (via **stack unwinding**, reverse-order destruction).
- That's why C++ needs no `finally`; and why RAII beats GC for non-memory resources (files, locks, sockets).
- Stdlib RAII: `vector`, `string`, `unique_ptr`, `shared_ptr`, `lock_guard`, `scoped_lock`, `fstream`, `jthread`.

### Object lifetime

- Construct: bases → members (decl order) → body. Destruct: body → members (reverse) → bases (reverse).
- Temporaries die at end of full expression unless bound to `const&`/`&&` (lifetime extension — direct binding only).
- **Static init order fiasco**: cross-TU static init order is *unspecified*. Fix with **Construct-On-First-Use** (function-local static, thread-safe since C++11): `T& get(){ static T x; return x; }`.

### Operator overloading

- Only for the obvious meaning. **Free function** for symmetric binary ops; implement `+` via `+=` member. `operator<<` **must** be free (often `friend`); return the stream for chaining.
- C++20 `auto operator<=>(const T&) const = default;` generates all six comparisons (memberwise, declaration order).
- **Never** overload `&&`, `||`, `,` (lose short-circuit/sequencing).

### Friends

- Grants access to private/protected members. Granted by the class; **not** inherited, transitive, or symmetric. Use sparingly.
- **Hidden friend** (define `friend` operator in-class): free + private access + ADL-only — the modern idiom for type-associated operators.

### Frequently forgotten facts

- `T b = a;` calls the **copy constructor**, not assignment.
- Members initialize in **declaration** order; the init-list order is a lie.
- A user-declared destructor (even `= default`) **disables implicit moves**.
- `std::move` is a cast; moved-from objects are valid-but-unspecified.
- Polymorphic base without a `virtual` destructor ⇒ UB on `delete base*`.
- Statics construct **before** `main`, destruct **after**, reverse order; cross-TU order is unspecified.

---

# 45. Sources & Further Reading

### Primary / authoritative

- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **C.ctor** (constructors, `explicit` C.46, init order C.47, init lists C.49), **C.dtor** (virtual destructors C.35, no-throw C.36–37), **C.copy / C.eqdef** (copy/move, Rule of Five C.21, copy-and-swap), **R.1–R.5** (RAII), **C.20** (Rule of Zero), **C.defop / C.over** (operators), **C.fr** (friends).
- **Bjarne Stroustrup**, *The C++ Programming Language*, 4th ed. — classes, special members, RAII (he coined the term), operator overloading.
- **cppreference.com**: `.../language/rule_of_three`, `.../language/raii`, `.../language/lifetime`, `.../language/operators`, `.../language/copy_constructor`, `.../language/move_constructor`, `.../language/default_constructor`, `.../language/destructor`, `.../language/friend`, `.../language/initializer_list`.

### Deep dives & talks

- **Scott Meyers**, *Effective C++* (Items on the special members, virtual destructors, copy operations) and *Effective Modern C++* (Items 17 on special-member generation, 11 on `= delete`, 5–6 on `auto`).
- **Howard Hinnant** — the canonical special-member generation matrix ("the spreadsheet"); search "Howard Hinnant special member functions" for the authoritative table this chapter's §39 follows.
- **Herb Sutter**, *Exceptional C++* (the copy-and-swap idiom, exception safety, RAII) and *GotW* entries on the same.
- **CppCon — "Back to Basics" track**: search *"RAII and the Rule of Zero" (Arthur O'Dwyer), "Special Member Functions," "The Rule of Zero," "Move Semantics," "Operator Overloading."*
- **Arthur O'Dwyer's blog** — excellent posts on the special members, hidden friends, and copy elision.
- **Compiler Explorer** (`https://godbolt.org/`): watch a move compile to a few pointer swaps vs a copy's allocation+loop; observe `<=>` generating all six comparisons; see how a user-declared destructor changes whether the move or copy ctor is selected on return.

### Standards background (from Part 1)

- In-class member initializers, delegating ctors, `= default`/`= delete`, move semantics, `noexcept`, the Rule of Five: **C++11**. `explicit(bool)`, `<=>` (spaceship) and defaulted comparisons, `std::jthread`: **C++20**. `inline static` data members, guaranteed copy elision (Part 8): **C++17**.

---

> **End of Part 4.** Next — **Part 5: Memory & Ownership** — the tools that make the Rule of Zero (§39) and RAII (§40) practical for *heap* resources: `std::unique_ptr` and `std::shared_ptr` (and the control block that makes `shared_ptr` work), `std::weak_ptr` for breaking cycles, `make_unique`/`make_shared` and *why* they beat raw `new`, custom deleters, and a first look at custom allocators and memory pools. After that, Part 6 opens inheritance and polymorphism — where the `virtual` destructor rule from §36 gets its full vtable explanation. Say the word for Part 5.
