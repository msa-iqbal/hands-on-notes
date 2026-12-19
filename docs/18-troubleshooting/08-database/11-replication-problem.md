# Database Replication Problem

Database replication is the process of maintaining copies of data across multiple database servers. It is commonly used to improve availability, distribute read workloads, support disaster recovery, and provide geographic redundancy.

A database replication problem occurs when changes made on a primary database server are not correctly transferred or applied to one or more replica servers.

Replication failures can cause:

* Replicas falling behind the primary server.
* Replication threads stopping unexpectedly.
* Replication lag increasing continuously.
* Data inconsistencies between primary and replica databases.
* Replicas becoming unavailable.
* Replication errors caused by missing log files.
* Network connectivity failures between database servers.
* Authentication failures.
* Replication conflicts.
* Replicas entering an unexpected recovery state.
* Applications reading outdated data.
* Failover operations failing.

Common causes include:

* Network interruptions.
* Incorrect replication configuration.
* Authentication or permission problems.
* Missing transaction logs.
* Insufficient disk space.
* Database server crashes.
* Incompatible database versions.
* Incorrect replication filters.
* Primary server configuration changes.
* Replication slot problems.
* Binary log expiration.
* WAL archive failures.
* Duplicate or conflicting transactions.
* Incorrect server identifiers.
* Firewall restrictions.
* Replication channel misconfiguration.

Replication troubleshooting requires identifying the replication architecture, determining which stage has failed, and checking the database engine's replication status and logs.

# 🗁 Understand Database Replication Architecture

Database replication commonly uses a primary-replica architecture.

* **Primary:** Accepts write operations and generates changes for replication.
* **Replica:** Receives and applies changes from the primary.
* **Replication log:** Records database changes that must be transferred or applied.
* **Replication receiver:** Receives changes from the primary.
* **Replication applier:** Applies received changes to the replica.
* **Replication monitor:** Tracks replication health and lag.

# 🗁 Understand the Replication Workflow

```mermaid
flowchart TD
    A["Application Writes Data"] --> B["Primary Database"]
    B --> C["Generate Transaction Logs"]
    C --> D["Transfer Logs or Events"]
    D --> E["Replica Receives Changes"]
    E --> F["Apply Changes"]
    F --> G["Replica Database Updated"]
    G --> H["Monitor Replication Health"]
    H --> I{"Replication Healthy?"}
    I -->|Yes| J["Continue Replication"]
    I -->|No| K["Inspect Status and Logs"]
    K --> L["Identify Failure Stage"]
    L --> M["Resolve Configuration, Network, or Data Problem"]
    M --> D
```

# 🗁 Identify the Replication Type

Before troubleshooting, identify the replication method.

| Replication type | Description |
|---|---|
| Asynchronous | Primary does not wait for replica confirmation before completing a transaction |
| Synchronous | Primary waits for configured replica acknowledgment before completing the commit |
| Semi-synchronous | Primary waits for a replica acknowledgment that data has been received, subject to engine-specific behavior |
| Logical | Replicates logical database changes such as rows or transactions |
| Physical | Replicates database storage changes or transaction logs |
| Primary-replica | One primary sends changes to one or more replicas |
| Multi-primary | Multiple database nodes can accept writes, requiring conflict handling |

The exact terminology and behavior depend on the database engine.

# 🗁 Initial Troubleshooting Procedure

Follow these steps before changing replication configuration:

1. Identify the primary and replica servers.
2. Identify the database engine and version.
3. Determine the replication architecture.
4. Check whether the primary database is running.
5. Check whether the replica database is running.
6. Inspect replication status on both servers.
7. Identify the last successful replication time.
8. Check replication lag.
9. Inspect database error logs.
10. Verify network connectivity.
11. Verify replication credentials.
12. Check disk space and database storage.
13. Check transaction log or WAL availability.
14. Determine whether replication has stopped or is only delayed.
15. Record the current replication state before making changes.

Do not reset replication metadata, delete transaction logs, or reinitialize a replica before identifying the failure.

# 🗁 Check Database Server Availability

For Linux database servers:

```bash
sudo systemctl status postgresql
```

For MySQL:

```bash
sudo systemctl status mysql
```

For MariaDB:

```bash
sudo systemctl status mariadb
```

For SQL Server on Windows:

```powershell
Get-Service -Name "MSSQLSERVER"
```

Check whether the database server accepts connections.

PostgreSQL:

```bash
pg_isready -h localhost -p 5432
```

MySQL:

```bash
mysqladmin -h localhost -u root -p ping
```

A running service does not necessarily mean replication is healthy. Continue with engine-specific replication checks.

# 🗁 Check Network Connectivity

Replication requires communication between database servers.

Test the database port from the replica to the primary.

For PostgreSQL:

```bash
nc -vz primary.example.com 5432
```

For MySQL:

```bash
nc -vz primary.example.com 3306
```

For SQL Server:

```powershell
Test-NetConnection -ComputerName primary.example.com -Port 1433
```

Check DNS resolution:

```bash
getent hosts primary.example.com
```

Check routing:

```bash
ip route
```

Check listening ports on the primary:

```bash
sudo ss -lntp
```

Verify:

* Primary hostname resolves correctly.
* Primary database port is reachable.
* Firewall rules allow replication traffic.
* Database service listens on the expected interface.
* Network routes are correct.
* TLS requirements are satisfied.
* No network device is interrupting long-lived connections.

A successful TCP connection does not prove that database authentication or replication is functioning correctly.

# 🗁 Check Disk Space

Replication may stop when the primary or replica runs out of storage.

Check disk usage:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Check directory sizes:

```bash
sudo du -sh /var/lib/postgresql
```

For MySQL:

```bash
sudo du -sh /var/lib/mysql
```

For SQL Server, inspect the storage volumes containing database files and transaction logs.

Pay particular attention to:

* Database data directories.
* Transaction log directories.
* WAL directories.
* Binary log directories.
* Temporary directories.
* Backup storage.

Do not manually delete database transaction logs or WAL files to free disk space. Use database-supported cleanup and retention procedures.

# 🗁 Check Database Logs

Database logs usually contain the most useful information about replication failures.

For PostgreSQL:

```bash
sudo journalctl -u postgresql -n 100
```

For MySQL:

```bash
sudo journalctl -u mysql -n 100
```

For MariaDB:

```bash
sudo journalctl -u mariadb -n 100
```

For SQL Server, inspect the SQL Server error log through SQL Server Management Studio or the configured log directory.

Look for messages involving:

* Connection failures.
* Authentication errors.
* Missing WAL segments.
* Missing binary logs.
* Replication thread failures.
* Duplicate key errors.
* Invalid replication configuration.
* Disk or storage errors.
* Recovery failures.
* Replication slot problems.

Record the first relevant error, not only the most recent repeated message.

# 🗁 Troubleshoot PostgreSQL Replication Problems

PostgreSQL commonly uses physical streaming replication, logical replication, and WAL archiving.

Physical streaming replication transfers WAL records from a primary server to a standby server.

Logical replication transfers logical changes through publications and subscriptions.

# 🗁 Check PostgreSQL Primary Replication Status

Connect to the primary database:

```bash
psql -U postgres -d postgres
```

Inspect connected replicas:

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

Important fields:

| Field | Meaning |
|---|---|
| `application_name` | Replica application identifier |
| `client_addr` | Replica client address |
| `state` | Current replication state |
| `sync_state` | Synchronous replication status |
| `sent_lsn` | Last WAL position sent |
| `write_lsn` | Last WAL position written by replica |
| `flush_lsn` | Last WAL position flushed to storage |
| `replay_lsn` | Last WAL position replayed |

If no rows appear, the primary does not currently report connected streaming replicas.

Check the replica's connectivity and configuration.

# 🗁 Check PostgreSQL Replica Status

Connect to the replica:

```bash
psql -U postgres -d postgres
```

Check whether it is in recovery:

```sql
SELECT pg_is_in_recovery();
```

A result of `true` indicates that the server is operating in recovery or standby mode.

Inspect WAL receiver status:

```sql
SELECT *
FROM pg_stat_wal_receiver;
```

The view provides information about the upstream connection and WAL receiving process.

Check replication lag:

```sql
SELECT
    now() - pg_last_xact_replay_timestamp() AS replay_delay;
```

This timestamp-based calculation can be misleading when the primary is idle or no recent transactions have been replayed.

For more accurate monitoring, compare WAL positions and use appropriate monitoring metrics.

# 🗁 Troubleshoot PostgreSQL WAL Receiver Failure

