# Cryptography Best Practices

Cryptography is a fundamental component of application security. It protects sensitive information, verifies data integrity, authenticates communicating parties, and establishes secure communication channels.

However, cryptography is only effective when algorithms, protocols, keys, parameters, and implementations are selected and managed correctly.

A strong encryption algorithm cannot compensate for poor key management, insecure randomness, incorrect nonce handling, or weak authentication.

This document covers practical cryptographic security practices for modern software development.

# 🗁 Why Cryptographic Best Practices Matter

Poor cryptographic implementation can expose sensitive information even when an application uses recognized encryption algorithms.

Common problems include:

* Using outdated algorithms.
* Reusing encryption nonces.
* Storing encryption keys alongside encrypted data.
* Using predictable random values.
* Using fast hashes for password storage.
* Failing to authenticate encrypted data.
* Implementing cryptographic algorithms manually.
* Using insecure key exchange mechanisms.
* Failing to rotate compromised keys.
* Ignoring cryptographic library updates.

Cryptographic security requires a complete lifecycle approach.

# 🗁 Choose Modern Cryptographic Algorithms

Always use well-established, standardized cryptographic algorithms with appropriate security parameters.

Recommended choices depend on the cryptographic operation.

| Purpose | Recommended Algorithms |
|---|---|
| Symmetric authenticated encryption | AES-256-GCM, ChaCha20-Poly1305 |
| General cryptographic hashing | SHA-256, SHA-384, SHA-512, SHA-3 |
| Message authentication | HMAC-SHA-256 or stronger |
| Digital signatures | Ed25519, ECDSA, RSA-PSS |
| Key agreement | X25519, appropriate ECDHE groups |
| Key derivation | HKDF |
| Password hashing | Argon2id |
| Password-based key derivation | Argon2id, scrypt, or PBKDF2 where appropriate |

Algorithm selection should consider the threat model, platform support, interoperability, compliance requirements, and implementation maturity.

# 🗁 Avoid Deprecated Algorithms

Do not use cryptographic algorithms that are obsolete or have known serious weaknesses.

Examples include:

| Algorithm | Security Status |
|---|---|
| MD5 | Broken for collision resistance |
| SHA-1 | Broken for collision resistance |
| DES | Insecure due to its small key size |
| 3DES | Deprecated and unsuitable for new designs |
| RC4 | Insecure |
| RSA with small key sizes | Insecure |
| ECB mode | Generally unsuitable for data encryption |
| SSL 2.0 and SSL 3.0 | Obsolete |
| TLS 1.0 and TLS 1.1 | Deprecated |

Use modern protocol versions and secure algorithm configurations instead.

# 🗁 Prefer Authenticated Encryption

Encryption should protect confidentiality and provide integrity and authenticity.

Authenticated Encryption with Associated Data (AEAD) provides these properties together.

Recommended algorithms include:

* AES-GCM.
* ChaCha20-Poly1305.

AEAD protects encrypted plaintext and authenticates associated data.

Associated data is not encrypted, but modifications to it are detected during authentication.

```mermaid
flowchart TD
    A["Plaintext"] --> D["AEAD Encryption"]
    B["Encryption Key"] --> D
    C["Nonce"] --> D
    E["Associated Data"] --> D
    D --> F["Ciphertext and Authentication Tag"]
    F --> G["AEAD Decryption and Verification"]
    G --> H["Authenticated Plaintext"]
```

Avoid using unauthenticated encryption when an authenticated encryption alternative is available.

For example, AES-CBC does not provide authentication by itself. It requires a separate, correctly designed integrity mechanism.

# 🗁 Never Reuse Nonces Incorrectly

A nonce is a value used by certain cryptographic algorithms to ensure that encryption operations remain secure.

For AES-GCM and ChaCha20-Poly1305, nonce reuse with the same key can seriously compromise security.

Important practices:

* Follow the algorithm's nonce requirements.
* Ensure uniqueness under each encryption key.
* Use a reliable counter-based or otherwise collision-resistant strategy.
* Coordinate nonce allocation across distributed systems.
* Never reset a counter while continuing to use the same key.
* Rotate keys before usage limits are exceeded.
* Follow library-specific requirements.

For AES-GCM, a 96-bit nonce is the conventional recommended size.

