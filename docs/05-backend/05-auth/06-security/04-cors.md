# Cross-Origin Resource Sharing (CORS)

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a web page from one origin can access resources hosted on another origin.

It allows servers to specify which external origins are permitted to access their resources through browser-based requests.

For example, suppose a frontend application runs at:

```text
https://frontend.example.com
```

And its backend API runs at:

```text
https://api.example.com
```

These applications have different origins because their hostnames are different.

When the frontend sends a request to the backend, the browser applies the Same-Origin Policy.

CORS allows the backend to explicitly permit the frontend origin.

Without an appropriate CORS response, the browser may prevent frontend JavaScript from accessing the response.

# 🗁 Why CORS Exists

Browsers implement the Same-Origin Policy (SOP) to isolate resources between different origins.

Without this restriction, a malicious website could potentially interact with resources from another website in ways that violate the user's security expectations.

Consider a user who is logged in to:

```text
https://bank.example.com
```

The user then visits:

```text
https://attacker.example
```

If browsers allowed unrestricted cross-origin JavaScript access, the attacker's website could attempt to read sensitive responses from the bank application.

The Same-Origin Policy restricts this behavior.

However, modern web applications frequently need legitimate cross-origin communication.

Examples include:

* A React frontend communicating with an Express API.
* A mobile-oriented web client accessing a backend API.
* A frontend hosted on a CDN accessing an application server.
* A dashboard communicating with a separate analytics service.
* A web application accessing a third-party API.

CORS provides a controlled way to enable these interactions.

# 🗁 Understanding Origin

An origin consists of three components:

* Scheme or protocol.
* Hostname.
* Port.

For example:

```text
https://example.com:443
```

Its components are:

| Component | Value |
| --- | --- |
| Scheme | `https` |
| Hostname | `example.com` |
| Port | `443` |

Two URLs have the same origin only when all three components match.

Examples:

| URL A | URL B | Same origin? |
| --- | --- | --- |
| `https://example.com` | `https://example.com` | Yes |
| `http://example.com` | `https://example.com` | No |
| `https://example.com` | `https://api.example.com` | No |
| `https://example.com` | `https://example.com:8443` | No |
| `https://example.com` | `https://example.org` | No |

Even when two applications belong to the same site, they can still have different origins.

This distinction is important because CORS uses origin-based rules, while cookie `SameSite` policies use site-based rules.

# 🗁 Same-Origin Policy

The Same-Origin Policy is a browser security rule that restricts how documents and scripts from one origin interact with resources from another origin.

For example:

```text
Frontend:
https://app.example.com

API:
https://api.example.com
```

These are different origins.

A frontend script attempting to access the API response is subject to cross-origin restrictions.

CORS allows the API server to explicitly authorize that frontend origin.

An important distinction:

* Same-Origin Policy is a browser security restriction.
* CORS is a mechanism for servers to grant controlled cross-origin access.
* CORS does not authenticate users.
* CORS does not authorize business operations.
* CORS does not replace CSRF protection.

# 🗁 How CORS Works

CORS works through HTTP request and response headers.

The browser includes an `Origin` header when making relevant cross-origin requests.

Example request:

```http
GET /api/users HTTP/1.1
Host: api.example.com
Origin: https://frontend.example.com
```

The server responds with:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://frontend.example.com
Content-Type: application/json

