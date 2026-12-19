# HTTP Requests with cURL

HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and servers.

When using cURL, an HTTP request contains several important components:

* Request method
* Request URL
* Request headers
* Optional request body
* Authentication information
* Connection and transfer settings

The server processes the request and returns an HTTP response containing a status code, response headers, and an optional response body.

cURL allows developers to control these components directly from the command line.

### 🖆 HTTP Request Architecture

```mermaid
flowchart TD
    A["Developer / Terminal"] --> B["cURL Command"]
    B --> C["HTTP Request"]
    C --> D["Network Connection"]
    D --> E["Web Server"]
    E --> F["Application / API"]
    F --> G["HTTP Response"]
    G --> H["cURL Processes Response"]
    H --> I["Terminal or Output File"]
```

### 🖆 Anatomy of an HTTP Request

Consider this HTTP request:

```http
POST /api/users HTTP/1.1
Host: api.example.com
Accept: application/json
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

Its components are:

| Component | Example | Purpose |
|---|---|---|
| Method | `POST` | Defines the requested operation |
| Path | `/api/users` | Identifies the resource |
| HTTP version | `HTTP/1.1` | Specifies the protocol version |
| Host | `api.example.com` | Identifies the target host |
| Accept | `application/json` | Specifies acceptable response formats |
| Content-Type | `application/json` | Identifies the request body format |
| Authorization | `Bearer ...` | Provides authentication credentials |
| Request body | JSON object | Contains submitted data |

# 🗁 Making HTTP Requests

### 🖆 Basic GET Request

GET is used to retrieve a resource.

```bash
curl https://jsonplaceholder.typicode.com/posts/1
```

cURL uses GET by default when no request body or method override changes the behavior.

Explicitly specify GET:

```bash
curl --request GET \
  https://jsonplaceholder.typicode.com/posts/1
```

Short form:

```bash
curl -X GET https://jsonplaceholder.typicode.com/posts/1
```

### 🖆 Basic POST Request

POST is commonly used to submit data or create a resource.

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"title":"Learning HTTP","body":"Testing with cURL","userId":1}' \
  https://jsonplaceholder.typicode.com/posts
```

The request body contains JSON data.

### 🖆 Basic PUT Request

PUT is commonly used to replace the representation of a resource.

```bash
curl --request PUT \
  --header "Content-Type: application/json" \
  --data '{"id":1,"title":"Updated title","body":"Updated content","userId":1}' \
  https://jsonplaceholder.typicode.com/posts/1
```

The exact replacement semantics depend on the API implementation.

### 🖆 Basic PATCH Request

PATCH is used to apply a partial modification.

```bash
curl --request PATCH \
  --header "Content-Type: application/json" \
  --data '{"title":"Partially updated title"}' \
  https://jsonplaceholder.typicode.com/posts/1
```

### 🖆 Basic DELETE Request

DELETE requests removal of a resource.

```bash
curl --request DELETE \
  https://jsonplaceholder.typicode.com/posts/1
```

The server determines whether the operation is permitted and how it is processed.

### 🖆 Basic HEAD Request

HEAD retrieves response headers without the response body.

```bash
curl --head https://example.com
```

This is useful for checking:

* HTTP status.
* Content type.
* Content length, when provided.
* Last modification time.
* Cache-related headers.

### 🖆 Basic OPTIONS Request

OPTIONS requests information about the communication options available for a resource.

```bash
curl --request OPTIONS \
  --include \
  https://api.example.com/users
```

A server may return an `Allow` header describing supported methods.

# 🗁 Understanding Request Methods

### 🖆 GET

GET requests retrieve representations of resources.

```bash
curl --request GET \
  --header "Accept: application/json" \
  https://api.example.com/products
```

Common characteristics:

* Intended for retrieving data.
* Should not modify server state.
* Safe according to HTTP semantics.
* Idempotent according to HTTP semantics.
* Can include query parameters in the URL.

### 🖆 POST

POST requests submit data for processing.

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice","email":"alice@example.com"}' \
  https://api.example.com/users
