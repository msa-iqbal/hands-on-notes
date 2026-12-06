# HTTP Status Codes Cheat Sheet

HTTP status codes are three-digit numeric codes returned by an HTTP server to indicate the result of a client's request.

They are part of the HTTP response status line and communicate whether a request was successful, requires further action, or encountered an error.

HTTP status codes are grouped into five classes:

| Status Class | Category | Meaning |
|---|---|---|
| `1xx` | Informational | Request received; processing continues. |
| `2xx` | Success | Request was successfully received, understood, and accepted. |
| `3xx` | Redirection | Further action is needed to complete the request. |
| `4xx` | Client Error | The request contains an error or cannot be fulfilled. |
| `5xx` | Server Error | The server failed to fulfill an apparently valid request. |

# 🗁 HTTP Response Structure

An HTTP response consists of a status line, response headers, an optional blank line, and an optional response body.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-cache

{
  "message": "Request successful"
}
```

The status line contains:

* HTTP version: `HTTP/1.1`
* Status code: `200`
* Reason phrase: `OK`

In HTTP/2 and HTTP/3, the status code is conveyed using the `:status` pseudo-header rather than an HTTP/1.x textual status line.

# 🗁 Status Code Classes at a Glance

```mermaid
flowchart TD
    A["HTTP Status Codes"] --> B["1xx Informational"]
    A --> C["2xx Success"]
    A --> D["3xx Redirection"]
    A --> E["4xx Client Error"]
    A --> F["5xx Server Error"]

    B --> B1["Request processing continues"]
    C --> C1["Request succeeded"]
    D --> D1["Further action required"]
    E --> E1["Request cannot be fulfilled"]
    F --> F1["Server failed to fulfill request"]
```

# 🗁 1xx Informational Status Codes

Informational responses indicate that the request has been received and the client should continue or that the server is communicating additional information about request processing.

| Status | Name | Description |
|---|---|---|
| `100` | Continue | Client should continue sending the request. |
| `101` | Switching Protocols | Server agrees to switch protocols. |
| `102` | Processing | Server has received and is processing the request. |
| `103` | Early Hints | Server sends preliminary headers before the final response. |

**Common use cases:**

* `100 Continue`: Useful when a client is sending a large request body.
* `101 Switching Protocols`: Used for protocol upgrades, such as WebSocket handshakes over HTTP/1.1.
* `102 Processing`: Used by WebDAV servers for long-running operations.
* `103 Early Hints`: Allows browsers to begin loading critical resources before the final response.

**Example:**

```http
HTTP/1.1 100 Continue
```

# 🗁 2xx Success Status Codes

Success responses indicate that the request was successfully received, understood, and accepted.

| Status | Name | Description |
|---|---|---|
| `200` | OK | Request succeeded. |
| `201` | Created | A new resource was created. |
| `202` | Accepted | Request was accepted for processing but is not completed. |
| `203` | Non-Authoritative Information | Returned metadata differs from the origin server's metadata. |
| `204` | No Content | Request succeeded, but there is no response body. |
| `205` | Reset Content | Client should reset the document view that caused the request. |
| `206` | Partial Content | Server returns part of a resource. |
| `207` | Multi-Status | Multiple resource statuses are returned. |
| `208` | Already Reported | Members of a WebDAV binding have already been reported. |
| `226` | IM Used | Server has fulfilled a GET request using instance manipulations. |

**Common use cases:**

* `200 OK`: Fetching records or successfully updating a resource.
* `201 Created`: Creating users, orders, or other resources.
* `202 Accepted`: Background jobs and asynchronous processing.
* `204 No Content`: Successful deletion or update without a response body.
* `206 Partial Content`: Media streaming and resumable downloads.
* `207 Multi-Status`: WebDAV operations involving multiple resources.

**Example:**

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/101

{
  "id": 101,
  "name": "John"
}
```

# 🗁 3xx Redirection Status Codes

Redirection responses indicate that the client must take additional action to complete the request, commonly by accessing another URL.

