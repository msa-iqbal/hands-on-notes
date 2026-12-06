# Hashing

Hashing is a cryptographic technique that transforms input data of arbitrary length into a fixed-length output called a hash value or digest.

Cryptographic hashing is widely used in software development for data integrity verification, digital signatures, message authentication, password storage systems, and content identification.

Unlike encryption, hashing is designed as a one-way operation. A properly designed cryptographic hash function should make it computationally infeasible to recover the original input from its digest.

# 🗁 What Is Hashing?

Hashing accepts input data and processes it through a hash function to produce a fixed-length digest.

For example:

```text
Input:
Hello World

Hash Algorithm:
SHA-256

Output:
A 256-bit digest
```

Regardless of whether the input contains a few characters or a large file, SHA-256 always produces a 256-bit digest.

```mermaid id="n2xg7a"
flowchart LR
    A["Input Data"] --> B["Cryptographic Hash Function"]
    B --> C["Fixed-Length Hash Digest"]
```

The output is deterministic: the same input processed with the same hash algorithm produces the same digest.

# 🗁 How Hashing Works

A cryptographic hash function processes input data through a series of mathematical operations.

A simplified process:

1. Accept input data.
2. Convert the input into a sequence of bits.
3. Apply the hash algorithm's internal transformations.
4. Produce a fixed-length digest.
5. Return the digest.

```mermaid id="jz9e2w"
flowchart TD
    A["Input Data"] --> B["Preprocessing"]
    B --> C["Hash Processing"]
    C --> D["Internal Transformations"]
    D --> E["Final Digest"]
```

Real cryptographic hash functions use carefully designed mathematical constructions. Application developers should use established implementations rather than attempting to implement these algorithms manually.

# 🗁 Properties of Cryptographic Hash Functions

A secure cryptographic hash function should provide several important properties.

**Deterministic**

The same input always produces the same output for a given algorithm.

```text
SHA256("Hello") = Same Digest
SHA256("Hello") = Same Digest
```

**Fixed-Length Output**

The digest length remains constant regardless of the input size.

For example:

* SHA-256 produces 256 bits.
* SHA-384 produces 384 bits.
* SHA-512 produces 512 bits.

**Preimage Resistance**

Given a digest, finding an input that produces it should be computationally infeasible.

**Second-Preimage Resistance**

Given an existing input, finding another different input with the same digest should be computationally infeasible.

**Collision Resistance**

Finding any two different inputs that produce the same digest should be computationally infeasible.

**Avalanche Effect**

A small change in the input should produce a substantially different digest.

Example:

```text
Input A:
Hello

Input B:
hello
```

Changing a single character should produce a completely different-looking digest.

# 🗁 Types of Hashing Algorithms

Different hashing algorithms are designed for different purposes.

| Algorithm | Digest Size | Status |
|---|---:|---|
| MD5 | 128 bits | Broken for collision resistance |
| SHA-1 | 160 bits | Deprecated for security-sensitive collision resistance |
| SHA-224 | 224 bits | SHA-2 family |
| SHA-256 | 256 bits | Widely used |
| SHA-384 | 384 bits | SHA-2 family |
| SHA-512 | 512 bits | SHA-2 family |
| SHA3-256 | 256 bits | Modern standardized hash function |
| SHA3-512 | 512 bits | Modern standardized hash function |
| BLAKE2 | Configurable | Modern cryptographic hash family |
| BLAKE3 | 256-bit default output | Modern high-performance hash function |

For general-purpose cryptographic hashing, SHA-256, SHA-512, SHA-3, and suitable BLAKE variants are common choices.

The appropriate algorithm depends on the protocol, security requirements, interoperability, and implementation support.

# 🗁 SHA-256

SHA-256 is part of the SHA-2 family standardized by NIST.

It produces a 256-bit digest, represented as 64 hexadecimal characters.

Example:

```text
Input:
Hello World

Algorithm:
SHA-256

Output:
64 hexadecimal characters
```

Common applications:

* File integrity verification.
* Digital signature workflows.
* Software package verification.
* Content fingerprints.
* Cryptographic protocol operations.

