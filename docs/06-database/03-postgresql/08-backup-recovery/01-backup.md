# PostgreSQL Backup Fundamentals

Database backups are essential for protecting data against accidental deletion, hardware failures, software errors, security incidents, and infrastructure disasters.

A backup is a recoverable copy of database data that can be used to restore a database to a previous state or recover it on another server.

PostgreSQL provides several backup and recovery mechanisms, including:

* SQL-based logical backups.
* Physical backups of the database cluster.
* Continuous WAL archiving.
* Point-in-time recovery (PITR).
* Streaming replication and standby servers.

Choosing the appropriate backup strategy depends on database size, recovery requirements, infrastructure, and acceptable data loss.

# 🗁 Why Database Backups Matter

A production database can become unavailable or lose data for several reasons:

| Scenario | Possible Impact |
| --- | --- |
| Accidental deletion | Important records are removed |
| Hardware failure | Database storage becomes unavailable |
| Disk corruption | Database files become damaged |
| Software bugs | Incorrect data modifications |
| Human error | Tables or databases are dropped |
| Ransomware | Database files become inaccessible |
| Infrastructure failure | Entire database server becomes unavailable |
| Natural disaster | Primary infrastructure is destroyed |

A reliable backup strategy provides a way to recover from these situations.

# 🗁 Backup vs Replication

Backup and replication are different mechanisms.

**Backup**

Creates recoverable copies of database data at particular points in time or through a continuous backup process.

**Replication**

Maintains copies of database changes on one or more other servers.

| Feature | Backup | Replication |
| --- | --- | --- |
| Primary purpose | Data recovery | Availability and redundancy |
| Historical recovery | Possible with suitable backups and WAL | Not inherently provided |
| Accidental deletion protection | Yes, if a usable earlier backup exists | No, changes may replicate |
| Hardware failure recovery | Yes | Can support failover |
| Point-in-time recovery | Possible with WAL archiving | Not by itself |
| Independent recovery copy | Can be stored separately | Usually remains synchronized |

Replication does not replace backups.

For example, if someone accidentally deletes an important table on the primary server, that deletion can also reach the standby server.

A backup taken before the deletion may provide a recovery path.

# 🗁 PostgreSQL Backup Types

PostgreSQL supports two fundamental backup approaches.

**Logical Backup**

A logical backup exports database objects and data into a logical representation.

Common tools:

* `pg_dump`
* `pg_dumpall`
* `pg_restore`

Logical backups are useful for:

* Backing up individual databases.
* Migrating between PostgreSQL servers.
* Restoring selected database objects.
* Inspecting or transforming exported SQL.

**Physical Backup**

A physical backup copies PostgreSQL's underlying database files.

Common methods:

* Filesystem-level backups made safely.
* `pg_basebackup`.
* Storage snapshots coordinated with PostgreSQL backup procedures.

Physical backups are useful for:

* Recovering entire database clusters.
* Large production databases.
* Continuous archiving and point-in-time recovery.
* Establishing standby servers.

# 🗁 Logical vs Physical Backup

| Feature | Logical Backup | Physical Backup |
| --- | --- | --- |
| Backup level | Database objects and data | Database cluster files |
| Common tools | `pg_dump`, `pg_dumpall` | `pg_basebackup` |
| Selective restoration | Yes | Usually requires additional recovery work |
| Portability | Generally more portable | Depends on PostgreSQL compatibility and platform requirements |
| Backup representation | SQL or archive format | Physical files |
| Cluster-wide recovery | Requires separate handling of global objects | Can preserve the cluster |
| Point-in-time recovery | Not by itself | Supported with WAL archiving |
| Typical use | Migration and selective restoration | Full cluster recovery and PITR |

Logical and physical backups complement each other.

A production backup strategy may use both.

# 🗁 PostgreSQL Backup Tools

PostgreSQL includes several utilities for backup operations.

| Tool | Purpose |
| --- | --- |
| `pg_dump` | Exports one database |
| `pg_dumpall` | Exports all databases and global objects as SQL |
| `pg_restore` | Restores non-plain-text `pg_dump` archives |
| `pg_basebackup` | Creates a physical base backup |
| `pg_verifybackup` | Verifies supported physical backup manifests |
| `pg_receivewal` | Receives WAL from a PostgreSQL server |
| `psql` | Executes SQL scripts and restores plain SQL dumps |
| `pg_archivecleanup` | Removes older WAL files from archive storage when appropriate |

These tools serve different purposes and should not be treated as interchangeable.

# 🗁 Backup Scope

Before designing a backup strategy, understand what must be protected.

A PostgreSQL installation contains more than application tables.

