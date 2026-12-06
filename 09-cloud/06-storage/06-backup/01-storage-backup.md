# Storage Backup

Storage backup is the process of creating recoverable copies of data stored in cloud object, block, and file storage systems. Backups protect against accidental deletion, application errors, ransomware, data corruption, infrastructure failures, and regional disasters.

Cloud storage platforms provide several mechanisms for protecting data, including native backup services, snapshots, object versioning, replication, immutable storage, and application-level backup tools.

Understanding how these mechanisms differ is essential when designing reliable cloud infrastructure.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain storage backup concepts and architectures.
* Distinguish backups, snapshots, replication, and versioning.
* Design backup strategies for object, block, and file storage.
* Apply the 3-2-1 backup principle.
* Define Recovery Point Objective (RPO) and Recovery Time Objective (RTO).
* Implement automated backup schedules and retention policies.
* Protect backups against accidental deletion and ransomware.
* Test backup restoration procedures.

# 🗁 What Is Storage Backup?

A storage backup is an independent or logically protected copy of data that can be used to restore information after a failure or unwanted change.

Consider an application that stores uploaded documents in cloud object storage.

If a user accidentally deletes a document, the application needs a reliable way to recover it.

A backup system may preserve:

* Original files and objects.
* Previous versions.
* Metadata and object attributes.
* Access-control information where supported.
* Backup configuration and recovery information.

A backup is useful only when its contents can be restored successfully.

# 🗁 Why Storage Backup Is Important

Common data-loss scenarios include:

| Scenario | Potential impact | Backup benefit |
|---|---|---|
| Accidental deletion | Missing files or objects | Restore deleted data |
| Application bug | Incorrectly modified data | Recover a previous state |
| Ransomware | Encrypted or corrupted files | Restore clean copies |
| Hardware failure | Unavailable storage | Recover from another copy |
| Regional outage | Loss of access to a region | Recover from another location |
| Configuration error | Incorrect storage state | Restore data and configuration |
| Malicious activity | Unauthorized deletion | Recover protected copies |

Replication alone does not protect against every scenario. If an application deletes an object and that deletion is replicated, the replicated destination may also lose the object.

Backups should therefore provide recovery capabilities beyond ordinary replication.

# 🗁 Backup, Snapshot, Replication, and Versioning

These mechanisms solve related but different problems.

| Mechanism | Primary purpose | Typical behavior |
|---|---|---|
| Backup | Long-term recovery | Preserves recoverable copies |
| Snapshot | Point-in-time recovery | Captures storage state |
| Replication | Availability and geographic distribution | Copies changes to another location |
| Versioning | Object-level history | Preserves multiple object versions |

A complete data-protection architecture may combine all four.

```mermaid
flowchart TD
    A[Production Data] --> B[Versioning]
    A --> C[Snapshots]
    A --> D[Backup Service]
    A --> E[Replication]
    B --> F[Recover Previous Object Version]
    C --> G[Restore Storage State]
    D --> H[Long-Term Recovery]
    E --> I[Regional Availability]
```

# 🗁 The 3-2-1 Backup Principle

The 3-2-1 principle is a widely used backup strategy:

* Maintain at least three copies of important data.
* Store copies on at least two different storage systems or media.
* Keep at least one copy off-site.

For cloud environments, a practical interpretation might be:

| Copy | Location | Purpose |
|---|---|---|
| Primary | Production object storage | Normal application operations |
| Secondary | Separate backup storage account | Operational recovery |
| Tertiary | Separate region or isolated account | Disaster recovery |

The copies should not all depend on the same credentials, administrative account, or failure domain.

For stronger ransomware protection, consider immutable backup retention and isolated backup administration.

# 🗁 The 3-2-1-1-0 Extension

A more defensive variation is the 3-2-1-1-0 strategy:

* Three copies of data.
* Two different storage types or systems.
* One off-site copy.
* One offline or immutable copy.
* Zero unverified backup errors.

The final requirement emphasizes that backup jobs must be monitored and restoration must be tested.

An automated backup process that silently fails is not a reliable recovery strategy.

# 🗁 Recovery Point Objective (RPO)

