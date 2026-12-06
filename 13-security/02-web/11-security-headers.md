# Security Headers

Security headers are HTTP response headers that instruct browsers how to handle website resources and enforce additional security restrictions.

They provide defense-in-depth against common web vulnerabilities, including:

* Cross-Site Scripting (XSS)
* Clickjacking
* MIME-type confusion
* Information leakage
* Insecure resource loading
* Unintended cross-origin interactions
* Protocol downgrade attacks

Security headers do not replace secure application development, authentication, authorization, or input validation. They strengthen browser-side security by defining how the browser should interpret and interact with application responses.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How HTTP security headers work.
* Which security headers are commonly used.
* How Content Security Policy (CSP) protects web applications.
* How browser security policies restrict framing and resource loading.
* How to configure security headers in Express.js.
* How to test and troubleshoot security header configurations.
* How to deploy security policies safely in production.

# 🗁 HTTP Security Header Fundamentals

### 🖆 What Are HTTP Headers?

HTTP headers carry metadata between clients and servers.

A response may contain headers such as:

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Cache-Control: no-store
X-Content-Type-Options: nosniff
Content-Security-Policy: default-src 'self'
```

The browser interprets these headers according to the relevant HTTP and browser security specifications.

### 🖆 Request Headers vs Response Headers

| Header category | Direction | Purpose |
|---|---|---|
| Request headers | Browser → Server | Provide request metadata |
| Response headers | Server → Browser | Provide response metadata and policies |

Security headers are commonly configured as response headers because the server uses them to communicate security policies to the browser.

### 🖆 Why Security Headers Matter

Consider a web application that displays user-generated content.

Without appropriate browser security policies, a browser may execute unintended scripts, interpret content incorrectly, or allow an untrusted website to embed sensitive application pages.

Security headers help reduce these risks by enforcing restrictions at the browser level.

# 🗁 Content Security Policy (CSP)

### 🖆 What Is CSP?

Content Security Policy is a browser security mechanism that controls which sources are permitted to provide different types of resources.

CSP can restrict:

* JavaScript execution.
* Stylesheet loading.
* Image loading.
* Font loading.
* Frame embedding.
* Form submission destinations.
* Network connections.
* Object and plugin content.

It is one of the most important browser security mechanisms for reducing the impact of Cross-Site Scripting.

### 🖆 Basic CSP Example

```http
Content-Security-Policy: default-src 'self'
```

This policy establishes the default source restriction as the application's own origin for resource types that do not have a more specific directive.

### 🖆 Common CSP Directives

| Directive | Purpose |
|---|---|
| `default-src` | Fallback source policy |
| `script-src` | Controls JavaScript sources |
| `style-src` | Controls stylesheet sources |
| `img-src` | Controls image sources |
| `font-src` | Controls font sources |
| `connect-src` | Controls script-initiated connections |
| `media-src` | Controls audio and video sources |
| `object-src` | Controls plugin and object resources |
| `frame-src` | Controls frames embedded by the current page |
| `frame-ancestors` | Controls which pages may embed the current page |
| `form-action` | Restricts form submission destinations |
| `base-uri` | Restricts document base URLs |
| `manifest-src` | Controls web application manifest sources |
| `worker-src` | Controls worker script sources |

### 🖆 Understanding `'self'`

The CSP source expression `'self'` permits resources from the document's own origin.

An origin consists of:

* Scheme.
* Host.
* Port.

For example, these are different origins:

```text
https://example.com
http://example.com
https://api.example.com
https://example.com:8443
```

### 🖆 Understanding CSP Source Expressions

Common source expressions include:

| Expression | Meaning |
|---|---|
| `'self'` | Same origin |
| `'none'` | No permitted sources |
| `'unsafe-inline'` | Allows inline scripts or styles, depending on directive |
| `'unsafe-eval'` | Allows certain string-to-code JavaScript evaluation |
| `https:` | HTTPS resources |
| `data:` | Data URLs |
| `blob:` | Blob URLs |
| `*.example.com` | Matching subdomains under the specified host pattern |

Avoid broad source permissions when a more restrictive policy is practical.

### 🖆 Example Production-Oriented CSP

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{RANDOM_NONCE}';
  style-src 'self';
  img-src 'self' https://images.example.com;
  font-src 'self';
  connect-src 'self' https://api.example.com;
  object-src 'none';
  base-uri 'self';
  frame-ancestors 'none';
  form-action 'self';
  upgrade-insecure-requests;
```

