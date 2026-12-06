# HTTP 4xx Client Error Status Codes

HTTP `4xx` status codes indicate that a request cannot be fulfilled because of an issue associated with the client request.

These errors commonly occur when a request contains invalid data, authentication is missing, access is forbidden, a resource cannot be found, or the client exceeds an allowed request rate.

HTTP `4xx` responses are essential for API development, frontend error handling, authentication, authorization, validation, and application security.

# 🗁 Overview of 4xx Status Codes

| Status Code | Status Message | Description |
|---|---|---|
| 400 | Bad Request | The server cannot process the request because of a client-side error. |
| 401 | Unauthorized | The request lacks valid authentication credentials. |
| 402 | Payment Required | Reserved for future use; sometimes used by payment-related applications. |
| 403 | Forbidden | The server understands the request but refuses to fulfill it. |
| 404 | Not Found | The requested resource could not be found. |
| 405 | Method Not Allowed | The request method is not supported for the target resource. |
| 406 | Not Acceptable | The server cannot provide a response representation acceptable to the client. |
| 407 | Proxy Authentication Required | Authentication is required by an intermediary proxy. |
| 408 | Request Timeout | The server did not receive a complete request within the time it was prepared to wait. |
| 409 | Conflict | The request conflicts with the current state of the target resource. |
| 410 | Gone | The requested resource is no longer available and this condition is likely permanent. |
| 411 | Length Required | The server refuses the request without a defined content length. |
| 412 | Precondition Failed | One or more request preconditions evaluated to false. |
| 413 | Content Too Large | The request content is larger than the server is willing or able to process. |
| 414 | URI Too Long | The request URI is longer than the server is willing to interpret. |
| 415 | Unsupported Media Type | The server does not support the format of the request content. |
| 416 | Range Not Satisfiable | The requested range cannot be fulfilled. |
| 417 | Expectation Failed | The server cannot meet the requirements of the `Expect` request header. |
| 418 | Unused | Reserved and unused by the HTTP standard. |
| 421 | Misdirected Request | The request was directed to a server that cannot produce a response. |
| 422 | Unprocessable Content | The request content is syntactically correct but cannot be processed semantically. |
| 423 | Locked | The requested resource is locked. |
| 424 | Failed Dependency | The request failed because a dependent operation failed. |
| 425 | Too Early | The server is unwilling to process a request that might be replayed. |
| 426 | Upgrade Required | The server refuses the request using the current protocol and requires a protocol upgrade. |
| 428 | Precondition Required | The server requires the request to be conditional. |
| 429 | Too Many Requests | The client has sent too many requests within a given period. |
| 431 | Request Header Fields Too Large | The server refuses the request because its header fields are too large. |
| 451 | Unavailable For Legal Reasons | The requested resource is unavailable because of legal restrictions. |

# 🗁 Characteristics of Client Error Responses

* `4xx` status codes indicate a client-related request problem.
* The request may contain invalid syntax, invalid parameters, or unsupported content.
* Authentication or authorization may be required.
* The requested resource may not exist or may no longer be available.
* Rate limits and request-size restrictions may prevent successful processing.
* Error responses should provide useful information without exposing sensitive internal details.
* Clients should correct the request before retrying when the error is caused by invalid input.
* Some errors are temporary or conditional, so retry behavior depends on the specific status code.

# 🗁 400 Bad Request

<badge color="danger">400 Bad Request</badge>

The `400 Bad Request` status code indicates that the server cannot process the request because of a client-side error.

The request may contain malformed syntax, invalid parameters, invalid headers, or data that the server cannot interpret.

# 🗁 Common Causes

* Invalid JSON syntax.
* Missing required parameters.
* Incorrect request structure.
* Invalid query parameters.
* Malformed HTTP headers.
* Invalid request encoding.
* Incorrect data types.
* Invalid request formatting.

### 🖆 Example: Invalid JSON Request

Request:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
```

The JSON body is incomplete because it does not contain a closing brace.

Response:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "Bad Request",
  "message": "Invalid JSON request body."
}
```

### 🖆 Example: Express.js Validation

```javascript
app.post("/api/users", (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      error: "Bad Request",
      message: "Name and email are required."
    });
  }

  return res.status(201).json({
    message: "User created successfully."
  });
});
```

# 🗁 Troubleshooting

* Validate JSON before sending it.
* Check required request parameters.
* Inspect request headers and content types.
* Verify the expected API request structure.
* Check frontend form validation.
* Review server-side request parsing errors.

# 🗁 401 Unauthorized

<badge color="danger">401 Unauthorized</badge>

The `401 Unauthorized` status code indicates that the request lacks valid authentication credentials.

Despite its name, this status code primarily concerns authentication rather than authorization.

The server may return `401` when authentication credentials are missing, invalid, expired, or otherwise unacceptable.

A `401` response generally includes a `WWW-Authenticate` header containing an authentication challenge.

# 🗁 Common Causes

* Missing authentication token.
* Invalid username or password.
* Expired access token.
* Invalid API key.
* Incorrect authentication scheme.
* Malformed authorization header.
* Invalid session credentials.

### 🖆 Example: Missing Authentication

Request:

```http
GET /api/profile HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api"
Content-Type: application/json

{
  "error": "Unauthorized",
  "message": "Authentication is required."
}
```