The WAL receiver process connects to the primary and receives WAL records.

Common causes of failure include:

* Incorrect primary connection information.
* Invalid replication credentials.
* Network connectivity problems.
* Firewall restrictions.
* Incorrect replication permissions.
* Primary server unavailable.
* TLS configuration mismatch.

Check the WAL receiver:

```sql
SELECT
    status,
    receive_start_lsn,
    written_lsn,
    flushed_lsn,
    latest_end_lsn,
    sender_host,
    sender_port
FROM pg_stat_wal_receiver;
```

If the query returns no rows, the standby does not currently have an active WAL receiver connection.

Inspect PostgreSQL logs for connection and authentication errors.

# 🗁 Troubleshoot PostgreSQL Replication Authentication

The replication account must have appropriate privileges.

Inspect roles on the primary:

```sql
SELECT
    rolname,
    rolreplication,
    rolcanlogin
FROM pg_roles
WHERE rolreplication = true;
```

Create a dedicated replication account if required:

```sql
CREATE ROLE replicator
WITH LOGIN REPLICATION PASSWORD 'StrongReplicationPassword';
```

Configure an appropriate authentication rule in `pg_hba.conf`.

Example:

```text
host replication replicator 192.168.1.20/32 scram-sha-256
```

The address should match the replica's actual source IP.

Reload the configuration:

```sql
SELECT pg_reload_conf();
```

Protect replication credentials and use secure authentication methods.

# 🗁 Check PostgreSQL Primary Configuration

Inspect relevant settings:

```sql
SHOW wal_level;
SHOW max_wal_senders;
SHOW max_replication_slots;
SHOW hot_standby;
SHOW listen_addresses;
```

For physical streaming replication, `wal_level` must support the required replication mode.

Typical values include:

* `replica`
* `logical`

Logical replication requires `wal_level = logical`.

Some configuration changes require a database restart, while others can be reloaded.

Always check the parameter's context before changing it.

# 🗁 Troubleshoot PostgreSQL Replication Slot Problems

Replication slots prevent required WAL from being removed before a replica has consumed it.

Inspect replication slots on the primary:

```sql
SELECT
    slot_name,
    slot_type,
    active,
    restart_lsn,
    confirmed_flush_lsn
FROM pg_replication_slots;
```

An inactive slot may indicate that its associated replica is disconnected.

An abandoned slot can retain large amounts of WAL and consume disk space.

Inspect retained WAL volume:

```sql
SELECT
    slot_name,
    active,
    pg_size_pretty(
        pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn)::bigint
    ) AS retained_wal
FROM pg_replication_slots
WHERE restart_lsn IS NOT NULL;
```

Before dropping an unused replication slot:

1. Identify the associated replica.
2. Confirm whether it is permanently decommissioned.
3. Confirm that no recovery process depends on it.
4. Check whether the replica must be rebuilt.
5. Obtain approval for the change.

Drop a slot only when it is confirmed to be unnecessary:

```sql
SELECT pg_drop_replication_slot('old_replica_slot');
```

Dropping a required slot can make an offline replica unable to continue from its previous position.

# 🗁 Troubleshoot PostgreSQL WAL Retention

A disconnected replica may fall behind while the primary continues generating WAL.

If required WAL segments are removed before the replica receives them, the replica may no longer be able to continue streaming.

Check the primary's WAL retention configuration:

```sql
SHOW wal_keep_size;
SHOW max_slot_wal_keep_size;
SHOW archive_mode;
```

Review PostgreSQL logs for missing WAL segment errors.

Possible recovery approaches include:

* Restore connectivity before required WAL is removed.
* Recover missing WAL from a valid archive.
* Use an appropriate replication slot.
* Rebuild the replica from a fresh base backup.

Do not increase WAL retention without monitoring disk usage.

# 🗁 Troubleshoot PostgreSQL Replication Lag

Replication lag occurs when the replica receives or applies WAL more slowly than the primary generates it.

Potential causes:

* Slow network.
* High write workload.
* Slow replica storage.
* Long-running queries on the standby.
* CPU or memory pressure.
* WAL replay bottlenecks.
* Replica configuration problems.

Inspect the primary:

```sql
SELECT
    application_name,
    state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

Inspect replica activity:

```sql
SELECT
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn(),
    pg_is_wal_replay_paused();
