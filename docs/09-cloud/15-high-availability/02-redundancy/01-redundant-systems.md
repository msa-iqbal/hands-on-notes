# Redundant Systems

A redundant system is an infrastructure or application design that uses multiple components, resources, or service instances to maintain operation when one or more components fail.

Redundant systems are fundamental to highly available cloud architectures. They reduce dependency on individual resources and provide alternative processing, storage, networking, or service capabilities.

A redundant system must do more than contain duplicate components. It must also detect failures, isolate affected resources, redirect workloads, preserve required state, and maintain sufficient capacity.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Explain the architecture of redundant systems.
* Identify redundant infrastructure components.
* Understand redundancy models and configurations.
* Distinguish component redundancy from system-level redundancy.
* Design redundant compute, network, database, and storage systems.
* Understand failure detection and automatic recovery.
* Identify common-mode failures and hidden dependencies.
* Evaluate redundant system capacity and reliability.

# 🗁 What Is a Redundant System?

A redundant system contains additional components that can support or replace failed components.

Consider a system with one application server:

```mermaid
flowchart TD
    U[Users] --> A[Application Server]
    A --> DB[(Database)]
```

If the application server fails, users cannot access the application.

A redundant version contains multiple application servers:

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[Application Server A]
    LB --> B[Application Server B]
    A --> DB[(Database)]
    B --> DB
```

When one application server fails, the load balancer can direct requests to the healthy server.

However, the load balancer and database must also be designed for availability. Otherwise, they can remain single points of failure.

# 🗁 Characteristics of Redundant Systems

A well-designed redundant system generally has the following characteristics:

**Multiple Components**

Critical functions are provided by more than one component.

**Failure Detection**

The system can identify when a component becomes unhealthy.

**Failover Capability**

Workloads can move to an alternative component when required.

**Failure Isolation**

A failure in one component should not unnecessarily affect other components.

**Capacity Management**

Remaining resources can handle workloads after a component failure.

**State Management**

Application and data state remain consistent or recoverable during transitions.

**Monitoring**

System health, replication, capacity, and failover events are continuously observed.

# 🗁 Component-Level Redundancy

Component-level redundancy protects individual infrastructure components.

Examples include:

| Component | Redundant design |
|---|---|
| Application server | Multiple application instances |
| Database | Primary and standby nodes |
| Network router | Multiple routers |
| Network connection | Multiple independent links |
| Storage controller | Redundant controllers |
| Power supply | Dual power supplies |
| DNS | Multiple authoritative name servers |
| Cache | Multiple cache nodes or managed distributed cache |

Component redundancy is useful, but it does not automatically make the complete service highly available.

For example, two application servers connected to one unavailable database cannot provide normal application functionality.

# 🗁 System-Level Redundancy

System-level redundancy protects the complete service by distributing critical functions across multiple independent components.

A redundant application system may include:

* Multiple application instances.
* Highly available load balancing.
* Redundant database infrastructure.
* Distributed storage.
* Alternative network paths.
* Independent monitoring.
* Automated recovery mechanisms.

```mermaid
flowchart TD
    U[Users] --> DNS[DNS]
    DNS --> LB[Highly Available Load Balancer]

    LB --> A[Application Instance A]
    LB --> B[Application Instance B]

    A --> DB[(Highly Available Database)]
    B --> DB

    A --> S[(Redundant Storage)]
    B --> S

    DB --> M[Monitoring]
    A --> M
    B --> M
```

The complete dependency chain must be considered when designing system-level redundancy.

# 🗁 Redundant Compute Systems

Redundant compute systems provide multiple processing resources.

Common approaches include:

* Multiple virtual machines.
* Multiple physical servers.
* Container replicas.
* Kubernetes deployments.
* Managed application instances.
* Auto Scaling groups.
* Distributed worker nodes.

Example of a redundant compute cluster:

```mermaid
flowchart TD
    U[Incoming Requests] --> LB[Load Balancer]
    LB --> N1[Compute Node 1]
    LB --> N2[Compute Node 2]
    LB --> N3[Compute Node 3]

    N1 --> DB[(Shared Data Service)]
    N2 --> DB
    N3 --> DB
