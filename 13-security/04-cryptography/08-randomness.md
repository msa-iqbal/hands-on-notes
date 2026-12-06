# Cryptographic Randomness

Cryptographic randomness is the generation of unpredictable values used in cryptographic systems.

Randomness is essential for protecting encryption keys, authentication tokens, session identifiers, initialization vectors, nonces, salts, and other security-sensitive values.

A cryptographic system may use strong algorithms such as AES, RSA, or HMAC, but predictable random values can undermine its security.

For example, if an attacker can predict an application's session identifier or encryption key, the attacker may be able to compromise the system without breaking the underlying cryptographic algorithm.

# 🗁 What Is Cryptographic Randomness?

Cryptographic randomness refers to generating values that are sufficiently unpredictable for security-sensitive operations.

Common examples include:

* Encryption keys.
* Session identifiers.
* Authentication tokens.
* Password-reset tokens.
* Cryptographic nonces.
* Initialization vectors.
* Password salts.
* Key-generation parameters.

A secure random generator should make its output computationally infeasible for an attacker to predict.

```mermaid id="2h7d9c"
flowchart TD
    A["Operating System Entropy Sources"] --> B["Cryptographically Secure Random Generator"]
    B --> C["Unpredictable Random Bytes"]
    C --> D["Encryption Keys"]
    C --> E["Session Tokens"]
    C --> F["Authentication Tokens"]
    C --> G["Nonces and Salts"]
```

# 🗁 Why Randomness Is Important

Cryptographic systems frequently depend on values that attackers must not be able to predict.

Consider an application that generates session identifiers using predictable numbers.

```text
Session 1: 10001
Session 2: 10002
Session 3: 10003
Session 4: 10004
```

An attacker who discovers this pattern may predict future session identifiers.

If the application accepts predictable identifiers, an attacker may attempt to impersonate another user.

A cryptographically secure generator produces values designed to prevent practical prediction.

# 🗁 Sources of Randomness

Randomness can originate from several sources.

**Physical Entropy Sources**

Physical processes may provide unpredictable measurements.

Examples include:

* Electronic circuit noise.
* Hardware entropy generators.
* Specialized noise sources.
* Other physical phenomena.

**Operating System Entropy**

Modern operating systems collect and manage entropy from available system sources.

Applications generally obtain cryptographic randomness through operating-system interfaces instead of directly collecting physical noise.

**Hardware Random Number Generators**

Some processors and dedicated devices provide hardware-supported random-number generation.

Hardware-generated values may be incorporated into operating-system randomness systems.

Application developers should use trusted operating-system cryptographic interfaces rather than assuming that any hardware random instruction is automatically suitable.

# 🗁 True Random Number Generators

A True Random Number Generator (TRNG) obtains randomness from physical processes.

Unlike deterministic algorithms, its output is based on physical phenomena.

Examples include:

* Electronic noise.
* Thermal noise.
* Quantum processes.
* Hardware entropy sources.

```mermaid id="x8n7ym"
flowchart TD
    A["Physical Entropy Source"] --> B["Entropy Collection"]
    B --> C["Health Testing and Processing"]
    C --> D["Random Output"]
```

TRNGs can provide physical entropy, but their output may require conditioning and health testing before being used in cryptographic systems.

# 🗁 Pseudorandom Number Generators

A Pseudorandom Number Generator (PRNG) generates values using a deterministic algorithm.

It begins with an initial value called a seed and produces a sequence of values.

```mermaid id="e6f3ma"
flowchart TD
    A["Initial Seed"] --> B["PRNG Algorithm"]
    B --> C["Generated Sequence"]
    C --> D["Next Generator State"]
    D --> B
```

A conventional PRNG may be useful for simulations, games, and statistical applications.

However, ordinary PRNGs are not necessarily secure for cryptographic purposes.

If an attacker discovers the seed or internal state, future or previous outputs may become predictable depending on the generator design.

# 🗁 Cryptographically Secure Pseudorandom Number Generators

A Cryptographically Secure Pseudorandom Number Generator (CSPRNG) is designed to generate unpredictable values even when an attacker knows some information about its outputs.

A CSPRNG generally uses secure initial entropy and cryptographic algorithms to generate random-looking values.

Important properties include:

* Unpredictability.
* Resistance to state compromise.
* Secure initialization.
* Proper reseeding behavior.
* Protection against practical output prediction.

Modern operating systems provide cryptographically secure random-number interfaces.

Applications should normally rely on these interfaces through established cryptographic libraries.

# 🗁 PRNG vs CSPRNG vs TRNG

