# Database Backup Basics

Database backup is the process of creating recoverable copies of database information to protect against accidental deletion, hardware failure, software defects, security incidents, and infrastructure disasters.

A reliable backup system is more than a scheduled command that copies database files. It is an engineered process involving backup scope, consistency, scheduling, storage, retention, security, verification, and restoration.

Database administrators must understand how backups are created, where they are stored, how long they remain available, and how they can be restored under real operational conditions.

This document introduces the fundamental concepts and practical considerations involved in designing and operating database backup systems.

# 🗁 Understanding Backup Scope

Backup scope defines exactly which database resources are included in a backup operation.

Depending on the database engine and backup method, the scope may include:

* An entire database instance.
* A database cluster.
* A single database.
* Selected schemas.
* Individual tables.
* Database records.
* Roles and permissions.
* Database configuration files.
* Transaction logs or write-ahead logs.
* Required metadata and system catalogs.

Different backup tools support different scopes.

For example, PostgreSQL `pg_dump` backs up one database, while `pg_dumpall` can export all databases in a PostgreSQL cluster along with global objects such as roles and tablespaces.

A physical backup generally operates at the database cluster or storage level rather than exporting individual SQL objects.

Before selecting a backup tool, identify the resources that must be recoverable.

# 🗁 Backup Consistency

A backup must represent a database state that can be restored reliably.

This is known as backup consistency.

Database systems use different mechanisms to ensure that a backup does not contain an unusable mixture of data from different transaction states.

Common consistency mechanisms include:

**Transaction Snapshots**

Logical backup tools may use database transaction snapshots to obtain a consistent view of database contents while other transactions continue modifying the database.

**Write-Ahead Logging**

PostgreSQL uses Write-Ahead Logging (WAL) to support crash recovery and physical backup consistency.

**Filesystem Snapshots**

Storage systems can create point-in-time snapshots of database files. These must be coordinated with database durability and recovery mechanisms.

**Database Quiescing**

Some backup procedures temporarily prevent writes or place a database into a controlled state while files are copied.

Not every backup method requires the database to be stopped.

A well-designed online backup can often run while applications continue operating.

# 🗁 Hot Backup, Warm Backup, and Cold Backup

Backup procedures can also be classified according to database availability during the operation.

**Hot Backup**

A hot backup is performed while the database remains online and continues accepting normal application operations.

Characteristics:

* Minimal service interruption.
* Suitable for production environments.
* Requires database-supported consistency mechanisms.
* May introduce additional I/O and resource usage.

Examples include PostgreSQL logical dumps and properly configured PostgreSQL physical base backups.

**Warm Backup**

A warm backup involves a controlled reduction in database activity or availability.

Some operations may continue, while selected writes or services are temporarily restricted.

The exact meaning of warm backup varies between database products and operational practices.

**Cold Backup**

A cold backup is performed after the database has been stopped cleanly.

Characteristics:

* Database files can be copied without concurrent database writes.
* Requires service downtime.
* Recovery procedures can be straightforward when all required files are captured.
* File copying alone is not sufficient if required configuration or external storage is omitted.

Cold backups are more practical for small systems, maintenance windows, or environments where downtime is acceptable.

# 🗁 Backup Types Overview

Different backup types capture different amounts of data and changes.

**Full Backup**

Copies the complete selected backup scope.

```text
Database
   |
   v
Full Backup
   |
   v
Complete Backup Set
```

**Incremental Backup**

Copies changes since a previous backup.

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
```

Recovery generally requires the full backup and the required incremental chain.

**Differential Backup**

Copies changes since the most recent full backup.

```text
Full Backup
     |
     +------ Differential 1
     |
     +------ Differential 2
     |
     +------ Differential 3
```

A differential backup grows as more changes accumulate after the full backup.

**Logical Backup**

Exports logical database objects and their data.

Examples include SQL scripts and custom-format database dumps.

**Physical Backup**

Copies database storage files and other required physical components.

**Continuous Log Archiving**

Preserves transaction log records so a database can be recovered to a particular point in time when supported by the database engine.

These approaches are not mutually exclusive. A production backup architecture often combines several of them.

# 🗁 Backup Scheduling

Backup scheduling determines when and how frequently backup operations execute.

A schedule should reflect:

* Database write activity.
* Data growth.
* Business operating hours.
* Backup duration.
* Available infrastructure resources.
* RPO requirements.
* Retention policies.
* Recovery complexity.

Example schedule:

| Backup operation | Example schedule |
| --- | --- |
| Full backup | Every Sunday at 01:00 |
| Incremental backup | Daily at 01:00 |
| WAL archiving | Continuous |
| Backup verification | After each backup |
| Restore test | Monthly |
| Disaster recovery exercise | Quarterly |

This schedule is illustrative.

A database with high transaction volume may require more frequent recovery points than a database that changes only occasionally.

Backup jobs should also account for daylight-saving changes where applicable, time zones, maintenance windows, and overlapping executions.

# 🗁 Backup Retention Policy

A retention policy determines how long backups are preserved before expiration or deletion.

Example:

```text
Daily backups:
    Retain for 14 days

