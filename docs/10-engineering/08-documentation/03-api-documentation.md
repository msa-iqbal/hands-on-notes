# API Documentation

API documentation describes how developers interact with an application's Application Programming Interfaces (APIs).

It explains available endpoints, operations, parameters, request formats, response structures, authentication requirements, error conditions, and usage examples.

Good API documentation allows developers to integrate with a service without needing to inspect its internal implementation.

API documentation is essential for:

* REST APIs.
* GraphQL APIs.
* SOAP services.
* WebSocket APIs.
* Internal service-to-service APIs.
* Public developer platforms.
* SDKs and reusable libraries.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose and structure of API documentation.
* Document REST API endpoints.
* Describe HTTP methods, parameters, headers, and request bodies.
* Document response structures and status codes.
* Explain authentication and authorization requirements.
* Document errors, pagination, filtering, and rate limits.
* Use OpenAPI and Swagger.
* Understand documentation approaches for GraphQL and WebSocket APIs.
* Maintain accurate API documentation.

# 🗁 What Is API Documentation?

### 🖆 Definition

API documentation is technical reference material that describes how software components communicate through an API.

It provides the information required to understand and use an API correctly.

For an HTTP API, documentation typically describes:

* Base URL.
* Available endpoints.
* HTTP methods.
* Request headers.
* Path parameters.
* Query parameters.
* Request body.
* Response body.
* HTTP status codes.
* Authentication.
* Authorization.
* Error responses.
* Rate limits.
* Pagination.
* Usage examples.

### 🖆 Example

Consider a REST API that retrieves customer information.

```http
GET /api/v1/customers/123
```

A developer needs to know:

* Whether authentication is required.
* What `123` represents.
* Which response fields are returned.
* What happens when the customer does not exist.
* Which HTTP status codes may be returned.

API documentation provides these details.

# 🗁 Why API Documentation Matters

### 🖆 Developer Experience

Clear documentation reduces the time developers spend understanding an API.

Developers can quickly identify the correct endpoint, request structure, and expected response.

### 🖆 Integration

External applications often depend on API documentation to integrate with a service.

Without reliable documentation, integration becomes slower and more error-prone.

### 🖆 Consistency

Documentation establishes consistent expectations about API behavior.

It helps different teams implement compatible clients and services.

### 🖆 Maintainability

Documented contracts make it easier to understand the impact of API changes.

### 🖆 Testing and Validation

API documentation can support automated testing and contract validation.

For example, an OpenAPI specification can be used to validate whether actual responses match the documented schema.

# 🗁 API Documentation Structure

A complete API reference should provide a predictable structure.

### 🖆 API Overview

Describe:

* API purpose.
* Main capabilities.
* Supported versions.
* Base URL.
* Communication protocol.
* Data format.
* Important limitations.

Example:

```markdown
# Customer API

The Customer API provides operations for managing customer records.

Base URL:

https://api.example.com

Protocol: HTTPS

Data format: JSON

Version: v1
```

### 🖆 Authentication

Explain how clients authenticate.

Example:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

Document:

* Authentication mechanism.
* Token acquisition.
* Token expiration.
* Required scopes or permissions.
* Refresh behavior.
* Authentication errors.

Never include real access tokens or private credentials in examples.

### 🖆 Endpoint Reference

Each endpoint should have a dedicated reference containing:

* Endpoint name.
* HTTP method.
* URL path.
* Purpose.
* Authentication requirements.
* Parameters.
* Request body.
* Responses.
* Error conditions.
* Examples.

### 🖆 Common Conventions

Explain shared API behavior once instead of repeating it unnecessarily.

Examples include:

* Date and time formats.
* Pagination conventions.
* Error response structure.
* Authentication headers.
* Request identifiers.
* Rate limits.
* Versioning strategy.

# 🗁 REST API Documentation

### 🖆 What Is REST?

Representational State Transfer (REST) is an architectural style commonly used to design HTTP APIs.

REST APIs expose resources through URLs and use HTTP methods to perform operations.

Common HTTP methods include:

| Method | Typical Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or initiate operations |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |

The exact behavior of each operation should be documented.

### 🖆 Documenting Endpoints