| Feature | PRNG | CSPRNG | TRNG |
|---|---|---|---|
| Generation method | Deterministic algorithm | Cryptographically secure deterministic algorithm | Physical entropy source |
| Requires initial state or seed | Yes | Yes, securely initialized | Not in the same deterministic sense |
| Predictability | Depends on algorithm and seed | Designed to resist practical prediction | Depends on physical source and conditioning |
| Cryptographic suitability | Not necessarily | Yes, when correctly implemented | Potentially, after appropriate processing |
| Typical use | Simulation and games | Keys, tokens, nonces | Entropy generation |

A CSPRNG is generally the correct choice for application-level cryptographic randomness.

# 🗁 Entropy

Entropy is a measure of uncertainty or unpredictability.

In cryptographic systems, entropy helps describe how difficult it is for an attacker to guess a secret value.

A random value with higher effective entropy is generally harder to guess.

For example:

| Random Value | Security Consideration |
|---|---|
| Sequential counter | Predictable |
| Current timestamp | Often predictable |
| Random 32-bit value | Limited search space |
| Random 128-bit value | Large search space |
| Random 256-bit value | Very large search space |

The security of a random value depends on its actual entropy, not simply its displayed length.

A 256-bit value generated from a predictable timestamp does not provide 256 bits of security.

# 🗁 Entropy and Guessing Probability

If a uniformly random value contains \(n\) bits of entropy, its search space contains:

\[
2^n
\]

possible values.

For a uniformly random 128-bit value:

\[
2^{128}
\]

possible combinations exist.

For a uniformly random 256-bit value:

\[
2^{256}
\]

possible combinations exist.

This makes exhaustive guessing computationally impractical under appropriate security assumptions.

However, entropy estimates must reflect the actual random-generation process.

# 🗁 Cryptographic Randomness in Node.js

Node.js provides secure random-generation functions through the built-in `node:crypto` module.

The `randomBytes()` function generates cryptographically secure random bytes using the operating system's secure randomness facilities.

Example:

```javascript id="1d7b2v"
import { randomBytes } from "node:crypto";

const randomValue = randomBytes(32);

console.log("Generated bytes:", randomValue.length);
```

The result contains 32 random bytes, or 256 bits.

# 🗁 Generating Secure Session Tokens

Applications should use cryptographically secure random values for session identifiers.

Example:

```javascript id="1u8d2f"
import { randomBytes } from "node:crypto";

function generateSessionToken() {
  return randomBytes(32).toString("base64url");
}

const sessionToken = generateSessionToken();

console.log("Session token generated");
```

The token contains 256 random bits before encoding.

Base64url encoding changes the representation, not the underlying randomness.

For production session management, use a maintained session-management library and secure session storage rather than implementing the complete session system from scratch.

# 🗁 Generating Password Reset Tokens

Password-reset tokens must be unpredictable and sufficiently long.

They should also be:

* Short-lived.
* Single-use.
* Associated with the intended account.
* Stored securely, preferably as a cryptographic hash.
* Invalidated after successful use.
* Protected against brute-force attempts.

Example:

```javascript id="3w3m0n"
import { randomBytes, createHash } from "node:crypto";

function generatePasswordResetToken() {
  const token = randomBytes(32).toString("base64url");

  const tokenHash = createHash("sha256")
    .update(token)
    .digest("hex");

  return {
    token,
    tokenHash
  };
}

const reset = generatePasswordResetToken();

// Send reset.token to the user through a secure channel.
// Store reset.tokenHash with its expiration and account reference.
```

The raw token should be delivered to the user, while the application stores its hash for verification.

# 🗁 Generating Cryptographic Keys

Secure randomness is essential for generating encryption and authentication keys.

Example: generating an AES-256 key.

```javascript id="y8pw4j"
import { randomBytes } from "node:crypto";

const key = randomBytes(32);

console.log("AES-256 key generated");
```

Example: generating an HMAC key.

```javascript id="x0u8g1"
import { randomBytes } from "node:crypto";

const hmacKey = randomBytes(32);

console.log("HMAC key generated");
```

Generated keys must be stored using appropriate key-management practices.

Do not log or expose their actual values.

# 🗁 Generating Random Integers

Node.js also provides `randomInt()` for generating cryptographically secure random integers within a specified range.

Example:

```javascript id="n6q2vc"
import { randomInt } from "node:crypto";

const verificationCode = randomInt(100000, 1000000);

console.log("Verification code generated");
```

The upper boundary is exclusive, so this example generates a six-digit integer.

For security-sensitive verification codes, also implement:

* Short expiration periods.
* Attempt limits.
* Rate limiting.
* Single-use verification.
* Account and purpose binding.

# 🗁 Nonces and Initialization Vectors

A nonce is a value used in a cryptographic operation, often to ensure that repeated operations produce different cryptographic results.

An initialization vector (IV) is a value used by certain encryption modes to initialize their operation.

Their exact requirements depend on the algorithm.

Examples:

| Algorithm or Mode | Nonce / IV Requirement |
|---|---|
| AES-GCM | Nonce uniqueness per key is critical |
| ChaCha20-Poly1305 | Nonce uniqueness per key is critical |
| AES-CBC | IV should be unpredictable and appropriately sized |
| AES-CTR | Counter/nonce combinations must not repeat under the same key |
| AES-XTS | Uses a data-unit tweak rather than a general-purpose message nonce |

Example: generating a 96-bit AES-GCM nonce.

```javascript id="9m7c3e"
import { randomBytes } from "node:crypto";

const nonce = randomBytes(12);

console.log("Nonce length:", nonce.length);
```

Generating random nonces does not eliminate collision risk.

For AES-GCM, nonce reuse with the same key can seriously compromise confidentiality and authentication.

Systems with large encryption volumes should consider carefully designed nonce allocation strategies, including counters where appropriate.

# 🗁 Randomness in Password Salts

Password salts should be generated using a CSPRNG.

A salt is a unique random value associated with a password hash.

Example:

```javascript id="f6t4qw"
import { randomBytes } from "node:crypto";

const salt = randomBytes(16);

console.log("Salt length:", salt.length);
```

A salt does not need to be secret.

It should be unique per password and stored alongside the password-hashing parameters and result.

Password-specific algorithms such as Argon2id should manage their salt format and processing through maintained libraries.

# 🗁 Math.random() vs Cryptographic Randomness

JavaScript provides `Math.random()` for generating pseudorandom numbers.

However, it is not intended for cryptographic security.

Incorrect example:

```javascript id="4qk0bd"
// Do not use for security-sensitive tokens.
const token = Math.random().toString(36).slice(2);
```

Problems include:

* It is not designed to resist prediction.
* Its output space is not suitable for secure token generation.
* It does not provide a cryptographic security guarantee.
* Its behavior is unsuitable for generating cryptographic keys.

Correct approach:

```javascript id="0zv9tu"
import { randomBytes } from "node:crypto";

const token = randomBytes(32).toString("hex");
```

Use `Math.random()` for ordinary non-security-sensitive application behavior, not for cryptographic secrets.

# 🗁 Randomness in Web Applications

Cryptographic randomness is used throughout web application security.

| Application Feature | Random Value |
|---|---|
| User sessions | Session identifier |
| Password recovery | Reset token |
| Email verification | Verification token |
| CSRF protection | Synchronizer token |
| API authentication | API secret or token material |
| Encryption | Encryption key |
| Password storage | Salt |
| Secure communication | Nonce or IV |
| OAuth | State and PKCE verifier |
| Authentication | Challenge value |

The generated values must also be stored, transmitted, validated, and expired securely.

Randomness alone does not make an authentication mechanism secure.

# 🗁 Common Randomness Security Mistakes

| Mistake | Recommended Practice |
|---|---|
| Using `Math.random()` for security tokens | Use `crypto.randomBytes()` or another CSPRNG interface |
| Using timestamps as secrets | Generate random values with sufficient entropy |
| Generating short session identifiers | Use sufficiently long random identifiers |
| Reusing cryptographic nonces | Follow algorithm-specific uniqueness requirements |
| Using predictable password-reset tokens | Use CSPRNG-generated tokens |
| Treating encoding as additional entropy | Evaluate the original random bits |
| Assuming a long string is automatically secure | Measure actual entropy and generation quality |
| Generating keys from user IDs | Use cryptographic key-generation functions |
| Collecting physical entropy manually without validation | Use trusted operating-system interfaces |
| Logging random secrets | Keep tokens and keys out of logs |

# 🗁 Cryptographic Randomness Security Checklist

* [ ] Use a CSPRNG for security-sensitive values.
* [ ] Use `node:crypto` in Node.js applications.
* [ ] Never use `Math.random()` for cryptographic secrets.
* [ ] Generate encryption keys with appropriate entropy.
* [ ] Generate sufficiently long session identifiers.
* [ ] Generate unpredictable password-reset tokens.
* [ ] Use unique password salts.
* [ ] Follow nonce and IV requirements for each algorithm.
* [ ] Prevent AES-GCM nonce reuse under the same key.
* [ ] Avoid predictable seeds.
* [ ] Do not expose random secrets in logs.
* [ ] Store generated keys securely.
* [ ] Use maintained cryptographic libraries.

# 🗁 Final Recommendations

Cryptographic randomness is a foundational requirement for secure application development.

For modern software systems:

1. Use operating-system-backed CSPRNG interfaces.
2. Generate keys using trusted cryptographic libraries.
3. Use sufficiently long random tokens for authentication.
4. Generate unique salts for password hashing.
5. Follow algorithm-specific nonce and IV requirements.
6. Never use `Math.random()` for security-sensitive values.
7. Avoid timestamps, counters, or user data as secret material.
8. Protect generated keys and tokens throughout their lifecycle.

The security of a cryptographic system depends not only on its algorithms but also on the unpredictability and correct management of the values those algorithms consume.
