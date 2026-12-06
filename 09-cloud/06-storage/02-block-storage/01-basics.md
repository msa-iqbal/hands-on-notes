# Block Storage Fundamentals

Block storage is a storage architecture that divides data into fixed-sized units called **blocks**. Each block has an address, allowing a storage system to access and manage individual blocks independently.

Unlike object storage, which stores data as objects with metadata and unique keys, block storage presents storage capacity as a collection of addressable blocks.

Operating systems commonly use block storage devices to create filesystems, install applications, store databases, and maintain virtual machine disks.

In cloud computing, block storage is commonly provided as virtual disks or volumes that can be attached to virtual machines.

Examples include:

* Amazon Elastic Block Store (EBS).
* Google Persistent Disk.
* Google Hyperdisk.
* Azure Managed Disks.
* Cloud-based SAN storage.

# 🗁 What Is a Block?

A block is a fixed-sized unit of data managed by a block storage system.

When an application writes data, the operating system and storage stack translate the operation into block-level reads and writes.

For example, a storage device may expose blocks of 512 bytes or 4 KiB, depending on its configuration and implementation.

```mermaid
flowchart TD
    A[Application Data] --> B[Operating System]
    B --> C[Filesystem]
    C --> D[Block Device]
    D --> E[Block 0]
    D --> F[Block 1]
    D --> G[Block 2]
    D --> H[Block N]
```

Each block can be addressed independently through the storage interface.

The application usually does not need to know which physical storage device contains a particular block.

# 🗁 How Block Storage Works

Block storage exposes a logical storage device to a server or virtual machine.

The operating system detects the device and can initialize it with a partition table and filesystem.

A typical workflow is:

1. Create a block storage volume.
2. Attach the volume to a virtual machine.
3. Detect the device inside the operating system.
4. Create a partition if required.
5. Create a filesystem.
6. Mount the filesystem.
7. Read and write files through normal filesystem operations.

```mermaid
flowchart TD
    A[Cloud Block Storage] --> B[Virtual Disk or Volume]
    B --> C[Attach to Virtual Machine]
    C --> D[Operating System]
    D --> E[Partition Table]
    E --> F[Filesystem]
    F --> G[Directories and Files]
    G --> H[Applications]
```

The storage service manages the underlying storage infrastructure, while the operating system manages the filesystem and its organization.

# 🗁 Block Storage Architecture

A cloud block storage architecture typically contains several layers.

### 🖆 Application Layer

Applications access data through files, databases, and other operating-system interfaces.

Examples:

* PostgreSQL.
* MySQL.
* Application logs.
* Configuration files.
* Operating-system files.

### 🖆 Filesystem Layer

The filesystem organizes blocks into files and directories.

Common filesystems include:

* ext4.
* XFS.
* NTFS.
* ReFS.

Filesystem availability and suitability depend on the operating system and workload.

### 🖆 Block Device Layer

The operating system communicates with a logical block device.

The device exposes operations such as:

* Read blocks.
* Write blocks.
* Flush pending writes.
* Query device properties.

### 🖆 Cloud Storage Layer

The cloud provider manages the underlying storage infrastructure.

Depending on the service, this can include:

* Distributed storage systems.
* Replication.
* Redundancy.
* Snapshots.
* Encryption.
* Performance provisioning.

```mermaid
flowchart TD
    A[Application] --> B[Operating System]
    B --> C[Filesystem]
    C --> D[Block Device Interface]
    D --> E[Cloud Storage Volume]
    E --> F[Distributed Storage Infrastructure]
    F --> G[Physical Storage Hardware]
```

# 🗁 Block Storage vs Object Storage

Block storage and object storage solve different storage problems.

