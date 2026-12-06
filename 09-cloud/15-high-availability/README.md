# High Availability

High Availability (HA) is the ability of a system, application, or infrastructure to remain operational and accessible for a defined period, even when individual components fail.

In cloud computing, high availability is achieved by designing systems that can tolerate infrastructure failures, recover from service disruptions, and continue serving users with minimal downtime.

A highly available architecture avoids depending on a single server, network path, storage device, or availability zone.

For example, an application running on one virtual machine has a single point of failure. If that machine becomes unavailable, the application stops working.

A highly available architecture distributes application instances across multiple failure domains and uses mechanisms such as health checks, load balancing, replication, and automated failover.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* High availability fundamentals.
* Availability and reliability concepts.
* Common causes of downtime.
* Single points of failure.
* Failure domains.
* Redundancy and fault tolerance.
* High availability architecture.
* Availability targets and SLAs.
* Cloud provider availability concepts.
* High availability design principles.
* Practical architecture evaluation.

# 🗁 High Availability Fundamentals

### 🖆 What Is Availability?

Availability measures the proportion of time a system is operational and accessible when it is expected to be available.

It is commonly expressed as a percentage.

$$
\text{Availability} =
\frac{\text{Uptime}}{\text{Total Time}}\times100
$$

For example, if a service is operational for 99 hours during a 100-hour observation period:

$$
\text{Availability} =
\frac{99}{100}\times100 = 99\%
$$

Availability depends on the measurement period, service definition, and method used to identify downtime.

### 🖆 Why High Availability Matters

High availability is important because service interruptions can cause:

* Financial losses.
* Interrupted business operations.
* Poor customer experience.
* Missed transactions.
* Data processing delays.
* Reputational damage.
* Contractual SLA violations.
* Operational recovery costs.

Applications that support payments, healthcare, communication, business operations, and customer services often require carefully designed availability targets.

### 🖆 Availability vs Reliability

Availability and reliability are related but different concepts.

| Concept | Meaning |
|---|---|
| Availability | Probability that a system is operational when needed |
| Reliability | Probability that a system performs without failure for a specified period |
| Fault Tolerance | Ability to continue operating despite component failures |
| Resilience | Ability to withstand, recover from, and adapt to disruptions |
| Recoverability | Ability to restore service after a failure |

A system can recover quickly from failures and maintain high availability even if individual components fail frequently.

### 🖆 Availability vs Durability

Availability describes whether a service can be accessed.

Durability describes the likelihood that stored data remains intact and is not lost.

For example:

* A database may preserve data successfully but become temporarily unavailable.
* A web application may remain accessible while a storage failure causes data loss.

High availability and high durability require different architectural controls.

### 🖆 Availability Architecture

```mermaid
flowchart TD
    U["Users"] --> LB["Load Balancer"]
    LB --> A["Application Instance A"]
    LB --> B["Application Instance B"]
    A --> DB["Database"]
    B --> DB
    DB --> R["Replicated Storage"]
```

The application instances provide compute redundancy, while the database and storage layers require their own availability mechanisms.

# 🗁 Availability Levels

### 🖆 Availability Percentages

Availability targets are often expressed using the number of nines.

| Availability | Approximate Annual Downtime |
|---|---:|
| 99% | 3 days, 15 hours, 36 minutes |
| 99.9% | 8 hours, 45 minutes, 36 seconds |
| 99.95% | 4 hours, 22 minutes, 48 seconds |
| 99.99% | 52 minutes, 34 seconds |
| 99.999% | 5 minutes, 15 seconds |

These values assume a 365-day year and continuous operation.

### 🖆 Calculating Downtime

Annual downtime can be estimated using:

$$
\text{Downtime} =
\text{Total Annual Time}\times(1-\text{Availability})
$$

For a 99.9% availability target:

$$
525600 \times (1-0.999)
$$

$$
= 525.6 \text{ minutes}
$$

This is approximately 8 hours and 46 minutes per year.

### 🖆 Availability Target Selection

Availability targets should reflect business requirements rather than simply aiming for the highest possible percentage.

Consider:

* Business criticality.
* Financial impact of downtime.
* User expectations.
* Regulatory requirements.
* Infrastructure cost.
* Operational complexity.
* Recovery capabilities.

A development environment may tolerate occasional downtime, while a payment-processing service may require a much higher availability target.

