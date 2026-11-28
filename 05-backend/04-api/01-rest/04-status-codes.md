# REST API Status Codes

HTTP status codes communicate the result of an HTTP request.

When a client sends a request to a REST API, the server returns a response containing a status code that indicates whether the request succeeded, failed, or requires additional action.

For example:

```http
GET /api/users/101 HTTP/1.1
Host: api.example.com
```

Successful response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

If the requested user does not exist:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "message": "User not found"
}
```

Status codes help clients understand the outcome of requests without having to interpret arbitrary response messages.

# 🗁 What Are HTTP Status Codes?

An HTTP status code is a three-digit number included in an HTTP response status line.

Example:

```http
HTTP/1.1 200 OK
```

Components:

* `HTTP/1.1`: HTTP protocol version.
* `200`: Status code.
* `OK`: Reason phrase.

The status code communicates the general result of the request.

The reason phrase is descriptive text and is not the authoritative machine-readable result. Clients should use the numeric status code.

# 🗁 HTTP Status Code Categories

HTTP status codes are divided into five categories.

| Category | Range | Meaning |
| --- | --- | --- |
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Successful |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client error |
| 5xx | 500–599 | Server error |

Each category represents a different class of response.

<text weight="semibold">Informational responses (1xx)</text>

The request has been received and the process is continuing.

<text weight="semibold">Successful responses (2xx)</text>

The request was successfully received, understood, and accepted.

<text weight="semibold">Redirection responses (3xx)</text>

Additional action is required to complete the request, often involving a different resource location or cached representation.

<text weight="semibold">Client error responses (4xx)</text>

The server cannot or will not process the request because of an issue associated with the request.

<text weight="semibold">Server error responses (5xx)</text>

The server failed to fulfill an apparently valid request.

# 🗁 1xx Informational Status Codes

Informational status codes indicate that the server has received the request and the process is continuing.

They are intermediate responses rather than final request outcomes.

# 🗁 100 Continue

The `100 Continue` response indicates that the initial portion of a request has been received and the client may continue sending the request body.

Example:

```http
HTTP/1.1 100 Continue
```

A client can use the `Expect: 100-continue` request header before transmitting a large request body.

Example:

```http
POST /api/uploads HTTP/1.1
Host: api.example.com
Expect: 100-continue
Content-Length: 10485760
```

The server can inspect the request headers before the client sends the body.

# 🗁 101 Switching Protocols

The `101 Switching Protocols` response indicates that the server agrees to switch to a different protocol as requested by the client.

It is commonly associated with protocol upgrades, including the traditional HTTP/1.1 WebSocket handshake.

Example:

```http
GET /chat HTTP/1.1
Host: api.example.com
Connection: Upgrade
Upgrade: websocket
```

Possible response:

```http
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
```

After a successful upgrade, communication continues using the negotiated protocol.

# 🗁 102 Processing

The `102 Processing` status code is defined by WebDAV.

It indicates that the server has received and is processing a request but has not yet completed it.

It is an interim response rather than a final result.

# 🗁 103 Early Hints

The `103 Early Hints` response allows a server to send preliminary response headers before the final response.

It can help browsers begin loading important resources earlier.

Example:

```http
HTTP/1.1 103 Early Hints
Link: </styles.css>; rel=preload; as=style
```

The server later sends the final response.

# 🗁 2xx Successful Status Codes

Successful status codes indicate that the server successfully handled the request.

# 🗁 200 OK

The `200 OK` status code indicates that the request succeeded.

It is commonly used for GET, PUT, and PATCH requests that return a representation.

Example:

```http
GET /api/users/101 HTTP/1.1
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "John Doe"
}
```

Common use cases:

* Retrieving users.
* Retrieving products.
* Updating resources with a returned representation.
* Successfully processing operations that return a result.

# 🗁 201 Created

The `201 Created` status code indicates that a request successfully created one or more resources.

It is commonly used after POST requests.

Example:

```http
POST /api/users HTTP/1.1
Content-Type: application/json
```

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/102
```

```json
{
  "id": 102,
  "name": "Jane Doe",
  "email": "jane@example.com"
}
```

