# Authorization Code Flow

The Authorization Code Flow is an OAuth 2.0 authorization flow that allows a client application to obtain access tokens through an authorization code issued by an authorization server.

Instead of returning an access token directly through the browser redirect, the authorization server returns a temporary authorization code.

The client exchanges this code at the token endpoint to obtain an access token and, when supported, a refresh token.

For modern applications, the Authorization Code Flow should be combined with Proof Key for Code Exchange (PKCE).

This flow is widely used by:

* Server-side web applications.
* Single-page applications.
* Native mobile applications.
* Desktop applications.
* Applications integrating with external identity providers.

# 🗁 Why Authorization Code Flow Is Important

The Authorization Code Flow separates the browser-based authorization interaction from the token exchange.

This provides several security advantages:

* Access tokens are not directly returned in the authorization redirect.
* Authorization codes are short-lived.
* Authorization codes are single-use.
* PKCE protects against authorization-code interception.
* Confidential clients can authenticate at the token endpoint.
* The client can receive access and refresh tokens through a controlled exchange.

The flow also supports delegated authorization without requiring the client to collect the user's password.

# 🗁 Authorization Code Flow Architecture

The flow involves four primary OAuth roles:

* **Resource Owner:** The user granting permission.
* **Client:** The application requesting authorization.
* **Authorization Server:** The server issuing authorization codes and tokens.
* **Resource Server:** The API hosting protected resources.

Architecture:

```text
                  Resource Owner
                        |
                        | Uses Application
                        v
                  Client Application
                        |
                        | Authorization Request
                        v
                 Authorization Server
                        |
                        | Authentication
                        | Authorization Consent
                        v
                  Resource Owner
                        |
                        | Grants Permission
                        v
                 Authorization Server
                        |
                        | Authorization Code
                        v
                  Client Application
                        |
                        | Token Exchange
                        v
                 Authorization Server
                        |
                        | Access Token
                        v
                  Client Application
                        |
                        | Protected API Request
                        v
                   Resource Server
                        |
                        | Validates Access Token
                        v
                  Protected Resource
```

# 🗁 Complete Authorization Code Flow

The Authorization Code Flow consists of several stages.

**Authorization Transaction Initialization**

The client prepares an authorization transaction.

It generates:

* A `state` value.
* A PKCE `code_verifier`.
* A corresponding PKCE `code_challenge`.

The client securely stores the transaction data until the authorization response arrives.

**Authorization Request**

The client redirects the user's browser to the authorization endpoint.

Example:

```http
GET /oauth/authorize?
  response_type=code&
  client_id=web-client-123&
  redirect_uri=https%3A%2F%2Fapp.example.com%2Fauth%2Fcallback&
  scope=profile%3Aread%20orders%3Aread&
  state=RANDOM_STATE&
  code_challenge=PKCE_CHALLENGE&
  code_challenge_method=S256 HTTP/1.1

Host: auth.example.com
```

The authorization server validates the request.

**User Authentication**

If the user does not already have an authenticated session, the authorization server requests authentication.

The user authenticates directly with the authorization server.

The client application should never collect the user's authorization-server password as part of this flow.

**User Authorization**

The authorization server determines whether the requested permissions can be granted.

Depending on the provider and existing consent, the user may be asked to approve the requested scopes.

Example:

```text
Application: Example Calendar

Requested permissions:
- Read calendar events
- Read profile information

[Approve] [Deny]
```

The authorization server records the resulting authorization decision.

**Authorization Code Response**

After successful authorization, the authorization server redirects the browser to the registered redirect URI.

Example:

```http
HTTP/1.1 302 Found

Location: https://app.example.com/auth/callback
  ?code=AUTHORIZATION_CODE
  &state=RANDOM_STATE
```

The authorization code is a temporary credential.

It is not an access token and cannot normally be used directly to access protected resources.

**State Validation**

The client receives the authorization response and compares the returned state with the state generated for the original transaction.

Example:

```javascript
if (returnedState !== storedState) {
  throw new Error("Invalid OAuth state");
}
```

If the values do not match, the authorization response must be rejected.

The client must also handle authorization errors returned by the authorization server.

**Authorization Code Exchange**

The client sends the authorization code to the token endpoint.

It includes the original PKCE verifier.

Example:

```http
POST /oauth/token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=AUTHORIZATION_CODE&
redirect_uri=https://app.example.com/auth/callback&
client_id=web-client-123&
code_verifier=ORIGINAL_CODE_VERIFIER
```

For confidential clients, client authentication is also required according to the registered client-authentication method.

The authorization server validates:

* Authorization code.
* Code expiration.
* Code reuse.
* Client identity.
* Redirect URI.
* PKCE verifier.
* Authorization grant status.

**Token Response**

If validation succeeds, the authorization server returns tokens.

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

The response may omit the refresh token when the authorization server does not issue one.

**Access Protected Resources**

The client sends the access token to the resource server.

Example:

```http
GET /api/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN_VALUE
```

The resource server validates the access token and checks whether the requested operation is permitted.

# 🗁 Authorization Request Parameters

The authorization endpoint accepts several parameters.

| Parameter | Required | Purpose |
| --- | --- | --- |
| `response_type` | Yes | Requests the authorization-code response using `code` |
| `client_id` | Yes | Identifies the registered client |
| `redirect_uri` | Conditional | Identifies the registered callback destination |
| `scope` | Optional | Requests specific permissions |
| `state` | Recommended | Correlates the request and response and helps prevent CSRF |
| `code_challenge` | Required with PKCE | Provides the derived PKCE challenge |
| `code_challenge_method` | Required with PKCE | Defines the challenge method, normally `S256` |

Example:

```text
response_type=code
client_id=web-client-123
redirect_uri=https://app.example.com/auth/callback
scope=profile:read orders:read
state=RANDOM_STATE
code_challenge=PKCE_CHALLENGE
code_challenge_method=S256
```

The authorization server must validate all applicable request parameters.

# 🗁 Authorization Code Response Parameters

After authorization, the authorization server redirects the user agent to the client.

A successful response includes:

| Parameter | Purpose |
| --- | --- |
| `code` | Temporary authorization code |
| `state` | Returns the original state value |

Example:

```text
https://app.example.com/auth/callback
  ?code=AUTHORIZATION_CODE
  &state=RANDOM_STATE
```

An unsuccessful response may contain:

| Parameter | Purpose |
| --- | --- |
| `error` | Identifies the authorization error |
| `error_description` | Optional human-readable description |
| `error_uri` | Optional reference to additional error information |
| `state` | Correlates the response with the original request |

Example:

```text
https://app.example.com/auth/callback
  ?error=access_denied
  &state=RANDOM_STATE
```

The client must validate state for error responses as well.

# 🗁 Authorization Code Properties

An authorization code is a temporary credential used to obtain tokens.

It has important security properties:

* It is short-lived.
* It is intended for a specific client.
* It is associated with a redirect URI.
* It is exchanged at the token endpoint.
* It should be single-use.
* It is protected by PKCE when PKCE is used.
* It must not be treated as an access token.

The authorization server should invalidate the code after a successful exchange.

Reusing an authorization code must be rejected.

# 🗁 PKCE Integration

PKCE protects the authorization-code exchange by requiring the client to prove possession of the original verifier.

The process involves two values:

**Code Verifier**

A cryptographically random string generated by the client.

**Code Challenge**

A transformed version of the verifier sent during the authorization request.

With S256:

```text
code_challenge =
BASE64URL(SHA256(code_verifier))
```

The client later sends the original verifier during the token request.

The authorization server calculates the challenge again and compares it with the original challenge.

```text
Client
  |
  | Generate code_verifier
  |
  | Calculate SHA256
  v
code_challenge
  |
  | Authorization Request
  v
Authorization Server
  |
  | Stores challenge
  |
  | Issues Authorization Code
  v
Client
  |
  | Sends code + code_verifier
  v
Authorization Server
  |
  | Recalculates challenge
  | Compares values
  v
Token Issued
```

PKCE prevents an attacker who intercepts an authorization code from exchanging it without the corresponding verifier.

# 🗁 Generating PKCE Values in Node.js

Node.js provides cryptographic utilities through `node:crypto`.

Example:

```javascript
import {
  createHash,
  randomBytes
} from "node:crypto";

function base64url(buffer) {
  return buffer
    .toString("base64")
    .replace(/=/g, "")
    .replace(/\+/g, "-")
    .replace(/\//g, "_");
}

export function generatePKCE() {
  const codeVerifier = randomBytes(32).toString("base64url");

  const codeChallenge = base64url(
    createHash("sha256")
      .update(codeVerifier)
      .digest()
  );

  return {
    codeVerifier,
    codeChallenge,
    codeChallengeMethod: "S256"
  };
}
```

The generated verifier must be stored securely and associated with the corresponding authorization transaction.

Do not reuse a verifier across independent authorization transactions.

# 🗁 State Parameter and CSRF Protection

The `state` parameter correlates an authorization response with the request that initiated it.

Without proper correlation, an attacker may attempt to inject an authorization response into another user's browser session.

Generate an unpredictable value:

```javascript
import { randomBytes } from "node:crypto";

export function generateState() {
  return randomBytes(32).toString("base64url");
}
```

