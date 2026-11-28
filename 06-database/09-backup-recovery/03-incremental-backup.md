# Incremental Database Backup

Incremental backup is a backup strategy that copies only the data changes made since a previous backup.

Instead of repeatedly copying an entire database, incremental backups preserve changes between backup operations.

This approach can significantly reduce backup storage requirements, network traffic, and backup duration, especially for large databases with relatively small daily changes.

However, incremental backup introduces additional recovery complexity because restoring the latest database state may require a full backup followed by multiple incremental backups in the correct sequence.

Database administrators must understand incremental backup chains, backup dependencies, recovery procedures, and transaction-log handling before implementing this strategy.

# 🗁 What Is Incremental Backup?

An incremental backup captures changes made since the previous backup in the backup chain.

The previous backup may be a full backup or another incremental backup.

Example:

```text
Monday:
    Full Backup
    Database: 100 GB

Tuesday:
    Incremental Backup
    Changes: 5 GB

Wednesday:
    Incremental Backup
    Changes: 3 GB

Thursday:
    Incremental Backup
    Changes: 4 GB
```

Instead of storing three additional 100 GB full backups, the system stores only the changes captured by each incremental backup.

The actual storage reduction depends on the database engine, backup method, compression, and change volume.

# 🗁 How Incremental Backup Works

A typical incremental backup process begins with a full backup.

Subsequent backup operations capture changes since the previous backup.

```text
                Full Backup
                     |
                     v
              Incremental 1
                     |
                     v
              Incremental 2
                     |
                     v
              Incremental 3
                     |
                     v
              Incremental 4
```

Each incremental backup depends on the preceding recovery state.

For example:

* Incremental 1 contains changes after the full backup.
* Incremental 2 contains changes after Incremental 1.
* Incremental 3 contains changes after Incremental 2.
* Incremental 4 contains changes after Incremental 3.

If the latest state must be restored, the recovery process generally needs the full backup and every required incremental backup in sequence.

# 🗁 Full Backup vs Incremental Backup

| Feature | Full backup | Incremental backup |
| --- | --- | --- |
| Data copied | Entire selected scope | Changes since previous backup |
| Backup duration | Usually longer | Usually shorter |
| Storage consumption | Higher | Usually lower |
| Restoration complexity | Relatively simple | Requires backup chain |
| Dependency | Independent for its scope | Depends on preceding recovery state |
| Backup frequency | Often less frequent | Often more frequent |

Full and incremental backups are commonly combined rather than treated as competing approaches.

# 🗁 Incremental Backup vs Differential Backup

Incremental and differential backups both reduce the amount of data copied compared with repeated full backups.

Their reference points differ.

**Incremental Backup**

Copies changes since the previous backup.

**Differential Backup**

Copies changes since the most recent full backup.

Example:

```text
Day 1:
    Full Backup

Day 2:
    Incremental: Changes since Day 1

Day 3:
    Incremental: Changes since Day 2

Day 4:
    Incremental: Changes since Day 3
```

Differential example:

```text
Day 1:
    Full Backup

Day 2:
    Differential: Changes since Day 1

Day 3:
    Differential: Changes since Day 1

Day 4:
    Differential: Changes since Day 1
```

Comparison:

| Feature | Incremental | Differential |
| --- | --- | --- |
| Reference point | Previous backup | Latest full backup |
| Backup size | Usually smaller | Grows after each full backup |
| Backup chain | Requires preceding increments | Requires full plus latest differential |
| Restore complexity | Higher | Usually lower |
| Storage usage | Usually lower | Usually higher |

# 🗁 Incremental Backup Architecture

A typical architecture contains:

* Production database.
* Initial full backup.
* Incremental backup process.
* Backup metadata.
* Backup storage.
* Recovery process.

```text
+----------------------+
| Production Database  |
+----------------------+
           |
           v
+----------------------+
| Initial Full Backup  |
+----------------------+
           |
           v
+----------------------+
| Change Detection     |
+----------------------+
           |
           v
+----------------------+
| Incremental Backup   |
+----------------------+
           |
           v
+----------------------+
| Backup Repository    |
+----------------------+
           |
           v
+----------------------+
| Recovery Process     |
+----------------------+
```

Change detection depends on the database engine and backup technology.

Possible mechanisms include:

* Write-ahead logs.
* Transaction logs.
* Binary logs.
* Oplogs.
* Filesystem snapshots.
* Changed-block tracking.
* Backup-tool metadata.

Not every database provides the same native incremental backup mechanism.

# 🗁 PostgreSQL Incremental Backup Concepts

PostgreSQL traditionally uses base backups and WAL archiving to support physical recovery.

PostgreSQL WAL records database changes.

A base backup provides the starting database state, while the required WAL records allow PostgreSQL to recover changes made after the base backup began.

This is not identical to a conventional file-level incremental backup.

PostgreSQL also supports incremental physical backups in newer releases, using backup manifests and incremental backup functionality.

