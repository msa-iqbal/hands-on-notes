# Block Storage Volumes

A block storage volume is a logical storage device that provides block-level storage capacity to a computer system.

In cloud computing, volumes are commonly attached to virtual machines and exposed to the operating system as virtual disks.

The operating system can use these devices to create partitions, filesystems, and mount points. Applications then access the storage through normal filesystem operations or, in specialized environments, through raw block devices.

Common volume use cases include:

* Operating system storage.
* Application data.
* Database files.
* Database transaction logs.
* Container persistent storage.
* Enterprise application storage.
* Temporary processing data.

Separating workloads across volumes can improve performance management, simplify backup operations, and support independent capacity planning.

# 🗁 What Is a Volume?

A volume is a logical storage unit with a defined capacity and configuration.

The cloud provider manages the underlying storage infrastructure and exposes the volume to supported compute resources.

Example:

```text
Virtual Machine: application-server

Attached Volumes:
    |
    ├── Root Volume
    │     └── Operating System
    │
    ├── Application Volume
    │     └── Application Files
    │
    └── Database Volume
          └── Database Data
```

A cloud volume is not necessarily equivalent to a physical disk. It may be implemented using distributed storage infrastructure and presented as a virtual block device.

The application generally does not need to know how the provider physically stores the data.

# 🗁 Volume Architecture

A typical cloud block storage architecture contains the following components:

* **Volume:** The logical storage resource.
* **Attachment:** The connection between a volume and a compute instance.
* **Block device:** The device exposed to the operating system.
* **Partition:** A logical division of a device, when required.
* **Filesystem:** The structure used to organize files and directories.
* **Mount point:** The directory through which a filesystem is accessed.

```mermaid
flowchart TD
    A[Cloud Storage Service] --> B[Block Storage Volume]
    B --> C[Volume Attachment]
    C --> D[Virtual Machine]
    D --> E[Operating System]
    E --> F[Block Device]
    F --> G[Partition]
    G --> H[Filesystem]
    H --> I[Mount Point]
    I --> J[Application]
```

A filesystem can also be created directly on an entire block device without creating a separate partition.

The appropriate layout depends on operating-system conventions and workload requirements.

# 🗁 Volume Types

Cloud providers offer different volume types to support different performance and cost requirements.

### 🖆 General-Purpose SSD

General-purpose SSD volumes provide a balance between performance, capacity, and cost.

Typical use cases:

* Application servers.
* Development environments.
* Web applications.
* Small and medium databases.
* General-purpose virtual machine disks.

### 🖆 Provisioned IOPS SSD

Provisioned IOPS volumes are designed for workloads requiring high and predictable storage performance.

Typical use cases:

* Transactional databases.
* Enterprise applications.
* High-volume OLTP systems.
* Latency-sensitive workloads.

### 🖆 Throughput-Optimized HDD

Throughput-oriented HDD volumes are designed for workloads that process large amounts of sequential data.

Typical use cases:

* Large data processing jobs.
* Log processing.
* Data warehouses.
* Streaming workloads.

### 🖆 Cold HDD

Cold HDD volumes are designed for less frequently accessed data and workloads with lower performance requirements.

Typical use cases:

* Infrequently accessed data.
* Cost-sensitive storage.
* Large sequential workloads with limited performance requirements.

### 🖆 Specialized High-Performance Volumes

Some cloud providers offer specialized high-performance volumes with configurable IOPS and throughput.

These volumes are intended for demanding database and enterprise workloads.

The available types, performance limits, and configuration options vary by provider and region.

# 🗁 Volume Selection

Selecting a volume type requires understanding the application's storage behavior.

| Workload | Important Characteristics | Storage Direction |
|---|---|---|
| Web application | General-purpose I/O | General-purpose SSD |
| Transactional database | High IOPS and low latency | High-performance SSD |
| Data processing | High sequential throughput | Throughput-oriented storage |
| Development server | Moderate performance | General-purpose storage |
| Historical data processing | Cost-sensitive access | Lower-cost storage |
| Enterprise OLTP | Predictable high performance | Provisioned-performance storage |

