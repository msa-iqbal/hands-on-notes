# Linux Disk Partitioning — Understanding and Managing Partitions

Disk partitioning is the process of dividing a physical storage device into separate logical sections called partitions.

Each partition can be used for a different purpose, such as:

* Operating system installation.
* User data storage.
* Boot files.
* Swap space.
* Application data.
* Backup storage.
* Recovery environments.

Linux supports several partitioning tools and partition-table formats. Understanding these concepts is essential for installing Linux, managing servers, configuring storage, and maintaining filesystems.

# 🗁 Understand Disk Partitions

A partition is a defined region of a storage device.

For example, a 500 GB disk might contain three partitions:

```text
/dev/sda
├── /dev/sda1    512 MB    EFI System Partition
├── /dev/sda2      2 GB    Boot partition
└── /dev/sda3  497.5 GB    Linux system partition
```

Each partition can be formatted with a filesystem or used for another storage purpose.

A partition is not itself a filesystem. Formatting a partition creates a filesystem inside it.

For example:

```text
Physical Disk
    │
    ├── Partition 1
    │      └── FAT32 filesystem
    │
    ├── Partition 2
    │      └── ext4 filesystem
    │
    └── Partition 3
           └── Swap area
```

# 🗁 Understand Partition Naming

Linux uses device-specific naming conventions.

For SATA and SCSI-style devices:

```text
/dev/sda
/dev/sda1
/dev/sda2
/dev/sda3
```

For NVMe devices:

```text
/dev/nvme0n1
/dev/nvme0n1p1
/dev/nvme0n1p2
```

For MMC devices:

```text
/dev/mmcblk0
/dev/mmcblk0p1
/dev/mmcblk0p2
```

The naming pattern depends on the underlying device type.

| Device | Partition |
|---|---|
| `/dev/sda` | `/dev/sda1` |
| `/dev/sdb` | `/dev/sdb1` |
| `/dev/nvme0n1` | `/dev/nvme0n1p1` |
| `/dev/mmcblk0` | `/dev/mmcblk0p1` |

# 🗁 Understand Partition Table Types

A partition table describes how partitions are organized on a disk.

The two major partition-table formats are:

* MBR (Master Boot Record).
* GPT (GUID Partition Table).

# 🗁 Understand MBR

MBR is a traditional partition-table format used by older PC systems.

Characteristics:

* Located in the first sector of a disk.
* Supports up to four primary partition entries.
* Allows one primary partition to act as an extended partition.
* Extended partitions can contain logical partitions.
* Commonly associated with legacy BIOS booting.
* Has a practical disk-size limitation of approximately 2 TiB when using traditional 512-byte logical sectors.

Example:

```text
/dev/sda
├── /dev/sda1    Primary partition
├── /dev/sda2    Primary partition
├── /dev/sda3    Extended partition
│   ├── /dev/sda5 Logical partition
│   └── /dev/sda6 Logical partition
└── /dev/sda4    Primary partition
```

The extended partition acts as a container for logical partitions.

MBR is still encountered on older systems and legacy installations.

# 🗁 Understand GPT

GPT is the modern partition-table format used by most contemporary systems.

Characteristics:

* Supports many partitions, depending on implementation and configuration.
* Uses globally unique identifiers for partitions.
* Supports disks larger than 2 TiB.
* Stores primary and backup partition-table information.
* Includes CRC checksums for detecting certain partition-table corruption.
* Commonly used with UEFI systems.

A typical GPT disk layout:

```text
/dev/sda
├── /dev/sda1    EFI System Partition
├── /dev/sda2    Linux filesystem
├── /dev/sda3    Linux swap
└── /dev/sda4    Linux data
```

GPT is generally the preferred choice for modern installations.

# 🗁 Compare MBR and GPT

| Feature | MBR | GPT |
|---|---|---|
| Partition entries | Four primary entries | Usually 128 by default on common implementations |
| Extended partitions | Supported | Not required |
| Logical partitions | Supported through extended partition | Not used |
| Large disk support | Traditionally limited to approximately 2 TiB with 512-byte sectors | Supports much larger disks |
| Backup partition table | No standard backup copy | Backup GPT structures |
| Integrity checks | Limited | CRC checksums |
| Modern UEFI support | Limited or configuration-dependent | Standard choice |
| Modern recommendation | Legacy compatibility | Preferred for modern systems |

The exact partition-count limit for GPT depends on the operating system and partitioning implementation.

# 🗁 Inspect Partition Tables

Use `fdisk` to inspect disk partition information.

List partition tables:

```bash
sudo fdisk -l
```

Inspect a specific disk:

```bash
sudo fdisk -l /dev/sda
```

Use `parted` to inspect partition information:

```bash
sudo parted -l
```

Display the partition-table type:

```bash
sudo parted /dev/sda print
```

You may see:

```text
Partition Table: gpt
```

or:

```text
Partition Table: msdos
```

The `msdos` label represents the traditional MBR partition-table format in GNU Parted.

# 🗁 Understand Partition Types

Partitions can be assigned types that describe their intended use.

Common GPT partition types include:

| Partition type | Purpose |
|---|---|
| EFI System Partition | Stores UEFI boot files |
| Linux filesystem | General Linux filesystem partition |
| Linux swap | Swap area |
| Linux LVM | Physical volume for LVM |
| Linux RAID | Linux software RAID member |

Common MBR partition types include:

* Primary partitions.
* Extended partitions.
* Logical partitions.
* Type identifiers for particular uses.

Partition types are metadata. They do not automatically create a filesystem or configure the operating system to use the partition.

# 🗁 Understand EFI System Partitions

An EFI System Partition (ESP) is a special partition used by UEFI firmware to locate bootloader applications.

Typical characteristics:

* Uses a FAT filesystem, commonly FAT32.
* Has the EFI System Partition type.
* Stores bootloader files.
* Is commonly mounted at `/boot/efi` on Linux installations.

Example:

```text
/dev/sda1
```

Inspect the partition:

```bash
lsblk -f
```

Check its mount point:

```bash
findmnt /boot/efi
```

Inspect its contents:

```bash
ls -la /boot/efi
```

A system using legacy BIOS booting does not normally require an EFI System Partition.

# 🗁 Understand Partition Alignment

Partition alignment determines how partition boundaries relate to underlying storage geometry and block sizes.

Proper alignment can improve storage efficiency and avoid unnecessary read-modify-write operations.

Modern partitioning tools generally align partitions to suitable boundaries by default.

A common alignment boundary is 1 MiB.

Inspect partition boundaries with:

```bash
sudo parted /dev/sda unit MiB print
```

Example:

```text
Number  Start    End      Size
 1      1.00MiB  513MiB   512MiB
 2      513MiB   2561MiB  2048MiB
```

For modern SSDs, NVMe devices, and advanced-format disks, correct alignment is important.

# 🗁 Understand Partitioning Tools

Linux provides several utilities for partition management.

| Tool | Purpose |
|---|---|
| `fdisk` | Interactive partition management |
| `parted` | Partition-table and partition management |
| `gdisk` | GPT-focused partition management |
| `sgdisk` | Scriptable GPT management |
| `lsblk` | Display block-device layout |
| `blkid` | Identify filesystems and UUIDs |
| `partprobe` | Inform the kernel about partition-table changes |

Install common partitioning tools on Ubuntu:

```bash
sudo apt update
sudo apt install fdisk parted gdisk
```

The `lsblk` utility is normally provided by the `util-linux` package.

# 🗁 Create a GPT Partition Table with Parted

The following example demonstrates creating a new GPT partition table on a dedicated, empty test disk.

First identify the correct device:

```bash
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,MOUNTPOINTS
```

Assume the test disk is:

```text
/dev/sdb
```

Inspect it:

```bash
sudo parted /dev/sdb print
```

Create a GPT partition table:

```bash
sudo parted /dev/sdb mklabel gpt
```

Create a primary Linux partition occupying the remaining disk space:

```bash
sudo parted /dev/sdb mkpart primary ext4 1MiB 100%
```

Display the updated partition table:

```bash
sudo parted /dev/sdb print
```

Refresh the kernel's partition information:

```bash
sudo partprobe /dev/sdb
```

Verify the new partition:

```bash
lsblk /dev/sdb
```

The partition may appear as:

```text
/dev/sdb1
```

Creating a partition does not format it. Filesystem creation is a separate operation.

**Important:** `mklabel` replaces the existing partition table. Existing partition information can become inaccessible. Never run it against a disk containing data you intend to preserve.

# 🗁 Create a Partition with fdisk

`fdisk` provides an interactive interface for managing partition tables.

Open the test disk:

```bash
sudo fdisk /dev/sdb
```

Display available commands:

```text
m
```

Display the existing partition table:

```text
p
```

Create a new partition:

```text
n
```

Select the partition type and number when prompted.

Specify the first and last sectors, or accept suitable defaults.

Display the resulting layout:

```text
p
```

Write the changes:

```text
w
```

Exit without saving changes:

```text
q
```

The exact prompts depend on the disk's partition-table format and existing layout.

After writing changes, inspect the disk:

```bash
lsblk /dev/sdb
```

If necessary, refresh partition information:

```bash
sudo partprobe /dev/sdb
```

# 🗁 Create a GPT Partition with gdisk

`gdisk` is a GPT-focused interactive partitioning utility.

Open a disk:

```bash
sudo gdisk /dev/sdb
```

