# System Components

A system component is an independently identifiable part of a software system that performs a specific responsibility and interacts with other components through defined interfaces.

System components work together to receive requests, process business logic, store and retrieve data, communicate asynchronously, enforce security, and provide operational visibility.

A typical production system may contain:

* Client applications
* DNS and content delivery networks
* Firewalls and web application firewalls
* Load balancers and reverse proxies
* API gateways
* Application servers and backend services
* Databases and caches
* Message brokers and background workers
* Object storage and search engines
* Identity and authentication providers
* Observability platforms
* Configuration and secrets management
* Deployment and infrastructure platforms

Understanding these components is essential for designing systems that are scalable, reliable, secure, maintainable, and cost-effective.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* The responsibilities of common system components.
* How components communicate with one another.
* The difference between infrastructure and application components.
* How requests travel through a distributed application.
* How background processing works.
* How to select components based on system requirements.
* How component boundaries influence reliability, scalability, and security.

# 🗁 System Component Categories

System components can be grouped according to their responsibilities.

| Category | Responsibility | Examples |
|---|---|---|
| Client | Initiates requests | Browser, mobile app |
| Network | Routes traffic | DNS, CDN, load balancer |
| Security | Protects system resources | WAF, identity provider |
| Application | Executes business logic | Backend services |
| Data | Stores and retrieves information | PostgreSQL, Redis |
| Messaging | Coordinates asynchronous work | RabbitMQ, Kafka |
| Storage | Stores files and objects | S3-compatible storage |
| Search | Supports information retrieval | Elasticsearch, OpenSearch |
| Observability | Monitors system behavior | Prometheus, Grafana |
| Infrastructure | Runs and manages applications | Containers, Kubernetes |

A well-designed architecture gives each component a clear responsibility and defines how it interacts with other components.

# 🗁 Client Components

Clients are applications or systems that initiate requests to a backend.

They provide the user interface or programmatic interface through which users and external systems interact with the application.

### 🖆 Web Browsers

A web browser executes frontend applications and communicates with backend services through HTTP or HTTPS.

Examples:

* Google Chrome
* Mozilla Firefox
* Microsoft Edge
* Safari

Typical responsibilities include:

* Rendering HTML and CSS.
* Executing JavaScript.
* Managing client-side application state.
* Storing cookies and browser storage.
* Sending API requests.
* Managing user sessions.
* Displaying application responses.

A browser-based application commonly communicates with a backend through REST APIs, GraphQL, or WebSockets.

### 🖆 Mobile Applications

Mobile applications run on smartphones and tablets.

Examples include applications built with:

* Android native development.
* iOS native development.
* Flutter.
* React Native.

Typical responsibilities include:

* Rendering mobile interfaces.
* Managing local application state.
* Communicating with backend APIs.
* Handling device permissions.
* Managing push notifications.
* Supporting offline functionality.
* Storing selected information locally.

Mobile clients introduce additional architectural considerations, such as unreliable network connections, different application versions, device security, and limited resources.

### 🖆 Third-Party Clients

Third-party clients are external applications or services that consume system functionality.

Examples include:

* Payment providers.
* Partner integrations.
* External enterprise applications.
* Automated scripts.
* Public API consumers.

They typically interact through documented APIs and may require API keys, OAuth credentials, or other authentication mechanisms.

### 🖆 Client-Side Architecture Considerations

When designing client components, consider:

* API compatibility across application versions.
* Authentication and authorization.
* Network latency.
* Offline behavior.
* Client-side caching.
* Input validation.
* Secure storage of sensitive information.
* Rate limiting and abuse prevention.

Client-side validation improves usability, but the backend must independently validate all security-sensitive input.

# 🗁 DNS

DNS (Domain Name System) translates human-readable domain names into IP addresses.

For example:

```text
api.example.com
       |
       v
DNS Resolution
       |
       v
203.0.113.10
```

Without DNS, users would need to access applications through IP addresses instead of domain names.

### 🖆 DNS Responsibilities

* Resolve domain names.
* Direct clients to appropriate network endpoints.
* Support multiple service records.
* Enable domain-based service discovery.
* Support failover through DNS configuration.
* Provide routing policies such as weighted or geographical routing.

### 🖆 Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Creates an alias for another hostname |
| MX | Specifies mail exchange servers |
| TXT | Stores text-based information |
| NS | Identifies authoritative name servers |
| SRV | Specifies service endpoints and ports |

### 🖆 DNS Resolution Flow

```mermaid
flowchart TD
    A["Client requests example.com"] --> B["DNS Resolver"]
    B --> C{"Cached response?"}
    C -->|Yes| D["Return cached IP"]
    C -->|No| E["Query DNS hierarchy"]
    E --> F["Authoritative DNS Server"]
    F --> G["Return IP address"]
    G --> H["Cache DNS response"]
    H --> D
```

### 🖆 DNS Considerations

* DNS caching affects how quickly configuration changes take effect.
* TTL controls how long DNS responses may be cached.
* DNS-based failover is not always immediate because cached responses can remain valid.
* DNS infrastructure should be highly available.
* DNSSEC can help protect DNS responses against certain forms of tampering.

# 🗁 Content Delivery Network

A Content Delivery Network (CDN) distributes content through geographically distributed edge servers.

Instead of delivering every static resource from the origin server, a CDN can serve cached content from an edge location closer to the client.

Examples:

* Cloudflare
* Amazon CloudFront
* Akamai
* Fastly

### 🖆 CDN Responsibilities

* Cache static resources.
* Reduce latency.
* Reduce origin server traffic.
* Distribute traffic geographically.
* Accelerate content delivery.
* Provide edge-level security features.
* Absorb some traffic spikes.

Common cached resources include:

* Images.
* JavaScript bundles.
* CSS files.
* Fonts.
* Videos.
* Public static documents.

### 🖆 CDN Request Flow

