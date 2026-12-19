# Cloud Microservices Architecture

Cloud microservices architecture is an architectural approach in which an application is divided into small, independently deployable services that communicate through well-defined interfaces.

Each microservice focuses on a specific business capability and owns its application logic and, ideally, its data.

Instead of building one large application with tightly coupled modules, microservices organize the system into independently manageable components.

Cloud platforms provide managed compute, networking, databases, messaging, container orchestration, service discovery, and observability capabilities that support microservices-based applications.

For example, an e-commerce platform may contain separate services for:

* User authentication.
* Product catalog.
* Shopping cart.
* Order management.
* Payment processing.
* Inventory management.
* Shipping.
* Notifications.

Each service can be developed, deployed, scaled, and maintained independently, provided that service contracts and data ownership are properly managed.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain cloud microservices architecture.
* Understand microservices characteristics and components.
* Compare microservices with monolithic architecture.
* Design service boundaries using domain-driven design.
* Understand service communication patterns.
* Implement API gateways and service discovery.
* Understand data ownership and distributed transactions.
* Apply resilience patterns to microservices.
* Understand containerization and orchestration.
* Implement observability and security.
* Identify microservices challenges and trade-offs.
* Design a production-oriented cloud microservices system.

# 🗁 Microservices Fundamentals

### 🖆 What Are Microservices?

Microservices are independently deployable services that implement specific business capabilities.

A microservice generally has:

* A clearly defined responsibility.
* Its own application logic.
* A well-defined communication contract.
* Independent deployment capability.
* Independent scaling capability.
* Explicit ownership of its data.
* Dedicated monitoring and operational requirements.

For example, an order service should manage order-related business operations rather than directly implementing payment, inventory, and notification responsibilities.

### 🖆 Microservices Characteristics

| Characteristic | Description |
|---|---|
| Single business responsibility | Each service focuses on a specific capability |
| Loose coupling | Services minimize unnecessary dependencies |
| High cohesion | Related functionality stays within the same service |
| Independent deployment | Services can be released separately |
| Independent scaling | Resources can be allocated according to service demand |
| Decentralized data ownership | Services control their own data |
| Explicit communication contracts | Services communicate through defined interfaces |
| Fault isolation | Failures should be contained where possible |
| Technology flexibility | Different services may use suitable technologies |

### 🖆 Microservices Architecture

```mermaid
flowchart TD
    CLIENT[Web and Mobile Clients]
    GATEWAY[API Gateway]

    AUTH[Authentication Service]
    PRODUCT[Product Service]
    ORDER[Order Service]
    PAYMENT[Payment Service]
    INVENTORY[Inventory Service]
    NOTIFICATION[Notification Service]

    AUTHDB[(Identity Database)]
    PRODUCTDB[(Product Database)]
    ORDERDB[(Order Database)]
    PAYMENTDB[(Payment Database)]
    INVENTORYDB[(Inventory Database)]

    CLIENT --> GATEWAY

    GATEWAY --> AUTH
    GATEWAY --> PRODUCT
    GATEWAY --> ORDER

    ORDER --> PAYMENT
    ORDER --> INVENTORY
    ORDER --> NOTIFICATION

    AUTH --> AUTHDB
    PRODUCT --> PRODUCTDB
    ORDER --> ORDERDB
    PAYMENT --> PAYMENTDB
    INVENTORY --> INVENTORYDB
```

Each service has a specific responsibility and maintains its own data boundary.

# 🗁 Microservices vs Monolithic Architecture

### 🖆 Monolithic Architecture

A monolithic application is deployed as one application unit.

Its modules may be logically separated, but they usually share a runtime and deployment lifecycle.

Example:

```mermaid
flowchart TD
    CLIENT[Client]
    APP[Monolithic Application]

    AUTH[Authentication Module]
    PRODUCT[Product Module]
    ORDER[Order Module]
    PAYMENT[Payment Module]
    INVENTORY[Inventory Module]

    DB[(Shared Database)]

    CLIENT --> APP

    APP --> AUTH
    APP --> PRODUCT
    APP --> ORDER
    APP --> PAYMENT
    APP --> INVENTORY

    AUTH --> DB
    PRODUCT --> DB
    ORDER --> DB
    PAYMENT --> DB
    INVENTORY --> DB
```

Advantages:

* Simpler initial development.
* Easier local debugging.
* Straightforward deployment.
* Lower infrastructure complexity.
* Simpler transactions within one database.

Limitations:

* Application-wide deployments.
* Shared resource consumption.
* Increasing codebase complexity.
* Scaling often affects the entire application.
* Failures may affect multiple modules.
* Technology choices can become difficult to change.

