# AES, Post-Quantum Cryptography, and GPG in 2026

2026年12月20日 · @EV

## Introduction: Three Layers, Three Clocks

Every secure system you use today is built from three layers, and in late 2026 each layer is running on a different clock.

At the bottom sits symmetric encryption, where AES does almost all of the actual work. It is the oldest, most heavily studied layer, and the quantum threat to it is real but modest. In the middle sits public-key cryptography: RSA, Diffie-Hellman, elliptic curves. This is the layer that Shor’s algorithm breaks outright, and it is where post-quantum cryptography (PQC) lives. At the top sit the tools people actually touch. GPG is the most famous of them: a format, a key model and a trust model that glue the first two layers together for email, files and software signing.

The central claim of this article is simple. AES is not the problem. The public-key layer is the problem, and PQC is the fix. GPG is where the practical mess is, because the OpenPGP world split into two incompatible camps just as the post-quantum transition began.

Here is the whole picture on one screen.

```
LAYER        JOB                    QUANTUM IMPACT        2026 ACTION
-----------  ---------------------  --------------------  ------------------
AES          bulk encryption        Grover: less margin   prefer AES-256
PQC          key exchange, signing  Shor: broken outright deploy hybrids now
GPG/OpenPGP  email, files, packages format + trust issue   pick a camp, test
```

The facts that frame the rest of the article are recent, and several of them moved in the last twelve months.

- NIST published its first three PQC standards in August 2024: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA).
- In May 2025, Craig Gidney of Google Quantum AI estimated that a 2048-bit RSA integer could be factored in under a week by a quantum computer with fewer than one million noisy qubits, a 20-fold drop from his 2019 estimate.
- In mid-2026, the IETF published RFC 9980 (the document is dated May 2026), the standard for post-quantum cryptography in OpenPGP.
- On October 27, 2026, NIST published the final version of NIST IR 8547, its transition plan: quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035.

None of this means a cryptographically relevant quantum computer exists today. It does not. What it means is that the migration clock is now set by policy and by the shelf life of your data, not by the day the first big machine is switched on.

This article is organized in three parts. Part I covers AES: how it works, which modes to use, how it fails in practice, and what Grover’s algorithm really does to it. Part II covers PQC: the threat model, the NIST algorithms, hybrid deployment and the real migration deadlines. Part III covers GPG: its history, its genuine weaknesses, the LibrePGP versus OpenPGP split, and what post-quantum encryption looks like in a keyring today. A short playbook closes the piece.

All tables are plain text in code blocks, so they render the same everywhere. Status information is current as of December 20, 2026. Where a standard is still a draft, the text says so.

## Part I: AES, the Cipher That Will Not Retire

AES is the most widely deployed cipher in history. It sits in every TLS connection, in dedicated instructions on nearly every modern CPU, in disk encryption (BitLocker, FileVault, LUKS), in Wi-Fi, in cellular networks and in cloud key management. It is also inside OpenPGP, where GnuPG’s default preference list puts AES-256 first.

That ubiquity is the reason Part I comes first. Whatever happens to RSA and elliptic curves, the data itself is still encrypted with AES.

### Where AES Came From

In 1997 NIST opened a public competition to replace DES. Fifteen candidates entered in 1998. Five finalists remained in 1999: MARS, RC6, Rijndael, Serpent and Twofish. On October 2, 2000, NIST selected Rijndael, designed by the Belgian cryptographers Joan Daemen and Vincent Rijmen. It became FIPS 197 in November 2001.

Two details are worth keeping in mind. First, Rijndael and AES are not identical. Rijndael supports several block sizes; AES fixes the block at 128 bits and offers three key sizes. Second, the competition was open. Every candidate was attacked in public for years, which is the main reason AES earned trust instead of merely demanding it.

In 2003 the NSA approved AES for US classified data: 128-bit keys up to SECRET, and 192-bit or 256-bit keys up to TOP SECRET. That decision is why AES-256 became the default in so many policies.

### The Parameters

```
PARAMETER        AES-128   AES-192   AES-256
---------------  --------  --------  --------
block size       128 bit   128 bit   128 bit
key size         128 bit   192 bit   256 bit
rounds           10        12        14
round keys       11        13        15
schedule words   44        52        60
```

The block is always 128 bits, arranged as a 4 by 4 matrix of bytes called the state. Only the key size and the number of rounds change.

### Inside One Round

AES is a substitution-permutation network. Every full round applies four steps to the state.

```
STEP         WHAT IT DOES                      PURPOSE
-----------  --------------------------------  ------------------
SubBytes     S-box on each byte: inverse in    non-linearity
             GF(2^8), then an affine map
ShiftRows    rotate row i left by i bytes      mixes across cols
MixColumns   multiply each column by a fixed   mixes within cols
             MDS matrix over GF(2^8)
AddRoundKey  XOR the state with a round key    key dependence
```

The final round skips MixColumns. An initial AddRoundKey is applied before round one.

The design follows what Daemen and Rijmen call the wide trail strategy. SubBytes provides confusion with a carefully chosen inverse map. ShiftRows and MixColumns together guarantee that after two rounds every output byte depends on all 16 input bytes, and that any differential or linear trail across four rounds must activate at least 25 S-boxes. That bound is what lets the designers prove resistance to differential and linear cryptanalysis without relying on luck.

The key schedule expands the key into round keys using byte rotation, the same S-box and round constants. It is simple and fast. It is also the part of AES that cryptanalysts have criticized most, as the next section shows.

### The Attacks That Exist, and Why They Do Not Matter

After more than two decades of public analysis, there is no practical attack on full-round AES. The best published results are theoretical.

```
ATTACK                        TARGET     COST (approx)   PRACTICAL?
----------------------------  ---------  --------------  ----------
biclique (2011)               AES-128    2^126.1         no
biclique (2011)               AES-256    2^254.4         no
related-key (2009)            AES-256    2^99.5          no, needs
                                                         related keys
brute force                   AES-128    2^128           no
```

The biclique attack of Bogdanov, Khovratovich and Rechberger improved on brute force by a factor of about four for AES-128. That is a curiosity, not a threat. The related-key attacks of Biryukov and Khovratovich against full AES-192 and AES-256 require an attacker who can get encryptions under keys that are mathematically related to the target key. Properly designed protocols never give an attacker that power. They do show that the AES-256 key schedule is weaker than its key size suggests, which is a point worth remembering when someone says AES-256 is simply twice as strong as AES-128.

The lesson for practitioners is that AES breaks almost never happen in the cipher. They happen around it: in modes, nonces, padding, key handling and implementations. That is the subject of the next section.

### Why AES Alone Is Not an Encryption Scheme

AES maps one 128-bit block to another 128-bit block under a key. That is all it does. To encrypt a file, a network stream or a disk, you need a mode of operation, and almost every real-world AES failure of the last twenty years is a failure of the mode, the nonce or the surrounding protocol.

### The Classic Modes and How They Fail

**ECB** encrypts each block independently, so identical plaintext blocks produce identical ciphertext blocks. The structure of the data shows through. The famous encrypted-penguin image is the standard demonstration. ECB has no legitimate use for data longer than one block.

**CBC** chains blocks together and needs a random, unpredictable IV plus padding. The padding is the problem. Vaudenay showed in 2002 that if a system reveals whether padding was valid, an attacker can decrypt data without the key. POODLE and Lucky13 were later variants. TLS 1.3 removed CBC entirely and allows only authenticated modes.

**CTR** turns AES into a stream cipher by encrypting a counter. It is fast and parallel, but it is malleable: flipping a bit in the ciphertext flips the same bit in the plaintext, and nothing detects it. It also fails completely if a nonce and key pair is ever reused, because two messages XOR to the XOR of their plaintexts.

**XTS** is the standard for disk encryption (BitLocker, FileVault, LUKS). It uses a per-sector tweak and has no authentication, which is acceptable for disks only because there is nowhere to store a tag.

The common thread is that confidentiality without integrity is fragile. Modern designs encrypt and authenticate in one step.

```
MODE      AUTH  NONCE/IV RULE       TYPICAL USE           VERDICT
--------  ----  ------------------  --------------------  -----------
ECB       no    none                nothing sensible      never
CBC       no    random, unpredict.  legacy TLS, old files avoid
CTR       no    unique per key      building block        add a MAC
XTS       no    per-sector tweak    disk encryption       disks only
GCM       yes   unique, 96-bit      TLS 1.3, IPsec, SSH   default
GCM-SIV   yes   unique, forgiving   storage, key wrap     niche
CCM       yes   unique              Wi-Fi, BLE, IoT       legacy
AEGIS     yes   unique              fast AEAD, RFC 10032  new
```

### AES-GCM and Its Sharp Edges

Galois/Counter Mode (NIST SP 800-38D, 2007) is CTR encryption plus a polynomial hash called GHASH over GF(2^128). It is the default in TLS 1.3, IPsec, SSH and most cloud APIs. It is fast because Intel and ARM CPUs have carry-less multiplication instructions that accelerate GHASH alongside the AES instructions.

GCM is excellent when used inside its limits and brittle outside them.

```
LIMIT                       VALUE                   WHY
--------------------------  ----------------------  -------------------
recommended nonce           96 bits                 fast path, no hash
recommended tag             128 bits                forgery resistance
random nonces per key       2^32 messages           birthday collision
max plaintext per message   2^39 - 256 bits (64GiB) counter width
nonce reuse                 catastrophic            leaks auth key
```

The nonce rule deserves emphasis. If the same key and nonce encrypt two messages, an attacker learns the XOR of the plaintexts and can also recover the GHASH authentication key, which allows forgeries. This is Joux’s forbidden attack from 2006, and researchers have found real HTTPS servers repeating GCM nonces in the wild. Random 96-bit nonces are safe only up to about 2^32 messages per key, which is why high-volume systems use counters or derive a fresh key per message.

