# Availability

Availability is a fundamental quality attribute of distributed systems that describes whether a service, application, or resource is operational and accessible when users need it.

A highly available system is designed to remain accessible even when individual components experience failures.

Availability is especially important for applications such as banking platforms, e-commerce systems, healthcare services, cloud infrastructure, and enterprise applications.

# 🗁 What Is Availability?

Availability measures the proportion of time a system is operational and able to provide its intended services.

It is commonly expressed as a percentage.

For example:

* 99% availability means the service is operational for 99% of the measured period.
* 99.9% availability means the service is operational for 99.9% of the measured period.
* 99.99% availability means the service is operational for 99.99% of the measured period.

Availability depends on both preventing failures and recovering quickly when failures occur.

# 🗁 Availability Formula

Availability can be calculated using Mean Time Between Failures (MTBF) and Mean Time To Repair (MTTR).

$$
Availability = \frac{MTBF}{MTBF + MTTR} \times 100
$$

Where:

* MTBF represents the average operating time between failures.
* MTTR represents the average time required to restore service.

Example:

Suppose a server operates for an average of 1,000 hours before failure and requires 10 hours to recover.

$$
Availability = \frac{1000}{1000 + 10} \times 100
$$

$$
Availability \approx 99.01\%
$$

Reducing recovery time improves availability, even when the frequency of failures remains unchanged.

# 🗁 Availability and Downtime

Availability percentages become more meaningful when converted into expected downtime.

The following table shows approximate maximum downtime for different availability targets.

| Availability | Downtime Per Year | Downtime Per Month |
|---|---:|---:|
| 90% | 36.5 days | 72 hours |
| 99% | 3.65 days | 7.2 hours |
| 99.9% | 8.76 hours | 43.8 minutes |
| 99.99% | 52.56 minutes | 4.38 minutes |
| 99.999% | 5.26 minutes | 26.3 seconds |

These figures assume a 365-day year and a 30-day month. Actual service measurements depend on the defined measurement window and exclusions.

# 🗁 Nines of Availability

Availability targets are often described using the number of nines.

| Availability Level | Common Name |
|---|---|
| 99% | Two nines |
| 99.9% | Three nines |
| 99.99% | Four nines |
| 99.999% | Five nines |
| 99.9999% | Six nines |

Increasing availability becomes progressively more expensive and operationally complex.

Five nines availability, for example, requires extremely low downtime and highly effective failure detection, redundancy, recovery, and operational processes.

# 🗁 Why Availability Matters

Availability directly affects application usability and business operations.

Important benefits include:

* Continuous access to services.
* Reduced business disruption.
* Improved customer experience.
* Better operational reliability.
* Reduced revenue loss.
* Increased customer confidence.
* Support for critical business workflows.

For an online banking platform, an extended outage may prevent customers from accessing account information or performing transactions.

For an e-commerce platform, downtime can interrupt purchases and cause lost sales.

# 🗁 Availability Architecture

A system can improve availability by eliminating unnecessary single points of failure.

A single-server architecture has a major availability limitation.

```mermaid
flowchart TD
    A[Client] --> B[Single Application Server]
    B --> C[(Database)]
```

If the application server fails, clients cannot access the application.

A redundant architecture introduces multiple application instances and a load balancer.

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]

    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]

    C --> F[(Database)]
    D --> F
    E --> F
```

If one application instance fails, the load balancer can direct requests to healthy instances.

However, the load balancer and database can still become single points of failure unless they also have appropriate redundancy.

# 🗁 High Availability

High Availability (HA) is an architectural approach that minimizes service downtime through redundancy, monitoring, automated recovery, and failover mechanisms.

A high-availability system is designed to continue providing service when individual components fail.

Common HA techniques include:

* Multiple application instances.
* Database replication.
* Redundant network connections.
* Load balancing.
* Health checks.
* Automatic failover.
* Geographic redundancy.
* Disaster recovery procedures.

# 🗁 Active-Active Architecture

In an active-active architecture, multiple nodes simultaneously handle production traffic.

```mermaid
flowchart TD
    A[Clients] --> B[Load Balancer]

    B --> C[Active Node 1]
    B --> D[Active Node 2]
    B --> E[Active Node 3]

    C --> F[(Shared or Distributed Data)]
    D --> F
    E --> F
```

Advantages:

* Multiple nodes serve requests simultaneously.
* Traffic can be distributed across instances.
* Capacity can increase by adding nodes.
* Healthy nodes can continue serving requests when another fails.

Challenges:

* Data consistency.
* Concurrent updates.
* Session management.
* Load distribution.
* Distributed coordination.

# 🗁 Active-Passive Architecture

In an active-passive architecture, one node handles production traffic while another remains available as a standby.

```mermaid
flowchart TD
    A[Clients] --> B[Active Node]
    B --> C[(Database)]

    D[Standby Node] -.-> B

    E[Failure Detection] --> F[Failover]
    F --> D
    D --> G[Production Traffic]
