# Consistency

Consistency is a fundamental concept in distributed systems that describes how data remains correct, coherent, and predictable when it is accessed or modified across multiple nodes.

In a distributed environment, data may be stored in multiple replicas, accessed concurrently by different clients, and updated through independent services.

The system must define what users can expect when reading data after updates occur.

Consistency models establish these expectations and determine how distributed components observe changes.

# 🗁 What Is Consistency?

Consistency describes the guarantees a system provides about the visibility and ordering of data operations.

Consider a distributed database with three replicas:

* Replica A.
* Replica B.
* Replica C.

A client updates a user's email address on Replica A.

The system must determine when Replicas B and C should reflect that update.

```mermaid
flowchart TD
    A[Client Updates Data] --> B[Replica A]
    B --> C[Replication Process]

    C --> D[Replica B]
    C --> E[Replica C]

    D --> F[Updated Data]
    E --> G[Updated Data]
```

Depending on the consistency model, other replicas may receive the update immediately or after some delay.

# 🗁 Why Consistency Matters

Consistency is important because distributed applications often depend on accurate and predictable data.

Examples include:

* Banking transactions.
* Inventory management.
* Order processing.
* User account management.
* Distributed databases.
* Financial reporting.
* Reservation systems.
* Authentication and authorization.

Incorrect or stale data can produce conflicting operations and unexpected application behavior.

# 🗁 Consistency in Centralized and Distributed Systems

In a centralized database, applications typically interact with one authoritative database instance.

In a distributed database, multiple nodes may maintain copies of the same data.

| Aspect | Centralized Database | Distributed Database |
|---|---|---|
| Data Location | Primarily one database system | Multiple nodes |
| Replication | Optional | Often important |
| Update Visibility | Usually managed by one database authority | Depends on replication and consistency guarantees |
| Network Delays | Less relevant to internal database consistency | Can affect data propagation |
| Coordination | Primarily local | May require distributed coordination |

Distributed systems must account for network failures, replication delays, and concurrent updates.

# 🗁 Consistency Models

A consistency model defines the rules governing how operations on shared data are observed by clients.

Different models provide different trade-offs between coordination, latency, availability, and correctness guarantees.

# 🗁 Strong Consistency

Strong consistency generally means that completed operations are observed according to a well-defined ordering that respects the model's guarantees.

A commonly used model is linearizability.

With linearizable behavior, an operation appears to take effect at a single point between its invocation and completion, while preserving real-time ordering between non-overlapping operations.

Example:

1. Client A updates an account balance.
2. The update completes successfully.
3. Client B reads the balance afterward.
4. Client B observes the completed update.

```mermaid
sequenceDiagram
    participant A as Client A
    participant DB as Distributed Database
    participant B as Client B

    A->>DB: Update balance
    DB-->>A: Update committed
    B->>DB: Read balance
    DB-->>B: Return updated balance
```

Characteristics:

* Predictable read-after-write behavior.
* Strong coordination requirements in distributed implementations.
* Potentially higher latency.
* Useful for operations requiring strict correctness.

Examples of use cases include financial account operations and critical inventory reservations.

# 🗁 Eventual Consistency

Eventual consistency guarantees that, if no new updates occur and communication continues successfully, replicas will eventually converge to the same value.

Updates may not become visible on every replica immediately.

```mermaid
flowchart TD
    A[Write Update] --> B[Replica A Updated]

    B --> C[Replication Delay]

    C --> D[Replica B Updated]
    C --> E[Replica C Updated]

    D --> F[Replicas Converge]
    E --> F
```

Characteristics:

* Replicas may temporarily contain different values.
* Reads can return stale data.
* Replication can happen asynchronously.
* The system can often provide lower-latency operations.
* Conflict resolution may be required.

Common use cases include:

* Social media feeds.
* Distributed caches.
* Content distribution.
* Analytics systems.
* Product catalog browsing.

# 🗁 Causal Consistency

Causal consistency preserves the ordering of causally related operations.

If one operation logically depends on another, observers should see them in the same causal order.

For example:

1. User A publishes a message.
2. User B reads that message.
3. User B replies to it.
4. Other users should not observe the reply before the original message.

```mermaid
flowchart TD
    A[User A Publishes Message] --> B[User B Reads Message]
    B --> C[User B Posts Reply]
    C --> D[Other Users Observe Reply]

    A --> E[Original Message]
    E --> D
```

Unrelated operations do not necessarily require a globally consistent order.

Causal consistency is useful in collaborative applications and distributed communication systems.

# 🗁 Sequential Consistency

Sequential consistency guarantees that operations appear to execute in some sequential order that is consistent with the program order of each individual process.

Unlike linearizability, it does not require the ordering to respect real-time relationships between operations performed by different processes.

