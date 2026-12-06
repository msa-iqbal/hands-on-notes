# JWT Security Risks

JWT security risks arise from weaknesses in token generation, signing, verification, storage, transmission, and lifecycle management.

Although JWT provides a standardized way to represent claims, it does not automatically make an authentication system secure.

A poorly configured JWT implementation can expose applications to authentication bypass, token theft, privilege escalation, replay attacks, and unauthorized access.

Understanding these risks is essential when designing secure authentication and authorization systems.

# 🗁 JWT Security Overview

JWT-related security vulnerabilities commonly affect different stages of the token lifecycle.

| Security Area | Potential Risk |
|---|---|
| Token generation | Weak signing secrets |
| Algorithm selection | Algorithm confusion |
| Signature verification | Signature bypass |
| Claim validation | Incorrect issuer or audience |
| Token expiration | Excessively long token lifetime |
| Token storage | Credential theft |
| Token transmission | Token interception |
| Key management | Signing-key compromise |
| Authorization | Privilege escalation |
| Token lifecycle | Replay and revocation problems |

# 🗁 Algorithm Confusion Attack

Algorithm confusion occurs when a JWT verifier incorrectly trusts the token's declared signing algorithm or uses a cryptographic key in an unintended way.

For example, a system might expect RSA signatures but incorrectly allow an HMAC algorithm using public-key material as a shared secret.

An attacker may attempt to construct a token using the unexpected algorithm.

**Potential impact**

* Authentication bypass.
* Forged tokens.
* Unauthorized access.
* Privilege escalation.

**Mitigation**

* Configure an explicit algorithm allowlist.
* Bind each accepted algorithm to the correct key type.
* Use maintained JWT libraries.
* Reject unexpected algorithms.
* Never trust the token's `alg` header as the sole algorithm policy.

Example:

```typescript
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

# 🗁 The `none` Algorithm Attack

JWT supports an unsecured JWS representation that uses the `none` algorithm.

An improperly configured verifier might accept a token without a cryptographic signature.

Example header:

```json
{
  "alg": "none",
  "typ": "JWT"
}
```

If a resource server accepts such a token for an authenticated operation, an attacker could potentially construct arbitrary claims without possessing a signing key.

**Mitigation**

* Reject unsecured JWTs for authenticated and authorization decisions.
* Require the expected signature algorithm.
* Use explicit algorithm allowlists.
* Ensure signature verification cannot be skipped accidentally.

# 🗁 Weak HMAC Secret Attack

HMAC-based JWT algorithms such as HS256 use a shared secret.

If the secret is weak, predictable, or publicly exposed, an attacker may attempt to discover it through offline guessing using an obtained token.

Once the secret is compromised, the attacker can create tokens with arbitrary claims.

Example of an insecure secret:

```typescript
const secret = "password123";
```

Example of a stronger secret-generation approach:

```typescript
import { randomBytes } from "node:crypto";

const secret = randomBytes(32);
```

**Mitigation**

* Generate cryptographically random secrets.
* Use sufficient secret entropy.
* Store secrets in secure key-management infrastructure.
* Rotate compromised secrets.
* Never commit signing secrets to source control.
* Restrict access to signing credentials.

# 🗁 JWT Signature Bypass

Signature bypass occurs when an application trusts JWT claims without correctly verifying the signature.

A dangerous implementation may decode a token and immediately use its payload.

Example of an unsafe pattern:

```typescript
import jwt from "jsonwebtoken";

const decoded = jwt.decode(token);

