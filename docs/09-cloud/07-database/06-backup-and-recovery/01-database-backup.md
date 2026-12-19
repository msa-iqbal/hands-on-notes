# Database Backup

Database backup is the process of creating recoverable copies of database data, configuration, and other required database components.

Backups protect applications and organizations against data loss caused by:

* Accidental deletion or modification.
* Database corruption.
* Hardware and storage failures.
* Ransomware and malicious activity.
* Application defects.
* Infrastructure outages.
* Human error.
* Regional disasters.

In cloud environments, database backups are commonly automated through managed database services, cloud object storage, backup platforms, and database-native utilities.

A reliable backup strategy must consider data consistency, backup frequency, retention, security, recovery time, and recovery point objectives.

# 🗁 What Is a Database Backup?

A database backup is a recoverable copy of database information created at a particular point in time or over a defined backup interval.

A backup can include:

* Database records.
* Database schemas.
* Indexes and constraints.
* Transaction logs or write-ahead logs.
* Database configuration.
* Roles and permissions.
* Stored procedures and functions.
* Database metadata.

The exact contents depend on the backup method and database engine.

```mermaid
flowchart TD
    A[Production Database] --> B[Backup Process]
    B --> C[Backup Storage]
    C --> D[Retention Management]
    D --> E[Recovery Process]
    E --> F[Restored Database]
```

A backup should be stored separately from the production database whenever possible.

This separation helps protect backup copies when the production environment becomes unavailable or compromised.

# 🗁 Why Database Backups Are Important

**Data protection**

Backups preserve copies of important information and reduce the risk of permanent data loss.

**Disaster recovery**

Organizations can restore databases after infrastructure failures, accidental deletion, or regional incidents.

**Business continuity**

Recoverable database copies help applications resume operation after disruptive events.

**Protection against human error**

A backup can restore information that was accidentally deleted or modified.

**Compliance and retention**

Some organizations must retain data for defined periods to meet legal, regulatory, or contractual requirements.

**Migration and testing**

Backups can provide source data for database migration, staging environments, and recovery exercises.

# 🗁 Database Backup Architecture

A typical cloud backup architecture separates the production database from backup storage.

```mermaid
flowchart TB
    A[Production Application] --> B[Primary Database]
    B --> C[Automated Backup Service]
    C --> D[Backup Repository]
    D --> E[Object Storage]
    E --> F[Retention and Lifecycle Policies]
    E --> G[Cross-Region Backup Copy]
    G --> H[Disaster Recovery Environment]
```

The backup service creates copies of database data and stores them in a designated repository.

Retention policies control how long backup copies remain available.

Cross-region copies can protect against regional failures when configured and supported.

# 🗁 Database Backup Types

Different backup types capture database data in different ways.

The most common types are:

* Full backup.
* Incremental backup.
* Differential backup.
* Snapshot backup.
* Transaction-log backup.
* Continuous backup.
* Logical backup.
* Physical backup.

A backup architecture may combine several of these methods.

# 🗁 Full Backup

A full backup captures the complete database or the selected backup scope.

```mermaid
flowchart TD
    A[Database] --> B[Full Backup]
    B --> C[Complete Backup Copy]
    C --> D[Backup Storage]
```

Advantages:

* Provides a complete backup baseline.
* Simplifies restoration.
* Can be used independently of earlier incremental backups, subject to backup format requirements.

Disadvantages:

* Requires more storage.
* Can consume significant network bandwidth.
* May take longer for large databases.
* Can increase production workload depending on the backup method.

Example using PostgreSQL:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d appdb \
  -F c \
  -f appdb-full.dump
```

This creates a custom-format logical backup of the database.

A logical database dump is not necessarily equivalent to a physical full backup of the entire PostgreSQL cluster.

# 🗁 Incremental Backup

An incremental backup captures changes made since the previous applicable backup.

```mermaid
flowchart TD
    A[Full Backup] --> B[Incremental Backup 1]
    B --> C[Incremental Backup 2]
    C --> D[Incremental Backup 3]
    D --> E[Latest Database State]
