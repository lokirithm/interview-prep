# Computer Networks — Complete Course Notes

## Continuation (Part 2) — Physical Layer & Data Communication

> **This is Part 2 of the multi-part build.** Part 1 established the conceptual spine: the problem networks solve, the history, the taxonomy of networks and topologies, and the layering discipline (OSI and TCP/IP). Part 2 descends to the very bottom of the stack — the **physical layer** — and the data-communication fundamentals that sit just above it. This is where networking stops being abstract boxes and starts being *electrons, photons, and noise*. It is also where the most reliably-tested GATE/exam **numericals** live: delay calculations, channel capacity (Nyquist/Shannon), and the error-control algorithms (CRC, checksum, Hamming) — all worked here step by step.
>
> Everything in Part 1 is assumed. In particular: the PDU at this layer is the **bit**; the physical layer offers a (lossy, error-prone) *bit-pipe* service upward to the data link layer, which is the subject of Part 3.

---

## Contents (Part 2)

- [10. The Physical Layer](#10-the-physical-layer)
- [11. Transmission Media](#11-transmission-media)
- [12. Signal Encoding](#12-signal-encoding)
- [13. Data Communication Concepts](#13-data-communication-concepts)
- [14. Switching Techniques](#14-switching-techniques)
- [15. Multiplexing](#15-multiplexing)
- [16. Error Detection and Correction](#16-error-detection-and-correction)
- [Part 2 Numericals — Solved Set](#part-2-numericals--solved-set)
- [Part 2 Cheat Sheet](#part-2-cheat-sheet)
- [Part 2 Further Reading](#part-2-further-reading)

---

# 10. The Physical Layer

## 10.1 The problem it solves, from first principles

Everything above the physical layer is a comfortable fiction. TCP "sends a byte stream"; IP "sends a packet"; Ethernet "sends a frame." But the wire does not know what a byte, packet, or frame is. **The wire knows only how to carry a physical signal — a varying voltage, a pulse of light, an oscillating radio wave.** Somebody has to convert the abstract `1`s and `0`s of the digital world into something a *physical medium* can carry, push it through a medium that *distorts and corrupts it*, and reconstruct the bits at the far end. That somebody is the physical layer.

> **Definition.** The **physical layer** is responsible for transmitting *raw bits* over a physical medium. It defines the electrical, optical, mechanical, and procedural characteristics required to activate, maintain, and deactivate the physical link: signal encoding, voltage levels, data rates, bit timing, connector shapes and pinouts, and the transmission mode (simplex/half/full duplex).

The physical layer answers questions the upper layers never think about:

- *What is a `1`?* (e.g., +5 V for some duration; a light pulse; a particular phase shift in a carrier.)
- *How long does each bit last?* (bit timing / clocking)
- *How many distinct signal levels do we use, and how fast can we change them?* (this is what bounds the data rate)
- *Which physical pin or wire carries what?* (mechanical specs — why an RJ-45 connector has 8 specific pins)

## 10.2 The three quantities that govern everything: bandwidth, signal levels, noise

Two deep results from information theory bound *every* communication system. They are worth understanding, not just memorising, because they explain *why* a 56k modem maxed out at 56k and why 5G needs huge spectrum.

**Nyquist's theorem (noiseless channel).** In an ideal *noiseless* channel of bandwidth `B` Hz, using `M` distinct signal levels, the maximum data rate is:

```
   C = 2 × B × log₂(M)   bits per second
```

The intuition: a channel of bandwidth `B` can support at most `2B` signal changes per second (the **Nyquist rate** — you cannot meaningfully distinguish faster changes within that bandwidth). Each signal change, if it can take one of `M` levels, carries `log₂(M)` bits. So *to send more bits without more bandwidth, pack more bits per symbol* by using more levels. (Harry Nyquist, Bell Labs, "Certain Topics in Telegraph Transmission Theory," 1928.)

**Shannon's theorem (noisy channel).** Real channels have noise, and noise puts a *hard ceiling* on how many levels you can reliably distinguish — pile on too many levels and noise smears them together. Claude Shannon's capacity formula:

```
   C = B × log₂(1 + S/N)   bits per second
```

where `S/N` is the **signal-to-noise ratio** as a *linear power ratio* (not decibels). The conversion you will be tested on:

```
   SNR(dB) = 10 × log₁₀(S/N)      ⇒    S/N = 10^(SNR_dB / 10)
```

The profound implication: **noise, not just bandwidth, limits capacity.** You cannot cheat Shannon by adding more signal levels — beyond the limit, the extra levels are indistinguishable from noise and you gain nothing. Shannon's result is an *upper bound* no coding scheme can exceed; it is one of the deepest results in all of engineering. (Claude Shannon, "A Mathematical Theory of Communication," *Bell System Technical Journal*, 1948 — arguably the founding document of the information age.)

> **How the two theorems work together (a standard exam move):** compute Shannon's `C` to find the hard ceiling, then use Nyquist to find *how many signal levels* `M` you'd need to reach it. Worked fully in the [numericals section](#part-2-numericals--solved-set).

## 10.3 Components, scope, and what the physical layer is *not*

- **Components:** transmitters/receivers (transceivers), the medium itself (covered in §11), encoders/modulators, clocking circuitry, connectors, repeaters/hubs (which are *purely* physical-layer devices — they regenerate or repeat signals with zero understanding of frames or addresses).
- **No addressing whatsoever.** The physical layer has no concept of "who." It cannot tell host A from host B. Addressing begins at Layer 2 (MAC).
- **No error detection.** It transmits bits as faithfully as physics allows but does not *check* whether they arrived correctly — that is the data link layer's job (§16, and Part 3).

---

### Interview Questions — Physical Layer

#### Easy

**Q. What is the responsibility of the physical layer, and what is its PDU?**
*Difficulty: Easy · ~1 min*

- *Answer:* It transmits raw **bits** as physical signals over a medium, defining voltage levels, data rates, bit timing, connectors, and transmission mode. Its PDU is the **bit**. It does no addressing and no error checking.

**Q. State Nyquist's and Shannon's formulas.**
*Difficulty: Easy · ~1 min*

- *Answer:* Nyquist (noiseless): `C = 2·B·log₂(M)`. Shannon (noisy): `C = B·log₂(1 + S/N)`, where S/N is a linear power ratio.

#### Medium

**Q. Why can't we simply keep increasing the number of signal levels M to get an arbitrarily high data rate?**
*Difficulty: Medium · ~3 min*

- *Technical:* Nyquist alone (`C = 2B·log₂M`) suggests more levels → more bits, with no limit. But real channels have **noise**, and Shannon's theorem caps capacity at `B·log₂(1 + S/N)` regardless of how many levels you use. Adding levels packs them closer together in signal space; once the spacing drops below the noise amplitude, the receiver can no longer reliably distinguish adjacent levels — errors explode and *effective* throughput falls. So noise, not your cleverness with levels, sets the ceiling. This is exactly why a noisy telephone line couldn't be pushed past ~56 kbps no matter the modem.

#### Hard

**Q. A channel has 3 kHz bandwidth and an SNR of 30 dB. Find the Shannon capacity, and the number of signal levels Nyquist would require to achieve it.**
*Difficulty: Hard · ~5 min*

- *Worked:* SNR(linear) = 10^(30/10) = 10³ = 1000. Shannon: `C = 3000 · log₂(1 + 1000) = 3000 · log₂(1001) ≈ 3000 · 9.967 ≈ 29,900 bps ≈ 30 kbps`. Now Nyquist to find M: `C = 2·B·log₂M ⇒ 29,900 = 2·3000·log₂M ⇒ log₂M = 29,900/6000 ≈ 4.98 ⇒ M ≈ 2^4.98 ≈ 31.6 ≈ 32 levels` (round to a usable power of two). So ~32-level signalling would, in principle, hit the Shannon ceiling here. The pairing — *Shannon for the ceiling, Nyquist for the levels* — is the whole trick.

---

# 11. Transmission Media

## 11.1 The fork: guided vs unguided

A transmission medium is the physical path the signal travels. The first, most important split:

- **Guided (wired):** the signal is *confined* to a physical conductor — copper wire or glass fiber. You control the path; lower interference, higher security, but you must physically run the cable.
- **Unguided (wireless):** the signal radiates through *free space* — radio, microwave, infrared. No cable to run, mobility, but shared/open medium → interference, eavesdropping, regulatory licensing of spectrum.

The choice is, as always in networking, a *trade-off*: guided media buy you reliability and security at the cost of deployment; unguided media buy you mobility and reach at the cost of interference and security.

## 11.2 Guided media

**Twisted Pair.** Two insulated copper wires twisted together. *Why twisted?* — this is the elegant part. Two parallel wires act like an antenna and pick up electromagnetic interference (EMI). Twisting them means external interference hits both wires roughly equally and in opposite induced directions, so it **cancels** at the receiver (which reads the *difference* between the two wires — *differential signalling*). More twists per metre = better noise rejection.

- **UTP (Unshielded Twisted Pair):** the workhorse of LANs — Cat5e, Cat6, Cat6a. Cheap, easy to install, what almost every Ethernet cable in your building is.
- **STP (Shielded Twisted Pair):** adds a metallic shield for hostile-EMI environments; pricier, bulkier.
- *Trade-offs:* cheapest guided medium, easy to work with, but limited bandwidth and distance (~100 m for Ethernet) and susceptible to EMI relative to fiber.

**Coaxial Cable.** A central copper conductor surrounded by insulation, a braided metallic shield, and an outer jacket. The shield gives **far better noise immunity and bandwidth than twisted pair**. Historically the backbone of bus-topology Ethernet (10BASE2/10BASE5) and still the basis of cable TV/broadband (DOCSIS). Trade-off: more expensive and less flexible than twisted pair, largely displaced in LANs by UTP + fiber but alive in last-mile cable internet.

**Optical Fiber.** A thin glass/plastic core that carries *light* by **total internal reflection** — the core has a higher refractive index than the surrounding cladding, so light bouncing along stays trapped inside. This is a different physical regime entirely, and its advantages are dramatic:

- *Enormous bandwidth* (terabits/second), because optical frequencies are vastly higher than electrical.
- *Immune to EMI* — it's light, not electricity; no antenna effect, no crosstalk.
- *Very low attenuation* — signals travel tens of kilometres without repeaters; submarine cables span oceans.
- *Secure* — extremely hard to tap without detection.

Two flavours:
- **Single-mode fiber (SMF):** very thin core (~9 µm), one light path, used for long-haul (kilometres to thousands of km), driven by lasers. Higher cost, highest performance.
- **Multi-mode fiber (MMF):** wider core (~50–62.5 µm), many light paths ("modes"), used for shorter runs (within buildings/data centres), driven by cheaper LEDs/VCSELs. Suffers **modal dispersion** (different paths arrive at slightly different times, smearing the pulse) which limits distance.

*Trade-offs:* unmatched bandwidth, distance, and immunity, but higher cost, fragility (glass), and harder to splice/terminate (you can't just crimp a connector with pliers).

```
   Twisted pair  →  cheap, short, EMI-prone        (your desk to the wall)
   Coaxial       →  better shielding & BW          (cable broadband)
   Fiber (MMF)   →  huge BW, building/datacenter    (rack to rack)
   Fiber (SMF)   →  huge BW, long-haul/submarine    (city to city, ocean to ocean)
```

## 11.3 Unguided (wireless) media

The whole **electromagnetic spectrum** is the resource; different *frequency bands* behave differently and are regulated by bodies like the ITU and national regulators (FCC, TRAI, etc.).

- **Radio waves (≈3 kHz – 1 GHz):** omnidirectional, penetrate buildings, long range; lower frequencies bend around obstacles and travel far (AM radio), higher ones carry more data but less range. Used by broadcast radio, some IoT, and the lower end of Wi-Fi/cellular.
- **Microwave (≈1 – 300 GHz):** **directional** (line-of-sight), high bandwidth. *Terrestrial microwave* uses dish antennas on towers (point-to-point links across cities); *satellite microwave* bounces signals off satellites. Line-of-sight requirement means towers must "see" each other; blocked by hills and curvature of the earth (hence towers, and satellites).
- **Infrared (≈300 GHz – 400 THz):** short range, cannot penetrate walls (which is a *security feature* — confines the signal to a room), used historically by TV remotes and IrDA.

A crucial wireless concept: **satellite latency.** A *geostationary (GEO)* satellite orbits at ~35,786 km. The one-way trip up-and-down is ~71,500 km; at light speed (~3×10⁸ m/s) that's ~240 ms one-way, ~480+ ms round trip — *enormous*. This is why traditional satellite internet feels laggy and why **LEO (Low Earth Orbit)** constellations like Starlink (~550 km altitude) exist: far lower latency (~25–50 ms RTT) at the cost of needing *thousands* of satellites for continuous coverage (any one LEO satellite is overhead only briefly). (Covered further in the satellite-networks module, Part 11.)

## 11.4 Comparison table

| Medium | Bandwidth | Distance | EMI immunity | Cost | Security | Typical use |
|---|---|---|---|---|---|---|
| UTP | Low–medium | ~100 m | Low | Lowest | Low | LAN cabling |
| STP | Medium | ~100 m | Medium | Low–med | Low–med | Noisy-environment LANs |
| Coax | Medium–high | Hundreds of m | Medium–high | Medium | Medium | Cable broadband, legacy LAN |
| Fiber (MMF) | Very high | ~ up to ~2 km | **Total** | High | **High** | Data centre, building backbone |
| Fiber (SMF) | **Highest** | tens–thousands km | **Total** | Highest | **High** | Long-haul, submarine |
| Radio | Low–medium | Long | Low | Low | **Lowest** | Broadcast, IoT |
| Microwave | High | Line-of-sight | Low | Medium | Low | Point-to-point, satellite |
| Infrared | Medium | Very short (LoS) | Medium | Low | Medium (room-confined) | Remotes, short links |

---

### Interview Questions — Transmission Media

#### Easy

**Q. Why are the wires in twisted pair twisted?**
*Difficulty: Easy · ~1 min*

- *Answer:* To cancel electromagnetic interference. External noise induces nearly equal but opposing effects on the two twisted conductors, so when the receiver reads the *difference* between them (differential signalling), the common-mode noise cancels out. More twists per unit length → better cancellation.

**Q. Give two advantages of optical fiber over copper.**
*Difficulty: Easy · ~1 min*

- *Answer:* (1) Far higher bandwidth and (2) complete immunity to electromagnetic interference (it carries light, not electricity). Also lower attenuation over distance and better security.

#### Medium

**Q. Differentiate single-mode and multi-mode fiber and state where each is used.**
*Difficulty: Medium · ~3 min*

- *Technical:* **Single-mode** has a very narrow core (~9 µm) allowing essentially one light path, driven by lasers; minimal dispersion → used for long-haul (kilometres to thousands). **Multi-mode** has a wider core (~50–62.5 µm) supporting many simultaneous light paths/modes, driven by cheaper LEDs/VCSELs; suffers **modal dispersion** (paths of differing length spread the pulse in time) which limits distance → used for short runs inside buildings and data centres. Trade-off: SMF = higher reach/performance, higher cost; MMF = cheaper optics, shorter reach.

#### Hard

**Q. Why does geostationary-satellite internet have such poor latency, and how do LEO constellations address it — at what cost?**
*Difficulty: Hard · ~4 min*

- *Technical:* A GEO satellite sits at ~35,786 km so the signal must travel up and back — roughly 71,500 km round-trip per hop — giving ~240 ms one-way and >480 ms RTT just from propagation (`d/c`), before any processing. That cripples interactive and TCP-heavy traffic (every round trip is half a second). **LEO** satellites orbit at ~550 km, slashing the propagation distance ~65×, yielding ~25–50 ms RTT — comparable to terrestrial links. The cost: a LEO satellite is overhead for only minutes, so *continuous global coverage requires thousands of satellites* plus complex handover between them as they move, and inter-satellite laser links to route in space. It's a direct latency-vs-infrastructure trade: GEO needs ~3 satellites for global coverage but is high-latency; LEO is low-latency but needs a constellation.

---

# 12. Signal Encoding

## 12.1 The problem: bits are abstract, signals are physical

You have a stream of bits to send. You have a wire that carries voltage (or a fiber that carries light, or air that carries radio). **How do you map `1`s and `0`s onto the physical signal?** That mapping is *encoding*, and the naive answer ("1 = high voltage, 0 = low voltage") has subtle, serious problems that motivate every scheme below.

The two big problems the encoding must solve:

1. **Synchronization / clocking.** The receiver samples the line at intervals to read each bit. But if the sender transmits a long run of identical bits — say, fifty `0`s as a flat low voltage — the receiver's clock can *drift* and it loses count of how many bits passed. The signal must carry *enough transitions* for the receiver to stay synchronized, ideally recovering the clock from the data itself (**self-clocking**).
2. **DC balance / baseline wander.** A signal with a persistent average (DC) component causes problems for transformers and AC-coupled circuits, and makes it hard to detect the threshold. Good encodings keep the average near zero.

We separate two distinct ideas, often confused:

- **Line coding** — mapping bits to *baseband* digital signal levels (no carrier). This is what's used on a LAN wire. (NRZ, Manchester, etc.)
- **Modulation** — mapping bits onto a *carrier wave* by varying its amplitude, frequency, or phase. Used for radio, DSL, modems. (ASK/FSK/PSK/QAM.)

## 12.2 Line coding schemes (baseband)

**NRZ (Non-Return-to-Zero).** The simplest: high voltage = 1, low (or negative) = 0; the level *does not return to zero* between bits.
- *NRZ-L (Level):* level directly encodes the bit value.
- *NRZ-I (Inverted):* a **transition** at the start of a bit means `1`; **no transition** means `0` (it encodes by *change*, not by *level*).
- *Fatal flaw:* a long run of the same bit = a long flat line = **no transitions = clock drift**. NRZ-L drifts on long runs of *either* bit; NRZ-I drifts only on long runs of `0`s (since `1`s force transitions). Simple and bandwidth-efficient, but the synchronization problem makes it unsuitable for raw long-distance use.

```
Bits:    0    1    1    0    1    0    0
NRZ-L:  ___|‾‾‾‾‾‾‾|___|‾‾‾‾|___________      (level = value)
NRZ-I:  ___|‾‾‾|___|‾‾‾‾‾‾‾|‾‾‾|___          (transition at bit start = 1)
```

**Manchester encoding.** Solves clocking elegantly by putting a **transition in the *middle* of every bit**:
- `1` = transition from low→high at mid-bit (or the reverse, by convention)
- `0` = transition from high→low at mid-bit
- *Brilliant property:* **every** bit has a mid-bit transition, so the clock is recoverable from the data itself (**self-clocking**) and the signal is **DC-balanced**. This is why classic 10 Mbps Ethernet (10BASE-T) used Manchester encoding.
- *Cost:* it needs **twice the bandwidth** of NRZ — there are up to two transitions per bit, so the effective signalling (baud) rate is double the bit rate. You trade bandwidth for reliable synchronization.

```
Bits:        1        0        1        1
Manchester: _|‾‾  ‾‾|_  _|‾‾  _|‾‾                (mid-bit transition every bit)
            (low→high=1, high→low=0; transition always present mid-bit)
```

**Differential Manchester.** Like Manchester (mid-bit transition always present, for clocking), but the *bit value* is encoded by the presence/absence of a transition at the *start* of the bit: `0` = transition at start, `1` = no transition at start. Encoding by *change* rather than *level* makes it robust to polarity inversion (swapped wires). Used by Token Ring (IEEE 802.5).

**Block coding (4B/5B, 8B/10B).** Manchester's 100% bandwidth overhead is painful at high speeds. Block codes are a smarter compromise: map every **4 data bits to a 5-bit code** (4B/5B) chosen so that no codeword has too many consecutive `0`s — guaranteeing enough transitions for clocking — then send the 5-bit codes using simple NRZI. Overhead is only 25% (5/4) instead of 100%. 100 Mbps Fast Ethernet (100BASE-TX) uses 4B/5B; Gigabit Ethernet uses 8B/10B. This is the modern answer: get NRZI's efficiency *and* guaranteed transitions, by choosing the codewords carefully.

**Bipolar AMI (Alternate Mark Inversion).** `0` = zero voltage; `1` = alternating positive/negative pulses. The alternation keeps the signal DC-balanced and lets the receiver detect certain errors (two same-polarity pulses in a row = error). Used in older T-carrier telephony.

## 12.3 Modulation (passband — bits onto a carrier)

When you can't send baseband (e.g., over radio or a phone line tuned for voice frequencies), you *modulate* a sinusoidal carrier:

- **ASK (Amplitude Shift Keying):** vary the carrier's *amplitude* (e.g., `1` = full amplitude, `0` = zero). Simple but noise-sensitive (noise *is* amplitude variation).
- **FSK (Frequency Shift Keying):** vary the *frequency* (`1` = freq f₁, `0` = freq f₂). More robust to amplitude noise; used by early modems.
- **PSK (Phase Shift Keying):** vary the *phase*. BPSK = 2 phases (1 bit/symbol); QPSK = 4 phases (2 bits/symbol). Robust and efficient.
- **QAM (Quadrature Amplitude Modulation):** vary *both amplitude and phase* simultaneously, packing many bits per symbol. 16-QAM = 4 bits/symbol, 256-QAM = 8 bits/symbol, 1024-QAM (Wi-Fi 6) = 10 bits/symbol. QAM is *the* workhorse of modern high-speed links (Wi-Fi, LTE/5G, cable, DSL) precisely because it maximizes bits per symbol — but the denser the constellation, the more it needs a high SNR (back to Shannon: more points packed in means smaller spacing means more noise sensitivity).

> **The unifying thread:** every encoding decision is a negotiation among *bandwidth efficiency*, *clock recovery*, *DC balance*, and *noise robustness*. NRZ is efficient but can't self-clock. Manchester self-clocks but doubles bandwidth. Block coding splits the difference. QAM maximizes bits/symbol but demands clean channels. There is no free lunch — only the right trade for the medium.

## 12.4 Baud rate vs bit rate — the perennial confusion

- **Bit rate** = bits transmitted per second (bps).
- **Baud rate (symbol rate)** = *signal changes (symbols)* per second.

The relationship: `bit rate = baud rate × log₂(M)`, where `M` is the number of distinguishable symbols. With 2 levels (1 bit/symbol), bit rate = baud rate. With QAM-16 (4 bits/symbol), bit rate = 4 × baud rate. Conflating these is a top-three exam error — see the [numericals](#part-2-numericals--solved-set).

---

### Interview Questions — Signal Encoding

#### Easy

**Q. What problem does Manchester encoding solve, and at what cost?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* It solves **clock synchronization** by guaranteeing a transition in the middle of every bit, making it self-clocking and DC-balanced (no drift on long runs of identical bits). The cost is **double the bandwidth** of NRZ, since it can have two transitions per bit.

**Q. Differentiate bit rate and baud rate.**
*Difficulty: Easy · ~1 min*

- *Answer:* Bit rate = bits per second; baud rate = symbols (signal changes) per second. They relate by `bit rate = baud × log₂(M)`. They're equal only when each symbol carries one bit (2 levels).

#### Medium

**Q. Why did Ethernet move from Manchester (10 Mbps) to 4B/5B (100 Mbps) instead of just using NRZ?**
*Difficulty: Medium · ~3 min*

- *Technical:* Plain NRZ can't self-clock — long runs of identical bits cause receiver clock drift. Manchester fixes that but wastes 100% bandwidth (signalling rate = 2× bit rate), which becomes unacceptable at 100 Mbps (you'd need 200 Mbaud). **4B/5B** maps each 4 data bits to a carefully chosen 5-bit codeword that never has too many consecutive zeros, *guaranteeing* enough transitions for clock recovery, then sends those via efficient NRZI. The overhead is only 25% (125 Mbaud for 100 Mbps) instead of 100%. So 4B/5B gives you Manchester's synchronization guarantee at a quarter of its bandwidth penalty — the right trade at higher speeds.

#### Hard

**Q. A modem uses 16-QAM at 2400 baud. What is its bit rate? If it switches to 256-QAM at the same baud, what changes and what's the catch?**
*Difficulty: Hard · ~3 min*

- *Worked:* 16-QAM → log₂(16) = 4 bits/symbol → bit rate = 2400 × 4 = **9600 bps**. 256-QAM → log₂(256) = 8 bits/symbol → bit rate = 2400 × 8 = **19,200 bps**, *doubling* throughput at the same baud (and same bandwidth). The catch: 256-QAM packs 256 points into the same amplitude/phase space, so adjacent constellation points are far closer together → much higher sensitivity to noise → it needs a substantially higher SNR to keep the error rate acceptable (Shannon again). On a noisy line, 256-QAM may have a *worse* effective throughput than 16-QAM due to retransmissions. This is exactly why modern modems *adapt* their modulation to the measured channel SNR (adaptive modulation).

---

# 13. Data Communication Concepts

## 13.1 Transmission modes: who can talk, and when

- **Simplex:** one-way only. Sender → receiver, never reverse. Example: traditional broadcast TV/radio, keyboard → computer. Rare in networking because most communication needs a reply.
- **Half-duplex:** both directions, but **only one at a time** — they take turns. Example: walkie-talkie ("over"), classic shared-medium Ethernet over a hub (collisions force taking turns). The medium is shared bidirectionally but not simultaneously.
- **Full-duplex:** both directions **simultaneously**. Example: telephone, modern switched Ethernet (separate transmit/receive pairs). Doubles effective throughput vs half-duplex and eliminates collisions on the link.

> **Why this matters for Ethernet (a connecting thread to Part 3):** original Ethernet on a shared coax/hub was *half-duplex* — hence CSMA/CD and collisions. Modern *switched* Ethernet gives each device a dedicated full-duplex link to the switch, so **collisions cannot occur** and CSMA/CD is effectively obsolete on switched links. The transition from half- to full-duplex is *why* modern Ethernet is collision-free.

## 13.2 Serial vs parallel transmission

- **Parallel:** multiple bits sent simultaneously over multiple wires (e.g., old printer ports, internal buses). Fast over short distances but suffers **skew** (bits arriving at slightly different times due to slightly different wire lengths/characteristics) and crosstalk over distance, and needs many wires (cost).
- **Serial:** bits sent one after another over a single channel. Slower per-clock but vastly more practical over distance — no skew between parallel lines, fewer conductors. **Counter-intuitively, serial has *won* even at the high end** (USB, SATA, PCIe, Ethernet): at multi-gigahertz speeds, parallel skew becomes unmanageable, so we run *very fast serial* lanes instead. A lovely example of how a "slower" approach wins when you account for *all* the physics.

## 13.3 Synchronous vs asynchronous transmission

- **Asynchronous:** each *character/byte* is framed independently with **start and stop bits**; sender and receiver clocks are independent and re-sync on each start bit. Simple, cheap, good for low/irregular data (old serial terminals, UART). Overhead per byte is high (start+stop bits per character).
- **Synchronous:** a continuous bit stream with the clock embedded/shared; data sent in large blocks with no per-byte framing overhead. Efficient for high-volume data. Requires the clock-recovery machinery discussed in §12 (which is *why* self-clocking encodings matter).

## 13.4 Throughput, delay, and the four delay components (the GATE staple)

This is the highest-yield quantitative topic in the whole course. The total time for a packet to travel one hop ("nodal delay") is the **sum of four components**:

```
   d_nodal = d_proc + d_queue + d_trans + d_prop
```

1. **Processing delay (`d_proc`)** — time for a router to examine the header, check for bit errors, and decide the outgoing link. Usually microseconds; often ignored in problems.
2. **Queuing delay (`d_queue`)** — time the packet waits in the router's output buffer behind other packets. **Highly variable** — zero on an idle link, large under congestion. This is the component that *congestion control* fights.
3. **Transmission delay (`d_trans`) = L / R** — time to *push* all L bits of the packet onto the link at rate R bps. A property of *packet size and link rate*. (How long it takes to clock the bits out the door.)
4. **Propagation delay (`d_prop`) = d / s** — time for one bit to *travel* the distance d at propagation speed s (~2×10⁸ m/s in copper/fiber). A property of *distance and medium*, **independent of packet size or link rate**.

> **The single most important distinction here:** transmission delay depends on *how big the packet is and how fast the link is*; propagation delay depends on *how far it has to go*. A huge packet on a fast short link is transmission-dominated; a tiny packet on a slow link... wait — let me restate cleanly: **`d_trans` is "how long to load the truck"; `d_prop` is "how long the truck drives."** A 1-bit packet still takes the full propagation time to cross an ocean; a 1 GB file on a 1-metre cable is almost entirely transmission delay. Mixing these up is *the* classic mistake. See [numericals](#part-2-numericals--solved-set).

And recall from Part 1: **Bandwidth-Delay Product = R × d_prop (×2 for RTT)** = bits "in flight" filling the link — the link's "volume."

---

### Interview Questions — Data Communication Concepts

#### Easy

**Q. Distinguish simplex, half-duplex, and full-duplex with one example each.**
*Difficulty: Easy · ~1 min*

- *Answer:* Simplex = one-way only (broadcast radio). Half-duplex = both ways but one at a time (walkie-talkie). Full-duplex = both ways simultaneously (telephone, switched Ethernet).

**Q. Write the formulas for transmission delay and propagation delay.**
*Difficulty: Easy · ~1 min*

- *Answer:* Transmission delay = `L / R` (packet bits ÷ link rate). Propagation delay = `d / s` (distance ÷ propagation speed). Transmission depends on packet size and link rate; propagation depends on distance only.

#### Medium

**Q. Why has serial transmission replaced parallel even in high-speed interfaces like PCIe and SATA?**
*Difficulty: Medium · ~3 min*

- *Technical:* Parallel sends multiple bits over multiple wires simultaneously, but at multi-gigahertz speeds the tiny differences in wire length/impedance cause **clock skew** — bits arrive misaligned — plus crosstalk between adjacent lines. Beyond a point, keeping many parallel lines synchronized becomes harder and *limits* the achievable clock rate. A single serial lane has no inter-lane skew, so it can be clocked far faster; modern designs use several independent very-fast serial lanes (PCIe "x16" = 16 serial lanes) rather than one wide parallel bus. So serial wins by trading lane width for far higher per-lane clock speed and no skew.

#### Hard

**Q. A 1500-byte packet is sent over a 1 Gbps link that is 3000 km long (propagation speed 2×10⁸ m/s). Compute transmission and propagation delay. Which dominates, and what does that imply for protocol design on this link?**
*Difficulty: Hard · ~5 min*

- *Worked:* L = 1500 × 8 = 12,000 bits. `d_trans = L/R = 12,000 / 10⁹ = 12 µs`. `d_prop = d/s = 3,000,000 m / 2×10⁸ = 0.015 s = 15,000 µs = 15 ms`. **Propagation dominates by ~1250×.** Implication: on a long-haul link, the time to *push* a packet out is negligible compared to the time it *travels*. So a stop-and-wait protocol (send one packet, wait for ACK before sending the next) would waste the link catastrophically — the sender sits idle for ~30 ms RTT after a 12 µs transmission, giving link utilization ≈ 12µs / (12µs + 30,000µs) ≈ 0.04%. This is precisely why **sliding-window / pipelining** protocols exist (Part 3 & 7): you must keep many packets in flight (a window ≥ the bandwidth-delay product) to fill a long fat link. The delay breakdown *is* the motivation for windowing.

---

# 14. Switching Techniques

## 14.1 The core problem: you can't wire everyone to everyone

With N nodes, a full mesh needs N(N−1)/2 links (Part 1) — impossible at scale. So we share a smaller set of links via **switches** that forward data toward its destination. *How* they forward defines the switching technique, and the central historical debate of networking — **circuit vs packet switching** — lives here.

```
            Switching
            /        \
       Circuit      Packet (store-and-forward)
                     /        \
              Datagram      Virtual Circuit
```

(Message switching is a third, historical category — store the *entire message* at each node before forwarding; the ancestor of packet switching, now obsolete because storing whole messages causes huge delays and needs huge buffers. Packet switching is "message switching with the message chopped into small packets.")

## 14.2 Circuit switching

A **dedicated end-to-end physical path** is *reserved* for the entire duration of the communication, established *before* any data flows. The telephone network's classic model.

Three phases: (1) **circuit establishment** (reserve resources on each link along the path), (2) **data transfer** (flows over the reserved path with guaranteed bandwidth and constant low delay), (3) **circuit teardown** (release resources).

- *Strengths:* guaranteed, constant bandwidth and predictable delay once established (no contention, no queuing) — excellent for steady streams like voice; in-order delivery guaranteed; no per-packet header overhead.
- *Weaknesses:* **wasteful for bursty traffic** — the circuit is reserved even when idle (your terminal session sends nothing for 10 seconds but the circuit sits reserved); **setup latency** before data can flow; **poor fault tolerance** (if a link on the reserved path fails, the whole call drops — no rerouting); doesn't scale to millions of intermittent flows.

## 14.3 Packet switching

Data is broken into **packets**, each forwarded *independently* and *on demand* — no resources are pre-reserved. Links are shared *statistically* among all flows (**statistical multiplexing**), which is the key efficiency win: idle moments of one flow are filled by another's packets. This is the Internet's model. It is **store-and-forward**: each switch fully receives a packet, checks it, then forwards it.

Two sub-types:

**Datagram (connectionless) — e.g., IP.** Each packet is *self-contained* (carries full destination address) and routed *independently*; the network keeps **no per-flow state**. Consequences:
- Packets of the same conversation may take *different paths*, and may **arrive out of order or be lost** — the network makes no promises (best-effort).
- *Strengths:* extremely **robust** (any packet reroutes instantly around failures — no circuit to rebuild), highly **scalable** (stateless core), no setup delay.
- *Weaknesses:* per-packet routing overhead, possible reordering/loss/variable delay (pushed to endpoints to fix — end-to-end principle).

**Virtual Circuit (connection-oriented) — e.g., Frame Relay, ATM, MPLS.** A *logical* path is established up front (a setup phase assigns a **VC identifier**); all packets of the flow follow the *same* path and carry the small VC ID instead of the full address. Switches keep per-VC state.
- *Strengths:* in-order delivery, can reserve resources / guarantee QoS, smaller per-packet headers (just a VC ID).
- *Weaknesses:* setup delay; per-flow state in switches (less scalable than datagram); a failed link on the path disrupts the VC. It's a *hybrid* — connection semantics on a packet-switched fabric.

## 14.4 The decisive comparison

| Dimension | Circuit Switching | Packet — Datagram | Packet — Virtual Circuit |
|---|---|---|---|
| Path | Dedicated, reserved | Per-packet, independent | Fixed per connection |
| Setup phase | Yes (before data) | No | Yes (VC setup) |
| Resource reservation | Yes (whole duration) | No | Optional (QoS) |
| State in switches | Per-circuit | **None** | Per-VC |
| Bandwidth efficiency (bursty) | **Poor** (idle = wasted) | **Excellent** (stat. mux) | Good |
| Delay | Constant, low | Variable (queuing) | Variable but bounded |
| Ordering | Guaranteed | Not guaranteed | Guaranteed |
| Fault tolerance | **Poor** (path fails → call drops) | **Excellent** (reroute) | Medium |
| Header overhead | None (after setup) | Full address each packet | Small (VC ID) |
| Example | Traditional telephone | **The Internet (IP)** | ATM, MPLS, Frame Relay |

> **The deep reason packet switching won:** *bursty data traffic*. Computer communication is bursty — silence punctuated by bursts — and circuit switching *reserves* capacity through the silences, wasting it. Packet switching's statistical multiplexing fills those gaps with other flows' traffic. Add the robustness of stateless rerouting (Baran's survivability lineage from Part 1) and you have the architecture that beat the telephone companies' circuit-switched orthodoxy. The trade-off accepted in return: no inherent guarantees — which the endpoints (TCP) must supply.

---

### Interview Questions — Switching

#### Easy

**Q. What are the three phases of circuit switching?**
*Difficulty: Easy · ~1 min*

- *Answer:* Circuit establishment (reserve the end-to-end path), data transfer (over the reserved path), and circuit teardown (release resources).

**Q. In datagram packet switching, can two packets of the same message take different routes? Can they arrive out of order?**
*Difficulty: Easy · ~1 min*

- *Answer:* Yes to both. Each datagram is routed independently with no shared per-flow state, so different packets may follow different paths and arrive out of order (or be lost) — the network is best-effort; reordering is fixed at the endpoints (e.g., by TCP).

#### Medium

**Q. Why is circuit switching inefficient for computer data but appropriate for voice?**
*Difficulty: Medium · ~3 min*

- *Technical:* Voice is a *steady, continuous* stream for the call's duration, so a reserved constant-bandwidth circuit is used efficiently and gives the constant low delay voice needs. Computer/data traffic is **bursty** — short bursts separated by idle gaps (typing, think-time, request/response). A circuit reserves bandwidth through all the idle gaps, wasting most of it. Packet switching instead multiplexes many bursty flows statistically, filling one flow's idle moments with another's packets, achieving far higher utilization. So the match is about *traffic shape*: steady → circuit; bursty → packet.

#### Hard

**Q. Compare datagram and virtual-circuit packet switching in terms of where state lives, and explain the failure-recovery consequence.**
*Difficulty: Hard · ~4 min*

- *Technical:* In **datagram** switching the network core is **stateless** — each packet carries its full destination address and is routed independently using the switch's routing table; no per-flow record exists. In **virtual-circuit** switching, a setup phase installs **per-VC state** in every switch along the path, and packets carry only a small VC identifier. Failure consequence: if a link fails in a *datagram* network, subsequent packets are simply rerouted around it instantly (routing tables reconverge) with no connection to rebuild — extremely robust. In a *VC* network, the failed link breaks the established virtual circuit; all VCs traversing it must be torn down and re-established (their state is gone), interrupting those connections. This is the core reason the Internet chose the datagram model: statelessness buys resilience and scalability, at the cost of per-packet addressing overhead and no built-in ordering/QoS (pushed to the edges).

---

# 15. Multiplexing

## 15.1 The idea: share one expensive channel among many

Long-distance links are expensive; you want many conversations to share one. **Multiplexing** combines multiple signals onto a single shared medium at the sender (the **MUX**); **demultiplexing** separates them at the receiver (the **DEMUX**). The question is *how* you keep the signals from interfering — and the answers correspond to dividing up a different *dimension* of the channel: frequency, time, wavelength, or code.

## 15.2 FDM — Frequency Division Multiplexing

Divide the channel's **frequency band** into sub-bands, assign each signal its own sub-band, and transmit them all *simultaneously*. Used by radio/TV broadcast, traditional cable, and (in analog form) old telephone trunks. **Guard bands** (unused frequency gaps) separate the sub-bands to prevent overlap.

- *Analogy:* many radio stations broadcasting at once, each on its own frequency; your tuner picks one.
- *Trade-off:* simultaneous transmission (no waiting), but the channel is *statically* partitioned — an idle sub-band's capacity is wasted, and guard bands cost spectrum.

```
Frequency
  ▲
  │ ┌─────┐ guard ┌─────┐ guard ┌─────┐
  │ │ Ch1 │       │ Ch2 │       │ Ch3 │     all transmit at once,
  │ └─────┘       └─────┘       └─────┘     separated in frequency
  └──────────────────────────────────────► time
```

## 15.3 TDM — Time Division Multiplexing

Divide the channel's **time** into slots; each signal gets the *full bandwidth* but only during its assigned time slots, in rotation. The basis of digital telephony (T1/E1 carriers) and digital networks generally.

Two flavours — *the distinction is a favourite question*:

- **Synchronous TDM:** each source gets a *fixed, pre-assigned* slot in every frame, **whether or not it has data**. Simple, but **wastes slots** when a source is idle (empty slots still transmitted).
- **Statistical (Asynchronous) TDM:** slots are assigned *dynamically*, *on demand*, only to sources that *actually have data*. No wasted empty slots → far higher utilization for bursty traffic. The cost: each slot now needs an *address/label* (since the slot-to-source mapping isn't fixed), and the system needs buffering. **Statistical TDM is, in essence, packet switching's multiplexing** — and is why packet networks beat rigid synchronous TDM for bursty data.

```
Synchronous TDM (fixed slots, idle sources waste slots):
  | A | B | C | A | B | C | A | -- | C |   (B idle → slot wasted)

Statistical TDM (on-demand, no waste):
  | A | C | A | B | C | A | C | ... |       (only active sources get slots)
```

## 15.4 WDM — Wavelength Division Multiplexing

FDM applied to **optical fiber** — different signals ride on different *wavelengths (colours) of light* down the same fiber simultaneously. **DWDM (Dense WDM)** packs dozens to hundreds of wavelengths into one fiber, multiplying its capacity into the terabits/sec. This is how a single submarine fiber carries staggering traffic — it's not one beam but a rainbow, each colour an independent channel.

## 15.5 CDM/CDMA — Code Division Multiplexing

All signals transmit over the *full* frequency band at the *same* time, but each is multiplied by a unique **orthogonal code (chip sequence)**. The receiver recovers a given signal by correlating with that signal's code; orthogonality makes the others sum to ~zero. *Analogy:* a crowded room where everyone speaks at once but in *different languages* — you tune out all but the one you understand. Used in 3G cellular (CDMA) and GPS. Elegant but mathematically heavier; largely superseded by OFDMA in 4G/5G.

## 15.6 Comparison

| Scheme | Divides... | Transmission | Best for | Example |
|---|---|---|---|---|
| FDM | Frequency | Simultaneous | Analog broadcast | Radio/TV, cable |
| Synchronous TDM | Time (fixed slots) | Time-shared | Steady streams | T1/E1 telephony |
| Statistical TDM | Time (on-demand) | Time-shared | **Bursty data** | Packet networks |
| WDM/DWDM | Wavelength (light) | Simultaneous | High-capacity fiber | Submarine/long-haul fiber |
| CDMA | Code | Simultaneous | Mobile, GPS | 3G cellular, GPS |

---

### Interview Questions — Multiplexing

#### Easy

**Q. Differentiate FDM and TDM in one line each.**
*Difficulty: Easy · ~1 min*

- *Answer:* FDM gives each signal its own *frequency band* and they transmit *simultaneously*; TDM gives each signal the *full bandwidth* but only during its assigned *time slots*, in rotation.

#### Medium

**Q. Why does statistical TDM outperform synchronous TDM for bursty traffic, and what does it cost?**
*Difficulty: Medium · ~3 min*

- *Technical:* Synchronous TDM pre-assigns a fixed slot to each source every frame, so an idle source's slot is transmitted empty — wasted capacity. With bursty traffic (mostly idle), most slots are wasted. Statistical TDM assigns slots *dynamically* only to sources that currently have data, so no slots are wasted on idle sources, dramatically improving utilization. The cost: because the slot-to-source mapping is no longer fixed, each slot must carry an **address/label** to identify its source (added overhead), and the multiplexer needs **buffers** to hold data when demand momentarily exceeds capacity (introducing queuing delay). This is exactly the trade-off packet switching makes — and statistical TDM is essentially the multiplexing principle behind packet networks.

#### Hard

**Q. Explain how CDMA lets multiple users transmit simultaneously over the same frequency without interfering, and why orthogonal codes are essential.**
*Difficulty: Hard · ~4 min*

- *Technical:* In CDMA every user transmits over the *entire* band at the *same* time, but each user's data bits are multiplied (spread) by a unique, high-rate **chip sequence (code)**. The codes are chosen to be mutually **orthogonal** — the dot product of any two different codes is zero. At the receiver, to recover user A's data you correlate (multiply and sum) the combined received signal with *A's* code: A's own contribution correlates to a strong value, while every *other* user's contribution, being orthogonal to A's code, correlates to ~zero and cancels out. Orthogonality is what makes the simultaneous signals separable — without it, the cross-correlation terms wouldn't vanish and users would interfere (multiple-access interference). The trade-off: spreading uses more bandwidth per bit and requires precise synchronization and power control (the "near-far problem" — a close, loud user can swamp a distant one), which is partly why 4G/5G moved to OFDMA.

---

# 16. Error Detection and Correction

## 16.1 Why errors are inevitable, and the two strategies

No physical medium is perfect — noise, attenuation, crosstalk, and interference flip bits. So the receiver needs a way to (a) *detect* that bits were corrupted, and possibly (b) *correct* them. Two philosophies:

- **Error detection + retransmission (ARQ — Automatic Repeat reQuest):** add enough redundancy to *detect* errors; if an error is found, *ask the sender to retransmit*. Cheaper in redundancy. Used where a back-channel exists and retransmission is feasible (TCP, Ethernet, link layers). Covered in Part 3.
- **Forward Error Correction (FEC):** add enough redundancy to *correct* errors *at the receiver* without retransmission. More redundancy, but essential where retransmission is impossible or too slow — deep-space links (round trip = hours), live broadcast, storage media. Hamming codes are the introductory example.

The common foundation of both is **redundancy**: send extra bits derived from the data so the receiver can check consistency. The art is choosing redundancy that catches the *likely* error patterns cheaply. We cover the three you'll be tested on: **parity**, **checksum**, **CRC** (detection), and **Hamming** (correction).

## 16.2 Hamming distance — the concept beneath everything

The **Hamming distance** between two equal-length bit strings is the number of positions where they differ (e.g., `1011` and `1001` differ in one position → distance 1). For a *code* (a set of valid codewords), the **minimum Hamming distance `d_min`** between any two valid codewords determines its power:

- To **detect** up to `s` bit errors, you need `d_min ≥ s + 1`. (If valid codewords are at least s+1 apart, no s-bit error can turn one valid codeword into another — it lands "between" them, recognizably invalid.)
- To **correct** up to `t` bit errors, you need `d_min ≥ 2t + 1`. (Each codeword needs a "sphere" of radius t around it that doesn't touch another codeword's sphere, so a corrupted word can be snapped to its nearest valid codeword.)

This single idea — *spread valid codewords far apart in Hamming space so corruption is recognizable/recoverable* — underlies all of coding theory. (Richard Hamming developed this at Bell Labs in 1950, reportedly out of frustration that the relay computer would halt on a weekend error and waste his runtime — "Damn it, if the machine can detect an error, why can't it locate the position of the error and correct it?")

## 16.3 Parity check (the simplest, and its fatal flaw)

Add one **parity bit** so the total number of `1`s is even (even parity) or odd (odd parity). Receiver recounts; wrong parity → error detected.

- *Strength:* trivial, one bit of overhead.
- *Fatal flaw:* detects only an **odd** number of bit errors. **Two bit errors (or any even number) go completely undetected** — they cancel out in the parity count. `d_min = 2`, so it detects single errors but corrects none. Useless for bursty errors (which flip many adjacent bits). **2D parity** (parity per row *and* per column) can detect more and even correct a single-bit error by locating its row and column — a nice stepping-stone to Hamming.

## 16.4 Internet Checksum (used by IP, TCP, UDP)

The Internet checksum is a **one's-complement sum of 16-bit words** (RFC 1071). Algorithm:

1. Treat the data as a sequence of 16-bit words.
2. Sum them using **one's-complement addition** — meaning any carry *out* of the top bit is **wrapped around** and added back into the low bit.
3. Take the **one's complement** (flip all bits) of the final sum → that's the checksum, transmitted with the data.
4. **Receiver** sums *all* the 16-bit words *including* the checksum (with wraparound). If the result is **all 1s** (i.e., its one's complement is 0), the data is presumed intact.

> **Worked example** (using 8-bit words for readability; real Internet checksum uses 16-bit words):
>
> Two data words: `10011001` and `11100010`.
> - Sum: `10011001 + 11100010 = 1 01111011` → there's a carry-out (the leading `1`).
> - **Wraparound:** add the carry back: `01111011 + 1 = 01111100`.
> - **One's complement** (flip): `10000011` → this is the **checksum**.
>
> **Receiver checks:** `10011001 + 11100010 + 10000011`. We already have `data sum = 01111100` (after wrap); add the checksum: `01111100 + 10000011 = 11111111` → **all ones** → no error detected. ✓

- *Strengths:* cheap, software-friendly (just additions), end-to-end (TCP/UDP checksum covers the whole segment + a pseudo-header).
- *Weaknesses:* **weaker than CRC** — it can miss certain error patterns (e.g., errors that reorder words, or that cancel in the sum). It's a *detection* code, not correction. Notably, it can't detect swapping of two equal words, or some combinations of compensating errors. That's why link layers add the much stronger CRC underneath.

## 16.5 CRC — Cyclic Redundancy Check (the workhorse of link layers)

CRC is the strongest *detection* code in common use and is what Ethernet, Wi-Fi, USB, and most link/storage technologies use as their **Frame Check Sequence**. The idea: treat the bit string as the coefficients of a **polynomial** over GF(2) (arithmetic mod 2, i.e., XOR), and compute a remainder when divided by a fixed **generator polynomial**. Append the remainder; the receiver re-divides and expects remainder 0.

**Algorithm (sender):**
1. Let `G` be the generator of degree `r` (e.g., `G = 1101`, degree r=3). 
2. Append `r` zero bits to the data `D` → forms `D·2^r`.
3. Divide `D·2^r` by `G` using **modulo-2 (XOR) division** (no borrows/carries — subtraction is XOR).
4. The **remainder** (r bits) is the **CRC**. Transmit `D` followed by the CRC.

**Receiver:** divide the received `(D + CRC)` by `G`. **Remainder 0 → no error detected**; nonzero → error.

> **Worked example.** Data `D = 100100`, Generator `G = 1101` (degree r = 3).
>
> Append 3 zeros: dividend = `100100 000 = 100100000`. Divide by `1101` (XOR division):
>
> ```
>   100100000  ÷ 1101
>   1101                ← XOR (leading 1)
>   ----
>   0100 00000          (= 010000000)
>    1101               ← XOR at next leading 1
>    ----
>    0010 10000         (= 001010000)
>     1101
>     ----
>     0001 11000        (= 000111000)
>      1101
>      ----
>      0000 01100... 
> ```
> Carrying the long division to completion, the **remainder = `001`** (3 bits). So **CRC = 001**, and the transmitted frame = `100100` + `001` = **`100100001`**.
>
> **Receiver check:** divide `100100001` by `1101`:
> ```
>   100100001 ÷ 1101  →  remainder 000  ✓  (no error)
> ```
> (You can verify: re-running the XOR division on `100100001` clears to a zero remainder, confirming integrity.)

**Why CRC is powerful (and what generators guarantee):**
- A generator with `r` bits catches **all single-bit errors**, **all double-bit errors** (with a suitable polynomial), **any odd number of errors** (if `G` has the factor `(x+1)`), and **all burst errors of length ≤ r** (the killer feature — real-world errors come in *bursts*, e.g., a scratch on a disk or a noise spike, and CRC is purpose-built to catch consecutive-bit corruption). Standard generators (CRC-32 used by Ethernet) are chosen for exactly these properties.
- *Strength vs checksum:* CRC's polynomial structure detects vastly more error patterns than the additive Internet checksum, especially bursts — which is why it's the link-layer FCS while the simpler checksum suffices end-to-end on top of it.
- *Limitation:* CRC **detects** but does not **correct**; and like all detection codes it can be fooled by an error pattern that happens to be a multiple of `G` (astronomically unlikely with a good polynomial, but not impossible).

## 16.6 Hamming Code — single-error *correction* (FEC)

Parity tells you *that* an error occurred; Hamming tells you *where*, so you can fix it. The trick: use *multiple* parity bits, each covering an overlapping subset of positions, so the pattern of failed checks (the **syndrome**) is the *binary address* of the erroneous bit.

**Setup ((7,4) Hamming code — 4 data bits, 3 parity bits):**
- Number bit positions 1..7. **Parity bits go at power-of-two positions: 1, 2, 4.** Data bits fill the rest: 3, 5, 6, 7.
- Each parity bit covers the positions whose binary index has that bit set:
  - `p1` (position 1) covers positions 1,3,5,7 (those with the 1's bit set).
  - `p2` (position 2) covers positions 2,3,6,7 (2's bit set).
  - `p4` (position 4) covers positions 4,5,6,7 (4's bit set).
- (General rule: data bits `m` and parity bits `r` satisfy `2^r ≥ m + r + 1`. For m=4: r=3 works since 2³=8 ≥ 4+3+1=8.)

> **Worked encoding.** Data = `1011` → place as data bits d1d2d3d4 at positions 3,5,6,7:
>
> ```
> Position:  1    2    3    4    5    6    7
> Content:   p1   p2   1    p4   0    1    1
> ```
> Compute each parity (using **even parity**):
> - `p1` covers {1,3,5,7} = {p1, 1, 0, 1} → p1 = 1⊕0⊕1 = **0**
> - `p2` covers {2,3,6,7} = {p2, 1, 1, 1} → p2 = 1⊕1⊕1 = **1**
> - `p4` covers {4,5,6,7} = {p4, 0, 1, 1} → p4 = 0⊕1⊕1 = **0**
>
> **Codeword transmitted:** positions 1–7 = `0 1 1 0 0 1 1` → **`0110011`**.

> **Worked correction (the payoff).** Suppose bit at position 5 flips during transmission: received = `0110111`.
> Recompute each parity check (a check "fails" = odd count):
> - `c1` over {1,3,5,7} = {0,1,1,1} → 0⊕1⊕1⊕1 = 1 → **fail (1)**
> - `c2` over {2,3,6,7} = {1,1,1,1} → 1⊕1⊕1⊕1 = 0 → **pass (0)**
> - `c4` over {4,5,6,7} = {0,1,1,1} → 0⊕1⊕1⊕1 = 1 → **fail (1)**
>
> **Syndrome** = `c4 c2 c1` = `1 0 1` (binary) = **5**. The syndrome *is the position of the error* → flip bit 5 → corrected back to `0110011`. The receiver fixed a single-bit error *with no retransmission*. That is forward error correction in action.

- *Strengths:* corrects single-bit errors with modest overhead; the syndrome elegantly pinpoints the error. Extended Hamming (add an overall parity bit) achieves **SECDED** — Single Error Correction, Double Error Detection — used in **ECC RAM**.
- *Weaknesses:* basic Hamming corrects only *one* bit per codeword; multi-bit/burst errors defeat it (or worse, get "miscorrected"). For burst errors you need Reed–Solomon (used in CDs, DVDs, QR codes, deep-space) or convolutional/LDPC/turbo codes (modern wireless). Hamming is the *gateway* to coding theory, not the endpoint.

## 16.7 Summary comparison

| Technique | Purpose | Overhead | Detects | Corrects | Where used |
|---|---|---|---|---|---|
| Parity bit | Detect | 1 bit | Odd # of errors | — | Memory, serial links |
| 2D parity | Detect/correct | row+col | More patterns | Single bit | Pedagogical, some storage |
| Internet checksum | Detect | 16 bits | Many (weakly) | — | IP, TCP, UDP |
| **CRC** | Detect | r bits | All bursts ≤ r, etc. | — | **Ethernet, Wi-Fi, USB, disks** |
| **Hamming** | **Correct** | ~log(n) bits | (SECDED variant: 2) | **Single bit** | **ECC RAM** |
| Reed–Solomon | Correct | variable | — | Burst errors | CD/DVD, QR, deep-space |

---

### Interview Questions — Error Detection & Correction

#### Easy

**Q. What is the fatal limitation of a single parity bit?**
*Difficulty: Easy · ~1 min*

- *Answer:* It detects only an **odd** number of bit errors. Any **even** number of errors (e.g., two flipped bits) leaves the parity unchanged and goes completely undetected. It also cannot correct anything.

**Q. Does CRC correct errors?**
*Difficulty: Easy · ~30 s*

- *Answer:* No. CRC **detects** errors (very effectively, especially bursts) but does not correct them — on detecting an error the frame is discarded and retransmission is requested (ARQ). Correction requires codes like Hamming or Reed–Solomon.

#### Medium

**Q. Why do link layers use CRC while TCP/IP use a simpler checksum — isn't that redundant?**
*Difficulty: Medium · ~3.5 min*

- *Technical:* They protect different scopes against different threats. The **link-layer CRC** protects each frame against *transmission-medium* corruption, which is typically **bursty** (noise spikes, interference) — and CRC is mathematically tuned to catch burst errors ≤ its degree, so it's the right tool per-hop. The **Internet checksum** (in IP/TCP/UDP) is an **end-to-end** integrity check covering corruption that can happen *inside* routers/memory/buses where there is no link CRC (a famous concern: bit flips in faulty router memory that the link CRC, computed *after* the corruption, would happily bless). It's weaker but cheap and end-to-end, embodying the end-to-end principle: don't trust each hop's check; verify at the destination. So it's defense in depth, not redundancy — strong per-hop burst protection plus a cheap end-to-end backstop against in-node corruption.

#### Hard

**Q. A (7,4) Hamming codeword `1001100` is received (positions 1–7). Determine whether there is an error and, if so, correct it. (Even parity; parity at positions 1,2,4.)**
*Difficulty: Hard · ~5 min*

- *Worked:*
  - Received: pos1=1, pos2=0, pos3=0, pos4=1, pos5=1, pos6=0, pos7=0.
  - `c1` over {1,3,5,7} = {1,0,1,0} → 1⊕0⊕1⊕0 = 0 → pass (0).
  - `c2` over {2,3,6,7} = {0,0,0,0} → 0 → pass (0).
  - `c4` over {4,5,6,7} = {1,1,0,0} → 1⊕1⊕0⊕0 = 0 → pass (0).
  - Syndrome = `c4 c2 c1` = `000` = 0 → **no error detected**; the codeword is accepted as-is. Data bits (positions 3,5,6,7) = `0,1,0,0` → `0100`.
- *Interview note:* The syndrome being zero is the "all checks pass" case. If instead, say, `c1=1, c2=1, c4=0`, the syndrome `011` = 3 would pinpoint position 3 as flipped. Always read the syndrome **as a binary number c4c2c1 = the error position**, and remember basic Hamming trusts that *at most one* bit flipped — a double error would be silently miscorrected, which is why ECC RAM uses the *extended* SECDED variant.

---

# Part 2 Numericals — Solved Set

A consolidated drill of the quantitative patterns this part introduces. Work each by hand before reading the solution.

### N1. Transmission vs propagation delay
*A 2 KB packet (1 KB = 1000 bytes) is sent over a 10 Mbps link of length 2000 km, propagation speed 2×10⁸ m/s. Find both delays and the total one-way delay.*

- L = 2000 × 8 = 16,000 bits. `d_trans = 16,000 / 10×10⁶ = 1.6 ms`.
- `d_prop = 2,000,000 / 2×10⁸ = 0.01 s = 10 ms`.
- Total one-way ≈ 1.6 + 10 = **11.6 ms** (ignoring processing/queuing). Propagation dominates → a windowing protocol is needed for efficiency.

### N2. Bandwidth-delay product
*Link: 100 Mbps, RTT 40 ms. How many bits "fill the pipe"? What minimum window (in bytes) is needed to keep it full?*

- BDP = R × RTT = 100×10⁶ × 0.04 = **4,000,000 bits = 500,000 bytes ≈ 500 KB.** A TCP window smaller than ~500 KB cannot saturate this link (needs window scaling — Part 7).

### N3. Nyquist — number of levels
*A noiseless 4 kHz channel is to carry 20 kbps. How many signal levels are required?*

- `C = 2·B·log₂M ⇒ 20,000 = 2·4000·log₂M ⇒ log₂M = 20,000/8000 = 2.5 ⇒ M = 2^2.5 ≈ 5.66 → 6 levels (round up; practically 8).`

### N4. Shannon capacity
*Channel: 1 MHz bandwidth, SNR = 20 dB. Find capacity.*

- SNR(linear) = 10^(20/10) = 100. `C = 10⁶ · log₂(1 + 100) = 10⁶ · log₂(101) ≈ 10⁶ × 6.658 ≈ 6.66 Mbps.`

### N5. Combined Shannon + Nyquist
*Bandwidth 1 MHz, SNR 24 dB. Find max bit rate (Shannon) and the levels Nyquist needs.*

- SNR = 10^(24/10) ≈ 251. `C = 10⁶ · log₂(252) ≈ 10⁶ × 7.977 ≈ 7.98 Mbps.`
- `7.98×10⁶ = 2×10⁶·log₂M ⇒ log₂M ≈ 3.99 ⇒ M ≈ 16 levels.`

### N6. Bit rate from baud and modulation
*A link runs 4000 baud using 64-QAM. Bit rate?*

- 64-QAM → log₂64 = 6 bits/symbol → `4000 × 6 = 24,000 bps = 24 kbps`.

### N7. Stop-and-wait efficiency (preview of Part 3)
*Link: 1 Mbps, RTT 20 ms, frame size 1000 bits. Find link utilization under stop-and-wait.*

- `d_trans = 1000 / 10⁶ = 1 ms`. Time per cycle = `d_trans + RTT = 1 + 20 = 21 ms` (ignoring ACK transmission). Utilization = `d_trans / (d_trans + RTT) = 1/21 ≈ 4.76%`. Dismal — motivates sliding windows (Part 3).

### N8. CRC remainder
*Data `1101011011`, generator `10011` (degree 4). Find the CRC. (Append 4 zeros, XOR-divide.)*

- Append: `11010110110000`. XOR-dividing by `10011` yields remainder **`1110`** (carry out the long division; the 4-bit remainder is the FCS). Transmitted frame = `1101011011` + `1110` = `11010110111110`. (Verify: dividing the transmitted frame by `10011` gives remainder 0.)

### N9. Hamming — number of parity bits
*How many parity bits for 8 data bits?*

- Need `2^r ≥ m + r + 1 = 8 + r + 1`. r=4: 2⁴=16 ≥ 13 ✓ (r=3: 8 ≥ 12 ✗). So **4 parity bits**, total 12-bit codeword (12,8).

---

# Part 2 Cheat Sheet

## Formulas (memorize cold)
- **Transmission delay** = L / R · · · **Propagation delay** = d / s (s ≈ 2×10⁸ m/s)
- **Nyquist (noiseless):** C = 2·B·log₂(M)
- **Shannon (noisy):** C = B·log₂(1 + S/N); S/N(linear) = 10^(dB/10)
- **Bit rate** = baud × log₂(M)
- **BDP** = bandwidth × RTT (bits in flight)
- **Stop-and-wait utilization** = d_trans / (d_trans + RTT)
- **Hamming parity bits:** 2^r ≥ m + r + 1
- **Detect s errors:** d_min ≥ s+1 · · · **Correct t errors:** d_min ≥ 2t+1

## Quick contrasts
- **Transmission delay** = packet size & link rate; **propagation delay** = distance only.
- **Circuit switching** = reserved path, good for steady (voice); **packet switching** = statistical mux, good for bursty (data).
- **Datagram** = stateless, robust, reorderable; **virtual circuit** = per-flow state, ordered, QoS-capable.
- **Synchronous TDM** = fixed slots (wastes idle); **statistical TDM** = on-demand (= packet switching).
- **Parity** = detect odd errors only; **CRC** = strong burst detection; **Hamming** = single-error correction.
- **CRC detects, Hamming corrects.** Checksum (additive, weak, end-to-end) vs CRC (polynomial, strong, per-hop).

## Facts students forget
- Manchester self-clocks but **doubles bandwidth**; 4B/5B / 8B/10B fix clocking at only 25%/20% overhead.
- Internet checksum uses **one's-complement** addition with **end-around carry** (wraparound).
- A geostationary satellite adds ~480+ ms RTT (35,786 km altitude) — physics, not engineering.
- Serial beat parallel at high speed because of **skew**, not despite being "slower."
- The syndrome in a Hamming code **equals the binary position** of the erroneous bit.

---

# Part 2 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 2 (physical layer, media, modulation) and Ch. 3 (error detection/correction, CRC, Hamming).
- Forouzan, *Data Communications and Networking* — exceptionally clear on encoding, multiplexing, and the delay/CRC/Hamming numericals (best match for GATE-style problems).
- Kurose & Ross — §1.4 (delay, loss, throughput) for the four delay components and BDP intuition.

**Primary sources**
- Shannon, C. E., "A Mathematical Theory of Communication," *Bell System Technical Journal*, 1948 — the foundational paper; the capacity theorem.
- Nyquist, H., "Certain Topics in Telegraph Transmission Theory," *Trans. AIEE*, 1928.
- Hamming, R. W., "Error Detecting and Error Correcting Codes," *Bell System Technical Journal*, 1950.
- **RFC 1071**, "Computing the Internet Checksum" — the authoritative checksum algorithm with worked examples.
- **IEEE 802.3** (Ethernet PHY, 4B/5B, 8B/10B); **IEEE 802.11** (Wi-Fi PHY/OFDM).

**Lectures**
- Stanford CS144 (physical/link layer segments); NPTEL *Data Communication* (Prof. A. Pal) — strongly aligned to the numericals here; MIT 6.02 *Introduction to EECS II: Digital Communication Systems* — superb on coding, Shannon, and modulation from first principles.

---

> **End of Part 2.** You now have the bottom of the stack: how bits become signals, travel through media, get switched and multiplexed, and get checked for corruption. The error-control *math* (CRC, checksum, Hamming) and the *delay* math are the most testable items here — drill the numericals until they're reflexive.
>
> **Next in sequence: Part 3 — The Data Link Layer.** It builds directly on this: framing (turning the bit-pipe into frames), flow control and error control (the ARQ protocols — Stop-and-Wait, Go-Back-N, Selective Repeat, *with full efficiency numericals*), MAC protocols (ALOHA, CSMA/CD, CSMA/CA), and the technologies that use them — Ethernet, Wi-Fi (802.11), and Bluetooth. Say "continue" and I'll build it, or name another module if your priorities have shifted.
