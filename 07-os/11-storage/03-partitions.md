# Disk Partitions

A disk partition is a logically defined region of a physical storage device. Partitioning divides a disk into separate areas that an operating system can manage independently.

Partitions are commonly used to organize operating-system files, application data, user files, recovery environments, and other storage resources.

Understanding partitioning is essential for operating-system installation, dual boot configurations, storage administration, filesystem management, and disk troubleshooting.

# 🗁 Partition Fundamentals

### 🖆 What Is a Partition?

A partition is a contiguous or logically defined range of addressable storage blocks on a disk.

A partition table records information about the partitions, including their starting locations, sizes, and types.

For example, a 1 TB disk might contain:

| Partition | Size | Purpose |
|---|---:|---|
| EFI System Partition | 512 MB | Boot files |
| System partition | 150 GB | Operating system |
| Data partition | 600 GB | User files |
| Recovery partition | 1 GB | Recovery environment |
| Unallocated space | Remaining | Available for future use |

The exact layout depends on the operating system, firmware mode, and installation configuration.

### 🖆 Why Partition a Disk?

Partitioning provides several benefits:

* Separate operating-system files from user data.
* Support multiple operating systems.
* Create dedicated boot and recovery areas.
* Organize storage by workload.
* Apply different filesystems.
* Manage storage allocation independently.
* Simplify certain backup and recovery operations.

Partitioning does not automatically provide data redundancy or backup protection.

### 🖆 Partition and Filesystem

A partition and a filesystem are different concepts.

* A partition defines a region of storage.
* A filesystem organizes files and directories within a storage region.

A partition may contain a filesystem, swap space, encrypted storage, or another storage structure.

A disk can also contain filesystem data without a traditional partition table, depending on the storage configuration.

### 🖆 Partitioning Architecture

```mermaid
flowchart TD
    A["Physical Disk"] --> B["Partition Table"]
    B --> C["Partition 1"]
    B --> D["Partition 2"]
    B --> E["Partition 3"]
    C --> F["Filesystem"]
    D --> G["Filesystem"]
    E --> H["Swap or Other Data"]
```

# 🗁 Partition Table Types

### 🖆 What Is a Partition Table?

A partition table stores metadata describing how a disk is divided into partitions.

It allows firmware, bootloaders, and operating systems to identify partition boundaries and types.

The two most common partition table formats are:

* Master Boot Record (MBR).
* GUID Partition Table (GPT).

### 🖆 Master Boot Record (MBR)

MBR is an older partitioning scheme traditionally associated with BIOS-based systems.

Its partition table is stored in the first sector of the disk.

Characteristics:

* Uses a legacy partition table structure.
* Supports up to four primary partition entries.
* Supports extended partitions containing logical partitions.
* Commonly uses 32-bit sector addressing.
* Has a practical maximum disk size of approximately 2 TiB when using 512-byte logical sectors.

### 🖆 MBR Partition Types

MBR supports three commonly discussed partition categories.

**Primary partition**

A primary partition is directly described by one of the four partition table entries.

**Extended partition**

An extended partition acts as a container for logical partitions.

It occupies one of the four MBR partition entries.

**Logical partition**

A logical partition exists inside an extended partition.

Logical partitions allow an MBR disk to contain more than four usable partitions.

### 🖆 MBR Layout

```mermaid
flowchart TD
    A["MBR Disk"] --> B["Partition Entry 1"]
    A --> C["Partition Entry 2"]
    A --> D["Partition Entry 3"]
    A --> E["Partition Entry 4"]
    E --> F["Extended Partition"]
    F --> G["Logical Partition 1"]
    F --> H["Logical Partition 2"]
    F --> I["Logical Partition 3"]
```

The extended partition itself occupies one of the four primary partition table entries.

### 🖆 GUID Partition Table (GPT)

GPT is a modern partitioning scheme commonly used with UEFI-based systems.

It uses globally unique identifiers to identify partitions and partition types.

Characteristics:

* Supports many partitions.
* Uses 64-bit logical block addressing.
* Supports very large storage devices.
* Stores primary and backup partition metadata.
* Includes CRC checksums for partition metadata.
* Supports partition type GUIDs.

The practical partition count depends on the operating system and implementation. Many common systems use 128 partition entries by default.

### 🖆 GPT Structure

A simplified GPT disk layout:

```text
+----------------------------------+
| Protective MBR                   |
+----------------------------------+
| Primary GPT Header                |
+----------------------------------+
| Primary Partition Entry Array     |
+----------------------------------+
| Partition 1                       |
+----------------------------------+
| Partition 2                       |
+----------------------------------+
| Partition 3                       |
+----------------------------------+
| Remaining Disk Space              |
+----------------------------------+
| Backup Partition Entry Array      |
+----------------------------------+
| Backup GPT Header                 |
+----------------------------------+
```

The backup GPT structures are stored near the end of the disk.

### 🖆 MBR vs GPT

| Feature | MBR | GPT |
|---|---|---|
| Partition metadata | Legacy structure | GUID-based structure |
| Typical firmware association | BIOS | UEFI |
| Standard partition entries | 4 primary entries | Commonly 128 |
| Large disk support | Limited | Very large |
| Backup metadata | No standard backup table | Backup header and entries |
| Integrity checks | Limited | CRC checksums |
| Modern system suitability | Legacy compatibility | Preferred for modern systems |

GPT is generally preferred for modern systems, particularly when using UEFI firmware.

# 🗁 Partition Types and Purposes

### 🖆 EFI System Partition

The EFI System Partition (ESP) stores bootloader files used by UEFI firmware.

Typical characteristics:

* Uses a FAT-based filesystem.
* Has the EFI System Partition type GUID.
* Contains bootloader directories.
* Is shared by compatible operating systems in multi-boot environments.

A typical Linux directory structure inside an ESP may include:

```text
EFI/
    BOOT/
    ubuntu/
    fedora/
    Microsoft/
        Boot/
```

### 🖆 System Partition

The system partition contains operating-system files.

Its contents depend on the operating system.

Examples include:

* Linux root filesystem.
* Windows system volume.
* macOS system and data storage structures.

### 🖆 Recovery Partition

A recovery partition stores recovery tools or system recovery resources.

It may be used for:

* Operating-system repair.
* Startup recovery.
* System reset.
* Recovery environment booting.

### 🖆 Swap Partition

Linux can use a dedicated partition as swap space.

Swap provides disk-backed memory support when physical RAM is insufficient or when configured for specific memory-management requirements.

Example swap activation:

```bash
sudo mkswap /dev/sda3
sudo swapon /dev/sda3
```

A swap partition is not a filesystem intended for ordinary files and directories.

### 🖆 Data Partition

A data partition separates user or application data from operating-system storage.

Common examples include:

* Documents.
* Media files.
* Application data.
* Database storage.
* Development projects.

### 🖆 Reserved Partitions

Some operating systems create partitions for boot metadata, recovery, or other platform-specific requirements.

Avoid deleting unfamiliar system partitions without understanding their purpose.

# 🗁 Partition Alignment

### 🖆 What Is Partition Alignment?

Partition alignment ensures that partition boundaries align appropriately with the underlying storage device's physical or internal allocation units.

Correct alignment can improve storage efficiency and performance.

### 🖆 Why Alignment Matters

Misaligned partitions can cause additional internal operations, particularly on devices with larger physical sectors or flash storage allocation units.

Proper alignment helps:

* Reduce unnecessary read-modify-write operations.
* Improve storage efficiency.
* Support optimal SSD behavior.
* Improve compatibility with modern storage devices.

### 🖆 Logical and Physical Sector Sizes

A storage device may report:

* Logical sector size.
* Physical sector size.

Common sector sizes include:

| Sector size | Description |
|---|---|
| 512 bytes | Traditional logical sector size |
| 4096 bytes | Common physical sector size |

Some devices use 512-byte logical sectors while internally using 4096-byte physical sectors. This is commonly known as 512e.

Other devices expose 4096-byte logical and physical sectors, commonly known as 4Kn.

### 🖆 Inspect Sector Sizes on Linux

```bash
lsblk -o NAME,LOG-SEC,PHY-SEC
```

Inspect a specific device:

```bash
sudo blockdev --getss /dev/sda
sudo blockdev --getpbsz /dev/sda
```

# 🗁 Linux Partition Management

### 🖆 Identify Available Disks

List block devices:

```bash
lsblk
```

Display disk and partition information:

```bash
sudo fdisk -l
```

Display filesystem identifiers:

```bash
sudo blkid
```

### 🖆 Inspect Partition Tables

Inspect an individual disk:

```bash
sudo fdisk -l /dev/sda
```

Use `parted`:

```bash
sudo parted /dev/sda print
```

### 🖆 Create Partitions with fdisk

Start the interactive partition editor:

```bash
sudo fdisk /dev/sdb
```

Common interactive commands:

| Command | Purpose |
|---|---|
| `p` | Print partition table |
| `n` | Create a partition |
| `d` | Delete a partition |
| `t` | Change partition type |
| `w` | Write changes and exit |
| `q` | Quit without saving |

Example workflow:

```text
p
n
p
1
<Enter>
+10G
p
w
```

This example creates a 10 GiB partition in an available region of an MBR disk.

The interactive prompts and available partition types depend on the partition table.

### 🖆 Create GPT Partitions with fdisk

Open a disk:

```bash
sudo fdisk /dev/sdb
```

Create a new GPT partition table:

```text
g
```

Create a partition:

```text
n
```

Accept or specify the partition number, first sector, and last sector.

Inspect the proposed layout:

```text
p
```

Write the changes:

```text
w
```

Creating a new partition table replaces existing partition metadata. It must not be performed on a disk containing data that needs to be preserved.

### 🖆 Create Partitions with parted

Start the interactive interface:

```bash
sudo parted /dev/sdb
```

Create a GPT partition table:

```text
mklabel gpt
```

Create a partition:

```text
mkpart primary ext4 1MiB 10GiB
```

Display the partition layout:

```text
print
```

Exit:

```text
quit
```

The partition type name in a `mkpart` command is descriptive in this context; creating the partition does not itself format it with that filesystem.

### 🖆 Format a Linux Partition

After creating a partition, create a filesystem if one is required.

For ext4:

```bash
sudo mkfs.ext4 /dev/sdb1
```

For XFS:

```bash
sudo mkfs.xfs /dev/sdb1
```

For FAT32:

```bash
sudo mkfs.fat -F 32 /dev/sdb1
```

Formatting creates filesystem structures and can destroy existing data.

### 🖆 Verify Partition Changes

Ask the kernel to reread the partition table where supported:

```bash
sudo partprobe /dev/sdb
```

List the updated layout:

```bash
lsblk -f
```

Inspect filesystem metadata:

```bash
sudo blkid /dev/sdb1
```

# 🗁 Windows Partition Management

### 🖆 Disk Management

Disk Management is the graphical Windows utility for managing disks, partitions, and volumes.

Open it:

```powershell
diskmgmt.msc
```

Common operations include:

* Initialize disks.
* Create partitions.
* Format volumes.
* Extend volumes.
* Shrink volumes.
* Assign drive letters.
* Change drive letters.
* Delete volumes.

### 🖆 Inspect Disks with PowerShell

List physical disks:

```powershell
Get-Disk
```

Display partition information:

```powershell
Get-Partition
```

List volumes:

```powershell
Get-Volume
```

Inspect a specific disk:

```powershell
Get-Disk -Number 1 | Format-List *
```

### 🖆 Initialize a Disk

Inspect disks:

```powershell
Get-Disk
```

Initialize an appropriate uninitialized disk:

```powershell
Initialize-Disk -Number 1 -PartitionStyle GPT
```

This operation writes partition metadata to the selected disk. Confirm the disk number and its contents before proceeding.

### 🖆 Create a Partition

Create a partition using available space:

```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
```

Create a partition with a specified size:

```powershell
New-Partition -DiskNumber 1 -Size 20GB -DriveLetter E
```

### 🖆 Format a Partition

Format the new volume:

```powershell
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel Data
```

Formatting creates a filesystem and may destroy existing data.

### 🖆 Resize a Partition

Inspect supported size information:

```powershell
Get-PartitionSupportedSize -DriveLetter E
```

Resize a partition:

```powershell
Resize-Partition -DriveLetter E -Size 50GB
```

The requested size must fall within the supported range, and filesystem and partition constraints must permit the operation.

### 🖆 DiskPart

DiskPart is a command-line utility for managing Windows disks and partitions.

Start DiskPart:

```powershell
diskpart
```

Common commands:

```text
list disk
select disk 1
list partition
list volume
```

Create a partition:

```text
create partition primary size=20480
```

The size is specified in megabytes.

Assign a drive letter:

```text
assign letter=E
```

Exit:

```text
exit
```

Always verify the selected disk before executing modification commands.