Weekly backups:
    Retain for 8 weeks

Monthly backups:
    Retain for 12 months

Annual archives:
    Retain according to policy
```

Retention should consider:

* Regulatory obligations.
* Business requirements.
* Storage costs.
* Data sensitivity.
* Maximum expected corruption-detection delay.
* Recovery requirements.
* Legal holds and deletion obligations.

A useful policy preserves enough historical recovery points to recover from problems that may remain undiscovered for days or weeks.

Retention should be enforced carefully. Deleting one backup may also make dependent incremental backups or transaction-log recovery chains unusable.

# 🗁 Backup Storage Locations

Backup storage should be separated from the primary database environment.

Common storage locations include:

**Local Storage**

A dedicated disk or storage volume attached to the database server.

Advantages:

* Fast backup creation.
* Fast local recovery.
* Simple initial setup.

Limitations:

* May fail with the database server.
* Can be affected by local ransomware.
* Does not provide off-site protection.

**Network Storage**

A separate network-attached storage system or backup server.

Advantages:

* Centralized backup management.
* Storage separation.
* Convenient administration.

Limitations:

* Network dependency.
* Shared infrastructure risks.
* Potential exposure to compromised credentials.

**Object Storage**

Cloud object storage is commonly used for off-site database backups.

Advantages:

* High durability options.
* Geographic separation.
* Lifecycle policies.
* Versioning and immutable-retention capabilities, depending on the provider.

Limitations:

* Network transfer time.
* Retrieval costs.
* Access-control complexity.
* Recovery dependencies on cloud availability.

**Offline Storage**

Offline media is disconnected from normal production access.

It provides an additional protection layer against certain ransomware and administrative compromise scenarios.

# 🗁 The 3-2-1-1-0 Backup Principle

The traditional 3-2-1 backup strategy recommends:

* Three copies of important data.
* Two different storage types.
* One off-site copy.

An extended 3-2-1-1-0 approach adds:

* One immutable or offline copy.
* Zero unverified backup errors, supported by regular integrity checks and restoration tests.

Example:

```text
Primary database
       |
       +------ Local backup copy
       |
       +------ Off-site object storage
       |
       +------ Offline or immutable copy
```

The additional immutable or offline copy helps protect against malicious deletion and ransomware.

The zero-error objective emphasizes that backup systems must be tested and monitored rather than assumed to work.

# 🗁 Backup Encryption

Database backups may contain credentials, personal information, financial records, and confidential business data.

Encryption protects these files from unauthorized access.

Two important encryption stages are:

**Encryption in Transit**

Protects backup data while it travels between systems.

Examples include TLS-protected connections and secure transfer protocols.

**Encryption at Rest**

Protects stored backup data.

Possible mechanisms include:

* Database backup-tool encryption.
* Storage-volume encryption.
* Object-storage server-side encryption.
* Client-side encryption before upload.

Encryption keys should be managed separately from backup files.

If the encryption key is lost, a backup may become impossible to restore.

# 🗁 Backup Compression

Compression reduces the amount of storage required for backup data.

It can also reduce network transfer volume.

Example:

```text
Original backup size:
    100 GB

Compressed backup size:
    35 GB

Storage reduction:
    65 GB
