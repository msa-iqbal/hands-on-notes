# Password Hashing

Password hashing is a security technique used to protect stored user passwords by transforming them into one-way cryptographic representations called password hashes.

Applications should never store plaintext passwords. Instead, they store password hashes and verify submitted passwords using a dedicated password-hashing algorithm.

If an attacker obtains a password database, properly configured password hashing makes recovering the original passwords significantly more difficult.

Password hashing is different from ordinary data hashing because password-storage algorithms must deliberately resist brute-force and offline guessing attacks.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What password hashing is and why it is necessary.
* The difference between hashing and encryption.
* How password verification works.
* Why salts are necessary.
* What password-hashing algorithms are available.
* How work factors and memory costs affect security.
* What peppering means.
* How to migrate legacy password hashes.
* How to implement password hashing in Node.js.
* Common password-storage vulnerabilities and their prevention.

# 🗁 Understanding Password Hashing

### 🖆 What Is Password Hashing?

Password hashing transforms a password into a fixed-length or algorithm-defined output using a one-way password-hashing function.

For example:

```text
Password:
MySecurePassphrase

        |
        v

Password Hashing Algorithm

        |
        v

Stored Password Hash:
$argon2id$v=19$...
```

The application stores the resulting password verifier rather than the original password.

During login, the application applies the corresponding verification procedure to determine whether the submitted password matches the stored verifier.

### 🖆 Why Password Hashing Is Important

Password hashing helps protect users when credential databases are exposed.

Without password hashing, an attacker who obtains a database containing plaintext passwords immediately gains access to those credentials.

With a properly configured password-hashing algorithm:

* Original passwords are not directly stored.
* Each password can have a unique salt.
* Guessing becomes computationally expensive.
* Identical passwords do not produce identical stored hashes when independently salted.
* Attackers cannot efficiently use ordinary precomputed hash tables against properly salted records.

Password hashing does not make a compromised database harmless. Weak passwords can still be guessed offline, so algorithm selection and configuration matter.

### 🖆 Password Hashing Workflow

```mermaid id="y3k9sw"
flowchart TD
    A["User Creates Password"] --> B["Generate Unique Salt"]
    B --> C["Password Hashing Algorithm"]
    C --> D["Store Password Verifier"]
    D --> E["User Login"]
    E --> F["Retrieve Stored Verifier"]
    F --> G["Verify Submitted Password"]
    G --> H{"Password Matches?"}
    H -->|Yes| I["Authentication Successful"]
    H -->|No| J["Authentication Rejected"]
```

# 🗁 Hashing vs Encryption

### 🖆 Hashing

Hashing is a one-way transformation designed to produce a digest or verifier.

The original input is not intended to be recovered from the output.

Characteristics:

* One-way operation.
* No decryption key.
* Suitable for password verification.
* Output depends on the input and algorithm parameters.

Examples:

* SHA-256.
* SHA-512.
* Argon2id.
* bcrypt.
* scrypt.

SHA-256 and SHA-512 are general-purpose cryptographic hash functions, not recommended password-storage algorithms.

### 🖆 Encryption

Encryption transforms plaintext into ciphertext using a cryptographic key.

The original information can be recovered through decryption using the appropriate key.

Characteristics:

* Reversible with the correct key.
* Requires secure key management.
* Suitable for protecting data that must later be recovered.
* Can provide confidentiality.

Examples:

* AES-GCM.
* ChaCha20-Poly1305.

### 🖆 Comparison

| Feature | Hashing | Encryption |
|---|---|---|
| Direction | One-way | Reversible |
| Key required | Usually no | Yes |
| Original data recovery | Not intended | Possible with the key |
| Primary purpose | Integrity or verification | Confidentiality |
| Password storage | Appropriate with password-specific algorithms | Generally inappropriate |

### 🖆 Why Passwords Should Not Be Encrypted

If passwords are encrypted, the application must maintain a decryption key.

An attacker who obtains both the encrypted password database and its decryption key may recover the original passwords.

Password hashing avoids the need to recover passwords during authentication.

The application only needs to verify whether a submitted password matches the stored verifier.

# 🗁 Password Hashing Fundamentals

### 🖆 Password Hash

A password hash is the output of a password-hashing process.