### 🖆 Microservices Architecture

Microservices divide an application into independent service units.

Advantages:

* Independent deployment.
* Independent scaling.
* Clearer service ownership.
* Technology flexibility.
* Better isolation when designed correctly.
* Independent team workflows.

Limitations:

* Distributed system complexity.
* Network communication failures.
* Data consistency challenges.
* More infrastructure.
* Distributed debugging.
* Increased operational responsibilities.

### 🖆 Architecture Comparison

| Area | Monolithic | Microservices |
|---|---|---|
| Deployment | One application unit | Multiple independent services |
| Scaling | Often application-wide | Per service |
| Data | Commonly shared database | Service-owned data |
| Communication | Mostly in-process | Network and messaging |
| Complexity | Lower initially | Higher operational complexity |
| Fault isolation | Depends on internal design | Can isolate service failures |
| Development teams | Often coordinated around one codebase | Can be organized around services |
| Technology | Usually more standardized | Can vary by service |
| Testing | More straightforward integration environment | Requires distributed testing |

### 🖆 When to Choose Microservices

Microservices are appropriate when:

* Business domains have clear boundaries.
* Teams need independent deployment.
* Different workloads require different scaling profiles.
* Services have distinct operational requirements.
* The organization can support distributed systems.
* Independent service ownership provides measurable benefits.

A monolith may be preferable when:

* The application is small.
* The domain is not yet understood.
* The development team is small.
* Independent deployment is unnecessary.
* Distributed operational complexity would outweigh the benefits.

Microservices should solve an actual organizational or architectural problem rather than being adopted simply because they are popular.

# 🗁 Domain-Driven Service Design

### 🖆 Domain-Driven Design

Domain-Driven Design (DDD) is an approach to software design that focuses on understanding and modeling the business domain.

DDD helps identify boundaries that can become independent services.

Important concepts include:

* Domain.
* Subdomain.
* Bounded context.
* Ubiquitous language.
* Aggregate.
* Entity.
* Value object.
* Domain event.

### 🖆 Bounded Context

A bounded context defines the boundary within which a particular domain model and its terminology apply.

For example, an e-commerce system may have:

| Bounded Context | Responsibility |
|---|---|
| Identity | Authentication and account management |
| Catalog | Product information |
| Ordering | Order creation and lifecycle |
| Payment | Payment authorization and settlement |
| Inventory | Stock management |
| Shipping | Shipment and delivery |
| Notification | Customer communication |

A bounded context may become one microservice, but the relationship is not necessarily one-to-one. Service boundaries should reflect business and operational requirements.

### 🖆 Service Boundary Design

Good service boundaries should provide:

* High internal cohesion.
* Low external coupling.
* Clear business ownership.
* Independent data ownership.
* Stable communication contracts.
* Manageable deployment dependencies.

Avoid dividing services only by technical layers such as controllers, repositories, or database tables.

### 🖆 Domain-Oriented Architecture

```mermaid
flowchart TD
    PLATFORM[E-commerce Platform]

    PLATFORM --> IDENTITY[Identity Domain]
    PLATFORM --> CATALOG[Catalog Domain]
    PLATFORM --> ORDERING[Ordering Domain]
    PLATFORM --> PAYMENT[Payment Domain]
    PLATFORM --> INVENTORY[Inventory Domain]
    PLATFORM --> SHIPPING[Shipping Domain]

    IDENTITY --> IDENTITY_SERVICE[Identity Service]
    CATALOG --> CATALOG_SERVICE[Catalog Service]
    ORDERING --> ORDER_SERVICE[Order Service]
    PAYMENT --> PAYMENT_SERVICE[Payment Service]
    INVENTORY --> INVENTORY_SERVICE[Inventory Service]
    SHIPPING --> SHIPPING_SERVICE[Shipping Service]
```

### 🖆 Avoiding Distributed Monoliths

A distributed monolith is a system that uses multiple deployed services but retains strong runtime and deployment coupling.

Common symptoms include:

* Every request requires many synchronous service calls.
* Services must always be deployed together.
* Database tables are shared across services.
* One service directly modifies another service's database.
* Changes require coordinated releases.
* A single dependency failure disables many services.

To avoid this:

* Establish service ownership.
* Minimize synchronous dependencies.
* Use asynchronous communication where appropriate.
* Define stable APIs and event contracts.
* Avoid shared database ownership.
* Deploy services independently.

# 🗁 Microservices Communication

### 🖆 Synchronous Communication

Synchronous communication requires the calling service to wait for a response.

Common technologies:

* REST APIs.
* HTTP.
* gRPC.
* GraphQL between service boundaries where appropriate.

