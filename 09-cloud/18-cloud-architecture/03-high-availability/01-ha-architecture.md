# High Availability Architecture

High availability (HA) is an architectural approach that keeps applications, services, and infrastructure operational with minimal interruption, even when individual components fail.

A highly available system is designed to tolerate failures through redundancy, health monitoring, automated recovery, traffic distribution, and carefully planned infrastructure deployment.

Cloud platforms provide multiple mechanisms for building highly available systems, including multiple availability zones, load balancers, managed databases, replication, autoscaling, and automated failover.

High availability does not mean that failures never occur. It means that the architecture can continue providing its required services despite expected component failures.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain high availability and its importance.
* Understand availability percentages and downtime.
* Differentiate high availability from fault tolerance and disaster recovery.
* Understand redundancy and failure domains.
* Design multi-instance and multi-zone architectures.
* Understand load balancing and automated failover.
* Identify database high-availability strategies.
* Understand availability monitoring and health checks.
* Design availability targets using SLAs, SLOs, and SLIs.
* Evaluate common high-availability patterns and trade-offs.

# 🗁 High Availability Fundamentals

### 🖆 What Is High Availability?

High availability is the ability of a system to remain accessible and operational for a defined proportion of time.

An application with high availability is designed to minimize:

* Service interruptions.
* Unplanned downtime.
* Infrastructure failures.
* Application failures.
* Network disruptions.
* Recovery time.

For example, an application deployed on a single virtual machine may become unavailable if that machine fails.

A highly available architecture can deploy multiple application instances across separate failure domains so that traffic continues flowing when one instance becomes unavailable.

### 🖆 Availability Formula

Availability is commonly calculated as:

\[
Availability = \frac{Uptime}{Uptime + Downtime} \times 100
\]

Where:

* Uptime is the time a service is operational.
* Downtime is the time a service is unavailable.

Another representation is:

\[
Availability = \frac{Total\ Time - Downtime}{Total\ Time} \times 100
\]

### 🖆 Availability Levels

Availability targets are frequently expressed using percentages or nines.

| Availability | Approximate Annual Downtime |
|---|---:|
| 99% | 3 days, 15 hours, 36 minutes |
| 99.9% | 8 hours, 45 minutes, 36 seconds |
| 99.95% | 4 hours, 22 minutes, 48 seconds |
| 99.99% | 52 minutes, 34 seconds |
| 99.999% | 5 minutes, 15 seconds |

These figures assume a 365-day year and illustrate the maximum downtime corresponding to each availability percentage.

### 🖆 Availability Calculation Example

Assume an application operates for 30 days.

Total time:

\[
30 \times 24 \times 60 = 43200\ minutes
\]

Suppose the application experiences 30 minutes of downtime.

\[
Availability = \frac{43200 - 30}{43200} \times 100
\]

\[
Availability \approx 99.9306\%
\]

The application's availability for that period is approximately 99.93%.

### 🖆 Why High Availability Matters

High availability is important for systems where interruption can affect business operations.

Examples include:

* Banking platforms.
* E-commerce applications.
* Healthcare systems.
* Government services.
* SaaS platforms.
* Payment gateways.
* Communication systems.
* Enterprise applications.

Potential benefits include:

* Reduced service interruption.
* Improved user experience.
* Increased business continuity.
* Reduced operational impact of component failures.
* Better adherence to availability commitments.
* Improved customer confidence.

# 🗁 High Availability vs Related Concepts

### 🖆 High Availability vs Fault Tolerance

High availability focuses on minimizing downtime and restoring service quickly.

Fault tolerance focuses on continuing operation when components fail, potentially without interrupting service.

| Characteristic | High Availability | Fault Tolerance |
|---|---|---|
| Primary objective | Minimize downtime | Continue operation despite failures |
| Failure handling | Recovery or failover | Often immediate continuity |
| Redundancy | Commonly used | Often required at critical layers |
| Complexity | Moderate to high | Usually high |
| Cost | Depends on target | Can be significantly higher |
| Example | Database standby takes over after failure | Redundant processing continues without interruption |