SHA-256 is suitable for many general-purpose hashing applications.

However, it is not appropriate as a standalone password-storage algorithm because it is intentionally fast.

# 🗁 SHA-3

SHA-3 is a standardized cryptographic hash family based on the Keccak construction.

It provides alternatives to SHA-2 and has a different internal design.

Common variants:

| Variant | Digest Size |
|---|---:|
| SHA3-224 | 224 bits |
| SHA3-256 | 256 bits |
| SHA3-384 | 384 bits |
| SHA3-512 | 512 bits |

SHA-3 is useful in applications that require a standardized cryptographic hash with a construction different from SHA-2.

SHA-3 and SHA-256 should not be treated as interchangeable without considering protocol and interoperability requirements.

# 🗁 Hashing vs Encryption

Hashing and encryption solve different security problems.

| Feature | Hashing | Encryption |
|---|---|---|
| Primary purpose | Produce a digest | Protect confidentiality |
| Reversible | Not designed to be reversible | Yes, with the correct key |
| Secret key required | Not for ordinary hashing | Usually |
| Output | Fixed-length digest | Ciphertext, generally with additional metadata |
| Common use | Integrity verification | Confidentiality |
| Example | SHA-256 | AES-GCM |

Example:

```text
Original:
Sensitive Data

Hashing:
One-way digest

Encryption:
Recoverable ciphertext using a secret key
```

Hashing does not hide information in the same way encryption does.

# 🗁 Hashing vs Encoding

Encoding changes how information is represented.

It does not provide cryptographic security.

Example:

```text
Original:
Hello

Base64:
SGVsbG8=
```

The Base64 value can be decoded without a secret key.

Hashing is different because a secure hash function is designed to prevent practical recovery of the original input from its digest.

| Feature | Hashing | Encoding |
|---|---|---|
| Purpose | Produce a digest | Change representation |
| Reversible | Not designed to be reversible | Yes |
| Secret required | Not necessarily | No |
| Security protection | Depends on hash properties | None by itself |
| Example | SHA-256 | Base64 |

# 🗁 Hashing for Data Integrity

Hashing can help determine whether data has changed.

A sender calculates a digest and shares it through a trusted channel. The receiver calculates the digest independently and compares the results.

```mermaid id="0r2y3z"
sequenceDiagram
    participant A as Sender
    participant B as Receiver

    A->>A: Calculate SHA-256 digest
    A->>B: Send file and trusted digest
    B->>B: Calculate SHA-256 digest
    B->>B: Compare both digests
    alt Digests Match
        B->>B: Data matches expected content
    else Digests Differ
        B->>B: Data has changed or differs
    end
```

This technique is useful for:

* Verifying downloaded files.
* Checking software packages.
* Detecting accidental data corruption.
* Validating backup integrity.
* Identifying duplicate content.

An important limitation: a plain hash does not prove who created the digest.

If an attacker can modify both the file and its accompanying digest, the comparison may still succeed.

For authenticity, use a trusted digital signature or a keyed MAC such as HMAC.

# 🗁 Hashing for Password Storage

Password hashing is a specialized application of hashing.

Passwords should not be stored as plaintext or as ordinary fast hashes such as SHA-256.

Attackers who obtain a database of fast password hashes can attempt large numbers of guesses quickly.

Password-storage algorithms deliberately introduce computational and memory costs to make guessing more expensive.

Recommended algorithms:

| Algorithm | Description |
|---|---|
| Argon2id | Strong modern default for password storage |
| scrypt | Memory-hard password-hashing algorithm |
| bcrypt | Established password-hashing algorithm |
| PBKDF2 | Password-based key derivation function |

Recommended practices:

* Use Argon2id where supported.
* Generate a unique random salt for every password.
* Store the salt and algorithm parameters with the resulting hash.
* Benchmark and tune the work factor.
* Use maintained password-hashing libraries.
* Rehash passwords after successful authentication when parameters need upgrading.
* Never store plaintext passwords.
* Do not use ordinary SHA-256 or MD5 directly for password storage.

