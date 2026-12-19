# JWT Best Practices

JWTs (JSON Web Tokens) are widely used to represent claims between systems, particularly in authentication and authorization architectures. Their compact structure, cryptographic signing, and support across platforms make them useful for APIs, microservices, and distributed applications.

However, secure JWT implementation requires more than generating and verifying signatures. It involves selecting appropriate token types, managing cryptographic keys, validating claims, controlling token lifetimes, protecting storage and transmission, and designing reliable revocation and session-management strategies.

This document presents practical JWT security practices for production applications, with examples using Node.js, TypeScript, Express, and the `jose` library.

# 🗁 Security Objectives

A secure JWT implementation should provide:

* **Integrity:** Prevent unauthorized modification of token contents.
* **Authenticity:** Establish that a token was issued by a trusted authority.
* **Confidentiality:** Protect sensitive information when confidentiality is required.
* **Expiration:** Limit how long a token remains valid.
* **Audience restriction:** Ensure tokens are accepted only by intended services.
* **Issuer validation:** Accept tokens only from trusted issuers.
* **Replay resistance:** Reduce the opportunity to reuse stolen or previously consumed tokens.
* **Authorization control:** Ensure token claims do not bypass application permissions.
* **Operational visibility:** Detect suspicious token activity and respond to compromise.

# 🗁 Choose JWT Only When Appropriate

JWT is not automatically the best token format for every application.

Use JWT when:

* Multiple services need to verify tokens independently.
* Local token verification is useful.
* Distributed systems need standardized claims.
* A trusted authorization server issues tokens.
* The application can manage signing keys and token lifecycle securely.

Consider opaque tokens when:

* Immediate revocation is a primary requirement.
* Centralized authorization decisions are preferred.
* Token contents should not be exposed to clients.
* Introspection is already part of the architecture.
* Stateless verification provides little practical benefit.

| Requirement | Suitable approach |
|---|---|
| Distributed local verification | Signed JWT |
| Centralized token validation | Opaque token with introspection |
| Confidential token claims | JWE or opaque token |
| Immediate centralized revocation | Opaque token or JWT with server-side state |
| Browser-based OAuth application | BFF architecture where appropriate |
| Machine-to-machine authentication | OAuth 2.0 client credentials |

A JWT is a token format, not an authentication protocol. OAuth 2.0 and OpenID Connect define authorization and authentication flows that may use JWTs.

# 🗁 Establish a Secure Token Architecture

Separate authentication, authorization, token issuance, and token verification responsibilities.

A typical architecture contains:

* **Identity Provider:** Authenticates users.
* **Authorization Server:** Issues access and refresh tokens.
* **Client Application:** Requests and presents tokens.
* **Resource Server:** Verifies access tokens and enforces authorization.
* **Key Management System:** Protects signing and verification keys.
* **Session Store:** Tracks refresh-token families, sessions, or revocation state when required.

```mermaid
flowchart TD
    U[User] --> C[Client Application]
    C --> I[Identity Provider]
    I --> A[Authorization Server]
    A --> K[Signing Key Management]
    A -->|Access Token| C
    C -->|Bearer Token| R[Resource Server]
    R --> V[JWT Verification]
    V --> Z[Authorization Policies]
    Z --> D[Protected Resources]
    A --> S[Session and Refresh Token Store]
    R --> S
```

Keep token issuance separate from resource-server authorization. A resource server should not trust a token merely because it is syntactically valid.

# 🗁 Use Appropriate Signing Algorithms

Select algorithms based on the application's trust boundaries and key-management architecture.

Common choices include:

| Algorithm | Type | Typical use |
|---|---|---|
| HS256 | HMAC-SHA-256 | Shared-secret signing |
| RS256 | RSA with SHA-256 | Asymmetric signing |
| PS256 | RSA-PSS with SHA-256 | Asymmetric signing |
| ES256 | ECDSA with P-256 and SHA-256 | Asymmetric signing |
| EdDSA | Edwards-curve signatures | Modern asymmetric signing |

Best practices:

* Prefer asymmetric signing when multiple resource servers verify tokens.
* Keep private signing keys exclusively within trusted signing infrastructure.
* Distribute only public verification keys to resource servers.
* Use high-entropy secrets for HMAC algorithms.
* Never reuse a weak application password as an HMAC secret.
* Configure an explicit algorithm allowlist.
* Reject `none` for ordinary authenticated or authorization tokens.
* Never choose the verification algorithm solely from an untrusted token header.

