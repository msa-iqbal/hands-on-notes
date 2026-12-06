# Block Storage Snapshots

A block storage snapshot is a point-in-time representation of a storage volume.

Cloud providers use snapshots to capture volume data so it can be retained, restored, copied, or used to create additional volumes.

Snapshots are important for:

* Data protection.
* Disaster recovery.
* Volume restoration.
* Database recovery.
* Development and testing.
* Data migration.
* Operational rollback.
* Long-term retention.

For example, an administrator can create a snapshot before upgrading a database server. If the upgrade causes problems, the snapshot can be used as part of a recovery process.

Snapshots are not a replacement for a complete backup strategy. Their consistency, retention, availability, and recovery characteristics depend on the cloud provider and application.

# 🗁 What Is a Snapshot?

A snapshot records the state of a volume at a particular point in time.

Example:

```text
Production Volume
       |
       | Create Snapshot
       v
Volume Snapshot
       |
       ├── Restore Original Volume
       |
       ├── Create New Volume
       |
       ├── Create Test Environment
       |
       └── Copy to Another Region
```

A snapshot generally represents the volume's blocks rather than individual files.

The provider manages the underlying snapshot storage and may optimize it through incremental storage, deduplication, compression, or other implementation techniques.

The exact implementation is provider-specific.

# 🗁 Snapshot Architecture

A typical cloud snapshot architecture includes:

* **Source volume:** The original block storage volume.
* **Snapshot operation:** The process of capturing volume state.
* **Snapshot resource:** The stored point-in-time representation.
* **Snapshot metadata:** Information such as source volume, creation time, encryption, and status.
* **Restore operation:** The process of creating a volume from a snapshot.
* **Retention policy:** Rules that determine how long snapshots are retained.

```mermaid
flowchart TD
    A[Production Volume] --> B[Snapshot Operation]
    B --> C[Cloud Snapshot Storage]
    C --> D[Snapshot Metadata]
    C --> E[Restore Operation]
    E --> F[New Block Volume]
    F --> G[Recovery Environment]
    F --> H[Test Environment]
```

The source volume can often continue operating while a snapshot is being created. However, the exact behavior and consistency guarantees vary by provider and workload.

# 🗁 How Snapshots Work

Cloud providers implement snapshots differently, but many use incremental snapshot mechanisms.

An initial snapshot establishes a baseline representation of the volume.

Later snapshots may store only blocks that changed since the previous snapshot or another provider-defined reference point.

Example:

```text
Volume Data:
    A B C D E F

Snapshot 1:
    A B C D E F

Volume Changes:
    A B X D E Y

Snapshot 2:
    Changed Blocks: C and F

Volume Changes:
    A B X Z E Y

Snapshot 3:
    Changed Blocks: D
```

This illustrates incremental storage conceptually. It does not describe the exact physical storage format used by every cloud provider.

### 🖆 Full and Incremental Snapshots

**Full snapshot**

A full snapshot represents the complete logical state of a volume at a particular point in time.

**Incremental snapshot**

An incremental snapshot stores changes relative to previously captured data according to the provider's implementation.

Incremental snapshots can reduce storage consumption and improve snapshot efficiency.

A snapshot may appear logically complete even when its physical storage uses references to previously stored blocks.

# 🗁 Snapshot Consistency

Snapshot consistency is one of the most important concepts in storage backup design.

A snapshot can capture a volume without necessarily capturing a transactionally consistent application state.

Different consistency levels include:

### 🖆 Crash-Consistent Snapshot

A crash-consistent snapshot captures storage in a state similar to what would remain after an unexpected system shutdown.

It may preserve filesystem-level consistency when the operating system and filesystem support appropriate recovery behavior.

However, applications with pending transactions may require additional recovery operations.

### 🖆 Filesystem-Consistent Snapshot

A filesystem-consistent snapshot is created after filesystem writes are appropriately synchronized or quiesced.

This reduces the risk of filesystem inconsistency.

It does not automatically guarantee application-level consistency.

### 🖆 Application-Consistent Snapshot

An application-consistent snapshot coordinates with the application to capture a valid application state.

For databases, this may require:

