# Amazon Elastic Block Store (EBS)

**Amazon Elastic Block Store (Amazon EBS)** is a block storage service designed to provide persistent storage volumes for Amazon EC2 instances.

EBS volumes behave like virtual hard drives that can be attached to EC2 instances. They are commonly used for operating systems, application data, databases, and other workloads that require low-latency block-level storage.

Unlike instance store volumes, EBS volumes persist independently of the lifecycle of an EC2 instance, subject to their configuration and deletion settings.

# 🗁 What Is Amazon EBS?

Amazon EBS provides block-level storage that can be attached to EC2 instances within the same Availability Zone.

A block storage device divides data into fixed-size blocks. The operating system manages the file system and organizes data stored on these blocks.

Common EBS use cases include:

* Operating system disks.
* Application storage.
* Database storage.
* Transaction processing.
* Enterprise applications.
* Development and testing environments.
* Persistent application data.

# 🗁 How EBS Works

An EBS volume is created in a specific Availability Zone and attached to an EC2 instance in that same Availability Zone.

The EC2 operating system detects the attached volume as a block device. You can then format it, create a file system, and mount it.

```mermaid
flowchart TD
    A["AWS Region"] --> B["Availability Zone"]
    B --> C["EBS Volume"]
    C --> D["EC2 Instance"]
    D --> E["Operating System"]
    E --> F["File System"]
    F --> G["Application Data"]
```

An EBS volume can remain available after an EC2 instance is stopped or terminated, depending on its configuration.

# 🗁 EBS Volume Characteristics

Important characteristics include:

* **Persistent storage:** Data can remain available independently of an EC2 instance.
* **Block-level access:** The operating system can read and write individual blocks.
* **Availability Zone scope:** A standard EBS volume is created in one Availability Zone.
* **Scalability:** Volume size, performance, and type can be configured and modified.
* **Snapshots:** Point-in-time backups can be stored in Amazon S3-managed infrastructure.
* **Encryption:** EBS supports encryption at rest and encryption for data moving between an EC2 instance and its attached volume.
* **Integration:** EBS works with EC2, AWS Backup, CloudWatch, and other AWS services.

# 🗁 EBS Volume Types

Amazon EBS provides several volume types optimized for different workloads.

They are broadly categorized into:

* Solid State Drive (SSD) volumes.
* Hard Disk Drive (HDD) volumes.

# 🗁 General Purpose SSD

General Purpose SSD volumes are designed for a wide range of workloads requiring balanced price and performance.

Two commonly available types are:

**gp3**

General Purpose SSD gp3 provides configurable IOPS and throughput independently of volume size within supported limits.

Characteristics:

* General-purpose SSD storage.
* Suitable for many application workloads.
* Configurable performance.
* Predictable baseline performance.
* Often a cost-effective default choice.

Use cases:

* Boot volumes.
* Development environments.
* Small and medium databases.
* Application servers.
* Virtual desktops.

**gp2**

General Purpose SSD gp2 uses a performance model based on volume size and burst credits.

Characteristics:

* SSD-backed storage.
* Baseline performance scales with volume size.
* Uses burst performance for smaller volumes.

Use cases:

* Existing general-purpose workloads.
* Applications already configured around gp2 performance behavior.

For new general-purpose deployments, gp3 is often preferred because performance can be configured independently of volume capacity.

# 🗁 Provisioned IOPS SSD

Provisioned IOPS SSD volumes are designed for workloads requiring high and predictable storage performance.

Common types include:

**io1**

An older Provisioned IOPS SSD volume type that supports configurable IOPS.

**io2**

An improved Provisioned IOPS SSD volume type designed for demanding workloads and high durability.

**io2 Block Express**

Provides high-performance block storage for supported EC2 instances and demanding enterprise workloads.

Use cases include:

* High-performance relational databases.
* Critical transactional applications.
* Enterprise database systems.
* Workloads requiring consistent low-latency storage.

# 🗁 Throughput Optimized HDD

Throughput Optimized HDD volumes are designed for frequently accessed workloads requiring high sequential throughput.

Volume type:

**st1**

Characteristics:

* HDD-backed storage.
* Optimized for sequential read and write operations.
* Suitable for large data processing workloads.
* Uses throughput-oriented performance.

Use cases:

* Big data processing.
* Data warehouses.
* Log processing.
* Streaming workloads.

