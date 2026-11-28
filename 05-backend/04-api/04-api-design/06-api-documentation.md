# API Documentation

API documentation describes how developers can understand, integrate, and interact with an API.

It explains available endpoints, request formats, response structures, authentication requirements, error handling, and usage conventions.

Good API documentation allows developers to integrate a service without needing to inspect its internal implementation or repeatedly contact its maintainers.

For example, consider an API endpoint:

```http
GET /api/v1/users/{userId}
```

Its documentation should explain:

* What the endpoint does.
* Whether authentication is required.
* What `userId` represents.
* Which request headers are supported.
* What a successful response looks like.
* Which errors can occur.
* Whether the endpoint has rate limits.

API documentation is an essential part of API design, development, testing, maintenance, and adoption.

# 🗁 Why API Documentation Matters

An API may be technically correct but difficult to use if developers cannot understand its behavior.

Well-maintained documentation provides several benefits:

* **Developer experience:** Makes APIs easier to learn and integrate.
* **Consistency:** Establishes common conventions across endpoints.
* **Maintainability:** Helps developers understand existing contracts.
* **Collaboration:** Provides a shared reference for frontend and backend teams.
* **Testing:** Helps QA engineers understand expected request and response behavior.
* **Integration:** Reduces ambiguity for external API consumers.
* **Onboarding:** Helps new developers understand the API quickly.
* **Automation:** Enables tools to generate clients, tests, and interactive API interfaces.

Documentation should be treated as part of the API contract rather than an optional project artifact.

# 🗁 Types of API Documentation

API documentation can exist in several forms.

**Reference Documentation**

Describes individual API operations and their technical specifications.

Typically includes:

* Endpoints.
* HTTP methods.
* Parameters.
* Headers.
* Request bodies.
* Response schemas.
* Status codes.
* Authentication requirements.

**Getting Started Guides**

Help developers make their first successful API request.

Typically includes:

* Account setup.
* API key generation.
* Authentication.
* Base URL.
* First request.
* Example response.

**Tutorials**

Explain how to accomplish a particular task using the API.

Examples:

* Creating an account.
* Processing a payment.
* Uploading a file.
* Sending notifications.
* Integrating a webhook.

**Conceptual Documentation**

Explains architectural concepts and important API behavior.

Examples:

* Authentication model.
* Pagination strategy.
* Rate limiting.
* Idempotency.
* Resource relationships.
* Error handling conventions.

**SDK Documentation**

Explains how to use an API through supported programming language libraries.

Examples:

* JavaScript SDK.
* Python SDK.
* PHP SDK.
* Java SDK.

A complete developer portal often combines all these documentation types.

# 🗁 API Documentation Structure

A well-organized API reference should contain several sections.

```text
API Documentation
|
+-- Overview
|
+-- Getting Started
|
+-- Authentication
|
+-- Base URL
|
+-- API Conventions
|   |
|   +-- HTTP Methods
|   +-- Status Codes
|   +-- Headers
|   +-- Pagination
|   +-- Filtering
|   +-- Sorting
|   +-- Versioning
|
+-- Endpoints
|   |
|   +-- Users
|   +-- Products
|   +-- Orders
|   +-- Payments
|
+-- Error Handling
|
+-- Rate Limiting
|
+-- Webhooks
|
+-- SDKs and Examples
|
+-- Changelog
```

The structure should reflect the API's actual capabilities and the needs of its consumers.

# 🗁 API Overview

The overview introduces the API and explains its purpose.

Example:

```markdown
# Example API

The Example API provides endpoints for managing users,
products, orders, and payments.

It uses REST conventions and JSON request and response
bodies.

All API requests must use HTTPS.

Base URL:

https://api.example.com/v1
```

An overview should answer:

* What does the API provide?
* Who should use it?
* Which architectural style does it follow?
* Which data formats are supported?
* Are there important prerequisites?
* Where can developers find additional resources?

Keep the overview focused. Detailed endpoint behavior belongs in the reference documentation.

# 🗁 Getting Started Guide

A getting started guide helps developers make their first successful API request.

Example:

```markdown
# Getting Started

## Prerequisites

- An Example API account
- An API key
- An HTTP client

## Base URL

https://api.example.com/v1

## Authentication

Include your API key in the Authorization header.

## First Request

GET /users
```