Recovery Point Objective defines the maximum acceptable amount of data loss measured in time.

For example:

If an application has an RPO of one hour, the backup architecture should allow recovery to a point no more than one hour before the incident.

| RPO | Possible backup frequency |
|---|---|
| 24 hours | Daily |
| 12 hours | Every 12 hours |
| 4 hours | Every 4 hours |
| 1 hour | Hourly |
| 15 minutes | Every 15 minutes or continuous protection |

These are planning examples, not guarantees. Actual recovery points depend on backup completion, consistency, replication lag, and service capabilities.

# 🗁 Recovery Time Objective (RTO)

Recovery Time Objective defines the maximum acceptable time required to restore a service after a failure.

For example:

If a service has an RTO of two hours, its recovery process should restore the required data and application functionality within two hours.

RTO includes more than copying files:

* Detecting and diagnosing the incident.
* Selecting a valid recovery point.
* Provisioning replacement infrastructure.
* Restoring data.
* Reconfiguring application dependencies.
* Validating application functionality.
* Redirecting traffic.

A backup may be technically available but still take too long to restore.

# 🗁 RPO and RTO Comparison

| Property | RPO | RTO |
|---|---|---|
| Meaning | Maximum acceptable data loss | Maximum acceptable downtime |
| Measures | Time between recovery point and incident | Time required to restore service |
| Influences | Backup frequency and replication | Restore speed and recovery architecture |
| Example | 30 minutes | 2 hours |

```mermaid
flowchart LR
    A[Last Valid Backup] --> B[Incident]
    B --> C[Recovery Begins]
    C --> D[Service Restored]
    A -.->|RPO: Data Loss Window| B
    B -.->|RTO: Recovery Duration| D
```

# 🗁 Object Storage Backup

Object storage platforms commonly provide several data-protection capabilities:

* Object versioning.
* Cross-region replication.
* Object lock and retention.
* Backup services.
* Lifecycle policies.
* Independent copies in separate accounts or projects.

For example, Amazon S3 supports versioning and replication. Google Cloud Storage supports object versioning and replication configurations. Azure Blob Storage provides versioning, soft delete, and backup capabilities through supported services and configurations.

A practical object-storage backup architecture:

```mermaid
flowchart TD
    A[Application] --> B[Production Bucket]
    B --> C[Backup Process]
    C --> D[Backup Bucket]
    C --> E[Separate Backup Account]
    E --> F[Immutable Retention]
    D --> G[Lifecycle Management]
    F --> H[Recovery Process]
    G --> H
```

Important design considerations:

* Use separate backup destinations.
* Preserve required object metadata.
* Configure retention and lifecycle rules.
* Protect backup permissions independently.
* Verify object integrity.
* Test individual object and bulk restoration.
* Consider replication lag and deletion propagation.

# 🗁 Block Storage Backup

Block storage provides persistent virtual disks for workloads such as:

* Virtual machine operating systems.
* Databases.
* Application data volumes.
* Transaction-processing systems.
* Enterprise applications.

Block-storage backups commonly use snapshots or managed backup services.

Examples include:

| Provider | Service |
|---|---|
| AWS | Amazon EBS Snapshots and AWS Backup |
| Google Cloud | Persistent Disk snapshots and Backup and DR |
| Azure | Azure Disk Backup and managed disk snapshots |

A block-storage backup workflow:

```mermaid
flowchart TD
    A[Virtual Machine] --> B[Attached Block Volume]
    B --> C[Snapshot Schedule]
    C --> D[Snapshot Repository]
    D --> E[Retention Management]
    D --> F[Restore Snapshot]
    F --> G[New Block Volume]
    G --> H[Attach to Recovery VM]
```

Important considerations:

* Determine whether the application requires application-consistent backups.
* Coordinate database writes and filesystem operations.
* Understand snapshot consistency guarantees.
* Protect snapshots from unauthorized deletion.
* Consider snapshot storage and retention costs.
* Test restoring snapshots into new volumes.

# 🗁 File Storage Backup

Cloud file storage commonly provides shared directories accessed through protocols such as NFS and SMB.

Backup requirements may include:

* File contents.
* Directory structures.
* File permissions.
* Ownership information.
* Timestamps.
* Extended attributes.
* Access-control lists.
* Symbolic links and other filesystem metadata.

Examples of cloud file-storage platforms include:

* Amazon EFS.
* Azure Files.
* Google Cloud Filestore.

Backup capabilities vary by service, configuration, and supported backup integration.

A file-storage backup architecture:

```mermaid
flowchart TD
    A[Applications and Clients] --> B[Shared File System]
    B --> C[Backup Service]
    C --> D[Backup Repository]
    D --> E[Retention Policy]
    D --> F[File Recovery]
    F --> G[Restored File System]
```

When designing file backups, validate that the recovery process preserves the metadata required by applications.

# 🗁 Application-Consistent and Crash-Consistent Backups

A storage backup may capture data at different consistency levels.

**Crash-consistent backup**

Captures storage as if the system experienced an abrupt shutdown at the snapshot point.

It may preserve filesystem consistency, but application-level operations might not have completed.

**Application-consistent backup**

Coordinates with the application to ensure that its data is in a recoverable state.

For databases, this may involve:

* Database-native backup operations.
* Write-ahead log preservation.
* Transaction checkpoints.
* Filesystem freeze operations.
* Application quiescing.

For example, copying a database volume while transactions are actively writing may not produce an application-consistent backup.

Use database-native backup mechanisms or supported application-aware backup integrations when transaction-level consistency is required.

# 🗁 Full, Incremental, and Differential Backups

Backup methods determine how much data is copied during each backup operation.

**Full backup**

Copies the entire selected dataset.

Advantages:

* Straightforward recovery.
* Independent recovery point.
* Simpler backup-chain management.

Disadvantages:

* Higher storage consumption.
* Longer backup duration.
* Greater data-transfer requirements.

**Incremental backup**

Copies changes since the most recent backup, whether full or incremental.

Advantages:

* Lower storage requirements.
* Reduced backup duration.
* Efficient for frequently changing datasets.

Disadvantages:

* Recovery may depend on multiple backup points.
* Backup-chain integrity becomes important.

**Differential backup**

Copies changes since the last full backup.

Advantages:

* Recovery requires the full backup and latest differential backup.
* Often simpler recovery than a long incremental chain.

Disadvantages:

* Differential backup size generally increases until the next full backup.

```mermaid
flowchart TD
    A[Full Backup] --> B[Incremental 1]
    B --> C[Incremental 2]
    C --> D[Incremental 3]
    A --> E[Differential 1]
    A --> F[Differential 2]
    A --> G[Differential 3]
```

Not every cloud snapshot service exposes these exact backup types. Some services use internal incremental storage while presenting independent snapshot recovery points.

Understand the provider's implementation rather than assuming that every snapshot is a full physical copy.

# 🗁 Backup Scheduling

Backup scheduling should reflect business requirements and data-change frequency.

Example schedule:

| Workload | Example schedule | Retention |
|---|---|---|
| Temporary application files | Daily | 7 days |
| User-uploaded documents | Daily | 30 days |
| Critical database volumes | Every 4 hours | 30 days |
| Compliance records | Daily | Policy-defined |
| Long-term business archives | Monthly | Several years, if required |

These are illustrative values. Actual schedules must follow business, contractual, and regulatory requirements.

A backup schedule should define:

* Backup frequency.
* Backup window.
* Retention period.
* Destination.
* Encryption requirements.
* Failure notification.
* Recovery testing frequency.

# 🗁 Backup Retention

Retention defines how long backup copies remain available.

Retention policies may use:

* Time-based expiration.
* Number of recovery points.
* Daily, weekly, monthly, and yearly schedules.
* Legal holds.
* Regulatory retention requirements.
* Immutable retention periods.

Example retention policy:

```mermaid
flowchart TD
    A[Daily Backups] --> B[Keep 30 Days]
    B --> C[Weekly Recovery Points]
    C --> D[Keep 12 Weeks]
    D --> E[Monthly Recovery Points]
    E --> F[Keep 12 Months]
    F --> G[Long-Term Archive]
```

Retention policies must account for dependencies between backup generations.

Deleting a backup that is required by an incremental recovery chain may make later recovery points unusable.

