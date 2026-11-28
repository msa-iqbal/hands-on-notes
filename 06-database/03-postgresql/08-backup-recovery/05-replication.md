# PostgreSQL Replication

PostgreSQL replication is the process of maintaining copies of a database cluster across multiple PostgreSQL servers.

Replication allows one PostgreSQL server to send database changes to other PostgreSQL servers so that they can maintain synchronized copies of the database.

Replication is commonly used for:

* High availability.
* Disaster recovery.
* Read scaling.
* Geographic distribution.
* Reporting workloads.
* Reducing downtime during maintenance.
* Maintaining standby database servers.

PostgreSQL supports several replication approaches, including physical streaming replication and logical replication.

This document focuses primarily on physical streaming replication, which is commonly used to maintain standby servers.

# 🗁 Understanding Replication

In a typical PostgreSQL replication architecture, one server acts as the primary and another acts as a standby.

The primary server handles database writes and generates WAL records.

The standby receives and replays those WAL records to maintain a copy of the primary database.

```text
             Application
                  |
                  v
          Primary PostgreSQL
                  |
                  | WAL Records
                  v
          Streaming Replication
                  |
                  v
          Standby PostgreSQL
                  |
                  v
           Replicated Database
```

The primary and standby maintain separate PostgreSQL server processes and data directories.

In physical replication, the standby replays WAL records to reproduce the primary's physical database changes.

# 🗁 Primary Server

The primary server is the PostgreSQL instance that accepts normal read and write operations.

Responsibilities include:

* Processing application queries.
* Managing transactions.
* Generating WAL records.
* Sending WAL to connected standby servers.
* Managing replication connections.
* Monitoring replication activity.

A primary can serve multiple standby servers, subject to available resources and configuration limits.

# 🗁 Standby Server

A standby server maintains a copy of the primary database by receiving and replaying WAL records.

A standby can operate in different modes:

| Standby Mode | Description |
| --- | --- |
| Warm standby | Receives and replays WAL but does not serve normal read queries |
| Hot standby | Receives and replays WAL while allowing read-only queries |

A hot standby is useful for reporting and read-heavy workloads.

Standby servers cannot normally accept application writes while operating as standbys.

A standby can be promoted to become a primary when the existing primary is unavailable or when a planned switchover is performed.

# 🗁 Physical Streaming Replication Architecture

Physical streaming replication uses WAL records to synchronize database clusters.

Important components include:

| Component | Responsibility |
| --- | --- |
| WAL sender | Sends WAL from the primary |
| WAL receiver | Receives WAL on the standby |
| WAL writer | Writes WAL locally |
| Startup process | Replays WAL during recovery |
| Replication slot | Tracks WAL required by a standby |
| `pg_stat_replication` | Displays connected standby information |
| `pg_stat_wal_receiver` | Displays WAL receiver information |

The replication process follows this sequence:

```text
Primary Server
      |
      v
Transaction Committed
      |
      v
WAL Generated
      |
      v
WAL Sender
      |
      v
Network Connection
      |
      v
WAL Receiver
      |
      v
Standby WAL Storage
      |
      v
WAL Replay
      |
      v
Standby Database Updated
```

Physical replication operates at the database cluster level rather than replicating individual SQL statements or selected tables.

# 🗁 Streaming Replication

Streaming replication continuously sends WAL records from the primary to connected standby servers.

It avoids waiting for a complete WAL segment to be archived before transmitting its contents.

The standby connects to the primary through a replication connection and receives WAL as it becomes available.

Streaming replication is generally preferred for maintaining standby servers with relatively low replication delay.

# 🗁 Asynchronous Replication

Asynchronous replication allows the primary to commit transactions without waiting for standby servers to confirm that the corresponding WAL has been received or replayed.

Example:

```text
Application
     |
     v
Primary Transaction
     |
     v
Primary Commit
     |
     v
Response to Application
     |
     v
Standby Receives WAL
     |
     v
Standby Replays WAL
```

Advantages:

* Lower commit latency.
* Less dependence on standby availability.
* Suitable for geographically distant replicas.
* Primary writes can continue even when a standby is temporarily unavailable.

Disadvantages:

* A primary failure can result in the loss of transactions that were committed on the primary but not received by the promoted standby.
* Standby data may lag behind the primary.
* Applications reading from replicas may observe stale data.

Asynchronous replication is commonly used for read replicas and disaster recovery systems where low write latency is important.

# 🗁 Synchronous Replication

Synchronous replication allows the primary to wait for acknowledgment from configured standby servers before reporting transaction completion.

Configure synchronous replication using:

```conf
synchronous_standby_names = 'FIRST 1 (standby1)'
```

This configuration selects one synchronous standby from the specified standby list.

The primary's `synchronous_commit` setting determines what acknowledgment is required before a transaction is reported as committed.

Example:

```conf
synchronous_commit = on
```

With the usual synchronous replication configuration, the primary waits for the synchronous standby to confirm that the relevant WAL has been flushed to durable storage.

Other settings include:

| Setting | Behavior |
| --- | --- |
| `off` | Does not wait for local WAL flush before reporting commit |
| `local` | Waits for local WAL flush but not synchronous standby acknowledgment |
| `remote_write` | Waits for the synchronous standby to write WAL to its operating-system filesystem |
| `on` | Waits for local flush and synchronous standby WAL flush |
| `remote_apply` | Waits until the synchronous standby has replayed the transaction |

Synchronous replication provides stronger durability guarantees than asynchronous replication, depending on the selected acknowledgment level and infrastructure.

Advantages:

* Reduces the risk of losing acknowledged transactions during failover.
* Provides stronger synchronization between primary and standby.
* Useful for systems requiring strict durability guarantees.

Disadvantages:

* Increases transaction commit latency.
* Network delays affect write performance.
* Standby availability can affect transaction availability.
* Incorrect synchronous configuration can block writes when required standbys are unavailable.

Synchronous replication does not automatically provide a complete high-availability solution. Failover coordination and split-brain prevention are still required.

# 🗁 Asynchronous vs Synchronous Replication

| Feature | Asynchronous | Synchronous |
| --- | --- | --- |
| Commit waiting | No standby acknowledgment required | Waits for configured acknowledgment |
| Write latency | Usually lower | Usually higher |
| Data loss risk | Higher during failover | Lower, depending on acknowledgment level |
| Standby availability dependency | Lower | Potentially higher |
| Network impact | Less direct impact on commit | Direct impact on commit |
| Common use | Read replicas and DR | Stronger durability requirements |

The correct choice depends on the application's recovery objectives and availability requirements.

# 🗁 Configure the Primary Server

Physical streaming replication requires suitable WAL and replication configuration.

Example primary configuration:

```conf
listen_addresses = '*'

wal_level = replica

max_wal_senders = 10

max_replication_slots = 10

wal_keep_size = 512MB

hot_standby = on
```

Explanation:

| Setting | Purpose |
| --- | --- |
| `listen_addresses` | Controls which network interfaces accept connections |
| `wal_level` | Determines the amount of information written to WAL |
| `max_wal_senders` | Maximum concurrent WAL sender processes |
| `max_replication_slots` | Maximum replication slots |
| `wal_keep_size` | Minimum amount of recent WAL retained for standby use |
| `hot_standby` | Allows read-only queries during standby recovery |

Some settings require a PostgreSQL restart.

Check the PostgreSQL documentation for the exact configuration context and behavior of the version being deployed.

# 🗁 Create a Replication User

Create a dedicated replication role on the primary.

```sql
CREATE ROLE replicator
WITH
    LOGIN
    REPLICATION
    PASSWORD 'strong_password';
```

The `REPLICATION` privilege allows the role to establish replication connections and perform supported replication operations.

Use a dedicated account rather than the PostgreSQL superuser.

In production, use a securely managed password and restrict the account to the required replication clients.

# 🗁 Configure pg_hba.conf

The primary must allow replication connections from the standby server.

Example:

```conf
host    replication    replicator    192.168.1.20/32    scram-sha-256
```

Explanation:

| Field | Meaning |
| --- | --- |
| `host` | TCP/IP connection |
| `replication` | Replication connection type |
| `replicator` | Replication username |
| `192.168.1.20/32` | Standby server address |
| `scram-sha-256` | Password authentication method |

The special database field `replication` allows a physical replication connection.

