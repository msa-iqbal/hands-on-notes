# Mount a Disk in Linux

Mounting a disk in Linux makes a storage device or partition accessible through the filesystem hierarchy. Unlike Windows, Linux does not automatically assign drive letters such as `C:` or `D:`. Instead, storage devices are attached to directories called *mount points*.

This recipe explains how to identify a disk, inspect its partitions, create a partition and filesystem when necessary, mount it manually, verify access, and safely unmount it.

The examples use Ubuntu and standard Linux storage utilities.

# 🗁 Objectives

After completing this recipe, you should be able to:

* Identify available disks and partitions.
* Inspect disk capacity, filesystem types, and mount status.
* Create a partition on an unused disk.
* Create a filesystem on a partition.
* Create and configure a mount point.
* Mount and verify a disk manually.
* Unmount a disk safely.
* Troubleshoot common mounting problems.

# 🗁 Prerequisites

* A Linux system with terminal access.
* An account with `sudo` privileges.
* An available disk or partition.
* Basic knowledge of Linux commands and filesystem paths.

For practice, use a secondary virtual disk or an external storage device containing no important data.

<text>**Important:** Partitioning and formatting can permanently destroy existing data. Confirm the target device carefully before executing destructive commands. Never format a disk simply because it is not mounted.</text>

# 🗁 Understand Linux Disk Naming

Linux represents storage devices as block devices under `/dev`.

Common device names include:

| Device | Description |
|---|---|
| `/dev/sda` | First SATA or SCSI disk |
| `/dev/sdb` | Second SATA or SCSI disk |
| `/dev/nvme0n1` | First NVMe disk |
| `/dev/nvme1n1` | Second NVMe disk |
| `/dev/vda` | Virtio virtual disk |
| `/dev/sda1` | First partition on `/dev/sda` |
| `/dev/sdb1` | First partition on `/dev/sdb` |
| `/dev/nvme0n1p1` | First partition on an NVMe disk |

The partition naming convention differs between traditional disk devices and NVMe devices.

For example:

```text
/dev/sda
├── /dev/sda1
├── /dev/sda2
└── /dev/sda3

/dev/nvme0n1
├── /dev/nvme0n1p1
└── /dev/nvme0n1p2
```

A disk is the physical or virtual storage device. A partition is a logical region of that disk. A filesystem is a structure created on a partition or another block device to organize files and directories.

# 🗁 Linux Mounting Architecture

A filesystem becomes accessible when it is attached to a directory in the existing Linux directory hierarchy.

```mermaid
flowchart TD
    A["Physical or Virtual Disk"] --> B["Partition"]
    B --> C["Filesystem"]
    C --> D["Mount Operation"]
    D --> E["Mount Point"]
    E --> F["Accessible Files and Directories"]
```

For example, a partition such as `/dev/sdb1` can be mounted at `/mnt/data`.

```text
/dev/sdb1
    |
    v
/mnt/data/
    |
    +-- documents/
    +-- backups/
    +-- projects/
```

Applications access the storage through `/mnt/data`, rather than directly interacting with the block device.

# 🗁 Step 1: Inspect Available Disks

Start by listing all block devices:

```bash
lsblk
```

Example output:

```text
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda           8:0    0   40G  0 disk
├─sda1        8:1    0  512M  0 part /boot/efi
└─sda2        8:2    0 39.5G  0 part /
sdb           8:16   0  100G  0 disk
```

In this example:

* `/dev/sda` is the system disk.
* `/dev/sda1` contains the EFI system partition.
* `/dev/sda2` contains the root filesystem.
* `/dev/sdb` is an additional 100 GB disk.
* `/dev/sdb` has no visible partitions.