Consider a customer management API.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/customers` | List customers |
| GET | `/api/v1/customers/{id}` | Retrieve a customer |
| POST | `/api/v1/customers` | Create a customer |
| PATCH | `/api/v1/customers/{id}` | Update a customer |
| DELETE | `/api/v1/customers/{id}` | Delete a customer |

Each endpoint should explain its request and response contract.

### 🖆 Endpoint Documentation Example

```markdown
## Retrieve Customer

**Method:** GET

**Endpoint:** `/api/v1/customers/{id}`

**Description:** Retrieves a customer by their unique identifier.

**Authentication:** Bearer token required.

### 🖆 Path Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| id | string | Yes | Customer identifier |

### 🖆 Success Response

**Status:** 200 OK

### 🖆 Error Responses

- 401 Unauthorized
- 404 Not Found
- 500 Internal Server Error
```

# 🗁 HTTP Methods and Semantics

### 🖆 GET

GET retrieves a resource or collection of resources.

Example:

```http
GET /api/v1/customers/123
```

Document whether the endpoint returns a single resource, a collection, or an empty result.

### 🖆 POST

POST submits data to create a resource or initiate an operation.

Example:

```http
POST /api/v1/customers
Content-Type: application/json
```

```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

Document required fields, optional fields, validation rules, and creation behavior.

### 🖆 PUT

PUT generally replaces the target resource representation.

Document whether omitted fields are reset, rejected, or handled according to the API's specific contract.

### 🖆 PATCH

PATCH applies partial updates.

Example:

```http
PATCH /api/v1/customers/123
Content-Type: application/json
```

```json
{
  "name": "John Smith"
}
```

Explain how omitted fields and explicit `null` values are interpreted.

### 🖆 DELETE

DELETE requests removal of a resource.

Document whether deletion is permanent, soft, asynchronous, or subject to additional business rules.

# 🗁 Path Parameters and Query Parameters

### 🖆 Path Parameters

Path parameters identify a specific resource or resource hierarchy.

Example:

```http
GET /api/v1/orders/ORD-1001
```

Here, `ORD-1001` identifies the requested order.

Document the parameter's type, format, and validation rules.

### 🖆 Query Parameters

Query parameters modify how an endpoint retrieves or processes data.

Example:

```http
GET /api/v1/products?category=books&sort=price
```

Possible query parameters:

| Parameter | Type | Required | Description |
|---|---|---|---|
| category | string | No | Filter by category |
| sort | string | No | Sort field |
| page | integer | No | Page number |
| limit | integer | No | Results per page |

### 🖆 Optional and Default Values

Document defaults explicitly.

For example:

* `page`: defaults to `1`.
* `limit`: defaults to `20`.
* `sort`: defaults to `createdAt`.
* `order`: defaults to `desc`.

Also document supported ranges and invalid values.

# 🗁 Request Headers and Request Bodies

### 🖆 Request Headers

Headers communicate metadata about an HTTP request.

Common headers include:

| Header | Purpose |
|---|---|
| Authorization | Authentication credentials |
| Content-Type | Request body media type |
| Accept | Preferred response media type |
| X-Request-ID | Request correlation identifier |
| Idempotency-Key | Identifies a logical operation for deduplication |

Document custom headers and whether they are required.

### 🖆 Request Body

A request body contains data sent to an API.

Example:

```http
POST /api/v1/orders
Content-Type: application/json
```

```json
{
  "customerId": "CUS-100",
  "items": [
    {
      "productId": "PROD-101",
      "quantity": 2
    }
  ],
  "currency": "USD"
}
```

### 🖆 Documenting Request Fields

| Field | Type | Required | Description |
|---|---|---|---|
| customerId | string | Yes | Customer identifier |
| items | array | Yes | Order line items |
| items[].productId | string | Yes | Product identifier |
| items[].quantity | integer | Yes | Requested quantity |
| currency | string | Yes | Currency code |

Also explain:

* Minimum and maximum lengths.
* Numeric ranges.
* Enumerated values.
* Date and time formats.
* Nested object structures.
* Nullability.
* Validation behavior.

# 🗁 Response Documentation

### 🖆 Response Structure

