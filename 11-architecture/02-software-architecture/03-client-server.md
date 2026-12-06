# Client-Server Architecture

Client-Server Architecture is a software architectural model in which two primary roles communicate over a network: clients request services or resources, and servers process those requests and return responses.

The client is responsible for initiating communication, while the server provides shared resources, application functionality, or data.

This architecture is fundamental to web applications, mobile applications, enterprise systems, distributed applications, and network services.

# 🗁 What Is Client-Server Architecture?

Client-Server Architecture separates an application into two logical roles:

* **Client:** Initiates requests and presents results to users or other systems.
* **Server:** Receives requests, performs processing, manages resources, and returns responses.

A client does not necessarily have to be a graphical application. It can be a browser, mobile application, command-line program, another backend service, or an automated process.

Similarly, a server can be a web server, application server, database server, file server, or another network-accessible service.

# 🗁 Basic Client-Server Model

```mermaid
flowchart LR
    C["Client"]
    N["Network"]
    S["Server"]
    D[("Database")]

    C -->|"Request"| N
    N -->|"Forward request"| S
    S -->|"Query or update"| D
    D -->|"Data"| S
    S -->|"Response"| N
    N -->|"Response"| C
```

The client and server communicate through a defined protocol.

For example, a browser sends an HTTP request to a web server, which processes the request and returns an HTTP response.

# 🗁 Main Objectives

Client-Server Architecture aims to:

* Separate client-side and server-side responsibilities.
* Centralize shared business operations and resources.
* Support multiple clients accessing the same services.
* Provide controlled access to data.
* Enable network-based communication.
* Simplify centralized administration.
* Support independent client and server development.
* Allow server infrastructure to scale independently from clients.

# 🗁 Client Responsibilities

The client is the consumer of a server-provided service.

Common responsibilities include:

* Displaying user interfaces.
* Collecting user input.
* Sending requests.
* Processing responses.
* Managing local application state.
* Performing client-side validation.
* Handling loading and error states.
* Managing local storage where appropriate.
* Presenting server-provided information.

Examples of clients include:

| Client | Description |
|---|---|
| Web browser | Accesses web applications and websites |
| Mobile application | Communicates with backend APIs |
| Desktop application | Uses remote services and shared resources |
| CLI application | Executes commands against remote services |
| Backend service | Consumes another service's API |
| IoT device | Sends telemetry and receives commands |

The client should not be treated as a trusted authority for security-sensitive business operations.

Server-side validation and authorization remain essential.

# 🗁 Server Responsibilities

The server provides services and resources to clients.

Typical responsibilities include:

* Accepting incoming requests.
* Authenticating clients.
* Authorizing operations.
* Validating incoming data.
* Executing business logic.
* Accessing databases.
* Managing shared resources.
* Communicating with external services.
* Returning responses.
* Recording logs and metrics.
* Enforcing rate limits.

Examples of servers include:

| Server | Responsibility |
|---|---|
| Web server | Handles HTTP requests and static content |
| Application server | Executes application logic |
| Database server | Stores and retrieves data |
| File server | Provides shared file access |
| Authentication server | Provides identity-related services |
| Mail server | Sends and receives email |
| DNS server | Resolves domain names |

A single physical or virtual machine can host several server roles, depending on deployment requirements.

# 🗁 Client-Server Communication

Communication takes place through a network using protocols and defined message formats.

Common communication protocols include:

* HTTP.
* HTTPS.
* WebSocket.
* TCP.
* UDP.
* SSH.
* FTP and SFTP.
* DNS.
* gRPC over HTTP/2 or HTTP/3, depending on implementation.

Common data formats include:

* JSON.
* XML.
* Protocol Buffers.
* Plain text.
* Binary formats.

The protocol determines how requests and responses are structured, transmitted, and interpreted.

# 🗁 Request-Response Model

The request-response model is one of the most common communication patterns.

Its typical workflow is:

1. The client creates a request.
2. The client sends the request to the server.
3. The server receives and validates it.
4. The server performs the required operation.
5. The server generates a response.
6. The client receives and processes the response.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Database

    Client->>Server: HTTP Request
    Server->>Server: Validate Request
    Server->>Database: Execute Query
    Database-->>Server: Query Result
    Server->>Server: Process Result
    Server-->>Client: HTTP Response
    Client->>Client: Update UI
