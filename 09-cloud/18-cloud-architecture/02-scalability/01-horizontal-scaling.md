# Horizontal Scaling

Horizontal scaling is the process of increasing or decreasing the number of computing resources working together to handle a workload.

Instead of making one server more powerful, horizontal scaling adds more servers, containers, application instances, or service replicas.

It is also known as *scaling out* when capacity increases and *scaling in* when capacity decreases.

Horizontal scaling is a fundamental cloud architecture technique because it supports elastic capacity, workload distribution, fault tolerance, and high availability.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain horizontal scaling and its purpose.
* Understand scale-out and scale-in operations.
* Compare horizontal and vertical scaling.
* Understand load balancing and request distribution.
* Design stateless applications for horizontal scaling.
* Understand autoscaling policies and triggers.
* Identify scaling metrics and thresholds.
* Understand database and storage scaling challenges.
* Implement basic autoscaling concepts.
* Evaluate the benefits and limitations of horizontal scaling.

# 🗁 Horizontal Scaling Fundamentals

### 🖆 What Is Horizontal Scaling?

Horizontal scaling increases or decreases application capacity by adding or removing instances.

For example, an application initially runs on one server:

```text
Application
    |
    v
Server A
```

When traffic increases, additional servers are introduced:

```text
             Load Balancer
             /     |     \
            v      v      v
        Server A Server B Server C
```

Each server processes a portion of the incoming workload.

### 🖆 Scale Out

Scale out means adding more instances to increase capacity.

Example:

* Initial capacity: 2 application instances.
* Increased demand: 4 instances.
* Peak demand: 8 instances.

The load balancer distributes incoming requests across available instances.

### 🖆 Scale In

Scale in means removing unnecessary instances when demand decreases.

Example:

* Peak capacity: 8 instances.
* Normal demand: 4 instances.
* Low demand: 2 instances.

Scale-in reduces resource consumption and infrastructure costs.

### 🖆 Horizontal Scaling Lifecycle

```mermaid
flowchart TD
    START[Application Running]
    MONITOR[Monitor Workload]
    CHECK{Capacity Sufficient?}
    ADD[Add Instances]
    REMOVE[Remove Excess Instances]
    BALANCE[Distribute Traffic]
    HEALTH[Check Instance Health]

    START --> MONITOR
    MONITOR --> CHECK
    CHECK -->|No - Demand Increased| ADD
    CHECK -->|Excess Capacity| REMOVE
    CHECK -->|Yes| BALANCE
    ADD --> BALANCE
    REMOVE --> BALANCE
    BALANCE --> HEALTH
    HEALTH --> MONITOR
```

# 🗁 Horizontal Scaling Architecture

### 🖆 Basic Architecture

A typical horizontally scalable application includes:

* A traffic entry point.
* A load balancer.
* Multiple application instances.
* Shared or distributed data storage.
* Centralized logging.
* Health monitoring.
* An autoscaling mechanism.

```mermaid
flowchart TD
    USERS[Application Users]
    DNS[DNS]
    LB[Load Balancer]
    ASG[Autoscaling Group]
    APP1[Application Instance 1]
    APP2[Application Instance 2]
    APP3[Application Instance 3]
    CACHE[(Shared Cache)]
    DB[(Database)]
    STORAGE[(Object Storage)]
    MONITOR[Monitoring]

    USERS --> DNS
    DNS --> LB
    LB --> APP1
    LB --> APP2
    LB --> APP3

    APP1 --> CACHE
    APP2 --> CACHE
    APP3 --> CACHE

    APP1 --> DB
    APP2 --> DB
    APP3 --> DB

    APP1 --> STORAGE
    APP2 --> STORAGE
    APP3 --> STORAGE

    MONITOR -. Observes .-> ASG
    MONITOR -. Observes .-> APP1
    MONITOR -. Observes .-> APP2
    MONITOR -. Observes .-> APP3
```

### 🖆 Load Balancer

A load balancer distributes incoming traffic across multiple backend instances.

Its responsibilities may include:

* Request distribution.
* Health checks.
* Connection management.
* TLS termination.
* Traffic routing.
* Backend failover.
* Session persistence when required.

