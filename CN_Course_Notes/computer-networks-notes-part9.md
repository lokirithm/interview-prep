# Computer Networks — Complete Course Notes

## Continuation (Part 9) — Network Security

> **This is Part 9 of the multi-part build.** Throughout Parts 1–8 a single uncomfortable fact kept surfacing: the Internet was built by trusting people. ARP believes any reply (Part 6); Telnet, FTP, HTTP, and SNMPv1 send passwords in cleartext (Part 8); BGP believes any route (Part 5); IP packets can be forged. The early Internet was a small club of cooperating researchers, and its protocols assumed goodwill. That assumption is catastrophically false today. This part is the resolution of every "plaintext is dangerous" thread in the course.
>
> The structure is deliberate and builds bottom-up: first the **cryptographic primitives** (the tools), then the protocols that assemble them — most importantly **TLS**, the engine behind HTTPS that Part 8 (§58) explicitly deferred to here because it can't be explained without the primitives. Then the **defensive infrastructure** (firewalls, IDS/IPS), the **VPN** (the encrypted overlay introduced abstractly in Part 4, now given its mechanism), and **wireless security**. One thread to watch: TLS is *hybrid cryptography* — it uses slow asymmetric crypto only to bootstrap a fast symmetric key, then switches. That single design pattern, which we build up to, is the heart of nearly all secure communication.

---

## Contents (Part 9)