```

For example, a browser may send:

```http
GET /api/products/101 HTTP/1.1
Host: example.com
Accept: application/json
```

The server may respond:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 4500,
  "currency": "BDT"
}
```

# 🗁 Synchronous Communication

Synchronous communication means the client waits for the operation's response before continuing the dependent workflow.

For example:

```typescript
async function getProduct(id: string) {
  const response = await fetch(`/api/products/${id}`);

  if (!response.ok) {
    throw new Error("Unable to retrieve product");
  }

  return response.json();
}
```

The function waits for the network operation to complete before returning the parsed result.

Advantages:

* Straightforward request-response workflow.
* Immediate result handling.
* Simple error propagation.
* Easy integration with user interfaces.

Disadvantages:

* Client operations depend on server response time.
* Slow servers can increase perceived latency.
* Network failures can interrupt the workflow.
* Long-running operations can occupy resources unnecessarily.

# 🗁 Asynchronous Communication

Asynchronous communication allows a client or service to initiate an operation without waiting for its complete processing.

A server may acknowledge the request and process it later using a queue or background worker.

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Queue
    participant Worker

    Client->>API: Submit report generation
    API->>Queue: Publish job
    API-->>Client: 202 Accepted
    Queue->>Worker: Deliver job
    Worker->>Worker: Generate report
    Worker->>Queue: Acknowledge completion
```

Example:

```http
POST /api/reports HTTP/1.1
Content-Type: application/json
```

```json
{
  "reportType": "monthly-sales",
  "month": "2026-11"
}
```

The server may respond:

```http
HTTP/1.1 202 Accepted
Content-Type: application/json
```

```json
{
  "jobId": "job-901",
  "status": "processing"
}
```

The client can later check the job status through another endpoint.

Advantages:

* Suitable for long-running operations.
* Reduces the need to keep a request open.
* Supports background processing.
* Can improve system responsiveness.

Disadvantages:

* More complex status management.
* Requires job or message tracking.
* Introduces eventual consistency in many workflows.
* Requires retry and failure-handling strategies.

# 🗁 Types of Client-Server Architecture

Client-Server systems are commonly categorized by how responsibilities and processing are distributed.

# 🗁 One-Tier Architecture

In a one-tier arrangement, the client interface, application logic, and data storage are located within one environment.

For example, a desktop application may store its data in a local database.

```mermaid
flowchart TB
    subgraph Device["Single Device"]
        UI["User Interface"]
        Logic["Application Logic"]
        DB[("Local Database")]

        UI --> Logic
        Logic --> DB
    end
```

Characteristics:

* Limited network dependency.
* Simple deployment for standalone software.
* Local data access.
* Limited centralized resource sharing.

Examples include standalone desktop applications and local database tools.

# 🗁 Two-Tier Architecture

Two-Tier Architecture separates the client from the server.

The client communicates directly with the server, which may host application logic and data storage.

```mermaid
flowchart LR
    Client["Client Application"]
    Server["Server"]
    DB[("Database")]

    Client <-->|"Network Communication"| Server
    Server <--> DB
```

Examples include:

* Desktop applications connecting to a database server.
* Applications using a direct database connection.
* Basic client-server business systems.

Advantages:

* Relatively simple architecture.
* Direct communication.
* Straightforward development for small systems.

Disadvantages:

* Clients may become tightly coupled to server interfaces.
* Direct database access can create security risks.
* Business logic may be duplicated across clients.
* Large numbers of clients can increase database connection pressure.

# 🗁 Three-Tier Architecture

Three-Tier Architecture separates an application into three major tiers:

* Presentation Tier.
* Application Tier.
* Data Tier.

```mermaid
flowchart TB
    Client["Presentation Tier"]
    App["Application Tier"]
    DB[("Data Tier")]

    Client <-->|"HTTP / HTTPS"| App
    App <-->|"Database Protocol"| DB
