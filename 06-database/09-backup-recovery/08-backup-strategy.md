# Backup Strategy

A database backup strategy is a structured plan for protecting data, recovering from failures, and meeting business continuity requirements.

It defines more than which backup command to execute. A complete strategy determines:

* What data must be protected.
* How frequently backups are created.
* Which backup methods are appropriate.
* How long backups are retained.
* Where backup copies are stored.
* How backups are secured.
* How backup integrity is verified.
* How restoration is performed.
* How recovery objectives are measured and tested.

A reliable strategy combines backup methods, transaction logs, independent storage, automation, monitoring, and regular recovery exercises.

# 🗁 Why a Backup Strategy Matters

A database can become unavailable or lose data for several reasons:

* Hardware failure.
* Storage corruption.
* Accidental deletion or modification.
* Application bugs.
* Database software defects.
* Ransomware and malicious activity.
* Human error.
* Natural disasters.
* Data center or cloud-region outages.
* Failed migrations or deployments.

A single backup command cannot address every scenario.

For example, a weekly full backup may protect against permanent storage failure, but it may not satisfy a business requirement to lose no more than five minutes of data.

Likewise, database replication may provide high availability but can replicate accidental deletions and corrupted transactions.

A backup strategy must address both data protection and practical recovery.

# 🗁 Define Business Recovery Requirements

Before selecting tools or schedules, identify the business requirements.

The most important requirements are:

* Data criticality.
* Recovery Point Objective.
* Recovery Time Objective.
* Maximum recovery window.
* Backup retention period.
* Regulatory and legal requirements.
* Acceptable operational cost.

# 🗁 Data Criticality Classification

Not every database requires the same level of protection.

A useful classification model is:

| Classification | Example | Typical protection priority |
| --- | --- | --- |
| Critical | Payment and financial systems | Very high |
| High | Customer accounts and orders | High |
| Medium | Internal business applications | Moderate |
| Low | Development and temporary databases | Lower |

Criticality determines how much infrastructure and operational effort should be invested in backup and recovery.

For example, losing five minutes of financial transactions may be unacceptable, while losing several hours of temporary development data may be tolerable.

# 🗁 Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

* RPO of 24 hours: the business can tolerate losing up to one day of data.
* RPO of one hour: the business can tolerate losing up to one hour of data.
* RPO of five minutes: the business can tolerate losing up to five minutes of data.
* RPO approaching zero: the system requires extremely low data loss, usually through carefully designed replication and recovery mechanisms.

A smaller RPO generally requires more frequent backups, continuous transaction-log protection, or replication.

# 🗁 Recovery Time Objective (RTO)

RTO defines the maximum acceptable time required to restore a service after an incident.

For example:

* RTO of 24 hours: service must be restored within one day.
* RTO of four hours: service must be restored within four hours.
* RTO of 30 minutes: service must be restored within 30 minutes.

RTO depends on more than backup availability.

It includes:

* Infrastructure provisioning.
* Backup retrieval.
* Database restoration.
* Transaction-log replay.
* Database validation.
* Application configuration.
* Network and DNS changes.
* Application startup and verification.

A backup that takes 12 hours to restore cannot satisfy a two-hour RTO without another recovery mechanism.

# 🗁 Example Recovery Requirements

Consider an e-commerce platform:

| System | RPO | RTO |
| --- | ---: | ---: |
| Payment database | 5 minutes | 30 minutes |
| Customer database | 15 minutes | 1 hour |
| Product catalog | 1 hour | 2 hours |
| Analytics database | 24 hours | 12 hours |

These values are illustrative. Actual targets must be established through business impact analysis.

# 🗁 Understand Backup Types

A backup strategy may combine several backup methods.

**Full backup**

Copies the complete selected dataset.

Advantages:

* Straightforward recovery.
* Independent baseline.
* Easier backup management.

Disadvantages:

* Larger storage requirements.
* Longer execution time.
* Greater network and I/O consumption.

**Incremental backup**

Copies changes since the previous backup in the backup chain.

Advantages:

* Smaller backup size.
* Reduced backup duration.
* Lower storage consumption.

Disadvantages:

* Recovery may require several backup components.
* Missing or corrupted chain components can prevent recovery.

**Differential backup**

Copies changes since the most recent full backup.

Advantages:

* Simpler recovery chain than many incremental designs.
* Faster restoration than replaying a long incremental chain in some environments.