| Status | Name | Description |
|---|---|---|
| `300` | Multiple Choices | Multiple representations are available. |
| `301` | Moved Permanently | Resource has a permanent new URL. |
| `302` | Found | Resource is temporarily available at another URL. |
| `303` | See Other | Client should retrieve another resource using GET or HEAD. |
| `304` | Not Modified | Cached representation remains valid. |
| `305` | Use Proxy | Resource must be accessed through a proxy; deprecated. |
| `306` | Unused | Reserved and no longer used. |
| `307` | Temporary Redirect | Temporary redirection; request method must be preserved. |
| `308` | Permanent Redirect | Permanent redirection; request method must be preserved. |

**Common use cases:**

* `301 Moved Permanently`: Permanent domain or URL migration.
* `302 Found`: Temporary redirection.
* `303 See Other`: Redirecting after a POST operation to a result page.
* `304 Not Modified`: Browser and proxy caching.
* `307 Temporary Redirect`: Temporary redirect while preserving the HTTP method.
* `308 Permanent Redirect`: Permanent redirect while preserving the HTTP method.

**Example:**

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-page
```

# 🗁 4xx Client Error Status Codes

Client error responses indicate that the request cannot be fulfilled because of a problem with the request or its authorization, or because the requested resource cannot be accessed.

| Status | Name | Description |
|---|---|---|
| `400` | Bad Request | Request is malformed or invalid. |
| `401` | Unauthorized | Valid authentication credentials are missing or invalid. |
| `402` | Payment Required | Reserved for future use; sometimes used by applications for payment-related requirements. |
| `403` | Forbidden | Server refuses to authorize the request. |
| `404` | Not Found | Requested resource does not exist or is not available. |
| `405` | Method Not Allowed | HTTP method is not allowed for the resource. |
| `406` | Not Acceptable | No acceptable representation is available. |
| `407` | Proxy Authentication Required | Authentication is required by a proxy. |
| `408` | Request Timeout | Server did not receive the complete request in time. |
| `409` | Conflict | Request conflicts with the current state of the resource. |
| `410` | Gone | Resource is no longer available and this condition is likely permanent. |
| `411` | Length Required | Server requires a valid Content-Length header. |
| `412` | Precondition Failed | Request preconditions were not satisfied. |
| `413` | Content Too Large | Request content exceeds the server's accepted limit. |
| `414` | URI Too Long | Request URI is longer than the server is willing to process. |
| `415` | Unsupported Media Type | Request content format is not supported. |
| `416` | Range Not Satisfiable | Requested range cannot be provided. |
| `417` | Expectation Failed | Server cannot satisfy the request's Expect header. |
| `418` | Unused | The status code was originally defined as an April Fools' joke and is reserved in the current HTTP registry. |
| `421` | Misdirected Request | Request was directed to a server that cannot produce a response. |
| `422` | Unprocessable Content | Request content is syntactically valid but contains instructions that cannot be processed. |
| `423` | Locked | Resource is locked. |
| `424` | Failed Dependency | Request failed because a previous dependent operation failed. |
| `425` | Too Early | Server is unwilling to risk processing a request that might be replayed. |
| `426` | Upgrade Required | Client must switch to another protocol. |
| `428` | Precondition Required | Server requires conditional requests. |
| `429` | Too Many Requests | Client has sent too many requests in a given period. |
| `431` | Request Header Fields Too Large | Request headers are too large. |
| `451` | Unavailable For Legal Reasons | Resource cannot be provided because of legal restrictions. |

**Common use cases:**

* `400 Bad Request`: Invalid JSON, malformed parameters, or invalid request syntax.
* `401 Unauthorized`: Missing or invalid authentication credentials.
* `403 Forbidden`: Authenticated or unauthenticated client is not permitted to access the resource.
* `404 Not Found`: Requested API endpoint or resource does not exist.
* `405 Method Not Allowed`: Unsupported method for a particular resource.
* `409 Conflict`: Duplicate records or conflicting resource state.
* `413 Content Too Large`: File upload exceeds configured limits.
* `415 Unsupported Media Type`: Unsupported request content type.
* `422 Unprocessable Content`: Validation or semantic errors.
* `429 Too Many Requests`: API rate limiting.

**Example:**

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/json

{
  "error": "Validation Failed",
  "details": {
    "email": "A valid email address is required."
  }
}
```

