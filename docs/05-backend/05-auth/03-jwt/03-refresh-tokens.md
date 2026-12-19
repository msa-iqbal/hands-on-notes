# Refresh Tokens

A refresh token is a credential used to obtain a new access token after the current access token expires or becomes invalid.

Refresh tokens allow applications to maintain user sessions without requiring users to repeatedly enter their passwords.

They are commonly used in OAuth 2.0 authentication and authorization systems.

Unlike access tokens, refresh tokens are not intended to access protected APIs directly. They are presented to the authorization server to request new access tokens.

Refresh tokens are highly sensitive credentials because they can potentially maintain access to an account for an extended period.

# 🗁 What Is a Refresh Token?

A refresh token is a credential issued by an authorization server alongside an access token or through an authorization flow.

Its primary responsibility is to obtain new access tokens.

For example, an authentication server may issue:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiJ9.access.signature",
  "refresh_token": "rfr_8f2a9c7d4e6b1a5f",
  "token_type": "Bearer",
  "expires_in": 900
}
```

In this example:

* `access_token` is used to access protected resources.
* `refresh_token` is used to obtain a new access token.
* `token_type` identifies the access-token type.
* `expires_in` indicates the access token's lifetime in seconds.

The refresh token should only be submitted to the authorization server's token endpoint.

# 🗁 Why Refresh Tokens Are Needed

Access tokens should generally have short lifetimes to reduce the impact of token theft.

However, short-lived access tokens introduce a user-experience challenge.

Without refresh tokens, users might need to authenticate again whenever an access token expires.

Refresh tokens solve this problem by allowing the application to obtain new access tokens without repeatedly requesting the user's password.

Common benefits include:

* Maintaining authenticated sessions.
* Reducing repeated login requests.
* Supporting short-lived access tokens.
* Separating resource access from session renewal.
* Supporting centralized token revocation.
* Enabling long-running application sessions.
* Improving authentication security when properly implemented.

# 🗁 Access Token and Refresh Token Flow

A typical refresh-token lifecycle looks like this:

```text
Client
  |
  | Login Credentials
  v
Authorization Server
  |
  | Authenticate User
  v
Issue Tokens
  |
  +--------------------+
  |                    |
  v                    v
Access Token       Refresh Token
  |                    |
  v                    |
Protected API           |
  |                    |
  | Token Expires      |
  |                    |
  +--------------------+
                       |
                       | Refresh Request
                       v
              Authorization Server
                       |
                       | Validate Refresh Token
                       v
                Issue New Tokens
                       |
             +---------+---------+
             |                   |
             v                   v
       New Access Token    New Refresh Token
```

The main steps are:

* The user authenticates.
* The authorization server issues an access token and refresh token.
* The client uses the access token to access protected resources.
* The access token eventually expires.
* The client sends the refresh token to the authorization server.
* The authorization server validates the refresh token.
* The server issues a new access token.
* Depending on the refresh-token policy, the server also issues a replacement refresh token.
* The client replaces its previous credentials.

# 🗁 Refresh Token vs Access Token

| Feature | Access Token | Refresh Token |
| --- | --- | --- |
| Primary purpose | Access protected resources | Obtain new access tokens |
| Intended recipient | Resource server | Authorization server |
| Typical lifetime | Short | Longer |
| Sent with API requests | Yes | No |
| Used for authorization | Yes | Not directly |
| Storage sensitivity | High | Very high |
| Revocation | Depends on implementation | Commonly centrally managed |
| Rotation | Usually unnecessary | Strongly recommended for applicable deployments |

The two credentials must not be interchangeable.

A resource server should reject refresh tokens presented as access tokens.

An authorization server should validate refresh tokens according to its refresh-token policy.

# 🗁 Refresh Token Lifecycle

A refresh token has a lifecycle that should be controlled by the authorization server.

**Issuance**

The authorization server creates a refresh token after successful authentication or an applicable authorization flow.

**Storage**

The client stores the refresh token in a location appropriate to its application architecture.

**Usage**

When the access token expires, the client submits the refresh token to the token endpoint.

**Rotation**

The authorization server may invalidate the previous refresh token and issue a replacement.

**Expiration**

The refresh token eventually reaches its expiration time or its associated session expires.

**Revocation**

The authorization server can invalidate the refresh token when a user logs out, an administrator revokes access, or a security event occurs.

# 🗁 Refresh Token Expiration

Refresh tokens usually have longer lifetimes than access tokens.

However, they should not remain valid indefinitely without an explicit security policy.

Two common expiration strategies are:

**Absolute Expiration**

An absolute expiration defines the maximum lifetime of a refresh token or session.

Example:

```text
Refresh token issued: 10:00 AM
Absolute expiration: 10 days later
```

Refreshing the token does not extend this original deadline unless the system explicitly creates a new session.

**Idle Expiration**

An idle expiration limits how long a refresh token can remain unused.

Example:

```text
Last activity: Monday, 10:00 AM
Idle timeout: 7 days
```

If the user does not refresh or otherwise continue the session within the configured period, the refresh token becomes invalid.

Applications can combine absolute and idle expiration.

For example:

```text
Access token lifetime: 15 minutes
Refresh token idle lifetime: 7 days
Refresh token absolute lifetime: 30 days
```

These values are illustrative. Actual lifetimes should reflect the application's risk model and session requirements.

# 🗁 Refresh Token Rotation

Refresh token rotation replaces a refresh token whenever it is successfully used.

The previous refresh token becomes invalid, and the authorization server issues a new one.

Example:

```text
Initial Authentication
       |
       v