This distinction matters when designing concurrent and distributed data systems.

# 🗁 Read-Your-Writes Consistency

Read-your-writes consistency guarantees that a client can observe its own completed updates in subsequent reads.

Example:

1. A user changes their profile picture.
2. The update is accepted.
3. The same user requests their profile.
4. The updated picture is returned.

Other clients may still observe older data temporarily.

# 🗁 Monotonic Reads Consistency

Monotonic reads guarantee that once a client has observed a particular version of data, subsequent reads by that client do not return an older version.

For example:

* A user reads document version 5.
* The next read returns version 5 or a newer version.
* The user does not unexpectedly receive version 4.

# 🗁 Monotonic Writes Consistency

Monotonic writes guarantee that writes issued by the same client are applied in their original order.

For example:

1. A user updates a profile name.
2. The user updates the profile description.
3. The system must preserve the intended write order.

# 🗁 Consistency Model Comparison

| Consistency Model | Main Guarantee | Typical Trade-off |
|---|---|---|
| Linearizability | Operations respect real-time ordering | Coordination and latency |
| Eventual Consistency | Replicas eventually converge | Temporary stale reads |
| Causal Consistency | Causal relationships are preserved | Coordination for related operations |
| Sequential Consistency | Operations appear in a valid sequential order | Does not require real-time ordering |
| Read-Your-Writes | Clients see their own completed writes | May require session routing or version tracking |
| Monotonic Reads | Clients do not observe older versions after newer ones | May constrain replica selection |
| Monotonic Writes | Client writes preserve their order | Requires ordering mechanisms |

# 🗁 Consistency and Replication

Replication creates multiple copies of data across different nodes.

Consistency determines how these copies behave when data changes.

Two common replication approaches are:

# 🗁 Synchronous Replication

In synchronous replication, the system waits for the required replicas or replication acknowledgments before confirming a write.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R1 as Replica 1
    participant R2 as Replica 2

    C->>P: Write data
    P->>R1: Replicate update
    P->>R2: Replicate update
    R1-->>P: Acknowledgment
    R2-->>P: Acknowledgment
    P-->>C: Confirm write
```

Advantages:

* Stronger replication guarantees.
* Reduced risk of acknowledged updates being absent from required replicas.

Disadvantages:

* Higher write latency.
* Dependence on replica availability.
* Additional network coordination.

The exact guarantee depends on the database's acknowledgment policy and commit protocol.

# 🗁 Asynchronous Replication

In asynchronous replication, the primary node can acknowledge a write before all replicas have applied it.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R as Replica

    C->>P: Write data
    P-->>C: Confirm write
    P->>R: Replicate update
    R->>R: Apply update
```

Advantages:

* Lower write latency in many deployments.
* Replicas can catch up independently.
* Temporary replica unavailability need not block every write.

Disadvantages:

* Replicas can return stale data.
* Recent acknowledged writes may be lost under certain failure and recovery scenarios.
* Replication lag must be monitored.

# 🗁 Primary-Replica Consistency

In primary-replica architectures, one node accepts writes and propagates changes to replica nodes.

The primary generally acts as the authoritative write coordinator.

Applications may read from:

* The primary for fresher or stronger read guarantees.
* Replicas for read scaling, subject to replication lag.

# 🗁 Multi-Leader Consistency

In multi-leader architectures, multiple nodes can accept writes.

This can improve geographical write availability but introduces conflict-resolution challenges.

For example, two users may update the same record through different leaders before replication completes.

Possible conflict-resolution strategies include:

* Last-Write-Wins.
* Version-based conflict detection.
* Application-level merging.
* Conflict-free Replicated Data Types (CRDTs).

# 🗁 Consistency and Concurrent Updates

Concurrent updates occur when multiple clients modify the same data around the same time.

Consider an inventory system with one available product.

Two customers attempt to purchase it simultaneously.

Without appropriate concurrency control, both requests may read the same initial quantity and incorrectly complete the purchase.

Common solutions include:

* Atomic database updates.
* Transactions.
* Optimistic concurrency control.
* Pessimistic locking.
* Compare-and-swap operations.
* Distributed coordination.

# 🗁 Versioning and Conflict Detection

Versioning assigns a version identifier to data whenever it changes.

A client can compare the version it originally read with the current version before applying an update.

Example:

```text
Record:
  id: 101
  name: Laptop
  quantity: 5
  version: 12
```

An update can require version 12 to remain current.

If another operation changes the record to version 13 first, the original update can be rejected and retried using the latest data.

HTTP APIs can use mechanisms such as ETags and conditional requests to support similar behavior.

# 🗁 Last-Write-Wins

