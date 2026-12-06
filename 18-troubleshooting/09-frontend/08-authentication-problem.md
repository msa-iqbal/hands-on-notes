# Frontend Authentication Problem

Frontend authentication problems occur when a web application cannot correctly establish, maintain, validate, or terminate a user's authenticated session.

Authentication verifies the identity of a user. It determines whether someone is who they claim to be.

Frontend applications commonly interact with authentication systems to:

* Register users.
* Authenticate users with credentials.
* Maintain authenticated sessions.
* Store or transmit authentication tokens.
* Refresh expired access tokens.
* Retrieve the authenticated user's profile.
* Protect application routes.
* Handle logout.
* Integrate with external identity providers.

Authentication problems can prevent users from logging in, cause unexpected logout, produce repeated login redirects, or make protected resources inaccessible.

Common symptoms include:

* Login requests returning `401 Unauthorized`.
* Login requests returning `403 Forbidden`.
* Users being redirected repeatedly to the login page.
* Authentication succeeding but the application showing an unauthenticated state.
* Access tokens expiring without being refreshed.
* Session cookies not being transmitted.
* Page refresh causing the user to become logged out.
* Protected routes displaying incorrect content.
* OAuth or OpenID Connect callbacks failing.
* Logout not clearing the session.
* Authentication working locally but failing in production.

Example:

```text
POST /api/auth/login

HTTP/1.1 401 Unauthorized
```

Effective troubleshooting requires identifying the authentication mechanism, inspecting the authentication flow, and determining whether the failure originates in frontend state management, credential handling, token validation, cookie configuration, or the identity provider.

# 🗁 Understand Authentication and Authorization

Authentication and authorization are related but different security concepts.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verifies user identity | Logging in with valid credentials |
| Authorization | Determines permitted actions | Checking whether a user can access an admin page |

Typical HTTP responses:

| Status | Meaning |
|---|---|
| 200 | Request succeeded |
| 201 | Resource created |
| 400 | Invalid request |
| 401 | Authentication is missing or invalid |
| 403 | Request is understood but access is denied |
| 404 | Resource not found |
| 419 | Common application-specific or framework-specific CSRF/session error |
| 429 | Too many requests |
| 500 | Internal server error |

A `401` response usually indicates an authentication problem, while `403` generally indicates that the authenticated identity does not have the required permission. Actual API behavior should be verified against its documented contract.

# 🗁 Understand the Authentication Lifecycle

A typical authentication flow includes credential submission, identity verification, session establishment, authenticated requests, session renewal, and logout.

```mermaid
flowchart TD
    A["User Opens Application"] --> B["Frontend Displays Login"]
    B --> C["User Submits Credentials"]
    C --> D["Frontend Sends Authentication Request"]
    D --> E["Authentication Server Validates Credentials"]
    E --> F{"Credentials Valid?"}
    F -->|No| G["Return Authentication Error"]
    G --> B
    F -->|Yes| H["Establish Session or Issue Tokens"]
    H --> I["Frontend Enters Authenticated State"]
    I --> J["User Accesses Protected Resources"]
    J --> K["Backend Validates Session or Token"]
    K --> L{"Authentication Valid?"}
    L -->|Yes| M["Return Protected Resource"]
    L -->|No| N["Refresh Session or Require Login"]
    N --> O{"Renewal Successful?"}
    O -->|Yes| J
    O -->|No| P["Clear Authentication State"]
    P --> B
```

The exact implementation depends on the authentication architecture.

Common approaches include:

* Server-side sessions with cookies.
* JSON Web Tokens (JWT).
* OAuth 2.0.
* OpenID Connect (OIDC).
* Single Sign-On (SSO).
* Identity-provider-managed authentication.

# 🗁 Identify the Authentication Mechanism

Before troubleshooting, determine how the application authenticates users.

| Mechanism | Description | Common failure |
|---|---|---|
| Session-based authentication | Server maintains session state | Missing or expired session cookie |
| JWT authentication | Client sends signed access tokens | Invalid or expired token |
| OAuth 2.0 | Delegated authorization framework | Authorization flow or token exchange failure |
| OpenID Connect | Identity layer built on OAuth 2.0 | ID token validation failure |
| SSO | Authentication across connected applications | Identity provider or federation problem |
| API key | Client supplies an application credential | Missing or invalid API key |