It may contain:

* Algorithm identifier.
* Algorithm version.
* Work-factor parameters.
* Salt.
* Derived hash.

A stored password verifier often includes all the information required to verify the submitted password.

### 🖆 Salt

A salt is a unique, randomly generated value associated with a password hash.

Its purpose is to ensure that identical passwords produce different stored verifiers.

Example:

```text
User A:
Password = ExamplePassword
Salt     = random-value-A
Hash     = derived-hash-A

User B:
Password = ExamplePassword
Salt     = random-value-B
Hash     = derived-hash-B
```

Even though both users have the same password, their stored verifiers differ because their salts differ.

Important salt properties:

* Generate salts using a cryptographically secure random generator.
* Use a unique salt for each password.
* Store the salt with the password verifier.
* Do not treat the salt as a secret.
* Do not reuse one fixed salt for every account.

Modern password-hashing libraries usually generate and manage salts automatically.

### 🖆 Pepper

A pepper is an additional secret value used as part of a password-storage scheme.

Unlike a salt, a pepper is shared or managed separately from individual password records.

A pepper should be stored in a secure secret-management system rather than alongside the password database.

Benefits:

* Can add protection if the password database alone is exposed.
* Makes offline verification more difficult without the pepper.

Limitations:

* Requires secure key management.
* Rotation can be difficult.
* Losing the pepper may prevent verification of existing credentials.
* A compromised application environment may expose the pepper.

Peppering is an optional additional control, not a replacement for a strong password-hashing algorithm.

### 🖆 Work Factor

A work factor controls how computationally expensive password hashing is.

Higher costs make each password guess more expensive for attackers.

However, excessive costs can also create performance problems for legitimate authentication requests.

Work-factor tuning should consider:

* Server CPU capacity.
* Available memory.
* Expected authentication traffic.
* Concurrent login requests.
* Denial-of-service exposure.
* Current algorithm recommendations.

### 🖆 Memory Cost

Memory cost determines how much memory a password-hashing operation consumes.

Memory-hard algorithms make large-scale parallel password guessing more expensive by requiring substantial memory resources.

Argon2id and scrypt support memory-hard password hashing.

### 🖆 Stored Password Verifier

A stored password verifier commonly contains the algorithm configuration and the information required for verification.

Illustrative structure:

```text
$algorithm$version$parameters$salt$derived-hash
```

The exact format depends on the algorithm and library.

Applications should use established library formats instead of designing their own storage representation.

# 🗁 Password Hashing Algorithms

### 🖆 Argon2

Argon2 is a password-hashing algorithm designed to resist attacks using specialized hardware.

It was selected as the winner of the Password Hashing Competition.

Argon2 provides multiple variants:

* Argon2d.
* Argon2i.
* Argon2id.

Argon2id combines characteristics of Argon2i and Argon2d.

It is generally the preferred Argon2 variant for password storage.

Important configuration parameters include:

* Memory cost.
* Time cost.
* Parallelism.
* Salt length.
* Output length.

### 🖆 Argon2id

Argon2id is a memory-hard password-hashing algorithm suitable for general-purpose password storage.

Advantages:

* Memory-hard design.
* Configurable resource requirements.
* Resistance to several classes of specialized password-guessing attacks.
* Widely recommended for modern password storage.

Example configuration:

```javascript
{
  type: argon2id,
  memoryCost: 19456,
  timeCost: 2,
  parallelism: 1
}
```

These values are illustrative starting parameters based on commonly cited OWASP guidance, not universal production settings. Benchmark the actual deployment environment and follow current library and security guidance.

### 🖆 bcrypt

bcrypt is a widely deployed password-hashing algorithm based on the Blowfish cipher.

It uses a configurable cost factor.

Advantages:

* Mature ecosystem.
* Broad library support.
* Established security history.
* Built-in salt handling in common implementations.

Limitations:

* Traditional bcrypt implementations have a 72-byte password input limit.
* It is not memory-hard in the same way as Argon2id or scrypt.
* Cost settings must be tuned for the deployment environment.

When using bcrypt, understand the library's handling of passwords longer than its supported input limit. Never silently truncate passwords.

### 🖆 scrypt

scrypt is a memory-hard password-based key derivation function.

