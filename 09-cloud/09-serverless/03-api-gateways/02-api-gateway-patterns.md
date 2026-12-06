# API Gateway Patterns

API gateway patterns describe common architectural approaches for managing API traffic between clients and backend services.

In serverless architectures, an API gateway can coordinate multiple functions, expose unified endpoints, enforce security policies, transform requests, and manage communication between independently deployed services.

Choosing the right pattern helps improve scalability, maintainability, security, and performance.

# 🗁 Learning Objectives

By completing this topic, you will understand:

* Common API gateway architectural patterns.
* Single gateway and multiple gateway architectures.
* Backend-for-Frontend (BFF).
* Function-per-route and service-based routing.
* Request aggregation and response composition.
* API composition and orchestration.
* Gateway authentication and authorization patterns.
* Versioning and backward compatibility.
* Resilience, caching, and traffic management.
* How to select appropriate gateway patterns.

# 🗁 Single API Gateway Pattern

The single API gateway pattern uses one centralized gateway as the entry point for multiple backend services.

All clients send requests through the same gateway, which routes each request to the appropriate backend.

```mermaid id="j81x0n"
flowchart TD
    A["Web Client"] --> G["API Gateway"]
    B["Mobile Client"] --> G
    C["External Client"] --> G

    G --> D["User Function"]
    G --> E["Product Function"]
    G --> F["Order Function"]

    D --> DB["Database"]
    E --> DB
    F --> DB
```

**Advantages**

* Centralized API management.
* Consistent authentication policies.
* Simplified client integration.
* Shared monitoring and logging.
* Easier enforcement of common traffic policies.

**Limitations**

* Gateway configuration can become complex.
* Different client requirements may conflict.
* A poorly managed shared gateway can become an operational bottleneck.
* Changes to shared configuration can affect multiple APIs.

**Suitable Use Cases**

* Small and medium-sized applications.
* Applications with a shared API model.
* Systems requiring centralized API governance.

# 🗁 Multiple API Gateways Pattern

The multiple API gateways pattern uses separate gateways for different application domains, teams, environments, or client groups.

For example, an organization may have separate gateways for public APIs, internal APIs, and administrative APIs.

```mermaid id="8k2j6b"
flowchart TD
    A["Clients"] --> B["Public API Gateway"]
    A --> C["Internal API Gateway"]
    A --> D["Admin API Gateway"]

    B --> E["Public Services"]
    C --> F["Internal Services"]
    D --> G["Administrative Services"]
```

**Advantages**

* Independent API policies.
* Better separation of responsibilities.
* Different scaling and access configurations.
* Reduced configuration coupling.
* Easier ownership across teams.

**Limitations**

* More gateways to configure and maintain.
* Potential duplication of security policies.
* Increased operational complexity.
* More endpoints and infrastructure components.

**Suitable Use Cases**

* Large distributed systems.
* Multi-team organizations.
* Applications with distinct public and private API requirements.

# 🗁 Backend-for-Frontend Pattern

The **Backend-for-Frontend (BFF)** pattern provides a dedicated backend API layer for each type of client.

Different clients often have different data requirements.

For example:

* A web application may need detailed product information.
* A mobile application may need a smaller response to reduce network usage.
* An administrative application may need additional operational data.

Instead of forcing every client to consume the same backend API, each client receives a tailored interface.

```mermaid id="r9e0pk"
flowchart TD
    A["Web Application"] --> B["Web BFF"]
    C["Mobile Application"] --> D["Mobile BFF"]
    E["Admin Application"] --> F["Admin BFF"]

    B --> G["Shared Backend Services"]
    D --> G
    F --> G

    G --> H["Database"]
```

**Advantages**

* Client-specific response formats.
* Reduced unnecessary data transfer.
* Independent client API evolution.
* Better separation of presentation-specific logic.

**Limitations**

* Additional backend components.
* Possible duplication of business logic.
* More services to monitor and maintain.

**Important Design Principle**

Keep business rules in shared domain services rather than duplicating them across BFF implementations.

# 🗁 Function-per-Route Pattern

In this pattern, each API route is connected to a dedicated serverless function.

For example:

| API Route | Function |
|---|---|
| `GET /users` | `listUsers` |
| `GET /users/{id}` | `getUser` |
| `POST /users` | `createUser` |
| `PATCH /users/{id}` | `updateUser` |
| `DELETE /users/{id}` | `deleteUser` |

```mermaid id="r6v3jv"
flowchart TD
    A["API Gateway"] --> B["GET /users"]
    A --> C["GET /users/{id}"]
    A --> D["POST /users"]
    A --> E["PATCH /users/{id}"]
    A --> F["DELETE /users/{id}"]

    B --> G["listUsers Function"]
    C --> H["getUser Function"]
    D --> I["createUser Function"]
    E --> J["updateUser Function"]
    F --> K["deleteUser Function"]
```

