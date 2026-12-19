# Asynchronous Replication

Asynchronous replication is a database replication method in which the primary sends changes to one or more replicas without waiting for those replicas to acknowledge every transaction before responding to the application.

The primary can complete a transaction locally and return a successful commit response while replication continues in the background.

This approach reduces write latency and allows the primary to operate independently of temporary replica delays.

However, a primary failure can result in the loss of recently acknowledged transactions if those changes have not reached the replica selected for recovery.

# 🗁 What Is Asynchronous Replication?

In asynchronous replication, the primary database processes writes and sends corresponding changes to replicas.

The primary does not wait for replica acknowledgement before confirming the transaction to the application.

A simplified workflow:

```text
          Application
               |
               v
         Primary Database
               |
          Execute Write
               |
               v
          Commit Locally
               |
               +------------------+
               |                  |
               v                  v
        Return Success       Send Changes
               |                  |
               v                  v
          Application          Replica
                                  |
                                  v
                           Apply Changes
```

The application receives a successful response without waiting for the replica to finish receiving or applying the changes.

# 🗁 How Asynchronous Replication Works

Consider an application creating an order:

```sql
INSERT INTO orders (
    customer_id,
    total_amount,
    status
)
VALUES (
    1001,
    250.00,
    'pending'
);
```

A simplified execution sequence:

```text
Application          Primary             Replica
    |                   |                   |
    |--- INSERT ------->|                   |
    |                   |                   |
    |                   |--- Commit --------|
    |                   |                   |
    |<-- Success -------|                   |
    |                   |                   |
    |                   |--- Send WAL ----->|
    |                   |                   |
    |                   |                   |
    |                   |             Receive WAL
    |                   |                   |
    |                   |             Apply Changes
    |                   |                   |
```

The primary does not need to wait for the replica before returning success.

The replication process continues independently.

# 🗁 Why Asynchronous Replication Is Used

Asynchronous replication is useful when write performance and availability are more important than waiting for remote acknowledgement.

Common use cases include:

* Read scaling.
* Reporting databases.
* Analytics workloads.
* Geographic data distribution.
* Disaster recovery replicas.
* High-throughput applications.
* Systems that can tolerate a defined amount of replication lag.

It is especially useful when replicas are located far away from the primary.

# 🗁 Asynchronous Replication Architecture

A typical architecture contains one primary and multiple replicas.

```text
                   Application
                        |
                        v
                  Primary Database
                        |
              Asynchronous Replication
                        |
             +----------+----------+
             |          |          |
             v          v          v
          Replica 1  Replica 2  Replica 3
             |          |          |
             v          v          v
          Reports    Analytics   Read Queries
```

The primary handles writes while replicas receive and apply changes independently.

Depending on the database engine and architecture, replication may use:

* Transaction logs.
* Write-ahead logs.
* Binary logs.
* Change streams.
* Replication streams.
* Database-specific replication protocols.

# 🗁 Replication Lag

Replication lag is the delay between a change being committed on the primary and becoming available on a replica.

For example:

```text
Primary:
    Order created at 10:00:00

Replica:
    Order becomes visible at 10:00:03

Replication lag:
    Approximately 3 seconds
```

During this interval, the replica may return outdated data.

Replication lag is a normal possibility in asynchronous systems.

It can increase because of:

* High write volume.
* Slow network connections.
* Replica CPU limitations.
* Slow storage.
* Large transactions.
* Long-running queries.
* Replica maintenance.
* Resource contention.
* Replication process interruptions.

# 🗁 Replication Lag and Data Visibility

Consider this sequence:

```text
1. Application inserts an order.
2. Primary commits the transaction.
3. Application receives success.
4. Application immediately reads from a replica.
5. Replica has not applied the transaction.
6. The query returns no order.
```

This is an example of a read-after-write consistency problem.

The write succeeded, but the replica has not caught up.