```

Advantages:

* Reduces the amount of data copied during subsequent backups.
* Can reduce storage consumption.
* Supports frequent backup schedules.

Disadvantages:

* Restoration may require the full backup and multiple incremental backups.
* Missing or corrupted backup segments can affect recovery.
* Backup-chain management becomes important.

Incremental backup behavior depends on the database engine and backup platform.

# 🗁 Differential Backup

A differential backup captures changes made since the last full backup.

```mermaid
flowchart TD
    A[Full Backup] --> B[Differential Backup 1]
    A --> C[Differential Backup 2]
    A --> D[Differential Backup 3]
    D --> E[Latest Database State]
```

Advantages:

* Restoration generally requires the full backup and the latest differential backup.
* Recovery can be simpler than a long incremental chain.

Disadvantages:

* Differential backup size generally grows as more changes accumulate after the full backup.
* Repeated differential backups may consume more storage than incremental backups.

Not every database service exposes a user-selectable differential backup method.

# 🗁 Snapshot Backup

A snapshot captures the state of a storage volume or database at a particular point in time.

Cloud platforms commonly provide snapshot-based backup capabilities.

```mermaid
flowchart TB
    A[Database Storage] --> B[Snapshot Operation]
    B --> C[Point-in-Time Snapshot]
    C --> D[Snapshot Storage]
    D --> E[New Volume or Restored Database]
```

Advantages:

* Can be fast to create.
* Useful for large storage volumes.
* Supports point-in-time copies.
* Can integrate with managed backup services.

Disadvantages:

* Consistency depends on the snapshot mechanism.
* Application-aware coordination may be required.
* Snapshots may depend on underlying storage systems.
* Snapshot retention and cross-region copying require management.

A storage snapshot should not automatically be assumed to be a transactionally consistent database backup.

Use database-aware snapshots or coordinate database and filesystem operations appropriately.

# 🗁 Transaction Log Backup

Transaction-log backups preserve database changes recorded in transaction logs.

Examples include:

* PostgreSQL Write-Ahead Log (WAL).
* MySQL binary logs.
* SQL Server transaction logs.

Transaction-log backups or archives can be combined with a base backup to restore a database to a specific recovery point.

```mermaid
flowchart TD
    A[Base Backup] --> B[Transaction Log Segment 1]
    B --> C[Transaction Log Segment 2]
    C --> D[Transaction Log Segment 3]
    D --> E[Target Recovery Point]
```

Advantages:

* Supports point-in-time recovery.
* Reduces the amount of data lost between full backups.
* Allows recovery to a specific transaction boundary or timestamp, subject to engine capabilities.

Disadvantages:

* Requires continuous log capture or archiving.
* Missing log segments can break a recovery chain.
* Log storage and retention must be managed carefully.

# 🗁 Continuous Backup

Continuous backup captures database changes over time and maintains recovery information for a range of historical points.

It commonly combines a base backup with continuously archived transaction logs or service-managed change records.

```mermaid
flowchart LR
    A[Database] --> B[Base Backup]
    A --> C[Continuous Change Capture]
    B --> D[Backup Repository]
    C --> D
    D --> E[Selected Recovery Point]
```

Continuous backup is useful when organizations need recovery to a point shortly before an accidental or malicious change.

The available recovery window depends on backup retention and the service configuration.

# 🗁 Logical Backup

A logical backup stores database objects and data in a logical representation.

It may include:

* SQL statements.
* Table definitions.
* Table data.
* Index definitions.
* Constraints.
* Database objects.

Example PostgreSQL backup:

```bash
pg_dump \
  -U postgres \
  -d appdb \
  -F c \
  -f appdb.dump
```

Restore:

```bash
createdb -U postgres appdb_restored

pg_restore \
  -U postgres \
  -d appdb_restored \
  appdb.dump
```

Advantages:

* Useful for selective restoration.
* Can support migration between compatible database versions.
* Can restore individual objects.
* Backup files can be inspected or transformed depending on format.

Disadvantages:

* Large databases may take considerable time to export and restore.
* Logical backups may not capture every cluster-level object.
* Compatibility must be considered.
* A logical dump may not preserve the exact physical database state.

# 🗁 Physical Backup

A physical backup copies database files or storage-level database structures.

It may include:

* Data files.
* Database storage structures.
* Transaction logs required for recovery.
* Database-specific metadata.

```mermaid
flowchart TD
    A[Database Cluster] --> B[Physical Backup]
    B --> C[Data Files]
    B --> D[Transaction Logs]
    C --> E[Backup Repository]
    D --> E