Reload the configuration after changing `pg_hba.conf`:

```sql
SELECT pg_reload_conf();
```

Verify network connectivity and authentication before creating the standby.

# 🗁 Prepare the Standby Server

The standby requires a physical copy of the primary's database cluster.

A common approach is to create this copy using `pg_basebackup`.

First, stop PostgreSQL on the standby and ensure that the target data directory is empty.

Example:

```bash
pg_ctl -D /var/lib/postgresql/18/main stop
```

The exact data directory and service commands depend on the operating system and PostgreSQL installation.

Create the physical backup from the primary:

```bash
pg_basebackup \
    -h 192.168.1.10 \
    -p 5432 \
    -U replicator \
    -D /var/lib/postgresql/18/main \
    -F plain \
    -X stream \
    -P \
    -R
```

Explanation:

* `-h`: Primary server address.
* `-p`: Primary server port.
* `-U`: Replication username.
* `-D`: Standby data directory.
* `-F plain`: Directory-format physical backup.
* `-X stream`: Stream required WAL while the backup is running.
* `-P`: Show backup progress.
* `-R`: Create standby configuration information.

The `-R` option creates a `standby.signal` file and writes connection settings, including `primary_conninfo`, into `postgresql.auto.conf`.

It can also configure a replication slot when requested through the relevant option.

# 🗁 standby.signal

In PostgreSQL 12 and later, the presence of `standby.signal` tells PostgreSQL to start in standby mode.

Example:

```bash
touch /var/lib/postgresql/18/main/standby.signal
```

When PostgreSQL starts with this file present, it enters standby operation and attempts to retrieve WAL from the configured upstream server.

A standby configuration commonly includes:

```conf
primary_conninfo = 'host=192.168.1.10 port=5432 user=replicator application_name=standby1'
```

The connection string identifies the primary and the replication account.

A password can be provided securely through a PostgreSQL password file rather than embedding it directly in configuration.

# 🗁 Start the Standby Server

After the base backup and standby configuration are ready, start PostgreSQL on the standby.

Example:

```bash
pg_ctl \
    -D /var/lib/postgresql/18/main \
    start
```

The standby should connect to the primary and begin receiving WAL.

Check the PostgreSQL logs for connection and recovery messages.

Verify the standby connection from the primary:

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

A connected standby should appear in the results.

# 🗁 Replication Slots

A replication slot ensures that the primary retains WAL required by a connected or temporarily disconnected standby.

Without an appropriate slot or sufficient WAL retention, a standby may fall too far behind and lose access to the WAL it needs.

Create a physical replication slot:

```sql
SELECT pg_create_physical_replication_slot('standby1_slot');
```

Configure the standby to use it:

```conf
primary_slot_name = 'standby1_slot'
```

Inspect replication slots:

```sql
SELECT
    slot_name,
    slot_type,
    active,
    restart_lsn,
    confirmed_flush_lsn
FROM pg_replication_slots;
```

For physical slots, `restart_lsn` indicates the oldest WAL location that may still be required by the slot.

Replication slots protect required WAL from premature removal, but they can also retain large amounts of WAL when a standby is disconnected.

This can exhaust disk space on the primary.

Monitor replication slots and configure appropriate retention limits, including `max_slot_wal_keep_size` where supported.

# 🗁 WAL Retention

PostgreSQL must retain WAL long enough for standby servers to retrieve it.

Several mechanisms affect WAL retention:

| Mechanism | Purpose |
| --- | --- |
| `wal_keep_size` | Retains a minimum amount of recent WAL |
| Physical replication slots | Retain WAL required by a standby |
| `max_slot_wal_keep_size` | Limits WAL retained for replication slots |
| WAL archiving | Stores completed WAL segments independently |
| `max_wal_size` | Influences WAL checkpoint behavior, not a strict disk-usage limit |

A replication slot can retain WAL indefinitely unless the slot is removed or configured retention limits cause required WAL to become unavailable.

Monitor disk usage carefully.

Never assume `max_wal_size` is a hard upper limit on the total WAL space consumed.

# 🗁 Monitor Replication on the Primary

Use `pg_stat_replication` to inspect connected standbys.

