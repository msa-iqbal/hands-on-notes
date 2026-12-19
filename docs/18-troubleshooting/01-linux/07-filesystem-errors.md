# Linux Filesystem Errors

Filesystem errors occur when Linux cannot correctly read, write, or interpret data stored on a storage device. They may result from unexpected shutdowns, hardware failures, interrupted writes, filesystem metadata corruption, unsupported filesystem features, or storage media degradation.

This guide explains how to identify filesystem problems, diagnose their causes, repair supported filesystems safely, and reduce the risk of recurrence.

# 🗁 Understanding Filesystem Errors

### 🖆 What Is Filesystem Corruption?

A filesystem organizes data on a storage device. It maintains metadata describing files, directories, permissions, allocation information, and the relationship between data blocks.

Filesystem corruption occurs when this metadata or the underlying filesystem structures become inconsistent or damaged.

Common symptoms include:

* Files or directories disappearing unexpectedly.
* Applications reporting input/output errors.
* Files becoming inaccessible or unreadable.
* Filesystem automatically mounting in read-only mode.
* Unexpected system freezes during disk access.
* Errors when creating, deleting, or modifying files.
* Linux reporting that the filesystem requires a check.
* Boot failures caused by an unhealthy root filesystem.

### 🖆 Common Filesystem Types

Linux supports multiple filesystem formats, each with its own repair utilities and characteristics.

| Filesystem | Typical Use | Diagnostic or Repair Utility |
|---|---|---|
| ext4 | Linux installations and data partitions | `e2fsck` |
| ext3 | Older Linux installations | `e2fsck` |
| ext2 | Older Linux partitions | `e2fsck` |
| XFS | Servers and large storage volumes | `xfs_repair` |
| Btrfs | Linux desktops, servers, snapshots | `btrfs check` |
| FAT32 | USB drives and removable media | `fsck.fat` |
| exFAT | USB drives and external storage | `fsck.exfat` |
| NTFS | Windows partitions and external drives | Windows `chkdsk`, Linux `ntfsfix` |

Always identify the filesystem type before selecting a repair utility. A repair command intended for one filesystem must not be applied to another.

# 🗁 Common Causes

### 🖆 Unexpected Shutdown

Power loss, forced shutdowns, system crashes, or battery depletion during disk operations can interrupt filesystem updates.

Journaling filesystems such as ext4 are designed to recover from many interrupted operations, but journaling does not protect against every form of corruption or hardware failure.

### 🖆 Storage Device Problems

A failing HDD, SSD, USB drive, or storage controller can produce read and write errors.

Possible causes include:

* Bad sectors or unreadable flash memory.
* SSD wear or controller failures.
* Loose SATA or USB connections.
* Unstable power delivery.
* Overheating.
* Defective storage cables or adapters.

### 🖆 Unsafe Device Removal

Removing an external drive while data is being written can interrupt filesystem operations and leave metadata inconsistent.

Always unmount or safely eject removable storage before disconnecting it.

### 🖆 Operating System or Driver Issues

Kernel bugs, incompatible drivers, filesystem implementation problems, and unsupported filesystem features can prevent normal filesystem access.

### 🖆 BitLocker and NTFS State Problems

Windows partitions may be left in an unsafe or hibernated state when Windows Fast Startup or hibernation is enabled.

BitLocker-encrypted volumes must first be unlocked before Linux can access the filesystem inside them. An unlocked NTFS volume can still have an inconsistent or dirty filesystem state.

# 🗁 Initial Diagnosis

Do not immediately run repair commands when filesystem corruption is suspected. First identify the affected device, filesystem, and underlying storage condition.

### 🖆 Identify Storage Devices

Display available block devices and filesystem information:

```bash
lsblk -o NAME,PATH,SIZE,FSTYPE,FSVER,LABEL,UUID,MOUNTPOINTS
```

Example output:

```text
NAME        PATH          SIZE FSTYPE LABEL   UUID                                 MOUNTPOINTS
sda         /dev/sda    500G
├─sda1      /dev/sda1    512M vfat   EFI     1234-ABCD                            /boot/efi
└─sda2      /dev/sda2  499.5G ext4   Ubuntu  12345678-abcd-1234-abcd-123456789abc  /
sdb         /dev/sdb      1T
└─sdb1      /dev/sdb1     1T ntfs   Backup  ABCD1234EF567890
```

Identify:

* The physical storage device.
* The affected partition.
* The filesystem type.
* The filesystem UUID.
* Whether the partition is currently mounted.