Example:

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Order
    participant Inventory

    Client->>Gateway: Create Order
    Gateway->>Order: POST /orders
    Order->>Inventory: Check Availability
    Inventory-->>Order: Availability Result
    Order-->>Gateway: Order Response
    Gateway-->>Client: HTTP Response
```

Advantages:

* Immediate response.
* Simple request-response model.
* Easy integration with existing APIs.

Challenges:

* Runtime dependency.
* Increased latency.
* Timeout handling.
* Cascading failures.
* Connection exhaustion.

### 🖆 Asynchronous Communication

Asynchronous communication allows services to exchange messages without waiting for immediate processing.

Common technologies:

* Message queues.
* Event brokers.
* Pub-sub messaging.
* Event streaming.

Example:

```mermaid
flowchart TD
    ORDER[Order Service]
    BROKER[Message Broker]

    INVENTORY[Inventory Consumer]
    PAYMENT[Payment Consumer]
    NOTIFICATION[Notification Consumer]

    ORDER -->|OrderPlaced| BROKER

    BROKER --> INVENTORY
    BROKER --> PAYMENT
    BROKER --> NOTIFICATION
```

Advantages:

* Reduced direct dependency.
* Better workload buffering.
* Independent consumer scaling.
* Improved isolation from temporary failures.

Challenges:

* Eventual consistency.
* Duplicate messages.
* Message ordering.
* Asynchronous error handling.
* More complex debugging.

### 🖆 REST Communication

REST is an architectural style commonly used to expose HTTP-based service APIs.

Example:

```http
GET /api/products/PROD-100
```

Response:

```json
{
  "id": "PROD-100",
  "name": "Mechanical Keyboard",
  "price": 75.00,
  "currency": "USD"
}
```

REST design considerations:

* Use meaningful resource URLs.
* Apply appropriate HTTP methods.
* Return correct status codes.
* Validate request payloads.
* Implement pagination.
* Version APIs when necessary.
* Secure endpoints.
* Define timeout and rate-limit policies.

### 🖆 gRPC Communication

gRPC is a high-performance remote procedure call framework.

It commonly uses:

* Protocol Buffers.
* HTTP/2.
* Generated client and server code.
* Unary and streaming communication.

Example service definition:

```protobuf
syntax = "proto3";

package inventory;

service InventoryService {
  rpc CheckStock (StockRequest) returns (StockResponse);
}

message StockRequest {
  string product_id = 1;
}

message StockResponse {
  string product_id = 1;
  int32 available_quantity = 2;
}
```

gRPC is useful for strongly typed internal service communication where its performance and streaming capabilities are beneficial.

### 🖆 Choosing a Communication Method

| Requirement | Suitable Approach |
|---|---|
| Public web API | REST |
| Strongly typed internal RPC | gRPC |
| Background processing | Message queue |
| Event distribution | Pub-sub |
| High-volume event streaming | Streaming platform |
| Long-running business workflow | Workflow orchestration or Saga |
| Real-time bidirectional communication | WebSocket or streaming RPC |

# 🗁 API Gateway

### 🖆 What Is an API Gateway?

An API gateway is an entry point that receives client requests and routes them to backend services.

It provides a centralized boundary between external clients and internal microservices.

Common responsibilities:

* Request routing.
* Authentication integration.
* Authorization enforcement.
* Rate limiting.
* Request validation.
* TLS termination.
* API version routing.
* Response transformation.
* Request logging.
* Traffic management.

### 🖆 API Gateway Architecture

```mermaid
flowchart TD
    CLIENT[Web Client]
    MOBILE[Mobile Client]
    GATEWAY[API Gateway]

    AUTH[Identity Service]
    PRODUCT[Product Service]
    ORDER[Order Service]
    PAYMENT[Payment Service]

    CLIENT --> GATEWAY
    MOBILE --> GATEWAY

    GATEWAY --> AUTH
    GATEWAY --> PRODUCT
    GATEWAY --> ORDER
    GATEWAY --> PAYMENT
