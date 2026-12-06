# Backend Authentication Problem

Backend authentication problems occur when an application cannot correctly verify the identity of a user, client, or service attempting to access a protected resource.

Authentication establishes who or what is making a request. It is commonly implemented through passwords, access tokens, API keys, session cookies, certificates, or external identity providers.

Authentication failures can prevent users from logging in, cause API requests to be rejected, or interrupt communication between backend services.

Common symptoms include:

* Login requests return `401 Unauthorized`.
* Valid credentials are rejected.
* Access tokens are reported as invalid or expired.
* Session cookies are not recognized.
* Token refresh requests fail.
* OAuth or OpenID Connect login fails.
* API clients cannot authenticate.
* Users are repeatedly redirected to the login page.
* Authentication works locally but fails in production.
* Backend services reject requests from other services.

Common causes include:

* Incorrect username or password.
* Invalid, expired, or malformed access tokens.
* Incorrect token signing key.
* JWT issuer or audience mismatch.
* Incorrect password hashing or verification.
* Session storage problems.
* Cookie configuration errors.
* Clock synchronization problems.
* Incorrect OAuth client configuration.
* Identity provider connectivity problems.
* Missing authentication middleware.
* Incorrect environment variables.

The objective is to identify the authentication mechanism, inspect the failure, verify the credentials or token, correct the configuration or implementation, and confirm that legitimate users and clients can authenticate successfully.

# 🗁 Understand the Authentication Lifecycle

A typical backend authentication process follows these stages:

```mermaid id="a8f6v2"
flowchart TD
    A["Client Sends Login Request"] --> B["Backend Receives Credentials"]
    B --> C["Validate Request Format"]
    C --> D{"Request Valid?"}
    D -->|No| E["Return Validation Error"]
    D -->|Yes| F["Retrieve User or Client"]
    F --> G["Verify Credentials"]
    G --> H{"Credentials Valid?"}
    H -->|No| I["Return Authentication Failure"]
    H -->|Yes| J["Create Session or Issue Token"]
    J --> K["Return Authentication Result"]
    K --> L["Client Sends Authenticated Request"]
    L --> M["Backend Validates Session or Token"]
    M --> N{"Identity Valid?"}
    N -->|No| O["Return 401 Unauthorized"]
    N -->|Yes| P["Continue to Authorization"]
```

Authentication and authorization are separate processes.

* Authentication verifies identity.
* Authorization determines whether the authenticated identity has permission to perform an operation.

A successful login does not automatically grant access to every application resource.

# 🗁 Identify Common Authentication Mechanisms

| Mechanism | Description | Common failure |
|---|---|---|
| Username and password | User identity verified using stored password credentials | Incorrect credentials or password verification |
| Session authentication | Server maintains authenticated session state | Missing or expired session |
| JWT authentication | Client presents a signed token | Invalid signature, expiration, or claims |
| API key authentication | Client provides a configured API key | Invalid or revoked key |
| OAuth 2.0 | Authorization framework for delegated access | Invalid client configuration or token |
| OpenID Connect | Identity layer built on OAuth 2.0 | Invalid ID token or issuer |
| Client certificate | Client identity verified using TLS certificates | Invalid or untrusted certificate |
| Basic authentication | Credentials sent using HTTP Basic authentication | Incorrect credentials or missing header |

Identify the authentication mechanism before troubleshooting. Different mechanisms require different diagnostic procedures.

# 🗁 Step 1: Identify the Authentication Error

Start by collecting the complete authentication error.

Common HTTP responses include:

| Status code | Meaning | Possible cause |
|---|---|---|
| `400` | Bad Request | Malformed login request |
| `401` | Unauthorized | Missing or invalid authentication |
| `403` | Forbidden | Identity authenticated but access is not permitted |
| `404` | Not Found | Login or token endpoint does not exist |
| `408` | Request Timeout | Authentication request timed out |
| `429` | Too Many Requests | Login rate limit exceeded |
| `500` | Internal Server Error | Unexpected authentication service failure |
| `502` | Bad Gateway | Identity provider or upstream service returned an invalid response |
| `503` | Service Unavailable | Authentication service is unavailable |

Collect:

* Affected user or client identifier, using a non-sensitive reference.
* Authentication endpoint.
* HTTP method.
* Response status.
* Response body.
* Authentication mechanism.
* Timestamp.
* Application environment.
* Relevant server logs.
* Recent authentication configuration changes.

