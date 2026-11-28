# Cookie Security

Cookies are small pieces of data that web browsers store and send to servers through HTTP requests.

Backend applications commonly use cookies to maintain authentication sessions, store non-sensitive preferences, and support browser-based application functionality.

Because browsers automatically attach applicable cookies to requests, cookie configuration has important security implications.

A poorly configured cookie can expose authentication credentials, enable session hijacking, increase cross-site request forgery (CSRF) risks, or allow unintended access across application boundaries.

Cookie security focuses on controlling how cookies are created, stored, transmitted, accessed, and expired.

# 🗁 Understanding HTTP Cookies

A server creates a cookie by sending the `Set-Cookie` HTTP response header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

The browser stores the cookie according to its attributes.

For subsequent matching requests, the browser sends the cookie through the `Cookie` request header.

```http
GET /profile HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

The server reads the cookie and uses its value to identify the associated session.

The browser does not automatically understand the application's authorization rules. It only manages cookie storage and transmission according to cookie attributes.

# 🗁 Cookie Lifecycle

A cookie generally follows this lifecycle:

```text
Server Creates Cookie
        |
        | Set-Cookie Header
        v
Browser Receives Cookie
        |
        v
Browser Stores Cookie
        |
        v
Matching HTTP Request
        |
        | Cookie Header
        v
Server Receives Cookie
        |
        v
Application Validates Cookie
        |
        v
Cookie Expires or Is Removed
```

The server determines the cookie's purpose and validates any security-sensitive value it contains.

A cookie is not automatically trustworthy merely because it came from a browser.

# 🗁 Session Cookies vs Persistent Cookies

Cookies can be divided into session cookies and persistent cookies.

**Session Cookies**

Session cookies generally do not include an explicit `Expires` or `Max-Age` attribute.

The browser normally removes them when its relevant session ends, although browser session restoration can preserve them in some circumstances.

Example:

```http
Set-Cookie: session_id=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

**Persistent Cookies**

Persistent cookies include an expiration time or maximum age.

Example:

```http
Set-Cookie: theme=dark; Max-Age=604800; Path=/
```

This cookie can remain stored for up to seven days, subject to browser behavior and other applicable rules.

| Feature | Session Cookie | Persistent Cookie |
| --- | --- | --- |
| Explicit lifetime | Usually absent | Configured |
| Expiration | Browser session lifecycle | `Expires` or `Max-Age` |
| Common use | Authentication session | Preferences and remembered settings |
| Storage lifetime | Usually temporary | Until expiration or removal |

For sensitive authentication, choose a deliberate session lifetime rather than assuming that browser session termination alone provides sufficient protection.

# 🗁 Cookie Attributes

Cookie attributes control browser behavior.

The most important security-related attributes are:

* `Secure`
* `HttpOnly`
* `SameSite`
* `Domain`
* `Path`
* `Max-Age`
* `Expires`
* `Partitioned`

Each attribute serves a different purpose.

# 🗁 Secure Attribute

The `Secure` attribute instructs the browser to send the cookie only over secure connections, normally HTTPS.

Example:

```http
Set-Cookie: session_id=abc123; Secure
```

Without this attribute, a cookie may be transmitted over an unencrypted HTTP connection when the request otherwise matches its scope.

An attacker able to observe unencrypted network traffic may capture the cookie and attempt to reuse it.