Short tags are the second trap. Truncating the tag to 32 or 64 bits makes forgery dramatically cheaper. NIST’s pending revision of SP 800-38D removes support for tags shorter than 96 bits.

The third trap is subtler: GCM is not key-committing. A single ciphertext can be crafted to decrypt successfully under two different keys. This enabled the “invisible salamanders” attack on Facebook’s message franking in 2017 to 2018 and the partitioning oracle attacks on password-based encryption presented at USENIX Security 2021. If your protocol assumes that a valid decryption proves which key was used, GCM does not give you that for free.

### Beyond GCM

The ecosystem is moving in several directions at once.

- **AES-GCM-SIV** (RFC 8452) is nonce-misuse resistant. A repeated nonce leaks only whether two messages were identical, not the key or the authentication state. It is the safer choice when nonce discipline is hard, such as in distributed storage and key wrapping.
- **ChaCha20-Poly1305** (RFC 8439) is the standard alternative on hardware without AES instructions.
- **AEGIS** is a family of AES-round-function AEADs. The CFRG published it as RFC 10032 in September 2026, as an informational document rather than an Internet standard. It is much faster than GCM on modern CPUs, and the AEGIS-256 variant tolerates random nonces.
- **Wide-block AES.** In December 2024 NIST proposed standardizing Rijndael-256, a variant with a 256-bit block and 256-bit key. At a January 2026 NIST talk the agency confirmed it is proceeding. The motivation is simple: a 128-bit block runs into birthday limits at very high data volumes. In June 2026 NIST published a second pre-draft for the SP 800-38D revision that includes a wider GCM variant, wGCM, built on Rijndael-256.

NIST has also said its direction includes misuse-resistant and key-committing authenticated encryption, which is an open admission that plain GCM is no longer the end of the road.

### What to Use

- Default to AES-256-GCM or ChaCha20-Poly1305 through a high-level library. Never assemble modes yourself.
- Never reuse a nonce. Use a counter you control, or an extended-nonce construction, or switch to GCM-SIV.
- Keep tags at 128 bits.
- Do not use CBC or ECB for new designs.
- If a ciphertext must bind to a specific key, add key commitment explicitly.

### Hardware, Side Channels and Implementation

The mathematics of AES has held up for a quarter century. Implementations have not always done as well.

#### Hardware Acceleration

Intel shipped the AES-NI instruction set with its Westmere processors in 2010. ARMv8 added cryptography extensions, and newer x86 chips add VAES, which processes several blocks per instruction using vector registers. With these instructions, AES-GCM runs at several gigabytes per second per core, and the encryption cost of a TLS connection becomes negligible.

Hardware support is also a security feature. The AES instructions execute in constant time, with no data-dependent memory lookups, so they close the most important software side channel.

#### The Cache-Timing Problem

Fast software AES traditionally uses large lookup tables, called T-tables, that combine SubBytes, ShiftRows and MixColumns. Which table entries get touched depends on the secret key and the data, and that leaves traces in the CPU cache. Bernstein demonstrated remote timing attacks against OpenSSL’s AES in 2005, and Osvik, Shamir and Tromer published practical cache attacks in 2006. Shared hosts, browsers and cloud virtual machines have kept these attacks relevant ever since.

There are three accepted defenses.

```
DEFENSE            HOW IT WORKS                   COST
-----------------  -----------------------------  --------------------
AES-NI / ARM CE    dedicated constant-time ops    needs CPU support
bitslicing         boolean circuits, no tables    slower, wants batches
vector permutes    byte shuffles replace lookups  needs SIMD support
```

On embedded devices, the threats shift to power analysis (differential power analysis, Kocher et al., 1999) and fault injection. These need masking and hardening in the chip design, not just careful code.

A 2026 paper on optimizing Rijndael-256 illustrates how fragile implementation knowledge is. The wide variant uses a 4 by 8 state and different ShiftRows offsets, which invalidates assumptions behind many AES-specific optimizations. New primitives mean new implementation work, and new implementation work means new bugs.

#### Choosing a Key Size

```
CHOICE    CLASSICAL  NIST PQC CATEGORY  WHEN TO PICK IT
--------  ---------  -----------------  ---------------------------
AES-128   128 bit    1                  speed-critical, short-lived
AES-192   192 bit    3                  rare, poor library support
AES-256   256 bit    5                  long-lived data, compliance
```

AES-128 is not broken, and it is not broken by quantum computers in any practical sense, as Part I’s final section shows. AES-256 costs about 40 percent more rounds (14 against 10), which is almost always affordable. For data that must stay secret for decades, and wherever policy asks for it, use AES-256. The NSA’s CNSA 2.0 suite requires 256-bit keys for all classification levels.

The key size you choose matters far less than where the key comes from. A 256-bit AES key derived from a passphrase with 40 bits of entropy has 40 bits of strength. For passwords, use a memory-hard function such as Argon2 or scrypt, and for deriving multiple keys from one secret, use HKDF with distinct context labels.

#### A Short List of Implementation Rules

- **Use a vetted library.** OpenSSL, BoringSSL, libsodium, Go’s crypto package and the Rust ecosystem’s audited crates all use hardware instructions where available. A hand-written AES is almost always a side-channel liability.
- **Generate nonces and IVs from the operating system’s CSPRNG**, and beware of virtual machine snapshots and forked processes that can replay the same random state.
- **Respect data limits.** With a 128-bit block, birthday effects appear around 2^64 blocks, and GCM’s practical limits are far lower. Rekey long-lived streams.
- **Separate keys by purpose.** One key for one job, derived through a KDF with a context string.
- **Remember compression.** Compressing before encrypting leaks information through ciphertext length, the idea behind CRIME and BREACH. OpenPGP compresses before encrypting by default, which becomes relevant in Part III.

### AES and the Quantum Computer

There are two quantum algorithms that matter for cryptography, and they are very different.

Shor’s algorithm (1994) solves factoring and discrete logarithms in polynomial time. It destroys RSA, Diffie-Hellman and elliptic curves outright. Grover’s algorithm (1996) searches an unstructured space of N items in about the square root of N steps. Applied to a block cipher, it turns a search over 2^128 keys into roughly 2^64 quantum iterations.

That sentence is where the popular claim comes from: quantum computers halve the key length, so AES-128 becomes 64-bit security and AES-256 becomes 128-bit. The arithmetic is right. The conclusion is misleading, for three reasons.

#### Why Grover Is Much Weaker Than It Sounds

**Grover does not parallelize well.** Shor’s algorithm gets its power from a single long, structured computation. Grover’s iterations must run one after another. If you split the search across K quantum computers, you finish only about the square root of K times faster, not K times faster. A classical brute-force search scales linearly with the number of machines. A Grover search does not.

**Each iteration is expensive.** Every Grover step has to evaluate a full reversible AES circuit, including the work to undo it. That circuit has thousands of logical gates and depth in the thousands of layers. NIST’s PQC security categories account for this by capping the circuit depth an attacker may run serially, using a parameter called MAXDEPTH with values of 2^40, 2^64 and 2^96.

**Logical gates are not physical gates.** Every logical operation on an error-corrected machine costs many physical qubit operations.

Published circuit work has steadily reduced these costs, but only modestly. In 2020, Jaques, Naehrig, Roetteler and Virdia built the full Grover oracle for AES-128, -192 and -256 and lowered the cost estimates NIST had used. A 2025 paper in IACR Communications in Cryptology pushed further, estimating about 2^156 quantum gates for AES-128, 2^221 for AES-192 and 2^286 for AES-256. These are improvements measured in a few bits, not in orders of magnitude.

A rough order-of-magnitude calculation shows what that means. AES-128 needs about 2^63.6 sequential Grover iterations. With a reversible AES circuit of a few thousand layers per iteration, the serial depth lands near 2^75 logical steps. At a generous one microsecond per step, one machine would run for around a billion years. Because parallelism buys only a square-root speedup, finishing in a single year would take on the order of 10^18 machines. These figures are back-of-envelope estimates built on published circuit sizes, so read them for their shape, not their digits.

The UK NCSC made the same point in a paper for NIST’s fifth PQC standardization conference in 2024: counting queries alone, Grover halves the key length, but that view ignores circuit costs and the poor parallelization of the algorithm.

#### Putting the Two Threats Side by Side

```
TARGET      ATTACK  SPEEDUP      RESOURCE ESTIMATE            VERDICT
----------  ------  -----------  ---------------------------  --------
RSA-2048    Shor    polynomial   <1M noisy qubits, <1 week    broken
secp256k1   Shor    polynomial   <500k qubits, minutes        broken
AES-128     Grover  square root  ~2^75 serial depth           holds
AES-256     Grover  square root  ~2^128 iterations, far more  holds
```

The RSA figure is Craig Gidney’s May 2025 estimate. The elliptic-curve row is a March 2026 Google Quantum AI estimate for the secp256k1 curve, which cut resource needs roughly tenfold compared with earlier work. P-256 is in the same family of problem. These numbers describe machines that do not exist yet, but they move the planning horizon in only one direction: closer.

The contrast in the table is the whole argument of this article. Public-key cryptography faces an algorithm that breaks it. Symmetric cryptography faces an algorithm that taxes it.

#### What the Standards Say

- NIST IR 8547, finalized on October 27, 2026, states that NIST does not expect to need to transition away from its symmetric standards as part of the PQC migration. It maps AES-128, AES-192 and AES-256 to security categories 1, 3 and 5.
- NSA’s CNSA 2.0 requires AES-256 at all classification levels. That is a policy choice for margin and simplicity, not a statement that AES-128 is broken.
- Sequoia PGP’s author, writing in November 2025, notes that AES-128 is considered secure and that ML-KEM-768 is probably sufficient on that basis.

