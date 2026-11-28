# Storage Volumes

A storage volume is a logical storage unit that an operating system can use to store and organize data.

A volume may be created from a single partition, multiple physical disks, a logical volume manager, a storage pool, or a virtual storage device.

Volumes provide an abstraction between physical storage hardware and the filesystems or applications that use storage.

Understanding volumes is essential for storage administration, capacity planning, filesystem management, and enterprise infrastructure.

# 🗁 Volume Fundamentals

### 🖆 What Is a Volume?

A volume is a logical storage unit that provides addressable storage capacity to an operating system.

It commonly contains a filesystem and is made available through a mount point or drive letter.

Examples include:

* A Linux logical volume mounted at `/var`.
* A Windows volume assigned to `D:`.
* A macOS APFS volume.
* A RAID-backed storage volume.
* A virtual disk volume.

### 🖆 Volume vs Partition vs Disk

These terms describe different storage layers.

| Component | Description |
|---|---|
| Physical disk | Actual storage hardware |
| Partition | Defined region of a disk |
| Volume | Logical storage unit presented to the operating system |
| Filesystem | Structure used to organize files and directories |
| Mount point | Location where a filesystem becomes accessible |

A simple storage arrangement:

```mermaid
flowchart TD
    A["Physical Disk"] --> B["Partition"]
    B --> C["Volume"]
    C --> D["Filesystem"]
    D --> E["Mount Point"]
    E --> F["Applications and Users"]
```

This is a common arrangement, not a mandatory architecture. Some volumes span multiple devices or are created without a conventional partition.

### 🖆 Why Use Volumes?

Volumes provide several advantages:

* Separate logical storage areas.
* Flexible storage allocation.
* Simplified filesystem management.
* Support for storage expansion.
* Integration with RAID and storage pools.
* Independent mount points.
* Support for snapshots and other advanced storage features.

### 🖆 Volume Capacity

Volume capacity represents the amount of storage available to the volume.

For example:

| Volume | Capacity | Purpose |
|---|---:|---|
| System | 100 GB | Operating system |
| Applications | 200 GB | Installed applications |
| Data | 500 GB | User files |
| Backup | 1 TB | Backup storage |

Usable filesystem capacity may be lower because of metadata, reserved blocks, and filesystem-specific overhead.

# 🗁 Types of Volumes

### 🖆 Basic Volume

A basic volume typically uses a single partition or contiguous storage region.

It is commonly used for standard desktop and server installations.

Examples:

* A Linux filesystem partition.
* A Windows basic disk volume.
* A conventional data partition.

### 🖆 Simple Volume

A simple volume uses space from a single physical disk or storage allocation region.

It may be implemented using basic disk partitions or dynamic disk configurations, depending on the operating system.

### 🖆 Spanned Volume

A spanned volume combines storage capacity from multiple physical disks into one logical volume.

For example:

```mermaid
flowchart TD
    A["Spanned Volume"] --> B["Disk 1: 500 GB"]
    A --> C["Disk 2: 500 GB"]
    B --> D["Combined Logical Capacity: 1 TB"]
    C --> D
```

Characteristics:

* Combines capacity from multiple disks.
* Provides one logical storage space.
* Does not inherently provide redundancy.
* Failure of a contributing disk can make the entire volume inaccessible.

### 🖆 Striped Volume

A striped volume distributes data across multiple disks.

It is commonly associated with RAID 0.

```mermaid
flowchart TD
    A["Striped Volume"] --> B["Disk 1"]
    A --> C["Disk 2"]
    A --> D["Disk 3"]
    B --> E["Distributed Data Blocks"]
    C --> E
    D --> E
```

Characteristics:

* Distributes data across devices.
* Can improve throughput.
* Uses combined storage capacity.
* Provides no redundancy.
* Failure of one member can destroy access to the entire striped volume.

### 🖆 Mirrored Volume

A mirrored volume maintains duplicate copies of data on separate storage devices.

It is commonly associated with RAID 1.

```mermaid
flowchart TD
    A["Mirrored Volume"] --> B["Disk 1"]
    A --> C["Disk 2"]
    B --> D["Identical Data"]
    C --> D
```

Characteristics:

* Maintains duplicate data.
* Provides redundancy against certain disk failures.
* Requires additional storage capacity.
* Does not replace independent backups.

### 🖆 RAID-5 Volume

RAID 5 distributes data and parity across multiple disks.

Characteristics:

* Requires at least three disks.
* Can tolerate one disk failure.
* Uses distributed parity.
* Provides more usable capacity than mirroring with the same number of equal-sized disks.
* Has write-performance overhead because of parity updates.

