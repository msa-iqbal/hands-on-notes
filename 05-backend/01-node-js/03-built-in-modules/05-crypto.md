# Node.js Crypto Module

The Node.js Crypto module provides cryptographic functionality for securing applications and protecting sensitive information.

Cryptography is the practice of protecting information through mathematical techniques. It is essential for authentication, data integrity, secure communication, digital signatures, and password-related security.

Node.js provides the built-in `node:crypto` module, which includes functionality for:

* Generating cryptographically secure random values.
* Creating cryptographic hashes.
* Verifying data integrity.
* Encrypting and decrypting data.
* Generating and managing cryptographic keys.
* Creating and verifying digital signatures.
* Deriving cryptographic keys from passwords.
* Generating message authentication codes.
* Working with public-key and private-key cryptography.

The Crypto module is commonly used in authentication systems, API security, token generation, encryption services, and secure backend applications.

# 🗁 What Is the Crypto Module?

The Crypto module provides access to cryptographic algorithms and primitives implemented by Node.js and its underlying cryptographic library.

Example:

```javascript
import crypto from "node:crypto";

const hash = crypto
  .createHash("sha256")
  .update("Hello World")
  .digest("hex");

console.log(hash);
```

The example creates a SHA-256 hash of a string.

Cryptographic operations are useful for protecting information, but different operations solve different security problems.

# 🗁 Importing the Crypto Module

The Crypto module is built into Node.js.

No external package installation is required.

**ES Modules**

```javascript
import crypto from "node:crypto";
```

You can also import specific functions:

```javascript
import {
  randomBytes,
  randomUUID,
  createHash,
  createHmac,
  createCipheriv,
  createDecipheriv,
  scrypt,
  scryptSync,
} from "node:crypto";
```

**CommonJS**

```javascript
const crypto = require("node:crypto");
```

The `node:` prefix explicitly identifies the module as a built-in Node.js module.

# 🗁 Understanding Cryptography

Cryptography is used to protect information and establish trust between systems.

Common cryptographic concepts include:

| Concept | Purpose |
| --- | --- |
| Hashing | Produces a fixed-length representation of data |
| Encryption | Protects data so it can be recovered with a key |
| Decryption | Recovers encrypted data |
| Digital Signature | Verifies authenticity and integrity |
| Key Derivation | Derives cryptographic keys from passwords or other secret material |
| Random Generation | Produces unpredictable values |
| Message Authentication | Verifies data integrity and authenticity |

These operations are related but are not interchangeable.

For example:

* Hashing is generally one-way.
* Encryption is reversible when the correct key is available.
* Digital signatures provide authenticity and integrity.
* Key derivation transforms secret input into cryptographic key material.

# 🗁 Cryptographic Hashing

A cryptographic hash function transforms input data into a fixed-length output called a hash or digest.

Common properties of cryptographic hash functions:

* Deterministic: The same input produces the same output.
* Fixed output size: The digest length does not depend on input length.
* One-way: Recovering the original input from the digest should be computationally infeasible.
* Collision resistance: Finding two different inputs with the same digest should be computationally infeasible.
* Avalanche effect: A small input change produces a significantly different digest.

Common hashing algorithms include:

| Algorithm | Status |
| --- | --- |
| MD5 | Cryptographically broken |
| SHA-1 | Cryptographically broken for collision resistance |
| SHA-256 | Widely used and secure for general hashing |
| SHA-384 | SHA-2 family |
| SHA-512 | SHA-2 family |
| SHA-3 | Modern cryptographic hash family |

For new general-purpose cryptographic hashing requirements, use an appropriate modern algorithm such as SHA-256 or SHA-3.

Do not use ordinary fast hashes such as SHA-256 directly for password storage.

# 🗁 Creating a Hash with createHash()

The `createHash()` method creates a Hash object.

Example:

```javascript
import { createHash } from "node:crypto";

const hash = createHash("sha256")
  .update("Hello World")
  .digest("hex");

console.log(hash);
```

The `update()` method supplies data to the hash function.

The `digest()` method finalizes the operation and returns the resulting digest.

Common digest formats include:

| Encoding | Description |
| --- | --- |
| `hex` | Hexadecimal string |
| `base64` | Base64-encoded string |
| `base64url` | URL-safe Base64 encoding |
| `binary` | Legacy binary encoding alias |

Example:

```javascript
import { createHash } from "node:crypto";

const input = "Node.js Cryptography";

const hash = createHash("sha256")
  .update(input)
  .digest("hex");

console.log(hash);
```

# 🗁 Hashing Multiple Data Chunks

You can call `update()` multiple times before finalizing the hash.

Example:

```javascript
import { createHash } from "node:crypto";

const hash = createHash("sha256");

hash.update("Node.js ");
hash.update("Backend ");
hash.update("Development");

console.log(hash.digest("hex"));
```

The resulting digest is equivalent to hashing the concatenated input.

This is useful when processing data incrementally.

# 🗁 Hashing Files

Hashing can be used to verify file integrity.

Instead of reading an entire file into memory, you can use a stream.

Example:

```javascript
import { createHash } from "node:crypto";
import { createReadStream } from "node:fs";

const hash = createHash("sha256");

const stream = createReadStream("example.txt");

stream.on("data", (chunk) => {
  hash.update(chunk);
});

stream.on("end", () => {
  console.log(hash.digest("hex"));
});

stream.on("error", (error) => {
  console.error(error.message);
});
```

The same file contents should produce the same digest when using the same algorithm.

This technique is useful for:

* File integrity verification.
* Download verification.
* Duplicate file detection.
* Content identification.
* Change detection.

A file hash proves that the content matches a particular digest, but it does not establish who created the file. Authenticity requires a trusted digest source or a digital signature.

# 🗁 Cryptographically Secure Random Values

Random values are important for generating security-sensitive identifiers and secrets.

The Crypto module provides cryptographically secure random generation.

Use `randomBytes()` when you need unpredictable random bytes.

Example:

```javascript
import { randomBytes } from "node:crypto";

const randomValue = randomBytes(32);

console.log(randomValue);
console.log(randomValue.toString("hex"));
```

The argument represents the number of bytes.

A 32-byte value contains 256 bits of random data.

Use cryptographic random generation for:

* Session identifiers.
* Password reset tokens.
* Verification tokens.
* API secrets.
* Encryption keys.
* Nonces.

Do not use `Math.random()` for security-sensitive values.

# 🗁 Generating Random Tokens

A random token can be represented as a hexadecimal string.

Example:

```javascript
import { randomBytes } from "node:crypto";

function generateToken() {
  return randomBytes(32).toString("hex");
}

const token = generateToken();

console.log(token);
```

A 32-byte token represented as hexadecimal contains 64 characters.

For a password reset workflow, a secure implementation should:

* Generate a cryptographically random token.
* Store a hash of the token rather than the raw token.
* Associate the token with the relevant user.
* Set an expiration time.
* Make the token single-use.
* Invalidate it after successful use.

# 🗁 Generating UUIDs

Node.js provides `randomUUID()` for generating UUID version 4 identifiers.

Example:

```javascript
import { randomUUID } from "node:crypto";

const id = randomUUID();

console.log(id);
```

Example output:

```text
550e8400-e29b-41d4-a716-446655440000
```

UUIDs are commonly used for:

* Database identifiers.
* Request correlation IDs.
* Resource identifiers.
* Distributed system identifiers.
* Temporary application references.

A UUID is an identifier, not an authorization mechanism. Do not assume that knowing or hiding a UUID provides access control.

# 🗁 HMAC (Hash-Based Message Authentication Code)

HMAC combines a cryptographic hash function with a secret key.

It provides:

* Message integrity.
* Message authentication.

A recipient who knows the shared secret can verify that the message was created by someone possessing that secret and has not been modified.

Example:

```javascript
import { createHmac } from "node:crypto";

const secret = "my-secret-key";

const message = "Hello World";

const signature = createHmac("sha256", secret)
  .update(message)
  .digest("hex");

console.log(signature);
```

HMAC is commonly used in:

* API request signing.
* Webhook verification.
* Message authentication.
* Shared-secret protocols.

Unlike ordinary hashing, HMAC requires a secret key.

# 🗁 Verifying an HMAC

To verify an HMAC, calculate the expected MAC and compare it with the supplied value using a timing-safe comparison.

Example:

```javascript
import {
  createHmac,
  timingSafeEqual,
} from "node:crypto";

function verifyHmac(message, receivedSignature, secret) {
  const expectedSignature = createHmac("sha256", secret)
    .update(message)
    .digest();

  let received;

  try {
    received = Buffer.from(receivedSignature, "hex");
  } catch {
    return false;
  }

  if (
    received.length !== expectedSignature.length ||
    received.toString("hex") !== receivedSignature.toLowerCase()
  ) {
    return false;
  }

  return timingSafeEqual(expectedSignature, received);
}

const secret = "my-secret-key";

const message = "Hello World";

const signature = createHmac("sha256", secret)
  .update(message)
  .digest("hex");

console.log(
  verifyHmac(message, signature, secret)
);
```

Output:

```text
true
```

The function checks the expected digest length before using `timingSafeEqual()` because that method requires equal-length inputs.

In production, validate the signature's expected encoding and format before comparison.

# 🗁 Password Hashing

Password hashing is the process of transforming a password into a stored representation that can be verified later without storing the original password.

Password storage requires specialized password-hashing algorithms.

Recommended choices include:

* Argon2id.
* bcrypt.
* scrypt.

These algorithms are designed to make large-scale password guessing more expensive.

Ordinary cryptographic hashes such as SHA-256 are too fast for password storage.

A secure password-hashing algorithm should use:

* A unique salt for each password.
* Configurable computational cost.
* Memory-hard processing where supported.
* Appropriate parameters for the deployment environment.

Node.js provides `scrypt()` and `scryptSync()` as built-in password-based key derivation functions.

# 🗁 Password Hashing with scrypt()

The `scrypt()` function derives key material from a password and salt.

Example:

```javascript
import {
  randomBytes,
  scrypt,
} from "node:crypto";

import { promisify } from "node:util";

const scryptAsync = promisify(scrypt);

async function hashPassword(password) {
  const salt = randomBytes(16).toString("hex");

  const derivedKey = await scryptAsync(
    password,
    salt,
    64
  );

  return {
    salt,
    hash: derivedKey.toString("hex"),
  };
}

const result = await hashPassword("my-password");

console.log(result);
```

The result contains:

* `salt`: A unique random salt.
* `hash`: The derived password representation.

Store both values in the database along with the algorithm and parameter information needed for future verification.

# 🗁 Verifying Passwords with scrypt()

Password verification derives a new key using the stored salt and compares it with the stored hash.

Example:

```javascript
import {
  randomBytes,
  scrypt,
  timingSafeEqual,
} from "node:crypto";

import { promisify } from "node:util";

const scryptAsync = promisify(scrypt);

async function hashPassword(password) {
  const salt = randomBytes(16);

  const derivedKey = await scryptAsync(
    password,
    salt,
    64
  );

  return {
    salt: salt.toString("hex"),
    hash: derivedKey.toString("hex"),
  };
}

async function verifyPassword(password, stored) {
  const salt = Buffer.from(stored.salt, "hex");

  const expectedHash = Buffer.from(
    stored.hash,
    "hex"
  );

  const derivedKey = await scryptAsync(
    password,
    salt,
    expectedHash.length
  );

  return timingSafeEqual(
    expectedHash,
    derivedKey
  );
}

const stored = await hashPassword("my-password");

const valid = await verifyPassword("my-password", stored);

console.log(valid);
```

Output:

```text
true
```

For production use, define and store explicit scrypt parameters, including cost, block size, parallelization, and key length. Select parameters through performance testing on the target deployment environment.

For most application authentication systems, a maintained password-hashing library implementing Argon2id or bcrypt is a practical choice.

# 🗁 Encryption and Decryption

Encryption transforms readable data into ciphertext using a cryptographic key.

Decryption reverses the process using the appropriate key.

The Crypto module provides encryption and decryption functionality through:

* `createCipheriv()`
* `createDecipheriv()`

The `iv` stands for Initialization Vector.

Modern authenticated encryption schemes also provide an authentication tag that helps detect tampering.

AES-256-GCM is a commonly used authenticated encryption mode.

# 🗁 Encrypting Data with AES-256-GCM

AES (Advanced Encryption Standard) is a symmetric encryption algorithm.

Symmetric encryption uses the same secret key for encryption and decryption.

AES-GCM provides authenticated encryption.

Example:

```javascript
import {
  randomBytes,
  createCipheriv,
} from "node:crypto";

const algorithm = "aes-256-gcm";

const key = randomBytes(32);

const iv = randomBytes(12);

const cipher = createCipheriv(
  algorithm,
  key,
  iv
);

let encrypted = cipher.update(
  "Sensitive information",
  "utf8",
  "hex"
);

encrypted += cipher.final("hex");

const authTag = cipher.getAuthTag();

console.log({
  encrypted,
  iv: iv.toString("hex"),
  authTag: authTag.toString("hex"),
});
```

