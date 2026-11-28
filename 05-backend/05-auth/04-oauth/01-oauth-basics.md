# OAuth Basics

OAuth (Open Authorization) is an authorization framework that allows applications to access protected resources on behalf of a user or another entity without requiring the application to know the user's password.

OAuth is commonly used when an application needs permission to access resources managed by another service.

For example, a calendar application may request permission to read a user's calendar from an external provider.

Instead of collecting the user's password, the calendar application uses an authorization flow to obtain an access token.

That token allows the application to access only the resources and permissions granted by the authorization server.

OAuth is primarily an authorization framework. Authentication is handled through additional mechanisms, such as OpenID Connect.

# 🗁 What Is OAuth?

OAuth is a standardized framework for delegated authorization.

It defines how a client can obtain limited access to protected resources using tokens issued by an authorization server.

Consider an application that wants to access a user's cloud storage.

Without OAuth, the application might ask for the user's account password.

This creates serious security problems:

* The application receives the user's password.
* The user must trust the application with full account credentials.
* The application may gain broader access than necessary.
* Revoking access becomes difficult.
* Password changes can break integrations.

OAuth solves this by allowing the user to authorize limited access without sharing their password with the client application.

# 🗁 Why OAuth Is Needed

OAuth is useful when multiple applications and services need to communicate securely.

Common use cases include:

* Signing in through an identity provider when combined with OpenID Connect.
* Connecting third-party applications to external APIs.
* Delegating access to cloud storage.
* Integrating calendar and email services.
* Authorizing mobile applications to access backend APIs.
* Allowing services to communicate without user interaction.
* Granting limited access to specific resources.

OAuth supports delegated authorization while keeping the resource owner's credentials under the control of the authorization server.

# 🗁 OAuth Roles

OAuth defines several important roles.

**Resource Owner**

The resource owner is the entity that can grant access to a protected resource.

In many user-facing applications, the resource owner is the user.

Example:

```text
A user who owns a cloud storage account.
```

**Client**

The client is the application requesting access to protected resources.

Examples:

* Web application.
* Mobile application.
* Desktop application.
* Backend service.

The client may be a confidential or public client, depending on its ability to protect credentials.

**Authorization Server**

The authorization server authenticates the resource owner when required, obtains authorization, and issues access tokens.

Examples include dedicated identity and authorization services.

**Resource Server**

The resource server hosts protected resources and accepts valid access tokens.

Examples:

* User profile API.
* Cloud storage API.
* Payment API.
* Calendar API.

# 🗁 OAuth Architecture

A typical OAuth architecture contains these components:

```text
              Resource Owner
                    |
                    | Grants Authorization
                    v
              Authorization Server
                    |
                    | Issues Access Token
                    v
                  Client
                    |
                    | Access Token
                    v
              Resource Server
                    |
                    | Validates Token
                    v
              Protected Resource
```

The client requests authorization from the authorization server.

After successful authorization, the client receives an access token.

The client then presents that token to the resource server when accessing protected resources.

# 🗁 OAuth Authorization Flow

Consider a third-party application that wants permission to read a user's calendar.

The flow generally works as follows:

```text
User
 |
 | Opens Calendar Application
 v
Client Application
 |
 | Redirects to Authorization Server
 v
Authorization Server
 |
 | User Authenticates
 | User Reviews Requested Permissions
 v
User Grants Authorization
 |
 | Authorization Code
 v
Client Application
 |
 | Exchanges Code for Tokens
 v
Authorization Server
 |
 | Access Token
 v
Client Application
 |
 | Authorization: Bearer TOKEN
 v
Resource Server
 |
 | Validates Token
 v
Calendar Data
```

The exact steps depend on the OAuth grant or authorization flow being used.

For user-facing applications, Authorization Code Flow with PKCE is the recommended modern approach.

# 🗁 OAuth vs Authentication

OAuth and authentication solve related but different problems.

**Authentication**

Authentication determines who a user or entity is.

Example:

```text
Who is making this request?
```

**Authorization**

Authorization determines what an authenticated or otherwise identified entity is allowed to access.