### 🖆 The Cost of Additional Availability

Increasing availability often requires additional infrastructure and operational investment.

Examples include:

* Multiple application instances.
* Cross-zone deployment.
* Database replication.
* Redundant networking.
* Automated failover.
* Continuous monitoring.
* Disaster recovery capabilities.

The objective is to select an availability level that provides sufficient business value at an acceptable cost.

# 🗁 Downtime and Failure

### 🖆 What Is Downtime?

Downtime is a period during which a service cannot provide its expected functionality.

Downtime can be:

* Complete: The service is entirely unavailable.
* Partial: Some functionality is unavailable.
* Performance-related: The service responds too slowly to meet its requirements.
* Planned: A scheduled maintenance activity interrupts service.
* Unplanned: An unexpected failure interrupts service.

A monitoring system should define what constitutes downtime for each application.

### 🖆 Common Causes of Downtime

| Failure Category | Example |
|---|---|
| Compute Failure | Virtual machine crash |
| Storage Failure | Disk or storage service disruption |
| Network Failure | Routing or connectivity problem |
| Database Failure | Database instance unavailable |
| Application Failure | Software crash or deadlock |
| Configuration Failure | Incorrect deployment configuration |
| Human Error | Accidental deletion or modification |
| Capacity Failure | Resource exhaustion |
| Dependency Failure | External API outage |
| Regional Failure | Cloud region disruption |

### 🖆 Single Point of Failure

A Single Point of Failure (SPOF) is a component whose failure can cause an entire system or critical function to become unavailable.

Examples:

* One application server.
* One database instance without failover.
* One network gateway.
* One storage device.
* One load balancer without redundancy.
* One DNS dependency.

A high availability review should identify and reduce critical single points of failure.

### 🖆 Failure Domain

A failure domain is a group of resources that may become unavailable together because they share infrastructure or dependencies.

Common failure domains include:

* Individual processes.
* Virtual machines.
* Physical hosts.
* Rack infrastructure.
* Availability zones.
* Regions.
* External service providers.

Distributing resources across independent failure domains reduces the probability that one incident affects the entire application.

### 🖆 Failure Impact Analysis

```mermaid
flowchart TD
    A["Infrastructure Component"] --> B{"Component Failure"}
    B --> C["Identify Dependent Services"]
    C --> D["Determine User Impact"]
    D --> E["Evaluate Recovery Mechanism"]
    E --> F{"Redundant Component Available?"}
    F -->|Yes| G["Continue Service"]
    F -->|No| H["Service Interruption"]
    H --> I["Recovery Procedure"]
```

# 🗁 High Availability Architecture Principles

### 🖆 Eliminate Single Points of Failure

Identify components whose failure can interrupt critical services.

Possible solutions:

* Deploy multiple application instances.
* Use redundant network paths.
* Configure database failover.
* Distribute workloads across availability zones.
* Use managed services with appropriate availability features.
* Maintain independent recovery capabilities.

### 🖆 Distribute Workloads

Distribute application components across independent infrastructure locations.

For example:

* Application instances across multiple availability zones.
* Replicated databases.
* Distributed storage.
* Redundant network gateways.

Workload distribution reduces the impact of localized infrastructure failures.

### 🖆 Automate Failure Detection

Automated health checks can identify unhealthy components.

Common health checks include:

* Process availability.
* HTTP endpoint response.
* Database connectivity.
* Dependency health.
* CPU and memory saturation.
* Application-specific readiness.

Detection should distinguish between a component that is running and one that is actually capable of serving requests.

### 🖆 Automate Recovery

Automated recovery mechanisms reduce manual intervention.

Examples:

* Restart failed processes.
* Replace unhealthy virtual machines.
* Reschedule failed containers.
* Promote database replicas.
* Redirect traffic to healthy instances.
* Recreate infrastructure from declarative configuration.

Automation should include safeguards against repeated failures and cascading recovery actions.

### 🖆 Design for Graceful Degradation

Graceful degradation allows critical application functionality to continue when optional components become unavailable.

For example:

* Disable recommendations when the recommendation service fails.
* Serve cached information when a non-critical API is unavailable.
* Queue non-essential background work.
* Reduce expensive functionality during capacity shortages.

The goal is to preserve essential user operations instead of allowing one dependency failure to disable the entire application.

