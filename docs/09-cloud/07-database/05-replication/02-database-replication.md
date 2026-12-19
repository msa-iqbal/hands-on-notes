# Database Replication

Database replication is the process of maintaining copies of database data across multiple database servers or locations.

It allows organizations to improve database availability, distribute workloads, support disaster recovery, and provide access to data from geographically distributed environments.

Replication is widely used in cloud databases, distributed systems, enterprise applications, high-availability architectures, and large-scale web platforms.

Unlike read replicas, which primarily focus on distributing read workloads, database replication covers a broader range of techniques for copying and synchronizing data between database systems.

# 🗁 What Is Database Replication?

Database replication maintains multiple copies of data across different database instances.

A database that originates changes is commonly called the source or primary database.

A database that receives replicated changes is commonly called a replica, standby, or secondary database, depending on the technology and architecture.

```mermaid
flowchart TB
    A[Application] --> B[Primary Database]
    B --> C[Replication Mechanism]
    C --> D[Replica Database 1]
    C --> E[Replica Database 2]
    C --> F[Replica Database 3]
```

For example, an online application may maintain database copies in multiple regions to improve availability and provide local read access.

# 🗁 Why Database Replication Is Important

**High availability**

Replicated database instances can provide alternative service endpoints when a database node becomes unavailable.

**Disaster recovery**

Copies of database data in separate locations can help recover from infrastructure failures or regional disasters.

**Read scalability**

Replicas can serve read queries and reduce pressure on the primary database.

**Geographical distribution**

Replicating data across regions can improve access for geographically distributed users.

**Data protection**

Additional copies can reduce the impact of certain infrastructure failures, although replication alone is not a substitute for independent backups.

**Workload isolation**

Reporting, analytics, and other read-intensive workloads can use separate database instances.

# 🗁 Database Replication Architecture

A basic replication architecture contains one primary database and multiple replicas.

```mermaid
flowchart TB
    A[Applications] --> B[Primary Database]
    B --> C[Replication Stream]
    C --> D[Replica 1]
    C --> E[Replica 2]
    C --> F[Replica 3]

    D --> G[Read Workloads]
    E --> G
    F --> G
```

The primary database accepts changes.

The replication mechanism transfers those changes to the replicas.

Depending on the database engine, replication may operate at the transaction-log level, statement level, row level, or another database-specific mechanism.

# 🗁 Types of Database Replication

Database replication can be classified according to topology, synchronization behavior, and replication mechanism.

Common replication types include:

* Primary-replica replication.
* Multi-primary replication.
* Synchronous replication.
* Asynchronous replication.
* Semi-synchronous replication.
* Physical replication.
* Logical replication.
* Snapshot replication.
* Transactional replication.
* Change Data Capture (CDC).

These categories are not mutually exclusive. For example, a database may use asynchronous logical primary-replica replication.

# 🗁 Primary-Replica Replication

Primary-replica replication uses one primary database to accept writes and one or more replicas to receive changes.

```mermaid
flowchart TB
    A[Application Writes] --> B[Primary Database]
    B --> C[Replication]
    C --> D[Replica 1]
    C --> E[Replica 2]
    C --> F[Replica 3]

    G[Read Workloads] --> D
    G --> E
    G --> F
```

Advantages:

* Simple write ownership.
* Easier conflict management.
* Supports read scaling.
* Suitable for many transactional applications.

Disadvantages:

* Primary can become a write bottleneck.
* Primary failure may interrupt writes.
* Replication lag can produce stale reads.
* Failover requires a controlled promotion process.

This architecture is common in traditional relational databases and managed cloud database services.

# 🗁 Multi-Primary Replication

Multi-primary replication allows multiple database nodes to accept write operations.

Changes are replicated between participating nodes.

```mermaid
flowchart TB
    A[Application Region 1] --> B[Database Node 1]
    C[Application Region 2] --> D[Database Node 2]
    E[Application Region 3] --> F[Database Node 3]

    B <--> D
    D <--> F
    F <--> B
```

Advantages:

* Multiple write endpoints.
* Potentially improved regional write availability.
* Reduced dependency on a single write node.
* Useful for selected geographically distributed applications.

Disadvantages:

* Concurrent writes can conflict.
* Conflict resolution is more complicated.
* Replication consistency requires careful design.
* Network partitions can affect write availability.
* Application behavior may become more complex.

