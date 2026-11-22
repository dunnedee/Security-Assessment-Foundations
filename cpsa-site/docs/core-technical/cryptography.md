# Cryptography fundamentals

## The concept

Cryptography provides three things: **confidentiality** (keeping data secret),
**integrity** (detecting tampering) and **authentication** (proving who
something came from). You don't need to be a mathematician, but you do need to
know what each tool is for and how weak choices or misconfigurations undermine
the protection it is meant to give.

One distinction to get straight early, because it trips people up constantly:

- **Encoding** (like Base64) just changes the format of data. It is reversible
  by anyone and provides **no** security. Treating Base64 as if it hides
  anything is a classic mistake.
- **Encryption** protects data so that only someone with the key can read it.
- **Hashing** is a one way fingerprint, covered on the
  [hashing page](hashing.md).

## Symmetric vs asymmetric encryption

These are the two families of encryption, and the difference comes down to the
keys.

![Symmetric encryption uses one shared key; asymmetric uses a public and private key pair](../assets/images/symmetric-asymmetric.svg)

### Symmetric encryption

A single shared key both encrypts and decrypts. It is fast and well suited to
bulk data.

- Examples: **AES** (modern, strong), DES and 3DES (legacy, weak or retired).
- The catch: both parties need the same key, so **key distribution** is the hard
  part. How do you get the shared key to the other side safely in the first
  place?

### Asymmetric encryption

A key pair: a **public key** that can be shared freely, and a **private key**
kept secret. Data encrypted with one can only be decrypted with the other.

- Examples: **RSA**, **ECC** (elliptic curve, strong at smaller key sizes), and
  Diffie-Hellman (used to agree a key).
- It is much heavier on computation than symmetric, so it is normally used to
  set things up rather than to encrypt everything.

### How they work together

Real protocols use both, which is the key insight. Asymmetric cryptography
solves the key distribution problem by safely agreeing a shared symmetric
session key, and then the fast symmetric cipher encrypts the actual traffic.
That is, in essence, what happens every time you open an HTTPS connection: a bit
of asymmetric work up front, then symmetric encryption for the session.

## Integrity and authentication

Encryption on its own does not prove data wasn't altered, or who sent it. Other
tools cover that:

- **Hashing** produces a fixed size fingerprint of data. Any change to the input
  changes the output, so it detects tampering.
- **Message authentication codes (MACs)** and **digital signatures** combine
  hashing with a key, proving both integrity and origin.
- **Certificates** bind a public key to an identity, vouched for by a trusted
  certificate authority. This is the basis of trust on the web: your browser
  trusts a site's certificate because a CA it already trusts signed it.

## Transport security: TLS and SSL

**TLS** is the modern protocol that secures data in transit, most visibly as the
"S" in HTTPS. **SSL** is its obsolete predecessor and should not be in use
anywhere now. TLS negotiates which algorithms both sides will use, authenticates
the server through its certificate, and sets up an encrypted channel.

That negotiation step is where a lot of real world weakness lives. If a server
still permits old protocol versions or weak cipher suites, the security of a
connection drops to the weakest option it will accept, because an attacker can
push both sides down to it. This is the idea behind a **downgrade** attack.

## How cryptographic weakness shows up in an assessment

Assessors rarely break strong, correctly used cryptography. They find it used
badly. The common themes:

- **Obsolete algorithms** still in use, such as DES, RC4, MD5 or SSL.
- **Weak configuration**, where a service still accepts outdated protocol
  versions or weak ciphers and so can be negotiated down.
- **Unencrypted sensitive data**, in transit or at rest.
- **Poor key and certificate management**: expired certificates, self signed
  where it shouldn't be, or private keys that aren't properly protected.
- **Known implementation flaws** with names like Heartbleed, POODLE and BEAST,
  which come from specific protocol or library weaknesses rather than the
  underlying maths being wrong.

## Remediation themes

- **Use current, well regarded algorithms** and retire deprecated ones.
- **Configure strongly.** Disable old protocol versions and weak ciphers so a
  connection can't be negotiated down.
- **Encrypt sensitive data** both in transit and at rest.
- **Manage keys and certificates properly:** protect private keys, rotate and
  renew, and use trusted authorities.
- **Keep libraries patched.** Many famous cryptographic failures were fixed by a
  simple update.

## Quick reference

### Algorithms at a glance

| Algorithm | Type | Standing |
|---|---|---|
| **AES** | Symmetric | Strong, the modern standard |
| DES | Symmetric | Obsolete (key too short) |
| 3DES | Symmetric | Legacy, superseded by AES |
| RC4 | Symmetric (stream) | Broken, avoid (was used in WEP) |
| **RSA** | Asymmetric | Widely used, needs large keys |
| **ECC** | Asymmetric | Efficient, strong at smaller key sizes |
| Diffie-Hellman | Asymmetric (key exchange) | Agrees shared keys securely |
| MD5 | Hash | Broken (collisions), not for security |
| SHA-1 | Hash | Deprecated |
| **SHA-256 / SHA-512** | Hash | Current general purpose hashes |
| **bcrypt / scrypt / Argon2** | Password hash | Purpose built, deliberately slow |

### Cryptographic protocols

| Protocol | Secures |
|---|---|
| TLS (SSL is its obsolete predecessor) | Web and other traffic in transit |
| IPsec | VPNs and IP layer traffic |
| SSH | Encrypted remote administration |
| S/MIME, PGP | Email and files |
| Kerberos | Authentication within networks |

### Attacks and defences

| Attack | Idea | Defence |
|---|---|---|
| Brute force | Try every key | Strong algorithms, long keys |
| Man-in-the-middle | Intercept or alter in transit | TLS with proper authentication |
| Collision | Two inputs, same hash | Use SHA-256/512, not MD5 or SHA-1 |
| Downgrade | Force a weaker option | Disable weak protocols and ciphers |
| Side-channel | Infer keys from behaviour or timing | Vetted implementations, hardening |

!!! note "Check your understanding"
    - Why is Base64 encoding not a security control?
    - Why is asymmetric encryption normally used to set up a symmetric key
      rather than to encrypt all the data itself?
    - If a server supports both a strong modern cipher and an old weak one, what
      decides the actual security of a given connection?
    - Why is "the maths is sound" not the same as "the system is secure"?