For a distributed architecture, asymmetric signing often simplifies trust boundaries because verification services do not need access to the private signing key.

# 🗁 Protect Signing Keys

Signing-key compromise can invalidate the security of every token issued with the compromised key.

Use the following practices:

* Store private keys in a dedicated secrets manager, KMS, or HSM.
* Restrict signing operations to authorized services.
* Apply least-privilege access controls.
* Separate development, staging, and production keys.
* Rotate keys according to a documented policy.
* Maintain a controlled overlap period for old and new verification keys.
* Monitor key access and signing activity.
* Prepare an emergency key-compromise procedure.
* Never commit private keys or signing secrets to source control.

A typical key-rotation process:

```mermaid
flowchart TD
    A[Current Key Active] --> B[Generate New Key]
    B --> C[Publish New Public Key]
    C --> D[Start Signing with New Key]
    D --> E[Continue Verifying Old and New Keys]
    E --> F[Wait for Old Tokens to Expire]
    F --> G[Remove Old Verification Key]
    G --> H[Complete Rotation]
```

Use the JWT `kid` header to identify the intended verification key. Treat it strictly as an identifier, not as a URL, filesystem path, or arbitrary resource locator.

# 🗁 Use Strict JWT Verification

Never decode a JWT and treat the decoded payload as trusted.

Decoding is not verification. A secure verifier must validate the cryptographic signature and all relevant claims.

Validate:

* Signature using trusted key material.
* Explicitly allowed signing algorithm.
* Expected issuer (`iss`).
* Expected audience (`aud`).
* Expiration (`exp`).
* Not-before time (`nbf`), when applicable.
* Required claims.
* Expected token type and token profile.
* Maximum acceptable token age when required.
* Application-specific authorization context.

Use a maintained JWT library instead of implementing cryptographic verification manually.

# 🗁 Implement Verification with jose

Install the package:

```bash
npm install jose
```

Create a verification module:

```typescript
// security/jwt.ts

import {
  jwtVerify,
  type JWTPayload,
} from "jose";

const publicKeyPem = process.env.JWT_PUBLIC_KEY;

if (!publicKeyPem) {
  throw new Error("JWT_PUBLIC_KEY is required");
}

const publicKey = await importSPKI(
  publicKeyPem,
  "RS256"
);
```

The import must include the corresponding `importSPKI` function:

```typescript
import {
  importSPKI,
  jwtVerify,
} from "jose";

const publicKeyPem = process.env.JWT_PUBLIC_KEY;

if (!publicKeyPem) {
  throw new Error("JWT_PUBLIC_KEY is required");
}

const publicKey = await importSPKI(
  publicKeyPem,
  "RS256"
);

export async function verifyAccessToken(
  token: string
): Promise<JWTPayload> {
  const { payload, protectedHeader } =
    await jwtVerify(token, publicKey, {
      algorithms: ["RS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com",
      requiredClaims: [
        "iss",
        "sub",
        "aud",
        "exp",
        "iat",
      ],
      maxTokenAge: "15m",
      clockTolerance: 5,
    });

  if (protectedHeader.typ !== "at+jwt") {
    throw new Error("Unexpected token type");
  }

  return payload;
}
```

For this example, the issuer must issue tokens using the expected access-token profile, including the `at+jwt` type. The `maxTokenAge` setting should match the application's actual token-lifetime policy.

Import the key at module initialization, and ensure the deployment environment provides the correct public key. In production, use a trusted JWKS resolver when keys rotate dynamically.

# 🗁 Validate the Correct Token Profile

Different JWT types can share the same underlying format while serving different purposes.

For example:

* Access tokens authorize access to APIs.
* ID tokens communicate authentication information to an OIDC client.
* Refresh tokens obtain replacement access tokens.
* Password-reset tokens authorize a narrowly scoped account operation.
* Email-verification tokens confirm control of an email address.

Do not accept one token type where another is expected.

Use mutually exclusive validation rules:

* Separate audiences.
* Separate issuers where appropriate.
* Distinct token types.
* Different required claims.
* Different signing keys or key sets when appropriate.
* Explicit validation rules for each token purpose.

For OAuth 2.0 JWT access tokens, RFC 9068 defines a standardized access-token profile.

# 🗁 Keep Access Tokens Short-Lived

Access tokens should have a limited lifetime.

Short lifetimes reduce the period during which a stolen token can be used.

A typical policy might be:

| Token | Example lifetime |
|---|---|
| Access token | 5–15 minutes |
| Refresh token | Several days or weeks, depending on policy |
| Password-reset token | 10–30 minutes |
| Email-verification token | Limited, purpose-specific lifetime |

These are illustrative values, not universal requirements. Select lifetimes according to application risk, user experience, and operational requirements.

Always include an expiration claim for security-sensitive tokens.

Example:

```typescript
import { SignJWT } from "jose";

export async function createAccessToken(
  privateKey: CryptoKey,
  userId: string
): Promise<string> {
  return new SignJWT({
    scope: "profile:read orders:read",
  })
    .setProtectedHeader({
      alg: "RS256",
      typ: "at+jwt",
      kid: "access-key-2026-02",
    })
    .setIssuer("https://auth.example.com")
    .setSubject(userId)
    .setAudience("https://api.example.com")
    .setIssuedAt()
    .setExpirationTime("10m")
    .sign(privateKey);
}
```

Do not extend token lifetimes merely to avoid implementing refresh-token handling.

# 🗁 Design Refresh Tokens Securely

Refresh tokens are long-lived credentials and require stronger protection than ordinary access tokens.

Recommended practices:

* Generate refresh tokens using a cryptographically secure random generator.
* Prefer opaque refresh tokens when JWT refresh tokens provide no meaningful benefit.
* Store refresh-token hashes rather than raw tokens in the database.
* Associate tokens with a session or token family.
* Rotate refresh tokens after successful use.
* Detect reuse of previously rotated tokens.
* Revoke related token families when suspicious reuse occurs.
* Apply absolute and inactivity expiration.
* Revoke sessions after logout, password changes, or account compromise when appropriate.

A secure refresh-token lifecycle:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Authorization Server
    participant DB as Session Store

    C->>A: Submit Refresh Token
    A->>DB: Validate Token Hash and Session
    DB-->>A: Valid and Active
    A->>DB: Revoke Previous Token
    A->>DB: Store New Token Hash
    A-->>C: New Access and Refresh Tokens
    C->>A: Reuse Previous Refresh Token
    A->>DB: Detect Token Reuse
    A->>DB: Revoke Token Family
    A-->>C: Reject Request
```

Refresh-token rotation should be atomic. Concurrent refresh requests must not accidentally create multiple valid descendants of the same token.

# 🗁 Store Tokens Securely

Token storage depends on the client architecture.

**Browser applications**

Prefer a Backend-for-Frontend (BFF) architecture when feasible. The BFF keeps OAuth tokens server-side and exposes an application session to the browser.

When using browser cookies:

* Set `HttpOnly`.
* Set `Secure`.
* Use an appropriate `SameSite` policy.
* Restrict cookie scope with `Path` and `Domain` where appropriate.
* Implement CSRF protections for cookie-authenticated state-changing requests.
* Avoid unnecessarily long session lifetimes.

Example:

```typescript
res.cookie("session", sessionId, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 1000 * 60 * 60,
});
```

This example stores a server-managed session identifier, not a JWT directly.

**Mobile applications**

* Use platform-provided secure storage.
* Avoid plaintext token storage.
* Protect refresh tokens more carefully than access tokens.
* Apply device and session revocation policies.

**Server-to-server applications**

* Store credentials in a secrets manager.
* Restrict access to authorized workloads.
* Avoid embedding credentials in source code or container images.

No storage method eliminates every threat. Browser memory, for example, reduces persistence but does not protect against active XSS.

# 🗁 Transmit Tokens Securely

Always use HTTPS for token transmission.

For bearer access tokens, use the HTTP Authorization header:

```http
GET /api/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

Avoid:

* Putting access tokens in URL query parameters.
* Sending tokens in page URLs or fragments unnecessarily.
* Logging Authorization headers.
* Exposing tokens in exception messages.
* Including tokens in analytics events.
* Sending tokens to untrusted third-party services.
* Passing credentials through insecure redirects.

URLs can be recorded in browser history, reverse-proxy logs, analytics systems, and referrer data.

# 🗁 Enforce Authorization at the Resource Server

A valid token does not automatically grant permission to every resource.

Authorization must be checked against the requested operation and resource.

For example, a token may contain:

```json
{
  "sub": "user-123",
  "scope": "profile:read orders:read",
  "role": "customer"
}
```

The resource server must still check:

* Whether the token has the required scope.
* Whether the user can access the requested resource.
* Whether the resource belongs to the authenticated user.
* Whether the requested operation is permitted.
* Whether additional tenant, ownership, or policy constraints apply.