A high-availability system may briefly interrupt service during failover. A fault-tolerant system aims to avoid such interruption for the failures it is designed to handle.

### 🖆 High Availability vs Disaster Recovery

High availability protects against component and localized infrastructure failures.

Disaster recovery (DR) prepares an organization to restore services after major disruptive events.

| Characteristic | High Availability | Disaster Recovery |
|---|---|---|
| Main purpose | Keep service available | Restore service after major disruption |
| Typical failure | Instance or zone failure | Regional or major infrastructure failure |
| Recovery approach | Redundancy and failover | Recovery environment and restoration |
| Recovery time | Usually short | Depends on recovery objectives |
| Data protection | Replication and backups | Backups and geographically separate copies |

A complete cloud architecture may use both HA and DR.

### 🖆 High Availability vs Scalability

High availability and scalability solve different problems.

* High availability reduces service interruption.
* Scalability adjusts capacity according to workload demand.

An application can be scalable but not highly available if all instances depend on one database server.

Likewise, an application can be highly available but unable to handle rapidly increasing traffic.

Production architectures often require both.

# 🗁 Redundancy and Failure Domains

### 🖆 What Is Redundancy?

Redundancy means providing additional components or resources so that a failure does not immediately make the entire system unavailable.

Examples include:

* Multiple application instances.
* Multiple load balancer nodes.
* Database replicas.
* Multiple network paths.
* Redundant storage.
* Multiple availability zones.

Redundancy must be designed across meaningful failure boundaries. Two servers in the same failure domain may fail together.

### 🖆 Active-Active Architecture

In an active-active architecture, multiple instances serve traffic simultaneously.

```mermaid
flowchart TD
    USERS[Users]
    LB[Load Balancer]
    A[Application Instance A]
    B[Application Instance B]
    C[Application Instance C]
    DB[(Shared Database)]

    USERS --> LB
    LB --> A
    LB --> B
    LB --> C

    A --> DB
    B --> DB
    C --> DB
```

Benefits:

* Traffic is distributed across instances.
* Capacity can be increased by adding instances.
* Remaining instances can serve traffic when one fails.
* Resources are actively used.

Considerations:

* Shared-state management.
* Concurrent data access.
* Consistent configuration.
* Health checks.
* Load-balancing behavior.

### 🖆 Active-Passive Architecture

In an active-passive architecture, one component handles normal traffic while another remains ready to take over.

```mermaid
flowchart TD
    USERS[Users]
    ROUTER[Traffic Router]
    ACTIVE[Active Application]
    PASSIVE[Standby Application]
    DB[(Database)]

    USERS --> ROUTER
    ROUTER --> ACTIVE
    ROUTER -. Failover .-> PASSIVE

    ACTIVE --> DB
    PASSIVE -. Standby Access .-> DB
```

Benefits:

* Clear primary and standby roles.
* Useful for systems that cannot operate multiple active writers.
* Can simplify certain recovery procedures.

Considerations:

* Standby resources may be underutilized.
* Failover may introduce downtime.
* Standby configuration must remain current.
* Data synchronization is essential.

### 🖆 Failure Domains

A failure domain is a group of resources that may be affected by the same failure event.

Examples:

| Failure Domain | Possible Failure |
|---|---|
| Process | Application crash |
| Instance | Virtual machine failure |
| Rack | Power or hardware failure |
| Availability zone | Localized infrastructure outage |
| Region | Regional cloud disruption |
| Provider | Cloud service or provider-wide disruption |

A high-availability design should avoid placing all critical components within one failure domain.

### 🖆 Redundancy Architecture

