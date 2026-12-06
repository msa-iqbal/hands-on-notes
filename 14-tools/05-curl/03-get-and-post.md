# GET and POST Requests with cURL

GET and POST are two of the most commonly used HTTP methods in web development and API communication.

They serve different purposes:

* **GET:** Retrieves information from a server.
* **POST:** Submits data to a server for processing or resource creation.

Understanding their behavior is essential when working with REST APIs, backend applications, web services, and HTTP-based integrations.

### 🖆 GET vs POST

| Characteristic | GET | POST |
|---|---|---|
| Primary purpose | Retrieve resources | Submit data |
| Request parameters | Commonly in URL | Commonly in request body |
| Request body | Generally not used | Commonly used |
| Safe | Yes | No |
| Idempotent | Yes | Not generally |
| Cacheable | Often | Not generally |
| Browser history | URL may be recorded | Request body is not part of URL |
| Bookmarkable | Usually | Not directly |
| Typical use | Search, listing, retrieval | Registration, login, creation, submission |

HTTP specifications do not categorically prohibit a GET request body, but its semantics are undefined for general-purpose HTTP use. Avoid relying on GET bodies for ordinary APIs.

# 🗁 Understanding GET Requests

### 🖆 What Is a GET Request?

GET requests retrieve a representation of a resource identified by a URL.

Example:

```bash
curl https://jsonplaceholder.typicode.com/posts/1
```

The server processes the request and returns the resource.

Example response:

```json
{
  "userId": 1,
  "id": 1,
  "title": "Example post",
  "body": "This is an example response."
}
```

### 🖆 Basic GET Request

```bash
curl --request GET \
  https://api.example.com/users
```

The `--request GET` option explicitly specifies the method.

However, GET is already cURL's default method when no request body or other method selection changes the behavior.

Therefore, this is also valid:

```bash
curl https://api.example.com/users
```

### 🖆 GET Request with Query Parameters

Query parameters allow clients to pass filtering, sorting, searching, and pagination information through the URL.

Example:

```bash
curl "https://api.example.com/users?role=developer&status=active"
```

The URL contains:

| Parameter | Value |
|---|---|
| `role` | `developer` |
| `status` | `active` |

### 🖆 Multiple Query Parameters

```bash
curl "https://api.example.com/products?category=electronics&sort=price&page=2&limit=20"
```

This request could represent:

* Category filtering.
* Price-based sorting.
* Page selection.
* Result pagination.

The actual behavior depends on the API implementation.

### 🖆 URL Encoding with GET

Special characters must be encoded correctly when constructing query strings.

For example, a search term containing spaces:

```bash
curl "https://api.example.com/search?q=software%20architecture"
```

Use `--get` and `--data-urlencode` to construct query parameters safely:

```bash
curl --get \
  --data-urlencode "q=software architecture" \
  --data-urlencode "category=web development" \
  https://api.example.com/search
```

This produces an appropriately encoded query string.

### 🖆 GET Request with Custom Headers

```bash
curl --request GET \
  --header "Accept: application/json" \
  --header "X-Client: Hands-on-Notes" \
  https://api.example.com/users
```

The headers communicate metadata and preferences to the server.

### 🖆 GET Request with Authentication

Bearer token:

```bash
curl --request GET \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  --header "Accept: application/json" \
  https://api.example.com/profile
```

Basic authentication:

```bash
curl --user username:password \
  https://api.example.com/profile
```

For production automation, prefer secure credential handling instead of embedding passwords or tokens directly in commands.

### 🖆 GET Request with Response Headers

Display response headers and body:

```bash
curl --include \
  https://api.example.com/users
```

Display only response headers:

```bash
curl --head \
  https://api.example.com/users
```

Save headers separately:

```bash
curl --dump-header headers.txt \
  --output users.json \
  https://api.example.com/users
```

### 🖆 GET Request with Pagination

Many APIs use pagination to divide large datasets into smaller responses.

