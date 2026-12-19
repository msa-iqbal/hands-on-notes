# Headers in Next.js

HTTP headers are metadata fields exchanged between clients and servers during HTTP communication.

They provide additional information about requests and responses without placing that information directly inside the request or response body.

In Next.js, headers are useful for:

* Reading authentication information.
* Identifying request content types.
* Controlling caching behavior.
* Configuring security policies.
* Managing CORS.
* Setting cookies.
* Passing custom application metadata.
* Supporting reverse proxies and external services.

Understanding HTTP headers is essential when building APIs, authentication systems, and production-ready web applications.

# 🗁 Understanding HTTP Headers

An HTTP header is a key-value pair included in an HTTP request or response.

Example request:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer access-token
User-Agent: Mozilla/5.0
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
X-Content-Type-Options: nosniff

{
  "message": "Users retrieved successfully"
}
```

Headers communicate information such as:

* Content type.
* Authentication credentials.
* Caching instructions.
* Browser capabilities.
* Security policies.
* Server metadata.

# 🗁 Types of HTTP Headers

HTTP headers can be classified according to their purpose.

| Category | Purpose |
| --- | --- |
| Request headers | Provide information about an incoming request |
| Response headers | Provide information about a server response |
| Representation headers | Describe the representation being transferred |
| Content negotiation headers | Specify acceptable content formats |
| Security headers | Control security-related browser behavior |
| Caching headers | Define caching behavior |

Some headers have different meanings depending on whether they appear in a request or response.

# 🗁 Understanding Request Headers

Request headers are sent by the client to provide additional information about an HTTP request.

Common request headers:

| Header | Purpose |
| --- | --- |
| `Accept` | Specifies acceptable response media types |
| `Authorization` | Provides authentication credentials |
| `Content-Type` | Describes the request body format |
| `User-Agent` | Identifies the client software |
| `Origin` | Identifies the origin making a request |
| `Referer` | Identifies the referring URL |
| `Accept-Language` | Specifies preferred languages |
| `Cache-Control` | Provides caching directives |

Example:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer access-token
```

# 🗁 Accessing Request Headers

In a Next.js Route Handler, request headers can be accessed through the standard `Request` object.

Use:

```tsx
request.headers
```

Example:

```tsx
// app/api/headers/route.ts

export async function GET(request: Request) {
  const contentType = request.headers.get("content-type");
  const userAgent = request.headers.get("user-agent");
  const accept = request.headers.get("accept");

  return Response.json({
    contentType,
    userAgent,
    accept,
  });
}
```

The `get()` method retrieves the value of a header.

If a header does not exist, it returns `null`.

# 🗁 Using NextRequest

Next.js provides `NextRequest`, an extension of the standard Web Request API.

Import it from `next/server`.

Example:

```tsx
import { NextRequest } from "next/server";

export async function GET(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  const searchParams = request.nextUrl.searchParams;

  return Response.json({
    pathname,
    query: searchParams.toString(),
  });
}
```

`NextRequest` provides additional Next.js functionality, including convenient access to the URL and cookies.

For ordinary request-header access, the standard `Request` interface is sufficient.

# 🗁 Using the headers Function

Next.js provides a `headers()` function from `next/headers`.

It allows Server Components, Server Functions, and Route Handlers to access incoming request headers through the Next.js request context.

Example:

```tsx
import { headers } from "next/headers";

export default async function Page() {
  const requestHeaders = await headers();

  const userAgent = requestHeaders.get("user-agent");
  const acceptLanguage = requestHeaders.get("accept-language");

  return (
    <main>
      <h1>Request Information</h1>

      <p>User Agent: {userAgent}</p>

      <p>Language: {acceptLanguage}</p>
    </main>
  );
}
```

**Important characteristics:**

* `headers()` is asynchronous in modern Next.js versions.
* It returns a read-only `Headers` object.
* It provides access to the current request's headers.
* Reading request-specific headers makes the rendering dependent on request-time information.

Unlike `request.headers` inside a Route Handler, `headers()` is useful when the component or function does not directly receive a Request object.

# 🗁 Understanding the Headers API

The Web Headers API provides methods for working with HTTP headers.

Common methods:

| Method | Description |
| --- | --- |
| `get()` | Retrieve a header |
| `set()` | Set a header |
| `append()` | Add another value |
| `has()` | Check whether a header exists |
| `delete()` | Remove a header |
| `entries()` | Iterate through header entries |
| `keys()` | Iterate through header names |
| `values()` | Iterate through header values |

Example:

```tsx
export async function GET() {
  const responseHeaders = new Headers();

  responseHeaders.set(
    "Content-Type",
    "application/json"
  );

  responseHeaders.set(
    "X-App-Version",
    "1.0.0"
  );

  return new Response(
    JSON.stringify({
      message: "Hello",
    }),
    {
      headers: responseHeaders,
    }
  );
}
```

The `Headers` API provides a consistent way to manage header values.

# 🗁 Setting Response Headers

Response headers are sent by the server to provide metadata about the response.

In Next.js, you can set them using the standard `Response` API.

Example:

```tsx
// app/api/users/route.ts

export async function GET() {
  return Response.json(
    {
      success: true,
      users: [],
    },
    {
      headers: {
        "X-App-Version": "1.0.0",
        "Cache-Control": "no-store",
      },
    }
  );
}
```

You can also create a `Headers` instance:

```tsx
export async function GET() {
  const headers = new Headers();

  headers.set("Content-Type", "application/json");
  headers.set("X-App-Version", "1.0.0");

  return new Response(
    JSON.stringify({
      message: "Success",
    }),
    {
      status: 200,
      headers,
    }
  );
}
```

# 🗁 Understanding Content-Type

The `Content-Type` header describes the media type of the request or response body.

Common values:

| Content-Type | Description |
| --- | --- |
| `application/json` | JSON data |
| `text/plain` | Plain text |
| `text/html` | HTML content |
| `application/xml` | XML content |
| `multipart/form-data` | Multipart form data |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `application/octet-stream` | Binary data |

Example request:

```http
POST /api/users
Content-Type: application/json
```

The server can read the JSON body using:

```tsx
const body = await request.json();
```

For a request containing form data:

```tsx
const formData = await request.formData();
```

Choose the body-reading method according to the request format.

# 🗁 Understanding Accept

The `Accept` header tells the server which response media types the client can process.

Example:

```http
GET /api/products
Accept: application/json
```

This indicates that the client prefers JSON.

Another example:

```http
GET /products
Accept: text/html
```

A server can use the header for content negotiation when an endpoint supports multiple representations.

# 🗁 Understanding Authorization

The `Authorization` header carries credentials used to authenticate a request.

A common format is Bearer authentication.

Example:

```http
GET /api/profile
Authorization: Bearer your-access-token
```

In Next.js:

```tsx
export async function GET(request: Request) {
  const authorization = request.headers.get("authorization");

  if (!authorization) {
    return Response.json(
      {
        message: "Authentication required.",
      },
      {
        status: 401,
      }
    );
  }

  return Response.json({
    authenticatedHeaderProvided: true,
  });
}
```

The example only checks whether the header exists.

A real application must verify the credential, validate its signature or authenticity, check expiration, and enforce authorization rules.

Never treat the presence of an Authorization header as proof that a user is authenticated.

# 🗁 Understanding Custom Headers

Applications can define custom HTTP headers for application-specific metadata.

A common convention is to use the `X-` prefix for older custom header names, although modern custom headers do not require it.

Example:

```tsx
export async function GET() {
  return Response.json(
    {
      message: "Success",
    },
    {
      headers: {
        "X-App-Version": "2.0.0",
        "X-Request-ID": crypto.randomUUID(),
      },
    }
  );
}
```

Custom headers can be useful for:

* Application version information.
* Request correlation identifiers.
* Debugging metadata.
* Internal service communication.

Avoid placing sensitive information in custom headers.

# 🗁 Understanding Caching Headers

Caching headers control how browsers and intermediate caches store and reuse responses.

Important caching headers:

| Header | Purpose |
| --- | --- |
| `Cache-Control` | Defines caching rules |
| `ETag` | Identifies a particular representation |
| `Last-Modified` | Indicates when a resource was modified |
| `Expires` | Provides an expiration date |
| `Vary` | Identifies request headers that affect the response |

Example:

```tsx
export async function GET() {
  return Response.json(
    {
      message: "Public data",
    },
    {
      headers: {
        "Cache-Control": "public, max-age=3600",
      },
    }
  );
}
```

This tells compliant caches that the response can be stored publicly and considered fresh for one hour.

For private information, use an appropriate policy such as:

```tsx
export async function GET() {
  return Response.json(
    {
      message: "Private data",
    },
    {
      headers: {
        "Cache-Control": "private, no-store",
      },
    }
  );
}
```

Be careful when caching user-specific responses. Incorrect caching can expose private information.

# 🗁 Understanding ETag

An ETag is an identifier representing a particular version of a resource.

It allows clients and caches to determine whether a resource has changed.

Example:

```http
HTTP/1.1 200 OK
ETag: "product-v1"
Content-Type: application/json
```

A client can later send:

```http
GET /api/products/1
If-None-Match: "product-v1"
```

