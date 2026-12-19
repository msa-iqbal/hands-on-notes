# Stateless Compute

Stateless compute is an application architecture in which individual compute instances do not maintain persistent application session state between requests.

Each request can be processed independently by any available application instance because the information required to process the request is provided by the request itself or retrieved from an external state-management system.

Stateless compute is a fundamental architectural pattern in cloud computing, distributed systems, microservices, serverless applications, and horizontally scalable infrastructure.

It allows compute instances to be replaced, replicated, scaled, and distributed across multiple availability zones without depending on locally stored session information.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain stateless compute architecture.
* Understand the difference between stateful and stateless applications.
* Identify application state and persistent data.
* Understand external state management.
* Design stateless application services.
* Understand stateless authentication.
* Apply stateless architecture to horizontal scaling.
* Understand stateless compute in cloud platforms.
* Implement a basic stateless application.
* Identify common stateless architecture challenges.

# 🗁 What Is Stateless Compute?

Stateless compute refers to compute resources that do not depend on locally retained application state between independent requests.

An application instance processes a request and does not need to remember previous requests from the same client.

For example, consider an API application running on three servers.

```mermaid
flowchart TD
    A["Client Request"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    B --> E["Application Instance 3"]
    C --> F["External Database"]
    D --> F
    E --> F
```

All application instances access shared external data.

The load balancer can send successive requests from the same client to different instances because no instance-specific session state is required.

# 🗁 Understanding Application State

Application state is information that an application maintains to represent its current condition or user activity.

Examples include:

* User authentication sessions.
* Shopping cart contents.
* User preferences.
* Workflow progress.
* Temporary application data.
* Uploaded file metadata.
* Transaction information.
* Background job status.

State can exist in several places:

| State Location | Example | Persistence |
|---|---|---|
| Process Memory | In-memory session | Lost when process exits |
| Local Disk | Local application file | Depends on storage lifecycle |
| Database | User records | Persistent |
| Distributed Cache | Redis session | Configurable |
| Object Storage | Uploaded documents | Persistent |
| Message Broker | Pending messages | Depends on broker configuration |
| Client | Signed authentication token | Client-managed |

Stateless compute does not mean an application has no state.

It means application state is not tied to an individual compute instance between requests.

# 🗁 Stateless vs Stateful Architecture

A stateful application maintains important session or application information within a specific instance.

A stateless application stores persistent or shared state outside the individual compute instance.

**Stateful Architecture**

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    C --> E["Local Session Data"]
    D --> F["Local Session Data"]
    E --> C
    F --> D
```

If a client session is stored in Instance 1, subsequent requests may need to return to that instance.

This creates a dependency on the availability of the original instance.

**Stateless Architecture**

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    B --> E["Application Instance 3"]
    C --> F["Shared State Store"]
    D --> F
    E --> F
```

All instances access the same external state store.

This allows requests to be processed by any healthy instance.

# 🗁 Comparison: Stateful vs Stateless

| Feature | Stateful Compute | Stateless Compute |
|---|---|---|
| Session Storage | Often local to instance | External or client-managed |
| Instance Dependency | Higher | Lower |
| Horizontal Scaling | More complex | Generally easier |
| Instance Replacement | May lose local state | Usually simpler |
| Load Balancing | May require affinity | Any healthy instance can process requests |
| Shared Storage | Optional or workload-dependent | Common for persistent shared state |
| Failure Recovery | Requires state recovery | Easier when external state remains available |
| Deployment | Can require session migration | Usually more flexible |

Stateful systems remain necessary for workloads that require persistent local processing state, specialized storage behavior, or tightly coordinated operations.

Stateless compute is not universally better; it is a design choice based on application requirements.

# 🗁 Request Independence

A stateless application should process each request without requiring information stored in a previous request's application-instance memory.

For example:

```http
GET /api/products/100 HTTP/1.1
Host: api.example.com
Authorization: Bearer ACCESS_TOKEN
```

