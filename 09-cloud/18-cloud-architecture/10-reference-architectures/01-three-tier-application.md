# Three-Tier Application Architecture

Three-tier architecture is a software architecture pattern that separates an application into three logical layers:

* **Presentation tier:** Handles user interaction and displays information.
* **Application tier:** Processes business logic and application workflows.
* **Data tier:** Stores and manages application data.

Each tier has a distinct responsibility and communicates with the other tiers through defined interfaces.

Three-tier architecture is widely used for web applications, enterprise systems, e-commerce platforms, business applications, and cloud-native workloads.

In cloud environments, each tier can be deployed independently using virtual machines, containers, managed services, or serverless technologies.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain three-tier architecture.
* Understand the responsibilities of each tier.
* Design a cloud-based three-tier application.
* Understand communication between application tiers.
* Configure load balancing and auto-scaling.
* Design secure network boundaries.
* Select appropriate cloud services.
* Implement database connectivity.
* Understand high availability and disaster recovery.
* Deploy a three-tier application using infrastructure as code.
* Monitor and troubleshoot each tier.

# 🗁 Three-Tier Architecture Fundamentals

### 🖆 What Is Three-Tier Architecture?

Three-tier architecture separates an application into three independent logical tiers.

```mermaid
flowchart TD
    USER[User]
    PRESENTATION[Presentation Tier]
    APPLICATION[Application Tier]
    DATA[Data Tier]

    USER --> PRESENTATION
    PRESENTATION --> APPLICATION
    APPLICATION --> DATA
```

Each tier performs a specific responsibility.

| Tier | Responsibility | Example |
|---|---|---|
| Presentation | User interface and interaction | React frontend |
| Application | Business logic and processing | Node.js API |
| Data | Persistent storage | PostgreSQL database |

### 🖆 Tier vs Layer

The terms *tier* and *layer* are related but not identical.

**Layer** usually describes a logical separation within an application or codebase.

**Tier** usually describes a physical or deployment separation, such as different servers, containers, or infrastructure environments.

For example:

* A three-layer application may run on one server.
* A three-tier application may run on three separate infrastructure environments.
* A cloud application may use separate networks and managed services for each tier.

Three-tier architecture is commonly implemented with three logical layers and separate deployment tiers.

### 🖆 Why Use Three-Tier Architecture?

* Separation of concerns.
* Easier maintenance.
* Independent scaling.
* Improved security boundaries.
* Better testing.
* Reusable application components.
* Independent deployment.
* Simplified infrastructure management.
* Improved fault isolation.

### 🖆 Three-Tier vs Two-Tier Architecture

| Characteristic | Two-Tier | Three-Tier |
|---|---|---|
| Structure | Client and database | Presentation, application, data |
| Business logic | Often client-side or database-side | Application tier |
| Scalability | More limited | Independent tier scaling |
| Security | Client may access database directly | Database can remain private |
| Maintenance | Tighter coupling is common | Better separation of responsibilities |
| Complexity | Simpler | More infrastructure and coordination |

# 🗁 Presentation Tier

### 🖆 Presentation Tier Responsibilities

The presentation tier is responsible for interacting with users.

Typical responsibilities include:

* Rendering user interfaces.
* Collecting user input.
* Form validation.
* Displaying application results.
* Managing navigation.
* Sending requests to backend APIs.
* Handling user-facing errors.
* Maintaining frontend state.

The presentation tier should not contain sensitive business rules that must be enforced securely on the server.

### 🖆 Presentation Technologies

Common technologies include:

| Technology | Purpose |
|---|---|
| HTML | Document structure |
| CSS | Visual presentation |
| JavaScript | Browser behavior |
| React | Component-based frontend |
| Angular | Frontend application framework |
| Vue | Frontend application framework |
| Next.js | React-based application framework |
| Nginx | Static content delivery and reverse proxy |

### 🖆 Presentation Tier Architecture

