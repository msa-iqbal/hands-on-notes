# OAuth 2.0 Refresh Tokens

A **Refresh Token** is a credential issued by an OAuth 2.0 authorization server that allows a client to obtain a new access token without requiring the resource owner to repeat the authorization process.

Access tokens are generally short-lived. When an access token expires, the client can use a valid refresh token to request another access token.

Refresh tokens are particularly useful for applications that need to maintain authorized access over an extended period.

Typical use cases include:

* Web applications maintaining user sessions.
* Mobile applications accessing APIs over time.
* Desktop applications maintaining delegated authorization.
* Applications performing background API operations.
* Integrations that need renewed access without repeated user interaction.

# 🗁 Access Token vs Refresh Token

Both tokens are credentials, but they serve different purposes.

| Characteristic | Access Token | Refresh Token |
|---|---|---|
| Purpose | Access protected resources | Obtain new access tokens |
| Sent to | Resource server | Authorization server |
| Lifetime | Usually short-lived | Usually longer-lived |
| Usage | API requests | Token endpoint requests |
| Sensitivity | High | Very high |
| Scope | Authorizes resource access | Authorizes token renewal according to the grant |
| Exposure | Must be protected | Requires especially strong protection |

An access token should never be used as a refresh token, and a refresh token should never be sent to an ordinary resource server.

# 🗁 Why Refresh Tokens Are Needed

Without refresh tokens, an application may need to send the user through the authorization process whenever an access token expires.

This can create a poor user experience.

Refresh tokens allow the client to obtain new access tokens while preserving the existing authorization grant, subject to the authorization server's policies.

```mermaid
flowchart TD
    A[User authorizes application] --> B[Authorization server issues tokens]
    B --> C[Client stores tokens securely]
    C --> D[Client calls protected API]
    D --> E{Access token expired?}
    E -->|No| F[Continue API operations]
    F --> D
    E -->|Yes| G[Submit refresh token]
    G --> H[Authorization server validates refresh token]
    H --> I{Valid and authorized?}
    I -->|Yes| J[Issue new access token]
    J --> C
    I -->|No| K[Require reauthorization]
```

# 🗁 How Refresh Tokens Work

The general lifecycle is:

1. The client obtains authorization through an OAuth flow.
2. The authorization server issues an access token and, when permitted, a refresh token.
3. The client uses the access token to access protected resources.
4. The access token expires.
5. The client sends the refresh token to the token endpoint.
6. The authorization server validates the refresh token and associated authorization grant.
7. The authorization server issues a new access token and may issue a replacement refresh token.
8. The client securely stores the new token values.

The authorization server may reject the refresh request if the token has expired, been revoked, or is no longer valid under its policy.

# 🗁 Initial Token Response

A successful authorization response may include a refresh token.

Example:

```json
{
  "access_token": "ACCESS_TOKEN_VALUE",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "REFRESH_TOKEN_VALUE",
  "scope": "profile orders.read"
}
```

Not every OAuth grant or authorization-server configuration issues refresh tokens.

The client must follow the provider's documented behavior instead of assuming one will always be present.

# 🗁 Refresh Token Request

When the access token expires, the client sends a refresh request to the authorization server.

Example:

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
refresh_token=REFRESH_TOKEN_VALUE&
client_id=web-client
```

For confidential clients, the client must also authenticate using its registered authentication method.

The refresh token is sent only to the authorization server's token endpoint over HTTPS.

# 🗁 Refresh Token Response

The authorization server may issue a new access token and a replacement refresh token.

Example:

```json
{
  "access_token": "NEW_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "NEW_REFRESH_TOKEN",
  "scope": "profile orders.read"
}
```

If a replacement refresh token is returned, the client must replace the old token with the new one.

The previous refresh token may become invalid immediately.

If no replacement refresh token is returned, the client should follow the authorization server's documented rotation and lifecycle policy rather than assuming the old token has been revoked.

# 🗁 Refresh Token Rotation

**Refresh Token Rotation** is a security mechanism in which the authorization server issues a new refresh token each time the current one is successfully used.

The previously used token is invalidated.

Example:

```mermaid
flowchart TD
    A[Initial Refresh Token RT1] --> B[Client submits RT1]
    B --> C[Authorization Server validates RT1]
    C --> D[Issue Access Token AT2]
    D --> E[Issue Refresh Token RT2]
    E --> F[Invalidate RT1]
    F --> G[Client stores RT2]
    G --> H[Next refresh uses RT2]