Example request:

```bash
curl https://api.example.com/v1/users \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Example response:

```json
{
  "data": [
    {
      "id": "user-101",
      "name": "Alice"
    }
  ]
}
```

The guide should be tested regularly to ensure its commands and examples still work.

# 🗁 Base URL and Environments

Documentation should clearly identify the API's base URL.

Example:

```text
Production:
https://api.example.com/v1

Staging:
https://staging-api.example.com/v1

Local:
http://localhost:3000/api/v1
```

Explain whether different environments use separate credentials, data, and configuration.

Avoid requiring developers to manually reconstruct URLs from scattered documentation.

A clearly defined base URL makes endpoint examples easier to understand.

# 🗁 Endpoint Documentation

Every endpoint should have a consistent reference format.

Example:

```markdown
## Get User

Retrieves a user by their unique identifier.

### Method

GET

### Endpoint

/api/v1/users/{userId}

### Authentication

Required

### Path Parameters

| Parameter | Type | Required |
|---|---|---|
| userId | string | Yes |

### Responses

- 200 OK
- 401 Unauthorized
- 404 Not Found
```

A complete endpoint reference should explain its behavior, inputs, outputs, and failure conditions.

# 🗁 HTTP Methods

Document which HTTP method each endpoint supports and what the method does.

| Method | Purpose |
| --- | --- |
| GET | Retrieve a resource |
| POST | Create a resource or execute an operation |
| PUT | Create or replace a resource |
| PATCH | Partially modify a resource |
| DELETE | Remove a resource |

Example:

```http
GET /api/v1/users
POST /api/v1/users
GET /api/v1/users/{id}
PUT /api/v1/users/{id}
PATCH /api/v1/users/{id}
DELETE /api/v1/users/{id}
```

The documentation should describe the actual semantics of each operation, including whether it is safe, idempotent, or requires an idempotency key.

# 🗁 Path Parameters

Path parameters identify specific resources or parts of a resource hierarchy.

Example:

```http
GET /api/v1/users/{userId}/orders/{orderId}
```

Documentation:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| userId | string | Yes | Unique user identifier |
| orderId | string | Yes | Unique order identifier |

Example request:

```http
GET /api/v1/users/user-101/orders/order-501
```

Explain expected formats, constraints, and behavior for invalid identifiers.

# 🗁 Query Parameters

Query parameters modify how a collection or resource is retrieved.

Example:

```http
GET /api/v1/products?page=1&limit=20&sort=price
```

Documentation:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| page | integer | No | Page number |
| limit | integer | No | Maximum results |
| sort | string | No | Sorting field |

Also document:

* Default values.
* Minimum and maximum values.
* Allowed sorting fields.
* Supported filters.
* Invalid parameter behavior.

# 🗁 Request Headers

Document headers required or supported by each endpoint.

Example:

```http
Content-Type: application/json
Authorization: Bearer YOUR_ACCESS_TOKEN
Accept: application/json
```

Common headers:

| Header | Purpose |
| --- | --- |
| Authorization | Supplies authentication credentials |
| Content-Type | Describes the request body format |
| Accept | Indicates acceptable response formats |
| Idempotency-Key | Identifies a logical operation for safe retries |
| If-Match | Supplies an entity tag for conditional updates |
| If-None-Match | Supports conditional requests |

Explain whether headers are required, optional, or endpoint-specific.

# 🗁 Request Body Documentation

For endpoints that accept a request body, document its structure.

Example:

```http
POST /api/v1/users
Content-Type: application/json
```

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "age": 25
}
```

Request body documentation:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| name | string | Yes | User's display name |
| email | string | Yes | User's email address |
| age | integer | No | User's age |

Also describe:

* Minimum and maximum lengths.
* Numeric ranges.
* Allowed values.
* Nullable fields.
* Default values.
* Nested objects.
* Array structures.
* Validation behavior.

Example validation rules:

```text
name:
- Required
- String
- Maximum 100 characters

email:
- Required
- Valid email format

age:
- Optional
- Integer
- Minimum 0
```

# 🗁 Response Documentation

Document successful responses with realistic examples.

