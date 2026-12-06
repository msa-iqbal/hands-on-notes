# CORS Error

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a web application running on one origin can access resources from another origin.

An origin is defined by three components:

* Scheme (protocol)
* Hostname
* Port

Two URLs have the same origin only when all three components match.

For example:

| URL | Origin |
|---|---|
| `https://app.example.com` | `https://app.example.com` |
| `https://api.example.com` | `https://api.example.com` |
| `http://app.example.com` | `http://app.example.com` |
| `https://app.example.com:8443` | `https://app.example.com:8443` |

These are different origins because their hostnames, schemes, or ports differ.

A CORS error occurs when a browser prevents frontend JavaScript from accessing a cross-origin response because the server's CORS policy does not permit the requesting origin or requested operation.

Typical browser console message:

```text
Access to fetch at 'https://api.example.com/users'
from origin 'https://app.example.com'
has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present
on the requested resource.
```

Common symptoms include:

* API requests failing from the browser.
* Frontend applications unable to retrieve backend data.
* Login requests failing across different domains.
* Browser console displaying CORS policy errors.
* Preflight OPTIONS requests failing.
* Requests working in Postman or cURL but failing in browsers.
* Cookies not being included in cross-origin requests.
* Development environments working while production fails.

CORS is enforced by browsers. It is not a general network-access restriction applied to every HTTP client.

# 🗁 Understand the Same-Origin Policy

The Same-Origin Policy (SOP) is a browser security restriction that prevents scripts from freely accessing resources belonging to a different origin.

For example:

```text
Frontend:
https://app.example.com

Backend API:
https://api.example.com
```

The frontend and backend use different origins because their hostnames differ.

Without an appropriate CORS response, browser JavaScript cannot access the cross-origin response.

CORS allows a server to explicitly grant cross-origin access through HTTP response headers.

```mermaid
flowchart TD
    A["Frontend Application"] --> B["Requests Cross-Origin Resource"]
    B --> C["Browser Sends Request"]
    C --> D["Server Returns CORS Headers"]
    D --> E{"Origin Allowed?"}
    E -->|Yes| F["Browser Exposes Response to JavaScript"]
    E -->|No| G["Browser Blocks JavaScript Access"]
```

Important distinction:

* A CORS failure does not necessarily mean the server never received the request.
* The browser may send a request and then block JavaScript from reading the response.
* For preflighted requests, the browser may reject the preflight before sending the actual request.
* Postman and cURL do not enforce browser CORS restrictions.

# 🗁 Understand Simple and Preflighted Requests

Browsers use different CORS request procedures depending on the request method, headers, and content type.

# 🗁 Simple Requests

Some cross-origin requests can be sent without a preflight OPTIONS request.

A request generally qualifies as a CORS-safelisted request when it meets the relevant method, header, and content-type restrictions.

Common permitted methods include:

* `GET`
* `HEAD`
* `POST`

Common safelisted request headers include:

* `Accept`
* `Accept-Language`
* `Content-Language`
* Certain permitted values of `Content-Type`
* `Range` under its applicable restrictions

For `Content-Type`, the commonly permitted media types are:

* `application/x-www-form-urlencoded`
* `multipart/form-data`
* `text/plain`

Example:

```javascript
fetch("https://api.example.com/public-data");
```

The browser sends the request and checks whether the response contains an appropriate CORS header.

Example response:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Content-Type: application/json
```

The browser permits JavaScript to access the response when the CORS policy is satisfied.

# 🗁 Preflight Requests

A browser sends a preflight request when the actual request does not qualify as a simple CORS request.

Common triggers include:

* Using methods such as `PUT`, `PATCH`, or `DELETE`.
* Sending custom request headers.
* Using `Authorization`.
* Sending JSON with `Content-Type: application/json`.

The preflight request uses the HTTP `OPTIONS` method.

Example frontend request:

```javascript
fetch("https://api.example.com/users", {
    method: "POST",
    headers: {
        "Content-Type": "application/json",
        "Authorization": "Bearer ACCESS_TOKEN"
    },
    body: JSON.stringify({
        name: "Alice"
    })
});
```

Before sending the actual POST request, the browser may send:

```http
OPTIONS /users HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization,content-type
```

The server must respond with an appropriate CORS policy.

Example:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 600
```