```mermaid
flowchart TD
    USERS[Users]
    DNS[DNS or Global Traffic Manager]
    LB[Regional Load Balancer]

    subgraph ZONE_A["Availability Zone A"]
        APP_A[Application Instance A]
        CACHE_A[Cache Node A]
    end

    subgraph ZONE_B["Availability Zone B"]
        APP_B[Application Instance B]
        CACHE_B[Cache Node B]
    end

    DB[(Highly Available Database)]

    USERS --> DNS
    DNS --> LB
    LB --> APP_A
    LB --> APP_B

    APP_A --> CACHE_A
    APP_B --> CACHE_B

    APP_A --> DB
    APP_B --> DB
```

# 🗁 Availability Zones and Regions

### 🖆 What Is an Availability Zone?

An availability zone (AZ) is an isolated infrastructure location within a cloud region.

A region commonly contains multiple availability zones with independent infrastructure and supporting connectivity.

Deploying application components across multiple zones can reduce the impact of localized infrastructure failures.

### 🖆 Single-Zone Architecture

```mermaid
flowchart TD
    USERS[Users]
    LB[Load Balancer]
    APP1[Application 1]
    APP2[Application 2]
    DB[(Database)]

    subgraph ZONE_A["Availability Zone A"]
        LB
        APP1
        APP2
        DB
    end

    USERS --> LB
    LB --> APP1
    LB --> APP2
    APP1 --> DB
    APP2 --> DB
```

This architecture contains multiple instances but remains exposed to a zone-level failure.

### 🖆 Multi-Zone Architecture

```mermaid
flowchart TD
    USERS[Users]
    LB[Regional Load Balancer]

    subgraph ZONE_A["Availability Zone A"]
        APP_A[Application Instance A]
    end

    subgraph ZONE_B["Availability Zone B"]
        APP_B[Application Instance B]
    end

    DB[(Multi-Zone Database)]

    USERS --> LB
    LB --> APP_A
    LB --> APP_B

    APP_A --> DB
    APP_B --> DB
```

Benefits:

* Better protection against localized infrastructure failure.
* Workload distribution across zones.
* More options for automated recovery.
* Improved service continuity.

Multi-zone deployment does not automatically guarantee availability. Dependencies such as DNS, identity, databases, storage, networking, and external services must also be considered.

### 🖆 Multi-Region Architecture

Multi-region architecture deploys services across separate geographic cloud regions.

It can protect against regional disruptions and support geographic performance requirements.

```mermaid
flowchart TD
    USERS[Global Users]
    GLOBAL[Global Traffic Manager]

    subgraph REGION_A["Region A"]
        LB_A[Regional Load Balancer]
        APP_A[Application Cluster A]
        DB_A[(Database A)]
        LB_A --> APP_A
        APP_A --> DB_A
    end

    subgraph REGION_B["Region B"]
        LB_B[Regional Load Balancer]
        APP_B[Application Cluster B]
        DB_B[(Database B)]
        LB_B --> APP_B
        APP_B --> DB_B
    end

    USERS --> GLOBAL
    GLOBAL --> LB_A
    GLOBAL --> LB_B

    DB_A -. Data Replication .-> DB_B
```

Multi-region architectures introduce additional challenges:

* Data replication latency.
* Data consistency.
* Cross-region network costs.
* Regional service differences.
* Traffic-routing complexity.
* Operational complexity.
* Conflict resolution for concurrent writes.

# 🗁 Load Balancing for High Availability

### 🖆 Load Balancer Role

A load balancer distributes incoming requests across healthy application instances.

For high availability, it can:

* Detect unhealthy backends.
* Stop routing requests to failed instances.
* Distribute traffic across zones.
* Support connection draining.
* Route traffic according to health and capacity.
* Provide a stable application entry point.

### 🖆 Health Checks

Health checks help identify whether a backend should receive traffic.

Common health-check types include:

**TCP health check**

Verifies that a network connection can be established to a configured port.

**HTTP health check**

Sends an HTTP request and evaluates the response.

**HTTPS health check**

Performs an HTTP health check over TLS.