```mermaid
flowchart TD
    USER[Browser or Mobile Client]
    DNS[DNS]
    CDN[Content Delivery Network]
    LB[Load Balancer]
    FRONTEND[Frontend Hosting]

    USER --> DNS
    DNS --> CDN
    CDN --> LB
    LB --> FRONTEND
```

### 🖆 Static vs Dynamic Content

Presentation content can be delivered in different ways.

**Static content:**

* HTML files.
* CSS files.
* JavaScript bundles.
* Images.
* Fonts.
* Other frontend assets.

**Dynamic content:**

* User-specific dashboards.
* Account information.
* Search results.
* Transaction history.
* Personalized content.

Static content can often be delivered through object storage and a CDN, while dynamic content typically requires backend API communication.

### 🖆 Presentation Tier Deployment Options

| Deployment Option | Description |
|---|---|
| Object storage | Hosts static frontend files |
| CDN | Distributes content globally |
| Virtual machine | Runs a web server |
| Container | Runs a frontend web server |
| Managed frontend hosting | Provides integrated frontend deployment |
| Kubernetes | Runs frontend containers in a cluster |

### 🖆 Frontend-to-Backend Communication

The frontend communicates with the application tier through APIs.

Common communication methods include:

* REST over HTTP.
* GraphQL over HTTP.
* WebSocket.
* Server-Sent Events.
* gRPC through suitable gateways or clients.

Example:

```javascript
async function getProducts() {
  const response = await fetch("/api/products");

  if (!response.ok) {
    throw new Error("Unable to retrieve products");
  }

  return response.json();
}
```

The frontend should use HTTPS and handle authentication, authorization responses, network failures, and API validation errors appropriately.

# 🗁 Application Tier

### 🖆 Application Tier Responsibilities

The application tier contains the application's business logic and processing capabilities.

Responsibilities include:

* Business rule enforcement.
* Authentication and authorization.
* Request validation.
* Data processing.
* Database operations.
* API implementation.
* Transaction management.
* Integration with external services.
* Application workflow orchestration.
* Error handling.

The application tier acts as the intermediary between the presentation and data tiers.

### 🖆 Application Tier Technologies

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express | Node.js web framework |
| NestJS | Structured Node.js framework |
| Django | Python web framework |
| FastAPI | Python API framework |
| Spring Boot | Java application framework |
| ASP.NET Core | .NET application framework |
| Laravel | PHP application framework |
| Go | Backend application development |

### 🖆 Application Tier Architecture

```mermaid
flowchart TD
    PRESENTATION[Presentation Tier]
    GATEWAY[API Gateway]
    LB[Application Load Balancer]

    subgraph APPLICATION["Application Tier"]
        APP1[Application Instance 1]
        APP2[Application Instance 2]
        APP3[Application Instance 3]
    end

    PRESENTATION --> GATEWAY
    GATEWAY --> LB
    LB --> APP1
    LB --> APP2
    LB --> APP3
```

### 🖆 Stateless Application Design

A stateless application instance does not depend on local memory or local disk to preserve user session state between requests.

Instead, session state can be stored in:

* Redis.
* A managed session store.
* A database.
* Signed tokens where appropriate.

Benefits include:

* Easier horizontal scaling.
* Flexible load balancing.
* Simpler instance replacement.
* Improved deployment flexibility.
* Better fault tolerance.

Example of a stateless API endpoint:

```javascript
app.get("/api/profile", authenticate, async (req, res) => {
  const user = await userRepository.findById(req.user.id);

  if (!user) {
    return res.status(404).json({
      message: "User not found"
    });
  }

  res.json(user);
});
```

The example assumes authentication middleware and a repository implementation are configured.

### 🖆 API Gateway

An API gateway provides a centralized entry point for application APIs.

Typical responsibilities include:

* Request routing.
* Authentication integration.
* Rate limiting.
* Request validation.
* TLS termination.
* API version routing.
* Request and response transformation.
* API observability.

