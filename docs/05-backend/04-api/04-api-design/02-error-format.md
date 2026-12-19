# API Error Format

API error handling defines how a server communicates failures to clients.

When an API request cannot be completed, the server should return a meaningful HTTP status code and a structured response describing the problem.

For example:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested resource was not found"
  }
}
```

A consistent error format helps API consumers:

* Understand why a request failed.
* Identify the type of failure.
* Display useful messages to users.
* Handle errors programmatically.
* Correct invalid requests.
* Implement retries when appropriate.
* Debug integration problems.

Without a consistent error structure, every endpoint may return failures in a different format, making client-side error handling unnecessarily complicated.

# 🗁 Why Consistent Error Responses Matter

Consider an API that returns different structures for different failures.

Validation error:

```json
{
  "message": "Invalid email address"
}
```

Authentication error:

```json
{
  "error": "Unauthorized"
}
```

Resource error:

```json
{
  "status": 404,
  "details": "User not found"
}
```

Server error:

```json
{
  "success": false,
  "message": "Something went wrong"
}
```

A client must implement separate parsing logic for each response.

A consistent format solves this problem.

For example:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields"
  }
}
```

The same structure can be used across authentication, authorization, validation, resource, and server errors.

# 🗁 HTTP Status Codes

HTTP status codes communicate the general outcome of a request.

An API should select a status code that accurately represents the failure.

Common error status codes include:

| Status | Name | Meaning |
| --- | --- | --- |
| 400 | Bad Request | The request cannot be processed because it is invalid |
| 401 | Unauthorized | Authentication is required or invalid |
| 403 | Forbidden | The caller is not permitted to perform the operation |
| 404 | Not Found | The requested resource does not exist or is not available to the caller |
| 405 | Method Not Allowed | The HTTP method is not supported for the resource |
| 406 | Not Acceptable | The server cannot provide an acceptable representation |
| 408 | Request Timeout | The server did not receive the complete request in time |
| 409 | Conflict | The request conflicts with the current resource state |
| 410 | Gone | The resource is no longer available and this is known to be permanent |
| 413 | Content Too Large | The request content exceeds the server's accepted limit |
| 415 | Unsupported Media Type | The request uses an unsupported content type |
| 422 | Unprocessable Content | The content is syntactically valid but cannot be processed semantically |
| 429 | Too Many Requests | The caller exceeded a rate limit |
| 500 | Internal Server Error | An unexpected server-side failure occurred |
| 501 | Not Implemented | The server does not support the requested functionality |
| 502 | Bad Gateway | A gateway received an invalid response from an upstream server |
| 503 | Service Unavailable | The server is temporarily unable to handle the request |
| 504 | Gateway Timeout | A gateway did not receive a timely upstream response |

The choice between some client error codes depends on the API's conventions and the nature of the failure.

For example, an API may use `400` for validation failures or distinguish semantically invalid content using `422`.

The important requirement is to document and apply the chosen convention consistently.

# 🗁 Error Response Structure

A practical JSON error response can contain:

* `code`: A stable machine-readable error identifier.
* `message`: A human-readable explanation.
* `details`: Optional structured information about the failure.
* `requestId`: An identifier for tracing the request.
* `timestamp`: The time the error occurred.

Example:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields",
    "details": [
      {
        "field": "email",
        "code": "INVALID_FORMAT",
        "message": "Enter a valid email address"
      },
      {
        "field": "password",
        "code": "TOO_SHORT",
        "message": "Password must contain at least 12 characters"
      }
    ],
    "requestId": "req-123456",
    "timestamp": "2026-11-22T08:00:00.000Z"
  }
}
```

This format separates the general error from field-specific details.

Clients can use the stable codes to implement conditional behavior without depending on message wording.

# 🗁 Machine-Readable Error Codes

An error code identifies the type of failure independently of its human-readable message.

Examples:

```text
VALIDATION_ERROR
INVALID_CREDENTIALS
AUTHENTICATION_REQUIRED
ACCESS_DENIED
RESOURCE_NOT_FOUND
RESOURCE_CONFLICT
RATE_LIMIT_EXCEEDED
INTERNAL_SERVER_ERROR
```

Error codes should be:

* Stable across compatible API releases.
* Consistent across endpoints.
* Meaningful to developers.
* Independent of localized message text.
* Documented in API documentation.

Avoid using human-readable messages as the only way to identify errors.

For example, a client should not need to compare:

```javascript
if (error.message === "User not found") {
  // Handle missing user.
}
```

Prefer:

```javascript
if (error.code === "RESOURCE_NOT_FOUND") {
  // Handle missing resource.
}
```

Messages may change, but machine-readable codes should remain stable.

# 🗁 Validation Error Format

Validation errors occur when request data does not satisfy the API's input requirements.

Example request:

```http
POST /api/v1/users
Content-Type: application/json
```

```json
{
  "name": "",
  "email": "invalid-email",
  "age": -5
}
```

Possible response:

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/json
```

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields",
    "details": [
      {
        "field": "name",
        "code": "REQUIRED",
        "message": "Name is required"
      },
      {
        "field": "email",
        "code": "INVALID_FORMAT",
        "message": "Enter a valid email address"
      },
      {
        "field": "age",
        "code": "OUT_OF_RANGE",
        "message": "Age must be a positive number"
      }
    ]
  }
}
```

A structured `details` array makes it easier for clients to display field-specific validation messages.

The API should avoid returning internal validation implementation details, database queries, or sensitive input values.

# 🗁 Authentication Error Format

Authentication errors occur when the server cannot establish the caller's identity.

Common causes include:

* Missing credentials.
* Invalid credentials.
* Expired access tokens.
* Invalid authentication tokens.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
Content-Type: application/json
```