Inspect the application configuration, authentication endpoints, backend documentation, and browser Network tab.

Do not assume every application uses JWT merely because it sends an Authorization header.

# 🗁 Start with Browser Developer Tools

Browser Developer Tools help identify where authentication fails.

Open Developer Tools:

```text
F12
```

Or:

```text
Ctrl + Shift + I
```

Select the **Network** tab.

Then:

1. Enable Preserve log.
2. Clear existing network entries.
3. Reload the application.
4. Reproduce the login or protected-route failure.
5. Filter requests by Fetch/XHR.
6. Locate authentication-related requests.
7. Inspect request and response details.

Common endpoints include:

```text
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/refresh
GET  /api/auth/me
GET  /api/users/profile
```

Inspect the following:

| Field | What to check |
|---|---|
| Request URL | Correct authentication endpoint |
| Request Method | Expected HTTP method |
| Request Payload | Submitted credentials or refresh data |
| Status Code | Authentication result |
| Request Headers | Authorization and Content-Type |
| Response Headers | Set-Cookie and cache controls |
| Cookies | Session cookie presence and attributes |
| Response Body | Authentication error or user information |
| Redirect | Unexpected login or callback redirects |
| Timing | Delays or request timeouts |

Avoid copying authentication tokens, passwords, session cookies, or authorization codes into diagnostic notes.

# 🗁 Troubleshoot Login Failure

A login failure occurs when the application cannot authenticate the supplied credentials or cannot complete the authentication request.

Common causes:

* Incorrect username or password.
* Account disabled or locked.
* Wrong authentication endpoint.
* Incorrect request payload.
* Missing request headers.
* Backend authentication service unavailable.
* Invalid password hashing or verification configuration.
* Identity provider configuration errors.
* Rate limiting.
* Network or CORS failure.

Inspect the login request.

Example:

```javascript
async function login(email, password) {
    const response = await fetch("/api/auth/login", {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "Accept": "application/json"
        },
        body: JSON.stringify({
            email,
            password
        })
    });

    if (!response.ok) {
        throw new Error(
            `Login failed: HTTP ${response.status}`
        );
    }

    return response.json();
}
```

Verify that:

* The correct endpoint is used.
* The expected credential field names are submitted.
* The backend accepts the request content type.
* The request reaches the authentication service.
* The backend returns the expected response.
* Account status permits authentication.

Do not display detailed backend authentication errors that reveal whether a particular account exists. Use appropriate, non-enumerating messages in the user interface.

# 🗁 Troubleshoot Invalid Credentials

An application may reject credentials even when the user believes they are correct.

Investigate:

* Incorrect email or username.
* Password capitalization.
* Leading or trailing whitespace.
* Keyboard layout differences.
* Account lockout.
* Password expiration policies.
* Account verification requirements.
* Authentication against the wrong environment.
* Identity provider account restrictions.

Check whether the frontend modifies credentials before submission.

For example, avoid silently transforming passwords:

```javascript
const normalizedPassword = password.trim();
```

Password whitespace may be intentional. Do not alter password values unless the authentication contract explicitly requires it.

Also verify that the frontend does not accidentally submit stale form state or an empty field.

# 🗁 Troubleshoot HTTP 401 Unauthorized

A `401 Unauthorized` response generally indicates that the request lacks valid authentication credentials.

Common causes:

* Missing access token.
* Expired access token.
* Invalid token signature.
* Incorrect token issuer.
* Incorrect token audience.
* Malformed Authorization header.
* Missing session cookie.
* Expired server-side session.
* Incorrect authentication scheme.
* Token sent to the wrong API environment.

Example incorrect request:

```javascript
fetch("/api/profile");
```

If the endpoint requires bearer authentication, the request may need:

```javascript
fetch("/api/profile", {
    headers: {
        "Authorization": `Bearer ${accessToken}`
    }
});
```

Inspect the Network tab to verify whether the required authentication information is present.

A frontend should not automatically interpret every `401` as proof that a password is incorrect. The user may already be authenticated but have an expired session or an incorrectly transmitted credential.

# 🗁 Troubleshoot HTTP 403 Forbidden

A `403 Forbidden` response usually indicates that the server refuses access to the requested resource.

Possible causes:

* User lacks the required role.
* Account does not have the necessary permissions.
* Resource belongs to another user.
* Organization or tenant restrictions apply.
* Account is suspended.
* CSRF protection rejected the request.
* Backend authorization policy denies access.

Example:

```text
GET /api/admin/users

HTTP/1.1 403 Forbidden
```

Check:

* Authenticated user identity.
* User roles and permissions.
* Resource ownership.
* Organization membership.
* Backend authorization rules.
* CSRF token requirements.

Do not solve a `403` by weakening authorization checks or granting excessive privileges.

# 🗁 Troubleshoot JWT Authentication

JSON Web Tokens are commonly used to represent signed claims between an issuer and a recipient.

A JWT usually contains three Base64URL-encoded parts:

```text
header.payload.signature
```

Typical claims include:

| Claim | Purpose |
|---|---|
| `iss` | Token issuer |
| `sub` | Subject or user identifier |
| `aud` | Intended audience |
| `exp` | Expiration time |
| `iat` | Issued-at time |
| `nbf` | Not-before time |
| `jti` | Token identifier |

Common JWT problems:

* Expired token.
* Invalid signature.
* Wrong signing key.
* Wrong issuer.
* Wrong audience.
* Invalid algorithm configuration.
* Incorrect clock synchronization.
* Token sent without the Bearer scheme.
* Token issued for another environment.

Example:

```javascript
const response = await fetch("/api/profile", {
    headers: {
        "Authorization": `Bearer ${accessToken}`
    }
});
```

A typical Authorization header is:

```http
Authorization: Bearer ACCESS_TOKEN
```

Check the token's metadata using an approved local diagnostic tool or a trusted development environment.

Never paste production access tokens into public JWT decoding websites.

Decoding a JWT does not verify its signature. The backend must perform cryptographic validation and validate relevant claims.

# 🗁 Troubleshoot Expired Access Tokens

Access tokens commonly have limited lifetimes.

When a token expires, protected API requests may return `401 Unauthorized`.

The application may need to obtain a new access token through a refresh mechanism.

Typical flow:

```mermaid
sequenceDiagram
    participant F as Frontend
    participant A as API
    participant I as Identity Provider

    F->>A: Request with Access Token
    A-->>F: 401 Token Expired
    F->>I: Refresh Request
    I-->>F: New Access Token
    F->>A: Retry with New Token
    A-->>F: Successful Response
```

Investigate:

* Access token expiration.
* Refresh token expiration.
* Refresh endpoint URL.
* Refresh request payload.
* Refresh token storage.
* Identity provider availability.
* Concurrent refresh requests.
* Refresh token rotation behavior.

Avoid infinite retry loops.

If refresh fails, clear the appropriate authentication state and require the user to authenticate again.

# 🗁 Troubleshoot Refresh Token Failure

Refresh tokens allow an application to obtain new access tokens without repeatedly asking the user to enter credentials.

Refresh failures may result from:

* Expired refresh token.
* Revoked refresh token.
* Token reuse detection.
* Incorrect client configuration.
* Invalid refresh request.
* Missing refresh cookie.
* Refresh token rotation mismatch.
* Identity provider session expiration.

Example request:

```javascript
async function refreshAccessToken() {
    const response = await fetch("/api/auth/refresh", {
        method: "POST",
        credentials: "include",
        headers: {
            "Content-Type": "application/json"
        }
    });

    if (!response.ok) {
        throw new Error("Unable to refresh session");
    }

    return response.json();
}
```

The exact request depends on the authentication architecture. Some systems use secure cookies, while others use different token exchange mechanisms.

For refresh token rotation:

* Use the newest issued refresh token.
* Handle concurrent refresh attempts.
* Invalidate or retire old refresh tokens according to the server policy.
* Handle reuse detection correctly.
* Do not persist stale refresh credentials.

# 🗁 Troubleshoot Session-Based Authentication

Session-based authentication stores session state on the server and identifies the session through a browser cookie.

Typical flow:

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Application Server

    B->>S: Submit Login Credentials
    S->>S: Validate Credentials
    S-->>B: Set-Cookie: session
    B->>S: Request with Session Cookie
    S->>S: Validate Session
    S-->>B: Protected Resource
