# Horizontal Scaling

Horizontal scaling is the process of increasing system capacity by adding more computing instances or machines and distributing workloads across them.

Instead of making one server more powerful, horizontal scaling allows an application to run across multiple servers or instances.

It is commonly used in distributed systems, cloud-native applications, web platforms, and microservices architectures.

# 🗁 Understanding Horizontal Scaling

Consider a web application initially running on a single application server.

As traffic increases, the server may become overloaded because of CPU, memory, network, or request-processing limitations.

Horizontal scaling addresses this by adding more application instances.

**Before horizontal scaling:**

```mermaid
flowchart TD
    A[Clients] --> B[Application Server]
    B --> C[Database]
```

**After horizontal scaling:**

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]

    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]

    C --> F[Database]
    D --> F
    E --> F
```

Multiple application instances share the workload instead of relying on a single server.

# 🗁 Scale Out and Scale In

Horizontal scaling has two primary operations.

**Scale out**

Adding more instances to increase available capacity.

```text
Before:
  2 Application Instances

Scale Out:
  Add 2 More Instances

After:
  4 Application Instances
```

**Scale in**

Removing instances when fewer resources are required.

```text
Before:
  6 Application Instances

Scale In:
  Remove 3 Instances

After:
  3 Application Instances
```

Scale-in operations should be graceful so that active requests and background jobs are not interrupted unnecessarily.

# 🗁 Horizontal Scaling Architecture

A horizontally scalable application commonly contains:

* Multiple application instances.
* A load balancer.
* Shared or externalized application state.
* Centralized data storage.
* Shared caching infrastructure.
* Monitoring and health checks.
* Deployment and orchestration mechanisms.

Example:

```mermaid
flowchart TD
    A[Users] --> B[Load Balancer]

    B --> C[Application Instance 1]
    B --> D[Application Instance 2]
    B --> E[Application Instance 3]

    C --> F[Shared Cache]
    D --> F
    E --> F

    C --> G[Database]
    D --> G
    E --> G

    C --> H[Message Queue]
    D --> H
    E --> H
```

The architecture allows application capacity to grow independently from other components, although shared dependencies may still become bottlenecks.

# 🗁 Stateless Application Instances

Stateless application instances are easier to distribute across multiple servers.

A stateless instance does not require previous requests to have been processed by that same instance.

For example, consider an authenticated API request.

If session information is stored only in the memory of Application Server 1, another server may not recognize the user's session.

A better approach is to store session information in a shared system such as Redis or a database.

```mermaid
flowchart TD
    A[Client] --> B[Load Balancer]

    B --> C[Application Server 1]
    B --> D[Application Server 2]

    C --> E[Shared Session Store]
    D --> E
```

Both instances can access the same session information.

Common approaches include:

* Stateless authentication using validated access tokens.
* Shared session storage.
* Externalized application state.
* Shared object storage.
* Centralized configuration.

Statelessness does not eliminate application state. It removes unnecessary dependence on individual application instances.

# 🗁 Load Balancing

A load balancer distributes incoming requests across available application instances.

It prevents all incoming traffic from being directed to a single server.

Common load-balancing strategies include:

* Round Robin.
* Weighted Round Robin.
* Least Connections.
* IP Hash.
* Least Response Time.

Example:

```mermaid
flowchart TD
    A[Incoming Requests] --> B[Load Balancer]

    B --> C[Server 1]
    B --> D[Server 2]
    B --> E[Server 3]

    C --> F[Response]
    D --> F
    E --> F
```

Load balancing is an important component of many horizontally scaled architectures.

# 🗁 Shared-Nothing Architecture

A shared-nothing architecture is a distributed computing design in which individual nodes operate with independent local resources.

Each node typically has its own:

* CPU.
* Memory.
* Operating system resources.
* Local storage.

Nodes communicate through a network rather than relying on shared physical memory.

```mermaid
flowchart TD
    A[Distributed System] --> B[Node 1]
    A --> C[Node 2]
    A --> D[Node 3]

    B --> E[Local CPU and Memory]
    C --> F[Local CPU and Memory]
    D --> G[Local CPU and Memory]
```

Shared-nothing designs can improve scalability by reducing resource contention between nodes.

However, shared-nothing does not mean that application data cannot be shared. Nodes may communicate with distributed databases, object storage, caches, or message brokers.

# 🗁 Session Management in Horizontal Scaling

Session management becomes important when requests can reach different application instances.

Consider this scenario:

1. A user logs in through Application Server 1.
2. The server stores session data in local memory.
3. The next request reaches Application Server 2.
4. Application Server 2 cannot find the session.
5. The user may be treated as unauthenticated.

Common solutions include:

**Shared session storage**

Store session data in Redis or a database accessible by every instance.

**Token-based authentication**

Use signed tokens that can be validated by multiple application instances without requiring instance-local session state.

**Sticky sessions**

Configure the load balancer to route a client to the same instance.

Sticky sessions can be useful in some architectures, but they introduce instance affinity and do not eliminate the need to consider instance failures and session recovery.

# 🗁 Shared Storage

Application instances may need access to the same files and persistent objects.

Local disk storage creates problems when requests move between servers.

For example, an uploaded image stored on Server 1 may not be available when a subsequent request reaches Server 2.

Common solutions include:

* Object storage.
* Shared network file systems.
* Centralized document storage.
* Distributed storage systems.

```mermaid
flowchart TD
    A[Application Server 1] --> C[Shared Object Storage]
    B[Application Server 2] --> C
    D[Application Server 3] --> C
