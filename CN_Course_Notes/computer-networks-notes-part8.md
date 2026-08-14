# Computer Networks — Complete Course Notes

## Continuation (Part 8) — The Application Layer

> **This is Part 8 of the multi-part build.** Parts 1–7 built the entire delivery machinery: signals on wires, frames on links, packets across the internet, and reliable byte streams between processes. But none of that is what a *user* sees. The application layer is where protocols serve people and programs directly — fetching a web page, sending an email, looking up a name, logging into a remote machine. These are the protocols you actually *name* in everyday computing.
>
> Several deferred threads close here. Part 6's "life of a packet" walkthrough invoked DNS without explaining it — this part gives the **full DNS resolution walk**. Part 7's QUIC discussion set up **HTTP/3** — this part places it in the HTTP evolution. Part 6's observation that **NAT breaks FTP** gets its mechanism (active vs passive mode). And the recurring **plaintext-is-dangerous** theme (ARP, Telnet, FTP) motivates the secure replacements (SSH, HTTPS, SFTP) whose cryptographic engine — **TLS** — is the subject of Part 9. One reminder from Part 1 that this part constantly tests: **Layer 7 is the *protocols* applications speak (HTTP, SMTP, DNS), not the applications themselves** (the browser, the mail client).

---

## Contents (Part 8)