If the resource has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
ETag: "product-v1"
```

A `304` response indicates that the cached representation can be reused.

A simplified Next.js implementation:

```tsx
export async function GET(request: Request) {
  const etag = '"products-v1"';

  const clientEtag = request.headers.get("if-none-match");

  if (clientEtag === etag) {
    return new Response(null, {
      status: 304,
      headers: {
        ETag: etag,
      },
    });
  }

  return Response.json(
    {
      products: [],
    },
    {
      headers: {
        ETag: etag,
        "Cache-Control": "public, max-age=60",
      },
    }
  );
}
```

This example uses a fixed ETag for demonstration. Production applications should derive validators from the actual resource representation or its version.

# 🗁 Understanding Security Headers

Security headers help browsers enforce security policies.

They reduce exposure to common web vulnerabilities such as:

* Cross-site scripting.
* MIME-type confusion.
* Clickjacking.
* Insecure resource loading.
* Unwanted browser capabilities.

Important security headers include:

| Header | Purpose |
| --- | --- |
| `Content-Security-Policy` | Restricts permitted resource sources |
| `X-Content-Type-Options` | Prevents MIME-type sniffing |
| `Strict-Transport-Security` | Enforces HTTPS for future requests |
| `X-Frame-Options` | Controls framing behavior |
| `Referrer-Policy` | Controls referrer information |
| `Permissions-Policy` | Controls browser feature access |

# 🗁 Content-Security-Policy

Content Security Policy (CSP) helps control which sources a browser can load or execute.

Example:

```http
Content-Security-Policy: default-src 'self'; object-src 'none'; base-uri 'self'
```

This policy:

* Uses the current origin as the default source.
* Blocks embedded objects such as plugins.
* Restricts the base URL used by relative URLs.

In Next.js, a security policy can be configured through application response headers or middleware/proxy logic, depending on the application architecture.

CSP must be designed around the actual resources used by the application. A policy that is too restrictive can break legitimate scripts, styles, images, and integrations.

For applications using nonces, the nonce must be generated and propagated correctly for each request.

# 🗁 X-Content-Type-Options

This header helps prevent browsers from interpreting a response as a different MIME type from the one declared.

Example:

```tsx
export async function GET() {
  return new Response("Hello", {
    headers: {
      "Content-Type": "text/plain",
      "X-Content-Type-Options": "nosniff",
    },
  });
}
```

The commonly used value is:

```http
X-Content-Type-Options: nosniff
```

# 🗁 Strict-Transport-Security

HTTP Strict Transport Security (HSTS) instructs browsers to use HTTPS for future connections to a domain.

Example:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

This tells the browser to remember the HTTPS requirement for one year.

Only enable HSTS when the domain and relevant subdomains are correctly configured for HTTPS.

The `preload` directive has additional operational requirements and should not be added casually.

# 🗁 Referrer-Policy

The `Referrer-Policy` header controls how much referrer information the browser sends when navigating to another resource.

Example:

```http
Referrer-Policy: strict-origin-when-cross-origin
```

This policy generally:

* Sends the full referrer URL for same-origin requests.
* Sends only the origin for secure cross-origin requests.
* Does not send referrer information when moving from HTTPS to HTTP.

It helps limit unnecessary disclosure of URL information.

# 🗁 Permissions-Policy

Permissions Policy controls access to certain browser features.

Example:

```http
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

This policy disables these features for the document and its embedded contexts, subject to the policy's configuration.

Use it to restrict browser capabilities that an application does not need.

# 🗁 Configuring Headers in next.config.ts