```mermaid
flowchart TD
    CLIENT[Frontend]
    GATEWAY[API Gateway]

    USERS[User API]
    PRODUCTS[Product API]
    ORDERS[Order API]

    CLIENT --> GATEWAY
    GATEWAY --> USERS
    GATEWAY --> PRODUCTS
    GATEWAY --> ORDERS
```

For a traditional three-tier application, the gateway may route requests to a single backend application or multiple application services.

### 🖆 Application Configuration

Application configuration should be externalized from source code.

Common configuration includes:

* Database connection details.
* API endpoints.
* Environment identifiers.
* Feature flags.
* Logging levels.
* External service configuration.
* Authentication settings.

Sensitive configuration should be retrieved from a secret-management service rather than committed to source control.

# 🗁 Data Tier

### 🖆 Data Tier Responsibilities

The data tier stores and manages application information.

Responsibilities include:

* Persistent data storage.
* Query processing.
* Transaction management.
* Data integrity.
* Index management.
* Backup and recovery.
* Replication.
* Data access control.
* Database performance management.

The database should generally not be directly accessible from the public internet.

### 🖆 Data Tier Technologies

| Technology | Type |
|---|---|
| PostgreSQL | Relational database |
| MySQL | Relational database |
| Microsoft SQL Server | Relational database |
| Oracle Database | Relational database |
| MongoDB | Document database |
| Redis | In-memory data store |
| Amazon RDS | Managed relational database service |
| Azure SQL Database | Managed relational database service |
| Google Cloud SQL | Managed relational database service |

### 🖆 Data Tier Architecture

```mermaid
flowchart TD
    APPLICATION[Application Tier]
    DB_ENDPOINT[Private Database Endpoint]

    subgraph DATA["Data Tier"]
        PRIMARY[(Primary Database)]
        REPLICA[(Read Replica)]
        BACKUP[Backup Storage]
    end

    APPLICATION --> DB_ENDPOINT
    DB_ENDPOINT --> PRIMARY
    PRIMARY --> REPLICA
    PRIMARY --> BACKUP
```

### 🖆 Database Connection Management

The application tier connects to the database through a private network.

Connection configuration typically includes:

* Database hostname.
* Port.
* Database name.
* Username.
* Password or authentication mechanism.
* Connection timeout.
* Pool size.
* TLS settings.

Example PostgreSQL connection configuration:

```javascript
import pg from "pg";

const pool = new pg.Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT || 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  ssl: {
    rejectUnauthorized: true
  },
  max: 20,
  connectionTimeoutMillis: 5000
});

export default pool;
```

The application should validate required environment variables and use the database provider's recommended TLS configuration.

### 🖆 Database Connection Pooling

Connection pooling reuses database connections instead of establishing a new connection for every request.

Benefits include:

* Reduced connection overhead.
* Better resource utilization.
* Controlled concurrent connections.
* Improved application throughput.

The total connection capacity must account for all application instances.

For example, if five application instances each have a maximum pool size of 20:

\[
5 \times 20 = 100
\]

The application may attempt to establish up to 100 database connections.

This number must remain within the database's connection capacity, including connections used by administrators, background workers, and other applications.

### 🖆 Data Tier Security

* Keep databases in private subnets or private network environments.
* Restrict access to application security groups or network identities.
* Require encrypted connections.
* Use managed identities or securely stored credentials.
* Apply least-privilege database permissions.
* Enable database auditing.
* Encrypt backups.
* Configure automated backups.
* Monitor database access.

# 🗁 Complete Three-Tier Cloud Architecture

### 🖆 Logical Architecture

```mermaid
flowchart TD
    USER[Users]
    DNS[DNS]
    CDN[CDN]
    WAF[Web Application Firewall]
    LB[Public Load Balancer]

    FRONTEND[Presentation Tier]
    API[Application Tier]
    DB[(Data Tier)]

    USER --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> LB
    LB --> FRONTEND

    FRONTEND --> API
    API --> DB
```

### 🖆 Physical Cloud Architecture

A production deployment can use separate network zones for each tier.

