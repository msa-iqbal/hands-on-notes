# Cryptography

Cryptography is the discipline of protecting information through mathematical techniques and cryptographic algorithms. It provides mechanisms for confidentiality, integrity, authentication, and non-repudiation.

Modern software systems use cryptography to protect data at rest, secure network communication, verify digital identities, authenticate messages, and protect sensitive application operations.

Cryptography is a foundational component of application security, network security, database security, identity management, and secure software architecture.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Cryptography Fundamentals|Cryptographic concepts, security goals, plaintext, ciphertext, keys, algorithms, and common terminology|
|02|Symmetric Encryption|Shared-key encryption, block and stream ciphers, encryption modes, keys, and practical use cases|
|03|Asymmetric Encryption|Public-key cryptography, private and public keys, encryption, signatures, and practical use cases|
|04|Hashing|Hash functions, one-way properties, collision resistance, integrity checks, and common applications|
|05|Message Authentication Codes|MACs, HMAC, message integrity, authentication, shared secrets, and verification|
|06|Digital Signatures|Signing, verification, authenticity, integrity, non-repudiation concepts, and signature workflows|
|07|Key Management|Key generation, storage, distribution, rotation, revocation, lifecycle management, and protection|
|08|Randomness|Secure random generation, entropy, nonces, salts, initialization vectors, and randomness requirements|
|09|Key Exchange|Secure key establishment, Diffie-Hellman concepts, ephemeral keys, and shared-secret generation|
|10|Cryptography Best Practices|Algorithm selection, key protection, secure defaults, library usage, key lifecycle, and common mistakes|

# 🗁 Structure

The notes progress from **cryptography fundamentals → symmetric encryption → asymmetric encryption → hashing → message authentication codes → digital signatures → key management → randomness → key exchange → cryptography best practices**.

The first sections establish the basic concepts and security goals of cryptography before introducing symmetric and asymmetric encryption. Hashing then covers one-way transformations used for integrity and other security applications.

Message authentication codes and digital signatures build on these primitives to provide message authentication, integrity, and authenticity. Key management and randomness then address the operational foundations required to use cryptographic systems securely.

Key exchange introduces techniques for establishing shared secrets over communication channels. The final section brings these concepts together through practical cryptographic practices, secure algorithm selection, key protection, and correct library usage.

Each topic is separated into focused notes for easier learning, implementation, revision, and practical security work.

# 🗁 What Is Cryptography?

Cryptography transforms information using algorithms and cryptographic keys so that only authorized parties can access or verify it.

The original readable information is called **plaintext**. The transformed information is called **ciphertext**.

A simplified encryption process:

```mermaid
flowchart LR
    A["Plaintext"] --> B["Encryption Algorithm"]
    K["Cryptographic Key"] --> B
    B --> C["Ciphertext"]
    C --> D["Decryption Algorithm"]
    K2["Correct Decryption Key"] --> D
    D --> E["Original Plaintext"]
```

Example:

* Plaintext: `Hello World`
* Encryption algorithm: AES
* Encryption key: Secret cryptographic key
* Ciphertext: Encrypted binary data

Without the appropriate decryption key, an attacker should not be able to feasibly recover the original plaintext.

# 🗁 Security Goals of Cryptography

Cryptographic systems support several important security objectives.

| Security Goal | Description | Common Mechanisms |
|---|---|---|
| Confidentiality | Prevent unauthorized information disclosure | Encryption |
| Integrity | Detect unauthorized modification | Hashes, MACs, digital signatures |
| Authentication | Verify an identity or message origin | MACs, digital signatures, certificates |
| Non-repudiation | Provide evidence supporting the origin and integrity of an action | Digital signatures with appropriate supporting processes |

These goals are related but are not interchangeable.

For example, encryption alone does not necessarily guarantee message integrity or authenticity.

# 🗁 Core Cryptographic Terminology

| Term | Description |
|---|---|
| Plaintext | Original readable or unencrypted information |
| Ciphertext | Information transformed through encryption |
| Cipher | An encryption or decryption algorithm |
| Key | Secret or public/private cryptographic material used by an algorithm |
| Encryption | Transformation of plaintext into ciphertext |
| Decryption | Recovery of plaintext from ciphertext |
| Hash function | One-way transformation that produces a fixed-length digest |
| Digest | Output produced by a hash function |
| Salt | Random value added to input before password hashing |
| Nonce | Value intended for use once within a defined cryptographic context |
| Initialization Vector (IV) | Value used by certain encryption modes to initialize their operation |
| MAC | Message Authentication Code used to authenticate data with a shared secret |
| Digital signature | Cryptographic mechanism for verifying message authenticity and integrity |
| Key pair | Related public and private cryptographic keys |
| Key derivation | Process of deriving cryptographic keys from other key material |

