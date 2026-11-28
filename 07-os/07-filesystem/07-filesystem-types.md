# Filesystem Types

A filesystem defines how an operating system organizes, stores, retrieves, and manages data on a storage device or within a virtual storage environment.

Different filesystems use different data structures, allocation strategies, metadata formats, and recovery mechanisms.

Understanding filesystem types is essential when selecting storage technologies, configuring operating systems, managing servers, and troubleshooting storage problems.

# 🗁 Filesystem Fundamentals

### 🖆 What Is a Filesystem?

A filesystem is a data-management structure that provides an organized way to store and retrieve files.

It manages information such as:

* File names.
* Directory structures.
* File contents.
* File metadata.
* Storage allocation.
* Access permissions.
* File ownership.
* Timestamps.
* Filesystem integrity.

### 🖆 Filesystem Responsibilities

A filesystem provides several fundamental services:

| Responsibility | Description |
|---|---|
| Naming | Identifies files and directories |
| Organization | Maintains directory structures |
| Allocation | Assigns storage blocks to files |
| Metadata | Stores file attributes and information |
| Access control | Enforces permissions and ownership |
| Integrity | Detects or helps recover from inconsistencies |
| Space management | Tracks available and allocated storage |
| Recovery | Supports recovery after failures |

### 🖆 Filesystem Components

A typical filesystem contains:

* Boot or reserved structures.
* Superblock or volume metadata.
* Allocation information.
* File metadata structures.
* Directory entries.
* Data blocks.
* Journaling or transaction information, when supported.

The exact structures depend on the filesystem implementation.

### 🖆 Filesystem Architecture

```mermaid
flowchart TD
    A["Applications"] --> B["System Calls"]
    B --> C["Virtual File System"]
    C --> D["Filesystem Driver"]
    D --> E["Filesystem Structures"]
    E --> F["Block Layer"]
    F --> G["Storage Device"]
```

The operating system uses filesystem drivers and storage interfaces to translate file operations into storage operations.

# 🗁 Filesystem Classification

### 🖆 Disk-Based Filesystems

Disk-based filesystems organize data on persistent storage devices.

Examples:

* ext4.
* XFS.
* Btrfs.
* NTFS.
* FAT32.
* exFAT.
* APFS.
* HFS+.

They are commonly used on HDDs, SSDs, USB drives, and other block storage devices.

### 🖆 Network Filesystems

Network filesystems provide access to files stored on remote systems.

Examples:

* NFS.
* SMB/CIFS.
* SSHFS.
* CephFS.

They allow multiple computers to access shared storage over a network.

### 🖆 Memory-Based Filesystems

Memory-based filesystems use memory resources to provide temporary or runtime storage.

Examples:

* tmpfs.
* ramfs.

They are useful for temporary data, runtime files, and high-speed temporary storage.

### 🖆 Virtual and Pseudo Filesystems

Virtual filesystems expose kernel information, process information, or system interfaces through filesystem-like structures.

Examples:

* procfs.
* sysfs.
* devtmpfs.
* cgroup2.

These filesystems do not behave like ordinary persistent disk filesystems.

### 🖆 Distributed Filesystems

Distributed filesystems store and manage data across multiple storage servers or nodes.

Examples:

* CephFS.
* GlusterFS.
* Lustre.
* HDFS.

They can provide scalability, fault tolerance, and shared access across distributed infrastructure.

# 🗁 Linux Filesystem Types

### 🖆 ext2

ext2 is an early Linux filesystem that uses inode-based metadata and block allocation.

Characteristics:

* No built-in journaling.
* Relatively simple filesystem structure.
* Lower metadata overhead than some journaling filesystems.
* Longer recovery checks after an unclean shutdown may be required.

ext2 is mainly encountered in older Linux installations, legacy systems, and some specialized storage environments.

### 🖆 ext3

ext3 introduced journaling to the ext filesystem family.

Characteristics:

* Journaling support.
* Compatibility with ext2 structures.
* Reliable recovery after many system crashes.
* Widely supported by older Linux systems.

Journaling helps maintain filesystem consistency by recording metadata changes before applying them to the main filesystem structures.

### 🖆 ext4

ext4 is a widely used Linux filesystem and the successor to ext3.

Characteristics:

* Journaling.
* Extents-based allocation.
* Delayed allocation.
* Large filesystem and file support.
* Metadata checksums in supported configurations.
* Online filesystem growth.
* Improved allocation behavior.

Common commands:

```bash
mkfs.ext4 /dev/sdb1
```

Inspect filesystem information:

```bash
sudo tune2fs -l /dev/sdb1
```

Check filesystem metadata:

```bash
sudo dumpe2fs -h /dev/sdb1
```

ext4 is commonly selected for general-purpose Linux installations.

### 🖆 XFS

XFS is a high-performance journaling filesystem designed for scalability and large storage workloads.

Characteristics:

* Extents-based allocation.
* Metadata journaling.
* Efficient parallel I/O.
* Large file and filesystem support.
* Allocation groups.
* Online filesystem growth.

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/sdb1
```

Inspect filesystem information:

```bash
sudo xfs_info /mnt/data
```

Check filesystem consistency:

```bash
sudo xfs_repair -n /dev/sdb1
```

The `-n` option performs a no-modify inspection.

XFS is frequently used in enterprise Linux environments and systems handling large files or high-throughput workloads.

### 🖆 Btrfs

Btrfs is a modern Linux filesystem that uses copy-on-write technology.

Characteristics:

* Copy-on-write data and metadata.
* Subvolumes.
* Snapshots.
* Checksums.
* Compression.
* Integrated volume management.
* Multi-device support.
* Send and receive functionality.

Create a Btrfs filesystem:

```bash
sudo mkfs.btrfs /dev/sdb1
```

Inspect filesystem information:

```bash
sudo btrfs filesystem show
```

Display filesystem usage:

```bash
sudo btrfs filesystem usage /mnt/data
```

Btrfs is useful when snapshots, checksums, and integrated storage-management features are required.

### 🖆 ZFS

ZFS is an advanced filesystem and volume-management system.

It combines filesystem operations with storage-pool management.

Characteristics:

* Copy-on-write architecture.
* End-to-end checksumming.
* Snapshots and clones.
* Compression.
* Deduplication support.
* RAID-like storage configurations.
* Storage pools.
* Replication features.

ZFS is commonly used in storage servers, NAS systems, and environments requiring advanced data-integrity features.

On Linux, ZFS is generally provided through OpenZFS rather than the mainline Linux kernel filesystem implementation.

### 🖆 F2FS

F2FS stands for Flash-Friendly File System.

It was designed for NAND flash storage.

Characteristics:

* Flash-oriented allocation.
* Log-structured design principles.
* Segment-based management.
* Support for modern flash storage workloads.
* Features intended to reduce certain write-amplification effects.

F2FS is used in some Linux-based embedded devices and Android environments.

### 🖆 ReiserFS

ReiserFS is a Linux filesystem known for its historical use of balanced-tree structures and efficient handling of small files.

It is primarily a legacy filesystem today.

Modern Linux deployments generally prefer actively maintained alternatives such as ext4, XFS, or Btrfs.

# 🗁 Windows Filesystem Types

### 🖆 FAT16

FAT16 is an older File Allocation Table filesystem.

Characteristics:

* Simple structure.
* Broad compatibility with older systems.
* Limited file and volume sizes.
* No built-in journaling.
* Limited permission and security capabilities.

It is mainly relevant for legacy devices and historical storage formats.

### 🖆 FAT32

FAT32 is a widely compatible filesystem used by removable storage devices.

Characteristics:

* Broad operating-system compatibility.
* Simple filesystem structure.
* No built-in journaling.
* Maximum individual file size of approximately 4 GiB minus 1 byte.
* Limited permission and metadata capabilities.

It is commonly used for removable media and compatibility-focused storage.

### 🖆 exFAT

exFAT is designed for flash storage and removable media.

Characteristics:

* Supports files larger than the FAT32 file-size limit.
* Supports large storage volumes.
* Designed for flash-based storage.
* Broad support across modern operating systems.
* Does not provide the same journaling and security model as NTFS.

It is commonly used for USB drives and SDXC cards.

### 🖆 NTFS

NTFS is the primary general-purpose filesystem for modern Windows installations.

Characteristics:

* Access Control Lists (ACLs).
* Journaling metadata.
* File compression.
* Encryption support through EFS.
* Disk quotas.
* Alternate data streams.
* Large file and volume support.
* Hard links and symbolic links.

Inspect NTFS volume information:

```powershell
Get-Volume
```

Check a filesystem:

```powershell
chkdsk C:
```

Perform an online scan:

```powershell
chkdsk C: /scan
```

NTFS is commonly used for Windows system drives and internal storage volumes.

### 🖆 ReFS

ReFS stands for Resilient File System.

It is designed for resilience, data integrity, and large-scale storage scenarios.

Characteristics:

* Metadata integrity features.
* Checksums.
* Resilience-oriented storage structures.
* Integration with supported Windows storage technologies.
* Large-scale storage support.

ReFS availability and supported features depend on the Windows edition and deployment scenario.

### 🖆 Windows Filesystem Comparison

| Filesystem | Primary use | Important characteristics |
|---|---|---|
| FAT32 | Removable media | Broad compatibility, 4 GiB file-size limit |
| exFAT | Flash storage | Large files, cross-platform support |
| NTFS | Windows system and data volumes | ACLs, journaling, advanced features |
| ReFS | Specialized storage workloads | Resilience and integrity features |

# 🗁 macOS Filesystem Types

### 🖆 HFS+

HFS+ is also known as Mac OS Extended.

It was the primary filesystem for many earlier macOS releases.

Characteristics:

* Hierarchical directory structure.
* Journaling support in supported configurations.
* Metadata and resource-fork support.
* Unicode filename handling.
* Legacy macOS compatibility.

It remains relevant when working with older Mac systems and storage devices.

### 🖆 APFS

APFS stands for Apple File System.

It is the modern filesystem used by macOS and other Apple operating systems.

Characteristics:

* Copy-on-write metadata.
* Snapshots.
* Clones.
* Encryption support.
* Space sharing between volumes.
* Strong SSD-oriented design.
* Fast directory sizing in supported operations.

Inspect disks:

```bash
diskutil list
```

Display APFS containers:

```bash
diskutil apfs list
```

Inspect a volume:

```bash
diskutil info /
```

APFS is the standard choice for modern Apple system storage.

### 🖆 macOS Filesystem Comparison

| Filesystem | Main use |
|---|---|
| HFS+ | Legacy Mac storage |
| APFS | Modern Apple operating systems |
| exFAT | Cross-platform removable storage |
| FAT32 | Compatibility-focused removable storage |

# 🗁 Network Filesystem Types

### 🖆 NFS

Network File System allows clients to access files exported by remote servers.

Common characteristics:

* Remote directory access.
* Unix-like permission integration.
* Shared storage environments.
* Centralized storage management.
* Multiple protocol versions.

Example:

```bash
sudo mount -t nfs server.example.com:/exports/shared /mnt/nfs
```

NFS is commonly used in Linux and Unix server environments.

### 🖆 SMB/CIFS

SMB is a network file-sharing protocol commonly used in Windows environments.

Linux systems commonly access SMB shares through the CIFS filesystem implementation.

Example:

```bash
sudo mount -t cifs //server.example.com/shared /mnt/shared
```

SMB is widely used for:

* Windows file servers.
* Office file sharing.
* Network-attached storage.
* Mixed Windows and Linux environments.

### 🖆 SSHFS

SSHFS provides filesystem access through the SSH protocol.

It uses SFTP functionality to expose remote directories locally.

Example:

```bash
sshfs user@server.example.com:/home/user ~/remote
```

Unmount on Linux:

```bash
fusermount3 -u ~/remote
```

SSHFS is useful for convenient remote file access without configuring a traditional network filesystem server.

### 🖆 Network Filesystem Comparison

| Filesystem | Protocol or technology | Typical use |
|---|---|---|
| NFS | NFS protocol | Unix and Linux shared storage |
| SMB/CIFS | SMB protocol | Windows-oriented file sharing |
| SSHFS | SSH/SFTP | Remote user directories |
| CephFS | Distributed storage | Scalable shared storage |

# 🗁 Distributed Filesystems

### 🖆 Distributed Filesystem Fundamentals

A distributed filesystem stores or manages data across multiple machines.

Instead of relying on one local storage device, it coordinates storage resources across a network.

Common goals include:

* Scalability.
* High availability.
* Fault tolerance.
* Data replication.
* Distributed access.
* Large-scale storage management.

### 🖆 CephFS

CephFS is a distributed POSIX-compatible filesystem built on the Ceph storage platform.

Architecture components include:

* Metadata Servers (MDS).
* Object Storage Daemons (OSDs).
* Monitors.
* Clients.

```mermaid
flowchart TD
    A["Filesystem Client"] --> B["Metadata Server"]
    A --> C["Ceph Storage Cluster"]
    B --> C
    C --> D["OSD 1"]
    C --> E["OSD 2"]
    C --> F["OSD 3"]
