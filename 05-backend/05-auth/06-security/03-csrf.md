# Cross-Site Request Forgery (CSRF)

Cross-Site Request Forgery (CSRF) is a web security vulnerability that allows an attacker to trick an authenticated user's browser into sending an unwanted request to a website where the user is already logged in.

The browser automatically attaches certain credentials, such as session cookies, to requests sent to their associated domain. An attacker can exploit this behavior to perform actions using the victim's authenticated session.

For example:

* A user logs in to `bank.example.com`.
* The browser stores the bank's session cookie.
* The user visits an attacker's website.
* The attacker's page causes the browser to send a request to `bank.example.com`.
* The browser automatically includes the bank's session cookie.
* If the bank does not properly validate the request, it may execute the action as the authenticated user.

The attacker does not necessarily need to know the victim's password, session cookie, or other authentication credentials.

# 🗁 Why CSRF Happens

CSRF primarily exploits a browser behavior known as **ambient authority**.

Ambient authority means that the browser automatically supplies credentials associated with a destination without requiring the user to explicitly attach them to each request.

For example, when a browser sends a request to:

```text
https://app.example.com/account
```

It may automatically attach:

```http
Cookie: session_id=abc123
```

The browser does not necessarily distinguish between a request initiated by the legitimate application and one initiated by an attacker's website.

This creates an opportunity for CSRF attacks.

Common conditions that make an application vulnerable include:

* Authentication relies on automatically attached cookies.
* State-changing endpoints do not verify request authenticity.
* The application accepts requests from unexpected origins.
* The application uses unsafe HTTP methods for state-changing operations.
* Cookie policies do not sufficiently restrict cross-site requests.

# 🗁 Same-Origin and Same-Site Concepts

Understanding origins and sites is important when implementing CSRF protection.

**Origin** consists of three components:

* Scheme: `https`
* Host: `example.com`
* Port: `443`

Two URLs have the same origin only when all three components match.

Examples:

| URL A | URL B | Same origin? |
| --- | --- | --- |
| `https://example.com` | `https://example.com` | Yes |
| `https://example.com` | `http://example.com` | No |
| `https://example.com` | `https://api.example.com` | No |
| `https://example.com` | `https://example.com:8443` | No |

A **site** is a broader browser security concept based primarily on the scheme and registrable domain.

For example:

```text
https://app.example.com
https://api.example.com
```

These URLs are different origins but generally belong to the same site.

This distinction matters because:

* Same-Origin Policy restricts how documents from different origins interact.
* SameSite cookie policies determine when cookies can accompany requests based on site relationships.
* CORS controls whether browser JavaScript can access cross-origin responses.
* CSRF protection verifies whether a state-changing request was legitimately initiated by the application.

These mechanisms solve different security problems.

# 🗁 How a CSRF Attack Works

Consider an application with an authenticated endpoint:

```http
POST /account/change-email
```

The endpoint accepts:

```json
{
  "email": "attacker@example.com"
}
```

Assume the application authenticates users using a session cookie but does not validate CSRF tokens.

An attacker can create a malicious page:

```html
<form
  action="https://app.example.com/account/change-email"
  method="POST"
>
  <input
    type="hidden"
    name="email"
    value="attacker@example.com"
  />

  <button type="submit">
    Continue
  </button>
</form>

<script>
  document.forms[0].submit();
</script>
```

When the victim visits the attacker's page:

* The browser submits the form to the application.
* The browser may automatically attach the application's session cookie.
* The application receives an authenticated request.
* Without CSRF protection, the application may change the victim's email address.

The victim does not need to click the button because JavaScript submits the form automatically.

# 🗁 CSRF Through GET Requests

An attacker may also exploit state-changing GET endpoints.

For example:

```html
<img
  src="https://app.example.com/account/delete?id=123"
  alt=""
/>
```

If the application deletes an account when this URL is requested, simply loading the image can trigger the operation.

This is why GET requests must not perform state-changing operations.

GET requests should be safe and read-only.

Use appropriate HTTP methods:

| Method | Intended semantics | Typical CSRF concern |
| --- | --- | --- |
| GET | Retrieve information | Should not change state |
| HEAD | Retrieve response metadata | Should not change state |
| OPTIONS | Discover communication options | Should not change state |
| POST | Submit or create data | Requires protection |
| PUT | Replace a resource | Requires protection |
| PATCH | Partially update a resource | Requires protection |
| DELETE | Delete a resource | Requires protection |

An important distinction:

* **Safe** means the client does not request a state-changing operation.
* **Idempotent** means repeating the same request has the same intended effect as performing it once.

An operation can be idempotent and still be state-changing. For example, deleting the same resource twice may produce the same final state, but DELETE is not a safe method.

Therefore, idempotency alone does not prevent CSRF.

# 🗁 Synchronizer Token Pattern

The synchronizer token pattern is a common and effective CSRF defense for applications using server-side sessions.

The server generates a random, unpredictable token and associates it with the user's session.

The application includes that token in forms or request headers. Before processing a state-changing request, the server validates the submitted token against the session-associated token.

**Workflow:**

```text
User requests a protected page
        |
        v
Server generates CSRF token
        |
        v
Token is associated with session
        |
        v
Token is included in HTML form
        |
        v
User submits the form
        |
        v
Server receives session cookie + CSRF token
        |
        v
Server validates the token
        |
        +---- Valid ----> Process request
        |
        +---- Invalid --> Reject request
```

Example form:

```html
<form action="/profile/update" method="POST">
  <input
    type="hidden"
    name="_csrf"
    value="random-csrf-token"
  />

  <input
    type="text"
    name="displayName"
  />

  <button type="submit">
    Update Profile
  </button>
</form>
```

The server receives the token as part of the request body.

A simplified validation example:

```javascript
function validateCsrfToken(req, res, next) {
  const sessionToken = req.session.csrfToken;
  const submittedToken = req.body._csrf;

  if (
    !sessionToken ||
    !submittedToken ||
    sessionToken !== submittedToken
  ) {
    return res.status(403).json({
      message: "Invalid CSRF token",
    });
  }

  next();
}
```

This example assumes the application has already configured session management and body parsing.

In production, use cryptographically secure token generation and constant-time comparison where appropriate. Prefer a maintained CSRF library rather than implementing the complete security mechanism yourself.

**Important characteristics:**

* Tokens must be unpredictable.
* Tokens must be associated with the correct user session.
* Tokens must be validated on every relevant state-changing request.
* Tokens must not be exposed through URLs.
* Tokens should not be logged or unnecessarily included in analytics.
* Missing or invalid tokens must result in rejected requests.

# 🗁 Double-Submit Cookie Pattern

The double-submit cookie pattern is another CSRF defense.

The server creates a CSRF token and sends it to the browser in a cookie. The frontend also submits the token separately, usually through a request header.

The server verifies that both values match.

Example cookie:

```http
Set-Cookie: csrf_token=random-token; Secure; SameSite=Lax; Path=/
```

Example request:

```http
POST /api/profile
Cookie: session_id=abc123; csrf_token=random-token
X-CSRF-Token: random-token
```

The server compares the cookie token with the request header token.

Simplified validation:

```javascript
function doubleSubmitCsrf(req, res, next) {
  const cookieToken = req.cookies.csrf_token;
  const headerToken = req.get("X-CSRF-Token");

  if (
    !cookieToken ||
    !headerToken ||
    cookieToken !== headerToken
  ) {
    return res.status(403).json({
      message: "Invalid CSRF token",
    });
  }

  next();
}
```

The cookie must be readable by frontend JavaScript for this particular pattern, so it generally cannot use the `HttpOnly` attribute.

This is acceptable for a dedicated CSRF token cookie, but it is not a reason to make the authentication session cookie accessible to JavaScript.

**Security limitation:**

A naive double-submit implementation can be vulnerable when an attacker can inject or overwrite cookies, such as through certain subdomain or cookie-injection attacks.

A stronger implementation uses a cryptographically signed token or binds the token to the authenticated session.