# 🗁 Cold HDD

Cold HDD volumes are designed for less frequently accessed workloads where low storage cost is important.

Volume type:

**sc1**

Characteristics:

* HDD-backed storage.
* Lower cost than throughput-oriented storage.
* Designed for infrequently accessed sequential workloads.

Use cases:

* Infrequently accessed datasets.
* Large archival-style working data.
* Less performance-sensitive workloads.

# 🗁 Comparing EBS Volume Types

| Volume Type | Media | Primary Purpose |
|---|---|---|
| gp3 | SSD | General-purpose workloads |
| gp2 | SSD | General-purpose workloads |
| io1 | SSD | Provisioned IOPS |
| io2 | SSD | High-performance critical workloads |
| st1 | HDD | Throughput-intensive workloads |
| sc1 | HDD | Infrequently accessed workloads |

Select a volume type based on IOPS, throughput, latency, capacity, durability, and cost requirements.

# 🗁 Creating an EBS Volume

You can create an EBS volume through the AWS Management Console or AWS CLI.

**Using the AWS Management Console**

1. Open the AWS Management Console.
2. Navigate to Amazon EC2.
3. Open **Elastic Block Store → Volumes**.
4. Select **Create volume**.
5. Choose the volume type.
6. Specify the volume size.
7. Select the Availability Zone.
8. Configure IOPS and throughput if supported.
9. Configure encryption.
10. Create the volume.

The volume must be created in the same Availability Zone as the EC2 instance to which you intend to attach it.

**Using AWS CLI**

Create a 20 GiB gp3 volume:

```bash
aws ec2 create-volume \
  --availability-zone ap-southeast-1a \
  --size 20 \
  --volume-type gp3
```

Create an encrypted volume:

```bash
aws ec2 create-volume \
  --availability-zone ap-southeast-1a \
  --size 50 \
  --volume-type gp3 \
  --encrypted
```

The AWS Region and Availability Zone must match the intended EC2 deployment.

# 🗁 Listing EBS Volumes

List all EBS volumes in the configured Region:

```bash
aws ec2 describe-volumes
```

List volumes with selected fields:

```bash
aws ec2 describe-volumes \
  --query 'Volumes[*].[VolumeId,Size,VolumeType,State,AvailabilityZone]'
```

Find volumes attached to a particular instance:

```bash
aws ec2 describe-volumes \
  --filters Name=attachment.instance-id,Values=i-0123456789abcdef0
```

# 🗁 Attaching an EBS Volume

An available EBS volume can be attached to a compatible EC2 instance in the same Availability Zone.

**Using AWS CLI**

```bash
aws ec2 attach-volume \
  --volume-id vol-0123456789abcdef0 \
  --instance-id i-0123456789abcdef0 \
  --device /dev/sdf
```

The volume attachment state can be checked using:

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0
```

The device name requested during attachment may differ from the device name presented inside the operating system.

# 🗁 Formatting and Mounting an EBS Volume

After attaching a new EBS volume to a Linux instance, you may need to create a file system and mount it.

**Identify available block devices**

```bash
lsblk
```

Example output:

```text
NAME    MAJ:MIN RM SIZE RO TYPE MOUNTPOINTS
nvme0n1 259:0    0  20G  0 disk
└─nvme0n1p1
        259:1    0  20G  0 part /
nvme1n1 259:2    0  50G  0 disk
```

**Create an ext4 file system**

For a new, empty volume:

```bash
sudo mkfs -t ext4 /dev/nvme1n1
```

Formatting destroys existing file system data on the selected device. Verify the device carefully before running this command.

**Create a mount directory**

```bash
sudo mkdir -p /data
```

**Mount the volume**

```bash
sudo mount /dev/nvme1n1 /data
```

**Verify the mount**

```bash
df -h
```

# 🗁 Mounting EBS Volumes Automatically

A manually mounted volume may not automatically mount after a system reboot.

To configure automatic mounting, use `/etc/fstab`.

First, identify the file system UUID:

```bash
sudo blkid /dev/nvme1n1
```

Example output:

```text
/dev/nvme1n1: UUID="1234-abcd-5678" TYPE="ext4"
```

Add an entry to `/etc/fstab`:

```text
UUID=1234-abcd-5678 /data ext4 defaults,nofail 0 2
```

Test the configuration:

```bash
sudo mount -a
```

Using the UUID is generally more reliable than relying on a device name that may change after reboot.

# 🗁 Detaching an EBS Volume

An EBS volume can be detached from an EC2 instance when it is no longer needed.

Before detaching a mounted volume:

1. Stop applications using the volume.
2. Flush pending writes.
3. Unmount the file system.
4. Detach the volume.

Unmount the volume:

```bash
sudo umount /data
```

Detach it using AWS CLI:

```bash
aws ec2 detach-volume \
  --volume-id vol-0123456789abcdef0
