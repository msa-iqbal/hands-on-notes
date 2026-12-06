# Cloud Storage Troubleshooting

Cloud storage troubleshooting is the process of identifying and resolving problems affecting cloud-based storage resources, including block storage, object storage, file storage, snapshots, backups, storage performance, capacity, and data availability.

Cloud storage problems can affect application availability, database performance, data integrity, backup operations, and business continuity.

Effective troubleshooting requires examining the storage service, network connectivity, access permissions, storage configuration, operating system, and application behavior.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand common cloud storage failure scenarios.
* Diagnose unavailable storage resources.
* Troubleshoot block, object, and file storage.
* Investigate disk attachment and mounting problems.
* Identify storage capacity and performance bottlenecks.
* Diagnose snapshot and backup failures.
* Investigate data access and consistency problems.
* Use cloud-provider storage diagnostic tools.
* Recover storage resources safely.
* Establish storage monitoring and troubleshooting practices.

# 🗁 Cloud Storage Architecture

### 🖆 Storage Service Types

Cloud platforms commonly provide three primary storage models.

| Storage Type | Description | Typical Use Cases |
|---|---|---|
| Block storage | Raw storage volumes presented as block devices | VM disks and databases |
| Object storage | Data stored as objects in buckets or containers | Backups, media, documents |
| File storage | Shared hierarchical filesystem | Shared application files and user directories |

### 🖆 Storage Architecture

```mermaid
flowchart TD
    APP[Application]
    VM[Virtual Machine]
    BLOCK[Block Storage]
    OBJECT[Object Storage]
    FILE[File Storage]
    BACKUP[Backup and Snapshot]
    MONITOR[Storage Monitoring]

    APP --> VM
    VM --> BLOCK
    APP --> OBJECT
    APP --> FILE
    BLOCK --> BACKUP
    OBJECT --> BACKUP
    FILE --> BACKUP
    BLOCK --> MONITOR
    OBJECT --> MONITOR
    FILE --> MONITOR
```

### 🖆 Common Storage Problems

| Problem | Possible Cause |
|---|---|
| Disk unavailable | Detachment or provider issue |
| Volume attachment fails | Zone or configuration mismatch |
| Filesystem cannot mount | Filesystem corruption or wrong device |
| Disk full | Insufficient capacity |
| High storage latency | IOPS or throughput limitation |
| Object access denied | IAM or bucket policy |
| File share unavailable | Network or protocol problem |
| Snapshot fails | Resource state or permissions |
| Backup incomplete | Scheduling or application consistency |
| Data appears missing | Incorrect path, version, or object key |

### 🖆 Initial Storage Investigation

Collect the following information before making changes:

* Storage resource identifier.
* Storage type.
* Cloud provider and region.
* Availability zone, where applicable.
* Storage capacity.
* Attachment and mount status.
* Filesystem type.
* IOPS and throughput configuration.
* Access permissions.
* Recent configuration changes.
* Backup and snapshot history.
* Relevant application and operating system logs.

# 🗁 Block Storage Troubleshooting

### 🖆 Volume Attachment Problems

Block storage volumes are commonly attached to cloud virtual machines as virtual disks.

Attachment failures can result from:

* Volume and VM availability-zone mismatch.
* Unsupported instance type.
* Attachment limits.
* Volume already attached elsewhere.
* Missing permissions.
* Invalid device configuration.
* Provider-side infrastructure problems.

Investigation checklist:

1. Confirm the volume exists.
2. Verify its current state.
3. Check the VM state.
4. Confirm zone compatibility.
5. Review attachment limits.
6. Inspect provider operation logs.
7. Verify that the operating system detects the device.

### 🖆 Linux Disk Detection

List block devices:

```bash
lsblk
```

Display disk information:

```bash
sudo fdisk -l
```

Inspect kernel disk messages:

```bash
sudo dmesg -T | grep -iE 'disk|scsi|nvme|error'
```

Inspect device identifiers:

```bash
ls -l /dev/disk/by-id/
```

Inspect device UUIDs:

```bash
sudo blkid
```

A newly attached disk may appear under a different device name than expected. Prefer stable identifiers such as filesystem UUIDs or provider-supported device identifiers when configuring persistent mounts.

### 🖆 Windows Disk Detection

List disks:

```powershell
Get-Disk
```

List partitions:

```powershell
Get-Partition
```

List volumes:

```powershell
Get-Volume
```

Inspect storage configuration:

```powershell
Get-PhysicalDisk
```

A newly attached disk may require initialization, partition creation, formatting, or drive-letter assignment before applications can use it.

### 🖆 Volume Attachment Workflow

```mermaid
flowchart TD
    START[Volume Attachment Fails]
    RESOURCE[Verify Volume State]
    VM[Verify VM State]
    ZONE[Check Availability Zone]
    LIMIT[Check Attachment Limits]
    PERMISSION[Verify Permissions]
    ATTACH[Retry Attachment]
    OS[Check Guest OS Detection]
    VERIFY[Verify Storage Availability]

    START --> RESOURCE
    RESOURCE --> VM
    VM --> ZONE
    ZONE --> LIMIT
    LIMIT --> PERMISSION
    PERMISSION --> ATTACH
    ATTACH --> OS
    OS --> VERIFY
```

# 🗁 Filesystem and Mount Problems

### 🖆 Mount Failure

Common causes:

* Incorrect device path.
* Unsupported filesystem.
* Filesystem corruption.
* Missing filesystem utilities.
* Incorrect mount options.
* Invalid `/etc/fstab` configuration.
* Device not attached.
* Filesystem UUID mismatch.

Inspect mounted filesystems:

```bash
findmnt
```

Inspect filesystem types:

```bash
lsblk -f
```

Check disk usage:

```bash
df -hT
```

Inspect mount configuration:

```bash
cat /etc/fstab
```

### 🖆 Test a Filesystem Mount

For an existing filesystem, identify the correct device first.

Example:

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
```

Verify the mount:

```bash
findmnt /mnt/data
```

Inspect available capacity:

```bash
df -h /mnt/data
```

Do not format a disk merely because mounting fails. Formatting an existing volume can destroy its data.

### 🖆 Persistent Mount Problems

A filesystem configured in `/etc/fstab` may prevent normal startup if the device is unavailable.

Validate the configuration:

```bash
sudo findmnt --verify
```

Test configured mounts:

```bash
sudo mount -a
```

For noncritical data disks, suitable `nofail` and systemd device-timeout options can help prevent an unavailable optional volume from blocking boot. Choose mount options according to workload requirements.

### 🖆 Filesystem Corruption

Possible symptoms:

* Read-only filesystem.
* Input/output errors.
* Files disappearing.
* Application write failures.
* Mount failures.
* Kernel filesystem warnings.

Inspect kernel messages:

```bash
sudo journalctl -k -p warning
```

Identify the filesystem:

```bash
lsblk -f
```

Filesystem repair must use the correct tool for the filesystem type.

For example, ext4 supports:

```bash
sudo e2fsck -f /dev/sdb1
```

Run filesystem repair on an unmounted filesystem. Preserve a snapshot or backup before attempting repair, especially when the cause of corruption is unknown.

# 🗁 Storage Capacity Problems

### 🖆 Disk Full

A full disk can cause:

* Application write failures.
* Database transaction failures.
* Log generation errors.
* Service startup failures.
* Temporary file creation failures.
* Operating system instability.

Check filesystem capacity:

```bash
df -h
```

Check inode usage:

```bash
df -i
```

Identify large directories:

```bash
sudo du -xhd1 /var
```

Find large files:

```bash
sudo find /var -type f -size +500M
```

Inspect open deleted files that still consume disk space:

```bash
sudo lsof +L1
```

### 🖆 Disk Expansion Problems

Increasing a cloud volume does not always automatically expand the guest operating system's partition and filesystem.

The process usually involves:

1. Increase the cloud volume size.
2. Confirm that the operating system detects the new capacity.
3. Expand the partition if required.
4. Expand the filesystem.
5. Verify the available capacity.

Inspect devices:

```bash
lsblk
```

For an appropriate partition layout, `growpart` can expand a partition:

```bash
sudo growpart /dev/sdb 1
```

For ext4:

```bash
sudo resize2fs /dev/sdb1
```

For XFS:

```bash
sudo xfs_growfs /mnt/data
```

The device names, partition numbers, and mount points must match the actual system.

### 🖆 Capacity Troubleshooting Workflow

```mermaid
flowchart TD
    ALERT[Disk Capacity Alert]
    USAGE[Inspect Filesystem Usage]
    INODE[Check Inode Consumption]
    LARGE[Identify Large Files]
    CAUSE[Determine Capacity Cause]
    CLEANUP[Remove Disposable Data]
    EXPAND[Expand Cloud Volume]
    FILESYSTEM[Expand Partition and Filesystem]
    VERIFY[Verify Available Capacity]

    ALERT --> USAGE
    USAGE --> INODE
    INODE --> LARGE
    LARGE --> CAUSE
    CAUSE --> CLEANUP
    CAUSE --> EXPAND
    EXPAND --> FILESYSTEM
    CLEANUP --> VERIFY
    FILESYSTEM --> VERIFY