**Advantages**

* Independent function deployment.
* Clear separation of operations.
* Route-specific permissions.
* Smaller application components.
* Independent scaling where supported.

**Limitations**

* More functions to manage.
* Potential dependency duplication.
* More deployment and monitoring resources.
* Shared business logic requires deliberate organization.

This pattern works well when operations have different scaling, permission, or execution requirements.

# 🗁 Service-Based Routing Pattern

Service-based routing groups related API operations around backend services or business domains.

For example, a product service may handle all product-related routes instead of deploying a separate function for every operation.

```mermaid id="m0p9uv"
flowchart TD
    A["API Gateway"] --> B["User Routes"]
    A --> C["Product Routes"]
    A --> D["Order Routes"]

    B --> E["User Service"]
    C --> F["Product Service"]
    D --> G["Order Service"]

    E --> H["User Database"]
    F --> I["Product Database"]
    G --> J["Order Database"]
```

A service may contain one function or several functions, depending on the application architecture.

**Advantages**

* Clear business-domain boundaries.
* Easier grouping of related operations.
* Shared domain-level logic.
* Useful for independently managed services.

**Limitations**

* Larger service components can become difficult to maintain.
* Different operations may have different resource requirements.
* Poor boundaries can create tightly coupled services.

# 🗁 Request Aggregation Pattern

Request aggregation combines information from multiple backend services into a single response.

Without aggregation, a client may need to send several requests to retrieve related information.

For example, a dashboard may require:

* User information.
* Recent orders.
* Account balance.
* Notification count.

An aggregation layer collects these results and returns a unified response.

```mermaid id="w8e9uq"
flowchart TD
    A["Client Request"] --> B["API Gateway"]
    B --> C["Aggregation Function"]

    C --> D["User Service"]
    C --> E["Order Service"]
    C --> F["Account Service"]
    C --> G["Notification Service"]

    D --> H["Aggregate Results"]
    E --> H
    F --> H
    G --> H

    H --> I["Unified API Response"]
    I --> A
```

**Advantages**

* Reduces client-side API calls.
* Simplifies client application logic.
* Centralizes response composition.
* Can improve perceived application performance.

**Limitations**

* The aggregation layer becomes more complex.
* Multiple backend dependencies affect response latency.
* Partial backend failures require explicit handling.
* Large responses can consume more resources.

**Design Considerations**

* Use parallel requests when dependencies allow.
* Apply timeouts to individual backend calls.
* Define behavior for partial failures.
* Avoid aggregating unnecessary data.
* Consider caching frequently requested information.

# 🗁 API Composition Pattern

API composition combines information from multiple services to produce a response representing a larger business operation.

It is closely related to request aggregation, but often emphasizes combining domain data and coordinating application-level response construction.

For example, an order summary may require:

* Order details from the order service.
* Product information from the catalog service.
* Customer information from the user service.

```mermaid id="w8d2jq"
flowchart TD
    A["Order Summary Request"] --> B["Composition Layer"]
    B --> C["Order Service"]
    B --> D["Product Service"]
    B --> E["Customer Service"]

    C --> F["Compose Order Summary"]
    D --> F
    E --> F

    F --> G["Combined Response"]
```

This pattern is useful when clients need a unified view of information distributed across multiple services.

It should not be confused with a distributed transaction. Combining responses does not automatically make underlying operations atomic.

# 🗁 Request Orchestration Pattern

Request orchestration coordinates a sequence of backend operations to complete a business process.

For example, creating an order may require:

1. Validating customer information.
2. Checking product availability.
3. Reserving inventory.
4. Processing payment.
5. Creating the order.
6. Publishing an order confirmation event.

```mermaid id="c7f7tk"
flowchart TD
    A["Create Order Request"] --> B["Validate Customer"]
    B --> C["Check Inventory"]
    C --> D{"Available?"}
    D -->|No| E["Return Out-of-Stock Error"]
    D -->|Yes| F["Reserve Inventory"]
    F --> G["Process Payment"]
    G --> H{"Payment Successful?"}
    H -->|No| I["Release Inventory"]
    H -->|Yes| J["Create Order"]
    J --> K["Publish Confirmation"]
    K --> L["Return Order Result"]
```

An API gateway can route requests to an orchestration component, but complex long-running workflows are generally better handled by dedicated workflow orchestration services.

Examples include AWS Step Functions, Azure Durable Functions, and Google Cloud Workflows.

# 🗁 Authentication Gateway Pattern

In this pattern, the gateway performs authentication checks before forwarding requests to backend services.

