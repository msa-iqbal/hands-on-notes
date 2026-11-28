# Operating System Storage

Storage is the subsystem responsible for retaining operating-system data, application files, user documents, and system state.

An operating system interacts with storage devices through hardware interfaces, device drivers, block layers, filesystems, and storage-management services.

Understanding storage is essential for system administration, performance optimization, capacity planning, and data protection.

# 🗁 Storage Fundamentals

### 🖆 What Is Computer Storage?

Computer storage is the technology used to retain digital information.

Storage can preserve data temporarily or permanently, depending on the technology.

Common storage categories include:

* Primary storage.
* Secondary storage.
* Tertiary storage.
* Local storage.
* Network storage.
* Distributed storage.

### 🖆 Primary Storage

Primary storage is directly accessible to the processor through the memory hierarchy.

Examples include:

* CPU registers.
* CPU cache.
* RAM.

Characteristics:

* High-speed access.
* Direct interaction with the processor.
* Limited capacity compared with secondary storage.
* RAM is generally volatile.

Primary storage is used for active program execution and temporary working data.

### 🖆 Secondary Storage

Secondary storage provides persistent data storage.

Examples:

* HDD.
* SATA SSD.
* NVMe SSD.
* USB flash drive.
* Memory card.

Characteristics:

* Non-volatile storage.
* Larger capacity than primary memory.
* Lower access speed than CPU registers and RAM.
* Suitable for operating systems, applications, and user data.

### 🖆 Tertiary Storage

Tertiary storage is commonly used for archival, backup, and large-scale data retention.

Examples:

* Magnetic tape libraries.
* Optical disc libraries.
* Automated archival systems.

It generally prioritizes capacity, cost efficiency, and long-term retention over immediate access speed.

# 🗁 Storage Hierarchy

### 🖆 Storage Hierarchy Overview

Computer systems organize storage technologies according to access speed, capacity, cost, and persistence.

```mermaid
flowchart TD
    A["CPU Registers"] --> B["CPU Cache"]
    B --> C["RAM"]
    C --> D["SSD"]
    D --> E["HDD"]
    E --> F["Optical and Tape Storage"]
```

Moving down the hierarchy generally increases capacity and reduces cost per unit of storage, while access latency increases.

### 🖆 Storage Characteristics

| Storage | Volatile | Relative speed | Typical purpose |
|---|---|---|---|
| Registers | Yes | Extremely high | CPU operations |
| CPU cache | Yes | Extremely high | Frequently accessed data |
| RAM | Yes | Very high | Active programs |
| SSD | No | High | OS and application storage |
| HDD | No | Moderate | General persistent storage |
| Tape | No | Low access speed | Backup and archival |

Actual performance depends on hardware generation, workload, and system configuration.

### 🖆 Volatile and Non-Volatile Storage

Volatile storage requires power to retain its contents.

Examples:

* Registers.
* Cache.
* RAM.

Non-volatile storage retains data without continuous power.

Examples:

* SSD.
* HDD.
* Flash memory.
* Optical media.
* Magnetic tape.

# 🗁 Storage Devices

### 🖆 Hard Disk Drive

A Hard Disk Drive (HDD) stores data magnetically on rotating platters.

Main components include:

* Platters.
* Spindle motor.
* Read/write heads.
* Actuator arm.
* Controller electronics.
* Firmware.

HDD characteristics:

* Mechanical storage technology.
* High capacity.
* Lower cost per gigabyte in many markets.
* Higher access latency than SSDs.
* Sensitivity to physical shock and mechanical wear.

### 🖆 HDD Architecture

```mermaid
flowchart TD
    A["Operating System"] --> B["Storage Controller"]
    B --> C["HDD Firmware"]
    C --> D["Actuator and Read/Write Heads"]
    D --> E["Magnetic Platters"]
```

### 🖆 Solid State Drive

A Solid State Drive (SSD) stores data using non-volatile flash memory.

