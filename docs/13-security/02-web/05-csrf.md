# Cross-Site Request Forgery (CSRF)

Cross-Site Request Forgery (CSRF) is a web security vulnerability that tricks an authenticated user's browser into sending an unwanted request to an application where the user is already authenticated.

The application receives the request with the user's automatically attached authentication credentials, such as session cookies, and may process it as a legitimate action.

CSRF exploits the browser's behavior of automatically including certain credentials with requests. It does not necessarily require stealing the user's password or session cookie.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand how CSRF works.
* Identify vulnerable state-changing endpoints.
* Understand the relationship between cookies and CSRF.
* Implement synchronizer token and double-submit cookie defenses.
* Configure SameSite cookie attributes.
* Understand Origin and Referer validation.
* Distinguish CSRF from XSS and other web vulnerabilities.
* Test CSRF protections in web applications.

# 🗁 Understanding CSRF

Browsers automatically attach certain credentials to requests based on their destination and cookie rules.

For example, suppose a user logs in to an online banking application.

The application creates a session cookie:

```http
Set-Cookie: session=SESSION_VALUE; HttpOnly; Secure; SameSite=Lax; Path=/
```

When the browser sends an eligible request to the banking application, it automatically includes the session cookie.

This behavior is convenient because users do not need to manually attach their authentication credentials to every request.

However, an application that relies only on automatically attached credentials must also protect state-changing operations against forged cross-site requests.

### 🖆 Normal Request Flow

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Application Server

    U->>B: Logs in
    B->>S: Authentication request
    S-->>B: Session cookie
    B->>S: Authorized request with session cookie
    S->>S: Validates session and permissions
    S-->>B: Operation result
```

### 🖆 CSRF Attack Flow

A typical CSRF scenario involves three parties:

* A victim user.
* A trusted application.
* An attacker-controlled website.

The victim is authenticated to the trusted application and then visits an attacker-controlled website.

If the browser sends the victim's credentials with a forged request, and the application does not validate an appropriate CSRF defense, the application may process the unwanted action.

```mermaid
sequenceDiagram
    participant V as Victim
    participant B as Browser
    participant A as Attacker Website
    participant S as Trusted Application

    V->>B: Logs in to trusted application
    B->>S: Authentication request
    S-->>B: Session cookie
    V->>A: Visits attacker website
    A-->>B: Page containing forged request
    B->>S: Cross-site request with eligible credentials
    S->>S: Missing CSRF validation
    S-->>B: Processes unwanted operation