Example:

```text
What is this application allowed to access?
```

OAuth primarily addresses authorization.

It does not, by itself, define a standardized way for a client to authenticate an end user and receive identity information.

OpenID Connect builds an identity layer on top of OAuth 2.0.

# 🗁 OAuth vs OpenID Connect

OpenID Connect (OIDC) extends OAuth 2.0 to support authentication.

| Feature | OAuth 2.0 | OpenID Connect |
| --- | --- | --- |
| Primary purpose | Authorization | Authentication and identity |
| Access tokens | Yes | Uses OAuth access tokens |
| ID tokens | Not defined by core OAuth 2.0 | Yes |
| User identity standard | Not defined by core OAuth 2.0 | Yes |
| User information | Resource APIs may provide it | Standardized identity claims |
| Typical use | Delegated API access | User login and identity |

OAuth answers:

```text
What can this client access?
```

OpenID Connect answers:

```text
Who authenticated, and what identity information can the client trust?
```

When implementing user login through an external identity provider, OpenID Connect is generally the appropriate protocol.

# 🗁 OAuth 2.0

OAuth 2.0 is the widely deployed version of the OAuth authorization framework.

It defines mechanisms for obtaining access tokens through different grant types.

Common OAuth 2.0 concepts include:

* Authorization endpoint.
* Token endpoint.
* Client registration.
* Client ID.
* Client authentication.
* Redirect URI.
* Authorization code.
* Access token.
* Refresh token.
* Scope.
* Resource owner.
* Resource server.

OAuth 2.0 is defined by RFC 6749, with security recommendations and extensions documented in additional specifications.

# 🗁 OAuth Grant Types

A grant type describes how a client obtains authorization and tokens.

Common OAuth 2.0 grant types include:

| Grant Type | Purpose | Modern Usage |
| --- | --- | --- |
| Authorization Code | Obtains authorization through a browser redirect and code exchange | Recommended for user-facing applications |
| Client Credentials | Obtains tokens using client credentials | Used for machine-to-machine access |
| Refresh Token | Obtains a new access token using a refresh token | Used when supported by the authorization server |
| Implicit | Returns an access token through the browser redirect | Deprecated for modern applications |
| Resource Owner Password Credentials | Exchanges a user's password directly for a token | Must not be used in new applications |

The Authorization Code Flow with PKCE is the preferred approach for modern browser-based and mobile applications.

The Client Credentials Flow is appropriate for confidential clients accessing resources under their own identity.

# 🗁 Client Types

OAuth distinguishes clients based on whether they can securely maintain credentials.

**Confidential Client**

A confidential client can protect its credentials.

Examples:

* Backend web application.
* Server-side application.
* Trusted backend service.

Confidential clients can authenticate using a registered client-authentication method.

**Public Client**

A public client cannot reliably protect a client secret.

Examples:

* Browser-based JavaScript application.
* Native mobile application.
* Desktop application distributed to users.

A client secret embedded in a public application cannot be treated as confidential.

Public clients should use appropriate protections, such as PKCE, for authorization-code exchanges.

# 🗁 Client ID and Client Secret

OAuth clients are commonly registered with an authorization server.

Registration may provide:

* Client ID.
* Client secret, for confidential clients.
* Redirect URIs.
* Allowed grant types.
* Allowed scopes.
* Client authentication methods.

**Client ID**

A public identifier used to identify the registered client.

Example:

```text
web-client-123
```

**Client Secret**

A confidential credential used by an eligible client to authenticate itself.

Example:

```text
CLIENT_SECRET_FROM_SECURE_CONFIGURATION
```

A client secret must not be embedded in browser JavaScript or distributed mobile application code.

# 🗁 Authorization Endpoint

The authorization endpoint is where a client directs the user to begin an authorization flow.

Example:

```text
https://auth.example.com/oauth/authorize
```

An authorization request may contain parameters such as:

```text
response_type=code
client_id=web-client-123
redirect_uri=https://app.example.com/callback
scope=profile:read calendar:read
state=random-state-value
code_challenge=PKCE_CODE_CHALLENGE
code_challenge_method=S256
```

