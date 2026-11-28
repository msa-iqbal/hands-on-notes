# Token Security

Token security is the practice of protecting authentication and authorization tokens throughout their lifecycle.

Tokens are credentials. Anyone who obtains a usable bearer token may be able to access resources within the permissions granted by that token.

A secure token architecture must protect token generation, signing, transmission, storage, validation, rotation, expiration, revocation, and monitoring.

JWT, OAuth 2.0, and OpenID Connect provide mechanisms for token-based authentication and authorization, but using these technologies does not automatically make an application secure.

The application must implement appropriate security controls at every stage.

# 🗁 Why Token Security Matters

Tokens allow applications to authenticate requests without repeatedly collecting user credentials.

However, token-based authentication introduces several security risks.

An attacker who obtains a valid token may be able to:

* Access protected API endpoints.
* Read private user information.
* Perform unauthorized operations.
* Impersonate an authenticated user.
* Maintain access until the token expires or is revoked.
* Exploit excessive permissions granted to the token.

Token security aims to reduce the probability of token compromise and limit the damage when compromise occurs.

# 🗁 Token Security Fundamentals

A secure token architecture should follow these principles:

* Use cryptographically secure token generation.
* Protect signing keys and secrets.
* Use HTTPS for all credential transmission.
* Validate token signatures and claims.
* Restrict token audiences and permissions.
* Use short-lived access tokens.
* Protect refresh tokens with secure storage and rotation.
* Implement token revocation where necessary.
* Prevent token leakage through logs and URLs.
* Detect suspicious token usage.
* Apply least privilege.
* Separate authentication from authorization.

# 🗁 JWT Structure and Security

A JSON Web Token consists of three Base64URL-encoded parts separated by periods.

```text
HEADER.PAYLOAD.SIGNATURE
```

Example:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiJ1c2VyLTEyMyIsImV4cCI6MTc5NTM2NDEwMH0
.
signature
```

The components are:

**Header**

Contains metadata about the token, such as its signing algorithm and token type.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload**

Contains claims describing the token subject, issuer, audience, expiration, and other relevant information.

```json
{
  "sub": "user-123",
  "iss": "https://auth.example.com",
  "aud": "https://api.example.com",
  "exp": 1795364100
}
```

**Signature**

Provides cryptographic integrity and allows a verifier to determine whether the signed content has been modified.

A signed JWT is not automatically encrypted.

Anyone who obtains a typical signed JWT can decode its header and payload.

Never place passwords, private keys, payment secrets, or other confidential information in an ordinary signed JWT payload.

# 🗁 Signing vs Encryption

Signing and encryption solve different security problems.

| Feature | Signing | Encryption |
| --- | --- | --- |
| Primary purpose | Integrity and authenticity | Confidentiality |
| Prevents undetected modification | Yes, when correctly verified | Depends on authenticated encryption |
| Hides payload contents | No | Yes |
| Common JWT format | JWS | JWE |
| Typical use | Verify token authenticity | Protect sensitive token contents |

**JWS (JSON Web Signature)**

JWS provides integrity protection and can provide authenticity through a digital signature or message authentication code.

A signed JWT commonly uses JWS.

**JWE (JSON Web Encryption)**

JWE provides encrypted token content.

It is used when token confidentiality is required.

Encryption does not eliminate the need for appropriate integrity protection and secure validation.

# 🗁 Secure Token Generation

Tokens should be generated using cryptographically secure random generators.

Do not use predictable values such as:

* Sequential database IDs.
* Timestamps.
* Usernames.
* Email addresses.
* Ordinary random-number generators.
* Short combinations of user information.

Node.js provides the `node:crypto` module for secure random generation.

Example:

```javascript
import { randomBytes } from "node:crypto";

function generateSecureToken() {
  return randomBytes(32).toString("base64url");
}

const token = generateSecureToken();

