# Password Hashing

Password hashing is the process of transforming a plaintext password into a fixed-format cryptographic representation called a password hash.

Backend applications use password hashing to store passwords securely without keeping their original values.

When a user registers, the application hashes the password and stores the resulting hash. During login, the application verifies the submitted password against the stored hash.

If an attacker obtains the password database, properly implemented password hashing makes recovering the original passwords significantly more difficult.

# 🗁 What Is Password Hashing?

Password hashing converts a password into a derived value using a password-hashing algorithm.

Example:

```text
Original Password:
mySecurePassword123

        |
        v

Password Hashing Algorithm

        |
        v

Stored Password Hash:
$argon2id$v=19$m=65536,t=3,p=4$...
```

The stored hash is not the original password.

A properly designed password-hashing algorithm makes it computationally expensive to guess the password from its hash.

Password hashing is a one-way operation. Unlike encryption, it is not designed to be reversed using a decryption key.

# 🗁 Why Password Hashing Is Important

Storing plaintext passwords creates a serious security risk.

Consider a database containing:

| User | Email | Password |
| --- | --- | --- |
| User A | <user-a@example.com> | password123 |
| User B | <user-b@example.com> | mypassword |
| User C | <user-c@example.com> | admin123 |

If an attacker compromises this database, every password is immediately exposed.

Password hashing prevents the database from directly revealing the original passwords.

Important benefits include:

* Protecting passwords if the database is compromised.
* Reducing the impact of credential database leaks.
* Making offline password guessing more expensive.
* Preventing direct exposure of stored plaintext credentials.
* Supporting secure password verification without storing original passwords.

Password hashing does not guarantee that passwords can never be recovered. Weak passwords can still be discovered through guessing and dictionary attacks.

# 🗁 Hashing vs Encryption

Hashing and encryption are different cryptographic operations.

| Feature | Hashing | Encryption |
| --- | --- | --- |
| Purpose | Produce a one-way digest or derived value | Protect data while preserving recoverability |
| Reversible | Not designed to be reversed | Yes, with the appropriate key |
| Key required | Usually not for ordinary hashing; password KDFs may use an optional pepper | Requires cryptographic key material |
| Original data recovery | Not supported | Supported |
| Password storage | Appropriate with a password-hashing algorithm | Generally inappropriate for password storage |
| Common algorithms | Argon2id, bcrypt, scrypt | AES-GCM, ChaCha20-Poly1305 |

Example encryption:

```text
Plaintext
    |
    v
Encryption + Key
    |
    v
Ciphertext
    |
    v
Decryption + Key
    |
    v
Original Plaintext
```

Example password hashing:

```text
Password
    |
    v
Password Hashing Algorithm
    |
    v
Stored Password Hash
```

During authentication, the application verifies a candidate password against the stored hash rather than decrypting the stored value.

# 🗁 General Hashing vs Password Hashing

Not all hashing algorithms are appropriate for password storage.

General-purpose hash functions are designed to process data quickly.

Examples:

* SHA-256.
* SHA-512.
* SHA-3.

These algorithms are useful for tasks such as:

* Data integrity verification.
* Digital signature workflows.
* File fingerprinting.
* Cryptographic protocols.

However, their speed makes them unsuitable for directly storing passwords.

An attacker with a stolen database can test enormous numbers of password guesses using fast hashing algorithms.

Password-hashing algorithms are deliberately designed to make each password guess more expensive.

Recommended password-hashing algorithms include:

* Argon2id.
* bcrypt.
* scrypt.

PBKDF2 is another established password-based key derivation function and may be appropriate in environments where it is required or supported by relevant standards.

# 🗁 Password Hashing Algorithms

Password-hashing algorithms use computational work factors to make password guessing more expensive.

The most important options are Argon2id, bcrypt, and scrypt.

**Argon2id**

Argon2id is a password-hashing algorithm that combines data-independent and data-dependent memory access.

It provides strong resistance against attacks using specialized hardware.