Never assume that `/dev/sda1` or another device name always refers to the same physical partition. Device names can change between boots and connections.

### 🖆 Inspect Filesystem Metadata

Use `blkid` to identify filesystem signatures:

```bash
sudo blkid
```

Inspect a particular partition:

```bash
sudo blkid /dev/sdb1
```

Check filesystem and mount information:

```bash
findmnt
```

```bash
df -hT
```

These commands help distinguish a filesystem problem from a missing device, incorrect mount configuration, or unavailable mount point.

### 🖆 Inspect Kernel Messages

Filesystem and storage errors are often recorded in kernel logs.

```bash
sudo dmesg -T | tail -n 100
```

Search for common storage-related messages:

```bash
sudo dmesg -T | grep -Ei 'error|fail|I/O|ext4|xfs|btrfs|ntfs|buffer'
```

Inspect recent kernel messages through the system journal:

```bash
sudo journalctl -k -b
```

Look for messages such as:

* `Buffer I/O error`
* `blk_update_request: I/O error`
* `EXT4-fs error`
* `XFS metadata corruption`
* `BTRFS error`
* `Filesystem has errors`
* `Remounting filesystem read-only`

Repeated I/O errors may indicate a hardware problem rather than isolated filesystem corruption.

### 🖆 Check Storage Health

For SATA and many NVMe devices, SMART information can reveal potential hardware problems.

Install the required utilities:

```bash
sudo apt update
sudo apt install smartmontools
```

List detected SMART-capable devices:

```bash
sudo smartctl --scan
```

Inspect a SATA drive:

```bash
sudo smartctl -a /dev/sda
```

For an NVMe drive:

```bash
sudo smartctl -a /dev/nvme0
```

Depending on the device and connection interface, SMART information may not be available or may require different device options.

Important indicators include:

* Reallocated sectors.
* Current pending sectors.
* Offline uncorrectable sectors.
* Media and data integrity errors on NVMe.
* Critical warnings.
* Available spare capacity.
* Temperature and wear indicators.

SMART data is useful for diagnosis, but a passing SMART status does not guarantee that a storage device is healthy.

# 🗁 Safe Filesystem Repair Workflow

### 🖆 Protect Important Data First

If the device is still readable, back up important files before attempting repairs.

If the storage device is producing repeated I/O errors, disconnects, or unusual noises, prioritize creating a recovery image or obtaining professional data recovery assistance rather than repeatedly scanning and repairing the original device.

For a healthy mounted filesystem, copy important data to another storage device:

```bash
rsync -aHAX --info=progress2 /source/ /backup/
```

Replace `/source/` and `/backup/` with the correct paths.

Do not save recovered data onto the damaged filesystem.

### 🖆 Identify the Correct Partition

For this example, assume the affected partition is `/dev/sdb1`.

Verify it before proceeding:

```bash
lsblk -f /dev/sdb
```

Inspect its filesystem signature:

```bash
sudo blkid /dev/sdb1
```

Confirm the device path, filesystem type, and data ownership. Never copy example device names blindly into repair commands.

### 🖆 Unmount the Filesystem

Most filesystem repair utilities require the target filesystem to be unmounted.

Check whether it is mounted:

```bash
findmnt /dev/sdb1
```

Unmount it:

```bash
sudo umount /dev/sdb1
```

If the filesystem is mounted at a different path, use that mount point instead.

Check again:

```bash
findmnt /dev/sdb1
```

If unmounting reports that the target is busy, identify processes using it:

```bash
sudo fuser -vm /dev/sdb1
```

Or inspect open files:

```bash
sudo lsof +f -- /mount/point
```

Close applications and terminals using the filesystem before attempting to unmount it again.

Do not force an unmount or terminate processes indiscriminately while writes are in progress.

### 🖆 Select the Correct Repair Utility

Use the repair utility that corresponds to the filesystem type.

| Filesystem | Recommended Tool |
|---|---|
| ext2, ext3, ext4 | `e2fsck` |
| XFS | `xfs_repair` |
| Btrfs | `btrfs check` |
| FAT32 | `fsck.fat` |
| exFAT | `fsck.exfat` |
| NTFS | Windows `chkdsk` or Linux `ntfsfix` for limited repairs |

The following sections explain the appropriate workflows.

# 🗁 Repairing ext2, ext3, and ext4 Filesystems

### 🖆 Check an ext4 Filesystem

The `e2fsck` utility checks ext2, ext3, and ext4 filesystems.

