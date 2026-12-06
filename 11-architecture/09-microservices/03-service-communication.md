# Service Communication

Service communication defines how microservices exchange requests, responses, commands, events, and data.

In a microservices architecture, each service operates as an independently deployable application. Services must therefore communicate through well-defined interfaces rather than relying on direct access to one another's internal implementation.

A good communication strategy balances:

* Performance.
* Reliability.
* Availability.
* Consistency.
* Scalability.
* Security.
* Maintainability.

The two fundamental communication approaches are synchronous and asynchronous communication.

# 🗁 What Is Service Communication?

Service communication is the exchange of information between independently operating services.

For example, when a customer places an order:

1. Order Service receives the order request.
2. Inventory Service checks and reserves stock.
3. Payment Service processes the payment.
4. Shipping Service receives fulfillment information.
5. Notification Service sends an order confirmation.

```mermaid
sequenceDiagram
    participant C as Customer
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    participant S as Shipping Service

    C->>O: Place Order
    O->>I: Reserve Inventory
    I-->>O: Reservation Confirmed
    O->>P: Process Payment
    P-->>O: Payment Successful
    O->>S: Create Shipment
    S-->>O: Shipment Created
    O-->>C: Order Confirmed
```

Each service communicates through an explicit contract.

# 🗁 Communication Models

Microservices commonly use two primary communication models.

| Model | Description | Examples |
|---|---|---|
| Synchronous | Sender waits for a response | HTTP, REST, gRPC |
| Asynchronous | Sender does not wait for immediate processing completion | Message queues, event brokers |

Both models serve different architectural requirements.

# 🗁 Synchronous Communication

Synchronous communication occurs when one service sends a request to another service and waits for its response.

The calling service typically cannot complete the dependent operation until it receives a response or reaches a timeout.

Common technologies include:

* HTTP.
* REST APIs.
* gRPC.
* GraphQL over HTTP.
* SOAP.

```mermaid
sequenceDiagram
    participant A as Order Service
    participant B as Inventory Service

    A->>B: Check Stock
    B-->>A: Stock Available
    A->>A: Continue Order Processing
```

**Advantages**

* Simple request-response model.
* Immediate results.
* Easy to understand and debug.
* Suitable for interactive operations.
* Straightforward error handling.

**Disadvantages**

* Runtime dependency on the receiving service.
* Increased latency across service chains.
* Failure propagation.
* Potential resource exhaustion when requests block.
* Difficulties when many services participate in one operation.

**Use cases**

* Retrieving product information.
* Validating customer credentials.
* Checking account balances.
* Requesting an immediate calculation.
* Retrieving a resource by identifier.

# 🗁 Asynchronous Communication

Asynchronous communication allows services to exchange messages without requiring the sender to wait for the receiver to finish processing.

The sender usually publishes a message to a broker or communication channel.

The receiving service processes it independently.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant B as Message Broker
    participant I as Inventory Service

    O->>B: Publish OrderCreated
    B-->>O: Message Accepted
    B->>I: Deliver OrderCreated
    I->>I: Process Inventory
    I-->>B: Acknowledge Message
```

**Advantages**

* Reduced runtime coupling.
* Independent processing.
* Better support for burst traffic.
* Improved workload isolation.
* Natural integration with event-driven architecture.

**Disadvantages**

* Eventual consistency.
* More complex debugging.
* Duplicate message handling.
* Message ordering challenges.
* Broker infrastructure and operational overhead.

**Use cases**

* Sending notifications.
* Processing orders.
* Updating search indexes.
* Generating reports.
* Synchronizing read models.
* Processing background jobs.

# 🗁 Request-Response Communication

Request-response is a communication pattern where a client sends a request and a server returns a response.

It is commonly implemented through HTTP APIs and gRPC.

```mermaid
sequenceDiagram
    participant C as Client Service
    participant S as Server Service

    C->>S: Request
    S->>S: Validate and Process
    S-->>C: Response
```

A request typically includes:

* Operation or resource identifier.
* Request parameters.
* Authentication information.
* Correlation identifier.
* Optional metadata.

A response typically includes:

* Result data.
* Status information.
* Error details when applicable.
* Relevant metadata.

Example HTTP request:

```http
GET /api/v1/products/101 HTTP/1.1
Host: product-service.internal
Accept: application/json
Authorization: Bearer <token>
```

Example response:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 79.99,
  "available": true
}
```

Request-response is appropriate when the caller needs a result before continuing.

# 🗁 REST Communication

