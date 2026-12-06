# JWT Signing

JWT signing is the process of applying a cryptographic signature or message authentication code to a JSON Web Token to protect its integrity and establish its authenticity.

A signed JWT allows a receiving application to verify that the token has not been modified and that it was produced by an entity possessing the appropriate signing key.

JWT signing commonly uses JSON Web Signature (JWS), defined in RFC 7515.

# 🗁 What Is JWT Signing?

JWT signing protects the header and payload using a cryptographic algorithm.

A signed JWT in JWS Compact Serialization has three components:

```text
header.payload.signature
```

The signing process:

1. Create a JOSE header.
2. Create a JSON payload containing claims.
3. Base64URL-encode the header.
4. Base64URL-encode the payload.
5. Create the signing input.
6. Generate the signature using the selected algorithm and key.
7. Base64URL-encode the signature.
8. Combine the three components.

Example:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiJ1c2VyLTEyMyIsInJvbGUiOiJhZG1pbiJ9
.
SIGNATURE
```

The signature shown here is illustrative.

# 🗁 Why JWT Signing Is Important

Signing provides important security properties:

* **Integrity:** Detects modifications to the signed content.
* **Authenticity:** Allows verification that the token was created by an entity possessing the appropriate signing key.
* **Trust:** Enables resource servers to validate tokens using trusted cryptographic keys.
* **Distributed verification:** Supports independent token verification across multiple services without requiring every service to contact the issuer.

Signing does not encrypt the JWT payload. A signed JWT remains readable by anyone who obtains it.

# 🗁 JWT Signing Architecture

A typical signing architecture separates the token issuer from the token verifier.

```mermaid id="7y4j8b"
flowchart TD
    A[Token Issuer] --> B[Create Header]
    B --> C[Create Payload]
    C --> D[Build Signing Input]
    D --> E[Sign with Private or Shared Key]
    E --> F[Generate Signed JWT]
    F --> G[Client]
    G --> H[Resource Server]
    H --> I[Load Trusted Verification Key]
    I --> J[Verify Signature]
    J -->|Valid| K[Validate Claims]
    J -->|Invalid| L[Reject Token]
    K --> M[Authorize Request]
```

The issuer creates the signature. The resource server independently verifies it.

# 🗁 JWT Signing Input

For JWS Compact Serialization, the signing input is constructed from the encoded protected header and payload.

```text
BASE64URL(UTF8(protected_header))
.
BASE64URL(payload)
```

The resulting input is signed using the selected cryptographic algorithm.

Conceptually:

```text
signing_input = encoded_header + "." + encoded_payload

signature = Sign(signing_input, signing_key)
```

The final token is:

```text
encoded_header.encoded_payload.encoded_signature
```

The exact signing operation depends on the algorithm.

# 🗁 Types of JWT Signing Algorithms

JWT supports symmetric and asymmetric signing algorithms.

**Symmetric algorithms**

The same secret key is used to generate and verify the signature.

Examples:

* HS256
* HS384
* HS512

**Asymmetric algorithms**

A private key generates the signature, while the corresponding public key verifies it.

Examples:

* RS256
* PS256
* ES256
* EdDSA

| Category | Examples | Signing key | Verification key |
|---|---|---|---|
| Symmetric | HS256 | Shared secret | Same shared secret |
| RSA | RS256, PS256 | Private key | Public key |
| Elliptic Curve | ES256 | Private key | Public key |
| Edwards Curve | EdDSA | Private key | Public key |

The choice depends on the trust architecture, library support, security requirements, and token profile.

# 🗁 HMAC Signing (HS256)

HS256 uses HMAC with SHA-256.

Both the issuer and verifier must possess the same secret key.

```mermaid id="8trw6c"
flowchart LR
    K[Shared Secret] --> A[Issuer]
    K --> B[Verifier]
    A --> C[Generate HMAC Signature]
    C --> D[Signed JWT]
    D --> B
    B --> E[Recalculate HMAC]
    E --> F[Compare Signatures]
```

Example header:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Example using the Node.js `jsonwebtoken` library:

```typescript
import jwt from "jsonwebtoken";

const secret = process.env.JWT_SECRET;

if (!secret) {
  throw new Error("JWT_SECRET is not configured");
}

const token = jwt.sign(
  {
    sub: "user-123",
    role: "admin"
  },
  secret,
  {
    algorithm: "HS256",
    issuer: "https://auth.example.com",
    audience: "https://api.example.com",
    expiresIn: "15m"
  }
);