Disadvantages:

* Backup size generally increases until the next full backup.
* More storage may be required than with incremental backups.

**Logical backup**

Exports database objects and data into a logical representation.

Examples include:

* SQL dumps.
* Table exports.
* Collection exports.
* Schema definitions.
* Database-specific export formats.

Logical backups are useful for selective restoration, migration, and portability.

**Physical backup**

Copies database files and other required physical storage components.

Physical backups are useful for restoring entire database instances or clusters.

**Storage snapshots**

Capture a point-in-time representation of storage.

Snapshots can be fast and space-efficient, but database consistency must be considered. They should be coordinated with the database or taken using a supported backup mechanism.

**Transaction-log and WAL archiving**

Preserves changes recorded after a baseline backup.

Examples:

* PostgreSQL WAL archiving.
* MySQL binary log archiving.
* MongoDB oplog-based continuous recovery mechanisms.

These mechanisms enable recovery to a more precise point in time.

# 🗁 Combine Backup Methods

No single backup type is ideal for every database.

A common approach is:

* Periodic full backups.
* Incremental or differential backups when supported.
* Continuous transaction-log archiving.
* Occasional logical exports.
* Independent off-site copies.
* Regular restoration tests.

For example:

```text
Sunday:
    Full backup

Monday:
    Incremental backup

Tuesday:
    Incremental backup

Wednesday:
    Incremental backup

Thursday:
    Incremental backup

Friday:
    Incremental backup

Saturday:
    Incremental backup

Continuous:
    Archive transaction logs
```

The exact schedule depends on the database engine, backup software, data volume, RPO, RTO, and storage budget.

# 🗁 PostgreSQL Backup Strategy

PostgreSQL supports logical backups, physical backups, WAL archiving, and point-in-time recovery.

A production strategy can combine:

* Physical base backups.
* Continuous WAL archiving.
* Periodic logical exports.
* Global object backups.
* Backup manifests and validation.
* Independent backup storage.

**Physical base backups**

Use `pg_basebackup` to create a physical backup of a PostgreSQL cluster.

```bash
pg_basebackup \
  -h localhost \
  -U backup_user \
  -D /backups/postgres/base \
  -Fp \
  -Xs \
  -P
```

The command creates a physical backup. The `-Xs` option includes required WAL using streaming mode.

For production systems, use a deliberate destination, retention policy, monitoring, and secure authentication.

**WAL archiving**

Enable continuous WAL archiving through PostgreSQL configuration.

```conf
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /backup/wal/%f && cp %p /backup/wal/%f'
```

The example illustrates the configuration concept. A production archive command should handle storage failures, retries, permissions, monitoring, and atomic file delivery appropriately.

WAL archiving enables recovery from a base backup to a supported recovery target.

**Logical exports**

Create database-level exports:

```bash
pg_dump -Fc \
  -U backup_user \
  -d shop \
  -f shop.dump
```

Back up cluster-wide objects separately:

```bash
pg_dumpall \
  --globals-only \
  -U backup_user \
  > globals.sql
```

A logical dump does not replace a physical backup and WAL archive when the requirement is full-cluster PITR.

**Verification**

Use:

```bash
pg_restore --list shop.dump
```

For supported physical backups containing a backup manifest:

```bash
pg_verifybackup /backups/postgres/base
```

Manifest verification checks backup files against the manifest. It does not prove that an application can successfully recover and operate.

**PostgreSQL strategy example**

```text
Every day:
    Physical base backup

Continuously:
    Archive WAL segments

Every week:
    Logical database export

After every backup:
    Verify backup completion and integrity

Periodically:
    Restore into an isolated PostgreSQL instance
```

Retention and frequency should be selected according to recovery objectives and storage capacity.

# 🗁 MySQL Backup Strategy

MySQL backup methods include logical exports, physical backups, binary logs, and storage-engine-aware backup tools.

A production strategy may combine:

* Full physical backups.
* Incremental physical backups where supported.
* Logical exports for portability and selective recovery.
* Continuous binary-log archiving.
* GTID or binary-log position tracking.
* Consistency validation.

**Logical backup**

Use `mysqldump`:

```bash
mysqldump \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  --source-data=2 \
  shop > shop.sql
```

`--single-transaction` provides a consistent snapshot for transactional tables such as InnoDB under appropriate conditions.

