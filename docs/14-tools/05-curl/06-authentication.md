# cURL Authentication

Authentication is the process of verifying the identity of a user, application, or service making an HTTP request.

When working with APIs, authentication allows a server to determine whether a client is authorized to access protected resources.

cURL supports several authentication mechanisms through command-line options and HTTP headers.

Common authentication methods include:

* Basic Authentication
* Bearer Token Authentication
* API Key Authentication
* Digest Authentication
* OAuth 2.0
* Client Certificate Authentication
* Mutual TLS Authentication
* Cookie-Based Authentication

The authentication method depends on the API, server configuration, and security requirements.

# 🗁 Authentication and Authorization

Authentication and authorization are related but different concepts.

| Concept | Description |
|---|---|
| Authentication | Verifies who the client is |
| Authorization | Determines what the authenticated client can access |

Example:

A user successfully authenticates using an access token. However, the token may not grant permission to delete a particular resource.

```mermaid
flowchart TD
    A["Client sends request"] --> B["Authentication"]
    B --> C{"Identity verified?"}
    C -->|No| D["401 Unauthorized"]
    C -->|Yes| E["Authorization"]
    E --> F{"Permission granted?"}
    F -->|No| G["403 Forbidden"]
    F -->|Yes| H["Process request"]
    H --> I["Return response"]
```

# 🗁 HTTP Authentication Headers

HTTP authentication commonly uses the `Authorization` header.

General structure:

```http
Authorization: <authentication-scheme> <credentials>
```

Examples:

```http
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.example.signature
```

```http
Authorization: Digest username="alice", realm="example"
```

The authentication scheme determines how the credentials are interpreted.

# 🗁 Basic Authentication

Basic Authentication sends a username and password using Base64 encoding.

The general structure is:

```http
Authorization: Basic <base64-encoded-credentials>
```

The credentials are constructed from:

```text
username:password
```

For example:

```text
alice:secret123
```

Base64 encoding produces:

```text
YWxpY2U6c2VjcmV0MTIz
```

The corresponding HTTP header is:

```http
Authorization: Basic YWxpY2U6c2VjcmV0MTIz
```

Base64 is an encoding mechanism, not encryption. Basic Authentication must therefore be protected by HTTPS.

# 🗁 Using `-u` or `--user`

The simplest way to use Basic Authentication with cURL is the `-u` option.

```bash
curl -u "alice:secret123" \
  https://api.example.com/users
```

Equivalent long option:

```bash
curl --user "alice:secret123" \
  https://api.example.com/users
```

cURL generates the appropriate Basic Authentication header.

# 🗁 Providing the Password Interactively

Avoid writing passwords directly into shell commands because command history and process inspection may expose sensitive values.

You can provide only the username:

```bash
curl -u alice \
  https://api.example.com/users
```

cURL prompts for the password when needed.

Example interaction:

```text
Enter host password for user 'alice':
```

This is generally preferable to putting the password directly in the command.

# 🗁 Using Basic Authentication with POST

Basic Authentication can be combined with request bodies.

```bash
curl -u alice \
  -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alice",
    "email": "alice@example.com"
  }'
```

cURL handles the authentication header while sending the JSON request body.

# 🗁 Bearer Token Authentication

Bearer Authentication uses an access token to authorize API requests.

The token is sent through the HTTP `Authorization` header.

```http
Authorization: Bearer ACCESS_TOKEN
```

A typical API request:

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Bearer tokens are commonly used with:

* REST APIs
* OAuth 2.0
* JWT-based authentication
* Microservices
* API gateways
* Cloud services

Anyone possessing a valid bearer token may be able to use it within the permissions and lifetime assigned to that token. Protect it like a password.

# 🗁 Using Bearer Tokens with POST

```bash
curl -X POST https://api.example.com/users \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{
    "name": "Alice",
    "email": "alice@example.com"
  }'
```

This sends an authenticated JSON request.

# 🗁 Using Environment Variables for Tokens

Environment variables help avoid repeating tokens in commands.

Set a token:

```bash
export API_TOKEN="your_access_token"
```