Do not select a volume based only on its advertised maximum performance.

Evaluate actual workload requirements, expected concurrency, instance limits, and cost.

# 🗁 Volume Capacity

Volume capacity represents the amount of storage space provisioned for the logical device.

Example configuration:

```text
Volume Configuration:

Capacity: 100 GiB
Volume Type: General-Purpose SSD
Attachment: application-server
Filesystem: ext4
Mount Point: /mnt/application-data
```

Capacity planning should consider:

* Existing data.
* Expected data growth.
* Application logs.
* Database indexes.
* Temporary files.
* Operating-system overhead.
* Filesystem overhead.
* Backup and recovery requirements.
* Operational free-space requirements.

A volume should not be provisioned only according to the application's current data size.

Allow sufficient capacity for growth and operational headroom.

# 🗁 Volume Attachment

Volume attachment connects a block storage volume to a supported compute instance.

A typical attachment workflow:

1. Create a volume.
2. Select the required region and availability zone.
3. Select a compatible virtual machine.
4. Attach the volume.
5. Detect the device inside the operating system.
6. Prepare the filesystem if necessary.
7. Mount the filesystem.
8. Configure persistent mounting when required.

```mermaid
sequenceDiagram
    participant A as Administrator
    participant C as Cloud Platform
    participant V as Virtual Machine
    participant O as Operating System

    A->>C: Create volume
    C-->>A: Return volume ID
    A->>C: Attach volume to VM
    C->>V: Connect virtual disk
    V->>O: Expose block device
    O-->>A: Device detected
    A->>O: Prepare and mount filesystem
```

A volume may be restricted to instances in a compatible availability zone or region.

Check attachment compatibility before creating the volume.

### 🖆 Device Identification

Linux systems expose attached volumes through device paths.

Examples:

```text
/dev/sdb
/dev/sdc
/dev/nvme1n1
```

The actual device name depends on the cloud platform, virtual machine type, and device interface.

Inspect available devices:

```bash
lsblk
```

Display filesystem information:

```bash
sudo blkid
```

For persistent device identification, prefer filesystem UUIDs or other stable identifiers instead of relying on device names that may change after reboot or attachment changes.

# 🗁 Preparing a New Volume

A newly attached volume may not contain a partition table or filesystem.

Before using it, identify the correct device and prepare it according to the intended storage layout.

### 🖆 Inspect the Device

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
```

Example:

```text
NAME     SIZE TYPE FSTYPE MOUNTPOINT
sda       40G disk
├─sda1    39G part ext4   /
└─sda2     1G part swap   [SWAP]
sdb      100G disk
```

In this example, `/dev/sdb` is an additional 100 GiB device.

Verify the device carefully before performing destructive operations.

### 🖆 Create a Partition

For a new volume that requires a partition:

```bash
sudo parted /dev/sdb --script \
  mklabel gpt \
  mkpart primary ext4 1MiB 100%
```

Inspect the result:

```bash
lsblk /dev/sdb
```

The new partition should appear as `/dev/sdb1`.

### 🖆 Create a Filesystem

Create an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Creating a filesystem overwrites existing filesystem structures on the target device or partition.

Do not run this command against a volume containing data that must be preserved.

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /mnt/application-data
```

### 🖆 Mount the Filesystem

```bash
sudo mount /dev/sdb1 /mnt/application-data
```

Verify the mount:

```bash
findmnt /mnt/application-data
```

Check available space:

```bash
df -h /mnt/application-data
```

# 🗁 Persistent Mounting

A manually mounted filesystem may not automatically mount after a system reboot.

Linux systems commonly use `/etc/fstab` to configure persistent mounts.

### 🖆 Find the Filesystem UUID

```bash
sudo blkid /dev/sdb1
```

Example output:

```text
/dev/sdb1: UUID="a1b2c3d4-e5f6-7890" TYPE="ext4"
```

### 🖆 Configure /etc/fstab

Open the configuration file:

```bash
sudo nano /etc/fstab
```

