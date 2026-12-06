# API Error Handling

Error handling is an essential part of API design. Every API must communicate failures clearly so that consumers can understand what went wrong and determine how to respond.

Errors can occur for many reasons:

* Invalid request parameters.
* Missing required fields.
* Authentication failures.
* Insufficient permissions.
* Resources that do not exist.
* Conflicting operations.
* Database failures.
* External service failures.
* Network timeouts.
* Unexpected application errors.

A well-designed API provides consistent error responses, meaningful HTTP status codes, stable error identifiers, and actionable information without exposing internal implementation details.

# 🗁 Learning Objectives

After completing this document, you should understand:

* API error handling fundamentals.
* HTTP error status codes.
* Client errors and server errors.
* Standardized error response structures.
* Error codes and messages.
* Validation error handling.
* Exception handling in backend applications.
* Error propagation across services.
* Logging and correlation identifiers.
* Security considerations.
* Retryable and non-retryable errors.
* API error handling best practices.

# 🗁 What Is API Error Handling?

API error handling is the process of detecting, processing, and communicating failures that occur during API request execution.

Consider a client requesting a product:

```http
GET /api/products/9999 HTTP/1.1
Host: api.example.com
Accept: application/json
```

If the product does not exist, the API should return a meaningful response.

```http
HTTP/1.1 404 Not Found
Content-Type: application/json
```

```json
{
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "The requested product does not exist"
  }
}
```

The client can understand the failure without knowing how the backend implemented product retrieval.

# 🗁 Why Consistent Error Handling Matters

Consistent error handling provides several benefits:

* Predictable client behavior.
* Easier debugging.
* Better user experience.
* Improved application monitoring.
* Simpler frontend error handling.
* Better integration between services.
* Reduced information leakage.
* Easier automated testing.

An API should not return completely different error structures for similar failures.

# 🗁 Error Categories

API errors can be grouped into several categories.

**Client Errors**

These occur when the request cannot be processed because of something about the request or the client's access.

Examples:

* Invalid JSON.
* Missing required parameters.
* Invalid identifiers.
* Unauthorized requests.
* Forbidden operations.
* Resource conflicts.

**Server Errors**

These occur when the server fails to fulfill an otherwise valid request.

Examples:

* Unexpected application exceptions.
* Database unavailability.
* Internal dependency failures.
* Upstream service errors.
* Resource exhaustion.

**Network and Infrastructure Errors**

These occur outside the normal application request-processing flow.

Examples:

* DNS resolution failures.
* Connection refused.
* Connection reset.
* TLS handshake failures.
* Gateway timeouts.

Not every network failure produces an HTTP response. A client may receive a connection error before communicating with the API server.

# 🗁 HTTP Status Code Classes

HTTP status codes communicate the general outcome of a request.

| Class | Meaning | Typical Usage |
|---|---|---|
| 1xx | Informational | Request processing information |
| 2xx | Success | Request successfully processed |
| 3xx | Redirection | Additional action or redirection |
| 4xx | Client error | Request cannot be fulfilled as submitted |
| 5xx | Server error | Server failed to fulfill a valid request |

Error responses primarily use the 4xx and 5xx classes.

# 🗁 Common Client Error Status Codes

**400 Bad Request**

The server cannot process the request because its syntax or supplied data is invalid.

Example:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "The request contains invalid parameters"
  }
}
```

Typical situations:

* Malformed JSON.
* Invalid query parameter values.
* Incorrect parameter formats.
* Invalid request structure.

**401 Unauthorized**

The request requires valid authentication credentials or the supplied credentials are invalid.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
Content-Type: application/json
```

```json
{
  "error": {
    "code": "UNAUTHENTICATED",
    "message": "Valid authentication credentials are required"
  }
}
```

**403 Forbidden**

The server understands the request but refuses to authorize it.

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

**404 Not Found**

The requested resource does not exist or the server does not expose it to the requester.

Example:

```http
HTTP/1.1 404 Not Found
```

**405 Method Not Allowed**

The resource does not support the HTTP method used.