```mermaid
flowchart TD
    INTERNET[Internet Users]
    DNS[DNS]
    CDN[CDN]
    WAF[Web Application Firewall]

    subgraph VPC["Cloud Virtual Network"]
        subgraph PUBLIC["Public Subnet"]
            LB[Public Load Balancer]
        end

        subgraph APP["Private Application Subnets"]
            APP1[Application Instance 1]
            APP2[Application Instance 2]
        end

        subgraph DATABASE["Private Database Subnets"]
            DB[(Managed Database)]
        end
    end

    INTERNET --> DNS
    DNS --> CDN
    CDN --> WAF
    WAF --> LB
    LB --> APP1
    LB --> APP2
    APP1 --> DB
    APP2 --> DB
```

### 🖆 Network Segmentation

A common deployment separates the tiers into network zones.

| Network Zone | Components | Internet Exposure |
|---|---|---|
| Public | Load balancer, ingress | Controlled |
| Private application | Backend application instances | No direct inbound public access |
| Private database | Database servers | No direct public access |
| Management | Administrative access and management tools | Restricted |

Network segmentation reduces the attack surface and limits unauthorized communication.

### 🖆 Traffic Flow

A typical request follows this sequence:

1. The user requests the application.
2. DNS resolves the application hostname.
3. CDN serves cached static content where possible.
4. The WAF evaluates incoming HTTP requests.
5. The load balancer forwards requests to the frontend or application entry point.
6. The presentation tier sends API requests to the application tier.
7. The application validates and processes the request.
8. The application connects to the data tier.
9. The database executes the required operation.
10. The application returns a response.
11. The presentation tier displays the result.

# 🗁 Cloud Provider Implementations

### 🖆 AWS Three-Tier Architecture

A possible AWS implementation includes:

| Tier | AWS Service |
|---|---|
| DNS | Route 53 |
| CDN | CloudFront |
| Web security | AWS WAF |
| Public load balancing | Application Load Balancer |
| Presentation | S3 or EC2 |
| Application | EC2, ECS, or EKS |
| Data | Amazon RDS |
| Secrets | AWS Secrets Manager |
| Monitoring | Amazon CloudWatch |
| Networking | Amazon VPC |

```mermaid
flowchart TD
    USERS[Users]
    ROUTE53[Route 53]
    CLOUDFRONT[CloudFront]
    WAF[AWS WAF]
    ALB[Application Load Balancer]
    APP[EC2 or ECS Application]
    RDS[(Amazon RDS)]

    USERS --> ROUTE53
    ROUTE53 --> CLOUDFRONT
    CLOUDFRONT --> WAF
    WAF --> ALB
    ALB --> APP
    APP --> RDS
```

### 🖆 Azure Three-Tier Architecture

A possible Azure implementation includes:

| Tier | Azure Service |
|---|---|
| DNS | Azure DNS |
| CDN and edge delivery | Azure Front Door |
| Web security | Azure Web Application Firewall |
| Load balancing | Application Gateway |
| Presentation | Static Web Apps or App Service |
| Application | App Service or AKS |
| Data | Azure SQL Database |
| Secrets | Azure Key Vault |
| Monitoring | Azure Monitor |
| Networking | Azure Virtual Network |

### 🖆 Google Cloud Three-Tier Architecture

A possible Google Cloud implementation includes:

| Tier | Google Cloud Service |
|---|---|
| DNS | Cloud DNS |
| CDN | Cloud CDN |
| Web security | Cloud Armor |
| Load balancing | Cloud Load Balancing |
| Presentation | Cloud Storage or Firebase Hosting |
| Application | Cloud Run or GKE |
| Data | Cloud SQL |
| Secrets | Secret Manager |
| Monitoring | Cloud Monitoring |
| Networking | Virtual Private Cloud |

### 🖆 Service Selection Considerations

Choose services based on:

* Application workload.
* Expected traffic.
* Availability requirements.
* Security requirements.
* Operational capabilities.
* Database compatibility.
* Performance.
* Cost.
* Regional availability.