```

Common problems:

* Session cookie not created.
* Session cookie not stored.
* Cookie not sent with requests.
* Session expired.
* Server-side session storage unavailable.
* Session identifier regenerated incorrectly.
* Different backend instances do not share session storage.

Inspect browser cookies through Developer Tools.

Verify:

* Cookie name.
* Domain.
* Path.
* Expiration.
* `Secure`.
* `HttpOnly`.
* `SameSite`.

For a cookie-based session, verify that the backend sends an appropriate `Set-Cookie` response header.

Do not attempt to read an `HttpOnly` session cookie through JavaScript. Its purpose includes preventing direct access from client-side scripts.

# 🗁 Troubleshoot Cookie Authentication

Cookies are commonly used to maintain authenticated browser sessions.

Example response:

```http
Set-Cookie: session=SESSION_VALUE; Path=/; HttpOnly; Secure; SameSite=Lax
```

Important cookie attributes:

| Attribute | Purpose |
|---|---|
| `Domain` | Defines the cookie's domain scope |
| `Path` | Defines the URL path scope |
| `Expires` | Defines an expiration date |
| `Max-Age` | Defines the cookie lifetime |
| `Secure` | Sends the cookie over secure connections |
| `HttpOnly` | Prevents JavaScript access |
| `SameSite` | Controls cross-site cookie behavior |

Common cookie problems include:

* Incorrect domain.
* Incorrect path.
* Expired cookie.
* HTTPS requirement not satisfied.
* SameSite policy blocking cross-site transmission.
* Browser privacy restrictions.
* Credential mode not enabled in frontend requests.

For cross-origin cookie requests:

```javascript
fetch("https://api.example.com/profile", {
    credentials: "include"
});
```

The server must also configure credential-compatible CORS responses.

For cross-site cookies, the application may require:

```http
SameSite=None; Secure
```

Browser third-party cookie restrictions may still affect the result.

# 🗁 Troubleshoot Cross-Origin Authentication

Authentication may work in a same-origin development environment but fail when frontend and backend are deployed on different origins.

Example:

```text
Frontend:
https://app.example.com

Backend:
https://api.example.com
```

Investigate:

* CORS origin configuration.
* Credential permission.
* Cookie domain and attributes.
* `credentials: "include"`.
* Authorization header handling.
* Preflight OPTIONS requests.
* Secure cookie requirements.
* Browser third-party cookie policies.

For credentialed requests, the backend must return an explicit allowed origin and:

```http
Access-Control-Allow-Credentials: true
```

A wildcard allowed origin is not valid for credentialed CORS requests.

See the dedicated CORS troubleshooting document for detailed cross-origin configuration.

# 🗁 Troubleshoot OAuth 2.0 Authentication

OAuth 2.0 is an authorization framework that allows applications to obtain limited access to protected resources.

A typical authorization-code flow involves:

1. Frontend initiates authorization.
2. Browser redirects to the authorization server.
3. User authenticates and grants authorization.
4. Authorization server redirects to the registered callback URL.
5. Application exchanges the authorization code for tokens.
6. Application uses the resulting credentials according to its architecture.

Common OAuth problems:

* Invalid client ID.
* Incorrect redirect URI.
* Invalid authorization code.
* Expired authorization code.
* Missing state parameter.
* Incorrect PKCE verifier.
* Token endpoint failure.
* Incorrect scopes.
* Client authentication failure.
* Identity provider configuration mismatch.

Inspect the authorization request and callback.

Important parameters include:

| Parameter | Purpose |
|---|---|
| `client_id` | Identifies the application |
| `redirect_uri` | Registered callback location |
| `response_type` | Requested authorization response type |
| `scope` | Requested permissions |
| `state` | Protects the authorization flow against request forgery |
| `code_challenge` | PKCE challenge |
| `code_challenge_method` | PKCE challenge method |

Use the Authorization Code Flow with PKCE for public browser-based clients.

Do not embed a confidential OAuth client secret in frontend JavaScript.

# 🗁 Troubleshoot OpenID Connect

OpenID Connect (OIDC) adds an identity layer on top of OAuth 2.0.

It provides information about the authenticated user through an ID token and related identity endpoints.

Common OIDC problems:

* Invalid ID token.
* Incorrect issuer.
* Incorrect audience.
* Nonce mismatch.
* Invalid signature.
* Expired token.
* Incorrect callback URL.
* Discovery document unavailable.
* JWKS endpoint unavailable.
* Clock synchronization problem.

Check:

* OpenID Connect discovery metadata.
* Issuer URL.
* Client ID.
* Redirect URI.
* ID token signature.
* Audience.
* Expiration.
* Nonce.
* Required scopes.

The frontend should rely on a maintained OIDC client library rather than implementing token validation and authorization flows manually.

# 🗁 Troubleshoot Single Sign-On

Single Sign-On allows users to authenticate through a central identity provider and access multiple connected applications.

Common SSO technologies include:

* OpenID Connect.
* OAuth 2.0-based identity integrations.
* SAML 2.0.

Common problems:

* Identity provider unavailable.
* Incorrect application registration.
* Incorrect callback URL.
* Invalid client configuration.
* Expired identity provider session.
* Incorrect SAML assertion.
* Certificate expiration.
* Clock skew.
* Incorrect audience or recipient.
* Federation metadata mismatch.

Inspect the identity provider's logs and the application callback handling.

For SAML-based systems, verify:

* Identity provider entity ID.
* Service provider entity ID.
* Assertion consumer service URL.
* Signing certificate.
* Assertion audience.
* Assertion expiration.
* NameID mapping.
* Clock synchronization.

Avoid logging full authentication assertions or sensitive identity tokens.

# 🗁 Troubleshoot Authentication Redirect Loops

An authentication redirect loop occurs when the application repeatedly redirects the user between protected routes and login pages.

Example:

```mermaid
flowchart TD
    A["Open Protected Page"] --> B["Check Authentication State"]
    B --> C{"Authenticated?"}
    C -->|No| D["Redirect to Login"]
    D --> E["Login Succeeds"]
    E --> F["Return to Protected Page"]
    F --> B
    C -->|Yes| G["Display Protected Page"]