Two smaller caveats are worth knowing. Simon’s algorithm can break some MAC and mode constructions, but only if the attacker can query the honest device with quantum superpositions, which is not how deployed systems work. And quantum collision search against hash functions is not meaningfully cheaper than classical search once memory costs are counted, so SHA-256 and SHA-3 remain fine; CNSA 2.0 simply specifies SHA-384 or SHA-512 for margin.

#### The Practical Conclusion for Part I

Keep AES. Prefer AES-256 for long-lived data. Fix your nonces and your modes, because that is where AES actually breaks. And turn your attention to the question that actually matters: how the AES key gets to the other side. In every system built on RSA or elliptic-curve key exchange, a quantum computer attacks the key transport, recovers the AES key, and the cipher’s strength becomes irrelevant. That is Part II.

## Part II: Post-Quantum Cryptography

### The Threat Model: Two Different Deadlines

Post-quantum cryptography means classical algorithms, running on ordinary computers, that are believed to resist attack by both classical and quantum machines. It is not quantum cryptography. No quantum hardware is needed to use it.

The threat splits into two problems with very different urgency.

**Harvest now, decrypt later (HNDL).** An adversary records encrypted traffic today and stores it. When a cryptographically relevant quantum computer (CRQC) arrives, the adversary decrypts the archive. Anything protected by RSA or elliptic-curve key exchange is exposed, retroactively. This risk exists today, for any data that will still be sensitive in 10 to 20 years: state secrets, medical records, long-lived business data, journalists’ sources.

**Forge later.** Signatures only matter at the moment they are checked. A quantum attacker cannot go back and forge a certificate that was verified in 2024. But once a CRQC exists, it can forge new signatures, impersonate servers, and sign malicious software updates. The urgency here is tied to when the machine appears, plus the long time it takes to replace trust anchors, root certificates and firmware signing keys.

Cloudflare’s analysis of the 2026 US executive order makes the same split: encryption is needed today to stop HNDL, while authentication is needed once the quantum risk materializes, but the migration is long enough that both must proceed in parallel.

### How Close Is the Machine?

Nobody knows, and anyone claiming a date is guessing. What can be tracked are resource estimates, which only ever move down.

```
YEAR  TARGET       ESTIMATE                    SOURCE
----  -----------  --------------------------  -----------------------
2012  RSA-2048     ~1 billion physical qubits  early estimates
2019  RSA-2048     20 million physical qubits  Gidney, Ekera
2025  RSA-2048     <1 million, <1 week         Gidney (Google)
2026  secp256k1    <500k physical qubits       Google Quantum AI
```

Craig Gidney’s May 2025 paper describes a 20-fold reduction from his own 2019 estimate, coming from better algorithms and better error correction. The March 2026 Google paper on 256-bit elliptic curves found a roughly tenfold drop in the circuit cost compared with earlier work. Other groups have published even more aggressive hardware-specific estimates for elliptic curves, though these depend on architectures that are still unproven, so treat them as indications of direction, not as forecasts.

Current hardware is nowhere near these sizes. Machines with usable error rates are in the range of hundreds to low thousands of qubits. The gap is still enormous. But the lesson of the last decade is that the gap is closing from both sides: hardware improves, and the attack circuits get cheaper. Planning around a single date is the wrong approach. Planning around the shelf life of your data and the length of your migration is the right one.

### The NIST Process: Eight Years in Brief

NIST launched its post-quantum standardization project in 2016 and received 82 submissions in late 2017 (69 accepted as complete). Public analysis narrowed them over three rounds. The process also produced a famous casualty: SIKE, a candidate based on isogenies, was broken in 2022 by a classical attack that ran on a single laptop core in about an hour. That episode is the best argument for keeping hybrids and backups.

```
DATE        MILESTONE
----------  ----------------------------------------------------------
Dec 2016    NIST issues call for proposals
Jul 2022    Round 3 winners: Kyber, Dilithium, Falcon, SPHINCS+
Aug 13 2024 FIPS 203 (ML-KEM), 204 (ML-DSA), 205 (SLH-DSA) final
Mar 11 2025 HQC selected as backup KEM
Sep 18 2025 SP 800-227 final (recommendations for KEMs)
Jun 22 2026 US Executive Order 14412; OMB memo M-26-15 on Jun 24
Oct 27 2026 NIST IR 8547 final (transition schedule)
Dec 2026    FIPS 206 (FN-DSA) and FIPS 207 (HQC): no public draft yet
```

The final row matters. As of December 2026, NIST has published three post-quantum standards. The fourth, FN-DSA (based on Falcon), was submitted for approval in August 2025 but has not appeared even as a public draft. In September 2026, NIST floated a revised plan that specifies fixed-point arithmetic for key generation and signing, because floating-point arithmetic is hard to implement safely and hard to validate. The HQC standard, expected to be FIPS 207, also has no public draft. Anyone who says all five NIST algorithms are standardized is wrong.

### Three Families of Hard Problems

All the NIST schemes rest on problems that are not known to be easy for quantum computers.

```
FAMILY      HARD PROBLEM               NIST SCHEMES          MATURITY
----------  -------------------------  --------------------  ----------
lattices    Module-LWE / SIS / NTRU    ML-KEM, ML-DSA, FN-DSA  newer
hash-based  preimage resistance        SLH-DSA, LMS, XMSS    very old
code-based  decoding random codes      HQC                   old
```

The lattice family dominates because it offers the best combination of key size and speed. Its weakness is concentration risk: two of the three standardized schemes plus the Falcon-based one all depend on related structured-lattice assumptions. The hash-based and code-based schemes exist to diversify that bet. Part II continues with what each scheme actually looks like.

### The Algorithms

The first rule of reading PQC specifications: the sizes are the story. Post-quantum keys and signatures are much larger than their elliptic-curve predecessors, and that single fact drives most deployment decisions.

```
SCHEME          TYPE       PUBLIC KEY   CIPHERTEXT/SIG   STATUS
--------------  ---------  -----------  ---------------  ----------
X25519          ECDH       32 B         32 B             classical
Ed25519         signature  32 B         64 B             classical
RSA-2048        both       256 B        256 B            classical
ML-KEM-512      KEM        800 B        768 B            FIPS 203
ML-KEM-768      KEM        1,184 B      1,088 B          FIPS 203
ML-KEM-1024     KEM        1,568 B      1,568 B          FIPS 203
ML-DSA-44       signature  1,312 B      2,420 B          FIPS 204
ML-DSA-65       signature  1,952 B      3,309 B          FIPS 204
ML-DSA-87       signature  2,592 B      4,627 B          FIPS 204
SLH-DSA-128s    signature  32 B         7,856 B          FIPS 205
SLH-DSA-128f    signature  32 B         17,088 B         FIPS 205
SLH-DSA-256s    signature  64 B         29,792 B         FIPS 205
FN-DSA-512      signature  897 B        ~666 B           draft
FN-DSA-1024     signature  1,793 B      ~1,280 B         draft
```

Sizes are in bytes. The FN-DSA rows are from the Falcon specification and may change in the final FIPS 206.

#### ML-KEM (FIPS 203): The Key Exchange Workhorse

ML-KEM is the standardized form of CRYSTALS-Kyber. It is a key encapsulation mechanism (KEM), which is a slightly different interface from Diffie-Hellman. In a KEM, one party generates a key pair and publishes the encapsulation key. The other party runs Encapsulate on that public key, getting a shared secret and a ciphertext. It sends the ciphertext. The key pair owner runs Decapsulate to recover the same secret.

Security rests on the Module Learning With Errors problem. The scheme is fast, often faster than X25519, and the keys are around a kilobyte. There are three parameter sets. ML-KEM-768 (NIST category 3) is the common default in browsers and SSH. ML-KEM-1024 (category 5) is what NSA’s CNSA 2.0 requires.

Two practical notes. ML-KEM does not authenticate anyone: it gives you a shared secret, not an identity. And early implementations suffered timing bugs, notably the KyberSlash vulnerabilities disclosed in 2023 and 2024, where a division instruction leaked secret-dependent timing. That is a reminder that new algorithms get new implementation bugs.

#### ML-DSA (FIPS 204): The General-Purpose Signature

ML-DSA, from CRYSTALS-Dilithium, is the signature scheme most deployments will use. It is lattice-based, uses the Fiat-Shamir with aborts paradigm, and has reasonable speed. Its cost is size: a 65-level signature is 3,309 bytes and a public key is 1,952 bytes, compared with 64 and 32 bytes for Ed25519. NSA’s CNSA 2.0 requires ML-DSA-87.

Signature size is the main obstacle to post-quantum certificates on the web. A TLS handshake sends a chain of several signatures and keys. With ML-DSA, that chain grows by many kilobytes, which is why Chrome’s team announced in February 2026 that it has no immediate plan to add traditional post-quantum X.509 certificates to its root store and is working on Merkle Tree Certificates instead.

#### SLH-DSA (FIPS 205): The Conservative Backup

SLH-DSA, formerly SPHINCS+, is built only from hash functions. Its security assumption is about as plain as cryptography gets: the hash function resists preimage attacks. If lattices turn out to be weaker than hoped, SLH-DSA is unaffected.

The price is large signatures (about 8 to 30 kilobytes) and slow signing. RFC 9980 puts SLH-DSA signing at roughly 100 to over 2,000 times slower than ML-DSA-87, depending on the variant. It suits infrequent, high-value signatures such as software releases and root keys, not high-volume signing.

Related hash-based schemes, LMS and XMSS (NIST SP 800-208), are stateful: the signer must never reuse a one-time key, and state management is the entire difficulty. They are approved for firmware signing, including in CNSA 2.0, but a backup restored from an old snapshot can silently destroy their security.

#### FN-DSA (FIPS 206, Draft): Small Signatures, Hard Implementation