```

### 🖆 API Gateway vs Load Balancer

| API Gateway | Load Balancer |
|---|---|
| Routes API requests | Distributes traffic |
| Can enforce API policies | Focuses on traffic distribution |
| May authenticate requests | Usually does not provide full API authorization |
| Can transform requests and responses | Usually operates at transport or application traffic level |
| Can enforce API quotas | Can perform health-based backend selection |

These components can work together in the same architecture.

### 🖆 API Gateway Design Considerations

* Avoid embedding complex business logic.
* Keep routing configuration maintainable.
* Apply authentication and authorization consistently.
* Configure request and response limits.
* Use rate limiting.
* Monitor gateway latency.
* Avoid making the gateway a single point of failure.
* Design for horizontal scaling.

# 🗁 Service Discovery

### 🖆 What Is Service Discovery?

Service discovery allows one service to locate another service dynamically.

In cloud environments, application instances may be replaced, scaled, or moved. Their network addresses can change.

Service discovery removes the need to hardcode every service instance address.

### 🖆 Client-Side Discovery

In client-side discovery, the calling service queries a registry and selects a target instance.

```mermaid
flowchart TD
    CLIENT[Order Service]
    REGISTRY[Service Registry]
    A[Inventory Instance 1]
    B[Inventory Instance 2]
    C[Inventory Instance 3]

    CLIENT --> REGISTRY
    REGISTRY --> A
    REGISTRY --> B
    REGISTRY --> C
```

### 🖆 Server-Side Discovery

In server-side discovery, the caller sends a request to a stable endpoint, and a load balancer or routing layer selects the target instance.

```mermaid
flowchart TD
    CLIENT[Order Service]
    LB[Service Load Balancer]
    A[Inventory Instance 1]
    B[Inventory Instance 2]
    C[Inventory Instance 3]

    CLIENT --> LB
    LB --> A
    LB --> B
    LB --> C
```

### 🖆 Service Discovery Technologies

Examples include:

* Kubernetes Services and DNS.
* Consul.
* Cloud service registries.
* Service meshes.
* Internal load balancers.

# 🗁 Data Management in Microservices

### 🖆 Database per Service

Database per service means each microservice owns and controls its own data.

For example:

| Service | Data Ownership |
|---|---|
| Identity | User credentials and identity records |
| Product | Product catalog |
| Order | Order records |
| Payment | Payment transactions |
| Inventory | Stock quantities |
| Shipping | Shipment records |

A service should access another service's data through its API or published events rather than directly modifying its database.

### 🖆 Database per Service Architecture

```mermaid
flowchart TD
    ORDER[Order Service]
    PAYMENT[Payment Service]
    INVENTORY[Inventory Service]
    PRODUCT[Product Service]

    ORDERDB[(Order Database)]
    PAYMENTDB[(Payment Database)]
    INVENTORYDB[(Inventory Database)]
    PRODUCTDB[(Product Database)]

    ORDER --> ORDERDB
    PAYMENT --> PAYMENTDB
    INVENTORY --> INVENTORYDB
    PRODUCT --> PRODUCTDB
```

### 🖆 Benefits of Database per Service

* Independent schema evolution.
* Clear data ownership.
* Reduced database-level coupling.
* Independent scaling.
* Technology flexibility.
* Better isolation of database workloads.

### 🖆 Challenges

* Cross-service queries become more complex.
* Distributed transactions require coordination.
* Data duplication may be necessary.
* Eventual consistency becomes common.
* Backup and recovery become distributed concerns.

### 🖆 Shared Database Anti-Pattern

When multiple services directly access and modify the same tables, they become tightly coupled.

Potential problems:

* Schema changes affect multiple services.
* Database permissions become difficult to manage.
* Service boundaries become unclear.
* Independent deployment becomes harder.
* Failures may affect multiple services.

A shared database can be appropriate during an early migration stage, but ownership boundaries should be explicit and gradually improved where justified.

# 🗁 Distributed Transactions and Consistency

### 🖆 Distributed Transactions

A distributed transaction involves multiple services or data stores.

Unlike a transaction within one relational database, a distributed operation may not have one simple atomic commit boundary.

For example, placing an order may involve:

1. Creating an order.
2. Reserving inventory.
3. Processing payment.
4. Creating a shipment.

Each operation may commit independently.

### 🖆 Saga Pattern

The Saga pattern coordinates a sequence of local transactions.

If a step fails, compensating actions can reverse earlier business effects where possible.

```mermaid
flowchart TD
    START[Order Requested]
    CREATE[Create Order]
    RESERVE[Reserve Inventory]
    PAY[Process Payment]
    SHIP[Create Shipment]
    DONE[Order Completed]

    RELEASE[Release Inventory]
    REFUND[Refund Payment]
    CANCEL[Cancel Order]

    START --> CREATE
    CREATE --> RESERVE
    RESERVE -->|Success| PAY
    RESERVE -->|Failure| CANCEL
    PAY -->|Success| SHIP
    PAY -->|Failure| RELEASE
    RELEASE --> CANCEL
    SHIP --> DONE