# 🗁 Backup Encryption

Backups often contain sensitive information and should be encrypted.

Two major encryption stages are:

**Encryption at rest**

Protects backup data stored in a repository or storage service.

Common approaches include:

* Provider-managed encryption keys.
* Customer-managed encryption keys.
* Hardware security modules.
* Service-specific key-management integrations.

**Encryption in transit**

Protects data while moving between production systems and backup destinations.

Common mechanisms include:

* TLS.
* Encrypted VPN connections.
* Secure private connectivity.
* Encrypted backup-agent communication.

Key management must be designed carefully.

If the encryption key is deleted or becomes inaccessible, the backup may become unrecoverable even when the backup files still exist.

# 🗁 Immutable Backups

Immutable backups cannot be modified or deleted during a configured protection period, subject to the platform's enforcement model and administrative controls.

They help defend against:

* Ransomware.
* Malicious administrators.
* Accidental deletion.
* Unauthorized modification.
* Backup repository compromise.

Common implementations include:

| Provider | Relevant capability |
|---|---|
| AWS | S3 Object Lock and supported AWS Backup Vault Lock configurations |
| Google Cloud | Bucket retention policies and Bucket Lock |
| Azure | Immutable Blob Storage and supported backup vault protections |

Immutable retention must be configured deliberately.

For example, S3 Object Lock supports governance and compliance retention modes. Their authorization and override behavior differ.

A backup architecture should also protect the identity and administrative systems used to manage retention.

# 🗁 Cross-Account and Cross-Region Backups

Storing backups in a separate failure domain improves resilience.

**Cross-account backup**

Stores recovery copies in a different cloud account or subscription.

Benefits:

* Reduces dependence on production credentials.
* Limits the impact of compromised administrators.
* Supports centralized backup governance.
* Separates production and recovery responsibilities.

**Cross-region backup**

Stores copies in another geographic region.

Benefits:

* Supports regional disaster recovery.
* Reduces dependence on one regional infrastructure boundary.
* Provides geographic separation.

Consider:

* Data residency requirements.
* Regional service availability.
* Replication and transfer costs.
* Encryption-key availability.
* Network bandwidth.
* Restore-time requirements.

Cross-region storage alone does not guarantee that an application can recover. Compute, networking, identity, DNS, and application dependencies must also be prepared.

# 🗁 Backup Monitoring

Backup systems should provide operational visibility.

Monitor:

| Metric | Purpose |
|---|---|
| Backup job status | Detect successful and failed jobs |
| Last successful backup | Verify backup freshness |
| Backup duration | Detect performance changes |
| Backup size | Identify unexpected data changes |
| Storage consumption | Control repository growth |
| Replication lag | Measure destination freshness |
| Restore-test results | Verify recoverability |
| Retention compliance | Detect policy violations |

Example alert conditions:

* A critical backup job fails.
* No successful backup exists within the defined RPO.
* Backup duration exceeds its expected window.
* Backup storage approaches capacity limits.
* Replication lag exceeds the recovery requirement.
* An immutable retention policy is changed unexpectedly.

Monitoring should notify the team responsible for recovery, not merely record failures in a dashboard.

# 🗁 Backup Restoration Process

A recovery procedure should be documented and repeatable.

Typical workflow:

```mermaid
flowchart TD
    A[Incident Detected] --> B[Assess Data Loss]
    B --> C[Select Recovery Point]
    C --> D[Validate Backup]
    D --> E[Provision Recovery Storage]
    E --> F[Restore Data]
    F --> G[Validate Integrity]
    G --> H[Reconnect Applications]
    H --> I[Validate Service]
    I --> J[Document Recovery]
```

Recovery procedures should specify:

* Who can authorize restoration.
* Which backup should be selected.
* How to verify backup integrity.
* Where to restore the data.
* How to preserve permissions and metadata.
* How to validate application functionality.
* How to redirect application traffic.
* How to document the incident.

Restoring into a separate environment first can prevent a damaged backup from overwriting healthy production data.

# 🗁 AWS Storage Backup Example

AWS provides several storage-protection mechanisms.

