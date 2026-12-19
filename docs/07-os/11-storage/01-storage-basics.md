# Storage Basics

Storage is the process of retaining digital information so that an operating system, application, or user can access it when needed.

An operating system manages storage devices, organizes data, allocates space, maintains filesystem structures, and provides interfaces for reading and writing information.

Understanding storage fundamentals is essential for system administration, software development, database management, and infrastructure engineering.

# 🗁 Storage Fundamentals

### 🖆 What Is Computer Storage?

Computer storage is the hardware and software infrastructure used to preserve digital data.

Stored information includes:

* Operating-system files.
* Installed applications.
* User documents.
* Source code.
* Database records.
* Application logs.
* Configuration files.
* Backups.
* Virtual machine images.

Storage systems provide mechanisms for organizing, retrieving, modifying, and protecting this information.

### 🖆 Data Storage Units

Storage capacity is measured using bits and bytes.

| Unit | Value |
|---|---:|
| Bit | 1 binary digit |
| Byte | 8 bits |
| Kilobyte (KB) | 1,000 bytes |
| Megabyte (MB) | 1,000 KB |
| Gigabyte (GB) | 1,000 MB |
| Terabyte (TB) | 1,000 GB |
| Petabyte (PB) | 1,000 TB |

Binary-based units use powers of 1,024.

| Unit | Value |
|---|---:|
| Kibibyte (KiB) | 1,024 bytes |
| Mebibyte (MiB) | 1,024 KiB |
| Gibibyte (GiB) | 1,024 MiB |
| Tebibyte (TiB) | 1,024 GiB |
| Pebibyte (PiB) | 1,024 TiB |

Storage manufacturers commonly advertise capacity using decimal units, while operating-system tools may display decimal or binary units depending on the platform and utility.

### 🖆 Storage Capacity

Storage capacity represents the amount of information a device or storage system can hold.

For example:

* A 256 GB SSD can store operating-system files and applications.
* A 2 TB HDD can store large collections of documents and media.
* A 20 TB storage array can support centralized data storage.

Actual usable capacity may be lower than advertised capacity because of unit conventions, partitioning, filesystem metadata, reserved space, and formatting.

### 🖆 Storage Performance

Storage performance describes how efficiently a device reads and writes data.

Important performance characteristics include:

| Metric | Description |
|---|---|
| Latency | Time required to complete an operation |
| Throughput | Amount of data transferred per unit of time |
| IOPS | Number of input/output operations per second |
| Access time | Time required to locate and access data |
| Queue depth | Number of pending storage operations |

Different workloads emphasize different performance characteristics.

For example, database workloads with many small random operations may depend heavily on IOPS and latency, while large media transfers may depend more on sequential throughput.

# 🗁 Storage Hierarchy

### 🖆 What Is Storage Hierarchy?

Storage hierarchy organizes storage technologies according to speed, capacity, cost, and persistence.

Faster storage is generally more expensive per unit of capacity and is therefore used closer to the processor.

### 🖆 Storage Hierarchy Levels

A simplified storage hierarchy is:

```mermaid
flowchart TD
    A["CPU Registers"] --> B["CPU Cache"]
    B --> C["Main Memory (RAM)"]
    C --> D["Persistent SSD Storage"]
    D --> E["HDD Storage"]
    E --> F["Network and Archival Storage"]
```

### 🖆 CPU Registers

Registers are small storage locations inside the processor.

They hold values currently needed by CPU instructions.

Characteristics:

* Extremely low latency.
* Very limited capacity.
* Volatile.
* Directly used during instruction execution.

### 🖆 CPU Cache

CPU cache stores frequently accessed instructions and data.

Common cache levels include:

* L1 cache.
* L2 cache.
* L3 cache.

Cache reduces the need to access slower main memory.

### 🖆 Main Memory

Random Access Memory (RAM) temporarily stores active programs and data.

Characteristics:

* Fast access.
* Directly accessible by the processor.
* Volatile.
* Larger than CPU cache.
* Smaller than typical persistent storage devices.

### 🖆 Secondary Storage

Secondary storage retains information even when the computer is powered off.

Examples include:

* Hard Disk Drives.
* Solid-State Drives.
* NVMe drives.
* USB storage devices.
* Memory cards.

### 🖆 Tertiary and Archival Storage

Archival storage is designed for long-term retention and large-scale data preservation.

Examples include:

* Magnetic tape libraries.
* Optical media.
* Cold cloud storage.
* Offline backup systems.

These technologies often prioritize capacity, durability, and cost over immediate access speed.

# 🗁 Types of Storage

### 🖆 Primary Storage

Primary storage refers to memory directly used by the processor during active execution.

Examples include:

* CPU registers.
* CPU cache.
* RAM.

Primary memory generally provides fast access but has limited capacity.

### 🖆 Secondary Storage

Secondary storage provides persistent data storage.

Examples include:

* HDDs.
* SATA SSDs.
* NVMe SSDs.
* USB flash drives.

It is commonly used for operating systems, applications, and user data.

### 🖆 Tertiary Storage

Tertiary storage is used for large-scale storage management and archival purposes.

