# Point-in-Time Recovery (PITR)

Point-in-Time Recovery (PITR) is a database recovery technique that restores a database to a specific moment in time rather than simply restoring it to the state captured by a backup.

PITR is especially useful when a database experiences accidental data deletion, incorrect updates, application bugs, unauthorized modifications, or logical corruption.

Instead of losing all changes made after the last backup, administrators can combine a base backup with transaction logs to reconstruct the database up to a selected recovery point.

PITR is an important component of production database disaster recovery.

# 🗁 What Is Point-in-Time Recovery?

Point-in-Time Recovery allows a database administrator to recover database state up to a specific timestamp, transaction position, or log sequence number, depending on the database engine.

For example:

Suppose a database has the following events:

| Time | Event |
| --- | --- |
| 09:00 | Full backup completed |
| 09:30 | New customer created |
| 10:00 | Customer payment recorded |
| 10:15 | Incorrect DELETE executed |
| 10:30 | Problem discovered |

The administrator wants to restore the database to 10:14, immediately before the incorrect deletion.

With a suitable base backup and complete transaction logs, PITR can reconstruct the database to that recovery point.

# 🗁 How PITR Works

PITR generally combines two important components:

* A base backup representing an earlier database state.
* Transaction logs containing changes made after that backup.

A simplified workflow:

```text
+-------------------------+
| Base Backup             |
| 09:00                   |
+-------------------------+
             |
             v
+-------------------------+
| Transaction Logs        |
| 09:00 - 10:15           |
+-------------------------+
             |
             v
+-------------------------+
| Replay Valid Changes    |
| Up to 10:14             |
+-------------------------+
             |
             v
+-------------------------+
| Recovered Database      |
| State at 10:14          |
+-------------------------+
```

The database engine replays the required transaction logs and stops at the configured recovery target.

# 🗁 Why PITR Is Important

PITR provides more precise recovery than restoring a backup alone.

Common scenarios include:

**Accidental Data Deletion**

An administrator accidentally deletes important customer records.

PITR can restore the database to a moment before the deletion.

**Incorrect Data Updates**

An application executes an incorrect bulk update.

PITR can reconstruct the earlier database state.

**Application Bugs**

A software release introduces a bug that modifies database records incorrectly.

PITR can recover the database before the faulty operation.

**Unauthorized Database Changes**

An attacker modifies or deletes database information.

PITR can help recover a clean state before the destructive changes, provided the recovery point and backup chain are trustworthy.

**Database Corruption**

When logical corruption occurs, PITR can help reconstruct a database state before the corruption was introduced.

# 🗁 PITR vs Traditional Backup Restoration

| Feature | Traditional backup restoration | Point-in-time recovery |
| --- | --- | --- |
| Recovery source | Backup snapshot | Base backup plus required logs |
| Recovery point | Backup creation time | Selected point within retained log history |
| Recovery precision | Limited by backup frequency | Potentially much finer |
| Complexity | Usually simpler | More configuration and coordination |
| Log requirement | Not always | Essential |
| Typical use | Full database restoration | Recovering before a specific event |

A traditional backup provides a recovery baseline.

PITR extends that baseline by replaying changes up to a selected point.

# 🗁 Important PITR Concepts

**Base Backup**

A consistent backup from which recovery begins.

**Transaction Log**

A record of database changes used for recovery.

Examples include:

* PostgreSQL WAL.
* MySQL binary logs.
* MongoDB oplog.

**Recovery Target**

The timestamp, transaction position, or log position where recovery should stop.

**Log Retention**

The period during which required transaction logs remain available.

**Recovery Chain**

The base backup and all required logs needed to reach the desired recovery point.

**Recovery Timeline**

A database recovery history that can distinguish different recovery branches or histories, depending on the database engine.

# 🗁 PostgreSQL Point-in-Time Recovery

PostgreSQL supports PITR through physical base backups and archived WAL files.

A PostgreSQL recovery environment needs:

* A valid physical base backup.
* Required WAL files from the base backup's recovery starting point.
* Correct WAL archive configuration.
* A recovery target.
* A compatible PostgreSQL server environment.

# 🗁 PostgreSQL WAL Archiving Configuration

PostgreSQL uses the `archive_mode` and `archive_command` settings to archive completed WAL segments.

Example configuration:

```conf
wal_level = replica

archive_mode = on

archive_command = 'test ! -f /var/lib/postgresql/wal_archive/%f && cp %p /var/lib/postgresql/wal_archive/%f'
```

Create the archive directory:

```bash
sudo mkdir -p /var/lib/postgresql/wal_archive

sudo chown postgres:postgres /var/lib/postgresql/wal_archive

sudo chmod 700 /var/lib/postgresql/wal_archive
```

The `archive_command` receives:

* `%p`: Path to the completed WAL segment.
* `%f`: WAL filename.

The command must return a successful exit status only after the WAL file has been safely archived.

The example is suitable for understanding the mechanism. Production systems should use reliable storage, error handling, monitoring, and an appropriate archive strategy.

# 🗁 PostgreSQL Base Backup

Create a physical base backup:

```bash
pg_basebackup \
  -h localhost \
  -U replication_user \
  -D /backups/postgresql/base \
  -F plain \
  -X stream \
  -P
```

The backup provides the physical starting point for recovery.

