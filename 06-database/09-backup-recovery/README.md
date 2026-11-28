# Backup & Recovery

Practical, structured notes for planning, creating, managing, and restoring **database backups and recovery systems**.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Backup Basics|Backup concepts, recovery objectives, backup types, retention, and backup fundamentals|
|02|Full Backup|Full database backups, backup procedures, storage, verification, and restoration|
|03|Incremental Backup|Incremental backups, changed data, backup chains, restoration, and storage efficiency|
|04|Logical Backup|Logical backups, exported database objects, portability, and logical restore procedures|
|05|Physical Backup|Physical backups, database files, storage-level backups, and physical restoration|
|06|Point-in-Time Recovery|WAL/log-based recovery, recovery targets, restore points, and point-in-time restoration|
|07|Disaster Recovery|Disaster scenarios, recovery procedures, failover, recovery objectives, and disaster recovery planning|
|08|Backup Strategy|Backup schedules, retention policies, storage, encryption, verification, monitoring, and recovery testing|

# 🗁 Structure

The notes progress from **backup fundamentals → full and incremental backups → logical and physical backups → point-in-time recovery → disaster recovery → complete backup strategy**.

The early topics explain different backup approaches and their trade-offs, while later topics focus on restoring databases after failures and designing reliable, testable backup and recovery processes.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 Database Backup and Recovery

Database backup and recovery are essential components of database administration and infrastructure reliability.

A database stores important business information, including user accounts, transactions, application records, configurations, and operational data.

Hardware failures, accidental deletions, software defects, security incidents, and infrastructure outages can make database information unavailable or permanently lost.

Backup and recovery strategies protect databases against these situations by preserving recoverable copies of data and providing procedures for restoring normal operations.

This section explores database backup methods, recovery techniques, disaster recovery planning, and practical implementation strategies across different database systems.

# 🗁 What Is Database Backup?

A database backup is a copy of database information that can be used to restore data after loss, corruption, or system failure.

A backup may contain:

* Database tables and records.
* Schemas and database objects.
* Indexes and constraints.
* Stored procedures and functions.
* Database configuration information.
* Transaction logs or write-ahead logs, depending on the backup method.
* Roles and permissions, depending on the backup scope.

The exact contents depend on the database engine and backup mechanism.

Example:

```text
Production Database
        |
        v
Backup Process
        |
        v
Backup Storage
        |
        v
Recovery Environment
        |
        v
Restored Database
```

A backup should be stored separately from the primary database infrastructure whenever possible.

This protects it against failures that affect the original database server.

# 🗁 What Is Database Recovery?

Database recovery is the process of restoring database availability and data consistency after a failure or data-loss event.

Recovery can involve:

* Restoring a full database backup.

* Applying incremental backups.

* Replaying transaction logs.

* Recovering to a specific point in time.

* Rebuilding a database from another replica.

* Recovering database objects from logical backups.

* Reconstructing infrastructure and database configurations.

Recovery is not complete merely because backup files have been copied to a server.

The restored database must be validated and made available to applications in a consistent and usable state.

# 🗁 Why Database Backup Is Important

Database backups support several operational requirements.

**Protection Against Hardware Failure**

Storage devices, servers, memory components, and controllers can fail.

Backups provide another copy of data when primary storage becomes unavailable.

**Protection Against Human Errors**

Administrators and application users may accidentally:

* Delete records.

* Drop tables.

* Modify incorrect rows.

* Execute destructive SQL statements.

* Apply incorrect database migrations.

Backups provide a recovery option after accidental changes.

**Protection Against Software Failures**

Application defects, database bugs, failed deployments, and incorrect migrations can corrupt or remove important data.

**Protection Against Cyberattacks**

Ransomware, malicious insiders, and unauthorized access can compromise production systems.

Offline or immutable backups provide additional protection when attackers gain access to production infrastructure.

**Business Continuity**

A well-designed backup and recovery strategy reduces service disruption and helps organizations meet operational recovery requirements.

**Compliance and Retention**

Some organizations must retain data for specific periods because of legal, regulatory, contractual, or internal policies.

Backup retention should be designed around those requirements.

# 🗁 Types of Database Backups

Database backups can be classified according to how much data they copy and how they capture database changes.

Common categories include:

**Full Backup**

Copies the complete selected database or backup scope.

**Incremental Backup**

Copies changes made since a previous backup, commonly the immediately preceding backup.

**Differential Backup**

Copies changes made since the last full backup.

**Logical Backup**

Exports database objects and data into a logical representation, such as SQL statements or structured dump data.

**Physical Backup**

Copies database storage files and other required physical database components.

**Continuous Archiving**

Preserves transaction logs or database write-ahead logs so the database can be recovered beyond the time of the latest base backup.

Different backup types can be combined into one recovery strategy.

# 🗁 Logical Backup vs Physical Backup

Logical and physical backups preserve database information in different ways.

| Feature | Logical backup | Physical backup |

|---|---|---|

| Representation | Logical objects and data | Database storage files |

| Typical contents | Tables, schemas, records | Data files and required storage metadata |

