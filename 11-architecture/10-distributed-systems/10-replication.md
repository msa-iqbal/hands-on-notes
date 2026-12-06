# Replication

Replication is the process of maintaining copies of data or services across multiple machines in a distributed system.

Instead of relying on a single node to store or serve all data, replication distributes copies across multiple nodes.

It improves data availability, fault tolerance, read scalability, and disaster recovery.

Replication is widely used in distributed databases, storage systems, message brokers, and large-scale applications.

# 🗁 What Is Replication?

Replication means copying and maintaining the same data across multiple nodes.

A node that accepts or coordinates data changes may be called the primary or leader. Other nodes that maintain copies are commonly called replicas or followers.

For example, a database may maintain one primary node and two replicas.

```mermaid
flowchart TD
    A[Application] --> B[Primary Database]

    B --> C[Replica 1]
    B --> D[Replica 2]

    C --> E[Read Requests]
    D --> E
```

The primary receives writes and propagates changes to replicas according to the replication protocol.

The exact responsibilities of each node depend on the replication architecture.

# 🗁 Why Replication Is Important

Replication addresses several challenges in distributed systems.

**High Availability**

If one node becomes unavailable, another replica may continue serving requests.

**Fault Tolerance**

Multiple copies reduce dependence on a single machine or storage device.

**Read Scalability**

Read requests can be distributed across multiple replicas.

**Disaster Recovery**

Replicas in separate failure domains can help recover data after infrastructure failures.

**Geographic Distribution**

Data can be replicated closer to users in different regions to reduce access latency.

# 🗁 Replication Terminology

| Term | Description |
|---|---|
| Primary | Node responsible for accepting or coordinating writes |
| Leader | Node elected to coordinate a replicated system |
| Replica | Copy of data maintained by another node |
| Follower | Node that receives updates from a leader |
| Replication Log | Ordered record of changes propagated between nodes |
| Replication Lag | Delay between an update and its application on a replica |
| Failover | Switching service responsibility to another node |
| Replication Factor | Number of copies maintained |
| Acknowledgment | Confirmation that an operation has reached a defined replication stage |

Primary and leader are often used similarly, but their precise meaning depends on the system.

# 🗁 How Replication Works

A typical primary-replica replication workflow is:

1. An application sends a write request.
2. The primary processes the write.
3. The primary records the change.
4. The change is transmitted to replicas.
5. Replicas apply the change.
6. Replicas become consistent with the primary according to the replication protocol.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant R1 as Replica 1
    participant R2 as Replica 2

    A->>P: Write Data
    P->>P: Commit Change
    P-->>R1: Replicate Change
    P-->>R2: Replicate Change
    R1->>R1: Apply Change
    R2->>R2: Apply Change
    P-->>A: Write Acknowledgment
```

The acknowledgment may occur before or after replicas apply the change, depending on the replication mode.

# 🗁 Primary-Replica Replication

Primary-replica replication is a common architecture in which one node handles writes and one or more replicas receive updates.

The primary is responsible for coordinating changes.

Replicas can often serve read requests.

```mermaid
flowchart TD
    A[Application] --> B[Primary]

    B -->|Replication| C[Replica A]
    B -->|Replication| D[Replica B]

    A -->|Read| C
    A -->|Read| D