```

Advantages:

* Suitable for large database environments.
* Can support efficient restoration.
* Can preserve the database's physical storage representation.
* Can integrate with continuous log archiving.

Disadvantages:

* Often tied to database engine and version compatibility.
* Requires correct recovery procedures.
* May require additional log files.
* Selective object restoration may be more difficult.

PostgreSQL tools such as `pg_basebackup` support physical base backups.

# 🗁 Backup vs Replication

Backup and replication solve different problems.

| Feature | Backup | Replication |
|---|---|---|
| Main purpose | Recover historical data | Maintain synchronized copies |
| Data history | Preserves recovery points | Usually follows ongoing changes |
| Accidental deletion | Can restore earlier data | May replicate the deletion |
| Corruption | Can preserve an earlier healthy copy | May replicate corruption |
| Failover | Requires restoration or recovery | May support promotion |
| Retention | Explicit retention policies | Depends on replication architecture |
| Recovery | Restore and replay logs where supported | Switch to a replica or recover from it |

Replication improves availability and data distribution, but it does not replace independent backups.

# 🗁 Backup Frequency

Backup frequency determines how often recoverable copies are created.

Common schedules include:

* Continuous log archiving.
* Every few minutes.
* Hourly.
* Daily.
* Weekly.
* Monthly.
* Before major application or database changes.

The correct schedule depends on how much data the organization can afford to lose.

For example:

```text
Database A:
  Full backup: Daily
  Transaction logs: Continuous
  Retention: 30 days

Database B:
  Full backup: Weekly
  Incremental backup: Daily
  Retention: 90 days
```

These are illustrative schedules, not universal recommendations.

# 🗁 Recovery Point Objective (RPO)

Recovery Point Objective defines the maximum acceptable amount of data loss measured in time.

For example:

```text
RPO = 15 minutes
```

This means the recovery strategy should allow recovery to a point no more than approximately 15 minutes before the disruption, subject to the system's actual recovery guarantees.

A lower RPO generally requires more frequent backups, continuous log capture, or replication-based recovery mechanisms.

# 🗁 Recovery Time Objective (RTO)

Recovery Time Objective defines the target maximum time required to restore a service after a disruption.

For example:

```text
RTO = 2 hours
```

This means the organization aims to restore the service within two hours.

RTO includes more than copying backup files. It may include:

* Provisioning database infrastructure.
* Restoring database files.
* Replaying transaction logs.
* Validating database consistency.
* Reconfiguring applications.
* Updating network endpoints.
* Verifying service functionality.

# 🗁 RPO and RTO Comparison

| Metric | Meaning | Main concern |
|---|---|---|
| RPO | Maximum acceptable data loss | How far back can recovery go? |
| RTO | Target recovery duration | How quickly must service return? |

```mermaid
flowchart TD
    A[Failure Occurs] --> B[Recovery Process Starts]
    B --> C[Restore Database]
    C --> D[Replay Available Logs]
    D --> E[Validate Database]
    E --> F[Resume Application]

    G[RPO] -.-> H[Latest Acceptable Recovery Point]
    I[RTO] -.-> J[Maximum Target Recovery Duration]
```

Backup architecture should be designed around business-defined RPO and RTO objectives.

# 🗁 Backup Retention Policy

A backup retention policy defines how long backup copies must be preserved.

Example:

| Backup type | Retention |
|---|---|
| Hourly recovery points | 48 hours |
| Daily backups | 30 days |
| Weekly backups | 12 weeks |
| Monthly backups | 12 months |
| Annual backups | According to retention requirements |

Retention should consider:

* Business requirements.
* Regulatory obligations.
* Storage costs.
* Recovery objectives.
* Data sensitivity.
* Legal holds.
* Backup immutability.
* Deletion and expiration policies.

Retention periods should be documented and periodically reviewed.

# 🗁 The 3-2-1 Backup Strategy

The 3-2-1 strategy is a common backup design principle.

It recommends:

* Keep at least three copies of important data.
* Store copies on at least two different storage types or systems.
* Keep at least one copy off-site.

```mermaid
flowchart TB
    A[Production Database] --> B[Primary Backup]
    A --> C[Secondary Backup]
    B --> D[Separate Backup Storage]
    C --> E[Off-Site Backup]