### 🖆 Example: Bearer Token Authentication

Request:

```http
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
```

A successful authentication may result in:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 101,
  "name": "John Doe"
}
```

# 🗁 Authentication vs Authorization

| Concept | Meaning | Related Status |
|---|---|---|
| Authentication | Verifying who the user is. | `401 Unauthorized` |
| Authorization | Determining what the user is allowed to access. | `403 Forbidden` |

# 🗁 Troubleshooting

* Verify that authentication credentials are included.
* Check whether the access token has expired.
* Confirm the authentication scheme.
* Validate API key configuration.
* Check token issuer, audience, and signature where applicable.
* Refresh expired tokens when supported.
* Inspect authentication middleware and server logs.

# 🗁 402 Payment Required

The `402 Payment Required` status code is reserved for future use by the HTTP specification.

Some applications use it as an application-specific response for payment-related restrictions, but its exact meaning is not standardized for general payment processing.

# 🗁 Common Application-Specific Uses

* Subscription restrictions.
* Account billing requirements.
* Payment authorization workflows.
* Usage-based service limitations.
* Access to premium features.

### 🖆 Example

```http
HTTP/1.1 402 Payment Required
Content-Type: application/json

{
  "error": "Payment Required",
  "message": "An active subscription is required."
}
```

# 🗁 Important Considerations

* `402` is reserved in HTTP semantics.
* Payment-related applications may assign their own meaning to it.
* Application-specific behavior should be documented.
* It should not be assumed that every payment system uses `402`.
* Payment processing outcomes should be represented according to the application's API contract.

# 🗁 403 Forbidden

<badge color="danger">403 Forbidden</badge>

The `403 Forbidden` status code indicates that the server understands the request but refuses to fulfill it.

The client may be authenticated successfully but lack the necessary permission to access the requested resource.

A server may also return `403` without requiring authentication when access is prohibited.

# 🗁 Common Causes

* Insufficient user permissions.
* Restricted administrative resources.
* Role-based access restrictions.
* IP address restrictions.
* File or directory permission problems.
* Security policy restrictions.
* Access denied by a web application firewall.

### 🖆 Example

Request:

```http
GET /api/admin/users HTTP/1.1
Host: example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Response:

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "error": "Forbidden",
  "message": "You do not have permission to access this resource."
}
```

### 🖆 Example: Express.js Authorization

```javascript
function requireAdmin(req, res, next) {
  if (!req.user || req.user.role !== "admin") {
    return res.status(403).json({
      error: "Forbidden",
      message: "Administrator access is required."
    });
  }

  next();
}

app.get("/api/admin/users", requireAdmin, (req, res) => {
  return res.json({
    users: []
  });
});
```

# 🗁 Troubleshooting

* Check user roles and permissions.
* Verify resource ownership.
* Inspect authorization middleware.
* Review filesystem permissions where applicable.
* Check firewall and access-control policies.
* Verify whether the authenticated user has the required privileges.

# 🗁 Important Difference: 401 vs 403

| Status Code | Meaning | Typical Solution |
|---|---|---|
| `401` | Valid authentication is missing or unsuccessful. | Authenticate or refresh credentials. |
| `403` | The request is understood but access is refused. | Obtain the required permission. |

# 🗁 404 Not Found

<badge color="danger">404 Not Found</badge>

The `404 Not Found` status code indicates that the server cannot find the requested resource.

The resource may not exist, may have been deleted, or may not be available at the requested URL.

# 🗁 Common Causes

* Incorrect URL.
* Missing API endpoint.
* Deleted resource.
* Incorrect route configuration.
* Typographical errors in resource identifiers.
* Incorrect frontend links.
* Resource not available on the requested server.

### 🖆 Example

Request:

```http
GET /api/users/999 HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "Not Found",
  "message": "The requested user does not exist."
}
```

### 🖆 Example: Express.js

```javascript
app.get("/api/users/:id", async (req, res) => {
  const user = await findUserById(req.params.id);

  if (!user) {
    return res.status(404).json({
      error: "Not Found",
      message: "User not found."
    });
  }

  return res.json(user);
});
```

# 🗁 Troubleshooting

* Verify the requested URL.
* Check API route definitions.
* Confirm that the resource exists.
* Validate resource identifiers.
* Inspect database records.
* Check reverse proxy routing.
* Review application logs.

# 🗁 Important Considerations

* `404` can indicate that a resource does not exist or that the server is unwilling to disclose its existence.
* A server may use `404` instead of `403` to avoid revealing protected resource information.
* Do not return `404` for every application error.
* Use `410 Gone` when a resource is known to be permanently unavailable and that condition should be communicated.

# 🗁 405 Method Not Allowed

The `405 Method Not Allowed` status code indicates that the request method is known by the server but is not supported by the target resource.

For example, an endpoint may support GET requests but reject DELETE requests.

A `405` response must include an `Allow` header listing the methods supported by the target resource.

# 🗁 Common Causes

* Using POST on a GET-only endpoint.
* Using PUT on a read-only resource.
* Sending DELETE to an unsupported route.
* Incorrect frontend HTTP method.
* API method restrictions.
* Incorrect server route configuration.

### 🖆 Example

Request:

```http
DELETE /api/users/101 HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
Content-Type: application/json