```

**Advantages**

* Centralized write coordination.
* Straightforward replication model.
* Read traffic can be distributed.
* Simplifies conflict management.

**Disadvantages**

* Primary may become a bottleneck.
* Primary failure requires failover.
* Replicas may have stale data.
* Replication lag can affect read consistency.

# 🗁 Primary-Replica Write Flow

In this model, applications generally send write requests to the primary.

For example:

```sql
INSERT INTO users (name, email)
VALUES ('John', 'john@example.com');
```

The primary commits the transaction and propagates the resulting changes to replicas.

A replica may receive and apply the change after a short delay.

# 🗁 Primary-Replica Read Flow

Read requests may be sent to replicas to reduce primary workload.

For example:

```sql
SELECT *
FROM users
WHERE id = 1001;
```

A load balancer or application-level routing mechanism can distribute reads across available replicas.

However, a replica may not yet contain the latest committed change.

Applications requiring read-after-write consistency may need to read from the primary or use a replication mechanism that provides the required guarantee.

# 🗁 Synchronous Replication

Synchronous replication requires the primary to wait for a defined acknowledgment from one or more replicas before reporting successful completion.

The exact acknowledgment condition depends on the database or replication system.

For example:

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant R as Replica

    A->>P: Write Request
    P->>P: Record Change
    P->>R: Send Change
    R->>R: Apply or Persist Change
    R-->>P: Acknowledgment
    P-->>A: Write Successful
```

**Advantages**

* Stronger durability guarantees under the configured failure assumptions.
* Reduces the chance of losing acknowledged writes during certain failures.
* Can support stronger consistency requirements.

**Disadvantages**

* Higher write latency.
* Writes may become unavailable if required replicas cannot acknowledge.
* Network interruptions can affect write availability.

Synchronous replication does not automatically mean every replica has received and applied every change. The acknowledgment policy must be examined carefully.

# 🗁 Asynchronous Replication

Asynchronous replication allows the primary to acknowledge a write before replicas have received or applied it.

The primary propagates changes in the background.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant R as Replica

    A->>P: Write Request
    P->>P: Commit Change
    P-->>A: Write Successful
    P-->>R: Replicate Change
    R->>R: Apply Change
```

**Advantages**

* Lower write latency.
* Better tolerance of temporary replica unavailability.
* Less dependency on replica response time.
* Suitable for read scaling and geographically distributed replicas.

**Disadvantages**

* Replicas may contain stale data.
* Recent writes may be lost during certain primary failures.
* Applications must account for replication lag.

# 🗁 Synchronous vs Asynchronous Replication

| Aspect | Synchronous | Asynchronous |
|---|---|---|
| Write acknowledgment | Waits for configured replica acknowledgment | Does not wait for replica acknowledgment |
| Write latency | Generally higher | Generally lower |
| Replica freshness | Stronger under configured acknowledgment rules | May lag |
| Availability | Can be reduced by unavailable required replicas | More tolerant of temporary replica outages |
| Data-loss risk | Lower under supported failure assumptions | Recent acknowledged writes may be lost |
| Common use | Critical transactional systems | Read scaling and remote replicas |

# 🗁 Semi-Synchronous Replication

Semi-synchronous replication combines aspects of synchronous and asynchronous replication.

The primary waits for acknowledgment from at least a configured number of replicas, but it may not wait for every replica.

For example:

```text
Primary: Database A

Replicas:
    Database B
    Database C
    Database D

Required acknowledgments: 1

Write:
    Primary commits the change.
    Primary waits for one replica acknowledgment.
    Primary acknowledges the application.
    Remaining replicas may catch up later.
```

The exact durability guarantee depends on whether acknowledgment means receiving, writing, or applying the change.

# 🗁 Single-Leader Replication

Single-leader replication assigns one node as the write coordinator.

All writes are directed to that leader.

Other nodes follow its updates.

```mermaid
flowchart TD
    A[Clients] --> B[Leader]

    B --> C[Follower 1]
    B --> D[Follower 2]
    B --> E[Follower 3]

    C --> F[Read Clients]
    D --> F
    E --> F
```

This model avoids many write conflicts because writes have one coordination point.

However, the leader can become a bottleneck and requires a failover strategy.

# 🗁 Multi-Leader Replication

Multi-leader replication allows multiple nodes to accept writes.

Each leader propagates changes to other leaders or their associated replicas.

This architecture is useful when applications operate in multiple geographic regions and need local write capability.

```mermaid
flowchart TD
    A[Region A Application] --> B[Leader A]
    C[Region B Application] --> D[Leader B]

    B <-->|Replication| D

    B --> E[Replica A]
    D --> F[Replica B]