Example:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
```

**409 Conflict**

The request conflicts with the current state of the resource.

Examples:

* Attempting to create a duplicate record.
* Updating a resource with an outdated version.
* Performing an operation that violates a state transition.

**410 Gone**

The requested resource is no longer available and the condition is expected to be permanent.

**413 Content Too Large**

The request body exceeds the server's configured size limit.

**415 Unsupported Media Type**

The server does not support the request representation format.

Example:

```http
Content-Type: application/xml
```

When the endpoint accepts only JSON, the server may reject this request.

**422 Unprocessable Content**

The server understands the content type and request syntax, but cannot process the supplied instructions or data.

Example:

```json
{
  "name": "",
  "price": -10
}
```

**429 Too Many Requests**

The client has exceeded a request rate limit.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

# 🗁 Common Server Error Status Codes

**500 Internal Server Error**

An unexpected server-side failure occurred.

Examples:

* Unhandled exceptions.
* Unexpected application state.
* Programming errors.

**501 Not Implemented**

The server does not support the functionality required to fulfill the request.

**502 Bad Gateway**

A gateway or proxy received an invalid response from an upstream server.

**503 Service Unavailable**

The service is temporarily unable to handle the request.

Possible reasons:

* Maintenance.
* Overloaded infrastructure.
* Temporary dependency unavailability.
* Service shutdown.

**504 Gateway Timeout**

A gateway or proxy did not receive a timely response from an upstream server.

# 🗁 Choosing the Correct Status Code

Status codes should describe the actual HTTP outcome.

| Scenario | Recommended Status |
|---|---|
| Invalid request syntax | 400 |
| Missing or invalid credentials | 401 |
| Authenticated but not permitted | 403 |
| Resource not found | 404 |
| Unsupported HTTP method | 405 |
| Duplicate resource conflict | 409 |
| Request body too large | 413 |
| Unsupported content type | 415 |
| Semantically invalid content | 422 |
| Request rate exceeded | 429 |
| Unexpected application failure | 500 |
| Upstream service failure | 502 |
| Temporary service unavailability | 503 |
| Upstream timeout | 504 |

Avoid returning `200 OK` for failed operations simply because the application successfully executed an HTTP request handler.

# 🗁 Standardized Error Response Structure

An API should use a consistent response structure for errors.

A common structure contains:

* Error code.
* Human-readable message.
* Optional detailed information.
* Optional field-level validation errors.
* Request or correlation identifier.

Example:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The submitted data is invalid",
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
    "requestId": "req_8f7a91"
  }
}
```

The structure should be predictable across endpoints.

# 🗁 Error Codes

An error code is a stable machine-readable identifier representing a specific failure.

Examples:

```text
VALIDATION_ERROR
INVALID_EMAIL
INVALID_PASSWORD
UNAUTHENTICATED
ACCESS_DENIED
RESOURCE_NOT_FOUND
DUPLICATE_RESOURCE
RATE_LIMIT_EXCEEDED
INTERNAL_SERVER_ERROR
```

Error codes should:

* Be unique within the API's error namespace.
* Have stable meanings.
* Be documented.
* Avoid implementation-specific details.
* Allow clients to handle failures programmatically.

Clients should generally use error codes rather than parsing human-readable messages.

For example:

```javascript
if (error.code === "INVALID_EMAIL") {
  showEmailValidationMessage();
}
```

# 🗁 Error Messages

Error messages explain what happened in language understandable to API consumers.

Good:

```json
{
  "code": "INVALID_EMAIL",
  "message": "Enter a valid email address"
}
```

Poor:

```json
{
  "message": "Error at user.service.js line 87"
}
```

Error messages should be:

* Clear.
* Concise.
* Actionable when appropriate.
* Safe to expose.
* Consistent with the error code.

Avoid returning raw exception messages to clients.

# 🗁 Field-Level Validation Errors

Validation errors should identify which fields caused a request to fail.

Example request:

```json
{
  "name": "",
  "email": "invalid-email",
  "age": -5
}
```

Response:

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/json
```

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "One or more fields are invalid",
    "details": [
      {
        "field": "name",
        "message": "Name is required"
      },
      {
        "field": "email",
        "message": "Email address is invalid"
      },
      {
        "field": "age",
        "message": "Age must be a positive number"
      }
    ]
  }
}
```

Field-level errors allow frontend applications to display useful feedback next to the relevant input controls.

# 🗁 RFC 9457 Problem Details

RFC 9457 defines a standard format for HTTP API error responses called Problem Details.

It uses the media type:

```http
Content-Type: application/problem+json
```

Example:

```http
HTTP/1.1 404 Not Found
Content-Type: application/problem+json
```

```json
{
  "type": "https://api.example.com/problems/product-not-found",
  "title": "Product Not Found",
  "status": 404,
  "detail": "The requested product does not exist",
  "instance": "/api/products/9999"
}
```

