# Modern C++ — Complete Course Notes

# Part 9 — The STL

> Continues from **Part 8 — Value Semantics Deep Dive**. Everything you've learned now converges into the library you'll use every single day. The STL is not a grab-bag of data structures — it's a *coherent design* (Stepanov's generic programming, Part 1 §2) in which **containers**, **algorithms**, and **iterators** are three independent axes glued together so that *m* algorithms work on *n* containers without writing *m×n* combinations. With RAII (Part 4), ownership (Part 5), templates and concepts (Part 7), and value semantics (Part 8) in hand, the library's internals — *why* `vector` grows the way it does, *why* `map` is a tree and `unordered_map` a hash table, *which* operations invalidate iterators, *why* `std::sort` is O(n log n) but only on random-access iterators — finally become legible rather than memorized. This is the largest and most interview-critical part of the course.

---

## How to read this part

The STL's organizing genius, worth stating before any container: **algorithms don't know about containers, and containers don't know about algorithms. The iterator is the interface between them.** `std::sort` doesn't take a `vector` — it takes two *iterators* marking a range, and works on anything that provides random-access iterators. This decoupling is *the* idea; everything else is a consequence.

```
        CONTAINERS                  ITERATORS                  ALGORITHMS
   (own & store elements)      (the universal glue)       (operate on ranges)
   vector, map, list, ...   ──►  begin()/end()  ◄──   sort, find, transform, ...
        "where data lives"      "how to traverse"       "what to do with it"
```

We build in dependency order:
- **§86–87** establish the architecture and the **iterator categories** — because a container's iterator category determines *which algorithms work on it and at what complexity*. This is the conceptual spine; master it and the rest is detail.
- **§88–91** cover the containers by family — sequence, ordered associative (tree), unordered (hash), and adapters — each with **internals, complexity, and iterator-invalidation rules** (the three things interviews and bugs care about).
- **§92** covers the **vocabulary types** (`pair`/`tuple`/`optional`/`variant`/`any`/`span`/`string_view`/`bitset`) — not containers exactly, but the standard "value types" you compose with daily.
- **§93–94** cover the **algorithm library** and **C++20 ranges** — the "what to do with the data" half, including why "prefer algorithms over raw loops" and how ranges fix the iterator-pair clunkiness.

> **Prerequisites we lean on:** Part 2 §15–16, §20, §22 (layout, stack/heap, arrays, `std::string`/`string_view`); Part 4 §39–40 (RAII, Rule of Zero — containers *are* RAII); Part 5 §53 (allocators/PMR); Part 7 §67–73 (templates, concepts, tag dispatch, lambdas/functors — algorithms take callables); Part 8 (move — `emplace`, move-on-growth, `is_nothrow_move_constructible`).

## Table of contents (Part 9)