Use a detailed view:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,FSVER,LABEL,UUID,MOUNTPOINTS
```

This displays filesystem information, labels, UUIDs, and mount points.

You can also inspect disks using:

```bash
sudo fdisk -l
```

This command displays partition tables, disk capacities, sector information, and partition types.

# 🗁 Step 2: Identify the Target Disk

For this example, assume the additional disk is:

```text
/dev/sdb
```

Check its identity and capacity:

```bash
sudo fdisk -l /dev/sdb
```

Inspect existing filesystem signatures:

```bash
sudo blkid /dev/sdb
```

If the disk contains partitions, inspect them:

```bash
lsblk -f /dev/sdb
```

Before proceeding, confirm:

* The device name matches the intended additional disk.
* Its capacity matches the expected storage device.
* It is not the operating system disk.
* Existing partitions and filesystems are understood.
* Any required data has been backed up.

If the disk already contains a usable partition and filesystem, skip the partitioning and formatting steps.

# 🗁 Step 3: Create a Partition

This step is only required when the target disk is empty or needs a new partition layout.

Open the partition editor:

```bash
sudo fdisk /dev/sdb
```

Inside `fdisk`, use the following commands:

| Command | Purpose |
|---|---|
| `g` | Create a new GPT partition table |
| `n` | Create a new partition |
| `p` | Display the partition table |
| `t` | Change a partition type |
| `w` | Write changes and exit |
| `q` | Exit without saving changes |
| `m` | Display available commands |

For a new GPT disk with one partition occupying the available space:

```text
Command (m for help): g
Command (m for help): n
Partition number: 1
First sector: Press Enter
Last sector: Press Enter
Command (m for help): p
Command (m for help): w
```

This creates:

```text
/dev/sdb1
```

<text color="secondary" size="xs">Creating a new GPT partition table replaces the existing partition table. Only use this procedure on a disk that is intended to be repartitioned.</text>

Ask the kernel to reread the partition table:

```bash
sudo partprobe /dev/sdb
```

Verify the result:

```bash
lsblk /dev/sdb
```

Expected structure:

```text
sdb       100G disk
└─sdb1    100G part
```

If the new partition does not appear immediately, check the kernel messages and device state before continuing.

# 🗁 Step 4: Create a Filesystem

A partition needs a filesystem before it can store files in a conventional way.

Common Linux filesystem types include:

| Filesystem | Typical use |
|---|---|
| ext4 | General-purpose Linux storage |
| XFS | Large filesystems and server workloads |
| Btrfs | Copy-on-write storage and snapshots |
| FAT32 | Broad compatibility with older devices |
| exFAT | Interoperability with modern Windows, macOS, and Linux systems |
| NTFS | Windows-compatible storage |

For a typical Linux data partition, ext4 is a common choice.

Install filesystem utilities if necessary:

```bash
sudo apt update
sudo apt install e2fsprogs
```

Create an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/sdb1
```

Optionally assign a filesystem label:

```bash
sudo e2label /dev/sdb1 DATA
```

Verify the filesystem:

```bash
sudo blkid /dev/sdb1
```

Example output:

```text
/dev/sdb1: LABEL="DATA" UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" TYPE="ext4"
```

The UUID uniquely identifies the filesystem and is useful for persistent mounting configurations.

<text color="secondary" size="xs">Formatting with `mkfs.ext4` destroys existing filesystem data on the target partition. Do not execute it on a partition containing data you want to preserve.</text>

# 🗁 Step 5: Create a Mount Point

A mount point is an existing directory where the filesystem will be attached.

Create a directory:

```bash
sudo mkdir -p /mnt/data
```

Check the directory:

```bash
ls -ld /mnt/data
```

You can use other mount point locations depending on the purpose:

| Mount point | Typical purpose |
|---|---|
| `/mnt/data` | Manually mounted data storage |
| `/mnt/backup` | Backup storage |
| `/media/storage` | Removable storage |
| `/srv/storage` | Application or service data |

For this recipe, use `/mnt/data`.

**Important:** Mounting a filesystem over a directory hides the directory's existing contents while the filesystem is mounted. Those files become visible again after unmounting.

# 🗁 Step 6: Mount the Partition

Mount the partition:

```bash
sudo mount /dev/sdb1 /mnt/data
```

The command attaches the filesystem on `/dev/sdb1` to `/mnt/data`.

Verify the mount:

```bash
findmnt /mnt/data
```

You can also use:

```bash
df -h /mnt/data
```

Or:

```bash
lsblk -f
```

Example `findmnt` output:

```text
TARGET     SOURCE    FSTYPE OPTIONS
/mnt/data  /dev/sdb1 ext4   rw,relatime
```

The partition is now accessible through the mount point.

# 🗁 Step 7: Test Read and Write Access

Create a test file:

```bash
sudo touch /mnt/data/test-file.txt
```

Verify that it exists:

```bash
ls -l /mnt/data
```

Write some content:

```bash
echo "Linux disk mounting test" | sudo tee /mnt/data/test-file.txt
```

Read the file:

```bash
cat /mnt/data/test-file.txt
```

Check filesystem capacity:

```bash
df -h /mnt/data
```

If the filesystem is mounted successfully and the test file can be created and read, the manual mounting process is working.

# 🗁 Step 8: Configure Directory Ownership

By default, the root user owns the mount point and may be the owner of files created on a newly formatted ext4 filesystem.

To allow a regular user to manage the mounted directory, identify the username:

```bash
whoami
```

Change ownership:

```bash
sudo chown -R "$USER":"$(id -gn)" /mnt/data
```

Set directory permissions:

```bash
sudo chmod 755 /mnt/data
```

Verify ownership and permissions:

```bash
ls -ld /mnt/data
```

Example output:

```text
drwxr-xr-x 3 username username 4096 Dec 5 10:00 /mnt/data
```

For shared directories, use a dedicated group and appropriate group permissions rather than granting unrestricted access.

Example:

```bash
sudo groupadd storage
sudo usermod -aG storage username
sudo chown root:storage /mnt/data
sudo chmod 2775 /mnt/data
```

The setgid bit (`2`) helps new files and directories inherit the directory's group ownership.

The user may need to start a new login session for supplementary group membership to take effect.

# 🗁 Step 9: Verify the Mounted Filesystem

Use the following commands to inspect the final configuration:

**List block devices:**

```bash
lsblk -f
```

**Inspect the mount point:**

```bash
findmnt /mnt/data
```

**Check filesystem capacity:**

```bash
df -hT /mnt/data
```

**Inspect filesystem UUID and type:**

```bash
sudo blkid /dev/sdb1
```

**Check mounted filesystem information:**

```bash
mount | grep '/mnt/data'
```

Expected state:

```text
/dev/sdb1 mounted on /mnt/data
Filesystem type: ext4
Mount status: active
```

# 🗁 Step 10: Unmount the Disk

Before physically disconnecting a removable device or performing maintenance, unmount its filesystem.

First, leave the mounted directory:

```bash
cd ~
```

Check whether any process is using the mount point:

```bash
sudo fuser -vm /mnt/data
```

Unmount the filesystem:

```bash
sudo umount /mnt/data
```

Verify that it is no longer mounted:

```bash
findmnt /mnt/data
```

You can also check:

```bash
lsblk -f
```

The mount point should no longer appear for `/dev/sdb1`.

**Do not disconnect a storage device while it is mounted or while pending writes are still being processed.**

# 🗁 Troubleshooting Common Problems

# 🗁 Device or Partition Not Found

**Symptom:**

```text
mount: /mnt/data: special device /dev/sdb1 does not exist
```

**Possible causes:**

* Incorrect device name.
* Partition table has not been reread.
* Disk is disconnected.
* Kernel has not detected the device.

**Solutions:**

```bash
lsblk
sudo fdisk -l
sudo partprobe
dmesg | tail -50
```

Confirm the correct device name before retrying.

# 🗁 Wrong Filesystem Type

**Symptom:**

```text
mount: wrong fs type, bad option, bad superblock
```

**Possible causes:**

* Missing filesystem driver or utilities.
* Incorrect filesystem type.
* Filesystem corruption.
* Damaged partition or filesystem metadata.

Inspect the filesystem:

```bash
sudo blkid /dev/sdb1
```

Check the filesystem type and install the appropriate utilities if needed.

For ext4, filesystem inspection can be performed with:

```bash
sudo e2fsck -f /dev/sdb1
```

Run filesystem repair only after unmounting the partition:

```bash
sudo umount /dev/sdb1
sudo e2fsck -f /dev/sdb1
```

Never run filesystem repair tools on a mounted filesystem unless the tool explicitly supports that operation.

# 🗁 Permission Denied

**Symptom:**

```text
touch: cannot touch '/mnt/data/test.txt': Permission denied
```

**Possible causes:**

* The directory is owned by root.
* Directory permissions do not allow writing.
* The filesystem is mounted read-only.

Inspect permissions:

```bash
ls -ld /mnt/data
```

Inspect mount options:

```bash
findmnt -no OPTIONS /mnt/data
```

If the filesystem is read-write but ownership is incorrect, adjust ownership and permissions as appropriate.