```

These numbers are illustrative; actual compression depends on database content and backup format.

Benefits include:

* Lower storage consumption.
* Reduced transfer bandwidth.
* Potentially faster remote uploads.

Tradeoffs include:

* Additional CPU usage.
* Compression and decompression time.
* Potentially slower recovery.
* Reduced benefit when source data is already compressed.

Choose compression settings based on measured backup and restore performance.

# 🗁 Backup Verification

Backup verification determines whether a backup completed successfully and can be used for recovery.

Verification should not rely only on a successful process exit code.

Useful verification activities include:

**File Existence**

Confirm that the expected backup artifacts were created.

**File Size**

Check whether backup files have plausible sizes and are not unexpectedly empty or truncated.

**Checksums**

Calculate and compare checksums to detect accidental changes or transfer corruption.

**Tool-Level Verification**

Use validation features provided by the database backup utility when available.

**Restore Testing**

Restore the backup into an isolated environment and verify the resulting database.

**Application Testing**

Confirm that the restored database supports the application's essential operations.

Example checksum command:

```bash
sha256sum database-backup.dump
```

Verify the checksum later:

```bash
sha256sum -c database-backup.sha256
```

The checksum file must itself be protected against unauthorized modification.

A checksum detects accidental changes but does not prove that a backup is complete, logically correct, or restorable.

# 🗁 Backup Monitoring

Backup operations should be monitored like other production infrastructure services.

Important monitoring metrics include:

| Metric | Purpose |
| --- | --- |
| Last successful backup | Detect backup gaps |
| Backup duration | Detect performance degradation |
| Backup size | Identify unusual changes |
| Backup failure count | Identify operational problems |
| Backup age | Measure freshness |
| Storage utilization | Prevent storage exhaustion |
| WAL archive status | Detect transaction-log archiving problems |
| Restore-test status | Confirm recovery readiness |

Monitoring should generate alerts when a backup fails, exceeds its expected duration, or becomes older than the configured recovery requirement.

For PostgreSQL WAL archiving, inspect relevant database statistics and archive command failures rather than relying only on the presence of archived files.

# 🗁 PostgreSQL Backup Fundamentals

PostgreSQL provides several backup mechanisms.

**pg_dump**

Creates a logical backup of one database.

Example:

```bash
pg_dump -U postgres -d company_db -F c -f company_db.dump
```

**pg_dumpall**

Exports all databases and global objects in a PostgreSQL cluster as SQL commands.

Example:

```bash
pg_dumpall -U postgres > cluster_backup.sql
```

**pg_basebackup**

Creates a physical base backup of a PostgreSQL cluster.

Example:

```bash
pg_basebackup \
  -U replication_user \
  -D /backups/postgres/base \
  -Fp \
  -Xs \
  -P
```

**WAL Archiving**

Preserves PostgreSQL write-ahead log files for recovery and point-in-time restoration.

Example configuration concepts:

```conf
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /backups/wal/%f && cp %p /backups/wal/%f'
```

The example archive command is suitable only as a basic illustration. Production implementations should account for secure paths, permissions, storage availability, collision handling, monitoring, and reliable archival delivery.

These PostgreSQL mechanisms are explored in greater detail in later documents.

# 🗁 MySQL Backup Fundamentals

MySQL supports logical and physical backup approaches.

**mysqldump**

Creates a logical SQL backup.

Example:

```bash
mysqldump \
  -u root \
  -p \
  --single-transaction \
  company_db \
  > company_db.sql
```

For transactional tables such as InnoDB, `--single-transaction` can provide a consistent snapshot without locking all tables for the duration of the dump.

It does not provide the same guarantee for nontransactional tables, and concurrent DDL operations require additional care.

**Binary Logs**

MySQL binary logs record database changes and support point-in-time recovery when used with an appropriate backup.

**Physical Backup Tools**

Physical backup tools preserve database files and can provide efficient recovery for large environments.

Backup design must account for the MySQL version, storage engines, replication configuration, and selected recovery tools.

# 🗁 MongoDB Backup Fundamentals

MongoDB provides multiple backup approaches.

**mongodump**

Exports logical database contents into BSON files and metadata.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=company_db \
  --out=/backups/mongodb/
```

**mongorestore**

Restores a logical backup created by `mongodump`.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --db=company_restore \
  /backups/mongodb/company_db/
```

For deployments using replica sets or sharded clusters, backup consistency requires consideration of ongoing writes, oplog capture, cluster metadata, and coordinated recovery.

Filesystem snapshots and managed backup services may be more suitable for large production deployments.

# 🗁 Redis Backup Fundamentals

Redis provides persistence mechanisms that can contribute to backup and recovery.

**RDB**

Creates point-in-time snapshots of the Redis dataset.

**AOF**

Records write operations that can be replayed to reconstruct the dataset.

Redis persistence files should be copied using an appropriate procedure that accounts for active writes and the persistence mechanism.

Replication alone is not a substitute for independent backup copies.

# 🗁 Backup Automation

Automating backup operations reduces manual effort and improves consistency.

A backup automation workflow should:

* Execute the backup command.
* Record start and completion times.
* Capture command output and errors.
* Validate successful completion.
* Generate checksums where appropriate.
* Transfer backups to remote storage.
* Apply retention policies.
* Report failures.
* Alert administrators when recovery requirements are at risk.

Example Bash structure:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/backups/postgresql"
DATABASE="company_db"
TIMESTAMP="$(date +%Y%m%d_%H%M%S)"
BACKUP_FILE="${BACKUP_DIR}/${DATABASE}_${TIMESTAMP}.dump"

mkdir -p "$BACKUP_DIR"

if pg_dump \
    -U backup_user \
    -d "$DATABASE" \
    -F c \
    -f "$BACKUP_FILE"; then

    sha256sum "$BACKUP_FILE" \
        > "${BACKUP_FILE}.sha256"

    echo "Backup completed: $BACKUP_FILE"
else
    echo "Backup failed: $DATABASE" >&2
    exit 1
fi
```