# 🗁 Replication Lag and Read-After-Write Consistency

Applications should consider replication lag when routing reads.

A common solution is to route important reads to the primary immediately after a write.

Example:

```javascript
async function createOrder(order) {
    const result = await primaryDb.query(
        `
        INSERT INTO orders (customer_id, total_amount)
        VALUES ($1, $2)
        RETURNING *
        `,
        [order.customerId, order.totalAmount]
    );

    return result.rows[0];
}

async function getOrder(orderId, recentlyWritten = false) {
    const database = recentlyWritten
        ? primaryDb
        : replicaDb;

    const result = await database.query(
        `
        SELECT *
        FROM orders
        WHERE id = $1
        `,
        [orderId]
    );

    return result.rows[0];
}
```

This provides a simple consistency strategy:

* Route ordinary reads to replicas.
* Route read-after-write operations to the primary.
* Use replicas for workloads that can tolerate stale results.

More advanced systems can track replication positions and wait until a replica has replayed a required transaction position.

# 🗁 Advantages of Asynchronous Replication

**Lower write latency**

The primary does not wait for remote acknowledgement.

**Better geographic distribution**

Replicas can be located in distant regions without adding their full network round-trip time to every commit.

**Read scaling**

Applications can distribute suitable read workloads across replicas.

**Independent replica performance**

A slow replica does not necessarily block primary commits.

**Operational flexibility**

Replicas can support reporting, analytics, backups, and disaster recovery.

**Improved write availability**

Temporary replica failures generally do not prevent the primary from accepting writes.

# 🗁 Disadvantages of Asynchronous Replication

**Possible data loss during failover**

Recently acknowledged transactions may not exist on the replica selected for promotion.

**Stale reads**

Replicas may return outdated information.

**Replication lag management**

Operators must monitor replication health and delay.

**Failover complexity**

Promotion requires evaluating replica freshness and possible data divergence.

**Inconsistent application behavior**

Different replicas may expose different database states temporarily.

# 🗁 Asynchronous Replication and Data Loss

Consider the following timeline:

```text
10:00:00  Transaction committed on primary
10:00:01  Application receives success
10:00:02  Primary crashes
10:00:03  Replica has not received the transaction
10:00:05  Replica is promoted
```

The transaction may be missing from the promoted replica.

This is the main durability tradeoff of asynchronous replication.

The amount of potentially lost data depends on:

* Replication delay.
* Failure timing.
* Replica selection.
* Whether changes reached durable storage.
* Recovery procedures.
* Whether the old primary can be safely reconciled.

# 🗁 Replication Lag vs Data Loss

Replication lag and data loss are related but different concepts.

| Concept | Meaning |
| --- | --- |
| Replication lag | Delay in delivering or applying changes |
| Data loss | Previously committed data is absent from the recovered database |
| RPO | Maximum acceptable period of data loss |
| RTO | Maximum acceptable recovery duration |

A replica can have high lag without any data being permanently lost if the primary remains healthy and replication catches up.

Data loss becomes a concern when a failure prevents the missing changes from being recovered.

# 🗁 Monitoring Replication Lag

Replication lag should be monitored continuously.

Useful metrics include:

* WAL or binary log positions.
* Bytes behind the primary.
* Time since the last received transaction.
* Time since the last applied transaction.
* Replication connection status.
* Replica I/O throughput.
* Replica SQL or apply throughput.
* Network throughput and latency.

Monitoring should distinguish between transmission delay and apply delay.

A replica can receive changes quickly but apply them slowly.

# 🗁 PostgreSQL Asynchronous Replication

PostgreSQL supports asynchronous streaming replication.

The primary sends WAL records to standby servers.

By default, streaming replication does not require synchronous standby acknowledgement before completing commits.

**Example configuration**

Primary:

```conf
wal_level = replica
max_wal_senders = 10
```

Standby:

```conf
primary_conninfo = 'host=db-primary port=5432 user=replicator password=secret'
```