console.log(token);
```

The secret must be generated using a cryptographically secure random source and stored securely.

**Advantages:**

* Straightforward implementation.
* Efficient signing and verification.
* Suitable for systems where all trusted participants can safely share one secret.

**Limitations:**

* Every verifier holding the secret can also generate valid signatures.
* Secret distribution becomes difficult as the number of services increases.
* Compromise of the shared secret affects every participant relying on it.

# 🗁 RSA Signing (RS256)

RS256 uses RSASSA-PKCS1-v1_5 with SHA-256.

The issuer signs using a private key. Resource servers verify using the corresponding public key.

```mermaid id="v7w3pn"
flowchart LR
    A[Issuer] --> B[Private Key]
    B --> C[Create Signature]
    C --> D[Signed JWT]
    D --> E[Resource Server]
    E --> F[Public Key]
    F --> G[Verify Signature]
```

Example:

```typescript
import jwt from "jsonwebtoken";
import { readFileSync } from "node:fs";

const privateKey = readFileSync(
  "./private-key.pem",
  "utf8"
);

const token = jwt.sign(
  {
    sub: "user-123",
    role: "admin"
  },
  privateKey,
  {
    algorithm: "RS256",
    issuer: "https://auth.example.com",
    audience: "https://api.example.com",
    expiresIn: "15m"
  }
);
```

Verification:

```typescript
import jwt from "jsonwebtoken";
import { readFileSync } from "node:fs";

const publicKey = readFileSync(
  "./public-key.pem",
  "utf8"
);

const decoded = jwt.verify(token, publicKey, {
  algorithms: ["RS256"],
  issuer: "https://auth.example.com",
  audience: "https://api.example.com"
});

console.log(decoded);
```

In production, private keys should be protected using suitable key-management infrastructure rather than casually stored as application files.

**Advantages:**

* Verifiers do not need access to the private signing key.
* Multiple resource servers can verify tokens using the same public key.
* Suitable for distributed systems.

**Limitations:**

* RSA keys and signatures are relatively large.
* Private-key protection is essential.
* Key distribution and rotation require careful management.

# 🗁 RSA-PSS Signing (PS256)

PS256 uses RSASSA-PSS with SHA-256.

RSA-PSS is a probabilistic RSA signature scheme that uses randomized padding.

It is an alternative to RS256 when the token profile and cryptographic libraries support it.

Important considerations:

* Protect the RSA private key.
* Configure the expected algorithm explicitly.
* Ensure all participating services support the same algorithm.
* Follow the relevant JWT and JOSE profile requirements.

# 🗁 ECDSA Signing (ES256)

ES256 uses ECDSA with the P-256 curve and SHA-256.

It provides asymmetric signing with comparatively small keys and signatures.

Example header:

```json
{
  "alg": "ES256",
  "typ": "JWT"
}
```

**Advantages:**

* Smaller keys than RSA for comparable security levels.
* Compact signatures.
* Suitable for distributed token verification.

**Limitations:**

* Requires compatible elliptic-curve support.
* Signature encoding and implementation details must follow JWS requirements.
* Private-key handling remains critical.

# 🗁 EdDSA Signing

EdDSA is an asymmetric signature algorithm family based on Edwards-curve cryptography.

JWT implementations commonly support Ed25519 through the `EdDSA` algorithm identifier.

Example header:

```json
{
  "alg": "EdDSA",
  "typ": "JWT"
}
```

**Advantages:**

* Efficient signing and verification.
* Compact signatures.
* Simple deterministic signature generation.
* No need for a shared signing secret among verifiers.

**Limitations:**

* Library and platform support must be verified.
* Key distribution and lifecycle management are still necessary.
* The token profile must permit the selected algorithm.

# 🗁 Symmetric vs Asymmetric Signing

| Characteristic | Symmetric | Asymmetric |
|---|---|---|
| Key model | Shared secret | Private/public key pair |
| Signing | Shared secret | Private key |
| Verification | Shared secret | Public key |
| Verifier can issue tokens | Yes, if it has the secret | No, if it only has the public key |
| Key distribution | Shared-secret distribution | Public-key distribution |
| Common algorithms | HS256, HS384, HS512 | RS256, PS256, ES256, EdDSA |
| Typical architecture | Small trusted environments | Distributed systems |

Asymmetric signing is often more suitable when many independent resource servers need to verify tokens but should not be able to issue them.

# 🗁 Choosing a JWT Signing Algorithm

Consider these factors:

* Security requirements.
* Token profile compatibility.
* Key-management capabilities.
* Cryptographic library support.
* Resource-server architecture.
* Signature size and performance.
* Operational complexity.

Do not choose an algorithm simply because it is popular or fast.

The issuer and verifier must agree on a secure, explicitly configured algorithm.

# 🗁 JWT Signing with Node.js

The following example demonstrates signing a JWT using an HMAC secret.

Install the package:

```bash
npm install jsonwebtoken
npm install --save-dev @types/jsonwebtoken
```

Create a token:

```typescript
import jwt from "jsonwebtoken";
import { randomBytes } from "node:crypto";

