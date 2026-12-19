# Asymmetric Encryption

Asymmetric cryptography is a cryptographic approach that uses a mathematically related pair of keys: a public key and a private key.

Unlike symmetric encryption, which relies on a shared secret, asymmetric cryptography allows parties to communicate securely without first sharing a common encryption key.

It is also the foundation of digital signatures, public-key infrastructure (PKI), certificate-based authentication, and many secure communication protocols.

# 🗁 What Is Asymmetric Cryptography?

Asymmetric cryptography uses two related keys:

* **Public key:** Can be shared with other parties.
* **Private key:** Must remain confidential and under the control of its owner.

The keys are mathematically related, but deriving the private key from the public key should be computationally infeasible when secure algorithms and parameters are used.

```mermaid
flowchart TD
    A["Key Pair Generation"] --> B["Public Key"]
    A --> C["Private Key"]
    B --> D["Distribute Public Key"]
    C --> E["Protect Private Key"]
    D --> F["Other Parties"]
    E --> G["Authorized Private-Key Operations"]
```

Asymmetric cryptography supports several different operations:

* Public-key encryption and private-key decryption.
* Private-key signing and public-key signature verification.
* Public-key key agreement with corresponding private-key material.

These operations are related but are not interchangeable.

# 🗁 How Asymmetric Encryption Works

In a public-key encryption scheme, the sender encrypts information using the recipient's public key.

The recipient uses the corresponding private key to decrypt it.

```mermaid
sequenceDiagram
    participant A as Sender
    participant B as Receiver

    B->>B: Generate public/private key pair
    B->>A: Share public key
    A->>A: Encrypt data using public key
    A->>B: Send ciphertext
    B->>B: Decrypt using private key
    B->>B: Recover plaintext
```

Example:

```text
Original Message:
Confidential application data

Recipient Public Key:
Used for encryption

Ciphertext:
Encrypted message

Recipient Private Key:
Used for decryption

Recovered Message:
Confidential application data
```

Only the corresponding private-key holder should be able to decrypt the ciphertext, assuming the scheme is secure and the private key remains protected.

# 🗁 Public Key and Private Key

The two keys have different responsibilities.

| Feature | Public Key | Private Key |
|---|---|---|
| Visibility | Publicly distributable | Must remain secret |
| Encryption | Used by supported public-key encryption schemes | Used for corresponding decryption |
| Decryption | Not used for ordinary private-key decryption | Used for corresponding decryption |
| Digital signatures | Used to verify signatures | Used to create signatures |
| Key agreement | Used with private key material to derive shared secrets | Used to derive shared secrets |
| Storage | Can be distributed and published | Requires secure storage |

A public key does not need to be confidential, but its authenticity and association with the intended identity must be established.

An attacker who replaces a recipient's public key with their own may perform a man-in-the-middle attack if the replacement is not detected.

# 🗁 Asymmetric Cryptography Operations

Asymmetric cryptography supports several important operations.

**Public-Key Encryption**

A sender encrypts data using the recipient's public key.

The recipient decrypts it using the corresponding private key.

**Digital Signatures**

A sender signs a message using their private key.

A receiver verifies the signature using the sender's public key.

**Key Agreement**

Two parties use their private keys and the other party's public key to derive a shared secret.

The shared secret can then be used to derive symmetric encryption keys.

# 🗁 RSA Algorithm

RSA is a widely known asymmetric cryptographic algorithm based on the mathematical difficulty of factoring large composite integers.

RSA supports:

* Public-key encryption.
* Digital signatures.

The key pair consists of:

* Public modulus and public exponent.
* Private exponent and associated private parameters.

RSA's security depends on appropriate key sizes, secure padding schemes, and correct implementation.

Common RSA applications:

* Certificate-based systems.
* Digital signatures.
* Legacy public-key encryption systems.
* Secure key transport in compatible protocols.

Recommended practices:

* Use RSA keys of at least 2048 bits where RSA is required.
* Prefer RSA-PSS for new signature designs.
* Use RSA-OAEP for RSA encryption.
* Avoid textbook RSA without secure padding.
* Protect private keys using suitable key-management systems.
* Follow the cryptographic protocol's exact requirements.

RSA should not generally be used to encrypt large application files directly. Hybrid encryption is more appropriate.

# 🗁 Elliptic Curve Cryptography

Elliptic Curve Cryptography (ECC) is a family of asymmetric cryptographic techniques based on mathematical operations over elliptic curves.

ECC provides strong security with relatively small key sizes compared with traditional RSA systems.

Common ECC applications include:

* Digital signatures.
* Key agreement.
* TLS.
* Secure messaging.
* Device authentication.

Important algorithms:

| Algorithm | Purpose |
|---|---|
| ECDSA | Digital signatures |
| ECDH | Elliptic-curve key agreement |
| X25519 | Modern Diffie–Hellman key agreement |
| Ed25519 | Digital signatures |

These algorithms have different roles. For example, Ed25519 is a signature scheme, while X25519 is a key-agreement scheme.

# 🗁 RSA vs ECC

