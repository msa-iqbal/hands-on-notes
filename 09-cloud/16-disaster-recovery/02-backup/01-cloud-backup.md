# Cloud Backup

Cloud backup is the process of creating and maintaining recoverable copies of data, applications, configurations, and other digital assets using cloud-based storage and backup services.

It protects organizations against data loss caused by accidental deletion, hardware failures, application errors, ransomware, corruption, and infrastructure disasters.

Cloud backup is an essential component of disaster recovery because it provides recovery points that can be used to restore data to a known-good state.

# 🗁 Learning Objectives

By the end of this document, you will be able to:

* Understand cloud backup architecture and concepts.
* Identify different backup types.
* Compare backup and replication.
* Understand backup schedules and retention policies.
* Design cloud backup strategies.
* Understand backup security and encryption.
* Work with cloud provider backup services.
* Understand backup monitoring and validation.
* Plan backup restoration and recovery testing.

# 🗁 What Is Cloud Backup?

Cloud backup stores copies of data in cloud infrastructure so that data can be recovered when the original data becomes unavailable or damaged.

Cloud backup can protect:

* Virtual machines.
* Databases.
* Object storage.
* File systems.
* Application data.
* Kubernetes persistent volumes.
* Configuration files.
* Infrastructure definitions.
* Business documents.
* System images.

A basic cloud backup architecture:

```mermaid
flowchart TD
    A[Production Systems] --> B[Backup Service]
    B --> C[Backup Policy]
    C --> D[Backup Processing]
    D --> E[(Cloud Backup Storage)]

    E --> F[Retention Management]
    E --> G[Backup Monitoring]
    E --> H[Restore Operation]

    H --> I[Recovery Environment]
    I --> J[Restored Services]
```

Cloud backup services can automate backup scheduling, retention, encryption, monitoring, and restoration.

# 🗁 Why Cloud Backup Is Important

Cloud backup provides protection against several operational and security risks.

**Accidental Deletion**

Users or administrators may unintentionally delete important files, databases, or resources.

**Hardware Failure**

Storage devices and physical infrastructure can fail.

**Data Corruption**

Application bugs, software errors, or storage problems may corrupt data.

**Ransomware**

Malicious software may encrypt production data and attempt to compromise accessible backups.

**Regional Disasters**

A cloud region may become unavailable due to a major infrastructure incident.

**Configuration Errors**

Incorrect deployments or administrative changes may damage important resources.

**Compliance and Retention**

Organizations may need to preserve data for operational, contractual, or regulatory requirements.

# 🗁 Backup vs Replication

Backup and replication serve different purposes.

| Feature | Backup | Replication |
|---|---|---|
| Main purpose | Preserve recoverable historical copies | Maintain another copy of current data |
| Recovery points | Usually multiple historical points | Often closely synchronized |
| Protection against deletion | Can restore an earlier version | Deletion may replicate |
| Protection against corruption | Can restore a clean recovery point | Corruption may replicate |
| Typical recovery speed | Depends on restoration process | Often faster for supported failures |
| Common use | Long-term recovery and data protection | Availability and reduced recovery time |

A strong disaster recovery architecture often uses both.

```mermaid
flowchart TD
    P[Production Database] --> R[Replication]
    R --> S[(Secondary Database)]

    P --> B[Backup Service]
    B --> H[(Historical Backup Storage)]

    S --> F[Fast Recovery]
    H --> L[Historical Data Recovery]
```

Replication should not be treated as a replacement for independent backups.

# 🗁 Backup Types

Backup types describe how much data is copied during a backup operation.

# 🗁 Full Backup

A full backup copies all selected data.

Advantages:

* Simple recovery model.
* Independent recovery point.
* Straightforward restoration.

Disadvantages:

* Higher storage consumption.
* Longer backup duration for large datasets.
* Greater backup network and processing requirements.

Example:

```text
Monday: Full Backup
Tuesday: Full Backup
Wednesday: Full Backup
```

Each backup contains the complete selected dataset.

# 🗁 Incremental Backup

An incremental backup copies data changed since the most recent successful backup in the backup chain.

Example:

```text
Monday: Full Backup
Tuesday: Incremental Backup
Wednesday: Incremental Backup
Thursday: Incremental Backup
```

Advantages:

* Lower storage consumption.
* Faster backup operations after the initial full backup.
* Reduced transfer requirements.

Disadvantages:

* Restoration may require the full backup and multiple incremental backups.
* Missing or corrupted chain components can complicate recovery.

# 🗁 Differential Backup

A differential backup copies data changed since the most recent full backup.

Example:

```text
Monday: Full Backup
Tuesday: Differential Backup
Wednesday: Differential Backup
Thursday: Differential Backup
```

Advantages:

* Restoration generally requires the full backup and latest differential backup.
* Simpler recovery chain than a long incremental sequence.

Disadvantages:

* Differential backup size generally increases until the next full backup.
* Storage and transfer requirements can increase over time.

# 🗁 Backup Type Comparison

| Backup type | Data copied | Storage usage | Restore complexity |
|---|---|---|---|
| Full | All selected data | High | Low |
| Incremental | Changes since previous backup | Low | Higher |
| Differential | Changes since last full backup | Medium to high | Medium |

Actual storage usage depends on compression, deduplication, change rates, and backup implementation.

# 🗁 Snapshot-Based Backup

A snapshot captures the state of a storage volume, disk, or supported resource at a particular point in time.

Snapshots can provide fast recovery points and are commonly integrated with cloud storage and compute services.

Typical uses include:

* Virtual machine disk protection.
* Database storage recovery.
* File system recovery.
* Pre-deployment recovery points.
* Short-term operational rollback.

Snapshots are not automatically equivalent to independent backups.

Consider:

* Whether snapshots survive deletion of the original resource.
* Whether they are stored in a separate failure domain.
* Whether they can be copied to another region or account.
* Whether they are protected against unauthorized deletion.
* Whether application consistency is maintained.

# 🗁 Application-Consistent Backups

An application-consistent backup captures data in a state that allows the application to recover correctly.

For example, copying database files while transactions are actively modifying them may produce an inconsistent recovery point if the backup mechanism does not coordinate with the database.

Backup approaches may include:

* Database-native backup tools.
* Transaction log backups.
* Application quiescing.
* Filesystem freeze operations.
* Storage snapshots coordinated with application hooks.

Different applications require different consistency mechanisms.

# 🗁 Backup Architecture

A cloud backup architecture generally includes production resources, backup policies, backup processing, storage, retention, monitoring, and restoration procedures.

```mermaid
flowchart TD
    A[Production Workloads] --> B[Backup Policy Engine]
    B --> C[Backup Scheduler]
    C --> D[Backup Agent or Service]

    D --> E[Encryption]
    E --> F[Backup Storage]

    F --> G[Retention Policy]
    F --> H[Cross-Region Copy]
    F --> I[Immutable Backup Protection]

    F --> J[Restore Request]
    J --> K[Recovery Validation]
    K --> L[Recovered Workload]
```

A production design should identify where backup data is stored, who can access it, how it is protected, and how it can be restored.

# 🗁 Backup Scheduling

Backup scheduling determines when backups are created.

Common schedules include:

* Continuous protection.
* Every few minutes.
* Hourly.
* Daily.
* Weekly.
* Monthly.
* Before significant deployments.
* Before database migrations.

Example schedule:

| Backup type | Schedule | Purpose |
|---|---|---|
| Database transaction logs | Every 5 minutes | Reduce potential data loss |
| Database backup | Daily | Database restoration |
| Application data | Daily | Application recovery |
| VM snapshots | Daily | Infrastructure recovery |
| Full archive | Weekly | Longer-term recovery |
| Compliance archive | Monthly | Retention requirements |

The appropriate schedule depends on data change rates, recovery objectives, workload behavior, and cost.

# 🗁 Backup Retention Policy

A retention policy determines how long backup recovery points are preserved.

Example:

| Backup category | Retention |
|---|---|
| Hourly backups | 24 hours |
| Daily backups | 30 days |
| Weekly backups | 12 weeks |
| Monthly backups | 12 months |
| Annual archives | According to approved requirements |

Retention should account for:

* Business requirements.
* Regulatory obligations.
* Legal holds.
* Recovery history.
* Storage cost.
* Data sensitivity.
* Data deletion requirements.

Retention policies should be enforced automatically wherever possible.

# 🗁 Backup Storage Classes

Cloud providers offer different storage classes for backup data.

Common storage characteristics include:

* Frequently accessed storage.
* Infrequently accessed storage.
* Archive storage.
* Deep archive storage.
* Immutable backup storage.

| Storage category | Access pattern | Typical consideration |
|---|---|---|
| Standard | Frequent access | Higher storage cost |
| Infrequent access | Occasional recovery | Retrieval charges may apply |
| Archive | Rare recovery | Longer retrieval time |
| Deep archive | Long-term preservation | Lowest storage cost, slower retrieval |

The lowest-cost storage class is not always appropriate for operational backups because recovery speed matters.

# 🗁 Cross-Region Backup

Cross-region backup stores copies of backup data in a different geographic cloud region.

It protects against incidents that affect the primary region.

Example:

```mermaid
flowchart TD
    A[Production Region A] --> B[Backup Service]
    B --> C[(Regional Backup A)]
    B --> D[Cross-Region Copy]
    D --> E[(Backup Region B)]

    E --> F[Recovery Environment B]
    F --> G[Restore Services]
```