For example, the server can verify a signed token containing a session-specific value rather than trusting a simple cookie/header equality check.

# 🗁 CSRF Protection in Express

Express does not provide a complete built-in CSRF protection mechanism.

Applications should use a maintained CSRF protection library or a carefully implemented token strategy appropriate to their session architecture.

The `csrf-csrf` package is one option for applications using the double-submit cookie pattern.

A simplified setup illustrates the integration:

```javascript
import express from "express";
import cookieParser from "cookie-parser";
import { doubleCsrf } from "csrf-csrf";

const app = express();

app.use(express.json());
app.use(cookieParser());

const {
  doubleCsrfProtection,
  generateToken,
} = doubleCsrf({
  getSecret: () => process.env.CSRF_SECRET,

  getSessionIdentifier: (req) => {
    return req.session?.id ?? req.ip;
  },

  cookieName: "__Host-csrf",

  cookieOptions: {
    sameSite: "lax",
    secure: true,
    httpOnly: false,
    path: "/",
  },

  size: 64,
});

app.get("/csrf-token", (req, res) => {
  const token = generateToken(req, res);

  res.json({ csrfToken: token });
});

app.post(
  "/api/profile",
  doubleCsrfProtection,
  (req, res) => {
    res.json({
      message: "Profile updated successfully",
    });
  }
);
```

This is an integration illustration, not a complete production application. It assumes that session middleware has already been configured and that the application is served over HTTPS.

For a real deployment:

* Use a strong secret stored outside source control.
* Configure the session identifier according to the actual session implementation.
* Ensure cookie settings match the deployment environment.
* Apply protection to every relevant state-changing route.
* Configure trusted origins and proxy behavior correctly.
* Consult the installed package version's documentation for its exact API and configuration.

The `__Host-` cookie prefix requires HTTPS, `Secure`, `Path=/`, and no `Domain` attribute. Do not add a `Domain` attribute to this cookie.

# 🗁 CSRF Protection in Single-Page Applications

Single-page applications often communicate with backend APIs using `fetch()` or Axios.

When authentication relies on cookies, the frontend must obtain a CSRF token and send it with state-changing requests.

A typical workflow:

* Frontend requests a CSRF token from the backend.
* Backend generates or retrieves a token associated with the user's session.
* Frontend receives the token.
* Frontend includes the token in a custom request header.
* Backend validates the token before processing the request.

Example token endpoint:

```http
GET /api/csrf-token
```

Example response:

```json
{
  "csrfToken": "random-token-value"
}
```

Frontend implementation:

```javascript
const tokenResponse = await fetch(
  "/api/csrf-token",
  {
    credentials: "include",
  }
);

const { csrfToken } = await tokenResponse.json();

await fetch("/api/profile", {
  method: "PATCH",

  credentials: "include",

  headers: {
    "Content-Type": "application/json",
    "X-CSRF-Token": csrfToken,
  },

  body: JSON.stringify({
    displayName: "Muhammad",
  }),
});
```

The `credentials: "include"` option allows credentials to be included in cross-origin requests when the browser's cookie and CORS policies permit them. For same-origin requests, the default credentials mode is `same-origin`.

The backend must validate the submitted token against the appropriate session or cryptographic verification data.

A frontend-generated random value by itself is not sufficient. The server must have a way to verify that the token is legitimate.

# 🗁 SameSite Cookie Attribute

The `SameSite` cookie attribute controls whether a cookie is sent with requests initiated from a different site.

It provides an important layer of CSRF defense.

The main values are:

| Value | Behavior |
| --- | --- |
| `Strict` | Cookie is generally withheld from cross-site requests |
| `Lax` | Cookie is generally withheld from cross-site subrequests but allowed in certain top-level safe navigations |
| `None` | Cookie may be sent in cross-site contexts when other browser policies permit it |

Example:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

**SameSite=Strict**

Provides stronger cross-site restrictions.

However, it can affect legitimate workflows where users navigate to the application from external websites.

**SameSite=Lax**

Offers a practical balance for many applications.

