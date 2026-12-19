# API Gateway Basics

An **API Gateway** is a managed service that acts as an entry point between clients and backend services. It receives API requests, applies routing and security policies, and forwards requests to the appropriate backend.

In serverless architectures, API gateways commonly connect HTTP clients to serverless functions. They help developers expose backend functionality without managing the infrastructure responsible for handling incoming API traffic.

An API gateway can also provide authentication, authorization, request validation, throttling, caching, monitoring, and response transformation.

# 🗁 Learning Objectives

By completing this topic, you will understand:

* What an API gateway is and why it is used.
* How API gateways work in serverless architectures.
* The relationship between API gateways and serverless functions.
* API routing and request handling.
* Authentication and authorization.
* Rate limiting and throttling.
* Request and response transformation.
* API gateway monitoring and security.
* Common API gateway use cases.

# 🗁 What Is an API Gateway?

An API gateway is an intermediary service that manages communication between API clients and backend services.

Instead of allowing clients to communicate directly with multiple backend services, an API gateway provides a unified endpoint.

For example, an application may expose these backend capabilities:

* User management.
* Product catalog.
* Order processing.
* Payment processing.
* Notification delivery.

The API gateway receives requests and routes them to the appropriate backend.

# 🗁 API Gateway Architecture

```mermaid
flowchart TD
    A["Web Application"] --> G["API Gateway"]
    B["Mobile Application"] --> G
    C["Third-Party Client"] --> G

    G --> D["Authentication and Authorization"]
    D --> E["Request Validation"]
    E --> F["API Routing"]

    F --> H["User Function"]
    F --> I["Product Function"]
    F --> J["Order Function"]
    F --> K["Payment Service"]

    H --> L["Database"]
    I --> L
    J --> L
    K --> M["Payment Provider"]
```

The gateway provides a centralized entry point while backend services remain independently responsible for their application logic.

# 🗁 Why Use an API Gateway?

Without an API gateway, clients may need to know the addresses and communication requirements of multiple backend services.

An API gateway simplifies this architecture.

**Centralized API Entry Point**

Clients communicate through a common endpoint instead of directly accessing multiple services.

**Request Routing**

Requests are forwarded to the appropriate backend based on paths, methods, headers, or configured routing rules.

**Authentication and Authorization**

The gateway can validate credentials and enforce access policies before requests reach backend services.

**Traffic Management**

Rate limits, quotas, and throttling help control incoming traffic.

**Request Validation**

The gateway can validate request parameters, headers, and payloads according to supported policies.

**Monitoring**

API metrics and access logs help operators understand API usage, latency, and errors.

**Backend Abstraction**

Clients can use stable API endpoints while backend implementations evolve independently.

# 🗁 API Gateway Request Lifecycle

A typical API gateway request follows several stages.

```mermaid
flowchart TD
    A["Client Sends HTTP Request"] --> B["API Gateway Receives Request"]
    B --> C["Identify API Route"]
    C --> D["Apply Authentication"]
    D --> E{"Authorized?"}
    E -->|No| F["Return 401 or 403"]
    E -->|Yes| G["Validate Request"]
    G --> H{"Request Valid?"}
    H -->|No| I["Return Client Error"]
    H -->|Yes| J["Apply Traffic Policies"]
    J --> K["Forward to Backend"]
    K --> L["Backend Processes Request"]
    L --> M["Gateway Receives Response"]
    M --> N["Return HTTP Response"]
```

The exact sequence and available stages depend on the gateway product and its configuration.

# 🗁 API Gateway and Serverless Functions

API gateways are frequently used with Function as a Service (FaaS) platforms.

The gateway receives an HTTP request and invokes a serverless function.

The function executes the required business logic and returns a result.

For example:

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway
    participant F as Serverless Function
    participant D as Database

    C->>G: POST /orders
    G->>G: Validate and Authorize
    G->>F: Invoke Function
    F->>D: Save Order
    D-->>F: Order Saved
    F-->>G: Return Result
    G-->>C: HTTP 201 Created