```

The system should maintain enough available compute capacity to handle expected workloads when a node becomes unavailable.

# 🗁 Redundant Network Systems

Redundant network systems provide alternative paths between network endpoints.

A basic redundant topology may include multiple routers and switches.

```mermaid
flowchart TD
    U[External Network] --> R1[Router A]
    U --> R2[Router B]

    R1 --> S1[Switch A]
    R2 --> S2[Switch B]

    S1 --> APP[Application Network]
    S2 --> APP
```

Network redundancy can be implemented through:

* Multiple network interfaces.
* Redundant switches.
* Redundant routers.
* Link aggregation.
* Dynamic routing.
* Multiple internet providers.
* Redundant gateways.

Routing protocols and network configuration determine how traffic uses alternative paths after a failure.

# 🗁 Redundant Database Systems

Redundant database systems maintain additional database nodes to improve availability and support recovery.

Common database models include:

**Primary-Standby**

A primary database processes writes while a standby receives replicated data.

**Primary-Replica**

A primary database handles writes while replicas can serve eligible read operations.

**Multi-Primary**

Multiple nodes accept writes under a supported distributed consistency model.

```mermaid
flowchart TD
    APP[Application] --> P[(Primary Database)]
    P -->|Replication| S1[(Standby 1)]
    P -->|Replication| S2[(Standby 2)]

    P -. Primary Failure .-> S1
    S1 --> APP
```

Important considerations include:

* Replication mode.
* Replication lag.
* Transaction consistency.
* Automatic promotion.
* Split-brain prevention.
* Connection routing.
* Backup and restoration.

# 🗁 Redundant Storage Systems

Redundant storage systems protect access to data when storage components fail.

Common techniques include:

* RAID.
* Replicated block storage.
* Distributed file systems.
* Object storage replication.
* Erasure coding.
* Multiple storage controllers.

A storage design should consider both data durability and availability.

For example, object storage may maintain multiple internal copies or use erasure coding to tolerate failures. The exact behavior depends on the storage service and configuration.

Redundant storage does not eliminate the need for independent backups.

# 🗁 Redundancy Models

Different redundancy models provide different levels of spare capacity.

| Model | Description | Example |
|---|---|---|
| N | Only the required capacity | 3 servers for 3-server demand |
| N+1 | Required capacity plus one spare | 4 servers for 3-server demand |
| N+N | Two complete capacity sets | 6 servers for 3-server demand |
| 2N+1 | Two full sets plus one additional component | 7 servers for 3-server demand |

The appropriate model depends on the criticality of the service, expected failure scenarios, and cost constraints.

# 🗁 Active-Active Redundant Systems

In active-active systems, multiple components perform production work simultaneously.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[Active Node A]
    LB --> B[Active Node B]
    LB --> C[Active Node C]
```

Benefits:

* Uses the capacity of multiple nodes.
* Supports load distribution.
* Can continue operation after an individual node failure.
* Supports horizontal scaling.

Challenges:

* Shared-state coordination.
* Distributed transactions.
* Session consistency.
* Data synchronization.
* Traffic management.

Active-active architectures are especially useful for stateless services and distributed applications.

# 🗁 Active-Passive Redundant Systems

In active-passive systems, one component performs production work while another remains available for takeover.

```mermaid
flowchart TD
    U[Users] --> A[Active System]
    A -->|State Synchronization| P[Passive Standby]

    A -. Failure .-> F[Failover Process]
    F --> P
    P --> U
```

Benefits:

* Suitable for many stateful workloads.
* Can simplify write ownership.
* Provides a dedicated recovery component.

Challenges:

* Standby capacity may be underused.
* Failover may introduce downtime.
* Standby synchronization must be monitored.
* Takeover procedures must be tested.

# 🗁 Failure Detection in Redundant Systems

Redundant systems need reliable mechanisms to identify unhealthy components.

Common techniques include:

**Health Checks**

Periodically test whether a service or resource is operating correctly.

**Heartbeats**

Components exchange periodic signals to indicate that they are still active.

**Synthetic Monitoring**

Automated requests test actual application functionality from a user perspective.

**Node Monitoring**