Examples include:

* Tape libraries.
* Optical disc libraries.
* Automated archival systems.

### 🖆 Local Storage

Local storage is physically or logically attached to an individual computer.

Examples:

* Internal SSD.
* Internal HDD.
* External USB drive.
* Directly attached storage enclosure.

### 🖆 Network Storage

Network storage allows multiple systems to access shared storage resources through a network.

Examples:

* Network Attached Storage (NAS).
* Storage Area Network (SAN).
* Network file servers.
* Distributed storage systems.

# 🗁 Volatile and Non-Volatile Storage

### 🖆 Volatile Storage

Volatile storage loses its contents when power is removed.

Examples include:

* RAM.
* CPU cache.
* CPU registers.

Volatile memory is used for temporary processing and active workloads.

### 🖆 Non-Volatile Storage

Non-volatile storage retains information without continuous power.

Examples include:

* HDDs.
* SSDs.
* USB flash drives.
* ROM.
* Memory cards.

Non-volatile storage is commonly used for persistent operating-system and application data.

### 🖆 Comparison

| Feature | Volatile Storage | Non-Volatile Storage |
|---|---|---|
| Power required to retain data | Yes | No |
| Typical speed | Very high | Varies by technology |
| Persistence | Temporary | Persistent |
| Common examples | RAM, cache | SSD, HDD, flash |
| Primary purpose | Active processing | Long-term retention |

# 🗁 Storage Technologies

### 🖆 Magnetic Storage

Magnetic storage records information using magnetic changes on a storage medium.

Examples:

* Hard Disk Drives.
* Magnetic tape.

Advantages:

* High capacity.
* Relatively low cost per gigabyte.
* Suitable for backups and archival workloads.

Limitations:

* Mechanical components in HDDs.
* Higher latency than modern SSDs.
* Sensitivity to physical shock and mechanical wear.

### 🖆 Flash Storage

Flash storage uses non-volatile semiconductor memory to retain information.

Examples:

* SSDs.
* USB flash drives.
* SD cards.
* NVMe drives.

Advantages:

* No moving mechanical parts.
* Low access latency.
* Good random-access performance.
* Low power consumption in many implementations.

Limitations:

* Finite program/erase endurance.
* Performance varies by controller, flash type, and workload.
* Data retention can be affected by wear and environmental conditions.

### 🖆 Optical Storage

Optical storage uses laser-based technology to read and write information.

Examples:

* CD.
* DVD.
* Blu-ray.

Common applications include:

* Software distribution.
* Media storage.
* Offline archival copies.

### 🖆 Cloud Storage

Cloud storage provides remotely managed storage resources through network-based services.

Examples include:

* Object storage.
* Cloud block storage.
* Cloud file storage.
* Backup and archival services.

Cloud storage can provide scalability and geographic redundancy, depending on service configuration.

# 🗁 Storage Access Methods

### 🖆 Sequential Access

Sequential access processes data in a specific order.

A storage system may need to pass through preceding data before reaching the requested location.

Examples include:

* Magnetic tape.
* Sequential log processing.
* Sequential file reading.

### 🖆 Direct Access

Direct access allows a system to address a particular storage location without reading every preceding location.

Examples include:

* HDDs.
* SSDs.
* NVMe devices.

Direct access is particularly useful for databases and general-purpose filesystems.

### 🖆 Random Access

Random access allows data to be accessed at different locations without following a fixed sequential order.

RAM provides random access, and SSDs support efficient random storage operations.

The performance of random access depends on the underlying storage technology.

# 🗁 Storage Interfaces

### 🖆 SATA

Serial ATA (SATA) is an interface commonly used by HDDs and SATA SSDs.

Characteristics:

* Widely supported.
* Simple device integration.
* Common in desktop and laptop systems.
* Lower maximum throughput than modern PCIe-based NVMe devices.

### 🖆 SAS

Serial Attached SCSI (SAS) is commonly used in enterprise storage environments.

Characteristics:

* Enterprise-oriented design.
* Support for multi-device storage systems.
* Common in servers and storage arrays.
* Often used with enterprise HDDs and SSDs.

### 🖆 PCI Express

PCI Express (PCIe) is a high-speed interface used by many modern storage devices.

NVMe SSDs commonly communicate through PCIe.

### 🖆 NVMe

Non-Volatile Memory Express (NVMe) is a storage protocol designed for non-volatile memory devices connected through high-speed interfaces such as PCIe.

It supports:

* Multiple I/O queues.
* High queue depths.
* Efficient command processing.
* Low protocol overhead.

NVMe is a protocol, while PCIe is an interconnect interface.

### 🖆 USB

Universal Serial Bus (USB) provides connectivity for external storage devices.

Examples include:

* USB flash drives.
* External HDDs.
* External SSDs.
* Card readers.

Actual performance depends on the USB version, device controller, storage medium, and connection configuration.

# 🗁 Operating-System Storage Architecture

### 🖆 Storage Management Responsibilities

An operating system manages storage through several layers:

* Device detection.
* Device drivers.
* Block-device management.
* Partition management.
* Volume management.
* Filesystem management.
* Mounting and namespace integration.
* Access control.
* Storage I/O scheduling.
* Error reporting and monitoring.

### 🖆 Storage Architecture Overview

```mermaid
flowchart TD
    A["Applications"] --> B["System Calls"]
    B --> C["Filesystem"]
    C --> D["Volume and Block Layer"]
    D --> E["Device Driver"]
    E --> F["Storage Controller"]
    F --> G["Physical Storage Device"]
```

Applications generally interact with files through operating-system interfaces rather than directly controlling the physical storage device.

### 🖆 Block Storage

Block storage exposes data as addressable blocks.

Operating systems use block devices to manage storage at a lower level than ordinary files.

Examples include:

* Physical disks.
* SSDs.
* Logical volumes.
* Virtual block devices.

### 🖆 File Storage

File storage organizes information into named files and directories.

Applications commonly use file operations such as:

* Open.
* Read.
* Write.
* Rename.
* Delete.
* Close.

The filesystem translates these operations into lower-level storage requests.

### 🖆 Object Storage

Object storage organizes data as objects containing data, metadata, and identifiers.

It is commonly used in cloud environments, backup systems, and large-scale data platforms.

Object storage differs from traditional block and file storage in its data organization and access model.

# 🗁 Storage Reliability

### 🖆 Storage Failure

Storage devices can fail because of:

* Mechanical wear.
* Electronic component failure.
* Firmware defects.
* Power problems.
* Overheating.
* Physical damage.
* Flash memory wear.
* Controller failures.

### 🖆 Data Integrity

Data integrity means maintaining information without unintended corruption or modification.

Storage systems may use:

* Checksums.
* Error detection and correction.
* Journaling.
* Copy-on-write mechanisms.
* RAID.
* Replication.
* Regular backups.

### 🖆 Redundancy

Redundancy uses multiple storage components or copies to improve availability and fault tolerance.

Examples include:

* RAID arrays.
* Replicated storage.
* Mirrored volumes.
* Distributed storage systems.

Redundancy does not replace independent backups.

### 🖆 Backup and Recovery

A backup is a separate copy of data used for recovery.

A reliable backup strategy should consider:

* Backup frequency.
* Retention period.
* Recovery objectives.
* Off-site or isolated copies.
* Backup integrity.
* Restore testing.

# 🗁 Storage Administration Across Operating Systems

### 🖆 Linux Storage Overview

Linux represents many storage devices through block-device interfaces.

Common device paths include:

```text
/dev/sda
/dev/sdb
/dev/nvme0n1
/dev/nvme0n1p1
```

Inspect available block devices:

```bash
lsblk
```

Display filesystem capacity:

```bash
df -h
```

### 🖆 Windows Storage Overview

Windows uses disks, partitions, volumes, and drive letters or mount points.

Common volume paths include:

```text
C:\
D:\
E:\
```

List physical disks:

```powershell
Get-Disk
```

List volumes:

```powershell
Get-Volume
```

### 🖆 macOS Storage Overview

macOS uses disks, partitions, APFS containers, and volumes.

Common device paths include:

```text
/dev/disk0
/dev/disk1
/dev/disk2
```

List disks and partitions:

```bash
diskutil list
```

Display mounted filesystem capacity:

```bash
df -h
```

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Storage Devices

On Linux:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

On Windows:

```powershell
Get-Disk
Get-PhysicalDisk
```

On macOS:

```bash
diskutil list
```

Identify the system disk, additional storage devices, and available partitions.

### 🖆 Exercise: Inspect Storage Capacity

On Linux and macOS:

```bash
df -h
```

On Windows:

```powershell
Get-Volume
```

Record:

* Total capacity.
* Used capacity.
* Available capacity.
* Filesystem type.
* Mount point or drive letter.

### 🖆 Exercise: Compare Storage Technologies

Compare an HDD, SATA SSD, and NVMe SSD.

Evaluate:

* Sequential read throughput.
* Sequential write throughput.
* Random read performance.
* Random write performance.
* Access latency.
* Cost per gigabyte.
* Intended workload.

### 🖆 Exercise: Understand Storage Hierarchy

Identify examples of registers, cache, RAM, SSD, HDD, and archival storage.

Explain why each technology occupies its position in the storage hierarchy.

# 🗁 Key Takeaways

* Storage provides mechanisms for retaining and accessing digital information.
* Storage capacity is measured using bits, bytes, and larger units.
* Storage performance includes latency, throughput, IOPS, and access time.
* Storage hierarchy balances speed, capacity, and cost.
* Primary memory supports active processing, while secondary storage provides persistence.
* Volatile memory loses data when power is removed; non-volatile storage retains it.
* HDDs use magnetic storage, while SSDs use flash memory.
* SATA, SAS, PCIe, NVMe, and USB serve different storage connectivity requirements.
* Operating systems manage storage through device drivers, block layers, filesystems, and volume management.
* Redundancy, integrity checking, and backups contribute to storage reliability.
* Linux, Windows, and macOS provide different tools and interfaces for storage administration.