| Portability | Often more portable | Usually engine and version dependent |

| Selective restoration | Often easier | Depends on backup tooling |

| Large database recovery | Can be slower | Often faster for compatible environments |

| Typical use | Migration and object-level recovery | Full database recovery and disaster recovery |

A logical backup is useful when exporting selected database objects or migrating data.

A physical backup is useful when restoring a database cluster or storage-level database environment.

Neither approach replaces the other in every situation.

# 🗁 Backup Frequency and Retention

Backup frequency determines how often recoverable copies are created.

Retention determines how long those copies remain available.

Example backup schedule:

| Backup type | Example schedule | Example retention |

|---|---|---|

| Full backup | Weekly | 4 weeks |

| Incremental backup | Daily | 14 days |

| Transaction log archive | Continuous | 30 days |

| Monthly archive | Monthly | 12 months |

These values are illustrative rather than universal recommendations.

The correct schedule depends on:

* Data-change frequency.

* Database size.

* Recovery requirements.

* Storage capacity.

* Backup duration.

* Regulatory requirements.

* Business impact of data loss.

A backup schedule should be tested against actual recovery requirements.

# 🗁 Recovery Point Objective (RPO)

Recovery Point Objective defines the maximum acceptable amount of data loss measured in time.

It answers:

**How much recent data can the organization afford to lose?**

For example:

```text

Last recoverable point:

    10:00 AM



Failure occurs:

    10:15 AM



Potential data loss:

    15 minutes

```

If the organization's RPO is 15 minutes, the recovery system must provide a recoverable point no more than 15 minutes before the failure, under the agreed recovery conditions.

An RPO of zero means no data loss is acceptable within the defined failure scenario. Achieving this requires carefully designed durability and replication guarantees; ordinary periodic backups alone are insufficient.

# 🗁 Recovery Time Objective (RTO)

Recovery Time Objective defines the maximum acceptable time required to restore a service after a disruption.

It answers:

**How long can the organization tolerate the service being unavailable?**

Example:

```text

Failure detected:

    10:00 AM



Service restored:

    11:30 AM



Recovery duration:

    90 minutes

```

If the RTO is two hours, the recovery process must restore the service within that target.

RTO includes more than copying database files.

It may include:

* Provisioning infrastructure.

* Restoring database files.

* Replaying transaction logs.

* Validating consistency.

* Reconfiguring application connections.

* Restoring dependent services.

* Verifying application functionality.

# 🗁 RPO vs RTO

RPO and RTO describe different recovery requirements.

| Feature | RPO | RTO |

|---|---|---|

| Full name | Recovery Point Objective | Recovery Time Objective |

| Measures | Acceptable data loss | Acceptable downtime |

| Unit | Time | Time |

| Main question | How much data can be lost? | How quickly must service return? |

| Example | 15 minutes | 2 hours |

Both values should be defined by business requirements rather than chosen solely by database administrators.

# 🗁 Backup Storage Strategies

Backup storage should be independent enough to survive failures affecting the production database.

Common storage options include:

* Separate local storage.

* Network-attached storage.

* Dedicated backup servers.

* Object storage.

* Cloud backup services.

* Offline removable media.

* Immutable backup storage.

A production database and its only backup should not depend on the same vulnerable storage system.

# 🗁 The 3-2-1 Backup Strategy

The 3-2-1 strategy is a widely used backup principle.

It recommends:

* Maintain at least three copies of important data.

* Store copies on at least two different types of storage media.

* Keep at least one copy off-site.

Example:

```text

Copy 1:

    Production database



Copy 2:

    Local backup storage



Copy 3:

    Off-site object storage

```

The strategy reduces the risk of losing all copies through a single failure.

Modern backup strategies may extend this approach with immutable or offline copies.

# 🗁 Backup Security

Backups frequently contain sensitive production information.

They should receive security protections comparable to those applied to production databases.

Important controls include:

**Encryption at Rest**

Encrypt backup files and storage volumes.

**Encryption in Transit**

Use secure transport when transferring backups to remote storage.

**Access Control**

Restrict backup access to authorized administrators and recovery services.

**Immutable Storage**

Use retention controls or immutable storage policies to prevent unauthorized deletion or modification.

**Credential Separation**

Avoid storing backup credentials alongside the backup files they protect.

**Audit Logging**

Record backup creation, access, deletion, and restoration operations.

**Secure Disposal**

Remove expired backups according to retention and data-destruction policies.

# 🗁 Backup Validation

A successful backup command does not necessarily mean that the backup is usable.

Backup validation should include:

* Checking whether backup files exist.

* Verifying file sizes and expected contents.

* Checking checksums or integrity metadata where supported.

* Confirming successful backup job completion.

* Testing restoration.

* Validating restored database objects.

* Checking application functionality.

* Measuring actual recovery time.

The most important test is a successful restoration in an isolated recovery environment.

# 🗁 Backup vs Replication

Backup and replication are related but serve different purposes.

**Backup**

Creates recoverable historical copies of database information.

**Replication**