Important parameters:

* Memory cost.
* Time cost.
* Parallelism.

Argon2id is generally a strong default choice for new password-storage implementations.

**bcrypt**

bcrypt is a widely used password-hashing algorithm based on the Blowfish cipher.

It uses a configurable cost factor that controls computational effort.

bcrypt remains useful because of its broad ecosystem support, but it has a relatively small input-length limit. Applications should understand the library's handling of passwords longer than 72 bytes.

**scrypt**

scrypt is a password-based key derivation function designed to require substantial memory resources.

Important parameters:

* CPU cost.
* Memory cost.
* Parallelization.

It is useful when memory-hard password derivation is required.

# 🗁 Argon2id

Argon2 is a password-hashing algorithm standardized by RFC 9106.

Its variants include:

| Variant | Characteristics |
| --- | --- |
| Argon2d | Uses data-dependent memory access |
| Argon2i | Uses data-independent memory access |
| Argon2id | Combines both approaches |

Argon2id is generally recommended for password storage.

It is memory-hard, meaning it requires a configurable amount of memory during computation.

This makes large-scale password guessing more expensive, especially for attackers using specialized hardware.

Example hash structure:

```text
$argon2id$v=19$m=65536,t=3,p=4$salt$hash
```

Components:

| Component | Meaning |
| --- | --- |
| argon2id | Algorithm variant |
| v=19 | Algorithm version |
| m=65536 | Memory cost in KiB |
| t=3 | Time cost |
| p=4 | Parallelism |
| salt | Unique random salt |
| hash | Derived password hash |

The exact parameters should be benchmarked on production-equivalent hardware.

# 🗁 Installing Argon2 in Node.js

Install the Argon2 package:

```bash
npm install argon2
```

Import it using ECMAScript modules:

```javascript
import argon2 from "argon2";
```

The library provides functions for generating password hashes and verifying submitted passwords.

# 🗁 Hashing a Password with Argon2id

Example:

```javascript
import argon2 from "argon2";

async function hashPassword(password) {
  const hash = await argon2.hash(password, {
    type: argon2.argon2id,
    memoryCost: 65536,
    timeCost: 3,
    parallelism: 4
  });

  return hash;
}

const password = "mySecurePassword123";

const passwordHash = await hashPassword(password);

console.log(passwordHash);
```

The generated hash contains the algorithm configuration and salt information required for verification.

Important points:

* Do not store the original password.
* Do not generate a fixed salt manually.
* Let the password-hashing library generate a unique salt.
* Benchmark the parameters before production deployment.
* Keep hashing parameters configurable so they can be updated.

The example parameters are illustrative starting values, not universal production settings.

# 🗁 Verifying a Password with Argon2id

During login, the application retrieves the stored password hash and verifies the submitted password.

Example:

```javascript
import argon2 from "argon2";

async function verifyPassword(password, storedHash) {
  return argon2.verify(storedHash, password);
}

const password = "mySecurePassword123";

const isValid = await verifyPassword(
  password,
  passwordHash
);

console.log(isValid);
```

The result is:

```text
true
```

If the submitted password does not match the stored hash:

```text
false
```

The application should never compare a plaintext password directly with the stored hash.

# 🗁 Salt in Password Hashing

A salt is a unique random value generated for each password before hashing.

Its purpose is to ensure that identical passwords produce different stored hashes.

Consider two users with the same password:

```text
User A Password: password123
User B Password: password123
```

Without unique salts, a deterministic password-hashing process would produce the same hash for both users.

With unique salts:

```text
User A:
Password + Salt A
       |
       v
     Hash A

User B:
Password + Salt B
       |
       v
     Hash B
```

Even though both users have identical passwords, their stored hashes differ.

Important salt properties:

* Generated using a cryptographically secure random generator.
* Unique for each password hash.
* Stored alongside the resulting hash.
* Not required to be secret.
* Never reused intentionally across password records.

Modern password-hashing libraries generate and manage salts automatically.