Use it:

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer $API_TOKEN"
```

Remove it when no longer needed:

```bash
unset API_TOKEN
```

Environment variables reduce accidental exposure in command text, but they are not a complete secret-management solution. Depending on the operating system and process configuration, other processes or diagnostic tools may be able to inspect them.

For production automation, prefer a dedicated secret manager or protected credential-injection mechanism.

# 🗁 API Key Authentication

API keys identify an application or client when accessing an API.

An API may accept a key through a custom HTTP header.

Example:

```bash
curl https://api.example.com/data \
  -H "X-API-Key: YOUR_API_KEY"
```

Some APIs use the `Authorization` header:

```bash
curl https://api.example.com/data \
  -H "Authorization: ApiKey YOUR_API_KEY"
```

Others accept API keys as query parameters:

```bash
curl "https://api.example.com/data?api_key=YOUR_API_KEY"
```

The exact header name and format depend on the API provider.

# 🗁 API Keys in POST Requests

```bash
curl -X POST https://api.example.com/orders \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "product_id": 101,
    "quantity": 2
  }'
```

The API key authenticates the client, while the JSON body contains the requested operation.

# 🗁 Digest Authentication

Digest Authentication is an HTTP authentication scheme that uses a challenge-response mechanism.

Instead of directly sending the password in the request, the client calculates a response using authentication parameters supplied by the server.

Use the `--digest` option:

```bash
curl --digest \
  -u alice \
  https://api.example.com/protected
```

cURL performs the challenge-response exchange.

A simplified workflow:

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant S as API Server
    C->>S: Request without Digest credentials
    S-->>C: 401 with WWW-Authenticate challenge
    C->>C: Calculate Digest response
    C->>S: Retry with Authorization: Digest
    S->>S: Verify authentication response
    S-->>C: Protected resource response
```

Digest Authentication is generally considered a legacy mechanism. Prefer modern authentication methods when supported.

# 🗁 OAuth 2.0 Authentication

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources.

A typical OAuth 2.0 workflow involves:

* Client registration
* Authorization request
* User authentication and consent
* Authorization code or another grant flow
* Token exchange
* Access token usage
* Token refresh when supported

The client generally sends the resulting access token as a bearer token.

```bash
curl https://api.example.com/profile \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

cURL does not automatically implement a complete OAuth authorization flow merely because a bearer token is supplied. The application or automation workflow must obtain and manage the token.

# 🗁 OAuth 2.0 Client Credentials Flow

The Client Credentials grant is commonly used for machine-to-machine communication.

The client sends its credentials to the authorization server's token endpoint.

Example:

```bash
curl -X POST https://auth.example.com/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=$CLIENT_ID" \
  --data-urlencode "client_secret=$CLIENT_SECRET"
```

A successful token response may look like:

```json
{
  "access_token": "example-access-token",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "users:read"
}
```

The actual response fields and authentication requirements depend on the authorization server.

Use the access token for subsequent requests:

```bash
curl https://api.example.com/users \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

# 🗁 Extracting an OAuth Token with jq

If the authorization server returns JSON, `jq` can extract the access token.

```bash
TOKEN_RESPONSE=$(curl -sS -X POST \
  https://auth.example.com/oauth/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "grant_type=client_credentials" \
  --data-urlencode "client_id=$CLIENT_ID" \
  --data-urlencode "client_secret=$CLIENT_SECRET")
```

Extract the token:

```bash
ACCESS_TOKEN=$(printf '%s' "$TOKEN_RESPONSE" | jq -r '.access_token')
```

Use the token:

```bash
curl https://api.example.com/users \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

For production scripts, also validate the HTTP status, JSON response, token presence, and expiration before using the token.

# 🗁 OAuth 2.0 Authorization Code Flow

The Authorization Code flow is commonly used when a user grants an application access to protected resources.

A simplified workflow:

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client Application
    participant A as Authorization Server
    participant R as Resource Server
    U->>C: Start sign-in
    C->>A: Redirect to authorization endpoint
    A->>U: Request authentication and consent
    U->>A: Authenticate and approve
    A-->>C: Return authorization code
    C->>A: Exchange code with token request
    A-->>C: Return access token
    C->>R: API request with Bearer token
    R-->>C: Protected resource
```

For public clients, use Authorization Code with PKCE where supported. Do not place a confidential client secret in browser-based or other public-client applications.

