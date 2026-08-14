# Computer Networks — Complete Course Notes

## Continuation (Part 12) — Final Appendix & Capstone

> **This is Part 12, the capstone of the multi-part build.** Parts 1–11 covered all 97 conceptual topics from first principles through the modern frontier. This final part is the **reference apparatus and stress-test**: the consolidated **Tricky Questions** section (every trap, myth, misconception, and puzzle from the entire syllabus, deliberately held to the end as the most demanding self-test), a set of integrating **case studies**, and the quick-reference tables and question banks for last-minute revision — ports, protocols, ICMP types, TCP flags, subnetting, commands, RFCs, plus 100 interview questions, a viva set, one-liners, a glossary, and the key takeaways that distil the whole course.
>
> Use this part *last*. If the Tricky Questions feel obvious, you've understood the eleven preceding parts. If any feel surprising, that's your signal to revisit the relevant module (cross-references are given throughout).

---

## Contents (Part 12)

- [98. Case Studies — the course, integrated](#98-case-studies--the-course-integrated)
- [99. Recent Trends](#99-recent-trends)
- [TRICKY QUESTIONS — the consolidated stress-test](#tricky-questions--the-consolidated-stress-test)
  - [Myth vs Reality](#a-myth-vs-reality)
  - [Interview Traps](#b-interview-traps)
  - [Subnetting Tricks](#c-subnetting-tricks)
  - [Routing Puzzles](#d-routing-puzzles)
  - [TCP Puzzles](#e-tcp-puzzles)
  - [Packet-Flow Puzzles](#f-packet-flow-puzzles)
  - [Protocol Edge Cases](#g-protocol-edge-cases)
  - [Debugging Scenarios](#h-debugging-scenarios)
- [Reference Cheat Sheets](#reference-cheat-sheets)
- [100 Most-Asked Interview Questions](#100-most-asked-interview-questions)
- [50 Viva Questions](#50-viva-questions)
- [50 One-Liners](#50-one-liners)
- [Glossary](#glossary)
- [Key Takeaways](#key-takeaways)

---

# 98. Case Studies — the course, integrated

The single best way to verify you understand networking is to trace a real scenario end-to-end through every layer. These case studies integrate the whole course.

## 98.1 "What happens when you type google.com and press Enter?" (the master question)

This is the most-asked systems interview question because it touches *every* layer. The full answer, integrating Parts 1–11:

1. **Get an address (DHCP, Part 6)** — if just connected, the device ran DORA to obtain its IP, subnet mask, gateway, and DNS server.
2. **Name → IP (DNS, Part 8)** — the browser checks its cache, then asks the recursive resolver, which walks root → TLD (`.com`) → authoritative servers to get `google.com`'s IP (recursive query out, iterative queries down the hierarchy). Cached per TTL.
3. **Local or remote? (Part 4)** — the device ANDs the destination IP with its subnet mask; it's remote, so the packet must go to the **default gateway**.
4. **Find the gateway's MAC (ARP, Part 6)** — checks ARP cache; if absent, broadcasts an ARP request, gets the gateway's MAC.
5. **Establish TLS-capable transport (Part 7)** — opens a **TCP connection** (three-way handshake) to the server's IP on port 443.
6. **Secure it (TLS, Part 9)** — TLS handshake: certificate verification (authenticate the server), hybrid crypto to establish a symmetric session key. (With HTTP/3, this folds into a QUIC handshake over UDP — Part 7.)
7. **Request the page (HTTP, Part 8)** — sends an HTTP GET over the encrypted connection.
8. **Across the Internet (Routing, Part 5)** — the packet crosses many routers: each does longest-prefix-match (Part 4), decrements TTL, ARPs for the next hop, re-frames it — **IP constant, MAC changing every hop** (Part 1). BGP governs inter-AS hops, OSPF/IGP intra-AS.
9. **Likely served by a CDN (Part 10)** — Google's content is served from a nearby **edge server** (DNS/anycast routed you there), not a distant origin — defeating the speed-of-light latency floor (Part 1).
10. **NAT on the way out (Part 6)** — if behind a home router, the source address was rewritten and recorded for return traffic.
11. **Reliability throughout (TCP, Part 7)** — sliding window, flow control, congestion control (AIMD) manage the data transfer; ICMP (Part 6) reports any errors.
12. **Render** — the browser receives the HTML, parses it, and fires off further requests (CSS, JS, images) — often multiplexed over HTTP/2 or HTTP/3 (Part 8).

> Every part of this course appears in that single page load. If you can narrate all twelve steps, you understand computer networks as a *system*, not a list of facts.

## 98.2 Other integrating case studies (covered earlier — cross-references)

- **Life of a packet across two routers** (MAC/IP behavior) — Part 6, Synthesis section.
- **Email Alice@gmail → Bob@outlook** (SMTP twice, DNS MX, IMAP) — Part 8, §60–62 hard question.
- **A BGP route hijack** (policy + trust + longest-prefix match) — Part 5, §39.
- **A long-fat-network throughput problem** (BDP, window scaling) — Part 2 N7, Part 7 N3.

---

# 99. Recent Trends

*(Conceptual coverage in Part 11; the items below are pointers. Specific figures move fast — verify currency.)*

- **Softwarization:** SDN, NFV, network virtualization — networks as programmable software, not fixed hardware.
- **Cloud & edge:** software-defined cloud networking; edge/fog computing pushing processing toward users (the "move it closer" theme shared with CDNs and LEO).
- **5G-Advanced & 6G:** 3GPP Release 20 (dual-track 5G-Advanced + early 6G study, from late 2025); Release 21 to carry the first 6G specs; commercial 6G envisioned ~2030 with AI-native, sensing-integrated, space-air-ground themes.
- **LEO megaconstellations:** Starlink (~10,000+ satellites as of mid-2026) and rivals reshaping connectivity and the latency story.
- **AI/ML in networking:** traffic prediction, anomaly detection, self-optimization, intent-based networking.
- **Zero-trust security:** abandoning the perimeter model for "never trust, always verify."
- **Post-quantum cryptography:** preparing TLS/crypto for quantum-capable adversaries.
- **QUIC / HTTP/3:** transport evolution moving out of the kernel into user space over UDP.

---

# TRICKY QUESTIONS — the consolidated stress-test

> The marquee section. Every trap, misconception, myth, and puzzle from the whole syllabus, gathered here so you can stress-test in one sitting. Each item gives the **trap** (the wrong-but-tempting answer) and the **reality** (with the part to revisit).

## A. Myth vs Reality

**M1. "The Internet was built to survive nuclear war."**
*Reality:* Partial. Paul Baran's RAND survivability work (1960s) influenced packet switching, but ARPANET itself was funded primarily for **resource sharing** among researchers. The failure-resilience *property* is real; the popular *origin story* is overstated. (Part 2)

**M2. "The Web is the Internet."**
*Reality:* No. The **Web** (HTTP/HTML, 1989) is *one application* running *on top of* the Internet (the underlying IP/TCP network). Email, DNS, and many others also run on the Internet. (Part 1, 2, 8)

**M3. "Layer 7 is the web browser / email client."**
*Reality:* No. Layer 7 is the **protocols** (HTTP, SMTP, DNS) that applications speak. The browser is an *application using* those protocols. (Part 1, 8)

**M4. "Encryption guarantees integrity — encrypted data can't be tampered with."**
*Reality:* No. Encryption provides **confidentiality**, not integrity. An attacker can flip ciphertext bits (sometimes predictably). Integrity needs a **MAC or signature** — hence authenticated encryption (AES-GCM). (Part 9)

**M5. "More bandwidth means lower latency / a faster connection."**
*Reality:* No. Bandwidth (capacity) and latency (delay) are **orthogonal**. A station wagon of disks has huge bandwidth and terrible latency. A high-bandwidth satellite link still has ~480 ms RTT. (Part 1, 2)

**M6. "TCP is always better than UDP because it's reliable."**
*Reality:* No. For real-time media (VoIP, gaming), a retransmitted packet arrives too late to use — TCP's reliability *hurts* (head-of-line blocking). Timeliness can matter more than completeness. (Part 3, 7)

**M7. "Slow start is slow."**
*Reality:* No — it grows **exponentially** (cwnd doubles every RTT). It just *starts* from a small, cautious value. (Part 7)

**M8. "HTTPS means the website is safe and trustworthy."**
*Reality:* No. HTTPS guarantees the connection is **encrypted** and the **domain is authenticated** — not that the site's *content* is honest. A phishing site can have a valid certificate. (Part 8, 9)

**M9. "NAT is a firewall / NAT provides security."**
*Reality:* NAT's blocking of unsolicited inbound connections is a **side effect** of address translation, not a designed security feature. It's not a substitute for a firewall. (Part 6)

**M10. "A VPN makes you anonymous."**
*Reality:* Limited. A VPN encrypts traffic and hides it from the local network/ISP, but the **VPN provider** can see your traffic, and you're still identifiable by logins, cookies, and behavior. Privacy ≠ anonymity. (Part 9)

**M11. "Ping failing means the host is down."**
*Reality:* No. The host may simply be **filtering ICMP** (many firewalls drop pings). No reply ≠ host down. (Part 6)

**M12. "Subnetting gives you more IP addresses."**
*Reality:* No — it *divides* a block into smaller subnets and actually **loses** addresses (each subnet sacrifices a network and broadcast address). It's about organization, not address creation. (Part 4)

**M13. "A /24 is always a Class C network."**
*Reality:* No. In the classless (CIDR) world, the **mask** defines the boundary, not the leading bits. `10.0.0.0/24` has a "Class A" first octet but is a /24. Trust the mask, not the class. (Part 4)

**M14. "IPv6 was needed only because we ran out of addresses."**
*Reality:* Address exhaustion was the main driver, but IPv6 also **removed the header checksum, eliminated router fragmentation, abolished broadcast (multicast/anycast instead), and simplified the header** — architectural improvements beyond just more addresses. (Part 4)

## B. Interview Traps

**T1. Why three-way handshake, not two?**
Three confirms *both* directions' sequence numbers *and* rejects stale duplicate SYNs (the client RSTs a phantom connection). Two can't do either. (Part 7)

**T2. Why four-way teardown, not three?**
TCP is full-duplex; each direction closes independently. The server's ACK and FIN usually can't combine because it may still have data to send after acknowledging the client's FIN. (Part 7)

**T3. Does a packet's IP address change as it crosses routers? Its MAC?**
**IP stays constant** end-to-end; **MAC changes at every hop** (each router re-frames with the next hop's MAC, resolved by ARP). The most common conceptual test. (Part 1, 6)

**T4. Is DNS TCP or UDP?**
**Both.** UDP (port 53) for normal small queries; TCP (port 53) for large responses and zone transfers. (Part 8)

**T5. A "Layer 3 switch" — is it a switch or a router?**
It's a switch with hardware routing capability — it *routes* (Layer 3) at switch speeds. The existence of such hybrids is *why* OSI's layer vocabulary is more precise than TCP/IP's. (Part 10)

**T6. Can you ping a specific port?**
No — `ping` uses **ICMP**, which has **no ports** (ports are a transport-layer/TCP-UDP concept). To test a port, use `telnet host port`, `nc`, or `nmap`. (Part 6)

**T7. Does split horizon fully solve count-to-infinity?**
No — it fixes two-node loops but not loops of three or more routers. The only complete fix is the structural one: link-state routing (full topology, no rumors). (Part 5)

**T8. Flow control vs congestion control — same thing?**
No. Flow control protects the **receiver** (rwnd); congestion control protects the **network** (cwnd). The sender uses `min(rwnd, cwnd)`. (Part 7)

**T9. SDN vs NFV — same thing?**
No. SDN separates **control from data plane** ("where does traffic go"); NFV separates **function from hardware** ("what processes traffic"). Complementary, not identical. (Part 11)

**T10. Forward proxy vs reverse proxy?**
Forward = client-side (acts for clients: caching, filtering, anonymity). Reverse = server-side (acts for servers: load balancing, caching, TLS termination). (Part 10)

## C. Subnetting Tricks

**S1. Is `192.168.1.63/26` a valid host address?**
*Trap:* "Yes, it's a normal address." *Reality:* **No** — with /26 (block size 64), `.63` is the **broadcast** address of the `192.168.1.0/26` subnet (network .0, broadcast .63). Not assignable to a host. Always check whether an address is the network or broadcast of its block. (Part 4)

**S2. How many usable hosts in a /30? And what's the special /31 case?**
/30 = 4 addresses − 2 = **2 usable hosts** (perfect for point-to-point links). The **/31** (RFC 3021) special case uses **both** addresses on point-to-point links (no network/broadcast), giving 2 usable from 2 total. (Part 4)

**S3. To which subnet does `172.16.70.150/22` belong?**
*Worked:* /22 → mask 255.255.252.0, block size in 3rd octet = 256−252 = 4. Multiples of 4: …68, 72… so 70 falls in **[68, 72)** → network `172.16.68.0`, broadcast `172.16.71.255`, hosts `172.16.68.1`–`172.16.71.254`. `.70.150` is a valid host. (Part 4)

**S4. You need exactly 2 hosts per link for 50 router-to-router links. Wasteful to use /24?**
Yes — use **/30** (2 hosts) or **/31** per link via VLSM, not a /24 (254 hosts, ~250 wasted per link). VLSM right-sizes. (Part 4)

**S5. Aggregate `10.1.4.0/24, 10.1.5.0/24, 10.1.6.0/24, 10.1.7.0/24`.**
3rd octet 4–7 = `00000100`…`00000111`; first 6 bits common → **/22** → `10.1.4.0/22`. (Beware: you can only aggregate contiguous, power-of-two-aligned blocks — 5,6,7,8 would *not* aggregate cleanly.) (Part 4)

## D. Routing Puzzles

**R1. Routing table has `10.0.0.0/8 → A` and `10.1.1.0/24 → B`. Packet to `10.1.1.5` goes where?**
*Trap:* "A, it matches /8." *Reality:* **B** — longest-prefix match always picks the *most specific* route. Both match, /24 is longer. (Part 4, 5)

**R2. BGP chose a path with MORE AS hops over one with fewer. Bug?**
*Trap:* "Yes, shortest AS-path should win." *Reality:* Not necessarily — BGP is **policy-based**. A higher **LOCAL_PREF** (e.g., preferring a cheaper/peering route) overrides AS-path length. BGP optimizes *policy/cost*, not distance. (Part 5)

**R3. Why doesn't a routing loop in IP cause infinite packet circulation like a Layer-2 loop does?**
IP packets have a **TTL** that decrements each hop and drops the packet at 0. Ethernet frames have **no TTL**, which is why Layer-2 loops cause broadcast storms and need STP. (Part 3, 4)

**R4. After a link fails in distance-vector routing, costs slowly climb 3,4,5,6… Why, and when does it stop?**
**Count-to-infinity** — a router believes a neighbor's route that secretly loops back through itself. It stops when the metric hits the protocol's "infinity" (16 in RIP). (Part 5)

## E. TCP Puzzles

**P1. A segment carries 500 bytes starting at sequence number 2000. What ACK does the receiver return?**
**2500** ("I have through byte 2499; send byte 2500 next"). Sequence/ACK numbers count *bytes*, ACKs are cumulative and name the *next expected* byte. (Part 7)

**P2. cwnd = 24 MSS. A timeout occurs. New cwnd and ssthresh? What if it were 3 dup ACKs (Reno) instead?**
**Timeout:** ssthresh = 12, **cwnd = 1**, slow start. **3 dup ACKs (Reno):** ssthresh = 12, **cwnd = 12**, stay in congestion avoidance. (The signal severity determines the response.) (Part 7)

**P3. Window = 64 KB, RTT = 100 ms. Max throughput? Can it saturate a 1 Gbps link?**
Throughput = 64 KB / 0.1 s = 64×8×1000/0.1 ≈ **5.12 Mbps**. On a 1 Gbps link that's 0.5% — needs **window scaling** (the window is far below the BDP of 12.5 MB). (Part 2, 7)

**P4. Why does a server with millions of short connections accumulate TIME_WAIT sockets, and is that a bug?**
Not a bug — TIME_WAIT (2·MSL) is **correct** (ensures the final ACK arrives and old duplicates drain). The fix is to make the **client** the active closer or use keep-alive, not to disable TIME_WAIT. (Part 7)

**P5. The receiver advertised a zero window, then drained its buffer, but the sender never resumed. Why, and what prevents this?**
The window-update ACK was likely lost; pure ACKs aren't retransmitted, so the sender waits forever. The **persist timer** prevents this by periodically sending a 1-byte window probe. (Part 7)

## F. Packet-Flow Puzzles

**F1. Host A (subnet 1) sends to Host B (subnet 2) via router R. What are the L2 and L3 addresses in the frame A sends?**
**L3:** src = A's IP, dst = **B's IP** (the final destination, unchanged). **L2:** src = A's MAC, dst = **R's MAC** (the next hop — A ARPed for the *gateway*, not B). (Part 1, 6)

**F2. A 4000-byte datagram (incl. 20-byte header) crosses an MTU-1500 link. The last fragment's MF flag?**
Data 3980 → fragments of 1480, 1480, 1020 bytes → offsets 0, 185, 370 → MF = 1, 1, **0** (last fragment has MF=0). (Part 4)

**F3. Trace what changes as a packet crosses two routers.**
IP src/dst: **unchanged**. MAC src/dst: **rewritten at each hop**. TTL: **decremented each router**. IP header checksum: **recomputed each router** (TTL changed). Ethernet FCS: recomputed each hop. (Part 1, 4)

## G. Protocol Edge Cases

**E1. What layer is ARP?**
*Trap:* "Layer 2" or "Layer 3." *Reality:* It operates *between* them — often called **Layer 2.5** — resolving Layer-3 addresses to Layer-2 addresses. (Part 6)

**E2. What layer is ICMP, given it rides inside IP packets?**
**Layer 3 (network)** — it's an integral part of IP's control function, despite being *carried in* IP packets (protocol number 1). (Part 6)

**E3. Does IPv6 have ARP? Broadcast?**
**No** to both. IPv6 uses **NDP (Neighbor Discovery, via ICMPv6)** instead of ARP, and **multicast/anycast** instead of broadcast (no broadcast at all). (Part 4, 6)

**E4. Can two hosts have the same IP address?**
On the *same* network → **conflict** (breaks connectivity, detected by gratuitous ARP). Behind *different NATs* → fine (private addresses overlap globally; that's NAT's whole point). (Part 6)

**E5. FTP active mode fails behind NAT but passive works. Why?**
Active mode has the **server initiate the data connection back to the client** — blocked by NAT (unsolicited inbound). Passive has the **client initiate both** connections (outbound, NAT-friendly). (Part 6, 8)

## H. Debugging Scenarios

**D1. You can `ping 8.8.8.8` but `ping google.com` fails. Diagnosis?**
**DNS problem.** IP connectivity works (ping by IP succeeds), but name resolution fails — check DNS server config/reachability. (Part 8)

**D2. You can reach local devices but not the Internet. Diagnosis?**
**Gateway/routing problem** (or NAT) — local L2 works, but off-subnet traffic fails. Check default gateway setting and the router's upstream link. (Part 4, 6)

**D3. Small web pages load but large downloads/uploads stall over a VPN or specific path. Diagnosis?**
**PMTUD black hole** — ICMP "Fragmentation Needed" messages are being blocked, so the sender never learns to shrink oversized packets. Allow PMTUD ICMP, or clamp MSS. (Part 4, 6)

**D4. A file transfer over a transcontinental link runs at a tiny fraction of the link's bandwidth. Diagnosis?**
**Window too small for the BDP** (long-fat-network). The window can't keep the pipe full. Enable **window scaling**. (Part 2, 7)

**D5. Two devices intermittently lose connectivity; ARP table shows the gateway's MAC flipping. Diagnosis?**
Possible **ARP spoofing** (MITM) or a **duplicate IP / misconfigured device** answering ARP. Investigate with static ARP / Dynamic ARP Inspection. (Part 6)

---

# Reference Cheat Sheets

## OSI Layer Responsibilities

| # | Layer | PDU | Address | Function | Devices | Protocols |
|---|---|---|---|---|---|---|
| 7 | Application | Data | — | Network services to apps | — | HTTP, DNS, SMTP, FTP, SSH |
| 6 | Presentation | Data | — | Translation, encryption, compression | — | TLS, JPEG, ASCII |
| 5 | Session | Data | — | Session/dialog management | — | RPC, NetBIOS |
| 4 | Transport | Segment/Datagram | Port | End-to-end, reliability | — | TCP, UDP |
| 3 | Network | Packet | IP | Logical addressing, routing | Router | IP, ICMP, OSPF |
| 2 | Data Link | Frame | MAC | Framing, MAC, error detection | Switch, bridge | Ethernet, 802.11, ARP |
| 1 | Physical | Bit | — | Bits as signals | Hub, repeater, modem | Ethernet PHY, RS-232 |

*Mnemonic (top→bottom): All People Seem To Need Data Processing.*

## Well-Known Port Numbers

| Port | Protocol | Transport | Port | Protocol | Transport |
|---|---|---|---|---|---|
| 20/21 | FTP (data/control) | TCP | 110 | POP3 | TCP |
| 22 | SSH / SFTP / SCP | TCP | 123 | NTP | UDP |
| 23 | Telnet | TCP | 143 | IMAP | TCP |
| 25 | SMTP | TCP | 161/162 | SNMP / trap | UDP |
| 53 | DNS | UDP/TCP | 443 | HTTPS | TCP (HTTP/3: UDP) |
| 67/68 | DHCP (server/client) | UDP | 465/587 | SMTPS / submission | TCP |
| 69 | TFTP | UDP | 993 | IMAPS | TCP |
| 80 | HTTP | TCP | 995 | POP3S | TCP |
| 179 | BGP | TCP | 520 | RIP | UDP |

*Ranges: 0–1023 well-known · 1024–49151 registered · 49152–65535 ephemeral/dynamic.*

## Important IP Protocol Numbers (in the IP header's Protocol field)

| Number | Protocol | Number | Protocol |
|---|---|---|---|
| 1 | ICMP | 47 | GRE |
| 2 | IGMP | 50 | ESP (IPsec) |
| 6 | **TCP** | 51 | AH (IPsec) |
| 17 | **UDP** | 89 | OSPF |

## ICMP Message Types

| Type | Meaning | Type | Meaning |
|---|---|---|---|
| 0 | Echo Reply (ping) | 8 | Echo Request (ping) |
| 3 | Destination Unreachable (code 3=port, 4=frag-needed) | 11 | Time Exceeded (TTL=0 → traceroute) |
| 5 | Redirect | 12 | Parameter Problem |
| 4 | Source Quench (deprecated) | 13/14 | Timestamp Req/Reply |

## TCP Flags

| Flag | Meaning |
|---|---|
| **SYN** | Synchronize sequence numbers (connection setup) |
| **ACK** | Acknowledgment number is valid |
| **FIN** | Sender finished (teardown) |
| **RST** | Reset/abort the connection |
| **PSH** | Push buffered data to the application immediately |
| **URG** | Urgent pointer valid |
| ECE/CWR | ECN signaling (congestion) |

## Subnetting Cheat Sheet

| Prefix | Mask | Block | Usable hosts |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 (P2P, RFC 3021) |
| /32 | 255.255.255.255 | 1 | 1 (host route) |

- **Hosts** = 2^(host bits) − 2. **Subnets** = 2^(borrowed bits). **Block size** = 256 − mask_octet.
- Network = host bits all 0; Broadcast = host bits all 1.

## Linux Networking Commands

| Command | Purpose |
|---|---|
| `ip addr` / `ip a` | Show interfaces/addresses (replaces `ifconfig`) |
| `ip route` / `ip r` | Show/manage routing table |
| `ip neigh` | Show ARP/neighbor cache |
| `ping <host>` | ICMP reachability/RTT |
| `traceroute <host>` | Trace path (TTL-based) |
| `dig <name>` / `dig +trace` | DNS query (with full resolution walk) |
| `nslookup <name>` | DNS query (legacy) |
| `ss -tuln` | Listening TCP/UDP sockets (replaces `netstat`) |
| `ss -t -o` | Active TCP connections with timers |
| `nc -zv host port` | Test a TCP port (netcat) |
| `curl -v <url>` | HTTP request with headers |
| `tcpdump` | Packet capture |
| `nmap <host>` | Port scan |
| `dhclient` | Request a DHCP lease |

## Windows Networking Commands

| Command | Purpose |
|---|---|
| `ipconfig /all` | Interface config (incl. DHCP, DNS) |
| `ipconfig /release` `/renew` | DHCP lease management |
| `ipconfig /flushdns` | Clear DNS cache |
| `ping <host>` | ICMP reachability |
| `tracert <host>` | Trace path (ICMP-based) |
| `nslookup <name>` | DNS query |
| `arp -a` | Show ARP cache |
| `route print` | Routing table |
| `netstat -ano` | Connections + owning PID |
| `pathping <host>` | Combined ping + tracert |

## Wireshark Display Filters

| Filter | Shows |
|---|---|
| `ip.addr == 1.2.3.4` | Traffic to/from an IP |
| `tcp.port == 443` | HTTPS traffic |
| `tcp.flags.syn == 1` | SYN packets (handshakes) |
| `tcp.analysis.retransmission` | Retransmissions |
| `http` / `dns` / `arp` / `icmp` | Protocol-specific |
| `tls.handshake` | TLS handshake messages |
| `tcp.analysis.zero_window` | Zero-window (flow control) events |

## tcpdump Commands

| Command | Purpose |
|---|---|
| `tcpdump -i eth0` | Capture on an interface |
| `tcpdump host 1.2.3.4` | Filter by host |
| `tcpdump port 80` | Filter by port |
| `tcpdump -n` | No name resolution (faster) |
| `tcpdump -w file.pcap` | Write to file (open in Wireshark) |
| `tcpdump 'tcp[tcpflags] & tcp-syn != 0'` | SYN packets |

## Important RFC List

| RFC | Topic | RFC | Topic |
|---|---|---|---|
| 791 | IPv4 | 826 | ARP |
| 793 / 9293 | TCP | 903 | RARP |
| 768 | UDP | 792 | ICMP |
| 8200 | IPv6 | 2131 | DHCP |
| 1034/1035 | DNS | 3022 | NAT |
| 9110–9114 | HTTP/1.1, 2, 3 | 8446 | TLS 1.3 |
| 5321 | SMTP | 4271 | BGP-4 |
| 1939 | POP3 | 2328 | OSPF |
| 3501 | IMAP | 2453 | RIP |
| 1519/4632 | CIDR | 9000 | QUIC |

## Consolidated Formula Sheet

- **Delays:** transmission = L/R · propagation = d/s (s≈2×10⁸ m/s) · BDP = bandwidth × RTT
- **Channel:** Nyquist C = 2B·log₂M · Shannon C = B·log₂(1+S/N) · bit rate = baud × log₂M
- **ARQ:** Stop-and-Wait η = 1/(1+2a) · sliding window η = min(1, N/(1+2a)) · a = Tp/Tt
- **Seq-number windows:** GBN ≤ 2^m−1 · SR ≤ 2^(m−1)
- **CSMA/CD:** min frame: Tt(min) ≥ 2·Tp(max) → 64 bytes @ 10 Mbps
- **ALOHA:** pure = 1/2e (18.4%) · slotted = 1/e (36.8%)
- **Subnetting:** hosts = 2^h−2 · subnets = 2^s · block = 256−mask_octet
- **TCP:** window = min(rwnd, cwnd) · throughput ≈ window/RTT · RTO = SRTT + 4·RTTVAR
- **Coding:** detect s errors: d_min ≥ s+1 · correct t: d_min ≥ 2t+1 · Hamming: 2^r ≥ m+r+1
- **Full mesh:** links = n(n−1)/2

## Mnemonics

- OSI: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing (7→1).
- DHCP: **DORA** (Discover, Offer, Request, Ack).
- TCP teardown direction: active closer ends in **TIME_WAIT**.
- AIMD: gentle up (additive), sharp down (multiplicative) → sawtooth.
- ALOHA: slotting **doubles** efficiency (18%→37%).
- GBN = "Go Back, Nuke all after"; SR = "Surgically Repeat one".
- Leaky bucket = no bursts; Token bucket = bursts allowed.

## Common Mistakes (consolidated)

1. Confusing bandwidth with latency.
2. Saying MAC stays constant across hops (it changes; IP stays).
3. Treating flow control and congestion control as the same.
4. Forgetting the −2 in usable hosts (network + broadcast).
5. Calling a /24 "Class C" in a classless world.
6. Thinking "slow start" is slow (it's exponential).
7. Assuming ping failure = host down (could be ICMP filtered).
8. Confusing SDN (control plane) with NFV (functions).
9. Forgetting fragment offset is in 8-byte units.
10. Believing encryption alone gives integrity.

---

# 100 Most-Asked Interview Questions

*(Rapid-fire; one-line answers for revision. Depth is in the relevant parts.)*

**Fundamentals (1–15)**
1. OSI vs TCP/IP? — 7 vs 4 layers; OSI conceptual, TCP/IP deployed.
2. Layers of OSI? — Physical, DataLink, Network, Transport, Session, Presentation, Application.
3. What's encapsulation? — Each layer wraps the payload above in its header.
4. PDU per layer? — bit, frame, packet, segment, data.
5. Bandwidth vs latency? — capacity vs delay; orthogonal.
6. BDP? — bandwidth × RTT = bits in flight.
7. What's a protocol? — rules for peer-layer communication.
8. Network vs distributed system? — software illusion of one system vs visible multiple machines.
9. Why layering? — manage complexity via abstraction.
10. End-to-end principle? — keep core dumb, intelligence at edges.
11. Simplex/half/full duplex? — one-way / one-at-a-time / simultaneous.
12. Circuit vs packet switching? — reserved path vs statistical multiplexing.
13. LAN vs WAN? — local/private/fast vs wide/leased/higher-latency.
14. Topologies? — bus, star, ring, mesh, tree.
15. Unicast/broadcast/multicast? — one-to-one / one-to-all / one-to-group.

**Physical/Link (16–30)**
16. Nyquist vs Shannon? — noiseless levels vs noisy capacity.
17. Why twisted pair twisted? — cancel EMI.
18. Single vs multimode fiber? — long-haul laser vs short-range LED.
19. Manchester encoding? — mid-bit transition, self-clocking, 2× bandwidth.
20. CRC vs checksum? — polynomial (strong, bursts) vs additive (weak, end-to-end).
21. Hamming code? — single-error correction via syndrome.
22. CSMA/CD vs CSMA/CA? — wired detect vs wireless avoid.
23. Why 64-byte min Ethernet frame? — collision detection (Tt ≥ 2Tp).
24. Stop-and-Wait efficiency? — 1/(1+2a).
25. GBN vs SR? — discard vs buffer out-of-order; resend-all vs resend-one.
26. SR window limit? — 2^(m−1).
27. Hub vs switch? — broadcast/1-collision-domain vs MAC-forward/per-port.
28. Collision vs broadcast domain? — hub neither, switch collision-only, router both.
29. STP purpose? — prevent L2 loops (no TTL in frames).
30. ARP request/reply cast? — request broadcast, reply unicast.

**Network (31–50)**
31. IPv4 vs IPv6? — 32 vs 128 bit; IPv6 no checksum/broadcast/router-frag.
32. Classful classes? — A/B/C/D/E by leading bits.
33. Private ranges? — 10/8, 172.16/12, 192.168/16.
34. Subnet mask purpose? — split network/host.
35. Usable hosts in /26? — 62.
36. CIDR? — classless prefixes + aggregation.
37. Longest prefix match? — most specific route wins.
38. NAT? — share public IPs via translation; breaks end-to-end.
39. NAT types? — static, dynamic, PAT.
40. Fragmentation offset units? — 8 bytes.
41. TTL purpose? — kill looping packets.
42. Routing vs forwarding? — build table vs use it.
43. DV vs LS? — rumor/Bellman-Ford vs full-map/Dijkstra.
44. Count-to-infinity? — DV bad-news-slow; fixes: split horizon, poison reverse, 16=∞.
45. Dijkstra complexity? — O(V²) or O((V+E)logV).
46. RIP vs OSPF? — hop-count DV vs cost LS.
47. BGP type? — path-vector EGP, policy-based, TCP 179.
48. iBGP vs eBGP? — within vs between AS.
49. ICMP uses? — errors + ping/traceroute.
50. DHCP DORA? — Discover/Offer/Request/Ack.

**Transport (51–70)**
51. TCP vs UDP? — reliable/ordered/heavy vs fast/connectionless/light.
52. TCP 4-tuple? — src/dst IP + src/dst port.
53. Three-way handshake? — SYN, SYN-ACK, ACK.
54. Why not two-way? — confirm both directions + reject stale SYNs.
55. Four-way teardown? — FIN/ACK/FIN/ACK (full-duplex).
56. TIME_WAIT purpose? — final ACK + drain duplicates (2·MSL).
57. Seq/ACK count? — bytes, cumulative.
58. Flow vs congestion control? — receiver (rwnd) vs network (cwnd).
59. Send window? — min(rwnd, cwnd).
60. AIMD? — additive increase, multiplicative decrease.
61. Slow start? — exponential cwnd doubling.
62. Congestion avoidance? — linear +1 MSS/RTT.
63. Timeout response? — cwnd=1, slow start.
64. 3 dup ACKs (Reno)? — fast retransmit + recovery (cwnd halved).
65. SYN flood + fix? — exhaust half-open table; SYN cookies.
66. Nagle's algorithm? — coalesce small segments.
67. Zero-window deadlock fix? — persist timer probes.
68. RTO formula? — SRTT + 4·RTTVAR.
69. UDP header size? — 8 bytes.
70. QUIC? — TCP-like over UDP, fixes HOL blocking.

**Application/Security (71–90)**
71. DNS recursive vs iterative? — client→resolver vs resolver→hierarchy.
72. DNS records? — A, AAAA, CNAME, MX, NS, PTR, TXT.
73. HTTP stateless + fix? — yes; cookies.
74. HTTP methods idempotent? — GET/PUT/DELETE yes, POST no.
75. HTTP status classes? — 2xx success, 4xx client, 5xx server.
76. HTTP versions? — 1.1 persistent, 2 multiplexed, 3 over QUIC.
77. HTTPS = ? — HTTP + TLS (encrypt + integrity + auth).
78. SMTP vs POP3/IMAP? — send (push) vs retrieve (pull).
79. POP3 vs IMAP? — download+delete vs server-sync.
80. SSH vs Telnet? — encrypted vs plaintext.
81. CIA triad? — Confidentiality, Integrity, Availability.
82. Symmetric vs asymmetric? — one shared key fast vs key-pair slow.
83. Hybrid crypto? — asymmetric for key, symmetric for data (= TLS).
84. Diffie-Hellman? — shared secret over public channel via discrete log.
85. Forward secrecy? — past sessions safe if long-term key leaks (ephemeral DH).
86. Digital signature? — hash encrypted with private key (auth+integrity+non-repudiation).
87. Firewall types? — stateless packet-filter vs stateful vs L7 proxy.
88. IDS vs IPS? — detect/alert vs detect/block.
89. IPsec AH vs ESP? — auth-only vs encrypt+auth.
90. WEP/WPA/WPA2/WPA3? — broken/interim/AES/SAE+forward-secrecy.

**Devices/Modern (91–100)**
91. Repeater vs hub? — single signal booster vs multiport.
92. Bridge vs switch? — switch = multiport hardware bridge.
93. Router vs gateway? — IP forward vs protocol-translate.
94. Load balancer L4 vs L7? — IP/port vs HTTP-content routing.
95. Forward vs reverse proxy? — client-side vs server-side.
96. CDN purpose? — edge caching defeats latency floor.
97. QoS: leaky vs token bucket? — constant rate vs bursts allowed.
98. MPLS benefit? — label switching + traffic engineering.
99. SDN vs NFV? — control/data split vs function/hardware split.
100. 5G pillars? — eMBB, URLLC, mMTC.

---

# 50 Viva Questions

*(Quick-fire oral-exam style — answer in one sentence.)*

1. Define a computer network. 2. What's a protocol? 3. Name the OSI layers. 4. What's the TCP/IP model? 5. Define encapsulation. 6. What's an IP address? 7. What's a MAC address? 8. Difference between them? 9. What's a port number? 10. What's a socket? 11. Define bandwidth. 12. Define latency. 13. What's jitter? 14. Circuit vs packet switching? 15. What's multiplexing? 16. Name multiplexing types. 17. What's CRC for? 18. What's parity? 19. CSMA/CD? 20. What's a collision domain? 21. What's a broadcast domain? 22. Hub vs switch? 23. What's a VLAN? 24. What's STP? 25. What's subnetting? 26. What's CIDR? 27. What's a default gateway? 28. What's ARP? 29. What's DHCP? 30. What's NAT? 31. What's ICMP? 32. What does ping do? 33. What does traceroute do? 34. TCP vs UDP? 35. What's the three-way handshake? 36. What's a sliding window? 37. What's flow control? 38. What's congestion control? 39. What's slow start? 40. What's DNS? 41. What's an A record? 42. What's HTTP? 43. What's HTTPS? 44. SMTP vs IMAP? 45. SSH vs Telnet? 46. What's a firewall? 47. Symmetric vs asymmetric crypto? 48. What's a digital certificate? 49. What's a VPN? 50. What's a CDN?

*(Each maps to a section above; if you can't answer in one sentence, revisit it.)*

---

# 50 One-Liners

1. Layering manages complexity via abstraction.
2. IP is best-effort; TCP adds reliability at the edges.
3. The MAC changes every hop; the IP never does.
4. Bandwidth is the pipe's width; latency is its length.
5. BDP = bits filling the pipe = bandwidth × RTT.
6. A hub is physically a star, logically a bus.
7. Only routers stop broadcasts.
8. Ethernet frames have no TTL — hence STP.
9. Stop-and-Wait wastes long links; windows fill them.
10. Selective Repeat's window is half the sequence space.
11. CSMA/CD's 64-byte minimum = collision detectability.
12. Slotting doubles ALOHA's efficiency.
13. Subnetting divides; CIDR aggregates.
14. Trust the mask, not the class.
15. Usable hosts = 2^h − 2.
16. Longest prefix match always wins.
17. NAT trades address scarcity for broken end-to-end.
18. Count-to-infinity is bad-news-travels-slow.
19. Link state floods the map; distance vector spreads rumors.
20. BGP routes by policy, not distance.
21. DNS is recursive to you, iterative to the hierarchy.
22. DNS caching + TTL = scalability.
23. The Web is an app on the Internet, not the Internet.
24. Three-way handshake rejects stale duplicate SYNs.
25. Four-way teardown because full-duplex closes independently.
26. TIME_WAIT drains old duplicates and ensures the final ACK.
27. Send window = min(rwnd, cwnd).
28. Flow control protects the receiver; congestion control the network.
29. AIMD: gentle up, sharp down — the sawtooth.
30. Slow start is exponential, not slow.
31. Timeout = drop to 1; 3 dup ACKs = halve (Reno).
32. SYN cookies make the server stateless through the SYN flood.
33. UDP is a blank canvas; QUIC paints TCP on it.
34. HTTPS authenticates the domain, not the content.
35. HTTP/2 multiplexes but TCP still head-of-line-blocks; HTTP/3 fixes it.
36. SMTP pushes; POP3/IMAP pull.
37. Encryption ≠ integrity; you need a MAC.
38. Hybrid crypto: asymmetric for the key, symmetric for the data.
39. Diffie-Hellman shares a secret without sending it.
40. Forward secrecy protects the past from a future key leak.
41. IDS watches; IPS blocks.
42. ESP encrypts; AH only authenticates.
43. WPA3's SAE kills offline password cracking.
44. A switch is a multiport hardware bridge.
45. CDNs defeat the speed of light by moving content closer.
46. Leaky bucket forbids bursts; token bucket allows them.
47. SDN splits control from data; NFV splits function from hardware.
48. 5G slicing = SDN + NFV + virtualization for mobile.
49. LEO beats latency with a lower orbit, not faster light.
50. The architecture endures; only the implementation softwarizes.

---

# Glossary

**ACK** — acknowledgment. **AIMD** — additive increase, multiplicative decrease (TCP congestion control). **ARP** — Address Resolution Protocol (IP→MAC). **AS** — autonomous system. **BDP** — bandwidth-delay product. **BGP** — Border Gateway Protocol. **CIDR** — classless inter-domain routing. **CDN** — content delivery network. **CSMA/CD** — carrier sense multiple access / collision detection. **cwnd** — congestion window. **DHCP** — dynamic host configuration protocol. **DNS** — domain name system. **DSCP** — differentiated services code point (QoS marking). **EGP/IGP** — exterior/interior gateway protocol. **Ethernet** — dominant wired LAN (IEEE 802.3). **FCS** — frame check sequence (CRC). **FIN** — TCP finish flag. **HTTP(S)** — hypertext transfer protocol (secure). **ICMP** — Internet control message protocol. **IMAP** — Internet message access protocol. **IPsec** — IP security suite. **LSP** — link-state packet / label-switched path. **MAC** — media access control / address. **MPLS** — multiprotocol label switching. **MSS/MTU** — max segment size / max transmission unit. **NAT** — network address translation. **NFV** — network function virtualization. **OSI** — open systems interconnection model. **OSPF** — open shortest path first. **PAT** — port address translation. **PDU** — protocol data unit. **QoS** — quality of service. **QUIC** — modern UDP-based transport (HTTP/3). **RIP** — routing information protocol. **RTO/RTT** — retransmission timeout / round-trip time. **rwnd** — receive window. **SDN** — software-defined networking. **SMTP** — simple mail transfer protocol. **SSH** — secure shell. **STP** — spanning tree protocol. **TCP/UDP** — transmission control / user datagram protocol. **TLS/SSL** — transport layer security. **TTL** — time to live. **VLAN** — virtual LAN. **VLSM** — variable length subnet masking. **VPN** — virtual private network. **VXLAN** — virtual extensible LAN. **WPA** — Wi-Fi protected access.

---

# Key Takeaways

The whole course distilled into the principles that, once internalized, let you *reason* about networking rather than memorize it:

1. **Layering is everything.** Decompose communication into layers, each offering a clean service and hiding its internals. Every protocol is an answer to "what does my layer provide, and to whom?" The OSI vocabulary is the lingua franca even though TCP/IP is what runs.

2. **The end-to-end principle.** Keep the network core simple, dumb, and stateless; push intelligence to the endpoints. This is *why* IP is best-effort, *why* TCP lives in hosts, *why* the Internet scaled — and the cost of violating it (NAT, middleboxes) is broken reachability.

3. **The narrow waist (IP everywhere).** One universal protocol at the middle lets applications and link technologies innovate independently. It's why the Internet grew explosively and why changing IP itself (IPv4→IPv6) is so painful.

4. **Statelessness scales; state doesn't.** Datagram routing, DiffServ, REST — the recurring lesson is that keeping per-flow state out of the core buys robustness and scale. Stateful exceptions (virtual circuits, IntServ, NAT) pay a price.

5. **Bandwidth and latency are orthogonal**, and **you cannot beat the speed of light** — you can only reduce the distance signals travel (CDNs, LEO). This single physical fact shapes congestion control, CDN design, and satellite orbits.

6. **Every reliability/timeliness choice is a trade-off.** TCP vs UDP, leaky vs token bucket, store-and-forward vs cut-through, GEO vs LEO — there is no universally "better," only the right trade for the application's needs.

7. **Trust was the original sin.** The Internet's protocols assumed goodwill (ARP, BGP, plaintext everything). Modern networking is largely the retrofitting of security (TLS, WPA3, RPKI, zero-trust) onto a fundamentally trusting design.

8. **The architecture endures; the implementation softwarizes.** Forty-year-old principles (layering, IP, TCP) remain bedrock. What changes is the realization: fixed hardware → programmable software (SDN/NFV), manual config → automation/AI, trusted perimeter → zero-trust, terrestrial → space-integrated.

> **Final word.** If you can trace a packet from "you type a URL" through DHCP, DNS, ARP, TCP, TLS, routing, NAT, and a CDN — narrating what each layer does and *why* it does it that way — you don't just know computer networks; you understand them as a coherent system built from a handful of durable ideas. That understanding, not the memorized facts, is what these notes were for.

---

> **End of Part 12 — and the complete course.** All 101 syllabus topics are now covered across twelve parts: foundations and layering (1), physical/data-communication (2), data link (3), network/addressing (4), routing (5), helper protocols (6), transport (7), application (8), security (9), devices/middleboxes (10), modern networking (11), and this capstone appendix (12). The Tricky Questions section is your final stress-test; the cheat sheets are your exam-morning revision; the key takeaways are what to carry forward. Good luck — in the exam, the interview, and the work itself.