Important components include:

**Database Objects**

* Tables.
* Indexes.
* Views.
* Materialized views.
* Functions.
* Procedures.
* Triggers.
* Sequences.
* Schemas.

**Global Objects**

* Database roles.
* Role memberships.
* Tablespaces.

**Cluster Data**

* Database files.
* Transaction status information.
* WAL files.
* Configuration files and related operational settings.

A single `pg_dump` does not back up every database in the cluster or all global objects.

For cluster-wide logical exports, `pg_dumpall` can include global objects and database contents.

Physical backups preserve the database cluster files, but configuration files outside the data directory may need separate protection.

# 🗁 Backup Frequency

Backup frequency determines how often recoverable copies are created.

Example backup schedule:

| Backup Type | Example Frequency |
| --- | --- |
| Full logical backup | Daily |
| Global objects backup | Daily |
| Physical base backup | Daily or weekly |
| WAL archiving | Continuously |
| Backup verification | Regularly |
| Recovery testing | Regularly |

The appropriate schedule depends on:

* Database size.
* Transaction volume.
* Recovery Point Objective (RPO).
* Recovery Time Objective (RTO).
* Storage capacity.
* Backup duration.
* Infrastructure requirements.

A backup schedule should be designed around recovery objectives rather than convenience alone.

# 🗁 RPO and RTO

Two important concepts in disaster recovery are Recovery Point Objective and Recovery Time Objective.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

If the RPO is 15 minutes, the recovery strategy should aim to limit data loss to no more than 15 minutes.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore service after a failure.

For example:

If the RTO is one hour, the recovery process should aim to make the database available again within one hour.

Example:

```text
Database Failure
       |
       v
  Last Recoverable
      Point
       |
       v
  Data Loss Window
       |
       v
  Recovery Process
       |
       v
 Database Available
```

RPO focuses on data loss.

RTO focuses on service restoration time.

# 🗁 Backup Retention Policy

A retention policy defines how long backup copies are stored.

Example:

| Backup Category | Retention |
| --- | --- |
| Daily backups | 7 days |
| Weekly backups | 4 weeks |
| Monthly backups | 12 months |
| Annual backups | According to compliance requirements |

A retention policy should balance:

* Storage costs.
* Recovery requirements.
* Legal and compliance obligations.
* Security requirements.
* Historical data needs.

Never delete backups that are still required by the recovery plan.

WAL retention must also be coordinated with physical backups and recovery requirements.

# 🗁 Backup Storage Locations

Backup files should not exist only on the same storage device as the production database.

If the database disk fails, backups stored on that disk may also become unavailable.

Common storage destinations include:

* Separate physical disks.
* Dedicated backup servers.
* Network-attached storage.
* Object storage.
* Cloud storage.
* Offline storage.
* Immutable backup repositories.

A useful strategy is to maintain multiple independent copies.

The 3-2-1 backup principle is a common approach:

* Maintain at least three copies of important data.
* Store copies on at least two different types of storage.
* Keep at least one copy off-site.

For production systems, immutable or offline copies can provide additional protection against ransomware and destructive administrative mistakes.

# 🗁 Backup Security

Database backups may contain sensitive information.

They should receive security protections similar to the production database.

Important practices:

* Encrypt backups at rest.
* Use encrypted connections for backup transfers.
* Restrict backup access.
* Protect encryption keys separately.
* Avoid storing passwords in scripts.
* Use dedicated backup roles where possible.
* Audit backup access.
* Protect object-storage permissions.
* Use immutable retention where appropriate.
* Test restoration without exposing sensitive production data.

A backup that cannot be accessed by unauthorized users but cannot be recovered by authorized administrators is also an operational failure.

Protect both confidentiality and recoverability.

# 🗁 Backup Consistency

A backup must represent a database state that PostgreSQL can recover correctly.

PostgreSQL uses Multi-Version Concurrency Control (MVCC), WAL, and recovery mechanisms to maintain database consistency.

Logical backups use PostgreSQL's database export mechanisms to obtain a consistent logical view.

Physical backups require a valid physical backup procedure.

Simply copying a running PostgreSQL data directory with ordinary filesystem commands is not a safe general-purpose backup method.

For physical backups, use supported mechanisms such as `pg_basebackup` or a properly coordinated filesystem snapshot procedure.

# 🗁 Backup Verification

A backup should never be considered reliable merely because the backup command completed successfully.

Verification should include:

* Checking the command's exit status.
* Checking backup file existence and size.
* Inspecting archive contents where applicable.
* Verifying backup manifests for supported physical backups.
* Checking WAL archive continuity.
* Testing restoration in an isolated environment.
* Confirming that restored databases contain expected objects and data.
* Measuring actual recovery time.

