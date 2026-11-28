# Cross-Origin Resource Sharing (CORS)

**Cross-Origin Resource Sharing (CORS)** is a browser security mechanism that allows servers to specify which external origins can access their resources.

It extends the browser's Same-Origin Policy by providing a controlled way for web applications to access resources hosted on different origins.

For example, consider a frontend and backend hosted on different origins:

```text
Frontend: https://app.example.com
Backend:  https://api.example.com
```

When the frontend requests data from the backend, the browser checks whether the backend permits the frontend origin to access the response.

The backend communicates its permissions through HTTP response headers.

# 🗁 Why CORS Is Needed

Browsers enforce the Same-Origin Policy to prevent unauthorized cross-origin data access.

However, modern applications frequently separate frontend and backend services.

Examples include:

* React frontend communicating with a Node.js API.
* Vue application accessing a Laravel backend.
* Angular application communicating with a remote API.
* A website loading resources from a separate CDN.
* A frontend consuming a third-party public API.

CORS allows servers to explicitly grant cross-origin access without removing the browser's security protections.

# 🗁 What Is a Cross-Origin Request?

A request is cross-origin when its scheme, host, or port differs from the requesting page's origin.

Consider the following frontend:

```text
https://app.example.com
```

| Request URL | Cross-Origin? | Reason |
| --- | --- | --- |
| `https://app.example.com/users` | No | Same origin |
| `https://api.example.com/users` | Yes | Different host |
| `http://app.example.com/users` | Yes | Different scheme |
| `https://app.example.com:8080/users` | Yes | Different port |
| `https://example.org/users` | Yes | Different host |

Even different subdomains are considered different origins.

# 🗁 How CORS Works

When JavaScript makes a cross-origin request, the browser determines whether the request requires a CORS preflight.

For a request that does not require preflight, the browser sends the request and checks the response's CORS headers.

For a request that requires preflight, the browser first sends an `OPTIONS` request to ask the server whether the actual request is permitted.

The server responds with the appropriate CORS headers.

If the browser's CORS checks succeed, JavaScript can access the response.

If they fail, JavaScript cannot access the response through the requesting script.

# 🗁 CORS Request Headers

The browser may include several request headers to communicate cross-origin information.

**Origin**

Identifies the origin that initiated the request.

```http
Origin: https://app.example.com
```

**Access-Control-Request-Method**

Used in a preflight request to identify the intended HTTP method.

```http
Access-Control-Request-Method: PUT
```

**Access-Control-Request-Headers**

Identifies the headers the actual request intends to send.

```http
Access-Control-Request-Headers: content-type, authorization
```

These headers help the server determine whether the requested cross-origin operation is permitted.

# 🗁 CORS Response Headers

The server uses response headers to communicate its cross-origin permissions.

**Access-Control-Allow-Origin**

Specifies which origin can access the response.

```http
Access-Control-Allow-Origin: https://app.example.com
```

A wildcard can allow any origin for requests that do not require credentialed access:

```http
Access-Control-Allow-Origin: *
```

**Access-Control-Allow-Methods**

Specifies which HTTP methods are permitted.

```http
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
```

**Access-Control-Allow-Headers**

Specifies which request headers the browser may send for the cross-origin request.

```http
Access-Control-Allow-Headers: Content-Type, Authorization
```

**Access-Control-Allow-Credentials**

Indicates whether the browser may expose a response to JavaScript when the request uses credentials.

```http
Access-Control-Allow-Credentials: true
```

**Access-Control-Expose-Headers**

Specifies additional response headers that JavaScript is allowed to access.

```http
Access-Control-Expose-Headers: X-Request-ID, X-Total-Count
```

**Access-Control-Max-Age**

Specifies how long the browser may cache a successful preflight result.

```http
Access-Control-Max-Age: 3600
```

The browser may impose its own maximum caching duration.

# 🗁 Simple Requests

A **CORS-safelisted request** can be sent without a preflight request when it meets the relevant conditions.

Typical examples include:

* A `GET` request with safelisted headers.
* A `HEAD` request with safelisted headers.
* A `POST` request using an eligible content type.

The safelisted methods are:

```text
GET
HEAD
POST
```

Common safelisted request headers include:

```text
Accept
Accept-Language
Content-Language
Content-Type
```

The `Content-Type` header is safelisted only for these media types:

```text
application/x-www-form-urlencoded
multipart/form-data
text/plain
```

Additional restrictions apply to header values and other request characteristics.

A request that meets these conditions does not require a CORS preflight.

Example:

```javascript
fetch("https://api.example.com/products")
  .then((response) => response.json())
  .then((products) => console.log(products));
```

The browser sends the request with an `Origin` header.

The server can respond:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Content-Type: application/json
```

The browser checks the response header before exposing the response to JavaScript.

# 🗁 Preflight Requests

A **preflight request** is an automatic `OPTIONS` request sent by the browser before certain cross-origin requests.

It checks whether the server permits the intended request method and headers.

Preflight is commonly required when:

* Using methods such as `PUT`, `PATCH`, or `DELETE`.
* Sending non-safelisted request headers.
* Using `Content-Type: application/json`.
* Using other request configurations that do not qualify as CORS-safelisted requests.

Example actual request:

```javascript
fetch("https://api.example.com/users/10", {
  method: "PUT",
  headers: {
    "Content-Type": "application/json",
    Authorization: "Bearer example-token",
  },
  body: JSON.stringify({
    name: "John",
  }),
});
```

Before sending the actual request, the browser may send:

```http
OPTIONS /users/10 HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: authorization, content-type
```

The server can respond:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 3600
```

If the preflight checks succeed, the browser proceeds with the actual `PUT` request.

The actual response must also pass the relevant CORS checks.

# 🗁 Preflight vs Actual Request

| Feature | Preflight Request | Actual Request |
| --- | --- | --- |
| HTTP method | `OPTIONS` | Intended method |
| Purpose | Check permissions | Perform operation |
| Automatically generated | Yes | No |
| Contains request body | Normally no | May contain body |
| Uses CORS response checks | Yes | Yes |
| Required for every request | No | Depends on application |

A successful preflight does not guarantee that the actual request will succeed. The actual response must also satisfy the applicable CORS rules.

# 🗁 CORS with Fetch API

The Fetch API supports cross-origin requests and provides options for controlling request behavior.

**Default CORS mode**

```javascript
fetch("https://api.example.com/users", {
  mode: "cors",
});
```

The default Fetch mode is `cors` for cross-origin requests.

The browser applies CORS checks and exposes the response only when the server grants permission.

**Same-origin mode**

```javascript
fetch("/api/users", {
  mode: "same-origin",
});
```

This mode prevents cross-origin requests. A cross-origin request fails rather than using CORS.

**No-CORS mode**

```javascript
fetch("https://example.com/resource", {
  mode: "no-cors",
});
```

This mode restricts the request to a limited set of methods and headers.

The resulting response is generally an opaque response:

```javascript
const response = await fetch(
  "https://example.com/resource",
  {
    mode: "no-cors",
  }
);

console.log(response.type); // "opaque"
console.log(response.status); // 0
```

JavaScript cannot read the response body or most response metadata.

`no-cors` does not bypass CORS or grant permission to read a cross-origin response.

# 🗁 CORS with Credentials

Credentials can include:

* Cookies.
* HTTP authentication information.
* Client certificates.

Fetch uses the `credentials` option to control credential handling.

**Omit credentials**

```javascript
fetch("https://api.example.com/profile", {
  credentials: "omit",
});
```

**Same-origin credentials**

```javascript
fetch("https://api.example.com/profile", {
  credentials: "same-origin",
});
```

This is the default behavior.

**Include credentials**

```javascript
fetch("https://api.example.com/profile", {
  credentials: "include",
});
```

For credentialed cross-origin access, the server must return compatible headers:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

Important requirements:

* `Access-Control-Allow-Origin` must identify the permitted origin explicitly.
* `Access-Control-Allow-Origin: *` cannot be used for credentialed CORS access.
* `Access-Control-Allow-Credentials` must be `true`.
* Cookie attributes and browser privacy policies must also permit the cookie to be sent.

Credentialed requests may require additional cookie configuration, especially when the request is cross-site.

# 🗁 CORS and Authorization Headers

Applications commonly send bearer tokens through the `Authorization` header.

Example:

```javascript
fetch("https://api.example.com/profile", {
  headers: {
    Authorization: "Bearer your-access-token",
  },
});
```

Because `Authorization` is not a CORS-safelisted request header, the browser generally performs a preflight request.

The server must permit it:

```http
Access-Control-Allow-Headers: Authorization
```

The actual API request can proceed after the preflight succeeds.

# 🗁 CORS with Express.js

CORS is commonly configured in backend applications.

Install the Express CORS middleware:

```bash
npm install cors
```

Allow a specific frontend origin:

```javascript
import express from "express";
import cors from "cors";

const app = express();

app.use(
  cors({
    origin: "https://app.example.com",
  })
);

app.get("/api/users", (req, res) => {
  res.json([
    {
      id: 1,
      name: "John",
    },
  ]);
});

app.listen(3000);
```

Allow multiple trusted origins:

```javascript
const allowedOrigins = [
  "https://app.example.com",
  "https://admin.example.com",
];

app.use(
  cors({
    origin(origin, callback) {
      if (!origin || allowedOrigins.includes(origin)) {
        callback(null, true);
      } else {
        callback(new Error("Origin not allowed"));
      }
    },
  })
);
```

Allow credentials:

```javascript
app.use(
  cors({
    origin: "https://app.example.com",
    credentials: true,
  })
);
```

The `cors` middleware sets the relevant response headers. The browser still performs the actual enforcement.

# 🗁 CORS with Nginx

CORS can also be configured at the reverse proxy or web server level.

Example:

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    location /api/ {
        add_header Access-Control-Allow-Origin "https://app.example.com" always;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;

        if ($request_method = OPTIONS) {
            add_header Access-Control-Allow-Origin "https://app.example.com" always;
            add_header Access-Control-Allow-Methods "GET, POST, PUT, DELETE, OPTIONS" always;
            add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;
            add_header Access-Control-Max-Age 3600 always;
            return 204;
        }

        proxy_pass http://backend;
    }
}
```

For credentialed requests, the configuration must also include:

```nginx
add_header Access-Control-Allow-Credentials "true" always;
```

The allowed origin must remain explicit when credentials are enabled.

Avoid configuring CORS independently in multiple layers without understanding which layer produces the final response headers.

# 🗁 CORS and Wildcard Origins

The wildcard origin allows access from any origin for requests that do not use credentialed CORS access.

Example:

```http
Access-Control-Allow-Origin: *
```

This can be suitable for genuinely public resources.

However, avoid using wildcard access for private APIs that should only be consumed by trusted frontend applications.

For credentialed requests, use a specific allowed origin.

# 🗁 CORS and the Vary Header

When a server dynamically selects an allowed origin based on the incoming `Origin` header, it should generally include:

```http
Vary: Origin
```

This tells HTTP caches that the response can vary depending on the request's origin.

Without appropriate cache variation, a shared cache might serve a response generated for one origin to a request from another origin.

# 🗁 CORS and HTTP Caching

CORS responses may be cached by browsers and intermediary caches.

Two caching mechanisms are particularly relevant:

**Preflight cache**

Controlled by:

```http
Access-Control-Max-Age: 3600
```

This allows the browser to reuse a successful preflight result for an eligible period.

**HTTP response cache**

Controlled by normal HTTP caching headers, such as:

```http
Cache-Control: public, max-age=600
Vary: Origin
```

The preflight cache and ordinary HTTP response cache serve different purposes.

# 🗁 CORS and Redirects

Cross-origin redirects can make CORS behavior more complicated.

A request may be redirected from one URL to another origin.

The browser applies Fetch and CORS rules to the redirect chain and final response.

Some requests, particularly those involving preflight, can fail when redirects are encountered in situations where the browser's CORS processing does not permit them.

A practical approach is to avoid unnecessary cross-origin redirects for API endpoints and provide stable API URLs.

# 🗁 CORS and HTML Resources

CORS is not limited to Fetch and XMLHttpRequest.

Several HTML resource-loading mechanisms support cross-origin behavior.

**Images**

```html
<img
  src="https://cdn.example.com/image.jpg"
  alt="Example image"
  crossorigin="anonymous"
/>
```

An image can generally be displayed cross-origin without CORS permission.

However, reading its pixels through a canvas requires an appropriate CORS-enabled image load and server permission.

**Scripts**

```html
<script
  src="https://cdn.example.com/app.js"
  crossorigin="anonymous"