Important parameters:

| Parameter | Purpose |
| --- | --- |
| `response_type` | Defines the requested response type |
| `client_id` | Identifies the registered client |
| `redirect_uri` | Defines the registered callback destination |
| `scope` | Requests specific permissions |
| `state` | Correlates the authorization response with the initiating request |
| `code_challenge` | Provides the PKCE challenge |
| `code_challenge_method` | Defines how the challenge was generated |

The authorization server validates the request before proceeding.

# 🗁 Token Endpoint

The token endpoint allows a client to exchange an authorization grant for tokens.

Example:

```text
https://auth.example.com/oauth/token
```

For an authorization-code exchange, the request commonly includes:

```text
grant_type=authorization_code
code=AUTHORIZATION_CODE
redirect_uri=https://app.example.com/callback
client_id=web-client-123
code_verifier=ORIGINAL_CODE_VERIFIER
```

Confidential clients must also authenticate using their registered client-authentication method.

The authorization server validates the grant and client before issuing tokens.

# 🗁 Redirect URI

A redirect URI is the destination to which the authorization server sends the user agent after an authorization request.

Example:

```text
https://app.example.com/auth/callback
```

Redirect URIs are important security boundaries.

An attacker who can manipulate redirect destinations may attempt to steal authorization codes or tokens.

Security requirements include:

* Register redirect URIs in advance.
* Match redirect URIs exactly according to the applicable OAuth security requirements.
* Avoid open redirectors.
* Use HTTPS in production.
* Do not accept arbitrary callback URLs from request parameters.
* Handle authorization responses only at trusted endpoints.

Do not use broad wildcard redirect URI matching for production authorization flows.

# 🗁 OAuth Scopes

A scope represents a requested category of permission.

Example:

```text
profile:read
profile:write
calendar:read
calendar:write
files:read
files:write
```

A client may request:

```text
scope=profile:read calendar:read
```

The authorization server determines which scopes are granted.

The issued access token represents the authorization actually granted, not necessarily every permission originally requested.

The resource server must enforce the required scopes when processing requests.

Use the principle of least privilege.

# 🗁 State Parameter

The `state` parameter is used to maintain request-response correlation during an authorization flow.

It also provides protection against certain cross-site request forgery attacks targeting the authorization response.

Example:

```javascript
import { randomBytes } from "node:crypto";

const state = randomBytes(32).toString("base64url");
```

The client stores the generated state in a secure, short-lived transaction context.

When the authorization server redirects back to the client, the client compares the returned state with the original value.

Example:

```javascript
if (returnedState !== storedState) {
  throw new Error("Invalid OAuth state");
}
```

The client must reject unexpected or mismatched state values.

For browser applications, protect the transaction state from manipulation and bind it to the initiating browser session.

# 🗁 PKCE

PKCE stands for Proof Key for Code Exchange.

It protects authorization-code exchanges against interception and injection attacks.

PKCE is especially important for public clients that cannot protect a client secret.

The client generates a cryptographically random `code_verifier`.

It then derives a `code_challenge` from that verifier.

With the S256 method:

```text
code_challenge =
BASE64URL(SHA256(code_verifier))
```

The client sends the challenge during the authorization request.

Later, it sends the original verifier during the token exchange.

The authorization server verifies that the verifier matches the original challenge.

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

const codeVerifier = randomBytes(32).toString("base64url");

const codeChallenge = base64url(
  createHash("sha256")
    .update(codeVerifier)
    .digest()
);
```

Use the S256 method rather than the insecure plain challenge method.

Keep the original verifier secret until the token exchange completes.

# 🗁 Access Tokens in OAuth

An access token represents authorization granted to a client.

The client presents it to a resource server when accessing protected resources.

Example:

```http
GET /api/calendar HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN
```

OAuth does not require access tokens to be JWTs.

An authorization server may issue:

* Opaque access tokens.
* JWT access tokens.
* Other token representations defined by the applicable profile.

The resource server must validate the token using the mechanism established by the authorization server.

# 🗁 Refresh Tokens in OAuth

A refresh token allows an eligible client to obtain a new access token without repeating the original authorization interaction.

Example:

```text
Initial Authorization
       |
       v