```

If the application cannot recognize the authenticated session after login, the process may repeat indefinitely.

Common causes:

* Session cookie not stored.
* Cookie not sent on subsequent requests.
* Incorrect authentication state initialization.
* Token refresh failure.
* Incorrect redirect URI.
* Authentication callback not processed.
* Protected route logic incorrectly configured.
* Frontend and backend use different environments.
* Clock skew causes immediate token expiration.

Troubleshooting:

1. Inspect the login response.
2. Verify whether a session cookie or token is issued.
3. Reload the page.
4. Inspect the authentication status request.
5. Verify the authentication state.
6. Inspect redirect destinations.
7. Check token and session expiration.
8. Review route protection logic.

Implement redirect safeguards so that failed authentication does not create an endless redirect cycle.

# 🗁 Troubleshoot Page Refresh Logout

A common frontend authentication problem occurs when a user is authenticated but becomes logged out after refreshing the page.

Possible causes:

* Authentication state exists only in memory.
* Session cookie is not persistent.
* Token storage is incorrect.
* Application does not restore the session on startup.
* Authentication initialization runs after route protection.
* Refresh token request fails.
* Server-side session is not shared between instances.

For applications using session cookies, verify that the browser stores and transmits the session cookie correctly.

For token-based systems, implement a controlled authentication initialization process.

Example:

```javascript
async function initializeAuthentication() {
    try {
        const response = await fetch("/api/auth/me", {
            credentials: "include"
        });

        if (!response.ok) {
            return {
                authenticated: false,
                user: null
            };
        }

        const user = await response.json();

        return {
            authenticated: true,
            user
        };
    } catch {
        return {
            authenticated: false,
            user: null
        };
    }
}
```

The application should complete authentication initialization before making decisions about protected routes.

# 🗁 Troubleshoot Authentication State in React

React applications commonly maintain authentication state through Context, state management libraries, or authentication providers.

A basic example:

```jsx
import {
    createContext,
    useContext,
    useEffect,
    useState
} from "react";

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
    const [user, setUser] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
        const controller = new AbortController();

        async function initializeAuth() {
            try {
                const response = await fetch("/api/auth/me", {
                    credentials: "include",
                    signal: controller.signal
                });

                if (!response.ok) {
                    setUser(null);
                    return;
                }

                const data = await response.json();

                setUser(data.user);
            } catch (error) {
                if (error.name !== "AbortError") {
                    setUser(null);
                }
            } finally {
                if (!controller.signal.aborted) {
                    setLoading(false);
                }
            }
        }

        initializeAuth();

        return () => {
            controller.abort();
        };
    }, []);

    return (
        <AuthContext.Provider
            value={{
                user,
                loading,
                setUser
            }}
        >
            {children}
        </AuthContext.Provider>
    );
}