```

Rotation reduces the useful lifetime of a stolen refresh token.

If an attacker obtains an old token after it has already been used, the authorization server can reject it.

# 🗁 Refresh Token Reuse Detection

Refresh token rotation can be combined with reuse detection.

Suppose a refresh token has already been exchanged:

```text
RT1 → AT2 + RT2
```

Later, the authorization server receives another request using `RT1`.

This may indicate that an attacker has obtained an older token.

The authorization server can detect this reuse and revoke the affected token family or authorization grant according to its security policy.

```mermaid
sequenceDiagram
    participant C as Legitimate Client
    participant AS as Authorization Server
    participant A as Attacker

    C->>AS: Exchange RT1
    AS-->>C: AT2 and RT2
    Note over AS: RT1 becomes invalid
    A->>AS: Replay stolen RT1
    AS->>AS: Detect refresh token reuse
    AS->>AS: Revoke affected token family or grant
    AS-->>A: Reject request
```

The client may need to reauthenticate and obtain a new authorization grant after such a security event.

# 🗁 Refresh Token Families

A refresh token family represents a sequence of refresh tokens associated with the same authorization grant.

Example:

```text
RT1 → RT2 → RT3 → RT4
```

Each successful rotation replaces the previous token.

The authorization server can maintain relationships between these tokens to detect reuse and revoke related credentials.

This is useful for limiting the impact of refresh token theft.

# 🗁 Refresh Token Expiration

Refresh tokens should have a defined lifetime.

Common expiration policies include:

**Absolute Expiration**

The refresh token expires after a fixed period, regardless of activity.

Example:

```text
Issued: 2026-12-01
Absolute expiry: 2027-03-01
```

**Inactivity Expiration**

The refresh token expires after a defined period without successful use.

Example:

```text
Last used: 2026-12-01
Inactivity timeout: 30 days
```

**Authorization Grant Expiration**

The refresh token becomes invalid when the underlying authorization grant expires or is revoked.

A robust implementation may combine these policies.

# 🗁 Refresh Token Revocation

A refresh token may become invalid for several reasons:

* User revokes application consent.
* Administrator revokes the authorization grant.
* Token reaches its expiration time.
* Security monitoring detects suspicious activity.
* The user changes account security settings.
* The authorization server detects refresh token reuse.
* The associated client is disabled or compromised.

OAuth defines a token revocation endpoint through RFC 7009.

Example:

```http
POST /revoke HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