It was designed to make large-scale password guessing more expensive by requiring significant memory resources.

Configurable parameters include:

* CPU cost.
* Memory cost.
* Parallelization.
* Output length.

scrypt remains a suitable password-storage option when appropriately configured.

### 🖆 PBKDF2

PBKDF2 is a password-based key derivation function that applies repeated pseudorandom-function operations.

It supports configurable iteration counts.

Advantages:

* Broad library support.
* Well-established standards.
* Compatibility with many security environments.

Limitations:

* It is not memory-hard.
* Its security depends heavily on appropriate iteration settings.
* Modern alternatives may provide stronger resistance to specialized hardware attacks.

PBKDF2 can be appropriate where standards or platform compatibility require it.

### 🖆 Algorithm Comparison

| Algorithm | Memory-hard | Main configuration |
|---|---|---|
| Argon2id | Yes | Memory, time, parallelism |
| bcrypt | No | Cost factor |
| scrypt | Yes | CPU, memory, parallelism |
| PBKDF2 | No | Iteration count |

For new applications, Argon2id is generally a strong default when supported by the platform and operational environment.

Use alternatives when compatibility, regulatory requirements, or deployment constraints justify them.

# 🗁 Why Fast Hashes Are Not Suitable for Passwords

### 🖆 General-Purpose Hash Functions

Algorithms such as SHA-256 and SHA-512 are designed to calculate hashes efficiently.

That efficiency is useful for many cryptographic applications but undesirable for password storage.

An attacker who obtains a password database can test a large number of password guesses quickly.

### 🖆 Weak Password Storage Example

Do not store passwords like this:

```javascript
import { createHash } from "node:crypto";

const passwordHash = createHash("sha256")
  .update(password)
  .digest("hex");
```

Problems:

* Hash computation is extremely fast.
* No unique salt is generated.
* Identical passwords produce identical hashes.
* Large-scale offline guessing becomes easier.

### 🖆 Correct Approach

Use a dedicated password-hashing library such as Argon2id, bcrypt, or scrypt.

These algorithms are deliberately more expensive to compute than general-purpose hash functions.

# 🗁 Password Hashing in Node.js

### 🖆 Install Argon2

A commonly used Node.js package is `argon2`.

```bash
npm install argon2
```

The library provides password hashing and verification functions.

### 🖆 Hash a Password

```javascript
import argon2 from "argon2";

async function hashPassword(password) {
  return argon2.hash(password, {
    type: argon2.argon2id
  });
}

const passwordHash = await hashPassword(
  "a-long-unique-passphrase"
);

console.log(passwordHash);
```

The library generates a salt and includes the relevant parameters in its encoded output.

Do not manually generate a salt unless the library's API specifically requires it.

### 🖆 Verify a Password

```javascript
import argon2 from "argon2";

async function verifyPassword(password, passwordHash) {
  return argon2.verify(passwordHash, password);
}

const isValid = await verifyPassword(
  "a-long-unique-passphrase",
  passwordHash
);

console.log(isValid);
```

The verification function reads the algorithm parameters and salt from the stored verifier.

Do not implement password verification by comparing newly generated hash strings unless the algorithm and library explicitly support that workflow.

### 🖆 Create a Password Service

A reusable service can centralize password operations.

```javascript
import argon2 from "argon2";

export class PasswordService {
  static async hash(password) {
    return argon2.hash(password, {
      type: argon2.argon2id
    });
  }

  static async verify(password, passwordHash) {
    return argon2.verify(passwordHash, password);
  }

  static needsRehash(passwordHash) {
    return argon2.needsRehash(passwordHash, {
      type: argon2.argon2id
    });
  }
}
```

Example usage:

```javascript
const passwordHash = await PasswordService.hash(
  "a-long-unique-passphrase"
);

const valid = await PasswordService.verify(
  "a-long-unique-passphrase",
  passwordHash
);
```

The service should be configured according to measured production requirements.

### 🖆 Password Hashing During Registration

```javascript
import argon2 from "argon2";

async function registerUser(req, res) {
  const { email, password } = req.body;

  const passwordHash = await argon2.hash(password, {
    type: argon2.argon2id
  });

  const user = await User.create({
    email,
    passwordHash
  });

  return res.status(201).json({
    id: user.id,
    email: user.email
  });
}
```