Recommended:

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly
```

Use HTTPS throughout the authenticated application.

The `Secure` attribute is an important protection, but it does not replace HTTPS or other transport security controls.

# 🗁 HttpOnly Attribute

The `HttpOnly` attribute prevents browser JavaScript from accessing a cookie through APIs such as `document.cookie`.

Example:

```http
Set-Cookie: session_id=abc123; HttpOnly
```

Without `HttpOnly`, JavaScript running in the page can generally read cookies that are accessible to that page.

For example:

```javascript
console.log(document.cookie);
```

An injected script may attempt to extract an authentication cookie and send it to an attacker-controlled server.

Using `HttpOnly` reduces this cookie-theft risk.

However, it does not prevent injected JavaScript from making authenticated requests through the victim's browser.

Therefore, XSS prevention remains necessary.

# 🗁 SameSite Attribute

The `SameSite` attribute controls whether a cookie is sent with requests initiated from other sites.

It is particularly important for reducing cross-site request forgery risks.

There are three commonly used values:

**Strict**

```http
Set-Cookie: session_id=abc123; SameSite=Strict
```

The browser restricts the cookie to same-site request contexts.

This offers strong cross-site request restrictions, but may affect user navigation from external websites.

**Lax**

```http
Set-Cookie: session_id=abc123; SameSite=Lax
```

The browser generally sends the cookie in same-site contexts and permits certain cross-site top-level navigations using safe HTTP methods.

This is a common choice for browser-based session authentication.

**None**

```http
Set-Cookie: session_id=abc123; SameSite=None; Secure
```

This allows the cookie in cross-site contexts, subject to browser privacy controls and other cookie policies.

`SameSite=None` requires `Secure` in modern browsers.

It is commonly needed for certain cross-site embedded applications or authentication integrations.

| SameSite | Cross-Site Cookie Behavior | Common Use |
| --- | --- | --- |
| `Strict` | Most cross-site requests do not include the cookie | Highly restrictive session contexts |
| `Lax` | Allows certain top-level safe navigations | General browser authentication |
| `None` | Allows cross-site cookie use when permitted by browser policy | Cross-site integrations |

`SameSite` behavior is defined around site boundaries, which are not identical to origin boundaries.

A site and an origin are different concepts. Two subdomains may be different origins while still belonging to the same site.

# 🗁 Domain Attribute

The `Domain` attribute determines which hosts can receive a cookie.

Example:

```http
Set-Cookie: session_id=abc123; Domain=example.com
```

This makes the cookie available to the specified domain and its applicable subdomains.

For example:

```text
example.com
api.example.com
admin.example.com
```

A cookie configured for `example.com` may be sent to matching subdomains.

Without the `Domain` attribute, the cookie is host-only and is sent only to the host that created it.

Example:

```http
Set-Cookie: session_id=abc123; Path=/; Secure; HttpOnly
```

Host-only cookies are generally preferable for sensitive authentication because they reduce unnecessary exposure across subdomains.

Avoid setting a broad parent domain unless cross-subdomain cookie sharing is an explicit requirement.

# 🗁 Path Attribute

The `Path` attribute controls which request paths receive a cookie.

Example:

```http
Set-Cookie: admin_session=abc123; Path=/admin
```

The browser sends the cookie to matching paths under `/admin`.

Another example:

```http
Set-Cookie: session_id=abc123; Path=/
```

This makes the cookie available throughout the host's application paths.

Cookie path restrictions are not a reliable security boundary between mutually untrusted applications on the same host.

For authentication cookies, `Path=/` is common and is also required for cookies using the `__Host-` prefix.

# 🗁 Max-Age Attribute

The `Max-Age` attribute specifies how long a cookie remains valid, in seconds.

Example:

```http
Set-Cookie: remember_me=abc123; Max-Age=604800
```

This sets a lifetime of seven days.

Calculation:

```text
7 days × 24 hours × 60 minutes × 60 seconds