```

**Advantages**

* Multiple write locations.
* Reduced write latency for geographically distributed users.
* Better regional autonomy.
* Can improve availability during some regional failures.

**Disadvantages**

* Concurrent writes may conflict.
* Conflict resolution is more complex.
* Replication topology is harder to manage.
* Consistency guarantees require careful design.

# 🗁 Multi-Leader Conflict Resolution

When two leaders update the same data independently, a conflict may occur.

For example:

```text
Initial Balance: 100

Region A:
    Updates balance to 80.

Region B:
    Updates balance to 70.

Both regions replicate their changes.
```

The system must decide how to reconcile the conflicting updates.

Common strategies include:

**Last-Write-Wins**

Selects the update considered most recent according to the system's timestamp or versioning rules.

This can lose valid concurrent updates and depends on the timestamp mechanism.

**Application-Level Resolution**

Uses business logic to merge or reject conflicting changes.

**Version-Based Resolution**

Uses version numbers or vector clocks to detect concurrent updates.

**Conflict-Free Replicated Data Types**

Uses data structures designed to support merging concurrent changes under defined conditions.

The correct strategy depends on the data model and business requirements.

# 🗁 Multi-Leader Replication Use Cases

* Global applications.
* Regional data centers.
* Offline-capable applications.
* Distributed collaboration systems.
* Applications requiring local write availability.

Multi-leader replication is not automatically appropriate for every database. The complexity of conflict resolution must be justified by the application's requirements.

# 🗁 Leaderless Replication

Leaderless replication allows clients to communicate with multiple replicas without relying on one permanent primary for every write.

A client may send a write to several replicas.

The system uses replication factors and acknowledgment thresholds to determine when operations are considered successful.

```mermaid
flowchart TD
    A[Client] --> B[Replica A]
    A --> C[Replica B]
    A --> D[Replica C]

    B <--> C
    C <--> D
    D <--> B
```

Some distributed databases use leaderless replication models with quorum-based reads and writes.

# 🗁 Quorum-Based Replication

A quorum is a minimum number of replicas that must participate in an operation.

Three important values are:

* N: Total number of replicas.
* W: Number of replicas that must acknowledge a write.
* R: Number of replicas consulted for a read.

A commonly used quorum relationship is:

\[
R + W > N
\]

This condition can make read and write replica sets overlap, assuming the system's replica selection and version-resolution rules support the intended behavior.

Example:

```text
N = 3
W = 2
R = 2

R + W = 4

4 > 3
```

At least one replica belongs to both the write and read quorum when the sets are selected from the same three replicas.

However, this mathematical relationship alone does not guarantee linearizability or prevent every stale read. Version resolution, concurrent writes, failure handling, and replica coordination also matter.

# 🗁 Replication Factor

Replication factor defines how many copies of data are maintained.

For example:

```text
Replication Factor = 3

Node A: Data Copy 1
Node B: Data Copy 2
Node C: Data Copy 3
```

A higher replication factor can improve fault tolerance, but it also increases storage consumption and replication overhead.

The appropriate value depends on availability requirements, infrastructure costs, and failure assumptions.

# 🗁 Replication Lag

Replication lag is the delay between a change being committed at the source and becoming available at a replica.

For example:

```text
10:00:00 - Primary commits an update.
10:00:01 - Replica receives the update.
10:00:03 - Replica applies the update.