cURL can make HTTP requests to authorization and token endpoints, but an interactive browser redirect, callback handling, and secure state management generally require additional application logic.

# 🗁 Client Certificate Authentication

Some servers require clients to present a TLS certificate before allowing access.

This is commonly used in enterprise integrations and secure service-to-service communication.

Use `--cert` to provide the client certificate:

```bash
curl https://api.example.com/secure \
  --cert client.crt
```

If the private key is stored separately:

```bash
curl https://api.example.com/secure \
  --cert client.crt \
  --key client.key
```

If the certificate is password-protected:

```bash
curl https://api.example.com/secure \
  --cert client.crt:certificate-password \
  --key client.key
```

Avoid placing certificate passwords directly in scripts or shell history.

# 🗁 Mutual TLS Authentication

Mutual TLS, commonly called mTLS, is a TLS configuration in which both the client and server authenticate each other using certificates.

In ordinary HTTPS:

* The client verifies the server certificate.
* The server may optionally authenticate the client using another mechanism.

In mTLS:

* The client verifies the server certificate.
* The server requests and validates the client's certificate.

Example:

```bash
curl https://api.example.com/secure \
  --cert client.crt \
  --key client.key \
  --cacert server-ca.crt
```

The `--cacert` option specifies the CA certificate used to verify the server certificate.

```mermaid
sequenceDiagram
    participant C as cURL Client
    participant S as Secure API Server
    C->>S: Initiate TLS connection
    S-->>C: Server certificate
    C->>C: Validate server certificate
    S-->>C: Request client certificate
    C->>S: Client certificate and proof of private key
    S->>S: Validate client certificate
    S-->>C: Complete TLS handshake
    C->>S: Send HTTP request
    S-->>C: Return API response
```

The server must be configured to request and validate client certificates. Supplying a client certificate alone does not make a server enforce mTLS.

# 🗁 Cookie-Based Authentication

Some web applications authenticate users through session cookies.

A server may return a session cookie:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

cURL can store cookies in a cookie jar.

Save cookies:

```bash
curl -c cookies.txt \
  https://example.com/login
```

Send stored cookies:

```bash
curl -b cookies.txt \
  https://example.com/dashboard
```

Use the same file for reading and writing cookies:

```bash
curl -b cookies.txt -c cookies.txt \
  https://example.com/dashboard
```

Cookie-based authentication is especially common in traditional web applications.

# 🗁 Sending a Cookie Manually

Use the `Cookie` header to send a specific cookie:

```bash
curl https://example.com/dashboard \
  -H "Cookie: session_id=abc123"
```

Multiple cookies can be included:

```bash
curl https://example.com/dashboard \
  -H "Cookie: session_id=abc123; theme=dark"
```

For more complete cookie handling, use cURL's cookie engine with `-b` and `-c`.

# 🗁 HTTP Authentication Challenge

HTTP servers can request authentication through the `WWW-Authenticate` response header.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted Area"
```

The client can then retry with the required credentials.

The general challenge-response process:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request protected resource
    S-->>C: 401 Unauthorized
    Note over S,C: WWW-Authenticate challenge
    C->>S: Retry with authentication credentials
    S->>S: Validate credentials
    alt Credentials valid
        S-->>C: 200 OK
    else Credentials invalid
        S-->>C: 401 Unauthorized
    end
```

Use verbose mode to inspect authentication exchanges:

```bash
curl -v https://api.example.com/protected
```

# 🗁 Authentication-Related HTTP Status Codes

| Status code | Meaning | Typical situation |
|---|---|---|
| `200 OK` | Request succeeded | Authentication and authorization succeeded |
| `201 Created` | Resource created | Authenticated creation request succeeded |
| `204 No Content` | Request succeeded without response body | Successful operation with no representation |
| `400 Bad Request` | Invalid request | Malformed authentication parameters or payload |
| `401 Unauthorized` | Authentication required or failed | Missing, invalid, or expired credentials |
| `403 Forbidden` | Access denied | Authenticated client lacks permission |
| `407 Proxy Authentication Required` | Proxy authentication required | Proxy expects credentials |
| `429 Too Many Requests` | Rate limit exceeded | Client exceeded an API usage limit |

A `401` response generally indicates an authentication problem, while `403` generally indicates that the request was understood but access was refused.

