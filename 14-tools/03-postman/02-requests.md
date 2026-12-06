# Postman Requests

An HTTP request is a message sent by a client to a server to retrieve information, create resources, update data, or perform other operations.

In Postman, a request represents a configurable HTTP operation. You can define its method, URL, parameters, headers, authentication, body, and execution settings.

Requests are the fundamental building blocks of Postman collections and API workflows.

This document covers request configuration, execution, HTTP methods, parameters, headers, bodies, and practical request patterns.

# 🗁 Anatomy of a Postman Request

A typical Postman request consists of several components:

| Component | Responsibility |
|---|---|
| Method | Defines the HTTP operation |
| URL | Identifies the target endpoint |
| Params | Configures query parameters |
| Authorization | Provides authentication credentials |
| Headers | Defines request metadata |
| Body | Contains data sent to the server |
| Scripts | Executes pre-request or post-response logic |
| Settings | Controls request-specific behavior |

Example:

```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN

{
  "name": "Muhammad",
  "email": "muhammad@example.com"
}
```

# 🗁 Creating a Request

To create an HTTP request:

1. Open Postman.
2. Select an existing workspace.
3. Create a new HTTP request.
4. Choose an HTTP method.
5. Enter the request URL.
6. Configure parameters, headers, authentication, or body as required.
7. Click Send.
8. Inspect the response.

A request can be saved directly into a collection for reuse.

# 🗁 HTTP Methods

HTTP methods define the intended operation on a resource.

### 🖆 GET

GET retrieves a resource without requesting a state-changing operation.

Example:

```http
GET https://jsonplaceholder.typicode.com/users/1
```

Expected response: A JSON representation of a user.

Typical use cases:

* Retrieve users.
* Fetch products.
* Read order information.
* Retrieve application configuration.

GET requests should not be used to perform state-changing operations.

### 🖆 POST

POST submits data for processing.

Example:

```http
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json
```

Request body:

```json
{
  "title": "Postman Tutorial",
  "body": "Learning HTTP requests",
  "userId": 1
}
```

Typical use cases:

* Create resources.
* Submit forms.
* Authenticate users.
* Trigger application operations.

POST is not inherently idempotent. Repeating a POST request can create multiple resources unless the API implements duplicate protection.

### 🖆 PUT

PUT creates or replaces the state of a target resource, depending on the API's implementation and resource semantics.

Example:

```http
PUT https://api.example.com/users/42
Content-Type: application/json
```

Request body:

```json
{
  "name": "Muhammad Iqbal",
  "email": "iqbal@example.com",
  "active": true
}
```

Typical use cases:

* Replace a user resource.
* Replace product information.
* Update a complete configuration resource.

PUT is defined as idempotent by HTTP semantics.

### 🖆 PATCH

PATCH applies partial modifications to a resource.

Example:

```http
PATCH https://api.example.com/users/42
Content-Type: application/json
```

Request body:

```json
{
  "name": "Updated User"
}
```

Typical use cases:

* Update a user's name.
* Change an account status.
* Modify selected product fields.

PATCH is not inherently idempotent. Its behavior depends on the patch document and API implementation.

### 🖆 DELETE

DELETE requests removal of a resource's association with its current functionality.

Example:

```http
DELETE https://api.example.com/users/42
```

Typical use cases:

* Delete a user.
* Remove a product.
* Cancel a resource.
* Delete an application record.

A successful DELETE request may return `200 OK`, `202 Accepted`, or `204 No Content`, depending on the API.

### 🖆 HEAD

HEAD retrieves the response headers that would be returned for a corresponding GET request, without the response body.

Example:

```http
HEAD https://api.example.com/users/42
```

Useful for checking:

* Resource availability.
* Content type.
* Content length, when provided.
* Last modification metadata.

### 🖆 OPTIONS

OPTIONS requests information about the communication options available for a target resource.

Example:

```http
OPTIONS https://api.example.com/users
```

It is commonly used by browsers during CORS preflight requests.

A server might return:

```http
Allow: GET, POST, OPTIONS
```

# 🗁 HTTP Method Comparison