```

When the active node fails, the standby node takes over.

Advantages:

* Simpler traffic management.
* Standby resources are available for recovery.
* Useful for systems that do not require multiple active instances.

Challenges:

* Standby resources may remain underutilized.
* Failover can introduce downtime.
* Data synchronization must be reliable.
* Split-brain scenarios must be prevented.

# 🗁 Redundancy

Redundancy means maintaining additional components or resources so that the system can continue operating when a primary component fails.

Common forms include:

* Server redundancy.
* Database redundancy.
* Network redundancy.
* Storage redundancy.
* Power redundancy.
* Data center redundancy.

Redundancy is a major foundation of high availability.

# 🗁 Replication

Replication maintains copies of data or services across multiple nodes.

For databases, replication can provide additional copies that may support recovery, read scaling, and failover.

Common approaches include:

* Synchronous replication.
* Asynchronous replication.
* Primary-replica replication.
* Multi-primary replication.

Replication alone does not guarantee availability. The system must also detect failures, select healthy replicas, and safely redirect operations.

# 🗁 Load Balancing

Load balancing distributes incoming traffic across multiple servers.

It helps prevent a single server from becoming a bottleneck and can route traffic away from unhealthy instances.

Common algorithms include:

* Round Robin.
* Weighted Round Robin.
* Least Connections.
* IP Hash.
* Least Response Time.

Load balancing improves availability when combined with redundant backend instances and reliable health checks.

# 🗁 Health Checks

Health checks determine whether application instances and infrastructure components are functioning properly.

Common health-check types include:

**Liveness Check**

Determines whether a process is alive and should continue running.

**Readiness Check**

Determines whether a service is ready to receive production traffic.

**Startup Check**

Determines whether an application has completed its startup process.

Health checks help orchestration platforms and load balancers identify unhealthy instances.

# 🗁 Automatic Failover

Automatic failover transfers operations from a failed component to a healthy replacement without requiring manual intervention.

```mermaid
flowchart TD
    A[Primary Node] --> B[Health Monitoring]

    B --> C{Healthy?}

    C -->|Yes| D[Continue Processing]
    C -->|No| E[Select Standby Node]

    E --> F[Promote Standby]
    F --> G[Redirect Traffic]
    G --> H[Service Restored]
```

Automatic failover can reduce recovery time, but it requires reliable failure detection and safe state transitions.

# 🗁 Geographic Redundancy

Geographic redundancy distributes infrastructure across multiple physical locations.

Examples include:

* Multiple availability zones.
* Multiple data centers.
* Multiple cloud regions.
* Geographically distributed database replicas.

```mermaid
flowchart TD
    A[Global Users] --> B[Global Traffic Manager]

    B --> C[Region A]
    B --> D[Region B]

    C --> E[Application Cluster A]
    D --> F[Application Cluster B]

    E --> G[(Regional Database)]
    F --> H[(Regional Database)]
