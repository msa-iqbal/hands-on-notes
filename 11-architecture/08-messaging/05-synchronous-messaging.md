# Synchronous Messaging

Synchronous messaging is a communication model in which a sender waits for a response from the receiving component before continuing the relevant operation.

It is commonly used in request-response communication, remote procedure calls (RPC), HTTP APIs, and service-to-service interactions.

Synchronous communication is useful when an application needs an immediate result from another component.

However, it introduces runtime dependencies between communicating services because the sender generally depends on the receiver being available and responsive.

# 🗁 What Is Synchronous Messaging?

Synchronous messaging is a communication approach where the sender initiates a request and waits until the receiver returns a response or the operation reaches a defined timeout or failure condition.

The basic communication flow is:

1. The client sends a request.
2. The server receives the request.
3. The server processes the request.
4. The server sends a response.
5. The client receives the response and continues execution.

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server

    A->>B: Send Request
    B->>B: Process Request
    B-->>A: Return Response
    A->>A: Continue Execution
```

The sender waits for the response at the application level. This does not necessarily mean that the operating-system thread must remain blocked; asynchronous programming can still implement a synchronous request-response interaction.

# 🗁 How Synchronous Communication Works

Consider an application that needs to retrieve customer information.

The application sends an HTTP request to a customer service and waits for the response.

```mermaid
sequenceDiagram
    participant C as Client Application
    participant A as API Gateway
    participant S as Customer Service
    participant D as Customer Database

    C->>A: GET /customers/101
    A->>S: Forward Request
    S->>D: Query Customer
    D-->>S: Customer Record
    S-->>A: HTTP Response
    A-->>C: 200 OK
```

The client receives the customer information before completing the request-response operation.

# 🗁 Core Components

Synchronous communication typically involves the following components.

# 🗁 Request Sender

The sender initiates a communication request.

Examples include:

* Browser applications.
* Mobile applications.
* Backend services.
* API clients.
* Command-line applications.

The sender is responsible for:

* Creating the request.
* Supplying required parameters.
* Sending authentication credentials.
* Waiting for the response.
* Handling errors and timeouts.

# 🗁 Request Receiver

The receiver accepts and processes incoming requests.

It may be:

* An HTTP server.
* A microservice.
* A database server.
* An RPC server.
* An external API.

The receiver validates the request, performs the required operation, and returns a response.

# 🗁 Request

A request contains the information needed by the receiver to perform an operation.

An HTTP request commonly includes:

* HTTP method.
* URL or endpoint.
* Headers.
* Query parameters.
* Request body.

Example:

```http
GET /api/customers/101 HTTP/1.1
Host: example.com
Accept: application/json
Authorization: Bearer <token>
```

# 🗁 Response

A response contains the result of processing a request.

An HTTP response commonly includes:

* Status code.
* Headers.
* Response body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

# 🗁 Request-Response Pattern

Request-response is one of the most common synchronous communication patterns.

A client sends a request, and the server returns a corresponding response.

```mermaid
flowchart LR
    A[Client] -->|Request| B[Server]
    B -->|Response| A
```

Typical examples include:

* Retrieving customer information.
* Checking account balances.
* Authenticating users.
* Searching products.
* Submitting payment requests.
* Updating application records.

# 🗁 Synchronous HTTP Communication

HTTP is commonly used for synchronous communication between clients and servers.

An application sends an HTTP request and receives an HTTP response.

Common HTTP methods include:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data or request resource creation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

Example using JavaScript Fetch API:

```javascript
async function getCustomer(customerId) {
  const response = await fetch(
    `https://api.example.com/customers/${customerId}`
  );

  if (!response.ok) {
    throw new Error(
      `Request failed: ${response.status}`
    );
  }

  return response.json();
}

async function main() {
  try {
    const customer = await getCustomer(101);

    console.log(customer);
  } catch (error) {
    console.error(error);
  }
}

main();
```

Although this example uses `async` and `await`, the application still follows a synchronous request-response interaction: `getCustomer()` resolves with the server's response before `main()` proceeds to use the customer data.

# 🗁 Synchronous Communication with Axios

Axios is a popular HTTP client library for JavaScript applications.

Example:

```javascript
const axios = require("axios");

async function getCustomer(customerId) {
  try {
    const response = await axios.get(
      `https://api.example.com/customers/${customerId}`
    );

    return response.data;
  } catch (error) {
    console.error(
      "Customer request failed:",
      error.message
    );

    throw error;
  }
}

getCustomer(101)
  .then(console.log)
  .catch(console.error);
