# JWT Verification

JWT verification is the process of checking whether a JSON Web Token is cryptographically valid and can be trusted for a particular application or resource.

A resource server must verify a token before relying on its claims to authenticate a principal or make authorization decisions.

For signed JWTs, verification primarily involves checking the cryptographic signature. Complete token validation also requires checking issuer, audience, expiration, token type, and other applicable claims.

# 🗁 What Is JWT Verification?

JWT verification determines whether a signed token was created by an entity possessing the appropriate signing key and whether its protected contents remain unchanged.

For example, an authentication server issues a signed JWT:

```json
{
  "sub": "user-123",
  "role": "admin",
  "iss": "https://auth.example.com",
  "aud": "https://api.example.com",
  "exp": 1796203600
}
```

A resource server must verify that:

* The signature is valid.
* The issuer is trusted.
* The audience includes the resource server.
* The token has not expired.
* Required claims are present and valid.
* The token is intended for the operation being performed.

A successfully verified signature does not automatically mean that the token should be accepted.

# 🗁 Verification vs Validation

These terms are closely related but describe different checks.

| Operation | Purpose |
|---|---|
| Signature verification | Checks cryptographic integrity and authenticity |
| Claim validation | Checks whether claims satisfy the application's requirements |
| Token validation | Evaluates all required cryptographic, protocol, and claim checks |
| Authorization | Determines whether the validated principal may perform an operation |

For example, a JWT may have a valid signature but contain an expired `exp` claim or an incorrect `aud` claim.

Such a token must be rejected.

# 🗁 JWT Verification Architecture

```mermaid
flowchart TD
    A[Client Sends JWT] --> B[Resource Server]
    B --> C[Parse Token]
    C --> D[Check Token Format]
    D -->|Invalid| X[Reject Token]
    D -->|Valid| E[Select Trusted Key]
    E --> F[Verify Signature]
    F -->|Invalid| X
    F -->|Valid| G[Validate Issuer]
    G -->|Invalid| X
    G -->|Valid| H[Validate Audience]
    H -->|Invalid| X
    H -->|Valid| I[Validate Time Claims]
    I -->|Invalid| X
    I -->|Valid| J[Validate Token Profile and Claims]
    J -->|Invalid| X
    J -->|Valid| K[Authorization Checks]
    K --> L[Process or Deny Request]
```

# 🗁 Step 1: Extract the JWT

For an HTTP API, bearer access tokens are commonly transmitted using the `Authorization` header.

Example:

```http
GET /api/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

The resource server should:

* Accept the token through the expected authentication mechanism.
* Reject missing credentials on protected endpoints.
* Reject malformed authorization headers.
* Avoid accepting tokens from arbitrary query parameters.
* Avoid logging the complete token.

Example Express extraction:

```typescript
import type {
  Request,
  Response,
  NextFunction
} from "express";

function extractBearerToken(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const authorization = req.headers.authorization;

  if (!authorization) {
    return res.status(401).json({
      error: "unauthorized"
    });
  }

  const match = authorization.match(/^Bearer ([^\s]+)$/i);

  if (!match) {
    return res.status(401).json({
      error: "invalid_authorization_header"
    });
  }

  res.locals.accessToken = match[1];

  next();
}
```

The extracted token must still undergo complete validation.

# 🗁 Step 2: Parse the JWT

A compact signed JWT generally contains three Base64URL-encoded components.

```text
header.payload.signature
```

The verifier must parse the token according to the expected serialization format.

Example header:

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "key-2026-01"
}
```

Parsing only exposes the token's contents. It does not establish trust.

An attacker can construct a token containing arbitrary header and payload values.

Never authorize a request based only on decoded claims.

# 🗁 Step 3: Select a Trusted Verification Key

The verification key must come from a trusted source.

For an asymmetric JWT:

* The issuer signs using its private key.
* The resource server verifies using the corresponding public key.

A common key-distribution mechanism is the JSON Web Key Set (JWKS).

