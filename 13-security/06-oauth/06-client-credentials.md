# OAuth 2.0 Client Credentials Grant

The **Client Credentials Grant** is an OAuth 2.0 grant type designed for machine-to-machine (M2M) communication.

It allows a confidential client to obtain an access token using its own credentials and access protected resources under its own identity.

Unlike interactive OAuth flows, this grant does not involve an end user authenticating or approving access during the token request.

Typical use cases include:

* Backend services communicating with other backend services.
* Microservices accessing protected APIs.
* Scheduled jobs calling external APIs.
* Automated integrations.
* Server-to-server data synchronization.
* Internal platform services accessing shared resources.

# 🗁 How Client Credentials Grant Works

The client authenticates directly with the authorization server using its registered credentials.

The authorization server validates the client and issues an access token with the permitted scopes.

The client then presents that token to the resource server.

```mermaid
sequenceDiagram
    participant C as Backend Client
    participant AS as Authorization Server
    participant RS as Resource Server

    C->>AS: Authenticate and request access token
    AS->>AS: Validate client credentials and permissions
    AS-->>C: Return access token
    C->>RS: API request with Bearer token
    RS->>RS: Validate token and permissions
    RS-->>C: Return protected resource
```

# 🗁 Client Credentials Grant Request

The client sends a token request to the authorization server.

Example using HTTP Basic client authentication:

```http
POST /token HTTP/1.1
Host: auth.example.com
Authorization: Basic BASE64_CLIENT_CREDENTIALS
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=orders.read%20inventory.read
```

The important parameters are:

| Parameter | Description |
|---|---|
| `grant_type` | Must be `client_credentials` |
| `scope` | Optional requested permissions |
| `client_id` | Identifies the registered client when required by the authentication method |
| Client authentication | Proves the identity of the confidential client |

The exact client authentication mechanism depends on the authorization server's supported configuration.

# 🗁 Token Response

A successful token request typically returns an access token.

Example:

```json
{
  "access_token": "ACCESS_TOKEN_VALUE",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "orders.read inventory.read"
}
```

Response fields:

| Field | Description |
|---|---|
| `access_token` | Credential used to access protected resources |
| `token_type` | Token presentation type, commonly `Bearer` |
| `expires_in` | Token lifetime in seconds |
| `scope` | Granted scopes, when returned |

The access token may be opaque or a JWT. The client should treat it as an opaque credential unless the authorization server explicitly documents its format and intended use.

# 🗁 Client Authentication Methods

The authorization server must authenticate confidential clients according to its registration and policy.

Common methods include:

**Client Secret Basic**

The client sends its ID and secret using HTTP Basic authentication.

```http
Authorization: Basic BASE64_ENCODED_CREDENTIALS
```

This is a commonly supported method for confidential clients.

**Client Secret Post**

The client sends its credentials in the request body.

```http
POST /token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&
client_id=service-client&
client_secret=CLIENT_SECRET
```

This method is supported by some authorization servers, but HTTP Basic or stronger authentication methods are generally preferable when available.

Never place client credentials in a URL query string.

**Private Key JWT**

The client creates a signed JWT assertion using a private key.

The authorization server validates the assertion using the corresponding registered public key.

This avoids sending a reusable shared client secret with every token request.

**Mutual TLS (mTLS)**

The client authenticates using a TLS client certificate.

The authorization server validates the certificate and associates it with the registered client.

mTLS can also support certificate-bound access tokens when the authorization server and resource server implement that capability.

# 🗁 Client Credentials Versus User-Based Authorization

Client Credentials represents the client itself, not an end user.

| Characteristic | Client Credentials | Authorization Code |
|---|---|---|
| Primary purpose | Machine-to-machine access | User-delegated access |
| User interaction | Not required | Usually required |
| User authentication | Not involved in the grant | Performed by authorization server |
| Client type | Confidential client | Public or confidential client |
| Client authentication | Required | Depends on client type and configuration |
| Authorization code | Not used | Used |
| PKCE | Not applicable to this grant | Recommended |
| Typical use | Backend services | Web, mobile, and browser applications |

A service account may represent a workload identity, but it should not be confused with an actual human user's account.

# 🗁 Scope and Permission Management

Scopes define the permissions requested by the client.

Example:

```text
orders.read
orders.write
inventory.read
inventory.update
reports.generate
```

A client might request:

```text
scope=orders.read inventory.read
```

The authorization server should grant only the permissions permitted by the client's registration and policy.

Follow the principle of least privilege:

* Give each service only the scopes it needs.
* Avoid broad administrative scopes.
* Separate read and write permissions.
* Use resource-specific permissions where supported.
* Review and revoke unused permissions.
* Validate permissions at the resource server.

A valid access token does not automatically authorize every operation. The resource server must enforce its own authorization rules.

# 🗁 Audience Restriction

An access token should be intended for the resource server that receives it.

For example:

```json
{
  "iss": "https://auth.example.com",
  "sub": "inventory-service",
  "aud": "https://api.example.com/inventory",
  "scope": "inventory.read",
  "exp": 1893456000
}
```

The resource server should validate the token's audience when the token format and authorization-server profile provide that information.

Audience restriction reduces the risk of a token issued for one service being accepted by another unrelated service.

# 🗁 Client Credentials Grant with cURL

Example using HTTP Basic authentication:

```bash
curl --request POST \
  --url https://auth.example.com/token \
  --user "$CLIENT_ID:$CLIENT_SECRET" \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "scope=orders.read"
```

The environment variables should be supplied through a protected deployment or secret-management mechanism.

Avoid hardcoding credentials in shell scripts, source repositories, container images, or command histories.

# 🗁 Using the Access Token

After receiving the token, the client includes it in API requests.

```bash
curl --request GET \
  --url https://api.example.com/orders \
  --header "Authorization: Bearer $ACCESS_TOKEN"
```

The resource server validates the token before returning protected data.

For bearer tokens, possession is sufficient to use the token. Therefore, protect it from unauthorized disclosure.

# 🗁 Node.js Client Example

The following example illustrates a server-side client obtaining an access token.

In production, prefer a maintained OAuth library or provider SDK that supports the authorization server's authentication requirements.

```javascript
const tokenUrl = "https://auth.example.com/token";

async function getAccessToken() {
  const clientId = process.env.OAUTH_CLIENT_ID;
  const clientSecret = process.env.OAUTH_CLIENT_SECRET;

  if (!clientId || !clientSecret) {
    throw new Error("OAuth client credentials are not configured");
  }

  const credentials = Buffer
    .from(`${clientId}:${clientSecret}`)
    .toString("base64");

  const body = new URLSearchParams({
    grant_type: "client_credentials",
    scope: "orders.read",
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
    throw new Error(
      `Token request failed with status ${response.status}`
    );
  }

  const token = await response.json();

  if (!token.access_token) {
    throw new Error("Authorization server returned no access token");
  }

  return token;
}
```

Important implementation considerations:

* Use HTTPS.
* Configure credentials outside source code.
* Validate the response.
* Handle network failures and OAuth errors.
* Avoid logging the access token or client secret.
* Apply appropriate timeout and retry policies.
* Do not blindly retry every failed token request.

# 🗁 Calling a Protected API with Node.js

```javascript
async function getOrders(accessToken) {
  const response = await fetch(
    "https://api.example.com/orders",
    {
      headers: {
        Authorization: `Bearer ${accessToken}`,
      },
    }
  );

  if (!response.ok) {
    throw new Error(
      `API request failed with status ${response.status}`
    );
  }

  return response.json();
}
```

Usage:

```javascript
async function main() {
  const token = await getAccessToken();

  const orders = await getOrders(token.access_token);

  console.log("Orders retrieved:", orders.length);
}

main().catch((error) => {
  console.error("Integration failed:", error.message);
});
```

In production, do not expose sensitive response data through logs. Also, handle token expiration and authorization failures deliberately.

# 🗁 Express API Resource Server Example

A resource server must validate the access token before serving protected resources.

The following example assumes a JWT access-token profile and a maintained JWT verification library. The issuer, audience, and key configuration must match the authorization server.

```javascript
import express from "express";
import { createRemoteJWKSet, jwtVerify } from "jose";

const app = express();

const issuer = "https://auth.example.com";
const audience = "https://api.example.com";

const jwks = createRemoteJWKSet(
  new URL(`${issuer}/.well-known/jwks.json`)
);

async function authenticateToken(req, res, next) {
  const authorization = req.headers.authorization;

  if (!authorization?.startsWith("Bearer ")) {
    return res.status(401).json({
      error: "unauthorized",
    });
  }

  const token = authorization.slice(7);

  try {
    const { payload } = await jwtVerify(token, jwks, {
      issuer,
      audience,
      algorithms: ["RS256"],
    });

    req.auth = payload;
    next();
  } catch {
    return res.status(401).json({
      error: "invalid_token",
    });
  }
}

function requireScope(requiredScope) {
  return (req, res, next) => {
    const scopes = String(req.auth?.scope || "")
      .split(" ")
      .filter(Boolean);

    if (!scopes.includes(requiredScope)) {
      return res.status(403).json({
        error: "insufficient_scope",
      });
    }

    next();
  };
}

app.get(
  "/orders",
  authenticateToken,
  requireScope("orders.read"),
  (req, res) => {
    res.json({
      message: "Authorized access",
    });
  }
);

app.listen(3000);
```

This example is appropriate only when the authorization server issues JWT access tokens using the configured signing algorithm and JWKS endpoint.

For opaque tokens, use the authorization server's token introspection mechanism or another documented validation method.

A production implementation should also validate the token profile and required claims, handle key rotation, and enforce resource-specific authorization.

# 🗁 Access Token Lifecycle