### 🖆 RAID-6 Volume

RAID 6 distributes data and dual parity across multiple disks.

Characteristics:

* Requires at least four disks.
* Can tolerate two disk failures.
* Uses additional parity capacity.
* Has more write overhead than RAID 5.

### 🖆 Logical Volume

A logical volume is created by a storage-management layer rather than being limited to one fixed physical partition.

Examples include:

* Linux LVM logical volumes.
* Windows Storage Spaces virtual disks.
* macOS APFS volumes.

Logical volumes can provide flexible allocation and advanced storage-management capabilities.

### 🖆 Thin-Provisioned Volume

Thin provisioning allocates physical storage as data is written rather than reserving the full logical capacity immediately.

For example, a 1 TB virtual volume may initially consume only 100 GB of physical storage.

Thin provisioning improves allocation flexibility but requires capacity monitoring to prevent storage-pool exhaustion.

### 🖆 Thick-Provisioned Volume

Thick provisioning reserves the requested physical storage capacity when the volume is created.

A 1 TB thick-provisioned volume generally reserves its full allocated capacity.

This provides more predictable capacity allocation but can leave unused reserved space.

# 🗁 Volume Management Architecture

### 🖆 Storage Abstraction

Volume management separates logical storage allocation from physical disk layout.

Applications interact with filesystems and volumes without needing to know exactly which physical sectors contain their data.

### 🖆 Logical Volume Architecture

A simplified logical volume architecture:

```mermaid
flowchart TD
    A["Applications"] --> B["Filesystem"]
    B --> C["Logical Volume"]
    C --> D["Volume Management Layer"]
    D --> E["Physical Storage Devices"]
    E --> F["HDD / SSD / NVMe"]
```

### 🖆 Storage Pools

A storage pool combines available storage capacity from one or more physical devices.

Volumes are then allocated from the pool.

Common implementations include:

* Linux LVM volume groups.
* Windows Storage Spaces.
* Enterprise storage arrays.
* Software-defined storage systems.

### 🖆 Volume Metadata

Volume-management systems maintain metadata describing:

* Volume identifiers.
* Allocated capacity.
* Physical storage relationships.
* Logical block mappings.
* Redundancy configuration.
* Snapshot information.
* Storage-pool membership.

Protecting this metadata is important for storage recovery.

# 🗁 Linux Logical Volume Management

### 🖆 What Is LVM?

Logical Volume Manager (LVM) is a Linux storage-management framework that provides flexible allocation of storage across physical devices.

LVM separates storage into three primary concepts:

* Physical Volumes (PVs).
* Volume Groups (VGs).
* Logical Volumes (LVs).

### 🖆 LVM Architecture

```mermaid
flowchart TD
    A["Physical Disk 1"] --> B["Physical Volume"]
    C["Physical Disk 2"] --> D["Physical Volume"]
    B --> E["Volume Group"]
    D --> E
    E --> F["Logical Volume 1"]
    E --> G["Logical Volume 2"]
    E --> H["Logical Volume 3"]
    F --> I["Filesystem"]
    G --> J["Filesystem"]
    H --> K["Swap or Other Use"]
```

### 🖆 Physical Volume

A Physical Volume is a storage device or partition initialized for LVM use.

Examples:

* `/dev/sdb`
* `/dev/sdb1`
* `/dev/nvme1n1p1`

Initialize a physical volume:

```bash
sudo pvcreate /dev/sdb1
```

Display physical volumes:

```bash
sudo pvs
```

Detailed information:

```bash
sudo pvdisplay
```

### 🖆 Volume Group

A Volume Group combines one or more physical volumes into a shared storage pool.

Create a volume group:

```bash
sudo vgcreate vg_data /dev/sdb1
```

Add another physical volume:

```bash
sudo vgextend vg_data /dev/sdc1
```

Display volume groups:

```bash
sudo vgs
```

Detailed information:

```bash
sudo vgdisplay
```

### 🖆 Logical Volume

A Logical Volume is allocated from available space in a volume group.

Create a 20 GiB logical volume:

```bash
sudo lvcreate -L 20G -n lv_documents vg_data
```

Create a logical volume using 50% of the remaining free space:

```bash
sudo lvcreate -l 50%FREE -n lv_backup vg_data
```

Display logical volumes:

```bash
sudo lvs
```

Detailed information:

```bash
sudo lvdisplay
```

### 🖆 Create a Filesystem on an LV

Create an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/vg_data/lv_documents
```

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/vg_data/lv_backup
```

### 🖆 Mount a Logical Volume

Create a mount point:

```bash
sudo mkdir -p /mnt/documents
```

Mount the logical volume:

```bash
sudo mount /dev/vg_data/lv_documents /mnt/documents
```

Verify the mount:

```bash
findmnt /mnt/documents
```

### 🖆 Extend a Logical Volume

Increase an LV by 10 GiB:

```bash
sudo lvextend -L +10G /dev/vg_data/lv_documents
```

Extend the logical volume and supported filesystem together:

```bash
sudo lvextend -r -L +10G /dev/vg_data/lv_documents
```

The `-r` option requests filesystem resizing as part of the operation.

Filesystem growth support depends on the filesystem type and its current state.

### 🖆 Reduce a Logical Volume

Reducing a logical volume requires careful filesystem-specific handling.

For an ext4 filesystem, a typical offline workflow is:

1. Unmount the filesystem.
2. Check the filesystem.
3. Shrink the filesystem.
4. Reduce the logical volume.
5. Check the resulting filesystem.
6. Mount the filesystem again.

Example:

```bash
sudo umount /mnt/documents
sudo e2fsck -f /dev/vg_data/lv_documents
sudo resize2fs /dev/vg_data/lv_documents 15G
sudo lvreduce -L 15G /dev/vg_data/lv_documents
sudo e2fsck -f /dev/vg_data/lv_documents
```

The requested filesystem size must be smaller than the original size and safely accommodate all existing data.

XFS does not support shrinking. Never use this ext4 workflow on an XFS filesystem.

### 🖆 Remove an LVM Logical Volume

Unmount the filesystem:

```bash
sudo umount /mnt/documents
```

Remove the logical volume:

```bash
sudo lvremove /dev/vg_data/lv_documents
```

This deletes the logical volume and makes its data inaccessible.

### 🖆 Remove a Volume Group

Remove the volume group after ensuring that it contains no logical volumes:

```bash
sudo vgremove vg_data
```

### 🖆 Remove a Physical Volume

Remove the physical volume from LVM:

```bash
sudo pvremove /dev/sdb1
```

Only remove physical-volume metadata after the storage is no longer needed by any volume group.

# 🗁 Windows Volume Management

### 🖆 Basic Disks and Volumes

Windows basic disks use partition-based storage organization.

A basic disk may contain:

* Primary partitions.
* EFI System Partitions.
* Recovery partitions.
* Data volumes.

### 🖆 Dynamic Disks

Dynamic disks support advanced volume configurations such as:

* Spanned volumes.
* Striped volumes.
* Mirrored volumes.
* RAID-5 volumes on supported Windows editions.

Dynamic disks are a legacy Windows storage-management technology. Microsoft generally recommends modern alternatives such as Storage Spaces for many new deployments.

### 🖆 Inspect Windows Volumes

List volumes:

```powershell
Get-Volume
```

List partitions:

```powershell
Get-Partition
```

List physical disks:

```powershell
Get-Disk
```

### 🖆 Create a Volume

Create a partition and assign a drive letter:

```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
```

Format it:

```powershell
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel Data
```

### 🖆 Resize a Volume

Inspect supported size:

```powershell
Get-PartitionSupportedSize -DriveLetter E
```

Resize:

```powershell
Resize-Partition -DriveLetter E -Size 100GB
```

### 🖆 Storage Spaces

Storage Spaces combines physical disks into storage pools and creates virtual disks from the available capacity.

Its architecture:

```mermaid
flowchart TD
    A["Physical Disk 1"] --> D["Storage Pool"]
    B["Physical Disk 2"] --> D
    C["Physical Disk 3"] --> D
    D --> E["Virtual Disk"]
    E --> F["Volume"]
    F --> G["Filesystem"]
```

Storage Spaces supports different resiliency configurations depending on the deployment.

Common options include:

* Simple.
* Two-way mirror.
* Three-way mirror.
* Parity.

### 🖆 Inspect Storage Pools

```powershell
Get-StoragePool
```

Inspect virtual disks:

```powershell
Get-VirtualDisk
```

Inspect physical disks:

```powershell
Get-PhysicalDisk
```

### 🖆 Create a Storage Pool

Storage Spaces can be managed through PowerShell.

Example workflow:

```powershell
$disks = Get-PhysicalDisk -CanPool $true

New-StoragePool `
    -FriendlyName "DataPool" `
    -StorageSubsystemFriendlyName "Windows Storage*" `
    -PhysicalDisks $disks
```

The exact subsystem name and eligible disks depend on the system.

### 🖆 Create a Virtual Disk

Example using a mirror resiliency setting:

```powershell
New-VirtualDisk `
    -StoragePoolFriendlyName "DataPool" `
    -FriendlyName "DataVirtualDisk" `
    -ResiliencySettingName Mirror `
    -UseMaximumSize