const secret = randomBytes(32);

const token = jwt.sign(
  {
    sub: "user-123",
    scope: ["profile:read"]
  },
  secret,
  {
    algorithm: "HS256",
    issuer: "https://auth.example.com",
    audience: "https://api.example.com",
    expiresIn: "15m"
  }
);

console.log(token);
```

In a real application, do not generate a new secret on every application startup. Use a persistent, securely managed secret shared by the trusted issuer and verifiers.

# 🗁 Verify a Signed JWT

A resource server must verify the signature and validate required claims.

```typescript
import jwt from "jsonwebtoken";

interface AccessTokenClaims {
  sub: string;
  scope: string[];
  iat: number;
  exp: number;
  iss: string;
  aud: string;
}

function verifyAccessToken(
  token: string,
  secret: string
): AccessTokenClaims {
  const decoded = jwt.verify(token, secret, {
    algorithms: ["HS256"],
    issuer: "https://auth.example.com",
    audience: "https://api.example.com"
  });

  if (
    typeof decoded === "string" ||
    !decoded.sub ||
    !Array.isArray(decoded.scope)
  ) {
    throw new Error("Invalid access token claims");
  }

  return decoded as AccessTokenClaims;
}
```

This example assumes the application uses a token profile where `scope` is represented as an array. OAuth JWT access-token profiles may represent scopes differently, so validation must match the actual issuer's documented format.

# 🗁 Algorithm Confusion Risks

Algorithm confusion occurs when a verifier incorrectly interprets or accepts a token's algorithm declaration.

For example, a poorly configured verifier might:

* Accept algorithms it was not designed to support.
* Confuse symmetric and asymmetric key handling.
* Trust the token header to select an unrestricted algorithm.
* Accept an unsecured token.
* Use an untrusted key source.

Mitigations:

* Configure an explicit algorithm allowlist.
* Use the correct key type for each algorithm.
* Reject unexpected algorithms.
* Reject unsecured JWTs in authenticated contexts.
* Use maintained JWT libraries.
* Follow RFC 8725.
* Validate the token's expected type and profile.

# 🗁 Key Management for JWT Signing

Signing security depends heavily on protecting the signing keys.

Recommended practices:

* Generate keys with cryptographically secure tools.
* Store private keys in a secret manager, KMS, or HSM where appropriate.
* Restrict signing operations to authorized services.
* Never commit private keys to source control.
* Rotate keys according to a defined policy.
* Maintain a controlled transition period during rotation.
* Publish trusted public keys through JWKS when appropriate.
* Monitor signing-key access.
* Revoke or retire compromised keys promptly.

# 🗁 JWT Signing vs JWT Encryption

Signing and encryption solve different security problems.

| Feature | Signing (JWS) | Encryption (JWE) |
|---|---|---|
| Integrity protection | Yes | Yes |
| Authenticity | Yes, when verified against a trusted signing key | Depends on the authenticated encryption and key-management design |
| Confidentiality | No | Yes |
| Payload visibility | Readable | Encrypted |
| Main purpose | Detect modification and establish origin | Protect information from unauthorized readers |

A signed JWT should not be used as a way to hide sensitive information.

# 🗁 JWT Signing Best Practices

* Use a well-maintained JWT library.
* Choose algorithms supported by the relevant token profile.
* Use explicit algorithm allowlists.
* Protect private and shared keys.
* Validate signatures before trusting claims.
* Validate issuer and audience.
* Apply expiration and not-before checks.
* Use the correct key type for the algorithm.
* Implement safe key rotation.
* Reject malformed or unexpected token formats.
* Avoid logging tokens and signing secrets.
* Follow RFC 8725 security guidance.

# 🗁 Key Takeaways

* JWT signing protects token integrity and supports authenticity verification.
* JWS defines the signed JWT serialization and signing process.
* Symmetric algorithms use the same secret for signing and verification.
* Asymmetric algorithms use a private key for signing and a public key for verification.
* HS256, RS256, PS256, ES256, and EdDSA are common signing algorithms.
* The `alg` header must never be trusted without policy enforcement.
* Signature verification alone does not establish that a token is valid for a particular API.
* Issuer, audience, expiration, and token profile must also be validated.
* Secure key management is essential to JWT security.

# 🗁 References

* [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
* [RFC 7518 — JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518)
* [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
* [RFC 9068 — JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