Maintains another database copy by transferring changes from a primary database to one or more replicas.

| Feature | Backup | Replication |

|---|---|---|

| Primary purpose | Data recovery | Availability and data distribution |

| Historical versions | Usually retained | Not necessarily |

| Accidental deletion protection | Can recover earlier state | May replicate the deletion |

| Hardware failure protection | Yes, if stored independently | Often |

| Point-in-time recovery | Possible with suitable logs and backups | Not inherently |

| Independent recovery copy | Yes, when properly isolated | Not necessarily |

Replication should not be treated as a complete backup strategy.

A destructive operation or malicious modification may be replicated to every replica.

# 🗁 Database Backup and Recovery Lifecycle

A complete backup and recovery lifecycle includes planning, execution, storage, monitoring, testing, and restoration.

```text

Define Recovery Requirements

          |

          v

Choose Backup Strategy

          |

          v

Configure Backup Schedule

          |

          v

Execute Backups

          |

          v

Verify Backup Integrity

          |

          v

Store Securely

          |

          v

Monitor and Retain

          |

          v

Test Restoration

          |

          v

Recover When Required

          |

          v

Validate Application

```

Backup operations should be automated where appropriate and monitored continuously.

# 🗁 Database-Specific Backup Tools

Different database systems provide different backup mechanisms.

| Database | Common backup tools and mechanisms |

|---|---|

| PostgreSQL | `pg_dump`, `pg_dumpall`, `pg_basebackup`, WAL archiving, `pg_restore` |

| MySQL | `mysqldump`, MySQL Shell dump utilities, physical backup tools, binary logs |

| MongoDB | `mongodump`, `mongorestore`, filesystem snapshots, managed backup services |

| Redis | RDB snapshots, AOF persistence, replication-assisted backup workflows |

Tool selection depends on database size, recovery requirements, deployment architecture, and operational constraints.

# 🗁 Common Backup and Recovery Mistakes

**Keeping Backups on the Same Server**

A server failure may destroy both the production database and its backup.

**Never Testing Restoration**

A backup that cannot be restored provides no practical recovery capability.

**Ignoring Transaction Logs**

A base backup alone may not satisfy a short RPO requirement.

**Treating Replication as Backup**

Replicated deletions and corruption can affect every replica.

**Weak Backup Security**

Unprotected backup files can expose sensitive information.

**Insufficient Retention**

A corruption event may remain undiscovered until all clean backups have expired.

**No Documented Recovery Procedure**

Administrators may lose valuable recovery time while figuring out the required steps during an incident.

**Ignoring Recovery Dependencies**

A database restore may fail to restore application functionality if required roles, secrets, configurations, or external dependencies are missing.

# 🗁 Practical Exercises

**Exercise: Define Recovery Requirements**

Choose a sample application and define its acceptable RPO and RTO.

Explain how these requirements influence backup frequency and recovery architecture.

**Exercise: Design a 3-2-1 Strategy**

Design a backup storage plan using local, remote, and off-site storage.

Include encryption and access-control requirements.

**Exercise: Compare Backup Types**

Explain the differences between full, incremental, differential, logical, and physical backups.

Identify suitable scenarios for each.

**Exercise: Backup Validation**

Design a process that verifies backup completion, integrity, and restoration.

**Exercise: Recovery Plan**

Create a step-by-step database restoration procedure for a hypothetical production failure.

**Exercise: Backup Monitoring**

Define monitoring metrics for backup jobs, storage capacity, backup age, failures, and recovery tests.

# 🗁 Knowledge Check

1. What is a database backup?

2. What is database recovery?

3. Why are backups important for production systems?

4. What is the difference between logical and physical backups?

5. What is the difference between full, incremental, and differential backups?

6. What does RPO measure?

7. What does RTO measure?

8. Why should backup storage be independent of production infrastructure?

9. What is the 3-2-1 backup strategy?

10. Why should backups be encrypted?

11. Why is restoration testing essential?

12. What is the difference between backup and replication?

13. Why can replicated data loss affect every replica?

14. What information should a recovery plan contain?

15. How can an organization verify that it can meet its RPO and RTO?

# 🗁 Key Takeaways

* Database backups preserve recoverable copies of important information.

* Recovery restores database availability and consistency after failures.

* Full, incremental, differential, logical, and physical backups serve different purposes.

* RPO defines acceptable data loss.

* RTO defines acceptable service restoration time.

* The 3-2-1 strategy improves backup resilience.

* Backup storage should be protected against production infrastructure failures.

* Encryption, access control, and immutable storage strengthen backup security.

* Replication is not a replacement for backup.

* Backup integrity and restoration must be tested regularly.

* A documented recovery strategy is essential for reliable database operations.

# 🗁 Further Reading

* [PostgreSQL Documentation — Backup and Restore](https://www.postgresql.org/docs/current/backup.html)

* [MySQL Documentation — Backup and Recovery](https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html)

* [MongoDB Documentation — Backup and Restore](https://www.mongodb.com/docs/manual/core/backups/)

* [Redis Documentation — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)

* [NIST — Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
