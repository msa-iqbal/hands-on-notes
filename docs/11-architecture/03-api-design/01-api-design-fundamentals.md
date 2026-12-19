# API Design Fundamentals

An Application Programming Interface (API) defines how software systems, applications, or components communicate with one another.

API design is the process of defining the interfaces, operations, data structures, communication rules, and behavioral contracts that allow consumers to interact with a software system.

A well-designed API provides:

* A clear and predictable interface.
* Consistent communication patterns.
* Stable contracts between consumers and providers.
* Secure access to system capabilities.
* Efficient data exchange.
* Compatibility across different platforms and technologies.
* Maintainability and extensibility.

API design focuses on the consumer's experience while establishing clear technical boundaries between software components.

# 🗁 What Is an API?

An API is a defined interface through which one software component exposes functionality or data to another component.

For example, an e-commerce application may expose APIs that allow a frontend application to:

* Retrieve available products.
* Search product catalogs.
* Create customer accounts.
* Submit orders.
* Process payments.
* Retrieve order histories.

The frontend does not need to understand the internal implementation of the backend. It only needs to follow the API contract.

# 🗁 API Provider and Consumer

An API interaction generally involves two parties.

**API Provider**

The provider exposes the API and implements its operations.

Responsibilities include:

* Defining API contracts.
* Processing requests.
* Validating input.
* Enforcing authentication and authorization.
* Executing business logic.
* Returning responses.

**API Consumer**

The consumer uses the API to access the provider's functionality.

Examples include:

* Web applications.
* Mobile applications.
* Desktop applications.
* Other backend services.
* Third-party integrations.
* Automated scripts.

```mermaid
flowchart LR
    C["API Consumer"] -->|"API Request"| A["API Interface"]
    A --> P["API Provider"]
    P --> B["Business Logic"]
    B --> D[("Database")]
    D --> B
    B --> P
    P -->|"API Response"| C
```

# 🗁 API Contract

An API contract describes the rules that consumers and providers agree to follow.

It defines:

* Available operations.
* Request methods.
* Endpoint paths.
* Required and optional parameters.
* Request body structures.
* Response structures.
* Data types and constraints.
* Authentication requirements.
* Error responses.
* Expected behavior.

Example contract:

```http
GET /api/v1/products/101
```

Successful response:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50,
  "currency": "USD",
  "available": true
}
```

The contract establishes what the consumer can expect, regardless of how the provider implements the operation internally.

# 🗁 API Design vs API Implementation

API design and implementation are related but different activities.

| API Design | API Implementation |
|---|---|
| Defines the interface | Implements the interface |
| Establishes request formats | Parses incoming requests |
| Defines response structures | Generates responses |
| Specifies behavior | Executes business logic |
| Defines error contracts | Handles runtime errors |
| Considers consumer experience | Considers internal execution |
| Defines compatibility rules | Maintains compatibility |

For example, deciding that an endpoint should be `POST /api/v1/orders` is a design decision.

Writing the backend controller, validating the order, and storing it in a database are implementation activities.

A strong design should be established before implementation begins.

# 🗁 Core API Terminology

Understanding common API terminology is essential for designing and discussing interfaces.

| Term | Description |
|---|---|
| API | Interface for communication between software components |
| Endpoint | Address through which an API operation is accessed |
| Operation | Specific action supported by an API |
| Request | Message sent by an API consumer |
| Response | Message returned by an API provider |
| Resource | An entity exposed through an API |
| Method | Defines the action associated with an HTTP request |
| Header | Metadata attached to a request or response |
| Parameter | Input supplied to an API operation |
| Payload | Data transmitted in a request or response |
| Schema | Structure and constraints of data |
| Contract | Formal definition of API behavior |
| Serialization | Converting structured data into a transferable representation |
| Deserialization | Reconstructing structured data from its transferred representation |
| Protocol | Rules governing communication between systems |

# 🗁 API Communication Fundamentals

An API defines how a consumer sends information and how a provider processes and responds to that information.

A typical HTTP API communication follows these stages:

1. The consumer identifies an API operation.
2. The consumer constructs a request.
3. The request is transmitted over a network.
4. The provider receives and validates the request.
5. The provider executes the required operation.
6. The provider constructs a response.
7. The consumer receives and processes the response.

```mermaid
sequenceDiagram
    participant Client as API Consumer
    participant API as API Server
    participant Service as Business Service
    participant DB as Database

    Client->>API: HTTP Request
    API->>API: Validate Request
    API->>Service: Execute Operation
    Service->>DB: Query or Update Data
    DB-->>Service: Database Result
    Service-->>API: Operation Result
    API-->>Client: HTTP Response