```

The principle reduces dependence on a single storage system or physical location.

Cloud environments can implement this strategy through separate storage accounts, backup vaults, regions, and administrative boundaries.

# 🗁 Immutable Backups

An immutable backup is protected against modification or deletion for a defined period or under a configured retention policy.

Immutability can help protect against:

* Ransomware.
* Malicious administrators.
* Accidental deletion.
* Compromised production credentials.
* Unauthorized backup modification.

Cloud storage platforms may provide object-locking, retention-locking, or immutable-vault capabilities.

Important considerations include:

* Retention duration.
* Administrative permissions.
* Legal holds.
* Recovery access.
* Configuration protection.
* Separate administrative identities.

Immutability should be tested carefully because retention locks can also prevent legitimate deletion.

# 🗁 Encryption of Database Backups

Database backups may contain the same sensitive information as production databases.

Protect backup data with appropriate encryption.

**Encryption at rest**

Protects stored backup files and objects.

**Encryption in transit**

Protects backup data while being transferred across networks.

**Customer-managed encryption keys**

Some services allow organizations to control encryption keys through a managed key service.

Security practices include:

* Use strong encryption supported by the backup platform.
* Restrict backup access.
* Protect encryption keys separately.
* Rotate keys according to policy.
* Audit backup access.
* Avoid storing credentials in backup scripts.
* Test restoration when customer-managed keys are involved.

A backup encrypted with an unavailable key may be impossible to restore.

# 🗁 Cloud Database Backup Services

Major cloud providers offer managed database backup capabilities.

| Provider | Service | Backup capabilities |
|---|---|---|
| AWS | Amazon RDS | Automated backups, manual snapshots, point-in-time recovery for supported configurations |
| AWS | Amazon Aurora | Automated backups and database snapshots |
| AWS | AWS Backup | Centralized backup management for supported resources |
| Google Cloud | Cloud SQL | Automated backups, on-demand backups, point-in-time recovery for supported configurations |
| Google Cloud | AlloyDB | Managed backup and recovery capabilities |
| Microsoft Azure | Azure SQL Database | Automated backups and point-in-time restore |
| Microsoft Azure | Azure Database for PostgreSQL | Managed backup and restore capabilities |

Backup features, retention limits, recovery options, and cross-region support vary by service and configuration.

# 🗁 Amazon RDS Automated Backups

Amazon RDS provides automated backup capabilities for supported database engines.

Automated backups can include:

* Database storage snapshots.
* Transaction-log information where supported.
* Point-in-time recovery within the configured backup retention period.

Manual snapshots can be retained independently of the automated backup retention window until deleted.

AWS CLI example:

```bash
aws rds create-db-snapshot \
  --db-instance-identifier app-database \
  --db-snapshot-identifier app-database-manual-01
```

Describe snapshots:

```bash
aws rds describe-db-snapshots \
  --db-instance-identifier app-database
```

Restore from a snapshot:

```bash
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier app-database-restored \
  --db-snapshot-identifier app-database-manual-01
```

A restored RDS instance is a separate database instance. Applications must be configured to use the restored endpoint after validation.

# 🗁 Amazon Aurora Backups

Amazon Aurora provides automated backup and snapshot capabilities.

Automated backups support point-in-time recovery within the configured retention period.

Manual cluster snapshots can be retained independently of the automated backup retention window.

AWS CLI example:

```bash
aws rds create-db-cluster-snapshot \
  --db-cluster-identifier app-cluster \
  --db-cluster-snapshot-identifier app-cluster-backup-01
```

Describe cluster snapshots:

```bash
aws rds describe-db-cluster-snapshots \
  --db-cluster-identifier app-cluster
```

Restore a cluster from a snapshot:

```bash
aws rds restore-db-cluster-from-snapshot \
  --db-cluster-identifier app-cluster-restored \
  --snapshot-identifier app-cluster-backup-01 \
  --engine aurora-postgresql
```

After restoring a cluster, create or configure the required DB instances and application connectivity.

# 🗁 Google Cloud SQL Backups

Cloud SQL provides automated and on-demand backups for supported database engines.

Backup features can include:

* Automated backup schedules.
* On-demand backups.
* Backup retention.
* Point-in-time recovery.
* Regional and cross-region recovery options where supported.

Example using Google Cloud CLI:

```bash
gcloud sql backups create \
  --instance=app-database