The gateway may validate:

* API keys.
* JWTs.
* OAuth access tokens.
* Client certificates.
* Identity-provider responses.

```mermaid id="a7w5md"
flowchart TD
    A["API Request"] --> B["API Gateway"]
    B --> C["Authentication Layer"]
    C --> D{"Credentials Valid?"}
    D -->|No| E["Reject Request"]
    D -->|Yes| F["Authorization Policy"]
    F --> G{"Permission Granted?"}
    G -->|No| H["Return Forbidden"]
    G -->|Yes| I["Backend Service"]
```

**Advantages**

* Centralized authentication policies.
* Consistent access enforcement.
* Reduced repeated authentication logic.
* Easier integration with identity providers.

**Important Consideration**

Backend services should still enforce resource-level authorization where necessary. A gateway cannot always determine whether a user may access a specific record or perform a sensitive business operation.

# 🗁 API Versioning Pattern

API versioning allows an API to evolve without immediately breaking existing clients.

Common versioning approaches include:

**URI Versioning**

```text
/api/v1/users
/api/v2/users
```

**Header Versioning**

```http
Accept: application/vnd.example.v2+json
```

**Query Parameter Versioning**

```text
/api/users?version=2
```

A gateway can route different API versions to different backend implementations.

```mermaid id="k1xw4g"
flowchart TD
    A["API Request"] --> B["API Gateway"]
    B --> C{"API Version"}
    C -->|v1| D["Legacy Backend"]
    C -->|v2| E["Updated Backend"]
    D --> F["Response"]
    E --> F
```

**Best Practices**

* Maintain backward compatibility when possible.
* Document breaking changes.
* Provide a migration period.
* Monitor older API versions.
* Communicate deprecation timelines.
* Remove obsolete versions only after a planned transition.

# 🗁 Caching Pattern

The gateway caching pattern stores eligible API responses for reuse.

A subsequent request with a matching cache key can receive the cached response without invoking the backend.

```mermaid id="m2c4rw"
flowchart TD
    A["Client Request"] --> B["API Gateway"]
    B --> C["Check Cache"]
    C --> D{"Cache Hit?"}
    D -->|Yes| E["Return Cached Response"]
    D -->|No| F["Invoke Backend"]
    F --> G["Receive Backend Response"]
    G --> H["Store Eligible Response"]
    H --> I["Return Response"]
```

Caching is especially useful for read-heavy APIs with data that does not change frequently.

Consider cache invalidation, expiration, authorization context, and data freshness before enabling caching.

# 🗁 Resilience and Timeout Pattern

API gateways should protect backend services from excessive or prolonged requests.

Useful resilience controls include:

* Request timeouts.
* Backend integration timeouts.
* Rate limits.
* Concurrency controls.
* Circuit breakers where supported.
* Retry policies where safe.
* Load shedding.

A circuit breaker prevents repeated calls to a failing backend for a configured period.

```mermaid id="p0s9kt"
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure Threshold Reached
    Open --> HalfOpen: Recovery Interval
    HalfOpen --> Closed: Test Request Succeeds
    HalfOpen --> Open: Test Request Fails
```

Not every API gateway implements a full circuit breaker natively. This behavior may need to be implemented in a backend service, service mesh, or separate resilience layer.

Retries should be used carefully. Repeating non-idempotent operations can create duplicate side effects.

# 🗁 Rate Limiting Pattern

Rate limiting protects APIs by restricting request volume.

Limits may be applied by:

* Client identity.
* API key.
* User identity.
* IP address.
* API route.
* Usage plan.

For example:

```text
Client A: 100 requests per minute
Client B: 500 requests per minute
Public API: 1,000 requests per minute
```

These are illustrative limits, not provider defaults.

A token bucket is one common rate-limiting algorithm.

```mermaid id="u7y0bx"
flowchart TD
    A["Incoming Request"] --> B["Check Token Bucket"]
    B --> C{"Token Available?"}
    C -->|Yes| D["Consume Token"]
    D --> E["Forward Request"]
    C -->|No| F["Reject Request"]
    F --> G["HTTP 429"]
```

# 🗁 Gateway Routing Strategies

API gateways can route requests using different strategies.

| Strategy | Description |
|---|---|
| Path-based routing | Selects a backend using the URL path |
| Method-based routing | Selects a backend using the HTTP method |
| Header-based routing | Routes based on request headers |
| Query-based routing | Uses query parameters where supported |
| Version-based routing | Selects a backend using API version information |
| Weighted routing | Distributes traffic according to configured weights |

Weighted routing is useful for gradual rollouts and canary deployments when supported by the gateway or its backend routing layer.

# 🗁 API Gateway Deployment Patterns

