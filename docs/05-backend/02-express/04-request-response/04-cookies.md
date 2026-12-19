# Express.js Cookies

Cookies are small pieces of data that a server asks a browser to store and send back with subsequent HTTP requests.

In Express.js, cookies are commonly used for session management, authentication, user preferences, shopping carts, and other features that require maintaining state between requests.

HTTP is fundamentally stateless. Each request is independent, so the server does not automatically remember previous requests from the same client.

Cookies provide one mechanism for maintaining information across multiple requests.

# 🗁 What Are Cookies?

A cookie is a small name-value pair stored by a web browser.

For example:

```http
Set-Cookie: theme=dark; Path=/; Max-Age=3600; HttpOnly; Secure; SameSite=Lax
```

This response header instructs the browser to store a cookie named `theme` with the value `dark`.

On a subsequent matching request, the browser may send the cookie back:

```http
Cookie: theme=dark
```

The server can then read the cookie and use its value.

# 🗁 How Cookies Work

Cookies typically follow this lifecycle:

```text
Browser
   |
   | HTTP Request
   v
Express Server
   |
   | Set-Cookie Response Header
   v
Browser Stores Cookie
   |
   | Subsequent HTTP Request
   | Cookie Request Header
   v
Express Server
   |
   v
Read and Process Cookie
```

The basic process:

* The browser sends an HTTP request.
* The server responds with a `Set-Cookie` header.
* The browser stores the cookie according to its attributes.
* On subsequent matching requests, the browser sends the cookie in the `Cookie` header.
* The server reads and processes the cookie.

Cookies are automatically managed by browsers when their attributes and request context permit.

# 🗁 Cookies vs Sessions

Cookies and sessions are related but different concepts.

| Cookies | Sessions |
| --- | --- |
| Stored by the browser | Usually stored on the server |
| Sent with matching requests | Identified through a session identifier |
| Can contain application data | Usually contain server-side state |
| Have browser-enforced size and scope limits | Can store more application state |
| Can be persistent or temporary | Lifetime depends on session configuration |

A common authentication design uses both:

* The server stores session data.
* The browser stores a session identifier in a cookie.
* The browser sends that identifier with subsequent requests.
* The server uses the identifier to retrieve the corresponding session.

A cookie is not automatically a session. Cookies are a browser storage and transport mechanism; sessions are an application-level state management mechanism.

# 🗁 Installing Cookie Parser

Express does not include built-in request cookie parsing.

The `cookie-parser` package parses incoming cookies and exposes them through `req.cookies`.

Install it:

```bash
npm install cookie-parser
```

Import and configure it:

```javascript
import express from "express";
import cookieParser from "cookie-parser";

const app = express();

app.use(cookieParser());
```

Register cookie-parser before routes that need to access parsed cookies.

# 🗁 Reading Cookies

After configuring `cookie-parser`, access incoming cookies through `req.cookies`.

```javascript
app.get("/profile", (req, res) => {
  const theme = req.cookies.theme;

  res.json({
    theme,
  });
});
```

If the browser sends:

```http
Cookie: theme=dark
```

The parsed result is:

```javascript
{
  theme: "dark"
}
```

You can also access multiple cookies:

```javascript
app.get("/preferences", (req, res) => {
  const {
    theme,
    language,
    currency,
  } = req.cookies;

  res.json({
    theme,
    language,
    currency,
  });
});
```

Cookie values are client-controlled input. Validate them before using them in application logic.

# 🗁 Setting Cookies

Express provides the `res.cookie()` method to send cookies to the browser.

```javascript
app.get("/set-cookie", (req, res) => {
  res.cookie("theme", "dark");

  res.send("Cookie created");
});
```

Express generates a `Set-Cookie` response header.

The browser processes this header and stores the cookie according to its attributes.

# 🗁 Setting Cookie Options

The `res.cookie()` method accepts an options object for controlling cookie behavior.

```javascript
app.get("/secure-cookie", (req, res) => {
  res.cookie("sessionId", "abc123", {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    maxAge: 60 * 60 * 1000,
    path: "/",
  });

  res.send("Cookie configured");
});
```

Common cookie options:

| Option | Description |
| --- | --- |
| `httpOnly` | Prevents browser JavaScript from accessing the cookie |
| `secure` | Sends the cookie only over secure connections |
| `sameSite` | Controls cross-site cookie sending behavior |
| `maxAge` | Defines cookie lifetime in milliseconds |
| `expires` | Defines an absolute expiration date |
| `path` | Restricts the URL paths where the cookie is sent |
| `domain` | Controls the cookie's domain scope |
| `signed` | Requests cookie signing when a signing secret is configured |
| `priority` | Specifies cookie priority where supported |
| `partitioned` | Requests partitioned cookie behavior where supported |