A managed service can reduce operational responsibilities, but it does not eliminate the need for capacity planning, security configuration, monitoring, and recovery testing.

# 🗁 Scalability and Performance

### 🖆 Independent Tier Scaling

One of the main benefits of three-tier architecture is independent scaling.

For example:

* Increase frontend capacity when static content or web requests increase.
* Increase application instances when API traffic increases.
* Increase database resources when query workloads increase.

```mermaid
flowchart TD
    TRAFFIC[Increasing User Traffic]

    TRAFFIC --> FRONTEND[Scale Presentation Tier]
    TRAFFIC --> APPLICATION[Scale Application Tier]
    TRAFFIC --> DATABASE[Scale Data Tier]

    FRONTEND --> CDN[CDN and Frontend Instances]
    APPLICATION --> APP[Application Replicas]
    DATABASE --> DB[Database Capacity and Read Replicas]
```

### 🖆 Horizontal Scaling

Horizontal scaling adds more instances to a tier.

Example:

```mermaid
flowchart TD
    LB[Load Balancer]
    APP1[Application Instance 1]
    APP2[Application Instance 2]
    APP3[Application Instance 3]
    DB[(Database)]

    LB --> APP1
    LB --> APP2
    LB --> APP3

    APP1 --> DB
    APP2 --> DB
    APP3 --> DB
```

### 🖆 Auto-Scaling

Auto-scaling automatically adjusts application capacity according to configured metrics.

Common scaling metrics include:

* CPU utilization.
* Memory utilization.
* Request count.
* Request latency.
* Queue depth.
* Custom application metrics.

A scaling policy should include minimum and maximum capacity, cooldown or stabilization behavior, and suitable health checks.

### 🖆 Database Scaling

Database scaling may involve:

* Vertical scaling.
* Read replicas.
* Query optimization.
* Index optimization.
* Connection pooling.
* Caching.
* Partitioning.
* Database sharding where justified.

The database often becomes a bottleneck when the application tier scales faster than database capacity.

### 🖆 Caching

Caching reduces repeated database queries and improves response time.

Possible caching layers include:

* Browser cache.
* CDN cache.
* Application cache.
* Distributed cache.
* Database cache.

Example architecture:

```mermaid
flowchart TD
    APP[Application Tier]
    CACHE[(Redis Cache)]
    DB[(Primary Database)]

    APP --> CACHE
    CACHE -->|Cache Hit| RESPONSE[Return Cached Data]
    CACHE -->|Cache Miss| DB
    DB --> CACHE
    DB --> RESPONSE
```

Cache invalidation, expiration, consistency, and failure handling must be designed carefully.

# 🗁 High Availability and Disaster Recovery

### 🖆 High Availability Architecture

High availability reduces service interruption by eliminating unnecessary single points of failure.

A production architecture may include:

* Multiple availability zones.
* Multiple application instances.
* Load balancing.
* Database high availability.
* Health checks.
* Automated recovery.
* Redundant network components.

```mermaid
flowchart TD
    USERS[Users]
    LB[Load Balancer]

    subgraph AZ1["Availability Zone 1"]
        APP1[Application Instance]
        DB1[(Database Node)]
    end

    subgraph AZ2["Availability Zone 2"]
        APP2[Application Instance]
        DB2[(Standby Database Node)]
    end

    USERS --> LB
    LB --> APP1
    LB --> APP2

    DB1 --> DB2
    APP1 --> DB1
    APP2 --> DB1
```

The exact database failover and replication mechanism depends on the selected database service.

### 🖆 Health Checks

Health checks help determine whether application instances can receive traffic.

Common checks include:

* Process health.
* HTTP endpoint availability.
* Database connectivity.
* Dependency availability.
* Application readiness.
* Application liveness.

Separate readiness and liveness checks where the platform supports them.

A readiness failure should generally remove an instance from traffic without necessarily restarting it.

### 🖆 Disaster Recovery

Disaster recovery protects the application against major infrastructure or regional failures.