```

Common use cases:

* Creating resources.
* Submitting forms.
* Triggering server-side operations.
* Processing transactions.

POST is not generally idempotent. Repeating a request may create multiple resources or trigger the same operation multiple times.

### 🖆 PUT

PUT requests create or replace the target resource according to the server's implementation.

```bash
curl --request PUT \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice","email":"alice@example.com"}' \
  https://api.example.com/users/10
```

PUT is defined as idempotent by HTTP semantics. Repeating an identical PUT request should have the same intended effect as performing it once.

### 🖆 PATCH

PATCH applies partial modifications to a resource.

```bash
curl --request PATCH \
  --header "Content-Type: application/json" \
  --data '{"email":"new@example.com"}' \
  https://api.example.com/users/10
```

PATCH is not inherently idempotent. Its behavior depends on the patch document and application semantics.

### 🖆 DELETE

DELETE requests removal of the target resource's association with its current functionality.

```bash
curl --request DELETE \
  https://api.example.com/users/10
```

DELETE is defined as idempotent by HTTP semantics, although repeated requests may return different status codes.

### 🖆 Method Comparison

| Method | Typical Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Retrieve data | Yes | Yes |
| HEAD | Retrieve headers | Yes | Yes |
| OPTIONS | Discover options | Yes | Yes |
| POST | Submit or process data | No | No, generally |
| PUT | Replace a resource | No | Yes |
| PATCH | Partially modify a resource | No | Not necessarily |
| DELETE | Remove a resource | No | Yes |

Safety means the method is intended not to change server state. Idempotency means repeated identical requests have the same intended effect as one request.

# 🗁 Request URLs

An HTTP URL identifies the resource to which a request is sent.

Example:

```text
https://api.example.com:443/v1/users?role=admin&page=2
```

URL components:

| Component | Value |
|---|---|
| Scheme | `https` |
| Host | `api.example.com` |
| Port | `443` |
| Path | `/v1/users` |
| Query parameters | `role=admin&page=2` |

### 🖆 Sending Query Parameters

```bash
curl "https://api.example.com/users?role=admin&page=2"
```

Use quotes around URLs containing `&`, because shells interpret that character as a control operator.

### 🖆 URL Encoding

Special characters in URLs must be encoded appropriately.

For example, a space is commonly encoded as `%20` in a URL.

```bash
curl "https://api.example.com/search?q=software%20architecture"
```

Use `--get` with `--data-urlencode` to construct query parameters:

```bash
curl --get \
  --data-urlencode "q=software architecture" \
  --data-urlencode "category=web development" \
  https://api.example.com/search
```

This is useful when parameter values contain spaces, symbols, or other characters requiring URL encoding.

# 🗁 Request Headers

HTTP headers provide metadata about a request.

### 🖆 Adding a Custom Header

Use `-H` or `--header`:

```bash
curl \
  --header "Accept: application/json" \
  https://api.example.com/users
```

Multiple headers can be supplied:

```bash
curl \
  --header "Accept: application/json" \
  --header "X-Client: Hands-on-Notes" \
  --header "X-Request-ID: req-1001" \
  https://api.example.com/users
```

### 🖆 Common HTTP Request Headers

| Header | Purpose |
|---|---|
| `Accept` | Preferred response media types |
| `Content-Type` | Request body media type |
| `Authorization` | Authentication credentials |
| `User-Agent` | Identifies the client application |
| `Accept-Language` | Preferred response language |
| `Accept-Encoding` | Supported response compression formats |
| `Cache-Control` | Cache behavior directives |
| `If-None-Match` | Conditional request using an entity tag |
| `If-Modified-Since` | Conditional request based on modification time |
| `Origin` | Identifies the request's origin |
| `Referer` | Identifies the referring resource |

### 🖆 Inspect Response Headers

```bash
curl --include https://example.com
```

Save response headers to a separate file:

```bash
curl --dump-header response-headers.txt \
  --output response-body.html \
  https://example.com
