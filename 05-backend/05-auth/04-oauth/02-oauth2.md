# OAuth 2.0

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources without requiring users to share their passwords with those applications.

It defines how clients request authorization, obtain access tokens, and access protected resources through an authorization server.

OAuth 2.0 is widely used in modern web applications, mobile applications, API integrations, and distributed systems.

Unlike traditional authentication systems, OAuth 2.0 separates the user's credentials from the application's access credentials.

For example, a third-party application can request permission to access a user's calendar without ever receiving the user's account password.

# 🗁 OAuth 2.0 Architecture

OAuth 2.0 defines four primary roles.

**Resource Owner**

The entity that can grant access to a protected resource.

In user-facing applications, this is usually the user.

**Client**

The application requesting permission to access protected resources.

Examples:

* Web applications.
* Mobile applications.
* Desktop applications.
* Backend services.

**Authorization Server**

The server responsible for handling authorization requests and issuing access tokens.

It validates authorization grants and applies the authorization policies.

**Resource Server**

The server hosting protected resources.

It accepts access tokens and determines whether a request is authorized.

# 🗁 OAuth 2.0 Components

OAuth 2.0 uses several endpoints and credentials.

| Component | Responsibility |
| --- | --- |
| Authorization Endpoint | Handles user-facing authorization requests |
| Token Endpoint | Issues tokens after validating authorization grants |
| Redirect URI | Receives authorization responses |
| Client ID | Identifies a registered client |
| Client Secret | Authenticates eligible confidential clients |
| Authorization Code | Temporary credential exchanged for tokens |
| Access Token | Grants access to protected resources |
| Refresh Token | Obtains replacement access tokens |
| Scope | Represents requested permissions |
| State | Correlates authorization requests and responses |
| PKCE Verifier | Proves possession of the original authorization transaction secret |

A complete OAuth deployment may expose additional endpoints, such as token revocation and introspection endpoints.

# 🗁 OAuth 2.0 Authorization Flow

The authorization flow describes how a client obtains permission to access protected resources.

For modern user-facing applications, Authorization Code Flow with PKCE is the recommended approach.

A simplified flow:

```text
User
 |
 | Opens Application
 v
Client Application
 |
 | Authorization Request
 v
Authorization Server
 |
 | Authenticate User
 | Request Consent
 v
User Grants Permission
 |
 | Authorization Code
 v
Client Application
 |
 | Token Request + PKCE Verifier
 v
Authorization Server
 |
 | Access Token
 | Optional Refresh Token
 v
Client Application
 |
 | Bearer Access Token
 v
Resource Server
 |
 | Validate Token
 v
Protected Resource
```

The authorization code is exchanged at the token endpoint.

The client then uses the access token to access protected resources.

# 🗁 OAuth 2.0 Grant Types

A grant type defines how a client obtains an access token.

OAuth 2.0 defines several grant types, but not all are appropriate for modern applications.

| Grant Type | Purpose | Recommended Usage |
| --- | --- | --- |
| Authorization Code | Obtains authorization through a browser redirect | Use with PKCE |
| Client Credentials | Obtains tokens using client credentials | Machine-to-machine access |
| Refresh Token | Obtains a new access token | When supported and authorized |
| Implicit | Returns an access token through a browser redirect | Do not use for new applications |
| Resource Owner Password Credentials | Exchanges a user's password directly for a token | Do not use in new applications |

# 🗁 Authorization Code Grant

The Authorization Code Grant allows a client to obtain authorization through a browser-based interaction.

The authorization server redirects the user back to the client with a temporary authorization code.

The client exchanges that code for tokens through the token endpoint.

Example authorization request:

```http
GET /oauth/authorize?
  response_type=code&
  client_id=web-client-123&
  redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback&
  scope=profile%3Aread&
  state=random-state-value HTTP/1.1
Host: auth.example.com
```

After authorization, the authorization server redirects the user agent:

```text
https://app.example.com/callback?code=AUTHORIZATION_CODE&state=random-state-value
```

The client validates the returned state and exchanges the authorization code.

Example token request:

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=AUTHORIZATION_CODE&
redirect_uri=https://app.example.com/callback&
client_id=web-client-123&
code_verifier=ORIGINAL_CODE_VERIFIER
```

For confidential clients, the client must also authenticate using its registered authentication method.

# 🗁 Authorization Code with PKCE

PKCE stands for Proof Key for Code Exchange.

It strengthens the authorization-code flow by ensuring that the client exchanging an authorization code possesses the original secret generated for that authorization transaction.

PKCE is particularly important for public clients.

The client generates a random `code_verifier`.

Example:

```javascript
import { randomBytes, createHash } from "node:crypto";