Add an entry using the actual UUID:

```text
UUID=a1b2c3d4-e5f6-7890 /mnt/application-data ext4 defaults,nofail 0 2
```

The fields represent:

* Filesystem identifier.
* Mount point.
* Filesystem type.
* Mount options.
* Filesystem dump setting.
* Filesystem check order.

The `nofail` option allows the system to continue booting if the volume is unavailable. Use it only when that behavior is appropriate for the workload.

### 🖆 Validate the Configuration

Before rebooting, test the configuration:

```bash
sudo mount -a
```

Inspect the result:

```bash
findmnt /mnt/application-data
```

An invalid `/etc/fstab` entry can cause boot or mount problems. Always validate changes before restarting a production server.

# 🗁 Volume Detachment

Detaching a volume disconnects it from a compute instance.

A safe detachment process generally includes:

1. Stop application writes.
2. Flush pending filesystem writes.
3. Unmount the filesystem.
4. Verify that no process is using it.
5. Detach the volume through the cloud control plane.
6. Verify the detached state.

Flush pending writes:

```bash
sudo sync
```

Unmount the filesystem:

```bash
sudo umount /mnt/application-data
```

Check mounted filesystems:

```bash
findmnt
```

Check open files and processes:

```bash
sudo lsof +f -- /mnt/application-data
```

The filesystem should not be actively used when detaching the volume.

Never detach an active filesystem without understanding the consequences. Doing so can cause application errors, filesystem corruption, or data loss.

# 🗁 Volume Resizing

Volume resizing increases the available storage capacity of an existing volume.

Example:

```text
Previous Capacity: 100 GiB
New Capacity:      200 GiB
```

A typical resizing process involves two operations:

1. Increase the cloud volume capacity.
2. Expand the partition and filesystem inside the operating system, when applicable.

```mermaid
flowchart TD
    A[Existing 100 GiB Volume] --> B[Increase Cloud Volume Capacity]
    B --> C[Volume Becomes 200 GiB]
    C --> D[Operating System Detects New Size]
    D --> E[Expand Partition if Required]
    E --> F[Expand Filesystem]
    F --> G[200 GiB Usable Capacity]
```

Increasing cloud volume capacity does not always automatically expand the filesystem.

### 🖆 Check Current Disk Capacity

```bash
lsblk
```

```bash
df -h
```

### 🖆 Expand an ext4 Filesystem

For a filesystem directly on a block device:

```bash
sudo resize2fs /dev/sdb
```

For a filesystem on a partition:

```bash
sudo resize2fs /dev/sdb1
```

The partition must already extend into the newly available space.

### 🖆 Expand an XFS Filesystem

XFS filesystems are expanded while mounted.

```bash
sudo xfs_growfs /mnt/application-data
```

The filesystem must be mounted at the specified path.

### 🖆 Windows Volume Expansion

In Windows environments, use Disk Management or supported PowerShell storage management commands to:

1. Rescan disks.
2. Confirm the new disk capacity.
3. Extend the partition.
4. Expand the supported filesystem.
5. Verify the resulting capacity.

### 🖆 Resizing Considerations

* Verify that the provider supports online expansion.
* Back up important data before changing partitions.
* Confirm that the filesystem supports the operation.
* Understand whether volume shrinking is supported.
* Check whether increased capacity affects billing.
* Verify the final capacity inside the operating system.

Many managed cloud block storage services support volume expansion but do not support shrinking an existing volume directly.

# 🗁 Volume Performance

Volume performance determines how quickly a workload can read and write data.

Important metrics include:

### 🖆 IOPS

IOPS measures the number of input/output operations completed per second.

Example:

```text
Volume IOPS: 12,000
```

High IOPS is important for workloads that perform frequent small operations.

### 🖆 Throughput

Throughput measures the amount of data transferred per second.

Example:

```text
Volume Throughput: 300 MB/s
```

High throughput is important for large sequential reads and writes.

### 🖆 Latency

Latency measures the time required to complete a storage operation.

Example:

```text
Average Read Latency: 2 ms
```

