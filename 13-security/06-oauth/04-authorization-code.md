# OAuth 2.0 Authorization Code Flow

The **Authorization Code Flow** is an OAuth 2.0 authorization grant that allows a client application to obtain an access token after a resource owner authorizes access to protected resources.

Instead of returning an access token directly through the browser, the authorization server first returns a temporary authorization code.

The client then exchanges that code at the token endpoint for an access token.

This separation reduces the exposure of access tokens in browser-facing authorization responses.

The Authorization Code Flow is commonly used by:

* Traditional server-side web applications.
* Single-page applications.
* Native mobile applications.
* Desktop applications.
* Third-party API integrations.

For modern interactive applications, use Authorization Code Flow with PKCE.

# 🗁 How Authorization Code Flow Works

The flow involves four primary participants:

| Participant | Responsibility |
|---|---|
| Resource Owner | Authorizes access to protected resources |
| Client | Requests authorization and exchanges the authorization code |
| Authorization Server | Authenticates the resource owner and issues tokens |
| Resource Server | Validates access tokens and provides protected resources |

The process has two major stages:

1. Authorization request and authorization-code delivery.
2. Authorization-code exchange and access-token issuance.

# 🗁 Authorization Code Flow Architecture

```mermaid id="m2n8vq"
flowchart TD
    U["Resource Owner"]
    B["Browser"]
    C["OAuth Client"]
    AS["Authorization Server"]
    RS["Resource Server"]

    U -->|"Starts authorization"| B
    B -->|"Redirects to authorization endpoint"| AS
    AS -->|"Authentication and consent"| U
    U -->|"Approves requested access"| AS
    AS -->|"Redirect with authorization code"| B
    B -->|"Authorization code"| C
    C -->|"Token request"| AS
    AS -->|"Access token"| C
    C -->|"Bearer access token"| RS
    RS -->|"Protected resource"| C
```

# 🗁 Step 1: Client Registration

Before using Authorization Code Flow, the client must be registered with the authorization server.

Registration commonly includes:

* Client identifier.
* Client type.
* Registered redirect URIs.
* Allowed grant types.
* Allowed scopes.
* Client authentication requirements.

The authorization server assigns a `client_id`.

A confidential client may also receive a client credential, such as a client secret.

A public client must not rely on an embedded client secret.

Example registration information:

```json
{
  "client_id": "web-app-123",
  "client_type": "confidential",
  "redirect_uris": [
    "https://app.example.com/auth/callback"
  ],
  "grant_types": [
    "authorization_code",
    "refresh_token"
  ],
  "scopes": [
    "profile",
    "files:read"
  ]
}
```

This is illustrative configuration. Actual registration formats depend on the authorization server.

# 🗁 Step 2: Generate Authorization Request Parameters

The client prepares an authorization request.

Important parameters include:

| Parameter | Purpose |
|---|---|
| `response_type` | Requests an authorization code using `code` |
| `client_id` | Identifies the OAuth client |
| `redirect_uri` | Specifies the registered callback URI |
| `scope` | Requests specific permissions |
| `state` | Correlates the request and response and helps prevent CSRF |
| `code_challenge` | Provides the PKCE challenge |
| `code_challenge_method` | Specifies the PKCE transformation method |

For modern implementations, use PKCE with `S256`.

### 🖆 Example Authorization Request

```http
GET /authorize?
  response_type=code&
  client_id=web-app-123&
  redirect_uri=https%3A%2F%2Fapp.example.com%2Fauth%2Fcallback&
  scope=profile%20files%3Aread&
  state=RANDOM_STATE_VALUE&
  code_challenge=BASE64URL_CHALLENGE&
  code_challenge_method=S256
```

This request is illustrative. Parameter encoding and formatting depend on the HTTP client.

# 🗁 Step 3: Redirect the User to the Authorization Server

The client redirects the user's browser to the authorization endpoint.

Example:

```javascript
const authorizationUrl = new URL(
  "https://identity.example.com/authorize"
);

authorizationUrl.searchParams.set("response_type", "code");
authorizationUrl.searchParams.set("client_id", "web-app-123");

authorizationUrl.searchParams.set(
  "redirect_uri",
  "https://app.example.com/auth/callback"
);

authorizationUrl.searchParams.set(
  "scope",
  "profile files:read"
);

authorizationUrl.searchParams.set(
  "state",
  state
);

authorizationUrl.searchParams.set(
  "code_challenge",
  codeChallenge
);

authorizationUrl.searchParams.set(
  "code_challenge_method",
  "S256"
);

// In a browser application:
window.location.assign(authorizationUrl.toString());
```

The `state` and `codeChallenge` values must be generated securely and associated with the authorization transaction.

For a backend application, the redirect is typically initiated by an HTTP response rather than browser-side JavaScript.

# 🗁 Step 4: Resource Owner Authentication

The authorization server authenticates the resource owner.

Depending on the provider, authentication may use:

* Username and password.
* Multi-factor authentication.
* Passkeys.
* Enterprise single sign-on.
* Federated identity providers.

The client does not receive the resource owner's primary credentials.

The authorization server manages the authentication process.