* Flushing pending writes.
* Coordinating transaction checkpoints.
* Quiescing application activity.
* Using database-native backup mechanisms.
* Capturing related volumes at a consistent point.

```mermaid
flowchart TD
    A[Snapshot Request] --> B{Consistency Strategy}
    B --> C[Crash Consistent]
    B --> D[Filesystem Consistent]
    B --> E[Application Consistent]

    C --> F[Crash Recovery May Be Required]
    D --> G[Filesystem State Is Synchronized]
    E --> H[Application State Is Coordinated]
```

For production databases, use application-aware backup procedures or supported snapshot coordination mechanisms.

# 🗁 Snapshot Lifecycle

A snapshot normally moves through several lifecycle states.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Available
    Pending --> Error
    Available --> Copying
    Copying --> Available
    Available --> Deleting
    Deleting --> [*]
    Error --> Deleting
```

Common conceptual states include:

* **Pending:** Snapshot creation is in progress.
* **Available:** Snapshot creation has completed.
* **Copying:** Snapshot data is being copied.
* **Error:** Snapshot creation or processing failed.
* **Deleting:** Snapshot deletion is in progress.

Actual state names and transitions differ between providers.

Do not assume that a snapshot is ready for restoration until the provider reports a successful completed state.

# 🗁 Creating Snapshots

Snapshot creation usually involves selecting a source volume and requesting a point-in-time capture.

Typical workflow:

1. Identify the source volume.
2. Determine the required consistency level.
3. Coordinate with the application if necessary.
4. Request snapshot creation.
5. Monitor snapshot progress.
6. Verify successful completion.
7. Apply tags and retention metadata.
8. Confirm backup policy compliance.

```mermaid
sequenceDiagram
    participant A as Administrator
    participant P as Application
    participant V as Cloud Volume
    participant S as Snapshot Service

    A->>P: Prepare application
    P-->>A: Application ready
    A->>V: Request snapshot
    V->>S: Capture volume state
    S-->>A: Snapshot status
    A->>P: Resume normal operation
    A->>S: Verify snapshot availability
```

The exact sequence depends on whether the provider supports online snapshots and application coordination.

# 🗁 Snapshot Scheduling

Production environments should use automated snapshot schedules instead of depending entirely on manual operations.

A snapshot policy defines:

* Snapshot frequency.
* Retention duration.
* Snapshot naming.
* Resource selection.
* Encryption requirements.
* Backup destination.
* Cross-region copy requirements.
* Deletion behavior.

Example schedule:

| Snapshot Type | Frequency | Retention |
|---|---|---|
| Frequent recovery points | Every 4 hours | 2 days |
| Daily snapshots | Daily | 14 days |
| Weekly snapshots | Weekly | 8 weeks |
| Monthly snapshots | Monthly | 12 months |

This is an example policy, not a universal recommendation.

The appropriate schedule depends on business recovery requirements, data change rates, compliance obligations, and storage costs.

### 🖆 RPO and Snapshot Frequency

Recovery Point Objective (RPO) defines the maximum acceptable amount of data loss measured in time.

If snapshots are created every four hours, a failure immediately before the next successful snapshot could result in losing nearly four hours of changes.

```mermaid
flowchart LR
    A[08:00 Snapshot] --> B[12:00 Snapshot]
    B --> C[16:00 Snapshot]
    C --> D[Failure at 17:30]

    C --> E[Latest Available Recovery Point]
    D --> E
```

Snapshot frequency alone does not guarantee the actual RPO.

Snapshot completion time, application consistency, replication delays, and backup failures must also be considered.

# 🗁 Restoring from Snapshots

A snapshot can be used to create a new volume containing the captured data.

Typical restoration workflow:

1. Select a valid snapshot.
2. Select the target region and availability zone.
3. Create a new volume.
4. Wait for the volume to become available.
5. Attach the volume to a compatible instance.
6. Inspect the filesystem.
7. Mount the filesystem.
8. Validate application data.
9. Restore application service when appropriate.

```mermaid
flowchart TD
    A[Available Snapshot] --> B[Create New Volume]
    B --> C[Wait for Volume Availability]
    C --> D[Attach to Compute Instance]
    D --> E[Inspect Filesystem]
    E --> F[Mount Volume]
    F --> G[Validate Data]
    G --> H[Restore Application]