Common load-balancing algorithms include:

| Algorithm | Description |
|---|---|
| Round Robin | Distributes requests sequentially |
| Weighted Round Robin | Distributes requests according to configured weights |
| Least Connections | Selects the backend with fewer active connections |
| Weighted Least Connections | Considers connection count and backend weight |
| IP Hash | Uses client IP information to select a backend |
| Least Response Time | Selects a backend using response-time information |

The available algorithms depend on the load-balancing product and protocol.

### 🖆 Health Checks

Health checks determine whether an application instance can receive traffic.

Two common types are:

**Liveness check**

Determines whether an application process is running and should continue operating.

**Readiness check**

Determines whether an instance is ready to receive requests.

An instance may be alive but not ready because it is still loading configuration, initializing dependencies, or connecting to required services.

Example HTTP health endpoints:

```http
GET /health/live
GET /health/ready
```

A useful readiness endpoint should verify critical dependencies without becoming so expensive that frequent health checks create additional load.

# 🗁 Stateless Application Design

### 🖆 What Is a Stateless Application?

A stateless application does not depend on local instance memory to preserve important user or application state between requests.

Each request can be processed by any healthy application instance, provided that shared dependencies and required context are available.

This makes it easier to distribute requests across multiple instances.

### 🖆 Stateful vs Stateless Applications

| Stateful Application | Stateless Application |
|---|---|
| Stores session state locally | Stores session state externally or uses client-held tokens |
| May depend on a specific instance | Can use different instances |
| Requires session-aware routing or synchronization | Works naturally with load balancing |
| Scaling can be more complex | Scaling is generally easier |
| Instance failure may lose local state | Shared state can survive instance replacement |

### 🖆 Stateful Application Example

Consider a web application that stores user sessions in local memory.

```mermaid
flowchart TD
    USER[User]
    LB[Load Balancer]
    A[Server A - Session Stored Locally]
    B[Server B - No Session]
    C[Server C - No Session]

    USER --> LB
    LB --> A
    LB --> B
    LB --> C
```

If a user's next request reaches another instance, the session may not exist there.

Possible solutions include:

* Session persistence.
* Shared session storage.
* Distributed caching.
* Stateless authentication tokens.

### 🖆 Stateless Architecture Example

```mermaid
flowchart TD
    USER[User]
    LB[Load Balancer]
    A[Application Instance A]
    B[Application Instance B]
    C[Application Instance C]
    REDIS[(Shared Session Store)]
    DB[(Shared Database)]

    USER --> LB
    LB --> A
    LB --> B
    LB --> C

    A --> REDIS
    B --> REDIS
    C --> REDIS

    A --> DB
    B --> DB
    C --> DB
```

### 🖆 Externalizing Application State

Application state can be stored in shared services:

| State | Suitable Storage |
|---|---|
| User sessions | Redis or another distributed session store |
| User accounts | Relational or document database |
| Uploaded files | Object storage |
| Shopping cart | Redis or database |
| Background jobs | Message queue |
| Application configuration | Configuration service |
| Authentication tokens | Secure client-side token storage or identity service |

Sensitive state must be protected through appropriate encryption and access controls.

### 🖆 Session Management Strategies

Common approaches include:

**Distributed sessions**

Store session information in a shared service so every application instance can access it.

**Token-based authentication**

Use signed tokens to represent authenticated identity and claims. Validate tokens consistently across application instances.

**Sticky sessions**

Route a client to the same backend instance for a period of time.

Sticky sessions can help legacy applications, but they create instance affinity and do not eliminate the need for session recovery or shared state.

# 🗁 Autoscaling

### 🖆 What Is Autoscaling?

Autoscaling automatically adjusts the number of resources according to workload demand or configured schedules.

It helps maintain application capacity while reducing unnecessary resource consumption.

Autoscaling systems commonly use:

* Metrics.
* Thresholds.
* Scaling policies.
* Minimum capacity.
* Maximum capacity.
* Cooldown or stabilization periods.
* Health checks.

### 🖆 Autoscaling Components