| Feature | Block Storage | Object Storage |
|---|---|---|
| Data organization | Fixed-sized addressable blocks | Objects |
| Access model | Block device operations | API-based object operations |
| Filesystem | Can host a filesystem | Does not normally expose a conventional block device |
| Typical usage | VM disks and databases | Images, videos, backups, documents |
| Modification | Individual blocks can be updated | Object operations depend on provider capabilities |
| Metadata | Device and filesystem metadata | Object metadata |
| Scaling | Volume resizing and attachment | Large-scale object namespace |
| Access | Attached servers and storage clients | Authenticated API requests |

### 🖆 Block Storage Example

A virtual machine uses a block volume as its operating-system disk.

```text
Virtual Machine
    |
    └── Block Volume
          |
          └── Filesystem
                |
                ├── /etc
                ├── /var
                ├── /home
                └── /opt
```

### 🖆 Object Storage Example

An application stores uploaded images as objects in a bucket.

```text
Object Storage Bucket
    |
    ├── images/profile-001.jpg
    ├── images/product-001.png
    └── documents/report.pdf
```

Block storage is generally appropriate when software expects a disk-like device. Object storage is generally appropriate when applications manage data through object APIs.

# 🗁 Block Storage vs File Storage

Block storage and file storage also differ in how clients access data.

| Feature | Block Storage | File Storage |
|---|---|---|
| Access interface | Block device | Filesystem protocol |
| Organization | Addressable blocks | Files and directories |
| Filesystem management | Usually performed by attached OS | Managed by file storage service or filesystem |
| Sharing | Depends on attachment and multi-writer support | Designed for shared file access |
| Protocols | Block device interfaces | NFS, SMB |
| Common workloads | Databases and VM disks | Shared directories and file repositories |

A block volume can contain a filesystem, but the block storage service itself does not normally provide a shared directory namespace like a network file system.

# 🗁 Common Block Storage Interfaces

Block storage can be exposed through different interfaces and transport technologies.

### 🖆 SCSI

Small Computer System Interface (SCSI) is a family of standards used for communication between computers and storage devices.

SCSI commands support operations such as:

* Reading blocks.
* Writing blocks.
* Checking device status.
* Managing device information.

Many virtualized and cloud storage environments expose SCSI-compatible devices.

### 🖆 iSCSI

Internet Small Computer Systems Interface transports SCSI commands over IP networks.

It allows servers to access remote block storage over a network.

Typical architecture:

```mermaid
flowchart LR
    A[Application Server] --> B[iSCSI Initiator]
    B --> C[IP Network]
    C --> D[iSCSI Target]
    D --> E[Block Storage Device]
```

Common use cases include:

* Storage area networks.
* Virtualization infrastructure.
* Shared enterprise storage environments.

### 🖆 Fibre Channel

Fibre Channel is a high-speed networking technology commonly used in enterprise storage area networks.

It provides a dedicated fabric for communication between servers and storage systems.

### 🖆 NVMe

Non-Volatile Memory Express (NVMe) is a storage interface and protocol designed for non-volatile memory devices, especially SSDs.

It supports parallel command queues and low-latency communication.

Cloud providers may expose NVMe-based virtual disks or local NVMe storage depending on the instance and storage service.

### 🖆 NVMe over Fabrics

NVMe over Fabrics extends NVMe access across network fabrics.

It allows remote storage systems to expose NVMe interfaces over supported transports.

This is commonly associated with high-performance storage architectures.

# 🗁 Block Storage Performance

Block storage performance is influenced by several characteristics.

### 🖆 IOPS

Input/Output Operations Per Second (IOPS) measures how many read and write operations a storage device can process per second.

Example:

```text
Storage Volume:
  IOPS: 10,000

Meaning:
  The storage system can support a target of 10,000
  input/output operations per second under the
  applicable performance conditions.
```

IOPS is particularly important for workloads that perform many small random operations.

Examples:

* Transactional databases.
* Index-heavy applications.
* Virtual machine operating systems.
* Queue and message storage.

### 🖆 Throughput

Throughput measures how much data can be transferred over time.

It is commonly expressed in MB/s or GB/s.

Example:

```text
Storage Throughput:
  250 MB/s
```

Throughput is important for workloads that process large amounts of sequential data.

