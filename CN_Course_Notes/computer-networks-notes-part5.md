# Computer Networks — Complete Course Notes

## Continuation (Part 5) — Routing

> **This is Part 5 of the multi-part build.** Part 4 gave every interface a hierarchical IP address and showed how a router *forwards* a packet once it knows where to send it (longest-prefix match). But it left the central question open: **how does a router learn the paths in the first place?** That is *routing* — the distributed, control-plane process that builds the forwarding tables. This part is the algorithmic heart of the course.
>
> Two ideas from Part 4 are assumed and now completed: the **routing (control plane) vs forwarding (data plane)** distinction — Part 4 covered forwarding; this part covers routing — and the fact that routers cooperate to compute paths across a stateless, best-effort core. The two great algorithm families here, **distance vector (Bellman-Ford)** and **link state (Dijkstra)**, are also classic graph algorithms you may know from a DSA course; I run both as full dry-run tables so the *networking* behavior (convergence, the count-to-infinity pathology) is grounded in the math, not memorized as protocol trivia.

---

## Contents (Part 5)

- [32. Routing Concepts](#32-routing-concepts)
- [33. Static vs Dynamic Routing](#33-static-vs-dynamic-routing)
- [34. Routing Algorithm Classification](#34-routing-algorithm-classification)
- [35. Distance Vector Routing & Bellman-Ford](#35-distance-vector-routing--bellman-ford)
- [36. Link State Routing & Dijkstra](#36-link-state-routing--dijkstra)
- [37. RIP — Routing Information Protocol](#37-rip--routing-information-protocol)
- [38. OSPF — Open Shortest Path First](#38-ospf--open-shortest-path-first)
- [39. BGP — Border Gateway Protocol](#39-bgp--border-gateway-protocol)
- [Part 5 Numericals & Dry Runs](#part-5-numericals--dry-runs)
- [Part 5 Cheat Sheet](#part-5-cheat-sheet)
- [Part 5 Further Reading](#part-5-further-reading)

---

# 32. Routing Concepts

## 32.1 What routing is, precisely

**Routing** is the process by which routers determine the paths that packets should take through a network, populating the **routing table** that forwarding then consults. The goal: for every possible destination, find a "good" next hop — where "good" is defined by a **metric**.

It helps to hold three terms apart:
- **Routing table (RIB — Routing Information Base):** the full set of known routes, possibly with multiple candidates per destination, maintained by the routing protocols. The control-plane view.
- **Forwarding table (FIB — Forwarding Information Base):** the distilled, optimized table the data plane uses for line-rate per-packet lookup (longest-prefix match, Part 4). Derived from the RIB.
- **Metric:** the cost function the routing algorithm minimizes.

## 32.2 Metrics — what "shortest" means

"Shortest path" is meaningless until you define the cost of an edge. Different protocols choose different metrics, and the choice has real consequences:

| Metric | Meaning | Used by | Weakness |
|---|---|---|---|
| **Hop count** | Number of routers traversed | RIP | Ignores link speed — a 2-hop path over slow links beats a 3-hop path over fiber, wrongly |
| **Bandwidth-based cost** | Inverse of link bandwidth | OSPF | Static unless configured; ignores current load |
| **Delay** | Measured/estimated latency | some EIGRP components | Hard to measure stably |
| **Composite** | Bandwidth + delay + load + reliability | EIGRP | Complex, vendor-specific |
| **Policy / AS-path** | Business/administrative preference | BGP | Not "shortest" at all — *cheapest/preferred* |

> **The deep point:** routing is *optimization over a cost function you chose*, and choosing the cost function is itself a design decision. RIP's hop-count simplicity is exactly why it makes bad choices on heterogeneous links; OSPF's bandwidth metric fixes that but adds configuration. And BGP abandons "shortest" entirely for *policy* — because between competing companies, the cheapest path matters more than the shortest one (§39).

## 32.3 Autonomous Systems — the two-level hierarchy of the Internet

The Internet is too large for one routing protocol. It's divided into **Autonomous Systems (AS)** — networks under a single administrative control (an ISP, a large enterprise, a university), each identified by an **AS number (ASN)**. This creates a crucial two-level split:

- **IGP (Interior Gateway Protocol):** routes *within* one AS, optimizing for performance (shortest path). Examples: **RIP, OSPF**, EIGRP, IS-IS.
- **EGP (Exterior Gateway Protocol):** routes *between* ASes, optimizing for *policy* (business relationships). One protocol dominates: **BGP**.

```
        AS 100 (ISP-A)            AS 200 (ISP-B)
   ┌──────────────────┐      ┌──────────────────┐
   │  R1 ── OSPF ── R2 │──BGP─│ R3 ── OSPF ── R4  │
   │   (IGP inside)    │      │   (IGP inside)    │
   └──────────────────┘      └──────────────────┘
        ↑ IGP optimizes paths  ↑ BGP enforces policy
          inside each AS         between ASes
```

This hierarchy is *why* the Internet scales: BGP routes between ~75,000 ASes (a manageable number) without needing to know the internal topology of each — each AS hides its interior behind its IGP.

---

### Interview Questions — Routing Concepts

#### Easy

**Q. What is the difference between the routing table (RIB) and the forwarding table (FIB)?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* The **RIB** is the control-plane database of all known routes (built by routing protocols, may hold multiple candidates per destination). The **FIB** is the optimized data-plane table derived from the RIB, used for fast per-packet forwarding (longest-prefix match). Routing builds the RIB; forwarding uses the FIB.

**Q. Why is RIP's hop-count metric considered weak?**
*Difficulty: Easy · ~1 min*

- *Answer:* Hop count ignores link capacity. RIP treats a path over slow links as "shorter" than a longer-hop path over fast links, so it can choose a 2-hop path over two 64 kbps links instead of a 3-hop path over gigabit fiber. It optimizes the wrong thing on heterogeneous links.

#### Medium

**Q. Why does the Internet use a two-level routing hierarchy (IGP + EGP) instead of one global protocol?**
*Difficulty: Medium · ~3 min*

- *Technical:* Scale and autonomy. A single global protocol would require every router to know the full topology of the entire Internet (hundreds of thousands of networks) — computationally and administratively impossible, and it would force every organization to expose its internal structure. Splitting into **Autonomous Systems** lets each AS run its own **IGP** (OSPF/RIP) internally, optimizing for shortest path with full visibility of *only its own* topology, while a single **EGP (BGP)** routes *between* ASes treating each AS as a black box. This (1) bounds each protocol's problem size, (2) lets ASes choose their own internal protocols and hide their topology, and (3) lets inter-AS routing be driven by *business policy* rather than raw distance. The hierarchy is what makes Internet-scale routing tractable.

#### Hard

**Q. A metric determines what "best path" means. Give a scenario where shortest-hop, highest-bandwidth, and lowest-policy-cost would each pick a different path, and explain which a real ISP would choose.**
*Difficulty: Hard · ~4 min*

- *Technical:* Suppose traffic from A to B can go: **Path 1** — 2 hops over a congested, expensive transit link you pay per gigabyte for; **Path 2** — 3 hops over your own fiber backbone (free, fast); **Path 3** — 4 hops over a free peering link with a partner AS. Then: *shortest-hop* (RIP) picks **Path 1** (fewest hops, but congested and costly); *highest-bandwidth* (OSPF-style) picks **Path 2** (your fast fiber); *lowest-policy-cost* (BGP) picks **Path 3** or **Path 2** depending on whether the peering or the backbone is cheaper to operate. A **real ISP almost always optimizes for cost/policy, not distance** — it will route over free peering and its own backbone before paying for transit, even if that path has more hops. This is exactly why BGP is policy-based: between competing businesses, the "best" path is the *cheapest/most-preferred*, which often is neither the shortest nor the fastest. The shortest-path intuition from graph algorithms breaks down at the inter-AS level.

---

# 33. Static vs Dynamic Routing

## 33.1 Static routing

Routes are **manually configured** by an administrator and never change unless edited by hand.

- *Strengths:* zero protocol overhead (no bandwidth/CPU spent exchanging updates), **predictable and secure** (no rogue updates, nothing to spoof), simple on tiny networks.
- *Weaknesses:* **doesn't scale** (manual entry for every route), **no automatic failover** (if a link dies, the static route still points at it — packets are blackholed until someone fixes it), heavy administrative burden as the network grows.
- *Where used:* small/stub networks, the **default route** (`0.0.0.0/0`) pointing at the ISP, and security-sensitive segments where you don't want dynamic updates.

```
Cisco static route:
  ip route 192.168.2.0 255.255.255.0 10.0.0.2
  ( destination network        mask         next hop )

Linux:
  ip route add 192.168.2.0/24 via 10.0.0.2
```

## 33.2 Dynamic routing

Routers **automatically learn and adapt** routes by exchanging information with neighbors using a routing protocol.

- *Strengths:* **scales**, **automatic failover** (reroutes around failures as the protocol reconverges), low administrative effort once configured.
- *Weaknesses:* **protocol overhead** (bandwidth and CPU for updates/computation), complexity, **convergence delay** (the window after a topology change during which routers disagree — packets may loop or drop until everyone agrees), and **security exposure** (an attacker injecting false routes can hijack traffic — the basis of BGP hijacks, §39).

> **The defining trade-off:** static routing trades *adaptability* for *control and simplicity*; dynamic routing trades *overhead and complexity* for *adaptability and scale*. The single most important dynamic-routing concept is **convergence** — how fast all routers reach a consistent view after a change. Slow convergence is the root of most routing pathologies (count-to-infinity, transient loops, blackholes).

---

### Interview Questions — Static vs Dynamic

#### Easy

**Q. Name one advantage and one disadvantage of static routing.**
*Difficulty: Easy · ~1 min*

- *Answer:* Advantage — no protocol overhead and full administrative control (predictable, secure). Disadvantage — no automatic failover: if a link fails, the static route keeps pointing at the dead path and traffic is blackholed until manually fixed; it also doesn't scale.

#### Medium

**Q. What is "convergence" and why does it matter?**
*Difficulty: Medium · ~3 min*

- *Technical:* Convergence is the process by which all routers in a network reach a **consistent, up-to-date view** of the topology after a change (a link/router failure or recovery). It matters because during the convergence window, routers hold *inconsistent* routing tables — some know about the change, some don't — which causes transient **routing loops** (packets bouncing between routers with contradictory views), **blackholes** (packets sent toward a failed link), and **packet loss**. Fast convergence minimizes this disruption. It's the key quality metric distinguishing routing protocols: link-state protocols (OSPF) converge in seconds; distance-vector protocols (RIP) can take minutes due to count-to-infinity, which is why convergence behavior dominates protocol design choices.

#### Hard

**Q. When would you deliberately choose static routing over a dynamic protocol in a modern network?**
*Difficulty: Hard · ~4 min*

- *Technical:* Several legitimate cases: (1) **Stub networks** with only one exit — a single static **default route** to the ISP is simpler and incurs zero overhead; running a dynamic protocol would add complexity for no benefit (there's only one path). (2) **Security-sensitive boundaries** — you may *not want* to accept dynamic updates that could be spoofed or leaked; static routes can't be poisoned by a malicious neighbor. (3) **Very small networks** where the administrative burden is trivial and predictability is valued. (4) **Backup/floating static routes** with a high administrative distance that activate only when the dynamic route fails. (5) **Resource-constrained devices** that can't spare CPU/memory for a protocol. The general principle: use static where the topology is simple/stable, the path count is one, or control/security outweighs adaptability — and dynamic where the network is large, redundant, and changing. Real networks mix both: dynamic IGP in the core, static defaults at the edges.

---

# 34. Routing Algorithm Classification

## 34.1 The two great families

Beyond static/dynamic, dynamic algorithms split along a fundamental axis — **how much of the topology each router knows**:

- **Distance Vector (decentralized):** each router knows only the *cost to its direct neighbors* and the *distance vectors its neighbors advertise*. It never sees the full map — it computes routes by combining its neighbors' claims. "**Routing by rumor.**" Based on the **Bellman-Ford** algorithm. (RIP, EIGRP.)
- **Link State (global):** each router learns the *entire topology* (every link and its cost) by flooding link-state information to all routers, then independently computes shortest paths over the full map. "**Everyone has the whole map.**" Based on **Dijkstra's** algorithm. (OSPF, IS-IS.)

A third, hybrid family:
- **Path Vector:** like distance vector, but advertises the *entire path* (sequence of ASes) rather than just a distance — enabling loop detection and policy decisions. Used by **BGP** (§39).

## 34.2 The core comparison (one of the most-asked tables)

| Property | Distance Vector | Link State |
|---|---|---|
| Knowledge | Neighbors' distances only ("rumor") | Full topology map |
| Algorithm | Bellman-Ford | Dijkstra |
| What's shared | Entire routing table, to neighbors only | Link states, flooded to *all* routers |
| When shared | Periodically (+ on change) | On change (+ periodic refresh) |
| Convergence | **Slow** (count-to-infinity) | **Fast** |
| Memory/CPU | Low | **High** (full LSDB + Dijkstra) |
| Loop problem | Count-to-infinity | None (consistent map) |
| Scalability | Small networks | **Large** (with areas) |
| Example | RIP | OSPF, IS-IS |

> **The fundamental trade-off in one sentence:** distance vector is *cheap but slow and loop-prone* (each router does little work but trusts unverified rumors); link state is *expensive but fast and loop-free* (each router does heavy work — store the whole map, run Dijkstra — but reasons from complete, consistent information). The rest of this part is, in effect, an elaboration of this single trade-off.

---

# 35. Distance Vector Routing & Bellman-Ford

## 35.1 The mechanism

Each router maintains a **distance vector** — its current best-known cost to *every* destination. Periodically (and on change), it sends this vector to its **direct neighbors only**. On receiving a neighbor's vector, a router updates its own using the **Bellman-Ford equation**:

```
   D_x(y) = min over all neighbors v of { c(x,v) + D_v(y) }
```

In words: *my cost to reach y is the minimum, over each neighbor v, of (the cost to get to v) plus (v's advertised cost to y)*. The router records both the minimum cost and *which neighbor* achieved it (the next hop). Crucially, **a router never sees the full topology** — it only ever combines its direct link costs with its neighbors' claims. It trusts the rumor.

## 35.2 Worked dry run — convergence

Network (undirected, link costs shown):
```
   A ---2--- B
    \       /
     5     1
      \   /
        C
```
Edges: A-B = 2, B-C = 1, A-C = 5.

**Round 0 (initialization)** — each router knows only its direct links:

| Router | →A | →B | →C |
|---|---|---|---|
| A | 0 | 2 | 5 |
| B | 2 | 0 | 1 |
| C | 5 | 1 | 0 |

**Round 1** — each applies Bellman-Ford with neighbors' Round-0 vectors:
- **A** to C = min( c(A,B)+D_B(C), c(A,C)+D_C(C) ) = min(2+1, 5+0) = **3** (via B). A to B = min(2+0, 5+1)=2 (direct). → A's vector: A=0, B=2, **C=3**.
- **C** to A = min( c(C,B)+D_B(A), c(C,A)+D_A(A) ) = min(1+2, 5+0) = **3** (via B). → C's vector: **A=3**, B=1, C=0.
- **B** unchanged (already optimal): A=2, B=0, C=1.

| Router | →A | →B | →C |
|---|---|---|---|
| A | 0 | 2 | **3** |
| B | 2 | 0 | 1 |
| C | **3** | 1 | 0 |

**Round 2** — recompute; no router finds a lower cost → **converged.** Final shortest paths: A↔C costs 3 via B (the direct 5-cost link is correctly bypassed). Notice A *never knew* the B-C link existed directly — it learned the better path purely from B's rumor that "I can reach C for 1."

## 35.3 The count-to-infinity problem

Distance vector's fatal flaw. It converges fine on *good news* (a new shorter path propagates quickly), but converges *catastrophically slowly* on *bad news* (a failure). Consider a line:

```
   A ---1--- B ---1--- C
```
Everyone has converged: A's cost to C = 2 (via B), B's cost to C = 1 (direct).

Now **the B–C link fails.** What *should* happen: B realizes C is unreachable. What *actually* happens:
1. B's direct route to C dies. But B has *heard A advertise* "I can reach C at cost 2." B doesn't know A's path to C *goes through B itself*. So B concludes: "I can reach C via A at cost `1 + 2 = 3`." **B now routes to C through A — a loop.**
2. B advertises "C = 3" to A. A had been reaching C via B, so A updates: "C via B = `1 + 3 = 4`."
3. A advertises "C = 4"; B updates to "C via A = 5"… and they **count slowly upward together**, each increment bouncing between them, packets for C looping between A and B until the cost finally reaches the protocol's definition of "infinity."

```
       B→C    A→C
init:   1      2
fail:   3      4      ← B thinks it can reach C via A
        5      6
        7      8
        ...    ...    (slowly climbing to "infinity")
```

## 35.4 The fixes

- **Define infinity small:** RIP sets max hop count = 15, so **16 = infinity**. Count-to-infinity still happens but *terminates in ~16 steps* instead of forever. Crude but effective; it's *why* RIP networks can't exceed 15 hops.
- **Split horizon:** *never advertise a route back out the interface you learned it from.* Since A learned its route to C *from* B, A doesn't tell B about reaching C — so B can't be fooled into routing through A. Prevents the simplest two-node loops.
- **Poison reverse:** a stronger version — *do* advertise the route back, but with an **infinite metric** ("to reach C via you, my cost is infinity — don't even think about it"). Explicit poisoning prevents the loop more reliably than silent omission.
- **Hold-down timers:** after hearing a route is down, *ignore* any updates about it for a hold-down period, giving the bad news time to propagate before believing any "I can still reach it" rumors.
- **Triggered updates:** send updates *immediately* on a change rather than waiting for the periodic timer, speeding propagation of bad news.

> **Why split horizon isn't a complete fix:** it stops two-node loops but not larger loops (e.g., A→B→C→A in a triangle, where the poison doesn't reach the right router in time). That residual fragility — no local fix fully cures count-to-infinity — is *the* reason link-state protocols were developed: they sidestep the problem entirely by giving every router the full, consistent map, so no router ever reasons from a rumor that secretly loops back through itself.

---

### Interview Questions — Distance Vector

#### Easy

**Q. State the Bellman-Ford equation used in distance-vector routing.**
*Difficulty: Easy · ~1 min*

- *Answer:* `D_x(y) = min over neighbors v of { c(x,v) + D_v(y) }` — my shortest distance to y is the minimum over each neighbor v of (cost to v) plus (v's advertised distance to y). The router records the cost and the next-hop neighbor that achieved the minimum.

#### Medium

**Q. Explain the count-to-infinity problem and one technique that mitigates it.**
*Difficulty: Medium · ~3.5 min*

- *Technical:* When a link fails, distance-vector routers can form a loop because a router may believe a neighbor's advertised route to the now-unreachable destination *without knowing that the neighbor's path actually runs back through itself*. The two routers then incrementally raise their cost estimates, bouncing updates and looping packets, slowly "counting up to infinity." Example: in A–B–C, if B–C fails, B starts routing to C via A (because A still advertises C=2, a path that really goes through B), and the costs climb. **Mitigation — split horizon:** a router never advertises a route back out the interface it learned the route from, so A won't tell B it can reach C (since A learned that route from B), preventing B from being fooled. **Poison reverse** strengthens this by advertising such routes back with an infinite metric explicitly. RIP additionally caps infinity at 16 so the count terminates quickly.

#### Hard

**Q. Why do the local fixes (split horizon, poison reverse) not fully solve count-to-infinity, and what is the structural reason link-state routing doesn't have the problem at all?**
*Difficulty: Hard · ~5 min*

- *Technical:* Split horizon and poison reverse prevent loops between **two** directly-involved routers, but count-to-infinity can also arise in **loops of three or more** routers, where the poisoning doesn't reach the relevant router before it acts on stale information — so larger topologies retain the pathology despite these fixes. The *root cause* is epistemic: in distance vector, a router knows only *aggregate distances* its neighbors claim, **not the actual paths** those distances represent — so it cannot tell whether a neighbor's advertised route to a destination secretly passes back through itself. It reasons from rumor without provenance. **Link-state routing eliminates this structurally:** every router floods its link states to *all* routers, so each builds an **identical, complete map of the topology** and runs Dijkstra over the *real graph*. Because a router computes paths from the full topology rather than from neighbors' summarized claims, it can *see* that a path would loop back through itself and never selects it — there are no rumors to be fooled by. The trade-off is cost (storing the whole map, flooding, running Dijkstra), but the loop problem simply doesn't exist. This is the single strongest argument for link state over distance vector.

---

# 36. Link State Routing & Dijkstra

## 36.1 The mechanism (five steps)

Every link-state router performs:
1. **Discover neighbors** — exchange "Hello" packets to learn who's directly connected.
2. **Measure link cost** — determine the cost (typically from bandwidth) to each neighbor.
3. **Build a Link State Packet (LSP/LSA)** — a small advertisement listing this router's neighbors and link costs.
4. **Flood the LSP to *every* router** — reliably distribute it network-wide (each router forwards new LSPs to all its other interfaces). After flooding, **every router holds an identical Link State Database (LSDB)** — a complete map of the topology.
5. **Run Dijkstra** — each router independently computes the shortest-path tree from itself to all destinations over the complete map, producing its routing table.

Because every router shares the *same* map and runs the *same* algorithm, they reach *consistent* routes — no rumors, no count-to-infinity.

## 36.2 Dijkstra's algorithm — concept and complexity

Dijkstra finds shortest paths from a source to all nodes in a graph with **non-negative** edge weights. It greedily grows a set of "settled" nodes whose shortest distance is finalized, always settling the closest unsettled node next.

```
Pseudocode:
  dist[source] = 0; dist[all others] = ∞
  visited = {}
  while there are unvisited nodes:
      u = unvisited node with smallest dist
      mark u visited
      for each neighbor w of u:
          if dist[u] + cost(u,w) < dist[w]:
              dist[w] = dist[u] + cost(u,w)   # "relax" the edge
              prev[w] = u                      # remember the path
```

- **Complexity:** `O(V²)` with a simple array; `O((V+E) log V)` with a binary heap. (Bellman-Ford, by contrast, is `O(V·E)` — slower, but it handles negative weights and is inherently distributed, which is why distance-vector protocols use it.)
- **Requirement:** non-negative weights (link costs are always ≥ 0, so this holds).

## 36.3 Worked Dijkstra dry run

Graph (undirected), source = **A**:
```
        A
      4/ \1
      B   C
     5|  /|\
      | 2 8 10
      | / |  \
      D   |   E
       \  |  /
        2(D-E)
```
Edges: A-B=4, A-C=1, C-B=2, B-D=5, C-D=8, C-E=10, D-E=2.

We track `dist` and the chosen predecessor as we settle nodes one by one:

| Step | Settle | dist[A] | dist[B] | dist[C] | dist[D] | dist[E] | Notes |
|---|---|---|---|---|---|---|---|
| init | — | 0 | ∞ | ∞ | ∞ | ∞ | source = 0 |
| 1 | **A** (0) | 0 | 4 (A) | **1 (A)** | ∞ | ∞ | relax A's edges: B=4, C=1 |
| 2 | **C** (1) | 0 | **3 (C)** | 1 | 9 (C) | 11 (C) | via C: B=1+2=3<4 ✓, D=1+8=9, E=1+10=11 |
| 3 | **B** (3) | 0 | 3 | 1 | **8 (B)** | 11 | via B: D=3+5=8<9 ✓ |
| 4 | **D** (8) | 0 | 3 | 1 | 8 | **10 (D)** | via D: E=8+2=10<11 ✓ |
| 5 | **E** (10) | 0 | 3 | 1 | 8 | 10 | done |

**Final shortest distances and paths from A:**
- A → C = **1** (A–C)
- A → B = **3** (A–C–B) — note: *not* the direct A–B=4; the indirect path via C is cheaper.
- A → D = **8** (A–C–B–D)
- A → E = **10** (A–C–B–D–E) — beats A–C–E (11) and A–C–D–E (11).

The router at A installs next hops accordingly (everything reachable via A's link to C, in this case). Every other router runs the same Dijkstra from *its own* perspective on the *same* map.

## 36.4 Strengths, weaknesses, and why flooding is safe

- *Strengths:* **fast convergence** (a change floods once and everyone recomputes), **no count-to-infinity** (consistent global view), supports **hierarchy** (OSPF areas) for scale, makes good use of bandwidth metrics.
- *Weaknesses:* **higher memory** (store the full LSDB) and **CPU** (run Dijkstra on every change), and **flooding overhead** (though LSPs are small and sent only on change + periodic refresh).
- *Reliability of flooding:* LSPs carry **sequence numbers and ages**, so routers can tell new from stale and a flood reaches everyone exactly once without circulating forever — the link-state analogue of the loop-prevention discipline.

---

### Interview Questions — Link State

#### Easy

**Q. What does each router build and compute in link-state routing?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* Each router floods its link states to all routers and thereby builds an identical **Link State Database (LSDB)** — a complete map of the topology — then independently runs **Dijkstra's algorithm** on that map to compute the shortest path to every destination and populate its routing table.

**Q. What is the time complexity of Dijkstra's algorithm?**
*Difficulty: Easy · ~1 min*

- *Answer:* `O(V²)` with an array-based implementation, or `O((V+E) log V)` with a binary-heap priority queue, where V = vertices (routers) and E = edges (links). It requires non-negative edge weights.

#### Medium

**Q. Why does link-state routing converge faster than distance-vector routing?**
*Difficulty: Medium · ~3 min*

- *Technical:* In link state, a topology change generates a single LSP that is **flooded to all routers** at once; each router updates its complete map and recomputes shortest paths immediately — so the whole network learns the change in roughly one flooding-plus-computation cycle (seconds). In distance vector, a change must propagate **hop by hop** through periodic vector exchanges, and bad news triggers count-to-infinity, so each affected router's update has to ripple outward step by step, possibly oscillating, taking many update intervals (minutes). The structural reason: link state distributes *complete topology information directly*, while distance vector distributes *summarized distances indirectly through intermediaries*, which is inherently slower and loop-prone.

#### Hard

**Q. Run Dijkstra from node S on this graph and give the shortest path to T. Edges: S-A=1, S-B=4, A-B=2, A-C=5, B-C=1, C-T=3, B-T=7.**
*Difficulty: Hard · ~5 min*

- *Worked:*
  | Step | Settle | dist[A] | dist[B] | dist[C] | dist[T] |
  |---|---|---|---|---|---|
  | init S=0 | — | ∞ | ∞ | ∞ | ∞ |
  | 1 | S(0) | 1(S) | 4(S) | ∞ | ∞ |
  | 2 | A(1) | 1 | 3(A) [1+2<4] | 6(A)[1+5] | ∞ |
  | 3 | B(3) | 1 | 3 | 4(B)[3+1<6] | 10(B)[3+7] |
  | 4 | C(4) | 1 | 3 | 4 | 7(C)[4+3<10] |
  | 5 | T(7) | — | — | — | 7 |
  - **Shortest S→T = 7**, path **S–A–B–C–T** (1+2+1+3). This beats S–B–T (4+7=11) and S–A–C–T (1+5+3=9). The key relaxations: A improves B from 4 to 3, B improves C from 6 to 4, C improves T from 10 to 7 — illustrating how settling nodes in increasing-distance order lets each finalized node improve its neighbors exactly once.

---

# 37. RIP — Routing Information Protocol

## 37.1 Overview

**RIP (RFC 1058 for v1; RFC 2453 for v2)** is the classic, simple **distance-vector IGP**. It's the textbook embodiment of distance vector — and a cautionary tale about its limits.

- **Metric:** hop count. **Maximum = 15 hops; 16 = infinity** (unreachable). This cap is the count-to-infinity fix (§35.4) — and it limits RIP to networks ≤15 hops in diameter.
- **Updates:** broadcasts/multicasts its **entire routing table every 30 seconds** to neighbors (plus triggered updates on change).
- **Transport:** **UDP port 520.**
- **Loop prevention:** split horizon, poison reverse, hold-down timers, triggered updates.
- **Timers:** update (30 s), invalid/expiration (180 s — route marked unreachable if not refreshed), hold-down (180 s), flush (240 s — route removed).

**RIPv1 vs RIPv2:** v1 is **classful** (no subnet mask in updates — can't do VLSM/CIDR) and uses broadcast. **v2** is **classless** (carries the subnet mask → supports VLSM/CIDR), uses **multicast 224.0.0.9**, and adds simple authentication. v2 is the only sensible choice today (and **RIPng**, RFC 2080, handles IPv6).

## 37.2 Honest assessment

- *Strengths:* dead simple to configure and understand, low resource use, fine for small, flat, homogeneous networks.
- *Weaknesses:* **15-hop limit** (unusable in large networks), **slow convergence** (count-to-infinity, 30-s periodic updates), **hop-count metric ignores bandwidth** (§32.2), periodic full-table broadcasts waste bandwidth. Largely obsolete in serious networks, displaced by OSPF — but still taught as the canonical distance-vector protocol and still found in tiny/legacy setups.

---

### Interview Questions — RIP

#### Easy

**Q. What is RIP's maximum hop count and why?**
*Difficulty: Easy · ~1 min*

- *Answer:* 15 hops; 16 means infinity/unreachable. The low cap is RIP's count-to-infinity fix — it bounds how high the "counting" can go, so the pathology terminates in ~16 steps instead of forever. The side effect is that RIP can't be used on networks more than 15 hops in diameter.

#### Medium

**Q. What does RIPv2 add over RIPv1, and why does it matter?**
*Difficulty: Medium · ~2.5 min*

- *Technical:* RIPv2 carries the **subnet mask** in its updates (RIPv1 doesn't), making it **classless** — so it supports **VLSM and CIDR** (Part 4), which RIPv1 cannot (RIPv1 assumes classful default masks, breaking on subnetted networks). RIPv2 also uses **multicast (224.0.0.9)** instead of broadcast (less disruptive to non-RIP hosts) and adds basic authentication. This matters because real networks use VLSM/CIDR for efficient addressing, so RIPv1's classful limitation makes it unusable on them — RIPv2 is the minimum viable RIP for modern addressing.

#### Hard

**Q. RIP sends its entire routing table every 30 seconds. What problems does this cause at scale, and how do triggered updates and the timer scheme partially address convergence?**
*Difficulty: Hard · ~4 min*

- *Technical:* Periodic full-table broadcasts cause: (1) **bandwidth waste** — the whole table is re-sent even when nothing changed, scaling poorly as tables grow; (2) **slow convergence** — by default a change might wait up to 30 s for the next periodic update before propagating, compounded at each hop, so a multi-hop change can take minutes to converge; (3) **synchronization issues** — multiple routers' timers can drift into lockstep, causing update bursts (mitigated by adding random jitter to the timer). **Triggered updates** help by sending an immediate update the moment a route changes (not waiting for the 30-s timer), accelerating the spread of *bad news* in particular. The **timer scheme** — invalid (180 s) marks a stale route unreachable, hold-down ignores contradictory updates during instability, and flush (240 s) finally removes it — works to prevent acting on transient or looping information while convergence settles. But these are patches: the fundamental slowness (periodic vectors + count-to-infinity) is why link-state OSPF, which floods changes instantly and converges in seconds, replaced RIP in large networks.

---

# 38. OSPF — Open Shortest Path First

## 38.1 Overview

**OSPF (OSPFv2: RFC 2328; OSPFv3 for IPv6: RFC 5340)** is the dominant **link-state IGP** — open-standard, scalable, fast-converging.

- **Algorithm:** link-state with **Dijkstra (SPF)**.
- **Metric:** **cost**, derived from link **bandwidth** (higher bandwidth → lower cost), so OSPF prefers fast links (fixing RIP's hop-count flaw).
- **Transport:** runs **directly over IP, protocol number 89** (not TCP/UDP); uses **multicast 224.0.0.5** (all OSPF routers) and **224.0.0.6** (DR/BDR).
- **No hop limit** (unlike RIP); scales to large networks.

## 38.2 Hierarchy: areas

OSPF's scalability trick is **areas** — subdividing a large AS into smaller link-state domains so routers only need the full LSDB *for their own area*, not the whole AS. **Area 0 is the backbone**; all other areas must connect to it. This bounds the size of any single Dijkstra computation and limits flooding scope.

Router roles: **Internal** (all interfaces in one area), **Area Border Router (ABR)** (connects an area to the backbone), **Backbone router** (in area 0), **Autonomous System Boundary Router (ASBR)** (connects OSPF to another routing domain, e.g., redistributing BGP).

## 38.3 Neighbor relationships and DR/BDR

OSPF routers discover each other with **Hello** packets and form **adjacencies**. On a multi-access network (like an Ethernet LAN with many routers), forming a full mesh of adjacencies would mean `n(n−1)/2` relationships (the mesh explosion from Part 1) and `O(n²)` LSA flooding. OSPF solves this by electing a **Designated Router (DR)** and **Backup DR (BDR)**: all routers form adjacencies *only with the DR/BDR*, which then relays LSAs — reducing adjacencies from `O(n²)` to `O(n)`. (Election is by priority, then highest Router ID.)

## 38.4 Operation summary

1. Routers exchange **Hello** packets, discover neighbors, elect DR/BDR on multi-access links.
2. Routers exchange **LSAs (Link State Advertisements)** describing their links, building a synchronized **LSDB** within the area.
3. Each router runs **Dijkstra** on the LSDB to build its shortest-path tree and routing table.
4. On any topology change, the affected router floods an updated LSA; routers recompute — **fast convergence**.

## 38.5 Assessment

- *Strengths:* fast convergence, no count-to-infinity, scalable via areas, bandwidth-aware metric, open standard (multi-vendor), supports VLSM/CIDR and equal-cost multipath (ECMP).
- *Weaknesses:* more complex to configure and troubleshoot, higher memory/CPU (full LSDB + Dijkstra), area design requires planning. The standard choice for enterprise/ISP interior routing.

---

### Interview Questions — OSPF

#### Easy

**Q. What algorithm and metric does OSPF use?**
*Difficulty: Easy · ~1 min*

- *Answer:* OSPF is a link-state protocol using **Dijkstra's shortest-path-first algorithm**, with a **cost metric derived from link bandwidth** (faster links get lower cost), so it prefers high-bandwidth paths — unlike RIP's bandwidth-blind hop count.

#### Medium

**Q. Why does OSPF elect a Designated Router on multi-access networks?**
*Difficulty: Medium · ~3 min*

- *Technical:* On a shared multi-access segment (e.g., an Ethernet with *n* OSPF routers), having every router form a full adjacency and flood LSAs to every other router would create `n(n−1)/2` adjacencies and `O(n²)` flooding traffic — wasteful and unscalable. OSPF elects a **Designated Router (DR)** (and a **Backup DR** for redundancy): all routers form adjacencies *only with the DR/BDR* and send their LSAs to the DR, which then distributes them to everyone. This cuts adjacencies and flooding to `O(n)`, dramatically reducing overhead on the segment. The DR thus acts as a central relay point for LSA synchronization on that link.

#### Hard

**Q. How do OSPF areas improve scalability, and what is the role of Area 0?**
*Difficulty: Hard · ~5 min*

- *Technical:* Without areas, every OSPF router in the AS would store the **entire AS's LSDB** and re-run Dijkstra over the whole topology on any change anywhere — memory, CPU, and flooding all grow with total network size, limiting scale. **Areas** partition the AS into smaller link-state domains: a router maintains the **detailed LSDB only for its own area** and runs Dijkstra over just that area's topology; changes inside an area flood only within that area. Inter-area routes are exchanged as **summarized** information by **Area Border Routers (ABRs)** rather than full topology, so a router sees neighboring areas as compact summaries, not detailed maps. This bounds each router's LSDB size and computation to its area and confines flooding scope — the key to OSPF scaling to large networks. **Area 0 (the backbone)** is mandatory and central: all other areas must connect to Area 0, and inter-area traffic transits through it (ABRs sit between Area 0 and their non-backbone areas). This hub-and-spoke area topology prevents inter-area routing loops and ensures a consistent, loop-free path between any two areas — at the cost of requiring careful design (every area touching the backbone, sometimes via virtual links when physical adjacency to Area 0 isn't possible). The hierarchy mirrors the IGP/EGP split's logic (§32) one level down: summarize and hide detail to scale.

---

# 39. BGP — Border Gateway Protocol

## 39.1 The protocol that holds the Internet together

**BGP (BGP-4: RFC 4271)** is the Internet's **inter-AS (exterior) routing protocol** — the single EGP that routes between the ~75,000 Autonomous Systems making up the global Internet. If OSPF/RIP answer "how do I cross my own network?", BGP answers "how do I reach a network owned by someone else, somewhere on Earth?" It is arguably the most consequential protocol on the Internet — and one of the most fragile.

- **Type:** **path-vector** protocol — it advertises the **entire AS path** to a destination (the sequence of ASes a route traverses), not just a distance.
- **Transport:** runs over **TCP, port 179** (reliable delivery — BGP needs guaranteed, ordered updates between peers, so it offloads reliability to TCP rather than reinventing it).
- **eBGP** runs *between* ASes; **iBGP** runs *within* an AS to carry external routes between its border routers.

## 39.2 Why path vector, and why policy over shortest-path

BGP carries the full AS path for two reasons:
1. **Loop prevention:** before accepting a route, an AS checks whether *its own AS number already appears* in the AS path. If so, accepting would create a loop, so it rejects the route. This is the path-vector analogue of TTL/split-horizon — and it's airtight (no count-to-infinity), because the full path is visible.
2. **Policy:** BGP does **not** pick the shortest path. It picks the **most preferred** path according to *business policy* (§32.3) — encoded in **path attributes**:
   - **AS_PATH** — the list of ASes; shorter is generally preferred (a rough distance proxy) *but easily overridden by policy*.
   - **LOCAL_PREF** — an AS's internal preference for an exit (highest wins; used to prefer cheap links).
   - **MED (Multi-Exit Discriminator)** — a hint to a neighbor AS about which entry point to prefer.
   - **NEXT_HOP**, **ORIGIN**, **communities** — further control.

> **Why policy matters more than distance (the BGP essence):** ASes are *competing businesses* with money at stake. An ISP prefers to send traffic over **free peering links** or its **own backbone** rather than **paid transit**, even if the paid path is shorter. BGP's path attributes exist precisely to encode "prefer the route that costs me less / serves my customers / honors my contracts" — business logic, not graph distance. This is why BGP is called **policy-based routing**, and why the Internet's actual paths are shaped by commercial relationships (customer/provider/peer), not geography or hop count.

## 39.3 BGP's fragility — and why it matters

BGP's design assumes **trust between peers** — an AS generally believes the routes its neighbors advertise. This makes it powerful but dangerous:
- **Route leaks / hijacks:** if an AS advertises a prefix it doesn't own (accidentally or maliciously), neighbors may believe it and **misroute traffic** to the wrong place. Famous incidents: in **2008, Pakistan Telecom** accidentally advertised a more-specific YouTube prefix while trying to block it domestically, and the bogus route leaked globally — taking YouTube offline worldwide for hours via longest-prefix match (Part 4!) preferring the hijacked specific route. Similar large-scale leaks recur periodically.
- **Slow convergence:** with ~1 million routes and policy complexity, BGP can take minutes to converge after major changes, with transient instability ("route flap").
- **Mitigations:** **RPKI (Resource Public Key Infrastructure)** cryptographically validates which AS owns a prefix; route filtering; **BGPsec** (path validation, not widely deployed). Security here is an active, unfinished area (§Open questions).

## 39.4 BGP vs IGPs

| Property | IGP (OSPF/RIP) | BGP |
|---|---|---|
| Scope | Within an AS | Between ASes |
| Goal | Shortest/fastest path | **Policy** (business) |
| Type | Link-state / distance-vector | **Path-vector** |
| Transport | IP (OSPF), UDP (RIP) | **TCP 179** |
| Loop prevention | Dijkstra map / split horizon | **AS_PATH inspection** |
| Table size | Hundreds–thousands | **~1 million routes** |
| Convergence | Seconds | Seconds–minutes |

---

### Interview Questions — BGP

#### Easy

**Q. What kind of routing protocol is BGP, and what does it route between?**
*Difficulty: Easy · ~1 min*

- *Answer:* BGP is a **path-vector**, **exterior gateway protocol (EGP)** that routes between **Autonomous Systems** — it's the protocol that connects the independent networks making up the global Internet. It runs over TCP port 179.

#### Medium

**Q. How does BGP prevent routing loops, and why is this method immune to count-to-infinity?**
*Difficulty: Medium · ~3 min*

- *Technical:* BGP carries the **full AS_PATH** (the ordered list of ASes a route has traversed) with every advertisement. Before accepting or propagating a route, an AS checks whether **its own AS number already appears** in the AS_PATH; if it does, accepting the route would form a loop, so the AS rejects it. Because the *entire path* is explicit and visible, loops are detected definitively in one step — there's no incremental "counting" of distances and no ambiguity about whether a path secretly returns through oneself (the root cause of distance-vector's count-to-infinity, §35). The path-vector approach gets distance-vector's decentralized simplicity while gaining link-state-like loop immunity, by advertising paths instead of mere distances.

#### Hard

**Q. Why does BGP choose paths by policy rather than shortest distance, and what real-world failure does this trust model enable?**
*Difficulty: Hard · ~5 min*

- *Technical:* BGP connects **competing commercial entities** (ISPs, content providers), and the "best" path between them is governed by **money and contracts**, not graph distance. An AS prefers routes that minimize its cost and honor its business relationships: send traffic to *customers* (who pay it), then over *settlement-free peering* (free), and only over *paid transit* (costs money) as a last resort — even when a costlier path is fewer hops. BGP encodes this with **path attributes** (LOCAL_PREF for preferred exits, AS_PATH length as a tiebreaker, MED, communities), letting each AS implement "prefer cheap/contractual paths." So BGP is **policy-based routing** — the Internet's physical paths reflect its commercial structure (customer–provider–peer hierarchy), not geography. **The failure this enables:** BGP's trust model assumes ASes advertise only prefixes they legitimately own. When an AS advertises someone else's prefix — by error or attack (a **route hijack**) — neighbors typically *believe* it, and traffic for the victim's network is **misrouted** to the attacker (or blackholed). The 2008 Pakistan Telecom/YouTube incident is canonical: a more-specific bogus prefix leaked globally and, by longest-prefix match (Part 4), was *preferred* over YouTube's legitimate less-specific route, knocking YouTube offline worldwide. The combination of *implicit trust* + *policy flexibility* + *longest-prefix preference* makes BGP both the glue of the Internet and one of its softest security targets — which is why RPKI/route-origin validation is an active deployment effort. A strong answer connects all three: policy (why BGP is the way it is), trust (the vulnerability), and LPM (why a hijack with a more-specific prefix wins).

---

# Part 5 Numericals & Dry Runs

### N1. Distance-vector update
*Router X has neighbors Y (cost 2) and Z (cost 7). Y advertises distance 3 to destination D; Z advertises distance 1 to D. What does X compute for D, and via whom?*
- `D_X(D) = min(c(X,Y)+3, c(X,Z)+1) = min(2+3, 7+1) = min(5, 8) = 5` via **Y**.

### N2. Count-to-infinity bound
*In a RIP network, after a failure triggers count-to-infinity, how many increments before it terminates, and why?*
- It terminates when the metric reaches **16 (infinity)**. Since each round increments the hop count by ~1, it takes on the order of ~16 update cycles to declare the destination unreachable — RIP's cap is precisely what bounds this (vs. unbounded in pure distance vector).

### N3. Dijkstra (compute)
*Edges from S: S-A=2, S-B=5, A-B=1, A-C=7, B-C=3. Shortest S→C?*
- Settle S(0) → A=2(S), B=5(S). Settle A(2) → B=min(5,2+1=3)=3(A), C=2+7=9(A). Settle B(3) → C=min(9,3+3=6)=6(B). Settle C(6). **S→C = 6** via **S–A–B–C**.

### N4. OSPF cost from bandwidth
*OSPF default reference bandwidth is 100 Mbps; cost = reference / interface bandwidth. Cost of a 10 Mbps link? A 100 Mbps link? A 1 Gbps link?*
- 10 Mbps → 100/10 = **10**. 100 Mbps → 100/100 = **1**. 1 Gbps → 100/1000 = 0.1 → rounded up to **1** (minimum cost 1). *Note:* this is why the reference bandwidth must be *raised* on modern networks (e.g., to 100 Gbps) so gigabit and 10-gigabit links get distinct costs — otherwise they all collapse to cost 1.

### N5. Adjacency reduction with DR
*15 OSPF routers on one Ethernet segment. Full-mesh adjacencies vs DR/BDR model?*
- Full mesh = `15×14/2 = 105` adjacencies. With DR/BDR, each of the 13 non-DR/BDR routers adjacent to DR and BDR = `13×2 + 1 (DR-BDR) = 27` adjacencies. The DR model reduces `O(n²)` to roughly `O(n)`.

---

# Part 5 Cheat Sheet

## Algorithm essentials
- **Bellman-Ford (distance vector):** `D_x(y) = min_v { c(x,v) + D_v(y) }`. `O(VE)`. Handles negative weights; distributed. Suffers **count-to-infinity**.
- **Dijkstra (link state):** greedily settle nearest node, relax edges. `O(V²)` or `O((V+E)log V)`. Non-negative weights only. **No loop problem.**

## Family comparison
| | Distance Vector | Link State |
|---|---|---|
| Knows | neighbors' distances | full topology |
| Shares | whole table, to neighbors | link states, flooded to all |
| Convergence | slow (count-to-∞) | fast |
| Example | RIP | OSPF |

## Protocol facts
- **RIP:** DV, hop-count metric, max **15 (16=∞)**, UDP **520**, 30-s updates, v2 is classless. Fixes: split horizon, poison reverse, hold-down, triggered updates.
- **OSPF:** LS, Dijkstra, **bandwidth cost**, IP proto **89**, multicast **224.0.0.5/.6**, **areas** (Area 0 = backbone), **DR/BDR** on multi-access. No hop limit.
- **BGP:** path-vector EGP, **TCP 179**, **AS_PATH** for loop prevention + policy, ~1M routes. **Policy > shortest path.** eBGP (between AS) / iBGP (within).
- **IGP vs EGP:** IGP (RIP/OSPF) inside an AS, shortest path; EGP (BGP) between ASes, policy.

## Facts students forget
- Count-to-infinity is **bad-news-travels-slow**; split horizon fixes only 2-node loops.
- Link state floods **link states** (not routes); each router runs Dijkstra **independently**.
- BGP prevents loops by **AS_PATH inspection**, not TTL — and is immune to count-to-infinity.
- OSPF runs **directly over IP (proto 89)**; BGP over **TCP 179**; RIP over **UDP 520**.
- A BGP hijack with a **more-specific prefix** beats the legitimate route via **longest-prefix match** (Part 4) — the YouTube/Pakistan 2008 mechanism.

---

# Part 5 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 5 (routing algorithms: distance vector, link state, count-to-infinity, hierarchical routing).
- Kurose & Ross — Ch. 5 (the control plane: Bellman-Ford, Dijkstra, OSPF, BGP) — best for the algorithm/protocol connection and BGP policy intuition.
- Peterson & Davie, *Computer Networks: A Systems Approach* — strong on routing internals and convergence.

**Primary sources / standards**
- **RFC 1058 / 2453** (RIP v1/v2), **RFC 2080** (RIPng). **RFC 2328** (OSPFv2), **RFC 5340** (OSPFv3). **RFC 4271** (BGP-4), **RFC 6811** (RPKI origin validation).
- Dijkstra, E. W., "A Note on Two Problems in Connexion with Graphs," *Numerische Mathematik*, 1959 — the original Dijkstra paper.
- Bellman, R., "On a Routing Problem," 1958; Ford & Fulkerson (the Bellman-Ford lineage).

**Tools & practice**
- Cisco: `show ip route`, `show ip ospf neighbor`, `show ip bgp`. Linux: `ip route`, FRRouting / BIRD (run real OSPF/BGP in a lab). GNS3 / Cisco Packet Tracer for topology simulation.
- BGP looking glasses and the RIPE/RouteViews data for observing the real global routing table.

**Lectures**
- Stanford CS144 (routing); MIT 6.829 (advanced routing, BGP); NPTEL *Computer Networks* (distance-vector/link-state numericals aligned to GATE).

---

> **End of Part 5.** You now have the full routing story — the routing/forwarding split completed, the two algorithm families grounded in Bellman-Ford and Dijkstra dry runs, the count-to-infinity pathology and its fixes, and the three protocols that run real networks (RIP, OSPF, BGP), including why the Internet's paths follow money rather than distance. The Dijkstra/Bellman-Ford dry runs and the count-to-infinity walk-through are the highest-yield items; the BGP policy + hijack reasoning is the deepest interview material.
>
> **Next in sequence: Part 6 — Helper Protocols (ICMP, ARP, RARP, DHCP, NAT).** These are the "glue" protocols that make IP actually work day-to-day: how a host finds a MAC address for an IP (ARP), how it gets an IP in the first place (DHCP), how errors and diagnostics flow (ICMP — the engine behind `ping` and `traceroute`), and how the world coped with IPv4 exhaustion in practice (NAT). Say "continue" and I'll build it.