```

The browser does not necessarily expose the application's response to the attacker. CSRF primarily abuses the ability to cause an authenticated request to be sent.

# 🗁 How CSRF Works

CSRF generally depends on several conditions.

### 🖆 Authenticated User

The victim has an active authenticated session with the target application.

### 🖆 Automatically Attached Credentials

The browser automatically includes credentials with the request.

Common examples include:

* Session cookies.
* Authentication cookies.
* Other browser-managed credentials, depending on the authentication architecture.

### 🖆 State-Changing Operation

The target application provides an operation that changes application state.

Examples:

* Changing an email address.
* Updating a profile.
* Creating an order.
* Transferring money.
* Changing account settings.
* Adding an administrative user.

### 🖆 Missing or Insufficient CSRF Protection

The application accepts the request without verifying that it originated from an expected and authorized application interaction.

### 🖆 Successful Request Processing

The application processes the forged request because it relies too heavily on the presence of authentication credentials.

# 🗁 Common CSRF Attack Scenarios

### 🖆 Account Information Modification

An application allows users to change their email address through an authenticated endpoint.

If the endpoint accepts a forged request without CSRF protection, an attacker may cause the victim's browser to submit an unwanted email change.

### 🖆 Password Change

A password-change endpoint may be vulnerable if it does not require appropriate authentication, reauthentication, and CSRF protections.

A secure implementation should also verify the user's current authentication state and apply additional protections for sensitive account operations.

### 🖆 Financial Transactions

A banking application may expose an authenticated endpoint for creating transfers.

A forged request could attempt to initiate an unwanted transaction if the application lacks sufficient request-origin validation and transaction authorization.

Financial operations should also use transaction-specific authorization, fraud controls, and appropriate confirmation mechanisms.

### 🖆 Administrative Actions

An authenticated administrator may be tricked into submitting an unwanted request that changes application permissions or account settings.

This can have significant consequences because the victim already has elevated privileges.

# 🗁 CSRF and HTTP Methods

HTTP methods have different intended semantics.

| Method | Intended Use | CSRF Consideration |
|---|---|---|
| GET | Retrieve resources | Should not change application state |
| HEAD | Retrieve response metadata | Should not change application state |
| OPTIONS | Discover communication options | Should not change application state |
| POST | Submit or create data | Requires protection for cookie-authenticated state changes |
| PUT | Replace a resource | Requires protection for cookie-authenticated state changes |
| PATCH | Partially modify a resource | Requires protection for cookie-authenticated state changes |
| DELETE | Remove a resource | Requires protection for cookie-authenticated state changes |

A common security mistake is implementing state-changing operations through GET requests.

Unsafe design:

```http
GET /api/account/delete
```

Safer design:

```http
DELETE /api/account
```

Changing the HTTP method alone does not prevent CSRF. State-changing operations still need appropriate defenses.

# 🗁 Vulnerable CSRF Implementation

Consider an application that allows users to update their email addresses.

### 🖆 Vulnerable Backend

```javascript
app.post("/api/profile/email", authenticate, async (req, res) => {
  await User.update(
    {
      email: req.body.email
    },
    {
      where: {
        id: req.user.id
      }
    }
  );

  res.json({
    message: "Email updated"
  });
});
```

The endpoint verifies that the user has an authenticated session, but it does not verify that the request originated from an expected application interaction.

If authentication relies on automatically attached cookies, this may create a CSRF vulnerability.

### 🖆 Important Distinction

Authentication answers:

"Who is making this request?"

CSRF protection helps answer:

"Did this request originate from an interaction authorized by the application?"

Authentication alone does not provide CSRF protection.

# 🗁 CSRF Prevention Techniques

Several techniques can be combined to protect applications against CSRF.

The appropriate approach depends on the authentication architecture, browser behavior, and application requirements.

# 🗁 Synchronizer Token Pattern

The synchronizer token pattern is a widely used CSRF defense for applications that maintain server-side sessions.

The server generates a random CSRF token and associates it with the user's authenticated session.

The frontend includes the token in state-changing requests.

The server validates that the submitted token matches the expected token associated with the session.

### 🖆 How It Works

1. The user authenticates.
2. The server creates a session.
3. The server generates a CSRF token.
4. The frontend receives the token through an appropriate mechanism.
5. The frontend includes the token in state-changing requests.
6. The server validates the token before processing the operation.

### 🖆 Synchronizer Token Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Application Server
    participant DB as Session Store

    B->>S: Login request
    S->>DB: Create session and CSRF token
    DB-->>S: Session established
    S-->>B: Session cookie and CSRF token
    B->>S: State-changing request with CSRF token
    S->>DB: Retrieve expected token
    DB-->>S: Expected token
    S->>S: Compare submitted and expected tokens
    alt Token valid
        S->>S: Process operation
        S-->>B: Success response
    else Token invalid
        S-->>B: Reject request
    end
```

### 🖆 Example: Token Generation

Node.js provides cryptographically secure random-value generation.

```javascript
import crypto from "node:crypto";

function generateCsrfToken() {
  return crypto.randomBytes(32).toString("hex");
}
```

### 🖆 Example: Session-Based Token Storage

Illustrative Express.js logic:

```javascript
app.get("/api/csrf-token", authenticate, (req, res) => {
  if (!req.session.csrfToken) {
    req.session.csrfToken = generateCsrfToken();
  }

  res.json({
    csrfToken: req.session.csrfToken
  });
});
```

The session middleware must be configured securely and the session store must protect session data.

### 🖆 Example: Token Validation

```javascript
function validateCsrfToken(req, res, next) {
  const submittedToken = req.get("X-CSRF-Token");
  const expectedToken = req.session?.csrfToken;

  if (
    typeof submittedToken !== "string" ||
    typeof expectedToken !== "string" ||
    submittedToken.length !== expectedToken.length
  ) {
    return res.status(403).json({
      message: "Invalid CSRF token"
    });
  }

  const valid = crypto.timingSafeEqual(
    Buffer.from(submittedToken),
    Buffer.from(expectedToken)
  );

  if (!valid) {
    return res.status(403).json({
      message: "Invalid CSRF token"
    });
  }

  next();
}
```