86. [STL Architecture & Generic Programming](#86-stl-architecture--generic-programming)
87. [Iterators & Iterator Categories](#87-iterators--iterator-categories)
88. [Sequence Containers](#88-sequence-containers)
89. [Associative Containers (Ordered)](#89-associative-containers-ordered)
90. [Unordered (Hash) Containers](#90-unordered-hash-containers)
91. [Container Adapters](#91-container-adapters)
92. [Vocabulary Types](#92-vocabulary-types)
93. [STL Algorithms](#93-stl-algorithms)
94. [Ranges (C++20)](#94-ranges-c20)
95. [Part 9 Cheat Sheet](#95-part-9-cheat-sheet)
96. [Sources & Further Reading](#96-sources--further-reading)

---

# 86. STL Architecture & Generic Programming

## Concept overview

### The three-axis design

The Standard Template Library (Stepanov & Lee, 1994, Part 1 §2) factored the problem of "data structures and algorithms" into **three orthogonal components**:

1. **Containers** — own and store collections of elements (`vector`, `map`, `list`, …). They are RAII types (Part 4 §40): they manage their own memory and clean up automatically.
2. **Algorithms** — operate on *ranges* of elements (`sort`, `find`, `transform`, `accumulate`, …). They are free function templates, parameterized on iterator type.
3. **Iterators** — abstract "a position in a sequence" and "how to advance." They are the *interface* that lets any algorithm work on any container.

Plus two supporting axes: **function objects/lambdas** (Part 7 §73 — the comparators and predicates algorithms take) and **allocators** (Part 5 §53 — how containers get memory).

### Why this is profound

Without the iterator abstraction, supporting *m* algorithms on *n* containers would need *m×n* implementations (a `sort_vector`, `sort_list`, `find_vector`, …). The iterator collapses this to *m + n*: write each algorithm once against the iterator interface, write each container once to provide iterators, and they combine freely.

```cpp
std::vector<int> v = {3, 1, 2};
std::sort(v.begin(), v.end());        // sort works on vector's iterators

std::array<int, 3> a = {3, 1, 2};
std::sort(a.begin(), a.end());        // SAME sort, array's iterators — no new code written

int raw[] = {3, 1, 2};
std::sort(std::begin(raw), std::end(raw));   // even raw arrays, via begin/end
```

One `std::sort`, many containers — that's the m+n payoff. It's **generic programming**: algorithms specified by the *requirements* they place on their types (the iterator category, §87, now expressed as **concepts**, Part 7 §70), not by concrete types.

### The cost of the design

The STL's decoupling isn't free of trade-offs (honesty matters): iterator-pair interfaces are verbose and error-prone (you can pass mismatched iterators, or `begin()` of one container with `end()` of another — UB, no check), and they don't *compose* (you can't pipe `filter` into `transform` naturally). **C++20 ranges (§94) address exactly these weaknesses** while preserving the underlying design — a range is "a pair of iterators bundled together," and views compose. So ranges aren't a replacement for the STL; they're the ergonomic layer the original design lacked.

## Interview relevance

#### Easy

- What are the three core components of the STL? What's the role of each?
- Why does the iterator abstraction matter? (m+n vs m×n.)

#### Medium

- How does generic programming let one `std::sort` work on vectors, arrays, and raw arrays?
- What weaknesses of the iterator-pair design do C++20 ranges address?

#### Hard

- Explain the STL's three-axis architecture and why decoupling algorithms from containers via iterators is "generic programming." Discuss the trade-offs (verbosity, no composition, no iterator-mismatch checking) and how ranges and concepts address them while preserving the model.

---

# 87. Iterators & Iterator Categories

## Concept overview

### What an iterator is

An **iterator** is an abstraction of a pointer — an object that *points to an element* and can *advance to the next*. The minimal interface: dereference (`*it`), advance (`++it`), and compare (`it != end`). A range is a half-open interval **`[first, last)`** — `first` points to the first element, `last` points *one past* the last (the "end" sentinel). The half-open convention is why empty ranges are natural (`first == last`) and why `end()` is never dereferenced.

```cpp
for (auto it = v.begin(); it != v.end(); ++it)   // [begin, end) — end is one-past-the-last
    std::cout << *it;
// modern equivalent (range-for desugars to roughly the above):
for (const auto& x : v) std::cout << x;
```

### The iterator categories — the heart of the chapter

Not all iterators support the same operations. The STL defines a **hierarchy of categories**, each adding capabilities. A container provides iterators of a *specific* category, and **an algorithm requires a *minimum* category** — this is what determines which algorithms work on which containers, and at what complexity.

```
 INPUT ─────► FORWARD ─────► BIDIRECTIONAL ─────► RANDOM ACCESS ─────► CONTIGUOUS
 (read once,  (multi-pass,   (++ and --)          (it+n, it[n],        (elements are
  ++ only)     ++ only)                            it1-it2, O(1) jump)  physically adjacent)
 OUTPUT ─────► (write once, ++ only)  [a separate single-pass write category]
```

| Category | Capabilities | Provided by | Example algorithm requirement |
|----------|--------------|-------------|-------------------------------|
| **Input** | read, `++`, single-pass | `istream_iterator` | `std::find` (one pass) |
| **Output** | write, `++`, single-pass | `back_inserter`, `ostream_iterator` | `std::copy` (destination) |
| **Forward** | read/write, `++`, multi-pass | `forward_list`, `unordered_*` | `std::replace` |
| **Bidirectional** | `++` and `--` | `list`, `set`, `map` | `std::reverse` |
| **Random Access** | `+n`, `-n`, `[n]`, `it1 - it2`, `<` — O(1) jumps | `deque` | **`std::sort`**, `std::nth_element` |
| **Contiguous** (C++17) | random access + physically adjacent in memory | `vector`, `array`, `string` | C APIs needing `&v[0]`, SIMD |

> **Why this is the most important table in the STL:** the iterator category *is* the complexity contract. `std::sort` requires **random-access** iterators because it needs O(1) jumps (to pick pivots, partition) — that's why **you cannot `std::sort` a `std::list`** (its iterators are only bidirectional); `list` provides its own `.sort()` member instead (a merge sort that relinks nodes). `std::binary_search` is O(log n) only on random-access iterators; on a `set` (bidirectional) the equivalent is the member `.find()` (O(log n) via the tree). The category tells you *what's possible and how fast* before you even look at the container.

### `iterator_traits` and tag dispatch (Part 7 §68 recap)

Algorithms inspect an iterator's category via `std::iterator_traits<It>::iterator_category` (a "tag" type like `random_access_iterator_tag`) and **tag-dispatch** to the optimal implementation. The canonical example is `std::advance(it, n)`:

```cpp
// Conceptually (the STL does this internally):
std::advance(it, 1000);
//  random-access iterator  → it += 1000;           // O(1)
//  bidirectional/forward   → for(...) ++it;         // O(n)
```

Same call, different complexity, chosen at compile time from the iterator's category. In C++20, these category requirements are expressed as **concepts** (`std::random_access_iterator`, `std::forward_iterator`), giving readable errors (Part 7 §70) when you use an algorithm on an unsuitable iterator.

### Iterator adapters

The STL provides iterators that *do something* on traversal:
- **Insert iterators**: `back_inserter(v)` turns assignment into `push_back` — `std::copy(src.begin(), src.end(), back_inserter(dst))` appends. `front_inserter`, `inserter` similar.
- **Stream iterators**: `istream_iterator<int>(cin)` / `ostream_iterator<int>(cout, " ")` treat streams as ranges.
- **Reverse iterators**: `rbegin()`/`rend()` traverse backward.
- **Move iterators**: `make_move_iterator(it)` makes algorithms *move* elements instead of copying (Part 8).

## Real-world relevance

- **"Why can't I `std::sort` a `list`?"** is a top real-world/interview question — the answer is iterator category (sort needs random access; list is bidirectional).
- **`back_inserter`** is everywhere in algorithm-based code that builds output containers.
- **Concept-based iterator requirements (C++20)** turned the legendary unreadable algorithm errors into "your iterator doesn't satisfy `random_access_iterator`."

## Interview relevance

#### Easy

- What is the half-open range `[first, last)` and why is `end()` one-past-the-last?
- Name the iterator categories from weakest to strongest.

#### Medium

- Why can you `std::sort` a `vector` but not a `std::list`? What does `list` provide instead?
- What does `std::back_inserter` do, and when do you use it?

#### Hard

- Explain how the iterator category determines which algorithms apply and at what complexity, using `std::sort` (random access), `std::advance` (tag dispatch O(1) vs O(n)), and `std::list::sort` (why it's a member). Then explain how C++20 concepts express these requirements and improve diagnostics.

##### Output prediction question

```cpp
#include <iostream>
#include <vector>
#include <iterator>
#include <algorithm>
int main() {
    std::vector<int> src = {1, 2, 3};
    std::vector<int> dst;
    std::copy(src.begin(), src.end(), std::back_inserter(dst));   // (A)
    // std::copy(src.begin(), src.end(), dst.begin());            // (B) — what would this do?
    for (int x : dst) std::cout << x;
    std::cout << " size=" << dst.size() << '\n';
}
```

**Expected output:**
```
123 size=3
```

**Reasoning.** `dst` starts empty. `back_inserter(dst)` is an *output iterator* whose assignment calls `dst.push_back`, so each copied element is appended → `dst` becomes `{1,2,3}`, size 3. **The commented line (B) would be undefined behavior**: `dst.begin()` of an *empty* vector has no space — `std::copy` would write past the (zero-size) container, corrupting memory. `back_inserter` exists precisely to grow the destination safely. **Interview tip:** algorithms don't resize containers; to *append*, use an insert iterator (`back_inserter`), not `begin()` of an unsized destination.

---

# 88. Sequence Containers

## Concept overview

Sequence containers store elements in a **linear order you control** (by position, not by key). The family: `vector`, `array`, `deque`, `list`, `forward_list`.

### `std::vector` — the default container (deep dive)

A **dynamically-sized contiguous array** — the container you should reach for unless you have a specific reason not to. Internally it's three pointers: `begin`, `end` (one past the last element), and `end_of_capacity`.

```
 std::vector internals:
 begin ──► [e0][e1][e2][e3][....unused capacity....]
                          ▲end                      ▲end_of_capacity
 size()     = end - begin            (4)
 capacity() = end_of_capacity - begin (8)
```

**Growth strategy — why `push_back` is amortized O(1):** when `size == capacity`, `push_back` must grow. It allocates a *new, larger* buffer (typically **1.5×** on MSVC, **2×** on libstdc++/libc++), moves/copies the elements over (Part 8 §79 — moves if `noexcept`, else copies), and frees the old buffer. Because capacity grows *geometrically*, the total cost of *n* `push_back`s is O(n) — each element is copied a constant number of times *on average* — giving **amortized O(1)** per `push_back` even though individual reallocations are O(n).

```cpp
std::vector<int> v;
v.reserve(1000);          // pre-allocate capacity 1000 → no reallocations for first 1000 push_backs
for (int i = 0; i < 1000; ++i) v.push_back(i);   // all amortized O(1), zero reallocations
```

> **`reserve` is the most important vector optimization:** if you know (even approximately) the final size, `reserve` it up front to eliminate the repeated reallocate-and-move churn. Forgetting `reserve` in a hot loop is a top real-world performance bug. Note `reserve` changes capacity, not size; `resize` changes size.

**`std::vector<bool>` — the famous wart:** `vector<bool>` is a **specialization** (Part 7 §68) that bit-packs booleans (8 per byte) to save space. The cost: `v[i]` does *not* return a `bool&` — it returns a *proxy object*, so `auto& r = v[i];` fails and `bool* p = &v[i];` is ill-formed. It "isn't really a container of `bool`." For a true container of booleans, use `std::vector<char>`, `std::deque<bool>`, or `std::bitset` (§92). This is a classic interview "gotcha" and a lesson in the perils of specialization.

| `std::vector` | |
|---|---|
| Internals | contiguous dynamic array (3 pointers) |
| Random access | O(1) |
| `push_back`/`pop_back` | amortized O(1) / O(1) |
| Insert/erase middle | **O(n)** (shifts elements) |
| Iterator invalidation | **reallocation (grow) → ALL invalidated**; insert/erase → from the point onward |
| Memory/cache | excellent (contiguous, cache-friendly) |
| Use when | the default — random access, iteration, cache locality |
| Avoid when | frequent middle insert/erase; need stable element addresses across growth |

### `std::array<T, N>` (recap from Part 2 §20)

Fixed-size, stack-allocated, zero-overhead wrapper over a C array. Knows its size, STL-compatible, value semantics. No iterator invalidation (size never changes). Use for compile-time-fixed sizes.

### `std::deque` — double-ended queue

A **segmented** structure: a "map" (array) of pointers to fixed-size *chunks* of elements. Supports O(1) `push_front`/`pop_front` *and* `push_back`/`pop_back`, plus O(1) random access (with an extra indirection vs `vector`).

```
 std::deque internals (map of chunk pointers):
 map: [ptr][ptr][ptr][ptr]
        │    │    │    │
        ▼    ▼    ▼    ▼
      [chunk][chunk][chunk][chunk]   ← each chunk holds several elements; not globally contiguous
```

| `std::deque` | |
|---|---|
| Internals | array of pointers to fixed-size chunks |
| Random access | O(1) (with extra indirection) |
| Push/pop **both ends** | O(1) |
| Insert/erase middle | O(n) |
| Iterator invalidation | middle insert/erase → all; **push/pop at ends → iterators invalidated but references to *other* elements stay valid** |
| Memory | not contiguous; chunked |
| Use when | need fast insertion/removal at *both* ends (it's the default backing for `queue`/`stack`) |

> **The deque subtlety (interview-grade):** unlike `vector`, `push_back`/`push_front` on a `deque` *don't* invalidate references/pointers to existing elements (they only invalidate iterators), because existing elements don't move — only a new chunk is added. This is why `deque` is the default underlying container for `std::queue` and `std::stack`.

### `std::list` — doubly-linked list

A **doubly-linked list**: each element lives in its own heap node holding the data plus `prev`/`next` pointers. O(1) insert/erase *anywhere* (given an iterator), but **no random access** (reaching the nth element is O(n)) and poor cache locality (nodes scattered across the heap, each access a potential cache miss).

```
 std::list node:  [prev│ data │next] ◄──► [prev│ data │next] ◄──► ...
                   each node separately heap-allocated (3+ words overhead per element)
```

| `std::list` | |
|---|---|
| Internals | doubly-linked list of heap nodes |
| Random access | **none** (O(n) traversal) |
| Insert/erase anywhere | **O(1)** (given the iterator) |
| Iterator invalidation | **only the erased element**; all others stay valid (stable iterators/refs — its key feature) |
| Memory/cache | poor (scattered nodes, ~3 words overhead/element) |
| Special | O(1) `splice` (relink nodes between lists); member `.sort()`, `.merge()`, `.unique()` |
| Use when | need stable iterators/references under modification, or O(1) splicing |
| Avoid when | almost always — `vector` usually wins despite O(n) middle insert, because cache locality dominates |

> **The counterintuitive reality:** despite `list`'s O(1) insertion, **`vector` usually outperforms `list` in practice** even for workloads with middle insertions, because `vector`'s contiguous memory is so much more cache-friendly that the O(n) shift (a fast `memmove`) beats `list`'s pointer-chasing cache misses. Bjarne Stroustrup famously demonstrated this. *Don't reach for `list` by reflex; measure.* `list` earns its place only when you genuinely need stable iterators or O(1) splice.

### `std::forward_list` — singly-linked list (C++11)

A minimal **singly-linked** list: one pointer per node, forward-only iteration, **no `size()`** (would cost O(n) or extra storage — omitted deliberately for zero overhead). The most memory-frugal node-based container. Niche — used in memory-constrained contexts where the extra `prev` pointer of `list` matters.

## Bad → Better → Best

**Bad** — `push_back` in a loop without `reserve` (repeated reallocations):
```cpp
std::vector<int> v;
for (int i = 0; i < 1'000'000; ++i) v.push_back(i);   // ~20 reallocations, lots of moves
```

**Better** — `reserve` the known size:
```cpp
std::vector<int> v;
v.reserve(1'000'000);                                  // one allocation, zero reallocations
for (int i = 0; i < 1'000'000; ++i) v.push_back(i);
```

**Best** — construct directly / use the right container:
```cpp
std::vector<int> v(1'000'000);                         // construct sized; or std::iota to fill
std::iota(v.begin(), v.end(), 0);
```

## Real-world relevance

- **`vector` is the workhorse** of nearly all C++ — game engine entity lists, parse results, buffers, matrices. "Default to `vector`" is universal advice.
- **`deque`** backs queues/stacks and double-ended workloads (sliding windows, work queues).
- **`list`'s stable iterators** matter for intrusive designs and LRU caches (combined with a hash map), but its cache cost makes it rare.
- **`vector<bool>`'s proxy weirdness** has caused real generic-code bugs and is a perennial "name a standard library design mistake" interview answer.

## Interview relevance

#### Easy

- Why is `vector::push_back` amortized O(1)?
- What does `reserve` do, and why use it?

#### Medium

- Compare `vector`, `deque`, and `list` across random access, insertion cost, and iterator invalidation.
- Why is `vector<bool>` not "really" a container of `bool`?

#### Hard

- Explain `vector`'s geometric growth and why it gives amortized O(1) `push_back` despite O(n) reallocations. Then explain why `vector` typically beats `list` in practice even for middle-insertion workloads (cache locality vs pointer chasing), and the narrow cases where `list` actually wins.

##### Output prediction question

```cpp
#include <iostream>
#include <vector>
int main() {
    std::vector<int> v = {10, 20, 30};
    int* p = &v[0];
    auto it = v.begin();
    v.push_back(40);              // may trigger reallocation (size was 3)
    v.push_back(50);
    // std::cout << *p;           // (A) — is p still valid?
    // std::cout << *it;          // (B) — is it still valid?
    std::cout << v.size() << '\n';
}
```

**Expected output:**
```
5
```
…and lines (A)/(B) would be **undefined behavior** (likely a crash or garbage) if reallocation occurred.

**Reasoning.** The vector started with size 3 and (typically) capacity 3 or 4. `push_back(40)`/`push_back(50)` likely exceed capacity, triggering **reallocation**: a new buffer is allocated, elements moved over, the old buffer freed. After reallocation, `p` (pointing into the *old* buffer) and `it` **dangle** — using them is UB. The `size()` is 5 regardless. **Common mistake:** assuming a saved pointer/iterator survives `push_back`. **Interview tip:** *any* `vector` operation that may reallocate (`push_back`, `insert`, `resize` beyond capacity) invalidates **all** iterators, pointers, and references — `reserve` first if you must keep them stable.

---

# 89. Associative Containers (Ordered)

## Concept overview

**Ordered associative containers** store elements *sorted by key*, enabling O(log n) lookup and ordered traversal. The family: `set`, `multiset`, `map`, `multimap`.

### The internals: a balanced binary search tree

All four are implemented as a **self-balancing binary search tree** — in practice a **red-black tree**. Each element lives in its own heap node (data + `parent`/`left`/`right` pointers + a color bit). The tree maintains the BST invariant (left < node < right) and balance (so height stays O(log n)), giving:
- **O(log n)** insert, erase, find.
- **In-order traversal yields sorted order** (iterating a `map` visits keys ascending).
- **Stable iterators/references** — node-based, so only the erased element's iterator is invalidated; insert *never* invalidates.
- **Range queries**: `lower_bound`/`upper_bound`/`equal_range` find positions in O(log n) — the killer feature vs hash containers.

```
 std::map<int,V> as a red-black tree (sorted by key):
              [20]
             /    \
          [10]    [30]
          /  \    /  \
       [5] [15] [25] [40]      in-order traversal → 5,10,15,20,25,30,40 (sorted!)
```

### The four containers

| | Keys | Values | Duplicates? |
|---|------|--------|-------------|
| `set<K>` | yes | (key *is* the value) | no |
| `multiset<K>` | yes | — | **yes** |
| `map<K,V>` | yes | mapped value | no |
| `multimap<K,V>` | yes | mapped value | **yes** |

They require the key type to be **ordered** via `operator<` (or a custom comparator providing a **strict weak ordering**). The comparator is part of the type (`std::map<K, V, Compare>`).

### `map::operator[]` — the inserting subscript (a famous trap)

`map::operator[]` does *not* behave like `vector::operator[]`. **If the key is absent, `operator[]` inserts it with a value-initialized value** (and returns a reference to it). This silently mutates the map:

```cpp
std::map<std::string, int> counts;
counts["apple"]++;            // "apple" absent → inserted with 0, then ++ → 1. (Fine, intended here.)

std::map<std::string, int> m{{"a", 1}};
int x = m["b"];               // SURPRISE: "b" is INSERTED with value 0! m now has two entries.
if (m["c"] == 0) { }          // also inserts "c"! Checking via [] mutates the map.
```

To *look up without inserting*, use `.find()` (returns iterator, `end()` if absent) or `.contains()` (C++20) or `.at()` (throws if absent):

```cpp
if (auto it = m.find("b"); it != m.end()) use(it->second);   // no insertion
if (m.contains("b")) { }                                      // C++20, no insertion
m.at("b");                                                    // throws std::out_of_range if absent
```

> **The `operator[]` trap is one of the most common real-world `map` bugs** — using `m[key]` to *check* a value silently grows the map and can corrupt logic (and isn't possible at all on a `const map`, since `operator[]` is non-const). Use `find`/`contains`/`at` for lookup; reserve `operator[]` for insert-or-update.

### Insertion idioms and structured bindings

```cpp
m.insert({"key", 42});                       // no overwrite if present
m.insert_or_assign("key", 42);               // C++17: overwrite if present
m.try_emplace("key", 42);                     // C++17: construct in place only if absent (efficient)
auto [it, inserted] = m.insert({"k", 1});     // structured bindings (Part 2): it + success flag
for (const auto& [key, value] : m) { }        // iterate key/value pairs cleanly
```

| Ordered associative | |
|---|---|
| Internals | self-balancing BST (red-black tree), node-based |
| Find/insert/erase | **O(log n)** |
| Ordered iteration | **yes** (in-order = sorted) |
| Range queries (`lower_bound`/`upper_bound`) | **yes**, O(log n) |
| Iterator invalidation | **only erased element**; insert never invalidates |
| Memory/cache | poor (scattered nodes) |
| Requires | `operator<` / comparator (strict weak ordering) |
| Use when | need sorted order, range/nearest queries, ordered iteration |
| Avoid when | pure lookup with no ordering needs → `unordered_map` is faster |

## Bad → Better → Best

**Bad** — using `operator[]` to check membership (silently inserts):
```cpp
std::map<std::string,int> m;
if (m["key"] != 0) { /* ... */ }   // INSERTS "key" with 0 just by checking it!
```

**Better** — `find`/`contains` for lookup:
```cpp
if (auto it = m.find("key"); it != m.end() && it->second != 0) { /* ... */ }
```

**Best** — pick the operation by intent; `try_emplace` for conditional insert:
```cpp
if (m.contains("key")) use(m.at("key"));      // C++20 lookup, no mutation
m.try_emplace("key", expensiveDefault());     // only constructs the default if "key" is absent
```

## Real-world relevance

- **Ordered maps** back anything needing sorted iteration or range queries: leaderboards, time-ordered event logs, interval trees, scheduling.
- **`lower_bound`/`upper_bound`** power "find the nearest entry ≤ X" queries (rate tables, version lookups) — impossible efficiently with hash maps.
- **The `operator[]` insertion trap** is a leading real-world `map` bug, caught in code review and by `-Wmaybe-uninitialized`-style reasoning.

## Interview relevance

#### Easy

- What data structure underlies `std::map`/`std::set`? What complexity does it give?
- What's special about iterating a `std::map`?

#### Medium

- What does `map::operator[]` do when the key is absent? How do you look up without inserting?
- When would you choose `std::map` over `std::unordered_map`?

#### Hard

- Explain the red-black-tree internals of ordered associative containers and how they deliver O(log n) operations, ordered iteration, stable iterators, and O(log n) range queries. Then explain the `operator[]` insertion semantics, why it can't work on a `const map`, and the lookup alternatives.

##### Output prediction question

```cpp
#include <iostream>
#include <map>
int main() {
    std::map<std::string, int> m;
    m["a"] = 1;
    std::cout << m["b"] << ' ';      // (1) accessing absent "b"
    std::cout << m.count("b") << ' '; // (2)
    std::cout << m.size() << '\n';    // (3)
}
```

**Expected output:**
```
0 1 2
```

**Reasoning.** `m["a"] = 1` inserts "a". (1) `m["b"]` — "b" is absent, so `operator[]` **inserts it value-initialized** (0 for `int`) and returns a reference → prints `0`, *and now "b" exists in the map*. (2) `m.count("b")` is `1` (it was just inserted by the `[]` access). (3) `m.size()` is `2` ("a" and "b"). **Common mistake:** expecting size 1 and count 0 — the `operator[]` access *created* "b". **Interview tip:** `operator[]` on a missing key always inserts; use `find`/`contains` to query without side effects.

---

# 90. Unordered (Hash) Containers

## Concept overview

**Unordered associative containers** (C++11) store elements in a **hash table** for *average* O(1) lookup, at the cost of no ordering. The family: `unordered_set`, `unordered_multiset`, `unordered_map`, `unordered_multimap`.

### The internals: a hash table with separate chaining

Elements are distributed into **buckets** by a **hash function**. The standard mandates **separate chaining** (each bucket is effectively a linked list of elements that hashed to it) rather than open addressing — which is *why* the standard unordered containers have stable references but middling cache performance.

```
 std::unordered_map buckets (separate chaining):
 bucket[0] → (k3,v3) → (k7,v7)        ← collisions chain in a list
 bucket[1] → (k1,v1)
 bucket[2] → ∅
 bucket[3] → (k5,v5) → (k9,v9) → (k2,v2)
   hash(key) % bucket_count → which bucket; then walk the chain for an exact match (operator==)
```

To find a key: hash it → index into the bucket → walk that bucket's chain comparing with `operator==`. **Average O(1)** if hashing is good (chains are short); **worst case O(n)** if everything collides into one bucket.

### Load factor and rehashing

The **load factor** = `size / bucket_count` (average chain length). When it exceeds `max_load_factor` (default **1.0**), the table **rehashes**: it grows `bucket_count` (often to the next prime or power of two) and redistributes *all* elements into the new buckets. Rehashing is O(n) but amortized away over many insertions (like `vector` growth).

```cpp
std::unordered_map<int, int> m;
m.reserve(10000);            // pre-size buckets to avoid rehashing during 10000 inserts (do this!)
m.max_load_factor(0.7f);     // tune: lower → fewer collisions, more memory
```

> **`reserve` (or `rehash`) matters for unordered containers** just as for `vector` — pre-sizing avoids repeated O(n) rehashes during bulk insertion. `reserve(n)` ensures room for `n` elements without rehashing.

### Custom types need a hash and equality

Using your own type as a key requires both a **hash function** (`std::hash` specialization or a functor) and `operator==`:

```cpp
struct Point { int x, y; bool operator==(const Point&) const = default; };  // C++20 == 
struct PointHash {
    std::size_t operator()(const Point& p) const {
        return std::hash<int>{}(p.x) ^ (std::hash<int>{}(p.y) << 1);   // combine member hashes
    }
};
std::unordered_map<Point, int, PointHash> grid;   // pass the hash functor as a template arg
```

> **Hash quality matters enormously:** a poor hash (many collisions) degrades the container to O(n) and can be exploited (**hash-flooding DoS** — an attacker sends keys that all collide, turning O(1) into O(n) and stalling a server). This is why some implementations randomize their hash seed and why ordered containers (with guaranteed O(log n)) are sometimes preferred for adversarial input.

### Ordered vs unordered — the decision

| | `map`/`set` (ordered) | `unordered_map`/`set` (hash) |
|---|----------------------|------------------------------|
| Internals | red-black tree | hash table (chaining) |
| Lookup/insert/erase | O(log n) **guaranteed** | **O(1) average**, O(n) worst |
| Ordering / sorted iteration | **yes** | **no** (arbitrary order) |
| Range queries (`lower_bound`) | **yes** | no |
| Worst-case guarantee | O(log n) always | O(n) (collisions/DoS) |
| Requires | `operator<` | hash + `operator==` |
| Iterator invalidation | only erased | **rehash → all iterators invalid; references/pointers stay valid** |
| Use when | need order, ranges, worst-case bounds | pure fast lookup, no ordering |

> **The iterator-invalidation distinction (interview-grade):** when an unordered container **rehashes**, *iterators* are invalidated (the bucket structure changed) but **references and pointers to elements are NOT** — the elements stay in their nodes; only which bucket points to them changes. This mirrors `deque`'s end-operations and contrasts with `vector`'s reallocation (which invalidates *everything* because elements physically move).

## Bad → Better → Best

**Bad** — bulk insert without reserving (repeated rehashes); poor custom hash:
```cpp
std::unordered_map<int,int> m;
for (int i = 0; i < 100000; ++i) m[i] = i;     // several O(n) rehashes during the loop
```

**Better** — `reserve` up front:
```cpp
std::unordered_map<int,int> m;
m.reserve(100000);                              // no rehashing during the inserts
for (int i = 0; i < 100000; ++i) m[i] = i;
```

**Best** — pick ordered vs unordered by need; supply a good hash for custom keys:
```cpp
// pure lookup, no ordering, trusted input → unordered + reserve + quality hash
std::unordered_map<Key, Value, GoodHash> cache;
cache.reserve(expectedSize);
// need sorted iteration / range queries / adversarial input → ordered map
std::map<Timestamp, Event> timeline;
```

## Real-world relevance

- **`unordered_map` is the go-to for caches, symbol tables, deduplication, and frequency counting** — anywhere you need fast key lookup without ordering.
- **Hash-flooding DoS** is a real attack class (hit Python, PHP, JavaScript engines); mitigations include randomized hashing and switching to ordered/tree-backed maps for untrusted keys (some implementations even convert long hash chains to trees).
- **Custom hash design** is routine for domain key types (composite keys, structs) — and a frequent source of subtle performance bugs when done poorly.

## Interview relevance

#### Easy

- What's the average and worst-case complexity of `unordered_map` lookup? Why the difference?
- What two things must a custom key type provide for `unordered_map`?

#### Medium

- What is the load factor, and what happens when it's exceeded (rehashing)?
- Compare iterator/reference invalidation on rehash for `unordered_map` vs reallocation for `vector`.

#### Hard

- Explain the separate-chaining hash-table internals, load factor and rehashing, and why worst-case is O(n). Then explain hash-flooding DoS, why it works, and when you'd prefer an ordered `map` despite its O(log n) lookup. Address the rehash invalidation rule (iterators yes, references no).

##### Output prediction question

```cpp
#include <iostream>
#include <unordered_map>
int main() {
    std::unordered_map<int, std::string> m = {{1, "one"}, {2, "two"}};
    std::string* p = &m[1];           // pointer to the value for key 1
    for (int i = 3; i < 1000; ++i) m[i] = "x";   // many inserts → triggers rehash(es)
    std::cout << *p << '\n';          // is p still valid after rehashing?
}
```

**Expected output:**
```
one
```

**Reasoning.** Inserting hundreds of elements forces the `unordered_map` to **rehash** (grow buckets). Rehashing invalidates *iterators* but **not references or pointers to elements** — each element stays in its own node; only the bucket array is rebuilt. So `p` still validly points to the "one" value → prints `one`. **Contrast with `vector`** (§88), where reallocation moves elements and *would* dangle `p`. **Common mistake:** assuming rehash invalidates pointers like vector reallocation does. **Interview tip:** node-based containers (`list`, `map`, `unordered_*`) keep references/pointers stable across structural changes; only `vector`/`deque`-style contiguous storage moves elements.

---

# 91. Container Adapters

## Concept overview

**Container adapters** wrap an underlying container to present a *restricted interface* enforcing a specific access discipline. They're not containers themselves — they *adapt* one (default in parentheses): `stack`, `queue`, `priority_queue`.

### `std::stack` (LIFO) and `std::queue` (FIFO)

```cpp
std::stack<int> s;            // LIFO — adapts std::deque by default
s.push(1); s.push(2);
s.top();                       // 2 (most recent)
s.pop();                       // removes 2 (returns void! — pop and top are separate)

std::queue<int> q;            // FIFO — adapts std::deque by default
q.push(1); q.push(2);
q.front();                     // 1 (oldest); q.back() → 2
q.pop();                       // removes 1
```

Both **adapt `std::deque`** by default (you can pick another: `std::stack<int, std::vector<int>>`). They expose *only* the operations their discipline allows — no iteration, no random access. This is encapsulation as interface design: you *can't* accidentally access the middle of a stack.

> **A frequent surprise: `pop()` returns `void`, not the popped element.** You must `top()` (or `front()`) to read, then `pop()` to remove — two calls. The reason is exception safety: a `pop()` that *returned* the element by value could throw during the copy *after* removing it, losing the element. Separating "look" from "remove" keeps both operations exception-safe (Part 4 §40 / Part 11).

### `std::priority_queue` — a binary heap

Maintains elements in **heap order** so the largest (by default) is always at the top. Internally a **binary heap over a `std::vector`**:

```cpp
std::priority_queue<int> pq;          // MAX-heap by default (largest on top)
pq.push(3); pq.push(1); pq.push(4);
pq.top();                              // 4 (the maximum)
pq.pop();                              // removes 4

// MIN-heap: supply std::greater as the comparator
std::priority_queue<int, std::vector<int>, std::greater<int>> minpq;
minpq.top();                           // smallest on top
```

| Operation | Complexity |
|-----------|-----------|
| `push` | O(log n) (sift up) |
| `pop` | O(log n) (sift down) |
| `top` | O(1) |

It does *not* support iteration or arbitrary lookup — only "give me the extreme element." For a *min*-heap, pass `std::greater<T>` as the comparator (a common point of confusion — `greater` gives a *min*-heap because it inverts the default max ordering).

| Adapter | Discipline | Default backing | Key ops |
|---------|-----------|-----------------|---------|
| `stack` | LIFO | `deque` | push, top, pop |
| `queue` | FIFO | `deque` | push, front, back, pop |
| `priority_queue` | max-first (heap) | `vector` | push, top, pop |

## Real-world relevance

- **`stack`** models call stacks, expression evaluation, DFS, undo systems, backtracking.
- **`queue`** models task queues, BFS, producer/consumer buffers, request pipelines.
- **`priority_queue`** is central to Dijkstra/A\* (graph shortest paths), event-driven simulation, scheduling, and "top-k" problems — extremely common in interviews and real systems.

## Interview relevance

#### Easy

- What disciplines do `stack` and `queue` enforce? What's the default underlying container?
- Is `priority_queue` a max-heap or min-heap by default? How do you get the other?

#### Medium

- Why does `stack::pop()` return `void` instead of the popped element?
- What are the complexities of `priority_queue`'s `push`, `pop`, and `top`?

#### Hard

- Explain how container adapters use a restricted interface over an underlying container as a design technique, why `pop` and `top` are separated (exception safety), and why `priority_queue` with `std::greater` yields a min-heap. Then explain where a `priority_queue` is the natural choice (Dijkstra, top-k) and its limitations (no iteration/lookup).

##### Output prediction question

```cpp
#include <iostream>
#include <queue>
#include <vector>
int main() {
    std::priority_queue<int> maxpq;
    std::priority_queue<int, std::vector<int>, std::greater<int>> minpq;
    for (int x : {3, 1, 4, 1, 5}) { maxpq.push(x); minpq.push(x); }
    std::cout << maxpq.top() << ' ' << minpq.top() << '\n';
}
```

**Expected output:**
```
5 1
```

**Reasoning.** `maxpq` is a default (max) heap → `top()` is the largest element pushed, `5`. `minpq` uses `std::greater<int>` as the comparator, which *inverts* the ordering to make it a **min**-heap → `top()` is the smallest, `1`. **Common mistake:** thinking `std::greater` gives a max-heap (it gives a min-heap — the comparator defines what counts as "lower priority"). **Interview tip:** default `priority_queue` = max on top; `std::greater` = min on top.

---

# 92. Vocabulary Types

## Concept overview

These aren't containers of many elements — they're standard **value types** that express common shapes ("maybe a value," "one of several types," "a view"). They form the shared *vocabulary* of modern C++ APIs.

### `std::pair` and `std::tuple`

`pair<A,B>` holds two values; `tuple<Ts...>` holds N. Both pair beautifully with **structured bindings** (Part 2):

```cpp
std::pair<int, std::string> p{1, "one"};
auto [id, name] = p;                                  // structured binding
std::tuple<int, double, std::string> t{1, 2.5, "x"};
auto [a, b, c] = t;                                   // unpack a tuple
std::get<0>(t);                                        // access by index
auto [it, inserted] = myMap.insert({k, v});           // the idiomatic insert-result unpack
```

`tuple` is heavily used for "multiple return values" (though a named struct is often clearer) and in template metaprogramming.

### `std::optional<T>` (C++17) — maybe-a-value

Represents "a `T`, or nothing" — replacing error-prone sentinel values (`-1`, null pointers, magic strings) and "out-param + bool" patterns with a type-safe "maybe":

```cpp
std::optional<int> parseInt(const std::string& s);    // returns a value OR nothing
auto r = parseInt("42");
if (r) std::cout << *r;                                // operator bool + operator* (like a pointer)
if (r.has_value()) use(r.value());                     // explicit form (value() throws if empty)
int x = parseInt("bad").value_or(-1);                  // default if empty
```

`optional` stores the `T` *inline* (no heap allocation — it's the value plus a bool, with proper alignment), so it's cheap. It's the modern way to express "this function might not produce a result" without exceptions or sentinels.

### `std::variant<Ts...>` (C++17) — type-safe union

Holds *exactly one* of several types at a time — a **type-safe tagged union** replacing raw `union` + manual tag (which had no type safety and required hand-written destructors):

```cpp
std::variant<int, std::string, double> v = 42;        // currently holds an int
v = "hello";                                            // now holds a string (old value destroyed)
std::cout << v.index();                                 // 1 (the string alternative)
std::get<std::string>(v);                               // throws std::bad_variant_access if wrong type
// the idiomatic way to handle whatever it holds: std::visit
std::visit([](const auto& x){ std::cout << x; }, v);    // calls the lambda with the active type
```

`variant` knows which type it holds (it's *type-safe* — accessing the wrong alternative throws, unlike a raw `union` which is UB), runs the correct destructor, and pairs with `std::visit` for exhaustive handling. It's the foundation of sum types / discriminated unions in modern C++ (AST nodes, state machines, message types).

### `std::any` (C++17) — holds anything

A type-erased container for a *single* value of *any* type, retrieved with `any_cast`:

```cpp
std::any a = 42;
a = std::string("hello");
std::string s = std::any_cast<std::string>(a);   // throws std::bad_any_cast if the type is wrong
```

Use sparingly — it erases type information (you must know the type to get it back), allocates for large objects, and usually signals a design that could be more strongly typed. Real uses: heterogeneous property bags, plugin boundaries.

### `std::string_view` (C++17) and `std::span` (C++20) — non-owning views (Part 2 recap)

`string_view` views character data; `span` views contiguous elements — both are *borrows* (pointer + length, no allocation, no ownership). Recall the **lifetime trap** (Part 2 §22): they dangle if the underlying data dies. Use for read-only parameters and short-lived views; never store one outliving its source.

### `std::bitset<N>` — fixed-size bit array

A compile-time-fixed array of bits with bit operations (`set`, `reset`, `flip`, `&`, `|`, `^`, `count`, `to_string`). Far more convenient and space-efficient than `vector<bool>` for fixed-size bit masks (flags, sieves, bitmaps):

```cpp
std::bitset<8> flags;
flags.set(2);                    // set bit 2
flags.test(2);                    // true
flags.count();                    // number of set bits
flags |= std::bitset<8>(0b1010);  // bitwise ops
```

| Type | Purpose | Allocates? |
|------|---------|-----------|
| `pair`/`tuple` | fixed group of values | no (inline) |
| `optional<T>` | maybe-a-value | no (inline + bool) |
| `variant<Ts...>` | one-of-several (type-safe union) | no (inline, sized to largest) |
| `any` | a single value of any type | for large types |
| `string_view`/`span` | non-owning view | no (just ptr+len) |
| `bitset<N>` | fixed bit array | no (inline) |

## Real-world relevance

- **`optional`** is pervasive for fallible lookups and "not found" returns — the modern alternative to sentinel values and a step toward `std::expected` (C++23, Part 11) for error-carrying returns.
- **`variant` + `visit`** model AST nodes, parser results, state machines, and message types throughout modern codebases (it's how you do "sum types" in C++).
- **`string_view`/`span`** revolutionized API design for zero-copy parameter passing (Part 2).
- **`bitset`** powers flag sets, bitmaps, and sieve algorithms.

## Interview relevance

#### Easy

- What does `std::optional` express, and how do you check/extract its value?
- What is `std::variant`, and how does it differ from a raw `union`?

#### Medium

- Why does `optional` not allocate? What does `variant` do that a C `union` can't (type safety, destructors)?
- When would you use `std::any`, and why is it usually a design smell?

#### Hard

- Compare `optional`, `variant`, and `any` in terms of what they model, their storage (inline vs erased), and their safety guarantees. Explain how `variant` + `std::visit` replaces a tagged union and enables exhaustive type handling, and contrast with `any`'s type erasure.

##### Output prediction question

```cpp
#include <iostream>
#include <optional>
#include <variant>
std::optional<int> find(int x) { return x > 0 ? std::optional<int>(x * 10) : std::nullopt; }
int main() {
    std::cout << find(5).value_or(-1) << ' ';
    std::cout << find(-3).value_or(-1) << ' ';
    std::variant<int, std::string> v = "hi";
    std::cout << v.index() << '\n';
}
```

**Expected output:**
```
50 -1 1
```

**Reasoning.** `find(5)` returns `optional(50)` → `value_or(-1)` yields the contained `50`. `find(-3)` returns `std::nullopt` (empty) → `value_or(-1)` yields the default `-1`. The `variant<int, std::string>` is assigned `"hi"`, so it holds the *second* alternative (index 1, the `std::string`) → `index()` is `1`. **Interview tip:** `value_or` gives a fallback for an empty `optional`; `variant::index()` reports which alternative (0-based) is active.

---

# 93. STL Algorithms

## Concept overview

### The algorithm library

`<algorithm>` and `<numeric>` provide ~100 generic functions operating on **iterator ranges `[first, last)`** (§87). They embody "don't reinvent loops" — each is correct, optimized, expressive, and composable. Categories:

| Category | Examples |
|----------|----------|
| **Non-modifying** | `find`, `find_if`, `count`, `count_if`, `all_of`/`any_of`/`none_of`, `for_each`, `equal`, `mismatch`, `search` |
| **Modifying** | `copy`, `move`, `transform`, `fill`, `generate`, `replace`, `remove`, `unique`, `reverse`, `rotate` |
| **Sorting/ordering** | `sort`, `stable_sort`, `partial_sort`, `nth_element`, `is_sorted` |
| **Partitioning** | `partition`, `stable_partition`, `partition_point` |
| **Binary search** (on sorted ranges) | `binary_search`, `lower_bound`, `upper_bound`, `equal_range` |
| **Set operations** (on sorted ranges) | `set_union`, `set_intersection`, `set_difference`, `merge` |
| **Heap** | `make_heap`, `push_heap`, `pop_heap`, `sort_heap` |
| **Min/max** | `min`, `max`, `minmax`, `min_element`, `max_element`, `clamp` |
| **Numeric** (`<numeric>`) | `accumulate`, `reduce`, `inner_product`, `partial_sum`, `iota`, `gcd`/`lcm` |

### Comparators and predicates (Part 7 §73)

Most algorithms take a **predicate** (returns bool) or **comparator** (strict weak ordering) — usually a lambda:

```cpp
std::sort(v.begin(), v.end(), [](int a, int b){ return a > b; });   // descending
auto n = std::count_if(v.begin(), v.end(), [](int x){ return x % 2 == 0; });  // count evens
std::transform(v.begin(), v.end(), v.begin(), [](int x){ return x * x; });    // square each
int total = std::accumulate(v.begin(), v.end(), 0);                  // sum
```

> **`std::sort` requires a *strict weak ordering*** — a comparator where `comp(a,a)` is false (irreflexive) and consistent. A broken comparator (e.g., using `<=` instead of `<`, which makes `comp(a,a)` true) is **undefined behavior** — it can crash or corrupt, because `sort`'s internal invariants are violated. This is a real, nasty production bug. The comparator answers "does `a` come *strictly before* `b`?"

### How `std::sort` works

`std::sort` is **introsort**: quicksort for the average case, switching to heapsort if recursion gets too deep (guaranteeing O(n log n) worst case, avoiding quicksort's O(n²) pathology), and insertion sort for small subranges (which is faster for tiny inputs). It is **not stable** (equal elements may be reordered); use `std::stable_sort` (O(n log n) with extra memory, or O(n log²n) without) if you need stability. It requires **random-access iterators** (§87) — hence not on `list`.

### The erase-remove idiom (and its C++20 fix)

A famously confusing point: `std::remove` does **not** remove elements — it *can't*, because algorithms only have iterators, not the container. Instead it shifts the kept elements forward and returns an iterator to the new logical end; the container's size is unchanged (stale elements linger at the tail). You must call the container's `erase` to actually shrink it:

```cpp
// THE ERASE-REMOVE IDIOM (pre-C++20):
v.erase(std::remove(v.begin(), v.end(), 42), v.end());   // remove all 42s, THEN erase the tail
v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());

// C++20 simplification — std::erase / std::erase_if do both in one call:
std::erase(v, 42);
std::erase_if(v, pred);
```

> **Why `remove` doesn't erase:** algorithms operate on *iterators*, which know nothing about the owning container or how to resize it (the §86 decoupling). `remove` does the iterator-level work (compacting); only the container can change its size. C++20's `std::erase`/`erase_if` finally bundle the two steps — use them.

### Execution policies (C++17) — parallel algorithms

Many algorithms accept an **execution policy** to run in parallel/vectorized:

```cpp
#include <execution>
std::sort(std::execution::par, v.begin(), v.end());        // parallel sort across cores
std::for_each(std::execution::par_unseq, v.begin(), v.end(), f);  // parallel + vectorized
```

Policies: `seq` (sequential), `par` (parallel), `par_unseq` (parallel + SIMD), `unseq` (C++20, vectorized). They make multicore speedups a one-word change — but require the operations to be safe for concurrent/reordered execution (no data races, Part 10).

### "Prefer algorithms over raw loops"

A core modern-C++ principle (Sean Parent's famous "No Raw Loops" talk): a named algorithm is clearer (`std::find` says *what*, a loop makes you read *how*), correct (no off-by-one/iterator bugs), optimized (vectorized, specialized), and composable. Replacing hand-written loops with algorithms is a hallmark of idiomatic code.

## Bad → Better → Best

**Bad** — hand-written loop, `remove` without `erase` (logic bug):
```cpp
for (auto it = v.begin(); it != v.end(); ) {           // manual erase loop — easy to get wrong
    if (*it == 42) it = v.erase(it); else ++it;
}
std::remove(v.begin(), v.end(), 7);                     // BUG: removes nothing! (no erase)
```

**Better** — erase-remove idiom:
```cpp
v.erase(std::remove(v.begin(), v.end(), 42), v.end());
```

**Best** — C++20 `std::erase`/`erase_if`; algorithms for intent:
```cpp
std::erase(v, 42);
std::erase_if(v, [](int x){ return x > 100; });
auto evens = std::count_if(v.begin(), v.end(), [](int x){ return x % 2 == 0; });
```

## Real-world relevance

- **Algorithm-based code** is standard in production: `transform`/`accumulate`/`find_if` replace error-prone loops everywhere.
- **The erase-remove confusion** is a top real-world bug (`remove` "not working"); C++20's `std::erase` exists because of how common the mistake was.
- **Parallel algorithms** give near-free multicore speedups for embarrassingly-parallel work (data processing, simulations).
- **Broken comparators** (non-strict-weak-ordering) cause real crashes in `std::sort` — a notorious production UB.

## Interview relevance

#### Easy

- What does `std::remove` actually do? How do you really remove elements?
- What's the difference between `sort` and `stable_sort`?

#### Medium

- Why does `std::remove` not change the container's size? (The iterator/container decoupling.)
- What is a strict weak ordering, and what happens if your comparator isn't one?

#### Hard

- Explain the erase-remove idiom, why algorithms can't resize containers, and how C++20 `std::erase`/`erase_if` fix it. Then explain how `std::sort` (introsort) achieves O(n log n) worst case, why it needs random-access iterators, and the UB risk of a non-strict-weak-ordering comparator.

##### Output prediction question

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
int main() {
    std::vector<int> v = {1, 2, 3, 2, 4, 2, 5};
    auto newEnd = std::remove(v.begin(), v.end(), 2);   // remove all 2s (logically)
    std::cout << "size=" << v.size() << " | ";
    for (auto it = v.begin(); it != newEnd; ++it) std::cout << *it;
    std::cout << " | logical size=" << (newEnd - v.begin()) << '\n';
}
```

**Expected output:**
```
size=7 | 1345 | logical size=4
```

**Reasoning.** `std::remove` shifts the non-2 elements forward (`1,3,4,5`) and returns `newEnd` pointing just past them. But it does **not** change the vector's `size()` — that's still `7` (the tail `[newEnd, end())` holds unspecified/leftover values). Iterating `[begin, newEnd)` shows the kept elements `1345`; the logical size is `newEnd - begin = 4`. To actually shrink, you'd call `v.erase(newEnd, v.end())`. **Common mistake:** expecting `v.size()` to drop to 4. **Interview tip:** `remove` compacts and returns the new end; only `container.erase` (or C++20 `std::erase`) actually removes elements.

---

# 94. Ranges (C++20)

## Concept overview

### The problem ranges solve

The classic STL has two ergonomic weaknesses (§86): iterator pairs are *verbose* (`v.begin(), v.end()` everywhere) and *error-prone* (you can pass mismatched iterators with no check), and algorithms *don't compose* — to filter then transform then take the first 5, you'd need intermediate containers or a hand-written loop. **C++20 ranges** fix both.

### Range algorithms — take a range, not a pair

`std::ranges::` versions of the algorithms accept a **range** (anything with `begin`/`end`) directly:

```cpp
#include <ranges>
#include <algorithm>
std::vector<int> v = {3, 1, 2};
std::ranges::sort(v);                          // no .begin()/.end() — pass the whole range
auto it = std::ranges::find(v, 2);             // cleaner, harder to misuse
```

They also support **projections** — a function applied to each element before the operation, so you can sort/search by a member without a custom comparator:

```cpp
std::ranges::sort(people, {}, &Person::age);   // sort by .age (projection); {} = default comparator
```

### Views — lazy, composable, non-owning

A **view** is a lightweight, non-owning *adaptor* over a range that computes elements **lazily** (on iteration, no intermediate storage). Views **compose** with the **pipe operator `|`**, reading left-to-right like a pipeline:

```cpp
#include <ranges>
namespace v = std::views;
std::vector<int> nums = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto result = nums
    | v::filter([](int n){ return n % 2 == 0; })   // keep evens: 2,4,6,8,10
    | v::transform([](int n){ return n * n; })       // square: 4,16,36,64,100
    | v::take(3);                                     // first 3: 4,16,36

for (int x : result) std::cout << x << ' ';           // 4 16 36 — computed lazily, ON ITERATION
```

The pipeline does **no work and allocates nothing** until iterated. There's no intermediate "vector of evens" then "vector of squares" — each element flows through the whole pipeline one at a time, on demand. This is **lazy evaluation**: `take(3)` means only 3 elements ever flow through `filter` and `transform` (the rest are never computed). Compare to the eager STL, which would build full intermediate containers.

### Common views

| View | Effect |
|------|--------|
| `views::filter(pred)` | keep elements satisfying `pred` |
| `views::transform(f)` | apply `f` to each element |
| `views::take(n)` / `take_while(pred)` | first n / leading run |
| `views::drop(n)` / `drop_while(pred)` | skip first n / leading run |
| `views::reverse` | reversed |
| `views::iota(a, b)` | the lazy sequence a, a+1, …, b-1 (no container!) |
| `views::join` | flatten a range of ranges |
| `views::split(d)` | split on a delimiter |
| `views::keys` / `views::values` | a map's keys / values |
| `views::enumerate` (C++23) | pairs of (index, element) |
| `views::zip` (C++23) | combine multiple ranges elementwise |

```cpp
for (int i : std::views::iota(1, 6)) std::cout << i;   // 12345 — no container materialized
```

### Why ranges matter

1. **Readability**: pipelines read like the data transformation they describe, top to bottom.
2. **Safety**: pass whole ranges (no mismatched-iterator UB); concepts (Part 7 §70) give clear errors.
3. **Efficiency via laziness**: no intermediate containers; only the elements actually needed are computed.
4. **Composition**: the thing the classic STL fundamentally couldn't do.

> **Ranges are an *evolution*, not a replacement.** Under the hood it's still iterators (a range *is* a begin/end pair, a view is an iterator adaptor) — ranges are the composable, ergonomic layer the original design lacked (§86). The lifetime caveat from views: like `string_view`/`span` (Part 2 §22), views *don't own* their data — a view over a temporary container can dangle, so don't store a view that outlives its source.

## Bad → Better → Best

**Bad** — eager intermediate containers, manual begin/end:
```cpp
std::vector<int> evens;
std::copy_if(nums.begin(), nums.end(), std::back_inserter(evens), isEven);   // allocates
std::vector<int> squared;
std::transform(evens.begin(), evens.end(), std::back_inserter(squared), square);  // allocates again
```

**Better** — range algorithms (no begin/end, but still eager):
```cpp
std::ranges::sort(nums);
auto it = std::ranges::find_if(nums, isEven);
```

**Best** — lazy, composable view pipeline (no intermediates, only what's needed):
```cpp
namespace v = std::views;
auto pipeline = nums | v::filter(isEven) | v::transform(square) | v::take(3);
for (int x : pipeline) use(x);          // computed lazily; no allocations
```

## Real-world relevance

- **Ranges are rapidly becoming idiomatic** for data transformation in C++20+ code — they read like functional pipelines (LINQ/Rust iterators/streams) while staying zero-overhead.
- **Lazy `views::iota`/`filter`/`transform`** eliminate intermediate-container allocations in data-processing hot paths.
- **Adoption caveat (2026)**: ranges require C++20 and reasonably recent compilers; some shops still on older standards can't use them, and the lifetime-of-views footgun causes real dangling bugs.

## Interview relevance

#### Easy

- What is a range, and how do `std::ranges::` algorithms differ from classic ones?
- What is a view, and what does "lazy" mean here?

#### Medium

- How does a view pipeline avoid intermediate containers? Why does `take(3)` mean only 3 elements flow through `filter`?
- What weaknesses of the classic iterator-pair STL do ranges address?

#### Hard

- Explain views' lazy evaluation and composition: how a `filter | transform | take` pipeline computes elements on demand with no intermediate allocation, why this is more efficient than eager algorithms, and how it's built on the existing iterator model. Then explain the view lifetime caveat (dangling over temporaries) and connect it to `string_view`/`span`.

##### Output prediction question

```cpp
#include <iostream>
#include <ranges>
#include <vector>
int main() {
    std::vector<int> v = {1, 2, 3, 4, 5, 6};
    int calls = 0;
    auto pipe = v
        | std::views::transform([&](int x){ ++calls; return x * 10; })
        | std::views::take(2);
    int sum = 0;
    for (int x : pipe) sum += x;
    std::cout << "sum=" << sum << " transform_calls=" << calls << '\n';
}
```

**Expected output:**
```
sum=30 transform_calls=2
```

**Reasoning.** The pipeline is **lazy**: `take(2)` limits iteration to the first 2 elements, so the `transform` lambda is invoked only **twice** (for `1` and `2`), producing `10` and `20` → `sum = 30`, `transform_calls = 2`. The elements `3,4,5,6` are *never transformed* because `take(2)` stops the pipeline after 2. **Common mistake:** expecting `transform_calls = 6` (as if `transform` eagerly processed the whole vector). **Interview tip:** views compute on demand — only the elements actually pulled through the pipeline are processed, which is the efficiency win over eager algorithms.

---

# 95. Part 9 Cheat Sheet

### Architecture & iterators

- STL = **containers + algorithms + iterators** (decoupled → m+n, not m×n). Iterators are the glue; ranges are `[first, last)` (half-open).
- **Iterator categories** (weakest→strongest): input/output → forward → bidirectional → random-access → contiguous. **The category is the complexity contract.** `std::sort` needs random-access (so **not on `list`** → `list::sort()`); tag dispatch picks O(1) vs O(n) (`std::advance`).

### Containers at a glance

| Container | Internals | Lookup | Insert | Iterator invalidation |
|-----------|-----------|--------|--------|----------------------|
| `vector` | contiguous array | O(1) idx | back amortized O(1); mid O(n) | **realloc → ALL**; erase → from point |
| `array<T,N>` | fixed stack array | O(1) idx | — | none (fixed) |
| `deque` | chunked | O(1) idx | both ends O(1); mid O(n) | mid → all; **end ops → iters only, refs stable** |
| `list` | doubly-linked | none (O(n)) | anywhere O(1) | **only erased element** (stable) |
| `forward_list` | singly-linked | none | front/after O(1) | only erased |
| `set`/`map` | red-black tree | O(log n) | O(log n) | **only erased**; insert never |
| `unordered_set`/`map` | hash + chaining | **O(1) avg**, O(n) worst | O(1) avg | **rehash → iters only, refs stable** |

- **`vector` is the default.** `reserve` to avoid realloc churn. `vector<bool>` is a bit-packed specialization (proxy refs — not a real bool container). `vector` usually beats `list` even for mid-insert (cache locality).
- **`map::operator[]` inserts on missing keys** — use `find`/`contains`/`at` to query without mutation. `try_emplace`/`insert_or_assign` (C++17).
- **Ordered (tree) vs unordered (hash)**: tree = sorted iteration + range queries + O(log n) guarantee; hash = O(1) avg lookup, no order, O(n) worst (hash-flooding DoS). `reserve` unordered too.

### Adapters

- `stack` (LIFO), `queue` (FIFO) adapt `deque`; `priority_queue` = binary heap over `vector` (max-heap default; `std::greater` → min-heap). `pop()` returns `void` (exception safety) — `top`/`front` then `pop`.

### Vocabulary types

- `pair`/`tuple` (+ structured bindings). `optional<T>` (maybe-a-value, inline, `value_or`). `variant<Ts...>` (type-safe union + `std::visit`). `any` (type-erased single value — use sparingly). `string_view`/`span` (non-owning views — lifetime trap). `bitset<N>` (fixed bit array).

### Algorithms

- `<algorithm>`/`<numeric>` over `[first,last)`; take predicates/comparators (lambdas). `sort` = introsort (O(n log n) worst), **needs random-access**, not stable (use `stable_sort`); comparator must be a **strict weak ordering** (else UB).
- **Erase-remove**: `remove` only compacts + returns new end (doesn't resize) → `v.erase(remove(...), end())`; **C++20: `std::erase`/`erase_if`** do both. Execution policies (`std::execution::par`) for parallel. **Prefer algorithms over raw loops.**

### Ranges (C++20)

- `std::ranges::sort(v)` (no begin/end; projections). **Views** = lazy, non-owning, composable (`|`): `v | filter | transform | take`. No intermediate containers; only needed elements computed. `views::iota`/`filter`/`transform`/`take`/`reverse`/`zip` (C++23). Built on iterators; view lifetime caveat (dangles over temporaries).

### Frequently forgotten facts

- `vector` reallocation invalidates **all** iterators/pointers/refs; node-based containers (`list`/`map`/`unordered`) keep refs stable (rehash invalidates only *iterators*).
- `map[key]` inserts a missing key; `std::remove` doesn't remove; `pop()` returns void.
- You can't `std::sort` a `list`; `vector<bool>` isn't a real bool container; `priority_queue` is max-heap by default.
- Views are lazy — `take(n)` limits how many elements flow through the whole pipeline.

---

# 96. Sources & Further Reading

### Primary / authoritative

- **Nicolai Josuttis**, *The C++ Standard Library: A Tutorial and Reference*, 2nd ed. — **the** comprehensive STL reference: every container's internals, complexity, and invalidation rules; algorithms; iterators. The single best book for this part.
- **cppreference.com**: `.../container` (each container's page documents complexity *and* iterator-invalidation rules precisely — the authoritative invalidation tables), `.../algorithm`, `.../iterator`, `.../ranges`, `.../utility/optional`, `.../utility/variant`, `.../container/span`.
- **C++ Core Guidelines** (`https://isocpp.github.io/CppCoreGuidelines/`): **SL.con** (containers — prefer `vector`, use `array` for fixed size, SL.con.2), **SL.str** (string/`string_view`), and the algorithm/ranges guidance.

### Deep dives & talks

- **Scott Meyers**, *Effective STL* — 50 items specifically on using the STL well (container choice, iterator invalidation, the erase-remove idiom, comparator requirements, `vector<bool>`); still essential despite predating C++11.
- **Sean Parent**, *"C++ Seasoning"* (CppCon) — the famous "No Raw Loops" talk; the case for algorithms over hand-written loops.
- **CppCon — "Back to Basics" track**: search *"STL Containers," "Iterators," "Algorithms," "The STL,"* and for C++20 ranges, *"Ranges for the Standard Library" (Eric Niebler)* and Tristan Brindle's ranges talks.
- **Chandler Carruth**, *"High Performance Code 201: Hybrid Data Structures"* — why `vector` beats `list`/`map` in practice (cache behavior), the empirical backing for §88's claim.
- **Compiler Explorer** (`https://godbolt.org/`): watch `vector::push_back` growth and reallocation; compare `map` vs `unordered_map` generated code; see a ranges pipeline compile to a tight loop (zero-overhead laziness).

### Standards background (from Part 1)

- Containers, iterators, algorithms, adapters: **C++98** (the original STL). `unordered_*`, `array`, `forward_list`, move-aware operations, `emplace`: **C++11**. `optional`/`variant`/`any`/`string_view`, parallel algorithms (execution policies), `try_emplace`/`insert_or_assign`: **C++17**. **Ranges, `span`, `contains`, `erase`/`erase_if`, concepts-constrained algorithms**: **C++20**. `views::zip`/`enumerate`, `flat_map`/`flat_set`, `mdspan`: **C++23**.

---

> **End of Part 9.** Next — **Part 10: Concurrency** — the C++ memory model, threads, `std::atomic`, mutexes and the RAII lock guards (RAII from Part 4 applied to locks), condition variables, futures/promises, `std::async`, and a look at C++20 coroutines. This is where Part 5's `shared_ptr` thread-safety nuance, Part 5 §54's false-sharing/alignment, and Part 4's RAII all become matters of correctness under parallelism — and where data races (a form of UB) make discipline non-negotiable. Say the word for Part 10.