FN-DSA is the name for Falcon. It has the smallest lattice signatures (about 666 bytes at the lowest level) but requires Gaussian sampling and floating-point arithmetic, which is hard to implement in constant time and hard to validate across platforms. That difficulty is exactly what has slowed the standard. NIST’s September 2026 plan to use fixed-point arithmetic is an attempt to make implementations safer and verifiable.

Until FIPS 206 is final, use ML-DSA.

#### HQC (Planned FIPS 207): The Backup KEM

NIST selected HQC in March 2025 as a second KEM based on a different mathematical problem, decoding quasi-cyclic error-correcting codes. NIST was explicit that HQC is a backup, not a replacement, and that organizations should keep migrating to ML-KEM. HQC has larger keys and ciphertexts and is slower. As of December 2026, the draft standard is not public, and a TLS draft written ahead of it carries an editor’s note saying FIPS 207 has not been published even as an initial public draft.

#### A Note on Maturity

The oldest of these constructions are hash-based signatures, dating from the late 1970s. The code-based idea behind HQC dates to the same era. The lattice schemes are younger and have had far less cryptanalytic scrutiny than RSA or elliptic curves. That is not a reason to wait. It is the reason hybrids exist.

### Hybrids: Belt and Braces

A hybrid scheme runs a classical algorithm and a post-quantum algorithm in parallel and derives one key from both outputs. The result is secure as long as either component holds. NIST IR 8547 describes the idea as designed to remain secure if at least one component is secure, and also calls hybrids typically temporary measures that add complexity and risk.

The case for hybrids is straightforward. ML-KEM is new. Its mathematical foundations have had a decade of scrutiny, not four. The classical component protects you if a flaw is found in the lattice assumptions or in an implementation, and the post-quantum component protects you against a quantum attacker. SIKE, which collapsed in 2022 after being a NIST finalist, is the cautionary tale that justifies the paranoia.

The case against is cost and complexity. Hybrids need a safe combiner, larger messages, and more code. A badly designed combiner can destroy the security of both halves. Government positions also differ: some European agencies insist on hybrids, while the NSA’s CNSA 2.0 emphasizes pure ML-KEM-1024.

The most common hybrid today is X25519MLKEM768: X25519 plus ML-KEM-768. It adds roughly 2.3 kilobytes to a TLS handshake (a 1,184-byte encapsulation key and a 1,088-byte ciphertext), which is acceptable for most connections.

### What Is Actually Deployed

The key-exchange half of the migration is well advanced. The signature half has barely started.

```
SYSTEM        WHAT                          WHEN
------------  ----------------------------  --------------------------
Chrome        X25519MLKEM768 in TLS         default since late 2024
Cloudflare    >60% of client traffic PQ     Feb 2026 (over 2/3 Jun)
OpenSSL 3.5   ML-KEM/ML-DSA/SLH-DSA,        Apr 8 2025, LTS to 2030
              hybrid TLS by default
OpenSSH 10.0  mlkem768x25519-sha256 default Apr 9 2025
Signal        PQXDH + SPQR triple ratchet   SPQR announced Oct 2 2025
age 1.3.0     ML-KEM-768 + X25519 keys      Dec 27 2025
Cloudflare    hybrid ML-KEM IPsec           generally available
```

**The web.** Cloudflare Radar reports client support for post-quantum encryption rising from under 3 percent at the start of 2024 to over 60 percent by February 2026, and Cloudflare’s June 2026 analysis puts it at over two-thirds of browser traffic. Because hybrid key exchange is negotiated automatically between modern browsers and servers, adoption can move quickly once the big vendors flip defaults.

**SSH.** OpenSSH has offered post-quantum key agreement by default since 9.0 in April 2022, first with sntrup761x25519. In April 2025, version 10.0 made mlkem768x25519-sha256 the default, and 10.1 warns the user when a connection does not use a post-quantum exchange. All of OpenSSH’s post-quantum options are hybrids.

**Libraries.** OpenSSL 3.5, a long-term-support release supported until April 2030, added ML-KEM, ML-DSA and SLH-DSA and changed the default TLS key shares to offer X25519MLKEM768. Any two endpoints running it negotiate post-quantum key exchange without configuration.

**Messaging.** Signal first added PQXDH to protect the initial key agreement against harvest-now-decrypt-later. On October 2, 2025 it announced the Sparse Post-Quantum Ratchet (SPQR), which adds a third ratchet next to the classical double ratchet, so the ongoing conversation also gets post-quantum forward secrecy and post-compromise security. The design uses erasure codes to keep bandwidth manageable.

**File encryption.** The age tool added hybrid post-quantum recipients in version 1.3.0 in December 2025. Its keys use ML-KEM-768 with X25519. The recipient strings are around 2,000 characters long, and age refuses to mix post-quantum and classical recipients in one file, because mixing would let the weaker one defeat the stronger.

### The Missing Half: Authentication

Encryption is moving. Authentication is not, and the reason is size. A TLS handshake carries a certificate chain and several signatures. Replace each with ML-DSA and the handshake grows by well over ten kilobytes. That hurts mobile users, short-lived connections and Certificate Transparency logs.

Chrome’s answer, announced on February 27, 2026, is Merkle Tree Certificates. Instead of a chain of signatures, the server sends a compact inclusion proof in a tree whose head the CA signs once. Chrome is running a feasibility study with Cloudflare and plans a separate quantum-resistant root store, with a later phase targeted at the third quarter of 2027. Cloudflare says it has only recently started deploying post-quantum authentication and aims for full post-quantum security by 2029. The IETF PLANTS working group is developing the standards.

For GPG users this matters because OpenPGP is mostly a signature ecosystem: signed commits, signed packages, signed releases. The signature half is exactly where the post-quantum migration is slowest.

### The Deadlines: Policy Now Sets the Clock

For most organizations the migration date will not come from a physicist. It will come from a regulator, a customer contract or a procurement rule. Three sets of deadlines are now on the table.

```
AUTHORITY        DEADLINE            WHAT
---------------  ------------------  ------------------------------------
NIST IR 8547     after 2030          quantum-vulnerable algorithms
(Oct 27 2026)                        deprecated
                 after 2035          disallowed in NIST standards
US EO 14412      Dec 31 2030         PQ key establishment, federal HVAs
(Jun 22 2026)    Dec 31 2031         PQ signatures, same systems
                 Dec 31 2030         contractors must follow PQ FIPS
OMB M-26-15      2026 to 2035        five-phase civilian migration
(Jun 24 2026)    120 days            agency migration plans
NSA CNSA 2.0     2030 to 2033        exclusive use, by product category
EU roadmap       end of 2026         start, national plans
(Jun 2025)       end of 2030         high-risk systems done
                 end of 2035         remaining systems done
```

#### What Changed in the Final IR 8547

The 2024 draft treated the threat as graded by strength: only 112-bit parameter sets such as RSA-2048 would be deprecated after 2030, while RSA-3072, P-256 and Ed25519 would stay acceptable until 2035. The final version published on October 27, 2026 drops that distinction. It deprecates all quantum-vulnerable signature and key-establishment algorithms after 2030 and disallows them after 2035. If your roadmap treated RSA-3072 or P-256 as a bridge to 2035, that bridge is gone.

The final report maps each vulnerable algorithm to its replacement: ECDSA, EdDSA and RSA signatures move to ML-DSA, SLH-DSA, or the stateful LMS and XMSS; finite-field and elliptic-curve Diffie-Hellman move to ML-KEM, with HQC as an alternative once standardized. For symmetric cryptography and hashes, it says NIST does not expect to need to transition away.

#### What the US Executive Order Adds

Executive Order 14412, signed on June 22, 2026, sets two dated obligations for federal high-value assets and high-impact systems: post-quantum key establishment by the end of 2030 and post-quantum digital signatures by the end of 2031. It also directs the FAR Council to propose rules requiring covered contractors to comply with post-quantum FIPS by the end of 2030, which will push requirements into the private sector through procurement. The OMB memorandum M-26-15, issued two days later, lays out a five-phase schedule through 2035 and describes hybrid implementations for both key exchange and signatures. National Security Systems follow a separate track under CNSA 2.0.

### Practical Pitfalls

Migration is mostly an engineering and inventory problem. The cryptography is the easy part.

- **You cannot migrate what you cannot find.** Start with a cryptographic inventory: every place RSA, ECDH, ECDSA or DH appears, including libraries, firmware, hardware security modules, certificates, SSH keys, VPNs and signed artifacts. Many teams are surprised by how much they find.
- **Prioritize by data lifetime.** Anything that must stay confidential beyond the early 2030s and travels over public networks is already exposed to harvest-now-decrypt-later. Fix those links first. Authentication of short-lived sessions can wait.
- **Sizes break things.** Larger keys and signatures overflow fixed buffers, exceed packet sizes, break middleboxes that parse TLS ClientHello messages, and inflate logs and certificate chains. Test on real networks, not just in a lab.
- **Design for agility.** Algorithms will change again. Keep algorithm identifiers explicit, avoid hardcoding key sizes, and make it possible to roll a key type without rewriting the application.
- **Beware stateful signatures.** LMS and XMSS are secure only if each one-time key is used once. Backups, cloned virtual machines and failover can destroy that guarantee.
- **Do not downgrade yourself.** A hybrid handshake whose fallback path accepts classical-only on request gives a quantum attacker an easy lever. Decide deliberately which connections may fall back.
- **Use validated, maintained implementations.** The standards require specific, careful engineering. Prefer library implementations that follow the NIST specifications and have constant-time handling. Where regulation applies, check FIPS 140-3 validation status, since HQC cannot be validated until its standard exists.

### A Skeptic’s View, Fairly Stated

