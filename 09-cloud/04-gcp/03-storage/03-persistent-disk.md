# Google Cloud Persistent Disk

Google Cloud Persistent Disk is a durable block storage service used by Compute Engine virtual machines and other supported Google Cloud workloads.

It provides network-attached block storage that can be formatted with a file system and used like a traditional disk.

Persistent Disk is designed to provide durable storage independently of the lifecycle of an individual virtual machine. This allows applications to retain their data when a VM is stopped, restarted, or replaced, subject to disk configuration and deletion policies.

Persistent Disk is commonly used for operating system boot volumes, application data, databases, and workloads requiring block-level storage.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Persistent Disk.
* Explain block storage architecture.
* Understand boot disks and data disks.
* Identify Persistent Disk types.
* Create and attach disks to Compute Engine VMs.
* Format and mount disks on Linux.
* Understand snapshots and disk resizing.
* Configure disk performance.
* Understand encryption and access control.
* Apply backup and storage management practices.

# 🗁 What Is Persistent Disk?

Persistent Disk is a network-attached block storage service for Google Cloud Compute Engine.

A block device exposes storage as a sequence of addressable blocks. The operating system can create a file system on the device and store files in it.

For example, a Linux VM might use:

* A boot disk for the operating system.
* A data disk for application files.
* Another disk for database storage.

```text
Google Cloud Project
│
└── Compute Engine
    │
    └── Virtual Machine
        │
        ├── Boot Disk
        │   ├── Linux Operating System
        │   └── System Files
        │
        ├── Data Disk
        │   ├── Application Files
        │   └── Uploaded Data
        │
        └── Database Disk
            ├── Database Files
            └── Transaction Logs
```

Persistent Disk is managed by Google Cloud infrastructure while the guest operating system manages partitions, file systems, mounting, and application-level storage.

# 🗁 Block Storage Architecture

Block storage exposes storage devices to an operating system as addressable blocks.

The operating system can create a file system on top of the block device.

```mermaid
flowchart TD
    A["Application"]
    A --> B["Guest Operating System"]
    B --> C["File System"]
    C --> D["Block Device"]
    D --> E["Google Cloud Persistent Disk"]
    E --> F["Google Cloud Storage Infrastructure"]
```

The application normally interacts with files through the operating system rather than communicating directly with the underlying storage infrastructure.

# 🗁 Persistent Disk Characteristics

**Durability**

Persistent Disk is designed to retain data independently of the lifecycle of a VM.

**Network-attached storage**

The disk is attached to a Compute Engine instance through Google Cloud infrastructure.

**Independent lifecycle**

A disk can remain available after a VM is stopped or deleted, depending on its configuration and deletion settings.

**Resizable capacity**

Supported disks can be enlarged without recreating the disk.

**Snapshots**

Disk snapshots provide point-in-time backups that can be used to create new disks.

**Encryption**

Persistent Disk data is encrypted at rest by default.

**Performance configuration**

Disk performance depends on disk type, provisioned capacity, machine configuration, and applicable service limits.

# 🗁 Persistent Disk Types

Google Cloud provides multiple block storage options for different workloads.

Common Persistent Disk types include:

| Disk Type | Characteristics | Typical Use |
|---|---|---|
| `pd-standard` | Standard HDD-backed Persistent Disk | Cost-sensitive workloads |
| `pd-balanced` | Balanced performance and cost | General-purpose workloads |
| `pd-ssd` | SSD-backed Persistent Disk | Performance-sensitive workloads |
| `pd-extreme` | High-performance provisioned IOPS | Demanding database workloads |

Google Cloud also provides Hyperdisk families, which offer additional performance and configuration options for supported machine types and regions.

The availability and capabilities of disk types depend on the Compute Engine machine family, zone, region, and workload requirements.

# 🗁 Standard Persistent Disk

Standard Persistent Disk uses HDD-backed storage.

It is designed for workloads where cost efficiency and capacity are more important than high IOPS or low latency.

**Common use cases**

* Development environments.
* Sequential data processing.
* Infrequently accessed application data.
* Cost-sensitive workloads.
* Non-performance-critical storage.

Create a standard disk:

```bash
gcloud compute disks create app-standard-disk \
  --size=100GB \
  --type=pd-standard \
  --zone=asia-south1-a
```

Inspect the disk:

```bash
gcloud compute disks describe app-standard-disk \
  --zone=asia-south1-a
```

# 🗁 Balanced Persistent Disk

Balanced Persistent Disk provides a combination of performance and cost efficiency.

It is suitable for many general-purpose application workloads.

**Common use cases**

* Web applications.
* General-purpose databases.
* Application data.
* Development and testing.
* Business applications.

Create a balanced disk:

```bash
gcloud compute disks create app-balanced-disk \
  --size=100GB \
  --type=pd-balanced \
  --zone=asia-south1-a
```

Balanced Persistent Disk is often a practical default for general-purpose workloads when its performance characteristics meet application requirements.

# 🗁 SSD Persistent Disk

SSD Persistent Disk provides SSD-backed storage for workloads requiring stronger storage performance.

**Common use cases**

* Production databases.
* High-traffic applications.
* Low-latency workloads.
* Transaction-heavy systems.
* Applications with frequent random reads and writes.

Create an SSD disk:

```bash
gcloud compute disks create app-ssd-disk \
  --size=200GB \
  --type=pd-ssd \
  --zone=asia-south1-a
```

The actual performance depends on disk capacity and the attached VM's limits.

# 🗁 Extreme Persistent Disk

Extreme Persistent Disk is designed for demanding workloads that require high provisioned IOPS.

It supports explicit performance provisioning within service limits.

**Common use cases**

* High-performance databases.
* Large transactional workloads.
* Storage-intensive enterprise applications.

Create an extreme disk:

```bash
gcloud compute disks create database-extreme-disk \
  --size=500GB \
  --type=pd-extreme \
  --provisioned-iops=10000 \
  --zone=asia-south1-a
```

The provisioned IOPS value must satisfy the selected disk type's supported limits and the attached VM's requirements.

# 🗁 Persistent Disk vs Hyperdisk

Hyperdisk is Google's newer block storage family, providing additional flexibility for performance and capacity configuration.

| Feature | Persistent Disk | Hyperdisk |
|---|---|---|
| Storage model | Network block storage | Network block storage |
| Performance configuration | Depends on disk type and capacity | More configurable for supported types |
| Typical workloads | General-purpose workloads | Workloads requiring specialized performance |
| Availability | Broad Compute Engine support | Depends on machine type and region |
| Performance tuning | Disk-specific limits | Provisioned performance options for supported types |

Hyperdisk includes multiple offerings, such as Hyperdisk Balanced, Hyperdisk Throughput, and Hyperdisk Extreme.

Choose the storage family according to workload performance requirements and supported VM configurations.

# 🗁 Boot Disk and Data Disk

Compute Engine instances commonly use two categories of disks.

**Boot Disk**

The boot disk contains the operating system used to start the virtual machine.

It typically contains:

* Operating system files.
* Bootloader.
* System configuration.
* Installed software.
* System logs.

**Data Disk**

A data disk provides additional storage for application data.

It can be used for:

* Database files.
* Application uploads.
* Logs.
* Backups.
* Large datasets.

```mermaid
flowchart TD
    A["Compute Engine VM"]
    A --> B["Boot Disk"]
    A --> C["Data Disk"]
    B --> D["Operating System"]
    C --> E["Application Data"]
    C --> F["Database Files"]
    C --> G["Logs and Backups"]
```

Separating operating system and application data can simplify backup, migration, and recovery operations.

# 🗁 Creating a Persistent Disk

Create a disk using Google Cloud CLI:

```bash
gcloud compute disks create application-data \
  --size=100GB \
  --type=pd-balanced \
  --zone=asia-south1-a
```

The command creates a zonal Persistent Disk.

Specify a disk description:

```bash
gcloud compute disks create application-data \
  --description="Application data disk" \
  --size=100GB \
  --type=pd-balanced \
  --zone=asia-south1-a
```

List disks:

```bash
gcloud compute disks list
```

Inspect a disk:

```bash
gcloud compute disks describe application-data \
  --zone=asia-south1-a
```

The disk must be compatible with the VM's location and attachment configuration.

# 🗁 Creating a VM with a Persistent Disk

A VM can be created with a boot disk and additional data disks.

Create a VM:

```bash
gcloud compute instances create application-server \
  --zone=asia-south1-a \
  --machine-type=e2-standard-2 \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB \
  --boot-disk-type=pd-balanced
```