```

# 🗁 API Styles and Communication Protocols

Different API styles and protocols address different communication requirements.

**REST**

REST is an architectural style commonly used to build web APIs around resources and standardized HTTP operations.

Common characteristics include:

* Resource-oriented interfaces.
* Stateless client-server interactions.
* Standard HTTP methods.
* Representations such as JSON.
* Uniform interface principles.

**GraphQL**

GraphQL provides a query language and runtime that allows clients to request specific data fields.

It is useful when clients need flexible data retrieval across related entities.

**SOAP**

SOAP is a messaging protocol based on structured XML messages.

It is commonly associated with formal service contracts and enterprise integrations.

**gRPC**

gRPC is a high-performance remote procedure call framework that commonly uses Protocol Buffers for serialization and HTTP/2 for transport.

**WebSocket**

WebSocket provides a persistent, bidirectional communication channel between connected clients and servers.

**Webhooks**

Webhooks allow a provider to notify another system when a particular event occurs by sending an HTTP request to a configured destination.

The appropriate style depends on communication requirements, performance expectations, infrastructure, and integration constraints.

# 🗁 HTTP API Fundamentals

HTTP is one of the most widely used protocols for building APIs.

An HTTP request contains several important components:

```http
GET /api/v1/products/101?include=reviews HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer <access-token>
```

The components include:

* Method: `GET`
* Request target: `/api/v1/products/101?include=reviews`
* Protocol version: `HTTP/1.1`
* Host header: `api.example.com`
* Accept header: `application/json`
* Authorization header: Bearer access token

An HTTP response contains a status line, headers, and optionally a response body.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=60

{
  "id": 101,
  "name": "Mechanical Keyboard"
}
```

# 🗁 HTTP Methods

HTTP methods communicate the intended action of a request.

| Method | Typical Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Retrieve a resource | Yes | Yes |
| POST | Create or execute an operation | No | No |
| PUT | Replace a resource | No | Yes |
| PATCH | Partially modify a resource | No | Not inherently |
| DELETE | Remove a resource | No | Yes |
| HEAD | Retrieve response metadata | Yes | Yes |
| OPTIONS | Discover communication options | Yes | Yes |

**Safe methods**

A safe method is intended to retrieve information without requesting a state-changing operation.

`GET`, `HEAD`, and `OPTIONS` are safe methods.

**Idempotent methods**

An operation is idempotent when repeating the same request produces the same intended effect on the server as performing it once.

For example, deleting the same resource multiple times should not result in additional deletions after the resource is gone.

Idempotency does not necessarily mean that every repeated response must be identical.

`GET`, `HEAD`, `OPTIONS`, `PUT`, and `DELETE` are defined as idempotent methods.

`POST` is not inherently idempotent. `PATCH` is not inherently idempotent, although a particular PATCH operation can be designed to be idempotent.

# 🗁 HTTP Status Codes

HTTP status codes communicate the outcome of a request.

They are divided into five classes.

| Class | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Common status codes include:

| Status | Meaning | Typical Usage |
|---|---|---|
| 200 | OK | Successful request |
| 201 | Created | Resource successfully created |
| 202 | Accepted | Request accepted for asynchronous processing |
| 204 | No Content | Successful request without a response body |
| 301 | Moved Permanently | Permanent redirection |
| 304 | Not Modified | Cached representation remains valid |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | Access is not permitted |
| 404 | Not Found | Resource does not exist or is unavailable |
| 405 | Method Not Allowed | HTTP method is unsupported for the target |
| 409 | Conflict | Request conflicts with the current resource state |
| 415 | Unsupported Media Type | Unsupported request representation |
| 422 | Unprocessable Content | Request content cannot be processed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 502 | Bad Gateway | Invalid response from an upstream server |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream response timed out |

Choose status codes consistently and ensure their meaning matches the actual outcome.

# 🗁 Request Components

An API request can contain several types of information.

**Path parameters**

Path parameters identify a particular resource or resource hierarchy.

```http
GET /api/v1/users/25/orders/9001
```

Here:

* `25` identifies the user.
* `9001` identifies the order.

**Query parameters**