{
  "error": "Method Not Allowed",
  "message": "DELETE is not supported for this resource."
}
```

### 🖆 Example: Express.js

```javascript
app.get("/api/users", (req, res) => {
  return res.json({
    users: []
  });
});

app.post("/api/users", (req, res) => {
  return res.status(201).json({
    message: "User created."
  });
});
```

If a method is not implemented for a resource, the application or framework should return an appropriate `405` response and supported-method information.

# 🗁 Troubleshooting

* Verify the HTTP method.
* Check API documentation.
* Inspect route definitions.
* Confirm supported methods.
* Review reverse proxy method restrictions.
* Check whether CORS preflight handling is being confused with method support.

# 🗁 406 Not Acceptable

The `406 Not Acceptable` status code indicates that the server cannot provide a response representation matching the client's acceptable representation preferences.

These preferences are commonly communicated through request headers such as `Accept`, `Accept-Language`, and `Accept-Encoding`.

# 🗁 Common Causes

* Unsupported response media type.
* Unsupported language preference.
* Unsupported content encoding.
* Strict content negotiation requirements.
* API client requesting an unavailable representation.

### 🖆 Example

Request:

```http
GET /api/users HTTP/1.1
Host: example.com
Accept: application/xml
```

If the server can only provide JSON and cannot provide an acceptable alternative, it may return:

```http
HTTP/1.1 406 Not Acceptable
Content-Type: application/json

{
  "error": "Not Acceptable",
  "message": "The requested response representation is unavailable."
}
```

# 🗁 Troubleshooting

* Inspect the `Accept` header.
* Check supported response media types.
* Verify language negotiation.
* Review content negotiation configuration.
* Request a supported representation, such as `application/json`.

# 🗁 407 Proxy Authentication Required

The `407 Proxy Authentication Required` status code indicates that the client must authenticate with an intermediary proxy before the request can proceed.

It is similar to `401 Unauthorized`, but authentication is required by a proxy rather than the origin server.

A `407` response must include a `Proxy-Authenticate` header.

### 🖆 Example

```http
HTTP/1.1 407 Proxy Authentication Required
Proxy-Authenticate: Basic realm="Corporate Proxy"
Content-Type: text/plain

Proxy authentication is required.
```

# 🗁 Important Headers

| Header | Purpose |
|---|---|
| `Proxy-Authenticate` | Identifies the authentication method required by the proxy. |
| `Proxy-Authorization` | Carries proxy authentication credentials. |

# 🗁 Troubleshooting

* Verify proxy server settings.
* Check proxy authentication credentials.
* Confirm whether the client is using the correct proxy.
* Review corporate network access policies.
* Check proxy logs and authentication configuration.

# 🗁 408 Request Timeout

The `408 Request Timeout` status code indicates that the server did not receive a complete request within the time it was prepared to wait.

It may occur when a client sends request data too slowly or fails to complete a request.

# 🗁 Common Causes

* Slow network connection.
* Incomplete request transmission.
* Client connection problems.
* Large request bodies.
* Server request timeout limits.
* Network interruptions.
* Intermediate proxy timeout behavior.

### 🖆 Example

```http
HTTP/1.1 408 Request Timeout
Content-Type: application/json

{
  "error": "Request Timeout",
  "message": "The server did not receive a complete request in time."
}
```

# 🗁 Troubleshooting

* Check client network connectivity.
* Verify request transmission.
* Review server timeout configuration.
* Inspect reverse proxy timeout settings.
* Check whether large uploads are being interrupted.
* Review load balancer and network logs.

# 🗁 Important Considerations

* `408` concerns receiving a complete request.
* It is different from `504 Gateway Timeout`, which concerns an intermediary waiting for an upstream response.
* Clients may retry when appropriate.
* Retrying non-idempotent operations requires care to avoid duplicate processing.

# 🗁 409 Conflict

The `409 Conflict` status code indicates that a request conflicts with the current state of the target resource.

The client may need to resolve the conflict before retrying.

# 🗁 Common Causes

* Duplicate resource creation.
* Concurrent updates.
* Version conflicts.
* Resource state restrictions.
* Duplicate unique database values.
* Conflicting business rules.

### 🖆 Example: Duplicate Resource

Request:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "email": "john@example.com"
}
```

Response:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "error": "Conflict",
  "message": "A user with this email address already exists."
}
```

### 🖆 Example: Optimistic Concurrency

A client may attempt to update a resource using an outdated version.

```http
PUT /api/documents/101 HTTP/1.1
Host: example.com
Content-Type: application/json
If-Match: "version-3"

{
  "title": "Updated Document"
}
```

If the resource has changed and the precondition fails, the server can return `412 Precondition Failed`.

An application may instead use `409 Conflict` for a domain-level version conflict.

# 🗁 Troubleshooting

* Check whether the resource already exists.
* Inspect unique database constraints.
* Review concurrent update behavior.
* Compare current and expected resource states.
* Implement conflict resolution where appropriate.
* Use optimistic concurrency controls for frequently updated resources.

# 🗁 410 Gone

The `410 Gone` status code indicates that the requested resource is no longer available at the origin server and that this condition is likely permanent.

Unlike `404 Not Found`, it communicates that the resource is known to be intentionally or permanently unavailable.

# 🗁 Common Use Cases

* Permanently removed pages.
* Expired resources that will not return.
* Discontinued API endpoints.
* Deleted downloadable files.
* Retired application resources.

### 🖆 Example

```http
GET /old-document HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 410 Gone
Content-Type: application/json