```mermaid
flowchart TD
    A["Client"] --> B["CDN Edge"]
    B --> C{"Cache Hit?"}
    C -->|Yes| D["Return Cached Content"]
    C -->|No| E["Request Origin Server"]
    E --> F["Origin Response"]
    F --> G["Cache Eligible Content"]
    G --> D
```

### 🖆 CDN Cache Strategies

| Strategy | Description |
|---|---|
| Time-based expiration | Cached content expires after a configured duration |
| Cache invalidation | Explicitly removes cached content |
| Versioned assets | Uses different filenames for updated assets |
| Stale-while-revalidate | Serves stale content while refreshing it |
| Cache bypass | Prevents caching for selected requests |

### 🖆 CDN Considerations

* Cache invalidation complexity.
* Cache consistency.
* Geographic coverage.
* Origin protection.
* HTTPS configuration.
* Dynamic versus static content.
* CDN pricing and bandwidth usage.

Authenticated and user-specific responses require careful cache configuration to prevent data leakage.

# 🗁 Web Application Firewall

A Web Application Firewall (WAF) filters HTTP traffic to protect applications from common web attacks.

It operates at the application layer and evaluates incoming requests against security rules.

### 🖆 WAF Responsibilities

* Detect suspicious HTTP requests.
* Block known attack patterns.
* Filter malicious payloads.
* Limit automated abuse.
* Apply IP-based access policies.
* Detect suspicious request behavior.
* Support virtual patching for known vulnerabilities.

Common threats include:

* SQL injection.
* Cross-site scripting.
* Path traversal.
* Malicious bots.
* HTTP request abuse.
* Certain forms of application-layer denial-of-service attacks.

### 🖆 WAF Placement

```mermaid
flowchart LR
    A["Internet"] --> B["WAF"]
    B --> C["Load Balancer"]
    C --> D["Application"]
    D --> E["Database"]
```

### 🖆 WAF Considerations

* False-positive requests.
* Rule maintenance.
* Custom application-specific rules.
* Request inspection overhead.
* Logging and security monitoring.
* Integration with CDN and load balancing.

A WAF is an additional security layer, not a replacement for secure application development.

# 🗁 Load Balancer

A load balancer distributes incoming requests across multiple backend instances.

It prevents one application instance from receiving all traffic and improves availability and scalability.

### 🖆 Load Balancer Responsibilities

* Distribute incoming traffic.
* Perform health checks.
* Detect unavailable instances.
* Remove unhealthy instances from rotation.
* Support multiple backend instances.
* Provide connection management.
* Enable traffic-based scaling strategies.

### 🖆 Load Balancing Algorithms

| Algorithm | Description |
|---|---|
| Round Robin | Distributes requests sequentially |
| Weighted Round Robin | Distributes requests according to assigned weights |
| Least Connections | Selects the server with fewer active connections |
| Weighted Least Connections | Considers both connection count and server capacity |
| IP Hash | Uses client IP information to select a backend |
| Least Response Time | Prefers backends with favorable response times |

### 🖆 Load Balancer Architecture

```mermaid
flowchart TD
    A["Incoming Requests"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    B --> E["Application Instance 3"]
    C --> F["Shared Database"]
    D --> F
    E --> F
```

### 🖆 Health Checks

A load balancer periodically checks whether backend instances are healthy.

Common health-check methods include:

* TCP connection checks.
* HTTP endpoint checks.
* Application readiness checks.
* Dependency-aware health checks.

A health endpoint might return:

```http
GET /health
```

Example response:

```json
{
  "status": "healthy"
}
```

Production health checks should distinguish between:

* Liveness: Is the application process running?
* Readiness: Can the application safely receive traffic?
* Startup: Has the application completed initialization?

### 🖆 Load Balancer Considerations

* Session persistence.
* Connection draining.
* TLS termination.
* Health-check intervals.
* Backend capacity.
* Availability of the load balancer itself.
* Regional and zonal distribution.

# 🗁 Reverse Proxy

A reverse proxy receives client requests and forwards them to backend servers.

It hides internal application infrastructure from external clients.

Examples:

* Nginx.
* HAProxy.
* Traefik.
* Envoy.

### 🖆 Reverse Proxy Responsibilities

* Forward requests to backend services.
* Terminate TLS connections.
* Compress responses.
* Manage connection handling.
* Apply routing rules.
* Add or modify HTTP headers.
* Support request buffering.
* Hide internal server addresses.

### 🖆 Reverse Proxy Architecture

```mermaid
flowchart LR
    A["Client"] --> B["Reverse Proxy"]
    B --> C["Frontend Server"]
    B --> D["API Server"]
    B --> E["Static Resource Server"]
```

### 🖆 Reverse Proxy vs Forward Proxy

| Aspect | Forward Proxy | Reverse Proxy |
|---|---|---|
| Represents | Clients | Backend servers |
| Position | Between clients and internet | Between clients and servers |
| Main purpose | Control outbound access | Manage inbound requests |
| Common use | Corporate internet access | Web application infrastructure |

# 🗁 API Gateway

An API Gateway provides a centralized entry point for client requests to backend services.

It is especially useful in service-oriented and microservices architectures.

Examples:

* Amazon API Gateway.
* Kong.
* Apigee.
* Azure API Management.
* Spring Cloud Gateway.

### 🖆 API Gateway Responsibilities

* Route requests to backend services.
* Authenticate incoming requests.
* Apply rate limits.
* Validate API requests.
* Transform request and response formats.
* Aggregate responses from multiple services.
* Apply API versioning policies.
* Collect API usage metrics.

### 🖆 API Gateway Architecture

```mermaid
flowchart TD
    A["Client Applications"] --> B["API Gateway"]
    B --> C["User Service"]
    B --> D["Order Service"]
    B --> E["Payment Service"]
    B --> F["Product Service"]
```

### 🖆 API Gateway vs Load Balancer

