# HTTP Headers with cURL

HTTP headers are metadata fields exchanged between clients and servers during HTTP communication. They provide additional information about requests and responses, including content formats, authentication, caching, connection behavior, and security policies.

When using cURL, headers allow developers to control how requests are sent and inspect how servers respond.

Common use cases include:

* Specifying accepted response formats.
* Identifying request body formats.
* Sending authentication credentials.
* Setting custom application metadata.
* Controlling caching behavior.
* Managing conditional requests.
* Debugging API communication.
* Inspecting server configuration.

### 🖆 HTTP Request and Response Structure

```mermaid
sequenceDiagram
    participant Client as cURL Client
    participant Server as HTTP Server

    Client->>Server: Request Line
    Client->>Server: Request Headers
    Client->>Server: Request Body
    Server->>Client: Status Line
    Server->>Client: Response Headers
    Server->>Client: Response Body
```

### 🖆 Anatomy of HTTP Headers

Example HTTP request:

```http
GET /api/users HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
User-Agent: curl/8.x
```

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 125
Cache-Control: no-cache

{"id":1,"name":"Alice"}
```

Header structure:

```text
Header-Name: Header-Value
```

HTTP field names are case-insensitive. Header values have field-specific syntax and semantics.

# 🗁 Adding HTTP Request Headers

### 🖆 Using the -H Option

Use `-H` or `--header` to add a custom request header.

```bash
curl \
  --header "Accept: application/json" \
  https://api.example.com/users
```

Short form:

```bash
curl -H "Accept: application/json" https://api.example.com/users
```

### 🖆 Sending Multiple Headers

Provide multiple `--header` options:

```bash
curl \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --header "X-Client: Hands-on-Notes" \
  https://api.example.com/users
```

Each option adds a separate header to the request.

### 🖆 Sending Headers with a POST Request

```bash
curl --request POST \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --header "X-Application: Hands-on-Notes" \
  --data '{"name":"Alice","role":"developer"}' \
  https://api.example.com/users
```

### 🖆 Replacing a Default Header

When a custom header is supplied, cURL generally uses that value instead of its corresponding automatically generated value.

For example:

```bash
curl \
  --header "User-Agent: MyCustomClient/1.0" \
  https://example.com
```

This sets a custom User-Agent value.

### 🖆 Removing a Header

An empty header value can be used to suppress certain headers.

```bash
curl \
  --header "Accept:" \
  https://example.com
```

To explicitly send a header with an empty value, use a semicolon:

```bash
curl \
  --header "X-Custom-Header;" \
  https://example.com
```

These forms have different meanings. Check the cURL manual when handling headers with special requirements.

# 🗁 Common HTTP Request Headers

### 🖆 Accept

The `Accept` header tells the server which response media types the client prefers.

```bash
curl \
  --header "Accept: application/json" \
  https://api.example.com/users
```

Multiple accepted formats:

```bash
curl \
  --header "Accept: application/json, text/plain;q=0.8, */*;q=0.5" \
  https://api.example.com/users