Document the exact response structure, including field types and meanings.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": "CUS-100",
  "name": "John Doe",
  "email": "john@example.com",
  "status": "active",
  "createdAt": "2026-11-20T10:30:00Z"
}
```

### 🖆 Response Field Reference

| Field | Type | Description |
|---|---|---|
| id | string | Unique customer identifier |
| name | string | Customer name |
| email | string | Customer email address |
| status | string | Current customer status |
| createdAt | string | ISO 8601 creation timestamp |

### 🖆 Nullability and Optional Fields

Clarify whether a field:

* Always appears.
* May be omitted.
* May contain `null`.
* Has a default value.

These distinctions matter to strongly typed API clients.

### 🖆 Response Headers

Document meaningful response headers.

Examples:

* `Content-Type`
* `Cache-Control`
* `ETag`
* `Location`
* `Retry-After`
* `X-Request-ID`

# 🗁 HTTP Status Codes

### 🖆 Successful Responses

| Status | Meaning | Typical Use |
|---|---|---|
| 200 | OK | Successful retrieval or operation |
| 201 | Created | Resource created |
| 202 | Accepted | Processing accepted asynchronously |
| 204 | No Content | Successful operation without response body |

### 🖆 Client Errors

| Status | Meaning | Typical Use |
|---|---|---|
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Insufficient permission |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | State conflict |
| 422 | Unprocessable Content | Semantic validation failure |
| 429 | Too Many Requests | Rate limit exceeded |

### 🖆 Server Errors

| Status | Meaning | Typical Use |
|---|---|---|
| 500 | Internal Server Error | Unexpected server failure |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream request timeout |

Document the status codes an endpoint actually returns. Do not list every possible HTTP status code without a reason.

# 🗁 Error Response Documentation

### 🖆 Consistent Error Structure

A consistent error format makes API clients easier to implement.

Example:

```json
{
  "error": {
    "code": "CUSTOMER_NOT_FOUND",
    "message": "The requested customer does not exist.",
    "details": [],
    "requestId": "req-123456"
  }
}
```

### 🖆 Document Error Fields

| Field | Type | Description |
|---|---|---|
| code | string | Machine-readable error code |
| message | string | Human-readable explanation |
| details | array | Additional validation information |
| requestId | string | Identifier for troubleshooting |

### 🖆 Validation Error Example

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
    "requestId": "req-123456"
  }
}
```

### 🖆 Error Documentation Best Practices

* Document stable error codes.
* Explain common causes.
* Describe whether retrying may help.
* Include useful recovery guidance.
* Distinguish authentication errors from authorization errors.
* Avoid exposing internal stack traces or sensitive implementation details.

# 🗁 Authentication and Authorization

### 🖆 Authentication

Authentication establishes the identity of an API client or user.

Common mechanisms include:

* API keys.
* Bearer tokens.
* OAuth 2.0.
* OpenID Connect.
* Mutual TLS.

Document how clients obtain and transmit credentials.

### 🖆 Authorization

Authorization determines which operations an authenticated client may perform.

For example:

| Permission | Allowed Operation |
|---|---|
| `customers:read` | Retrieve customer records |
| `customers:write` | Create or update customer records |
| `customers:delete` | Delete customer records |

Explain required permissions for each protected endpoint.

### 🖆 Token Lifecycle

Document:

* Token expiration.
* Refresh process.
* Revocation.
* Required scopes.
* Invalid token behavior.
* Credential rotation where applicable.

# 🗁 Pagination Documentation

### 🖆 Why Pagination Matters

Large collections should generally be retrieved in manageable portions.

Pagination reduces unnecessary data transfer and can improve application performance.

### 🖆 Offset-Based Pagination

Example:

```http
GET /api/v1/customers?page=2&limit=20
```

Document:

* Page numbering.
* Default page size.
* Maximum page size.
* Behavior when a page is empty.
* Whether total counts are provided.

Example response:

```json
{
  "data": [
    {
      "id": "CUS-101",
      "name": "John Doe"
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

### 🖆 Cursor-Based Pagination

Cursor pagination uses a continuation token instead of a page number.

Example:

```http
GET /api/v1/customers?limit=20&cursor=eyJpZCI6MTAwfQ
```

Example response:

```json
{
  "data": [],
  "pagination": {
    "nextCursor": "eyJpZCI6MTIwfQ",
    "hasMore": true
  }
}
```

Document whether cursors are opaque, how long they remain valid, and how clients continue retrieving results.

# 🗁 Filtering, Sorting, and Searching

### 🖆 Filtering

Filtering restricts results based on resource attributes.

Example:

```http
GET /api/v1/orders?status=completed
```

Document:

* Supported filter fields.
* Accepted operators.
* Multiple-filter behavior.
* Case sensitivity.
* Date range behavior.

### 🖆 Sorting

Example:

```http
GET /api/v1/products?sort=price&order=asc
```

Explain supported sort fields and default ordering.

### 🖆 Searching

Example:

```http
GET /api/v1/customers?search=john
```

Document which fields are searched, matching behavior, and relevant limitations.

# 🗁 Rate Limits and Retry Behavior

### 🖆 Rate Limits

Rate limits restrict how frequently clients can call an API.

Document:

* Request limits.
* Time windows.
* Per-user or per-client restrictions.
* Rate limit response codes.
* Rate limit headers.
* Reset behavior.

Example response headers:

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 250
X-RateLimit-Reset: 1796200000
```

These names are illustrative; document the actual headers your API uses.

### 🖆 Retry Behavior

Explain when clients should retry failed requests.

For example:

* A `429` response may include `Retry-After`.
* A temporary `503` may be retried with backoff.
* A validation error should generally not be retried unchanged.

### 🖆 Idempotency

An idempotent operation can be repeated without changing the intended result beyond its initial successful execution.

For operations that support idempotency keys, document:

* Required header name.
* Key format.
* Key retention period.
* Behavior when the same key is reused.
* Behavior when the same key is submitted with different request data.

# 🗁 API Versioning

### 🖆 Why Versioning Matters

API versioning helps maintain compatibility when an API evolves.

A change that breaks existing clients may require a new API version.

### 🖆 Common Versioning Strategies

**URL versioning**

```http
/api/v1/customers
/api/v2/customers
```

**Header versioning**

```http
Accept: application/vnd.example.v2+json
```

**Query parameter versioning**

```http
/api/customers?version=2
```

Each strategy has different operational and tooling implications.

### 🖆 Documenting Versions

Explain:

* Current supported versions.
* Version-specific behavior.
* Deprecated versions.
* Migration instructions.
* Breaking changes.
* Support and retirement dates.

Do not imply that all versions are supported indefinitely.

# 🗁 OpenAPI Specification

### 🖆 What Is OpenAPI?

OpenAPI is a language-agnostic specification for describing HTTP APIs.

An OpenAPI document defines API operations, parameters, request bodies, responses, schemas, and security requirements.

It can be written in YAML or JSON.

### 🖆 Basic OpenAPI Example

```yaml
openapi: 3.1.0

info:
  title: Customer API
  version: 1.0.0
  description: API for managing customer records.

servers:
  - url: https://api.example.com

paths:
  /api/v1/customers/{id}:
    get:
      summary: Retrieve a customer
      operationId: getCustomerById

      parameters:
        - name: id
          in: path
          required: true
          description: Unique customer identifier.
          schema:
            type: string

      responses:
        "200":
          description: Customer retrieved successfully.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Customer"

        "404":
          description: Customer not found.

components:
  schemas:
    Customer:
      type: object
      required:
        - id
        - name
        - email
      properties:
        id:
          type: string
        name:
          type: string
        email:
          type: string
          format: email
```

### 🖆 Important OpenAPI Sections

| Section | Purpose |
|---|---|
| `openapi` | Specification version |
| `info` | API metadata |
| `servers` | Server URLs |
| `paths` | API endpoints |
| `components` | Reusable definitions |
| `schemas` | Data structures |
| `security` | Security requirements |
| `tags` | Endpoint grouping |

### 🖆 Reusable Schemas

Reusable schemas prevent repeated definitions.

Example:

```yaml
components:
  schemas:
    ErrorResponse:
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

Reference the schema from multiple endpoint responses:

```yaml
responses:
  "400":
    description: Invalid request.
    content:
      application/json:
        schema:
          $ref: "#/components/schemas/ErrorResponse"