if (decoded) {
  // Unsafe: decoded claims are not authenticated.
  authorizeUser(decoded);
}
```

Decoding does not prove that the token was signed by a trusted issuer.

**Mitigation**

* Verify the signature before trusting claims.
* Validate the issuer and audience.
* Validate required claims.
* Reject malformed and unsupported tokens.
* Use maintained JWT verification libraries.

# 🗁 Token Tampering

A signed JWT protects its header and payload against undetected modification.

If an attacker modifies a signed token's payload, the original signature should no longer verify.

For example, an attacker may attempt to change:

```json
{
  "sub": "user-123",
  "role": "user"
}
```

Into:

```json
{
  "sub": "user-123",
  "role": "admin"
}
```

The modified token must fail signature verification.

**Mitigation**

* Verify every signed token.
* Never trust decoded claims before verification.
* Avoid exposing signing keys.
* Use appropriate cryptographic algorithms.
* Do not confuse signing with encryption.

A signed JWT payload is normally readable because Base64URL encoding is not encryption.

# 🗁 Token Theft

Token theft occurs when an attacker obtains a valid JWT through a compromised browser, device, application, or communication channel.

Common exposure sources include:

* Cross-site scripting.
* Browser storage.
* Application logs.
* Browser extensions.
* Insecure devices.
* Malicious dependencies.
* Improper transmission.

**Potential impact**

An attacker may reuse the stolen bearer token to access protected resources.

**Mitigation**

* Use HTTPS everywhere.
* Keep access tokens short-lived.
* Protect refresh tokens.
* Avoid JavaScript-readable persistent storage for long-lived credentials.
* Use HttpOnly cookies or a BFF architecture where appropriate.
* Redact tokens from logs.
* Implement appropriate revocation mechanisms.

# 🗁 Cross-Site Scripting and JWT Theft

Cross-site scripting (XSS) allows malicious JavaScript to execute in a trusted application's origin.

If an application stores JWTs in `localStorage`, injected JavaScript may be able to read them.

Example of a vulnerable pattern:

```typescript
const accessToken = localStorage.getItem("access_token");
```

Potential consequences include:

* Credential theft.
* Session compromise.
* Unauthorized API requests.
* Account takeover.

**Mitigation**

* Apply contextual output encoding.
* Avoid unsafe DOM manipulation.
* Use restrictive Content Security Policy rules.
* Validate untrusted input.
* Keep dependencies updated.
* Prefer secure token-storage architectures.

HttpOnly cookies prevent direct JavaScript access to cookie values, but they do not prevent injected JavaScript from performing authenticated actions in the victim's browser.

# 🗁 Cross-Site Request Forgery

CSRF occurs when an attacker causes a user's browser to submit an unwanted authenticated request.

This is particularly relevant when JWTs are stored in cookies because browsers automatically attach matching cookies to requests.

Example scenario:

```mermaid
flowchart TD
    A[User Authenticated] --> B[Browser Stores Session Cookie]
    B --> C[User Visits Malicious Website]
    C --> D[Malicious Site Triggers Request]
    D --> E[Browser Sends Matching Cookie]
    E --> F{CSRF Protection}
    F -->|Missing or Incorrect| G[Unauthorized State Change]
    F -->|Valid| H[Request Rejected]
```

**Mitigation**

* Configure appropriate SameSite cookie policies.
* Implement CSRF tokens.
* Validate request origins where appropriate.
* Protect state-changing operations.
* Avoid relying on cookie authentication without CSRF defenses.

# 🗁 JWT Replay Attack

A replay attack occurs when an attacker captures a valid token or authenticated request and attempts to reuse it.

For example:

```text
Legitimate Client
      |
      | Valid JWT
      v
Resource Server

Attacker Obtains Token
      |
      | Replays Same JWT
      v