It does not guarantee consistency for nontransactional tables or protect against every concurrent DDL operation.

`--source-data=2` records binary-log coordinates as a commented statement in supported configurations.

**Binary-log archiving**

Enable binary logging:

```ini
[mysqld]
server_id = 1
log_bin = mysql-bin
binlog_format = ROW
```

Preserve binary logs independently from the production server.

Binary logs can be used to replay transactions after restoring a compatible full backup.

**GTID**

Global Transaction Identifiers help identify and track transactions across replication and recovery workflows.

A recovery plan should preserve the necessary GTID information or binary-log coordinates.

**Physical backup**

For larger databases, consider MySQL-aware physical backup tooling, such as:

* MySQL Enterprise Backup.
* Percona XtraBackup, subject to MySQL version and compatibility requirements.

Physical backup tooling can reduce restoration time compared with large logical exports.

**MySQL strategy example**

```text
Every day:
    Full physical backup

Every few hours:
    Incremental physical backup, if supported by the selected tool

Continuously:
    Archive binary logs

Every week:
    Logical export of critical databases and objects

Periodically:
    Restore and replay binary logs in an isolated environment
```

A backup plan must also protect user accounts, grants, stored routines, events, triggers, and relevant server configuration.

# 🗁 MongoDB Backup Strategy

MongoDB backup methods depend on whether the deployment uses a standalone server, replica set, or sharded cluster.

A strategy may combine:

* Managed continuous backup.
* Storage snapshots.
* `mongodump`.
* Oplog capture.
* Replica-set recovery procedures.
* Coordinated sharded-cluster backups.

**Logical backup**

Use `mongodump`:

```bash
mongodump \
  --uri="mongodb://backup_user@localhost:27017/shop" \
  --out=/backups/mongodb/shop
```

Restore with:

```bash
mongorestore \
  --uri="mongodb://restore_user@localhost:27017" \
  /backups/mongodb/shop
```

For point-in-time recovery, `mongodump` can capture oplog entries when used with the appropriate replica-set conditions and options.

```bash
mongodump \
  --uri="mongodb://backup_user@localhost:27017/?replicaSet=rs0" \
  --oplog \
  --out=/backups/mongodb/full
```

The resulting backup must be restored using a compatible procedure that applies the captured oplog.

**Replica-set considerations**

A replica set provides redundancy and availability.

It does not replace independent backups because unwanted writes and deletions can propagate to other members.

Backup operations should consider:

* Replication lag.
* Snapshot consistency.
* Oplog retention.
* Backup member selection.
* Recovery point requirements.

**Sharded-cluster considerations**

A sharded cluster contains multiple shards and configuration metadata.

A consistent backup requires coordination across the cluster.

Independent snapshots of different shards may represent different logical points in time. Follow a supported MongoDB backup procedure that accounts for sharding metadata, balancing, writes, and consistency.

**MongoDB strategy example**

```text
Continuously:
    Managed backup or supported continuous backup mechanism

Periodically:
    Coordinated snapshots

Weekly:
    Logical export for portability

During backup:
    Preserve required oplog history

Periodically:
    Restore a replica set or sharded cluster in isolation
```

For large production deployments, managed backup services or MongoDB-supported backup tooling may be more appropriate than relying only on `mongodump`.

# 🗁 Redis Backup Strategy

Redis uses RDB snapshots and Append Only Files (AOF) for persistence.

A strategy can combine:

* Periodic RDB snapshots.
* AOF persistence where appropriate.
* Independent copies of persistence files.
* Replication for availability.
* Application-level export of critical data.

**RDB backup**

RDB creates point-in-time snapshots.

```redis
BGSAVE
```

Copy the completed RDB file to independent storage after verifying that the snapshot operation completed successfully.

**AOF backup**

AOF records write operations.

When multipart AOF is enabled, backup procedures must preserve the manifest, base file, and incremental files as one consistent backup set.

Do not copy only one component of an active multipart AOF and assume it is independently recoverable.

**Important distinction**

Redis RDB and AOF provide persistence, but ordinary Redis persistence does not provide the same general-purpose transaction-log PITR workflow as PostgreSQL WAL archiving.

Replication provides availability, not independent backup protection.

# 🗁 Follow the 3-2-1 Backup Rule

The 3-2-1 rule is a practical foundation for backup storage.

