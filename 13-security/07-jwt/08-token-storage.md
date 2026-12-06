# JWT Token Storage

JWT token storage determines where and how authentication tokens are stored between requests.

Proper token storage is essential because anyone who obtains a valid bearer token may be able to use it to access protected resources.

A secure token-storage strategy must consider the application architecture, client environment, token lifetime, browser security, cross-site request forgery (CSRF), cross-site scripting (XSS), and session management.

# 🗁 Why JWT Token Storage Matters

JWTs are commonly used as bearer credentials.

A bearer token grants access to whoever possesses it, provided that the resource server accepts it.

For example:

```http
GET /api/profile HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
```

If an attacker obtains this token, they may be able to make requests as the token's subject until the token expires or is otherwise invalidated.

Poor storage decisions can expose tokens through:

* Cross-site scripting.
* Browser extensions.
* Malicious dependencies.
* Accidental application logging.
* Insecure device storage.
* Browser synchronization or backups.
* Compromised endpoints.

# 🗁 Common JWT Storage Locations

| Storage Location | Persistence | Accessible to JavaScript | Typical Use |
|---|---|---|---|
| JavaScript memory | Until page or application context is lost | Yes | Browser access tokens |
| `localStorage` | Across browser sessions | Yes | Persistent browser data |
| `sessionStorage` | Usually current tab session | Yes | Tab-scoped browser data |
| Cookies | Based on expiration and browser policy | Depends on cookie attributes | Browser authentication |
| HttpOnly cookies | Based on expiration and browser policy | No | Refresh tokens and sessions |
| Mobile secure storage | Persistent | Through platform APIs | Mobile authentication |
| Server-side session storage | Server-controlled | No direct browser access | BFF and traditional sessions |

The correct choice depends on the threat model and application architecture.

# 🗁 JavaScript Memory Storage

JavaScript memory storage keeps tokens in variables or application state.

Example:

```typescript
let accessToken: string | null = null;

export function setAccessToken(token: string) {
  accessToken = token;
}

export function getAccessToken() {
  return accessToken;
}

export function clearAccessToken() {
  accessToken = null;
}
```

Usage:

```typescript
setAccessToken("ACCESS_TOKEN");

const token = getAccessToken();
```

**Advantages**

* Tokens disappear when the application context is destroyed.
* No persistent browser storage is required.
* Reduces exposure through persistent storage inspection.
* Works well with short-lived access tokens.

**Disadvantages**

* A page reload removes the token.
* New tabs do not automatically share the token.
* Application state must be restored through an authentication flow.
* An XSS vulnerability can still access tokens held in JavaScript memory.

Memory storage reduces persistence but does not make a token inaccessible to malicious JavaScript.

# 🗁 Local Storage

`localStorage` stores key-value data in the browser and persists it across browser sessions.

Example:

```typescript
localStorage.setItem(
  "access_token",
  "ACCESS_TOKEN"
);
```

Retrieve a token:

```typescript
const token = localStorage.getItem("access_token");
```

Remove a token:

```typescript
localStorage.removeItem("access_token");
```

**Advantages**

* Simple API.
* Data survives page reloads.
* Data persists across browser restarts.
* Convenient for client-side applications.

**Disadvantages**

* Accessible to JavaScript.
* Vulnerable to token theft through successful XSS attacks.
* Other scripts executing in the same origin may access stored tokens.
* Persistent tokens increase the exposure period.

Avoid storing long-lived refresh tokens in `localStorage` when a safer architecture is available.

# 🗁 Session Storage

`sessionStorage` stores data for a particular browser tab's page session.

Example:

```typescript
sessionStorage.setItem(
  "access_token",
  "ACCESS_TOKEN"
);
```

Retrieve:

```typescript
const token = sessionStorage.getItem("access_token");
```

Remove:

```typescript
sessionStorage.removeItem("access_token");
```

**Advantages**

* Data generally disappears when the tab's page session ends.
* Separate tabs have separate storage areas.
* Does not persist like `localStorage`.