The example generates a new key and IV.

For a real application, the encryption key must be stored securely and reused for decryption. Never generate a new key for each encryption operation unless the corresponding key is also securely preserved.

The IV must be unique for each encryption under the same AES-GCM key. It does not need to be secret.

# 🗁 Decrypting Data with AES-256-GCM

Use `createDecipheriv()` to decrypt encrypted data.

Example:

```javascript
import {
  createDecipheriv,
} from "node:crypto";

function decryptData({
  encrypted,
  key,
  iv,
  authTag,
}) {
  const decipher = createDecipheriv(
    "aes-256-gcm",
    key,
    iv
  );

  decipher.setAuthTag(authTag);

  let decrypted = decipher.update(
    encrypted,
    "hex",
    "utf8"
  );

  decrypted += decipher.final("utf8");

  return decrypted;
}
```

The decryption process verifies the authentication tag.

If the ciphertext, key, IV, or authentication tag is incorrect, finalization fails.

This protects encrypted data against undetected modification.

# 🗁 Complete Encryption and Decryption Example

The following example combines encryption and decryption.

```javascript
import {
  randomBytes,
  createCipheriv,
  createDecipheriv,
} from "node:crypto";

const algorithm = "aes-256-gcm";

const key = randomBytes(32);

function encrypt(text) {
  const iv = randomBytes(12);

  const cipher = createCipheriv(
    algorithm,
    key,
    iv
  );

  let encrypted = cipher.update(
    text,
    "utf8",
    "hex"
  );

  encrypted += cipher.final("hex");

  const authTag = cipher.getAuthTag();

  return {
    encrypted,
    iv: iv.toString("hex"),
    authTag: authTag.toString("hex"),
  };
}

function decrypt(payload) {
  const decipher = createDecipheriv(
    algorithm,
    key,
    Buffer.from(payload.iv, "hex")
  );

  decipher.setAuthTag(
    Buffer.from(payload.authTag, "hex")
  );

  let decrypted = decipher.update(
    payload.encrypted,
    "hex",
    "utf8"
  );

  decrypted += decipher.final("utf8");

  return decrypted;
}

const encrypted = encrypt("Secret message");

console.log("Encrypted:", encrypted);

const decrypted = decrypt(encrypted);

console.log("Decrypted:", decrypted);
```

The key is kept in memory for this demonstration.

A production application should use a secure key-management strategy, such as a secrets manager or a dedicated key-management service.

# 🗁 Key Derivation

Key derivation transforms input material into cryptographic key material.

It is useful when an application needs to derive encryption keys from a password or another secret.

Node.js provides several key derivation functions.

| Function | Purpose |
| --- | --- |
| `scrypt()` | Memory-hard password-based key derivation |
| `scryptSync()` | Synchronous version of scrypt |
| `pbkdf2()` | Password-based key derivation using repeated HMAC operations |
| `pbkdf2Sync()` | Synchronous PBKDF2 |
| `hkdf()` | Derives key material from existing key material |

Example using `scrypt()`:

```javascript
import {
  scrypt,
  randomBytes,
} from "node:crypto";

const salt = randomBytes(16);

scrypt(
  "my-secret-password",
  salt,
  32,
  (error, derivedKey) => {
    if (error) {
      throw error;
    }

    console.log(derivedKey.toString("hex"));
  }
);
```

Use a unique salt for password-based derivation.

For application encryption, avoid treating a user password as a directly usable encryption key. Use a suitable key derivation function with appropriate parameters.

# 🗁 PBKDF2

PBKDF2 (Password-Based Key Derivation Function 2) derives cryptographic key material from a password and salt through repeated HMAC operations.

Node.js provides `pbkdf2()`.

Example:

```javascript
import {
  pbkdf2,
  randomBytes,
} from "node:crypto";

const password = "my-password";

const salt = randomBytes(16);

pbkdf2(
  password,
  salt,
  600_000,
  64,
  "sha512",
  (error, derivedKey) => {
    if (error) {
      throw error;
    }

    console.log(derivedKey.toString("hex"));
  }
);
```