After receiving a valid preflight response, the browser can send the actual POST request.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as API Server

    B->>S: OPTIONS /users
    Note over B,S: Origin and requested method/headers
    S-->>B: CORS permission headers
    Note over B: Validate preflight response
    B->>S: POST /users
    S-->>B: HTTP response with CORS headers
    Note over B: Expose permitted response to JavaScript
```

The actual response must also contain the appropriate CORS headers. A successful preflight alone does not guarantee that JavaScript can access the final response.

# 🗁 Identify the CORS Error in Developer Tools

Browser Developer Tools provide the most useful starting point.

Open Developer Tools:

```text
F12
```

Or:

```text
Ctrl + Shift + I
```

Select the **Console** tab and reproduce the failing request.

Then open the **Network** tab.

1. Enable Preserve log if navigation may clear the entries.
2. Reload the affected page.
3. Filter requests by Fetch/XHR.
4. Locate the failed API request.
5. Inspect the OPTIONS request if one exists.
6. Inspect the actual request and response headers.
7. Check the browser console for the exact CORS message.

Important request and response fields:

| Field | What to inspect |
|---|---|
| Request URL | API hostname and endpoint |
| Request Method | Actual method or OPTIONS |
| Origin | Origin of the frontend page |
| Access-Control-Request-Method | Requested actual method |
| Access-Control-Request-Headers | Headers requested by the browser |
| Access-Control-Allow-Origin | Permitted origin |
| Access-Control-Allow-Methods | Permitted methods |
| Access-Control-Allow-Headers | Permitted request headers |
| Access-Control-Allow-Credentials | Whether credentials are permitted |
| Access-Control-Expose-Headers | Additional response headers exposed to JavaScript |
| Access-Control-Max-Age | Preflight permission cache duration |

Do not diagnose a CORS issue from the Console message alone. Inspect the Network tab to determine whether the preflight or actual response failed.

# 🗁 Fix Missing Access-Control-Allow-Origin Header

One of the most common CORS problems is a missing or incorrect `Access-Control-Allow-Origin` response header.

Example failure:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

The server returns the API data but does not provide permission for the frontend origin.

For a known frontend origin, the response should include:

```http
Access-Control-Allow-Origin: https://app.example.com
```

A public, non-credentialed resource may use:

```http
Access-Control-Allow-Origin: *
```

However, wildcard origin permission cannot be used for credentialed CORS requests.

Important:

* Configure the header on the API server or an appropriate gateway.
* Do not attempt to solve server-side CORS restrictions by adding `Access-Control-Allow-Origin` to the frontend request.
* The browser evaluates the response header.
* The value must match the requesting origin, including its scheme and port where applicable.

# 🗁 Configure CORS in Node.js and Express

For an Express backend, the `cors` package provides middleware for configuring CORS.

Install:

```bash
npm install cors
```

Basic configuration:

```javascript
const express = require("express");
const cors = require("cors");

const app = express();

app.use(cors({
    origin: "https://app.example.com"
}));

app.get("/api/users", (req, res) => {
    res.json({
        users: []
    });
});

app.listen(8000);
```

The middleware must be registered before the routes that need CORS handling.

For multiple allowed origins:

```javascript
const allowedOrigins = [
    "https://app.example.com",
    "https://staging.example.com"
];

app.use(cors({
    origin: function (origin, callback) {
        if (!origin || allowedOrigins.includes(origin)) {
            return callback(null, true);
        }

        return callback(
            new Error("Origin not allowed by CORS")
        );
    }
}));
```

For requests that require cookies:

```javascript
app.use(cors({
    origin: "https://app.example.com",
    credentials: true
}));
```

Credentialed CORS responses must use a specific allowed origin rather than `*`.

The frontend must also opt into sending credentials where appropriate.

# 🗁 Configure CORS in Fastify

Fastify applications can use the official CORS plugin.

Install:

```bash
npm install @fastify/cors
```

Configuration:

```javascript
const Fastify = require("fastify");
const cors = require("@fastify/cors");

