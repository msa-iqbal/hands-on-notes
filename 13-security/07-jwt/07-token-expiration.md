# JWT Token Expiration

JWT token expiration defines the period during which a token is considered valid for use.

Expiration is an important security mechanism because it limits how long a stolen or compromised token can be used.

JWT uses the registered `exp` claim to specify the time after which a token must no longer be accepted.

Token expiration is commonly combined with short-lived access tokens, refresh tokens, token rotation, and revocation mechanisms to manage authentication sessions securely.

# 🗁 What Is JWT Token Expiration?

JWT expiration determines when a token becomes invalid based on its expiration timestamp.

Consider this JWT payload:

```json
{
  "sub": "user-123",
  "role": "admin",
  "iat": 1796200000,
  "exp": 1796200900
}
```

The `exp` claim specifies the expiration time.

After that time, the token must not be accepted for processing, subject to any explicitly configured and appropriately limited clock-skew allowance.

For example:

```text
Token Issued:  10:00 AM
Token Expires: 10:15 AM

10:00 AM - 10:15 AM: Validity period
After 10:15 AM:     Expired
```

# 🗁 JWT Time-Based Claims

JWT defines several registered claims related to time.

| Claim | Full Name | Purpose |
|---|---|---|
| `iat` | Issued At | Identifies when the token was issued |
| `exp` | Expiration Time | Identifies when the token expires |
| `nbf` | Not Before | Identifies when the token becomes valid |

Example:

```json
{
  "sub": "user-123",
  "iat": 1796200000,
  "nbf": 1796200000,
  "exp": 1796200900
}
```

These claims use the JWT NumericDate representation.

# 🗁 Understanding NumericDate

JWT NumericDate represents a date and time as the number of seconds since the Unix epoch.

The Unix epoch begins at:

```text
1970-01-01T00:00:00Z
```

Example:

```typescript
const now = Math.floor(Date.now() / 1000);

const expiresIn = 15 * 60;

const expirationTime = now + expiresIn;

console.log({
  issuedAt: now,
  expiresAt: expirationTime
});
```

JavaScript's `Date.now()` returns milliseconds, while JWT NumericDate uses seconds.

Therefore, dividing by `1000` is necessary when converting the current JavaScript timestamp.

# 🗁 The `exp` Claim

The `exp` claim specifies the expiration time of a JWT.

Example:

```json
{
  "sub": "user-123",
  "exp": 1796200900
}
```

A verifier must reject the token on or after its expiration time, subject to a configured clock-skew allowance.

A token without an `exp` claim may still be valid under some JWT applications, because the base JWT specification does not universally require every token to contain it.

However, secure access-token profiles and application policies should define expiration requirements explicitly.

# 🗁 The `iat` Claim

The `iat` claim identifies when the JWT was issued.

Example:

```json
{
  "sub": "user-123",
  "iat": 1796200000
}
```

It can be used for:

* Recording token issuance time.
* Enforcing maximum token age.
* Detecting tokens issued before a security event.
* Supporting session and credential-change policies.

The `iat` claim does not automatically establish that a token is valid.

An application must explicitly validate its value and apply any maximum-age policy.

# 🗁 The `nbf` Claim

The `nbf` claim specifies the earliest time at which a JWT may be accepted.

Example:

```json
{
  "sub": "user-123",
  "nbf": 1796200600,
  "exp": 1796204200
}
```

The token must not be accepted before its `nbf` timestamp, subject to the configured clock-skew allowance.

A token can therefore be correctly signed but still be invalid because it is being presented too early.

# 🗁 Token Validity Timeline

```mermaid
flowchart LR
    A[Token Created] --> B[Issued At: iat]
    B --> C[Not Before: nbf]
    C --> D[Valid Period]
    D --> E[Expiration: exp]
    E --> F[Token Rejected]
```

Example:

```text
Issued At:  10:00 AM
Not Before: 10:02 AM
Expires At: 10:30 AM

10:00 AM - 10:01 AM: Not yet valid
10:02 AM - 10:29 AM: Valid
10:30 AM onward:     Expired
```

# 🗁 Access Token Lifetime

Access tokens should generally have relatively short lifetimes.

A shorter lifetime limits the period during which a stolen access token can be reused.

Illustrative lifetime policies:

| Application | Example Access Token Lifetime |
|---|---:|
| Internal API | 5–15 minutes |
| Standard web application | 10–15 minutes |
| Mobile application | 5–15 minutes |
| High-security application | 2–5 minutes |

