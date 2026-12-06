# Infrastructure Storage

Infrastructure storage provides the persistent data-storage capabilities required by servers, applications, databases, containers, and cloud workloads.

It is responsible for storing operating systems, application files, databases, backups, logs, configuration files, and other business-critical information.

In DevOps, storage infrastructure must be designed for performance, availability, scalability, security, and recoverability.

# 🗁 What Is Infrastructure Storage?

Infrastructure storage refers to the hardware and software systems used to store and retrieve digital information.

Common storage requirements include:

* Operating system storage.
* Application data storage.
* Database storage.
* Container persistent storage.
* Shared file storage.
* Backup storage.
* Archive storage.
* Log storage.
* Object storage.

A typical storage architecture:

```text
          Applications
                |
                v
          Operating System
                |
                v
          Storage Interface
                |
       +--------+--------+
       |        |        |
       v        v        v
     Block     File    Object
    Storage  Storage  Storage
       |        |        |
       +--------+--------+
                |
                v
          Physical Storage
```

Different storage models are designed for different access patterns and workloads.

# 🗁 Storage Fundamentals

Storage systems retain information beyond the lifetime of individual processes or system restarts.

Important storage characteristics include:

| Characteristic | Description |
|---|---|
| Capacity | Amount of data that can be stored |
| Performance | Speed of storage operations |
| Latency | Time required to complete an operation |
| Throughput | Amount of data transferred per unit of time |
| IOPS | Input/output operations per second |
| Durability | Ability to preserve stored data |
| Availability | Ability to access stored data |
| Scalability | Ability to increase storage resources |
| Reliability | Ability to operate consistently |

Storage selection should consider workload requirements rather than capacity alone.

# 🗁 Types of Storage

Infrastructure storage is commonly divided into three primary models.

**Block Storage**

Provides data storage through addressable blocks.

Common use cases:

* Operating system disks.
* Virtual machine volumes.
* Database disks.
* Container persistent volumes.

**File Storage**

Organizes data into files and directories.

Common use cases:

* Shared directories.
* Application uploads.
* User documents.
* Shared configuration files.
* Network file services.

**Object Storage**

Stores data as objects with associated metadata and unique identifiers.

Common use cases:

* Backups.
* Images and videos.
* Static website assets.
* Application archives.
* Large unstructured datasets.

| Storage Model | Access Pattern | Typical Use |
|---|---|---|
| Block | Read/write blocks | Databases and VM disks |
| File | Files and directories | Shared files |
| Object | Objects through APIs | Backups and media |

# 🗁 Direct-Attached Storage (DAS)

Direct-Attached Storage is connected directly to a server without requiring a separate storage network.

Examples include:

* Internal HDDs.
* Internal SSDs.
* NVMe drives.
* External USB storage.
* Directly attached disk arrays.

Architecture:

```text
       Application Server
               |
               v
          Storage Controller
               |
          +----+----+
          |         |
          v         v
        Disk 1    Disk 2
```

Advantages:

* Simple architecture.
* Low deployment complexity.
* Direct storage access.
* No dedicated storage network required.

Limitations:

* Limited sharing between servers.
* Storage capacity tied to server hardware.
* Server failure may affect access.
* Centralized storage management can be difficult.

DAS is common in standalone servers and smaller infrastructure environments.

# 🗁 Network-Attached Storage (NAS)

Network-Attached Storage provides file-based storage over a network.

Clients access shared files using protocols such as:

* NFS.
* SMB.
* CIFS.

Architecture:

```text
          Network Switch
                |
       +--------+--------+
       |        |        |
       v        v        v
    Server A Server B  Server C
       |        |        |
       +--------+--------+
                |
                v
             NAS
                |
                v
          Storage Disks
```

Advantages:

* Centralized file storage.
* Shared access.
* Simplified file management.
* Easier centralized backup.
* Storage capacity can be expanded independently of application servers.

Common use cases include shared application files, team directories, and centralized file repositories.

# 🗁 Storage Area Network (SAN)

A Storage Area Network provides block-level storage access through a dedicated storage network.

Common technologies include:

* Fibre Channel.
* iSCSI.
* Fibre Channel over Ethernet.

Architecture:

```text
       +------------------+
       |   Server Cluster |
       +--------+---------+
                |
                v
          SAN Network
                |
                v
          Storage Array
                |
         +------+------+
         |             |
         v             v
      Disk Pool    Disk Pool
```

SAN storage is commonly used in enterprise environments requiring centralized block storage and advanced storage-management capabilities.

# 🗁 HDD, SSD, and NVMe Storage