```sql
SELECT
    pid,
    application_name,
    client_addr,
    state,
    sync_state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

Important fields:

| Column | Description |
| --- | --- |
| `pid` | WAL sender process ID |
| `application_name` | Standby's application name |
| `client_addr` | Standby network address |
| `state` | Replication connection state |
| `sync_state` | Synchronous replication status |
| `write_lag` | Recent WAL write delay |
| `flush_lag` | Recent WAL flush delay |
| `replay_lag` | Recent WAL replay delay |

Common replication states include:

* `startup`
* `catchup`
* `streaming`
* `backup`
* `stopping`

A healthy continuously streaming standby normally reports `streaming`.

Lag measurements are useful operational indicators, but they are not guaranteed end-to-end estimates of how much data would be lost during every possible failure.

# 🗁 Monitor Replication on the Standby

On the standby, inspect the WAL receiver:

```sql
SELECT
    status,
    receive_start_lsn,
    written_lsn,
    flushed_lsn,
    received_tli,
    last_msg_send_time,
    last_msg_receipt_time,
    latest_end_lsn,
    latest_end_time
FROM pg_stat_wal_receiver;
```

This view provides information about the connection receiving WAL from the primary.

Check whether the receiver is connected and whether WAL is progressing.

Inspect the current recovery state:

```sql
SELECT
    pg_is_in_recovery();
```

Returns:

* `true`: PostgreSQL is operating in recovery or standby mode.
* `false`: PostgreSQL is not in recovery mode.

# 🗁 Measure Replication Lag

Replication lag describes the delay between WAL generation on the primary and its reception, flushing, or replay on the standby.

On the primary:

```sql
SELECT
    application_name,
    pg_wal_lsn_diff(
        sent_lsn,
        replay_lsn
    ) AS replay_lag_bytes
FROM pg_stat_replication;
```

The result estimates the amount of WAL between the sent position and the standby's replay position.

On the standby, compare the received WAL position with the replay position:

```sql
SELECT
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn(),
    pg_wal_lsn_diff(
        pg_last_wal_receive_lsn(),
        pg_last_wal_replay_lsn()
    ) AS replay_delay_bytes;
```

A nonzero difference can indicate that WAL has been received but not fully replayed.

Byte-based lag and time-based lag measure different things. A small number of bytes can represent a meaningful delay during a quiet period, while a large number of bytes may be replayed quickly on a busy system.

# 🗁 Read Queries on a Standby

A hot standby can serve read-only queries while replaying WAL.

Example:

```sql
SELECT
    current_database(),
    pg_is_in_recovery();
```

Application queries can connect to the standby for:

* Reports.
* Analytics.
* Read-heavy dashboards.
* Data exports.
* Read-only API endpoints.

Write operations are not permitted while the server is operating as a standby.

Standby queries can also conflict with WAL replay.

For example, a long-running query may need a row version that the standby must remove to replay a primary-side cleanup operation.

PostgreSQL provides settings such as `max_standby_streaming_delay` and `hot_standby_feedback` to manage these conflicts and their tradeoffs.

`hot_standby_feedback` can reduce some query cancellations but may increase dead-tuple retention on the primary.

# 🗁 Cascading Replication

Cascading replication allows a standby to forward WAL to another standby.

Example:

```text
                 Primary
                    |
                    v
                Standby A
                    |
                    v
                Standby B
                    |
                    v
                Standby C
```

This reduces the number of direct replication connections required on the primary.

Possible use cases:

* Geographic replication.
* Large infrastructure deployments.
* Regional read replicas.
* Reducing primary network traffic.

A cascading standby must receive the WAL needed by its downstream standbys.

The upstream and downstream servers must be monitored together because an upstream replication failure can affect the entire downstream chain.

# 🗁 Replication and Failover

Failover is the process of promoting a standby when the primary becomes unavailable.

A simplified manual failover process:

```text
             Primary Failure
                    |
                    v
             Select Standby
                    |
                    v
             Check Replication
                    |
                    v
             Fence Old Primary
                    |
                    v
             Promote Standby
                    |
                    v
            Redirect Applications
                    |
                    v
             Verify New Primary