The application receives all necessary request context through:

* URL parameters.
* HTTP headers.
* Request body.
* Authentication credentials.
* External data stores.
* Shared configuration.

The application can then process the request independently.

Request independence does not eliminate dependencies between business operations. It removes unnecessary dependence on the memory of a particular compute instance.

# 🗁 External State Management

Stateless applications commonly use external systems to store state.

Common options include:

**Relational Databases**

Store structured and transactional data.

Examples:

* PostgreSQL.
* MySQL.
* SQL Server.
* Amazon RDS.
* Azure SQL Database.
* Google Cloud SQL.

**Distributed Caches**

Store frequently accessed or temporary data.

Examples:

* Redis.
* Memcached.
* Amazon ElastiCache.
* Azure Managed Redis.
* Memorystore.

**Object Storage**

Store files and unstructured objects.

Examples:

* Amazon S3.
* Azure Blob Storage.
* Google Cloud Storage.

**Message Brokers**

Store and distribute asynchronous messages.

Examples:

* RabbitMQ.
* Apache Kafka.
* Amazon SQS.
* Google Cloud Pub/Sub.

Architecture:

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["Stateless Application"]
    C --> D["Relational Database"]
    C --> E["Distributed Cache"]
    C --> F["Object Storage"]
    C --> G["Message Broker"]
```

The compute layer can be scaled independently from the systems responsible for storing application data.

# 🗁 Stateless Authentication

Authentication is an important part of stateless application design.

Traditional session-based authentication commonly stores session information on the server.

A stateless authentication design can use signed tokens that carry identity and authorization-related claims.

A common example is JSON Web Token (JWT).

Example JWT payload:

```json
{
  "sub": "user-100",
  "role": "admin",
  "iat": 1796120000,
  "exp": 1796123600
}
```

A token typically contains three parts:

```text
Header.Payload.Signature
```

The application verifies the token signature and validates relevant claims before processing a request.

Typical validation includes:

* Signature verification.
* Issuer validation.
* Audience validation.
* Expiration validation.
* Not-before validation, when present.
* Algorithm restrictions.
* Authorization policy evaluation.

A signed JWT is not automatically encrypted. Its payload can generally be decoded by anyone who possesses the token.

Sensitive information should not be placed in an ordinary signed JWT unless its confidentiality is separately protected.

# 🗁 Session-Based vs Token-Based Authentication

| Feature | Session-Based | Token-Based |
|---|---|---|
| Session Storage | Server-side | Often carried by client |
| Server Memory Dependency | Depends on session architecture | Can be avoided |
| Shared Session Store | Common in distributed systems | Not always required |
| Revocation | Central session invalidation | Requires a revocation or short-lived-token strategy |
| Scaling | Requires shared sessions or affinity | Often easier |
| Token Size | Usually small session identifier | Can be larger |
| Security Considerations | Session protection and fixation | Token theft, validation, expiration |

Token-based authentication can simplify stateless compute, but it does not remove the need for authorization, token revocation strategies, and secure credential handling.

# 🗁 Stateless API Architecture

A stateless API processes requests without relying on previous application-instance interactions.

Example architecture:

```mermaid
flowchart TD
    A["Web or Mobile Client"] --> B["API Load Balancer"]
    B --> C["API Instance 1"]
    B --> D["API Instance 2"]
    B --> E["API Instance 3"]
    C --> F["Shared Database"]
    D --> F
    E --> F
    C --> G["Distributed Cache"]
    D --> G
    E --> G