Multi-primary replication requires an explicit conflict-resolution strategy.

Possible strategies include:

* Last-write-wins.
* Version-based conflict resolution.
* Application-level conflict resolution.
* Ownership-based partitioning.
* Deterministic merge operations.

Last-write-wins can discard legitimate updates if timestamps or ordering are not handled carefully.

# 🗁 Synchronous Replication

Synchronous replication coordinates transaction completion with acknowledgments from one or more replica or standby systems.

The exact guarantee depends on what is acknowledged:

* Receipt of changes.
* Persistence of changes.
* Application of changes.
* Availability of changes for reads.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary Database
    participant R as Replica

    A->>P: Submit Transaction
    P->>R: Send Replication Data
    R-->>P: Acknowledge
    P-->>A: Commit Response
```

Advantages:

* Can reduce the risk of losing acknowledged transactions.
* Supports stronger durability guarantees.
* Useful for selected high-availability architectures.

Disadvantages:

* Increased write latency.
* Replica availability may affect write availability.
* Network latency becomes important.
* Configuration must match the required durability guarantees.

Synchronous replication does not automatically mean that every replica has applied the transaction and can immediately serve the updated data. The acknowledgment semantics must be examined.

# 🗁 Asynchronous Replication

Asynchronous replication allows the primary database to commit transactions without waiting for replica acknowledgment.

Changes are transmitted and applied later.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary Database
    participant R as Replica

    A->>P: Submit Transaction
    P-->>A: Commit Response
    P->>R: Send Changes
    R-->>P: Apply Changes
```

Advantages:

* Lower write latency.
* Less dependency on immediate replica availability.
* Suitable for geographically distributed replication.
* Supports read scaling.

Disadvantages:

* Replicas may contain stale data.
* Replication lag can increase under heavy workloads.
* Recent transactions may be lost during certain failure scenarios.

Asynchronous replication is common in read-scaling and cross-region database architectures.

# 🗁 Semi-Synchronous Replication

Semi-synchronous replication combines characteristics of synchronous and asynchronous replication.

The primary waits for acknowledgment from at least one replica or a configured number of replicas before completing a transaction, according to the implementation.

The precise acknowledgment point varies by database engine.

Advantages:

* Provides an additional durability safeguard compared with fully asynchronous replication.
* Can reduce the amount of acknowledged data missing from replicas after certain failures.

Disadvantages:

* May increase transaction latency.
* Depends on replica availability.
* Does not necessarily guarantee that acknowledged changes have been applied and are immediately readable.

MySQL supports semi-synchronous replication through its replication plugins.

# 🗁 Physical Replication

Physical replication copies database changes at the storage or database-file level.

It generally transfers database-specific log records that allow a standby to reproduce the primary database state.

PostgreSQL streaming replication is a common example.

```mermaid
flowchart TB
    A[Primary Database] --> B[Write-Ahead Log]
    B --> C[Replication Stream]
    C --> D[Standby Database]
    D --> E[Replay WAL Records]
    E --> F[Updated Database State]
```

Characteristics:

* Usually replicates an entire database instance or cluster-level data.
* Preserves database structures and physical changes.
* Often requires compatible database versions and configurations.
* Is generally database-engine-specific.

Physical replication is useful for standby servers, read replicas, and high-availability architectures.

# 🗁 Logical Replication

Logical replication transfers database changes in a logical representation rather than copying physical database storage blocks.

It can replicate selected tables or data changes depending on the database engine.

```mermaid
flowchart TB
    A[Source Database] --> B[Logical Change Stream]
    B --> C[Publication]
    C --> D[Subscriber]
    D --> E[Target Tables]
```

PostgreSQL logical replication uses publications and subscriptions.

Example publication:

```sql
CREATE PUBLICATION app_publication
FOR TABLE customers, products;
```

Example subscription:

```sql
CREATE SUBSCRIPTION app_subscription
CONNECTION 'host=source-host dbname=appdb user=replicator password=secret'
PUBLICATION app_publication;
```

These commands require appropriate permissions, network connectivity, replication configuration, and compatible database settings.

Advantages:

* Selective table replication.
* Useful for migrations.
* Can support different replication topologies.
* Provides a logical data transfer mechanism.

Limitations:

* Not all database objects and operations are replicated automatically.
* Schema changes may require separate coordination.
* Replication conflicts can occur.
* Sequence state and large objects require additional consideration in PostgreSQL logical replication.