Example JWKS response:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "key-2026-01",
      "use": "sig",
      "alg": "RS256",
      "n": "BASE64URL_MODULUS",
      "e": "AQAB"
    }
  ]
}
```

The resource server can use the token's `kid` to locate the matching key in the trusted issuer's key set.

Security requirements:

* Obtain JWKS from a configured trusted issuer.
* Do not fetch arbitrary key URLs supplied by an untrusted JWT.
* Validate key type and algorithm compatibility.
* Reject unknown or ambiguous keys.
* Cache trusted keys appropriately.
* Support controlled key rotation.

# 🗁 Step 4: Verify the Signature

Signature verification confirms that the signed content matches the cryptographic signature.

For an asymmetric signature, the verifier uses the corresponding public key.

Conceptually:

```text
is_valid = Verify(
    signing_input,
    signature,
    public_key
)
```

The signing input consists of the encoded protected header and payload.

If either component is modified after signing, verification should fail.

For symmetric algorithms such as HS256, the verifier must possess the same shared secret used by the issuer.

Never accept an unexpected algorithm merely because the JWT header requests it.

# 🗁 Step 5: Validate the Issuer

The `iss` claim identifies the entity that issued the token.

Example:

```json
{
  "iss": "https://auth.example.com"
}
```

The resource server must compare this value against its expected trusted issuer.

Reject tokens with:

* An unexpected issuer.
* A missing issuer when the token profile requires it.
* A malformed issuer identifier.
* An issuer associated with an untrusted signing-key source.

Do not dynamically trust an issuer simply because its URL appears in a JWT.

# 🗁 Step 6: Validate the Audience

The `aud` claim identifies the intended recipient of the token.

Example:

```json
{
  "aud": "https://api.example.com"
}
```

A resource server should verify that its own configured audience is present.

For example:

| Token audience | Receiving API | Result |
|---|---|---|
| `orders-api` | `orders-api` | Accept audience |
| `orders-api` | `payments-api` | Reject |
| `payments-api` | `orders-api` | Reject |
| `orders-api`, `reports-api` | `reports-api` | Accept audience |

Audience validation helps prevent token substitution across different services.

# 🗁 Step 7: Validate Time-Based Claims

JWT commonly uses three time-related claims.

| Claim | Purpose |
|---|---|
| `iat` | Time when the token was issued |
| `nbf` | Earliest time the token may be accepted |
| `exp` | Time after which the token must no longer be accepted |

Example:

```json
{
  "iat": 1796200000,
  "nbf": 1796200000,
  "exp": 1796203600
}
```

Validation requirements:

* Reject expired tokens.
* Reject tokens that are not yet valid.
* Validate required time claims according to the token profile.
* Allow only a small configured clock-skew tolerance.
* Keep application clocks synchronized.
* Apply maximum token-age policies where appropriate.

An `iat` value alone does not prove that a token is valid.

# 🗁 Step 8: Validate Token Type and Claims

A resource server must ensure that the token belongs to the expected token profile.

For example:

* An ID token must not be accepted as an API access token.
* A token intended for another API must not be accepted.
* A token with unexpected critical JOSE parameters must be rejected.
* Required claims must be present.
* Claim types and formats must match the expected profile.

For OAuth 2.0 JWT access tokens following RFC 9068, the `typ` header commonly identifies the token as `at+jwt`.

Example:

```json
{
  "alg": "RS256",
  "typ": "at+jwt"
}
```

The verifier should follow the actual access-token profile used by the authorization server.

# 🗁 Verify JWT Using Node.js

Install the `jose` library:

```bash
npm install jose
```

The following example verifies a signed JWT using a trusted public key.

```typescript
import {
  importSPKI,
  jwtVerify
} from "jose";

const publicKeyPem = process.env.JWT_PUBLIC_KEY;

if (!publicKeyPem) {
  throw new Error("JWT_PUBLIC_KEY is not configured");
}

const publicKey = await importSPKI(
  publicKeyPem,
  "RS256"
);