```

### 🖆 OpenAPI Best Practices

* Use meaningful operation IDs.
* Define reusable schemas.
* Document authentication.
* Include realistic examples.
* Describe error responses.
* Define parameter constraints.
* Keep the specification synchronized with implementation.
* Validate the specification automatically.

# 🗁 Swagger Tools

### 🖆 Swagger UI

Swagger UI renders an OpenAPI specification as interactive API reference documentation.

It allows developers to:

* Browse endpoints.
* Inspect request parameters.
* Review response schemas.
* View examples.
* Execute API requests when appropriately configured.

### 🖆 Swagger Editor

Swagger Editor provides an environment for writing and validating OpenAPI definitions.

### 🖆 Swagger Codegen and OpenAPI Generator

These tools can generate client SDKs and server scaffolding from API specifications.

Generated code still requires review, testing, and maintenance.

### 🖆 Documentation Workflow

```mermaid
flowchart TD
    A["Design API contract"] --> B["Write OpenAPI specification"]
    B --> C["Validate specification"]
    C --> D["Implement API"]
    D --> E["Run contract tests"]
    E --> F["Generate API documentation"]
    F --> G["Publish documentation"]
    G --> H["Maintain specification with API changes"]
    H --> B
```

# 🗁 GraphQL API Documentation

### 🖆 What Is GraphQL?

GraphQL is a query language and runtime for APIs.

Clients request specific data through a schema that defines available types, queries, mutations, and subscriptions.

### 🖆 Documenting a GraphQL Schema

Example:

```graphql
"""
Represents a customer account.
"""
type Customer {
  id: ID!
  name: String!
  email: String!
}

type Query {
  """
  Retrieves a customer by identifier.
  """
  customer(id: ID!): Customer
}

type Mutation {
  """
  Creates a new customer.
  """
  createCustomer(name: String!, email: String!): Customer!
}
```

### 🖆 What to Document

* Schema types.
* Fields.
* Queries.
* Mutations.
* Subscriptions.
* Arguments.
* Nullability.
* Enums.
* Custom scalars.
* Authorization behavior.
* Error handling.

### 🖆 GraphQL Introspection

GraphQL supports schema introspection, allowing compatible tools to inspect available types and operations.

Introspection can support documentation tools and developer experiences.

However, introspection availability should be configured according to the API's security and deployment requirements.

# 🗁 WebSocket API Documentation

### 🖆 What Is a WebSocket API?

WebSocket enables persistent, bidirectional communication between clients and servers over a connection.

Unlike ordinary HTTP request-response interactions, WebSocket APIs exchange messages over an established connection.

### 🖆 Documenting WebSocket Events

Document:

* Connection URL.
* Authentication requirements.
* Connection lifecycle.
* Event names.
* Message payloads.
* Acknowledgment behavior.
* Error events.
* Reconnection behavior.
* Heartbeat or ping/pong behavior.

### 🖆 Example Message

```json
{
  "event": "order.created",
  "data": {
    "orderId": "ORD-1001",
    "status": "pending"
  }
}
```

### 🖆 Event Reference

| Event | Direction | Description |
|---|---|---|
| `order.created` | Server to client | New order notification |
| `order.updated` | Server to client | Order information changed |
| `order.subscribe` | Client to server | Subscribe to order updates |
| `connection.error` | Server to client | Connection-related error |

Explain message ordering, duplicate delivery, and reconnection behavior when these characteristics matter.

# 🗁 API Examples and Developer Guides

### 🖆 Why Examples Matter

Examples show how to use an API in realistic situations.

A good API reference should include examples that match the documented contract.

### 🖆 cURL Example

```bash
curl -X GET \
  "https://api.example.com/api/v1/customers/123" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Accept: application/json"
```

### 🖆 JavaScript Example

```javascript
const response = await fetch(
  "https://api.example.com/api/v1/customers/123",
  {
    headers: {
      Authorization: `Bearer ${accessToken}`,
      Accept: "application/json"
    }
  }
);

if (!response.ok) {
  throw new Error(`API request failed: ${response.status}`);
}