# 🗁 Snapshot Replication

Snapshot replication transfers a point-in-time copy of selected data from one database to another.

It is useful when the destination needs an initial copy or when periodic synchronization is sufficient.

```mermaid
flowchart TD
    A[Source Database] --> B[Create Snapshot]
    B --> C[Transfer Snapshot]
    C --> D[Destination Database]
    D --> E[Available Data Copy]
```

Advantages:

* Straightforward initial data transfer.
* Useful for relatively static datasets.
* Suitable for periodic data distribution.

Disadvantages:

* Repeated snapshots can be expensive.
* Data may become outdated between transfers.
* Large datasets require significant transfer resources.

Snapshot replication is often used as an initial synchronization step before continuous change replication.

# 🗁 Transactional Replication

Transactional replication transfers committed changes from a source database to a destination database.

Depending on the platform, it can capture and deliver individual data modifications in transaction order.

```mermaid
flowchart TB
    A[Source Transaction] --> B[Transaction Log]
    B --> C[Change Capture]
    C --> D[Distribution]
    D --> E[Destination Database]
    E --> F[Applied Changes]
```

Transactional replication is particularly useful for maintaining near-real-time copies of selected data.

The implementation and supported capabilities vary between database platforms.

# 🗁 Change Data Capture (CDC)

Change Data Capture identifies and captures changes made to database records.

CDC can be used to transfer changes into other databases, search indexes, analytics platforms, data warehouses, and event-driven applications.

Common captured operations include:

* Insert.
* Update.
* Delete.
* Transaction metadata.

```mermaid
flowchart TB
    A[Source Database] --> B[Transaction Log]
    B --> C[CDC Connector]
    C --> D[Change Event Stream]
    D --> E[Destination Database]
    D --> F[Data Warehouse]
    D --> G[Search Index]
    D --> H[Event Consumers]
```

CDC is commonly implemented using database logs, database-native change streams, or other change-tracking mechanisms.

Popular technologies include:

* Debezium.
* Apache Kafka Connect.
* Database-native CDC services.
* Cloud-managed data replication services.

CDC consumers should account for event ordering, duplicate delivery, schema changes, and replay behavior.

# 🗁 Database Replication vs Database Backup

Replication and backup are related but serve different purposes.

| Feature | Replication | Backup |
|---|---|---|
| Main purpose | Maintain synchronized copies | Recover historical data |
| Update behavior | Continuously or periodically applies changes | Captures a recovery point |
| Accidental deletion | May replicate deletion | Can restore an earlier copy |
| Corruption protection | May replicate corruption | Independent backup can preserve an earlier state |
| Disaster recovery | Supports failover and recovery | Supports restoration |
| Historical versions | Not inherently guaranteed | Depends on backup retention |
| Recovery approach | Promote or reconnect to a replica | Restore backup and apply logs if supported |

A replicated database can quickly reproduce an accidental deletion or corrupted update.

Therefore, replication must be combined with appropriate backup and recovery strategies.

# 🗁 Replication Topologies

Replication topology describes how database nodes connect and exchange changes.

**One-to-one**

One source replicates to one destination.

```mermaid
flowchart LR
    A[Primary] --> B[Replica]
```

**One-to-many**

One primary replicates to multiple replicas.

```mermaid
flowchart TB
    A[Primary] --> B[Replica 1]
    A --> C[Replica 2]
    A --> D[Replica 3]
```

**Cascading replication**

A replica forwards replicated changes to additional replicas, where supported.

```mermaid
flowchart TB
    A[Primary] --> B[Replica 1]
    B --> C[Replica 2]
    B --> D[Replica 3]
```

**Many-to-many**

Multiple database nodes exchange changes.

```mermaid
flowchart TB
    A[Node 1] <--> B[Node 2]
    B <--> C[Node 3]
    C <--> A
```

Many-to-many topologies require careful conflict handling and are not supported in the same way by every database engine.

# 🗁 Replication Conflict Resolution

Replication conflicts occur when multiple nodes modify the same logical data and the changes cannot be applied together without a resolution rule.

Example:

```text
Node A:
  account.status = "ACTIVE"

Node B:
  account.status = "SUSPENDED"
```

Both nodes independently update the same record.

When changes are exchanged, the system must determine the resulting value.

Common approaches include:

**Last-write-wins**