WAL archiving must also preserve the logs required to advance the database beyond the base backup.

Streaming WAL during the base backup does not replace a properly maintained long-term WAL archive.

# 🗁 PostgreSQL Recovery Configuration

To restore a PostgreSQL cluster to a selected point in time:

* Stop the target PostgreSQL instance.
* Prepare an appropriate data directory.
* Restore the physical base backup.
* Configure WAL retrieval.
* Configure the recovery target.
* Create the recovery signal file.
* Start PostgreSQL and monitor recovery.

Modern PostgreSQL uses `recovery.signal` to request archive recovery.

Example recovery configuration:

```conf
restore_command = 'cp /var/lib/postgresql/wal_archive/%f %p'

recovery_target_time = '2026-11-27 10:14:00+06'

recovery_target_action = 'pause'
```

Create the signal file:

```bash
touch /var/lib/postgresql/18/main/recovery.signal
```

Start PostgreSQL:

```bash
sudo systemctl start postgresql
```

PostgreSQL retrieves required WAL files and replays changes until the configured recovery target is reached.

The example paths and timestamp must be adapted to the actual environment.

# 🗁 PostgreSQL Recovery Target Options

PostgreSQL supports several recovery target types.

**Recovery Target Time**

```conf
recovery_target_time = '2026-11-27 10:14:00+06'
```

Recovers to a specified timestamp.

**Recovery Target Name**

```conf
recovery_target_name = 'before_accidental_delete'
```

Recovers to a named restore point created earlier.

**Recovery Target LSN**

```conf
recovery_target_lsn = '0/5000000'
```

Recovers to a specified WAL log sequence number.

**Recovery Target XID**

```conf
recovery_target_xid = '123456'
```

Recovers to a specified transaction ID.

**Recovery Target Action**

```conf
recovery_target_action = 'pause'
```

Controls what PostgreSQL does after reaching the target.

Common choices include:

* `pause`: Pause recovery for inspection.
* `promote`: Promote the recovered instance.
* `shutdown`: Shut down after reaching the target.

PostgreSQL also supports `recovery_target_inclusive` to control whether recovery includes the transaction associated with the selected target boundary where applicable.

Recovery target semantics matter when recovering around a destructive transaction.

# 🗁 PostgreSQL Named Restore Points

PostgreSQL allows administrators to create named restore points.

Example:

```sql
SELECT pg_create_restore_point('before_application_deployment');
```

This creates a named recovery marker in the WAL stream.

Later, recovery can target that marker:

```conf
recovery_target_name = 'before_application_deployment'

recovery_target_action = 'pause'
```

Named restore points are particularly useful before risky operations such as:

* Database migrations.
* Large application deployments.
* Schema modifications.
* Bulk data updates.
* Maintenance operations.

A restore point does not create a backup by itself. A suitable base backup and required WAL must still be available.

# 🗁 PostgreSQL Recovery Verification

After reaching the recovery target, inspect the database before exposing it to applications.

Check database availability:

```bash
pg_isready
```

Connect to PostgreSQL:

```bash
psql -U postgres
```

Inspect databases:

```sql
SELECT datname
FROM pg_database;
```

Inspect important records:

```sql
SELECT *
FROM users
ORDER BY user_id;
```

Verify:

* Expected records are present.
* Unwanted changes are absent.
* Constraints remain valid.
* Application queries work.
* Database logs show successful recovery.
* The recovery target matches the intended point.

If recovery was paused for inspection, promote the instance only after the recovered state has been validated and the recovery plan is understood.

# 🗁 MySQL Point-in-Time Recovery

MySQL supports PITR through a database backup and binary logs.

Binary logs record database changes and can be replayed after restoring a suitable backup.

A typical recovery workflow:

```text
+--------------------------+
| Full MySQL Backup        |
| 09:00                    |
+--------------------------+
             |
             v
+--------------------------+
| Restore Full Backup      |
+--------------------------+
             |
             v
+--------------------------+
| Replay Binary Logs       |
| 09:00 - 10:14            |
+--------------------------+
             |
             v
+--------------------------+
| Recovered Database       |
+--------------------------+
```

# 🗁 MySQL Binary Log Configuration

Enable binary logging in the MySQL configuration.

Example:

```ini
[mysqld]

server_id = 1

log_bin = mysql-bin

binlog_format = ROW

binlog_expire_logs_seconds = 604800
```

Restart MySQL after changing settings where required.

Check binary log configuration:

```sql
SHOW VARIABLES LIKE 'log_bin';
```

Inspect available binary logs:

```sql
SHOW BINARY LOGS;
```

The binary log retention period must be long enough to preserve every log needed for the intended recovery window.

# 🗁 MySQL Backup and Binary Log Position

Create a full logical backup with binary log coordinates where supported by the chosen backup method.

Example:

```bash
mysqldump \
  -u root \
  -p \
  --single-transaction \
  --source-data=2 \
  --routines \
  --triggers \
  --events \
  company_db \
  > company_db.sql
```

`--source-data=2` records the binary log file and position as a commented SQL statement in supported MySQL versions.

This provides a starting point for replaying subsequent binary log events.

For older MySQL versions, the equivalent option may be named `--master-data`.

The backup and log position must correspond to the same consistent snapshot.

# 🗁 MySQL Restore Full Backup

Restore the original backup:

```bash
mysql \
  -u root \
  -p \
  company_db \
  < company_db.sql
```

The database now represents the state captured by the backup.

The next step is to replay the binary logs from the correct starting position.

# 🗁 MySQL Replay Binary Logs

Inspect available binary logs:

```bash
mysqlbinlog --base64-output=DECODE-ROWS -vv mysql-bin.000001
```

Replay binary logs up to a selected time:

```bash
mysqlbinlog \
  --stop-datetime="2026-11-27 10:14:00" \
  mysql-bin.000001 \
  mysql-bin.000002 \
  | mysql -u root -p
```

This is a simplified example.

In a real recovery operation:

* Start from the correct backup log coordinates.
* Include every required binary log in order.
* Avoid replaying transactions already represented by the restored backup.
* Verify the target time and transaction boundaries.
* Prevent application writes during recovery.

For complex incidents, transaction-level filtering or log inspection may be required to exclude a destructive operation.

# 🗁 MySQL GTID-Based Recovery

MySQL can also use Global Transaction Identifiers (GTIDs) to track transactions across servers.

A GTID identifies a transaction independently of a specific binary log file position.

GTID-based recovery can simplify transaction tracking and replication-related recovery operations.

However, GTID configuration and backup consistency must be handled correctly.

Binary log file positions and GTIDs are different recovery references; choose the appropriate method for the database environment.

# 🗁 MongoDB Point-in-Time Recovery

MongoDB replica sets maintain an operation log called the oplog.

The oplog records database operations replicated between replica-set members.

The oplog can support recovery workflows that reconstruct database state from a backup and subsequent operations.

A typical recovery process involves:

* Creating a consistent database backup.
* Preserving the required oplog history.
* Restoring the backup.
* Applying operations up to the desired recovery point.

MongoDB Database Tools provide `mongodump` with `--oplog` for certain replica-set backup workflows.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --oplog \
  --out=/backups/mongodb/
```

The option captures oplog information associated with the dump.

It has deployment and operational restrictions and is not a universal PITR solution for every MongoDB topology.

# 🗁 MongoDB Oplog Replay

A dump created with `mongodump --oplog` can be restored with oplog replay where the documented conditions are satisfied.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --oplogReplay \
  /backups/mongodb/
```

For a more precise recovery workflow, use supported MongoDB backup and continuous backup tooling capable of selecting a recovery point.

Replica-set oplog retention must cover the required recovery interval.

For sharded clusters, a consistent recovery point requires coordination across shards and the relevant cluster metadata. A single shard's oplog is not sufficient to establish a consistent cluster-wide recovery point.

# 🗁 Redis Recovery Considerations

Redis uses RDB snapshots and AOF persistence rather than a conventional SQL-style transaction log recovery workflow.

RDB provides snapshots of the dataset.

AOF records write operations that can be replayed during startup.

These mechanisms can recover Redis to a state represented by available persistence data.

However, they do not automatically provide arbitrary timestamp-based PITR equivalent to PostgreSQL or MySQL.

Applications requiring historical recovery may need additional mechanisms such as:

* Periodic external snapshots.
* Durable event logs.
* Application-level change history.
* Versioned records.
* Separate audit storage.

# 🗁 Recovery Target Selection

Selecting the correct recovery target is a critical part of PITR.

A target that is too early may discard valid transactions.

A target that is too late may include the destructive operation.

Recovery targets can be based on:

* Timestamp.
* Transaction ID.
* Log sequence number.
* Binary log position.
* GTID.
* Named restore point.
* Application event or audit marker.

When possible, identify the destructive transaction precisely instead of relying only on an approximate timestamp.

# 🗁 PITR Recovery Timeline

Consider a production database with the following history:

```text
09:00  Base backup completed
09:20  New customers registered
09:35  Orders created
09:50  Payments recorded
10:05  Incorrect bulk update executed
10:15  Problem detected
10:30  Recovery started
```

The desired recovery target is 10:04.

The recovery process should:

* Restore the 09:00 base backup.
* Replay all required logs after the base backup.
* Stop before the incorrect update.
* Validate important records and relationships.
* Promote or activate the recovered database.
* Reconcile any legitimate transactions that occurred after 10:04.

# 🗁 PITR and Data Loss

PITR reduces data loss, but it does not automatically preserve every transaction that occurred after the selected recovery point.

For example, restoring a database to 10:04 means legitimate transactions committed between 10:04 and 10:15 may also be absent.

Those transactions may need to be recovered separately from:

* Application logs.
* Audit tables.
* Event streams.
* Payment provider records.
* External transaction systems.
* Original source files.

PITR restores database state. It does not automatically reconstruct every business operation that occurred afterward.

# 🗁 PITR and Recovery Objectives

PITR should be designed around two important recovery objectives.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

An RPO of five minutes means the organization aims to limit data loss to no more than five minutes of transactions.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore service.

For example:

An RTO of thirty minutes means the organization aims to restore the service within thirty minutes.

| Objective | Question |
| --- | --- |
| RPO | How much data can we afford to lose? |
| RTO | How long can the service remain unavailable? |

Frequent log archiving and reliable backup infrastructure help reduce RPO.

Automation, tested recovery procedures, and adequate infrastructure help reduce RTO.

# 🗁 PITR Backup Retention

PITR depends on preserving a complete recovery chain.

A retention policy should consider:

* Base backup frequency.
* WAL or binary log retention.
* Oplog retention.
* Backup storage capacity.
* Required recovery window.
* Off-site backup copies.
* Log archival failures.
* Recovery testing frequency.

A base backup without its required logs may not support the intended recovery point.

Similarly, retaining logs without a suitable base backup does not guarantee recoverability.

# 🗁 PITR Security

Transaction logs may contain sensitive information or enough information to reconstruct sensitive database changes.

Protect both backups and logs.

Recommended controls:

* Encrypt archived transaction logs.
* Restrict access to backup storage.
* Use authenticated transfer.
* Protect backup credentials.
* Monitor archive failures.
* Separate production and recovery permissions.
* Maintain secure encryption key backups.
* Store recovery copies in separate failure domains.
* Audit recovery operations.

Recovery infrastructure should receive the same security attention as production database infrastructure.

# 🗁 Common PITR Mistakes

**Missing Transaction Logs**

A missing WAL segment or binary log can break the recovery chain.

**Incorrect Backup Position**

Replaying logs from the wrong starting point can skip transactions or attempt to replay changes already present in the restored backup.

**Incorrect Recovery Target**

An incorrect timestamp or log position may include unwanted changes or discard valid transactions.

**Insufficient Log Retention**

Required logs may be deleted before recovery is needed.

**Uncoordinated Sharded Recovery**

Restoring individual MongoDB shards to unrelated points can create an inconsistent cluster state.

**Ignoring Time Zones**

Recovery timestamps must use the correct time zone and timestamp semantics.

**No Recovery Testing**

An apparently healthy backup and archive system may still fail during actual restoration.

# 🗁 Practical Exercises

**Exercise: PostgreSQL WAL Archiving**

Configure PostgreSQL WAL archiving.

Create a base backup and verify that completed WAL segments reach the archive.

**Exercise: PostgreSQL Named Restore Point**

Create a named restore point before performing a test data modification.

Restore the database to that named point.

**Exercise: PostgreSQL Timestamp Recovery**

Create several records at known times.

Perform an incorrect update and recover the database to a moment before that update.

**Exercise: PostgreSQL Recovery Verification**

Inspect the restored records, constraints, and application queries.

Document the actual recovery time.

**Exercise: MySQL Binary Log Recovery**

Enable binary logging.

Create a full backup and record its binary log coordinates.

Insert and update records, then perform an incorrect deletion.

Restore the backup and replay binary logs up to the intended recovery point.

**Exercise: MySQL Transaction Inspection**

Use `mysqlbinlog` to inspect a binary log.

Identify the transaction associated with a test data modification.

**Exercise: MongoDB Oplog Backup**

Create a replica-set test environment.

Use `mongodump --oplog` under its supported conditions and restore using `mongorestore --oplogReplay`.

**Exercise: Recovery Objective Measurement**

Define an RPO and RTO for a test application.

Perform a recovery exercise and measure whether the targets are achieved.

**Exercise: Recovery Documentation**

Write a PITR runbook containing:

* Backup locations.
* Log archive locations.
* Recovery credentials.
* Recovery target selection.
* Restoration commands.
* Validation queries.
* Application cutover procedure.

# 🗁 Knowledge Check

1. What is Point-in-Time Recovery?
2. What are the two essential components of most PITR workflows?
3. Why is a base backup required?
4. What is the role of transaction logs?
5. How does PostgreSQL use WAL for PITR?
6. What does PostgreSQL `archive_command` do?
7. What is the purpose of `recovery.signal`?
8. What is the difference between `recovery_target_time` and `recovery_target_lsn`?
9. What is a PostgreSQL named restore point?
10. How does MySQL use binary logs for PITR?
11. Why must MySQL binary log coordinates match the backup snapshot?
12. What is a MySQL GTID?
13. How does MongoDB oplog support recovery?
14. Why is MongoDB sharded-cluster recovery more complicated?
15. What is the difference between RPO and RTO?
16. Why must transaction logs be retained alongside base backups?
17. What happens to legitimate transactions after the selected recovery point?
18. Why should PITR procedures be tested regularly?

# 🗁 Key Takeaways

* PITR restores a database to a selected point in its transaction history.
* It usually requires a base backup and all necessary transaction logs.
* PostgreSQL uses physical base backups and WAL archiving.
* MySQL uses full backups and binary log replay.
* MongoDB uses replica-set oplog history and supported backup workflows.
* Redis RDB and AOF persistence do not provide arbitrary timestamp-based PITR by themselves.
* Recovery targets can use timestamps, log positions, transaction identifiers, or named markers.
* Correct log retention is essential for maintaining a complete recovery chain.
* Restoring to an earlier point may remove legitimate transactions committed afterward.
* RPO measures acceptable data loss; RTO measures acceptable recovery duration.
* Recovery testing is necessary to validate both backup integrity and operational readiness.

# 🗁 Further Reading