Resource Server
```

Because bearer tokens grant access to whoever possesses them, a stolen token may remain usable until expiration or revocation.

**Mitigation**

* Use TLS.
* Keep access-token lifetimes limited.
* Protect tokens during storage and transmission.
* Implement revocation where necessary.
* Use sender-constrained access tokens, such as DPoP or mutual TLS, when the architecture requires stronger protection against token replay.
* Apply request-level authorization and abuse controls.

# 🗁 JWT Substitution Attack

Token substitution occurs when a valid token issued for one purpose or service is accepted in a different context.

For example:

* An ID token is accepted as an API access token.
* A token issued for one API is accepted by another API.
* A token from an unexpected issuer is accepted.

**Mitigation**

* Validate the `iss` claim.
* Validate the `aud` claim.
* Enforce the expected token type.
* Apply mutually exclusive validation rules for different JWT profiles.
* Follow OAuth and OpenID Connect token-validation requirements.

For OAuth JWT access tokens, RFC 9068 defines a specific access-token profile.

# 🗁 Cross-JWT Confusion

Cross-JWT confusion occurs when a system accepts a JWT intended for one protocol or application purpose in another context.

Examples include:

* Treating an ID token as an access token.
* Treating an access token as an ID token.
* Reusing one token-validation policy across unrelated token types.

These tokens may share the same basic JWT structure but have different security requirements.

**Mitigation**

* Use distinct token types and validation rules.
* Validate the expected audience.
* Validate the expected issuer.
* Enforce required claims for each token profile.
* Use explicit token-type identification.
* Follow RFC 8725 guidance on preventing cross-JWT confusion.

# 🗁 JWT Claim Manipulation

JWT claims contain information used by applications to identify principals and evaluate access permissions.

An application may make unsafe assumptions about claims such as:

```json
{
  "sub": "user-123",
  "role": "admin",
  "permissions": [
    "users:read",
    "users:delete"
  ]
}
```

If a verifier fails to authenticate the token, these claims can be manipulated.

Even with a valid signature, authorization logic can be unsafe if the issuer assigns excessive privileges or the application trusts stale permissions.

**Mitigation**

* Verify the signature.
* Validate claim types and formats.
* Validate issuer and audience.
* Require appropriate claims.
* Keep authorization policies on the server.
* Check permissions for the requested resource and operation.
* Avoid treating arbitrary user-controlled claims as trusted authorization data.

# 🗁 Excessive Token Lifetime

Long-lived access tokens increase the period during which a stolen token can be abused.

Example:

```json
{
  "sub": "user-123",
  "iat": 1796200000,
  "exp": 1827736000
}
```

An excessively long validity period can make token compromise more damaging.

**Mitigation**

* Use short-lived access tokens.
* Use refresh tokens for renewal.
* Implement refresh-token rotation where appropriate.
* Apply absolute session expiration.
* Provide a revocation mechanism for compromised sessions.

# 🗁 Missing Expiration Claim

A JWT without an expiration claim may remain acceptable indefinitely if the application does not impose another validity policy.

This increases the potential impact of token theft.

**Mitigation**

* Require `exp` for access tokens.
* Validate expiration on every protected request.
* Apply maximum token-age policies where appropriate.
* Reject tokens that do not satisfy the expected token profile.

# 🗁 Audience Validation Failure

The `aud` claim identifies the intended recipient of a JWT.

If a resource server does not validate the audience, it may accept a token intended for another service.

Example:

```json
{
  "iss": "https://auth.example.com",
  "aud": "https://payments.example.com",
  "sub": "user-123"
}
```

A token intended for the payments API must not automatically be accepted by an unrelated profile API.

**Mitigation**

* Configure the expected audience for every resource server.
* Validate the `aud` claim.
* Use distinct audience identifiers for separate APIs.
* Avoid shared token-validation configurations that ignore service boundaries.

# 🗁 Issuer Validation Failure

The `iss` claim identifies the token issuer.

If a resource server accepts tokens from arbitrary issuers, an attacker may attempt to introduce a token signed by an unrelated or malicious authority.

**Mitigation**

* Configure trusted issuers explicitly.
* Validate the exact expected issuer identifier.
* Associate signing keys with the correct issuer.
* Avoid trusting arbitrary issuer URLs supplied in tokens.
* Apply separate trust configurations for separate authorization servers.

# 🗁 Key ID Manipulation

The JWT `kid` header identifies a signing key.

An insecure application may use this value directly as a file path, database query, or external resource location.

This can create vulnerabilities involving:

* Path traversal.
* Unsafe key selection.
* Injection into key lookup operations.
* Unauthorized key retrieval.

**Mitigation**

* Treat `kid` as untrusted input.
* Match it against a trusted, configured key set.
* Use safe key lookup mechanisms.
* Reject unknown or ambiguous key identifiers.
* Never interpret `kid` as an arbitrary file path or URL.

# 🗁 Untrusted Key URL Attack

JWT headers may contain parameters such as `jku` and `x5u` that identify key-related resources.

If an application blindly follows these URLs, an attacker may attempt to influence server-side network requests.

This can create server-side request forgery (SSRF) risks.

**Mitigation**

* Use a configured trusted JWKS endpoint.
* Do not fetch arbitrary URLs from JWT headers.
* Restrict outbound network access.
* Validate issuer metadata.
* Apply trusted-domain and endpoint policies.
* Reject unsupported or untrusted key-distribution parameters.

# 🗁 Signing Key Compromise

A signing-key compromise occurs when an attacker obtains access to the private key or shared secret used to sign JWTs.

This can allow the attacker to create tokens that pass signature verification.

Potential sources include:

* Exposed environment variables.
* Leaked configuration files.
* Public repositories.
* Compromised servers.
* Insecure secret-management systems.
* Excessive access privileges.

**Mitigation**

* Store keys in secure key-management infrastructure.
* Restrict signing-key access.
* Rotate compromised keys immediately.
* Maintain a controlled key-rotation process.
* Monitor key usage.
* Separate signing and verification responsibilities where appropriate.
* Avoid distributing private signing keys to resource servers that only need public verification keys.

# 🗁 JWKS Cache and Key Rotation Risks

Resource servers commonly cache public keys retrieved from a JWKS endpoint.

However, incorrect cache management can cause problems when keys are rotated or compromised.

Potential issues include:

* Continuing to trust a revoked or retired key.
* Failing to recognize newly published keys.
* Repeatedly fetching JWKS for unknown `kid` values.
* Accepting keys from an untrusted endpoint.

**Mitigation**

* Use a maintained JWKS resolver.
* Configure appropriate cache lifetimes.
* Refresh trusted JWKS data safely.
* Handle unknown key identifiers carefully.
* Rate-limit or control refresh behavior.
* Support planned key overlap during rotation.
* Remove compromised keys according to incident-response policy.

# 🗁 Refresh Token Theft

Refresh tokens can be more valuable than access tokens because they may allow an attacker to obtain new access tokens repeatedly.

A stolen refresh token may therefore create a long-lived compromise.

**Mitigation**

* Use secure token storage.
* Prefer opaque refresh tokens where appropriate.
* Store refresh-token hashes.
* Rotate refresh tokens after successful use.
* Detect reuse of invalidated refresh tokens.
* Revoke compromised token families.
* Bind refresh tokens to the correct client and authorization grant.

# 🗁 Token Revocation Limitations

A self-contained JWT can often be verified without contacting the authorization server.

This improves scalability but makes immediate revocation more difficult.

For example:

```text
Access Token Issued
        |
        v
