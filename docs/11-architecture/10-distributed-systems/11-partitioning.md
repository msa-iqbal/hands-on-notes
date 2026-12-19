# Partitioning

Partitioning is a technique used in distributed systems and databases to divide a large dataset into smaller, manageable pieces called partitions.

Each partition contains a subset of the complete dataset.

Partitions can be stored and processed independently, often across multiple servers.

Partitioning helps systems handle growing datasets, distribute workloads, improve query performance, and scale beyond the limits of a single machine.

# 🗁 What Is Partitioning?

Partitioning divides a dataset into smaller logical or physical sections based on a defined strategy.

For example, an application storing millions of users may divide user records into multiple partitions.

```mermaid
flowchart TD
    A[Complete Users Dataset] --> B[Partition 1]
    A --> C[Partition 2]
    A --> D[Partition 3]

    B --> E[Users 1-1000]
    C --> F[Users 1001-2000]
    D --> G[Users 2001-3000]
```

Each partition stores only a portion of the original dataset.

Partitioning can happen within a single database server or across multiple database servers.

# 🗁 Why Partitioning Is Important

Partitioning addresses several scalability and performance challenges.

**Horizontal Scalability**

Data can be distributed across multiple machines instead of depending on one large server.

**Improved Query Performance**

Queries can access only the relevant partitions instead of scanning an entire dataset.

**Workload Distribution**

Storage and processing responsibilities can be distributed across multiple nodes.

**Manageability**

Large datasets can be maintained, archived, or deleted in smaller sections.

**Parallel Processing**

Multiple partitions can be processed concurrently.

# 🗁 Partitioning vs Replication

Partitioning and replication solve different problems.

Partitioning divides a dataset into smaller pieces.

Replication maintains copies of data across multiple nodes.

```mermaid
flowchart TD
    A[Dataset] --> B[Partitioning]
    A --> C[Replication]

    B --> D[Partition A]
    B --> E[Partition B]
    B --> F[Partition C]

    D --> G[Different Data Subsets]
    E --> G
    F --> G

    C --> H[Primary Copy]
    H --> I[Replica Copy 1]
    H --> J[Replica Copy 2]
```

| Aspect | Partitioning | Replication |
|---|---|---|
| Purpose | Divide data | Copy data |
| Data distribution | Different subsets | Same logical data |
| Main benefit | Scalability | Availability and redundancy |
| Storage | Each partition stores part of the dataset | Replicas store copies |
| Common use | Large datasets | High availability |

A distributed database may combine both techniques by partitioning data and replicating each partition.

# 🗁 Partitioning vs Sharding

Partitioning is a general technique for dividing data.

Sharding usually refers to distributing partitions across multiple database servers or nodes.

The terms are sometimes used interchangeably, but their distinction is useful:

* Partitioning describes how data is divided.
* Sharding describes distributing those divisions across independent database nodes.

For example:

```mermaid
flowchart TD
    A[Users Dataset] --> B[Shard 1]
    A --> C[Shard 2]
    A --> D[Shard 3]

    B --> E[Database Server 1]
    C --> F[Database Server 2]
    D --> G[Database Server 3]
```

# 🗁 Horizontal Partitioning

Horizontal partitioning divides a table into multiple subsets of rows.

Each partition contains the same columns but different records.

For example, a users table can be divided by user ID.

```text
Users Table

id | name
---|------
1  | John
2  | Alice
3  | David
4  | Sarah
5  | Robert
6  | Emma

Partition A
1  | John
2  | Alice
3  | David

Partition B
4  | Sarah
5  | Robert
6  | Emma
```

Horizontal partitioning is commonly used in databases with large tables.

# 🗁 Vertical Partitioning

Vertical partitioning divides a table by columns.

Each partition contains a subset of the original columns, usually retaining a shared key for reconstructing the original record.

Example:

```text
Original Users Table

id | name | email | address | profile_image

Identity Partition
id | name | email

Profile Partition
id | address | profile_image
```

Vertical partitioning can isolate frequently accessed columns from large or infrequently accessed fields.

It can also help separate sensitive or specialized data.

However, queries requiring columns from multiple partitions may need additional joins.

# 🗁 Horizontal vs Vertical Partitioning

| Aspect | Horizontal | Vertical |
|---|---|---|
| Division | Rows | Columns |
| Schema | Generally the same columns | Different column subsets |
| Main use | Distribute large record sets | Separate data attributes |
| Query impact | May require partition pruning | May require joins |
| Example | Users by region | User identity and profile data |

# 🗁 Range Partitioning

Range partitioning divides records according to ranges of a selected value.

Common partition keys include:

* Dates.
* Numeric identifiers.
* Transaction amounts.
* Ordered sequence values.

Example:

```text
Orders Table

Partition 1: January 2026
Partition 2: February 2026
Partition 3: March 2026
Partition 4: April 2026
```

A date-based partitioning strategy is useful for time-series data and transaction history.

```mermaid
flowchart TD
    A[Orders] --> B{Order Date}

    B -->|January| C[January Partition]
    B -->|February| D[February Partition]
    B -->|March| E[March Partition]
    B -->|April| F[April Partition]
```

**Advantages**

* Efficient queries over known ranges.
* Easier time-based data retention.
* Convenient archival and deletion of old partitions.

**Disadvantages**

* Uneven distribution when values are skewed.
* Hot partitions when recent values receive most writes.
* Requires careful boundary management.

# 🗁 List Partitioning

List partitioning divides data according to explicitly defined values.

For example, orders can be partitioned by country.

```text
Partition A:
    Bangladesh
    Nepal
    Sri Lanka

Partition B:
    United States
    Canada

Partition C:
    United Kingdom
    Germany
    France
```

This approach works well when the partitioning categories are known and relatively stable.

# 🗁 Hash Partitioning

Hash partitioning applies a hash function to a partition key and uses the result to determine the destination partition.

For example:

```text
partition = hash(user_id) % 4
```

A simplified distribution might look like this:

```mermaid
flowchart TD
    A[User ID] --> B[Hash Function]
    B --> C[Modulo 4]
    C --> D[Partition 0]
    C --> E[Partition 1]
    C --> F[Partition 2]
    C --> G[Partition 3]
```

**Advantages**

* Can distribute records more evenly.
* Reduces dependence on sequential key ranges.
* Useful for distributing write workloads.

**Disadvantages**

* Range queries may need to access many partitions.
* Changing the number of partitions can require data redistribution.
* Hash distribution does not guarantee perfectly balanced workloads.

# 🗁 Composite Partitioning

Composite partitioning combines multiple partitioning strategies.

For example, a database may partition orders by date and then subpartition each date range using a hash of the customer ID.

```mermaid
flowchart TD
    A[Orders] --> B[Range by Date]

    B --> C[January]
    B --> D[February]

    C --> E[Hash Partition 1]
    C --> F[Hash Partition 2]

    D --> G[Hash Partition 1]
    D --> H[Hash Partition 2]
```

Composite partitioning can support complex access patterns, but it also increases operational complexity.

# 🗁 Choosing a Partition Key

A partition key determines how records are distributed.

Choosing the right key is one of the most important partitioning decisions.

A good partition key should:

* Distribute data reasonably evenly.
* Avoid concentrating writes on one partition.
* Match common query filters.
* Remain stable over time.
* Support predictable routing.
* Avoid excessive cross-partition operations.

Examples:

| Dataset | Possible Partition Key |
|---|---|
| Users | User ID |
| Orders | Order date |
| Transactions | Account ID |
| Logs | Event timestamp |
| Products | Product category |
| IoT events | Device ID or time range |

A poor partition key can create uneven storage distribution and performance bottlenecks.

# 🗁 Partition Skew

Partition skew occurs when data or workload is distributed unevenly across partitions.

For example:

```text
Partition A: 10 GB
Partition B: 12 GB
Partition C: 11 GB
Partition D: 180 GB
```

Partition D has significantly more data than the others.

This can result in:

* Uneven storage consumption.
* Uneven CPU and memory utilization.
* Slow queries.
* Write bottlenecks.
* Reduced scalability.

Partition skew can be caused by:

* Uneven key distribution.
* Popular users or customers.
* Time-based concentration of writes.
* Poor partition-key selection.
* Unbalanced data growth.

# 🗁 Hot Partitions

A hot partition receives a disproportionately high number of requests or writes.

For example, if a social media application partitions posts by user ID, a celebrity account may generate much more activity than ordinary accounts.

The partition containing that account can become overloaded.

Possible solutions include:

* Better partition-key selection.
* Hash-based distribution.
* Splitting high-volume partitions.
* Caching frequently accessed data.
* Distributing hot records across multiple keys.
* Adding capacity to overloaded nodes.

# 🗁 Sharding Architecture

Sharding distributes database partitions across multiple database servers.

Each server stores a subset of the complete dataset.

```mermaid
flowchart TD
    A[Application] --> B[Query Router]

    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]

    C --> F[Database Server 1]
    D --> G[Database Server 2]
    E --> H[Database Server 3]
```

The query router determines which shard contains the requested data.

Depending on the query, it may contact one shard or multiple shards.

# 🗁 Shard Routing

Shard routing determines where a request should be sent.

For example, an application may use the customer ID to identify a shard.

```text
Customer ID: 1025

Routing Rule:
    hash(customer_id) % 3

Result:
    Shard 2
```

The application or database routing layer uses this information to direct the query to the appropriate database server.

