# Replication

Practical, structured notes for understanding and implementing **database replication, read scaling, high availability, and failover**.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Replication Basics|Replication concepts, replication models, use cases, benefits, limitations, and replication architecture|
|02|Primary & Replica|Primary-replica architecture, data flow, replication roles, replica management, and topology|
|03|Synchronous Replication|Synchronous replication, write acknowledgment, consistency, latency, and availability trade-offs|
|04|Asynchronous Replication|Asynchronous replication, replication lag, eventual consistency, and performance characteristics|
|05|Read Replicas|Read replicas, read scaling, routing read traffic, replica lag, and read consistency|
|06|Failover|Failover concepts, automatic and manual failover, leader election, recovery, and failback|

# 🗁 Structure

The notes progress from **replication fundamentals → primary-replica architecture → synchronous and asynchronous replication → read replicas → failover and recovery**.

The early topics establish how replication works and how database nodes coordinate, while later topics focus on read scaling, consistency, availability, failure handling, and recovery.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 Database Replication

Database replication is the process of maintaining copies of database data across multiple database instances or servers.

A database that replicates its data can provide:

* Higher availability.
* Improved fault tolerance.
* Read scalability.
* Disaster recovery capabilities.
* Geographic data distribution.
* Reduced downtime during infrastructure failures.

Replication is a fundamental concept in distributed database architecture.

However, replication introduces additional complexity involving consistency, network communication, synchronization, replication lag, failover, and conflict management.

# 🗁 What Is Database Replication?

Database replication copies data changes from one database instance to another.

A typical replication architecture contains:

* A primary database that accepts writes.
* One or more replica databases that receive replicated changes.
* A communication mechanism that transfers changes.
* A replication process that applies those changes.

Example:

```text
                Application
                     |
                     v
              Primary Database
                     |
          Replication Communication
                     |
          +----------+----------+
          |                     |
          v                     v
      Replica 1             Replica 2
          |                     |
          v                     v
      Read Queries          Read Queries
```

When a transaction modifies data on the primary database, the change is transmitted to replicas according to the replication configuration.

Replicas can then serve read requests or become primary databases during an appropriate failover procedure.

# 🗁 Why Database Replication Matters

A single database server creates a potential single point of failure.

If that server becomes unavailable, applications may lose database connectivity.

Replication distributes database copies across multiple instances.

This can improve system resilience.

Important benefits include:

**High availability**

Another database instance may become available when the primary fails.

**Read scalability**

Read requests can be distributed across replicas.

**Disaster recovery**

Replicas in separate locations may provide an additional recovery option.

**Geographic distribution**

Applications can access database copies closer to users.

**Maintenance flexibility**

A replica may help with certain maintenance operations, migrations, or failover procedures.

# 🗁 Replication Is Not Backup

Replication and backup solve different problems.

| Replication | Backup |
| --- | --- |
| Maintains additional database copies | Preserves recoverable historical copies |
| Often transfers changes continuously | Runs according to a backup policy |
| Supports availability and read scaling | Supports restoration and historical recovery |
| Can replicate accidental deletion | Can preserve data from before deletion |
| May depend on active database infrastructure | Can be stored independently |

For example, if an application accidentally deletes an important table, the deletion may replicate to every replica.

An independent backup can provide a recovery point from before the deletion.

A reliable database architecture usually needs both replication and backup.

# 🗁 Primary and Replica Architecture

The primary-replica architecture is one of the most common replication models.

**Primary**

The primary database is responsible for accepting write operations.

It usually generates a stream of changes that replicas consume.

**Replica**

A replica receives changes from the primary and applies them to its local database.

Depending on the database engine and configuration, replicas may support:

* Read-only queries.
* Reporting workloads.
* Analytics.
* Failover.
* Backup operations.

Example:

```text
                 Application
                      |
                      v
                Primary DB
                READ / WRITE
                      |
                 Change Stream
                      |
           +----------+----------+
           |                     |
           v                     v
       Replica A             Replica B
       READ ONLY             READ ONLY
```