Create a separate data disk:

```bash
gcloud compute disks create application-data \
  --size=100GB \
  --type=pd-balanced \
  --zone=asia-south1-a
```

The data disk can then be attached to the VM.

# 🗁 Attaching a Persistent Disk

Attach an existing disk to a VM:

```bash
gcloud compute instances attach-disk application-server \
  --disk=application-data \
  --zone=asia-south1-a
```

By default, the disk is attached in read-write mode when the attachment configuration permits it.

Attach a disk in read-only mode:

```bash
gcloud compute instances attach-disk application-server \
  --disk=application-data \
  --mode=ro \
  --zone=asia-south1-a
```

Read-only attachment can be useful when multiple instances need read access to supported shared disk configurations.

A normal zonal Persistent Disk should not be assumed to support arbitrary multi-writer attachment. Shared-write access requires a supported disk type and configuration.

# 🗁 Formatting a Disk on Linux

After attaching a new disk, the guest operating system must identify and prepare the device.

Connect to the VM:

```bash
gcloud compute ssh application-server \
  --zone=asia-south1-a
```

List available block devices:

```bash
lsblk
```

Example output:

```text
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda       8:0    0   20G  0 disk
├─sda1    8:1    0 19.9G  0 part /
└─sda15   8:15   0  100M  0 part /boot/efi
sdb       8:16   0  100G  0 disk
```

The newly attached disk may appear as `/dev/sdb`, but device names can vary.

Inspect available devices:

```bash
sudo fdisk -l
```

Before formatting, confirm that the selected device is the intended empty disk. Formatting an existing disk can destroy its data.

Create an ext4 file system:

```bash
sudo mkfs.ext4 /dev/sdb
```

Create a mount directory:

```bash
sudo mkdir -p /mnt/application-data
```

Mount the disk:

```bash
sudo mount /dev/sdb /mnt/application-data
```

Verify the mount:

```bash
df -h
```

Inspect the mounted device:

```bash
lsblk
```

The disk is now available through the specified directory.

# 🗁 Mounting a Disk Permanently

A manually mounted disk may not automatically mount after a reboot.

For persistent mounting, configure `/etc/fstab`.

Get the disk UUID:

```bash
sudo blkid /dev/sdb
```

Example output:

```text
/dev/sdb: UUID="12345678-abcd-1234-abcd-123456789abc" TYPE="ext4"
```

Edit the file:

```bash
sudo nano /etc/fstab
```

Add an entry using the actual UUID:

```text
UUID=12345678-abcd-1234-abcd-123456789abc /mnt/application-data ext4 defaults,nofail 0 2
```

Test the configuration:

```bash
sudo mount -a
```

Verify:

```bash
findmnt /mnt/application-data
```

Using UUIDs is more reliable than depending on device names that may change.

# 🗁 Creating a Partition

A disk can contain multiple partitions.

Inspect the disk:

```bash
sudo fdisk -l /dev/sdb
```

Start the partitioning utility:

```bash
sudo fdisk /dev/sdb
```

Create a partition through the interactive interface.

After creating the partition, inspect the devices:

```bash
lsblk
```

The new partition may appear as:

```text
/dev/sdb1
```

Format the partition:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Create a mount point and mount it:

```bash
sudo mkdir -p /mnt/data

sudo mount /dev/sdb1 /mnt/data
```

For most application workloads, partitioning depends on the operating system and storage layout requirements.

# 🗁 Resizing Persistent Disk

Persistent Disk capacity can be increased without recreating the disk.

For example, increase a 100 GB disk to 200 GB:

```bash
gcloud compute disks resize application-data \
  --size=200GB \
  --zone=asia-south1-a
```

Inspect the updated disk:

```bash
gcloud compute disks describe application-data \
  --zone=asia-south1-a
```

Increasing disk capacity at the cloud level does not always automatically expand the guest operating system's partition and file system.

On Linux, inspect the device:

```bash
lsblk
```

For a simple unpartitioned ext4 file system, after the disk has been enlarged:

```bash
sudo resize2fs /dev/sdb
```

For a partitioned disk, the partition must first be expanded using an appropriate partition management tool before expanding the file system.

For XFS:

```bash
sudo xfs_growfs /mnt/application-data
```

XFS grows through its mounted file system.

Always verify the correct device, partition, and mount point before resizing.