```

Promote a standby using:

```bash
pg_ctl -D /var/lib/postgresql/18/main promote
```

Alternatively, a SQL function can be used:

```sql
SELECT pg_promote();
```

After promotion, PostgreSQL stops standby recovery and begins accepting writes as a primary.

**Important:** PostgreSQL streaming replication does not automatically provide a complete failover orchestration system.

A production deployment needs a reliable method to:

* Detect primary failure.
* Select the correct standby.
* Prevent the old primary from accepting writes.
* Promote only one standby.
* Redirect application connections.
* Reconfigure or rebuild other standbys.
* Handle the old primary safely.

Tools such as Patroni and repmgr can help automate and coordinate these operations.

# 🗁 Split-Brain Prevention

Split-brain occurs when two PostgreSQL servers independently accept writes while each is treated as the authoritative primary.

Example:

```text
              Network Partition
                     |
              +------+------+
              |             |
              v             v
          Old Primary   Promoted Standby
              |             |
              v             v
           Writes          Writes
```

The two database histories can diverge.

This can result in conflicting data and difficult recovery procedures.

Prevent split-brain by using:

* Reliable failure detection.
* A distributed coordination mechanism where appropriate.
* Fencing of the old primary.
* A single-writer policy.
* Controlled promotion procedures.
* Explicit recovery and rejoin procedures.

Never promote a standby solely because it cannot contact the primary without first considering whether the primary may still be running and accepting writes.

# 🗁 Rejoining an Old Primary

After failover, the old primary should not simply be restarted as though nothing happened.

Its database history may have diverged from the newly promoted primary.

The old primary must be reconciled before it can safely return as a standby.

PostgreSQL provides `pg_rewind` for certain cases where an old primary can be synchronized with a new primary by rewinding divergent data files.

Typical requirements include:

* Data checksums or `wal_log_hints` enabled as required.
* A compatible source and target cluster.
* Required WAL history available.
* The target server shut down cleanly.
* Suitable access to the new primary's data directory or connection.

If `pg_rewind` cannot be used successfully, rebuild the standby using a new physical base backup.

# 🗁 Physical vs Logical Replication

PostgreSQL supports both physical and logical replication.

| Feature | Physical Replication | Logical Replication |
| --- | --- | --- |
| Replication level | Physical WAL changes | Logical database changes |
| Scope | Entire database cluster | Selected publications and subscriptions |
| Data transfer | WAL records | Logical changes |
| Cross-version support | Generally same major version | Can support different major versions subject to compatibility |
| Selective tables | No | Yes |
| Typical use | High availability and standby servers | Data distribution and migration |

Logical replication uses publications and subscriptions.

Example publication:

```sql
CREATE PUBLICATION app_publication
FOR TABLE customers, orders;
```

Example subscription:

```sql
CREATE SUBSCRIPTION app_subscription
CONNECTION 'host=192.168.1.10 dbname=company_db user=replicator password=strong_password'
PUBLICATION app_publication;
```

Logical replication has different requirements and limitations from physical streaming replication.

For example, it does not automatically replicate every database object, role, or configuration setting.

# 🗁 Replication Is Not a Backup

Replication and backup solve different problems.

Replication copies changes from one database server to another.

If a user accidentally deletes important records on the primary, that deletion can also be replicated to the standby.

A standby therefore cannot replace independent backups.

| Requirement | Replication | Backup |
| --- | --- | --- |
| Maintain another server copy | Yes | Not necessarily |
| High availability | Yes, with failover coordination | No |
| Read scaling | Yes, with read replicas | No |
| Historical recovery | Not by itself | Yes, with suitable backups and WAL |
| Protect against accidental SQL changes | No | Yes, if recoverable backup history exists |
| Disaster recovery | Yes, depending on architecture | Yes |

A reliable PostgreSQL architecture often uses both replication and independent backup systems.

# 🗁 Replication Security Best Practices

* Use a dedicated replication account.
* Use strong authentication.
* Restrict replication connections by IP address.
* Use TLS where appropriate.
* Protect replication credentials.
* Restrict access to replication slots.
* Monitor replication connections.
* Keep PostgreSQL and operating systems updated.
* Protect WAL files and backup storage.
* Use private networks for replication traffic where possible.
* Avoid exposing PostgreSQL replication endpoints publicly.
* Monitor replication lag and disk capacity.
* Maintain tested failover procedures.

# 🗁 Practical Exercises

**Exercise: Configure a Primary Server**

* Install PostgreSQL on a primary server.
* Configure `wal_level`.
* Configure `max_wal_senders`.
* Create a replication role.
* Add a replication rule to `pg_hba.conf`.
* Reload configuration where appropriate.

**Exercise: Configure a Standby Server**

* Install the same PostgreSQL major version.
* Prepare an empty data directory.
* Run `pg_basebackup`.
* Use `-R` to generate standby configuration.
* Start the standby.
* Verify that it connects to the primary.

**Exercise: Verify Streaming Replication**

* Insert records on the primary.
* Read the records from the standby.
* Inspect `pg_stat_replication`.
* Inspect `pg_stat_wal_receiver`.
* Compare WAL positions.

**Exercise: Configure a Replication Slot**

* Create a physical replication slot.
* Configure the standby to use it.
* Stop the standby temporarily.
* Inspect slot activity.
* Restart the standby.
* Verify WAL catch-up.

**Exercise: Monitor Replication Lag**

* Generate database activity on the primary.
* Observe sent, written, flushed, and replayed WAL positions.
* Compare byte-based lag.
* Observe how standby workload affects replay.

**Exercise: Test Manual Failover**

* Stop the primary in a controlled test environment.
* Fence the old primary.
* Promote the standby.
* Verify that the promoted server accepts writes.
* Reconfigure the application connection.
* Rebuild or rewind the old primary as a standby.

**Exercise: Test Read Scaling**

* Connect an application or reporting client to the standby.
* Execute read-only queries.
* Compare query workloads.
* Observe replication lag under load.

**Exercise: Compare Replication Modes**

* Test asynchronous replication.
* Configure synchronous replication.
* Compare transaction commit latency.
* Observe behavior when the standby becomes unavailable.
* Test different `synchronous_commit` settings.

# 🗁 Knowledge Check

* What is PostgreSQL replication?
* What is the difference between a primary and a standby?
* What is physical streaming replication?
* What does a WAL sender process do?
* What does a WAL receiver process do?
* What is the difference between asynchronous and synchronous replication?
* What does `synchronous_standby_names` configure?
* What does `synchronous_commit` control?
* What is the purpose of `wal_level`?
* Why is a dedicated replication user recommended?
* What does the `replication` database field mean in `pg_hba.conf`?
* What does `pg_basebackup` do?
* What is the purpose of `standby.signal`?
* What does `pg_stat_replication` show?
* What does `pg_stat_wal_receiver` show?
* What is a replication slot?
* How can an inactive replication slot affect disk usage?
* What is cascading replication?
* What is hot standby?
* How can a standby be promoted?
* What is split-brain?
* Why is fencing important during failover?
* What is the difference between physical and logical replication?
* Why is replication not a replacement for backups?
* When should `pg_rewind` be considered?

# 🗁 Key Takeaways

* PostgreSQL replication maintains copies of database data across servers.
* Physical streaming replication uses WAL to synchronize standby servers.
* The primary generates WAL and the standby receives and replays it.
* Asynchronous replication usually provides lower commit latency but permits replication lag.
* Synchronous replication provides stronger acknowledgment guarantees at the cost of latency and availability tradeoffs.
* `pg_basebackup` can initialize a physical standby.
* `standby.signal` identifies a standby server in PostgreSQL 12 and later.
* Replication slots retain WAL required by standby servers.
* `pg_stat_replication` and `pg_stat_wal_receiver` help monitor replication.
* Hot standbys can serve read-only queries.
* Cascading replication allows standbys to forward WAL to other standbys.
* Failover requires controlled promotion and split-brain prevention.
* Logical replication supports selective data distribution.
* Replication does not replace independent backups.

# 🗁 Further Reading

* [PostgreSQL Warm Standby and Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html)
* [PostgreSQL Streaming Replication Protocol](https://www.postgresql.org/docs/current/protocol-replication.html)
* [PostgreSQL Replication Configuration](https://www.postgresql.org/docs/current/runtime-config-replication.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
* [PostgreSQL pg_rewind](https://www.postgresql.org/docs/current/app-pgrewind.html)
* [Patroni Documentation](https://patroni.readthedocs.io/)