# 🗁 Why Salt Is Important

Salts protect against several password-cracking techniques.

**Identical hash detection**

Without salts, identical passwords produce identical hashes when the same deterministic algorithm and parameters are used.

Unique salts prevent attackers from easily identifying users with identical passwords by comparing stored hash values.

**Rainbow table attacks**

Rainbow tables are precomputed collections of password-hash relationships.

Unique salts make precomputed tables ineffective for directly matching many password records because each record requires a different salt-specific computation.

**Large-scale password cracking**

Salts prevent an attacker from efficiently reusing a single password-hash computation across every account.

However, salts do not make weak passwords strong. Attackers can still guess passwords individually.

# 🗁 Pepper in Password Hashing

A pepper is an additional secret value used alongside password hashing.

Unlike a salt, a pepper is shared across multiple password records or a defined group of records and must be stored separately from the password database.

Conceptually:

```text
Password + Salt + Pepper
          |
          v
Password Hashing Process
          |
          v
Stored Password Hash
```

The pepper can provide additional protection if an attacker obtains only the password database.

Important pepper properties:

* Must be generated securely.
* Must remain secret.
* Must be stored outside the password database.
* Should be protected through a secrets manager or dedicated key-management system.
* Requires a migration and rotation strategy.

A pepper is optional and adds operational complexity.

Password-hashing libraries do not all implement pepper handling in the same way. If using a pepper, follow the selected library's recommended integration pattern.

# 🗁 Salt vs Pepper

| Feature | Salt | Pepper |
| --- | --- | --- |
| Purpose | Ensure unique password hashes | Add an additional secret |
| Unique per password | Yes | Usually shared |
| Secret | No | Yes |
| Storage | Usually stored with the hash | Stored separately |
| Automatically generated | Commonly by the hashing library | Usually managed by the application |
| Database compromise protection | Prevents efficient precomputation and hash comparison | Can provide additional protection if kept separate |

Salt is a standard part of secure password hashing.

Pepper is an optional additional defense.

# 🗁 Work Factor

A work factor controls how expensive password hashing is.

Higher computational cost makes password guessing more expensive for attackers.

The available parameters depend on the algorithm.

| Algorithm | Important Parameters |
| --- | --- |
| Argon2id | Memory, time, parallelism |
| bcrypt | Cost factor |
| scrypt | CPU cost, memory cost, parallelization |
| PBKDF2 | Iteration count |

The goal is to choose parameters that provide meaningful resistance to password guessing without making normal authentication unacceptably slow.

Example:

```javascript
const options = {
  type: argon2.argon2id,
  memoryCost: 65536,
  timeCost: 3,
  parallelism: 4
};
```

Increasing memory and time costs increases the resources required for each password verification.

# 🗁 Choosing Password Hashing Parameters

There is no single parameter configuration that is optimal for every application.

Consider:

* Production server CPU capacity.
* Available memory.
* Expected concurrent login requests.
* Authentication traffic.
* Security requirements.
* Infrastructure cost.
* Denial-of-service exposure.

A practical approach:

* Start with current recommendations for the selected algorithm.
* Benchmark hashing and verification on production-equivalent hardware.
* Measure latency under expected concurrent authentication traffic.
* Monitor memory and CPU consumption.
* Adjust parameters according to the application's risk and performance requirements.
* Reevaluate parameters periodically.

Password hashing should be expensive enough to discourage offline guessing but controlled enough to avoid exhausting application resources during legitimate or malicious login traffic.

# 🗁 bcrypt Password Hashing

bcrypt is another widely supported password-hashing algorithm.

Install the package:

```bash
npm install bcrypt
```

Hash a password:

```javascript
import bcrypt from "bcrypt";

const saltRounds = 12;

async function hashPassword(password) {
  return bcrypt.hash(password, saltRounds);
}

const hash = await hashPassword("mySecurePassword123");

console.log(hash);
```

Verify a password:

```javascript
import bcrypt from "bcrypt";

async function verifyPassword(password, storedHash) {
  return bcrypt.compare(password, storedHash);
}

const isValid = await verifyPassword(
  "mySecurePassword123",
  hash
);

console.log(isValid);
```

bcrypt generates and incorporates a salt into its stored hash format.

The cost factor controls the computational effort.

The example cost factor is illustrative. Benchmark an appropriate value for the deployment environment.

Also account for bcrypt's 72-byte input limit. Do not silently truncate passwords or introduce inconsistent preprocessing. If the application needs longer password support, select a suitable implementation and migration strategy.

# 🗁 scrypt Password Hashing

Node.js provides `scrypt` through the built-in `node:crypto` module.

Example:

```javascript
import {
  randomBytes,
  scrypt as scryptCallback
} from "node:crypto";

import { promisify } from "node:util";

const scrypt = promisify(scryptCallback);

async function hashPassword(password) {
  const salt = randomBytes(16);

  const derivedKey = await scrypt(
    password,
    salt,
    64,
    {
      N: 32768,
      r: 8,
      p: 1,
      maxmem: 64 * 1024 * 1024
    }
  );

  return [
    "scrypt",
    "32768",
    "8",
    "1",
    salt.toString("base64"),
    derivedKey.toString("base64")
  ].join("$");
}
```

The stored value must also preserve the parameters and salt needed for verification.

Verification example:

```javascript
import {
  scrypt as scryptCallback,
  timingSafeEqual
} from "node:crypto";

import { promisify } from "node:util";

const scrypt = promisify(scryptCallback);

async function verifyPassword(password, storedValue) {
  const [
    algorithm,
    n,
    r,
    p,
    saltValue,
    hashValue
  ] = storedValue.split("$");

  if (algorithm !== "scrypt") {
    throw new Error("Unsupported password hash");
  }

  const salt = Buffer.from(saltValue, "base64");
  const expectedHash = Buffer.from(hashValue, "base64");

  const actualHash = await scrypt(
    password,
    salt,
    expectedHash.length,
    {
      N: Number(n),
      r: Number(r),
      p: Number(p),
      maxmem: 64 * 1024 * 1024
    }
  );

  return (
    actualHash.length === expectedHash.length &&
    timingSafeEqual(actualHash, expectedHash)
  );
}
```

This example demonstrates the mechanics of storing and verifying scrypt parameters.

For production systems, validate stored parameters against an approved configuration before executing expensive operations. Never allow untrusted database values to request arbitrary memory or CPU consumption.

Prefer a maintained password-hashing library when it provides a better-tested implementation and simpler configuration management.

# 🗁 Why SHA-256 Is Not Suitable for Password Storage

SHA-256 is a cryptographic hash function designed to be fast.

Example:

```javascript
import { createHash } from "node:crypto";

const hash = createHash("sha256")
  .update("password123")
  .digest("hex");
```

This is useful for certain integrity and cryptographic operations, but it is not suitable for directly storing passwords.

Why?

* It is extremely fast.
* Attackers can test many guesses per second.
* It does not automatically provide a unique salt.
* It does not provide configurable memory-hard password hashing.

A better choice:

```javascript
import argon2 from "argon2";

const hash = await argon2.hash("password123", {
  type: argon2.argon2id
});
```

Use SHA-256 for appropriate general-purpose cryptographic tasks, not as a standalone password-storage mechanism.

# 🗁 Timing-Safe Password Verification

Comparing secret values should avoid leaking useful information through timing differences.

When implementing a custom verification mechanism, use appropriate constant-time comparison functions for fixed-length cryptographic values.

Node.js provides:

```javascript
import { timingSafeEqual } from "node:crypto";
```

Example:

```javascript
const valid = timingSafeEqual(
  Buffer.from(expectedValue),
  Buffer.from(actualValue)
);
```

The buffers must have equal lengths before calling `timingSafeEqual()`.