Example:

```bash
curl "https://api.example.com/users?page=1&limit=10"
```

Another API may use offset-based pagination:

```bash
curl "https://api.example.com/users?offset=20&limit=10"
```

Common pagination parameters:

| Parameter | Description |
|---|---|
| `page` | Page number |
| `limit` | Maximum records per page |
| `offset` | Number of records to skip |
| `cursor` | Position marker for cursor-based pagination |
| `per_page` | Records returned per page |

Pagination conventions are API-specific.

### 🖆 GET Request with Filtering and Sorting

Filtering:

```bash
curl "https://api.example.com/orders?status=completed"
```

Sorting:

```bash
curl "https://api.example.com/products?sort=price&order=asc"
```

Combined filtering and sorting:

```bash
curl "https://api.example.com/products?category=books&sort=price&order=asc&page=1"
```

### 🖆 GET Request with Conditional Headers

Conditional requests help reduce unnecessary data transfers.

Using `If-None-Match`:

```bash
curl --include \
  --header 'If-None-Match: "abc123"' \
  https://api.example.com/products/10
```

Using `If-Modified-Since`:

```bash
curl --include \
  --header "If-Modified-Since: Wed, 21 Oct 2015 07:28:00 GMT" \
  https://api.example.com/products/10
```

When the resource has not changed, the server may return `304 Not Modified`.

# 🗁 Understanding POST Requests

### 🖆 What Is a POST Request?

POST requests submit data to a server for processing.

Common use cases include:

* Creating new records.
* Submitting registration forms.
* Sending login credentials.
* Uploading files.
* Submitting orders.
* Triggering application operations.
* Processing payments.

Example:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice","email":"alice@example.com"}' \
  https://api.example.com/users
```

### 🖆 Basic POST Request

```bash
curl --request POST \
  https://api.example.com/users
```

This sends a POST request without an explicitly supplied body.

A server may reject it if a request payload is required.

### 🖆 POST with JSON Data

JSON is a common format for submitting API data.

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice","email":"alice@example.com"}' \
  https://api.example.com/users
```

The `Content-Type` header identifies the body as JSON.

### 🖆 POST with Multiple JSON Fields

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --header "Accept: application/json" \
  --data '{
    "name": "Alice",
    "email": "alice@example.com",
    "role": "developer",
    "active": true
  }' \
  https://api.example.com/users
```

This request submits a JSON object containing several fields.

### 🖆 POST with JSON from a File

Create a file named `user.json`:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "role": "developer"
}
```

Submit it:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data @user.json \
  https://api.example.com/users
```

This is useful when payloads become large or need to be reused.

### 🖆 POST with URL-Encoded Form Data

HTML forms traditionally submit data using `application/x-www-form-urlencoded`.

Example:

```bash
curl --request POST \
  --data "username=alice&password=secret" \
  https://api.example.com/login
```

cURL automatically uses the appropriate form content type when `--data` is used without a conflicting explicit Content-Type header.

For values containing spaces and special characters, use:

```bash
curl --request POST \
  --data-urlencode "username=alice smith" \
  --data-urlencode "department=software engineering" \
  https://api.example.com/register
```

### 🖆 POST with Multipart Form Data

Multipart form data is commonly used for browser-style forms and file uploads.

Example:

```bash
curl --request POST \
  --form "name=Alice" \
  --form "email=alice@example.com" \
  https://api.example.com/register
```

cURL generates the multipart boundary and corresponding Content-Type header automatically.

Do not manually set the multipart Content-Type without also supplying the correct boundary.

### 🖆 POST with File Upload

```bash
curl --request POST \
  --form "file=@document.pdf" \
  https://api.example.com/upload
```

Upload a file with additional metadata:

```bash
curl --request POST \
  --form "file=@profile.jpg" \
  --form "description=Profile picture" \
  --form "category=images" \
  https://api.example.com/upload