User Logs Out
        |
        v
JWT Still Cryptographically Valid
        |
        v
Resource Server Accepts Token
```

If the resource server performs only local signature and claim validation, it may continue accepting the token until expiration.

**Mitigation**

* Keep access tokens short-lived.
* Revoke associated refresh tokens.
* Maintain session or token-revocation state where necessary.
* Use introspection when the access-token architecture supports it.
* Implement account and session invalidation policies.

# 🗁 Information Disclosure Through JWT Payloads

A signed JWT does not automatically encrypt its contents.

Its payload is typically Base64URL-encoded and can be decoded by anyone possessing the token.

Example:

```json
{
  "sub": "user-123",
  "email": "user@example.com",
  "role": "admin"
}
```

Sensitive information should not be placed in an ordinary signed JWT unless its disclosure is acceptable.

**Mitigation**

* Minimize token claims.
* Avoid passwords, secrets, and sensitive personal information.
* Use opaque tokens when claims should remain server-side.
* Use JWE when confidentiality is genuinely required.
* Remember that encryption does not replace signature, issuer, audience, and authorization validation.

# 🗁 Token Leakage Through Logs and URLs

JWTs can accidentally appear in application logs, monitoring systems, analytics platforms, browser history, or proxy records.

For example, transmitting a bearer token through a URL query parameter can expose it through multiple logging and navigation mechanisms.

Avoid:

```http
GET /api/profile?access_token=JWT_VALUE
```

Prefer:

```http
GET /api/profile
Authorization: Bearer JWT_VALUE
```

**Mitigation**

* Use the Authorization header for bearer access tokens.
* Never log complete tokens.
* Redact authentication headers.
* Avoid including tokens in URLs.
* Restrict access to monitoring and logging systems.
* Protect diagnostic and error-reporting pipelines.

# 🗁 JWT Security Testing Checklist

Use this checklist when reviewing a JWT implementation.

**Token Generation**

* [ ] Signing algorithms are explicitly selected.
* [ ] Signing keys have sufficient strength.
* [ ] Private keys and shared secrets are protected.
* [ ] Tokens contain the required claims.
* [ ] Access-token lifetimes follow the security policy.

**Token Verification**

* [ ] Signature verification is mandatory.
* [ ] Algorithms are explicitly allowlisted.
* [ ] Unsecured tokens are rejected.
* [ ] Issuer validation is enforced.
* [ ] Audience validation is enforced.
* [ ] Expiration and not-before claims are validated.
* [ ] Required claims are checked.
* [ ] Token type and profile are validated.

**Token Storage and Transmission**

* [ ] Tokens are transmitted over HTTPS.
* [ ] Tokens are not exposed in URLs.
* [ ] Tokens are not written to application logs.
* [ ] Browser storage follows the application's threat model.
* [ ] Refresh tokens receive stronger protection.
* [ ] Cookie-based authentication has appropriate CSRF defenses.

**Lifecycle Management**

* [ ] Access tokens have limited lifetimes.
* [ ] Refresh tokens are rotated where appropriate.
* [ ] Refresh-token reuse is detected where supported.
* [ ] Logout invalidates relevant session credentials.
* [ ] Compromised keys can be rotated.
* [ ] Revocation requirements are documented.

# 🗁 JWT Security Best Practices

* Follow RFC 8725 JWT Best Current Practices.
* Use maintained cryptographic libraries.
* Require signature verification.
* Configure explicit algorithm allowlists.
* Validate issuer, audience, and time-based claims.
* Prevent cross-JWT confusion.
* Protect signing keys.
* Use trusted JWKS sources.
* Avoid untrusted key URLs.
* Keep access tokens short-lived.
* Protect refresh tokens and implement rotation.
* Use secure storage and HTTPS.
* Implement appropriate XSS and CSRF protections.
* Keep token payloads free of unnecessary sensitive information.
* Separate authentication from authorization.
* Monitor suspicious authentication activity.

# 🗁 Key Takeaways

* JWT is a token format, not a complete security system.
* Incorrect algorithm handling can enable token forgery.
* Decoding a JWT does not establish trust.
* Signature verification must be combined with claim validation.
* Token theft can lead to unauthorized access.
* XSS and CSRF create different token-related risks.
* Audience and issuer validation prevent token substitution.
* Signing-key compromise can undermine the entire trust model.
* JWT expiration does not automatically provide immediate revocation.
* Secure token storage, rotation, and lifecycle management are essential.

# 🗁 References

* [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
* [RFC 7515 — JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515)
* [RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
* [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
* [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
* [OWASP Cross Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
