# Primary-Replica Architecture

Primary-replica architecture is a database replication model in which one database instance acts as the primary and one or more additional instances operate as replicas.

The primary is responsible for coordinating write operations, while replicas receive and apply changes from the primary.

This architecture is widely used in production systems to improve database availability, distribute read workloads, and provide additional recovery options.

Understanding primary-replica architecture is essential when designing scalable database systems.

# 🗁 What Is Primary-Replica Architecture?

Primary-replica architecture separates database responsibilities between multiple instances.

**Primary database**

The primary is the authoritative write instance.

It typically handles:

* INSERT operations.
* UPDATE operations.
* DELETE operations.
* Schema changes, subject to database-specific restrictions.
* Transaction coordination.
* Replication change generation.

**Replica database**

A replica maintains a copy of the primary database.

It typically handles:

* Read-only queries.
* Reporting workloads.
* Analytics.
* Backup-related operations where supported.
* Potential promotion during failover.

A simplified architecture:

```text
                  Application
                       |
                       v
                Primary Database
                 READ / WRITE
                       |
                 Replication
                       |
            +----------+----------+
            |                     |
            v                     v
       Replica A             Replica B
         READ                    READ
```

# 🗁 Why Use Primary-Replica Architecture?

A single database instance may become a bottleneck as application traffic increases.

Primary-replica architecture helps distribute some responsibilities across multiple servers.

Important benefits include:

**Read scalability**

Read requests can be distributed across replicas.

**High availability**

An eligible replica may become the new primary when the current primary fails.

**Disaster recovery**

Replicas can be maintained in separate failure domains or geographic regions.

**Workload isolation**

Reporting and analytics queries can run on replicas instead of competing directly with application transactions on the primary.

**Maintenance flexibility**

Replicas can support certain maintenance, migration, and infrastructure operations.

# 🗁 Primary Database Responsibilities

The primary database is the main write authority in a single-primary architecture.

For example:

```sql
INSERT INTO users (id, name, email)
VALUES (101, 'Alice', 'alice@example.com');
```

The primary:

1. Receives the SQL statement.
2. Validates the operation.
3. Executes the transaction.
4. Records the required changes.
5. Commits according to its configured durability policy.
6. Makes changes available to the replication mechanism.

The replication system then transfers the changes to replicas.

The primary is not necessarily responsible for every read request. Applications can route suitable reads to replicas.

# 🗁 Replica Database Responsibilities

A replica receives database changes and applies them locally.

Depending on the database engine and configuration, a replica may support:

* Read-only queries.
* Reporting.
* Analytics.
* Backup operations.
* Failover promotion.

A replica may be slightly behind the primary.

For example:

```text
Primary:
    Account balance = 500

Replica:
    Account balance = 450

Replication:
    Latest transaction has not been applied yet
```

The replica can return stale data until synchronization catches up.

# 🗁 Data Flow Between Primary and Replicas

Primary-replica replication usually follows a predictable process.

```text
Application
     |
     v
Primary Database
     |
     v
Transaction Commit
     |
     v
Transaction Log
     |
     v
Replication Transport
     |
     v
Replica Receives Changes
     |
     v
Replica Applies Changes
     |
     v
Updated Replica State
```

The primary generates the change stream, and replicas consume it.

Different database engines implement this mechanism differently.

| Database | Replication mechanism |
| --- | --- |
| PostgreSQL | WAL streaming and replay |
| MySQL | Binary-log transfer and application |
| MongoDB | Oplog replication |
| Redis | Replication stream and offsets |

# 🗁 Single-Primary Architecture

In a single-primary system, only one instance is authorized to act as the primary at a time.

All normal write operations are directed to that instance.

```text
                  Application
                       |
                       v
                  Primary A
                       |
             +---------+---------+
             |                   |
             v                   v
          Replica B           Replica C
```

Advantages:

* Clear write ownership.
* Simpler conflict management.
* Easier application routing.
* Common database support.
* Straightforward operational model.

Limitations:

* The primary can become a write bottleneck.
* Primary failure requires recovery or promotion.
* Replicas may contain stale data.
* Replication infrastructure adds operational complexity.

# 🗁 Primary-Replica vs Multi-Primary

| Feature | Primary-replica | Multi-primary |
| --- | --- | --- |
| Write authority | One primary | Multiple write-capable instances |
| Write routing | Centralized | Distributed |
| Conflict handling | Usually simpler | More complex |
| Read scaling | Supported through replicas | Depends on architecture |
| Write scaling | Primarily limited by primary | Can be distributed |
| Operational complexity | Generally lower | Generally higher |

Primary-replica is a practical starting point for many web applications.