```

CephFS separates metadata management from distributed object storage.

### 🖆 GlusterFS

GlusterFS is a distributed filesystem designed to combine storage resources from multiple servers.

Its capabilities include:

* Distributed volumes.
* Replicated volumes.
* Dispersed storage.
* Network-based storage access.

It is used in some scale-out storage environments.

### 🖆 Lustre

Lustre is a parallel distributed filesystem commonly used in high-performance computing.

It is designed for workloads requiring high aggregate throughput and concurrent access to large datasets.

Typical environments include:

* Scientific computing.
* Research clusters.
* Simulation workloads.
* High-performance computing systems.

### 🖆 HDFS

Hadoop Distributed File System is designed for distributed storage and large-scale data processing.

Important components include:

* NameNode.
* DataNodes.
* Block storage.
* Replication.
* Distributed data access.

HDFS is commonly associated with Hadoop data-processing environments rather than general-purpose POSIX desktop storage.

# 🗁 Memory and Virtual Filesystems

### 🖆 tmpfs

tmpfs provides temporary storage backed by virtual memory.

Characteristics:

* Uses RAM and may use swap.
* Supports normal filesystem operations.
* Can have a configured size limit.
* Contents are temporary.
* Commonly used for runtime and temporary files.

Example:

```bash
sudo mount -t tmpfs -o size=512M tmpfs /mnt/temporary
```

### 🖆 ramfs

ramfs is another memory-based Linux filesystem.

It stores data in memory but does not provide the same size-limit behavior as a typical configured tmpfs mount.

Because it can consume memory without a built-in size limit, it requires careful resource management.

### 🖆 procfs

procfs exposes process and kernel information through a filesystem interface.

Typical mount point:

```text
/proc
```

Examples:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/version
```