| Storage | Backup capability |
|---|---|
| Amazon S3 | Versioning, replication, Object Lock, AWS Backup support for supported configurations |
| Amazon EBS | EBS snapshots and AWS Backup |
| Amazon EFS | AWS Backup |
| Amazon FSx | AWS Backup support varies by file-system type |

Example: list EBS snapshots owned by the current account.

```bash
aws ec2 describe-snapshots \
  --owner-ids self \
  --query 'Snapshots[*].[SnapshotId,VolumeId,StartTime,State]' \
  --output table
```

Create a snapshot:

```bash
aws ec2 create-snapshot \
  --volume-id vol-0123456789abcdef0 \
  --description "Application data backup"
```

Inspect the snapshot:

```bash
aws ec2 describe-snapshots \
  --snapshot-ids snap-0123456789abcdef0
```

Create a volume from a snapshot:

```bash
aws ec2 create-volume \
  --snapshot-id snap-0123456789abcdef0 \
  --availability-zone us-east-1a \
  --volume-type gp3
```

The example identifiers and region are placeholders. A restored EBS volume must be compatible with the target Availability Zone and attachment configuration.

# 🗁 Google Cloud Storage Backup Example

Google Cloud provides multiple backup and recovery mechanisms for storage resources.

For Cloud Storage, object versioning and bucket-level retention can help protect object data. For persistent disks, snapshots provide point-in-time recovery.

List disk snapshots:

```bash
gcloud compute snapshots list
```

Create a snapshot:

```bash
gcloud compute disks snapshot app-disk \
  --zone=us-central1-a \
  --snapshot-names=app-disk-backup-001
```

Describe a snapshot:

```bash
gcloud compute snapshots describe app-disk-backup-001
```

Create a disk from a snapshot:

```bash
gcloud compute disks create restored-app-disk \
  --source-snapshot=app-disk-backup-001 \
  --zone=us-central1-a
```

Use a recovery zone compatible with the intended workload and verify the snapshot's location and encryption configuration.

# 🗁 Azure Storage Backup Example

Azure provides backup and recovery capabilities for supported storage services.

Examples include:

* Azure Backup for supported Azure workloads.
* Blob versioning and soft delete.
* Immutable Blob Storage.
* Managed disk snapshots.
* Azure Files backup through supported Recovery Services configurations.

List managed disk snapshots:

```bash
az snapshot list \
  --resource-group my-resource-group \
  --output table
```

Create a managed disk snapshot:

```bash
az snapshot create \
  --resource-group my-resource-group \
  --name app-disk-snapshot \
  --source app-disk
```

Inspect the snapshot:

```bash
az snapshot show \
  --resource-group my-resource-group \
  --name app-disk-snapshot
```

Create a disk from a snapshot:

```bash
az disk create \
  --resource-group my-resource-group \
  --name restored-app-disk \
  --source app-disk-snapshot
```

The source disk and snapshot must satisfy Azure's supported region, encryption, and configuration requirements.

# 🗁 Backup Security Best Practices

Follow these practices when implementing cloud storage backups:

* Use dedicated backup accounts or projects where practical.
* Apply least-privilege IAM permissions.
* Separate backup administration from production administration.
* Enable encryption at rest and in transit.
* Protect encryption keys and test key recovery.
* Use immutable retention for critical backups.
* Enable audit logging for backup operations.
* Monitor deletion and retention-policy changes.
* Use separate credentials for backup automation.
* Protect backup destinations from unauthorized access.
* Test restoration regularly.
* Document recovery responsibilities.
* Review backup policies after infrastructure changes.

# 🗁 Common Backup Mistakes

**Mistake: Treating replication as a complete backup**

Replication may copy accidental deletions or corrupted data.

**Mistake: Never testing restoration**

A successful backup job does not prove that data can be restored.

**Mistake: Storing all backups in the production account**

A compromised production identity may also compromise recovery copies.

**Mistake: Ignoring application consistency**

A snapshot may capture data during an incomplete transaction.

**Mistake: Using retention periods without business requirements**

Retention should reflect recovery, compliance, and operational needs.

**Mistake: Ignoring encryption-key dependencies**

A backup is useless if its decryption key cannot be recovered.

**Mistake: Measuring backup success only by job status**