Efficient shard routing reduces unnecessary cross-shard communication.

# 🗁 Centralized vs Distributed Routing

**Centralized Routing**

A central query router determines the destination shard.

```mermaid
flowchart TD
    A[Application] --> B[Central Query Router]

    B --> C[Shard A]
    B --> D[Shard B]
    B --> E[Shard C]
```

**Distributed Routing**

Applications or multiple routing nodes determine shard destinations using shared partition metadata or a consistent routing algorithm.

```mermaid
flowchart TD
    A[Application 1] --> B[Router 1]
    C[Application 2] --> D[Router 2]

    B --> E[Shard Cluster]
    D --> E
```

Centralized routing simplifies management but may introduce a bottleneck or single point of failure unless it is made highly available.

Distributed routing can improve scalability but requires consistent routing information.

# 🗁 Consistent Hashing

Consistent hashing is a technique for distributing keys across nodes while minimizing key movement when nodes are added or removed.

Traditional modulo-based hashing may require substantial redistribution when the number of nodes changes.

For example:

```text
shard = hash(key) % node_count
```

Changing `node_count` can change the destination of many keys.

Consistent hashing maps both nodes and data keys onto a logical hash ring.

```mermaid
flowchart TD
    A[Hash Ring] --> B[Node A]
    A --> C[Node B]
    A --> D[Node C]

    E[Key 1] --> F[Nearest Assigned Node]
    G[Key 2] --> H[Nearest Assigned Node]
```

When a node joins or leaves, only a portion of the keys generally need reassignment.

Virtual nodes are often used to improve distribution and reduce imbalance.

# 🗁 Rebalancing Partitions

Rebalancing redistributes partitions or data across nodes to maintain a balanced system.

It may be necessary when:

* New database servers are added.
* Existing servers are removed.
* Storage becomes uneven.
* Workloads change.
* A node fails.
* A shard exceeds capacity.

A simplified rebalancing workflow:

```mermaid
flowchart TD
    A[Monitor Cluster] --> B{Imbalance Detected?}

    B -->|No| C[Continue Monitoring]
    B -->|Yes| D[Calculate Redistribution]

    D --> E[Move Data]
    E --> F[Update Routing Metadata]
    F --> G[Verify Distribution]
    G --> A
```

Rebalancing must be designed carefully because data movement can consume network bandwidth, disk I/O, and CPU resources.

# 🗁 Automatic vs Manual Rebalancing

| Aspect | Automatic | Manual |
|---|---|---|
| Trigger | System policies or thresholds | Operator decision |
| Speed | Can respond quickly | Depends on intervention |
| Control | Less direct | Greater control |
| Risk | Poor policies can trigger unnecessary movement | Human error or delayed response |
| Suitable for | Dynamic workloads | Controlled environments |

Some systems combine automatic detection with operator-approved data movement.

# 🗁 Cross-Partition Queries

A cross-partition query accesses data stored in multiple partitions.

For example, a report may need orders from all regions.

```mermaid
flowchart TD
    A[Application Query] --> B[Query Router]

    B --> C[Partition A]
    B --> D[Partition B]
    B --> E[Partition C]

    C --> F[Merge Results]
    D --> F
    E --> F

    F --> G[Application Response]
```

Cross-partition queries can require network communication and result aggregation.

They may be more expensive than queries routed to a single partition.

Strategies for reducing their cost include:

* Designing partition keys around common query patterns.
* Avoiding unnecessary distributed joins.
* Maintaining suitable indexes.
* Using precomputed aggregates.
* Keeping related data within the same partition when practical.

# 🗁 Distributed Transactions Across Partitions

A transaction that modifies multiple partitions is a distributed transaction.

For example, transferring funds between accounts stored on different shards may require coordinated updates.

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Transaction Coordinator
    participant S1 as Shard A
    participant S2 as Shard B

    A->>C: Transfer Request
    C->>S1: Debit Account
    C->>S2: Credit Account
    S1-->>C: Prepared
    S2-->>C: Prepared
    C->>S1: Commit
    C->>S2: Commit
    C-->>A: Transaction Complete
```

Two-phase commit is one possible coordination protocol.

Distributed transactions can increase latency and reduce availability during failures.

Applications may instead use workflows, compensating actions, or the saga pattern when appropriate.

# 🗁 Partition Pruning

Partition pruning is a database optimization that skips partitions that cannot contain the requested data.

For example:

```sql
SELECT *
FROM orders
WHERE order_date >= '2026-01-01'
  AND order_date < '2026-02-01';