Choose cookie options according to the application's security and deployment requirements.

# 🗁 HttpOnly Cookies

The `httpOnly` option prevents browser JavaScript from accessing a cookie through APIs such as `document.cookie`.

```javascript
res.cookie("sessionId", "abc123", {
  httpOnly: true,
});
```

This helps reduce the risk of client-side scripts stealing cookies through certain cross-site scripting attacks.

However, HttpOnly does not prevent the browser from sending the cookie with matching HTTP requests.

It also does not eliminate the need for XSS prevention.

# 🗁 Secure Cookies

The `secure` option instructs the browser to send the cookie only over secure connections, normally HTTPS.

```javascript
res.cookie("sessionId", "abc123", {
  secure: true,
});
```

For production authentication cookies, HTTPS should be used throughout the application.

During local HTTP development, a secure cookie may not be sent by the browser. Configure development and production environments appropriately rather than weakening production settings.

# 🗁 SameSite Cookies

The `sameSite` option controls when browsers send cookies in cross-site request contexts.

Express supports the following common values:

**Strict**

```javascript
res.cookie("sessionId", "abc123", {
  sameSite: "strict",
});
```

The browser restricts sending the cookie in cross-site contexts.

**Lax**

```javascript
res.cookie("sessionId", "abc123", {
  sameSite: "lax",
});
```

The browser generally sends the cookie for same-site requests and certain top-level cross-site navigations using safe methods.

**None**

```javascript
res.cookie("sessionId", "abc123", {
  sameSite: "none",
  secure: true,
});
```

The cookie can be sent in cross-site contexts, subject to browser policies and other cookie restrictions.

`SameSite=None` requires `Secure` in modern browsers.

SameSite is useful as part of a CSRF defense strategy, but it should not automatically replace application-specific CSRF protection.

# 🗁 Cookie Expiration

Cookies can be configured as temporary or persistent.

**Using maxAge**

The `maxAge` option defines how long the cookie remains valid in milliseconds.

```javascript
res.cookie("theme", "dark", {
  maxAge: 60 * 60 * 1000,
});
```

This cookie has a lifetime of one hour.

**Using expires**

The `expires` option defines an absolute expiration date.

```javascript
res.cookie("theme", "dark", {
  expires: new Date(Date.now() + 60 * 60 * 1000),
});
```

A cookie without `Max-Age` or `Expires` is generally treated as a session cookie. Its actual lifetime depends on browser behavior.

When both are specified, `Max-Age` takes precedence in browsers that support it.

# 🗁 Cookie Path and Domain

The `path` and `domain` options control where browsers send cookies.

**Path**

```javascript
res.cookie("adminToken", "abc123", {
  path: "/admin",
});
```

The browser sends this cookie only for matching paths under `/admin`.

**Domain**

```javascript
res.cookie("theme", "dark", {
  domain: "example.com",
});
```

The cookie can be sent to the specified domain and applicable subdomains, subject to browser cookie rules.

When the domain is omitted, the cookie is generally host-only and is not automatically shared with subdomains.

Avoid setting a broader domain than the application needs.

# 🗁 Clearing Cookies

Express provides `res.clearCookie()` to instruct the browser to remove a cookie.

```javascript
app.post("/logout", (req, res) => {
  res.clearCookie("sessionId");

  res.json({
    message: "Logged out",
  });
});
```

For reliable removal, use matching cookie scope attributes, especially `path` and `domain`, where they were specified when the cookie was created.

Example:

```javascript
res.cookie("sessionId", "abc123", {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
});

res.clearCookie("sessionId", {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
});
```

Do not set `maxAge` or `expires` when calling `res.clearCookie()`.

# 🗁 Signed Cookies

Cookies are stored on the client, so users can inspect and modify ordinary cookie values.

Cookie signing allows the server to detect whether a cookie value has been modified.

Configure `cookie-parser` with a signing secret:

```javascript
import cookieParser from "cookie-parser";

app.use(
  cookieParser(process.env.COOKIE_SECRET)
);
```

Set a signed cookie:

```javascript
app.get("/set-signed-cookie", (req, res) => {
  res.cookie("userPreference", "dark", {
    signed: true,
    httpOnly: true,
  });

  res.send("Signed cookie created");
});
```

Read signed cookies:

```javascript
app.get("/signed-cookie", (req, res) => {
  const preference =
    req.signedCookies.userPreference;

  res.json({
    preference,
  });
});
```

If the signature is invalid, the parsed signed-cookie value is generally `false`.

If the cookie is missing, its value is `undefined`.

Cookie signing provides integrity verification, not encryption. The cookie value remains readable by the client unless separately protected.