# 🗁 Step 5: User Consent

The authorization server evaluates the requested permissions and obtains consent when required by its policy.

Example:

```text
Application: Reporting Dashboard

Requested permissions:

[Allow] Read your profile
[Allow] Read your files
[Deny] Modify your files
```

The user can approve or reject the requested authorization.

Consent behavior depends on the authorization server, application registration, and existing grants.

OAuth does not require every authorization request to display an interactive consent screen.

# 🗁 Step 6: Authorization Code Delivery

After successful authorization, the authorization server redirects the browser to the registered redirect URI.

A successful response typically contains:

* `code`
* `state`

Example:

```http
HTTP/1.1 302 Found
Location: https://app.example.com/auth/callback?code=AUTHORIZATION_CODE&state=RANDOM_STATE_VALUE
```

The browser follows the redirect and delivers the authorization response to the client callback endpoint.

### 🖆 Important Characteristics of Authorization Codes

An authorization code should be:

* Short-lived.
* Single-use.
* Bound to the client.
* Bound to the registered redirect URI.
* Bound to the PKCE challenge when PKCE is used.

The authorization code is not an access token.

It must be exchanged at the token endpoint before the client can use it to access protected resources.

# 🗁 Step 7: Validate the State Parameter

The client must validate the returned `state` parameter against the value stored for the original authorization request.

Example:

```javascript
function validateState(returnedState, expectedState) {
  if (!returnedState || returnedState !== expectedState) {
    throw new Error("Invalid OAuth state");
  }
}
```

In a real implementation:

* Generate state using a cryptographically secure random generator.
* Associate it with the corresponding authorization transaction.
* Store it securely.
* Enforce a reasonable expiration.
* Validate it before processing the authorization response.
* Consume it after successful validation.

The state value should not be a predictable constant.

# 🗁 Step 8: Exchange Authorization Code for Access Token

After receiving and validating the authorization response, the client sends a token request to the authorization server.

The request includes:

* `grant_type=authorization_code`
* `code`
* `redirect_uri`
* `client_id` where required
* `code_verifier` when PKCE is used
* Client authentication where required

### 🖆 Example Token Request

```http
POST /token HTTP/1.1
Host: identity.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=AUTHORIZATION_CODE&
redirect_uri=https%3A%2F%2Fapp.example.com%2Fauth%2Fcallback&
client_id=web-app-123&
code_verifier=ORIGINAL_CODE_VERIFIER
```

A confidential client must also authenticate using its registered client authentication method.

For a public client, the `code_verifier` is essential when PKCE was used.

### 🖆 Successful Token Response

```json
{
  "access_token": "ACCESS_TOKEN_VALUE",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "REFRESH_TOKEN_VALUE",
  "scope": "profile files:read"
}
```

The response fields are illustrative. A refresh token is optional and depends on authorization server policy.

The `expires_in` value represents the access token lifetime in seconds.

# 🗁 Step 9: Access Protected Resources

The client sends the access token to the resource server.

The common bearer-token request format is:

```http
GET /api/files HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN_VALUE
```

The resource server validates the access token.

Depending on its format and architecture, validation may involve:

* Cryptographic signature verification.
* Issuer validation.
* Audience validation.
* Expiration checks.
* Token introspection.
* Scope verification.
* Additional authorization policy checks.

If authorization succeeds, the resource server returns the requested data.

Example response:

```json
{
  "files": [
    {
      "id": "file-101",
      "name": "report.pdf"
    },
    {
      "id": "file-102",
      "name": "summary.xlsx"
    }
  ]
}
```

The actual response depends on the protected API.

# 🗁 Complete Authorization Code Sequence

```mermaid id="n6q8ws"
sequenceDiagram
    autonumber
    participant U as User
    participant B as Browser
    participant C as OAuth Client
    participant AS as Authorization Server
    participant RS as Resource Server

    U->>C: Start authorization
    C->>C: Generate state and PKCE values
    C->>B: Redirect to authorization endpoint
    B->>AS: Authorization request
    AS->>U: Authenticate and request consent
    U->>AS: Approve requested access
    AS-->>B: Redirect with authorization code and state
    B->>C: Deliver callback
    C->>C: Validate state
    C->>AS: Exchange code and PKCE verifier
    AS->>AS: Validate code, client, redirect URI and PKCE
    AS-->>C: Access token and optional refresh token
    C->>RS: Request protected resource
    RS->>RS: Validate token and authorization
    RS-->>C: Protected resource
```

# 🗁 Node.js Authorization Code Implementation Concepts

A backend application typically manages the OAuth callback and token exchange on the server.

The following example illustrates the token exchange using Node.js.

It assumes that the application has already:

* Registered the OAuth client.
* Initiated an authorization request.
* Generated and stored the PKCE verifier.
* Generated and stored the state value.
* Received the callback.
* Validated the returned state.