Example:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v1/users/user-101
```

```json
{
  "data": {
    "id": "user-101",
    "name": "Alice",
    "email": "alice@example.com",
    "createdAt": "2026-11-22T10:00:00Z"
  }
}
```

Explain:

* Response status code.
* Response headers.
* Response body.
* Field types.
* Optional fields.
* Nullable values.
* Nested objects.
* Resource identifiers.
* Timestamp formats.

Do not include fields in examples that the API does not actually return.

# 🗁 HTTP Status Codes

Document the status codes that each endpoint may return.

| Status Code | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 412 | Precondition Failed |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Not every endpoint uses every status code.

Document the actual behavior, including conditions that cause each response.

# 🗁 Error Response Documentation

A consistent error format makes API failures easier to understand and handle.

Example:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "email",
        "message": "A valid email address is required."
      }
    ],
    "requestId": "req-abc123"
  }
}
```

Explain:

* Error code.
* Human-readable message.
* Field-level validation details.
* Request or correlation identifier.
* Retryability where relevant.
* Whether the response exposes additional metadata.

Document whether clients should retry the request or correct the input.

Never expose stack traces, internal database errors, or sensitive implementation details in public error responses.

# 🗁 Authentication Documentation

Explain how API consumers authenticate.

For bearer token authentication:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Example request:

```bash
curl https://api.example.com/v1/users \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Document:

* Supported authentication methods.
* How credentials are obtained.
* Required headers.
* Token expiration.
* Refresh behavior.
* Required permissions or scopes.
* Authentication failure responses.
* Credential rotation procedures.

For example:

```text
401 Unauthorized:
Authentication credentials are missing, invalid,
or expired.

403 Forbidden:
The authenticated client does not have permission
to perform the requested operation.
```

Never include real access tokens, API secrets, or passwords in documentation examples.

# 🗁 Pagination Documentation

Collection endpoints should explain their pagination behavior.

Example:

```http
GET /api/v1/products?page=2&limit=20
```

Example response:

```json
{
  "data": [
    {
      "id": "product-101",
      "name": "Keyboard"
    }
  ],
  "pagination": {
    "page": 2,
    "limit": 20,
    "totalItems": 100,
    "totalPages": 5
  }
}
```

Document:

* Pagination strategy.
* Default page size.
* Maximum page size.
* Cursor behavior, if applicable.
* Next-page information.
* Previous-page information.
* Ordering guarantees.
* Behavior when no results exist.

For cursor-based pagination, explain how clients obtain and reuse cursors.

# 🗁 Filtering and Sorting Documentation

Explain which fields can be filtered and sorted.

Example:

```http
GET /api/v1/products?category=electronics&sort=price&order=asc
```

Documentation:

| Parameter | Example | Description |
| --- | --- | --- |
| category | electronics | Filters by category |
| sort | price | Sorting field |
| order | asc | Sorting direction |

Document supported values and invalid combinations.

Avoid implying that arbitrary database fields can be queried unless the API explicitly supports them.

# 🗁 Rate Limiting Documentation

Explain the API's request limits.

Example:

```text
Standard Plan:
100 requests per minute.

Premium Plan:
1000 requests per minute.
```

Document:

* Applicable request limits.
* Time windows.
* Whether limits apply per user, API key, tenant, or IP address.
* Relevant response headers.
* Behavior when the limit is exceeded.
* Retry guidance.
* Whether different endpoints have different limits.

Example response:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

The documentation should help developers design clients that respect API usage policies.

# 🗁 Idempotency Documentation

If an API supports idempotency keys, explain how clients should use them.

Example:

```http
POST /api/v1/payments
Idempotency-Key: 6f3d2b90-4a81-4f53-9b72-1d50e8f4c123
```

Document:

* Which endpoints support idempotency.
* How keys are generated.
* Whether keys are scoped to users or operations.
* How long keys are retained.
* What happens when the same key is reused with different data.
* How concurrent duplicate requests are handled.
* Whether original responses are replayed.

Explain that retries of the same logical operation must reuse the original key.

# 🗁 Webhook Documentation

If the API supports webhooks, explain how consumers register endpoints and receive events.

Example event:

```json
{
  "id": "event-101",
  "type": "payment.completed",
  "createdAt": "2026-11-22T10:00:00Z",
  "data": {
    "paymentId": "payment-101",
    "amount": 100
  }
}
```

Document:

* Available event types.
* Webhook registration.
* Payload structure.
* Signature verification.
* Delivery attempts.
* Retry behavior.
* Event ordering guarantees.
* Duplicate event handling.
* Timeout requirements.

Webhook consumers should verify signatures and process events idempotently.

# 🗁 Code Examples

Code examples help developers understand how to integrate with the API.

Common example languages include:

* cURL.
* JavaScript.
* TypeScript.
* Python.
* PHP.
* Java.
* Go.

Example using JavaScript:

```javascript
const response = await fetch(
  "https://api.example.com/v1/users",
  {
    method: "GET",
    headers: {
      Authorization: `Bearer ${accessToken}`,
      Accept: "application/json",
    },
  }
);