Low latency is important for transactional workloads.

### 🖆 Queue Depth

Queue depth represents the number of outstanding storage operations waiting to be processed or completed.

A workload with a high queue depth may be generating more I/O than the storage system can currently handle.

### 🖆 Burst Performance

Some volume types support burst performance above their baseline limits.

Burst behavior may depend on accumulated credits, volume capacity, or provider-specific performance models.

Do not assume that maximum burst performance is continuously available.

# 🗁 Volume Performance Limits

Volume performance can be limited by:

* Volume type.
* Provisioned IOPS.
* Provisioned throughput.
* Volume capacity.
* Virtual machine storage limits.
* Network bandwidth.
* Concurrent workloads.
* Provider-specific quotas.
* Operating-system and filesystem behavior.

The effective performance is determined by the complete storage path, not only the volume specification.

For example, a volume configured for high IOPS may not achieve its maximum performance when attached to a virtual machine with a lower aggregate storage limit.

# 🗁 Volume Performance Monitoring

Monitoring helps identify storage bottlenecks before they affect application availability.

Important metrics include:

| Metric | Purpose |
|---|---|
| Read IOPS | Measures read operation activity |
| Write IOPS | Measures write operation activity |
| Read throughput | Measures read data transfer |
| Write throughput | Measures write data transfer |
| Read latency | Measures read completion time |
| Write latency | Measures write completion time |
| Queue depth | Measures outstanding operations |
| Burst balance | Tracks remaining burst capacity where applicable |
| Volume utilization | Tracks capacity consumption |

### 🖆 Linux iostat

Install the required package if necessary:

```bash
sudo apt update
sudo apt install sysstat
```

Monitor devices:

```bash
iostat -xz 1
```

Important fields include:

* `r/s`: Read operations per second.
* `w/s`: Write operations per second.
* `rMB/s`: Read throughput.
* `wMB/s`: Write throughput.
* `await`: Average I/O completion time.
* `%util`: Device utilization indicator.

Interpret these metrics according to the device type and operating-system implementation.

### 🖆 Linux lsblk

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
```

This displays block devices, capacity, filesystem information, and mount points.

### 🖆 Linux df

```bash
df -h
```

This displays filesystem capacity and usage.

### 🖆 Cloud Monitoring

Cloud providers expose storage metrics through their monitoring platforms.

Examples:

* Amazon CloudWatch for Amazon EBS.
* Google Cloud Monitoring for Persistent Disk and Hyperdisk.
* Azure Monitor for Azure Managed Disks.

Monitor both infrastructure-level storage metrics and application-level performance.

A volume can show normal utilization while an application still experiences poor performance due to inefficient queries, excessive random I/O, or filesystem contention.

# 🗁 Multiple Volumes

A virtual machine can use multiple volumes for different workloads.

Example:

```text
application-server
    |
    ├── Root Volume
    │     └── Operating System
    │
    ├── Application Volume
    │     └── Application Files
    │
    ├── Log Volume
    │     └── Application Logs
    │
    └── Database Volume
          └── Database Files
```

Benefits include:

* Independent capacity management.
* Workload isolation.
* Separate backup policies.
* Easier storage replacement.
* Different performance configurations.
* More controlled operational maintenance.

However, separate volumes do not automatically guarantee performance isolation.

The volumes may still share underlying instance bandwidth, provider infrastructure, or other resource limits.

# 🗁 Multi-Attach Volumes

Some cloud storage services support attaching a volume to multiple compute instances simultaneously.

This capability is commonly called multi-attach.

Potential use cases:

* Clustered applications.
* Shared block storage for supported cluster filesystems.
* Certain high-availability configurations.

Multi-attach requires careful coordination.

A traditional filesystem such as ext4 should not be mounted read-write independently by multiple machines unless the architecture explicitly supports that arrangement.

Concurrent access requires a cluster-aware filesystem, application-level coordination, or another supported mechanism.

```mermaid
flowchart TD
    A[Shared Block Volume] --> B[Compute Instance A]
    A --> C[Compute Instance B]
    A --> D[Compute Instance C]

    B --> E[Cluster Coordination]
    C --> E
    D --> E

    E --> F[Consistent Shared Data Access]
