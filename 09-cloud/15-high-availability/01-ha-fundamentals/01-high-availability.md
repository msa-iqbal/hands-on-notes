# High Availability

High availability (HA) is the ability of a system, application, or service to remain operational and accessible for an agreed percentage of time. It focuses on minimizing service interruptions and ensuring that failures in individual components do not cause the entire system to become unavailable.

In cloud computing, high availability is achieved through architectural design, redundancy, fault isolation, automated recovery, health monitoring, and geographically distributed infrastructure.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Define high availability and explain its importance.
* Distinguish availability from reliability and fault tolerance.
* Calculate availability percentages and downtime.
* Identify single points of failure.
* Understand availability targets and service-level agreements.
* Explain how cloud architecture supports high availability.
* Design basic highly available application architectures.
* Evaluate availability using monitoring and operational metrics.

# 🗁 What Is High Availability?

High availability is a system design approach that aims to keep services operational with minimal interruption.

A highly available application is designed to continue serving users even when individual infrastructure components fail.

Examples include:

* An application server becoming unavailable while another server continues handling requests.
* A database primary node failing while a standby node takes over.
* A network connection failing while traffic is redirected through another connection.
* A cloud availability zone experiencing an outage while workloads continue in another zone.

High availability does not mean that failures never happen. It means that the architecture can tolerate expected failures and recover with limited service disruption.

# 🗁 Availability vs Reliability vs Fault Tolerance

These concepts are related but represent different engineering characteristics.

| Concept | Meaning | Primary concern |
|---|---|---|
| Availability | Percentage of time a service is usable | Service uptime |
| Reliability | Probability that a system performs correctly over time | Failure frequency |
| Fault tolerance | Ability to continue operating despite component failures | Failure containment |
| Resilience | Ability to withstand, recover from, and adapt to failures | Recovery and adaptation |
| Maintainability | Ease and speed of restoring or modifying a system | Repair efficiency |

For example:

* A highly available web application can redirect traffic to another server when one server fails.
* A reliable payment service minimizes transaction-processing errors.
* A fault-tolerant database can continue operating when a node fails.
* A resilient platform can recover from a regional outage.

# 🗁 Availability Percentage

Availability is commonly expressed as a percentage.

The basic formula is:

$$
Availability = \frac{Uptime}{Uptime + Downtime} \times 100
$$

Where:

* **Uptime:** Time during which the service is available.
* **Downtime:** Time during which the service is unavailable.

For example, if a service operates for 29 days and experiences one day of downtime during a 30-day measurement period:

$$
Availability = \frac{29}{30} \times 100
$$

$$
Availability = 96.67\%
$$

# 🗁 Availability Targets and Nines

Availability targets are frequently described using the number of nines.

| Availability | Maximum downtime per 30-day month | Approximate downtime per year |
|---|---:|---:|
| 99% | 7 hours 12 minutes | 3 days 15 hours 36 minutes |
| 99.9% | 43 minutes 12 seconds | 8 hours 45 minutes 36 seconds |
| 99.95% | 21 minutes 36 seconds | 4 hours 22 minutes 48 seconds |
| 99.99% | 4 minutes 19 seconds | 52 minutes 34 seconds |
| 99.999% | 26 seconds | 5 minutes 15 seconds |

Higher availability targets require more sophisticated architecture, operational discipline, redundancy, testing, and investment.

# 🗁 Calculating Downtime

Expected downtime can be calculated using:

$$
Downtime = Total\ Time \times (1 - Availability)
$$

For a service targeting 99.9% availability over a 30-day month:

$$
Downtime = 720 \times (1 - 0.999)
$$

$$
Downtime = 0.72\ hours
$$

Therefore, the monthly downtime budget is 43.2 minutes.

# 🗁 Service-Level Terminology

Availability engineering commonly uses three service-level concepts.

**Service-Level Indicator (SLI)**

An SLI is a quantitative measurement of service behavior.

Examples:

* Successful request percentage.
* Request latency.
* Error rate.
* Service availability.
* Database query success rate.