Next.js allows you to define custom response headers through `next.config.ts`.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          {
            key: "X-Content-Type-Options",
            value: "nosniff",
          },
          {
            key: "Referrer-Policy",
            value: "strict-origin-when-cross-origin",
          },
          {
            key: "X-Frame-Options",
            value: "SAMEORIGIN",
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

The `headers()` configuration function defines response headers for matching paths.

**Important characteristics:**

* `source` specifies which paths should match.
* `headers` defines the response header entries.
* Multiple rules can be configured.
* More specific routes can have their own header rules.

Changes to `next.config.ts` generally require restarting the development server.

# 🗁 Applying Headers to Specific Routes

You do not need to apply every header globally.

You can define different rules for different paths.

Example:

```tsx
// next.config.ts

import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: "/api/(.*)",
        headers: [
          {
            key: "Cache-Control",
            value: "no-store",
          },
        ],
      },
      {
        source: "/public/(.*)",
        headers: [
          {
            key: "Cache-Control",
            value: "public, max-age=3600",
          },
        ],
      },
    ];
  },
};

export default nextConfig;
```

This configuration applies different caching policies to API and public resource routes.

Always verify the final response headers in the browser's Network panel or with an HTTP client.

# 🗁 Modifying Headers in Middleware or Proxy

Next.js supports request and response header manipulation through its request-processing convention.

In current Next.js versions, the `proxy.ts` convention is used for this purpose; older projects may use `middleware.ts`.

Example:

```tsx
// proxy.ts

import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  const requestHeaders = new Headers(request.headers);

  requestHeaders.set("x-current-path", request.nextUrl.pathname);

  const response = NextResponse.next({
    request: {
      headers: requestHeaders,
    },
  });

  response.headers.set(
    "X-App-Version",
    "1.0.0"
  );

  return response;
}
```

There is an important distinction:

* `request.headers` contains incoming request headers.
* The `request.headers` option passed to `NextResponse.next()` forwards modified request headers to downstream application code.
* `response.headers` modifies headers sent back to the client.

Do not confuse forwarded request headers with response headers.

# 🗁 Request Headers vs Response Headers

These two categories serve different purposes.

| Feature | Request Headers | Response Headers |
| --- | --- | --- |
| Direction | Client to server | Server to client |
| Purpose | Describe the request | Describe the response |
| Example | `Authorization` | `Set-Cookie` |
| Example | `Accept` | `Content-Type` |
| Example | `Origin` | `Access-Control-Allow-Origin` |
| Example | `If-None-Match` | `ETag` |

Understanding this distinction is important when implementing authentication, caching, and CORS.

# 🗁 Common Header Security Mistakes

**Trusting forwarded headers**

Headers such as `X-Forwarded-For` and `X-Forwarded-Host` may be supplied or modified by proxies.

Trust them only when the request passes through infrastructure that you control and configure correctly.

**Exposing authorization credentials**

Never return access tokens or sensitive authorization headers in API responses.

**Using an overly permissive CSP**

Allowing arbitrary scripts or sources weakens the protection provided by Content Security Policy.

**Incorrect cache configuration**

Caching personalized responses publicly can expose private user data.

**Enabling HSTS prematurely**

HSTS can make browsers enforce HTTPS for the configured domain. Ensure the HTTPS configuration is reliable before enabling it.

**Assuming CORS provides authentication**

CORS controls browser cross-origin access. It does not prevent unauthorized direct HTTP requests.

# 🗁 Best Practices

* Understand the difference between request and response headers.
* Use `request.headers` in Route Handlers when the Request object is available.
* Use `headers()` when accessing the current request context elsewhere.
* Await `headers()` in modern Next.js versions.
* Use `NextRequest` when its additional functionality is useful.
* Return appropriate content types.
* Configure cache headers carefully.
* Protect sensitive responses with suitable cache policies.
* Implement security headers based on application requirements.
* Validate trusted proxy information.
* Never expose credentials through response headers.
* Verify actual response headers during testing.

# 🗁 Practical Exercises

**Exercise: Request Header Inspection**

* Create a Route Handler.
* Read the `User-Agent` header.
* Read the `Accept` header.
* Return the values as JSON.

**Exercise: Custom Response Headers**

* Create a JSON endpoint.
* Add an application version header.
* Add a custom request identifier.
* Verify the headers in browser developer tools.

**Exercise: Authentication Header**

* Create a protected API endpoint.
* Read the Authorization header.
* Validate the supplied credential.
* Return appropriate authentication errors.

**Exercise: Caching Headers**

* Create a public API endpoint.
* Configure a cache duration.
* Create a private endpoint.
* Configure `private, no-store`.
* Compare the resulting headers.

**Exercise: Security Headers**

* Configure `X-Content-Type-Options`.
* Configure `Referrer-Policy`.
* Configure a suitable CSP.
* Verify the final response headers.

**Exercise: next.config.ts**

* Configure global response headers.
* Configure API-specific headers.
* Configure headers for public assets.
* Restart the development server and verify the results.

**Exercise: Proxy Request Headers**

* Create a `proxy.ts` file.
* Add a custom request header.
* Forward it to a Route Handler.
* Add a separate response header.
* Inspect both headers.

# 🗁 Key Takeaways

* HTTP headers provide metadata about requests and responses.
* Request headers travel from the client to the server.
* Response headers travel from the server to the client.
* The standard `Headers` API provides methods for reading and modifying headers.
* `request.headers` accesses incoming headers in Route Handlers.
* `headers()` accesses request headers through the Next.js request context.
* `headers()` is asynchronous in modern Next.js versions.
* `NextRequest` provides additional request functionality.
* `next.config.ts` supports route-based response header configuration.
* `proxy.ts` can modify forwarded request headers and outgoing response headers.
* Security headers help protect browser applications.
* Cache headers control how responses are stored and reused.
* CORS is not a replacement for authentication or authorization.