The middleware should be applied to relevant state-changing routes.

In production, use a maintained CSRF middleware or framework-provided implementation where possible.

# 🗁 Double-Submit Cookie Pattern

The double-submit cookie pattern uses a CSRF token that is submitted through two channels:

* A cookie.
* A request parameter or custom request header.

The server verifies that both values match.

A signed or session-bound double-submit token is preferable to an unsigned, unbound token because an attacker may otherwise be able to influence cookie values in some deployment scenarios.

### 🖆 How It Works

1. The application issues a CSRF token cookie.
2. The frontend obtains the token through an appropriate mechanism.
3. The frontend includes the token in a custom request header.
4. The server compares the submitted header with the cookie.
5. The server rejects mismatched or invalid tokens.

### 🖆 Double-Submit Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Application Server

    S-->>B: Set CSRF cookie
    B->>S: Request with CSRF cookie and header
    S->>S: Validate token binding and equality
    alt Valid token
        S->>S: Process operation
        S-->>B: Success
    else Invalid token
        S-->>B: Reject request
    end
```

### 🖆 Important Considerations

* Use cryptographically secure token generation.
* Bind tokens to the authenticated session when appropriate.
* Protect cookies against unauthorized modification.
* Prefer secure cookie configuration.
* Do not assume that matching values alone provide adequate protection in every architecture.

# 🗁 SameSite Cookie Attribute

The `SameSite` cookie attribute controls whether browsers include a cookie in cross-site requests.

It provides an important additional defense against CSRF.

### 🖆 SameSite Values

| Value | Behavior |
|---|---|
| Strict | Restricts cookie sending in cross-site contexts |
| Lax | Allows cookies in certain top-level cross-site navigations, generally using safe methods |
| None | Allows cross-site cookie sending when browser requirements are satisfied; requires Secure |

### 🖆 SameSite=Strict

```http
Set-Cookie: session=SESSION_VALUE; HttpOnly; Secure; SameSite=Strict
```

This provides strong restrictions on cross-site cookie sending.

However, it can affect legitimate navigation and authentication workflows that depend on cross-site interactions.

### 🖆 SameSite=Lax

```http
Set-Cookie: session=SESSION_VALUE; HttpOnly; Secure; SameSite=Lax
```

This is a common default choice for session cookies.

It generally prevents cookies from being included in cross-site subresource requests and cross-site state-changing requests while allowing certain top-level safe navigations.

Browser behavior and cookie policies should be tested against the application's requirements.

### 🖆 SameSite=None

```http
Set-Cookie: session=SESSION_VALUE; HttpOnly; Secure; SameSite=None
```

This is necessary for some legitimate cross-site cookie use cases, such as certain embedded applications.

It increases the importance of explicit CSRF defenses.

### 🖆 SameSite Limitations

SameSite is useful but should not automatically be treated as the only CSRF defense.

Consider:

* Cross-origin versus same-site requests.
* Subdomain trust boundaries.
* Browser compatibility.
* Authentication architecture.
* Embedded applications.
* Cross-site integrations.
* Cookie configuration.

# 🗁 Origin Header Validation

The `Origin` HTTP header identifies the origin that initiated a request.

An application can compare the supplied origin against its expected trusted origin.

Example:

```http
Origin: https://app.example.com
```

### 🖆 Validation Example

```javascript
const trustedOrigin = "https://app.example.com";

function validateOrigin(req, res, next) {
  const origin = req.get("Origin");

  if (origin !== trustedOrigin) {
    return res.status(403).json({
      message: "Invalid request origin"
    });
  }

  next();
}
```

This is an illustrative implementation for a known origin.

Production applications should account for legitimate requests where the `Origin` header may be absent, according to the endpoint's authentication and request model.

Never blindly trust an origin value supplied through an arbitrary client-controlled forwarding header.

### 🖆 Origin vs Referer

| Header | Purpose |
|---|---|
| Origin | Identifies the origin initiating a request |
| Referer | Identifies the referring URL, subject to browser privacy policies |

The Origin header contains the scheme, host, and port without the full URL path.

The Referer header may contain more URL information but can be omitted or reduced by browser privacy policies.

Origin and Referer validation are useful additional defenses, not replacements for robust CSRF token validation where tokens are appropriate.

# 🗁 Custom Request Headers

For API applications, requiring a custom request header can provide an additional CSRF defense.

Example:

```http
POST /api/profile/email
Content-Type: application/json
X-CSRF-Token: TOKEN_VALUE
```

A malicious cross-origin website generally cannot send arbitrary custom headers through a cross-origin request without satisfying the browser's CORS preflight requirements.

However, CORS must be configured correctly, and custom headers should be combined with an appropriate token validation strategy.

Do not treat CORS as authentication or server-side authorization.

# 🗁 CSRF Protection in Express.js

An Express.js application using cookie-based sessions should protect state-changing routes.

### 🖆 Session Configuration

Illustrative session configuration:

```javascript
import session from "express-session";