Physical storage devices have different performance and cost characteristics.

**Hard Disk Drive (HDD)**

HDDs use rotating magnetic disks to store information.

Characteristics:

* Mechanical components.
* High storage capacity.
* Lower cost per gigabyte.
* Higher access latency than SSDs.
* Suitable for bulk storage and archives.

**Solid State Drive (SSD)**

SSDs use flash memory instead of rotating disks.

Characteristics:

* No moving mechanical parts.
* Lower access latency.
* Higher IOPS than traditional HDDs.
* Good performance for application workloads.

**NVMe Storage**

Non-Volatile Memory Express is a storage protocol designed for high-performance access to non-volatile memory, commonly over PCIe.

Characteristics:

* High throughput.
* Low latency.
* High parallelism.
* Suitable for demanding database and application workloads.

| Technology | Performance | Common Use |
|---|---|---|
| HDD | Lower | Archives and bulk storage |
| SATA SSD | Moderate to high | General-purpose servers |
| NVMe SSD | Very high | Databases and high-performance workloads |

Actual performance depends on the device, controller, interface, workload, and system configuration.

# 🗁 Storage Interfaces and Protocols

Storage interfaces define how systems communicate with storage devices.

Important technologies include:

| Technology | Description |
|---|---|
| SATA | Interface commonly used for HDDs and SSDs |
| SAS | Enterprise storage interface |
| NVMe | Protocol for high-performance non-volatile storage |
| PCIe | High-speed expansion and communication interface |
| SCSI | Storage command architecture |
| iSCSI | SCSI commands transported over IP networks |
| Fibre Channel | Dedicated high-speed storage networking |
| NFS | Network file-sharing protocol |
| SMB | Network file-sharing protocol |
| S3 API | Common object-storage API interface |

Storage architecture should match the application's access requirements.

# 🗁 RAID Fundamentals

RAID stands for Redundant Array of Independent Disks.

It combines multiple physical disks into a logical storage arrangement for performance, redundancy, or both.

Common RAID levels include:

| RAID Level | Minimum Disks | Characteristics |
|---|---:|---|
| RAID 0 | 2 | Striping, no redundancy |
| RAID 1 | 2 | Mirroring |
| RAID 5 | 3 | Striping with single parity |
| RAID 6 | 4 | Striping with double parity |
| RAID 10 | 4 | Mirroring and striping |

**RAID 0**

Data is distributed across multiple disks.

```text
Disk 1: A1  A3  A5
Disk 2: A2  A4  A6
```

It improves performance but provides no disk-failure protection.

**RAID 1**

Data is mirrored across disks.

```text
Disk 1: A1  A2  A3
Disk 2: A1  A2  A3
```

A single disk can fail without losing the mirrored data, assuming the remaining disk and array are healthy.

**RAID 5**

Data and parity information are distributed across at least three disks.

It can tolerate one disk failure.

**RAID 6**

Uses double distributed parity and can tolerate two disk failures.

**RAID 10**

Combines mirroring and striping. It provides high performance and redundancy, with failure tolerance depending on which disks fail.

RAID improves storage availability in certain failure scenarios, but it is not a backup. It does not protect against accidental deletion, ransomware, or all forms of storage corruption.

# 🗁 Filesystems

A filesystem organizes data on storage devices.

Common filesystems include:

| Filesystem | Platform / Use |
|---|---|
| ext4 | Linux |
| XFS | Linux |
| Btrfs | Linux |
| ZFS | Storage systems and Linux environments |
| NTFS | Windows |
| FAT32 | Removable storage |
| exFAT | Cross-platform removable storage |
| APFS | Apple platforms |

Important filesystem concepts include:

* Files and directories.
* Inodes.
* Metadata.
* Permissions.
* Mount points.
* Journaling.
* Filesystem checks.
* Quotas.

The filesystem should be selected according to the operating system, workload, operational requirements, and recovery strategy.

# 🗁 Linux Disk Management

Linux provides several tools for inspecting and managing storage devices.

List block devices:

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Check mounted filesystems:

```bash
findmnt
```

Display disk usage:

```bash
df -h
```

Display directory sizes:

```bash
du -sh /var/log
```

Inspect disk partitions:

```bash
sudo fdisk -l
```

These commands help administrators understand available storage, mounted filesystems, and disk utilization.

# 🗁 Disk Partitioning

Partitioning divides a physical storage device into logical sections.

A disk may contain multiple partitions for:

* Boot files.
* Operating system files.
* Application data.
* Swap space.
* Backup storage.

Example:

```text
Disk: /dev/sda
|
+-- /dev/sda1   EFI System Partition
|
+-- /dev/sda2   Root Filesystem
|
+-- /dev/sda3   Data Partition
```

Common partition table formats include:

* MBR.
* GPT.

GPT supports modern disk layouts and is commonly used with UEFI-based systems.

# 🗁 Logical Volume Management (LVM)

Logical Volume Management provides a flexible way to manage Linux storage.

LVM introduces three main concepts:

**Physical Volume (PV)**

A disk or partition initialized for LVM.

**Volume Group (VG)**

A storage pool created from one or more physical volumes.

**Logical Volume (LV)**

A virtual block device allocated from a volume group.

Architecture:

```text
       Physical Volumes
        |          |
        v          v
      PV 1       PV 2
        |          |
        +----+-----+
             |
             v
        Volume Group
             |
       +-----+-----+
       |           |
       v           v
      LV 1        LV 2
       |           |
       v           v
    /data       /backup
```

Example commands:

Create a physical volume:

```bash
sudo pvcreate /dev/sdb
```

Create a volume group:

```bash
sudo vgcreate vg_data /dev/sdb
```

Create a logical volume:

```bash
sudo lvcreate -L 20G -n lv_application vg_data
```

Inspect LVM configuration:

```bash
sudo pvs
sudo vgs
sudo lvs
```

LVM allows logical volumes to be resized and storage to be managed more flexibly than traditional fixed partitions.

Operations such as extending a logical volume should also account for the filesystem and available volume-group capacity.

# 🗁 Mounting Storage

Mounting makes a filesystem accessible through a directory in the Linux filesystem hierarchy.

Example:

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
```

Verify the mount:

```bash
findmnt /mnt/data
```

Unmount the filesystem:

```bash
sudo umount /mnt/data
```

For persistent mounts, configure `/etc/fstab` using a stable filesystem UUID.

Find the UUID:

```bash
sudo blkid /dev/sdb1
```

Example `/etc/fstab` entry:

```text
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /mnt/data ext4 defaults,nofail 0 2
```

Validate the configuration before rebooting:

```bash
sudo mount -a
```

Incorrect `/etc/fstab` entries can cause boot or mount failures, so changes should be tested carefully.

# 🗁 Network File Storage

Network file storage allows multiple systems to access shared directories.

**NFS**

Network File System is commonly used for Linux and Unix environments.

Example NFS mount:

```bash
sudo mount -t nfs \
  192.168.1.100:/exports/shared \
  /mnt/shared
```

**SMB**

Server Message Block is widely used for Windows file sharing and is also supported by Linux.

Example SMB mount:

```bash
sudo mount -t cifs \
  //192.168.1.100/shared \
  /mnt/shared \
  -o username=storage-user
```

For production use, authentication secrets should be stored securely rather than embedded directly in shell commands.

Network file storage requires appropriate network access, permissions, authentication, and availability controls.

# 🗁 Object Storage

Object storage stores information as objects inside logical containers commonly called buckets.

Each object generally contains:

* Object data.
* Metadata.
* Unique object identifier or key.

Example object-storage structure:

```text
Bucket: application-assets
|
+-- images/
|   +-- logo.png
|   +-- banner.jpg
|
+-- documents/
|   +-- report.pdf
|
+-- backups/
    +-- database-backup.sql
```

Popular object-storage platforms include:

* Amazon S3.
* Azure Blob Storage.
* Google Cloud Storage.
* MinIO.
* Cloudflare R2.

Object storage is suitable for large-scale unstructured data and API-based access.

# 🗁 Cloud Block Storage

Cloud providers offer managed block-storage volumes that can be attached to virtual machines.

Examples include:

* AWS Elastic Block Store (EBS).
* Azure Managed Disks.
* Google Persistent Disk.

Typical use cases:

* Operating system disks.
* Application data volumes.
* Database storage.
* Persistent container workloads.

Cloud block-storage services commonly support snapshots, volume resizing, encryption, and performance tiers.

Storage characteristics and attachment limitations vary by provider and volume type.

# 🗁 Container Storage

Containers use writable layers for runtime changes, but this storage is generally tied to the container lifecycle.

For persistent data, containers should use dedicated storage mechanisms.

Docker supports:

**Volumes**

Managed by Docker and stored in Docker-managed locations.

**Bind Mounts**

Map a host filesystem path into a container.

**Temporary Filesystems**

Provide temporary in-memory storage for container workloads.

Example named volume:

```bash
docker volume create application-data
```

Run a container with the volume:

```bash
docker run -d \
  --name database \
  -v application-data:/var/lib/database \
  database-image
