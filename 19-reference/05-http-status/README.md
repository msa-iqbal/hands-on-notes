# HTTP Status Codes

HTTP status codes are standardized three-digit response codes returned by an HTTP server to indicate the result of a client's request. They communicate whether a request was successful, whether additional action is required, or whether an error occurred.

Understanding HTTP status codes is essential for frontend and backend development, REST API design, web server administration, debugging, and application monitoring.

# 🗁 Learning Objectives

By completing this section, you will understand:

* The structure and classification of HTTP status codes.
* The meaning of informational, successful, redirection, client error, and server error responses.
* Common HTTP status codes and their practical use cases.
* How status codes affect browser behavior, API clients, and caching.
* How to select appropriate status codes when designing REST APIs.
* How to troubleshoot HTTP errors using browser developer tools and command-line utilities.

# 🗁 HTTP Status Code Structure

An HTTP status code consists of three digits. Its first digit identifies the response category.

| Category | Range | Meaning |
|---|---:|---|
| 1xx | 100–199 | Informational |
| 2xx | 200–299 | Success |
| 3xx | 300–399 | Redirection |
| 4xx | 400–499 | Client errors |
| 5xx | 500–599 | Server errors |

# 🗁 HTTP Request and Response Flow

The following diagram illustrates how a client sends an HTTP request and receives a response containing a status code.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as HTTP Server
    C->>S: HTTP Request
    S->>S: Process Request
    S-->>C: HTTP Response + Status Code
    alt 2xx Success
        C->>C: Process Response
    else 3xx Redirection
        C->>C: Follow Redirect When Applicable
    else 4xx Client Error
        C->>C: Handle Request Error
    else 5xx Server Error
        C->>C: Handle Server Failure
    else 1xx Informational
        C->>C: Continue Request Processing
    end
```

# 🗁 HTTP Status Code Categories

### 🖆 1xx – Informational

These responses indicate that the server has received the request and that the request-processing process is continuing.

Common examples:

* `100 Continue` – The server received the request headers, and the client may continue sending the request body.
* `101 Switching Protocols` – The server agrees to switch the communication protocol.
* `102 Processing` – The server has received and is processing the request. This is defined by WebDAV.
* `103 Early Hints` – The server provides preliminary response headers that can help the client prepare for the final response.

Detailed documentation: [01-1xx-informational.md](./01-1xx-informational.md)

### 🖆 2xx – Success

These responses indicate that the client's request was successfully received, understood, and accepted or processed.

Common examples:

* `200 OK` – The request succeeded.
* `201 Created` – A new resource was successfully created.
* `202 Accepted` – The request was accepted for processing, but processing may not be complete.
* `204 No Content` – The request succeeded, but there is no response content.
* `206 Partial Content` – The server is returning the requested portion of a resource.

Detailed documentation: [02-2xx-success.md](./02-2xx-success.md)

### 🖆 3xx – Redirection

These responses indicate that the client must take additional action to complete the request, commonly by navigating to another URL.

Common examples:

* `301 Moved Permanently` – The resource has permanently moved to another URL.
* `302 Found` – The resource is temporarily available at another URL.
* `303 See Other` – The client should retrieve another resource, generally using GET.
* `304 Not Modified` – The resource has not changed since the client's cached version.
* `307 Temporary Redirect` – The resource is temporarily available at another URL, preserving the request method.
* `308 Permanent Redirect` – The resource has permanently moved, preserving the request method.

Detailed documentation: [03-3xx-redirection.md](./03-3xx-redirection.md)

### 🖆 4xx – Client Errors

These responses indicate that the request contains an error or cannot be fulfilled because of something associated with the client request.

Common examples:

* `400 Bad Request` – The server cannot process the request because of invalid syntax or malformed input.
* `401 Unauthorized` – Authentication is required or the supplied authentication credentials are invalid.
* `403 Forbidden` – The server understands the request but refuses to authorize it.
* `404 Not Found` – The requested resource cannot be found.
* `405 Method Not Allowed` – The HTTP method is not supported for the requested resource.
* `409 Conflict` – The request conflicts with the current state of the resource.
* `422 Unprocessable Content` – The request content is syntactically valid but cannot be processed semantically.
* `429 Too Many Requests` – The client has sent too many requests within a given period.

Detailed documentation: [04-4xx-client-errors.md](./04-4xx-client-errors.md)

### 🖆 5xx – Server Errors

These responses indicate that the server failed to fulfill an apparently valid request because of an error on the server side or an upstream dependency.

Common examples:

* `500 Internal Server Error` – An unexpected server-side error occurred.
* `501 Not Implemented` – The server does not support the functionality required to fulfill the request.
* `502 Bad Gateway` – A gateway or proxy received an invalid response from an upstream server.
* `503 Service Unavailable` – The server is temporarily unable to handle the request.
* `504 Gateway Timeout` – A gateway or proxy did not receive a timely response from an upstream server.

Detailed documentation: [05-5xx-server-errors.md](./05-5xx-server-errors.md)

# 🗁 Complete HTTP Status Code Reference

| File | Description |
|---|---|
| [01-1xx-informational.md](./01-1xx-informational.md) | Informational response codes |
| [02-2xx-success.md](./02-2xx-success.md) | Successful response codes |
| [03-3xx-redirection.md](./03-3xx-redirection.md) | Redirection response codes |
| [04-4xx-client-errors.md](./04-4xx-client-errors.md) | Client error response codes |
| [05-5xx-server-errors.md](./05-5xx-server-errors.md) | Server error response codes |
| [06-status-code-cheatsheet.md](./06-status-code-cheatsheet.md) | Quick reference and commonly used status codes |

# 🗁 Practical HTTP Status Code Examples

### 🖆 Successful API Response

A server may return `200 OK` when a resource is retrieved successfully.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

### 🖆 Resource Creation

A server may return `201 Created` after successfully creating a resource.

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/102

{
  "id": 102,
  "name": "Jane Doe"
}
```