if (!response.ok) {
  throw new Error(
    `API request failed: ${response.status}`
  );
}

const result = await response.json();

console.log(result.data);
```

Examples should demonstrate realistic usage and include relevant error handling.

Avoid examples that omit required authentication or important request headers.

# 🗁 OpenAPI Specification

OpenAPI is a standard, language-independent specification for describing HTTP APIs.

It provides a structured format for defining:

* API information.
* Servers.
* Paths.
* HTTP operations.
* Parameters.
* Request bodies.
* Responses.
* Schemas.
* Security schemes.
* Reusable components.

OpenAPI documents can be written in YAML or JSON.

Example:

```yaml
openapi: 3.1.0

info:
  title: Example API
  version: 1.0.0
  description: API for managing users.

servers:
  - url: https://api.example.com/v1

paths:
  /users:
    get:
      summary: List users
      operationId: listUsers

      responses:
        "200":
          description: Users retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: "#/components/schemas/User"

components:
  schemas:
    User:
      type: object
      required:
        - id
        - name

      properties:
        id:
          type: string
          example: user-101

        name:
          type: string
          example: Alice
```

This specification describes a simple user-listing endpoint.

It can serve as a machine-readable API contract.

# 🗁 OpenAPI Components

OpenAPI supports reusable components.

Common component categories include:

| Component | Purpose |
| --- | --- |
| schemas | Reusable data models |
| parameters | Reusable parameters |
| responses | Reusable response definitions |
| requestBodies | Reusable request body definitions |
| headers | Reusable headers |
| securitySchemes | Authentication definitions |
| examples | Reusable examples |
| links | Related operation descriptions |
| callbacks | Callback definitions |

Example reusable schema:

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      required:
        - error

      properties:
        error:
          type: object
          required:
            - code
            - message

          properties:
            code:
              type: string

            message:
              type: string
```

An endpoint can reference it:

```yaml
responses:
  "400":
    description: Invalid request
    content:
      application/json:
        schema:
          $ref: "#/components/schemas/ErrorResponse"
```

Reusable components reduce duplication and improve consistency.

# 🗁 OpenAPI Security Schemes

OpenAPI can describe authentication requirements.

Example bearer authentication:

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []
```

This declares a bearer authentication scheme and applies it globally.

Individual operations can override or remove inherited security requirements when necessary.

For example, a public endpoint can explicitly disable authentication:

```yaml
paths:
  /health:
    get:
      security: []
      responses:
        "200":
          description: Service is healthy
```

The specification describes the authentication contract; it does not implement authentication.

# 🗁 Swagger and OpenAPI

OpenAPI is the specification.

Swagger refers to a collection of tools associated with working with OpenAPI documents.

Common tools include:

* Swagger UI.
* Swagger Editor.
* Swagger Codegen.
* OpenAPI Generator.

Swagger UI provides an interactive interface for browsing API operations and trying requests.

<text></text>

Example workflow:

```text
OpenAPI Specification
        |
        v
   Swagger UI
        |
        v
 API Documentation
        |
        v
 Interactive API Testing
```

Swagger UI can help developers explore endpoints without manually constructing every request.

# 🗁 Generating Documentation from Code

Some frameworks can generate OpenAPI documentation directly from application code.

This approach can reduce duplication between implementation and documentation.

For example, NestJS provides Swagger integration through `@nestjs/swagger`.

Install the package:

```bash
npm install @nestjs/swagger
```

Configure Swagger in the application bootstrap:

```typescript
import { NestFactory } from "@nestjs/core";
import {
  DocumentBuilder,
  SwaggerModule,
} from "@nestjs/swagger";