Persistent Disk capacity is generally increased rather than reduced. Plan initial capacity carefully.

# 🗁 Persistent Disk Snapshots

Snapshots provide point-in-time backups of Persistent Disk data.

They are useful for:

* Disaster recovery.
* Disk restoration.
* Application migration.
* Creating development environments.
* Preserving data before maintenance.

Create a snapshot:

```bash
gcloud compute snapshots create application-data-snapshot \
  --source-disk=application-data \
  --source-disk-zone=asia-south1-a
```

List snapshots:

```bash
gcloud compute snapshots list
```

Inspect a snapshot:

```bash
gcloud compute snapshots describe application-data-snapshot
```

Create a new disk from a snapshot:

```bash
gcloud compute disks create application-data-restored \
  --source-snapshot=application-data-snapshot \
  --zone=asia-south1-a
```

Snapshots are generally incremental after the initial snapshot, which can reduce storage consumption.

For application-consistent database backups, coordinate snapshots with the database or application backup process.

# 🗁 Attaching a Disk to Multiple VMs

Persistent Disk supports different sharing configurations depending on disk type and attachment mode.

Some supported disk types can be attached to multiple VMs in read-only mode.

Certain supported configurations provide multi-writer capabilities.

Important considerations:

* Verify the disk type's sharing support.
* Check VM compatibility.
* Understand attachment mode.
* Use a cluster-aware file system where required.
* Coordinate writes across instances.
* Avoid assuming a normal file system supports concurrent multi-host writes safely.

Example read-only attachment:

```bash
gcloud compute instances attach-disk application-server-2 \
  --disk=application-data \
  --mode=ro \
  --zone=asia-south1-a
```

Shared disk access should be designed around the application and file system's concurrency requirements.

# 🗁 Persistent Disk Encryption

Persistent Disk encrypts data at rest by default.

Common encryption approaches include:

**Google-managed encryption keys**

Google manages the encryption keys and encryption operations.

This is the default encryption method.

**Customer-managed encryption keys**

Customer-managed encryption keys are managed through Cloud Key Management Service.

They provide additional control over key rotation, access policies, and key lifecycle.

**Customer-supplied encryption keys**

Customer-supplied encryption keys are available for supported configurations and require the customer to manage key material securely.

Encryption choices should align with compliance and data protection requirements.

# 🗁 Disk Performance

Persistent Disk performance depends on several factors:

* Disk type.
* Provisioned disk capacity.
* Read and write workload.
* IOPS requirements.
* Throughput requirements.
* VM machine type.
* VM storage performance limits.
* Concurrent workloads.

**IOPS**

Input/output operations per second measure how many read and write operations storage can perform.

**Throughput**

Throughput measures how much data can be transferred per second.

**Latency**

Latency measures the time required to complete a storage operation.

Example workload characteristics:

| Workload | Important Performance Metric |
|---|---|
| Transactional database | IOPS and latency |
| Large sequential file processing | Throughput |
| Web application storage | Balanced latency and throughput |
| Backup processing | Throughput and capacity |
| Development VM | Cost and sufficient performance |

A high-performance disk does not automatically guarantee high application performance. The VM's limits and the application workload must also be considered.

# 🗁 Monitoring Persistent Disk

Cloud Monitoring provides metrics for observing disk performance and utilization.

Useful monitoring areas include:

* Read operations.
* Write operations.
* Read bytes.
* Write bytes.
* IOPS.
* Throughput.
* Disk capacity.
* Guest operating system file-system utilization.

Useful Linux commands:

```bash
lsblk
```

```bash
df -h
```

```bash
iostat -xz 1
```

```bash
sudo fdisk -l
```

The `iostat` command is provided by the `sysstat` package on many Linux distributions.

Cloud-level disk metrics and guest operating system metrics provide complementary information.

# 🗁 Detaching a Persistent Disk

A data disk can be detached from a VM when it is no longer required.

First, unmount the file system inside Linux:

```bash
sudo umount /mnt/application-data
```

Check that no processes are using the mount point:

```bash
sudo lsof +f -- /mnt/application-data
```

Detach the disk:

```bash
gcloud compute instances detach-disk application-server \
  --disk=application-data \
  --zone=asia-south1-a
```

The disk remains available as a separate resource unless it is explicitly deleted.

# 🗁 Deleting Persistent Disk

