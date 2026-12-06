# Postman Authentication

Authentication is the process of verifying the identity of a user, application, or service making an API request. Postman supports multiple authentication mechanisms, allowing developers to configure credentials, generate tokens, manage sessions, and test protected endpoints.

This guide covers authentication concepts, Postman's Authorization tab, common authentication schemes, OAuth 2.0, JWT, session-based authentication, troubleshooting, and security best practices.

# 🗁 Authentication vs Authorization

Authentication and authorization are related but distinct security concepts.

* **Authentication:** Verifies who or what is making a request.
* **Authorization:** Determines what the authenticated identity is allowed to access.

For example, an API may authenticate a user successfully but deny access to an administrative endpoint because the user does not have the required permissions.

| HTTP Status | Meaning | Typical Scenario |
|---|---|---|
| 200 OK | Request succeeded | Authenticated and authorized |
| 401 Unauthorized | Authentication is missing or invalid | Missing, expired, or invalid token |
| 403 Forbidden | Access is denied | Valid identity without sufficient permissions |

Despite its name, HTTP 401 generally indicates an authentication problem, while HTTP 403 indicates an authorization problem.

# 🗁 Identity, Credentials, and Permissions

An authentication system commonly works with the following concepts:

* **Identity:** The user, application, or service being authenticated.
* **Credentials:** Information used to prove identity, such as a password, API key, certificate, or token.
* **Access token:** A credential presented to access protected resources.
* **Scope:** A defined set of permissions granted to a token.
* **Role:** A named collection of permissions.
* **Session:** Server-managed state associated with an authenticated client.

A typical API authentication flow looks like this:

```mermaid
flowchart TD
    A["Client sends request"] --> B["Authentication"]
    B --> C{"Identity verified?"}
    C -->|No| D["401 Unauthorized"]
    C -->|Yes| E["Authorization"]
    E --> F{"Permission granted?"}
    F -->|No| G["403 Forbidden"]
    F -->|Yes| H["Execute API operation"]
    H --> I["Return response"]
```

# 🗁 Postman Authorization Tab

Postman provides an Authorization tab for configuring authentication at the request, folder, or collection level.

To configure authentication:

1. Open a request in Postman.
2. Select the **Authorization** tab.
3. Open the **Auth Type** dropdown.
4. Choose the required authentication mechanism.
5. Enter the required credentials or configuration values.
6. Send the request and inspect the response.

Postman can automatically generate authentication headers, query parameters, or signatures depending on the selected authentication type.

For example, Bearer Token authentication generates a header similar to:

```http
Authorization: Bearer <access-token>
```

# 🗁 Authentication Inheritance

Postman supports authentication inheritance through collections and folders.

A request can use authentication configured at a higher level instead of defining its own credentials.

The common configuration options are:

* **No Auth:** Do not configure authentication for the request.
* **Inherit auth from parent:** Use the authentication configuration inherited from the parent folder or collection.
* **Explicit authentication:** Configure an authentication method directly on the request.

A collection-level authentication configuration can be reused by many requests.

```mermaid
flowchart TD
    A["Collection Authentication"] --> B["Folder A"]
    A --> C["Folder B"]
    B --> D["Request 1"]
    B --> E["Request 2"]
    C --> F["Request 3"]
    D --> G["Inherit parent authentication"]
    E --> G
    F --> G
```

An explicitly configured request authentication method can override inherited authentication.

Avoid configuring conflicting Authorization headers manually and through the Authorization tab. This can result in duplicate headers or unexpected credential selection.

# 🗁 No Auth

No Auth disables Postman's automatic authentication configuration for a request.

It is appropriate for:

* Public APIs.
* Health-check endpoints.
* Login endpoints that accept credentials in the request body.
* Requests using a manually configured authentication mechanism.
* Testing endpoints that intentionally do not require authentication.

Example:

```http
GET https://api.example.com/health
```

No Auth does not guarantee that the server will allow access. The server may still require a custom header, cookie, certificate, or another authentication mechanism.