Not everyone is convinced. Peter Gutmann has called post-quantum cryptography a Heffalump, an imagined threat, and Sequoia’s author notes that critics argue the push distracts from protecting privacy against threats that exist today. Those objections have force: no CRQC exists, error-correction overhead is brutal, and plenty of breaches come from phishing, not Shor’s algorithm.

The counterargument is asymmetric cost. Migration takes a decade, harvest-now-decrypt-later is real for long-lived secrets, resource estimates fall every year, and mandates mean the migration will happen whether or not the physics cooperates. Both can be true: the threat may be distant, and the work may still be necessary now.

## Part III: GPG and OpenPGP

### Three Names, Three Different Things

People say “PGP” and “GPG” interchangeably, but they name three different layers.

- **PGP** (Pretty Good Privacy) is the original program written by Phil Zimmermann in 1991.
- **OpenPGP** is the open message format and key model, defined in IETF documents.
- **GnuPG** (GPG) is the most widely used free implementation, started by Werner Koch, with a first release on September 7, 1999.

This distinction matters more than it ever has, because in 2026 “OpenPGP” no longer means one thing.

### Timeline of the Standards

```
DOCUMENT          DATE        STATUS            WHAT IT ADDED
----------------  ----------  ----------------  ------------------------
RFC 1991          Aug 1996    informational     PGP 2.x formats, IDEA
RFC 2440          Nov 1998    proposed std      first IETF OpenPGP, v4
RFC 4880          Nov 2007    proposed std      MDC integrity, AES, SHA-2
RFC 9580          Jul 2024    proposed std      v6 keys, Ed25519, AEAD,
                                                Argon2
RFC 9980          mid-2026    proposed std      ML-KEM, ML-DSA, SLH-DSA
LibrePGP draft-06 Sep 2026    individual draft  v5 keys, GnuPG's path
```

RFC 9980 itself is dated May 2026, while several trackers list June 2026 for the IETF announcement. Either way, it is the first formal post-quantum extension of OpenPGP.

RFC 4880 governed the ecosystem for a very long time. That is both the strength and the problem. It froze in 2007 an algorithm menu that included SHA-1, CAST5, 3DES and DSA, and a design that integrity-protected encrypted data with a modification detection code built on SHA-1.

### The Split

The IETF OpenPGP working group spent years on a revision, the “crypto refresh” that became RFC 9580. In 2023, GnuPG’s maintainers and the other participants could not agree on its direction. Koch’s side published its own specification, LibrePGP, which keeps the v4 and v5 key formats and adds features without adopting the new v6 format. GnuPG’s maintainer stated in January 2024 that LibrePGP does not support v6.

The result, as of December 2026, is two camps.

```
CAMP        SPEC          KEY FORMAT  MAIN IMPLEMENTATIONS
----------  ------------  ----------  ----------------------------
IETF        RFC 9580,     v4 and v6   Sequoia, OpenPGP.js,
            RFC 9980                  Proton, Go/Java libraries
LibrePGP    draft-koch    v4 and v5   GnuPG 2.5, RNP
```

The two camps share the v4 key format, which is why basic mail and signing still interoperate. But v5 and v6 are different and mutually unreadable. A test cited in a 2026 compatibility guide found GnuPG 2.4.7 on Debian 13 rejected a v6 certificate outright. Anything built on features beyond v4, including post-quantum keys, is where the camps diverge.

The ecosystem has begun to vote with its package managers.

- Debian’s apt moved to verifying signatures with Sequoia’s sqv by default, as reported by developers in January 2025.
- Fedora’s RPM has used Sequoia internally since Fedora 38, and a change proposal for Fedora 45 would replace the GnuPG-based signature verification macro with a Sequoia-based one. The proposal states that GnuPG 2.5 can create artifacts incompatible with current OpenPGP standards, and that it wants Fedora to follow the IETF standard, including RFC 9980.
- Thunderbird’s built-in OpenPGP uses the RNP library, which sits in the LibrePGP camp.
- Proton maintains OpenPGP.js and GopenPGP and has implemented the crypto refresh.

The practical advice from interoperability guides is blunt: if you exchange mail or signatures with GnuPG users, stay on a v4 key using Ed25519 and Curve25519, or RSA 3072 and above, and avoid v5 or v6 keys for general use until your correspondents’ software handles them.

### What OpenPGP Is Actually For

Usage has narrowed. Few people exchange PGP email, but OpenPGP is still embedded in infrastructure.

- **Package signing:** Debian, Fedora, Arch and many others sign packages and repository metadata.
- **Software releases:** projects sign tarballs, and distributions verify them.
- **Git:** commits and tags can be signed with GPG.
- **Encrypted backups and files:** often with symmetric passphrases.
- **Email:** still used by journalists, activists and some enterprises, with Thunderbird, Proton and others.
- **Hardware tokens:** YubiKey, Nitrokey and smartcards store OpenPGP keys.

Notice what this implies for the quantum timeline. Most of this usage is signing, and signatures are the slower half of the migration. Package signing keys and release signing keys are long-lived, widely trusted, and expensive to rotate. That is the profile Cloudflare’s analysis recommends prioritizing, because a forged signature on a package or a compromised root of trust is catastrophic after the quantum event.

### How GPG Uses AES and Public Keys

GPG is a textbook example of hybrid encryption, which is where Parts I and II meet.

1. GPG generates a random session key for a symmetric cipher. In GnuPG’s default preferences, AES-256 is first.
2. It encrypts the message with that session key.
3. It encrypts the session key to each recipient’s public key, using RSA or elliptic-curve encryption (or, in newer versions, a post-quantum composite).
4. For symmetric-only use, it derives the session key from a passphrase using a string-to-key function.

Signatures work separately: the message is hashed and the hash is signed with the author’s private key.

```
LAYER           ALGORITHMS TODAY             QUANTUM EXPOSURE
--------------  ---------------------------  ---------------------
bulk cipher     AES-256, AES-128             low (Grover)
session key     wrapped by RSA/ECDH          high (Shor)
signatures      RSA, Ed25519, ECDSA          high (Shor)
fingerprints    SHA-1 (v4), SHA-256 (v6)     low
passphrase KDF  iterated+salted S2K, Argon2  depends on passphrase
```

The middle two rows are why OpenPGP needs post-quantum extensions. Anyone who recorded a PGP-encrypted message addressed to an RSA or Curve25519 key can, in principle, decrypt it once a CRQC exists, no matter how strong the AES layer is. OpenPGP has no forward secrecy: the long-term key protects all past messages.

### Real Weaknesses, Not Hypothetical Ones

GPG has attracted serious criticism for years, and some of it is justified.

**Design age.** OpenPGP’s core design dates to the 1990s. It has no forward secrecy, leaks recipient key IDs by default, signs and encrypts in ways that are easy to misuse, and puts the user in charge of key management with a command line that even experts find hostile. In 2016, Filippo Valsorda published “I’m giving up on PGP,” and the Latacora security firm made similar arguments in 2019. The age tool exists largely as a response.

**Email attacks.** The 2018 EFAIL attacks showed that mail clients rendering HTML could be tricked into leaking decrypted plaintext of PGP and S/MIME messages. The flaw was in how clients combined the format with email, not in AES or RSA.

**Keyserver abuse.** In 2019, attackers flooded public keyservers with thousands of bogus signatures on the keys of two prominent OpenPGP developers, which made those keys unusable because the software choked on them. The old SKS keyserver network, which had no way to delete data, never recovered. The community moved to keyservers that verify email ownership, such as keys.openpgp.org.

**Trust model.** The web of trust has been criticized as too complex for ordinary users. In practice most people verify fingerprints out of band, or trust keys on first use, which is closer to what simpler tools do.

**Legacy cryptography.** v4 fingerprints are 160-bit SHA-1 hashes. Older keys use DSA, CAST5 or SHA-1 certifications. The 2024 crypto refresh fixes much of this for v6, but only for software that supports it.

### gpg.fail: Bugs in the Code, Not the Math

The most important recent evidence came from the 39th Chaos Communication Congress in Hamburg. On December 27, 2025, researchers Lexi Groves and Liam Wachter presented “To sign or not to sign,” and published the gpg.fail site. They reported 14 vulnerabilities across four tools: GnuPG, Sequoia PGP, age and minisign. According to LWN, 11 of the 14 affect GnuPG.

Their central point was that the flaws are in implementation, parsing and tooling, not in the cryptography. The examples show the pattern:

```
CLASS OF BUG                             EXAMPLE
---------------------------------------  --------------------------------
signature forgery                        cleartext signature forgery via
                                         the NotDashEscaped header
format confusion                         OpenPGP cleartext signature
                                         framework confusion
misleading output                        status output fails to tell
                                         verification success from content
path handling                            path traversal in the literal
                                         data filename field
downgrade                                digest downgrade to SHA-1 in key
                                         signature checking
memory safety                            corruption, possibly exploitable
```

The disclosures also included a memory-corruption bug that the researchers described as possibly exploitable to the point of remote code execution. GnuPG’s developers responded in follow-up releases. GnuPG 2.5.16, released on December 30, 2025, deprecated the --not-dash-escaped option and began ignoring the NotDashEscaped armor header. Some issues drew public disagreement between researchers and maintainers about severity and about what counts as a bug in a command-line tool.

Two fair readings are possible. The skeptical one: a 25-year-old C codebase parsing a complex, ambiguous format is a perpetual source of bugs, and gpg.fail confirms that. The charitable one: the tools that were scrutinized are the ones that get scrutinized, and the same research touched Rust-based Sequoia and the small age and minisign tools too. Both are true. What it means in practice is that signature verification output must be parsed with the machine-readable status interface, never by reading human text, and that untrusted OpenPGP input should be handled by the narrowest verifier available.

### Post-Quantum OpenPGP: Two Roads

There are now two post-quantum paths for OpenPGP, and they are not interchangeable.

#### Road One: RFC 9980 (the IETF Standard)

