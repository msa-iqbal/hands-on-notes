# Database Disaster Recovery

Database Disaster Recovery (DR) is the process of restoring database systems, data availability, and dependent application services after a major failure or disruptive event.

Disaster recovery focuses on ensuring that an organization can recover its database infrastructure when normal operations become impossible.

A disaster may involve hardware failure, storage corruption, accidental deletion, ransomware, infrastructure outages, natural disasters, or human error.

A reliable disaster recovery strategy combines backups, transaction logs, replication, redundant infrastructure, documented procedures, monitoring, and regular recovery exercises.

# 🗁 What Is Database Disaster Recovery?

Database disaster recovery is a structured approach to restoring database services after a serious disruption.

It addresses more than simply restoring database files.

A complete recovery process may involve:

* Recovering database storage.
* Restoring database consistency.
* Reconstructing missing transactions.
* Rebuilding database infrastructure.
* Restoring database configuration.
* Recovering database users and permissions.
* Reconnecting application services.
* Validating application functionality.
* Returning production traffic to the recovered environment.

The objective is to restore business operations within acceptable recovery time and data loss limits.

# 🗁 Disaster Recovery vs Backup

Backup and disaster recovery are related but different concepts.

| Feature | Backup | Disaster recovery |
| --- | --- | --- |
| Primary purpose | Preserve recoverable data | Restore business operations |
| Scope | Database data and related files | Entire database service and dependencies |
| Main activities | Create, store, verify backups | Plan, recover, validate, and resume services |
| Typical components | Backup files and transaction logs | Backups, infrastructure, procedures, people, and applications |
| Success measurement | Backup integrity and recoverability | Recovery objectives and service restoration |

A backup is one component of disaster recovery.

Having backup files does not guarantee that an organization can restore its database service successfully.

# 🗁 Common Database Disaster Scenarios

**Hardware Failure**

Database servers, storage devices, or network components fail.

**Storage Corruption**

Database files or storage volumes become corrupted.

**Human Error**

An administrator executes destructive SQL commands or removes important storage resources.

**Software Failure**

Database upgrades, configuration changes, or application deployments cause serious problems.

**Cybersecurity Incident**

Ransomware, unauthorized access, or malicious database modifications compromise production systems.

**Data Center Outage**

Power, cooling, networking, or facility failures make the primary environment unavailable.

**Cloud Infrastructure Outage**

A cloud region, managed database service, or supporting infrastructure becomes unavailable.

**Natural Disaster**

Floods, fires, earthquakes, or other events damage the infrastructure hosting database services.

# 🗁 Disaster Recovery Objectives

Disaster recovery planning commonly uses two important metrics.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable data loss measured in time.

For example:

An RPO of five minutes means the organization aims to recover with no more than five minutes of data loss.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore service.

For example:

An RTO of thirty minutes means the organization aims to restore service within thirty minutes.

| Metric | Meaning | Example |
| --- | --- | --- |
| RPO | Maximum acceptable data loss | 5 minutes |
| RTO | Maximum acceptable downtime | 30 minutes |

<text>These objectives should be defined according to business requirements, not chosen solely from technical capabilities.</text>

# 🗁 Recovery Strategy Types

Different disaster recovery strategies provide different levels of recovery speed, complexity, and cost.

**Backup and Restore**

Database backups are stored separately and restored when a disaster occurs.

```text
Production Database
        |
        v
   Backup Storage
        |
        v
 Disaster Occurs
        |
        v
 Restore Database
        |
        v
 Resume Service
```

Advantages:

* Relatively simple architecture.
* Lower infrastructure cost.
* Suitable for systems with longer recovery objectives.

Limitations:

* Restoration can take considerable time.
* Recovery depends on backup availability.
* Data loss depends on backup frequency and log retention.

**Cold Standby**

A secondary recovery environment exists but is not continuously running.

After a disaster, administrators provision or activate the required infrastructure and restore database backups.

Advantages:

* Lower ongoing cost.
* Suitable for noncritical systems.

Limitations:

* Longer recovery time.
* Infrastructure preparation is required.
* Additional operational steps increase recovery complexity.

**Warm Standby**

A secondary database environment is already provisioned and receives regular updates or replication data.

It can be activated after a failure.

Advantages:

* Faster recovery than cold standby.
* Infrastructure is already available.
* Can reduce manual provisioning work.

Limitations:

* Requires ongoing infrastructure and synchronization.
* Some data loss may occur depending on replication and recovery design.

**Hot Standby**

A continuously running secondary environment receives database changes from the primary system.

It is designed to become operational quickly when the primary environment fails.

Advantages:

* Shorter recovery time.
* Data is continuously synchronized or replicated.
* Suitable for critical systems.

Limitations:

* Higher operational cost.
* More complex monitoring and failover procedures.
* Replication may propagate logical corruption or accidental changes.

**Multi-Region Disaster Recovery**

Database infrastructure is distributed across separate geographic regions.

A secondary region can provide recovery capability if the primary region becomes unavailable.

Advantages:

* Better resilience against regional infrastructure failures.
* Geographic separation of recovery resources.
* Potentially faster service restoration.

Limitations:

* Higher cost.
* Network latency and replication complexity.
* Cross-region consistency and failover require careful planning.

# 🗁 Disaster Recovery Architecture

A common architecture uses a primary database environment and a geographically separate recovery environment.

```text
+--------------------------+
| Application Services     |
+--------------------------+
             |
             v
+--------------------------+
| Primary Region           |
|                          |
| Primary Database         |
| Transaction Logs         |
| Local Backups            |
+--------------------------+
             |
       Replication
       and Archiving
             |
             v
+--------------------------+
| Recovery Region          |
|                          |
| Standby Database         |
| Backup Storage           |
| Recovery Infrastructure  |
+--------------------------+
             |
             v
+--------------------------+
| Disaster Recovery        |
| Activation               |
+--------------------------+
```

The recovery environment should not depend entirely on the same infrastructure that hosts production.

For example, storing all backups in the same storage system as the primary database creates a shared failure risk.

# 🗁 The 3-2-1 Backup Strategy

The 3-2-1 backup strategy is a common foundation for disaster recovery.

It recommends:

* Keep at least three copies of important data.
* Store copies on at least two different storage types or independent storage systems.
* Keep at least one copy off-site.

Example:

```text
Copy 1: Production Database
Copy 2: Local Backup Storage
Copy 3: Remote Backup Storage
```

A stronger variation is the 3-2-1-1-0 strategy:

* Three copies of data.
* Two different storage types.
* One off-site copy.
* One offline or immutable copy.
* Zero known backup verification errors.

The additional offline or immutable copy helps protect against ransomware and destructive administrative actions.

The zero-error objective requires verification and restoration testing rather than simply assuming backups are valid.

# 🗁 Database Replication in Disaster Recovery

Replication maintains copies of database data on separate database servers.

It can support rapid recovery when the primary database becomes unavailable.

Common replication approaches include:

**Synchronous Replication**

The primary waits for confirmation from one or more replicas according to the configured commit behavior.

This can reduce data loss but may increase write latency and availability dependencies.

**Asynchronous Replication**

The primary commits transactions without waiting for replica confirmation.

This generally reduces latency but allows replication lag and possible data loss during failover.

**Semi-Synchronous Replication**

A transaction waits for confirmation from at least one replica to receive the relevant transaction data, according to the database's implementation.

The precise durability guarantee depends on the database engine and configuration.

Replication improves availability, but it does not replace backups.

Accidental deletions and corrupted transactions may also be replicated.

# 🗁 Database Failover and Failback

**Failover**

Failover moves database service from a failed primary environment to a recovery environment.

Example:

```text
Before Failure:

Application
    |
    v
Primary Database
    |
    v
Standby Database


After Failover:

Application
    |
    v
Standby Database
    |
    v
New Primary
```

Failover may be automatic or manual.

Automatic failover requires reliable failure detection, quorum or coordination mechanisms, and protection against split-brain conditions.

**Failback**

