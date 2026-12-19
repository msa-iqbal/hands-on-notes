# JWT Access and Refresh Tokens

Access tokens and refresh tokens are credentials used in authentication and authorization systems to manage access to protected resources.

In OAuth 2.0, an access token allows a client to access a protected resource on behalf of a user or another principal. A refresh token allows an authorized client to obtain a new access token without repeating the entire authorization process.

JWT is one possible format for access tokens and refresh tokens. However, OAuth 2.0 does not require either token to use JWT. They may also be opaque strings.

# 🗁 What Is an Access Token?

An access token is a credential presented by a client to a resource server when requesting protected resources.

For example:

```http
GET /api/users/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN
```

The resource server validates the token and determines whether the associated principal has permission to access the requested resource.

An access token may contain claims such as:

```json
{
  "iss": "https://auth.example.com",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "scope": "profile:read orders:read",
  "iat": 1796200000,
  "exp": 1796200900
}
```

Common access-token properties:

* Used to access protected APIs.
* Has a limited validity period.
* Represents granted permissions or scopes.
* Must be validated by the resource server.
* Should be restricted to its intended audience.

# 🗁 What Is a Refresh Token?

A refresh token is a credential used by an OAuth client to obtain a new access token from the authorization server.

Instead of asking the user to authenticate again whenever an access token expires, the client can submit a valid refresh token to the token endpoint.

Example request:

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
refresh_token=REFRESH_TOKEN&
client_id=web-client
```

Example response:

```json
{
  "access_token": "NEW_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "NEW_REFRESH_TOKEN"
}
```

Common refresh-token properties:

* Used only with the authorization server's token endpoint.
* Can have a longer lifetime than access tokens.
* Must be protected as a high-value credential.
* Can be revoked independently.
* May be rotated after successful use.
* Must be bound to the appropriate client and authorization context.

# 🗁 Access Token vs Refresh Token

| Characteristic | Access Token | Refresh Token |
|---|---|---|
| Primary purpose | Access protected resources | Obtain new access tokens |
| Presented to | Resource server | Authorization server |
| Lifetime | Usually short | Usually longer |
| API access | Yes, according to its permissions | No |
| Revocation | Depends on token architecture | Usually supported by authorization server |
| Format | JWT or opaque | JWT or opaque |
| Exposure impact | Unauthorized resource access | Potentially repeated access-token issuance |

A refresh token must never be accepted as an API access token.

# 🗁 Why Use Two Different Tokens?

Using separate access and refresh tokens reduces the exposure of long-lived credentials.

Consider a system that uses a single long-lived JWT for every API request.

If that token is stolen, an attacker may retain access until the token expires or the system provides an effective revocation mechanism.

A two-token architecture separates responsibilities:

* The access token provides limited-duration API access.
* The refresh token supports obtaining replacement access tokens.
* The authorization server controls refresh-token validity and rotation.

This approach reduces the need to repeatedly authenticate users while keeping access tokens relatively short-lived.

# 🗁 Access Token Lifecycle

```mermaid
flowchart TD
    A[User Authenticates] --> B[Authorization Server]
    B --> C[Issue Access Token]
    B --> D[Issue Refresh Token]
    C --> E[Client Requests API]
    E --> F[Resource Server Validates Access Token]
    F --> G{Token Valid?}
    G -->|Yes| H[Return Protected Resource]
    G -->|No or Expired| I[Client Uses Refresh Token]
    I --> J[Authorization Server Validates Refresh Token]
    J --> K{Refresh Token Valid?}
    K -->|No| L[Require Reauthentication]
    K -->|Yes| M[Issue New Access Token]
    M --> N[Optionally Rotate Refresh Token]
    N --> E
```

# 🗁 Access Token Expiration

Access tokens should generally have a limited lifetime.

For example:

```json
{
  "sub": "user-123",
  "aud": "https://api.example.com",
  "iat": 1796200000,
  "exp": 1796200900
}
```

The `exp` claim contains the expiration time as a NumericDate value.

In this example, the access token expires 15 minutes after issuance.

Short-lived access tokens help limit the period during which a stolen token can be used.

However, short expiration alone does not eliminate token theft or replay risks.

# 🗁 Refresh Token Rotation

Refresh-token rotation replaces the refresh token whenever it is successfully used.

Example:

```text
Initial Authorization
        |
        v
   Refresh Token A
        |
        v
   Token Refresh
        |
        +----> New Access Token
        |
        +----> Refresh Token B
                    |
                    v
             Token A Invalidated