It has no rotating mechanical platters.

Characteristics:

* Low access latency.
* High random I/O performance.
* Lower power consumption in many scenarios.
* Silent operation.
* Resistance to mechanical shock.
* Limited write endurance depending on flash technology and workload.

### 🖆 SSD Architecture

```mermaid
flowchart TD
    A["Operating System"] --> B["Storage Controller"]
    B --> C["Flash Translation Layer"]
    C --> D["NAND Flash Channels"]
    D --> E["NAND Flash Memory"]
```

The Flash Translation Layer (FTL) maps logical block addresses to physical flash locations.

It also manages operations such as garbage collection and wear leveling.

### 🖆 NVMe SSD

Non-Volatile Memory Express (NVMe) is a storage protocol designed for non-volatile memory devices, commonly connected through PCI Express.

Characteristics:

* Low protocol overhead.
* Multiple submission and completion queues.
* High parallelism.
* Low latency.
* High throughput.

NVMe is a protocol, not a type of flash memory.

### 🖆 SATA SSD

SATA SSDs connect through the Serial ATA interface.

Characteristics:

* Uses the SATA protocol.
* Commonly available in 2.5-inch form factors.
* Lower interface throughput than modern PCIe NVMe drives.
* Compatible with many older systems.

### 🖆 USB Flash Storage

USB flash drives use NAND flash memory and a USB interface.

They are commonly used for:

* Portable data transfer.
* Bootable installation media.
* Temporary file storage.
* Recovery environments.

Their performance and endurance vary significantly by model.

# 🗁 Storage Interfaces and Protocols

### 🖆 SATA

Serial ATA is an interface used to connect storage devices to computer systems.

It is commonly associated with:

* HDDs.
* SATA SSDs.
* Optical drives.

### 🖆 SAS

Serial Attached SCSI is a storage interface commonly used in enterprise servers and storage systems.

Characteristics:

* Enterprise storage support.
* Dual-porting capabilities in supported devices.
* High reliability features.
* Compatibility with enterprise storage architectures.

### 🖆 PCI Express

PCI Express (PCIe) is a high-speed interconnect used by many NVMe SSDs.

It provides multiple lanes for data transfer.

Common link configurations include:

* x1.
* x2.
* x4.
* x8.
* x16.

Actual storage performance depends on PCIe generation, lane configuration, controller capability, and device implementation.

### 🖆 NVMe Protocol

NVMe defines a command interface between the operating system and non-volatile storage devices.

Important concepts include:

* Submission queues.
* Completion queues.
* Namespaces.
* Queue pairs.
* Admin commands.
* I/O commands.

### 🖆 SCSI

Small Computer System Interface is a family of storage command standards.

SCSI commands are used across multiple storage technologies, including SAS and several virtual or network storage implementations.

# 🗁 Block Storage and File Storage

### 🖆 Block Storage

Block storage presents storage as addressable blocks.

The operating system or application can read and write blocks using logical block addresses.

Examples:

* HDD partitions.
* SSD partitions.
* SAN volumes.
* Virtual machine disks.

Block storage commonly provides the foundation on which filesystems are created.

### 🖆 File Storage

File storage organizes data into named files and directories.

It provides a higher-level interface than raw block storage.

Examples:

* Local filesystems.
* NFS shares.
* SMB shares.
* Network-attached storage.

### 🖆 Object Storage

Object storage organizes data as objects rather than traditional filesystem files.

An object commonly contains:

* Data.
* Metadata.
* Unique identifier.

Examples include object-storage platforms used for backups, media files, archives, and cloud applications.

### 🖆 Storage Model Comparison

| Model | Organization | Common use |
|---|---|---|
| Block storage | Addressable blocks | VM disks and databases |
| File storage | Files and directories | Shared files and documents |
| Object storage | Objects and metadata | Backups and cloud data |

# 🗁 Storage Management Architecture