| Aspect | API Gateway | Load Balancer |
|---|---|---|
| Primary responsibility | API traffic management | Traffic distribution |
| Routing | API and service-aware | Backend-aware |
| Authentication | Commonly supported | Depends on implementation |
| Rate limiting | Commonly supported | Sometimes supported |
| Request transformation | Commonly supported | Limited or implementation-specific |
| Typical use | API entry point | Distribute backend traffic |

These components can work together. For example, a load balancer can distribute traffic across multiple API Gateway instances.

# 🗁 Application Servers and Services

Application servers execute application code and implement business logic.

They process requests, coordinate data access, enforce business rules, and return responses.

Examples include:

* Node.js applications.
* Express.js servers.
* NestJS applications.
* Spring Boot applications.
* Django applications.
* ASP.NET Core applications.
* Laravel applications.

### 🖆 Application Server Responsibilities

* Receive and process requests.
* Validate application input.
* Execute business rules.
* Authenticate and authorize operations.
* Communicate with databases.
* Interact with external services.
* Publish messages.
* Return responses.

### 🖆 Modular Application Architecture

A modular monolith organizes application functionality into well-defined internal modules while deploying the application as one unit.

For example:

```text
Application
├── Authentication Module
├── User Module
├── Product Module
├── Order Module
├── Payment Module
└── Notification Module
```

Each module should have a clear responsibility and controlled access to other modules.

### 🖆 Service-Oriented Architecture

In a service-oriented architecture, application functionality is separated into services that communicate through defined interfaces.

A service may represent a business capability, such as:

* User management.
* Product catalog.
* Order processing.
* Payment processing.
* Inventory management.

Services may be deployed independently depending on the architecture.

### 🖆 Application Server Considerations

* Stateless versus stateful design.
* Horizontal scaling.
* Connection pooling.
* Request concurrency.
* Resource consumption.
* Dependency management.
* Error handling.
* Graceful shutdown.
* API compatibility.
* Deployment complexity.

Stateless application instances are generally easier to scale horizontally because requests can be handled by any healthy instance.

# 🗁 Database Components

Databases provide persistent storage and retrieval of application data.

They are responsible for maintaining data integrity, supporting queries, and managing concurrent access.

### 🖆 Relational Databases

Relational databases store structured data in tables with defined relationships.

Examples:

* PostgreSQL.
* MySQL.
* Microsoft SQL Server.
* Oracle Database.

Typical characteristics:

* Structured schemas.
* SQL querying.
* Transactions.
* Referential integrity.
* Constraints.
* Indexes.
* ACID guarantees, subject to database configuration and transaction behavior.

Common use cases include:

* Financial transactions.
* Orders.
* Inventory.
* User accounts.
* Business records.

### 🖆 NoSQL Databases

NoSQL databases support data models beyond traditional relational tables.

Common categories include:

| Type | Data Model | Examples |
|---|---|---|
| Document | JSON-like documents | MongoDB |
| Key-value | Key-value pairs | Redis, DynamoDB |
| Wide-column | Distributed column families | Cassandra |
| Graph | Nodes and relationships | Neo4j |

NoSQL systems are useful for particular access patterns, flexible data structures, distributed workloads, and specialized querying requirements.

The choice depends on consistency requirements, data relationships, query patterns, scalability, and operational complexity.

### 🖆 Database Replicas

A database replica maintains a copy of data from another database instance.

Common replication roles include:

* Primary: Handles designated write operations.
* Read replica: Serves selected read operations.
* Standby: Maintains a synchronized copy for recovery or failover.

```mermaid
flowchart TD
    A["Application"] --> B["Primary Database"]
    B --> C["Read Replica 1"]
    B --> D["Read Replica 2"]
    A --> C
    A --> D
```

Read replicas can increase read capacity, but replication lag may cause stale reads.

### 🖆 Database Partitioning

Partitioning divides a large dataset into smaller logical or physical segments.

Common approaches include:

* Range partitioning.
* List partitioning.
* Hash partitioning.
* Horizontal sharding.

Partitioning can improve manageability and query performance when queries align with partition boundaries.

Sharding distributes data across multiple database nodes and introduces additional complexity around routing, transactions, rebalancing, and consistency.

### 🖆 Database Design Considerations

* Data consistency.
* Transaction requirements.
* Query patterns.
* Index strategy.
* Replication.
* Backup and recovery.
* Connection pooling.
* Data retention.
* Storage growth.
* Operational expertise.

# 🗁 Cache Components

A cache stores frequently accessed data in a faster storage layer to reduce latency and backend workload.

Caches may exist at multiple levels of a system.

### 🖆 Client-Side Cache

Client-side caching stores selected resources or responses on the client.

Examples:

* Browser HTTP cache.
* Service worker cache.
* Mobile local cache.
* Application memory cache.

Benefits:

* Reduces repeated network requests.
* Improves perceived performance.
* Supports selected offline capabilities.

### 🖆 CDN Cache

A CDN cache stores eligible content at edge locations near users.

It is especially useful for static assets and carefully designed cacheable responses.

### 🖆 Application Cache

An application cache stores frequently accessed values in application memory.

Examples include:

* Configuration values.
* Frequently used reference data.
* Computed results.

Application memory caches are usually local to one application instance.

### 🖆 Distributed Cache

A distributed cache provides shared cached data across multiple application instances.

Examples:

* Redis.
* Memcached.

```mermaid
flowchart TD
    A["Client Request"] --> B["Application Instance"]
    B --> C{"Distributed Cache Hit?"}
    C -->|Yes| D["Return Cached Data"]
    C -->|No| E["Query Database"]
    E --> F["Store Result in Cache"]
    F --> D
```

### 🖆 Cache Considerations

* Cache invalidation.
* Time-to-live (TTL).
* Eviction policies.
* Memory limits.
* Cache consistency.
* Cache stampedes.
* Cache penetration.
* Cache availability.
* Hot keys.