API gateways can be deployed in different network and access configurations.

**Public Gateway**

Exposes an API endpoint accessible over the internet, subject to configured access controls.

**Private Gateway**

Restricts access to approved private networks or endpoints, depending on provider capabilities.

**Hybrid Gateway**

Connects public API consumers with services distributed across cloud and on-premises environments.

```mermaid id="k2f4xn"
flowchart TD
    A["API Consumers"] --> B["Cloud API Gateway"]
    B --> C["Serverless Functions"]
    B --> D["Cloud Services"]
    B --> E["Private Network Connection"]
    E --> F["On-Premises Services"]
    E --> G["Private Databases"]
```

# 🗁 Pattern Selection Guide

| Requirement | Suitable Pattern |
|---|---|
| Centralized API management | Single API Gateway |
| Separate application domains | Multiple API Gateways |
| Different client-specific responses | Backend-for-Frontend |
| Independent route execution | Function-per-Route |
| Grouped domain operations | Service-Based Routing |
| Combine multiple backend responses | Request Aggregation |
| Build a unified domain response | API Composition |
| Coordinate multi-step operations | Request Orchestration |
| Centralized identity checks | Authentication Gateway |
| Support multiple API contracts | API Versioning |
| Reduce repeated backend requests | Caching |
| Protect failing backend services | Resilience and Timeout |
| Control request volume | Rate Limiting |

# 🗁 Common Design Mistakes

**Putting All Business Logic in the Gateway**

The gateway should primarily handle API traffic management. Complex business logic belongs in backend services or dedicated application components.

**Creating Too Many Gateways**

Unnecessary gateway separation increases infrastructure and operational complexity.

**Creating One Large Backend Function**

A single function that handles every route can become difficult to test, deploy, and maintain.

**Ignoring Partial Failures**

Aggregation and composition services must define what happens when one backend is unavailable.

**Using Retries Without Idempotency**

Retries can duplicate payments, orders, and other side effects.

**Caching Sensitive Responses Incorrectly**

Incorrect cache keys or authorization-aware caching can expose private data.

**Ignoring API Version Compatibility**

Breaking API changes can disrupt clients that cannot upgrade immediately.

# 🗁 Best Practices

* Choose gateway boundaries based on application and team responsibilities.
* Keep business logic outside the gateway.
* Use BFF only when client requirements justify it.
* Keep backend service boundaries clear.
* Apply least-privilege access policies.
* Define request and response contracts.
* Use consistent API versioning.
* Apply appropriate timeouts and rate limits.
* Handle partial failures explicitly.
* Make retryable operations idempotent.
* Monitor gateway and backend performance together.
* Document routing and integration configurations.

# 🗁 Practical Lab: Design an API Gateway Architecture

**Objective:** Design an API gateway for an online shopping application using multiple architectural patterns.

The application has:

* A web frontend.
* A mobile application.
* An administrative dashboard.
* User, product, order, and payment services.

**Requirements**

1. Create separate BFF layers for web and mobile clients.
2. Use an API gateway as the public entry point.
3. Route requests to the correct backend services.
4. Apply authentication to protected routes.
5. Aggregate order and product information for an order summary.
6. Use API versioning for a new order API.
7. Apply rate limiting to public endpoints.
8. Define timeout and failure-handling behavior.

**Reference Architecture**

```mermaid id="h9p4ex"
flowchart TD
    A["Web Client"] --> B["Public API Gateway"]
    C["Mobile Client"] --> B
    D["Admin Client"] --> E["Admin API Gateway"]

    B --> F["Web BFF"]
    B --> G["Mobile BFF"]
    E --> H["Admin Backend"]

    F --> I["Shared Services"]
    G --> I
    H --> I

    I --> J["User Service"]
    I --> K["Product Service"]
    I --> L["Order Service"]
    I --> M["Payment Service"]

    J --> N["Databases"]
    K --> N
    L --> N
    M --> O["External Payment Provider"]
```

**Testing Tasks**

* Test valid and invalid authentication.
* Test route matching.
* Test old and new API versions.
* Simulate a backend timeout.
* Test rate-limit enforcement.
* Test partial failure during response aggregation.
* Verify that cached responses respect authorization boundaries.

# 🗁 Knowledge Check

1. What is the difference between single and multiple API gateways?
2. What problem does the Backend-for-Frontend pattern solve?
3. When is function-per-route appropriate?
4. What is request aggregation?
5. How does API composition differ from simple request routing?
6. Why should complex workflows use a dedicated orchestration service?
7. What is the purpose of API versioning?
8. How does a circuit breaker improve resilience?
9. Why must caching account for authorization?
10. Which pattern would you choose for a mobile application requiring a smaller response than a web application?