```

Example:

* Browser: Presentation Tier.
* Node.js backend: Application Tier.
* PostgreSQL: Data Tier.

Advantages:

* Clear deployment boundaries.
* Centralized business logic.
* Better control over database access.
* Independent scaling of tiers.

Disadvantages:

* More infrastructure to manage.
* Additional network communication.
* More complex deployment and monitoring.

Three-tier architecture is a common deployment model for modern web applications.

# 🗁 N-Tier Architecture

N-Tier Architecture distributes an application across multiple logical or physical tiers.

A larger application might contain:

* Presentation Tier.
* API Gateway Tier.
* Application Tier.
* Service Tier.
* Cache Tier.
* Database Tier.
* Background Processing Tier.

```mermaid
flowchart TB
    Client["Client"]
    Gateway["API Gateway"]
    App["Application Services"]
    Cache[("Cache")]
    Queue["Message Broker"]
    Worker["Background Workers"]
    DB[("Database")]

    Client --> Gateway
    Gateway --> App
    App --> Cache
    App --> DB
    App --> Queue
    Queue --> Worker
    Worker --> DB
```

N-Tier Architecture supports more complex deployment and operational requirements, but each additional tier introduces communication, monitoring, and failure-management considerations.

# 🗁 Web Client-Server Architecture

Web applications commonly use a browser as the client and a backend application as the server.

A typical workflow is:

1. A user opens a website.
2. The browser downloads HTML, CSS, and JavaScript.
3. The frontend application executes in the browser.
4. The frontend sends API requests.
5. The backend processes requests.
6. The backend retrieves or updates data.
7. The backend returns a response.
8. The browser updates the interface.

```mermaid
sequenceDiagram
    participant Browser
    participant WebServer
    participant API
    participant Database

    Browser->>WebServer: Request Website
    WebServer-->>Browser: HTML, CSS, JavaScript
    Browser->>API: GET /api/products
    API->>Database: Query Products
    Database-->>API: Product Records
    API-->>Browser: JSON Response
    Browser->>Browser: Render Products
```

Modern web applications often separate static asset delivery from API processing through a CDN and backend services.

# 🗁 Mobile Client-Server Architecture

Mobile applications commonly communicate with backend APIs over HTTPS.

The mobile client may provide:

* User interface.
* Local caching.
* Offline capabilities.
* Push notification handling.
* Device-specific functionality.
* Request synchronization.

The backend provides:

* Authentication.
* Data synchronization.
* Business logic.
* Centralized data storage.
* Notification services.
* Integration with external systems.

```mermaid
flowchart TB
    Mobile["Mobile Application"]
    API["Backend API"]
    Auth["Authentication"]
    DB[("Database")]
    Push["Push Notification Service"]

    Mobile -->|"HTTPS"| API
    API --> Auth
    API --> DB
    API --> Push
    Push --> Mobile
```

Mobile clients should not contain secrets that must remain confidential. Sensitive credentials and privileged operations should be handled by trusted backend components.

# 🗁 API-Based Client-Server Communication

APIs define the contract between clients and servers.

Common API styles include:

**REST**

Uses HTTP methods and resource-oriented URLs.

**GraphQL**

Allows clients to request specific data through a query language.

**gRPC**

Uses service definitions and commonly Protocol Buffers for strongly typed remote procedure calls.

**WebSocket**

Provides persistent, bidirectional communication over a connection.

Example REST API:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/users` | List users |
| GET | `/api/users/:id` | Retrieve a user |
| POST | `/api/users` | Create a user |
| PATCH | `/api/users/:id` | Update a user |
| DELETE | `/api/users/:id` | Delete a user |

# 🗁 Stateless and Stateful Communication

Client-server applications may maintain state in different ways.

**Stateless Communication**

Each request contains the information required for the server to process it. The server does not rely on session-specific application state stored in a particular application instance.

Examples:

* Token-based authentication.
* Stateless REST API requests.
* Independent API requests with explicit identifiers.

**Stateful Communication**

The server maintains session or connection state across multiple interactions.

Examples:

* Server-side login sessions.
* WebSocket connections.
* Stateful TCP connections.
* Interactive remote terminal sessions.