```

The API gateway manages the API-facing request flow, while the function handles application-specific processing.

Not every serverless function requires an API gateway. Functions can also be triggered by queues, storage events, schedules, database events, and other event sources.

# 🗁 API Routes

A route defines how an API gateway handles a particular request.

A route commonly consists of:

* HTTP method.
* Resource path.
* Backend integration.
* Optional authorization configuration.
* Optional request and response policies.

Example API routes:

| HTTP Method | Path | Purpose |
|---|---|---|
| GET | `/users` | Retrieve users |
| GET | `/users/{id}` | Retrieve a specific user |
| POST | `/users` | Create a user |
| PATCH | `/users/{id}` | Update selected user fields |
| DELETE | `/users/{id}` | Delete a user |
| GET | `/products` | Retrieve products |
| POST | `/orders` | Create an order |

A route can be connected to a serverless function, HTTP service, or another supported integration.

# 🗁 HTTP Methods

API gateways commonly support standard HTTP methods.

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or initiate processing |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |
| HEAD | Retrieve response headers |
| OPTIONS | Discover communication options |

The gateway can use the HTTP method and path together to identify the correct backend operation.

# 🗁 Backend Integration

An API gateway integration defines how a request is forwarded to a backend.

Common integration types include:

**Serverless Function Integration**

The gateway invokes a function such as AWS Lambda, Azure Functions, or a Google Cloud Run function.

**HTTP Backend Integration**

The gateway forwards the request to an HTTP service.

**Private Service Integration**

The gateway connects to services accessible through a private network, subject to provider capabilities.

**Mock Integration**

The gateway generates a response without invoking an external backend. This can be useful for testing or simple API responses.

# 🗁 Request and Response Transformation

API gateways can transform requests before forwarding them to backend services.

They can also transform backend responses before returning them to clients.

Examples include:

* Adding or removing headers.
* Mapping query parameters.
* Modifying request payloads.
* Changing response status codes.
* Formatting response bodies.
* Normalizing error responses.

Transformation capabilities vary by provider and gateway type.

Example request:

```http
POST /orders HTTP/1.1
Content-Type: application/json
Authorization: Bearer example-token

{
  "product_id": "P100",
  "quantity": 2
}
```

A gateway may forward a provider-specific event structure to the function:

```json
{
  "httpMethod": "POST",
  "path": "/orders",
  "headers": {
    "content-type": "application/json"
  },
  "body": "{\"product_id\":\"P100\",\"quantity\":2}"
}
```

The exact event structure depends on the integration and payload format.

# 🗁 Authentication and Authorization

API gateways can enforce security policies before requests reach backend services.

Common authentication mechanisms include:

* API keys.
* OAuth 2.0.
* OpenID Connect.
* JSON Web Tokens (JWT).
* Mutual TLS.
* Provider-specific identity integrations.

Authentication verifies the identity or credentials associated with a request.

Authorization determines whether that identity is permitted to perform the requested operation.

Example:

```mermaid
flowchart TD
    A["Incoming API Request"] --> B["Extract Credentials"]
    B --> C["Validate Token"]
    C --> D{"Token Valid?"}
    D -->|No| E["Return 401 Unauthorized"]
    D -->|Yes| F["Check Permissions"]
    F --> G{"Access Allowed?"}
    G -->|No| H["Return 403 Forbidden"]
    G -->|Yes| I["Forward Request"]
    I --> J["Backend Service"]
```

A gateway's authorization decision does not eliminate the need for appropriate authorization checks within sensitive backend operations.

# 🗁 API Keys

An API key is a credential used to identify or control access by an API consumer.

API keys can support:

* Consumer identification.
* Usage tracking.
* Quota enforcement.
* Usage-plan association.

API keys should not automatically be treated as strong user authentication. Their security properties are different from those of user identity tokens.

# 🗁 Rate Limiting and Throttling

Rate limiting controls how many requests a client can make within a defined period.

Throttling restricts or delays requests when traffic exceeds configured capacity or policies.

For example, an API may allow a client to make a maximum of 100 requests per minute.

When limits are exceeded, the gateway may reject requests with an HTTP `429 Too Many Requests` response.

```mermaid
flowchart TD
    A["Incoming Request"] --> B["Identify Client"]
    B --> C["Check Request Limit"]
    C --> D{"Within Limit?"}
    D -->|Yes| E["Forward Request"]
    D -->|No| F["Reject or Throttle"]
    E --> G["Return Backend Response"]
    F --> H["HTTP 429 Response"]