```

Inspect the resulting virtual disk:

```powershell
Get-VirtualDisk
```

A virtual disk can then be initialized, partitioned, formatted, and assigned a drive letter.

# 🗁 macOS Volume Management

### 🖆 APFS Volumes

Apple File System (APFS) is the modern filesystem used by macOS.

APFS supports:

* Multiple volumes inside a container.
* Shared free space.
* Snapshots.
* Cloning.
* Encryption.
* Space sharing.

### 🖆 APFS Container

An APFS container manages storage capacity allocated from an underlying physical store.

Multiple APFS volumes can share the container's available capacity.

### 🖆 APFS Architecture

```mermaid
flowchart TD
    A["Physical Storage Device"] --> B["APFS Container"]
    B --> C["System Volume"]
    B --> D["Data Volume"]
    B --> E["Preboot Volume"]
    B --> F["Recovery Volume"]
    B --> G["Other APFS Volumes"]
```

The exact volume layout depends on the macOS version and installation configuration.

### 🖆 Inspect APFS Volumes

List APFS containers and volumes:

```bash
diskutil apfs list
```

Inspect a volume:

```bash
diskutil info diskXsY
```

### 🖆 Create an APFS Volume

Create a new APFS volume in an existing container:

```bash
diskutil apfs addVolume diskX APFS Projects
```

Replace `diskX` with the actual APFS container identifier.

### 🖆 Remove an APFS Volume

Remove a volume:

```bash
diskutil apfs deleteVolume diskXsY
```

Verify the target identifier before executing the command because removing a volume deletes its contents.

### 🖆 APFS Space Sharing

APFS volumes inside a container share available free space.

For example:

| Volume | Used space |
|---|---:|
| System | 20 GB |
| Data | 100 GB |
| Projects | 50 GB |
| Available container space | 330 GB |

The volumes do not necessarily require fixed independent sizes.

Optional quotas and reservations can be used to manage volume capacity.

# 🗁 RAID and Volume Management

### 🖆 What Is RAID?

Redundant Array of Independent Disks (RAID) combines multiple physical storage devices into a logical storage arrangement.

RAID may provide:

* Increased throughput.
* Redundancy.
* Fault tolerance.
* Improved availability.

### 🖆 RAID Levels

| RAID Level | Minimum Disks | Redundancy | General Characteristics |
|---|---:|---|---|
| RAID 0 | 2 | None | Striping |
| RAID 1 | 2 | Mirroring | Duplicate data |
| RAID 5 | 3 | One disk failure | Distributed parity |
| RAID 6 | 4 | Two disk failures | Dual parity |
| RAID 10 | 4 | Depends on mirror pairs | Mirroring and striping |

### 🖆 Hardware RAID

Hardware RAID uses a dedicated controller to manage multiple physical disks.

The operating system generally sees one or more logical storage devices presented by the controller.

### 🖆 Software RAID

Software RAID uses operating-system software to combine and manage storage devices.

Linux supports software RAID through `mdadm`.

Inspect software RAID arrays:

```bash
cat /proc/mdstat
```

Display detailed array information:

```bash
sudo mdadm --detail /dev/md0
```

### 🖆 RAID Is Not a Backup

RAID protects against selected storage-device failures, depending on its configuration.

It does not protect against:

* Accidental deletion.
* Malware.
* Ransomware.
* Filesystem corruption.
* Application errors.
* Fire or theft affecting the entire system.

Independent backups remain necessary.

# 🗁 Volume Monitoring

### 🖆 Linux Volume Monitoring

Display logical volumes:

```bash
sudo lvs
```

Display volume groups:

```bash
sudo vgs
```

Display physical volumes:

```bash
sudo pvs
```

Inspect block-device relationships:

```bash
lsblk
```

Display filesystem usage:

```bash
df -h
```

### 🖆 Windows Volume Monitoring

List volumes:

```powershell
Get-Volume
```

Inspect storage pools:

```powershell
Get-StoragePool
```

Inspect virtual disks:

```powershell
Get-VirtualDisk
```

Inspect physical storage devices:

```powershell
Get-PhysicalDisk
```

### 🖆 macOS Volume Monitoring

List mounted volumes:

```bash
mount
```

Display filesystem usage:

```bash
df -h
```

Inspect APFS containers:

```bash
diskutil apfs list
```

# 🗁 Common Volume Problems

### 🖆 Volume Not Accessible

Possible causes:

* Filesystem corruption.
* Missing or damaged partition metadata.
* Encryption or unlock problems.
* Missing device connections.
* Storage controller failures.
* Incorrect mount configuration.

Inspect the volume and its underlying storage layers.

### 🖆 Insufficient Volume Capacity

Possible causes:

* Growing application data.
* Large logs.
* Backup accumulation.
* Database expansion.
* Temporary files.
* Uncontrolled snapshots.

Monitor both logical volume capacity and physical storage-pool capacity.

### 🖆 Volume Group Out of Space

In LVM, a volume group may have insufficient free extents for extending a logical volume.

Inspect available capacity:

```bash
sudo vgs
```

Add another physical volume when appropriate:

```bash
sudo pvcreate /dev/sdc1
sudo vgextend vg_data /dev/sdc1
```

The new capacity becomes available to logical volumes in the volume group.

### 🖆 Storage Pool Exhaustion

Thin-provisioned volumes may collectively allocate more logical capacity than the storage pool physically contains.

If the pool runs out of physical space, writes may fail.

Monitor storage-pool usage and configure alerts before exhaustion occurs.

### 🖆 RAID Degradation

A RAID array becomes degraded when one or more member devices fail or become unavailable.

Inspect array health and follow the controller or software RAID recovery procedure.

Do not remove or replace disks without identifying the correct failed member.

# 🗁 Volume Management Best Practices

### 🖆 Plan Logical Storage

Define volumes according to operational requirements.

Examples:

* System volume.
* Application volume.
* Database volume.
* User-data volume.
* Backup volume.

### 🖆 Monitor Storage Pools

Track:

* Total capacity.
* Allocated capacity.
* Available capacity.
* Thin-provisioned allocation.
* Physical disk health.
* RAID status.
* Snapshot consumption.

### 🖆 Use Appropriate Resiliency

Select storage redundancy according to:

* Availability requirements.
* Workload characteristics.
* Recovery objectives.
* Capacity requirements.
* Budget.

### 🖆 Maintain Backups

Back up important data independently of the volume-management system.

Test restoration procedures regularly.

### 🖆 Document Storage Layouts

Record:

* Physical disk identifiers.
* Partition layouts.
* Volume names.
* Volume-group membership.
* Mount points.
* Filesystem types.
* RAID configurations.
* Backup destinations.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Existing Volumes

On Linux:

```bash
lsblk -f
sudo pvs
sudo vgs
sudo lvs
```

On Windows:

```powershell
Get-Disk
Get-Partition
Get-Volume
Get-StoragePool
```

On macOS:

```bash
diskutil list
diskutil apfs list
```

Document the relationship between physical disks, partitions, volumes, and filesystems.

### 🖆 Exercise: Create an LVM Volume

Using a disposable virtual disk:

1. Create a partition.
2. Initialize it as an LVM physical volume.
3. Create a volume group.
4. Create two logical volumes.
5. Format the logical volumes.
6. Mount them.
7. Extend one logical volume.
8. Verify filesystem capacity.

### 🖆 Exercise: Create a Windows Storage Space

Using multiple disposable virtual disks:

1. Identify eligible physical disks.
2. Create a storage pool.
3. Create a virtual disk.
4. Initialize the virtual disk.
5. Create a partition.
6. Format the volume.
7. Assign a drive letter.
8. Inspect the resulting storage configuration.

### 🖆 Exercise: Manage APFS Volumes

On a macOS system or suitable test environment:

1. Inspect the APFS container.
2. Identify existing volumes.
3. Create a test APFS volume.
4. Inspect shared capacity.
5. Mount and inspect the volume.
6. Remove the test volume.

### 🖆 Exercise: Compare Volume Types

Compare basic, spanned, striped, mirrored, and logical volumes.

Document their:

* Capacity characteristics.
* Performance characteristics.
* Failure behavior.
* Redundancy.
* Management complexity.
* Appropriate use cases.

# 🗁 Key Takeaways

* A volume is a logical storage unit presented to an operating system.
* Physical disks, partitions, volumes, and filesystems represent different storage layers.
* Volumes can be basic, spanned, striped, mirrored, thin-provisioned, or logical.
* LVM uses Physical Volumes, Volume Groups, and Logical Volumes.
* Windows provides partition-based volumes and Storage Spaces.
* macOS APFS supports multiple volumes sharing container capacity.
* RAID combines multiple disks for performance or redundancy.
* Thin provisioning requires careful physical capacity monitoring.
* Logical volume resizing must account for filesystem capabilities.
* RAID is not a replacement for independent backups.
* Proper documentation and monitoring are essential for reliable storage administration.