The `Location` header identifies the primary created resource.

# 🗁 202 Accepted

The `202 Accepted` status code indicates that the request has been accepted for processing but processing has not been completed.

It is useful for asynchronous operations.

Example:

```http
POST /api/reports HTTP/1.1
Content-Type: application/json
```

```json
{
  "reportType": "monthly-sales"
}
```

Response:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json
```

```json
{
  "jobId": "job_123",
  "status": "queued",
  "statusUrl": "/api/jobs/job_123"
}
```

The client can later check the processing status:

```http
GET /api/jobs/job_123
```

Important: `202 Accepted` does not guarantee that the operation will eventually succeed. It only indicates that the request was accepted for processing.

# 🗁 203 Non-Authoritative Information

The `203 Non-Authoritative Information` status code indicates that a successful response has been modified by a transforming proxy.

The response information may differ from what the origin server originally provided.

It is rarely used in typical REST API development.

# 🗁 204 No Content

The `204 No Content` status code indicates that the request succeeded and the response contains no message body.

It is commonly used after DELETE operations.

Example:

```http
DELETE /api/users/101 HTTP/1.1
```

Response:

```http
HTTP/1.1 204 No Content
```

It can also be used when an operation succeeds but no representation needs to be returned.

For example:

```http
PUT /api/users/101 HTTP/1.1
```

Response:

```http
HTTP/1.1 204 No Content
```

A `204` response must not contain response content.

# 🗁 205 Reset Content

The `205 Reset Content` status code indicates that the request succeeded and the client should reset the document view that caused the request.

For example, a client interface may reset a form after a successful submission.

Unlike `204`, its semantics explicitly communicate a reset instruction.

# 🗁 206 Partial Content

The `206 Partial Content` status code indicates that the server is returning only part of a resource in response to a range request.

It is commonly used for:

* Video streaming.
* Large file downloads.
* Resumable downloads.
* Media seeking.

Example:

```http
GET /files/video.mp4 HTTP/1.1
Range: bytes=0-999
```

Response:

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-999/5000
Content-Length: 1000
```

The response contains only the requested byte range.

# 🗁 3xx Redirection Status Codes

Redirection status codes indicate that the client needs to take additional action, often by accessing a different URL.

# 🗁 300 Multiple Choices

The `300 Multiple Choices` status code indicates that multiple representations or resource choices are available.

A client may need to select an appropriate option.

It is uncommon in typical REST API development.

# 🗁 301 Moved Permanently

The `301 Moved Permanently` status code indicates that a resource has permanently moved to another URL.

Example:

```http
GET /api/old-users HTTP/1.1
```

Response:

```http
HTTP/1.1 301 Moved Permanently
Location: /api/users
```

Clients can update their references to use the new location.

For APIs, permanent redirects should be used carefully because some clients may change POST requests into GET requests when following certain redirects.

# 🗁 302 Found

The `302 Found` status code indicates that a resource is temporarily available at another URL.

Example:

```http
HTTP/1.1 302 Found
Location: /api/temporary-resource
```

Historically, clients may change POST requests to GET when following a 302 response.

For APIs that need to preserve the original method, `307 Temporary Redirect` is often more appropriate.

# 🗁 303 See Other

The `303 See Other` status code instructs the client to retrieve another resource using GET.

Example:

```http
HTTP/1.1 303 See Other
Location: /api/orders/501
```

It is useful when a POST operation completes and the client should retrieve a separate result resource.

# 🗁 304 Not Modified

The `304 Not Modified` status code indicates that a cached representation is still valid.

It is used with conditional requests.

Example:

```http
GET /api/products/201 HTTP/1.1
If-None-Match: "product-v3"
```

If the resource has not changed, the server can respond:

```http
HTTP/1.1 304 Not Modified
ETag: "product-v3"
```

The client can reuse its cached representation.

A `304` response does not include a response body.

# 🗁 307 Temporary Redirect

The `307 Temporary Redirect` status code indicates that a resource is temporarily available at another location.

Unlike 302, the client must preserve the original HTTP method and request content when following the redirect.