Last-Write-Wins (LWW) is a conflict-resolution strategy that chooses one update according to a timestamp or another ordering value.

Example:

```text
Replica A:
  value: 100
  timestamp: 10:00:01

Replica B:
  value: 120
  timestamp: 10:00:03
```

The system selects the update with the later timestamp.

Advantages:

* Simple conflict-resolution strategy.
* Straightforward implementation.
* Useful for some types of replicated data.

Disadvantages:

* Can discard meaningful concurrent updates.
* Clock differences can produce incorrect ordering.
* Timestamp resolution and tie-breaking require careful design.

# 🗁 Conflict-Free Replicated Data Types

Conflict-Free Replicated Data Types (CRDTs) are data structures designed to support replicated updates and deterministic convergence under defined conditions.

CRDTs allow replicas to accept certain updates independently and merge their states without requiring every update to be coordinated synchronously.

Examples include:

* Grow-only counters.
* Positive-negative counters.
* Grow-only sets.
* Observed-remove sets.
* Replicated maps.

CRDTs are useful in collaborative applications, distributed counters, and some offline-first systems.

# 🗁 Consistency vs Availability

Consistency and availability are related but different system properties.

**Consistency** describes the guarantees about data values and operation ordering.

**Availability** describes whether the system can respond to requests.

A distributed system may provide different combinations of these properties depending on its architecture and failure conditions.

During a network partition, some operations may need to be rejected or delayed to preserve stronger consistency guarantees.

# 🗁 Consistency in Distributed Databases

Different database systems provide different consistency guarantees.

Examples:

| Database | Relevant Consistency Features |
|---|---|
| PostgreSQL | Transaction isolation and synchronous/asynchronous replication options |
| MongoDB | Read concern, write concern, and read preference |
| Apache Cassandra | Tunable consistency levels |
| Redis | Replication and configurable durability behavior |
| Google Spanner | Strongly consistent distributed transactions |
| CockroachDB | Serializable distributed transactions |

The actual guarantees depend on configuration, transaction boundaries, deployment topology, and failure conditions.

# 🗁 Practical Example: User Profile Updates

Consider a social application that stores user profiles across multiple database replicas.

A user updates their display name from `Alex` to `Alexander`.

With asynchronous replication:

```mermaid
sequenceDiagram
    participant U as User
    participant P as Primary Database
    participant R1 as Replica 1
    participant R2 as Replica 2

    U->>P: Update name to Alexander
    P-->>U: Update accepted

    Note over P,R2: Replication is still in progress

    U->>R1: Read profile
    R1-->>U: Return Alex

    P->>R1: Replicate update
    P->>R2: Replicate update

    U->>R1: Read profile again
    R1-->>U: Return Alexander
```

This demonstrates how eventual consistency can produce temporary stale reads.

Possible application-level solutions include:

* Read from the primary after a write.
* Maintain session affinity.
* Track record versions.
* Wait for a replication acknowledgment.
* Use a stronger consistency configuration.

# 🗁 Choosing the Right Consistency Model

The appropriate consistency model depends on business requirements.

| Application Requirement | Suitable Consideration |
|---|---|
| Financial balance updates | Strong consistency and transactional guarantees |
| Product catalog browsing | Eventual consistency may be sufficient |
| Social media feeds | Eventual or causal consistency |
| Collaborative editing | Causal consistency and CRDT techniques |
| User profile updates | Read-your-writes consistency |
| Distributed analytics | Eventual consistency and batch aggregation |
| Inventory reservation | Strong transactional or concurrency-control guarantees |

There is no universally best consistency model.

Stronger guarantees can simplify application reasoning but may introduce coordination costs. Weaker guarantees can improve scalability and responsiveness but require applications to handle stale or conflicting data.

# 🗁 Best Practices

When designing consistency in distributed systems:

* Define business-level consistency requirements first.
* Understand the guarantees provided by the database.
* Distinguish consistency from availability and durability.
* Choose replication strategies deliberately.
* Monitor replication lag.
* Use transactions for operations requiring atomicity.
* Apply version checks to prevent lost updates.
* Make conflict-resolution rules explicit.
* Avoid relying on timestamps as perfect global ordering.
* Consider idempotency when retrying writes.
* Test behavior during network partitions and replica failures.
* Document read and write guarantees for application developers.

# 🗁 Summary

Consistency defines how distributed nodes observe and coordinate changes to shared data.

Important consistency models include linearizability, eventual consistency, causal consistency, sequential consistency, read-your-writes, monotonic reads, and monotonic writes.

Replication strategies, concurrency control, versioning, conflict resolution, and CRDTs are important mechanisms for managing consistency across distributed systems.

Choosing the right consistency model requires balancing correctness, latency, availability, and coordination according to the application's requirements.
