# CAP Theorem

The CAP Theorem is a fundamental principle in distributed systems that explains the trade-offs between consistency, availability, and partition tolerance.

It states that when a network partition occurs, a distributed data system cannot simultaneously guarantee both strong consistency and availability for every request.

The theorem was introduced by computer scientist Eric Brewer and later formalized by Gilbert and Lynch.

Understanding CAP is essential when designing distributed databases, replicated storage systems, and large-scale applications.

# 🗁 What Is the CAP Theorem?

CAP represents three fundamental properties:

* **Consistency (C):** Every successful read returns the most recent completed write or an error.
* **Availability (A):** Every request received by a non-failing node eventually receives a successful response.
* **Partition Tolerance (P):** The system continues operating according to its defined behavior despite communication failures between nodes.

The theorem establishes that when a network partition occurs, a distributed system must choose between guaranteeing consistency and guaranteeing availability.

```mermaid
flowchart TD
    A[CAP Theorem] --> B[Consistency]
    A --> C[Availability]
    A --> D[Partition Tolerance]

    B --> E[Latest Consistent Data]
    C --> F[Successful Responses]
    D --> G[Handle Network Partitions]

    G --> H{Network Partition Occurs}
    H --> I[Prioritize Consistency]
    H --> J[Prioritize Availability]
```

# 🗁 The Three CAP Properties

# 🗁 Consistency

Consistency in CAP refers to linearizability.

A system is linearizable when operations appear to execute atomically in an order that respects real-time ordering.

For example, consider a distributed database containing a bank account balance of $500.

A client updates the balance to $700.

After the update completes successfully, subsequent reads must return $700 or a later value.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Node A
    participant B as Node B

    C->>A: Write balance = 700
    A->>B: Replicate update
    B-->>A: Acknowledgment
    A-->>C: Write successful

    C->>B: Read balance
    B-->>C: Return 700
```

If a subsequent read returns the old balance of $500, the system has violated linearizable consistency.

A system may preserve consistency during a partition by rejecting or delaying operations that cannot be safely coordinated.

# 🗁 Availability

Availability means that every request received by a non-failing node eventually receives a successful response.

An available system continues responding even when communication between parts of the distributed infrastructure is interrupted.

For example, an application has two database replicas:

* Replica A serves customers in Region A.
* Replica B serves customers in Region B.

A network partition separates the replicas.

An availability-oriented design may continue accepting requests independently in both regions.

However, this can produce conflicting or divergent data.

```mermaid
flowchart TD
    A[Client Requests] --> B[Network Partition]

    B --> C[Region A]
    B --> D[Region B]

    C --> E[Accept Requests]
    D --> F[Accept Requests]

    E --> G[Regional Data Changes]
    F --> H[Regional Data Changes]

    G --> I[Temporary Divergence]
    H --> I
```

Availability does not mean that every request must return the newest globally committed value. It means successful responses must continue under the CAP availability definition.

# 🗁 Partition Tolerance

Partition tolerance describes the system's ability to handle communication failures between nodes.

A network partition can prevent two groups of healthy servers from exchanging messages.

For example:

```mermaid
flowchart TD
    subgraph RegionA["Region A"]
        A[Node A]
        B[Node B]
        A <--> B
    end

    subgraph RegionB["Region B"]
        C[Node C]
        D[Node D]
        C <--> D
    end

    B -. Network Partition .- C
```

Both regions may continue operating locally, but they cannot coordinate with each other.

Partition tolerance requires the system to account for this condition rather than assuming reliable communication.

# 🗁 Understanding the CAP Trade-off

The most important part of the CAP Theorem is what happens when a partition occurs.

A distributed system cannot guarantee both:

* Linearizable consistency for every operation.
* Successful responses for every request to a non-failing node.

It must choose its behavior according to its guarantees.

The common CAP classifications are:

* CP: Consistency and Partition Tolerance.
* AP: Availability and Partition Tolerance.

These classifications describe behavior during partitions, not a permanent inability to provide the third property under normal conditions.

# 🗁 CP Systems

A CP-oriented system prioritizes consistency during a network partition.

It may reject or delay operations when the required coordination cannot be achieved.

Consider a cluster containing five voting nodes.

A majority quorum requires three nodes.

A partition divides the cluster into groups of three and two.

```mermaid
flowchart TD
    A[Five-Node Cluster] --> B[Partition A]
    A --> C[Partition B]

    B --> D[Node 1]
    B --> E[Node 2]
    B --> F[Node 3]

    C --> G[Node 4]
    C --> H[Node 5]

    B --> I[Majority Quorum]
    C --> J[Minority Partition]

    I --> K[May Commit Operations]
    J --> L[Cannot Commit Quorum-Dependent Operations]
