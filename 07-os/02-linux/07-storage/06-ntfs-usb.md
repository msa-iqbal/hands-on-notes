# Working with NTFS Drives and USB Storage in Linux

Linux supports many storage devices, including USB flash drives, external hard disks, memory cards, and portable SSDs.

These devices may use different filesystems. NTFS is commonly used by Windows, while USB storage devices may use NTFS, FAT32, exFAT, ext4, or other filesystems.

Understanding filesystem compatibility, device identification, mounting, permissions, and safe removal is essential when working with removable storage in Linux.

# 🗁 Understanding NTFS

NTFS stands for **New Technology File System**.

It is the default filesystem used by modern Windows installations.

NTFS supports:

* Large files and volumes.
* File and directory permissions.
* Journaling.
* Compression.
* Encryption through Windows technologies.
* Access control lists.
* Metadata management.

Linux can access NTFS filesystems using appropriate kernel and userspace support.

### 🖆 NTFS Compatibility with Linux

Linux supports reading and writing NTFS storage.

Modern Linux distributions commonly use the `ntfs3` kernel driver or the `ntfs-3g` userspace driver.

| Driver | Description |
|---|---|
| `ntfs3` | Linux kernel NTFS driver |
| `ntfs-3g` | Userspace NTFS driver based on FUSE |

The available driver depends on the Linux kernel, distribution, and installed packages.

### 🖆 NTFS-3G

NTFS-3G provides NTFS read and write support through FUSE.

FUSE stands for Filesystem in Userspace.

It allows filesystems to be implemented outside the kernel.

Install NTFS-3G on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install ntfs-3g
```

Check the installed version:

```bash
ntfs-3g --version
```

Check whether the command is available:

```bash
command -v ntfs-3g
```

### 🖆 NTFS3 Kernel Driver

The `ntfs3` driver is included in modern Linux kernels.

Check the kernel version:

```bash
uname -r
```

Check whether the driver is available:

```bash
modinfo ntfs3
```

Inspect loaded filesystem modules:

```bash
lsmod | grep ntfs
```

The driver may be built directly into the kernel rather than appearing as a separately loaded module.

# 🗁 Identifying USB Storage Devices

Before mounting or modifying a USB device, identify the correct block device.

Linux represents storage devices through paths under `/dev/`.

Examples:

```text
/dev/sda
/dev/sdb
/dev/sdc
/dev/nvme0n1
/dev/mmcblk0
```

Partitions may appear as:

```text
/dev/sdb1
/dev/sdb2
/dev/nvme0n1p1
```

Never assume a USB device will always receive the same device name.

### 🖆 List Block Devices

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Display useful device details:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

Example:

```text
NAME   SIZE TYPE FSTYPE LABEL      UUID                                 MOUNTPOINTS
sda    100G disk
├─sda1  99G part ext4              aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee /
└─sda2   1G part swap
sdb     32G disk
└─sdb1  32G part ntfs   USB_DATA   12345678-1234-1234-1234-123456789abc
```

### 🖆 Inspect USB Devices

Use `lsusb` to display connected USB hardware:

```bash
lsusb
```

Display detailed USB device information:

```bash
sudo lsusb -v
```

The `lsusb` command identifies USB hardware, while `lsblk` identifies block devices created from storage hardware.

### 🖆 Inspect Kernel Messages

After connecting a USB storage device, inspect recent kernel messages:

```bash
sudo dmesg | tail -n 30
```

Follow kernel messages while connecting a device:

```bash
sudo dmesg -w
```

This can help identify:

* Device connection events.
* USB controller messages.
* Storage device names.
* Partition detection.
* Filesystem errors.
* Connection or I/O problems.

Press `Ctrl + C` to stop following messages.

### 🖆 Inspect Device Information with udev

Use `udevadm` to inspect device properties:

```bash
udevadm info --query=all --name=/dev/sdb1
```

Display selected properties:

```bash
udevadm info --query=property --name=/dev/sdb1
```

Replace `/dev/sdb1` with the actual device.

# 🗁 Understanding USB Storage Filesystems

USB storage devices may use different filesystem formats depending on their intended use.

### 🖆 FAT32

FAT32 is widely supported by operating systems, cameras, televisions, and embedded devices.

Advantages:

* Broad compatibility.
* Simple filesystem structure.
* Supported by many devices.

Limitations:

* Maximum individual file size is approximately 4 GiB minus 1 byte.
* No native Unix ownership and permission model.
* Less suitable for some modern storage requirements.

### 🖆 exFAT

exFAT is designed for flash storage and removable media.

Advantages:

* Supports large files.
* Works across modern Windows, Linux, and macOS systems.
* Suitable for external drives and large USB flash drives.

Install exFAT utilities on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install exfatprogs
```