| Component | Responsibility |
|---|---|
| Minimum capacity | Lowest permitted instance count |
| Maximum capacity | Highest permitted instance count |
| Desired capacity | Target instance count |
| Scaling metric | Measurement used for scaling |
| Scaling policy | Defines how capacity changes |
| Cooldown or stabilization | Prevents excessive repeated adjustments |
| Health checks | Identifies unhealthy instances |

### 🖆 Autoscaling Workflow

```mermaid
flowchart TD
    METRICS[Collect Workload Metrics]
    EVALUATE[Evaluate Scaling Policy]
    DECISION{Scaling Required?}
    OUT[Scale Out]
    IN[Scale In]
    WAIT[Wait for Stabilization]
    VERIFY[Verify Capacity and Health]

    METRICS --> EVALUATE
    EVALUATE --> DECISION
    DECISION -->|Demand Increased| OUT
    DECISION -->|Demand Decreased| IN
    DECISION -->|No Change| WAIT
    OUT --> WAIT
    IN --> WAIT
    WAIT --> VERIFY
    VERIFY --> METRICS
```

### 🖆 Metric-Based Autoscaling

Metric-based autoscaling adjusts capacity based on measured workload behavior.

Common metrics:

* CPU utilization.
* Memory utilization.
* Requests per second.
* Active connections.
* Request latency.
* Queue depth.
* Network throughput.
* Custom application metrics.

Example policy:

```text
Minimum instances: 2
Maximum instances: 10
Target CPU utilization: 60%

If CPU utilization remains above target:
    Add application instances.

If CPU utilization remains below target:
    Remove unnecessary instances.
```

CPU utilization alone may not represent application demand accurately. A queue-based or request-based metric may be more appropriate for some workloads.

### 🖆 Scheduled Autoscaling

Scheduled autoscaling changes capacity according to predictable demand patterns.

Example:

| Time | Desired Instances |
|---|---:|
| 06:00 | 2 |
| 08:00 | 4 |
| 10:00 | 6 |
| 18:00 | 4 |
| 23:00 | 2 |

Useful scenarios:

* Business-hour applications.
* Scheduled batch processing.
* Predictable traffic peaks.
* Seasonal workloads.

### 🖆 Predictive Autoscaling

Predictive autoscaling uses historical patterns and forecasting to prepare capacity before expected demand increases.

For example, an application may predict increased traffic at the beginning of each business day and provision additional instances in advance.

Predictive scaling works best when workloads have sufficiently stable and predictable demand patterns.

### 🖆 Scaling Policy Types

**Target tracking**

Maintains a selected metric near a target value.

**Step scaling**

Changes capacity according to the severity of a metric threshold.

**Simple scaling**

Applies a scaling action when a defined alarm triggers, typically with cooldown behavior.

**Scheduled scaling**

Changes capacity at specified times.

**Predictive scaling**

Uses historical demand patterns to forecast future capacity requirements.

# 🗁 Scaling Metrics and Capacity Planning

### 🖆 CPU Utilization

CPU utilization measures the percentage of available processor capacity currently in use.

Example:

```text
CPU utilization: 85%
Scaling target: 60%

Action:
Consider adding application instances.
```

High CPU utilization may indicate insufficient compute capacity, inefficient application code, or an unexpected workload.

### 🖆 Memory Utilization

Memory utilization measures the amount of memory consumed by an instance.

Memory-based scaling is important for applications that retain large amounts of data in memory.

Memory metrics may require an installed agent or application-level instrumentation.

### 🖆 Request Rate

Request rate measures how many requests an application receives during a time interval.

\[
RPS = \frac{Total\ Requests}{Time\ in\ Seconds}
\]

Example:

An application receives 12,000 requests in 60 seconds.

\[
RPS = \frac{12000}{60} = 200
\]

The average request rate is 200 requests per second.

### 🖆 Queue Depth

Queue depth measures the number of pending messages or jobs waiting for processing.

It is particularly useful for asynchronous workloads.

Example:

```text
Queue depth: 5,000 messages
Processing capacity: 100 messages/second
```

If incoming messages consistently exceed processing capacity, additional workers may be required.

### 🖆 Latency

Latency measures the time required to process a request.

Useful measurements include:

* Average latency.
* Median latency.
* 95th percentile latency.
* 99th percentile latency.