First, confirm the partition is unmounted:

```bash
findmnt /dev/sdb1
```

Run a read-only check:

```bash
sudo e2fsck -fn /dev/sdb1
```

Options:

* `-f`: Force a filesystem check.
* `-n`: Answer no to repair prompts and do not modify the filesystem.

This is useful for initial assessment, but it is not a substitute for a backup or a complete recovery strategy.

### 🖆 Repair an ext4 Filesystem

After backing up important data and confirming the correct unmounted partition, run:

```bash
sudo e2fsck -f /dev/sdb1
```

Review the reported problems and respond to repair prompts appropriately.

For an unattended repair that automatically accepts proposed fixes:

```bash
sudo e2fsck -fy /dev/sdb1
```

Use automatic repair only when you understand the consequences and have protected important data. It may discard or reconstruct damaged metadata and can result in lost files.

### 🖆 Check the Filesystem After Repair

Run another check:

```bash
sudo e2fsck -f /dev/sdb1
```

If the filesystem is clean, mount it:

```bash
sudo mkdir -p /mnt/recovered
sudo mount /dev/sdb1 /mnt/recovered
```

Inspect the recovered files before returning the filesystem to normal use.

### 🖆 Repair the Root Filesystem

The root filesystem cannot normally be repaired while it is actively mounted and being used by the running operating system.

Use one of these approaches:

* Boot from an Ubuntu Live USB.
* Enter a suitable recovery environment.
* Use a separate maintenance system.

From the Live USB:

```bash
lsblk -f
```

Identify the Linux root partition, then ensure it is not mounted.

Run the filesystem check:

```bash
sudo e2fsck -f /dev/nvme0n1p2
```

Replace the example partition with the actual root partition.

Do not run `e2fsck` against a mounted root filesystem.

# 🗁 Repairing XFS Filesystems

### 🖆 Inspect XFS Filesystem Information

Identify the XFS partition:

```bash
lsblk -f
```

Inspect filesystem metadata:

```bash
sudo xfs_info /dev/sdb1
```

### 🖆 Perform a Non-Modifying Check

Unmount the filesystem first.

Run:

```bash
sudo xfs_repair -n /dev/sdb1
```

The `-n` option performs a non-modifying examination and reports detected problems.

### 🖆 Repair an XFS Filesystem

If repair is necessary and important data has been backed up:

```bash
sudo xfs_repair /dev/sdb1
```

Do not run this command against a mounted filesystem.

### 🖆 Handle XFS Log Recovery

XFS may report that its log must be replayed.

In that situation, first try mounting the filesystem normally in a suitable maintenance environment so that log recovery can occur.

If the log is irrecoverably damaged, `xfs_repair -L` can clear the log:

```bash
sudo xfs_repair -L /dev/sdb1
```

This operation can cause loss of metadata updates that were present in the log. It should be considered a last resort after evaluating recovery options and protecting the data.

# 🗁 Repairing Btrfs Filesystems

### 🖆 Inspect Btrfs Filesystem Information

Identify the filesystem:

```bash
sudo btrfs filesystem show
```

Inspect filesystem usage:

```bash
sudo btrfs filesystem usage /mount/point
```

Inspect device statistics:

```bash
sudo btrfs device stats /mount/point
```

### 🖆 Perform a Non-Modifying Check

Unmount the filesystem before running a structural check:

```bash
sudo btrfs check --readonly /dev/sdb1
```

This checks filesystem structures without attempting repairs.

### 🖆 Understand Btrfs Repair Risks

Btrfs includes checksums, redundancy features, snapshots, and other mechanisms that can help detect or recover from certain types of damage.

However, not every Btrfs error requires `btrfs check --repair`.

Avoid running:

```bash
sudo btrfs check --repair /dev/sdb1
```

unless the appropriate recovery procedure has been established for the specific problem.

An incorrect repair operation can make filesystem damage worse.

For some Btrfs data checksum problems, recovery from a healthy redundant copy may be possible through a scrub.

On a mounted filesystem:

```bash
sudo btrfs scrub start -B /mount/point
```

Inspect scrub status:

```bash
sudo btrfs scrub status /mount/point
```

A scrub can verify data and metadata checksums and repair certain errors when a valid redundant copy is available.

Do not assume that scrub can repair every form of corruption.

# 🗁 Repairing FAT32 and exFAT Filesystems

### 🖆 Repairing FAT32

Install the FAT filesystem utilities:

```bash
sudo apt update
sudo apt install dosfstools
```

Ensure the partition is unmounted:

```bash
sudo umount /dev/sdb1
```

Perform a check:

```bash
sudo fsck.fat -n /dev/sdb1
```

Run an interactive repair if needed:

```bash
sudo fsck.fat -r /dev/sdb1
```

The `-r` option requests interactive repair.

### 🖆 Repairing exFAT

Install exFAT utilities:

```bash
sudo apt update
sudo apt install exfatprogs
```

Check the filesystem:

```bash
sudo fsck.exfat -n /dev/sdb1
```

Run repair when appropriate:

```bash
sudo fsck.exfat /dev/sdb1
```

Review the utility output and confirm that the partition is unmounted before repair.

# 🗁 Handling NTFS Filesystem Errors

### 🖆 Understand NTFS Repair Limitations

NTFS is primarily a Windows filesystem. Linux can access NTFS through supported drivers and utilities, but full filesystem repair is best performed using Windows tools.

Linux `ntfsfix` is not a Linux equivalent of the complete Windows `chkdsk` utility.

It can fix certain fundamental inconsistencies, reset the NTFS journal, and schedule a consistency check for the next Windows boot. It cannot repair every NTFS problem.

### 🖆 Inspect the NTFS Partition

Identify the partition:

```bash
lsblk -f
```

Check its filesystem signature:

```bash
sudo blkid /dev/sdb1
```

Ensure the filesystem is not mounted.

### 🖆 Run a Limited NTFS Repair

Install the NTFS utilities if needed:

```bash
sudo apt update
sudo apt install ntfs-3g
```

Run:

```bash
sudo ntfsfix /dev/sdb1
```

This may resolve certain basic NTFS inconsistencies, but it does not replace a full Windows filesystem check.

### 🖆 Perform a Full Check in Windows

Connect the storage device to Windows.

Open Command Prompt as Administrator and run:

```cmd
chkdsk X: /f
```

Replace `X:` with the correct drive letter.

For a more thorough examination that includes locating bad sectors and attempting to recover readable information, Windows provides:

```cmd
chkdsk X: /r
```

The `/r` operation can take considerably longer, especially on large or unhealthy drives.

If the device is showing signs of physical failure, consider imaging or recovering its data before running intensive scans.

### 🖆 Handle BitLocker-Encrypted NTFS Volumes

A BitLocker-encrypted partition must be unlocked before its underlying NTFS filesystem can be accessed.

The general sequence is:

```text
Physical device
    ↓
BitLocker-encrypted partition
    ↓
Unlock using the appropriate recovery credentials
    ↓
Unlocked mapped block device
    ↓
NTFS filesystem
    ↓
Mount and access files
```

Do not run NTFS repair commands against the encrypted container itself. Identify the unlocked mapped device and verify that it contains NTFS before using filesystem-specific utilities.

If the unlocked NTFS filesystem is dirty or inconsistent, prefer a full Windows `chkdsk` check when possible.

For a practical BitLocker and NTFS mounting-error procedure, see the guidance in `06-mount-failure.md`.

# 🗁 Handling Read-Only Filesystem Errors

### 🖆 Why Linux Remounts a Filesystem as Read-Only

Linux may remount a filesystem as read-only after detecting serious errors.

This behavior helps prevent additional filesystem damage.

Possible causes include:

* Filesystem metadata errors.
* Storage device I/O failures.
* Hardware or controller problems.
* Filesystem driver errors.
* Explicit read-only mount configuration.

### 🖆 Check Mount Status