```

The `q` parameter represents a relative preference weight.

Common media types:

| Media Type | Description |
|---|---|
| `application/json` | JSON data |
| `application/xml` | XML data |
| `text/html` | HTML documents |
| `text/plain` | Plain text |
| `application/pdf` | PDF documents |
| `image/png` | PNG images |
| `image/jpeg` | JPEG images |
| `*/*` | Any media type |

### 🖆 Content-Type

The `Content-Type` header identifies the media type of the request body.

JSON example:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice"}' \
  https://api.example.com/users
```

Form URL-encoded example:

```bash
curl --request POST \
  --header "Content-Type: application/x-www-form-urlencoded" \
  --data "name=Alice&role=developer" \
  https://api.example.com/users
```

Common content types:

| Content-Type | Purpose |
|---|---|
| `application/json` | JSON payloads |
| `application/xml` | XML payloads |
| `application/x-www-form-urlencoded` | URL-encoded form data |
| `multipart/form-data` | Multipart form submissions |
| `text/plain` | Plain text |
| `application/octet-stream` | Arbitrary binary data |

When using cURL's `--form` option, let cURL generate the multipart Content-Type header and boundary automatically.

### 🖆 Authorization

The `Authorization` header provides credentials for protected resources.

Bearer token:

```bash
curl \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://api.example.com/profile
```

Basic authentication:

```bash
curl \
  --user username:password \
  https://api.example.com/profile
```

API key:

```bash
curl \
  --header "X-API-Key: YOUR_API_KEY" \
  https://api.example.com/data
```

The header format and authentication scheme depend on the API.

### 🖆 User-Agent

The `User-Agent` header identifies the client application.

```bash
curl \
  --header "User-Agent: HandsOnNotesClient/1.0" \
  https://example.com
```

This can help developers test server behavior for different client identifiers.

### 🖆 Accept-Language

Specifies preferred response languages.

```bash
curl \
  --header "Accept-Language: en-US,en;q=0.9,bn;q=0.8" \
  https://example.com
```

The server may use this information to select an appropriate language representation.

### 🖆 Accept-Encoding

Specifies supported response compression formats.

```bash
curl \
  --header "Accept-Encoding: gzip, deflate" \
  https://example.com
```

A simpler and generally preferable approach is:

```bash
curl --compressed https://example.com
```

`--compressed` advertises supported compression methods and automatically decompresses supported response content.

### 🖆 Referer

The `Referer` header identifies the referring resource.

```bash
curl \
  --referer "https://example.com/products" \
  https://api.example.com/recommendations
```

The header name is historically misspelled as `Referer` in the HTTP specification.

### 🖆 Origin

The `Origin` header identifies the origin associated with a request.

```bash
curl \
  --header "Origin: https://frontend.example.com" \
  https://api.example.com/users
```

This is useful when inspecting server-side CORS behavior.

### 🖆 Cache-Control

Controls caching directives.

```bash
curl \
  --header "Cache-Control: no-cache" \
  https://api.example.com/users
```

Common directives:

| Directive | Meaning |
|---|---|
| `no-cache` | Requires validation before reusing a stored response |
| `no-store` | Instructs caches not to store the request or response |
| `max-age=0` | Specifies an immediate freshness lifetime |
| `max-age=3600` | Specifies a freshness lifetime of 3600 seconds |
| `only-if-cached` | Requests a stored response without contacting the origin |

Caching behavior depends on the request, response, and intermediary cache implementation.

# 🗁 Custom Application Headers

Applications frequently define their own headers to pass metadata.

### 🖆 X-Custom Headers

Historically, custom headers often used the `X-` prefix.

```bash
curl \
  --header "X-Client: Hands-on-Notes" \
  --header "X-Request-ID: req-1001" \
  https://api.example.com/status
```

The `X-` prefix is no longer generally recommended as a requirement for new custom header names. Modern application-specific headers can use descriptive names without it.

### 🖆 Request ID

Request IDs help correlate requests across application logs and distributed services.

```bash
curl \
  --header "X-Request-ID: request-20261204-001" \
  https://api.example.com/users
```

Some systems use standard tracing headers, such as `traceparent`, instead.

### 🖆 Idempotency Key

An idempotency key can help prevent duplicate processing when an API explicitly supports it.

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: order-10001" \
  --data '{"productId":10,"quantity":2}' \
  https://api.example.com/orders
```

The server must implement the idempotency mechanism. Sending the header alone does not guarantee duplicate prevention.

# 🗁 Inspecting HTTP Response Headers

### 🖆 Display Headers and Body

Use `-i` or `--include`:

```bash
curl --include https://example.com
```

The output contains:

* HTTP status line.
* Response headers.
* Response body.

### 🖆 Display Only Response Headers

Use `-I` or `--head`:

```bash
curl --head https://example.com
```

This sends a HEAD request.

A HEAD response should contain the headers that a corresponding GET response would return, without the response body.

### 🖆 Capture Response Headers in a File

Use `-D` or `--dump-header`:

```bash
curl \
  --dump-header headers.txt \
  --output response.html \
  https://example.com
```

The response headers are saved in `headers.txt`, and the response body is saved in `response.html`.

### 🖆 Inspect Request and Response Headers

Use verbose mode:

```bash
curl --verbose https://example.com
```

Verbose output distinguishes outgoing and incoming headers:

```text
> GET / HTTP/1.1
> Host: example.com
> User-Agent: curl/8.x
> Accept: */*

