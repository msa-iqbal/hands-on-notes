# Storage

Storage is a fundamental component of an operating system. It provides persistent and temporary locations for storing operating-system files, applications, user data, databases, and other information.

Operating systems manage storage devices, organize data, allocate disk space, mount filesystems, and control access to stored information.

This section covers storage fundamentals, disks, partitions, volumes, mounting, filesystems, and disk monitoring across Linux, Windows, and macOS.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Understand how computer storage works.
* Differentiate between primary memory and secondary storage.
* Identify common storage devices and interfaces.
* Understand disks, partitions, and volumes.
* Create and manage partitions.
* Understand logical volume management.
* Mount and unmount filesystems.
* Identify common filesystem types.
* Monitor disk capacity and performance.
* Diagnose common storage problems.
* Perform basic storage administration across operating systems.

# 🗁 Storage Curriculum

### 🖆 Storage Fundamentals

Understand storage concepts, storage hierarchies, capacity, performance, and the differences between volatile and persistent storage.

### 🖆 Disks

Learn about HDDs, SSDs, NVMe devices, storage interfaces, device identification, and disk health.

### 🖆 Partitions

Understand partition tables, partition types, partition creation, resizing, and management.

### 🖆 Volumes

Explore logical volumes, volume management, storage pools, and combining physical storage devices.

### 🖆 Mounting

Learn how operating systems make filesystems accessible through mount points, drive letters, and volume mounting mechanisms.

### 🖆 Filesystems

Study filesystem structures, allocation methods, journaling, metadata, and common filesystem formats.

### 🖆 Disk Monitoring

Monitor storage capacity, disk activity, I/O performance, filesystem health, and storage-related errors.

# 🗁 Operating-System Coverage

### 🖆 Linux

Topics include:

* Block devices and device identification.
* `lsblk`, `blkid`, and `fdisk`.
* Partition management.
* LVM and device mapper.
* Mounting and `/etc/fstab`.
* ext4, XFS, Btrfs, and other filesystems.
* `df`, `du`, `iostat`, and SMART monitoring.

### 🖆 Windows

Topics include:

* Physical disks and storage devices.
* Disk Management.
* DiskPart.
* MBR and GPT partitioning.
* Basic and dynamic disks.
* Storage Spaces.
* Drive letters and mount points.
* NTFS, ReFS, and exFAT.
* Performance and health monitoring.

### 🖆 macOS

Topics include:

* Physical disks and storage devices.
* Disk Utility.
* APFS containers and volumes.
* GUID Partition Map.
* Mounting and unmounting volumes.
* APFS and HFS+.
* Disk health and storage monitoring.

# 🗁 Practical Tools

### 🖆 Linux Tools

| Tool | Purpose |
|---|---|
| `lsblk` | List block devices |
| `blkid` | Display filesystem identifiers |
| `fdisk` | Manage disk partitions |
| `parted` | Manage partition tables |
| `df` | Display filesystem capacity |
| `du` | Analyze directory disk usage |
| `mount` | Mount filesystems |
| `umount` | Unmount filesystems |
| `findmnt` | Inspect mounted filesystems |
| `mkfs` | Create filesystems |
| `fsck` | Check and repair supported filesystems |
| `iostat` | Monitor storage I/O |
| `smartctl` | Inspect drive health information |

### 🖆 Windows Tools

| Tool | Purpose |
|---|---|
| Disk Management | Graphical disk administration |
| DiskPart | Command-line disk management |
| `Get-Disk` | List physical disks |
| `Get-Partition` | Inspect partitions |
| `Get-Volume` | Inspect volumes |
| `Get-PhysicalDisk` | Inspect physical storage devices |
| `Get-StoragePool` | Inspect storage pools |
| Resource Monitor | Monitor disk activity |
| Performance Monitor | Analyze storage performance |
| `chkdsk` | Check filesystem integrity |

### 🖆 macOS Tools

| Tool | Purpose |
|---|---|
| Disk Utility | Graphical disk administration |
| `diskutil` | Manage disks and volumes |
| `df` | Display filesystem capacity |
| `du` | Analyze directory disk usage |
| `mount` | Inspect mounted filesystems |
| `diskutil list` | List disks and partitions |
| `diskutil info` | Display disk information |
| `iostat` | Monitor I/O statistics |
| `fsck` | Check supported filesystems |

# 🗁 Recommended Learning Sequence

Follow the original curriculum order:

1. `01-storage-basics.md`
2. `02-disks.md`
3. `03-partitions.md`
4. `04-volumes.md`
5. `05-mounting.md`
6. `06-filesystems.md`
7. `07-disk-monitoring.md`

Each topic builds on the previous one, progressing from basic storage concepts to practical storage administration and monitoring.

# 🗁 Expected Outcome

By completing this section, you should be able to understand how operating systems manage persistent storage, identify and organize storage devices, work with partitions and volumes, configure filesystems, and monitor storage health and performance.