{
  "error": "Gone",
  "message": "This resource has been permanently removed."
}
```

# 🗁 404 vs 410

| Status Code | Meaning |
|---|---|
| `404 Not Found` | The server cannot find the requested resource or is not willing to disclose its existence. |
| `410 Gone` | The resource is known to be permanently unavailable. |

# 🗁 411 Length Required

The `411 Length Required` status code indicates that the server refuses to accept the request without a defined content length.

It is commonly associated with servers or intermediaries that require a `Content-Length` header for request content.

### 🖆 Example

```http
POST /api/upload HTTP/1.1
Host: example.com
Content-Type: application/octet-stream

[file content]
```

A server that requires an explicit content length may respond:

```http
HTTP/1.1 411 Length Required
Content-Type: application/json

{
  "error": "Length Required",
  "message": "A Content-Length header is required."
}
```

# 🗁 Troubleshooting

* Check whether the request contains a `Content-Length` header.
* Verify client request framing.
* Inspect proxy and server requirements.
* Use a supported transfer mechanism.
* Ensure that the client and server agree on how request content is transmitted.

# 🗁 412 Precondition Failed

The `412 Precondition Failed` status code indicates that one or more conditions specified in the request headers evaluated to false.

It is commonly used for conditional requests and optimistic concurrency control.

# 🗁 Common Conditional Headers

| Header | Purpose |
|---|---|
| `If-Match` | Requires the current entity tag to match a specified value. |
| `If-None-Match` | Requires the current entity tag not to match a specified value for applicable methods. |
| `If-Unmodified-Since` | Requires the resource not to have changed since a specified date. |
| `If-Modified-Since` | Requests a representation only if it has changed since a specified date. |
| `If-Range` | Requests a range only when the validator matches; otherwise, the complete representation may be returned. |

### 🖆 Example: Failed If-Match Condition

Request:

```http
PUT /api/documents/101 HTTP/1.1
Host: example.com
Content-Type: application/json
If-Match: "version-2"

{
  "title": "Updated Document"
}
```

If the current resource has a different entity tag, the server may return:

```http
HTTP/1.1 412 Precondition Failed
Content-Type: application/json

{
  "error": "Precondition Failed",
  "message": "The resource has changed since it was retrieved."
}
```

# 🗁 Troubleshooting

* Retrieve the latest resource representation.
* Check the current ETag.
* Update the conditional request header.
* Review concurrent modification behavior.
* Implement appropriate conflict resolution.

# 🗁 413 Content Too Large

The `413 Content Too Large` status code indicates that the request content is larger than the server is willing or able to process.

It commonly occurs during file uploads or when sending large request bodies.

# 🗁 Common Causes

* File upload exceeds the configured size limit.
* API request body is too large.
* Reverse proxy upload restrictions.
* Application-level request-size limits.
* Excessive multipart form data.

### 🖆 Example

```http
POST /api/upload HTTP/1.1
Host: example.com
Content-Type: multipart/form-data

[large file content]
```

Response:

```http
HTTP/1.1 413 Content Too Large
Content-Type: application/json

{
  "error": "Content Too Large",
  "message": "The uploaded content exceeds the allowed size."
}
```

# 🗁 Nginx Configuration Example

```nginx
server {
    listen 80;
    server_name example.com;

    client_max_body_size 20M;
}
```

The configured limit is an example. Choose a value appropriate for the application and security requirements.

# 🗁 Troubleshooting

* Check the uploaded file size.
* Inspect application request-size limits.
* Review Nginx or Apache upload restrictions.
* Check API gateway limits.
* Verify reverse proxy configuration.
* Consider chunked or resumable uploads for large files.

# 🗁 414 URI Too Long

The `414 URI Too Long` status code indicates that the request URI is longer than the server is willing to interpret.

It can occur when an application places too much information in a URL or when a URL exceeds configured server limits.

# 🗁 Common Causes

* Excessively long query strings.
* Large numbers of URL parameters.
* Large encoded search queries.
* Incorrectly generated URLs.
* Excessive nested redirect parameters.

### 🖆 Example

```http
GET /search?query=[extremely-long-query-string] HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 414 URI Too Long
Content-Type: application/json

{
  "error": "URI Too Long",
  "message": "The request URI exceeds the allowed length."
}
```

# 🗁 Troubleshooting

* Reduce unnecessary query parameters.
* Avoid placing large data structures in URLs.
* Use POST requests when the application needs to submit substantial data.
* Review server request-line limits.
* Check URL encoding and redirect generation.

# 🗁 415 Unsupported Media Type

The `415 Unsupported Media Type` status code indicates that the server refuses to process the request because the format of the request content is not supported.

The problem may involve the `Content-Type` or `Content-Encoding` of the request.

# 🗁 Common Causes

* Sending XML to an endpoint that accepts only JSON.
* Incorrect `Content-Type` header.
* Unsupported file format.
* Unsupported content encoding.
* Incorrect multipart request configuration.

### 🖆 Example

Request:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: text/plain

{"name":"John Doe"}
```

