# Failover

Failover is the process of automatically or manually switching workloads, services, or operations from a failed or unhealthy component to an alternative component.

It is a fundamental mechanism in high-availability and fault-tolerant architectures. When a primary resource becomes unavailable, failover allows another resource to take over its responsibilities and restore or maintain service availability.

In cloud computing, failover is commonly used with application servers, databases, network infrastructure, load balancers, storage systems, and geographically distributed applications.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Define failover and explain its importance.
* Understand automatic and manual failover.
* Distinguish failover from failback.
* Explain active-active and active-passive failover.
* Understand health checks and failure detection.
* Learn database and infrastructure failover mechanisms.
* Identify split-brain and failover-related risks.
* Design and test a failover strategy.

# 🗁 What Is Failover?

Failover is the transition of a workload from a primary component to an alternative component when the primary component fails or becomes unhealthy.

Consider an application using a primary and standby server.

Under normal conditions, the primary server handles requests.

If the primary server fails, the standby server takes over.

```mermaid
flowchart TD
    U[Users] --> P[Primary Server]
    P -->|Failure Detected| F[Failover Process]
    F --> S[Standby Server]
    S --> U
```

The objective is to reduce service interruption and maintain application functionality.

Failover does not necessarily mean that recovery is instantaneous. The time required depends on failure detection, decision-making, resource activation, state synchronization, and traffic redirection.

# 🗁 Why Failover Is Important

Failover helps organizations:

* Maintain service availability during infrastructure failures.
* Reduce application downtime.
* Protect critical business operations.
* Recover from database and server failures.
* Support maintenance activities.
* Improve infrastructure resilience.
* Reduce dependence on individual resources.
* Support business continuity requirements.

Without a working failover mechanism, redundant infrastructure may exist but remain unused when a failure occurs.

# 🗁 How Failover Works

A typical failover process involves several stages:

1. Monitor the health of the primary component.
2. Detect a failure or unacceptable health condition.
3. Confirm that the failure is genuine.
4. Determine whether an alternative component is ready.
5. Activate or promote the alternative component.
6. Redirect traffic or workloads.
7. Verify that the service is functioning.
8. Notify operators and record the incident.

```mermaid
flowchart TD
    A[Monitor Primary Component] --> B{Healthy?}
    B -->|Yes| A
    B -->|No| C[Confirm Failure]
    C --> D{Standby Available?}
    D -->|No| E[Raise Critical Alert]
    D -->|Yes| F[Activate Standby]
    F --> G[Redirect Traffic]
    G --> H[Verify Service]
    H --> I[Record Failover Event]
```

The failover process should include safeguards against false failure detection and conflicting ownership.

# 🗁 Types of Failover

Failover can be classified according to how the transition is initiated.

**Automatic Failover**

Automatic failover occurs when the system detects a failure and switches to an alternative resource without requiring an operator to initiate the transition.

Examples:

* A database service promotes a standby node.
* A load balancer removes an unhealthy application instance.
* A cluster manager restarts a workload on another node.
* A global traffic manager redirects users to another region.

Advantages:

* Faster response to supported failures.
* Reduced manual intervention.
* Consistent execution of recovery procedures.
* Useful for frequently occurring infrastructure failures.

Challenges:

* Incorrect health checks may trigger unnecessary failovers.
* Automation can create cascading failures if poorly designed.
* Some recovery decisions require human judgment.

**Manual Failover**

Manual failover requires an administrator or operator to initiate the transition.

Examples:

* Promoting a database replica manually.
* Switching traffic to a secondary region.
* Activating a standby environment.
* Changing routing configuration during an incident.

Advantages:

* Provides human control.
* Useful for complex or uncertain failures.
* Allows operators to validate the situation before switching.

Challenges:

* Takes longer than well-designed automation.
* Requires trained personnel.
* May introduce operational mistakes.
* Depends on documented procedures and access availability.

# 🗁 Active-Active Failover

In an active-active architecture, multiple components serve production traffic simultaneously.

If one component fails, the remaining healthy components continue processing requests.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[Active Node A]
    LB --> B[Active Node B]
    LB --> C[Active Node C]

    A -. Failure .-> X[Node Removed from Traffic]
    X --> LB
```

The load balancer or service discovery mechanism must detect unhealthy nodes and stop directing new requests to them.

Advantages:

* Workloads are already distributed.
* Remaining nodes can continue serving traffic.
* Available capacity is used during normal operation.
* Often supports horizontal scaling.

Important considerations:

* Remaining nodes must have sufficient capacity.
* Shared state must be handled correctly.
* Existing connections may be interrupted.
* Distributed operations may require coordination.

# 🗁 Active-Passive Failover

In an active-passive architecture, one component serves production traffic while another remains ready to take over.

```mermaid
flowchart TD
    U[Users] --> A[Active Primary]
    A -->|State Replication| S[Passive Standby]

    A -. Failure .-> F[Failover Controller]
    F --> S
    S --> U