Percentile measurements are especially useful because averages can hide slow requests.

### 🖆 Capacity Estimation

A basic capacity estimate can be calculated using measured instance throughput.

Assume:

* One instance processes 100 requests per second.
* Expected workload is 500 requests per second.
* Target utilization is 70%.

Estimated instance count:

\[
N = \frac{Required\ Throughput}{Instance\ Capacity \times Target\ Utilization}
\]

\[
N = \frac{500}{100 \times 0.70}
\]

\[
N \approx 7.14
\]

Round up to 8 instances.

This is an initial estimate. Real capacity planning must also account for request complexity, dependencies, latency targets, failure tolerance, and load distribution.

# 🗁 Database Scaling Considerations

### 🖆 The Database Bottleneck

Horizontally scaling application servers does not automatically scale the database.

For example:

```mermaid
flowchart TD
    USERS[Users]
    LB[Load Balancer]
    APP1[Application 1]
    APP2[Application 2]
    APP3[Application 3]
    DB[(Single Database)]

    USERS --> LB
    LB --> APP1
    LB --> APP2
    LB --> APP3

    APP1 --> DB
    APP2 --> DB
    APP3 --> DB
```

As application capacity increases, database connections, CPU utilization, memory consumption, and I/O demand may also increase.

The database can become the system's limiting component.

### 🖆 Database Read Replicas

Read replicas distribute read operations across additional database instances.

Typical architecture:

```mermaid
flowchart TD
    APP[Application]
    ROUTER[Database Connection Router]
    PRIMARY[(Primary Database)]
    REPLICA1[(Read Replica 1)]
    REPLICA2[(Read Replica 2)]

    APP --> ROUTER
    ROUTER -->|Writes| PRIMARY
    ROUTER -->|Reads| REPLICA1
    ROUTER -->|Reads| REPLICA2

    PRIMARY -. Replication .-> REPLICA1
    PRIMARY -. Replication .-> REPLICA2
```

Benefits:

* Reduced read pressure on the primary.
* Increased read throughput.
* Improved read distribution.

Considerations:

* Replication lag.
* Read-after-write consistency.
* Additional cost.
* Connection management.
* Failover behavior.

### 🖆 Database Sharding

Sharding divides a dataset across multiple database nodes.

Each shard stores a portion of the total data.

Example:

```mermaid
flowchart TD
    APP[Application]
    ROUTER[Shard Router]
    S1[(Shard 1: Users 1-1000)]
    S2[(Shard 2: Users 1001-2000)]
    S3[(Shard 3: Users 2001-3000)]

    APP --> ROUTER
    ROUTER --> S1
    ROUTER --> S2
    ROUTER --> S3
```

Common shard keys include:

* Customer ID.
* Tenant ID.
* Geographic region.
* Account ID.

Poor shard-key selection can create hotspots and uneven data distribution.

### 🖆 Database Connection Pooling

Connection pooling reuses database connections instead of creating a new connection for every request.

This is important when many application instances are running.

Example:

```text
Application instances: 10
Connections per instance: 50

Potential total connections:
10 × 50 = 500
```

A connection pooler can help manage database connection limits, but pool size and workload concurrency must be configured carefully.

# 🗁 Horizontal Scaling for Containers

### 🖆 Container Replicas

Container platforms can run multiple replicas of an application.

Example Kubernetes Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-api
  template:
    metadata:
      labels:
        app: web-api
    spec:
      containers:
        - name: web-api
          image: example/web-api:1.0
          ports:
            - containerPort: 8080
```

This deployment requests three application replicas.

### 🖆 Kubernetes Horizontal Pod Autoscaler

The Horizontal Pod Autoscaler (HPA) adjusts the number of pod replicas based on observed metrics.

Example:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

Apply the configuration:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f hpa.yaml
```

Inspect autoscaling status:

```bash
kubectl get hpa
kubectl describe hpa web-api-hpa
kubectl get pods -l app=web-api
```

Kubernetes HPA requires an available metrics source, commonly the Kubernetes Metrics Server for resource metrics.

### 🖆 Cluster Autoscaling

The Cluster Autoscaler adjusts the number of worker nodes in a cluster according to scheduling demand and supported cloud-provider integration.