async function verifyAccessToken(token: string) {
  const { payload, protectedHeader } = await jwtVerify(
    token,
    publicKey,
    {
      algorithms: ["RS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com"
    }
  );

  if (protectedHeader.typ !== "at+jwt") {
    throw new Error("Unexpected token type");
  }

  if (typeof payload.sub !== "string") {
    throw new Error("Invalid subject claim");
  }

  return payload;
}
```

This example assumes that the issuer uses the RFC 9068 access-token profile and the specified key and algorithm.

For production systems, use the issuer's trusted JWKS endpoint and a maintained key-rotation strategy rather than permanently relying on one hardcoded public key.

# 🗁 Verify JWT Using JWKS

When an authorization server rotates signing keys, resource servers need a way to obtain the appropriate public key.

The `jose` library provides a remote JWKS resolver.

```typescript
import {
  createRemoteJWKSet,
  jwtVerify
} from "jose";

const jwks = createRemoteJWKSet(
  new URL(
    "https://auth.example.com/.well-known/jwks.json"
  )
);

async function verifyAccessToken(token: string) {
  const { payload, protectedHeader } = await jwtVerify(
    token,
    jwks,
    {
      algorithms: ["RS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com"
    }
  );

  if (protectedHeader.typ !== "at+jwt") {
    throw new Error("Unexpected token type");
  }

  return payload;
}
```

The JWKS URL must be obtained from trusted issuer configuration or validated authorization-server metadata.

Do not derive it from arbitrary token header values.

# 🗁 Express JWT Verification Middleware

A reusable middleware can verify an access token before protected route handlers execute.

```typescript
import type {
  Request,
  Response,
  NextFunction
} from "express";

import {
  createRemoteJWKSet,
  jwtVerify
} from "jose";

const jwks = createRemoteJWKSet(
  new URL(
    "https://auth.example.com/.well-known/jwks.json"
  )
);

async function authenticate(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const authorization = req.headers.authorization;

  if (!authorization?.startsWith("Bearer ")) {
    return res.status(401).json({
      error: "unauthorized"
    });
  }

  const token = authorization.slice(7);

  try {
    const { payload, protectedHeader } = await jwtVerify(
      token,
      jwks,
      {
        algorithms: ["RS256"],
        issuer: "https://auth.example.com",
        audience: "https://api.example.com"
      }
    );

    if (protectedHeader.typ !== "at+jwt") {
      return res.status(401).json({
        error: "invalid_token"
      });
    }

    if (typeof payload.sub !== "string") {
      return res.status(401).json({
        error: "invalid_token"
      });
    }

    res.locals.auth = {
      sub: payload.sub,
      scope: payload.scope
    };

    next();
  } catch {
    return res.status(401).json({
      error: "invalid_token"
    });
  }
}
```

This example assumes an RFC 9068-style token profile and an issuer configured to use RS256.

Production implementations should also enforce the profile's required claims and validate the expected representation of scopes and other authorization data.

Avoid returning internal verification errors to clients.

# 🗁 JWT Verification Failure Scenarios

| Failure | Expected behavior |
|---|---|
| Malformed token | Reject |
| Invalid signature | Reject |
| Unknown signing key | Reject |
| Unexpected algorithm | Reject |
| Untrusted issuer | Reject |
| Incorrect audience | Reject |
| Expired token | Reject |
| Future `nbf` value | Reject |
| Missing required claims | Reject |
| Wrong token type | Reject |
| Invalid claim format | Reject |

A failed verification or validation must never fall back to accepting the token.

# 🗁 JWT Verification vs Token Decoding

Decoding and verification are fundamentally different operations.

| Decoding | Verification |
|---|---|
| Reads encoded header and payload | Checks cryptographic protection |
| Does not require a trusted key | Requires the appropriate verification key or secret |
| Does not prove authenticity | Establishes authenticity under the configured trust model |
| Does not prove integrity | Detects modification |
| Not sufficient for authentication | Required for signed-token validation |

For example, this operation only decodes a JWT:

```typescript
import jwt from "jsonwebtoken";

const decoded = jwt.decode(token);

console.log(decoded);
```

Never use decoded claims alone to authenticate users or authorize API requests.

# 🗁 Common JWT Verification Vulnerabilities

**Algorithm Confusion**

An attacker attempts to exploit a verifier that accepts an unexpected algorithm.

Mitigation: Configure an explicit algorithm allowlist and enforce compatible key types.

**Signature Bypass**

An improperly configured verifier accepts unsigned or incorrectly signed tokens.

Mitigation: Require the expected cryptographic protection and reject unsecured tokens.

**Key Confusion**

A verifier uses an untrusted or incorrectly selected key.

Mitigation: Use trusted issuer metadata, validate key types, and restrict key selection.

**Audience Substitution**

A token issued for one service is accepted by another service.

Mitigation: Validate the `aud` claim against the receiving service's expected identifier.

**Issuer Confusion**

A token from an untrusted issuer is accepted.

Mitigation: Validate the expected `iss` value and use keys associated with that issuer.

**Token Type Confusion**

An ID token is accepted where an access token is required.

Mitigation: Enforce the expected token profile and type.

# 🗁 JWT Verification Best Practices

* Use maintained JWT libraries.
* Verify signatures before trusting claims.
* Configure an explicit algorithm allowlist.
* Obtain verification keys from trusted sources.
* Validate the issuer.
* Validate the audience.
* Enforce expiration and not-before checks.
* Validate required claims and their data types.
* Enforce the expected token type.
* Reject malformed or unsupported token formats.
* Handle JWKS caching and key rotation safely.
* Never trust decoded claims alone.
* Do not log complete tokens.
* Keep token verification and application authorization separate.

# 🗁 Key Takeaways

* JWT verification checks cryptographic integrity and authenticity.
* Complete token validation requires more than signature verification.
* The verifier must use trusted signing keys.
* Issuer and audience validation prevent token trust and substitution errors.
* Expiration and not-before checks enforce token validity periods.
* Token type and required claims must match the expected profile.
* JWKS enables distributed public-key verification and key rotation.
* Decoding a JWT does not make it trustworthy.
* A valid JWT still requires application-level authorization checks.

# 🗁 References

* [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
* [RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
* [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
* [RFC 9068 — JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
* [jose — JavaScript Object Signing and Encryption](https://github.com/panva/jose)