Monitor backup freshness, integrity, retention, and restoration results.

# 🗁 Practical Lab: Create and Restore a Storage Backup

This lab demonstrates how to create an AWS EBS snapshot and restore a new volume from it.

**Requirements**

* An AWS account.
* AWS CLI installed and configured.
* An existing EBS volume.
* Permission to create snapshots and volumes.
* An appropriate Availability Zone.

**Step 1: Identify the volume**

```bash
aws ec2 describe-volumes \
  --query 'Volumes[*].[VolumeId,AvailabilityZone,State,Size]' \
  --output table
```

Select the volume that you want to protect.

**Step 2: Create a snapshot**

```bash
aws ec2 create-snapshot \
  --volume-id vol-0123456789abcdef0 \
  --description "Hands-on storage backup lab"
```

Record the returned snapshot ID.

**Step 3: Wait for snapshot completion**

```bash
aws ec2 wait snapshot-completed \
  --snapshot-ids snap-0123456789abcdef0
```

**Step 4: Verify the snapshot**

```bash
aws ec2 describe-snapshots \
  --snapshot-ids snap-0123456789abcdef0 \
  --query 'Snapshots[*].[SnapshotId,State,VolumeSize]' \
  --output table
```

**Step 5: Create a recovery volume**

Use the same Availability Zone as the intended EC2 instance.

```bash
aws ec2 create-volume \
  --snapshot-id snap-0123456789abcdef0 \
  --availability-zone us-east-1a \
  --volume-type gp3
```

Record the new volume ID.

**Step 6: Verify the recovery volume**

```bash
aws ec2 describe-volumes \
  --volume-ids vol-REPLACEMENT_ID
```

**Step 7: Attach the restored volume**

```bash
aws ec2 attach-volume \
  --volume-id vol-REPLACEMENT_ID \
  --instance-id i-0123456789abcdef0 \
  --device /dev/sdf
```

On supported Linux instances, the operating system may expose the device under a different NVMe name.

Inspect available devices:

```bash
lsblk
```

**Step 8: Mount and inspect the restored filesystem**

Identify the correct partition and filesystem before mounting.

```bash
sudo mkdir -p /mnt/recovery
sudo mount /dev/DEVICE_PARTITION /mnt/recovery
```

Inspect the recovered files:

```bash
sudo ls -lah /mnt/recovery
```

Do not format the restored volume. Formatting would destroy the recovered filesystem.

**Step 9: Validate the recovery**

Verify:

* Expected files exist.
* File contents are readable.
* Ownership and permissions are correct.
* Application data is consistent.
* The recovered data meets the required recovery point.

**Step 10: Clean up lab resources**

After validating the recovery, detach and delete the temporary volume and snapshot if they are no longer required.

```bash
aws ec2 detach-volume \
  --volume-id vol-REPLACEMENT_ID
```

Delete the temporary volume after it is detached:

```bash
aws ec2 delete-volume \
  --volume-id vol-REPLACEMENT_ID
```

Delete the snapshot only if it is not subject to retention, legal hold, or other protection requirements:

```bash
aws ec2 delete-snapshot \
  --snapshot-id snap-0123456789abcdef0
```

# 🗁 Knowledge Check

1. What is the primary purpose of a storage backup?
2. How does a backup differ from replication?
3. What does the 3-2-1 backup principle recommend?
4. What is the difference between RPO and RTO?
5. Why might a crash-consistent snapshot be insufficient for a database?
6. What is the difference between incremental and differential backups?
7. Why should backup copies be stored in separate accounts or failure domains?
8. How does immutable storage help protect against ransomware?
9. Why must encryption-key recovery be included in a backup strategy?
10. What should be validated during a restoration test?

# 🗁 Summary

Cloud storage backup provides a foundation for data recovery and business continuity.

A reliable backup strategy combines:

* Appropriate backup frequency.
* Defined RPO and RTO targets.
* Independent backup copies.
* Cross-account or cross-region protection.
* Encryption and access control.
* Immutable retention where appropriate.
* Monitoring and automated scheduling.
* Regular restoration testing.

The most important principle is simple: backup systems must be designed around successful recovery, not merely successful backup creation.