< HTTP/1.1 200 OK
< Content-Type: text/html
< Content-Length: 1256
```

In verbose output:

* `>` indicates outgoing request information.
* `<` indicates incoming response information.

Verbose output may include sensitive headers. Redact credentials and tokens before sharing it.

### 🖆 Display Selected Response Metadata

Use `--write-out`:

```bash
curl --silent \
  --output /dev/null \
  --write-out "Status: %{http_code}\nContent Type: %{content_type}\nSize: %{size_download}\n" \
  https://example.com
```

This is useful for monitoring and shell automation.

# 🗁 Important HTTP Response Headers

### 🖆 Content-Type

Identifies the media type of the response body.

Example:

```http
Content-Type: application/json
```

Inspect it:

```bash
curl --head https://api.example.com/users
```

### 🖆 Content-Length

Specifies the size of the message content in bytes when provided.

Example:

```http
Content-Length: 1024
```

The header may be absent when the content length is not known in advance or the response uses a different framing mechanism.

### 🖆 Cache-Control

Defines caching policies for responses.

Example:

```http
Cache-Control: public, max-age=3600
```

This indicates that the response may be stored by shared caches and remain fresh for up to one hour, subject to other caching rules.

### 🖆 ETag

An entity tag identifies a particular representation of a resource.

Example:

```http
ETag: "abc123"
```

Inspect it:

```bash
curl --head https://api.example.com/products/10
```

Use the returned ETag in a conditional request:

```bash
curl --include \
  --header 'If-None-Match: "abc123"' \
  https://api.example.com/products/10
```

### 🖆 Last-Modified

Indicates when a resource was last modified.

Example:

```http
Last-Modified: Wed, 21 Oct 2015 07:28:00 GMT
```

A client can use this value in an `If-Modified-Since` request.

### 🖆 Set-Cookie

The server uses `Set-Cookie` to instruct the client to store a cookie.

Example:

```http
Set-Cookie: session_id=abc123; Path=/; Secure; HttpOnly; SameSite=Lax
```

Inspect cookies:

```bash
curl --include https://example.com
```

### 🖆 Location

Identifies a target URL or URI reference, commonly used in redirects.

Example:

```http
Location: https://example.com/new-location
```

Inspect redirect headers:

```bash
curl --head https://example.com
```

### 🖆 Server

May identify the software or intermediary handling the response.

Example:

```http
Server: nginx
```

This header is optional and may be modified or omitted by server administrators.

### 🖆 Security Headers

Common security-related response headers include:

| Header | Purpose |
|---|---|
| `Strict-Transport-Security` | Enforces HTTPS for future connections |
| `Content-Security-Policy` | Restricts permitted content sources |
| `X-Content-Type-Options` | Prevents MIME type sniffing when set to `nosniff` |
| `Referrer-Policy` | Controls referrer information |
| `Permissions-Policy` | Controls access to selected browser features |
| `X-Frame-Options` | Controls framing behavior in supporting browsers |

Inspect security headers:

```bash
curl --head https://example.com
```

The presence of a header does not automatically prove that the policy is correctly configured. Its value and the application's behavior must also be evaluated.

# 🗁 Conditional Request Headers

Conditional headers allow clients and servers to coordinate resource validation.

### 🖆 If-None-Match

Used with ETags:

```bash
curl --include \
  --header 'If-None-Match: "abc123"' \
  https://api.example.com/products/10