This model is commonly called single-primary replication.

# 🗁 How Replication Works

Although implementations differ between database engines, a typical replication workflow contains several stages.

**Initial synchronization**

The replica receives an initial copy of the primary database or another suitable starting dataset.

**Change capture**

The primary records changes in a transaction log or replication stream.

**Change transmission**

The recorded changes are transferred to the replica.

**Change application**

The replica processes and applies the received changes.

**Replication monitoring**

The system monitors synchronization progress, failures, and replication lag.

General workflow:

```text
Primary Database
       |
       v
Record Database Changes
       |
       v
Transaction Log
       |
       v
Transmit Changes
       |
       v
Replica Receives Changes
       |
       v
Apply Changes
       |
       v
Replica Becomes Synchronized
```

# 🗁 Transaction Logs and Replication

Many database engines use transaction logs as the foundation of replication.

These logs record database modifications in a format suitable for recovery or replication.

Examples include:

| Database | Relevant mechanism |
| --- | --- |
| PostgreSQL | Write-Ahead Log (WAL) |
| MySQL | Binary Log |
| MongoDB | Oplog |
| Redis | Replication command stream |

The replication system reads or receives changes from these mechanisms and transfers them to replicas.

Transaction logs are important because they provide an ordered representation of database changes.

The exact replication protocol and guarantees depend on the database engine.

# 🗁 Replication Modes

Replication can be implemented using different synchronization strategies.

The most important modes are:

**Synchronous replication**

The primary waits for acknowledgement from one or more replicas according to the configured acknowledgement policy.

This can improve durability guarantees but may increase transaction latency and reduce availability during network problems.

**Asynchronous replication**

The primary does not wait for replicas to confirm every transaction before acknowledging the commit to the application.

This usually provides lower write latency but can result in data loss if the primary fails before changes reach a replica.

**Semi-synchronous replication**

A variation in which the primary waits for acknowledgement from at least one replica or for a configured timeout, depending on the database implementation.

This provides a compromise between latency and replication acknowledgement.

# 🗁 Replication Lag

Replication lag is the delay between a change being committed on the primary and becoming available on a replica.

Example:

```text
Primary:
    UPDATE accounts
    SET balance = 500
    WHERE id = 10;

Replica:
    Change received after 2 seconds
    Change applied after 3 seconds
```

The replica may temporarily return older data.

This is particularly important when applications distribute read operations across replicas.

Common causes include:

* Network latency.
* High write throughput.
* Slow replica storage.
* Insufficient replica CPU or memory.
* Large transactions.
* Long-running queries.
* Replication process bottlenecks.
* Network interruptions.

Replication lag should be monitored continuously in production systems.

# 🗁 Replication Consistency

Replication consistency describes how closely replicas reflect the primary database state.

Different replication configurations provide different consistency guarantees.

**Strong consistency**

Reads are guaranteed to observe a state that satisfies the system's defined consistency model.

Not every replication architecture provides strong consistency automatically.

**Eventual consistency**

Replicas may temporarily contain older data but are expected to converge when changes are successfully delivered and applied.

**Read-after-write consistency**

A client should observe its own successful writes when reading afterward.

Applications can implement this by reading from the primary or using database-specific consistency mechanisms.

**Causal consistency**

Related operations preserve their causal ordering under the supported consistency model.

Consistency guarantees must be understood at the database and application levels.

# 🗁 Replication Topologies

Replication topology describes how database instances are connected.

**Single-primary topology**

One primary distributes changes to multiple replicas.

```text
             Primary
                |
       +--------+--------+
       |        |        |
       v        v        v
      R1       R2       R3
```

Advantages:

* Simple write ownership.
* Easier conflict management.
* Commonly supported.
* Straightforward read scaling.

Limitations:

* Primary may become a bottleneck.
* Primary failure requires failover.
* Replica synchronization must be monitored.