Common strategies include:

* Backup and restore.
* Pilot light.
* Warm standby.
* Multi-region deployment.

Define:

| Metric | Meaning |
|---|---|
| RTO | Maximum acceptable recovery time |
| RPO | Maximum acceptable data loss measured in time |

Example:

* RTO: 2 hours.
* RPO: 15 minutes.

These are example objectives, not guaranteed recovery results. Actual values must be validated through recovery testing.

# 🗁 Security Architecture

### 🖆 Security Boundaries

Apply different access policies to each tier.

| Tier | Security Controls |
|---|---|
| Presentation | HTTPS, WAF, secure headers, input validation |
| Application | Authentication, authorization, rate limiting, secure secrets |
| Data | Private networking, encryption, database permissions, auditing |

### 🖆 Network Access Rules

A simplified access policy:

| Source | Destination | Allowed Traffic |
|---|---|---|
| Internet | Public load balancer | HTTPS |
| Public load balancer | Application tier | Application port |
| Application tier | Database tier | Database port |
| Internet | Database tier | Denied |
| Internet | Application instances | Denied unless explicitly required |

Use security groups, firewall rules, network policies, or equivalent controls to enforce these boundaries.

### 🖆 Application Security

* Validate all input on the server.
* Use parameterized SQL queries.
* Enforce authorization on every protected operation.
* Protect authentication tokens.
* Apply rate limiting.
* Use secure session management.
* Avoid exposing stack traces.
* Maintain application dependencies.
* Log security-relevant events.

Example parameterized query:

```javascript
const result = await pool.query(
  "SELECT id, name, email FROM users WHERE id = $1",
  [userId]
);
```

### 🖆 Data Protection

* Encrypt data at rest.
* Encrypt connections in transit.
* Protect database credentials.
* Restrict database permissions.
* Enable automated backups.
* Test restore procedures.
* Apply retention policies.
* Monitor unusual data access.

# 🗁 Deployment and Infrastructure as Code

### 🖆 Deployment Strategy

A three-tier application can be deployed using:

* Virtual machines.
* Containers.
* Kubernetes.
* Managed application hosting.
* Serverless services.
* Infrastructure as code.

The deployment strategy should reflect application requirements and the team's operational capabilities.

### 🖆 Terraform Infrastructure Structure

Example project structure:

```text
three-tier-application/
├── terraform/
│   ├── modules/
│   │   ├── networking/
│   │   ├── presentation/
│   │   ├── application/
│   │   ├── database/
│   │   └── monitoring/
│   ├── environments/
│   │   ├── development/
│   │   ├── staging/
│   │   └── production/
│   ├── providers.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── main.tf
├── frontend/
├── backend/
├── database/
└── README.md
```

### 🖆 Infrastructure Deployment Workflow

```mermaid
flowchart TD
    CODE[Infrastructure Code]
    VALIDATE[Validate Configuration]
    PLAN[Generate Deployment Plan]
    REVIEW[Review Changes]
    APPLY[Apply Infrastructure]
    VERIFY[Verify Resources]
    DEPLOY[Deploy Application]
    TEST[Run Integration Tests]

    CODE --> VALIDATE
    VALIDATE --> PLAN
    PLAN --> REVIEW
    REVIEW --> APPLY
    APPLY --> VERIFY
    VERIFY --> DEPLOY
    DEPLOY --> TEST
```

### 🖆 CI/CD Workflow

A complete pipeline may include:

1. Source code checkout.
2. Dependency installation.
3. Static code analysis.
4. Unit tests.
5. Dependency and security scanning.
6. Frontend build.
7. Backend build.
8. Container image creation.
9. Image publishing.
10. Infrastructure validation.
11. Deployment.
12. Integration tests.
13. Health checks.
14. Deployment verification.

### 🖆 Deployment Strategies

| Strategy | Description |
|---|---|
| Rolling deployment | Gradually replaces existing instances |
| Blue-green deployment | Maintains separate old and new environments |
| Canary deployment | Releases to a small portion of traffic first |
| Recreate deployment | Stops the old version before starting the new one |