| Feature | RSA | ECC |
|---|---|---|
| Mathematical foundation | Integer factorization | Elliptic-curve discrete logarithm problems |
| Key size | Larger | Smaller for comparable classical security levels |
| Digital signatures | Supported | Supported |
| Key agreement | Not directly provided by ordinary RSA encryption | Supported through ECDH variants |
| Performance | Depends on operation and key size | Depends on curve and operation |
| Common use | Compatibility, signatures, encryption | Modern signatures and key agreement |

Approximate classical security-level comparison:

| Security Level | RSA Modulus | ECC Key Size |
|---|---:|---:|
| 112 bits | 2048 bits | 224–255 bits, depending on curve |
| 128 bits | 3072 bits | 256–383 bits, depending on curve |
| 192 bits | 7680 bits | 384–511 bits, depending on curve |
| 256 bits | 15360 bits | 512+ bits, depending on curve |

These are approximate security-equivalence estimates, not interchangeable implementation recommendations.

# 🗁 Digital Signatures

Digital signatures provide a mechanism for verifying the authenticity and integrity of data.

A sender creates a signature using a private signing key. A receiver verifies it using the corresponding public key.

```mermaid
flowchart TD
    A["Original Message"] --> B["Signing Operation"]
    C["Sender Private Key"] --> B
    B --> D["Digital Signature"]
    A --> E["Transmit Message"]
    D --> F["Transmit Signature"]
    E --> G["Verification"]
    F --> G
    H["Sender Public Key"] --> G
    G --> I{"Valid Signature?"}
    I -->|Yes| J["Accept Integrity and Signature"]
    I -->|No| K["Reject Message"]
```

Common uses:

* Signing software releases.
* Verifying application packages.
* Signing documents.
* Authenticating certificates.
* Verifying API messages in suitable architectures.

A valid signature proves that the corresponding private key was used to sign the data. Establishing who controls that key requires an appropriate trust and identity-verification process.

# 🗁 Key Agreement with Diffie–Hellman

Diffie–Hellman key agreement allows two parties to derive a shared secret over an insecure communication channel.

An attacker observing the exchange should not be able to feasibly calculate the shared secret.

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob

    A->>A: Generate private value
    B->>B: Generate private value
    A->>B: Send public key material
    B->>A: Send public key material
    A->>A: Derive shared secret
    B->>B: Derive shared secret
    Note over A,B: Both derive the same shared secret
```

The shared secret can be passed through a key derivation function such as HKDF to generate symmetric encryption keys.

Important security requirements:

* Authenticate the key exchange to prevent man-in-the-middle attacks.
* Use approved groups or curves.
* Generate private values securely.
* Use secure key derivation.
* Avoid reusing ephemeral private values improperly.

# 🗁 Ephemeral Keys and Forward Secrecy

Ephemeral keys are temporary key material generated for a particular session or exchange.

Forward secrecy means that compromise of a long-term authentication private key should not allow an attacker to decrypt previously recorded sessions, assuming ephemeral key material was properly generated and discarded.

Modern TLS deployments commonly use ephemeral Diffie–Hellman key exchange, such as ECDHE or its X25519-based variant.

```mermaid
flowchart TD
    A["Client Starts Connection"] --> B["Generate Ephemeral Key"]
    C["Server Starts Connection"] --> D["Generate Ephemeral Key"]
    B --> E["Authenticated Key Exchange"]
    D --> E
    E --> F["Derive Session Secrets"]
    F --> G["Secure Symmetric Communication"]
    G --> H["Discard Ephemeral Private Material"]
```

Forward secrecy does not protect a session whose endpoint has already been compromised while the session is active.

# 🗁 Hybrid Encryption

Asymmetric cryptography is generally slower than symmetric encryption.

Hybrid encryption combines asymmetric and symmetric cryptography to benefit from both.

The sender generates a random Data Encryption Key (DEK), encrypts the actual data using a symmetric authenticated encryption algorithm, and securely protects the DEK using an asymmetric mechanism or key-establishment protocol.

```mermaid
flowchart TD
    A["Application Data"] --> B["Symmetric Encryption"]
    C["Generate Random DEK"] --> B
    B --> D["Encrypted Data"]
    C --> E["Public-Key Protection"]
    F["Recipient Public Key"] --> E
    E --> G["Protected DEK"]
    D --> H["Send Both"]
    G --> H
    H --> I["Recipient"]
    I --> J["Recover DEK Using Private Key"]
    J --> K["Decrypt Application Data"]
