---
title: "Breaking RSA: The Math Behind Encryption, and Why Quantum Computers End It"
date: 2026-12-06
description: "The mathematics behind RSA, elliptic curves, and the post-quantum algorithms replacing them — explained with nothing more than high-school algebra."
tags: ["cryptography", "security", "mathematics", "quantum", "pqc"]
---

Every time you visit a website, send a message, or sign a document digitally, you're
relying on a strange mathematical bargain: a calculation that takes **microseconds**
to perform in one direction, but **longer than the age of the universe** to reverse.

This isn't a metaphor. It's the literal foundation of internet security. And in
1994, a mathematician named Peter Shor showed that a sufficiently powerful quantum
computer could reverse these calculations **in hours**.

This is the story of that bargain — the mathematics behind it, why it's collapsing,
and the beautiful new mathematics replacing it.

## Part 1: The One-Way Street That Runs the Internet

Modern cryptography rests on a simple idea: find a mathematical operation that's
easy to do but nearly impossible to undo.

Think of mixing paint. Combining blue and yellow into green takes seconds. Looking
at green and figuring out *which* blue and yellow made it? Essentially impossible.
Cryptographers hunt for mathematical versions of this — and the two most successful
"one-way streets" in history are **factoring** (used by RSA) and **discrete
logarithms** (used by elliptic curves).

Let's look at each.

## Part 2: RSA — The Art of Un-Multiplying

### The setup

RSA's security rests on one fact:

> **Multiplying two large primes is instant. Un-multiplying them is astronomically hard.**

*Try it yourself:*

- `13 × 17 = 221` — you did this in your head.
- Now factor `221` — you have to *search*.