Inspect an exFAT filesystem:

```bash
sudo fsck.exfat -n /dev/sdb1
```

The `-n` option requests a check without making repairs.

### 🖆 NTFS

NTFS is useful when a USB drive is primarily used with Windows systems.

Advantages:

* Supports large files.
* Supports journaling.
* Supports advanced Windows filesystem features.

Limitations:

* Compatibility and behavior can vary across Linux drivers.
* Windows-specific permissions and metadata do not always map directly to Linux permissions.
* Windows hibernation and Fast Startup can leave volumes in an unsafe state for cross-platform writing.

### 🖆 ext4

ext4 is a common Linux filesystem.

Advantages:

* Native Linux support.
* Unix ownership and permission support.
* Journaling.
* Good general-purpose performance.

Limitations:

* Not natively writable by Windows without additional software.
* Less convenient for devices that must work across many operating systems.

### 🖆 Filesystem Comparison

| Filesystem | Large files | Linux support | Cross-platform suitability |
|---|---|---|---|
| FAT32 | Limited | Yes | Very high |
| exFAT | Yes | Yes | Very high |
| NTFS | Yes | Yes | High |
| ext4 | Yes | Native | Primarily Linux |

# 🗁 Mounting NTFS USB Drives

Linux must mount a filesystem before ordinary users can access its contents through a directory.

A mount point is a directory where the filesystem becomes accessible.

### 🖆 Create a Mount Point

Create a directory:

```bash
sudo mkdir -p /mnt/usb
```

### 🖆 Mount Using the Automatic Driver

Linux may automatically select an available NTFS driver:

```bash
sudo mount /dev/sdb1 /mnt/usb
```

Inspect the mounted filesystem:

```bash
findmnt /mnt/usb
```

Check available space:

```bash
df -h /mnt/usb
```

List files:

```bash
ls -lah /mnt/usb
```

### 🖆 Mount Using the NTFS3 Driver

Explicitly select the kernel NTFS3 driver:

```bash
sudo mount -t ntfs3 /dev/sdb1 /mnt/usb
```

### 🖆 Mount Using NTFS-3G

Explicitly select NTFS-3G:

```bash
sudo mount -t ntfs-3g /dev/sdb1 /mnt/usb
```

Use the driver supported by your system.

### 🖆 Mount Read-Only

When you only need to inspect files, read-only mounting avoids filesystem writes:

```bash
sudo mount -o ro /dev/sdb1 /mnt/usb
```

Verify:

```bash
findmnt /mnt/usb
```

The mount options should indicate read-only access.

### 🖆 Unmount the USB Drive

Before physically disconnecting the device:

```bash
sudo umount /mnt/usb
```

Verify that it is no longer mounted:

```bash
findmnt /mnt/usb
```

A successful unmount normally produces no output from this command.

# 🗁 Managing NTFS Mount Permissions

NTFS does not provide the same native Unix permission model as ext4.

Linux NTFS drivers can expose ownership and permission behavior through mount options.

### 🖆 Set User Ownership

Find the current user's numeric UID:

```bash
id -u
```

Find the user's primary group ID:

```bash
id -g
```

Mount with explicit ownership:

```bash
sudo mount -t ntfs3 \
  -o uid=1000,gid=1000 \
  /dev/sdb1 /mnt/usb
```

Replace `1000` with the actual UID and GID.

### 🖆 Set Default File and Directory Permissions

For NTFS3, you can specify permission masks:

```bash
sudo mount -t ntfs3 \
  -o uid=1000,gid=1000,fmask=0133,dmask=0022 \
  /dev/sdb1 /mnt/usb
```

The options control the permissions exposed for files and directories.

* `uid`: Owner user ID.
* `gid`: Owner group ID.
* `fmask`: File permission mask.
* `dmask`: Directory permission mask.

For NTFS-3G, related options are also available, although driver-specific behavior can differ.