```

This separates response metadata from the body.

# 🗁 Request Bodies

Some HTTP methods carry a request body.

cURL supports several ways to provide data.

### 🖆 Send Raw Data

```bash
curl --request POST \
  --data "name=Alice&role=developer" \
  https://api.example.com/users
```

### 🖆 Send JSON

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice","role":"developer"}' \
  https://api.example.com/users
```

### 🖆 Send Data from a File

Create a JSON file:

```json
{
  "name": "Alice",
  "role": "developer"
}
```

Save it as `user.json`.

Submit the file contents:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data @user.json \
  https://api.example.com/users
```

The `@` prefix tells cURL to read the data from the specified file.

### 🖆 Send Binary Data

Use `--data-binary` when preserving the input data exactly is important:

```bash
curl --request POST \
  --header "Content-Type: application/octet-stream" \
  --data-binary @payload.bin \
  https://api.example.com/upload
```

# 🗁 HTTP Authentication

Many APIs require authentication.

### 🖆 Basic Authentication

```bash
curl --user username:password \
  https://api.example.com/profile
```

cURL generates an HTTP Basic authentication header.

For HTTPS connections, the credentials are protected in transit by TLS. Avoid exposing credentials in shell history or process listings.

### 🖆 Bearer Token Authentication

```bash
curl \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  https://api.example.com/profile
```

Bearer tokens are commonly used with OAuth 2.0 and other token-based authentication systems.

### 🖆 API Key Authentication

Some APIs accept an API key in a request header:

```bash
curl \
  --header "X-API-Key: YOUR_API_KEY" \
  https://api.example.com/data
```

Other APIs use query parameters or different header names. Follow the API documentation.

# 🗁 HTTP Redirects

A redirect tells the client that a resource is available at another URL or that another request should be made.

Common redirect status codes include:

| Status | Meaning |
|---|---|
| `301` | Moved Permanently |
| `302` | Found |
| `303` | See Other |
| `307` | Temporary Redirect |
| `308` | Permanent Redirect |

Follow redirects:

```bash
curl --location https://example.com
```

Inspect the redirect chain:

```bash
curl --verbose --location https://example.com
```

### 🖆 Redirect Method Behavior

Redirect status codes can affect how a client handles the request method and body.

* `301` and `302` have historical method-rewriting behavior in many clients.
* `303` directs the client to retrieve the target resource using GET, except for HEAD.
* `307` and `308` preserve the request method and body.

Be especially careful when following redirects from authenticated requests. Do not assume credentials will be forwarded to every redirected host.

# 🗁 HTTP Response Handling

### 🖆 Display the HTTP Status Code

```bash
curl --silent \
  --output /dev/null \
  --write-out "%{http_code}\n" \
  https://example.com
```

### 🖆 Display Response Timing

```bash
curl --silent \
  --output /dev/null \
  --write-out "DNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTLS: %{time_appconnect}s\nTotal: %{time_total}s\n" \
  https://example.com
```

These values help identify where time is spent during a request.

### 🖆 Fail on HTTP Errors

```bash
curl --fail-with-body \
  https://api.example.com/users
```

`--fail-with-body` returns a failure exit status for HTTP responses with status codes of 400 or higher while retaining the response body.

This is useful in scripts where the response body contains diagnostic information.

### 🖆 Save the Response Body

```bash
curl --output users.json \
  https://api.example.com/users
```

### 🖆 Save Headers and Body Separately

```bash
curl \
  --dump-header headers.txt \
  --output body.json \
  https://api.example.com/users
```

# 🗁 HTTP Versions

HTTP has several protocol versions.

| Version | Description |
|---|---|
| HTTP/1.0 | Early version of HTTP |
| HTTP/1.1 | Persistent connections and widely deployed HTTP |
| HTTP/2 | Multiplexed streams and binary framing |
| HTTP/3 | HTTP over QUIC, using UDP |

cURL can request a particular HTTP version when supported by the installed build and server.

### 🖆 Force HTTP/1.1

```bash
curl --http1.1 https://example.com
```

### 🖆 Request HTTP/2

```bash
curl --http2 https://example.com
```

### 🖆 Request HTTP/3

```bash
curl --http3 https://example.com
```

HTTP/3 support depends on the cURL build, its QUIC implementation, and the server.

Check the negotiated HTTP version:

```bash
curl --silent \
  --output /dev/null \
  --write-out "HTTP Version: %{http_version}\n" \
  https://example.com