**Disadvantages**

* Accessible to JavaScript.
* Vulnerable to XSS.
* Does not protect against malicious scripts.
* Can complicate authentication across multiple tabs.

Session storage is not a substitute for secure token handling.

# 🗁 Cookies

Cookies allow browsers to store values and automatically attach matching cookies to HTTP requests.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: refresh_token=TOKEN_VALUE; HttpOnly; Secure; SameSite=Lax; Path=/oauth
```

Important cookie attributes:

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents JavaScript from reading the cookie |
| `Secure` | Restricts transmission to secure HTTPS connections |
| `SameSite` | Controls cross-site cookie sending behavior |
| `Path` | Restricts the request paths for which the cookie is sent |
| `Domain` | Controls the hosts to which the cookie applies |
| `Max-Age` | Defines the cookie's maximum lifetime |
| `Expires` | Specifies an expiration date |

Cookies are useful for browser authentication, but their automatic transmission introduces CSRF considerations.

# 🗁 HttpOnly Cookies

The `HttpOnly` attribute prevents browser JavaScript from accessing a cookie through APIs such as `document.cookie`.

Example:

```http
Set-Cookie: refresh_token=RANDOM_TOKEN; HttpOnly; Secure; SameSite=Strict; Path=/oauth/token
```

**Advantages**

* JavaScript cannot directly read the cookie.
* Reduces direct token extraction through many XSS scenarios.
* Browser automatically attaches the cookie to matching requests.
* Suitable for refresh tokens and server-managed sessions.

**Disadvantages**

* Cookies are automatically attached to matching requests.
* CSRF protection may be necessary.
* Cookie scope and cross-origin behavior require careful configuration.
* An attacker exploiting XSS may still perform authenticated actions even without reading the cookie.

HttpOnly protects cookie confidentiality from JavaScript. It does not eliminate the consequences of XSS.

# 🗁 Secure Cookie Configuration

Example using Express:

```typescript
import type { Response } from "express";

function setRefreshTokenCookie(
  res: Response,
  refreshToken: string
) {
  res.cookie("refresh_token", refreshToken, {
    httpOnly: true,
    secure: true,
    sameSite: "strict",
    path: "/oauth/token",
    maxAge: 7 * 24 * 60 * 60 * 1000
  });
}
```

Clear the cookie using matching scope attributes:

```typescript
function clearRefreshTokenCookie(res: Response) {
  res.clearCookie("refresh_token", {
    httpOnly: true,
    secure: true,
    sameSite: "strict",
    path: "/oauth/token"
  });
}
```

Cookie settings must match the application's deployment architecture.

For example, cross-site authentication flows may require `SameSite=None; Secure`, together with explicit CSRF protections.

# 🗁 SameSite Cookie Policies

The `SameSite` attribute controls whether cookies are sent with cross-site requests.

| Policy | Behavior |
|---|---|
| `Strict` | Generally excludes cookies from cross-site requests |
| `Lax` | Allows cookies in certain cross-site top-level navigation scenarios |
| `None` | Allows cross-site cookie sending when the cookie is also `Secure` |

Example:

```http
Set-Cookie: session=VALUE; HttpOnly; Secure; SameSite=Lax
```

The appropriate policy depends on whether the application requires cross-site authentication or embedded workflows.

SameSite is an important CSRF mitigation, but it should not automatically replace a complete CSRF protection strategy.

# 🗁 Cross-Site Scripting and Token Storage

Cross-site scripting occurs when an attacker causes malicious JavaScript to execute in a trusted application's origin.

Consider an application storing an access token in `localStorage`.

If an attacker exploits XSS, malicious JavaScript may read the token and transmit it elsewhere.

Example of the vulnerable pattern:

```typescript
const token = localStorage.getItem("access_token");
```

Potential consequences include:

* Session compromise.
* Unauthorized API requests.
* Access to private user information.
* Account takeover where the stolen credentials permit it.

Mitigation strategies:

* Prevent XSS through contextual output encoding.
* Validate and sanitize untrusted input where appropriate.
* Apply a restrictive Content Security Policy.
* Avoid unsafe DOM manipulation.
* Use maintained dependencies.
* Keep access tokens short-lived.
* Prefer HttpOnly cookies or a BFF architecture where appropriate.

An HttpOnly cookie prevents direct JavaScript extraction, but an XSS vulnerability can still issue requests from the compromised application context.

# 🗁 Cross-Site Request Forgery and Cookies

CSRF occurs when an attacker causes a user's browser to send an unwanted authenticated request to an application.

Cookies are automatically attached to matching requests, so cookie-based authentication requires appropriate CSRF defenses.

For example:

```text
Victim Browser
      |
      | Authenticated Cookie
      v