A stateful connection does not necessarily mean that all application data is stored in server memory. Session state can also be stored in shared infrastructure.

# 🗁 Authentication and Authorization

Client-Server Architecture requires controlled access to server resources.

Authentication answers:

"Who is making this request?"

Authorization answers:

"What is this requester allowed to do?"

Common authentication approaches include:

* Session-based authentication.
* JSON Web Tokens.
* OAuth 2.0.
* OpenID Connect.
* Mutual TLS for selected service-to-service scenarios.

Example request using a bearer token:

```http
GET /api/profile HTTP/1.1
Host: example.com
Authorization: Bearer <access-token>
```

The server validates the credential and evaluates the requester's permissions.

Authorization must be enforced by the server rather than trusted to client-side interface controls.

# 🗁 Error Handling

A client-server system must handle failures at both ends.

Common failure categories include:

* Invalid client input.
* Authentication failure.
* Authorization failure.
* Resource not found.
* Server-side exceptions.
* Network timeouts.
* Service unavailability.
* Rate limiting.
* Malformed responses.

Common HTTP status codes include:

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Clients should distinguish between errors that require user correction and errors that may be resolved by retrying.

# 🗁 Timeouts and Retries

Network communication can be delayed or interrupted.

A client should define appropriate timeouts rather than waiting indefinitely.

Retries can help recover from temporary failures, but they should be controlled.

Important considerations include:

* Retry only appropriate failures.
* Use bounded retry attempts.
* Apply exponential backoff.
* Add jitter to reduce synchronized retries.
* Respect server retry guidance.
* Use idempotency for operations that may be repeated.

For example, a client should not blindly retry a payment operation if the previous request may have succeeded but its response was lost.

# 🗁 Idempotency

An operation is idempotent when repeating the same operation produces the same intended effect as performing it once.

This property is important in client-server communication because network failures can make it unclear whether a request was successfully processed.

For example, an order creation endpoint may accept an idempotency key:

```http
POST /api/orders HTTP/1.1
Idempotency-Key: 8b3f5e1a-9c4d-4f12-a723-123456789abc
Content-Type: application/json
```

The server records the key and associates it with the operation result.

If the same request is repeated with the same key, the server can return the existing result instead of creating another order.

# 🗁 Client-Server Scalability

Client-Server Architecture can scale by increasing server capacity and distributing workloads.

Common techniques include:

* Vertical scaling.
* Horizontal scaling.
* Load balancing.
* Reverse proxies.
* Caching.
* Database replication.
* Database partitioning.
* CDN distribution.
* Asynchronous processing.
* Connection pooling.

Example:

```mermaid
flowchart TB
    Clients["Multiple Clients"]
    CDN["CDN"]
    LB["Load Balancer"]

    API1["Server Instance 1"]
    API2["Server Instance 2"]
    API3["Server Instance 3"]

    Cache[("Shared Cache")]
    DB[("Database")]

    Clients --> CDN
    CDN --> LB

    LB --> API1
    LB --> API2
    LB --> API3

    API1 --> Cache
    API2 --> Cache
    API3 --> Cache

    API1 --> DB
    API2 --> DB
    API3 --> DB
```

Horizontal scaling increases capacity by running multiple server instances.

For this approach to work reliably, application instances should avoid relying on unshared local session state unless session affinity or another state-management strategy is deliberately used.

# 🗁 Load Balancing

A load balancer distributes incoming client requests across multiple server instances.

Common algorithms include:

* Round Robin.
* Weighted Round Robin.
* Least Connections.
* Weighted Least Connections.
* IP Hash.
* Consistent Hashing.

A load balancer can also provide:

* Health checks.
* TLS termination.
* Traffic distribution.
* Failover.
* Connection management.

Load balancing does not automatically make an application highly available. The load balancer, server instances, network, and data services must all be considered in the availability design.

# 🗁 Caching

Caching reduces repeated requests to expensive resources.

Caching can occur at several locations:

* Browser cache.
* CDN cache.
* Reverse proxy cache.
* Application cache.
* Distributed cache.
* Database cache.

Example:

```mermaid
flowchart LR
    Client["Client"]
    API["Application Server"]
    Cache[("Redis")]
    DB[("Database")]

    Client --> API
    API -->|"Cache lookup"| Cache

    Cache -->|"Cache miss"| DB
    DB -->|"Data"| Cache
    Cache -->|"Cached result"| API
    API --> Client
```

Caching improves response time and reduces backend workload, but it introduces invalidation, expiration, and consistency considerations.

# 🗁 Security Considerations

Client-server communication introduces security requirements because requests and responses travel across network boundaries.

Important controls include:

* Use HTTPS.
* Validate all incoming data on the server.
* Enforce authentication and authorization.
* Protect credentials and access tokens.
* Apply rate limiting.
* Prevent SQL injection.
* Prevent cross-site scripting.
* Protect against cross-site request forgery where relevant.
* Configure CORS correctly.
* Avoid exposing internal error details.
* Apply secure cookie attributes.
* Keep server dependencies updated.
* Protect internal services from unauthorized network access.

Never assume that a client is trustworthy simply because it is an official application.

# 🗁 Advantages of Client-Server Architecture

**Centralized data management**

Shared information can be managed by centralized services.

**Resource sharing**

Multiple clients can access the same server-provided resources.

**Independent client development**

Different clients can consume the same backend API.

**Centralized security**

Authentication, authorization, and access policies can be enforced by server-side components.

**Simplified maintenance**

Many business rules and shared operations can be maintained centrally.

**Scalability**

Server infrastructure can be expanded independently of client installations.

**Technology flexibility**

Different client technologies can communicate with the same server through stable protocols.

# 🗁 Disadvantages of Client-Server Architecture

**Network dependency**

Clients may become unable to access services when network connectivity is unavailable.

**Server bottlenecks**

A server with insufficient resources can become a performance bottleneck.

**Centralized failure risk**

An unavailable server may affect all clients that depend on it.

**Communication latency**

Remote requests introduce network delays.

**Infrastructure cost**

Servers, networking, monitoring, and security infrastructure require resources.

**Operational complexity**

Large deployments require careful management of availability, scaling, and observability.

**Compatibility concerns**

Client and server versions must maintain compatible communication contracts.

# 🗁 Common Client-Server Mistakes

**Trusting client-side validation**

Client-side validation improves user experience but cannot replace server-side validation.

**Exposing database access directly**

Allowing untrusted clients to connect directly to internal databases can create serious security and operational problems.

**Ignoring network failures**

Every remote interaction should have an appropriate failure-handling strategy.

**Using unlimited retries**

Unbounded retries can overload an already struggling server.

**Ignoring API compatibility**

Breaking changes can disrupt older client versions.

**Storing sensitive secrets in clients**

Credentials embedded in distributed client applications can be extracted.

**Ignoring server-side authorization**

Hiding a button in the frontend does not prevent a user from directly calling the corresponding API.

**Assuming one server is enough**

A single server may become a bottleneck and a single point of failure as the application grows.

# 🗁 Practical Example: E-Commerce Client-Server System

Consider an e-commerce platform with a React frontend and a Node.js backend.

The customer performs the following operation:

1. Opens the product listing.
2. Selects a product.
3. Adds it to the shopping cart.
4. Submits an order.
5. Completes payment.
6. Receives an order confirmation.

The architecture may look like this:

```mermaid
flowchart TB
    subgraph Clients["Client Applications"]
        Web["React Web Application"]
        Mobile["Mobile Application"]
        Admin["Admin Dashboard"]
    end

    CDN["CDN"]
    LB["Load Balancer"]

    subgraph Backend["Backend Services"]
        API["Node.js API"]
        Auth["Authentication"]
        Products["Product Management"]
        Orders["Order Management"]
        Payments["Payment Integration"]
    end

    Cache[("Redis")]
    DB[("PostgreSQL")]
    Queue["Message Queue"]
    Worker["Notification Worker"]

    PaymentProvider["External Payment Provider"]
    EmailProvider["Email Provider"]

    Web --> CDN
    Mobile --> LB
    Admin --> LB
    CDN --> LB

    LB --> API

    API --> Auth
    API --> Products
    API --> Orders
    Orders --> Payments

    Products --> Cache
    Products --> DB
    Orders --> DB

    Payments --> PaymentProvider
    Orders --> Queue
    Queue --> Worker
    Worker --> EmailProvider
```

