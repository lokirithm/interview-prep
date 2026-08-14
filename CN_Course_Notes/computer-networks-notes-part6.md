# Computer Networks — Complete Course Notes

## Continuation (Part 6) — Helper Protocols: ICMP, ARP, RARP, DHCP, NAT

> **This is Part 6 of the multi-part build.** Parts 4 and 5 built the network layer's grand machinery — addressing and routing — but quietly assumed several things that don't happen by magic: that a host *has* an IP address, that it knows the *MAC address* to put on the next-hop frame, that errors can be *reported*, and that the address space *stretches* far enough to go around. This part covers the unglamorous but essential protocols that make those assumptions true. They are the "plumbing" of IP — rarely discussed in headlines, constantly at work in every packet you send.
>
> Several threads from earlier parts converge and complete here. Part 1's deep observation — that **MAC addresses change at every hop while IP addresses stay constant** — finally gets its mechanism: **ARP**. Part 4's **IPv4 exhaustion** crisis finds its real-world stopgap: **NAT** (which, as Part 1 foreshadowed, *deliberately breaks the end-to-end principle*). And Part 4's **TTL** field and IPv6's **Path MTU Discovery** find the protocol that carries their messages: **ICMP**. I end the part with a synthesis walkthrough — the full life of a packet from a host booting up — because that "what actually happens" question is where these protocols stop being isolated facts and become a working system.

---

## Contents (Part 6)