Examples:

* Large database scans.
* Video processing.
* Backup operations.
* Data imports and exports.

### 🖆 Latency

Latency measures the time required to complete an I/O operation.

It is commonly expressed in milliseconds or microseconds.

Lower latency is especially important for transactional workloads.

### 🖆 Queue Depth

Queue depth represents the number of outstanding I/O operations waiting for or being processed by a storage device.

Higher queue depth can improve utilization in some workloads, but it does not automatically improve performance.

Applications and operating systems should use queue settings appropriate for the device and workload.

### 🖆 Sequential and Random I/O

Sequential I/O accesses blocks in an ordered pattern.

```text
Block 1 → Block 2 → Block 3 → Block 4
```

Random I/O accesses blocks in a non-sequential pattern.

```text
Block 8 → Block 2 → Block 15 → Block 4
```

Sequential I/O is common in large file transfers and backups.

Random I/O is common in databases and workloads involving many independent reads and writes.

# 🗁 Performance Metrics Comparison

| Metric | Measures | Important For |
|---|---|---|
| IOPS | Number of I/O operations per second | Random workloads |
| Throughput | Amount of data transferred per second | Large sequential transfers |
| Latency | Time taken by an I/O operation | Transactional workloads |
| Queue depth | Outstanding I/O operations | Storage utilization |
| Block size | Amount of data per I/O operation | Workload efficiency |

Performance should be evaluated using the complete workload rather than a single metric.

For example, a database may require low latency and high IOPS, while a backup workload may prioritize throughput.

# 🗁 Cloud Block Storage Services

Major cloud providers offer managed block storage services.

### 🖆 Amazon Elastic Block Store

Amazon Elastic Block Store (EBS) provides persistent block storage volumes for Amazon EC2 instances.

Important characteristics include:

* Persistent volumes.
* Volume attachment to supported EC2 instances.
* Snapshots.
* Encryption.
* Performance provisioning.
* Volume resizing.
* Multiple volume types.

Common EBS volume families include:

| Volume type | General purpose |
|---|---|
| gp3 | General-purpose SSD |
| gp2 | Earlier general-purpose SSD |
| io2 | High-performance provisioned IOPS SSD |
| io1 | Earlier provisioned IOPS SSD |
| st1 | Throughput-oriented HDD |
| sc1 | Lower-cost cold HDD |

Availability and recommended use cases depend on current AWS service specifications.

### 🖆 Google Persistent Disk

Google Persistent Disk provides network-attached block storage for Google Cloud Compute Engine.

Important characteristics include:

* Persistent disks.
* SSD and balanced performance options.
* Regional and zonal configurations.
* Snapshots.
* Encryption.
* Resizing.
* Attachment to supported virtual machines.

Google Cloud also offers Hyperdisk storage options for workloads requiring different performance and scalability characteristics.

### 🖆 Azure Managed Disks

Azure Managed Disks provide managed block storage for Azure virtual machines.

Common disk categories include:

| Disk type | General purpose |
|---|---|
| Standard HDD | Cost-sensitive workloads |
| Standard SSD | General-purpose workloads |
| Premium SSD | Higher-performance workloads |
| Premium SSD v2 | Configurable performance for supported workloads |
| Ultra Disk | High-performance workloads |

Disk availability and performance limits depend on the region, VM size, and selected disk configuration.

# 🗁 Persistent and Ephemeral Block Storage

Cloud environments may provide persistent and temporary storage.

### 🖆 Persistent Storage

Persistent storage is designed to retain data independently of the lifecycle of a particular virtual machine, subject to the storage service's configuration.

Examples:

* Amazon EBS volumes.
* Google Persistent Disk.
* Azure Managed Disks.

Typical use cases:

* Database files.
* Application data.
* Operating-system disks.
* Long-term application storage.

### 🖆 Ephemeral Storage

Ephemeral storage is temporary storage associated with an instance or host.

Its data may be lost when the instance is stopped, terminated, or moved, depending on the service.