```

# 🗁 Storage Performance Problems

### 🖆 High Storage Latency

Storage latency measures the time required to complete storage operations.

High latency can result from:

* Insufficient IOPS.
* Throughput limitations.
* Excessive queue depth.
* Storage service throttling.
* Large random I/O workloads.
* Disk contention.
* Network congestion.
* Storage backend problems.

Investigate:

* Read latency.
* Write latency.
* IOPS.
* Throughput.
* Queue depth.
* Disk utilization.
* Application response time.

### 🖆 Linux Storage Diagnostics

Install `sysstat` where required, then inspect device statistics:

```bash
iostat -xz 1 5
```

Inspect process-level I/O:

```bash
sudo iotop
```

Inspect block device information:

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT
```

Inspect device statistics:

```bash
cat /proc/diskstats
```

### 🖆 Windows Storage Diagnostics

Inspect disk performance counters:

```powershell
Get-Counter '\PhysicalDisk(*)\Avg. Disk sec/Read'
```

Inspect write latency:

```powershell
Get-Counter '\PhysicalDisk(*)\Avg. Disk sec/Write'
```

Inspect disk activity:

```powershell
Get-Counter '\PhysicalDisk(*)\Disk Transfers/sec'
```

The availability and names of performance counters depend on the Windows installation and locale.

### 🖆 IOPS and Throughput

IOPS represents the number of input/output operations completed per second.

Throughput represents the amount of data transferred per unit of time.

For example:

* A database with many small random reads may require high IOPS.
* Large sequential file transfers may require high throughput.
* A backup workload may require sustained throughput.
* A transactional database may require low latency and predictable IOPS.

Increasing disk capacity does not necessarily increase IOPS or throughput. Verify the storage service's performance limits and configuration.

### 🖆 Performance Troubleshooting Workflow

```mermaid
flowchart TD
    ALERT[Storage Performance Alert]
    METRICS[Collect Latency IOPS and Throughput]
    DEVICE[Inspect Guest Disk Metrics]
    WORKLOAD[Identify Workload Pattern]
    LIMIT[Check Storage Performance Limits]
    CONFIG[Review Storage Configuration]
    OPTIMIZE[Optimize Workload or Resize]
    VERIFY[Validate Performance]

    ALERT --> METRICS
    METRICS --> DEVICE
    DEVICE --> WORKLOAD
    WORKLOAD --> LIMIT
    LIMIT --> CONFIG
    CONFIG --> OPTIMIZE
    OPTIMIZE --> VERIFY
```

# 🗁 Object Storage Troubleshooting