= 604800 seconds
```

A negative or zero `Max-Age` causes the browser to expire or remove the cookie.

Example:

```http
Set-Cookie: session_id=; Max-Age=0; Path=/
```

Cookie expiration does not automatically invalidate server-side authentication state. The server must enforce session expiration and revocation independently.

# 🗁 Expires Attribute

The `Expires` attribute defines an absolute expiration date.

Example:

```http
Set-Cookie: remember_me=abc123; Expires=Mon, 30 Nov 2026 12:00:00 GMT
```

When both `Max-Age` and `Expires` are present, `Max-Age` takes precedence in modern browser behavior.

For most application cookies, `Max-Age` is convenient because it expresses a relative lifetime.

# 🗁 Cookie Prefixes

Cookie prefixes provide additional browser-enforced restrictions.

Two useful prefixes are:

* `__Secure-`
* `__Host-`

**__Secure-**

Cookies using this prefix must be set from a secure context and include the `Secure` attribute.

Example:

```http
Set-Cookie: __Secure-session=abc123; Secure; Path=/
```

**__Host-**

Cookies using this prefix have stricter requirements:

* Must include `Secure`.
* Must include `Path=/`.
* Must not include `Domain`.

Example:

```http
Set-Cookie: __Host-session=abc123; Secure; HttpOnly; Path=/; SameSite=Lax
```

This makes `__Host-` particularly useful for sensitive host-specific session cookies.

# 🗁 Partitioned Cookies

The `Partitioned` attribute supports partitioned cookie storage, commonly associated with the CHIPS (Cookies Having Independent Partitioned State) mechanism.

Example:

```http
Set-Cookie: widget_session=abc123; Secure; SameSite=None; Partitioned
```

Partitioned cookies allow certain cross-site embedded contexts to maintain cookie state partitioned by the top-level site.

This helps reduce cross-site tracking compared with unrestricted third-party cookie sharing.

Browser support and third-party cookie policies vary, so verify compatibility for the application's target browsers.

Partitioned cookies are not a replacement for authentication authorization checks or CSRF protections.

# 🗁 Secure Authentication Cookie Configuration

A sensitive session cookie should generally use:

```http
Set-Cookie: __Host-session=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

This configuration provides:

* Host-only cookie scope.
* HTTPS-only transmission.
* No JavaScript access through `document.cookie`.
* Restrictions on cross-site request transmission.
* A host-bound cookie prefix.

For a persistent cookie, a deliberate lifetime can be added:

```http
Set-Cookie: __Host-session=abc123; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=1800
```

This gives the cookie a maximum age of 30 minutes.

The server must still validate the session's expiration and authentication status.

# 🗁 Setting Cookies in Express

Express provides `res.cookie()` to set cookies.

Example:

```javascript
app.get("/set-cookie", (req, res) => {
  res.cookie("theme", "dark", {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    maxAge: 7 * 24 * 60 * 60 * 1000,
    path: "/"
  });

  res.json({
    message: "Cookie created"
  });
});
```

The `maxAge` option in Express is specified in milliseconds.

This example sets a seven-day cookie.

For a sensitive authentication cookie, consider a host-prefixed name:

```javascript
app.post("/login", async (req, res) => {
  const user = await authenticateUser(
    req.body.email,
    req.body.password
  );

  if (!user) {
    return res.status(401).json({
      message: "Invalid credentials"
    });
  }

  const sessionId = await createServerSession(user.id);

  res.cookie("__Host-session", sessionId, {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: "/"
  });

  res.json({
    message: "Login successful"
  });
});
```

This example assumes `createServerSession()` securely creates and stores a server-side session.

Do not expose the session identifier in the response body.

# 🗁 Reading Cookies in Express

Express does not parse cookies automatically.

Install the cookie parser:

```bash
npm install cookie-parser
```

Configure it:

```javascript
import cookieParser from "cookie-parser";

app.use(cookieParser());
```

Read a cookie:

```javascript
app.get("/profile", (req, res) => {
  const sessionId = req.cookies["__Host-session"];

  if (!sessionId) {
    return res.status(401).json({
      message: "Authentication required"
    });
  }

  res.json({
    message: "Session cookie received"
  });
});
```

Receiving a cookie does not establish that the session is valid.

The application must retrieve and validate the corresponding server-side session.

# 🗁 Clearing Cookies in Express

Express provides `res.clearCookie()`.

Example:

```javascript
app.post("/logout", async (req, res) => {
  const sessionId = req.cookies["__Host-session"];

  if (sessionId) {
    await revokeServerSession(sessionId);
  }

  res.clearCookie("__Host-session", {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: "/"
  });

  res.status(204).end();
});
```

For reliable cookie removal:

* Use the same cookie name.
* Match the original `Path`.
* Match the original `Domain` configuration, if one was used.
* Ensure the server-side session is invalidated separately.

Do not include a `Domain` attribute when clearing a `__Host-` cookie.

# 🗁 Signed Cookies

A signed cookie allows an application to detect whether its contents have been modified.