```

The API must support multipart uploads and use the expected field names.

### 🖆 POST with Custom Headers

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --header "Accept: application/json" \
  --header "X-Client: Hands-on-Notes" \
  --header "X-Request-ID: req-1001" \
  --data '{"name":"Alice"}' \
  https://api.example.com/users
```

### 🖆 POST with Bearer Token Authentication

```bash
curl --request POST \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice"}' \
  https://api.example.com/users
```

### 🖆 POST with Basic Authentication

```bash
curl --user username:password \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice"}' \
  https://api.example.com/users
```

# 🗁 Understanding cURL Data Options

cURL provides several options for sending request bodies.

| Option | Purpose |
|---|---|
| `-d` | Sends request data |
| `--data` | Sends URL-encoded data by default |
| `--data-raw` | Sends data without interpreting `@` as a file prefix |
| `--data-binary` | Sends data without the normal text-oriented processing |
| `--data-urlencode` | URL-encodes supplied data |
| `-F` | Sends multipart form data |
| `--form` | Long form of `-F` |
| `-T` | Uploads a file using the transfer protocol's upload mechanism |

### 🖆 Difference Between --data and --data-binary

`--data` is commonly used for ordinary form or JSON request bodies.

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice"}' \
  https://api.example.com/users
```

`--data-binary` is useful when preserving file contents, including newlines and binary data, matters.

```bash
curl --request POST \
  --header "Content-Type: application/octet-stream" \
  --data-binary @payload.bin \
  https://api.example.com/upload
```

### 🖆 Difference Between --data and -F

Use `--data` for URL-encoded or explicitly typed request bodies.

```bash
curl --data "name=Alice" \
  https://api.example.com/users
```

Use `-F` for multipart form submissions:

```bash
curl --form "name=Alice" \
  --form "file=@document.pdf" \
  https://api.example.com/upload
```

# 🗁 GET and POST in REST APIs

REST APIs commonly use HTTP methods to express operations on resources.

Consider a resource named `users`.

| Operation | Method | Endpoint |
|---|---|---|
| Retrieve all users | GET | `/users` |
| Retrieve one user | GET | `/users/10` |
| Create a user | POST | `/users` |
| Replace a user | PUT | `/users/10` |
| Update selected fields | PATCH | `/users/10` |
| Delete a user | DELETE | `/users/10` |

### 🖆 REST API Request Flow

```mermaid
sequenceDiagram
    participant Client as cURL Client
    participant API as REST API
    participant DB as Database

    Client->>API: GET /users
    API->>DB: Retrieve users
    DB-->>API: User records
    API-->>Client: 200 OK + JSON

    Client->>API: POST /users + JSON
    API->>DB: Insert user
    DB-->>API: Created record
    API-->>Client: 201 Created + JSON
```

### 🖆 Complete CRUD Example

Retrieve users:

```bash
curl https://api.example.com/users
```

Retrieve a specific user:

```bash
curl https://api.example.com/users/10
```

Create a user:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice","email":"alice@example.com"}' \
  https://api.example.com/users
```

Replace a user:

```bash
curl --request PUT \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice Smith","email":"alice.smith@example.com"}' \
  https://api.example.com/users/10
```

Update selected fields:

```bash
curl --request PATCH \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice Johnson"}' \
  https://api.example.com/users/10
```

Delete a user:

```bash
curl --request DELETE \
  https://api.example.com/users/10
```

These examples demonstrate common REST conventions. The actual API must implement the corresponding endpoints.

# 🗁 Handling GET and POST Responses

### 🖆 Display the HTTP Status Code

```bash
curl --silent \
  --output /dev/null \
  --write-out "%{http_code}\n" \
  https://api.example.com/users
```

### 🖆 Display Status and Response Time

```bash
curl --silent \
  --output /dev/null \
  --write-out "Status: %{http_code}\nTotal Time: %{time_total}s\n" \
  https://api.example.com/users
```

