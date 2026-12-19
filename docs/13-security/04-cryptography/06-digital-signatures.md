# Digital Signatures

Digital signatures are cryptographic mechanisms used to verify the authenticity and integrity of digital data.

They use asymmetric cryptography, where a signer possesses a private key and distributes a corresponding public key for verification.

A digital signature helps a recipient determine whether:

* A message was signed using the corresponding private key.
* The signed data has been modified after signing.
* The signature is valid under the selected cryptographic algorithm and verification key.

Digital signatures are fundamental to secure software distribution, TLS certificates, document signing, code signing, financial systems, and digital identity.

# 🗁 What Is a Digital Signature?

A digital signature is a cryptographic value generated using a private signing key and a message.

The corresponding public key is used to verify the signature.

```text
Original Message
       |
       v
Signing Algorithm
       |
       +---- Private Key
       |
       v
Digital Signature
       |
       v
Message + Signature
```

The recipient receives the message and signature, then verifies them using the signer's public key.

```mermaid
flowchart TD
    A["Original Message"] --> B["Digital Signature Algorithm"]
    C["Private Signing Key"] --> B
    B --> D["Digital Signature"]
    E["Message + Signature"] --> F["Recipient"]
    D --> E
    G["Public Verification Key"] --> H["Signature Verification"]
    F --> H
    H --> I{"Signature Valid?"}
    I -->|Yes| J["Accept as Cryptographically Valid"]
    I -->|No| K["Reject or Investigate"]
```

A valid signature establishes that the signature corresponds to the message and verification key. It does not automatically establish the real-world identity of the signer; that depends on how the public key is authenticated and trusted.

# 🗁 Why Digital Signatures Are Needed

Digital communication often involves transferring documents, software packages, API messages, and other important data.

A recipient needs a way to verify that the received information has not been modified and that it was signed by the holder of a particular private key.

Digital signatures address these requirements.

Common applications include:

* Signing electronic documents.
* Verifying software publishers.
* Authenticating software updates.
* Signing TLS certificates.
* Verifying API messages.
* Signing financial transactions.
* Establishing trust in software distribution.

# 🗁 How Digital Signatures Work

Digital signature systems generally involve three main operations:

**Key Generation**

The signer generates a private and public key pair.

**Signing**

The signer uses the private key and a defined message representation to produce a signature.

**Verification**

The recipient uses the public key, message, and signature to determine whether verification succeeds.

```mermaid
sequenceDiagram
    participant S as Signer
    participant R as Recipient

    S->>S: Generate private and public keys
    S->>S: Prepare message
    S->>S: Sign message using private key
    S->>R: Send message and signature
    S->>R: Provide authenticated public key
    R->>R: Verify signature
    alt Verification succeeds
        R->>R: Accept signature as valid
    else Verification fails
        R->>R: Reject signature
    end
```

The public key must be obtained through a trustworthy mechanism. Otherwise, an attacker could substitute a different public key and mislead the recipient.

# 🗁 Main Properties of Digital Signatures

Digital signatures provide several important security properties.

**Authentication**

A valid signature demonstrates that the message was signed by someone possessing the corresponding private key.

**Integrity**

If the signed message changes, signature verification should fail.

**Public Verifiability**

Anyone who possesses the correct public key and verification algorithm can verify the signature.

**Unforgeability**

A secure signature scheme should make it computationally infeasible to create a valid signature for a new message without the private signing key.

**Non-Repudiation Support**

Digital signatures can support non-repudiation by providing cryptographic evidence of signing.

However, non-repudiation is not guaranteed by cryptography alone. It also depends on private-key control, identity verification, certificate trust, audit records, legal requirements, and operational procedures.

# 🗁 Digital Signature vs Encryption

Digital signatures and encryption both use cryptography, but they solve different security problems.

| Feature | Digital Signature | Encryption |
|---|---|---|
| Primary purpose | Authenticity and integrity | Confidentiality |
| Main operation | Signing and verification | Encryption and decryption |
| Private key | Used for signing | May be used for decryption in asymmetric encryption |
| Public key | Used for verification | May be used for encryption |
| Confidentiality | Not provided | Provided when correctly implemented |
| Integrity | Yes, for signed data | Use authenticated encryption for integrity and authenticity |