If the endpoint only accepts JSON, the server may respond:

```http
HTTP/1.1 415 Unsupported Media Type
Content-Type: application/json

{
  "error": "Unsupported Media Type",
  "message": "This endpoint accepts application/json."
}
```

# 🗁 Correct Request

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "John Doe"
}
```

# 🗁 Troubleshooting

* Verify the `Content-Type` header.
* Check the endpoint's supported media types.
* Inspect file upload configuration.
* Confirm supported content encodings.
* Ensure that the request body matches the declared media type.

# 🗁 416 Range Not Satisfiable

The `416 Range Not Satisfiable` status code indicates that the server cannot fulfill the requested range of a resource.

It commonly occurs when a client requests bytes outside the available resource length.

# 🗁 Common Causes

* Requested byte range exceeds the resource size.
* Incorrect range calculation.
* Resource changed after the client obtained its metadata.
* Invalid or unsatisfiable range request.

### 🖆 Example

Request:

```http
GET /files/report.pdf HTTP/1.1
Host: example.com
Range: bytes=10000-20000
```

If the resource contains only 5000 bytes, the server may return:

```http
HTTP/1.1 416 Range Not Satisfiable
Content-Range: bytes */5000
```

The `Content-Range` header indicates the current complete resource length.

# 🗁 Troubleshooting

* Check the resource size.
* Validate requested byte ranges.
* Confirm that the resource has not changed.
* Review download resume logic.
* Re-request the resource using a valid range.

# 🗁 417 Expectation Failed

The `417 Expectation Failed` status code indicates that the server cannot meet the requirements specified in the request's `Expect` header.

A common example involves an unsupported or unacceptable `Expect: 100-continue` request.

### 🖆 Example

Request:

```http
POST /api/upload HTTP/1.1
Host: example.com
Expect: 100-continue
Content-Length: 50000
```

A server that cannot meet the expectation may return:

```http
HTTP/1.1 417 Expectation Failed
Content-Type: application/json

{
  "error": "Expectation Failed",
  "message": "The requested expectation cannot be fulfilled."
}
```

# 🗁 Troubleshooting

* Inspect the `Expect` request header.
* Check client and server support.
* Review proxy behavior.
* Verify request-body transmission requirements.
* Remove unsupported expectations when they are not needed.

# 🗁 418 Unused

The `418` status code is reserved and unused by the HTTP standard.

It originated as an April Fools' joke in RFC 2324, the Hyper Text Coffee Pot Control Protocol. The modern HTTP specification lists it as unused.

# 🗁 Important Considerations

* Do not rely on `418` for standard application behavior.
* It is not a standardized authentication, validation, or server error.
* Applications may use it privately, but such behavior is non-standard and should be avoided when interoperability matters.

# 🗁 421 Misdirected Request

The `421 Misdirected Request` status code indicates that the request was directed to a server that cannot produce a response for the requested target URI.

It may occur in connection-reuse scenarios, especially with HTTP/2, when a client sends a request over a connection that is not suitable for the target origin.

# 🗁 Common Causes

* Incorrect virtual host configuration.
* Connection reuse across incompatible origins.
* Incorrect TLS certificate or SNI configuration.
* Reverse proxy routing problems.
* HTTP/2 origin coalescing issues.

### 🖆 Example

```http
GET /api/users HTTP/2
Host: api.example.com
```

A server unable to serve the target origin may respond:

```http
HTTP/2 421
Content-Type: application/json

{
  "error": "Misdirected Request",
  "message": "This server cannot handle the requested target."
}
```

# 🗁 Troubleshooting

* Verify virtual host configuration.
* Check TLS certificates and Server Name Indication.
* Inspect HTTP/2 connection reuse behavior.
* Review reverse proxy and CDN routing.
* Ensure the destination server is configured for the requested hostname.

# 🗁 422 Unprocessable Content

<badge color="danger">422 Unprocessable Content</badge>

The `422 Unprocessable Content` status code indicates that the server understands the content type and the request content is syntactically valid, but it cannot process the instructions contained in the request.

It is commonly used for semantic validation errors in REST APIs.

# 🗁 Common Causes

* Invalid email format.
* Password does not meet application requirements.
* Invalid date range.
* Business rule violation.
* Missing semantically required values.
* Invalid relationships between request fields.

### 🖆 Example: Validation Error

Request:

```http
POST /api/users HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "name": "John Doe",
  "email": "invalid-email",
  "age": -5
}
```

Response:

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/json

{
  "error": "Unprocessable Content",
  "message": "Validation failed.",
  "details": {
    "email": "A valid email address is required.",
    "age": "Age must be a positive number."
  }
}
```

### 🖆 Example: Express.js Validation

```javascript
app.post("/api/users", (req, res) => {
  const { name, email, age } = req.body;
  const errors = {};

  if (!name) {
    errors.name = "Name is required.";
  }

  if (!email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = "A valid email address is required.";
  }

  if (!Number.isInteger(age) || age <= 0) {
    errors.age = "Age must be a positive integer.";
  }

  if (Object.keys(errors).length > 0) {
    return res.status(422).json({
      error: "Validation Failed",
      details: errors
    });
  }

  return res.status(201).json({
    message: "User created."
  });
});
```