Typical use cases:

* Temporary files.
* Caches.
* Scratch data.
* Intermediate processing results.

Do not use ephemeral storage as the only location for critical data.

# 🗁 Block Storage Attachment

A block storage volume must be attached to a supported virtual machine before the operating system can use it.

The attachment process varies between providers.

A typical workflow:

1. Create a volume in a compatible region or availability zone.
2. Select the target virtual machine.
3. Attach the volume.
4. Identify the new device inside the operating system.
5. Partition and format it if necessary.
6. Mount it.
7. Configure persistent mounting if required.

```mermaid
sequenceDiagram
    participant A as Administrator
    participant C as Cloud Control Plane
    participant V as Virtual Machine
    participant O as Operating System

    A->>C: Create storage volume
    C-->>A: Volume created
    A->>C: Attach volume
    C->>V: Connect virtual disk
    V->>O: Detect block device
    O-->>A: Device available
    A->>O: Partition, format and mount
```

# 🗁 Filesystems on Block Storage

Block storage provides raw block capacity. A filesystem is commonly created on top of it to organize files and directories.

Common filesystem types include:

### 🖆 ext4

The fourth extended filesystem is widely used in Linux environments.

Features include:

* Journaling.
* Large filesystem support.
* Extent-based allocation.
* Metadata management.

### 🖆 XFS

XFS is a high-performance journaling filesystem commonly used for large files and enterprise Linux workloads.

It is suitable for many large-scale storage workloads.

### 🖆 NTFS

New Technology File System is widely used by Windows operating systems.

Features include:

* Access control lists.
* Journaling.
* Compression.
* Encryption features.
* Large-volume support.

### 🖆 ReFS

Resilient File System is a Microsoft filesystem designed for supported Windows environments and specific resilience and scalability scenarios.

Filesystem selection should account for operating-system support, workload requirements, backup tools, and operational expertise.

# 🗁 Block Storage and Databases

Databases commonly use block storage because they require predictable disk access and control over their data files.

A database engine can use a filesystem placed on a block storage volume.

Example architecture:

```mermaid
flowchart TD
    A[Application] --> B[Database Server]
    B --> C[Database Engine]
    C --> D[Operating System]
    D --> E[Filesystem]
    E --> F[Block Storage Volume]
    F --> G[Database Data Files]
    F --> H[Transaction Logs]
    F --> I[Temporary Files]
```

Important considerations include:

* IOPS requirements.
* Throughput.
* Latency.
* Filesystem performance.
* Write durability.
* Backup strategy.
* Snapshot consistency.
* Volume capacity.
* Database recovery procedures.

Database performance depends on more than storage performance. CPU, memory, query design, indexing, caching, and database configuration also matter.

# 🗁 Block Storage Snapshots

A snapshot captures a point-in-time representation of a block storage volume according to the provider's snapshot implementation.

Snapshots can support:

* Backup workflows.
* Volume restoration.
* Disaster recovery.
* Test environment creation.
* Data migration.

Many cloud providers use incremental snapshot mechanisms after an initial snapshot.

However, a snapshot is not automatically application-consistent.

For databases, application-aware backup procedures or coordinated filesystem/database flushing may be required.

Snapshot operations are covered in more detail in the upcoming snapshots documentation.

# 🗁 Block Storage Security

Block storage may contain operating-system files, application data, credentials, database records, and confidential information.

Security should be applied at multiple levels.

### 🖆 Encryption at Rest

Use supported storage encryption to protect data stored on the volume.

Encryption may use provider-managed or customer-managed keys.

### 🖆 Access Control

Restrict who can:

* Create volumes.
* Attach volumes.
* Detach volumes.
* Create snapshots.
* Share snapshots.
* Modify encryption settings.
* Delete storage resources.

### 🖆 Network and Instance Security

For network-attached storage, use appropriate network and service-level controls.

Only authorized systems should be able to access storage interfaces.

### 🖆 Secure Decommissioning

When retiring a volume:

1. Confirm that required data has been backed up.
2. Verify that no application still depends on it.
3. Detach it safely.
4. Apply the approved retention or deletion policy.
5. Remove associated snapshots when permitted.
6. Review access and encryption configurations.

Do not assume deleting a virtual machine automatically deletes every associated storage resource.

# 🗁 Block Storage Use Cases

### 🖆 Virtual Machine Operating Systems

Virtual machines commonly use block volumes for operating-system disks.

### 🖆 Relational Databases

Databases use block storage for data files, indexes, logs, and other persistent data.

### 🖆 Enterprise Applications

Applications requiring disk-like access to persistent data can use block volumes.

### 🖆 Transaction Processing

Workloads with frequent random reads and writes can benefit from appropriately provisioned IOPS and low latency.

### 🖆 Data Processing

High-throughput volumes can support workloads that read or write large datasets.

### 🖆 Development and Testing

Developers can create temporary volumes or restore snapshots to test application changes without modifying production storage.

# 🗁 Block Storage Design Considerations

Before selecting a block storage solution, evaluate:

### 🖆 Capacity

Estimate required storage based on:

* Current data size.
* Growth rate.
* Temporary data.
* Logs.
* Indexes.
* Backup requirements.

### 🖆 Performance

Evaluate:

* Expected IOPS.
* Throughput.
* Latency.
* Read/write ratio.
* Block size.
* Queue depth.

### 🖆 Availability

Determine whether the workload requires zonal or regional resilience.

Understand how the provider handles volume replication and failure recovery.

### 🖆 Durability

Review provider durability characteristics, snapshots, backups, and recovery mechanisms.

### 🖆 Cost

Consider:

* Provisioned capacity.
* Performance configuration.
* Snapshot storage.
* Backup storage.
* Data transfer.
* Additional provisioned IOPS or throughput.

### 🖆 Compatibility

Check compatibility between:

* Virtual machine type.
* Operating system.
* Volume type.
* Availability zone.
* Attachment limits.
* Multi-attach capabilities.
* Filesystem.

# 🗁 Common Mistakes

### 🖆 Treating Block Storage as a Complete Filesystem

A newly created block volume may need partitioning, formatting, and mounting before applications can use it as a filesystem.

### 🖆 Formatting the Wrong Device

Formatting a device can destroy existing data.

Always identify the intended device using operating-system tools before formatting.

### 🖆 Ignoring Availability Zone Constraints

Some block volumes can only attach to instances in compatible zones.

Verify placement requirements before creating or attaching a volume.

### 🖆 Using Ephemeral Storage for Critical Data

Temporary instance storage may disappear during instance termination or other lifecycle events.

Store important data on persistent storage or another appropriate durable service.

### 🖆 Ignoring IOPS and Throughput

A large volume does not necessarily provide the performance required by a database.

Select storage based on workload measurements and service limits.

### 🖆 Assuming Snapshots Are Always Application-Consistent

A crash-consistent snapshot may not provide the same guarantees as an application-aware database backup.

Coordinate snapshot procedures with the workload.

### 🖆 Forgetting to Mount Volumes Persistently

A manually mounted volume may not automatically mount after a system restart.

Configure persistent mounts using stable device identifiers such as filesystem UUIDs where appropriate.

### 🖆 Deleting Only the Virtual Machine

Detached or independently managed volumes and snapshots may remain and continue generating charges.

Review storage resources during decommissioning.

# 🗁 Best Practices

* Select storage based on measured workload requirements.
* Use persistent volumes for important data.
* Choose an appropriate filesystem.
* Monitor IOPS, throughput, latency, and capacity.
* Encrypt volumes and snapshots.
* Apply least-privilege IAM permissions.
* Use stable identifiers for persistent mounts.
* Back up critical data independently.
* Test volume restoration procedures.
* Coordinate database snapshots with application consistency requirements.
* Review attachment and availability-zone constraints.
* Monitor unused volumes and snapshots.
* Document volume ownership and retention policies.
* Evaluate total storage cost, not only capacity cost.