import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const config = new DocumentBuilder()
    .setTitle("Example API")
    .setDescription("API documentation")
    .setVersion("1.0")
    .addBearerAuth()
    .build();

  const document = SwaggerModule.createDocument(
    app,
    config
  );

  SwaggerModule.setup("docs", app, document);

  await app.listen(3000);
}

bootstrap();
```

The documentation interface becomes available at:

```text
http://localhost:3000/docs
```

Decorators can provide additional metadata for operations, parameters, request bodies, and response schemas.

Generated documentation still requires review because automatic generation cannot reliably explain every business rule or operational behavior.

# 🗁 Documentation-First vs Code-First

There are two common approaches to API documentation.

**Documentation-First**

The API contract is designed and documented before implementation.

Typical workflow:

```text
Requirements
     |
     v
API Design
     |
     v
OpenAPI Specification
     |
     v
Implementation
     |
     v
Contract Validation
```

Benefits:

* Encourages API design before coding.
* Makes frontend and backend collaboration easier.
* Establishes a shared contract.
* Helps identify inconsistencies early.
* Supports mock servers and generated clients.

**Code-First**

The API is implemented first, and documentation is generated from application code.

Typical workflow:

```text
Requirements
     |
     v
Implementation
     |
     v
Code Annotations
     |
     v
Generated Documentation
     |
     v
Review and Validation
```

Benefits:

* Reduces repetitive documentation work.
* Can keep schemas close to implementation.
* Fits decorator-based and schema-driven frameworks.
* Makes it easier to generate endpoint references.

Neither approach is universally superior.

Documentation-first is particularly useful when multiple teams need to agree on an API contract before implementation.

Code-first can be effective when implementation metadata accurately describes the API.

A hybrid approach is also common.

# 🗁 API Contract Validation

Documentation should accurately represent the behavior of the running API.

A mismatch between documentation and implementation can cause integration failures.

Contract validation helps detect these problems.

For example:

```text
OpenAPI Contract
       |
       v
Contract Validation
       |
       v
Running API
       |
       v
Compare Requests and Responses
```

Validation can include:

* Checking response schemas.
* Verifying required parameters.
* Validating status codes.
* Testing authentication requirements.
* Checking error response formats.
* Detecting undocumented endpoints.
* Detecting undocumented response fields.

Contract testing tools can verify whether an implementation conforms to its published contract.

# 🗁 API Documentation Testing

Documentation examples should be tested rather than assumed to work.

Useful practices include:

**Example Request Testing**

Run documented cURL commands against a test environment.

**Schema Validation**

Validate actual responses against OpenAPI schemas.

**Link Checking**

Verify that documentation links point to existing resources.

**Authentication Testing**

Ensure authentication examples match the actual implementation.

**Version Testing**

Verify that examples use supported API versions.

**Code Example Testing**

Execute example programs in automated tests where practical.

**Continuous Integration**

Validate API specifications during CI pipelines.

A documentation change should be reviewed with the same care as an API implementation change.

# 🗁 API Changelog

A changelog communicates API changes to consumers.

Example:

```markdown
# API Changelog

## Version 1.2.0

### Added
- Added product filtering by category.
- Added cursor-based pagination.

### Changed
- Improved error response details.

### Fixed
- Corrected sorting behavior for product prices.

## Version 1.1.0

### Added
- Added payment status endpoint.
```

Document important changes such as:

* New endpoints.
* Removed endpoints.
* New fields.
* Changed validation rules.
* Changed authentication requirements.
* Modified response structures.
* Deprecated functionality.
* Breaking changes.
* Bug fixes.

A changelog helps consumers understand what changed and whether they need to update their integrations.

# 🗁 Deprecation Documentation

An API may need to replace an existing endpoint without immediately removing it.

Deprecation documentation should explain:

* Which endpoint or field is deprecated.
* Why it is deprecated.
* Which replacement should be used.
* When the old behavior will be removed.
* Whether a migration guide is available.

Example:

```http
Deprecation: true
Sunset: Thu, 31 Dec 2026 23:59:59 GMT
Link: <https://docs.example.com/migrations/users-v2>; rel="deprecation"
```

These headers communicate deprecation and a planned sunset date.

The exact migration timeline should be part of the API's published policy.

Avoid removing documented functionality without providing an appropriate migration path.

# 🗁 Documentation Security

API documentation must be useful without exposing sensitive information.

Follow these practices:

* Never publish real API secrets.
* Use placeholder credentials.
* Avoid exposing internal infrastructure addresses.
* Do not include production personal data.
* Document authentication requirements accurately.
* Explain permission and scope requirements.
* Avoid exposing internal stack traces.
* Restrict private API documentation when necessary.
* Ensure interactive API explorers do not expose sensitive credentials.
* Keep public and internal API references separate when appropriate.

Example placeholder:

```bash
curl https://api.example.com/v1/users \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

