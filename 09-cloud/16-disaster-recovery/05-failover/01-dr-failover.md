# Disaster Recovery Failover

Disaster recovery failover is the process of switching workloads, applications, databases, or network traffic from a failed primary environment to a designated recovery environment.

It is a critical part of disaster recovery because it allows organizations to restore services when the primary infrastructure becomes unavailable, unreliable, or unsafe to operate.

Failover may involve promoting a database replica, activating standby infrastructure, redirecting DNS traffic, changing load balancer configurations, or deploying applications in another cloud region.

A successful failover process must preserve data integrity, maintain security controls, minimize downtime, and satisfy the organization's Recovery Time Objective (RTO) and Recovery Point Objective (RPO).

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Understand disaster recovery failover.
* Differentiate failover from failback.
* Understand manual and automatic failover.
* Compare active-active and active-passive architectures.
* Understand database and application failover.
* Configure traffic redirection strategies.
* Identify split-brain risks.
* Understand failover validation.
* Design failover procedures.
* Measure failover performance.

# 🗁 What Is Disaster Recovery Failover?

Failover is the controlled transition of service operation from a primary environment to a secondary environment.

The primary environment normally handles production workloads. The secondary environment provides an alternative when the primary environment cannot continue operating.

Example:

* Primary region: AWS US East.
* Recovery region: AWS US West.
* Primary database: Main production database.
* Secondary database: Replicated database.
* Primary application: Production application.
* Recovery application: Standby application.

When the primary region experiences a major outage, the recovery environment can be activated.

# 🗁 Failover Architecture

```mermaid
flowchart TD
    U[Users] --> DNS[Global DNS or Traffic Manager]

    DNS --> P[Primary Region]
    DNS -. Failover .-> R[Recovery Region]

    subgraph Primary["Primary Region"]
        P --> PA[Application]
        PA --> PD[Primary Database]
    end

    subgraph Recovery["Recovery Region"]
        R --> RA[Recovery Application]
        RA --> RD[Replica Database]
    end

    PD -. Replication .-> RD
```

In normal operation, users access the primary region. During a disaster, traffic is redirected to the recovery region after the required recovery checks and activation steps.

# 🗁 Failover vs Failback

Failover and failback are related but different operations.

| Operation | Description |
|---|---|
| Failover | Switches workloads from the primary environment to the recovery environment |
| Failback | Returns workloads from the recovery environment to the preferred primary environment |

Example:

1. Primary region becomes unavailable.
2. Recovery region is activated.
3. Production traffic moves to the recovery region.
4. Primary region is repaired.
5. Data is synchronized.
6. Workloads are returned to the primary region through failback.

Failback requires careful planning because data may have changed while the recovery environment was serving production traffic.

# 🗁 Types of Failover

Failover can be categorized according to how the transition is initiated.

**Manual Failover**

An authorized operator initiates the transition after assessing the incident.

Characteristics:

* Human approval is required.
* Recovery steps are explicitly controlled.
* Suitable for complex or high-risk systems.
* Can take longer than automated failover.

**Automatic Failover**

Monitoring systems and orchestration mechanisms initiate failover when predefined conditions are met.

Characteristics:

* Reduces human intervention.
* Can reduce recovery time.
* Requires reliable health checks.
* Needs safeguards against false-positive failures.
* Requires automated data and traffic management.

**Semi-Automatic Failover**

Detection and recovery preparation are automated, but an authorized operator approves the final transition.

This approach balances automation with operational control.

# 🗁 Manual Failover Workflow

```mermaid
flowchart TD
    A[Primary Environment Failure] --> B[Monitoring Alert]
    B --> C[Incident Assessment]
    C --> D{Failover Required?}
    D -->|No| E[Continue Investigation]
    D -->|Yes| F[Obtain Authorization]
    F --> G[Verify Recovery Environment]
    G --> H[Check Data Recovery Point]
    H --> I[Activate Recovery Services]
    I --> J[Redirect Traffic]
    J --> K[Validate Applications]
    K --> L[Confirm Production Recovery]
```

Manual failover is useful when the consequences of an incorrect transition are significant.

# 🗁 Automatic Failover Workflow

```mermaid
flowchart TD
    A[Health Monitoring] --> B{Primary Healthy?}
    B -->|Yes| A
    B -->|No| C[Failure Detection]
    C --> D[Evaluate Failure Threshold]
    D --> E{Failure Confirmed?}
    E -->|No| A
    E -->|Yes| F[Activate Recovery Environment]
    F --> G[Promote or Connect Data Services]
    G --> H[Redirect Traffic]
    H --> I[Run Health Checks]
    I --> J{Recovery Successful?}
    J -->|No| K[Escalate Incident]
    J -->|Yes| L[Monitor Recovery Environment]
```