Access Token + Refresh Token
       |
       v
Access Token Expires
       |
       v
Refresh Token Request
       |
       v
New Access Token
```

Refresh tokens should be protected carefully.

Important practices include:

* Use refresh-token rotation where appropriate.
* Detect refresh-token reuse.
* Apply expiration policies.
* Bind refresh tokens to the intended client and authorization grant.
* Revoke refresh tokens when sessions end.
* Store refresh tokens securely.

A refresh token must not be sent to a resource server as an access token.

# 🗁 OAuth Authorization Server Metadata

An authorization server may publish metadata describing its endpoints and capabilities.

OAuth Authorization Server Metadata is standardized by RFC 8414.

An authorization server can expose a metadata document at a well-known endpoint.

Example:

```text
https://auth.example.com/.well-known/oauth-authorization-server
```

A metadata response may contain:

```json
{
  "issuer": "https://auth.example.com",
  "authorization_endpoint": "https://auth.example.com/oauth/authorize",
  "token_endpoint": "https://auth.example.com/oauth/token",
  "jwks_uri": "https://auth.example.com/.well-known/jwks.json",
  "response_types_supported": [
    "code"
  ],
  "grant_types_supported": [
    "authorization_code",
    "refresh_token",
    "client_credentials"
  ],
  "code_challenge_methods_supported": [
    "S256"
  ]
}
```

Metadata helps clients discover supported authorization-server capabilities.

The issuer and metadata endpoint must come from a trusted configuration or discovery process.

Do not trust arbitrary metadata URLs supplied by untrusted input.

# 🗁 OAuth Security Best Practices

* Use Authorization Code Flow with PKCE for user-facing clients.
* Use Client Credentials for appropriate machine-to-machine access.
* Avoid the implicit grant for modern applications.
* Do not use the resource owner password credentials grant in new applications.
* Protect client secrets.
* Use HTTPS.
* Register exact redirect URIs.
* Validate the `state` parameter.
* Use PKCE with S256.
* Request only necessary scopes.
* Protect access and refresh tokens.
* Validate access tokens at resource servers.
* Implement token expiration and revocation policies.
* Apply refresh-token rotation where appropriate.
* Avoid placing credentials in URLs.
* Use appropriate client authentication.
* Monitor suspicious authorization activity.
* Follow current OAuth security recommendations.

# 🗁 Common OAuth Mistakes

| Mistake | Better Approach |
| --- | --- |
| Treating OAuth as a complete authentication protocol | Use OpenID Connect for standardized user authentication |
| Embedding client secrets in frontend code | Keep secrets on trusted backend systems |
| Using the implicit flow for new applications | Use Authorization Code with PKCE |
| Accepting arbitrary redirect URIs | Register and validate exact redirect destinations |
| Ignoring `state` | Validate authorization-response correlation |
| Omitting PKCE | Use PKCE with S256 |
| Requesting excessive scopes | Apply least privilege |
| Assuming every access token is a JWT | Support the token-validation mechanism defined by the provider |
| Sending refresh tokens to resource APIs | Send refresh tokens only to the authorization server |
| Treating CORS as OAuth security | Implement the appropriate authorization and browser security controls |

# 🗁 Key Takeaways

* OAuth is an authorization framework for delegated access.
* OAuth allows applications to access protected resources without collecting user passwords.
* The main roles are resource owner, client, authorization server, and resource server.
* Access tokens represent granted authorization.
* OAuth does not require access tokens to be JWTs.
* OAuth alone does not provide a standardized user-authentication layer.
* OpenID Connect extends OAuth 2.0 with identity and authentication.
* Authorization Code Flow with PKCE is the recommended approach for modern user-facing applications.
* Client Credentials is used for appropriate machine-to-machine authorization.
* Public clients cannot safely protect client secrets.
* Redirect URIs, state validation, and PKCE are important security controls.
* Scopes should follow least privilege.
* Refresh tokens require secure storage, expiration, rotation, and revocation policies.