# 🗁 Proxy Authentication

Some network environments require authentication before allowing traffic through an HTTP proxy.

Use `-U` or `--proxy-user`:

```bash
curl -x http://proxy.example.com:8080 \
  -U alice \
  https://api.example.com/data
```

The long option is:

```bash
curl --proxy-user alice \
  --proxy http://proxy.example.com:8080 \
  https://api.example.com/data
```

cURL prompts for the proxy password when it is not supplied.

Proxy authentication is separate from authentication with the destination API.

# 🗁 Authentication with Configuration Files

You can store reusable cURL options in a configuration file.

Create a file named `.curlrc`:

```text
user = "alice"
basic
```

Run:

```bash
curl https://api.example.com/protected
```

For a bearer token, a configuration file can contain:

```text
header = "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Use a protected file location and restrict permissions:

```bash
chmod 600 ~/.curlrc
```

Avoid storing long-lived credentials in configuration files when a secure credential manager or runtime secret injection is available.

You can specify a custom configuration file:

```bash
curl --config ./curl-auth.conf \
  https://api.example.com/protected
```

# 🗁 Using `.netrc` for Credentials

The `.netrc` file stores machine-specific login information.

Example:

```text
machine api.example.com
login alice
password secret123
```

Set restrictive permissions:

```bash
chmod 600 ~/.netrc
```

Use it with cURL:

```bash
curl --netrc \
  https://api.example.com/protected
```

You can also specify a custom file:

```bash
curl --netrc-file ./credentials.netrc \
  https://api.example.com/protected
```

By default, `.netrc` is used for supported authentication mechanisms such as Basic Authentication. It is not a general-purpose credential store for bearer tokens or every authentication scheme.

# 🗁 Authentication and TLS Verification

Authentication credentials must be transmitted over a properly verified secure connection.

cURL verifies the server certificate by default when using HTTPS, subject to the TLS backend and trust configuration.

Use a custom CA certificate when necessary:

```bash
curl https://api.example.com/protected \
  --cacert internal-ca.crt \
  -H "Authorization: Bearer $API_TOKEN"
```

Avoid disabling certificate verification with `-k` or `--insecure` in production:

```bash
curl -k https://api.example.com/protected
```

This disables important server certificate verification and can expose credentials to interception.

For private certificate authorities, configure the correct CA certificate instead.

# 🗁 Authentication Method Comparison

| Method | cURL option or header | Common use |
|---|---|---|
| Basic | `-u` or `--user` | Username and password |
| Bearer | `Authorization: Bearer` | Access tokens |
| API Key | Custom header | Application identification |
| Digest | `--digest` | Legacy challenge-response authentication |
| OAuth 2.0 | Bearer token header | Delegated and service authorization |
| Client Certificate | `--cert` and `--key` | Certificate-based client identity |
| Mutual TLS | `--cert`, `--key`, `--cacert` | Mutual certificate authentication |
| Cookie | `-b` and `-c` | Session-based web authentication |
| Proxy | `--proxy-user` | Proxy server authentication |

# 🗁 Troubleshooting Authentication Problems

**401 Unauthorized**

Possible causes:

* Missing credentials.
* Invalid username or password.
* Expired access token.
* Incorrect authentication scheme.
* Incorrect token audience or issuer.
* API key supplied through the wrong header.

Inspect the response:

```bash
curl -i https://api.example.com/protected
```

Check the authentication header format and credential validity.

**403 Forbidden**

Possible causes:

* Insufficient permissions.
* Missing API scope.
* Restricted IP address.
* Resource-level access restrictions.
* Account or application policy restrictions.

Verify the permissions associated with the authenticated identity.

**407 Proxy Authentication Required**

The proxy requires credentials.

```bash
curl -x http://proxy.example.com:8080 \
  -U alice \
  https://api.example.com/data
```

**Invalid client certificate**

Possible causes:

* Incorrect certificate file.
* Missing private key.
* Expired certificate.
* Untrusted issuing CA.
* Certificate does not match the private key.
* Server does not trust the client certificate issuer.

Inspect the certificate:

```bash
openssl x509 -in client.crt -noout -subject -issuer -dates
```

**TLS certificate verification failure**

Possible causes:

* Missing CA certificate.
* Expired server certificate.
* Incorrect hostname.
* Incomplete certificate chain.
* Incorrect system trust store.

Use a trusted CA certificate:

```bash
curl https://api.example.com/protected \
  --cacert internal-ca.crt