* Keep at least three copies of important data.
* Store copies on at least two different storage types or systems.
* Keep at least one copy off-site.

Example:

```text
Copy 1:
    Production database

Copy 2:
    Local backup storage

Copy 3:
    Remote object storage
```

This reduces dependence on a single server, storage device, or physical location.

# 🗁 Extend the Rule: 3-2-1-1-0

The extended rule adds two important protections.

* Three copies.
* Two storage types or systems.
* One off-site copy.
* One offline or immutable copy.
* Zero known backup verification errors.

Immutable storage helps prevent attackers or compromised production credentials from deleting or modifying backup copies during a defined retention period.

An offline copy provides additional isolation from online attacks.

The zero-error goal requires automated verification and successful recovery testing, not merely a successful backup command.

# 🗁 Off-Site Backup Storage

Off-site backups protect against failures affecting the primary location.

Possible destinations include:

* Cloud object storage.
* A separate cloud account.
* A separate cloud region.
* A remote data center.
* Offline backup media.

Examples of object storage include Amazon S3, Azure Blob Storage, and Google Cloud Storage.

Important considerations:

* Network bandwidth.
* Transfer costs.
* Storage costs.
* Encryption.
* Access permissions.
* Retention and lifecycle policies.
* Recovery download time.
* Regional availability.

An off-site backup is only useful if it can be retrieved within the required recovery window.

# 🗁 Immutable and Air-Gapped Backups

An immutable backup cannot be modified or deleted during its protected retention period, subject to the storage platform's controls.

Air-gapped backups are isolated from normal production network access.

These approaches reduce the impact of:

* Ransomware.
* Stolen credentials.
* Malicious administrators.
* Accidental deletion.
* Compromised automation systems.

Examples include:

* Object storage with retention lock.
* Write-once storage.
* Offline removable media.
* Isolated backup infrastructure.

Protect the configuration and administrative credentials that control immutability. A backup system that shares unrestricted administrative access with production is not sufficiently isolated.

# 🗁 Encryption and Backup Security

Database backups often contain complete copies of sensitive information.

Protect them as carefully as production databases.

**Encryption at rest**

Encrypt backup files and storage volumes.

Examples:

* Filesystem encryption.
* Encrypted database backup files.
* Cloud object-storage encryption.
* Customer-managed encryption keys.

**Encryption in transit**

Use encrypted network connections when transferring backups.

Examples:

* TLS.
* SSH.
* Secure VPN tunnels.
* Encrypted storage transfer protocols.

**Access control**

Use dedicated backup identities with narrowly scoped permissions.

Separate permissions for:

* Creating backups.
* Reading backup files.
* Restoring backups.
* Managing retention.
* Deleting backups.
* Managing encryption keys.

**Separation of duties**

The production database administrator should not automatically have unrestricted permission to delete every backup copy.

Use separate administrative roles and accounts where practical.

**Secrets management**

Store credentials and encryption keys in an appropriate secrets-management system.

Avoid:

* Hardcoding passwords in scripts.
* Committing credentials to Git.
* Sharing production credentials with backup operators unnecessarily.
* Storing encryption keys beside the only encrypted backup copy.

A recovery plan must preserve access to the required keys without making them vulnerable to the same incident as the backups.

# 🗁 Design a Retention Policy

Retention determines how long backup copies remain available.

A useful policy may define several retention tiers.

| Backup category | Example retention |
| --- | --- |
| Hourly recovery points | 48 hours |
| Daily backups | 14 days |
| Weekly backups | 8 weeks |
| Monthly backups | 12 months |
| Annual backups | As required by policy |

These are illustrative values, not universal recommendations.

Actual retention must account for:

* Business recovery needs.
* Regulatory requirements.
* Legal holds.
* Data privacy obligations.
* Storage costs.
* Recovery-point coverage.
* Backup-chain dependencies.

# 🗁 Operational and Long-Term Retention

Operational retention supports recent recovery operations.

For example, daily backups may be retained for two weeks to recover from recent application errors.

Long-term retention supports historical recovery, audits, and compliance.

For example, monthly backups may be retained for several years if required by business policy.

Retention should also account for transaction logs and incremental backup dependencies.

Deleting a required base backup or log segment can make dependent recovery points unusable.

# 🗁 Backup Lifecycle Management

A backup lifecycle can follow these stages:

```text
Create
  |
  v
Validate
  |
  v
Encrypt
  |
  v
Transfer
  |
  v
Store
  |
  v
Monitor
  |
  v
Retain
  |
  v
Expire
  |
  v
Securely Delete
```

Automated lifecycle policies reduce manual work.

However, expiration policies must understand backup dependencies and legal retention requirements.

# 🗁 Schedule Backup Jobs

Backup schedules should reflect the workload and recovery requirements.

A typical schedule may include:

| Activity | Example frequency |
| --- | --- |
| Full backup | Daily or weekly |
| Incremental backup | Hourly or daily |
| Differential backup | Daily |
| Transaction-log archiving | Continuous |
| Logical exports | Daily or weekly |
| Integrity verification | After creation and periodically |
| Restore testing | Monthly or quarterly |

The correct schedule depends on the selected backup technology.

For example, an incremental backup system may not support the same scheduling model as a database-native WAL archive.

Avoid overlapping backup jobs that cause excessive disk I/O, CPU usage, or storage contention.

# 🗁 Backup Windows

A backup window is the period during which a backup operation is expected to run.

Consider:

* Peak and off-peak traffic.
* Database write activity.
* Disk throughput.
* CPU utilization.
* Network bandwidth.
* Storage performance.
* Backup duration.
* Replication impact.

A backup that runs during peak traffic may affect application performance.

Where supported, use a dedicated replica or backup infrastructure, while still ensuring consistency and understanding replication lag.

# 🗁 Automate Backup Operations

Manual backup execution is error-prone.

Automation provides repeatability and predictable execution.

A backup automation workflow may perform:

```text
1. Validate configuration
2. Check storage availability
3. Start database backup
4. Record execution metadata
5. Verify backup completion
6. Calculate or validate checksums
7. Encrypt backup
8. Transfer backup to remote storage
9. Confirm remote object availability
10. Update backup inventory
11. Publish metrics
12. Send status notification
```

Automation can be implemented using:

* Cron.
* Systemd timers.
* Kubernetes CronJobs.
* Cloud-native scheduled jobs.
* Dedicated backup orchestration platforms.
* CI/CD pipelines for controlled backup workflows.

Use appropriate job locking to prevent unintended overlapping executions.

# 🗁 Make Backup Jobs Idempotent

An automated backup workflow should handle retries safely.

For example, a retry should not accidentally overwrite a previously verified backup or produce an incomplete backup that appears successful.

Useful techniques include:

* Unique backup identifiers.
* Temporary output locations.
* Atomic publication after validation.
* Explicit completion markers.
* Metadata records.
* Retry limits.
* Failure notifications.

Example backup naming convention:

```text
postgres-shop-2026-11-27T010000Z
mysql-orders-2026-11-27T020000Z
mongodb-users-2026-11-27T030000Z
redis-cache-2026-11-27T040000Z
```

Include the database identity, backup type, timestamp, and relevant environment information.

# 🗁 Monitor Backup Operations

A backup job returning exit code zero is not sufficient evidence of recoverability.

Monitor operational metrics and backup quality.

| Metric | What it tells you |
| --- | --- |
| Backup success rate | Frequency of successful jobs |
| Last successful backup | Most recent verified recovery point |
| Backup age | Time since the latest usable backup |
| Backup duration | Time required to create backups |
| Backup throughput | Data processed per unit of time |
| Backup size | Storage consumption |
| Storage utilization | Remaining capacity |
| WAL archive lag | Delay in archiving PostgreSQL WAL |
| Binary-log archive lag | Delay in preserving MySQL binary logs |
| Replication lag | Delay between primary and replica |
| Checksum failures | Detected integrity problems |
| Restore duration | Time required for recovery |

Monitoring should detect missing backups, not only failed backup processes.

For example, if a daily backup normally completes at 02:00 but no successful backup exists by 04:00, the system should generate an alert.

# 🗁 Backup Alerts

Useful alert conditions include:

* Backup job failed.
* Backup exceeded its expected duration.
* No successful backup within the required interval.
* Remote upload failed.
* Backup storage is nearly full.
* WAL or binary-log archiving is delayed.
* Backup checksum validation failed.
* Backup retention is not being enforced.
* Restore test failed.
* Encryption key or credential access failed.

Alerts should reach the responsible operations team through an appropriate notification channel.

# 🗁 Verify Backup Integrity