Multi-primary architectures are useful in specific distributed systems but require careful conflict-resolution and consistency design.

# 🗁 Read and Write Routing

Applications must distinguish between read and write operations.

A common routing policy is:

| Operation | Destination |
| --- | --- |
| INSERT | Primary |
| UPDATE | Primary |
| DELETE | Primary |
| SELECT requiring current data | Primary |
| Reporting SELECT | Replica |
| Analytics SELECT | Replica |
| Administrative write | Primary, according to privileges |

This separation reduces unnecessary workload on the primary.

However, a SELECT statement is not automatically safe to send to a replica.

The application must consider data freshness and consistency requirements.

# 🗁 Read-After-Write Consistency

Read-after-write consistency means that a client can observe its own successful write when it reads afterward.

Consider this workflow:

```text
1. User updates profile
2. Primary commits the update
3. Application receives success
4. Application reads profile from Replica A
5. Replica A has not applied the update yet
6. Application receives old profile data
```

This can create confusing application behavior.

Possible solutions include:

**Read from the primary**

Route consistency-sensitive reads to the primary.

**Session-based routing**

Keep a user's reads on the primary for a defined period after a write.

**Wait for replication**

Use database-specific mechanisms to wait for a replica to reach an appropriate replication position.

**Consistency-aware routing**

Choose a replica only when it has reached a sufficiently recent state.

The appropriate solution depends on the database engine and application requirements.

# 🗁 Read Load Distribution

Multiple replicas can distribute read traffic.

Example:

```text
                    Application
                         |
                    Read Router
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Replica A   Replica B   Replica C
```

A router or application connection manager can distribute requests using:

* Round-robin.
* Least-connections.
* Weighted distribution.
* Latency-based routing.
* Region-aware routing.
* Application-specific rules.

A load balancer does not automatically understand database consistency.

It must be integrated with health checks and suitable routing policies.

# 🗁 Workload Isolation

Different database workloads can have different resource requirements.

For example:

```text
Primary:
    Application transactions
    INSERT / UPDATE / DELETE
    Critical reads

Replica A:
    Reporting queries
    Business dashboards

Replica B:
    Analytics queries
    Data extraction

Replica C:
    Backup-related workload
    Recovery testing, where appropriate
```

This reduces competition between workloads.

However, long-running queries on replicas can still consume CPU, memory, and storage resources. They may also interact with replication and recovery behavior.

# 🗁 Replication Lag in Primary-Replica Systems

Replication lag occurs when a replica has not yet applied all changes generated by the primary.

Example:

```text
Primary:
    Transaction committed at 10:00:00

Replica:
    Transaction applied at 10:00:04

Replication lag:
    Approximately 4 seconds
```

Lag may increase because of:

* Heavy write activity.
* Large transactions.
* Network congestion.
* Slow disk I/O.
* Insufficient replica resources.
* Long-running replica queries.
* Replication process delays.

A production system should monitor replication lag and define acceptable thresholds.

# 🗁 Handling Replica Lag

Applications should not assume that all replicas always contain the latest committed data.

Possible strategies include:

* Route critical reads to the primary.
* Avoid replica reads immediately after important writes.
* Use session consistency policies.
* Monitor replication positions.
* Temporarily exclude excessively delayed replicas.
* Use database-specific synchronization mechanisms.

A replica should not be considered healthy for every workload merely because its database process is running.

# 🗁 Primary Failure

A primary may fail because of hardware, software, storage, or network problems.

When the primary becomes unavailable, the system must determine whether an eligible replica can safely become the new primary.

A simplified process:

```text
Normal:
    Primary A
       |
       +---- Replica B
       |
       +---- Replica C

Failure:
    Primary A unavailable

Recovery:
    Select eligible replica
       |
       v
    Promote Replica B
       |
       v
    Redirect application writes
```

Failover can be automatic or manual.

It requires more than simply changing an application connection string.

Important considerations include:

* Failure detection.
* Replica eligibility.
* Replication lag.
* Data-loss tolerance.
* Primary fencing.
* Write routing.
* Connection handling.
* Rejoining the former primary.

These topics are covered in detail in the failover section.

# 🗁 Split-Brain Prevention

Split-brain occurs when multiple database instances independently believe they are the primary.

For example:

```text
Network Partition

Application Group A
        |
        v
    Primary A


Application Group B
        |
        v
    Primary B
```

Both instances may accept writes independently.

This can produce conflicting database histories.

Preventing split-brain requires reliable primary ownership and fencing mechanisms.

Depending on the system, these may include:

* Quorum-based decisions.
* Distributed consensus.
* Lease mechanisms.
* Watchdog mechanisms.
* Infrastructure-level fencing.
* Strict promotion procedures.