```

# 🗁 Debugging Authentication with Verbose Mode

Verbose mode provides information about HTTP requests, responses, and TLS connections.

```bash
curl -v \
  -u alice \
  https://api.example.com/protected
```

For a bearer token:

```bash
curl -v \
  -H "Authorization: Bearer $API_TOKEN" \
  https://api.example.com/protected
```

Verbose output may expose authentication credentials and cookies. Redact sensitive information before sharing logs.

# 🗁 Secure Authentication Practices

* Prefer HTTPS for all authenticated requests.
* Never use Basic Authentication over unencrypted HTTP.
* Store API keys and tokens outside source code.
* Avoid placing credentials directly in shell history.
* Use environment variables or secure secret managers where appropriate.
* Restrict access to credential and configuration files.
* Rotate credentials periodically according to organizational policy.
* Use short-lived access tokens when supported.
* Request only the permissions and OAuth scopes required.
* Validate TLS certificates instead of disabling verification.
* Do not expose tokens in URLs unless the API explicitly requires that mechanism.
* Redact authorization headers and cookies from logs.
* Avoid committing `.netrc`, `.curlrc`, or secret files to Git repositories.
* Use client certificates and mTLS when required by the service's security architecture.

# 🗁 Practical Authentication Workflows

**Basic Authentication**

```bash
curl -u alice \
  https://api.example.com/profile
```

**Bearer Token**

```bash
export API_TOKEN="your_access_token"

curl https://api.example.com/profile \
  -H "Authorization: Bearer $API_TOKEN"
```

**API Key**

```bash
curl https://api.example.com/data \
  -H "X-API-Key: $API_KEY"
```

**Digest Authentication**

```bash
curl --digest -u alice \
  https://api.example.com/protected
```

**Client Certificate**

```bash
curl https://api.example.com/secure \
  --cert client.crt \
  --key client.key
```

**Cookie Session**

```bash
curl -c cookies.txt \
  -X POST https://example.com/login \
  --data-urlencode "username=alice" \
  --data-urlencode "password=$PASSWORD"

curl -b cookies.txt \
  https://example.com/dashboard
```

# 🗁 Exercises

**Beginner**

* Access a protected endpoint using Basic Authentication.
* Use `-u` without a password and observe the interactive prompt.
* Send a bearer token through the `Authorization` header.
* Send an API key through a custom HTTP header.
* Inspect a `401 Unauthorized` response using `-i`.

**Intermediate**

* Store an access token in an environment variable and reuse it.
* Authenticate using Digest Authentication against a compatible test server.
* Save cookies to a file and reuse them in another request.
* Configure `.netrc` and authenticate using `--netrc`.
* Use a custom CA certificate to verify an HTTPS server.

**Advanced**

* Obtain an OAuth 2.0 access token using the Client Credentials grant.
* Extract the token from a JSON response using `jq`.
* Build a script that validates token acquisition before calling an API.
* Configure a request using a client certificate and private key.
* Test an mTLS-enabled API.
* Design a secure credential-handling workflow for automated API integration.

# 🗁 References

* [curl Manual — Authentication](https://curl.se/docs/manpage.html#Authentication)
* [curl Manual — `--user`](https://curl.se/docs/manpage.html#-u)
* [curl Manual — `--basic`](https://curl.se/docs/manpage.html#--basic)
* [curl Manual — `--digest`](https://curl.se/docs/manpage.html#--digest)
* [curl Manual — `--cert`](https://curl.se/docs/manpage.html#--cert)
* [curl Manual — `--key`](https://curl.se/docs/manpage.html#--key)
* [curl Manual — `--cacert`](https://curl.se/docs/manpage.html#--cacert)
* [curl Manual — `--netrc`](https://curl.se/docs/manpage.html#--netrc)
* [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
* [RFC 6749 — OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 7617 — Basic HTTP Authentication](https://www.rfc-editor.org/rfc/rfc7617)
* [RFC 7616 — HTTP Digest Access Authentication](https://www.rfc-editor.org/rfc/rfc7616)