### 🖆 High Availability Design Workflow

```mermaid
flowchart TD
    A["Identify Business Requirements"] --> B["Define Availability Target"]
    B --> C["Map Application Dependencies"]
    C --> D["Identify Failure Domains"]
    D --> E["Eliminate Critical SPOFs"]
    E --> F["Implement Redundancy"]
    F --> G["Automate Health Checks"]
    G --> H["Configure Failover"]
    H --> I["Test Failure Scenarios"]
    I --> J["Monitor Availability"]
```

# 🗁 High Availability in Cloud Computing

### 🖆 Cloud Availability Zones

An availability zone is an isolated location within a cloud region that contains independent infrastructure.

Depending on the provider and region, zones may have separate:

* Power infrastructure.
* Cooling systems.
* Physical facilities.
* Networking components.
* Compute capacity.

Deploying application instances across multiple zones helps protect against localized infrastructure failures.

### 🖆 Multi-Zone Architecture

A typical multi-zone architecture distributes application instances across at least two availability zones.

```mermaid
flowchart TD
    U["Users"] --> LB["Regional Load Balancer"]

    LB --> AZ1["Availability Zone A"]
    LB --> AZ2["Availability Zone B"]

    AZ1 --> A1["Application Instance A"]
    AZ2 --> A2["Application Instance B"]

    A1 --> DB["Highly Available Database"]
    A2 --> DB
```

If one zone becomes unavailable, traffic can be directed toward healthy resources in the remaining zone, provided capacity and dependencies are sufficient.

### 🖆 Cloud Region

A cloud region is a geographical area containing cloud infrastructure and services.

A region may contain multiple availability zones.

Regions are often used for:

* Geographical deployment.
* Regulatory requirements.
* Disaster recovery.
* Data residency.
* Latency optimization.
* Regional fault isolation.

### 🖆 Multi-Region Architecture

A multi-region architecture distributes application components across geographically separate regions.

It can improve resilience against regional disruptions but introduces additional complexity.

Important considerations include:

* Data replication.
* Network latency.
* DNS or traffic routing.
* Database consistency.
* Regional service availability.
* Data residency.
* Operational cost.
* Failover testing.

### 🖆 Cloud Provider Availability Concepts

| Provider | Relevant Concepts and Services |
|---|---|
| AWS | Regions, Availability Zones, Elastic Load Balancing, Auto Scaling |
| Microsoft Azure | Regions, Availability Zones, Load Balancer, Virtual Machine Scale Sets |
| Google Cloud | Regions, Zones, Cloud Load Balancing, Managed Instance Groups |

The exact capabilities and service guarantees vary by service and region.

# 🗁 High Availability Components

### 🖆 Load Balancers

A load balancer distributes incoming requests across multiple backend instances.

Its availability design should consider:

* Redundant load-balancing infrastructure.
* Health checks.
* Backend registration.
* Connection draining.
* Failure detection.
* Traffic distribution.
* Session management.

A load balancer should not become a single point of failure.

### 🖆 Application Replicas

Application replicas are multiple instances of the same application that can serve requests.

Replicas can run on:

* Virtual machines.
* Containers.
* Kubernetes clusters.
* Managed application platforms.

Applications should avoid relying on local instance state when requests may be handled by different replicas.

### 🖆 Database High Availability

Database availability can be improved through:

* Synchronous or asynchronous replication.
* Standby instances.
* Automated failover.
* Managed database clusters.
* Connection management.
* Backup and recovery.

Database failover must consider replication lag, consistency, transaction handling, and client reconnection.

### 🖆 Storage High Availability

Storage availability can be improved through:

* Replicated storage.
* Redundant storage systems.
* Availability-zone-aware storage.
* Automated snapshots.
* Backup systems.
* Cross-region replication where required.

Replication and backup are different mechanisms. Replication improves availability, while backups provide recoverable historical copies.

### 🖆 Network High Availability

Network redundancy may include:

* Multiple network paths.
* Redundant gateways.
* High availability VPN connections.
* Load-balanced ingress.
* Multiple DNS resolvers.
* Redundant firewalls.
* Independent connectivity providers.

Network design should also account for routing convergence and failure detection.

# 🗁 High Availability and Service Management

### 🖆 Service Level Agreement