A backup must be validated before it is trusted.

Possible validation methods include:

**Checksums**

Checksums can detect unexpected changes to backup files.

Example:

```bash
sha256sum backup.tar.gz > backup.tar.gz.sha256
```

Verify later:

```bash
sha256sum -c backup.tar.gz.sha256
```

A checksum detects accidental modification or corruption when compared with a trusted checksum. It does not prove that the database backup is logically recoverable.

**Backup manifests**

Some backup tools generate manifests containing file metadata and checksums.

Use the database tool's verification mechanism when available.

**Archive inspection**

Confirm that expected files exist inside the backup archive.

```bash
tar -tzf backup.tar.gz
```

**Database-aware validation**

Use database-specific tools to inspect backup metadata and validate supported structures.

**Test restoration**

Restore the backup into an isolated environment and verify that the database starts and contains the expected data.

This is the strongest practical validation of the complete recovery process.

# 🗁 Test Restoration Regularly

A successful backup is not the same as a successful recovery.

Restoration testing verifies that:

* Backup files are complete.
* Required logs are available.
* Encryption keys can be accessed.
* Credentials work.
* Database software is compatible.
* Recovery procedures are correct.
* Applications can connect to the restored database.
* RPO and RTO targets are achievable.

A practical restoration exercise:

```text
1. Select a backup recovery point
2. Provision an isolated environment
3. Retrieve the backup
4. Retrieve required transaction logs
5. Decrypt and verify backup files
6. Restore the database
7. Replay logs if required
8. Validate schemas and data
9. Run application-level checks
10. Record restoration duration
11. Compare results with RPO and RTO
12. Document problems and improvements
```

Restore testing should happen regularly and after significant changes to backup tooling or infrastructure.

# 🗁 Recovery Validation

Database restoration should include more than checking whether the server starts.

Useful checks include:

* Expected databases and schemas exist.
* Critical tables and collections exist.
* Expected row or document counts are plausible.
* Important constraints and indexes are present.
* Roles and permissions are correct.
* Recent transactions are available.
* Application queries work.
* Data consistency checks pass.
* Background jobs and integrations behave correctly.

For important systems, perform application-level validation using representative business workflows.

# 🗁 Plan Backup Capacity

Backup infrastructure requires capacity planning.

Estimate:

* Current database size.
* Daily change rate.
* Full backup size.
* Incremental backup size.
* Transaction-log volume.
* Compression ratio.
* Deduplication effectiveness.
* Retention period.
* Number of backup copies.
* Expected database growth.

A simplified storage estimate:

\[
S = \sum_{i=1}^{n} B_i + L + M
\]

Where:

* \(S\) = required storage.
* \(B_i\) = retained backup sizes.
* \(L\) = retained transaction-log storage.
* \(M\) = metadata and operational overhead.

For example:

```text
Full backup:             500 GB
Daily incremental:        20 GB
Daily incremental count:  7
WAL archives:              80 GB
Metadata and overhead:    10 GB

Estimated storage:
500 + (20 × 7) + 80 + 10

= 730 GB
```

This estimate excludes additional copies, storage overhead, growth, and temporary backup space.

# 🗁 Compression and Deduplication

Compression reduces storage consumption and network transfer volume.

Deduplication stores repeated data more efficiently when supported by the backup system.

However, both have tradeoffs:

* Compression consumes CPU.
* Deduplication requires metadata and processing.
* Highly compressed data may provide limited additional compression.
* Encryption before deduplication can reduce deduplication effectiveness.
* Restoration may require additional processing.

Measure performance using actual database workloads rather than assuming compression is always beneficial.

# 🗁 Protect Production Performance

Backups can affect production systems.

Potential impacts include:

* Increased disk reads.
* CPU consumption.
* Network saturation.
* Lock contention.
* Increased replication lag.
* Storage pressure.
* Longer query response times.

Possible mitigation techniques:

* Schedule backups during suitable periods.
* Use supported replica-based backups.
* Throttle backup throughput where appropriate.
* Monitor database performance during backup.
* Use dedicated storage and network paths.
* Avoid unnecessary duplicate exports.

A backup strategy should protect data without creating unacceptable production instability.

# 🗁 Maintain Application Consistency

A database is often only one component of an application.

Other components may include:

* Multiple databases.
* Object storage.
* Uploaded files.
* Search indexes.
* Message queues.
* Configuration stores.
* Encryption keys.
* External services.