```

If WAL replay is paused unexpectedly, investigate why before resuming it.

Resume WAL replay when appropriate:

```sql
SELECT pg_wal_replay_resume();
```

For a standby that is intentionally paused for reporting or recovery operations, do not resume replay without confirming the intended operational state.

# 🗁 Troubleshoot PostgreSQL Logical Replication

Logical replication uses publications and subscriptions.

On the publisher, inspect publications:

```sql
SELECT
    pubname,
    puballtables,
    pubinsert,
    pubupdate,
    pubdelete
FROM pg_publication;
```

On the subscriber, inspect subscriptions:

```sql
SELECT
    subname,
    subenabled,
    subslotname,
    subpublications
FROM pg_subscription;
```

Inspect subscription status:

```sql
SELECT *
FROM pg_stat_subscription;
```

Common problems include:

* Subscription disabled.
* Missing publication.
* Replication account permissions.
* Missing tables.
* Schema differences.
* Duplicate key conflicts.
* Missing replication slot.
* Network interruptions.

Check subscription status and database logs before modifying the subscription.

# 🗁 Troubleshoot PostgreSQL Logical Replication Conflicts

Logical replication may stop when an incoming change conflicts with existing data.

Typical causes include:

* Duplicate primary key values.
* Missing referenced rows.
* Different table structures.
* Incompatible data types.
* Manually modified subscriber data.

Inspect the subscription worker logs to identify the failing relation and transaction.

Compare the publisher and subscriber schemas:

```sql
SELECT
    table_schema,
    table_name,
    column_name,
    data_type
FROM information_schema.columns
WHERE table_schema = 'public'
ORDER BY table_name, ordinal_position;
```

Correct the underlying inconsistency using a controlled reconciliation procedure.

Avoid deleting subscriber data simply to make replication resume.

# 🗁 Troubleshoot MySQL Replication Problems

MySQL commonly uses binary log replication.

The primary records database changes in binary logs. Replicas retrieve and apply these events.

MySQL supports asynchronous and semi-synchronous replication, depending on configuration.

# 🗁 Check MySQL Primary Status

Connect to the primary:

```bash
mysql -u root -p
```

Inspect binary log configuration:

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'server_id';
SHOW MASTER STATUS;
```

The exact status command depends on the MySQL version. In newer releases, `SHOW BINARY LOG STATUS` is available, while older releases use `SHOW MASTER STATUS`.

Verify:

* Binary logging is enabled.
* Server ID is unique.
* The expected binary log file exists.
* The current log position is valid.
* Required binary logs are retained.

# 🗁 Check MySQL Replica Status

On the replica, run:

```sql
SHOW REPLICA STATUS\G
```

For older MySQL versions:

```sql
SHOW SLAVE STATUS\G
```

Important fields include:

| Field | Meaning |
|---|---|
| `Replica_IO_Running` | Whether the receiver thread is running |
| `Replica_SQL_Running` | Whether the applier thread is running |
| `Source_Host` | Configured primary hostname |
| `Source_User` | Replication account |
| `Seconds_Behind_Source` | Approximate replication delay when available |
| `Last_IO_Error` | Most recent receiver error |
| `Last_SQL_Error` | Most recent applier error |
| `Relay_Log_File` | Current relay log file |
| `Exec_Source_Log_Pos` | Executed source log position |

Older MySQL releases use corresponding `Slave_` and `Master_` field names.

Both replication threads should normally be running.

A `NULL` value for replication delay does not necessarily mean zero lag. It can indicate that the receiver or applier is not operating normally.

# 🗁 Troubleshoot MySQL Receiver Thread Failure

The receiver thread retrieves binary log events from the primary.

Common causes include:

* Primary server unavailable.
* Incorrect hostname or port.
* Invalid replication credentials.
* Firewall restrictions.
* TLS certificate errors.
* Missing source binary log.
* Incorrect source log coordinates.

Inspect:

```sql
SHOW REPLICA STATUS\G
```

Review:

* `Replica_IO_Running`
* `Last_IO_Error`
* `Source_Host`
* `Source_User`

Test network connectivity from the replica to the primary:

```bash
nc -vz primary.example.com 3306
```

Verify the replication account on the primary:

```sql
SHOW GRANTS FOR 'replicator'@'192.168.1.20';
```