Express can sign cookies when using `cookie-parser` with a secret.

Example:

```javascript
app.use(
  cookieParser(process.env.COOKIE_SECRET)
);

app.get("/set-preference", (req, res) => {
  res.cookie("preference", "dark", {
    signed: true,
    httpOnly: true,
    secure: true,
    sameSite: "lax"
  });

  res.end();
});
```

Read the signed cookie:

```javascript
app.get("/preference", (req, res) => {
  const preference = req.signedCookies.preference;

  if (preference === undefined) {
    return res.status(400).json({
      message: "Invalid or missing cookie"
    });
  }

  res.json({
    preference
  });
});
```

A signature protects integrity, not confidentiality.

A signed cookie can still be readable by the browser user unless it is otherwise encrypted.

Do not place passwords, private keys, access tokens, or sensitive personal information in ordinary signed cookies.

# 🗁 Encrypted Cookies

Encryption protects cookie contents from being read by parties that do not possess the decryption key.

An encrypted cookie typically combines:

* Encryption.
* Integrity and authenticity protection.
* Secure key management.
* Appropriate expiration and rotation.

Authenticated encryption, such as AES-GCM, is preferable to designing a custom encryption-and-integrity scheme.

However, encrypted cookies introduce additional complexity:

* Key rotation.
* Nonce or initialization-vector management.
* Payload size.
* Replay protection.
* Expiration enforcement.
* Cross-instance key consistency.

For ordinary server-side authentication sessions, a random opaque session identifier is often simpler and easier to revoke.

# 🗁 Cookie Security and CSRF

Cookies are automatically attached by browsers when request and cookie rules match.

This behavior creates an important security consideration.

An attacker may attempt to cause a victim's browser to send an authenticated request to a legitimate application.

Example:

```text
Victim is authenticated at:
https://bank.example.com

Victim opens:
https://attacker.example

Attacker page submits:
POST https://bank.example.com/transfer
```

If the browser attaches the authentication cookie and the application does not validate the request's legitimacy, an unauthorized operation may occur.

Useful protections include:

* Appropriate `SameSite` settings.
* CSRF tokens.
* Origin validation.
* Referer validation where appropriate.
* Requiring appropriate HTTP methods for state-changing operations.
* Rejecting unexpected cross-origin requests.

CORS and CSRF protection solve different problems. CORS controls browser access to cross-origin responses; it does not independently prevent CSRF.

The dedicated CSRF document covers these mechanisms in detail.

# 🗁 Third-Party Cookies

Third-party cookies are cookies associated with a site other than the top-level site currently being visited.

Example:

```text
Top-Level Website:
https://shop.example

Embedded Resource:
https://analytics.example
```

The embedded resource may attempt to use cookies associated with its own domain.

Third-party cookie behavior is increasingly restricted by browser privacy policies.

Applications should avoid depending on unrestricted third-party cookies for essential authentication flows.

Where cross-site functionality is necessary, consider:

* First-party authentication architecture.
* Appropriate redirects and authorization flows.
* Partitioned cookies where supported.
* Short-lived tokens exchanged through trusted backend services.
* Browser compatibility testing.

Do not weaken cookie security attributes simply to make a cross-site integration work.

# 🗁 Cookie Scope and Subdomain Security

Cookie scope becomes particularly important when an application uses multiple subdomains.

Example:

```text
example.com
api.example.com
admin.example.com
app.example.com
```

A cookie configured with:

```http
Domain=example.com
```

may be sent to multiple subdomains.

This can expose authentication data to more application components than necessary.

For sensitive authentication cookies, host-only cookies are generally preferable.

Use separate cookies when independent applications need separate authentication boundaries.

Avoid sharing a single authentication cookie across every subdomain unless the architecture explicitly requires it and all participating subdomains are equally trusted.

# 🗁 Cookie Size and Performance

Cookies are included in matching HTTP requests.

Large cookies therefore increase request-header size and network overhead.

For example:

```http
Cookie: session_id=abc123; preferences=dark; tracking_id=xyz789
```

As the number and size of cookies increase, more data is transmitted with requests.

Recommended practices:

* Keep authentication cookies small.
* Store only opaque session identifiers when possible.
* Avoid placing large user profiles in cookies.
* Avoid unnecessary cookie duplication.
* Use server-side storage for complex session state.
* Remove obsolete cookies.

Browser cookie limits vary, so avoid designing an application around a particular browser's maximum storage capacity.

# 🗁 Cookie Security with Reverse Proxies

Production applications frequently terminate TLS at a reverse proxy.

Example:

```text
Browser
   |
   | HTTPS
   v
Reverse Proxy
   |
   | Internal HTTP
   v
Express Application
```

The backend may receive an HTTP connection from the proxy even though the original client connection used HTTPS.

This can affect secure-cookie behavior.

Express supports proxy trust configuration:

```javascript
app.set("trust proxy", 1);
```

The value `1` is appropriate only when the application is behind exactly one trusted proxy hop.

Configure the correct trusted proxy topology rather than blindly trusting all forwarded headers.

An overly permissive proxy configuration may allow clients to spoof forwarded connection information.

# 🗁 Cookie Security Best Practices

* Use HTTPS across the application.
* Set `Secure` for authentication cookies.
* Set `HttpOnly` for session identifiers.
* Configure `SameSite` deliberately.
* Prefer host-only cookies for sensitive authentication.
* Consider `__Host-` prefixed session cookies.
* Use appropriate cookie expiration limits.
* Keep cookie payloads small.
* Avoid storing sensitive information in client-readable cookies.
* Validate signed or encrypted cookie data before trusting it.
* Invalidate server-side sessions during logout.
* Match cookie scope when removing cookies.
* Implement CSRF defenses for cookie-authenticated state-changing requests.
* Protect the application against XSS.
* Review cookie behavior across subdomains.
* Test reverse-proxy and HTTPS configurations.
* Monitor browser compatibility when using advanced cookie attributes.

# 🗁 Common Cookie Security Mistakes

| Mistake | Security Impact | Better Approach |
| --- | --- | --- |
| Missing `Secure` | Cookie may travel over HTTP | Require HTTPS and `Secure` |
| Missing `HttpOnly` | JavaScript can read the cookie | Use `HttpOnly` for session identifiers |
| Missing `SameSite` strategy | Unintended cross-site cookie transmission | Configure an explicit policy |
| Broad `Domain` scope | Unnecessary subdomain exposure | Prefer host-only cookies |
| Long-lived authentication cookies | Increased exposure window | Apply appropriate expiration |
| Storing sensitive data in cookies | Information exposure | Store opaque identifiers or protected minimal data |
| Assuming signed cookies are encrypted | Cookie contents remain readable | Use encryption when confidentiality is required |
| Clearing cookies without revoking sessions | Existing session may remain valid | Revoke server-side state |
| Using cookie paths as security boundaries | Other same-host applications may still present risks | Use separate hosts and proper authorization boundaries |
| Relying only on `SameSite` for CSRF | Some request scenarios remain unprotected | Implement an appropriate CSRF strategy |
| Trusting all reverse-proxy headers | Client-controlled header spoofing | Configure trusted proxies correctly |

# 🗁 Key Takeaways

* Cookies allow browsers to store and transmit application state through HTTP.
* `Set-Cookie` creates cookies, while the `Cookie` request header sends them to servers.
* Session cookies and persistent cookies have different lifetime behavior.
* `Secure` restricts cookie transmission to secure connections.
* `HttpOnly` prevents JavaScript from directly reading a cookie.
* `SameSite` controls cookie behavior in cross-site contexts.
* `Domain` and `Path` determine cookie scope.
* `Max-Age` and `Expires` control cookie expiration.
* `__Host-` and `__Secure-` prefixes provide additional browser-enforced restrictions.
* Signed cookies protect integrity, not confidentiality.
* Encrypted cookies protect confidentiality when correctly implemented.
* Cookie-authenticated applications need appropriate CSRF protection.
* Host-only cookies reduce unnecessary subdomain exposure.
* Server-side session revocation remains necessary even when browser cookies are cleared.
* Secure cookie configuration is an important part of a broader authentication security architecture.