The exact capabilities depend on the PostgreSQL version and the backup tools available.

# 🗁 PostgreSQL WAL-Based Recovery

Write-Ahead Logging is central to PostgreSQL's recovery architecture.

Before modified data pages are written to their final storage locations, the corresponding WAL records are written according to PostgreSQL's durability rules.

A backup strategy can preserve WAL files so that database changes can be replayed during recovery.

Conceptual workflow:

```text
PostgreSQL Database
        |
        v
   Base Backup
        |
        v
     WAL Files
        |
        v
  WAL Archiving
        |
        v
  Backup Storage
        |
        v
  Recovery Process
```

A base backup and its required WAL records can support point-in-time recovery.

WAL archiving does not mean that every archived WAL segment is a standalone incremental database backup. PostgreSQL replays the WAL against an appropriate base backup.

# 🗁 PostgreSQL WAL Archiving Configuration

A basic PostgreSQL WAL archiving configuration may look like this:

```conf
wal_level = replica

archive_mode = on

archive_command = 'test ! -f /backups/wal/%f && cp %p /backups/wal/%f'
```

Configuration explanations:

| Setting | Purpose |
| --- | --- |
| `wal_level` | Determines the amount of information written to WAL |
| `archive_mode` | Enables WAL archiving |
| `archive_command` | Defines how completed WAL segments are archived |

After changing settings that require a server restart, restart PostgreSQL as appropriate.

Verify the configuration:

```sql
SHOW wal_level;

SHOW archive_mode;

SHOW archive_command;
```

Inspect archiver statistics:

```sql
SELECT
    archived_count,
    last_archived_wal,
    last_archived_time,
    failed_count,
    last_failed_wal,
    last_failed_time
FROM pg_stat_archiver;
```

A production archive command should handle permissions, destination availability, reliable transfer, duplicate files, monitoring, and failure recovery.

If archiving fails, PostgreSQL may retain WAL files in `pg_wal`, potentially causing storage pressure.

# 🗁 PostgreSQL Base Backup

A physical base backup establishes the starting state for WAL-based recovery.

Example:

```bash
pg_basebackup \
  -U replication_user \
  -D /backups/postgres/base \
  -Fp \
  -Xs \
  -P
```

The `-Xs` option streams the required WAL during the backup operation.

The resulting base backup can be used as the starting point for recovery.

The WAL archive must preserve the additional WAL required to reach the desired recovery point.

# 🗁 PostgreSQL Incremental Physical Backups

Newer PostgreSQL versions support incremental physical backup workflows.

These use backup manifests to identify changed blocks relative to a previous backup.

A simplified workflow is:

```text
Full Base Backup
       |
       v
Incremental Backup 1
       |
       v
Incremental Backup 2
       |
       v
Incremental Backup 3
```

The PostgreSQL backup utilities provide functionality for creating and merging incremental backups.

For example, supported `pg_basebackup` versions provide incremental backup options, and `pg_combinebackup` can combine the required backup sets into a usable full backup.

Conceptual command:

```bash
pg_basebackup \
  -U replication_user \
  -D /backups/postgres/incremental_1 \
  --incremental=/backups/postgres/base/backup_manifest \
  -Fp \
  -Xs \
  -P
```

The exact options and supported combinations depend on the installed PostgreSQL version.

To combine a base backup and incremental backups:

```bash
pg_combinebackup \
  /backups/postgres/base \
  /backups/postgres/incremental_1 \
  /backups/postgres/incremental_2 \
  -o /backups/postgres/combined
```

The resulting combined backup can then be used in a physical recovery workflow.

Do not assume that copying a few changed database files manually is equivalent to a supported PostgreSQL incremental backup.

Always preserve backup manifests and the WAL required by the selected recovery process.

# 🗁 MySQL Incremental Backup Concepts

MySQL commonly supports incremental recovery through binary logs and physical backup tooling.

Binary logs record database changes after they are enabled.

They can be replayed after restoring an appropriate full backup.

Example configuration concepts:

```ini
[mysqld]
server-id=1
log_bin=mysql-bin
binlog_format=ROW
```

Restart MySQL when required by the configuration change.

Inspect binary log files:

```sql
SHOW BINARY LOGS;
```

Inspect the current binary log position:

```sql
SHOW MASTER STATUS;
```

The exact command name and available fields depend on the MySQL version. Modern MySQL versions also provide source terminology through commands such as `SHOW BINARY LOG STATUS`.

A full backup establishes the initial state.

Binary logs preserve subsequent database changes for recovery.

# 🗁 MySQL Binary Log-Based Recovery

A typical recovery workflow is:

```text
Full MySQL Backup
        |
        v
Restore Full Backup
        |
        v
Replay Binary Logs
        |
        v
Recovered Database
```

Binary logs can be inspected with:

```bash
mysqlbinlog mysql-bin.000001
```