# 🗁 API Key Authentication

API Key authentication uses a unique key issued by an API provider to identify or authorize an application.

An API key may be transmitted through:

* HTTP request headers.
* URL query parameters.
* Request bodies, when explicitly required by the API contract.

Header-based API keys are generally preferable because URLs are frequently recorded in browser history, server logs, proxy logs, analytics systems, and monitoring platforms.

Example using a header:

```http
GET https://api.example.com/v1/users
X-API-Key: <api-key>
```

Example using a query parameter:

```http
GET https://api.example.com/v1/users?api_key=<api-key>
```

To configure API Key authentication:

1. Open the request's Authorization tab.
2. Select **API Key**.
3. Enter the key name, such as `X-API-Key`.
4. Enter the key value.
5. Select the appropriate location: Header or Query Params.
6. Send the request.

Use environment variables or Postman Vault for sensitive API keys instead of embedding actual credentials in request definitions.

# 🗁 Basic Authentication

HTTP Basic Authentication transmits a username and password as a Base64-encoded credential.

The credential is constructed as:

```text
username:password
```

The resulting value is Base64-encoded and sent through the Authorization header.

```http
Authorization: Basic <base64-encoded-credentials>
```

To configure Basic Auth:

1. Open the Authorization tab.
2. Select **Basic Auth**.
3. Enter the username.
4. Enter the password.
5. Send the request.

Example of the conceptual encoding process:

```bash
printf '%s' 'username:password' | base64
```

Base64 is an encoding mechanism, not encryption. Anyone who obtains the encoded credentials can decode them.

Always use HTTPS when transmitting Basic Authentication credentials.

# 🗁 Digest Authentication

Digest Authentication is an HTTP authentication mechanism that uses a challenge-response process.

Instead of directly transmitting the password, the client calculates a cryptographic response based on server-provided challenge values.

A simplified flow:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as API Server

    C->>S: Request without authentication
    S-->>C: 401 with Digest challenge
    C->>C: Calculate response digest
    C->>S: Request with Authorization Digest
    S->>S: Validate response
    S-->>C: API response
```

Digest Authentication is primarily encountered in legacy or specialized systems.

It should not automatically be considered a modern substitute for TLS or a robust application authentication architecture.

# 🗁 Bearer Token Authentication

Bearer Token authentication grants access to anyone possessing a valid token.

The client sends the token in the Authorization header:

```http
Authorization: Bearer <access-token>
```

To configure it in Postman:

1. Open the Authorization tab.
2. Select **Bearer Token**.
3. Enter the access token.
4. Send the request.

Bearer tokens are commonly used with OAuth 2.0 and JWT-based APIs.

# 🗁 Access Tokens and Refresh Tokens

An access token grants access to protected resources. It usually has a limited lifetime.

A refresh token is used to obtain a new access token without requiring the user to authenticate again.

| Token | Purpose | Typical Lifetime |
|---|---|---|
| Access token | Access protected APIs | Short-lived |
| Refresh token | Obtain new access tokens | Longer-lived |

The exact lifetime and refresh behavior depend on the authorization server.

A typical refresh flow:

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Authorization Server
    participant R as Resource Server

    C->>A: Authenticate
    A-->>C: Access token + refresh token
    C->>R: API request with access token
    R-->>C: 401 token expired
    C->>A: Refresh token request
    A-->>C: New access token
    C->>R: Retry API request
    R-->>C: Protected resource
```

Refresh tokens should be protected more carefully than ordinary access tokens because they can provide continued access to an account or application.

# 🗁 JSON Web Token (JWT)

JSON Web Token is a compact token format commonly used for exchanging claims between systems.

A JWT typically contains three Base64URL-encoded components:

```text
header.payload.signature
```

The components are:

* **Header:** Describes the token type and signing algorithm.
* **Payload:** Contains claims such as subject, issuer, audience, and expiration.
* **Signature:** Provides integrity and authenticity verification.