| Method | Safe | Idempotent | Typical Purpose |
|---|---|---|---|
| GET | Yes | Yes | Retrieve data |
| HEAD | Yes | Yes | Retrieve headers |
| OPTIONS | Yes | Yes | Discover communication options |
| POST | No | No | Submit or create |
| PUT | No | Yes | Replace resource |
| PATCH | No | Not guaranteed | Partial modification |
| DELETE | No | Yes | Remove resource |

Safety and idempotency are HTTP semantic properties, not guarantees that every application implementation is free from side effects.

# 🗁 Working with Request URLs

The request URL identifies the server and resource.

Example:

```text
https://api.example.com/v1/products/100?include=category
```

URL components:

| Component | Value |
|---|---|
| Scheme | `https` |
| Host | `api.example.com` |
| API version | `v1` |
| Resource | `products` |
| Resource ID | `100` |
| Query parameter | `include=category` |

### 🖆 Base URLs

A base URL represents the common part of an API endpoint.

Example:

```text
https://api.example.com/api/v1
```

You can store it in a Postman variable:

```text
{{base_url}}
```

Then configure requests using:

```text
{{base_url}}/users
{{base_url}}/products
{{base_url}}/orders
```

This makes it easier to switch between environments.

### 🖆 Path Parameters

Path parameters identify a specific resource or nested resource.

Example:

```text
GET /users/42
```

Here, `42` identifies the user.

In Postman, enter the URL:

```text
https://api.example.com/users/:userId
```

Configure the path variable:

```text
userId = 42
```

The resulting request targets:

```text
https://api.example.com/users/42
```

### 🖆 Query Parameters

Query parameters provide additional information to an endpoint.

Example:

```text
GET /products?category=electronics&limit=10
```

Parameters:

| Key | Value |
|---|---|
| category | electronics |
| limit | 10 |

Postman's Params section provides a key-value interface for managing query parameters.

Example:

```text
Key          Value
category     electronics
limit        10
sort         price
```

Postman constructs the query string from the enabled parameters.

### 🖆 URL Encoding

Special characters in URL components must be encoded when required.

For example:

```text
Original: Muhammad Iqbal
Encoded:  Muhammad%20Iqbal
```

Reserved characters can have special URL meanings. Use appropriate URL encoding rather than manually replacing arbitrary characters.

# 🗁 Working with Request Headers

HTTP headers provide metadata about a request.