token=REFRESH_TOKEN_VALUE&
token_type_hint=refresh_token
```

The authorization server may require client authentication for this request.

Revocation behavior should be understood carefully: invalidating a refresh token does not necessarily invalidate every already-issued access token immediately. Access-token revocation depends on the token format and resource-server validation strategy.

# 🗁 Secure Refresh Token Storage

Refresh tokens are high-value credentials because they can be used to obtain new access tokens.

Storage must be designed according to the client architecture.

**Browser-Based Applications**

For applications using a backend-for-frontend (BFF) architecture:

* Keep refresh tokens on the server side.
* Store browser session identifiers in appropriately protected cookies.
* Use `HttpOnly`, `Secure`, and suitable `SameSite` cookie settings.
* Protect state-changing requests against CSRF.
* Avoid exposing refresh tokens to browser JavaScript.

If a browser-based public client handles refresh tokens directly, it needs an explicit threat model and protections against XSS and token theft.

**Mobile Applications**

* Use operating-system-provided secure storage.
* Prefer Keychain on Apple platforms and Keystore-backed storage on Android.
* Avoid plain-text databases and ordinary preference files.
* Protect tokens from accidental logging and backups where appropriate.
* Use refresh token rotation or sender-constrained refresh tokens according to the authorization-server policy.

**Backend Applications**

* Store refresh tokens in protected server-side storage.
* Restrict database and service access.
* Encrypt tokens at rest when appropriate.
* Consider storing token hashes on the authorization server so raw refresh tokens are not recoverable from a database leak.
* Never expose refresh tokens through browser responses or application logs.

# 🗁 Refresh Token Hashing on the Authorization Server

An authorization server should avoid storing raw refresh tokens in a database when a secure verification design is practical.

A common approach is:

1. Generate a cryptographically random refresh token.
2. Return the raw token to the client over HTTPS.
3. Store a cryptographic hash of the token on the authorization server.
4. Hash a presented token during refresh.
5. Compare the calculated hash with the stored value.
6. Continue only if the token is valid and active.

Conceptual database record:

```json
{
  "token_hash": "HASHED_REFRESH_TOKEN",
  "client_id": "web-client",
  "user_id": "user-123",
  "grant_id": "grant-456",
  "expires_at": "2027-03-01T00:00:00Z",
  "revoked_at": null
}
```

A keyed hash such as HMAC can be used when the implementation requires additional protection against offline verification attacks. The key must be stored separately from the database.

# 🗁 Refresh Tokens and Public Clients

Public clients cannot protect a static client secret.

For public clients, current OAuth security guidance emphasizes protection against refresh token replay.

Two important approaches are:

**Refresh Token Rotation**

The authorization server issues a new refresh token for each successful use and invalidates the previous one. Reuse can trigger revocation of the affected token family.

**Sender-Constrained Refresh Tokens**

The authorization server binds the refresh token to a cryptographic key controlled by the client.

A stolen token alone is insufficient because the attacker also needs the corresponding proof of possession.

Examples of sender-constraining mechanisms include:

* Demonstration of Proof of Possession (DPoP).
* Mutual TLS certificate-bound tokens.

The authorization server must support the selected mechanism, and the client must implement it correctly.

# 🗁 Refresh Token Race Conditions

Concurrent refresh requests can create problems when rotation is enabled.

Consider two application requests attempting to refresh the same token simultaneously:

```text
Request A submits RT1
Request B submits RT1
```

The authorization server may process Request A first:

```text
RT1 → AT2 + RT2
```

Request B then submits the already-used RT1.

The authorization server may interpret the second request as token reuse and revoke the token family.

This can unexpectedly terminate the user's session.

Recommended mitigations:

* Use a single-flight refresh mechanism.
* Coordinate refresh operations across concurrent requests.
* Use a distributed lock when multiple application instances share the same refresh token.
* Update stored tokens atomically.
* Avoid sending parallel refresh requests for the same token.
* Follow provider-specific retry and rotation behavior.

Do not automatically retry a refresh request with an old token after an ambiguous network failure. The server may already have rotated it.

# 🗁 Handling Refresh Token Failures

The token endpoint may return OAuth errors when a refresh request fails.

| Error | Meaning | Client action |
|---|---|---|
| `invalid_grant` | Refresh token is invalid, expired, revoked, or otherwise unusable | Require a new authorization grant when appropriate |
| `invalid_client` | Client authentication failed | Check client configuration |
| `invalid_request` | Request is malformed or missing required parameters | Correct the request |
| `unauthorized_client` | Client is not allowed to use the grant | Review client registration |
| `invalid_scope` | Requested scope is invalid or exceeds the original authorization | Request an allowed scope |

A client should not repeatedly submit an invalid refresh token.

For `invalid_grant`, the application generally needs to clear the unusable token state and initiate an appropriate authorization process.

# 🗁 Node.js Refresh Token Request

The following example demonstrates a server-side refresh request.

It assumes the authorization server uses HTTP Basic authentication for a confidential client.

```javascript
const tokenUrl = "https://auth.example.com/token";

async function refreshAccessToken(refreshToken) {
  const clientId = process.env.OAUTH_CLIENT_ID;
  const clientSecret = process.env.OAUTH_CLIENT_SECRET;

  if (!clientId || !clientSecret) {
    throw new Error("OAuth client credentials are not configured");
  }

  if (!refreshToken) {
    throw new Error("Refresh token is required");
  }

  const credentials = Buffer
    .from(`${clientId}:${clientSecret}`)
    .toString("base64");

  const body = new URLSearchParams({
    grant_type: "refresh_token",
    refresh_token: refreshToken,
  });

  const response = await fetch(tokenUrl, {
    method: "POST",
    headers: {
      Authorization: `Basic ${credentials}`,
      "Content-Type": "application/x-www-form-urlencoded",
    },
    body,
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));

    const exception = new Error(
      error.error || "Token refresh failed"
    );

    exception.status = response.status;
    exception.oauthError = error.error;

    throw exception;
  }

  const tokenResponse = await response.json();

  if (!tokenResponse.access_token) {
    throw new Error("Authorization server returned no access token");
  }

  return {
    accessToken: tokenResponse.access_token,
    refreshToken: tokenResponse.refresh_token ?? refreshToken,
    expiresIn: tokenResponse.expires_in,
    tokenType: tokenResponse.token_type,
  };
}
```

Important considerations:

* Store the returned refresh token if rotation is enabled.
* Replace the old token atomically.
* Protect the token response.
* Do not log token values.
* Handle network failures separately from OAuth errors.
* Apply a suitable request timeout.
* Use the authorization server's documented behavior for ambiguous refresh outcomes.

The example assumes that an omitted replacement refresh token means the existing one remains valid. A provider may define different behavior, so follow its token lifecycle contract.

# 🗁 Express Refresh Token Endpoint Design

In a backend-for-frontend architecture, the browser can hold a session cookie while the server maintains the OAuth refresh token.

A conceptual flow:

```mermaid
sequenceDiagram
    participant B as Browser
    participant APP as Backend Application
    participant DB as Session Store
    participant AS as Authorization Server

    B->>APP: Request protected resource
    APP->>DB: Retrieve session and token state
    DB-->>APP: Access token and refresh token
    APP->>AS: Refresh request if needed
    AS-->>APP: New access token and optional rotated refresh token
    APP->>DB: Atomically update token state
    APP-->>B: Return application response