The iteration count is an example, not a universal recommendation. Parameters should be selected according to current security guidance and measured application performance.

PBKDF2 is useful for password-based derivation, but a memory-hard algorithm such as Argon2id or scrypt is generally preferable for password storage when available and appropriately configured.

# 🗁 Digital Signatures

Digital signatures provide a mechanism for verifying:

* The authenticity of a message.
* The integrity of signed data.
* Possession of the corresponding private key.

Digital signatures use asymmetric cryptography.

Two keys are involved:

* Private key: Used to create signatures.
* Public key: Used to verify signatures.

Node.js provides:

* `generateKeyPair()`
* `generateKeyPairSync()`
* `createSign()`
* `createVerify()`
* `sign()`
* `verify()`

# 🗁 Generating Public and Private Keys

The `generateKeyPairSync()` method creates a cryptographic key pair.

Example using RSA:

```javascript
import {
  generateKeyPairSync,
} from "node:crypto";

const {
  publicKey,
  privateKey,
} = generateKeyPairSync("rsa", {
  modulusLength: 3072,
  publicKeyEncoding: {
    type: "spki",
    format: "pem",
  },
  privateKeyEncoding: {
    type: "pkcs8",
    format: "pem",
  },
});

console.log(publicKey);
console.log(privateKey);
```

The private key must remain secret.

The public key can be shared with systems that need to verify signatures or encrypt information using an appropriate public-key scheme.

# 🗁 Creating a Digital Signature

Use `createSign()` to create a signature with a private key.

Example:

```javascript
import {
  generateKeyPairSync,
  createSign,
} from "node:crypto";

const {
  publicKey,
  privateKey,
} = generateKeyPairSync("rsa", {
  modulusLength: 3072,
  publicKeyEncoding: {
    type: "spki",
    format: "pem",
  },
  privateKeyEncoding: {
    type: "pkcs8",
    format: "pem",
  },
});

const message = "Important application data";

const signer = createSign("SHA256");

signer.update(message);

signer.end();

const signature = signer.sign(
  privateKey,
  "hex"
);

console.log(signature);
```

The signature can be sent alongside the original message.

# 🗁 Verifying a Digital Signature

The receiver uses the public key to verify the signature.

Example:

```javascript
import {
  createVerify,
} from "node:crypto";

function verifySignature(message, signature, publicKey) {
  const verifier = createVerify("SHA256");

  verifier.update(message);

  verifier.end();

  return verifier.verify(
    publicKey,
    signature,
    "hex"
  );
}
```

A valid signature confirms that the message matches the signature and was signed using the corresponding private key.

It does not automatically establish the real-world identity of the signer. That depends on how the public key is authenticated and trusted.

# 🗁 Key Formats

Node.js supports several common key encoding formats.

| Format | Description |
| --- | --- |
| PEM | Text-based container encoding |
| DER | Binary encoding |
| PKCS#8 | Private key information format |
| SPKI | Public key information format |
| JWK | JSON Web Key representation |

These formats describe how keys are represented and stored.

They do not necessarily describe the cryptographic algorithm itself.

# 🗁 Timing-Safe Comparison

Comparing secret values using ordinary string comparison can expose timing differences in some circumstances.

Node.js provides `timingSafeEqual()` for comparing equal-length byte sequences.

Example:

```javascript
import {
  timingSafeEqual,
} from "node:crypto";

const first = Buffer.from("secret-value");

const second = Buffer.from("secret-value");

if (
  first.length === second.length &&
  timingSafeEqual(first, second)
) {
  console.log("Values match");
}
```

Output:

```text
Values match
```

The function requires buffers of equal length.

It protects the comparison operation against common timing-based leakage, but the surrounding code must also avoid introducing other timing side channels.

# 🗁 Crypto Module with JWT

JSON Web Tokens (JWTs) commonly use cryptographic signatures to protect token integrity.

A JWT typically contains:

* Header.
* Payload.
* Signature.

Common signing algorithms include:

* HS256 — HMAC using SHA-256.
* RS256 — RSA using SHA-256.
* ES256 — ECDSA using SHA-256.

The Node.js Crypto module provides underlying cryptographic primitives, but JWT applications should generally use a maintained JWT library that correctly implements token encoding, verification, claims, and algorithm restrictions.

Never trust JWT payload data before verifying the token's signature and required claims.

# 🗁 Crypto Module with API Security