# 🗁 5xx Server Error Status Codes

Server error responses indicate that the server failed to fulfill an apparently valid request.

| Status | Name | Description |
|---|---|---|
| `500` | Internal Server Error | Unexpected server-side error. |
| `501` | Not Implemented | Server does not support the required functionality. |
| `502` | Bad Gateway | Gateway received an invalid response from an upstream server. |
| `503` | Service Unavailable | Server is temporarily unable to handle requests. |
| `504` | Gateway Timeout | Gateway did not receive a timely upstream response. |
| `505` | HTTP Version Not Supported | Server does not support the HTTP version used in the request. |
| `506` | Variant Also Negotiates | Content negotiation configuration error. |
| `507` | Insufficient Storage | Server cannot store the representation needed to complete the request. |
| `508` | Loop Detected | Server detected an infinite loop while processing a request. |
| `510` | Not Extended | Further extensions to the request are required. |
| `511` | Network Authentication Required | Client must authenticate to gain network access. |

**Common use cases:**

* `500 Internal Server Error`: Unhandled application exceptions.
* `502 Bad Gateway`: Invalid response from a backend service.
* `503 Service Unavailable`: Maintenance or temporary service outage.
* `504 Gateway Timeout`: Backend response exceeds gateway timeout.
* `507 Insufficient Storage`: Storage capacity or quota exhaustion.

**Example:**

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json
Retry-After: 120