```

The application waits for the HTTP operation to resolve or reject before using its result.

# 🗁 Remote Procedure Call

Remote Procedure Call (RPC) allows an application to invoke a procedure or method exposed by another application over a network.

It provides an abstraction similar to calling a local function, even though the operation is performed remotely.

```mermaid
sequenceDiagram
    participant A as Application A
    participant R as RPC Runtime
    participant B as Application B

    A->>R: Call Remote Method
    R->>B: Send RPC Request
    B->>B: Execute Method
    B-->>R: Return Result
    R-->>A: Return Response
```

Examples include:

* gRPC.
* JSON-RPC.
* XML-RPC.
* Apache Thrift.

RPC systems commonly support synchronous request-response communication, although some also provide asynchronous or streaming capabilities.

# 🗁 gRPC

gRPC is a high-performance remote procedure call framework.

It commonly uses Protocol Buffers for service definitions and message serialization, with HTTP/2 as its underlying transport.

Example service definition:

```protobuf
syntax = "proto3";

service CustomerService {
  rpc GetCustomer (CustomerRequest)
      returns (CustomerResponse);
}

message CustomerRequest {
  int32 customer_id = 1;
}

message CustomerResponse {
  int32 customer_id = 1;
  string name = 2;
  string email = 3;
}
```

A client invokes `GetCustomer`, and the server returns the customer information.

gRPC supports several communication styles, including unary request-response, client streaming, server streaming, and bidirectional streaming.

# 🗁 Synchronous Database Communication

Applications also use synchronous communication when accessing databases.

For example, a backend service sends a SQL query and waits for the database result.

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Database

    A->>D: Execute SQL Query
    D->>D: Execute Query
    D-->>A: Return Result Set
    A->>A: Process Result
```

Example using Node.js and PostgreSQL:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});

async function getCustomer(customerId) {
  const result = await pool.query(
    "SELECT id, name, email FROM customers WHERE id = $1",
    [customerId]
  );

  return result.rows[0] ?? null;
}
```

The application waits for the database operation to complete before continuing with the returned result.

# 🗁 Synchronous Service-to-Service Communication

In a microservices architecture, one service can directly call another service.

Example:

An order service requests payment authorization from a payment service.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service
    participant G as Payment Gateway

    O->>P: Authorize Payment
    P->>G: Process Authorization
    G-->>P: Authorization Result
    P-->>O: Payment Response
    O->>O: Update Order Status
```

The order service depends on the payment service returning a response.

If the payment service is unavailable or slow, the order operation may also be delayed or fail.

# 🗁 Synchronous Messaging vs Asynchronous Messaging

Synchronous and asynchronous communication differ mainly in how the sender handles the response and continuation of execution.

| Feature | Synchronous | Asynchronous |
|---|---|---|
| Response handling | Waits for a response | Can continue without waiting for processing |
| Coupling | Greater temporal dependency | Reduced temporal dependency |
| Result availability | Usually immediate | May be delayed |
| Failure visibility | Often immediate to caller | May be reported later |
| Processing | Request-response | Often background or event-driven |
| Typical technologies | HTTP, RPC | Message brokers, queues, event streams |
| Common use | Retrieve customer data | Generate reports |

An asynchronous API can still use HTTP, and a messaging platform can support request-response patterns. The communication model is not determined by the protocol alone.

# 🗁 Blocking vs Non-Blocking Execution

Synchronous communication and blocking execution are related but different concepts.

**Blocking execution**

A thread or execution context cannot continue until an operation completes.

**Non-blocking execution**

An execution context can perform other work while an operation is pending.

Consider JavaScript:

```javascript
async function fetchData() {
  console.log("Request started");

  const response = await fetch(
    "https://api.example.com/data"
  );

  const data = await response.json();

  console.log("Response received", data);
}

fetchData();

console.log("Other work continues");
```

The HTTP operation follows request-response communication, but JavaScript does not block the entire runtime while waiting for the network response.

This distinction is important when designing high-concurrency applications.

# 🗁 Timeout Handling

A timeout defines how long an application waits for an operation before treating it as unsuccessful or abandoned.

Without timeouts, an application may wait too long for an unavailable service.

Example:

```javascript
async function getCustomer(customerId) {
  const controller = new AbortController();

  const timeout = setTimeout(() => {
    controller.abort();
  }, 5000);

  try {
    const response = await fetch(
      `https://api.example.com/customers/${customerId}`,
      {
        signal: controller.signal
      }
    );

    if (!response.ok) {
      throw new Error(
        `HTTP ${response.status}`
      );
    }

    return await response.json();
  } finally {
    clearTimeout(timeout);
  }
}
```

This example sets a five-second client-side timeout.

A timeout does not prove that the remote operation failed. The server may have completed the operation even though the response did not reach the client in time.

For operations that may be retried, idempotency and duplicate-request handling are important.

# 🗁 Retry Handling

A retry means attempting an operation again after a failure.

Retries can help recover from temporary network or service problems.

Common retry strategies include:

* Fixed delay.
* Exponential backoff.
* Exponential backoff with jitter.
* Limited retry attempts.

Example:

```javascript
async function retryOperation(
  operation,
  maxAttempts = 3
) {
  for (
    let attempt = 1;
    attempt <= maxAttempts;
    attempt++
  ) {
    try {
      return await operation();
    } catch (error) {
      if (attempt === maxAttempts) {
        throw error;
      }

      const delay =
        500 * Math.pow(2, attempt - 1);

      await new Promise(resolve =>
        setTimeout(resolve, delay)
      );
    }
  }
}
```

Retries should be used carefully.

They should generally be limited to appropriate transient failures and combined with idempotency protection where duplicate execution is possible.

# 🗁 Cascading Failures

A cascading failure occurs when the failure or slowdown of one component causes other dependent components to fail.

Consider a service chain:

```mermaid
flowchart TD
    A[API Gateway] --> B[Order Service]
    B --> C[Payment Service]
    C --> D[External Payment Provider]
```

If the external payment provider becomes slow:

1. Payment requests take longer.
2. Payment service requests remain pending.
3. Order service requests remain pending.
4. API gateway requests accumulate.
5. Application resources become exhausted.
6. More requests fail.

This is a common risk in deeply connected synchronous architectures.

# 🗁 Circuit Breaker Pattern

A circuit breaker helps prevent repeated calls to an unhealthy remote service.

It typically has three states:

**Closed**

Requests are allowed.

**Open**

Requests are rejected or short-circuited temporarily.

**Half-open**

A limited number of test requests are allowed to determine whether the service has recovered.

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open: Failure Threshold Reached
    Open --> HalfOpen: Recovery Timeout
    HalfOpen --> Closed: Successful Test
    HalfOpen --> Open: Test Failure
```

Circuit breakers reduce the risk of repeated failures exhausting application resources.

# 🗁 Connection Pooling

Connection pooling reuses established network connections instead of creating a new connection for every request.

It is commonly used for:

* Database connections.
* HTTP clients.
* RPC clients.
* Other network services.

Benefits include:

* Reduced connection setup overhead.
* Improved resource utilization.
* Better throughput.
* Controlled connection concurrency.

Connection pools should have appropriate maximum sizes, idle timeouts, and acquisition timeouts.

# 🗁 Load Balancing

A load balancer distributes incoming requests across multiple service instances.

```mermaid
flowchart TD
    A[Client Requests] --> B[Load Balancer]
    B --> C[Service Instance A]
    B --> D[Service Instance B]
    B --> E[Service Instance C]
```

Load balancing improves resource utilization and can increase service availability.

Common strategies include:

* Round robin.
* Least connections.
* Weighted routing.
* Consistent hashing.

Health checks help prevent traffic from being sent to unhealthy instances.

# 🗁 Synchronous Communication and API Design

A well-designed synchronous API should define:

* Request structure.
* Response structure.
* HTTP status codes.
* Authentication requirements.
* Authorization rules.
* Timeout behavior.
* Error response format.
* Rate limits.
* Idempotency requirements.
* Versioning strategy.

Example error response:

```json
{
  "error": {
    "code": "CUSTOMER_NOT_FOUND",
    "message": "The requested customer does not exist."
  }
}
```

Consistent API contracts make synchronous service communication easier to integrate and maintain.

# 🗁 Error Handling

Synchronous communication should distinguish between different types of failures.

| Failure | Example | Typical Handling |
|---|---|---|
| Client error | Invalid request | Return appropriate 4xx status |
| Server error | Internal exception | Return 5xx status |
| Timeout | Service responds too slowly | Apply timeout policy |
| Connection failure | Service unreachable | Retry if appropriate |
| Authentication failure | Invalid credentials | Return 401 |
| Authorization failure | Insufficient permissions | Return 403 |
| Resource unavailable | Service overloaded | Return appropriate error or retry guidance |

Error responses should not expose internal stack traces, credentials, or sensitive implementation details.

# 🗁 Synchronous Communication Security

Important security practices include:

* Use HTTPS for HTTP communication.
* Authenticate service clients.
* Enforce authorization.
* Validate request parameters.
* Apply input validation.
* Protect sensitive response data.
* Use secure credential storage.
* Apply rate limiting.
* Record relevant security events.
* Avoid exposing internal service endpoints unnecessarily.

For service-to-service communication, mutual TLS and service identity mechanisms may provide additional protection.

# 🗁 Synchronous Communication Performance

Performance depends on several factors:

* Network latency.
* Server processing time.
* Database query duration.
* External API response time.
* Connection setup overhead.
* Serialization and deserialization.
* Load balancer behavior.
* Service concurrency.

A request involving multiple sequential service calls may accumulate substantial latency.

For example:

```mermaid
flowchart LR
    A[Client] --> B[Service A]
    B --> C[Service B]
    C --> D[Service C]
    D --> E[Database]
```

If each remote operation takes 100 milliseconds, the total time can exceed 300 milliseconds before accounting for other processing and network overhead.

# 🗁 Advantages of Synchronous Messaging

**Immediate response**

The caller receives the result directly within the request-response operation.

**Straightforward interaction**

The request-response model is easy to understand and implement.

**Simple error propagation**

Many failures can be returned directly to the caller.

**Suitable for interactive applications**

Users can receive immediate feedback for operations that require a result.

**Direct control flow**

The caller can decide what to do based on the response.

**Broad ecosystem support**

HTTP, RPC, databases, and many frameworks support synchronous communication.

# 🗁 Disadvantages of Synchronous Messaging

**Temporal coupling**

The sender depends on the receiver being available and responsive.

**Latency accumulation**

Multiple sequential service calls increase response time.

**Cascading failures**

One unhealthy dependency can affect several services.

**Timeout complexity**

Applications must manage operations that take too long.

**Resource consumption**

Connections and execution resources may remain occupied while requests are pending.

**Limited buffering**

A direct request generally does not provide durable buffering for later processing.

**Distributed transaction complexity**

Coordinating multiple synchronous services can create complicated failure and consistency scenarios.

# 🗁 Common Synchronous Communication Use Cases

| Use Case | Example |
|---|---|
| User authentication | Validate login credentials |
| Customer lookup | Retrieve customer information |
| Product search | Return matching products |
| Account balance | Retrieve current balance |
| API integration | Request data from an external API |
| Database operations | Execute queries and return results |
| Payment authorization | Request an authorization result |
| Configuration lookup | Retrieve application settings |

# 🗁 When to Use Synchronous Communication

Synchronous communication is appropriate when:

* The caller needs an immediate response.
* The operation is relatively short.
* The receiving service is expected to be available.
* The result determines the next application step.
* A direct request-response contract is appropriate.
* The number of dependent service calls is manageable.

It may be less appropriate for:

* Long-running jobs.
* Large background tasks.
* Workflows with many independent consumers.
* Operations that must continue during temporary consumer outages.
* High-volume event distribution.

For these requirements, asynchronous messaging may be more suitable.

# 🗁 Synchronous Communication Best Practices

* Set appropriate connection and request timeouts.
* Use connection pooling.
* Validate all incoming requests.
* Return consistent response structures.
* Use meaningful HTTP status codes.
* Implement retries selectively.
* Make retryable operations idempotent.
* Use circuit breakers for unstable dependencies.
* Monitor request latency and error rates.
* Avoid unnecessarily deep synchronous call chains.
* Apply authentication and authorization.
* Keep API contracts stable.
* Use distributed tracing.
* Perform load and failure testing.

# 🗁 Practical Architecture Example

Consider an online shopping application.

A customer requests product details through an API.

The API gateway forwards the request to the product service, which retrieves information from its database and returns a response.

```mermaid
sequenceDiagram
    participant U as Customer
    participant G as API Gateway
    participant P as Product Service
    participant D as Product Database

    U->>G: GET /products/101
    G->>P: Forward Request
    P->>D: Query Product
    D-->>P: Product Record
    P-->>G: Product Response
    G-->>U: 200 OK
```

This is an appropriate synchronous workflow because the customer expects product information immediately.

A different operation, such as generating a large monthly sales report, may be better implemented using asynchronous messaging.

# 🗁 Synchronous Communication Checklist

* [ ] Identify the request sender and receiver.
* [ ] Define request and response contracts.
* [ ] Choose an appropriate protocol.
* [ ] Configure connection timeouts.
* [ ] Configure request timeouts.
* [ ] Implement appropriate error handling.
* [ ] Apply retries only where appropriate.
* [ ] Protect retryable operations with idempotency.
* [ ] Use connection pooling.
* [ ] Monitor response latency.
* [ ] Apply authentication and authorization.
* [ ] Avoid excessive service dependencies.
* [ ] Consider circuit breakers.
* [ ] Test service failures and network interruptions.

# 🗁 Summary

Synchronous messaging is a communication model in which a sender waits for a receiver's response before completing the relevant request-response operation.

It is commonly implemented through HTTP APIs, RPC frameworks, and database interactions.

Important concepts include:

* Request-response communication.
* HTTP and RPC.
* Blocking and non-blocking execution.
* Timeouts and retries.
* Circuit breakers.
* Connection pooling.
* Load balancing.
* Error handling.
* Service dependencies.

Synchronous communication is an effective choice when applications need immediate results and direct control over the request-response flow.

Its reliability depends on sensible timeout configuration, controlled retries, effective failure handling, and careful management of service dependencies.