Password-hashing libraries such as Argon2 and bcrypt provide their own verification functions. Prefer those functions rather than implementing password comparison manually.

# 🗁 Password Hash Upgrades

Password-hashing algorithms and their recommended parameters can change over time.

An application should be able to upgrade old password hashes when users successfully authenticate.

Example:

```javascript
import argon2 from "argon2";

async function authenticateUser(password, storedHash) {
  const valid = await argon2.verify(
    storedHash,
    password
  );

  if (!valid) {
    return false;
  }

  if (argon2.needsRehash(storedHash, {
    type: argon2.argon2id,
    memoryCost: 65536,
    timeCost: 3,
    parallelism: 4
  })) {
    return {
      authenticated: true,
      upgradedHash: await argon2.hash(password, {
        type: argon2.argon2id,
        memoryCost: 65536,
        timeCost: 3,
        parallelism: 4
      })
    };
  }

  return {
    authenticated: true,
    upgradedHash: null
  };
}
```

If a password is successfully verified using an older configuration, the application can generate a new hash using current parameters and update the database.

This avoids forcing every user to reset their password whenever hashing parameters are improved.

# 🗁 Password Hashing in User Registration

A registration workflow should hash the password before storing the user record.

Example:

```javascript
import argon2 from "argon2";

async function registerUser(email, password) {
  const existingUser = await userRepository.findByEmail(
    email
  );

  if (existingUser) {
    throw new Error("Unable to create account");
  }

  const passwordHash = await argon2.hash(password, {
    type: argon2.argon2id,
    memoryCost: 65536,
    timeCost: 3,
    parallelism: 4
  });

  return userRepository.create({
    email,
    passwordHash
  });
}
```

A production registration flow should also validate password policy, handle database uniqueness constraints, and protect against account enumeration where relevant.

Never store the original password in the database, application logs, analytics, or error reports.

# 🗁 Password Verification in Login

A login workflow retrieves the stored hash and verifies the supplied password.

Example:

```javascript
import argon2 from "argon2";

async function loginUser(email, password) {
  const user = await userRepository.findByEmail(email);

  if (!user) {
    throw new Error("Invalid email or password");
  }

  const passwordMatches = await argon2.verify(
    user.passwordHash,
    password
  );

  if (!passwordMatches) {
    throw new Error("Invalid email or password");
  }

  return {
    id: user.id,
    email: user.email
  };
}
```

This example focuses on password verification.

A complete login implementation should also handle:

* Rate limiting.
* Account status.
* MFA.
* Generic error responses.
* Session or token issuance.
* Security event logging.
* Password-hash upgrades when necessary.

# 🗁 Password Hash Storage

A database should store the complete encoded password hash.

Example:

```json
{
  "id": "user-123",
  "email": "user@example.com",
  "passwordHash": "$argon2id$v=19$m=65536,t=3,p=4$..."
}
```

The encoded hash should contain enough information for the password-hashing library to verify the password later.

Avoid storing separate plaintext copies of passwords, unnecessary password-derived secrets, or manually managed salts when the library already handles them.

Restrict database access so that only authorized application components can read password hashes.

# 🗁 Password Hashing Performance

Password hashing deliberately consumes computational resources.

This creates a trade-off between password security and authentication performance.

Consider:

* Hash generation latency.
* Verification latency.
* Memory consumption.
* Concurrent login requests.
* Server CPU usage.
* Authentication request volume.

For example, if each Argon2id operation consumes 64 MiB of memory, many simultaneous operations can create substantial memory pressure.

Authentication endpoints should use rate limiting and appropriate concurrency controls.

Do not reduce password-hashing parameters simply to make unrestricted login traffic cheaper.

# 🗁 Common Password Hashing Attacks

**Brute-Force Attack**

An attacker systematically tries many possible passwords.

Protection:

* Use memory-hard password hashing.
* Use strong password policies.
* Apply rate limiting.
* Support MFA.

**Dictionary Attack**

An attacker tests passwords from common-password lists and leaked credential collections.