```json
{
  "error": {
    "code": "AUTHENTICATION_REQUIRED",
    "message": "Valid authentication credentials are required"
  }
}
```

The `WWW-Authenticate` header communicates the applicable HTTP authentication challenge.

Avoid revealing unnecessary details about authentication failures.

For example, a login endpoint should generally avoid revealing whether a particular email address exists.

# 🗁 Authorization Error Format

Authorization errors occur when an authenticated caller does not have permission to perform an operation.

Example:

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json
```

```json
{
  "error": {
    "code": "ACCESS_DENIED",
    "message": "You do not have permission to perform this operation"
  }
}
```

A `403` response indicates that the request is understood but access is not permitted.

Some APIs deliberately return `404` for inaccessible resources to avoid revealing their existence.

The choice should follow the application's security and information-disclosure requirements.

# 🗁 Resource Not Found Error

A resource-not-found error occurs when the requested resource cannot be found.

Example:

```http
GET /api/v1/users/user-999
```

Response:

```http
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "The requested user was not found"
  }
}
```

The code can be resource-specific or use a general identifier such as `RESOURCE_NOT_FOUND`.

The important thing is to choose a convention and apply it consistently.

# 🗁 Conflict Error Format

A conflict occurs when a request cannot be completed because it conflicts with the current state of a resource.

Examples:

* Creating a user with an email that already exists.
* Updating a resource using an outdated version.
* Attempting an invalid state transition.
* Creating a duplicate relationship.

Example:

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "error": {
    "code": "EMAIL_ALREADY_EXISTS",
    "message": "An account with this email address already exists"
  }
}
```

For concurrent updates, the response may include information that helps the client resolve the conflict.

For example, an API using optimistic concurrency can require an `If-Match` header and return `412 Precondition Failed` when the supplied entity tag does not match the current representation.

# 🗁 Rate Limit Error Format

A rate-limit error occurs when a client sends too many requests within a defined period.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
Content-Type: application/json
```

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Try again later",
    "details": {
      "retryAfter": 60
    }
  }
}
```

The `Retry-After` header communicates when the client may retry.

Depending on the rate-limiting implementation, the server may also expose rate-limit policy information through additional headers.

Clients should respect retry information and avoid immediately repeating rejected requests.

# 🗁 Internal Server Error Format

Internal server errors occur when an unexpected failure prevents the server from completing a request.

Example:

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/json
```

```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "An unexpected error occurred",
    "requestId": "req-123456"
  }
}
```

Production APIs should not expose:

* Stack traces.
* Database connection strings.
* Internal file paths.
* SQL queries.
* Secret keys.
* Environment variables.
* Internal service credentials.
* Sensitive infrastructure information.

Detailed diagnostics belong in server-side logs and traces.

The request identifier allows developers to locate the corresponding diagnostic information.

# 🗁 Error Format Using RFC 9457

RFC 9457 defines a standard format for communicating HTTP API problems.

It is commonly called **Problem Details for HTTP APIs**.

It provides a standardized representation for error responses.

Example:

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
```

```json
{
  "type": "https://api.example.com/problems/resource-not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "The requested user was not found",
  "instance": "/api/v1/users/user-999"
}
```

Important properties:

| Property | Purpose |
| --- | --- |
| `type` | URI identifying the problem type |
| `title` | Short, human-readable problem title |
| `status` | HTTP status code associated with the problem |
| `detail` | Explanation specific to this occurrence |
| `instance` | URI identifying the specific occurrence |

The `type` property should ideally identify a stable problem definition.

The `status` property is informational; the actual HTTP response status remains authoritative.

RFC 9457 also permits extension members.

For example:

```json
{
  "type": "https://api.example.com/problems/validation",
  "title": "Validation Failed",
  "status": 422,
  "detail": "The request contains invalid fields",
  "errors": [
    {
      "field": "email",
      "message": "Enter a valid email address"
    }
  ]
}
```