A signature does not hide the message.

If confidentiality is also required, use an appropriate encryption mechanism in addition to a digital signature, or use a well-designed authenticated encryption protocol.

# 🗁 Digital Signature vs MAC

Both digital signatures and Message Authentication Codes provide integrity and authentication, but their key models differ.

| Feature | Digital Signature | MAC |
|---|---|---|
| Key model | Asymmetric | Symmetric |
| Signing or generation | Private key | Shared secret |
| Verification | Public key | Shared secret |
| Public verification | Yes | No |
| Third-party verification | Possible | Not independently possible |
| Non-repudiation support | Possible under appropriate conditions | No independent non-repudiation |
| Typical use | Document and software signing | API and service authentication |

Digital signatures are especially useful when many recipients need to verify a message without sharing the signer's private key.

# 🗁 Digital Signature Components

A digital signature system usually includes several components.

**Private Key**

A secret key controlled by the signer. It must remain protected.

**Public Key**

The corresponding key used by recipients to verify signatures.

**Signing Algorithm**

The cryptographic algorithm that generates the signature.

**Verification Algorithm**

The corresponding algorithm that validates the signature.

**Message**

The data being signed.

**Signature**

The cryptographic output generated by the signing operation.

**Certificate**

An optional digitally signed document that binds a public key to an identity or subject under a trust framework.

A public key can be used without a certificate, but a certificate or another trusted key-distribution mechanism is often needed to establish whose key it is.

# 🗁 Digital Signature Algorithms

Several digital signature algorithms are widely used.

| Algorithm | Description |
|---|---|
| RSA-PSS | RSA-based signature scheme with probabilistic padding |
| ECDSA | Elliptic Curve Digital Signature Algorithm |
| Ed25519 | Edwards-curve digital signature scheme |
| Ed448 | Higher-security elliptic-curve signature scheme |
| DSA | Legacy signature algorithm; not recommended for new systems |

**RSA-PSS**

RSA-PSS is a modern RSA signature scheme using probabilistic salt-based padding.

It is generally preferred over older RSA signature padding schemes for new RSA signature designs.

**ECDSA**

ECDSA is an elliptic-curve signature algorithm.

It requires careful nonce generation. Reusing or predictably generating signing nonces can expose the private key.

**Ed25519**

Ed25519 is a modern signature scheme designed for efficient signing and verification.

It is commonly selected for applications that support it.

Algorithm selection must account for interoperability, cryptographic library support, protocol requirements, and key-management infrastructure.

# 🗁 Hash-Then-Sign Process

Many digital signature schemes process a message through a hash function as part of signing.

The resulting digest is used by the signature scheme.

```mermaid
flowchart TD
    A["Original Message"] --> B["Cryptographic Hash"]
    B --> C["Message Digest"]
    C --> D["Signature Algorithm"]
    E["Private Key"] --> D
    D --> F["Digital Signature"]
```

The receiver uses the public key and the original message to verify the signature.

Modern signature libraries generally handle the required hashing and signature encoding internally.

Developers should use the library's documented signing and verification interfaces rather than manually constructing signature formats.

# 🗁 RSA-PSS Digital Signature

RSA-PSS is a signature scheme based on RSA.

It uses probabilistic encoding before the RSA signing operation.

Important characteristics:

* Uses an RSA private key for signing.
* Uses the corresponding RSA public key for verification.
* Supports secure hash functions such as SHA-256.
* Uses randomized padding.
* Is suitable for modern RSA signature applications.

RSA-PSS is a signature scheme, not an encryption scheme.

For RSA encryption, RSA-OAEP is a separate construction.

# 🗁 ECDSA Digital Signature

ECDSA uses elliptic-curve mathematics to generate and verify digital signatures.

It can provide strong security with relatively small keys.

Important characteristics:

* Uses an elliptic-curve key pair.
* Requires secure nonce generation.
* Supports multiple standardized curves.
* Is used in several cryptographic protocols.
* Requires careful implementation and signature encoding.

The signing nonce must be generated according to the algorithm's security requirements.

A weak or reused ECDSA nonce can compromise the private key.

# 🗁 Ed25519 Digital Signature

Ed25519 is a modern digital signature scheme based on Edwards-curve cryptography.

It is designed to provide efficient signing and verification.

Advantages include:

* Fast signing and verification.
* Compact public keys.
* Compact signatures.
* Deterministic signing.
* Reduced dependence on externally generated per-signature randomness.

Ed25519 is supported by many modern cryptographic libraries and applications.

# 🗁 Digital Signature Verification

Verification determines whether a signature is valid for a specific message and public key.

A simplified process:

1. Obtain the original message.
2. Obtain the signature.
3. Obtain the authenticated public key.
4. Run the appropriate verification algorithm.
5. Check the verification result.
6. Accept or reject the signature according to application policy.

```mermaid
flowchart TD
    A["Received Message"] --> D["Signature Verification"]
    B["Received Signature"] --> D
    C["Trusted Public Key"] --> D
    D --> E{"Verification Successful?"}
    E -->|Yes| F["Message Matches Valid Signature"]
    E -->|No| G["Reject Signature"]
```

A successful result does not prove that the message is safe, authorized, or free from malicious content. It only establishes the relevant cryptographic signature relationship.

# 🗁 Digital Signatures in Node.js

Node.js provides signing and verification functionality through the built-in `node:crypto` module.

The following example demonstrates Ed25519 key generation, signing, and verification.

```javascript
import {
  generateKeyPairSync,
  sign,
  verify
} from "node:crypto";

// Generate an Ed25519 key pair.
const { publicKey, privateKey } = generateKeyPairSync("ed25519");

// Message to sign.
const message = Buffer.from(
  "Important application document",
  "utf8"
);

// Generate digital signature.
const signature = sign(
  null,
  message,
  privateKey
);

// Verify digital signature.
const isValid = verify(
  null,
  message,
  publicKey,
  signature
);

console.log("Signature valid:", isValid);
```

For Ed25519, Node.js uses `null` for the digest algorithm argument because the algorithm handles its own hashing internally.

# 🗁 Detecting Message Modification

A signature should fail verification if the signed message changes.

Example:

```javascript
import {
  generateKeyPairSync,
  sign,
  verify
} from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("ed25519");

const originalMessage = Buffer.from(
  "Transfer amount: 100",
  "utf8"
);

const modifiedMessage = Buffer.from(
  "Transfer amount: 900",
  "utf8"
);

const signature = sign(
  null,
  originalMessage,
  privateKey
);

const originalValid = verify(
  null,
  originalMessage,
  publicKey,
  signature
);

const modifiedValid = verify(
  null,
  modifiedMessage,
  publicKey,
  signature
);

console.log("Original message:", originalValid);
console.log("Modified message:", modifiedValid);
```

Expected result:

```text
Original message: true
Modified message: false
```

The signature is bound to the original message.

# 🗁 Digital Certificates and Public Key Trust

A public key alone does not establish the identity of its owner.

An attacker could replace a public key with their own key and claim it belongs to a trusted organization.

Digital certificates help solve this problem by binding public keys to identities through a trusted certification process.

A certificate typically contains:

* Subject identity.
* Public key.
* Issuer identity.
* Validity period.
* Serial number.
* Key usage and extended key usage.
* Digital signature from the issuer.

A Certificate Authority (CA) signs certificates to establish trust within a Public Key Infrastructure (PKI).

```mermaid
flowchart TD
    A["Certificate Authority"] --> B["Signs Digital Certificate"]
    B --> C["Certificate Contains Public Key and Identity"]
    C --> D["Application Receives Certificate"]
    D --> E["Validate Certificate Chain"]
    E --> F["Trust Decision"]
```

Certificate validation must include appropriate checks such as chain validation, validity dates, intended usage, and identity matching.

# 🗁 Common Applications of Digital Signatures