Cryptographic operations are frequently used to secure APIs.

Common use cases include:

| Use Case | Cryptographic Operation |
| --- | --- |
| Password storage | Argon2id, bcrypt, or scrypt |
| API request signing | HMAC |
| Session token generation | Secure random bytes |
| Password reset tokens | Secure random bytes |
| Data encryption | AES-GCM |
| File integrity | SHA-256 |
| Webhook verification | HMAC |
| Digital signatures | RSA, ECDSA, or Ed25519 |
| Key derivation | scrypt, PBKDF2, or HKDF |

Selecting the correct operation depends on the security requirement.

# 🗁 Common Mistakes

**Using SHA-256 for Password Storage**

SHA-256 is a fast hash function, not a password-hashing algorithm.

Use Argon2id, bcrypt, or scrypt with appropriate parameters.

**Using Math.random() for Security Tokens**

`Math.random()` is not cryptographically secure.

Use `randomBytes()` or `randomUUID()` where appropriate.

**Reusing an AES-GCM IV with the Same Key**

An IV must never be reused with the same AES-GCM key.

Generate a fresh unique IV for each encryption operation.

**Ignoring Authentication Tags**

Authenticated encryption requires successful tag verification.

Always preserve and verify the authentication tag when decrypting AES-GCM data.

**Hardcoding Encryption Keys**

Do not store production encryption keys directly in source code or commit them to Git repositories.

Use secure secret storage and key-management systems.

**Using Ordinary Equality for Secret Comparisons**

Use `timingSafeEqual()` when comparing fixed-length secret values where timing leakage matters.

**Confusing Hashing and Encryption**

Hashing is generally one-way, while encryption is reversible with the correct key.

**Using Weak or Outdated Algorithms**

Avoid MD5 and SHA-1 for security-sensitive cryptographic operations.

**Storing Raw Password Reset Tokens**

Store a hash of a reset token when possible, and enforce expiration and single-use behavior.

# 🗁 Best Practices

* Use cryptographically secure random generation for secrets and tokens.
* Prefer modern algorithms such as SHA-256, SHA-3, AES-GCM, and Ed25519 where appropriate.
* Use Argon2id or another suitable password-hashing algorithm for password storage.
* Generate a unique salt for each password.
* Use authenticated encryption rather than unauthenticated encryption modes.
* Never reuse an AES-GCM IV with the same key.
* Keep encryption keys separate from encrypted data.
* Store production secrets in a secure secret-management system.
* Rotate keys according to an appropriate key-management policy.
* Validate signatures before trusting signed data.
* Use timing-safe comparison for sensitive fixed-length values.
* Avoid logging passwords, keys, tokens, or decrypted sensitive data.
* Keep cryptographic dependencies and Node.js versions updated.
* Prefer established cryptographic libraries and protocols over custom cryptographic designs.

# 🗁 Practical Exercises

* Generate a SHA-256 hash from a string.
* Hash a file using a readable stream.
* Compare hashes of two different files.
* Generate a 32-byte secure random token.
* Generate a UUID.
* Build a password reset token generator.
* Create an HMAC signature.
* Verify an HMAC signature.
* Implement password hashing with scrypt.
* Verify a password against a stored scrypt hash.
* Generate an RSA public/private key pair.
* Sign a message using a private key.
* Verify a signature using a public key.
* Encrypt a message using AES-256-GCM.
* Decrypt the encrypted message.
* Detect modified ciphertext using authentication tags.
* Derive a key using PBKDF2.
* Build a small secure token utility.
* Implement a webhook signature verification utility.
* Design a key-management strategy for a backend application.

# 🗁 Key Takeaways

* The `node:crypto` module provides built-in cryptographic functionality.
* `createHash()` generates cryptographic hashes.
* `randomBytes()` generates cryptographically secure random values.
* `randomUUID()` generates UUID version 4 identifiers.
* `createHmac()` generates message authentication codes.
* `scrypt()` and `pbkdf2()` derive cryptographic key material.
* `createCipheriv()` and `createDecipheriv()` support encryption and decryption.
* AES-256-GCM provides authenticated encryption.
* Digital signatures use private and public keys.
* `timingSafeEqual()` supports timing-safe comparison of equal-length values.
* Password storage requires dedicated password-hashing algorithms.
* Secure cryptographic implementation depends on correct algorithms, parameters, key management, and operational practices.