Replication lag: Approximately 3 seconds
```

Replication lag may occur because of:

* Network latency.
* High write volume.
* Replica processing limitations.
* Large transactions.
* Storage performance.
* Resource contention.
* Replication queue backlogs.

# 🗁 Monitoring Replication Lag

Replication lag should be monitored continuously.

Important metrics include:

* Replication delay.
* Replication queue size.
* Bytes or log records pending.
* Replica connection status.
* Replica application rate.
* Last applied transaction position.
* Replica availability.

Large replication lag can affect application behavior, especially when reads are routed to replicas.

# 🗁 Replication and Read-After-Write Consistency

Read-after-write consistency means a client can observe its own successful write when it subsequently reads the same data.

Consider this sequence:

1. A user updates their profile.
2. The primary commits the update.
3. The application sends a read request to a replica.
4. The replica has not yet applied the update.
5. The user sees the old profile.

Possible solutions include:

* Route the read to the primary.
* Use session-based consistency tracking.
* Wait until the replica reaches a required replication position.
* Use synchronous replication with suitable guarantees.
* Maintain a session-level read preference.

# 🗁 Replication and Failover

Failover is the process of transferring service responsibility to another node after a failure.

In a primary-replica architecture, a replica may be promoted to become the new primary.

```mermaid
flowchart TD
    A[Primary Database] --> B[Replica 1]
    A --> C[Replica 2]

    A --> D[Primary Failure]

    D --> E[Failover Controller]
    E --> F[Promote Replica 1]
    F --> G[New Primary]
    G --> C
```

Failover may be automatic or manual.

A safe promotion process must account for:

* Replica freshness.
* Data durability.
* Previous primary status.
* Cluster membership.
* Split-brain prevention.
* Client connection changes.

# 🗁 Split-Brain During Replication

Split-brain occurs when multiple nodes independently believe they are authorized to act as the primary.

This may happen during network partitions or incorrect failover decisions.

For example:

```mermaid
flowchart TD
    A[Network Partition] --> B[Node A]
    A --> C[Node B]

    B --> D[Believes It Is Primary]
    C --> E[Believes It Is Primary]

    D --> F[Accepts Writes]
    E --> G[Accepts Writes]

    F --> H[Conflicting Data]
    G --> H
```

Split-brain can cause conflicting writes and divergent database histories.

Prevention mechanisms include:

* Quorum-based leader election.
* Consensus protocols.
* Fencing of old leaders.
* Reliable membership management.
* Controlled failover procedures.

# 🗁 Replication Logs

Replication logs record changes that must be propagated to replicas.

Different systems use different log formats and mechanisms.

Examples include:

**Write-Ahead Log**

Records database changes before the corresponding data pages are written.

**Binary Log**

Records database events or changes for replication and recovery.

**Change Data Capture**

Captures changes from database logs or other data sources and makes them available to downstream systems.

Replication logs help replicas reconstruct the source's changes in the required order.

# 🗁 Log-Based Replication

In log-based replication, a source system records changes in an ordered log.

Replicas consume those changes and apply them.

```mermaid
flowchart TD
    A[Application Write] --> B[Primary Database]
    B --> C[Replication Log]

    C --> D[Log Transport]
    D --> E[Replica Log Reader]
    E --> F[Apply Changes]
    F --> G[Updated Replica]
```

Log-based replication is widely used because it can propagate committed changes efficiently.

# 🗁 Snapshot Replication

Snapshot replication copies a consistent snapshot of source data to another node.

It may be used when:

* Initializing a new replica.
* Recovering a replica.
* Synchronizing a dataset.
* Creating a reporting copy.

After the initial snapshot, incremental changes may be applied to keep the replica updated.

Snapshot replication can require significant network bandwidth and storage I/O for large datasets.

# 🗁 Physical Replication

Physical replication copies low-level storage or database changes.

Depending on the database, this may include database pages, write-ahead log records, or other physical storage structures.

Physical replication generally requires compatible database versions and storage formats.

It is commonly used for database high availability and standby servers.

# 🗁 Logical Replication

Logical replication propagates logical data changes such as inserts, updates, and deletes.

It works at a higher abstraction level than physical replication.

Logical replication can support:

* Selective table replication.
* Data integration.
* Independent database subscribers.
* Migration between compatible database environments.
* Downstream analytics pipelines.

The exact capabilities and restrictions depend on the database implementation.

# 🗁 Physical vs Logical Replication

| Aspect | Physical Replication | Logical Replication |
|---|---|---|
| Replication level | Storage or database log level | Logical data changes |
| Data representation | Physical changes | Rows, records, or events |
| Selectivity | Often broader | Can support selective replication |
| Typical use | Standby databases | Data integration and selective replication |
| Compatibility | Often more restrictive | Depends on schema and data compatibility |

# 🗁 Geographic Replication

Geographic replication maintains data copies in different regions.

For example:

```mermaid
flowchart TD
    A[Global Application] --> B[Region A]
    A --> C[Region B]
    A --> D[Region C]

    B <-->|Replication| C
    C <-->|Replication| D
    D <-->|Replication| B