```

Important characteristics include:

* Request-independent processing.
* External persistent data.
* Shared configuration.
* Centralized or distributed authentication.
* No required local session affinity.
* Horizontally scalable application instances.

RESTful API design commonly emphasizes stateless communication between clients and servers.

However, an API being REST-like does not automatically mean its entire infrastructure is stateless.

# 🗁 Stateless Web Application Architecture

A stateless web application can distribute incoming requests across multiple application servers.

Static assets may be served through object storage or a content delivery network.

Dynamic requests are routed to application instances.

```mermaid
flowchart TD
    A["Browser"] --> B["DNS"]
    B --> C["CDN / Edge"]
    C --> D["Application Load Balancer"]
    D --> E["Web Instance 1"]
    D --> F["Web Instance 2"]
    D --> G["Web Instance 3"]
    E --> H["Shared Database"]
    F --> H
    G --> H
    E --> I["Object Storage"]
    F --> I
    G --> I
```

This architecture allows application instances to be added or removed without moving user sessions between servers.

# 🗁 Stateless Compute and Horizontal Scaling

Stateless compute makes horizontal scaling easier because additional instances can process requests without requiring the migration of local session data.

For example:

```mermaid
flowchart TD
    A["Incoming Traffic"] --> B["Load Balancer"]
    B --> C["Application Instance 1"]
    B --> D["Application Instance 2"]
    B --> E["Application Instance 3"]
    E --> F["Auto Scaling"]
    F --> G["Application Instance 4"]
    C --> H["Shared State"]
    D --> H
    E --> H
    G --> H