export function useAuth() {
    return useContext(AuthContext);
}
```

This example uses a server-managed session cookie.

Important considerations:

* Do not assume the user is authenticated before initialization completes.
* Do not expose private authentication credentials through application state.
* Handle failed session restoration.
* Cancel unnecessary requests during cleanup.
* Keep backend authorization as the final security authority.

# 🗁 Troubleshoot Authentication State in Vue

Vue applications can use reactive state or a dedicated state management library.

Example:

```javascript
import { ref } from "vue";

export const user = ref(null);
export const loading = ref(true);

export async function initializeAuth() {
    try {
        const response = await fetch("/api/auth/me", {
            credentials: "include"
        });

        if (!response.ok) {
            user.value = null;
            return;
        }

        const data = await response.json();

        user.value = data.user;
    } catch {
        user.value = null;
    } finally {
        loading.value = false;
    }
}
```

Call the initialization function during application startup.

Ensure protected navigation does not run before authentication initialization is complete.

# 🗁 Troubleshoot Authentication State in Angular

Angular applications often use authentication services, HTTP interceptors, route guards, and reactive state.

Example authentication service:

```typescript
import { Injectable, inject } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { Observable } from "rxjs";

export interface User {
    id: number;
    email: string;
}

@Injectable({
    providedIn: "root"
})
export class AuthService {
    private http = inject(HttpClient);

    getCurrentUser(): Observable<User> {
        return this.http.get<User>("/api/auth/me", {
            withCredentials: true
        });
    }
}
```

Investigate:

* HTTP interceptor configuration.
* Cookie transmission.
* Authentication initialization.
* Route guard behavior.
* Token refresh handling.
* Observable error handling.
* Dependency injection configuration.

A route guard improves navigation behavior but does not replace backend authorization.

# 🗁 Troubleshoot HTTP Interceptor Problems

HTTP interceptors can automatically attach authentication credentials to outgoing requests.

A faulty interceptor may cause:

* Missing Authorization headers.
* Incorrect token values.
* Duplicate authentication headers.
* Refresh request loops.
* Requests sent with stale tokens.
* Authentication headers attached to unrelated external domains.

Example interceptor concept:

```javascript
async function authenticatedFetch(url, options = {}) {
    const token = getAccessToken();

    const headers = new Headers(options.headers);

    if (token) {
        headers.set(
            "Authorization",
            `Bearer ${token}`
        );
    }

    return fetch(url, {
        ...options,
        headers
    });
}
```

In production, verify that:

* Credentials are attached only to intended API origins.
* Tokens are not leaked to third-party services.
* Refresh requests cannot recursively trigger themselves.
* Concurrent refresh operations are coordinated.
* Failed authentication does not produce infinite retries.

# 🗁 Troubleshoot Logout Failure

Logout should terminate or invalidate the authenticated session according to the application's authentication architecture.

Common problems:

* Frontend state cleared but backend session remains active.
* Logout endpoint not called.
* Session cookie not expired.
* Refresh token remains valid.
* Identity provider session remains active.
* Protected routes still use stale cached user data.

For server-side sessions, call the backend logout endpoint:

```javascript
async function logout() {
    const response = await fetch("/api/auth/logout", {
        method: "POST",
        credentials: "include"
    });

    if (!response.ok) {
        throw new Error("Logout failed");
    }
}
```

The backend should invalidate the server-side session and expire the relevant cookie.

For JWT-based systems, revocation depends on the token architecture. Clearing local frontend state does not automatically invalidate an already issued access token.

For SSO applications, local logout and identity-provider logout may be separate operations.

# 🗁 Troubleshoot CSRF-Related Authentication Problems

Cross-Site Request Forgery (CSRF) is a security issue involving unwanted actions performed using a user's authenticated browser context.

Cookie-based authentication commonly requires CSRF protection for state-changing requests.

Possible symptoms:

* Login request rejected.
* Form submission returns `403`.
* Logout request fails.
* Session cookie is present but the request is rejected.
* Backend reports an invalid CSRF token.

Common CSRF protection mechanisms include:

* Synchronizer tokens.
* Double-submit cookies.
* Framework-managed CSRF middleware.

Inspect:

* CSRF token generation.
* CSRF token transmission.
* Cookie configuration.
* Request headers.
* Backend CSRF validation.
* Token expiration and session association.

Example:

```javascript
fetch("/api/profile", {
    method: "PATCH",
    credentials: "include",
    headers: {
        "Content-Type": "application/json",
        "X-CSRF-Token": csrfToken
    },
    body: JSON.stringify({
        displayName: "Alice"
    })
});
```

The exact header name and token retrieval mechanism depend on the backend framework.

Do not disable CSRF protection simply to make a request succeed.

# 🗁 Troubleshoot Authentication Environment Configuration

Authentication often depends on environment-specific configuration.

Example:

```text
Development:
http://localhost:5173