RFC 9980, “Post-Quantum Cryptography in OpenPGP,” extends RFC 9580 with composite algorithms. Its authors come from BSI (the German federal cybersecurity agency), MTG AG and Proton.

```
CODE  ALGORITHM              KIND        REQUIREMENT
----  ---------------------  ----------  -----------
30    ML-DSA-65 + Ed25519    signature   MUST
31    ML-DSA-87 + Ed448      signature   SHOULD
32    SLH-DSA-SHAKE-128s     signature   MAY
33    SLH-DSA-SHAKE-128f     signature   (see RFC)
34    SLH-DSA-SHAKE-256s     signature   (see RFC)
35    ML-KEM-768 + X25519    encryption  MUST
36    ML-KEM-1024 + X448     encryption  SHOULD
```

The design choices are worth understanding.

- **Composite only.** ML-KEM is defined only in combination with an elliptic-curve DH scheme, and ML-DSA only with EdDSA, to provide a pre-quantum fallback. Both signatures must verify, and both KEM decapsulations must succeed. SLH-DSA is the exception and is standalone.
- **A defined combiner.** The key-encryption key is derived with SHA3-256 over the ML-KEM share, the ECDH share, the ECDH ciphertext, the ECDH public key, the algorithm ID and a domain-separation string, then used to wrap the session key with AES-256 key wrap. The construction is described as compliant with the X-Wing style of combiner. The proof sketch says the combiner is IND-CCA2-secure if either ML-KEM is, or the strong Diffie-Hellman assumption holds.
- **Version 6 required.** The post-quantum algorithms live in v6 keys, with one exception: ML-KEM-768 + X25519 may also appear in v4 encryption subkeys, which lets older software skip an unknown subkey instead of failing.
- **Anti-stripping.** The signature algorithm is bound into the hashed metadata, and each v6 signature carries a random salt, so an attacker cannot strip or recombine the components of a composite signature.

Notice the role of AES here: the session key is still wrapped with AES-256 key wrap and the bulk data is still encrypted with AES. The post-quantum work changes the public-key layer and leaves Part I’s layer in place.

Sequoia PGP implemented the draft first as a pre-release in late 2025 and, per a 2026 compatibility guide, supports RFC 9980 from version 1.4.0, with 1.5.0 current and the RFC 4880-compatible profile still its default. The Sequoia author’s own advice is to use ML-DSA and ML-KEM for general keys, consider SLH-DSA for software release signing, and expect interoperability to lag, with a possible workaround of holding two certificates, one classical and one post-quantum, as Red Hat does for its signing keys.

#### Road Two: GnuPG’s Kyber Composite (LibrePGP)

GnuPG followed a different path and shipped first. The sequence tells the story.

```
GNUPG VERSION  DATE          POST-QUANTUM CHANGE
-------------  ------------  ---------------------------------------
2.5.0          Jul 8 2024    experimental Kyber, awaiting FIPS 203
2.5.1          Sep 12 2024   composite Kyber+ECC on final FIPS 203
2.5.4          Feb 12 2025   --disable-pqc-encryption option
2.5.12         Sep 2 2025    2.5 declared ready for production
2.5.14         Nov 2025      agent protection for Kyber keys
2.4 series     Jun 30 2026   end of support
2.5.23         Sep 22 2026   --allow-9980 opt-in RFC 9980 mode
2.5.24         Sep 23 2026   regression fix; current as of Nov 2026
```

GnuPG’s own algorithm is a composite of Kyber (ML-KEM) with an elliptic-curve key, specified in LibrePGP. A third-party tool built on the GnuPG 2.5 engine describes the options as Ed25519 plus Kyber-768, or Ed448 plus Kyber-1024. As of the July 2026 announcements, GnuPG offered post-quantum encryption only and no post-quantum signatures.

In version 2.5.23, GnuPG added an opt-in option, --allow-9980, to process RFC 9980 data structures, including ML-KEM encryption with X25519, X448, Brainpool or NIST curves. The release notes say it is recommended only where external policy requirements demand RFC 9980. That is notable. An LWN comment from August 2026 reports that German government agencies, which fund part of GnuPG development, are asking for RFC 9980 support. The project is bending toward the standard without adopting it as its default.

#### The Interoperability Trap

A message encrypted to a GnuPG Kyber key and a message encrypted to an RFC 9980 key use different formats. Even when both sides use ML-KEM-768 with X25519, they can fail to decrypt each other’s data across the camps. The practical rules are:

- Test decryption in both directions before relying on a post-quantum key.
- Do not publish only a post-quantum key. Keep a classical key as well, which is what Sequoia’s author recommends.
- Know which camp your correspondents and your distribution are in.

#### What Is Still Missing

Signatures. Neither camp offers a mature, widely deployed post-quantum signature story in GnuPG itself. Package signing, git signing and release signing, the heaviest uses of OpenPGP, still rely on classical signatures. For those uses, the realistic options in 2026 are to wait, to dual-sign with a classical key and a separate post-quantum key in a tool that supports RFC 9980, or to move signing to other systems that already have post-quantum plans.

### Hardening GPG and Choosing Alternatives

The gpg.fail results in Part III showed that most real GPG failures are in parsing, status output and tooling around the core cryptography, not in AES or the curves. Hardening should follow that pattern.

#### Hardening Checklist for GPG Users

- **Use modern key types.** Ed25519 for signing and certification, with a Curve25519 encryption subkey, is the sensible classical default. If you need RSA for compatibility, use 3072 bits or more.
- **Keep the primary key offline.** Use a certify-only primary key and put signing, encryption and authentication on separate subkeys. Rotating a subkey is cheap; replacing a primary key is not.
- **Set expiry dates.** Expiry on subkeys is a safety net for a lost key. You can always extend it.
- **Use a hardware token for subkeys** (a YubiKey, Nitrokey or similar), so the private material never touches a general-purpose machine. Note that GnuPG 2.5.24 fixed a Nitrokey regression from the previous release, so test tokens after an upgrade.
- **Never parse human-readable output.** Scripts must use machine-readable status output via `--status-fd` and check for explicit good-signature and valid-signature lines, not the absence of an error. Many gpg.fail-class problems come from tools that trusted text a malicious file could influence.
- **Verify with a narrow tool.** For package and release verification, a verifier that does only that job (gpgv, or Sequoia’s sqv, which Debian apt and a Fedora proposal are moving toward) has far less attack surface than the full gpg binary.
- **Do not run gpg on untrusted data in a privileged context.** Treat decrypting or inspecting an attacker-supplied file like opening an untrusted document.
- **Keyserver hygiene.** Treat any key from a keyserver as unauthenticated until you have checked a fingerprint through another channel. Do not rely on short key IDs.
- **Stay on a supported release.** GnuPG 2.4 reached end of life on June 30, 2026. Move to the 2.5 series, which GnuPG declared production-ready in September 2025.

#### Which Tool for Which Job

```
JOB                          GOOD CHOICE IN 2026
---------------------------  -----------------------------------------
Encrypt a file to a person   age (1.3.0+ with post-quantum recipients)
Encrypt email                OpenPGP: Sequoia or GnuPG, or S/MIME
Sign a software release      minisign, signify, sigstore, SSH signing,
                             or OpenPGP where the ecosystem requires it
Sign git commits            SSH signing or OpenPGP
Verify OS packages           sqv/gpgv, as the distribution dictates
Transport security           TLS 1.3 or SSH with hybrid ML-KEM
```

**age** deserves the most attention. Version 1.3.0, released on December 27, 2025, added post-quantum keys: `age-keygen -pq` produces an identity whose recipient string begins with `age1pq1` and is around two thousand characters long, using an ML-KEM-768 plus X25519 hybrid. Two limits matter. A file cannot mix post-quantum and classical recipients, and the long recipient string is awkward to share. The tool also ships `age-inspect` for examining files. Remember, though, that age and minisign were also named in the 39C3 findings, so “simpler” does not mean “audited and perfect.”

**Sequoia** is the choice if you want to stay in the OpenPGP ecosystem with a modern, memory-safe implementation and RFC 9980 support, as long as you accept that its default profile is still the older RFC 4880 one.

**SSH signing and sigstore** shift the problem rather than solve it: they remove the web-of-trust machinery most people never used, but they inherit their own key distribution questions.

#### What Harvest-Now-Decrypt-Later Means for You

The asymmetry from Part II applies directly. If a file or message must stay secret for ten or twenty years, the encryption layer is where the risk is, because an adversary can record ciphertext today. A classical-only OpenPGP encryption key or an X25519-only age recipient protects that data only as long as elliptic curves hold. Signatures are different: a signature forged in 2035 cannot retroactively alter a verification made in 2026, so signing keys are less urgent, which is why the lack of post-quantum signatures in GnuPG is a smaller problem than it first looks.

## Part IV: A Practical Playbook for 2026

The previous three parts were background. This part is what to do.

```
QUESTION                          ANSWER
--------------------------------  ---------------------------------------
Is AES-256 broken by quantum?     No. Grover halves the exponent, and
                                  the serial cost makes it impractical.
Is AES-128 still acceptable?      Yes today; prefer 256 for long-lived
                                  data and for policy simplicity.
Which AES mode?                   AES-GCM or ChaCha20-Poly1305 with unique
                                  nonces; GCM-SIV if nonce reuse is a
                                  realistic risk. Never ECB.
Must key exchange go hybrid?      Yes for anything with a long secrecy
                                  lifetime (harvest-now-decrypt-later).
Must signatures go post-quantum?  Plan it; less urgent than encryption.
Should GPG users make PQ keys?    Optional. Keep a classical key too and
                                  test interoperability first.
```

#### For Developers and Operators

