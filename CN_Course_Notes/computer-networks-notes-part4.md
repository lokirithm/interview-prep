# Computer Networks — Complete Course Notes

## Continuation (Part 4) — The Network Layer & IP Addressing

> **This is Part 4 of the multi-part build.** Parts 1–3 took us from concepts (layering) down through the physical layer and up through the data link layer — but everything so far has been about a *single hop* between directly-connected nodes. Part 4 is the leap to the **global internetwork**: how a packet finds its way across *many* networks it has never seen, addressed by a scheme that must scale to billions of devices. This is the **network layer** — the narrow waist of the hourglass (Part 1), the home of **IP**.
>
> This part is deliberately **arithmetic-heavy**, because IP addressing *is* arithmetic, and it is the single most-tested topic in the entire course (university exams, GATE, and placement/FAANG screens all lean on subnetting). I work every calculation in full. Two ideas from earlier parts are assumed: IP addresses are *hierarchical and end-to-end constant* while MAC addresses are *flat and change every hop* (Part 1, §7); and the network layer offers *best-effort, connectionless datagram* service, pushing reliability to the endpoints (Parts 1 & 3). Routing *algorithms and protocols* (Dijkstra, Bellman-Ford, RIP, OSPF, BGP) are Part 5 — this part lays their addressing foundation.

---

## Contents (Part 4)

