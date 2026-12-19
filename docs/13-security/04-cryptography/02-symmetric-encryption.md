# Symmetric Encryption

Symmetric encryption is a cryptographic technique that uses a shared secret key to encrypt and decrypt information.

It is one of the most widely used encryption mechanisms because it provides strong confidentiality with relatively low computational overhead.

Modern applications use symmetric encryption to protect database records, files, backups, application secrets, and network communication.

# 🗁 What Is Symmetric Encryption?

Symmetric encryption uses the same secret key, or equivalent shared key material, for both encryption and decryption.

The sender encrypts plaintext using a secret key. The receiver uses the corresponding secret key to recover the original plaintext.

```mermaid
flowchart LR
    A["Plaintext"] --> B["Encryption Algorithm"]
    K["Shared Secret Key"] --> B
    B --> C["Ciphertext"]
    C --> D["Decryption Algorithm"]
    K --> D
    D --> E["Original Plaintext"]
```

Example:

```text
Plaintext:
Hello World

Encryption:
AES-GCM

Secret Key:
A securely generated 256-bit key

Output:
Ciphertext + Authentication Tag
```

Without the correct key, recovering the original plaintext should be computationally infeasible.

# 🗁 How Symmetric Encryption Works

The encryption process generally involves four components:

1. Plaintext: The original information.
2. Secret key: The cryptographic key used for encryption.
3. Encryption algorithm: The mathematical transformation.
4. Ciphertext: The encrypted output.

The receiver uses the corresponding decryption operation and key to recover the plaintext.

```mermaid
sequenceDiagram
    participant A as Sender
    participant B as Receiver

    A->>A: Prepare plaintext
    A->>A: Encrypt using shared secret key
    A->>B: Send ciphertext
    B->>B: Decrypt using shared secret key
    B->>B: Recover plaintext
```

The encryption key must remain confidential. If an attacker obtains it, the attacker may be able to decrypt protected information.

# 🗁 Symmetric Encryption Characteristics

| Characteristic | Description |
|---|---|
| Key model | Shared secret key |
| Performance | Generally fast |
| Data size | Suitable for large amounts of data |
| Confidentiality | Protects plaintext from unauthorized disclosure |
| Key distribution | Requires secure key establishment or distribution |
| Scalability | Requires careful key management across communicating parties |
| Authentication | Not automatically provided by every encryption mode |

Symmetric encryption is commonly used after two parties establish shared cryptographic keys through a secure protocol.

# 🗁 Types of Symmetric Ciphers

Symmetric encryption algorithms are commonly divided into two categories.

**Block Ciphers**

Block ciphers process data in fixed-size blocks.

For example, AES processes blocks of 128 bits.

Common block ciphers:

| Algorithm | Block Size | Status |
|---|---:|---|
| AES | 128 bits | Recommended |
| DES | 64 bits | Obsolete |
| 3DES | 64 bits | Deprecated and unsuitable for new systems |
| Blowfish | 64 bits | Legacy; avoid for new designs |

Block ciphers generally require an appropriate operating mode when processing messages of arbitrary length.

**Stream Ciphers**

Stream ciphers generate a pseudorandom keystream that is combined with plaintext to produce ciphertext.

Common examples:

* ChaCha20.
* Salsa20.

Modern stream-cipher designs are useful in high-performance and network security applications.

ChaCha20 is commonly paired with Poly1305 to provide authenticated encryption.

# 🗁 Advanced Encryption Standard (AES)

AES is a widely adopted symmetric block cipher standardized by NIST.

It supports three key sizes:

| AES Variant | Key Size | Block Size |
|---|---:|---:|
| AES-128 | 128 bits | 128 bits |
| AES-192 | 192 bits | 128 bits |
| AES-256 | 256 bits | 128 bits |

AES performs encryption and decryption using a fixed-size block and a secret key.

Its standardized rounds depend on the key size:

| Variant | Number of Rounds |
|---|---:|
| AES-128 | 10 |
| AES-192 | 12 |
| AES-256 | 14 |

AES is widely used in:

* TLS.
* Database encryption.
* File encryption.
* Disk encryption.
* Secure application storage.
* Cloud encryption services.