A cache should generally be treated as an optimization rather than the only source of truth for critical persistent data.

# 🗁 Message Brokers and Queues

Message brokers enable asynchronous communication between application components.

Instead of requiring one service to wait for another service to finish processing, a producer can publish a message for later consumption.

Examples:

* RabbitMQ.
* Apache Kafka.
* Amazon SQS.
* Azure Service Bus.
* NATS.

### 🖆 Producer

A producer creates and sends messages to a messaging system.

For example, an order service may publish an `OrderCreated` event after an order is successfully created.

### 🖆 Consumer

A consumer receives messages and performs the associated processing.

For example, a notification worker may consume `OrderCreated` messages and send confirmation emails.

### 🖆 Message Broker Responsibilities

* Accept messages from producers.
* Route messages to destinations.
* Store messages according to configured delivery and retention policies.
* Deliver messages to consumers.
* Support acknowledgments.
* Support retries and dead-letter handling.
* Coordinate asynchronous communication.

### 🖆 Queue Architecture

```mermaid
flowchart LR
    A["Order Service"] --> B["Message Queue"]
    B --> C["Email Worker"]
    B --> D["Inventory Worker"]
    B --> E["Analytics Worker"]
```

### 🖆 Queue vs Event Stream

| Aspect | Traditional Queue | Event Stream |
|---|---|---|
| Primary purpose | Distribute work | Record and distribute event sequences |
| Consumption | Often competing consumers | Independent consumer groups |
| Message lifecycle | Often removed after successful processing | Retained according to configured policy |
| Replay | Depends on broker capabilities | Commonly supported |
| Example | RabbitMQ, SQS | Kafka |

Actual delivery and retention semantics depend on the messaging platform and its configuration.

### 🖆 Messaging Considerations

* Message ordering.
* Delivery guarantees.
* Duplicate messages.
* Idempotent consumers.
* Retry policies.
* Dead-letter queues.
* Message retention.
* Backpressure.
* Consumer scaling.
* Schema evolution.

# 🗁 Object and File Storage

Object storage provides durable storage for files and unstructured data.

Examples:

* Amazon S3.
* Azure Blob Storage.
* Google Cloud Storage.
* MinIO.

### 🖆 Storage Responsibilities

* Store uploaded files.
* Retrieve stored objects.
* Manage object metadata.
* Support access policies.
* Provide lifecycle management.
* Support versioning.
* Store backups and archives.

Common objects include:

* Images.
* Videos.
* Documents.
* Reports.
* Audio files.
* Application backups.
* Static assets.

### 🖆 Object Storage Architecture

```mermaid
flowchart TD
    A["Client"] --> B["Application API"]
    B --> C["Object Storage"]
    C --> D["Stored File"]
    B --> E["Database"]
    E --> F["File Metadata and Object Key"]
```

A common design stores file contents in object storage while storing metadata and object references in a database.

### 🖆 Direct Upload

For large files, applications can generate pre-signed upload URLs so clients can upload directly to object storage.

This reduces the need to route large file payloads through application servers.

### 🖆 Storage Considerations

* Access control.
* Encryption at rest and in transit.
* Object lifecycle policies.
* Versioning.
* Retention requirements.
* Backup and recovery.
* Upload size limits.
* Regional availability.
* Storage and data-transfer costs.

# 🗁 Search Engines and Indexes

Search engines provide specialized indexing and retrieval capabilities.

They are useful when traditional database queries are insufficient for complex search requirements.

Examples:

* Elasticsearch.
* OpenSearch.
* Apache Solr.
* Meilisearch.

### 🖆 Search Engine Responsibilities

* Index documents.
* Search text.
* Support relevance scoring.
* Provide filtering and faceting.
* Support autocomplete.
* Enable full-text search.
* Support selected analytical queries.

### 🖆 Search Architecture

```mermaid
flowchart TD
    A["Application"] --> B["Primary Database"]
    B --> C["Indexing Worker"]
    C --> D["Search Engine"]
    E["Client Search Request"] --> A
    A --> D
    D --> A
```

Search indexes are often updated asynchronously from the primary data store.

This means search results may temporarily lag behind database updates.

### 🖆 Search Considerations

* Indexing delay.
* Relevance configuration.
* Tokenization and analyzers.
* Data synchronization.
* Index storage.
* Query complexity.
* Search cluster availability.

A search engine should not automatically replace the primary transactional database.

# 🗁 Identity and Authentication Providers

Identity providers manage identities and support authentication workflows.

Examples:

* Keycloak.
* Auth0.
* Microsoft Entra ID.
* Amazon Cognito.
* Google Identity services.

### 🖆 Identity Provider Responsibilities

* User authentication.
* Identity management.
* Single sign-on.
* Multi-factor authentication.
* Token issuance.
* Federation with external identity systems.
* Password and credential policies.

### 🖆 Common Authentication Protocols

| Protocol | Purpose |
|---|---|
| OAuth 2.0 | Authorization framework |
| OpenID Connect | Authentication layer built on OAuth 2.0 |
| SAML 2.0 | Federated authentication and identity exchange |
| LDAP | Directory access protocol |

### 🖆 Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant I as Identity Provider
    participant A as API

    U->>C: Start login
    C->>I: Authentication request
    I->>U: Request credentials
    U->>I: Submit credentials
    I->>C: Return authorization result
    C->>A: Request with access token
    A->>A: Validate token and permissions
    A-->>C: Protected resource