Store it in a short-lived transaction record associated with the initiating browser session.

On callback:

```javascript
export function validateState(returnedState, storedState) {
  if (
    typeof returnedState !== "string" ||
    typeof storedState !== "string" ||
    returnedState !== storedState
  ) {
    throw new Error("OAuth state validation failed");
  }
}
```

A production implementation should also:

* Expire unused authorization transactions.
* Reject missing state when it is required by the client design.
* Prevent transaction reuse.
* Protect transaction storage.
* Bind the transaction to the initiating browser session.

PKCE provides additional protection, but state validation remains an important transaction-correlation control.

# 🗁 Redirect URI Security

The redirect URI is where the authorization server sends the authorization response.

Example:

```text
https://app.example.com/auth/callback
```

The authorization server should compare the requested URI against the registered redirect URI using the applicable exact matching requirements.

Security practices:

* Register specific redirect URIs.
* Use HTTPS in production.
* Avoid wildcard redirect matching.
* Do not accept arbitrary callback URLs.
* Avoid open redirect vulnerabilities.
* Do not forward authorization codes to untrusted destinations.
* Ensure callback endpoints are protected against code leakage.

An open redirector can allow an attacker to manipulate where a browser is sent after authorization.

# 🗁 Client Types and Authorization Code Flow

The Authorization Code Flow supports both public and confidential clients.

**Confidential Clients**

Examples:

* Traditional server-rendered applications.
* Backend web applications.
* Server-side integrations.

A confidential client can protect credentials and authenticate at the token endpoint.

**Public Clients**

Examples:

* Single-page applications.
* Native mobile applications.
* Desktop applications distributed to users.

Public clients cannot safely protect a client secret.

They should use PKCE and must not rely on an embedded client secret for authentication.

# 🗁 Server-Side Web Application Flow

A server-side application can keep OAuth tokens on the backend.

Example architecture:

```text
Browser
   |
   | Starts Login
   v
Backend Application
   |
   | Redirects Browser
   v
Authorization Server
   |
   | Authorization Code
   v
Backend Callback
   |
   | Exchanges Code
   v
Authorization Server
   |
   | Access + Refresh Tokens
   v
Backend Application
   |
   | Secure Session Cookie
   v
Browser
```

The backend stores tokens securely and creates an application session.

The browser receives a session cookie rather than direct access to the OAuth tokens.

Recommended cookie attributes:

```http
Set-Cookie: session=SESSION_VALUE;
  HttpOnly;
  Secure;
  SameSite=Lax;
  Path=/
```

The exact cookie configuration depends on the application's domain and cross-site requirements.

A Backend-for-Frontend architecture can provide similar protection for browser-based applications.

# 🗁 Single-Page Application Flow

A Single-Page Application (SPA) executes application code in the browser.

A SPA is a public OAuth client because its source code and embedded configuration are accessible to users.

A modern SPA can use Authorization Code Flow with PKCE.

Simplified architecture:

```text
Browser SPA
    |
    | Authorization Request + PKCE
    v
Authorization Server
    |
    | Authorization Code
    v
Browser SPA
    |
    | Token Exchange + Verifier
    v
Authorization Server
    |
    | Access Token
    v
Browser SPA
    |
    | API Request
    v
Resource Server
```

The application must protect its token storage against XSS and other browser threats.

For applications requiring stronger isolation of tokens, a BFF architecture can keep OAuth tokens outside the browser.

# 🗁 Native Mobile Application Flow

Native mobile applications should use an external user agent for authorization.

Commonly, this means the system browser or an approved platform authentication session.

A mobile application should not collect the authorization server's password directly.

Recommended practices:

* Use Authorization Code Flow with PKCE.
* Use an external browser or platform authentication session.
* Register appropriate redirect URIs.
* Protect PKCE transaction data.
* Store tokens in platform secure storage.
* Validate the authorization response.
* Avoid embedding client secrets.

For native applications, redirect URI handling must follow the platform's security recommendations.

# 🗁 Token Exchange in Node.js with openid-client

The `openid-client` package provides OAuth and OpenID Connect client functionality.

Installation:

```bash
npm install openid-client
```

Example authorization setup:

```javascript
import * as client from "openid-client";
import { randomBytes } from "node:crypto";

const config = await client.discovery(
  new URL("https://auth.example.com"),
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
    redirect_uri: "https://app.example.com/auth/callback",
    response_type: "code",
    scope: "profile:read",
    code_challenge: codeChallenge,
    code_challenge_method: "S256",
    state
  }
);
```

The application redirects the browser to `authorizationUrl`.