```

A restored volume should normally be treated as a separate resource.

The original production volume is not necessarily modified during restoration.

### 🖆 Linux Recovery Example

Assume a new volume created from a snapshot is exposed as `/dev/sdb`.

Inspect devices:

```bash
lsblk -f
```

Inspect filesystem information:

```bash
sudo blkid
```

Create a mount point:

```bash
sudo mkdir -p /mnt/recovery
```

Mount the appropriate filesystem or partition:

```bash
sudo mount /dev/sdb1 /mnt/recovery
```

Verify:

```bash
findmnt /mnt/recovery
```

Inspect recovered data:

```bash
ls -lah /mnt/recovery
```

The device and partition names depend on the restored volume's partition layout.

Do not format a restored volume when the intention is to recover its existing data.

# 🗁 Snapshot Cloning

Snapshot cloning creates another volume from an existing snapshot.

It is useful for:

* Creating development environments.
* Testing database upgrades.
* Investigating production issues.
* Preparing migration environments.
* Creating temporary recovery systems.

Example:

```text
Production Volume
       |
       v
   Snapshot
       |
       ├── Development Volume
       |
       ├── Testing Volume
       |
       └── Recovery Volume
```

A cloned volume may share underlying storage structures with its source snapshot through provider-specific mechanisms.

Cloning does not necessarily mean that every block is physically copied immediately.

# 🗁 Cross-Region Snapshots

Cross-region snapshot copying stores a snapshot in another cloud region.

This supports geographic disaster recovery and regional migration.

Example:

```mermaid
flowchart LR
    subgraph R1["Primary Region"]
        A[Production Volume]
        B[Snapshot]
        A --> B
    end

    subgraph R2["Disaster Recovery Region"]
        C[Copied Snapshot]
        D[Recovery Volume]
        E[Recovery Application]
        C --> D
        D --> E
    end

    B -->|Cross-Region Copy| C