# 🗁 400 vs 422

| Status Code | Meaning | Example |
|---|---|---|
| `400 Bad Request` | The request is malformed or cannot be processed as a valid request. | Invalid JSON syntax. |
| `422 Unprocessable Content` | The request content is understood but semantically invalid. | Invalid email address in valid JSON. |

# 🗁 Important Considerations

* Use `422` for semantic validation failures when appropriate.
* Provide field-level validation details.
* Keep validation errors consistent across endpoints.
* Do not expose sensitive internal validation logic.
* Ensure that frontend validation is also performed, but never rely on frontend validation alone.

# 🗁 423 Locked

The `423 Locked` status code is defined by WebDAV.

It indicates that the requested resource is locked and the requested operation cannot be performed because of the lock.

# 🗁 Common Use Cases

* WebDAV file locking.
* Collaborative document editing.
* Preventing conflicting resource modifications.
* Lock-aware file management systems.

### 🖆 Example

```http
PUT /documents/report.txt HTTP/1.1
Host: example.com
Content-Type: text/plain

Updated report content
```

Response:

```http
HTTP/1.1 423 Locked
Content-Type: application/xml

<?xml version="1.0" encoding="utf-8"?>
<d:error xmlns:d="DAV:">
  <d:lock-token-submitted />
</d:error>
```

# 🗁 Important Considerations

* `423` is primarily associated with WebDAV.
* It indicates that a resource lock prevents the requested operation.
* Clients may need to wait for the lock to be released.
* Applications should follow the relevant locking protocol.

# 🗁 424 Failed Dependency

The `424 Failed Dependency` status code is defined by WebDAV.

It indicates that a request failed because an operation on which it depended also failed.

It is commonly used when a multi-operation request contains dependent actions.

### 🖆 Example

```http
HTTP/1.1 424 Failed Dependency
Content-Type: application/xml

<?xml version="1.0" encoding="utf-8"?>
<d:error xmlns:d="DAV:">
  <d:responsedescription>
    A required dependent operation failed.
  </d:responsedescription>
</d:error>
```

# 🗁 Important Considerations

* `424` is primarily used in WebDAV workflows.
* It indicates a dependency-related failure.
* It should not be confused with a generic server failure.
* The underlying failed operation should also be inspected.

# 🗁 425 Too Early

The `425 Too Early` status code indicates that the server is unwilling to process a request because it may be subject to replay.

It is primarily associated with TLS early data, also known as 0-RTT data.

# 🗁 Common Causes

* A request is received as TLS early data.
* The server considers replay risks unacceptable.
* The request contains operations that should not be processed more than once.

### 🖆 Example

```http
POST /api/payment HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "amount": 100,
  "currency": "USD"
}
```

A server that refuses to process the request as early data may respond:

```http
HTTP/1.1 425 Too Early
Content-Type: application/json

{
  "error": "Too Early",
  "message": "The request cannot be processed as early data."
}
```

# 🗁 Important Considerations

* `425` is associated with replay protection.
* It is particularly relevant to TLS 1.3 early data.
* Clients should retry the request without using early data when appropriate.
* Non-idempotent operations require careful replay protection.
* Payment and transaction endpoints should implement appropriate idempotency controls.

# 🗁 426 Upgrade Required

The `426 Upgrade Required` status code indicates that the server refuses to process the request using the current protocol and requires the client to upgrade to another protocol.

The response should include an `Upgrade` header identifying the required protocol.

### 🖆 Example

```http
GET /resource HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 426 Upgrade Required
Upgrade: HTTP/2.0
Connection: Upgrade
Content-Type: text/plain

This resource requires a protocol upgrade.
```

# 🗁 Important Considerations

* `426` indicates a required protocol upgrade.
* The response should identify the required protocol.
* Clients must support the requested upgrade mechanism.
* It should not be confused with `101 Switching Protocols`, which indicates an accepted protocol switch.

# 🗁 428 Precondition Required

The `428 Precondition Required` status code indicates that the server requires the request to be conditional.

It is commonly used to prevent lost updates when multiple clients modify the same resource.

For example, a server may require clients to include an `If-Match` header before updating a resource.

# 🗁 Common Use Cases

* Optimistic concurrency control.
* Preventing lost updates.
* Conditional resource modification.
* Version-controlled API updates.
* Multi-user editing systems.

### 🖆 Example

A client attempts to update a document without providing a condition:

```http
PUT /api/documents/101 HTTP/1.1
Host: example.com
Content-Type: application/json

{
  "title": "Updated Document"
}
```

Response:

```http
HTTP/1.1 428 Precondition Required
Content-Type: application/json

{
  "error": "Precondition Required",
  "message": "Include an If-Match header before updating this resource."
}
```

Corrected request:

```http
PUT /api/documents/101 HTTP/1.1
Host: example.com
Content-Type: application/json
If-Match: "version-5"

{
  "title": "Updated Document"
}
```

# 🗁 428 vs 412

| Status Code | Meaning |
|---|---|
| `428 Precondition Required` | The server requires a conditional request, but the client did not provide the required condition. |
| `412 Precondition Failed` | The client provided a condition, but that condition evaluated to false. |