Restoring only the database may leave the application inconsistent.

For example, an order database may reference invoice files stored in object storage. If the database is restored to an earlier point but the files are not, some records may reference missing documents.

Design a coordinated recovery process for related systems.

# 🗁 Define a Consistent Recovery Point

When several systems must be recovered together, establish a consistency strategy.

Possible techniques include:

* Coordinated snapshots.
* Application quiescing.
* Database transaction boundaries.
* Event logs.
* Outbox patterns.
* Versioned object storage.
* Recovery checkpoints.

The objective is to ensure that related components represent a compatible state.

# 🗁 Define Backup Scope

A database backup strategy must specify exactly what is protected.

Consider these categories:

| Category | Examples |
| --- | --- |
| Database data | Tables, rows, documents, indexes |
| Schema definitions | Tables, views, constraints |
| Database users | Roles, accounts, permissions |
| Global objects | PostgreSQL roles and tablespaces |
| Server configuration | Database settings and configuration files |
| Transaction logs | WAL, binary logs, oplog history |
| Encryption material | Required keys and key references |
| Certificates | TLS certificates and trust configuration |
| Application dependencies | Files, object storage, queues |
| Operational metadata | Backup manifests and recovery instructions |

A logical database export may not contain every required server-level object.

Maintain a documented inventory of backup scope and exclusions.

# 🗁 Separate Backup Infrastructure from Production

Backup infrastructure should remain recoverable even if production infrastructure is compromised.

Recommended controls include:

* Separate backup storage accounts.
* Independent backup credentials.
* Restricted network access.
* Immutable retention.
* Offline copies where appropriate.
* Separate administrative identities.
* Independent monitoring.
* Protected encryption-key recovery procedures.

Do not make the entire backup system dependent on the same production server, credentials, and administrative permissions.

# 🗁 Backup Strategy for a Small Application

Consider a small application using PostgreSQL.

Requirements:

```text
RPO: 24 hours
RTO: 8 hours

Database size: 50 GB
Workload: Moderate
Availability requirement: Standard
```

A reasonable starting strategy:

```text
Daily:
    Full physical backup

Continuously:
    WAL archiving if PITR is required

Weekly:
    Logical database export

Storage:
    Local backup copy
    Remote object-storage copy

Security:
    Encryption at rest
    Dedicated backup credentials

Retention:
    Daily backups for 14 days
    Weekly backups for 8 weeks

Verification:
    Automated backup validation

Recovery testing:
    Monthly isolated restore
```

This design is relatively simple and can be adapted as the application grows.

# 🗁 Backup Strategy for a High-Availability Production System

Consider a large production application with strict availability requirements.

Requirements:

```text
RPO: 5 minutes
RTO: 30 minutes

Database size: 5 TB
Workload: High
Availability requirement: Critical
```

A possible architecture:

```text
                    Application
                         |
                         v
                  Primary Database
                         |
              +----------+----------+
              |                     |
              v                     v
         Read Replica          WAL / Log Archive
              |                     |
              |                     v
              |              Backup Infrastructure
              |                     |
              |          +----------+----------+
              |          |                     |
              |          v                     v
              |     Local Backup         Remote Storage
              |                                |
              |                                v
              |                         Immutable Copy
              |
              v
         Monitoring
```

The design may include:

* Synchronous or asynchronous replication according to availability requirements.
* Frequent physical backups.
* Continuous transaction-log archiving.
* Immutable remote backups.
* Independent backup credentials.
* Automated backup verification.
* Tested failover and failback procedures.
* Regular recovery exercises.
* Capacity planning for rapid restoration.

Replication helps maintain service availability, while independent backups protect against logical corruption, accidental deletion, and historical recovery requirements.

A 30-minute RTO should be demonstrated through measured recovery exercises. It should not be assumed merely because a replica exists.

# 🗁 Common Backup Strategy Mistakes

**Treating replication as backup**

Replication can copy accidental changes and corruption.

**Keeping every backup on the production server**

A production failure may destroy both the database and its backups.

**Never testing restoration**

A backup may be incomplete, corrupted, or incompatible with the recovery environment.

**Ignoring transaction logs**

A full backup alone may not satisfy a short RPO.

**Using one retention period for everything**

Different workloads and legal requirements need different retention policies.