Avoid relying exclusively on a role claim for sensitive operations.

Use server-side policy enforcement for critical permissions, particularly when roles or privileges can change before token expiration.

# 🗁 Implement Express Authentication Middleware

A centralized middleware should verify the token before protected routes execute.

```typescript
// middleware/authenticate.ts

import type {
  Request,
  Response,
  NextFunction,
} from "express";

import {
  verifyAccessToken,
} from "../security/jwt.js";

export interface AuthenticatedRequest
  extends Request {
  auth?: {
    userId: string;
    scope: string[];
  };
}

export async function authenticate(
  req: AuthenticatedRequest,
  res: Response,
  next: NextFunction
): Promise<void> {
  const authorization =
    req.headers.authorization;

  if (!authorization?.startsWith("Bearer ")) {
    res.status(401).json({
      error: "unauthorized",
    });
    return;
  }

  const token = authorization.slice(7).trim();

  if (!token) {
    res.status(401).json({
      error: "unauthorized",
    });
    return;
  }

  try {
    const payload =
      await verifyAccessToken(token);

    if (
      typeof payload.sub !== "string" ||
      typeof payload.scope !== "string"
    ) {
      res.status(401).json({
        error: "invalid_token",
      });
      return;
    }

    req.auth = {
      userId: payload.sub,
      scope: payload.scope.split(" "),
    };

    next();
  } catch {
    res.status(401).json({
      error: "invalid_token",
    });
  }
}
```

The middleware intentionally returns a generic authentication failure rather than exposing cryptographic verification details.

# 🗁 Implement Scope-Based Authorization

Authentication determines who is making the request. Authorization determines what that identity may do.

A reusable scope middleware:

```typescript
import type {
  Response,
  NextFunction,
} from "express";

import type {
  AuthenticatedRequest,
} from "./authenticate.js";

export function requireScope(
  requiredScope: string
) {
  return (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ): void => {
    if (!req.auth) {
      res.status(401).json({
        error: "unauthorized",
      });
      return;
    }

    if (
      !req.auth.scope.includes(requiredScope)
    ) {
      res.status(403).json({
        error: "insufficient_scope",
      });
      return;
    }

    next();
  };
}
```

Use it on protected routes:

```typescript
import express from "express";

import {
  authenticate,
} from "./middleware/authenticate.js";

import {
  requireScope,
} from "./middleware/requireScope.js";

const app = express();

app.get(
  "/api/profile",
  authenticate,
  requireScope("profile:read"),
  (req, res) => {
    res.json({
      userId: req.auth?.userId,
    });
  }
);
```

For resource ownership, perform an additional database or policy check. A `orders:read` scope does not necessarily authorize access to every customer's orders.

# 🗁 Handle Revocation and Logout

Self-contained JWTs can remain cryptographically valid until expiration, even after a user logs out.

Choose an explicit revocation strategy based on security requirements.

Possible approaches:

* Short-lived access tokens.
* Refresh-token revocation.
* Session-version checks.
* Token denylist for high-risk revocation needs.
* Centralized introspection.
* Account-wide session invalidation.
* Key rotation in exceptional compromise scenarios.

A logout process should invalidate the relevant refresh-token session or server-side session.

For sensitive applications, consider checking session state during access-token validation or authorization.

Avoid assuming that deleting a token from the browser invalidates the token itself.

# 🗁 Prevent Cross-JWT Confusion

A token issued for one purpose must not be accepted for another.

Examples of unsafe acceptance include:

* Treating an OIDC ID token as an API access token.
* Accepting a password-reset token as an authentication token.
* Accepting a token intended for one API at another API.
* Using the same validation rules for unrelated JWT profiles.

Use explicit audiences, token types, issuers, and profile-specific validation.

Where appropriate, use different keys and separate token-issuing policies for distinct token classes.

# 🗁 Apply OAuth 2.0 and OpenID Connect Best Practices

When JWTs are part of an OAuth 2.0 or OpenID Connect implementation:

* Use Authorization Code Flow with PKCE (`S256`) for interactive clients.
* Avoid the implicit and resource-owner-password credentials grants for new implementations.
* Match redirect URIs exactly.
* Validate OAuth `state` to correlate authorization transactions and mitigate CSRF.
* Validate OIDC `nonce` to bind an ID token to its authentication request and mitigate replay.
* Validate ID-token issuer, audience, signature, expiration, and relevant nonce.
* Keep ID tokens and access tokens separate.
* Protect refresh tokens and rotate them where appropriate.
* Use narrowly scoped access tokens.
* Apply sender-constrained tokens where the threat model justifies them.