Automatic failover should use multiple health signals where appropriate. A temporary network interruption should not automatically trigger a destructive database promotion or an unnecessary regional transition.

# 🗁 Active-Passive Failover

In an active-passive architecture, the primary environment handles production traffic while the secondary environment remains on standby.

The standby environment may be:

* Fully provisioned.
* Partially provisioned.
* Running at reduced capacity.
* Provisioned only when needed.

During failover, the secondary environment becomes active.

Advantages:

* Clear primary ownership.
* Easier traffic management.
* Suitable for many stateful workloads.
* Can reduce normal operating costs when standby resources are minimal.

Limitations:

* Recovery requires activation steps.
* Standby resources may have limited capacity.
* Data replication lag can cause data loss.
* Failover procedures must be tested.

# 🗁 Active-Active Failover

In an active-active architecture, multiple environments serve production traffic simultaneously.

When one environment fails, traffic is distributed to the remaining healthy environments.

Advantages:

* Services remain available across multiple locations.
* Less dependence on a single primary environment.
* Traffic can be distributed geographically.
* Failover may require less infrastructure activation.

Limitations:

* More complex application architecture.
* Data consistency challenges.
* Potential cross-region latency.
* Higher infrastructure and operational costs.
* Requires careful traffic and session management.

# 🗁 Database Failover

Database failover switches database operations from a failed primary database to a healthy replica or secondary database.

Common approaches include:

* Synchronous replication.
* Asynchronous replication.
* Managed database failover.
* Database clustering.
* Replica promotion.
* Transaction log recovery.

A simplified database failover process:

```mermaid
flowchart TD
    A[Primary Database Failure] --> B[Detect Failure]
    B --> C[Evaluate Replica Health]
    C --> D[Check Replication Lag]
    D --> E{Replica Eligible?}
    E -->|No| F[Select Alternative Recovery Method]
    E -->|Yes| G[Promote Replica]
    G --> H[Update Database Endpoint]
    H --> I[Reconnect Applications]
    I --> J[Validate Transactions]
```

Before promoting a replica, recovery teams should verify:

* Replica health.
* Replication status.
* Data consistency.
* Replication lag.
* Database permissions.
* Application connectivity.
* Fencing of the previous primary where necessary.

# 🗁 Synchronous and Asynchronous Replication

Replication behavior affects failover data loss.

**Synchronous Replication**

The primary database waits for the required replica acknowledgment before confirming a write according to the configured replication guarantees.

It can reduce data loss but may increase latency and affect availability during network failures.

**Asynchronous Replication**

The primary database commits writes without waiting for the replica to receive every change.

This generally reduces write latency, but the replica may lag behind.

| Characteristic | Synchronous | Asynchronous |
|---|---|---|
| Write acknowledgment | Waits for required replica acknowledgment | Does not wait for every replica update |
| Replication lag | Typically very low for acknowledged writes | May vary |
| Write latency | Can be higher | Usually lower |
| Data loss risk | Lower under supported guarantees | Depends on replication lag |
| Network dependency | Stronger | More tolerant of temporary delay |

The actual guarantees depend on the database engine, replication mode, acknowledgment configuration, and failure scenario.

# 🗁 Application Failover

Application failover moves application processing from the primary application environment to an alternative environment.

It may involve:

* Activating standby application servers.
* Deploying containers in another region.
* Updating application configuration.
* Connecting to the recovered database.
* Restoring secrets and certificates.
* Reconfiguring service endpoints.
* Updating load balancer targets.

Stateless applications are generally easier to move because they do not depend on local persistent session or application state.

Stateful applications require additional planning for session recovery, storage synchronization, and transaction consistency.

# 🗁 Network Failover

Network failover redirects traffic when a primary network path, endpoint, or region becomes unavailable.

Common techniques include:

* DNS failover.
* Global load balancing.
* BGP routing changes.
* VPN redundancy.
* Multiple internet connections.
* Reverse proxy routing.
* Cloud traffic managers.

Network failover should account for DNS caching, routing convergence, connection persistence, firewall policies, and external dependencies.

# 🗁 DNS-Based Failover

DNS-based failover changes DNS responses so clients resolve a service to a healthy endpoint.

Example:

Normal operation:

```text
app.example.com -> 203.0.113.10
```

After failover:

```text
app.example.com -> 198.51.100.20
```

The DNS provider may use health checks and routing policies to select a healthy endpoint.

Important considerations:

* DNS TTL.
* Resolver caching.
* Client caching behavior.
* Health-check accuracy.
* TLS certificate validity.
* Endpoint readiness.

DNS changes do not guarantee immediate traffic movement because clients and recursive resolvers may continue using cached records.