Common fields:

| Field | Description |
|---|---|
| type | URI identifying the problem type |
| title | Short human-readable problem summary |
| status | HTTP status code |
| detail | Explanation specific to this occurrence |
| instance | URI identifying the specific occurrence |

Additional fields can be included for application-specific information.

RFC 9457 provides a standardized foundation for interoperable error responses. APIs should choose a consistent format and document it.

# 🗁 Validation Error Handling

Validation should happen before business operations are executed.

Typical validation stages:

1. Request syntax validation.
2. Content type validation.
3. Required field validation.
4. Data type validation.
5. Format validation.
6. Range validation.
7. Business rule validation.
8. Authorization checks.

For example, a product creation request may require:

```json
{
  "name": "Mechanical Keyboard",
  "price": 89.99,
  "stock": 20
}
```

Possible validation rules:

| Field | Rule |
|---|---|
| name | Required string |
| price | Positive number |
| stock | Non-negative integer |

Validation errors should be returned in a consistent structure.

# 🗁 Authentication and Authorization Errors

Authentication and authorization failures should be handled distinctly.

**Authentication Failure**

A client cannot establish a valid identity.

Common causes:

* Missing access token.
* Invalid access token.
* Expired credentials.
* Invalid API key.

Typical response:

```http
HTTP/1.1 401 Unauthorized
```

**Authorization Failure**

The identity is known, but the requested operation is not permitted.

Common causes:

* Insufficient role permissions.
* Missing resource ownership.
* Restricted administrative operation.
* Organization-level access restrictions.

Typical response:

```http
HTTP/1.1 403 Forbidden
```

Some systems intentionally return `404 Not Found` instead of `403` when revealing resource existence would expose sensitive information. This should be an intentional and consistent security policy.

# 🗁 Resource Conflict Errors

A conflict occurs when a request cannot be applied because of the current state of a resource.

Example: attempting to register an email address that already exists.

```http
HTTP/1.1 409 Conflict
Content-Type: application/json
```

```json
{
  "error": {
    "code": "EMAIL_ALREADY_REGISTERED",
    "message": "An account with this email address already exists"
  }
}
```

Other examples include:

* Updating a resource with an outdated version.
* Booking an already reserved seat.
* Deleting a resource that has active dependencies.
* Repeating a state transition that is no longer valid.

# 🗁 Global Exception Handling

Backend applications should centralize unexpected exception handling.

Without centralized handling, individual endpoints may produce inconsistent responses and duplicate error-processing logic.

A typical architecture:

```mermaid
flowchart TD
    A[Incoming API Request] --> B[Route Handler]
    B --> C[Service Layer]
    C --> D[Repository or External Service]
    D --> E{Operation Successful?}
    E -- Yes --> F[Return Success Response]
    E -- No --> G[Raise or Propagate Error]
    G --> H[Global Error Handler]
    H --> I[Log Error]
    I --> J[Build Standard Error Response]
    J --> K[Return HTTP Error Response]
```

The global error handler should:

* Identify known application errors.
* Map errors to appropriate HTTP status codes.
* Produce the standard response structure.
* Record diagnostic information.
* Avoid exposing sensitive internal details.
* Handle unexpected exceptions safely.

# 🗁 Error Handling with Node.js and Express

Express supports centralized error middleware.

Example custom error class:

```javascript
class AppError extends Error {
  constructor(message, statusCode, code) {
    super(message);

    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;

    Error.captureStackTrace(this, this.constructor);
  }
}
```

Example route:

```javascript
app.get("/api/products/:id", async (req, res, next) => {
  try {
    const product = await Product.findById(req.params.id);

    if (!product) {
      throw new AppError(
        "Product not found",
        404,
        "PRODUCT_NOT_FOUND"
      );
    }

    res.status(200).json({
      data: product
    });
  } catch (error) {
    next(error);
  }
});
```

Global error middleware:

```javascript
app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;

  const code = err.code || "INTERNAL_SERVER_ERROR";

  const message = err.isOperational
    ? err.message
    : "An unexpected error occurred";

  if (statusCode >= 500) {
    console.error({
      message: err.message,
      stack: err.stack,
      requestId: req.id
    });
  }

  res.status(statusCode).json({
    error: {
      code,
      message,
      requestId: req.id
    }
  });
});
```

The error middleware should be registered after routes.

In production, diagnostic information should be sent to an appropriate logging system rather than exposed through the API response.