console.log(token);
```

This generates 32 random bytes, providing 256 bits of randomness.

Use secure random tokens for opaque access tokens, refresh tokens, password-reset tokens, and other security-sensitive credentials.

# 🗁 Secure JWT Signing Algorithms

JWT supports several signing algorithms.

Common examples include:

| Algorithm | Type | Description |
| --- | --- | --- |
| HS256 | Symmetric | HMAC using SHA-256 |
| HS384 | Symmetric | HMAC using SHA-384 |
| HS512 | Symmetric | HMAC using SHA-512 |
| RS256 | Asymmetric | RSA signature using SHA-256 |
| PS256 | Asymmetric | RSA-PSS signature using SHA-256 |
| ES256 | Asymmetric | ECDSA using P-256 and SHA-256 |
| EdDSA | Asymmetric | Edwards-curve digital signatures |

Use algorithms supported by the applicable token profile and your cryptographic library.

Avoid obsolete or insecure algorithms.

**Symmetric Signing**

With symmetric signing, the same secret is used to sign and verify tokens.

```text
Authentication Service
        |
        | Shared Secret
        |
        v
Resource Server
```

Advantages:

* Simple implementation.
* Efficient signing and verification.
* Suitable for controlled environments.

Disadvantages:

* Every verifier possessing the secret can also create valid tokens.
* Sharing the secret across many services increases exposure.
* Secret rotation requires coordinated deployment.

**Asymmetric Signing**

With asymmetric signing, the issuer signs tokens using a private key, while resource servers verify tokens using the corresponding public key.

```text
Authentication Service
        |
        | Private Key
        v
    Sign JWT
        |
        v
   Access Token
        |
        v
   Resource Server
        |
        | Public Key
        v
  Verify Signature
```

Advantages:

* Resource servers do not need the private signing key.
* Public keys can be distributed safely.
* Multiple services can verify tokens independently.
* Centralized signing is easier to maintain.

For distributed architectures, asymmetric signing is often a useful choice.

# 🗁 Preventing JWT Algorithm Confusion

The token header is controlled by the token sender.

A verifier must not blindly trust the algorithm specified in an incoming token.

For example, an application might expect RS256 but accidentally accept another algorithm because it relies entirely on the token header.

This can create algorithm-confusion vulnerabilities.

Use an explicit algorithm allowlist.

Example with `jose`:

```javascript
import { jwtVerify } from "jose";

const { payload } = await jwtVerify(
  token,
  publicKey,
  {
    algorithms: ["RS256"],
    issuer: "https://auth.example.com",
    audience: "https://api.example.com"
  }
);
```

Never accept an unsecured JWT using the `none` algorithm for authenticated API access.

# 🗁 Token Claim Validation

A valid signature does not automatically mean a token should be accepted.

The application must validate the claims required by its token profile.

Important claims include:

| Claim | Security Purpose |
| --- | --- |
| `iss` | Confirms the trusted issuer |
| `sub` | Identifies the token subject |
| `aud` | Restricts the intended recipient |
| `exp` | Defines expiration |
| `nbf` | Defines the earliest valid time |
| `iat` | Indicates issuance time |
| `jti` | Identifies a particular token |

Example:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "iat": 1795363200,
  "nbf": 1795363200,
  "exp": 1795364100,
  "jti": "token-unique-id"
}
```

A verifier should check:

* The signature is valid.
* The issuer matches the expected issuer.
* The audience includes the intended resource server.
* The token has not expired.
* The token is not being used before its `nbf` time.
* Required claims are present.
* The token type and profile are appropriate.
* Application-specific authorization requirements are satisfied.

Do not assume that every registered JWT claim is automatically required. Define required claims according to the applicable token profile.

# 🗁 Audience Validation

The `aud` claim identifies the intended recipient of a token.

Suppose an authentication server issues a token for an order API.

```json
{
  "sub": "user-123",
  "aud": "https://orders.example.com"
}
```

The order API should accept the token only if its configured audience matches.

A payment API should not automatically accept the same token.

Audience validation helps prevent a token issued for one service from being reused against another service.

# 🗁 Issuer Validation

The `iss` claim identifies the token issuer.

Example:

```json
{
  "iss": "https://auth.example.com"
}
```

The resource server should compare the claim against a trusted issuer configured by the application.

Do not accept arbitrary issuers merely because their tokens have valid signatures.

# 🗁 Token Expiration and Clock Skew

Access tokens should have an expiration time.

The `exp` claim defines the time after which the token must not be accepted.

Example:

```json
{
  "sub": "user-123",
  "exp": 1795364100
}
```

Distributed systems may experience small differences between server clocks.

This is called clock skew.

A verifier may allow a small configured tolerance for time-based claim validation.

Example:

```javascript
import { jwtVerify } from "jose";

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

The example permits a five-second tolerance.

Keep clock tolerance small and synchronize server clocks using reliable time services.

Clock tolerance should not become a substitute for correct expiration policies.

# 🗁 Signing Key Management

Signing keys are among the most sensitive components of a JWT authentication system.

If an attacker obtains the private signing key or shared signing secret, they may be able to create forged tokens.

Security practices include:

* Keep private keys out of source control.
* Use a secrets manager or secure key-management service.
* Restrict access to signing keys.
* Separate development and production keys.
* Rotate keys according to a defined policy.
* Audit access to sensitive keys.
* Remove compromised keys promptly.
* Avoid exposing private keys to resource servers that only need verification.

For larger systems, consider a dedicated Key Management Service (KMS) or Hardware Security Module (HSM).

# 🗁 Key Rotation and JWKS

A JSON Web Key Set (JWKS) is a collection of public keys represented as JSON Web Keys.

It is commonly used to distribute public verification keys.

Example JWKS response:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "use": "sig",
      "alg": "RS256",
      "kid": "key-2026-02",
      "n": "PUBLIC_KEY_MODULUS",
      "e": "AQAB"
    }
  ]
}
```

Important fields:

| Field | Purpose |
| --- | --- |
| `kty` | Identifies the key type |
| `use` | Indicates intended key use |
| `alg` | Identifies the associated algorithm |
| `kid` | Identifies the particular key |
| `n` | RSA modulus |
| `e` | RSA public exponent |

A JWT header may contain:

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "key-2026-02"
}
```

The verifier uses the `kid` to locate the appropriate public key in its trusted key set.

A secure key-rotation process should:

* Publish new public keys before issuing tokens with them.
* Begin signing new tokens with the new private key.
* Continue accepting old verification keys during a controlled transition.
* Remove old keys after relevant tokens have expired or been invalidated.
* Respond immediately when a signing key is compromised.

Never blindly trust arbitrary key URLs supplied through JWT headers, such as untrusted `jku` or `x5u` values.

# 🗁 Token Storage Security

Token storage depends on the application environment.

**Browser Applications**

Avoid storing long-lived bearer credentials in JavaScript-accessible persistent storage when possible.

Common browser storage considerations:

| Storage | Security Consideration |
| --- | --- |
| `localStorage` | Accessible to JavaScript; vulnerable to token theft through XSS |
| `sessionStorage` | Accessible to JavaScript; usually limited to a browsing session |
| In-memory storage | Reduces persistence but remains exposed to malicious JavaScript |
| HttpOnly cookie | Not directly accessible to ordinary JavaScript; requires CSRF considerations |

For many browser applications, a Backend-for-Frontend (BFF) architecture is a strong option.

The BFF keeps OAuth tokens on the server and gives the browser a secure session cookie.

**Mobile Applications**

Use secure platform storage.

Examples:

* iOS Keychain.
* Android Keystore-backed storage.

**Backend Applications**

Use protected environment configuration, secrets managers, or secure key-management infrastructure.

Do not hardcode signing secrets in application source code.

# 🗁 Token Transport Security

Tokens must be transmitted over HTTPS.

HTTPS protects data in transit using TLS.

Without transport encryption, an attacker positioned on the communication path may intercept bearer credentials.

Use the Authorization header for access tokens:

```http
GET /api/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN
```

Avoid placing tokens in URL query parameters.

Bad example:

```text
https://api.example.com/profile?access_token=SECRET
```

URLs can leak through:

* Browser history.
* Server logs.
* Proxy logs.
* Analytics systems.
* Referrer information.
* Monitoring tools.

Do not expose credentials in URLs.

# 🗁 Bearer Token Security

A bearer token grants access to whoever possesses it, subject to its validity and permissions.

The server does not necessarily know whether the person presenting the token is the original user.

This creates a token-theft and replay risk.

For example:

```text
Legitimate Client
       |
       | Bearer Token
       v
   Resource API