RFC 9457 is useful when designing interoperable APIs because clients can recognize a standard problem representation across different services.

# 🗁 Choosing Between a Custom Format and RFC 9457

Both approaches can work well.

| Consideration | Custom error format | RFC 9457 |
| --- | --- | --- |
| Standardization | Application-defined | Standardized |
| Response structure | Flexible | Defined core members |
| Compatibility | Depends on API design | Broadly interoperable |
| Extension fields | Supported by convention | Explicitly supported |
| Content type | Usually `application/json` | `application/problem+json` |

If an application already has an established error envelope, maintaining it consistently may be appropriate.

For a new API, RFC 9457 is a strong default because it provides a recognized standard.

# 🗁 Error Handling in Node.js and Express

A centralized error-handling system prevents each route from implementing its own response format.

A custom application error class can represent expected failures.

```javascript
export class AppError extends Error {
  constructor(message, statusCode, code) {
    super(message);

    this.name = "AppError";
    this.statusCode = statusCode;
    this.code = code;
  }
}
```

Example usage:

```javascript
import { AppError } from "./errors.js";

function getUser(userId) {
  const user = null;

  if (!user) {
    throw new AppError(
      "The requested user was not found",
      404,
      "USER_NOT_FOUND"
    );
  }

  return user;
}
```

A centralized Express error middleware can convert application errors into consistent responses.

```javascript
export function errorHandler(error, req, res, next) {
  if (res.headersSent) {
    return next(error);
  }

  const statusCode = error.statusCode ?? 500;

  const isOperational = error instanceof AppError;

  const response = {
    error: {
      code: isOperational
        ? error.code
        : "INTERNAL_SERVER_ERROR",

      message: isOperational
        ? error.message
        : "An unexpected error occurred",

      requestId: req.id,
    },
  };

  if (!isOperational) {
    console.error(error);
  }

  res.status(statusCode).json(response);
}
```

This example assumes `AppError` is imported into the middleware module.

For Express 5, rejected promises from async route handlers are automatically forwarded to error middleware.

In Express 4, async errors generally need explicit forwarding or an async wrapper.

The error handler should be registered after the application's routes and other middleware.

# 🗁 Error Handling with NestJS

NestJS provides built-in HTTP exceptions.

Example:

```typescript
import {
  Controller,
  Get,
  NotFoundException,
  Param,
} from "@nestjs/common";

@Controller("users")
export class UsersController {
  @Get(":id")
  findOne(@Param("id") id: string) {
    const user = null;

    if (!user) {
      throw new NotFoundException("User not found");
    }

    return user;
  }
}
```

NestJS converts the exception into an HTTP error response.

For consistent application-wide formatting, implement a custom exception filter.

Example:

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
} from "@nestjs/common";

@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const context = host.switchToHttp();

    const response = context.getResponse();
    const request = context.getRequest();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const message =
      exception instanceof HttpException
        ? exception.message
        : "An unexpected error occurred";

    response.status(status).json({
      error: {
        code: "HTTP_ERROR",
        message,
        requestId: request.id,
      },
    });
  }
}
```

Register the filter globally:

```typescript
import { APP_FILTER } from "@nestjs/core";