Example:

```http
HTTP/1.1 307 Temporary Redirect
Location: /api/v2/users
```

If the original request was POST, the redirected request remains POST.

# 🗁 308 Permanent Redirect

The `308 Permanent Redirect` status code indicates that a resource has permanently moved.

It preserves the original HTTP method and request content when the client follows the redirect.

Example:

```http
HTTP/1.1 308 Permanent Redirect
Location: /api/v2/users
```

It is useful when an API endpoint permanently changes location but the original request semantics must remain intact.

# 🗁 4xx Client Error Status Codes

Client error status codes indicate that the server cannot or will not process a request because of an issue associated with the request.

# 🗁 400 Bad Request

The `400 Bad Request` status code indicates that the server cannot process the request because it considers the request malformed or invalid.

Example:

```http
POST /api/users HTTP/1.1
Content-Type: application/json
```

Invalid JSON:

```json
{
  "name": "John Doe",
```

Response:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "message": "Invalid JSON request body"
}
```

Common causes:

* Malformed JSON.
* Invalid request syntax.
* Invalid parameter formats.
* Missing required fields.
* Invalid request structure.

# 🗁 401 Unauthorized

The `401 Unauthorized` status code indicates that the request lacks valid authentication credentials for the requested resource.

Despite its name, this status code is associated with authentication rather than authorization.

Example:

```http
GET /api/profile HTTP/1.1
```

Response:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
Content-Type: application/json
```

```json
{
  "message": "Authentication is required"
}
```

Common causes:

* Missing access token.
* Invalid access token.
* Expired access token.
* Invalid authentication credentials.

A server generating a 401 response must provide an appropriate `WWW-Authenticate` challenge.

# 🗁 403 Forbidden

The `403 Forbidden` status code indicates that the server understood the request but refuses to fulfill it.

The client may be authenticated but lack the necessary permissions.

Example:

```http
DELETE /api/users/101 HTTP/1.1
Authorization: Bearer valid-token
```

Response:

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json
```

```json
{
  "message": "You do not have permission to delete this user"
}
```

Common causes:

* Insufficient permissions.
* Missing required role.
* Restricted resource access.
* Authorization policy rejection.

**401 vs 403**

| Status | Meaning |
| --- | --- |
| 401 | Valid authentication credentials are missing or not accepted |
| 403 | The server refuses the request |

A server may intentionally use 404 instead of 403 when revealing the existence of a protected resource would expose sensitive information.

# 🗁 404 Not Found

The `404 Not Found` status code indicates that the server cannot find a current representation of the target resource or is unwilling to disclose that one exists.

Example:

```http
GET /api/users/999 HTTP/1.1
```

Response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "message": "User not found"
}
```

Common causes:

* Resource does not exist.
* Incorrect resource identifier.
* Invalid URL path.
* Resource is intentionally hidden.

# 🗁 405 Method Not Allowed

The `405 Method Not Allowed` status code indicates that the request method is recognized by the server but is not supported for the target resource.

Example:

```http
DELETE /api/users HTTP/1.1
```

Response:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
```

```json
{
  "message": "DELETE is not supported for this resource"
}
```

The response must include an `Allow` header listing the methods supported by the target resource.

# 🗁 406 Not Acceptable

The `406 Not Acceptable` status code indicates that the server cannot provide a response representation matching the client's acceptable media types.

Example:

```http
GET /api/users HTTP/1.1
Accept: application/xml
```

If the API only supports JSON, it may return:

```http
HTTP/1.1 406 Not Acceptable
```

The client can retry using a supported media type:

```http
Accept: application/json
```

# 🗁 407 Proxy Authentication Required

The `407 Proxy Authentication Required` status code indicates that authentication with an intermediary proxy is required.

It is similar to 401 but applies to proxy authentication.

Example:

```http
HTTP/1.1 407 Proxy Authentication Required
Proxy-Authenticate: Basic realm="Corporate Proxy"
```

It is primarily relevant to network proxy infrastructure.

# 🗁 408 Request Timeout

The `408 Request Timeout` status code indicates that the server did not receive a complete request within the time it was prepared to wait.

Example:

```http
HTTP/1.1 408 Request Timeout
```

Possible causes:

* Slow client connections.
* Interrupted request transmission.
* Incomplete request bodies.
* Network problems.

# 🗁 409 Conflict

The `409 Conflict` status code indicates that the request conflicts with the current state of the target resource.

Example:

```http
POST /api/users HTTP/1.1
Content-Type: application/json
```

```json
{
  "email": "john@example.com"
}
```

Response:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "message": "A user with this email already exists"
}
```