```

### 🖆 Saga Choreography

Services communicate by publishing and consuming events.

Advantages:

* No central workflow coordinator.
* Services remain relatively independent.
* Suitable for straightforward event-driven workflows.

Challenges:

* Complex event relationships.
* Difficult workflow visibility.
* Harder coordination for long workflows.

### 🖆 Saga Orchestration

A central orchestrator coordinates the workflow and instructs services to execute their operations.

Advantages:

* Centralized workflow control.
* Easier process visibility.
* Explicit failure handling.

Challenges:

* Orchestrator responsibility.
* Additional infrastructure.
* Potential central coordination bottleneck.

### 🖆 Eventual Consistency

Eventual consistency means that independently maintained service data may temporarily differ while asynchronous updates are being processed.

Applications should:

* Define acceptable consistency delays.
* Avoid assuming immediate synchronization.
* Track event processing failures.
* Implement reconciliation processes.
* Provide meaningful user-facing status.
* Handle duplicate and out-of-order events.

# 🗁 Microservices Resilience

### 🖆 Why Resilience Matters

A microservices application depends on many independently operating components.

A single dependency failure can affect multiple services if communication and resource usage are not controlled.

Resilience prevents local failures from becoming system-wide outages.

### 🖆 Timeout Pattern

Define maximum waiting periods for service calls.

Avoid allowing requests to wait indefinitely for unavailable dependencies.

### 🖆 Retry Pattern

Retry temporary failures using:

* Bounded attempts.
* Exponential backoff.
* Randomized jitter.
* Retryable error classification.
* Overall request deadlines.

Avoid retrying non-idempotent operations without suitable protection.

### 🖆 Circuit Breaker Pattern

A circuit breaker temporarily stops calls to an unhealthy dependency.

Common states:

* Closed.
* Open.
* Half-open.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Recovery interval elapsed
    HalfOpen --> Closed: Test succeeds
    HalfOpen --> Open: Test fails
```

### 🖆 Bulkhead Pattern

Bulkheads isolate resource consumption.

Examples:

* Separate connection pools.
* Dedicated worker pools.
* Per-service concurrency limits.
* Resource quotas.
* Independent queues.

### 🖆 Graceful Degradation

Allow critical features to continue when optional services fail.

For example, a product catalog should remain accessible even when personalized recommendations are unavailable.

### 🖆 Health Checks

Health checks determine whether an application instance is functioning correctly.

Common types:

| Check | Purpose |
|---|---|
| Liveness | Determines whether the process should be restarted |
| Readiness | Determines whether the instance should receive traffic |
| Startup | Determines whether initialization has completed |

Health checks should not cause unnecessary dependency failures to restart otherwise healthy application processes.

# 🗁 Containerization and Orchestration

### 🖆 Containerized Microservices

Containers package an application with its runtime dependencies.

Each microservice can be built and deployed as an independent container image.

Benefits:

* Consistent runtime environments.
* Portable deployments.
* Resource isolation.
* Versioned images.
* Simplified delivery pipelines.

### 🖆 Docker Example

A simple Node.js microservice Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 3000

USER node

CMD ["node", "server.js"]
```

Build the image:

```bash
docker build -t order-service:1.0.0 .
```

Run the container:

```bash
docker run -d \
  --name order-service \
  -p 3000:3000 \
  order-service:1.0.0
```

### 🖆 Kubernetes Orchestration

Kubernetes manages containerized workloads.

Common capabilities:

* Deployment management.
* Service discovery.
* Load balancing.
* Horizontal scaling.
* Health checks.
* Rolling updates.
* Secret and configuration management.
* Self-healing.

Example deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: example/order-service:1.0.0
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000
          livenessProbe:
            httpGet:
              path: /health/live
              port: 3000
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 512Mi
```

Create the deployment:

```bash
kubectl apply -f deployment.yaml
```

Inspect it:

```bash
kubectl get deployments
kubectl get pods
kubectl describe deployment order-service
```

### 🖆 Kubernetes Service

A Kubernetes Service provides a stable network endpoint for a group of matching pods.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
spec:
  selector:
    app: order-service
  ports:
    - name: http
      port: 80
      targetPort: 3000
  type: ClusterIP