**Document Signing**

Digital signatures can authenticate electronic documents and detect changes after signing.

**Code Signing**

Software publishers sign applications and packages so operating systems and users can verify their origin and integrity.

**TLS Certificates**

Certificate Authorities digitally sign certificates used in TLS authentication.

**API Message Signing**

Applications can sign requests or messages to provide public-key-based authentication and integrity.

**Software Updates**

Update systems can verify signed release metadata and packages before installation.

**Financial Systems**

Digital signatures can protect transaction instructions and provide cryptographic evidence of authorization.

# 🗁 Code Signing

Code signing is the process of digitally signing software or executable artifacts.

It helps users and operating systems verify that software has not been modified since signing and that it is associated with a particular signing identity.

Typical workflow:

```mermaid
flowchart TD
    A["Build Software"] --> B["Prepare Release Artifact"]
    B --> C["Sign Artifact"]
    D["Protected Private Signing Key"] --> C
    C --> E["Publish Signed Software"]
    E --> F["User Downloads Software"]
    F --> G["Verify Signature and Trust"]
    G --> H{"Valid and Trusted?"}
    H -->|Yes| I["Continue Installation According to Policy"]
    H -->|No| J["Reject or Investigate"]
```

Protect code-signing private keys carefully.

Compromise of a signing key may allow an attacker to distribute malicious software that appears to have a trusted signature.

# 🗁 Digital Signature Limitations

Digital signatures are powerful but do not solve every security problem.

They do not automatically provide:

* Message confidentiality.
* Protection against replay attacks.
* Proof that a human personally approved an operation.
* Proof that the signing key was never compromised.
* Proof that signed software is harmless.
* Authorization to perform every requested action.

Applications may need additional controls such as encryption, timestamps, unique request identifiers, revocation mechanisms, secure key storage, and authorization policies.

# 🗁 Common Digital Signature Mistakes

| Mistake | Recommended Practice |
|---|---|
| Sharing private signing keys | Keep private keys secret and access-controlled |
| Treating a public key as automatically trusted | Authenticate public keys or validate certificates |
| Using outdated signature algorithms | Select modern, supported algorithms |
| Reusing ECDSA nonces | Use secure, library-managed nonce generation |
| Confusing signatures with encryption | Use the correct cryptographic operation |
| Accepting signatures without checking the message | Verify the exact intended message |
| Ignoring certificate validation | Validate trust chains and certificate usage |
| Exposing private keys in source code | Use secure key storage |
| Assuming a valid signature means software is safe | Apply independent security validation |
| Ignoring key compromise | Maintain revocation and rotation procedures |

# 🗁 Digital Signature Security Checklist

* [ ] Use a modern digital signature algorithm.
* [ ] Prefer Ed25519 or RSA-PSS where appropriate.
* [ ] Use maintained cryptographic libraries.
* [ ] Generate keys securely.
* [ ] Protect private signing keys.
* [ ] Use hardware-backed key storage when appropriate.
* [ ] Authenticate public keys before trusting them.
* [ ] Validate certificate chains and identities where certificates are used.
* [ ] Verify the exact message that was signed.
* [ ] Protect against replay attacks when signing requests or transactions.
* [ ] Maintain key rotation and revocation procedures.
* [ ] Keep signing keys separate from ordinary application secrets.
* [ ] Audit sensitive signing operations.

# 🗁 Final Recommendations

Digital signatures are essential for establishing cryptographic authenticity and integrity in modern software systems.

For application development:

1. Use Ed25519 or RSA-PSS for suitable new signature systems.
2. Use maintained cryptographic libraries.
3. Protect private signing keys with secure key-management systems.
4. Authenticate public keys through certificates or another trusted mechanism.
5. Verify signatures before trusting signed data.
6. Use timestamps and unique identifiers where replay protection is required.
7. Maintain key rotation and revocation procedures.
8. Never confuse digital signatures with encryption.

A digital signature establishes a verifiable relationship between a message, a signature, and a public key. Trust in the signer's identity depends on how that public key is authenticated.