Staging:
https://staging.example.com

Production:
https://app.example.com
```

Verify:

* API base URL.
* Authentication server URL.
* OAuth client ID.
* Registered redirect URI.
* Allowed callback URLs.
* Allowed logout URLs.
* Cookie domain.
* Cookie security settings.
* Token issuer.
* Token audience.
* CORS allowed origins.
* Identity provider metadata.

A production application may fail even when development works because the deployed origin is missing from the identity provider's configuration.

Client-exposed environment variables must never contain confidential client secrets or private signing keys.

# 🗁 Troubleshoot Clock Synchronization

Authentication tokens and identity assertions commonly contain time-based claims.

Incorrect system time can cause:

* Tokens appearing expired.
* Tokens being rejected as not yet valid.
* OAuth state or nonce expiration issues.
* SAML assertion validation failures.
* Session inconsistencies.

Check system time:

Linux:

```bash
date
```

Windows PowerShell:

```powershell
Get-Date
```

Verify that servers and relevant systems synchronize their clocks using a trusted time source.

Avoid solving clock problems by disabling token expiration or broadly increasing authentication validity periods.

# 🗁 Inspect Authentication Server Logs

Frontend errors may be caused by backend authentication failures that are not visible in browser console output.

Inspect authentication server logs for:

* Login attempts.
* Credential validation failures.
* Account lockouts.
* Token issuance errors.
* Token validation failures.
* Refresh token errors.
* Session creation and expiration.
* CSRF validation failures.
* OAuth callback errors.
* Identity provider connectivity.
* User authorization decisions.

Correlate browser requests with backend logs using request IDs where possible.

Do not log:

* Plaintext passwords.
* Full access tokens.
* Refresh tokens.
* Session cookies.
* Private signing keys.
* Complete authorization codes.

Use sanitized diagnostic events.

# 🗁 Test Authentication Independently

Use API testing tools to isolate frontend authentication problems.

Useful tools:

* cURL.
* Postman.
* Insomnia.
* Bruno.
* Browser Developer Tools.

Example login request:

```bash
curl -i -X POST https://api.example.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"REDACTED"}'
```

For cookie-based authentication, preserve cookies:

```bash
curl -i -c cookies.txt \
  -X POST https://api.example.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"REDACTED"}'
```

Send a subsequent request using the saved cookie:

```bash
curl -i -b cookies.txt \
  https://api.example.com/auth/me