Infrastructure monitoring evaluates CPU, memory, disk, network, and process health.

**Dependency Monitoring**

Checks whether databases, queues, storage, and external services are reachable.

A typical failure detection workflow:

```mermaid
flowchart TD
    A[Monitor Component] --> B{Component Healthy?}
    B -->|Yes| C[Continue Normal Operation]
    B -->|No| D[Confirm Failure]
    D --> E[Isolate Unhealthy Component]
    E --> F[Redirect Workload]
    F --> G[Monitor Remaining Capacity]
    G --> H[Replace or Recover Component]
```

Failure detection must account for temporary latency, network partitions, and false positives.

# 🗁 Automatic Failover

Automatic failover moves workloads from a failed component to an available alternative without requiring manual intervention for every failure.

Examples include:

* A load balancer removing an unhealthy application instance.
* A database service promoting a standby node.
* A cluster manager restarting a failed workload.
* A routing protocol selecting an alternative network path.
* A global traffic manager redirecting requests to another region.

Automatic failover should include:

* Reliable health detection.
* Defined failure thresholds.
* Safe state transitions.
* Traffic redirection.
* Recovery monitoring.
* Alerting and incident records.

Automation should not trigger repeated or conflicting recovery actions.

# 🗁 Split-Brain Conditions

Split-brain occurs when two or more nodes incorrectly believe they are the authoritative active node in a system that expects a single active owner.

This can create:

* Conflicting writes.
* Inconsistent database state.
* Duplicate processing.
* Data corruption.
* Incorrect service behavior.

Split-brain prevention techniques include:

* Quorum-based decisions.
* Fencing mechanisms.
* Leader election.
* Distributed consensus.
* Lease-based ownership.
* Network partition handling.

For stateful systems, a failover design must define how ownership is established and how an isolated former primary is prevented from continuing unsafe writes.

# 🗁 Quorum-Based Redundancy

Quorum is a voting mechanism used by distributed systems to determine whether enough members are available to make a valid decision.

For a cluster with three voting members, a majority quorum requires two votes.

$$
Quorum = \left\lfloor \frac{N}{2} \right\rfloor + 1
$$

Where:

* \(N\) is the total number of voting members.
* Quorum is the minimum number of votes required for a majority.

Examples:

| Voting members | Majority quorum |
|---:|---:|
| 1 | 1 |
| 3 | 2 |
| 5 | 3 |
| 7 | 4 |

Quorum helps distributed systems avoid conflicting decisions during certain failure scenarios. Its exact behavior depends on the consensus or clustering implementation.

# 🗁 Failure Isolation

Failure isolation prevents a failure in one component from spreading to other components.

Examples include:

* Separate availability zones.
* Network segmentation.
* Independent application instances.
* Resource limits.
* Bulkheads.
* Process isolation.
* Independent deployment groups.

A redundant system should avoid shared dependencies that can cause every replica to fail simultaneously.

# 🗁 Redundant Systems in Cloud Computing

Cloud providers offer managed capabilities that support redundant system designs.

**AWS**

* EC2 Auto Scaling.
* Elastic Load Balancing.
* Multi-AZ database deployments.
* Route 53 routing policies.
* S3 storage durability and replication options.

**Microsoft Azure**

* Virtual Machine Scale Sets.
* Azure Load Balancer.
* Application Gateway.
* Availability Zones.
* Azure SQL high availability.
* Storage redundancy options.

**Google Cloud**

* Managed instance groups.
* Cloud Load Balancing.
* Regional managed services.
* Cloud SQL high availability.
* Cloud Storage replication options.

Service-specific configuration determines the actual failure protection and recovery behavior.

# 🗁 Kubernetes and Redundant Workloads

Kubernetes supports redundant application workloads through Deployments, ReplicaSets, scheduling, and health probes.