Query parameters provide optional inputs that modify how a resource is retrieved or processed.

```http
GET /api/v1/products?category=electronics&sort=price
```

Here:

* `category` filters the products.
* `sort` specifies the ordering.

**Headers**

Headers carry metadata about the request.

```http
Accept: application/json
Content-Type: application/json
Authorization: Bearer <access-token>
```

Common headers include:

| Header | Purpose |
|---|---|
| Accept | Specifies acceptable response media types |
| Content-Type | Identifies the request or response body format |
| Authorization | Supplies authentication credentials |
| Cache-Control | Controls caching behavior |
| If-None-Match | Supports conditional requests using entity tags |
| Idempotency-Key | Application-defined key for deduplicating operations |

**Request body**

The body carries data submitted to the server.

```http
POST /api/v1/products
Content-Type: application/json

{
  "name": "Mechanical Keyboard",
  "price": 85.50,
  "category": "electronics"
}
```

The server should validate the body against the operation's contract before processing it.

# 🗁 Response Components

An HTTP response contains:

* Status code.
* Response headers.
* Optional response body.

Example:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v1/products/102

{
  "id": 102,
  "name": "Mechanical Keyboard",
  "price": 85.50,
  "category": "electronics"
}
```

A well-designed response should communicate the result clearly and expose only the information required by the consumer.

# 🗁 Data Formats and Serialization

APIs exchange structured data using serialization formats.

Common formats include:

| Format | Characteristics |
|---|---|
| JSON | Lightweight, readable, widely supported |
| XML | Structured, extensible markup format |
| Protocol Buffers | Compact binary serialization |
| MessagePack | Compact binary representation of JSON-like data |
| CSV | Tabular text representation |

JSON is commonly used in HTTP APIs because it is readable, language-independent, and supported by most programming environments.

Example JSON:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50,
  "available": true,
  "tags": ["computer", "accessory"]
}
```

**Serialization** converts an application's data into a transferable format.

**Deserialization** converts the received representation into data structures that an application can process.

Both operations should follow the API's documented schema and data-type expectations.

# 🗁 Content Negotiation

Content negotiation allows a client and server to agree on the representation format used for communication.

The client can specify acceptable response formats through the `Accept` header.

```http
GET /api/v1/products/101 HTTP/1.1
Accept: application/json
```

The server identifies the supported representation and responds with an appropriate `Content-Type`.

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

Common media types include:

| Media Type | Description |
|---|---|
| `application/json` | JSON data |
| `application/xml` | XML data |
| `text/plain` | Plain text |
| `text/html` | HTML document |
| `application/octet-stream` | Binary data |
| `multipart/form-data` | Multipart form submission |

If the server cannot produce an acceptable representation, it can return `406 Not Acceptable`.

If the request body uses an unsupported media type, it can return `415 Unsupported Media Type`.

# 🗁 API Contract-First and Code-First Approaches

There are two common approaches to establishing an API contract.

**Contract-first**

The API contract is designed before implementation.

Typical workflow:

1. Identify consumer requirements.
2. Define operations and resources.
3. Specify request and response schemas.
4. Document authentication and errors.
5. Review the contract with stakeholders.
6. Implement the API according to the contract.
7. Validate implementation against the specification.

Benefits:

* Consumer requirements are considered early.
* Frontend and backend teams can work in parallel.
* Contract inconsistencies are identified before implementation.
* Documentation can be generated from the specification.

**Code-first**

The API is implemented first, and its documentation or specification is generated from the implementation.

Typical workflow:

1. Implement API routes and handlers.
2. Define validation and response structures.
3. Generate an API specification.
4. Review and improve the generated documentation.
5. Validate the implementation against the published contract.

Benefits:

* Fits implementation-driven development.
* Can reduce initial specification effort.
* May integrate naturally with existing frameworks.

Both approaches can work. Contract-first is particularly useful when multiple teams or external consumers depend on a stable interface.

# 🗁 API Specifications and OpenAPI

An API specification formally describes an API's interface and behavior.

OpenAPI is a widely used specification format for describing HTTP APIs.

An OpenAPI document can define:

* API metadata.
* Server addresses.
* Endpoint paths.
* HTTP operations.
* Parameters.
* Request bodies.
* Response structures.
* Authentication schemes.
* Reusable schemas.

Example:

```yaml
openapi: 3.1.0

info:
  title: Product API
  version: 1.0.0

servers:
  - url: https://api.example.com

paths:
  /api/v1/products/{id}:
    get:
      summary: Retrieve a product
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer

      responses:
        "200":
          description: Product retrieved successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                  name:
                    type: string
                  price:
                    type: number

        "404":
          description: Product not found
```

OpenAPI specifications can support:

* Interactive API documentation.
* Client SDK generation.
* Server stub generation.
* Contract validation.
* Automated testing.
* API governance.

# 🗁 Authentication and Authorization

Security is a fundamental part of API design.

**Authentication**

Authentication verifies the identity of a user, application, or service.

Common mechanisms include:

* API keys.
* HTTP Basic authentication.
* Bearer tokens.
* OAuth 2.0 access tokens.
* Mutual TLS.

**Authorization**

Authorization determines whether an authenticated identity has permission to perform a particular operation.

For example:

* A customer can retrieve their own orders.
* An administrator can manage all orders.
* A payment service can access payment-related operations.

Authentication answers:

"Who are you?"

Authorization answers:

"What are you allowed to do?"

API design should define security requirements for each operation rather than assuming that every authenticated user can access every resource.

# 🗁 API Security Fundamentals

A secure API should protect data, validate access, and minimize the impact of malicious requests.

Important principles include:

**Use HTTPS**

HTTPS protects data in transit through TLS encryption.

**Validate input**

Validate parameters, headers, and request bodies before processing them.

**Apply least privilege**

Give users and services only the permissions they need.

**Protect sensitive information**

Avoid exposing passwords, private tokens, internal identifiers, or sensitive implementation details in responses.

**Enforce authentication and authorization**

Protect private operations and resources from unauthorized access.

**Limit resource consumption**

Apply appropriate request limits, payload-size limits, and execution constraints.

**Avoid trusting client-side validation**

The server must independently validate every request.

# 🗁 API Validation

Validation ensures that incoming data satisfies the API contract and business constraints.

Validation generally occurs at multiple levels.

**Structural validation**

Checks whether the request follows the expected schema.

Example:

```json
{
  "name": "Mechanical Keyboard",
  "price": 85.50
}
```

**Type validation**

Ensures that values have the expected data types.

For example:

* `name` must be a string.
* `price` must be a number.
* `available` must be a boolean.

**Constraint validation**

Checks conditions such as:

* Required fields.
* Maximum string length.
* Minimum numeric values.
* Valid email formats.
* Allowed enumeration values.

**Business validation**

Checks domain-specific rules.

For example:

* A product cannot be ordered if it is discontinued.
* An order cannot exceed available inventory.
* A payment cannot be processed for an already-cancelled order.

Validation should occur before operations produce unintended state changes.

# 🗁 API Error Handling Fundamentals

API errors should be predictable and useful to consumers.

A consistent error response can include:

* Error type or code.
* Human-readable message.
* Request or correlation identifier.
* Optional field-level validation details.