Never paste a real production token into a public documentation example.

# 🗁 Documentation Organization Best Practices

A good documentation system should be easy to navigate.

Recommended practices:

* Organize endpoints by resource or business domain.
* Use consistent naming conventions.
* Provide a clear navigation structure.
* Keep examples close to the relevant endpoint.
* Use reusable schemas and common responses.
* Explain complex concepts separately.
* Provide a search feature for large API references.
* Include version information.
* Clearly identify deprecated features.
* Link related endpoints and tutorials.
* Keep terminology consistent.
* Make code examples easy to copy.

For large APIs, group documentation by domain instead of presenting every endpoint in one long page.

# 🗁 Common API Documentation Mistakes

**Incomplete Endpoint Descriptions**

Documenting only the URL and HTTP method leaves important behavior unclear.

**Missing Error Responses**

Consumers need to know how the API behaves when requests fail.

**Outdated Examples**

Examples that no longer match the implementation create integration problems.

**Missing Authentication Details**

Developers may not understand how to obtain or supply credentials.

**Unclear Parameter Constraints**

Missing validation rules lead to avoidable client errors.

**Inconsistent Naming**

Using different names for the same concept makes documentation harder to understand.

**Undocumented Rate Limits**

Clients may unintentionally exceed usage limits.

**Missing Pagination Details**

Consumers may retrieve incomplete collections or implement pagination incorrectly.

**Publishing Internal Details**

Exposing internal infrastructure or sensitive information creates unnecessary security risks.

**Treating Generated Documentation as Complete**

Generated schemas describe structures but may omit business rules, workflows, and important edge cases.

**No Changelog**

API consumers cannot easily determine what has changed between releases.

# 🗁 Practical Exercises

**Exercise: Document a REST API**

Create reference documentation for user creation, retrieval, updating, and deletion endpoints.

**Exercise: Write a Getting Started Guide**

Explain how a new developer can authenticate and make their first API request.

**Exercise: Document Request and Response Schemas**

Define field types, validation rules, status codes, and error responses.

**Exercise: Create an OpenAPI Specification**

Describe a complete user-management API using OpenAPI YAML.

**Exercise: Add Authentication**

Document bearer authentication and define the corresponding OpenAPI security scheme.

**Exercise: Generate Swagger Documentation**

Generate interactive API documentation from an Express or NestJS application.

**Exercise: Validate API Contracts**

Compare actual API responses against documented schemas.

**Exercise: Document Pagination and Filtering**

Create clear examples for both offset-based and cursor-based pagination.

**Exercise: Write a Changelog**

Document added, changed, deprecated, and removed API functionality.

**Exercise: Automate Documentation Checks**

Add OpenAPI validation and example testing to a CI pipeline.

# 🗁 Key Takeaways

* API documentation explains how developers interact with an API.
* Good documentation improves developer experience, collaboration, integration, and maintainability.
* Reference documentation describes endpoints, parameters, headers, requests, responses, and errors.
* Getting started guides help developers make their first successful request.
* Authentication, pagination, rate limiting, and idempotency should be documented clearly.
* OpenAPI provides a machine-readable standard for describing HTTP APIs.
* Swagger tools help create and explore interactive API documentation.
* Documentation can follow documentation-first, code-first, or hybrid workflows.
* Generated documentation still requires manual review.
* Contract validation helps keep documentation consistent with implementation.
* Code examples should be tested.
* Changelogs and deprecation policies help API consumers manage changes.
* Documentation must not expose secrets or sensitive implementation details.
* API documentation should evolve alongside the API itself.