app.use(
  session({
    name: "session",
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      httpOnly: true,
      secure: true,
      sameSite: "lax"
    }
  })
);
```

Production applications should use a suitable persistent session store rather than relying on the default in-memory store.

The `secure` setting assumes HTTPS and an appropriately configured trusted proxy where applicable.

### 🖆 CSRF Middleware

A simplified application structure:

```javascript
app.post(
  "/api/profile/email",
  authenticate,
  validateCsrfToken,
  async (req, res, next) => {
    try {
      await updateUserEmail(
        req.user.id,
        req.body.email
      );

      res.json({
        message: "Email updated"
      });
    } catch (error) {
      next(error);
    }
  }
);
```

The middleware order matters:

1. Authentication establishes the user identity.
2. CSRF validation verifies the request.
3. Application logic performs the operation.

A maintained CSRF protection library or framework-supported implementation is preferable to custom token-handling code.

# 🗁 CSRF Protection in Frontend Applications

Frontend applications that use cookie-based authentication need to include the appropriate CSRF token in state-changing requests.

### 🖆 Fetch API Example

```javascript
async function updateEmail(email, csrfToken) {
  const response = await fetch("/api/profile/email", {
    method: "POST",
    credentials: "same-origin",
    headers: {
      "Content-Type": "application/json",
      "X-CSRF-Token": csrfToken
    },
    body: JSON.stringify({
      email
    })
  });

  if (!response.ok) {
    throw new Error("Email update failed");
  }

  return response.json();
}
```

The token must be obtained through a trusted application mechanism and validated by the server.

### 🖆 Axios Example

```javascript
import axios from "axios";

const api = axios.create({
  baseURL: "/api",
  withCredentials: true
});