### 🖆 Object Storage Access Problems

Object storage services expose data through APIs, SDKs, command-line tools, or web interfaces.

Access failures commonly result from:

* Incorrect credentials.
* Missing IAM permissions.
* Bucket or container policies.
* Incorrect object key.
* Public access restrictions.
* Encryption key permissions.
* Network restrictions.
* Expired temporary credentials.

### 🖆 Common Object Storage Errors

| Error | Possible Cause |
|---|---|
| AccessDenied | Missing permission or explicit denial |
| NoSuchBucket | Incorrect bucket name or region |
| NoSuchKey | Incorrect object key |
| InvalidAccessKeyId | Invalid access key |
| SignatureDoesNotMatch | Incorrect signing configuration |
| RequestTimeout | Network or service timeout |
| SlowDown | Request throttling |
| PreconditionFailed | Conditional request failure |

The exact error names and meanings depend on the provider.

### 🖆 AWS S3 Diagnostics

List buckets:

```bash
aws s3 ls
```

List bucket objects:

```bash
aws s3 ls s3://my-bucket/
```

Check bucket location:

```bash
aws s3api get-bucket-location \
  --bucket my-bucket
```

Inspect bucket policy:

```bash
aws s3api get-bucket-policy \
  --bucket my-bucket
```

Check object metadata:

```bash
aws s3api head-object \
  --bucket my-bucket \
  --key documents/report.pdf
```

### 🖆 Azure Blob Storage Diagnostics

List storage accounts:

```bash
az storage account list \
  --output table
```

List containers:

```bash
az storage container list \
  --account-name mystorageaccount \
  --auth-mode login \
  --output table
```

List blobs:

```bash
az storage blob list \
  --account-name mystorageaccount \
  --container-name documents \
  --auth-mode login \
  --output table
```

### 🖆 Google Cloud Storage Diagnostics

List buckets:

```bash
gcloud storage buckets list
```

List objects:

```bash
gcloud storage ls gs://my-bucket/
```

Inspect bucket metadata:

```bash
gcloud storage buckets describe gs://my-bucket/
```

Inspect object metadata:

```bash
gcloud storage objects describe gs://my-bucket/report.pdf
```

### 🖆 Object Storage Troubleshooting Workflow

```mermaid
flowchart TD
    START[Object Access Fails]
    NAME[Verify Bucket and Object Key]
    REGION[Verify Region or Endpoint]
    AUTH[Check Credentials]
    IAM[Inspect IAM Permissions]
    POLICY[Inspect Bucket Policy]
    ENCRYPTION[Check Encryption Permissions]
    NETWORK[Check Network Connectivity]
    TEST[Retry Object Operation]

    START --> NAME
    NAME --> REGION
    REGION --> AUTH
    AUTH --> IAM
    IAM --> POLICY
    POLICY --> ENCRYPTION
    ENCRYPTION --> NETWORK
    NETWORK --> TEST
```

# 🗁 File Storage Troubleshooting

### 🖆 Shared File Storage Problems

Cloud file storage provides shared filesystem access to multiple compute instances.

Common problems include:

* File share unavailable.
* Mount failures.
* Incorrect permissions.
* Network connectivity problems.
* NFS or SMB service failures.
* DNS resolution errors.
* File locking conflicts.
* Client configuration problems.

### 🖆 NFS Troubleshooting

Inspect NFS mounts:

```bash
findmnt -t nfs,nfs4
```

Check NFS-related services where applicable:

```bash
systemctl status nfs-client.target
```

Test connectivity to the NFS server:

```bash
nc -vz NFS_SERVER_IP 2049
```

Inspect mount configuration:

```bash
cat /etc/fstab
```

Attempt a test mount using the provider's documented export path:

```bash
sudo mount -t nfs4 NFS_SERVER:/export /mnt/shared
```

### 🖆 SMB Troubleshooting

Check SMB connectivity:

```powershell
Test-NetConnection FILE_SERVER -Port 445
```

Inspect SMB mappings:

```powershell
Get-SmbMapping
```

Inspect SMB connections:

```powershell
Get-SmbConnection
```

Common issues include incorrect share paths, authentication failures, network restrictions, and SMB protocol incompatibility.

### 🖆 File Share Architecture

```mermaid
flowchart TD
    VM1[Application VM 1]
    VM2[Application VM 2]
    VM3[Application VM 3]
    NETWORK[Private Network]
    FILE[Managed File Storage]
    DATA[(Shared Files)]

    VM1 --> NETWORK
    VM2 --> NETWORK
    VM3 --> NETWORK
    NETWORK --> FILE
    FILE --> DATA
```

# 🗁 Snapshot and Backup Problems

### 🖆 Snapshot Creation Failures

Common causes:

* Missing permissions.
* Unsupported disk configuration.
* Resource state restrictions.
* Quota exhaustion.
* Encryption key access problems.
* Provider service errors.
* Snapshot operation conflicts.

Investigation:

1. Verify the source volume.
2. Check its state.
3. Inspect snapshot permissions.
4. Verify encryption key access.
5. Check regional snapshot quotas.
6. Review operation logs.
7. Retry after resolving the underlying problem.

### 🖆 Backup Failures

Backup operations may fail because of:

* Incorrect backup policies.
* Missing permissions.
* Network connectivity.
* Insufficient storage capacity.
* Application write activity.
* Expired credentials.
* Retention configuration errors.
* Backup agent failures.

Inspect backup job status and logs rather than assuming that a scheduled backup completed successfully.

### 🖆 Snapshot vs Backup

| Feature | Snapshot | Backup |
|---|---|---|
| Purpose | Point-in-time storage recovery | Data protection and recovery |
| Scope | Usually a disk or storage resource | Can include multiple resources |
| Consistency | May be crash-consistent | Can be application-consistent |
| Retention | Depends on snapshot policy | Usually policy-driven |
| Recovery | Restore or create a volume | Restore protected resources |
| Portability | Provider-dependent | Depends on backup system |

### 🖆 Backup Recovery Workflow

```mermaid
flowchart TD
    FAILURE[Storage Failure]
    IDENTIFY[Identify Recovery Requirement]
    BACKUP[Locate Valid Backup]
    CHECK[Validate Recovery Point]
    RESTORE[Restore Data or Volume]
    ATTACH[Attach or Mount Restored Storage]
    VERIFY[Verify Data Integrity]
    APPLICATION[Validate Application]
    COMPLETE[Complete Recovery]

    FAILURE --> IDENTIFY
    IDENTIFY --> BACKUP
    BACKUP --> CHECK
    CHECK --> RESTORE
    RESTORE --> ATTACH
    ATTACH --> VERIFY
    VERIFY --> APPLICATION
    APPLICATION --> COMPLETE
```

### 🖆 Recovery Objectives

Understand these two important recovery concepts:

* **Recovery Point Objective (RPO):** Maximum acceptable amount of data loss measured in time.
* **Recovery Time Objective (RTO):** Maximum acceptable time required to restore service.

Backup frequency and recovery procedures should align with business requirements.

# 🗁 Cloud Provider Storage Diagnostics

### 🖆 AWS EBS

Useful diagnostic areas:

* EBS volume state.
* Attachment information.
* Volume type and size.
* Provisioned IOPS.
* Throughput configuration.
* CloudWatch metrics.
* Snapshot history.
* Encryption configuration.
* EBS volume status checks.

Describe volumes:

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0
```

Describe volume status:

```bash
aws ec2 describe-volume-status \
  --volume-ids vol-0123456789abcdef0
```

List snapshots:

```bash
aws ec2 describe-snapshots \
  --owner-ids self
```

### 🖆 Azure Managed Disks

Useful diagnostic areas:

* Disk provisioning state.
* Disk attachment.
* Disk SKU.
* Disk size.
* IOPS and throughput.
* Disk encryption.
* Snapshot configuration.
* Azure Monitor metrics.
* Activity logs.

Show a managed disk:

```bash
az disk show \
  --resource-group my-resource-group \
  --name my-disk