```

The majority partition can continue making coordinated decisions.

The minority partition cannot commit operations requiring the same majority.

This prevents both groups from independently establishing conflicting authoritative histories.

**Characteristics:**

* Prioritizes strong consistency guarantees.
* Uses coordination or quorum mechanisms.
* May reject requests during partitions.
* Helps prevent conflicting committed updates.

**Common applications:**

* Distributed configuration systems.
* Financial transaction infrastructure.
* Inventory reservation systems.
* Coordination services.
* Strongly consistent distributed databases.

# 🗁 AP Systems

An AP-oriented system prioritizes availability during network partitions.

It continues accepting selected operations on reachable nodes, even when other replicas cannot be contacted.

Consider two regions that both accept customer profile updates during a partition.

```mermaid
flowchart TD
    A[Network Partition] --> B[Region A]
    A --> C[Region B]

    B --> D[Accept Profile Update]
    C --> E[Accept Profile Update]

    D --> F[Local Replica A]
    E --> G[Local Replica B]

    F --> H[Temporary Divergence]
    G --> H

    H --> I[Network Recovery]
    I --> J[Conflict Resolution]
    J --> K[Converged Replicas]
```

Once communication returns, the system reconciles differences.

**Characteristics:**

* Continues accepting selected operations.
* Allows temporary data divergence.
* Requires replication and conflict-resolution mechanisms.
* Can provide eventual convergence.

**Common applications:**

* Distributed shopping carts.
* Social interactions.
* Content distribution systems.
* Some globally distributed applications.

# 🗁 CP vs AP Comparison

| Aspect | CP | AP |
|---|---|---|
| Partition behavior | Rejects or delays some operations | Accepts more operations |
| Main priority | Strong consistency | Availability |
| Write coordination | Required for protected operations | May be performed independently |
| Temporary divergence | Avoided for authoritative committed state | May occur |
| Recovery | Resume coordinated operations | Reconcile divergent data |
| Typical trade-off | Reduced availability | Temporary inconsistency |

Neither approach is universally superior.

The correct choice depends on application requirements, data semantics, and acceptable failure behavior.

# 🗁 What About CA Systems?

CA stands for Consistency and Availability.

A CA system provides consistency and availability when nodes can communicate reliably.

However, a distributed system that relies on network communication cannot guarantee both properties during an actual network partition.

Therefore, CA is not a third partition-tolerant choice in the CAP trade-off.

A system may behave like CA during normal operation, but when a partition occurs, it must adopt a policy that sacrifices either consistency or availability for affected operations.

# 🗁 CAP Theorem Example: Bank Transfer

Consider a banking application with two replicated database nodes.

The initial account balance is $1,000.

A customer withdraws $300 from Node A.

A network partition prevents Node B from receiving the update.

Node A now has a balance of $700, while Node B still has $1,000.

```mermaid
flowchart TD
    A[Initial Balance: 1000] --> B[Node A: 700]
    A --> C[Node B: 1000]

    B -. Network Partition .- C

    B --> D[Withdrawal Completed]
    C --> E[Old Balance Still Visible]
```

Now another client attempts to withdraw $500 through Node B.

The system must choose how to handle the request.

**Consistency-Oriented Behavior**

Node B rejects or delays the withdrawal because it cannot establish whether the available balance is current.

This protects the consistency requirement but reduces availability for that operation.

**Availability-Oriented Behavior**

Node B accepts the withdrawal using its local balance.

Both withdrawals may now be accepted even though they exceed the original account balance.

The system must handle the resulting conflict, and some business rules may be impossible to preserve.

This example demonstrates why the correct CAP strategy depends on the importance of the data and operations involved.

# 🗁 CAP Theorem and Distributed Databases

Different distributed databases use different strategies for handling partitions.

| Database | Relevant Design |
|---|---|
| Apache Cassandra | Tunable consistency and replication |
| MongoDB | Replica sets, elections, and write concerns |
| CockroachDB | Distributed transactions and Raft-based replication |
| Google Spanner | Strong consistency and distributed coordination |
| Amazon DynamoDB | Configurable consistency options for supported operations |
| Redis Cluster | Replication, partitioning, and failover |

A database should not be classified solely by its product name.

Its actual guarantees depend on topology, configuration, consistency settings, replication strategy, and operation type.

# 🗁 CAP and Tunable Consistency

Some distributed databases allow applications to choose different consistency levels for individual operations.

For example, a replicated database may support:

* One replica acknowledgment.
* A majority of replicas.
* All required replicas.
* A local quorum.
* A global quorum, where supported.

These settings influence consistency, latency, and availability.

Consider a replicated system with three replicas.

A write requiring acknowledgment from all three replicas may become unavailable if one replica is unreachable.

A write requiring only one acknowledgment may remain available but provide weaker guarantees.

Tunable consistency gives applications more control over operational trade-offs, although it does not eliminate the fundamental CAP limitation.

# 🗁 CAP and Network Partitions in Microservices

Microservices often depend on remote services for important business operations.

For example, an order service may depend on:

* Payment Service.
* Inventory Service.
* Shipping Service.

If the network connection to the Payment Service is interrupted, the Order Service must decide whether to reject the order, keep it pending, or use an asynchronous workflow.

```mermaid
flowchart TD
    A[Customer Places Order] --> B[Order Service]

    B --> C[Payment Service]
    B --> D[Inventory Service]

    C -. Network Partition .- B

    B --> E{Payment Result Available?}

    E -->|Yes| F[Continue Order Processing]
    E -->|No| G[Pending or Failed State]

    G --> H[Retry or Reconciliation]