**Service-Level Objective (SLO)**

An SLO is an internal or customer-facing reliability target.

Example:

A web application aims to successfully process 99.9% of valid requests over a rolling 30-day period.

**Service-Level Agreement (SLA)**

An SLA is a formal agreement defining service commitments and possible consequences when those commitments are not met.

An SLA may specify:

* Availability commitment.
* Measurement period.
* Excluded maintenance windows.
* Service credit conditions.
* Incident reporting requirements.

An SLO is an engineering target, while an SLA is a contractual commitment. They should not automatically be treated as identical.

# 🗁 Single Point of Failure

A single point of failure (SPOF) is a component whose failure can make an entire service or critical function unavailable.

Common examples include:

* One application server.
* One database instance.
* One network router.
* One internet connection.
* One power supply.
* One storage system.
* One availability zone containing all application resources.

Consider an application architecture with one web server and one database server.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> APP[Single Application Server]
    APP --> DB[Single Database]
    DB --> ST[(Storage)]
```

If the application server fails, users cannot access the application. If the database fails, the application may become unable to process requests.

Adding redundancy and eliminating shared failure dependencies reduces these risks.

# 🗁 High Availability Architecture

A basic highly available architecture distributes application components across multiple instances.

```mermaid
flowchart TD
    U[Users] --> DNS[DNS]
    DNS --> LB[Load Balancer]

    LB --> APP1[Application Instance 1]
    LB --> APP2[Application Instance 2]
    LB --> APP3[Application Instance 3]

    APP1 --> DB[(Highly Available Database)]
    APP2 --> DB
    APP3 --> DB
```

If one application instance becomes unhealthy, the load balancer can stop sending traffic to it while healthy instances continue serving requests.

The database must also have an appropriate availability strategy. Multiple application instances alone do not make the complete application highly available.

# 🗁 High Availability in Cloud Computing

Cloud platforms provide infrastructure and managed services that help implement highly available systems.

Important cloud capabilities include:

**Multiple Virtual Machine Instances**

Run multiple application instances instead of depending on a single virtual machine.

**Load Balancers**

Distribute incoming traffic across healthy instances.

**Availability Zones**

Deploy resources across physically separate data center locations within a cloud region.

**Managed Databases**

Use database services with standby instances, automatic failover, and supported replication mechanisms.

**Auto Scaling**

Automatically adjust the number of application instances based on workload demand and configured health policies.

**Health Checks**

Continuously evaluate resource health and remove unhealthy instances from traffic distribution.

**Automated Recovery**

Restart, replace, or relocate failed resources according to configured recovery policies.

# 🗁 Availability Zones and Regions

Cloud infrastructure is commonly organized into regions and availability zones.

* A **region** is a geographical cloud infrastructure area.
* An **availability zone** is an isolated infrastructure location within a region.
* A **multi-zone architecture** distributes workloads across multiple availability zones.
* A **multi-region architecture** distributes workloads across separate geographical regions.

```mermaid
flowchart TD
    U[Users] --> DNS[Global DNS or Traffic Manager]

    DNS --> R1[Region 1]
    DNS --> R2[Region 2]

    subgraph Region1[Cloud Region 1]
        R1 --> Z1A[Availability Zone A]
        R1 --> Z1B[Availability Zone B]
        Z1A --> A1[Application Instance]
        Z1B --> A2[Application Instance]
    end

    subgraph Region2[Cloud Region 2]
        R2 --> Z2A[Availability Zone A]
        Z2A --> A3[Application Instance]
    end
```

A multi-zone design helps protect against localized infrastructure failures. A multi-region design can provide additional protection against regional disruptions, but introduces complexity involving replication, data consistency, routing, and recovery.

# 🗁 Redundancy and High Availability

Redundancy means providing additional resources or components so that a service does not depend on only one instance.

Examples include:

* Multiple application servers.
* Primary and standby database nodes.
* Multiple network paths.
* Redundant storage systems.
* Multiple availability zones.
* Backup power and connectivity.

Redundancy is a foundation of high availability, but simply adding resources does not guarantee availability.

The redundant components must be independent enough to avoid common-mode failures and must be configured to take over correctly.

# 🗁 Active-Active and Active-Passive Architectures

Two common availability patterns are active-active and active-passive.

**Active-Active**

Multiple instances serve production traffic simultaneously.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[Active Instance A]
    LB --> B[Active Instance B]
    LB --> C[Active Instance C]
```

