# REST API Headers

HTTP headers are metadata fields exchanged between clients and servers during HTTP communication.

They provide additional information about a request or response without placing that information directly in the message body.

In REST API development, headers are essential for:

* Content negotiation.
* Authentication and authorization.
* Caching.
* Request and response content types.
* Cross-origin resource sharing (CORS).
* Security policies.
* Conditional requests.
* Rate limiting.
* Request tracing and correlation.

For example, a client sends a request:

```http
GET /api/users/101 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The server responds:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
```

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

The headers describe how the request should be processed and how the response should be interpreted.

# 🗁 What Are HTTP Headers?

HTTP headers are key-value fields included in HTTP messages.

A header generally follows this structure:

```http
Header-Name: Header-Value
```

Example:

```http
Content-Type: application/json
```

Components:

* `Content-Type`: Header name.
* `application/json`: Header value.

HTTP header names are case-insensitive.

These names represent the same header:

```http
Content-Type: application/json
content-type: application/json
CONTENT-TYPE: application/json
```

Header values may have their own case-sensitive rules depending on the specific header definition.

# 🗁 HTTP Message Structure

An HTTP message consists of a start line, headers, an empty line, and optionally a message body.

A request example:

```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN

{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

A response example:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/102

{
  "id": 102,
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

The empty line separates the header section from the message body.

HTTP/2 and HTTP/3 use different wire formats, but the same general HTTP header semantics apply.

# 🗁 Types of HTTP Headers

HTTP headers can be grouped according to their purpose.

| Category | Purpose | Examples |
| --- | --- | --- |
| Request headers | Provide information about the client request | `Accept`, `Authorization` |
| Response headers | Provide information about the server response | `Server`, `Location` |
| Representation headers | Describe the representation being transferred | `Content-Type`, `Content-Encoding` |
| General HTTP metadata | Provide information about HTTP communication | `Date`, `Cache-Control` |

These categories are useful for understanding header responsibilities. Modern HTTP specifications define more precise field semantics, and some headers can appear in both requests and responses.

# 🗁 Request Headers

Request headers provide information about the client, the requested resource, authentication credentials, and the expected response.

# 🗁 Host

The `Host` header identifies the target host and optional port in HTTP/1.1.

Example:

```http
GET /api/users HTTP/1.1
Host: api.example.com
```

With a custom port:

```http
Host: api.example.com:8080
```

It allows servers to distinguish between multiple domains hosted on the same IP address.

In HTTP/2 and HTTP/3, the target authority is represented using the `:authority` pseudo-header rather than the HTTP/1.1 `Host` field format.

# 🗁 Accept

The `Accept` header specifies the media types that the client can understand.

Example:

```http
GET /api/users HTTP/1.1
Accept: application/json
```

A client can accept multiple media types:

```http
Accept: application/json, application/xml
```

It can also specify quality values to express preferences:

```http
Accept: application/json;q=1.0, application/xml;q=0.8
```

Higher quality values indicate a stronger preference.

Common media types include:

| Media Type | Description |
| --- | --- |
| `application/json` | JSON data |
| `application/xml` | XML data |
| `text/plain` | Plain text |
| `text/html` | HTML document |
| `multipart/form-data` | Multipart form data |
| `application/pdf` | PDF document |
| `image/png` | PNG image |
| `*/*` | Any media type |

The server can use this header to select an appropriate response representation.

# 🗁 Content-Type

The `Content-Type` header describes the media type of the message content.

Example:

```http
POST /api/users HTTP/1.1
Content-Type: application/json
```

Request body:

```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

Common values:

```http
Content-Type: application/json
Content-Type: application/xml
Content-Type: text/plain
Content-Type: application/x-www-form-urlencoded
Content-Type: multipart/form-data; boundary=----FormBoundary
```

The `Content-Type` header is important because the server needs to know how to interpret the incoming request body.

**Accept vs Content-Type**

| Header | Purpose |
| --- | --- |
| `Accept` | What response format the client can accept |
| `Content-Type` | What format the current message body uses |

Example:

```http
POST /api/users HTTP/1.1
Accept: application/json
Content-Type: application/json
```

The client sends JSON and expects a JSON response.

# 🗁 Authorization

The `Authorization` header carries authentication credentials used to access protected resources.

A common example uses the Bearer authentication scheme:

```http
GET /api/profile HTTP/1.1
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Other authentication schemes include:

```http
Authorization: Basic BASE64_CREDENTIALS
Authorization: Digest ...
```

Bearer tokens are commonly used with OAuth 2.0 access tokens and JWT-based authentication systems.

Important practices:

* Use HTTPS to protect credentials in transit.
* Do not expose access tokens in URLs.
* Avoid logging authorization credentials.
* Apply appropriate token expiration and revocation strategies.
* Validate tokens on the server.
* Use the least privilege necessary.

The `Authorization` header carries credentials. It does not itself define how those credentials are validated.

# 🗁 User-Agent

The `User-Agent` header identifies information about the client making the request.

Example:

```http
User-Agent: MyApplication/1.0
```

Browsers typically send more detailed values describing the browser and platform.

Servers may use this information for diagnostics, analytics, and compatibility decisions.

However, User-Agent values can be modified or spoofed. They should not be trusted as proof of identity, authorization, or device security.

# 🗁 Accept-Language

The `Accept-Language` header communicates the client's preferred natural languages.

Example:

```http
Accept-Language: en-US,en;q=0.9,bn;q=0.8
```

The server may use this information to select localized content.

For example, an API could return:

```json
{
  "message": "User created successfully"
}
```

Or a localized response:

```json
{
  "message": "ব্যবহারকারী সফলভাবে তৈরি হয়েছে"
}
```

Language selection should follow the API's documented localization policy.

# 🗁 Accept-Encoding

The `Accept-Encoding` header indicates which content encodings the client can understand.

Example:

```http
Accept-Encoding: gzip, br
```

The server may compress the response using a supported encoding.

A response might include:

```http
Content-Encoding: gzip
```

Common content encodings include:

* `gzip`
* `br` (Brotli)
* `deflate`
* `identity`

Compression can reduce network transfer size and improve performance.

# 🗁 Cookie

The `Cookie` header sends previously stored cookies from the client to the server.

Example:

```http
GET /api/profile HTTP/1.1
Cookie: sessionId=abc123
```

Cookies are commonly used for session-based authentication, user preferences, and other client state.

A cookie is normally established using the `Set-Cookie` response header.

# 🗁 Origin

The `Origin` header identifies the origin that initiated a cross-origin request.

An origin consists of:

* Scheme.
* Host.
* Port.

Example:

```http
Origin: https://frontend.example.com
```

Browsers use this header as part of the CORS mechanism.

The server can compare the origin against its configured cross-origin access policy.

# 🗁 Referer

The `Referer` header identifies the URL of the page or resource that initiated a request, subject to browser privacy policies and referrer policy settings.

Example:

```http
Referer: https://frontend.example.com/dashboard
```

Servers may use it for analytics or diagnostics.

Do not treat Referer as an authentication mechanism or a reliable security boundary. It may be omitted or modified.

# 🗁 Conditional Request Headers

Conditional request headers allow clients to make requests based on the current state of a resource.

They are useful for caching, concurrency control, and avoiding unnecessary data transfer.

**If-None-Match**

The `If-None-Match` header allows a client to check whether a resource matches a previously received ETag.

Example:

```http
GET /api/products/101 HTTP/1.1
If-None-Match: "product-v3"
```

If the resource has not changed, the server may return:

```http
HTTP/1.1 304 Not Modified
ETag: "product-v3"
```

The client can reuse its cached representation.

**If-Match**

The `If-Match` header allows a client to perform an operation only if the current resource representation matches a supplied entity tag.

Example:

```http
PUT /api/products/101 HTTP/1.1
If-Match: "product-v3"
Content-Type: application/json
```

If the ETag does not match the current representation, the server can return:

```http
HTTP/1.1 412 Precondition Failed
```

This helps prevent lost updates.

**If-Modified-Since**

The `If-Modified-Since` header asks the server to return the resource only if it has been modified after a specified date.

Example:

```http
If-Modified-Since: Sun, 22 Nov 2026 08:00:00 GMT
```

If the resource has not changed, the server may return `304 Not Modified`.

**If-Unmodified-Since**

The `If-Unmodified-Since` header makes a request conditional on the resource not having changed since a specified date.

It can be used to protect updates against unexpected modifications.

# 🗁 Response Headers

Response headers provide metadata about the server's response.

# 🗁 Server

The `Server` header can identify software information about the server handling the response.

Example:

```http
Server: nginx
```

Some servers include additional version information.

Exposing unnecessary software details can help attackers identify potential targets. Production systems should minimize unnecessary server information.

# 🗁 Date

The `Date` header indicates the date and time when the response was generated.

Example:

```http
Date: Sun, 22 Nov 2026 08:00:00 GMT
```

HTTP dates use the standardized HTTP-date format, conventionally represented in GMT.

# 🗁 Location

The `Location` header identifies a URL associated with the response.

It is commonly used with:

* `201 Created` to identify a created resource.
* Redirect responses such as `301`, `302`, `303`, `307`, and `308`.

Example:

```http
HTTP/1.1 201 Created
Location: /api/users/102
```

Redirect example:

```http
HTTP/1.1 302 Found
Location: https://example.com/new-location
```

# 🗁 Retry-After

The `Retry-After` header indicates how long a client should wait before retrying a request or the date and time when it may retry.

Example using seconds:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

Example using an HTTP date:

```http
HTTP/1.1 503 Service Unavailable
Retry-After: Sun, 22 Nov 2026 09:00:00 GMT
```

It is useful for rate limiting and temporary service unavailability.

# 🗁 WWW-Authenticate

The `WWW-Authenticate` header describes the authentication challenge associated with a `401 Unauthorized` response.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
```

A client can use this information to understand which authentication scheme is required.

# 🗁 Allow

The `Allow` header lists the HTTP methods supported by a resource.

Example:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, POST, HEAD, OPTIONS
```

It is especially relevant when a server returns `405 Method Not Allowed`.

# 🗁 Content-Length

The `Content-Length` header indicates the size of the message content in bytes when applicable.

Example:

```http
Content-Length: 128
```

It can be used to determine how much content is being transferred.

HTTP/2 and HTTP/3 do not require Content-Length for message framing. When supplied, it must be consistent with the content length.

# 🗁 Content-Encoding

The `Content-Encoding` header identifies the encoding applied to the representation.

Example:

```http
Content-Encoding: gzip
```

The client must decode the content before interpreting the underlying representation.

It is commonly used with compression.

# 🗁 ETag

The `ETag` header provides an entity tag identifying a specific version of a resource representation.

Example:

```http
HTTP/1.1 200 OK
ETag: "user-profile-v4"
Content-Type: application/json
```

Clients can use ETags for:

* Cache validation.
* Conditional requests.
* Optimistic concurrency control.

An ETag may be strong or weak.

Strong ETag:

```http
ETag: "version-4"
```

Weak ETag:

```http
ETag: W/"version-4"
```

A weak ETag indicates semantic equivalence rather than byte-for-byte equivalence.

# 🗁 Vary

The `Vary` header identifies request headers that influenced the selected response representation.

Example:

```http
Vary: Accept-Language
```

A cache can use this information to distinguish responses based on language preferences.

Another example:

```http
Vary: Accept-Encoding
```

This is useful when the server returns different compressed representations depending on the client's supported encodings.

# 🗁 Cache-Control

The `Cache-Control` header defines caching directives for HTTP requests and responses.

It controls how caches store and reuse representations.

Common directives include:

| Directive | Meaning |
| --- | --- |
| `public` | Any cache may store the response |
| `private` | Only private caches may store the response |
| `no-cache` | A stored response must be validated before reuse |
| `no-store` | The response must not be stored by caches |
| `max-age=3600` | The response is fresh for 3600 seconds |
| `s-maxage=3600` | Shared caches use this freshness lifetime |
| `must-revalidate` | A stale response must be validated before reuse |

Example:

```http
Cache-Control: public, max-age=3600
```

A private response:

```http
Cache-Control: private, max-age=300
```

A sensitive response:

```http
Cache-Control: no-store
```

**no-cache vs no-store**

* `no-cache` allows storage but requires validation before reuse.
* `no-store` instructs caches not to store the response.

These directives have different purposes and should not be treated as interchangeable.

# 🗁 Security Headers

Security-related response headers help browsers apply additional security restrictions.

They are particularly important for web applications that serve HTML, but several are also relevant to API infrastructure.

# 🗁 Strict-Transport-Security

The `Strict-Transport-Security` header enables HTTP Strict Transport Security (HSTS).

Example:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

It instructs supporting browsers to use HTTPS for future connections to the domain during the specified period.

Common directives:

* `max-age`: Duration of the policy in seconds.
* `includeSubDomains`: Applies the policy to subdomains.

HSTS should only be enabled when the domain and its covered subdomains are correctly configured for HTTPS.

# 🗁 Content-Security-Policy

The `Content-Security-Policy` header defines restrictions on which resources a browser may load or execute.

Example:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'
```

It can help reduce the impact of cross-site scripting and other content injection attacks.

CSP is primarily relevant to browser-rendered content rather than JSON-only API responses.

# 🗁 X-Content-Type-Options

The `X-Content-Type-Options` header can prevent browsers from MIME-sniffing a response away from its declared content type.

Example:

```http
X-Content-Type-Options: nosniff
```

It is useful for reducing certain content-type confusion risks.

# 🗁 Referrer-Policy

The `Referrer-Policy` header controls how much referrer information browsers include when navigating or requesting resources.

Example:

```http
Referrer-Policy: strict-origin-when-cross-origin
```

It helps control the exposure of URL information to other origins.

# 🗁 Permissions-Policy

The `Permissions-Policy` header controls access to selected browser features.

Example:

```http
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

This example disables the listed features for the current document.

Its primary use is controlling browser capabilities in web application contexts.

# 🗁 CORS Headers

Cross-Origin Resource Sharing (CORS) is a browser mechanism that controls whether scripts from one origin can access resources from another origin.

Example:

Frontend:

```text
https://frontend.example.com
```

Backend:

```text
https://api.example.com
```

The browser treats these as different origins.

The API can return CORS response headers to authorize the frontend origin.

# 🗁 Access-Control-Allow-Origin

The `Access-Control-Allow-Origin` header specifies which origin is permitted to access the response.

Example:

```http
Access-Control-Allow-Origin: https://frontend.example.com
```

For a public API that does not use credentialed browser requests, a wildcard may be appropriate:

```http
Access-Control-Allow-Origin: *
```

A wildcard cannot be used as the allowed origin for credentialed CORS requests.

# 🗁 Access-Control-Allow-Methods

The `Access-Control-Allow-Methods` header identifies the HTTP methods allowed for a cross-origin request.

Example:

```http
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
```

# 🗁 Access-Control-Allow-Headers

The `Access-Control-Allow-Headers` header identifies request headers that the browser may send during a cross-origin request.

Example:

```http
Access-Control-Allow-Headers: Content-Type, Authorization
```

# 🗁 Access-Control-Expose-Headers

The `Access-Control-Expose-Headers` header identifies response headers that browser JavaScript is allowed to read.

Example:

```http
Access-Control-Expose-Headers: ETag, X-Request-Id
```

Without exposure, browser JavaScript cannot freely read every response header.

# 🗁 Access-Control-Allow-Credentials

The `Access-Control-Allow-Credentials` header indicates whether a browser may expose a response to JavaScript when the request includes credentials.

Example:

```http
Access-Control-Allow-Credentials: true
```

Credentialed CORS requests require an explicit allowed origin rather than `*`.

CORS is a browser access-control mechanism. It does not replace authentication, authorization, or CSRF protection.

# 🗁 Access-Control-Max-Age

The `Access-Control-Max-Age` header specifies how long a browser may cache the result of a CORS preflight request.

Example:

```http
Access-Control-Max-Age: 600
```

This can reduce the number of preflight requests for repeated cross-origin operations.

# 🗁 CORS Preflight Requests

A browser may send an OPTIONS request before the actual cross-origin request.

This is known as a preflight request.

Example:

```http
OPTIONS /api/users HTTP/1.1
Origin: https://frontend.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type, authorization
```

The server responds:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 600
```

If the preflight succeeds, the browser can proceed with the actual request.

# 🗁 Rate Limiting Headers

APIs often provide headers that help clients understand rate limits.

Common conventions include:

```http
RateLimit-Limit: 100
RateLimit-Remaining: 25
RateLimit-Reset: 60
```

These names and their exact semantics depend on the API's documented rate-limiting scheme and applicable specification.

An API may also use:

```http
Retry-After: 60
```

A rate-limiting response could look like:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
Content-Type: application/json
```

```json
{
  "message": "Rate limit exceeded"
}
```

Clients should follow the API's documented retry behavior and avoid aggressive retry loops.

# 🗁 Custom Headers

An API may define custom headers for application-specific metadata.

Examples:

```http
X-Request-Id: req_123456
X-Correlation-Id: corr_987654
X-API-Version: 1
```

Custom headers can be useful for:

* Request tracing.
* Correlation identifiers.
* Application diagnostics.
* Internal metadata.
* Compatibility with existing infrastructure.

Prefer standardized headers when an established standard already exists.

The `X-` prefix was historically common for custom headers, but modern conventions do not require it.

# 🗁 Request ID and Correlation ID

Request identifiers help developers trace requests across application components and distributed services.

Example:

```http
GET /api/orders/501 HTTP/1.1
X-Request-Id: req_123456
```

The API can return the same identifier:

```http
HTTP/1.1 200 OK
X-Request-Id: req_123456
```

The identifier can also appear in structured logs:

```json
{
  "level": "info",
  "message": "Order retrieved",
  "requestId": "req_123456",
  "orderId": 501
}
```

A correlation identifier can connect related operations across multiple services.

These identifiers should be generated or validated according to a documented trust policy. Do not blindly trust arbitrary client-supplied identifiers for security decisions.

# 🗁 Headers in Express

Express provides request and response APIs for reading and setting HTTP headers.

**Reading request headers**

Use `req.get()` or `req.header()`:

```javascript
import express from "express";

const app = express();

app.get("/api/request-info", (req, res) => {
  const contentType = req.get("Content-Type");
  const authorization = req.get("Authorization");
  const userAgent = req.get("User-Agent");

  res.json({
    contentType,
    authorizationProvided: Boolean(authorization),
    userAgent,
  });
});
```

Avoid returning actual authorization credentials to clients.

**Setting response headers**

Use `res.set()`:

```javascript
app.get("/api/users", (req, res) => {
  res.set("X-Request-Id", "req_123456");

  res.set("Cache-Control", "no-store");

  res.json([
    {
      id: 1,
      name: "John Doe",
    },
  ]);
});
```

**Setting a content type**

```javascript
app.get("/api/report", (req, res) => {
  res.type("application/json");

  res.json({
    message: "Report generated",
  });
});
```

**Setting multiple headers**

```javascript
app.get("/api/resource", (req, res) => {
  res.set({
    "Cache-Control": "no-store",
    "X-API-Version": "1",
    "X-Request-Id": "req_123456",
  });

  res.json({
    message: "Success",
  });
});
```

**Using middleware for request identifiers**

```javascript
import { randomUUID } from "node:crypto";

app.use((req, res, next) => {
  const requestId = randomUUID();

  req.requestId = requestId;

  res.setHeader("X-Request-Id", requestId);

  next();
});
```

In a TypeScript Express application, extend the Express request type to declare the custom `requestId` property.

# 🗁 Headers in NestJS

NestJS provides decorators and the underlying response object for working with HTTP headers.

**Reading request headers**

```typescript
import {
  Controller,
  Get,
  Headers,
} from "@nestjs/common";

@Controller("users")
export class UsersController {
  @Get()
  findAll(
    @Headers("user-agent") userAgent: string,
    @Headers("authorization") authorization: string,
  ) {
    return {
      userAgent,
      authorizationProvided: Boolean(authorization),
    };
  }
}
```

Avoid returning sensitive authorization credentials.

**Setting response headers**

Use the `@Header()` decorator:

```typescript
import {
  Controller,
  Get,
  Header,
} from "@nestjs/common";

@Controller("users")
export class UsersController {
  @Get()
  @Header("Cache-Control", "no-store")
  @Header("X-API-Version", "1")
  findAll() {
    return [
      {
        id: 1,
        name: "John Doe",
      },
    ];
  }
}
```

**Using the response object**

```typescript
import {
  Controller,
  Get,
  Res,
} from "@nestjs/common";
import type { Response } from "express";

@Controller("reports")
export class ReportsController {
  @Get()
  findAll(@Res({ passthrough: true }) response: Response) {
    response.setHeader("Cache-Control", "no-store");

    return {
      message: "Report retrieved",
    };
  }
}
```

Using `passthrough: true` allows NestJS to continue handling the returned response value while setting headers through the native response object.

Without passthrough, directly managing the response object changes the response-handling responsibility to the controller.

# 🗁 Security Considerations for Headers

HTTP headers can contain sensitive information and influence how clients and intermediaries process requests.

Follow these practices:

* Use HTTPS for transmitting credentials and sensitive data.
* Never expose access tokens or session identifiers in response headers.
* Avoid logging sensitive header values.
* Validate custom headers before using them.
* Apply appropriate cache policies to sensitive responses.
* Configure CORS using an explicit origin allowlist where appropriate.
* Avoid exposing unnecessary server implementation details.
* Use security headers appropriate to the application.
* Do not trust `Origin`, `Referer`, or `User-Agent` as authentication credentials.
* Configure proxy behavior carefully when forwarding headers.
* Avoid reflecting arbitrary client-supplied header values into responses.
* Prevent header injection by rejecting invalid values and using framework header APIs.

# 🗁 Common HTTP Header Mistakes

**Confusing Accept and Content-Type**

`Accept` describes acceptable response media types, while `Content-Type` describes the current message body's media type.

**Using wildcard CORS with credentials**

Credentialed CORS requests require an explicit allowed origin. A wildcard origin is not valid for this purpose.

**Assuming CORS protects the API from unauthorized clients**

CORS controls browser access to cross-origin responses. It does not replace authentication or authorization.

**Storing sensitive data in custom headers**

Headers are frequently captured by proxies, logs, and monitoring systems. Sensitive credentials should be handled carefully.

**Using no-cache when no-store is required**

`no-cache` permits storage but requires validation before reuse. `no-store` instructs caches not to store the response.

**Trusting client-provided request identifiers**

Client-supplied identifiers may be useful for correlation, but they should not automatically be trusted as internal security identifiers.

**Exposing server versions**

Detailed server information can reveal unnecessary implementation details.

**Ignoring conditional request headers**

ETags and conditional headers can improve caching and protect against concurrent updates.

# 🗁 Practical Exercises

**Exercise: Inspect HTTP Headers**

Use Postman, Insomnia, or browser developer tools to inspect:

* Request headers.
* Response headers.
* Content-Type.
* Accept.
* Authorization.
* Cache-Control.
* Location.
* ETag.

Identify which headers are sent by the client and which are returned by the server.

**Exercise: Implement Content Negotiation**

Create an endpoint that supports JSON responses.

* Read the client's Accept header.
* Return JSON when supported.
* Return 406 when no supported representation is acceptable.
* Document the supported media types.

**Exercise: Implement CORS**

Configure a backend API to allow:

```text
https://frontend.example.com
```

Support:

* GET.
* POST.
* PUT.
* DELETE.
* Content-Type.
* Authorization.

Test preflight requests using browser developer tools.

**Exercise: Implement Request Tracing**

Create middleware that:

* Generates a unique request ID.
* Adds it to the response headers.
* Includes it in application logs.
* Makes it available to downstream services.

**Exercise: Implement ETag Validation**

Create a resource endpoint that:

* Returns an ETag.
* Reads the If-None-Match request header.
* Returns 304 when the representation is unchanged.
* Returns the representation when it has changed.

**Exercise: Implement Cache Policies**

Configure different cache policies for:

* Public product listings.
* Private user profiles.
* Frequently changing dashboard data.
* Sensitive authentication responses.

Explain why each policy is appropriate.

# 🗁 Key Takeaways

* HTTP headers provide metadata about requests and responses.
* Header names are case-insensitive.
* `Accept` describes acceptable response formats.
* `Content-Type` describes the current message body format.
* `Authorization` carries authentication credentials.
* `Cookie` sends stored cookies to the server.
* `Origin` participates in browser CORS processing.
* `Location` identifies a resource or redirect destination.
* `Cache-Control` controls caching behavior.
* `ETag` identifies a representation version.
* Conditional headers support caching and concurrency control.
* CORS headers define browser cross-origin access behavior.
* Security headers provide additional browser security policies.
* Request IDs and correlation IDs help trace distributed requests.
* Express and NestJS provide convenient APIs for reading and setting headers.
* Correct header usage improves API security, performance, interoperability, and maintainability.