```

An order service should not assume that a payment failure to respond means the payment was not processed.

The payment may have succeeded while its response was lost.

Idempotency keys and transaction-status reconciliation help prevent duplicate charges.

# 🗁 CAP and Eventual Consistency

Eventual consistency is a replication model in which replicas are expected to converge when updates stop and communication is restored.

It is commonly used in availability-oriented distributed systems.

For example:

1. A customer updates a profile in Region A.
2. Region B cannot receive the update during a partition.
3. Region B continues serving permitted requests using its local data.
4. Connectivity returns.
5. The update is replicated or reconciled.
6. Replicas converge.

```mermaid
sequenceDiagram
    participant A as Region A
    participant B as Region B

    A->>A: Update customer profile
    Note over A,B: Network partition
    B->>B: Serve local requests

    Note over A,B: Network restored
    A->>B: Replicate update
    B-->>A: Acknowledge update
    Note over A,B: Replicas converge
```

Eventual consistency does not guarantee that every concurrent update can be merged automatically without conflict.

The application must define suitable conflict-resolution behavior.

# 🗁 Limitations of the CAP Theorem

The CAP Theorem is important, but it is not a complete framework for evaluating distributed systems.

**It Focuses on Partitions**

CAP describes the consistency and availability trade-off during network partitions. It does not fully describe every distributed-system failure.

**It Uses a Specific Consistency Definition**

CAP consistency is generally understood as linearizability, not every possible consistency model.

**It Does Not Quantify Performance**

CAP does not directly measure latency, throughput, or resource utilization.

**It Does Not Describe All Recovery Behavior**

Replication recovery, conflict resolution, and synchronization require additional design considerations.

**It Does Not Mean a System Permanently Chooses Only Two Properties**

A system may provide consistency and availability during normal operation while changing its behavior during partitions.

# 🗁 CAP vs PACELC

PACELC extends the CAP discussion by considering the trade-offs that exist even when there is no network partition.

PACELC stands for:

* P: Partition.
* A: Availability.
* C: Consistency.
* E: Else.
* L: Latency.
* C: Consistency.

The model can be summarized as:

* If there is a Partition, choose between Availability and Consistency.
* Else, choose between Latency and Consistency.

For example, a system may require additional coordination to guarantee strong consistency.

That coordination can increase request latency even when the network is healthy.

PACELC therefore provides a broader way to reason about distributed database design.

# 🗁 CAP vs PACELC Comparison

| Aspect | CAP | PACELC |
|---|---|---|
| Primary focus | Partition behavior | Partition and normal operation |
| Partition trade-off | Availability vs Consistency | Availability vs Consistency |
| Normal-operation trade-off | Not explicitly covered | Latency vs Consistency |
| Scope | Network partition guarantees | Broader operational trade-offs |

# 🗁 Choosing the Right CAP Strategy

Before selecting a distributed architecture, identify the application's consistency and availability requirements.

Consider these questions:

* Can users temporarily see stale data?
* Can multiple regions independently accept writes?
* Are conflicting updates acceptable?
* Must every successful transaction be globally consistent?
* Can the application reject requests during a network partition?
* How quickly must replicas recover?
* What is the business impact of duplicate or conflicting operations?

Examples:

| Application | Typical Priority |
|---|---|
| Bank account balance | Strong consistency |
| Inventory reservation | Strong consistency for stock allocation |
| Social media reactions | Availability with eventual reconciliation |
| Product catalog | Availability with controlled staleness |
| Distributed configuration | Strong consistency |
| Shopping cart | Availability with conflict handling |

These are typical design tendencies, not universal classifications.

# 🗁 Best Practices

* Define consistency guarantees for each operation.
* Identify which requests may be rejected during partitions.
* Understand the replication and quorum behavior of your database.
* Avoid assuming that successful network communication is guaranteed.
* Design explicit conflict-resolution mechanisms.
* Use idempotency for operations that may be retried.
* Monitor replication lag and quorum availability.
* Test partition scenarios through fault injection.
* Document degraded operating modes.
* Evaluate latency and consistency together.
* Avoid classifying an entire system without considering individual operations and configuration.

# 🗁 Summary

The CAP Theorem explains the fundamental trade-off between consistency and availability when a distributed system experiences a network partition.

Its three properties are:

* Consistency.
* Availability.
* Partition Tolerance.

A CP-oriented system prioritizes consistency and may reject requests during partitions.

An AP-oriented system prioritizes availability and may permit temporary data divergence.

CA behavior is possible when communication is reliable, but it cannot guarantee both consistency and availability during an actual partition.

PACELC extends this discussion by introducing latency and consistency trade-offs during normal operation.

Understanding CAP helps architects select appropriate replication, coordination, and failure-handling strategies for distributed applications.