```

Rate limiting helps protect backend systems from excessive traffic and accidental overload.

# 🗁 API Gateway Caching

Some API gateways support response caching.

When a suitable request is received, the gateway can return a previously cached response instead of invoking the backend again.

Potential benefits:

* Reduced backend workload.
* Lower response latency.
* Fewer repeated database queries.
* Reduced backend invocation costs.

Caching requires careful configuration.

Consider:

* Cache expiration time.
* Cache keys.
* Query parameters.
* Authorization context.
* Response freshness.
* Sensitive or user-specific data.

Never allow cached responses to expose one user's private data to another user.

# 🗁 Error Handling

An API gateway may return errors generated by its own policies or by backend services.

Common HTTP status codes include:

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Applications should provide consistent error responses without exposing internal implementation details.

# 🗁 API Gateway Monitoring

Monitoring helps identify API usage patterns, performance issues, and security problems.

Important metrics include:

| Metric | Purpose |
|---|---|
| Request count | Measures incoming API traffic |
| Latency | Measures request processing time |
| Integration latency | Measures backend response time |
| Error rate | Tracks failed requests |
| 4xx responses | Identifies client-side request errors |
| 5xx responses | Identifies server-side failures |
| Throttled requests | Measures rejected or restricted traffic |
| Cache hit rate | Measures caching effectiveness |

Useful monitoring practices include:

* Enable access logging where appropriate.
* Use structured log formats.
* Track request identifiers.
* Monitor backend integration latency.
* Configure alerts for elevated error rates.
* Trace requests across gateway and backend services.

# 🗁 API Gateway Security Best Practices

* Require HTTPS for external API communication.
* Use appropriate authentication mechanisms.
* Enforce authorization policies.
* Validate request parameters and payloads.
* Apply rate limits and quotas.
* Protect sensitive backend endpoints.
* Avoid exposing internal infrastructure details.
* Store secrets securely.
* Configure CORS deliberately.
* Monitor suspicious traffic.
* Keep API configurations and integrations updated.

# 🗁 API Gateway Products

Major cloud providers offer managed API gateway services.

| Provider | Service | Common Purpose |
|---|---|---|
| AWS | Amazon API Gateway | Managed REST, HTTP, and WebSocket APIs |
| Microsoft Azure | Azure API Management | API publishing, security, policies, and lifecycle management |
| Google Cloud | API Gateway | Managed API access and backend integration |

These products have different capabilities, pricing models, deployment options, and integration patterns.

An API management platform may provide broader lifecycle features than a gateway focused primarily on request routing.

# 🗁 API Gateway vs Reverse Proxy

An API gateway and a reverse proxy have overlapping capabilities, but they serve different architectural roles.

| Feature | API Gateway | Reverse Proxy |
|---|---|---|
| Primary role | API traffic management | Forward client requests to backend servers |
| API route management | Commonly provided | Depends on configuration |
| Authentication policies | Commonly integrated | Possible through modules or integrations |
| API keys and quotas | Commonly supported | Requires additional configuration or tooling |
| Request transformation | Commonly supported | Depends on implementation |
| API lifecycle management | Often supported | Not usually its primary purpose |
| Backend routing | Supported | Supported |

An API gateway can internally use reverse-proxy behavior, but the terms are not interchangeable.

# 🗁 API Gateway vs Load Balancer

| Feature | API Gateway | Load Balancer |
|---|---|---|
| Primary purpose | API request management | Distribute traffic across backend targets |
| API-aware routing | Common | Varies by product |
| Authentication policies | Commonly supported | Product-dependent |
| Rate limiting | Commonly supported | Product-dependent |
| Traffic distribution | May be supported | Core capability |
| API transformation | Commonly supported | Usually limited |
| Health-based backend distribution | Integration-dependent | Common capability |

The two services can work together in a larger architecture.

# 🗁 Practical Lab: Design a Serverless REST API

**Objective:** Design a simple API gateway that routes requests to serverless functions.

Assume an application needs these endpoints:

| Method | Endpoint | Backend Function |
|---|---|---|
| GET | `/products` | `listProducts` |
| GET | `/products/{id}` | `getProduct` |
| POST | `/orders` | `createOrder` |
| GET | `/orders/{id}` | `getOrder` |

Architecture:

```mermaid
flowchart TD
    A["Client Application"] --> B["API Gateway"]
    B --> C["Authentication"]
    C --> D["Route Matching"]

    D --> E["GET /products"]
    D --> F["GET /products/{id}"]
    D --> G["POST /orders"]
    D --> H["GET /orders/{id}"]

    E --> I["listProducts Function"]
    F --> J["getProduct Function"]
    G --> K["createOrder Function"]
    H --> L["getOrder Function"]

    I --> M["Product Database"]
    J --> M
    K --> N["Order Database"]
    L --> N
```

**Implementation Tasks**

1. Create the four backend functions.
2. Configure an API gateway.
3. Define the four routes.
4. Connect each route to its corresponding function.
5. Configure authentication.
6. Enable request validation where supported.
7. Configure rate limits.
8. Test successful and unsuccessful requests.
9. Enable access logs and monitoring.
10. Verify that backend errors are handled consistently.

**Example Test Requests**

```bash
curl -X GET \
  https://api.example.com/products
```

```bash
curl -X GET \
  https://api.example.com/products/P100
```

```bash
curl -X POST \
  https://api.example.com/orders \
  -H "Content-Type: application/json" \
  -d '{"product_id":"P100","quantity":2}'
```

The example domain is a placeholder. Replace it with the deployed gateway endpoint.

# 🗁 Knowledge Check

1. What is an API gateway?
2. Why is an API gateway useful in serverless architectures?
3. How does an API gateway communicate with a serverless function?
4. What is an API route?
5. What is the difference between authentication and authorization?
6. Why are rate limiting and throttling important?
7. What is API gateway caching?
8. What is the purpose of request and response transformation?
9. How does an API gateway differ from a reverse proxy?
10. What metrics should be monitored for an API gateway?
