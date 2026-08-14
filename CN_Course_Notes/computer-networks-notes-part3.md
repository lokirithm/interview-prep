# Computer Networks — Complete Course Notes

## Continuation (Part 3) — The Data Link Layer

> **This is Part 3 of the multi-part build.** Part 1 gave the conceptual spine (layering, OSI/TCP-IP). Part 2 gave the physical layer — how bits become signals, travel media, get switched/multiplexed, and get checked for corruption (CRC, checksum, Hamming). Part 3 sits directly on top: the **data link layer** takes the physical layer's *unreliable bit-pipe* and turns it into a *reliable, framed, flow-controlled link between two directly-connected nodes*.
>
> Two ideas from earlier parts are load-bearing here and are assumed: (1) the data link PDU is the **frame**, and its scope is **one hop** (Part 1 — MAC addresses are link-local and change at every router); (2) the delay math, especially the ratio `a = Tp/Tt` and why long links need *pipelining* not stop-and-wait (Part 2, N7). This part *completes* the error-control story Part 2 began: Part 2 built the codes (CRC etc.) that *detect* errors; Part 3 builds the *protocols* (ARQ) that *recover* from them.

---

## Contents (Part 3)

- [17. The Data Link Layer — overview](#17-the-data-link-layer--overview)
- [18. Framing](#18-framing)
- [19. Flow Control](#19-flow-control)
- [20. Error Control & the ARQ Protocols](#20-error-control--the-arq-protocols)
- [21. MAC Protocols](#21-mac-protocols)
- [22. Ethernet](#22-ethernet)
- [23. Wireless LAN (Wi-Fi / IEEE 802.11)](#23-wireless-lan-wi-fi--ieee-80211)
- [24. Bluetooth](#24-bluetooth)
- [Part 3 Numericals — Solved Set](#part-3-numericals--solved-set)
- [Part 3 Cheat Sheet](#part-3-cheat-sheet)
- [Part 3 Further Reading](#part-3-further-reading)

---

# 17. The Data Link Layer — overview

## 17.1 The problem, from first principles

The physical layer hands you a service that is honest but brutal: *"I will move bits, but I make no promises."* Bits arrive corrupted, or in a continuous stream with no markers saying where one chunk ends and the next begins, and a fast sender can overwhelm a slow receiver. The data link layer's job is to **transform that raw, error-prone bit stream into a reliable, orderly, node-to-node delivery service** for the network layer above it. Concretely, it must answer four questions the physical layer ignores:

1. **Where does a frame start and end?** The bit stream is undifferentiated; we need *framing* (§18).
2. **How do I stop a fast sender from drowning a slow receiver?** *Flow control* (§19).
3. **What do I do when a frame arrives corrupted or not at all?** *Error control* — detect (using Part 2's codes) and recover via retransmission (§20).
4. **On a shared medium, who gets to transmit when?** *Medium Access Control* (§21).

> **Scope is one hop, and that is the whole point.** Layer 2 reliability is *hop-by-hop* (between two physically adjacent nodes), not end-to-end. A frame is checked and possibly retransmitted on *each link* it crosses. This is distinct from, and complementary to, the *end-to-end* reliability TCP provides at Layer 4 (Part 7). Why have both? Because catching errors early (per hop) avoids wasting downstream bandwidth carrying already-corrupt data across many hops before the destination finally notices — but the end-to-end check is still needed for corruption that happens *inside* nodes where no link check applies (the end-to-end principle, Part 1).

## 17.2 The two sublayers (IEEE 802 model)

IEEE split the data link layer into two sublayers, and knowing the split clarifies a lot:

```
   ┌──────────────────────────────────────────┐
   │              Network Layer                 │
   ├──────────────────────────────────────────┤
   │  LLC  — Logical Link Control (IEEE 802.2)  │  ← interface to network layer;
   │         flow/error control, multiplexing   │     hides which MAC is below
   ├──────────────────────────────────────────┤
   │  MAC  — Media Access Control               │  ← framing, MAC addressing,
   │         (802.3 Ethernet, 802.11 Wi-Fi…)    │     "who transmits when"
   ├──────────────────────────────────────────┤
   │              Physical Layer                │
   └──────────────────────────────────────────┘
```

- **LLC (Logical Link Control):** the *upper* sublayer, common across technologies. It provides a uniform interface to the network layer and (optionally) flow/error control, *hiding* whether the medium below is Ethernet, Wi-Fi, etc. This is why IP doesn't care what link it runs over.
- **MAC (Media Access Control):** the *lower* sublayer, technology-specific. It does framing, attaches MAC addresses, and runs the **arbitration protocol** that decides who may transmit on a shared medium (CSMA/CD, CSMA/CA, etc.). The bulk of this part lives here.

## 17.3 Services offered upward

The data link layer can offer the network layer one of three service classes — a useful framing of the design space:

| Service | Acknowledged? | Reliable? | Where used |
|---|---|---|---|
| Unacknowledged connectionless | No | No | Ethernet, most LANs (low error rate → push reliability to TCP) |
| Acknowledged connectionless | Yes (per frame) | Best-effort | Wi-Fi (802.11 — high error rate makes per-frame ACK worthwhile) |
| Acknowledged connection-oriented | Yes | Yes (numbered frames, guaranteed) | HDLC, reliable WAN links |

> **A deep design observation:** wired Ethernet deliberately offers *no* link-layer reliability — its error rate is so low that adding ACKs/retransmissions per frame isn't worth the overhead; TCP cleans up the rare loss end-to-end. Wireless (Wi-Fi) *does* add link-layer ACKs because its error rate is high enough that letting TCP handle every wireless glitch end-to-end would be painfully slow (a lost wireless frame would cost a full end-to-end RTT to recover instead of a quick local retransmit). The presence or absence of Layer-2 reliability is an *engineering response to the medium's error rate* — a recurring theme.

---

### Interview Questions — Data Link Layer overview

#### Easy

**Q. What are the main functions of the data link layer?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* Framing (delimiting frames in the bit stream), physical (MAC) addressing, flow control (matching sender to receiver speed), error control (detection + retransmission), and medium access control (arbitrating a shared medium). Its scope is node-to-node (one hop).

**Q. Name the two sublayers of the data link layer and what each does.**
*Difficulty: Easy · ~1 min*

- *Answer:* **LLC** (Logical Link Control, 802.2) — uniform interface to the network layer, optional flow/error control, hides the medium. **MAC** (Media Access Control) — framing, MAC addressing, and the medium-arbitration protocol (technology-specific, e.g., CSMA/CD for Ethernet).

#### Medium

**Q. Why does wired Ethernet provide no link-layer acknowledgements while Wi-Fi does?**
*Difficulty: Medium · ~3 min*

- *Technical:* It's a cost/benefit response to the medium's error rate. Wired Ethernet's bit-error rate is extremely low, so per-frame ACK/retransmission overhead isn't justified — the rare corrupted frame is simply dropped (CRC fails) and recovered end-to-end by TCP. Wi-Fi's error rate is orders of magnitude higher (interference, fading, hidden terminals), so without local ACKs every wireless loss would force a full end-to-end TCP recovery costing a whole RTT; instead 802.11 adds an immediate link-layer ACK so a lost frame is retransmitted *locally* and quickly. The principle: add Layer-2 reliability when the medium is error-prone enough that local recovery beats end-to-end recovery.

#### Hard

**Q. Distinguish hop-by-hop reliability (Layer 2) from end-to-end reliability (Layer 4). Why might a system need both?**
*Difficulty: Hard · ~4 min*

- *Technical:* Layer-2 reliability operates on a *single link* between adjacent nodes — it detects/retransmits frame errors caused by *that medium*. Layer-4 (TCP) reliability operates between the *original source and final destination*, across all intervening links and routers. You need both because they cover different failure scopes: (1) Layer 2 catches per-link corruption *early*, so you don't waste bandwidth forwarding already-corrupt data across many downstream hops before the receiver notices; (2) Layer 4 is *still required* because some corruption/loss happens where no link check applies — inside routers (faulty memory/buses), during reassembly, or because a router's queue overflows and *drops* a perfectly-valid frame (a loss no link CRC can catch). Per the end-to-end principle (Part 1), the *definitive* correctness guarantee must live at the endpoints; Layer-2 reliability is a performance optimization on top, not a substitute.

---

# 18. Framing

## 18.1 The problem: a frame is a needle in a bit-haystack

The physical layer delivers a continuous stream of bits with no inherent structure. The receiver must figure out **where each frame begins and ends** — otherwise it can't compute the CRC over the right bits, find the addresses, or hand a clean unit to the network layer. Get the boundary wrong by even one bit and the entire frame is garbage. So framing is about reliably marking boundaries in a way that *survives the data itself containing boundary-like patterns* (the central difficulty — what if your data accidentally contains the "end of frame" marker?).

## 18.2 The four methods

**1. Character/Byte count.** Put a field at the start of each frame stating its length in bytes.
- *Fatal flaw:* if that count field is corrupted, the receiver loses the boundary and *every subsequent frame is misframed* — a single bit error desynchronizes the whole stream with no easy resync. Rarely used alone for this reason.

```
| 5 | a b c d | 8 | p q r s t u v | 3 | x y |   ← counts (in shaded byte) delimit frames
   ↑ if this "5" is corrupted to "7", everything after is misframed
```

**2. Byte stuffing (character stuffing).** Mark frame boundaries with a special **FLAG byte**. Problem: the data might *contain* the flag byte. Solution: whenever the flag (or the escape byte) appears in the data, precede it with an **escape (ESC) byte**; the receiver strips the escapes. Used by **PPP** (flag `0x7E`, escape `0x7D`).
- *Mechanism:* sender inserts ESC before any data byte equal to FLAG or ESC; receiver removes the ESC and treats the next byte as literal data.
- *Drawback:* tied to 8-bit byte boundaries; overhead grows if data is full of flag/escape bytes.

**3. Bit stuffing.** The elegant, byte-independent method used by **HDLC**. The frame is delimited by the flag bit-pattern **`01111110`** (six 1s between two 0s). To ensure this pattern *never* appears inside the data, the sender, whenever it transmits **five consecutive 1s** in the data, automatically **stuffs a 0** after them. The receiver, on seeing five 1s followed by a 0, *removes* the 0 (de-stuffing); five 1s followed by another 1 (a 0 after → it's a flag) signals a real boundary.

> **Worked example.** Data to send: `0 1 1 1 1 1 1 0`. The sender scans, counting consecutive 1s; after the **fifth** consecutive 1, it stuffs a `0`:
>
> ```
> Original data : 0 1 1 1 1 1 1 0
> After 5th '1'  →          ^ stuff a 0 here
> Transmitted   : 0 1 1 1 1 1 0 1 0
>                          └ stuffed
> ```
> The receiver, on seeing `11111` followed by a `0`, deletes that `0`, recovering `01111110` — which is *not* misread as a flag because the stuffing guaranteed the genuine flag pattern can never occur in the payload.

- *Strength:* works on arbitrary bit patterns, not tied to byte boundaries; bounded overhead (at most ~1 bit per 5 data bits in the worst case). This is *the* classic exam framing method.

**4. Physical-layer coding violations.** Use signal patterns that *cannot* occur in normal data encoding as delimiters. For example, with 4B/5B (Part 2), certain 5-bit codes are reserved (not used for data) and serve as control/boundary markers; in Manchester encoding, the absence of a mid-bit transition (an illegal symbol) can mark a boundary. Efficient (no overhead bits in the data) but depends on the encoding having spare symbols.

## 18.3 Comparison

| Method | Boundary marker | Handles marker-in-data by | Resync after error | Used by |
|---|---|---|---|---|
| Byte count | Length field | (nothing — vulnerable) | **Poor** | rare |
| Byte stuffing | FLAG byte | ESC byte before flag/esc | Good | PPP |
| Bit stuffing | `01111110` | stuff 0 after five 1s | Good | HDLC |
| Coding violation | Illegal signal | (markers can't appear in data) | Good | 4B/5B, Manchester-based |

---

### Interview Questions — Framing

#### Easy

**Q. Why is the byte-count framing method rarely used alone?**
*Difficulty: Easy · ~1 min*

- *Answer:* Because if the count field itself is corrupted, the receiver computes the wrong frame boundary and loses synchronization for that frame *and all subsequent frames* — there's no built-in way to resync. A single bit error cascades into total misframing.

#### Medium

**Q. Perform bit stuffing on the data `011011111111111110`.**
*Difficulty: Medium · ~3 min*

- *Worked:* Scan, inserting a `0` after every run of five consecutive `1`s.
  ```
  Data : 0 1 1 0 1 1 1 1 1 | 1 1 1 1 1 | 1 0
              (here: ...11111)→stuff 0   ...11111→stuff 0
  Step: 011011111 [0] 111110 → continue
  ```
  Carefully: `01101` `11111`→stuff `0`, then next bits `11111`→stuff `0`, then `1 0`.
  Result: `0 1 1 0 1 1 1 1 1 0 1 1 1 1 1 0 1 0` = **`011011111011111010`**. (Two stuffed zeros, one after each group of five 1s.)

#### Hard

**Q. HDLC uses bit stuffing with flag `01111110`. Explain precisely how the receiver distinguishes a stuffed bit, a real flag, and an error/abort, and why this scheme guarantees transparency.**
*Difficulty: Hard · ~4 min*

- *Technical:* The receiver scans for runs of 1s after a 0:
  - **Five 1s followed by a 0** → that 0 was *stuffed*; remove it (de-stuffing), the data continues. This is what guarantees **transparency**: because the sender *always* breaks any run of five 1s with a stuffed 0, the six-1s flag pattern `01111110` can *never* arise inside payload data — so the flag is unambiguous.
  - **Five 1s followed by `10`** (i.e., `0111111 0`) → six 1s bounded by 0s = a genuine **flag** = frame boundary.
  - **Seven or more consecutive 1s** (`0111111 1...`) → an **abort** sequence / idle; the frame is discarded. (HDLC defines 7–14 ones as abort, 15+ as idle.)
- *Why transparency holds:* the stuffing rule makes the flag pattern *structurally impossible* in stuffed data, so the delimiter is reserved with certainty regardless of payload contents — the receiver never confuses data for a boundary. The cost is at most one extra bit per five data 1-bits.

---

# 19. Flow Control

## 19.1 The problem: speed mismatch

Flow control answers: *how does a sender avoid transmitting faster than the receiver can accept and process?* A fast sender talking to a slow receiver (small buffer, busy CPU) will **overflow the receiver's buffer**, and the overflowed frames are simply lost. Flow control is the receiver *throttling* the sender to its own pace.

> **Crucial distinction (a classic trap, fully resolved in Part 7):** flow control protects the *receiver* from being overwhelmed. **Congestion control** (Part 7) protects the *network* from being overwhelmed. They are different problems with different feedback signals — don't conflate them. Flow control is a Layer-2 *and* Layer-4 concern; congestion control is primarily Layer 4.

## 19.2 The two foundational schemes

**Stop-and-Wait.** The sender transmits one frame, then **stops and waits** for an acknowledgement (ACK) before sending the next. Dead simple, self-throttling (the receiver controls pace by when it ACKs).
- *Fatal inefficiency on long/fast links:* the sender is idle during the entire round trip. As computed in Part 2 (N7), utilization = `Tt / (Tt + 2·Tp) = 1/(1+2a)` where `a = Tp/Tt`. On a long fat link (large `a`), this is catastrophic — recall the ~4.76% utilization example.

**Sliding Window.** The fix: allow the sender to have **multiple unacknowledged frames "in flight"** at once — a *window* of frames. The window "slides" forward as ACKs arrive. By keeping the pipe full (window ≥ bandwidth-delay product), the sender never has to stop waiting.
- The window size is the *maximum number of unacknowledged frames* permitted. Choosing it correctly (= `1 + 2a` for 100% utilization) is the heart of the ARQ numericals (§20, Part 3 numericals).

```
Stop-and-Wait (idle most of the time):
  send F0 ──────► 
        ◄────── ACK0      (sender idle for ~2·Tp each cycle)
  send F1 ──────►

Sliding Window (pipe stays full):
  send F0 F1 F2 F3 ──────►   window = 4
            ◄────── ACK0     window slides → can send F4
  send F4 ──────►
```

The detailed *reliable* sliding-window protocols (with retransmission on loss) are Go-Back-N and Selective Repeat — covered next, because flow control and error control are unified in those protocols.

---

### Interview Questions — Flow Control

#### Easy

**Q. What problem does flow control solve, and how does it differ from congestion control?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* Flow control prevents a fast **sender** from overflowing a slow **receiver's** buffer (an endpoint problem). Congestion control prevents senders from overwhelming the **network's** capacity (routers/links). Different targets, different feedback signals — flow control responds to the receiver's advertised buffer space; congestion control responds to signs of network overload (loss, delay).

#### Medium

**Q. Why does sliding window dramatically outperform stop-and-wait on a satellite link?**
*Difficulty: Medium · ~3 min*

- *Technical:* A satellite link has huge propagation delay (large `Tp`, hence large `a = Tp/Tt`). Stop-and-wait utilization is `1/(1+2a)`, which collapses toward zero as `a` grows — the sender sends one frame then sits idle for the entire (long) round trip. Sliding window lets the sender keep up to *W* frames in flight, so utilization becomes `min(1, W/(1+2a))`; by choosing `W ≥ 1+2a` the sender continuously fills the pipe and reaches ~100% utilization. On a high-`a` link the difference is the gap between a few percent and full link usage.

#### Hard

**Q. Derive the window size needed for 100% link utilization on a link with transmission time Tt and propagation time Tp.**
*Difficulty: Hard · ~4 min*

- *Derivation:* For the sender to *never* go idle, by the time it finishes sending the whole window and would otherwise wait, the ACK for the *first* frame must have just arrived so it can keep sending. The first frame's ACK returns after `Tt + 2·Tp` (transmit it: Tt; propagate to receiver: Tp; ACK propagates back: Tp — taking ACK transmission as negligible). In that time the sender can transmit `(Tt + 2·Tp)/Tt = 1 + 2(Tp/Tt) = 1 + 2a` frames. So the **minimum window for full utilization is `W = 1 + 2a`** (round up to an integer). If `W ≥ 1 + 2a`, utilization = 1; otherwise utilization = `W/(1+2a)`. This is the link-layer analogue of "window ≥ bandwidth-delay product" (Part 2).

---

# 20. Error Control & the ARQ Protocols

## 20.1 ARQ = error detection + retransmission

**Automatic Repeat reQuest (ARQ)** combines the *detection* codes from Part 2 (typically CRC) with a *retransmission* strategy. The receiver detects a bad/missing frame and the sender resends it, coordinated by **acknowledgements (ACK)**, **negative acknowledgements (NAK)**, **sequence numbers**, and **timers** (to detect lost frames/ACKs). There are three canonical protocols, in increasing sophistication: **Stop-and-Wait ARQ**, **Go-Back-N**, and **Selective Repeat**.

The four mechanisms every ARQ protocol uses:
- **Sequence numbers** — so sender and receiver agree on *which* frame is which (and detect duplicates/reordering).
- **Acknowledgements** — receiver tells sender what it got.
- **Timeouts (timers)** — sender assumes loss if no ACK arrives in time, and retransmits.
- **Windows** — bound how many frames may be outstanding (sender window) and accepted out of order (receiver window).

## 20.2 Stop-and-Wait ARQ

The simplest reliable protocol: send one frame, wait for its ACK, then send the next. Needs only a **1-bit sequence number** (frames alternate 0, 1, 0, 1…) to handle the duplicate problem.

> **Why even 1 bit is needed (the subtle part students miss):** suppose the sender sends frame 0, the receiver gets it and sends ACK0, but the *ACK is lost*. The sender times out and *resends frame 0*. Without a sequence number, the receiver can't tell this is a duplicate and would deliver the data twice. With the alternating bit, the receiver sees the repeated seq# 0, knows it's a duplicate, discards it, and re-sends the ACK. So the 1-bit number defends against *duplicate delivery caused by lost ACKs*.

- **Sender window = 1, receiver window = 1.**
- **Efficiency = `1/(1+2a)`** (derived in §19). Poor on long/fast links.

```
Sender                Receiver
  ──F0──►              receive, deliver
  ◄─ACK1─              (ACK1 = "ready for frame 1")
  ──F1──►              receive, deliver
  ◄─ACK0─
   (ACKs/seq alternate 0↔1)
```

## 20.3 Go-Back-N (GBN)

Pipelines transmission with a **sender window of N**, but keeps the **receiver window at 1** — the receiver accepts frames *strictly in order* and **discards any out-of-order frame**. ACKs are **cumulative**: ACK *k* means "I have everything up to and including *k−1*; send *k* next."

**On loss of frame *i*:** the receiver discards *i+1, i+2, …* (they're out of order) and keeps re-ACKing the last in-order frame. The sender times out and **"goes back N"** — retransmits frame *i* and **every frame after it**, even those that actually arrived fine.

```
Sender window N=4. Frame 2 is lost:
  send F0 F1 F2 F3 ──►   F2 lost ✗
  recv F0✓ F1✓ (F2 missing) F3✗(discarded, out of order)
  ◄ ACK1, ACK1 (duplicate ACKs — receiver stuck waiting for F2)
  [timeout on F2] → sender goes back: retransmit F2 F3 F4 F5 ...
```

- **Sender window ≤ `2^m − 1`** (with m sequence-number bits). *Why not 2^m?* — see the sequence-number puzzle below.
- **Efficiency = `min(1, N/(1+2a))`.**
- *Trade-off:* simple receiver (no buffering of out-of-order frames, no NAK logic), but **wastes bandwidth** by resending correctly-received frames after a loss. Good when the error rate is low (few go-backs) and receiver simplicity matters.

> **Sequence-number constraint for GBN.** With *m* bits you have `2^m` sequence numbers. The sender window must be **≤ `2^m − 1`**, not `2^m`. *Intuition:* if the window were the full `2^m` and *all* ACKs were lost, the sender would retransmit the whole window using the *same* sequence numbers the receiver is now expecting for *new* frames — the receiver can't tell retransmissions from new frames. Leaving one sequence number unused breaks the ambiguity.

## 20.4 Selective Repeat (SR)

The bandwidth-efficient endgame. The **receiver window is also N** (not 1): the receiver **buffers out-of-order frames** and ACKs each frame *individually* (or NAKs the missing one). On loss of frame *i*, the sender retransmits **only frame *i***, not the whole window. When *i* finally arrives, the receiver delivers it plus the buffered successors in order.

```
Sender & receiver windows = 4. Frame 2 lost:
  send F0 F1 F2 F3 ──►   F2 lost ✗
  recv F0✓ F1✓ F3✓(buffered!) — ACK0, ACK1, ACK3
  [timeout/NAK on F2] → sender retransmits ONLY F2
  recv F2✓ → deliver F2, F3 (from buffer) in order
```

- **Sender window + receiver window ≤ `2^m`**, and since they're equal, **each window ≤ `2^(m−1)`** = `2^m / 2`.
- **Efficiency = `min(1, N/(1+2a))`** (same formula as GBN — the *window* fills the pipe; the difference is *retransmission behavior on loss*, not raw efficiency in the loss-free case).
- *Trade-off:* most bandwidth-efficient (resends only what's lost), but **complex receiver** (must buffer and reorder) and **needs more sequence-number space** (window capped at half the number space, vs GBN's full-minus-one).

> **The SR sequence-number puzzle (a perennial GATE/interview favorite).** Why must SR's window be ≤ `2^(m−1)`, *half* the number space? Consider m=2 → sequence numbers {0,1,2,3}, and suppose we *wrongly* used window = 3. Sender sends 0,1,2; receiver accepts all, ACKs all, and slides its window to expect {3,0,1}. But suppose *all three ACKs are lost*. The sender times out and retransmits 0,1,2. The receiver is now expecting {3,0,1} — and the retransmitted **0 and 1 fall inside its new window**, so it *accepts the old retransmissions as brand-new frames* → silent data corruption. Capping the window at `2^(m−1) = 2` ensures the old and new windows can never overlap, eliminating the ambiguity. *This is the single most-tested ARQ subtlety.*

## 20.5 The decisive comparison

| Property | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Sender window | 1 | N | N |
| Receiver window | 1 | **1** | N |
| Out-of-order frames | n/a | **Discarded** | **Buffered** |
| ACK type | per-frame | **Cumulative** | individual (+ optional NAK) |
| On loss of frame *i* | resend *i* | resend *i* **and all after** | resend **only *i*** |
| Seq-number constraint | 1 bit | window ≤ `2^m − 1` | window ≤ `2^(m−1)` |
| Receiver complexity | trivial | simple | **complex** (buffer/reorder) |
| Bandwidth efficiency on loss | low | medium | **high** |
| Best when | very short links | low error rate | high error rate / costly bandwidth |
| Efficiency (loss-free) | `1/(1+2a)` | `min(1, N/(1+2a))` | `min(1, N/(1+2a))` |

> **TCP in one sentence (preview of Part 7):** TCP is essentially a *Selective-Repeat-flavored* protocol with cumulative ACKs (like GBN) plus selective acknowledgements (SACK, like SR) — a pragmatic hybrid. The pure GBN/SR distinction here is the conceptual foundation TCP builds on.

---

### Interview Questions — ARQ Protocols

#### Easy

**Q. Why does even Stop-and-Wait need a 1-bit sequence number?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* To handle duplicate frames caused by a lost ACK. If the sender's frame arrives but its ACK is lost, the sender times out and resends the *same* frame; the alternating sequence bit lets the receiver recognize the duplicate, discard it (avoiding double delivery), and re-send the ACK. Without it, lost ACKs would cause duplicate data delivery.

#### Medium

**Q. In Go-Back-N with window size N, why is the maximum window 2^m − 1 rather than 2^m for m sequence bits?**
*Difficulty: Medium · ~3 min*

- *Technical:* If the window equaled the full `2^m` and every ACK for a full window were lost, the sender would retransmit the entire window using the *same* sequence numbers that the receiver is now expecting for the *next* (new) frames — the receiver couldn't distinguish retransmitted old frames from new ones, accepting duplicates as new data. Reserving one sequence number (window = `2^m − 1`) guarantees the retransmitted set and the next-expected set never fully coincide, removing the ambiguity. Example: m=3 → 8 numbers → max window 7.

#### Hard

**Q. With 3-bit sequence numbers, give the maximum window size for Go-Back-N and for Selective Repeat, and justify the difference with a concrete failure scenario for SR.**
*Difficulty: Hard · ~5 min*

- *Worked:* m=3 → `2^3 = 8` sequence numbers (0–7). **GBN max window = `2^m − 1` = 7.** **SR max window = `2^(m−1)` = 4.**
- *Why SR needs half:* SR's receiver accepts frames *out of order within its window*, so the sender's old window and the receiver's new (advanced) window must never overlap. Suppose SR window = 5 (too big). Sender sends 0,1,2,3,4; receiver accepts all, ACKs all, advances its window to expect {5,6,7,0}. If *all* ACKs are lost, the sender times out and retransmits 0,1,2,3,4. The retransmitted **0 falls inside the receiver's new window {5,6,7,0}**, so the receiver accepts the *old* frame 0 as a *new* frame 0 → corruption. With window = 4: sender sends 0–3, receiver advances to {4,5,6,7}; retransmitted 0–3 fall *outside* {4,5,6,7}, are recognized as duplicates, and discarded. The window must be ≤ half the sequence space (`2^m/2 = 4`) so old and new windows are disjoint. GBN tolerates a larger window because its receiver window is 1 (it never accepts anything out of order), so only one ambiguous wraparound point exists, requiring just one reserved number.

---

# 21. MAC Protocols

## 21.1 The problem: one medium, many talkers

When multiple stations share a single broadcast medium (one cable, one radio channel), simultaneous transmissions **collide** and garble each other. The **Medium Access Control** sublayer's job is to arbitrate *who transmits when*, fairly and efficiently. The design space splits into three philosophies:

```
            MAC protocols
          /      |        \
   Random      Controlled    Channelization
   access       access       (partition the channel)
   (ALOHA,     (polling,      (FDMA, TDMA,
   CSMA/CD,     token         CDMA — see Part 2
   CSMA/CA)     passing)       multiplexing)
```

- **Random access:** stations contend freely; collisions are possible and handled when they occur. Simple, great at low load, degrades at high load. (ALOHA, CSMA family.)
- **Controlled access:** stations coordinate (take turns) so collisions can't happen. Fair and predictable, but has coordination overhead and wastes capacity at low load. (Polling, token passing — Token Ring.)
- **Channelization:** statically divide the channel (FDMA/TDMA/CDMA — covered as multiplexing in Part 2). Efficient for steady streams, wasteful for bursty traffic.

We focus on the random-access family, which dominates Ethernet and Wi-Fi.

## 21.2 ALOHA — the ancestor

Developed at the University of Hawaii (Norman Abramson, ~1970) to connect island terminals by radio — the first random-access scheme, and the conceptual root of Ethernet.

**Pure ALOHA:** a station transmits *whenever* it has data. If a collision occurs (no ACK back), it waits a *random* time and retransmits. Beautifully simple, but collision-prone.
- **Vulnerable period = 2 frame times.** A frame sent at time `t` collides with any frame that started in `[t − Tt, t + Tt]` — a window of `2·Tt`. Hence low efficiency.
- **Maximum throughput = `1/(2e) ≈ 18.4%`** of channel capacity.

**Slotted ALOHA:** divide time into slots equal to one frame time; stations may transmit *only at slot boundaries*. This halves the vulnerable period (a frame can only collide with another in the *same* slot, not partially overlapping ones).
- **Vulnerable period = 1 frame time.**
- **Maximum throughput = `1/e ≈ 36.8%`** — double pure ALOHA, just by aligning to slots. A lovely result: a tiny coordination (slot timing) doubles efficiency.

```
Pure ALOHA — frame at t collides with anything in [t−Tt, t+Tt]:
   ── overlap window = 2·Tt ──
   ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
        ████  (our frame, Tt wide)

Slotted ALOHA — frames align to slots, only same-slot collisions:
   |  slot  |  slot  |  slot  |
   |  ████  |        |  ████  |   collide only within a slot
```

## 21.3 CSMA — Carrier Sense Multiple Access

ALOHA wastes capacity because stations transmit blindly. **Carrier Sense** adds a basic courtesy: *listen before you talk* — sense the medium, and only transmit if it's idle. This dramatically cuts collisions, but doesn't eliminate them (two stations can sense idle simultaneously and both transmit — and **propagation delay** means a station may sense "idle" because another's signal hasn't arrived yet).

Variants by what you do when the medium is busy:
- **1-persistent:** sense; if busy, keep sensing continuously and transmit *immediately* when it goes idle. Greedy → high collision risk (multiple waiting stations all pounce at once). Used by Ethernet.
- **Non-persistent:** if busy, wait a *random* time, then re-sense. Fewer collisions but wastes idle time.
- **p-persistent (slotted):** if idle, transmit with probability `p`, defer to next slot with probability `1−p`. Tunable compromise.

## 21.4 CSMA/CD — with Collision Detection (classic Ethernet)

On a *wired* shared medium, a station can **detect a collision while transmitting** (by sensing that the signal on the wire doesn't match what it sent). On detecting a collision, it immediately **aborts**, sends a brief **jam signal** (to ensure all stations notice the collision), and backs off using **binary exponential backoff** before retrying.

**Binary exponential backoff:** after the *n*-th collision, the station waits a random number of slot-times chosen uniformly from `[0, 2^n − 1]`. The range *doubles* each collision (spreading out retries to reduce repeat collisions), capped at `n = 10` (range up to `[0, 1023]`); after **16 attempts** the frame is discarded and failure reported up.

> **The minimum-frame-size law (the crown-jewel CSMA/CD result).** For collision detection to *work*, a station must still be transmitting when the *worst-case* collision signal propagates back to it — otherwise it would finish, think it succeeded, and never learn of the collision. This requires the frame transmission time ≥ `2 × (maximum one-way propagation delay)` = the **slot time**. For 10 Mbps Ethernet, slot time = 51.2 µs = **512 bit times = 64 bytes**. Hence Ethernet's **minimum frame size of 64 bytes** (frames shorter than this are padded). This single constraint ties together *data rate*, *maximum cable length*, and *minimum frame size*:
>
> ```
>   Tt(min) ≥ 2·Tp(max)   ⇒   (min_frame_bits / data_rate) ≥ 2·(max_length / prop_speed)
> ```
> *Implication:* if you increase the data rate (10→100→1000 Mbps), to keep the same 64-byte minimum frame you must *shrink the maximum cable length* (or pad frames / use carrier extension, as Gigabit Ethernet did). This is *why* faster shared Ethernet had shorter reach — a beautiful first-principles consequence.

```
CSMA/CD flowchart:
  ┌─ Sense medium
  │      │ idle?
  │   yes│        no→ (1-persistent: wait until idle)
  │      ▼
  │   Transmit + keep sensing
  │      │
  │   collision detected? ──yes──► abort, send JAM, backoff (2^n), retry (≤16)
  │      │no
  │      ▼
  └─  Transmission complete ✓
```

## 21.5 CSMA/CA — with Collision *Avoidance* (Wi-Fi)

On *wireless*, collision *detection* is impractical for two reasons: (1) a radio is essentially half-duplex — a station can't transmit and simultaneously listen for collisions on the same channel (its own signal swamps everything); (2) the **hidden terminal problem** (below) means a station may not even *hear* the colliding transmitter. So Wi-Fi (IEEE 802.11) *avoids* collisions rather than detecting them, using **CSMA/CA**:

- Sense the medium; if idle for a period (DIFS), proceed; if busy, defer.
- Use a **random backoff** counter *before* transmitting (even when idle becomes available), to stagger waiting stations.
- Require an explicit **ACK** for every data frame (since you can't detect collisions, silence = assumed loss → retransmit).
- Optionally use **RTS/CTS** handshaking to reserve the channel (below).

**The hidden terminal problem.** Stations A and C can both reach access point B, but A and C are *out of range of each other*. A senses idle (can't hear C), C senses idle (can't hear A), both transmit to B → **collision at B that neither A nor C can detect**. Carrier sensing fails because the sensing is done at the *sender*, but the collision happens at the *receiver*.

```
   A ←→ B ←→ C        A and C are "hidden" from each other.
   (A can't hear C, C can't hear A; both can hear B)
   → A and C both transmit to B → collision at B, undetected by A/C
```

**RTS/CTS solution.** Before sending data, A sends a short **Request To Send (RTS)** to B; B replies with **Clear To Send (CTS)**, which C *can* hear (C is in B's range). The CTS tells C "the channel is reserved for a duration — hold off," so C defers. This solves the hidden terminal at the cost of RTS/CTS overhead (worthwhile mainly for large frames).

**The exposed terminal problem** (the dual): a station defers unnecessarily because it hears a transmission that wouldn't actually interfere with its intended receiver — wasting capacity. CSMA/CA's conservatism causes this; it's harder to solve cleanly.

## 21.6 Comparison

| Protocol | Medium | Collision handling | Max efficiency | Key mechanism | Used by |
|---|---|---|---|---|---|
| Pure ALOHA | radio | retransmit random | ~18.4% | transmit anytime | historical |
| Slotted ALOHA | radio | retransmit random | ~36.8% | slot alignment | historical / RFID |
| CSMA/CD | wired | detect + jam + backoff | high (low load) | listen-while-send | classic Ethernet |
| CSMA/CA | wireless | **avoid** + ACK + RTS/CTS | medium | backoff + ACK | Wi-Fi (802.11) |
| Token passing | ring/bus | none (turns) | high, deterministic | token holds right to send | Token Ring (legacy) |

---

### Interview Questions — MAC Protocols

#### Easy

**Q. Why is slotted ALOHA twice as efficient as pure ALOHA?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* Pure ALOHA lets frames start at any time, so a frame collides with any other that overlaps it within a window of **two frame times** (it can be clipped at the start or the end). Slotting forces all frames to start at slot boundaries, so a frame can only collide with another in the *same slot* — a vulnerable window of **one frame time**. Halving the vulnerable period doubles max throughput, from ~18.4% (1/2e) to ~36.8% (1/e).

#### Medium

**Q. Why does wireless use CSMA/CA instead of CSMA/CD?**
*Difficulty: Medium · ~3 min*

- *Technical:* CSMA/CD requires detecting collisions *while transmitting*, which wireless can't reliably do: (1) a radio can't listen for faint remote collisions while its own transmission saturates its receiver (effectively half-duplex), and (2) the **hidden terminal problem** means two senders may be unable to hear each other, so neither detects their collision at the receiver. Since detection is infeasible, 802.11 *avoids* collisions: sense + random backoff before transmitting, explicit per-frame ACKs (silence implies loss), and optional RTS/CTS to reserve the channel and mitigate hidden terminals.

#### Hard

**Q. A 10 Mbps Ethernet has a maximum cable length such that one-way propagation delay is 25.6 µs. Show why the minimum frame size is 64 bytes, and explain what must change if the speed becomes 100 Mbps.**
*Difficulty: Hard · ~5 min*

- *Worked:* For collision detection, transmission time of the smallest frame must be ≥ round-trip propagation = `2 × 25.6 µs = 51.2 µs` (the slot time). At 10 Mbps, bits sent in 51.2 µs = `10×10⁶ × 51.2×10⁻⁶ = 512 bits = 64 bytes`. So the **minimum frame is 64 bytes** — any shorter and a station could finish transmitting before a far-end collision propagated back, missing the collision and falsely assuming success.
- *At 100 Mbps:* to keep the *same 64-byte minimum frame*, the slot time would be `512 bits / 100×10⁶ = 5.12 µs`, allowing only one-tenth the round-trip propagation → the **maximum cable length must shrink by 10×** (≈200 m down to ≈20 m for the same logic). Alternatively, keep the cable length and increase the minimum slot via padding/carrier extension (Gigabit Ethernet uses carrier extension to 512 bytes). So increasing speed on shared CSMA/CD forces a trade between *shorter cables* or *larger minimum frames* — which is one reason switched full-duplex Ethernet (no collisions, so CSMA/CD and this constraint vanish) replaced shared Ethernet.

---

# 22. Ethernet

## 22.1 From shared cable to switched fabric

Ethernet (Metcalfe & Boggs, 1973; IEEE 802.3, 1983 — Part 1) began as a *shared* coaxial bus running CSMA/CD, then moved to twisted-pair *star* topology through hubs (still logically a shared bus, Part 1), and finally to **switched, full-duplex** Ethernet where each device has a dedicated link to a switch. The arc matters: **modern Ethernet has no collisions** because full-duplex point-to-point links to a switch make CSMA/CD unnecessary — the protocol that *defined* Ethernet is now vestigial on switched networks.

## 22.2 The Ethernet frame format (memorize this)

```
 ┌──────────┬─────┬───────────┬───────────┬──────────┬───────────────┬─────┐
 │ Preamble │ SFD │ Dest MAC  │ Src MAC   │ Type/Len │   Payload     │ FCS │
 │  7 bytes │  1  │  6 bytes  │  6 bytes  │ 2 bytes  │  46–1500 B    │ 4 B │
 └──────────┴─────┴───────────┴───────────┴──────────┴───────────────┴─────┘
```

- **Preamble (7 bytes):** alternating `10101010` — lets the receiver's clock synchronize (Part 2's clocking problem).
- **SFD — Start Frame Delimiter (1 byte):** `10101011` — the final two `1`s signal "frame starts now."
- **Destination MAC (6 bytes / 48 bits):** who receives it. A destination of all 1s (`FF:FF:FF:FF:FF:FF`) = **broadcast**; the I/G bit distinguishes unicast/multicast.
- **Source MAC (6 bytes):** sender's hardware address.
- **Type/Length (2 bytes):** if ≥ `0x0600` (1536), it's an **EtherType** identifying the upper protocol (`0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6); if ≤ 1500, it's a length (802.3 style).
- **Payload (46–1500 bytes):** the network-layer packet. **Minimum 46 bytes** so the *total* frame reaches the **64-byte minimum** (6+6+2+46+4 = 64) required by CSMA/CD (§21.4); shorter payloads are **padded**. Maximum 1500 = the **MTU**.
- **FCS — Frame Check Sequence (4 bytes):** the **CRC-32** (Part 2) over the frame for error *detection*. A failing CRC → frame silently discarded.

> **Frame size facts worth memorizing:** minimum frame = **64 bytes**, maximum = **1518 bytes** (64 to 1518 *excluding* preamble/SFD), MTU (payload max) = **1500 bytes**. With an 802.1Q VLAN tag (4 bytes) the max becomes 1522. "Jumbo frames" (up to ~9000 bytes payload) exist in data centres to reduce per-packet overhead but are non-standard.

## 22.3 Switches: learning, forwarding, flooding

A **switch** (Layer 2) forwards frames based on **MAC addresses**, using a **MAC address table** (CAM table) it builds *automatically* — **transparent bridging** (no configuration needed). The algorithm:

1. **Learning:** when a frame arrives on a port, record `source MAC → that port` in the table (now the switch knows where that MAC lives).
2. **Forwarding:** look up the *destination* MAC. If known, forward *only* out the corresponding port (**filtering** — don't flood the rest). If unknown, **flood** out all ports except the one it arrived on.
3. **Aging:** table entries expire after a timeout (default ~300 s) so stale mappings don't persist.

This is why switches outperform hubs: a hub repeats every frame to every port (one big collision domain), while a switch sends each frame only where it needs to go, giving **each port its own collision domain** and enabling full-duplex.

> **Collision domain vs broadcast domain (a top exam/interview distinction):**
> - A **hub** → one collision domain, one broadcast domain (everything shared).
> - A **switch** → *each port* is its own **collision domain** (so collisions are eliminated), but the whole switch is *one* **broadcast domain** (broadcasts/floods reach all ports). VLANs subdivide a switch into multiple broadcast domains.
> - A **router** → separates *both* collision *and* broadcast domains (broadcasts don't cross routers — that's a defining property, and the reason broadcast traffic doesn't flood the entire Internet).

## 22.4 Spanning Tree Protocol (STP) — why loops are deadly

Redundant links between switches improve reliability but create **loops**, and a Layer-2 loop is catastrophic: broadcast frames circulate *forever* (Ethernet frames have **no TTL** to kill them — unlike IP packets), multiplying into a **broadcast storm** that saturates the network in seconds. **STP (IEEE 802.1D**, designed by Radia Perlman, 1985 — she famously summarized it in an *algorhyme* poem) prevents this by building a loop-free logical tree: switches elect a **root bridge**, compute shortest paths to it, and **block** redundant ports (putting them on standby), leaving exactly one active path between any two points. If an active link fails, a blocked port is unblocked to restore connectivity. Modern networks use **RSTP (802.1w)** for faster convergence.

---

### Interview Questions — Ethernet

#### Easy

**Q. What is the minimum and maximum Ethernet frame size, and why is there a minimum?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* Minimum **64 bytes**, maximum **1518 bytes** (1500-byte payload). The 64-byte minimum exists for CSMA/CD collision detection: a frame must take long enough to transmit that a collision from the far end of the maximum-length cable propagates back *before* the sender finishes, so it can detect the collision. Payloads under 46 bytes are padded to reach 64.

**Q. How does a switch differ from a hub?**
*Difficulty: Easy · ~1 min*

- *Answer:* A hub is a dumb Layer-1 repeater — it sends every incoming signal to all ports, creating one shared collision domain (logically a bus). A switch is a Layer-2 device that learns MAC addresses and forwards each frame only to the destination's port, giving each port its own collision domain, enabling full-duplex and eliminating collisions.

#### Medium

**Q. Explain how a switch builds its MAC address table and what it does with a frame for an unknown destination.**
*Difficulty: Medium · ~3 min*

- *Technical:* The switch learns by **source-address learning**: for each incoming frame, it records the *source* MAC and the *port* it arrived on, building a MAC-to-port table (transparent bridging — automatic, no config). To forward, it looks up the *destination* MAC: if found, it sends the frame out only that one port (filtering); if **not** found (unknown unicast), it **floods** the frame out every port except the ingress port, ensuring delivery while it learns. Entries age out (~5 min) to handle moved/removed devices. Broadcast and multicast frames are always flooded.

#### Hard

**Q. Why are Layer-2 loops far more dangerous than Layer-3 loops, and how does STP address this?**
*Difficulty: Hard · ~5 min*

- *Technical:* Layer-3 (IP) packets carry a **TTL** field that decrements at each router and drops the packet at zero, so even a routing loop self-limits — packets die after a bounded number of hops. **Ethernet frames have no TTL/hop-count field whatsoever.** A broadcast (or unknown-unicast) frame entering a switching loop is flooded, returns to the originating switch, is flooded again, and circulates **endlessly**, with copies multiplying at each branch — a **broadcast storm** that exponentially saturates links and switch CPUs within seconds, effectively melting the network. Because the frame format itself can't stop it, the loop must be prevented *topologically*. **STP (802.1D)** does this: switches exchange BPDUs to elect a single **root bridge**, each switch finds its lowest-cost path to the root, and all *other* redundant ports are placed in a **blocking** state — yielding a loop-free spanning tree with exactly one active path between any two nodes. Redundant links remain physically present but logically disabled, ready to activate (with reconvergence) if an active link fails. So STP trades instant use of all links for loop-freedom, which is mandatory given Ethernet's lack of a TTL.

---

# 23. Wireless LAN (Wi-Fi / IEEE 802.11)

## 23.1 Why wireless is fundamentally different

Wireless isn't "Ethernet without wires" — the medium changes the problem qualitatively (this is why CSMA/CA exists, §21.5):
- **High, variable error rates** (interference, multipath fading, distance) → needs link-layer ACKs and retransmission.
- **No reliable collision detection** → CSMA/CA instead of CSMA/CD.
- **Hidden/exposed terminals** → RTS/CTS, and inherent unfairness.
- **Shared, open, unlicensed spectrum** (2.4/5/6 GHz) → contention with microwaves, Bluetooth, neighbors; and **security** is paramount (anyone in range can listen — Part 9).
- **Mobility** → stations roam between access points (handoff/association).

## 23.2 Architecture

- **Station (STA):** any Wi-Fi device. **Access Point (AP):** bridges the wireless cells to the wired LAN.
- **BSS (Basic Service Set):** one AP and its associated stations (**infrastructure mode**). An **IBSS** is ad-hoc (no AP, peer-to-peer).
- **ESS (Extended Service Set):** multiple BSSs (APs) sharing one **SSID** (network name), connected by a wired **distribution system**, allowing roaming.
- **Association:** a station scans (passively listening for **beacons**, or actively **probing**), authenticates, and **associates** with an AP before exchanging data.

## 23.3 The MAC: DCF and the access procedure

The core access method is the **Distributed Coordination Function (DCF)**, built on CSMA/CA:
1. Sense the channel. If idle for a **DIFS** (DCF Interframe Space), proceed; if busy, defer.
2. Pick a **random backoff** from a contention window; count down only while the channel is idle; transmit when it hits zero. (Freezing the counter when busy and resuming preserves fairness.)
3. The receiver, after a short **SIFS** (shorter than DIFS, giving ACKs priority), returns an **ACK**. No ACK → assume loss → retransmit with a doubled contention window (exponential backoff, like Ethernet but for *avoidance*).
4. Optionally, **RTS/CTS** before data for hidden-terminal mitigation (§21.5), using a **NAV (Network Allocation Vector)** — a virtual carrier sense where stations defer for the duration announced in RTS/CTS even without hearing the actual data.

(There's also an optional **PCF** — Point Coordination Function — where the AP polls stations for contention-free access, rarely used.)

## 23.4 The generations (know the names and headline changes)

| Standard | Marketing name | Band | Headline max rate | Key technique |
|---|---|---|---|---|
| 802.11b | — | 2.4 GHz | 11 Mbps | DSSS |
| 802.11a | — | 5 GHz | 54 Mbps | OFDM |
| 802.11g | — | 2.4 GHz | 54 Mbps | OFDM |
| 802.11n | **Wi-Fi 4** | 2.4/5 GHz | ~600 Mbps | **MIMO**, channel bonding |
| 802.11ac | **Wi-Fi 5** | 5 GHz | ~3.5+ Gbps | MU-MIMO, 256-QAM, wider channels |
| 802.11ax | **Wi-Fi 6/6E** | 2.4/5/6 GHz | ~9.6 Gbps | **OFDMA**, 1024-QAM, efficiency in dense areas |
| 802.11be | **Wi-Fi 7** | 2.4/5/6 GHz | ~46 Gbps | 4096-QAM, 320 MHz channels, MLO |

Key physical-layer evolutions tie back to Part 2: **OFDM** (many orthogonal subcarriers) for multipath resilience; **MIMO** (multiple antennas — spatial streams) for throughput; **OFDMA** (Wi-Fi 6) to serve many devices efficiently in dense environments; and ever-denser **QAM** (up to 4096-QAM in Wi-Fi 7) to pack more bits per symbol — at the cost of needing higher SNR (Shannon, Part 2).

## 23.5 The 802.11 frame (high level)

802.11 frames are more complex than Ethernet, with **up to four address fields** (because a frame may traverse the wireless link *and* the distribution system: source, destination, transmitting AP, receiving AP can all differ), plus frame-control, duration (for NAV), and sequence-control fields. There are three frame **types**: **management** (beacons, association, authentication), **control** (RTS, CTS, ACK), and **data**.

---

### Interview Questions — Wi-Fi

#### Easy

**Q. What is the difference between a BSS and an ESS?**
*Difficulty: Easy · ~1 min*

- *Answer:* A **BSS** is a single access point and its associated stations (one cell). An **ESS** is multiple BSSs (multiple APs) sharing the same SSID and connected by a distribution system, presenting one logical network and allowing stations to roam between APs.

#### Medium

**Q. What roles do SIFS and DIFS play in 802.11, and why is SIFS shorter?**
*Difficulty: Medium · ~3 min*

- *Technical:* They are interframe spacing intervals that create a priority scheme. **DIFS** (longer) is the idle time a station must observe before *contending* to transmit new data. **SIFS** (shorter) is the gap before high-priority responses like **ACK**, **CTS**, and the data following an RTS. Because SIFS < DIFS, a station sending an ACK seizes the channel *before* any other station (which must wait the longer DIFS) can begin contending — guaranteeing that ACKs/CTS aren't interrupted by new transmissions, which keeps an ongoing exchange atomic and collision-free for its control frames.

#### Hard

**Q. Explain the hidden terminal problem and how RTS/CTS with the NAV solves it. What new inefficiency does this introduce?**
*Difficulty: Hard · ~5 min*

- *Technical:* In the hidden terminal problem, two stations A and C are both in range of AP B but *not* of each other. Each senses the channel idle (neither hears the other) and transmits to B simultaneously → their frames **collide at B**, and because A and C can't hear each other, ordinary carrier sense fails to prevent it. **RTS/CTS:** A first sends a short **Request To Send**; B replies with a **Clear To Send** that *C can hear* (C is in B's range). The RTS and CTS both carry a **duration**, which all overhearing stations record in their **NAV** (Network Allocation Vector) — a virtual carrier-sense timer during which they defer *even without sensing the actual data transmission*. So C, hearing B's CTS, sets its NAV and stays silent for the whole exchange, eliminating the hidden-terminal collision. **New inefficiency:** the RTS/CTS handshake adds fixed overhead (two extra control frames + interframe spaces) per data frame, which is wasteful for *small* frames (the handshake may cost more than the data), so RTS/CTS is typically enabled only above a size threshold. It can also worsen the **exposed terminal** problem, causing stations to defer when they needn't, reducing spatial reuse.

---

# 24. Bluetooth

## 24.1 Purpose and place

Bluetooth (IEEE 802.15.1 origin, now governed by the Bluetooth SIG) is a **PAN (Personal Area Network)** technology (Part 1) — short-range, low-power wireless for connecting personal devices: headsets, keyboards, wearables, IoT sensors. It deliberately trades range and throughput for **low power and low cost**, the opposite end of the spectrum from Wi-Fi. (Named after 10th-century Danish king Harald "Bluetooth" Gormsson, who united Danish tribes — the logo is a bind-rune of his initials ᚼᛒ; the metaphor is "uniting devices.")

## 24.2 Architecture: piconets and scatternets

- **Piconet:** the basic unit — one **master** and up to **seven active slaves** (plus more parked). The master's clock and hopping sequence govern the piconet; slaves synchronize to it. Communication is master↔slave (slaves don't talk directly to each other).
- **Scatternet:** multiple piconets linked by a device that participates in more than one (a bridge node), extending coverage.

## 24.3 The physical layer: frequency hopping

Bluetooth operates in the crowded **2.4 GHz ISM band** (shared with Wi-Fi, microwaves). To resist interference, it uses **Frequency Hopping Spread Spectrum (FHSS)**: it rapidly *hops* among **79 channels** (1 MHz each) ~1600 times per second in a pseudo-random sequence known to master and slaves. If one channel is noisy, only the brief moments on that channel are affected — the hopping *averages out* narrowband interference and provides a measure of security (an eavesdropper must know the hop sequence). This is a different anti-interference philosophy from Wi-Fi's OFDM/DSSS.

## 24.4 Bluetooth Classic vs Bluetooth Low Energy (BLE)

A critical modern split:
- **Bluetooth Classic (BR/EDR):** continuous streaming (audio headsets, file transfer); higher throughput, higher power.
- **Bluetooth Low Energy (BLE, from Bluetooth 4.0):** designed for *tiny, infrequent* data bursts from battery-constrained devices (fitness bands, beacons, IoT sensors) — a device can run for *months or years* on a coin cell because it sleeps almost always and wakes briefly to send a few bytes. BLE uses 40 channels (2 MHz each) and a leaner protocol. BLE, not Classic, powers most of the IoT and wearable ecosystem today (and underpins technologies like Apple's AirTag / Find My and COVID exposure-notification beacons).

## 24.5 Bluetooth vs Wi-Fi vs Zigbee (the PAN/LAN contrast)

| Property | Bluetooth (BLE) | Wi-Fi (802.11) | Zigbee (802.15.4) |
|---|---|---|---|
| Scope | PAN (~10 m) | LAN (~100 m) | PAN/mesh (~10–100 m) |
| Power | Very low | High | Very low |
| Data rate | Low (~1–2 Mbps) | High (Gbps) | Very low (~250 kbps) |
| Topology | Piconet/star | Infrastructure (AP) | **Mesh** |
| Use | Wearables, audio, IoT | Internet access | Home automation, sensor mesh |
| Band | 2.4 GHz (FHSS) | 2.4/5/6 GHz | 2.4 GHz |

---

### Interview Questions — Bluetooth

#### Easy

**Q. What is a piconet, and how many active slaves can it have?**
*Difficulty: Easy · ~1 min*

- *Answer:* A piconet is the basic Bluetooth network: one **master** and up to **seven active slaves** synchronized to the master's clock and frequency-hopping sequence. Multiple piconets can interconnect into a **scatternet** via a shared bridge device.

#### Medium

**Q. Why does Bluetooth use frequency hopping, and what advantage does it confer in the 2.4 GHz band?**
*Difficulty: Medium · ~3 min*

- *Technical:* The 2.4 GHz ISM band is unlicensed and crowded (Wi-Fi, microwave ovens, other Bluetooth). Bluetooth uses **FHSS**, hopping among 79 1-MHz channels ~1600 times/second in a pseudo-random pattern shared by master and slaves. Benefits: (1) **interference resilience** — a persistently noisy channel only corrupts the brief intervals spent on it, and the affected packets are retransmitted on a different (likely clear) channel, so narrowband interference is averaged out; (2) **coexistence** — rapid hopping spreads collisions with other 2.4 GHz users thinly rather than concentrating them; (3) a measure of **security/privacy** — without the hop sequence, an eavesdropper can't easily follow the conversation.

#### Hard

**Q. Contrast Bluetooth Classic and BLE in terms of design goal, and explain how BLE achieves multi-year battery life.**
*Difficulty: Hard · ~4 min*

- *Technical:* **Bluetooth Classic (BR/EDR)** targets *continuous* data streams (audio, file transfer) — it maintains a persistent connection with regular activity, so it draws steady power. **BLE** targets *sparse, tiny* data exchanges from severely power-constrained sensors. BLE achieves years on a coin cell through an **ultra-low duty cycle**: the radio is in deep sleep almost all the time and wakes only briefly (milliseconds) to advertise or exchange a few bytes, then sleeps again. Because radio transmit/receive is the dominant power cost, minimizing *time spent with the radio on* is what matters — BLE's connection model, short packets, fewer/leaner protocol steps, and long sleep intervals all serve to keep average current in the microamp range. The trade-off is throughput and latency: BLE is unsuitable for streaming (low data rate, intermittent), which is why Classic still handles audio while BLE dominates wearables, beacons, and IoT telemetry.

---

# Part 3 Numericals — Solved Set

### N1. Stop-and-Wait efficiency
*Link 1 Mbps, distance 200 km, prop speed 2×10⁸ m/s, frame 1000 bits. Find efficiency.*
- `Tt = 1000/10⁶ = 1 ms`. `Tp = 200,000/2×10⁸ = 1 ms`. `a = Tp/Tt = 1`.
- `η = 1/(1+2a) = 1/3 ≈ 33.3%`.

### N2. Window size for full utilization
*Same link as N1 (a = 1). What window gives 100% utilization, and how many sequence-number bits for Go-Back-N?*
- `W = 1 + 2a = 1 + 2 = 3`. For GBN, need window ≤ `2^m − 1`, so `2^m − 1 ≥ 3 ⇒ m = 2` (2²−1 = 3 ✓). **3 frames, 2 bits.**

### N3. Sliding-window efficiency below the optimum
*Link with a = 4.5 (so 1+2a = 10). Sender window N = 4. Efficiency for GBN/SR (loss-free)?*
- `η = min(1, N/(1+2a)) = 4/10 = 40%`. To reach 100% you'd need N ≥ 10.

### N4. Selective Repeat window vs sequence bits
*A protocol uses 5-bit sequence numbers. Max window for SR? For GBN?*
- 5 bits → `2^5 = 32` numbers. **SR: ≤ 2^(5−1) = 16.** **GBN: ≤ 2^5 − 1 = 31.**

### N5. Throughput from efficiency
*Link 100 Mbps, Stop-and-Wait, a = 19 (so 1+2a = 39). Effective throughput?*
- `η = 1/39 ≈ 2.56%`. Throughput = `0.0256 × 100 Mbps ≈ 2.56 Mbps`. (Dramatic illustration of why high-`a` links need windowing.)

### N6. CSMA/CD minimum frame
*Ethernet at 100 Mbps, max RTT propagation = 5.12 µs. Minimum frame size?*
- Min frame bits = `data rate × slot time = 100×10⁶ × 5.12×10⁻⁶ = 512 bits = 64 bytes`. (Same 64-byte minimum, achieved by limiting cable length so RTT ≤ 5.12 µs.)

### N7. ALOHA throughput
*1000 stations share a slotted-ALOHA channel of 1 Mbps. Theoretical max useful throughput?*
- Slotted ALOHA max = `1/e ≈ 0.368`. Useful throughput ≈ `0.368 × 1 Mbps ≈ 368 kbps` at the optimal load — independent of station count, achieved only at the ideal offered load.

### N8. Effective Ethernet payload efficiency
*A minimum-size Ethernet frame (64 bytes) carries how much payload, and what's the framing efficiency including preamble/SFD?*
- Payload in a 64-byte frame = `64 − 18 (6+6+2+4 header/FCS) = 46 bytes`. Including the 8-byte preamble+SFD and the 12-byte interframe gap, overhead per frame on the wire ≈ 8+64+12 = 84 byte-times for 46 payload bytes → efficiency ≈ `46/84 ≈ 55%` for minimum frames (much better for max-size frames: `1500/1538 ≈ 97.5%`). Small frames are inefficient — a reason jumbo frames exist.

---

# Part 3 Cheat Sheet

## Core formulas
- **Stop-and-Wait efficiency** = `1/(1+2a)`, where `a = Tp/Tt`.
- **GBN/SR efficiency** = `min(1, N/(1+2a))`.
- **Window for 100% utilization** = `1 + 2a` (round up).
- **GBN max window** = `2^m − 1`. **SR max window** = `2^(m−1)`.
- **CSMA/CD min frame:** `Tt(min) ≥ 2·Tp(max)` → 10 Mbps Ethernet → 64 bytes / 512 bit-times.
- **Pure ALOHA max** = `1/(2e) ≈ 18.4%`. **Slotted ALOHA max** = `1/e ≈ 36.8%`.

## Ethernet frame (bytes)
`Preamble 7 | SFD 1 | DstMAC 6 | SrcMAC 6 | Type/Len 2 | Payload 46–1500 | FCS 4` → min frame **64**, max **1518**, MTU **1500**.

## Sublayers & devices
- LLC (802.2) above MAC (802.3/802.11). Switch = L2 (MAC table, learning/flooding); hub = L1 repeater.
- **Hub** = 1 collision + 1 broadcast domain. **Switch** = per-port collision domain, 1 broadcast domain. **Router** = separates both.
- **Ethernet frames have NO TTL** → L2 loops cause broadcast storms → need **STP (802.1D)**.

## Facts students forget
- Stop-and-Wait needs a **1-bit** sequence number (for lost-ACK duplicates).
- GBN receiver window = **1** (discards out-of-order); SR receiver window = **N** (buffers).
- SR window must be **half** the sequence space (the wraparound corruption scenario).
- CSMA/CA uses **ACKs** (no collision detection on wireless); CSMA/CD does not.
- Wireless: **hidden terminal** → RTS/CTS + NAV; SIFS < DIFS gives ACKs priority.
- Bluetooth: 1 master + **7 active slaves** per piconet; FHSS over 79 channels; BLE = ultra-low duty cycle for years on a coin cell.

## Mnemonics
- **GBN = "Go Back, Nuke everything after the loss."** SR = "Surgically Repeat just the lost one."
- ALOHA efficiencies: **pure ≈ 18% (1/2e), slotted ≈ 37% (1/e)** — slotting *doubles* it.

---

# Part 3 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 3 (data link layer: framing, ARQ, HDLC) and Ch. 4 (MAC sublayer: ALOHA, CSMA, Ethernet, 802.11, Bluetooth). The definitive treatment of this part.
- Forouzan, *Data Communications and Networking* — best for the ARQ efficiency numericals and the sequence-number-space derivations (matches GATE).
- Kurose & Ross — Ch. 6 (link layer): excellent intuition on switches, ARQ, and the hidden-terminal problem.

**Primary sources / standards**
- Metcalfe & Boggs, "Ethernet: Distributed Packet Switching for Local Computer Networks," *CACM*, 1976.
- Abramson, N., "The ALOHA System," 1970 — the random-access ancestor.
- Perlman, R., "An Algorithm for Distributed Computation of a Spanning Tree in an Extended LAN," 1985 — the STP paper (and her "Algorhyme" poem).
- **IEEE 802.3** (Ethernet), **IEEE 802.11** (Wi-Fi), **IEEE 802.1D** (STP), **IEEE 802.15.1** (Bluetooth origin). **ISO 13239 / RFC 1662** (HDLC/PPP framing).

**Lectures**
- Stanford CS144 — the link-layer and ARQ lectures, plus the build-your-own reliable-transport labs that make sliding windows concrete. NPTEL *Computer Networks* — strong on the MAC-protocol math. MIT 6.02 — ALOHA/CSMA analysis from first principles.

---

> **End of Part 3.** You now have the complete link-layer story: how the raw bit-pipe becomes framed, flow-controlled, error-recovered, and arbitrated among many talkers — and the three technologies (Ethernet, Wi-Fi, Bluetooth) that embody those mechanisms. The ARQ efficiency formulas and the GBN/SR sequence-number constraints are the highest-yield testable items; the CSMA/CD minimum-frame law is the most elegant first-principles result.
>
> **Next in sequence: Part 4 — The Network Layer & IP Addressing.** We move from the single hop to the *global* internetwork: IPv4 and IPv6 headers, classful vs classless addressing, the full mechanics of **subnetting** and **supernetting/CIDR** with extensive solved problems (the heaviest numerical topic in the whole course), and the foundations of routing that Part 5 then builds into algorithms (Dijkstra, Bellman-Ford) and protocols (RIP, OSPF, BGP). Say "continue" and I'll build it.