```

Shared storage allows multiple instances to access the same persistent resources.

# 🗁 Database Considerations

Adding application instances increases the number of potential database connections and concurrent queries.

For example:

```text
Application Instance 1:
  Maximum 50 Database Connections

Application Instance 2:
  Maximum 50 Database Connections

Application Instance 3:
  Maximum 50 Database Connections

Total Potential Connections:
  150
```

If the database cannot handle this connection count, it may become the new bottleneck.

Important considerations include:

* Database connection pooling.
* Query optimization.
* Proper indexing.
* Connection limits.
* Transaction duration.
* Database read scaling.
* Write throughput.
* Database availability.

Horizontal scaling at the application layer does not automatically scale the database.

# 🗁 Graceful Shutdown

Graceful shutdown allows an application instance to stop accepting new work while completing or safely handing off existing work.

This is important during:

* Scale-in operations.
* Application deployments.
* Infrastructure maintenance.
* Container replacement.
* Instance failures.

A typical graceful shutdown process is:

```mermaid
flowchart TD
    A[Shutdown Signal] --> B[Stop Accepting New Requests]
    B --> C[Allow Active Requests to Finish]
    C --> D[Complete or Release Background Jobs]
    D --> E[Close Connections]
    E --> F[Terminate Instance]
```

Applications should also define a maximum shutdown duration so that termination cannot remain blocked indefinitely.

# 🗁 Health Checks

Health checks help infrastructure determine whether an application instance can receive traffic.

Common health checks include:

**Liveness check**

Determines whether the application process is alive and should continue running.

**Readiness check**

Determines whether the instance is ready to receive requests.

**Startup check**

Determines whether an application has completed its initialization process.

Example API endpoints:

```http
GET /health/live
GET /health/ready
GET /health/startup
```

Health checks should be designed carefully.

A readiness check may include critical dependency availability, but checking every optional external dependency can unnecessarily remove otherwise functional instances from service.

# 🗁 Distributed Coordination

When multiple application instances operate simultaneously, some operations require coordination.

Examples include:

* Scheduled jobs.
* Inventory updates.
* Payment processing.
* Distributed locks.
* Leader election.
* Duplicate message prevention.

Without proper coordination, multiple instances may execute the same operation unexpectedly.

Possible approaches include:

* Database constraints.
* Atomic database operations.
* Distributed locks.
* Idempotency keys.
* Queue-based work distribution.
* Leader election mechanisms.

Coordination should be introduced only where required because excessive synchronization can reduce scalability.

# 🗁 Idempotency

An operation is idempotent when repeating it produces the same intended result as performing it once.

This property is especially important in distributed systems where retries, network failures, and duplicate messages can occur.

For example, consider a payment request.

Without idempotency:

```text
Request 1:
  Charge customer $100

Retry:
  Charge customer $100 again

Result:
  Customer charged $200
```

With an idempotency key:

```text
Request:
  POST /payments
  Idempotency-Key: payment-123

First Attempt:
  Payment processed.

Retry:
  Existing result returned.

Result:
  Customer charged once.
```

Idempotency should be enforced through durable storage and concurrency-safe operations rather than relying only on application memory.

# 🗁 Horizontal Scaling with Containers

Containers make it easier to deploy multiple identical application instances.

A containerized application can be replicated across different hosts.

Example:

```mermaid
flowchart TD
    A[Container Orchestrator] --> B[Host 1]
    A --> C[Host 2]
    A --> D[Host 3]

    B --> E[Application Container]
    C --> F[Application Container]
    D --> G[Application Container]