A Service Level Agreement (SLA) is a formal commitment defining service performance or availability conditions.

An SLA may specify:

* Availability target.
* Measurement period.
* Exclusions.
* Service credits.
* Incident definitions.
* Support obligations.

An SLA is a provider or service commitment. It does not automatically guarantee that an application built on that service will achieve the same availability.

### 🖆 Service Level Indicator

A Service Level Indicator (SLI) is a measurable metric representing service behavior.

Examples:

* Successful request percentage.
* Request latency.
* Error rate.
* Service uptime.
* Successful transaction rate.

### 🖆 Service Level Objective

A Service Level Objective (SLO) is a target value for an SLI over a defined period.

Example:

```text
SLI: Successful HTTP requests
SLO: 99.9% over a rolling 30-day period
```

### 🖆 Error Budget

An error budget represents the amount of unreliability permitted by an SLO.

For a 99.9% availability objective over 30 days:

$$
\text{Error Budget} =
30 \times 24 \times 60 \times 0.001
$$

$$
= 43.2 \text{ minutes}
$$

This means approximately 43.2 minutes of unavailability are permitted within the 30-day measurement window, assuming the SLI measures availability by time.

For request-based SLIs, the error budget is calculated using the allowed proportion of unsuccessful requests instead.

### 🖆 SLI, SLO, and SLA Relationship

```mermaid
flowchart TD
    A["Service Behavior"] --> B["SLI Measurement"]
    B --> C["SLO Target"]
    C --> D["Error Budget"]
    D --> E["Operational Decisions"]
    E --> F["SLA and Business Commitments"]
```

# 🗁 High Availability Monitoring

### 🖆 Availability Monitoring

Availability monitoring continuously evaluates whether a service is accessible and functioning correctly.

Common monitoring methods include:

* Synthetic HTTP checks.
* TCP connectivity checks.
* DNS resolution checks.
* Application health endpoints.
* Database connection checks.
* Transaction monitoring.

### 🖆 Health Checks

Health checks help determine whether a component is suitable for receiving traffic.

Common health-check types:

| Health Check | Purpose |
|---|---|
| Liveness | Determines whether a process should be restarted |
| Readiness | Determines whether an instance can receive traffic |
| Startup | Determines whether initialization has completed |
| Dependency | Checks access to required external services |
| Synthetic | Simulates real user interactions |

Health-check endpoints should be designed carefully to avoid unnecessary cascading failures.

### 🖆 Availability Metrics

Useful metrics include:

* Uptime percentage.
* Downtime duration.
* Request success rate.
* Error rate.
* Mean Time to Detect (MTTD).
* Mean Time to Recover (MTTR).
* Failover duration.
* Replication lag.
* Health-check failure count.

### 🖆 Availability Monitoring Workflow

```mermaid
flowchart TD
    A["Application and Infrastructure"] --> B["Health Checks"]
    B --> C["Monitoring Platform"]
    C --> D{"Service Healthy?"}
    D -->|Yes| E["Continue Monitoring"]
    D -->|No| F["Generate Alert"]
    F --> G["Execute Recovery"]
    G --> H["Verify Service Recovery"]
    H --> I["Record Incident"]
    I --> E
```

# 🗁 Testing High Availability

### 🖆 Failover Testing

Failover testing verifies that the system can switch to a healthy component when the active component fails.

Test scenarios may include:

* Application instance termination.
* Virtual machine shutdown.
* Database primary failure.
* Availability zone disruption.
* Network connectivity loss.
* Load balancer backend failure.

### 🖆 Load Testing

Load testing evaluates system behavior under expected and elevated traffic.

It helps identify:

* Capacity limitations.
* Resource saturation.
* Database bottlenecks.
* Load-balancing problems.
* Scaling delays.

### 🖆 Chaos Engineering

Chaos engineering introduces controlled failures to evaluate system resilience.

Examples:

* Terminating an application instance.
* Introducing network latency.
* Blocking access to a dependency.
* Restarting a container.
* Simulating a zone-level outage in a controlled environment.

Chaos experiments should have a defined hypothesis, measurable success criteria, and an appropriate rollback or stop mechanism.

### 🖆 Recovery Validation

After a failure test, verify:

* User requests succeed.
* Data remains consistent.
* No critical transactions are lost.
* Replication is healthy.
* Monitoring detects the incident.
* Alerts reach responsible teams.
* Recovery completes within the required target.