Refresh Token A
       |
       | Refresh Request
       v
Refresh Token A Invalidated
       |
       v
Refresh Token B Issued
       |
       | Next Refresh Request
       v
Refresh Token B Invalidated
       |
       v
Refresh Token C Issued
```

This reduces the usefulness of a stolen refresh token after legitimate rotation has occurred.

A stolen token that has already been replaced should not remain independently usable.

# 🗁 Refresh Token Reuse Detection

Refresh-token reuse detection identifies attempts to use an already-consumed refresh token.

Consider this scenario:

* A user authenticates and receives refresh token A.
* The user refreshes the session.
* The authorization server invalidates token A and issues token B.
* An attacker later attempts to use stolen token A.
* The authorization server detects that token A has already been consumed.

The server can treat this as a potential credential compromise.

A common response is to revoke the entire token family associated with the affected session.

A token family represents the sequence of refresh tokens created through rotation from one original session.

Example:

```text
Session 123
    |
    v
Token A
    |
    v
Token B
    |
    v
Token C
```

If a previously consumed token is reused, the authorization server can revoke the active token family rather than merely rejecting that single request.

This protects against continued use of a potentially compromised session.

# 🗁 Refresh Token Storage

Refresh tokens should be protected more carefully than ordinary application data.

They can provide long-term access to an authenticated session.

**Browser Applications**

For browser-based applications, common approaches include:

* HttpOnly cookies with Secure and appropriate SameSite settings.
* A Backend-for-Frontend (BFF) architecture that keeps OAuth tokens on the server.
* Carefully managed in-memory credentials where appropriate.

Avoid exposing long-lived refresh tokens to ordinary JavaScript storage such as `localStorage`.

HttpOnly cookies reduce direct JavaScript access, but cookie-based authentication requires appropriate CSRF protection.

**Mobile Applications**

Use platform-provided secure storage mechanisms:

* iOS Keychain.
* Android Keystore-backed storage.

Do not store refresh tokens in plaintext files or ordinary application preferences.

**Backend Applications**

For server-to-server applications, protect refresh credentials using a secrets manager or another suitable credential-management system.

Restrict access to the services that need those credentials.

# 🗁 Refresh Token Requests

In OAuth 2.0, a client requests a new access token using the refresh-token grant.

Example HTTP request:

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
refresh_token=REFRESH_TOKEN&
client_id=client-123
```

The authorization server validates the request and determines whether the client is allowed to use the refresh token.

A successful response may look like this:

```json
{
  "access_token": "NEW_ACCESS_TOKEN",
  "refresh_token": "NEW_REFRESH_TOKEN",
  "token_type": "Bearer",
  "expires_in": 900,
  "scope": "profile:read orders:read"
}
```

The replacement refresh token is included when the server's rotation policy requires it.

For confidential OAuth clients, the client must also authenticate using its registered client-authentication method.

Public clients cannot safely rely on a hardcoded client secret.

# 🗁 Implementing Refresh Tokens with Node.js

A practical backend implementation should generate refresh tokens using a cryptographically secure random generator.

Refresh tokens do not need to be JWTs.

Random opaque tokens are often a good choice because the authorization server can maintain complete control over their validity.

The following implementation uses Node.js built-in cryptographic functionality.