Display the current partition table:

```text
p
```

Create a new partition:

```text
n
```

Follow the prompts to choose:

* Partition number.
* First sector.
* Last sector.
* Partition type.

Display the updated layout:

```text
p
```

Write changes:

```text
w
```

Confirm when prompted.

For inspection without entering interactive mode:

```bash
sudo gdisk -l /dev/sdb
```

# 🗁 Understand Partition Size Units

Partitioning tools accept different size formats.

Common units include:

| Unit | Meaning |
|---|---|
| `KiB` | Kibibyte |
| `MiB` | Mebibyte |
| `GiB` | Gibibyte |
| `KB` | Kilobyte |
| `MB` | Megabyte |
| `GB` | Gigabyte |
| `%` | Percentage of available disk space |
| Sector | Device logical sector |

For example:

```bash
sudo parted /dev/sdb mkpart primary ext4 1MiB 20GiB
```

This creates a partition spanning the specified boundaries, provided the disk has sufficient capacity.

Use consistent units when inspecting and configuring partitions.

# 🗁 Understand Partition Resizing

Partition resizing changes the boundaries of an existing partition.

It requires careful coordination between the partition table and the filesystem.

For a filesystem to grow, the underlying partition must provide sufficient space.

For shrinking, the filesystem must first be reduced safely before reducing the partition boundary.

Different filesystems have different resizing capabilities.

Examples:

* ext4 can be grown while mounted in supported circumstances.
* ext4 shrinking requires it to be unmounted.
* XFS supports growth but does not support shrinking.

Inspect the existing layout:

```bash
lsblk -f
```

Inspect the filesystem:

```bash
df -hT
```

Use filesystem-specific resizing tools and procedures rather than treating partition resizing as a single operation.

# 🗁 Understand Kernel Partition Table Updates

After modifying a partition table, the kernel must recognize the new layout.

Use:

```bash
sudo partprobe /dev/sdb
```

Alternatively:

```bash
sudo partx -u /dev/sdb
```

Inspect the result:

```bash
lsblk /dev/sdb
```

If the device is busy or partitions are mounted, the kernel may not be able to update its current view immediately.

In such cases, unmounting affected filesystems or rebooting may be necessary.

Do not assume that a successful partition-table write means every running process has adopted the new layout.

# 🗁 Understand Partition UUIDs and PARTUUIDs

Linux provides identifiers for filesystems and partitions.

A filesystem UUID identifies a filesystem.

A PARTUUID identifies a partition in the partition table.

Inspect both:

```bash
sudo blkid
```

Display identifiers with `lsblk`:

```bash
lsblk -o NAME,FSTYPE,UUID,PARTUUID,LABEL
```

Example:

```text
NAME   FSTYPE UUID        PARTUUID
sdb1   ext4   a1b2-c3d4   12345678-01
```

These identifiers serve different purposes.

| Identifier | Identifies |
|---|---|
| UUID | Filesystem |
| PARTUUID | Partition-table entry |

UUIDs are commonly used in filesystem mounting configuration, while PARTUUIDs can be used in boot and partition-related configuration.

# 🗁 Understand Swap Partitions

A swap partition is a dedicated disk area that Linux can use as swap space.

Swap can support memory management by providing backing storage for memory pages.

A partition intended for swap must be initialized as swap before activation.

Inspect current swap devices:

```bash
swapon --show
```

Display memory and swap usage:

```bash
free -h
```

A swap partition can be initialized using:

```bash
sudo mkswap /dev/sdb2
```

Activate it:

```bash
sudo swapon /dev/sdb2
```

Deactivate it:

```bash
sudo swapoff /dev/sdb2
```

The commands above modify or activate the selected partition. Confirm the target device before using them.

Detailed swap configuration belongs to the broader storage and memory-management topics.

# 🗁 Understand Partition and Filesystem Differences

A partition is a storage boundary. A filesystem organizes data inside a storage area.

For example:

```text
/dev/sdb
    │
    └── /dev/sdb1
            │
            └── ext4 filesystem
                    │
                    └── /data
```

The general workflow is:

1. Identify a disk.
2. Create a partition table if required.
3. Create partitions.
4. Create filesystems or initialize other storage structures.
5. Mount filesystems.
6. Configure persistent mounting when needed.

Useful commands:

```bash
lsblk
sudo fdisk -l
sudo blkid
findmnt
```

Filesystem creation and mounting are covered in their dedicated topics.

# 🗁 Troubleshoot Partitioning Problems