The system selects the change with the latest recognized timestamp or version.

**Application-level resolution**

Business logic determines how competing changes should be merged.

**Version-based resolution**

Version numbers or vector clocks help identify concurrent updates.

**Conflict-free data structures**

Certain data types and operations can be designed to merge safely.

**Single-writer ownership**

Each record or partition has one designated writer to avoid competing updates.

The best strategy depends on business semantics. Financial transactions, inventory, user profiles, and collaborative editing may require different conflict-resolution models.

# 🗁 Replication Consistency Models

Consistency describes how changes become visible across replicated database nodes.

Common models include:

| Model | Description |
|---|---|
| Strong consistency | Reads observe the latest committed value according to the system's consistency guarantees |
| Eventual consistency | Replicas converge when updates stop and replication completes |
| Causal consistency | Causally related operations preserve their observed ordering |
| Read-after-write consistency | A client can observe its own successful writes |
| Monotonic reads | A client does not observe an older state after observing a newer one |

Consistency guarantees are specific to the database system and configuration.

Do not assume that replication automatically provides strong consistency.

# 🗁 Replication Lag Monitoring

Replication lag measures how far a replica is behind its source.

Lag can be measured using:

* Time delay.
* Log sequence positions.
* Transaction identifiers.
* Replication offsets.
* Applied change positions.

Example PostgreSQL monitoring:

```sql
SELECT
    application_name,
    state,
    sync_state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

For MySQL, inspect replica status:

```sql
SHOW REPLICA STATUS;
```

Relevant monitoring indicators include:

* Received log position.
* Applied log position.
* Replication thread state.
* Seconds behind source where available.
* Replication errors.
* Network throughput.
* Queue or backlog size.

A time-based lag metric may be misleading when the source is idle. Prefer database-specific replication positions and health indicators when assessing actual replication progress.

# 🗁 Cross-Region Replication

Cross-region replication maintains database copies in geographically separate cloud regions.

```mermaid
flowchart TB
    subgraph R1[Region 1]
        A[Application 1]
        B[Primary Database]
        A --> B
    end

    subgraph R2[Region 2]
        C[Application 2]
        D[Replica Database]
        C --> D
    end

    B --> E[Cross-Region Replication]
    E --> D
```

Benefits include:

* Regional disaster recovery.
* Geographic read distribution.
* Reduced regional dependency.
* Support for business continuity objectives.

Challenges include:

* Inter-region network latency.
* Data transfer costs.
* Replication lag.
* Regional service availability.
* Failover coordination.
* Data residency and compliance requirements.

Cross-region replication is often asynchronous because of network distance and latency requirements.

# 🗁 Database Replication in AWS

AWS provides several database replication capabilities.

**Amazon RDS**

Supports read replicas and engine-specific replication mechanisms for supported database engines.

**Amazon Aurora**

Provides Aurora Replicas and distributed cluster storage capabilities.

**Amazon DynamoDB**

Supports Global Tables for multi-Region replication with multi-Region access patterns and conflict-resolution behavior defined by the service.

**AWS Database Migration Service (AWS DMS)**

Supports full-load migration and ongoing change data capture for supported source and target databases.

Example architecture:

```mermaid
flowchart TB
    A[Application] --> B[Amazon RDS Primary]
    B --> C[Read Replica]
    B --> D[Cross-Region Replica]

    E[AWS DMS] --> F[Target Database]
    B --> E
```

The exact replication behavior depends on the selected AWS service and database engine.

# 🗁 Database Replication in Google Cloud

Google Cloud provides replication capabilities across several database services.

**Cloud SQL**

Supports read replicas and database-engine-specific replication configurations.

**AlloyDB**

Provides managed PostgreSQL-compatible database architecture with read pool instances and other replication-related capabilities.

**Spanner**

Uses distributed replication as part of its globally distributed database architecture.

**Bigtable**

Supports replication across clusters in supported instance configurations.

**Datastream**

Provides change data capture and replication pipelines for supported source and destination systems.

Example architecture:

```mermaid
flowchart TB
    A[Application] --> B[Cloud SQL Primary]
    B --> C[Cloud SQL Read Replica]

    D[Datastream] --> E[BigQuery]
    F[Source Database] --> D