1. **Inventory.** Find every place you use RSA, ECDH, ECDSA or Ed25519 for confidentiality or long-lived trust. NIST IR 8547 sets the timeline: quantum-vulnerable algorithms are deprecated after 2030 and disallowed after 2035, and the same document tells you what to inventory first.
2. **Turn on hybrid key exchange where it is free.** OpenSSH 10.0, OpenSSL 3.5, current Chrome and Cloudflare already negotiate X25519MLKEM768 or an equivalent. Often the work is a version upgrade and a configuration check, not a rewrite.
3. **Standardize on AES-256 and an AEAD.** Use a library’s high-level AEAD interface, never your own mode composition, and generate nonces from a counter or a random source with a documented limit.
4. **Plan certificates and signatures.** Post-quantum signatures are larger, which is why work such as Merkle Tree Certificates exists. Do not expect a drop-in replacement for your current PKI.
5. **Build crypto agility.** Make algorithm identifiers explicit in your protocols and file formats so that a future migration is a configuration change.

#### For Individual GPG and Privacy Users

1. Upgrade to a supported GnuPG (2.5 series) or move to Sequoia.
2. Use Ed25519 and Curve25519 subkeys with expiry, and keep the primary key offline.
3. Use age for file encryption and consider its post-quantum recipients for data that must stay private for many years.
4. Treat verification output as untrusted text; use status-fd or a narrow verifier.
5. Watch the RFC 9980 and LibrePGP situation. If your correspondents change camps, your keys must be able to follow.

#### A Worked Example: Auditing a Small Self-Hosted Stack

Abstract advice is easy to nod along to, so here is a concrete case. Imagine a small self-hosted service run by one person: a web server, an SSH-accessible box, an encrypted backup job, a git repository with signed tags, and a mailbox the owner encrypts with OpenPGP. The audit looks like this.

```
COMPONENT        CURRENT STATE          2026 ACTION
---------------  ---------------------  -------------------------------
Web TLS          TLS 1.3, X25519        upgrade server library; enable
                                        hybrid X25519MLKEM768 group
SSH access       ed25519 keys           upgrade to OpenSSH 10.x; it
                                        already prefers a hybrid KEX
Backups          tar + gpg -c (AES)     move to age; use a PQ recipient
                                        if backups must last 10+ years
Git tags         GPG-signed, RSA-4096   keep; consider SSH signing; plan
                                        PQ signatures for later
Email            GnuPG 2.4.x            upgrade to 2.5; keep classical
                                        key; test PQ key separately
Passphrases      strong, 20+ chars      keep; symmetric side is fine
```

Three observations come out of an audit like this. First, most of the urgent items are version upgrades, not redesigns. Second, the one piece of data with a real harvest-now-decrypt-later exposure is the backup, because backup archives are exactly the kind of long-lived ciphertext an adversary might store. Third, nothing in the symmetric layer needs to change: a long passphrase feeding a modern key derivation function into AES-256 is not made weaker by quantum computers in any way that matters today.

Note the passphrase point carefully. Symmetric encryption with a passphrase has no public-key component at all, so it is not what Shor’s algorithm attacks. The risk to such a design is the strength of the passphrase and the key derivation function, which is a classical problem and always was.

#### Common Misconceptions

**“Quantum computers will break all encryption.”** They threaten the public-key schemes based on factoring and discrete logarithms: RSA, Diffie-Hellman and elliptic curves. Symmetric ciphers and hash functions are affected only by Grover-style speedups, which are quadratic at best and parallelize badly.

**“AES-128 is already obsolete.”** It is not. The case for AES-256 is a margin-of-safety and policy argument, and CNSA 2.0 requires 256-bit keys for national security systems. That is a compliance reality, not evidence that AES-128 has been attacked.

**“Post-quantum means replace everything with lattices.”** The standards deliberately include a hash-based signature (SLH-DSA) so that the ecosystem does not rest on a single mathematical assumption. Hybrid deployment exists for the same reason: if a new scheme fails, the classical half still holds.

**“If I do not use GPG, I am safe from GPG bugs.”** The gpg.fail work covered several tools, including age and minisign. Implementation quality and parser safety are properties of each tool, not of a category.

**“A post-quantum key is always better than a classical key.”** Not yet, in OpenPGP. The ecosystem is split between two formats, signature support is incomplete, and many correspondents’ software will not read your new key. A post-quantum key that nobody can use protects nothing.

**“Signal and TLS are already fully post-quantum.”** The key-exchange layers have hybrid protection in current deployments. The authentication layers, such as certificates and long-term identity signatures, are still being migrated. That is the correct order of work, but it is not the same as complete.

#### What to Watch in 2027

Several open items will probably resolve over the coming year, and tracking them is the cheapest way to stay current.

- **FN-DSA (FIPS 206) and HQC (FIPS 207).** As of December 2026, neither has a public draft standard that I could find. When they appear, watch the signature sizes and the side-channel guidance, since FN-DSA relies on floating-point arithmetic that is hard to implement safely.
- **The GCM revision.** NIST’s revision of SP 800-38D and the wGCM proposal will change how much data you may encrypt under one key and how nonces must be handled. Follow the comment periods.
- **OpenPGP convergence.** Whether the LibrePGP and IETF camps converge, or GnuPG becomes a long-term dual-format implementation, decides how painful post-quantum email will be.
- **Post-quantum signatures in GnuPG.** Their absence is the largest functional gap for package and release signing.
- **Certificates.** Work on compact certificate designs such as Merkle Tree Certificates and on composite ML-DSA in X.509 will determine whether the web PKI can move without breaking handshake performance.
- **Resource estimates.** Each new paper on the cost of factoring or discrete logarithms shifts the timeline. The trend since Gidney’s 2025 result has been downward. Treat any single estimate as a data point, not a deadline.

## Part V: Case Studies in How Cryptography Actually Fails

It is worth stepping back from algorithms to ask a plain question: when real systems using strong primitives were broken, what broke? The answers repeat so reliably that they form a checklist, and each applies to the three subjects of this article.

#### Case 1: Nonce Reuse in Counter-Based Modes

AES-GCM and AES-CTR both turn AES into a keystream generator. If two messages are encrypted under the same key and the same nonce, the keystream is identical, and XORing the two ciphertexts cancels it and leaves the XOR of the two plaintexts. For GCM, the damage goes further: a repeated nonce lets an attacker recover the authentication subkey, which means forged messages become possible, not just decryption of old ones. This is often called the forbidden attack, and it has hit real deployments where random 96-bit nonces were drawn too many times under one key or where counters were reset after a reboot.

The defenses are boring and effective. Use a counter that is persisted safely, or use random nonces only while staying well below the documented message limit for the key. Where a nonce collision is a realistic accident, such as with many writers, offline devices or virtual-machine snapshots, use a misuse-resistant mode such as AES-GCM-SIV, which degrades to leaking only whether two identical messages were sent. The pending NIST revision of SP 800-38D discussed in Part I is aimed at exactly this operational hazard.

#### Case 2: Padding Oracles and Unauthenticated CBC

AES-CBC encrypts correctly and provides no integrity. When a system decrypts a message and then reveals, through an error message or even a timing difference, whether the padding was valid, an attacker can decrypt data one byte at a time without ever learning the key. This class of attack, first described academically in 2002, returned repeatedly: in web frameworks, in TLS implementations, and in the POODLE downgrade attack. Nothing was wrong with AES in any of these cases.

The lesson is to use authenticated encryption and to verify the tag before touching the plaintext. The cryptographic doom principle states it directly: if you perform any operation on a message before verifying its authenticity, you will eventually be punished for it. GPG’s own history follows this pattern, as Part III showed, with tooling that processed attacker-influenced data before the integrity check had finished.

#### Case 3: ECB and the Structure You Can See

ECB mode encrypts each 16-byte block independently, so identical plaintext blocks produce identical ciphertext blocks. Encrypt a bitmap image in ECB and the outline of the picture survives, a demonstration so famous that it is shown in almost every introductory course. The mode is still found in homegrown tools and in poorly chosen defaults. If a library asks you to choose a mode and offers ECB, the correct answer is never ECB.

#### Case 4: Side Channels

A table-based software implementation of AES looks up values from memory at addresses that depend on secret data. On a shared machine, an attacker who can observe cache state may infer those addresses and recover key bytes. This is why modern CPUs include dedicated AES instructions, AES-NI on x86 and similar instructions on ARM, which are both faster and free of data-dependent memory access. Software that must run without them should use constant-time bitsliced implementations. This applies to post-quantum code as well: lattice schemes have their own timing and fault-injection hazards, and implementation guidance for ML-KEM and ML-DSA puts constant-time behavior near the top of the list.

#### Case 5: Key and Trust Management

Most real compromises of encrypted systems are not cryptanalysis at all. A private key left on a laptop that was stolen, a signing key shared by a whole team, a keyserver entry trusted without checking a fingerprint, a backup that was encrypted with a passphrase of eight characters: these are the incidents that make the news. The transition to post-quantum algorithms makes this more urgent, not less, because larger keys and signatures tempt people into workarounds such as storing keys in less protected places for convenience.

#### Case 6: Complexity as the Vulnerability

The gpg.fail results illustrate a general principle. OpenPGP is a format with decades of accumulated packet types, compression layers, legacy options and compatibility modes. Each feature is a place for a parser to disagree with another parser, or for a tool to misinterpret what it was told. Two implementations that read the same bytes differently is the raw material for signature-confusion and downgrade attacks. The post-quantum transition adds a new set of algorithm identifiers and a new key version on top of that complexity, and the split between RFC 9980 and the LibrePGP composite format means two parsers must now exist in the field for what users think of as one thing. Narrow tools such as age, minisign and sqv follow the opposite design philosophy: do one job with a small, strict format.

#### A Failure Taxonomy You Can Reuse