```

Apply the service:

```bash
kubectl apply -f service.yaml
```

### 🖆 Service Mesh

A service mesh provides infrastructure-level capabilities for service-to-service communication.

Typical features include:

* Traffic management.
* Mutual TLS.
* Service identity.
* Observability.
* Traffic retries.
* Circuit-breaking capabilities.
* Policy enforcement.

Examples:

* Istio.
* Linkerd.
* Consul service mesh.

A service mesh introduces additional operational complexity and should be adopted when its capabilities justify that complexity.

# 🗁 Microservices Security

### 🖆 Authentication

Authentication verifies the identity of a user or service.

Common mechanisms:

* OAuth 2.0.
* OpenID Connect.
* JWT-based authentication.
* Mutual TLS.
* Cloud workload identity.

### 🖆 Authorization

Authorization determines which operations an authenticated identity is permitted to perform.

Use:

* Role-based access control.
* Attribute-based access control.
* Service-level permissions.
* Resource-level policies.
* Least-privilege access.

### 🖆 Service-to-Service Security

Internal network communication should not automatically be trusted.

Security controls include:

* Mutual TLS where appropriate.
* Service identity.
* Encrypted communication.
* Network policies.
* Short-lived credentials.
* Secret management.
* Access auditing.

### 🖆 API Security

Protect public service interfaces through:

* Authentication.
* Authorization.
* Input validation.
* Rate limiting.
* Request size limits.
* API version control.
* Security logging.
* Abuse detection.

### 🖆 Secrets Management

Do not hardcode credentials in source code or container images.

Use managed secret stores or secure secret-management systems.

Examples:

* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* HashiCorp Vault.

# 🗁 Microservices Observability

### 🖆 Logs

Centralized logs help investigate failures across independent services.

Useful fields include:

* Timestamp.
* Service name.
* Environment.
* Log level.
* Request identifier.
* Correlation ID.
* Trace ID.
* Error details.

### 🖆 Metrics

Monitor service-level and infrastructure-level measurements.

Important metrics include:

* Request rate.
* Error rate.
* Response latency.
* CPU utilization.
* Memory utilization.
* Queue depth.
* Database connection usage.
* Dependency failures.
* Container restarts.

### 🖆 Distributed Tracing

Distributed tracing follows a request as it travels through multiple services.

```mermaid
flowchart LR
    CLIENT[Client]
    GATEWAY[API Gateway]
    ORDER[Order Service]
    INVENTORY[Inventory Service]
    PAYMENT[Payment Service]

    CLIENT --> GATEWAY
    GATEWAY --> ORDER
    ORDER --> INVENTORY
    ORDER --> PAYMENT
```

A distributed trace helps identify:

* Slow service calls.
* Failed dependencies.
* Unexpected call chains.
* Network latency.
* Retry behavior.
* Critical request paths.

### 🖆 Correlation IDs

A correlation ID connects related operations across services.

Example HTTP header:

```http
X-Correlation-ID: req-8f2a91
```

Propagate correlation information through HTTP requests and asynchronous messages.

### 🖆 Service-Level Objectives

Service-Level Objectives (SLOs) define measurable reliability targets.

Examples:

* 99.9% successful requests over a defined measurement window.
* 95% of requests complete within 300 milliseconds.
* 99% of asynchronous jobs complete within five minutes.

SLOs should reflect business requirements and actual user experience.

# 🗁 CI/CD for Microservices

### 🖆 Independent Build Pipelines

Each service should have an appropriate build and delivery pipeline.

A typical pipeline includes:

1. Source checkout.
2. Dependency installation.
3. Code quality checks.
4. Unit tests.
5. Security scanning.
6. Application build.
7. Container image creation.
8. Image publishing.
9. Deployment.
10. Health verification.

### 🖆 Microservices CI/CD Architecture

```mermaid
flowchart TD
    CODE[Service Repository]
    CI[CI Pipeline]
    TEST[Automated Tests]
    SCAN[Security Scanning]
    BUILD[Container Build]
    REGISTRY[Image Registry]
    CD[Deployment Pipeline]
    PLATFORM[Cloud Runtime]
    VERIFY[Health Verification]

    CODE --> CI
    CI --> TEST
    TEST --> SCAN
    SCAN --> BUILD
    BUILD --> REGISTRY
    REGISTRY --> CD
    CD --> PLATFORM
    PLATFORM --> VERIFY