Example of a decoded JWT payload:

```json
{
  "sub": "user-123",
  "iss": "https://auth.example.com",
  "aud": "https://api.example.com",
  "scope": "users:read",
  "iat": 1796000000,
  "exp": 1796003600
}
```

The payload is encoded, not necessarily encrypted. Anyone possessing a normal signed JWT can usually decode and inspect its claims.

The API must verify the token's signature and validate relevant claims, including:

* `iss`: Expected token issuer.
* `aud`: Intended audience.
* `exp`: Expiration time.
* `nbf`: Not-before time, when present.
* `sub`: Subject identity.
* Required scopes or permissions.

Never trust decoded JWT claims without validating the signature and required claims.

# 🗁 JWT vs Opaque Tokens

| Feature | JWT | Opaque Token |
|---|---|---|
| Structure | Structured claims | Random or reference value |
| Client readability | Usually decodable | Not inherently meaningful |
| Validation | Cryptographic verification | Often server-side lookup or introspection |
| Revocation | Requires additional strategy | Often easier through centralized state |
| Typical use | Distributed API authentication | Centralized authorization systems |

A JWT is a token format, not an authentication protocol. OAuth 2.0 can use JWT access tokens, opaque access tokens, or other token formats.

# 🗁 OAuth 2.0 Fundamentals

OAuth 2.0 is an authorization framework that allows a client application to obtain limited access to protected resources.

It is commonly used when an application needs permission to access another service without directly handling the user's password.

OAuth 2.0 defines several important roles:

| Role | Responsibility |
|---|---|
| Resource Owner | Owns the protected resources |
| Client | Requests access to resources |
| Authorization Server | Authenticates the resource owner and issues tokens |
| Resource Server | Hosts and protects the API resources |

# 🗁 OAuth 2.0 Authorization Code with PKCE

Authorization Code with Proof Key for Code Exchange (PKCE) is the recommended OAuth 2.0 flow for interactive applications, including public clients that cannot securely protect a client secret.

PKCE adds a verifier and challenge to protect the authorization code exchange.

The flow works as follows:

1. The client generates a random `code_verifier`.
2. The client derives a `code_challenge`.
3. The client redirects the user to the authorization server.
4. The user authenticates and grants consent.
5. The authorization server returns an authorization code.
6. The client exchanges the code and verifier for tokens.
7. The client uses the access token to access the API.

```mermaid
sequenceDiagram
    participant C as Client
    participant U as User
    participant A as Authorization Server
    participant R as Resource Server

    C->>C: Generate code_verifier
    C->>C: Calculate code_challenge
    C->>A: Authorization request with challenge
    A->>U: Request authentication and consent
    U->>A: Approve access
    A-->>C: Authorization code
    C->>A: Token request with code and verifier
    A->>A: Verify PKCE challenge
    A-->>C: Access token
    C->>R: API request with Bearer token
    R-->>C: Protected resource
```

# 🗁 OAuth 2.0 Client Credentials

The Client Credentials grant is designed for machine-to-machine communication.

It is suitable when a backend service accesses another service using its own identity rather than acting on behalf of an end user.

The client sends its credentials to the authorization server and receives an access token.

```mermaid
sequenceDiagram
    participant C as Backend Client
    participant A as Authorization Server
    participant R as Resource Server

    C->>A: Client ID and client authentication
    A->>A: Validate client
    A-->>C: Access token
    C->>R: API request with Bearer token
    R->>R: Validate token and permissions
    R-->>C: Protected resource
```

A client secret must be protected on the server side. Do not embed confidential client secrets in browser-based applications or mobile application packages.

# 🗁 Other OAuth 2.0 Grant Types

Common OAuth 2.0 grant types include:

* **Authorization Code:** Obtains an authorization code that is exchanged for tokens.
* **Authorization Code with PKCE:** Adds protection for public clients and is recommended for interactive applications.
* **Client Credentials:** Obtains tokens using application credentials.
* **Device Authorization:** Supports devices with limited input capabilities.
* **Refresh Token:** Obtains a new access token using a refresh token.