It generally permits cookies on top-level cross-site navigations using safe methods, such as GET, while restricting many cross-site subrequests and unsafe navigations.

**SameSite=None**

Allows cross-site cookie usage when browser policies permit it.

It must be paired with `Secure`.

Example:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=None
```

This configuration may be necessary for certain cross-site integrations, embedded applications, or authentication architectures.

However, it increases the importance of explicit CSRF protection.

**Important limitations:**

* SameSite is based on site relationships, not exact origins.
* A compromised or untrusted sibling subdomain may still be considered same-site.
* Browser behavior and privacy restrictions can affect cookie availability.
* SameSite does not replace CSRF tokens or origin validation for sensitive operations.

# 🗁 Origin and Referer Validation

The `Origin` and `Referer` headers can help determine where a request originated.

Example:

```http
Origin: https://app.example.com
```

The server can compare the origin with its configured trusted application origins.

Example:

```javascript
const trustedOrigins = new Set([
  "https://app.example.com",
]);

function validateOrigin(req, res, next) {
  const origin = req.get("Origin");

  if (!origin || !trustedOrigins.has(origin)) {
    return res.status(403).json({
      message: "Untrusted request origin",
    });
  }

  next();
}
```

For requests where `Origin` is absent, an application may use a carefully designed `Referer` fallback when appropriate.

The `Referer` header contains the referring URL:

```http
Referer: https://app.example.com/profile
```

When validating it, parse the URL and compare its origin rather than relying on string-prefix checks.

**Important considerations:**

* Do not trust arbitrary origins supplied by the client.
* Compare against an explicit allowlist.
* Account for reverse proxies and the application's public origin.
* Missing headers should be handled according to a deliberate policy.
* Browser-generated origin headers are useful signals, but they are not a substitute for authentication and authorization.

# 🗁 Fetch Metadata Headers

Modern browsers can send Fetch Metadata headers that describe the context in which a request was initiated.

One useful header is:

```http
Sec-Fetch-Site: cross-site
```

Common values include:

| Value | Meaning |
| --- | --- |
| `same-origin` | Request originates from the same origin |
| `same-site` | Request originates from the same site but a different origin |
| `cross-site` | Request originates from another site |
| `none` | Request is not associated with a typical website origin, such as certain user-initiated navigations |

An application can reject cross-site requests for sensitive state-changing endpoints.

Example:

```javascript
function validateFetchMetadata(req, res, next) {
  const site = req.get("Sec-Fetch-Site");

  if (site === "cross-site") {
    return res.status(403).json({
      message: "Cross-site request rejected",
    });
  }

  next();
}
```

This is a simplified policy. Some applications need to support legitimate cross-site integrations, so the policy should account for their architecture.

Fetch Metadata headers are defense-in-depth. Do not rely on them as the only protection, especially when supporting clients or browsers that may not provide them.

# 🗁 CORS Is Not CSRF Protection

Cross-Origin Resource Sharing (CORS) controls whether browser JavaScript from one origin can access responses from another origin.

It does not automatically prevent a browser from sending cross-origin requests.

For example, a malicious website may submit a traditional HTML form to another website.

The request may reach the destination even if the attacker cannot read the response.

Browsers also allow certain cross-origin requests without a CORS preflight, including many form submissions and other simple requests.

This distinction is important:

| Security mechanism | Primary responsibility |
| --- | --- |
| CORS | Controls browser JavaScript access to cross-origin responses |
| CSRF protection | Verifies the legitimacy of state-changing requests |
| SameSite cookies | Restricts cookie transmission in cross-site contexts |
| Same-Origin Policy | Restricts interactions between different origins |

A strict CORS policy can help protect APIs that require a custom header, provided the server rejects requests without that header and does not permit untrusted origins.

However, CORS alone is not a universal CSRF defense.

# 🗁 CSRF and Custom Request Headers

A common defense for JSON APIs is requiring a custom header:

```http
X-CSRF-Token: random-token
```

Traditional HTML forms cannot arbitrarily set custom headers.

Cross-origin JavaScript requests using non-safelisted headers generally trigger a CORS preflight request.

This makes custom headers useful as part of a CSRF defense.

However, the backend must enforce the requirement.

For example:

```javascript
function requireCsrfHeader(req, res, next) {
  const token = req.get("X-CSRF-Token");

  if (!token) {
    return res.status(403).json({
      message: "CSRF token required",
    });
  }

  next();
}
```

This only checks whether the header exists. A complete implementation must validate its value against a legitimate token or another trusted verification mechanism.

Do not assume that using JSON, requiring `Content-Type: application/json`, or using a custom header automatically makes every endpoint safe.

# 🗁 Login CSRF and Logout CSRF

CSRF can affect authentication-related operations too.

**Login CSRF**

An attacker may attempt to force a victim's browser to log in to an account controlled by the attacker.

If the victim then enters personal information or performs actions, that information may become associated with the attacker's account.

This can create privacy and account-confusion problems.

Protect login endpoints when their authentication flow is vulnerable to cross-site submission.

**Logout CSRF**

An attacker may force a victim to log out of an application.

Although logout does not usually expose account data directly, unexpected logout can disrupt workflows and may be used in larger attack chains.

Logout should use a state-changing method such as POST and receive appropriate CSRF protection.

Do not implement logout as a state-changing GET endpoint.

# 🗁 CSRF in OAuth 2.0 and OpenID Connect

OAuth 2.0 authorization flows have their own CSRF-related protections.

A key mechanism is the `state` parameter.

The client generates a cryptographically random value before redirecting the user to the authorization server.

Example authorization request:

```text
https://identity.example.com/authorize
  ?response_type=code
  &client_id=my-client
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
  &state=random-state-value