```

Check the volume state:

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0
```

The volume should eventually return to the available state.

# 🗁 Modifying EBS Volumes

Amazon EBS supports modifying eligible volume properties without replacing the volume.

Depending on the volume type and supported configuration, you can modify:

* Volume size.
* Volume type.
* Provisioned IOPS.
* Throughput.

Example:

```bash
aws ec2 modify-volume \
  --volume-id vol-0123456789abcdef0 \
  --size 100 \
  --volume-type gp3 \
  --iops 6000 \
  --throughput 250
```

Check modification progress:

```bash
aws ec2 describe-volumes-modifications \
  --volume-ids vol-0123456789abcdef0
```

After increasing an EBS volume, you may also need to extend the partition and file system inside the operating system.

Increasing the EBS volume capacity does not automatically resize the file system.

# 🗁 EBS Snapshots

An EBS snapshot is a point-in-time backup of an EBS volume.

Snapshots are stored using AWS-managed infrastructure and can be used to create new EBS volumes.

Common use cases include:

* Data backup.
* Disaster recovery.
* Volume migration.
* Creating test environments.
* Preserving application data.
* Recovering from accidental changes.

```mermaid
flowchart TD
    A["EBS Volume"] --> B["Create Snapshot"]
    B --> C["EBS Snapshot"]
    C --> D["Create New EBS Volume"]
    D --> E["Attach to EC2 Instance"]
```

# 🗁 Creating an EBS Snapshot

Create a snapshot using AWS CLI:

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

Describe a specific snapshot:

```bash
aws ec2 describe-snapshots \
  --snapshot-ids snap-0123456789abcdef0
```

For application-consistent backups, coordinate application writes and file system activity before creating snapshots. AWS also provides mechanisms such as AWS Backup and application-specific backup workflows.

# 🗁 Creating a Volume From a Snapshot

A new EBS volume can be created from an existing snapshot.

```bash
aws ec2 create-volume \
  --availability-zone ap-southeast-1a \
  --snapshot-id snap-0123456789abcdef0 \
  --volume-type gp3
```

The new volume must be created in an Availability Zone where you intend to use it.

Snapshots can also be copied to another AWS Region for disaster recovery and migration purposes.

# 🗁 EBS Encryption

Amazon EBS supports encryption at rest.

EBS encryption uses AWS Key Management Service (AWS KMS) to manage encryption keys.

Encrypted EBS volumes provide encryption for:

* Data stored on the volume.
* Data moving between the EC2 instance and the volume.
* Snapshots created from the encrypted volume.
* Volumes created from encrypted snapshots.

Encryption is transparent to applications and operating systems.

**Create an encrypted EBS volume**

```bash
aws ec2 create-volume \
  --availability-zone ap-southeast-1a \
  --size 50 \
  --volume-type gp3 \
  --encrypted
```

**Check encryption status**

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0123456789abcdef0 \
  --query 'Volumes[*].[VolumeId,Encrypted,KmsKeyId]'