```

The standby may operate in different readiness states:

* Hot standby: Fully running and ready for rapid takeover.
* Warm standby: Partially running and requires additional activation.
* Cold standby: Not running or fully provisioned until needed.

Advantages:

* Suitable for many stateful systems.
* Can simplify single-writer database architectures.
* Provides a dedicated recovery resource.

Important considerations:

* Standby readiness must be monitored.
* Replication lag may affect data recovery.
* Failover can interrupt active connections.
* Activation procedures must be tested.

# 🗁 Automatic vs Manual Failover

| Feature | Automatic failover | Manual failover |
|---|---|---|
| Initiation | System-controlled | Operator-controlled |
| Response time | Usually faster | Usually slower |
| Human intervention | Limited | Required |
| Consistency | Depends on automation quality | Depends on operator procedure |
| Suitable for | Known and detectable failures | Complex or uncertain incidents |
| Main risk | False or unnecessary failover | Delayed or incorrect action |

Many production architectures combine both approaches. Automatic failover handles known failure scenarios, while operators retain control over complex recovery decisions.

# 🗁 Failover vs Failback

Failover and failback are different operational processes.

**Failover**

Moves workloads from the primary component to an alternative component after a failure.

**Failback**

Returns workloads to the original or preferred component after it has recovered and is considered safe to use.

Example:

```mermaid
flowchart TD
    A[Primary Active] --> B{Primary Failure?}
    B -->|No| A
    B -->|Yes| C[Failover to Standby]
    C --> D[Standby Active]
    D --> E[Primary Recovered]
    E --> F[Validate and Synchronize]
    F --> G[Failback to Preferred Primary]
    G --> A
```

Failback should not happen automatically in every environment. Operators may need to validate data consistency, application health, and infrastructure stability first.

# 🗁 Health Checks and Failure Detection

Failover depends on reliable failure detection.

Common mechanisms include:

**Heartbeat Monitoring**

A component periodically sends signals indicating that it is active.

If expected heartbeats stop arriving, the monitoring system may suspect a failure.

**Health Checks**

A monitoring service checks whether a resource or application endpoint is functioning.

**Synthetic Checks**

Automated requests simulate real user interactions to verify actual service functionality.

**Infrastructure Monitoring**

Metrics such as CPU, memory, network connectivity, and process health help identify infrastructure problems.

**Quorum Monitoring**

Distributed systems use voting mechanisms to determine whether enough members are available to make safe decisions.

A health check should evaluate meaningful functionality rather than only confirming that a process exists.

# 🗁 Failure Detection Challenges

Failure detection is not always straightforward.

A component may appear unavailable because of:

* Network congestion.
* Temporary packet loss.
* High response latency.
* DNS resolution problems.
* Firewall configuration.
* Resource exhaustion.
* A slow dependency.
* A monitoring-system failure.

A timeout does not always prove that a component has failed.

Use appropriate health-check intervals, thresholds, retries, and confirmation mechanisms to reduce false positives.

# 🗁 Database Failover

Database failover transfers database responsibilities from a failed primary node to an available replica or standby.

A typical primary-standby architecture works as follows:

```mermaid
flowchart TD
    APP[Application] --> P[(Primary Database)]
    P -->|Replication| S[(Standby Database)]

    P -. Failure .-> D[Failure Detection]
    D --> F[Promote Standby]
    F --> S

    S --> APP