# 🗁 Important Considerations

* `428` is useful for preventing lost updates.
* Conditional requests should use suitable validators.
* The server should explain which condition is required.
* Responses to `428` must not be stored by a cache.
* Clients should retrieve the current resource representation before retrying.

# 🗁 429 Too Many Requests

<badge color="danger">429 Too Many Requests</badge>

The `429 Too Many Requests` status code indicates that the client has sent too many requests within a given period.

It is commonly used for API rate limiting, abuse prevention, and resource protection.

# 🗁 Common Causes

* Exceeding API rate limits.
* Too many requests from one IP address.
* Excessive authentication attempts.
* Automated scraping.
* Application retry loops.
* High-frequency API polling.
* Abuse or denial-of-service prevention policies.

### 🖆 Example

```http
GET /api/products HTTP/1.1
Host: example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Response:

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 60

{
  "error": "Too Many Requests",
  "message": "Rate limit exceeded. Try again later."
}
```

The `Retry-After` header indicates when the client should retry, when provided.

# 🗁 Rate Limiting Strategies

| Strategy | Description |
|---|---|
| Fixed Window | Counts requests within fixed time intervals. |
| Sliding Window | Tracks requests over a moving time period. |
| Token Bucket | Allows bursts while controlling the average request rate. |
| Leaky Bucket | Processes requests at a controlled rate. |
| Concurrency Limit | Restricts the number of simultaneous operations. |

### 🖆 Example: Client-Side Retry

```javascript
async function fetchWithRateLimit(url) {
  const response = await fetch(url);

  if (response.status === 429) {
    const retryAfter = response.headers.get("Retry-After");
    const delaySeconds = Number(retryAfter) || 5;

    await new Promise(resolve => {
      setTimeout(resolve, delaySeconds * 1000);
    });

    return fetch(url);
  }

  return response;
}
```

This example demonstrates a single retry. Production clients should also use bounded retries, exponential backoff, and appropriate handling for other response statuses.

# 🗁 Best Practices

* Respect the `Retry-After` header.
* Implement exponential backoff where appropriate.
* Add random jitter to avoid synchronized retries.
* Avoid retrying indefinitely.
* Use API keys or authenticated identities for rate-limit accounting when appropriate.
* Monitor request patterns.
* Provide clear rate-limit documentation.

# 🗁 431 Request Header Fields Too Large

The `431 Request Header Fields Too Large` status code indicates that the server refuses to process a request because its header fields are too large.

This may be caused by one oversized header or the combined size of multiple headers.

# 🗁 Common Causes

* Excessively large cookies.
* Oversized authorization headers.
* Too many custom headers.
* Large forwarded headers.
* Incorrect session management.
* Reverse proxy header-size restrictions.

### 🖆 Example

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: [extremely-large-cookie-value]
```

Response:

```http
HTTP/1.1 431 Request Header Fields Too Large
Content-Type: application/json

{
  "error": "Request Header Fields Too Large",
  "message": "The request headers exceed the server limit."
}
```

# 🗁 Troubleshooting

* Inspect cookie sizes.
* Remove unnecessary custom headers.
* Review authorization header generation.
* Check reverse proxy header limits.
* Reduce unnecessary session data stored in cookies.
* Inspect browser storage and cookie configuration.

# 🗁 451 Unavailable For Legal Reasons

The `451 Unavailable For Legal Reasons` status code indicates that the server cannot provide the requested resource because of legal restrictions.

It may be used when access is blocked due to government orders, court decisions, or other legal requirements.

# 🗁 Common Use Cases

* Legally restricted content.
* Government-mandated access restrictions.
* Court-ordered content removal.
* Regional content restrictions based on legal requirements.
* Legal restrictions affecting specific resources.

### 🖆 Example

```http
GET /restricted-content HTTP/1.1
Host: example.com
```

Response:

```http
HTTP/1.1 451 Unavailable For Legal Reasons
Content-Type: application/json

{
  "error": "Unavailable For Legal Reasons",
  "message": "This resource is unavailable due to legal restrictions."
}
```

# 🗁 Important Considerations

* `451` communicates a legal restriction.
* It is different from an ordinary authorization failure.
* Applications should provide appropriate explanatory information where legally permitted.
* Do not use it for ordinary maintenance or temporary server failures.

# 🗁 Comparison of Common 4xx Status Codes

| Status Code | Meaning | Typical Cause |
|---|---|---|
| `400` | Bad Request | Malformed request |
| `401` | Unauthorized | Missing or invalid authentication |
| `403` | Forbidden | Insufficient permission |
| `404` | Not Found | Missing resource |
| `405` | Method Not Allowed | Unsupported HTTP method |
| `408` | Request Timeout | Incomplete request transmission |
| `409` | Conflict | Resource state conflict |
| `410` | Gone | Permanently removed resource |
| `412` | Precondition Failed | Conditional request failed |
| `413` | Content Too Large | Request body exceeds limit |
| `414` | URI Too Long | Request URI exceeds limit |
| `415` | Unsupported Media Type | Unsupported request format |
| `416` | Range Not Satisfiable | Invalid or unavailable byte range |
| `422` | Unprocessable Content | Semantic validation failure |
| `428` | Precondition Required | Required conditional header missing |
| `429` | Too Many Requests | Rate limit exceeded |
| `431` | Request Header Fields Too Large | Oversized request headers |

# 🗁 Authentication and Authorization Error Flow

```mermaid
flowchart TD
    A["Client Sends Request"] --> B{"Authentication Valid?"}
    B -->|No| C["401 Unauthorized"]
    B -->|Yes| D{"Authorized to Access Resource?"}
    D -->|No| E["403 Forbidden"]
    D -->|Yes| F{"Resource Exists?"}
    F -->|No| G["404 Not Found"]
    F -->|Yes| H["Process Request"]
    H --> I["Return Appropriate Response"]