They can be applied to a restored database:

```bash
mysqlbinlog mysql-bin.000001 | mysql -u root -p
```

Multiple binary log files may need to be replayed in their correct order.

For production recovery, account for the exact backup coordinates, GTID information when used, transaction boundaries, and the desired recovery point.

Binary logs are not automatically a standalone replacement for a full database backup.

# 🗁 MongoDB Incremental Backup Concepts

MongoDB supports backup workflows that can preserve changes through the oplog.

The oplog is a capped collection used by replica-set members to record operations that modify data.

A replica-set backup strategy may combine:

* A consistent database backup.
* Oplog records covering changes during or after the backup.
* Required replica-set metadata.
* Recovery procedures that apply the captured operations.

MongoDB backup tools and managed backup services provide different approaches.

A normal `mongodump` operation is a logical export, not automatically a conventional incremental backup.

For a supported replica-set dump, `mongodump --oplog` can capture oplog entries for a consistent point-in-time dump under its documented conditions.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --oplog \
  --out=/backups/mongodb/full/
```

The resulting backup can be restored with the appropriate oplog replay procedure.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --oplogReplay \
  /backups/mongodb/full/
```

This approach should not be confused with a general-purpose daily incremental backup chain.

For large production deployments, use backup tooling designed for the topology and consistency requirements.

# 🗁 Redis Incremental Backup Concepts

Redis persistence mechanisms are different from traditional relational database incremental backup systems.

Redis supports:

* RDB snapshots.
* AOF persistence.
* Replication.

RDB snapshots represent point-in-time dataset copies.

AOF records write operations that can be replayed.

AOF can preserve changes between snapshots in a recovery-oriented sense, but it is not automatically equivalent to a conventional incremental backup chain.

Redis deployments requiring incremental backup retention should use a carefully designed backup process that preserves the necessary RDB or AOF components and their metadata.

Never copy active multipart AOF files independently without accounting for the manifest and consistency requirements.

# 🗁 Incremental Backup Chain

An incremental backup chain is the sequence of backups required to reconstruct a particular database state.

Example:

```text
Full Backup
    |
    v
Incremental A
    |
    v
Incremental B
    |
    v
Incremental C
```

To recover the latest state, the system may need every required component in this chain.

If Incremental B is missing, the recovery process may not be able to apply Incremental C correctly.

The exact dependency rules vary by backup technology.

Some systems support synthetic full backups, merging, or other mechanisms that reduce chain dependencies.

# 🗁 Incremental Backup Recovery Process

A typical recovery workflow consists of:

* Identify the latest valid full backup.
* Identify all required incremental backups.
* Verify backup integrity.
* Restore the full backup.
* Apply incremental backups in the correct order.
* Replay required transaction logs when applicable.
* Validate the resulting database.
* Reconnect applications after recovery approval.

Example:

```text
Available backups:

Monday:
    Full Backup

Tuesday:
    Incremental 1

Wednesday:
    Incremental 2

Thursday:
    Incremental 3

Recovery target:
    Thursday

Required sequence:

Monday Full
      |
      v
Tuesday Incremental
      |
      v
Wednesday Incremental
      |
      v
Thursday Incremental
      |
      v
Recovered Database
```

For WAL- or binary-log-based recovery, the transaction-log replay procedure is specific to the database engine.

# 🗁 Incremental Backup Scheduling

Incremental backups are commonly scheduled more frequently than full backups.

Example:

| Day | Backup |
| --- | --- |
| Sunday | Full |
| Monday | Incremental |
| Tuesday | Incremental |
| Wednesday | Incremental |
| Thursday | Incremental |
| Friday | Incremental |
| Saturday | Incremental |

A new full backup may be created periodically to reduce recovery-chain length.

The schedule should account for:

* Database change volume.
* Backup window.
* Storage capacity.
* Recovery complexity.
* RPO.
* RTO.
* Backup verification frequency.

# 🗁 Incremental Backup Storage Requirements

Incremental backups usually require less storage than repeated full backups.

However, storage planning must account for the complete backup chain.

Example:

| Backup | Example size |
| --- | ---: |
| Full backup | 100 GB |
| Incremental 1 | 5 GB |
| Incremental 2 | 3 GB |
| Incremental 3 | 4 GB |
| Incremental 4 | 6 GB |

Total backup storage:

\[
100 + 5 + 3 + 4 + 6 = 118\text{ GB}
\]

This example assumes that each backup stores a non-overlapping set of changes.

Actual storage consumption depends on the backup implementation, compression, metadata, changed blocks, and retained backup generations.

# 🗁 Advantages of Incremental Backup

* Reduces repeated data copying.
* Usually requires less storage than repeated full backups.
* Can shorten daily backup windows.
* Reduces network transfer requirements.
* Supports frequent recovery points.
* Works well for large databases with relatively low daily change volume.
* Can integrate with transaction-log recovery.