Example Deployment:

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
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 20
```

This configuration requests three replicas and defines readiness and liveness checks.

For stronger availability, consider:

* Pod anti-affinity.
* Topology spread constraints.
* Multiple worker nodes.
* Multiple availability zones.
* Pod disruption budgets.
* Resource requests and limits.
* Cluster and control-plane availability.

Three replicas scheduled onto one worker node do not provide full node-level redundancy.

# 🗁 Redundant System Monitoring

Monitoring should verify that redundancy is functioning as intended.

Important indicators include:

| Metric | Purpose |
|---|---|
| Healthy instance count | Measures available application capacity |
| Failed instance count | Identifies unhealthy resources |
| Replication lag | Measures data synchronization delay |
| Failover duration | Measures recovery time |
| Request error rate | Measures application failures |
| Request latency | Measures user-facing performance |
| CPU utilization | Identifies capacity pressure |
| Database connection health | Measures database accessibility |
| Network path availability | Detects connectivity problems |
| Storage health | Identifies storage component failures |

Monitoring should also alert when redundancy is degraded.

For example, an application may remain available with two healthy instances, but if its target capacity is three instances, the system is operating with reduced protection.

# 🗁 Common Design Mistakes

| Mistake | Impact | Improvement |
|---|---|---|
| Replicas share one failure domain | Simultaneous component failure | Distribute across independent domains |
| No health checks | Failed nodes continue receiving traffic | Implement suitable health checks |
| No standby monitoring | Standby may be unusable | Monitor synchronization and readiness |
| Insufficient capacity | Remaining nodes become overloaded | Perform failure-capacity planning |
| No split-brain prevention | Conflicting writes | Use quorum and fencing where appropriate |
| Replication treated as backup | Corruption may propagate | Maintain independent backups |
| Unverified automation | Failover may cause additional failures | Test recovery procedures |
| Shared critical dependencies | Entire system remains vulnerable | Map and isolate dependencies |

# 🗁 Practical Lab: Build a Redundant Application System

Design a redundant web application with the following requirements:

* Three application instances.
* Two availability zones.
* A load balancer.
* A highly available database.
* Independent backup storage.
* Health monitoring.
* Automatic removal of unhealthy application instances.

Tasks:

1. Draw the complete architecture using Mermaid.
2. Identify every single point of failure.
3. Explain what happens when one application instance fails.
4. Explain what happens when an availability zone fails.
5. Describe how database failover works.
6. Identify which components need independent backups.
7. Define the monitoring metrics and alerts.

# 🗁 Practical Lab: Kubernetes Redundancy

Deploy a three-replica application using Kubernetes.

Tasks:

1. Create a Deployment with three replicas.
2. Configure readiness and liveness probes.
3. Expose the Deployment using a Service.
4. Inspect pod distribution across worker nodes.
5. Delete one pod and observe its replacement.
6. Simulate a worker-node failure in a test cluster.
7. Evaluate whether the remaining nodes have enough capacity.

Useful commands:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
kubectl get services
kubectl describe deployment web-app
kubectl delete pod <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

# 🗁 Best Practices

* Design redundancy around business-critical service requirements.
* Map all dependencies before implementing redundancy.
* Distribute components across independent failure domains.
* Maintain sufficient capacity to survive expected failures.
* Use health checks and automated failover carefully.
* Monitor active and standby components.
* Prevent split-brain conditions in stateful systems.
* Keep independent backups of critical data.
* Test component, node, and zone failure scenarios.
* Review recovery behavior after infrastructure changes.
* Document failover procedures and system ownership.
* Measure availability from the perspective of actual users.

# 🗁 Knowledge Check

1. What is a redundant system?
2. How does system-level redundancy differ from component-level redundancy?
3. What is the difference between active-active and active-passive systems?
4. Why is failure detection important?
5. What is automatic failover?
6. What is split-brain?
7. How does quorum help distributed systems?
8. Why should redundant components be distributed across failure domains?
9. What is the purpose of readiness and liveness probes in Kubernetes?
10. Why must a redundant system maintain sufficient spare capacity?

# 🗁 Summary

A redundant system uses multiple components and recovery mechanisms to maintain service operation when individual resources fail.

Effective redundant systems combine independent infrastructure, failure detection, failover, state management, capacity planning, and monitoring.

The most important design principle is to avoid shared failure dependencies. Multiple copies of a component provide limited protection if all copies depend on the same vulnerable infrastructure or service.

A properly engineered redundant system must be tested under realistic failure conditions to verify that it can continue operating as intended.