Example:

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
User-Agent: PostmanRuntime
```

Important headers:

| Header | Purpose |
|---|---|
| Accept | Specifies acceptable response media types |
| Content-Type | Specifies request body media type |
| Authorization | Provides authentication credentials |
| User-Agent | Identifies the client |
| Cache-Control | Provides caching directives |
| If-None-Match | Supports conditional requests using entity tags |
| If-Modified-Since | Supports conditional requests based on modification time |
| Origin | Identifies the request's origin in browser-related contexts |
| Accept-Language | Specifies preferred response languages |

### 🖆 Adding Headers in Postman

1. Open a request.
2. Select Headers.
3. Add a header key.
4. Enter its value.
5. Enable or disable the header as needed.
6. Send the request.

Example:

| Key | Value |
|---|---|
| Accept | application/json |
| Content-Type | application/json |

Postman may automatically add certain headers based on the selected body format or request configuration. Inspect the actual outgoing request when debugging.

### 🖆 Custom Headers

APIs sometimes require application-specific headers.

Example:

```http
X-API-Version: 2026-01
X-Client-Name: InventoryService
X-Request-ID: request-12345
```

Use the exact header names and values specified by the API contract.

# 🗁 Working with Request Bodies

A request body contains data sent to the server.

Postman provides multiple body modes.

### 🖆 None

Use None when the request does not require a body.

Common examples:

* GET requests.
* HEAD requests.
* DELETE requests without a body requirement.

### 🖆 Form Data

Form-data sends data using `multipart/form-data`.

It is useful for:

* File uploads.
* Forms containing multiple fields.
* Requests combining text fields and files.

Example:

| Key | Value | Type |
|---|---|---|
| name | Muhammad | Text |
| email | <iqbal@example.com> | Text |
| avatar | profile.png | File |

Postman generates the multipart boundary automatically. Do not manually set an incomplete multipart `Content-Type` header.

### 🖆 URL Encoded

The `application/x-www-form-urlencoded` format encodes form fields into the request body.

Example:

```text
username=muhammad&password=example
```

This format is commonly used by traditional HTML forms and some authentication endpoints.

### 🖆 Raw

Raw mode sends the request body as text in a selected format.

Common formats include:

* JSON.
* Text.
* JavaScript.
* HTML.
* XML.

Example JSON:

```json
{
  "name": "Mechanical Keyboard",
  "price": 89.99,
  "quantity": 10
}
```

For JSON APIs, select JSON and ensure the server receives:

```http
Content-Type: application/json
```

### 🖆 Binary

Binary mode sends a file as the request body.

It is useful for APIs that accept raw file uploads.

Example use cases:

* Upload a PDF.
* Send an image.
* Submit a binary document.
* Transfer an archive.

# 🗁 Configuring Authentication

Authentication determines how a client proves its identity.

Postman supports multiple authentication methods.

Common options include:

* No Auth.
* API Key.
* Bearer Token.
* Basic Auth.
* Digest Auth.
* OAuth 1.0.
* OAuth 2.0.
* AWS Signature.

Example Bearer token:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Example API key:

```http
X-API-Key: YOUR_API_KEY
```

The authentication method must match the API's requirements.

Authentication configuration is covered in detail in the dedicated authentication document.

# 🗁 Request Settings

Postman provides request-specific settings that affect execution.

Depending on the application version, available settings can include:

* Automatically following redirects.
* Handling SSL certificate verification.
* Managing cookies.
* Configuring request timeouts.
* Encoding URL parameters.
* Disabling automatic response decompression.

Change settings only when you understand their impact.

For example, disabling SSL certificate verification can help isolate a certificate problem during controlled testing, but it should not become a permanent security configuration.

# 🗁 Sending and Inspecting Requests

After configuring a request, select Send.

Postman displays the response in the response viewer.

Inspect these response properties:

| Property | What to Check |
|---|---|
| Status | HTTP result |
| Body | Returned application data |
| Headers | Response metadata |
| Cookies | Cookies returned by the server |
| Time | Request duration |
| Size | Response payload information |

A response with `200 OK` can still contain incorrect application data.

Validate the response against the API contract.

# 🗁 Understanding Redirects

An HTTP redirect tells the client that the requested resource or operation should be handled using another location or response path.

Common redirect status codes include:

* `301 Moved Permanently`
* `302 Found`
* `303 See Other`
* `307 Temporary Redirect`
* `308 Permanent Redirect`

Postman can automatically follow redirects depending on request settings.

When debugging unexpected behavior, inspect redirect settings and the final response URL.

# 🗁 Request Cookies

Cookies are small pieces of state exchanged between clients and servers through HTTP headers.

A server can send a cookie using:

```http
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

A client can send cookies in subsequent requests:

```http
Cookie: session_id=abc123
```

Postman provides cookie management capabilities for inspecting and managing cookies associated with domains.

Important cookie attributes include:

| Attribute | Purpose |
|---|---|
| HttpOnly | Restricts access through browser JavaScript |
| Secure | Restricts transmission to secure connections |
| SameSite | Controls cross-site cookie sending behavior |
| Domain | Controls applicable hosts |
| Path | Controls applicable URL paths |
| Expires | Defines an expiration date |
| Max-Age | Defines a maximum lifetime |

# 🗁 Request Execution Flow

The following diagram illustrates how a request is prepared, transmitted, and inspected.

```mermaid
flowchart TD
    A[Create Request] --> B[Select HTTP Method]
    B --> C[Configure URL]
    C --> D[Add Parameters and Headers]
    D --> E[Configure Authentication]
    E --> F[Configure Request Body]
    F --> G[Send Request]
    G --> H[Server Processes Request]
    H --> I[Receive HTTP Response]
    I --> J[Inspect Status and Headers]
    J --> K[Inspect Response Body]
    K --> L[Save Request]
```

# 🗁 Common Request Errors

### 🖆 400 Bad Request

Possible causes:

* Invalid JSON.
* Missing required fields.
* Incorrect parameter values.
* Invalid request structure.

Check the request body and API validation requirements.

### 🖆 401 Unauthorized

Possible causes:

* Missing credentials.
* Invalid access token.
* Expired token.
* Incorrect authentication scheme.

Verify the Authorization configuration.

### 🖆 403 Forbidden

The server understood the request but refuses to authorize it.