```

Multi-attach does not automatically provide distributed locking, filesystem consistency, or application-level conflict resolution.

Verify the provider's supported operating systems, volume types, attachment limits, and cluster requirements.

# 🗁 Cloud Provider Implementations

Cloud providers expose block storage through different products and management interfaces.

### 🖆 Amazon Web Services

Amazon Elastic Block Store provides block-level storage volumes for Amazon EC2 instances.

Common EBS volume families include:

* General-purpose SSD: `gp3`, `gp2`.
* Provisioned IOPS SSD: `io2`, `io1`.
* Throughput-oriented HDD: `st1`.
* Cold HDD: `sc1`.

Example AWS CLI command:

```bash
aws ec2 create-volume \
  --availability-zone us-east-1a \
  --size 100 \
  --volume-type gp3
```

Attach a volume:

```bash
aws ec2 attach-volume \
  --volume-id vol-0123456789abcdef0 \
  --instance-id i-0123456789abcdef0 \
  --device /dev/sdf
```

Inspect volumes:

```bash
aws ec2 describe-volumes
```

The operating system may expose the attached EBS volume using a device name different from the requested attachment name, depending on the instance type and device interface.

Official documentation:

<https://docs.aws.amazon.com/ebs/>

### 🖆 Microsoft Azure

Azure Managed Disks provide managed block storage for Azure virtual machines.

Common disk categories include:

* Standard HDD.
* Standard SSD.
* Premium SSD.
* Premium SSD v2.
* Ultra Disk.

Create a managed disk:

```bash
az disk create \
  --resource-group my-resource-group \
  --name application-disk \
  --size-gb 100 \
  --sku Premium_LRS
```

Attach a managed disk to a virtual machine:

```bash
az vm disk attach \
  --resource-group my-resource-group \
  --vm-name application-server \
  --name application-disk
```

List managed disks:

```bash
az disk list \
  --resource-group my-resource-group \
  --output table
```

Available disk SKUs and performance characteristics depend on region, VM compatibility, and configuration.

Official documentation:

<https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview>

### 🖆 Google Cloud Platform

Google Cloud provides Persistent Disk and Hyperdisk storage for supported compute workloads.

Common options include:

* Standard Persistent Disk.
* Balanced Persistent Disk.
* SSD Persistent Disk.
* Extreme Persistent Disk.
* Hyperdisk Balanced.
* Hyperdisk Throughput.
* Other workload-specific Hyperdisk types.

Create a Persistent Disk:

```bash
gcloud compute disks create application-disk \
  --size=100GB \
  --type=pd-balanced \
  --zone=us-central1-a
```

Attach it to a virtual machine:

```bash
gcloud compute instances attach-disk application-server \
  --disk=application-disk \
  --zone=us-central1-a