The Resource Owner Password Credentials grant and Implicit grant are legacy approaches that should not be used for new applications.

# 🗁 Configuring OAuth 2.0 in Postman

Postman provides OAuth 2.0 configuration in the Authorization tab.

To configure OAuth 2.0:

1. Open a request or collection.
2. Select the Authorization tab.
3. Choose **OAuth 2.0**.
4. Select the appropriate grant type.
5. Configure the required authorization details.
6. Request a new access token.
7. Apply the token to the request.

Common configuration fields include:

| Field | Description |
|---|---|
| Token Name | Identifies the token configuration |
| Grant Type | OAuth 2.0 grant being used |
| Callback URL | Redirect URI registered with the provider |
| Auth URL | Authorization endpoint |
| Access Token URL | Token endpoint |
| Client ID | Application identifier |
| Client Secret | Confidential application credential |
| Scope | Requested permissions |
| State | Value used to correlate and protect the authorization flow |
| Client Authentication | Method for authenticating at the token endpoint |
| Code Challenge Method | PKCE challenge method, commonly S256 |

The exact available fields depend on the selected grant type and Postman version.

# 🗁 Getting a New OAuth 2.0 Token

A typical Postman OAuth 2.0 workflow is:

1. Open the Authorization tab.
2. Select OAuth 2.0.
3. Enter the provider's configuration.
4. Select **Get New Access Token**.
5. Complete the authorization process if required.
6. Inspect the returned token details.
7. Select **Use Token** to apply the token to the request.
8. Send the API request.

For Authorization Code with PKCE, ensure the callback URL matches the URI registered with the authorization provider.

For Client Credentials, configure the token URL, client credentials, and required scopes.

Never replace real provider credentials with arbitrary values and expect the authorization process to succeed. The authorization server must recognize the client and its registered configuration.

# 🗁 OAuth 2.0 Token Placement

Bearer access tokens are commonly transmitted using the Authorization header:

```http
GET https://api.example.com/v1/profile
Authorization: Bearer <access-token>
```

Some providers support alternative token placement, but header-based transmission is generally preferred.

Avoid placing access tokens in query parameters because URLs can be recorded in logs, browser history, monitoring systems, and intermediary infrastructure.

# 🗁 OAuth 1.0 Authentication

OAuth 1.0a is an older authorization protocol that signs requests using cryptographic signatures.

Unlike OAuth 2.0 Bearer authentication, OAuth 1.0a typically requires request-specific signature generation.

Important parameters include:

* Consumer Key
* Consumer Secret
* Access Token
* Token Secret
* Nonce
* Timestamp
* Signature Method
* Signature

The client constructs a normalized request representation and signs it using the required signature algorithm.

OAuth 1.0a is still encountered in some legacy APIs and integrations.

When a provider requires OAuth 1.0, use Postman's OAuth 1.0 authorization type and follow that provider's signature requirements.

# 🗁 AWS Signature Authentication

AWS Signature Version 4 (SigV4) is an AWS request-signing mechanism used to authenticate API requests.

It uses request information and AWS credentials to generate a cryptographic signature.

The signing process conceptually includes:

1. Constructing a canonical request.
2. Creating a string to sign.
3. Deriving a signing key using the secret access key, date, region, and service.
4. Generating the request signature.
5. Adding the signature and related metadata to the request.

Important values include:

* Access Key ID
* Secret Access Key
* AWS Region
* AWS Service
* Timestamp
* Session Token, when temporary credentials are used

Example of the general Authorization header structure:

```http
Authorization: AWS4-HMAC-SHA256 Credential=<access-key-id>/<credential-scope>, SignedHeaders=<signed-headers>, Signature=<signature>
```

In Postman, select AWS Signature and configure the credentials, region, service name, and any required session token.

Use temporary credentials and least-privilege IAM policies where possible.

# 🗁 NTLM Authentication

