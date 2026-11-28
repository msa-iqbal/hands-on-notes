# Replication Basics

Database replication is the process of copying and maintaining database changes across multiple database instances.

It allows multiple database servers to maintain copies of the same logical dataset while serving different operational purposes.

Replication is commonly used to improve:

* Database availability.
* Fault tolerance.
* Read scalability.
* Disaster recovery.
* Geographic data distribution.
* Infrastructure flexibility.

Understanding replication fundamentals is essential before designing primary-replica architectures, synchronous replication, asynchronous replication, read replicas, and automated failover.

# 🗁 What Is Database Replication?

Database replication continuously or periodically transfers data changes from one database instance to another.

Consider an application with a primary database and two replicas.

```text
                 Application
                      |
                      v
               Primary Database
                      |
                Change Stream
                      |
             +--------+--------+
             |                 |
             v                 v
         Replica A         Replica B
```

When the application inserts a record into the primary database, the replication mechanism transfers the corresponding change to the replicas.

The replicas apply the change to their local database storage.

The time required for this process depends on the replication mechanism, network conditions, database workload, and synchronization configuration.

# 🗁 Why Replication Is Necessary

A database server can fail because of:

* Hardware problems.
* Operating system failures.
* Storage failures.
* Network interruptions.
* Database process crashes.
* Software defects.
* Infrastructure outages.
* Data center failures.

Without replication, an application may have to wait until its only database server is repaired or restored.

With replication, another database instance may continue providing service or become the new primary.

Replication also helps distribute read workloads and maintain database copies in different geographic locations.

# 🗁 Important Replication Terminology

Understanding common terminology makes replication architecture easier to understand.

| Term | Description |
| --- | --- |
| Primary | Database instance responsible for primary write operations |
| Replica | Database instance receiving replicated changes |
| Source | Instance from which changes originate |
| Standby | Secondary database maintained for availability or recovery |
| Replication stream | Sequence of changes transferred between instances |
| Transaction log | Record of database changes |
| Replication lag | Delay between source changes and replica application |
| Synchronization | Process of bringing database copies into the required state |
| Promotion | Making an eligible replica the new primary |
| Failover | Switching service to another database after failure |
| Failback | Returning to a preferred or recovered primary arrangement |
| Split-brain | Situation where multiple instances incorrectly operate as independent primaries |

The exact terminology varies between database engines.

# 🗁 How Replication Works Internally

Most database replication mechanisms involve a series of operations.

**Initial data synchronization**

The replica must obtain a starting copy of the source database.

This can happen through:

* A physical database backup.
* A logical database export.
* A storage snapshot.
* A database-specific initial synchronization process.

**Change capture**

The primary records modifications in a transaction log or another replication mechanism.

**Change transmission**

The recorded changes are transmitted over a network connection.

**Change application**

The replica processes incoming changes and updates its local data.

**Synchronization monitoring**

The system monitors progress and detects problems.

```text
       Primary Database
              |
              v
       Execute Transaction
              |
              v
       Record Changes
              |
              v
       Capture Log Records
              |
              v
       Transmit Changes
              |
              v
       Replica Receives Data
              |
              v
       Apply Changes
              |
              v
       Updated Replica
```

# 🗁 Initial Synchronization

A new replica cannot normally begin by applying recent changes to an empty database.

It first needs a valid starting state.

For example:

```text
Primary Database:
    100 GB of existing data

New Replica:
    Empty database

Initial synchronization:
    Transfer a consistent starting copy

After synchronization:
    Replica begins receiving subsequent changes
```

The initial copy may take considerable time for large databases.

During this process, the database engine must coordinate the starting snapshot with the change stream so that transactions are neither lost nor incorrectly applied.

# 🗁 Continuous Change Replication

After initial synchronization, the replica receives changes generated by the primary.

For example, an application executes:

```sql
INSERT INTO users (id, name)
VALUES (101, 'Alice');
```

The primary commits the transaction and records the relevant change information.

The replication mechanism transmits that information to replicas.

After applying the change, the replicas contain the inserted record.

A simplified representation:

```text
Primary:
    INSERT user 101
          |
          v
    Transaction Log
          |
          v
    Replication Stream
          |
     +----+----+
     |         |
     v         v
  Replica A  Replica B
     |         |
     v         v
  User 101  User 101
```

The actual implementation depends on whether replication uses physical log records, logical changes, document operations, or another mechanism.