```

Inspect the volume:

```bash
docker volume inspect application-data
```

Persistent storage separates application data from the container's writable layer.

# 🗁 Kubernetes Persistent Storage

Kubernetes provides storage abstractions for stateful workloads.

Important concepts include:

**Persistent Volume (PV)**

Represents a storage resource available to the cluster.

**Persistent Volume Claim (PVC)**

Represents a workload's request for storage.

**StorageClass**

Defines how storage can be dynamically provisioned.

Architecture:

```text
          Application Pod
                 |
                 v
        Persistent Volume Claim
                 |
                 v
          Persistent Volume
                 |
                 v
          Storage Provider
                 |
                 v
           Physical Storage
```

Example PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: application-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

The claim requests 10 GiB of storage. A suitable StorageClass or matching PersistentVolume must be available for binding.

Kubernetes storage capabilities depend on the cluster's storage drivers and infrastructure.

# 🗁 Storage Performance Metrics

Storage performance should be measured according to the workload.

**IOPS**

Input/output operations per second measures the number of storage operations completed per second.

**Throughput**

Throughput measures the amount of data transferred over a period.

Example:

```text
Throughput = 200 MB/s
```

**Latency**

Latency measures the time required to complete a storage operation.

Example:

```text
Average Read Latency = 2 ms
```

**Queue Depth**

Queue depth indicates the number of outstanding storage operations waiting to be processed.

**Utilization**

Utilization measures how much storage capacity is currently consumed.

A storage system can have plenty of free capacity but still suffer from high latency or insufficient IOPS.

# 🗁 Storage Capacity Planning

Capacity planning estimates the storage required by current and future workloads.

Important considerations include:

* Current data volume.
* Daily data growth.
* Database growth.
* Application uploads.
* Log generation.
* Backup retention.
* Replication overhead.
* Filesystem metadata.
* Temporary storage.
* Recovery requirements.

A basic capacity estimate:

```text
Required Capacity =
Current Data
+ Expected Growth
+ Backup Requirements
+ Operational Reserve
```

Example:

```text
Current Data:          500 GB
Expected Growth:       200 GB
Backup Requirement:    300 GB
Operational Reserve:   100 GB