* [PostgreSQL Documentation — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [PostgreSQL Documentation — Recovery Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html)
* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [MySQL Documentation — Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
* [MySQL Documentation — mysqlbinlog](https://dev.mysql.com/doc/refman/8.4/en/mysqlbinlog.html)
* [MySQL Documentation — Binary Logging](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)
* [MongoDB Documentation — Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [MongoDB Documentation — mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)

* [MongoDB Documentation — mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/)# 🗁 Point-in-Time Recovery (PITR)

Point-in-Time Recovery (PITR) is a database recovery technique that restores a database to a specific moment in time rather than simply restoring it to the state captured by a backup.

PITR is especially useful when a database experiences accidental data deletion, incorrect updates, application bugs, unauthorized modifications, or logical corruption.

Instead of losing all changes made after the last backup, administrators can combine a base backup with transaction logs to reconstruct the database up to a selected recovery point.

PITR is an important component of production database disaster recovery.

# 🗁 What Is Point-in-Time Recovery?

Point-in-Time Recovery allows a database administrator to recover database state up to a specific timestamp, transaction position, or log sequence number, depending on the database engine.

For example:

Suppose a database has the following events:

| Time | Event |
| --- | --- |
| 09:00 | Full backup completed |
| 09:30 | New customer created |
| 10:00 | Customer payment recorded |
| 10:15 | Incorrect DELETE executed |
| 10:30 | Problem discovered |

The administrator wants to restore the database to 10:14, immediately before the incorrect deletion.

With a suitable base backup and complete transaction logs, PITR can reconstruct the database to that recovery point.

# 🗁 How PITR Works

PITR generally combines two important components:

* A base backup representing an earlier database state.
* Transaction logs containing changes made after that backup.

A simplified workflow:

```text
+-------------------------+
| Base Backup             |
| 09:00                   |
+-------------------------+
             |
             v
+-------------------------+
| Transaction Logs        |
| 09:00 - 10:15           |
+-------------------------+
             |
             v
+-------------------------+
| Replay Valid Changes    |
| Up to 10:14             |
+-------------------------+
             |
             v
+-------------------------+
| Recovered Database      |
| State at 10:14          |
+-------------------------+
```

The database engine replays the required transaction logs and stops at the configured recovery target.

# 🗁 Why PITR Is Important

PITR provides more precise recovery than restoring a backup alone.

Common scenarios include:

**Accidental Data Deletion**

An administrator accidentally deletes important customer records.

PITR can restore the database to a moment before the deletion.

**Incorrect Data Updates**

An application executes an incorrect bulk update.

PITR can reconstruct the earlier database state.

**Application Bugs**

A software release introduces a bug that modifies database records incorrectly.

PITR can recover the database before the faulty operation.

**Unauthorized Database Changes**

An attacker modifies or deletes database information.

PITR can help recover a clean state before the destructive changes, provided the recovery point and backup chain are trustworthy.

**Database Corruption**

When logical corruption occurs, PITR can help reconstruct a database state before the corruption was introduced.

# 🗁 PITR vs Traditional Backup Restoration

| Feature | Traditional backup restoration | Point-in-time recovery |
| --- | --- | --- |
| Recovery source | Backup snapshot | Base backup plus required logs |
| Recovery point | Backup creation time | Selected point within retained log history |
| Recovery precision | Limited by backup frequency | Potentially much finer |
| Complexity | Usually simpler | More configuration and coordination |
| Log requirement | Not always | Essential |
| Typical use | Full database restoration | Recovering before a specific event |

A traditional backup provides a recovery baseline.

PITR extends that baseline by replaying changes up to a selected point.

# 🗁 Important PITR Concepts

**Base Backup**

A consistent backup from which recovery begins.

**Transaction Log**

A record of database changes used for recovery.

Examples include:

* PostgreSQL WAL.
* MySQL binary logs.
* MongoDB oplog.

**Recovery Target**

The timestamp, transaction position, or log position where recovery should stop.

**Log Retention**

The period during which required transaction logs remain available.

**Recovery Chain**

The base backup and all required logs needed to reach the desired recovery point.

**Recovery Timeline**

A database recovery history that can distinguish different recovery branches or histories, depending on the database engine.

# 🗁 PostgreSQL Point-in-Time Recovery

PostgreSQL supports PITR through physical base backups and archived WAL files.

A PostgreSQL recovery environment needs:

* A valid physical base backup.
* Required WAL files from the base backup's recovery starting point.
* Correct WAL archive configuration.
* A recovery target.
* A compatible PostgreSQL server environment.

# 🗁 PostgreSQL WAL Archiving Configuration

PostgreSQL uses the `archive_mode` and `archive_command` settings to archive completed WAL segments.

Example configuration:

```conf
wal_level = replica

archive_mode = on

archive_command = 'test ! -f /var/lib/postgresql/wal_archive/%f && cp %p /var/lib/postgresql/wal_archive/%f'
```

Create the archive directory:

```bash
sudo mkdir -p /var/lib/postgresql/wal_archive

sudo chown postgres:postgres /var/lib/postgresql/wal_archive

sudo chmod 700 /var/lib/postgresql/wal_archive
```

The `archive_command` receives:

* `%p`: Path to the completed WAL segment.
* `%f`: WAL filename.

The command must return a successful exit status only after the WAL file has been safely archived.

The example is suitable for understanding the mechanism. Production systems should use reliable storage, error handling, monitoring, and an appropriate archive strategy.

# 🗁 PostgreSQL Base Backup

Create a physical base backup:

```bash
pg_basebackup \
  -h localhost \
  -U replication_user \
  -D /backups/postgresql/base \
  -F plain \
  -X stream \
  -P
```

The backup provides the physical starting point for recovery.

WAL archiving must also preserve the logs required to advance the database beyond the base backup.

Streaming WAL during the base backup does not replace a properly maintained long-term WAL archive.

# 🗁 PostgreSQL Recovery Configuration

To restore a PostgreSQL cluster to a selected point in time:

* Stop the target PostgreSQL instance.
* Prepare an appropriate data directory.
* Restore the physical base backup.
* Configure WAL retrieval.
* Configure the recovery target.
* Create the recovery signal file.
* Start PostgreSQL and monitor recovery.

Modern PostgreSQL uses `recovery.signal` to request archive recovery.

Example recovery configuration:

```conf
restore_command = 'cp /var/lib/postgresql/wal_archive/%f %p'

recovery_target_time = '2026-11-27 10:14:00+06'

recovery_target_action = 'pause'
```

Create the signal file:

```bash
touch /var/lib/postgresql/18/main/recovery.signal
```

Start PostgreSQL:

```bash
sudo systemctl start postgresql
```

PostgreSQL retrieves required WAL files and replays changes until the configured recovery target is reached.

The example paths and timestamp must be adapted to the actual environment.

# 🗁 PostgreSQL Recovery Target Options

PostgreSQL supports several recovery target types.

**Recovery Target Time**

```conf
recovery_target_time = '2026-11-27 10:14:00+06'
```

Recovers to a specified timestamp.

**Recovery Target Name**

```conf
recovery_target_name = 'before_accidental_delete'
```

Recovers to a named restore point created earlier.

**Recovery Target LSN**

```conf
recovery_target_lsn = '0/5000000'
```

Recovers to a specified WAL log sequence number.

**Recovery Target XID**

```conf
recovery_target_xid = '123456'
```

Recovers to a specified transaction ID.

**Recovery Target Action**

```conf
recovery_target_action = 'pause'
```

Controls what PostgreSQL does after reaching the target.

Common choices include:

* `pause`: Pause recovery for inspection.
* `promote`: Promote the recovered instance.
* `shutdown`: Shut down after reaching the target.

PostgreSQL also supports `recovery_target_inclusive` to control whether recovery includes the transaction associated with the selected target boundary where applicable.

Recovery target semantics matter when recovering around a destructive transaction.

# 🗁 PostgreSQL Named Restore Points

PostgreSQL allows administrators to create named restore points.

Example:

```sql
SELECT pg_create_restore_point('before_application_deployment');
```

This creates a named recovery marker in the WAL stream.

Later, recovery can target that marker:

```conf
recovery_target_name = 'before_application_deployment'

recovery_target_action = 'pause'
```

Named restore points are particularly useful before risky operations such as:

* Database migrations.
* Large application deployments.
* Schema modifications.
* Bulk data updates.
* Maintenance operations.

A restore point does not create a backup by itself. A suitable base backup and required WAL must still be available.

# 🗁 PostgreSQL Recovery Verification

After reaching the recovery target, inspect the database before exposing it to applications.

Check database availability:

```bash
pg_isready
```

Connect to PostgreSQL:

```bash
psql -U postgres
```

Inspect databases:

```sql
SELECT datname
FROM pg_database;
```

Inspect important records:

```sql
SELECT *
FROM users
ORDER BY user_id;
```

Verify:

* Expected records are present.
* Unwanted changes are absent.
* Constraints remain valid.
* Application queries work.
* Database logs show successful recovery.
* The recovery target matches the intended point.

If recovery was paused for inspection, promote the instance only after the recovered state has been validated and the recovery plan is understood.

# 🗁 MySQL Point-in-Time Recovery

MySQL supports PITR through a database backup and binary logs.

Binary logs record database changes and can be replayed after restoring a suitable backup.

A typical recovery workflow:

```text
+--------------------------+
| Full MySQL Backup        |
| 09:00                    |
+--------------------------+
             |
             v
+--------------------------+
| Restore Full Backup      |
+--------------------------+
             |
             v
+--------------------------+
| Replay Binary Logs       |
| 09:00 - 10:14            |
+--------------------------+
             |
             v
+--------------------------+
| Recovered Database       |
+--------------------------+
```

# 🗁 MySQL Binary Log Configuration

Enable binary logging in the MySQL configuration.

Example:

```ini
[mysqld]

server_id = 1

log_bin = mysql-bin

binlog_format = ROW

binlog_expire_logs_seconds = 604800
```

Restart MySQL after changing settings where required.

Check binary log configuration:

```sql
SHOW VARIABLES LIKE 'log_bin';
```

Inspect available binary logs:

```sql
SHOW BINARY LOGS;
```

The binary log retention period must be long enough to preserve every log needed for the intended recovery window.

# 🗁 MySQL Backup and Binary Log Position

Create a full logical backup with binary log coordinates where supported by the chosen backup method.

Example:

```bash
mysqldump \
  -u root \
  -p \
  --single-transaction \
  --source-data=2 \
  --routines \
  --triggers \
  --events \
  company_db \
  > company_db.sql
```

`--source-data=2` records the binary log file and position as a commented SQL statement in supported MySQL versions.

This provides a starting point for replaying subsequent binary log events.

For older MySQL versions, the equivalent option may be named `--master-data`.

The backup and log position must correspond to the same consistent snapshot.

# 🗁 MySQL Restore Full Backup

Restore the original backup:

```bash
mysql \
  -u root \
  -p \
  company_db \
  < company_db.sql
```

The database now represents the state captured by the backup.

The next step is to replay the binary logs from the correct starting position.

# 🗁 MySQL Replay Binary Logs

Inspect available binary logs:

```bash
mysqlbinlog --base64-output=DECODE-ROWS -vv mysql-bin.000001
```

Replay binary logs up to a selected time:

```bash
mysqlbinlog \
  --stop-datetime="2026-11-27 10:14:00" \
  mysql-bin.000001 \
  mysql-bin.000002 \
  | mysql -u root -p
```

This is a simplified example.

In a real recovery operation:

* Start from the correct backup log coordinates.
* Include every required binary log in order.
* Avoid replaying transactions already represented by the restored backup.
* Verify the target time and transaction boundaries.
* Prevent application writes during recovery.

For complex incidents, transaction-level filtering or log inspection may be required to exclude a destructive operation.

# 🗁 MySQL GTID-Based Recovery

MySQL can also use Global Transaction Identifiers (GTIDs) to track transactions across servers.

A GTID identifies a transaction independently of a specific binary log file position.

GTID-based recovery can simplify transaction tracking and replication-related recovery operations.

However, GTID configuration and backup consistency must be handled correctly.

Binary log file positions and GTIDs are different recovery references; choose the appropriate method for the database environment.

# 🗁 MongoDB Point-in-Time Recovery

MongoDB replica sets maintain an operation log called the oplog.

The oplog records database operations replicated between replica-set members.

The oplog can support recovery workflows that reconstruct database state from a backup and subsequent operations.

A typical recovery process involves:

* Creating a consistent database backup.
* Preserving the required oplog history.
* Restoring the backup.
* Applying operations up to the desired recovery point.

MongoDB Database Tools provide `mongodump` with `--oplog` for certain replica-set backup workflows.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --oplog \
  --out=/backups/mongodb/
```

The option captures oplog information associated with the dump.

It has deployment and operational restrictions and is not a universal PITR solution for every MongoDB topology.

# 🗁 MongoDB Oplog Replay

A dump created with `mongodump --oplog` can be restored with oplog replay where the documented conditions are satisfied.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --oplogReplay \
  /backups/mongodb/
```

For a more precise recovery workflow, use supported MongoDB backup and continuous backup tooling capable of selecting a recovery point.

Replica-set oplog retention must cover the required recovery interval.

For sharded clusters, a consistent recovery point requires coordination across shards and the relevant cluster metadata. A single shard's oplog is not sufficient to establish a consistent cluster-wide recovery point.

# 🗁 Redis Recovery Considerations

Redis uses RDB snapshots and AOF persistence rather than a conventional SQL-style transaction log recovery workflow.

RDB provides snapshots of the dataset.

AOF records write operations that can be replayed during startup.

These mechanisms can recover Redis to a state represented by available persistence data.

However, they do not automatically provide arbitrary timestamp-based PITR equivalent to PostgreSQL or MySQL.

Applications requiring historical recovery may need additional mechanisms such as:

* Periodic external snapshots.
* Durable event logs.
* Application-level change history.
* Versioned records.
* Separate audit storage.

# 🗁 Recovery Target Selection

Selecting the correct recovery target is a critical part of PITR.

A target that is too early may discard valid transactions.

A target that is too late may include the destructive operation.

Recovery targets can be based on:

* Timestamp.
* Transaction ID.
* Log sequence number.
* Binary log position.
* GTID.
* Named restore point.
* Application event or audit marker.

When possible, identify the destructive transaction precisely instead of relying only on an approximate timestamp.

# 🗁 PITR Recovery Timeline

Consider a production database with the following history:

```text
09:00  Base backup completed
09:20  New customers registered
09:35  Orders created
09:50  Payments recorded
10:05  Incorrect bulk update executed
10:15  Problem detected
10:30  Recovery started
```

The desired recovery target is 10:04.

The recovery process should:

* Restore the 09:00 base backup.
* Replay all required logs after the base backup.
* Stop before the incorrect update.
* Validate important records and relationships.
* Promote or activate the recovered database.
* Reconcile any legitimate transactions that occurred after 10:04.

# 🗁 PITR and Data Loss

PITR reduces data loss, but it does not automatically preserve every transaction that occurred after the selected recovery point.

For example, restoring a database to 10:04 means legitimate transactions committed between 10:04 and 10:15 may also be absent.

Those transactions may need to be recovered separately from:

* Application logs.
* Audit tables.
* Event streams.
* Payment provider records.
* External transaction systems.
* Original source files.

PITR restores database state. It does not automatically reconstruct every business operation that occurred afterward.

# 🗁 PITR and Recovery Objectives

PITR should be designed around two important recovery objectives.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

An RPO of five minutes means the organization aims to limit data loss to no more than five minutes of transactions.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore service.

For example:

An RTO of thirty minutes means the organization aims to restore the service within thirty minutes.

| Objective | Question |
| --- | --- |
| RPO | How much data can we afford to lose? |
| RTO | How long can the service remain unavailable? |

Frequent log archiving and reliable backup infrastructure help reduce RPO.

Automation, tested recovery procedures, and adequate infrastructure help reduce RTO.

# 🗁 PITR Backup Retention

PITR depends on preserving a complete recovery chain.

A retention policy should consider:

* Base backup frequency.
* WAL or binary log retention.
* Oplog retention.
* Backup storage capacity.
* Required recovery window.
* Off-site backup copies.
* Log archival failures.
* Recovery testing frequency.

A base backup without its required logs may not support the intended recovery point.

Similarly, retaining logs without a suitable base backup does not guarantee recoverability.

# 🗁 PITR Security

Transaction logs may contain sensitive information or enough information to reconstruct sensitive database changes.

Protect both backups and logs.

Recommended controls:

* Encrypt archived transaction logs.
* Restrict access to backup storage.
* Use authenticated transfer.
* Protect backup credentials.
* Monitor archive failures.
* Separate production and recovery permissions.
* Maintain secure encryption key backups.
* Store recovery copies in separate failure domains.
* Audit recovery operations.

Recovery infrastructure should receive the same security attention as production database infrastructure.

# 🗁 Common PITR Mistakes

**Missing Transaction Logs**

A missing WAL segment or binary log can break the recovery chain.

**Incorrect Backup Position**

Replaying logs from the wrong starting point can skip transactions or attempt to replay changes already present in the restored backup.

**Incorrect Recovery Target**

An incorrect timestamp or log position may include unwanted changes or discard valid transactions.

**Insufficient Log Retention**

Required logs may be deleted before recovery is needed.

**Uncoordinated Sharded Recovery**

Restoring individual MongoDB shards to unrelated points can create an inconsistent cluster state.

**Ignoring Time Zones**

Recovery timestamps must use the correct time zone and timestamp semantics.

**No Recovery Testing**

An apparently healthy backup and archive system may still fail during actual restoration.

# 🗁 Practical Exercises

**Exercise: PostgreSQL WAL Archiving**

Configure PostgreSQL WAL archiving.

Create a base backup and verify that completed WAL segments reach the archive.

**Exercise: PostgreSQL Named Restore Point**

Create a named restore point before performing a test data modification.

Restore the database to that named point.

**Exercise: PostgreSQL Timestamp Recovery**

Create several records at known times.

Perform an incorrect update and recover the database to a moment before that update.

**Exercise: PostgreSQL Recovery Verification**

Inspect the restored records, constraints, and application queries.

Document the actual recovery time.

**Exercise: MySQL Binary Log Recovery**

Enable binary logging.

Create a full backup and record its binary log coordinates.

Insert and update records, then perform an incorrect deletion.

Restore the backup and replay binary logs up to the intended recovery point.

**Exercise: MySQL Transaction Inspection**

Use `mysqlbinlog` to inspect a binary log.

Identify the transaction associated with a test data modification.

**Exercise: MongoDB Oplog Backup**

Create a replica-set test environment.

Use `mongodump --oplog` under its supported conditions and restore using `mongorestore --oplogReplay`.

**Exercise: Recovery Objective Measurement**

Define an RPO and RTO for a test application.

Perform a recovery exercise and measure whether the targets are achieved.

**Exercise: Recovery Documentation**

Write a PITR runbook containing:

* Backup locations.
* Log archive locations.
* Recovery credentials.
* Recovery target selection.
* Restoration commands.
* Validation queries.
* Application cutover procedure.

# 🗁 Knowledge Check

1. What is Point-in-Time Recovery?
2. What are the two essential components of most PITR workflows?
3. Why is a base backup required?
4. What is the role of transaction logs?
5. How does PostgreSQL use WAL for PITR?
6. What does PostgreSQL `archive_command` do?
7. What is the purpose of `recovery.signal`?
8. What is the difference between `recovery_target_time` and `recovery_target_lsn`?
9. What is a PostgreSQL named restore point?
10. How does MySQL use binary logs for PITR?
11. Why must MySQL binary log coordinates match the backup snapshot?
12. What is a MySQL GTID?
13. How does MongoDB oplog support recovery?
14. Why is MongoDB sharded-cluster recovery more complicated?
15. What is the difference between RPO and RTO?
16. Why must transaction logs be retained alongside base backups?
17. What happens to legitimate transactions after the selected recovery point?
18. Why should PITR procedures be tested regularly?

# 🗁 Key Takeaways

* PITR restores a database to a selected point in its transaction history.
* It usually requires a base backup and all necessary transaction logs.
* PostgreSQL uses physical base backups and WAL archiving.
* MySQL uses full backups and binary log replay.
* MongoDB uses replica-set oplog history and supported backup workflows.
* Redis RDB and AOF persistence do not provide arbitrary timestamp-based PITR by themselves.
* Recovery targets can use timestamps, log positions, transaction identifiers, or named markers.
* Correct log retention is essential for maintaining a complete recovery chain.
* Restoring to an earlier point may remove legitimate transactions committed afterward.
* RPO measures acceptable data loss; RTO measures acceptable recovery duration.
* Recovery testing is necessary to validate both backup integrity and operational readiness.

# 🗁 Further Reading

* [PostgreSQL Documentation — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [PostgreSQL Documentation — Recovery Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html)
* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [MySQL Documentation — Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
* [MySQL Documentation — mysqlbinlog](https://dev.mysql.com/doc/refman/8.4/en/mysqlbinlog.html)
* [MySQL Documentation — Binary Logging](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)
* [MongoDB Documentation — Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [MongoDB Documentation — mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
* [MongoDB Documentation — mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/)