Use the actual replication account and host definition.

# 🗁 Troubleshoot MySQL Applier Thread Failure

The applier thread executes received events on the replica.

Common causes include:

* Duplicate key errors.
* Missing tables.
* Schema differences.
* Invalid data.
* Constraint violations.
* Incompatible SQL operations.
* Manually modified replica data.

Inspect:

```sql
SHOW REPLICA STATUS\G
```

Review:

* `Replica_SQL_Running`
* `Last_SQL_Error`
* `Last_SQL_Errno`
* `Relay_Log_File`
* `Relay_Log_Pos`

Identify the exact transaction and affected table before making changes.

Do not skip failed transactions automatically without understanding their impact on data consistency.

# 🗁 Troubleshoot MySQL Binary Log Problems

Binary logs are essential for MySQL replication and point-in-time recovery.

Inspect available binary logs:

```sql
SHOW BINARY LOGS;
```

Inspect binary log configuration:

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_expire_logs_seconds';
SHOW VARIABLES LIKE 'max_binlog_size';
```

A replica may fail when the required binary log has expired or been removed.

If the required binary log is unavailable, the replica may need to be reinitialized from a fresh backup.

Do not manually delete binary log files from the database data directory.

Use database-supported log expiration and purge commands.

# 🗁 Troubleshoot MySQL Server ID Conflicts

Each MySQL replication server must have an appropriate unique server ID.

Inspect:

```sql
SHOW VARIABLES LIKE 'server_id';
```

Check the configuration file:

```ini
[mysqld]
server-id=101
```

Use different IDs for different replication servers.

Example:

| Server | Server ID |
|---|---:|
| Primary | 101 |
| Replica 1 | 102 |
| Replica 2 | 103 |

After changing server configuration, restart the database service if required.

Avoid duplicate server IDs within the same replication topology.

# 🗁 Troubleshoot MySQL Replication Configuration

Inspect the primary's binary log configuration:

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';
SHOW VARIABLES LIKE 'server_id';
```

Inspect the replica configuration:

```sql
SHOW VARIABLES LIKE 'server_id';
SHOW VARIABLES LIKE 'read_only';
SHOW VARIABLES LIKE 'super_read_only';
```

The appropriate settings depend on the replication design and MySQL version.

Do not enable writes on a replica unless the architecture explicitly supports them.

# 🗁 Troubleshoot MySQL GTID Replication

Global Transaction Identifiers (GTIDs) identify transactions across a MySQL replication topology.

Inspect GTID configuration:

```sql
SHOW VARIABLES LIKE 'gtid_mode';
SHOW VARIABLES LIKE 'enforce_gtid_consistency';
```

Inspect executed transactions:

```sql
SELECT
    @@GLOBAL.gtid_executed,
    @@GLOBAL.gtid_purged;
```

GTID-related replication problems may occur when:

* Required transactions are missing.
* GTID sets do not match.
* A replica has executed conflicting transactions.
* The primary has purged required transactions.
* A replica was initialized from an inconsistent backup.

Compare GTID sets before attempting recovery.

Do not modify GTID state or inject empty transactions merely to bypass replication errors without a documented consistency procedure.

# 🗁 Troubleshoot MySQL Replication Lag

Replication lag means that the replica has not applied all available transactions from the primary.

Check:

```sql
SHOW REPLICA STATUS\G
```

Inspect:

* `Seconds_Behind_Source`
* Receiver thread status.
* Applier thread status.
* Relay log growth.
* Last received and executed transaction positions.

Possible causes:

* High write activity on the primary.
* Slow replica storage.
* Network bandwidth limitations.
* Long-running transactions.
* Single-threaded replication bottlenecks.
* Resource contention.

For supported MySQL versions, parallel replication can improve transaction application throughput.

Review parallel replication settings before changing them.

# 🗁 Troubleshoot SQL Server Replication Problems

SQL Server provides several replication technologies:

* Snapshot Replication.
* Transactional Replication.
* Merge Replication.

SQL Server replication commonly uses a Publisher, Distributor, and Subscriber architecture.

# 🗁 Understand SQL Server Replication Architecture

```mermaid
flowchart TD
    A["Publisher Database"] --> B["Publication"]
    B --> C["Distributor"]
    C --> D["Distribution Database"]
    D --> E["Distribution Agent"]
    E --> F["Subscriber Database"]
    F --> G["Monitor Replication"]
```