Other examples:

* Attempting to modify a resource with a stale version.
* Attempting an operation that violates a business constraint.
* Trying to delete a resource that has dependent records.

# 🗁 410 Gone

The `410 Gone` status code indicates that the target resource is no longer available and that the condition is likely permanent.

Example:

```http
GET /api/legacy-products/201 HTTP/1.1
```

Response:

```http
HTTP/1.1 410 Gone
Content-Type: application/json
```

```json
{
  "message": "This resource has been permanently removed"
}
```

Unlike 404, 410 communicates that the resource was intentionally removed and is not expected to return.

# 🗁 411 Length Required

The `411 Length Required` status code indicates that the server refuses to accept a request without a defined `Content-Length`.

Example:

```http
HTTP/1.1 411 Length Required
```

It is associated with servers that require explicit message-length information for certain requests.

# 🗁 412 Precondition Failed

The `412 Precondition Failed` status code indicates that one or more request preconditions evaluated to false.

It is commonly used with conditional requests.

Example:

```http
PUT /api/products/201 HTTP/1.1
If-Match: "version-5"
Content-Type: application/json
```

If the current resource version does not match the supplied ETag:

```http
HTTP/1.1 412 Precondition Failed
```

This helps prevent lost updates when multiple clients modify the same resource.

# 🗁 413 Content Too Large

The `413 Content Too Large` status code indicates that the request content exceeds the size limit the server is willing or able to process.

Example:

```http
HTTP/1.1 413 Content Too Large
Content-Type: application/json
```

```json
{
  "message": "Uploaded file exceeds the maximum allowed size"
}
```

Common use cases:

* File uploads.
* Large JSON payloads.
* Excessively large request bodies.

# 🗁 414 URI Too Long

The `414 URI Too Long` status code indicates that the request target URI is longer than the server is willing to interpret.

For example, extremely long query strings can exceed server or intermediary limits.

# 🗁 415 Unsupported Media Type

The `415 Unsupported Media Type` status code indicates that the server refuses to process the request content because its media type or content encoding is unsupported.

Example:

```http
POST /api/users HTTP/1.1
Content-Type: text/plain
```

If the endpoint requires JSON:

```http
HTTP/1.1 415 Unsupported Media Type
Content-Type: application/json
```

```json
{
  "message": "Only application/json is supported"
}
```

# 🗁 416 Range Not Satisfiable

The `416 Range Not Satisfiable` status code indicates that the requested range cannot be supplied.

Example:

```http
GET /files/video.mp4 HTTP/1.1
Range: bytes=9000-10000
```

If the resource is only 5000 bytes long, the server cannot provide that range.

A response may include:

```http
HTTP/1.1 416 Range Not Satisfiable
Content-Range: bytes */5000
```

# 🗁 417 Expectation Failed

The `417 Expectation Failed` status code indicates that the server cannot meet the expectations specified in the request's `Expect` header.

Example:

```http
POST /api/uploads HTTP/1.1
Expect: 100-continue
```

A server that cannot satisfy the expectation may reject the request.

# 🗁 418 I'm a Teapot

The `418 I'm a Teapot` status code originated as an April Fools' joke in RFC 2324.

It is not a normal application API error code.

It is sometimes used humorously in developer demonstrations, but production APIs should generally use meaningful standard status codes.

# 🗁 421 Misdirected Request

The `421 Misdirected Request` status code indicates that the request was directed to a server that cannot produce a response for the requested origin.

It can be relevant in HTTP/2 connection reuse scenarios and virtual hosting.

# 🗁 422 Unprocessable Content