```

List backups:

```bash
gcloud sql backups list \
  --instance=app-database
```

Restore a backup:

```bash
gcloud sql backups restore BACKUP_ID \
  --restore-instance=app-database-restored \
  --backup-instance=app-database
```

The required instance configuration and recovery options depend on the database engine and Cloud SQL capabilities.

# 🗁 Azure SQL Database Backups

Azure SQL Database provides automated backups and point-in-time restore capabilities.

Depending on the service configuration, backup types can include:

* Full backups.
* Differential backups.
* Transaction-log backups.

The platform manages the backup schedule and storage.

A point-in-time restore creates a database restored to a selected time within the available recovery window.

Example Azure CLI command:

```bash
az sql db restore \
  --resource-group my-resource-group \
  --server my-sql-server \
  --name app-database \
  --dest-name app-database-restored \
  --time "2026-12-01T02:00:00Z"
```

The selected time must fall within the available point-in-time recovery window.

# 🗁 Backup Storage Options

Cloud backups can be stored in different storage systems.

| Storage type | Common use |
|---|---|
| Object storage | Long-term backup repositories |
| Block storage snapshots | Database volume snapshots |
| Managed backup vaults | Centralized backup policies |
| Archive storage | Long-term retention with slower retrieval |
| Cross-region storage | Regional disaster recovery |
| Offline or isolated storage | Additional protection from destructive attacks |

Storage selection should consider durability, access latency, retrieval costs, retention requirements, encryption, and regional availability.

# 🗁 Cross-Region Database Backups

Cross-region backups store database backup copies in a different geographical region.

```mermaid
flowchart TB
    subgraph R1[Primary Region]
        A[Production Database]
        B[Backup Process]
        A --> B
    end

    subgraph R2[Recovery Region]
        C[Cross-Region Backup Copy]
        D[Recovery Database]
    end

    B --> C
    C --> D
```

Benefits include:

* Protection against regional outages.
* Support for disaster recovery.
* Geographic separation of backup copies.
* Improved business continuity.

Consider:

* Cross-region transfer costs.
* Regional service availability.
* Data residency requirements.
* Encryption key availability.
* Recovery permissions.
* Backup replication delay.
* Recovery infrastructure capacity.

Cross-region backup copies do not guarantee immediate application recovery. The recovery environment must also be provisioned and tested.

# 🗁 Backup Consistency

A database backup must represent a recoverable and internally consistent database state.

Consistency requirements differ between logical backups, physical backups, storage snapshots, and managed database snapshots.

Important concepts include:

**Transaction consistency**

The backup should not contain an invalid mixture of partially committed transactions.

**Application consistency**

Related data across multiple databases or services may need coordinated backup procedures.

**Crash consistency**

A storage snapshot should be recoverable after an abrupt interruption, subject to the database engine's recovery mechanisms.

**Transaction-log continuity**

A point-in-time recovery process requires the necessary log records to be available and valid.

For applications that write to multiple databases, a separate coordination strategy may be needed to establish a consistent recovery point across services.

# 🗁 Database Backup Security

Backups are valuable targets because they often contain complete copies of sensitive business information.

Apply security controls throughout the backup lifecycle.

Important practices include:

* Use least-privilege backup permissions.
* Separate production and backup administrative roles.
* Encrypt backup data.
* Restrict access to backup repositories.
* Enable audit logging.
* Protect encryption keys.
* Use immutable retention where appropriate.
* Monitor unexpected backup deletion.
* Secure backup transfer connections.
* Test recovery permissions independently.
* Keep backup credentials out of source code.
* Review access policies regularly.

A compromised production administrator account should not automatically provide unrestricted control over every backup copy.

# 🗁 Backup Monitoring

Backup monitoring helps detect failed, incomplete, or delayed backups.

Important metrics include:

| Metric | Purpose |
|---|---|
| Backup success rate | Measures successful backup operations |
| Backup duration | Tracks time required to complete backups |
| Backup size | Identifies unexpected data growth |
| Backup age | Determines how recent the latest successful backup is |
| Retention compliance | Checks whether required copies are preserved |
| Log archival status | Verifies transaction-log continuity |
| Storage utilization | Tracks backup repository capacity |
| Backup transfer status | Monitors cross-region or remote copies |
| Recovery test status | Measures restoration readiness |
| Backup errors | Identifies failed operations |

Useful alerts include:

* Backup job failure.
* Backup not completed within the expected window.
* Transaction-log archival failure.
* Backup storage nearing capacity.
* Unexpected backup deletion.
* Missing cross-region backup copies.
* Backup retention policy changes.
* Failed recovery tests.

# 🗁 Backup Testing and Validation

A successful backup job does not prove that the database can be restored.

Backup validation should include actual restoration tests.

A practical validation process includes:

1. Select a recent backup.
2. Provision an isolated recovery environment.
3. Restore the backup.
4. Apply transaction logs if required.
5. Validate database integrity.
6. Check important tables and records.
7. Verify users, permissions, and database objects.
8. Run application-level tests.
9. Record recovery duration.
10. Document any failures.

```mermaid
flowchart TD
    A[Backup Created] --> B[Select Recovery Point]
    B --> C[Restore to Test Environment]
    C --> D[Apply Required Logs]
    D --> E[Validate Database]
    E --> F[Run Application Tests]
    F --> G{Recovery Successful?}
    G -->|Yes| H[Record Test Results]
    G -->|No| I[Investigate and Correct]
    I --> B