Inspect the mount options:

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /mount/point
```

Check whether the filesystem is mounted with `ro` or `rw`.

Inspect recent kernel messages:

```bash
sudo dmesg -T | tail -n 100
```

### 🖆 Do Not Force Read-Write Access Immediately

Avoid immediately executing:

```bash
sudo mount -o remount,rw /mount/point
```

If the filesystem was remounted read-only because of corruption or hardware errors, forcing write access may worsen the damage.

First identify the cause, protect important data, and perform the appropriate offline filesystem check.

Only remount as read-write after confirming that the underlying issue has been resolved and the filesystem can safely accept writes.

# 🗁 Diagnosing Input/Output Errors

### 🖆 Identify the Error Source

An I/O error can originate from several layers:

* Physical storage media.
* Storage controller.
* USB or SATA connection.
* Device driver.
* Filesystem.
* Kernel block layer.

Check kernel messages:

```bash
sudo dmesg -T | grep -Ei 'I/O error|buffer I/O|blk_update_request|reset|failed'
```

Inspect SMART health information where supported:

```bash
sudo smartctl -a /dev/sda
```

### 🖆 Check Device Connectivity

For external USB drives, inspect connected devices:

```bash
lsusb
```

Inspect block-device information:

```bash
lsblk -o NAME,TRAN,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
```

Review recent kernel messages after reconnecting a device:

```bash
sudo journalctl -k -b --since "10 minutes ago"
```

If the device repeatedly disconnects or produces I/O errors:

* Try a known-good cable.
* Try another USB port.
* Avoid unpowered USB hubs when power is insufficient.
* Check the power supply for external drives.
* Test the device on another computer if safe.

Repeated I/O errors across different systems strongly suggest a device or connection problem.

# 🗁 Filesystem Repair Decision Flow

### 🖆 Diagnostic Workflow

The following workflow helps determine the appropriate next step without applying the wrong repair utility.

```mermaid
flowchart TD
    A["Filesystem error reported"] --> B["Identify device and filesystem"]
    B --> C["Inspect kernel logs and device health"]
    C --> D{"Hardware I/O errors?"}
    D -->|Yes| E["Prioritize data recovery or disk imaging"]
    D -->|No| F["Back up important data"]
    F --> G["Unmount affected filesystem"]
    G --> H{"Identify filesystem type"}
    H -->|ext2/ext3/ext4| I["Run e2fsck"]
    H -->|XFS| J["Run xfs_repair"]
    H -->|Btrfs| K["Inspect with Btrfs tools"]
    H -->|FAT32| L["Run fsck.fat"]
    H -->|exFAT| M["Run fsck.exfat"]
    H -->|NTFS| N["Use Windows chkdsk where possible"]
    I --> O["Review repair results"]
    J --> O
    K --> O
    L --> O
    M --> O
    N --> O
    O --> P{"Filesystem healthy?"}
    P -->|Yes| Q["Mount and verify data"]
    P -->|No| R["Investigate further or recover data"]
    Q --> S["Monitor storage health"]