Estimated Capacity:  1,100 GB
```

Capacity planning should also consider storage performance and redundancy requirements.

# 🗁 Storage Redundancy and Replication

Storage redundancy protects availability by maintaining additional copies or representations of data.

Common techniques include:

* RAID.
* Disk mirroring.
* Storage replication.
* Distributed storage.
* Multiple availability zones.
* Geographic replication.

**Synchronous Replication**

Writes are acknowledged according to the synchronization requirements of the participating storage systems.

It can provide strong consistency characteristics but may increase write latency.

**Asynchronous Replication**

Changes are copied after the original write is acknowledged.

It can reduce write latency but may result in some data loss if the primary system fails before replication completes.

Replication improves availability and recovery options, but it is not a replacement for independent backups.

# 🗁 Storage Backup

Storage backup creates recoverable copies of important information.

Common backup types include:

**Full Backup**

Copies all selected data.

**Incremental Backup**

Copies changes since the previous backup.

**Differential Backup**

Copies changes since the last full backup.

**Snapshot**

Captures a point-in-time representation of a storage resource, according to the snapshot technology's consistency guarantees.

Example backup command:

```bash
rsync -aHAX --numeric-ids /data/ /backup/data/
```

A production backup strategy should define:

* Backup frequency.
* Retention periods.
* Backup encryption.
* Storage locations.
* Access permissions.
* Off-site copies.
* Restoration testing.

The 3-2-1 backup principle recommends maintaining three copies of important data, on two different storage types, with one copy off-site.

# 🗁 Backup Recovery Objectives

Two important measurements guide backup and disaster-recovery planning.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

Example:

```text
RPO = 1 hour
```

This means recovery procedures should limit data loss to approximately one hour of changes or less.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore a service.

Example:

```text
RTO = 4 hours
```

This means the service should be restored within four hours of the disruption.

RPO and RTO should be defined according to business requirements and validated through recovery testing.

# 🗁 Storage Security

Storage security protects stored information against unauthorized access, modification, deletion, and disclosure.

Important controls include:

* Encryption at rest.
* Encryption in transit.
* Access control.
* Identity management.
* Filesystem permissions.
* Storage network isolation.
* Backup encryption.
* Secure key management.
* Audit logging.
* Secure data deletion.

Linux file permissions:

```bash
chmod 750 /data/application
chown application:application /data/application
```

Restricting access helps prevent unauthorized users and processes from reading or modifying sensitive files.

# 🗁 Storage Monitoring

Storage monitoring tracks capacity, performance, availability, and potential hardware failures.

Important metrics include:

| Metric | Purpose |
|---|---|
| Disk Usage | Detects capacity exhaustion |
| Free Space | Shows remaining storage |
| IOPS | Measures operation rate |
| Throughput | Measures data transfer |
| Latency | Detects slow storage operations |
| Disk Queue | Identifies storage contention |
| Disk Errors | Detects device or I/O problems |
| Filesystem Health | Identifies filesystem problems |
| Backup Status | Confirms backup execution |
| Replication Lag | Measures replication delay |

Common monitoring tools include:

* Prometheus.
* Grafana.
* Zabbix.
* Icinga.
* SMART monitoring utilities.
* Cloud-provider monitoring services.

Example disk usage check:

```bash
df -h
```

Check disk I/O statistics:

```bash
iostat -xz 1
```

Inspect device health where supported:

```bash
sudo smartctl -a /dev/sda
```

Monitoring should alert administrators before capacity exhaustion or storage failures affect applications.

# 🗁 Storage Troubleshooting

Storage problems can affect system availability, application performance, and data integrity.

Common symptoms include:

| Symptom | Possible Cause |
|---|---|
| Disk Full | Logs, backups, or application data growth |
| Slow Application | High storage latency |
| I/O Errors | Device or storage-path problems |
| Read-Only Filesystem | Filesystem or device errors |
| Missing Mount | Mount configuration or device failure |
| Database Slowdown | Storage contention or insufficient IOPS |
| Failed Backup | Permissions, capacity, or connectivity problems |
| Container Data Loss | Incorrect persistence configuration |

Useful troubleshooting commands:

Check filesystem capacity:

```bash
df -h
```

Find large directories:

```bash
sudo du -xhd1 /var
```

Inspect block devices:

```bash
lsblk -f
```

Check kernel storage messages:

```bash
sudo dmesg -T | grep -iE 'disk|error|i/o|nvme'
```

Inspect system logs:

```bash
sudo journalctl -k -p warning
```

Inspect disk activity:

```bash
iostat -xz 1
```

Troubleshooting should distinguish capacity problems, performance bottlenecks, filesystem corruption, device failures, and network-storage connectivity issues.

# 🗁 Storage Best Practices

* Select storage architecture according to workload requirements.
* Use appropriate HDD, SSD, or NVMe devices.
* Monitor capacity and performance continuously.
* Separate operating system and application data where appropriate.
* Use LVM when flexible Linux volume management is required.
* Apply suitable RAID or storage redundancy designs.
* Maintain independent backups.
* Encrypt sensitive stored data.
* Restrict storage access through permissions and network policies.
* Use persistent volumes for stateful container workloads.
* Test restoration procedures regularly.
* Monitor replication health.
* Document storage dependencies and recovery procedures.
* Plan capacity based on actual growth patterns.
* Securely erase retired storage devices.

# 🗁 Practical Storage Administration Checklist

**Storage Inventory**

* [ ] Storage devices are documented.
* [ ] Filesystems and mount points are documented.
* [ ] Storage ownership is assigned.
* [ ] Capacity requirements are understood.

**Performance and Availability**

* [ ] Disk utilization is monitored.
* [ ] IOPS and latency are monitored where relevant.
* [ ] Storage redundancy is configured where required.
* [ ] Replication health is monitored.
* [ ] Hardware health is checked.

**Security and Recovery**

* [ ] Sensitive data is encrypted.
* [ ] Storage permissions are restricted.
* [ ] Backups are automated.
* [ ] Backup copies are protected.
* [ ] Restore procedures are tested.
* [ ] RPO and RTO requirements are documented.

# 🗁 Key Takeaways

* Infrastructure storage provides persistent data storage for servers and applications.
* Block, file, and object storage serve different access patterns.
* DAS, NAS, and SAN represent different storage architectures.
* HDD, SSD, and NVMe technologies offer different performance and cost characteristics.
* RAID improves availability in certain disk-failure scenarios but does not replace backups.
* Linux filesystems, partitions, and LVM provide flexible storage management.
* Docker and Kubernetes require appropriate persistent-storage configurations.
* Storage performance depends on latency, throughput, IOPS, and workload characteristics.
* Replication and redundancy improve availability.
* Backup strategies and recovery testing protect data.
* Monitoring and security controls are essential for reliable storage operations.