# 🗁 Asynchronous Error Handling

Asynchronous operations can fail because of database, network, or external service errors.

Example:

```javascript
async function getProduct(productId) {
  try {
    return await Product.findById(productId);
  } catch (error) {
    throw new AppError(
      "Unable to retrieve product",
      500,
      "PRODUCT_RETRIEVAL_FAILED"
    );
  }
}
```

When wrapping errors, preserve the original error as a cause where supported:

```javascript
throw new Error(
  "Product retrieval failed",
  {
    cause: error
  }
);
```

This preserves diagnostic context while allowing the API to expose a safe public message.

# 🗁 Error Propagation Across Layers

Errors may originate in different application layers.

```mermaid
flowchart TD
    A[HTTP Controller] --> B[Application Service]
    B --> C[Domain Logic]
    C --> D[Repository]
    D --> E[Database]
    E --> F[Database Error]
    F --> D
    D --> C
    C --> B
    B --> A
    A --> G[HTTP Error Mapping]
    G --> H[API Response]
```

Each layer should handle errors according to its responsibility.

**Repository Layer**

Handles persistence-specific failures.

**Service Layer**

Handles business operations and domain errors.

**Controller Layer**

Maps application outcomes to HTTP responses.

**Global Error Handler**

Handles unexpected failures and provides consistent responses.

Avoid leaking database-specific errors directly into the public API.

# 🗁 Error Handling in Microservices

In distributed systems, a request may pass through multiple services.

For example:

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Order as Order Service
    participant Payment as Payment Service
    participant DB as Database

    Client->>Gateway: Create order
    Gateway->>Order: Forward request
    Order->>DB: Save pending order
    DB-->>Order: Order saved
    Order->>Payment: Process payment
    Payment-->>Order: Payment service unavailable
    Order->>Order: Apply failure policy
    Order-->>Gateway: Operation failed
    Gateway-->>Client: Standard API error
```

Important considerations include:

* Preserving the original failure context.
* Mapping downstream failures appropriately.
* Avoiding unnecessary exposure of internal service names.
* Propagating correlation identifiers.
* Applying timeouts and controlled retries.
* Preventing cascading failures.
* Handling partially completed operations.

A downstream `500` response should not automatically be copied into every upstream response. The receiving service must interpret the failure in the context of its own API contract.

# 🗁 Retryable and Non-Retryable Errors

Not every error should be retried.

**Potentially Retryable Errors**

Examples:

* Temporary network failure.
* Temporary service unavailability.
* Gateway timeout.
* Rate-limit response after the specified waiting period.

**Generally Non-Retryable Errors**

Examples:

* Invalid request.
* Invalid credentials.
* Insufficient permissions.
* Invalid field values.
* Unsupported media type.

Retry behavior depends on the operation and its idempotency properties.

For example, retrying a payment creation request without duplicate protection could charge a customer more than once.

Clients should respect `Retry-After` when supplied and use bounded retry policies with backoff and jitter where appropriate.

# 🗁 Logging API Errors

Error logging helps developers identify and investigate production failures.

Useful log fields include:

| Field | Purpose |
|---|---|
| timestamp | When the failure occurred |
| requestId | Identifies the request |
| correlationId | Connects related operations |
| method | HTTP method |
| path | Requested endpoint |
| statusCode | Returned HTTP status |
| errorCode | Application error identifier |
| service | Originating service |
| duration | Request processing time |
| traceId | Distributed tracing identifier |

Example structured log:

```json
{
  "timestamp": "2026-12-02T08:00:00Z",
  "level": "error",
  "requestId": "req_8f7a91",
  "method": "POST",
  "path": "/api/orders",
  "statusCode": 500,
  "errorCode": "ORDER_CREATION_FAILED",
  "service": "order-service"
}
```

Avoid logging:

* Passwords.
* Access tokens.
* API secrets.
* Full payment card details.
* Unnecessary personal information.
* Sensitive request or response payloads.

# 🗁 Correlation and Request Identifiers

A request identifier allows a particular API request to be traced through application components.

Example:

```http
X-Request-ID: req_8f7a91
```

The server may return the same identifier:

```http
HTTP/1.1 500 Internal Server Error
X-Request-ID: req_8f7a91
Content-Type: application/json
```

```json
{
  "error": {
    "code": "INTERNAL_SERVER_ERROR",
    "message": "An unexpected error occurred",
    "requestId": "req_8f7a91"
  }
}
```

In distributed applications, a correlation identifier or distributed trace identifier helps connect logs across services.

Identifiers supplied by clients should be validated before being trusted or used in logs.

# 🗁 Security Considerations

Error responses can unintentionally expose sensitive information.

Avoid returning:

```json
{
  "error": "Database connection failed at 192.168.1.20 using admin credentials"
}
```

Prefer:

```json
{
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "The service is temporarily unavailable"
  }
}
```

Important security practices:

* Do not expose stack traces.
* Do not expose database queries.
* Do not expose infrastructure addresses.
* Do not reveal secrets or credentials.
* Avoid leaking user existence information during sensitive authentication flows.
* Validate and sanitize externally supplied error details.
* Protect logs from sensitive information.
* Avoid returning internal exception messages.
* Use consistent authorization failure behavior.

# 🗁 Error Response Consistency

An API should define common error response conventions.

For example:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable explanation",
    "details": [],
    "requestId": "REQUEST_IDENTIFIER"
  }
}
```