function base64url(buffer) {
  return buffer
    .toString("base64")
    .replace(/=/g, "")
    .replace(/\+/g, "-")
    .replace(/\//g, "_");
}

const codeVerifier = randomBytes(32).toString("base64url");

const codeChallenge = base64url(
  createHash("sha256")
    .update(codeVerifier)
    .digest()
);
```

The client sends the challenge during the authorization request:

```text
code_challenge=GENERATED_CHALLENGE
code_challenge_method=S256
```

Later, it sends the original verifier during the token exchange.

The authorization server verifies the relationship between the challenge and verifier.

Use the S256 method rather than the plain method.

The verifier must be securely associated with the original authorization transaction.

# 🗁 Client Credentials Grant

The Client Credentials Grant is designed for machine-to-machine authorization.

It allows a confidential client to obtain an access token using its own credentials.

There is generally no end-user authorization interaction.

Example use cases:

* Background services.
* Internal microservices.
* Scheduled jobs.
* Backend integrations.
* Automated API clients.

Request:

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded
Authorization: Basic BASE64_CLIENT_CREDENTIALS

grant_type=client_credentials&
scope=orders:read
```

A successful response may look like this:

```json
{
  "access_token": "MACHINE_ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 900,
  "scope": "orders:read"
}
```

The client uses the token to access protected resources.

Example:

```http
GET /api/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer MACHINE_ACCESS_TOKEN
```

Client credentials must be protected by the backend application.

Do not embed them in browser JavaScript or publicly distributed applications.

The Client Credentials Grant normally does not use refresh tokens. A client can obtain another access token by authenticating again.

# 🗁 Refresh Token Grant

The Refresh Token Grant allows an authorized client to obtain a new access token using a refresh token.

Example request:

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&
refresh_token=REFRESH_TOKEN&
client_id=web-client-123
```

The authorization server validates the refresh token and client authorization.

A successful response may contain:

```json
{
  "access_token": "NEW_ACCESS_TOKEN",
  "refresh_token": "NEW_REFRESH_TOKEN",
  "token_type": "Bearer",
  "expires_in": 900
}
```

The authorization server may rotate the refresh token.

When rotation is implemented, the previous refresh token must be invalidated according to the server's policy.

Refresh tokens must be protected and sent only to the authorization server.

# 🗁 Implicit Grant

The Implicit Grant was originally designed for browser-based applications that could not securely maintain client secrets.

It returned access tokens directly through the browser authorization response.

Example historical response:

```text
https://app.example.com/callback#access_token=TOKEN
```

This flow has security limitations involving token exposure and browser-based delivery.

Modern OAuth security recommendations discourage the Implicit Grant for new applications.

Use Authorization Code Flow with PKCE instead.

# 🗁 Resource Owner Password Credentials Grant

The Resource Owner Password Credentials Grant allowed a client to collect a user's username and password and exchange them directly for an access token.

Example historical request:

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=password&
username=user@example.com&
password=USER_PASSWORD&
client_id=legacy-client
```

This approach requires the client to handle the user's credentials directly.

Problems include:

* The client gains access to the user's password.
* Users must trust the client with account credentials.
* Multi-factor authentication becomes difficult to integrate safely.
* Credential reuse creates additional exposure.
* The approach does not fit modern delegated authorization architectures.

The OAuth Security Best Current Practice advises against using this grant.

Do not implement it in new applications.

# 🗁 OAuth Scopes

Scopes define the permissions a client requests.

Example:

```text
profile:read
profile:write
orders:read
orders:create
orders:cancel
```

An authorization request may include:

```text
scope=profile:read orders:read
```

The authorization server decides which scopes are granted.

The resource server must enforce the granted permissions.

Example:

```javascript
function requireScope(requiredScope) {
  return (req, res, next) => {
    const scopes = (req.user.scope ?? "")
      .split(" ")
      .filter(Boolean);

    if (!scopes.includes(requiredScope)) {
      return res.status(403).json({
        message: "Insufficient permissions"
      });
    }

    next();
  };
}
```

Usage:

```javascript
app.get(
  "/api/orders",
  authenticateAccessToken,
  requireScope("orders:read"),
  getOrders
);
```

Scopes should follow the principle of least privilege.

# 🗁 Client Authentication

Confidential OAuth clients must authenticate when required by the authorization server.

Common client-authentication methods include:

* Client secret in the HTTP Basic authorization header.
* Client secret in the request body, where explicitly supported.
* Mutual TLS client authentication.
* Private-key JWT client authentication.

Example using HTTP Basic authentication:

```http
Authorization: Basic BASE64_CLIENT_ID_AND_SECRET
```

Client secrets must be stored securely.

Do not use a client secret as a substitute for PKCE in public clients.

Public clients cannot reliably protect embedded credentials.

# 🗁 OAuth Token Response

A token endpoint typically returns a JSON response.

Example:

```json
{
  "access_token": "ACCESS_TOKEN_VALUE",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "REFRESH_TOKEN_VALUE",
  "scope": "profile:read orders:read"
}
```

Important fields:

| Field | Description |
| --- | --- |
| `access_token` | Credential used to access protected resources |
| `token_type` | Access-token type, commonly `Bearer` |
| `expires_in` | Access-token lifetime in seconds |
| `refresh_token` | Credential used to obtain replacement access tokens |
| `scope` | Granted permissions |

A response does not need to contain a refresh token.

Its inclusion depends on the authorization server's policy and the applicable flow.

# 🗁 OAuth Token Validation

The resource server must validate access tokens before allowing protected operations.

The validation strategy depends on the token representation.

**JWT Access Tokens**

A resource server can verify the JWT signature and validate its claims.

Important checks include:

* Signature.
* Trusted issuer.
* Expected audience.
* Expiration.
* Required claims.
* Token type and applicable profile.
* Granted permissions.

**Opaque Access Tokens**

A resource server generally uses an introspection endpoint or another trusted validation mechanism to determine whether the token is active.

Do not assume that every OAuth access token is a JWT.

# 🗁 OAuth Token Introspection

Token introspection allows a resource server to ask an authorization server whether a token is active.

It is standardized by RFC 7662.

Example request:

```http
POST /oauth/introspect HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

token=OPAQUE_ACCESS_TOKEN&
token_type_hint=access_token
```

The authorization server may return:

```json
{
  "active": true,
  "scope": "orders:read",
  "client_id": "web-client-123",
  "sub": "user-123",
  "aud": "https://api.example.com",
  "exp": 1795364100
}
```

If `active` is false, the resource server must not treat the token as valid.

The introspection endpoint should be protected against unauthorized access.

For performance, resource servers may cache introspection results for a limited period.

Caching creates a trade-off between performance and the speed at which revocation changes become effective.

# 🗁 OAuth Token Revocation

Token revocation allows a client to request that an authorization server invalidate a token.

It is standardized by RFC 7009.

Example:

```http
POST /oauth/revoke HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

token=REFRESH_TOKEN&
token_type_hint=refresh_token
```

The authorization server processes the revocation request according to its implementation and token policy.

Important considerations:

* Protect the revocation endpoint.
* Authenticate clients where required.
* Revoke associated sessions when appropriate.
* Consider related refresh-token families.
* Define how existing access tokens are handled.

Revoking a refresh token does not automatically invalidate every previously issued JWT access token.

# 🗁 OAuth Error Responses

OAuth defines standard error codes for authorization and token requests.

Common errors include:

| Error | Meaning |
| --- | --- |
| `invalid_request` | Required parameters are missing or malformed |
| `invalid_client` | Client authentication failed |
| `invalid_grant` | Authorization grant or refresh token is invalid |
| `unauthorized_client` | Client is not authorized to use the requested grant |
| `unsupported_grant_type` | Requested grant type is unsupported |
| `invalid_scope` | Requested scope is invalid or exceeds permitted access |
| `access_denied` | Resource owner or authorization server denied the request |

Example:

```json
{
  "error": "invalid_grant",
  "error_description": "Authorization grant is invalid or expired"
}
```

Avoid returning sensitive internal information in error descriptions.

# 🗁 OAuth Security Best Practices

* Use Authorization Code Flow with PKCE for user-facing clients.
* Use the Client Credentials Grant for appropriate machine-to-machine access.
* Avoid the Implicit Grant.
* Do not use the Resource Owner Password Credentials Grant.
* Require HTTPS.
* Register exact redirect URIs.
* Validate `state`.
* Use PKCE with S256.
* Protect confidential client credentials.
* Apply least-privilege scopes.
* Use short-lived access tokens.
* Protect refresh tokens.
* Implement refresh-token rotation where appropriate.
* Validate access tokens at resource servers.
* Protect token, introspection, and revocation endpoints.
* Monitor suspicious authorization activity.
* Follow current OAuth security best practices.

# 🗁 Implementing an OAuth 2.0 Client with Node.js

For production OAuth integrations, use a maintained OAuth client library rather than manually implementing every protocol detail.

A library can handle authorization URLs, PKCE, token exchange, and protocol-specific validation.

Example using the `openid-client` package with its modern API:

```bash
npm install openid-client
```

The following example illustrates an OAuth authorization-code client using an authorization-server configuration.

```javascript
import * as client from "openid-client";
import { randomBytes } from "node:crypto";

const issuer = new URL("https://auth.example.com");

const config = await client.discovery(
  issuer,
  process.env.OAUTH_CLIENT_ID,
  process.env.OAUTH_CLIENT_SECRET
);

const codeVerifier = client.randomPKCECodeVerifier();

const codeChallenge =
  await client.calculatePKCECodeChallenge(codeVerifier);

const state = randomBytes(32).toString("base64url");

const authorizationUrl = client.buildAuthorizationUrl(
  config,
  {
    redirect_uri: "https://app.example.com/callback",
    scope: "profile:read",
    response_type: "code",
    code_challenge: codeChallenge,
    code_challenge_method: "S256",
    state
  }
);

console.log(authorizationUrl.href);
```

In a complete application:

* Store the verifier and state in a protected, short-lived authorization transaction.
* Redirect the user's browser to the authorization URL.
* Receive the authorization response at the registered callback.
* Validate the returned state against the stored value.
* Exchange the authorization code using the original verifier.
* Validate the resulting tokens according to their intended use.
* Store credentials securely.

The example demonstrates the client-side preparation stage, not a complete production login implementation.

For a public client, omit client-secret authentication and configure the client registration appropriately.

# 🗁 OAuth 2.0 Standards and Specifications

OAuth 2.0 is not defined by a single specification alone.

Important standards include:

| Specification | Purpose |
| --- | --- |
| RFC 6749 | OAuth 2.0 Authorization Framework |
| RFC 6750 | OAuth 2.0 Bearer Token Usage |
| RFC 7009 | OAuth 2.0 Token Revocation |
| RFC 7662 | OAuth 2.0 Token Introspection |
| RFC 7636 | Proof Key for Code Exchange (PKCE) |
| RFC 8414 | OAuth 2.0 Authorization Server Metadata |
| RFC 8705 | OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens |
| RFC 9700 | Best Current Practice for OAuth 2.0 Security |

RFC 9700 provides important modern security guidance for OAuth deployments.

When implementing OAuth, follow the current security recommendations rather than relying exclusively on older examples.

# 🗁 Common OAuth 2.0 Mistakes

| Mistake | Better Approach |
| --- | --- |
| Using implicit flow for new applications | Use Authorization Code with PKCE |
| Using password grant | Use a modern authorization flow |
| Exposing client secrets | Keep secrets on trusted servers |
| Skipping PKCE | Use PKCE with S256 |
| Ignoring state validation | Validate authorization-response correlation |
| Accepting arbitrary redirect URIs | Register exact redirect URIs |
| Requesting excessive permissions | Use least-privilege scopes |
| Assuming every access token is a JWT | Validate tokens using the appropriate mechanism |
| Treating OAuth as authentication | Use OpenID Connect for standardized login |
| Assuming refresh-token revocation invalidates all access tokens | Define access-token revocation separately |
| Implementing token endpoints without protocol validation | Use maintained libraries and follow the specifications |

# 🗁 Key Takeaways

* OAuth 2.0 is an authorization framework for delegated access.
* It defines interactions between resource owners, clients, authorization servers, and resource servers.
* Authorization Code Flow with PKCE is the recommended approach for modern user-facing applications.
* Client Credentials is appropriate for machine-to-machine authorization.
* Public clients cannot securely maintain client secrets.
* The Implicit Grant and Resource Owner Password Credentials Grant should not be used in new applications.
* Scopes represent requested and granted permissions.
* Access tokens may be JWTs or opaque strings.
* Token introspection supports centralized validation.
* Token revocation allows credentials to be invalidated.
* Refresh tokens require secure storage and lifecycle management.
* OAuth and OpenID Connect serve different purposes.
* RFC 9700 provides modern OAuth security best practices.