A replication slot can help prevent required WAL from being removed before a standby consumes it.

Example:

```sql
SELECT *
FROM pg_create_physical_replication_slot('standby_slot');
```

A standby can use:

```conf
primary_slot_name = 'standby_slot'
```

Replication slots must be monitored because an inactive slot can retain substantial WAL and consume disk space.

**Inspect replication state on the primary**

```sql
SELECT
    application_name,
    state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn,
    sync_state
FROM pg_stat_replication;
```

Important positions:

* `sent_lsn`: last WAL position sent to the standby.
* `write_lsn`: last WAL position written by the standby.
* `flush_lsn`: last WAL position flushed by the standby.
* `replay_lsn`: last WAL position replayed by the standby.

**Estimate replay delay**

```sql
SELECT
    application_name,
    state,
    pg_size_pretty(
        pg_wal_lsn_diff(sent_lsn, replay_lsn)::bigint
    ) AS approximate_wal_behind
FROM pg_stat_replication;
```

This measures an approximate WAL-position difference, not a direct measurement of elapsed time.

**Inspect standby replay information**

On the standby:

```sql
SELECT
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn(),
    pg_last_xact_replay_timestamp();
```

The last replay timestamp can help estimate replay delay when the primary is generating transactions.

It can be misleading during idle periods because no recent transaction may have been available to replay.

# 🗁 MySQL Asynchronous Replication

MySQL supports asynchronous source-replica replication using binary logs.

The source records changes in its binary log.

Replicas retrieve the events and apply them locally.

```text
MySQL Source
     |
     v
Binary Log
     |
     v
Replication Connection
     |
     v
Relay Log
     |
     v
Replica Applier
     |
     v
Replica Database
```

A simplified configuration example:

Source:

```ini
[mysqld]
server-id = 1
log-bin = mysql-bin
```

Replica:

```ini
[mysqld]
server-id = 2
relay-log = relay-bin
```

Replication is configured using the appropriate source connection and binary log coordinates or GTID-based configuration.

Example using GTID auto-positioning:

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST = '192.168.1.10',
    SOURCE_USER = 'replicator',
    SOURCE_PASSWORD = 'secret',
    SOURCE_AUTO_POSITION = 1;

START REPLICA;
```

Inspect replication status:

```sql
SHOW REPLICA STATUS\G
```

Important fields include:

* `Replica_IO_Running`
* `Replica_SQL_Running`
* `Seconds_Behind_Source`
* `Retrieved_Gtid_Set`
* `Executed_Gtid_Set`
* `Last_IO_Error`
* `Last_SQL_Error`

`Seconds_Behind_Source` is an imperfect lag indicator. It can be `NULL`, can be affected by idle periods, and does not always describe the actual end-to-end freshness of the replica.

# 🗁 MongoDB Asynchronous Replication

MongoDB replica sets replicate operations through the oplog.

The primary records operations, and secondary members replicate and apply them.

```text
MongoDB Primary
       |
       v
      Oplog
       |
       v
  Secondary Members
       |
       v
  Apply Operations
```

A secondary can lag behind the primary.

Inspect replica-set status:

```javascript
rs.status();
```

Inspect replication information:

```javascript
rs.printSecondaryReplicationInfo();
```

The output helps identify replication delay between the primary and secondaries.

MongoDB read preferences determine which members can serve reads.

For example:

```javascript
db.orders.find().readPref("secondary");
```

Reading from secondaries can expose stale data.

Applications should select read preference and write concern according to their consistency requirements.

# 🗁 Redis Asynchronous Replication

Redis replication is generally asynchronous.

A primary sends its replication stream to replicas.

Replicas process the incoming stream and maintain a copy of the primary's dataset.

```text
Redis Primary
      |
      v
Replication Stream
      |
      +----------+
      |          |
      v          v
 Replica 1    Replica 2