{
  "error": "Service Unavailable",
  "message": "Please try again later."
}
```

# 🗁 Most Frequently Used HTTP Status Codes

These are particularly important for everyday frontend, backend, API, and web server development.

| Status | Name | Practical Meaning |
|---|---|---|
| `200` | OK | Everything worked. |
| `201` | Created | A resource was created. |
| `202` | Accepted | Processing will happen later. |
| `204` | No Content | Successful operation with no response body. |
| `301` | Moved Permanently | URL has permanently changed. |
| `302` | Found | Temporary redirect. |
| `304` | Not Modified | Use the cached response. |
| `307` | Temporary Redirect | Redirect while preserving the method. |
| `308` | Permanent Redirect | Permanent redirect while preserving the method. |
| `400` | Bad Request | Request is invalid. |
| `401` | Unauthorized | Authentication is required or invalid. |
| `403` | Forbidden | Access is not permitted. |
| `404` | Not Found | Resource does not exist or is unavailable. |
| `405` | Method Not Allowed | HTTP method is not permitted. |
| `409` | Conflict | Resource state conflicts with the request. |
| `410` | Gone | Resource is permanently unavailable. |
| `413` | Content Too Large | Request body is too large. |
| `415` | Unsupported Media Type | Unsupported content format. |
| `422` | Unprocessable Content | Request validation or semantic processing failed. |
| `429` | Too Many Requests | Rate limit exceeded. |
| `500` | Internal Server Error | Unexpected server failure. |
| `502` | Bad Gateway | Invalid upstream response. |
| `503` | Service Unavailable | Service temporarily unavailable. |
| `504` | Gateway Timeout | Upstream response timed out. |

# 🗁 Important HTTP Status Code Comparisons

# 🗁 200 vs 201 vs 202 vs 204

| Status | Meaning | Response Body |
|---|---|---|
| `200 OK` | Request completed successfully. | Usually present, but not required in every case. |
| `201 Created` | A resource was created. | Often contains the created resource. |
| `202 Accepted` | Request accepted for processing. | May contain processing information. |
| `204 No Content` | Request completed successfully with no content to return. | Not permitted. |

# 🗁 301 vs 302 vs 307 vs 308

| Status | Redirect Type | Method Preservation |
|---|---|---|
| `301` | Permanent | User agents may change POST to GET in some circumstances. |
| `302` | Temporary | User agents may change POST to GET in some circumstances. |
| `307` | Temporary | Method and request content must be preserved. |
| `308` | Permanent | Method and request content must be preserved. |

# 🗁 401 vs 403

| Status | Meaning | Example |
|---|---|---|
| `401 Unauthorized` | Valid authentication credentials are missing or invalid. | User must sign in or provide valid credentials. |
| `403 Forbidden` | Server refuses to authorize the request. | User does not have permission to access an administrative resource. |

A `401` response is associated with an authentication challenge, while `403` indicates that the server refuses the request. A server may also use `404` to avoid disclosing whether a protected resource exists.

# 🗁 404 vs 410

| Status | Meaning | Example |
|---|---|---|
| `404 Not Found` | Resource cannot be found or is not available. | Incorrect URL or unknown resource. |
| `410 Gone` | Resource is no longer available and the condition is likely permanent. | Permanently removed content. |

# 🗁 400 vs 422

| Status | Meaning | Example |
|---|---|---|
| `400 Bad Request` | Request cannot be processed because it is malformed or invalid. | Invalid JSON syntax. |
| `422 Unprocessable Content` | Request content is syntactically valid but its instructions cannot be processed. | Valid JSON containing an invalid email address. |

# 🗁 502 vs 503 vs 504

| Status | Meaning | Example |
|---|---|---|
| `502 Bad Gateway` | Gateway received an invalid upstream response. | Backend connection closed unexpectedly. |
| `503 Service Unavailable` | Service is temporarily unable to handle requests. | Maintenance or overload. |
| `504 Gateway Timeout` | Gateway did not receive an upstream response in time. | Slow backend or database query. |

# 🗁 500 vs 502

| Status | Meaning | Typical Origin |
|---|---|---|
| `500 Internal Server Error` | Unexpected processing failure. | Application or origin server. |
| `502 Bad Gateway` | Invalid upstream response. | Gateway or reverse proxy. |

# 🗁 HTTP Status Codes in REST API Development

A REST API should use HTTP status codes consistently to communicate the outcome of operations.

| Operation | HTTP Method | Suggested Status | Description |
|---|---|---|---|
| Retrieve collection | GET | `200` | Return resource collection. |
| Retrieve resource | GET | `200` | Return a resource. |
| Create resource | POST | `201` | Resource created successfully. |
| Accept background job | POST | `202` | Processing accepted. |
| Update resource | PUT | `200` or `204` | Resource updated. |
| Partially update resource | PATCH | `200` or `204` | Resource partially updated. |
| Delete resource | DELETE | `204` | Resource deleted without a response body. |
| Invalid request | Any | `400` | Malformed request. |
| Missing authentication | Any | `401` | Authentication required. |
| Insufficient permission | Any | `403` | Access forbidden. |
| Resource not found | Any | `404` | Resource unavailable. |
| Method unsupported for resource | Any | `405` | Method not allowed. |
| State conflict | Any | `409` | Resource conflict. |
| Validation failure | Any | `422` | Semantically invalid content. |
| Rate limit exceeded | Any | `429` | Too many requests. |
| Unexpected server failure | Any | `500` | Internal server error. |

### 🖆 Example REST API Responses

**Successful GET request**

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

**Successful POST request**

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/101

{
  "id": 101,
  "name": "John Doe"
}
```

**Successful DELETE request**

```http
HTTP/1.1 204 No Content
```

**Authentication failure**

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer

{
  "error": "Authentication required"
}
```

**Permission failure**

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
  "error": "You do not have permission to perform this operation."
}
```

**Resource not found**

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "User not found"
}
```

**Rate limit exceeded**

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 60

{
  "error": "Too many requests"
}
```