Example:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "price",
        "message": "Price must be greater than zero."
      }
    ],
    "requestId": "req_abc123"
  }
}
```

Good error responses should:

* Use appropriate HTTP status codes.
* Avoid exposing stack traces.
* Avoid revealing internal infrastructure details.
* Provide actionable information.
* Maintain a consistent structure.

Detailed error-handling conventions are covered in the dedicated error-handling document.

# 🗁 API Reliability Considerations

API design should account for network failures, service interruptions, and repeated requests.

Important considerations include:

**Timeouts**

Clients should not wait indefinitely for a response.

**Retries**

Transient failures may justify retrying a request, subject to the operation's semantics and retry policy.

**Idempotency**

Operations that may be retried should be designed to avoid unintended duplicate effects.

**Rate limiting**

The provider should control excessive request volume to protect service availability.

**Graceful failure**

The API should return meaningful errors when dependencies are unavailable.

**Observability**

Requests should be traceable through logs, metrics, and distributed tracing.

These concerns are explored in greater detail in their respective curriculum sections.

# 🗁 API Documentation and Discoverability

API documentation explains how consumers interact with an API.

Good documentation should cover:

* API purpose and capabilities.
* Base URLs and environments.
* Authentication requirements.
* Available operations.
* Request parameters.
* Request and response examples.
* Status codes and error formats.
* Rate limits.
* Pagination and filtering behavior.
* Versioning and compatibility policies.
* Usage examples.

Interactive documentation can help consumers explore endpoints and execute sample requests.

Documentation should remain synchronized with the actual API contract.

# 🗁 API Testing Fundamentals

API testing verifies that an API behaves according to its contract and business requirements.

Common testing levels include:

**Unit testing**

Tests individual API-related functions or components in isolation.

**Integration testing**

Tests interactions between API components, databases, and external dependencies.

**Contract testing**

Verifies that the provider and consumer agree on request and response expectations.

**End-to-end testing**

Tests complete workflows through the API from the consumer's perspective.

**Security testing**

Checks authentication, authorization, input validation, and access-control behavior.

**Performance testing**

Evaluates response time, throughput, concurrency, and resource consumption.

Example API test:

```javascript
describe("GET /api/v1/products/:id", () => {
  it("should return a product when it exists", async () => {
    const response = await request(app)
      .get("/api/v1/products/101")
      .expect(200);

    expect(response.body).toMatchObject({
      id: 101,
      name: "Mechanical Keyboard"
    });
  });
});
```

API tests should verify both successful and unsuccessful scenarios.

# 🗁 API Compatibility Fundamentals

API compatibility determines whether existing consumers can continue using an API after changes are introduced.

**Backward-compatible changes**

Changes that generally preserve existing consumer behavior include:

* Adding an optional request parameter.
* Adding a new independent endpoint.
* Adding a new optional response field.
* Introducing a new supported operation.

Even these changes should be evaluated against strict clients and generated SDKs.

**Breaking changes**

Changes that can disrupt existing consumers include:

* Removing an endpoint.
* Renaming an existing field.
* Changing a field's data type.
* Making an optional field required.
* Changing authentication requirements.
* Modifying the meaning of an existing operation.

Compatibility should be considered throughout the API lifecycle.

Detailed versioning policies are covered in the API versioning document.

# 🗁 API Design Process

A systematic API design process improves consistency and reduces implementation rework.

```mermaid
flowchart TD
    A["Identify Consumer Requirements"] --> B["Define API Capabilities"]
    B --> C["Choose API Style and Protocol"]
    C --> D["Design Operations and Resources"]
    D --> E["Define Request and Response Schemas"]
    E --> F["Specify Security and Error Behavior"]
    F --> G["Document API Contract"]
    G --> H["Review and Validate Design"]
    H --> I["Implement API"]
    I --> J["Test Against Contract"]
    J --> K["Publish and Monitor API"]
```

**Step 1: Identify requirements**

Understand the consumers, use cases, business goals, and operational constraints.

**Step 2: Define capabilities**

Determine which operations and information the API should expose.

**Step 3: Choose communication style**

Select an appropriate API style and protocol based on the system's needs.

**Step 4: Design operations**

Define the available operations and their expected behavior.

**Step 5: Define data contracts**

Specify request and response structures, data types, and validation rules.

**Step 6: Define security**

Establish authentication, authorization, and data-protection requirements.

**Step 7: Document the contract**

Create an API specification and usage documentation.

**Step 8: Review the design**

Evaluate consistency, usability, security, performance, and compatibility.

**Step 9: Implement and test**

Build the API and verify that its implementation follows the contract.

**Step 10: Publish and monitor**

Make the API available to consumers and monitor its behavior in production.

# 🗁 Practical Example: E-Commerce API

Consider an e-commerce platform that exposes APIs for managing products and orders.

Possible operations include:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/products` | List products |
| GET | `/api/v1/products/{id}` | Retrieve a product |
| POST | `/api/v1/products` | Create a product |
| PUT | `/api/v1/products/{id}` | Replace a product |
| PATCH | `/api/v1/products/{id}` | Partially update a product |
| DELETE | `/api/v1/products/{id}` | Delete a product |
| POST | `/api/v1/orders` | Create an order |
| GET | `/api/v1/orders/{id}` | Retrieve an order |

Example order request:

```http
POST /api/v1/orders
Content-Type: application/json
Authorization: Bearer <access-token>

{
  "customerId": 25,
  "items": [
    {
      "productId": 101,
      "quantity": 2
    },
    {
      "productId": 105,
      "quantity": 1
    }
  ],
  "shippingAddressId": 501
}
```

Example successful response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v1/orders/9001