### 🖆 Operating System Storage Stack

The operating system uses multiple software layers to communicate with storage hardware.

```mermaid
flowchart TD
    A["Application"] --> B["Filesystem"]
    B --> C["Virtual File System"]
    C --> D["Block I/O Layer"]
    D --> E["I/O Scheduler"]
    E --> F["Device Driver"]
    F --> G["Storage Controller"]
    G --> H["Physical Storage Device"]
```

Each layer provides an abstraction that simplifies storage operations.

### 🖆 Block Device

A block device exposes storage as addressable blocks.

Examples:

* `/dev/sda`
* `/dev/sdb`
* `/dev/nvme0n1`

Linux block devices can be inspected with:

```bash
lsblk
```

Display detailed device information:

```bash
sudo fdisk -l
```

### 🖆 Logical Block Addressing

Logical Block Addressing (LBA) identifies storage blocks using numerical addresses.

The operating system can access logical blocks without directly managing the physical location of data on the storage medium.

This abstraction allows storage controllers and device firmware to manage physical placement.

### 🖆 Storage Controller

A storage controller manages communication between the system and storage devices.

Responsibilities can include:

* Command processing.
* Data transfer.
* Error reporting.
* Queue management.
* Device coordination.
* Hardware-level caching.

### 🖆 Device Drivers

Device drivers allow the operating system to communicate with specific storage controllers and devices.

They translate operating-system requests into commands supported by the hardware interface.

# 🗁 Disk Partitioning

### 🖆 What Is Disk Partitioning?

Disk partitioning divides a physical storage device into logical regions called partitions.

Each partition can be used for a filesystem, swap space, or another storage purpose.

Example:

```text
Disk: /dev/sda
|
+-- /dev/sda1
+-- /dev/sda2
+-- /dev/sda3
```

### 🖆 Why Partition Disks?

Partitioning can help:

* Separate operating-system files from user data.
* Organize storage.
* Support multiple operating systems.
* Create dedicated boot partitions.
* Allocate swap space.
* Simplify selected recovery and administration tasks.

### 🖆 Master Boot Record

Master Boot Record (MBR) is a legacy partitioning scheme.

Characteristics:

* Traditional partition table structure.
* Supports up to four primary partition entries.
* Uses extended partitions to organize additional logical partitions.
* Commonly associated with legacy BIOS booting.
* Has practical disk-size limitations around 2 TiB with conventional 512-byte logical sectors.

### 🖆 GUID Partition Table

GUID Partition Table (GPT) is a modern partitioning scheme.

Characteristics:

* Supports large disks.
* Supports many partitions.
* Stores partition identifiers.
* Includes primary and backup partition metadata.
* Uses checksums to help detect partition-table corruption.
* Commonly used with UEFI systems.

### 🖆 MBR vs GPT

| Feature | MBR | GPT |
|---|---|---|
| Partition entries | Four primary entries | Commonly 128 in standard implementations |
| Large-disk support | Limited | Supports very large disks |
| Backup partition table | No standard backup copy | Yes |
| Integrity checks | Limited | CRC-based checks |
| Modern UEFI usage | Legacy compatibility | Standard choice |

### 🖆 Inspect Partition Tables

Linux:

```bash
sudo fdisk -l
```