# 🗁 Disadvantages of Incremental Backup

* Restoration can require multiple backup components.
* Missing backup files can break a recovery chain.
* Recovery procedures are more complex.
* Backup metadata must be preserved.
* Chain management requires careful automation.
* Verification must account for dependencies.
* Recovery time can increase when many increments must be applied.

# 🗁 Incremental Backup Best Practices

* Maintain a valid full backup as the recovery baseline.
* Monitor every incremental backup operation.
* Preserve all required backup metadata.
* Verify backup dependencies.
* Store backups independently of production infrastructure.
* Encrypt backup files and transfer channels.
* Test complete restoration chains regularly.
* Create new full backups according to recovery requirements.
* Monitor transaction-log archiving and storage usage.
* Document recovery procedures.
* Avoid deleting backup files that are still required by retained recovery points.
* Measure actual restore time against the RTO.

# 🗁 Common Incremental Backup Mistakes

**Deleting a Required Incremental Backup**

Removing an intermediate backup may make later recovery points unusable.

**Confusing WAL Archiving with Conventional Incremental Backups**

Transaction logs record database changes but are not necessarily standalone incremental database images.

**Not Preserving Backup Metadata**

Backup manifests and related metadata may be necessary to combine or restore incremental backups.

**Ignoring Log Retention**

A base backup may be useless for the desired recovery point if required transaction logs have expired.

**Not Testing Recovery Chains**

Individual backup files may appear healthy while the complete restoration sequence fails.

**Using Incompatible Backup Versions**

Some backup formats and incremental mechanisms have version-specific compatibility requirements.

**Ignoring Backup Storage Growth**

Frequent incremental backups and retained recovery chains still consume storage.

# 🗁 Practical Exercises

**Exercise: Design an Incremental Backup Schedule**

Create a weekly schedule with one full backup and six incremental backups.

Explain how the schedule affects storage consumption and restoration complexity.

**Exercise: Compare Incremental and Differential Backups**

Calculate the backup storage required for both strategies using the same database change volume.

**Exercise: PostgreSQL WAL Archiving**

Configure a PostgreSQL test server to archive WAL files.

Inspect the archiver statistics and verify that WAL files reach the backup destination.

**Exercise: PostgreSQL Incremental Backup**

Using a PostgreSQL version that supports incremental physical backups, create a full backup and subsequent incremental backups.

Combine them with `pg_combinebackup`.

Verify the resulting backup through a recovery test.

**Exercise: MySQL Binary Log Recovery**

Create a full MySQL backup and preserve binary logs.

Restore the backup and replay the logs into a test database.

**Exercise: MongoDB Oplog Backup**

Create a supported replica-set dump using `mongodump --oplog`.

Restore it using the appropriate oplog replay procedure.

**Exercise: Recovery Chain Failure**

Simulate a missing incremental backup.

Determine whether later recovery points can still be reconstructed.

**Exercise: Backup Monitoring**

Create monitoring rules that detect missing incremental backups, failed log archiving, and backup-chain inconsistencies.

# 🗁 Knowledge Check

1. What is an incremental backup?
2. How does incremental backup differ from full backup?
3. What is the difference between incremental and differential backups?
4. Why does an incremental backup usually depend on an earlier backup?
5. What is an incremental backup chain?
6. Why is a missing intermediate backup potentially dangerous?
7. What role does PostgreSQL WAL play in recovery?
8. How does PostgreSQL `pg_basebackup` establish a recovery starting point?
9. What is the purpose of `pg_combinebackup`?
10. How do MySQL binary logs support recovery?
11. What is the MongoDB oplog?
12. Why is a normal `mongodump` not automatically an incremental backup?
13. Why should backup metadata be preserved?
14. How can incremental backups reduce backup storage requirements?
15. Why must the complete recovery chain be tested?

# 🗁 Key Takeaways

* Incremental backups copy changes since a previous backup.
* They reduce repeated data copying and often lower storage consumption.
* A full backup usually provides the starting point for an incremental recovery chain.
* Incremental recovery may require several backups in the correct sequence.
* PostgreSQL uses WAL for crash recovery and point-in-time recovery, and newer versions support incremental physical backup workflows.
* MySQL binary logs preserve changes for recovery after a suitable full backup.
* MongoDB oplog-based backup workflows can preserve changes across supported replica-set backup operations.
* Redis AOF and RDB persistence should not be confused with conventional incremental backup chains.
* Backup metadata and transaction logs are essential recovery dependencies.
* Regular restoration tests verify that incremental backup chains are usable.

# 🗁 Further Reading