# 🗁 Types of Cryptographic Operations

Different cryptographic mechanisms solve different problems.

<text weight="semibold">Encryption</text>

Encryption protects confidentiality by transforming readable information into ciphertext.

```mermaid
flowchart LR
    A["Plaintext"] --> B["Encryption"]
    K["Key"] --> B
    B --> C["Ciphertext"]
```

Typical uses:

* Protecting database fields.
* Encrypting files and backups.
* Securing network communication.
* Protecting sensitive configuration values.

<text weight="semibold">Hashing</text>

Hashing transforms input data into a fixed-length digest.

```mermaid
flowchart LR
    A["Input Data"] --> B["Hash Function"]
    B --> C["Fixed-Length Digest"]
```

Typical uses:

* File integrity verification.
* Digital signature workflows.
* Password verification when using a dedicated password-hashing algorithm.
* Content identification.

A cryptographic hash is designed to be computationally infeasible to reverse, but hashing is not encryption and does not provide confidentiality.

<text weight="semibold">Message Authentication Code (MAC)</text>

A MAC verifies message integrity and authenticity using a shared secret key.

```mermaid
flowchart TD
    A["Message"] --> C["MAC Algorithm"]
    B["Shared Secret"] --> C
    C --> D["Authentication Tag"]
    D --> E["Send with Message"]
```

The receiver independently calculates and verifies the MAC using the same secret key.

Typical uses:

* Authenticating API messages.
* Verifying message integrity.
* Authenticating data exchanged between trusted systems.

<text weight="semibold">Digital Signatures</text>

Digital signatures use asymmetric cryptography to provide message integrity and origin authentication.

A sender signs data using a private key. A receiver verifies the signature using the corresponding public key.

```mermaid
flowchart TD
    A["Original Message"] --> B["Signing Algorithm"]
    K["Private Key"] --> B
    B --> C["Digital Signature"]
    C --> D["Send Message and Signature"]
    D --> E["Verification Algorithm"]
    P["Public Key"] --> E
    E --> F["Valid or Invalid"]
```

Typical uses:

* Software package verification.
* Signed documents.
* Certificate authentication.
* Secure software update systems.

A digital signature does not automatically prove a real-world identity. Trust depends on how the public key is associated with an identity and how the signing process is controlled.

# 🗁 Symmetric Cryptography

Symmetric cryptography uses the same secret key, or equivalent shared secret material, for encryption and decryption.

```mermaid
flowchart LR
    A["Plaintext"] --> B["Encryption"]
    K["Shared Secret Key"] --> B
    B --> C["Ciphertext"]
    C --> D["Decryption"]
    K --> D
    D --> E["Plaintext"]
```

Characteristics:

* Efficient for large amounts of data.
* Requires secure key distribution.
* Both parties must protect the shared secret.
* Commonly used for file, database, and network encryption.

Common symmetric algorithms include:

| Algorithm | Description |
|---|---|
| AES | Widely used standardized block cipher |
| ChaCha20 | Modern stream cipher |
| 3DES | Legacy block cipher; should not be used for new systems |
| DES | Obsolete block cipher with an insufficient key size |

For new application designs, authenticated encryption modes such as AES-GCM or ChaCha20-Poly1305 are generally preferred.

# 🗁 Asymmetric Cryptography

Asymmetric cryptography uses a related pair of keys:

* **Public key:** Can be distributed to other parties.
* **Private key:** Must remain protected by its owner.

The two keys perform related cryptographic operations.

For example, public-key encryption can allow someone to encrypt information that only the corresponding private-key holder can decrypt.

Digital signatures use the private key to sign and the public key to verify.

```mermaid
flowchart TD
    A["Key Generation"] --> B["Public Key"]
    A --> C["Private Key"]
    B --> D["Distribute Public Key"]
    C --> E["Protect Private Key"]
    D --> F["Encryption or Signature Verification"]
    E --> G["Decryption or Signature Creation"]
```

Characteristics:

* Supports digital signatures.
* Supports public-key encryption and key establishment.
* Helps solve key distribution problems.
* Generally more computationally expensive than symmetric encryption.

Common algorithms and families include:

| Algorithm or Family | Purpose |
|---|---|
| RSA | Public-key encryption and digital signatures |
| Elliptic Curve Cryptography (ECC) | Public-key cryptography using elliptic curves |
| ECDSA | Elliptic-curve digital signatures |
| Ed25519 | Modern digital signature scheme |
| ECDH | Elliptic-curve key agreement |
| X25519 | Elliptic-curve Diffie–Hellman key agreement |