These are example policy ranges, not universal requirements. The appropriate lifetime depends on the application's threat model, usability requirements, infrastructure, and revocation capabilities.

# 🗁 Refresh Token Lifetime

Refresh tokens commonly have longer lifetimes than access tokens.

They allow clients to obtain new access tokens without requiring users to authenticate repeatedly.

Refresh-token policies may include:

* Absolute expiration.
* Inactivity expiration.
* Rotation after successful use.
* Reuse detection.
* Explicit revocation.
* Session termination.

Example:

```text
Access Token Lifetime: 15 minutes
Refresh Token Lifetime: 7 days

Access Token:
    Used for API requests

Refresh Token:
    Used to obtain a new access token
```

The actual lifetime should be determined by the authorization server's security policy.

# 🗁 Implementing JWT Expiration with Node.js

The `jose` library provides methods for creating JWTs with expiration claims.

Install:

```bash
npm install jose
```

Example:

```typescript
import {
  SignJWT,
  generateKeyPair
} from "jose";

const { privateKey } = await generateKeyPair("RS256");

async function generateAccessToken(userId: string) {
  return new SignJWT({
    role: "user"
  })
    .setProtectedHeader({
      alg: "RS256",
      typ: "at+jwt"
    })
    .setIssuer("https://auth.example.com")
    .setSubject(userId)
    .setAudience("https://api.example.com")
    .setIssuedAt()
    .setExpirationTime("15m")
    .sign(privateKey);
}

const token = await generateAccessToken("user-123");

console.log(token);
```

The `setExpirationTime()` method supports duration strings such as:

```typescript
.setExpirationTime("15m")
.setExpirationTime("1h")
.setExpirationTime("7d")
```

For access tokens, use a lifetime appropriate to the application's security requirements.

# 🗁 Implementing Custom Expiration Timestamps

Expiration can also be calculated manually.

```typescript
import { SignJWT } from "jose";

async function generateToken(
  userId: string,
  privateKey: CryptoKey
) {
  const issuedAt = Math.floor(Date.now() / 1000);

  const expiresAt = issuedAt + 15 * 60;

  return new SignJWT({
    role: "user"
  })
    .setProtectedHeader({
      alg: "RS256",
      typ: "JWT"
    })
    .setSubject(userId)
    .setIssuedAt(issuedAt)
    .setExpirationTime(expiresAt)
    .sign(privateKey);
}
```

This approach is useful when expiration timestamps must be calculated according to application-specific policies.

# 🗁 Verifying Token Expiration

The `jose` library checks the `exp` and `nbf` claims during JWT verification when they are present.

Example:

```typescript
import {
  jwtVerify,
  importSPKI
} from "jose";

const publicKey = await importSPKI(
  process.env.JWT_PUBLIC_KEY!,
  "RS256"
);

async function verifyToken(token: string) {
  const { payload } = await jwtVerify(
    token,
    publicKey,
    {
      algorithms: ["RS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com",
      requiredClaims: [
        "exp",
        "iat",
        "sub"
      ]
    }
  );

  return payload;
}
```

The `requiredClaims` option ensures that the specified claims are present. The library also performs its applicable claim validation.

A production implementation should additionally enforce application-specific constraints, such as a maximum token age when required.

# 🗁 Clock Skew and JWT Expiration

Clock skew occurs when different systems have slightly different system times.

For example:

```text
Authorization Server: 10:15:00
Resource Server:      10:15:08
```

A token might appear expired to one system while another system still considers it valid.

JWT verification libraries can support a limited clock tolerance.

Example:

```typescript
const { payload } = await jwtVerify(
  token,
  publicKey,
  {
    algorithms: ["RS256"],
    issuer: "https://auth.example.com",
    audience: "https://api.example.com",
    clockTolerance: 5
  }
);
```

The value `5` represents five seconds.

Clock tolerance should remain small and should not become a mechanism for extending token validity substantially.

Use synchronized system clocks across distributed services.

# 🗁 Maximum Token Age

A token's `iat` claim can be used to enforce a maximum permitted age.

For example, an application may require that an access token was issued within the previous 30 minutes.

With `jose`:

```typescript
const { payload } = await jwtVerify(
  token,
  publicKey,
  {
    algorithms: ["RS256"],
    issuer: "https://auth.example.com",
    audience: "https://api.example.com",
    maxTokenAge: "30m",
    requiredClaims: [
      "iat",
      "exp",
      "sub"
    ]
  }
);
```

Maximum token age and expiration are different checks:

* `exp` establishes the token's expiration time.
* `maxTokenAge` limits how long ago the token may have been issued.