**Application-level health check**

Verifies that the application can perform essential operations.

Example endpoints:

```http
GET /health/live
GET /health/ready
```

A readiness check should indicate whether the instance can safely receive production traffic.

### 🖆 Connection Draining

Connection draining allows existing requests or connections to complete before an instance is removed from service.

It is useful during:

* Instance replacement.
* Application deployment.
* Autoscaling.
* Maintenance operations.

Without connection draining, removing an instance may interrupt active requests.

### 🖆 Failover Routing

Failover routing directs traffic to an alternative healthy endpoint when the primary endpoint becomes unavailable.

```mermaid
flowchart TD
    USERS[Users]
    ROUTER[Traffic Router]
    PRIMARY[Primary Endpoint]
    BACKUP[Secondary Endpoint]
    HEALTH{Primary Healthy?}

    USERS --> ROUTER
    ROUTER --> HEALTH
    HEALTH -->|Yes| PRIMARY
    HEALTH -->|No| BACKUP
```

Failover may depend on health-check intervals, failure thresholds, DNS caching, connection behavior, and application recovery time.

# 🗁 High Availability for Applications

### 🖆 Stateless Application Instances

Stateless application instances make it easier to distribute traffic across multiple servers.

Important practices:

* Store sessions in shared storage.
* Avoid relying on local instance memory for persistent state.
* Store uploaded files in shared object storage.
* Use external configuration.
* Handle instance replacement safely.
* Make retryable operations idempotent where appropriate.

### 🖆 Application Replication

Run multiple copies of application services across separate instances or zones.

For example:

```mermaid
flowchart TD
    USERS[Users]
    LB[Load Balancer]
    APP1[API Instance 1]
    APP2[API Instance 2]
    APP3[API Instance 3]
    CACHE[(Shared Cache)]
    DB[(Database)]

    USERS --> LB
    LB --> APP1
    LB --> APP2
    LB --> APP3

    APP1 --> CACHE
    APP2 --> CACHE
    APP3 --> CACHE

    APP1 --> DB
    APP2 --> DB
    APP3 --> DB
```

Application replication should be combined with health checks, deployment controls, and centralized observability.

### 🖆 Graceful Degradation

Graceful degradation means preserving essential functionality when non-critical components fail.

For example, an e-commerce application may:

* Continue browsing products when recommendations are unavailable.
* Accept orders while temporarily disabling non-essential analytics.
* Serve cached content during a temporary dependency outage.
* Queue non-critical background tasks for later processing.

This approach helps preserve core business operations during partial failures.

### 🖆 Dependency Management

Applications depend on databases, caches, message brokers, identity services, and external APIs.

A highly available application must understand the availability and failure behavior of each dependency.

Useful techniques include:

* Timeouts.
* Bounded retries.
* Circuit breakers.
* Bulkheads.
* Fallback behavior.
* Connection pooling.
* Health monitoring.

# 🗁 High Availability for Databases

### 🖆 Database Replication

Database replication copies data from one database node to another.

It can support:

* Standby database availability.
* Read scaling.
* Disaster recovery.
* Data redundancy.
* Failover.

Replication can be synchronous or asynchronous.

**Synchronous replication**

The primary waits for confirmation from required replicas before considering a transaction committed, according to the configured replication protocol.

It can improve data durability across replicas but may increase write latency.

**Asynchronous replication**

The primary does not wait for every replica to acknowledge the transaction.

It can reduce write latency, but replicas may lag behind the primary.

### 🖆 Primary-Standby Database Architecture

```mermaid
flowchart TD
    APP[Application]
    PRIMARY[(Primary Database)]
    STANDBY[(Standby Database)]
    MONITOR[Health Monitoring]
    FAILOVER[Failover Controller]

    APP --> PRIMARY
    PRIMARY -. Replication .-> STANDBY

    MONITOR --> PRIMARY
    MONITOR --> STANDBY
    MONITOR --> FAILOVER

    FAILOVER -. Promotion .-> STANDBY
```