const fastify = Fastify();

fastify.register(cors, {
    origin: [
        "https://app.example.com",
        "https://staging.example.com"
    ],
    methods: [
        "GET",
        "POST",
        "PUT",
        "PATCH",
        "DELETE"
    ],
    allowedHeaders: [
        "Content-Type",
        "Authorization"
    ]
});

fastify.get("/api/users", async () => {
    return {
        users: []
    };
});

fastify.listen({
    port: 8000
});
```

Ensure the plugin is registered before the relevant routes and verify that its configuration matches the frontend request.

# 🗁 Configure CORS in Django

Django applications commonly use `django-cors-headers`.

Install:

```bash
pip install django-cors-headers
```

Add the application:

```python
INSTALLED_APPS = [
    # Existing applications
    "corsheaders",
]
```

Configure middleware:

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.common.CommonMiddleware",

    # Other middleware
]
```

Add permitted frontend origins:

```python
CORS_ALLOWED_ORIGINS = [
    "https://app.example.com",
    "https://staging.example.com",
]
```

For credentialed cross-origin requests:

```python
CORS_ALLOW_CREDENTIALS = True
```

When credentials are enabled, configure explicit trusted origins. Do not combine credentialed requests with wildcard origin permission.

Keep CORS configuration separate from CSRF trusted-origin configuration. They solve different security problems.

# 🗁 Configure CORS in Laravel

Laravel provides CORS configuration through its middleware and framework configuration.

Inspect:

```text
config/cors.php
```

A typical configuration:

```php
return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],

    'allowed_methods' => [
        'GET',
        'POST',
        'PUT',
        'PATCH',
        'DELETE',
        'OPTIONS',
    ],

    'allowed_origins' => [
        'https://app.example.com',
        'https://staging.example.com',
    ],

    'allowed_origins_patterns' => [],

    'allowed_headers' => [
        'Content-Type',
        'Authorization',
        'X-Requested-With',
        'X-CSRF-TOKEN',
    ],

    'exposed_headers' => [],

    'max_age' => 600,

    'supports_credentials' => false,
];
```

For cookie-based authentication, configure credential support and the relevant frontend and session settings together.

After changing configuration, clear cached configuration where applicable:

```bash
php artisan config:clear
```

Verify the exact behavior against the Laravel version and authentication mechanism in use.

# 🗁 Configure CORS in ASP.NET Core

ASP.NET Core supports CORS through built-in middleware.

Example:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
    {
        policy
            .WithOrigins("https://app.example.com")
            .WithMethods(
                "GET",
                "POST",
                "PUT",
                "PATCH",
                "DELETE"
            )
            .WithHeaders(
                "Content-Type",
                "Authorization"
            );
    });
});

builder.Services.AddControllers();

var app = builder.Build();

app.UseRouting();

app.UseCors("FrontendPolicy");

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();

app.Run();
```

Middleware ordering matters. Place CORS in the appropriate position in the request pipeline so that preflight requests and actual responses receive the intended headers.

For credentialed requests, use:

```csharp
policy
    .WithOrigins("https://app.example.com")
    .AllowCredentials();