Representational State Transfer (REST) is an architectural style commonly used to expose HTTP-based service interfaces.

REST APIs generally organize resources around URLs and use HTTP methods to represent operations.

Common HTTP methods include:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Create a resource or initiate an operation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |

Example service interaction:

```http
GET /api/v1/orders/5001
```

```json
{
  "id": 5001,
  "status": "confirmed",
  "total": 149.99
}
```

**Benefits**

* Widely supported.
* Easy to integrate.
* Human-readable messages.
* Works with standard HTTP infrastructure.
* Suitable for public and internal APIs.

**Limitations**

* JSON serialization overhead.
* Potentially larger payloads.
* Less strict interface contracts without additional specifications.
* Less efficient than some binary protocols for high-performance communication.

REST is a common choice when interoperability and simplicity are important.

# 🗁 gRPC Communication

gRPC is a high-performance Remote Procedure Call (RPC) framework developed by Google.

It commonly uses:

* HTTP/2 transport.
* Protocol Buffers for serialization.
* Generated client and server code.
* Strongly defined service contracts.
* Streaming communication.

Example Protocol Buffers definition:

```protobuf
syntax = "proto3";

package product;

service ProductService {
  rpc GetProduct (GetProductRequest)
      returns (GetProductResponse);
}

message GetProductRequest {
  int32 product_id = 1;
}

message GetProductResponse {
  int32 product_id = 1;
  string name = 2;
  double price = 3;
}
```

Example communication:

```mermaid
sequenceDiagram
    participant C as Order Service
    participant P as Product Service

    C->>P: GetProduct(product_id)
    P->>P: Retrieve Product
    P-->>C: Product Response
```

**Advantages**

* Efficient binary serialization.
* Strongly defined contracts.
* Generated client libraries.
* HTTP/2 multiplexing.
* Unary and streaming RPC support.

**Limitations**

* More complex debugging than ordinary JSON APIs.
* Browser support generally requires gRPC-Web or an intermediary.
* Protocol Buffers introduce a schema-management requirement.
* Less convenient for simple manual HTTP inspection.

gRPC is useful for internal service-to-service communication where performance and strict contracts are important.

# 🗁 GraphQL Communication

GraphQL is a query language and runtime for APIs.

It allows clients to request specific fields from a server rather than receiving a fixed response structure.

Example query:

```graphql
query {
  product(id: 101) {
    id
    name
    price
  }
}
```

Example response:

```json
{
  "data": {
    "product": {
      "id": "101",
      "name": "Mechanical Keyboard",
      "price": 79.99
    }
  }
}
```

GraphQL can be useful when a client needs data from multiple underlying services.

However, using GraphQL between every microservice is not automatically beneficial. Service boundaries and ownership should remain explicit.

# 🗁 Message-Based Communication

Message-based communication allows services to exchange structured messages.

A message commonly contains:

* Message identifier.
* Message type.
* Payload.
* Timestamp.
* Correlation identifier.
* Optional metadata.

Example:

```json
{
  "messageId": "msg-10001",
  "type": "OrderCreated",
  "timestamp": "2026-12-02T08:30:00Z",
  "correlationId": "order-5001",
  "payload": {
    "orderId": 5001,
    "customerId": 200,
    "total": 149.99
  }
}
```

Messages can be sent through:

* Message queues.
* Publish-subscribe systems.
* Event brokers.
* Streaming platforms.

Message-based communication is particularly useful for decoupled workflows and background processing.

# 🗁 Point-to-Point Communication

Point-to-point communication connects one sender with one receiving service.

A message is generally processed by one logical consumer for a particular queue or work item.

```mermaid
flowchart LR
    P[Producer] --> Q[Message Queue]
    Q --> C[Consumer]
```

Example:

Order Service publishes a payment-processing command to a payment queue.

Payment Service consumes and processes the command.

Common use cases:

* Background tasks.
* Payment processing.
* Image processing.
* Report generation.
* Work distribution.

# 🗁 Publish-Subscribe Communication

Publish-subscribe communication allows one publisher to distribute messages to multiple subscribers.

The publisher does not need to know every consumer.

```mermaid
flowchart TD
    P[Order Service] --> B[Event Broker]

    B --> I[Inventory Service]
    B --> N[Notification Service]
    B --> A[Analytics Service]
    B --> S[Shipping Service]
```

For example, when Order Service publishes `OrderCreated`:

* Inventory Service may reserve stock.
* Notification Service may send a confirmation.
* Analytics Service may update reporting data.
* Shipping Service may prepare fulfillment.