const customer = await response.json();

console.log(customer);
```

### 🖆 Python Example

```python
import requests

response = requests.get(
    "https://api.example.com/api/v1/customers/123",
    headers={
        "Authorization": f"Bearer {access_token}",
        "Accept": "application/json",
    },
    timeout=10,
)

response.raise_for_status()

customer = response.json()

print(customer)
```

### 🖆 Example Quality Checklist

* Use valid request structures.
* Use realistic but fictional values.
* Include required headers.
* Show expected responses.
* Demonstrate common errors.
* Avoid real credentials.
* Keep examples synchronized with the current API.

# 🗁 API Testing and Documentation Validation

### 🖆 Contract Testing

Contract testing verifies that an API implementation follows its documented interface.

It can validate:

* Endpoint availability.
* Request schema.
* Response schema.
* Status codes.
* Required headers.
* Error structures.

### 🖆 OpenAPI Validation

Automated validation checks whether an OpenAPI document follows the specification.

Example tools include:

* Redocly CLI.
* Spectral.
* Swagger Editor.
* OpenAPI Generator validation.

### 🖆 Documentation Testing

Documentation examples should be checked where possible.

Common techniques include:

* Executing example requests against test environments.
* Validating JSON examples against schemas.
* Testing generated SDKs.
* Checking links automatically.
* Comparing implementation contracts with OpenAPI definitions.

### 🖆 Continuous Integration

A documentation pipeline can validate API specifications whenever code changes.

```mermaid
flowchart TD
    A["Pull request"] --> B["Validate OpenAPI specification"]
    B --> C["Run API contract tests"]
    C --> D["Check examples and schemas"]
    D --> E["Generate documentation"]
    E --> F["Publish after approval"]
    B --> G["Report validation errors"]
    C --> G
    D --> G
```

# 🗁 API Documentation Best Practices

### 🖆 Use a Consistent Structure

Keep endpoint documentation organized in a predictable format.

### 🖆 Document Actual Behavior

Never describe an idealized API that differs from the deployed implementation.

### 🖆 Include Complete Examples

Examples should demonstrate realistic request and response structures.

### 🖆 Explain Error Conditions

Developers need to understand what went wrong and how to recover.

### 🖆 Document Breaking Changes

Clearly identify incompatible changes and migration requirements.

### 🖆 Provide a Sandbox Environment

When possible, provide a test environment where developers can explore the API without affecting production data.

### 🖆 Make Documentation Discoverable

Provide a clear entry point with:

* Getting started guide.
* Authentication guide.
* API reference.
* SDK documentation.
* Examples.
* Changelog.
* Support information.

### 🖆 Keep Documentation Versioned

Documentation should identify which API version it describes.

### 🖆 Automate Validation

Use automated tools to detect invalid specifications, broken references, and outdated examples.

# 🗁 Common API Documentation Mistakes

### 🖆 Missing Authentication Details

An endpoint is documented without explaining how clients authenticate.

**Improvement:** Specify authentication mechanisms and required permissions.

### 🖆 Incomplete Response Schemas

Only one example response is provided without describing field types or nullability.

**Improvement:** Document complete response schemas and optional fields.

### 🖆 Missing Error Responses

Only successful operations are documented.

**Improvement:** Include relevant client and server error responses.

### 🖆 Incorrect Examples

Examples contain fields or formats that the API does not accept.

**Improvement:** Validate examples against the implementation or schema.

### 🖆 Undocumented Pagination

An endpoint returns only the first page, but pagination behavior is not explained.

**Improvement:** Document pagination parameters and continuation behavior.

### 🖆 Unclear Versioning

Developers cannot determine which API version is supported.

**Improvement:** Provide explicit version information and migration guidance.

### 🖆 Documentation Drift

The API changes but the specification remains unchanged.

**Improvement:** Make API documentation updates part of the implementation and review workflow.

# 🗁 Practical Project: Document a Customer REST API

### 🖆 Project Requirements

Create documentation for these endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/customers` | List customers |
| GET | `/api/v1/customers/{id}` | Retrieve a customer |
| POST | `/api/v1/customers` | Create a customer |
| PATCH | `/api/v1/customers/{id}` | Update a customer |
| DELETE | `/api/v1/customers/{id}` | Delete a customer |