```

Inspect replication information:

```redis
INFO replication
```

Important fields include:

* `role`
* `connected_slaves` or version-appropriate replica information
* `master_repl_offset`
* Replica replication offsets
* Link status
* Replication backlog information

The replication offset helps compare replication progress.

Redis replication can also use partial resynchronization when the replication backlog contains the missing stream.

If partial resynchronization is impossible, a full synchronization may be required.

# 🗁 Replication Backlog and Resynchronization

Some database systems retain a limited history of replication changes to support replicas that temporarily disconnect.

For example, Redis uses a replication backlog.

```text
Primary Replication Backlog
          |
          v
    Recent Write History
          |
          v
Replica Reconnects
          |
          v
Partial Resynchronization
```

If the required changes are still available, the replica may resume from its previous replication position.

If not, it may need a full synchronization.

Other database systems use different mechanisms, such as retained WAL segments, replication slots, binary log retention, or oplog history.

# 🗁 Replication Lag Control Strategies

Replication lag should be managed through monitoring, capacity planning, and workload design.

Useful strategies include:

**Improve network performance**

Use reliable connections with sufficient bandwidth.

**Improve replica hardware**

Provide adequate CPU, memory, and storage performance.

**Control write volume**

Avoid unnecessary high-volume writes and oversized transactions.

**Optimize replica queries**

Long-running queries can interfere with replication apply behavior in some database architectures.

**Monitor log retention**

Ensure required transaction logs remain available long enough for replicas to recover.

**Distribute read workloads carefully**

Avoid overwhelming a single replica.

**Alert on abnormal lag**

Define operational thresholds based on application requirements.

# 🗁 Asynchronous Replication and Read Scaling

Asynchronous replication is commonly used to distribute read workloads.

Example:

```text
              Application
                   |
          +--------+--------+
          |                 |
          v                 v
       Writes             Reads
          |                 |
          v                 v
       Primary          Read Router
                            |
                 +----------+----------+
                 |          |          |
                 v          v          v
              Replica A  Replica B  Replica C
```

This can improve read throughput.

However, not every query should be routed to replicas.

Examples of queries that may require primary reads:

* Immediately checking a newly created order.
* Reading updated account balances.
* Confirming a recently changed permission.
* Checking the result of a critical update.
* Reading data involved in a dependent transaction workflow.

# 🗁 Asynchronous Replication and Failover

Failover promotes a replica to become the new primary.

In asynchronous replication, replicas may not contain identical transaction histories.

A failover process should evaluate:

* Replica health.
* Replication position.
* Transaction history.
* Available recovery logs.
* Whether the old primary is still active.
* Whether the old primary can be fenced.
* Whether promotion could cause split-brain.

Example:

```text
Before Failure:

Primary
   |
   +------ Replica A
   |
   +------ Replica B


After Primary Failure:

Replica A
   |
   v
Promoted Primary

Replica B
   |
   v
Reconfigured Replica
```

The promoted replica may be behind the failed primary.

A robust failover system should select the most appropriate eligible replica and safely isolate the former primary.

# 🗁 Asynchronous Replication and Split-Brain

Split-brain occurs when multiple database nodes independently accept writes as primary.

This can create divergent transaction histories.

```text
             Network Partition
                    |
          +---------+---------+
          |                   |
          v                   v
       Primary A           Primary B
          |                   |
          v                   v
       Writes A            Writes B