Nonce uniqueness is more important than nonce secrecy.

# 🗁 Use Cryptographically Secure Randomness

Cryptographic keys, session identifiers, reset tokens, and other security-sensitive values must be generated using a Cryptographically Secure Pseudorandom Number Generator (CSPRNG).

Do not use ordinary application randomness for security-sensitive values.

In Node.js:

```javascript
import { randomBytes } from "node:crypto";

const encryptionKey = randomBytes(32);

const sessionToken = randomBytes(32).toString("hex");

const resetToken = randomBytes(32).toString("base64url");

console.log("Encryption key length:", encryptionKey.length);
```

Avoid:

```javascript
const token = Math.random().toString(36);
```

`Math.random()` is not designed for cryptographic security.

# 🗁 Use Strong Password Hashing

Passwords must not be stored as plaintext or protected using ordinary fast cryptographic hashes.

Use password-specific hashing algorithms designed to resist offline guessing attacks.

Recommended options include:

* Argon2id.
* scrypt.
* bcrypt for compatible existing systems.
* PBKDF2 where required by platform or compliance constraints.

Argon2id is a strong default for new password-storage implementations.

Example:

```javascript
import argon2 from "argon2";

const password = "example-password";

const passwordHash = await argon2.hash(password, {
  type: argon2.argon2id
});

const valid = await argon2.verify(
  passwordHash,
  password
);

console.log(valid);
```

Important practices:

* Use a unique random salt for every password.
* Select work factors based on deployment benchmarking.
* Store algorithm parameters with the resulting hash.
* Upgrade outdated parameters over time.
* Use maintained password-hashing libraries.
* Protect password verification endpoints against abuse.

A password hash is not encryption. It is designed for one-way verification.

# 🗁 Protect Cryptographic Keys

Encryption keys and private keys are highly sensitive assets.

An attacker who obtains an encryption key may be able to decrypt protected information.

An attacker who obtains a signing private key may be able to impersonate the signer.

Key protection should include:

* Secure key generation.
* Restricted access.
* Encrypted storage where appropriate.
* Key separation.
* Rotation.
* Backup and recovery.
* Revocation and retirement.
* Access auditing.

Never commit production cryptographic keys to source control.

# 🗁 Separate Keys by Purpose

Avoid using one cryptographic key for unrelated operations.

For example, an application should not reuse the same key for:

* Data encryption.
* Message authentication.
* Digital signatures.
* Session token signing.
* Password-reset token generation.

Use independent keys or derive purpose-specific keys through a secure KDF.

```mermaid
flowchart TD
    A["Key Derivation Material"] --> B["HKDF"]
    B --> C["Encryption Key"]
    B --> D["Authentication Key"]
    B --> E["Session-Specific Key"]
    B --> F["Other Purpose-Specific Keys"]
```

Use distinct derivation context labels so that keys intended for different purposes cannot accidentally overlap.

# 🗁 Use Secure Key Exchange

Never transmit secret encryption keys directly over an untrusted network.

Use established authenticated key-establishment protocols.

Recommended practices include:

* Use TLS for network communication.
* Prefer modern ephemeral key agreement.
* Authenticate communicating parties.
* Use secure key derivation.
* Protect private key material.
* Validate peer identity.
* Avoid custom key-exchange protocols.

X25519 and suitable ECDHE groups are common modern key-agreement choices.

# 🗁 Use Digital Signatures Correctly

Digital signatures provide authenticity and integrity when verification keys are trusted.

Use digital signatures when a recipient must verify that data was signed by the holder of a particular private key.

Recommended algorithms include:

* Ed25519.
* ECDSA with appropriate curves and secure nonce handling.
* RSA-PSS with suitable key sizes and parameters.

Important practices:

* Protect private signing keys.
* Validate signatures before trusting signed data.
* Use secure key distribution.
* Bind signatures to the intended protocol and context.
* Include version and algorithm information where appropriate.
* Define key rotation and revocation procedures.

Do not confuse encryption with digital signing.

A signature is not created by encrypting data with a private key.

# 🗁 Use Secure Hashing Practices

Use cryptographic hash functions for appropriate integrity and fingerprinting operations.

Recommended algorithms include:

* SHA-256.
* SHA-384.
* SHA-512.
* SHA-3.

Avoid MD5 and SHA-1 for security-sensitive collision-resistance requirements.

Remember:

* A hash does not provide confidentiality.
* An ordinary hash does not authenticate its sender.
* HMAC provides message authentication using a shared secret.
* Digital signatures provide public-key verifiable authenticity.
* Passwords require password-specific hashing algorithms.

For sensitive MAC verification, use constant-time comparison functions where supported.

# 🗁 Avoid Implementing Cryptography Manually

Cryptographic algorithms are difficult to implement correctly.

Small mistakes can introduce serious vulnerabilities.

Examples include:

* Incorrect padding validation.
* Weak random number generation.
* Nonce reuse.
* Timing side channels.
* Incorrect signature verification.
* Improper key derivation.
* Insecure memory handling.

Use maintained cryptographic libraries and standardized protocols.

Examples:

| Platform | Cryptographic Library |
|---|---|
| Node.js | `node:crypto` |
| Browser | Web Crypto API |
| Python | `cryptography` |
| Java | Java Cryptography Architecture |
| .NET | `System.Security.Cryptography` |
| Go | Standard `crypto` packages |
| PHP | OpenSSL and Sodium extensions |

Prefer high-level APIs that enforce safe defaults.

# 🗁 Use TLS for Network Communication

All sensitive network communication should use properly configured TLS.

TLS protects communication against eavesdropping and tampering when certificate validation and protocol configuration are correct.

Recommended practices:

* Prefer TLS 1.3.
* Support TLS 1.2 where compatibility requires it.
* Disable obsolete SSL and TLS versions.
* Validate server certificates.
* Use trusted certificate authorities.
* Protect private keys.
* Enable secure cipher-suite configurations.
* Monitor certificate expiration.
* Avoid disabling certificate verification.

For example, never use certificate-verification bypasses in production HTTP clients.

# 🗁 Manage Cryptographic Key Lifecycles

Cryptographic keys require lifecycle management.

A key should not remain active indefinitely without an established security policy.

A typical lifecycle includes:

```mermaid
flowchart TD
    A["Key Generation"] --> B["Key Registration"]
    B --> C["Secure Storage"]
    C --> D["Key Distribution or Provisioning"]
    D --> E["Active Usage"]
    E --> F["Rotation"]
    F --> E
    E --> G["Revocation or Retirement"]
    G --> H["Secure Destruction"]
```

Key lifecycle management should define:

* Key ownership.
* Allowed cryptographic operations.
* Access permissions.
* Expiration policies.
* Rotation requirements.
* Backup and recovery.
* Compromise response.
* Revocation procedures.
* Secure destruction.

# 🗁 Use Key Management Services

Production systems should avoid distributing sensitive cryptographic keys across application code and configuration files.

Consider dedicated key-management services.

Examples include:

* AWS Key Management Service.
* Azure Key Vault.
* Google Cloud Key Management Service.
* HashiCorp Vault.
* Hardware Security Modules (HSMs).

These systems can provide centralized key protection, access control, audit logging, rotation workflows, and cryptographic operations.

Select a solution based on security requirements and operational constraints.

# 🗁 Protect Secrets and Configuration

Never hardcode production secrets into application source code.

Avoid placing sensitive values in:

* Git repositories.
* Public configuration files.
* Container images.
* Build artifacts.
* Application logs.
* Error messages.
* Client-side JavaScript.
* Public environment configuration.

Use appropriate secret-management mechanisms and restrict access through least-privilege permissions.

# 🗁 Prevent Timing and Side-Channel Attacks

Some cryptographic implementations may expose information through execution time, memory access patterns, or other observable behavior.

Examples include:

* Timing attacks.
* Cache side-channel attacks.
* Power-analysis attacks.
* Electromagnetic leakage.
* Fault-injection attacks.

Recommended practices:

* Use maintained cryptographic libraries.
* Use constant-time cryptographic operations where required.
* Avoid manual secret-dependent comparisons.
* Restrict access to sensitive cryptographic operations.
* Use hardened hardware where threat models require it.
* Avoid exposing detailed cryptographic failure information.

Constant-time behavior is particularly important for operations involving secret-dependent comparisons and cryptographic primitives.