{
  "id": 9001,
  "customerId": 25,
  "status": "pending",
  "total": 185.00,
  "currency": "USD",
  "items": [
    {
      "productId": 101,
      "quantity": 2
    },
    {
      "productId": 105,
      "quantity": 1
    }
  ]
}
```

The API contract should also specify how the system handles invalid products, insufficient inventory, unauthorized customers, and payment failures.

# 🗁 Common API Design Mistakes

Avoid these common design problems:

| Mistake | Consequence |
|---|---|
| Inconsistent endpoint conventions | Confusing consumer experience |
| Unclear request schemas | Incorrect client integrations |
| Inconsistent response structures | Complicated client-side handling |
| Incorrect status codes | Misleading error interpretation |
| Missing authentication rules | Security vulnerabilities |
| Excessive response data | Unnecessary network and processing overhead |
| Exposing internal implementation details | Tight coupling |
| Missing documentation | Difficult integration |
| Breaking changes without a migration strategy | Consumer failures |
| Inconsistent validation | Unpredictable behavior |
| No request tracing | Difficult production debugging |

# 🗁 API Design Best Practices

Follow these principles when designing APIs:

* Design around consumer requirements.
* Define the contract before implementation when practical.
* Use consistent naming conventions.
* Follow established HTTP semantics.
* Keep request and response schemas predictable.
* Use appropriate HTTP status codes.
* Validate all incoming data.
* Apply authentication and authorization consistently.
* Use HTTPS for network communication.
* Avoid exposing internal implementation details.
* Provide useful and consistent error responses.
* Document all public operations.
* Consider compatibility before changing existing contracts.
* Design operations with retries and failures in mind.
* Test APIs against their published contracts.
* Monitor API performance and reliability.

# 🗁 API Design Review Checklist

Use this checklist when reviewing an API design.

**Interface and contract**

* [ ] API purpose and consumers are clearly defined.
* [ ] Operations are documented.
* [ ] Endpoint conventions are consistent.
* [ ] Request and response schemas are defined.
* [ ] Required and optional fields are identified.

**HTTP behavior**

* [ ] HTTP methods follow their intended semantics.
* [ ] Status codes represent actual outcomes.
* [ ] Headers are used consistently.
* [ ] Content types are documented.

**Security**

* [ ] Authentication requirements are defined.
* [ ] Authorization rules are specified.
* [ ] Sensitive data is protected.
* [ ] Input validation is enforced.
* [ ] HTTPS is required for production communication.

**Reliability**

* [ ] Timeout behavior is considered.
* [ ] Retry behavior is documented.
* [ ] Duplicate operation risks are addressed.
* [ ] Rate limits are considered.
* [ ] Monitoring and request tracing are supported.

**Documentation and compatibility**

* [ ] API specification is available.
* [ ] Request and response examples are provided.
* [ ] Error responses are documented.
* [ ] Compatibility requirements are understood.
* [ ] API tests validate the contract.

# 🗁 Practical Exercises

**Exercise: Design a User API**

Design an API for managing user accounts.

Define:

* User registration.
* User authentication.
* User profile retrieval.
* User profile updates.
* User account deletion.

For each operation, specify:

* HTTP method.
* Endpoint.
* Required parameters.
* Request body.
* Response body.
* Expected status codes.
* Authentication requirements.

**Exercise: Design an API Contract**

Create an OpenAPI specification for a product retrieval endpoint.

Include:

* Endpoint path.
* Path parameter.
* Response schema.
* Successful response.
* Product-not-found response.

**Exercise: Analyze API Behavior**

For each scenario, select an appropriate HTTP status code:

1. A product is retrieved successfully.
2. A new order is created.
3. The supplied access token is invalid.
4. The user does not have permission to access an order.
5. The requested product does not exist.
6. The request exceeds the allowed rate limit.
7. An upstream payment service does not respond in time.

**Exercise: Review an API**

Evaluate an existing public API and identify:

* Its communication style.
* Endpoint conventions.
* Request and response formats.
* Authentication mechanism.
* Error-handling conventions.
* Documentation quality.
* Compatibility considerations.

# 🗁 Summary

API design defines the interface and communication contract between software components.

The fundamental concepts include:

* API providers and consumers.
* API contracts and operations.
* HTTP methods and status codes.
* Request and response components.
* Serialization and content negotiation.
* Contract-first and code-first approaches.
* OpenAPI specifications.
* Authentication and authorization.
* Validation and error handling.
* Reliability and compatibility.
* Documentation and testing.
* API design processes and best practices.

A successful API is not simply an endpoint that returns data. It is a well-defined, secure, predictable, and maintainable interface that enables independent software components to work together.