### 🖆 sysfs

sysfs exposes kernel device and subsystem information.

Typical mount point:

```text
/sys
```

Examples:

```bash
ls /sys/class
ls /sys/block
```

### 🖆 devtmpfs

devtmpfs provides device nodes through a kernel-managed filesystem.

Typical mount point:

```text
/dev
```

Examples:

```bash
ls /dev
```

### 🖆 cgroup2

The cgroup2 filesystem exposes control-group resource-management interfaces.

Typical mount point:

```text
/sys/fs/cgroup
```

It is used to organize processes and manage resource controls such as CPU and memory limits.

# 🗁 Filesystem Features and Technologies

### 🖆 Journaling

Journaling records filesystem changes in a journal before applying them to the main filesystem structures.

It helps improve recovery after unexpected shutdowns.

Journaling strategies can differ:

* Metadata journaling.
* Ordered data handling.
* Full data journaling.

Journaling does not guarantee that every recently written application data block survives a power failure.

### 🖆 Copy-on-Write

Copy-on-write avoids overwriting existing data structures directly.

Instead, modified data is written to new locations, and references are updated to point to the new structures.

Benefits can include:

* Efficient snapshots.
* Consistent metadata updates.
* Cloning.
* Easier rollback mechanisms.

Btrfs, ZFS, and APFS use copy-on-write concepts.