# 🗁 macOS Partition Management

### 🖆 Disk Utility

Disk Utility is the graphical macOS application for managing storage devices, partitions, and volumes.

Open it:

```bash
open -a "Disk Utility"
```

Common operations include:

* Inspect physical disks.
* View partition layouts.
* Erase storage devices.
* Create partitions.
* Manage APFS containers and volumes.
* Run supported filesystem checks.

### 🖆 Identify Disks

List all disks:

```bash
diskutil list
```

Inspect a disk:

```bash
diskutil info disk0
```

### 🖆 Create a Partition Layout

The following command illustrates creating a GPT partition layout with two partitions:

```bash
diskutil partitionDisk /dev/diskN GPT \
  ExFAT Data 100G \
  ExFAT Backup R
```

Replace `/dev/diskN` with the correct target device.

This operation repartitions the selected disk and can destroy its existing contents.

### 🖆 Create an APFS Container and Volume

APFS is commonly used on modern macOS installations.

Create an APFS container from a suitable physical partition:

```bash
diskutil apfs createContainer /dev/diskNsX
```

Create an APFS volume inside the resulting container:

```bash
diskutil apfs addVolume diskY APFS Data
```

Replace the example identifiers with those returned by the actual commands.

APFS containers and volumes use a different storage model from traditional fixed-size partitions. Multiple APFS volumes can share available container space.

### 🖆 Inspect APFS Containers

List APFS containers and volumes:

```bash
diskutil apfs list
```

Inspect a specific APFS volume:

```bash
diskutil info diskYsZ
```

# 🗁 Partition Resizing

### 🖆 What Is Partition Resizing?

Partition resizing changes the size of an existing partition.

It can involve:

* Shrinking a partition.
* Expanding a partition.
* Moving partition boundaries.
* Adjusting the filesystem.
* Updating partition metadata.

### 🖆 Shrinking a Partition

Shrinking reduces the allocated partition size.

Possible uses include:

* Creating space for another operating system.
* Creating an additional data partition.
* Reorganizing disk allocation.
* Reducing an oversized volume.

The filesystem must support shrinking, and enough free space must exist within the partition.

### 🖆 Expanding a Partition

Expanding increases the allocated partition size.

Common requirements include:

* Available adjacent unallocated space.
* A supported partitioning scheme.
* Filesystem support for expansion.
* Compatible storage-management tools.

### 🖆 Filesystem and Partition Resizing

Partition resizing and filesystem resizing are related but separate operations.

The filesystem must fit within the partition boundaries.

When shrinking, the filesystem generally needs to be reduced before the partition boundary is moved inward.

When expanding, the partition may need to be enlarged before the filesystem is expanded.

The correct sequence depends on the filesystem and management tool.

# 🗁 Partitioning and Boot Systems

### 🖆 BIOS and MBR

Traditional BIOS-based systems commonly use MBR partitioning.

The firmware loads boot code from the boot device, and the bootloader continues the operating-system startup process.

### 🖆 UEFI and GPT

Modern UEFI systems commonly use GPT partitioning.

UEFI firmware identifies an EFI System Partition and loads an appropriate EFI executable.

### 🖆 EFI System Partition Requirements

An EFI System Partition should:

* Use a supported FAT filesystem.
* Have the appropriate partition type.
* Contain valid bootloader files.
* Be accessible to system firmware.

Multiple operating systems may use the same ESP, provided their bootloader directories and configurations are managed correctly.

### 🖆 Multi-Boot Partitioning

Multi-boot systems may contain separate partitions for different operating systems.

A simplified layout:

```text
Physical Disk
    |
    +-- EFI System Partition
    |
    +-- Windows Partition
    |
    +-- Linux Root Partition
    |
    +-- Linux Home Partition
    |
    +-- Shared Data Partition
```

Bootloader configuration determines which operating system starts.

# 🗁 Partition Troubleshooting

### 🖆 Partition Not Detected

Possible causes:

* Partition table corruption.
* Unsupported partition type.
* Kernel has not reread the partition table.
* Device connection problems.
* Driver or controller issues.

Inspect the disk:

```bash
sudo fdisk -l
```

Inspect block devices:

```bash
lsblk
```

### 🖆 Incorrect Partition Size

Possible causes:

* Unallocated space.
* Filesystem size differs from partition size.
* Partition resizing was incomplete.
* Storage management metadata is inconsistent.