# 🗁 HTTP Status Codes in Frontend Development

Frontend applications should handle response status codes appropriately rather than treating every non-`2xx` response as the same error.

| Status | Frontend Behavior |
|---|---|
| `200` | Process and display response data. |
| `201` | Show creation success and update the interface. |
| `202` | Show processing or pending status. |
| `204` | Update the interface without attempting to parse a response body. |
| `301` / `308` | Follow permanent redirects according to browser behavior. |
| `304` | Use the valid cached representation. |
| `400` | Display request-level validation or input errors. |
| `401` | Start or request an authentication flow. |
| `403` | Display an access-denied message. |
| `404` | Display a not-found state. |
| `409` | Explain the resource conflict and offer resolution. |
| `422` | Display field-level validation errors. |
| `429` | Respect rate limits and retry guidance. |
| `500` | Display a generic server error. |
| `502` / `503` / `504` | Display temporary service unavailability and retry guidance where appropriate. |

# 🗁 JavaScript Fetch Example

The Fetch API does not reject its promise merely because an HTTP response has a `4xx` or `5xx` status. Check `response.ok` or `response.status` explicitly.

```javascript
async function getUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      switch (response.status) {
        case 401:
          throw new Error("Authentication required.");

        case 403:
          throw new Error("Access denied.");

        case 404:
          throw new Error("Users endpoint not found.");

        case 429:
          throw new Error("Too many requests.");

        default:
          if (response.status >= 500) {
            throw new Error("Server temporarily unavailable.");
          }

          throw new Error(`Request failed: ${response.status}`);
      }
    }

    return await response.json();
  } catch (error) {
    console.error("API request failed:", error);
    throw error;
  }
}
```

# 🗁 HTTP Status Codes in Nginx

Nginx can return status codes directly, proxy responses from upstream applications, or generate error pages.

**Example: Custom error page**

```nginx
server {
    listen 80;
    server_name example.com;

    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;

    location = /404.html {
        root /var/www/html;
        internal;
    }

    location = /50x.html {
        root /var/www/html;
        internal;
    }
}
```

**Example: Return a specific status code**

```nginx
location = /maintenance {
    default_type application/json;

    return 503 '{"error":"Service temporarily unavailable"}';
}
```

# 🗁 HTTP Status Codes in cURL

The `-i` option displays response headers and the response body.

```bash
# Display complete response
curl -i https://example.com

# Display response headers only
curl -I https://example.com

# Display only the HTTP status code
curl -s -o /dev/null -w "%{http_code}\n" https://example.com

# Display status code and response time
curl -s -o /dev/null \
  -w "Status: %{http_code}\nTime: %{time_total}s\n" \
  https://example.com

# Follow redirects
curl -L -i https://example.com

# Send a POST request
curl -i -X POST https://example.com/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com"}'

# Test a specific endpoint
curl -i https://example.com/api/health
```

# 🗁 HTTP Status Code Troubleshooting Guide

| Status | Common Cause | What to Investigate |
|---|---|---|
| `400` | Malformed request | JSON, query parameters, headers, and request syntax |
| `401` | Authentication failure | Credentials, tokens, expiration, and authentication scheme |
| `403` | Authorization failure | User permissions, roles, policies, and access controls |
| `404` | Missing resource | URL, route configuration, resource identifier, and routing |
| `405` | Unsupported method | API method definitions and server configuration |
| `408` | Request timeout | Client network and server request timeout |
| `409` | Resource conflict | Current resource state and concurrent operations |
| `413` | Request too large | Upload limits and request body configuration |
| `415` | Unsupported media type | Content-Type and supported request formats |
| `422` | Semantic validation failure | Request fields and application validation rules |
| `429` | Rate limit | Request frequency and rate-limit configuration |
| `500` | Internal application error | Application logs, exceptions, and dependencies |
| `502` | Upstream failure | Reverse proxy, backend connectivity, and upstream response |
| `503` | Temporary unavailability | Service health, maintenance, and resource capacity |
| `504` | Upstream timeout | Backend latency, database queries, and gateway timeouts |