Example:

```text
Password:
User-entered password

Random Salt:
Unique per password

Password Hashing:
Argon2id

Stored Value:
Algorithm + Parameters + Salt + Hash
```

A password hash is designed for verification, not decryption.

# 🗁 Salt in Password Hashing

A salt is a unique random value added to a password before or during password hashing.

It prevents identical passwords from automatically producing identical stored hashes when each password has a different salt.

Benefits:

* Prevents straightforward hash comparison across accounts.
* Defeats precomputed rainbow-table attacks when properly used.
* Makes large-scale precomputation less effective.
* Ensures independent password-hashing outputs.

Example:

```text
Password:
my-password

Salt A:
random-value-A

Salt B:
random-value-B

Hash A:
Argon2id(password, salt A)

Hash B:
Argon2id(password, salt B)
```

Even though the passwords are identical, their resulting hashes should differ.

A salt is not a secret. It is normally stored alongside the password hash.

# 🗁 Pepper in Password Hashing

A pepper is an optional secret value used in addition to the password and salt.

Unlike a salt, a pepper is not stored alongside each password hash in the database.

It should be stored separately, such as in a secrets manager or HSM.

```mermaid id="zj1e9m"
flowchart TD
    A["User Password"] --> D["Password Hashing Process"]
    B["Unique Salt"] --> D
    C["Optional Pepper"] --> D
    D --> E["Stored Password Hash"]
    F["Separate Secret Storage"] --> C
```

Benefits:

* Adds protection if the password database is exposed without the pepper.
* Makes offline password verification more difficult for an attacker who lacks the pepper.

Limitations:

* Pepper compromise can affect many accounts.
* Rotation may require password rehashing after users authenticate.
* Losing the pepper can prevent password verification.

Pepper implementation must follow the selected password-hashing library's supported design. It should not be improvised by manually concatenating secrets without a deliberate cryptographic design.

# 🗁 Keyed Hashing with HMAC

HMAC stands for Hash-based Message Authentication Code.

It combines a cryptographic hash function with a shared secret key to provide message integrity and authentication.

Unlike ordinary hashing, HMAC requires a secret key.

```mermaid id="t7ewj3"
flowchart TD
    A["Message"] --> C["HMAC Algorithm"]
    B["Shared Secret Key"] --> C
    C --> D["Authentication Tag"]
    D --> E["Send with Message"]
    E --> F["Receiver Recalculates HMAC"]
    F --> G["Compare Tags"]
```

Common applications:

* API request authentication.
* Webhook signature verification.
* Message integrity.
* Secure communication between trusted services.

Example:

```javascript
import { createHmac } from "node:crypto";

const secret = process.env.WEBHOOK_SECRET;

if (!secret) {
  throw new Error("WEBHOOK_SECRET is not configured");
}

const message = "Important application message";

const tag = createHmac("sha256", secret)
  .update(message)
  .digest("hex");

console.log(tag);
```

When verifying an HMAC, use a constant-time comparison function such as Node.js `timingSafeEqual`, after checking that both buffers have the same length.

# 🗁 Hashing in Node.js

Node.js provides hashing functions through its built-in `node:crypto` module.

Example: SHA-256 hashing.

```javascript
import { createHash } from "node:crypto";

const data = "Hello World";

const hash = createHash("sha256")
  .update(data, "utf8")
  .digest("hex");

console.log(hash);
```

Example: SHA-512 hashing.

```javascript
import { createHash } from "node:crypto";

const data = "Important application data";

const hash = createHash("sha512")
  .update(data, "utf8")
  .digest("hex");

console.log(hash);
```

Example: hashing a file using a stream.

```javascript
import { createReadStream } from "node:fs";
import { createHash } from "node:crypto";

const filePath = "./example.pdf";

const hash = createHash("sha256");

const stream = createReadStream(filePath);

stream.on("data", (chunk) => {
  hash.update(chunk);
});

stream.on("end", () => {
  console.log("SHA-256:", hash.digest("hex"));
});

stream.on("error", (error) => {
  console.error("File hashing failed:", error.message);
});
```