This is an illustrative policy. Actual resource origins and application requirements must be evaluated before deployment.

### 🖆 Nonce-Based CSP

A nonce is a cryptographically unpredictable value generated for an individual response.

It can authorize specific inline script elements without allowing every inline script.

Example:

```http
Content-Security-Policy: script-src 'self' 'nonce-random-value'
```

The HTML response includes the matching nonce:

```html
<script nonce="random-value">
  console.log("Authorized script");
</script>
```

Important requirements:

* Generate a fresh nonce for every response.
* Use a cryptographically secure random generator.
* Never reuse a static nonce across requests.
* Ensure the nonce is not exposed through an unsafe injection path.
* Apply the nonce consistently to authorized script elements.

Example using Node.js:

```javascript
const crypto = require("node:crypto");

function generateNonce() {
  return crypto.randomBytes(16).toString("base64");
}
```

### 🖆 Hash-Based CSP

CSP can also authorize inline scripts through cryptographic hashes.

Example:

```http
Content-Security-Policy: script-src 'sha256-BASE64_HASH'
```

The hash must match the exact script content according to CSP's hashing rules.

Hash-based policies are useful when inline scripts are static and do not change between responses.

### 🖆 CSP Report-Only Mode

Before enforcing a new CSP, applications can deploy it in report-only mode.

```http
Content-Security-Policy-Report-Only: default-src 'self'; report-uri /csp-report
```

The browser reports policy violations but does not block resources because of that report-only policy.

A report-only deployment helps identify legitimate resources that would otherwise be blocked.

`report-uri` is deprecated in favor of `report-to` in modern CSP deployments, although browser support and reporting configuration should be checked before relying on either mechanism.

### 🖆 CSP Reporting

CSP violation reports can help identify:

* Unexpected script execution.
* Unauthorized resource loading.
* Incorrect application configuration.
* Potential injection attempts.
* Third-party resources missing from the policy.

Treat reports as untrusted input. Apply request-size limits, avoid logging sensitive report data unnecessarily, and protect reporting endpoints against abuse.

# 🗁 X-Content-Type-Options

### 🖆 What Is X-Content-Type-Options?

The `X-Content-Type-Options` header instructs browsers not to perform MIME-type sniffing in supported contexts.

Its commonly used value is:

```http
X-Content-Type-Options: nosniff
```

### 🖆 Understanding MIME Sniffing

A browser may attempt to infer a resource's content type when its declared MIME type is missing or inconsistent.

This behavior can cause security problems if content is interpreted differently from what the server intended.

For example, uploaded content might be interpreted as executable content under an inappropriate serving configuration.

### 🖆 Security Benefits

The `nosniff` directive helps prevent certain MIME-type confusion attacks, particularly when browsers process scripts and stylesheets.

Configure the correct `Content-Type` header for every resource.

Example:

```http
Content-Type: application/json
X-Content-Type-Options: nosniff
```

This header is an additional defense. It does not replace upload validation or safe content-serving practices.

# 🗁 Strict-Transport-Security (HSTS)

### 🖆 What Is HSTS?

HTTP Strict Transport Security is a browser security mechanism that instructs browsers to communicate with a website using HTTPS for a specified period.

Header example:

```http
Strict-Transport-Security: max-age=31536000
```

The `max-age` value is expressed in seconds.

### 🖆 HSTS Directives

| Directive | Purpose |
|---|---|
| `max-age` | Duration for which the policy is remembered |
| `includeSubDomains` | Applies the policy to subdomains |
| `preload` | Indicates intent to participate in browser preload programs |

Example:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

### 🖆 How HSTS Works

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Website

    U->>B: Open HTTPS website
    B->>S: HTTPS request
    S-->>B: HSTS response header
    B->>B: Store HSTS policy
    U->>B: Open HTTP URL later
    B->>B: Upgrade navigation to HTTPS
    B->>S: HTTPS request