For physical backups created with a backup manifest, PostgreSQL provides:

```bash
pg_verifybackup /path/to/backup
```

This verifies backup contents against the manifest and performs additional checks.

Verification does not replace an actual restore test.

# 🗁 Backup Monitoring

A production backup process should be monitored independently of the database application.

Useful metrics include:

| Metric | Purpose |
| --- | --- |
| Last successful backup | Detect missing backups |
| Backup duration | Identify performance changes |
| Backup size | Detect unexpected changes |
| Backup failure count | Identify operational problems |
| WAL archive status | Detect archival failures |
| Storage utilization | Prevent backup storage exhaustion |
| Backup retention | Confirm required copies remain available |
| Restore test result | Validate recoverability |

Alert when backups fail, become overdue, or exceed expected duration.

A successful backup job does not guarantee a successful recovery. Restoration must be tested regularly.

# 🗁 Example Backup Strategy

Consider an application database with these requirements:

* Maximum acceptable data loss: 15 minutes.
* Maximum recovery time: 1 hour.
* Database size: 200 GB.
* Continuous application writes.
* Production availability requirements.

A possible strategy:

```text
                 PostgreSQL
                      |
          +-----------+-----------+
          |                       |
          v                       v
    Physical Base Backup      WAL Archiving
       Every Day              Continuously
          |                       |
          +-----------+-----------+
                      |
                      v
              Separate Storage
                      |
                      v
             Backup Verification
                      |
                      v
               Restore Testing
```

The base backup provides the starting point for physical recovery.

Archived WAL allows recovery to a later point in time.

Actual RPO and RTO depend on WAL archival frequency, backup duration, storage performance, recovery procedures, and testing results.

# 🗁 Practical Exercises

**Exercise: Understand Backup Types**

* Explain logical and physical backups.
* Identify which PostgreSQL tool is appropriate for each type.
* Compare selective restoration with full-cluster recovery.
* Explain why replication is not a backup.

**Exercise: Define Recovery Objectives**

* Choose an example application.
* Define an acceptable RPO.
* Define an acceptable RTO.
* Design a backup schedule that supports those objectives.

**Exercise: Design a Retention Policy**

* Create a daily, weekly, and monthly backup schedule.
* Select a storage destination.
* Define backup retention periods.
* Explain how you would protect against ransomware.

**Exercise: Design Backup Verification**

* Define checks for backup file integrity.
* Define a restore-testing schedule.
* Identify what should be checked after restoration.
* Document how recovery time will be measured.

**Exercise: Build a Backup Strategy**

Design a PostgreSQL backup strategy that includes:

* Logical backups.
* Physical backups.
* WAL archiving.
* Off-site storage.
* Encryption.
* Retention.
* Monitoring.
* Recovery testing.

# 🗁 Knowledge Check

* What is a database backup?
* Why are backups important?
* What is the difference between logical and physical backups?
* What is the purpose of `pg_dump`?
* What is the purpose of `pg_dumpall`?
* What is the purpose of `pg_basebackup`?
* What is the difference between backup and replication?
* What are global database objects?
* What is a Recovery Point Objective?
* What is a Recovery Time Objective?
* Why is backup retention important?
* Why should backups be stored separately from production data?
* What is the 3-2-1 backup principle?
* Why should backup files be encrypted?
* Why is copying a running PostgreSQL data directory with ordinary file commands unsafe?
* What is the purpose of `pg_verifybackup`?
* Why must backups be restored and tested regularly?
* How does WAL archiving support point-in-time recovery?

# 🗁 Key Takeaways

* Backups protect PostgreSQL data against accidental loss and infrastructure failures.
* Logical backups export database objects and data.
* Physical backups preserve the database cluster at the file level.
* `pg_dump`, `pg_dumpall`, and `pg_basebackup` serve different backup requirements.
* Replication improves availability but does not replace backups.
* RPO defines acceptable data loss.
* RTO defines acceptable recovery time.
* Retention policies determine how long backup copies remain available.
* Backups should be stored independently of production storage.
* Backup security requires encryption and controlled access.
* Successful backup creation does not guarantee successful recovery.
* Regular restoration tests are essential.

# 🗁 Further Reading

* [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
* [PostgreSQL SQL Dump](https://www.postgresql.org/docs/current/backup-dump.html)
* [PostgreSQL File System Level Backup](https://www.postgresql.org/docs/current/backup-file.html)
* [PostgreSQL Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [PostgreSQL pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
* [PostgreSQL pg_dumpall](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
* [PostgreSQL pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL pg_verifybackup](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