- [40. ICMP — Internet Control Message Protocol](#40-icmp--internet-control-message-protocol)
- [41. ARP — Address Resolution Protocol](#41-arp--address-resolution-protocol)
- [42. RARP — Reverse ARP (and why it died)](#42-rarp--reverse-arp-and-why-it-died)
- [43. DHCP — Dynamic Host Configuration Protocol](#43-dhcp--dynamic-host-configuration-protocol)
- [44. NAT — Network Address Translation](#44-nat--network-address-translation)
- [Synthesis: The Full Life of a Packet](#synthesis-the-full-life-of-a-packet)
- [Part 6 Cheat Sheet](#part-6-cheat-sheet)
- [Part 6 Further Reading](#part-6-further-reading)

---

# 40. ICMP — Internet Control Message Protocol

## 40.1 The problem: IP can't talk about itself

IP is best-effort and silent (Part 4) — it drops packets without explanation. But the network *needs* a way to report problems ("your packet's TTL expired," "that host is unreachable," "the packet was too big for a link") and to support diagnostics ("are you alive?", "what path did my packet take?"). IP itself has no mechanism for this — so **ICMP (RFC 792)** is the companion protocol that carries control and error messages *about* IP, on behalf of IP.

> **A subtle layering point examiners probe:** ICMP messages are *carried inside IP packets* (protocol number **1** in the IP header), so ICMP technically rides *on* IP — yet it is considered an integral *part of the network layer*, not a layer above it, because its whole job is to manage IP itself. It's IP's feedback channel. (And ICMP error messages are *not* themselves acknowledged or retransmitted — ICMP is as best-effort as the IP it reports on; an ICMP error can itself be lost.)

## 40.2 Message format and key types

ICMP messages share a simple format: **Type (8 bits) · Code (8 bits) · Checksum (16 bits) · rest (varies by type)**. The Type/Code pair identifies the message; error messages also include the **IP header + first 8 bytes** of the offending packet, so the sender can tell *which* of its packets caused the error.

| Type | Name | Purpose |
|---|---|---|
| **0** | Echo Reply | Response to a ping |
| **3** | Destination Unreachable | Codes: 0 net, 1 host, 3 **port** unreachable, 4 **fragmentation needed + DF set** (critical for PMTUD!) |
| 4 | Source Quench | (Deprecated) primitive congestion signal |
| 5 | Redirect | "Use a better gateway for this destination" |
| **8** | Echo Request | The ping probe |
| **11** | Time Exceeded | Code 0: **TTL hit 0 in transit** (the engine of traceroute); code 1: reassembly timeout |
| 12 | Parameter Problem | Malformed IP header |
| 13/14 | Timestamp Request/Reply | Clock/RTT measurement |

## 40.3 ping — reachability via Echo

`ping` sends an **ICMP Echo Request (Type 8)**; the target replies with an **Echo Reply (Type 0)**. From the round trip, ping reports **reachability** and **RTT**. If no reply, the host may be down, unreachable, or filtering ICMP (many firewalls drop pings — so "no ping reply" does *not* prove a host is down, a common misreading).

```
  Host A                          Host B
    │   ICMP Echo Request (Type 8)   │
    │ ─────────────────────────────► │
    │   ICMP Echo Reply  (Type 0)    │
    │ ◄───────────────────────────── │
    │  RTT measured from send→reply  │
```

## 40.4 traceroute — path discovery via TTL + Time Exceeded

A beautiful hack that repurposes the TTL field (Part 4). To map the path to a destination, traceroute sends packets with **deliberately small, increasing TTLs**:
1. Send a probe with **TTL = 1**. The *first* router decrements it to 0, discards the packet, and returns an **ICMP Time Exceeded (Type 11)** — revealing router 1's identity and RTT.
2. Send **TTL = 2** → the *second* router returns Time Exceeded → reveals router 2.
3. Continue incrementing until a probe reaches the destination (which returns a Port Unreachable or Echo Reply instead), mapping the *entire path hop by hop*.

```
  Probe TTL=1 ─► R1 (TTL→0) ─► ICMP Time Exceeded from R1
  Probe TTL=2 ─► R1 ─► R2 (TTL→0) ─► ICMP Time Exceeded from R2
  Probe TTL=3 ─► R1 ─► R2 ─► R3 (TTL→0) ─► Time Exceeded from R3
  Probe TTL=4 ─► ... ─► Destination ─► Port Unreachable / Echo Reply  (done)
```

> **Implementation nuance worth knowing:** classic Unix `traceroute` sends **UDP** packets to high, unlikely ports and relies on the destination returning **ICMP Port Unreachable (Type 3, Code 3)** to know it arrived; Windows `tracert` uses **ICMP Echo** probes instead. Either way, the *intermediate* hops are discovered identically — via Time Exceeded. This is one of the most elegant diagnostic uses of an existing field in all of networking.

## 40.5 ICMPv6 — expanded role

In IPv6, ICMP (**ICMPv6, RFC 4443**) does far more: besides errors and echo, it carries **Neighbor Discovery (NDP)** — *replacing ARP* (§41) — plus **Router Solicitation/Advertisement** (autoconfiguration), and **"Packet Too Big"** (Type 2), which is **mandatory for Path MTU Discovery** since IPv6 routers don't fragment (Part 4, §31). This is why blocking all ICMPv6 breaks IPv6 catastrophically — far more than blocking ICMPv4 hurts IPv4.

---

### Interview Questions — ICMP

#### Easy

**Q. What two ICMP message types does `ping` use?**
*Difficulty: Easy · ~1 min*

- *Answer:* **Echo Request (Type 8)** sent by the pinging host, and **Echo Reply (Type 0)** returned by the target. The round trip gives reachability and RTT.

**Q. Why might a host that's up not respond to ping?**
*Difficulty: Easy · ~1 min*

- *Answer:* Because a firewall or the host itself may be configured to **drop or block ICMP Echo** requests. "No ping reply" therefore does not prove a host is down — it only means no Echo Reply came back, which could be filtering rather than failure.

#### Medium

**Q. Explain how traceroute discovers each hop on the path.**
*Difficulty: Medium · ~3 min*

- *Technical:* Traceroute exploits the **TTL** field. It sends a probe with TTL=1; the first router decrements TTL to 0, discards it, and returns an **ICMP Time Exceeded (Type 11)** message — identifying that router. It then sends TTL=2 (the second router responds), TTL=3, and so on, incrementing the TTL by one each round so the packet expires one hop further along each time, eliciting a Time Exceeded from each successive router. When a probe finally reaches the destination, the destination returns a different message (Port Unreachable for UDP-based traceroute, or Echo Reply for ICMP-based), signaling the path is fully mapped. Multiple probes per TTL give per-hop RTT statistics.

#### Hard

**Q. ICMP "Fragmentation Needed and DF set" (Type 3, Code 4) is central to Path MTU Discovery. Explain the mechanism and the failure mode when these messages are blocked.**
*Difficulty: Hard · ~5 min*

- *Technical:* In Path MTU Discovery (PMTUD), a host sends IP packets with the **Don't Fragment (DF)** bit set, probing for the largest packet that traverses the path without fragmentation. If a packet is too big for some link's MTU, that router — forbidden by DF from fragmenting — **discards it and returns ICMP Type 3 Code 4 ("Fragmentation Needed and DF set")**, which (per RFC 1191) includes the **next-hop MTU**. The source reads this, reduces its packet size to fit, and retries. This lets the source learn the path MTU without ever fragmenting. **Failure mode (the "PMTUD black hole"):** if a firewall along the path blocks ICMP (a common but misguided "security" measure), the Type 3 Code 4 messages never reach the source. The oversized DF packets are silently dropped at the small-MTU link, but the sender receives *no feedback* — it has no idea its packets are too big, keeps sending them, and they keep vanishing. Small packets (handshakes) succeed, but large data transfers stall mysteriously: the connection establishes then **hangs**. This is precisely why "don't blanket-block ICMP" is networking lore — the same lesson as IPv6's even more fragile dependence on ICMPv6 Packet Too Big (Part 4, §31), since IPv6 routers can't fragment at all. The fix is to allow at least the PMTUD-related ICMP types through firewalls.

---

# 41. ARP — Address Resolution Protocol

## 41.1 The problem: the IP-to-MAC gap

Here is the gap Part 1 promised to fill. To send a packet, a host has the destination **IP address** (Layer 3). But to actually transmit a frame on the local network, it needs the destination **MAC address** (Layer 2) — and IP addresses and MAC addresses have no algorithmic relationship; you can't compute one from the other. **ARP (RFC 826)** bridges this gap: given an IP address on the *local* network, it discovers the corresponding MAC address.

> **The crucial subtlety (the Part 1 payoff):** a host ARPs for the MAC of the **next hop on its own subnet**, *not* the ultimate destination. If the destination is on the same subnet, that's the destination's MAC. If the destination is *remote* (another subnet), the next hop is the **default gateway (router)**, so the host ARPs for the *gateway's* MAC. This is *exactly why* the destination MAC changes at every hop (Part 1, §7): each device ARPs only for the next link-local hop. The IP destination stays constant; the MAC is resolved fresh at each hop via ARP.

## 41.2 The mechanism

ARP operates between Layers 2 and 3 (sometimes called "Layer 2.5"). The exchange:
1. Host A wants to send to IP `X` (on its subnet) but doesn't know X's MAC.
2. A **broadcasts** an **ARP Request**: "Who has IP `X`? Tell `A` (here's my MAC)." Sent to MAC broadcast `FF:FF:FF:FF:FF:FF`, so every host on the subnet sees it.
3. The host that owns IP `X` replies with a **unicast ARP Reply**: "IP `X` is at MAC `Y`." (Other hosts ignore the request.)
4. A caches the mapping `X → Y` in its **ARP cache** (with a timeout, typically minutes) and sends the frame. Future packets to X skip the broadcast.

```
  A broadcasts:  "Who has 192.168.1.5? Tell 192.168.1.2"   → FF:FF:FF:FF:FF:FF
                 (every host on the subnet receives it)
  Host .5 unicasts back: "192.168.1.5 is at AA:BB:CC:DD:EE:FF"
  A caches:  192.168.1.5 → AA:BB:CC:DD:EE:FF
```

> **Request is broadcast, reply is unicast** — a frequently-tested asymmetry. The request must be broadcast (A doesn't yet know who has X), but the reply can be unicast (the replier learned A's MAC *from the request itself*, which carried A's MAC).

## 41.3 ARP packet fields and variants

ARP packet carries: Hardware Type (Ethernet=1), Protocol Type (IPv4=0x0800), HW/protocol address lengths, **Operation** (1=request, 2=reply), and the sender/target hardware and protocol addresses.

- **Gratuitous ARP:** a host broadcasts an ARP for *its own* IP (unsolicited). Uses: detect **duplicate IP addresses** (if someone replies, there's a conflict), and **update** others' caches after a MAC change (e.g., failover to a backup router with the same IP).
- **Proxy ARP:** a router answers ARP requests *on behalf of* hosts on another subnet, making remote hosts appear local — a legacy technique, mostly superseded by proper routing.

## 41.4 ARP spoofing — the security hole

ARP has **no authentication** — a host believes any ARP reply it receives. An attacker can send **forged ARP replies** ("the gateway's IP is at *my* MAC"), poisoning victims' caches so their traffic flows through the attacker — a **man-in-the-middle** attack (**ARP spoofing/poisoning**). This is a foundational LAN attack (basis of tools like `ettercap`), and a reason switches deploy **Dynamic ARP Inspection (DAI)** and why sensitive setups use static ARP entries. ARP's trust-by-default design — fine for the cooperative LANs of 1982 (RFC 826) — is a liability on modern shared networks.

---

### Interview Questions — ARP

#### Easy

**Q. What does ARP resolve, and in which direction?**
*Difficulty: Easy · ~1 min*

- *Answer:* ARP resolves a known **IP address (Layer 3) into the corresponding MAC address (Layer 2)** for a host on the *local* network. (The reverse — MAC to IP — was the job of the obsolete RARP, now DHCP.)

**Q. Is an ARP request broadcast or unicast? What about the reply?**
*Difficulty: Easy · ~1 min*

- *Answer:* The **request is broadcast** (the sender doesn't yet know who owns the target IP, so it must ask everyone). The **reply is unicast** (the replier already learned the requester's MAC from the request packet, so it can answer directly).

#### Medium

**Q. When a host sends to an IP on a *different* subnet, whose MAC address does it ARP for, and why?**
*Difficulty: Medium · ~3 min*

- *Technical:* It ARPs for the **default gateway's (router's) MAC address**, not the remote destination's. The host compares the destination IP against its own subnet mask; finding it's *off-subnet*, it knows the packet must go to the router first. ARP only works *within* a single broadcast domain — you can't ARP for a host on another subnet (the broadcast wouldn't reach it). So the host frames the packet with the **destination IP unchanged** (the remote host) but the **destination MAC = the gateway's MAC**. The router receives the frame, strips it, looks up the destination IP, and ARPs (or already knows) the *next* hop's MAC, re-framing the packet — which is exactly why the MAC changes every hop while the IP stays constant (Part 1). This is the single most important ARP concept and a very common interview probe.

#### Hard

**Q. Explain an ARP spoofing attack step by step, and why ARP's design makes it possible.**
*Difficulty: Hard · ~5 min*

- *Technical:* ARP has **no authentication and is stateless** — a host accepts and caches any ARP reply it receives, even unsolicited ones, and even if it never sent a request (most implementations cache "gratuitous" replies). An attacker on the same LAN exploits this: (1) the attacker sends a **forged ARP reply** to the victim claiming "the *gateway's* IP (e.g., 192.168.1.1) is at *the attacker's* MAC address"; the victim caches this, so all the victim's outbound traffic (destined for the gateway) is now sent to the attacker's MAC. (2) The attacker sends another forged reply to the *gateway* claiming "the *victim's* IP is at the attacker's MAC," so return traffic also flows through the attacker. (3) The attacker now sits in the middle — a **man-in-the-middle** — and forwards traffic between victim and gateway (to stay transparent) while reading or modifying it. **Why it works:** ARP was designed in 1982 (RFC 826) for small, trusted, cooperative LANs where the idea of a malicious participant wasn't in scope; it has no mechanism to verify that an ARP reply is truthful or that it corresponds to a real request. **Defenses:** **Dynamic ARP Inspection (DAI)** on switches (validates ARP against a trusted DHCP-snooping binding table and drops forgeries), **static ARP entries** for critical addresses, and end-to-end encryption (TLS — Part 9) so that even successful MITM yields unreadable traffic. ARP spoofing is a textbook example of a protocol whose trust assumptions were valid at design time but became dangerous as networks grew adversarial.

---

# 42. RARP — Reverse ARP (and why it died)

## 42.1 The problem it solved (briefly)

**RARP (RFC 903)** is the *reverse* of ARP: it resolves a **MAC address into an IP address**. Its use case: **diskless workstations** in the 1980s that had no storage to remember their own IP, but knew their (hardware-burned) MAC. At boot, such a machine would broadcast a RARP request — "I'm MAC `Y`; what's my IP?" — and a **RARP server** (holding a MAC→IP table) would reply with the assigned IP.

## 42.2 Why it died — and what replaced it

RARP was crippled by limitations that BOOTP and then **DHCP** (§43) fixed:
- **It only provided an IP address** — nothing else. A host also needs a *subnet mask, default gateway, and DNS server* to be useful; RARP gave none of these.
- **It operated at the link layer (Layer 2)** using MAC broadcasts, so it **couldn't cross routers** — you needed a RARP server on *every subnet* (no relaying).
- **Manual server configuration** — an administrator had to maintain the MAC→IP table by hand.

**BOOTP (Bootstrap Protocol)** improved on this (worked over IP/UDP, could be relayed across subnets, provided more config), and **DHCP** generalized BOOTP into the flexible, dynamic, fully-featured system used universally today. RARP is now purely historical — included in syllabi to contrast with DHCP and to complete the ARP/RARP symmetry.

## 42.3 ARP vs RARP

| Property | ARP | RARP |
|---|---|---|
| Resolves | IP → MAC | MAC → IP |
| Who needs it | Any host sending to a local IP | Diskless host learning its own IP at boot |
| Provides | A MAC address | Just an IP (nothing else) |
| Crosses routers? | No (local broadcast) | No (local broadcast) |
| Status | **Active, essential** | **Obsolete** (→ BOOTP → DHCP) |

---

### Interview Questions — RARP

#### Easy

**Q. What does RARP do, and what replaced it?**
*Difficulty: Easy · ~1 min*

- *Answer:* RARP resolves a **MAC address into an IP address**, used by diskless workstations to learn their own IP at boot. It was replaced by **BOOTP and then DHCP**, which provide not just an IP but the full configuration (mask, gateway, DNS) and can work across subnets.

#### Medium

**Q. Why was RARP inadequate compared to DHCP?**
*Difficulty: Medium · ~3 min*

- *Technical:* Three core inadequacies. (1) RARP supplied **only an IP address** — but a usable host also needs a subnet mask, default gateway, and DNS server, which RARP couldn't provide. (2) RARP ran at the **link layer using MAC broadcasts**, so it couldn't be relayed across routers — every subnet needed its own RARP server. (3) It required **manual maintenance** of a MAC→IP mapping table. DHCP fixes all three: it runs over UDP/IP and can be **relayed across subnets** (one central server serves many subnets via relay agents), it delivers a **complete configuration** (IP, mask, gateway, DNS, lease, and dozens of options), and it allocates addresses **dynamically from a pool** with no per-host manual mapping. DHCP is essentially RARP's job done properly and generalized.

---

# 43. DHCP — Dynamic Host Configuration Protocol

## 43.1 The problem: configuration at scale

Every host needs an IP address, subnet mask, default gateway, and DNS server(s) to function. Configuring these by hand on thousands of devices — laptops, phones, IoT gadgets that come and go — is hopeless. **DHCP (RFC 2131)** automates it: a host plugs in, asks the network, and is handed a complete, time-limited configuration. It's the protocol that makes "connect to Wi-Fi and it just works" possible.

## 43.2 The DORA process

DHCP's four-step exchange is universally remembered as **DORA**:

1. **D — DHCP Discover.** The client has *no IP yet*, so it **broadcasts** (source `0.0.0.0`, destination `255.255.255.255`) "Is there a DHCP server out there?"
2. **O — DHCP Offer.** Any DHCP server(s) that hear it **offer** an available IP address plus configuration (mask, gateway, DNS, lease time).
3. **R — DHCP Request.** The client **broadcasts** a request for *one specific offered* address. (Broadcast — not unicast — so that *other* servers whose offers were declined learn the client chose someone else and can reclaim their reserved addresses.)
4. **A — DHCP Acknowledge.** The chosen server **confirms (ACK)**, finalizing the lease; the client configures itself.

```
  Client (0.0.0.0)                    DHCP Server
    │  ── DHCP DISCOVER (broadcast) ──────►  │   "Anyone there?"
    │  ◄────── DHCP OFFER ──────────────────  │   "Take 192.168.1.50, here's config"
    │  ── DHCP REQUEST (broadcast) ────────►  │   "I'll take that one"
    │  ◄────── DHCP ACK ────────────────────  │   "Confirmed, lease 24h"
    │  (client now configured)               │
```

- **Transport:** UDP. **Client port 68, server port 67.** (The client uses broadcast in Discover/Request because it has no IP to receive a unicast reply yet.)

## 43.3 Leases, renewal, and relay

- **Lease:** DHCP addresses are *leased* for a finite time, not owned. The client must **renew** before expiry. Renewal timers: at **T1 (50% of lease)** the client tries to renew *unicast* with its current server; at **T2 (~87.5%)**, if that failed, it **rebinds** (broadcasts to any server). If the lease fully expires, the client must release the address and start over with Discover. Leasing lets a finite pool serve a churning population — addresses freed by departed devices are reused.
- **DHCP Relay Agent:** since Discover is a broadcast (which routers don't forward), a client on a different subnet from the server would be stranded. A **relay agent** (often the router itself) catches the broadcast and **forwards it as unicast** to a central DHCP server, then relays the reply back — so **one central server can serve many subnets** (the key advantage RARP lacked, §42).

## 43.4 Allocation modes

- **Dynamic:** addresses leased from a pool, reused as clients come and go (the common case).
- **Automatic:** a permanent address assigned from the pool on first contact.
- **Manual (reservation):** a specific IP tied to a specific MAC (for servers/printers that need a stable address but still want centralized config).

---

### Interview Questions — DHCP

#### Easy

**Q. What does DORA stand for and what ports does DHCP use?**
*Difficulty: Easy · ~1 min*

- *Answer:* **D**iscover, **O**ffer, **R**equest, **A**cknowledge — the four-step DHCP exchange. DHCP uses **UDP**, with the **server on port 67** and the **client on port 68**.

**Q. Why does the client use broadcast in the Discover message?**
*Difficulty: Easy · ~1 min*

- *Answer:* Because at that point the client **has no IP address yet** and doesn't know any DHCP server's address, so it can't send a unicast. It broadcasts (to 255.255.255.255 from 0.0.0.0) so any server on the segment hears the request.

#### Medium

**Q. Why is the DHCP Request (step 3) broadcast rather than unicast, even though the client now knows which server it wants?**
*Difficulty: Medium · ~3 min*

- *Technical:* Multiple DHCP servers may each have sent an Offer, each *reserving* an address for the client. By broadcasting the Request (which names the chosen server and address), the client simultaneously (1) tells the *chosen* server "I accept your offer," and (2) **implicitly tells all the *other* servers their offer was declined**, so they can **release the addresses they had tentatively reserved** back into their pools. If the Request were unicast to only the chosen server, the other servers would never learn they were rejected and would hold those reserved addresses until the reservation timed out — wasting addresses. The broadcast is a deliberate efficiency mechanism for multi-server environments.

#### Hard

**Q. A client is on a subnet with no local DHCP server; the server is several routers away. How does it still get an address, given that Discover is a broadcast?**
*Difficulty: Hard · ~4 min*

- *Technical:* Routers do **not** forward broadcasts (they bound broadcast domains — Part 3), so a broadcast Discover would never reach a server on another subnet. The solution is a **DHCP Relay Agent** (typically configured on the client's local router, via Cisco's `ip helper-address` or equivalent). The relay agent listens for DHCP broadcasts on the local subnet; when it hears a Discover, it **converts it to a unicast** packet addressed to the configured central DHCP server's IP and forwards it across the routed network. Crucially, the relay agent also **inserts the subnet's gateway IP into the DHCP `giaddr` field**, so the server knows *which subnet* the request came from and can therefore select an address from the **correct address pool** for that subnet. The server's reply is sent back (unicast) to the relay agent, which delivers it to the client. This lets a *single central DHCP server* serve *many subnets* — the scalability that RARP fundamentally lacked (it was link-layer-only and couldn't be relayed, §42). It's also why large enterprises run one or two redundant DHCP servers for the whole campus rather than one per subnet.

---

# 44. NAT — Network Address Translation

## 44.1 The problem: not enough IPv4 addresses

Part 4 established the IPv4 exhaustion crisis: ~4.3 billion addresses for a world of far more devices. IPv6 is the real fix, but its deployment has taken decades. The *practical* stopgap that actually carried the Internet through exhaustion is **NAT (RFC 3022)**: let many devices on a private network **share a small number of public addresses** by *translating* between private and public addresses at the network's edge. Your home router does this right now — dozens of devices behind it all share the single public IP your ISP gave you.

## 44.2 How NAT works (PAT — the common case)

The dominant form is **PAT (Port Address Translation)**, also called **NAT overload** or **IP masquerading**: *many* private IPs share *one* public IP, disambiguated by **port numbers**. The NAT device maintains a **translation table** mapping `(private IP : port) ↔ (public IP : port)`.

> **Worked example.** Private network `192.168.1.0/24` behind a router with public IP `203.0.113.5`. Two internal hosts open connections to a web server `93.184.216.34:80`:
>
> | Inside (private) | Translated to (public) | Destination |
> |---|---|---|
> | 192.168.1.10:3344 | 203.0.113.5:**50001** | 93.184.216.34:80 |
> | 192.168.1.11:3344 | 203.0.113.5:**50002** | 93.184.216.34:80 |
>
> **Outbound:** the router rewrites the source `192.168.1.10:3344` → `203.0.113.5:50001` and records the mapping. **Inbound:** the reply arrives at `203.0.113.5:50001`; the router looks up the table, finds it maps to `192.168.1.10:3344`, rewrites the destination, and forwards it inside. Note both internal hosts used the *same* source port 3344 — the NAT distinguishes their flows by assigning *different public ports* (50001 vs 50002). This is how one public IP can serve thousands of simultaneous internal connections: the 16-bit port field gives ~65,000 distinguishable flows per public IP.

```
Internal                  NAT Router (203.0.113.5)            Internet
192.168.1.10:3344 ──────► [rewrite src → 203.0.113.5:50001] ──────► server:80
192.168.1.10:3344 ◄────── [rewrite dst ← 203.0.113.5:50001] ◄────── server:80
        (translation table demuxes return traffic by public port)
```

## 44.3 Types of NAT

| Type | Mapping | Use |
|---|---|---|
| **Static NAT** | One private ↔ one public (fixed) | Expose an internal server at a stable public IP |
| **Dynamic NAT** | Private mapped to *any free* public from a pool | Share a pool among more hosts than addresses |
| **PAT / NAT overload** | **Many private → one public**, by port | **Home/most networks** — the common case |

## 44.4 What NAT breaks — and why it matters (the Part 1 payoff)

NAT is a textbook violation of the **end-to-end principle** (Part 1) — it puts **per-flow translation state in the middle of the network**, breaking the assumption that an IP address uniquely and globally identifies an endpoint. The consequences are real:

- **Breaks inbound-initiated connections.** An external host can't initiate a connection to an internal host, because there's no translation table entry yet (and the internal host has no public address). This is why you need **port forwarding** to run a server behind NAT — and, incidentally, why NAT provides a *crude firewall-like* side effect (unsolicited inbound traffic has nowhere to go).
- **Breaks peer-to-peer and some protocols.** Apps where both ends are behind NAT (P2P, VoIP/SIP) can't directly connect. Worse, protocols that **embed IP addresses in their payload** (FTP active mode, SIP) break because NAT rewrites the *header* addresses but not the *payload* ones, creating a mismatch — requiring **Application Layer Gateways (ALGs)** to fix up the payload, or workarounds.
- **NAT traversal techniques** arose to cope: **STUN/TURN/ICE** (let peers discover their public mapping and relay if needed — used by WebRTC), **UPnP/NAT-PMP** (let apps request port mappings automatically), and **hole punching**.
- **CGN (Carrier-Grade NAT)** — ISPs increasingly NAT their *customers* too (a second NAT layer), exhausting the trick further and compounding the breakage.

> **The honest verdict on NAT:** it was a brilliant, pragmatic hack that bought IPv4 decades of extra life and incidentally improved security posture — but it did so by *breaking the Internet's core architectural promise* (every host globally addressable and reachable), creating a tangle of traversal workarounds that complicate every peer-to-peer application. NAT is the clearest real-world illustration of the trade-off Part 1 named: violating the end-to-end principle solves an immediate problem (address scarcity) at a lasting architectural cost (loss of universal reachability). IPv6's vast address space is partly motivated by a desire to **eliminate the need for NAT** and restore end-to-end addressing — though, ironically, some argue for keeping NAT-like edges even in IPv6 for the security/privacy side effects.

---

### Interview Questions — NAT

#### Easy

**Q. What problem does NAT solve, and what is PAT?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* NAT lets many devices on a private network **share a small number of public IP addresses**, mitigating IPv4 exhaustion. **PAT (Port Address Translation / NAT overload)** is the common form where *many* private IPs share a *single* public IP, distinguished by assigning each flow a different **port number** in the translation table — this is what home routers do.

#### Medium

**Q. How does a NAT device know which internal host an inbound reply belongs to, when many hosts share one public IP?**
*Difficulty: Medium · ~3 min*

- *Technical:* It uses the **translation table** built during outbound traffic. When an internal host sends out a packet, the NAT rewrites the source `(private IP : port)` to `(public IP : unique public port)` and **records the mapping**. When a reply arrives, it's addressed to `(public IP : that unique public port)`; the NAT looks up the table by the **destination port** to find the original `(private IP : port)`, rewrites the destination accordingly, and forwards it inside. The uniqueness of the assigned public port per flow is what lets the NAT demultiplex returning traffic back to the correct internal host — with a 16-bit port field giving ~65,000 simultaneous flows per public IP. The NAT can only do this for **outbound-initiated** flows, because only those create table entries — which is why unsolicited inbound connections fail without explicit port forwarding.

#### Hard

**Q. NAT is described as "breaking the end-to-end principle." Explain what this means concretely and the categories of applications it breaks.**
*Difficulty: Hard · ~5 min*

- *Technical:* The **end-to-end principle** (Part 1) holds that the network core should be simple and stateless, with intelligence at the endpoints, and it relies on the assumption that an IP address **globally and uniquely identifies a reachable endpoint**. NAT **violates this** by introducing **per-flow translation state in the middle of the network** and by making an internal host's address *non-global* and *not directly reachable* from outside — the host's real identity is hidden behind a shared public address. Concretely this breaks: (1) **Inbound-initiated connections** — an outside host can't reach an internal host because no translation entry exists until the *internal* host initiates, so you can't run a publicly reachable server behind NAT without manual **port forwarding**. (2) **Peer-to-peer applications** where *both* endpoints are behind NAT (file sharing, online gaming, direct VoIP) — neither can initiate to the other's non-routable address, requiring traversal tricks (**STUN/TURN/ICE**, hole punching) or relays. (3) **Protocols that embed IP addresses in their payload** — e.g., **FTP active mode** and **SIP** carry IP/port info *inside* the data, but NAT only rewrites the IP *header*, leaving the payload addresses pointing at unroutable private IPs; this mismatch breaks the protocol unless a NAT-aware **Application Layer Gateway** rewrites the payload too. (4) Anything assuming **address stability/uniqueness** — since many hosts share one address, techniques like IP-based authentication or reputation become ambiguous. The deeper lesson: NAT traded the architectural cleanliness of universal end-to-end addressing for an immediate solution to address scarcity, and the entire ecosystem of NAT-traversal technology exists to paper over that broken promise. Restoring true end-to-end reachability is one of IPv6's central motivations.

---

# Synthesis: The Full Life of a Packet

The single best way to see these protocols as a *working system* (and a perennial interview question: "what happens when a freshly-booted laptop loads a web page?") is to trace one packet's full journey. Here it is, integrating Parts 1–6:

1. **Boot — get an address (DHCP, §43).** The laptop joins the Wi-Fi (Part 3 association). It has no IP, so it runs **DORA**: broadcasts Discover, receives an Offer, broadcasts Request, gets an ACK. It now has an IP, subnet mask, **default gateway**, and **DNS server** address.
2. **Resolve the name (DNS — Part 8).** The user types `example.com`. The laptop sends a **DNS query** (UDP, to the DHCP-provided resolver) and gets back the server's IP, say `93.184.216.34`. *(DNS is Part 8 — flagged here to show the chain.)*
3. **Is the destination local or remote?** The laptop compares `93.184.216.34` against its own subnet/mask. It's **remote**, so the packet must go to the **default gateway** first.
4. **Find the gateway's MAC (ARP, §41).** The laptop needs the **gateway's MAC** to build the frame. It checks its ARP cache; if absent, it **broadcasts an ARP Request** ("Who has 192.168.1.1?"), the gateway **replies** with its MAC, and the laptop caches it.
5. **Build and send the frame.** Frame: **destination IP = 93.184.216.34** (the server, unchanged), **destination MAC = the gateway's MAC** (next hop). This is the Part 1 principle made concrete — IP end-to-end, MAC link-local.
6. **Hop by hop (Routing, Part 5).** The gateway strips the frame, reads the destination IP, consults its routing table (**longest-prefix match**, Part 4), determines the next hop, **ARPs** for *that* next hop's MAC if needed, **re-frames** the packet (new source/dest MAC), **decrements TTL** and recomputes the IP checksum (Part 4), and forwards. This repeats at every router — **the MAC changes each hop, the IP never does.**
7. **NAT on the way out (§44).** If the laptop is behind a home router, the router **rewrites the source** `(192.168.1.x : port)` to `(public IP : public port)` and records the mapping — so the reply can find its way back.
8. **Transport reliability (TCP, Part 7).** The actual web request rides inside a **TCP** connection (three-way handshake, sliding window) layered over all of the above — providing the reliability IP doesn't.
9. **If something breaks (ICMP, §40).** A router with a dead next hop returns **ICMP Destination Unreachable**; a routing loop drains the **TTL** and triggers **ICMP Time Exceeded**; an oversized packet with DF set triggers **ICMP Fragmentation Needed** (PMTUD). These keep the endpoints informed.

Every protocol in this part plays a distinct, indispensable role in that single page load — DHCP to *exist* on the network, ARP to *frame* each hop, ICMP to *report* problems, NAT to *fit* into the address space. They are the difference between "IP in theory" and "the Internet in practice."

---

# Part 6 Cheat Sheet

## Protocol-at-a-glance
| Protocol | Resolves / Does | Transport | Key ports/numbers |
|---|---|---|---|
| **ICMP** | Errors & diagnostics for IP | over IP (proto **1**) | ping=Echo 8/0; traceroute=Time Exceeded 11 |
| **ARP** | IP → MAC (local) | over Ethernet directly | request=broadcast, reply=unicast |
| **RARP** | MAC → IP (obsolete) | over Ethernet | replaced by DHCP |
| **DHCP** | Full config (IP/mask/gw/DNS) | UDP | server **67**, client **68**; DORA |
| **NAT** | Private ↔ public address | n/a (router function) | PAT uses port numbers |

## ICMP types to memorize
- **0** Echo Reply · **8** Echo Request (ping)
- **3** Destination Unreachable (code 3=port, code 4=frag-needed/PMTUD)
- **11** Time Exceeded (TTL=0 → traceroute)
- **5** Redirect · **12** Parameter Problem

## DHCP DORA
**D**iscover (broadcast) → **O**ffer → **R**equest (broadcast) → **A**ck. Lease renewal at T1 (50%, unicast) / T2 (87.5%, rebind broadcast). Relay agent + `giaddr` for cross-subnet.

## NAT
Static (1:1) · Dynamic (pool) · **PAT/overload (many:1 by port)**. Breaks: inbound connections, P2P, payload-embedded-IP protocols (FTP/SIP). Traversal: STUN/TURN/ICE, port forwarding, UPnP. Violates **end-to-end principle**.

## Facts students forget
- ARP request **broadcast**, reply **unicast**; for remote destinations you ARP for the **gateway's** MAC.
- traceroute works via **incrementing TTL + ICMP Time Exceeded**; Unix uses UDP probes, Windows uses ICMP Echo.
- Blocking ICMP can break **PMTUD** (black hole) — don't blanket-block it.
- DHCP Request is **broadcast** so declined servers reclaim their offers.
- IPv6 has **no ARP** — **NDP (ICMPv6)** replaces it; **no broadcast** at all (Part 4).
- NAT's "security" is a **side effect**, not its purpose; it's a stopgap for IPv4 exhaustion.

---

# Part 6 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 5 (ICMP, ARP, DHCP, NAT in the internetworking context).
- Kurose & Ross — Ch. 4 (DHCP, NAT, ICMP) and the "day in the life of a web request" walkthrough (the inspiration for the synthesis above — highly recommended).
- Stevens, *TCP/IP Illustrated, Vol. 1* — the definitive packet-level treatment of ARP, ICMP, and DHCP with real traces.

**Primary sources / standards**
- **RFC 792** (ICMP), **RFC 4443** (ICMPv6), **RFC 1191** (Path MTU Discovery).
- **RFC 826** (ARP), **RFC 903** (RARP), **RFC 4861** (IPv6 Neighbor Discovery).
- **RFC 2131 / 2132** (DHCP and options), **RFC 951** (BOOTP).
- **RFC 2663** (NAT terminology), **RFC 3022** (traditional NAT/PAT), **RFC 4787** (NAT behavior), **RFC 5389** (STUN).

**Tools & practice**
- `ping`, `traceroute`/`tracert`, `arp -a` (view ARP cache), `ip neigh` (Linux), `ipconfig /all` (Windows DHCP info), `dhclient` (Linux). Wireshark filters: `icmp`, `arp`, `bootp` (DHCP), to watch DORA and ARP live.
- Capture a real DHCP DORA and an ARP request/reply in Wireshark — seeing the broadcasts and the `giaddr` field makes these protocols click.

**Lectures**
- Stanford CS144 (the link/network glue protocols); NPTEL *Computer Networks* (ARP/DHCP/ICMP with GATE-style questions).

---

> **End of Part 6.** You now have the operational glue of IP: how a host *gets* an address (DHCP), *frames* each hop (ARP), *reports* problems (ICMP), and *fits* into a scarce address space (NAT) — plus the synthesis that turns these from isolated facts into the working system behind every web page. The ARP "you resolve the gateway, not the destination" insight and the NAT/end-to-end-principle reasoning are the highest-value interview material; the traceroute-via-TTL mechanism is the most elegant.
>
> **Next in sequence: Part 7 — The Transport Layer.** We finally reach the layer that supplies everything IP refuses to: reliability, ordering, flow control, and congestion control. Part 7 covers **UDP** (the minimal option) and **TCP** in depth — the **three-way handshake**, **four-way termination**, **sliding window** (building on Part 3's ARQ), **flow control**, and the crown jewel, **congestion control** (slow start, AIMD, fast retransmit/recovery), plus TCP's timers. Say "continue" and I'll build it.