### 🖆 Preserve Error Response Bodies

```bash
curl --fail-with-body \
  --silent \
  --show-error \
  https://api.example.com/users
```

### 🖆 Capture Response Headers and Body

```bash
curl --dump-header headers.txt \
  --output response.json \
  https://api.example.com/users
```

### 🖆 Inspect the Full Request and Response

```bash
curl --verbose \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{"name":"Alice"}' \
  https://api.example.com/users
```

Verbose output can expose authentication headers and other sensitive values. Redact them before sharing logs.

# 🗁 GET and POST Security Considerations

### 🖆 Sensitive Data in GET URLs

Avoid placing passwords, API keys, or private tokens in query parameters.

Example of an insecure design:

```text
https://api.example.com/login?username=alice&password=secret
```

URLs may be recorded in:

* Browser history.
* Web server access logs.
* Reverse proxy logs.
* Monitoring systems.
* Analytics systems.
* Referrer information in some navigation scenarios.

Use an appropriate authentication flow instead.

### 🖆 HTTPS for Sensitive Requests

Use HTTPS when sending sensitive data:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --data '{"email":"alice@example.com"}' \
  https://api.example.com/register
```

TLS protects the request and response during transport when certificate validation succeeds.

### 🖆 Avoid Exposing Credentials

Do not routinely write credentials directly into commands:

```bash
curl --user username:password https://api.example.com/profile
```

Shell history and process inspection may expose sensitive values.

For interactive use, cURL can prompt for a password:

```bash
curl --user username https://api.example.com/profile
```

For automation, use a controlled secrets-management mechanism or protected configuration files.

### 🖆 CSRF Considerations

POST does not automatically prevent Cross-Site Request Forgery (CSRF).

Applications using cookie-based authentication should implement appropriate CSRF protections, such as:

* CSRF tokens.
* SameSite cookie attributes.
* Origin validation.
* Referer validation where appropriate.

A cURL request can help test CSRF-related server behavior, but it does not reproduce all browser security behavior automatically.

### 🖆 GET Request Side Effects

GET requests should be safe and should not perform operations that change application state.

Avoid API designs that use GET to:

* Delete resources.
* Change account settings.
* Transfer funds.
* Submit transactions.
* Modify user permissions.

Such actions should use methods and authorization mechanisms appropriate to the operation.

# 🗁 Practical Development Scenarios

### 🖆 Scenario: Search an Application API

```bash
curl --get \
  --header "Accept: application/json" \
  --data-urlencode "q=javascript developer" \
  --data-urlencode "location=Dhaka" \
  https://api.example.com/jobs/search
```

This sends a GET request with encoded search parameters.

### 🖆 Scenario: Register a New User

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --header "Accept: application/json" \
  --data '{
    "name": "Alice",
    "email": "alice@example.com",
    "password": "REPLACE_WITH_TEST_PASSWORD"
  }' \
  https://api.example.com/register
```

This submits registration data as JSON. Use test credentials and follow the application's password-handling requirements.

### 🖆 Scenario: Submit a Contact Form

```bash
curl --request POST \
  --data-urlencode "name=Alice" \
  --data-urlencode "email=alice@example.com" \
  --data-urlencode "message=I would like more information." \
  https://api.example.com/contact
```

### 🖆 Scenario: Upload a Profile Image

```bash
curl --request POST \
  --header "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  --form "avatar=@profile.jpg" \
  https://api.example.com/profile/avatar
```

### 🖆 Scenario: Retrieve a Paginated Product List

```bash
curl --get \
  --header "Accept: application/json" \
  --data-urlencode "category=electronics" \
  --data-urlencode "page=2" \
  --data-urlencode "limit=20" \
  https://api.example.com/products
```

# 🗁 Troubleshooting GET and POST Requests

### 🖆 GET Returns Unexpected Results

Check:

* Query parameter names.
* Parameter values.
* URL encoding.
* Authentication requirements.
* Pagination defaults.
* Cache behavior.
* API endpoint and version.

### 🖆 POST Returns 400 Bad Request

Check:

* JSON syntax.
* Required fields.
* Field data types.
* Content-Type header.
* Validation rules.
* Request body structure.

### 🖆 POST Returns 415 Unsupported Media Type

The server does not accept the submitted media type.

For JSON, include:

```bash
--header "Content-Type: application/json"
```

For multipart form submissions, use `--form` and allow cURL to construct the boundary.

### 🖆 POST Returns 401 Unauthorized

Check:

* Missing credentials.
* Invalid or expired token.
* Incorrect authentication scheme.
* Missing token scopes.

### 🖆 POST Returns 403 Forbidden

Check:

* User permissions.
* Role requirements.
* CSRF protections.
* API authorization rules.
* IP restrictions.

### 🖆 POST Creates Duplicate Records

POST is not generally idempotent. Retrying a request after an uncertain network outcome may create duplicate resources.

For operations where duplicates are unacceptable, an API may support idempotency keys:

```bash
curl --request POST \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: order-10001" \
  --data '{"productId":10,"quantity":2}' \
  https://api.example.com/orders
```

The server must explicitly implement and validate idempotency-key behavior. Merely sending this header does not guarantee deduplication.

# 🗁 Best Practices

* Use GET for retrieval and POST for submission or processing.
* Keep sensitive information out of URLs.
* Use HTTPS for authenticated communication.
* Encode query parameters correctly.
* Use JSON with an explicit Content-Type header when submitting JSON.
* Use `--form` for multipart form submissions.
* Use `--data-binary` when exact file contents must be preserved.
* Validate API responses and HTTP status codes.
* Use timeouts for automated requests.
* Protect credentials and access tokens.
* Understand retry behavior before automatically repeating POST requests.
* Use idempotency keys when supported for duplicate-sensitive operations.
* Follow the API contract rather than assuming every endpoint follows identical conventions.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Send a GET request to retrieve a single post.
* Retrieve a list of users.
* Send a GET request with multiple query parameters.
* Display the HTTP status code.
* Send a POST request containing JSON.
* Save the POST response to a file.

### 🖆 Intermediate Exercises

* Send URL-encoded form data.
* Submit JSON from a local file.
* Send multiple custom headers.
* Test Basic authentication.
* Test Bearer token authentication.
* Submit a multipart form.
* Compare `--data`, `--data-raw`, and `--data-binary`.
* Inspect the full request using verbose mode.

### 🖆 Advanced Exercises

* Build a shell script that performs GET and POST operations against an API.
* Implement an API registration workflow.
* Create a paginated data-retrieval script.
* Test conditional GET requests.
* Implement a request retry strategy that avoids unsafe duplicate submissions.
* Test an API's idempotency-key behavior if supported.
* Capture and validate HTTP status codes and response bodies.
* Build a complete CRUD testing script.

# 🗁 Knowledge Check

* What is the primary difference between GET and POST?
* Why are query parameters commonly used with GET?
* What is the purpose of `--data-urlencode`?
* How do you send JSON using cURL?
* What is the difference between URL-encoded and multipart form data?
* What does `--data-binary` do?
* Why should sensitive information not be placed in GET URLs?
* Why is POST not generally idempotent?
* What is an idempotency key?
* Why should multipart Content-Type boundaries not be manually omitted?
* How can you submit JSON from a local file?
* What security protections are relevant to cookie-authenticated POST requests?

# 🗁 References

* [cURL Command-Line Manual](https://curl.se/docs/manpage.html)
* [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
* [HTTP PATCH — RFC 5789](https://www.rfc-editor.org/rfc/rfc5789)
* [MDN — GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/GET)
* [MDN — POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST)
* [MDN — HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
* [OWASP — Cross-Site Request Forgery Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
