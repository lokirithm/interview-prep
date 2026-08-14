# Computer Networks — Complete Course Notes

## Continuation (Part 7) — The Transport Layer

> **This is Part 7 of the multi-part build.** Everything below the transport layer (Parts 1–6) moves data between *machines*. But a machine runs dozens of programs — a browser, an email client, a game — and IP's best-effort delivery makes no promises about whether data arrives, in order, or at all. The transport layer fixes both gaps: it delivers data **process-to-process** (not just host-to-host), and it can transform IP's unreliable datagram service into a **reliable, ordered byte stream**. This is the layer where the Internet becomes *usable* by applications.
>
> This part is the convergence point of several earlier threads. Part 3's **ARQ protocols** (Stop-and-Wait, Go-Back-N, Selective Repeat) and the **sliding window** were the *link-layer* (one-hop) version of reliability; TCP is the *end-to-end* version, and it's essentially a GBN/SR hybrid — so Part 3 is direct prerequisite reading. Part 1–2's **bandwidth-delay product** governs how big TCP's window must be to fill a link. And the **end-to-end principle** (Part 1) is *why* reliability lives here, in the endpoints, rather than in IP's core. The crown jewel of this part — **congestion control** — is also the most-tested and most-misunderstood topic in the course, so it gets the deepest treatment.

---

## Contents (Part 7)