AES is a block cipher, not an encryption mode. Its security in an application also depends on how it is used.

# 🗁 AES Encryption Modes

AES requires an operating mode to encrypt messages larger than a single block and to define how blocks are processed.

Common modes include:

| Mode | Description | Recommendation |
|---|---|---|
| ECB | Encrypts each block independently | Avoid |
| CBC | Chains blocks using an IV | Legacy; requires separate integrity protection |
| CTR | Converts a block cipher into a stream-like construction | Requires unique counter/nonce values and separate authentication |
| GCM | Provides authenticated encryption | Recommended |
| XTS | Designed for storage-device sector encryption | Suitable for disk encryption, not general message encryption |

**ECB Mode**

Electronic Codebook mode encrypts identical plaintext blocks into identical ciphertext blocks when using the same key.

This can reveal patterns in structured data.

```mermaid
flowchart TD
    A["Plaintext Block 1"] --> C["AES Encryption"]
    B["Plaintext Block 2"] --> D["AES Encryption"]
    K["Same Secret Key"] --> C
    K --> D
    C --> E["Ciphertext Block 1"]
    D --> F["Ciphertext Block 2"]
```

Because identical blocks produce identical ciphertext blocks, ECB does not provide suitable confidentiality for general application data.

**CBC Mode**

Cipher Block Chaining combines each plaintext block with the previous ciphertext block before encryption.

The first block uses an initialization vector.

CBC does not provide authentication by itself. Secure use requires appropriate padding handling and a separate integrity mechanism, with careful protection against padding-oracle attacks.

**CTR Mode**

Counter mode encrypts successive counter values to generate a keystream.

It requires unique counter/nonce inputs under a given key. Reusing them can expose plaintext relationships and severely compromise security.

**GCM Mode**

Galois/Counter Mode combines counter-mode encryption with authentication.

It provides:

* Confidentiality.
* Integrity.
* Authentication of ciphertext.
* Authentication of optional associated data.

AES-GCM is a strong default for general application encryption when implemented correctly.

# 🗁 Authenticated Encryption with Associated Data

Authenticated Encryption with Associated Data (AEAD) protects encrypted content and authenticates additional metadata.

The encrypted content is called plaintext. Additional metadata supplied to the encryption operation is called associated data.

Example:

```text
Plaintext:
Sensitive customer information

Associated Data:
Record ID: 1052
Schema Version: 2

Encryption Output:
Ciphertext
Authentication Tag
```

Associated data remains visible but cannot be modified without causing authentication verification to fail.

```mermaid
flowchart TD
    A["Plaintext"] --> D["AEAD Encryption"]
    B["Associated Data"] --> D
    C["Secret Key + Nonce"] --> D
    D --> E["Ciphertext"]
    D --> F["Authentication Tag"]
    E --> G["Transmission or Storage"]
    F --> G
```

Common AEAD algorithms:

* AES-GCM.
* ChaCha20-Poly1305.

Important rules:

* Verify the authentication tag before accepting decrypted plaintext.
* Never ignore authentication failures.
* Use unique nonces for each encryption operation under the same key when required by the algorithm.
* Follow the exact nonce length and tag requirements.
* Use well-maintained cryptographic libraries.

# 🗁 Nonces and Initialization Vectors

A nonce is a value used once within a defined cryptographic context. An initialization vector is a value used to initialize certain encryption modes.

Their requirements depend on the algorithm.

For AES-GCM:

* Nonce uniqueness under a given key is essential.
* A 96-bit nonce is the standard recommended size for common GCM usage.
* Random nonce generation requires careful collision-risk management.
* Counter-based allocation can provide uniqueness when designed correctly.
* Nonces are generally not secret, but they must be stored or transmitted with the ciphertext.

Example encrypted-data structure:

```json
{
  "algorithm": "aes-256-gcm",
  "nonce": "base64-encoded-nonce",
  "ciphertext": "base64-encoded-ciphertext",
  "tag": "base64-encoded-authentication-tag"
}
```

The JSON structure is illustrative. Production systems should also define versioning, key identifiers, encoding rules, and associated-data conventions.