```

# 🗁 Conditional HTTP Requests

Conditional requests allow clients to retrieve resources efficiently.

### 🖆 Using If-Modified-Since

```bash
curl \
  --header "If-Modified-Since: Wed, 21 Oct 2015 07:28:00 GMT" \
  --include \
  https://example.com/resource
```

If the resource has not changed since the specified date, the server may return `304 Not Modified`.

### 🖆 Using If-None-Match

```bash
curl \
  --header 'If-None-Match: "abc123"' \
  --include \
  https://example.com/resource
```

The server compares the supplied entity tag with the current representation.

A `304 Not Modified` response allows the client to reuse a previously cached representation.

# 🗁 CORS and HTTP Requests

Cross-Origin Resource Sharing (CORS) is a browser security mechanism that controls whether a web page can access resources from another origin.

cURL is not a browser and does not enforce browser CORS restrictions.

You can inspect CORS-related response headers:

```bash
curl --include \
  --header "Origin: https://frontend.example.com" \
  https://api.example.com/users
```

Common CORS response headers include:

| Header | Purpose |
|---|---|
| `Access-Control-Allow-Origin` | Specifies permitted origins |
| `Access-Control-Allow-Methods` | Specifies permitted HTTP methods |
| `Access-Control-Allow-Headers` | Specifies permitted request headers |
| `Access-Control-Allow-Credentials` | Indicates whether credentials are allowed |
| `Access-Control-Max-Age` | Controls preflight response caching |

### 🖆 Test a Preflight Request

Browsers may send an OPTIONS preflight request before certain cross-origin requests.

```bash
curl --request OPTIONS \
  --include \
  --header "Origin: https://frontend.example.com" \
  --header "Access-Control-Request-Method: POST" \
  --header "Access-Control-Request-Headers: Content-Type, Authorization" \
  https://api.example.com/users
```

This helps developers inspect the server's CORS configuration.

A successful cURL request does not prove that a browser request will pass CORS checks. Browser enforcement includes additional rules.

# 🗁 Troubleshooting HTTP Requests

### 🖆 Request Returns 400 Bad Request

Check:

* Request body structure.
* Required fields.
* JSON syntax.
* Content-Type header.
* Query parameter encoding.
* API validation requirements.

### 🖆 Request Returns 401 Unauthorized

Check:

* Whether authentication is required.
* Whether the token is present.
* Whether the token has expired.
* Whether the authentication scheme is correct.
* Whether the token has the necessary scope.

### 🖆 Request Returns 403 Forbidden

Check:

* User permissions.
* API authorization rules.
* IP restrictions.
* Required roles or scopes.
* Resource-level access policies.

### 🖆 Request Returns 404 Not Found

Check:

* API base URL.
* Endpoint path.
* Resource identifier.
* API version.
* Trailing slash requirements.

### 🖆 Request Returns 405 Method Not Allowed

Check whether the API endpoint supports the selected HTTP method.

Inspect the response headers:

```bash
curl --include \
  --request OPTIONS \
  https://api.example.com/users
```

### 🖆 Request Times Out

Configure connection and total request timeouts:

```bash
curl \
  --connect-timeout 5 \
  --max-time 30 \
  https://api.example.com/users