```

List disks:

```bash
gcloud compute disks list
```

The available disk types and performance limits depend on the machine series, region, disk configuration, and attachment model.

Official documentation:

<https://cloud.google.com/compute/docs/disks>

# 🗁 Volume Security

Block storage volumes can contain sensitive application and business data.

Security controls should cover the entire storage lifecycle.

### 🖆 Encryption at Rest

Encryption at rest protects stored data against unauthorized access to the underlying storage media.

Cloud providers commonly support provider-managed encryption and customer-managed encryption keys.

Examples:

* AWS EBS encryption.
* Azure Storage Service Encryption for Managed Disks.
* Google Cloud default encryption and customer-managed encryption keys.

### 🖆 Encryption in Transit

Encryption in transit protects data moving between supported systems.

The exact protection depends on the provider's storage architecture, attachment mechanism, and service configuration.

### 🖆 Access Control

Restrict who can:

* Create volumes.
* Attach volumes.
* Detach volumes.
* Delete volumes.
* Create snapshots.
* Modify encryption settings.
* Change volume configurations.

Use least-privilege IAM permissions.

### 🖆 Secure Deletion

Deleting a volume should be handled according to organizational data retention and security requirements.

Understand provider-specific deletion behavior, snapshot retention, encryption key lifecycle, and recovery options.

### 🖆 Backup and Recovery

Use appropriate backup mechanisms for important data.

Depending on the workload, these may include:

* Volume snapshots.
* Application-consistent backups.
* Database-native backups.
* Replication.
* Cross-region recovery copies.

A snapshot is not automatically a complete application backup.

For databases and other transactional systems, coordinate backup operations with the application to obtain a consistent recovery point.

# 🗁 Volume Snapshots and Cloning

A volume snapshot captures the state of a volume at a particular point in time according to the provider's snapshot semantics.

Snapshots are commonly used for:

* Backup.
* Recovery.
* Creating new volumes.
* Testing.
* Data migration.
* Disaster recovery.

A cloned volume is a separate volume created from an existing volume or snapshot using a provider-supported mechanism.

```mermaid
flowchart TD
    A[Production Volume] --> B[Create Snapshot]
    B --> C[Snapshot Stored]
    C --> D[Create New Volume]
    D --> E[Test Environment]
    D --> F[Recovery Environment]