Display partition information:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,PARTTYPE
```

Windows PowerShell:

```powershell
Get-Disk | Select-Object Number, FriendlyName, PartitionStyle, Size
```

### 🖆 Create a Partition Table

Using `fdisk` on a disposable disk:

```bash
sudo fdisk /dev/sdb
```

The interactive interface provides commands to create a partition table and partitions.

Always verify the target device before making partition changes.

# 🗁 Storage Volumes and Logical Storage

### 🖆 Physical Volume

A physical volume is a storage device or partition used by a storage-management layer.

Examples include:

* A complete disk.
* A disk partition.
* A supported storage device.

### 🖆 Logical Volume

A logical volume is a virtual storage allocation created by a volume-management system.

It can provide flexible capacity allocation independently of the physical device layout.

### 🖆 Volume Management

Volume management allows administrators to organize physical storage into logical storage units.

Benefits include:

* Flexible allocation.
* Capacity expansion.
* Storage aggregation.
* Snapshot support in supported systems.
* Simplified storage administration.

### 🖆 Linux Logical Volume Manager

Linux Logical Volume Manager (LVM) provides flexible storage management.

Core components:

* Physical Volume (PV).
* Volume Group (VG).
* Logical Volume (LV).

```mermaid
flowchart TD
    A["Physical Disk or Partition"] --> B["Physical Volume"]
    B --> C["Volume Group"]
    C --> D["Logical Volume"]
    D --> E["Filesystem"]
    E --> F["Mount Point"]
```

### 🖆 Inspect LVM Configuration

Display physical volumes:

```bash
sudo pvs
```

Display volume groups:

```bash
sudo vgs
```

Display logical volumes:

```bash
sudo lvs
```

Display detailed information:

```bash
sudo lvdisplay
```

### 🖆 LVM Benefits

LVM supports:

* Flexible volume sizing.
* Storage pooling.
* Volume extension.
* Volume reduction when supported and performed safely.
* Snapshots.
* Storage migration through supported workflows.

# 🗁 RAID Storage

### 🖆 What Is RAID?

RAID stands for Redundant Array of Independent Disks.

It combines multiple physical storage devices into a logical storage arrangement.

Depending on the RAID level, it can provide:

* Improved performance.
* Data redundancy.
* Fault tolerance.
* Larger logical storage capacity.

RAID is not a substitute for independent backups.

### 🖆 RAID 0

RAID 0 distributes data across multiple drives using striping.

Characteristics:

* Increased potential throughput.
* Full combined capacity.
* No redundancy.
* Failure of one member can destroy the entire array's data.

### 🖆 RAID 1

RAID 1 mirrors data across multiple drives.

Characteristics:

* Data duplication.
* Can tolerate a drive failure in a properly configured two-drive mirror.
* Usable capacity approximately equals one member's capacity in a two-drive mirror.
* Read performance may improve depending on implementation.

### 🖆 RAID 5

RAID 5 distributes data and parity across at least three drives.

Characteristics:

* Distributed parity.
* Can tolerate one drive failure.
* Usable capacity approximately equals the capacity of all drives except one.
* Rebuild operations can place substantial stress on remaining drives.

### 🖆 RAID 6

RAID 6 distributes data and dual parity across at least four drives.

Characteristics:

* Can tolerate two drive failures.
* Higher parity overhead than RAID 5.
* Suitable for larger storage arrays requiring additional fault tolerance.

### 🖆 RAID 10

RAID 10 combines mirroring and striping.

Characteristics:

* Requires at least four drives.
* Provides redundancy through mirrored pairs.
* Offers strong performance characteristics.
* Usable capacity is approximately half of total raw capacity.
* Failure tolerance depends on which drives fail.

### 🖆 RAID Comparison

| RAID level | Minimum drives | Fault tolerance | Usable capacity |
|---|---:|---|---|
| RAID 0 | 2 | None | Total capacity |
| RAID 1 | 2 | One drive in a two-drive mirror | Approximately half of total |
| RAID 5 | 3 | One drive | Total minus one drive |
| RAID 6 | 4 | Two drives | Total minus two drives |
| RAID 10 | 4 | Depends on mirror-pair failures | Approximately half of total |

### 🖆 Software RAID

Software RAID is managed by the operating system.

Linux provides `mdadm` for managing software RAID arrays.

Inspect arrays:

```bash
cat /proc/mdstat
```

Display RAID details:

```bash
sudo mdadm --detail /dev/md0
```

### 🖆 Hardware RAID

Hardware RAID is managed by a dedicated controller or storage platform.

Potential advantages:

* Controller-managed operations.
* Hardware-assisted caching.
* Centralized array management.
* Reduced host-side RAID processing.

Hardware RAID behavior depends on the controller and its firmware.

# 🗁 Storage Performance

### 🖆 IOPS

Input/Output Operations Per Second (IOPS) measures how many I/O operations a storage system can perform per second.

It is important for workloads containing many small random operations.

### 🖆 Throughput

Throughput measures the amount of data transferred over a period of time.

Common units include:

* MB/s.
* GB/s.

Sequential workloads often emphasize throughput.

### 🖆 Latency

Latency measures the time required to complete an I/O operation.

It is commonly measured in microseconds or milliseconds.

Low latency is particularly important for databases, virtualization, and interactive workloads.

### 🖆 Queue Depth

Queue depth is the number of outstanding I/O requests waiting for or being processed by a storage device.

Higher queue depth can improve device utilization in some workloads, but it does not automatically improve application performance.

### 🖆 Sequential vs Random I/O

Sequential I/O accesses data in a largely continuous pattern.

Random I/O accesses data at less predictable locations.

Examples:

| Workload | Common I/O pattern |
|---|---|
| Large video file transfer | Sequential |
| Database index operations | Random |
| Operating-system startup | Mixed |
| Virtual machine workloads | Mixed |
| Large backup operation | Mostly sequential |

### 🖆 Storage Benchmarking

Linux provides several tools for storage performance analysis.

Inspect device statistics:

```bash
iostat -xz 1
```

Install `fio` through the distribution's package manager and use a dedicated test file or disposable test device.

Example:

```bash
fio --name=read-test \
    --filename=/mnt/test/fio-test.img \
    --size=1G \
    --rw=read \
    --bs=1M \
    --direct=1 \
    --iodepth=16