Banking Application
      ^
      |
Malicious Website Attempts Request
```

Possible mitigations include:

* Appropriate `SameSite` cookie settings.
* Synchronizer CSRF tokens.
* Double-submit cookie patterns with appropriate protections.
* Origin and Referer validation.
* Custom request headers for APIs.
* Restricting state-changing operations to appropriate HTTP methods.
* Requiring explicit authorization for sensitive operations.

CSRF defenses should be designed according to the application's request architecture.

# 🗁 CSRF Token Example

A synchronizer-token approach associates a CSRF token with the user's server-side session.

The server issues a CSRF token through a trusted application response.

The client includes it in a custom request header when performing state-changing operations.

Example:

```typescript
async function updateProfile(data: {
  name: string;
}) {
  const csrfToken = getCsrfToken();

  return fetch("/api/profile", {
    method: "PATCH",
    credentials: "same-origin",
    headers: {
      "Content-Type": "application/json",
      "X-CSRF-Token": csrfToken
    },
    body: JSON.stringify(data)
  });
}
```

The server must validate the submitted token against the session or another trusted CSRF-token mechanism.

A CSRF token should not simply be assumed valid because the client sends it.

# 🗁 Backend-for-Frontend (BFF) Architecture

A Backend-for-Frontend architecture keeps OAuth tokens on the server rather than exposing them directly to browser JavaScript.

The browser communicates with its application backend using a secure session cookie.

The backend communicates with the authorization server and resource APIs using the appropriate tokens.

```mermaid id="m0rrc7"
flowchart TD
    A[Browser] -->|Session Cookie| B[BFF Server]
    B -->|Access Token| C[Resource API]
    C -->|Protected Data| B
    B -->|Application Response| A
    B --> D[Secure Token Storage]
    D -->|Refresh Token| B
    B --> E[Authorization Server]