```javascript
async function exchangeAuthorizationCode({
  code,
  codeVerifier,
}) {
  const response = await fetch(
    "https://identity.example.com/token",
    {
      method: "POST",

      headers: {
        "Content-Type": "application/x-www-form-urlencoded",
      },

      body: new URLSearchParams({
        grant_type: "authorization_code",
        code,
        redirect_uri:
          "https://app.example.com/auth/callback",
        client_id: process.env.OAUTH_CLIENT_ID,
        code_verifier: codeVerifier,
      }),
    }
  );

  if (!response.ok) {
    throw new Error(
      `Token exchange failed: ${response.status}`
    );
  }

  return response.json();
}
```

This example illustrates a public-client-style token request. A confidential backend client must additionally authenticate at the token endpoint using the method configured by its authorization server.

In production, use a maintained OAuth/OIDC library that handles protocol details, state management, PKCE, client authentication, and error handling.

# 🗁 Authorization Code Flow Security Requirements

### 🖆 Strict Redirect URI Validation

The authorization server must compare the requested redirect URI against registered redirect URIs according to its registration and protocol requirements.

Avoid:

* Arbitrary redirect destinations.
* Open redirect vulnerabilities.
* Uncontrolled wildcard matching.
* User-supplied callback destinations.

### 🖆 PKCE Protection

Use PKCE with `S256`.

The authorization server must associate the challenge with the authorization code and verify the submitted verifier during token exchange.

### 🖆 State Validation

Use a random, transaction-specific state value and validate it when processing the callback.

This protects the authorization response from certain cross-site request forgery and response-injection attacks.

### 🖆 Authorization Code Protection

Authorization codes should be:

* Short-lived.
* Single-use.
* Bound to the client.
* Bound to the redirect URI.
* Protected by PKCE when applicable.

Do not log authorization codes or expose them to analytics and third-party scripts.

### 🖆 Token Protection

Access tokens and refresh tokens must be protected from unauthorized access.

For backend applications, store tokens in appropriately protected server-side storage.

For browser applications, carefully evaluate storage and cookie-based session designs.

### 🖆 HTTPS

Use HTTPS for all authorization and token exchanges.

Do not send authorization codes, access tokens, refresh tokens, or client credentials over unencrypted connections.

# 🗁 Common Authorization Code Flow Errors

| Error | Possible Cause | Recommended Action |
|---|---|---|
| `invalid_request` | Missing or malformed request parameter | Validate authorization parameters |
| `unauthorized_client` | Client is not permitted to use the grant | Check client registration |
| `access_denied` | Resource owner rejected authorization | Handle denial gracefully |
| `invalid_grant` | Expired, reused, or invalid authorization code | Start a new authorization transaction |
| `invalid_client` | Client authentication failed | Verify client registration and authentication |
| `invalid_scope` | Requested scope is invalid or unsupported | Request only permitted scopes |
| `invalid_redirect_uri` | Redirect URI does not match registration | Correct the registered URI |
| PKCE verification failure | Incorrect verifier or challenge | Verify PKCE generation and transaction storage |

OAuth error names and response details depend on the protocol endpoint and authorization server implementation.

# 🗁 Common Implementation Mistakes

| Mistake | Consequence | Correct Approach |
|---|---|---|
| Returning an access token directly in the redirect | Increases token exposure | Exchange an authorization code |
| Skipping state validation | Weakens authorization response protection | Validate transaction-specific state |
| Skipping PKCE | Allows greater risk from authorization-code interception | Use PKCE with `S256` |
| Reusing authorization codes | Violates single-use authorization semantics | Start a new authorization request |
| Using broad redirect URI matching | Can expose authorization responses | Register and validate exact redirect URIs |
| Exposing client secrets in browser code | Allows credential extraction | Keep confidential credentials on the backend |
| Logging authorization codes | Creates credential leakage | Redact sensitive authorization data |
| Trusting unvalidated callback parameters | Allows malicious authorization responses | Validate state and process errors correctly |
| Assuming the access token is always JWT | Can cause incorrect token handling | Follow the authorization server's token format |

# 🗁 Best Practices

* Use Authorization Code Flow for interactive user authorization.
* Use PKCE with the `S256` method.
* Generate a cryptographically random `state` value for every authorization transaction.
* Validate state before processing the callback.
* Register exact redirect URIs.
* Use HTTPS everywhere.
* Use short-lived, single-use authorization codes.
* Authenticate confidential clients at the token endpoint.
* Never embed confidential client secrets in browser or mobile applications.
* Protect access and refresh tokens.
* Avoid placing tokens in URLs.
* Request only the scopes required by the application.
* Handle authorization errors without exposing sensitive details.
* Use maintained OAuth libraries.
* Validate access tokens at the resource server.
* Keep authentication separate from authorization.

# 🗁 Summary

Authorization Code Flow is a widely used OAuth 2.0 grant for delegated user authorization.

Its main stages are:

1. Register the OAuth client.
2. Generate authorization request parameters.
3. Redirect the user to the authorization server.
4. Authenticate the resource owner.
5. Obtain authorization or consent.
6. Receive the authorization code.
7. Validate the state parameter.
8. Exchange the code for tokens.
9. Access protected resources.

For modern interactive applications, use Authorization Code Flow with PKCE to protect the authorization-code exchange.

The next topic, PKCE, explains how the code verifier and challenge work in detail.