**Chain replication**

Changes pass through intermediate replicas.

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

Advantages:

* Can reduce direct connection requirements to the primary.
* Useful in certain distributed storage designs.

Limitations:

* Additional replication hops.
* Potentially higher propagation delay.
* Intermediate failures may affect downstream replicas.

**Multi-primary topology**

Multiple database instances can accept writes.

```text
      Primary A <----> Primary B
           ^               ^
           |               |
           v               v
       Primary C <----> Primary D
```

Advantages:

* Distributed write capability.
* Geographic write placement.
* Potentially improved write availability.

Limitations:

* Write conflicts.
* Conflict resolution.
* Consistency complexity.
* More complicated operational management.

Multi-primary replication requires explicit conflict-management rules.

# 🗁 Replication in PostgreSQL

PostgreSQL primarily uses Write-Ahead Logging for physical replication.

A primary generates WAL records, and replicas receive and replay them.

Important PostgreSQL replication concepts include:

* WAL.
* Streaming replication.
* Physical replication slots.
* WAL archiving.
* Synchronous replication.
* Hot standby.
* Standby promotion.

Example primary configuration:

```conf
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
```

A replication role can be created:

```sql
CREATE ROLE replicator
WITH REPLICATION LOGIN PASSWORD 'strong-secret';
```

The primary must also allow the replica to connect through an appropriate `pg_hba.conf` rule.

Example:

```conf
host replication replicator 10.0.0.20/32 scram-sha-256
```

A standby can be initialized using `pg_basebackup`:

```bash
pg_basebackup \
  -h 10.0.0.10 \
  -U replicator \
  -D /var/lib/postgresql/data \
  -R \
  -P
```

The `-R` option writes standby connection configuration and creates the standby signal file for supported PostgreSQL versions.

PostgreSQL also supports logical replication, which publishes and subscribes to selected database changes.

# 🗁 Replication in MySQL

MySQL replication commonly uses binary logs.

The source server records changes in its binary log, and replica servers retrieve and apply those events.

Important concepts include:

* Binary logging.
* Source and replica roles.
* GTID.
* Replication channels.
* Relay logs.
* Semi-synchronous replication.
* Replication filters.

Example configuration:

```ini
[mysqld]
server_id = 1
log_bin = mysql-bin
binlog_format = ROW
```

A replica uses a distinct server ID and is configured to connect to the source.

Example:

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = '10.0.0.10',
    SOURCE_USER = 'replicator',
    SOURCE_PASSWORD = 'strong-secret',
    SOURCE_AUTO_POSITION = 1;

START REPLICA;
```

The example uses GTID-based automatic positioning when GTID replication is configured appropriately.

Monitor replication using:

```sql
SHOW REPLICA STATUS\G
```

# 🗁 Replication in MongoDB

MongoDB uses replica sets to maintain multiple copies of data.

A typical replica set includes:

* Primary member.
* Secondary members.
* Optional arbiter.

The primary accepts writes, while secondary members replicate operations through the oplog.

Example:

```text
             Primary
                |
         Oplog Replication
                |
        +-------+-------+
        |               |
        v               v
     Secondary       Secondary