- [55. The Application Layer — overview](#55-the-application-layer--overview)
- [56. DNS — Domain Name System](#56-dns--domain-name-system)
- [57. HTTP — HyperText Transfer Protocol](#57-http--hypertext-transfer-protocol)
- [58. HTTPS — HTTP over TLS](#58-https--http-over-tls)
- [59. FTP — File Transfer Protocol](#59-ftp--file-transfer-protocol)
- [60–62. Email: SMTP, POP3, IMAP](#6062-email-smtp-pop3-imap)
- [63–64. Remote Access: SSH and Telnet](#6364-remote-access-ssh-and-telnet)
- [65. SNMP — Simple Network Management Protocol](#65-snmp--simple-network-management-protocol)
- [66. NTP — Network Time Protocol](#66-ntp--network-time-protocol)
- [67. RTP — Real-time Transport Protocol](#67-rtp--real-time-transport-protocol)
- [Part 8 Cheat Sheet](#part-8-cheat-sheet)
- [Part 8 Further Reading](#part-8-further-reading)

---

# 55. The Application Layer — overview

## 55.1 What it is — and what it isn't

The application layer is the **top of the stack**, where protocols provide network services directly to user-facing programs. It corresponds to OSI's top three layers (Session + Presentation + Application — Part 1) collapsed into one in the TCP/IP model.

> **The persistent trap (Part 1, restated because it recurs in every viva):** the application layer is **not** your web browser or email client — those are *applications*. The application layer is the set of **protocols** those applications speak: HTTP for the browser, SMTP/IMAP for the mail client, DNS for name lookups. The browser is a program that *uses* the HTTP protocol; HTTP *is* the Layer-7 entity.

## 55.2 Two architectural paradigms

How application processes organize their communication:
- **Client-Server:** one party (the **server**) provides a service and waits; many **clients** initiate requests. The server is always-on, has a fixed address, and scales by adding capacity. Most of the web, email, DNS. Strength: simple, manageable. Weakness: the server is a bottleneck and single point of failure (mitigated by load balancing/CDNs — Part 10).
- **Peer-to-Peer (P2P):** participants ("peers") act as *both* clients and servers, sharing resources directly. No always-on central server (or minimal coordination). BitTorrent, blockchain networks, some VoIP. Strength: **scales with users** (each peer adds capacity as well as demand) and is resilient. Weakness: harder to manage/secure, and NAT traversal is painful (Part 6).

## 55.3 What an application protocol must define

Designing a Layer-7 protocol means specifying: the **message types** (request/response, or commands), the **message syntax** (fields, format), the **message semantics** (what each field means), and the **rules** for when and how messages are exchanged — plus a choice of **transport** (TCP for reliability, UDP for speed; Part 7). Watch this choice throughout: web/email/FTP use TCP (completeness matters); DNS/NTP/RTP use UDP (speed/loss-tolerance matters) — the Part 3/7 application-class logic playing out in real protocols.

---

# 56. DNS — Domain Name System

## 56.1 The problem: humans use names, the network uses numbers

Computers route on IP addresses (Part 4); humans remember names (`google.com`, not `142.250.x.x`). The **Domain Name System (RFC 1034/1035)** is the Internet's distributed directory that **translates domain names into IP addresses** (and back). It's invoked before almost every connection you make — the silent first step of nearly every "life of a packet" (Part 6).

DNS is remarkable as a piece of engineering because it is a **globally distributed, hierarchical, cached database** that handles trillions of queries daily with no central server — a triumph of decentralization and the model for scalable naming systems.

## 56.2 The hierarchy

Domain names are read **right to left**, from most general to most specific, mirroring a tree:

```
                        . (root)
                       /    |    \
                    com    org    uk        ← Top-Level Domains (TLDs)
                    /        \      \
              example      wikipedia  co
                /                      \
              www                    bbc       (e.g., bbc.co.uk)
```

- **Root (`.`):** the top. Served by **13 logical root server addresses** (named A–M), each actually a vast **anycast** (Part 4) constellation of hundreds of physical servers worldwide. The root knows where the TLD servers are.
- **TLD servers:** `.com`, `.org`, country codes (`.uk`, `.in`). They know the authoritative servers for domains under them.
- **Authoritative servers:** hold the actual records for a specific domain (e.g., `example.com`'s server knows `www.example.com`'s IP).

## 56.3 The players and the resolution walk

- **Stub resolver:** the client (your OS), which makes one simple query.
- **Recursive resolver (DNS server):** does the legwork — typically your ISP's resolver or a public one (Google `8.8.8.8`, Cloudflare `1.1.1.1`). It chases the hierarchy on the client's behalf and caches results.

> **Full resolution walk for `www.example.com`** (the canonical interview answer):
> 1. The client's **stub resolver** checks its local cache; on a miss, sends a **recursive query** to its configured **recursive resolver**: "What is the IP of `www.example.com`?"
> 2. The recursive resolver checks *its* cache; on a miss, it performs **iterative queries** down the hierarchy:
>    - Asks a **root server**: "Where's `.com`?" → root replies with a **referral** to the `.com` **TLD servers** (it doesn't know the answer, just who does next).
>    - Asks a **`.com` TLD server**: "Where's `example.com`?" → referral to `example.com`'s **authoritative servers**.
>    - Asks the **authoritative server**: "What's `www.example.com`?" → returns the **A record** (the IPv4 address).
> 3. The recursive resolver **caches** the answer (respecting its **TTL**) and returns it to the client.
>
> ```
> Client ──recursive query──► Recursive Resolver
>                                  │  ──iterative──► Root      ("ask .com servers")
>                                  │  ──iterative──► .com TLD  ("ask example.com servers")
>                                  │  ──iterative──► Authoritative ("www.example.com = 93.184.216.34")
> Client ◄──final answer──────────┘  (and caches it)
> ```
>
> **Recursive vs iterative — the distinction examiners want:** the *client→resolver* query is **recursive** ("do all the work and give me the final answer"). The *resolver→hierarchy* queries are **iterative** ("tell me the next server to ask, and I'll ask it myself"). This division keeps the root/TLD servers simple and stateless (they only give referrals, never chase queries), which is essential to their handling enormous query volumes.

## 56.4 Caching and TTL — why DNS scales

Every record carries a **TTL (Time To Live)** telling resolvers how long to cache it. Caching is *why DNS works at scale*: most queries are answered from a nearby cache without ever touching the root or TLD servers. The trade-off in TTL: **long TTL** = better caching, less load, but slow to propagate changes (a record change takes up to TTL to reach everyone); **short TTL** = fast change propagation (used before planned migrations) but more query load. This is the same caching-freshness tension that appears in CDNs and HTTP (Part 10).

## 56.5 Record types (memorize the common ones)

| Type | Maps | Example |
|---|---|---|
| **A** | name → **IPv4** address | `example.com → 93.184.216.34` |
| **AAAA** | name → **IPv6** address | `example.com → 2606:2800:...` |
| **CNAME** | name → **another name** (alias) | `www → example.com` |
| **MX** | domain → **mail server** (with priority) | for routing email |
| **NS** | domain → **authoritative name server** | delegation |
| **PTR** | IP → name (**reverse DNS**) | used in mail anti-spam |
| **TXT** | arbitrary text | SPF/DKIM (email auth), verification |
| **SOA** | start of authority (zone metadata) | serial, refresh, TTLs |

## 56.6 Transport and security

DNS uses **UDP port 53** for normal queries (small, fast, loss-tolerant — Part 7's reasoning), switching to **TCP port 53** for large responses (DNSSEC, big record sets) and **zone transfers** between servers. Security concerns: classic DNS is **unencrypted and unauthenticated**, enabling **cache poisoning/spoofing** (injecting false records) and surveillance. Defenses: **DNSSEC** (cryptographic signatures proving records are authentic — though it doesn't encrypt), and **DNS over HTTPS/TLS (DoH/DoT)** which encrypt the query for privacy.

---

### Interview Questions — DNS

#### Easy

**Q. What does DNS do and what transport/port does it use?**
*Difficulty: Easy · ~1 min*

- *Answer:* DNS translates human-readable domain names into IP addresses (and back). It uses **UDP port 53** for normal queries (small and fast), switching to **TCP port 53** for large responses and zone transfers between servers.

**Q. Name three DNS record types and what they map.**
*Difficulty: Easy · ~1 min*

- *Answer:* **A** (name → IPv4), **AAAA** (name → IPv6), **MX** (domain → mail server). (Also CNAME = alias to another name, NS = authoritative name server, PTR = reverse lookup IP → name.)

#### Medium

**Q. Distinguish recursive and iterative DNS queries.**
*Difficulty: Medium · ~3 min*

- *Technical:* In a **recursive** query, the asker says "give me the *final* answer; do whatever work is needed" — the queried server takes full responsibility for resolving the name, chasing referrals itself, and returns only the complete result. A client (stub resolver) makes a recursive query to its recursive resolver. In an **iterative** query, the queried server returns the *best it knows* — usually a **referral** to the next server to ask ("I don't know, but ask the `.com` servers") — and the asker then queries that next server itself. The recursive resolver uses iterative queries to walk down the root → TLD → authoritative hierarchy. This division is deliberate: it keeps the heavily-loaded root and TLD servers **simple and stateless** (they only hand out referrals, never track or chase a query to completion), so they can handle enormous volumes — the resolver bears the work of iterating, and caches the result for everyone behind it.

#### Hard

**Q. Why is DNS caching with TTL essential to its scalability, and what is the trade-off in choosing TTL values?**
*Difficulty: Hard · ~5 min*

- *Technical:* DNS handles trillions of queries; if every query traversed the full hierarchy (root → TLD → authoritative), the root and TLD servers would be overwhelmed and every lookup would incur multiple round trips. **Caching** solves this: each record carries a **TTL**, and resolvers cache answers for that duration, so the overwhelming majority of queries are served from a nearby cache **without ever contacting the root or TLD servers** — these are touched only on cache misses for new/expired names. This is the single mechanism that makes a globally distributed naming system viable at Internet scale. **The TTL trade-off:** a **long TTL** maximizes caching (less load, faster responses, less dependence on upstream servers) but means **changes propagate slowly** — if you change a record, resolvers worldwide keep serving the old value until their cached copy expires (up to the full TTL), which is bad during migrations or failovers. A **short TTL** lets changes propagate quickly (caches refresh sooner) but **increases query load** on authoritative servers and adds latency (more cache misses). Operators exploit this dynamically: they **lower the TTL in advance** of a planned change (so caches expire quickly when the change lands) and **raise it afterward** (to restore efficient caching). This freshness-vs-load tension is the same fundamental trade-off seen in HTTP caching and CDNs (Part 10) — caching always trades staleness for performance, and TTL is the knob that tunes the balance.

---

# 57. HTTP — HyperText Transfer Protocol

## 57.1 The web's protocol

**HTTP (RFC 9110 et seq.; originally RFC 1945/2616)** is the request-response protocol of the World Wide Web. A **client** (browser) sends a **request** for a resource; a **server** returns a **response**. It runs over **TCP (port 80)** — historically; HTTP/3 changes this (§57.4).

## 57.2 Statelessness, methods, status codes

> **HTTP is stateless:** each request is independent — the server keeps no memory of prior requests from the same client by default. This is a deliberate scalability choice (any server can handle any request; no per-client state to maintain), but it conflicts with the need for sessions (login, shopping carts). The fix: **cookies** (server sends a token the client returns on each request, re-identifying it) and server-side **sessions**. Statelessness + cookies is the foundation of all web authentication.

**Methods (verbs)** — what action to perform:

| Method | Purpose | Safe? Idempotent? |
|---|---|---|
| **GET** | Retrieve a resource | Safe, idempotent |
| **POST** | Submit data (create/process) | Neither |
| **PUT** | Create/replace a resource | Idempotent |
| **DELETE** | Remove a resource | Idempotent |
| **HEAD** | Like GET but headers only | Safe, idempotent |
| **PATCH** | Partial update | Not necessarily |

(**Safe** = no server state change; **idempotent** = repeating it has the same effect as doing it once — a key REST concept, and a common interview probe.)

**Status codes** — the response's outcome, grouped by first digit:

| Class | Meaning | Examples |
|---|---|---|
| 1xx | Informational | 100 Continue |
| **2xx** | Success | **200 OK**, 201 Created, 204 No Content |
| **3xx** | Redirection | 301 Moved Permanently, 302 Found, **304 Not Modified** (cache) |
| **4xx** | Client error | **400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found**, 429 Too Many Requests |
| **5xx** | Server error | **500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable** |

## 57.3 Request/response anatomy

```
REQUEST:                              RESPONSE:
GET /index.html HTTP/1.1              HTTP/1.1 200 OK
Host: www.example.com                 Content-Type: text/html
User-Agent: Mozilla/5.0               Content-Length: 1270
Accept: text/html                     Cache-Control: max-age=3600
Cookie: session=abc123                Set-Cookie: session=abc123
(blank line)                          (blank line)
(no body for GET)                     <html>...</html>
```

A request has a **start line** (method, path, version), **headers** (key-value metadata), a blank line, and an optional **body**. A response has a **status line** (version, code, reason), headers, blank line, and body. The `Host` header is mandatory in HTTP/1.1 (enables **virtual hosting** — many sites on one IP).

## 57.4 The evolution — and why each version exists

This progression is a favorite interview arc because each version solves the previous one's bottleneck:

| Version | Year | Key change | Problem it solved |
|---|---|---|---|
| **HTTP/1.0** | 1996 | One request per TCP connection | (baseline) |
| **HTTP/1.1** | 1997 | **Persistent connections** (keep-alive), pipelining, chunked transfer, `Host` header | TCP setup overhead per request; one IP per site |
| **HTTP/2** | 2015 | **Binary framing, multiplexing** (many streams/one TCP connection), **header compression (HPACK)**, server push | HTTP/1.1's head-of-line blocking at the *request* level and redundant headers |
| **HTTP/3** | 2022 | Runs over **QUIC/UDP** instead of TCP | HTTP/2's *transport-level* head-of-line blocking (Part 7) |

> **The head-of-line blocking story (ties Parts 7 & 8 together):** HTTP/1.1 suffered HOL blocking at the *application* level — pipelined requests had to be answered in order, so one slow response blocked the rest. HTTP/2 fixed *that* with multiplexing (independent streams over one connection)... but introduced *transport-level* HOL blocking, because all those streams ride one **TCP** connection, and TCP's single ordered byte stream means **one lost packet stalls every stream** (Part 7, §54). HTTP/3 fixes *that* by moving to **QUIC over UDP**, where streams are independent at the transport layer, so a loss in one stream doesn't block others. Three versions, each killing the previous one's HOL blocking at a deeper layer — a clean illustration of how a fix at one layer can expose a problem at another.

---

### Interview Questions — HTTP

#### Easy

**Q. What does it mean that HTTP is stateless, and how is state added?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* Stateless means the server keeps no memory of previous requests from a client — each request is independent and self-contained. State (sessions, login, carts) is added with **cookies**: the server sends a token via `Set-Cookie`, the client returns it on each subsequent request (`Cookie` header), re-identifying itself. Statelessness aids scalability; cookies restore continuity where needed.

**Q. What do HTTP status code classes 2xx, 4xx, and 5xx mean?**
*Difficulty: Easy · ~1 min*

- *Answer:* **2xx** = success (200 OK); **4xx** = client error (404 Not Found, 403 Forbidden, 400 Bad Request); **5xx** = server error (500 Internal Server Error, 503 Service Unavailable). (1xx informational, 3xx redirection.)

#### Medium

**Q. What is HTTP idempotency, and which methods are idempotent?**
*Difficulty: Medium · ~3 min*

- *Technical:* An operation is **idempotent** if performing it multiple times has the **same effect as performing it once** — the resource ends in the same state regardless of how many identical requests are sent. **GET, HEAD, PUT, and DELETE** are idempotent: GET/HEAD just read (no change); PUT replaces a resource with a given representation (replacing it twice = replacing it once); DELETE removes it (deleting twice = still deleted). **POST is *not* idempotent** — it typically creates a new resource or triggers an action each time, so submitting twice may create two records or charge a card twice. Idempotency matters for **safe retries**: a client (or proxy) can safely retransmit an idempotent request after a timeout without fear of duplicate side effects, which is why network libraries auto-retry GET but not POST. (Related: **safe** methods like GET/HEAD cause no state change at all — a stricter property than idempotent.) This is foundational to REST API design.

#### Hard

**Q. Trace the head-of-line blocking problem across HTTP/1.1, HTTP/2, and HTTP/3.**
*Difficulty: Hard · ~5 min*

- *Technical:* **HTTP/1.1** allowed **pipelining** (sending multiple requests without waiting for each response), but responses had to come back **in request order** — so a single slow response held up all the responses queued behind it: **application-level HOL blocking**. In practice browsers avoided pipelining and instead opened *multiple parallel TCP connections* (6 per origin), which is wasteful (each connection has its own handshake and congestion-control ramp-up). **HTTP/2** solved the request-level problem with **multiplexing**: many independent **streams** over a *single* TCP connection, interleaved via binary framing, so requests/responses no longer block each other *at the HTTP layer*, plus header compression (HPACK) to cut redundancy. **But HTTP/2 reintroduced HOL blocking one layer down:** because all streams share **one TCP connection**, and TCP delivers a single strictly-ordered byte stream, a **single lost TCP segment stalls delivery of *all* streams** until it's retransmitted — even streams whose data already arrived intact — **transport-level HOL blocking** (Part 7, §54). The more streams multiplexed, the more they're collectively hostage to any one packet loss. **HTTP/3** fixes this by abandoning TCP for **QUIC over UDP**: QUIC implements reliability and ordering **per-stream**, so a packet loss affecting one stream blocks only that stream — other streams keep being delivered. The arc shows a recurring systems lesson: solving a problem at one layer (HTTP multiplexing) can *expose* a latent problem at a lower layer (TCP's single-stream abstraction), and the ultimate fix required changing the *transport* itself — which was only feasible by building over UDP, the one transport primitive the network treats as a dumb pipe (Part 7's "blank canvas").

---

# 58. HTTPS — HTTP over TLS

## 58.1 What it adds

**HTTPS** is HTTP running over **TLS (Transport Layer Security)** — it's not a separate protocol but HTTP secured by an encryption layer beneath it. It runs over **TCP port 443** and provides three guarantees plain HTTP lacks:
- **Confidentiality** — traffic is encrypted; eavesdroppers see only ciphertext.
- **Integrity** — tampering is detectable (a MAC over the data).
- **Authentication** — the server proves its identity via a **certificate** signed by a trusted **Certificate Authority (CA)**, so you know you're talking to the real `bank.com` and not an impostor.

The **TLS handshake** (the cryptographic negotiation that establishes keys and verifies the certificate) is covered in depth in **Part 9** — here it suffices to know HTTPS = HTTP + TLS, and that the handshake adds round trips at connection setup (which HTTP/3/QUIC reduces by combining the TLS and transport handshakes — Part 7).

## 58.2 HTTP vs HTTPS

| Property | HTTP | HTTPS |
|---|---|---|
| Encryption | None (plaintext) | TLS-encrypted |
| Port | 80 | 443 |
| Integrity | No | Yes (MAC) |
| Server authentication | No | Yes (certificate + CA) |
| Performance | Slightly faster (no TLS handshake) | TLS adds setup cost (minimal with modern TLS 1.3 + QUIC) |
| Status | Deprecated for sensitive data; browsers flag as "Not Secure" | **Standard for essentially all web traffic** |

> **Why HTTPS is now universal:** historically only login/payment pages used HTTPS (to save the TLS cost). Today essentially the *entire* web is HTTPS — driven by free certificates (Let's Encrypt), browser pressure (marking HTTP "Not Secure"), SEO incentives, and the realization that *all* traffic deserves privacy and integrity, not just passwords. The performance cost has shrunk dramatically with **TLS 1.3** (one round trip, or zero on resumption) and QUIC.

---

### Interview Questions — HTTPS

#### Easy

**Q. What three security properties does HTTPS provide over HTTP?**
*Difficulty: Easy · ~1 min*

- *Answer:* **Confidentiality** (encryption — eavesdroppers can't read the data), **integrity** (tampering is detected), and **authentication** (the server proves its identity via a CA-signed certificate, so you know you're talking to the genuine site). It runs over port 443.

#### Medium

**Q. How does HTTPS let you trust that you're talking to the real bank.com and not an impostor?**
*Difficulty: Medium · ~3 min*

- *Technical:* During the TLS handshake, the server presents a **digital certificate** binding its domain name (`bank.com`) to a **public key**, and that certificate is **signed by a Certificate Authority (CA)** — a trusted third party. The client's browser/OS ships with a built-in list of trusted **root CAs**. The browser verifies the certificate's signature chains up to one of those trusted roots, confirms the certificate's domain matches the site being visited, and checks it hasn't expired or been revoked. Only the legitimate server holds the **private key** corresponding to the certificate's public key, so an impostor without that private key cannot complete the handshake even if it presents a copy of the certificate. Thus the CA system provides **authentication**: trust is delegated from the browser to CAs to the server. (The cryptographic mechanics — how the key proves possession — are Part 9.) The weakness: the whole model rests on CAs being trustworthy and uncompromised, which is why CA mis-issuance is a serious threat and why mechanisms like Certificate Transparency exist.

---

# 59. FTP — File Transfer Protocol

## 59.1 Overview and the two-connection design

**FTP (RFC 959)** transfers files between client and server. Its distinctive (and problematic) feature: it uses **two separate TCP connections**:
- **Control connection (port 21):** persists for the whole session; carries commands (LIST, RETR, STOR) and responses. Always client-initiated.
- **Data connection (port 20 in active mode):** opened for *each* file transfer or directory listing, then closed. Carries the actual file data.

Separating control and data is unusual and is the root of FTP's NAT/firewall troubles.

## 59.2 Active vs passive mode (the NAT story from Part 6)

The data connection can be set up two ways, and the difference is *exactly* the NAT problem Part 6 described:

- **Active mode:** the client tells the server which port it's listening on, and the **server initiates the data connection *back* to the client**. Problem: if the client is behind a **NAT/firewall** (Part 6), the inbound server-initiated connection is **blocked** — the firewall sees an unsolicited inbound connection and drops it. Active FTP breaks behind NAT.
- **Passive mode:** the **client initiates *both* connections** (the server just tells the client which port to connect to for data). Since the client initiates everything, NAT/firewalls allow it (outbound connections are fine). **Passive mode is the NAT-friendly fix** and the modern default.

This is the concrete payoff of Part 6's claim that "NAT breaks protocols that embed addresses / expect inbound connections" — FTP active mode is the textbook example.

## 59.3 Security — FTP is plaintext

FTP transmits **credentials and data in cleartext** — anyone sniffing the network reads your password and files. The secure alternatives:
- **FTPS** — FTP over TLS (adds encryption to FTP).
- **SFTP** — **SSH File Transfer Protocol**, a *completely different* protocol running over SSH (port 22), not FTP at all despite the name. SFTP is the common modern choice (single encrypted connection, no active/passive complications).

## 59.4 FTP vs SFTP

| Property | FTP | SFTP |
|---|---|---|
| Based on | Standalone protocol (RFC 959) | Subsystem of **SSH** |
| Encryption | None (plaintext) | Fully encrypted |
| Connections | Two (control 21 + data 20) | One (over SSH port 22) |
| NAT/firewall | Troublesome (active/passive) | Clean (single connection) |
| Authentication | Username/password (cleartext) | SSH keys or password (encrypted) |
| Use today | Legacy | **Standard for secure transfer** |

---

### Interview Questions — FTP

#### Easy

**Q. What two connections does FTP use and what does each carry?**
*Difficulty: Easy · ~1 min*

- *Answer:* A **control connection** (port 21) that persists for the session and carries commands/responses, and a **data connection** (port 20 in active mode) opened per transfer to carry the actual file data. Separating control and data is FTP's distinctive design.

#### Medium

**Q. Why does active-mode FTP break behind NAT, and how does passive mode fix it?**
*Difficulty: Medium · ~3.5 min*

- *Technical:* In **active mode**, after the client issues a transfer command, the **server initiates the data connection back to the client** (connecting to a port the client advertised). When the client is behind a **NAT/firewall** (Part 6), this inbound, server-initiated connection has **no NAT translation entry** (the client didn't initiate it) and is treated as unsolicited inbound traffic — so the firewall/NAT **drops it**, and the transfer hangs. Additionally, FTP embeds the client's IP/port *inside the control messages*, which a basic NAT won't rewrite (only an FTP-aware ALG would). **Passive mode** reverses the initiation: the server opens a data port and tells the client its number, and the **client initiates both** the control and data connections *outbound* to the server. Since NAT/firewalls freely permit outbound connections (and create translation entries for the return traffic), passive FTP works cleanly through NAT. This is the canonical real-world example of NAT breaking a protocol that expects inbound connections — and passive mode is the application-layer workaround.

---

# 60–62. Email: SMTP, POP3, IMAP

## 60.1 The three-protocol division of labor

Email uses **different protocols for sending and retrieving** — a frequent point of confusion:
- **SMTP — sending.** Pushes mail from the client to its mail server, and *between* mail servers.
- **POP3 / IMAP — retrieving.** Pull mail from the recipient's mail server down to their client.

```
  Sender's          SMTP        Sender's       SMTP      Recipient's     IMAP/POP3   Recipient's
  mail client ─────────────► mail server ──────────► mail server ◄───────────────── mail client
              (submit/send)            (relay between servers)          (retrieve)
```

The mnemonic: **SMTP pushes, POP3/IMAP pull.** SMTP is a **push** protocol (the sender initiates delivery); POP3/IMAP are **pull** protocols (the recipient fetches when ready, since you can't push to a laptop that's offline).

## 60.2 SMTP — Simple Mail Transfer Protocol

**SMTP (RFC 5321)** transfers mail. Ports: **25** (server-to-server relay), **587** (modern client submission, with authentication), **465** (SMTPS, implicit TLS). Its command dialogue is human-readable:

```
  C: EHLO client.example.com
  S: 250 Hello
  C: MAIL FROM:<alice@example.com>
  S: 250 OK
  C: RCPT TO:<bob@example.org>
  S: 250 OK
  C: DATA
  S: 354 Start mail input
  C: (message headers + body)
  C: .            ← a lone dot ends the message
  S: 250 OK queued
  C: QUIT
```

SMTP only *sends*; it can't retrieve mail from a mailbox (it has no concept of "give me my messages"), which is why POP3/IMAP exist.

## 60.3 POP3 vs IMAP — the retrieval models

Both retrieve mail, but with opposite philosophies:

- **POP3 (Post Office Protocol v3, RFC 1939, port 110 / 995 secure):** **downloads** messages to the client and (by default) **deletes them from the server**. Model: mail "lives" on one device. Simple, minimal server storage. Bad for multi-device use (download on your phone, and it's gone from the server before your laptop sees it).
- **IMAP (Internet Message Access Protocol, RFC 3501, port 143 / 993 secure):** keeps mail **on the server**, **synchronizing** state (read/unread, folders, flags) across all devices. Supports server-side folders, searching, and fetching just headers or parts of large messages. Model: the server is the source of truth; devices are synchronized views.

| Property | POP3 | IMAP |
|---|---|---|
| Mail stored | Downloaded to client (deleted from server) | Kept on server |
| Multi-device | Poor (one device) | **Excellent (synced)** |
| Server storage | Minimal | Higher (all mail retained) |
| Folders/search | No (client-side only) | Yes (server-side) |
| Offline access | Full (it's local) | Cached subset |
| Port | 110 / 995 | 143 / 993 |
| Best for | Single device, low storage | **Modern multi-device use** |

> **Why IMAP won for modern use:** people read email on a phone, laptop, and desktop. POP3's "download and delete" model means a message read on one device vanishes from the others — incoherent for multi-device life. IMAP keeps the server as the authoritative store and *synchronizes* every device to it, so read/unread status, folders, and the messages themselves are consistent everywhere. Webmail (Gmail, etc.) is effectively the IMAP model taken to its conclusion — your mail lives in the cloud, accessed from anywhere.

---

### Interview Questions — Email

#### Easy

**Q. Which email protocol sends mail and which retrieve it?**
*Difficulty: Easy · ~1 min*

- *Answer:* **SMTP** sends mail (client→server and server→server — a *push* protocol). **POP3** and **IMAP** retrieve mail from the recipient's server to their client (*pull* protocols). Mnemonic: SMTP pushes, POP3/IMAP pull.

#### Medium

**Q. Compare POP3 and IMAP and explain why IMAP suits modern usage.**
*Difficulty: Medium · ~3 min*

- *Technical:* **POP3** downloads messages to the client and typically deletes them from the server — mail effectively lives on a single device, with minimal server storage and no server-side folders or sync. **IMAP** keeps mail on the server and synchronizes state (read/unread, folders, flags) across all clients; it supports server-side search and fetching parts of messages. IMAP suits modern usage because people access email from **multiple devices** (phone, laptop, desktop): POP3's download-and-delete model means a message handled on one device disappears from the others and read-status isn't shared, which is incoherent for multi-device life. IMAP makes the **server the single source of truth** and presents every device a synchronized view, so the mailbox looks identical everywhere — the model webmail extends to its logical end (mail in the cloud, accessed anywhere).

#### Hard

**Q. Walk through the protocols involved when Alice (gmail) sends an email to Bob (outlook), from composition to Bob reading it.**
*Difficulty: Hard · ~4 min*

- *Technical:* (1) **Submission (SMTP):** Alice's mail client connects to Gmail's outgoing **SMTP** server (port 587, authenticated, over TLS) and submits the message (EHLO, MAIL FROM, RCPT TO, DATA). (2) **Recipient lookup (DNS/MX):** Gmail's server must find Bob's mail server. It performs a **DNS query for the MX record** of `outlook.com` (§56), which returns the hostname(s) of Microsoft's mail servers, then resolves those to IPs (A/AAAA records). (3) **Relay (SMTP):** Gmail's server opens an **SMTP** connection (port 25, server-to-server, ideally with TLS) to Outlook's mail server and transfers the message via the same command dialogue. Anti-spam checks happen here (SPF/DKIM/DMARC, using **TXT/DNS** records — §56). (4) **Storage:** Outlook's server places the message in Bob's mailbox. (5) **Retrieval (IMAP/POP3):** When Bob opens his mail client, it connects via **IMAP** (port 993, over TLS) — or POP3 — to Outlook's server and fetches/syncs the message. Bob reads it. So a single email touches **SMTP** (twice: submission and relay), **DNS** (MX and A lookups), TLS throughout, anti-spam **TXT** records, and **IMAP/POP3** for retrieval — a neat integration of multiple Part-8 protocols (and Part 9's TLS). The key teaching point: email is *push* between servers (SMTP) but *pull* to the recipient's device (IMAP/POP3), because you can't push to a client that may be offline.

---

# 63–64. Remote Access: SSH and Telnet

## 63.1 Telnet — the insecure ancestor

**Telnet (RFC 854, port 23)** provides remote terminal access — log into a remote machine and run commands as if at its console. Its fatal flaw: **everything, including your password, travels in plaintext.** On any shared or untrusted network, an eavesdropper trivially captures credentials. Telnet is **obsolete for remote login** (still occasionally used as a diagnostic tool to test TCP connectivity to a port, e.g., `telnet host 80`). It belongs to the same plaintext-is-dangerous lineage as ARP (Part 6) and unencrypted FTP — designed for the trusted networks of the early Internet, lethal on the modern one.

## 63.2 SSH — the secure replacement

**SSH (Secure Shell, RFC 4251+, port 22)** does what Telnet does but **fully encrypted and authenticated**. It provides:
- **Confidentiality & integrity** — the whole session is encrypted (no plaintext passwords on the wire).
- **Strong authentication** — password *or*, preferably, **public-key authentication** (the client proves it holds a private key matching a public key the server trusts — no password sent at all).
- **More than a shell** — SSH also underpins **SFTP** (file transfer, §59), **SCP** (secure copy), and **port forwarding/tunneling** (securely relaying arbitrary TCP connections through the encrypted channel — used for accessing internal services, bypassing restrictions, etc.).

## 63.3 Telnet vs SSH

| Property | Telnet | SSH |
|---|---|---|
| Encryption | None (plaintext) | Full encryption |
| Port | 23 | 22 |
| Authentication | Password (cleartext) | Password or **public key** (encrypted) |
| Integrity | No | Yes |
| Extra features | — | SFTP, SCP, tunneling/port forwarding |
| Status | Obsolete (insecure) | **Standard for remote access** |

---

### Interview Questions — SSH/Telnet

#### Easy

**Q. Why is SSH preferred over Telnet?**
*Difficulty: Easy · ~1 min*

- *Answer:* Telnet sends everything — including passwords — in **plaintext**, so anyone sniffing the network captures credentials and session data. SSH **encrypts** the entire session, provides integrity, and supports strong **public-key authentication**, making remote access secure. SSH also adds secure file transfer (SFTP/SCP) and tunneling.

#### Medium

**Q. How does SSH public-key authentication work, and why is it more secure than passwords?**
*Difficulty: Medium · ~3 min*

- *Technical:* The user generates a **key pair**: a private key (kept secret on the client) and a public key (placed in the server's `authorized_keys`). To authenticate, the server sends a challenge; the client proves it possesses the **private key** by signing the challenge (or a session-derived value), and the server verifies the signature using the stored **public key**. Crucially, **the private key never leaves the client and no secret is transmitted** — unlike a password, which is sent (encrypted, but still sent and stored/comparable on the server). This is more secure because: (1) there's nothing capturable on the wire even if encryption were broken; (2) the server stores only the *public* key, so a server breach doesn't leak credentials usable elsewhere; (3) keys can be far longer/stronger than memorable passwords, resisting brute force; (4) it enables passwordless automation safely. The trade-off is key management (protecting the private key, often with a passphrase, and rotating/revoking keys). Public-key auth is the recommended SSH method for exactly these reasons.

---

# 65. SNMP — Simple Network Management Protocol

## 65.1 Managing the network itself

**SNMP (RFC 1157 and successors)** lets administrators **monitor and manage network devices** (routers, switches, servers, printers) from a central station. The architecture:
- **Manager (NMS):** the central monitoring station that queries devices.
- **Agent:** software on each managed device that responds to the manager and reports events.
- **MIB (Management Information Base):** a hierarchical database of manageable values (interface counters, CPU, errors), each identified by an **OID (Object Identifier)** — a dotted-number path in a global tree.

Operations: **GET** (read a value), **SET** (change a value), **GETNEXT/GETBULK** (walk the MIB), and **TRAP/INFORM** (the *agent* proactively alerts the manager of an event, like a link going down — the one unsolicited message). Ports: **UDP 161** (queries to agent), **UDP 162** (traps to manager).

## 65.2 Versions and the security lesson

- **SNMPv1/v2c:** authenticate with **"community strings"** — essentially **plaintext passwords**, often left at defaults ("public"/"private"). Insecure; a community-string sniff or guess grants access.
- **SNMPv3:** adds real **authentication and encryption**. The secure choice.

The same plaintext-credentials lesson as Telnet/FTP recurs — early simplicity, later a liability.

---

### Interview Questions — SNMP

#### Easy

**Q. What are the three core components of SNMP?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* The **Manager** (central monitoring station), the **Agent** (software on each managed device that responds and sends alerts), and the **MIB** (Management Information Base — a hierarchical database of manageable values identified by OIDs). It uses UDP ports 161 (queries) and 162 (traps).

#### Medium

**Q. What is an SNMP trap and how does it differ from a GET?**
*Difficulty: Medium · ~2.5 min*

- *Technical:* A **GET** is **manager-initiated polling** — the manager actively requests a value from an agent (e.g., "what's interface 3's error count?"), and the agent responds. A **TRAP** is **agent-initiated** — the agent *proactively* sends an unsolicited alert to the manager when a significant event occurs (a link goes down, a threshold is crossed, a device reboots), without being asked. The difference matters for monitoring design: polling (GET) is periodic and may miss events between polls or waste bandwidth polling idle devices, while traps provide **immediate event notification** but are sent over UDP (unreliable — a lost trap is gone, unless using the acknowledged **INFORM** variant). Good monitoring combines both: regular polling for trends/health plus traps for urgent events.

---

# 66. NTP — Network Time Protocol

## 66.1 Why synchronized time matters

**NTP (RFC 5905, UDP port 123)** synchronizes clocks across networked devices. This sounds mundane but is *critical*: log correlation across machines, security certificate validity windows (Part 9 — a clock off by minutes can reject valid TLS certs), distributed databases and consensus, scheduled jobs, and forensic timelines all depend on agreed time. A surprising amount breaks when clocks drift.

## 66.2 The stratum hierarchy and delay compensation

NTP organizes time sources into a **stratum hierarchy**:
- **Stratum 0:** reference clocks (atomic clocks, GPS receivers) — not networked directly.
- **Stratum 1:** servers directly attached to stratum-0 sources (the authoritative network time).
- **Stratum 2, 3, …:** servers that sync from the stratum above, each level slightly less precise.

NTP's cleverness is **compensating for network delay**: it exchanges timestamps to measure the round-trip time and offset, then estimates the *true* time by assuming the delay is symmetric (half the RTT each way). Through repeated sampling and filtering, NTP can synchronize clocks to within **milliseconds** over the public Internet — a genuinely hard problem (you're measuring a remote clock through a variable-delay channel) solved elegantly.

---

### Interview Questions — NTP

#### Easy

**Q. What does NTP do and why does it matter?**
*Difficulty: Easy · ~1 min*

- *Answer:* NTP synchronizes clocks across networked devices (UDP port 123). It matters because correlated logs, TLS certificate validity, distributed systems, scheduled tasks, and security forensics all depend on machines agreeing on the time — clock drift breaks many things, including rejecting valid certificates.

#### Medium

**Q. How does NTP achieve millisecond accuracy despite variable network delay?**
*Difficulty: Medium · ~3 min*

- *Technical:* NTP exchanges four timestamps per query: when the client sent the request (T1), when the server received it (T2), when the server replied (T3), and when the client received the reply (T4). From these it computes the **round-trip delay** = `(T4−T1) − (T3−T2)` (total elapsed minus server processing time) and the **clock offset** = `((T2−T1) + (T3−T4)) / 2` — which estimates how far the client's clock differs from the server's, *assuming the network delay is symmetric* (the same each direction, so half the RTT applies each way). By taking **many samples** and applying filtering/statistical algorithms (discarding outliers caused by asymmetric or jittery delays), NTP converges on an accurate offset and gradually **disciplines** the local clock (slewing it smoothly rather than jumping) toward true time. The **stratum hierarchy** ensures it's syncing from progressively authoritative sources. The symmetric-delay assumption is the main accuracy limit — when paths are asymmetric, the offset estimate is biased — but over many samples and reasonable networks, millisecond accuracy is achievable.

---

# 67. RTP — Real-time Transport Protocol

## 67.1 Carrying real-time media

**RTP (RFC 3550)** carries **real-time audio and video** (VoIP, video conferencing, streaming). Crucially, it runs over **UDP** — the Part 3/7 principle in action: real-time media prefers UDP because a retransmitted packet arrives too late to be useful, so loss is preferable to delay. RTP adds back the *minimum* structure UDP lacks for media:
- **Sequence numbers** — to detect loss and reordering (so the player can conceal a gap rather than stall).
- **Timestamps** — to reconstruct correct playback timing and synchronize streams (lip-sync audio to video).
- **Payload type** — identifies the codec (so the receiver knows how to decode).

RTP is paired with **RTCP (RTP Control Protocol)**, which carries out-of-band **quality feedback** (packet loss, jitter, RTT) so senders can adapt (e.g., switch to a lower-bitrate codec when the network degrades). Signaling (setting up the call — who's calling whom) is handled separately by protocols like **SIP**.

> **The design philosophy:** RTP is a perfect illustration of UDP's "blank canvas" (Part 7). UDP provides nothing; RTP adds *exactly* what real-time media needs (sequencing for loss detection, timestamps for timing) and *nothing it doesn't* (no retransmission, no congestion-induced stalling). It's reliability and timing *tailored to the application*, rather than TCP's one-size-fits-all guarantees that would be actively harmful for live media.

---

### Interview Questions — RTP

#### Easy

**Q. Why does RTP run over UDP rather than TCP?**
*Difficulty: Easy · ~1.5 min*

- *Answer:* RTP carries real-time media (voice/video), where a retransmitted packet would arrive too late to play — so loss is preferable to the delay and head-of-line blocking TCP's reliability imposes. UDP delivers packets immediately without retransmission stalls; RTP adds back just the sequence numbers and timestamps media needs for loss detection and playback timing. This is the application-class logic: timeliness over completeness.

#### Medium

**Q. What do RTP's sequence numbers and timestamps each accomplish, and what is RTCP for?**
*Difficulty: Medium · ~3 min*

- *Technical:* **Sequence numbers** let the receiver detect **packet loss and reordering** — since UDP makes no ordering guarantees, RTP numbers each packet so the player knows if one is missing (and can apply loss concealment, like interpolating audio) or arrived out of order (and can reorder within a jitter buffer). **Timestamps** convey the **sampling/playback time** of the media, letting the receiver reconstruct correct timing despite variable network jitter (via a jitter buffer) and **synchronize multiple streams** (lip-syncing audio to video, which arrive in separate RTP streams). **RTCP (RTP Control Protocol)** runs alongside RTP carrying **out-of-band control/quality feedback** — receivers report statistics like packet loss rate, jitter, and round-trip time, so senders can **adapt** (e.g., reduce bitrate or switch codecs when the network degrades) and so participants in a session can be identified. Together: RTP carries the media with the minimal timing/ordering metadata it needs, while RTCP carries the feedback loop that lets the session adapt to changing network conditions — all over UDP, adding precisely what real-time media requires and nothing more.

---

# Part 8 Cheat Sheet

## Protocols & ports (memorize)
| Protocol | Port(s) | Transport | Purpose |
|---|---|---|---|
| DNS | 53 | UDP (TCP for big) | Name → IP |
| HTTP | 80 | TCP | Web |
| HTTPS | 443 | TCP (HTTP/3: UDP/QUIC) | Secure web |
| FTP | 21 (control), 20 (data) | TCP | File transfer |
| SSH / SFTP / SCP | 22 | TCP | Secure remote access/transfer |
| Telnet | 23 | TCP | Remote login (insecure) |
| SMTP | 25 / 587 / 465 | TCP | Send email |
| POP3 | 110 / 995 | TCP | Retrieve (download+delete) |
| IMAP | 143 / 993 | TCP | Retrieve (server-sync) |
| SNMP | 161 / 162 (trap) | UDP | Network management |
| NTP | 123 | UDP | Time sync |
| RTP | dynamic | UDP | Real-time media |

## Key concepts
- **DNS resolution:** client → recursive resolver (*recursive query*) → root → TLD → authoritative (*iterative queries*). Caching + TTL = scalability.
- **DNS records:** A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), NS, PTR (reverse), TXT (SPF/DKIM).
- **HTTP:** stateless (+ cookies); methods (GET safe/idempotent, POST neither, PUT/DELETE idempotent); status 2xx/3xx/4xx/5xx.
- **HTTP versions:** 1.1 (persistent), 2 (multiplexing, but TCP HOL blocking), 3 (QUIC/UDP, fixes HOL).
- **Email:** SMTP **pushes** (send), POP3/IMAP **pull** (retrieve). IMAP syncs across devices; POP3 downloads+deletes.
- **Security upgrades:** Telnet→SSH, FTP→SFTP/FTPS, HTTP→HTTPS, SNMPv1/2c→v3. All replace plaintext with encryption.

## Facts students forget
- Layer 7 = the **protocols**, not the apps (HTTP, not "the browser").
- DNS *recursive* = client→resolver; *iterative* = resolver→hierarchy.
- HTTP/2 multiplexes but still has **TCP** head-of-line blocking; HTTP/3 fixes it with QUIC (Part 7).
- FTP **active mode breaks behind NAT**; passive mode is the fix (Part 6).
- POP3 default **deletes from server**; IMAP keeps and syncs.
- SFTP is **SSH-based**, not FTP — different protocol despite the name.
- RTP over UDP + RTCP for feedback; real-time prefers loss over delay.

---

# Part 8 Further Reading

**Textbooks**
- Kurose & Ross — Ch. 2 (application layer) — *the* best treatment, top-down: DNS, HTTP, email, P2P, with the resolution walk and HTTP-version evolution.
- Tanenbaum & Wetherall, *Computer Networks* — Ch. 7 (application layer: DNS, email, web, multimedia).
- Stevens, *TCP/IP Illustrated, Vol. 1* — packet-level DNS, HTTP, SMTP traces.

**Primary sources / standards**
- **RFC 1034/1035** (DNS), **RFC 9110–9114** (HTTP semantics, HTTP/1.1, HTTP/2, HTTP/3), **RFC 959** (FTP).
- **RFC 5321** (SMTP), **RFC 1939** (POP3), **RFC 3501** (IMAP), **RFC 4251** (SSH), **RFC 854** (Telnet).
- **RFC 1157** (SNMP), **RFC 5905** (NTP), **RFC 3550** (RTP/RTCP), **RFC 3261** (SIP).

**Tools & practice**
- `dig` / `nslookup` (watch DNS resolution; `dig +trace` shows the full iterative walk — highly recommended), `curl -v` (see HTTP request/response), `openssl s_client` (inspect HTTPS/TLS), `ssh -v`, `ntpq -p` (NTP peers). Wireshark filters: `dns`, `http`, `smtp`, `rtp`.
- Run `dig +trace google.com` and watch the root → TLD → authoritative walk live — it makes §56 concrete.

**Lectures**
- Stanford CS144 (application protocols); Kurose & Ross companion videos (excellent DNS/HTTP animations); NPTEL *Computer Networks* (application-layer for GATE).

---

> **End of Part 8.** You now have the application layer: DNS's distributed resolution (closing Part 6's deferred thread), HTTP's evolution through its head-of-line-blocking saga (closing Part 7's QUIC thread), the email send/retrieve trio, the secure-vs-insecure remote-access and transfer pairs, and the management/time/media protocols. The DNS resolution walk (recursive vs iterative, caching/TTL) and the HTTP-versions/HOL-blocking arc are the highest-yield items; the email-end-to-end walkthrough and SSH public-key auth are strong synthesis material.
>
> **Next in sequence: Part 9 — Network Security.** Every "plaintext is dangerous" thread in this part (Telnet, FTP, HTTP, SNMP) and earlier (ARP) now gets its resolution: the cryptographic foundations (symmetric/asymmetric keys, hashing, digital signatures), the **TLS/SSL handshake** (the engine behind every HTTPS connection — deferred from §58), firewalls, IDS/IPS, VPNs, and wireless security (WEP/WPA). Say "continue" and I'll build it.