For production use, the script should also address credential management, backup permissions, remote storage, retention, logging, alerts, and restore verification.

Use PostgreSQL password files or an appropriate secrets-management system rather than embedding passwords in scripts.

# 🗁 Backup Documentation

Every production backup system should have documented operational procedures.

Useful documentation includes:

* Database inventory.
* Backup scope.
* Backup method.
* Backup schedule.
* Storage locations.
* Retention rules.
* Encryption configuration.
* Required credentials and access procedures.
* Restore instructions.
* RPO and RTO targets.
* Backup monitoring configuration.
* Responsible teams.
* Recovery escalation procedures.
* Latest successful restoration test.

Documentation should be maintained whenever database architecture or backup configuration changes.

# 🗁 Common Backup Basics Mistakes

**Assuming Every Backup Is Consistent**

Not every file-copy operation produces a valid database backup.

Use database-supported backup mechanisms or properly coordinated storage snapshots.

**Ignoring Backup Dependencies**

Some recovery methods require multiple files, transaction logs, configuration, or metadata.

Preserve all required components.

**Storing Encryption Keys with Backups**

This weakens separation between the protected data and the credentials needed to decrypt it.

**Deleting Old Backups Without Dependency Checks**

Incremental backups and transaction-log recovery chains may depend on earlier backup files.

**Ignoring Restore Performance**

A backup may be valid but too slow to restore within the required RTO.

**Using Only Local Storage**

A local backup can be lost with the production server.

**Not Monitoring Backup Freshness**

A backup system that has silently stopped running may remain unnoticed until recovery is needed.

**Assuming Checksums Guarantee Recoverability**

Checksums detect certain integrity problems but do not prove successful database restoration.

# 🗁 Practical Exercises

**Exercise: Define Backup Scope**

Create a sample application database inventory.

Identify which databases, schemas, roles, and configuration resources need protection.

**Exercise: Design a Backup Schedule**

Design a daily, weekly, and monthly backup schedule for a production database.

Explain how the schedule meets a defined RPO.

**Exercise: Compare Storage Options**

Compare local storage, network storage, object storage, and offline media.

Choose an appropriate combination for a production environment.

**Exercise: Backup Verification**

Create a script that verifies the existence, size, and checksum of a database backup.

**Exercise: PostgreSQL Logical Backup**

Use `pg_dump` to create a custom-format backup.

Verify the backup with the available tooling and document the restoration procedure.

**Exercise: Backup Automation**

Create a scheduled backup script that records execution status and reports failures.

**Exercise: Restore Testing**

Restore a backup into an isolated database environment.

Check schemas, tables, indexes, constraints, and representative application queries.

**Exercise: Recovery Documentation**

Write an operational recovery procedure containing backup locations, required credentials, restoration steps, and validation criteria.

# 🗁 Knowledge Check

1. What is backup scope?
2. Why is backup consistency important?
3. What is the difference between hot and cold backup?
4. What is a transaction snapshot?
5. What is the difference between full, incremental, and differential backup?
6. Why should backups be stored separately from production infrastructure?
7. What is the 3-2-1-1-0 backup principle?
8. Why should backup encryption keys be managed separately?
9. What is the purpose of backup compression?
10. What can a checksum verify?
11. Why does checksum verification not guarantee successful restoration?
12. Which PostgreSQL tool creates a logical database backup?
13. Which PostgreSQL tool creates a physical base backup?
14. What information should backup monitoring collect?
15. Why must backup restoration be tested regularly?

# 🗁 Key Takeaways

* Backup scope defines which database resources are protected.
* Consistency mechanisms ensure that backups represent recoverable database states.
* Hot backups allow database operations to continue during backup creation.
* Cold backups require the database to be stopped cleanly.
* Backup frequency and retention must match business recovery requirements.
* Separate and off-site storage improves resilience.
* The 3-2-1-1-0 principle adds immutable or offline protection and verification.
* Encryption protects sensitive backup data.
* Checksums help detect file corruption but do not prove database recoverability.
* Backup automation should include logging, monitoring, validation, and failure reporting.
* Every production backup strategy requires regular restoration tests.

# 🗁 Further Reading

* [PostgreSQL Documentation — Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
* [PostgreSQL Documentation — pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [MySQL Documentation — Backup and Recovery](https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html)
* [MongoDB Documentation — Backup Methods](https://www.mongodb.com/docs/manual/core/backups/)
* [Redis Documentation — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