async function updateEmail(email, csrfToken) {
  return api.post(
    "/profile/email",
    { email },
    {
      headers: {
        "X-CSRF-Token": csrfToken
      }
    }
  );
}
```

The application must ensure that the token is valid for the current session and that it is not exposed through unsafe channels.

# 🗁 CSRF and Stateless Authentication

CSRF risk depends on how authentication credentials are transported, not simply on whether the backend is stateless.

### 🖆 Cookie-Based JWT Authentication

If a JWT is stored in a cookie and the browser automatically attaches that cookie to eligible requests, CSRF protection is still relevant.

JWT format does not eliminate CSRF.

### 🖆 Authorization Header Authentication

A frontend application may store an access token in memory and explicitly attach it to requests:

```http
Authorization: Bearer ACCESS_TOKEN
```

A malicious website generally cannot read another site's application memory or automatically attach its bearer token to a cross-origin request.

This architecture changes the traditional CSRF threat model.

However, token storage introduces other security considerations, especially XSS exposure.

### 🖆 Authentication Architecture Comparison

| Authentication Method | CSRF Consideration |
|---|---|
| Server-side session cookie | CSRF protection required for state-changing requests |
| JWT in cookie | CSRF protection required because cookies are automatically attached |
| Bearer token explicitly attached in Authorization header | Traditional cookie-based CSRF risk is substantially reduced |
| HTTP Basic Authentication | Browser-managed credentials can create CSRF considerations |
| Client certificate authentication | Depends on browser and application authentication behavior |

The complete request architecture must be evaluated rather than relying on the token format alone.

# 🗁 CSRF vs XSS

CSRF and XSS are different vulnerabilities, although they can interact.

| Characteristic | CSRF | XSS |
|---|---|---|
| Full Name | Cross-Site Request Forgery | Cross-Site Scripting |
| Primary Target | Authenticated user actions | Browser-side code execution |
| Main Weakness | Missing request-origin or token validation | Unsafe rendering of untrusted content |
| Typical Mechanism | Forged authenticated request | Injected executable content |
| Common Defense | CSRF tokens, SameSite, origin checks | Output encoding, sanitization, CSP |
| Authentication Credentials | Often automatically attached cookies | May interact with accessible application data and browser credentials |

An XSS vulnerability can sometimes bypass CSRF protections because malicious script executing in the application's origin may be able to access CSRF tokens and submit legitimate-looking requests.

Therefore, preventing XSS remains important even when CSRF defenses are implemented.

# 🗁 CSRF vs CORS

CORS and CSRF solve different security problems.

### 🖆 CORS

Cross-Origin Resource Sharing controls whether browser JavaScript from one origin can access resources from another origin under the browser's cross-origin security model.

### 🖆 CSRF Protection

CSRF protection verifies that state-changing requests are legitimate and not unauthorized cross-site requests.

### 🖆 Comparison

| Feature | CORS | CSRF Protection |
|---|---|---|
| Primary Purpose | Controls cross-origin resource access | Prevents forged authenticated requests |
| Enforcement | Browser security mechanism and server response headers | Application and browser security controls |
| Main Concern | Cross-origin script access | Unauthorized state-changing requests |
| Replaces the Other? | No | No |

A restrictive CORS configuration does not automatically prevent CSRF.

# 🗁 CSRF Testing and Detection

CSRF testing should be conducted only against systems for which you have authorization.

The goal is to verify that state-changing operations reject requests that lack the required CSRF protections.

### 🖆 Manual Testing

Review:

* Account settings.
* Password and email changes.
* Payment and transaction operations.
* Administrative endpoints.
* Profile updates.
* Resource creation and deletion.
* Cookie configuration.
* CSRF token generation and validation.

### 🖆 Security Testing Checklist

* [ ] Does the application use cookie-based authentication?
* [ ] Are state-changing requests protected?
* [ ] Are CSRF tokens unpredictable?
* [ ] Are tokens associated with the correct session?
* [ ] Are invalid tokens rejected?
* [ ] Are GET requests free from state-changing behavior?
* [ ] Are SameSite cookie attributes configured appropriately?
* [ ] Are Origin and Referer checks implemented where appropriate?
* [ ] Are sensitive operations protected by additional authorization?
* [ ] Are XSS vulnerabilities also addressed?

### 🖆 Automated Testing

| Tool | Purpose |
|---|---|
| OWASP ZAP | Automated web application testing |
| Burp Suite | Request inspection and security testing |
| Browser Developer Tools | Inspect cookies, requests, and response headers |
| Automated API Tests | Verify CSRF token enforcement |

### 🖆 CSRF Testing Workflow

```mermaid
flowchart TD
    A["Define Authorized Scope"] --> B["Identify Cookie-Authenticated Endpoints"]
    B --> C["Identify State-Changing Operations"]
    C --> D["Inspect CSRF Controls"]
    D --> E["Submit Requests Without Valid Tokens"]
    E --> F{"Request Accepted?"}
    F -->|Yes| G["Investigate Potential Vulnerability"]
    F -->|No| H["Verify Protection Behavior"]
    G --> I["Implement Remediation"]
    I --> J["Retest"]
```

# 🗁 Common CSRF Prevention Mistakes

### 🖆 Protecting Only the Frontend

Hiding a button or disabling a form does not protect the backend endpoint.

CSRF validation must be enforced server-side.

### 🖆 Using GET for State Changes

GET requests should not perform operations that modify application state.

Use appropriate HTTP methods and still apply CSRF protections.

### 🖆 Assuming SameSite Solves Everything

SameSite is an important browser defense, but application architecture and cross-site integration requirements may require additional controls.

### 🖆 Treating CORS as CSRF Protection

CORS does not replace CSRF tokens or server-side request validation.

### 🖆 Using Predictable CSRF Tokens

Tokens should be generated using cryptographically secure randomness.

Predictable tokens are easier to guess or reproduce.

### 🖆 Accepting Any Token

The application must verify that the submitted token is valid for the relevant user session.

Merely requiring the presence of a header is insufficient.

### 🖆 Ignoring XSS

An attacker who can execute JavaScript in the trusted application origin may be able to bypass some CSRF defenses.

Both vulnerabilities must be addressed.

# 🗁 Secure CSRF Architecture

A secure cookie-authenticated application should combine session validation, request validation, and server-side authorization.

```mermaid
flowchart TD
    A["Browser Request"] --> B["HTTPS"]
    B --> C["Session Authentication"]
    C --> D["CSRF Token Validation"]
    D --> E["Origin Validation"]
    E --> F["Input Validation"]
    F --> G["Authorization"]
    G --> H["Business Logic"]
    H --> I["Database Operation"]

    J["SameSite Cookie"] -.-> A
    K["HttpOnly and Secure Cookie"] -.-> A
    L["Security Logging"] -.-> H