```
FAILURE CLASS            TYPICAL CAUSE             PRIMARY DEFENSE
-----------------------  ------------------------  -----------------------
Nonce or IV reuse        counter reset, random     misuse-resistant mode,
                         collisions                persisted counters
Malleability             encryption without MAC    AEAD, verify first
Oracle leaks             error or timing detail    uniform errors,
                                                   constant-time checks
Side channels            table lookups, branches   AES-NI, constant time
Parser confusion         complex formats           strict parsers, narrow
                                                   verifiers
Trust errors             unverified keys           fingerprint checks,
                                                   pinned keys
Lifecycle errors         no expiry, no rotation    expiry dates, subkeys
Quantum exposure         RSA or ECDH for           hybrid key exchange,
                         long-lived secrets        crypto agility
```

Use this table as a review template. When you assess any system, ask the eight questions in the left column, and notice that only the last one is about quantum computers.

## Part VI: Policy, Compliance, and Timelines

Cryptographic choices are increasingly made by regulators and procurement rules as much as by engineers, so it helps to understand the policy landscape.

#### United States

NIST IR 8547, finalized on October 27, 2026, sets the central deadline: quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035. In June 2026, an executive order and an OMB memorandum directed federal agencies to plan and track their migration. The National Security Agency’s CNSA 2.0 suite, which governs national security systems, specifies AES-256 for symmetric encryption, ML-KEM-1024 for key establishment, ML-DSA-87 for general signatures, and the hash-based LMS and XMSS schemes for firmware and software signing, with phased dates that make post-quantum algorithms the exclusive choice for most categories between 2030 and 2033. Those dates come from the NSA’s published advisory; check the current version of it for your product category.

The practical consequence for anyone selling into government is that AES-256 is the safe default, ML-KEM-1024 and ML-DSA-87 are the parameter sets to implement for national security work, and “we support hybrid mode” may not be enough where a suite calls for post-quantum algorithms alone. This is a real tension. Many commercial deployments choose hybrids to hedge against a flaw in a young algorithm, while some government guidance prefers a pure post-quantum path after the transition, because a hybrid keeps the old algorithm in the trusted computing base. Reasonable experts disagree, and the correct answer depends on your threat model and on who sets your compliance rules.

#### Europe

The European coordinated roadmap asks member states and critical-infrastructure operators to begin migrating by the end of 2026, to complete the highest-risk systems by 2030, and to finish as much as is feasible by 2035. Germany’s BSI is one of the most active national agencies: it is also the source of an author of RFC 9980 and, as an LWN report in August 2026 noted, a source of funding pressure on GnuPG to support that standard. The BSI has long supported hybrid approaches during the transition.

#### Why Timelines Matter More Than Qubit Counts

Arguments about when a cryptographically relevant quantum computer will exist tend to miss the real planning variable. The relevant calculation, sometimes attributed to Mosca, is whether the time your data must stay secret, plus the time your migration will take, exceeds the time until a capable machine exists. If you need ten years of confidentiality and a migration will take five, you are in trouble if the machine arrives in fewer than fifteen years. Nobody can promise it will not. The policy deadlines of 2030 and 2035 are, in effect, governments doing this calculation for everyone and picking a conservative answer.

```
THE MOSCA INEQUALITY

  secrecy lifetime  +  migration time  >  time until a capable machine
         X                  Y                        Z

  If X + Y > Z, data protected today is already at risk.
```

The variables differ sharply by use. Medical records, state secrets and long-lived identity documents have a very large X. A session cookie has an X measured in minutes. Prioritize accordingly, and start with the data whose X is the largest.

## Conclusion

The three subjects of this article sit at three different stages. AES is finished business: after more than twenty years, nothing has dented it, and the quantum threat to it is a matter of key size, not replacement. Post-quantum cryptography is in the middle of deployment, with key exchange moving first because harvested ciphertext cannot be un-harvested, and with signatures and certificates following on a slower, harder path. GPG is the awkward one. Its cryptographic building blocks are sound, but its format, its tooling and now its standards process are fragmented, and the post-quantum transition is exposing that fragmentation in public.

The lesson is old and unglamorous. Primitives rarely fail; protocols, parsers and people do. Keep your keys small in number and offline, your software current and narrow, and your algorithms swappable.

## Appendix A: Command Cheat Sheet

These commands reflect the behavior of GnuPG 2.4 and 2.5 and age 1.x as I understand them. Run each with `--help` first, since options evolve between releases.

#### GnuPG: a Sensible Classical Setup

```
# 1. Create a certify-only Ed25519 primary key, valid for 2 years
gpg --quick-generate-key "Name <you@example.org>" ed25519 cert 2y

# 2. Note the fingerprint, then add subkeys
gpg --list-keys --with-subkey-fingerprints you@example.org
gpg --quick-add-key FINGERPRINT ed25519 sign 1y
gpg --quick-add-key FINGERPRINT cv25519 encr 1y
gpg --quick-add-key FINGERPRINT ed25519 auth 1y

# 3. Make an offline backup of everything BEFORE going further
gpg --armor --export-secret-keys FINGERPRINT > primary-backup.asc

# 4. Verify a signature with machine-readable status output
gpg --status-fd 1 --verify file.sig file
```

In step 4, a script must look for the explicit VALIDSIG and GOODSIG status lines and must not rely on the exit code alone or on the human-readable text.

#### age: Encrypting a File

```
# Generate a classical identity
age-keygen -o key.txt

# Generate a post-quantum identity (age 1.3.0 or later)
age-keygen -pq -o pq-key.txt

# Encrypt to a recipient (the public string printed by age-keygen)
age -r RECIPIENT -o backup.tar.age backup.tar

# Decrypt
age -d -i key.txt -o backup.tar backup.tar.age
```

Remember that a single file cannot mix post-quantum and classical recipients, so the sender must pick one kind per file.

#### Checking What Your Server Negotiates

```
# OpenSSH: list the key exchange algorithms your client supports
ssh -Q kex

# OpenSSL: list available TLS groups in a build (3.5 or later)
openssl list -tls-groups
```

Look for the ML-KEM-based hybrid names in these lists. If they are absent, the library is too old, and upgrading is the fix.

## Appendix B: Glossary

```
TERM         MEANING
-----------  ----------------------------------------------------------
AEAD         Authenticated encryption with associated data: encryption
             that also detects tampering (GCM, ChaCha20-Poly1305).
Grover       Quantum search algorithm; gives a quadratic speedup for
             brute force, so a k-bit key behaves like about k/2 bits.
Shor         Quantum algorithm that breaks factoring and discrete logs,
             and therefore RSA, DH and elliptic curves.
HNDL         Harvest now, decrypt later: record ciphertext today, break
             it when a capable quantum computer exists.
KEM          Key encapsulation mechanism: the public-key primitive used
             to establish a shared secret (ML-KEM).
ML-KEM       The lattice KEM in FIPS 203, derived from Kyber.
ML-DSA       The lattice signature in FIPS 204, derived from Dilithium.
SLH-DSA      The stateless hash-based signature in FIPS 205 (SPHINCS+).
Hybrid       Run a classical and a post-quantum scheme together and
             combine the results so both must be broken.
Composite    A single algorithm identifier that bundles two components
             (RFC 9980 uses composites for ML-KEM and ML-DSA).
LibrePGP     The OpenPGP variant GnuPG follows, built on the v5 format.
RFC 9580     The IETF OpenPGP update that defines v6 keys.
Nonce        A number used once per key in AES-GCM; reusing one is a
             serious failure.
```

## Appendix C: A Short Timeline

```
DATE          EVENT
------------  ---------------------------------------------------------
Aug 13 2024   NIST publishes FIPS 203, 204 and 205
Jul 2024      GnuPG 2.5.0 ships experimental Kyber
Sep 2024      GnuPG 2.5.1 adds composite Kyber on final FIPS 203
2025          Gidney lowers the qubit estimate for breaking RSA-2048
Dec 27 2025   age 1.3.0 adds post-quantum keys; gpg.fail at 39C3
May 2026      RFC 9980 (PQC in OpenPGP) is dated
Jun 2026      US executive order and OMB memo on PQC migration
Jun 30 2026   GnuPG 2.4 reaches end of life
Sep 22 2026   GnuPG 2.5.23 adds the --allow-9980 option
Sep 2026      RFC 10032 (AEGIS) is published as informational
Oct 27 2026   NIST IR 8547 finalized: deprecate after 2030,
              disallow after 2035
```

## Sources

Primary and near-primary sources consulted for this article. Verify version numbers and dates against them before relying on any specific figure.

- NIST IR 8547, Transition to Post-Quantum Cryptography Standards: https://csrc.nist.gov/pubs/ir/8547
- NIST Post-Quantum Cryptography project (FIPS 203, 204, 205, FN-DSA, HQC): https://csrc.nist.gov/projects/post-quantum-cryptography
- NIST SP 800-38D (GCM) revision materials: https://csrc.nist.gov/pubs/sp/800/38/d/r1/ipd
- RFC 9980, Post-Quantum Cryptography in OpenPGP: https://www.rfc-editor.org/info/rfc9980
- RFC 9580, OpenPGP: https://www.rfc-editor.org/info/rfc9580
- GnuPG release announcements and tracker (T8425): https://dev.gnupg.org/T8425 and https://gnupg.org
- gpg.fail, 39C3 research on GPG and related tools: https://gpg.fail
- Sequoia PGP project blog: https://sequoia-pgp.org/blog/
- OpenSSH post-quantum notes: https://www.openssh.com/pq.html
- OpenSSL 3.5 release notes: https://www.openssl-library.org
- Gidney, How to factor 2048 bit RSA integers with less than a million noisy qubits: https://arxiv.org/abs/2505.15917
- age, file encryption tool: https://github.com/FiloSottile/age
- Signal, SPQR (post-quantum ratchet) announcement: https://signal.org/blog/
