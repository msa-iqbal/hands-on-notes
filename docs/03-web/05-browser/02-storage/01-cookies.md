# Cookies

Cookies are small pieces of data that websites store in a user's browser.

They allow websites to maintain information across HTTP requests, even though HTTP itself is fundamentally stateless.

Cookies are commonly used for:

* User authentication.
* Session management.
* User preferences.
* Shopping cart persistence.
* Personalization.
* Analytics and tracking.
* Security-related mechanisms.

A cookie is generally associated with a domain and a set of attributes that determine when and how the browser sends it to a server.

# 🗁 How Cookies Work

When a browser sends an HTTP request, it may include cookies associated with the destination URL.

A server can create or update cookies using the `Set-Cookie` response header.

Example server response:

```http
HTTP/1.1 200 OK
Set-Cookie: sessionId=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

The browser stores the cookie according to its attributes.

On a subsequent matching request, the browser may send the cookie using the `Cookie` request header.

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: sessionId=abc123
```

The server can use the cookie value to identify the user's session.

# 🗁 Cookie Structure

A cookie contains a name and value, along with optional attributes.

Example:

```http
Set-Cookie: username=alice; Path=/; Max-Age=3600; Secure; HttpOnly; SameSite=Lax
```

| Component | Description |
| --- | --- |
| Name | Cookie identifier |
| Value | Stored cookie data |
| Path | URL path scope |
| Domain | Domain scope, when specified |
| Max-Age | Lifetime in seconds |
| Expires | Absolute expiration date |
| Secure | Restricts transmission to secure connections |
| HttpOnly | Prevents access through JavaScript cookie APIs |
| SameSite | Controls cross-site sending behavior |
| Partitioned | Enables partitioned cookie storage where supported |

# 🗁 Creating Cookies with JavaScript

JavaScript can create cookies using `document.cookie`.

Example:

```javascript
document.cookie = "username=alice; Max-Age=3600; Path=/";
```

This creates a cookie named `username` with a lifetime of one hour.

Multiple cookies can be created independently:

```javascript
document.cookie = "theme=dark; Path=/; Max-Age=86400";

document.cookie = "language=en; Path=/; Max-Age=86400";
```

Read accessible cookies:

```javascript
console.log(document.cookie);
```

The result contains accessible cookie name-value pairs.

JavaScript cannot read cookies marked with the `HttpOnly` attribute.

# 🗁 Reading Cookies

The `document.cookie` property returns cookies accessible to the current document.

Example:

```javascript
function getCookie(name) {
  const cookies = document.cookie.split("; ");

  const cookie = cookies.find((item) => {
    return item.startsWith(`${name}=`);
  });

  return cookie
    ? decodeURIComponent(cookie.substring(name.length + 1))
    : null;
}

console.log(getCookie("username"));
```

Cookie values may require URL encoding and decoding when they contain special characters.

# 🗁 Updating Cookies

To update a cookie, assign a new value using the same cookie name and matching scope.

Example:

```javascript
document.cookie = "theme=light; Path=/; Max-Age=86400";
```

If a cookie with the same name, domain, and path already exists, the browser replaces its value and applicable attributes.

Cookies with the same name can coexist when their domain or path scopes differ.

# 🗁 Deleting Cookies

To delete a cookie, set its expiration time in the past or use a non-positive `Max-Age`.

Example:

```javascript
document.cookie = "username=; Max-Age=0; Path=/";
```

The deletion must target the matching cookie scope.

If the original cookie was created with a specific Domain attribute, deletion generally needs to use that same domain scope.

# 🗁 Cookie Expiration

Cookies can be persistent or session-based.

**Persistent Cookies**

Persistent cookies remain stored until their expiration time or until they are removed.

Example:

```http
Set-Cookie: theme=dark; Max-Age=2592000; Path=/
```

This cookie is configured to expire after 30 days.

**Session Cookies**

Session cookies do not specify `Expires` or `Max-Age`.

Their lifetime is generally associated with the browser session, although browsers may restore session cookies when restoring a previous session.

# 🗁 Domain Attribute

The `Domain` attribute determines which hosts can receive a cookie.

Example:

```http
Set-Cookie: sessionId=abc123; Domain=example.com; Path=/
```

This cookie can be sent to eligible subdomains of `example.com`, subject to other cookie restrictions.

Without a `Domain` attribute, the cookie is host-only and is sent only to the host that created it.

For example:

* A host-only cookie created by `app.example.com` is not sent to `api.example.com`.
* A cookie scoped to `example.com` can be sent to eligible subdomains.