```

If the table is partitioned by month, the database may access only the January partition.

This reduces unnecessary scanning.

Partition pruning depends on the database engine, partition definitions, and query structure.

# 🗁 Partitioning in Relational Databases

Relational database systems support partitioning in different ways.

Common capabilities include:

* Range partitioning.
* List partitioning.
* Hash partitioning.
* Composite partitioning.
* Partition pruning.
* Partition maintenance.

For example, PostgreSQL supports declarative table partitioning.

A simplified range-partitioned table:

```sql
CREATE TABLE orders (
    id BIGINT NOT NULL,
    customer_id BIGINT NOT NULL,
    order_date DATE NOT NULL,
    total_amount NUMERIC(12, 2)
) PARTITION BY RANGE (order_date);
```

Create a monthly partition:

```sql
CREATE TABLE orders_2026_01
PARTITION OF orders
FOR VALUES FROM ('2026-01-01')
TO ('2026-02-01');
```

Create another partition:

```sql
CREATE TABLE orders_2026_02
PARTITION OF orders
FOR VALUES FROM ('2026-02-01')
TO ('2026-03-01');
```

The database routes matching rows to the appropriate partition.

# 🗁 Partitioning in MongoDB

MongoDB uses sharding to distribute collection data across multiple shards.

A shard key determines how documents are distributed.

Common shard-key strategies include:

* Ranged sharding.
* Hashed sharding.
* Compound shard keys.

MongoDB uses a routing component called `mongos` to direct operations to the relevant shards.

A simplified architecture:

```mermaid
flowchart TD
    A[Application] --> B[mongos Router]

    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]

    F[Config Servers] --> B
    F --> C
    F --> D
    F --> E
```

Each shard can maintain its own replica set for availability.

# 🗁 Partitioning in Distributed Systems

Partitioning is not limited to databases.

It is also used in:

**Distributed Storage**

Files and objects are distributed across storage nodes.

**Message Brokers**

Messages are divided into partitions for parallel consumption.

**Event Streaming**

Events are distributed by key to support parallel processing and ordering within a partition.

**Search Systems**

Documents are divided into shards to distribute indexing and search workloads.

**Data Processing**

Large datasets are split into independent tasks for parallel computation.

# 🗁 Kafka Topic Partitioning

Apache Kafka divides topics into partitions.

Each partition is an ordered sequence of records.

Partitions allow multiple consumers in a consumer group to process a topic in parallel.

```mermaid
flowchart TD
    A[Kafka Topic] --> B[Partition 0]
    A --> C[Partition 1]
    A --> D[Partition 2]

    B --> E[Consumer 1]
    C --> F[Consumer 2]
    D --> G[Consumer 3]
```

Kafka maintains ordering within an individual partition, not across all partitions of a topic.

Records with the same key are generally routed to the same partition under the default keyed partitioning behavior.

# 🗁 Partitioning and Ordering

Partitioning affects ordering guarantees.

When records are distributed across multiple partitions, there is no inherent global order across all records.

For example:

```text
Partition 0:
    Event A
    Event C
    Event E

Partition 1:
    Event B
    Event D
    Event F
```

The ordering inside each partition is preserved by systems such as Kafka, but consumers processing multiple partitions concurrently may observe events in a different overall order.

If ordering is important, related events should use an appropriate partition key.

# 🗁 Partitioning Challenges

Partitioning introduces several design and operational challenges.

**Partition-Key Selection**

Poor key selection can create uneven distribution.

**Hot Partitions**

A single partition may receive excessive traffic.

**Cross-Partition Queries**

Queries may require communication with multiple nodes.

**Data Rebalancing**

Redistributing data can be expensive.

**Distributed Transactions**

Operations spanning partitions require coordination.

**Operational Complexity**

More partitions and nodes increase monitoring and maintenance requirements.

**Partition Growth**

Systems need strategies for adding capacity and handling changing workloads.

# 🗁 Partitioning Best Practices

* Select partition keys based on access patterns and distribution requirements.
* Monitor data and request distribution.
* Avoid hot partitions.
* Design queries to target specific partitions.
* Keep related data together when practical.
* Plan partition capacity before datasets become too large.
* Test rebalancing procedures.
* Account for cross-partition query costs.
* Use replication to improve availability where required.
* Monitor storage, throughput, and latency per partition.
* Document shard routing and partition metadata.
* Test node failures and data redistribution.
* Review partition strategy as application workloads evolve.

# 🗁 Summary

Partitioning divides large datasets into smaller subsets to improve scalability, workload distribution, and data management.

Horizontal partitioning divides rows, while vertical partitioning divides columns.

Common strategies include range, list, hash, and composite partitioning.

Sharding distributes partitions across multiple database servers.

Important concepts include partition keys, partition skew, hot partitions, shard routing, consistent hashing, rebalancing, cross-partition queries, and partition pruning.

A successful partitioning strategy aligns data distribution with application access patterns while controlling operational complexity and cross-partition communication costs.