Cross-region backup planning should consider:

* Region availability.
* Data residency requirements.
* Encryption and key availability.
* Network transfer costs.
* Copy completion time.
* Backup consistency.
* Retention policies.
* Recovery permissions.

Cross-region copies should be tested independently.

# 🗁 Cross-Account and Cross-Subscription Backup

Using separate cloud accounts, subscriptions, or projects for backup storage can reduce the risk of a compromised production environment affecting recovery data.

A separated design can provide:

* Independent administrative permissions.
* Reduced blast radius.
* Separate security policies.
* Independent backup retention.
* Stronger protection against accidental deletion.
* Better isolation from compromised credentials.

Backup isolation is especially important for ransomware resilience.

# 🗁 Immutable Backups

Immutable backups cannot be modified or deleted during a defined protection period, subject to the platform's supported controls.

Immutability helps protect backup data from:

* Ransomware.
* Malicious administrators.
* Compromised credentials.
* Accidental deletion.
* Unauthorized retention changes.

Common implementation approaches include:

* Object storage retention locks.
* Write-once-read-many policies.
* Immutable backup vaults.
* Protected snapshots.
* Separate backup administration roles.

An immutable backup design should also protect the management plane and the identities capable of changing retention settings.

# 🗁 Backup Encryption

Backup encryption protects data from unauthorized disclosure.

Encryption should cover:

**Encryption at Rest**

Backup data is encrypted while stored in cloud storage.

**Encryption in Transit**

Backup data is encrypted while moving between production resources and backup storage.

Important considerations:

* Encryption algorithm and configuration.
* Key management.
* Key rotation.
* Key access permissions.
* Key recovery.
* Separation of duties.
* Audit logging.

Encryption keys must remain available during disaster recovery. A backup that cannot be decrypted is not a usable recovery asset.

# 🗁 Backup Security and Access Control

Backup infrastructure should use least-privilege access controls.

Recommended security practices include:

* Separate production and backup administration.
* Use dedicated backup service identities.
* Require strong authentication for privileged access.
* Restrict backup deletion permissions.
* Protect backup management interfaces.
* Enable audit logging.
* Apply immutable retention where appropriate.
* Monitor suspicious access.
* Review permissions regularly.
* Protect encryption keys independently.

# 🗁 Cloud Provider Backup Services

Major cloud providers offer managed backup and recovery capabilities.

**AWS**

Common services and capabilities include:

* AWS Backup.
* Amazon S3 versioning and Object Lock.
* Amazon EBS snapshots.
* Amazon RDS automated backups.
* AWS Backup Vault Lock.
* Cross-account and cross-region backup capabilities.

**Microsoft Azure**

Common services and capabilities include:

* Azure Backup.
* Recovery Services vaults.
* Backup vaults.
* Azure Blob Storage immutability.
* Azure managed disk snapshots.
* Azure Database backup capabilities.

**Google Cloud**

Common services and capabilities include:

* Backup and DR Service.
* Cloud Storage object versioning.
* Bucket retention policies.
* Persistent Disk snapshots.
* Cloud SQL backups.
* Cross-region storage capabilities.

Service support, limitations, and configuration requirements vary by resource type and provider.

# 🗁 Backup Monitoring

Backup monitoring ensures that backup operations are completing successfully and that recovery points remain available.

Monitor:

* Backup job status.
* Backup completion time.
* Backup duration.
* Backup size.
* Backup failures.
* Last successful backup.
* Retention compliance.
* Storage consumption.
* Replication or copy status.
* Restore test results.

Example operational checklist:

```text
[ ] Backup jobs completed successfully.
[ ] Latest recovery points are available.
[ ] Retention policies are active.
[ ] Cross-region copies completed.
[ ] Backup storage capacity is sufficient.
[ ] Encryption settings are enabled.
[ ] Access permissions are reviewed.
[ ] Failed jobs have been investigated.
[ ] Restore tests have been completed.
```

Backup monitoring should generate actionable alerts when critical recovery points are missing or delayed.

# 🗁 Backup Restoration

Backup restoration is the process of recovering data from a backup recovery point.

A typical restoration process:

1. Identify the affected system.
2. Determine the required recovery point.
3. Confirm backup integrity and availability.
4. Select a suitable recovery environment.
5. Verify encryption key availability.
6. Restore the backup.
7. Validate recovered data.
8. Reconnect dependent services.
9. Perform application testing.
10. Approve service restoration.