```

# 🗁 Preventing Filesystem Corruption

### 🖆 Shut Down the System Properly

Use a normal shutdown:

```bash
sudo shutdown -h now
```

Avoid forced power-off operations while storage activity is in progress.

### 🖆 Safely Remove External Drives

Before disconnecting an external storage device, identify its mount point:

```bash
findmnt
```

Unmount it:

```bash
sudo umount /media/$USER/DriveName
```

Alternatively, use the desktop file manager's Eject or Safely Remove option.

Confirm that the device is no longer mounted before physically disconnecting it.

### 🖆 Maintain Reliable Power

Use a reliable power supply and consider a UPS for desktop systems and servers.

For laptops, avoid interrupting critical disk operations by allowing the battery to become completely depleted.

### 🖆 Monitor Storage Health

Install SMART monitoring tools:

```bash
sudo apt install smartmontools
```

Review storage health periodically:

```bash
sudo smartctl -a /dev/sda
```

Consider scheduled monitoring for systems that handle important data.

### 🖆 Keep Backups

Maintain independent backups of important files.

A practical backup strategy can include:

* A local backup on a separate storage device.
* An additional backup on another physical device or location.
* Versioned or historical backups.
* Periodic verification that backups can actually be restored.

A filesystem check is not a substitute for a backup.

### 🖆 Keep the System Updated

Update the operating system and relevant storage components:

```bash
sudo apt update
sudo apt upgrade
```

Updates can provide kernel, driver, and filesystem-related fixes.

### 🖆 Avoid Unsafe Storage Operations

Avoid:

* Disconnecting removable drives during writes.
* Running filesystem repair utilities against mounted filesystems.
* Using the wrong repair utility for a filesystem.
* Forcing read-write access after unexplained filesystem errors.
* Running destructive disk commands without verifying the target.
* Ignoring repeated storage I/O errors.
* Treating a successful mount as proof that the storage device is healthy.

# 🗁 Common Mistakes and Troubleshooting Notes

### 🖆 Running fsck on a Mounted Filesystem

**Problem:** Filesystem repair commands are executed while the target filesystem is mounted and active.

**Why it is problematic:** The filesystem may change during the check, producing inconsistent results or further damage.

**Solution:** Unmount the filesystem first. Use a Live USB or maintenance environment for root filesystem repair.

### 🖆 Using the Wrong Repair Utility

**Problem:** Running `e2fsck` against an XFS, Btrfs, or NTFS partition.

**Why it is problematic:** Filesystem utilities interpret metadata according to their own filesystem format.

**Solution:** Identify the filesystem with `lsblk -f` or `blkid` and use the matching utility.

### 🖆 Treating Every I/O Error as Filesystem Corruption

**Problem:** Repeatedly running filesystem repair commands when the storage device is physically failing.

**Why it is problematic:** Additional reads and writes can reduce the chance of recovering important data.

**Solution:** Inspect kernel logs and device health. Prioritize imaging or data recovery when hardware failure is suspected.

### 🖆 Using ntfsfix as a Complete NTFS Repair

**Problem:** Assuming `ntfsfix` performs the same repair as Windows `chkdsk`.

**Why it is problematic:** `ntfsfix` only handles a limited set of NTFS issues.

**Solution:** Use Windows `chkdsk` for a full NTFS consistency check when possible.

### 🖆 Formatting a Damaged Partition Immediately

**Problem:** Formatting the partition to eliminate filesystem errors without first recovering its contents.

**Why it is problematic:** Formatting can destroy filesystem metadata and make recovery more difficult.

**Solution:** Back up or recover important data first. Only recreate a filesystem when data preservation is no longer required and the storage device is considered healthy.

### 🖆 Ignoring Repeated Filesystem Errors

**Problem:** Repairing the same filesystem repeatedly without investigating why the problem returns.

**Why it is problematic:** An underlying hardware, power, driver, or connection issue may remain unresolved.

**Solution:** Inspect SMART data, kernel logs, device connections, and power stability.

# 🗁 Practical Troubleshooting Checklist

### 🖆 Before Repair

* [ ] Identify the correct physical storage device.
* [ ] Identify the affected partition.
* [ ] Confirm the filesystem type.
* [ ] Inspect kernel logs for storage errors.
* [ ] Check device health where supported.
* [ ] Back up or image important data.
* [ ] Confirm that the target filesystem is unmounted.
* [ ] Select the correct filesystem-specific repair utility.

### 🖆 After Repair

* [ ] Review the repair utility's output.
* [ ] Run a follow-up filesystem check when appropriate.
* [ ] Mount the filesystem.
* [ ] Verify important files and directories.
* [ ] Inspect kernel logs for recurring errors.
* [ ] Check storage health again if hardware problems were suspected.
* [ ] Update backups.
* [ ] Monitor the device for recurring problems.

# 🗁 Useful Commands Reference

| Purpose | Command |
|---|---|
| List block devices | `lsblk -f` |
| Identify filesystem signatures | `sudo blkid` |
| Inspect mounted filesystems | `findmnt` |
| Check disk usage | `df -hT` |
| Inspect kernel messages | `sudo dmesg -T` |
| Inspect kernel journal | `sudo journalctl -k -b` |
| Check SMART information | `sudo smartctl -a /dev/sda` |
| Identify processes using a device | `sudo fuser -vm /dev/sdb1` |
| Check ext filesystems | `sudo e2fsck -fn /dev/sdb1` |
| Repair ext filesystems | `sudo e2fsck -f /dev/sdb1` |
| Check XFS | `sudo xfs_repair -n /dev/sdb1` |
| Repair XFS | `sudo xfs_repair /dev/sdb1` |
| Check Btrfs | `sudo btrfs check --readonly /dev/sdb1` |
| Check FAT32 | `sudo fsck.fat -n /dev/sdb1` |
| Check exFAT | `sudo fsck.exfat -n /dev/sdb1` |
| Limited NTFS repair | `sudo ntfsfix /dev/sdb1` |
| Mount a partition | `sudo mount /dev/sdb1 /mnt/recovered` |
| Unmount a partition | `sudo umount /dev/sdb1` |

# 🗁 Key Takeaways

* Filesystem corruption can result from unexpected shutdowns, unsafe removal, software problems, or failing storage hardware.
* Identify the device and filesystem type before attempting repairs.
* Back up important data before modifying damaged filesystem metadata.
* Unmount filesystems before running offline repair utilities.
* Use filesystem-specific tools such as `e2fsck`, `xfs_repair`, and `fsck.exfat`.
* Use Windows `chkdsk` for comprehensive NTFS repair when possible.
* Treat repeated I/O errors as potential hardware failures.
* Never assume that a successful filesystem repair guarantees a healthy storage device.
* Maintain independent backups and monitor storage health to reduce the impact of future failures.