# 🗁 Load Balancer Failover

Load balancers distribute traffic across healthy application instances.

A load balancer may remove unhealthy targets and direct requests to remaining healthy targets.

Cross-region failover may use:

* Global load balancers.
* Regional load balancers.
* Traffic management services.
* Reverse proxies.
* Anycast-based routing where supported.

Health checks should verify meaningful application behavior rather than only whether a server responds to a network connection.

# 🗁 Failover Health Checks

Health checks determine whether a service is ready to receive production traffic.

Common health checks include:

**Infrastructure Health**

* VM availability.
* Container health.
* Network connectivity.
* Storage availability.

**Application Health**

* HTTP health endpoints.
* API response status.
* Application process status.
* Dependency connectivity.

**Database Health**

* Database availability.
* Replica status.
* Replication lag.
* Read and write capability.

**Business Health**

* Successful authentication.
* Successful transactions.
* Critical business workflow completion.

A service should not be considered fully recovered merely because its process has started.

# 🗁 Split-Brain Problem

Split-brain occurs when two systems incorrectly believe they are both the authoritative primary system.

This is particularly dangerous in distributed databases and clustered environments.

Possible consequences include:

* Conflicting writes.
* Data divergence.
* Duplicate processing.
* Inconsistent transactions.
* Difficult reconciliation.

Example:

```mermaid
flowchart TD
    A[Network Partition] --> B[Primary Node]
    A --> C[Secondary Node]

    B --> D[Believes It Is Primary]
    C --> E[Believes It Is Primary]

    D --> F[Accepts Writes]
    E --> G[Accepts Writes]

    F --> H[Conflicting Data]
    G --> H
```

Split-brain prevention techniques include:

* Quorum-based decisions.
* Leader election.
* Fencing mechanisms.
* Distributed consensus.
* Witness nodes.
* Reliable failure detection.
* Single-writer ownership.

# 🗁 Fencing and Quorum

**Fencing**

Fencing prevents a failed or isolated primary system from continuing to access shared resources or accepting writes after another system has taken over.

Fencing mechanisms may include:

* Storage fencing.
* Power fencing.
* Lease expiration.
* Network isolation.
* Database-level primary ownership controls.

**Quorum**

Quorum is the minimum number of participating members required to make a valid cluster decision.

A quorum-based system helps prevent isolated groups of nodes from independently becoming authoritative.

Quorum design must consider node placement, failure domains, and witness availability.

# 🗁 Cloud Provider Failover Services

Major cloud providers offer services and capabilities that support failover.

| Cloud Provider | Example Services |
|---|---|
| AWS | Route 53, Elastic Load Balancing, RDS Multi-AZ, AWS Elastic Disaster Recovery |
| Microsoft Azure | Azure Site Recovery, Azure Traffic Manager, Azure Load Balancer, Azure SQL failover groups |
| Google Cloud | Cloud Load Balancing, Cloud DNS routing policies, regional managed database capabilities |

Service behavior and supported failover scenarios vary by product and configuration.

Recovery teams should verify service-specific limitations, replication guarantees, regional availability, and failover procedures.

# 🗁 Kubernetes Failover

Kubernetes supports workload rescheduling when individual nodes fail.

However, node-level recovery and regional disaster recovery are different problems.

A regional recovery strategy may require:

* A separate Kubernetes cluster.
* Replicated persistent data.
* Available container images.
* Restored secrets and configuration.
* Ingress and DNS updates.
* Application deployment automation.
* Database recovery.
* Traffic redirection.

Useful commands for checking cluster health:

```bash
kubectl get nodes

kubectl get pods -A

kubectl get deployments -A

kubectl get services -A

kubectl get events -A --sort-by=.metadata.creationTimestamp
```

Kubernetes does not automatically guarantee cross-region disaster recovery. The cluster, data, networking, and application dependencies must be included in the recovery architecture.

# 🗁 Failover Validation

After failover, verify that the recovery environment can safely serve production traffic.

Validation should include:

* Infrastructure availability.
* Database consistency.
* Application health.
* Authentication.
* API functionality.
* Network connectivity.
* TLS certificates.
* External integrations.
* Business transactions.
* Monitoring and logging.

A successful failover should be explicitly confirmed by the recovery team and relevant business owners.

# 🗁 Failover Testing

Failover testing verifies that the recovery environment and procedures work as expected.

Common test types include:

| Test Type | Description |
|---|---|
| Tabletop Exercise | Teams review procedures through a simulated scenario |
| Component Test | Tests a specific recovery component |
| Backup Restore Test | Verifies data restoration |
| Controlled Failover | Switches selected workloads in a controlled environment |
| Full DR Exercise | Tests a complete disaster recovery scenario |
| Chaos Experiment | Introduces controlled failures to evaluate resilience |