NT LAN Manager (NTLM) is a Microsoft authentication protocol used in some Windows-based enterprise environments.

It uses a challenge-response mechanism rather than transmitting the user's plaintext password directly.

NTLM is commonly encountered in:

* Legacy enterprise applications.
* Internal Windows services.
* Older intranet APIs.
* Systems integrated with Windows authentication.

Postman's NTLM configuration may require a username, password, domain, and workstation depending on the environment.

For new systems, prefer modern authentication mechanisms supported by the organization's identity infrastructure.

# 🗁 Hawk and EdgeGrid Authentication

Postman versions may expose additional authentication types for specialized APIs.

**Hawk Authentication**

Hawk is a message authentication scheme that uses a cryptographic MAC to authenticate HTTP requests.

It can incorporate request information such as the HTTP method, host, path, and timestamp into the authentication calculation.

**EdgeGrid Authentication**

EdgeGrid is an authentication mechanism used by Akamai APIs.

It signs requests using Akamai-specific credentials and canonicalization rules.

When using specialized authentication types, follow the provider's documentation for credential creation, request signing, timestamp handling, and required headers.

Authentication types and their available configuration fields can vary across Postman versions.

# 🗁 Cookie-Based Authentication

Some APIs authenticate users through server-managed sessions.

After successful login, the server may return a session cookie:

```http
Set-Cookie: session_id=<session-value>; HttpOnly; Secure; SameSite=Lax
```

The client sends the cookie with subsequent requests:

```http
Cookie: session_id=<session-value>
```

Postman includes a cookie manager that allows you to inspect and manage cookies associated with domains.

To inspect cookies:

1. Send a request that establishes a session.
2. Open the Cookies manager.
3. Select the relevant domain.
4. Inspect the available cookies.
5. Send subsequent requests and verify whether the session cookie is included.

# 🗁 Cookies and CSRF Protection

Cookie-based authentication introduces a security concern called Cross-Site Request Forgery (CSRF).

Browsers may automatically attach cookies to requests. An attacker may exploit this behavior to trigger an unintended authenticated action.

CSRF protections commonly include:

* CSRF tokens.
* SameSite cookie attributes.
* Origin and Referer validation.
* Appropriate CORS configuration.

CORS and CSRF solve different security problems. CORS controls browser cross-origin access, while CSRF protection prevents unauthorized actions performed through an authenticated browser session.

When testing cookie-authenticated APIs in Postman, remember that Postman is not a browser and does not reproduce every browser security behavior.

# 🗁 Mutual TLS Authentication

Mutual TLS (mTLS) authenticates both the client and server through TLS certificates.

In ordinary TLS, the client validates the server certificate. With mutual TLS, the client also presents a certificate that the server validates.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as API Server

    C->>S: TLS ClientHello
    S-->>C: Server certificate
    C->>S: Client certificate request response
    C->>S: Client certificate
    S->>S: Validate client certificate
    S-->>C: Establish secure TLS connection
    C->>S: HTTP API request
    S-->>C: API response
```

Postman supports client certificate configuration for domains that require mutual TLS.

Typical configuration includes:

* Hostname.
* Port.
* Client certificate.
* Private key.
* Certificate passphrase, when applicable.

Use certificates issued by the appropriate certificate authority and protect private keys carefully.

# 🗁 Managing Authentication at Collection and Folder Levels

Authentication can be configured at different levels to reduce duplication.

A practical structure might look like:

```text
API Collection
├── Public Endpoints
│   ├── Health Check
│   └── Login
├── User Endpoints
│   ├── Profile
│   └── Update Profile
└── Admin Endpoints
    ├── Dashboard
    └── Manage Users