### 🖆 Documentation Tasks

1. Write an API overview.
2. Define the base URL.
3. Document authentication.
4. Describe every endpoint.
5. Define request schemas.
6. Define response schemas.
7. Document relevant HTTP status codes.
8. Define a consistent error structure.
9. Add pagination to the list endpoint.
10. Write realistic cURL examples.
11. Create an OpenAPI specification.
12. Validate the specification.
13. Generate interactive documentation.

### 🖆 Suggested Project Structure

```text
customer-api/
├── openapi/
│   └── openapi.yaml
├── docs/
│   ├── index.md
│   ├── authentication.md
│   ├── endpoints.md
│   ├── errors.md
│   ├── pagination.md
│   └── examples.md
└── README.md
```

# 🗁 API Documentation Checklist

### 🖆 API Overview

* [ ] API purpose is clearly explained.
* [ ] Base URL is documented.
* [ ] API version is identified.
* [ ] Supported data formats are described.
* [ ] Authentication is explained.

### 🖆 Endpoint Reference

* [ ] Every endpoint has a description.
* [ ] HTTP methods are documented.
* [ ] Path parameters are documented.
* [ ] Query parameters are documented.
* [ ] Request headers are documented.
* [ ] Request bodies are documented.
* [ ] Response schemas are documented.
* [ ] Relevant status codes are listed.
* [ ] Error responses are explained.

### 🖆 Advanced Behavior

* [ ] Pagination is documented.
* [ ] Filtering and sorting are documented.
* [ ] Rate limits are documented.
* [ ] Retry behavior is explained.
* [ ] Idempotency behavior is documented where supported.
* [ ] Version compatibility is explained.

### 🖆 Quality and Maintenance

* [ ] Examples are valid and realistic.
* [ ] OpenAPI specification is validated.
* [ ] Documentation matches actual implementation.
* [ ] Sensitive credentials are excluded.
* [ ] Documentation changes are reviewed.
* [ ] Documentation generation is automated where appropriate.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is API documentation?
2. What information should an HTTP endpoint reference contain?
3. What is the difference between path parameters and query parameters?
4. Why should response schemas document nullability?
5. What is the difference between authentication and authorization?
6. When should an API return `201 Created`?
7. What is cursor-based pagination?
8. Why are idempotency keys useful?
9. What is OpenAPI?
10. What is the purpose of Swagger UI?
11. How does GraphQL documentation differ from REST documentation?
12. Why should WebSocket APIs document event behavior?
13. What is API contract testing?
14. What is documentation drift?
15. How can CI pipelines improve API documentation quality?

### 🖆 Practical Exercises

**Exercise: Document a GET Endpoint**

Document a customer retrieval endpoint, including authentication, path parameters, response schema, and error responses.

**Exercise: Document a POST Endpoint**

Create a complete request and response reference for an order creation endpoint.

Include field validation rules and relevant status codes.

**Exercise: Create an OpenAPI Specification**

Write an OpenAPI document for at least three customer endpoints.

Define reusable customer and error schemas.

**Exercise: Generate Interactive Documentation**

Use Swagger UI or another compatible tool to render your OpenAPI specification.

Inspect the generated endpoint descriptions and correct missing information.

**Exercise: Validate API Contracts**

Introduce an intentional mismatch between a documented response schema and an implementation response.

Use a contract test or schema validator to identify the discrepancy.

# 🗁 Key Takeaways

* API documentation defines how clients interact with software interfaces.
* Complete endpoint references describe methods, parameters, headers, requests, responses, and errors.
* Authentication, authorization, pagination, rate limits, and versioning are important API concerns.
* OpenAPI provides a machine-readable description of HTTP APIs.
* Swagger tools can generate interactive API reference documentation.
* GraphQL APIs document schemas, queries, mutations, and subscriptions.
* WebSocket APIs document connections, events, messages, and lifecycle behavior.
* Contract testing helps verify that implementations match documented API behavior.
* Automated validation reduces documentation drift.
* API documentation should evolve alongside the API implementation.