### 🖆 Checksumming

Checksums help detect data or metadata corruption.

A filesystem can calculate a checksum when data is written and verify it when data is read.

Some advanced filesystems support checksumming for both data and metadata.

### 🖆 Compression

Filesystem compression reduces the physical storage required for eligible data.

Potential benefits include:

* Reduced storage consumption.
* Lower physical write volume.
* Improved effective throughput in some workloads.

Compression introduces CPU overhead and its effectiveness depends on the data.

### 🖆 Deduplication

Deduplication identifies identical data blocks and avoids storing unnecessary duplicates.

It can reduce storage requirements in environments with repeated data.

However, deduplication may require significant memory, processing, and metadata resources.

### 🖆 Snapshots

A snapshot captures a filesystem or volume state at a particular point in time.

Snapshots are useful for:

* Rollback.
* System recovery.
* Testing.
* Backup workflows.
* Application deployment.

Snapshots are not automatically independent backups. They may share the same underlying storage and failure domain.

# 🗁 Filesystem Selection

### 🖆 Selection Criteria

Choosing a filesystem requires evaluating the workload and operational requirements.

Important factors include:

* Operating-system compatibility.
* Storage-device type.
* Maximum file size.
* Maximum filesystem capacity.
* Performance requirements.
* Data-integrity requirements.
* Recovery requirements.
* Snapshot support.
* Encryption requirements.
* Permission model.
* Administrative complexity.

### 🖆 Filesystem Selection by Scenario

| Scenario | Possible filesystem |
|---|---|
| General Linux installation | ext4 |
| Large Linux storage workloads | XFS |
| Linux snapshots and subvolumes | Btrfs |
| Advanced storage pools | ZFS |
| Windows system drive | NTFS |
| Windows resilience-oriented storage | ReFS |
| Modern Mac system storage | APFS |
| Cross-platform USB storage | exFAT |
| Legacy removable storage | FAT32 |
| Linux network shares | NFS |
| Windows network shares | SMB |
| Distributed object-backed filesystem | CephFS |
| High-performance computing | Lustre |

These are common choices rather than universal rules. The correct selection depends on the exact workload, platform support, and operational constraints.

### 🖆 Performance Considerations

Filesystem performance depends on several variables:

* Sequential and random I/O patterns.
* Block size.
* Metadata operation frequency.
* Allocation strategy.
* Fragmentation.
* Journaling behavior.
* Compression.
* Storage hardware.
* Kernel implementation.
* Mount options.

A filesystem that performs well for large sequential files may not be optimal for workloads containing many small files.

### 🖆 Reliability Considerations

Evaluate:

* Filesystem consistency mechanisms.
* Recovery tools.
* Checksumming support.
* Snapshot capabilities.
* Replication support.
* Backup integration.
* Hardware failure handling.

A filesystem's integrity features should be considered alongside storage redundancy and backup architecture.

# 🗁 Filesystem Identification and Management

### 🖆 Identify Linux Filesystem Types

Use:

```bash
lsblk -f
```

Display filesystem usage and type:

```bash
df -hT
```

Inspect block-device metadata:

```bash
sudo blkid
```