```

### 🖆 HSTS Preloading

Some browsers maintain built-in lists of websites that must use HTTPS from the first visit.

Participating in an HSTS preload program can protect the initial navigation from an HTTP downgrade, subject to the browser's preload-list update process.

Before enabling preload-related configuration, ensure:

* HTTPS works correctly across the domain.
* All affected subdomains support HTTPS.
* Certificate renewal is reliable.
* No required application functionality depends on HTTP.
* The organization understands the long-term operational implications.

HSTS should only be sent over HTTPS responses.

# 🗁 X-Frame-Options

### 🖆 What Is X-Frame-Options?

`X-Frame-Options` controls whether a browser may render a page inside a frame.

It helps protect against clickjacking, where an attacker embeds a legitimate website inside a deceptive interface.

### 🖆 Supported Values

| Value | Meaning |
|---|---|
| `DENY` | Prevents the page from being framed |
| `SAMEORIGIN` | Allows framing by pages from the same origin |
| `ALLOW-FROM` | Obsolete and not supported consistently |

Example:

```http
X-Frame-Options: DENY
```

### 🖆 Clickjacking Example

```mermaid
flowchart TD
    A["Attacker-Controlled Website"] --> B["Hidden or Deceptive Frame"]
    B --> C["Legitimate Application"]
    D["User Interaction"] --> B
    B --> E["Unintended Application Action"]
```

A user may believe they are interacting with the attacker's page while actually interacting with a framed application.

### 🖆 CSP frame-ancestors

Modern applications should generally use CSP's `frame-ancestors` directive for framing restrictions.

Example:

```http
Content-Security-Policy: frame-ancestors 'none'
```

To allow same-origin framing:

```http
Content-Security-Policy: frame-ancestors 'self'
```

Important distinction:

* `frame-ancestors` controls who may embed the current page.
* `frame-src` controls which frames the current page may load.

`frame-ancestors` does not fall back to `default-src`.

For compatibility with older browsers, applications may also send an appropriate `X-Frame-Options` header.

# 🗁 Referrer-Policy

### 🖆 What Is Referrer-Policy?

The `Referrer-Policy` header controls how much referrer information browsers include when navigating or requesting resources.

The referrer can reveal the URL of the page from which a request originated.

Some URLs contain sensitive information in query parameters or path components.

### 🖆 Common Values

| Value | Behavior |
|---|---|
| `no-referrer` | Sends no referrer information |
| `no-referrer-when-downgrade` | Sends referrer except when moving to a less secure destination |
| `origin` | Sends only the origin |
| `origin-when-cross-origin` | Sends full URL for same-origin requests and origin for cross-origin requests |
| `same-origin` | Sends referrer only for same-origin requests |
| `strict-origin` | Sends origin, except when moving to a less secure destination |
| `strict-origin-when-cross-origin` | Sends full URL for same-origin requests and origin for secure cross-origin requests |
| `unsafe-url` | Sends the full URL in many situations |

A commonly used policy is:

```http
Referrer-Policy: strict-origin-when-cross-origin
```

For applications with particularly sensitive URLs, `no-referrer` may be more appropriate.

### 🖆 Why Referrer Information Matters

Suppose a user opens:

```text
https://app.example.com/reset-password?token=secret-value
```

If a subsequent request sends the full referring URL to another origin, sensitive information may be exposed.

Avoid placing credentials, access tokens, or other secrets in URLs. Referrer policies are supplementary protection, not a substitute for secure token handling.

# 🗁 Permissions-Policy

### 🖆 What Is Permissions-Policy?

Permissions Policy allows a website to control which browser features can be used by the document and its embedded frames.

Examples include:

* Camera access.
* Microphone access.
* Geolocation.
* Fullscreen.
* Payment functionality.
* USB access.
* Other browser-controlled capabilities.

### 🖆 Example Configuration

```http
Permissions-Policy:
  camera=(),
  microphone=(),
  geolocation=(),
  payment=()