```

When the authorization server redirects the user back, the client validates that the returned `state` matches the value associated with the original authorization request.

This helps prevent an attacker from injecting an authorization response into another user's session.

OpenID Connect also uses a `nonce` parameter in relevant authentication flows.

The `nonce` binds the resulting ID token to the original authentication request and helps mitigate token replay and injection attacks.

These values have different purposes:

| Mechanism | Purpose |
| --- | --- |
| CSRF token | Validates application state-changing requests |
| OAuth `state` | Protects the authorization flow against request/response injection |
| OpenID Connect `nonce` | Binds an ID token to an authentication request |

Use the mechanisms required by the relevant protocol and flow rather than assuming one replaces all the others.

# 🗁 CSRF vs XSS

Cross-Site Scripting (XSS) and CSRF are different vulnerabilities.

| Characteristic | CSRF | XSS |
| --- | --- | --- |
| Main attack | Forge authenticated requests | Execute attacker-controlled scripts |
| Primary weakness | Missing request authenticity validation | Unsafe handling of untrusted content |
| Typical impact | Unauthorized actions | Data theft, account compromise, unauthorized actions |
| CSRF token effectiveness | Helps prevent forged requests | XSS may steal or bypass accessible tokens |
| Main defenses | CSRF tokens, SameSite, origin checks | Output encoding, sanitization, CSP |

A successful XSS attack can often bypass CSRF protections because malicious JavaScript executing within the trusted application origin may be able to read CSRF tokens and submit legitimate-looking requests.

Therefore, CSRF protection does not replace XSS prevention.

Use both:

* Context-aware output encoding.
* Safe HTML sanitization when rendering user-generated HTML.
* Content Security Policy (CSP).
* Secure cookie configuration.
* CSRF tokens for cookie-authenticated state-changing requests.

# 🗁 Cookie Authentication vs Bearer Token Authentication

CSRF risk depends significantly on how authentication credentials are transmitted.

**Cookie-based authentication**

Browsers automatically attach matching cookies to requests.

This creates ambient authority and makes CSRF protection important.

**Bearer token authentication**

An application may send an access token explicitly through an HTTP Authorization header:

```http
Authorization: Bearer eyJhbGciOi...
```

A browser does not automatically attach an arbitrary bearer token to every request based on its destination.

Therefore, APIs that require explicitly attached bearer tokens are generally less exposed to traditional cookie-based CSRF attacks.

However, bearer token storage introduces other security considerations.

For example:

* Tokens stored in JavaScript-accessible storage may be exposed through XSS.
* Tokens must be protected during transmission.
* Token expiration and revocation must be handled appropriately.
* Applications must not accidentally accept authentication through cookies when they intend to rely exclusively on bearer tokens.

The authentication transport mechanism determines which threats need to be addressed.

# 🗁 CSRF in Different Application Architectures

**Traditional server-rendered applications**

Use synchronizer tokens associated with server-side sessions.

Include tokens in forms and validate them on state-changing requests.

**Single-page applications with cookie authentication**

Use a server-validated CSRF token and send it through a custom request header.

Configure cookie and CORS policies according to the application's origin architecture.

**Stateless APIs**

An API that exclusively accepts bearer tokens explicitly attached through the Authorization header generally has a lower traditional CSRF risk.

However, if the API also accepts automatically attached authentication cookies, CSRF protection is still relevant.

**Mobile applications**

Native mobile clients do not generally have the same browser cookie behavior as ordinary web pages.

Their authentication and request-integrity requirements should be designed according to their client architecture.

**Webhooks and machine-to-machine APIs**

These are not usually traditional browser CSRF scenarios.

They need different protections, such as:

* Request signatures.
* Shared secrets or asymmetric signatures.
* Timestamp validation.
* Replay protection.
* Authentication and authorization.

# 🗁 CSRF Token Lifecycle

A CSRF token must remain valid for the appropriate authentication context.

Consider these lifecycle events:

**Token generation**

Generate tokens using a cryptographically secure random generator.

```javascript
import { randomBytes } from "node:crypto";