# 🗁 Device Is Busy During Unmount

**Symptom:**

```text
umount: /mnt/data: target is busy
```

**Possible causes:**

* A terminal is currently inside the mount point.
* An application is accessing files on the disk.
* A background process is using the filesystem.

Find processes using the mount point:

```bash
sudo fuser -vm /mnt/data
```

Alternatively:

```bash
sudo lsof +f -- /mnt/data
```

Close the relevant applications or move active terminals to another directory, then retry:

```bash
sudo umount /mnt/data
```

Avoid lazy or forced unmounting as a routine solution because it can conceal active usage and complicate storage operations.

# 🗁 Filesystem Mounted Read-Only

Inspect the mount options:

```bash
findmnt -no OPTIONS /mnt/data
```

Check kernel messages:

```bash
dmesg | tail -100
```

Possible causes include filesystem errors, device failures, or an explicitly read-only mount configuration.

Investigate the underlying problem before attempting to remount the filesystem as read-write.

# 🗁 Useful Disk Management Commands

| Command | Purpose |
|---|---|
| `lsblk` | List block devices and partitions |
| `lsblk -f` | Display filesystem details |
| `sudo fdisk -l` | Display partition tables |
| `sudo blkid` | Display filesystem UUIDs and types |
| `findmnt` | Display mounted filesystems |
| `df -h` | Display filesystem capacity |
| `du -sh /path` | Display directory size |
| `mount` | Mount filesystems |
| `umount` | Unmount filesystems |
| `partprobe` | Ask the kernel to reread partition tables |
| `dmesg` | Display kernel messages |
| `fuser` | Identify processes using files or mount points |
| `e2fsck` | Check and repair ext2/ext3/ext4 filesystems |

# 🗁 Mounting Workflow

```mermaid
flowchart TD
    A["Start"] --> B["Identify Available Disk"]
    B --> C["Inspect Existing Partitions"]
    C --> D{"Usable Partition Exists?"}
    D -->|Yes| E["Verify Filesystem"]
    D -->|No| F["Create Partition"]
    F --> G["Create Filesystem"]
    G --> E
    E --> H["Create Mount Point"]
    H --> I["Mount Partition"]
    I --> J["Verify Mount"]
    J --> K{"Mount Successful?"}
    K -->|No| L["Troubleshoot"]
    L --> I
    K -->|Yes| M["Test Read and Write"]
    M --> N["Configure Ownership"]
    N --> O["Complete"]
```

# 🗁 Best Practices

* Always identify the correct disk before modifying its partition table.
* Prefer GPT for modern storage devices unless compatibility requirements dictate otherwise.
* Choose a filesystem appropriate for the operating system and workload.
* Use filesystem UUIDs when configuring persistent mounts.
* Keep important data backed up before partitioning or formatting.
* Create mount points using meaningful directory names.
* Apply least-privilege ownership and permissions.
* Verify storage capacity and filesystem health after mounting.
* Unmount filesystems before disconnecting removable storage.
* Monitor kernel logs when storage devices behave unexpectedly.
* Test the actual read/write workload rather than relying only on a successful mount command.

# 🗁 Completion Checklist

* [ ] Identify the target disk using `lsblk`.
* [ ] Inspect existing partitions and filesystems.
* [ ] Create a partition if necessary.
* [ ] Create a filesystem if necessary.
* [ ] Create the `/mnt/data` mount point.
* [ ] Mount the partition.
* [ ] Verify the mounted filesystem.
* [ ] Test file creation and reading.
* [ ] Configure ownership and permissions.
* [ ] Unmount the filesystem safely.

# 🗁 Summary

Linux mounting attaches a filesystem to a directory within the Linux filesystem hierarchy. The basic manual workflow is:

```bash
# Inspect storage devices
lsblk -f

# Create a mount point
sudo mkdir -p /mnt/data

# Mount an existing formatted partition
sudo mount /dev/sdb1 /mnt/data

# Verify the mounted filesystem
findmnt /mnt/data

# Check available capacity
df -h /mnt/data

# Unmount when finished
sudo umount /mnt/data
```

Manual mounting is temporary: the filesystem is generally not automatically mounted after a reboot. To configure automatic mounting at startup, use `/etc/fstab` with the filesystem UUID. That procedure is covered in the next recipe.