Do not record plaintext passwords, access tokens, refresh tokens, or session secrets in troubleshooting reports.

# 🗁 Step 2: Reproduce the Login Failure

Reproduce the failure using the same authentication endpoint and request format.

Example login request:

```bash
curl -i -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "example-password"
  }'
```

Inspect:

* Whether the endpoint is reachable.
* Whether the request method is correct.
* Whether the request body is valid JSON.
* Whether required fields are present.
* Whether the backend returns the expected status.
* Whether the response contains an authentication token or session cookie.

Use a dedicated test account in a non-production environment whenever possible.

Compare a successful login request with a failing one to identify differences in payload, headers, or client behavior.

# 🗁 Step 3: Verify Username and Password

For username-and-password authentication, confirm that the supplied credentials correspond to the expected user account.

Common problems include:

* Incorrect username or email.
* Incorrect password.
* Account does not exist.
* Account is disabled or locked.
* Password was recently changed.
* Password contains unexpected whitespace.
* Login uses the wrong identity field.
* Case normalization differs between registration and login.

Check the user record using the application's database or user-management interface.

Avoid directly displaying stored password hashes or plaintext credentials.

A secure application should never store passwords in plaintext. Passwords should be stored using a dedicated password-hashing algorithm such as Argon2id, bcrypt, or scrypt.

# 🗁 Step 4: Verify Password Hashing and Comparison

Password verification failures can occur when registration and login use inconsistent hashing or verification logic.

Example Node.js implementation using bcrypt:

```javascript
const bcrypt = require("bcrypt");

async function verifyPassword(plainPassword, passwordHash) {
    return bcrypt.compare(plainPassword, passwordHash);
}
```

Example login logic:

```javascript
async function authenticateUser(email, password) {
    const user = await findUserByEmail(email);

    if (!user) {
        return null;
    }

    const passwordMatches = await bcrypt.compare(
        password,
        user.passwordHash
    );

    if (!passwordMatches) {
        return null;
    }

    return user;
}
```

Check:

* Registration and login use compatible algorithms.
* The stored hash is complete and correctly encoded.
* The correct database field is used.
* Password normalization is consistent.
* Hash verification is asynchronous where required.
* Password migration logic is correct.

Do not hash a password again and compare the newly generated hash directly with the stored hash when the algorithm uses a random salt. Use the algorithm's verification function.

# 🗁 Step 5: Check User Account Status

Authentication can fail even when credentials are correct if the account is not allowed to authenticate.

Possible account states include:

* Active.
* Disabled.
* Locked.
* Suspended.
* Pending email verification.
* Password reset required.
* Deleted.
* Temporarily blocked after repeated failures.

Inspect the account status through the application's user-management system.

Example database query:

```sql
SELECT
    id,
    email,
    is_active,
    is_verified,
    is_locked
FROM users
WHERE email = 'user@example.com';
```

The actual column names depend on the application schema.

Verify that:

* The account exists.
* The account is active.
* Required verification is complete.
* The account is not locked.
* Password reset requirements are satisfied.
* Authentication policy allows the login method.

Use a controlled account recovery or administrative process to correct account state.

# 🗁 Step 6: Inspect JWT Access Tokens

JSON Web Tokens (JWTs) are commonly used for stateless authentication.

A JWT typically contains three Base64URL-encoded sections:

```text
header.payload.signature
```

Example claims:

```json
{
  "sub": "user-123",
  "iss": "https://auth.example.com",
  "aud": "backend-api",
  "iat": 1790000000,
  "exp": 1790003600
}
```

Important claims include:

| Claim | Purpose |
|---|---|
| `sub` | Identifies the token subject |
| `iss` | Identifies the token issuer |
| `aud` | Identifies the intended audience |
| `iat` | Token issuance time |
| `exp` | Token expiration time |
| `nbf` | Time before which the token is not valid |
| `jti` | Unique token identifier |

Inspect the token's structure and claims using a trusted local debugging tool.

Decoding a JWT does not verify its signature or establish that the token is trustworthy.

Check:

* Token format.
* Signature algorithm.
* Signing key.
* Issuer.
* Audience.
* Expiration.
* Not-before time.
* Required claims.