# 🗁 Transaction Logs and Replication

Transaction logs provide an ordered record of database modifications.

They are important for:

* Crash recovery.
* Replication.
* Point-in-time recovery.
* Change tracking.
* Database consistency.

Different database systems use different log mechanisms.

| Database | Replication-related mechanism |
| --- | --- |
| PostgreSQL | Write-Ahead Log (WAL) |
| MySQL | Binary Log |
| MongoDB | Oplog |
| Redis | Replication stream and offsets |

**PostgreSQL WAL**

PostgreSQL writes changes to its Write-Ahead Log before corresponding data pages must be written to the database files.

Physical replicas can receive and replay WAL records.

**MySQL Binary Log**

MySQL records database events in binary logs.

Replica servers retrieve and apply events according to the replication configuration.

**MongoDB Oplog**

MongoDB replica sets use an operation log to distribute database changes between members.

**Redis Replication Stream**

Redis transfers dataset synchronization information and subsequent write operations to replicas.

# 🗁 Physical Replication

Physical replication transfers database changes at the storage or database-file level.

It generally preserves the physical representation of the database.

Characteristics:

* Copies physical database changes.
* Often uses transaction-log records.
* Typically requires compatible database versions and storage formats.
* Can efficiently replicate large datasets.
* Usually applies to an entire database instance or cluster.

PostgreSQL physical streaming replication is a common example.

A simplified PostgreSQL architecture:

```text
             PostgreSQL Primary
                     |
                     v
                  WAL Logs
                     |
                     v
              WAL Transmission
                     |
                     v
             PostgreSQL Standby
                     |
                     v
                WAL Replay
```

Physical replication is particularly useful for maintaining standby database servers.

# 🗁 Logical Replication

Logical replication transfers database changes in a logical representation.

Instead of copying physical storage changes, it communicates changes such as:

* INSERT.
* UPDATE.
* DELETE.
* Other supported database changes.

Characteristics:

* Can replicate selected tables or data.
* Supports more flexible data distribution.
* Can help with migrations and integrations.
* May support replication between compatible but different database versions.
* Requires attention to schema and object compatibility.

PostgreSQL logical replication is an example.

A simplified architecture:

```text
              Publisher
                  |
                  v
             Publications
                  |
                  v
             Change Stream
                  |
                  v
             Subscription
                  |
                  v
              Subscriber
```

Logical replication is not automatically a complete database migration mechanism. Schema definitions and other database objects may require separate management.

# 🗁 Physical vs Logical Replication

| Feature | Physical replication | Logical replication |
| --- | --- | --- |
| Replication level | Physical database changes | Logical data changes |
| Typical scope | Entire database instance or cluster | Selected supported objects |
| Flexibility | More limited | More flexible |
| Schema handling | Physical structure is replicated | Schema compatibility must be managed |
| Common use | Standby and high availability | Data distribution and migration |
| PostgreSQL example | Streaming replication | Publications and subscriptions |

The exact capabilities differ between database products.

# 🗁 Replication Topology

A replication topology describes the arrangement and relationships between database instances.

Common topologies include:

**Single-primary**

One primary sends changes to multiple replicas.

```text
                 Primary
                    |
          +---------+---------+
          |         |         |
          v         v         v
         R1        R2        R3
```

This is a common architecture because write ownership is straightforward.

**Primary-replica chain**

One replica forwards changes to another replica where the database engine supports cascading replication.

```text
Primary
   |
   v
Replica A
   |
   v
Replica B
   |
   v
Replica C
```

This can reduce the number of direct connections to the primary, but it introduces additional replication dependencies and latency.

**Multi-primary**

Multiple database instances accept writes and exchange changes.

```text
       Primary A <----> Primary B
            ^                ^
            |                |
            v                v
       Primary C <----> Primary D
```

Multi-primary architectures require conflict detection or resolution strategies.

# 🗁 Synchronous Replication

In synchronous replication, the primary waits for acknowledgement from one or more replicas according to the configured commit policy.

A simplified workflow:

```text
Application
    |
    v
Primary
    |
    v
Send Change
    |
    v
Replica A
    |
    v
Acknowledgement
    |
    v
Primary Confirms Commit
    |
    v
Application Receives Success
```

The exact acknowledgement point varies by database implementation.

Some systems acknowledge after a replica receives and durably records changes; others can wait for the replica to apply them.

Advantages:

* Stronger protection against losing acknowledged transactions under the configured failure assumptions.
* Better coordination between primary and replicas.
* Useful for critical database workloads.

Disadvantages:

* Higher write latency.
* Network dependency.
* Reduced write availability when required replicas are unavailable.
* More complicated operational configuration.

Synchronous replication does not automatically guarantee zero data loss under every possible failure scenario.

# 🗁 Asynchronous Replication

In asynchronous replication, the primary does not wait for every replica to acknowledge each transaction before confirming the commit to the application.

```text
Application
    |
    v
Primary
    |
    +----------------------+
    |                      |
    v                      v
Commit Confirmed      Send Changes
    |                      |
    v                      v
Application            Replica
                           |
                           v
                      Apply Changes
```

Advantages:

* Lower write latency.
* Less dependency on replica availability.
* Suitable for read scaling and geographically distributed replicas.

Disadvantages:

* Replication lag.
* Potential loss of recent acknowledged transactions during certain primary failures.
* Stale reads from replicas.

Asynchronous replication is common in production systems, especially when performance and geographic distribution are important.

# 🗁 Replication Lag

Replication lag is the delay between a change occurring on the primary and becoming available on a replica.

Example:

```text
10:00:00
    Primary commits transaction A

10:00:01
    Replica receives transaction A

10:00:03
    Replica applies transaction A
```

The replica becomes consistent with that transaction after three seconds.

Replication lag can be caused by:

* Network congestion.
* High transaction volume.
* Slow storage.
* Insufficient CPU.
* Large transactions.
* Long-running queries.
* Replica processing limitations.
* Replication interruptions.

Lag is not always measured in the same way across database engines. It may be represented by time, log positions, offsets, or other progress indicators.

# 🗁 Replication Consistency

Replication consistency describes the relationship between the data visible on different database instances.

Consider:

```text
Primary:
    balance = 500

Replica:
    balance = 450
```

The replica may temporarily return an older value because it has not applied the latest transaction.

Important consistency concepts include:

**Strong consistency**

The system guarantees reads according to a defined consistency model, preventing certain stale observations.

**Eventual consistency**

Replicas may temporarily differ but converge when changes are successfully delivered and applied.

**Read-after-write consistency**

A client can observe its own successful write when reading afterward.

**Causal consistency**

Operations that are causally related preserve their required ordering under the supported consistency model.

These guarantees depend on the database, replication mode, read configuration, and application behavior.

# 🗁 Replication and Read Operations

A primary-replica architecture can distribute read operations.

Example:

```text
              Application
                   |
             Query Router
                   |
          +--------+--------+
          |                 |
          v                 v
      Primary            Replicas
      READ/WRITE           READ
                            |
                     +------+------+
                     |             |
                     v             v
                 Replica A     Replica B
```

The application can route:

* INSERT operations to the primary.
* UPDATE operations to the primary.
* DELETE operations to the primary.
* Reporting queries to replicas.
* Analytics queries to suitable replicas.

However, not every read should be routed to a replica.

For example, an application that updates an account balance and immediately displays the new balance may need to read from the primary or use a database-specific consistency mechanism.

# 🗁 Replication and High Availability

Replication provides additional database instances that may be used during failures.

A typical high-availability architecture includes:

* Primary database.
* One or more replicas.
* Failure detection.
* Leader election or a controlled promotion process.
* Application connection management.
* Recovery and rejoining procedures.

Example:

```text
Normal Operation:

Primary A
    |
    +------ Replica B
    |
    +------ Replica C


Primary Failure:

Replica B
    |
    v
Promoted to Primary


Recovery:

Former Primary A
    |
    v
Rejoin as Replica
```

Replication alone does not guarantee automatic failover.

The database system or external orchestration mechanism must determine which instance can safely become primary.

# 🗁 Replication and Disaster Recovery

Replication can help maintain database copies in separate failure domains.

For example:

```text
Primary Region
      |
      v
Local Replica
      |
      v
Remote Region Replica
```

A remote replica can provide another recovery option when an entire region becomes unavailable.

However, replication can propagate:

* Accidental deletions.
* Incorrect updates.
* Application bugs.
* Malicious modifications.
* Logical corruption.

Therefore, remote replication must be combined with independent backups and historical recovery points.

# 🗁 Replication Security

Replication connections transfer potentially sensitive database information.

Protect them using:

* Dedicated replication accounts.
* Strong authentication.
* TLS encryption.
* Restricted network access.
* Least-privilege permissions.
* Credential rotation.
* Connection monitoring.