const token = randomBytes(32).toString("hex");
```

**Token association**

Bind the token to the relevant session or cryptographic verification context.

**Token delivery**

Deliver it through a protected HTML page, API response, or another appropriate mechanism.

**Token validation**

Validate the token before executing state-changing operations.

**Token rotation**

Consider rotating tokens when the session changes, especially after login, privilege changes, or session renewal.

**Token expiration**

Ensure that expired or invalid session tokens cannot authorize new operations.

**Multiple browser tabs**

Token rotation can cause an older tab to submit an outdated token.

Design the frontend and backend to handle token refresh or session renewal without silently weakening validation.

**Caching**

Do not accidentally serve personalized pages containing one user's CSRF token to another user through shared caches.

Use appropriate cache-control headers for sensitive responses.

# 🗁 CSRF Protection Middleware Strategy

In Express applications, CSRF protection can be integrated as middleware.

A typical request pipeline might look like this:

```text
Incoming Request
       |
       v
Request Parsing
       |
       v
Cookie Parsing
       |
       v
Session Authentication
       |
       v
Origin / Fetch Metadata Checks
       |
       v
CSRF Token Validation
       |
       v
Authorization
       |
       v
Route Handler
       |
       v
Response
```

The exact middleware order depends on the chosen CSRF library and authentication architecture.

Important implementation principles:

* Make sure required cookies and session data are available before token validation.
* Validate CSRF tokens before executing business logic.
* Protect every relevant state-changing route.
* Keep authentication and authorization checks separate from CSRF validation.
* Do not exempt endpoints merely because they are implemented as APIs.

A CSRF token proves request legitimacy within the chosen security model. It does not prove that the user is authorized to perform the requested action.

# 🗁 Testing CSRF Protection

CSRF protection should be tested through integration tests and browser-level testing.

Important test cases include:

**Missing token**

```http
POST /api/profile
Cookie: session_id=abc123
```

Expected result:

```http
403 Forbidden
```

**Invalid token**

```http
POST /api/profile
Cookie: session_id=abc123
X-CSRF-Token: invalid-token
```

Expected result:

```http
403 Forbidden
```

**Mismatched token**

The submitted token does not match the token associated with the session.

Expected result:

```http
403 Forbidden
```

**Valid token**

```http
POST /api/profile
Cookie: session_id=abc123
X-CSRF-Token: valid-session-token
```

Expected result:

```http
200 OK
```

**Cross-site origin**

Send a state-changing request with an untrusted origin.

Expected result:

```http
403 Forbidden
```

**State-changing GET**

Verify that GET requests cannot modify application state.

Expected result:

The endpoint performs no state-changing operation.

**Session rotation**

Verify that old tokens are rejected when the associated session changes, according to the application's token lifecycle policy.

**Browser testing**

Use a separate test origin to simulate an attacker-controlled website and verify that the browser cannot successfully perform protected operations.

# 🗁 Common CSRF Mistakes

* Assuming CORS alone prevents CSRF.
* Assuming JSON requests cannot be used in CSRF attacks.
* Using GET endpoints for state-changing operations.
* Accepting missing CSRF tokens.
* Generating predictable tokens.
* Comparing a token without associating it with a trusted session or verification context.
* Protecting only some state-changing routes.
* Trusting arbitrary `Origin` or `Referer` values.
* Treating `SameSite` as the only defense.
* Exposing authentication session cookies to JavaScript unnecessarily.
* Forgetting login, logout, or account-management endpoints.
* Assuming an authenticated request is automatically authorized.
* Ignoring XSS because CSRF tokens are implemented.
* Serving personalized CSRF tokens from shared caches.
* Allowing untrusted origins in CORS while relying on custom headers for protection.

# 🗁 CSRF Protection Best Practices

* Use HTTPS throughout the application.
* Use `Secure`, `HttpOnly`, and an appropriate `SameSite` policy for authentication cookies.
* Use synchronizer tokens for server-side session architectures.
* Use a signed or session-bound double-submit token when that pattern is appropriate.
* Validate CSRF tokens on all relevant state-changing requests.
* Reject missing, invalid, or mismatched tokens.
* Validate request origins where appropriate.
* Use Fetch Metadata headers as an additional defense.
* Never perform state-changing operations through GET requests.
* Keep authentication, authorization, and CSRF validation as separate security responsibilities.
* Protect login and logout flows when applicable.
* Use strict CORS allowlists for cross-origin browser applications.
* Avoid exposing authentication credentials to JavaScript unnecessarily.
* Prevent XSS because XSS can undermine CSRF defenses.
* Test CSRF behavior as part of the application's security test suite.

# 🗁 Key Takeaways

* CSRF tricks an authenticated browser into sending an unwanted request.
* Automatically attached cookies are the primary reason traditional cookie-based applications are vulnerable.
* CSRF tokens help prove that a state-changing request originated from a legitimate application flow.
* The synchronizer token and double-submit cookie patterns are common defenses.
* SameSite cookies, Origin validation, and Fetch Metadata provide additional protection.
* CORS controls cross-origin response access; it is not a universal CSRF defense.
* Explicitly attached bearer tokens generally reduce traditional cookie-based CSRF exposure.
* XSS can bypass many CSRF protections, so both vulnerabilities must be addressed.
* CSRF protection must be applied consistently across the application's state-changing endpoints.

# 🗁 Practical Exercises

* Create an Express application using cookie-based session authentication.
* Implement a CSRF token endpoint.
* Protect a profile-update endpoint using CSRF middleware.
* Submit a valid token and verify that the request succeeds.
* Submit a missing or invalid token and verify that the request is rejected.
* Create a separate test page that attempts to submit a cross-origin form.
* Configure `SameSite=Lax` and observe how browser cookie behavior changes.
* Add Origin validation and test trusted and untrusted origins.
* Add Fetch Metadata validation and test cross-site requests.
* Verify that GET endpoints do not modify application state.
* Write integration tests for valid, missing, invalid, and expired tokens.

# 🗁 Further Reading

* [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
* [MDN — Cross-Site Request Forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
* [MDN — Set-Cookie and SameSite](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
* [MDN — Origin Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Origin)
* [MDN — Fetch Metadata Request Headers](https://developer.mozilla.org/en-US/docs/Glossary/Fetch_metadata_request_header)
* [OWASP — Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