```

Potential benefits:

* Regional disaster recovery.
* Geographic data protection.
* Migration preparation.
* Additional recovery options.

Considerations include:

* Snapshot copy duration.
* Cross-region transfer charges.
* Destination-region storage costs.
* Encryption key availability.
* Regional service compatibility.
* Recovery procedures.
* Data residency requirements.

Cross-region snapshots do not automatically provide real-time replication.

The recovery point depends on snapshot frequency and copy completion time.

# 🗁 Cross-Account Snapshots

Some cloud providers allow snapshots to be shared with other accounts or projects.

This can support:

* Centralized backup accounts.
* Separate production and recovery accounts.
* Organizational data sharing.
* Migration between environments.

Cross-account sharing must be controlled carefully.

Important security considerations:

* Restrict access to trusted accounts.
* Review snapshot permissions.
* Preserve encryption requirements.
* Control access to encryption keys.
* Avoid exposing snapshots containing sensitive data.
* Monitor snapshot sharing operations.

Snapshot sharing capabilities and restrictions differ between providers.

# 🗁 Snapshot Encryption

Snapshots can contain the same sensitive information as their source volumes.

Encryption should be applied consistently throughout the snapshot lifecycle.

Important considerations:

* Encryption of source volumes.
* Encryption of snapshot data.
* Customer-managed encryption keys.
* Key permissions.
* Cross-region key availability.
* Cross-account key access.
* Key rotation.
* Key deletion and retention dependencies.

A snapshot encrypted using a customer-managed key may become inaccessible if the required key is disabled or permanently deleted.

Design key management and snapshot retention together.

# 🗁 Snapshot Retention

Snapshot retention defines how long snapshots are preserved.

A retention policy prevents unnecessary accumulation of old snapshots while protecting required recovery points.

Common retention strategies include:

* Short-term operational recovery.
* Daily backup retention.
* Weekly backup retention.
* Monthly archival retention.
* Compliance-driven retention.

Retention policies should account for dependencies between incremental snapshots.

Some providers manage these dependencies automatically, while others impose specific deletion constraints.

Never assume that deleting one snapshot always removes only an isolated set of physical blocks.

# 🗁 Snapshot Storage Costs

Snapshot pricing varies by provider and storage implementation.

Potential cost factors include:

* Stored snapshot data.
* Changed blocks.
* Snapshot retention duration.
* Cross-region copying.
* Data transfer.
* Restore operations.
* Archive storage.
* Encryption and key management services.

An incremental snapshot strategy can reduce storage requirements, but the actual billing model is provider-specific.

### 🖆 Cost Optimization

* Remove expired snapshots according to retention policy.
* Avoid unnecessary duplicate snapshots.
* Use lifecycle policies where supported.
* Review cross-region copy requirements.
* Monitor snapshot storage consumption.
* Avoid keeping temporary test snapshots indefinitely.
* Validate that required recovery points remain available.
* Use appropriate archival tiers where supported.

Cost optimization must never remove snapshots required by recovery or compliance policies.

# 🗁 Snapshot Limitations

Snapshots have important operational limitations.

### 🖆 Not Always Application-Consistent

A snapshot may capture a filesystem or database at an inconvenient point during active writes.

Use application-aware coordination for critical workloads.

### 🖆 Recovery Takes Time

Creating a volume from a snapshot does not necessarily mean all data is immediately available at full performance.

Some providers may support lazy loading or background data initialization.

### 🖆 Not Real-Time Replication

Snapshots are point-in-time recovery resources.

They do not automatically replicate every write as it occurs.

### 🖆 Provider-Specific Restrictions

Snapshot operations may have limitations involving:

* Volume types.
* Availability zones.
* Regions.
* Encryption keys.
* Account sharing.
* Volume sizes.
* Concurrent operations.

### 🖆 Dependency on Cloud Provider

Snapshots stored within a provider's storage ecosystem may not be directly portable to another provider.

Migration may require exporting, converting, or transferring data through additional processes.

# 🗁 Cloud Provider Snapshot Implementations

### 🖆 Amazon Web Services

Amazon EBS snapshots provide point-in-time backups of EBS volumes.

Important characteristics include:

* Incremental snapshot behavior.
* Snapshot sharing.
* Cross-region copying.
* Encryption support.
* Volume creation from snapshots.
* Integration with Amazon Data Lifecycle Manager.

Create an EBS snapshot:

```bash
aws ec2 create-snapshot \
  --volume-id vol-0123456789abcdef0 \
  --description "Application data backup"
```

List snapshots:

```bash
aws ec2 describe-snapshots \
  --owner-ids self
```

Create a volume from a snapshot:

```bash
aws ec2 create-volume \
  --snapshot-id snap-0123456789abcdef0 \
  --availability-zone us-east-1a \
  --volume-type gp3
```

Copy a snapshot to another region:

```bash
aws ec2 copy-snapshot \
  --source-region us-east-1 \
  --source-snapshot-id snap-0123456789abcdef0 \
  --destination-region us-west-2 \
  --description "Disaster recovery copy"
```

Official documentation:

<https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html>

### 🖆 Microsoft Azure

Azure Managed Disks supports disk snapshots.

Snapshots can be used to create disks and support recovery or migration workflows.

Create a snapshot:

```bash
az snapshot create \
  --resource-group my-resource-group \
  --name application-disk-snapshot \
  --source application-disk
```

List snapshots:

```bash
az snapshot list \
  --resource-group my-resource-group \
  --output table
```

Show snapshot details:

```bash
az snapshot show \
  --resource-group my-resource-group \
  --name application-disk-snapshot
```

Azure snapshot capabilities, incremental behavior, encryption, and regional restrictions depend on the disk configuration and service capabilities.

Official documentation:

<https://learn.microsoft.com/azure/virtual-machines/snapshot-copy-managed-disk>

### 🖆 Google Cloud Platform

Google Cloud supports Persistent Disk snapshots and snapshot-based recovery workflows.

Snapshots can be used to create new disks and support backup and migration operations.

Create a snapshot:

```bash
gcloud compute disks snapshot application-disk \
  --snapshot-names=application-disk-backup \
  --zone=us-central1-a