```

If an attacker later attempts to reuse Refresh Token A, the authorization server can detect that an invalidated token has been reused.

Depending on the authorization server's token-family policy, reuse detection may trigger revocation of the active refresh-token family and require the user to authenticate again.

Rotation is particularly useful for public clients that cannot securely store a client secret.

# 🗁 Refresh Token Reuse Detection

A refresh-token family represents a sequence of related refresh tokens issued during an authorization session.

Example:

```text
Token Family
    |
    +-- Refresh Token A (Used)
    |
    +-- Refresh Token B (Used)
    |
    +-- Refresh Token C (Active)
```

If an attacker reuses an already invalidated token, the authorization server may identify a potential compromise.

A common response is:

1. Detect reuse of an invalidated refresh token.
2. Identify the associated token family.
3. Revoke the active refresh token.
4. Require the client to obtain a new authorization grant.
5. Record a security event without logging the token itself.

The exact policy depends on the authorization server's implementation and security requirements.

# 🗁 JWT Access Token vs Opaque Access Token

OAuth access tokens do not have to be JWTs.

| Characteristic | JWT Access Token | Opaque Access Token |
|---|---|---|
| Structure | Structured token | Random-looking identifier |
| Claims | Can carry claims | Claims are held by the authorization server |
| Validation | Usually local signature and claim validation | Usually token introspection or another server-side lookup |
| Network dependency | Can be validated locally | Commonly requires authorization-server communication or caching |
| Revocation | More difficult to enforce immediately without additional mechanisms | Centralized revocation is generally easier |
| Size | Often larger | Usually smaller |

Example JWT access token:

```text
eyJhbGciOiJSUzI1NiIs...
```

Example opaque access token:

```text
mF_9.B5f-4.1JqM
```

The actual format is implementation-dependent. An opaque token must not be decoded or interpreted as a JWT merely because it resembles one.

# 🗁 JWT Refresh Tokens vs Opaque Refresh Tokens

A refresh token can also be represented as a JWT or an opaque credential.

**JWT Refresh Token**

Potential advantages:

* Can carry signed metadata.
* Can include expiration and token identifiers.
* Can support cryptographic validation.

Potential disadvantages:

* Immediate revocation requires additional state or infrastructure.
* Rotation and reuse detection still require server-side tracking.
* Claims and metadata may be exposed if the token is only signed.

**Opaque Refresh Token**

Potential advantages:

* Simple server-side lifecycle management.
* Straightforward revocation.
* Easy association with a client, user, session, and token family.
* Supports rotation and reuse detection through stored token records.

Potential disadvantages:

* Requires server-side token lookup.
* Requires secure storage and lifecycle management.
* May introduce database or cache dependencies.

For many systems, opaque refresh tokens are a practical choice because refresh operations already require communication with the authorization server.

# 🗁 Implementing an Access Token with Node.js

The following example uses the `jose` package to sign a short-lived JWT access token.

Install:

```bash
npm install jose
```

Implementation:

```typescript
import {
  SignJWT,
  generateKeyPair
} from "jose";

const { privateKey, publicKey } = await generateKeyPair(
  "RS256"
);