# 🗁 ChaCha20-Poly1305

ChaCha20-Poly1305 is an authenticated encryption construction combining:

* ChaCha20 for encryption.
* Poly1305 for message authentication.

It is commonly used in modern network protocols and applications.

Characteristics:

* Provides confidentiality and authentication.
* Performs well in software implementations.
* Can be useful on systems without AES hardware acceleration.
* Requires correct nonce management.
* Is supported by modern cryptographic libraries.

AES-GCM and ChaCha20-Poly1305 are both strong choices when implemented according to their specifications.

# 🗁 Symmetric vs Asymmetric Encryption

| Feature | Symmetric Encryption | Asymmetric Cryptography |
|---|---|---|
| Key model | Shared secret | Public/private key pair |
| Performance | Generally faster | Generally slower |
| Large data encryption | Suitable | Usually not used directly |
| Key distribution | Shared secret must be established securely | Public key can be distributed |
| Digital signatures | Not provided by ordinary symmetric encryption | Supported |
| Typical algorithms | AES, ChaCha20 | RSA, ECC-based schemes |

Modern secure communication protocols commonly combine both approaches.

For example, TLS uses asymmetric cryptographic mechanisms during authentication and key establishment, then symmetric authenticated encryption for application data.

# 🗁 Key Management for Symmetric Encryption

A symmetric encryption system depends heavily on the protection of its shared secret key.

Key-management responsibilities include:

* Secure key generation.
* Key storage.
* Key distribution.
* Access control.
* Key rotation.
* Key revocation.
* Backup and recovery.
* Key destruction.

Best practices:

* Generate keys using a cryptographically secure random number generator.
* Use an appropriate key size.
* Never hardcode production encryption keys.
* Store keys separately from encrypted data.
* Use a secrets manager, KMS, or HSM where appropriate.
* Restrict access using least privilege.
* Separate keys by environment and purpose.
* Maintain key identifiers and versioning.
* Define procedures for key compromise and rotation.
* Protect encryption-key backups.

A secure algorithm cannot protect data if its encryption key is exposed.

# 🗁 Envelope Encryption

Envelope encryption is a key-management technique in which data is encrypted using a Data Encryption Key (DEK), and the DEK is protected using a Key Encryption Key (KEK).

This reduces the need to use a long-lived master key directly for every data-encryption operation.

```mermaid
flowchart TD
    A["Sensitive Data"] --> B["Encrypt with DEK"]
    D["Data Encryption Key"] --> B
    B --> E["Encrypted Data"]
    D --> F["Encrypt DEK with KEK"]
    G["Key Encryption Key"] --> F
    F --> H["Encrypted DEK"]
    E --> I["Store Encrypted Data"]
    H --> I
```

Benefits:

* Supports centralized key management.
* Allows data keys to be protected independently.
* Simplifies some key-rotation workflows.
* Reduces direct exposure of master key material.
* Works well with cloud KMS services.

The DEK and KEK must both be protected appropriately. Envelope encryption does not eliminate key-management responsibilities.

# 🗁 Symmetric Encryption in Node.js

Node.js provides symmetric encryption through the built-in `node:crypto` module.

The following example demonstrates AES-256-GCM.

```javascript
import {
  createCipheriv,
  createDecipheriv,
  randomBytes
} from "node:crypto";

const algorithm = "aes-256-gcm";

// Generate a 256-bit key.
// In production, retrieve this from secure key management.
const key = randomBytes(32);

// Generate a unique 96-bit nonce for this encryption operation.
const nonce = randomBytes(12);

function encrypt(plaintext) {
  const cipher = createCipheriv(
    algorithm,
    key,
    nonce
  );

  const ciphertext = Buffer.concat([
    cipher.update(plaintext, "utf8"),
    cipher.final()
  ]);

  const tag = cipher.getAuthTag();

  return {
    nonce: nonce.toString("base64"),
    ciphertext: ciphertext.toString("base64"),
    tag: tag.toString("base64")
  };
}

function decrypt(encrypted) {
  const decipher = createDecipheriv(
    algorithm,
    key,
    Buffer.from(encrypted.nonce, "base64")
  );

  decipher.setAuthTag(
    Buffer.from(encrypted.tag, "base64")
  );

  const plaintext = Buffer.concat([
    decipher.update(
      Buffer.from(encrypted.ciphertext, "base64")
    ),
    decipher.final()
  ]);

  return plaintext.toString("utf8");
}

const encrypted = encrypt("Sensitive application data");

const decrypted = decrypt(encrypted);

console.log("Encrypted:", encrypted);
console.log("Decrypted:", decrypted);
```