```

List snapshots:

```bash
gcloud compute snapshots list
```

Describe a snapshot:

```bash
gcloud compute snapshots describe application-disk-backup
```

Create a disk from a snapshot:

```bash
gcloud compute disks create recovered-disk \
  --source-snapshot=application-disk-backup \
  --zone=us-central1-a
```

Google Cloud snapshot storage, location options, and pricing depend on the selected snapshot configuration.

Official documentation:

<https://cloud.google.com/compute/docs/disks/snapshots>

# 🗁 Snapshot Automation

Automated snapshot management reduces manual operational work and improves backup consistency.

A typical automation architecture includes:

* Scheduled trigger.
* Resource selection.
* Application preparation.
* Snapshot creation.
* Snapshot verification.
* Metadata tagging.
* Retention enforcement.
* Monitoring and alerting.

```mermaid
flowchart TD
    A[Scheduled Trigger] --> B[Select Volumes]
    B --> C[Prepare Applications]
    C --> D[Create Snapshots]
    D --> E[Verify Snapshot Status]
    E --> F[Apply Metadata]
    F --> G[Retention Cleanup]
    G --> H[Monitoring and Reporting]
```

Automation should include error handling.

A backup workflow should not report success merely because a snapshot creation request was accepted. Verify that the snapshot reaches the provider's successful completion state.

# 🗁 Snapshot Backup Strategy

An effective snapshot strategy should be based on recovery requirements rather than arbitrary schedules.

Important elements include:

### 🖆 Recovery Point Objective

RPO defines the maximum acceptable data loss measured in time.

Example:

```text
RPO: 1 hour
```

The backup system must provide sufficiently frequent and reliable recovery points to meet this requirement.

### 🖆 Recovery Time Objective

RTO defines the maximum acceptable time required to restore service after a disruption.

Example:

```text
RTO: 2 hours
```

The recovery process must account for:

* Snapshot selection.
* Volume creation.
* Data initialization.
* Volume attachment.
* Filesystem recovery.
* Application startup.
* Data validation.
* Traffic restoration.

### 🖆 Backup Isolation

Production administrators should not have unrestricted permission to delete every backup.

Consider separate backup accounts or projects, restricted deletion permissions, and immutable retention mechanisms where supported.

### 🖆 Restore Testing

A backup is useful only if it can be restored successfully.

Regularly test:

* Snapshot availability.
* Volume restoration.
* Application consistency.
* Database recovery.
* Encryption key access.
* Cross-region recovery.
* Documented recovery procedures.

# 🗁 Practical Lab: Create and Restore a Cloud Snapshot

### 🖆 Lab Objective

Create a block storage volume, populate it with test data, capture a snapshot, restore a new volume, and verify that the data is preserved.

### 🖆 Requirements

* A cloud account.
* A Linux virtual machine.
* An additional block storage volume.
* Permission to create and manage snapshots.
* Permission to attach and detach volumes.

### 🖆 Step 1: Prepare a Volume

Create and attach an empty volume.

For this example, assume the device is `/dev/sdb`.

Inspect devices:

```bash
lsblk -f
```

Verify that `/dev/sdb` is the correct empty device before proceeding.

### 🖆 Step 2: Create a Filesystem

Create a partition:

```bash
sudo parted /dev/sdb --script \
  mklabel gpt \
  mkpart primary ext4 1MiB 100%
```

Create the filesystem:

```bash
sudo mkfs.ext4 /dev/sdb1
```

### 🖆 Step 3: Mount the Volume

```bash
sudo mkdir -p /mnt/snapshot-lab
```

```bash
sudo mount /dev/sdb1 /mnt/snapshot-lab
```

### 🖆 Step 4: Create Test Data

```bash
echo "Original snapshot data" | \
  sudo tee /mnt/snapshot-lab/data.txt
```

Create another file:

```bash
sudo mkdir -p /mnt/snapshot-lab/application
```

```bash
echo "Application configuration" | \
  sudo tee /mnt/snapshot-lab/application/config.txt