The React application, mobile application, and administration dashboard are separate clients.

They share backend capabilities through server-defined APIs.

This design allows frontend technologies to evolve independently while the backend remains responsible for authoritative business rules and data.

# 🗁 When to Use Client-Server Architecture

Client-Server Architecture is suitable when:

* Multiple clients need shared access to data.
* Business operations should be centralized.
* Applications need remote communication.
* Data requires centralized security controls.
* Backend functionality should be reusable.
* Clients and servers need independent deployment.
* Shared resources must be managed centrally.

It is widely applicable to:

* Web applications.
* Mobile applications.
* Enterprise software.
* Online banking.
* E-commerce platforms.
* Learning management systems.
* Multiplayer applications.
* Cloud-hosted services.

# 🗁 Client-Server Design Checklist

* [ ] Client and server responsibilities are clearly defined.
* [ ] Communication protocols are selected.
* [ ] Request and response contracts are documented.
* [ ] Authentication is implemented.
* [ ] Authorization is enforced server-side.
* [ ] Server-side validation is implemented.
* [ ] Appropriate timeouts are configured.
* [ ] Retry policies are bounded.
* [ ] Idempotency is considered for repeatable operations.
* [ ] API errors are consistent.
* [ ] Network communication is protected.
* [ ] API version compatibility is considered.
* [ ] Server capacity is estimated.
* [ ] Load balancing is considered where necessary.
* [ ] Caching is applied where beneficial.
* [ ] Logging and monitoring are implemented.
* [ ] Failure and recovery scenarios are documented.

# 🗁 Summary

Client-Server Architecture separates service consumers from service providers.

The client initiates requests and presents results, while the server processes requests, manages shared resources, and returns responses.

Its common forms include one-tier, two-tier, three-tier, and N-tier arrangements.

Important concepts include request-response communication, synchronous and asynchronous operations, API contracts, authentication, authorization, scalability, load balancing, caching, and network failure handling.

Client-Server Architecture is a fundamental building block of modern networked software and provides a foundation for more advanced architectural patterns.

# 🗁 Knowledge Check

1. What is Client-Server Architecture?
2. What are the main responsibilities of a client?
3. What are the main responsibilities of a server?
4. How does request-response communication work?
5. What is the difference between synchronous and asynchronous communication?
6. What is the difference between two-tier and three-tier architecture?
7. What is the purpose of an API contract?
8. What is the difference between authentication and authorization?
9. Why are timeouts and bounded retries important?
10. What is idempotency, and why does it matter?
11. How does a load balancer improve scalability?
12. Why should clients not be trusted to enforce authorization?
13. What are the main advantages and disadvantages of Client-Server Architecture?

# 🗁 Practical Exercises

**Exercise: Build a Basic Client-Server Application**

Create a simple application using:

* React for the frontend.
* Node.js and Express for the backend.
* PostgreSQL for persistent storage.

Implement:

* User registration.
* User authentication.
* Product listing.
* Product details.
* Product creation.
* Product updates.

**Exercise: Implement REST Communication**

Create endpoints for a task management application:

* `GET /api/tasks`
* `GET /api/tasks/:id`
* `POST /api/tasks`
* `PATCH /api/tasks/:id`
* `DELETE /api/tasks/:id`

Test the endpoints using an API client.

**Exercise: Implement Failure Handling**

Simulate these scenarios:

* Server unavailable.
* Request timeout.
* Invalid request body.
* Expired authentication token.
* Duplicate order submission.
* Rate limit exceeded.

Implement appropriate client-side and server-side handling.

**Exercise: Design a Scalable Architecture**

Design a client-server architecture for an application with:

* 100,000 registered users.
* 20,000 daily active users.
* Web and mobile clients.
* Product search.
* User authentication.
* Order processing.
* Email notifications.

Include a load balancer, application instances, database, cache, and background processing.

Explain how the architecture handles increased traffic and server failures.