```

Popular technologies include:

* Docker.
* Kubernetes.
* Amazon ECS.
* Amazon EKS.
* Nomad.

Container orchestration systems can manage instance placement, health monitoring, replacement, and scaling.

Containers do not automatically make an application horizontally scalable. Application state, dependencies, data access, and operational behavior still need to be designed appropriately.

# 🗁 Horizontal Scaling in Cloud Environments

Cloud platforms provide infrastructure for deploying and managing multiple application instances.

Common services include:

| Platform | Scaling Technology |
|---|---|
| AWS | EC2 Auto Scaling |
| Google Cloud | Managed Instance Groups |
| Microsoft Azure | Virtual Machine Scale Sets |
| Kubernetes | Horizontal Pod Autoscaler |
| Docker Swarm | Service Replicas |

These services help increase or decrease the number of running instances according to configured policies and workload metrics.

# 🗁 Advantages of Horizontal Scaling

**Increased capacity**

Multiple instances can process workloads concurrently.

**Improved fault tolerance**

A failure in one instance does not necessarily make the entire application unavailable.

**Flexible growth**

Additional instances can be deployed as demand increases.

**Resource distribution**

Workloads can be distributed across different machines.

**Independent replacement**

Individual instances can be replaced or updated without necessarily stopping the entire service.

**Cloud compatibility**

Horizontal scaling works naturally with many cloud and container orchestration platforms.

# 🗁 Disadvantages of Horizontal Scaling

**Architectural complexity**

Multiple instances introduce distributed-system concerns.

**State management**

Sessions and application state must be handled appropriately.

**Network communication**

Instances depend on network communication and shared services.

**Data consistency**

Distributed data access can introduce consistency challenges.

**Operational overhead**

Monitoring, deployment, orchestration, and troubleshooting become more complex.

**Shared dependency bottlenecks**

A centralized database or cache can limit overall capacity.

**Infrastructure costs**

More instances increase resource consumption and may increase operational costs.

# 🗁 Common Horizontal Scaling Anti-Patterns

**Local session dependency**

Storing critical session data only in local memory prevents requests from being freely distributed.

**Local file dependency**

Keeping important uploaded files only on an instance's local disk creates inconsistent access.

**Unbounded database connections**

Increasing application instances without controlling database connection usage can overwhelm the database.

**Duplicate background processing**

Multiple instances may execute the same scheduled task unless ownership or coordination is handled correctly.

**Assuming instances are permanent**

Distributed applications must tolerate instance replacement, restart, and failure.

**Scaling without observability**

Adding instances without monitoring can make performance problems harder to diagnose.

**Premature distribution**

Splitting a small application into many distributed components can create unnecessary complexity.

# 🗁 Practical Example: Scaling a Node.js API

Suppose an e-commerce application runs a Node.js API on one server.

Initially:

```text
Users:
  1,000

Application Instances:
  1

Database:
  1 PostgreSQL Instance

Traffic:
  100 requests/second
```

As the application grows, traffic increases to 2,000 requests per second.

The original server begins experiencing high CPU utilization and increasing response times.

A practical scaling process is:

**Step 1: Identify bottlenecks**

Use application monitoring and profiling to determine whether the problem is CPU, memory, database queries, or another dependency.

**Step 2: Optimize expensive operations**

Improve slow SQL queries, add appropriate indexes, and reduce unnecessary computation.

**Step 3: Externalize session state**

Move session storage to a shared system such as Redis or adopt suitable token-based authentication.

**Step 4: Make application instances replaceable**

Avoid relying on local files, local session state, or process-specific data.

**Step 5: Add application instances**

Deploy multiple Node.js instances.

**Step 6: Introduce load balancing**

Distribute incoming requests across healthy instances.

**Step 7: Address database pressure**

Evaluate connection pooling, query optimization, and read replicas where the workload supports them.

**Step 8: Move slow operations to background workers**

Use a message queue for tasks such as email delivery, report generation, and image processing.

Resulting architecture:

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]

    B --> C[Node.js API 1]
    B --> D[Node.js API 2]
    B --> E[Node.js API 3]

    C --> F[Redis]
    D --> F
    E --> F

    C --> G[PostgreSQL]
    D --> G
    E --> G

    C --> H[Message Queue]
    D --> H
    E --> H

    H --> I[Background Workers]
```

The system can now distribute API requests across multiple instances while managing shared state and background workloads separately.

# 🗁 Horizontal Scaling Checklist

* [ ] Application can run on multiple instances.
* [ ] Session state is externalized or safely tokenized.
* [ ] Important files are stored outside instance-local storage.
* [ ] Load balancing is configured.
* [ ] Health and readiness checks are implemented.
* [ ] Database connections are controlled.
* [ ] Background jobs support safe distributed execution.
* [ ] Critical operations are idempotent where necessary.
* [ ] Graceful shutdown is implemented.
* [ ] Instance failures are handled.
* [ ] Monitoring covers every application instance.
* [ ] Scaling behavior is tested under realistic workloads.
* [ ] Shared dependencies have sufficient capacity.
* [ ] Infrastructure costs are monitored.

# 🗁 Summary

Horizontal scaling increases system capacity by adding more application instances or machines.

It is particularly useful for applications that need flexible growth, distributed workload processing, and improved instance-level fault tolerance.

Successful horizontal scaling requires more than adding servers. Applications must handle shared state, distributed coordination, database connections, health checks, graceful shutdown, and instance failures.

The most effective horizontal scaling strategy combines stateless application design, load balancing, shared infrastructure, observability, and careful capacity planning.