```

Use customer-managed KMS keys when additional control over key policies, rotation, and auditing is required.

# 🗁 EBS Multi-Attach

EBS Multi-Attach allows a supported Provisioned IOPS SSD volume to be attached to multiple EC2 instances simultaneously within the same Availability Zone.

It is designed for specialized clustered applications that support shared block storage.

Important considerations:

* Only supported volume types and configurations can use Multi-Attach.
* All attached instances must be in the same Availability Zone.
* Applications must coordinate concurrent access.
* A cluster-aware file system or suitable application-level locking is required.
* A standard file system must not be treated as safe for uncontrolled concurrent writes from multiple instances.

Multi-Attach is not a replacement for shared file storage such as Amazon EFS.

# 🗁 EBS Elastic Volumes

Elastic Volumes allows supported EBS volume properties to be modified while the volume remains attached to an EC2 instance.

This capability helps administrators adapt storage capacity and performance to changing application requirements.

Common operations include:

* Increasing storage capacity.
* Changing volume types.
* Adjusting IOPS.
* Adjusting throughput.

Volume modification availability and restrictions depend on the volume type and configuration.

Monitor modification progress before performing additional changes.

# 🗁 EBS and EC2 Instance Store Comparison

EBS and EC2 instance store provide different storage characteristics.

| Feature | EBS | Instance Store |
|---|---|---|
| Storage type | Network-attached block storage | Physically attached host storage |
| Persistence | Independent of instance lifecycle when retained | Tied to the host and instance lifecycle |
| Detachable | Yes, for supported configurations | No |
| Snapshots | Supported | Not directly supported as EBS snapshots |
| Use cases | Persistent data | Temporary and high-performance data |
| Availability | Availability Zone scoped | Depends on the EC2 instance host |

Choose EBS when persistent storage is required.

Choose instance store when temporary, high-performance local storage is appropriate and data can be recreated or stored elsewhere.

# 🗁 EBS vs EFS

Amazon EBS and Amazon EFS solve different storage problems.

| Feature | EBS | EFS |
|---|---|---|
| Storage model | Block storage | File storage |
| Access | Attached to EC2 instances | Shared file system access |
| Protocol | Block device | NFS |
| Availability scope | One Availability Zone per standard volume | Regional or One Zone options |
| Common use | Databases and boot volumes | Shared application files |
| Scaling | Volume capacity and performance configuration | Elastic file storage |

EBS is appropriate when an application requires block-level storage.

EFS is appropriate when multiple supported compute resources need shared file access.

# 🗁 EBS Performance Metrics

EBS performance is influenced by several factors:

**IOPS**

Input/Output Operations Per Second measures the number of read and write operations performed per second.

**Throughput**

Throughput measures the amount of data transferred per second, commonly expressed in MiB/s.

**Latency**

Latency measures the time required to complete an I/O operation.

**Queue Length**

Queue length indicates the number of pending storage operations.

**Volume Size**

Some volume types have performance characteristics tied to their provisioned capacity.

**EC2 Instance Limits**

The EC2 instance's EBS bandwidth and IOPS limits can constrain the actual performance available to attached volumes.

# 🗁 Monitoring EBS With CloudWatch

Amazon CloudWatch provides metrics for monitoring EBS performance and health.

Important metrics include:

* VolumeReadBytes.
* VolumeWriteBytes.
* VolumeReadOps.
* VolumeWriteOps.
* VolumeTotalReadTime.
* VolumeTotalWriteTime.
* VolumeQueueLength.
* VolumeIdleTime.
* VolumeThroughputPercentage.
* VolumeConsumedReadWriteOps.

Monitoring helps identify:

* High storage utilization.
* I/O bottlenecks.
* Performance saturation.
* Unexpected workload changes.
* Potential application storage problems.

Use CloudWatch alarms to notify administrators when important metrics exceed defined thresholds.

# 🗁 EBS Cost Optimization

EBS costs depend on factors such as:

* Provisioned volume capacity.
* Volume type.
* Provisioned IOPS.
* Provisioned throughput.
* Snapshot storage.
* Data transfer and related service usage.

Cost optimization techniques include:

* Select the appropriate volume type.
* Avoid unnecessarily oversized volumes.
* Review provisioned IOPS and throughput.
* Delete unused volumes.
* Remove obsolete snapshots according to retention requirements.
* Use AWS Data Lifecycle Manager for automated snapshot management.
* Monitor unattached volumes.
* Review storage utilization regularly.

An unattached EBS volume can continue generating charges while it exists.

# 🗁 EBS Security Best Practices

* Enable encryption for sensitive workloads.
* Use appropriate KMS key policies.
* Restrict volume operations through IAM policies.
* Protect snapshots from unauthorized sharing.
* Avoid sharing snapshots publicly.
* Apply least-privilege access controls.
* Use automated backup policies.
* Monitor volume and snapshot activity.
* Delete obsolete resources securely.
* Coordinate application-consistent backups.
* Use Multi-Attach only with applications designed for concurrent block access.

# 🗁 Common EBS Problems

**Volume Attachment Failure**

Possible causes:

* Instance and volume are in different Availability Zones.
* Unsupported instance or volume configuration.
* Attachment limits have been reached.
* Volume is already attached in an incompatible configuration.
* Volume is not in an attachable state.

Check the volume and instance configuration.

**Volume Not Visible in Linux**

Possible causes:

* Device discovery delay.
* Incorrect device identification.
* Operating system device naming differences.
* Attachment failure.

Useful commands:

```bash
lsblk
sudo fdisk -l
dmesg | tail -50
```

**File System Not Mounting**

Possible causes:

* File system has not been created.
* Incorrect device path.
* File system corruption.
* Incorrect mount configuration.

Useful commands:

```bash
lsblk -f
sudo blkid
df -h
```

**Insufficient Storage Space**

Possible causes:

* Volume capacity is too small.
* File system has not been expanded.
* Application data has grown unexpectedly.

Check available storage:

```bash
df -h
```

After increasing the EBS volume, extend the partition if necessary and then resize the file system using the appropriate operating-system tools.

**Poor Storage Performance**

Possible causes:

* Insufficient provisioned IOPS.
* Throughput limitations.
* EC2 instance EBS bandwidth limits.
* High I/O queue depth.
* Workload characteristics that do not match the selected volume type.

Review CloudWatch metrics and the EC2 instance's storage performance limits.

# 🗁 Practical Exercises

**Exercise: Create and Attach an EBS Volume**

1. Launch an EC2 Linux instance.
2. Create a 20 GiB gp3 EBS volume.
3. Select the same Availability Zone as the instance.
4. Attach the volume.
5. Identify the device using `lsblk`.
6. Create a file system.
7. Mount the volume.
8. Create a test file.

**Exercise: Configure Persistent Mounting**

1. Identify the volume UUID.
2. Edit `/etc/fstab`.
3. Add the appropriate mount entry.
4. Run `sudo mount -a`.
5. Verify that the volume is mounted.

**Exercise: Create and Restore a Snapshot**

1. Create a test EBS volume.
2. Store sample data.
3. Create an EBS snapshot.
4. Create another volume from the snapshot.
5. Attach the new volume to an EC2 instance.
6. Mount it and verify the data.

**Exercise: Modify Volume Performance**

1. Create a gp3 volume.
2. Attach it to an EC2 instance.
3. Modify its capacity.
4. Adjust IOPS and throughput.
5. Monitor modification progress.
6. Expand the file system inside Linux.

**Exercise: Enable EBS Encryption**

1. Create an encrypted EBS volume.
2. Attach it to an EC2 instance.
3. Verify its encryption status.
4. Create a snapshot.
5. Review the encryption status of the snapshot.

**Exercise: Monitor EBS Performance**

1. Open Amazon CloudWatch.
2. Navigate to EBS metrics.
3. Inspect read and write operations.
4. Review throughput and queue length.
5. Create a CloudWatch alarm.

# 🗁 Knowledge Check

* What is Amazon EBS?
* What is block-level storage?
* How does an EBS volume attach to an EC2 instance?
* Why must a standard EBS volume and EC2 instance be in the same Availability Zone?
* What is the difference between gp3 and io2?
* When should st1 or sc1 be used?
* How do you create an EBS volume using AWS CLI?
* How do you format and mount a new EBS volume in Linux?
* Why should UUIDs be used in `/etc/fstab`?
* What is an EBS snapshot?
* How can you create a new volume from a snapshot?
* How does EBS encryption work?
* What is EBS Multi-Attach?
* What is the difference between EBS and EC2 instance store?
* What is the difference between EBS and EFS?
* Which CloudWatch metrics help monitor EBS performance?
* What happens to an EBS volume when an EC2 instance is terminated?
* How can EBS storage costs be optimized?

# 🗁 Summary

Amazon EBS is a persistent block storage service designed primarily for Amazon EC2 workloads.

Important concepts include:

* Block storage architecture.
* EBS volume types.
* Creating and attaching volumes.
* Formatting and mounting volumes.
* Automatic mounting with `/etc/fstab`.
* Volume modification.
* EBS snapshots and restoration.
* Encryption and KMS integration.
* Multi-Attach.
* Elastic Volumes.
* EBS and instance store comparison.
* EBS and EFS comparison.
* Performance monitoring.
* Cost optimization.
* Security and troubleshooting.

EBS is an essential AWS storage service for EC2 operating systems, databases, application data, and workloads requiring persistent block-level storage.