# 🗁 HTTP Status Code Decision Tree

```mermaid
flowchart TD
    A["HTTP Response Received"] --> B{"Status Code Class"}
    B -->|1xx| C["Continue Processing"]
    B -->|2xx| D["Request Successful"]
    B -->|3xx| E["Handle Redirection"]
    B -->|4xx| F["Inspect Client Request"]
    B -->|5xx| G["Inspect Server or Infrastructure"]

    F --> H{"Client Error"}
    H -->|400| I["Fix Request"]
    H -->|401| J["Authenticate"]
    H -->|403| K["Check Permissions"]
    H -->|404| L["Check Resource or URL"]
    H -->|409| M["Resolve Conflict"]
    H -->|422| N["Fix Validation Errors"]
    H -->|429| O["Respect Rate Limits"]

    G --> P{"Server Error"}
    P -->|500| Q["Inspect Application"]
    P -->|502| R["Inspect Upstream Service"]
    P -->|503| S["Check Service Availability"]
    P -->|504| T["Investigate Timeout"]
```

# 🗁 Important HTTP Status Code Best Practices

* Choose status codes based on the actual result of the request.
* Use `200` for successful requests that return a representation.
* Use `201` when a resource is created.
* Use `202` when processing is accepted but not completed.
* Use `204` when successful processing produces no response content.
* Use `400` for malformed or invalid requests.
* Use `401` for missing or invalid authentication credentials.
* Use `403` when access is refused.
* Use `404` when a resource is unavailable.
* Use `405` when the method is not allowed for the target resource.
* Use `409` for conflicts with the current resource state.
* Use `422` for syntactically valid but semantically unprocessable content.
* Use `429` for rate limiting.
* Use `500` for unexpected server failures.
* Use `503` for temporary service unavailability.
* Return appropriate headers such as `Location`, `Retry-After`, `Allow`, and `WWW-Authenticate` where applicable.
* Keep error response formats consistent across APIs.
* Never expose sensitive server internals in public error messages.
* Document API status codes so clients can handle responses consistently.

# 🗁 Frequently Asked Questions

**What is the difference between HTTP status codes and error codes?**

HTTP status codes describe the outcome of an HTTP request. Application error codes provide more specific information about business rules or application-level failures.

For example, an API may return `422 Unprocessable Content` with an application error code such as `INVALID_EMAIL`.

**Does a successful HTTP status always mean the application operation is complete?**

No. A `202 Accepted` response means that the request has been accepted for processing but the operation may still be running.

**Is `404` always a client error?**

It belongs to the `4xx` class, but the underlying cause may involve server routing, deployment, or resource configuration.

**Should every API error return `400`?**

No. Use the most appropriate status code for the actual condition, such as `401`, `403`, `404`, `409`, `422`, or `429`.

**Can a server return a `200` response containing an error?**

Technically, it can, but doing so for an unsuccessful operation is generally poor HTTP API design. Clients, caches, monitoring systems, and intermediaries rely on status codes to understand request outcomes.

**What is the difference between `PUT` and `PATCH`?**

`PUT` is generally used to replace a resource representation, while `PATCH` applies partial modifications. Their successful responses may use `200`, `201`, or `204`, depending on the operation's result.

# 🗁 Official References

* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9111 – HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
* [RFC 9112 – HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
* [RFC 9113 – HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
* [RFC 9114 – HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
* [RFC 4918 – WebDAV](https://www.rfc-editor.org/rfc/rfc4918)
* [RFC 6585 – Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585)
* [RFC 7725 – An HTTP Status Code to Report Legal Obstacles](https://www.rfc-editor.org/rfc/rfc7725)
* [RFC 8470 – Using Early Data in HTTP](https://www.rfc-editor.org/rfc/rfc8470)
* [RFC 9457 – Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
* [IANA – HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
* [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
* [MDN – HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