| Problem | Possible cause | Investigation |
|---|---|---|
| Partition does not appear | Kernel has not refreshed its partition information | Run `partprobe` and inspect `lsblk` |
| Disk reports busy | A partition is mounted or in use | Inspect `findmnt` and active processes |
| No free space available | Existing partitions occupy the disk | Inspect the partition table |
| Partition boundaries are unexpected | Incorrect size units or start/end values | Inspect with `parted print` |
| Partition table is not recognized | Corruption or unsupported layout | Inspect with `fdisk -l` and `parted` |
| Filesystem cannot be created | Wrong device or partition is busy | Inspect `lsblk -f` and mount status |
| GPT backup table warning | Backup GPT metadata is misplaced or inconsistent | Inspect using `gdisk` |
| Partition cannot be resized | Filesystem or mounted-state limitation | Check filesystem-specific resizing support |

Useful diagnostic commands:

```bash
lsblk -f
```

```bash
sudo fdisk -l
```

```bash
sudo parted -l
```

```bash
sudo blkid
```

```bash
findmnt
```

```bash
sudo journalctl -k -n 100
```

# 🗁 Understand Partitioning Best Practices

* Prefer GPT for modern systems unless legacy compatibility requires MBR.
* Identify the physical disk before modifying its partition table.
* Verify disk model, serial number, and capacity.
* Back up important data before partition changes.
* Use appropriate partition alignment.
* Understand the difference between a partition and a filesystem.
* Avoid changing mounted or actively used partitions.
* Use filesystem-specific tools for resizing.
* Prefer UUIDs or other persistent identifiers for configuration.
* Keep an appropriate partition layout for the system's workload.
* Verify partition-table changes with `lsblk` and `fdisk -l`.
* Maintain a recovery plan before modifying boot-related partitions.

# 🗁 Practical Exercises

**Exercise: Inspect existing partitions**

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Identify physical disks, partitions, and mounted filesystems.

**Exercise: Identify partition-table formats**

```bash
sudo fdisk -l
```

Determine whether your disks use GPT or MBR.

**Exercise: Inspect a partition table with Parted**

```bash
sudo parted -l
```

Identify partition boundaries and partition types.

**Exercise: Inspect UUIDs and PARTUUIDs**

```bash
sudo blkid
```

Compare filesystem UUIDs with partition identifiers.

**Exercise: Create a GPT partition table in a virtual machine**

Attach a dedicated empty virtual disk.

Identify it:

```bash
lsblk
```

Create a GPT table on the test disk:

```bash
sudo parted /dev/sdb mklabel gpt
```

Create a partition:

```bash
sudo parted /dev/sdb mkpart primary ext4 1MiB 100%
```

Refresh and verify:

```bash
sudo partprobe /dev/sdb
lsblk /dev/sdb
```

**Exercise: Create a partition using fdisk**

Use another empty virtual disk and practice the interactive commands:

```bash
sudo fdisk /dev/sdc
```

Practice displaying, creating, and writing a partition table.

**Exercise: Compare partitioning tools**

Inspect the same test disk with:

```bash
sudo fdisk -l /dev/sdb
sudo parted /dev/sdb print
sudo gdisk -l /dev/sdb
```

Compare the information returned by each utility.

**Exercise: Inspect swap configuration**

```bash
swapon --show
free -h
```

Identify active swap devices and their sizes.

# 🗁 Knowledge Check

1. What is a disk partition?
2. What is the difference between a physical disk and a partition?
3. What is the purpose of a partition table?
4. What are MBR and GPT?
5. How many primary partition entries does traditional MBR support?
6. What is an extended partition?
7. What is the purpose of logical partitions?
8. Why is GPT preferred for many modern systems?
9. What is an EFI System Partition?
10. What is partition alignment?
11. Which command displays partition-table information?
12. What is the difference between `fdisk` and `parted`?
13. What does `partprobe` do?
14. What is the difference between UUID and PARTUUID?
15. Does creating a partition automatically create a filesystem?
16. What is a swap partition?
17. Why should active partitions be handled carefully?
18. What can prevent the kernel from recognizing a partition-table change?
19. Why should disk identity be verified before partitioning?
20. What is the recommended partition-table format for most modern installations?

# 🗁 Key Takeaways

* Partitioning divides a storage device into logical sections.
* MBR and GPT are the two major partition-table formats.
* GPT is generally preferred for modern systems.
* Traditional MBR supports four primary partition entries and uses extended partitions for additional logical partitions.
* Linux uses different device-naming conventions for SATA, NVMe, and MMC storage.
* `fdisk`, `parted`, and `gdisk` are common partitioning utilities.
* `lsblk` and `blkid` help inspect storage layouts and identifiers.
* An EFI System Partition stores UEFI bootloader files.
* Partition alignment helps maintain efficient storage access.
* Creating a partition does not automatically create a filesystem.
* `partprobe` helps update the kernel's partition information.
* UUID and PARTUUID provide persistent storage identifiers.
* Partition modifications require careful verification and backups.
