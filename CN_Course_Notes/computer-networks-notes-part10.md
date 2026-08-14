# Computer Networks — Complete Course Notes

## Continuation (Part 10) — Network Devices & Middleboxes

> **This is Part 10 of the multi-part build.** Throughout the course, hardware kept appearing in passing — hubs and switches arbitrating Ethernet (Part 3), routers running Dijkstra and BGP (Parts 4–5), NAT boxes and firewalls bending the end-to-end principle (Parts 6, 9). This part **consolidates every device into one coherent picture**, and the organizing principle is the single most useful idea for *categorizing* networking hardware: **the OSI layer a device operates at** (Part 1). A device's layer determines what information it can see and act on — a Layer-1 device sees only signals, a Layer-2 device sees MAC addresses, a Layer-3 device sees IP addresses, a Layer-7 device sees application content. *"What layer does it work at?"* answers almost every question about what a device can and can't do.
>
> The part then turns to the **middleboxes** that shape modern traffic — load balancers, proxies, and CDNs — which exist to solve the scaling and latency problems earlier parts raised: the client-server bottleneck (Part 8) and, above all, the **latency floor set by the speed of light** (Part 1's New-York-to-London ~28 ms, which Part 4 said CDNs address by "moving content closer"). This part finally explains *how*.

---

## Contents (Part 10)

- [75. Devices by OSI Layer — the master view](#75-devices-by-osi-layer--the-master-view)
- [76. Repeaters (Layer 1)](#76-repeaters-layer-1)
- [77. Hubs (Layer 1)](#77-hubs-layer-1)
- [78. Bridges (Layer 2)](#78-bridges-layer-2)
- [79. Switches (Layer 2)](#79-switches-layer-2)
- [80. Routers (Layer 3)](#80-routers-layer-3)
- [81. Gateways (Layer 4–7)](#81-gateways-layer-47)
- [82. Modems (Layer 1)](#82-modems-layer-1)
- [83. Load Balancers](#83-load-balancers)
- [84. Proxy Servers](#84-proxy-servers)
- [85. CDN — Content Delivery Networks](#85-cdn--content-delivery-networks)
- [Part 10 Cheat Sheet](#part-10-cheat-sheet)
- [Part 10 Further Reading](#part-10-further-reading)

---

# 75. Devices by OSI Layer — the master view

## 75.1 The organizing principle

The defining question for any networking device is **"what layer does it operate at?"** — because the layer dictates *what information the device can read and act upon*, which in turn dictates its capabilities and limits. A device can only make decisions based on the headers of the layers it understands.

| OSI Layer | Devices | Acts on | Key capability |
|---|---|---|---|
| **1 — Physical** | Repeater, Hub, Modem, NIC (PHY), cable | Bits/signals | Regenerate/transmit signals — *no* addressing |
| **2 — Data Link** | Bridge, **Switch**, Wireless AP, NIC | **MAC** addresses, frames | Forward by MAC; separate collision domains |
| **3 — Network** | **Router**, Layer-3 switch | **IP** addresses, packets | Forward by IP; separate broadcast domains; route between networks |
| **4–7 — Transport–App** | Gateway, **Load balancer**, **Proxy**, Firewall, **CDN** | Ports, sessions, app data | Translate protocols, distribute load, cache, inspect content |

> **The single most important consequence (and a constant exam/interview theme):** as you climb the layers, devices gain *intelligence* (they understand more) but cost more *processing* (they do more work per packet). A hub blindly repeats bits at wire speed (Layer 1, dumb, fast); a router examines IP headers and consults routing tables (Layer 3, smart, more work); a Layer-7 load balancer parses HTTP (smartest, most work). **More layers seen = more decisions possible = more processing cost.** This trade-off explains the whole device hierarchy.

## 75.2 Collision domains and broadcast domains (the unifying lens from Part 3)

Two questions sort the Layer-1/2/3 devices cleanly (Part 3, §22.3):
- **Does it separate collision domains?** (Limits where Ethernet collisions can occur.)
- **Does it separate broadcast domains?** (Limits where broadcasts/floods propagate.)

| Device | Separates collision domains? | Separates broadcast domains? |
|---|---|---|
| Repeater / Hub | **No** (one shared domain) | No |
| Bridge / Switch | **Yes** (per port) | No (one broadcast domain; VLANs subdivide) |
| Router | Yes | **Yes** (broadcasts don't cross routers) |

This table alone answers a huge fraction of device questions, and the "**a router separates both, a switch separates only collision, a hub separates neither**" hierarchy is worth memorizing cold.

---

# 76. Repeaters (Layer 1)

## 76.1 Purpose

A **repeater** is the simplest networking device: it **regenerates and retransmits a signal** to extend the distance it can travel. As a signal propagates through a medium, it **attenuates** (weakens) and accumulates noise (Part 2) — beyond a maximum distance it becomes unrecoverable. A repeater receives the degrading signal, **cleans/regenerates it to its original strength and shape**, and retransmits — extending the network's physical reach.

- **Operates at:** Layer 1 (signals only). It has **no understanding** of frames, MAC addresses, or anything above — it's a pure signal booster.
- **Regeneration vs amplification:** a true digital repeater *regenerates* the clean bits (reconstructs 1s and 0s, removing accumulated noise), which is better than a mere analog *amplifier* that would boost the noise along with the signal.
- *Limitation:* repeaters extend distance but do *nothing* for collisions or congestion — they just relay everything (including collisions) further. They don't segment the network in any way.

---

### Interview Question — Repeaters

#### Easy

**Q. What does a repeater do and at what layer?**
*Difficulty: Easy · ~1 min*

- *Answer:* A repeater operates at **Layer 1 (physical)** and regenerates a weakening signal to extend the network's distance, combating attenuation. It cleans and retransmits the bits but has no concept of addresses or frames — it can't filter, forward selectively, or segment traffic; it just boosts the signal so it can travel further.

---

# 77. Hubs (Layer 1)

## 77.1 Multiport repeater — and why it's obsolete

A **hub** is essentially a **multiport repeater**: any signal arriving on one port is regenerated and **broadcast out *all* other ports**, indiscriminately. It operates at **Layer 1** — it doesn't read MAC addresses, doesn't know who should receive a frame, and just floods everything everywhere.

Consequences (all from Part 3):
- **One collision domain** — since every port sees every transmission, two devices transmitting at once collide; all ports share one collision domain, so performance degrades badly under load (CSMA/CD, Part 3, §21).
- **One broadcast domain** — everything is broadcast anyway.
- **Half-duplex** — devices take turns (collisions force this).
- **Physically a star, logically a bus** (Part 1, §5) — wired as a star (all devices to the central hub) but behaving as a shared bus.
- **Security risk** — every device receives every frame, so any host can sniff all traffic.

Hubs are **obsolete**, entirely replaced by switches, which forward selectively. They're studied mainly to understand *why* switches are better.

## 77.2 Hub vs Switch

| Property | Hub (L1) | Switch (L2) |
|---|---|---|
| Forwarding | Broadcasts to all ports | Selectively, by MAC address |
| Collision domains | One (shared) | One per port |
| Duplex | Half | Full |
| Intelligence | None (signal repeater) | MAC learning/forwarding |
| Performance | Degrades under load | Scales well |
| Security | All hosts see all traffic | Traffic isolated per port |

---

### Interview Question — Hubs

#### Medium

**Q. Why did switches completely replace hubs?**
*Difficulty: Medium · ~3 min*

- *Technical:* A hub is a Layer-1 multiport repeater that broadcasts every incoming signal to all ports, so (1) all devices share **one collision domain** — under load, collisions multiply and throughput collapses (CSMA/CD forces retransmissions); (2) it's **half-duplex** (devices must take turns); (3) it offers **no traffic isolation** — every host receives (and can sniff) every frame, a security problem; (4) it wastes bandwidth flooding frames to ports that don't need them. A **switch** operates at Layer 2: it learns which MAC address is on which port and forwards each frame *only* to the destination's port. This gives **each port its own collision domain** (eliminating contention), enables **full-duplex** (simultaneous send/receive, doubling effective throughput), **isolates traffic** (a frame goes only where it belongs, improving security and efficiency), and **scales** with the number of ports. The switch does more work per frame (reading MAC addresses, table lookups) but the gains in performance, security, and scalability are decisive — and modern switch hardware does this at line rate. So switches dominate utterly, and hubs survive only as a teaching contrast.

---

# 78. Bridges (Layer 2)

## 78.1 The switch's ancestor

A **bridge** connects two (or a few) LAN segments at **Layer 2**, forwarding frames between them based on **MAC addresses**. It learns which MACs are on which side (Part 3's transparent bridging — source-address learning), and **filters**: a frame destined for a host on the *same* segment isn't forwarded across (keeping local traffic local), while a frame for the *other* segment is.

- **Operates at:** Layer 2 (reads MAC addresses).
- **Separates collision domains** — each segment is its own collision domain, so a collision on one side doesn't affect the other (a key improvement over a hub/repeater).
- **One broadcast domain** — broadcasts still cross the bridge.
- **Uses STP** to prevent loops when multiple bridges create redundant paths (Part 3, §22.4).

> **Bridge vs Switch — the relationship:** a **switch is essentially a multiport bridge** implemented in hardware. A traditional bridge had 2 (or few) ports and forwarded in software; a switch has many ports and forwards in dedicated hardware (ASICs) at line rate. Conceptually they do the same thing (Layer-2 forwarding by MAC with learning); practically, "bridge" is the historical/conceptual term and "switch" is the modern high-port-count hardware realization. Bridges as standalone devices are largely obsolete, replaced by switches — but the *bridging concept* (and STP) lives on in every switch.

---

### Interview Question — Bridges

#### Medium

**Q. What is the relationship between a bridge and a switch?**
*Difficulty: Medium · ~2.5 min*

- *Technical:* They perform the same fundamental function — **Layer-2 forwarding based on MAC addresses, with source-address learning** — so conceptually a **switch is a multiport bridge**. The differences are practical: a traditional **bridge** had few ports (typically 2) and made forwarding decisions in **software**, used to connect a small number of LAN segments and segment collision domains. A **switch** has many ports and performs forwarding in **dedicated hardware (ASICs)** at wire speed, making it fast enough to give every device its own port (and thus its own collision domain and full-duplex link). Both learn MAC-to-port mappings, both forward selectively and flood unknowns, and both run STP to prevent loops. So "bridge" is the older/conceptual term for the function, and "switch" is the modern, high-density, hardware-accelerated implementation that made the function ubiquitous — bridges as separate devices have effectively been absorbed into switches.

---

# 79. Switches (Layer 2)

## 79.1 Recap and what's new

Switches were covered in depth in Part 3 (§22.3) — MAC learning, forwarding, flooding, collision-domain separation, STP. Here we add the points specific to the device taxonomy:

- **Forwarding methods:**
  - **Store-and-forward:** the switch receives the *entire* frame, checks its CRC for errors, *then* forwards. Catches corrupt frames (won't propagate them) but adds latency (must buffer the whole frame). The common, safe default.
  - **Cut-through:** the switch starts forwarding as soon as it reads the *destination MAC* (the first few bytes), before the rest arrives. **Lower latency**, but it forwards corrupt frames (it doesn't wait to check the CRC). Used where latency is critical.
- **Layer-3 switches:** a switch with *added routing* capability — it can forward by IP (Layer 3) at hardware speed, blurring the switch/router line. Used in large LANs to route between VLANs at wire speed (faster than a traditional router for inter-VLAN traffic). The existence of "Layer-3 switches" is exactly why the OSI vocabulary (Part 1, §9) is more precise than the four-layer TCP/IP model for describing devices.
- **VLANs (Virtual LANs):** a switch can be logically partitioned into multiple **broadcast domains** (VLANs), so groups of ports behave as separate networks even on one physical switch — the way a switch *can* separate broadcast domains despite being a Layer-2 device. Inter-VLAN traffic requires Layer-3 routing.

---

### Interview Question — Switches

#### Hard

**Q. Compare store-and-forward and cut-through switching, and explain when each is appropriate.**
*Difficulty: Hard · ~4 min*

- *Technical:* **Store-and-forward** buffers the *entire* incoming frame before forwarding, which lets the switch (1) verify the frame's **CRC** and discard corrupted frames (so errors don't propagate), and (2) support speed/media mismatches between ports (buffering bridges differing rates). The cost is **latency** — the switch must wait for the whole frame to arrive before sending any of it, so larger frames add proportionally more delay. **Cut-through** begins forwarding as soon as it has read the **destination MAC address** (the first 6 bytes after the preamble), without waiting for the rest of the frame — dramatically **lower latency** (it forwards while still receiving). The downside: it **cannot check the CRC** (the frame isn't fully received when forwarding starts), so it **propagates corrupt frames and runt/collision fragments**, wasting downstream bandwidth on garbage. **When to use which:** store-and-forward is the **safe default** for general networks where error-checking and reliability matter more than microseconds of latency, and it's required when bridging different speeds. **Cut-through** suits **ultra-low-latency environments** like high-frequency trading networks, HPC clusters, or storage fabrics, where every microsecond counts and the link error rate is low enough that propagating the occasional corrupt frame (which the *endpoint's* checks will catch and retransmit anyway) is an acceptable trade for the latency win. Some switches use **adaptive cut-through**, switching to store-and-forward automatically when they detect a high error rate on a port — getting low latency normally but error-containment when needed. The decision is fundamentally **latency vs error-containment**.

---

# 80. Routers (Layer 3)

## 80.1 Recap and device-taxonomy points

Routers are the subject of Parts 4–5 (IP forwarding, longest-prefix match, routing protocols). For the taxonomy:

- **Operates at:** Layer 3 — forwards **packets** based on **IP addresses**, consulting a **routing table** built by routing protocols (Part 5).
- **Separates *both* collision and broadcast domains** — uniquely. Broadcasts do *not* cross a router (a defining property — it's why broadcast traffic doesn't flood the entire Internet, Part 3 §22.3). This makes the router the **boundary between networks**.
- **The per-hop work** (recap from Part 4/6's "life of a packet"): de-encapsulate the frame, read the destination IP, look up the next hop (LPM), **decrement TTL**, recompute the IP header checksum, **re-encapsulate** in a new frame with the next hop's MAC (resolved via ARP), and forward. The IP stays constant end-to-end; the MAC changes every hop (Part 1).
- **Integrated functions:** modern routers (especially home/edge routers) bundle NAT (Part 6), firewall (Part 9), DHCP server (Part 6), and a switch + wireless AP — but these are *distinct functions* layered onto the core routing role.

## 80.2 Switch vs Router

| Property | Switch (L2) | Router (L3) |
|---|---|---|
| Layer | 2 (Data Link) | 3 (Network) |
| Forwards by | MAC address | IP address |
| Domain separation | Collision only | **Collision + broadcast** |
| Scope | Within one network/LAN | **Between** networks |
| Table | MAC address table | Routing table |
| Speed | Faster (simpler decision) | More work per packet |
| Crosses broadcasts? | Yes (within broadcast domain) | **No** |

---

### Interview Question — Routers

#### Medium

**Q. Why don't broadcasts cross routers, and why is that important?**
*Difficulty: Medium · ~3 min*

- *Technical:* A broadcast frame (destination MAC `FF:FF:FF:FF:FF:FF`, or a subnet broadcast IP) is, by definition, meant for *all hosts on the local network*. A router operates at Layer 3 and forwards based on **IP destination addresses to specific next hops** — it does not forward Layer-2 broadcasts, and it treats each connected network as a **separate broadcast domain**. This is **important** because broadcasts are how many local protocols work (ARP, DHCP discovery — Parts 6) and they scale terribly: every broadcast must be processed by *every* host in the broadcast domain. If broadcasts crossed routers, a single ARP request would propagate across the *entire Internet*, and every device on Earth would be interrupted to process it — an instant, catastrophic broadcast storm. By **bounding broadcast domains at routers**, the network confines broadcast traffic to a small local scope, keeping it manageable. This containment is precisely why we use routers (and subnets, Part 4) to segment large networks — smaller broadcast domains mean less broadcast overhead per host — and it's the structural reason the Internet can scale to billions of devices without drowning in broadcasts. (DHCP works across subnets only because of explicit **relay agents** that forward its broadcasts as unicast — Part 6 — the exception that proves the rule.)

---

# 81. Gateways (Layer 4–7)

## 81.1 Protocol translators

A **gateway** is the most general connecting device: it joins **fundamentally dissimilar networks or protocols** and **translates between them**, often operating at the higher layers (up to Layer 7). Where a router forwards IP packets between IP networks (same protocol, just different networks), a gateway can **convert one protocol family to another** — e.g., connecting a TCP/IP network to a legacy SNA network, translating between email protocols, or bridging VoIP to the traditional phone system.

- **Operates at:** typically Layers 4–7 (it may need to understand and rewrite application-level data to translate).
- **Examples:** **VoIP gateway** (IP telephony ↔ PSTN), **email gateway** (between mail systems/protocols), **API gateway** (front-ends microservices, translating/routing API calls), **IoT gateway** (Zigbee/Bluetooth ↔ IP — Part 3).

> **The terminology overlap to clear up (a guaranteed viva confusion):** "**default gateway**" — the address a host sends packets to when the destination is off its subnet (Part 4/6) — is almost always just a **router**. So "gateway" is used in two senses: (1) the *general* sense of a protocol-translating device (Layers 4–7), and (2) the *specific* common usage "default gateway" = the router that connects your subnet to the rest of the world. A **router is a specific type of gateway** (one that routes IP between IP networks without protocol translation); a general gateway does more (translates between *different* protocols). When someone says "the gateway" on a home network, they mean the router.

## 81.2 Router vs Gateway

| Property | Router | Gateway (general) |
|---|---|---|
| Layer | 3 | Up to 7 |
| Function | Forward IP between IP networks | **Translate** between dissimilar protocols |
| Protocol conversion | No (same protocol) | **Yes** |
| Example | Inter-network IP routing | VoIP↔PSTN, protocol translators |
| Relationship | A router is a *kind of* gateway | More general |

---

### Interview Question — Gateways

#### Medium

**Q. How does a gateway differ from a router, and why is "default gateway" confusing terminology?**
*Difficulty: Medium · ~3 min*

- *Technical:* A **router** forwards IP packets *between IP networks* — same protocol on both sides, just different networks; it operates at Layer 3 and does no protocol translation. A **gateway** (in the general sense) connects **fundamentally different networks or protocols** and **translates between them**, often working up to Layer 7 — e.g., converting between IP telephony and the traditional phone network (VoIP gateway), or between different email systems. So a gateway is the more general concept, and a **router is a specific kind of gateway** (one specialized for routing IP without translation). The terminology is confusing because "**default gateway**" — the device a host sends off-subnet traffic to — is, in practice, almost always *just a router* (it routes your packets out of your subnet; it doesn't translate protocols). So "gateway" gets used both for the general protocol-translating device *and* as a synonym for "the router that's my exit point." When you configure a "default gateway" on your computer, you're specifying your local router's IP. The clean way to say it: every router can serve as a default gateway, but a general gateway does protocol translation that a plain router does not.

---

# 82. Modems (Layer 1)

## 82.1 Modulator-Demodulator

A **modem** converts between **digital signals** (your computer's data) and the **analog/modulated signals** that some transmission media carry — the name is **mod**ulator-**dem**odulator, directly applying Part 2's modulation concepts. Outgoing: it **modulates** digital data onto an analog carrier (or RF signal) suited to the medium; incoming: it **demodulates** back to digital.

- **Operates at:** Layer 1 (physical signal conversion).
- **Types:** **dial-up modem** (digital ↔ audio tones over the phone line — the classic screeching), **DSL modem** (digital ↔ high-frequency signals over phone lines), **cable modem** (digital ↔ RF over coaxial cable, DOCSIS — Part 2), **fiber ONT** (technically an optical-network terminal, the fiber analogue). It's how your home connects to the ISP's infrastructure, which often uses media (phone/cable/RF) that can't carry raw digital baseband over distance.

> **Modem vs router (a common home-networking confusion):** the **modem** connects your home to the *ISP* (digital↔analog conversion to use the access medium); the **router** connects your home *devices* to each other and shares the single connection (NAT, DHCP, switching, Wi-Fi). A "home gateway" box often **combines both** modem and router in one unit, which is why people conflate them — but functionally they're distinct: modem = ISP link (Layer 1 conversion), router = your network's brain (Layer 3 + extras).

---

### Interview Question — Modems

#### Easy

**Q. What does a modem do and what does its name mean?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* A modem (**mod**ulator-**dem**odulator) operates at Layer 1 and converts between the digital signals your devices use and the analog/RF signals that the access medium (phone line, coaxial cable) carries — modulating digital data onto a carrier to send, and demodulating received signals back to digital. It's what connects your home to the ISP over media that can't carry raw digital baseband over distance (DSL, cable, dial-up). Distinct from a router, though home "gateway" boxes combine both.

---

# 83. Load Balancers

## 83.1 Solving the server bottleneck

Part 8 noted the client-server model's weakness: the server is a bottleneck and single point of failure. A **load balancer** solves this by **distributing incoming requests across multiple backend servers**, so no single server is overwhelmed and the failure of one doesn't take down the service. It presents a *single* address to clients while fanning out work behind the scenes — the foundation of scalable, highly-available web services.

Benefits: **scalability** (add servers to handle more load), **high availability** (route around failed servers via health checks), and **performance** (no server overloaded).

## 83.2 Layer 4 vs Layer 7 load balancing

The layer determines what the load balancer can see and decide on — the §75 principle again:

- **Layer 4 (transport) load balancing:** routes based on **IP address and port** only. It doesn't look inside the packets, so it's **fast and protocol-agnostic** (works for any TCP/UDP traffic), but it **can't make content-based decisions**.
- **Layer 7 (application) load balancing:** inspects the **application content** (HTTP headers, URL, cookies). It can route intelligently — e.g., send `/api/*` to API servers and `/images/*` to media servers, or keep a user's session on one server via a cookie. More **intelligent** but more **processing cost** (must parse application data). It also enables **TLS termination** (decrypting HTTPS at the load balancer, Part 9).

## 83.3 Balancing algorithms and session persistence

- **Round robin:** rotate through servers in order. Simple, fair if servers/requests are uniform.
- **Least connections:** send to the server with the fewest active connections. Better when requests vary in duration.
- **Weighted:** assign more traffic to more powerful servers.
- **IP hash:** hash the client's IP to consistently map it to the same server.
- **Session persistence ("sticky sessions"):** ensure a given client keeps hitting the *same* server (needed when the server stores per-session state locally) — via cookies (L7) or IP hash (L4). The trade-off: stickiness can unbalance load and complicate failover, which is why stateless servers (storing session state in a shared store) are preferred at scale.

**Health checks:** the load balancer periodically probes backends and stops routing to any that fail — providing automatic failover and the high-availability benefit.

---

### Interview Questions — Load Balancers

#### Easy

**Q. What problem does a load balancer solve?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* It distributes incoming requests across multiple backend servers so no single server is overwhelmed, providing **scalability** (add servers for more capacity), **high availability** (route around failed servers via health checks, eliminating the single point of failure), and **performance**. It presents one address to clients while fanning work out behind it — the basis of scalable web services.

#### Hard

**Q. Compare Layer 4 and Layer 7 load balancing, and explain the trade-off that sticky sessions introduce.**
*Difficulty: Hard · ~5 min*

- *Technical:* **Layer 4 load balancing** routes connections based only on **transport-layer info (IP and port)** — it doesn't inspect packet contents. This makes it **fast** (minimal per-packet work, can operate at very high throughput) and **protocol-agnostic** (works for any TCP/UDP service), but it **can't make content-aware decisions** — every request on a connection goes to the same backend regardless of what's being requested. **Layer 7 load balancing** inspects **application data (HTTP method, URL, headers, cookies)**, enabling **content-based routing** (route `/api` to API servers, `/static` to a cache), per-request decisions, header manipulation, and **TLS termination**. The cost is **higher processing** (it must parse and often decrypt application data) and lower raw throughput. **Sticky sessions (session persistence)** force a given client to keep reaching the *same* backend — implemented via a cookie (L7) or hashing the client IP (L4). It's needed when a server stores **per-session state locally** (e.g., a logged-in user's session in that server's memory), because routing the user's next request to a *different* server would lose that state. **The trade-off:** stickiness (1) **unbalances load** — a server that happened to accumulate many long-lived sessions can't shed them, and round-robin fairness is broken; (2) **breaks failover** — if a server holding a user's session dies, that session is lost, defeating the high-availability goal; and (3) **complicates scaling** — adding/removing servers reshuffles the hash, disrupting sessions. The modern best-practice solution is to make servers **stateless** by storing session state in a **shared external store** (a distributed cache/database like Redis), so *any* server can handle *any* request — eliminating the need for stickiness entirely and restoring clean load distribution and failover. So the deeper lesson is that sticky sessions are a workaround for stateful servers, and the better architecture removes the need for them.

---

# 84. Proxy Servers

## 84.1 Forward vs reverse — the crucial distinction

A **proxy server** sits between clients and servers, forwarding requests on someone's behalf. The critical distinction is *whose* behalf — which determines everything:

- **Forward proxy:** sits in front of **clients**, making requests to the Internet *on their behalf*. The *client* knows it's using a proxy; the *server* sees only the proxy. **Client-side.** Uses: caching (serve repeated requests from cache, saving bandwidth), **content filtering / access control** (a school or company blocking sites), **anonymity** (hide the client's identity), bypassing geo-restrictions.
- **Reverse proxy:** sits in front of **servers**, accepting requests from the Internet *on the servers' behalf*. The *client* thinks it's talking to the real server (it's transparent to the client); the *server* is shielded behind the proxy. **Server-side.** Uses: **load balancing** (often *is* the load balancer), **caching** (serve content without hitting backends), **TLS termination** (Part 9), **security** (hide and protect backend servers, absorb attacks), compression.

```
Forward proxy (client-side):   Clients ─► [Forward Proxy] ─► Internet/Servers
                               (proxy acts for the clients; server sees the proxy)

Reverse proxy (server-side):   Internet ─► [Reverse Proxy] ─► Backend Servers
                               (proxy acts for the servers; client sees the proxy)
```

> **The mnemonic:** a **forward** proxy *forwards* your requests *out* (protects/serves clients); a **reverse** proxy faces the *reverse* direction, fronting servers (protects/serves servers). Same "middleman" mechanism, opposite side. The single most-asked proxy question is this distinction.

## 84.2 Caching proxies and the bandwidth/latency win

A proxy that **caches** responses serves repeated requests from its cache instead of fetching them again — reducing bandwidth use, origin load, and latency (the response is closer/faster). This caching role connects directly to CDNs (§85), which are essentially *geographically distributed reverse caching proxies* at Internet scale.

---

### Interview Question — Proxies

#### Medium

**Q. Distinguish a forward proxy from a reverse proxy.**
*Difficulty: Medium · ~3 min*

- *Technical:* Both are intermediaries between clients and servers, but they serve **opposite sides**. A **forward proxy** sits in front of **clients** and makes outbound requests on their behalf — the *client* is configured to use it and knows it's there, while the destination *server* sees only the proxy, not the real client. It's used for client-side purposes: **caching** common requests, **content filtering and access control** (an organization blocking or logging sites), **anonymity** (masking the client's IP), and bypassing restrictions. A **reverse proxy** sits in front of **servers** and accepts inbound requests on their behalf — the *client* believes it's talking directly to the real server (the proxy is transparent), while the backend *servers* are hidden behind it. It's used for server-side purposes: **load balancing** across backends, **caching** to offload servers, **TLS termination**, and **security** (shielding backend servers, absorbing attacks, hiding internal topology). The mnemonic: a forward proxy represents the *clients* to the world; a reverse proxy represents the *servers* to the world — same middleman mechanism, opposite orientation. CDNs are essentially reverse caching proxies distributed globally.

---

# 85. CDN — Content Delivery Networks

## 85.1 The latency-floor problem, finally answered

This is the payoff of a thread running since Part 1. Recall the physics (Parts 1, 2, 4): signals travel through fiber at ~⅔ the speed of light (~2×10⁸ m/s), so **New York to London is ~28 ms one-way at the absolute minimum** — a hard floor that *no technology can beat*, because you cannot make light faster. Part 4 stated the consequence: "you cannot speed up light, so you move the content *closer*." A **CDN (Content Delivery Network)** is *how* you move it closer.

A CDN is a **geographically distributed network of servers** (called **edge servers** or **Points of Presence, PoPs**) that **cache copies of content close to users**. When a user in London requests content whose origin server is in New York, the CDN serves it from a London edge server — turning a ~28 ms (one-way) origin fetch into a ~1 ms local one. You haven't broken physics; you've **defeated distance by eliminating it** — the content is already nearby.

## 85.2 How a CDN works

1. **Distribution:** the content provider's content (images, video, CSS, JS — static assets, and increasingly dynamic content) is **cached across hundreds/thousands of edge servers worldwide**.
2. **Request routing:** when a user requests content, the CDN directs them to the **nearest/best edge server**, typically via:
   - **DNS-based routing:** the CDN's DNS returns the IP of the optimal edge server based on the user's location (the DNS resolution from Part 8, weaponized for proximity).
   - **Anycast (Part 4):** many edge servers share *one* IP address, and BGP routing naturally delivers the user to the topologically-nearest one.
3. **Cache hit/miss:** if the edge has the content (**cache hit**), it serves it immediately (fast). If not (**cache miss**), it fetches from the **origin server**, caches it (per its **TTL** — the same caching-freshness tension as DNS/HTTP, Parts 8), and serves it — so subsequent nearby requests are hits.

```
Without CDN:  London user ──── ~28 ms ───► New York origin (every request crosses the ocean)

With CDN:     London user ── ~1 ms ──► London edge (cache hit) ✓
                                         │ (cache miss only)
                                         └── ~28 ms ──► New York origin (once, then cached)
```

## 85.3 Benefits (beyond latency)

- **Lower latency** — content served from nearby edges (the core benefit, defeating the speed-of-light floor).
- **Reduced origin load** — most requests are absorbed at the edge, so the origin handles far fewer (offloading by orders of magnitude).
- **Higher availability & DDoS absorption** — the distributed edge can absorb traffic spikes and attacks that would overwhelm a single origin; if one edge fails, others serve. CDNs are a primary DDoS defense (Part 9).
- **Bandwidth cost savings** — serving from cache reduces expensive origin/transit bandwidth.

*Examples:* Cloudflare, Akamai (the pioneer), Amazon CloudFront, Fastly, Google Cloud CDN.

> **Why CDNs are a triumph of caching + the OSI/Internet stack working together:** a CDN is, at heart, *caching applied geographically* — and it leverages nearly the whole stack: **DNS** (Part 8) or **anycast** (Part 4) to route users to the nearest edge, **reverse-proxy caching** (§84) at each edge, **HTTP cache headers/TTL** (Part 8) to manage freshness, and **TLS** (Part 9) terminated at the edge. It's also the *answer* to the client-server bottleneck (Part 8) and the speed-of-light latency floor (Part 1) simultaneously. When an interviewer asks "how would you make a global website fast?", the answer integrates this entire course: you can't beat physics, so you **cache content at the edge, close to users, and route them there** — which is exactly what a CDN does.

---

### Interview Questions — CDN

#### Easy

**Q. What is a CDN and what core problem does it solve?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* A **Content Delivery Network** is a geographically distributed set of edge servers that **cache content close to users**. It solves the **latency problem caused by physical distance**: since you can't make signals travel faster than light, a request to a distant origin server has an unavoidable delay floor (e.g., ~28 ms NY↔London one-way). A CDN serves content from a nearby edge instead, cutting that to ~1 ms — defeating distance by having the content already close, rather than trying to beat physics. It also reduces origin load and absorbs traffic spikes/attacks.

#### Hard

**Q. Explain how a CDN addresses the speed-of-light latency floor, how users are routed to the right edge, and what trade-off caching introduces.**
*Difficulty: Hard · ~5 min*

- *Technical:* **The problem:** network latency has an irreducible **physical floor** — signals travel through fiber at roughly two-thirds the speed of light, so crossing large distances takes a fixed minimum time (≈28 ms one-way New York↔London) that *no equipment, bandwidth, or protocol can reduce* — it's physics, not engineering (Parts 1, 2). For a globally-accessed service with one origin, every distant user pays this latency on every request. **The CDN solution:** rather than try to beat light, the CDN **eliminates the distance** by placing copies of the content on **edge servers near users worldwide**, so a user's request is served from a nearby cache (~1 ms) instead of the distant origin (~28+ ms). **How users reach the right edge:** primarily two mechanisms — (1) **DNS-based routing**, where the CDN's authoritative DNS (Part 8) returns the IP of the optimal edge server for the requesting user's location (it uses the resolver's location to pick a nearby PoP); and (2) **anycast** (Part 4), where many edge servers advertise the *same* IP address via BGP, and the Internet's routing naturally delivers each user to the topologically-closest edge. **The caching trade-off (the same freshness-vs-load tension as DNS TTL, Part 8):** caching at the edge means content might be **stale** — if the origin updates content, edges serving cached copies keep serving the *old* version until their cache entry expires (governed by **TTL / HTTP cache headers**). A **long TTL** maximizes cache hits (best performance, least origin load) but risks serving outdated content longer; a **short TTL** keeps content fresh but causes more cache misses (edges must re-fetch from origin, adding latency and origin load). CDNs manage this with techniques like **cache invalidation/purging** (explicitly evicting stale content when it changes) and **versioned URLs** (changing the URL when content changes, so the new URL is a guaranteed cache miss that fetches fresh content while old cached entries simply age out). So a CDN is fundamentally **geographically-distributed caching**, trading potential staleness for the dramatic latency and scalability wins of serving content close to users — and it integrates the whole stack (DNS/anycast for routing, reverse-proxy caching at edges, HTTP TTLs for freshness, TLS termination) to do so. It is the definitive answer to "you can't speed up light, so move the content closer."

---

# Part 10 Cheat Sheet

## Devices by layer (the master table)
| Layer | Device | Acts on | Separates collision? | Separates broadcast? |
|---|---|---|---|---|
| 1 Physical | Repeater, **Hub**, Modem | signals | No | No |
| 2 Data Link | Bridge, **Switch**, AP | MAC | **Yes** | No (VLANs do) |
| 3 Network | **Router**, L3 switch | IP | Yes | **Yes** |
| 4–7 | Gateway, Load balancer, Proxy, CDN, Firewall | ports/sessions/app data | — | — |

## Key contrasts
- **Hub vs Switch:** hub broadcasts to all ports (1 collision domain, half-duplex, dumb); switch forwards by MAC (per-port collision domain, full-duplex, learns).
- **Bridge vs Switch:** a switch is a **multiport hardware bridge**; same Layer-2 function.
- **Switch vs Router:** switch = L2/MAC/within-network; router = L3/IP/between-networks, separates **both** domains, broadcasts don't cross it.
- **Router vs Gateway:** router forwards IP (no translation); gateway translates between *different* protocols (L4–7). "Default gateway" = your router.
- **Modem:** modulator-demodulator, L1, digital↔analog for the ISP link. ≠ router.
- **Store-and-forward** (checks CRC, higher latency) vs **cut-through** (forwards on dest MAC, low latency, no CRC check).

## Middleboxes
- **Load balancer:** distributes requests across servers (scalability, HA). **L4** (IP/port, fast) vs **L7** (HTTP content, smart). Sticky sessions ↔ stateless-server best practice.
- **Proxy:** **forward** (client-side: caching, filtering, anonymity) vs **reverse** (server-side: load balancing, caching, TLS termination, security).
- **CDN:** geographically-distributed edge caching. Defeats the **speed-of-light latency floor** by moving content close to users. Routing via **DNS** or **anycast**; freshness via **TTL/cache invalidation**. = the answer to "make a global site fast."

## Facts students forget
- More layers seen = more intelligence + more processing cost.
- **Only routers separate broadcast domains** (broadcasts don't cross them — why the Internet scales).
- A **Layer-3 switch** routes at hardware speed — why OSI vocabulary beats TCP/IP's for describing devices.
- CDN = geographic caching; trades **staleness for latency** (same TTL tension as DNS/HTTP).

---

# Part 10 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 4 (bridges, switches, repeaters) and throughout for routers/gateways.
- Kurose & Ross — Ch. 4–6 (devices in context) and the CDN/web-caching sections (Ch. 2 & 9) — excellent on CDNs and the latency rationale.
- Comer, *Internetworking with TCP/IP* — device roles in the IP architecture.

**Primary sources / standards**
- **IEEE 802.1D** (bridging/STP), **802.1Q** (VLANs). **RFC 7230** (HTTP proxies/caching), **RFC 9111** (HTTP caching).
- Nygren, Sitaraman & Sun, "The Akamai Network," *ACM SIGOPS*, 2010 — the definitive CDN architecture paper.
- Cloudflare/Fastly/Akamai engineering blogs — current, practical CDN and anycast details.

**Tools & practice**
- `traceroute` (see the routers/hops, Part 6), `arp`/`ip neigh` (Layer 2), `dig` against a CDN-hosted domain to see geographic DNS routing, `curl -I` to inspect cache headers (`Cache-Control`, `Age`, `X-Cache: HIT/MISS`). `nginx`/`HAProxy` configs to see reverse-proxy/load-balancer behavior hands-on.
- Run `dig` on a CDN-backed site from different locations (or via public DNS) and observe different edge IPs — makes §85 concrete.

**Lectures**
- Stanford CS144 (devices and the data plane); MIT 6.829 (switching/routing hardware); CDN talks from Akamai/Cloudflare engineering.

---

> **End of Part 10.** You now have every networking device organized by the layer it operates at — the diagnostic vocabulary that makes "what can this box do?" answerable at a glance — plus the modern middleboxes (load balancers, proxies, CDNs) that solve the scaling and latency problems the course raised. The devices-by-layer master table and the collision/broadcast-domain rules are the highest-yield items; the CDN-defeats-the-speed-of-light reasoning is the deepest synthesis material, tying Parts 1, 4, 8, and 9 together.
>
> **Next in sequence: Part 11 — Modern Networking.** The frontier: **QoS** (giving voice/video priority), **MPLS** (label switching), **SDN** (separating the control plane from the data plane — software-defined networks), **NFV** (network functions as software), **cloud & data-center networking**, **IoT**, the **3G/4G/5G** mobile evolution, and **satellite networks** (LEO constellations — the other answer to the latency problem). Say "continue" and I'll build it.