Algorithm selection depends on the protocol, implementation, security requirements, and interoperability constraints.

# 🗁 Cryptographic Hash Functions

A cryptographic hash function accepts arbitrary-length input and produces a fixed-length output.

For example:

```text
Input:
Hello World

SHA-256:
A fixed-length 256-bit digest
```

Important properties include:

**Preimage resistance**

Given a digest, it should be computationally infeasible to find an input that produces it.

**Second-preimage resistance**

Given one input, it should be computationally infeasible to find a different input with the same digest.

**Collision resistance**

It should be computationally infeasible to find any two distinct inputs that produce the same digest.

Common hash algorithms:

| Algorithm | Status |
|---|---|
| SHA-256 | Widely used and suitable for many cryptographic applications |
| SHA-384 | Secure SHA-2 family option |
| SHA-512 | Secure SHA-2 family option |
| SHA-3 | Modern standardized hash family |
| SHA-1 | Deprecated for collision-resistant security applications |
| MD5 | Broken for collision resistance |

A hash function is not a password-storage solution by itself. Password storage requires a dedicated, deliberately expensive password-hashing algorithm such as Argon2id.

# 🗁 Hashing vs Encryption vs Encoding

These concepts are frequently confused.

| Property | Hashing | Encryption | Encoding |
|---|---|---|---|
| Main purpose | Integrity or fingerprinting | Confidentiality | Data representation |
| Reversible | Not designed to be reversible | Yes, with the correct key | Yes, without a secret key |
| Uses secret key | Not necessarily | Usually | No |
| Example | SHA-256 | AES-GCM | Base64 |
| Protects confidentiality | No | Yes, when properly implemented | No |

Example:

```text
Original:
Hello

Base64:
SGVsbG8=

SHA-256:
A fixed-length digest

AES-GCM:
Ciphertext plus authentication tag
```

Base64 is encoding, not encryption. Anyone can decode Base64 data without a secret key.

# 🗁 Authenticated Encryption

Authenticated Encryption with Associated Data (AEAD) provides confidentiality and integrity/authenticity for encrypted data.

AEAD algorithms produce ciphertext and an authentication tag.

They can also authenticate associated data that remains visible rather than encrypted.

Common AEAD algorithms:

* AES-GCM
* ChaCha20-Poly1305

Example conceptual structure:

```text
Plaintext
    |
    v
AEAD Encryption
    |
    +---- Ciphertext
    |
    +---- Authentication Tag
```

Associated data can include metadata such as:

* Record identifiers.
* Protocol headers.
* Version numbers.
* Context information.

The receiver must verify the authentication tag before accepting decrypted plaintext.

Important requirements:

* Never reuse a nonce with the same key when the algorithm requires nonce uniqueness.
* Use well-maintained cryptographic libraries.
* Do not ignore authentication failures.
* Avoid exposing partially decrypted or unauthenticated plaintext.
* Follow the algorithm's exact nonce and tag requirements.

# 🗁 Key Derivation Functions

A Key Derivation Function (KDF) derives cryptographic key material from an input secret.

Common uses include:

* Deriving encryption keys from a master secret.
* Separating keys for different purposes.
* Deriving keys from passwords.
* Producing keys for secure communication protocols.

Examples:

| KDF | Typical Use |
|---|---|
| HKDF | Deriving cryptographic keys from existing key material |
| PBKDF2 | Password-based key derivation |
| scrypt | Memory-hard password-based derivation |
| Argon2id | Memory-hard password hashing and password-based derivation |

A KDF should be selected according to its intended purpose. Password hashing and general-purpose key derivation have different requirements.

# 🗁 Cryptographic Randomness

Secure cryptographic systems require unpredictable random values.

A Cryptographically Secure Pseudorandom Number Generator (CSPRNG) provides random values suitable for security-sensitive operations.

Common uses:

* Generating session identifiers.
* Generating API secrets.
* Creating password reset tokens.
* Generating encryption keys.
* Generating salts.
* Generating nonces and challenges where required.

Never use ordinary application randomness for security-sensitive values.

JavaScript example:

```javascript
import { randomBytes, randomUUID } from "node:crypto";

// Generate a cryptographically secure random token.
const token = randomBytes(32).toString("base64url");

// Generate a UUID using Node.js cryptographic randomness.
const id = randomUUID();

console.log(token);
console.log(id);
```

`randomUUID()` is appropriate for identifiers, but a UUID should not automatically be treated as a substitute for every cryptographic key or secret.

# 🗁 Key Management Fundamentals

Cryptographic algorithms are only as secure as their key-management practices.

Key management includes:

* Key generation.
* Key storage.
* Key distribution.
* Key access control.
* Key rotation.
* Key revocation.
* Key backup and recovery.
* Key destruction.

Best practices:

* Generate keys using approved cryptographic libraries or managed key services.
* Never hardcode production keys in source code.
* Store sensitive keys in a suitable secrets manager, KMS, or HSM.
* Restrict key access using least privilege.
* Separate encryption keys from the data they protect.
* Use different keys for different purposes.
* Rotate keys according to risk and operational requirements.
* Maintain an auditable key lifecycle.
* Protect backups containing key material.
* Plan for compromise and revocation.

A strong encryption algorithm cannot compensate for an exposed private key.

# 🗁 Cryptographic Applications in Software Development

Cryptography appears throughout modern software architecture.

| Application | Cryptographic Mechanism |
|---|---|
| HTTPS | TLS |
| Password storage | Argon2id |
| Database encryption | Symmetric encryption |
| API message authentication | HMAC |
| Signed access tokens | Digital signatures or MACs |
| Software package verification | Digital signatures and hashes |
| Secure file transfer | TLS or secure transfer protocols |
| Session identifier generation | CSPRNG |
| Certificate validation | PKI and digital signatures |
| Secure key establishment | Key agreement protocols |

# 🗁 Cryptography in Node.js

Node.js provides cryptographic functionality through its built-in `node:crypto` module.

Example: SHA-256 hashing.

```javascript
import { createHash } from "node:crypto";

const message = "Hello World";

const digest = createHash("sha256")
  .update(message, "utf8")
  .digest("hex");

console.log(digest);
```

Example: HMAC generation.

```javascript
import { createHmac } from "node:crypto";

const secret = process.env.HMAC_SECRET;
const message = "Important application message";

if (!secret) {
  throw new Error("HMAC_SECRET is not configured");
}

const authenticationTag = createHmac("sha256", secret)
  .update(message, "utf8")
  .digest("hex");

console.log(authenticationTag);
```

Example: Secure random bytes.

```javascript
import { randomBytes } from "node:crypto";

const secret = randomBytes(32);

console.log(secret.toString("hex"));
```

These examples demonstrate individual primitives. Production systems must also define secure key storage, key rotation, message formats, verification behavior, and error handling.

# 🗁 Common Cryptographic Mistakes

| Mistake | Better Practice |
|---|---|
| Using Base64 as encryption | Use an appropriate encryption algorithm |
| Storing passwords using SHA-256 | Use Argon2id or another dedicated password-hashing algorithm |
| Reusing encryption nonces incorrectly | Follow algorithm-specific nonce requirements |
| Hardcoding encryption keys | Use managed secret or key storage |
| Using MD5 for security-sensitive hashing | Use SHA-256 or an appropriate modern algorithm |
| Implementing custom cryptographic algorithms | Use reviewed, maintained libraries |
| Encrypting data without integrity protection | Use authenticated encryption |
| Exposing private keys | Protect keys with strict access controls |
| Using predictable random values | Use a CSPRNG |
| Ignoring certificate validation | Validate certificates and trust chains correctly |
| Using one key for unrelated purposes | Apply key separation and domain separation |
| Ignoring key rotation | Establish a documented key lifecycle |

# 🗁 Cryptography Security Checklist

* [ ] Select algorithms appropriate for the security requirement.
* [ ] Use modern and maintained cryptographic libraries.
* [ ] Use authenticated encryption for confidential application data.
* [ ] Use dedicated password-hashing algorithms for passwords.
* [ ] Generate random values using a CSPRNG.
* [ ] Protect encryption and signing keys.
* [ ] Define key rotation and revocation procedures.
* [ ] Validate digital signatures and certificate chains correctly.
* [ ] Follow nonce and IV requirements.
* [ ] Avoid deprecated algorithms and insecure modes.
* [ ] Separate keys according to their purposes.
* [ ] Never implement cryptographic primitives manually.
* [ ] Test cryptographic failure cases, not only successful operations.

# 🗁 Final Recommendations

Cryptography should be treated as a carefully engineered security subsystem, not simply a collection of algorithms.

The most important principles are:

1. Understand the security property required before choosing an algorithm.
2. Distinguish encryption, hashing, encoding, MACs, and digital signatures.
3. Prefer authenticated encryption for data confidentiality and integrity.
4. Use Argon2id for password storage.
5. Use cryptographically secure randomness.
6. Protect keys throughout their lifecycle.
7. Prefer established protocols and maintained libraries.
8. Keep cryptographic implementations and dependencies updated.

Strong cryptography depends on correct algorithm selection, secure implementation, and disciplined key management.