```

### 🖆 Identity Considerations

* Token expiration.
* Token validation.
* Refresh token protection.
* Role-based access control.
* Permission management.
* Session revocation.
* Multi-factor authentication.
* Secure credential storage.

Authentication establishes identity. Authorization determines which actions that identity is permitted to perform.

# 🗁 Observability Components

Observability provides information about the internal state and behavior of a system through its external outputs.

The three primary observability signals are logs, metrics, and traces.

### 🖆 Logging Systems

Logs are timestamped records of application and infrastructure events.

Examples:

* Application errors.
* Authentication failures.
* HTTP request records.
* Database connection failures.
* Background job results.

Common logging platforms include:

* Elasticsearch and Kibana.
* OpenSearch Dashboards.
* Grafana Loki.
* Splunk.

Logs should contain useful contextual information without exposing passwords, access tokens, or other sensitive data.

### 🖆 Metrics Systems

Metrics are numerical measurements collected over time.

Examples:

* CPU utilization.
* Memory utilization.
* Request rate.
* Error rate.
* Response latency.
* Database connection count.
* Queue depth.

Examples of monitoring tools:

* Prometheus.
* Grafana.
* Datadog.
* New Relic.

### 🖆 Distributed Tracing

Distributed tracing follows a request as it travels through multiple services.

It helps identify where time is spent and where failures occur.

Examples:

* OpenTelemetry.
* Jaeger.
* Zipkin.
* Grafana Tempo.

### 🖆 Alerting Systems

Alerting systems notify operators when defined conditions are met.

Examples:

* High error rate.
* Unusual latency.
* Service unavailability.
* Queue backlog growth.
* Database storage exhaustion.

### 🖆 Observability Architecture

```mermaid
flowchart TD
    A["Application and Infrastructure"] --> B["Logs"]
    A --> C["Metrics"]
    A --> D["Traces"]
    B --> E["Observability Platform"]
    C --> E
    D --> E
    E --> F["Dashboards"]
    E --> G["Alerts"]
```

### 🖆 Observability Considerations

* Consistent correlation IDs.
* Structured logging.
* Metric cardinality.
* Trace sampling.
* Data retention.
* Alert quality.
* Sensitive-data filtering.
* Monitoring overhead.

# 🗁 Configuration and Secrets Management

Configuration defines how an application behaves in a particular environment.

Secrets are sensitive values used to authenticate or authorize access to protected resources.

### 🖆 Configuration Examples

* Application environment.
* Database hostname.
* Feature flags.
* API endpoints.
* Request timeout values.
* Logging levels.
* Cache settings.

### 🖆 Secrets Examples

* Database passwords.
* API keys.
* Private keys.
* Access tokens.
* TLS certificates.
* Signing keys.

### 🖆 Configuration Management

Common approaches include:

* Environment variables.
* Configuration files.
* Centralized configuration services.
* Feature flag platforms.

### 🖆 Secrets Management

Common tools include:

* HashiCorp Vault.
* AWS Secrets Manager.
* Azure Key Vault.
* Google Secret Manager.

### 🖆 Configuration and Secrets Flow

```mermaid
flowchart TD
    A["Application Startup"] --> B["Configuration Provider"]
    A --> C["Secrets Manager"]
    B --> D["Application Configuration"]
    C --> E["Secure Credentials"]
    D --> F["Running Application"]
    E --> F
```

### 🖆 Management Considerations

* Separate development, staging, and production configuration.
* Avoid committing secrets to source control.
* Apply least-privilege access.
* Rotate credentials regularly.
* Audit secret access.
* Support secure secret delivery.
* Avoid exposing secrets in logs.
* Define configuration validation rules.

# 🗁 Deployment and Infrastructure Components

Infrastructure components provide the environment in which applications execute.

They include compute resources, networking, containers, orchestration platforms, and deployment automation.

### 🖆 Compute Infrastructure

Compute resources execute application workloads.

Examples:

* Virtual machines.
* Physical servers.
* Cloud instances.
* Serverless compute.

Selection depends on workload characteristics, operational requirements, cost, and scaling needs.

### 🖆 Containers

Containers package applications and their runtime dependencies into portable execution units.

Docker is a widely used container platform.

A container image commonly includes:

* Application code.
* Runtime dependencies.
* System libraries.
* Startup instructions.
* Application configuration defaults.

Containers provide consistent execution environments across development, testing, and production.

### 🖆 Container Orchestration

Container orchestration manages the deployment and lifecycle of containers across infrastructure.

Kubernetes is a widely used orchestration platform.

Typical responsibilities include:

* Scheduling workloads.
* Managing container replicas.
* Performing health checks.
* Restarting failed containers.
* Managing service discovery.
* Supporting rolling deployments.
* Managing configuration and secrets.
* Scaling workloads.

### 🖆 CI/CD Components

Continuous Integration and Continuous Delivery or Deployment automate software delivery.

Common components include:

* Source code repositories.
* Build systems.
* Automated test runners.
* Container registries.
* Deployment pipelines.
* Infrastructure automation tools.

Examples include GitHub Actions, GitLab CI/CD, Jenkins, and Argo CD.

### 🖆 Infrastructure Architecture

```mermaid
flowchart TD
    A["Source Code Repository"] --> B["CI Pipeline"]
    B --> C["Build and Test"]
    C --> D["Container Registry"]
    D --> E["Deployment Pipeline"]
    E --> F["Container Platform"]
    F --> G["Running Application"]
```

### 🖆 Infrastructure Considerations

* Resource allocation.
* Autoscaling.
* Deployment strategy.
* Infrastructure as Code.
* Network segmentation.
* Disaster recovery.
* Monitoring.
* Platform availability.
* Operational complexity.
* Infrastructure cost.

# 🗁 How Components Work Together

Individual components provide limited value without effective integration.

A complete system architecture defines how components cooperate to deliver application functionality.

### 🖆 Typical Request Flow

Consider a user accessing an online shopping application.

The request may travel through the following components:

1. The browser resolves the application domain through DNS.
2. The CDN receives the request and serves eligible cached content.
3. The WAF inspects incoming traffic.
4. The load balancer distributes traffic.
5. The reverse proxy or API gateway routes the request.
6. The application server executes business logic.
7. The application checks the cache.
8. If necessary, the application queries the database.
9. The application returns a response.
10. Observability components collect operational information.

```mermaid
flowchart TD
    A["Browser or Mobile App"] --> B["DNS"]
    B --> C["CDN"]
    C --> D["WAF"]
    D --> E["Load Balancer"]
    E --> F["Reverse Proxy / API Gateway"]
    F --> G["Application Services"]
    G --> H["Distributed Cache"]
    H -->|Cache Miss| I["Database"]
    H -->|Cache Hit| J["Application Response"]
    I --> J
    J --> K["Client"]
    G -.-> L["Observability Platform"]
    E -.-> L
    I -.-> L