```

Do not combine `AllowCredentials()` with `AllowAnyOrigin()`.

# 🗁 Configure CORS in Nginx

Nginx can add CORS response headers when acting as a reverse proxy or serving an API.

Example for a known frontend origin:

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    location /api/ {
        if ($request_method = OPTIONS) {
            add_header Access-Control-Allow-Origin "https://app.example.com" always;
            add_header Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS" always;
            add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
            add_header Access-Control-Max-Age 600 always;
            add_header Content-Length 0;
            add_header Content-Type text/plain;
            return 204;
        }

        add_header Access-Control-Allow-Origin "https://app.example.com" always;

        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

This is an illustrative configuration for a non-credentialed API.

For production:

* Ensure the actual API responses also receive the required headers.
* Avoid duplicate CORS headers from both Nginx and the backend.
* Handle allowed origins consistently.
* Include `Vary: Origin` when the response varies by requesting origin.
* Configure credential headers only when needed.
* Test error responses as well as successful responses.

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

# 🗁 Fix CORS Preflight OPTIONS Failures

A preflight request may fail when the server, proxy, or firewall does not correctly handle the OPTIONS method.

Typical symptoms:

```text
OPTIONS /api/users 404
```

Or:

```text
OPTIONS /api/users 405 Method Not Allowed
```

Check:

* Whether OPTIONS is accepted.
* Whether the CORS middleware runs before route handling.
* Whether the reverse proxy forwards OPTIONS requests.
* Whether authentication middleware incorrectly rejects preflight requests.
* Whether the response includes the required CORS headers.
* Whether the requested method is permitted.
* Whether all requested headers are permitted.

A valid preflight response may look like:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 600
```

Preflight requests are generally sent without the credentials of the actual request. Do not require the actual session cookie or bearer token merely to answer an OPTIONS preflight.

# 🗁 Fix Access-Control-Allow-Methods Errors

Example browser message:

```text
Method PUT is not allowed by Access-Control-Allow-Methods
```

The server's preflight response does not permit the requested HTTP method.

If the frontend sends:

```javascript
fetch("https://api.example.com/users/10", {
    method: "PUT",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        name: "Alice"
    })
});
```

The server must permit PUT:

```http
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
```

Verify that the backend route actually supports the method. CORS permission does not create a missing API route.

# 🗁 Fix Access-Control-Allow-Headers Errors

A preflight request can fail when the frontend sends headers that the server has not permitted.

Example frontend request:

```javascript
fetch("https://api.example.com/users", {
    headers: {
        "Authorization": "Bearer ACCESS_TOKEN",
        "Content-Type": "application/json",
        "X-Request-ID": "request-123"
    }
});
```

The browser may request permission for:

```http
Access-Control-Request-Headers: authorization,content-type,x-request-id
```

The server should permit the required headers:

```http
Access-Control-Allow-Headers: Authorization, Content-Type, X-Request-ID
```

Do not allow arbitrary headers unless the application actually needs them.

# 🗁 Fix Credentialed CORS Requests

Cross-origin requests involving cookies, HTTP authentication, or other browser-managed credentials require additional configuration.

Example frontend request:

```javascript
fetch("https://api.example.com/profile", {
    method: "GET",
    credentials: "include"
});
```

The server must return:

```http
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```

Important requirements:

* The allowed origin must be explicit.
* `Access-Control-Allow-Origin: *` cannot be used with credentialed CORS.
* `Access-Control-Allow-Credentials` must be set to `true`.
* Cookie attributes must permit the intended cross-site behavior.
* HTTPS is generally required for cookies using `SameSite=None`.
* Browser third-party cookie restrictions may still prevent cookie transmission.

For example:

```http
Set-Cookie: session=SESSION_VALUE; Path=/; HttpOnly; Secure; SameSite=None
```

The exact cookie policy depends on the application's deployment and authentication architecture.

Do not use wildcard origins for authenticated browser applications.

# 🗁 Fix Access-Control-Expose-Headers

By default, frontend JavaScript can access only the CORS-safelisted response headers and any additional headers explicitly exposed by the server.

Suppose the backend returns:

```http
X-Total-Count: 250
X-Request-ID: request-123
```

Frontend JavaScript may not be able to read these headers unless the server exposes them.

Configure:

```http
Access-Control-Expose-Headers: X-Total-Count, X-Request-ID
```

Then:

```javascript
const response = await fetch(
    "https://api.example.com/users"
);

const totalCount = response.headers.get("X-Total-Count");
const requestId = response.headers.get("X-Request-ID");
```

Only expose headers that the frontend needs.

# 🗁 Fix Dynamic Origin Allowlisting

Some applications support multiple trusted frontend origins.

Example:

```text
https://app.example.com
https://staging.example.com
https://admin.example.com
```

The backend can validate the incoming Origin header against an allowlist.

Conceptually:

```mermaid
flowchart TD
    A["Receive Request"] --> B["Read Origin Header"]
    B --> C["Compare with Trusted Origin List"]
    C --> D{"Origin Allowed?"}
    D -->|Yes| E["Return Matching Allow-Origin Header"]
    D -->|No| F["Do Not Grant CORS Access"]
    E --> G["Add Vary: Origin"]
```

When dynamically selecting an allowed origin:

* Compare against exact trusted origins.
* Do not trust arbitrary Origin values.
* Avoid unsafe substring matching.
* Include the appropriate `Vary: Origin` response header.
* Apply the same policy consistently to success and error responses.

Example response:

```http
Access-Control-Allow-Origin: https://app.example.com
Vary: Origin
```

A dynamically reflected Origin header is safe only when the origin has first been validated against a trusted policy.

# 🗁 Fix CORS Errors Behind a Reverse Proxy

CORS may work in development but fail in production because the deployed request passes through additional infrastructure.

Example:

```mermaid
flowchart LR
    A["Browser"] --> B["CDN or Load Balancer"]
    B --> C["Nginx Reverse Proxy"]
    C --> D["API Gateway"]
    D --> E["Backend Application"]
```

Potential causes:

* CDN removes or modifies response headers.
* Reverse proxy intercepts OPTIONS requests.
* API gateway generates its own error response.
* Backend and proxy both add CORS headers.
* Redirects change the request destination.
* Cached responses contain headers for another origin.
* Error pages omit CORS headers.

Investigate each layer.

Check the final response received by the browser, not just the backend's internal response.

Use:

```bash
curl -i \
  -H "Origin: https://app.example.com" \
  https://api.example.com/users
```

For preflight:

```bash
curl -i -X OPTIONS \
  https://api.example.com/users \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: authorization,content-type"
```

These commands inspect the server's response headers. They do not enforce browser CORS policy.

# 🗁 Fix CORS Problems with Redirects

Redirects can complicate cross-origin requests.

Example:

```text
Frontend
   |
   v
https://api.example.com/users
   |
   v
301 Redirect
   |
   v
https://www.example.com/api/users
```

Potential problems include:

* Redirect target uses another origin.
* Redirect response lacks CORS headers.
* Authentication headers are not preserved as expected.
* Preflight requests encounter unsupported redirects.
* HTTPS requests redirect to HTTP.

Inspect every redirect in the Network tab.

Prefer using the final canonical API endpoint directly instead of relying on unnecessary redirects.

Verify that the redirect destination and its response also satisfy the required browser security policy.

# 🗁 Fix CORS Problems in Development Environments

Development applications frequently run on separate ports.

Example:

```text
Frontend: http://localhost:5173
Backend:  http://localhost:8000
```

These are different origins.

There are two common approaches:

**Approach 1: Configure backend CORS**

Allow the frontend development origin:

```text
http://localhost:5173
```

This is useful when testing actual cross-origin behavior.

**Approach 2: Configure a development proxy**

For Vite:

```javascript
import { defineConfig } from "vite";

export default defineConfig({
    server: {
        proxy: {
            "/api": {
                target: "http://localhost:8000",
                changeOrigin: true
            }
        }
    }
});
```

Frontend request:

```javascript
fetch("/api/users");
```

The development server forwards the request to the backend.

This makes the browser request same-origin relative to the frontend development server.

Important:

* Development proxy configuration does not automatically apply to production.
* Configure the production reverse proxy or backend separately.
* A proxy is not a replacement for a correct production security policy.

# 🗁 Fix CORS Errors in Next.js

Next.js applications may use API routes, Route Handlers, server-side requests, and browser-side requests.

A server-side request made by Next.js is not subject to browser CORS enforcement in the same way as a browser JavaScript request.

However, requests made directly from the browser to an external API still require appropriate CORS permission.

For a Route Handler, headers can be added to the response:

```javascript
// app/api/users/route.js

const allowedOrigin = "https://app.example.com";

export async function GET(request) {
    const origin = request.headers.get("origin");

    const headers = new Headers({
        "Content-Type": "application/json"
    });

    if (origin === allowedOrigin) {
        headers.set(
            "Access-Control-Allow-Origin",
            allowedOrigin
        );

        headers.set("Vary", "Origin");
    }

    return new Response(
        JSON.stringify({
            users: []
        }),
        {
            status: 200,
            headers
        }
    );
}

export async function OPTIONS(request) {
    const origin = request.headers.get("origin");

    if (origin !== allowedOrigin) {
        return new Response(null, {
            status: 403
        });
    }

    return new Response(null, {
        status: 204,
        headers: {
            "Access-Control-Allow-Origin": allowedOrigin,
            "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
            "Access-Control-Allow-Headers": "Content-Type, Authorization",
            "Access-Control-Max-Age": "600",
            "Vary": "Origin"
        }
    });
}
```

This is an illustrative non-credentialed policy. If the application uses cookies or other credentials, add the appropriate credential handling and keep the allowed origin explicit.

# 🗁 Fix CORS Errors in Frontend Frameworks

CORS is a browser security mechanism, not a framework-specific feature.

The same server-side CORS rules apply to:

* React.
* Vue.
* Angular.
* Svelte.
* Next.js.
* Nuxt.
* Plain JavaScript applications.

Framework-specific proxy settings may help during development, but the API server or production gateway must still provide the correct CORS policy for direct cross-origin browser requests.

Do not attempt to fix CORS by adding response headers to the frontend's `fetch()` request.

# 🗁 Test CORS with cURL

cURL does not enforce CORS, but it can inspect whether the server returns the expected headers.

Test a normal request:

```bash
curl -i \
  -H "Origin: https://app.example.com" \
  https://api.example.com/users
```

Expected response should include:

```http
Access-Control-Allow-Origin: https://app.example.com
```

Test a preflight request:

```bash
curl -i -X OPTIONS \
  https://api.example.com/users \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type,authorization"
```

Check for:

* Successful OPTIONS response.
* Correct `Access-Control-Allow-Origin`.
* Required `Access-Control-Allow-Methods`.
* Required `Access-Control-Allow-Headers`.
* Credential permission when needed.
* Appropriate cache and `Vary` headers.

A successful cURL test does not prove that the browser will accept the response. Always verify the request in a real browser.

# 🗁 Common CORS Error Messages

| Browser message | Likely cause | Corrective action |
|---|---|---|
| No `Access-Control-Allow-Origin` header | Server does not grant the requesting origin | Configure allowed origins |
| Origin is not allowed | Origin does not match server policy | Add the exact trusted origin |
| Method is not allowed | Requested method is not permitted | Update allowed methods |
| Request header is not allowed | Required header is missing from CORS policy | Update allowed headers |
| Credentials mode is `include` | Credentialed request has incompatible CORS headers | Use explicit origin and credentials permission |
| Preflight request doesn't pass access control check | OPTIONS response is invalid | Fix preflight handling |
| Response to preflight request doesn't pass access control check | Missing or incorrect preflight headers | Correct OPTIONS response |
| Redirect is not allowed for a preflight request | Preflight encountered unsupported redirect behavior | Use the final endpoint directly |
| CORS request did not succeed | Network, TLS, DNS, or browser-level failure may exist | Inspect Network and Console details |

Browser wording varies. Identify the actual failing request and response before changing configuration.

# 🗁 Common Troubleshooting Mistakes