This is an illustrative service-layer example. A production endpoint also needs request validation, duplicate-account handling, password policy enforcement, abuse controls, and appropriate database error handling.

### 🖆 Password Verification During Login

```javascript
import argon2 from "argon2";

async function authenticateUser(email, password) {
  const user = await User.findOne({
    where: { email }
  });

  if (!user) {
    return null;
  }

  const valid = await argon2.verify(
    user.passwordHash,
    password
  );

  if (!valid) {
    return null;
  }

  return user;
}
```

A production implementation should also:

* Return generic authentication errors.
* Apply rate limiting.
* Check account status.
* Consider a dummy verification operation for unknown accounts to reduce timing differences.
* Avoid logging credentials.
* Establish the session only after all required authentication checks succeed.

# 🗁 Password Hashing in Database Design

### 🖆 User Table

A simplified user table may contain:

| Column | Type | Purpose |
|---|---|---|
| id | UUID | User identifier |
| email | VARCHAR | Account identifier |
| password_hash | TEXT | Stored password verifier |
| created_at | TIMESTAMP | Account creation |
| updated_at | TIMESTAMP | Last account update |

Example PostgreSQL schema:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The `password_hash` column should be long enough to store the complete encoded password verifier, including algorithm parameters and salt.

### 🖆 Why Store the Complete Verifier?

A password verifier may contain:

* Algorithm name.
* Version.
* Salt.
* Work-factor parameters.
* Derived hash.

Storing the complete verifier simplifies verification and future upgrades.

It also avoids maintaining separate custom fields for algorithm-specific parameters.

### 🖆 Database Protection

Password hashing is only one layer of credential protection.

Also:

* Restrict database permissions.
* Encrypt database backups.
* Protect database credentials.
* Prevent unauthorized exports.
* Audit access to credential records.
* Avoid exposing password hashes through APIs.
* Remove password hashes from application logs.

# 🗁 Password Hash Upgrades

### 🖆 Why Hash Upgrades Are Necessary

Password-hashing parameters may become outdated as hardware improves and security recommendations change.

An application should support upgrading password verifiers over time.

For example:

```text
Existing User
     |
     v
Verify Legacy Password Hash
     |
     v
Authentication Successful
     |
     v
Check Current Hash Parameters
     |
     v
Rehash If Necessary
     |
     v
Update Stored Password Verifier
```

### 🖆 Rehash on Successful Login

A common migration strategy is to upgrade a password hash after successful authentication.

Example:

```javascript
import argon2 from "argon2";

async function verifyAndUpgrade(user, password) {
  const valid = await argon2.verify(
    user.passwordHash,
    password
  );

  if (!valid) {
    return false;
  }

  if (argon2.needsRehash(user.passwordHash, {
    type: argon2.argon2id
  })) {
    user.passwordHash = await argon2.hash(password, {
      type: argon2.argon2id
    });

    await user.save();
  }

  return true;
}
```

The application should ensure that concurrent password changes cannot be overwritten by an outdated authentication operation. Use appropriate database concurrency controls or conditional updates.

### 🖆 Legacy Algorithm Migration

Suppose an application historically used bcrypt but now prefers Argon2id.

A migration can follow this approach:

1. Read the existing algorithm identifier.
2. Verify the submitted password using the original algorithm.
3. If verification succeeds, hash the submitted password using Argon2id.
4. Replace the stored verifier safely.
5. Track remaining legacy accounts.
6. Retire the old verification path when migration is complete.

Never attempt to convert an old password hash directly into a new password hash without the original password. A password hash is not the original password.

# 🗁 Password Hashing Security Risks

### 🖆 Weak Hashing Algorithm

Using fast algorithms for password storage makes offline guessing easier.

Prevention:

* Use Argon2id where practical.
* Consider bcrypt, scrypt, or PBKDF2 where appropriate.
* Follow current security guidance.
* Review parameters periodically.

### 🖆 Missing Salt

A missing or reused salt allows identical passwords to produce identical hashes.

Prevention:

* Use a unique random salt for every password.
* Let established libraries manage salts.
* Avoid fixed global salts.

### 🖆 Weak Work Factor