- [25. The Network Layer — overview](#25-the-network-layer--overview)
- [26. IPv4 — the protocol and its header](#26-ipv4--the-protocol-and-its-header)
- [27. IP Addressing — classful and classless](#27-ip-addressing--classful-and-classless)
- [28. Subnetting](#28-subnetting)
- [29. VLSM — Variable Length Subnet Masking](#29-vlsm--variable-length-subnet-masking)
- [30. Supernetting & CIDR](#30-supernetting--cidr)
- [31. IPv6](#31-ipv6)
- [Part 4 Numericals — Solved Set](#part-4-numericals--solved-set)
- [Part 4 Cheat Sheet](#part-4-cheat-sheet)
- [Part 4 Further Reading](#part-4-further-reading)

---

# 25. The Network Layer — overview

## 25.1 The problem: getting from anywhere to anywhere

The data link layer (Part 3) can move a frame between two machines *on the same physical network*. But the Internet is millions of separate networks. The network layer's job is **end-to-end delivery across an arbitrary mesh of interconnected networks**, where the source and destination may be continents apart, connected by dozens of intermediate routers running different link technologies. It must solve two distinct sub-problems that students routinely merge:

- **Routing** — the *distributed, background* process by which routers exchange information and compute *which path* packets should take. It builds the **routing table**. Think of it as drawing the map. (The algorithms/protocols are Part 5.)
- **Forwarding** — the *local, per-packet* action: a router receives a packet, looks up the destination in its (already-built) **forwarding table**, and moves the packet to the correct outgoing interface. Think of it as following the map for one intersection.

> **Routing vs forwarding (a classic interview distinction):** routing is *control-plane*, network-wide, and slow (runs continuously in the background, seconds to converge); forwarding is *data-plane*, local, and fast (happens per-packet, in nanoseconds, often in dedicated hardware). One builds the table; the other uses it. Conflating them is the most common network-layer error.

## 25.2 The service model: best-effort datagrams

IP provides a **connectionless, best-effort, unreliable** service (Part 1's datagram model):
- *Connectionless:* no setup; each packet routed independently, may take different paths, may arrive out of order.
- *Best-effort:* IP *tries* to deliver but makes **no guarantees** — packets may be lost, duplicated, delayed, or corrupted. It promises nothing about ordering, timing, or delivery.
- *Why so weak?* Because a dumb, stateless core is **robust and scalable** (reroute instantly around failures, no per-flow state in routers — the Baran survivability lineage and the end-to-end principle, Part 1). All the "missing" guarantees are supplied *optionally*, *at the endpoints*, by TCP (Part 7). IP's weakness is a deliberate strength.

## 25.3 The functions IP performs

1. **Logical addressing** — assign every interface a globally meaningful, hierarchical address (the IP address). Hierarchy is what makes routing scalable (you route toward a *network*, not an individual host — §27).
2. **Forwarding** — move each packet toward its destination using the forwarding table.
3. **Fragmentation & reassembly** — split a packet that's too large for a link's **MTU** (Maximum Transmission Unit) into smaller fragments, reassembled at the destination (IPv4; §26).
4. **TTL enforcement** — decrement a hop counter so packets caught in routing loops eventually die (Part 3 noted Ethernet's *lack* of this; IP has it — the crucial difference).

---

### Interview Questions — Network Layer overview

#### Easy

**Q. Differentiate routing and forwarding.**
*Difficulty: Easy · ~1.5 min*

- *Answer:* **Routing** is the network-wide, control-plane process where routers exchange information and compute the best paths, building the routing table (slow, background). **Forwarding** is the local, data-plane action of looking up a single packet's destination in the table and sending it out the right interface (fast, per-packet). Routing builds the map; forwarding follows it.

**Q. Is IP reliable? Justify.**
*Difficulty: Easy · ~1 min*

- *Answer:* No. IP is **best-effort and connectionless** — it may lose, duplicate, reorder, or delay packets and guarantees none of these. Reliability is provided optionally at the endpoints by TCP. IP is kept simple/stateless deliberately, for robustness and scalability (end-to-end principle).

#### Medium

**Q. Why does the network layer use a hierarchical address (IP) instead of the flat addresses (MAC) used at the data link layer?**
*Difficulty: Medium · ~3 min*

- *Technical:* Flat MAC addresses have no structure, so routing on them would require every router to store an entry for *every device on Earth* — impossible to scale (billions of entries, no aggregation). Hierarchical IP addresses split into a **network portion** and a **host portion**, so routers can route toward a *network prefix* and keep one entry for millions of hosts behind it (and aggregate further via CIDR, §30). Hierarchy enables **address aggregation**, which is what keeps the global routing table to ~1 million entries instead of billions. MAC's flatness is fine for one link (small scope); IP's hierarchy is mandatory for global scale.

#### Hard

**Q. The network layer is "stateless" in the core. What does this buy, and what does it cost?**
*Difficulty: Hard · ~4 min*

- *Technical:* Statelessness (no per-connection state in routers — each packet routed independently on its destination address) buys **robustness** (a failed link causes instant rerouting with no connections to rebuild — routers just consult their reconverged tables), **scalability** (routers needn't track billions of flows), and **simplicity** (forwarding is a fast table lookup). The cost: IP can provide **no inherent guarantees** — no ordering, no reliability, no resource reservation, no QoS by default — because guaranteeing those requires remembering flows, which a stateless core won't do. Those guarantees are pushed to the endpoints (TCP) per the end-to-end principle, or bolted on later with stateful exceptions (NAT, firewalls, MPLS, RSVP) that *break* statelessness and pay the corresponding robustness/scalability price (Part 1's NAT example). So the trade is: a simple, resilient, scalable core *in exchange for* no built-in guarantees.

---

# 26. IPv4 — the protocol and its header

## 26.1 Overview

**IPv4 (Internet Protocol version 4**, RFC 791, 1981 — Part 2) uses **32-bit addresses**, written in **dotted-decimal** notation: four 8-bit octets, each 0–255, e.g., `192.168.1.10`. Thirty-two bits → `2³² ≈ 4.29 billion` total addresses — which, famously, ran out (the motivation for both CIDR/NAT as stopgaps and IPv6 as the real fix, §30–31).

## 26.2 The IPv4 header (20–60 bytes) — memorize this layout

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version|  IHL  |    DSCP/ECN   |        Total Length           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Identification        |Flags|     Fragment Offset     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|      TTL      |    Protocol    |        Header Checksum        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                     Source IP Address (32 bits)               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Destination IP Address (32 bits)             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options (if IHL > 5)        |    Padding    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Field | Bits | Purpose |
|---|---|---|
| **Version** | 4 | IP version (4). |
| **IHL** (Header Length) | 4 | Header length in 32-bit *words*. Min 5 (=20 bytes), max 15 (=60 bytes). Tells where the data begins. |
| **DSCP/ECN** (was ToS) | 8 | QoS marking (DSCP, 6 bits) + congestion notification (ECN, 2 bits). |
| **Total Length** | 16 | Entire packet (header+data) in bytes. Max `2¹⁶−1 = 65,535`. |
| **Identification** | 16 | ID shared by all fragments of one original datagram (for reassembly). |
| **Flags** | 3 | bit0 reserved(0); **DF** (Don't Fragment); **MF** (More Fragments). |
| **Fragment Offset** | 13 | Position of this fragment's data in the original, **in units of 8 bytes**. |
| **TTL** | 8 | Hop limit; decremented each router; packet dropped at 0 (kills loops). |
| **Protocol** | 8 | Upper-layer protocol: **1=ICMP, 6=TCP, 17=UDP**, 2=IGMP, 89=OSPF. |
| **Header Checksum** | 16 | Error check over the *header only* (Part 2's Internet checksum). Recomputed at every hop (because TTL changes). |
| **Source / Destination IP** | 32 each | Sender / final recipient (constant end-to-end). |
| **Options + Padding** | variable | Rarely used (record route, timestamp); padded to a 32-bit boundary. |

> **Three details examiners love:** (1) the checksum covers **only the header**, not the data — data integrity is left to upper layers (TCP/UDP checksums); (2) it must be **recomputed at every hop** because TTL decrements each hop, changing the header; (3) **fragment offset is in 8-byte units** — so fragment data sizes (except the last) must be multiples of 8. IPv6 *removes* the header checksum entirely (§31) — a deliberate simplification, trusting link-layer CRCs and end-to-end checks.

## 26.3 Fragmentation — worked in full

When a packet larger than a link's **MTU** must cross that link, IPv4 **fragments** it. Each fragment is an independent packet (own header) carrying a slice of the original data, tagged with the shared **Identification**, an **MF** flag (1 for all but the last), and a **Fragment Offset**. The **destination** (not intermediate routers) reassembles.

> **Worked example.** A 4000-byte datagram (20-byte header + **3980 bytes data**) must traverse a link with **MTU = 1500 bytes**.
>
> - Max data per fragment = MTU − header = 1500 − 20 = 1480 bytes. Must be a **multiple of 8**: 1480 / 8 = 185 ✓ (it is).
> - **Fragment 1:** data bytes 0–1479 (1480 bytes). Offset = 0/8 = **0**. MF = **1**. Total length = 1500.
> - **Fragment 2:** data bytes 1480–2959 (1480 bytes). Offset = 1480/8 = **185**. MF = **1**. Total length = 1500.
> - **Fragment 3:** data bytes 2960–3979 (**1020 bytes** — the remainder). Offset = 2960/8 = **370**. MF = **0** (last). Total length = 1020 + 20 = 1040.
> - Check: 1480 + 1480 + 1020 = 3980 ✓. All fragments share the same Identification.
>
> ```
> Original: [hdr | 3980 bytes data]
>            split at MTU=1500 (data ≤1480, multiple of 8)
> Frag1: [hdr | data 0–1479   ] off=0   MF=1
> Frag2: [hdr | data 1480–2959] off=185 MF=1
> Frag3: [hdr | data 2960–3979] off=370 MF=0
> ```
> *Reassembly* at the destination: collect all fragments with the same (source, destination, ID, protocol), order them by offset, and the one with MF=0 marks the end. If any fragment is lost, the **entire** datagram is discarded (and IP doesn't retransmit — TCP will, if used). This "lose one fragment, lose the whole packet" property is one reason fragmentation is avoided in practice (Path MTU Discovery instead).

---

### Interview Questions — IPv4

#### Easy

**Q. What is the minimum and maximum size of an IPv4 header, and what field tells you the actual size?**
*Difficulty: Easy · ~1 min*

- *Answer:* Minimum **20 bytes**, maximum **60 bytes**. The **IHL** field gives the length in 32-bit words (min 5 = 20 bytes, max 15 = 60 bytes); options account for the extra up to 40 bytes.

**Q. What is the purpose of the TTL field?**
*Difficulty: Easy · ~1 min*

- *Answer:* TTL (Time To Live) is a hop counter decremented by each router; when it reaches 0 the packet is discarded and an ICMP "time exceeded" is returned. Its purpose is to **prevent packets from looping forever** in the network (the loop protection Ethernet frames lack). `traceroute` exploits TTL by sending packets with increasing TTL values.

#### Medium

**Q. Why is the IP header checksum recomputed at every router, and why does it cover only the header?**
*Difficulty: Medium · ~3 min*

- *Technical:* It's recomputed at each hop because the **TTL field decreases by 1 at every router** (and other mutable fields like options/fragmentation may change), altering the header bytes — so the old checksum would no longer be valid. It covers **only the header** (not the payload) for efficiency: routers must validate/regenerate it on every packet at line rate, so keeping it small (header-only) minimizes per-hop work; payload integrity is the responsibility of upper layers (TCP/UDP checksums) per the end-to-end principle. IPv6 drops the header checksum entirely, reasoning that link-layer CRCs catch transmission errors and TCP/UDP catch end-to-end errors, so the per-hop IP checksum was redundant overhead.

#### Hard

**Q. A 5000-byte IP datagram (including 20-byte header) must cross a link with MTU 1500. How many fragments, and what are the offset and MF values of each?**
*Difficulty: Hard · ~5 min*

- *Worked:* Data = 5000 − 20 = **4980 bytes**. Max data per fragment = 1500 − 20 = 1480, rounded down to a multiple of 8 = **1480** (1480/8 = 185, exact). Number of full 1480-byte fragments = ⌊4980/1480⌋ = 3 (covering 4440 bytes), leaving 4980 − 4440 = **540 bytes** for a fourth fragment. So **4 fragments**:
  | Frag | Data bytes | Size | Offset (÷8) | MF |
  |---|---|---|---|---|
  | 1 | 0–1479 | 1480 | 0 | 1 |
  | 2 | 1480–2959 | 1480 | 185 | 1 |
  | 3 | 2960–4439 | 1480 | 370 | 1 |
  | 4 | 4440–4979 | 540 | 555 | 0 |
  - Check: 1480×3 + 540 = 4980 ✓. Each fragment also has a 20-byte header, so on the wire fragment 1–3 are 1500 bytes, fragment 4 is 560 bytes. All share one Identification value; reassembly orders by offset and ends at MF=0.

---

# 27. IP Addressing — classful and classless

## 27.1 The structure: network + host

Every IPv4 address splits into two parts: a **network portion** (which network) and a **host portion** (which host on that network). This split is what makes routing scalable (route to the network, then the network delivers to the host). *Where* the split falls is the entire subject of this section — historically by **class** (rigid), now by **prefix length** (flexible, CIDR).

A **subnet mask** marks the split: 1-bits cover the network portion, 0-bits the host portion. `255.255.255.0` (=`/24`) means "first 24 bits = network, last 8 = host." The **prefix length** notation `/n` is the count of network bits.

> **Two addresses are never usable as hosts** in a normal subnet:
> - **Network address** — all host bits **0** (identifies the network itself, e.g., `192.168.1.0/24`).
> - **Broadcast address** — all host bits **1** (sends to all hosts on the network, e.g., `192.168.1.255/24`).
> Hence **usable hosts = `2^(host bits) − 2`**. (Exception: `/31` point-to-point links use both addresses per RFC 3021; `/32` is a single host route.)

## 27.2 Classful addressing (historical, but still tested)

The original scheme (pre-1993) fixed the network/host split by the leading bits:

| Class | Leading bits | First octet range | Default mask | Network/Host split | # Networks | Hosts/network |
|---|---|---|---|---|---|---|
| **A** | `0` | 1–126 | 255.0.0.0 (/8) | 8 / 24 | 126 | ~16.7M (`2²⁴−2`) |
| **B** | `10` | 128–191 | 255.255.0.0 (/16) | 16 / 16 | ~16K | 65,534 (`2¹⁶−2`) |
| **C** | `110` | 192–223 | 255.255.255.0 (/24) | 24 / 8 | ~2M | 254 (`2⁸−2`) |
| **D** | `1110` | 224–239 | — (multicast) | — | — | — |
| **E** | `1111` | 240–255 | — (reserved) | — | — | — |

> **Why classful addressing failed (the motivation for CIDR):** the granularity was hopeless. An organization needing 300 hosts couldn't use a Class C (254 hosts — too few) so took a **Class B (65,534 hosts)** and wasted ~65,000 addresses. This profligacy, multiplied across thousands of organizations, drove **IPv4 exhaustion** far faster than necessary and bloated routing tables. CIDR (§30) abolished classes to fix exactly this.

**Special/reserved addresses (must know):**
- `127.0.0.0/8` — **loopback** (`127.0.0.1` = localhost; never leaves the machine).
- `0.0.0.0` — "this host / unspecified" (and the default route).
- `255.255.255.255` — limited broadcast (this network).
- **Private ranges (RFC 1918**, not routable on the public Internet, used behind NAT): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- `169.254.0.0/16` — **APIPA / link-local** (self-assigned when DHCP fails).

## 27.3 Classless addressing (CIDR — the modern reality)

Since 1993, the Internet uses **classless** addressing: the network/host boundary can fall at *any* bit position, specified explicitly by the prefix `/n`. `192.168.1.0/26` is perfectly valid — 26 network bits, 6 host bits — regardless of what "class" the first octet implies. This flexibility is the foundation of both subnetting (splitting a block — §28) and supernetting (merging blocks — §30). The class system is effectively dead in routing; it survives mainly as exam material and as *default* masks some tools still assume.

---

### Interview Questions — IP Addressing

#### Easy

**Q. Why can't all host addresses in a subnet be assigned to devices?**
*Difficulty: Easy · ~1 min*

- *Answer:* Two are reserved: the **network address** (all host bits 0, names the subnet) and the **broadcast address** (all host bits 1, addresses every host on the subnet). So usable hosts = `2^(host bits) − 2`.

**Q. What are the RFC 1918 private address ranges?**
*Difficulty: Easy · ~1 min*

- *Answer:* `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. These are not routed on the public Internet and are used inside private networks behind NAT.

#### Medium

**Q. An organization needs 300 hosts. Under classful addressing, what would it get, and why was this wasteful?**
*Difficulty: Medium · ~3 min*

- *Technical:* A Class C provides only 254 usable hosts (`2⁸−2`) — insufficient for 300. So the organization would be forced to take a **Class B**, which provides 65,534 hosts — wasting over **65,000 addresses** to serve 300. This rigid, coarse granularity (only /8, /16, /24 boundaries) meant most allocations massively over-provisioned, accelerating IPv4 exhaustion and bloating routing tables. CIDR fixes this by allowing an exact-fit prefix — 300 hosts needs `2⁹−2 = 510 ≥ 300`, so a **/23** (512 addresses) suffices, wasting only ~210 addresses instead of 65,000.

#### Hard

**Q. Given the address 172.16.5.10 with mask 255.255.255.0, identify the class, the network address, the broadcast address, and the usable host range. Then explain the tension between the address's class and its mask.**
*Difficulty: Hard · ~4 min*

- *Worked:* First octet 172 → range 128–191 → **Class B** (default mask would be /16). But the *given* mask is `255.255.255.0` = **/24**, longer than the classful default — this is **subnetting** (borrowing 8 bits from the Class B host field). With /24: network = `172.16.5.0`, broadcast = `172.16.5.255`, usable hosts = `172.16.5.1`–`172.16.5.254` (254 hosts). **The tension:** the address *looks* Class B (which classful rules say should be /16), but the explicit /24 mask overrides that — in a **classless** world the class is irrelevant; only the mask defines the network/host boundary. This is exactly why CIDR replaced classes: the boundary is whatever the mask says, not what the leading bits imply. Always trust the mask, not the class.

---

# 28. Subnetting

## 28.1 The idea and why it exists

**Subnetting** splits one network block into multiple smaller **subnets** by **borrowing bits from the host portion** to use as a *subnet portion*. Motivation:
- **Efficient address use** — carve a big block into right-sized pieces per department/segment.
- **Reduced broadcast domains** — each subnet is its own broadcast domain (recall Part 3: routers separate broadcast domains), containing broadcast traffic and improving performance/security.
- **Organizational/administrative structure** — map subnets to departments, floors, functions.

```
Original: [   Network    |        Host         ]
Subnetted:[   Network    | Subnet |    Host     ]   ← borrowed bits become subnet ID
```

## 28.2 The core formulas

For a block with `n` total bits, prefix `/p`, borrowing `s` bits for subnets, leaving `h` host bits (`p + h = 32` after subnetting; `s` = new prefix − old prefix):

- **Number of subnets** = `2^s` (s = borrowed bits).
- **Hosts per subnet** = `2^h − 2` (h = remaining host bits; minus network & broadcast).
- **Block size (subnet increment)** in the "interesting octet" = `256 − (mask value in that octet)`. This is the workhorse shortcut.
- **Subnet mask** = set the first `p` bits to 1.

## 28.3 The subnetting procedure (the algorithm)

1. Determine requirement: *how many subnets* or *how many hosts per subnet* you need.
2. Compute bits to borrow: for `k` subnets, smallest `s` with `2^s ≥ k`; for `H` hosts, smallest `h` with `2^h − 2 ≥ H`, then `p = 32 − h`.
3. Write the new mask / prefix.
4. Find the **block size** = `256 − mask_octet` (in the octet where the prefix falls).
5. List subnets by incrementing the network address by the block size; for each, network = the increment, broadcast = next network − 1, hosts = network+1 to broadcast−1.

> **Worked example 1 — subnet by count.** Split `192.168.1.0/24` into **4 subnets**.
> - Need `2^s ≥ 4 ⇒ s = 2` borrowed bits → new prefix `/26`, mask `255.255.255.192`.
> - Block size = 256 − 192 = **64**.
> - Hosts per subnet = `2^6 − 2 = 62`.
>
> | Subnet | Network | Usable range | Broadcast |
> |---|---|---|---|
> | 1 | 192.168.1.**0**/26 | .1 – .62 | .63 |
> | 2 | 192.168.1.**64**/26 | .65 – .126 | .127 |
> | 3 | 192.168.1.**128**/26 | .129 – .190 | .191 |
> | 4 | 192.168.1.**192**/26 | .193 – .254 | .255 |
>
> Notice the networks step by the block size (0, 64, 128, 192), and each broadcast is one less than the next network. This "block size" method is far faster than binary conversion and is what you should drill.

> **Worked example 2 — subnet by host requirement.** From `172.16.0.0/16`, create subnets each supporting **at least 1000 hosts**.
> - Need `2^h − 2 ≥ 1000 ⇒ h = 10` (`2¹⁰ − 2 = 1022 ≥ 1000`; h=9 gives only 510). So prefix `p = 32 − 10 = /22`, mask `255.255.252.0`.
> - Borrowed bits `s = 22 − 16 = 6` → **64 subnets** (`2⁶`).
> - Block size (third octet, where the boundary falls) = 256 − 252 = **4**.
>
> | Subnet | Network | Usable range | Broadcast |
> |---|---|---|---|
> | 1 | 172.16.**0**.0/22 | 172.16.0.1 – 172.16.3.254 | 172.16.3.255 |
> | 2 | 172.16.**4**.0/22 | 172.16.4.1 – 172.16.7.254 | 172.16.7.255 |
> | 3 | 172.16.**8**.0/22 | 172.16.8.1 – 172.16.11.254 | 172.16.11.255 |
> | … | (step third octet by 4) | … | … |
>
> Each /22 spans 4 values of the third octet (block size 4) and 256 in the fourth → `4 × 256 = 1024` addresses, 1022 usable. ✓

## 28.4 Finding which subnet an address belongs to (a common exam ask)

> **Worked.** To which subnet does `192.168.1.100` belong, given mask `/26`?
> - Block size = 256 − 192 = 64. The multiples of 64 in the last octet are 0, 64, 128, 192.
> - 100 falls between 64 and 128, so it belongs to the **192.168.1.64/26** subnet (network .64, broadcast .127, hosts .65–.126). `.100` is a valid host. ✓

---

### Interview Questions — Subnetting

#### Easy

**Q. How many usable hosts are in a /28 subnet?**
*Difficulty: Easy · ~1 min*

- *Answer:* /28 leaves 32 − 28 = 4 host bits → `2⁴ − 2 = 14` usable hosts (16 addresses minus network and broadcast).

**Q. What is the subnet mask for /22 in dotted decimal?**
*Difficulty: Easy · ~1 min*

- *Answer:* /22 = 22 one-bits = `11111111.11111111.11111100.00000000` = **255.255.252.0**.

#### Medium

**Q. You need 6 subnets from 192.168.10.0/24. What prefix and mask, how many hosts per subnet, and list the subnet network addresses.**
*Difficulty: Medium · ~3.5 min*

- *Worked:* Need `2^s ≥ 6 ⇒ s = 3` (2³=8 ≥ 6) → prefix **/27**, mask `255.255.255.224`. Hosts per subnet = `2^5 − 2 = 30`. Block size = 256 − 224 = **32**. Subnet networks: 192.168.10.**0, 32, 64, 96, 128, 160**, (192, 224 spare) /27. (8 subnets created; 6 used, 2 spare — the cost of rounding up to a power of two.)

#### Hard

**Q. Given 10.0.0.0/8, design subnets so that you have at least 500 subnets, each with at least 200 hosts. State the mask and verify both constraints are met.**
*Difficulty: Hard · ~5 min*

- *Worked:* Two constraints from a /8 (24 host bits available):
  - **Hosts:** need `2^h − 2 ≥ 200 ⇒ h = 8` (`2⁸ − 2 = 254 ≥ 200`; h=7 gives 126, too few). So reserve **8 host bits**.
  - **Subnets:** the borrowed bits are `s = 24 − h = 24 − 8 = 16`, giving `2¹⁶ = 65,536` subnets — far more than 500 needed. ✓
  - Prefix = 8 + 16 = **/24**, mask `255.255.255.0`.
  - **Verify:** 65,536 subnets ≥ 500 ✓; 254 hosts/subnet ≥ 200 ✓. (You could instead minimize subnet bits: 500 subnets need `2^s ≥ 500 ⇒ s = 9`, prefix /17, leaving 15 host bits = 32,766 hosts/subnet — also valid but wasteful on hosts. The "right" answer depends on whether you optimize for host-bit economy or subnet-count economy; a strong candidate states the trade-off explicitly: /24 maximizes subnet count, /17 maximizes hosts-per-subnet, both satisfy the constraints.)

---

# 29. VLSM — Variable Length Subnet Masking

## 29.1 Why fixed subnetting wastes addresses

Plain subnetting (§28) cuts a block into *equal-sized* subnets. But real networks have *unequal* needs: a department with 100 hosts and a point-to-point router link needing only 2. Giving both a /26 (62 hosts) wastes 60 addresses on the link. **VLSM** applies *different mask lengths to different subnets* of the same block — right-sizing each. It's "subnetting a subnet," and it's how all modern address planning works.

## 29.2 The VLSM procedure: largest first

The key discipline: **allocate the largest subnets first**, from the start of the block, so smaller subnets fit neatly into the leftover space without overlap.

> **Worked example.** Address space `192.168.1.0/24`. Requirements:
> - LAN-A: **100 hosts**
> - LAN-B: **50 hosts**
> - LAN-C: **25 hosts**
> - WAN link (router-to-router): **2 hosts**
>
> Allocate largest → smallest:
>
> | Need | Hosts req. | Host bits | Prefix | Block | Network | Range | Broadcast |
> |---|---|---|---|---|---|---|---|
> | LAN-A | 100 | 7 (`2⁷−2=126`) | /25 | 128 | 192.168.1.**0**/25 | .1–.126 | .127 |
> | LAN-B | 50 | 6 (`2⁶−2=62`) | /26 | 64 | 192.168.1.**128**/26 | .129–.190 | .191 |
> | LAN-C | 25 | 5 (`2⁵−2=30`) | /27 | 32 | 192.168.1.**192**/27 | .193–.222 | .223 |
> | WAN | 2 | 2 (`2²−2=2`) | /30 | 4 | 192.168.1.**224**/30 | .225–.226 | .227 |
>
> Remaining `.228–.255` is free for future use. Compare to fixed /25 subnetting (which would give only two subnets of 126 hosts — unable to serve four distinct segments). VLSM packs all four exactly, wasting almost nothing.
>
> *The "largest first" rule matters:* if you allocated the /30 WAN link first (at .0–.3), then tried to place the 100-host /25, the /25 must start on a /25 boundary (.0 or .128) — and .0 is now partially used, forcing you to .128 and fragmenting the space. Largest-first avoids this.

> **Point-to-point links and /31 (RFC 3021):** a router-to-router link needs only **2 usable addresses**. A /30 gives exactly 2 (4 total − network − broadcast). Even more efficient is a **/31**, which by RFC 3021 uses *both* of its 2 addresses as hosts (no network/broadcast on point-to-point links) — saving address space on the millions of such links in large networks.

---

### Interview Questions — VLSM

#### Easy

**Q. What is VLSM and why is it more efficient than fixed-length subnetting?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* VLSM (Variable Length Subnet Masking) assigns *different* subnet mask lengths to different subnets of the same address block, right-sizing each to its actual host count. It's more efficient than fixed subnetting (which forces all subnets to be equal size) because it avoids wasting addresses on subnets that need far fewer hosts than the uniform size provides — e.g., using a /30 for a 2-host link instead of a /26.

#### Medium

**Q. Why must you allocate the largest subnets first in VLSM?**
*Difficulty: Medium · ~3 min*

- *Technical:* Each subnet must begin on an address boundary that is a multiple of its block size (a /25 must start at .0 or .128, a /26 at a multiple of 64, etc.). If you allocate small subnets first, they may consume addresses *within* a region that a later large subnet needs to start on its boundary, fragmenting the space and possibly leaving no contiguous block large enough for the big subnet even though enough *total* addresses remain. Allocating largest-first places the most constrained (boundary-sensitive) blocks while the space is still contiguous, and smaller subnets then fill the gaps without conflict.

#### Hard

**Q. From 172.16.0.0/22, allocate subnets for 500, 250, 100, and two point-to-point links (2 hosts each). Show the plan and confirm it fits.**
*Difficulty: Hard · ~6 min*

- *Worked:* /22 = 1024 addresses (172.16.0.0 – 172.16.3.255). Allocate largest first:
  | Need | Hosts | Host bits | Prefix | Block | Network | Broadcast |
  |---|---|---|---|---|---|---|
  | 500 | 500 | 9 (`2⁹−2=510`) | /23 | 512 | 172.16.0.0/23 | 172.16.1.255 |
  | 250 | 250 | 8 (`2⁸−2=254`) | /24 | 256 | 172.16.2.0/24 | 172.16.2.255 |
  | 100 | 100 | 7 (`2⁷−2=126`) | /25 | 128 | 172.16.3.0/25 | 172.16.3.127 |
  | P2P-1 | 2 | 2 | /30 | 4 | 172.16.3.128/30 | 172.16.3.131 |
  | P2P-2 | 2 | 2 | /30 | 4 | 172.16.3.132/30 | 172.16.3.135 |
  - Total consumed: 512 + 256 + 128 + 4 + 4 = 904 of 1024 addresses; remaining 172.16.3.136 – 172.16.3.255 (120 addresses) free. **Fits** ✓, with room to spare. The plan demonstrates VLSM packing wildly different subnet sizes into one block contiguously by going largest-first.

---

# 30. Supernetting & CIDR

## 30.1 The inverse operation: merging networks

Subnetting *splits* a block; **supernetting** *merges* contiguous blocks into one larger block with a *shorter* prefix. The purpose is **route aggregation (summarization)**: instead of advertising many small routes, a router advertises one summary route, shrinking routing tables. This is the core idea of **CIDR (Classless Inter-Domain Routing**, RFC 1519, 1993) — the mechanism that saved IPv4 routing from collapse.

> **Why CIDR was urgent (the historical crisis):** by the early 1990s, classful addressing was exhausting the address space *and* exploding the global routing table — every Class C allocation was a separate route, and the table was growing exponentially toward what routers of the day could hold. CIDR introduced two things: (1) **classless prefixes** (allocate exact-fit blocks, §27.3 — slowing address exhaustion), and (2) **aggregation** (combine adjacent prefixes into one advertisement — shrinking routing tables). It bought IPv4 roughly two extra decades. (Fuller & Li, RFC 4632 updates the spec.)

## 30.2 The aggregation procedure

To aggregate contiguous blocks: find the **longest common bit-prefix** of all the networks; that common prefix length is the supernet's prefix.

> **Worked example.** Aggregate these four /24 networks:
> `200.1.0.0/24`, `200.1.1.0/24`, `200.1.2.0/24`, `200.1.3.0/24`.
>
> Examine the **third octet** in binary (first two octets are identical = 16 common bits):
> ```
> 200.1.  0 .0  →  00000000
> 200.1.  1 .0  →  00000001
> 200.1.  2 .0  →  00000010
> 200.1.  3 .0  →  00000011
>                  ^^^^^^      first 6 bits common (000000), last 2 vary
> ```
> Common bits = 16 (first two octets) + 6 (third octet) = **22**. So the aggregate is **`200.1.0.0/22`** — one route replacing four. A /22 covers third-octet values 0–3 (block size 4), exactly these four /24s. ✓
>
> *Validity condition:* aggregation only works for **contiguous** blocks that fall on the **right boundary**. You can aggregate 0,1,2,3 into a /22, but you *cannot* aggregate 1,2,3,4 into a single clean prefix (1,2,3 are not aligned with 4 on a /22 boundary) — the blocks must be a power-of-two-aligned contiguous range.

## 30.3 Longest Prefix Matching — how routers actually forward

A router's table may contain *overlapping* prefixes (a general summary *and* a more specific route). When a packet matches multiple entries, the router uses the **longest prefix match (LPM)** — the most *specific* (longest /n) matching route wins, because it represents the most precise knowledge of where to send the packet.

> **Worked example.** Routing table:
> | Prefix | Next hop |
> |---|---|
> | 200.1.0.0/22 | Router A |
> | 200.1.2.0/24 | Router B |
> | 0.0.0.0/0 (default) | Router C |
>
> A packet for **200.1.2.50**:
> - Matches `200.1.0.0/22`? 200.1.2.50 is within 200.1.0.0–200.1.3.255 → **yes** (22-bit match).
> - Matches `200.1.2.0/24`? within 200.1.2.0–200.1.2.255 → **yes** (24-bit match).
> - Matches default `/0`? always → yes (0-bit match).
> - **LPM picks the /24** (longest) → forward to **Router B**.
>
> A packet for **200.1.1.50**: matches the /22 (yes) and /0 (yes) but *not* the /24 → LPM picks **/22 → Router A**. A packet for **8.8.8.8**: matches only the default → **Router C**. LPM is *the* forwarding rule of the Internet, and it's why a specific route always overrides a summary.

## 30.4 Subnetting vs supernetting summary

| Aspect | Subnetting | Supernetting (CIDR) |
|---|---|---|
| Operation | Split one block into many | Merge many blocks into one |
| Prefix change | **Longer** (/24 → /26) | **Shorter** (/24 → /22) |
| Borrows/yields | Borrows host bits for subnet ID | Yields network bits to host space |
| Purpose | Right-size segments, reduce broadcast domains | Aggregate routes, shrink routing tables |
| Direction in hierarchy | Downward (more specific) | Upward (more general) |

---

### Interview Questions — Supernetting & CIDR

#### Easy

**Q. What problem does CIDR solve?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* CIDR solves two crises of classful addressing: **address waste/exhaustion** (by allowing exact-fit classless prefixes instead of rigid /8, /16, /24 blocks) and **routing-table explosion** (by allowing **route aggregation** — combining many contiguous network routes into a single summary advertisement). It replaced the class system with arbitrary-length prefixes (/n) and bought IPv4 roughly two extra decades.

#### Medium

**Q. Aggregate 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24, 192.168.3.0/24 and explain the result.**
*Difficulty: Medium · ~3 min*

- *Worked:* The first two octets (192.168) are common = 16 bits. In the third octet, 0/1/2/3 in binary are 00000000/00000001/00000010/00000011 — the first **6 bits (000000)** are common, only the last 2 vary. Common prefix = 16 + 6 = **22 bits** → aggregate = **192.168.0.0/22**. This single /22 route (covering third octet 0–3, 1024 addresses) replaces the four /24 advertisements in the routing table. It's valid because the four blocks are contiguous and aligned on a /22 boundary.

#### Hard

**Q. A router has routes 10.1.0.0/16 → A, 10.1.64.0/18 → B, 10.1.64.128/25 → C. To which next hop does a packet for 10.1.64.130 go, and why?**
*Difficulty: Hard · ~4 min*

- *Worked:* Check each prefix against 10.1.64.130:
  - `10.1.0.0/16` (10.1.0.0–10.1.255.255) → contains it ✓ (16-bit match).
  - `10.1.64.0/18` → /18 means first 18 bits fixed; range 10.1.64.0–10.1.127.255 → contains 10.1.64.130 ✓ (18-bit match).
  - `10.1.64.128/25` → /25 in the last octet: block size 256−128=128, so 10.1.64.128–10.1.64.255 → contains 10.1.64.130 ✓ (25-bit match).
  - All three match. **Longest Prefix Match** selects the most specific = **/25 → next hop C**.
- *Why:* LPM always prefers the longest (most specific) matching prefix because it represents the most precise routing information — a /25 route to a small block "knows more" about where 10.1.64.130 should go than the broad /16. This single rule resolves all overlapping-route ambiguity in Internet forwarding, and it's what makes hierarchical aggregation (broad summaries + specific exceptions) work.

---

# 31. IPv6

## 31.1 Why IPv6 exists

IPv4's `2³² ≈ 4.3 billion` addresses were never going to cover a planet of smartphones, IoT devices, and always-on connections. CIDR and NAT (Part 6) delayed exhaustion but couldn't prevent it (the IANA pool depleted in 2011). **IPv6 (RFC 2460, 1998; current RFC 8200, 2017)** is the real fix: **128-bit addresses** → `2¹²⁸ ≈ 3.4 × 10³⁸` addresses — enough to assign more addresses to every grain of sand than there are atoms in a person, a number so vast that address scarcity simply ceases to be a design concern.

## 31.2 Address notation and abbreviation

128 bits, written as **eight groups of four hex digits** separated by colons:
`2001:0db8:0000:0000:0000:ff00:0042:8329`

Abbreviation rules:
- **Drop leading zeros** in each group: `2001:db8:0:0:0:ff00:42:8329`.
- **Replace one run of consecutive all-zero groups with `::`** (only **once** per address, to keep it unambiguous): `2001:db8::ff00:42:8329`.

> **Examples:** `::1` = loopback (IPv4's 127.0.0.1). `::` = unspecified (all zeros). `fe80::/10` = link-local. `2000::/3` = global unicast. `ff00::/8` = multicast.

## 31.3 The IPv6 header — simpler by design

```
 0                   1                   2                   3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|Version| Traffic Class |           Flow Label                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Payload Length        |  Next Header  |   Hop Limit   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                   Source Address (128 bits)                   |
+                                                               +
|                            ...                                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Destination Address (128 bits)                 |
+                            ...                                +
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Fixed 40 bytes**, just 8 fields (vs IPv4's 13+). Key changes and *why*:
- **No header checksum** — removed because link-layer CRCs (Part 3) and transport checksums (Part 7) already cover errors; dropping it saves per-hop recomputation (recall IPv4 recomputes its checksum every hop because of TTL).
- **No IHL** — header is fixed-length, so no need to state it.
- **No fragmentation fields in the base header** — routers **do not fragment** in IPv6; only the *source* may fragment (via an extension header), forcing senders to use **Path MTU Discovery**. This removes per-hop fragmentation work (a router bottleneck in IPv4).
- **Flow Label (20 bits)** — lets routers identify packets of a flow for QoS/special handling without deep inspection.
- **Next Header** — replaces IPv4's Protocol field and also chains **extension headers** (a flexible, extensible mechanism for options, replacing IPv4's clunky Options field).
- **Hop Limit** — renamed TTL (and now honestly a hop count, which IPv4's "TTL" always really was).

## 31.4 Address types — and no broadcast

IPv6 defines:
- **Unicast** — one interface.
- **Multicast** — a group of interfaces (one-to-many).
- **Anycast** — a group, but delivered to the **nearest** member (used for, e.g., DNS root servers and CDNs — Part 10).
- **No broadcast** — IPv6 *abolishes* broadcast (a frequent exam point), replacing it with multicast (which is more efficient — only interested hosts receive it, instead of flooding everyone). Functions that used broadcast in IPv4 (like ARP) are replaced by multicast-based **Neighbor Discovery (NDP**, Part 6).

## 31.5 Transition mechanisms

IPv4 and IPv6 aren't directly interoperable, so the (decades-long, still ongoing) migration uses:
- **Dual stack** — hosts/routers run both protocols simultaneously (the cleanest, preferred approach).
- **Tunneling** — encapsulate IPv6 packets inside IPv4 (or vice versa) to traverse the other network (e.g., 6to4, Teredo).
- **Translation** — **NAT64/DNS64** translate between IPv6-only and IPv4-only hosts.

## 31.6 IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits (~4.3 billion) | 128 bits (~3.4×10³⁸) |
| Notation | Dotted decimal | Hex, colon-separated, `::` shorthand |
| Header size | 20–60 bytes (variable) | **40 bytes (fixed)** |
| Header checksum | Yes (recomputed per hop) | **No** |
| Fragmentation | By source *and* routers | **Source only** (Path MTU Discovery) |
| Broadcast | Yes | **No** (multicast/anycast instead) |
| Address config | Manual / DHCP | SLAAC (autoconfig) / DHCPv6 |
| IPsec | Optional | Originally mandatory (now recommended) |
| ARP | ARP (broadcast) | NDP (multicast) |
| QoS | ToS/DSCP | Traffic Class + **Flow Label** |

---

### Interview Questions — IPv6

#### Easy

**Q. Compress the IPv6 address 2001:0db8:0000:0000:0000:0000:1428:57ab.**
*Difficulty: Easy · ~1 min*

- *Answer:* Drop leading zeros and collapse the run of zero groups with `::`: **`2001:db8::1428:57ab`**.

**Q. Does IPv6 have broadcast? What replaces it?**
*Difficulty: Easy · ~1 min*

- *Answer:* No — IPv6 has no broadcast. It uses **multicast** (deliver to a group; only interested hosts receive) and **anycast** (deliver to the nearest group member) instead, which are more efficient than flooding every host.

#### Medium

**Q. Why does the IPv6 header omit the checksum that IPv4 has?**
*Difficulty: Medium · ~3 min*

- *Technical:* The IPv4 header checksum is largely **redundant** with checks at adjacent layers: the **data link layer** already verifies each frame with a strong CRC (Part 3), and the **transport layer** (TCP/UDP) verifies end-to-end integrity with its own checksum. The IPv4 checksum also imposed a real cost — it had to be **recomputed at every router** because the TTL changes each hop. IPv6 designers judged the per-hop recomputation not worth the marginal protection, removed it, and rely on the link-layer CRC (per-hop) plus transport checksum (end-to-end). The result is faster router processing — one fewer field to validate and rewrite per packet.

#### Hard

**Q. IPv6 routers do not fragment packets — only the source can. What problem does this solve, what new requirement does it impose, and what breaks if that requirement isn't met?**
*Difficulty: Hard · ~5 min*

- *Technical:* In IPv4, any router along the path may fragment a packet too large for the next link's MTU. This is costly (routers must split packets, manage offsets, and recompute headers at line rate) and fragile (losing one fragment forces discarding the whole datagram; fragmentation is also a known attack vector). IPv6 **moves fragmentation entirely to the source**, removing this per-hop burden from routers (faster, simpler forwarding — supporting the streamlined header). The **new requirement**: the source must discover the smallest MTU along the entire path (the **Path MTU**) and size its packets accordingly, using **Path MTU Discovery (PMTUD)** — it sends a probe; if a link's MTU is too small, the router returns an **ICMPv6 "Packet Too Big"** message telling the source the link MTU, and the source reduces its packet size. **What breaks:** if those ICMPv6 messages are filtered (e.g., an overly aggressive firewall blocking all ICMP — a common misconfiguration), PMTUD fails silently — the source never learns to shrink its packets, the oversized packets are dropped at the small-MTU link with no feedback reaching the sender, and the connection hangs (the infamous "PMTUD black hole"). This is a real operational hazard and the reason "don't blanket-block ICMP" is networking lore.

---

# Part 4 Numericals — Solved Set

### N1. Address count from prefix
*How many total and usable addresses in a /27?*
- Host bits = 32 − 27 = 5 → total = `2⁵ = 32`, usable = `32 − 2 = 30`.

### N2. Identify network and broadcast
*For 192.168.5.130/26, find network, broadcast, host range.*
- /26 → mask 255.255.255.192, block = 64. Multiples: 0,64,128,192. 130 ∈ [128,192) → **network 192.168.5.128**, **broadcast 192.168.5.191**, hosts .129–.190.

### N3. Subnets and hosts
*Given 172.20.0.0/16 subnetted to /20, how many subnets and hosts each?*
- Borrowed = 20 − 16 = 4 → `2⁴ = 16` subnets. Host bits = 32 − 20 = 12 → `2¹² − 2 = 4094` hosts/subnet.

### N4. Prefix for a host requirement
*Smallest prefix to support 1000 hosts on one subnet?*
- `2^h − 2 ≥ 1000 ⇒ h = 10` (1022). Prefix = 32 − 10 = **/22**.

### N5. CIDR aggregation
*Aggregate 172.16.0.0/24 through 172.16.7.0/24 (eight consecutive /24s).*
- Third octet 0–7 = 00000000…00000111; common bits = 5 (`00000`), varying last 3. Common prefix = 16 + 5 = **/21** → **172.16.0.0/21** (covers third octet 0–7, 2048 addresses).

### N6. Longest prefix match
*Table: 0.0.0.0/0→A, 192.168.0.0/16→B, 192.168.1.0/24→C. Destination 192.168.1.77?*
- Matches /0, /16, /24; LPM picks **/24 → C**.

### N7. Fragmentation
*2400-byte datagram (incl. 20-byte header) over MTU 620. Fragments?*
- Data = 2380. Max data/frag = 620 − 20 = 600 → multiple of 8 = **600** (600/8=75). Frags: 600,600,600,580 (=2380). Offsets 0, 75, 150, 225; MF = 1,1,1,0. **4 fragments.**

### N8. VLSM fit check
*Can 192.168.1.0/24 serve subnets of 60, 60, 30, 12 hosts plus a /30 link?*
- 60→/26 (62) ×2 = 128 addrs (.0–.127); 30→/27 (30) = 32 (.128–.159); 12→/28 (14) = 16 (.160–.175); /30 = 4 (.176–.179). Total 180 ≤ 256 → **fits**, with .180–.255 spare.

---

# Part 4 Cheat Sheet

## Core formulas
- **Subnets** = `2^(borrowed bits)`. **Usable hosts** = `2^(host bits) − 2`.
- **Block size** = `256 − mask_octet` (in the boundary octet) — the fastest method.
- **Prefix for H hosts:** smallest `h` with `2^h − 2 ≥ H`; prefix = `32 − h`.
- **Network** = host bits all 0. **Broadcast** = host bits all 1.
- **Aggregation:** common prefix length of contiguous, aligned blocks.
- **Forwarding rule:** **Longest Prefix Match** (most specific route wins).

## Prefix ↔ mask ↔ hosts (memorize)
| Prefix | Mask | Block | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | .128 | 128 | 126 |
| /26 | .192 | 64 | 62 |
| /27 | .224 | 32 | 30 |
| /28 | .240 | 16 | 14 |
| /29 | .248 | 8 | 6 |
| /30 | .252 | 4 | 2 |

## Classful & special
- A: 1–126 (/8) · B: 128–191 (/16) · C: 192–223 (/24) · D: 224–239 (multicast) · E: 240–255 (reserved). (127 = loopback.)
- Private (RFC 1918): 10/8, 172.16/12, 192.168/16. APIPA: 169.254/16.
- Protocol numbers: **1 ICMP, 6 TCP, 17 UDP**, 2 IGMP, 89 OSPF.

## IPv4 vs IPv6 quick contrasts
- IPv4 32-bit / IPv6 128-bit. IPv4 header 20–60 B variable / IPv6 40 B fixed.
- IPv6: **no checksum, no router fragmentation, no broadcast** (multicast + anycast), Flow Label, NDP replaces ARP.

## Facts students forget
- Fragment offset is in **8-byte units** → fragment data (except last) is a multiple of 8.
- IPv4 header checksum covers **header only** and is **recomputed every hop** (TTL changes).
- In a classless world, **trust the mask, not the class.**
- VLSM: **allocate largest subnets first.**
- `/31` (RFC 3021) uses both addresses on point-to-point links; `/32` = host route.
- LPM: a more specific route **always** overrides a summary.

---

# Part 4 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 5 (network layer, IP, addressing, fragmentation).
- Kurose & Ross — Ch. 4 (the data plane: IP, addressing, NAT, IPv6) — best for the routing/forwarding distinction.
- Forouzan, *Data Communications and Networking* — the definitive subnetting/CIDR worked-problem source for GATE-style drilling.
- Comer, *Internetworking with TCP/IP, Vol. 1* — deep on IP internals.

**Primary sources / standards**
- **RFC 791** (IPv4), **RFC 950** (subnetting), **RFC 1918** (private addresses), **RFC 1519 / RFC 4632** (CIDR), **RFC 3021** (/31 links).
- **RFC 8200** (IPv6, obsoletes 2460), **RFC 4291** (IPv6 addressing architecture), **RFC 8201** (Path MTU Discovery for IPv6).

**Practice & tools**
- `subnetting.net` and Cisco's subnetting practice for timed drills (essential — subnetting is a *speed* skill for placement tests).
- Linux: `ipcalc 192.168.1.0/26`, `ip addr`, `ip route`. Cisco: `ip subnet-zero`, `show ip route` (and the LPM behavior in the routing table).

**Lectures**
- Stanford CS144 (IP and the network layer); NPTEL *Computer Networks* (extensive subnetting numericals aligned to Indian curricula/GATE); MIT 6.829 (addressing and routing architecture).

---

> **End of Part 4.** You now own the addressing foundation of the entire Internet: the IPv4/IPv6 headers, the classful → classless evolution, and — most importantly for exams — the full subnetting/VLSM/CIDR arithmetic with the block-size method and longest-prefix matching. Drill the numericals against a timer; in placement and GATE settings, subnetting is scored on *speed*, not just correctness.
>
> **Next in sequence: Part 5 — Routing.** Now that packets are addressed, *how do routers decide where to send them?* Part 5 covers static vs dynamic routing, the two great families (distance-vector vs link-state), the algorithms behind them worked with full dry runs (**Bellman-Ford** and **Dijkstra**), and the real protocols that implement them — **RIP**, **OSPF**, and the protocol that glues the whole Internet together, **BGP**. Say "continue" and I'll build it.