```

This example performs a sequential read test against a test file.

Avoid benchmarking a device or filesystem containing important data with destructive test modes.

### 🖆 Storage Monitoring

Useful Linux commands:

```bash
lsblk
df -h
du -sh /var/log
iostat -xz 1
```

Inspect device health when supported:

```bash
sudo smartctl -a /dev/sda
```

NVMe devices can be inspected with:

```bash
sudo nvme list
```

The required utilities and device support vary by platform.

# 🗁 Storage Reliability and Data Protection

### 🖆 SMART Monitoring

Self-Monitoring, Analysis and Reporting Technology (SMART) provides storage-device health information.

It can expose:

* Device temperature.
* Error counts.
* Wear indicators.
* Reallocated sectors.
* Power-on hours.
* Device-specific health attributes.

SMART monitoring can help identify potential failures, but it cannot guarantee advance detection of every failure.

### 🖆 Wear Leveling

Wear leveling distributes flash-memory writes across physical storage cells.

It helps prevent a small group of flash cells from receiving a disproportionate number of writes.

This is commonly managed by SSD firmware.

### 🖆 TRIM

TRIM allows an operating system to inform an SSD that certain logical blocks no longer contain required data.

This can help the SSD manage garbage collection and maintain performance.

Linux command:

```bash
sudo fstrim -av
```

### 🖆 Garbage Collection

SSD garbage collection reorganizes flash-memory blocks to make space available for future writes.

It is managed by the device's controller and can affect write performance.

### 🖆 Backup and Recovery

Storage reliability requires more than hardware redundancy.

A backup strategy should consider:

* Backup frequency.
* Retention period.
* Backup destination.
* Data encryption.
* Recovery testing.
* Off-site copies.
* Recovery Point Objective (RPO).
* Recovery Time Objective (RTO).

### 🖆 RPO and RTO

Recovery Point Objective defines the maximum acceptable amount of data loss measured in time.

Recovery Time Objective defines the target time required to restore a service after an interruption.

These metrics help determine backup and recovery requirements.

# 🗁 Storage in Virtualization and Cloud Environments

### 🖆 Virtual Disks

Virtual machines commonly use virtual disk files or virtual block devices.

Examples:

* VDI.
* VMDK.
* VHD.
* VHDX.
* QCOW2.

The hypervisor maps virtual disk operations to underlying storage resources.

### 🖆 Thin Provisioning

Thin provisioning allocates physical storage capacity as data is written rather than reserving the full logical capacity immediately.

Benefits include:

* Better storage utilization.
* Flexible capacity allocation.
* Reduced initial storage consumption.

Administrators must monitor physical capacity because logical allocation can exceed available physical storage.

### 🖆 Thick Provisioning

Thick provisioning reserves the configured storage capacity in advance.

Characteristics:

* Predictable allocation.
* Immediate physical capacity reservation.
* Less risk of overcommitting the underlying storage pool.

### 🖆 Storage Area Network

A Storage Area Network (SAN) provides block-level storage access over a dedicated or shared storage network.

Common technologies include:

* Fibre Channel.
* iSCSI.
* Fibre Channel over Ethernet.

SAN storage is commonly used for virtualization, databases, and enterprise infrastructure.

### 🖆 Network-Attached Storage

Network-Attached Storage (NAS) provides file-level storage over a network.

Common protocols include:

* NFS.
* SMB.

NAS is frequently used for shared documents, backups, and centralized file storage.

### 🖆 SAN vs NAS

| Feature | SAN | NAS |
|---|---|---|
| Storage access | Block-level | File-level |
| Common protocols | iSCSI, Fibre Channel | NFS, SMB |
| Client interface | Block device or volume | Shared files and directories |
| Typical use | Databases and virtualization | File sharing and backups |

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Storage Devices

Run:

```bash
lsblk
lsblk -f
sudo fdisk -l
df -hT
```

Record:

* Device name.
* Device type.
* Capacity.
* Partition layout.
* Filesystem.
* Mount point.

### 🖆 Exercise: Inspect Storage Health

Check whether SMART monitoring is available:

```bash
sudo smartctl --scan
```

Inspect a supported device:

```bash
sudo smartctl -a /dev/sda
```

Record the available health indicators.

### 🖆 Exercise: Explore Logical Volumes

If LVM is configured:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Map each logical volume to its physical storage.

### 🖆 Exercise: Explore Disk I/O

Install the required system monitoring utilities.

Run:

```bash
iostat -xz 1
```

Observe:

* Read operations.
* Write operations.
* Throughput.
* Average request size.
* Device utilization.
* Average I/O wait time.

### 🖆 Exercise: Compare Storage Devices

Compare an HDD, SATA SSD, and NVMe SSD using available hardware specifications.

Document:

* Interface.
* Capacity.
* Sequential throughput.
* Random IOPS.
* Latency.
* Power consumption.
* Intended workload.

### 🖆 Exercise: Design a Storage Architecture

Design storage for a small application server.

Your design should include:

* Operating-system storage.
* Application storage.
* Database storage.
* Backup storage.
* Storage monitoring.
* Recovery strategy.

Explain the reasons behind each storage choice.

# 🗁 Key Takeaways

* Storage provides persistent and temporary data-retention capabilities.
* Primary storage includes registers, cache, and RAM.
* Secondary storage includes HDDs, SSDs, and flash devices.
* SATA, SAS, PCIe, and NVMe define different storage interfaces or protocols.
* Block, file, and object storage provide different access models.
* Partitioning divides physical storage into logical regions.
* GPT is the modern partitioning standard for most new systems.
* LVM provides flexible logical storage management.
* RAID combines multiple devices for performance or redundancy.
* IOPS, throughput, latency, and queue depth are important performance metrics.
* SMART, TRIM, and wear leveling support storage monitoring and management.
* RAID does not replace independent backups.
* SAN provides block storage, while NAS commonly provides file storage.
* Storage architecture should balance performance, capacity, reliability, cost, and recoverability.