```

An empty allowlist disables the specified feature for the document and its descendants, subject to browser implementation and feature support.

To allow a feature for the same origin:

```http
Permissions-Policy: geolocation=(self)
```

### 🖆 Restrict Features by Application Requirement

A video-conferencing application may require camera and microphone access, while a static documentation website may not.

Apply only the permissions necessary for the application's functionality.

Do not disable browser capabilities blindly if doing so breaks legitimate features.

# 🗁 Cross-Origin Resource Policy (CORP)

### 🖆 What Is CORP?

Cross-Origin Resource Policy is a response header that allows a resource owner to control whether a browser may load a resource in certain cross-origin contexts.

Header:

```http
Cross-Origin-Resource-Policy: same-origin
```

### 🖆 CORP Values

| Value | Meaning |
|---|---|
| `same-origin` | Restricts loading to the same origin |
| `same-site` | Allows same-site loading |
| `cross-origin` | Allows cross-origin loading |

CORP can help protect resources from certain cross-origin data exposure scenarios.

### 🖆 CORP vs CORS

These mechanisms serve different purposes.

| Mechanism | Primary purpose |
|---|---|
| CORS | Controls whether cross-origin JavaScript can access a response |
| CORP | Restricts certain cross-origin resource-loading contexts |

Neither mechanism replaces authentication or authorization.

# 🗁 Cross-Origin Opener Policy (COOP)

### 🖆 What Is COOP?

Cross-Origin Opener Policy controls whether a document shares its browsing-context group with cross-origin documents.

It can help isolate a page from potentially untrusted cross-origin windows.

Example:

```http
Cross-Origin-Opener-Policy: same-origin
```

### 🖆 Common Values

| Value | Meaning |
|---|---|
| `unsafe-none` | Default behavior |
| `same-origin-allow-popups` | Allows certain popup relationships while maintaining isolation rules |
| `same-origin` | Restricts sharing of the browsing-context group to same-origin documents |

COOP is particularly relevant when building applications that need stronger browsing-context isolation.

Test login flows, payment redirects, and popup-based authentication carefully because COOP can affect window relationships.

# 🗁 Cross-Origin Embedder Policy (COEP)

### 🖆 What Is COEP?

Cross-Origin Embedder Policy controls whether a document may load cross-origin resources without appropriate permission.

Example:

```http
Cross-Origin-Embedder-Policy: require-corp
```

Another supported policy value is:

```http
Cross-Origin-Embedder-Policy: credentialless
```

### 🖆 Cross-Origin Isolation

COOP and COEP can be used together to enable cross-origin isolation in supported browsers.

Example:

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Cross-origin isolation can enable certain powerful browser capabilities, but it also imposes requirements on embedded resources and third-party integrations.

Review all external scripts, images, fonts, workers, and frames before enabling it.

# 🗁 Cache-Control for Sensitive Responses

### 🖆 What Is Cache-Control?

`Cache-Control` defines how browsers and intermediary caches may store and reuse HTTP responses.

For sensitive application responses:

```http
Cache-Control: no-store
```

This instructs compliant caches not to store the response.

### 🖆 Important Cache Directives

| Directive | Purpose |
|---|---|
| `no-store` | Prevents storage of the response |
| `no-cache` | Requires validation before reuse |
| `private` | Restricts storage to private caches |
| `public` | Allows shared-cache storage under applicable conditions |
| `max-age` | Defines freshness lifetime |
| `must-revalidate` | Requires revalidation after a response becomes stale |

### 🖆 Protecting Sensitive Pages

For account pages, private documents, and authentication-related responses:

```http
Cache-Control: no-store
```

For less sensitive personalized content, an application may use:

```http
Cache-Control: private, max-age=60
```

The correct policy depends on the sensitivity of the response and the application's caching architecture.

# 🗁 Set-Cookie Security Attributes

### 🖆 Secure Cookie Attributes

The `Set-Cookie` response header can include attributes that strengthen session-cookie security.

Example:

```http
Set-Cookie: session=opaque-value; Path=/; HttpOnly; Secure; SameSite=Lax
```

Important attributes:

| Attribute | Purpose |
|---|---|
| `Secure` | Sends the cookie only over secure connections |
| `HttpOnly` | Prevents access through ordinary JavaScript cookie APIs |
| `SameSite` | Controls cross-site cookie sending behavior |
| `Path` | Restricts the URL path scope |
| `Domain` | Defines the domain scope |
| `Max-Age` | Defines cookie lifetime in seconds |
| `Expires` | Defines an expiration date |

### 🖆 SameSite Values

| Value | Behavior |
|---|---|
| `Strict` | Restricts cookies to same-site contexts |
| `Lax` | Allows cookies in certain cross-site top-level navigations |
| `None` | Allows cross-site sending, generally requiring `Secure` |

Example:

```http
Set-Cookie: session=opaque-value; Path=/; HttpOnly; Secure; SameSite=Strict
```

### 🖆 Cookie Prefixes

Browsers support cookie-name prefixes that impose additional requirements.

Common examples include:

* `__Secure-`
* `__Host-`

A `__Host-` cookie requires `Secure`, `Path=/`, and no `Domain` attribute in supporting browsers.

Example:

```http
Set-Cookie: __Host-session=opaque-value; Path=/; Secure; HttpOnly; SameSite=Lax
```

Cookie security attributes complement session management and CSRF protections. They do not replace server-side authorization.

# 🗁 Configuring Security Headers in Express.js

### 🖆 Using Helmet

Helmet is a popular Express.js middleware package that helps configure HTTP security headers.

Installation:

```bash
npm install helmet
```

Basic usage:

```javascript
const express = require("express");
const helmet = require("helmet");