### 🖆 Client Error

A server may return `404 Not Found` when a requested resource does not exist.

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "Not Found",
  "message": "The requested resource does not exist."
}
```

### 🖆 Server Error

A server may return `500 Internal Server Error` when an unexpected application error occurs.

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "error": "Internal Server Error",
  "message": "An unexpected error occurred."
}
```

# 🗁 Inspecting HTTP Status Codes

You can inspect HTTP status codes using several development tools.

### 🖆 Using curl

```bash
# Display response headers
curl -I https://example.com

# Display only the HTTP status code
curl -s -o /dev/null -w "%{http_code}\n" https://example.com

# Display headers and response body
curl -i https://example.com

# Follow HTTP redirects
curl -L -I https://example.com

# Display detailed request and response information
curl -v https://example.com
```

### 🖆 Using Browser Developer Tools

1. Open a website in your browser.
2. Open Developer Tools using `F12` or `Ctrl + Shift + I`.
3. Navigate to the **Network** tab.
4. Reload the page.
5. Select an HTTP request.
6. Inspect the **Status Code** in the response details.

### 🖆 Using JavaScript Fetch API

```javascript
async function fetchUser() {
  try {
    const response = await fetch("https://example.com/api/users/101");

    console.log("Status:", response.status);
    console.log("Status Text:", response.statusText);
    console.log("Successful:", response.ok);

    if (!response.ok) {
      throw new Error(`HTTP Error: ${response.status}`);
    }

    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error("Request failed:", error.message);
  }
}

fetchUser();
```

# 🗁 Best Practices

* Return the most accurate HTTP status code for each API operation.
* Use `200 OK` for successful requests that return a response representation.
* Use `201 Created` when a resource is successfully created.
* Use `204 No Content` when the request succeeds without a response body.
* Use `400 Bad Request` for malformed or invalid requests.
* Use `401 Unauthorized` when valid authentication is missing or unsuccessful.
* Use `403 Forbidden` when the authenticated or unauthenticated client is not permitted to access a resource.
* Use `404 Not Found` when the requested resource cannot be found.
* Use `409 Conflict` when a request conflicts with the current resource state.
* Use `422 Unprocessable Content` for semantically invalid request content when appropriate.
* Use `429 Too Many Requests` for rate-limiting responses.
* Use `500 Internal Server Error` for unexpected server failures.
* Use `503 Service Unavailable` for temporary service unavailability.
* Include useful, consistent error response bodies without exposing internal implementation details.
* Use appropriate response headers, such as `Location`, `Retry-After`, and caching headers.
* Keep API status-code behavior consistent across endpoints.

# 🗁 Important Notes

* HTTP status codes are standardized, but applications and frameworks may differ in how they generate or handle responses.
* Not every status code is commonly used in everyday application development.
* A successful HTTP status code does not necessarily mean the returned business data is correct.
* A `404` response may be intentionally returned to avoid revealing whether a protected resource exists.
* A `401` response generally requires an appropriate `WWW-Authenticate` challenge.
* A `204 No Content` response must not contain response content.
* A `304 Not Modified` response is associated with conditional requests and cache validation.
* Redirect behavior can differ between `301`, `302`, `303`, `307`, and `308`, particularly regarding request methods.
* An HTTP response status alone does not reveal the root cause of a failure. Application logs, server logs, network traces, and upstream service health may also be needed.

# 🗁 Learning Path

Follow the files in the listed order to understand HTTP status codes progressively:

1. Informational responses (`1xx`)
2. Successful responses (`2xx`)
3. Redirection responses (`3xx`)
4. Client error responses (`4xx`)
5. Server error responses (`5xx`)
6. Complete status-code cheatsheet

# 🗁 Official References

* [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
* [RFC 9111 – HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
* [IANA – HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
* [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