```

Geographic redundancy can protect against regional infrastructure failures.

However, it introduces challenges such as cross-region latency, data consistency, routing, and disaster recovery coordination.

# 🗁 Availability Zones

An availability zone is an isolated infrastructure location within a cloud region.

Cloud providers commonly offer multiple availability zones within a region.

Deploying application instances across multiple zones can reduce the impact of a localized infrastructure failure.

# 🗁 Single Point of Failure

A Single Point of Failure (SPOF) is a component whose failure can cause the entire system or a critical service to become unavailable.

Examples include:

* One application server.
* One load balancer.
* One database server.
* One network switch.
* One power supply.
* One internet connection.

A system design review should identify and eliminate or mitigate critical SPOFs.

# 🗁 Availability in Distributed Systems

Distributed systems contain multiple independent components, each of which may fail separately.

Overall service availability depends on how these components are connected and how failures affect request processing.

For components arranged in a strict serial dependency, every required component must be operational for the complete request to succeed.

If two independent components have availabilities \(A_1\) and \(A_2\), the combined availability is:

$$
A_{system} = A_1 \times A_2
$$

For example, if an application server and its required database each have 99.9% availability:

$$
A_{system} = 0.999 \times 0.999
$$

$$
A_{system} \approx 99.8001\%
$$

For two independent redundant components arranged in parallel, where either component can independently provide the service:

$$
A_{system} = 1 - (1-A_1)(1-A_2)
$$

If both components have 99% availability:

$$
A_{system} = 1 - (0.01 \times 0.01)
$$

$$
A_{system} = 99.99\%
$$

These formulas assume independent failures and appropriate failover behavior. Shared dependencies and common-cause failures can significantly reduce actual availability.

# 🗁 Availability vs Reliability

Availability and reliability are related but measure different properties.

| Aspect | Availability | Reliability |
|---|---|---|
| Meaning | Probability or proportion of time a service is operational | Probability of operating without failure over a specified period |
| Main Focus | Service accessibility | Failure-free operation |
| Recovery | Includes recovery time | Traditionally focuses on failure occurrence |
| Measurement | Percentage of uptime | Mean time between failures or probability of survival |
| Example | 99.99% service availability | Average of 1,000 hours between failures |

A system can experience frequent failures but still maintain high availability if recovery is very fast.

# 🗁 Availability vs Fault Tolerance

Availability describes whether a service can be accessed.

Fault tolerance describes the ability to continue operating despite component failures.

| Aspect | Availability | Fault Tolerance |
|---|---|---|
| Main Concern | Service accessibility | Continued operation during failures |
| Objective | Minimize downtime | Reduce the effect of failures |
| Techniques | Monitoring, redundancy, recovery | Replication, isolation, redundancy |
| Recovery | May involve a short interruption | May continue without interruption |

Fault tolerance can improve availability, but the concepts are not interchangeable.

# 🗁 Measuring Availability

Availability should be measured using clearly defined service-level metrics.

Important measurements include:

**Uptime**

The amount of time a service is operational.

**Downtime**

The amount of time a service is unavailable.

**MTBF**

Mean Time Between Failures measures the average operating time between failures.

**MTTR**

Mean Time To Repair or Restore measures the average time required to recover service after a failure.

**SLA**

A Service Level Agreement defines an agreed service commitment between a provider and customer.

**SLO**

A Service Level Objective defines a measurable reliability target for a service.

**SLI**

A Service Level Indicator is a metric used to measure actual service behavior.

Examples of SLIs include successful request rates, request latency, and service availability.

# 🗁 Service Level Indicators and Objectives

An availability SLI might be defined as:

$$
Availability\ SLI =
\frac{Successful\ Eligible\ Requests}
{Total\ Eligible\ Requests}
\times 100
$$

For example, if 999,000 out of 1,000,000 eligible requests succeed:

$$
SLI = \frac{999000}{1000000} \times 100
$$

$$
SLI = 99.9\%
$$

An organization may establish an SLO requiring 99.9% successful requests over a rolling measurement window.

The SLO should define:

* Which requests are eligible.
* What qualifies as success.
* The measurement period.
* How planned maintenance is handled.
* Which failures are included or excluded.

# 🗁 Error Budgets

An error budget represents the amount of unreliability allowed by an SLO.

For a 99.9% availability target:

$$
Error\ Budget = 100\% - 99.9\%
$$

$$
Error\ Budget = 0.1\%
$$

If the measurement period is 30 days:

$$
Downtime\ Budget = 30 \times 24 \times 60 \times 0.001
$$

$$
Downtime\ Budget = 43.2\ minutes
$$

An error budget helps engineering teams balance feature development with reliability improvements.

# 🗁 Practical Example: Highly Available Web Application

Consider an e-commerce application deployed across multiple application servers.

The architecture contains:

* A load balancer.
* Three application instances.
* A replicated database.
* Health monitoring.
* Automatic traffic redirection.

```mermaid
flowchart TD
    A[Users] --> B[Load Balancer]

    B --> C[Application Server 1]
    B --> D[Application Server 2]
    B --> E[Application Server 3]

    C --> F[Database Primary]
    D --> F
    E --> F

    F --> G[Database Replica]

    H[Health Monitoring] --> B
    H --> C
    H --> D
    H --> E
    H --> F
```

Suppose Application Server 2 fails.

The health-check system detects the failure, and the load balancer stops sending requests to that instance.

Application Servers 1 and 3 continue handling traffic.

The application remains accessible without requiring the failed instance to recover immediately.

If the primary database also fails, a separate database failover mechanism must promote a suitable replica and restore database connectivity.

# 🗁 Common Availability Mistakes

Common mistakes include:

* Assuming replication automatically guarantees availability.
* Maintaining redundant application servers but only one database.
* Ignoring network and power dependencies.
* Configuring health checks that only verify process existence.
* Using unlimited retries during outages.
* Failing to test automatic failover.
* Ignoring recovery time.
* Deploying all replicas in one failure domain.
* Confusing uptime percentages with successful request rates.
* Defining availability targets without measurement rules.

# 🗁 Best Practices

When designing highly available systems:

* Identify single points of failure.
* Deploy redundant critical components.
* Distribute infrastructure across failure domains.
* Configure meaningful health checks.
* Use automated failover where appropriate.
* Monitor uptime, latency, and error rates.
* Define SLI, SLO, and SLA requirements clearly.
* Track MTBF and MTTR.
* Test recovery and failover procedures.
* Maintain reliable backups and disaster recovery plans.
* Use graceful degradation when dependencies become unavailable.
* Avoid retry storms and cascading failures.
* Regularly review infrastructure and dependency risks.

# 🗁 Summary

Availability measures how consistently a system remains accessible and operational.

High availability is achieved through redundancy, replication, load balancing, health monitoring, failover, and geographic distribution.

Availability can be measured using uptime, downtime, MTBF, MTTR, SLIs, SLOs, and SLAs.

A well-designed distributed system must consider not only the availability of individual components but also the availability of their dependencies and the complete request path.

The next topic explores fault tolerance and how distributed systems continue operating when individual components fail.