{
  "message": "Users retrieved successfully"
}
```

The `Access-Control-Allow-Origin` header tells the browser that the specified origin is allowed to access the response.

If the server does not provide a valid CORS response, the browser prevents JavaScript from accessing the response.

The request may still reach the server. CORS is primarily enforced by the browser, not by the backend as an authentication mechanism.

# 🗁 Important CORS Headers

CORS uses several HTTP headers to control cross-origin access.

**Access-Control-Allow-Origin**

Specifies which origin is allowed to access the resource.

Example:

```http
Access-Control-Allow-Origin: https://frontend.example.com
```

A server may also return:

```http
Access-Control-Allow-Origin: *
```

The wildcard permits access from any origin for requests that do not require credentialed CORS access.

Do not use the wildcard when credentialed cross-origin requests are required.

**Access-Control-Allow-Methods**

Specifies which HTTP methods are allowed during CORS preflight evaluation.

Example:

```http
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
```

**Access-Control-Allow-Headers**

Specifies which request headers the browser may send for a preflighted request.

Example:

```http
Access-Control-Allow-Headers: Content-Type, Authorization, X-CSRF-Token
```

**Access-Control-Allow-Credentials**

Indicates whether the browser may expose the response to JavaScript when the request includes credentials.

Example:

```http
Access-Control-Allow-Credentials: true
```

When credentials are allowed, the server must specify an explicit origin rather than `*`.

**Access-Control-Expose-Headers**

Specifies additional response headers that frontend JavaScript may access.

Example:

```http
Access-Control-Expose-Headers: X-Total-Count, X-Request-Id
```

**Access-Control-Max-Age**

Specifies how long the browser may cache the result of a successful preflight request.

Example:

```http
Access-Control-Max-Age: 600
```

The browser may cache the preflight permission for up to the specified number of seconds, subject to its own limits.

# 🗁 Simple Requests

Not every cross-origin request requires a preflight request.

Some requests qualify as CORS-safelisted requests, commonly called simple requests.

A request may qualify when it satisfies the relevant method, header, and content-type restrictions.

Common methods:

* GET
* HEAD
* POST

Common safelisted request headers include:

* Accept
* Accept-Language
* Content-Language
* Content-Type, with restricted values.

For `Content-Type`, the commonly safelisted media types are:

* `application/x-www-form-urlencoded`
* `multipart/form-data`
* `text/plain`

Example:

```javascript
fetch("https://api.example.com/api/users");
```

The browser can send this request without first sending an OPTIONS preflight request.

The server still needs to return appropriate CORS headers for frontend JavaScript to access the response.

A simple request does not mean that the request is trusted or safe from a security perspective.

# 🗁 Preflight Requests

A preflight request is an OPTIONS request that the browser sends before certain cross-origin requests.

The browser uses it to ask the server whether the intended request is permitted.

Preflight commonly occurs when a request:

* Uses methods such as PUT, PATCH, or DELETE.
* Includes non-safelisted request headers.
* Uses a content type outside the safelisted values.
* Requires other conditions that trigger CORS preflight.

Consider this frontend request:

```javascript
fetch("https://api.example.com/api/users/123", {
  method: "PATCH",

  headers: {
    "Content-Type": "application/json",
    "Authorization": "Bearer access-token",
  },

  body: JSON.stringify({
    name: "Updated Name",
  }),
});
```

The browser first sends an OPTIONS request:

```http
OPTIONS /api/users/123 HTTP/1.1
Host: api.example.com
Origin: https://frontend.example.com
Access-Control-Request-Method: PATCH
Access-Control-Request-Headers: authorization, content-type
```

The server responds:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 600
```

If the preflight response permits the requested method and headers, the browser proceeds with the actual request.

Otherwise, the browser blocks the actual request from being sent as part of that CORS flow.

The browser may cache successful preflight results according to the configured maximum age.

# 🗁 Preflight Request Flow

```text
Frontend JavaScript
        |
        v
Cross-origin request
        |
        v
Does request require preflight?
        |
        +---- No ----> Send actual request
        |
        +---- Yes ---> Send OPTIONS request
                           |
                           v
                    Server checks policy
                           |
                           v
                    CORS response returned
                           |
                           v
                    Is request permitted?
                           |
                    +------+------+
                    |             |
                   Yes            No
                    |             |
                    v             v
              Send actual      Browser blocks
                request        actual request
                    |
                    v
              Read response
```

# 🗁 Credentials in CORS

Cross-origin requests may need credentials such as cookies or HTTP authentication information.

The browser's Fetch API supports credentials through the `credentials` option.

Available values:

| Value | Behavior |
| --- | --- |
| `omit` | Never send credentials |
| `same-origin` | Send credentials only for same-origin requests |
| `include` | Include credentials for cross-origin requests when permitted |

Example:

```javascript
const response = await fetch(
  "https://api.example.com/api/profile",
  {
    credentials: "include",
  }
);
```

The backend must explicitly allow the frontend origin and credentials.

Example response:

```http
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Credentials: true
```

This combination is invalid:

```http
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
```

Credentialed CORS requires a specific allowed origin.

The browser also applies cookie policies independently of CORS.

For example, a cookie with `SameSite=Strict` or `SameSite=Lax` may not be sent in a cross-site context even when the CORS response permits credentials.

# 🗁 CORS with Cookies

Consider an application using cookie-based authentication.

Frontend:

```text
https://frontend.example.com
```

Backend:

```text
https://api.example.com
```

The frontend sends:

```javascript
const response = await fetch(
  "https://api.example.com/api/profile",
  {
    credentials: "include",
  }
);

const profile = await response.json();
```

The backend must return:

```http
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Credentials: true
```

The authentication cookie must also have settings compatible with the deployment architecture.

For example:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=None
```

This cookie configuration may be necessary when the frontend and backend are genuinely cross-site.

However, browser third-party cookie restrictions may still prevent the cookie from being sent or stored.

Cross-origin does not necessarily mean cross-site. For example, `app.example.com` and `api.example.com` are different origins but generally same-site.

Choose cookie settings according to the actual origin and site relationships.

# 🗁 CORS with Express

Express does not include a built-in CORS configuration API.

A commonly used package is `cors`.

Install it:

```bash
npm install cors
```

Import and configure it:

```javascript
import express from "express";
import cors from "cors";

const app = express();

const corsOptions = {
  origin: "https://frontend.example.com",

  methods: [
    "GET",
    "POST",
    "PUT",
    "PATCH",
    "DELETE",
  ],

  allowedHeaders: [
    "Content-Type",
    "Authorization",
    "X-CSRF-Token",
  ],

  credentials: true,

  maxAge: 600,
};

app.use(cors(corsOptions));

app.use(express.json());

app.get("/api/users", (req, res) => {
  res.json({
    message: "Users retrieved successfully",
  });
});

app.listen(3000);
```

The middleware handles relevant CORS headers and OPTIONS preflight requests.

When using a fixed origin, configure it explicitly.

For multiple trusted origins, validate the incoming origin against an allowlist.

Example:

```javascript
import cors from "cors";

const allowedOrigins = new Set([
  "https://frontend.example.com",
  "https://admin.example.com",
]);

const corsOptions = {
  origin(origin, callback) {
    if (!origin) {
      return callback(null, false);
    }

    if (allowedOrigins.has(origin)) {
      return callback(null, true);
    }

    return callback(
      new Error("Origin not allowed by CORS")
    );
  },

  credentials: true,
};

app.use(cors(corsOptions));
```

This example intentionally does not enable CORS for requests without an `Origin` header. Such requests may come from command-line tools, server-to-server clients, or other non-browser clients; they are not automatically invalid application requests.

CORS is a browser access policy, so non-browser clients may still send requests regardless of whether their origin is allowed.

# 🗁 Global vs Route-Level CORS

CORS can be configured globally or for individual routes.

**Global CORS**

Applies a common policy to all routes.

```javascript
app.use(
  cors({
    origin: "https://frontend.example.com",
  })
);
```

Useful when an API has a consistent frontend access policy.

**Route-level CORS**

Applies a policy to selected endpoints.

```javascript
app.get(
  "/public-data",
  cors({
    origin: "*",
  }),
  (req, res) => {
    res.json({
      message: "Public data",
    });
  }
);
```

Useful when different endpoints have different access requirements.

Be careful when combining global and route-level configuration. Avoid accidentally creating conflicting or overly permissive CORS headers.

# 🗁 Dynamic Origin Validation

Some applications support multiple frontend environments.

For example:

```text
https://app.example.com
https://admin.example.com
https://staging.example.com
```

A server can dynamically validate the request origin.

Example:

```javascript
const allowedOrigins = [
  "https://app.example.com",
  "https://admin.example.com",
  "https://staging.example.com",
];

const corsOptions = {
  origin(origin, callback) {
    if (!origin) {
      return callback(null, false);
    }

    const isAllowed = allowedOrigins.includes(origin);

    callback(
      isAllowed ? null : new Error("Not allowed"),
      isAllowed
    );
  },
};
```

Avoid insecure checks such as:

```javascript
origin.includes("example.com")
```

This could incorrectly accept:

```text
https://example.com.attacker.com
```

Also avoid blindly reflecting the incoming `Origin` header:

```http
Access-Control-Allow-Origin: <request-origin>
```

Only reflect an origin after validating it against a trusted policy.

When dynamically returning an allowed origin, ensure appropriate cache behavior. Responses that vary by request origin should generally include:

```http
Vary: Origin
```

CORS middleware commonly handles this for dynamically selected origins.

# 🗁 CORS with React and Express

A typical architecture separates the frontend and backend.

```text
React Application
https://frontend.example.com
        |
        | HTTP Request
        v
Express API
https://api.example.com
        |
        v
Database
```

Frontend:

```javascript
const response = await fetch(
  "https://api.example.com/api/products"
);