Both can be enforced together.

# 🗁 What Happens When an Access Token Expires?

When an access token expires, a protected API should reject it.

A common response is:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token"
Content-Type: application/json
```

The client may then attempt to obtain a new access token using its refresh token.

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Resource Server
    participant AS as Authorization Server

    C->>API: Request with Access Token
    API->>API: Validate Token
    API-->>C: 401 Invalid Token
    C->>AS: Submit Refresh Token
    AS->>AS: Validate Refresh Token
    AS-->>C: New Access Token and Refresh Token
    C->>API: Retry Request
    API->>API: Verify New Access Token
    API-->>C: 200 OK
```

The client should retry a failed request only when it is safe to do so. For non-idempotent operations, use appropriate idempotency mechanisms to prevent duplicate actions.

# 🗁 Sliding Session Expiration

Sliding expiration extends a session's validity based on user activity.

For example:

```text
Initial Session Expiration: 7 days

User Activity:
    Day 2 -> Session renewed
    Day 4 -> Session renewed
    Day 6 -> Session renewed
```

The session may remain active as long as the user continues to meet the application's renewal policy.

However, sliding expiration should be combined with an absolute maximum session lifetime.

Otherwise, a session could remain active indefinitely.

# 🗁 Absolute vs Inactivity Expiration

| Expiration Type | Meaning |
|---|---|
| Absolute expiration | Session ends at a fixed deadline |
| Inactivity expiration | Session ends after a period without activity |
| Token expiration | Individual token becomes invalid at its `exp` time |

Example:

```text
Absolute Session Lifetime: 30 days
Inactivity Timeout:        7 days
Access Token Lifetime:     15 minutes
```

A session must end when either the absolute deadline or the inactivity policy requires it.

Refreshing an access token should not automatically bypass these session restrictions.

# 🗁 JWT Expiration and Revocation

Expiration and revocation solve different problems.

**Expiration** is time-based. A token becomes invalid after its permitted lifetime.

**Revocation** invalidates a credential before its normal expiration.

For example, a user may log out, change their password, or have an account disabled.

Possible revocation strategies include:

* Short-lived access tokens.
* Server-side session tracking.
* Token denylist or revocation records.
* Refresh-token revocation.
* Token introspection for opaque access tokens.
* Authorization-server session termination.

A self-contained JWT generally cannot be immediately revoked by a resource server that performs only offline signature and claim verification.

A system requiring immediate access-token revocation needs an additional stateful control.

# 🗁 Common JWT Expiration Mistakes

| Mistake | Better Approach |
|---|---|
| Creating tokens without expiration | Require `exp` in the access-token profile |
| Using excessively long access-token lifetimes | Apply short-lived access-token policies |
| Confusing milliseconds with seconds | Convert JavaScript timestamps to seconds |
| Ignoring `nbf` | Validate not-before timestamps |
| Trusting `iat` without validation | Enforce maximum token age where needed |
| Using large clock-skew allowances | Configure minimal clock tolerance |
| Assuming expiration provides immediate revocation | Implement an appropriate revocation mechanism |
| Extending sessions indefinitely | Enforce absolute session expiration |
| Refreshing tokens without checking session state | Validate refresh-token and session policies |

# 🗁 JWT Expiration Best Practices

* Include an expiration claim in access tokens.
* Use short-lived access tokens.
* Protect refresh tokens more strongly than ordinary access tokens.
* Validate `exp`, `nbf`, and `iat` according to the token profile.
* Use NumericDate values in seconds.
* Configure a small clock-skew allowance.
* Synchronize clocks across distributed systems.
* Apply maximum token-age policies where appropriate.
* Enforce absolute and inactivity session expiration.
* Rotate refresh tokens when required.
* Revoke refresh-token families after detected reuse.
* Design an explicit strategy for early token revocation.
* Avoid extending session lifetimes beyond the intended security policy.

# 🗁 Key Takeaways

* JWT expiration controls how long a token may be accepted.
* The `exp` claim represents the expiration timestamp.
* The `iat` claim records issuance time.
* The `nbf` claim defines the earliest acceptance time.
* JWT NumericDate values use seconds since the Unix epoch.
* Access tokens should generally be short-lived.
* Refresh tokens support access-token renewal.
* Clock skew must be handled carefully.
* Expiration does not provide immediate revocation.
* Secure session management combines token expiration, rotation, and revocation.

# 🗁 References

* [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
* [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [jose — JavaScript Object Signing and Encryption](https://github.com/panva/jose)