Inspect partition and filesystem information:

```bash
lsblk -f
df -h
```

### 🖆 Cannot Extend Partition

Possible causes:

* No adjacent unallocated space.
* Unsupported filesystem operation.
* Partition table constraints.
* Filesystem errors.
* Active or locked volume.

Inspect the partition layout before making changes.

### 🖆 Partition Table Errors

Possible causes:

* Interrupted partitioning operations.
* Corrupted metadata.
* Incorrect disk selection.
* Hardware problems.

GPT provides backup partition metadata and checksums that can help identify certain metadata problems.

Do not recreate a partition table blindly when existing data must be recovered.

# 🗁 Partitioning Best Practices

### 🖆 Verify the Target Disk

Always identify the correct physical disk before modifying partitions.

Useful Linux commands:

```bash
lsblk -o NAME,MODEL,SIZE,TYPE,MOUNTPOINTS
sudo fdisk -l
```

### 🖆 Maintain Backups

Back up important information before:

* Creating a new partition table.
* Deleting a partition.
* Formatting a partition.
* Resizing a partition.
* Converting MBR to GPT.

### 🖆 Prefer GPT for Modern Systems

Use GPT for modern UEFI-based installations unless compatibility requirements dictate otherwise.

### 🖆 Plan Partition Sizes

Consider:

* Operating-system requirements.
* Application storage needs.
* User data growth.
* Backup requirements.
* Recovery space.
* Future expansion.

### 🖆 Avoid Unnecessary Partitions

Excessive partitioning can complicate storage management.

Use separate partitions when they provide a clear operational or security benefit.

### 🖆 Preserve System Partitions

Do not delete EFI, recovery, or manufacturer-specific partitions without understanding their purpose.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect a Disk Partition Table

On Linux:

```bash
lsblk -f
sudo fdisk -l
sudo parted -l
```

On Windows:

```powershell
Get-Disk
Get-Partition
Get-Volume
```

On macOS:

```bash
diskutil list
diskutil apfs list
```

Record:

* Disk identifier.
* Partition table type.
* Number of partitions.
* Partition sizes.
* Filesystem types.
* Mount points or drive letters.
* Unallocated space.

### 🖆 Exercise: Create a Partition in a Virtual Disk

Create a virtual disk using a hypervisor or virtual machine manager.

Inside the virtual machine:

1. Identify the virtual disk.
2. Inspect its partition table.
3. Create a GPT partition table.
4. Create a partition.
5. Format the partition.
6. Verify the filesystem.
7. Mount or assign a drive letter.
8. Confirm available capacity.

### 🖆 Exercise: Compare MBR and GPT

Create two disposable virtual disks.

Initialize one using MBR and the other using GPT.

Compare:

* Partition table structure.
* Supported partition counts.
* Disk capacity limitations.
* Metadata organization.
* Compatibility with BIOS and UEFI boot modes.

### 🖆 Exercise: Practice Partition Resizing

Use a disposable virtual disk containing a test filesystem.

Practice shrinking and expanding partitions with compatible tools.

Verify both the partition boundaries and filesystem capacity after each operation.

### 🖆 Exercise: Inspect an EFI System Partition

On Linux, identify the EFI System Partition:

```bash
lsblk -f
```

Inspect its partition type:

```bash
sudo fdisk -l
```

If it is mounted, inspect its contents:

```bash
find /boot/efi/EFI -maxdepth 2 -type f
```

The mount point may differ depending on the Linux distribution and system configuration.

# 🗁 Key Takeaways

* A partition is a logically defined region of a storage device.
* Partition tables describe partition boundaries and types.
* MBR is a legacy partitioning scheme with four primary partition entries.
* GPT is the modern partitioning standard and supports large disks and many partitions.
* An extended partition allows MBR disks to contain logical partitions.
* EFI System Partitions store UEFI bootloader files.
* Partitions can contain filesystems, swap space, or other storage structures.
* Partition alignment can affect storage efficiency and performance.
* Linux uses tools such as `fdisk`, `parted`, and `lsblk`.
* Windows provides Disk Management, DiskPart, and PowerShell storage cmdlets.
* macOS provides Disk Utility and `diskutil`.
* Partition resizing must account for filesystem boundaries and available space.
* Always verify the target disk and maintain backups before modifying partition metadata.