```

Recommended configuration:

| Level | Authentication |
|---|---|
| Collection | Shared default authentication |
| Public Endpoints | No Auth |
| User Endpoints | Inherit collection authentication |
| Admin Endpoints | Inherit authentication or use an explicitly configured admin identity |

For APIs with multiple authentication requirements, separate folders by authentication context.

Always inspect the final generated request headers to confirm which credentials are actually being sent.

# 🗁 Using Environment Variables for Tokens

Environment variables make it easier to reuse access tokens across requests.

Example request:

```http
GET {{base_url}}/v1/profile
Authorization: Bearer {{access_token}}
```

A token can be stored in an environment variable through a Postman script:

```javascript
const response = pm.response.json();

if (response.access_token) {
    pm.environment.set(
        "access_token",
        response.access_token
    );
}
```

This example assumes the authentication endpoint returns an `access_token` field.

The token can then be referenced in subsequent requests.

Environment variables are convenient, but they are not automatically a secure secret vault. Use Postman Vault or another appropriate secret-management mechanism for sensitive credentials where available.

Avoid sharing exported environments containing real credentials.

# 🗁 Automating Login and Token Storage

A common API testing workflow starts with a login request that stores the access token.

Example login request:

```http
POST {{base_url}}/auth/login
Content-Type: application/json
```

Request body:

```json
{
  "email": "{{test_email}}",
  "password": "{{test_password}}"
}
```

Example Post-response script:

```javascript
pm.test("Login request succeeds", function () {
    pm.response.to.have.status(200);
});

const response = pm.response.json();

pm.test("Access token exists", function () {
    pm.expect(response.access_token).to.be.a("string")
        .and.not.empty;
});

if (response.access_token) {
    pm.environment.set(
        "access_token",
        response.access_token
    );
}
```

Subsequent requests can use:

```http
Authorization: Bearer {{access_token}}
```

If the login endpoint returns a different response structure, adjust the script accordingly.

For production-grade workflows, also validate token type, expiration, required scopes, and refresh behavior.

# 🗁 Authentication Request Processing

An API server typically processes authentication and authorization before executing protected operations.

```mermaid
flowchart TD
    A["Incoming HTTP Request"] --> B["Extract Credentials"]
    B --> C{"Credentials Present?"}
    C -->|No| D["401 Unauthorized"]
    C -->|Yes| E["Validate Credentials"]
    E --> F{"Credentials Valid?"}
    F -->|No| D
    F -->|Yes| G["Resolve Identity"]
    G --> H["Validate Token Claims or Session"]
    H --> I["Check Permissions and Scopes"]
    I --> J{"Authorized?"}
    J -->|No| K["403 Forbidden"]
    J -->|Yes| L["Execute Protected Operation"]
    L --> M["Return Response"]