A cookie cannot be scoped to an unrelated domain.

# 🗁 Path Attribute

The `Path` attribute restricts the URL paths for which a cookie is eligible.

Example:

```http
Set-Cookie: adminToken=xyz789; Path=/admin
```

The cookie is eligible for requests whose paths match `/admin` under cookie path-matching rules.

Common examples:

| Path | Typical Scope |
| --- | --- |
| `/` | Entire website |
| `/admin` | Admin-related paths |
| `/dashboard` | Dashboard-related paths |
| `/api` | API-related paths |

The `Path` attribute is not a security boundary and should not be used as an access-control mechanism.

# 🗁 Secure Attribute

The `Secure` attribute restricts cookie transmission to secure connections, generally HTTPS.

Example:

```http
Set-Cookie: sessionId=abc123; Secure
```

This helps prevent cookies from being sent over ordinary insecure HTTP connections.

For production authentication cookies, the `Secure` attribute should generally be enabled.

# 🗁 HttpOnly Attribute

The `HttpOnly` attribute prevents JavaScript from accessing a cookie through APIs such as `document.cookie`.

Example:

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure
```

This reduces the risk of session-cookie theft through certain cross-site scripting attacks.

However, `HttpOnly` does not prevent the browser from sending the cookie with eligible HTTP requests.

It also does not prevent all consequences of XSS, because malicious JavaScript may still perform authenticated actions through the user's browser.

# 🗁 SameSite Attribute

The `SameSite` attribute controls whether a cookie is included in cross-site requests.

It helps protect websites against certain Cross-Site Request Forgery (CSRF) attacks.

Common values include:

| Value | Behavior |
| --- | --- |
| `Strict` | Restricts sending cookies in cross-site contexts |
| `Lax` | Allows cookies in certain cross-site top-level navigations |
| `None` | Allows cross-site cookie usage, subject to browser policies |

**SameSite=Strict**

```http
Set-Cookie: sessionId=abc123; SameSite=Strict; Secure
```

The cookie is restricted to same-site contexts.

**SameSite=Lax**

```http
Set-Cookie: sessionId=abc123; SameSite=Lax; Secure
```

The cookie is generally sent in same-site requests and certain cross-site top-level navigations using safe methods.

**SameSite=None**

```http
Set-Cookie: sessionId=abc123; SameSite=None; Secure
```

The cookie can be sent in cross-site contexts when browser policies permit it.

Cookies using `SameSite=None` must also use `Secure` in modern browser implementations.

Browser privacy settings and third-party cookie restrictions may impose additional limitations.

# 🗁 First-Party and Third-Party Cookies

Cookie classification depends on the relationship between the website initiating the request and the site associated with the cookie.

**First-Party Cookies**

These are associated with the site the user is currently visiting.

Common uses include:

* Authentication.
* Session management.
* Language preferences.
* Shopping cart information.

**Third-Party Cookies**

These are associated with a different site from the top-level site the user is visiting.

They have historically been used for:

* Cross-site advertising.
* Tracking.
* Embedded services.
* Cross-site analytics.

Modern browsers increasingly restrict third-party cookie access through privacy features and browser policies.

The `SameSite` attribute, cookie partitioning, and browser-specific privacy controls influence cookie behavior.

# 🗁 Partitioned Cookies

Partitioned cookies are stored separately for different top-level sites.

They are designed to reduce cross-site tracking while allowing certain embedded services to maintain state.

The `Partitioned` attribute enables this behavior where supported.

Example:

```http
Set-Cookie: widgetSession=abc123; Secure; SameSite=None; Partitioned
```

Partitioned cookies are associated with a storage partition rather than being shared freely across different top-level sites.

# 🗁 Cookie Prefixes

Browsers support cookie-name prefixes that impose additional requirements on cookie configuration.

Common prefixes include:

**`__Secure-`**

Requires the cookie to be set from a secure origin and include the `Secure` attribute.

```http
Set-Cookie: __Secure-session=abc123; Secure; Path=/
```

**`__Host-`**

Requires:

* A secure origin.
* The `Secure` attribute.
* `Path=/`.
* No `Domain` attribute.

```http
Set-Cookie: __Host-session=abc123; Secure; Path=/; HttpOnly
```

These prefixes help enforce stronger cookie configuration rules in supporting browsers.

# 🗁 Cookie Size and Limits

Cookies have practical size and quantity limits imposed by browsers.

Common considerations include:

* Individual cookie size.
* Number of cookies per domain.
* Total cookie storage.
* Request-header size.
* Browser-specific implementation limits.

Large cookies increase HTTP request overhead because matching cookies may be sent with multiple requests.

Best practices include:

* Store only necessary information.
* Avoid storing large JSON objects.
* Use server-side sessions for substantial session data.
* Remove expired and unnecessary cookies.
* Keep cookie names and values compact.

# 🗁 Cookies and Authentication

Cookies are widely used for session-based authentication.

A typical authentication workflow:

* A user submits login credentials.
* The server validates the credentials.
* The server creates a session.
* The server sends a session cookie.
* The browser stores the cookie.
* The browser sends the cookie with eligible requests.
* The server validates the session and identifies the user.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: __Host-session=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

The session identifier should be unpredictable and managed securely by the server.

The browser stores the identifier, while the server maintains the associated session state.

# 🗁 Cookies and CSRF Protection

Cross-Site Request Forgery occurs when an attacker causes a user's browser to send an unwanted authenticated request to a website.

Because browsers automatically attach eligible cookies to requests, cookie-based authentication requires appropriate CSRF protection.

Common defensive techniques include:

* Appropriate `SameSite` settings.
* CSRF tokens.
* Origin and Referer validation where appropriate.
* Requiring appropriate request methods.
* Validating request content types.
* Avoiding state-changing operations through GET requests.

`SameSite` is useful protection, but applications should evaluate their complete authentication and request-security design.

# 🗁 Fetch API and Credentials

The Fetch API controls how credentials, including cookies, are included in requests.

Example:

```javascript
fetch("https://api.example.com/profile", {
  method: "GET",
  credentials: "include"
});
```

The `credentials` option supports three common values:

| Value | Behavior |
| --- | --- |
| `omit` | Never send credentials |
| `same-origin` | Send credentials for same-origin requests |
| `include` | Include credentials for cross-origin requests when permitted |

For cross-origin credentialed requests, the server must return an explicit allowed origin and enable credentials.

Example response headers:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

A wildcard origin (`*`) cannot be used with credentialed CORS responses.

Browser third-party cookie restrictions may still prevent cookies from being sent or accepted.

# 🗁 Debugging Cookies in Developer Tools

The browser provides cookie inspection tools through Developer Tools.

In Chrome:

* Open Developer Tools.
* Select the Application panel.
* Expand Storage.
* Select Cookies.
* Choose the relevant website origin.
* Inspect cookie names and values.
* Review expiration and security attributes.

The Network panel can also help inspect cookie behavior.

For a specific request:

* Open the Network panel.
* Select the request.
* Inspect the Cookies tab, when available.
* Review cookies sent with the request.
* Inspect cookies set by the response.
* Check blocked-cookie explanations where available.

This is useful for debugging authentication failures, unexpected logout behavior, and cross-site cookie restrictions.

# 🗁 Practical Example

Suppose a login system successfully authenticates a user, but the user becomes logged out after navigating to another page.

A debugging workflow:

* Open Developer Tools.
* Navigate to the Application panel.
* Inspect Cookies for the website.
* Verify that the session cookie exists.
* Check its expiration.
* Verify its domain and path.
* Inspect `Secure`, `HttpOnly`, and `SameSite`.
* Open the Network panel.
* Inspect the request to the protected endpoint.
* Verify whether the browser sends the session cookie.
* Check the server response and authentication logic.

If the cookie exists but is not sent, investigate its scope, security attributes, request context, and browser privacy restrictions.

# 🗁 Best Practices

* Use `Secure` for production cookies.
* Use `HttpOnly` for sensitive session cookies.
* Choose an appropriate `SameSite` policy.
* Prefer host-only cookies when subdomain sharing is unnecessary.
* Use `__Host-` for appropriately configured sensitive cookies.
* Keep cookie values small.
* Avoid storing passwords or sensitive personal information directly in cookies.
* Use unpredictable session identifiers.
* Implement CSRF protection where required.
* Set appropriate expiration policies.
* Inspect cookie behavior through Developer Tools during debugging.

# 🗁 Key Takeaways

* Cookies allow websites to maintain state across HTTP requests.
* Servers create cookies using the `Set-Cookie` response header.
* Browsers send eligible cookies through the `Cookie` request header.
* JavaScript can access cookies through `document.cookie`, except those marked `HttpOnly`.
* `Secure` restricts cookie transmission to secure connections.
* `SameSite` controls cross-site cookie behavior.
* Domain and Path determine cookie scope.
* Cookies are commonly used for authentication and session management.
* Appropriate cookie configuration helps protect web applications against session theft and CSRF attacks.