if (!response.ok) {
  throw new Error("Failed to fetch products");
}

const products = await response.json();

console.log(products);
```

Backend:

```javascript
import express from "express";
import cors from "cors";

const app = express();

app.use(
  cors({
    origin: "https://frontend.example.com",
  })
);

app.get("/api/products", (req, res) => {
  res.json([
    {
      id: 1,
      name: "Keyboard",
    },
    {
      id: 2,
      name: "Mouse",
    },
  ]);
});

app.listen(3000);
```

For local development, the frontend and backend may run on different ports:

```text
Frontend: http://localhost:5173
Backend:  http://localhost:3000
```

Different ports mean different origins.

Configure the backend to allow the exact development origin.

```javascript
app.use(
  cors({
    origin: "http://localhost:5173",
  })
);
```

Do not automatically carry development CORS settings into production.

# 🗁 CORS with Axios

Axios also supports cross-origin requests.

Example:

```javascript
import axios from "axios";

const response = await axios.get(
  "https://api.example.com/api/users"
);

console.log(response.data);
```

For cookie-based authentication:

```javascript
const response = await axios.get(
  "https://api.example.com/api/profile",
  {
    withCredentials: true,
  }
);
```

The backend must still return appropriate CORS headers, including:

```http
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Credentials: true
```

The Axios `withCredentials` option controls credential inclusion for cross-origin requests. It does not bypass browser security policies.

# 🗁 CORS and Authorization Headers

Applications frequently send bearer tokens through the Authorization header.

Example:

```javascript
fetch("https://api.example.com/api/users", {
  headers: {
    Authorization: "Bearer access-token",
  },
});
```

Because `Authorization` is not a CORS-safelisted request header, the browser generally performs a preflight request.

The server must permit it:

```http
Access-Control-Allow-Headers: Authorization, Content-Type
```

The backend must still validate the bearer token.

CORS permission does not mean that the user is authenticated or authorized to access the resource.

# 🗁 CORS and CSRF

CORS and Cross-Site Request Forgery protection solve different security problems.

| Characteristic | CORS | CSRF |
| --- | --- | --- |
| Main purpose | Control cross-origin response access | Prevent forged authenticated actions |
| Enforced primarily by | Browser | Application server |
| Main mechanism | HTTP response headers and preflight | Tokens, origin checks, cookie policies |
| Protects authentication? | No | Helps protect cookie-authenticated requests |
| Replaces the other? | No | No |

A simple cross-origin request may reach the server even if the browser later prevents the attacking page from reading the response.

Therefore, a restrictive CORS configuration does not automatically prevent CSRF.

For cookie-authenticated applications, implement dedicated CSRF protection.

# 🗁 CORS Security Best Practices

* Allow only trusted origins.
* Use explicit origins when credentials are required.
* Never combine wildcard origins with credentialed CORS.
* Allow only necessary HTTP methods.
* Allow only necessary request headers.
* Expose only response headers that frontend code needs.
* Use HTTPS in production.
* Avoid reflecting arbitrary origins.
* Avoid insecure hostname substring matching.
* Configure development and production origins separately.
* Validate user authentication independently of CORS.
* Validate authorization independently of CORS.
* Implement CSRF protection for cookie-based authentication.
* Use `Vary: Origin` when responses dynamically depend on the request origin.
* Review third-party integrations before adding their origins to the allowlist.
* Do not assume that non-browser clients obey CORS policies.
* Keep CORS configuration centralized and testable.

# 🗁 Common CORS Errors

**No Access-Control-Allow-Origin header**

The backend did not return a suitable origin permission.

Example browser error:

```text
Access to fetch at 'https://api.example.com'
from origin 'https://frontend.example.com'
has been blocked by CORS policy.
```

Solution:

Configure the backend to return the correct `Access-Control-Allow-Origin` value.

**Wildcard origin with credentials**

Incorrect response:

```http
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
```

Solution:

Return the exact allowed origin and enable credentials.

**Preflight request rejected**

The browser sends OPTIONS, but the backend does not permit the requested method or headers.

Solution:

Configure `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers` appropriately.

**Authorization header missing from allowed headers**

The frontend sends an Authorization header, but the server does not allow it.

Solution:

```http
Access-Control-Allow-Headers: Authorization, Content-Type
```

**Frontend request uses credentials but backend does not allow them**

Solution:

Enable credentialed CORS on the backend and configure the frontend request to include credentials.

**CORS middleware runs after route handling**

The route may respond before CORS headers are applied.

Solution:

Register the middleware early enough in the Express middleware pipeline.

**Incorrect allowed origin**

The configured origin does not exactly match the browser's origin.

For example:

```text
Configured: http://localhost:5173
Actual:     http://127.0.0.1:5173
```

These are different origins.

Solution:

Configure the exact origin used by the frontend.

# 🗁 Debugging CORS

Browser developer tools are essential for diagnosing CORS issues.

Open the Network panel and inspect the request.

Check:

* Request URL.
* Request method.
* Origin request header.
* OPTIONS preflight request.
* Access-Control-Request-Method.
* Access-Control-Request-Headers.
* Access-Control-Allow-Origin.
* Access-Control-Allow-Methods.
* Access-Control-Allow-Headers.
* Access-Control-Allow-Credentials.
* Browser console error messages.

A useful debugging workflow:

```text
Frontend request fails
        |
        v