```

# 🗁 API Request Validation Error Flow

```mermaid
flowchart TD
    A["Receive API Request"] --> B{"Request Syntax Valid?"}
    B -->|No| C["400 Bad Request"]
    B -->|Yes| D{"Content Type Supported?"}
    D -->|No| E["415 Unsupported Media Type"]
    D -->|Yes| F{"Request Content Semantically Valid?"}
    F -->|No| G["422 Unprocessable Content"]
    F -->|Yes| H{"Resource State Conflict?"}
    H -->|Yes| I["409 Conflict"]
    H -->|No| J["Process Request"]
```

# 🗁 Best Practices for Handling 4xx Errors

* Return the most accurate status code for the problem.
* Use `400` for malformed requests.
* Use `401` for missing or invalid authentication.
* Use `403` for access restrictions.
* Use `404` when a resource cannot be found.
* Use `405` when a method is unsupported for a resource.
* Use `409` for conflicts with the current resource state.
* Use `410` when a resource is known to be permanently unavailable.
* Use `413` for request content that exceeds configured limits.
* Use `415` for unsupported request media types.
* Use `422` for semantic validation failures.
* Use `429` for rate limiting.
* Include useful error messages and structured error details.
* Do not expose passwords, tokens, stack traces, or sensitive internal information.
* Keep API error formats consistent.
* Validate all input on the server, even when frontend validation exists.
* Document expected error responses in API specifications.
* Avoid retrying requests that require user correction without first fixing the underlying problem.

### 🖆 Example: Standardized API Error Response

A consistent error response makes frontend and API client error handling easier.

```json
{
  "type": "https://example.com/errors/validation",
  "title": "Unprocessable Content",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "instance": "/api/users",
  "errors": {
    "email": [
      "A valid email address is required."
    ],
    "age": [
      "Age must be a positive integer."
    ]
  }
}
```

This structure follows the general Problem Details model defined by RFC 9457, with an application-specific `errors` extension.

# 🗁 Testing 4xx Responses with curl

```bash
# Test a missing resource
curl -i https://example.com/api/users/999

# Test an invalid JSON request
curl -i -X POST https://example.com/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":'

# Test a request without authentication
curl -i https://example.com/api/profile

# Test an unsupported method
curl -i -X DELETE https://example.com/api/read-only-resource

# Test an unsupported media type
curl -i -X POST https://example.com/api/users \
  -H "Content-Type: text/plain" \
  --data 'invalid format'

# Test a request with a large body
curl -i -X POST https://example.com/api/upload \
  -H "Content-Type: application/octet-stream" \
  --data-binary @large-file.bin

# Display only the response status code
curl -s -o /dev/null -w "%{http_code}\n" \
  https://example.com/api/users/999
```

The actual response codes depend on the server implementation, endpoint configuration, request content, and access policies.

# 🗁 Troubleshooting Checklist

| Problem | What to Check |
|---|---|
| `400` | Request syntax, JSON formatting, parameters, and headers |
| `401` | Authentication token, session, credentials, and authentication scheme |
| `403` | User permissions, roles, resource access, and security policies |
| `404` | URL, route configuration, resource identifier, and database records |
| `405` | HTTP method and endpoint method support |
| `406` | Accept headers and supported response representations |
| `407` | Proxy authentication and proxy configuration |
| `408` | Client connectivity and request timeout configuration |
| `409` | Resource state, duplicate records, and concurrent updates |
| `410` | Resource removal and permanent URL changes |
| `411` | Content length and request framing |
| `412` | ETag and conditional request headers |
| `413` | Request body size and upload limits |
| `414` | URL length and query parameter size |
| `415` | Content type and request body format |
| `416` | Requested byte range and resource length |
| `417` | Expect request header and server support |
| `421` | Hostname, TLS, virtual host, and HTTP/2 routing |
| `422` | Field validation and application business rules |
| `423` | WebDAV resource lock |
| `424` | Failed dependent operation |
| `425` | TLS early data and replay protection |
| `426` | Required protocol upgrade |
| `428` | Missing conditional request headers |
| `429` | Rate limits and retry policy |
| `431` | Header and cookie sizes |
| `451` | Legal access restrictions |

# 🗁 Official References

* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 6585 – Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585)
* [RFC 4918 – HTTP Extensions for Web Distributed Authoring and Versioning (WebDAV)](https://www.rfc-editor.org/rfc/rfc4918)
* [RFC 8470 – Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470)
* [RFC 7725 – An HTTP Status Code to Report Legal Obstacles](https://www.rfc-editor.org/rfc/rfc7725)
* [RFC 9457 – Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
* [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
* [IANA – HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