Display mounted filesystem information:

```bash
findmnt -o TARGET,SOURCE,FSTYPE
```

### 🖆 Create Linux Filesystems

Create an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/sdb1
```

Create a Btrfs filesystem:

```bash
sudo mkfs.btrfs /dev/sdb1
```

These commands initialize filesystem structures on the specified device or partition. Existing data can be destroyed.

### 🖆 Check Filesystem Support

Display filesystem types supported by the running kernel:

```bash
cat /proc/filesystems
```

Inspect filesystem utilities:

```bash
ls /sbin/mkfs.*
```

Check available filesystem-related commands:

```bash
compgen -c | grep '^mkfs'
```

### 🖆 Windows Filesystem Identification

PowerShell:

```powershell
Get-Volume | Format-Table DriveLetter, FileSystem, FileSystemLabel, Size
```

Inspect partitions:

```powershell
Get-Partition
```

Inspect disks:

```powershell
Get-Disk
```

### 🖆 macOS Filesystem Identification

List disks and partitions:

```bash
diskutil list
```

Inspect a volume:

```bash
diskutil info /
```

Display mounted filesystems:

```bash
mount
```

# 🗁 Practical Exercises

### 🖆 Exercise: Compare Filesystem Types

Run:

```bash
lsblk -f
df -hT
cat /proc/filesystems
```

Identify the filesystem types available on your system.

Record:

* Filesystem name.
* Mount point.
* Device or source.
* Total capacity.
* Available capacity.
* Filesystem purpose.

### 🖆 Exercise: Create and Inspect ext4

Create a filesystem using a disposable virtual disk or loopback image.

Create an image:

```bash
dd if=/dev/zero of=ext4-lab.img bs=1M count=128
```

Format it:

```bash
mkfs.ext4 ext4-lab.img
```

Inspect it:

```bash
sudo dumpe2fs -h ext4-lab.img
```

Do not use a disk containing important data for filesystem-formatting exercises.

### 🖆 Exercise: Create a Btrfs Filesystem

Using a disposable virtual disk or image:

```bash
truncate -s 256M btrfs-lab.img
mkfs.btrfs btrfs-lab.img
```

Inspect filesystem information:

```bash
sudo btrfs filesystem show
```

Explore available Btrfs features and compare them with ext4.

### 🖆 Exercise: Inspect Windows Filesystems

Run:

```powershell
Get-Volume
Get-Disk
Get-Partition
```

Identify the filesystem used by each volume.

Compare NTFS, FAT32, and exFAT based on their intended use cases.

### 🖆 Exercise: Compare Mounted Filesystems

On Linux, run:

```bash
findmnt -t ext4,xfs,btrfs,tmpfs,proc,sysfs
```

Identify which filesystems are disk-backed and which are virtual or memory-based.

### 🖆 Exercise: Research Filesystem Design

Choose three filesystems from different categories.

For each filesystem, document:

* Intended workload.
* Internal architecture.
* Metadata organization.
* Allocation strategy.
* Integrity mechanisms.
* Recovery capabilities.
* Performance characteristics.
* Operational limitations.

# 🗁 Key Takeaways

* A filesystem organizes data and manages storage resources.
* Filesystems can be disk-based, network-based, memory-based, virtual, or distributed.
* ext4, XFS, and Btrfs are common Linux filesystem choices.
* NTFS is the primary general-purpose Windows filesystem.
* APFS is the modern filesystem used by Apple operating systems.
* FAT32 and exFAT are commonly used for removable storage.
* NFS and SMB provide network filesystem access.
* CephFS, GlusterFS, Lustre, and HDFS support distributed storage use cases.
* tmpfs, procfs, sysfs, and devtmpfs provide specialized filesystem interfaces.
* Journaling, copy-on-write, checksumming, compression, and snapshots are important filesystem technologies.
* Filesystem selection should consider compatibility, performance, integrity, scalability, and operational requirements.