Never trust a token merely because its payload can be decoded.

# 🗁 Step 7: Verify JWT Signature and Validation Configuration

The backend must validate JWT signatures and relevant claims.

Example using the `jsonwebtoken` package:

```javascript
const jwt = require("jsonwebtoken");

function verifyAccessToken(token) {
    return jwt.verify(
        token,
        process.env.JWT_SECRET,
        {
            algorithms: ["HS256"],
            issuer: "https://auth.example.com",
            audience: "backend-api"
        }
    );
}
```

Check:

* The signing secret or public key matches the issuer.
* The configured algorithm matches the token.
* The expected issuer is correct.
* The expected audience is correct.
* The token has not expired.
* The token is not used before its `nbf` time.
* Required claims are present.

For asymmetric signing algorithms such as RS256, the issuer signs with a private key and the backend verifies using the corresponding public key.

Do not accept arbitrary algorithms or disable signature verification to bypass authentication failures.

# 🗁 Step 8: Check Access Token Expiration

An access token may be valid when issued but rejected after expiration.

JWT expiration is normally represented by the `exp` claim.

Inspect:

* Token issuance time.
* Expiration time.
* Access token lifetime.
* Server clock.
* Token refresh behavior.
* Client token storage.
* Authentication middleware.

Example token refresh flow:

```mermaid id="j8x4np"
sequenceDiagram
    participant C as Client
    participant B as Backend
    participant D as Token Store

    C->>B: Request with Access Token
    B->>B: Validate Access Token
    B-->>C: 401 Token Expired
    C->>B: Submit Refresh Token
    B->>D: Validate Refresh Token
    D-->>B: Token Valid
    B->>B: Issue New Access Token
    B-->>C: Return New Access Token
    C->>B: Retry Original Request
    B-->>C: Return API Response
```

Refresh tokens should be handled according to the application's security policy.

Use refresh-token rotation and revocation where appropriate. Do not allow an expired access token to remain valid simply to avoid implementing token refresh correctly.

# 🗁 Step 9: Verify Token Refresh Configuration

Token refresh failures may occur because of incorrect refresh-token storage, expiration, rotation, or validation.

Check:

* Refresh token exists.
* Refresh token is not expired.
* Refresh token belongs to the expected client and user.
* Refresh token has not been revoked.
* Rotation logic is consistent.
* Refresh endpoint is correctly configured.
* Client stores the replacement token.
* Concurrent refresh requests are handled safely.

For applications using refresh-token rotation, a successful refresh may invalidate the previous refresh token.

Ensure that the client updates its stored token after receiving the replacement.

Avoid sending refresh tokens to unrelated API endpoints or storing them in insecure browser-accessible locations.

# 🗁 Step 10: Check Session-Based Authentication

Applications using server-side sessions rely on a session identifier stored by the client and session state maintained by the server.

Common problems include:

* Session cookie is not sent.
* Session has expired.
* Session storage is unavailable.
* Session identifier changes unexpectedly.
* Multiple application instances do not share session state.
* Session secret differs between instances.
* Cookie attributes prevent browser transmission.

For Express applications, inspect session configuration.

Example:

```javascript
const session = require("express-session");

app.use(session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
        httpOnly: true,
        secure: process.env.NODE_ENV === "production",
        sameSite: "lax",
        maxAge: 60 * 60 * 1000
    }
}));
```

For production deployments behind a trusted reverse proxy, configure proxy awareness correctly when secure cookies depend on the forwarded HTTPS connection.

Use a shared session store such as Redis when multiple backend instances must access the same sessions.

Do not use the default in-memory session store for a production deployment that requires persistent or shared sessions.

# 🗁 Step 11: Inspect Browser Cookie Configuration

Browser-based authentication may fail because cookies are not stored or transmitted.

Inspect cookies in browser developer tools:

1. Open Developer Tools.
2. Select the Application or Storage panel.
3. Open Cookies.
4. Select the backend domain.
5. Inspect the session cookie.
6. Check whether the cookie is present and whether its attributes match the deployment.

Important cookie attributes:

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents JavaScript access to the cookie |
| `Secure` | Restricts transmission to secure connections |
| `SameSite` | Controls cross-site cookie transmission |
| `Domain` | Defines the cookie's domain scope |
| `Path` | Defines the cookie's path scope |
| `Expires` / `Max-Age` | Controls cookie lifetime |