Open browser Network panel
        |
        v
Check whether OPTIONS was sent
        |
        v
Inspect preflight response
        |
        v
Verify allowed origin
        |
        v
Verify methods and headers
        |
        v
Check credential configuration
        |
        v
Inspect actual response
```

You can also inspect server responses using command-line tools.

Example:

```bash
curl -i \
  -H "Origin: https://frontend.example.com" \
  https://api.example.com/api/users
```

Test an OPTIONS request:

```bash
curl -i -X OPTIONS \
  -H "Origin: https://frontend.example.com" \
  -H "Access-Control-Request-Method: PATCH" \
  -H "Access-Control-Request-Headers: authorization,content-type" \
  https://api.example.com/api/users/123
```

Remember that `curl` does not enforce browser CORS rules. It helps inspect server responses, but browser testing is still necessary.

# 🗁 Testing CORS Configuration

CORS behavior should be tested for both allowed and disallowed origins.

**Allowed origin**

Send a request from:

```text
https://frontend.example.com
```

Expected response:

```http
Access-Control-Allow-Origin: https://frontend.example.com
```

**Untrusted origin**

Send a request from:

```text
https://attacker.example
```

Expected behavior:

The response must not grant that origin cross-origin access.

**Preflight method**

Request PATCH permission.

Verify that the server allows it only when the policy permits it.

**Preflight headers**

Request permission to send:

```http
Authorization
Content-Type
X-CSRF-Token
```

Verify that only approved headers are allowed.

**Credentialed request**

Verify that:

* The frontend includes credentials when required.
* The backend explicitly allows credentials.
* The backend returns the exact trusted origin.
* Cookie attributes permit the intended request context.

**Non-browser request**

Verify that backend authentication and authorization remain effective even when a client does not enforce CORS.

# 🗁 Key Takeaways

* CORS enables controlled cross-origin access in browsers.
* An origin consists of scheme, hostname, and port.
* The Same-Origin Policy restricts cross-origin interactions.
* CORS uses HTTP headers to define allowed origins, methods, and headers.
* Preflight requests use the OPTIONS method.
* Simple requests may be sent without preflight.
* Credentialed CORS requires an explicit allowed origin.
* Wildcard origins cannot be used for credentialed CORS access.
* CORS does not authenticate or authorize API users.
* CORS does not replace CSRF protection.
* Browser developer tools are essential for debugging CORS problems.
* Non-browser clients do not automatically enforce browser CORS restrictions.

# 🗁 Practical Exercises

* Create a React application running on `localhost:5173`.
* Create an Express API running on `localhost:3000`.
* Send a cross-origin GET request without CORS configuration.
* Observe the browser console error.
* Install and configure the Express `cors` package.
* Allow only the React development origin.
* Test requests from an untrusted origin.
* Send a PATCH request and inspect the OPTIONS preflight.
* Add an Authorization header and inspect the requested headers.
* Enable credentialed requests and configure the backend accordingly.
* Test cookie-based authentication with appropriate cookie attributes.
* Configure multiple allowed origins using an explicit allowlist.
* Test CORS behavior using browser developer tools and `curl`.
* Verify that authentication and authorization still work independently of CORS.

# 🗁 Further Reading

* [MDN — Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
* [MDN — Same-Origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
* [MDN — HTTP Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin)
* [MDN — HTTP Access-Control-Allow-Credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Credentials)
* [Express — CORS Middleware](https://expressjs.com/en/resources/middleware/cors.html)
* [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