```

Benefits include:

* Disaster recovery across regions.
* Reduced read latency for regional users.
* Regional service continuity.
* Improved geographic availability.

However, cross-region replication introduces network latency and may involve weaker consistency guarantees.

# 🗁 Replication and Backup

Replication and backup are different data protection mechanisms.

**Replication**

Maintains copies of current data across multiple systems.

**Backup**

Creates recoverable historical copies of data.

Replication does not replace backups.

If a user accidentally deletes data, the deletion may propagate to every replica.

Backups provide recovery points that can help restore data from before the deletion.

| Aspect | Replication | Backup |
|---|---|---|
| Primary purpose | Availability and data distribution | Recovery and historical preservation |
| Update behavior | Continuously propagates changes | Creates recovery copies |
| Accidental deletion | May propagate | Older backup may preserve deleted data |
| Historical recovery | Not guaranteed | Supported by backup retention |
| Typical use | High availability | Disaster recovery and data restoration |

# 🗁 Replication Trade-Offs

Replication introduces several engineering trade-offs.

**Storage Overhead**

Maintaining multiple copies requires additional storage.

**Network Overhead**

Changes must be transferred between nodes.

**Consistency Complexity**

Replicas may temporarily contain different versions of data.

**Operational Complexity**

Replication requires monitoring, recovery, failover, and synchronization procedures.

**Write Latency**

Synchronous replication can increase write latency.

**Conflict Management**

Multi-leader and leaderless systems may require conflict detection and resolution.

# 🗁 Choosing a Replication Strategy

The correct strategy depends on application requirements.

| Requirement | Possible Strategy |
|---|---|
| Simple centralized writes | Single-leader replication |
| Lower-latency regional writes | Multi-leader replication |
| Distributed writes without a permanent primary | Leaderless replication |
| Stronger write acknowledgment guarantees | Synchronous replication |
| Lower write latency | Asynchronous replication |
| Controlled replica acknowledgment | Semi-synchronous replication |
| Read scaling | Primary-replica replication |
| Regional disaster recovery | Geographic replication |

No single replication strategy is ideal for every distributed application.

# 🗁 Replication Best Practices

* Define consistency and durability requirements before selecting a replication model.
* Choose an appropriate replication factor.
* Monitor replication lag continuously.
* Test replica recovery and resynchronization.
* Design safe primary failover procedures.
* Prevent split-brain conditions.
* Use appropriate acknowledgment policies.
* Route reads according to consistency requirements.
* Maintain independent backups.
* Monitor replication throughput and queue growth.
* Understand the difference between receiving and applying replicated changes.
* Test network interruptions and node failures.
* Document recovery procedures.
* Validate data consistency after failover.

# 🗁 Summary

Replication maintains multiple copies of data across distributed nodes.

It improves availability, fault tolerance, read scalability, and disaster recovery.

Common architectures include primary-replica, multi-leader, and leaderless replication.

Replication may be synchronous, asynchronous, or semi-synchronous depending on the required acknowledgment guarantees.

Important concepts include replication factor, replication lag, quorum, failover, split-brain, replication logs, and conflict resolution.

A successful replication strategy balances consistency, availability, performance, storage cost, and operational complexity.