# 🗁 Practical Lab: Create and Mount a Linux Block Device

This lab demonstrates preparing and mounting an additional block device on a Linux virtual machine.

The commands assume that a new, empty block device has already been attached to a test VM.

**Important:** Device names differ between systems. The example `/dev/sdb` must be replaced with the verified device name. Never run partitioning or formatting commands against a device containing data you need.

### 🖆 Inspect Available Block Devices

```bash
lsblk
```

Display filesystem information:

```bash
sudo blkid
```

Check mounted filesystems:

```bash
df -h
```

Identify the newly attached, empty device before continuing.

### 🖆 Create a Partition

For a verified empty test disk:

```bash
sudo fdisk /dev/sdb
```

Inside the interactive utility:

```text
n
p
1
Enter
Enter
w
```

This creates a new primary partition using the available space.

Verify:

```bash
lsblk
```

The new partition may appear as `/dev/sdb1`.

### 🖆 Create an ext4 Filesystem

Only format the newly created test partition:

```bash
sudo mkfs.ext4 /dev/sdb1
```

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /mnt/data
```

### 🖆 Mount the Filesystem

```bash
sudo mount /dev/sdb1 /mnt/data
```

Verify:

```bash
df -h /mnt/data
```

### 🖆 Create a Test File

```bash
echo "Block storage lab" | sudo tee /mnt/data/example.txt
```

Read the file:

```bash
cat /mnt/data/example.txt
```

### 🖆 Configure Persistent Mounting

Retrieve the filesystem UUID:

```bash
sudo blkid /dev/sdb1
```

Example output:

```text
/dev/sdb1: UUID="example-uuid" TYPE="ext4"
```

Back up the filesystem table:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

Add an entry to `/etc/fstab` using the actual UUID:

```text
UUID=example-uuid /mnt/data ext4 defaults,nofail 0 2
```

Validate the configuration:

```bash
sudo mount -a
```

Inspect the mounted filesystem:

```bash
findmnt /mnt/data
```

Use the `nofail` option only when it matches the intended boot behavior. For production systems, also consider device availability, filesystem checks, and systemd mount dependencies.

### 🖆 Clean Up

For a disposable test environment:

1. Unmount the filesystem.
2. Remove the test mount configuration.
3. Detach the volume through the cloud provider.
4. Delete the volume only when it is no longer required.

Unmount:

```bash
sudo umount /mnt/data
```

Remove the corresponding `/etc/fstab` entry after confirming the correct line.

# 🗁 Knowledge Check

1. What is block storage?
2. What is a block?
3. How does block storage differ from object storage?
4. What is the difference between block storage and file storage?
5. What are SCSI and iSCSI?
6. What is NVMe?
7. What does IOPS measure?
8. How does throughput differ from IOPS?
9. Why is latency important for databases?
10. What is the difference between persistent and ephemeral storage?
11. Why does a block volume commonly need a filesystem?
12. What is the purpose of a block storage snapshot?
13. Why should database snapshots consider application consistency?
14. Why should a volume's device name be verified before formatting?
15. What should be checked before deleting a cloud storage volume?

# 🗁 Summary

Block storage provides addressable blocks that operating systems use as virtual disks or storage devices.

It is widely used for virtual machine disks, relational databases, enterprise applications, and workloads requiring low-latency storage access.

Understanding block storage architecture, filesystems, attachment, performance metrics, security, and snapshots helps developers and infrastructure engineers select and operate reliable cloud storage solutions.

# 🗁 Official Documentation

* [Amazon EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
* [Amazon EBS Volume Types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
* [Google Cloud Persistent Disk](https://cloud.google.com/compute/docs/disks)
* [Google Cloud Hyperdisk](https://cloud.google.com/compute/docs/disks/hyperdisks)
* [Azure Managed Disks](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview)
* [Linux Block Devices](https://www.kernel.org/doc/html/latest/block/index.html)