The Client Credentials Grant generally uses short-lived access tokens.

When a token expires, the client requests another access token using its client credentials.

```mermaid
flowchart TD
    A[Service needs API access] --> B{Valid access token available?}
    B -->|Yes| C[Call protected API]
    B -->|No| D[Authenticate client]
    D --> E[Request access token]
    E --> F{Token issued?}
    F -->|Yes| G[Store token securely]
    G --> C
    F -->|No| H[Handle OAuth error]
    C --> I{Token still valid?}
    I -->|Yes| J[Continue service operation]
    I -->|No| D
```

The client may cache the token until shortly before expiration to avoid unnecessary token requests.

Token caching should be scoped to the client identity, authorization server, audience, and granted permissions.

# 🗁 Refresh Tokens in Client Credentials

Refresh tokens are generally not issued for the Client Credentials Grant.

The client can authenticate again and request a new access token when the current token expires.

This is different from user-delegated flows, where refresh tokens may be used to maintain delegated authorization.

Do not assume a refresh token will be available for a Client Credentials implementation.

# 🗁 Token Caching and Concurrency

Backend applications may have many concurrent requests that require the same access token.

Requesting a new token for every API call creates unnecessary load and can trigger authorization-server rate limits.

A better approach is to:

* Cache tokens until shortly before expiration.
* Reuse tokens only for matching client, audience, and scopes.
* Refresh the cached token before it expires.
* Coordinate concurrent token requests.
* Avoid storing tokens in shared caches without appropriate access controls.
* Handle invalid-token responses and authorization-server outages.

A distributed service may use a centralized secure cache, provided access to it is restricted.

# 🗁 Error Handling

Common OAuth token endpoint errors include:

| Error | Meaning |
|---|---|
| `invalid_request` | Request is missing a required parameter or is malformed |
| `invalid_client` | Client authentication failed |
| `unauthorized_client` | Client is not authorized to use this grant |
| `invalid_scope` | Requested scope is invalid, unknown, or exceeds policy |
| `unsupported_grant_type` | Grant type is not supported |

The client should distinguish authentication failures, configuration problems, rate limits, and temporary network failures.

Do not repeatedly retry invalid credentials or unsupported grant types.

# 🗁 Security Best Practices

**Client credentials**

* Use confidential clients.
* Store secrets in a dedicated secret manager or protected deployment configuration.
* Never commit client secrets to source control.
* Never put credentials in URLs.
* Prefer asymmetric client authentication or workload identity where supported.
* Rotate credentials according to organizational policy.
* Revoke compromised credentials immediately.

**Access tokens**

* Use short-lived access tokens.
* Restrict token audiences.
* Request only necessary scopes.
* Validate tokens at the resource server.
* Protect tokens in memory and secure caches.
* Avoid logging tokens.
* Use sender-constrained tokens, such as mTLS-bound tokens or DPoP, where supported and appropriate.

**Service architecture**

* Give each workload a distinct identity.
* Avoid sharing one client credential across unrelated services.
* Separate development, staging, and production clients.
* Monitor token issuance and unusual API access.
* Apply rate limits and resource-level authorization.
* Use HTTPS for all communication.
* Review permissions regularly.

# 🗁 Common Implementation Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Using a public client | No reliable way to protect client credentials | Register a confidential client |
| Sharing one secret across services | Expands the impact of compromise | Use separate workload identities |
| Requesting excessive scopes | Unnecessary access | Apply least privilege |
| Using tokens for the wrong API | Cross-resource token misuse | Validate audience |
| Hardcoding credentials | Credential leakage | Use secret management |
| Requesting a token for every API call | Excessive authorization-server load | Cache tokens securely |
| Assuming every token is a JWT | Incorrect validation logic | Follow the documented token format |
| Assuming refresh tokens are issued | Incorrect token lifecycle design | Request a new access token |
| Treating client identity as user identity | Incorrect authorization decisions | Model workload and user identities separately |

# 🗁 When to Use Client Credentials

Use this grant when:

* A backend service needs to call another backend service.
* A scheduled process needs API access.
* A service integration acts under its own identity.
* No end-user delegation is required.

Do not use it when an application needs to access resources on behalf of a signed-in user. Use an appropriate delegated authorization flow instead.

# 🗁 Summary

The OAuth 2.0 Client Credentials Grant provides a standardized way for confidential clients to obtain access tokens using their own identities.

It is well suited to server-to-server communication, microservices, automated integrations, and background workloads.

Its security depends on strong client authentication, carefully scoped permissions, secure credential management, appropriate token validation, and controlled token lifecycles.

**Remember:** Client Credentials represents the application or workload itself. It does not represent an end user's delegated authorization.

# 🗁 References

* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705)
* [RFC 7523 — JSON Web Token (JWT) Profile for OAuth 2.0 Client Authentication and Authorization Grants](https://www.rfc-editor.org/rfc/rfc7523)
* [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662)