```

List managed disks:

```bash
az disk list \
  --resource-group my-resource-group \
  --output table
```

### 🖆 Google Cloud Persistent Disk

Useful diagnostic areas:

* Disk status.
* Disk type.
* Disk size.
* Attachment configuration.
* IOPS and throughput.
* Snapshot status.
* Encryption.
* Cloud Monitoring metrics.

Describe a disk:

```bash
gcloud compute disks describe my-disk \
  --zone=asia-south1-a
```

List disks:

```bash
gcloud compute disks list
```

List snapshots:

```bash
gcloud compute snapshots list
```

# 🗁 Storage Security and Data Integrity

### 🖆 Storage Access Problems

Storage access failures can involve:

* Incorrect IAM role.
* Missing resource permissions.
* Explicit policy denial.
* Incorrect filesystem ownership.
* Encryption key restrictions.
* Network-level access restrictions.
* Expired credentials.

Check both identity permissions and resource-level policies.

### 🖆 Encryption Problems

Encrypted storage depends on access to the associated encryption key.

Potential causes:

* Disabled encryption key.
* Deleted key.
* Missing key permissions.
* Incorrect key policy.
* Key rotation or configuration problems.
* Cross-account access restrictions.

Investigate encryption configuration and key access before attempting recovery or reattachment.

### 🖆 Data Integrity Investigation

Data integrity issues may involve:

* Filesystem corruption.
* Incomplete writes.
* Application bugs.
* Incorrect synchronization.
* Failed replication.
* Storage device errors.
* Accidental deletion.

Recommended checks:

* Verify file size.
* Compare checksums.
* Inspect application logs.
* Review storage version history.
* Validate backup integrity.
* Check replication status.

Generate a SHA-256 checksum:

```bash
sha256sum report.pdf
```

Verify a known checksum:

```bash
sha256sum -c checksums.txt
```

For PowerShell:

```powershell
Get-FileHash .\report.pdf -Algorithm SHA256
```

# 🗁 Storage Monitoring Best Practices

### 🖆 Capacity Monitoring

Monitor:

* Total capacity.
* Used capacity.
* Free capacity.
* Inode utilization.
* Object count.
* Object storage size.
* File share utilization.
* Snapshot growth.
* Backup storage consumption.

### 🖆 Performance Monitoring

Monitor:

* Read IOPS.
* Write IOPS.
* Read throughput.
* Write throughput.
* Read latency.
* Write latency.
* Queue depth.
* Burst balance, where applicable.
* Storage throttling.

### 🖆 Availability Monitoring

Monitor:

* Volume state.
* Attachment state.
* Filesystem mount status.
* Object API availability.
* File share connectivity.
* Backup job status.
* Snapshot creation status.
* Replication health.

### 🖆 Storage Incident Documentation

| Field | Description |
|---|---|
| Incident ID | Unique incident reference |
| Storage Resource | Volume, bucket, or file share |
| Provider | AWS, Azure, or Google Cloud |
| Region | Resource deployment region |
| Storage Type | Block, object, or file |
| Problem | Description of the issue |
| Detection Time | When the issue was detected |
| Impact | Affected applications or users |
| Root Cause | Identified technical cause |
| Corrective Action | Applied remediation |
| Recovery Time | Time required for restoration |
| Data Integrity | Verification result |
| Prevention | Recommended improvements |

# 🗁 Practical Labs

### 🖆 Lab: Diagnose a Linux Disk Mount Failure

Tasks:

* Deploy a Linux VM.
* Attach an additional cloud disk.
* Inspect available block devices.
* Create a filesystem on a disposable test disk.
* Mount the filesystem.
* Configure persistent mounting.
* Simulate a mount configuration problem.
* Diagnose and correct the issue.

Deliverables:

* Block device information.
* Filesystem configuration.
* Mount configuration.
* Diagnostic commands.
* Recovery evidence.

### 🖆 Lab: Investigate a Full Filesystem

Tasks:

* Create test files.
* Monitor filesystem utilization.
* Identify large directories.
* Inspect inode usage.
* Identify unnecessary test data.
* Remove disposable files.
* Verify recovered capacity.

Deliverables:

* Before-and-after disk usage.
* Large-file investigation.
* Cleanup procedure.
* Verification results.

### 🖆 Lab: Troubleshoot Object Storage Access

Tasks:

* Create a test object storage bucket.
* Upload a test file.
* Configure a restricted identity.
* Attempt an unauthorized operation.
* Inspect the access-denied response.
* Review IAM and bucket policies.
* Correct the permission configuration.
* Verify successful access.

Deliverables:

* Bucket configuration.
* IAM policy.
* Error details.
* Corrective action.
* Access verification.

### 🖆 Lab: Investigate Storage Performance

Tasks:

* Deploy a test VM.
* Attach a cloud block volume.
* Generate a controlled storage workload.
* Monitor IOPS and throughput.
* Observe storage latency.
* Compare workload behavior with configured limits.
* Adjust storage configuration.
* Repeat the performance test.

Deliverables:

* Storage configuration.
* Performance metrics.
* Before-and-after results.
* Optimization recommendations.

### 🖆 Lab: Restore a Volume from a Snapshot

Tasks:

* Create a test volume.
* Store sample data.
* Create a snapshot.
* Modify or remove test data.
* Create a new volume from the snapshot.
* Attach and mount the restored volume.
* Verify recovered files.
* Compare checksums.

Deliverables:

* Snapshot details.
* Restore procedure.
* Data integrity verification.
* Recovery duration.
* Lessons learned.

# 🗁 Knowledge Check

### 🖆 Questions

1. What are the three main cloud storage models?
2. What is the difference between block and object storage?
3. Why might a block volume attachment fail?
4. How can Linux detect newly attached storage devices?
5. Why should stable device identifiers be preferred for persistent mounts?
6. What can cause a filesystem mount failure?
7. How can you validate `/etc/fstab`?
8. What is the difference between disk capacity exhaustion and inode exhaustion?
9. Why might a filesystem still show its old capacity after volume expansion?
10. What is the difference between IOPS and throughput?
11. Which Linux command can help investigate storage latency?
12. What can cause object storage access-denied errors?
13. Why should bucket policies and IAM permissions both be inspected?
14. What is the role of NFS and SMB?
15. What can cause a file share to become unavailable?
16. What is the difference between a snapshot and a backup?
17. What are RPO and RTO?
18. Why can encrypted storage fail to attach or restore?
19. How can checksums help verify data integrity?
20. Why should recovery procedures be tested regularly?

### 🖆 Practical Assignment

Create a cloud storage troubleshooting runbook for an organization using block storage, object storage, and shared file storage.

Include:

* Storage inventory.
* Block volume attachment diagnostics.
* Filesystem mount investigation.
* Disk capacity investigation.
* Storage performance monitoring.
* Object storage access troubleshooting.
* File share connectivity checks.
* Snapshot and backup investigation.
* Encryption and permission checks.
* Data integrity verification.
* Storage recovery procedures.
* Incident documentation.

For each scenario, document:

* Symptoms.
* Diagnostic commands.
* Evidence collected.
* Root cause.
* Corrective action.
* Recovery verification.
* Preventive measures.

# 🗁 Summary

Cloud storage troubleshooting requires examining storage resources, operating systems, filesystems, permissions, network connectivity, performance limits, and recovery configuration.

Block storage problems often involve attachment, filesystem, capacity, and performance issues. Object storage problems commonly involve API access, IAM permissions, policies, and encryption. File storage problems frequently involve mounts, network connectivity, and filesystem permissions.

Use provider diagnostics alongside operating system tools. Preserve data before repair operations, validate backups through restoration tests, and verify data integrity after recovery.