If the primary database fails, the standby may be promoted to become the new primary.

The exact failover behavior depends on the database engine and managed service.

### 🖆 Automatic Database Failover

Automatic failover detects a primary failure and promotes a suitable standby or replica.

A simplified process:

1. Monitor the primary database.
2. Detect a failure condition.
3. Confirm that the failure is not temporary or caused by a monitoring issue.
4. Select an eligible standby.
5. Promote the standby.
6. Redirect application connections.
7. Verify database availability.
8. Monitor replication and recovery status.

Failover mechanisms must prevent split-brain conditions, where multiple nodes incorrectly accept writes as primary.

### 🖆 Database Connection Recovery

After database failover, application connections may become invalid.

Applications should:

* Detect connection failures.
* Reconnect using bounded retry policies.
* Resolve the current database endpoint.
* Avoid retrying non-idempotent transactions blindly.
* Handle transient transaction errors.
* Monitor connection-pool health.

### 🖆 Managed Database High Availability

Managed database services can provide built-in high-availability features.

Examples include:

* Amazon RDS Multi-AZ deployments.
* Azure SQL high-availability architecture.
* Google Cloud SQL regional high availability.
* Managed database clusters with automated failover.

Features differ by database engine, service tier, deployment mode, and region.

Always verify whether a particular configuration provides standby failover, read replicas, synchronous replication, or cross-region recovery. These capabilities are not interchangeable.

# 🗁 High Availability for Storage

### 🖆 Storage Redundancy

Storage redundancy protects data against hardware or infrastructure failures.

Common techniques include:

* Replicated storage.
* Erasure coding.
* Distributed file systems.
* Storage snapshots.
* Object versioning.
* Cross-zone storage.
* Cross-region replication.

### 🖆 Object Storage Availability

Cloud object storage services commonly provide durable storage through internal redundancy.

Architectural considerations include:

* Storage service availability guarantees.
* Versioning.
* Object retention.
* Replication configuration.
* Access control.
* Recovery requirements.
* Application-level error handling.

Durability and availability are different properties. A highly durable object may still be temporarily inaccessible during a service or network interruption.

### 🖆 Storage Failover

Applications should be designed to handle temporary storage failures.

Possible approaches:

* Retry transient failures with bounded backoff.
* Queue writes for later processing when appropriate.
* Use replicated storage endpoints.
* Preserve operation identifiers.
* Monitor storage service health.

# 🗁 High Availability for Networking

### 🖆 Network Redundancy

Network redundancy provides alternative paths for communication.

Examples:

* Multiple network interfaces.
* Redundant routers.
* Redundant gateways.
* Multiple VPN tunnels.
* Multiple private connectivity paths.
* Highly available DNS services.
* Regional and global traffic managers.

### 🖆 High Availability Network Architecture

```mermaid
flowchart TD
    USERS[Users]
    DNS[DNS Service]
    GATEWAY[Highly Available Gateway]
    LB[Load Balancer]
    APP[Application Cluster]
    DB[(Database)]

    USERS --> DNS
    DNS --> GATEWAY
    GATEWAY --> LB
    LB --> APP
    APP --> DB
```

A production design should examine whether DNS, gateway, load balancer, and connectivity components have redundant deployment and independent failure handling.

### 🖆 DNS-Based Failover

DNS-based failover changes DNS responses according to endpoint health or routing policy.

Possible approaches:

* Failover routing.
* Weighted routing.
* Latency-based routing.
* Geographic routing.
* Multi-value responses.

DNS failover is affected by caching and TTL behavior. Existing client connections may continue using a failed endpoint until they reconnect or refresh resolution.

# 🗁 High Availability Monitoring

### 🖆 Availability Monitoring

Availability monitoring checks whether a service is reachable and functioning.

Monitoring methods include:

* Synthetic HTTP requests.
* TCP connection checks.
* Application health endpoints.
* External uptime monitoring.
* Transaction monitoring.
* Dependency checks.

### 🖆 Key Availability Metrics

| Metric | Purpose |
|---|---|
| Uptime percentage | Measures service availability |
| Error rate | Identifies failed requests |
| Request latency | Measures user-perceived response time |
| Health-check status | Identifies unhealthy instances |
| Failover duration | Measures recovery time during failover |
| Replication lag | Measures database synchronization delay |
| Failed connections | Identifies connection reliability issues |
| Recovery time | Measures time required to restore service |

### 🖆 Service-Level Indicators

A service-level indicator (SLI) is a quantitative measurement of service behavior.

Examples:

* Successful requests divided by total valid requests.
* Requests completed within a latency threshold.
* Successful synthetic transactions.
* Service availability over a measurement window.

### 🖆 Service-Level Objectives

A service-level objective (SLO) defines a target for an SLI.

Example:

```text
Service:
    Customer API

SLI:
    Percentage of successful valid requests

SLO:
    99.9% successful requests over a rolling 30-day window
```

An SLO should be meaningful to users and aligned with business requirements.

### 🖆 Service-Level Agreements

A service-level agreement (SLA) is a formal commitment between a service provider and customer.

It may define:

* Availability commitments.
* Measurement methods.
* Exclusions.
* Support obligations.
* Service credits.
* Incident procedures.

An SLA is not identical to an SLO. An SLO is an operational target, while an SLA is a contractual commitment.

### 🖆 Error Budgets

An error budget represents the amount of unreliability permitted by an SLO.

For a 99.9% availability target:

\[
Error\ Budget = 100\% - 99.9\% = 0.1\%
\]

Over a 30-day period:

\[
30 \times 24 \times 60 \times 0.001 = 43.2\ minutes
\]

The service has approximately 43.2 minutes of downtime budget for that period, assuming the SLO is measured using availability time.

Error budgets help teams balance reliability improvements with deployment and product-development speed.

# 🗁 High Availability Testing

### 🖆 Failure Injection

Failure injection deliberately introduces controlled failures to test system behavior.

Examples:

* Stop an application instance.
* Terminate a test virtual machine.
* Interrupt a network path.
* Disable a test database primary.
* Introduce artificial latency.
* Make a non-critical dependency unavailable.

Perform tests in controlled environments with defined recovery procedures.

### 🖆 Failover Testing

A failover test verifies that the system can switch to an alternative component.

A database failover test should verify:

1. Failure detection.
2. Standby promotion.
3. Application reconnection.
4. Data consistency.
5. Transaction recovery.
6. Monitoring and alerting.
7. Restoration of redundancy.

### 🖆 Chaos Engineering

Chaos engineering uses controlled experiments to understand system behavior under failure conditions.

Its purpose is to discover weaknesses before they affect real users.

Examples include:

* Randomly terminating application instances.
* Introducing network latency.
* Simulating dependency failures.
* Testing zone-level disruption.
* Testing resource exhaustion.

Chaos experiments should have explicit hypotheses, measurable outcomes, and abort conditions.

### 🖆 High Availability Test Workflow

```mermaid
flowchart TD
    PLAN[Define Failure Scenario]
    HYPOTHESIS[Define Expected Behavior]
    PREPARE[Prepare Test Environment]
    BASELINE[Capture Baseline Metrics]
    INJECT[Inject Controlled Failure]
    OBSERVE[Observe System Behavior]
    RECOVER[Verify Recovery]
    ANALYZE[Analyze Results]
    IMPROVE[Improve Architecture]

    PLAN --> HYPOTHESIS
    HYPOTHESIS --> PREPARE
    PREPARE --> BASELINE
    BASELINE --> INJECT
    INJECT --> OBSERVE
    OBSERVE --> RECOVER
    RECOVER --> ANALYZE
    ANALYZE --> IMPROVE
```