- [68. Network Security — the goals and threats](#68-network-security--the-goals-and-threats)
- [69. Cryptography Basics](#69-cryptography-basics)
- [70. SSL / TLS](#70-ssl--tls)
- [71. Firewalls](#71-firewalls)
- [72. IDS and IPS](#72-ids-and-ips)
- [73. VPN and IPsec](#73-vpn-and-ipsec)
- [74. Wireless Security](#74-wireless-security)
- [Part 9 Numericals & Worked Examples](#part-9-numericals--worked-examples)
- [Part 9 Cheat Sheet](#part-9-cheat-sheet)
- [Part 9 Further Reading](#part-9-further-reading)

---

# 68. Network Security — the goals and threats

## 68.1 The CIA triad — what we're protecting

Security is not one property but several, summarized as the **CIA triad** plus a few extensions. Naming them precisely matters because each is achieved by *different* mechanisms:

- **Confidentiality** — only authorized parties can read the data. *Achieved by:* encryption.
- **Integrity** — data isn't altered (accidentally or maliciously) in transit; tampering is detectable. *Achieved by:* hashing, MACs, digital signatures.
- **Availability** — the service/data is accessible when needed. *Achieved by:* redundancy, DDoS mitigation, rate limiting.

Three further goals are often added:
- **Authentication** — verifying *who* you're talking to (the entity is who it claims). *Achieved by:* passwords, certificates, signatures.
- **Authorization** — what an authenticated party is *allowed* to do (distinct from authentication — knowing *who* vs deciding *what they may do*).
- **Non-repudiation** — a party cannot later *deny* having sent a message. *Achieved by:* digital signatures (only the signer's private key could have produced the signature).

> **Why distinguishing these matters (a common interview probe):** encryption gives *confidentiality* but **not integrity** — an attacker who can't read your ciphertext can still *flip bits* in it (some encryption modes let attackers make predictable changes). And integrity (a hash) gives *tamper-detection* but **not confidentiality** — a hash doesn't hide the data. Real protocols need *both*, which is why modern schemes use **authenticated encryption** (e.g., AES-GCM) that provides confidentiality and integrity together. Confusing "encrypted" with "secure" is the classic beginner mistake.

## 68.2 Threat taxonomy

| Threat | Type | Description | Counter |
|---|---|---|---|
| Eavesdropping / sniffing | **Passive** | Reading traffic | Encryption (confidentiality) |
| Modification / tampering | **Active** | Altering data in transit | Integrity (MAC/signature) |
| Man-in-the-Middle (MITM) | **Active** | Intercepting and relaying between two parties | Authentication (certificates) |
| Replay | **Active** | Re-sending captured valid messages | Nonces, timestamps, sequence numbers |
| Spoofing | **Active** | Forging identity (IP, ARP, email) | Authentication |
| Denial of Service (DoS/DDoS) | **Active** | Overwhelming a service | Rate limiting, filtering, redundancy |

> **Passive vs active is a fundamental distinction:** **passive** attacks (eavesdropping) only *observe* — they're hard to *detect* (nothing changes) but defeated by *prevention* (encryption makes observation useless). **Active** attacks (modification, MITM, DoS) *alter* the system — easier to *detect* (something changed) but harder to *prevent*. The two demand different defensive postures.

---

### Interview Questions — Security goals

#### Easy

**Q. What is the CIA triad?**
*Difficulty: Easy · ~1 min*

- *Answer:* **Confidentiality** (only authorized parties can read data — via encryption), **Integrity** (data isn't tampered with undetected — via hashing/MACs/signatures), and **Availability** (the service is accessible when needed — via redundancy/DDoS mitigation). Often extended with authentication, authorization, and non-repudiation.

#### Medium

**Q. Does encryption provide integrity? Explain.**
*Difficulty: Medium · ~3 min*

- *Technical:* **No** — encryption provides *confidentiality* (hiding the data), not *integrity* (detecting tampering). An attacker who cannot read encrypted ciphertext can still **modify** it; in some modes (e.g., stream ciphers, or CBC without a MAC) the attacker can even make *predictable* changes to the decrypted plaintext by flipping ciphertext bits (a "bit-flipping attack"), without ever knowing the contents. The receiver would decrypt the tampered ciphertext into corrupted (possibly attacker-controlled) plaintext with no indication anything was wrong. Integrity requires a separate mechanism — a **MAC (Message Authentication Code)** or **digital signature** computed over the data — that lets the receiver verify the data wasn't altered. This is exactly why modern protocols use **authenticated encryption (AEAD)** like AES-GCM, which combines encryption and integrity in one primitive. Treating "encrypted" as "secure and tamper-proof" is a foundational error.

---

# 69. Cryptography Basics

## 69.1 Symmetric (secret-key) cryptography

The **same secret key** encrypts and decrypts. Both parties must share it in advance.

- *Examples:* **AES** (Advanced Encryption Standard — 128/192/256-bit, the modern standard), DES (56-bit, **broken** — too short), 3DES (legacy), ChaCha20 (stream cipher, fast in software).
- *Strengths:* **fast** (efficient in hardware and software, suitable for bulk data), strong with adequate key length.
- *Fatal weakness:* the **key distribution problem** — how do two parties who've never met *agree on a shared secret key* over an insecure channel without an eavesdropper learning it? You can't just send the key in the clear. For *n* parties to all communicate pairwise, you'd need `n(n−1)/2` keys (the mesh explosion again, Part 1). This problem is *the* reason asymmetric cryptography was invented.

## 69.2 Asymmetric (public-key) cryptography

Each party has a **key pair**: a **public key** (shared freely) and a **private key** (kept secret), mathematically linked so that what one encrypts, only the other can decrypt. This linkage solves key distribution.

- *Examples:* **RSA** (security from the hardness of factoring the product of two large primes), **ECC** (Elliptic Curve Cryptography — same security as RSA with much smaller keys, so faster/lighter — preferred on mobile/IoT), **Diffie-Hellman** (key exchange, §69.4).
- *The two fundamental operations* (this is the crux — memorize it):
  - **Encrypt with the recipient's *public* key → only the recipient's *private* key can decrypt** ⟹ **confidentiality** (anyone can send you a secret only you can read).
  - **Sign with your *private* key → anyone can verify with your *public* key** ⟹ **authentication, integrity, non-repudiation** (only you could have produced it).
- *Fatal weakness:* **slow** — asymmetric operations are computationally expensive (orders of magnitude slower than symmetric), impractical for bulk data.

> **The synthesis — hybrid cryptography (the single most important idea in this part):** symmetric is *fast but can't distribute keys*; asymmetric *distributes keys but is slow*. So real systems use **both**: use slow **asymmetric** crypto *once* to securely agree on a **symmetric session key**, then use fast **symmetric** crypto (AES) for all the actual bulk data. You get asymmetric's key-distribution magic and symmetric's speed. **This is exactly what TLS does** (§70) — and recognizing it is what turns the TLS handshake from memorization into understanding.

## 69.3 Hashing and integrity

A **cryptographic hash function** maps any input to a **fixed-size output** (digest) and is **one-way** (you can't reverse it). Used for integrity, password storage, and signatures.

- *Examples:* **SHA-256, SHA-3** (secure); MD5 and SHA-1 (**broken** — collisions found, do not use).
- *Required properties:*
  - **Deterministic** — same input always gives same output.
  - **Preimage resistance** — given a hash, you can't find an input producing it (one-way).
  - **Collision resistance** — you can't find two different inputs with the same hash.
  - **Avalanche effect** — a tiny input change (one bit) drastically changes the output.
- *Integrity use:* send data + its hash; the receiver re-hashes and compares. But a plain hash alone is weak against active attackers (who can change *both* data and hash) — so we use:
  - **MAC / HMAC** — a hash keyed with a shared secret. Provides **integrity + authentication** (only someone with the key could compute it). Symmetric.
  - **Digital signature** — a hash encrypted with the sender's *private* key. Provides **integrity + authentication + non-repudiation**. Asymmetric.

## 69.4 Diffie-Hellman key exchange — agreeing on a secret in the open

**Diffie-Hellman (DH)** lets two parties establish a **shared secret over an insecure channel** without ever transmitting the secret — the elegant solution to key distribution. It relies on the **discrete logarithm problem** being hard (easy to compute `g^a mod p`, infeasible to recover `a` from it).

> **The protocol:**
> 1. Public, agreed: a large prime `p` and a generator `g`.
> 2. Alice picks a secret `a`, sends `A = gᵃ mod p`.
> 3. Bob picks a secret `b`, sends `B = gᵇ mod p`.
> 4. Alice computes `Bᵃ mod p = g^(ab) mod p`; Bob computes `Aᵇ mod p = g^(ab) mod p`. **They now share `g^(ab) mod p`** — and never sent it.
>
> An eavesdropper sees `g, p, A, B` but **cannot compute `g^(ab)`** without solving the discrete log to recover `a` or `b` — infeasible for large `p`.
>
> **Worked example** (small numbers for clarity; real DH uses 2048+-bit primes): `p = 23`, `g = 5`.
> - Alice's secret `a = 6` → `A = 5⁶ mod 23 = 8`.
> - Bob's secret `b = 15` → `B = 5¹⁵ mod 23 = 19`.
> - Alice: `Bᵃ = 19⁶ mod 23 = 2`. Bob: `Aᵇ = 8¹⁵ mod 23 = 2`. **Shared secret = 2.** ✓
>
> **The catch:** plain DH is vulnerable to **man-in-the-middle** — an attacker can do separate DH exchanges with each party (Alice↔Attacker↔Bob), since DH alone provides *no authentication*. So DH must be combined with authentication (certificates/signatures) — which is exactly how TLS uses it. The huge benefit of DH (specifically *ephemeral* DH): **forward secrecy** — even if the server's long-term private key is later stolen, past sessions stay secure because their keys were derived from ephemeral DH secrets that no longer exist.

## 69.5 Symmetric vs asymmetric

| Property | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret | Public + private pair |
| Speed | **Fast** | Slow |
| Key distribution | **Hard problem** | Solved (public key is public) |
| Use | Bulk data encryption | Key exchange, signatures |
| Examples | AES, ChaCha20 | RSA, ECC, Diffie-Hellman |
| Scaling | `n(n−1)/2` keys | `n` key pairs |

---

### Interview Questions — Cryptography

#### Easy

**Q. What is the key distribution problem, and how does asymmetric cryptography solve it?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* In symmetric cryptography both parties need the *same* secret key, but exchanging it securely over an insecure channel (without an eavesdropper getting it) is hard — that's the key distribution problem. Asymmetric crypto solves it with a public/private key pair: you can publish your public key openly, and anyone can encrypt to you with it, but only your private key (never shared) can decrypt. No secret ever needs to be transmitted.

**Q. Name the two fundamental asymmetric operations and what each provides.**
*Difficulty: Easy · ~1.5 min*

- *Answer:* (1) **Encrypt with the recipient's public key** → only their private key decrypts → **confidentiality**. (2) **Sign with your private key** → anyone verifies with your public key → **authentication, integrity, and non-repudiation**.

#### Medium

**Q. Why do secure systems use hybrid cryptography rather than pure asymmetric encryption?**
*Difficulty: Medium · ~3 min*

- *Technical:* Asymmetric cryptography elegantly solves key distribution (public keys can be shared openly), but it is **computationally expensive** — orders of magnitude slower than symmetric — so encrypting megabytes or gigabytes of data with it would be impractically slow. Symmetric cryptography (AES) is **fast** but can't solve key distribution on its own. **Hybrid cryptography combines their strengths**: use the slow asymmetric operation *just once* at the start to securely establish (or exchange) a **symmetric session key**, then use that fast symmetric key for all the bulk data encryption. You get asymmetric's secure key distribution *and* symmetric's speed. This is precisely how TLS/HTTPS works: the handshake uses asymmetric crypto (RSA or Diffie-Hellman) to agree on a session key, then the rest of the connection uses symmetric AES — making secure web browsing both safe and fast.

#### Hard

**Q. Explain Diffie-Hellman key exchange, why an eavesdropper can't recover the shared secret, and its vulnerability.**
*Difficulty: Hard · ~5 min*

- *Technical:* DH lets two parties derive a shared secret over a public channel. Both agree on a public prime `p` and generator `g`. Alice chooses a private `a` and sends `A = gᵃ mod p`; Bob chooses private `b` and sends `B = gᵇ mod p`. Alice computes `Bᵃ mod p = g^(ab) mod p`; Bob computes `Aᵇ mod p = g^(ab) mod p` — both arrive at the **same value `g^(ab) mod p`** without ever transmitting it. **Why the eavesdropper fails:** an attacker observes `g`, `p`, `A`, and `B`, but to compute `g^(ab)` they'd need either `a` or `b`, which requires solving the **discrete logarithm problem** — recovering the exponent from `gᵃ mod p` — which is computationally infeasible for sufficiently large `p` (2048+ bits). Modular exponentiation is easy forward, infeasible to reverse — a one-way trapdoor. **The vulnerability:** DH by itself provides **no authentication**, so it's defeated by a **man-in-the-middle**: an attacker performs a *separate* DH exchange with each party (Alice↔Attacker and Attacker↔Bob), so each thinks they share a secret with the other but actually shares one with the attacker, who decrypts, reads/modifies, and re-encrypts everything. The fix is to **authenticate** the exchange — bind the DH values to verified identities using certificates/digital signatures (as TLS does). A major *benefit* of *ephemeral* DH (new random `a`,`b` per session) is **forward secrecy**: even if the server's long-term private key is later compromised, past session keys can't be reconstructed because the ephemeral secrets are gone — which is why modern TLS 1.3 mandates ephemeral DH.

---

# 70. SSL / TLS

## 70.1 What TLS is and where it sits

**TLS (Transport Layer Security)** is the protocol that secures most Internet traffic — it's what the "S" in HTTPS means (Part 8, §58). **SSL (Secure Sockets Layer)** is its predecessor; all SSL versions and TLS 1.0/1.1 are now **deprecated** (insecure), leaving **TLS 1.2 and TLS 1.3** in use. People still say "SSL" colloquially, but they mean TLS.

TLS sits **between the transport layer (TCP) and the application layer (HTTP)** — it secures the byte stream TCP provides, transparently to the application above. It delivers the **CIA triad**: confidentiality (encryption), integrity (MAC/AEAD), and authentication (certificates).

## 70.2 The TLS handshake — hybrid crypto in action (deferred from Part 8)

This is the centerpiece, and it's just §69's hybrid-crypto pattern made concrete. The goal of the handshake: **authenticate the server and agree on a symmetric session key**, after which fast symmetric encryption carries the data.

> **TLS 1.2 handshake (the classic, exam-standard flow):**
> 1. **ClientHello** — client → server: supported TLS versions, list of **cipher suites**, and a random number (`client_random`).
> 2. **ServerHello + Certificate** — server → client: chosen cipher suite, its random (`server_random`), and its **digital certificate** (containing its public key, signed by a **CA**).
> 3. **Certificate verification** — the client validates the certificate: checks the CA signature chains to a trusted root, the domain matches, and it's not expired/revoked (§70.3). This **authenticates the server** (Part 8's "how do you trust bank.com" answer).
> 4. **Key exchange** — the client generates a **pre-master secret**, encrypts it with the **server's public key** (from the certificate), and sends it (**ClientKeyExchange**). Only the server, with its private key, can decrypt it. *(In modern/forward-secret variants, an ephemeral Diffie-Hellman exchange is used here instead — §69.4.)*
> 5. **Session key derivation** — both sides independently derive the **symmetric session keys** from the pre-master secret + client_random + server_random. They now share a secret AES key, established without an eavesdropper learning it.
> 6. **ChangeCipherSpec + Finished** — both switch to symmetric encryption and send a Finished message (encrypted, verifying the handshake wasn't tampered with).
> 7. **Encrypted application data** — all subsequent traffic is encrypted with the fast **symmetric session key**.
>
> ```
> Client                                            Server
>   │ ── ClientHello (versions, ciphers, random) ──►  │
>   │ ◄── ServerHello (cipher, random) + Certificate  │
>   │  (client verifies cert against trusted CA)       │
>   │ ── ClientKeyExchange (pre-master, encrypted     │
>   │     with server's public key) ────────────────► │
>   │  (both derive symmetric session key)             │
>   │ ── ChangeCipherSpec + Finished ───────────────► │
>   │ ◄── ChangeCipherSpec + Finished ─────────────── │
>   │ ══════ encrypted application data (AES) ═══════ │
> ```
>
> **The whole handshake is hybrid crypto:** asymmetric (RSA/DH) authenticates the server and establishes the session key *once*; symmetric (AES) encrypts everything after — exactly §69.2's synthesis.

## 70.3 Certificates, CAs, and the chain of trust

The server's identity is proven by a **digital certificate** binding its domain to its public key, **signed by a Certificate Authority (CA)**. Your browser/OS ships with a list of trusted **root CAs**. Verification walks a **chain of trust**: server cert ← signed by intermediate CA ← signed by root CA (trusted). If the chain validates and the domain matches, the server is authenticated. The system's weakness is CA trust — a compromised or malicious CA can issue fraudulent certificates, which is why **Certificate Transparency** (public logs of all issued certs) exists.

## 70.4 TLS 1.3 — what changed and why

TLS 1.3 (2018) is a major cleanup:
- **1-RTT handshake** (down from TLS 1.2's 2 round trips) — faster connection setup; **0-RTT** for resumed connections.
- **Forward secrecy mandatory** — only ephemeral Diffie-Hellman key exchange is allowed (no more RSA key transport), so past sessions survive a future key compromise (§69.4).
- **Removed weak/legacy ciphers** (no more RC4, MD5, static RSA, etc.) — smaller, safer cipher menu.
- Combined with QUIC (Part 7), the TLS handshake folds into the transport handshake for even faster setup — which is why HTTP/3 connections establish so quickly.

## 70.5 SSL vs TLS

| Property | SSL (1.0–3.0) | TLS (1.2 / 1.3) |
|---|---|---|
| Status | **Deprecated/broken** | Current standard |
| Security | Vulnerable (POODLE, etc.) | Strong |
| Handshake | Slower | TLS 1.3: 1-RTT (or 0-RTT) |
| Forward secrecy | Optional/no | TLS 1.3: **mandatory** |
| Ciphers | Includes weak ones | Modern AEAD only (1.3) |

---

### Interview Questions — TLS

#### Easy

**Q. Where does TLS sit in the stack and what does it provide?**
*Difficulty: Easy · ~1 min*

- *Answer:* TLS sits between the **transport layer (TCP)** and the **application layer (HTTP)**, securing the byte stream transparently to the application. It provides **confidentiality** (encryption), **integrity** (MAC/AEAD), and **authentication** (server identity via certificates) — the CIA triad. HTTPS is HTTP over TLS.

#### Medium

**Q. Walk through the TLS handshake and identify where asymmetric and symmetric cryptography are each used.**
*Difficulty: Medium · ~4 min*

- *Technical:* The client sends **ClientHello** (supported ciphers + random); the server responds with **ServerHello** (chosen cipher + random) and its **certificate** containing its public key. The client **verifies the certificate** against trusted CAs (authenticating the server), then generates a **pre-master secret** and sends it encrypted with the **server's public key** — so only the server can decrypt it (*this step uses **asymmetric** cryptography*; modern TLS uses ephemeral Diffie-Hellman here instead for forward secrecy). Both sides then derive the same **symmetric session key** from the pre-master secret and the two randoms. They exchange **Finished** messages to confirm the handshake's integrity, and all subsequent application data is encrypted with the fast **symmetric** session key (*this is where **symmetric** crypto takes over*). So: asymmetric crypto is used *once* to authenticate the server and securely establish the session key; symmetric crypto encrypts all the bulk data afterward — the hybrid pattern that makes HTTPS both secure and fast.

#### Hard

**Q. What is forward secrecy, why does TLS 1.3 mandate it, and what does it protect against?**
*Difficulty: Hard · ~5 min*

- *Technical:* **Forward secrecy (perfect forward secrecy, PFS)** is the property that compromising a server's **long-term private key** does *not* compromise **past session keys** — previously recorded encrypted traffic stays secure even after the long-term key is stolen. **The threat it addresses:** in older TLS using **RSA key transport**, the client encrypted the pre-master secret with the server's long-term public key. An attacker could **record encrypted sessions today** and, if they *ever* obtain the server's private key in the future (via theft, court order, or eventual cryptanalysis), **decrypt all those recorded past sessions retroactively** — because the session keys were derivable from the long-term key. This is the "harvest now, decrypt later" attack. **How forward secrecy fixes it:** session keys are derived from **ephemeral Diffie-Hellman** — fresh random values (`a`, `b` in §69.4) generated *per session* and **discarded immediately after**. The long-term private key is used only to *authenticate* the exchange (sign the DH values), not to *derive* the session key. So even with the long-term key, an attacker can't reconstruct a past session's key, because the ephemeral secrets that produced it no longer exist anywhere. **TLS 1.3 mandates it** (removing RSA key transport entirely, allowing only ephemeral DH) because recording-for-later-decryption is a realistic threat — especially against nation-state adversaries and given the looming risk of quantum computers breaking today's asymmetric crypto. Forward secrecy ensures that a single future key compromise can't unravel years of past communications, which is why it's now non-negotiable.

---

# 71. Firewalls

## 71.1 The idea

A **firewall** controls traffic between networks (typically between a trusted internal network and the untrusted Internet), allowing or blocking packets according to a **rule set (policy)**. The guiding principle is usually **default deny** — block everything except explicitly permitted traffic (far safer than default-allow, which requires anticipating every threat).

## 71.2 Types, by depth of inspection

- **Packet-filtering (stateless):** examines each packet's headers in isolation — source/destination IP, port, protocol — against rules. **Fast and simple**, but has **no memory of context**: it can't tell whether an inbound packet is part of a connection the inside initiated or an unsolicited attack. To allow return traffic it must open ports broadly, weakening security.
- **Stateful inspection:** **tracks the state of connections** (a connection table, like TCP's). It remembers that an inside host initiated a connection and automatically allows the corresponding **return traffic**, while blocking unsolicited inbound packets. Much more secure than stateless and the modern baseline. (Note: this is *the same statefulness* as NAT — Part 6 — and they often coexist.)
- **Application-layer (proxy) firewall:** inspects the actual **Layer-7 content** (HTTP requests, etc.), can understand and filter by application semantics (block specific URLs, detect malformed requests), and terminates connections on behalf of clients (proxying). Most thorough but slowest.
- **Next-Generation Firewall (NGFW):** combines stateful filtering with **deep packet inspection**, integrated **IPS**, application awareness, and threat intelligence — the modern enterprise standard.

## 71.3 Stateless vs stateful

| Property | Stateless (packet filter) | Stateful inspection |
|---|---|---|
| Inspects | Each packet's headers alone | Connection state + headers |
| Return traffic | Must open ports broadly | Auto-allows established connections |
| Speed | Fastest | Slightly slower |
| Security | Weaker (no context) | Stronger (context-aware) |
| Memory | None | Connection table |

A **DMZ (Demilitarized Zone)** is a common firewall architecture: a semi-trusted subnet (between two firewalls, or on a separate firewall interface) that hosts public-facing servers (web, mail), isolating them so that if they're compromised, the attacker still can't directly reach the internal network.

---

### Interview Questions — Firewalls

#### Easy

**Q. What is the difference between a stateless and a stateful firewall?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* A **stateless** (packet-filtering) firewall examines each packet's headers in isolation against rules, with no memory of connections. A **stateful** firewall tracks the state of active connections, so it can automatically allow legitimate return traffic for connections the inside initiated while blocking unsolicited inbound packets — making it more secure and context-aware. Stateless is faster; stateful is the modern standard.

#### Medium

**Q. Why is "default deny" the recommended firewall policy?**
*Difficulty: Medium · ~3 min*

- *Technical:* **Default deny** (block everything, then explicitly permit only what's needed) is far safer than **default allow** (permit everything, then block known-bad) because of the asymmetry of knowledge. With default-allow, you must anticipate and enumerate *every possible* threat — an impossible task, since new attacks, ports, and protocols appear constantly, and a single overlooked case leaves a hole. With default-deny, the *unknown* is blocked by default; you only open specific, understood, necessary paths, so anything you didn't explicitly consider (including future/novel attacks) is automatically denied. It follows the security principle of **least privilege** — grant only the minimum access required — and fails *safe* (an oversight results in something being *blocked*, which is noticed and fixed, rather than something being *exposed*, which may go unnoticed until exploited). The cost is administrative (you must enumerate legitimate traffic), but the security gain is decisive.

---

# 72. IDS and IPS

## 72.1 Detection vs prevention

- **IDS (Intrusion Detection System):** **monitors** traffic for malicious activity and **alerts** administrators — it's **passive** and typically sits **out-of-band** (receives a copy of traffic). It *detects and reports* but does not block.
- **IPS (Intrusion Prevention System):** monitors **and actively blocks** detected threats — it's **active** and sits **in-line** (traffic flows *through* it, so it can drop malicious packets in real time).

The trade-off: an **IPS can stop attacks** but, being in-line, can cause **latency** and — critically — a **false positive** (mistaking legitimate traffic for an attack) **blocks real traffic**, potentially causing self-inflicted outages. An **IDS** can't be tricked into blocking good traffic (it only alerts), but it can't *stop* an attack in progress — by the time a human reacts, damage may be done.

## 72.2 Detection methods

- **Signature-based:** matches traffic against a database of known attack **signatures** (patterns). Accurate for *known* threats, low false positives, but **blind to novel/zero-day attacks** (no signature yet) — like antivirus matching known malware.
- **Anomaly-based:** builds a **baseline** of normal behavior and flags **deviations**. Can catch *novel* attacks (anything abnormal), but suffers **more false positives** (legitimate but unusual activity looks anomalous) and requires careful tuning of "normal."

Also classified by scope: **NIDS/NIPS** (network-based — monitor network segments) vs **HIDS/HIPS** (host-based — monitor a single machine's activity, files, logs).

## 72.3 Firewall vs IDS vs IPS

| Property | Firewall | IDS | IPS |
|---|---|---|---|
| Primary action | Allow/block by rules | **Detect + alert** | **Detect + block** |
| Position | In-line (gateway) | Out-of-band (passive copy) | In-line (active) |
| Decision basis | Rules (IP/port/state) | Signatures/anomalies | Signatures/anomalies |
| Stops attacks? | Blocks per policy | No (alerts only) | Yes (drops) |
| False-positive risk | Blocks legit if rule wrong | Just a noisy alert | **Blocks legit traffic** |
| Analogy | Locked door (who may enter) | Security camera (watches, alerts) | Security guard (watches *and* stops) |

> **The classic analogy (worth memorizing):** a **firewall** is a locked door with a guest list (rules) deciding who enters; an **IDS** is a **security camera** that watches and *alerts* but doesn't intervene; an **IPS** is a **security guard** that watches *and physically stops* intruders. They're complementary, not alternatives — defense in depth uses all three.

---

### Interview Questions — IDS/IPS

#### Easy

**Q. What is the core difference between an IDS and an IPS?**
*Difficulty: Easy · ~1 min*

- *Answer:* An **IDS** detects malicious activity and **alerts** (passive, out-of-band — it only watches and reports). An **IPS** detects **and actively blocks** threats (in-line — traffic passes through it, so it can drop malicious packets in real time). IDS = camera (alerts); IPS = guard (stops).

#### Medium

**Q. Compare signature-based and anomaly-based detection, including a weakness of each.**
*Difficulty: Medium · ~3 min*

- *Technical:* **Signature-based** detection matches traffic against a database of known attack patterns. *Strength:* accurate and low false-positive for known threats. *Weakness:* **blind to novel/zero-day attacks** — anything without an existing signature passes undetected, so the database must be constantly updated and there's always a window before a new attack has a signature. **Anomaly-based** detection learns a baseline of "normal" behavior and flags deviations. *Strength:* can catch **previously-unknown attacks** (anything abnormal triggers it), valuable against zero-days. *Weakness:* **high false-positive rate** — legitimate-but-unusual activity (a backup job, a traffic spike, new software) looks anomalous and generates false alarms, requiring careful baseline tuning and creating alert fatigue. In practice, systems combine both: signatures for efficient known-threat detection plus anomaly detection as a safety net for novel threats — accepting the tuning burden for broader coverage.

---

# 73. VPN and IPsec

## 73.1 What a VPN is (mechanism, completing Part 4)

Part 4 introduced the VPN abstractly as an *encrypted overlay* creating a private link across a public network. The mechanism is **tunneling + encryption**: a VPN **encapsulates** (wraps) and **encrypts** your packets inside ordinary packets that traverse the public Internet, creating a secure "tunnel." To everyone in between, your traffic is opaque ciphertext inside a normal-looking packet; at the tunnel endpoints it's decrypted and forwarded into the private network.

Two deployment models:
- **Site-to-site VPN:** connects two whole networks (e.g., two office locations) over the Internet, so they function as one private network — replacing expensive dedicated leased lines.
- **Remote-access VPN:** lets an individual (an employee at home) securely join the corporate network from anywhere, as if physically present.

## 73.2 VPN protocols

- **IPsec** — the standard for network-layer VPNs (§73.3).
- **TLS/SSL VPN** (e.g., OpenVPN) — uses TLS (§70) for the tunnel; works over standard ports, easy through firewalls/NAT.
- **WireGuard** — modern, lean, fast, simpler codebase; increasingly popular.
- **L2TP/IPsec, PPTP** — legacy; **PPTP is insecure** (broken) and should not be used.

## 73.3 IPsec — the details

**IPsec** secures IP traffic at the network layer (Part 4) with two protocols and two modes:

**Two protocols:**
- **AH (Authentication Header):** provides **integrity and authentication** (the packet wasn't altered and came from the claimed source) — but **no encryption** (no confidentiality). Rarely used alone now.
- **ESP (Encapsulating Security Payload):** provides **encryption (confidentiality)** plus integrity/authentication — the commonly-used one (you usually want confidentiality).

**Two modes:**
- **Transport mode:** encrypts only the **payload** of the IP packet (the original IP header stays visible). Used for **host-to-host** communication.
- **Tunnel mode:** encrypts the **entire original IP packet** and wraps it in a **new IP header**. Used for **site-to-site VPNs** (gateway-to-gateway) — the original addresses are hidden inside the encrypted payload, and the new header routes between the VPN gateways.

```
Original packet:        [ IP hdr | TCP | data ]

ESP Transport mode:     [ IP hdr | ESP | TCP | data | ESP-trailer ]   ← payload encrypted
                                       └──── encrypted ────┘

ESP Tunnel mode:  [ NEW IP hdr | ESP | IP hdr | TCP | data | ESP-trailer ]
                                      └──── all encrypted ──────┘       ← whole original packet hidden
```

---

### Interview Questions — VPN

#### Easy

**Q. How does a VPN create a "private" network over the public Internet?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* By **tunneling and encryption**: the VPN encapsulates your packets inside ordinary Internet packets and encrypts them, so they traverse the public network as opaque ciphertext. Only the tunnel endpoints (with the keys) can decrypt and read them. This gives the privacy and addressing of a dedicated private link without paying for private physical infrastructure.

#### Medium

**Q. Explain IPsec transport mode vs tunnel mode and when each is used.**
*Difficulty: Medium · ~3 min*

- *Technical:* **Transport mode** encrypts/protects only the **payload** of the original IP packet, leaving the original IP header intact and visible. It's used for **end-to-end (host-to-host)** communication where the two communicating machines themselves run IPsec — the routing headers don't need hiding because the endpoints are the real source/destination. **Tunnel mode** encrypts the **entire original IP packet** (header included) and encapsulates it inside a **new IP packet with a new header**. It's used for **site-to-site VPNs (gateway-to-gateway)**: the VPN gateways at each site are the tunnel endpoints, the new outer header routes the packet between gateways across the Internet, and the original packet — including its internal private addresses — is completely hidden inside the encrypted payload. So: transport mode for two hosts talking directly (lighter, header exposed); tunnel mode for connecting whole networks through gateways (heavier, original packet fully concealed, which also hides the internal topology). Tunnel mode + ESP is the typical site-to-site VPN configuration.

---

# 74. Wireless Security

## 74.1 Why wireless needs special attention

Wired networks have physical security — you must plug in. **Wireless broadcasts into open space**, so *anyone in range can receive the signal* (Part 3). Encryption isn't optional for Wi-Fi; it's the only thing standing between your traffic and any nearby attacker. The history of Wi-Fi security is a cautionary tale of repeated breaks and fixes.

## 74.2 The WEP → WPA3 evolution

- **WEP (Wired Equivalent Privacy):** the original (1997). **Completely broken.** It used the RC4 cipher with a fatally small/reused **initialization vector (IV)**, allowing attackers to recover the key by capturing enough traffic — in *minutes*. Its name's promise ("equivalent to wired") was never true. **Never use WEP.**
- **WPA (Wi-Fi Protected Access):** an *interim* fix (2003) using **TKIP** to patch WEP's flaws without new hardware. Better, but TKIP was itself eventually weakened. A stopgap.
- **WPA2 (2004):** replaced TKIP with **AES-CCMP** (real, strong AES-based encryption). The long-standing standard for ~15 years and still widely secure — though vulnerable to the **KRACK** attack (2017, a flaw in the 4-way handshake key reinstallation, since patched) and to **offline dictionary attacks** on weak pre-shared keys.
- **WPA3 (2018):** the current standard. Replaces the WPA2 pre-shared-key handshake with **SAE (Simultaneous Authentication of Equals)**, which resists offline dictionary attacks (an attacker can't capture the handshake and brute-force the password offline) and provides **forward secrecy** (§69.4) — each session's key is independent, so cracking one doesn't expose others or past traffic.

## 74.3 Authentication models

- **Personal (PSK / pre-shared key):** everyone uses one shared password (home/small office). Simple but the password is shared, and WPA2-PSK is vulnerable to offline cracking if weak.
- **Enterprise (802.1X / EAP with RADIUS):** each user authenticates individually against a central **RADIUS** server (often with credentials or certificates). Stronger, individually revocable, and auditable — used in organizations.

## 74.4 Common wireless attacks

- **Evil twin:** a rogue access point impersonating a legitimate one (same SSID) to lure victims and intercept traffic (MITM).
- **Deauthentication attack:** forging deauth frames to forcibly disconnect clients (a DoS, and a setup for capturing handshakes or forcing reconnection to an evil twin). Exploits that management frames were historically unauthenticated (WPA3 / 802.11w add Protected Management Frames).
- **KRACK:** the WPA2 handshake vulnerability mentioned above.

## 74.5 WEP vs WPA vs WPA2 vs WPA3

| | WEP | WPA | WPA2 | WPA3 |
|---|---|---|---|---|
| Year | 1997 | 2003 | 2004 | 2018 |
| Cipher | RC4 (weak IV) | TKIP | **AES-CCMP** | AES (+ SAE handshake) |
| Status | **Broken** | Weak/interim | Strong (KRACK-patched) | **Current/strongest** |
| Forward secrecy | No | No | No | **Yes** |
| Offline dict. attack | Trivial | Possible | Possible (weak PSK) | **Resisted (SAE)** |

---

### Interview Questions — Wireless Security

#### Easy

**Q. Why should WEP never be used?**
*Difficulty: Easy · ~1 min*

- *Answer:* WEP is completely broken. It uses the RC4 cipher with a small, reused initialization vector, which lets an attacker who captures enough traffic recover the encryption key within minutes. Despite its name promising "wired equivalent privacy," it provides essentially no real security. Use WPA2 or WPA3 instead.

#### Medium

**Q. What does WPA3 improve over WPA2?**
*Difficulty: Medium · ~3 min*

- *Technical:* WPA3's headline improvement is replacing WPA2's pre-shared-key handshake with **SAE (Simultaneous Authentication of Equals)**, a password-authenticated key exchange. This fixes WPA2's two main weaknesses: (1) **Offline dictionary attacks** — under WPA2-PSK, an attacker could capture the 4-way handshake and then **brute-force the password offline** at leisure; SAE makes this infeasible because the protocol doesn't expose data that allows offline guessing — an attacker must interact with the network for *each* guess (online, rate-limitable). (2) **No forward secrecy** — WPA2 session keys derive from the static PSK, so cracking the password retroactively decrypts all captured past traffic; SAE provides **forward secrecy**, deriving independent ephemeral session keys, so compromising the password (or one session) doesn't expose past or other sessions. WPA3 also mandates **Protected Management Frames** (mitigating deauthentication attacks) and patches the class of issues that enabled KRACK. The net effect: even with a weak password, WPA3 is dramatically harder to attack than WPA2.

#### Hard

**Q. Explain the security risk that wireless inherently has over wired networks, and how the layered defenses (encryption, authentication, management-frame protection) each address a different part of it.**
*Difficulty: Hard · ~5 min*

- *Technical:* The inherent risk is that **wireless is a broadcast medium in open space** — unlike wired networks where an attacker needs physical access to a port, *anyone within radio range* can passively receive every frame and actively inject their own. This exposes three distinct attack surfaces, each addressed by a different defense: (1) **Eavesdropping (confidentiality)** — since anyone can capture frames, the *content* must be encrypted; **WPA2/WPA3 encryption (AES)** ensures captured traffic is unreadable ciphertext, neutralizing passive sniffing. But encryption alone isn't enough because — (2) **Unauthorized access / weak credentials (authentication)** — if the attacker can obtain the key (e.g., by cracking a weak PSK offline from a captured handshake), encryption is moot; **WPA3's SAE** prevents offline password cracking and provides forward secrecy, and **enterprise 802.1X/EAP** gives per-user authentication so there's no shared password to crack. Yet even with strong encryption and authentication — (3) **Management-frame attacks (availability/MITM)** — historically the *control/management* frames (association, deauthentication) were **unencrypted and unauthenticated**, so an attacker could forge **deauth frames** to forcibly disconnect clients (DoS) or push them onto an **evil-twin** rogue AP for MITM, *without* needing the data encryption key at all; **Protected Management Frames (802.11w, mandatory in WPA3)** authenticate these frames, closing that gap. The layered lesson: securing wireless requires defending *each* surface the open medium exposes — encrypt the data (confidentiality), strongly authenticate access (prevent key compromise), *and* protect the control plane (prevent forced disconnection/redirection) — because an attacker only needs *one* unguarded surface, and the broadcast nature means they always have the opportunity to try.

---

# Part 9 Numericals & Worked Examples

### N1. Diffie-Hellman shared secret
*p = 23, g = 5, Alice's secret a = 6, Bob's secret b = 15. Find both public values and the shared secret.*
- `A = 5⁶ mod 23 = 8`. `B = 5¹⁵ mod 23 = 19`.
- Shared = `Bᵃ mod 23 = 19⁶ mod 23 = 2` = `Aᵇ mod 23 = 8¹⁵ mod 23 = 2`. **Shared secret = 2.** ✓

### N2. Diffie-Hellman (compute)
*p = 11, g = 2, a = 4, b = 3. Find shared secret.*
- `A = 2⁴ mod 11 = 16 mod 11 = 5`. `B = 2³ mod 11 = 8`.
- Shared = `Bᵃ = 8⁴ mod 11`. `8² = 64 mod 11 = 9`; `8⁴ = 9² = 81 mod 11 = 4`. Check `Aᵇ = 5³ = 125 mod 11 = 4`. **Shared = 4.** ✓

### N3. Symmetric key scaling
*100 users want pairwise secure communication. How many keys with symmetric vs asymmetric crypto?*
- Symmetric: `n(n−1)/2 = 100×99/2 = 4950` distinct shared keys. Asymmetric: `n = 100` key pairs (each publishes one public key). This key-scaling gulf is a major reason public-key crypto matters.

### N4. RSA conceptual
*Why is RSA secure, and what would break it?*
- RSA's security rests on the **difficulty of factoring** the product `n = p·q` of two large primes. The public key uses `n`; recovering the private key requires factoring `n` into `p` and `q`, infeasible for large `n` (2048+ bits) classically. **What breaks it:** a sufficiently large quantum computer running **Shor's algorithm** factors efficiently — motivating post-quantum cryptography.

---

# Part 9 Cheat Sheet

## Crypto essentials
- **CIA:** Confidentiality (encrypt), Integrity (hash/MAC/signature), Availability (redundancy). + Authentication, Non-repudiation.
- **Symmetric** (AES): one key, fast, key-distribution problem. **Asymmetric** (RSA/ECC/DH): key pair, slow, solves distribution.
- **Encrypt with recipient's *public* key** → confidentiality. **Sign with your *private* key** → authentication + integrity + non-repudiation.
- **Hybrid crypto:** asymmetric to exchange a symmetric key, then symmetric for bulk. (= TLS.)
- **Hash:** one-way, fixed-size, collision-resistant (SHA-256 good; MD5/SHA-1 broken). **HMAC** = keyed hash. **Digital signature** = hash encrypted with private key.
- **Diffie-Hellman:** `A=gᵃ, B=gᵇ`, shared = `g^(ab) mod p`; secure via discrete-log hardness; needs authentication (MITM); ephemeral DH → forward secrecy.

## TLS
- Sits between TCP and HTTP. Handshake = **hybrid crypto**: cert (authenticate) + asymmetric (establish session key) → symmetric AES (bulk).
- TLS 1.3: 1-RTT, **mandatory forward secrecy** (ephemeral DH only), weak ciphers removed. CA chain of trust.

## Defenses
- **Firewall:** allow/block by rules; **default deny**. Stateless (headers) vs **stateful** (connection-aware). DMZ for public servers.
- **IDS** = detect + alert (passive, camera). **IPS** = detect + block (in-line, guard). Signature (known) vs anomaly (novel, false positives).
- **VPN:** tunnel + encrypt over public net. **IPsec:** AH (auth only) / **ESP** (encrypt+auth); transport mode (payload, host-to-host) / **tunnel mode** (whole packet, site-to-site).
- **Wireless:** WEP (broken) → WPA (TKIP) → WPA2 (AES-CCMP) → **WPA3 (SAE, forward secrecy)**. Personal (PSK) vs Enterprise (802.1X/RADIUS).

## Facts students forget
- Encryption ≠ integrity (need a MAC). Use **AEAD** (AES-GCM) for both.
- DH alone has **no authentication** → MITM; must combine with certificates.
- **Forward secrecy** = past sessions safe even if long-term key is later stolen (ephemeral DH).
- IPS false positive **blocks legitimate traffic**; IDS only alerts.
- ESP encrypts; AH authenticates only. Tunnel mode hides the original IP header.
- WPA3's **SAE** resists *offline* password cracking (WPA2-PSK's big weakness).

---

# Part 9 Further Reading

**Textbooks**
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 8 (network security: cryptography, TLS, IPsec, firewalls).
- Kurose & Ross — Ch. 8 (security) — excellent on the crypto-to-protocol build-up and TLS.
- Stallings, *Cryptography and Network Security* — the deep reference for the cryptographic algorithms and protocols.
- Ferguson, Schneier & Kohno, *Cryptography Engineering* — practical, opinionated, excellent on *why* schemes are designed as they are.

**Primary sources / standards**
- Diffie & Hellman, "New Directions in Cryptography," *IEEE Trans. Information Theory*, 1976 — the founding public-key paper.
- Rivest, Shamir & Adleman (RSA), "A Method for Obtaining Digital Signatures...", *CACM*, 1978.
- **RFC 8446** (TLS 1.3), **RFC 5246** (TLS 1.2), **RFC 4301/4302/4303** (IPsec, AH, ESP).
- **NIST FIPS 197** (AES), **FIPS 180-4** (SHA-2), **FIPS 186** (digital signatures). IEEE **802.11i** (WPA2), Wi-Fi Alliance WPA3 spec.

**Tools & practice**
- `openssl s_client -connect host:443` (inspect a real TLS handshake and cert chain), `openssl x509` (read certificates), Wireshark `tls` filter (watch ClientHello/ServerHello). `nmap` for firewall/port testing. `aircrack-ng` suite (study Wi-Fi security in a lab, ethically).
- Cryptopals challenges — hands-on cryptographic attacks that teach *why* schemes break.

**Lectures**
- Stanford CS255 (Cryptography, Dan Boneh — outstanding); MIT 6.857 (Network and Computer Security); Stanford CS144 (the TLS/security segments); NPTEL *Cryptography and Network Security*.

---

> **End of Part 9.** You now have the security layer that resolves every plaintext-vulnerability thread in the course: the cryptographic primitives (symmetric/asymmetric/hashing/signatures, Diffie-Hellman), the hybrid-crypto pattern that powers TLS (the HTTPS engine deferred from Part 8), and the defensive infrastructure — firewalls, IDS/IPS, VPN/IPsec, and the WEP→WPA3 wireless saga. The hybrid-crypto/TLS-handshake reasoning and forward secrecy are the highest-yield items; the layered-wireless-defense and the encryption-isn't-integrity points are the deepest interview material.
>
> **Next in sequence: Part 10 — Network Devices & Middleboxes.** A consolidating part that revisits, layer by layer, every device the course has mentioned in passing — hubs, switches, bridges, routers, gateways, repeaters, modems — and adds the middleboxes that shape modern traffic: **load balancers, proxy servers, and CDNs** (which finally answer "if you can't speed up light, how do you make the web fast?" — the latency-floor problem from Part 1). Say "continue" and I'll build it.