Choose a deployment strategy based on application availability requirements and database migration compatibility.

# 🗁 Monitoring and Troubleshooting

### 🖆 Monitoring Each Tier

| Tier | Metrics |
|---|---|
| Presentation | Page load time, frontend errors, CDN cache hit ratio |
| Application | Request rate, latency, error rate, CPU, memory |
| Data | Query latency, connection count, locks, storage, replication lag |

### 🖆 Distributed Tracing

Distributed tracing helps follow a request through different application components.

```mermaid
flowchart LR
    USER[User Request]
    FRONTEND[Presentation]
    API[Application API]
    SERVICE[Business Logic]
    DB[(Database)]

    USER --> FRONTEND
    FRONTEND --> API
    API --> SERVICE
    SERVICE --> DB
```

Each request should carry trace context so that operations can be correlated across components.

### 🖆 Common Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| Frontend unavailable | CDN, DNS, or hosting failure | Check DNS, CDN, and frontend health |
| API returns 502 | Backend unavailable or gateway issue | Check gateway and application logs |
| API returns 504 | Backend timeout | Inspect request duration and dependencies |
| Slow application | CPU, memory, or inefficient code | Review application metrics and traces |
| Database timeout | Connection exhaustion or slow queries | Inspect connection pools and database metrics |
| Database connection refused | Network or database configuration | Verify routing, firewall, endpoint, and status |
| Intermittent errors | Unhealthy instances or dependency failures | Review health checks and distributed traces |
| High latency | Network, database, or application bottleneck | Measure each tier independently |

### 🖆 Troubleshooting Workflow

```mermaid
flowchart TD
    ISSUE[Application Issue]
    CHECK_USER[Check User and Frontend]
    CHECK_NETWORK[Check DNS and Network]
    CHECK_LB[Check Load Balancer]
    CHECK_APP[Check Application]
    CHECK_DB[Check Database]
    ROOT[Identify Root Cause]
    FIX[Apply Correction]
    VERIFY[Verify Application]

    ISSUE --> CHECK_USER
    CHECK_USER --> CHECK_NETWORK
    CHECK_NETWORK --> CHECK_LB
    CHECK_LB --> CHECK_APP
    CHECK_APP --> CHECK_DB
    CHECK_DB --> ROOT
    ROOT --> FIX
    FIX --> VERIFY
```

Investigate using actual telemetry and dependency relationships rather than assuming that every user-facing error originates in the frontend.

# 🗁 Practical Labs

### 🖆 Lab: Design a Three-Tier Architecture

Create a logical architecture for a web application.

Requirements:

* Define presentation responsibilities.
* Define application responsibilities.
* Define data responsibilities.
* Select technologies for each tier.
* Draw the architecture using Mermaid.
* Document communication paths.

Deliverables:

* Architecture diagram.
* Technology selection matrix.
* Tier responsibility document.

### 🖆 Lab: Deploy a Three-Tier Application

Deploy a frontend, backend API, and database in a cloud environment.

Requirements:

* Deploy a frontend application.
* Deploy a backend API.
* Provision a managed database.
* Configure application-to-database connectivity.
* Configure environment variables.
* Test complete request flow.

Deliverables:

* Working application.
* Deployment configuration.
* Database connection configuration.
* Test results.

### 🖆 Lab: Implement Network Segmentation

Create separate public and private network zones.

Requirements:

* Create a virtual network.
* Configure public subnets.
* Configure private application subnets.
* Configure private database subnets.
* Restrict inbound and outbound access.
* Validate allowed communication.
* Verify that the database is not publicly reachable.

Deliverables:

* Network diagram.
* Subnet and CIDR plan.
* Security rules.
* Connectivity test report.

### 🖆 Lab: Configure Auto-Scaling

Configure application-tier horizontal scaling.

Requirements:

* Deploy multiple application instances.
* Configure a load balancer.
* Configure health checks.
* Define scaling metrics.
* Configure minimum and maximum instances.
* Generate controlled test traffic.
* Observe scaling behavior.

Deliverables:

* Auto-scaling configuration.
* Performance metrics.
* Scaling test results.

### 🖆 Lab: Configure Database High Availability

Implement a high-availability database deployment.

Requirements:

* Provision a supported managed database.
* Configure high availability.
* Enable automated backups.
* Configure database monitoring.
* Test a controlled failover.
* Validate application connectivity after recovery.

Deliverables:

* Database architecture.
* Backup configuration.
* Failover test report.
* Recovery observations.

### 🖆 Lab: Implement CI/CD

Create an automated deployment pipeline for the three tiers.

Requirements:

* Configure a source repository.
* Implement automated tests.
* Build frontend assets.
* Build backend artifacts or images.
* Deploy to a staging environment.
* Run integration tests.
* Promote an approved release to production.

Deliverables:

* Pipeline configuration.
* Build artifacts.
* Deployment logs.
* Test report.

### 🖆 Lab: Monitor and Troubleshoot the Application

Configure monitoring across all three tiers.

Requirements:

* Collect frontend performance metrics.
* Collect backend logs and metrics.
* Monitor database performance.
* Configure dashboards.
* Create alerts.
* Simulate an application failure.
* Trace a request through the system.

Deliverables:

* Monitoring architecture.
* Dashboard.
* Alert configuration.
* Troubleshooting report.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is three-tier architecture?
2. What are the responsibilities of the presentation tier?
3. What are the responsibilities of the application tier?
4. What are the responsibilities of the data tier?
5. What is the difference between a tier and a layer?
6. Why should the database remain private?
7. What is the purpose of an API gateway?
8. Why is stateless application design useful?
9. What is connection pooling?
10. How does horizontal scaling work?
11. Why should the three tiers be monitored independently?
12. What is network segmentation?
13. What is the purpose of a CDN?
14. How does a load balancer distribute requests?
15. What is database high availability?
16. What is the difference between RTO and RPO?
17. How does caching improve performance?
18. Why should application configuration be externalized?
19. What is the role of infrastructure as code?
20. What deployment strategies can be used for a three-tier application?

### 🖆 Practical Assignment

Design and implement a production-oriented three-tier cloud application for an online shopping platform.

The application should include:

**Presentation tier**

* Responsive frontend.
* Product catalog.
* User authentication interface.
* Shopping cart.
* Order management interface.

**Application tier**

* REST API.
* Authentication and authorization.
* Product management.
* Shopping cart operations.
* Order processing.
* Input validation.
* Business rule enforcement.

**Data tier**

* Relational database.
* Product records.
* User records.
* Orders.
* Transaction management.
* Automated backups.

**Infrastructure requirements**

* Public entry point.
* CDN and WAF where appropriate.
* Load balancing.
* Separate network zones.
* Private database connectivity.
* Application auto-scaling.
* High availability.
* Centralized logging and monitoring.
* Infrastructure as code.
* CI/CD deployment pipeline.

**Deliverables**

* Complete Mermaid architecture diagram.
* Tier responsibility matrix.
* Cloud service selection matrix.
* Network topology.
* IP addressing plan.
* Database schema.
* API specification.
* Infrastructure as code.
* CI/CD pipeline.
* Security policy.
* Monitoring dashboard.
* Disaster recovery plan.
* Deployment and testing documentation.

# 🗁 Summary

Three-tier architecture separates an application into presentation, application, and data tiers.

The presentation tier handles user interaction, the application tier enforces business logic and processes requests, and the data tier manages persistent information.

In cloud environments, these tiers can be deployed independently using managed services, virtual machines, containers, and serverless platforms.

A production-ready implementation combines network segmentation, secure communication, independent scaling, database high availability, automated deployment, monitoring, and disaster recovery.

The main architectural objective is to establish clear responsibilities and controlled communication between tiers while maintaining security, performance, reliability, and maintainability.