# 🗁 High Availability Design Patterns

### 🖆 Redundant Application Instances

Deploy multiple application instances behind a load balancer.

This protects against individual application-instance failure.

### 🖆 Multi-Zone Deployment

Deploy critical resources across multiple availability zones.

This reduces exposure to localized infrastructure failures.

### 🖆 Active-Passive Database

Use a primary database with a standby that can be promoted when the primary fails.

### 🖆 Active-Active Services

Run multiple active service instances that can process requests concurrently.

### 🖆 Health-Based Routing

Route requests only to endpoints that pass the configured health checks.

### 🖆 Circuit Breaker

A circuit breaker prevents repeated requests to a dependency that is consistently failing.

It typically has three states:

* Closed: requests are allowed.
* Open: requests are blocked temporarily.
* Half-open: a limited number of requests test recovery.

### 🖆 Bulkhead Pattern

The bulkhead pattern isolates resources so that failures in one workload do not exhaust resources required by other workloads.

For example, separate connection pools can prevent a slow external API from consuming all application database connections.

### 🖆 Queue-Based Load Leveling

Message queues absorb temporary workload spikes and allow workers to process tasks at a controlled rate.

This can protect downstream services from sudden traffic increases.

# 🗁 Common High Availability Challenges

### 🖆 Single Points of Failure

A single point of failure is a component whose failure can make the entire service unavailable.

Examples:

* One application server.
* One database without standby.
* One network gateway.
* One DNS dependency.
* One centralized authentication service without recovery.
* One shared storage endpoint without an appropriate availability strategy.

### 🖆 Split-Brain Conditions

Split-brain occurs when multiple nodes believe they are the active primary and accept conflicting writes.

Possible consequences:

* Data divergence.
* Conflicting updates.
* Inconsistent application behavior.
* Difficult recovery.

Use appropriate leader election, quorum, fencing, and database-native failover mechanisms.

### 🖆 Replication Lag

Asynchronous replication may leave standby or read-replica data behind the primary.

Applications must understand the consequences for:

* Read-after-write behavior.
* Failover data loss.
* Transaction visibility.
* Consistency guarantees.

### 🖆 Cascading Failures

A cascading failure occurs when one component's failure overloads other components, causing additional failures.

For example:

1. A database becomes slow.
2. Application requests remain open.
3. Application connection pools become exhausted.
4. Requests accumulate.
5. Load balancers detect unhealthy instances.
6. More traffic reaches the remaining instances.
7. The service becomes broadly unavailable.

Mitigation techniques include:

* Timeouts.
* Bounded retries.
* Circuit breakers.
* Bulkheads.
* Load shedding.
* Backpressure.
* Capacity reserves.

### 🖆 Cost and Complexity

High availability introduces additional infrastructure and operational requirements.

Costs may include:

* Additional instances.
* Standby databases.
* Cross-zone data transfer.
* Replication.
* Monitoring.
* Backup storage.
* Operational engineering.

Availability targets should be selected according to business impact rather than maximizing nines without justification.

# 🗁 High Availability Best Practices

### 🖆 Architecture

* Identify critical application components.
* Eliminate unnecessary single points of failure.
* Distribute critical resources across failure domains.
* Use multiple application instances.
* Select appropriate active-active or active-passive patterns.
* Design dependencies for failure handling.
* Separate high availability from disaster recovery requirements.

### 🖆 Infrastructure

* Use multi-zone deployment where supported.
* Configure health checks.
* Automate failover where appropriate.
* Maintain sufficient spare capacity.
* Use redundant network paths.
* Review cloud service quotas.
* Validate managed-service availability features.

### 🖆 Data

* Select an appropriate replication strategy.
* Understand replication lag.
* Test database failover.
* Maintain independent backups.
* Verify recovery procedures.
* Avoid unsafe retry behavior for write operations.

### 🖆 Operations