This approach reduces direct dependencies between producers and consumers.

# 🗁 Commands and Events

Commands and events are different message concepts.

**Command**

A command requests that a specific action be performed.

Examples:

* `CreateOrder`.
* `ReserveInventory`.
* `ProcessPayment`.
* `CancelShipment`.

A command generally has an intended receiver.

**Event**

An event communicates that something has already happened.

Examples:

* `OrderCreated`.
* `InventoryReserved`.
* `PaymentCompleted`.
* `ShipmentDispatched`.

An event can have multiple subscribers.

| Characteristic | Command | Event |
|---|---|---|
| Meaning | Request an action | Report a fact |
| Intent | Imperative | Descriptive |
| Typical naming | `ReserveInventory` | `InventoryReserved` |
| Receiver | Usually a specific handler | Zero or more subscribers |
| Response | May have a result | Usually consumed independently |

Example:

```mermaid
flowchart TD
    A[Order Service] -->|ReserveInventory Command| I[Inventory Service]
    I -->|InventoryReserved Event| B[Event Broker]
    B --> N[Notification Service]
    B --> O[Order Service]
```

Use commands for requested actions and events for facts that have occurred.

# 🗁 Choosing a Communication Protocol

Different protocols have different characteristics.

| Protocol | Communication style | Common use |
|---|---|---|
| HTTP/REST | Request-response | Public and internal APIs |
| gRPC | RPC | High-performance internal services |
| GraphQL | Query-response | Flexible client data access |
| WebSocket | Full-duplex | Real-time bidirectional communication |
| AMQP | Message-based | Reliable queue-based messaging |
| MQTT | Publish-subscribe | Lightweight device communication |
| Kafka protocol | Distributed event streaming | Event pipelines and streaming |

The best protocol depends on the communication requirements rather than technology popularity.

# 🗁 Service Communication Through an API Gateway

An API Gateway provides a centralized entry point for external clients.

It can route incoming requests to appropriate backend services.

Common responsibilities include:

* Request routing.
* Authentication.
* Authorization.
* Rate limiting.
* Request validation.
* TLS termination.
* Response aggregation.
* API version routing.

```mermaid
flowchart TD
    C[Web or Mobile Client] --> G[API Gateway]

    G --> U[User Service]
    G --> P[Product Service]
    G --> O[Order Service]
    G --> PAY[Payment Service]
```

An API Gateway simplifies client access but should not become a place for accumulating all business logic.

Internal services may also communicate directly through their own contracts or use an internal gateway where appropriate.

# 🗁 Service Communication Through a Message Broker

A message broker acts as an intermediary between producers and consumers.

It receives messages, routes them, and provides delivery mechanisms according to its configuration and guarantees.

```mermaid
flowchart TD
    O[Order Service] --> B[Message Broker]

    B --> P[Payment Service]
    B --> I[Inventory Service]
    B --> N[Notification Service]

    P --> DB1[(Payment Database)]
    I --> DB2[(Inventory Database)]
    N --> DB3[(Notification Database)]
```

Common message broker technologies include:

* RabbitMQ.
* Apache Kafka.
* Apache ActiveMQ.
* NATS.
* Redis Streams.

A broker can reduce direct runtime dependencies, but it introduces infrastructure that must be operated, monitored, secured, and maintained.

# 🗁 Service Discovery

In a distributed environment, service instances may change their network addresses because of scaling, deployment, or failure recovery.

Service discovery allows one service to locate another without relying on permanently configured instance addresses.

Two common approaches are:

**Client-side discovery**

The client queries a service registry and selects an available instance.

**Server-side discovery**

The client sends a request to a load balancer or routing layer that selects an available instance.

```mermaid
flowchart TD
    A[Order Service] --> R[Service Registry]
    R --> I1[Inventory Instance 1]
    R --> I2[Inventory Instance 2]
    R --> I3[Inventory Instance 3]
```

Service discovery is often integrated with container orchestration platforms and service meshes.

# 🗁 Communication Contracts

A communication contract defines the expected structure and behavior of interactions between services.

A contract may specify:

* Endpoint or message name.
* Request schema.
* Response schema.
* Data types.
* Required fields.
* Optional fields.
* Authentication requirements.
* Error responses.
* Versioning rules.
* Compatibility requirements.

Example:

```json
{
  "type": "object",
  "required": ["orderId", "customerId"],
  "properties": {
    "orderId": {
      "type": "integer"
    },
    "customerId": {
      "type": "integer"
    },
    "status": {
      "type": "string"
    }
  }
}
```