```

When traffic increases:

1. Auto scaling launches additional instances.
2. New instances initialize application configuration.
3. Health checks verify readiness.
4. The load balancer registers healthy instances.
5. Requests are distributed across the available instances.

When traffic decreases, instances can be removed without losing locally stored user sessions because the shared state remains external.

# 🗁 Stateless Compute and Auto Scaling

Stateless compute is particularly useful for automatic scaling.

A typical auto scaling configuration defines:

* Minimum instance count.
* Desired instance count.
* Maximum instance count.
* CPU utilization target.
* Request count target.
* Scaling cooldown or stabilization behavior.
* Instance health checks.

The application should support graceful startup and shutdown.

New instances must be ready before receiving production traffic, and terminating instances should stop accepting new requests before shutting down.

# 🗁 Stateless Background Workers

Background workers can also be designed as stateless compute processes.

Instead of keeping job state in local memory, workers retrieve tasks from an external queue and persist results to a shared data store.

```mermaid
flowchart TD
    A["Application"] --> B["Message Queue"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker 3"]
    C --> F["Shared Database"]
    D --> F
    E --> F
```

Worker instances can be added or removed according to queue depth or processing demand.

Important design requirements include:

* Idempotent processing.
* Retry handling.
* Dead-letter queues.
* Durable job state.
* Visibility timeouts or message acknowledgments.
* Duplicate message handling.

Stateless workers should not assume that a message will be delivered exactly once unless the underlying system and processing design explicitly provide that guarantee.

# 🗁 Idempotency in Stateless Systems

Idempotency means that repeating an operation produces the same intended result as performing it once.

It is especially important in distributed systems because requests and messages may be retried.

Consider a payment API.

A client sends:

```http
POST /payments
Idempotency-Key: payment-12345
Content-Type: application/json
```

The server records the idempotency key and the result of the operation.

If the client retries the request with the same key, the application can return the existing result instead of charging the customer again.

Common techniques include:

* Idempotency keys.
* Unique database constraints.
* Transactional writes.
* Deduplication records.
* Message processing identifiers.

Idempotency is an important reliability property, but it must be implemented consistently across the relevant data operations.

# 🗁 Configuration Management

Stateless compute instances should obtain configuration from external or centralized configuration sources rather than depending on manual instance-specific changes.

Configuration may include:

* Database connection settings.
* API endpoints.
* Feature flags.
* Environment-specific settings.
* Logging configuration.
* Service discovery information.
* Secret references.

Examples of configuration systems include:

* AWS Systems Manager Parameter Store.
* AWS Secrets Manager.
* Azure App Configuration.
* Azure Key Vault.
* Google Cloud Secret Manager.
* Kubernetes ConfigMaps and Secrets.

Secrets should be handled separately from ordinary application configuration and protected through appropriate access controls.

# 🗁 File Uploads and Stateless Compute

Applications should avoid relying on files stored only on an individual compute instance.

Suppose a user uploads a document to Application Instance 1.

If the file exists only on that instance's local filesystem, a later request routed to Instance 2 may not be able to access it.

A better architecture stores uploaded files in external object storage.

```mermaid
flowchart TD
    A["Client Upload"] --> B["Application Instance"]
    B --> C["Object Storage"]
    C --> D["Persistent File"]
    A --> E["Later Request"]
    E --> F["Different Application Instance"]
    F --> C
    C --> F
```

Common approaches include:

* Direct client uploads using signed URLs.
* Application-mediated uploads to object storage.
* Shared network storage where appropriate.
* External metadata databases.

Temporary local files can still be used for processing, provided they are not treated as durable shared state.

# 🗁 Stateless Compute in Serverless Architecture

Serverless compute platforms commonly execute application code in managed execution environments.

Examples include:

* AWS Lambda.
* Azure Functions.
* Google Cloud Run functions.
* Google Cloud Run.

A function or container execution environment may be reused across requests, but developers should not depend on that reuse for durable application state.

Local memory and temporary filesystem data may disappear when the environment is replaced.

A typical architecture is:

```mermaid
flowchart TD
    A["Client Request"] --> B["API Gateway or HTTPS Endpoint"]
    B --> C["Serverless Compute"]
    C --> D["Managed Database"]
    C --> E["Object Storage"]
    C --> F["Message Queue"]
```

Serverless applications should persist important information in external systems.

# 🗁 Stateless Compute in AWS

AWS provides several services for deploying stateless compute workloads.

**Amazon EC2 Auto Scaling**

Runs application instances that can be added or removed automatically.

**Elastic Load Balancing**

Distributes incoming traffic across healthy targets.

**Amazon ECS**

Runs containerized applications using managed orchestration.

**Amazon EKS**

Runs Kubernetes workloads.

**AWS Lambda**

Executes event-driven functions.

**Amazon API Gateway**

Provides API endpoints and request management.

Example architecture:

```mermaid
flowchart TD
    A["Internet Clients"] --> B["Application Load Balancer"]
    B --> C["EC2 Auto Scaling Group"]
    C --> D["Stateless Application Containers"]
    D --> E["Amazon RDS"]
    D --> F["Amazon ElastiCache"]
    D --> G["Amazon S3"]
```

# 🗁 Stateless Compute in Azure

Azure supports stateless compute through several services.

**Azure Virtual Machine Scale Sets**

Runs scalable virtual machine workloads.

**Azure App Service**

Hosts web applications and APIs.

**Azure Container Apps**

Runs managed containerized applications.

**Azure Kubernetes Service**

Provides managed Kubernetes infrastructure.

**Azure Functions**

Runs event-driven application code.

Example architecture:

```mermaid
flowchart TD
    A["Clients"] --> B["Azure Application Gateway"]
    B --> C["Azure App Service"]
    C --> D["Azure SQL Database"]
    C --> E["Azure Managed Redis"]
    C --> F["Azure Blob Storage"]
```

# 🗁 Stateless Compute in Google Cloud

Google Cloud provides multiple services for stateless applications.

**Compute Engine Managed Instance Groups**

Runs scalable groups of virtual machine instances.

**Google Kubernetes Engine**

Runs containerized workloads through Kubernetes.

**Cloud Run**

Runs managed containers.

**Cloud Run Functions**

Executes event-driven functions.

**App Engine**

Hosts managed application workloads.

Example architecture:

```mermaid
flowchart TD
    A["Clients"] --> B["Application Load Balancer"]
    B --> C["Cloud Run"]
    C --> D["Cloud SQL"]
    C --> E["Memorystore"]
    C --> F["Cloud Storage"]
    C --> G["Pub/Sub"]
```

# 🗁 Challenges of Stateless Compute

Stateless architecture simplifies compute scaling but introduces other architectural considerations.

| Challenge | Description | Common Solution |
|---|---|---|
| External State Dependency | Applications depend on shared systems | Design reliable data services |
| Database Bottlenecks | Many instances access the same database | Connection pooling and database scaling |
| Cache Consistency | Distributed caches can become inconsistent | Define expiration and invalidation policies |
| Authentication | Tokens require secure validation | Use appropriate token verification |
| File Handling | Local files are not shared | Use object or shared storage |
| Network Dependency | Applications rely on external services | Use timeouts, retries, and circuit breakers |
| Distributed Transactions | Multiple systems must coordinate changes | Use sagas or transactional messaging |
| Duplicate Processing | Requests may be retried | Implement idempotency |
| Cold Starts | New instances need initialization | Optimize startup and capacity planning |
| Configuration Drift | Instances may have inconsistent settings | Use centralized configuration and immutable deployment |

# 🗁 Common Stateless Architecture Mistakes

**Storing Sessions in Local Memory**

This creates a dependency on a particular application instance.

**Using Local Files as Persistent Storage**

Files may disappear when instances are replaced.

**Ignoring Database Connection Limits**

Scaling application instances can create too many simultaneous database connections.

**Treating JWT as Encrypted Data**

Ordinary signed JWT payloads are not encrypted.

**Assuming Exactly-Once Message Processing**

Distributed message systems may deliver messages more than once.

**Ignoring Graceful Shutdown**

Requests may be interrupted when an instance is terminated.

**Making Every Dependency a Liveness Requirement**

Temporary dependency outages can trigger unnecessary application restarts.

# 🗁 Stateless Compute Best Practices

* Keep application instances replaceable.
* Avoid storing durable state in local process memory.
* Store persistent data in external systems.
* Use shared session storage when server-side sessions are required.
* Prefer stateless authentication when appropriate.
* Use signed tokens with proper validation.
* Store uploaded files in object storage or shared storage.
* Make background job processing idempotent.
* Use centralized configuration management.
* Separate secrets from ordinary configuration.
* Implement health and readiness checks.
* Configure graceful shutdown.
* Use connection pooling for databases.
* Apply timeouts and bounded retries.
* Monitor external dependency availability.
* Design for horizontal scaling.
* Test instance termination and replacement.
* Use infrastructure as code for consistent deployments.

# 🗁 Practical Lab: Build a Stateless Express API

This lab creates an Express API that stores data in an external database rather than relying on application-instance memory.

The example uses PostgreSQL as the shared state store.

**Step 1: Create the Project**

```bash
mkdir stateless-api
cd stateless-api
npm init -y
```

Install dependencies:

```bash
npm install express pg dotenv
```

**Step 2: Configure PostgreSQL**

Create a database:

```sql
CREATE DATABASE stateless_lab;
```

Connect to the database:

```bash
psql -d stateless_lab
```

Create a table:

```sql
CREATE TABLE notes (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Step 3: Configure Environment Variables**

Create `.env`:

```dotenv
PORT=3000
DATABASE_URL=postgresql://postgres:password@localhost:5432/stateless_lab
```

Use suitable local credentials. Do not commit real secrets to source control.

**Step 4: Create the Application**

Create `server.js`:

```javascript
require("dotenv").config();

const express = require("express");
const { Pool } = require("pg");

const app = express();

app.use(express.json());

const pool = new Pool({
    connectionString: process.env.DATABASE_URL
});

app.get("/health", async (req, res) => {
    try {
        await pool.query("SELECT 1");

        res.status(200).json({
            status: "healthy"
        });
    } catch {
        res.status(503).json({
            status: "unavailable"
        });
    }
});

app.get("/notes", async (req, res) => {
    try {
        const result = await pool.query(
            "SELECT * FROM notes ORDER BY id DESC"
        );

        res.json(result.rows);
    } catch {
        res.status(500).json({
            error: "Unable to retrieve notes"
        });
    }
});

app.post("/notes", async (req, res) => {
    const { title, content } = req.body;

    if (!title || !content) {
        return res.status(400).json({
            error: "Title and content are required"
        });
    }

    try {
        const result = await pool.query(
            `INSERT INTO notes (title, content)
             VALUES ($1, $2)
             RETURNING *`,
            [title, content]
        );

        res.status(201).json(result.rows[0]);
    } catch {
        res.status(500).json({
            error: "Unable to create note"
        });
    }
});

const port = process.env.PORT || 3000;

app.listen(port, () => {
    console.log(`API listening on port ${port}`);
});
```

**Step 5: Start the Application**

```bash
node server.js
```

**Step 6: Create a Note**

```bash
curl -X POST http://localhost:3000/notes \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Stateless Architecture",
    "content": "Application state is stored externally."
  }'
```

**Step 7: Retrieve Notes**

```bash
curl http://localhost:3000/notes
```

The application retrieves the records from PostgreSQL.

**Step 8: Restart the Application**

Stop the process and start it again:

```bash
node server.js
```

Retrieve the notes again:

```bash
curl http://localhost:3000/notes
```

The records remain available because they are stored in PostgreSQL rather than application memory.

**Step 9: Run Multiple Instances**

Start the application on different ports:

```bash
PORT=3001 node server.js
```

```bash
PORT=3002 node server.js
```

Both instances connect to the same PostgreSQL database.

Test both:

```bash
curl http://localhost:3001/notes
```

```bash
curl http://localhost:3002/notes
```

Both instances should retrieve the same persisted records.

For a real multi-instance deployment, configure a suitable process manager or container runtime, network access, database connection limits, and a load balancer.

**Step 10: Verify the Architecture**

Confirm that:

* Application instances do not store persistent notes locally.
* Multiple instances can access the same data.
* Restarting an instance does not remove database records.
* The application can scale horizontally.
* Health checks verify the required database dependency.

**Lab Outcome**

You have built a basic stateless API using Express and PostgreSQL, verified shared persistent state, and demonstrated how multiple application instances can process requests independently.

# 🗁 Knowledge Check

1. What is stateless compute?
2. Does stateless architecture mean an application has no state?
3. What is the difference between stateful and stateless compute?
4. Why does stateless architecture simplify horizontal scaling?
5. Why should persistent application data be stored externally?
6. What is external state management?
7. What is the role of a distributed cache?
8. How can JWT support stateless authentication?
9. Is a signed JWT automatically encrypted?
10. What is the difference between session-based and token-based authentication?
11. Why should application sessions not depend on local instance memory?
12. How can object storage support stateless applications?
13. Why is idempotency important in distributed systems?
14. How can a message broker support stateless workers?
15. Why is centralized configuration important?
16. How does stateless compute support auto scaling?
17. What happens to locally stored data when an ephemeral compute instance is replaced?
18. How does graceful shutdown improve stateless application reliability?
19. Why can database connection limits become a problem during scaling?
20. What is the difference between liveness and readiness?
21. How does stateless architecture benefit microservices?
22. What is a potential disadvantage of external state management?
23. How do AWS, Azure, and Google Cloud support stateless compute?
24. Why should applications not depend on serverless execution environments being reused?
25. How would you convert a stateful application into a stateless architecture?

# 🗁 Official Documentation

* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
* [AWS EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
* [AWS Lambda Execution Environment](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
* [Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)
* [Azure Architecture Center](https://learn.microsoft.com/azure/architecture/)
* [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
* [Google Cloud Run Documentation](https://cloud.google.com/run/docs)
* [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
* [JWT Introduction](https://www.rfc-editor.org/rfc/rfc7519)
* [REST Architectural Style](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
