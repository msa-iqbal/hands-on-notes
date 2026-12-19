# OAuth 2.0 Security Best Practices

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources without directly handling a user's credentials.

Its security depends on correctly implementing authorization flows, protecting tokens, validating protocol messages, securing client applications, and enforcing access control at resource servers.

The current OAuth 2.0 security best-current-practice guidance is **RFC 9700 — Best Current Practice for OAuth 2.0 Security**, published in January 2025.

This document covers practical security requirements for implementing and operating OAuth 2.0 and OpenID Connect (OIDC) systems.

# 🗁 Security Objectives

A secure OAuth 2.0 implementation should protect:

* **Authorization integrity:** Prevent unauthorized applications from obtaining authorization.
* **Token confidentiality:** Prevent access and refresh tokens from being exposed.
* **Token integrity:** Ensure tokens cannot be modified or forged.
* **Client identity:** Authenticate confidential clients appropriately.
* **Resource protection:** Ensure tokens grant access only to intended resources.
* **User privacy:** Limit access to necessary user information.
* **Session security:** Protect authorization and authentication sessions.
* **Protocol integrity:** Prevent authorization-code injection, replay, interception, and related attacks.

# 🗁 OAuth 2.0 Security Architecture

A secure deployment involves several independently protected components.

```mermaid
flowchart TD
    U[Resource Owner] --> C[Client Application]
    C -->|Authorization Request| AS[Authorization Server]
    AS -->|Authorization Code| C
    C -->|Code + PKCE Verifier| AS
    AS -->|Access Token| C
    C -->|Access Token| RS[Resource Server]
    RS -->|Validate Token and Permissions| D[(Protected Resources)]

    AS -->|JWKS / Introspection| RS
    AS -->|Security Events| L[Monitoring and Audit]
    RS -->|Security Events| L
```

Each component must enforce its own security responsibilities. A correctly issued token does not eliminate the need for resource-server authorization checks.

# 🗁 Use Authorization Code Flow with PKCE

For interactive applications, use the **OAuth 2.0 Authorization Code Flow with PKCE**.

PKCE protects authorization codes against interception and unauthorized redemption. It is recommended for both public and confidential clients.

Use:

* Authorization Code grant.
* PKCE with the `S256` challenge method.
* HTTPS for all OAuth endpoints.
* A cryptographically secure random `code_verifier`.
* A unique `state` value for each authorization request.
* Strict redirect URI validation.

Avoid the `plain` PKCE challenge method when `S256` is supported.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant AS as Authorization Server

    C->>C: Generate code_verifier
    C->>C: Calculate S256 code_challenge
    C->>AS: Authorization Request + state + challenge
    AS->>U: Authenticate and request consent
    U->>AS: Approve
    AS->>C: Authorization Code + state
    C->>C: Validate state
    C->>AS: Code + code_verifier
    AS->>AS: Verify PKCE challenge
    AS->>C: Access Token
```

Example PKCE generation in Node.js:

```typescript
import { createHash, randomBytes } from "node:crypto";