Never assume that a network connection failure automatically proves that the primary server has stopped accepting writes.

# 🗁 Rejoining a Former Primary

After a primary failure, the original server may eventually return.

It should not automatically resume accepting writes.

The former primary may contain transactions that conflict with the newly promoted primary's history.

A controlled rejoin process may require:

1. Verify the current primary.
2. Prevent the former primary from accepting writes.
3. Inspect its database state.
4. Reinitialize or synchronize it from the new primary when necessary.
5. Verify replication health.
6. Return it to the replica pool.

Some database systems provide tools to reconcile a former primary. Others require rebuilding it from a fresh base backup.

# 🗁 Primary-Replica Architecture in PostgreSQL

PostgreSQL supports physical streaming replication using WAL.

A typical architecture:

```text
                PostgreSQL Primary
                         |
                         v
                       WAL
                         |
                +--------+--------+
                |                 |
                v                 v
           PostgreSQL         PostgreSQL
            Standby A          Standby B
```

The primary generates WAL records, and standbys receive and replay them.

**Check connected replicas**

Run on the primary:

```sql
SELECT
    application_name,
    client_addr,
    state,
    sync_state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn
FROM pg_stat_replication;
```

Important columns:

* `application_name`: standby connection name.
* `client_addr`: replica client address.
* `state`: replication connection state.
* `sync_state`: configured synchronization status.
* `sent_lsn`: latest WAL position sent.
* `write_lsn`: latest WAL position written by the standby.
* `flush_lsn`: latest WAL position flushed to durable storage.
* `replay_lsn`: latest WAL position replayed.

**Check standby status**

Run on the standby:

```sql
SELECT
    pg_is_in_recovery(),
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn();
```

`pg_is_in_recovery()` returns `true` while the instance is operating as a standby in recovery mode.

# 🗁 Primary-Replica Architecture in MySQL

MySQL uses binary logs to replicate changes from a source to replicas.

A typical architecture:

```text
              MySQL Source
                   |
                   v
                Binlog
                   |
           +-------+-------+
           |               |
           v               v
       Replica A       Replica B
```

Modern MySQL documentation uses the terms source and replica.

**Inspect replication status**

Run on a replica:

```sql
SHOW REPLICA STATUS\G
```

Important fields include:

* `Source_Host`
* `Replica_IO_Running`
* `Replica_SQL_Running`
* `Seconds_Behind_Source`
* `Retrieved_Gtid_Set`
* `Executed_Gtid_Set`
* `Last_IO_Error`
* `Last_SQL_Error`

`Seconds_Behind_Source` is an operational estimate and should not be treated as a perfect measurement of end-to-end data freshness.

# 🗁 Primary-Replica Architecture in MongoDB

MongoDB replica sets use a primary member and secondary members.

The primary accepts writes, and secondaries replicate operations through the oplog.

```text
                 MongoDB Primary
                        |
                      Oplog
                        |
              +---------+---------+
              |                   |
              v                   v
          Secondary A         Secondary B
```

Applications connect using a replica-set-aware connection string.

Example:

```text
mongodb://db1:27017,db2:27017,db3:27017/shop?replicaSet=rs0
```

MongoDB drivers can discover the current primary and route operations according to read preference and write concern settings.

A secondary is not automatically guaranteed to contain the latest committed data.

# 🗁 Primary-Replica Architecture in Redis

Redis supports primary-replica replication.

The primary handles writes, and replicas receive the dataset and subsequent changes.

Example:

```text
              Redis Primary
                    |
           +--------+--------+
           |                 |
           v                 v
       Redis Replica A   Redis Replica B
```

Inspect replication status:

```redis
INFO replication
```

Configure a replica:

```redis
REPLICAOF 10.0.0.10 6379
```

Redis replication is generally asynchronous. Read operations against replicas may return stale values.

# 🗁 Application-Level Architecture

Applications should avoid hardcoding individual database server addresses throughout the codebase.

A better design centralizes database routing.

Example Node.js structure:

```text
src/
├── config/
│   └── database.js
├── database/
│   ├── primary.js
│   ├── replica.js
│   └── router.js
├── repositories/
│   ├── user.repository.js
│   └── order.repository.js
└── services/
    ├── user.service.js
    └── order.service.js
```

Example routing module:

```javascript
import { primaryPool } from "./primary.js";
import { replicaPool } from "./replica.js";

export const database = {
  primary: primaryPool,
  replica: replicaPool,

  read({ requireFresh = false } = {}) {
    return requireFresh
      ? primaryPool
      : replicaPool;
  },

  write() {
    return primaryPool;
  }
};
```