Not every field needs to be present in every response.

The important requirements are:

* Stable structure.
* Consistent field meanings.
* Appropriate HTTP status codes.
* Machine-readable error identifiers.
* Safe and useful messages.

# 🗁 Common API Error Handling Anti-Patterns

**Returning 200 for Failures**

Using success status codes for failed operations makes client behavior unreliable.

**Generic Error Messages Everywhere**

Returning only `Something went wrong` prevents consumers from understanding correctable problems.

**Exposing Stack Traces**

Returning internal debugging information creates security risks.

**Inconsistent Error Structures**

Different response shapes across endpoints make client integration more complicated.

**Ignoring Async Exceptions**

Unhandled asynchronous errors can cause failed requests and unstable application behavior.

**Catching and Ignoring Errors**

Silently swallowing exceptions hides problems and creates unpredictable behavior.

**Retrying Every Failure**

Uncontrolled retries can amplify service outages and duplicate operations.

**Leaking Database Errors**

Exposing raw database errors couples consumers to implementation details.

**Logging Sensitive Data**

Recording credentials or private information creates unnecessary security exposure.

# 🗁 API Error Handling Best Practices

1. Use appropriate HTTP status codes.
2. Define a consistent error response structure.
3. Provide stable machine-readable error codes.
4. Keep public messages clear and actionable.
5. Include field-level validation details when useful.
6. Centralize unexpected exception handling.
7. Separate operational errors from programming errors.
8. Preserve internal diagnostic context.
9. Avoid exposing sensitive implementation details.
10. Use request and correlation identifiers.
11. Log errors in structured formats.
12. Define retry behavior carefully.
13. Test both expected and unexpected failures.
14. Document error codes and response formats.
15. Monitor error rates and recurring failure patterns.

# 🗁 Practical Exercises

**Exercise: Design an Error Response Standard**

Create a common error response structure for an e-commerce API.

Include:

* Error code.
* Message.
* Field-level details.
* Request identifier.
* Optional documentation reference.

Define examples for `400`, `401`, `403`, `404`, `409`, `422`, `429`, and `500`.

**Exercise: Implement Global Error Handling**

Create an Express application with:

* A custom application error class.
* A product retrieval endpoint.
* A validation error.
* A not-found error.
* A centralized error middleware.
* Structured error logging.

**Exercise: Test Error Scenarios**

Test the following cases:

| Test | Expected Status |
|---|---:|
| Invalid JSON | 400 |
| Missing credentials | 401 |
| Insufficient permissions | 403 |
| Missing product | 404 |
| Duplicate product | 409 |
| Invalid product data | 422 |
| Excessive request rate | 429 |
| Unexpected server exception | 500 |

**Exercise: Distributed Error Handling**

Design an order workflow that depends on a payment service.

Explain how the order service should respond when:

* The payment service returns an error.
* The payment service times out.
* The payment service is unavailable.
* A payment succeeds but the response is lost.
* The order database becomes unavailable.

Identify which failures can be retried and which require reconciliation or compensation.

# 🗁 Summary

API error handling defines how failures are detected, processed, and communicated to consumers.

A reliable API should provide:

* Correct HTTP status codes.
* Consistent error structures.
* Stable machine-readable codes.
* Useful validation information.
* Centralized exception handling.
* Structured logging.
* Request tracing.
* Secure error messages.
* Carefully designed retry behavior.

Errors are part of the API contract, not merely implementation details. Designing them properly makes APIs easier to integrate, debug, secure, and operate.