></script>
```

The `crossorigin` attribute controls the CORS mode used for fetching the script.

It is particularly useful when detailed cross-origin error information is needed for scripts.

**Fonts**

Cross-origin web fonts generally require the font server to grant CORS permission.

Example:

```css
@font-face {
  font-family: "CustomFont";
  src: url("https://cdn.example.com/fonts/custom.woff2")
    format("woff2");
}
```

The font server must return appropriate CORS headers for the browser to use the font.

# 🗁 Common CORS Errors

**No Access-Control-Allow-Origin header**

Example browser error:

```text
Access to fetch at 'https://api.example.com/users'
from origin 'https://app.example.com'
has been blocked by CORS policy.
```

Cause:

The server did not return an appropriate `Access-Control-Allow-Origin` header.

Solution:

Configure the backend to allow the frontend origin.

**Wildcard origin with credentials**

Cause:

The server returns:

```http
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
```

Solution:

Return the explicit frontend origin instead:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

**Requested method is not allowed**

Cause:

The preflight response does not include the intended method.

Solution:

Add the method to:

```http
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
```

**Requested header is not allowed**

Cause:

The preflight response does not permit a requested header.

Solution:

Add the required header to:

```http
Access-Control-Allow-Headers: Content-Type, Authorization
```

**Preflight request fails**

Possible causes:

* The server does not handle `OPTIONS` requests.
* The server returns an unsuccessful HTTP response.
* Required CORS headers are missing.
* A reverse proxy or authentication layer blocks the preflight.
* The server configuration does not permit the requested method or headers.

Solution:

Inspect the `OPTIONS` request in the browser Network panel and correct the server or proxy configuration.

# 🗁 Debugging CORS in Browser DevTools

Use browser Developer Tools to identify CORS problems.

Open the Network panel and inspect the failed request.

Check:

* Request URL.
* Request method.
* Request `Origin` header.
* Whether an `OPTIONS` preflight occurred.
* Preflight request headers.
* Preflight response status.
* `Access-Control-Allow-Origin`.
* `Access-Control-Allow-Methods`.
* `Access-Control-Allow-Headers`.
* `Access-Control-Allow-Credentials`.
* Actual request response headers.

For a preflight failure, inspect the `OPTIONS` request first.

For a simple request, inspect the actual response headers.

Remember that a request can reach the server and even produce a successful HTTP response while the browser still blocks JavaScript from reading it because the CORS response is invalid.

# 🗁 CORS vs Same-Origin Policy

| Feature | Same-Origin Policy | CORS |
| --- | --- | --- |
| Purpose | Restrict cross-origin access | Grant controlled cross-origin access |
| Enforcement | Browser | Browser |
| Configuration | Browser security model | Server response headers |
| Cross-origin access | Restricted by default | Permitted when authorized |
| HTTP headers | Not configured by developers | Used to communicate permissions |
| Preflight | Not a request mechanism | Uses `OPTIONS` when required |

CORS does not replace SOP. It provides a controlled exception within the browser's security model.

# 🗁 CORS vs CSRF

CORS and Cross-Site Request Forgery (CSRF) address different security concerns.

**CORS** controls whether JavaScript can access a cross-origin response.

**CSRF protection** prevents unauthorized websites from causing authenticated users' browsers to perform unwanted state-changing operations.

A cross-origin request can sometimes reach a server even when the requesting website cannot read its response.

Therefore, CORS alone is not a complete CSRF defense.

Use appropriate CSRF tokens, cookie policies, origin validation, and server-side request protections.

# 🗁 Best Practices

* Configure explicit trusted origins for private APIs.
* Avoid wildcard origins when resources are sensitive.
* Permit only the HTTP methods required by the application.
* Allow only necessary request headers.
* Enable credentials only when required.
* Never combine credentialed CORS access with a wildcard origin.
* Validate dynamically selected origins against an allowlist.
* Handle `OPTIONS` requests correctly.
* Include `Vary: Origin` when responses vary by origin.
* Avoid exposing sensitive data through public CORS endpoints.
* Do not use `no-cors` as a workaround for CORS errors.
* Implement CSRF protection separately.
* Inspect preflight and actual responses when debugging.

# 🗁 Related Topics

* Same-Origin Policy (SOP)
* Content Security Policy (CSP)
* Clickjacking
* Secure Contexts
* Fetch API
* XMLHttpRequest
* HTTP Request and Response Headers
* Cookies and SameSite
* Cross-Site Request Forgery (CSRF)
* Cross-Site Scripting (XSS)