* [PostgreSQL Documentation — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL Documentation — pg_combinebackup](https://www.postgresql.org/docs/current/app-pgcombinebackup.html)
* [MySQL Documentation — Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
* [MySQL Documentation — Binary Log](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)
* [MongoDB Documentation — mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
* [MongoDB Documentation — Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)

* [Redis Documentation — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)# 🗁 Incremental Database Backup

Incremental backup is a backup strategy that copies only the data changes made since a previous backup.

Instead of repeatedly copying an entire database, incremental backups preserve changes between backup operations.

This approach can significantly reduce backup storage requirements, network traffic, and backup duration, especially for large databases with relatively small daily changes.

However, incremental backup introduces additional recovery complexity because restoring the latest database state may require a full backup followed by multiple incremental backups in the correct sequence.

Database administrators must understand incremental backup chains, backup dependencies, recovery procedures, and transaction-log handling before implementing this strategy.

# 🗁 What Is Incremental Backup?

An incremental backup captures changes made since the previous backup in the backup chain.

The previous backup may be a full backup or another incremental backup.

Example:

```text
Monday:
    Full Backup
    Database: 100 GB

Tuesday:
    Incremental Backup
    Changes: 5 GB

Wednesday:
    Incremental Backup
    Changes: 3 GB

Thursday:
    Incremental Backup
    Changes: 4 GB
```

Instead of storing three additional 100 GB full backups, the system stores only the changes captured by each incremental backup.

The actual storage reduction depends on the database engine, backup method, compression, and change volume.

# 🗁 How Incremental Backup Works

A typical incremental backup process begins with a full backup.

Subsequent backup operations capture changes since the previous backup.

```text
                Full Backup
                     |
                     v
              Incremental 1
                     |
                     v
              Incremental 2
                     |
                     v
              Incremental 3
                     |
                     v
              Incremental 4
```

Each incremental backup depends on the preceding recovery state.

For example:

* Incremental 1 contains changes after the full backup.
* Incremental 2 contains changes after Incremental 1.
* Incremental 3 contains changes after Incremental 2.
* Incremental 4 contains changes after Incremental 3.

If the latest state must be restored, the recovery process generally needs the full backup and every required incremental backup in sequence.

# 🗁 Full Backup vs Incremental Backup

| Feature | Full backup | Incremental backup |
| --- | --- | --- |
| Data copied | Entire selected scope | Changes since previous backup |
| Backup duration | Usually longer | Usually shorter |
| Storage consumption | Higher | Usually lower |
| Restoration complexity | Relatively simple | Requires backup chain |
| Dependency | Independent for its scope | Depends on preceding recovery state |
| Backup frequency | Often less frequent | Often more frequent |

Full and incremental backups are commonly combined rather than treated as competing approaches.

# 🗁 Incremental Backup vs Differential Backup

Incremental and differential backups both reduce the amount of data copied compared with repeated full backups.

Their reference points differ.

**Incremental Backup**

Copies changes since the previous backup.

**Differential Backup**

Copies changes since the most recent full backup.

Example:

```text
Day 1:
    Full Backup

Day 2:
    Incremental: Changes since Day 1

Day 3:
    Incremental: Changes since Day 2

Day 4:
    Incremental: Changes since Day 3
```

Differential example:

```text
Day 1:
    Full Backup

Day 2:
    Differential: Changes since Day 1

Day 3:
    Differential: Changes since Day 1

Day 4:
    Differential: Changes since Day 1
```

Comparison:

| Feature | Incremental | Differential |
| --- | --- | --- |
| Reference point | Previous backup | Latest full backup |
| Backup size | Usually smaller | Grows after each full backup |
| Backup chain | Requires preceding increments | Requires full plus latest differential |
| Restore complexity | Higher | Usually lower |
| Storage usage | Usually lower | Usually higher |

# 🗁 Incremental Backup Architecture

A typical architecture contains:

* Production database.
* Initial full backup.
* Incremental backup process.
* Backup metadata.
* Backup storage.
* Recovery process.

```text
+----------------------+
| Production Database  |
+----------------------+
           |
           v
+----------------------+
| Initial Full Backup  |
+----------------------+
           |
           v
+----------------------+
| Change Detection     |
+----------------------+
           |
           v
+----------------------+
| Incremental Backup   |
+----------------------+
           |
           v
+----------------------+
| Backup Repository    |
+----------------------+
           |
           v
+----------------------+
| Recovery Process     |
+----------------------+
```

Change detection depends on the database engine and backup technology.

Possible mechanisms include:

* Write-ahead logs.
* Transaction logs.
* Binary logs.
* Oplogs.
* Filesystem snapshots.
* Changed-block tracking.
* Backup-tool metadata.

Not every database provides the same native incremental backup mechanism.

# 🗁 PostgreSQL Incremental Backup Concepts

PostgreSQL traditionally uses base backups and WAL archiving to support physical recovery.

PostgreSQL WAL records database changes.

A base backup provides the starting database state, while the required WAL records allow PostgreSQL to recover changes made after the base backup began.

This is not identical to a conventional file-level incremental backup.

PostgreSQL also supports incremental physical backups in newer releases, using backup manifests and incremental backup functionality.

The exact capabilities depend on the PostgreSQL version and the backup tools available.

# 🗁 PostgreSQL WAL-Based Recovery

Write-Ahead Logging is central to PostgreSQL's recovery architecture.

Before modified data pages are written to their final storage locations, the corresponding WAL records are written according to PostgreSQL's durability rules.

A backup strategy can preserve WAL files so that database changes can be replayed during recovery.

Conceptual workflow:

```text
PostgreSQL Database
        |
        v
   Base Backup
        |
        v
     WAL Files
        |
        v
  WAL Archiving
        |
        v
  Backup Storage
        |
        v
  Recovery Process
```

A base backup and its required WAL records can support point-in-time recovery.

WAL archiving does not mean that every archived WAL segment is a standalone incremental database backup. PostgreSQL replays the WAL against an appropriate base backup.

# 🗁 PostgreSQL WAL Archiving Configuration

A basic PostgreSQL WAL archiving configuration may look like this:

```conf
wal_level = replica

archive_mode = on

archive_command = 'test ! -f /backups/wal/%f && cp %p /backups/wal/%f'
```

Configuration explanations:

| Setting | Purpose |
| --- | --- |
| `wal_level` | Determines the amount of information written to WAL |
| `archive_mode` | Enables WAL archiving |
| `archive_command` | Defines how completed WAL segments are archived |

After changing settings that require a server restart, restart PostgreSQL as appropriate.

Verify the configuration:

```sql
SHOW wal_level;

SHOW archive_mode;

SHOW archive_command;
```

Inspect archiver statistics:

```sql
SELECT
    archived_count,
    last_archived_wal,
    last_archived_time,
    failed_count,
    last_failed_wal,
    last_failed_time
FROM pg_stat_archiver;
```

A production archive command should handle permissions, destination availability, reliable transfer, duplicate files, monitoring, and failure recovery.

If archiving fails, PostgreSQL may retain WAL files in `pg_wal`, potentially causing storage pressure.

# 🗁 PostgreSQL Base Backup

A physical base backup establishes the starting state for WAL-based recovery.

Example:

```bash
pg_basebackup \
  -U replication_user \
  -D /backups/postgres/base \
  -Fp \
  -Xs \
  -P
```

The `-Xs` option streams the required WAL during the backup operation.

The resulting base backup can be used as the starting point for recovery.

The WAL archive must preserve the additional WAL required to reach the desired recovery point.

# 🗁 PostgreSQL Incremental Physical Backups

Newer PostgreSQL versions support incremental physical backup workflows.

These use backup manifests to identify changed blocks relative to a previous backup.

A simplified workflow is:

```text
Full Base Backup
       |
       v
Incremental Backup 1
       |
       v
Incremental Backup 2
       |
       v
Incremental Backup 3
```

The PostgreSQL backup utilities provide functionality for creating and merging incremental backups.

For example, supported `pg_basebackup` versions provide incremental backup options, and `pg_combinebackup` can combine the required backup sets into a usable full backup.

Conceptual command:

```bash
pg_basebackup \
  -U replication_user \
  -D /backups/postgres/incremental_1 \
  --incremental=/backups/postgres/base/backup_manifest \
  -Fp \
  -Xs \
  -P
```

The exact options and supported combinations depend on the installed PostgreSQL version.

To combine a base backup and incremental backups:

```bash
pg_combinebackup \
  /backups/postgres/base \
  /backups/postgres/incremental_1 \
  /backups/postgres/incremental_2 \
  -o /backups/postgres/combined
```

The resulting combined backup can then be used in a physical recovery workflow.

Do not assume that copying a few changed database files manually is equivalent to a supported PostgreSQL incremental backup.

Always preserve backup manifests and the WAL required by the selected recovery process.

# 🗁 MySQL Incremental Backup Concepts

MySQL commonly supports incremental recovery through binary logs and physical backup tooling.

Binary logs record database changes after they are enabled.

They can be replayed after restoring an appropriate full backup.

Example configuration concepts:

```ini
[mysqld]
server-id=1
log_bin=mysql-bin
binlog_format=ROW
```

Restart MySQL when required by the configuration change.

Inspect binary log files:

```sql
SHOW BINARY LOGS;
```

Inspect the current binary log position:

```sql
SHOW MASTER STATUS;
```

The exact command name and available fields depend on the MySQL version. Modern MySQL versions also provide source terminology through commands such as `SHOW BINARY LOG STATUS`.

A full backup establishes the initial state.

Binary logs preserve subsequent database changes for recovery.

# 🗁 MySQL Binary Log-Based Recovery

A typical recovery workflow is:

```text
Full MySQL Backup
        |
        v
Restore Full Backup
        |
        v
Replay Binary Logs
        |
        v
Recovered Database
```

Binary logs can be inspected with:

```bash
mysqlbinlog mysql-bin.000001
```

They can be applied to a restored database:

```bash
mysqlbinlog mysql-bin.000001 | mysql -u root -p
```

Multiple binary log files may need to be replayed in their correct order.

For production recovery, account for the exact backup coordinates, GTID information when used, transaction boundaries, and the desired recovery point.

Binary logs are not automatically a standalone replacement for a full database backup.

# 🗁 MongoDB Incremental Backup Concepts

MongoDB supports backup workflows that can preserve changes through the oplog.

The oplog is a capped collection used by replica-set members to record operations that modify data.

A replica-set backup strategy may combine:

* A consistent database backup.
* Oplog records covering changes during or after the backup.
* Required replica-set metadata.
* Recovery procedures that apply the captured operations.

MongoDB backup tools and managed backup services provide different approaches.

A normal `mongodump` operation is a logical export, not automatically a conventional incremental backup.

For a supported replica-set dump, `mongodump --oplog` can capture oplog entries for a consistent point-in-time dump under its documented conditions.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --oplog \
  --out=/backups/mongodb/full/
```

The resulting backup can be restored with the appropriate oplog replay procedure.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --oplogReplay \
  /backups/mongodb/full/
```

This approach should not be confused with a general-purpose daily incremental backup chain.

For large production deployments, use backup tooling designed for the topology and consistency requirements.

# 🗁 Redis Incremental Backup Concepts

Redis persistence mechanisms are different from traditional relational database incremental backup systems.

Redis supports:

* RDB snapshots.
* AOF persistence.
* Replication.

RDB snapshots represent point-in-time dataset copies.

AOF records write operations that can be replayed.

AOF can preserve changes between snapshots in a recovery-oriented sense, but it is not automatically equivalent to a conventional incremental backup chain.

Redis deployments requiring incremental backup retention should use a carefully designed backup process that preserves the necessary RDB or AOF components and their metadata.

Never copy active multipart AOF files independently without accounting for the manifest and consistency requirements.

# 🗁 Incremental Backup Chain

An incremental backup chain is the sequence of backups required to reconstruct a particular database state.

Example:

```text
Full Backup
    |
    v
Incremental A
    |
    v
Incremental B
    |
    v
Incremental C
```

To recover the latest state, the system may need every required component in this chain.

If Incremental B is missing, the recovery process may not be able to apply Incremental C correctly.

The exact dependency rules vary by backup technology.

Some systems support synthetic full backups, merging, or other mechanisms that reduce chain dependencies.

# 🗁 Incremental Backup Recovery Process

A typical recovery workflow consists of:

* Identify the latest valid full backup.
* Identify all required incremental backups.
* Verify backup integrity.
* Restore the full backup.
* Apply incremental backups in the correct order.
* Replay required transaction logs when applicable.
* Validate the resulting database.
* Reconnect applications after recovery approval.

Example:

```text
Available backups:

Monday:
    Full Backup

Tuesday:
    Incremental 1

Wednesday:
    Incremental 2

Thursday:
    Incremental 3

Recovery target:
    Thursday

Required sequence:

Monday Full
      |
      v
Tuesday Incremental
      |
      v
Wednesday Incremental
      |
      v
Thursday Incremental
      |
      v
Recovered Database
```

For WAL- or binary-log-based recovery, the transaction-log replay procedure is specific to the database engine.

# 🗁 Incremental Backup Scheduling

Incremental backups are commonly scheduled more frequently than full backups.

Example:

| Day | Backup |
| --- | --- |
| Sunday | Full |
| Monday | Incremental |
| Tuesday | Incremental |
| Wednesday | Incremental |
| Thursday | Incremental |
| Friday | Incremental |
| Saturday | Incremental |

A new full backup may be created periodically to reduce recovery-chain length.

The schedule should account for:

* Database change volume.
* Backup window.
* Storage capacity.
* Recovery complexity.
* RPO.
* RTO.
* Backup verification frequency.

# 🗁 Incremental Backup Storage Requirements

Incremental backups usually require less storage than repeated full backups.

However, storage planning must account for the complete backup chain.

Example:

| Backup | Example size |
| --- | ---: |
| Full backup | 100 GB |
| Incremental 1 | 5 GB |
| Incremental 2 | 3 GB |
| Incremental 3 | 4 GB |
| Incremental 4 | 6 GB |

Total backup storage:

\[
100 + 5 + 3 + 4 + 6 = 118\text{ GB}
\]

This example assumes that each backup stores a non-overlapping set of changes.

Actual storage consumption depends on the backup implementation, compression, metadata, changed blocks, and retained backup generations.

# 🗁 Advantages of Incremental Backup

* Reduces repeated data copying.
* Usually requires less storage than repeated full backups.
* Can shorten daily backup windows.
* Reduces network transfer requirements.
* Supports frequent recovery points.
* Works well for large databases with relatively low daily change volume.
* Can integrate with transaction-log recovery.

# 🗁 Disadvantages of Incremental Backup

* Restoration can require multiple backup components.
* Missing backup files can break a recovery chain.
* Recovery procedures are more complex.
* Backup metadata must be preserved.
* Chain management requires careful automation.
* Verification must account for dependencies.
* Recovery time can increase when many increments must be applied.

# 🗁 Incremental Backup Best Practices

* Maintain a valid full backup as the recovery baseline.
* Monitor every incremental backup operation.
* Preserve all required backup metadata.
* Verify backup dependencies.
* Store backups independently of production infrastructure.
* Encrypt backup files and transfer channels.
* Test complete restoration chains regularly.
* Create new full backups according to recovery requirements.
* Monitor transaction-log archiving and storage usage.
* Document recovery procedures.
* Avoid deleting backup files that are still required by retained recovery points.
* Measure actual restore time against the RTO.

# 🗁 Common Incremental Backup Mistakes

**Deleting a Required Incremental Backup**

Removing an intermediate backup may make later recovery points unusable.

**Confusing WAL Archiving with Conventional Incremental Backups**

Transaction logs record database changes but are not necessarily standalone incremental database images.

**Not Preserving Backup Metadata**

Backup manifests and related metadata may be necessary to combine or restore incremental backups.

**Ignoring Log Retention**

A base backup may be useless for the desired recovery point if required transaction logs have expired.

**Not Testing Recovery Chains**

Individual backup files may appear healthy while the complete restoration sequence fails.

**Using Incompatible Backup Versions**

Some backup formats and incremental mechanisms have version-specific compatibility requirements.

**Ignoring Backup Storage Growth**

Frequent incremental backups and retained recovery chains still consume storage.

# 🗁 Practical Exercises

**Exercise: Design an Incremental Backup Schedule**

Create a weekly schedule with one full backup and six incremental backups.

Explain how the schedule affects storage consumption and restoration complexity.

**Exercise: Compare Incremental and Differential Backups**

Calculate the backup storage required for both strategies using the same database change volume.

**Exercise: PostgreSQL WAL Archiving**

Configure a PostgreSQL test server to archive WAL files.

Inspect the archiver statistics and verify that WAL files reach the backup destination.

**Exercise: PostgreSQL Incremental Backup**

Using a PostgreSQL version that supports incremental physical backups, create a full backup and subsequent incremental backups.

Combine them with `pg_combinebackup`.

Verify the resulting backup through a recovery test.

**Exercise: MySQL Binary Log Recovery**

Create a full MySQL backup and preserve binary logs.

Restore the backup and replay the logs into a test database.

**Exercise: MongoDB Oplog Backup**

Create a supported replica-set dump using `mongodump --oplog`.

Restore it using the appropriate oplog replay procedure.

**Exercise: Recovery Chain Failure**

Simulate a missing incremental backup.

Determine whether later recovery points can still be reconstructed.

**Exercise: Backup Monitoring**

Create monitoring rules that detect missing incremental backups, failed log archiving, and backup-chain inconsistencies.

# 🗁 Knowledge Check

1. What is an incremental backup?
2. How does incremental backup differ from full backup?
3. What is the difference between incremental and differential backups?
4. Why does an incremental backup usually depend on an earlier backup?
5. What is an incremental backup chain?
6. Why is a missing intermediate backup potentially dangerous?
7. What role does PostgreSQL WAL play in recovery?
8. How does PostgreSQL `pg_basebackup` establish a recovery starting point?
9. What is the purpose of `pg_combinebackup`?
10. How do MySQL binary logs support recovery?
11. What is the MongoDB oplog?
12. Why is a normal `mongodump` not automatically an incremental backup?
13. Why should backup metadata be preserved?
14. How can incremental backups reduce backup storage requirements?
15. Why must the complete recovery chain be tested?

# 🗁 Key Takeaways

* Incremental backups copy changes since a previous backup.
* They reduce repeated data copying and often lower storage consumption.
* A full backup usually provides the starting point for an incremental recovery chain.
* Incremental recovery may require several backups in the correct sequence.
* PostgreSQL uses WAL for crash recovery and point-in-time recovery, and newer versions support incremental physical backup workflows.
* MySQL binary logs preserve changes for recovery after a suitable full backup.
* MongoDB oplog-based backup workflows can preserve changes across supported replica-set backup operations.
* Redis AOF and RDB persistence should not be confused with conventional incremental backup chains.
* Backup metadata and transaction logs are essential recovery dependencies.
* Regular restoration tests verify that incremental backup chains are usable.

# 🗁 Further Reading

* [PostgreSQL Documentation — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL Documentation — pg_combinebackup](https://www.postgresql.org/docs/current/app-pgcombinebackup.html)
* [MySQL Documentation — Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
* [MySQL Documentation — Binary Log](https://dev.mysql.com/doc/refman/8.4/en/binary-log.html)
* [MongoDB Documentation — mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
* [MongoDB Documentation — Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [Redis Documentation — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