- [45. The Transport Layer — overview](#45-the-transport-layer--overview)
- [46. UDP — User Datagram Protocol](#46-udp--user-datagram-protocol)
- [47. TCP — overview and header](#47-tcp--overview-and-header)
- [48. Connection Establishment — the Three-Way Handshake](#48-connection-establishment--the-three-way-handshake)
- [49. Connection Termination — the Four-Way Teardown](#49-connection-termination--the-four-way-teardown)
- [50. TCP Sliding Window & Reliable Transfer](#50-tcp-sliding-window--reliable-transfer)
- [51. Flow Control](#51-flow-control)
- [52. Congestion Control](#52-congestion-control)
- [53. TCP Timers & RTT Estimation](#53-tcp-timers--rtt-estimation)
- [54. TCP vs UDP & the modern landscape (QUIC)](#54-tcp-vs-udp--the-modern-landscape-quic)
- [Part 7 Numericals — Solved Set](#part-7-numericals--solved-set)
- [Part 7 Cheat Sheet](#part-7-cheat-sheet)
- [Part 7 Further Reading](#part-7-further-reading)

---

# 45. The Transport Layer — overview

## 45.1 Process-to-process delivery: the role of ports

IP delivers a packet to a *host* (an IP address). But which of the host's many running programs should receive it? The transport layer adds **port numbers** — 16-bit identifiers that name a *process* (more precisely, a *socket*) — turning host-to-host delivery into **process-to-process** delivery. This act of directing incoming data to the correct process is **demultiplexing**; the reverse (gathering data from many processes onto the network) is **multiplexing**.

> **The socket and the connection-identifying tuple (a key concept):**
> - A **socket** is the endpoint of communication, identified by `(IP address, port)`.
> - A **UDP** socket is demultiplexed by the **2-tuple** `(destination IP, destination port)` — UDP doesn't care who sent it.
> - A **TCP** connection is identified by the full **4-tuple** `(source IP, source port, destination IP, destination port)`. This is why a server on port 80 can hold thousands of simultaneous connections — each is a distinct 4-tuple even though they all share the server's IP and port 80. The *client* side varies, so the tuples differ. (This 4-tuple is also exactly what NAT rewrites — Part 6.)

## 45.2 Port number ranges

| Range | Name | Use |
|---|---|---|
| 0–1023 | **Well-known** | Standard services (HTTP 80, HTTPS 443, SSH 22, DNS 53) — privileged |
| 1024–49151 | Registered | Vendor-assigned application ports |
| 49152–65535 | **Dynamic / ephemeral** | Temporary client-side ports for outgoing connections |

When your browser connects to a web server, *it* uses an ephemeral source port (e.g., 51200) and the *server* uses well-known port 80. The 4-tuple `(client IP, 51200, server IP, 80)` uniquely names that connection.

Essential well-known ports to memorize: **FTP 20/21, SSH 22, Telnet 23, SMTP 25, DNS 53, DHCP 67/68, HTTP 80, POP3 110, IMAP 143, HTTPS 443, SNMP 161**. (Full table in the appendix, Part 12.)

## 45.3 The two transport protocols, in one breath

- **UDP** — connectionless, unreliable, minimal. "Fire and forget." For apps that value *speed and low overhead* over guarantees (DNS, VoIP, gaming, streaming).
- **TCP** — connection-oriented, reliable, ordered, flow- and congestion-controlled byte stream. For apps that need *every byte, in order* (web, email, file transfer).

The choice between them is the application-class decision from Part 3 (§3.2): does timeliness matter more than completeness (UDP), or completeness more than timeliness (TCP)? The rest of this part is mostly about *how TCP delivers its guarantees*.

---

### Interview Questions — Transport Layer overview

#### Easy

**Q. What does the transport layer add that the network layer doesn't?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* **Process-to-process** delivery via **port numbers** (the network layer only reaches the right *host*; ports reach the right *program*). TCP additionally adds reliability, ordering, flow control, and congestion control on top of IP's best-effort service.

**Q. What four-tuple identifies a TCP connection?**
*Difficulty: Easy · ~1 min*

- *Answer:* `(source IP, source port, destination IP, destination port)`. This lets a single server port handle thousands of connections — each client connection is a distinct 4-tuple.

#### Medium

**Q. How can a web server on port 80 handle thousands of simultaneous connections that all target the same IP and port?**
*Difficulty: Medium · ~3 min*

- *Technical:* Each TCP connection is demultiplexed by the full **4-tuple** `(source IP, source port, destination IP, destination port)`, not just by the destination port. Although every connection shares the server's `(destination IP, 80)`, each client has a different source IP and/or a different ephemeral source port, so the four-tuples are all distinct. The server's OS maintains a separate socket/connection-state structure per unique 4-tuple, allowing simultaneous independent connections on the single listening port. (Contrast UDP, which demultiplexes only on the 2-tuple `(destination IP, destination port)`, so it can't distinguish senders at the transport layer the same way.)

---

# 46. UDP — User Datagram Protocol

## 46.1 The philosophy of minimalism

**UDP (RFC 768)** is deliberately *almost nothing* — a thin shim over IP that adds only ports and an optional checksum. It is connectionless (no handshake), unreliable (no ACKs, no retransmission), unordered (no sequence numbers), and has no flow or congestion control. This sounds like a list of failures, but it's a list of *features* for the right applications: UDP gets out of the way, giving the application **full control** and **minimal latency/overhead**.

## 46.2 The UDP header — just 8 bytes

```
 0                   1                   2                   3
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |        Destination Port       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            Length             |           Checksum            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          Data ...                             |
```

Four 16-bit fields: **Source Port, Destination Port, Length** (header + data), **Checksum** (Part 2's Internet checksum, computed over the data *plus a pseudo-header* that includes the IP source/destination addresses and protocol — so UDP can detect misdelivered packets). The checksum is technically optional in IPv4 (mandatory in IPv6). That's the *entire* protocol — 8 bytes vs TCP's 20+.

## 46.3 When UDP wins

- **DNS (Part 8)** — a query/response is one small round trip; TCP's handshake would *triple* the latency for no benefit. (Falls back to TCP only for large responses.)
- **Real-time media (VoIP, video, gaming)** — Part 3's canonical example: a retransmitted packet arrives too late to be useful, so loss is preferable to TCP's head-of-line blocking. Uses **RTP** (Part 8) over UDP for sequencing/timing.
- **DHCP (Part 6)** — broadcast-based bootstrapping where TCP's connection model doesn't fit.
- **SNMP, NTP** — simple request/response, loss-tolerant.
- **QUIC** — modern HTTP/3 transport built *on UDP* precisely to escape TCP's limitations while implementing its own reliability/congestion control in user space (§54).

> **The deep insight:** UDP's "weaknesses" are *delegation*. By providing nothing, UDP lets the application implement *exactly* the reliability/ordering/congestion behavior it needs — no more, no less. QUIC is the ultimate expression of this: it rebuilds TCP's guarantees on top of UDP, but in user space where they can evolve without waiting for OS/kernel updates. UDP is not "TCP minus features"; it's "a blank canvas."

---

### Interview Questions — UDP

#### Easy

**Q. Why is UDP's header only 8 bytes while TCP's is at least 20?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* UDP provides no connection state, sequencing, acknowledgement, flow control, or congestion control, so it needs no fields for them — just source/destination ports, length, and checksum. TCP's larger header carries sequence and ACK numbers, window size, flags, and options to support all the guarantees UDP omits.

#### Medium

**Q. DNS uses UDP by default. Why, and when does it switch to TCP?**
*Difficulty: Medium · ~3 min*

- *Technical:* A typical DNS lookup is a single small query and a single small response — one round trip. Using UDP avoids TCP's three-way handshake (which would add a full RTT of setup latency *before* the query even goes out, tripling the perceived delay) and avoids connection state overhead on busy resolvers handling millions of queries. Loss is handled simply by the resolver retransmitting the query after a timeout. DNS **switches to TCP** when the response is **too large to fit in a single UDP datagram** (historically >512 bytes, now negotiable via EDNS0) — for example, large record sets, DNSSEC-signed responses, or **zone transfers (AXFR)** between servers, which are bulk transfers needing TCP's reliability and flow control. So: UDP for the common small-and-fast case, TCP for the rare large-or-bulk case.

#### Hard

**Q. QUIC runs reliability and congestion control over UDP instead of using TCP. What does this design buy, and what does it cost?**
*Difficulty: Hard · ~5 min*

- *Technical:* QUIC (the transport under HTTP/3) implements TCP-like reliability, ordering, and congestion control **in user space, atop UDP**. **What it buys:** (1) **Evolvability** — TCP lives in the OS kernel, so improving it requires OS updates across billions of devices and middleboxes (a glacial process); QUIC's logic ships *with the application* (e.g., the browser), so it can be updated as fast as the app. (2) **No head-of-line blocking across streams** — TCP delivers a single ordered byte stream, so one lost segment stalls *everything* behind it (a serious problem for HTTP/2's multiplexed requests over one TCP connection); QUIC carries independent streams, so a loss in one stream doesn't block others. (3) **Faster connection setup** — QUIC combines the transport and TLS handshakes, achieving 1-RTT (or 0-RTT for resumed connections) versus TCP+TLS's multiple round trips. (4) **Connection migration** — a QUIC connection is identified by a connection ID, not the 4-tuple, so it survives an IP change (Wi-Fi → cellular) without breaking. **What it costs:** (1) **CPU/efficiency** — doing transport in user space over UDP is less efficient than kernel TCP with hardware offload (improving, but real). (2) **Middlebox friction** — some networks throttle or block UDP (historically deprioritized vs TCP), and firewalls/NATs understand TCP better. (3) **Complexity** — reimplementing congestion control correctly is hard, and bugs are now in application space. The meta-point: QUIC is the logical endpoint of UDP's "blank canvas" philosophy — escape the ossified, kernel-bound TCP by building a better, application-controlled transport on the one primitive (UDP) that the network treats as a dumb pipe. It trades kernel efficiency and network-friendliness for agility and reduced head-of-line blocking.

---

# 47. TCP — overview and header

## 47.1 What TCP guarantees

**TCP (RFC 793, updated by RFC 9293)** transforms IP's unreliable datagrams into a **reliable, ordered, full-duplex byte stream** between two processes. Its guarantees:
- **Connection-oriented** — a handshake establishes state before data flows (§48).
- **Reliable** — lost data is detected (via sequence numbers + ACKs + checksums) and retransmitted.
- **Ordered** — bytes are delivered to the application in the exact order sent, regardless of network reordering.
- **Byte-stream** — TCP presents data as a continuous stream of bytes, not discrete messages (it may split or merge application "writes" — a frequent source of bugs for those expecting message boundaries).
- **Full-duplex** — data flows both ways simultaneously on one connection.
- **Flow-controlled** (§51) and **congestion-controlled** (§52).

## 47.2 The TCP header (20–60 bytes)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Sequence Number (32 bits)                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Acknowledgment Number (32 bits)               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Offset|  Rsvd |U|A|P|R|S|F|         Window Size               |
|       |       |R|C|S|S|Y|I|                                   |
|       |       |G|K|H|T|N|N|                                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |        Urgent Pointer         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                  Options (0–40 bytes)         |    Padding    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Field | Bits | Purpose |
|---|---|---|
| Source / Dest Port | 16 each | Identify the processes |
| **Sequence Number** | 32 | Byte number of the *first byte* in this segment's data |
| **Acknowledgment Number** | 32 | *Next* byte the receiver expects (cumulative) |
| Data Offset | 4 | Header length in 32-bit words (min 5 = 20 bytes) |
| **Flags** | 6 (+more) | URG, ACK, PSH, RST, **SYN**, **FIN** (control bits) |
| **Window Size** | 16 | **rwnd** — bytes the receiver can accept (flow control, §51) |
| Checksum | 16 | Over header + data + pseudo-header |
| Urgent Pointer | 16 | Offset of urgent data (with URG flag; rarely used) |
| Options | 0–40 | MSS, window scaling, SACK, timestamps |

> **The single most important detail: sequence and ACK numbers count *bytes*, not segments or packets.** If a segment carries 500 bytes starting at sequence number 1000, the next segment starts at 1500, and the receiver ACKs with 1500 ("I have everything through byte 1499; send byte 1500 next"). This byte-granular, *cumulative* ACK scheme (an ACK of N means "all bytes up to N−1 received") is the foundation of TCP reliability and a constant exam/interview probe.

**The six core flags (URG, ACK, PSH, RST, SYN, FIN):**
- **SYN** — synchronize sequence numbers (connection setup, §48).
- **ACK** — the acknowledgment number is valid (set on nearly all segments after the first).
- **FIN** — sender is finished sending (teardown, §49).
- **RST** — abruptly reset/abort the connection (e.g., to a closed port).
- **PSH** — push buffered data to the application immediately.
- **URG** — urgent pointer is valid (legacy, rarely used).

---

### Interview Questions — TCP header

#### Easy

**Q. What do the sequence number and acknowledgment number count in TCP?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* They count **bytes**, not packets or segments. The sequence number is the byte position of the first byte of this segment's data in the overall stream; the acknowledgment number is the next byte the receiver expects (cumulative — "I've received everything up to this byte minus one"). This byte-stream numbering is what lets TCP handle arbitrary segmentation and reordering.

#### Medium

**Q. What is the difference between the PSH and URG flags?**
*Difficulty: Medium · ~2.5 min*

- *Technical:* **PSH** tells the receiving TCP to deliver the buffered data to the application **immediately** rather than waiting to accumulate more (useful for interactive data like keystrokes, so they aren't held in a buffer). **URG** marks the segment as containing **urgent data** and makes the **Urgent Pointer** field valid, indicating where the urgent data ends, so it can be processed out of band ahead of the normal stream. PSH affects *delivery timing* of normal in-order data; URG flags *priority/out-of-band* data. Both are legacy and rarely used in modern applications (which handle prioritization at the application layer), but they're frequently asked to test header knowledge.

---

# 48. Connection Establishment — the Three-Way Handshake

## 48.1 The mechanism

Before data flows, TCP establishes a connection by **synchronizing sequence numbers** in both directions and confirming both ends can send *and* receive. This takes **three** segments:

```
  Client                                      Server
  (CLOSED)                                    (LISTEN)
     │                                           │
     │  ──── SYN, seq=x ──────────────────────►  │   1. "Let's talk; my seq starts at x"
  (SYN_SENT)                                  (SYN_RCVD)
     │  ◄─── SYN+ACK, seq=y, ack=x+1 ──────────  │   2. "OK; my seq starts at y; I got your x"
     │                                           │
     │  ──── ACK, seq=x+1, ack=y+1 ───────────►  │   3. "Got your y; we're connected"
  (ESTABLISHED)                              (ESTABLISHED)
```

1. **SYN** — Client picks a random **Initial Sequence Number (ISN)** `x`, sends a segment with SYN=1, seq=x. → state `SYN_SENT`.
2. **SYN+ACK** — Server picks its own ISN `y`, replies with SYN=1, ACK=1, seq=y, ack=x+1 (acknowledging the client's SYN by expecting byte x+1). → state `SYN_RCVD`.
3. **ACK** — Client replies with ACK=1, seq=x+1, ack=y+1, confirming the server's SYN. → both ends `ESTABLISHED`.

> **Why ISNs are random (a security point):** if ISNs were predictable, an attacker could forge segments with valid sequence numbers and inject data or hijack/spoof connections (TCP sequence prediction attacks, famously used by Kevin Mitnick). Randomizing the ISN (per RFC 6528) makes this impractical.

## 48.2 Why three ways, not two?

This is *the* question. Two segments (SYN, SYN+ACK) would synchronize the *server's* knowledge of the client's ISN and the *client's* knowledge of the server's ISN — but the **server would have no confirmation that the client received its (the server's) SYN/ISN**. The third ACK provides that. More importantly, three-way handshake **prevents old, duplicate connection requests from creating phantom connections**:

> **The classic justification:** suppose an old, delayed SYN from a previous connection attempt arrives at the server. With a two-way handshake, the server would respond and immediately consider the connection open — but the client never intended this connection (it's a stale duplicate), so the server would have a half-open connection wasting resources. With the **three-way** handshake, the server's SYN+ACK goes to the client, and the client — recognizing it didn't initiate this (the ack number doesn't match any connection it's opening) — sends a **RST** instead of the final ACK, and no phantom connection forms. The third message is what lets both sides *agree* the connection is real and current. (This is also why SYN floods — sending many SYNs without completing the handshake — are an attack: they exhaust the server's half-open connection table; defended by **SYN cookies**.)

---

### Interview Questions — Three-Way Handshake

#### Easy

**Q. List the three segments of the TCP handshake and the flags set in each.**
*Difficulty: Easy · ~1.5 min*

- *Answer:* (1) Client → Server: **SYN** (seq=x). (2) Server → Client: **SYN + ACK** (seq=y, ack=x+1). (3) Client → Server: **ACK** (seq=x+1, ack=y+1). After step 3, both ends are ESTABLISHED.

#### Medium

**Q. Why does TCP use a three-way handshake instead of a two-way one?**
*Difficulty: Medium · ~3.5 min*

- *Technical:* Two reasons. (1) **Bidirectional synchronization with confirmation:** TCP is full-duplex, so *both* sides must agree on each other's initial sequence numbers, and each side must *confirm* the other received its ISN. Two messages would leave the server unsure whether the client received the server's SYN; the third ACK confirms it. (2) **Rejecting stale duplicate connection requests:** an old, delayed SYN from a previous attempt could otherwise reach the server and cause it to open a connection the client never wanted. With three-way, the server replies SYN+ACK, but the client (which didn't initiate this) recognizes the mismatch and sends a **RST**, preventing a phantom half-open connection. The third handshake message is what makes both ends *jointly confirm* a current, intentional connection — neither synchronization-with-confirmation nor stale-duplicate rejection is possible with only two messages.

#### Hard

**Q. What is a SYN flood attack, why does the three-way handshake make it possible, and how is it mitigated?**
*Difficulty: Hard · ~5 min*

- *Technical:* In the handshake, when a server receives a SYN, it allocates state for a **half-open connection** (records the client's ISN, its own ISN, enters SYN_RCVD) and sends SYN+ACK, then *waits* for the final ACK. A **SYN flood** exploits this: the attacker sends a flood of SYNs (often with **spoofed source IPs**) but never sends the final ACKs. Each SYN causes the server to allocate half-open connection state and hold it (waiting and retransmitting SYN+ACK until a timeout); the attacker's flood **exhausts the server's finite half-open connection table (backlog queue)**, so legitimate clients' SYNs are dropped — a denial of service. The vulnerability arises because the server commits resources *after the first message*, before the client has proven it's real (completed the handshake). **Mitigation — SYN cookies:** instead of allocating state on the SYN, the server encodes the connection state cryptographically into its own ISN (`y`) in the SYN+ACK — the ISN becomes a "cookie" derived from a hash of the connection 4-tuple, a secret, and a timestamp. The server then keeps **no state**. When a *legitimate* client returns the final ACK (whose ack number = y+1), the server can **reconstruct and validate** the state from the cookie, recreating the connection only for clients that actually completed the handshake. Spoofed half-opens consume no server memory because no state was stored. Other mitigations: increasing the backlog, reducing the SYN_RCVD timeout, rate limiting, and upstream filtering of spoofed addresses. SYN cookies are the elegant fix — they make the server *stateless* through the vulnerable window by offloading the state into the very sequence number the protocol already requires.

---

# 49. Connection Termination — the Four-Way Teardown

## 49.1 The mechanism

Because TCP is **full-duplex**, each direction of data flow must be closed *independently* — hence **four** segments (each direction needs a FIN and an ACK):

```
  Client                                      Server
  (ESTABLISHED)                               (ESTABLISHED)
     │  ──── FIN, seq=u ──────────────────────►  │   1. "I'm done sending"
  (FIN_WAIT_1)                                (CLOSE_WAIT)
     │  ◄─── ACK, ack=u+1 ─────────────────────  │   2. "OK, noted" (server may still send data)
  (FIN_WAIT_2)                                    │
     │            ... server finishes sending ... │
     │  ◄─── FIN, seq=v ───────────────────────  │   3. "Now I'm done too"
     │                                        (LAST_ACK)
     │  ──── ACK, ack=v+1 ────────────────────►  │   4. "OK, goodbye"
  (TIME_WAIT)                                  (CLOSED)
     │  ... wait 2·MSL ...                        │
  (CLOSED)
```

1. **FIN** — Client (the active closer) sends FIN, seq=u. → `FIN_WAIT_1`.
2. **ACK** — Server acknowledges (ack=u+1). → server `CLOSE_WAIT`, client `FIN_WAIT_2`. **The server's direction is still open** — it may have more data to send (this is a **half-close**).
3. **FIN** — When the server is done sending, it sends its own FIN, seq=v. → server `LAST_ACK`.
4. **ACK** — Client acknowledges (ack=v+1). → server `CLOSED`; client enters `TIME_WAIT`, waits **2·MSL**, then `CLOSED`.

## 49.2 Why four ways, and the mysterious TIME_WAIT

**Why four (vs the handshake's three)?** In the handshake, the server can combine its SYN and its ACK into one segment (SYN+ACK) because it's ready to both acknowledge and synchronize at once. In teardown, the server's ACK (step 2) and its FIN (step 3) usually **can't be combined**, because after acknowledging the client's FIN the server **may still have data to send** — it ACKs immediately but sends its FIN only later when *it* is finished. So the ACK and FIN are separate, making four segments. (If the server has nothing more to send, they *can* be combined, occasionally yielding a three-segment teardown.)

**Why TIME_WAIT (the 2·MSL wait)?** After sending the final ACK, the active closer waits **2·MSL (Maximum Segment Lifetime)** before fully closing, for two reasons:
1. **Ensure the final ACK was received.** If that ACK is lost, the server will time out and **retransmit its FIN**; the client must still be around (in TIME_WAIT) to **re-send the ACK**. Without the wait, the client would be gone, the server's retransmitted FIN would get a RST, and the server would close abnormally.
2. **Let old duplicate segments expire.** Any lingering, delayed segments from this connection must die out (within MSL) before the same 4-tuple could be reused for a *new* connection — otherwise a stale segment could be misinterpreted as belonging to the new connection. Waiting 2·MSL guarantees the network is "drained" of this connection's packets.

> **A real operational headache:** a server that initiates many connection closures accumulates many sockets stuck in **TIME_WAIT** (each tied up for 2·MSL, typically 60–120 s), potentially exhausting ports/resources. This is why high-connection-rate servers are designed so the **client** initiates the close (pushing TIME_WAIT to the many clients rather than the one server), and why options like `SO_REUSEADDR` and TCP timestamps exist. TIME_WAIT is correct and necessary, but at scale it bites — a favorite "have you operated real systems?" interview probe.

---

### Interview Questions — Four-Way Teardown

#### Easy

**Q. Why does TCP termination take four segments while establishment takes three?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* TCP is full-duplex, so each direction must be closed independently (a FIN and an ACK each way). In the handshake the server combines its SYN and ACK into one segment; in teardown the server's ACK (of the client's FIN) and its own FIN usually can't be combined, because after acknowledging it may still have data to send — so they're separate segments, giving four.

#### Medium

**Q. What is the purpose of the TIME_WAIT state?**
*Difficulty: Medium · ~3 min*

- *Technical:* After the active closer sends the final ACK, it waits **2·MSL** in TIME_WAIT for two reasons. (1) **Reliable final ACK delivery:** if the final ACK is lost, the peer retransmits its FIN; the closer must remain (in TIME_WAIT) to re-acknowledge it, ensuring the peer can close cleanly rather than erroring out. (2) **Draining old duplicates:** it lets any delayed/duplicate segments from this connection expire (they can't live longer than MSL) before the same 4-tuple could be reused for a new connection, preventing a stale segment from being mistaken as part of the new connection. The 2·MSL duration covers one MSL for the FIN to arrive plus one for the ACK to return.

#### Hard

**Q. A high-throughput server shows tens of thousands of sockets in TIME_WAIT and starts failing to accept new connections. Diagnose and propose fixes.**
*Difficulty: Hard · ~5 min*

- *Technical:* **Diagnosis:** TIME_WAIT sockets accumulate on whichever side **actively closes** the connection. If the *server* is the active closer (common for short-lived request/response connections it terminates), each closed connection leaves a socket in TIME_WAIT for 2·MSL (often 60–120 s), holding the local `(IP, port)` of the 4-tuple. At a high connection *rate*, these accumulate faster than they expire, exhausting the available **ephemeral port range** for new outbound connections or hitting per-socket/table limits — so new connections fail. **Fixes (in rough order of preference):** (1) **Make the client the active closer** where possible — pushing the TIME_WAIT burden onto the many clients (each closes few connections) instead of the one server (which closes many); this is the architecturally cleanest fix. (2) **Use persistent / keep-alive connections** (HTTP keep-alive) to reuse connections rather than opening/closing one per request, drastically reducing close frequency. (3) **Enable TCP timestamps + `tcp_tw_reuse`** (Linux) so the kernel can safely reuse TIME_WAIT sockets for new *outbound* connections when timestamps prove no old-segment ambiguity. (4) **Widen the ephemeral port range** and tune `net.ipv4.ip_local_port_range`. (5) Connection pooling / load balancing to spread load. **What *not* to do:** blindly setting `tcp_tw_recycle` (removed in modern kernels — it broke NAT'd clients) or slashing MSL, which reintroduce the very correctness problems TIME_WAIT prevents (lost-final-ACK and stale-duplicate). The mature answer recognizes TIME_WAIT is *correct behavior* and addresses the *connection-churn pattern* rather than disabling the safety mechanism.

---

# 50. TCP Sliding Window & Reliable Transfer

## 50.1 From Part 3's ARQ to TCP

TCP's reliability is a **byte-oriented sliding window** — the direct descendant of Part 3's ARQ protocols, scaled to end-to-end use. Recall the spectrum: Stop-and-Wait (window 1, terrible on long links), Go-Back-N (cumulative ACKs, resend everything after a loss), Selective Repeat (buffer out-of-order, resend only what's lost). **TCP is a pragmatic hybrid:**
- It uses **cumulative ACKs** like Go-Back-N (an ACK of N means "all bytes through N−1 received").
- But with the **SACK (Selective Acknowledgment)** option, it can also tell the sender *exactly which* non-contiguous blocks arrived — like Selective Repeat — so the sender retransmits only the missing pieces, not everything after the gap.

The sender maintains a window of **unacknowledged bytes in flight**; as ACKs arrive, the window slides forward, allowing new bytes to be sent — keeping the pipe full (Part 2's bandwidth-delay product determines how full it *can* be).

## 50.2 The sender's window structure

```
   |---- sent & ACKed ----|---- sent, not yet ACKed ----|-- can send now --|-- can't send yet --|
   ^                       ^                             ^                  ^
  (slides right as ACKs arrive)                     (window edge)
   <───────────────────── window (≤ min(rwnd, cwnd)) ──────────────────────>
```

The window size is bounded by **`min(rwnd, cwnd)`** — the *minimum* of the receiver's advertised window (flow control, §51) and the sender's congestion window (congestion control, §52). This single expression is the heart of TCP: **TCP sends as fast as the slower of "what the receiver can handle" and "what the network can handle."**

## 50.3 Detecting and recovering loss

- **Timeout-based:** if an ACK doesn't arrive within the **retransmission timeout (RTO**, §53), the sender assumes loss and retransmits (and treats it as a severe congestion signal, §52).
- **Duplicate-ACK-based (fast retransmit):** because ACKs are cumulative, a lost segment causes the receiver to keep ACKing the *same* (pre-gap) byte for every subsequent out-of-order segment it gets. When the sender sees **3 duplicate ACKs**, it infers the gap segment is lost (not merely delayed) and **retransmits immediately**, without waiting for the timeout — a major latency win (§52).

---

### Interview Questions — Sliding Window

#### Easy

**Q. What two quantities bound the TCP sender's window, and which governs it at any moment?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* The send window is `min(rwnd, cwnd)` — the minimum of the **receiver's advertised window (rwnd**, flow control) and the **congestion window (cwnd**, congestion control). At any moment the *smaller* one governs: TCP sends no faster than the slower of what the receiver can absorb and what the network can carry.

#### Medium

**Q. How is TCP a hybrid of Go-Back-N and Selective Repeat?**
*Difficulty: Medium · ~3 min*

- *Technical:* TCP uses **cumulative acknowledgments** like Go-Back-N — an ACK of byte N confirms all bytes up to N−1, and a receiver that gets out-of-order data keeps ACKing the last in-order byte. This GBN-like behavior means a naive TCP would retransmit everything after a loss. But TCP also supports the **SACK (Selective Acknowledgment)** option, by which the receiver reports the *specific* non-contiguous byte ranges it has buffered — like Selective Repeat — so the sender can retransmit *only* the missing segments rather than the whole window. Additionally, the receiver **buffers out-of-order segments** (SR-like) rather than discarding them (GBN would discard). So TCP gets GBN's simple cumulative-ACK baseline plus SR's efficient selective retransmission and out-of-order buffering — the practical best of both, which is exactly the trade-off Part 3 set up.

---

# 51. Flow Control

## 51.1 The receiver throttles the sender

**Flow control** prevents a fast sender from overflowing a slow *receiver's* buffer (Part 3's definition — distinct from congestion control, which protects the *network*). TCP implements it with the **receive window (rwnd)**: in every ACK, the receiver advertises (in the 16-bit Window Size field) how many *more bytes* it can currently accept (its free buffer space). The sender must keep its in-flight unacknowledged data **≤ rwnd**.

As the receiving application reads data from the buffer, space frees up and rwnd grows; if the application is slow and the buffer fills, rwnd shrinks — possibly to **zero**, telling the sender to stop entirely.

## 51.2 The zero-window problem and the persist timer

If the receiver advertises **rwnd = 0**, the sender stops. But how does the sender learn when space reopens? The receiver *would* send an update — but that update is itself a pure ACK with no data, and **if it's lost, both sides deadlock forever** (sender waits for a window update; receiver thinks it already sent one). TCP breaks this with the **persist timer**: while the window is zero, the sender periodically sends a **1-byte "window probe"** to force the receiver to re-advertise its current window. This guarantees the connection can't deadlock on a lost window update — an elegant fix for a subtle failure mode.

## 51.3 Silly Window Syndrome

A pathology where tiny windows lead to tiny, inefficient segments (lots of header overhead for little data). Two fixes: **Clark's solution** (receiver side — don't advertise a small window; wait until it can advertise a worthwhile amount) and **Nagle's algorithm** (sender side — coalesce small writes: don't send a small segment while an earlier small segment is still unacknowledged; wait to batch more data). Nagle's algorithm interacts badly with delayed ACKs for some interactive apps (causing latency spikes), which is why latency-sensitive applications often disable it (`TCP_NODELAY`).

---

### Interview Questions — Flow Control

#### Easy

**Q. How does TCP implement flow control?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* Via the **receive window (rwnd)**: in every ACK the receiver advertises how many more bytes its buffer can accept (the Window Size field). The sender limits its unacknowledged in-flight data to ≤ rwnd, so it never overflows the receiver. As the receiving app consumes data, rwnd grows; if the buffer fills, rwnd can drop to zero, pausing the sender.

#### Medium

**Q. What is the zero-window deadlock and how does TCP prevent it?**
*Difficulty: Medium · ~3 min*

- *Technical:* When the receiver's buffer fills, it advertises **rwnd = 0**, and the sender stops sending. When the receiving application later drains the buffer, the receiver sends a window update advertising the reopened space — but that update is a pure ACK with no data, so TCP doesn't retransmit it if it's lost. If it *is* lost, the sender waits forever for permission to send, and the receiver believes it already granted permission — a **deadlock**. TCP prevents this with the **persist timer**: while rwnd is zero, the sender periodically transmits a **1-byte window probe**, forcing the receiver to respond with its current window. Eventually a probe elicits a non-zero window (or re-confirms zero), so the connection can never hang permanently on a lost window update.

#### Hard

**Q. Distinguish flow control and congestion control precisely, and explain why TCP needs both.**
*Difficulty: Hard · ~4 min*

- *Technical:* **Flow control** protects the **receiver** — it prevents the sender from overrunning the *receiver's* finite buffer, governed by the receiver-advertised **rwnd**. **Congestion control** protects the **network** — it prevents the sender(s) from overwhelming the capacity of the *links and routers* along the path, governed by the sender-computed **cwnd** (inferred from loss/delay signals). They address *different bottlenecks*: a fast sender and a slow receiver on an otherwise empty fast network is a *flow-control* problem (rwnd limits it); many senders saturating a shared router on a network with fast receivers is a *congestion* problem (cwnd limits it). TCP needs **both** because either bottleneck can dominate independently: rwnd would not protect the network (it only reflects the receiver's buffer, not the path's congestion), and cwnd would not protect the receiver (it only reflects network conditions, not the receiver's buffer). The sender therefore limits its window to **`min(rwnd, cwnd)`** — respecting whichever constraint is currently tighter. Conflating the two is the most common transport-layer error; the clean discriminator is *receiver buffer (flow)* vs *network capacity (congestion)*.

---

# 52. Congestion Control

## 52.1 The problem: the tragedy of the shared network

The crown jewel of TCP, and the most-tested topic in transport. The network's links and router buffers are **shared and finite**. If senders collectively push more traffic than the network can carry, router queues overflow, packets are dropped, senders retransmit, queues overflow *more* — a positive feedback loop called **congestion collapse**, which nearly killed the early Internet in **October 1986** (throughput on a link between LBL and UC Berkeley collapsed from 32 kbps to **40 bps** — a 1000× drop). Van Jacobson's congestion control (1988) saved it, and its core ideas run in every TCP today.

The challenge: **no one tells the sender how congested the network is.** TCP must *infer* congestion from indirect signals — primarily **packet loss** (a dropped packet, detected by timeout or duplicate ACKs, is treated as a sign of an overflowing queue) and, in newer variants, **delay** or explicit marking (ECN). TCP then maintains a **congestion window (cwnd)** — its *estimate* of how many bytes the network can safely carry — and adjusts it dynamically.

## 52.2 AIMD — the core principle

TCP's congestion control is governed by **Additive Increase, Multiplicative Decrease (AIMD)**:
- **Additive Increase:** when things are going well (ACKs arriving), *cautiously* probe for more bandwidth — increase cwnd **linearly** (by ~1 MSS per RTT).
- **Multiplicative Decrease:** when congestion is detected (loss), back off **aggressively** — *halve* cwnd.

This asymmetry (gentle up, sharp down) is deliberate and *provably leads to fairness and stability*: it's the mathematically-justified strategy for many senders sharing a link to converge toward an equal, efficient allocation. The result is TCP's signature **sawtooth** throughput pattern.

```
cwnd
 │           /|        /|        /|
 │          / |       / |       / |       ← additive increase (linear probe up)
 │         /  |      /  |      /  |
 │        /   ↓     /   ↓     /   ↓        ← multiplicative decrease (halve on loss)
 │       /    |    /    |    /
 │______/_____|___/_____|___/______________  time
        (the AIMD "sawtooth")
```

## 52.3 The four phases (the algorithm)

Define **MSS** (Maximum Segment Size) and a threshold **ssthresh** that separates the two growth modes.

**1. Slow Start (exponential growth).** Start `cwnd = 1 MSS` (modern: ~10). For every ACK, increase cwnd — so cwnd **doubles every RTT** (1 → 2 → 4 → 8 …). "Slow start" is a misnomer: it grows *exponentially*, but it *starts* from a small, cautious value (probing the unknown network gently rather than blasting at full rate). Continue until `cwnd ≥ ssthresh`, then switch to congestion avoidance.

**2. Congestion Avoidance (linear growth).** Once `cwnd ≥ ssthresh`, grow *additively*: cwnd increases by ~1 MSS **per RTT** (precisely, `cwnd += MSS²/cwnd` per ACK). This is the gentle probing of AIMD — the network is near its estimated capacity, so increase cautiously.

**3. On Timeout (severe congestion).** A timeout means a segment was lost *and* not even enough later segments arrived to trigger duplicate ACKs — interpreted as serious congestion. Response: **`ssthresh = cwnd / 2`**, then **`cwnd = 1 MSS`**, and re-enter **slow start**. (This is the harshest response — drop all the way to 1.)

**4. On 3 Duplicate ACKs — Fast Retransmit + Fast Recovery.** Three dup ACKs mean a segment was lost *but* later segments are still arriving (the network is still delivering) — milder congestion than a timeout. Response:
- **Fast Retransmit:** retransmit the missing segment *immediately*, without waiting for the timeout (the latency win from §50).
- **Fast Recovery (TCP Reno):** set **`ssthresh = cwnd / 2`** and **`cwnd = ssthresh`** (halve, but **don't** drop to 1), then continue in **congestion avoidance**. Because the network is clearly still delivering data, Reno avoids the drastic slow-start restart — it just halves and keeps going. This is the key improvement of **Reno over Tahoe** (Tahoe dropped to cwnd=1 on *any* loss, including 3 dup ACKs).

## 52.4 Tahoe vs Reno (and beyond)

| Variant | On 3 dup ACKs | On timeout | Key idea |
|---|---|---|---|
| **Tahoe** (1988) | Fast retransmit, then **cwnd=1, slow start** | cwnd=1, slow start | First congestion control |
| **Reno** (1990) | Fast retransmit + **Fast Recovery (cwnd=ssthresh)** | cwnd=1, slow start | Don't over-react to mild loss |
| **NewReno** | Improved fast recovery for multiple losses | same | Handles multiple losses per window |
| **CUBIC** (Linux default) | cubic function of time since last loss | — | Scales to high-BDP links |
| **BBR** (Google, 2016) | models bandwidth & RTT directly, not loss | — | Loss-agnostic; great on lossy/wireless |

> **Why modern variants moved beyond loss-as-congestion:** classic TCP equates *loss* with *congestion*, which is wrong on **wireless links** (where loss is often from radio errors, not congestion) and on **high-BDP links** (where AIMD's gentle additive increase takes ages to fill a fat pipe). **CUBIC** uses a cubic growth function to ramp up faster on big pipes; **BBR** abandons loss-signaling entirely and instead *directly estimates* the bottleneck bandwidth and RTT, pacing transmission to match — performing far better on lossy/long links. This is active, evolving territory (and a strong interview talking point): the 1988 loss-equals-congestion assumption is increasingly inadequate for modern networks.

## 52.5 Worked sawtooth example

> Let MSS = 1 (work in MSS units), initial `cwnd = 1`, initial `ssthresh = 8`.
>
> | RTT | Phase | cwnd | Event |
> |---|---|---|---|
> | 1 | Slow start | 1 | |
> | 2 | Slow start | 2 | doubling |
> | 3 | Slow start | 4 | doubling |
> | 4 | Slow start | 8 | reaches ssthresh → switch |
> | 5 | Cong. avoid | 9 | linear +1 |
> | 6 | Cong. avoid | 10 | |
> | 7 | Cong. avoid | 11 | |
> | 8 | Cong. avoid | 12 | **3 dup ACKs!** |
> | — | Fast recovery | ssthresh=6, cwnd=6 | halve, continue CA |
> | 9 | Cong. avoid | 7 | linear +1 from 6 |
> | 10 | Cong. avoid | 8 | |
>
> If instead a **timeout** had occurred at cwnd=12: ssthresh=6, **cwnd=1**, restart slow start (1→2→4 then linear from 6). The difference between the two loss signals — timeout (drop to 1) vs 3 dup ACKs (halve) — is the single most-tested distinction in congestion control.

---

### Interview Questions — Congestion Control

#### Easy

**Q. What does AIMD stand for and what does each part do?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* **Additive Increase, Multiplicative Decrease.** Additive increase: grow the congestion window linearly (≈1 MSS per RTT) when things go well, cautiously probing for more bandwidth. Multiplicative decrease: halve the window sharply when congestion (loss) is detected. The gentle-up/sharp-down asymmetry produces TCP's sawtooth and converges to fair, stable sharing.

**Q. What does TCP use as its signal that the network is congested?**
*Difficulty: Easy · ~1 min*

- *Answer:* Primarily **packet loss**, detected either by a **timeout** (severe) or by **three duplicate ACKs** (milder). No one explicitly tells TCP about congestion, so it infers it from these loss signals (newer variants like BBR also use delay/bandwidth estimates, and ECN provides explicit marking).

#### Medium

**Q. Why does TCP respond differently to a timeout versus three duplicate ACKs?**
*Difficulty: Medium · ~3.5 min*

- *Technical:* The two signals indicate *different severities* of congestion. **Three duplicate ACKs** mean a segment was lost but **later segments are still arriving** (that's what generated the duplicate ACKs) — so the network is congested but **still delivering data**: a mild signal. TCP responds with **Fast Retransmit** (resend the lost segment immediately) and **Fast Recovery** (halve cwnd to ssthresh and continue in congestion avoidance, *not* dropping to 1) — a measured response that keeps the connection flowing. A **timeout** means an ACK didn't arrive at all within the RTO, and *not even enough later segments arrived to trigger duplicate ACKs* — suggesting the network is **severely congested or the path has broken down**, delivering little or nothing. TCP responds drastically: set ssthresh = cwnd/2, drop **cwnd to 1 MSS**, and restart slow start — essentially rebuilding its bandwidth estimate from scratch. Matching the response to the signal's severity (mild → halve; severe → reset) is what makes TCP both responsive and stable; over-reacting to mild loss (as Tahoe did) wastes throughput, while under-reacting to severe loss risks congestion collapse.

#### Hard

**Q. Classic TCP treats packet loss as the signal of congestion. Explain why this assumption fails on wireless and high-bandwidth-delay-product links, and how BBR addresses it.**
*Difficulty: Hard · ~5 min*

- *Technical:* The loss-equals-congestion assumption (Van Jacobson, 1988) was correct for the wired networks of its era, where buffers overflowing was essentially the only cause of loss. It **fails in two modern regimes:**
  - **Wireless links:** packets are frequently lost to **radio-layer errors** (interference, fading, multipath) that have *nothing to do with congestion*. Classic TCP misreads these errors as congestion and **needlessly halves cwnd**, collapsing throughput on a link that isn't actually congested — a major reason naive TCP performs poorly over Wi-Fi/cellular.
  - **High-BDP ("long fat") links:** to fill a high-bandwidth, high-latency pipe you need a huge window (Part 2's bandwidth-delay product). AIMD's **additive increase adds only ~1 MSS per RTT**, so after a loss halves the window, climbing back to fill, say, a 10 Gbps × 100 ms (= 12.5 MB BDP) pipe takes thousands of RTTs — *minutes* of underutilization. The recovery is far too slow for the pipe size, and a *single* spurious loss devastates throughput.
  - **BBR (Bottleneck Bandwidth and Round-trip propagation time, Google 2016)** abandons loss as the primary signal. Instead it **directly models the path**: it continuously estimates the **bottleneck bandwidth** (max delivery rate observed) and the **minimum RTT** (propagation delay with empty queues), and **paces** its sending rate to match `bandwidth × min-RTT` — the bandwidth-delay product, the amount that keeps the pipe exactly full *without* building queues. Because it targets the operating point of maximum bandwidth and minimum delay directly (rather than reacting to loss), BBR (1) **ignores non-congestion loss** (wireless errors don't trip it), and (2) **fills high-BDP pipes quickly** (it ramps to the measured bandwidth rather than crawling up additively). The trade-offs/criticisms: BBR can be **unfair to loss-based flows** (CUBIC) sharing a link (it may grab more than its share), and early versions had issues with deep buffers and RTT-unfairness — actively refined in BBRv2/v3. The takeaway for an interview: the foundational 1988 assumption is increasingly mismatched to today's wireless and high-speed networks, and the frontier of congestion control (CUBIC for scaling, BBR for model-based control) is about replacing the crude loss signal with richer, more direct measurements of what the network is actually doing.

---

# 53. TCP Timers & RTT Estimation

## 53.1 The four timers

TCP maintains several timers; the most important is the **retransmission timer**:

1. **Retransmission Timer (RTO):** the time the sender waits for an ACK before retransmitting. Set adaptively from measured RTT (§53.2). Too short → spurious retransmissions; too long → slow recovery from loss. Getting this right is critical.
2. **Persistence Timer:** drives zero-window probes to avoid the flow-control deadlock (§51.2).
3. **Keepalive Timer:** detects a dead peer on an idle connection (default ~2 hours); sends probes, closes the connection if unanswered.
4. **TIME_WAIT (2·MSL) Timer:** holds the connection in TIME_WAIT after close (§49.2).

## 53.2 RTT estimation — getting RTO right

The RTO must adapt to the path's actual RTT, which varies. TCP estimates a **smoothed RTT (SRTT)** and its **variation (RTTVAR)** using an exponentially-weighted moving average (Jacobson/Karels algorithm, 1988):

```
   SRTT    = (1 − α)·SRTT    + α·(RTT_sample)        (α = 1/8)
   RTTVAR  = (1 − β)·RTTVAR  + β·|SRTT − RTT_sample|  (β = 1/4)
   RTO     = SRTT + 4·RTTVAR
```

The `4·RTTVAR` margin is the key insight: RTO is set not just to the *average* RTT but to the average **plus a generous allowance for variation**, so normal jitter doesn't trigger false retransmissions, while genuine loss is still caught reasonably quickly.

> **Karn's algorithm** solves a subtle ambiguity: when a segment is retransmitted and an ACK arrives, you *can't tell* whether the ACK is for the original or the retransmission — so you can't reliably measure its RTT. Karn's rule: **don't take RTT samples from retransmitted segments** (avoid corrupting SRTT with ambiguous measurements), and **use exponential backoff** — double the RTO on each successive retransmission of the same segment — so a congested network isn't hammered with retransmissions at a fixed interval. These two rules make RTT estimation robust under loss.

---

### Interview Questions — TCP Timers

#### Easy

**Q. What is the RTO and what happens if it's set too low or too high?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* The **Retransmission Timeout** is how long the sender waits for an ACK before retransmitting. Too **low** → spurious retransmissions (resending data that was merely delayed, wasting bandwidth and worsening congestion). Too **high** → slow recovery (the sender sits idle a long time before noticing a real loss, hurting throughput). TCP sets it adaptively from measured RTT plus a variance margin.

#### Medium

**Q. Why does TCP compute RTO as SRTT + 4·RTTVAR rather than just using the average RTT?**
*Difficulty: Medium · ~3 min*

- *Technical:* If RTO were just the smoothed average RTT (SRTT), then any normal upward fluctuation in delay — jitter from queuing, route changes, etc. — would push an ACK past the timeout and trigger a **spurious retransmission** for data that wasn't actually lost, wasting bandwidth and (worse) causing TCP to needlessly cut its congestion window. By adding **4× the RTT variance (RTTVAR)**, TCP sets the timeout well above the typical range of RTT fluctuation, so ordinary jitter stays within the timeout and only genuine losses (which delay ACKs far beyond the normal variation) trigger retransmission. The factor 4 is an engineering choice balancing responsiveness (catch real losses promptly) against robustness (tolerate jitter) — it makes RTO adaptive to *both* the path's mean delay and its volatility, which a plain average can't.

---

# 54. TCP vs UDP & the modern landscape (QUIC)

## 54.1 The definitive comparison

| Property | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (handshake) | Connectionless |
| Reliability | Reliable (ACK + retransmit) | Unreliable (best-effort) |
| Ordering | In-order delivery | No ordering |
| Flow control | Yes (rwnd) | No |
| Congestion control | Yes (AIMD) | No |
| Header size | 20–60 bytes | 8 bytes |
| Speed/overhead | Higher overhead, higher latency | Minimal overhead, low latency |
| Data boundaries | Byte stream (no boundaries) | Preserves message boundaries |
| Use cases | Web, email, file transfer | DNS, VoIP, gaming, streaming, DHCP |
| Demux | 4-tuple | 2-tuple |

## 54.2 Why the future is "TCP-like over UDP"

The modern twist (foreshadowed in §46): **QUIC** (HTTP/3's transport) is **TCP-like reliability and congestion control implemented over UDP**, in user space. It exists because TCP — frozen in OS kernels and crusted over by middleboxes — became **ossified** and couldn't evolve, and because its single ordered byte stream causes **head-of-line blocking** that hurts multiplexed HTTP. QUIC keeps TCP's guarantees but adds independent streams (no cross-stream HOL blocking), combined transport+TLS handshake (1-RTT or 0-RTT setup), and connection migration (survives IP changes). It's the clearest sign that the *functions* of the transport layer endure while their *implementation* migrates from the kernel toward the application — the end-to-end principle pushing intelligence even further toward the edge.

---

### Interview Questions — TCP vs UDP

#### Easy

**Q. Give two applications each that are better suited to TCP and to UDP, with the reason.**
*Difficulty: Easy · ~1.5 min*

- *Answer:* **TCP:** web (HTTP) and file transfer (FTP) — every byte must arrive in order, completeness matters more than a little latency. **UDP:** VoIP/video and online gaming — timeliness matters more than completeness; a late retransmission is useless, so loss is preferable to delay. (Also DNS and DHCP for UDP — small, fast, loss-tolerant request/response.)

#### Hard

**Q. HTTP/2 multiplexes many requests over one TCP connection but suffers head-of-line blocking; HTTP/3 over QUIC fixes it. Explain the mechanism.**
*Difficulty: Hard · ~4 min*

- *Technical:* **HTTP/2** put many concurrent requests/responses (streams) onto a **single TCP connection** to avoid the overhead of many connections. But TCP provides a **single, strictly-ordered byte stream** — it delivers bytes to the application only *in order*. If one segment is lost, TCP **holds back all subsequent bytes** (even those belonging to *other*, independent HTTP/2 streams that arrived fine) until the lost segment is retransmitted and fills the gap. So a single packet loss stalls *every* multiplexed stream — **transport-layer head-of-line (HOL) blocking** — defeating much of multiplexing's benefit on lossy paths. **HTTP/3 over QUIC** fixes this by making **streams independent at the transport layer**: QUIC (over UDP) tracks loss and ordering *per stream*, not for one monolithic byte stream. A packet loss affecting stream A blocks only stream A's delivery; streams B, C, D continue to be delivered to the application uninterrupted, because QUIC knows their bytes are complete and independent. Eliminating cross-stream HOL blocking is one of QUIC's headline wins (alongside faster handshakes and connection migration), and it's impossible to achieve within TCP precisely because TCP's abstraction is a *single* ordered stream — the fix required moving the transport logic out of TCP and into QUIC over UDP.

---

# Part 7 Numericals — Solved Set

### N1. Effective window
*rwnd = 64 KB, cwnd = 20 KB. How much can the sender have in flight?*
- Send window = `min(rwnd, cwnd) = min(64, 20) = 20 KB`. Congestion is the binding constraint here.

### N2. Throughput from window and RTT
*Window = 64 KB, RTT = 40 ms. Maximum throughput?*
- `Throughput ≈ window / RTT = 64 KB / 0.04 s = 64×8×1000 bits / 0.04 = 512,000 / 0.04 = 12.8 Mbps`. (To go faster you need a bigger window — window scaling.)

### N3. Window scaling need (ties to Part 2 BDP)
*Link 1 Gbps, RTT 80 ms. Minimum window to saturate? Can a 64 KB window do it?*
- BDP = `10⁹ × 0.08 = 8×10⁷ bits = 10 MB`. A 64 KB window gives only `64 KB / 0.08 s = 64×8×1000/0.08 ≈ 6.4 Mbps` — 0.64% of capacity. **Window scaling (RFC 7323) is mandatory** to use a 10 MB window.

### N4. Slow start growth
*cwnd starts at 1 MSS, ssthresh = 16 MSS. After how many RTTs does it reach ssthresh, and what's cwnd at RTT 6?*
- Doubling: RTT1=1, 2=2, 3=4, 4=8, 5=16 → reaches ssthresh at **RTT 5**. RTT 6 enters congestion avoidance: cwnd = 17 MSS.

### N5. RTO calculation
*SRTT = 100 ms, RTTVAR = 20 ms. RTO?*
- `RTO = SRTT + 4·RTTVAR = 100 + 4×20 = 180 ms`.

### N6. Congestion window after events
*cwnd = 32 MSS when a timeout occurs. New ssthresh and cwnd? Then if instead 3 dup ACKs (Reno)?*
- **Timeout:** ssthresh = 32/2 = 16, **cwnd = 1**, slow start. **3 dup ACKs (Reno fast recovery):** ssthresh = 16, **cwnd = 16**, continue congestion avoidance.

### N7. Sequence numbers
*A segment carries 1460 bytes of data with sequence number 5000. What ACK does the receiver send, and what's the next segment's sequence number?*
- Receiver ACKs `5000 + 1460 = 6460` ("send byte 6460 next"). Next segment's seq = 6460.

---

# Part 7 Cheat Sheet

## Core facts
- **Socket** = (IP, port). **TCP connection** = 4-tuple (srcIP, srcPort, dstIP, dstPort). UDP demux = 2-tuple.
- **Send window** = `min(rwnd, cwnd)`. **Throughput ≈ window / RTT**.
- Seq/ACK numbers count **bytes**; ACK is **cumulative** (= next byte expected).
- Flags: **SYN** (setup), **ACK**, **FIN** (teardown), **RST** (abort), PSH, URG.

## Handshake / teardown
- **3-way:** SYN → SYN+ACK → ACK. (3 because server combines SYN+ACK; rejects stale duplicates.)
- **4-way:** FIN → ACK → FIN → ACK. (4 because full-duplex; ACK and FIN can't combine if server still has data.)
- **TIME_WAIT = 2·MSL** (ensure final ACK; drain old duplicates). **SYN flood → SYN cookies.**

## Congestion control (most-tested)
- **AIMD:** additive increase (+1 MSS/RTT), multiplicative decrease (halve). Sawtooth.
- **Slow start:** cwnd doubles per RTT (exponential) until ssthresh.
- **Congestion avoidance:** +1 MSS per RTT (linear) above ssthresh.
- **Timeout:** ssthresh = cwnd/2, **cwnd = 1**, slow start. (Severe)
- **3 dup ACKs (Reno):** fast retransmit + fast recovery: ssthresh = cwnd/2, **cwnd = ssthresh**. (Mild)
- **Tahoe** drops to 1 on *any* loss; **Reno** halves on 3 dup ACKs. **CUBIC** (high-BDP), **BBR** (model-based, loss-agnostic).

## Timers & RTT
- `SRTT = 7/8·SRTT + 1/8·sample`; `RTO = SRTT + 4·RTTVAR`. **Karn:** no RTT samples from retransmissions; exponential RTO backoff.
- Timers: retransmission (RTO), persistence (zero-window probe), keepalive, TIME_WAIT.

## Facts students forget
- Flow control = protect **receiver** (rwnd); congestion control = protect **network** (cwnd).
- "Slow start" grows **exponentially** (it just *starts* small).
- Zero-window deadlock → **persist timer** sends 1-byte probes.
- DNS uses **UDP**, switches to **TCP** for large/zone-transfer responses.
- QUIC = TCP-like over **UDP**, fixes HTTP/2's head-of-line blocking.

---

# Part 7 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 6 (transport layer, TCP/UDP, congestion control).
- Kurose & Ross — Ch. 3 (transport layer) — *the* best treatment of reliable transfer, flow control, and congestion control, building from ARQ to TCP exactly as this part does.
- Stevens, *TCP/IP Illustrated, Vol. 1* — the definitive packet-level TCP reference with real traces (handshake, teardown, congestion behavior).

**Primary sources / standards**
- **RFC 768** (UDP), **RFC 793 / 9293** (TCP), **RFC 7323** (window scaling, timestamps), **RFC 2018** (SACK), **RFC 5681** (TCP congestion control), **RFC 6298** (RTO computation), **RFC 6528** (ISN randomization).
- Van Jacobson, "Congestion Avoidance and Control," *SIGCOMM*, 1988 — the foundational congestion-control paper (read this one).
- Cardwell et al., "BBR: Congestion-Based Congestion Control," *ACM Queue*, 2016.
- **RFC 9000** (QUIC), **RFC 9114** (HTTP/3).

**Tools & practice**
- Wireshark: capture and inspect a handshake (filter `tcp.flags.syn==1`), teardown, and the congestion sawtooth; `tcp.analysis.retransmission` to see retransmits.
- Linux: `ss -s`, `ss -t -o`, `sysctl net.ipv4.tcp_congestion_control` (try `cubic` vs `bbr`), `tcpdump`.
- Stanford CS144's labs (build a working TCP) are the single best way to truly understand this part.

**Lectures**
- Stanford CS144 (the TCP lectures + labs); MIT 6.829 (congestion control depth); NPTEL *Computer Networks* (transport-layer numericals for GATE).

---

> **End of Part 7.** You now have the transport layer in full: UDP's principled minimalism, TCP's reliable byte stream, the handshake/teardown state machines, the sliding window completing Part 3's ARQ story end-to-end, the flow-control/congestion-control distinction, and the AIMD congestion-control machinery that saved and still runs the Internet. The congestion-control phases (slow start, congestion avoidance, the timeout-vs-3-dup-ACKs distinction, AIMD) are the highest-yield exam material; the SYN-cookie, TIME_WAIT-at-scale, and BBR reasoning are the deepest interview material.
>
> **Next in sequence: Part 8 — The Application Layer.** The top of the stack, where protocols serve users directly: **DNS** (the Internet's distributed phone book, and how a name becomes an IP), **HTTP/HTTPS** (the web's protocol, versions 1.1 → 2 → 3), **FTP, SMTP/POP3/IMAP** (email's send-and-retrieve trio), **SSH/Telnet** (remote access), and **SNMP, NTP, RTP** (management, time, real-time media). Say "continue" and I'll build it.