```

The exact order and set of controls may vary by framework and architecture. The essential requirement is that an operation must not execute until the application has established the user's identity, validated the request, and confirmed the required permissions.

# 🗁 CSRF Incident Response

If a CSRF vulnerability is discovered in production, investigate the affected operations and determine whether unauthorized changes may have occurred.

### 🖆 Immediate Investigation

* Identify vulnerable state-changing endpoints.
* Determine which user roles are affected.
* Review relevant application and audit logs.
* Examine account changes and suspicious transactions.
* Determine whether sensitive operations were abused.

### 🖆 Remediation

* Implement appropriate CSRF token validation.
* Configure secure cookie attributes.
* Add origin validation where suitable.
* Remove state-changing behavior from GET endpoints.
* Review all related endpoints.
* Strengthen authorization for sensitive operations.
* Add automated regression tests.

### 🖆 Recovery

* Deploy the corrected implementation.
* Verify that invalid requests are rejected.
* Review potentially affected accounts and records.
* Reverse unauthorized changes where possible.
* Monitor suspicious activity.
* Document the incident and preventive improvements.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Vulnerable Profile Update Endpoint

Create an Express.js application that allows authenticated users to update their email addresses.

Requirements:

* Implement session-based authentication.
* Create a profile update endpoint.
* Demonstrate the missing CSRF protection in an isolated environment.
* Add a synchronizer token.
* Verify that invalid requests are rejected.
* Add automated tests.

Use test accounts and non-production data.

### 🖆 Exercise: Implement SameSite Cookies

Configure session cookies with:

* `HttpOnly`
* `Secure`
* `SameSite=Lax`

Then test how the application behaves during legitimate navigation and cross-site request scenarios.

Document any compatibility requirements that influence the chosen policy.

### 🖆 Exercise: Compare Authentication Architectures

Build two small API examples:

1. Cookie-based session authentication.
2. Explicit bearer-token authentication using the Authorization header.

Compare:

* How credentials are transmitted.
* Whether the browser automatically attaches credentials.
* CSRF exposure.
* XSS exposure.
* Token storage requirements.

### 🖆 Exercise: Create a CSRF Security Test Suite

Write tests that verify:

* Requests without a CSRF token are rejected.
* Invalid tokens are rejected.
* Tokens from another session are rejected.
* Valid tokens allow authorized operations.
* Unauthenticated requests are rejected.
* Unauthorized users cannot modify protected resources.
* GET requests do not change application state.

# 🗁 Key Takeaways

* CSRF tricks an authenticated user's browser into sending an unwanted request.
* Cookie-based authentication is particularly relevant because browsers automatically attach eligible cookies.
* Authentication alone does not prevent CSRF.
* State-changing operations should be protected.
* The synchronizer token pattern is a strong defense for server-side session applications.
* Signed, session-bound double-submit cookies are an alternative pattern.
* SameSite provides an additional browser-level defense.
* Origin and Referer validation can provide additional protection.
* CORS and CSRF solve different security problems.
* JWT authentication does not automatically eliminate CSRF when JWTs are stored in cookies.
* Explicitly attached bearer tokens change the traditional CSRF threat model.
* XSS can undermine CSRF defenses, so both vulnerabilities must be addressed.

# 🗁 Further Reading

* [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
* [OWASP Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf)
* [OWASP Testing Guide – Testing for CSRF](https://owasp.org/www-project-web-security-testing-guide/)
* [MDN – Cross-Site Request Forgery](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
* [MDN – Set-Cookie Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
* [MDN – SameSite Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value)
* [Express Session Documentation](https://expressjs.com/en/resources/middleware/session.html)