Failback returns database service to the original or preferred production environment after the incident is resolved.

A failback process typically includes:

* Repairing the original environment.
* Synchronizing data from the active recovery database.
* Verifying replication health.
* Planning a controlled switchover.
* Redirecting application connections.
* Monitoring the restored production environment.

Failback should be treated as a planned operation, not an automatic reversal of failover.

# 🗁 PostgreSQL Disaster Recovery

PostgreSQL disaster recovery commonly combines:

* Physical base backups.
* WAL archiving.
* Point-in-time recovery.
* Streaming replication.
* Standby servers.
* External backup storage.

A basic recovery architecture:

```text
+------------------------+
| PostgreSQL Primary     |
+------------------------+
           |
           | WAL Streaming
           |
           v
+------------------------+
| PostgreSQL Standby     |
+------------------------+

           |
           | WAL Archiving
           v

+------------------------+
| Remote WAL Archive     |
+------------------------+

           |
           | Base Backup
           v

+------------------------+
| Remote Backup Storage  |
+------------------------+
```

Check replication status on the primary:

```sql
SELECT
    application_name,
    client_addr,
    state,
    sync_state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

Check whether the current server is in recovery:

```sql
SELECT pg_is_in_recovery();
```

On a standby server, inspect replication receiver status:

```sql
SELECT *
FROM pg_stat_wal_receiver;
```

Promote a standby when the recovery procedure determines that promotion is appropriate:

```bash
pg_ctl promote -D /var/lib/postgresql/18/main
```

Alternatively, use the supported SQL promotion function where appropriate:

```sql
SELECT pg_promote();
```

Promotion makes the standby a writable primary.

The former primary must be prevented from accepting conflicting writes. It may need to be rebuilt or reconfigured as a standby before rejoining the topology.

# 🗁 MySQL Disaster Recovery

MySQL disaster recovery can use:

* Physical backups.
* Logical backups.
* Binary log archives.
* GTID-based replication.
* Replica servers.
* Group Replication.
* InnoDB Cluster and related high-availability tooling.

A basic architecture:

```text
+------------------------+
| MySQL Primary          |
+------------------------+
           |
           | Replication
           |
           v
+------------------------+
| MySQL Replica          |
+------------------------+

           |
           | Backup and Logs
           v