HPA and Cluster Autoscaler solve different problems:

| Mechanism | Responsibility |
|---|---|
| HPA | Adjusts application pod replicas |
| Cluster Autoscaler | Adjusts worker-node capacity |

A cluster may require additional nodes when existing nodes cannot accommodate newly created pods.

# 🗁 Horizontal Scaling in Cloud Providers

### 🖆 AWS Auto Scaling

AWS provides Auto Scaling capabilities for managing groups of resources.

Common components:

* Auto Scaling groups.
* Launch templates.
* Scaling policies.
* CloudWatch metrics.
* Elastic Load Balancing.
* Health checks.

Example AWS CLI command to inspect an Auto Scaling group:

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names web-app-asg
```

Example command to update desired capacity:

```bash
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name web-app-asg \
  --desired-capacity 4
```

### 🖆 Azure Virtual Machine Scale Sets

Azure Virtual Machine Scale Sets manage groups of virtual machines.

Capabilities include:

* Instance scaling.
* Autoscale rules.
* Load balancing integration.
* Health monitoring.
* Rolling upgrades.
* Instance replacement.

### 🖆 Google Compute Engine Managed Instance Groups

Google Cloud Managed Instance Groups manage groups of VM instances.

Capabilities include:

* Autoscaling.
* Autohealing.
* Instance templates.
* Load balancing integration.
* Regional distribution.
* Rolling updates.

# 🗁 Horizontal Scaling Challenges

### 🖆 Application State

Applications that store critical state locally may not work correctly when requests move between instances.

Solution:

* Externalize session storage.
* Use distributed caches.
* Use shared databases.
* Prefer stateless application design.

### 🖆 Data Consistency

Distributed application instances may access shared data concurrently.

Challenges include:

* Concurrent writes.
* Race conditions.
* Duplicate processing.
* Replication lag.
* Transaction conflicts.

Solutions:

* Database transactions.
* Optimistic locking.
* Distributed coordination where necessary.
* Idempotent operations.
* Appropriate consistency models.

### 🖆 Session Persistence

Sticky sessions may be necessary for some legacy applications.

However, they introduce operational complexity.

Prefer shared session storage or stateless authentication when appropriate.

### 🖆 Distributed Logging

Logs generated by multiple instances should be collected centrally.

Without centralized logging, troubleshooting distributed workloads becomes difficult.

### 🖆 Network Overhead

Additional instances increase network communication and may create pressure on:

* Load balancers.
* Databases.
* Service endpoints.
* Message brokers.
* External APIs.

### 🖆 Autoscaling Delays

Autoscaling is not instantaneous.

New instances may require time for:

* Provisioning.
* Operating system startup.
* Application initialization.
* Dependency connections.
* Health checks.

Sudden traffic spikes can exceed capacity before new instances become ready.

Solutions include:

* Minimum warm capacity.
* Scheduled scaling.
* Predictive scaling.
* Fast-starting application images.
* Request queues.
* Traffic admission control.

### 🖆 Scaling Limits

Cloud services often have quotas and service limits.

Examples:

* Maximum virtual machine instances.
* Regional CPU quotas.
* Load balancer capacity.
* Database connection limits.
* API request limits.

Capacity planning must account for these constraints.

# 🗁 Horizontal Scaling Best Practices

### 🖆 Application Design

* Prefer stateless application instances.
* Externalize shared state.
* Make operations idempotent where necessary.
* Use asynchronous processing for suitable workloads.
* Avoid local storage for important persistent data.
* Handle instance replacement gracefully.

### 🖆 Load Balancing

* Distribute requests across healthy instances.
* Configure meaningful health checks.
* Use appropriate routing algorithms.
* Monitor backend connection counts.
* Avoid unnecessary session affinity.
* Protect backend services from excessive traffic.

### 🖆 Autoscaling

* Define minimum and maximum capacity.
* Select workload-relevant scaling metrics.
* Use stabilization periods.
* Test scale-out and scale-in behavior.
* Maintain enough baseline capacity.
* Account for provisioning time.
* Monitor scaling events.

### 🖆 Data Layer

* Monitor database connection counts.
* Use connection pooling.
* Evaluate read replicas.
* Optimize database queries.
* Consider partitioning or sharding when justified.
* Understand consistency and replication behavior.

### 🖆 Operations

* Centralize logs and metrics.
* Use infrastructure automation.
* Test instance failure scenarios.
* Monitor scaling decisions.
* Review cloud service quotas.
* Measure actual capacity before selecting scaling thresholds.

# 🗁 Practical Labs

### 🖆 Lab: Design a Horizontally Scalable Web Application

Design a web application with:

* One load balancer.
* Three application instances.
* One shared database.
* One distributed cache.
* Centralized monitoring.

Create a Mermaid architecture diagram.

Explain how requests are distributed and how application state is maintained.

### 🖆 Lab: Calculate Instance Capacity

Assume:

* Each instance supports 150 requests per second.
* Expected peak traffic is 1,200 requests per second.
* Target utilization is 75%.

Calculate the required instance count.

Use:

\[
N = \frac{Required\ Throughput}{Instance\ Capacity \times Target\ Utilization}
\]

Determine the minimum number of instances needed to meet the target.

Then calculate the required capacity if one instance becomes unavailable.

### 🖆 Lab: Configure Kubernetes HPA

Deploy a simple application to Kubernetes.

Configure:

* Minimum replicas: 2.
* Maximum replicas: 8.
* CPU utilization target: 60%.

Inspect the HPA and observe how replica count changes under load.

### 🖆 Lab: Test Stateless Application Behavior

Create an application with at least two instances.

Store session information in a shared Redis instance or another distributed store.

Send requests through a load balancer and verify that the session remains available regardless of which application instance processes the request.

### 🖆 Lab: Simulate Instance Failure

Create a multi-instance application.

Perform these tests:

1. Verify that all instances receive traffic.
2. Stop one application instance.
3. Observe health-check behavior.
4. Confirm that traffic is routed to healthy instances.
5. Restore the failed instance.
6. Review logs and monitoring metrics.

Document the results.

### 🖆 Lab: Implement Autoscaling Strategy

Design an autoscaling policy with:

* Minimum capacity: 2.
* Maximum capacity: 10.
* Target CPU utilization: 60%.
* Scale-out when sustained demand exceeds the target.
* Scale-in when demand remains sufficiently low.

Explain how cooldown or stabilization periods prevent excessive scaling activity.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is horizontal scaling?
2. What is the difference between scale out and scale in?
3. Why is a load balancer important?
4. What is the difference between liveness and readiness checks?
5. Why are stateless applications easier to scale?
6. What is session persistence?
7. What is autoscaling?
8. Explain target tracking and step scaling.
9. Which metrics can trigger autoscaling?
10. Why can CPU utilization be an insufficient scaling metric?
11. What is a read replica?
12. What is database sharding?
13. What is the difference between Kubernetes HPA and Cluster Autoscaler?
14. Why can autoscaling fail to respond quickly to sudden traffic spikes?
15. What challenges arise when horizontally scaling stateful applications?
16. How does connection pooling help distributed applications?
17. Why is centralized logging important?
18. How can horizontal scaling improve availability?

### 🖆 Practical Assignment

Design a production-ready horizontally scalable architecture for an online application.

Your design must include:

* Load balancing.
* Multiple application instances.
* Stateless application behavior.
* Shared session storage.
* Database architecture.
* Autoscaling policies.
* Health checks.
* Centralized monitoring.
* Failure handling.
* Cost optimization.

Provide:

* Mermaid architecture diagram.
* Instance capacity calculation.
* Scaling policy configuration.
* Database scaling strategy.
* Failure scenario analysis.
* Operational monitoring plan.
* Security considerations.

# 🗁 Summary

Horizontal scaling increases or decreases application capacity by changing the number of instances rather than changing the size of an individual instance.

It is widely used in cloud environments to support changing workloads, distribute traffic, and improve availability.

Successful horizontal scaling requires more than adding servers. Applications should be designed for distributed execution, shared state, reliable load balancing, effective autoscaling, and coordinated data access.

When these architectural elements are designed together, horizontal scaling provides a flexible foundation for cloud-native and distributed applications.