Contracts should be explicit and independently understandable.

Common contract-definition approaches include:

* OpenAPI.
* Protocol Buffers.
* JSON Schema.
* AsyncAPI.

# 🗁 Contract-First Development

Contract-first development means defining the service interface before implementing its internal logic.

Typical workflow:

1. Identify the service operation.
2. Define the request and response structures.
3. Define validation rules.
4. Specify error behavior.
5. Review the contract with consumers.
6. Generate or implement client and server code.
7. Validate compatibility through tests.

```mermaid
flowchart TD
    A[Identify Communication Need] --> B[Design Contract]
    B --> C[Review Contract]
    C --> D[Implement Provider]
    C --> E[Implement Consumer]
    D --> F[Contract Tests]
    E --> F
    F --> G[Integration]
```

This approach reduces ambiguity between service teams.

# 🗁 Error Handling in Service Communication

Communication failures are expected in distributed systems.

Common failure categories include:

| Failure | Example |
|---|---|
| Network failure | Connection cannot be established |
| Timeout | Service does not respond in time |
| Authentication failure | Invalid credentials |
| Authorization failure | Caller lacks permission |
| Validation failure | Invalid request data |
| Resource failure | Requested record does not exist |
| Server failure | Internal processing error |
| Dependency failure | Downstream service unavailable |

Errors should be represented consistently.

Example HTTP response:

```json
{
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "The requested product does not exist.",
    "correlationId": "req-5001"
  }
}
```

Avoid exposing internal stack traces, secrets, database credentials, or implementation details through public error responses.

# 🗁 Timeouts and Deadlines

A timeout limits how long a caller waits for a remote operation.

Without timeouts, a service may retain resources while waiting indefinitely for an unavailable dependency.

A deadline represents the maximum allowed time for an entire operation, including its downstream calls.

Example:

```text
API Request Deadline: 3000 ms

Order Service:
  Inventory Call: 1000 ms
  Payment Call: 1200 ms
  Remaining Budget: 800 ms
```

The exact allocation depends on the workflow and should account for network and processing latency.

Deadlines should propagate across service calls where the protocol supports them.

# 🗁 Retries and Duplicate Requests

A retry repeats an operation after a temporary failure.

Retries can improve reliability, but careless retries can increase load and create duplicate operations.

Use:

* Bounded retry attempts.
* Exponential backoff.
* Randomized jitter.
* Appropriate timeout limits.
* Idempotency for retryable operations.
* Retry policies based on error classification.

Example retry schedule:

```text
Attempt 1: Immediate
Attempt 2: After 200 ms
Attempt 3: After 400 ms
Attempt 4: After 800 ms
```

This is an illustrative schedule, not a universal configuration.

Do not retry every error. A validation failure or authorization failure usually requires a different response.

# 🗁 Idempotent Communication

An operation is idempotent when repeating the same operation produces the same intended final effect.

This is particularly important when network failures make it unclear whether a remote operation succeeded.

For example, a payment request may be sent twice because the first response was lost.

An idempotency key can prevent duplicate payment processing.

```http
POST /api/v1/payments
Idempotency-Key: payment-order-5001
Content-Type: application/json
```

The Payment Service records the key and associates it with the original operation.

A repeated request with the same key can return the existing result instead of creating another payment.

# 🗁 Message Delivery and Acknowledgment

Message-based communication requires a delivery strategy.

Common delivery semantics include:

**At-most-once**

A message is delivered zero or one times. Duplicate processing is avoided, but messages may be lost.

**At-least-once**

A message is delivered one or more times. Duplicate processing is possible.

**Exactly-once processing effects**

The system is designed to ensure that repeated delivery does not create repeated business effects. This typically requires carefully coordinated processing, transactional mechanisms, deduplication, or idempotency.

The distinction between transport delivery guarantees and application-level processing guarantees is important.

For example, a broker may redeliver a message when an acknowledgment is lost, even if the consumer already completed its business operation.

# 🗁 Correlation IDs and Distributed Tracing

A correlation ID connects related operations across multiple services.

A distributed trace records the sequence and timing of operations across service boundaries.

Example:

```mermaid
flowchart TD
    A[API Gateway]
    B[Order Service]
    C[Inventory Service]
    D[Payment Service]
    E[Notification Service]

    A --> B
    B --> C
    B --> D
    B --> E

    A -.-> T[Trace ID: trace-5001]
    B -.-> T
    C -.-> T
    D -.-> T
    E -.-> T
```