+------------------------+
| Remote Backup Storage  |
+------------------------+
```

Inspect replication status:

```sql
SHOW REPLICA STATUS\G
```

Check binary logging:

```sql
SHOW VARIABLES LIKE 'log_bin';
```

Inspect GTID configuration:

```sql
SHOW VARIABLES LIKE 'gtid_mode';
```

For a controlled recovery, administrators must understand:

* Replication state.
* Replication lag.
* Executed GTID sets.
* Binary log availability.
* Replica consistency.
* Promotion procedures.

Promotion should be performed according to the selected MySQL topology and its documented recovery process.

# 🗁 MongoDB Disaster Recovery

MongoDB disaster recovery commonly uses:

* Replica sets.
* Oplog history.
* Logical backups.
* Physical backups or supported snapshots.
* Continuous backup services.
* Sharded-cluster recovery procedures.

A replica set provides automatic election and primary selection when the configured election conditions are met.

Check replica-set status:

```javascript
rs.status()
```

Inspect the current primary:

```javascript
db.hello()
```

Inspect replication lag:

```javascript
rs.printSecondaryReplicationInfo()
```

Replica-set failover helps restore database availability after a member failure.

However, replica-set redundancy alone is not sufficient protection against data loss, accidental deletion, or logical corruption.

Sharded deployments require additional coordination because a complete recovery must include consistent shard data and cluster metadata.

# 🗁 Redis Disaster Recovery

Redis disaster recovery can use:

* RDB snapshots.
* AOF persistence.
* Replication.
* Redis Cluster.
* Remote backup storage.
* Automated recovery procedures.

Check Redis persistence information:

```bash
redis-cli INFO persistence
```

Check replication information:

```bash
redis-cli INFO replication
```

Inspect the current role:

```bash
redis-cli ROLE
```

Redis replication and clustering can improve availability.

RDB and AOF provide persistence for data recovery.

Neither replication nor clustering replaces independent backup copies.

# 🗁 Disaster Recovery Runbook

A disaster recovery runbook is a documented procedure that guides administrators through recovery operations.

A useful runbook should include:

**System Information**

* Database engine and version.
* Production database endpoints.
* Recovery database endpoints.
* Storage locations.
* Network dependencies.

**Backup Information**

* Backup schedule.
* Latest verified backup.
* Backup storage locations.
* WAL, binary log, or oplog retention.
* Encryption and access requirements.

**Recovery Procedures**

* Failure detection.
* Incident classification.
* Recovery environment preparation.
* Backup restoration.
* Log replay.
* Replication recovery.
* Database validation.
* Application reconnection.

**Communication Procedures**

* Incident owner.
* Technical recovery team.
* Business stakeholders.
* Application owners.
* Escalation contacts.

**Validation Procedures**

* Database health checks.
* Data integrity checks.
* Application tests.
* Performance checks.
* Monitoring verification.

# 🗁 Disaster Recovery Execution Phases

A practical recovery process can be divided into several phases.

**Detection**

Identify the failure and determine whether the primary database is unavailable or unreliable.

**Assessment**

Determine the incident scope, affected systems, likely cause, and business impact.

**Decision**

Choose the recovery method based on the incident and recovery objectives.

**Preparation**

Prepare the recovery environment, credentials, storage, network access, and required backup files.

**Restoration**

Restore physical or logical backups and apply required transaction logs.

**Validation**

Check data integrity, database health, application functionality, and consistency.

**Service Activation**

Redirect application traffic to the recovered environment.

**Monitoring**

Observe performance, replication, errors, and application behavior.

**Post-Incident Review**

Document the cause, recovery timeline, data loss, and improvements required.

# 🗁 Disaster Recovery Testing

Disaster recovery procedures should be tested regularly.

A backup that has never been restored should not be treated as a proven recovery mechanism.

Common testing approaches include:

**Backup Restoration Test**

Restore a backup into an isolated environment.

**Failover Test**

Simulate primary database failure and activate a standby.

**Network Failure Test**

Simulate loss of connectivity between database environments.

**Regional Recovery Test**

Test whether the recovery environment can operate independently of the primary region.

**Application Recovery Test**

Verify that applications can connect to and use the recovered database.

**Full Disaster Simulation**

Execute the complete disaster recovery runbook under controlled conditions.

Record the results and compare actual recovery performance with the defined RPO and RTO.

# 🗁 Disaster Recovery Monitoring

Monitoring helps identify problems before a disaster occurs.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Backup success rate | Detect failed backups |
| Backup age | Identify stale backups |
| WAL archive status | Detect missing PostgreSQL archives |
| Binary log retention | Ensure MySQL logs remain available |
| Replication lag | Measure replica synchronization delay |
| Storage utilization | Prevent storage exhaustion |
| Recovery test results | Confirm backup recoverability |
| RTO performance | Measure restoration duration |
| RPO performance | Measure potential data loss |
| Database availability | Detect service disruption |

Monitoring alerts should reach the responsible operational team.

A failed backup should be treated as an operational incident, not merely a log message.

# 🗁 Disaster Recovery Security

Disaster recovery systems must remain protected during normal operations and security incidents.

Recommended practices:

* Encrypt backup files and archived logs.
* Maintain immutable or offline backup copies.
* Separate production and backup credentials.
* Restrict recovery permissions.
* Use multi-factor authentication for administrative access.
* Audit backup deletion and restoration activities.
* Protect encryption keys independently.
* Test recovery from compromised production credentials.
* Isolate recovery environments when investigating security incidents.
* Validate restored systems before reconnecting them to production networks.

A recovery environment should not automatically trust every system or credential from a compromised production environment.

# 🗁 Common Disaster Recovery Mistakes

**Treating Replication as Backup**

Replication can reproduce destructive operations and corrupted data.

**Keeping Backups in One Location**

A local backup may be lost during the same infrastructure incident as production.

**Ignoring Recovery Objectives**

A technically successful recovery may still violate business requirements if it takes too long or loses too much data.

**Not Testing Failover**

An untested standby may contain stale data or incorrect configuration.

**Ignoring Application Dependencies**

Restoring a database alone does not guarantee that the application can operate.

**Failing to Document Procedures**

Administrators may waste valuable time identifying commands, credentials, and dependencies during an incident.

**Ignoring Failback**

Returning to the original environment without synchronization planning can cause data loss or split-brain problems.

**Insufficient Backup Security**

An attacker who can delete production data and all backup copies can defeat the entire recovery strategy.

# 🗁 Practical Exercises

**Exercise: Define Recovery Objectives**

Choose a sample application and define realistic RPO and RTO values.

Explain the business reasons behind the selected targets.

**Exercise: Create a Recovery Architecture**

Design a primary and secondary database environment.

Include backups, transaction logs, replication, and independent storage.

**Exercise: PostgreSQL Recovery**

Create a base backup and configure WAL archiving.

Restore the database in an isolated environment.

**Exercise: MySQL Failover**

Configure a primary and replica.

Simulate a primary failure and document the promotion procedure.

**Exercise: MongoDB Replica Set Recovery**

Create a replica set and observe primary election after a member failure.

Document the recovery behavior.

**Exercise: Redis Recovery**

Create an RDB snapshot and AOF persistence configuration.

Restore the dataset into a separate Redis instance.

**Exercise: Full Recovery Simulation**

Simulate the loss of a production database.

Follow a written recovery runbook and record each operation.

**Exercise: Recovery Metrics**

Measure actual recovery time and the amount of data lost.

Compare the results with the defined RPO and RTO.

**Exercise: Security Recovery**

Design a scenario where production credentials are compromised.

Explain how an isolated backup environment and independent credentials would support recovery.

# 🗁 Knowledge Check

1. What is database disaster recovery?
2. How does disaster recovery differ from backup?
3. What are common causes of database disasters?
4. What is the difference between RPO and RTO?
5. What is the difference between cold, warm, and hot standby?
6. What does the 3-2-1 backup strategy recommend?
7. Why is an immutable backup useful?
8. Why does replication not replace backup?
9. What is the purpose of database failover?
10. What is database failback?
11. How can PostgreSQL use WAL archiving and streaming replication for disaster recovery?
12. How can MySQL binary logs support recovery?
13. How does a MongoDB replica set improve availability?
14. Why does a sharded MongoDB cluster require coordinated recovery?
15. What should a disaster recovery runbook contain?
16. Why should disaster recovery exercises be performed regularly?
17. What database metrics are important during disaster recovery?
18. Why should recovery infrastructure use independent credentials and storage?

# 🗁 Key Takeaways

* Disaster recovery restores database services after major disruptions.
* Backup is one component of a complete disaster recovery strategy.
* RPO defines acceptable data loss, while RTO defines acceptable recovery time.
* Cold, warm, and hot standby architectures provide different recovery capabilities and costs.
* Replication improves availability but does not replace independent backups.
* The 3-2-1 strategy provides a foundation for backup resilience.
* Immutable and offline copies improve protection against destructive attacks.
* PostgreSQL, MySQL, MongoDB, and Redis provide different recovery mechanisms.
* Disaster recovery includes infrastructure, data, configuration, security, and application dependencies.
* Recovery runbooks and regular testing improve operational readiness.
* Recovery performance should be measured against actual business objectives.

# 🗁 Further Reading

* [PostgreSQL Documentation — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
* [PostgreSQL Documentation — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [MySQL Documentation — Replication](https://dev.mysql.com/doc/refman/8.4/en/replication.html)
* [MySQL Documentation — Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
* [MongoDB Documentation — Replication](https://www.mongodb.com/docs/manual/replication/)
* [MongoDB Documentation — Backup and Restore](https://www.mongodb.com/docs/manual/core/backups/)
* [Redis Documentation — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [NIST — Contingency Planning Guide for Federal Information Systems](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