An insufficient work factor makes password guessing less expensive.

Prevention:

* Benchmark configuration on production-like infrastructure.
* Follow current recommendations.
* Reevaluate parameters as hardware and workloads change.

### 🖆 Password Hash Exposure

Password hashes may be exposed through:

* API responses.
* Debug logs.
* Database exports.
* Application error messages.
* Misconfigured backups.
* Excessive database permissions.

Prevention:

* Exclude password hashes from API serializers.
* Restrict access to credential fields.
* Protect logs and backups.
* Audit sensitive database access.

### 🖆 Denial of Service Through Expensive Hashing

Password-hashing operations consume CPU and potentially significant memory.

Attackers may exploit publicly accessible login or registration endpoints to exhaust server resources.

Prevention:

* Apply rate limits.
* Restrict concurrent expensive operations.
* Set appropriate request limits.
* Monitor resource usage.
* Tune hashing parameters.
* Protect registration and password-reset endpoints.

Security configuration must balance resistance to offline guessing with availability under legitimate and malicious traffic.

# 🗁 Password Hashing Best Practices

### 🖆 Algorithm Selection

* Prefer Argon2id for new password-storage systems where supported.
* Use bcrypt, scrypt, or PBKDF2 when appropriate.
* Avoid MD5, SHA-1, and ordinary SHA-256 for password storage.
* Use maintained libraries.
* Follow current OWASP and NIST guidance.

### 🖆 Salt and Pepper Management

* Generate a unique random salt for every password.
* Use library-managed salts.
* Keep optional peppers outside the credential database.
* Protect pepper access using secret-management controls.
* Plan pepper rotation and recovery before deployment.

### 🖆 Password Verification

* Use the library's verification function.
* Never compare plaintext passwords from storage.
* Never expose password hashes through APIs.
* Handle malformed stored verifiers safely.
* Apply rate limiting before expensive verification operations.

### 🖆 Operational Security

* Benchmark hashing parameters.
* Monitor authentication resource consumption.
* Upgrade outdated password verifiers.
* Restrict database access.
* Protect credential backups.
* Review password-storage configuration periodically.

# 🗁 Practical Exercises

### 🖆 Exercise: Implement Argon2id

Create a Node.js password service that supports:

* Password hashing.
* Password verification.
* Salt generation through the library.
* Configurable work factors.
* Password-verifier validation.

### 🖆 Exercise: Integrate With PostgreSQL

Create a registration and login system using PostgreSQL.

Requirements:

* Store password verifiers in a `password_hash` column.
* Never store plaintext passwords.
* Exclude password hashes from API responses.
* Handle duplicate accounts.
* Verify credentials securely.

### 🖆 Exercise: Implement Hash Upgrades

Create a migration strategy for an application using an older password-hashing configuration.

Requirements:

* Identify the stored algorithm.
* Verify existing credentials.
* Detect outdated parameters.
* Rehash successful logins.
* Update records safely.
* Track migration progress.

### 🖆 Exercise: Benchmark Password Hashing

Measure the performance of Argon2id under different configurations.

Evaluate:

* Execution time.
* Memory consumption.
* Concurrent authentication requests.
* CPU utilization.
* Expected authentication throughput.

Select parameters that provide an appropriate balance between security and system availability.

# 🗁 Key Takeaways

* Password hashing protects stored credentials using one-way password-hashing algorithms.
* Passwords should never be stored in plaintext or protected using reversible encryption as a substitute for hashing.
* Salts ensure that independently stored identical passwords produce different verifiers.
* Peppers provide an optional additional secret layer.
* Argon2id is generally a strong default for modern password storage.
* bcrypt, scrypt, and PBKDF2 remain relevant alternatives in appropriate environments.
* Fast general-purpose hash functions such as SHA-256 are unsuitable for direct password storage.
* Password verification should use established library functions.
* Work factors and memory costs must be tuned for the deployment environment.
* Successful authentication can be used as an opportunity to upgrade outdated password verifiers.
* Credential databases, backups, logs, and APIs must all be protected against password-hash exposure.

**The central principle:** Store password verifiers, not passwords. Use a dedicated, properly configured password-hashing algorithm with unique salts, and continuously maintain the security of the entire credential-storage lifecycle.