The `422 Unprocessable Content` status code indicates that the server understands the content type and syntax of the request, but cannot process the contained instructions.

Example:

```http
POST /api/users HTTP/1.1
Content-Type: application/json
```

```json
{
  "name": "",
  "email": "invalid-email"
}
```

Response:

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/json
```

```json
{
  "message": "Validation failed",
  "errors": {
    "name": [
      "Name is required"
    ],
    "email": [
      "Email address is invalid"
    ]
  }
}
```

A common distinction is:

* `400`: The request is malformed or otherwise invalid.
* `422`: The request is syntactically valid but its instructions or content cannot be processed.

The exact boundary depends on the API's documented validation policy.

# 🗁 423 Locked

The `423 Locked` status code is defined by WebDAV.

It indicates that the target resource is locked and cannot currently be accessed or modified in the requested way.

# 🗁 424 Failed Dependency

The `424 Failed Dependency` status code is defined by WebDAV.

It indicates that an operation failed because another required operation failed.

# 🗁 425 Too Early

The `425 Too Early` status code indicates that the server is unwilling to process a request that might be replayed.

It is associated with early data transmission in TLS 1.3.

# 🗁 426 Upgrade Required

The `426 Upgrade Required` status code indicates that the server refuses the request using the current protocol and requires the client to upgrade.

Example:

```http
HTTP/1.1 426 Upgrade Required
Upgrade: HTTP/2.0
Connection: Upgrade
```

# 🗁 428 Precondition Required

The `428 Precondition Required` status code indicates that the server requires a conditional request.

It can help prevent lost updates.

Example:

```http
HTTP/1.1 428 Precondition Required
Content-Type: application/json
```

```json
{
  "message": "An If-Match header is required"
}
```

A client may need to retrieve the current resource ETag and submit it with an update request.

# 🗁 429 Too Many Requests

The `429 Too Many Requests` status code indicates that the client has sent too many requests within a specified period.

It is commonly used for rate limiting.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
Content-Type: application/json
```

```json
{
  "message": "Too many requests. Try again later."
}
```

The `Retry-After` header can indicate when the client should retry.

# 🗁 431 Request Header Fields Too Large

The `431 Request Header Fields Too Large` status code indicates that the server refuses to process the request because its header fields are too large.

Possible causes:

* Excessively large cookies.
* Oversized authorization headers.
* Too many request headers.

# 🗁 451 Unavailable For Legal Reasons

The `451 Unavailable For Legal Reasons` status code indicates that access to the resource is denied because of legal requirements.

It can be used when content is restricted due to a legal demand or regulation.

# 🗁 5xx Server Error Status Codes

Server error status codes indicate that the server failed to fulfill an apparently valid request.

# 🗁 500 Internal Server Error

The `500 Internal Server Error` status code indicates that the server encountered an unexpected condition that prevented it from fulfilling the request.

Example:

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

```json
{
  "message": "An unexpected server error occurred"
}
```

Common causes:

* Unhandled application exceptions.
* Programming errors.
* Unexpected database failures.
* Invalid internal state.
* Unexpected dependency failures.

Production APIs should avoid exposing stack traces and sensitive implementation details.

# 🗁 501 Not Implemented

The `501 Not Implemented` status code indicates that the server does not support the functionality required to fulfill the request.

It is generally associated with unsupported functionality or HTTP methods that the server does not recognize or implement.

It differs from `405 Method Not Allowed`, which indicates that the method is recognized but unsupported for the target resource.

# 🗁 502 Bad Gateway

The `502 Bad Gateway` status code indicates that a server acting as a gateway or proxy received an invalid response from an upstream server.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
Backend Service
  |
  X
Invalid upstream response
```

Possible causes:

* Upstream service failure.
* Invalid upstream response.
* Proxy configuration problems.
* Network communication failures.

# 🗁 503 Service Unavailable

The `503 Service Unavailable` status code indicates that the server is temporarily unable to handle the request.

Common causes:

* Server overload.
* Maintenance.
* Temporary service unavailability.
* Insufficient capacity.
* Temporary dependency unavailability.

Example:

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 120
Content-Type: application/json
```