Important implementation notes:

* The example uses a newly generated nonce for one encryption operation.
* A production system must persist and manage the key securely.
* Every encryption operation under the same key must receive a unique nonce.
* The nonce, ciphertext, and authentication tag must be stored together.
* The authentication tag must be verified during decryption.
* Authentication failures must cause decryption to fail.
* The example does not implement key rotation, key identifiers, or persistent storage.

Do not reuse a fixed nonce across encryption operations.

# 🗁 Encrypting Database Fields

Applications sometimes need to encrypt selected database fields before storage.

Examples include:

* Government identification numbers.
* Financial information.
* Sensitive personal information.
* Confidential business data.
* Private integration credentials.

A typical architecture:

```mermaid
flowchart TD
    A["Application"] --> B["Retrieve Encryption Key"]
    B --> C["Encrypt Sensitive Field"]
    C --> D["Store Ciphertext and Metadata"]
    D --> E["Database"]
    E --> F["Retrieve Encrypted Record"]
    F --> G["Verify and Decrypt"]
    G --> H["Application"]
```

Considerations:

* Encrypt only fields that require application-level confidentiality.
* Use authenticated encryption.
* Keep encryption keys outside the database.
* Define how keys are rotated.
* Avoid exposing plaintext through logs, debugging, or analytics.
* Consider search, indexing, sorting, and reporting limitations.
* Use appropriate access controls around decryption operations.

Database-level encryption and application-level field encryption solve different problems. A system may need both.

# 🗁 Common Symmetric Encryption Mistakes

| Mistake | Better Practice |
|---|---|
| Using ECB mode | Prefer an authenticated encryption construction |
| Reusing AES-GCM nonces | Guarantee nonce uniqueness under each key |
| Using weak or predictable keys | Generate keys using a CSPRNG |
| Hardcoding keys in source code | Use managed key storage |
| Storing keys beside encrypted data without protection | Separate and protect key material |
| Ignoring authentication tags | Verify tags before accepting plaintext |
| Using CBC without integrity protection | Prefer AEAD for new designs |
| Using one key for every purpose | Apply key separation |
| Implementing AES manually | Use maintained cryptographic libraries |
| Ignoring key rotation | Establish a documented key lifecycle |

# 🗁 Symmetric Encryption Security Checklist

* [ ] Use a modern symmetric encryption algorithm.
* [ ] Prefer AES-GCM or ChaCha20-Poly1305 for general application encryption.
* [ ] Generate encryption keys using a CSPRNG.
* [ ] Use appropriate key sizes.
* [ ] Guarantee nonce uniqueness where required.
* [ ] Authenticate associated data when necessary.
* [ ] Verify authentication tags during decryption.
* [ ] Protect keys using a suitable key-management system.
* [ ] Store encryption metadata with ciphertext.
* [ ] Separate keys by environment and purpose.
* [ ] Implement key rotation and revocation procedures.
* [ ] Handle decryption failures securely.
* [ ] Never implement cryptographic primitives manually.

# 🗁 Final Recommendations

Symmetric encryption is an essential mechanism for protecting sensitive application data efficiently.

For modern software systems:

1. Prefer AES-GCM or ChaCha20-Poly1305.
2. Generate keys using cryptographically secure randomness.
3. Never reuse nonces incorrectly.
4. Use authenticated encryption rather than encryption-only constructions.
5. Protect keys independently from encrypted data.
6. Consider envelope encryption for large-scale key management.
7. Use maintained cryptographic libraries.
8. Design key rotation and recovery before deploying encryption.

The security of symmetric encryption depends not only on the algorithm but also on nonce management, key protection, and correct implementation.