Advantages:

* Uses available capacity across multiple instances.
* Can distribute traffic.
* Provides continued service when an instance fails.
* Supports horizontal scaling.

Challenges:

* Requires coordination for shared state.
* May introduce distributed consistency concerns.
* Requires careful traffic and health management.

**Active-Passive**

One instance serves production traffic while another remains ready to take over.

```mermaid
flowchart TD
    U[Users] --> P[Primary Active Instance]
    P -. Failure .-> S[Standby Passive Instance]
    S --> U
```

Advantages:

* Can simplify certain stateful systems.
* May reduce the complexity of simultaneous writes.
* Provides a standby recovery path.

Challenges:

* Failover may introduce interruption.
* Standby capacity may be underutilized.
* Replication lag can affect data recovery.
* Failover procedures require testing.

# 🗁 Failure Detection and Recovery

A highly available system needs mechanisms to detect failures and recover from them.

A typical recovery sequence is:

```mermaid
flowchart TD
    A[Monitor Service Health] --> B{Health Check Passed?}
    B -->|Yes| C[Continue Serving Traffic]
    B -->|No| D[Mark Instance Unhealthy]
    D --> E[Remove Instance from Traffic]
    E --> F[Activate Replacement or Standby]
    F --> G[Verify Recovery]
    G --> H[Restore Normal Capacity]
```

Failure detection should be designed carefully.

For example, a slow response does not always mean that an application instance has failed. Aggressive health checks can cause healthy resources to be removed during temporary network congestion.

# 🗁 Recovery Time and Recovery Point

Two important measurements help evaluate availability and recovery.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore a service after a disruption.

Example:

An application has an RTO of 30 minutes. The recovery process should restore the service within that target.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

A database has an RPO of 5 minutes. Following a failure, the organization aims to recover with no more than five minutes of data loss.

RTO focuses on service restoration time. RPO focuses on data recovery point.

# 🗁 Availability Monitoring

Availability must be measured continuously rather than assumed from infrastructure status.

Useful monitoring indicators include:

* Successful request percentage.
* Failed request percentage.
* Application response latency.
* Health-check results.
* Database connection availability.
* Instance health.
* Load balancer target health.
* Network connectivity.
* Failover events.
* Service recovery duration.

Monitor user-visible service behavior as well as individual infrastructure components. A virtual machine can be running while the application itself is unavailable.

# 🗁 Availability Testing

Testing validates whether the architecture can actually tolerate failures.

Common tests include:

**Instance Failure Test**

Stop or terminate an application instance and verify that traffic continues through healthy instances.

**Database Failover Test**

Simulate a database primary-node failure and observe the recovery behavior.

**Network Failure Test**

Interrupt a network path and verify that an alternative path is available.

**Zone Failure Exercise**

Test the ability to operate when resources in one availability zone become unavailable.

**Load Test**

Generate expected and peak traffic to evaluate capacity and identify performance-related availability risks.

**Recovery Exercise**

Practice restoring services from backups or standby infrastructure and measure actual RTO and RPO.

# 🗁 Common High Availability Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Running one application instance | Single point of failure | Deploy multiple instances |
| Deploying everything in one zone | Zone-level outage risk | Distribute critical resources across zones |
| Ignoring database availability | Database remains a single point of failure | Design database redundancy and recovery |
| Not testing failover | Recovery may fail during incidents | Perform regular failover exercises |
| Using aggressive health checks | Healthy instances may be removed | Tune thresholds and intervals |
| Ignoring shared dependencies | Common failure can affect all replicas | Identify and isolate failure domains |
| No capacity planning | Remaining instances may become overloaded | Maintain sufficient failover capacity |
| Treating backups as high availability | Restoration may take too long | Combine backups with an availability strategy |