Attacker
       |
       | Stolen Bearer Token
       v
   Resource API
```

If the stolen token is still valid, the attacker may be able to use it.

Mitigations include:

* HTTPS.
* Secure storage.
* Short-lived access tokens.
* Refresh-token rotation.
* Token revocation.
* Least-privilege scopes.
* Sender-constrained tokens where supported.

Sender-constrained mechanisms, such as Mutual TLS or DPoP, can bind token usage to possession of an associated cryptographic key.

They can reduce the usefulness of a stolen token that is presented without the corresponding key.

# 🗁 Cross-Site Scripting and Token Theft

Cross-Site Scripting (XSS) occurs when an attacker can execute malicious JavaScript in a trusted application origin.

If tokens are accessible to JavaScript, malicious scripts may steal them.

Potential attack example:

```javascript
const token = localStorage.getItem("access_token");

// Malicious code could attempt to transmit the token
// to an attacker-controlled destination.
```

Prevent XSS by applying appropriate application security controls:

* Context-aware output encoding.
* Safe DOM APIs.
* Input validation.
* Avoiding unsafe HTML insertion.
* Content Security Policy (CSP).
* Secure dependency management.
* Sanitization when rendering untrusted HTML is necessary.

HttpOnly cookies can prevent ordinary JavaScript from reading a cookie, but they do not prevent an XSS payload from performing authenticated actions through the victim's browser.

Preventing XSS remains essential regardless of token storage strategy.

# 🗁 Cross-Site Request Forgery and Tokens

Cross-Site Request Forgery (CSRF) occurs when an attacker tricks a browser into sending an authenticated request to an application.

Cookie-based authentication is especially relevant because browsers may automatically attach matching cookies.

Mitigations include:

* Appropriate SameSite cookie settings.
* CSRF tokens.
* Origin validation.
* Referer validation where appropriate.
* Restricting state-changing HTTP methods.
* Avoiding unnecessary cross-origin credential sharing.

Authorization headers set explicitly by application JavaScript have different browser behavior from automatically attached cookies, but they do not eliminate every security concern.

CORS is not a general-purpose CSRF defense.

# 🗁 Token Revocation

Token revocation invalidates a credential before its normal expiration time.

JWT revocation requires additional architecture because a signed token can remain cryptographically valid until it expires.

Common approaches include:

**Short-Lived Access Tokens**

Keep access-token lifetimes short.

**Denylist**

Maintain revoked token identifiers or token hashes.

**Token Versioning**

Associate tokens with a current user or session version.

**Opaque Token Introspection**

Use a centralized authorization server to determine whether an opaque token is active.

**Session-Based Validation**

Require an active server-side session or session state for sensitive operations.

Each approach has different latency, storage, availability, and consistency trade-offs.

# 🗁 Token Replay Protection

A replay attack occurs when an attacker captures a valid token or authenticated request and attempts to reuse it.

Mitigation strategies include:

* Short access-token lifetimes.
* Refresh-token rotation.
* Token revocation.
* Sender-constrained access tokens.
* Request-specific nonces where the protocol supports them.
* Monitoring unusual token usage.
* Rate limiting sensitive endpoints.

Do not assume that a JWT signature prevents replay.

A signature protects token integrity; it does not automatically prevent someone from presenting the same valid token multiple times.

# 🗁 Token Confusion and Cross-JWT Attacks

Token confusion occurs when an application accepts a token for a purpose different from the one for which it was issued.

For example:

* An ID token is accepted as an API access token.
* A token issued for one service is accepted by another.
* A token with the wrong audience is accepted.
* A token intended for one application workflow is reused in another.

Mitigations include:

* Validate issuer and audience.
* Enforce the expected token type.
* Use separate validation configurations for different token classes.
* Use distinct signing keys where appropriate.
* Follow the relevant token profile.
* Validate required claims and authorization context.

Do not build one permissive JWT verification function and use it for every token type in an application.

# 🗁 Token Logging and Information Leakage

Never log complete access tokens, refresh tokens, session identifiers, or signing secrets.

Logging credentials creates additional exposure through:

* Application logs.
* Centralized log platforms.
* Error monitoring.
* Distributed tracing.
* Debugging output.
* Support exports.

Instead, log security-relevant metadata.

Example:

```javascript
logger.info({
  event: "authentication.success",
  userId: "user-123",
  sessionId: "session-456",
  clientId: "web-client",
  timestamp: new Date().toISOString()
});
```

Avoid including raw credentials or sensitive personal information.

If token correlation is necessary, use a carefully designed non-reversible identifier or a protected token fingerprint.

# 🗁 Rate Limiting Token Endpoints

Authentication and token endpoints are common targets for abuse.

Apply rate limiting to:

* Login endpoints.
* Token issuance endpoints.
* Refresh endpoints.
* Password-reset endpoints.
* Token introspection endpoints.
* Revocation endpoints.

Example using Express and `express-rate-limit`:

```javascript
import rateLimit from "express-rate-limit";

const tokenRateLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 10,
  standardHeaders: "draft-8",
  legacyHeaders: false
});

app.use("/oauth/token", tokenRateLimiter);
```

This example limits requests to ten per minute per configured client identity or request key.

For production, configure trusted proxy behavior and choose a distributed rate-limit store when running multiple application instances.

The appropriate limit depends on the endpoint's behavior and expected traffic.

# 🗁 Secure Token Validation with JOSE

The following example demonstrates a centralized JWT verification function.

It uses an asymmetric public key and validates the expected issuer and audience.

```javascript
import { jwtVerify } from "jose";

const publicKey = await loadTrustedPublicKey();

export async function verifyAccessToken(token) {
  const { payload, protectedHeader } = await jwtVerify(
    token,
    publicKey,
    {
      algorithms: ["RS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com",
      requiredClaims: [
        "iss",
        "sub",
        "aud",
        "exp",
        "iat"
      ],
      clockTolerance: 5
    }
  );

  if (protectedHeader.typ !== "at+jwt") {
    throw new Error("Unexpected token type");
  }

  if (typeof payload.sub !== "string") {
    throw new Error("Invalid subject");
  }

  if (typeof payload.exp !== "number") {
    throw new Error("Invalid expiration");
  }

  return payload;
}
```

This example assumes the issuer follows an access-token profile that uses `typ: at+jwt`.

If the issuer uses another valid token profile, configure the expected token type accordingly.

The trusted public key must come from a configured and trusted source.

For rotating keys, use a trusted JWKS resolver with appropriate caching and key-selection rules.

# 🗁 Token Security Testing

Token security requires tests for both valid and malicious inputs.

**Signature Validation**

* Valid signatures are accepted.
* Invalid signatures are rejected.
* Modified token payloads are rejected.
* Unsupported algorithms are rejected.
* Unsecured tokens are rejected.

**Claim Validation**

* Unexpected issuers are rejected.
* Unexpected audiences are rejected.
* Expired tokens are rejected.
* Tokens used before `nbf` are rejected.
* Required claims are enforced.
* Invalid token types are rejected.

**Authorization**

* Users cannot access resources outside their permissions.
* Insufficient scopes result in access denial.
* Expired authorization grants are not silently accepted.
* Revoked tokens follow the configured revocation policy.

**Storage and Transport**

* Tokens are not exposed in URLs.
* Tokens are not written to logs.
* HTTPS is enforced.
* Browser cookies have appropriate security attributes.
* Refresh tokens are stored and rotated securely.

**Attack Simulation**

* Attempt token replay.
* Attempt refresh-token reuse.
* Attempt to use an ID token as an access token.
* Attempt to use a token issued for another audience.
* Attempt to use a token signed by an untrusted key.
* Attempt concurrent refresh requests.
* Test session revocation after logout.

# 🗁 Token Security Checklist

Use this checklist when implementing token-based authentication.

**Token Generation**

* [ ] Use cryptographically secure random generation for opaque tokens.
* [ ] Use secure signing algorithms.
* [ ] Keep signing keys protected.
* [ ] Use separate keys for different environments.
* [ ] Define token expiration policies.

**Token Validation**

* [ ] Verify signatures.
* [ ] Restrict allowed algorithms.
* [ ] Validate issuer.
* [ ] Validate audience.
* [ ] Validate expiration.
* [ ] Validate required claims.
* [ ] Enforce expected token types.
* [ ] Check application-specific permissions.

**Token Storage and Transport**

* [ ] Use HTTPS.
* [ ] Avoid URL-based token transport.
* [ ] Protect browser tokens from unnecessary JavaScript access.
* [ ] Use secure mobile storage.
* [ ] Keep server secrets in protected infrastructure.
* [ ] Never log complete tokens.

**Refresh Token Management**

* [ ] Use secure random refresh tokens.
* [ ] Store token hashes.
* [ ] Implement rotation where appropriate.
* [ ] Detect refresh-token reuse.
* [ ] Enforce idle and absolute expiration.
* [ ] Support revocation.
* [ ] Use atomic rotation operations.

**Monitoring and Operations**

* [ ] Monitor suspicious token activity.
* [ ] Rate-limit sensitive authentication endpoints.
* [ ] Rotate signing keys safely.
* [ ] Audit access to sensitive credentials.
* [ ] Define incident-response procedures.
* [ ] Test revocation and compromised-key scenarios.

# 🗁 Common Token Security Mistakes

| Mistake | Security Impact | Better Approach |
| --- | --- | --- |
| Storing secrets in JWT payloads | Confidential information exposure | Store only necessary non-sensitive claims |
| Accepting arbitrary algorithms | Signature-validation vulnerabilities | Enforce an algorithm allowlist |
| Ignoring `aud` | Cross-service token misuse | Validate the intended audience |
| Ignoring `iss` | Accepting tokens from untrusted issuers | Validate trusted issuers |
| Using long-lived access tokens | Extended exposure after theft | Use short-lived access tokens |
| Storing tokens in browser local storage without considering XSS | Token theft | Choose secure storage or a BFF architecture |
| Sending tokens through URLs | Credential leakage | Use Authorization headers or secure cookies |
| Sharing private signing keys with every service | Increased key compromise risk | Use asymmetric verification where appropriate |
| Assuming JWT signatures prevent replay | Reuse of stolen valid tokens | Implement replay-related controls |
| Treating CORS as CSRF protection | Forged browser requests | Apply appropriate CSRF defenses |
| Logging complete tokens | Credential exposure through logs | Redact credentials |
| Assuming logout revokes every JWT | Existing tokens may remain valid | Define revocation and expiration behavior |

# 🗁 Key Takeaways

* Tokens are credentials and must be protected throughout their lifecycle.
* Signed JWT payloads are readable unless encryption is used.
* Signing provides integrity and authenticity, not confidentiality.
* Use cryptographically secure randomness for opaque tokens.
* Enforce an explicit signing-algorithm allowlist.
* Validate issuer, audience, expiration, and required claims.
* Protect signing keys through secure key management.
* Use JWKS carefully for public-key distribution and rotation.
* Transmit tokens only over HTTPS.
* Never place tokens in URLs or application logs.
* Protect browser, mobile, and backend token storage appropriately.
* Understand XSS, CSRF, replay, and token-confusion risks.
* Use short-lived access tokens and secure refresh-token rotation.
* Define revocation policies and test them.
* Apply least privilege and monitor suspicious token activity.