function base64Url(buffer: Buffer): string {
  return buffer
    .toString("base64")
    .replace(/=/g, "")
    .replace(/\+/g, "-")
    .replace(/\//g, "_");
}

const codeVerifier = base64Url(randomBytes(32));

const codeChallenge = base64Url(
  createHash("sha256")
    .update(codeVerifier)
    .digest()
);

console.log({
  codeVerifier,
  codeChallenge,
  method: "S256"
});
```

Keep the verifier associated with the original authorization transaction. Do not expose it in URLs, logs, or unrelated client storage.

# 🗁 Avoid Deprecated and Insecure Grants

Do not use the following grants for new applications:

**Implicit Grant**

The Implicit Grant exposes access tokens through the browser authorization response. It lacks the authorization-code exchange protections available in modern flows.

**Resource Owner Password Credentials Grant**

This grant requires the client to collect the user's password directly. It increases credential exposure and is incompatible with many modern authentication mechanisms.

Use Authorization Code with PKCE for interactive authorization instead.

The Client Credentials Grant remains appropriate for machine-to-machine access when the client acts on its own behalf rather than accessing resources under a user's delegated authorization.

# 🗁 Validate State and Nonce Correctly

`state` and `nonce` serve different purposes.

| Parameter | Protocol | Security purpose |
|---|---|---|
| `state` | OAuth 2.0 | Correlates authorization requests and responses and helps prevent CSRF and response injection |
| `nonce` | OpenID Connect | Binds an ID token to an authentication request and helps detect replay |

Generate unpredictable values for both.

For `state`:

* Generate a unique value for each authorization transaction.
* Store it securely until the callback is processed.
* Compare the returned value with the original value.
* Reject missing, mismatched, expired, or previously consumed values.

For OIDC `nonce`:

* Generate a unique value for the authentication request.
* Associate it with the request.
* Validate the returned ID token's `nonce` claim.
* Reject a mismatch.

Do not treat `state` and `nonce` as interchangeable.

# 🗁 Enforce Strict Redirect URI Validation

Redirect URI validation is one of the most important OAuth security controls.

The authorization server should:

* Register approved redirect URIs for each client.
* Require exact matching against registered URIs, subject to the protocol's applicable URI comparison rules.
* Reject arbitrary redirect destinations.
* Avoid wildcard redirect URI matching.
* Disallow untrusted open redirects in the callback chain.
* Require HTTPS for production redirect URIs, with narrowly defined exceptions for native application loopback redirects.
* Avoid allowing user-controlled redirect URI parameters.

An insecure redirect configuration can expose authorization codes or tokens to an attacker-controlled destination.

# 🗁 Protect Authorization Codes

Authorization codes are temporary credentials used to obtain tokens.

Protect them by ensuring they are:

* Short-lived.
* Single-use.
* Bound to the intended client.
* Bound to the redirect URI used in the authorization request.
* Protected by PKCE where applicable.
* Transmitted only over HTTPS.
* Never exposed in application logs or analytics.

The token endpoint must reject an authorization code that has already been redeemed.

The client must also validate the authorization response before attempting redemption.

# 🗁 Prevent Authorization Server Mix-Up Attacks

Authorization server mix-up attacks can occur when a client interacts with multiple authorization servers and incorrectly associates a response with the wrong issuer.

Mitigations include:

* Identify the expected authorization server for each authorization transaction.
* Validate the authorization server issuer.
* Use the authorization response `iss` parameter when supported.
* Use distinct redirect URIs for different authorization servers where appropriate.
* Bind authorization requests and responses to their intended issuer.
* Reject responses associated with an unexpected issuer.

Do not assume that every authorization response came from the expected authorization server simply because it reached the registered callback.

# 🗁 Protect Access Tokens

Access tokens are credentials that authorize access to protected resources.

Apply the following controls:

* Always transmit tokens over HTTPS.
* Keep token lifetimes appropriate for the sensitivity of the resource.
* Use audience restriction so tokens are accepted only by intended resource servers.
* Grant only the scopes required by the application.
* Avoid placing tokens in URLs or query strings.
* Never expose tokens in browser console output, logs, analytics, or error reports.
* Avoid storing tokens in insecure browser storage.
* Revoke compromised tokens when possible.
* Use sender-constrained tokens when the environment and authorization server support them.

An access token may be opaque or structured as a JWT. Never assume that every OAuth access token is a JWT.

# 🗁 Apply Audience Restriction

An access token should be intended for a specific resource server or resource audience.

Audience restriction limits the damage if a token is accidentally exposed.

For JWT access tokens, the resource server should validate the `aud` claim against its own expected identifier.

For opaque tokens, use the authorization server's documented validation mechanism, such as token introspection.

Do not accept a token merely because it is validly signed or successfully introspected. It must also be intended for the receiving resource server.

# 🗁 Use Least-Privilege Scopes

Scopes should represent the minimum permissions required by an application.

For example:

```text
profile:read
orders:read
orders:write
payments:read
```

An application that only displays order information should not receive payment modification permissions.

Recommended practices:

* Define scopes around meaningful permissions.
* Avoid overly broad scopes.
* Validate scopes at the resource server.
* Limit requested scopes to actual application requirements.
* Reassess permissions when application functionality changes.
* Avoid treating a scope as proof of ownership of a particular resource.

Scopes do not replace object-level authorization.

For example, `orders:read` may allow reading orders generally, but the resource server must still verify that the requested order belongs to the authenticated user or is otherwise accessible to that principal.

# 🗁 Use Sender-Constrained Tokens

Bearer tokens can be used by whoever possesses them. If stolen, they may be replayed by an attacker until they expire or are revoked.

Sender-constrained tokens help bind token usage to a cryptographic key or client identity.

Two important mechanisms are:

**Mutual TLS (mTLS)**

Defined in RFC 8705, mTLS can bind access tokens to a client certificate. The resource server verifies that the presented certificate corresponds to the token's confirmation information.

**Demonstrating Proof of Possession (DPoP)**

Defined in RFC 9449, DPoP binds token usage to a public/private key pair. The client presents a signed proof with requests, allowing the resource server to verify possession of the corresponding private key.

Use sender-constrained tokens where supported and justified by the application's security requirements.

# 🗁 Protect Refresh Tokens

Refresh tokens can obtain new access tokens, making them highly sensitive credentials.

Recommended controls:

* Use refresh-token rotation where supported.
* Detect reuse of previously consumed refresh tokens.
* Revoke the affected token family or authorization grant when reuse is detected, according to the provider's policy.
* Set appropriate expiration and inactivity limits.
* Store refresh tokens securely.
* Bind refresh tokens to the intended client.
* Use sender-constrained refresh tokens for public clients where supported.
* Revoke refresh tokens when users disconnect applications or administrators terminate access.
* Implement concurrency control to prevent parallel refresh operations from causing accidental reuse detection.

A typical rotation lifecycle:

```mermaid
flowchart TD
    A[Client Holds Refresh Token R1] --> B[Submit R1]
    B --> C[Authorization Server Validates R1]
    C --> D[Issue Access Token and R2]
    D --> E[Invalidate R1]
    E --> F[Client Stores R2]
    F --> G{R1 Presented Again?}
    G -->|Yes| H[Detect Reuse]
    H --> I[Revoke Affected Token Family or Grant]
    G -->|No| J[Continue Normal Operation]
```

Refresh-token rotation is a strong security measure, but its implementation must follow the authorization server's documented behavior and account for concurrent requests.

# 🗁 Authenticate Confidential Clients

Confidential clients can securely maintain credentials in a protected server environment.

Use appropriate client authentication methods, such as:

* `client_secret_basic`
* `client_secret_post`, only where necessary and supported
* `private_key_jwt`
* Mutual TLS client authentication

Prefer asymmetric client authentication when it fits the deployment and provider capabilities.

Security requirements:

* Never embed client secrets in browser applications.
* Never embed confidential client secrets in mobile application packages.
* Store secrets in a dedicated secret manager.
* Rotate credentials periodically and after suspected compromise.
* Use separate credentials for development, staging, and production.
* Restrict credential access to the required services.
* Monitor failed client authentication attempts.

A client secret included in JavaScript or a downloadable application package must be considered public.

# 🗁 Secure Client Credentials Grant

Use Client Credentials only when a machine client needs access to resources on its own behalf.

Security requirements:

* Authenticate the client at the token endpoint.
* Use narrowly scoped permissions.
* Restrict token audiences.
* Store client credentials securely.
* Use short-lived access tokens where appropriate.
* Avoid sharing one client identity among unrelated services.
* Rotate credentials and monitor their use.

Do not use Client Credentials as a substitute for user-delegated authorization.

# 🗁 Validate OpenID Connect ID Tokens

OAuth 2.0 provides authorization, while OpenID Connect adds an authentication layer.

An ID token communicates authentication information about an end user. It is not interchangeable with an OAuth access token.

Validate at least:

* Signature using trusted issuer keys.
* Issuer (`iss`).
* Audience (`aud`).
* Expiration (`exp`).
* Issued-at time (`iat`), where required by the implementation.
* Nonce, when one was included in the authentication request.
* Authorized party (`azp`), when applicable.
* Required algorithm and token profile constraints.

Additional requirements:

* Reject tokens signed with unexpected algorithms.
* Obtain signing keys from the trusted issuer's JWKS endpoint.
* Handle key rotation safely.
* Ensure the UserInfo endpoint's `sub` matches the ID token's `sub`.
* Never accept an access token as an ID token.
* Do not treat a decoded JWT as validated.

# 🗁 Validate JWT Access Tokens Properly

When an authorization server issues JWT access tokens, resource servers must validate them according to the documented token profile.

A secure validation process should include:

1. Parse the token using a maintained JWT library.
2. Select trusted verification keys from the expected issuer's key set.
3. Verify the cryptographic signature.
4. Enforce an explicit algorithm allowlist.
5. Validate the issuer.
6. Validate the audience.
7. Check expiration and applicable time claims.
8. Validate required claims and token type.
9. Enforce scopes and application-specific authorization rules.

Never trust token header values to determine an unrestricted verification algorithm or an arbitrary key location.

If tokens are opaque, use introspection or the provider's documented validation mechanism instead.

# 🗁 Protect Browser-Based Applications

Browser applications have additional exposure because their execution environment is accessible to users and vulnerable to browser-based attacks.

Apply these practices:

* Use Authorization Code with PKCE.
* Avoid embedding client secrets in JavaScript.
* Prefer a Backend for Frontend (BFF) architecture when appropriate.
* Keep access and refresh tokens out of URLs.
* Minimize token exposure to browser JavaScript.
* Protect authentication cookies with `HttpOnly`, `Secure`, and appropriate `SameSite` attributes.
* Apply CSRF protection to cookie-authenticated endpoints.
* Use a restrictive Content Security Policy.
* Prevent cross-site scripting through input validation and output encoding.
* Avoid storing long-lived credentials in `localStorage`.

A BFF architecture can keep OAuth tokens on the server and expose only a secure application session to the browser.

```mermaid
flowchart TD
    B[Browser] -->|Secure Session Cookie| F[BFF Server]
    F -->|OAuth Authorization Code + PKCE| AS[Authorization Server]
    AS -->|Access and Refresh Tokens| F
    F -->|Access Token| RS[Resource Server]
    RS --> F
    F -->|Application Response| B
```

The BFF reduces direct token exposure to browser JavaScript but does not eliminate XSS, CSRF, or session-security requirements.

# 🗁 Understand CORS and CSRF

CORS is a browser mechanism that controls cross-origin access to responses. It is not an authorization mechanism.

Do not assume that enabling CORS protects an API from unauthorized requests.

For cookie-based authentication:

* Use CSRF tokens where appropriate.
* Set suitable `SameSite` cookie attributes.
* Validate request origins for sensitive operations.
* Avoid state-changing GET endpoints.
* Protect OAuth authorization endpoints against request forgery.
* Validate `state` in the authorization callback.

For token-based API authentication, validate the token and permissions independently of CORS.

# 🗁 Secure Device Authorization Grant

When using the Device Authorization Grant, follow RFC 8628 and applicable OAuth security guidance.

Important controls include:

* Generate sufficiently unpredictable device and user codes.
* Use short-lived device authorization codes.
* Apply rate limiting to user-code verification.
* Enforce the polling interval.
* Return appropriate errors when clients poll too frequently.
* Prevent device-code and user-code disclosure through logs or analytics.
* Display the correct authorization server verification URI.
* Help users recognize legitimate authorization requests and avoid phishing.
* Expire pending device authorization transactions.

Device codes are sensitive credentials and must be protected throughout the authorization process.

# 🗁 Prevent Common OAuth Attacks

| Attack | Security impact | Mitigation |
|---|---|---|
| Authorization code interception | Unauthorized code redemption | PKCE with `S256`, HTTPS |
| Authorization code injection | Attacker-controlled authorization response | PKCE, `state`, strict transaction binding |
| Redirect URI manipulation | Code or token leakage | Exact redirect URI validation |
| Open redirect abuse | Credentials forwarded to an attacker | Remove or restrict open redirects |
| CSRF | Unauthorized authorization or account actions | Validate `state`, CSRF defenses |
| Authorization server mix-up | Response processed under the wrong issuer | Issuer identification and validation |
| Access token theft | Unauthorized resource access | Secure storage, TLS, short lifetimes, sender constraints |
| Refresh token reuse | Persistent unauthorized access | Rotation and reuse detection |
| Scope escalation | Excessive permissions | Least privilege and server-side enforcement |
| JWT algorithm confusion | Forged or improperly accepted tokens | Explicit algorithm allowlist and trusted keys |
| XSS | Theft or misuse of browser-accessible credentials | CSP, output encoding, reduced token exposure |
| Token replay | Reuse of a stolen bearer token | Sender-constrained tokens and short lifetimes |

# 🗁 Secure Token Storage

Token storage must reflect the client application's threat model.

| Application type | Recommended approach |
|---|---|
| Traditional server-side application | Protected server-side session storage |
| Browser application | Prefer BFF with secure session cookies |
| Native mobile application | Platform-provided secure storage |
| Machine-to-machine service | Secret manager or protected service storage |
| Distributed backend | Dedicated secret-management infrastructure |

Avoid:

* Plain-text token files.
* Tokens in source control.
* Tokens in browser URLs.
* Long-lived tokens in `localStorage`.
* Unencrypted application backups containing credentials.
* Shared storage between unrelated applications.

# 🗁 Secure Logging and Monitoring

OAuth security monitoring should detect suspicious authorization and token activity without exposing credentials.

Never log:

* Access tokens.
* Refresh tokens.
* Authorization codes.
* PKCE verifiers.
* Client secrets.
* Private keys.
* Client assertions.
* Device authorization codes.

Useful security events include:

* Failed client authentication.
* Invalid redirect URI attempts.
* Invalid state or nonce values.
* Rejected authorization codes.
* Refresh-token reuse detection.
* Token introspection failures.
* Unexpected issuer or audience.
* Excessive authorization failures.
* Unusual scope requests.
* Repeated access attempts against restricted resources.

Use correlation identifiers to connect events across authorization and resource servers without recording sensitive credentials.

Protect logs against unauthorized access and tampering, and define appropriate retention periods.

# 🗁 Manage Cryptographic Keys Securely

OAuth and OIDC deployments frequently depend on cryptographic keys for token signing, client authentication, and sender-constrained tokens.

Apply these practices:

* Generate keys using cryptographically secure mechanisms.
* Store private keys in protected key-management infrastructure.
* Publish only intended public keys through JWKS.
* Rotate signing keys according to a defined schedule.
* Maintain a controlled overlap period during key rotation.
* Remove retired keys only when no longer needed for valid tokens.
* Monitor unexpected key changes.
* Restrict access to signing operations.
* Never commit private keys to source control.

Clients and resource servers should use trusted issuer metadata and JWKS endpoints rather than accepting arbitrary keys supplied by tokens.

# 🗁 Use HTTPS Everywhere

TLS protects credentials and protocol messages while they travel across networks.

Use HTTPS for:

* Authorization endpoints.
* Token endpoints.
* Redirect URIs in production.
* Resource server APIs.
* Introspection endpoints.
* Revocation endpoints.
* JWKS and discovery endpoints.
* UserInfo endpoints.

Additional practices:

* Use modern TLS configurations.
* Validate certificates correctly.
* Disable insecure transport protocols.
* Avoid mixed-content requests.
* Configure HSTS for applicable web services.
* Do not disable certificate validation in production.
* Synchronize system clocks to support token time validation.

# 🗁 Secure Authorization Server Configuration

Authorization servers should enforce secure defaults.

Recommended configuration:

* Register clients explicitly.
* Classify public and confidential clients correctly.
* Require PKCE for authorization-code clients.
* Support `S256`.
* Enforce exact redirect URI matching.
* Disable insecure legacy grants.
* Require appropriate client authentication.
* Restrict scopes and audiences.
* Issue short-lived authorization codes.
* Protect token endpoints against brute-force attempts.
* Implement token revocation and introspection where applicable.
* Support refresh-token rotation and reuse detection.
* Maintain secure signing-key rotation.
* Publish accurate issuer metadata.
* Record security-relevant events.

# 🗁 Secure Resource Server Configuration

Resource servers must not blindly trust token possession.

For each protected request:

1. Extract the token from the expected authorization mechanism.
2. Validate the token through the configured validation mechanism.
3. Check issuer and audience.
4. Check expiration and applicable claims.
5. Validate scopes or permissions.
6. Apply object-level authorization.
7. Perform the requested operation only when all checks succeed.

Example Express middleware for an application that has already validated the access token through a trusted authentication layer:

```typescript
import type {
  Request,
  Response,
  NextFunction
} from "express";

interface AuthenticatedRequest extends Request {
  auth?: {
    sub: string;
    scope: string[];
    aud: string[];
  };
}

function requireScope(requiredScope: string) {
  return (
    req: AuthenticatedRequest,
    res: Response,
    next: NextFunction
  ) => {
    const scopes = req.auth?.scope ?? [];

    if (!scopes.includes(requiredScope)) {
      return res.status(403).json({
        error: "insufficient_scope"
      });
    }

    next();
  };
}
```

This middleware assumes that a preceding trusted middleware has already performed complete token validation. It must not be used as a replacement for signature, issuer, audience, and expiration validation.

Object-level authorization must still be enforced inside the relevant service or data-access layer.

# 🗁 Use Maintained OAuth and OIDC Libraries

Implementing OAuth and OIDC manually introduces unnecessary security risks.

Prefer established libraries that support:

* Authorization Code with PKCE.
* Client authentication.
* Token validation.
* Issuer and audience verification.
* JWKS retrieval and key rotation.
* OIDC nonce validation.
* Token refresh and revocation.
* Secure error handling.
* Current protocol recommendations.

Evaluate libraries for maintenance activity, security history, standards compliance, and compatibility with the authorization provider.

Do not assume that a library is secure merely because it implements the protocol.

# 🗁 Testing OAuth Security

Test both normal protocol behavior and malicious or malformed requests.

**Authorization Flow Tests**

* Verify that PKCE is required.
* Verify that `S256` works correctly.
* Reject missing or invalid `state`.
* Reject invalid redirect URIs.
* Reject expired authorization codes.
* Reject previously redeemed authorization codes.
* Reject incorrect PKCE verifiers.
* Validate issuer identification.

**Token Validation Tests**

* Reject invalid signatures.
* Reject unexpected algorithms.
* Reject expired tokens.
* Reject incorrect issuers.
* Reject incorrect audiences.
* Reject malformed tokens.
* Reject insufficient scopes.
* Reject invalid OIDC nonce values.

**Refresh Token Tests**

* Verify rotation behavior.
* Verify reuse detection.
* Verify expiration.
* Verify revocation.
* Test concurrent refresh requests.
* Verify that revoked credentials cannot obtain new access tokens.

**Application Security Tests**

* Test CSRF defenses.
* Test XSS protections.
* Test redirect handling.
* Test object-level authorization.
* Verify that tokens are not exposed in logs.
* Verify secure cookie attributes.
* Test CORS configuration independently of authorization.

# 🗁 Production Deployment Checklist

**Authorization Server**

* [ ] Require Authorization Code with PKCE for interactive clients.
* [ ] Enforce PKCE `S256`.
* [ ] Reject insecure legacy grants for new deployments.
* [ ] Validate redirect URIs strictly.
* [ ] Configure appropriate client authentication.
* [ ] Limit scopes and audiences.
* [ ] Use short-lived authorization codes.
* [ ] Implement refresh-token protection.
* [ ] Configure revocation and introspection where needed.
* [ ] Secure signing keys and JWKS rotation.

**Client Application**

* [ ] Generate unpredictable `state` values.
* [ ] Validate authorization responses.
* [ ] Generate and securely store PKCE verifiers.
* [ ] Use OIDC `nonce` when applicable.
* [ ] Never expose client secrets in public clients.
* [ ] Protect access and refresh tokens.
* [ ] Avoid credentials in URLs and logs.
* [ ] Use secure session management.
* [ ] Handle token refresh and revocation safely.

**Resource Server**

* [ ] Validate every access token.
* [ ] Verify issuer and audience.
* [ ] Validate expiration and required claims.
* [ ] Enforce scopes and permissions.
* [ ] Apply object-level authorization.
* [ ] Use TLS.
* [ ] Support token revocation or appropriate expiration strategies.
* [ ] Monitor suspicious requests.

**Operations and Monitoring**

* [ ] Maintain OAuth and OIDC libraries.
* [ ] Rotate secrets and keys.
* [ ] Monitor authentication failures.
* [ ] Detect refresh-token reuse.
* [ ] Protect audit logs.
* [ ] Test security controls regularly.
* [ ] Maintain an incident-response process.
* [ ] Review authorization-server configuration periodically.

# 🗁 OAuth 2.0 Security Best-Practice Summary

| Area | Recommended practice |
|---|---|
| Interactive authorization | Authorization Code with PKCE |
| PKCE | Use `S256` |
| Legacy grants | Avoid Implicit and Password grants |
| Redirect URIs | Exact matching |
| CSRF protection | Validate `state` |
| OIDC replay protection | Validate `nonce` |
| Authorization codes | Short-lived and single-use |
| Access tokens | Audience restriction and least privilege |
| Refresh tokens | Rotation and reuse detection |
| Token validation | Verify issuer, audience, signature, and expiration |
| Client authentication | Strong authentication for confidential clients |
| Browser applications | Prefer BFF where appropriate |
| Token transmission | HTTPS |
| Token storage | Protected storage |
| Resource authorization | Scope and object-level checks |
| Cryptographic keys | Secure storage and rotation |
| Monitoring | Security-event logging without credential exposure |

# 🗁 Key Takeaways

* OAuth 2.0 is an authorization framework, while OpenID Connect provides an authentication layer.
* Authorization Code with PKCE is the preferred interactive flow.
* PKCE protects authorization-code redemption but does not eliminate XSS, token theft, or compromised-client risks.
* `state` and OIDC `nonce` serve different security purposes.
* Redirect URI validation must be strict.
* Access tokens must be restricted to intended audiences and permissions.
* JWTs must be fully validated; decoding alone is not validation.
* Refresh tokens require strong storage, rotation, and reuse detection strategies.
* Resource servers must enforce authorization independently.
* TLS, secure key management, logging, and continuous testing are essential.
* Use maintained OAuth/OIDC libraries and follow current security guidance.

# 🗁 References

* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636)
* [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
* [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)
* [RFC 8628 — OAuth 2.0 Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628)
* [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705)
* [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
