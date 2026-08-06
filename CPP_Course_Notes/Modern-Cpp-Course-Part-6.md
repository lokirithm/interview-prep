# Modern C++ — Complete Course Notes

# Part 6 — Inheritance & Polymorphism

> Continues from **Part 5 — Memory & Ownership**. Part 4 §36 made you memorize a rule on faith — *a polymorphic base class needs a `virtual` destructor, or `delete base*` is undefined behavior* — and promised the explanation later. This is later. We open up the **vtable / vptr** machinery so dynamic dispatch stops being magic and becomes a couple of pointer loads you can draw. Along the way: the three kinds of inheritance and what each *means*, `override`/`final` and the bugs they catch, abstract classes and interfaces, **object slicing** (and why Part 5's `unique_ptr<Base>` is the cure), the **diamond problem** and virtual inheritance, and the design question every senior engineer eventually internalizes — *when should you even use inheritance?*

---

## How to read this part

Inheritance does two largely independent jobs, and conflating them is the source of most confusion:

1. **Subtyping / interface (the "is-a" relationship)** — a `Circle` *is-a* `Shape`, so anywhere a `Shape` is expected, a `Circle` works. This is what enables **runtime polymorphism**: treating different concrete types uniformly through a common base.
2. **Implementation reuse** — a derived class inherits the base's data and code.

C++ supports both, but modern practice strongly separates them: use **public inheritance + virtual functions** for *interfaces and polymorphism*, and use **composition** (a member object, Part 4) for *implementation reuse*. The whole part builds toward understanding *why* — culminating in §64.

The technical spine is **dynamic dispatch**: how a call through a base pointer/reference picks the *derived* override at runtime. Everything — virtual functions, vtables, slicing, the virtual destructor rule, even the diamond problem — is a consequence of how that one mechanism works. So we explain the mechanism (§59–60) in full before discussing its consequences.

> **Prerequisites we lean on heavily:** Part 4 §36 (destructors, the virtual-destructor rule we now explain), §41 (construction/destruction order — bases before members before body), §37 (copy — slicing is a copy bug); Part 5 §47 (`unique_ptr<Base>` — the slicing-safe way to hold polymorphic objects); Part 2 §15 (object layout — the vptr lives here), §18 (pointers). Forward link to Part 7 (templates — *compile-time* polymorphism, the alternative to this part's *runtime* polymorphism).

## Table of contents (Part 6)

57. [Inheritance](#57-inheritance)
58. [Polymorphism](#58-polymorphism)
59. [Virtual Functions](#59-virtual-functions)
60. [VTables and the VPtr](#60-vtables-and-the-vptr)
61. [Abstract Classes & Interfaces](#61-abstract-classes--interfaces)
62. [Object Slicing](#62-object-slicing)
63. [Multiple Inheritance & the Diamond Problem](#63-multiple-inheritance--the-diamond-problem)
64. [Composition vs Inheritance](#64-composition-vs-inheritance)
65. [Part 6 Cheat Sheet](#65-part-6-cheat-sheet)
66. [Sources & Further Reading](#66-sources--further-reading)

---

# 57. Inheritance

## Concept overview

### What inheritance is

**Inheritance** lets a class (the **derived** class) be defined in terms of another (the **base** class), acquiring its members. The derived class **extends** or **specializes** the base.

```cpp
class Animal {
protected:
    std::string name_;
public:
    explicit Animal(std::string n) : name_(std::move(n)) {}
    void eat() const { std::cout << name_ << " eats\n"; }   // inherited by all derived classes
};

class Dog : public Animal {       // Dog IS-A Animal
public:
    explicit Dog(std::string n) : Animal(std::move(n)) {}   // must initialize the base subobject
    void bark() const { std::cout << name_ << " barks\n"; } // name_ is accessible (protected)
};

Dog d("Rex");
d.eat();    // inherited from Animal
d.bark();   // Dog's own
```

### The base class subobject

A derived object **physically contains** a base class subobject. A `Dog` *is* an `Animal` with extra stuff appended:

```
 Dog object in memory:
 ┌─────────────────────────┐
 │  Animal subobject        │  ← name_ lives here
 │   (name_)                │
 ├─────────────────────────┤
 │  Dog's own members       │  ← (none extra here, but would go here)
 └─────────────────────────┘
```

This layout is *why* a `Dog*` can be used as an `Animal*` (the `Animal` part is right there at the start) — the basis of **upcasting** (below).

### Construction and destruction order (recap + completion from Part 4 §41)

A derived object is built **base-first**: the base subobject is fully constructed before the derived constructor body runs. Destruction is the exact reverse — derived first, base last.

```
 Construction:  Base ctor → (members in decl order) → Derived ctor body
 Destruction:   Derived dtor body → (members reverse) → Base dtor
```

This guarantees the base is a complete, valid object while the derived constructor runs, and that the derived part is torn down before the base it depends on. The derived constructor **must** initialize the base (explicitly in its initializer list, or implicitly if the base has a default constructor).

### The three kinds of inheritance — and what each *means*

The access specifier before the base (`public`, `protected`, `private`) controls how the base's members appear in the derived class *and* what relationship it expresses:

```cpp
class D1 : public    Base { };   // "IS-A"  — the interface stays public
class D2 : protected Base { };   // rare — derived and its children see base's public/protected
class D3 : private   Base { };   // "IMPLEMENTED-IN-TERMS-OF" — base is a hidden implementation detail
```

| Inheritance | base `public` member becomes | base `protected` becomes | Models | Frequency |
|-------------|------------------------------|--------------------------|--------|-----------|
| **`public`** | public | protected | **is-a** (subtyping) | ~99% of real use |
| **`protected`** | protected | protected | "is-a, but only for further derivation" | very rare |
| **`private`** | private | private | **implemented-in-terms-of** (composition alternative) | rare |

> **Public inheritance is the only one most code should use.** It is the one that expresses subtyping — "a `Dog` can be used wherever an `Animal` is expected," the **Liskov Substitution Principle** (Part 12). `private` inheritance expresses "I'm built using `Base` but I'm not a `Base`" — which **composition (a member) usually expresses better and more flexibly** (§64). If you find yourself reaching for `private`/`protected` inheritance, ask whether a member object would be cleaner. In all three, the base's *private* members remain inaccessible to the derived class directly (only the base's own code can touch them).

### Upcasting — derived to base

Because the base subobject sits inside the derived object, a derived pointer/reference **implicitly converts** to a base pointer/reference (an "upcast") — no cast needed, always safe:

```cpp
Dog d("Rex");
Animal* ap = &d;    // upcast: Dog* → Animal* (implicit, safe — the Animal part is right there)
Animal& ar = d;     // upcast to reference
ap->eat();          // calls Animal::eat on the Animal subobject
```

Upcasting is the foundation of polymorphism (§58): you collect different derived types as base pointers and treat them uniformly. The *reverse* — downcasting a base pointer back to derived — is *not* automatically safe (the base might not actually be a `Dog`) and requires `dynamic_cast` (§59).

### `protected` — the inheritance-specific access level

We met `public`/`private` in Part 4. **`protected`** is the third: accessible to the class itself *and its derived classes*, but not to outside code. It exists specifically for inheritance — it's how a base shares implementation detail with its descendants without exposing it publicly. (Use sparingly; `protected` *data* couples derived classes to the base's representation. `protected` member *functions* — a controlled extension hook — are more defensible.)

## Bad → Better → Best

**Bad** — inheriting for code reuse where there's no is-a relationship:
```cpp
class Stack : public std::vector<int> { };   // a Stack is NOT a vector; exposes push_back, [], etc.
```

**Better** — composition: hold a vector, expose only the stack interface (§64):
```cpp
class Stack {
    std::vector<int> data_;
public:
    void push(int x) { data_.push_back(x); }
    void pop() { data_.pop_back(); }
    int top() const { return data_.back(); }
    bool empty() const { return data_.empty(); }
};
```

**Best** — public inheritance only for genuine is-a + polymorphism; composition for reuse:
```cpp
class Shape { public: virtual double area() const = 0; virtual ~Shape() = default; };
class Circle : public Shape {                 // a Circle genuinely IS-A Shape → public inheritance
    double r_;
public:
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.14159265 * r_ * r_; }
};
```

## Real-world relevance

- **Public inheritance + virtual functions** models plugin architectures, GUI widget hierarchies, AST node types in compilers, and game-object hierarchies — anywhere you treat varied concrete types through a uniform interface.
- **The "inheriting from `std::vector`" anti-pattern** is a classic real-world mistake (no virtual destructor, leaks the full container interface); reviewers flag it immediately.
- **`protected` data coupling** is a known maintenance hazard — frameworks that exposed `protected` members found they couldn't change their internals without breaking every subclass.

## Interview relevance

#### Easy

- What's the difference between public, protected, and private inheritance?
- In what order are base and derived constructed and destroyed?

#### Medium

- Why is upcasting (derived→base pointer) implicit and safe, but downcasting is not?
- When would you use `private` inheritance, and why is composition usually better?

#### Hard

- Explain the base-class-subobject layout and how it makes upcasting a no-op (or near-no-op). Then explain why `class Stack : public std::vector<int>` is a design error, citing both the is-a violation and the missing virtual destructor.

##### Output prediction question

```cpp
#include <iostream>
struct Base {
    Base()  { std::cout << "Base() "; }
    ~Base() { std::cout << "~Base() "; }
};
struct Member {
    Member()  { std::cout << "Member() "; }
    ~Member() { std::cout << "~Member() "; }
};
struct Derived : Base {
    Member m;
    Derived()  { std::cout << "Derived() "; }
    ~Derived() { std::cout << "~Derived() "; }
};
int main() { Derived d; std::cout << "| "; }
```

**Expected output:**
```
Base() Member() Derived() | ~Derived() ~Member() ~Base() 
```

**Reasoning.** Construction is base-first, then members (declaration order), then the derived body: `Base()` → `Member()` → `Derived()`. Destruction is the exact reverse: derived body → members → base: `~Derived()` → `~Member()` → `~Base()`. **Common mistake:** putting the member construction before the base, or getting destruction order wrong. **Interview tip:** "base → members → body" on the way up; reverse on the way down.

---

# 58. Polymorphism

## Concept overview

### What polymorphism means

**Polymorphism** ("many forms") is the ability to use one interface for different underlying types. C++ has *two* distinct kinds, and distinguishing them is a core conceptual skill:

| | **Static (compile-time) polymorphism** | **Dynamic (runtime) polymorphism** |
|---|----------------------------------------|------------------------------------|
| Mechanism | function overloading (Part 3), **templates** (Part 7) | **virtual functions** (§59) |
| Resolved | at compile time | at run time |
| Cost | none (zero-overhead) | one indirection per call (vtable) |
| Flexibility | types must be known when compiled | new types can be added/loaded later |
| Example | `std::sort` works on any container type | `Shape*` calling the right `area()` |

This part is about **dynamic polymorphism** — choosing behavior based on the object's *actual runtime type*, accessed through a base pointer or reference. (Part 7 covers static/template polymorphism.)

### The problem dynamic polymorphism solves

You have a collection of different shapes — circles, squares, triangles — and you want to compute each one's area without a giant `if/switch` on a type tag. Dynamic polymorphism lets you store them all as `Shape*` and call `area()` uniformly; each object "knows" its own type and runs the right version:

```cpp
std::vector<std::unique_ptr<Shape>> shapes;   // Part 5: owning polymorphic objects safely
shapes.push_back(std::make_unique<Circle>(2.0));
shapes.push_back(std::make_unique<Square>(3.0));

double total = 0;
for (const auto& s : shapes)
    total += s->area();    // calls Circle::area, then Square::area — the RIGHT one each time
                           // NO if/switch on type. Adding a Triangle later needs NO change here.
```

> **Why this beats a type-tag switch:** the polymorphic version is **open for extension, closed for modification** (the Open/Closed Principle, Part 12). Adding a new shape type means writing a new class — the loop above is untouched. A `switch (shape.type)` version would need a new `case` in every such switch scattered through the codebase. This is the central practical payoff of runtime polymorphism, and the reason it underpins plugin systems and extensible frameworks.

### Static vs dynamic — the binding distinction

- **Static binding (early binding)**: the function to call is decided at *compile time* from the *static type* of the expression. Non-virtual calls, overload resolution, and template instantiation are static.
- **Dynamic binding (late binding)**: the function is decided at *run time* from the *dynamic type* of the object. Only **virtual** function calls through a pointer/reference are dynamic.

This is exactly the distinction behind the default-argument trap from Part 3 §29 (default arg = static, virtual body = dynamic) and is the heart of the next two chapters.

## Real-world relevance

- **The "uniform interface, many implementations"** pattern is everywhere: rendering backends (`Renderer` → OpenGL/Vulkan/Metal), serializers, database drivers, AST visitors, event handlers.
- **Plugin/extension systems** rely on dynamic polymorphism so new types can be loaded at runtime (often via `extern "C"` factory functions, Part 1 §9) without recompiling the host.
- **Static polymorphism (templates)** is preferred where types are known at compile time and zero overhead matters (the STL, math libraries) — the two kinds are complementary tools, not rivals.

## Interview relevance

#### Easy

- What are the two kinds of polymorphism in C++?
- What's the difference between static (early) and dynamic (late) binding?

#### Medium

- Why is a `vector<unique_ptr<Shape>>` with virtual `area()` better than a `switch` on a type tag? (Open/Closed Principle.)
- When would you prefer static (template) polymorphism over dynamic (virtual) polymorphism?

#### Hard

- Compare static and dynamic polymorphism across mechanism, cost, flexibility, and when each is appropriate. Give a concrete scenario where the runtime cost of virtual dispatch is justified and one where it isn't.

---

# 59. Virtual Functions

## Concept overview

### What `virtual` does

A **`virtual` function** enables dynamic dispatch: when called through a base pointer or reference, the *derived* class's override runs, chosen by the object's **runtime type**. Without `virtual`, the call is statically bound to the base's version.

```cpp
struct Shape {
    virtual double area() const { return 0; }   // virtual: dispatched on runtime type
    double perimeter() const { return 0; }       // NON-virtual: dispatched on static type
    virtual ~Shape() = default;                   // virtual destructor (Part 4 §36!)
};
struct Circle : Shape {
    double r_;
    explicit Circle(double r) : r_(r) {}
    double area() const override { return 3.14159 * r_ * r_; }   // overrides Shape::area
};

Shape* s = new Circle(2.0);
std::cout << s->area();       // 12.566 — VIRTUAL → calls Circle::area (runtime type)
std::cout << s->perimeter();  // 0      — NON-virtual → calls Shape::perimeter (static type)
delete s;                     // virtual destructor → ~Circle then ~Shape (correct)
```

### `override` — the keyword that catches a whole bug class

Before C++11, overriding was *implicit* and *silent* — if your "override" had a subtly different signature (a missing `const`, a wrong parameter type), it silently became a *new, unrelated function* that **hid** the base's version instead of overriding it, and virtual dispatch quietly broke. `override` (C++11) makes the compiler *verify* you're actually overriding:

```cpp
struct Base { virtual void f(int) const; };
struct Derived : Base {
    void f(int);              // OOPS: missing 'const' → this does NOT override; it HIDES.
                              // Pre-C++11: compiles silently, dispatch broken. Nightmare to debug.
    void g(int) override;     // ERROR: g doesn't override anything in Base → compiler catches it
    void f(int) const override;  // CORRECT: verified to override
};
```

> **Always write `override` on every intended override.** It costs nothing and converts a silent runtime bug (the wrong function dispatched) into a loud compile error. This is one of the highest-value, lowest-effort modern-C++ habits.

### `final` — stopping further overriding (and enabling optimization)

`final` (C++11) prevents a virtual function from being overridden further, or a class from being derived from at all:

```cpp
struct Base { virtual void f(); };
struct Derived : Base { void f() final; };       // no further class may override f
struct Sealed final : Derived { };                // no class may derive from Sealed
// struct More : Sealed { };                      // ERROR: Sealed is final
```

Beyond expressing design intent, `final` enables **devirtualization**: if the compiler knows a call's target type is `final` (so no further override is possible), it can resolve the virtual call *statically* and even inline it — recovering the zero-overhead it would otherwise lose. A real performance tool in hot paths.

### Pure virtual functions and the `= 0` syntax

A **pure virtual function** (`= 0`) declares an interface with *no* base implementation, forcing derived classes to provide one and making the class **abstract** (§61):

```cpp
struct Drawable {
    virtual void draw() const = 0;   // pure virtual — no body; subclasses MUST implement
    virtual ~Drawable() = default;
};
// Drawable d;                       // ERROR: cannot instantiate an abstract class
```

### The virtual-call-in-constructor/destructor trap

A genuinely surprising rule that follows from construction order (§57): **during a base class's constructor or destructor, virtual calls dispatch to the *base's* version, NOT the derived override.** The reason is sound — during `Base`'s constructor, the `Derived` part doesn't exist yet (it's constructed *after* the base, §57), so calling a `Derived` override would touch uninitialized members.

```cpp
struct Base {
    Base() { init(); }                          // calls init() during construction
    virtual void init() { std::cout << "Base::init\n"; }
};
struct Derived : Base {
    void init() override { std::cout << "Derived::init\n"; }
};
Derived d;   // prints "Base::init" — NOT "Derived::init"!
```

Walk through it: `Derived d;` first runs `Base()`, which calls `init()`. At that moment the object's *dynamic type is `Base`* (the `Derived` part isn't built yet), so `Base::init` runs. Only after `Base()` finishes does the object "become" a `Derived`. **The rule: never call virtual functions from constructors or destructors expecting derived behavior** — you'll get the base version, silently. If you need post-construction polymorphic initialization, use a separate `init()` call after construction (a "two-phase init"), or a factory.

### Covariant return types

An override may return a *more derived* type than the base declares — a **covariant return type** — useful for `clone()`-style virtual constructors:

```cpp
struct Shape  { virtual Shape*  clone() const = 0; };
struct Circle : Shape { Circle* clone() const override { return new Circle(*this); } };
//                      ^^^^^^ returns Circle* (more derived than Shape*) — legal covariance
```

### `dynamic_cast` and RTTI

When you have a `Base*` and need to know "is this actually a `Derived`?", **`dynamic_cast`** performs a *runtime-checked* downcast, using **RTTI** (Run-Time Type Information) stored in the vtable. It requires the type to be polymorphic (have at least one virtual function).

```cpp
Shape* s = getShape();
if (Circle* c = dynamic_cast<Circle*>(s)) {   // pointer form: returns nullptr if NOT a Circle
    c->circleSpecificMethod();
}
try {
    Circle& cr = dynamic_cast<Circle&>(*s);    // reference form: throws std::bad_cast on failure
} catch (const std::bad_cast&) { /* not a Circle */ }
```

> **`dynamic_cast` has a runtime cost** (it walks RTTI to verify the type) and its frequent use is often a *design smell* — if you're constantly asking "what type is this *really*?", you may be missing a virtual function that should encapsulate the type-specific behavior. Legitimate uses exist (e.g., recovering a concrete type at a system boundary, the Visitor pattern's alternatives), but prefer virtual dispatch where possible. `typeid` (also RTTI) gives the exact dynamic type for comparison/logging.

## Bad → Better → Best

**Bad** — silent override mismatch, non-virtual destructor on a polymorphic base:
```cpp
struct Base {
    virtual void process(int);
    ~Base();                       // NON-virtual → delete base* of derived = UB (Part 4 §36)
};
struct Derived : Base {
    void process(long);            // signature mismatch → HIDES, doesn't override; no warning
};
```

**Better** — `override` everywhere, virtual destructor:
```cpp
struct Base {
    virtual void process(int);
    virtual ~Base() = default;     // correct polymorphic deletion
};
struct Derived : Base {
    void process(int) override;    // verified override (the long mismatch would now be an error)
};
```

**Best** — `final` where extension should stop, devirtualization where it pays:
```cpp
struct Base { virtual void process(int) = 0; virtual ~Base() = default; };
struct Leaf final : Base {                       // final: closed for further derivation
    void process(int) final;                     // and this override is final → devirtualizable
};
```

## Real-world relevance

- **`override`/`final`** are mandatory in modern style guides — `override` catches real dispatch bugs; `final` documents sealed hierarchies and enables devirtualization in performance-critical paths (game engines mark leaf classes `final`).
- **The constructor virtual-call trap** has caused real bugs where "polymorphic initialization" silently ran the base version; it's a staple of code-review checklists and interview questions.
- **`dynamic_cast`** appears at framework boundaries and in some plugin systems, but heavy use signals a missing abstraction; RTTI is sometimes *disabled* (`-fno-rtti`) in embedded/game code to save space, which forbids `dynamic_cast`.

## Interview relevance

#### Easy

- What does `virtual` do? What's the difference between a virtual and non-virtual call through a base pointer?
- What does `override` do, and why use it?

#### Medium

- Why does calling a virtual function from a constructor run the *base* version, not the derived override?
- What does `final` enable beyond expressing intent? (Devirtualization.)

#### Hard

- Explain the constructor/destructor virtual-call rule in terms of construction order and object lifetime: what the object's dynamic type *is* during base construction, and why dispatching to a derived override would be unsafe. Then explain `dynamic_cast`'s mechanism, cost, and why heavy use is a design smell.

##### Output prediction question

```cpp
#include <iostream>
struct Animal {
    virtual void sound() const { std::cout << "..."; }
    void describe() const { std::cout << "Animal "; sound(); std::cout << '\n'; }
};
struct Dog : Animal {
    void sound() const override { std::cout << "Woof"; }
};
int main() {
    Dog d;
    Animal& a = d;
    a.describe();       // describe() is non-virtual, but it calls the virtual sound()
}
```

**Expected output:**
```
Animal Woof
```

**Reasoning.** `a.describe()` calls `Animal::describe` (non-virtual, statically bound to `Animal`). But *inside* `describe`, the call `sound()` is a virtual call on `*this`, whose dynamic type is `Dog` → it dispatches to `Dog::sound` → `Woof`. So a non-virtual function can still produce polymorphic behavior by calling a virtual function. **This is the Non-Virtual Interface (NVI) idiom** (§61). **Common mistake:** expecting `Animal ...` (the base `sound`) because `describe` is non-virtual. **Interview tip:** virtual dispatch depends on the dynamic type of the *object the virtual call is made on*, regardless of who calls it.

---

# 60. VTables and the VPtr

## Concept overview

### How dynamic dispatch actually works

Now the payoff — the machinery behind every virtual call, which you should be able to *draw*. When a class has any virtual function, the compiler builds:

1. **A vtable (virtual table) per class** — a static array of function pointers, one slot per virtual function, pointing to that class's version of each. There's *one* vtable per class, shared by all its objects, living in read-only data (Part 2 §15).
2. **A vptr (virtual pointer) per object** — a hidden pointer, stored *inside each polymorphic object* (typically at the very start), pointing to its class's vtable.

A virtual call `s->area()` becomes: *load the vptr from the object → index into the vtable to slot for `area` → call that function pointer.* The object carries (via its vptr) the knowledge of which class's functions to use — that's how the "right" override is found at runtime.

```
 Two objects, one Circle one Square, both held as Shape*:

   Circle object              Square object
 ┌──────────────┐           ┌──────────────┐
 │ vptr ────────┼──┐        │ vptr ────────┼──┐
 │ r_ = 2.0     │  │        │ side_ = 3.0  │  │
 └──────────────┘  │        └──────────────┘  │
                   │                           │
                   ▼                           ▼
   Circle's vtable                Square's vtable
 ┌────────────────────────┐    ┌────────────────────────┐
 │ [0] &Circle::area       │    │ [0] &Square::area       │
 │ [1] &Circle::~Circle    │    │ [1] &Square::~Square    │
 └────────────────────────┘    └────────────────────────┘

 s->area()  ≡   (*(s->vptr)[0])(s)   // load vptr, index slot 0, call with 's' as 'this'
```

### The cost of virtual dispatch

This is the zero-overhead principle's exception (Part 1 §1), and you must be able to quantify it:

- **Space**: one vptr per object (typically 8 bytes on 64-bit). The *first* virtual function added to a class grows `sizeof` by a pointer; subsequent ones are free (just more vtable slots).
- **Time**: a virtual call is two extra memory loads (vptr, then the slot) plus an *indirect* call. The indirect call is the real cost — it **usually defeats inlining** (the compiler often can't know the target at compile time), which can matter more than the loads themselves in hot loops.

```cpp
struct NoVirtual { int x; };               // sizeof == 4
struct HasVirtual { int x; virtual ~HasVirtual(); };  // sizeof == 16 (vptr 8 + int 4 + 4 padding)
```

> **When the cost matters and when it doesn't:** for most code, a virtual call's overhead is negligible — a few nanoseconds, dwarfed by the work inside the function. It matters in *tight inner loops* called millions of times, where the lost inlining and indirect-call mispredictions add up. That's where you'd reach for `final` (devirtualization, §59), templates (static polymorphism, Part 7), or a data-oriented redesign. The engineering judgment is: *use virtual functions freely; optimize them away only with measurement.*

### How construction sets the vptr (and the constructor trap, explained)

The vptr is set *during construction*, and this explains the §59 constructor trap mechanically: when `Base`'s constructor runs, the compiler sets the vptr to **`Base`'s vtable**. Only when `Derived`'s constructor runs is the vptr updated to **`Derived`'s vtable**. So a virtual call during `Base`'s constructor uses `Base`'s vtable → `Base`'s version. During destruction it's reversed: the vptr is reset to `Base`'s vtable before `~Base` runs. *That's* why virtual calls in ctors/dtors dispatch to the current class, not the most-derived one — the vptr literally points at the current class's vtable at that moment.

### Why the virtual destructor rule works (Part 4 §36, finally explained)

Now we can fully explain the rule you took on faith. `delete basePtr` does two things (Part 5 §46): destruct, then deallocate. *Which* destructor runs depends on whether the destructor is virtual:

- **Non-virtual destructor**: `delete basePtr` statically binds to `~Base` — it runs *only* `~Base`, never `~Derived`. The derived part's resources leak, and freeing through the wrong type is UB.
- **Virtual destructor**: `~Base` gets a vtable slot. `delete basePtr` looks up the *actual* object's vtable, finds `~Derived`, runs it (which then chains to `~Base`). Correct.

So the destructor must be virtual *precisely so that the vtable lookup finds the derived destructor* when deleting through a base pointer. The rule isn't arbitrary — it's the same dispatch mechanism applied to destruction.

## Real-world relevance

- **The vptr cost** drives data-oriented design in game engines (Entity-Component-System architectures avoid per-entity vtables for cache and dispatch efficiency).
- **Devirtualization** via `final` and link-time optimization is a real compiler feature engineers exploit in hot paths.
- **vtable layout / ABI** (Part 1 §9) is part of the platform ABI — it's why you can't change a class's virtual functions in a shared library without breaking binary compatibility (the "fragile base class" / ABI problem).
- **RTTI** (for `dynamic_cast`/`typeid`, §59) is stored alongside the vtable — disabling RTTI (`-fno-rtti`) shrinks vtables in size-constrained builds.

## Interview relevance

This is premier interview material — being able to *draw* the vtable/vptr separates deep from surface understanding.

#### Easy

- What is a vtable? What is a vptr? Where does each live (per-class vs per-object)?
- How much does adding the first virtual function increase `sizeof`?

#### Medium

- Walk through what `s->area()` does at the machine level when `area` is virtual.
- Why is a virtual call usually not inlinable, and when does that cost matter?

#### Hard

- Draw the vtable/vptr layout for a base and two derived classes. Then use it to fully explain (a) why the virtual destructor rule prevents leaks/UB on `delete base*`, and (b) why a virtual call in a base constructor dispatches to the base version (in terms of when the vptr is set).

##### Output prediction question

```cpp
#include <iostream>
struct A { int x = 1;            void f() { std::cout << "A::f "; } };
struct B { int y = 2; virtual void g() { std::cout << "B::g "; } };
int main() {
    std::cout << sizeof(A) << ' ' << sizeof(B) << '\n';
}
```

**Expected output (typical 64-bit):**
```
4 16
```

**Reasoning.** `A` has no virtual functions, so no vptr: it's just an `int` → `sizeof(A) == 4`. `B` has a virtual function, so it carries a hidden vptr (8 bytes) plus the `int y` (4 bytes) plus 4 bytes padding to align the struct to the vptr's 8-byte alignment → `sizeof(B) == 16`. **Common mistake:** answering `sizeof(B) == 4` (forgetting the vptr) or `12` (forgetting padding). **Interview tip:** the *first* virtual function adds a vptr (one pointer); the vptr typically sits at the start and forces 8-byte alignment, often adding padding.

---

# 61. Abstract Classes & Interfaces

## Concept overview

### Abstract classes — interfaces you can't instantiate

A class with at least one **pure virtual function** (`= 0`) is **abstract**: it cannot be instantiated directly, only inherited from. It defines an *interface* — a contract that derived classes must fulfill.

```cpp
class Shape {                                  // abstract base class (interface)
public:
    virtual double area() const = 0;           // pure virtual: no body, must be overridden
    virtual double perimeter() const = 0;
    virtual ~Shape() = default;                // virtual destructor (always, for polymorphic bases)
};
// Shape s;                                    // ERROR: cannot instantiate abstract class

class Rectangle : public Shape {
    double w_, h_;
public:
    Rectangle(double w, double h) : w_(w), h_(h) {}
    double area() const override { return w_ * h_; }              // must implement BOTH
    double perimeter() const override { return 2 * (w_ + h_); }   // pure virtuals to be concrete
};
Rectangle r(3, 4);                             // OK — Rectangle is concrete (all pure virtuals done)
```

If a derived class fails to override *every* pure virtual, it too is abstract (and can't be instantiated). This is how C++ enforces "you must implement the interface."

### The interface idiom (pure abstract class)

C++ has no separate `interface` keyword (unlike Java/C#). The idiom is a class with *only* pure virtual functions and a virtual destructor — a pure interface:

```cpp
class Serializer {
public:
    virtual std::string serialize() const = 0;
    virtual void deserialize(const std::string&) = 0;
    virtual ~Serializer() = default;
    // no data members, no implementations → a pure interface
};
```

Anything implementing this interface (a `JsonSerializer`, `XmlSerializer`) can be used interchangeably through `Serializer*` — the foundation of dependency inversion (Part 12).

### Pure virtual functions *can* have a body

A subtle, interview-worthy fact: a pure virtual function may *also* provide a definition, which derived classes can explicitly call as shared default logic:

```cpp
class Shape {
public:
    virtual void describe() const = 0;   // pure virtual...
};
void Shape::describe() const {           // ...but with a body (defined out-of-class)
    std::cout << "A shape with area " << area() << '\n';   // shared default implementation
}
class Circle : public Shape {
public:
    void describe() const override {
        Shape::describe();               // call the "pure" base implementation explicitly
        std::cout << "(it's a circle)\n";
    }
};
```

This lets you say "every derived class *must* override this, but here's a default they can delegate to." A common case is a pure virtual destructor (which *must* have a body, since destructors always chain).

### The Non-Virtual Interface (NVI) idiom

A refined design pattern (Herb Sutter): make the *public* interface **non-virtual**, and have it call *private/protected* **virtual** functions (the customization points). We saw the mechanism in §59's output question.

```cpp
class Report {
public:
    void generate() const {              // PUBLIC, NON-virtual — the stable interface
        printHeader();                   // fixed pre-step
        printBody();                     // ← the customizable part (virtual)
        printFooter();                   // fixed post-step
    }
    virtual ~Report() = default;
private:
    void printHeader() const { /* common */ }
    virtual void printBody() const = 0;  // PRIVATE virtual — subclasses customize only this
    void printFooter() const { /* common */ }
};
```

> **Why NVI is good design:** the base controls the *invariant structure* (header, then body, then footer — always, in that order) in the non-virtual public method, while letting subclasses customize *only* the designated steps via the private virtuals. Subclasses can't accidentally skip the header or reorder the steps. It separates "the interface (what callers see)" from "the customization points (what subclasses change)" — a cleaner contract than exposing virtuals publicly. The standard library's stream buffers and many frameworks use NVI.

## Bad → Better → Best

**Bad** — concrete base with empty virtuals that subclasses might forget to override:
```cpp
struct Shape {
    virtual double area() const { return 0; }   // returns nonsense if not overridden; no enforcement
    virtual ~Shape() = default;
};
struct Triangle : Shape { /* forgot area()! silently returns 0 */ };
```

**Better** — pure virtual forces implementation:
```cpp
struct Shape {
    virtual double area() const = 0;             // subclasses MUST override or stay abstract
    virtual ~Shape() = default;
};
// struct Triangle : Shape {};   // ERROR: still abstract → caught at compile time
```

**Best** — NVI: stable non-virtual interface + private virtual customization points:
```cpp
class Shape {
public:
    double area() const { validate(); return computeArea(); }   // non-virtual interface
    virtual ~Shape() = default;
private:
    void validate() const { /* shared precondition checks */ }
    virtual double computeArea() const = 0;                     // the one customization point
};
```

## Real-world relevance

- **Pure abstract interfaces** are the backbone of dependency injection and testability: code depends on a `Database` interface, and you inject a real or mock implementation — central to clean architecture (Part 12).
- **Plugin systems** define abstract interfaces that plugins implement (often loaded at runtime).
- **NVI** appears in standard library design and is a recommended pattern for framework base classes where the call sequence must be controlled.

## Interview relevance

#### Easy

- What makes a class abstract? Can you instantiate it?
- How do you express a "pure interface" in C++ (no `interface` keyword)?

#### Medium

- Can a pure virtual function have a body? What's the use?
- What happens if a derived class doesn't override all the base's pure virtuals?

#### Hard

- Explain the Non-Virtual Interface idiom: why making the public method non-virtual and the customization points private virtuals produces a better contract than public virtuals. Give an example where it prevents a subclass from violating an invariant.

##### Output prediction question

```cpp
#include <iostream>
struct Base {
    virtual void step() = 0;            // pure virtual
    void run() { std::cout << "start "; step(); std::cout << "end\n"; }
    virtual ~Base() = default;
};
struct Impl : Base {
    void step() override { std::cout << "STEP "; }
};
int main() {
    // Base b;          // would be an error
    Impl i;
    Base& ref = i;
    ref.run();
}
```

**Expected output:**
```
start STEP end
```

**Reasoning.** `Base` is abstract (`step` is pure virtual), so `Base b;` would be a compile error — but `Impl` overrides `step`, so it's concrete and instantiable. `ref.run()` calls the non-virtual `Base::run`, which prints `start `, then calls the virtual `step()` → dispatches to `Impl::step` (`STEP `), then `end`. **Interview tip:** this is NVI in miniature — `run` (non-virtual) frames the call; `step` (virtual) is the customization point; and the abstract base can't be instantiated, forcing a concrete implementation.

---

# 62. Object Slicing

## Concept overview

### The bug

**Object slicing** happens when you copy a derived object into a *base-type value* — the derived part is "sliced off," leaving only the base subobject. The polymorphism is lost: the result is a genuine `Base`, with `Base`'s vptr and `Base`'s behavior.

```cpp
struct Base { virtual void who() const { std::cout << "Base\n"; } };
struct Derived : Base { void who() const override { std::cout << "Derived\n"; } };

Derived d;
Base b = d;        // SLICING: copies only the Base subobject of d into b. b is a pure Base.
b.who();           // prints "Base" — the Derived part (and its vptr) was sliced away

void take(Base param);   // by VALUE → slices any derived argument
take(d);                 // 'param' is a sliced Base copy → param.who() would print "Base"
```

```
 Derived d (in memory):        Base b = d (the copy):
 ┌──────────────┐              ┌──────────────┐
 │ vptr→Derived  │              │ vptr→Base     │  ← only the Base part copied;
 │ base members  │   ──slice──► │ base members  │     vptr is Base's, derived part GONE
 │ derived data  │              └──────────────┘
 └──────────────┘
```

### Why it happens

It's a direct consequence of value semantics and object layout (§57). A `Base` value has room for *exactly* a `Base` — `sizeof(Base)` bytes. When you copy a `Derived` into it, only the `Base`-sized portion fits, and the copy constructor invoked is `Base`'s (which copies only base members and sets the vptr to `Base`'s vtable). The derived data has nowhere to go. The compiler does this silently — *no warning by default* — which is what makes it insidious.

### The fix: never hold polymorphic objects by value

Polymorphism requires **indirection** — a pointer or reference to the object, not a copy of it. The cures, in order of preference:

```cpp
Derived d;
Base& ref = d;            // reference: no copy, polymorphism preserved → ref.who() prints "Derived"
Base* ptr = &d;           // pointer: same
void take(const Base& p); // pass by reference → no slicing
take(d);                  // p.who() prints "Derived"

// For OWNING polymorphic objects (Part 5):
std::unique_ptr<Base> owned = std::make_unique<Derived>();   // owns a Derived through a Base ptr
owned->who();             // "Derived" — no slicing, correct ownership, virtual destructor cleans up
std::vector<std::unique_ptr<Base>> shapes;                    // THE way to store a polymorphic collection
```

> **This is why Part 5 mattered for this part.** A `std::vector<Base>` slices every element down to `Base` (it stores values). A `std::vector<std::unique_ptr<Base>>` stores *pointers* to heap-allocated derived objects — no slicing, full polymorphism, automatic cleanup (the virtual destructor, §60, runs the right `~Derived`). Whenever you need a *collection of polymorphic objects*, you need a container of (smart) pointers, never of values. This single rule prevents the most common real-world slicing bug.

### A subtle slicing trap: assignment and containers

Slicing sneaks in through assignment and any by-value container operation:

```cpp
std::vector<Base> shapes;
shapes.push_back(Derived{});   // SLICED on insertion — the vector holds Base values

Base b1, b2 = Derived{};       // b2 sliced
b1 = Derived{};                // assignment also slices (copies only the Base part)
```

To prevent accidental slicing entirely, you can make the base class **non-copyable** (delete its copy operations, Part 4 §39) or abstract (§61) — then `Base b = d;` won't compile, forcing callers to use references/pointers.

## Bad → Better → Best

**Bad** — polymorphic collection stored by value (every element sliced):
```cpp
std::vector<Shape> shapes;          // stores Shape VALUES
shapes.push_back(Circle(2.0));      // SLICED to Shape; area() will be Shape's, not Circle's
```

**Better** — store pointers (but who owns them?):
```cpp
std::vector<Shape*> shapes;         // raw pointers — polymorphism works, but ownership unclear
shapes.push_back(new Circle(2.0));  // who deletes these? leak risk (Part 5)
```

**Best** — store owning smart pointers (no slicing, clear ownership, auto cleanup):
```cpp
std::vector<std::unique_ptr<Shape>> shapes;
shapes.push_back(std::make_unique<Circle>(2.0));   // polymorphic, owned, virtual-dtor-cleaned
for (const auto& s : shapes) s->area();            // dispatches correctly to Circle::area
```

## Real-world relevance

- **Slicing is one of the most common real-world polymorphism bugs** — a function takes a base *by value* and silently loses derived behavior; the symptom (base behavior where derived was expected) is baffling without knowing the cause.
- **The `vector<unique_ptr<Base>>` pattern** is *the* standard idiom for heterogeneous collections in production C++ (scene graphs, AST nodes, plugin lists).
- **Making base classes non-copyable/abstract** is a defensive design choice in frameworks specifically to make slicing impossible.

## Interview relevance

#### Easy

- What is object slicing? When does it happen?
- How do you avoid slicing when passing a polymorphic object to a function?

#### Medium

- Why does `std::vector<Base>` slice but `std::vector<std::unique_ptr<Base>>` doesn't?
- How can you design a base class so that slicing is a compile error?

#### Hard

- Explain object slicing in terms of object layout and value semantics: why the derived part has "nowhere to go," which copy constructor runs, and what happens to the vptr. Then explain why polymorphism fundamentally requires indirection and connect this to Part 5's smart-pointer collections.

##### Output prediction question

```cpp
#include <iostream>
#include <vector>
#include <memory>
struct Shape { virtual std::string name() const { return "Shape"; } virtual ~Shape() = default; };
struct Circle : Shape { std::string name() const override { return "Circle"; } };
void byValue(Shape s)        { std::cout << "byValue: "   << s.name() << '\n'; }
void byRef(const Shape& s)   { std::cout << "byRef: "     << s.name() << '\n'; }
int main() {
    Circle c;
    byValue(c);
    byRef(c);
}
```

**Expected output:**
```
byValue: Shape
byRef: Circle
```

**Reasoning.** `byValue(c)` copies the `Circle` argument into a `Shape` *value* parameter — **slicing**. The parameter `s` is a pure `Shape` (its vptr is `Shape`'s), so `s.name()` → `Shape`. `byRef(c)` binds a `const Shape&` to the actual `Circle` object — no copy, the object's dynamic type is still `Circle`, so virtual dispatch → `Circle`. **Common mistake:** expecting `Circle` from `byValue` too. **Interview tip:** by-value base parameters slice; pass polymorphic objects by reference or (smart) pointer — *always*.

---

# 63. Multiple Inheritance & the Diamond Problem

## Concept overview

### Multiple inheritance

C++ allows a class to inherit from **more than one** base class — unlike Java/C# (which allow only single class inheritance + multiple interfaces). This is powerful but introduces complications the single-inheritance world avoids.

```cpp
struct Printable  { virtual void print() const = 0; virtual ~Printable() = default; };
struct Drawable   { virtual void draw()  const = 0; virtual ~Drawable() = default; };
struct Widget : Printable, Drawable {        // inherits BOTH interfaces
    void print() const override { /* ... */ }
    void draw()  const override { /* ... */ }
};
```

When the bases are **pure interfaces** (only pure virtuals, no data, §61), multiple inheritance is clean and idiomatic — it's exactly "implements multiple interfaces," like Java. The trouble starts when bases carry *data*.

### The diamond problem

Consider this inheritance shape — the eponymous **diamond**:

```
        A           (A has a member, say int id_)
       / \
      B   C          (B : A,  C : A)
       \ /
        D            (D : B, C)
```

```cpp
struct A { int id_ = 0; };
struct B : A { };
struct C : A { };
struct D : B, C { };   // D inherits A TWICE — once via B, once via C

D d;
// d.id_;              // AMBIGUOUS — which A's id_? B::A::id_ or C::A::id_?
d.B::id_ = 1;          // must disambiguate explicitly
d.C::id_ = 2;          // these are TWO SEPARATE A subobjects
```

The problem: `D` contains **two** `A` subobjects (one inside its `B` part, one inside its `C` part). This causes ambiguity (`d.id_` is unclear) and duplication (two `id_`s when you probably wanted one).

```
 D's memory layout WITHOUT virtual inheritance (two A subobjects):
 ┌──────────────────────────────────┐
 │ B part:  [ A subobject (id_) ]    │  ← A #1
 │ C part:  [ A subobject (id_) ]    │  ← A #2  (duplicate!)
 │ D's own members                   │
 └──────────────────────────────────┘
```

### Virtual inheritance — the fix

**Virtual inheritance** makes `B` and `C` *share* a single `A` subobject in `D`, eliminating the duplication and ambiguity. You mark the inheritance `virtual` at the *intermediate* level:

```cpp
struct A { int id_ = 0; };
struct B : virtual A { };       // virtual inheritance
struct C : virtual A { };       // virtual inheritance
struct D : B, C { };            // now D has ONE shared A subobject

D d;
d.id_ = 5;                       // UNAMBIGUOUS now — there's only one A
```

```
 D's layout WITH virtual inheritance (one shared A):
 ┌──────────────────────────────────┐
 │ B part (vbase ptr →) ──┐          │
 │ C part (vbase ptr →) ──┼──┐       │
 │ D's own members         │  │       │
 │ ┌─────────────────────┐ │  │       │
 │ │ shared A subobject  │◄┴──┘       │  ← ONE A, pointed to by both B and C
 │ │   (id_)             │            │
 │ └─────────────────────┘            │
 └──────────────────────────────────┘
```

### The cost of virtual inheritance

Virtual inheritance isn't free (zero-overhead principle's exception, again):
- The shared virtual base's location isn't at a fixed offset from `B` or `C` (it's shared, so its position depends on the *most-derived* type). So accessing the virtual base requires an **extra indirection** — typically a hidden pointer (a "vbase pointer") in `B` and `C` to find the shared `A`.
- Construction is special: the **most-derived class (`D`) is responsible for constructing the shared virtual base `A`** directly — not `B` or `C` — because there's only one `A` and `D` must decide how to build it.

```cpp
struct A { A(int x) {} };
struct B : virtual A { B() : A(1) {} };   // this A(1) is IGNORED when B is a base of D
struct C : virtual A { C() : A(2) {} };   // this A(2) is IGNORED too
struct D : B, C {
    D() : A(99), B(), C() {}              // D MUST construct the shared A directly → A(99) wins
};
```

> **The pragmatic guidance:** multiple inheritance of *pure interfaces* (no data) is clean and common — use it freely for "implements multiple interfaces." Multiple inheritance of *implementation* (data-carrying bases), and thus virtual inheritance to resolve diamonds, is rare, complex, and usually a sign you should prefer **composition** (§64). The classic real example of virtual inheritance in the standard library is the iostream hierarchy (`iostream` inherits `istream` and `ostream`, both virtually inheriting `ios_base`) — a place where the diamond is genuinely intrinsic.

## Bad → Better → Best

**Bad** — diamond with data bases, no virtual inheritance → duplicate state, ambiguity:
```cpp
struct Base { int state; };
struct Left : Base {};
struct Right : Base {};
struct Both : Left, Right {};   // two 'state's; Both().state is ambiguous
```

**Better** — virtual inheritance to share the base (if you truly need this shape):
```cpp
struct Base { int state = 0; };
struct Left  : virtual Base {};
struct Right : virtual Base {};
struct Both  : Left, Right {};   // one shared 'state', unambiguous
```

**Best** — avoid the diamond entirely; inherit interfaces, compose implementation:
```cpp
struct ILeft  { virtual void left()  = 0; virtual ~ILeft()  = default; };  // pure interfaces
struct IRight { virtual void right() = 0; virtual ~IRight() = default; };   // no data → no diamond
class Both : public ILeft, public IRight {
    SharedState state_;          // composition for the shared implementation
public:
    void left()  override { /* use state_ */ }
    void right() override { /* use state_ */ }
};
```

## Real-world relevance

- **Multiple inheritance of pure interfaces** is common and clean (the idiomatic "implements several interfaces").
- **Virtual inheritance** is rare in application code but appears in the standard library (`iostream`) and some frameworks; engineers mostly *avoid* it by preferring composition.
- **The diamond problem** is *the* reason Java/C# allow only single class inheritance — C++'s choice to permit multiple inheritance is a frequently-discussed language-design trade-off in interviews.

## Interview relevance

#### Easy

- What is the diamond problem?
- How does virtual inheritance solve it?

#### Medium

- What's the difference, in `D`'s memory layout, between virtual and non-virtual inheritance of a shared base?
- Why is multiple inheritance of pure interfaces fine, but of data-carrying classes problematic?

#### Hard

- Explain the diamond problem, virtual inheritance's solution (shared subobject), its runtime cost (the vbase indirection), and the special construction rule (most-derived class constructs the virtual base). Then argue why composition is usually preferable to resolving real diamonds.

##### Output prediction question

```cpp
#include <iostream>
struct A {
    A() { std::cout << "A "; }
};
struct B : virtual A { B() { std::cout << "B "; } };
struct C : virtual A { C() { std::cout << "C "; } };
struct D : B, C       { D() { std::cout << "D "; } };
int main() { D d; std::cout << '\n'; }
```

**Expected output:**
```
A B C D 
```

**Reasoning.** With **virtual** inheritance, the shared virtual base `A` is constructed **first, exactly once**, by the most-derived class `D` — before `B` and `C`. So `A` prints once (not twice), then `B`, then `C` (base order in `D`'s list), then `D`'s body. **Common mistake:** predicting `A B A C D` (two `A`s) — that's what *non-virtual* inheritance would do. **Interview tip:** virtual inheritance ⇒ one shared base, constructed once by the most-derived class before the intermediate bases.

---

# 64. Composition vs Inheritance

## Concept overview

### The design question that ties the part together

You now know *how* inheritance works. The senior question is *when to use it* — and the well-established answer is **"prefer composition over inheritance."** This isn't anti-inheritance dogma; it's recognizing that the two model different relationships:

- **Inheritance models "is-a"** — a `Circle` *is-a* `Shape`. Use public inheritance + virtual functions when you genuinely need **subtyping/polymorphism**: treating different types uniformly through a base interface.
- **Composition models "has-a" / "uses-a"** — a `Car` *has-an* `Engine`. Use a member object when you want to **reuse functionality** without claiming an is-a relationship.

```cpp
// Inheritance (is-a): a SavingsAccount IS-A Account → polymorphism wanted
class Account { public: virtual double interest() const = 0; virtual ~Account() = default; };
class Savings : public Account { double interest() const override { return 0.04; } };

// Composition (has-a): a Car HAS-AN Engine → no is-a, just reuse
class Engine { public: void start(); int horsepower() const; };
class Car {
    Engine engine_;                              // composition — Car HAS an Engine
public:
    void start() { engine_.start(); }            // delegate to the member
};
```

### Why prefer composition

| | Inheritance | Composition |
|---|-------------|-------------|
| Coupling | **tight** — derived depends on base's internals, layout, and protected members | **loose** — depends only on the member's public interface |
| Flexibility | fixed at compile time; one base | swap/change members freely; multiple components |
| The "fragile base class" problem | changing the base can silently break all derived classes | changing a member affects only its direct user |
| Relationship expressed | is-a (must satisfy Liskov substitution) | has-a / uses-a |
| Encapsulation | weaker (derived sees protected internals) | stronger (only the public interface) |
| Runtime cost | possible vtable | none (or just the member's own) |

The decisive arguments:
1. **The fragile base class problem**: with inheritance, a derived class is coupled to the base's *implementation*, not just its interface. Changing the base — even adding a method, changing a protected member — can silently break every subclass across the codebase. Composition couples you only to a member's *public interface*, which is far more stable.
2. **Inheritance is rigid**: it's fixed at compile time, and you get the *whole* base whether you want it or not (the `Stack : vector` problem from §57 — you inherit `push_back`, `operator[]`, everything). Composition lets you expose *exactly* the interface you want and swap implementations.
3. **The Liskov Substitution Principle (LSP)**: public inheritance is a *promise* that a derived object can be substituted *anywhere* a base is expected, behaving correctly. Many "natural-seeming" hierarchies violate this (the classic `Square : Rectangle` — a `Square` that must keep width==height breaks code that sets width and height independently). When you can't honor LSP, inheritance is *wrong*, and composition is the answer.

> **The guideline, precisely stated (from the Gang of Four and the Core Guidelines):** *"Favor object composition over class inheritance."* Use public inheritance **only** when (a) there's a true is-a relationship *and* (b) you need runtime polymorphism *and* (c) the derived type honors the Liskov Substitution Principle. Otherwise, compose. In practice, most "reuse" urges are better served by a member object; inheritance earns its place specifically for *polymorphic interfaces*.

### The `Square`/`Rectangle` LSP violation (the canonical example)

```cpp
struct Rectangle {
    virtual void setWidth(int w)  { w_ = w; }
    virtual void setHeight(int h) { h_ = h; }
    int area() const { return w_ * h_; }
    int w_ = 0, h_ = 0;
};
struct Square : Rectangle {   // "a square IS-A rectangle" — sounds right, but...
    void setWidth(int w)  override { w_ = h_ = w; }   // must keep w == h
    void setHeight(int h) override { w_ = h_ = h; }   // must keep w == h
};

void resizeAndCheck(Rectangle& r) {
    r.setWidth(5);
    r.setHeight(4);
    assert(r.area() == 20);   // holds for Rectangle... FAILS for Square (area becomes 16!)
}
```

A `Square` passed to `resizeAndCheck` breaks the assertion that holds for every real `Rectangle` — it *violates substitutability*. The "is-a" was a linguistic illusion; mathematically a square is a special rectangle, but *behaviorally* (with independent mutable width/height) it isn't. The lesson: **"is-a" must hold *behaviorally*, not just conceptually**, for inheritance to be correct.

## Bad → Better → Best

**Bad** — inheritance for reuse, violating is-a:
```cpp
class Logger : public std::ofstream { };   // a Logger is NOT a file stream; leaks the stream API
```

**Better** — composition: hold what you use:
```cpp
class Logger {
    std::ofstream out_;                     // HAS-A stream
public:
    explicit Logger(const std::string& path) : out_(path) {}
    void log(const std::string& msg) { out_ << msg << '\n'; }   // expose only what you mean to
};
```

**Best** — inherit interfaces for polymorphism, compose implementation:
```cpp
class ILogSink { public: virtual void write(const std::string&) = 0; virtual ~ILogSink() = default; };
class FileLogger : public ILogSink {        // IS-A sink (polymorphic) → inheritance
    std::ofstream out_;                      // HAS-A stream (reuse) → composition
public:
    explicit FileLogger(const std::string& p) : out_(p) {}
    void write(const std::string& msg) override { out_ << msg << '\n'; }
};
```

## Real-world relevance

- **"Prefer composition over inheritance"** is one of the most cited design maxims in all of OOP (Gang of Four, Effective C++, the Core Guidelines) and a frequent interview discussion.
- **Deep inheritance hierarchies** are a recognized maintenance liability; modern designs favor shallow hierarchies of interfaces + composition (and increasingly, value-semantic + type-erasure designs, Part 7).
- **The fragile base class problem** caused real framework-evolution disasters (early GUI frameworks that exposed too much to subclasses couldn't evolve without breaking everyone).

## Interview relevance

#### Easy

- What's the difference between an "is-a" and a "has-a" relationship? Which maps to inheritance, which to composition?
- State the "prefer composition over inheritance" guideline.

#### Medium

- What is the fragile base class problem, and how does composition avoid it?
- Give an example where inheritance seems right ("is-a") but violates the Liskov Substitution Principle.

#### Hard

- Walk through the `Square`/`Rectangle` LSP violation: why it compiles and seems correct but breaks substitutability, what it teaches about "is-a" being a *behavioral* (not just conceptual) requirement, and how you'd redesign to avoid it. Then state the three conditions under which public inheritance is justified.

##### Output prediction question

```cpp
#include <iostream>
struct Rectangle {
    virtual void setSize(int w, int h) { w_ = w; h_ = h; }
    int area() const { return w_ * h_; }
    int w_ = 0, h_ = 0;
};
struct Square : Rectangle {
    void setSize(int w, int h) override { int s = w; w_ = h_ = s; }   // ignores h, forces square
};
void test(Rectangle& r) { r.setSize(4, 5); std::cout << r.area() << ' '; }
int main() {
    Rectangle r; Square s;
    test(r);
    test(s);
}
```

**Expected output:**
```
20 16
```

**Reasoning.** `test(r)` on a real `Rectangle`: `setSize(4,5)` → 4×5 = `20`. `test(s)` on a `Square`: its overridden `setSize(4,5)` ignores the height and sets both dimensions to 4 → 4×4 = `16`. The function `test` was written assuming `Rectangle`'s contract (width and height are independent); `Square` silently violates it → the **Liskov Substitution Principle is broken**. **Interview tip:** the differing output *is* the bug — code correct for the base produces wrong results for the derived, which is exactly why "is-a" must hold behaviorally, and why this hierarchy should be composition (or two unrelated types), not inheritance.

---

# 65. Part 6 Cheat Sheet

### Inheritance

- Derived **contains** a base subobject (laid out first) → upcast (derived→base ptr/ref) is implicit & safe; downcast needs `dynamic_cast`.
- Construct: **base → members (decl order) → derived body**; destruct: reverse.
- `public` = **is-a** (use this ~always); `private` = **implemented-in-terms-of** (composition usually better); `protected` = rare. Base's private members are never directly accessible to derived.

### Polymorphism

- **Static** (overloading, templates) — compile-time, zero overhead. **Dynamic** (virtual) — runtime, one indirection.
- Dynamic polymorphism = uniform interface, many implementations → Open/Closed (add types without editing call sites).

### Virtual functions

- `virtual` ⇒ dispatch on **dynamic** (runtime) type through a ptr/ref. Non-virtual ⇒ **static** type.
- **`override`** on every override (catches silent signature-mismatch hiding). **`final`** stops further override/derivation and enables **devirtualization**.
- **Pure virtual** `= 0` ⇒ abstract class (can have a body for shared default).
- **Trap:** virtual calls in ctor/dtor dispatch to the **current class**, not the most-derived (vptr points at the current class's vtable then).
- `dynamic_cast` = runtime-checked downcast (needs RTTI/polymorphic type); ptr form → `nullptr` on fail, ref form → `bad_cast`. Heavy use = design smell.

### VTables / vptr

- **One vtable per class** (array of function pointers, in read-only data). **One vptr per object** (points to its class's vtable, usually at offset 0).
- Virtual call = load vptr → index vtable slot → indirect call (usually defeats inlining).
- First virtual function adds a vptr → `sizeof` grows by one pointer (+ padding). Later virtuals are free.
- **Virtual destructor rule explained:** `delete base*` looks up the vtable → finds `~Derived` only if `~Base` is virtual; otherwise only `~Base` runs → leak/UB.

### Abstract classes & interfaces

- Abstract = ≥1 pure virtual → not instantiable. Pure interface = all pure virtual + virtual dtor (C++ has no `interface` keyword).
- Pure virtuals **can** have a body (shared default; pure virtual dtor *must*).
- **NVI idiom:** public non-virtual method controls structure, calls private virtual customization points → stronger contract than public virtuals.

### Object slicing

- Copying a derived into a **base value** slices off the derived part (vptr becomes base's) → polymorphism lost. Silent, no warning.
- Fix: hold polymorphic objects by **reference / pointer / `unique_ptr`**, never by value. Polymorphic collection ⇒ `vector<unique_ptr<Base>>`, never `vector<Base>`.
- Make the base non-copyable/abstract to make slicing a compile error.

### Multiple inheritance & the diamond

- MI of **pure interfaces** = clean ("implements multiple interfaces"). MI of **data classes** = the diamond risk.
- **Diamond** (D : B,C; B,C : A) ⇒ two A subobjects (ambiguity + duplication). **Virtual inheritance** (`B : virtual A`) ⇒ one shared A; the **most-derived class constructs the virtual base**. Costs an extra indirection.

### Composition vs inheritance

- **Prefer composition (has-a) over inheritance (is-a).** Use public inheritance only when (1) true is-a, (2) you need runtime polymorphism, (3) it honors the **Liskov Substitution Principle**.
- Inheritance = tight coupling + fragile base class; composition = loose coupling, swappable, exposes only what you choose.
- **Square/Rectangle**: "is-a" must hold *behaviorally*, not just conceptually — independent width/height breaks substitutability.

### Frequently forgotten facts

- Add `override` always; it turns a silent dispatch bug into a compile error.
- Virtual calls in constructors/destructors are NOT polymorphic (give the current class's version).
- A non-virtual function can still be polymorphic by calling a virtual one (NVI).
- `vector<Base>` slices; `vector<unique_ptr<Base>>` doesn't.
- The diamond's virtual base is constructed by the most-derived class, exactly once, first.
- "Prefer composition over inheritance" — inheritance is for polymorphic interfaces, not code reuse.

---

# 66. Sources & Further Reading

### Primary / authoritative

- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **C.hier** (class hierarchies) — C.120 (use hierarchies for is-a), C.121–C.129 (interfaces, pure abstract, NVI), C.126–C.128 (`override`/`final`/virtual destructor), C.133–C.135 (avoid `protected` data, use MI for interfaces), C.138; and **the "prefer composition" guidance** under C.hier and ES.
- **Bjarne Stroustrup**, *The C++ Programming Language*, 4th ed. — class hierarchies, virtual functions, multiple/virtual inheritance, the iostream diamond rationale.
- **cppreference.com**: `.../language/derived_class`, `.../language/virtual`, `.../language/abstract_class`, `.../language/object_slicing` (and the dynamic_cast / typeid pages), `.../language/override`, `.../language/final`.

### Deep dives & talks

- **Scott Meyers**, *Effective C++* — Items on virtual destructors, never redefining inherited non-virtual functions / default args, public inheritance = is-a, and *"model 'has-a' or 'is-implemented-in-terms-of' through composition / private inheritance."* Also the NVI discussion.
- **Herb Sutter**, *"Virtuality"* (the canonical NVI article) and *Exceptional C++* / *GotW* on slicing, MI, and the diamond.
- **Stanley Lippman**, *Inside the C++ Object Model* — the definitive deep dive on vtable/vptr layout, virtual inheritance memory layout, and construction/destruction vptr manipulation (the source material for §60 and §63).
- **CppCon — "Back to Basics" track**: search *"Inheritance and Polymorphism," "Virtual Functions," "Object-Oriented Programming,"* and *"Class Layout."*
- **Compiler Explorer** (`https://godbolt.org/`): inspect a virtual call's assembly (vptr load + indirect call); watch `final` enable devirtualization; observe `sizeof` jump when the first `virtual` is added; see the duplicate vs shared base layout under non-virtual vs virtual inheritance.

### Standards background (from Part 1)

- `override`, `final`, `= default`/`= delete` for special members: **C++11**. The polymorphism mechanism (virtual, vtables, abstract classes, MI, virtual inheritance, `dynamic_cast`) is foundational, present since **C++98**. (Templates — the *static* polymorphism alternative — are Part 7.)

---

> **End of Part 6.** Next — **Part 7: Generic Programming** — the *other* kind of polymorphism (compile-time, zero-overhead) and arguably the most powerful part of the language: templates and how the compiler instantiates them, template specialization, variadic templates, **concepts** (C++20 — readable template constraints), `constexpr`/`consteval`/`constinit` (compile-time computation), and type traits. This is where the STL's design becomes comprehensible and where C++ pulls decisively ahead of inheritance-only languages. Say the word for Part 7.