```javascript
import { randomBytes, createHash } from "node:crypto";

function generateRefreshToken() {
  return randomBytes(32).toString("base64url");
}

function hashRefreshToken(token) {
  return createHash("sha256")
    .update(token)
    .digest("hex");
}

const refreshToken = generateRefreshToken();

const tokenHash = hashRefreshToken(refreshToken);

console.log(refreshToken);
console.log(tokenHash);
```

The generated token contains 256 bits of random data.

The authorization server should store the hash rather than the original refresh token.

When a refresh request arrives, the server hashes the submitted token and compares it with the stored hash.

Unlike password storage, a high-entropy random token does not require a deliberately slow password-hashing function for this lookup design. A cryptographic hash such as SHA-256 is appropriate.

# 🗁 Refresh Token Database Design

A database can maintain refresh-token records and their associated sessions.

Example SQL schema:

```sql
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    session_id UUID NOT NULL,
    token_hash VARCHAR(64) NOT NULL UNIQUE,
    family_id UUID NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    consumed_at TIMESTAMP,
    revoked_at TIMESTAMP
);
```

Important fields:

| Field | Purpose |
| --- | --- |
| `id` | Identifies the refresh-token record |
| `user_id` | Identifies the associated user |
| `session_id` | Associates the token with a session |
| `token_hash` | Stores the hash of the original token |
| `family_id` | Identifies the token rotation family |
| `expires_at` | Defines token expiration |
| `created_at` | Records token creation |
| `consumed_at` | Records successful token consumption |
| `revoked_at` | Records token revocation |

The exact schema depends on the application's session and revocation model.

Add indexes for fields used frequently during token lookup and revocation.

# 🗁 Creating a Refresh Token Record

The following example illustrates generating a refresh token and preparing its database record.

```javascript
import {
  randomBytes,
  createHash,
  randomUUID
} from "node:crypto";

function createRefreshToken() {
  const token = randomBytes(32).toString("base64url");

  const tokenHash = createHash("sha256")
    .update(token)
    .digest("hex");

  return {
    token,
    tokenHash,
    id: randomUUID()
  };
}
```

Usage:

```javascript
const refreshToken = createRefreshToken();

const record = {
  id: refreshToken.id,
  userId: "user-123",
  sessionId: "session-456",
  tokenHash: refreshToken.tokenHash,
  familyId: "family-789",
  expiresAt: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000)
};
```

The raw token should be returned to the client through the appropriate secure response mechanism.

Only the token hash should be persisted.

In a production system, generate the session and family identifiers securely and use database-generated identifiers where appropriate.

# 🗁 Refresh Token Rotation Implementation

Refresh-token rotation must be atomic.

The authorization server should ensure that two concurrent requests cannot successfully consume the same refresh token.

A transaction with row locking or an equivalent conditional update can enforce this requirement.

The following example illustrates the transaction logic using SQL-style pseudocode:

```sql
BEGIN;

SELECT *
FROM refresh_tokens
WHERE token_hash = :token_hash
FOR UPDATE;

-- Reject if the token does not exist.
-- Reject if it is expired.
-- Reject if it is revoked.
-- Detect reuse if it was already consumed.

UPDATE refresh_tokens
SET consumed_at = CURRENT_TIMESTAMP
WHERE id = :token_id
  AND consumed_at IS NULL
  AND revoked_at IS NULL;

-- Confirm that exactly one row was updated.

INSERT INTO refresh_tokens (
    id,
    user_id,
    session_id,
    token_hash,
    family_id,
    expires_at
)
VALUES (
    :new_id,
    :user_id,
    :session_id,
    :new_token_hash,
    :family_id,
    :new_expiration
);

COMMIT;
```

The application should generate the replacement token before inserting its hash.

The transaction should also verify that the associated user, client, session, and authorization grant remain valid.

If the operation fails, roll back the transaction.

The previous token must not remain valid after successful rotation.

# 🗁 Refresh Endpoint in Express

A refresh endpoint receives a refresh token, validates its associated session, and issues replacement credentials.

Example route structure:

```javascript
import express from "express";

const router = express.Router();

router.post("/refresh", async (req, res, next) => {
  try {
    const refreshToken = req.cookies.refresh_token;

    if (!refreshToken) {
      return res.status(401).json({
        message: "Refresh token required"
      });
    }

    const result = await refreshSession(refreshToken);

    if (!result) {
      return res.status(401).json({
        message: "Invalid refresh token"
      });
    }

    res.cookie(
      "refresh_token",
      result.refreshToken,
      {
        httpOnly: true,
        secure: true,
        sameSite: "lax",
        path: "/auth/refresh",
        maxAge: result.refreshTokenMaxAge
      }
    );

    return res.json({
      accessToken: result.accessToken,
      tokenType: "Bearer",
      expiresIn: result.expiresIn
    });
  } catch (error) {
    return next(error);
  }
});
```