```

A database failover process may include:

1. Detect primary database failure.
2. Determine whether the primary is genuinely unavailable.
3. Verify standby readiness and replication state.
4. Promote the standby to primary.
5. Update database endpoints or connection routing.
6. Reconnect applications.
7. Verify read and write operations.
8. Alert administrators.

Important database failover considerations include:

* Synchronous or asynchronous replication.
* Replication lag.
* Data loss tolerance.
* Transaction recovery.
* Connection-pool behavior.
* Primary-node fencing.
* Split-brain prevention.

# 🗁 Synchronous and Asynchronous Replication

Replication mode affects failover behavior and potential data loss.

**Synchronous Replication**

A transaction is acknowledged according to the configured replication commit policy.

This can reduce the risk of losing acknowledged transactions, but may increase write latency and depend on replica availability.

**Asynchronous Replication**

The primary acknowledges transactions without waiting for every replica to receive them.

This can reduce write latency, but a failure may result in recent transactions not yet replicated to the standby.

| Property | Synchronous | Asynchronous |
|---|---|---|
| Write latency | Potentially higher | Usually lower |
| Replication delay | Controlled by commit policy | May vary |
| Data-loss risk during failover | Lower under supported guarantees | Potentially higher |
| Network dependency | Stronger | Less restrictive |
| Common use | Strong consistency requirements | Latency-sensitive workloads |

The exact guarantees depend on the database technology, replication configuration, and failure scenario.

# 🗁 Network Failover

Network failover redirects communication through an alternative network path when a primary path or device fails.

Common mechanisms include:

* Dynamic routing protocols.
* First Hop Redundancy Protocols.
* Link aggregation.
* Multiple internet connections.
* Redundant routers.
* Redundant firewalls.

Example:

```mermaid
flowchart TD
    U[Users] --> R1[Primary Router]
    U --> R2[Backup Router]

    R1 --> N[Internal Network]
    R2 --> N

    R1 -. Failure .-> F[Routing Convergence]
    F --> R2
```

Network failover may involve routing convergence, gateway takeover, or traffic redirection.

Recovery time depends on detection timers, routing protocols, network topology, and device configuration.

# 🗁 Application Failover

Application failover moves requests from an unhealthy application instance to a healthy instance.

A load balancer can perform this function using health checks.

Example:

```mermaid
flowchart TD
    U[Clients] --> LB[Application Load Balancer]

    LB --> A[Application Instance A]
    LB --> B[Application Instance B]
    LB --> C[Application Instance C]

    A -. Unhealthy .-> X[Remove Instance A]
    X --> LB
```

Application failover should account for:

* Session state.
* In-flight requests.
* Database transactions.
* Background jobs.
* Message processing.
* External service dependencies.

Stateless application design generally makes application failover easier.

# 🗁 Cloud Failover Strategies

Cloud environments provide multiple approaches to failover.

**Instance-Level Failover**

Replace or restart an unhealthy virtual machine or container.

**Zone-Level Failover**

Redirect workloads to resources in another availability zone.

**Database Failover**

Promote a standby database or use managed database failover.

**Regional Failover**

Redirect traffic to another cloud region.

**Service-Level Failover**

Switch between alternative service instances or endpoints.

The correct strategy depends on the service's recovery requirements and the cloud service's supported capabilities.

# 🗁 Failover and Load Balancing

Load balancing and failover are closely related but perform different functions.

* Load balancing distributes workloads across available resources.
* Failover transfers or redirects workloads when a component becomes unavailable.

A load balancer can support failover by removing unhealthy targets from its routing pool.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]

    LB --> A[Healthy Instance A]
    LB --> B[Healthy Instance B]
    LB -.-> C[Unhealthy Instance C]

    C --> X[Excluded from Traffic]
```

A load balancer itself must also be deployed with an appropriate availability configuration.

# 🗁 Failover Time

Failover time is the duration required to move service operation from a failed component to an alternative component.

It may include:

* Failure detection time.
* Failure confirmation time.
* Decision-making time.
* Standby activation time.
* Data synchronization time.
* Traffic redirection time.
* Application recovery time.

A simplified model is:

$$
T_{failover} = T_{detection} + T_{decision} + T_{activation} + T_{routing}
$$

For example:

| Stage | Time |
|---|---:|
| Failure detection | 10 seconds |
| Decision | 3 seconds |
| Standby activation | 12 seconds |
| Traffic redirection | 5 seconds |
| Total | 30 seconds |

This is an illustrative calculation. Real systems may perform some operations in parallel, and actual recovery time must be measured through testing.

# 🗁 Relationship Between Failover, RTO, and RPO

Failover contributes to achieving recovery objectives.

**Recovery Time Objective (RTO)** defines the maximum acceptable service restoration time.

**Recovery Point Objective (RPO)** defines the maximum acceptable amount of data loss measured in time.

Example:

A service has:

* RTO: 5 minutes.
* RPO: 1 minute.

The recovery process should restore the service within five minutes while limiting data loss to approximately one minute or less.

Failover design must be evaluated against both targets.

# 🗁 Split-Brain and Fencing

Split-brain occurs when multiple nodes believe they are the active primary at the same time.

This can cause:

* Conflicting writes.
* Data inconsistency.
* Duplicate processing.
* Corrupted application state.

Fencing prevents a failed or isolated former primary from continuing to perform unsafe operations.

Common techniques include:

* Quorum-based leadership.
* Power fencing.
* Storage fencing.
* Lease-based ownership.
* Distributed consensus.
* Network isolation.

For stateful workloads, safe ownership transitions are essential before promoting a standby.

# 🗁 Kubernetes Failover

Kubernetes provides workload recovery mechanisms through its control plane and scheduling system.

A Deployment maintains the desired number of pod replicas.

If a pod terminates, Kubernetes attempts to create a replacement.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web
          image: nginx:stable
          ports:
            - containerPort: 80
```

Useful commands:

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl describe deployment web-app
kubectl delete pod <pod-name>
kubectl get pods -w
kubectl get nodes
kubectl get events --sort-by=.metadata.creationTimestamp
```

Kubernetes pod replacement is not the same as complete infrastructure failover.

Availability also depends on worker-node capacity, control-plane health, persistent storage, networking, and application dependencies.

# 🗁 Common Failover Mistakes

| Mistake | Consequence | Improvement |
|---|---|---|
| Unreliable health checks | False failover | Use meaningful health checks and thresholds |
| No standby monitoring | Standby may be unusable | Monitor readiness and replication |
| No split-brain protection | Conflicting active nodes | Use quorum and fencing |
| Insufficient spare capacity | Remaining nodes become overloaded | Plan for failure scenarios |
| Untested failover | Recovery may fail during incidents | Run regular failover exercises |
| Ignoring connection handling | Application requests fail during transition | Implement retries and reconnection |
| Automatic failback without validation | Data inconsistency or repeated outages | Validate before failback |
| No operational alerts | Operators remain unaware | Integrate monitoring and alerting |

# 🗁 Practical Lab: Simulate Application Failover

Scenario:

You have three application instances behind a load balancer.

Tasks:

1. Deploy three application instances.
2. Configure health checks.
3. Verify that all instances receive traffic.
4. Stop one application instance.
5. Observe whether the load balancer removes it from service.
6. Verify that the remaining instances continue processing requests.
7. Restart the failed instance.
8. Observe how it returns to the healthy pool.
9. Record the time required for detection and recovery.

Expected outcome:

The application should continue operating through the remaining healthy instances, provided they have sufficient capacity.

# 🗁 Practical Lab: Database Failover Planning

Scenario:

A production application uses a primary database and one standby replica.

Define a failover procedure containing:

* Primary failure detection.
* Standby health validation.
* Replication-state verification.
* Promotion procedure.
* Application connection update.
* Transaction verification.
* Operator notification.
* Primary recovery and resynchronization.

Document the expected RTO and RPO and describe how they will be measured.

# 🗁 Practical Lab: Failover Testing Checklist

Use this checklist in a non-production environment:

* [ ] Identify the primary and standby components.
* [ ] Confirm health monitoring is active.
* [ ] Verify that the standby is synchronized.
* [ ] Confirm the failover procedure.
* [ ] Simulate a primary failure.
* [ ] Verify automatic or manual takeover.
* [ ] Test application connectivity.
* [ ] Validate data consistency.
* [ ] Measure actual recovery time.
* [ ] Record errors and unexpected behavior.
* [ ] Test failback where applicable.
* [ ] Update operational documentation.

# 🗁 Best Practices

* Define failover requirements for every critical service.
* Use reliable health checks and failure-detection mechanisms.
* Maintain standby resources in a verified ready state.
* Distribute redundant components across independent failure domains.
* Ensure remaining resources can handle expected workloads.
* Prevent split-brain conditions in stateful systems.
* Plan application retries and connection recovery.
* Monitor replication lag and database health.
* Automate predictable recovery operations.
* Require validation before failback.
* Test failover under realistic failure conditions.
* Measure actual RTO and RPO.
* Document recovery procedures and escalation responsibilities.

# 🗁 Knowledge Check

1. What is failover?
2. How does automatic failover differ from manual failover?
3. What is the difference between failover and failback?
4. How does active-active failover work?
5. What is the purpose of a heartbeat?
6. Why is replication lag important during database failover?
7. What is split-brain?
8. How does fencing help prevent split-brain?
9. How do RTO and RPO relate to failover?
10. Why should failover be tested regularly?

# 🗁 Summary

Failover is the process of transferring workloads from failed or unhealthy components to alternative resources.

It can be automatic or manual and is commonly implemented in application, database, network, and cloud infrastructure architectures.

Reliable failover requires accurate failure detection, available standby resources, safe state transitions, workload redirection, sufficient capacity, and monitoring.

A failover mechanism should be tested regularly to verify that it meets the system's recovery objectives and does not introduce additional failures.