```

### 🖆 Deployment Strategies

Common strategies include:

**Rolling deployment**

Gradually replaces existing service instances with new instances.

**Blue-green deployment**

Maintains two environments and switches traffic to the new environment after validation.

**Canary deployment**

Routes a limited portion of traffic to a new version before expanding the rollout.

### 🖆 Backward-Compatible Changes

Services should maintain compatible contracts during rolling deployments.

Useful practices:

* Add optional fields before requiring them.
* Avoid removing fields immediately.
* Support overlapping API versions when necessary.
* Use explicit event schema evolution.
* Deploy consumers and producers in a compatible order.

# 🗁 Cloud Microservices Platforms

### 🖆 AWS Microservices Services

| AWS Service | Purpose |
|---|---|
| Amazon ECS | Container orchestration |
| Amazon EKS | Managed Kubernetes |
| AWS Fargate | Serverless compute for containers |
| Amazon API Gateway | Managed API entry point |
| Elastic Load Balancing | Traffic distribution |
| AWS App Mesh | Service communication management |
| Amazon SQS | Message queues |
| Amazon SNS | Pub-sub messaging |
| Amazon EventBridge | Event routing |
| Amazon ECR | Container image registry |
| AWS Cloud Map | Service discovery |
| AWS X-Ray | Distributed tracing |

### 🖆 Azure Microservices Services

| Azure Service | Purpose |
|---|---|
| Azure Kubernetes Service | Managed Kubernetes |
| Azure Container Apps | Managed container application platform |
| Azure Container Instances | Container execution |
| Azure API Management | API gateway and management |
| Azure Service Bus | Enterprise messaging |
| Azure Event Grid | Event routing |
| Azure Container Registry | Container image registry |
| Azure Monitor | Monitoring and diagnostics |
| Azure Application Insights | Application performance monitoring |
| Azure Service Fabric | Distributed application platform |

### 🖆 Google Cloud Microservices Services

| Google Cloud Service | Purpose |
|---|---|
| Google Kubernetes Engine | Managed Kubernetes |
| Cloud Run | Managed container execution |
| Cloud Service Mesh | Service mesh capabilities |
| Cloud Load Balancing | Traffic distribution |
| API Gateway | API management |
| Apigee | API management platform |
| Pub/Sub | Asynchronous messaging |
| Artifact Registry | Container image registry |
| Cloud Trace | Distributed tracing |
| Cloud Monitoring | Metrics and alerting |

# 🗁 Microservices Anti-Patterns

### 🖆 Too Many Small Services

Creating a service for every small function increases operational overhead.

Symptoms:

* Excessive network calls.
* Difficult deployment management.
* Too many repositories.
* Increased monitoring complexity.
* Unnecessary distributed transactions.

Design services around meaningful business capabilities.

### 🖆 Shared Database Ownership

Multiple services modifying the same database tables creates hidden coupling.

Establish clear ownership and expose data through APIs or events.

### 🖆 Excessive Synchronous Communication

A request that calls many services synchronously can create a fragile dependency chain.

Use asynchronous communication where appropriate and reduce unnecessary runtime dependencies.

### 🖆 Distributed Monolith

Multiple services that must be deployed together do not provide the intended independence.

Use stable contracts and independently manageable service boundaries.

### 🖆 Business Logic in the API Gateway

An API gateway should primarily handle traffic management and cross-cutting concerns.

Business rules should remain in the appropriate domain services.

### 🖆 Missing Observability

Without centralized logs, metrics, and traces, distributed failures become difficult to diagnose.

Make observability part of the architecture from the beginning.

# 🗁 Microservices Best Practices

### 🖆 Service Design

* Design around business capabilities.
* Establish clear service boundaries.
* Maintain high cohesion.
* Minimize coupling.
* Define service ownership.
* Use explicit communication contracts.
* Avoid unnecessary service fragmentation.

### 🖆 Data Management

* Assign clear data ownership.
* Avoid direct database sharing.
* Use asynchronous synchronization where appropriate.
* Design for eventual consistency.
* Use the Saga pattern for distributed workflows.
* Apply idempotency to critical operations.
* Maintain reliable backup and recovery.

### 🖆 Communication

* Prefer simple, stable APIs.
* Use timeouts.
* Apply bounded retries.
* Implement circuit breakers where needed.
* Use asynchronous messaging for decoupled workflows.
* Version contracts carefully.
* Propagate correlation identifiers.

### 🖆 Deployment and Operations

* Containerize services where appropriate.
* Automate builds and deployments.
* Scale services independently.
* Use health checks.
* Monitor service dependencies.
* Test failure scenarios.
* Maintain clear rollback procedures.

### 🖆 Security

* Apply least privilege.
* Secure service-to-service communication.
* Centralize secret management.
* Validate all incoming requests.
* Audit sensitive operations.
* Monitor suspicious service activity.

# 🗁 Practical Labs

### 🖆 Lab: Build a Product Microservice

Create a Node.js product service.

Requirements:

* Create product records.
* Retrieve a product by ID.
* Update product information.
* Delete a product.
* Validate request payloads.
* Expose a health endpoint.
* Add structured logging.

Suggested endpoints:

```http
GET /products
GET /products/:id
POST /products
PUT /products/:id
DELETE /products/:id
GET /health
```

### 🖆 Lab: Build an Order Microservice

Create an order service that:

* Accepts order requests.
* Validates customer and product information.
* Stores orders.
* Publishes `OrderPlaced` events.
* Exposes order status.
* Handles duplicate requests safely.

### 🖆 Lab: Implement Service-to-Service Communication

Create:

* Product service.
* Order service.
* Inventory service.

Implement REST communication between the services.

Add:

* Request timeouts.
* Error handling.
* Authentication.
* Correlation IDs.

### 🖆 Lab: Implement Asynchronous Communication

Connect order and notification services through a message broker.

Requirements:

* Publish `OrderPlaced`.
* Consume the event.
* Send a mock notification.
* Implement retries.
* Add a dead-letter queue.
* Handle duplicate delivery.

### 🖆 Lab: Containerize Microservices

Build Docker images for:

* Product service.
* Order service.
* Inventory service.

Use Docker Compose to run the services locally.

Requirements:

* Separate containers.
* Independent configuration.
* Health checks.
* Persistent database volumes.
* Internal service networking.

### 🖆 Lab: Deploy Microservices to Kubernetes

Deploy the services to a Kubernetes cluster.

Requirements:

* Separate Deployments.
* Separate Services.
* ConfigMaps.
* Secrets.
* Readiness probes.
* Liveness probes.
* Resource requests and limits.
* Horizontal Pod Autoscaler where appropriate.

### 🖆 Lab: Implement Resilience Patterns

Simulate an unavailable inventory service.

Implement:

* Request timeout.
* Bounded retry.
* Exponential backoff.
* Circuit breaker.
* Fallback behavior.
* Monitoring.

Record the application's behavior before and after resilience improvements.

### 🖆 Lab: Build a Complete Cloud Microservices Platform

Design and deploy an e-commerce application with:

* API gateway.
* Identity service.
* Product service.
* Order service.
* Inventory service.
* Payment service.
* Notification service.
* Independent databases.
* Event broker.
* Container platform.
* Centralized monitoring.
* CI/CD pipelines.

Deliverables:

* Mermaid architecture diagram.
* Service responsibility definitions.
* API contracts.
* Event contracts.
* Database ownership model.
* Deployment configuration.
* Security design.
* Resilience strategy.
* Monitoring dashboard.
* Failure-testing report.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are microservices?
2. What are the main characteristics of microservices architecture?
3. How does microservices architecture differ from monolithic architecture?
4. When should an organization avoid adopting microservices?
5. What is Domain-Driven Design?
6. What is a bounded context?
7. Why are service boundaries important?
8. What is a distributed monolith?
9. What is the role of an API gateway?
10. How does service discovery work?
11. What is database per service?
12. Why is direct database sharing problematic?
13. How does synchronous communication differ from asynchronous communication?
14. What is the Saga pattern?
15. What is eventual consistency?
16. Why are retries and timeouts important?
17. What is a circuit breaker?
18. How does a service mesh help microservices?
19. What is distributed tracing?
20. Why should microservices have independent CI/CD pipelines?
21. What is the purpose of container orchestration?
22. How can a microservices architecture avoid becoming a distributed monolith?

### 🖆 Practical Assignment

Design a production-oriented cloud microservices architecture for an e-commerce platform.

The platform must support:

* User registration and authentication.
* Product catalog management.
* Shopping cart operations.
* Order management.
* Payment processing.
* Inventory reservation.
* Shipping and delivery.
* Notifications.
* Reporting and analytics.

Your architecture must include:

* Domain-driven service boundaries.
* API gateway.
* Service discovery.
* REST or gRPC communication.
* Event-driven communication.
* Independent databases.
* Saga workflow.
* Transactional outbox where appropriate.
* Containerization.
* Orchestration.
* CI/CD.
* Authentication and authorization.
* Centralized logging.
* Metrics and distributed tracing.
* Resilience and failure recovery.

Deliverables:

* Complete Mermaid architecture diagram.
* Service responsibility matrix.
* API endpoint documentation.
* Event catalog.
* Database ownership diagram.
* Deployment architecture.
* Security architecture.
* Resilience strategy.
* CI/CD workflow.
* Observability plan.
* Testing and recovery procedures.

# 🗁 Summary

Cloud microservices architecture divides an application into independently deployable services organized around business capabilities.

Important concepts include domain-driven service boundaries, API gateways, service discovery, REST and gRPC communication, asynchronous messaging, database per service, distributed transactions, Saga workflows, containerization, orchestration, and observability.

Microservices provide independent deployment and scaling, but they also introduce distributed-system complexity, network dependencies, eventual consistency, and additional operational responsibilities.

A successful microservices architecture requires clear service ownership, stable communication contracts, resilient interactions, secure infrastructure, automated delivery, and comprehensive observability.

The objective is not to create as many services as possible. It is to create meaningful, independently manageable business capabilities that improve the system's ability to evolve and operate.