```

Verify:

```bash
find /mnt/snapshot-lab -type f
```

### 🖆 Step 5: Prepare the Volume for Snapshot Creation

For this simple lab, stop any process that writes to the test volume.

Flush pending writes:

```bash
sudo sync
```

For a filesystem-level clean snapshot, unmount the volume before taking the snapshot:

```bash
sudo umount /mnt/snapshot-lab
```

Production snapshot workflows may use provider-supported online snapshot mechanisms and application coordination instead.

### 🖆 Step 6: Create the Snapshot

Use your cloud provider's management interface or CLI.

Example AWS command:

```bash
aws ec2 create-snapshot \
  --volume-id vol-0123456789abcdef0 \
  --description "Snapshot lab backup"
```

Example Azure command:

```bash
az snapshot create \
  --resource-group my-resource-group \
  --name snapshot-lab-backup \
  --source lab-data-volume
```

Example Google Cloud command:

```bash
gcloud compute disks snapshot lab-data-volume \
  --snapshot-names=snapshot-lab-backup \
  --zone=us-central1-a
```

Use the actual volume name or identifier from your environment.

### 🖆 Step 7: Verify Snapshot Completion

Check the snapshot status through the cloud management interface or CLI.

Do not proceed until the provider reports successful completion.

### 🖆 Step 8: Create a New Volume from the Snapshot

Use the provider's restore or create-volume-from-snapshot operation.

Example AWS command:

```bash
aws ec2 create-volume \
  --snapshot-id snap-0123456789abcdef0 \
  --availability-zone us-east-1a \
  --volume-type gp3
```

Example Azure command:

```bash
az disk create \
  --resource-group my-resource-group \
  --name restored-lab-disk \
  --source snapshot-lab-backup
```

Example Google Cloud command:

```bash
gcloud compute disks create restored-lab-disk \
  --source-snapshot=snapshot-lab-backup \
  --zone=us-central1-a
```

### 🖆 Step 9: Attach the Restored Volume

Attach the newly created volume to the Linux virtual machine.

Inspect the available devices:

```bash
lsblk -f
```

Identify the restored volume and its partition.

### 🖆 Step 10: Mount the Restored Filesystem

Assume the restored partition is `/dev/sdc1`.

Create a mount point:

```bash
sudo mkdir -p /mnt/restored-data
```

Mount the filesystem:

```bash
sudo mount /dev/sdc1 /mnt/restored-data
```

### 🖆 Step 11: Verify Recovered Data

Read the original test file:

```bash
cat /mnt/restored-data/data.txt
```

Read the application configuration:

```bash
cat /mnt/restored-data/application/config.txt
```

Expected content:

```text
Original snapshot data
Application configuration
```

The restored volume should contain the data captured when the snapshot was created.

### 🖆 Step 12: Clean Up

When the lab is complete:

1. Stop processes using the restored filesystem.
2. Flush pending writes.
3. Unmount the restored filesystem.
4. Detach both lab volumes when no longer needed.
5. Delete temporary volumes.
6. Delete test snapshots if retention is not required.

Commands:

```bash
sudo sync
sudo umount /mnt/restored-data
```

Perform cloud-side cleanup only after confirming that the resources are no longer required.

# 🗁 Knowledge Check

1. What is a block storage snapshot?
2. How does an incremental snapshot differ from a full logical snapshot?
3. What is the difference between crash consistency and application consistency?
4. Why should databases coordinate with snapshot operations?
5. How can a snapshot be used to create a new volume?
6. What is the purpose of cross-region snapshot copying?
7. How does snapshot retention help with operational recovery?
8. Why can snapshot frequency affect RPO?
9. Why does creating a snapshot not automatically guarantee real-time replication?
10. What should be tested before declaring a backup strategy reliable?
11. How can encryption key deletion affect snapshot recovery?
12. Why should snapshot automation verify completion rather than only request acceptance?

# 🗁 Summary

Block storage snapshots provide point-in-time recovery capabilities for cloud volumes.

Important concepts include:

* Snapshot architecture and lifecycle.
* Full and incremental snapshot behavior.
* Crash, filesystem, and application consistency.
* Snapshot scheduling and retention.
* Volume restoration and cloning.
* Cross-region and cross-account copying.
* Encryption and access control.
* Snapshot storage costs.
* Automated backup workflows.
* RPO, RTO, and restore testing.

A reliable snapshot strategy combines appropriate scheduling, application consistency, secure retention, monitoring, and regularly tested recovery procedures.