```

Advantages:

* Efficient encryption of large data.
* Public-key-based key establishment or key protection.
* Easier key distribution.
* Suitable for secure file exchange and envelope encryption architectures.

In modern TLS, the handshake generally uses authenticated key agreement to derive symmetric traffic keys rather than directly encrypting application data with an RSA public key.

# 🗁 Public Key Infrastructure (PKI)

Public Key Infrastructure (PKI) establishes trust relationships between identities and public keys.

It uses digital certificates, certificate authorities, registration processes, and validation mechanisms.

A digital certificate binds a public key to an identity or domain according to a defined certificate profile.

Common PKI components:

| Component | Responsibility |
|---|---|
| Certificate Authority (CA) | Issues and signs certificates |
| Registration Authority (RA) | Performs registration and identity checks |
| Digital Certificate | Binds a public key to an identity or domain |
| Certificate Chain | Establishes a path from an end-entity certificate to a trusted root |
| Root CA | Acts as a trust anchor |
| Intermediate CA | Issues certificates under a trusted CA hierarchy |
| Certificate Revocation List (CRL) | Publishes certificates revoked by a CA |
| OCSP | Provides certificate-status information |

A simplified certificate chain:

```mermaid
flowchart TD
    A["Trusted Root CA"] --> B["Intermediate CA"]
    B --> C["Server Certificate"]
    C --> D["Website or Service"]
    E["Client Trust Store"] --> A
    F["Certificate Validation"] --> G["Verify Chain and Identity"]
```

Certificate validation must verify more than the signature. It also includes validity periods, hostname or identity matching, trust anchors, constraints, and applicable revocation policy.

# 🗁 Asymmetric Cryptography in Node.js

Node.js provides asymmetric cryptographic operations through its built-in `node:crypto` module.

Example: generating an RSA key pair.

```javascript
import { generateKeyPairSync } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("rsa", {
  modulusLength: 3072,
  publicKeyEncoding: {
    type: "spki",
    format: "pem"
  },
  privateKeyEncoding: {
    type: "pkcs8",
    format: "pem"
  }
});

console.log(publicKey);
console.log(privateKey);
```

This example generates a key pair in memory. Production private keys should be stored using an appropriate secure key-management mechanism rather than printed to logs or committed to source control.

Example: RSA-OAEP encryption and decryption.

```javascript
import {
  generateKeyPairSync,
  publicEncrypt,
  privateDecrypt,
  constants
} from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("rsa", {
  modulusLength: 3072
});

const plaintext = Buffer.from("Confidential message");

const ciphertext = publicEncrypt(
  {
    key: publicKey,
    padding: constants.RSA_PKCS1_OAEP_PADDING,
    oaepHash: "sha256"
  },
  plaintext
);

const decrypted = privateDecrypt(
  {
    key: privateKey,
    padding: constants.RSA_PKCS1_OAEP_PADDING,
    oaepHash: "sha256"
  },
  ciphertext
);

console.log(decrypted.toString("utf8"));
```

RSA-OAEP is suitable for encrypting small messages or key material within its size constraints. Use hybrid encryption for larger data.

Example: creating and verifying a digital signature.

```javascript
import {
  generateKeyPairSync,
  sign,
  verify
} from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("ed25519");

const message = Buffer.from("Important application message");

const signature = sign(null, message, privateKey);

const isValid = verify(
  null,
  message,
  publicKey,
  signature
);

console.log("Signature valid:", isValid);
```

Ed25519 uses its own defined signing construction. The `null` digest argument is intentional for this algorithm in Node.js.

# 🗁 Common Asymmetric Cryptography Mistakes

| Mistake | Better Practice |
|---|---|
| Exposing private keys | Store private keys securely |
| Trusting unverified public keys | Establish public-key authenticity |
| Using RSA without secure padding | Use RSA-OAEP or RSA-PSS as appropriate |
| Using public-key encryption for large files | Use hybrid encryption |
| Ignoring certificate validation | Validate certificate chains and identities |
| Using weak key sizes | Follow current cryptographic recommendations |
| Reusing ephemeral private material carelessly | Follow secure key-agreement requirements |
| Confusing signatures with encryption | Use the correct operation for each security objective |
| Ignoring key compromise | Implement revocation and replacement procedures |
| Implementing algorithms manually | Use established cryptographic libraries |

# 🗁 Asymmetric Cryptography Security Checklist

* [ ] Generate key pairs using approved cryptographic libraries.
* [ ] Protect private keys against unauthorized access.
* [ ] Distribute public keys through authenticated channels or trusted PKI.
* [ ] Use secure algorithms and parameters.
* [ ] Use RSA-OAEP for appropriate RSA encryption use cases.
* [ ] Use RSA-PSS or suitable modern signature schemes.
* [ ] Prefer modern elliptic-curve mechanisms where appropriate.
* [ ] Authenticate key exchanges.
* [ ] Use ephemeral key agreement when forward secrecy is required.
* [ ] Validate certificate chains and identities.
* [ ] Establish private-key rotation and revocation procedures.
* [ ] Never use asymmetric encryption as a substitute for every cryptographic operation.
* [ ] Avoid implementing cryptographic primitives manually.

# 🗁 Final Recommendations

Asymmetric cryptography makes secure communication and digital identity verification possible without requiring every participant to share a secret in advance.

For modern software systems:

1. Protect private keys using secure key-management systems.
2. Use public keys only after establishing their authenticity.
3. Prefer modern algorithms and secure parameters.
4. Use hybrid encryption for large data.
5. Use digital signatures when authenticity and integrity verification are required.
6. Use authenticated ephemeral key agreement for forward secrecy.
7. Validate digital certificates and trust chains.
8. Use established protocols and maintained cryptographic libraries.

Asymmetric cryptography is most effective when combined with symmetric authenticated encryption, secure key management, and a reliable trust infrastructure.