async function createAccessToken(userId: string) {
  return new SignJWT({
    scope: "profile:read orders:read"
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

const token = await createAccessToken("user-123");

console.log(token);
```

This is a simplified example. Production systems should load signing keys from secure key management infrastructure rather than generating a new key pair on every application startup.

# 🗁 Implementing an Opaque Refresh Token

A refresh token can be generated using cryptographically secure random bytes.

```typescript
import {
  randomBytes,
  createHash
} from "node:crypto";

function generateRefreshToken() {
  return randomBytes(32).toString("base64url");
}

function hashRefreshToken(token: string) {
  return createHash("sha256")
    .update(token)
    .digest("hex");
}

const refreshToken = generateRefreshToken();

const refreshTokenHash = hashRefreshToken(refreshToken);
```

Store the hash rather than the original refresh token in the database.

The original token is returned to the client once. When the client submits it later, the server hashes the submitted value and compares it with the stored hash.

A database record might contain:

```json
{
  "tokenHash": "SHA256_HASH",
  "userId": "user-123",
  "clientId": "web-client",
  "familyId": "family-456",
  "expiresAt": "2026-12-10T12:00:00.000Z",
  "revokedAt": null,
  "createdAt": "2026-12-03T12:00:00.000Z"
}
```

Use an atomic database transaction or equivalent concurrency control when consuming and rotating refresh tokens. Otherwise, simultaneous refresh requests may both attempt to use the same token.

# 🗁 Refresh Token Rotation Implementation Concept

A simplified rotation workflow:

```typescript
async function rotateRefreshToken(
  presentedToken: string
) {
  const tokenHash = hashRefreshToken(presentedToken);

  return database.transaction(async (tx) => {
    const storedToken = await tx.refreshTokens.findByHash(
      tokenHash
    );

    if (!storedToken) {
      throw new Error("Invalid refresh token");
    }

    if (storedToken.revokedAt) {
      await tx.refreshTokens.revokeFamily(
        storedToken.familyId
      );

      throw new Error("Refresh token reuse detected");
    }

    if (storedToken.expiresAt <= new Date()) {
      throw new Error("Refresh token expired");
    }

    const newRefreshToken = generateRefreshToken();
    const newRefreshTokenHash = hashRefreshToken(
      newRefreshToken
    );

    await tx.refreshTokens.revoke(storedToken.id);

    await tx.refreshTokens.create({
      tokenHash: newRefreshTokenHash,
      userId: storedToken.userId,
      clientId: storedToken.clientId,
      familyId: storedToken.familyId,
      expiresAt: calculateRefreshExpiration()
    });

    const accessToken = await issueAccessToken(
      storedToken.userId
    );

    return {
      accessToken,
      refreshToken: newRefreshToken
    };
  });
}
```

This illustrates the intended lifecycle, not a complete production implementation.

In particular, production code must define transaction isolation, concurrency handling, client binding, absolute and inactivity expiration, revocation behavior, and safe handling of reuse detection. The database transaction must not be considered successful if the access-token issuance step fails after the old refresh token has already been consumed.

# 🗁 Where Should Tokens Be Stored?

Token storage depends on the client architecture.

**Browser Applications**

A common architecture uses:

* Access tokens held in memory.
* Refresh tokens stored in `HttpOnly`, `Secure`, appropriately configured `SameSite` cookies.
* CSRF protection when cookies are automatically attached to requests.
* A backend-for-frontend (BFF) when stronger isolation from browser JavaScript is needed.

Avoid storing long-lived refresh tokens in browser-accessible persistent storage when a safer architecture is available.

**Mobile Applications**

Use platform-provided secure storage, such as:

* iOS Keychain.
* Android Keystore-backed secure storage.

**Backend Applications**

Use secure server-side storage, secret management infrastructure, and strict access controls.

# 🗁 Refresh Token Security Considerations

Refresh tokens are high-value credentials because they can be exchanged for new access tokens.

Important controls include:

* Use cryptographically secure random token generation.
* Store opaque refresh-token hashes instead of plaintext.
* Bind tokens to the appropriate client and authorization grant.
* Rotate refresh tokens where required.
* Detect reuse of invalidated tokens.
* Support explicit revocation.
* Enforce inactivity and absolute expiration.
* Protect token transmission using TLS.
* Avoid logging tokens.
* Apply rate limiting to token endpoints.
* Use secure client-side storage.
* Require reauthentication when the authorization context is no longer valid.

# 🗁 Common Mistakes

| Mistake | Better approach |
|---|---|
| Using access tokens for a long period | Keep access-token lifetimes limited |
| Accepting refresh tokens at API endpoints | Restrict refresh tokens to the authorization server |
| Storing plaintext refresh tokens | Store token hashes where applicable |
| Reusing refresh tokens indefinitely | Implement rotation and reuse detection |
| Assuming JWTs are automatically revocable | Design an explicit revocation strategy |
| Accepting tokens for any audience | Validate the intended audience |
| Ignoring concurrent refresh requests | Use atomic rotation and concurrency controls |
| Storing refresh tokens in browser local storage | Prefer safer storage architectures |
| Treating ID tokens as access tokens | Enforce token purpose and profile |

# 🗁 Key Takeaways

* Access tokens authorize access to protected resources.
* Refresh tokens obtain replacement access tokens.
* JWT is a token format, not a requirement of OAuth 2.0.
* Access tokens should generally be short-lived.
* Refresh tokens require stronger protection because of their longer-term value.
* Refresh-token rotation reduces the impact of stolen credentials.
* Reuse detection can identify potential refresh-token compromise.
* Opaque refresh tokens simplify server-side revocation and lifecycle management.
* Token validation and application authorization remain separate responsibilities.

# 🗁 References

* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
* [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009)
* [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068)
* [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