Check account permissions, roles, scopes, and resource access policies.

### 🖆 404 Not Found

Possible causes:

* Incorrect endpoint.
* Incorrect resource ID.
* Wrong API version.
* Resource does not exist.

Verify the URL and resource identifier.

### 🖆 405 Method Not Allowed

The endpoint does not support the selected HTTP method.

Check the API documentation and allowed methods.

### 🖆 415 Unsupported Media Type

The server does not support the request body's media type.

Check the `Content-Type` header and body format.

### 🖆 422 Unprocessable Content

The request may be syntactically valid but fail application-level validation.

Inspect the response body for field-level errors.

### 🖆 429 Too Many Requests

The client has exceeded a rate limit.

Check rate-limit headers and follow the API's retry policy.

### 🖆 500 Internal Server Error

The server encountered an unexpected condition.

Inspect server logs when available. A client-side request may be valid even when the server fails.

# 🗁 Debugging Requests

Use a systematic debugging process.

1. Verify the request URL.
2. Confirm the HTTP method.
3. Inspect query and path parameters.
4. Check request headers.
5. Verify authentication.
6. Inspect the request body.
7. Open the Postman Console.
8. Inspect the response status and body.
9. Compare the request with the API documentation.
10. Reproduce the request using another HTTP client if necessary.

For additional debugging, compare the actual outgoing request with the intended request rather than relying only on what is visible in the request editor.

# 🗁 Practical Examples

### 🖆 Example: Retrieve All Users

```http
GET https://jsonplaceholder.typicode.com/users
```

Expected result: An array of sample user objects.

### 🖆 Example: Retrieve a Specific User

```http
GET https://jsonplaceholder.typicode.com/users/1
```

Expected result: A single user object.

### 🖆 Example: Create a Post

```http
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json
```

Body:

```json
{
  "title": "Postman Requests",
  "body": "Understanding HTTP methods",
  "userId": 1
}
```

### 🖆 Example: Update a Post

```http
PUT https://jsonplaceholder.typicode.com/posts/1
Content-Type: application/json
```

Body:

```json
{
  "id": 1,
  "title": "Updated Post",
  "body": "Updated content",
  "userId": 1
}
```

### 🖆 Example: Partially Update a Post

```http
PATCH https://jsonplaceholder.typicode.com/posts/1
Content-Type: application/json
```

Body:

```json
{
  "title": "Partially Updated Post"
}
```

### 🖆 Example: Delete a Post

```http
DELETE https://jsonplaceholder.typicode.com/posts/1
```

JSONPlaceholder is a demonstration API. Its write operations simulate behavior and do not persist changes as a production database would.

# 🗁 Best Practices

* Use the correct HTTP method for each operation.
* Keep request URLs consistent.
* Store reusable base URLs in variables.
* Use query parameters for filtering and pagination.
* Use path parameters to identify resources.
* Set appropriate request headers.
* Select the correct body format.
* Follow the API's authentication requirements.
* Inspect actual outgoing requests during debugging.
* Validate response status and content.
* Save reusable requests into collections.
* Never expose real credentials in examples or shared requests.

# 🗁 Practical Exercises

**Exercise 1: HTTP Methods**

Create requests using GET, POST, PUT, PATCH, and DELETE against JSONPlaceholder.

Observe the differences in request configuration and responses.

**Exercise 2: Query Parameters**

Send:

```text
https://jsonplaceholder.typicode.com/posts?userId=1
```

Identify how the query parameter filters the returned data.

**Exercise 3: Path Parameters**

Send:

```text
https://jsonplaceholder.typicode.com/users/2
```

Change the resource ID and compare the responses.

**Exercise 4: Request Headers**

Add:

```http
Accept: application/json
```

Inspect the outgoing request using the Postman Console.

**Exercise 5: Request Body**

Create a POST request with a JSON body containing a title, body, and user ID.

**Exercise 6: Error Investigation**

Send a request using an unsupported method or invalid endpoint.

Inspect the response and determine whether the problem originates from the method, URL, or server behavior.

# 🗁 Further Reading

* [Postman Documentation — Sending Requests](https://learning.postman.com/docs/sending-requests/requests/)
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [HTTP PATCH — RFC 5789](https://www.rfc-editor.org/rfc/rfc5789)
* [MDN HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
* [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