```

Not every system needs every component. A small application may use a simpler architecture, while a large distributed system may require additional layers.

### 🖆 Background Job Flow

Background processing moves time-consuming operations out of the synchronous request path.

For example, after a user places an order, the application may publish an event and return an order confirmation without waiting for email delivery or analytics processing.

```mermaid
flowchart TD
    A["Client Creates Order"] --> B["Order Service"]
    B --> C["Save Order to Database"]
    C --> D["Publish Order Event"]
    D --> E["Message Broker"]
    E --> F["Notification Worker"]
    E --> G["Inventory Worker"]
    E --> H["Analytics Worker"]
    F --> I["Email Provider"]
    G --> J["Inventory Database"]
    H --> K["Analytics Storage"]
```

### 🖆 Synchronous vs Asynchronous Communication

| Aspect | Synchronous | Asynchronous |
|---|---|---|
| Interaction | Caller waits for response | Caller can continue |
| Coupling | Often tighter temporal coupling | Lower temporal coupling |
| Latency | Includes downstream response time | Can return before processing completes |
| Failure handling | Propagates through request chain | Often handled through retries and queues |
| Complexity | Often simpler initially | Requires messaging and delivery management |
| Common use | Immediate validation and retrieval | Notifications, reports, and background jobs |

The correct communication style depends on whether the caller needs the result immediately.

# 🗁 Component Boundaries and Responsibilities

A component boundary defines which responsibilities belong to a particular part of the system.

Good boundaries reduce unnecessary dependencies and make systems easier to maintain.

### 🖆 Single Responsibility

Each component should have a clear primary responsibility.

For example:

* Authentication service manages identity verification.
* Order service manages order lifecycle.
* Payment service manages payment operations.
* Notification service delivers notifications.

A component should not become a general-purpose location for unrelated business logic.

### 🖆 Loose Coupling

Components should depend on stable interfaces rather than unnecessary implementation details.

Useful techniques include:

* API contracts.
* Message schemas.
* Dependency inversion.
* Event-based communication.
* Explicit module interfaces.

### 🖆 High Cohesion

Related functionality should remain close together.

For example, order validation, order state transitions, and order-related business rules generally belong within the order domain rather than being scattered across unrelated modules.

### 🖆 Dependency Direction

Dependencies should be intentional and manageable.

```mermaid
flowchart TD
    A["Presentation Layer"] --> B["Application Layer"]
    B --> C["Domain Layer"]
    B --> D["Infrastructure Interfaces"]
    E["Infrastructure Implementations"] --> D
```

The domain layer should avoid unnecessary dependencies on external infrastructure implementations.

# 🗁 Component Selection Trade-offs

Selecting a component requires balancing functional requirements, operational capabilities, and constraints.

### 🖆 Selection Criteria

| Criterion | Questions |
|---|---|
| Functionality | Does it support the required behavior? |
| Performance | Can it meet latency and throughput targets? |
| Scalability | Can it handle expected growth? |
| Reliability | What happens when it fails? |
| Security | Does it support required security controls? |
| Consistency | Does its data model match application requirements? |
| Maintainability | Can the team operate and maintain it? |
| Compatibility | Does it integrate with existing technologies? |
| Cost | What are infrastructure and operational costs? |
| Portability | Can it be moved between environments? |

### 🖆 Build vs Buy

A system component can be implemented internally or obtained as an external service.

| Approach | Advantages | Trade-offs |
|---|---|---|
| Build internally | Greater control and customization | Higher development and maintenance effort |
| Use managed service | Reduced operational burden | Provider dependency and service costs |
| Use open-source software | Flexibility and community ecosystem | Requires operational expertise |
| Use commercial software | Vendor support and integrated features | Licensing and vendor dependency |

The best choice is not necessarily the most feature-rich technology. It is the component that satisfies the requirements with an acceptable operational burden.

# 🗁 Failure Boundaries and Reliability

Every component introduces potential failure modes.

A system should be designed so that the failure of one component does not unnecessarily bring down unrelated functionality.

### 🖆 Common Component Failures

| Component | Possible Failure | Potential Impact |
|---|---|---|
| DNS | Resolution failure | Clients cannot locate services |
| CDN | Edge or origin connectivity failure | Content delivery disruption |
| Load balancer | Unavailable entry point | Requests cannot reach backends |
| Application server | Process crash | Request failures |
| Database | Instance unavailable | Data operations fail |
| Cache | Cache outage | Increased database load |
| Message broker | Message delivery interruption | Background processing delay |
| Object storage | Access failure | Files unavailable |
| Identity provider | Authentication outage | Users cannot authenticate |
| Observability platform | Telemetry ingestion failure | Reduced operational visibility |

### 🖆 Reliability Techniques

* Redundant infrastructure.
* Health checks.
* Timeouts.
* Controlled retries.
* Circuit breakers.
* Bulkheads.
* Graceful degradation.
* Failover.
* Backups.
* Disaster recovery.
* Queue-based buffering.

### 🖆 Avoiding Cascading Failures

A cascading failure occurs when one component failure causes additional components to fail.

For example:

1. A database becomes slow.
2. Application requests wait for database responses.
3. Application connections remain occupied.
4. Incoming requests accumulate.
5. Application instances become overloaded.
6. The entire service becomes unavailable.

Useful controls include connection limits, timeouts, bounded queues, circuit breakers, and load shedding.

# 🗁 Scaling Components

Different components require different scaling strategies.

| Component | Common Scaling Strategy |
|---|---|
| CDN | Expand edge distribution and cache capacity |
| Load balancer | Add capacity or multiple redundant instances |
| Application servers | Horizontal replication |
| Database | Read replicas, partitioning, sharding, vertical scaling |
| Cache | Increase memory or distribute cache workloads |
| Message broker | Increase broker capacity and partitioning |
| Background workers | Increase consumer instances |
| Object storage | Use scalable managed storage |
| Search engine | Add nodes and distribute indexes |

Scaling one component may expose another bottleneck.

For example, increasing application instances can increase database connection demand. Application scaling must therefore consider database connection limits and query capacity.

# 🗁 Security Across Components

Security should be implemented as a system-wide responsibility.

### 🖆 Network Security

* Use private networks for internal services.
* Restrict unnecessary inbound and outbound traffic.
* Apply firewall rules.
* Use TLS for communication.
* Separate public and private infrastructure.

### 🖆 Application Security

* Validate input on the server.
* Enforce authorization.
* Apply secure session management.
* Protect APIs with authentication.
* Limit request rates.
* Avoid exposing internal errors.

### 🖆 Data Security

* Encrypt sensitive data.
* Apply least-privilege database access.
* Protect backups.
* Manage database credentials securely.
* Define data retention policies.

### 🖆 Infrastructure Security

* Use trusted container images.
* Patch operating systems and dependencies.
* Restrict administrative access.
* Scan images and dependencies.
* Manage secrets securely.
* Audit infrastructure changes.

### 🖆 Defense in Depth

```mermaid
flowchart TD
    A["Internet"] --> B["Network Security"]
    B --> C["WAF"]
    C --> D["API Authentication"]
    D --> E["Application Authorization"]
    E --> F["Database Access Controls"]
    F --> G["Encrypted Data Storage"]