```

Asynchronous replication alone does not prevent split-brain.

Use appropriate mechanisms such as:

* Leader election.
* Quorum-based coordination.
* Fencing.
* Reliable primary discovery.
* Controlled promotion.
* Connection routing.
* Former-primary rejoining procedures.

The exact mechanism depends on the database architecture.

# 🗁 When to Use Asynchronous Replication

Asynchronous replication is suitable when:

* Write latency must remain low.
* Applications can tolerate some replication delay.
* Replicas are geographically distributed.
* Read workloads need horizontal distribution.
* Reporting queries should not burden the primary.
* Disaster recovery requires a remote copy.
* The organization has a defined RPO that permits asynchronous recovery.

# 🗁 When Asynchronous Replication May Not Be Suitable

It may be unsuitable when the system requires:

* Very strict durability for every acknowledged transaction.
* Immediate visibility of writes on every replica.
* Strong consistency for all reads.
* A failover policy that cannot tolerate missing recent transactions.
* Strictly coordinated writes across multiple independent database nodes.

In these cases, evaluate synchronous replication, consensus-based systems, or application-level consistency mechanisms.

# 🗁 Synchronous vs Asynchronous Architecture Decision

A practical system can combine both approaches.

```text
                    Primary
                       |
              +--------+--------+
              |                 |
              v                 v
       Synchronous         Asynchronous
         Standby              Replica
              |                 |
              v                 v
       Local Recovery       Remote DR
```

For example:

* A local synchronous standby provides stronger protection against certain primary failures.
* A remote asynchronous replica provides geographic disaster recovery.
* Read replicas distribute reporting and application queries.

This architecture balances durability, latency, availability, and geographic resilience.

# 🗁 Practical Exercise

Design an asynchronous replication architecture for an e-commerce platform.

Requirements:

```text
Primary:
    PostgreSQL

Replicas:
    2 read replicas
    1 remote disaster recovery replica

Application workloads:
    Order creation
    Product browsing
    Reporting
    Analytics

Consistency:
    Read-after-write for orders
    Eventual consistency for product browsing
```

Complete these tasks:

* Configure streaming replication.
* Set up replication monitoring.
* Define read-routing rules.
* Route order confirmation reads to the primary.
* Route reporting queries to replicas.
* Measure replication lag.
* Test replica disconnection and recovery.
* Simulate primary failure.
* Document possible transaction loss during failover.
* Define a recovery strategy for the former primary.

# 🗁 Knowledge Check

* What is asynchronous replication?
* Why does the primary not wait for replica acknowledgement?
* What is replication lag?
* How can replication lag affect application behavior?
* What is read-after-write consistency?
* Why can asynchronous replication lose recently acknowledged transactions during failover?
* What is the difference between replication lag and data loss?
* What is RPO?
* What is RTO?
* How does PostgreSQL stream WAL to standby servers?
* What is the role of MySQL binary logs?
* How does MongoDB replicate operations through its oplog?
* How can Redis replicas resume replication after temporary disconnection?
* Why is replication backlog or log retention important?
* How can an application handle stale replica reads?
* Why does asynchronous replication not prevent split-brain?

# 🗁 Key Takeaways

* Asynchronous replication does not require replica acknowledgement before the primary confirms a commit.
* It generally provides lower write latency than synchronous replication.
* Replication happens in the background.
* Replicas can temporarily contain stale data.
* Replication lag must be monitored.
* A primary failure can result in the loss of transactions not preserved by the promoted replica.
* Read-after-write consistency may require primary reads or replication-position tracking.
* PostgreSQL uses WAL, MySQL uses binary logs, MongoDB uses the oplog, and Redis uses a replication stream.
* Replication log retention is important for replica recovery.
* Failover requires careful replica selection and split-brain prevention.
* Asynchronous replication is useful for read scaling and geographic disaster recovery.
* A hybrid architecture can combine synchronous and asynchronous replication.

# 🗁 Further Reading

* PostgreSQL Warm Standby and Streaming Replication: <https://www.postgresql.org/docs/current/warm-standby.html>
* PostgreSQL Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* MySQL Replication: <https://dev.mysql.com/doc/refman/8.4/en/replication.html>
* MongoDB Replication: <https://www.mongodb.com/docs/manual/replication/>
* Redis Replication: <https://redis.io/docs/latest/operate/oss_and_stack/management/replication/>