Protection:

* Use password blocklists.
* Use Argon2id or another appropriate password-hashing algorithm.
* Encourage unique passwords.
* Support MFA.

**Rainbow Table Attack**

An attacker uses precomputed hash tables to identify password values.

Protection:

* Use unique salts.
* Use a dedicated password-hashing algorithm.

**Credential Database Theft**

An attacker obtains stored password hashes.

Protection:

* Use strong password-hashing parameters.
* Protect database access.
* Keep optional peppers separate.
* Monitor database access.
* Support password resets and incident response.

**Offline Password Cracking**

An attacker attempts password guesses directly against stolen hashes without interacting with the application.

Protection:

* Use Argon2id with appropriate memory and time costs.
* Encourage strong, unique passwords.
* Block commonly compromised passwords.
* Use MFA.

# 🗁 Password Hashing Security Best Practices

* Prefer Argon2id for new password-storage systems.
* Use bcrypt or scrypt when appropriate for the application's environment.
* Generate a unique salt for every password hash.
* Use the password-hashing library's built-in salt management.
* Never store plaintext passwords.
* Never use SHA-256 or MD5 directly for password storage.
* Benchmark work factors on production-equivalent hardware.
* Consider a separately stored pepper when operationally appropriate.
* Protect password hashes and secrets from unauthorized access.
* Upgrade outdated password hashes after successful authentication.
* Apply rate limiting to login and password-reset endpoints.
* Avoid exposing passwords through logs, traces, analytics, or error messages.
* Validate stored hashing parameters before executing expensive verification.
* Monitor authentication performance and unusual activity.

# 🗁 Common Password Hashing Mistakes

| Mistake | Better Approach |
| --- | --- |
| Storing plaintext passwords | Store password hashes |
| Using MD5 or SHA-256 directly | Use Argon2id, bcrypt, or scrypt |
| Reusing one salt for every user | Generate unique salts |
| Using predictable salts | Use cryptographically secure randomness |
| Treating salt as a secret | Store salt with the password hash |
| Storing pepper in the password database | Store pepper separately |
| Using extremely low work factors | Benchmark appropriate parameters |
| Setting work factors too high without testing | Measure latency and resource consumption |
| Implementing custom password hashing | Use established libraries |
| Comparing plaintext passwords with hashes | Use library verification functions |
| Ignoring outdated password hashes | Upgrade hashes after successful login |

# 🗁 Password Hashing Testing

Password hashing should be tested independently and through authentication integration tests.

**Hash generation**

* A valid password produces a hash.
* The generated hash is not equal to the plaintext password.
* Identical passwords produce different hashes because of unique salts.
* Hash generation uses the expected algorithm and configuration.

**Password verification**

* The correct password verifies successfully.
* An incorrect password fails verification.
* Empty or malformed input is handled correctly.
* Unsupported hash formats are handled safely.

**Hash upgrades**

* Outdated hashes are detected.
* Successful verification triggers rehashing when required.
* Failed verification never upgrades the stored password hash.
* The new hash verifies the original password.

**Security behavior**

* Passwords never appear in logs.
* Login attempts are rate-limited.
* Hash parameters are not controlled by untrusted input.
* Concurrent verification does not exhaust application resources.

# 🗁 Key Takeaways

* Password hashing protects stored passwords by transforming them into one-way derived values.
* Hashing and encryption are different cryptographic operations.
* General-purpose hashes such as SHA-256 are too fast for direct password storage.
* Argon2id is a strong default choice for modern password storage.
* bcrypt and scrypt are established alternatives.
* A salt is unique, random, and stored with the password hash.
* A pepper is an optional secret stored separately from the password database.
* Work factors control the computational and memory cost of password hashing.
* Password-hashing libraries should generate salts and verify passwords.
* Applications should upgrade outdated hashes after successful authentication.
* Login endpoints need rate limiting and resource protection.
* Password hashes must be protected even though they are not plaintext passwords.