```

**Advantages**

* OAuth tokens remain server-side.
* Browser JavaScript does not need direct access to refresh tokens.
* Token renewal can be handled centrally.
* Server-side session management becomes possible.

**Disadvantages**

* Requires backend infrastructure.
* Adds an additional network hop.
* Requires session storage and lifecycle management.
* Cookie-based browser authentication still requires CSRF protection.

A BFF is often a strong choice for applications that need to keep OAuth credentials away from browser JavaScript.

# 🗁 Mobile JWT Storage

Mobile applications should use platform-provided secure storage instead of ordinary application preferences for sensitive credentials.

**iOS**

Use Apple Keychain Services.

**Android**

Use Android Keystore-backed encryption and secure storage patterns.

Avoid:

* Storing tokens in plaintext files.
* Hardcoding credentials in application code.
* Logging authentication tokens.
* Storing refresh tokens in unprotected preferences.
* Assuming application sandboxing alone prevents token theft.

Mobile secure storage protects credentials at rest, but compromised devices and runtime attacks remain relevant.

# 🗁 Server-Side Token Storage

Backend applications can store tokens in controlled server-side storage.

Possible storage systems include:

* Encrypted databases.
* Redis with appropriate access controls.
* Dedicated secret-management systems.
* Secure session stores.

Security requirements include:

* Encrypt sensitive credentials at rest when appropriate.
* Restrict database access.
* Protect encryption keys separately.
* Avoid storing unnecessary token data.
* Apply token expiration and revocation policies.
* Audit access to sensitive records.
* Never expose server-side refresh tokens to browser clients.

For opaque refresh tokens, storing a cryptographic hash instead of the original token is often preferable.

# 🗁 Recommended Storage Strategies by Architecture

| Architecture | Access Token | Refresh Token or Session |
|---|---|---|
| Browser SPA with direct API access | Memory | HttpOnly cookie or carefully designed OAuth flow |
| Browser SPA with BFF | Server-side | Server-side |
| Traditional server-rendered application | Server-side | Server-side session |
| Mobile application | Platform secure storage or memory | Platform secure storage |
| Backend service | Server-side memory or controlled storage | Secure server-side storage |
| Machine-to-machine service | Server-side | Usually client credentials or another workload-specific mechanism |

The architecture should be selected based on the client type, threat model, OAuth flow, and operational requirements.

# 🗁 Logout and Token Cleanup

Logout should invalidate the application's authentication session and remove locally held credentials.

For a browser application:

```typescript
async function logout() {
  await fetch("/auth/logout", {
    method: "POST",
    credentials: "same-origin"
  });

  clearAccessToken();

  window.location.assign("/login");
}
```

The backend should:

1. Identify the authenticated session.
2. Revoke or invalidate the relevant refresh token.
3. Clear the session cookie.
4. Invalidate associated server-side session state.
5. Record the logout event where appropriate.

Clearing a token from browser memory does not invalidate a previously issued JWT.

# 🗁 Common JWT Storage Mistakes

| Mistake | Better Approach |
|---|---|
| Storing long-lived tokens in `localStorage` | Prefer safer storage architectures |
| Assuming HttpOnly eliminates XSS | Prevent XSS and protect authenticated operations |
| Using cookies without CSRF protection | Apply appropriate CSRF controls |
| Storing mobile tokens in plaintext | Use platform secure storage |
| Logging access or refresh tokens | Redact authentication credentials |
| Treating browser storage as a security boundary | Assume same-origin JavaScript can access JavaScript-readable storage |
| Forgetting server-side token revocation | Implement refresh-token and session lifecycle controls |
| Using overly broad cookie domains | Restrict cookie scope |
| Assuming logout deletes JWTs everywhere | Revoke relevant credentials and invalidate sessions |

# 🗁 JWT Storage Best Practices

* Choose token storage based on application architecture.
* Keep access tokens short-lived.
* Avoid storing long-lived credentials in JavaScript-readable persistent storage.
* Use HttpOnly and Secure cookies where appropriate.
* Configure SameSite according to the authentication flow.
* Implement CSRF protection for cookie-authenticated state-changing requests.
* Use a BFF when keeping OAuth tokens server-side is beneficial.
* Use platform secure storage for mobile credentials.
* Protect server-side token databases.
* Store opaque refresh-token hashes where practical.
* Never log complete authentication tokens.
* Implement reliable logout and revocation workflows.
* Prevent XSS and protect dependencies.
* Restrict cookie domains and paths.

# 🗁 Key Takeaways

* Token storage directly affects authentication security.
* JavaScript memory reduces persistence but remains exposed to XSS.
* `localStorage` and `sessionStorage` are accessible to JavaScript.
* HttpOnly cookies prevent direct JavaScript access to cookie values.
* Cookie-based authentication requires appropriate CSRF protections.
* BFF architecture keeps OAuth tokens on the server.
* Mobile applications should use platform secure storage.
* Server-side storage requires access control and credential protection.
* Logout must invalidate relevant sessions and refresh credentials.
* No storage mechanism eliminates every token-theft risk.

# 🗁 References

* [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
* [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749)
* [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750)
* [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
* [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
* [OWASP Cross Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
* [OWASP HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html)
* [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