```

The connection timeout limits the time spent establishing a connection. The maximum time limits the complete transfer.

# 🗁 Practical API Testing Workflow

A developer can use cURL to test a REST API through a repeatable sequence.

```mermaid
flowchart TD
    A["Identify API Endpoint"] --> B["Select HTTP Method"]
    B --> C["Prepare URL and Query Parameters"]
    C --> D["Add Required Headers"]
    D --> E{"Request Requires Body?"}
    E -->|Yes| F["Prepare Request Payload"]
    E -->|No| G["Send Request"]
    F --> G
    G --> H["Inspect HTTP Status"]
    H --> I["Inspect Response Headers"]
    I --> J["Validate Response Body"]
    J --> K{"Expected Result?"}
    K -->|Yes| L["Record Test Result"]
    K -->|No| M["Inspect Error and Debug"]
    M --> B
```

### 🖆 Example: Test a Public REST API

Retrieve a post:

```bash
curl --fail-with-body \
  --silent \
  --show-error \
  --header "Accept: application/json" \
  https://jsonplaceholder.typicode.com/posts/1
```

Create a post:

```bash
curl --fail-with-body \
  --request POST \
  --header "Accept: application/json" \
  --header "Content-Type: application/json" \
  --data '{"title":"HTTP Testing","body":"Created with cURL","userId":1}' \
  https://jsonplaceholder.typicode.com/posts
```

Update a post:

```bash
curl --fail-with-body \
  --request PATCH \
  --header "Content-Type: application/json" \
  --data '{"title":"Updated HTTP Testing"}' \
  https://jsonplaceholder.typicode.com/posts/1
```

Delete a post:

```bash
curl --request DELETE \
  --include \
  https://jsonplaceholder.typicode.com/posts/1
```

JSONPlaceholder is a testing service. Its write operations simulate API behavior and do not provide persistent production data changes.

# 🗁 Best Practices

* Use the HTTP method that matches the API contract.
* Encode query parameter values correctly.
* Set `Content-Type` when sending a request body.
* Set `Accept` when a particular response format is expected.
* Use HTTPS for authenticated requests.
* Check HTTP status codes and response bodies.
* Use timeouts in scripts and automated workflows.
* Handle redirects deliberately, particularly for authenticated requests.
* Avoid exposing credentials in terminal history and logs.
* Use conditional requests where caching can reduce unnecessary transfers.
* Distinguish cURL transport errors from HTTP error responses.
* Remember that cURL does not enforce browser security policies such as CORS.
* Use verbose mode for troubleshooting, but redact sensitive information before sharing logs.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Send a GET request to a public API.
* Send a HEAD request to a website.
* Display response headers and body together.
* Send a POST request containing JSON.
* Display only the HTTP status code.
* Save a response body to a file.

### 🖆 Intermediate Exercises

* Send multiple custom headers.
* Submit JSON data from a file.
* Test GET, POST, PUT, PATCH, and DELETE methods.
* Follow an HTTP redirect.
* Test a conditional request using `If-None-Match`.
* Inspect the negotiated HTTP version.
* Measure DNS, connection, TLS, and total request times.

### 🖆 Advanced Exercises

* Create a shell script that tests an API's complete CRUD workflow.
* Build a reusable cURL command for authenticated API requests.
* Test a CORS preflight request.
* Capture response headers and body into separate files.
* Implement timeout and HTTP error handling in a shell script.
* Compare HTTP/1.1 and HTTP/2 request behavior.
* Test API error handling for invalid payloads and unsupported methods.

# 🗁 Knowledge Check

* What are the main components of an HTTP request?
* What is the difference between GET and POST?
* What makes an HTTP method idempotent?
* What is the purpose of the `Content-Type` header?
* How do you send query parameters using cURL?
* What is the difference between PUT and PATCH?
* How does cURL follow redirects?
* What is the purpose of a conditional request?
* Why does cURL not enforce browser CORS restrictions?
* How can you capture response headers and body separately?
* What is the difference between connection timeout and total transfer timeout?
* How can you determine which HTTP version was negotiated?

# 🗁 References

* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [HTTP Caching — RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)
* [HTTP PATCH — RFC 5789](https://www.rfc-editor.org/rfc/rfc5789)
* [cURL Command-Line Manual](https://curl.se/docs/manpage.html)
* [MDN — HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
* [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
* [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
* [MDN — CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