```mermaid
flowchart TD
    A[Recovery Request] --> B[Identify Required Data]
    B --> C[Select Recovery Point]
    C --> D[Verify Backup]
    D --> E[Restore Data]
    E --> F[Validate Integrity]
    F --> G{Validation Successful?}

    G -->|No| H[Select Another Recovery Point]
    H --> C

    G -->|Yes| I[Reconnect Services]
    I --> J[Application Testing]
    J --> K[Approve Recovery]
```

# 🗁 Backup Validation

A successful backup job does not prove that the data can be restored correctly.

Backup validation should include:

* Backup metadata verification.
* Checksum or integrity verification where supported.
* Database consistency checks.
* File restoration tests.
* Application startup tests.
* Recovery permission checks.
* Encryption and key validation.
* Recovery time measurements.

Perform restoration tests in an isolated environment when possible.

# 🗁 Backup Cost Optimization

Backup cost depends on storage volume, retention duration, replication, retrieval, requests, and management services.

Cost optimization techniques include:

* Selecting suitable storage classes.
* Applying retention policies.
* Using compression where supported.
* Using deduplication where supported.
* Removing expired recovery points according to approved policy.
* Reviewing redundant backups.
* Monitoring cross-region transfer costs.
* Choosing backup frequency based on recovery requirements.
* Testing lifecycle transitions.

Do not reduce backup frequency or retention without evaluating the effect on recovery objectives and business requirements.

# 🗁 Common Backup Problems

| Problem | Possible cause | Recommended response |
|---|---|---|
| Backup job fails | Permissions or service errors | Review job logs and access policies |
| Backup is incomplete | Interrupted transfer | Retry and verify backup integrity |
| Restore fails | Corrupted recovery point | Test alternative recovery points |
| Recovery takes too long | Large dataset or slow retrieval | Optimize recovery architecture |
| Backup costs increase | Excessive retention or storage growth | Review retention and storage classes |
| Cross-region copy fails | Region or permission issue | Verify replication configuration |
| Backup cannot be decrypted | Key unavailable | Maintain independent key recovery |
| Ransomware affects backups | Backup access not isolated | Implement immutable and isolated backups |
| Application data is inconsistent | Application-aware backup missing | Use application-consistent procedures |

# 🗁 Practical Lab: Design a Cloud Backup Policy

Scenario:

A company runs a cloud-hosted application with:

* A relational database.
* Object storage.
* Application configuration.
* Virtual machine disks.
* Infrastructure definitions.

Tasks:

1. Identify the data requiring protection.
2. Classify data by business importance.
3. Define backup types for each resource.
4. Establish backup schedules.
5. Define retention periods.
6. Select backup storage classes.
7. Configure encryption requirements.
8. Design cross-region backup copies.
9. Define access control policies.
10. Establish backup monitoring.
11. Create restoration procedures.
12. Define a regular restore-testing schedule.

Expected outcome:

A documented backup policy that supports the organization's disaster recovery requirements.

# 🗁 Practical Lab: Test Backup Restoration

Create a controlled test environment and use a nonproduction dataset.

Tasks:

1. Create a sample dataset.
2. Configure a backup policy.
3. Execute a backup.
4. Verify the recovery point.
5. Modify or delete selected test data.
6. Restore the original data.
7. Validate the restored records.
8. Measure restoration duration.
9. Record the recovery point used.
10. Document any failures.
11. Repeat with another recovery point.
12. Update the backup runbook.

Never use production data deletion as an unapproved restoration experiment.

# 🗁 Best Practices

* Define backup requirements from business recovery objectives.
* Use multiple recovery points.
* Select appropriate full, incremental, and differential backup methods.
* Protect databases with application-consistent backups.
* Separate backups from production administration.
* Use cross-region and cross-account protection where required.
* Enable immutability for critical backup data.
* Encrypt backups in transit and at rest.
* Protect encryption keys and recovery credentials.
* Enforce retention policies.
* Monitor backup and copy operations.
* Test actual restoration regularly.
* Measure restore duration and data integrity.
* Document recovery procedures.
* Review backup policies after infrastructure changes.

# 🗁 Knowledge Check

1. What is cloud backup?
2. How does backup differ from replication?
3. What is a full backup?
4. How does incremental backup work?
5. How does differential backup work?
6. What is a snapshot?
7. Why are application-consistent backups important?
8. What is a backup retention policy?
9. Why is cross-region backup useful?
10. What is an immutable backup?
11. Why should backup administration be separated from production administration?
12. Why must backup restoration be tested?
13. What happens if encryption keys are unavailable during recovery?
14. Which metrics help determine backup reliability?

# 🗁 Summary

Cloud backup provides recoverable copies of critical data and infrastructure resources.

A reliable backup strategy combines appropriate backup types, scheduling, retention, storage selection, cross-region protection, encryption, access control, monitoring, and restoration testing.

Backups are only valuable when they can be accessed, decrypted, restored, and validated within the organization's recovery requirements.