```

Recovery testing should be performed periodically and after significant changes to the database platform or backup configuration.

# 🗁 Practical Lab: PostgreSQL Backup and Restore

This lab demonstrates logical backup and restoration using PostgreSQL utilities.

**Requirements**

* PostgreSQL.
* `pg_dump`.
* `pg_restore`.
* A database user with appropriate permissions.

Create a sample database:

```bash
createdb -U postgres appdb
```

Connect to the database:

```bash
psql -U postgres -d appdb
```

Create a table:

```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(12, 2)
);
```

Insert sample records:

```sql
INSERT INTO employees (name, department, salary)
VALUES
    ('Alice', 'Engineering', 75000),
    ('Bob', 'Finance', 68000),
    ('Charlie', 'Operations', 62000);
```

Verify the records:

```sql
SELECT * FROM employees;
```

**Create a full logical database dump**

```bash
pg_dump \
  -U postgres \
  -d appdb \
  -F c \
  -f appdb-backup.dump
```

The custom format supports selective restoration and parallel restore options.

**Inspect the backup**

```bash
pg_restore -l appdb-backup.dump
```

**Create a restoration database**

```bash
createdb -U postgres appdb_restored
```

**Restore the backup**

```bash
pg_restore \
  -U postgres \
  -d appdb_restored \
  appdb-backup.dump
```

**Verify restored data**

```bash
psql -U postgres -d appdb_restored \
  -c "SELECT * FROM employees;"
```

**Create a plain SQL backup**

```bash
pg_dump \
  -U postgres \
  -d appdb \
  -F p \
  -f appdb-backup.sql
```

Restore the plain SQL backup:

```bash
createdb -U postgres appdb_sql_restored

psql \
  -U postgres \
  -d appdb_sql_restored \
  -f appdb-backup.sql
```

**Lab tasks**

1. Create backups in custom and plain SQL formats.
2. Restore a backup into a different database name.
3. Verify restored tables and indexes.
4. Add additional records and create another backup.
5. Delete a sample table and restore it from a backup into a test database.
6. Compare backup file sizes.
7. Measure backup and restoration durations.
8. Store a backup in a separate protected location.
9. Perform a scheduled backup using a script or automation tool.
10. Document the tested recovery procedure.

**Expected outcome**

A working PostgreSQL backup and restoration workflow using `pg_dump` and `pg_restore`.

# 🗁 Practical Lab: Automated Backup Script

Create a basic backup script for a PostgreSQL database.

Create `backup.sh`:

```bash
#!/usr/bin/env bash

set -euo pipefail

DB_NAME="appdb"
BACKUP_DIR="./backups"
TIMESTAMP="$(date +%Y%m%d_%H%M%S)"
BACKUP_FILE="${BACKUP_DIR}/${DB_NAME}_${TIMESTAMP}.dump"

mkdir -p "$BACKUP_DIR"

pg_dump \
  -U postgres \
  -d "$DB_NAME" \
  -F c \
  -f "$BACKUP_FILE"