OAuth `state` and OIDC `nonce` solve related but distinct problems. Neither replaces JWT signature verification.

# 🗁 Avoid Sensitive Data in JWT Payloads

Ordinary signed JWTs use Base64URL encoding, not encryption.

Anyone possessing the token can generally read its payload.

Avoid including:

* Passwords.
* API secrets.
* Private keys.
* Payment-card information.
* Sensitive personal data.
* Internal system configuration.
* Confidential business information.

Use opaque identifiers and retrieve sensitive information from trusted server-side systems.

If confidentiality is genuinely required, consider JWE or an opaque token. Encryption does not remove the need for authorization and secure key management.

# 🗁 Configure Safe Error Handling

Do not expose detailed token-verification errors to clients.

Internally, record structured security events such as:

* Invalid signature.
* Expired token.
* Unexpected issuer.
* Unexpected audience.
* Unsupported algorithm.
* Unknown key identifier.
* Invalid token type.
* Refresh-token reuse.
* Revoked session.

Externally, return appropriate generic responses:

| Condition | HTTP status |
|---|---:|
| Missing or invalid credentials | 401 |
| Expired access token | 401 |
| Valid identity without required permission | 403 |
| Invalid request format | 400 |
| Temporary authentication infrastructure failure | 503 |

A temporary key-service outage should not be silently treated as a successful authentication. Handle infrastructure failures distinctly from invalid credentials.

# 🗁 Implement Secure Logging and Monitoring

JWTs are credentials. Never log their complete contents.

Monitor:

* Repeated invalid-token requests.
* Unexpected issuer or audience values.
* Unknown `kid` values.
* Refresh-token reuse.
* Unusual session creation patterns.
* Abnormal token issuance volume.
* Suspicious geographic or device changes where appropriate.
* Signing-key access and rotation events.
* Authentication failures across services.

Use correlation IDs and session identifiers instead of raw tokens.

If token fingerprinting is needed for investigation, use a carefully designed one-way identifier and never expose the credential itself.

# 🗁 Test JWT Security

Security testing should cover successful verification, invalid credentials, claim validation, authorization, and operational edge cases.

| Test case | Expected behavior |
|---|---|
| Valid token | Accepted |
| Invalid signature | Rejected |
| Expired token | Rejected |
| Future `nbf` | Rejected |
| Incorrect issuer | Rejected |
| Incorrect audience | Rejected |
| Missing required claim | Rejected |
| Unsupported algorithm | Rejected |
| Unexpected token type | Rejected |
| Unknown signing key | Rejected |
| ID token presented as access token | Rejected |
| Insufficient scope | Forbidden |
| Revoked session | Rejected according to policy |
| Reused rotated refresh token | Rejected and investigated |

Example unit test:

```typescript
import {
  describe,
  it,
  expect,
} from "vitest";

import {
  verifyAccessToken,
} from "../security/jwt.js";

describe("JWT verification", () => {
  it("rejects an invalid token", async () => {
    await expect(
      verifyAccessToken("invalid.token.value")
    ).rejects.toThrow();
  });
});
```

Also test:

* Key rotation during active sessions.
* Concurrent refresh requests.
* Refresh-token replay detection.
* Clock skew.
* JWKS cache expiration and refresh.
* Authorization changes during token lifetime.
* Service behavior when the key provider is unavailable.

# 🗁 Handle Security Incidents

Prepare a documented response plan for suspected token or key compromise.

```mermaid
flowchart TD
    A[Security Incident Detected] --> B[Assess Scope]
    B --> C{Signing Key Compromised?}
    C -->|Yes| D[Disable Compromised Key]
    C -->|No| E[Identify Affected Sessions]
    D --> F[Publish Replacement Verification Key]
    E --> G[Revoke Affected Sessions and Refresh Tokens]
    F --> H[Issue New Credentials]
    G --> H
    H --> I[Monitor for Suspicious Activity]
    I --> J[Review Root Cause and Improve Controls]
```

An incident-response procedure should include:

* Identify affected issuers, audiences, keys, and token populations.
* Revoke compromised sessions and refresh-token families.
* Stop signing with compromised keys.
* Publish replacement keys through trusted channels.
* Force reauthentication when necessary.
* Investigate token leakage sources.
* Review access logs and key-management events.
* Document remediation and preventive controls.