Delete a disk that is no longer needed:

```bash
gcloud compute disks delete application-data \
  --zone=asia-south1-a
```

Delete a snapshot:

```bash
gcloud compute snapshots delete application-data-snapshot
```

Before deleting a disk, confirm that:

* The disk is not needed by an application.
* Important data has been backed up.
* The disk is not attached to a VM.
* No recovery process depends on it.
* Retention requirements have been satisfied.

A disk attached to a VM may also have an auto-delete setting. Review this setting when creating or modifying instances.

# 🗁 Persistent Disk vs Cloud Storage

Persistent Disk and Cloud Storage solve different storage problems.

| Feature | Persistent Disk | Cloud Storage |
|---|---|---|
| Storage model | Block storage | Object storage |
| Main use | VM file systems and application data | Files, media, backups, and datasets |
| Access | Attached to supported compute resources | APIs, CLI, libraries, and URLs |
| File system | Managed by guest operating system | Object-based interface |
| Scaling | Disk capacity and performance configuration | Object storage scales without managing disks |
| Typical workload | Database and VM storage | Media, documents, backups |
| Resource | Disk | Bucket and objects |

Choose Persistent Disk when an application requires block-level storage.

Choose Cloud Storage when an application needs object-based storage accessible through APIs.

# 🗁 Persistent Disk Best Practices

**Separate operating system and application data**

Use separate disks when doing so improves backup, migration, or operational management.

**Choose the correct disk type**

Select storage based on IOPS, throughput, latency, and cost requirements.

**Monitor disk utilization**

Track both provisioned capacity and actual file-system usage.

**Use snapshots**

Create snapshots before significant maintenance and configuration changes.

**Automate backups**

Implement scheduled backups and validate recovery procedures.

**Use persistent mount configurations**

Use UUID-based `/etc/fstab` entries and test them before production deployment.

**Expand capacity carefully**

Plan disk growth and expand the guest file system after cloud-level resizing.

**Protect sensitive data**

Use appropriate IAM controls and encryption configurations.

**Avoid unnecessary disks**

Remove unused disks and snapshots after verifying retention requirements.

**Understand deletion behavior**

Review auto-delete settings to avoid accidental loss of required data.

**Validate recovery**

Periodically restore snapshots to verify that backups are usable.

**Monitor performance limits**

Evaluate both disk-level and VM-level performance constraints.

# 🗁 Practical Lab: Create and Mount a Persistent Disk

In this lab, you will create a Compute Engine VM, attach a data disk, format it, mount it, and verify persistent storage.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Authenticated Google Cloud account.
* Compute Engine API enabled.
* Permissions to create VMs and disks.

**Step 1: Select your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Create a VM**

```bash
gcloud compute instances create storage-lab-vm \
  --zone=asia-south1-a \
  --machine-type=e2-standard-2 \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB
```

**Step 3: Create a data disk**

```bash
gcloud compute disks create storage-lab-disk \
  --zone=asia-south1-a \
  --size=50GB \
  --type=pd-balanced
```

**Step 4: Attach the disk**

```bash
gcloud compute instances attach-disk storage-lab-vm \
  --disk=storage-lab-disk \
  --zone=asia-south1-a
```

**Step 5: Connect to the VM**

```bash
gcloud compute ssh storage-lab-vm \
  --zone=asia-south1-a
```

**Step 6: Identify the new disk**

```bash
lsblk
```

Identify the newly attached, unformatted disk. Do not assume its device name.

**Step 7: Format the disk**

Replace `/dev/sdb` with the verified device:

```bash
sudo mkfs.ext4 /dev/sdb
```

**Step 8: Create a mount directory**

```bash
sudo mkdir -p /mnt/storage-lab
```

**Step 9: Mount the disk**

```bash
sudo mount /dev/sdb /mnt/storage-lab
```

**Step 10: Create a test file**

```bash
echo "Persistent Disk Lab" | \
  sudo tee /mnt/storage-lab/lab.txt
```

**Step 11: Verify the file**

```bash
cat /mnt/storage-lab/lab.txt
```

**Step 12: Inspect disk usage**

```bash
df -h /mnt/storage-lab
```

**Step 13: Configure persistent mounting**

Get the disk UUID:

```bash
sudo blkid /dev/sdb
```

Add the actual UUID to `/etc/fstab`:

```text
UUID=YOUR_DISK_UUID /mnt/storage-lab ext4 defaults,nofail 0 2
```

Test the configuration:

```bash
sudo mount -a
```

**Step 14: Create a snapshot**

Exit the VM session:

```bash
exit
```

Create a snapshot:

```bash
gcloud compute disks snapshot storage-lab-disk \
  --snapshot-names=storage-lab-snapshot \
  --zone=asia-south1-a
```

**Step 15: Verify the snapshot**

```bash
gcloud compute snapshots list
```

**Step 16: Clean up the resources**

Delete the VM:

```bash
gcloud compute instances delete storage-lab-vm \
  --zone=asia-south1-a
```

Delete the disk:

```bash
gcloud compute disks delete storage-lab-disk \
  --zone=asia-south1-a
```

Delete the snapshot:

```bash
gcloud compute snapshots delete storage-lab-snapshot
```

**Expected Result**

You should have:

* Created a Compute Engine VM.
* Created a Persistent Disk.
* Attached the disk to the VM.
* Formatted the disk.
* Mounted the file system.
* Stored and verified a test file.
* Configured persistent mounting.
* Created a disk snapshot.
* Cleaned up the resources.

# 🗁 Troubleshooting Common Persistent Disk Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Disk creation fails | Invalid zone or insufficient quota | Verify location, quota, and permissions |
| Disk attachment fails | Disk and VM are in incompatible locations | Check disk and VM zones |
| Disk not visible in Linux | Device discovery or attachment issue | Inspect `lsblk` and VM configuration |
| Formatting fails | Wrong device or existing file system | Inspect the device before formatting |
| Mount fails | Incorrect file system or mount point | Check `blkid`, `dmesg`, and mount configuration |
| Disk not mounted after reboot | Missing or incorrect `/etc/fstab` entry | Use UUID and test with `mount -a` |
| Disk resize not reflected in Linux | Partition or file system not expanded | Expand the partition and file system |
| Disk performance is low | VM or disk performance limits | Review IOPS, throughput, and machine limits |
| Snapshot creation fails | Permission or disk configuration issue | Review IAM and disk status |
| Disk deletion fails | Disk is still attached | Detach it before deletion |
| Data disappears after VM deletion | Disk auto-delete configuration | Review disk lifecycle and auto-delete settings |
| Application experiences I/O errors | File system, disk, or workload issue | Inspect system logs and storage metrics |

# 🗁 Knowledge Check

1. What is Google Cloud Persistent Disk?
2. What is block storage?
3. What is the difference between a boot disk and a data disk?
4. What are the main Persistent Disk types?
5. What is the difference between Persistent Disk and Hyperdisk?
6. How do you create a Persistent Disk using Google Cloud CLI?
7. How do you attach a disk to a Compute Engine VM?
8. Why must a new disk be formatted before use?
9. How do you mount a disk on Linux?
10. Why should UUIDs be used in `/etc/fstab`?
11. How do you resize a Persistent Disk?
12. What is a disk snapshot?
13. How can a new disk be created from a snapshot?
14. What is the difference between IOPS and throughput?
15. How does Persistent Disk encryption work?
16. What is the difference between Persistent Disk and Cloud Storage?
17. Why should auto-delete settings be reviewed?
18. How can you verify that a disk backup is recoverable?

# 🗁 Official Documentation

* [Compute Engine Disks](https://cloud.google.com/compute/docs/disks)
* [Persistent Disk Overview](https://cloud.google.com/compute/docs/disks/persistent-disks)
* [Disk Types](https://cloud.google.com/compute/docs/disks/performance)
* [Create and Attach Disks](https://cloud.google.com/compute/docs/disks/add-persistent-disk)
* [Format and Mount Disks](https://cloud.google.com/compute/docs/disks/format-mount-disk-linux)
* [Resize Persistent Disks](https://cloud.google.com/compute/docs/disks/resize-persistent-disk)
* [Disk Snapshots](https://cloud.google.com/compute/docs/disks/snapshots)
* [Disk Encryption](https://cloud.google.com/compute/docs/disks/customer-managed-encryption)
* [Hyperdisk Overview](https://cloud.google.com/compute/docs/disks/hyperdisks)
* [Persistent Disk Pricing](https://cloud.google.com/compute/disks-image-pricing)