```

Use test accounts and avoid placing real passwords in shell history or shared diagnostic records.

Compare the request and response with the browser's Network tab.

# 🗁 Common Troubleshooting Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Treating authentication and authorization as identical | Incorrect diagnosis of 401 and 403 responses | Check identity and permissions separately |
| Storing sensitive tokens in insecure locations | Increases credential exposure | Use an appropriate secure session architecture |
| Logging passwords or tokens | Exposes credentials | Sanitize diagnostic logs |
| Assuming login success means session persistence | Users may be logged out after refresh | Verify session restoration |
| Ignoring cookie attributes | Browser may reject or omit cookies | Inspect cookie configuration |
| Retrying every 401 indefinitely | Creates authentication loops | Use controlled refresh and retry logic |
| Trusting frontend route guards as security | Direct API access may bypass the UI | Enforce authorization on the backend |
| Disabling CSRF protection | Weakens session security | Correct token generation and validation |
| Exposing OAuth client secrets in frontend code | Compromises confidential credentials | Keep secrets on a trusted backend |
| Treating JWT decoding as validation | Accepts potentially invalid tokens | Validate signatures and claims on the server |
| Clearing frontend state without server logout | Session may remain active | Invalidate server-side session or credentials |
| Assuming CORS is an authentication failure | Misidentifies the actual problem | Inspect browser and server responses separately |

# 🗁 Authentication Security Best Practices

* Use HTTPS for authentication traffic.
* Prefer established authentication libraries and protocols.
* Use Authorization Code Flow with PKCE for public browser clients.
* Keep confidential client secrets on trusted servers.
* Prefer secure, HttpOnly cookies for appropriate session architectures.
* Apply appropriate SameSite and Secure cookie attributes.
* Protect cookie-authenticated state-changing requests against CSRF.
* Keep access token lifetimes appropriately limited.
* Implement refresh token rotation where supported.
* Validate JWT signatures and claims on the backend.
* Use exact redirect URI allowlists.
* Avoid exposing credentials in URLs.
* Never store plaintext passwords.
* Do not log passwords, tokens, or session identifiers.
* Implement rate limiting for authentication endpoints.
* Handle account lockout and recovery safely.
* Enforce authorization on backend resources.
* Invalidate sessions during logout.
* Monitor authentication failures.
* Test authentication across development, staging, and production.

# 🗁 Authentication Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Authentication Problem"] --> B["Inspect Browser Network Requests"]
    B --> C{"Login Request Successful?"}
    C -->|No| D{"HTTP Status"}
    D -->|400| E["Check Request Payload"]
    D -->|401| F["Check Credentials and Authentication Service"]
    D -->|403| G["Check Account, Permissions or CSRF"]
    D -->|429| H["Check Rate Limiting"]
    D -->|5xx| I["Inspect Authentication Server"]
    C -->|Yes| J{"Session or Token Established?"}
    J -->|No| K["Inspect Cookie or Token Issuance"]
    J -->|Yes| L{"Protected API Accessible?"}
    L -->|No| M["Check Credential Transmission and Validation"]
    L -->|Yes| N{"Session Survives Refresh?"}
    N -->|No| O["Fix Authentication Initialization or Persistence"]
    N -->|Yes| P["Inspect Route and Authorization Logic"]
    E --> Q["Retest Authentication"]
    F --> Q
    G --> Q
    H --> Q
    I --> Q
    K --> Q
    M --> Q
    O --> Q
    P --> Q
```

# 🗁 Final Verification Checklist

After resolving an authentication problem:

* [ ] Authentication mechanism identified.
* [ ] Login request inspected.
* [ ] Request URL and method verified.
* [ ] Credential payload validated.
* [ ] Authentication response inspected.
* [ ] HTTP status code identified.
* [ ] Session or token issuance verified.
* [ ] Cookie attributes checked where applicable.
* [ ] Authorization header verified where applicable.
* [ ] Access token expiration checked.
* [ ] Refresh mechanism tested.
* [ ] Protected API requests verified.
* [ ] Authentication state restoration tested.
* [ ] Page refresh behavior tested.
* [ ] Redirect behavior verified.
* [ ] Logout behavior tested.
* [ ] CSRF handling verified where applicable.
* [ ] OAuth or OIDC callback checked where applicable.
* [ ] SSO integration checked where applicable.
* [ ] Environment configuration verified.
* [ ] Backend authentication logs inspected.
* [ ] Sensitive credentials excluded from logs.
* [ ] Backend authorization independently verified.
* [ ] Production authentication flow tested.
* [ ] Root cause and corrective action documented.

# 🗁 Summary

Frontend authentication problems can originate from invalid credentials, expired tokens, session cookies, incorrect authentication configuration, OAuth or OIDC integration, CSRF validation, or frontend state management.

Start by inspecting authentication requests and responses in the browser Network tab. Identify whether the failure occurs during login, session establishment, credential transmission, token renewal, protected-resource access, or logout.

Verify the backend authentication mechanism, cookie and token configuration, identity provider settings, and application environment.

A reliable solution must restore the complete authentication lifecycle while preserving backend authorization and appropriate security controls.