Usage:

```javascript
const db = database.read({
  requireFresh: true
});

const result = await db.query(
  "SELECT * FROM users WHERE id = $1",
  [101]
);
```

For writes:

```javascript
await database.write().query(
  "UPDATE users SET name = $1 WHERE id = $2",
  ["Alice", 101]
);
```

This is a simplified architectural example. A production implementation also needs connection lifecycle management, transaction affinity, health checks, retry policies, and replica-lag-aware routing.

# 🗁 Connection Pooling Considerations

Primary and replica databases should generally have appropriately managed connection pools.

Consider:

* Maximum connections on the primary.
* Maximum connections on each replica.
* Pool size per application instance.
* Query timeouts.
* Connection health checks.
* Failover reconnection.
* Transaction routing.
* Connection draining.

An application with ten instances and a pool of 100 connections per database may create a large number of connections.

Calculate total connection demand across all application instances.

# 🗁 Security and Permissions

A primary-replica architecture should follow least-privilege principles.

Recommended controls:

* Dedicated replication accounts.
* Read-only application credentials for read replicas.
* Separate write credentials for the primary.
* Encrypted replication traffic.
* Network access restrictions.
* Credential rotation.
* Auditing and monitoring.

For PostgreSQL, a read-only application role can be granted appropriate privileges and configured with transaction-level read-only behavior where required.

For MySQL, read-only controls and grants should be configured according to the server's role and application needs.

A read replica should not be assumed secure merely because the application intends to use it only for SELECT queries.

# 🗁 Common Design Mistakes

**Sending every read to a replica**

This can cause stale data to appear in user-facing workflows.

**Treating a replica as a backup**

Replicas can inherit accidental changes and logical corruption.

**Ignoring replication lag**

A running replica may still be too far behind for important queries.

**Allowing uncontrolled promotion**

Multiple servers may become writable during a network partition.

**Using one connection pool for every role**

This can accidentally route writes to an inappropriate destination.

**Failing to test primary recovery**

A recovered primary may contain an incompatible database history.

**Ignoring replica resource limits**

Reporting queries can overwhelm replicas and delay replication.

**Assuming failover is automatic**

Replication does not itself provide a complete failover orchestration system.

# 🗁 Practical Exercise

Design a primary-replica system for an online shopping application.

Requirements:

```text
Database:
    PostgreSQL

Primary:
    1 server

Replicas:
    2 servers

Application workload:
    70% reads
    30% writes

Availability:
    High

Consistency:
    Read-after-write required for order creation

Backup:
    Independent backup infrastructure
```

Complete these tasks:

* Draw the primary-replica topology.
* Identify which operations must use the primary.
* Identify which queries can use replicas.
* Explain how you will distribute read traffic.
* Define an acceptable replication-lag threshold.
* Describe how the application handles replica disconnection.
* Explain how the primary is replaced after failure.
* Describe how the former primary rejoins the system.
* Explain how independent backups protect the application.

# 🗁 Knowledge Check

* What is primary-replica architecture?
* What responsibilities belong to the primary?
* What responsibilities belong to replicas?
* Why is single-primary replication easier to manage than multi-primary replication?
* How can replicas improve read scalability?
* What is read-after-write consistency?
* Why can a replica return stale data?
* What causes replication lag?
* How should an application route consistency-sensitive reads?
* What is split-brain?
* Why must a former primary be carefully rejoined?
* Which PostgreSQL view provides information about connected replicas?
* Which MySQL command displays replica status?
* How do MongoDB drivers discover the current primary?
* Why are connection pools important in a primary-replica system?

# 🗁 Key Takeaways

* Primary-replica architecture separates write ownership from replica responsibilities.
* A single primary provides a clear write authority.
* Replicas can distribute read traffic and support availability.
* Replication lag can produce stale reads.
* Applications must implement consistency-aware routing.
* Failover requires safe primary selection and write ownership.
* A former primary must be reconciled before rejoining.
* PostgreSQL, MySQL, MongoDB, and Redis implement primary-replica behavior differently.
* Connection pooling and health checks are important operational components.
* Replication must be combined with independent backup and recovery procedures.

# 🗁 Further Reading

* PostgreSQL Warm Standby and Streaming Replication: <https://www.postgresql.org/docs/current/warm-standby.html>
* PostgreSQL Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* MySQL Source and Replica Replication: <https://dev.mysql.com/doc/refman/8.4/en/replication.html>
* MongoDB Replica Sets: <https://www.mongodb.com/docs/manual/replication/>
* Redis Replication: <https://redis.io/docs/latest/operate/oss_and_stack/management/replication/>