```json
{
  "message": "Service temporarily unavailable"
}
```

# 🗁 504 Gateway Timeout

The `504 Gateway Timeout` status code indicates that a server acting as a gateway or proxy did not receive a timely response from an upstream server.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
Backend Service
  |
  X
Response timeout
```

Possible causes:

* Slow backend processing.
* Database query delays.
* Network timeouts.
* Unresponsive upstream services.

# 🗁 505 HTTP Version Not Supported

The `505 HTTP Version Not Supported` status code indicates that the server does not support the HTTP version used in the request.

# 🗁 506 Variant Also Negotiates

The `506 Variant Also Negotiates` status code indicates an internal server configuration error involving transparent content negotiation.

# 🗁 507 Insufficient Storage

The `507 Insufficient Storage` status code is defined by WebDAV.

It indicates that the server cannot complete the operation because it lacks sufficient storage.

# 🗁 508 Loop Detected

The `508 Loop Detected` status code is defined by WebDAV.

It indicates that the server detected an infinite loop while processing a request.

# 🗁 510 Not Extended

The `510 Not Extended` status code is associated with an extension framework that is no longer part of the current core HTTP status code registry.

It is rarely relevant to modern REST API development.

# 🗁 511 Network Authentication Required

The `511 Network Authentication Required` status code indicates that the client needs to authenticate to gain network access.

It is commonly associated with captive portals.

It is not intended for ordinary application-level authentication.

# 🗁 Common REST API Status Codes

Most backend API development frequently uses a smaller subset of HTTP status codes.

| Status | Name | Typical Use |
| --- | --- | --- |
| 200 | OK | Successful retrieval or update |
| 201 | Created | Resource creation |
| 202 | Accepted | Asynchronous processing |
| 204 | No Content | Successful operation without response body |
| 301 | Moved Permanently | Permanent redirect |
| 304 | Not Modified | Cached representation remains valid |
| 400 | Bad Request | Invalid or malformed request |
| 401 | Unauthorized | Authentication required or invalid |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 405 | Method Not Allowed | Unsupported method for resource |
| 409 | Conflict | Resource state conflict |
| 412 | Precondition Failed | Conditional request failed |
| 413 | Content Too Large | Request exceeds size limit |
| 415 | Unsupported Media Type | Unsupported request content type |
| 422 | Unprocessable Content | Content cannot be processed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Temporary service failure |
| 504 | Gateway Timeout | Upstream response timeout |

# 🗁 Choosing the Correct Status Code

Select a status code according to the actual result of the request.

| Situation | Recommended Status |
| --- | --- |
| User successfully retrieved | 200 |
| User successfully created | 201 |
| Report accepted for background processing | 202 |
| Resource successfully deleted without response body | 204 |
| Request body is malformed | 400 |
| Authentication credentials are missing or invalid | 401 |
| Authenticated user lacks permission | 403 |
| Requested resource does not exist | 404 |
| Method is unsupported for the endpoint | 405 |
| Duplicate resource violates a business constraint | 409 |
| Conditional update fails | 412 |
| Request body exceeds configured limit | 413 |
| Unsupported content type | 415 |
| Input fails semantic validation | 422 |
| Rate limit exceeded | 429 |
| Unexpected application failure | 500 |
| Upstream service returns an invalid response | 502 |
| Service temporarily unavailable | 503 |
| Upstream service does not respond in time | 504 |

The API should document its status code conventions so clients can handle responses consistently.

# 🗁 Consistent API Error Responses

A well-designed API should return consistent error structures.

For example:

```json
{
  "statusCode": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "details": [
    {
      "field": "email",
      "message": "Email address is invalid"
    },
    {
      "field": "name",
      "message": "Name is required"
    }
  ]
}
```

Another endpoint should use the same general structure:

```json
{
  "statusCode": 404,
  "error": "Not Found",
  "message": "Product not found",
  "details": []
}
```

A consistent error response helps frontend applications and API consumers implement reusable error handling.

Avoid exposing:

* Database credentials.
* Stack traces.
* Internal file paths.
* SQL statements.
* Private infrastructure details.
* Sensitive user information.

# 🗁 Status Codes in Express

Express provides the `res.status()` method to set the HTTP response status code.

Example:

```javascript
import express from "express";