```

The backend should:

* Authenticate the browser session.
* Retrieve the associated token state.
* Refresh only when necessary.
* Coordinate concurrent refresh operations.
* Persist rotated credentials securely.
* Avoid returning refresh tokens to the browser.
* Revoke or clear session state when authorization is no longer valid.

# 🗁 Logout and Refresh Tokens

Logout should address both the application session and the OAuth authorization state.

A typical process may include:

1. Invalidate the application's local session.
2. Clear the browser's session cookie.
3. Revoke the refresh token or authorization grant when appropriate.
4. Clear stored credentials.
5. Optionally initiate the identity provider's logout process when using OpenID Connect.

Clearing a browser cookie alone does not necessarily revoke the refresh token at the authorization server.

Likewise, revoking a refresh token does not guarantee that every issued access token becomes unusable immediately.

# 🗁 Refresh Token Security Checklist

**Issuance**

* Issue refresh tokens only when required by the application.
* Apply appropriate expiration policies.
* Restrict refresh-token permissions to the original authorization grant.
* Avoid issuing refresh tokens for grant types that do not require them.

**Storage**

* Protect refresh tokens as high-value credentials.
* Use secure server-side storage for backend applications.
* Use platform secure storage for native applications.
* Consider hashing refresh tokens on the authorization server.
* Never log or expose raw refresh tokens.

**Rotation and replay protection**

* Use refresh token rotation where appropriate.
* Detect reuse of invalidated tokens.
* Revoke the affected token family or grant according to policy.
* Consider sender-constrained tokens for higher-risk environments.
* Coordinate concurrent refresh requests.

**Lifecycle**

* Define absolute and inactivity expiration.
* Support token and grant revocation.
* Handle expired or revoked tokens correctly.
* Replace rotated tokens atomically.
* Require reauthorization when the grant is no longer valid.

# 🗁 Common Refresh Token Mistakes

| Mistake | Risk | Correct approach |
|---|---|---|
| Sending refresh tokens to resource servers | Credential exposure | Send only to the token endpoint |
| Storing tokens in plain text | Database compromise exposes credentials | Use protected storage and appropriate hashing or encryption |
| Reusing rotated tokens | Reuse detection may revoke the grant | Persist the replacement token |
| Logging refresh tokens | Credential leakage | Redact sensitive values |
| Ignoring concurrent refresh requests | Accidental token reuse | Coordinate refresh operations |
| Assuming logout revokes all tokens | Existing authorization may remain active | Revoke the appropriate grant and session |
| Assuming refresh token lifetime is unlimited | Unexpected authorization failure | Define and enforce expiration policies |
| Retrying every failed refresh | Repeated invalid requests or reuse detection | Classify failures before retrying |

# 🗁 Summary

Refresh tokens allow OAuth clients to obtain new access tokens without repeating the complete authorization process.

They are long-lived or renewable credentials and therefore require strong protection throughout their lifecycle.

Important security mechanisms include refresh token rotation, reuse detection, sender-constrained tokens, secure storage, expiration policies, revocation, and concurrency control.

**Remember:** An access token is used to access protected resources. A refresh token is used only with the authorization server to obtain new access tokens.

# 🗁 References

* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449)
* [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705)