This example assumes:

* The application uses cookie-based refresh-token transport.
* `refreshSession()` performs secure, atomic token validation and rotation.
* The replacement refresh token is returned only through the configured cookie.
* Appropriate CSRF protections are implemented.
* Cookie settings match the application's deployment architecture.

The implementation of `refreshSession()` must include database transaction handling, expiration checks, reuse detection, and session validation.

# 🗁 Refresh Token Revocation

Refresh-token revocation invalidates a refresh token so it cannot be used to obtain additional access tokens.

Common revocation scenarios include:

* User logout.
* Password change.
* Account suspension.
* Administrator action.
* Suspected credential compromise.
* Refresh-token reuse detection.
* Session expiration.

A simple database operation can revoke a token:

```sql
UPDATE refresh_tokens
SET revoked_at = CURRENT_TIMESTAMP
WHERE token_hash = :token_hash
  AND revoked_at IS NULL;
```

To revoke every refresh token associated with a session:

```sql
UPDATE refresh_tokens
SET revoked_at = CURRENT_TIMESTAMP
WHERE session_id = :session_id
  AND revoked_at IS NULL;
```

To revoke an entire token family:

```sql
UPDATE refresh_tokens
SET revoked_at = CURRENT_TIMESTAMP
WHERE family_id = :family_id
  AND revoked_at IS NULL;
```

The application should also consider whether existing access tokens remain valid.

Revoking a refresh token does not automatically invalidate an already-issued JWT access token.

# 🗁 Logout and Refresh Tokens

Logout should invalidate the active refresh-token session.

A typical logout process:

* Identify the user's refresh-token session.
* Revoke the active refresh token or token family.
* Clear the refresh-token cookie if cookie-based storage is used.
* Clear the client's in-memory access token.
* Invalidate any server-side session state where applicable.

Example:

```javascript
router.post("/logout", async (req, res, next) => {
  try {
    const refreshToken = req.cookies.refresh_token;

    if (refreshToken) {
      await revokeRefreshToken(refreshToken);
    }

    res.clearCookie("refresh_token", {
      httpOnly: true,
      secure: true,
      sameSite: "lax",
      path: "/auth/refresh"
    });

    return res.status(204).end();
  } catch (error) {
    return next(error);
  }
});
```

Cookie-clearing options should match the original cookie's relevant attributes.

If the application supports multiple devices, maintain separate sessions so that logging out one device does not unintentionally terminate every other session.

# 🗁 Refresh Tokens and CSRF

When refresh tokens are transported through cookies, browsers may automatically attach them to matching requests.

This creates a potential Cross-Site Request Forgery risk.

An attacker may attempt to trigger a refresh request from another website using the victim's authenticated browser session.

Mitigations include:

* Appropriate `SameSite` cookie settings.
* CSRF tokens where required.
* Origin or Referer validation where appropriate.
* Restricting accepted content types.
* Validating request methods.
* Restricting cross-origin credentialed requests.

The correct defense depends on the application's cookie configuration and cross-origin requirements.

CORS alone is not a general CSRF defense.

# 🗁 Refresh Token Replay Attacks

A refresh-token replay attack occurs when an attacker obtains a refresh token and attempts to reuse it.

For example:

* A user authenticates and receives refresh token A.
* An attacker steals token A.
* The user legitimately refreshes the session and receives token B.
* Token A is invalidated.
* The attacker attempts to use token A.
* The authorization server detects reuse.

Rotation and reuse detection help identify this situation.

Additional protections include:

* Secure client storage.
* TLS.
* Refresh-token expiration.
* Session binding where appropriate.
* Device or client context checks.
* Refresh-token family revocation.
* Security event logging.

Do not assume that rotation alone prevents every form of token theft or replay.

# 🗁 Refresh Token and OAuth 2.0

OAuth 2.0 defines a refresh-token grant that allows an authorized client to request a new access token.

The client sends:

```text
grant_type=refresh_token
```

along with the refresh token to the authorization server's token endpoint.

Important OAuth considerations:

* Refresh tokens are issued according to the authorization server's policy.
* A client must be authorized to use the refresh token.
* Confidential clients authenticate using their configured client-authentication method.
* Public clients should use appropriate protections, including refresh-token rotation or sender-constrained refresh tokens where applicable.
* The authorization server may issue a replacement refresh token.
* The previous refresh token should be invalidated when rotation is used.
* Requested scopes cannot exceed the original grant's permitted scope.

The refresh-token grant is not intended for every OAuth client or flow.

For example, the client credentials grant normally represents machine-to-machine access and does not generally use refresh tokens.

# 🗁 Refresh Tokens and OpenID Connect

OpenID Connect extends OAuth 2.0 with an identity layer.

In an OpenID Connect flow, a client may receive:

* An ID token.
* An access token.
* A refresh token, when the authorization server's policy and request permit it.

The ID token communicates authentication information.

The access token authorizes access to protected resources.

The refresh token obtains new access tokens and potentially other protocol-defined tokens.

These credentials have different validation rules and responsibilities.

# 🗁 Refresh Token Security Best Practices

* Generate refresh tokens using cryptographically secure randomness.
* Use sufficiently long random values.
* Store token hashes instead of plaintext tokens.
* Use refresh-token rotation where appropriate.
* Detect reuse of consumed refresh tokens.
* Revoke affected token families after suspected compromise.
* Enforce idle and absolute expiration.
* Associate refresh tokens with users, clients, and sessions.
* Use atomic database operations during rotation.
* Protect refresh tokens with secure storage.
* Transmit refresh tokens only over HTTPS.
* Never send refresh tokens to ordinary resource APIs.
* Do not place refresh tokens in URLs.
* Avoid logging refresh tokens.
* Clear or revoke tokens during logout.
* Define behavior for password changes and account suspension.
* Protect cookie-based refresh endpoints against CSRF.
* Restrict token access to the intended client.
* Monitor suspicious refresh activity.

# 🗁 Common Refresh Token Mistakes

| Mistake | Better Approach |
| --- | --- |
| Using refresh tokens as API credentials | Send access tokens to resource APIs |
| Storing plaintext refresh tokens in the database | Store cryptographic hashes |
| Allowing unlimited token lifetime | Enforce expiration policies |
| Reusing refresh tokens indefinitely | Implement rotation where appropriate |
| Rotating tokens without atomic transactions | Use database transactions or conditional updates |
| Ignoring token reuse | Detect replay and revoke affected sessions |
| Assuming logout invalidates JWT access tokens | Define access-token revocation behavior separately |
| Storing refresh tokens in browser local storage | Prefer secure architecture-appropriate storage |
| Logging refresh tokens | Redact sensitive credentials |
| Sharing refresh tokens across unrelated clients | Bind credentials to the appropriate client and session |

# 🗁 Refresh Token Testing

Refresh-token functionality should be tested carefully because it controls long-lived authentication sessions.

**Token Generation**

* Tokens contain sufficient cryptographic randomness.
* Tokens are unique.
* Only token hashes are stored.
* Raw tokens are returned through the intended secure channel.

**Token Validation**

* Valid refresh tokens are accepted.
* Invalid tokens are rejected.
* Expired tokens are rejected.
* Revoked tokens are rejected.
* Tokens belonging to invalid sessions are rejected.

**Rotation**

* Successful refresh invalidates the previous token.
* A replacement token is issued.
* Reuse of a consumed token is detected.
* Concurrent refresh requests cannot both consume the same token.
* Token-family revocation works correctly.

**Logout**

* The active refresh token is revoked.
* The client-side cookie is cleared.
* Other device sessions remain valid when intended.
* Refresh requests fail after logout.

**Security**

* Refresh tokens are not logged.
* Refresh endpoints enforce appropriate CSRF protections.
* HTTPS is required in production.
* Password changes and account suspension trigger the configured session policy.

# 🗁 Key Takeaways

* Refresh tokens obtain new access tokens without requiring repeated login.
* Refresh tokens should only be presented to the authorization server.
* They are more sensitive than ordinary access tokens because they can maintain long-term access.
* Opaque random refresh tokens are often a practical design.
* Store token hashes instead of plaintext values.
* Rotation invalidates previously used refresh tokens and issues replacements.
* Reuse detection can identify potential token theft.
* Database operations during rotation must be atomic.
* Expiration and revocation policies are essential.
* Logout should invalidate the appropriate refresh-token session.
* Cookie-based refresh-token transport requires CSRF protection.
* Refresh-token revocation does not automatically invalidate existing JWT access tokens.