const app = express();

app.use(express.json());

const users = [
  {
    id: 1,
    name: "John Doe",
  },
];

// 200 OK
app.get("/api/users", (req, res) => {
  res.status(200).json(users);
});

// 201 Created
app.post("/api/users", (req, res) => {
  const user = {
    id: users.length + 1,
    name: req.body.name,
  };

  users.push(user);

  res.status(201).json(user);
});

// 404 Not Found
app.get("/api/users/:id", (req, res) => {
  const user = users.find(
    (item) => item.id === Number(req.params.id)
  );

  if (!user) {
    return res.status(404).json({
      statusCode: 404,
      error: "Not Found",
      message: "User not found",
    });
  }

  res.status(200).json(user);
});

// 204 No Content
app.delete("/api/users/:id", (req, res) => {
  const index = users.findIndex(
    (item) => item.id === Number(req.params.id)
  );

  if (index === -1) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  users.splice(index, 1);

  res.status(204).end();
});

// 500 Internal Server Error
app.get("/api/error", (req, res, next) => {
  next(new Error("Unexpected failure"));
});

// Centralized error handler
app.use((err, req, res, next) => {
  console.error(err);

  if (res.headersSent) {
    return next(err);
  }

  res.status(500).json({
    statusCode: 500,
    error: "Internal Server Error",
    message: "An unexpected server error occurred",
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

This example demonstrates:

* Successful responses.
* Resource creation.
* Missing resource handling.
* Empty responses.
* Centralized error handling.

In a production application, distinguish expected operational errors from unexpected programming failures and map them to appropriate status codes.

# 🗁 Status Codes in NestJS

NestJS provides built-in HTTP exceptions that automatically produce appropriate status codes.

Example:

```typescript
import {
  Controller,
  Get,
  NotFoundException,
  Post,
  Body,
  HttpCode,
} from "@nestjs/common";

@Controller("users")
export class UsersController {
  private readonly users = [
    {
      id: 1,
      name: "John Doe",
    },
  ];

  @Get()
  findAll() {
    return this.users;
  }

  @Get(":id")
  findOne() {
    const user = this.users.find(
      (item) => item.id === 999
    );

    if (!user) {
      throw new NotFoundException("User not found");
    }

    return user;
  }

  @Post()
  create(@Body() body: { name: string }) {
    const user = {
      id: this.users.length + 1,
      name: body.name,
    };

    this.users.push(user);

    return user;
  }

  @Post("validate")
  @HttpCode(202)
  validate() {
    return {
      message: "Request accepted for processing",
    };
  }
}
```

NestJS provides exception classes such as:

* `BadRequestException`.
* `UnauthorizedException`.
* `ForbiddenException`.
* `NotFoundException`.
* `MethodNotAllowedException`.
* `ConflictException`.
* `UnprocessableEntityException`.
* `TooManyRequestsException`.
* `InternalServerErrorException`.
* `ServiceUnavailableException`.

These exceptions simplify HTTP error handling.

# 🗁 Testing HTTP Status Codes

Status codes should be tested as part of API testing.

Example using a Jest-style integration test with Supertest:

```typescript
import request from "supertest";
import { app } from "./app";

describe("Users API", () => {
  it("should return 200 when retrieving users", async () => {
    const response = await request(app)
      .get("/api/users");

    expect(response.status).toBe(200);
  });

  it("should return 201 when creating a user", async () => {
    const response = await request(app)
      .post("/api/users")
      .send({
        name: "Jane Doe",
        email: "jane@example.com",
      });

    expect(response.status).toBe(201);
  });

  it("should return 404 when a user does not exist", async () => {
    const response = await request(app)
      .get("/api/users/999999");

    expect(response.status).toBe(404);
  });
});
```

The example assumes an Express application instance is exported from `app.ts` and that the testing environment is configured.

Important status code test cases include:

* Successful requests.
* Invalid request bodies.
* Missing resources.
* Missing authentication.
* Insufficient permissions.
* Duplicate resources.
* Unsupported HTTP methods.
* Rate-limit violations.
* Unexpected server failures.

# 🗁 Status Code Best Practices

* Return status codes that accurately describe the request outcome.
* Use 200 for successful operations that return a representation.
* Use 201 when a resource is created.
* Use 202 for accepted asynchronous processing.
* Use 204 when success requires no response body.
* Use 400 for malformed or invalid requests.
* Use 401 for missing or invalid authentication credentials.
* Use 403 when the request is refused.
* Use 404 when a resource cannot be found or its existence is intentionally concealed.
* Use 409 for conflicts with current resource state.
* Use 422 for syntactically valid content that cannot be processed.
* Use 429 for rate limiting.
* Use 500 for unexpected internal failures.
* Use 503 for temporary service unavailability.
* Keep error response structures consistent.
* Never expose sensitive internal information.
* Document endpoint-specific status codes.
* Test status codes during API integration testing.

# 🗁 Common Status Code Mistakes

**Returning 200 for every response**

An API should not use 200 for missing resources, authentication failures, or server errors.

**Confusing 401 and 403**

401 concerns authentication credentials, while 403 indicates refusal to fulfill a request.

**Using 404 for every error**

A missing resource is different from invalid input or insufficient permissions.

**Returning 201 without creating a resource**

201 should indicate successful resource creation.

**Returning a body with 204**

A 204 response must not include response content.

**Using 500 for expected validation failures**

Invalid client input should generally produce an appropriate 4xx response.

**Treating 202 as completed processing**

202 means accepted for processing, not necessarily completed successfully.

**Ignoring redirect method semantics**

301 and 302 can involve method changes when followed by clients. Use 307 or 308 when preserving the original method is required.

# 🗁 Practical Exercises

**Exercise: Choose the Correct Status Code**

Determine the appropriate status code for each situation:

* A user is retrieved successfully.
* A new product is created.
* An order is accepted for background processing.
* A product is successfully deleted without returning a body.
* The request contains invalid JSON.
* The access token is missing.
* The user lacks permission to delete an order.
* The requested product does not exist.
* A duplicate email violates a uniqueness constraint.
* The client exceeds the API rate limit.
* The database is temporarily unavailable.
* An upstream service does not respond in time.

**Exercise: Implement an Error Response Format**

Create a consistent JSON error format containing:

* `statusCode`.
* `error`.
* `message`.
* `details`.

Use it for validation errors, missing resources, authentication failures, and server errors.

**Exercise: Build a Status Code Reference**

Create a table documenting every status code used by your API.

Include:

* Status code.
* Description.
* Applicable endpoints.
* Conditions that trigger it.
* Example response.

**Exercise: Test API Error Scenarios**

Use Postman, Insomnia, or automated tests to verify:

* 1.
* 1.
* 1.
* 1.
* 1.
* 1.
* 1.
* 1.
* 1.
* 1.
* 1.
* 1.

**Exercise: Handle Asynchronous Operations**

Create an endpoint that starts a background job.

Return 202 with a job identifier, then implement another endpoint that reports the job's current status.

# 🗁 Key Takeaways

* HTTP status codes communicate the outcome of HTTP requests.
* Status codes are grouped into five categories.
* 2xx indicates successful processing.
* 3xx indicates redirection or additional action.
* 4xx indicates a client-related request problem.
* 5xx indicates a server-side failure.
* 200 is commonly used for successful retrieval and updates.
* 201 indicates resource creation.
* 202 indicates acceptance for asynchronous processing.
* 204 indicates success without response content.
* 400 indicates a malformed or invalid request.
* 401 concerns authentication.
* 403 indicates refusal to fulfill a request.
* 404 indicates that a resource cannot be found or disclosed.
* 409 indicates a resource-state conflict.
* 422 indicates content that cannot be processed.
* 429 indicates excessive request frequency.
* 500 indicates an unexpected internal failure.
* Consistent status codes and error formats make APIs easier to integrate, debug, and maintain.