Streaming avoids loading the entire file into memory, making it suitable for large files.

# 🗁 Hashing for File Verification

Software distributions frequently publish cryptographic checksums.

A user can calculate a file's digest and compare it with the digest published by a trusted source.

Example:

```bash
sha256sum application.zip
```

On Windows PowerShell:

```powershell
Get-FileHash .\application.zip -Algorithm SHA256
```

The calculated digest should match the trusted reference value.

For stronger authenticity assurance, verify a digital signature or obtain the checksum through an authenticated channel.

# 🗁 Hashing and Digital Signatures

Digital signature systems commonly use hashing as part of the signing process.

Instead of signing an entire large document directly, a signature scheme generally processes a digest or an equivalent representation of the message.

```mermaid id="afc5dz"
flowchart TD
    A["Original Document"] --> B["Hash Function"]
    B --> C["Message Digest"]
    C --> D["Digital Signature Algorithm"]
    E["Private Signing Key"] --> D
    D --> F["Digital Signature"]
    F --> G["Document and Signature"]
```

The receiver verifies the signature using the corresponding public key and the appropriate signature-verification algorithm.

The hash function and signature scheme must be selected according to the applicable protocol and security requirements.

# 🗁 Hash Collisions

A collision occurs when two different inputs produce the same digest.

```text
Input A != Input B

Hash(Input A) == Hash(Input B)
```

Collision resistance means finding such a pair should be computationally infeasible.

No fixed-length hash function can mathematically guarantee that every possible input has a unique digest because the input space is larger than the output space.

The security goal is to make finding useful collisions computationally impractical.

MD5 and SHA-1 have known collision weaknesses and should not be used where collision resistance is required.

# 🗁 Common Hashing Mistakes

| Mistake | Better Practice |
|---|---|
| Using MD5 for security-sensitive integrity | Use a modern cryptographic hash |
| Using SHA-1 for new security designs | Use SHA-256 or an appropriate modern alternative |
| Storing passwords with SHA-256 | Use Argon2id |
| Using one salt for every password | Generate a unique salt per password |
| Treating salt as a secret | Store salts with password hashes |
| Treating a hash as encryption | Use encryption for confidentiality |
| Assuming a plain hash proves authenticity | Use HMAC or digital signatures |
| Ignoring password-hashing parameters | Benchmark and tune work factors |
| Comparing secret-derived tags with ordinary equality checks | Use constant-time comparison |
| Loading huge files entirely into memory | Use streaming hash operations |

# 🗁 Hashing Security Checklist

* [ ] Use a modern cryptographic hash function.
* [ ] Avoid MD5 and SHA-1 for collision-sensitive security applications.
* [ ] Use Argon2id for password storage where practical.
* [ ] Generate unique random salts for passwords.
* [ ] Store password-hashing parameters.
* [ ] Tune password-hashing cost parameters.
* [ ] Store optional peppers separately from password databases.
* [ ] Use HMAC when shared-secret authentication is required.
* [ ] Use digital signatures when public-key verification is required.
* [ ] Use constant-time comparison for authentication tags.
* [ ] Use streaming for large-file hashing.
* [ ] Obtain reference checksums from trusted sources.
* [ ] Never implement cryptographic hash algorithms manually.

# 🗁 Final Recommendations

Hashing is an essential cryptographic building block, but the correct hash mechanism depends on the intended security objective.

For modern software development:

1. Use SHA-256, SHA-512, SHA-3, or another appropriate modern hash for general-purpose hashing.
2. Use Argon2id for password storage.
3. Generate a unique salt for every password.
4. Use HMAC for shared-secret message authentication.
5. Use digital signatures for public-key authenticity and integrity verification.
6. Never treat hashing as encryption.
7. Verify downloaded files using trusted checksums or digital signatures.
8. Use maintained cryptographic libraries.

A secure hashing implementation requires the right algorithm, appropriate parameters, and a clear understanding of what the resulting digest does and does not guarantee.