The exact components and agents depend on the replication type.

# 🗁 Check SQL Server Replication Status

Open SQL Server Management Studio.

Navigate to:

```text
Replication
  └── Local Publications
```

Inspect the publication and subscriber status.

Open Replication Monitor to review:

* Publisher status.
* Subscriber status.
* Replication latency.
* Agent status.
* Undelivered commands.
* Replication errors.
* Agent history.

Use the SQL Server Agent job history to investigate failed replication agents.

# 🗁 Troubleshoot SQL Server Agent Failure

SQL Server replication depends on SQL Server Agent for several background operations.

Check service status:

```powershell
Get-Service -Name "SQLSERVERAGENT"
```

For a named instance:

```powershell
Get-Service -Name "SQLAgent$INSTANCE"
```

Check whether the relevant replication jobs are enabled and scheduled.

Review:

* Job execution history.
* Agent error messages.
* Job owner permissions.
* SQL Server Agent service account.
* Network access.
* Distributor availability.

Restarting SQL Server Agent may resolve a temporary service problem, but investigate the underlying job failure before considering the issue resolved.

# 🗁 Troubleshoot SQL Server Distribution Database Problems

Transactional replication uses the distribution database to store replicated transactions and related metadata.

Common problems include:

* Distribution database unavailable.
* Insufficient disk space.
* Distribution cleanup failure.
* Undelivered commands accumulating.
* Distribution Agent failure.
* Database corruption.

Check the distribution database status:

```sql
SELECT
    name,
    state_desc
FROM sys.databases
WHERE name = 'distribution';
```

Inspect the SQL Server error log and replication agent history.

Do not manually delete distribution database records to reduce its size.

Use supported replication maintenance and cleanup procedures.

# 🗁 Troubleshoot SQL Server Replication Latency

Replication latency occurs when changes take longer than expected to reach the subscriber.

Possible causes:

* High transaction volume.
* Slow network connectivity.
* Distributor resource limitations.
* Subscriber performance problems.
* Long-running transactions.
* Agent scheduling delays.
* Lock contention.

Use Replication Monitor to inspect latency and undelivered commands.

Check CPU, memory, disk I/O, and network usage on:

* Publisher.
* Distributor.
* Subscriber.

Identify which stage is creating the bottleneck before changing agent settings.

# 🗁 Troubleshoot SQL Server Replication Authentication

Replication agents require appropriate permissions to connect to the Publisher, Distributor, and Subscriber.

Check:

* Agent security configuration.
* SQL Server login availability.
* Database user mappings.
* SQL Server Agent service account.
* Windows authentication permissions.
* Network authentication.
* Required database roles.

Do not use highly privileged accounts for replication agents unless explicitly required by the supported deployment design.

# 🗁 Troubleshoot SQL Server Snapshot Replication

Snapshot replication generates a snapshot of published data and applies it to subscribers.

Common problems include:

* Snapshot generation failure.
* Snapshot folder permissions.
* Insufficient disk space.
* Snapshot Agent failure.
* Subscriber initialization failure.
* Schema or object conflicts.

Check:

* Snapshot Agent history.
* Snapshot folder accessibility.
* Distributor storage.
* Subscriber permissions.
* Publication configuration.

The snapshot folder must be accessible to the accounts used by the replication agents.

# 🗁 Troubleshoot SQL Server Transactional Replication

Transactional replication transfers committed transactions from the Publisher to Subscribers.

Common problems include:

* Log Reader Agent failure.
* Distribution Agent failure.
* Undelivered commands.
* Subscriber constraint violations.
* Missing publication articles.
* Distributor storage problems.

Inspect the Log Reader Agent and Distribution Agent histories separately.

This helps determine whether the failure occurs while reading transactions from the Publisher or while applying them to the Subscriber.

# 🗁 Troubleshoot SQL Server Merge Replication

Merge replication allows changes at multiple participating locations and synchronizes them.

Common problems include:

* Synchronization conflicts.
* Missing changes.
* Agent failures.
* Network interruptions.
* Incorrect conflict resolution settings.
* Metadata cleanup problems.

Use Replication Monitor and conflict information to identify affected tables and rows.

Resolve conflicts according to the application's business rules.