Tests should have defined objectives, scope, approvals, rollback procedures, and success criteria.

# 🗁 Failover Runbook

A failover runbook provides step-by-step instructions for switching production workloads.

Example:

```text
Disaster Recovery Failover Runbook

1. Confirm primary environment failure.
2. Open an incident record.
3. Assess the affected services.
4. Determine whether failover is required.
5. Obtain required authorization.
6. Verify recovery environment readiness.
7. Check database replication status.
8. Confirm the latest valid recovery point.
9. Fence or isolate the old primary where required.
10. Promote the recovery database.
11. Activate application services.
12. Verify network and security configuration.
13. Update load balancer or DNS routing.
14. Perform application health checks.
15. Execute critical business transactions.
16. Obtain service restoration approval.
17. Monitor recovery environment performance.
18. Record actual RTO and RPO.
19. Notify stakeholders.
20. Document the failover outcome.
```

A production runbook should include environment-specific commands, expected results, authorization requirements, escalation contacts, and rollback instructions.

# 🗁 Common Failover Problems

| Problem | Cause | Improvement |
|---|---|---|
| Failover does not trigger | Incorrect health checks | Review detection thresholds |
| False failover | Temporary network interruption | Use multiple failure signals |
| Recovery database is behind | Replication lag | Monitor replica health |
| Split-brain occurs | Previous primary remains active | Implement fencing and quorum |
| Application cannot connect | Incorrect endpoint configuration | Automate connection updates |
| Users still reach old region | DNS caching | Plan TTL and traffic management |
| Recovery environment lacks capacity | Insufficient resource planning | Test recovery capacity |
| Data becomes inconsistent | Uncoordinated recovery | Define data consistency procedures |
| Failover takes too long | Manual operational steps | Automate repeatable procedures |
| Failback fails | Poor synchronization planning | Test failback independently |

# 🗁 Practical Lab: Simulate Application Failover

Scenario:

A web application operates in a primary cloud region and has a standby environment in another region.

Tasks:

1. Document the application architecture.
2. Identify the primary and recovery endpoints.
3. Verify recovery infrastructure.
4. Check database replication.
5. Simulate primary application failure.
6. Activate the recovery application.
7. Validate database connectivity.
8. Redirect test traffic.
9. Execute application health checks.
10. Record failover duration.
11. Compare results with RTO and RPO.
12. Document problems and corrective actions.

Expected outcome:

A controlled failover exercise demonstrating that the recovery environment can serve the application.

# 🗁 Practical Lab: Database Failover Planning

Scenario:

A production database has one primary instance and one asynchronous replica.

Tasks:

1. Document the replication architecture.
2. Identify replication lag metrics.
3. Define failover authorization requirements.
4. Determine how the old primary will be fenced.
5. Define replica promotion steps.
6. Plan application endpoint updates.
7. Define consistency checks.
8. Document the possibility of data loss.
9. Test the process in a non-production environment.
10. Record actual recovery metrics.

Expected outcome:

A database failover runbook with clear promotion, validation, and recovery procedures.

# 🗁 Best Practices

* Define clear failover conditions.
* Use health checks that reflect actual service readiness.
* Distinguish temporary failures from regional disasters.
* Maintain a tested recovery environment.
* Monitor replication lag continuously.
* Protect against split-brain conditions.
* Use quorum and fencing where appropriate.
* Automate repeatable failover operations.
* Verify data integrity before accepting writes.
* Plan DNS and network traffic transitions.
* Test application dependencies.
* Document authorization and escalation procedures.
* Measure actual failover time and data loss.
* Test failback separately.
* Review and update failover runbooks regularly.

# 🗁 Knowledge Check

1. What is disaster recovery failover?
2. What is the difference between failover and failback?
3. How does manual failover differ from automatic failover?
4. What is an active-passive architecture?
5. What is an active-active architecture?
6. How does database replica promotion work?
7. What is the difference between synchronous and asynchronous replication?
8. Why is DNS caching important during failover?
9. What is split-brain?
10. How do fencing and quorum help prevent split-brain?
11. Why should health checks validate application dependencies?
12. What should a failover runbook contain?
13. Why should failover be tested before a disaster?
14. How are RTO and RPO measured during a failover exercise?

# 🗁 Summary

Disaster recovery failover switches production workloads from an unavailable or unhealthy primary environment to a recovery environment.

It may involve infrastructure activation, database promotion, application deployment, network changes, and traffic redirection.

Reliable failover requires accurate failure detection, data consistency controls, split-brain prevention, tested recovery procedures, and comprehensive service validation.

Organizations should regularly test failover and failback procedures to verify that their recovery architecture meets approved RTO and RPO objectives.