```

# 🗁 Authentication Troubleshooting

Authentication failures can originate from incorrect client configuration, token validation, server policy, or infrastructure.

| Problem | Possible Cause | Resolution |
|---|---|---|
| 401 Unauthorized | Missing credentials | Configure the required authentication |
| 401 Unauthorized | Expired access token | Obtain a new access token |
| 401 Unauthorized | Incorrect token placement | Verify header or parameter requirements |
| 401 Unauthorized | Invalid JWT signature | Check signing key and algorithm |
| 401 Unauthorized | Incorrect issuer | Verify the expected `iss` claim |
| 401 Unauthorized | Incorrect audience | Verify the expected `aud` claim |
| 403 Forbidden | Missing permissions | Request the required scope or role |
| 403 Forbidden | Resource-level restriction | Verify resource ownership and access policy |
| OAuth callback failure | Incorrect redirect URI | Match the registered callback URL |
| OAuth token failure | Incorrect client authentication | Verify client credentials and token endpoint configuration |
| AWS signature failure | Incorrect region or service | Verify SigV4 signing parameters |
| AWS signature failure | Incorrect system time | Synchronize the client clock |
| Cookie authentication failure | Missing session cookie | Inspect the Postman cookie manager |
| mTLS failure | Invalid client certificate | Verify certificate, private key, and trust chain |

# 🗁 Debugging Authentication Headers

When a protected request fails, inspect the outgoing request.

Check:

* Whether the Authorization header exists.
* Whether the authentication scheme is correct.
* Whether the token contains unexpected whitespace.
* Whether the correct environment is selected.
* Whether the token has expired.
* Whether Postman is inheriting authentication from the expected parent.
* Whether duplicate Authorization headers are present.
* Whether a redirect changes the request destination or affects credential forwarding.

Avoid printing real passwords, API keys, or tokens in the Postman Console or shared debugging output.

# 🗁 Security Best Practices

Follow these practices when managing API authentication:

* Use HTTPS for all requests containing credentials.
* Use least-privilege API keys, tokens, and client credentials.
* Prefer header-based API key and Bearer token transmission.
* Use short-lived access tokens where practical.
* Protect refresh tokens and client secrets.
* Store sensitive credentials in Postman Vault or an approved secret manager.
* Avoid committing credentials to Git repositories.
* Never include real credentials in shared collection exports.
* Rotate credentials according to organizational policy.
* Revoke compromised or unnecessary credentials.
* Avoid logging complete Authorization headers.
* Validate JWT signatures and claims on the server.
* Use PKCE for interactive public OAuth clients.
* Use Client Credentials for appropriate machine-to-machine integrations.
* Use separate credentials for development, staging, and production.
* Do not send production credentials to untrusted endpoints.
* Review Postman team-sharing and workspace permissions before sharing sensitive requests.

# 🗁 Practical Exercises

**Exercise: Configure Basic Authentication**

1. Create a new request.
2. Select Basic Auth.
3. Enter credentials supplied by a test API.
4. Send the request.
5. Inspect the generated Authorization header.
6. Confirm that HTTPS is used.

**Exercise: Configure Bearer Token Authentication**

1. Create a request to a protected test endpoint.
2. Select Bearer Token.
3. Enter a valid test token.
4. Send the request.
5. Test the same endpoint with an invalid token.
6. Compare the responses.

**Exercise: Automate Token Storage**

1. Create a login request.
2. Configure a Post-response script.
3. Extract the access token.
4. Save it to an environment variable.
5. Create another protected request.
6. Reference the token using `{{access_token}}`.

**Exercise: Configure OAuth 2.0**

1. Use an OAuth provider or test authorization server.
2. Register a client application.
3. Configure Authorization Code with PKCE.
4. Enter the authorization URL and token URL.
5. Configure the callback URL and required scopes.
6. Obtain an access token.
7. Use the token to access a protected endpoint.

**Exercise: Investigate Authentication Failures**

Test the following scenarios:

* Missing token.
* Invalid token.
* Expired token.
* Valid token with insufficient scope.
* Incorrect authentication scheme.
* Incorrect API key location.

Record the HTTP status codes and response messages.

# 🗁 Key Takeaways

* Authentication verifies identity; authorization determines access permissions.
* Postman supports authentication at request, folder, and collection levels.
* API keys, Basic Auth, Bearer tokens, OAuth 2.0, cookies, and mTLS solve different authentication requirements.
* Base64 encoding does not encrypt Basic Authentication credentials.
* JWT payloads must not be trusted without signature and claim validation.
* OAuth 2.0 Authorization Code with PKCE is recommended for interactive public clients.
* Client Credentials is appropriate for machine-to-machine authorization.
* Access tokens and refresh tokens should be protected.
* Environment variables simplify token reuse, while dedicated secret-management features provide better protection for sensitive values.
* Authentication configuration should be tested against actual outgoing requests.

# 🗁 Further Reading

* [Postman Documentation — Authorization](https://learning.postman.com/docs/sending-requests/authorization/authorization/)
* [Postman Documentation — OAuth 2.0](https://learning.postman.com/docs/sending-requests/authorization/oauth-20/)
* [Postman Documentation — Certificates](https://learning.postman.com/docs/sending-requests/certificate/)
* [RFC 6749 — OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 7636 — Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636)
* [RFC 7519 — JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
* [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
* [OWASP API Security Top 10](https://owasp.org/API-Security/)
* [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