### 🖆 Understand Permission Masks

A permission mask removes permission bits from the default mode.

For example:

```text
Default mode:   0777
File mask:      0133
Result:         0644
```

For directories:

```text
Default mode:    0777
Directory mask:  0022
Result:          0755
```

This commonly produces:

```text
Files:       0644
Directories: 0755
```

### 🖆 Verify Mounted Permissions

Inspect the mount:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS /mnt/usb
```

Inspect ownership:

```bash
ls -ld /mnt/usb
```

Create a test file:

```bash
touch /mnt/usb/linux-test.txt
```

Verify:

```bash
ls -l /mnt/usb/linux-test.txt
```

# 🗁 Using USB Storage with Desktop Environments

Desktop environments such as GNOME and KDE Plasma commonly provide automatic removable-storage management.

When a USB device is connected, the desktop may:

1. Detect the device.
2. Identify its partitions.
3. Recognize the filesystem.
4. Display a notification.
5. Offer to mount the filesystem.
6. Open the mounted directory in the file manager.

### 🖆 GNOME Files

GNOME Files, also known as Nautilus, displays removable devices in its sidebar.

Typical workflow:

1. Connect the USB drive.
2. Open Files.
3. Select the device in the sidebar.
4. Browse its contents.
5. Use the eject or unmount control before disconnecting it.

### 🖆 KDE Plasma

Dolphin provides removable-storage integration.

Typical workflow:

1. Connect the USB drive.
2. Open Dolphin.
3. Select the removable device.
4. Browse files.
5. Safely remove or eject the device.

### 🖆 Check the Mount Location

Desktop-managed removable drives are commonly mounted under:

```text
/media/username/
```

Inspect mounted filesystems:

```bash
findmnt
```

Or:

```bash
lsblk -f
```

The exact mount location depends on the desktop environment and system configuration.

# 🗁 Safely Removing USB Storage

Removing a USB storage device without properly unmounting it can result in incomplete writes or filesystem corruption.

Linux may cache filesystem writes in memory before committing them to physical storage.

### 🖆 Why Safe Removal Matters

When an application writes a file:

1. Data may first enter memory buffers.
2. The kernel schedules storage writes.
3. The storage device receives the writes.
4. The device completes the operations.

Disconnecting the device too early can interrupt this process.

### 🖆 Flush Pending Writes

Use:

```bash
sync
```

This requests that pending filesystem data be written to storage.

### 🖆 Unmount the Filesystem

```bash
sudo umount /mnt/usb
```

Or unmount the actual mounted directory shown by `findmnt`.

### 🖆 Use UDisks for Desktop Storage

Many desktop Linux systems use UDisks for removable-device management.

Inspect block devices:

```bash
udisksctl status
```

Unmount a device:

```bash
udisksctl unmount -b /dev/sdb1
```

Power off a USB storage device when appropriate:

```bash
udisksctl power-off -b /dev/sdb
```

Use the whole device for the power-off operation, not a partition.

After successful unmounting and power-off, disconnect the device.

# 🗁 Handling Windows Fast Startup and Hibernation

Windows Fast Startup and hibernation can leave an NTFS volume in a state that Linux should not modify.

When Windows hibernates, filesystem state may be preserved for later restoration.

Writing to that filesystem from another operating system can conflict with the suspended Windows session.

### 🖆 Common Symptoms

You may encounter messages indicating:

* The NTFS volume is hibernated.
* The filesystem is unsafe.
* The volume is in an inconsistent state.
* The filesystem is scheduled for a consistency check.

### 🖆 Resolve the Problem in Windows

Boot into Windows and perform a full shutdown.

Disable Fast Startup if cross-platform access is regularly required.

Windows power configuration can be inspected using:

```powershell
powercfg /h off
```

This disables hibernation and Fast Startup functionality that depends on it.

Use the Windows shutdown process before reconnecting the drive to Linux.

### 🖆 Avoid Forcing Unsafe Writes

Do not force a read-write mount of a hibernated NTFS filesystem.

If the filesystem cannot be safely mounted for writing, use read-only access where supported or return to Windows to shut down and repair the volume properly.

# 🗁 Checking and Repairing NTFS Filesystems

NTFS filesystems may develop errors after unsafe removal, interrupted writes, or hardware problems.

Linux provides tools for inspecting NTFS volumes, but Windows remains the preferred environment for comprehensive NTFS repair.

### 🖆 Inspect NTFS Filesystem Information

Use:

```bash
sudo blkid /dev/sdb1
```

Check the filesystem type:

```bash
lsblk -f
```

### 🖆 Check with NTFS-3G

If NTFS-3G is installed:

```bash
sudo ntfsfix -n /dev/sdb1
```

The `-n` option requests a check without making changes.

### 🖆 Repair an NTFS USB Partition

For USB drives or partitions that are not mounting correctly, identify the device and inspect its filesystem before attempting repair.

**Identify the device:**

```bash
sudo fdisk -l
```

You can also inspect block devices and filesystem types:

```bash
lsblk -f
```

**Install NTFS support:**

```bash
sudo apt update
sudo apt install ntfs-3g
```

**Unmount the NTFS partition if it is mounted:**

```bash
sudo umount /dev/sdd1
```

**Repair an NTFS partition:**

```bash
sudo ntfsfix /dev/sdd1
```

Replace `/dev/sdd1` with the actual NTFS partition identified on your system.

Verify the partition again:

```bash
lsblk -f
```

Try mounting it:

```bash
sudo mkdir -p /mnt/usb
sudo mount /dev/sdd1 /mnt/usb
```

**Important:** `ntfsfix` performs limited NTFS repairs. It is not a complete replacement for Windows `chkdsk`. If the partition still has filesystem errors, connect it to Windows and run an appropriate filesystem check.

### 🖆 Understand ntfsfix

`ntfsfix` is not a Linux replacement for the Windows `chkdsk` utility.

It can address certain basic NTFS inconsistencies and reset some filesystem state, but it does not perform a complete NTFS consistency repair.

Use Windows for a more comprehensive repair:

```powershell
chkdsk E: /f
```

Replace `E:` with the correct Windows drive letter.

### 🖆 Check Before Repairing

Before running repair commands:

1. Identify the correct partition.
2. Confirm the filesystem type.
3. Unmount the filesystem.
4. Back up important data when possible.
5. Select the appropriate repair tool.

Do not run filesystem repair commands against an actively mounted filesystem.

# 🗁 Formatting USB Storage Devices

Formatting creates a new filesystem on a storage partition.

It destroys the existing filesystem structures and may make previous data inaccessible.

Always identify the correct device and partition before formatting.

### 🖆 Inspect the USB Device

```bash
lsblk -f
```

Confirm the device by checking:

* Device name.
* Capacity.
* Partition layout.
* Existing filesystem.
* Mount point.

### 🖆 Unmount the Partition

```bash
sudo umount /dev/sdb1
```

### 🖆 Format as exFAT

Install the required utilities:

```bash
sudo apt install exfatprogs
```

Format the partition:

```bash
sudo mkfs.exfat -n USB_DATA /dev/sdb1
```

The `-n` option specifies the filesystem label.

### 🖆 Format as FAT32

Install the required tools if necessary:

```bash
sudo apt install dosfstools
```

Format the partition:

```bash
sudo mkfs.fat -F 32 -n USB_DATA /dev/sdb1
```

### 🖆 Format as NTFS

Install NTFS-3G utilities:

```bash
sudo apt install ntfs-3g
```

Format the partition:

```bash
sudo mkfs.ntfs -f -L USB_DATA /dev/sdb1
```

The `-f` option requests a quick format.

### 🖆 Format as ext4

```bash
sudo mkfs.ext4 -L USB_DATA /dev/sdb1
```

### 🖆 Verify the New Filesystem

```bash
lsblk -f
```

Inspect the filesystem:

```bash
sudo blkid /dev/sdb1
```

Formatting should only be performed after verifying the exact target partition.

# 🗁 Working with USB Storage from the Terminal

### 🖆 Display Mounted USB Filesystems

```bash
findmnt -t ntfs,ntfs3,exfat,vfat,ext4
```

### 🖆 Display Filesystem Capacity

```bash
df -h
```

### 🖆 Display Directory Usage

```bash
du -sh /mnt/usb
```

### 🖆 Copy Files to USB Storage

```bash
cp ~/Documents/report.pdf /mnt/usb/
```

### 🖆 Copy a Directory

```bash
cp -r ~/Documents/project /mnt/usb/
```

### 🖆 Preserve File Attributes Where Supported

```bash
cp -a ~/Documents/project /mnt/usb/
```

Some Unix ownership, permission, and extended-attribute information cannot be represented by all removable filesystems.

### 🖆 Use rsync for File Transfers

```bash
rsync -avh --progress ~/Documents/project/ /mnt/usb/project/
```

The trailing slash on the source means that the contents of `project` are copied into the destination directory.

### 🖆 Verify Copied Data

Compare directory sizes:

```bash
du -sh ~/Documents/project
du -sh /mnt/usb/project
```

For stronger verification, compare file checksums:

```bash
sha256sum ~/Documents/project/example.txt
sha256sum /mnt/usb/project/example.txt
```

Matching checksums indicate matching file contents.

# 🗁 Troubleshooting USB Storage

### 🖆 USB Device Is Not Detected

Inspect USB hardware:

```bash
lsusb
```

Inspect block devices:

```bash
lsblk
```

Inspect recent kernel messages:

```bash
sudo dmesg | tail -n 50
```

Check the USB port, cable, power requirements, and device condition.

### 🖆 Partition Is Detected but Not Mounted

Inspect filesystem information:

```bash
lsblk -f
```

Check whether the required NTFS or exFAT tools are installed.

Try mounting the partition manually:

```bash
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
```

Inspect errors:

```bash
sudo dmesg | tail -n 30
```

### 🖆 NTFS Partition Is Read-Only

Inspect mount options:

```bash
findmnt -o SOURCE,TARGET,FSTYPE,OPTIONS /mnt/usb
```

Possible causes include:

* Explicit read-only mount options.
* Windows hibernation.
* An unclean NTFS filesystem.
* Filesystem errors.
* Hardware or device I/O problems.

Resolve the underlying condition rather than forcing read-write access.

### 🖆 Permission Denied

Inspect ownership and mount options:

```bash
ls -ld /mnt/usb
findmnt -o OPTIONS /mnt/usb
```

For NTFS, configure appropriate UID, GID, and permission masks when mounting.

Remember that NTFS ownership and permission presentation depends on the selected driver and mount configuration.

### 🖆 Device Is Busy During Unmount

An application or shell may still be using the mounted filesystem.

Check active users:

```bash
sudo fuser -vm /mnt/usb
```

Or:

```bash
sudo lsof +f -- /mnt/usb
```

Close applications using the device.

If your current terminal is inside the mount directory, move elsewhere:

```bash
cd ~
```

Then retry:

```bash
sudo umount /mnt/usb
```

### 🖆 I/O Errors

Inspect kernel messages:

```bash
sudo dmesg | tail -n 50
```

Check the device connection and physical condition.

Persistent I/O errors may indicate a failing USB device, cable, port, or storage controller.

Prioritize recovering important data before attempting filesystem modifications.

# 🗁 Best Practices for Removable Storage

### 🖆 Identify Devices Before Running Commands

Use:

```bash
lsblk -f
```

Never assume that a device will always be `/dev/sdb`.

### 🖆 Prefer UUIDs for Persistent Mounting

Device names can change between boots and connections.

Use filesystem UUIDs for stable mount configuration.

### 🖆 Safely Unmount Before Disconnecting

Use:

```bash
sudo umount /mnt/usb
sync
```

For desktop-managed devices, use the eject or safe-removal feature.

### 🖆 Choose a Suitable Filesystem

* Use exFAT for broad compatibility and large files.
* Use NTFS when Windows-specific compatibility is important.
* Use ext4 for Linux-focused storage.
* Use FAT32 when compatibility with older devices is required.

### 🖆 Maintain Backups

A removable USB drive should not be the only copy of important data.

Maintain another copy on separate storage or a remote backup system.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify a USB Storage Device

1. Connect a USB flash drive.
2. Run `lsusb`.
3. Run `lsblk -f`.
4. Identify its disk and partition.
5. Inspect the filesystem UUID and label.
6. Inspect kernel messages using `dmesg`.

### 🖆 Exercise: Mount an NTFS Partition

1. Install NTFS support if required.
2. Create `/mnt/usb`.
3. Mount the NTFS partition.
4. Inspect it with `findmnt`.
5. Read an existing file.
6. Create a test file if read-write access is safe.
7. Unmount the filesystem.

### 🖆 Exercise: Repair an NTFS Partition

1. Connect a disposable NTFS USB drive.
2. Identify the device using `sudo fdisk -l`.
3. Confirm the partition using `lsblk -f`.
4. Install `ntfs-3g` if necessary.
5. Unmount the NTFS partition.
6. Run `sudo ntfsfix` against the correct partition.
7. Review the command output.
8. Attempt to mount the partition again.
9. Document when Windows `chkdsk` is required.

### 🖆 Exercise: Format a Disposable USB Drive

Using a disposable USB device with no important data:

1. Identify the correct partition.
2. Unmount it.
3. Format it as exFAT.
4. Verify the filesystem type.
5. Mount it.
6. Copy a test file.
7. Verify the file checksum.
8. Safely remove the device.

### 🖆 Exercise: Troubleshoot a Read-Only NTFS Volume

1. Mount an NTFS test volume read-only.
2. Inspect its mount options.
3. Investigate the NTFS driver in use.
4. Review kernel messages.
5. Practice identifying possible Windows hibernation and filesystem-state issues.
6. Document the appropriate recovery workflow.

# 🗁 Knowledge Check

### 🖆 Questions

1. What does NTFS stand for?
2. Which operating system commonly uses NTFS by default?
3. What is the difference between `ntfs3` and `ntfs-3g`?
4. What is FUSE?
5. Which command lists block devices?
6. Which command displays connected USB hardware?
7. What does `lsblk -f` display?
8. What is the purpose of `findmnt`?
9. Why should USB storage be unmounted before physical removal?
10. What is the purpose of `udisksctl`?
11. What is the difference between NTFS and exFAT?
12. What is the maximum individual file size supported by FAT32?
13. Why can Windows hibernation affect NTFS write access from Linux?
14. What is the purpose of `ntfsfix`?
15. Is `ntfsfix` a complete replacement for Windows `chkdsk`?
16. Which command formats a partition as exFAT?
17. How can you identify a filesystem UUID?
18. How can you investigate a device that is busy during unmount?
19. Why are filesystem UUIDs useful for persistent mounting?
20. What should you verify before formatting a USB partition?

### 🖆 Answers

1. New Technology File System.
2. Windows.
3. `ntfs3` is a Linux kernel driver; `ntfs-3g` is a userspace driver using FUSE.
4. Filesystem in Userspace.
5. `lsblk`.
6. `lsusb`.
7. Block devices and their filesystem information.
8. It displays information about mounted filesystems.
9. To ensure pending writes are completed and reduce the risk of corruption.
10. It manages storage devices through UDisks.
11. NTFS is a Windows-oriented filesystem with advanced features; exFAT is designed for broad compatibility with removable storage and large files.
12. Approximately 4 GiB minus 1 byte.
13. Hibernation can leave the filesystem in a state that is unsafe for external writes.
14. It performs limited NTFS checks and repairs.
15. No.
16. `mkfs.exfat`.
17. `blkid`.
18. `fuser -vm` or `lsof`.
19. UUIDs remain more stable than dynamically assigned device names.
20. The correct device, partition, capacity, filesystem, mount status, and data-backup requirements.

# 🗁 Key Takeaways

* Linux supports NTFS, exFAT, FAT32, and ext4 removable storage.
* `ntfs3` and `ntfs-3g` provide NTFS support through different driver architectures.
* `lsblk`, `lsusb`, `blkid`, and `dmesg` are useful for identifying storage devices.
* A filesystem must be mounted before normal file access.
* NTFS ownership and permissions depend on driver and mount options.
* Windows hibernation and Fast Startup can prevent safe NTFS write access.
* `ntfsfix` provides limited repair functionality and does not replace `chkdsk`.
* Always unmount or safely eject USB storage before disconnecting it.
* Verify the target device carefully before formatting or modifying partitions.

# 🗁 Further Reading

* [Linux Kernel NTFS3 Documentation](https://docs.kernel.org/filesystems/ntfs3.html)
* [NTFS-3G Project](https://github.com/tuxera/ntfs-3g)
* [Ubuntu Documentation](https://documentation.ubuntu.com/)
* [Linux Manual: mount](https://man7.org/linux/man-pages/man8/mount.8.html)
* [Linux Manual: lsblk](https://man7.org/linux/man-pages/man8/lsblk.8.html)
* [Linux Manual: udisksctl](https://manpages.ubuntu.com/manpages/)