const app = express();

app.use(helmet());

app.get("/", (req, res) => {
  res.send("Secure application");
});

app.listen(3000);
```

Helmet configures multiple security-related response headers.

Its defaults and available options can change between releases, so consult the documentation for the version installed in your application.

### 🖆 Custom Helmet Configuration

Example:

```javascript
const express = require("express");
const helmet = require("helmet");

const app = express();

app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        styleSrc: ["'self'"],
        imgSrc: ["'self'", "data:", "https://images.example.com"],
        fontSrc: ["'self'"],
        connectSrc: ["'self'", "https://api.example.com"],
        objectSrc: ["'none'"],
        baseUri: ["'self'"],
        frameAncestors: ["'none'"]
      }
    },

    referrerPolicy: {
      policy: "strict-origin-when-cross-origin"
    }
  })
);

app.get("/", (req, res) => {
  res.send("Security headers configured");
});

app.listen(3000);
```

The example assumes the application does not require inline scripts, inline styles, or other unlisted resource origins.

Adapt the policy to actual application requirements. Do not add permissive directives simply to suppress browser errors.

### 🖆 Environment-Specific Configuration

Security requirements may differ between development and production.

For example, a development environment may use a local API server, while production uses a dedicated HTTPS API origin.

Keep environment-specific origins in validated configuration:

```javascript
const config = {
  apiOrigin: process.env.API_ORIGIN,
  imageOrigin: process.env.IMAGE_ORIGIN
};

if (!config.apiOrigin || !config.imageOrigin) {
  throw new Error("Required security configuration is missing");
}
```

Use these trusted configuration values when constructing the CSP policy.

Do not derive security policies directly from arbitrary request headers.

### 🖆 Generate Nonces Per Response

A nonce-based CSP requires the same generated nonce in the response header and the authorized HTML elements.

Example middleware:

```javascript
const crypto = require("node:crypto");