* Define SLIs and SLOs.
* Monitor availability continuously.
* Alert on meaningful failure conditions.
* Test failover regularly.
* Maintain incident-response procedures.
* Document dependencies and recovery sequences.
* Review error budgets.
* Record lessons from failures.

# 🗁 Practical Labs

### 🖆 Lab: Design a Multi-Zone Web Application

Design an application deployed across two availability zones.

Include:

* Regional load balancer.
* At least two application instances.
* Shared database.
* Health checks.
* Centralized logging.
* Monitoring.

Create a Mermaid architecture diagram.

Explain what happens when one zone becomes unavailable.

### 🖆 Lab: Calculate Availability

An application operates for 90 days and experiences 75 minutes of downtime.

Calculate its availability.

Use:

\[
Availability = \frac{Total\ Time - Downtime}{Total\ Time} \times 100
\]

Compare the result with 99.9% and 99.95% targets.

### 🖆 Lab: Configure Application Health Checks

Deploy a test web application with:

```http
GET /health/live
GET /health/ready
```

Configure a load balancer or orchestration platform to use the readiness endpoint.

Stop one application instance and verify that it stops receiving new traffic.

### 🖆 Lab: Test Database Failover

Use a test environment with a primary and standby database.

Perform the following:

1. Record the current primary.
2. Confirm replication health.
3. Stop or isolate the primary using a supported test procedure.
4. Observe failover behavior.
5. Verify application reconnection.
6. Validate data consistency.
7. Restore the required redundancy.

Record failover duration and any data loss or transaction errors.

### 🖆 Lab: Identify Single Points of Failure

Review a sample three-tier application architecture.

Identify potential single points of failure in:

* Web tier.
* Application tier.
* Database tier.
* Network layer.
* Storage layer.
* Identity services.
* Monitoring infrastructure.

Propose a mitigation for each identified weakness.

### 🖆 Lab: Define an Availability SLO

Define an availability SLO for a sample API.

Include:

* Service-level indicator.
* Availability target.
* Measurement window.
* Error budget.
* Monitoring method.
* Alerting threshold.

Calculate the permitted downtime for the selected measurement window.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is high availability?
2. How is availability calculated?
3. What is the difference between 99.9% and 99.99% availability?
4. What is redundancy?
5. What is a failure domain?
6. Explain active-active architecture.
7. Explain active-passive architecture.
8. Why is multi-zone deployment useful?
9. What is the difference between high availability and disaster recovery?
10. What is fault tolerance?
11. How does a load balancer improve availability?
12. What is connection draining?
13. Explain synchronous and asynchronous database replication.
14. What is automatic database failover?
15. What is split-brain?
16. What are SLI, SLO, and SLA?
17. What is an error budget?
18. How does a circuit breaker improve resilience?
19. What is cascading failure?
20. Why should high-availability architectures be tested regularly?

### 🖆 Practical Assignment

Design a highly available cloud architecture for a production e-commerce application.

The system must include:

* Global or regional traffic entry.
* Multi-zone application deployment.
* Load balancing.
* Health checks.
* Database high availability.
* Cache availability.
* Redundant network connectivity.
* Centralized monitoring.
* Automated failover.
* Backup and disaster recovery integration.

Provide:

* Mermaid architecture diagram.
* Availability target and calculation.
* Failure-domain analysis.
* Database replication strategy.
* Application failover strategy.
* SLI and SLO definitions.
* Monitoring and alerting plan.
* Failure-injection test plan.
* Cost and complexity assessment.

# 🗁 Summary

High availability is the architectural practice of keeping services operational with minimal interruption when individual components fail.

It relies on redundancy, health checks, load balancing, replication, automated failover, monitoring, and careful management of failure domains.

A strong high-availability design considers the entire application dependency chain rather than focusing only on application servers.

By combining multi-zone deployment, reliable data services, resilient networking, operational monitoring, and regular failure testing, cloud architects can build systems that continue serving users during infrastructure and component failures.