Avoid exposing replication ports directly to untrusted networks.

Replication credentials should not automatically receive unrestricted administrative permissions.

# 🗁 Common Replication Problems

**Replica disconnected**

The replica cannot communicate with the primary.

**Replication lag increases**

The replica cannot process incoming changes quickly enough.

**Transaction-log retention problems**

Required log records may be removed before a replica consumes them.

**Initial synchronization failure**

The starting copy is incomplete or incompatible.

**Replica divergence**

The replica no longer matches the expected source state.

**Network partition**

Database instances cannot reliably communicate.

**Split-brain**

More than one instance accepts writes as primary.

**Insufficient storage**

Retained logs or replicated data exhaust available disk space.

These problems require monitoring, appropriate configuration, and documented recovery procedures.

# 🗁 Practical Example: PostgreSQL Replication

Consider two PostgreSQL servers:

```text
Primary:
    10.0.0.10

Standby:
    10.0.0.20
```

The primary configuration includes:

```conf
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
```

Create a replication role:

```sql
CREATE ROLE replicator
WITH REPLICATION LOGIN PASSWORD 'strong-secret';
```

Allow the standby to connect through `pg_hba.conf`:

```conf
host replication replicator 10.0.0.20/32 scram-sha-256
```

Initialize the standby:

```bash
pg_basebackup \
  -h 10.0.0.10 \
  -U replicator \
  -D /var/lib/postgresql/data \
  -R \
  -P
```

Start PostgreSQL on the standby using the appropriate service configuration.

Check replication status on the primary:

```sql
SELECT
    application_name,
    client_addr,
    state,
    sync_state
FROM pg_stat_replication;
```

Check whether the standby is in recovery:

```sql
SELECT pg_is_in_recovery();
```

A result of `true` indicates that the instance is operating as a standby in recovery mode.

# 🗁 Practical Exercise

Design a database replication system for a web application.

Requirements:

```text
Database:
    PostgreSQL

Primary:
    1 server

Replicas:
    2 servers

Write operations:
    Primary

Read operations:
    Primary and replicas

Replication:
    Streaming replication

Backup:
    Independent physical backups
    Continuous WAL archiving

Monitoring:
    Replication lag
    Connection status
    Disk usage
```

Complete these tasks:

* Draw the replication topology.
* Explain how initial synchronization works.
* Describe how changes reach replicas.
* Explain the difference between physical and logical replication.
* Identify queries that should always read from the primary.
* Define alerts for replication lag.
* Describe how you would handle a disconnected replica.
* Explain how the system would recover after primary failure.
* Identify which risks are addressed by independent backups rather than replication.

# 🗁 Knowledge Check

* What is database replication?
* What is the purpose of initial synchronization?
* How do transaction logs support replication?
* What is the difference between physical and logical replication?
* What is a replication topology?
* What is synchronous replication?
* What is asynchronous replication?
* What does replication lag represent?
* Why can a replica return stale data?
* What is eventual consistency?
* How does replication contribute to high availability?
* Why does replication not replace backup?
* What is split-brain?
* Why should replication connections use dedicated credentials?
* Which PostgreSQL view can be used to inspect connected replication clients?

# 🗁 Key Takeaways

* Replication maintains additional copies of database data.
* Initial synchronization establishes a valid starting state.
* Continuous replication transfers changes after initialization.
* Transaction logs are central to many replication mechanisms.
* Physical replication transfers physical database changes.
* Logical replication transfers logical data changes.
* Replication can be synchronous or asynchronous.
* Replication lag affects read freshness and recovery guarantees.
* Replicas can improve read scalability and availability.
* Replication does not automatically provide failover.
* Database-specific configuration determines replication behavior.
* Security, monitoring, and independent backups are essential parts of a reliable replication design.

# 🗁 Further Reading

* PostgreSQL High Availability: <https://www.postgresql.org/docs/current/high-availability.html>
* PostgreSQL Streaming Replication: <https://www.postgresql.org/docs/current/warm-standby.html>
* PostgreSQL Logical Replication: <https://www.postgresql.org/docs/current/logical-replication.html>
* MySQL Replication: <https://dev.mysql.com/doc/refman/8.4/en/replication.html>
* MongoDB Replication: <https://www.mongodb.com/docs/manual/replication/>
* Redis Replication: <https://redis.io/docs/latest/operate/oss_and_stack/management/replication/>