| Mistake | Why it is incorrect | Better approach |
|---|---|---|
| Adding CORS headers to frontend requests | The server must grant permission through response headers | Configure the server |
| Using `Access-Control-Allow-Origin: *` with credentials | Wildcard origin is incompatible with credentialed CORS | Return an explicit allowed origin |
| Using `mode: "no-cors"` | Produces an opaque response | Configure the correct CORS policy |
| Assuming Postman proves CORS works | Postman does not enforce browser CORS | Test in a browser |
| Ignoring OPTIONS requests | Preflight may fail before the actual request | Inspect and fix preflight handling |
| Allowing every origin without a reason | Broadens cross-origin access unnecessarily | Maintain an origin allowlist |
| Adding duplicate CORS headers | Can produce invalid or conflicting responses | Choose one responsible layer |
| Configuring only successful responses | Error responses may still be blocked | Apply policy consistently |
| Confusing CORS with authentication | CORS does not grant API permissions | Diagnose authentication separately |
| Disabling browser security | Removes important protections | Correct server configuration |

# 🗁 CORS Security Best Practices

* Allow only trusted frontend origins.
* Avoid wildcard origins for authenticated applications.
* Use explicit allowed methods.
* Restrict allowed request headers.
* Enable credentials only when necessary.
* Validate dynamically supplied origins.
* Avoid unsafe origin substring matching.
* Use HTTPS in production.
* Keep CORS and CSRF policies separate.
* Apply CORS headers consistently to error responses.
* Avoid duplicate headers across backend and proxy layers.
* Use `Vary: Origin` when responses depend on the request origin.
* Expose only the response headers required by the frontend.
* Keep development and production origin policies separate.
* Do not rely on CORS as an authentication or authorization mechanism.

CORS controls whether browser JavaScript can access cross-origin responses. It does not prevent all non-browser clients from calling an API, and it does not replace server-side authentication, authorization, or CSRF protections.

# 🗁 CORS Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Browser Reports CORS Error"] --> B["Open Network Tab"]
    B --> C{"Is There an OPTIONS Request?"}
    C -->|Yes| D["Inspect Preflight Response"]
    C -->|No| E["Inspect Actual Request and Response"]
    D --> F{"Preflight Valid?"}
    F -->|No| G["Fix OPTIONS Handling and CORS Headers"]
    F -->|Yes| E
    E --> H{"Allow-Origin Matches Frontend?"}
    H -->|No| I["Correct Allowed Origin"]
    H -->|Yes| J{"Credentials Required?"}
    J -->|Yes| K["Verify Explicit Origin and Allow-Credentials"]
    J -->|No| L["Verify Methods, Headers and Response"]
    K --> M["Check Cookies and Browser Policy"]
    G --> N["Retest in Browser"]
    I --> N
    L --> N
    M --> N
    N --> O{"Request Works?"}
    O -->|Yes| P["Document Root Cause"]
    O -->|No| Q["Inspect Redirects, Proxy, TLS and Network"]
    Q --> N
```

# 🗁 Final Verification Checklist

After fixing a CORS error:

* [ ] Frontend origin identified.
* [ ] API origin identified.
* [ ] Scheme, hostname, and port compared.
* [ ] Browser Console inspected.
* [ ] Network tab inspected.
* [ ] OPTIONS preflight checked where applicable.
* [ ] Allowed origin configured correctly.
* [ ] Allowed methods verified.
* [ ] Allowed headers verified.
* [ ] Credential configuration verified where applicable.
* [ ] Cookie attributes checked where applicable.
* [ ] Exposed response headers configured where needed.
* [ ] Backend middleware ordering checked.
* [ ] Reverse proxy and API gateway checked.
* [ ] Redirect behavior checked.
* [ ] Error responses checked for CORS headers.
* [ ] cURL response headers inspected.
* [ ] Real browser request tested.
* [ ] Development and production behavior verified.
* [ ] CORS policy reviewed for unnecessary permissions.
* [ ] Root cause and corrective action documented.

# 🗁 Summary

CORS is a browser-enforced security mechanism that allows servers to control which origins can access their resources through frontend JavaScript.

Most CORS failures originate from incorrect or missing response headers, unsuccessful OPTIONS preflight requests, incompatible credential settings, or reverse proxy configuration.

The correct troubleshooting approach is to inspect the browser Network tab, identify whether the preflight or actual request failed, and correct the CORS policy at the backend or gateway.

Use explicit trusted origins, restrict methods and headers, configure credentials carefully, and verify the final response in a real browser.