```

Each service has different replication guarantees, topology options, and operational models.

# 🗁 Database Replication in Microsoft Azure

Azure offers replication capabilities across its database products.

**Azure Database for PostgreSQL**

Supports read replicas in supported configurations.

**Azure SQL Database**

Provides high-availability and read-scale capabilities depending on the service tier and configuration.

**Azure Cosmos DB**

Supports globally distributed data replication and multi-region configurations.

**Azure Database Migration Service**

Supports database migration workflows, with continuous synchronization options depending on the source and target.

Example architecture:

```mermaid
flowchart TB
    A[Application] --> B[Azure Database Primary]
    B --> C[Read Replica]

    D[Source Database] --> E[Migration Service]
    E --> F[Target Database]
```

Replication behavior differs by product. A Cosmos DB multi-region architecture, a PostgreSQL read replica, and an Azure SQL read-scale replica are not interchangeable designs.

# 🗁 Replication Security

Replication introduces network connections and data movement between database systems.

Important security practices include:

* Encrypt replication traffic in transit.
* Use private networking where possible.
* Restrict replication endpoints.
* Apply least-privilege replication permissions.
* Protect replication credentials.
* Rotate secrets.
* Monitor replication connections.
* Encrypt stored replicas where supported.
* Review cross-region data transfer and residency requirements.
* Audit changes to replication configuration.

Replication users should have only the permissions required for the selected replication mechanism.

# 🗁 Replication Failure Scenarios

Replication can fail for several reasons.

**Network interruption**

The replica cannot communicate with the source.

**Authentication failure**

Replication credentials are invalid or permissions have changed.

**Insufficient storage**

The replica cannot persist incoming changes.

**Log retention problems**

Required transaction logs are removed before the replica receives them.

**Schema incompatibility**

A logical replication destination cannot apply a change because its schema differs.

**Replica overload**

The replica cannot process incoming changes quickly enough.

**Configuration errors**

Replication slots, firewall rules, endpoints, or database parameters are incorrect.

# 🗁 Replication Troubleshooting

A systematic troubleshooting process helps identify the cause of replication failures.

**Check replication connectivity**

```bash
nc -vz database-host 5432
```

Use the appropriate port for the database engine.

**Check PostgreSQL replication state**

```sql
SELECT
    application_name,
    state,
    sync_state,
    client_addr
FROM pg_stat_replication;
```

**Check PostgreSQL recovery state**

```sql
SELECT pg_is_in_recovery();
```

**Check MySQL replica status**

```sql
SHOW REPLICA STATUS;
```

**Inspect database logs**

Look for:

* Connection failures.
* Authentication errors.
* Missing WAL or binary logs.
* Replication conflicts.
* Storage errors.
* Network timeouts.
* Invalid configuration.

**Check resource utilization**

Monitor CPU, memory, disk throughput, disk capacity, and network utilization.

**Verify replication positions**

Compare received and applied transaction-log positions.

**Validate recovery procedures**

Test whether a replica can resume replication or requires reinitialization.

# 🗁 Practical Lab: PostgreSQL Logical Replication

This lab demonstrates logical replication between two PostgreSQL databases.

**Requirements**

* Docker.
* Docker Compose.
* PostgreSQL.
* Basic SQL knowledge.

Create a project directory:

```bash
mkdir logical-replication-lab
cd logical-replication-lab
```

Create `docker-compose.yml`:

```yaml
services:
  source:
    image: postgres:17
    container_name: pg-source
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: source-password
      POSTGRES_DB: appdb
    command:
      - postgres
      - -c
      - wal_level=logical
    ports:
      - "5432:5432"

  target:
    image: postgres:17
    container_name: pg-target
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: target-password
      POSTGRES_DB: appdb
    ports:
      - "5433:5432"
```

Start the databases:

```bash
docker compose up -d
```

Create a table on the source:

```bash
docker exec -it pg-source \
  psql -U admin -d appdb
```

```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    price NUMERIC(10, 2)
);

INSERT INTO products (name, price)
VALUES
    ('Laptop', 1200.00),
    ('Keyboard', 75.00);
```

Create a replication user:

```sql
CREATE ROLE replicator
WITH LOGIN REPLICATION PASSWORD 'replication-password';
```

Create a publication:

```sql
CREATE PUBLICATION product_publication
FOR TABLE products;
```

On the target database, create the matching table:

```bash
docker exec -it pg-target \
  psql -U admin -d appdb
```

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    price NUMERIC(10, 2)
);
```

Create the subscription:

```sql
CREATE SUBSCRIPTION product_subscription
CONNECTION 'host=source port=5432 dbname=appdb user=replicator password=replication-password'
PUBLICATION product_publication;
```

The Docker Compose service name `source` is resolvable from the target container through the Compose network.

Verify the replicated records:

```sql
SELECT * FROM products;
```

Insert another record on the source:

```sql
INSERT INTO products (name, price)
VALUES ('Monitor', 250.00);
```

Query the target again:

```sql
SELECT * FROM products;
```

The new record should appear after the replication change is received and applied.

**Lab tasks**

1. Update an existing product on the source.
2. Delete a product on the source.
3. Observe the changes on the target.
4. Inspect publication and subscription metadata.
5. Temporarily interrupt the target and observe replication recovery.
6. Add another table to a publication.
7. Investigate how schema changes are managed separately.
8. Compare logical replication with physical streaming replication.

**Expected outcome**

A working PostgreSQL logical replication setup that transfers selected table changes from a source database to a separate destination database.

# 🗁 Common Database Replication Mistakes

**Treating replication as a backup**

Replicated deletions and corruptions may also appear on replicas.

**Ignoring replication lag**

Applications may return stale data when reading from delayed replicas.

**Assuming synchronous replication always means zero data loss**

The actual guarantee depends on acknowledgment and persistence semantics.

**Using multi-primary replication without conflict resolution**

Concurrent writes can produce inconsistent or conflicting data.

**Ignoring schema compatibility**

Logical replication may fail when source and destination schemas are incompatible.

**Ignoring replication monitoring**

Replication failures can remain unnoticed until the replica becomes significantly outdated.

**Failing to test promotion**

A replica that has never been tested as a replacement primary may fail during an emergency.

**Overlooking log retention**

Missing required transaction logs can force a replica to be rebuilt or reinitialized.

# 🗁 Best Practices

* Select replication technology according to the database engine and workload.
* Define consistency and durability requirements before choosing a replication mode.
* Monitor replication lag and replication errors.
* Use synchronous replication when its consistency and availability trade-offs meet requirements.
* Use asynchronous replication for workloads that can tolerate bounded staleness or potential recovery-point loss.
* Design explicit conflict-resolution policies for multi-primary systems.
* Protect replication traffic and credentials.
* Use independent backups in addition to replication.
* Test recovery, failover, and replica reinitialization procedures.
* Monitor transaction-log retention and storage capacity.
* Document replication topology and ownership.
* Validate database versions and schema compatibility.
* Review regional data residency and network costs.
* Automate monitoring and alerting for replication failures.

# 🗁 Knowledge Check

1. What is database replication?
2. How does primary-replica replication work?
3. What is multi-primary replication?
4. What is the difference between synchronous and asynchronous replication?
5. What is semi-synchronous replication?
6. How does physical replication differ from logical replication?
7. What is snapshot replication?
8. What is transactional replication?
9. What is Change Data Capture?
10. What is the difference between replication and backup?
11. What is replication lag?
12. Why does multi-primary replication require conflict resolution?
13. What is cross-region replication?
14. How do database transaction logs support replication?
15. What should be monitored to detect replication failures?

# 🗁 Key Takeaways

* Database replication maintains copies of data across multiple database systems.
* It supports high availability, read scalability, geographical distribution, and disaster recovery.
* Primary-replica and multi-primary are common replication topologies.
* Synchronous, asynchronous, and semi-synchronous replication provide different durability and latency characteristics.
* Physical and logical replication operate at different levels.
* CDC captures database changes for downstream systems and data pipelines.
* Replication does not replace independent backups.
* Replication lag, conflicts, schema compatibility, and failure recovery must be managed.
* Cloud providers offer different replication capabilities depending on the database service.
* Monitoring and recovery testing are essential for reliable replicated database architectures.

# 🗁 Further Reading

* [PostgreSQL Replication Documentation](https://www.postgresql.org/docs/current/high-availability.html)
* [PostgreSQL Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
* [MySQL Replication Documentation](https://dev.mysql.com/doc/refman/8.4/en/replication.html)
* [Amazon RDS Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
* [AWS Database Migration Service](https://docs.aws.amazon.com/dms/)
* [Google Cloud Datastream](https://cloud.google.com/datastream/docs)
* [Azure Database Migration Service](https://learn.microsoft.com/azure/dms/)