Do not assume that the latest timestamp always represents the correct record.

# 🗁 Troubleshoot Replication Data Inconsistency

A replica may be connected and report healthy replication status while still containing incorrect data.

Possible causes include:

* Replication filters.
* Replication conflicts.
* Manual data changes.
* Incomplete initial synchronization.
* Schema differences.
* Skipped transactions.
* Incorrect recovery procedures.

Compare important tables between primary and replica.

Example for PostgreSQL:

```sql
SELECT COUNT(*) FROM public.users;
```

Run the same query on the primary and replica.

For MySQL:

```sql
SELECT COUNT(*) FROM users;
```

For SQL Server:

```sql
SELECT COUNT(*) FROM dbo.Users;
```

Compare:

* Record counts.
* Primary key ranges.
* Important business records.
* Recent transactions.
* Data checksums where supported.
* Foreign-key relationships.

Equal record counts do not guarantee identical data.

Use consistent snapshots or an appropriate consistency-checking tool when comparing actively changing databases.

# 🗁 Troubleshoot Replication Filters

Replication filters can intentionally exclude databases, tables, schemas, or rows.

Check whether the affected data is included in the replication configuration.

For MySQL, inspect filtering variables:

```sql
SHOW VARIABLES LIKE 'replicate%';
```

Review source-side filtering settings as well.

For PostgreSQL logical replication, inspect publication definitions and table membership.

For SQL Server, inspect publication articles and row filters.

A missing table on a replica may be caused by configuration rather than a replication failure.

# 🗁 Troubleshoot Replica Read-Only State

Many replication designs keep replicas read-only to prevent unintended writes.

For PostgreSQL:

```sql
SHOW transaction_read_only;
```

For MySQL:

```sql
SHOW VARIABLES LIKE 'read_only';
SHOW VARIABLES LIKE 'super_read_only';
```

For SQL Server, inspect database and replica configuration.

Do not disable read-only settings simply to resolve an application write error.

Verify whether the application is connected to the intended primary or replica.

# 🗁 Troubleshoot Replication After Primary Failure

When a primary server fails, recovery may require promoting a replica or restoring the primary.

Before failover:

1. Identify the most current healthy replica.
2. Determine the last acknowledged transaction.
3. Assess potential data loss.
4. Confirm that the old primary cannot continue accepting writes.
5. Follow the documented failover process.
6. Redirect application traffic.
7. Verify database consistency.
8. Reconfigure replication topology.
9. Monitor the new primary and replicas.

In asynchronous replication, some transactions may not have reached the replica before the primary failed.

Promotion without proper fencing can result in split-brain operation, where two servers accept independent writes.

Use a controlled failover mechanism and ensure that the previous primary is prevented from accepting writes before promoting another server.

# 🗁 Troubleshoot Replication After Network Recovery

After a network interruption, replication may resume automatically if the required logs remain available.

Verify:

* Database connections are restored.
* Replication receiver is running.
* Applier is running.
* Required WAL or binary logs are available.
* Replication lag is decreasing.
* No data conflicts have occurred.

If required logs are missing, use the appropriate database-specific recovery procedure.

Do not assume that reconnecting the network automatically restores replication consistency.

# 🗁 Troubleshoot Replication Configuration Changes

Replication can break after changes to:

* Database hostnames.
* IP addresses.
* Ports.
* Server IDs.
* Authentication credentials.
* TLS certificates.
* WAL retention settings.
* Binary log retention settings.
* Replication filters.
* Database versions.
* Firewall rules.

Maintain a record of replication configuration and review recent changes during incident investigation.

Validate configuration changes in a test environment where practical.

# 🗁 Rebuild a Failed Replica

A replica may require reinitialization when:

* Required WAL files are missing.
* Required binary logs have expired.
* Replication metadata is inconsistent.
* The replica database is corrupted.
* The replica has diverged significantly.
* Recovery from the existing position is no longer possible.

A typical rebuild procedure includes:

1. Verify that the primary is healthy.
2. Select a consistent backup or snapshot.
3. Prepare a new replica environment.
4. Restore the backup.
5. Configure replication from the correct recovery position or transaction identifier.
6. Start replication.
7. Verify receiver and applier status.
8. Monitor replication lag.
9. Validate data consistency.
10. Record the rebuild operation.