# 🗁 Practical Example: Highly Available Web Application

Consider an e-commerce application that needs to remain accessible during infrastructure failures.

A possible architecture includes:

* Global DNS or traffic management.
* A load balancer in each deployment region.
* Multiple application instances across availability zones.
* A managed highly available database.
* Replicated object storage.
* Centralized logging and monitoring.
* Automated scaling and health checks.
* Backup and disaster recovery procedures.

```mermaid
flowchart TD
    U[Customers] --> DNS[Global Traffic Manager]
    DNS --> LB[Regional Load Balancer]

    LB --> APP1[Application Zone A]
    LB --> APP2[Application Zone B]

    APP1 --> CACHE[(Shared Cache)]
    APP2 --> CACHE

    APP1 --> DB[(Highly Available Database)]
    APP2 --> DB

    APP1 --> OBJ[(Object Storage)]
    APP2 --> OBJ

    APP1 --> MON[Monitoring]
    APP2 --> MON
    DB --> MON
```

The architecture should also account for dependencies such as payment gateways, authentication services, DNS, message queues, and external APIs. A failure in any critical dependency can affect the availability of the complete application.

# 🗁 Practical Lab: Availability Calculation

Assume a web service has the following monthly operational record:

* Total measurement period: 30 days.
* Recorded downtime: 25 minutes.

Calculate availability.

Total time in minutes:

$$
30 \times 24 \times 60 = 43200
$$

Uptime:

$$
43200 - 25 = 43175
$$

Availability:

$$
\frac{43175}{43200} \times 100
= 99.9421\%
$$

The service achieved approximately 99.9421% availability during the measurement period.

# 🗁 Practical Lab: Identify Single Points of Failure

Consider this architecture:

```mermaid
flowchart TD
    U[Users] --> R[Single Router]
    R --> LB[Load Balancer]
    LB --> A1[Application Server 1]
    LB --> A2[Application Server 2]
    A1 --> DB[Single Database]
    A2 --> DB
    DB --> S[Single Storage System]
```

Identify its potential single points of failure.

Expected findings:

* The router is a single point of failure.
* The load balancer may be a single point of failure.
* The database is a single point of failure.
* The storage system is a single point of failure.

Possible improvements:

* Introduce redundant network paths and routers.
* Deploy a highly available load-balancing service.
* Use database replication and automatic failover.
* Use redundant or highly available storage.
* Distribute critical resources across independent failure domains.

# 🗁 Best Practices

* Define availability targets based on business requirements.
* Identify single points of failure throughout the architecture.
* Deploy critical workloads across multiple availability zones.
* Use multiple application instances behind health-aware load balancers.
* Design databases and storage for availability and data durability.
* Maintain sufficient capacity to handle component failures.
* Monitor user-facing SLIs and establish measurable SLOs.
* Automate recovery where appropriate.
* Test failover and recovery procedures regularly.
* Measure actual RTO and RPO during recovery exercises.
* Document operational procedures and incident responsibilities.
* Review architecture after incidents and significant infrastructure changes.

# 🗁 Knowledge Check

1. What is high availability?
2. How does availability differ from reliability?
3. What is a single point of failure?
4. What does 99.9% availability represent?
5. How does a load balancer improve availability?
6. What is the difference between active-active and active-passive architectures?
7. Why should critical workloads run across multiple availability zones?
8. What is the difference between RTO and RPO?
9. Why is monitoring user-facing behavior important?
10. Why must failover procedures be tested regularly?

# 🗁 Summary

High availability is an architectural and operational discipline focused on keeping services accessible despite infrastructure and component failures.

It is achieved through redundancy, fault isolation, health monitoring, automated recovery, load balancing, and distributed infrastructure.

A successful HA design must consider the entire service dependency chain, including applications, databases, storage, networking, and external services. Availability targets should be measurable, recovery procedures should be tested, and actual service behavior should be monitored continuously.