@Module({
  providers: [
    {
      provide: APP_FILTER,
      useClass: GlobalExceptionFilter,
    },
  ],
})
export class AppModule {}
```

This is a simplified example. A production filter should distinguish known exceptions, map stable application error codes, preserve appropriate HTTP headers, and avoid exposing internal exception messages.

# 🗁 Error Handling on the Client

Clients should parse structured error responses and handle them according to their machine-readable codes.

Example using `fetch`:

```javascript
async function getUser(userId) {
  const response = await fetch(
    `/api/v1/users/${userId}`
  );

  const body = await response.json();

  if (!response.ok) {
    const error = new Error(body.error.message);

    error.status = response.status;
    error.code = body.error.code;
    error.details = body.error.details;

    throw error;
  }

  return body.data;
}
```

Usage:

```javascript
try {
  const user = await getUser("user-101");

  console.log(user);
} catch (error) {
  if (error.code === "USER_NOT_FOUND") {
    console.log("User does not exist");
  } else if (error.status === 401) {
    console.log("Authentication is required");
  } else {
    console.error(error);
  }
}
```

The client should distinguish between errors that require user action and errors that may be temporary.

For example:

* `400`: Correct the request.
* `401`: Authenticate or refresh credentials when appropriate.
* `403`: Do not repeat the same unauthorized operation.
* `404`: Handle the missing resource.
* `409`: Resolve the resource conflict.
* `429`: Respect the retry instructions.
* `500`: Treat the failure as unexpected.
* `503`: Consider retrying with an appropriate backoff strategy.

# 🗁 Retryable and Non-Retryable Errors

Not every error should trigger an automatic retry.

**Usually non-retryable without changing the request:**

* `400 Bad Request`
* `401 Unauthorized`
* `403 Forbidden`
* `404 Not Found`
* `422 Unprocessable Content`

**Potentially retryable:**

* `408 Request Timeout`
* `429 Too Many Requests`
* `500 Internal Server Error`
* `502 Bad Gateway`
* `503 Service Unavailable`
* `504 Gateway Timeout`

Retry decisions should also consider the HTTP method, operation semantics, and whether the client knows the outcome of the original request.

For example, retrying a payment creation request after a network timeout could accidentally create duplicate payments if the server processed the original request.

Use idempotency keys or another reliable deduplication mechanism for operations that may be retried.

# 🗁 Error Logging and Request Correlation

Error responses help API clients, while server-side logs help developers investigate failures.

A request identifier connects the two.

Example response:

```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "An unexpected error occurred",
    "requestId": "req-abc123"
  }
}
```

Corresponding structured server log:

```json
{
  "level": "error",
  "requestId": "req-abc123",
  "method": "POST",
  "path": "/api/v1/orders",
  "error": "Database connection failed",
  "timestamp": "2026-11-22T08:00:00.000Z"
}
```

A request ID should be generated or validated by trusted server infrastructure.

If an application accepts an externally supplied correlation identifier, it should validate its format and length rather than trusting arbitrary input.

Useful logging practices include:

* Log unexpected exceptions with stack traces.
* Record request identifiers.
* Include relevant service and operation information.
* Avoid logging passwords, tokens, and sensitive personal information.
* Keep internal diagnostics separate from public responses.
* Use structured logging for searchable error records.

# 🗁 Localization of Error Messages

Machine-readable error codes should remain stable regardless of language.

Human-readable messages can be localized.

For example:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields"
  }
}
```

A localized response might provide the message in another language:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "অনুরোধে কিছু ভুল তথ্য রয়েছে"
  }
}
```

The client should rely on `code` for programmatic handling, not compare translated messages.

The API can select a language through the `Accept-Language` request header when localization is supported.

# 🗁 Common Error Design Mistakes

**Returning HTTP 200 for failed operations**

Avoid returning a success status when the request failed.

Use an appropriate HTTP error status.

**Using one status code for every failure**

Distinguish authentication, authorization, validation, conflict, and server errors.

**Returning unstable error codes**

Do not make clients depend on message text or implementation-specific exception names.

**Exposing internal exceptions**

Do not return stack traces, SQL errors, or infrastructure details to public clients.

**Inconsistent response structures**

Use a common error envelope or a standard format such as RFC 9457.

**Providing vague messages**

Prefer useful messages that explain the problem without revealing sensitive information.

**Returning sensitive validation values**

Do not echo passwords, access tokens, payment credentials, or other secrets in error details.

**Ignoring retry behavior**

Document rate-limit and temporary service failure behavior so clients can recover appropriately.

**Using incorrect HTTP status codes**

The HTTP response status and any status field in the body should accurately represent the failure.

# 🗁 Practical Exercises

**Exercise: Design an error format**

Create a consistent JSON error structure with a machine-readable code, message, details, and request identifier.

**Exercise: Implement validation errors**

Create an API endpoint that validates name, email, and password fields and returns structured validation details.

**Exercise: Implement authentication errors**

Return consistent responses for missing, invalid, and expired authentication credentials.

**Exercise: Implement centralized Express error handling**

Create an application error class and a global error middleware.

**Exercise: Implement a NestJS exception filter**

Build a global exception filter that converts exceptions into a consistent API response.

**Exercise: Implement RFC 9457**

Return `application/problem+json` responses for resource, validation, and server errors.

**Exercise: Implement client-side error handling**

Create a reusable API client that parses error responses and exposes status codes and machine-readable error identifiers.

**Exercise: Implement retry behavior**

Handle temporary failures and rate limits using exponential backoff and appropriate retry limits.

**Exercise: Add request correlation**

Generate a request identifier and include it in both API error responses and structured server logs.

# 🗁 Key Takeaways

* API error handling communicates failures through HTTP status codes and structured response bodies.
* Consistent error formats simplify client-side error handling.
* Machine-readable error codes should be stable and independent of message text.
* Validation errors should provide structured field-level details.
* Authentication and authorization failures should be represented accurately.
* `409 Conflict` is useful for state conflicts, while `412 Precondition Failed` can represent failed request preconditions.
* `429 Too Many Requests` should communicate retry information when appropriate.
* Production error responses must not expose internal implementation details.
* RFC 9457 provides a standardized Problem Details format.
* Express error middleware and NestJS exception filters support centralized error handling.
* Clients should distinguish retryable and non-retryable failures.
* Request identifiers connect public error responses with internal diagnostics.
* A well-designed error format improves API usability, reliability, and maintainability.