### 🖆 High Availability Test Workflow

```mermaid
flowchart TD
    A["Define Failure Scenario"] --> B["Establish Expected Behavior"]
    B --> C["Prepare Test Environment"]
    C --> D["Execute Controlled Failure"]
    D --> E["Observe System Behavior"]
    E --> F{"Service Meets Target?"}
    F -->|Yes| G["Record Successful Test"]
    F -->|No| H["Identify Architecture Gap"]
    H --> I["Implement Improvement"]
    I --> C
```

# 🗁 Common High Availability Mistakes

### 🖆 Deploying Multiple Instances in One Failure Domain

Multiple instances on the same physical host or availability zone may fail together.

Distribute critical components across appropriate independent failure domains.

### 🖆 Ignoring Database Availability

Application replicas do not provide complete availability if all instances depend on one unavailable database.

Design the database tier for the required availability target.

### 🖆 Treating Replication as Backup

Replication can copy accidental deletions and corrupted data.

Maintain independent backups with tested recovery procedures.

### 🖆 Incorrect Health Checks

A process may be running while its application functionality is broken.

Use meaningful readiness and dependency checks.

### 🖆 Untested Failover

A configured failover mechanism may fail because of incorrect permissions, routing, replication, or application configuration.

Test failover regularly.

### 🖆 Ignoring Capacity During Failure

If one zone fails, the remaining zones must have enough capacity to handle redirected traffic.

Plan for failure-mode capacity, not only normal operating capacity.

### 🖆 Overlooking External Dependencies

A highly available application can still become unavailable if it relies on a single external API, DNS provider, identity service, or payment gateway.

Identify and manage critical external dependencies.

# 🗁 Best Practices

### 🖆 Architecture Best Practices

* Eliminate critical single points of failure.
* Distribute workloads across appropriate failure domains.
* Use redundant application instances.
* Implement database high availability.
* Use reliable load balancing.
* Design stateless application components where practical.
* Provide sufficient capacity for failover conditions.
* Plan for regional failure when business requirements justify it.

### 🖆 Operational Best Practices

* Define availability objectives.
* Monitor application-level health.
* Automate failure detection and recovery.
* Maintain documented incident procedures.
* Test failover and recovery.
* Review service dependencies.
* Track availability trends.
* Learn from incidents and near misses.

### 🖆 Security and Governance Best Practices

* Protect administrative access.
* Use least-privilege permissions.
* Encrypt replicated data.
* Monitor configuration changes.
* Maintain audit records.
* Validate recovery permissions.
* Document availability ownership.

### 🖆 Cost and Performance Best Practices

* Match availability architecture to business criticality.
* Evaluate the cost of redundant infrastructure.
* Monitor unused capacity.
* Test performance during failover.
* Review replication and network costs.
* Measure actual availability against objectives.

# 🗁 Practical Labs

### 🖆 Lab: Identify Single Points of Failure

**Objective:** Evaluate an application architecture for availability risks.

Scenario:

An application uses:

* One web server.
* One database server.
* One network gateway.
* One storage volume.

Tasks:

1. Draw the current architecture.
2. Identify every single point of failure.
3. Determine the impact of each failure.
4. Propose redundant components.
5. Distribute critical components across failure domains.
6. Document remaining risks.

### 🖆 Lab: Calculate Availability

**Objective:** Calculate availability and downtime.

Scenario:

A service has a total observation period of 30 days and experiences 60 minutes of downtime.

Tasks:

1. Calculate total observation time in minutes.
2. Calculate uptime.
3. Calculate availability percentage.
4. Compare the result with a 99.9% SLO.
5. Determine the remaining error budget.

### 🖆 Lab: Design a Multi-Zone Application

**Objective:** Build a highly available cloud application design.

Requirements:

* Two availability zones.
* Multiple application instances.
* Load balancing.
* Database redundancy.
* Health checks.
* Centralized monitoring.

Tasks:

1. Draw the architecture using Mermaid.
2. Identify failure domains.
3. Define traffic distribution.
4. Design application health checks.
5. Describe database failover.
6. Explain expected behavior when one zone fails.

### 🖆 Lab: Evaluate Failover

**Objective:** Verify the behavior of a redundant application.

Tasks:

1. Deploy multiple application instances.
2. Configure health checks.
3. Confirm normal traffic distribution.
4. Simulate an instance failure.
5. Observe traffic redirection.
6. Measure recovery time.
7. Review application errors.
8. Document test results.

### 🖆 Lab: Define an Availability SLO

**Objective:** Create an availability objective for a web application.

Tasks:

1. Define a user-facing availability SLI.
2. Select a measurement window.
3. Set an availability target.
4. Calculate the error budget.
5. Define alert conditions.
6. Establish an error-budget review process.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is high availability?
2. What is availability?
3. How is availability calculated?
4. What is the difference between availability and reliability?
5. What is fault tolerance?
6. What is resilience?
7. What is the difference between availability and durability?
8. What is downtime?
9. What is a single point of failure?
10. What is a failure domain?
11. Why should workloads be distributed across availability zones?
12. What is a cloud region?
13. What is a multi-region architecture?
14. What is graceful degradation?
15. What is an SLA?
16. What is an SLI?
17. What is an SLO?
18. What is an error budget?
19. What is the difference between liveness and readiness checks?
20. Why is failover testing important?
21. What is chaos engineering?
22. Why is database redundancy important?
23. Why is replication different from backup?
24. What is MTTD?
25. What is MTTR?

### 🖆 Practical Questions

1. Calculate annual downtime for a 99.9% availability target.
2. Calculate availability for a service with 60 minutes of downtime in 30 days.
3. Identify single points of failure in a three-tier application.
4. Design a multi-zone application architecture.
5. Explain how a load balancer handles an unhealthy backend.
6. Describe a database failover scenario.
7. Define an availability SLI and SLO.
8. Calculate a 30-day error budget for a 99.95% time-based availability objective.
9. Design a controlled failover test.
10. Explain how to verify service recovery after a zone failure.

### 🖆 Knowledge Check Answers

1. The ability of a system to remain operational and accessible for a defined period.
2. The proportion of time a service is operational when expected.
3. Uptime divided by total observation time, multiplied by 100.
4. Availability measures operational accessibility; reliability measures failure-free operation over a period.
5. The ability to continue operating despite component failures.
6. The ability to withstand, recover from, and adapt to disruptions.
7. Availability concerns access to a service; durability concerns preservation of data.
8. A period when a service cannot provide its expected functionality.
9. A component whose failure can interrupt a critical service.
10. A set of resources that may fail together.
11. It reduces exposure to localized infrastructure failures.
12. A geographical area containing cloud infrastructure and services.
13. An architecture that distributes components across geographically separate regions.
14. Preserving essential functionality when optional components fail.
15. A formal service commitment.
16. A measurable indicator of service behavior.
17. A target value for an SLI over a defined period.
18. The permitted amount of unreliability under an SLO.
19. Liveness determines whether a process should restart; readiness determines whether it can receive traffic.
20. It verifies that the recovery mechanism works as expected.
21. Controlled failure experiments used to evaluate resilience.
22. It reduces the risk that database failure makes the entire application unavailable.
23. Replication supports availability; backups preserve recoverable historical copies.
24. Mean Time to Detect.
25. Mean Time to Recover.
26. Approximately 8 hours, 45 minutes, and 36 seconds per year.
27. Approximately 99.8611%.
28. Multiple web, application, and database dependencies without independent redundancy.
29. Distribute application instances and data services across two or more availability zones.
30. A load balancer removes or stops sending traffic to an unhealthy backend.
31. Promote an eligible replica, redirect database connections, and verify consistency and application recovery.
32. Example: successful HTTP request percentage measured over 30 days with a 99.9% target.
33. Approximately 21.6 minutes of permitted downtime over 30 days.
34. Define the failure, establish expected behavior, execute controlled disruption, observe results, and document findings.
35. Verify application requests, database health, data consistency, monitoring alerts, and recovery time.

# 🗁 Conclusion

High availability is a fundamental cloud architecture requirement for services that must remain accessible despite infrastructure and application failures.

It is achieved through redundancy, workload distribution, fault isolation, health checks, automated recovery, and continuous monitoring.

A reliable high availability strategy must cover every critical layer, including compute, networking, databases, storage, and external dependencies.

The most important principle is to design for failure rather than assume that infrastructure will always work correctly.

High availability should also be measured and tested regularly against clearly defined business objectives.