if pg_restore -l "$BACKUP_FILE" >/dev/null; then
  echo "Backup created and archive listing verified:"
  echo "$BACKUP_FILE"
else
  echo "Backup validation failed." >&2
  exit 1
fi
```

Make the script executable:

```bash
chmod +x backup.sh
```

Run it:

```bash
./backup.sh
```

Example output:

```text
Backup created and archive listing verified:
./backups/appdb_20261201_084200.dump
```

The archive-listing check verifies that PostgreSQL can inspect the backup archive. It does not prove that a complete restoration will succeed.

For production use, also implement:

* Secure credential handling.
* Backup encryption.
* Remote storage upload.
* Retention cleanup.
* Monitoring and alerting.
* Restore testing.
* Logging.
* Failure notifications.
* Protection against overlapping backup jobs.

# 🗁 Common Database Backup Mistakes

**Treating replication as backup**

Replicas may reproduce accidental deletion or corruption.

**Storing backups only in production infrastructure**

A production compromise or regional failure may destroy both the database and its backups.

**Ignoring restoration testing**

An untested backup may be incomplete, corrupted, or unusable.

**Using excessive retention without cost planning**

Long retention periods can create unnecessary storage expenses.

**Ignoring transaction logs**

Point-in-time recovery may fail if required logs are missing.

**Using weak backup permissions**

Excessive privileges increase the risk of unauthorized deletion or modification.

**Ignoring encryption keys**

Encrypted backups cannot be restored if the required keys are unavailable.

**Assuming snapshots are always application-consistent**

Storage-level snapshots may require database-aware coordination.

**Failing to monitor backup jobs**

A failed backup can remain unnoticed until recovery is required.

# 🗁 Best Practices

* Define RPO and RTO before selecting backup methods.
* Automate database backups.
* Combine full backups with incremental or log-based methods where appropriate.
* Store backups separately from production infrastructure.
* Use cross-region copies for important disaster recovery requirements.
* Apply encryption at rest and in transit.
* Restrict backup access using least privilege.
* Protect critical backups with immutability where appropriate.
* Establish clear retention and lifecycle policies.
* Monitor backup success, age, duration, and storage usage.
* Test complete restoration procedures regularly.
* Validate database integrity after restoration.
* Protect encryption keys and recovery credentials.
* Document backup ownership and recovery responsibilities.
* Maintain independent backups even when database replication is enabled.

# 🗁 Knowledge Check

1. What is a database backup?
2. Why are database backups important?
3. What is the difference between full, incremental, and differential backups?
4. How does a snapshot backup work?
5. What is transaction-log backup?
6. What is the difference between logical and physical backups?
7. What is continuous backup?
8. Why is replication not a replacement for backup?
9. What is Recovery Point Objective?
10. What is Recovery Time Objective?
11. What is the 3-2-1 backup strategy?
12. Why are immutable backups useful?
13. What is point-in-time recovery?
14. Why should backup encryption keys be protected separately?
15. Why is restoration testing necessary?
16. What metrics should be monitored for backup operations?

# 🗁 Key Takeaways

* Database backups create recoverable copies of database information.
* Full, incremental, differential, snapshot, and transaction-log backups serve different purposes.
* Logical backups capture database objects and data in a logical representation.
* Physical backups capture database storage structures.
* RPO defines acceptable data loss, while RTO defines the target recovery duration.
* Backup retention determines how long recovery points remain available.
* The 3-2-1 strategy improves backup resilience.
* Immutable backups help protect against destructive modification and deletion.
* Cloud providers offer managed backup and recovery capabilities.
* Backup encryption, access control, monitoring, and validation are essential.
* Successful backup creation does not guarantee successful restoration.
* Regular recovery testing is necessary to establish confidence in backup systems.

# 🗁 Further Reading

* [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
* [PostgreSQL pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
* [MySQL Backup and Recovery](https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html)
* [Amazon RDS Backup and Restore](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_CommonTasks.BackupRestore.html)
* [AWS Backup Documentation](https://docs.aws.amazon.com/aws-backup/)
* [Google Cloud SQL Backup and Restore](https://cloud.google.com/sql/docs)
* [Azure SQL Database Automated Backups](https://learn.microsoft.com/azure/azure-sql/database/automated-backups-overview)
* [Azure Database for PostgreSQL](https://learn.microsoft.com/azure/postgresql/)