```

Important considerations:

* Application consistency.
* Snapshot retention.
* Snapshot storage costs.
* Cross-zone or cross-region support.
* Encryption key compatibility.
* Recovery time.
* Restore testing.

Snapshot capabilities and implementation details vary between providers.

# 🗁 Common Volume Problems

### 🖆 Volume Not Detected

Possible causes:

* Attachment operation failed.
* Incorrect availability zone.
* Device rescan required.
* Unsupported instance configuration.
* Operating-system device detection issue.

Useful commands:

```bash
lsblk
```

```bash
sudo dmesg | tail -50
```

### 🖆 Filesystem Not Mounted

Possible causes:

* Incorrect device path.
* Missing filesystem.
* Invalid `/etc/fstab` entry.
* Filesystem errors.
* Missing mount point.

Useful commands:

```bash
lsblk -f
```

```bash
findmnt
```

```bash
sudo mount -a
```

### 🖆 Insufficient Storage Space

Possible causes:

* Volume capacity exhausted.
* Logs growing unexpectedly.
* Temporary files accumulating.
* Database growth.
* Filesystem not expanded after volume resizing.

Useful commands:

```bash
df -h
```

```bash
sudo du -sh /var/log/*
```

### 🖆 Poor Storage Performance

Possible causes:

* Volume performance limits reached.
* Virtual machine storage limits reached.
* High queue depth.
* Excessive random I/O.
* Inefficient application queries.
* Bursting capacity exhausted.
* Filesystem or operating-system bottlenecks.

Useful commands:

```bash
iostat -xz 1
```

```bash
iotop
```

### 🖆 Volume Attachment Failure

Possible causes:

* Unsupported attachment configuration.
* Volume already attached elsewhere.
* Instance or volume state incompatible with the operation.
* IAM permission problems.
* Provider quota restrictions.

Inspect the volume and instance states through the cloud management interface or CLI.

# 🗁 Volume Design Best Practices

* Select volume types according to measured workload requirements.
* Estimate capacity using current usage and future growth.
* Separate critical workloads when independent performance management is required.
* Monitor IOPS, throughput, latency, and capacity.
* Use stable filesystem identifiers for persistent mounting.
* Validate `/etc/fstab` before rebooting.
* Flush and unmount filesystems before detaching volumes.
* Encrypt sensitive storage.
* Apply least-privilege access policies.
* Use snapshots and application-consistent backups appropriately.
* Test restoration procedures.
* Understand availability-zone and regional restrictions.
* Avoid assuming that volume expansion automatically expands the filesystem.
* Review storage costs and performance limits regularly.
* Document volume ownership, purpose, attachment, and retention requirements.

# 🗁 Practical Lab: Attach and Configure a Linux Volume

### 🖆 Lab Objective

Create a filesystem on an additional Linux block device, mount it, configure persistent mounting, and verify its capacity.

### 🖆 Requirements

* A Linux virtual machine.
* An additional empty 10 GiB or larger cloud block storage volume.
* Administrative access through `sudo`.
* A compatible cloud provider account.

### 🖆 Step 1: Create a Cloud Volume

Create a new volume using your cloud provider's management interface or CLI.

Example configuration:

```text
Name: lab-data-volume
Capacity: 10 GiB
Volume Type: General-Purpose SSD
Availability Zone: Same as the VM
Encryption: Enabled
```

### 🖆 Step 2: Attach the Volume

Attach the volume to your Linux virtual machine.

Use the provider's interface or CLI to verify that the attachment operation succeeds.

### 🖆 Step 3: Identify the Device

Run:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
```

Identify the additional empty device.

For this lab, assume the device is `/dev/sdb`.

The actual device name may differ.

### 🖆 Step 4: Create a Partition

```bash
sudo parted /dev/sdb --script \
  mklabel gpt \
  mkpart primary ext4 1MiB 100%
```

Verify:

```bash
lsblk /dev/sdb
```

### 🖆 Step 5: Create a Filesystem

```bash
sudo mkfs.ext4 /dev/sdb1
```

### 🖆 Step 6: Create a Mount Point

```bash
sudo mkdir -p /mnt/lab-data
```

### 🖆 Step 7: Mount the Volume

```bash
sudo mount /dev/sdb1 /mnt/lab-data
```

Verify:

```bash
findmnt /mnt/lab-data
```

```bash
df -h /mnt/lab-data
```

### 🖆 Step 8: Test File Operations

Create a test file:

```bash
sudo touch /mnt/lab-data/test-file.txt
```

Write some content:

```bash
echo "Cloud block storage lab" | \
  sudo tee /mnt/lab-data/test-file.txt
```

Read the file:

```bash
cat /mnt/lab-data/test-file.txt
```

### 🖆 Step 9: Configure Persistent Mounting

Find the UUID:

```bash
sudo blkid /dev/sdb1
```

Add an `/etc/fstab` entry using the actual UUID:

```text
UUID=YOUR-FILESYSTEM-UUID /mnt/lab-data ext4 defaults,nofail 0 2
```

Validate:

```bash
sudo mount -a
```

### 🖆 Step 10: Verify the Configuration

```bash
lsblk -f
```

```bash
findmnt /mnt/lab-data
```

```bash
df -h
```

The volume should be mounted and available through `/mnt/lab-data`.

### 🖆 Step 11: Clean Up

If the lab volume is no longer required:

1. Remove its entry from `/etc/fstab`.
2. Stop processes using the filesystem.
3. Flush pending writes.
4. Unmount the filesystem.
5. Detach the volume.
6. Delete the cloud volume if it is no longer needed.

Commands:

```bash
sudo sync
sudo umount /mnt/lab-data
```

Perform cloud-side detachment and deletion only after confirming that the volume is no longer required.

# 🗁 Knowledge Check

1. What is a block storage volume?
2. How does a cloud volume become available to a virtual machine?
3. What is the difference between a block device, partition, filesystem, and mount point?
4. Why is a filesystem UUID useful in `/etc/fstab`?
5. What is the difference between IOPS and throughput?
6. Why might a high-performance volume fail to achieve its advertised maximum performance?
7. What steps are required after increasing a volume's capacity?
8. Why should an active filesystem be unmounted before detaching its volume?
9. What is multi-attach, and why does it require coordination?
10. Why should database backups account for application consistency?

# 🗁 Summary

Cloud block storage volumes provide virtual disks for compute instances and applications.

Important concepts include:

* Volume types and capacity planning.
* Volume attachment and detachment.
* Device identification and filesystem preparation.
* Persistent mounting.
* Volume resizing.
* IOPS, throughput, latency, and queue depth.
* Performance monitoring.
* Multi-volume and multi-attach architectures.
* Cloud provider implementations.
* Encryption, access control, snapshots, and recovery.

Understanding volume management is essential for operating reliable cloud applications, databases, and enterprise workloads.