**Sharing unrestricted credentials**

A compromised production account may be able to delete backup copies.

**Ignoring database configuration**

Restoring data without required roles, settings, certificates, and keys may leave the application unusable.

**Failing to monitor backup age**

A backup process can silently stop running even when no explicit failure is reported.

**Ignoring recovery performance**

A large backup may take longer to download and restore than the business can tolerate.

**Deleting backup dependencies**

Removing required base backups or transaction logs can invalidate later recovery points.

# 🗁 Practical Exercises

**Exercise: Define recovery objectives**

Choose a database-backed application and define:

* Data criticality.
* RPO.
* RTO.
* Maximum acceptable recovery window.
* Retention requirements.

Explain why each objective is appropriate.

**Exercise: Design a backup schedule**

Create a weekly backup schedule using:

* Full backups.
* Incremental backups.
* Transaction-log archiving.
* Integrity verification.
* Restore testing.

Explain how the schedule satisfies the selected RPO.

**Exercise: Estimate storage requirements**

Assume:

```text
Database size: 1 TB
Daily changed data: 40 GB
Full backup frequency: Weekly
Retention: 30 days
Transaction logs: 15 GB per day
```

Estimate storage requirements and account for additional backup copies.

**Exercise: Design a PostgreSQL recovery strategy**

Create a plan using:

* `pg_basebackup`.
* WAL archiving.
* Logical exports.
* `pg_verifybackup`.
* An isolated restore environment.

Explain how you would recover to a specific point in time.

**Exercise: Design a ransomware-resistant backup architecture**

Create an architecture using:

* Separate backup credentials.
* Off-site storage.
* Immutable copies.
* Offline protection.
* Independent recovery access.

Explain how the design limits damage from compromised production credentials.

**Exercise: Conduct a restore drill**

Restore a database into an isolated environment.

Record:

* Backup identifier.
* Backup age.
* Restoration start time.
* Restoration completion time.
* Data validation results.
* Achieved RPO.
* Achieved RTO.

Document any problems discovered during the exercise.

# 🗁 Knowledge Check

* What is the difference between RPO and RTO?
* Why is a backup strategy more than a backup command?
* When would you choose a physical backup over a logical backup?
* What is the purpose of WAL or binary-log archiving?
* Why does replication not replace independent backups?
* What does the 3-2-1 backup rule mean?
* What additional protections does 3-2-1-1-0 introduce?
* Why should backup credentials be separated from production credentials?
* What is the difference between backup integrity verification and restoration testing?
* Why must retention policies account for incremental backup dependencies?
* What is the purpose of immutable storage?
* Why should related databases and external files be recovered consistently?
* Which backup metrics should trigger operational alerts?
* How can a backup strategy demonstrate that its RTO is achievable?

# 🗁 Key Takeaways

* A backup strategy begins with business recovery requirements.
* RPO determines acceptable data loss; RTO determines acceptable recovery time.
* Full, incremental, differential, logical, physical, and log-based backups serve different purposes.
* Combining base backups with transaction-log archiving enables point-in-time recovery.
* PostgreSQL, MySQL, MongoDB, and Redis require engine-specific backup procedures.
* Replication and snapshots do not automatically replace independent backups.
* The 3-2-1-1-0 approach improves resilience against storage failures and ransomware.
* Encryption, access control, immutable storage, and independent credentials protect backup copies.
* Retention policies must account for business, legal, and technical requirements.
* Monitoring must detect missing, delayed, corrupted, and unusable backups.
* Application dependencies and configuration must be included in recovery planning.
* Regular isolated restoration tests provide the strongest practical evidence of recoverability.

# 🗁 Further Reading

* PostgreSQL Backup and Restore: <https://www.postgresql.org/docs/current/backup.html>
* PostgreSQL Continuous Archiving and PITR: <https://www.postgresql.org/docs/current/continuous-archiving.html>
* MySQL Backup and Recovery: <https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html>
* MongoDB Backup Methods: <https://www.mongodb.com/docs/manual/core/backups/>
* Redis Persistence: <https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/>
* AWS Backup Documentation: <https://docs.aws.amazon.com/aws-backup/>
* Microsoft Azure Backup Documentation: <https://learn.microsoft.com/en-us/azure/backup/>
* Google Cloud Backup and DR: <https://cloud.google.com/backup-disaster-recovery/docs>