The state and verifier should be stored in a protected, short-lived transaction record.

For the callback, the library provides a callback-processing API that validates the response and performs the code exchange.

Example:

```javascript
const currentUrl = new URL(
  "https://app.example.com/auth/callback?code=AUTHORIZATION_CODE&state=RETURNED_STATE"
);

const tokens = await client.authorizationCodeGrant(
  config,
  currentUrl,
  {
    pkceCodeVerifier: storedCodeVerifier,
    expectedState: storedState
  }
);
```

In a real application, `currentUrl` must be constructed from the actual trusted callback request, and the stored values must come from the matching authorization transaction.

The example assumes the registered client configuration and redirect URI match the authorization request.

The returned token set should be handled and stored according to the application's security architecture.

# 🗁 Common Authorization Code Flow Errors

| Error | Meaning | Recommended Handling |
| --- | --- | --- |
| `invalid_request` | Missing or malformed request parameters | Correct the authorization request |
| `unauthorized_client` | Client cannot use the requested response type or grant | Verify client registration |
| `access_denied` | User or authorization server denied authorization | Handle cancellation gracefully |
| `invalid_scope` | Requested scope is invalid | Request supported scopes |
| `invalid_grant` | Authorization code is invalid, expired, or already used | Start a new authorization transaction |
| `invalid_client` | Client authentication failed | Verify client credentials and authentication method |
| `invalid_redirect_uri` | Redirect URI is invalid or not registered | Correct the registered URI |
| `invalid_code_verifier` | PKCE verification failed | Verify transaction storage and verifier handling |

Do not expose authorization codes, tokens, client secrets, or internal authorization details in error messages.

# 🗁 Common Authorization Code Flow Security Mistakes

| Mistake | Security Impact | Better Approach |
| --- | --- | --- |
| Returning access tokens directly in redirects | Increased token exposure | Exchange authorization codes at the token endpoint |
| Omitting PKCE | Intercepted codes may be exchanged | Use PKCE with S256 |
| Skipping state validation | Authorization response injection risks | Validate the original transaction state |
| Reusing authorization codes | Code replay | Enforce single-use authorization codes |
| Accepting arbitrary redirect URIs | Authorization code leakage | Register and validate exact redirect URIs |
| Embedding client secrets in SPAs | Credential exposure | Treat browser applications as public clients |
| Storing OAuth tokens in insecure browser storage | Token theft through XSS | Use secure storage or a BFF |
| Logging authorization codes | Credential leakage | Redact authorization-related credentials |
| Ignoring authorization errors | Incorrect application state | Handle error responses explicitly |
| Accepting callbacks without transaction validation | Login and authorization confusion | Bind callbacks to short-lived transactions |

# 🗁 Authorization Code Flow Checklist

**Authorization Request**

* [ ] Use `response_type=code`.
* [ ] Send the registered redirect URI.
* [ ] Generate a cryptographically random state value.
* [ ] Generate a unique PKCE verifier.
* [ ] Use the S256 challenge method.
* [ ] Request only necessary scopes.

**Authorization Response**

* [ ] Validate the returned state.
* [ ] Handle authorization errors.
* [ ] Reject missing or unexpected parameters.
* [ ] Reject reused or expired transactions.
* [ ] Protect authorization codes from logging and leakage.

**Token Exchange**

* [ ] Use HTTPS.
* [ ] Send the authorization code to the token endpoint.
* [ ] Include the original PKCE verifier.
* [ ] Authenticate confidential clients appropriately.
* [ ] Use the original registered redirect URI.
* [ ] Reject failed or repeated exchanges.

**Token Management**

* [ ] Protect access tokens.
* [ ] Protect refresh tokens.
* [ ] Apply appropriate expiration policies.
* [ ] Implement refresh-token rotation where appropriate.
* [ ] Store credentials securely.
* [ ] Validate access tokens at resource servers.

# 🗁 Key Takeaways

* Authorization Code Flow is an OAuth 2.0 flow for obtaining access tokens through an authorization code.
* The authorization server returns a temporary code instead of returning the access token directly through the browser redirect.
* The client exchanges the authorization code at the token endpoint.
* Authorization codes should be short-lived and single-use.
* PKCE protects the code exchange against interception.
* Use the S256 PKCE challenge method.
* Validate the `state` parameter to correlate authorization transactions.
* Register exact redirect URIs.
* Confidential clients can authenticate at the token endpoint.
* Public clients must not rely on embedded client secrets.
* Server-side applications can keep tokens outside the browser using a backend session or BFF architecture.
* Native applications should use an external browser or platform authentication session.
* Secure token storage, transport, validation, and revocation remain essential after authorization.