Never use a signed cookie as a substitute for proper authentication or authorization.

# 🗁 Cookie Secret Management

Cookie signing depends on a secret key.

Never hardcode production secrets directly into application source code.

Use environment variables:

```env
COOKIE_SECRET=replace-with-a-strong-random-secret
```

Read the secret:

```javascript
const cookieSecret = process.env.COOKIE_SECRET;

if (!cookieSecret) {
  throw new Error("COOKIE_SECRET is required");
}

app.use(cookieParser(cookieSecret));
```

Use a strong, randomly generated secret and protect it through your deployment's secret-management system.

For key rotation, `cookie-parser` supports an array of secrets. The first secret is used for signing new cookies, while the remaining secrets can be used to verify cookies signed with older keys.

# 🗁 Session Cookies

A session cookie is commonly used to identify a user's server-side session.

A typical flow:

* A user successfully authenticates.
* The server creates a session.
* The server sends a session identifier in a cookie.
* The browser stores the cookie.
* The browser sends it with subsequent matching requests.
* The server retrieves the session and identifies the user.
* The session is destroyed or invalidated when the user logs out.

A session-based authentication system can use `express-session`.

Install it:

```bash
npm install express-session
```

Basic configuration:

```javascript
import session from "express-session";

app.use(
  session({
    name: "sessionId",
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      httpOnly: true,
      secure: true,
      sameSite: "lax",
      maxAge: 60 * 60 * 1000,
    },
  })
);
```

Example route:

```javascript
app.post("/login", (req, res) => {
  req.session.userId = 42;

  res.json({
    message: "Login successful",
  });
});
```

Access session data:

```javascript
app.get("/profile", (req, res) => {
  if (!req.session.userId) {
    return res.status(401).json({
      message: "Authentication required",
    });
  }

  res.json({
    userId: req.session.userId,
  });
});
```

Destroy a session:

```javascript
app.post("/logout", (req, res, next) => {
  req.session.destroy((error) => {
    if (error) {
      return next(error);
    }

    res.clearCookie("sessionId");

    res.json({
      message: "Logged out successfully",
    });
  });
});
```

The default `MemoryStore` used by `express-session` is intended for development and is not suitable for production. Production applications should use an appropriate persistent session store.

# 🗁 Cookie-Based Authentication

Cookies are commonly used to transport authentication credentials between a browser and a backend.

A typical architecture:

```text
Browser
   |
   | Login Credentials
   v
Express Authentication Route
   |
   v
Verify User Credentials
   |
   v
Create Session or Token
   |
   v
Set HttpOnly Cookie
   |
   v
Browser Stores Cookie
   |
   | Subsequent Request
   | Cookie Automatically Attached
   v
Authentication Middleware
   |
   v
Validate Session or Token
   |
   v
Protected Route
```

For example, a backend may issue an authentication cookie after successful login:

```javascript
res.cookie("accessToken", token, {
  httpOnly: true,
  secure: true,
  sameSite: "lax",
  path: "/",
  maxAge: 15 * 60 * 1000,
});
```

The authentication middleware can then read and validate the cookie.

```javascript
function authenticate(req, res, next) {
  const token = req.cookies.accessToken;

  if (!token) {
    return res.status(401).json({
      message: "Authentication required",
    });
  }

  // Verify the token before trusting its claims.

  next();
}
```

The example illustrates the cookie transport mechanism. Actual token verification must be implemented before granting access.

# 🗁 CSRF and Cookies

Cross-Site Request Forgery (CSRF) occurs when an attacker tricks an authenticated browser into sending an unwanted request to an application.

Cookies are automatically attached to matching requests by browsers, which makes cookie-based authentication relevant to CSRF protection.

Common defenses include:

* Appropriate `SameSite` cookie settings.
* CSRF tokens for state-changing operations.
* Origin and Referer validation where appropriate.
* Avoiding state-changing operations through `GET` requests.
* Restricting accepted content types and request formats.

CORS alone is not a complete CSRF defense.

For applications that require cross-site cookies, CSRF protection deserves particular attention because `SameSite=None` permits broader cross-site cookie sending.

# 🗁 Cross-Origin Cookies

When a frontend and backend use different origins, cookie behavior requires additional configuration.

For example:

```text
Frontend: https://app.example.com
Backend:  https://api.example.com
```

The backend must allow the frontend origin and credentials.

Install CORS:

```bash
npm install cors
```

Configure Express:

```javascript
import cors from "cors";

app.use(
  cors({
    origin: "https://app.example.com",
    credentials: true,
  })
);
```

The frontend must also include credentials in its request.

Using Fetch:

```javascript
fetch("https://api.example.com/profile", {
  method: "GET",
  credentials: "include",
});
```

Using Axios:

```javascript
axios.get(
  "https://api.example.com/profile",
  {
    withCredentials: true,
  }
);
```

For cross-site cookies, the cookie generally needs:

```javascript
res.cookie("sessionId", "abc123", {
  httpOnly: true,
  secure: true,
  sameSite: "none",
});
```

Important considerations:

* `Access-Control-Allow-Origin` must specify an explicit allowed origin when credentials are enabled.
* `Access-Control-Allow-Credentials: true` must be present.
* The frontend must enable credential inclusion.
* The cookie must have appropriate `SameSite` and `Secure` attributes.
* Browser third-party cookie restrictions may still prevent cookie storage or transmission.

Subdomains can be cross-origin while still being same-site, depending on their scheme and registrable domain. Origin and site are different browser security concepts.

# 🗁 Cookie Security Best Practices

Cookies used for authentication and sessions should be configured carefully.

**Use HttpOnly**

```javascript
httpOnly: true
```

Prevents JavaScript from directly reading the cookie.

**Use Secure**

```javascript
secure: true
```

Restricts transmission to secure connections.

**Use SameSite**

```javascript
sameSite: "lax"
```

Provides a useful baseline for many same-site applications.

**Use short expiration periods**

```javascript
maxAge: 15 * 60 * 1000
```

Use expiration periods appropriate to the application's security requirements.

**Use strong session identifiers**

Session identifiers should be generated securely and should not be predictable.

**Regenerate sessions after authentication**

Regenerating a session after login helps prevent session fixation.

**Invalidate sessions during logout**

Destroy the server-side session and clear the corresponding browser cookie.

**Avoid storing sensitive data directly in cookies**

Cookies are client-side storage. Do not store passwords, private keys, or unnecessary personal information in them.

**Use appropriate domain and path restrictions**

Avoid unnecessarily broad cookie scope.

**Protect signing secrets**

Keep signing secrets outside source control and rotate them when necessary.

# 🗁 Complete Example

The following example combines cookie-parser, secure cookie configuration, and basic preference management.

```javascript
import express from "express";
import cookieParser from "cookie-parser";

const app = express();

app.use(cookieParser());

app.get("/preferences", (req, res) => {
  const theme = req.cookies.theme ?? "light";

  res.json({
    theme,
  });
});

app.post("/preferences/theme", (req, res) => {
  const theme = req.query.theme;

  if (!["light", "dark"].includes(theme)) {
    return res.status(400).json({
      message: "Invalid theme",
    });
  }

  res.cookie("theme", theme, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    maxAge: 30 * 24 * 60 * 60 * 1000,
    path: "/",
  });

  res.json({
    message: "Theme preference saved",
    theme,
  });
});

app.delete("/preferences/theme", (req, res) => {
  res.clearCookie("theme", {
    path: "/",
  });

  res.json({
    message: "Theme preference cleared",
  });
});

app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
```

This example demonstrates:

* Parsing incoming cookies.
* Reading a cookie.
* Validating user input.
* Setting a cookie with security attributes.
* Clearing a cookie.
* Returning JSON responses.

For production, configure HTTPS and cookie options according to the deployment environment. Also, use an appropriate request body for state-changing operations rather than relying on query parameters.

# 🗁 Common Mistakes

* Assuming Express automatically parses incoming cookies.
* Forgetting to register `cookie-parser` before routes that access `req.cookies`.
* Storing passwords or sensitive credentials directly in cookies.
* Using ordinary cookies for authentication without integrity protection.
* Assuming signed cookies are encrypted.
* Forgetting `Secure` when deploying authentication cookies over HTTPS.
* Using `SameSite=None` without `Secure`.
* Clearing cookies with mismatched domain or path attributes.
* Using the default in-memory session store in production.
* Assuming CORS alone prevents CSRF.
* Trusting cookie values without validation.
* Using weak or hardcoded cookie signing secrets.

# 🗁 Key Takeaways

* Cookies allow browsers to store and send data across HTTP requests.
* Servers create cookies through the `Set-Cookie` response header.
* Browsers send matching cookies through the `Cookie` request header.
* `res.cookie()` creates cookies.
* `req.cookies` reads parsed cookies when `cookie-parser` is configured.
* `res.clearCookie()` instructs the browser to remove a cookie.
* `HttpOnly`, `Secure`, and `SameSite` are important cookie attributes.
* Signed cookies provide integrity verification, not encryption.
* Sessions commonly use cookies to transport session identifiers.
* Cookie-based authentication requires appropriate CSRF protection.

Cookies are an important part of state management and authentication in web applications. The next topic explores how Express sends files to clients using file responses.