A signing-key compromise may require invalidating all tokens signed by that key, even if their expiration times have not been reached.

# 🗁 Production Security Checklist

**Token design**

* [ ] JWT is used only where its architecture provides a meaningful benefit.
* [ ] Each token has a clearly defined purpose.
* [ ] Access tokens and ID tokens are not interchangeable.
* [ ] Tokens contain only necessary claims.
* [ ] Sensitive information is excluded from readable payloads.
* [ ] Token lifetimes are explicitly defined.

**Cryptography**

* [ ] A maintained JWT library performs signing and verification.
* [ ] Signing algorithms are explicitly allowlisted.
* [ ] `none` is rejected.
* [ ] Private signing keys are protected.
* [ ] HMAC secrets have sufficient cryptographic entropy.
* [ ] Key rotation and emergency replacement are documented.
* [ ] JWKS sources are trusted and securely configured.

**Verification**

* [ ] Signature verification is mandatory.
* [ ] Issuer is validated.
* [ ] Audience is validated.
* [ ] Expiration is validated.
* [ ] Required claims are enforced.
* [ ] Token type and profile are validated.
* [ ] `kid` is treated only as a key identifier.
* [ ] Appropriate clock tolerance is configured.

**Lifecycle**

* [ ] Access tokens are short-lived.
* [ ] Refresh tokens are securely generated.
* [ ] Refresh-token rotation is implemented where appropriate.
* [ ] Refresh-token reuse is detected.
* [ ] Logout invalidates the relevant session.
* [ ] Revocation behavior is documented.
* [ ] Password and account-security changes trigger appropriate session controls.

**Storage and transport**

* [ ] HTTPS is enforced.
* [ ] Tokens are never placed in URL query parameters.
* [ ] Browser cookies use appropriate security attributes.
* [ ] Cookie-based authentication has CSRF protection.
* [ ] Mobile tokens use secure platform storage.
* [ ] Server credentials are stored in a secrets manager.
* [ ] Tokens are excluded from logs and analytics.

**Authorization and operations**

* [ ] Scope and permission checks are enforced.
* [ ] Resource ownership is checked independently.
* [ ] Generic authentication errors are returned to clients.
* [ ] Security events are monitored.
* [ ] Automated JWT security tests are maintained.
* [ ] Incident-response procedures are documented.

# 🗁 Common Implementation Mistakes

| Mistake | Better practice |
|---|---|
| Decoding without verifying | Always perform cryptographic verification |
| Trusting the token's `alg` header | Configure an algorithm allowlist |
| Accepting any issuer | Validate the expected issuer |
| Ignoring `aud` | Validate the intended resource server |
| Using long-lived access tokens | Use short-lived access tokens |
| Storing tokens in browser local storage without threat analysis | Prefer a BFF or carefully designed secure session architecture |
| Using ID tokens to call APIs | Use access tokens |
| Putting secrets in JWT payloads | Keep secrets server-side |
| Assuming logout revokes a JWT | Revoke sessions or use an appropriate revocation mechanism |
| Sharing private signing keys with every API | Distribute public verification keys |
| Trusting `kid` as a URL | Resolve key identifiers only through trusted key sources |
| Treating valid tokens as unlimited permission | Enforce application authorization |

# 🗁 Final Recommendations

A production-grade JWT implementation should be built around a clear token trust model rather than simply signing and decoding JSON.

Prioritize the following:

1. Use JWT only when its distributed-verification characteristics justify the operational complexity.
2. Prefer asymmetric signing for systems with multiple independent verification services.
3. Enforce strict algorithm, issuer, audience, expiration, and token-profile validation.
4. Keep access tokens short-lived and refresh tokens carefully protected.
5. Implement reliable session revocation and refresh-token reuse detection.
6. Protect browser and mobile credentials according to their execution environments.
7. Enforce authorization independently of token validity.
8. Monitor authentication events and prepare for key compromise.
9. Automate negative security tests and key-rotation tests.
10. Follow established OAuth, OIDC, JWT, and OWASP security guidance.

# 🗁 References

* [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
* [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
* [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
* [RFC 7516 — JSON Web Encryption (JWE)](https://www.rfc-editor.org/rfc/rfc7516)
* [RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
* [RFC 8414 — OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
* [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
* [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html)
* [jose — JavaScript Object Signing and Encryption](https://github.com/panva/jose)