# 🗁 Validate Certificates and Public Keys

Certificate and public-key validation are essential for authenticated communication.

Applications should verify:

* Certificate chain validity.
* Certificate expiration.
* Intended hostname or service identity.
* Certificate usage constraints.
* Trust anchor validity.
* Signature algorithms.
* Public-key parameters.
* Revocation status where required by the system's policy and environment.

Do not trust a certificate merely because it is syntactically valid.

# 🗁 Avoid Weak Cryptographic Configuration

Even secure algorithms can become unsafe when configured incorrectly.

Examples include:

* Inadequate key sizes.
* Weak cipher suites.
* Incorrect padding.
* Unauthenticated encryption.
* Reused nonces.
* Weak key derivation parameters.
* Disabled certificate verification.
* Incorrect protocol negotiation.

Use secure defaults and regularly review cryptographic configuration.

# 🗁 Secure Cryptographic Error Handling

Cryptographic errors should be handled without exposing sensitive implementation details.

Avoid revealing:

* Private key material.
* Passwords.
* Decrypted plaintext.
* Authentication secrets.
* Internal cryptographic state.
* Sensitive certificate-validation details to unauthorized users.

Log useful operational information while protecting secrets.

For example:

```javascript
try {
  // Perform a cryptographic operation.
} catch (error) {
  logger.error("Cryptographic operation failed", {
    operation: "data-decryption"
  });

  throw new Error("Unable to process encrypted data");
}
```

Detailed diagnostic information should be available only through appropriately protected operational channels.

# 🗁 Cryptographic Testing and Auditing

Cryptographic implementations should be tested and reviewed regularly.

Useful testing activities include:

* Known-answer tests.
* Test vectors.
* Negative test cases.
* Invalid ciphertext handling.
* Signature-verification tests.
* Key rotation tests.
* Certificate-validation tests.
* Nonce uniqueness testing.
* Dependency vulnerability scanning.
* Configuration auditing.

Use standards-based test vectors and validated libraries rather than relying only on custom unit tests.

For higher-assurance systems, consider independent cryptographic implementation reviews and applicable formal validation requirements.

# 🗁 Practical Cryptographic Checklist

**Algorithm Selection**

* [ ] Use modern standardized algorithms.
* [ ] Avoid deprecated cryptographic algorithms.
* [ ] Prefer authenticated encryption.
* [ ] Use appropriate key sizes and parameters.
* [ ] Review protocol compatibility.

**Key Management**

* [ ] Generate keys using secure randomness.
* [ ] Store keys securely.
* [ ] Restrict key access.
* [ ] Separate keys by purpose.
* [ ] Establish key rotation policies.
* [ ] Define revocation and destruction procedures.

**Application Development**

* [ ] Use maintained cryptographic libraries.
* [ ] Avoid custom cryptographic implementations.
* [ ] Use secure password hashing.
* [ ] Prevent nonce reuse.
* [ ] Authenticate network communication.
* [ ] Validate certificates and signatures.
* [ ] Avoid exposing secrets in logs.

**Operations**

* [ ] Monitor cryptographic dependencies.
* [ ] Audit key access.
* [ ] Test key rotation.
* [ ] Maintain secure backups.
* [ ] Prepare key-compromise response procedures.
* [ ] Review cryptographic configurations periodically.

# 🗁 Final Recommendations

Cryptographic security is not achieved simply by selecting a strong encryption algorithm.

It requires correct implementation, secure configuration, appropriate key management, authenticated communication, and continuous maintenance.

For modern application development:

1. Use AES-GCM or ChaCha20-Poly1305 for authenticated encryption.
2. Use Argon2id for password storage.
3. Use SHA-256 or stronger for general cryptographic hashing.
4. Use HMAC for shared-secret message authentication.
5. Use Ed25519 or other suitable modern digital-signature algorithms.
6. Use X25519 or appropriate ECDHE groups for key agreement.
7. Use HKDF for deriving application-specific keys from suitable input keying material.
8. Use CSPRNGs for all security-sensitive random values.
9. Use TLS for secure network communication.
10. Store and manage cryptographic keys through secure key-management systems.
11. Keep cryptographic libraries and protocol configurations updated.
12. Follow established standards rather than designing custom cryptographic systems.