Useful observability fields include:

* Trace ID.
* Span ID.
* Correlation ID.
* Request ID.
* Service name.
* Operation name.
* Timestamp.
* Outcome and error information.

Common observability technologies include OpenTelemetry, Jaeger, and Grafana Tempo.

# 🗁 Security of Service Communication

Service-to-service communication must be protected against unauthorized access and interception.

Important controls include:

**Authentication**

Verify the identity of the communicating service.

**Authorization**

Restrict which operations a service can perform.

**Transport encryption**

Use TLS to protect data in transit.

**Mutual TLS**

Use certificates to authenticate both communication endpoints.

**Credential management**

Store credentials and certificates securely.

**Network controls**

Restrict communication to approved services and network paths.

**Audit logging**

Record security-sensitive operations.

A service should authenticate and authorize internal callers rather than assuming that every request from an internal network is trusted.

# 🗁 Synchronous and Asynchronous Communication Comparison

| Consideration | Synchronous | Asynchronous |
|---|---|---|
| Response | Immediate response expected | Processing may complete later |
| Coupling | Higher runtime coupling | Lower runtime coupling |
| Latency | Depends on downstream response | Sender can continue after acceptance |
| Consistency | Often supports immediate result visibility | Frequently eventual |
| Failure handling | Timeouts and retries | Redelivery and dead-letter handling |
| Complexity | Often simpler initially | Requires message lifecycle management |
| Best suited for | Interactive requests | Background workflows and event distribution |

A system can use both approaches.

For example, an API may synchronously create an order and asynchronously trigger inventory reservation, payment processing, and notifications.

# 🗁 Choosing the Right Communication Style

Use synchronous communication when:

* The caller requires an immediate result.
* The operation is short-lived.
* The dependency is reliable and justified.
* The interaction is naturally request-response.

Use asynchronous communication when:

* Work can happen independently.
* The sender does not need the final result immediately.
* Multiple consumers need the same event.
* Workloads need buffering.
* Temporary consumer outages should not block producers.

Avoid selecting a communication technology solely because it is popular or already used elsewhere.

# 🗁 Common Service Communication Anti-Patterns

**Excessive synchronous chaining**

A single request passes through many services, increasing latency and failure probability.

**Chatty communication**

Services exchange many small requests instead of using an appropriate interaction design.

**Shared database communication**

Services bypass contracts by directly reading or writing another service's database.

**Uncontrolled retries**

Retries amplify traffic during failures and may duplicate business operations.

**No timeouts**

Requests wait too long for unavailable dependencies.

**Unversioned contracts**

Provider changes unexpectedly break consumers.

**Ignoring duplicate messages**

Repeated delivery creates duplicate business effects.

**Publishing oversized events**

Events contain unnecessary data and increase network and storage costs.

**Using events as commands**

Consumers receive messages that blur the distinction between a requested action and a completed business fact.

**No observability**

Failures become difficult to trace across service boundaries.

# 🗁 Practical Design Checklist

* [ ] Each service has a clear communication contract.
* [ ] Synchronous and asynchronous interactions are selected intentionally.
* [ ] REST or gRPC is used where request-response is appropriate.
* [ ] Messaging is used where independent processing is beneficial.
* [ ] Commands and events are clearly distinguished.
* [ ] Service discovery is configured where needed.
* [ ] Timeouts and deadlines are defined.
* [ ] Retry policies are bounded and selective.
* [ ] Retryable operations are designed for idempotency.
* [ ] Message acknowledgment and redelivery are understood.
* [ ] Duplicate message processing is handled.
* [ ] API and message schemas are versioned.
* [ ] Authentication and authorization are enforced.
* [ ] Communication is encrypted.
* [ ] Correlation IDs and distributed tracing are implemented.
* [ ] Communication failures are monitored.

# 🗁 Summary

Service communication enables independently deployed microservices to collaborate through explicit interfaces.

The key concepts are:

* Synchronous communication for request-response operations.
* Asynchronous communication for independent message processing.
* REST and gRPC for service APIs.
* Message queues and publish-subscribe for decoupled workflows.
* Commands for requesting actions and events for reporting facts.
* Contracts for defining stable interfaces.
* Timeouts, retries, and idempotency for reliability.
* Correlation IDs and tracing for observability.
* Authentication, authorization, and encryption for security.

A robust communication architecture minimizes unnecessary dependencies while preserving the ability of services to collaborate reliably.