```

Possible response:

```http
HTTP/1.1 304 Not Modified
```

This means the cached representation can be reused.

### 🖆 If-Modified-Since

Used with modification timestamps:

```bash
curl --include \
  --header "If-Modified-Since: Wed, 21 Oct 2015 07:28:00 GMT" \
  https://example.com/resource
```

The server may return `304 Not Modified` if the resource has not changed since the supplied date.

### 🖆 If-Match

Used to perform an operation only when the current representation matches the supplied entity tag.

```bash
curl --request PUT \
  --header 'If-Match: "version-10"' \
  --header "Content-Type: application/json" \
  --data '{"name":"Updated product"}' \
  https://api.example.com/products/10
```

This can prevent accidental overwriting of changes made by another client.

### 🖆 If-Unmodified-Since

Used to perform an operation only if the resource has not changed since a specified date.

```bash
curl --request PUT \
  --header "If-Unmodified-Since: Wed, 21 Oct 2015 07:28:00 GMT" \
  --header "Content-Type: application/json" \
  --data '{"name":"Updated product"}' \
  https://api.example.com/products/10
```

The server may reject the request if the resource has changed.

# 🗁 CORS Request and Response Headers

Cross-Origin Resource Sharing (CORS) uses HTTP headers to control browser access to cross-origin resources.

### 🖆 Origin Header

```bash
curl \
  --header "Origin: https://frontend.example.com" \
  --include \
  https://api.example.com/users
```

### 🖆 Access-Control-Allow-Origin

Example response:

```http
Access-Control-Allow-Origin: https://frontend.example.com
```

This identifies an allowed origin.

### 🖆 Access-Control-Allow-Methods

Example:

```http
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
```

This identifies the methods allowed for cross-origin access.

### 🖆 Access-Control-Allow-Headers

Example:

```http
Access-Control-Allow-Headers: Content-Type, Authorization
```

This identifies permitted request headers.

### 🖆 Test a CORS Preflight Request

```bash
curl --request OPTIONS \
  --include \
  --header "Origin: https://frontend.example.com" \
  --header "Access-Control-Request-Method: POST" \
  --header "Access-Control-Request-Headers: Content-Type, Authorization" \
  https://api.example.com/users
```

Inspect the returned CORS headers to understand the server's configuration.

cURL does not enforce browser CORS restrictions. A successful request through cURL does not necessarily mean the browser will allow the same operation.

# 🗁 Working with Headers from Files

For complex requests, keeping headers in a separate file improves readability.

Create `headers.txt`:

```text
Accept: application/json
Content-Type: application/json
X-Client: Hands-on-Notes
```

Use the file:

```bash
curl \
  --header @headers.txt \
  https://api.example.com/users
```

This is useful when multiple commands share the same header configuration.

### 🖆 Use a Configuration File

cURL can also read options from a configuration file.

Example `request.conf`:

```text
url = "https://api.example.com/users"
header = "Accept: application/json"
header = "X-Client: Hands-on-Notes"
include
```

Execute:

```bash
curl --config request.conf
```

Protect configuration files containing credentials with appropriate filesystem permissions.

# 🗁 Troubleshooting HTTP Headers

### 🖆 400 Bad Request

Possible causes:

* Incorrect header syntax.
* Invalid header values.
* Missing required headers.
* Malformed request body.
* Incorrect Content-Type.

Inspect the request:

```bash
curl --verbose https://api.example.com/users
```

### 🖆 401 Unauthorized

Possible causes:

* Missing Authorization header.
* Invalid token.
* Expired credentials.
* Incorrect authentication scheme.

Inspect the authentication configuration without exposing credentials.

### 🖆 403 Forbidden

Possible causes:

* Insufficient permissions.
* Incorrect API scopes.
* Origin restrictions.
* IP restrictions.
* CSRF protection failures.

### 🖆 406 Not Acceptable

The server cannot provide a response matching the supplied `Accept` preferences.

Try:

```bash
curl \
  --header "Accept: */*" \
  https://api.example.com/users