```

If the primary becomes unavailable, an eligible secondary may be elected as the new primary.

MongoDB replica sets provide automated failover when the deployment has an appropriate configuration and voting majority.

# 🗁 Replication in Redis

Redis supports primary-replica replication.

A primary sends its dataset and subsequent changes to replicas.

Redis replication can use:

* Initial synchronization.
* Partial resynchronization.
* Replication IDs.
* Replication offsets.
* Full synchronization when partial resynchronization is unavailable.

Example:

```redis
REPLICAOF 10.0.0.10 6379
```

This configures the Redis instance to replicate from the specified primary.

Inspect replication state:

```redis
INFO replication
```

Redis replication is generally asynchronous and should not be treated as an independent backup.

# 🗁 Replication Monitoring

Monitoring is essential for reliable replication.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Replication lag | Measures synchronization delay |
| Replica connection status | Detects disconnected replicas |
| Log position difference | Measures replication progress |
| Apply throughput | Measures how quickly changes are applied |
| Network throughput | Identifies transfer bottlenecks |
| Replica disk latency | Detects storage bottlenecks |
| Replica CPU usage | Identifies processing limitations |
| Replication errors | Detects synchronization failures |
| Replication slot retention | Detects retained WAL accumulation |

Set alerts for excessive lag, disconnected replicas, stalled log application, and insufficient storage.

# 🗁 Common Replication Challenges

**Network interruption**

Replicas may stop receiving changes.

**Replication lag**

Replicas may return stale data.

**Primary failure**

A failover process may be required.

**Data inconsistency**

Incorrect configuration or unsupported operations may cause replicas to diverge.

**Storage exhaustion**

Retained transaction logs may consume available disk space.

**Split-brain**

Multiple instances may incorrectly accept writes as primary.

**Replication loops**

Some topologies may accidentally reapply changes or create circular dependencies.

**Conflict resolution**

Multi-primary systems need explicit rules for conflicting writes.

# 🗁 Replication Best Practices

* Monitor replication lag continuously.
* Use dedicated replication accounts.
* Encrypt replication connections.
* Restrict replication network access.
* Maintain independent backups.
* Test failover and recovery procedures.
* Understand synchronous and asynchronous guarantees.
* Configure log retention carefully.
* Avoid sending stale reads to workflows that require immediate consistency.
* Keep database versions and configurations compatible.
* Document replication topology and recovery procedures.
* Test behavior during network partitions and primary failures.

# 🗁 Practical Exercise

Design a replication architecture for an e-commerce application.

Requirements:

```text
Primary database:
    PostgreSQL

Read replicas:
    2

Write operations:
    Primary only

Read operations:
    Distributed where consistency permits

Availability:
    High

Backup:
    Independent daily backups
    Continuous WAL archiving
```

Answer the following:

* Which server accepts writes?
* How do replicas receive changes?
* How will replication lag be monitored?
* Which application queries must read from the primary?
* How will a failed primary be replaced?
* How will backups protect against accidental deletion?
* What happens if the primary and replicas lose network connectivity?

# 🗁 Knowledge Check

* What is database replication?
* What is the difference between a primary and a replica?
* Why do database engines use transaction logs for replication?
* What is synchronous replication?
* What is asynchronous replication?
* What causes replication lag?
* What is eventual consistency?
* Why is replication not a backup?
* What is a single-primary topology?
* What problems can occur in multi-primary replication?
* Which log mechanism does PostgreSQL use for physical replication?
* Which log mechanism does MySQL use for replication?
* What is the purpose of the MongoDB oplog?
* How can Redis replication status be inspected?
* Why is replication monitoring important?

# 🗁 Key Takeaways

* Replication maintains additional copies of database data.
* It improves availability, read scalability, and fault tolerance.
* Primary-replica is a common replication architecture.
* Transaction logs are fundamental to many replication implementations.
* Synchronous and asynchronous replication provide different tradeoffs.
* Replication lag can cause stale reads.
* Different database engines implement replication differently.
* Multi-primary replication introduces conflict-management complexity.
* Replication does not replace independent backups.
* Monitoring and failover testing are essential for production reliability.

# 🗁 Further Reading

* PostgreSQL Replication: <https://www.postgresql.org/docs/current/high-availability.html>
* PostgreSQL Streaming Replication: <https://www.postgresql.org/docs/current/warm-standby.html>
* MySQL Replication: <https://dev.mysql.com/doc/refman/8.4/en/replication.html>
* MongoDB Replica Sets: <https://www.mongodb.com/docs/manual/replication/>
* Redis Replication: <https://redis.io/docs/latest/operate/oss_and_stack/management/replication/>