Scale this up. Multiply two 617-digit prime numbers. Any laptop does it instantly.
But given only the result, finding those two primes with the best-known classical
algorithms would take longer than the lifetime of the universe — not thousands of
years, but **billions of billions** of years. The scheme was introduced in 1978 by
[Rivest, Shamir, and Adleman](https://people.csail.mit.edu/rivest/Rsapaper.pdf).

### How the keys are built

1. Generate two huge random primes, `p` and `q`.
2. Multiply them: `n = p × q`. Publish `n` — it's your **public key**.
3. Keep `p` and `q` secret — together they form your **private key**.

The genius of RSA is a number-theoretic result from the 1700s. **[Euler's theorem](https://en.wikipedia.org/wiki/Euler%27s_theorem)**
guarantees that if you know the factorization of `n`, you can compute a special
exponent `d` such that:

```
(m^e)^d ≡ m  (mod n)
```

In plain words: raise your message `m` to a public power `e` — anyone can do this.
To reverse it, raise the result to the private power `d` and you get your message
back. It works like a lock and key because:

- **Everyone** can compute `m^e mod n` using only the public key.
- **Only you** can compute `d`, because computing `d` requires knowing `p` and `q`.
- An attacker who wants `d` must **factor `n`** — the impossible step.

### Signatures, in one paragraph

RSA also works in reverse for signatures. To sign a document, hash it into a number
`h`, then compute `s = h^d mod n` using your private key. Anyone can verify with
`s^e mod n == h`. You could only have produced `s` if you knew the secret
factorization — so it must be you.

## Part 3: Elliptic Curves — Small Keys, Same Idea

RSA has a downside: to stay secure, `n` must grow as computers improve. Today that
means 2048–4096 bits. Elliptic curve cryptography (ECC) achieves comparable
security with **256-bit keys** — 30× smaller. Here's the trick.

### A very strange multiplication table

An elliptic curve is the set of points satisfying an equation like:

```
y² = x³ + 7   (computed modulo a large prime)
```

The idea of using elliptic curves for cryptography was proposed independently by
[Neal Koblitz](https://web.archive.org/web/20170131062421/http://www.ams.org/journals/mcom/1987-48-177/S0025-5718-1987-0866109-5/S0025-5718-1987-0866109-5.pdf) and [Victor Miller](https://www.researchgate.net/publication/266725509_Use_of_Elliptic_Curves_in_Cryptography) in 1985. On this curve, mathematicians define a peculiar way to "add" two points — draw a
line through them, find where it hits the curve a third time, and reflect. It looks
nothing like ordinary addition, but it obeys the same rules, which lets us define
multiplication as repeated addition:

```
Q = d × G     (add the point G to itself, d times)
```

Here's the miracle: with clever algorithms (called "double-and-add"), computing
`Q = d × G` takes just a few hundred steps, even when `d` is a 256-bit number.

But reversing it — given `Q` and `G`, find `d` — has no known shortcut. You can't
"divide" points. This is the **elliptic curve discrete logarithm problem (ECDLP)**,
and it's even harder, relative to key size, than factoring.

### Why everyone switched

| | RSA-3072 | ECDSA-256 |
|---|---|---|
| Security level | 128 bits | 128 bits |
| Public key size | ~3,072 bits | ~256 bits |
| Signature size | ~3,072 bits | ~512 bits |
| Operations | Slow (big-number math) | Fast (small-field math) |

Your phone's TLS connections, your Bitcoin wallet, your messaging app keys — almost
certainly elliptic curves.

**One shared weakness:** both RSA and ECC are, deep down, the same species. Their
hardness comes from problems in **number theory** — factoring and discrete
logarithms. Which brings us to the villain of our story.

## Part 4: The Quantum Break

### Shor's algorithm

In 1994, Peter Shor discovered that a quantum computer could solve both factoring
*and* discrete logarithms in **polynomial time** — his paper,
"[Algorithms for quantum computation: discrete logs and factoring](https://ieeexplore.ieee.org/document/365700),"
is now one of the most cited results in computer science. To understand why that's
devastating, compare:

```
Classical factoring of a 2048-bit number:  billions of years of computing
Shor's algorithm on a large quantum computer: hours
```

The intuition: quantum computers exploit **superposition and interference** to
search structured problem spaces in fundamentally new ways. Shor's algorithm
converts factoring into a *period-finding* problem, and finding periods is something
quantum computers are uncannily good at — waves finding resonance.

The key word is **structured**. Both factoring and discrete log have deep algebraic
structure — cyclic groups, periodic patterns — and quantum computers are resonance
detectors for exactly that kind of structure.

### A cryptographer's nightmare timeline

The threat isn't hypothetical-future-only. Intelligence agencies are reportedly
executing "**harvest now, decrypt later**":

1. Record encrypted traffic today (cheap — storage is nearly free).
2. Wait for a quantum computer.
3. Decrypt everything retroactively.

Any secret that must stay secret for 10+ years is *already* at risk. This is why
standards bodies acted in 2024, a decade before cryptographically-relevant quantum
computers are expected.

*(A footnote for balance: symmetric encryption like AES and hash functions like
SHA-256 survive quantum attacks mostly intact — Grover's algorithm only halves their
strength, so AES-256 remains solid. The crisis is exclusively in public-key
crypto.)*

## Part 5: The New Guard — Cryptography Based on Noise

If the old cryptography hid secrets inside clean algebraic structures, and quantum
computers are structure-detectors, the fix is obvious in hindsight: **hide secrets
inside noise**.

### The Learning With Errors problem

In 2005, Oded Regev introduced a deceptively simple problem, in his paper
"[On lattices, learning with errors, random linear codes, and cryptography](https://cims.nyu.edu/~regev/papers/qcrypt.pdf)."
Take a secret vector
`s` and a public random matrix `A`. Compute:

```
b = A·s + e   (mod q)
```

where `e` is a tiny random error — small numbers added to each entry. Now:

**Without the error `e`:** recovering `s` from `A` and `b` is just linear algebra —
Gaussian elimination, the stuff of high school. Instant.

**With the error `e`:** everything falls apart. Every equation is slightly wrong,
and no amount of clever elimination can fix "slightly wrong." The best-known
attacks — classical *or* quantum — take exponential time.

This is **Learning With Errors (LWE)**, and it's the engine inside every major
post-quantum algorithm.

### Why noise defeats quantum computers

Shor's algorithm works because factoring and discrete logs have *periodic, cyclic
structure*. The error `e` acts like static on a radio: it scrambles the very
structure a quantum computer would need to find. The underlying hard problem —
roughly, "find the lattice point closest to a noisy target" — has no exploitable
periodicity. Quantum computers offer no meaningful shortcut over classical ones.

This isn't proven impossible to break, we should be honest about that — but neither
was factoring. It's the same bet mathematics has always made, just on a new horse.

### A quick word on lattices

You'll see "lattice" everywhere in this space. A lattice is just the set of all
integer combinations of some basis vectors — think of an infinite grid of points,
possibly tilted. LWE is equivalent to a problem about these grids called the
**Shortest Vector Problem**: given a badly-skewed grid, find the shortest vector in
it. Easy in 2 dimensions you can draw on paper. Catastrophically hard in 500
dimensions. That's the arena.

## Part 6: Meet the New Standards

In August 2024, NIST finalized the first post-quantum standards, both built on
Module-LWE (a compact, practical variant of the noise idea):

### ML-KEM — the new key exchange ([FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf))

Replaces Diffie-Hellman/ECDH for establishing shared secrets:

```
Alice's keypair:  public (A, b = A·s + e),  secret s

Bob encrypts a shared secret K:
  picks randomness, computes ciphertext c — essentially another
  noisy equation that only "unmixes" correctly with knowledge of s

Alice decrypts:   strips the noise using s, recovers K

Attacker sees:    A, b, c — and faces the LWE problem
```

### ML-DSA — the new signature ([FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf))

Replaces RSA/ECDSA signatures: the signature is a vector satisfying a lattice
equation that only the secret holder can produce quickly, but anyone can verify
with the public key.

### The honest trade-offs

| | ECC-256 | ML-KEM-768 / ML-DSA-65 |
|---|---|---|
| Public key | 32 bytes | ~1,200–2,000 bytes |
| Signature/ciphertext | 64 bytes | ~3,300 bytes |
| Quantum-resistant | ❌ | ✅ |

Keys are **30–50× larger**. Handshakes get heavier. Protocol designers spent years
re-engineering TLS to accommodate this. That's the price of quantum resistance.

## Part 7: How the Transition Actually Works

Nobody flips a switch on billions of devices. The bridge is **hybrid
cryptography**:

```
Shared secret = KDF( classical_secret  ‖  post-quantum_secret )
```

Today's TLS connections in major browsers already negotiate **X25519MLKEM768** — a
key exchange combining an elliptic-curve secret *and* a lattice secret, with both
required. If either one falls, the connection stays secure. You get quantum
protection *now* without betting everything on brand-new math. The details are
specified by the IETF in
"[X25519Kyber768Draft00 hybrid post-quantum key agreement](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-kyber/)"
and its successor hybrids.

## Conclusion: The Endless Game

The history of cryptography is a relay race between lock-builders and
lock-breakers:

- Letters → broken by frequency analysis
- Enigma → broken by early computing
- RSA/ECC → to be broken by quantum computing
- Lattices and noise → waiting for their challenger

What makes this moment unusual is that we're breaking our own locks *before* the
attacker exists — a rare act of preemptive humility in security engineering. And
the mathematics that replaces the old guard is, fittingly, built on the idea that
has always defeated clever analysis: **a well-placed bit of noise.**

---

*Further reading:* the
[NIST post-quantum standards — FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf),
[FIPS 204](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf), and
[FIPS 205](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) (free PDFs) —
[Shor's 1994 paper](https://ieeexplore.ieee.org/document/365700), the original
[Regev LWE paper (2005)](https://cims.nyu.edu/~regev/papers/qcrypt.pdf),
[the original RSA paper (1978)](https://people.csail.mit.edu/rivest/Rsapaper.pdf), and
[Daniel J. Bernstein's blog](https://blog.cr.yp.to/) for colorful commentary on all
of it.*