```

### 🖆 415 Unsupported Media Type

The server does not support the submitted request body format.

For JSON:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice"}' \
  https://api.example.com/users
```

For multipart submissions, use `--form` instead of manually constructing the boundary.

### 🖆 Header Not Reaching the Application

Check:

* Whether cURL actually sends the header.
* Whether a proxy removes or changes it.
* Whether a reverse proxy modifies incoming headers.
* Whether the application framework normalizes header names.
* Whether a redirect changes the destination host.

Use verbose mode and server-side logs to identify where the header is lost.

# 🗁 Practical Developer Workflows

### 🖆 Test API Content Negotiation

```bash
curl \
  --header "Accept: application/json" \
  --include \
  https://api.example.com/users
```

### 🖆 Test a Custom User-Agent

```bash
curl \
  --header "User-Agent: HandsOnNotesBot/1.0" \
  --include \
  https://example.com
```

### 🖆 Inspect Security Headers

```bash
curl --head https://example.com
```

### 🖆 Inspect Redirect Location

```bash
curl --head http://example.com
```

### 🖆 Test Conditional Caching

```bash
curl --include \
  --header 'If-None-Match: "abc123"' \
  https://api.example.com/resource
```

### 🖆 Test API Authentication

```bash
curl \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  --header "Accept: application/json" \
  --include \
  https://api.example.com/profile
```

### 🖆 Measure Response Metadata

```bash
curl --silent \
  --output /dev/null \
  --write-out "Status: %{http_code}\nContent Type: %{content_type}\nDownloaded: %{size_download} bytes\nTotal Time: %{time_total}s\n" \
  https://api.example.com/users
```

# 🗁 Best Practices

* Use standard HTTP header names whenever possible.
* Use `Accept` to specify preferred response formats.
* Set `Content-Type` correctly for request bodies.
* Avoid putting secrets in custom headers unless the API requires them.
* Use HTTPS when sending authentication credentials.
* Avoid manually setting headers that cURL can generate correctly.
* Let cURL manage multipart boundaries.
* Use conditional headers to reduce unnecessary data transfers.
* Use request IDs and tracing headers for distributed debugging.
* Inspect security headers when evaluating web application configuration.
* Redact sensitive values from verbose logs.
* Remember that header names are case-insensitive.
* Validate both request and response headers during API troubleshooting.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Send an `Accept` header with a GET request.
* Set a custom User-Agent.
* Send multiple custom headers.
* Display response headers using `--include`.
* Retrieve only response headers using `--head`.
* Save response headers into a file.

### 🖆 Intermediate Exercises

* Test JSON Content-Type handling.
* Send a Bearer token.
* Test Accept-Language negotiation.
* Inspect Cache-Control and ETag headers.
* Test a conditional GET request.
* Inspect server security headers.
* Test CORS preflight behavior.

### 🖆 Advanced Exercises

* Create a reusable HTTP header configuration file.
* Build an API test script that validates required response headers.
* Test optimistic concurrency using `If-Match`.
* Compare cache behavior using different request directives.
* Generate and propagate request IDs across multiple API calls.
* Inspect how reverse proxies modify request headers.
* Create a security-header inspection script using cURL.

# 🗁 Knowledge Check

* What is an HTTP header?
* What is the difference between `Accept` and `Content-Type`?
* How do you add multiple headers using cURL?
* What does the Authorization header contain?
* How can you display response headers without displaying the body?
* What is the purpose of the ETag header?
* How do `If-None-Match` and `If-Modified-Since` work?
* What is the purpose of the Origin header?
* Why should multipart boundaries not be manually constructed unnecessarily?
* What is the difference between `-i` and `-v`?
* How can you load request headers from a file?
* Why is it important to redact headers in debugging logs?

# 🗁 References

* [cURL Command-Line Manual](https://curl.se/docs/manpage.html)
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [HTTP Caching — RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)
* [HTTP Field Names and Values — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
* [MDN — Content Negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Content_negotiation)
* [MDN — CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
* [OWASP — HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)