function cspNonceMiddleware(req, res, next) {
  const nonce = crypto.randomBytes(16).toString("base64");

  res.locals.cspNonce = nonce;

  res.setHeader(
    "Content-Security-Policy",
    [
      "default-src 'self'",
      `script-src 'self' 'nonce-${nonce}'`,
      "object-src 'none'",
      "base-uri 'self'",
      "frame-ancestors 'none'"
    ].join("; ")
  );

  next();
}
```

Register this middleware before the route that renders the HTML.

The rendering template must use `res.locals.cspNonce` for every authorized inline script.

Avoid combining this example with another middleware that independently overwrites the CSP header.

### 🖆 Reverse Proxy Configuration

Security headers can also be configured at a reverse proxy or web server.

For example, Nginx can add headers:

```nginx
server {
    listen 443 ssl;
    server_name example.com;

    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header X-Frame-Options "DENY" always;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

HSTS can be configured at the HTTPS edge when the entire deployment is ready for it.

Avoid setting conflicting security headers at multiple layers. Verify the final response received by the browser.

# 🗁 Security Header Deployment Strategy

### 🖆 Start with an Inventory

Before implementing security headers, identify:

* Application origins.
* API origins.
* Third-party scripts.
* External images and fonts.
* Embedded payment or authentication providers.
* Required browser features.
* Cross-origin integrations.
* Public and private response types.

This inventory helps establish a policy that protects the application without breaking legitimate functionality.

### 🖆 Deploy CSP in Report-Only Mode

Start with a report-only policy.

Observe violations and determine whether they represent:

* Legitimate application resources.
* Incorrect configuration.
* Unnecessary third-party dependencies.
* Potential malicious activity.

Fix the underlying causes before moving to enforcement.

### 🖆 Enforce the Policy

After testing, deploy the enforced CSP.

Monitor browser errors and server-side reports.

Do not weaken the policy automatically whenever a violation appears. Determine whether the resource is actually required and whether it can be loaded more securely.

### 🖆 Validate Production Behavior

Test:

* Authentication and logout.
* Password reset flows.
* Payment integrations.
* File uploads and downloads.
* Embedded content.
* Single-page application navigation.
* API requests.
* Third-party integrations.
* Browser compatibility.

Security headers should be validated on the actual public-facing response, including responses generated by the reverse proxy, CDN, and application server.

# 🗁 Testing Security Headers

### 🖆 Inspect Response Headers with cURL

Use:

```bash
curl -I https://example.com
```

To inspect a complete GET response's headers:

```bash
curl -sS -D - -o /dev/null https://example.com
```

Review the output for:

* `Content-Security-Policy`
* `Strict-Transport-Security`
* `X-Content-Type-Options`
* `X-Frame-Options`
* `Referrer-Policy`
* `Permissions-Policy`
* `Cross-Origin-Resource-Policy`
* `Cross-Origin-Opener-Policy`
* `Cross-Origin-Embedder-Policy`
* `Cache-Control`

### 🖆 Inspect Headers in Browser Developer Tools

In browser developer tools:

1. Open the Network panel.
2. Reload the application.
3. Select the main document request.
4. Open the Response Headers section.
5. Review the security headers.
6. Check the Console for CSP violations.

Also inspect important API and file responses because security headers may differ across routes.

### 🖆 Automated Security Testing

Useful testing resources include:

* Mozilla Observatory.
* SecurityHeaders.com.
* Browser developer tools.
* OWASP ZAP.
* Burp Suite.
* Automated integration tests.

Automated scanners can identify missing or weak headers, but their findings should be interpreted in the context of the application's architecture.

### 🖆 Express Integration Test

Example using Jest and Supertest:

```javascript
const request = require("supertest");
const express = require("express");
const helmet = require("helmet");

const app = express();

app.use(helmet());

app.get("/", (req, res) => {
  res.send("Hello");
});

describe("Security headers", () => {
  test("includes X-Content-Type-Options", async () => {
    const response = await request(app).get("/");

    expect(
      response.headers["x-content-type-options"]
    ).toBe("nosniff");
  });

  test("includes Content-Security-Policy", async () => {
    const response = await request(app).get("/");

    expect(
      response.headers["content-security-policy"]
    ).toBeDefined();
  });
});
```

These tests verify the presence of selected headers. Add assertions for the actual policy values required by your application.

# 🗁 Common Security Header Mistakes

### 🖆 Using CSP as a Replacement for Secure Coding

CSP can reduce the impact of certain injection attacks, but it does not make unsafe application code secure.

Continue using:

* Context-aware output encoding.
* Safe DOM APIs.
* Input validation.
* Secure template rendering.
* Parameterized database queries.

### 🖆 Allowing Every External Resource

A policy such as:

```http
Content-Security-Policy: default-src *
```

provides broad permissions and weakens the intended security boundary.

Use narrowly defined trusted sources.

### 🖆 Enabling HSTS Without Checking Subdomains

`includeSubDomains` affects all subdomains covered by the policy.

A subdomain that does not support HTTPS may become inaccessible in browsers that enforce the policy.

Verify the entire domain architecture before enabling it.

### 🖆 Confusing frame-src and frame-ancestors

These directives solve different problems.

* `frame-src` controls frames loaded by the current document.
* `frame-ancestors` controls which documents can embed the current document.

Use the correct directive for the intended security requirement.

### 🖆 Treating CORS as an Authentication Mechanism

CORS controls browser access to cross-origin responses.

It does not authenticate users, authorize API operations, or prevent direct requests from non-browser clients.

Always enforce authentication and authorization on the server.

### 🖆 Setting Conflicting Headers

If the application, reverse proxy, and CDN each configure security headers, the browser may receive duplicate or conflicting values.

Establish a clear ownership model for security-header configuration and inspect the final response.

### 🖆 Forgetting Error Responses

Security headers should be consistently applied to relevant responses, including:

* 400 Bad Request.
* 401 Unauthorized.
* 403 Forbidden.
* 404 Not Found.
* 500 Internal Server Error.

Verify behavior across application and infrastructure-generated responses.

# 🗁 Security Header Reference

| Header | Primary security purpose |
|---|---|
| Content-Security-Policy | Restricts resource loading and script execution |
| Strict-Transport-Security | Enforces HTTPS for future browser requests |
| X-Content-Type-Options | Prevents MIME sniffing in supported contexts |
| X-Frame-Options | Restricts page framing |
| Referrer-Policy | Controls referrer information |
| Permissions-Policy | Restricts browser features |
| Cross-Origin-Resource-Policy | Controls certain cross-origin resource loads |
| Cross-Origin-Opener-Policy | Isolates browsing-context relationships |
| Cross-Origin-Embedder-Policy | Restricts cross-origin embedding |
| Cache-Control | Controls response caching |
| Set-Cookie attributes | Strengthen browser cookie handling |

# 🗁 Practical Exercises

### 🖆 Exercise: Configure Helmet

Create an Express application and:

* Install Helmet.
* Enable default Helmet protections.
* Configure a custom CSP.
* Add a Referrer Policy.
* Restrict framing.
* Verify response headers using cURL.

### 🖆 Exercise: Implement CSP Report-Only

Configure a report-only CSP.

Then:

* Load the application.
* Observe browser policy violations.
* Identify required third-party resources.
* Remove unnecessary dependencies.
* Prepare an enforced policy.

### 🖆 Exercise: Secure a Session Cookie

Configure a session cookie with:

* `HttpOnly`
* `Secure`
* `SameSite`
* An appropriate lifetime.
* A suitable `Path` and domain scope.

Test the behavior over HTTPS and across relevant authentication workflows.

### 🖆 Exercise: Build a Security Header Test Suite

Write integration tests that verify:

* CSP is present.
* HSTS is present on HTTPS responses.
* `X-Content-Type-Options` is set to `nosniff`.
* Framing restrictions are enforced.
* Referrer Policy matches the expected configuration.
* Sensitive responses have appropriate cache controls.

# 🗁 Key Takeaways

* HTTP security headers communicate browser security policies.
* CSP is a major defense-in-depth mechanism against certain XSS attacks.
* HSTS helps prevent insecure HTTP access after a browser learns the policy.
* `X-Content-Type-Options: nosniff` reduces MIME-type confusion risks.
* `frame-ancestors` and `X-Frame-Options` help protect against clickjacking.
* Referrer Policy reduces unintended URL information disclosure.
* Permissions Policy restricts access to browser capabilities.
* COOP, COEP, and CORP provide additional cross-origin isolation controls.
* Cookie attributes improve session-cookie security.
* Helmet simplifies security-header configuration in Express.js.
* Security headers must be tested against actual application behavior and deployment infrastructure.

**The central security principle:** Treat browser security headers as an additional enforcement layer. Configure restrictive policies based on real application requirements, validate them in production, and maintain secure application logic underneath them.