```

Each layer provides additional protection. No single component should be treated as the complete security solution.

# 🗁 Cost and Operational Considerations

Adding components increases both capability and operational complexity.

A distributed architecture may require additional infrastructure, monitoring, networking, maintenance, and specialist expertise.

### 🖆 Common Cost Categories

* Compute resources.
* Database storage and throughput.
* Network traffic.
* CDN requests and bandwidth.
* Object storage.
* Message broker capacity.
* Search infrastructure.
* Logging and monitoring ingestion.
* Managed service subscriptions.
* Backup and disaster recovery.

### 🖆 Operational Complexity

A system with many independently deployed components may require:

* Service discovery.
* Distributed tracing.
* Centralized logging.
* Configuration management.
* Deployment automation.
* Compatibility management.
* Incident response procedures.
* Dependency monitoring.

Use additional components when they solve a real requirement, not merely because they are popular technologies.

# 🗁 Practical Example: E-Commerce Architecture

Consider an online store that supports product browsing, customer accounts, order placement, payment processing, and notifications.

### 🖆 Component Inventory

| Component | Responsibility |
|---|---|
| Web frontend | Provides the shopping interface |
| Mobile application | Provides mobile shopping functionality |
| DNS | Resolves application domains |
| CDN | Delivers static assets |
| WAF | Filters malicious requests |
| Load balancer | Distributes application traffic |
| API gateway | Routes API requests |
| Authentication service | Manages customer identity |
| Product service | Manages product information |
| Order service | Manages order lifecycle |
| Payment service | Coordinates payment operations |
| Inventory service | Manages available stock |
| PostgreSQL | Stores transactional data |
| Redis | Caches frequently accessed information |
| Message broker | Distributes asynchronous events |
| Notification worker | Sends email and other notifications |
| Object storage | Stores product images and documents |
| Search engine | Provides product search |
| Observability platform | Collects logs, metrics, and traces |

### 🖆 Architecture Diagram

```mermaid
flowchart TD
    A["Web and Mobile Clients"] --> B["DNS and CDN"]
    B --> C["WAF"]
    C --> D["Load Balancer"]
    D --> E["API Gateway"]

    E --> F["Authentication Service"]
    E --> G["Product Service"]
    E --> H["Order Service"]
    E --> I["Payment Service"]
    E --> J["Inventory Service"]

    G --> K["Redis Cache"]
    K -->|Cache Miss| L["Product Database"]
    G --> M["Search Engine"]
    G --> N["Object Storage"]

    H --> O["Order Database"]
    H --> P["Message Broker"]
    I --> Q["External Payment Provider"]
    J --> R["Inventory Database"]

    P --> S["Notification Worker"]
    P --> T["Inventory Worker"]
    P --> U["Analytics Worker"]

    F -.-> V["Observability Platform"]
    G -.-> V
    H -.-> V
    I -.-> V
    J -.-> V