Do not delete the existing replica before confirming that a valid recovery source is available.

# 🗁 Common Replication Troubleshooting Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Restarting services without checking logs | Root cause remains unresolved | Inspect errors first |
| Deleting WAL files manually | Replica may become unrecoverable | Use supported retention procedures |
| Purging required binary logs | Replication chain breaks | Verify replica requirements before purging |
| Ignoring replication lag | Applications may read stale data | Monitor lag continuously |
| Skipping failed transactions blindly | Data inconsistency | Investigate the failing transaction |
| Reinitializing a replica without backup verification | Additional data loss | Validate recovery source first |
| Allowing writes on a read-only replica | Replication conflicts | Verify application routing |
| Promoting a replica without fencing the old primary | Split-brain operation | Use controlled failover |
| Ignoring authentication errors | Replication remains disconnected | Verify account and host permissions |
| Dropping replication slots prematurely | Required WAL may become unavailable | Confirm slot ownership and usage |
| Checking only service status | Replication failure remains undetected | Inspect replication-specific status |
| Assuming equal row counts mean consistency | Incorrect data may remain | Compare actual records and constraints |

# 🗁 Replication Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Replication Problem Detected"] --> B["Check Primary and Replica Services"]
    B --> C{"Both Services Running?"}
    C -->|No| D["Resolve Database Service Failure"]
    C -->|Yes| E["Check Network Connectivity"]
    E --> F{"Network Reachable?"}
    F -->|No| G["Resolve DNS, Routing, or Firewall Problem"]
    F -->|Yes| H["Check Replication Authentication"]
    H --> I{"Authentication Successful?"}
    I -->|No| J["Correct Credentials and Permissions"]
    I -->|Yes| K["Inspect Replication Status"]
    K --> L{"Receiver Running?"}
    L -->|No| M["Investigate Connection and Log Availability"]
    L -->|Yes| N{"Applier Running?"}
    N -->|No| O["Investigate SQL or Transaction Error"]
    N -->|Yes| P["Measure Replication Lag"]
    P --> Q{"Lag Within Target?"}
    Q -->|No| R["Investigate Workload and Resource Bottlenecks"]
    Q -->|Yes| S["Validate Data Consistency"]
    S --> T{"Data Consistent?"}
    T -->|No| U["Reconcile Data or Rebuild Replica"]
    T -->|Yes| V["Monitor and Document Resolution"]
```

# 🗁 Verification Checklist

After resolving a database replication problem, verify:

* [ ] Primary database service is running.
* [ ] Replica database service is running.
* [ ] Primary and replica hostnames resolve correctly.
* [ ] Database ports are reachable.
* [ ] Firewall rules permit replication traffic.
* [ ] Replication authentication is successful.
* [ ] Replication account has appropriate permissions.
* [ ] Server identifiers are unique where required.
* [ ] Replication configuration is correct.
* [ ] Required WAL or binary logs are available.
* [ ] Replication receiver is running.
* [ ] Replication applier is running.
* [ ] No unresolved replication errors remain.
* [ ] Replication lag is within the operational target.
* [ ] Replication slots are healthy where applicable.
* [ ] Transaction log retention is sufficient.
* [ ] Replica storage has sufficient capacity.
* [ ] Important database objects exist on the replica.
* [ ] Critical records are consistent.
* [ ] Application reads are using the intended database server.
* [ ] Failover configuration is valid.
* [ ] Replication monitoring and alerting are functioning.
* [ ] Recovery procedures are documented.
* [ ] Incident and corrective actions are recorded.

# 🗁 Summary

Database replication problems can result from network interruptions, authentication failures, missing transaction logs, incorrect configuration, storage limitations, replication conflicts, or database recovery failures.

A reliable troubleshooting process should:

1. Identify the replication architecture.
2. Check primary and replica availability.
3. Verify network connectivity.
4. Inspect database logs.
5. Check replication receiver and applier status.
6. Investigate WAL, binary log, or distribution problems.
7. Measure replication lag.
8. Resolve transaction and data conflicts.
9. Validate data consistency.
10. Test failover and recovery procedures.

Replication monitoring should include connection health, replication lag, log retention, storage capacity, and data consistency.

A replica is not automatically a valid backup. Replication can reproduce accidental updates, deletions, and logical corruption. Maintain independent backups and regularly test both restoration and failover procedures.