Common problems include:

* `Secure` cookie used over HTTP.
* Incorrect domain.
* Incorrect path.
* Cookie expiration.
* `SameSite` configuration incompatible with the login flow.
* Cross-origin requests missing credentials.

For cross-origin requests using cookies, the frontend must send credentials where appropriate.

Example browser request:

```javascript
fetch("https://api.example.com/api/profile", {
    method: "GET",
    credentials: "include"
});
```

The backend must also return compatible CORS headers and allow credentials for the expected origin.

# 🗁 Step 12: Check OAuth 2.0 and OpenID Connect Configuration

OAuth 2.0 and OpenID Connect integrations depend on correct client and identity-provider configuration.

Common problems include:

* Incorrect client ID.
* Incorrect client secret.
* Invalid redirect URI.
* Incorrect authorization endpoint.
* Incorrect token endpoint.
* Invalid scopes.
* Invalid issuer.
* Incorrect audience.
* Invalid state parameter.
* Nonce validation failure.
* Identity provider unavailable.

Inspect the identity provider configuration.

For OpenID Connect, verify the discovery document:

```bash
curl -s https://auth.example.com/.well-known/openid-configuration
```

Check:

* Issuer.
* Authorization endpoint.
* Token endpoint.
* User information endpoint.
* JSON Web Key Set (JWKS) URI.
* Supported signing algorithms.

The redirect URI registered with the identity provider must match the URI used by the application according to the provider's matching rules.

For browser and server-side authorization flows, use Authorization Code Flow with PKCE where appropriate.

Do not expose confidential client secrets in frontend JavaScript or public application bundles.

# 🗁 Step 13: Check API Key Authentication

Some backend services authenticate clients using API keys.

Example request:

```bash
curl -i http://localhost:3000/api/data \
  -H "X-API-Key: YOUR_API_KEY"
```

Common problems include:

* Missing API key.
* Incorrect key.
* Revoked key.
* Expired key.
* Incorrect header name.
* Key belongs to another environment.
* Key is associated with an inactive client.
* Backend reads the wrong configuration variable.

Inspect the API key management system.

Verify that:

* The key exists.
* The key is active.
* The key belongs to the expected client.
* The key has not been revoked.
* The correct header is used.
* The backend compares the key securely.

Do not log full API keys. Use a non-sensitive identifier or a redacted representation when troubleshooting.

Rotate exposed or compromised keys through the normal credential-management process.

# 🗁 Step 14: Check Authentication Middleware

Authentication middleware must be registered and applied correctly.

Example Express authentication middleware:

```javascript
const jwt = require("jsonwebtoken");

function authenticateToken(req, res, next) {
    const authorization = req.headers.authorization;

    if (!authorization) {
        return res.status(401).json({
            error: "Authentication required"
        });
    }

    const [scheme, token] = authorization.split(" ");

    if (scheme !== "Bearer" || !token) {
        return res.status(401).json({
            error: "Invalid authorization header"
        });
    }

    try {
        req.user = jwt.verify(
            token,
            process.env.JWT_SECRET,
            {
                algorithms: ["HS256"]
            }
        );

        next();
    } catch (error) {
        return res.status(401).json({
            error: "Invalid or expired access token"
        });
    }
}
```

Apply middleware to protected routes:

```javascript
app.get(
    "/api/profile",
    authenticateToken,
    getProfile
);
```

Check:

* Middleware is registered.
* Middleware executes before protected route handlers.
* Public endpoints are not unintentionally protected.
* Protected endpoints do not bypass authentication.
* Token validation errors are handled correctly.
* Authentication context is passed to downstream handlers.

Do not confuse middleware registration order with authorization policy. Authentication should establish identity before authorization checks are performed.

# 🗁 Step 15: Check Environment Variables and Secrets

Authentication depends on secrets and configuration values that may differ between environments.

Common variables include:

```env
JWT_SECRET=your-secret-value
JWT_ISSUER=https://auth.example.com
JWT_AUDIENCE=backend-api
SESSION_SECRET=your-session-secret
OAUTH_CLIENT_ID=your-client-id
OAUTH_CLIENT_SECRET=your-client-secret
```

Verify:

* Required variables exist.
* Variable names match application code.
* Secrets are correct for the environment.
* Secret rotation was completed consistently.
* All application instances use compatible configuration.
* Production secrets are not replaced by development values.
* Secret-manager permissions allow the application to read them.

For systemd:

```bash
sudo systemctl cat my-backend.service
```

For Docker:

```bash
docker inspect backend-container
```

For Kubernetes:

```bash
kubectl describe deployment backend
```

Avoid printing secret values into shared terminal output or application logs.

A signing-key change may invalidate previously issued tokens. Coordinate key rotation and token lifetime policies to avoid unexpected authentication outages.

# 🗁 Step 16: Check System Clock Synchronization

Authentication mechanisms that depend on timestamps may fail when system clocks are incorrect.

JWT validation can be affected by:

* Expiration time.
* Issued-at time.
* Not-before time.
* Token validity windows.

Inspect system time:

```bash
date -u
```

Check synchronization:

```bash
timedatectl status
```

If required, enable time synchronization through the system's configured time service:

```bash
sudo timedatectl set-ntp true
```

Verify that the backend server, identity provider, and other relevant systems have synchronized clocks.

Small clock differences may be tolerated through a controlled clock-skew allowance, but large differences should be corrected at the system level.

# 🗁 Step 17: Check Authentication Service Availability

Authentication may depend on an external identity provider or a dedicated authentication service.

Check service connectivity:

```bash
curl -I https://auth.example.com
```

Check DNS resolution:

```bash
getent hosts auth.example.com
```

Check HTTPS connectivity:

```bash
nc -vz auth.example.com 443
```

Inspect:

* Identity provider availability.
* DNS resolution.
* TLS certificate validity.
* Network connectivity.
* Token endpoint availability.
* API rate limits.
* Client credentials.
* Authentication service logs.

If authentication uses a remote identity provider, distinguish a user credential failure from an infrastructure failure.

For example, an unavailable token endpoint may cause a login failure even when the user's credentials are correct.

# 🗁 Step 18: Inspect Authentication Logs

Authentication logs help identify repeated failures and distinguish configuration problems from invalid credentials.

For a systemd-managed backend:

```bash
sudo journalctl -u my-backend.service -n 200
```

Follow logs:

```bash
sudo journalctl -u my-backend.service -f
```

For Docker:

```bash
docker logs --tail 200 backend-container
```

For Kubernetes:

```bash
kubectl logs backend-pod --tail=200
```

Useful log fields include:

* Timestamp.
* Request ID.
* Authentication mechanism.
* Non-sensitive user identifier.
* Authentication result.
* Failure category.
* Identity provider response.
* Application instance.
* Source network information where appropriate.

Never log plaintext passwords, complete bearer tokens, refresh tokens, session identifiers, or API secrets.

Avoid recording more personal information than is necessary for security monitoring and troubleshooting.

# 🗁 Step 19: Verify Authentication After Fixing

After correcting the problem, test the complete authentication flow.

Test cases should include:

| Test case | Expected result |
|---|---|
| Valid username and password | Authentication succeeds |
| Incorrect password | Authentication fails |
| Unknown user | Controlled authentication failure |
| Disabled account | Login rejected according to policy |
| Valid access token | Protected endpoint accepts request |
| Expired access token | Authentication rejected |
| Invalid token signature | Authentication rejected |
| Incorrect token audience | Authentication rejected |
| Missing authorization header | `401 Unauthorized` |
| Invalid session | Login required |
| Valid refresh token | New access token issued |
| Revoked refresh token | Refresh rejected |
| Invalid API key | API request rejected |
| Valid API key | Request authenticated |

Example authenticated API request:

```bash
curl -i http://localhost:3000/api/profile \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Verify:

* Login works.
* Tokens or sessions are created correctly.
* Protected endpoints accept valid authentication.
* Invalid credentials are rejected.
* Expired tokens are rejected.
* Refresh behavior works.
* Logout and token revocation work.
* Cookies are stored and transmitted correctly.
* External identity provider integration works.
* No authentication secrets appear in logs.

Run automated tests:

```bash
npm test
```

For Python:

```bash
python -m pytest
```

For Java Maven:

```bash
mvn verify
```

For .NET:

```bash
dotnet test
```

Monitor authentication failure rates after deployment to ensure the problem has been resolved.

# 🗁 Common Authentication Problems and Solutions

| Problem | Likely cause | Corrective action |
|---|---|---|
| Invalid username or password | Incorrect credentials or password verification | Verify user record and password-hashing logic |
| User account rejected | Disabled, locked, or unverified account | Review account status and recovery policy |
| JWT invalid | Invalid signature or malformed token | Verify signing key and token format |
| JWT expired | Access token lifetime exceeded | Implement the correct refresh flow |
| JWT issuer mismatch | Incorrect issuer configuration | Align token issuer and backend validation |
| JWT audience mismatch | Token intended for another service | Verify audience configuration |
| Refresh token rejected | Expired, revoked, or rotated token | Review refresh-token lifecycle |
| Session not found | Missing or expired session | Inspect cookies and session storage |
| Cookie not transmitted | Incorrect cookie attributes | Verify domain, path, Secure, and SameSite |
| OAuth login failure | Incorrect client or redirect configuration | Verify provider settings and redirect URI |
| API key rejected | Invalid, expired, or revoked key | Verify key status and client association |
| Authentication service unavailable | Identity provider or network failure | Restore connectivity and inspect provider health |
| Authentication fails intermittently | Inconsistent secrets, clocks, or session stores | Compare instances and synchronization |
| Authentication middleware bypassed | Incorrect route or middleware configuration | Review middleware registration and route protection |

# 🗁 Prevent Future Authentication Problems

**Credential management**

* Use secure password hashing.
* Enforce appropriate password policies.
* Provide controlled account recovery.
* Implement account lockout or abuse protection.
* Rotate credentials when required.
* Store secrets in a dedicated secret manager.

**Token security**

* Validate JWT signatures.
* Verify issuer and audience.
* Enforce token expiration.
* Use appropriate signing algorithms.
* Rotate signing keys carefully.
* Implement refresh-token rotation and revocation.
* Protect tokens during storage and transmission.

**Session security**

* Use HTTPS.
* Set appropriate cookie attributes.
* Use secure session storage.
* Share session state across application instances.
* Regenerate session identifiers after authentication.
* Invalidate sessions during logout.

**Monitoring**

* Log authentication outcomes.
* Monitor repeated failures.
* Track identity provider availability.
* Detect unusual authentication patterns.
* Alert on abnormal failure rates.
* Avoid logging credentials and tokens.

**Testing**

* Test valid and invalid credentials.
* Test expired and malformed tokens.
* Test refresh-token behavior.
* Test session expiration.
* Test account lockout.
* Test identity provider failures.
* Include authentication regression tests.

# 🗁 Troubleshooting Checklist

Use this checklist when backend authentication fails.

* [ ] Identify the authentication mechanism.
* [ ] Record the affected endpoint and HTTP status.
* [ ] Reproduce the failure with a test account.
* [ ] Verify username and password handling.
* [ ] Check account status.
* [ ] Inspect password-hashing and comparison logic.
* [ ] Validate JWT structure and signature.
* [ ] Check token expiration, issuer, and audience.
* [ ] Inspect refresh-token configuration.
* [ ] Verify session storage and session lifetime.
* [ ] Inspect browser cookie attributes.
* [ ] Check OAuth and OpenID Connect configuration.
* [ ] Verify API key status and configuration.
* [ ] Inspect authentication middleware.
* [ ] Check environment variables and secret availability.
* [ ] Verify system clock synchronization.
* [ ] Test identity provider connectivity.
* [ ] Inspect authentication logs.
* [ ] Apply the correction.
* [ ] Test valid and invalid authentication scenarios.
* [ ] Verify protected API endpoints.
* [ ] Monitor authentication behavior after deployment.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Backend authentication problems occur when an application cannot correctly verify the identity of a user, client, or service.

Common causes include invalid credentials, password verification errors, expired tokens, incorrect JWT configuration, session problems, cookie restrictions, OAuth misconfiguration, and unavailable identity providers.

Start by identifying the authentication mechanism and reproducing the failure. Inspect application logs, credentials, token claims, session configuration, and external identity provider connectivity.

After correcting the underlying issue, test successful login, invalid credentials, token expiration, session handling, and protected API access.

A reliable authentication system should verify identity consistently, protect credentials and tokens, handle failures predictably, and provide useful security monitoring.