```

### 🖆 Order Processing Example

A typical order lifecycle may work as follows:

1. The customer browses products.
2. The product service retrieves product information from Redis or the product database.
3. The customer adds products to the shopping cart.
4. The order service validates the request.
5. The inventory service checks stock availability.
6. The payment service initiates payment with the payment provider.
7. The order service records the confirmed order.
8. An order event is published to the message broker.
9. Background workers handle notifications and additional processing.
10. Observability tools record the processing behavior.

This design separates business responsibilities and moves suitable non-critical operations into background processing.

### 🖆 Architectural Trade-offs

* A modular monolith may be simpler for an early-stage store.
* Independent services can support separate deployment and scaling requirements.
* Redis can reduce repeated database reads but introduces cache consistency concerns.
* A message broker improves asynchronous processing but introduces delivery and retry complexity.
* A search engine improves product discovery but requires index synchronization.
* Managed infrastructure reduces some operational work but introduces provider costs and dependencies.

The architecture should evolve according to actual workload, business needs, and operational maturity.

# 🗁 Component Design Checklist

Use this checklist when designing or reviewing a system.

### 🖆 Functional Responsibilities

* [ ] Every component has a clearly defined responsibility.
* [ ] Component interfaces are documented.
* [ ] Data ownership is understood.
* [ ] Communication patterns are defined.
* [ ] Dependencies are identified.
* [ ] Failure behavior is documented.

### 🖆 Scalability and Performance

* [ ] Expected traffic is understood.
* [ ] Potential bottlenecks are identified.
* [ ] Application scaling requirements are defined.
* [ ] Database capacity is considered.
* [ ] Caching opportunities are evaluated.
* [ ] Background processing requirements are identified.

### 🖆 Reliability

* [ ] Critical components have appropriate redundancy.
* [ ] Health checks are implemented.
* [ ] Timeouts and retry policies are configured.
* [ ] Failure isolation is considered.
* [ ] Backups and recovery procedures exist.
* [ ] Monitoring and alerting are configured.

### 🖆 Security

* [ ] Authentication and authorization are enforced.
* [ ] Network access is restricted.
* [ ] Sensitive data is protected.
* [ ] Secrets are managed securely.
* [ ] Internal communication is protected.
* [ ] Security events are logged appropriately.

### 🖆 Operations and Cost

* [ ] Deployment procedures are documented.
* [ ] Configuration is environment-specific.
* [ ] Logs, metrics, and traces are available.
* [ ] Infrastructure costs are estimated.
* [ ] Component ownership is assigned.
* [ ] Maintenance requirements are understood.

# 🗁 Common Design Mistakes

### 🖆 Using Too Many Components

Introducing unnecessary services, databases, brokers, and infrastructure layers increases complexity without necessarily improving the system.

Start with the smallest architecture that satisfies the requirements.

### 🖆 Treating the Cache as the Primary Database

Caches can lose data, evict entries, or become unavailable.

Critical persistent data should have an appropriate durable source of truth.

### 🖆 Ignoring Component Failure

Assuming every dependency is always available creates fragile systems.

Define timeouts, failure handling, and fallback behavior for important dependencies.

### 🖆 Creating Excessive Service Dependencies

When one request depends on many synchronous service calls, latency and failure probability can increase.

Reduce unnecessary dependencies and consider asynchronous communication where appropriate.

### 🖆 Ignoring Observability

Without logs, metrics, and traces, diagnosing distributed application failures becomes difficult.

Observability should be part of the architecture from the beginning.

### 🖆 Exposing Internal Components

Databases, message brokers, and internal administrative services should not be unnecessarily exposed to public networks.

Apply network segmentation and least-privilege access.

# 🗁 Summary

System components are the building blocks of software architecture.

Their responsibilities include:

* Clients initiate interactions.
* DNS resolves service names.
* CDNs accelerate content delivery.
* WAFs inspect and filter web traffic.
* Load balancers distribute incoming requests.
* Reverse proxies manage communication with backend servers.
* API gateways provide centralized API traffic management.
* Application servers execute business logic.
* Databases provide persistent data storage.
* Caches reduce repeated computation and data access.
* Message brokers coordinate asynchronous communication.
* Object storage manages files and unstructured data.
* Search engines provide specialized retrieval capabilities.
* Identity providers manage authentication workflows.
* Observability platforms provide operational visibility.
* Configuration and secrets systems manage runtime settings and credentials.
* Infrastructure platforms execute and manage workloads.

A good architecture assigns clear responsibilities, establishes stable communication interfaces, handles component failures, and balances performance, security, reliability, maintainability, and cost.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is a system component?
2. What is the difference between an application component and an infrastructure component?
3. What is the primary responsibility of DNS?
4. How does a CDN reduce application latency?
5. What is the difference between a reverse proxy and a forward proxy?
6. How does a load balancer improve availability?
7. What responsibilities does an API gateway typically handle?
8. What is the difference between relational and NoSQL databases?
9. Why are read replicas useful?
10. What is the difference between a local cache and a distributed cache?
11. What is the role of a message broker?
12. What is the difference between a queue and an event stream?
13. Why should file contents often be stored separately from database metadata?
14. Why might an application use a search engine?
15. What is the difference between authentication and authorization?
16. What are the three primary observability signals?
17. Why should secrets be managed separately from application source code?
18. What responsibilities does a container orchestration platform provide?
19. What is a cascading failure?
20. Why should an architecture avoid unnecessary components?

### 🖆 Practical Exercises

**Exercise: Design a URL Shortener**

Design an architecture for a URL-shortening service.

Identify the components required for:

* Creating short URLs.
* Redirecting users.
* Storing URL mappings.
* Caching frequently accessed URLs.
* Handling high traffic.
* Tracking click analytics.
* Monitoring application health.

Draw the architecture using Mermaid.

**Exercise: Design a File Upload System**

Design a system that allows users to upload and download large files.

Identify:

* Client components.
* Authentication provider.
* API gateway.
* Application service.
* Object storage.
* Metadata database.
* Background processing.
* Observability components.

Explain how the system handles large uploads without unnecessarily consuming application server resources.

**Exercise: Component Failure Analysis**

Consider a system with an application server, Redis cache, PostgreSQL database, and message broker.

Describe what happens when:

* Redis becomes unavailable.
* PostgreSQL becomes unavailable.
* The message broker stops accepting messages.
* An application instance crashes.
* A background worker becomes unresponsive.

For each failure, identify appropriate recovery and isolation strategies.

### 🖆 Practical Assignment

Create a component architecture document for a real or hypothetical application.

Your document should include:

* System purpose.
* Component inventory.
* Component responsibilities.
* Communication interfaces.
* Data ownership.
* Request flow.
* Background processing flow.
* Security boundaries.
* Failure scenarios.
* Scaling strategy.
* Monitoring strategy.
* Infrastructure cost considerations.

Use Mermaid diagrams for all architecture diagrams.
