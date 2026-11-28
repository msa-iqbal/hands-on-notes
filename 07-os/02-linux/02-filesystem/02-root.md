# Linux Root Directory (`/`)

The root directory (`/`) is the top-level directory of the Linux filesystem hierarchy. Every file, directory, device interface, and mounted filesystem is accessible through this unified directory tree.

Unlike operating systems that organize storage around separate drive letters, Linux presents filesystem resources under a single root.

Understanding `/` is fundamental to navigating Linux, managing storage, configuring services, troubleshooting boot problems, and administering servers.

# 🗁 Understanding the Root Directory

### 🖆 What Is the Root Directory?

The root directory is the starting point of the Linux filesystem hierarchy.

Its path is represented by a single forward slash:

```text
/
```

All absolute paths begin from this location.

Examples:

```text
/etc/hostname
/home/alice/Documents
/var/log/syslog
/usr/bin/python3
/boot/grub
```

The root directory is created as part of the filesystem structure and is required for the operating system to function.

### 🖆 Root Directory vs Root User

The root directory and root user are different concepts.

| Concept | Meaning |
|---|---|
| `/` | Top-level filesystem directory |
| `root` | Superuser account |
| `/root` | Home directory of the root user |
| `root:root` | Common ownership notation for the root user and group |

The root user can access protected system resources, while `/` is simply the top-level directory.

Inspect the root user's account:

```bash
getent passwd root
```

Example output:

```text
root:x:0:0:root:/root:/bin/bash
```

The fields indicate:

* Username: `root`
* UID: `0`
* Primary GID: `0`
* Description: `root`
* Home directory: `/root`
* Login shell: `/bin/bash`

### 🖆 Absolute Paths from Root

An absolute path starts with `/` and identifies a location independently of the current working directory.

Examples:

```bash
/etc/hosts
/var/log
/home/alice
/usr/bin
```

Navigate using an absolute path:

```bash
cd /var/log
```

Print the current location:

```bash
pwd
```

### 🖆 Root Directory as a Namespace

Linux provides a unified filesystem namespace.

Different storage devices and filesystem types can be attached at different locations within the root directory tree.

For example:

```text
/
├── boot
├── dev
├── etc
├── home
├── mnt
│   └── external
├── proc
├── sys
├── usr
└── var
```

The directory `/mnt/external` might be a mount point backed by a separate disk partition.

Applications can access it using an ordinary filesystem path without needing to know the underlying device.

# 🗁 Exploring the Root Directory

### 🖆 List Root Directory Contents

Use `ls` to inspect the root directory:

```bash
ls /
```

Display detailed information:

```bash
ls -lah /
```

Display only directories:

```bash
find / -maxdepth 1 -type d
```

Display hidden entries:

```bash
ls -la /
```

### 🖆 Understand Directory Metadata

Use `stat` to inspect root directory metadata:

```bash
stat /
```

Example output:

```text
File: /
Size: 4096
Access: (0755/drwxr-xr-x)
Uid: (0/root)
Gid: (0/root)
```

Important metadata includes:

* File type.
* Permissions.
* Ownership.
* Size.
* Access time.
* Modification time.
* Metadata change time.

Directory sizes reported by `stat` represent directory metadata storage, not the total size of all files underneath it.

### 🖆 Inspect Root Directory Permissions

Run:

```bash
ls -ld /
```

A typical permission representation is:

```text
drwxr-xr-x root root /
```

Interpretation:

| Permission | Meaning |
|---|---|
| `d` | Directory |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `r-x` | Other users' permissions |

The root directory commonly uses permissions `0755`.

This allows users to traverse and list the directory while restricting modifications to its owner or privileged administrators.

### 🖆 Inspect Root Directory Ownership

Run:

```bash
stat -c '%n %U:%G %a' /
```

Typical output:

```text
/: root:root 755
```

Inspect ownership using numeric IDs:

```bash
stat -c '%n %u:%g' /
```

Ownership and permissions are important for maintaining filesystem integrity.

# 🗁 Mounting Filesystems Under Root

### 🖆 What Is a Mount Point?

A mount point is a directory where a filesystem becomes accessible within the existing directory hierarchy.

For example:

```text
/
└── mnt
    └── external
```

If a USB drive is mounted at `/mnt/external`, its files become accessible through that path.

The mount point is not the storage device itself. It is the directory where the filesystem is attached.

### 🖆 Mount a Filesystem

Create a mount point:

```bash
sudo mkdir -p /mnt/external
```

Identify available storage devices:

```bash
lsblk -f
```

Mount a partition:

```bash
sudo mount /dev/sdb1 /mnt/external
```

Inspect the mount:

```bash
findmnt /mnt/external
```

List its contents:

```bash
ls -lah /mnt/external
```

The device name `/dev/sdb1` is an example. Identify the correct device before mounting anything.

### 🖆 Unmount a Filesystem

Unmount the filesystem:

```bash
sudo umount /mnt/external
```

Verify that it is no longer mounted:

```bash
findmnt /mnt/external
```

Unmounting removes the filesystem attachment without deleting the underlying data.

### 🖆 Root Filesystem and Separate Mounts

A Linux system may use multiple filesystems mounted at different directories.

Example:

```text
/
├── boot       → Separate boot partition
├── home       → Separate home filesystem
├── var        → Separate variable-data filesystem
├── proc       → proc filesystem
├── sys        → sysfs filesystem
└── dev        → devtmpfs or related device filesystem
```

This design provides flexibility in storage allocation and system administration.

### 🖆 Inspect Mounted Filesystems

Display the filesystem mount hierarchy:

```bash
findmnt
```

Display the root filesystem:

```bash
findmnt /
```

Display filesystem types and capacity:

```bash
df -hT
```

Display block devices and their mount points:

```bash
lsblk -f
```

### 🖆 Root Filesystem in `/etc/fstab`

The `/etc/fstab` file defines filesystems that should be mounted automatically.

Example:

```text
UUID=example-uuid / ext4 defaults 0 1
UUID=home-uuid /home ext4 defaults 0 2
UUID=data-uuid /data ext4 defaults 0 2
```

Typical fields:

| Field | Purpose |
|---|---|
| Device or UUID | Filesystem identifier |
| Mount point | Directory where it is attached |
| Filesystem type | Filesystem implementation |
| Options | Mount behavior |
| Dump | Legacy dump utility setting |
| Pass | Filesystem check order |

Inspect the configuration:

```bash
cat /etc/fstab
```

System administrators should validate changes before rebooting:

```bash
sudo findmnt --verify
```

# 🗁 Root Filesystem Architecture

### 🖆 Root Filesystem (`rootfs`)

The root filesystem is the filesystem mounted at `/`.

It provides the base directory structure required by the running operating system.

It commonly contains:

* Essential system commands.
* System configuration.
* Library directories.
* Device interfaces.
* User directories.
* Application data directories.
* Boot-related mount points.

The root filesystem may reside on a physical disk, logical volume, encrypted volume, network filesystem, or another supported storage backend.

### 🖆 Initial RAM Filesystem

During boot, Linux may use an initial RAM filesystem, commonly called `initramfs`.

It provides temporary userspace tools and drivers needed to locate and mount the actual root filesystem.

A simplified boot sequence:

```text
Firmware
   |
   v
Bootloader
   |
   v
Linux Kernel
   |
   v
Initramfs
   |
   v
Locate and mount real root filesystem
   |
   v
Start initial userspace process
   |
   v
System services
```

The initramfs is especially important when the root filesystem depends on drivers, storage controllers, encryption, or logical volume management that must be initialized before the real root can be mounted.

### 🖆 Virtual Filesystems Under Root

Some directories under `/` expose kernel interfaces rather than ordinary persistent storage.

Examples:

| Mount Point | Filesystem | Purpose |
|---|---|---|
| `/proc` | proc | Process and kernel information |
| `/sys` | sysfs | Devices and kernel subsystems |
| `/dev` | devtmpfs or related mechanisms | Device interfaces |
| `/run` | Usually tmpfs | Runtime system data |

Inspect these mounts:

```bash
findmnt /proc
findmnt /sys
findmnt /dev
findmnt /run
```

Their contents are generated or managed dynamically.

### 🖆 Virtual Filesystem Layer

Linux uses the Virtual Filesystem Switch (VFS) to provide a common interface for different filesystem implementations.

Examples include:

* ext4
* XFS
* Btrfs
* FAT32
* exFAT
* NTFS
* NFS
* tmpfs

Applications normally use standard filesystem operations such as `open()`, `read()`, `write()`, and `close()`.

The VFS routes these operations to the appropriate filesystem implementation.

This abstraction allows different filesystem types to coexist under the same root directory tree.

# 🗁 Working with the Root Directory

### 🖆 Navigate to Root

Change the current directory to `/`:

```bash
cd /
```

Confirm:

```bash
pwd
```

Output:

```text
/
```

### 🖆 Navigate to the Root User's Home

Use:

```bash
cd /root
```

Access generally requires root privileges.

A convenient alternative when working in a root shell is:

```bash
cd ~
```

Remember that `~` resolves to the current user's home directory, which changes depending on the account.

### 🖆 Use Root-Relative Paths in Scripts

Absolute paths are useful in system scripts because their meaning does not depend on the current working directory.

Example:

```bash
#!/usr/bin/env bash

LOG_DIRECTORY="/var/log"
CONFIG_FILE="/etc/hosts"

if [[ -d "$LOG_DIRECTORY" ]]; then
    echo "Log directory exists"
fi

if [[ -f "$CONFIG_FILE" ]]; then
    echo "Configuration file exists"
fi
```

This is generally more predictable than relying on relative paths in administrative scripts.

### 🖆 Search from the Root Directory

Find a configuration file:

```bash
sudo find /etc -name "*.conf"
```

Find files with a particular name:

```bash
sudo find / -name "hostname" 2>/dev/null
```

Find large files while staying on the root filesystem:

```bash
sudo find / -xdev -type f -size +500M -print
```

The `-xdev` option prevents traversal into other mounted filesystems.

### 🖆 Measure Root Filesystem Usage

Check root filesystem capacity:

```bash
df -h /
```

Measure directory usage:

```bash
sudo du -sh /var
sudo du -sh /usr
sudo du -sh /home
```

Display the largest directories directly under `/`:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

This helps identify which directories consume the most space on the root filesystem.

# 🗁 Root Directory Administration

### 🖆 Why Root Filesystem Capacity Matters

The root filesystem contains resources required for system operation.

If it becomes full, the operating system may experience:

* Failed application writes.
* Package installation failures.
* Logging problems.
* Database failures.
* Service startup problems.
* System instability.

Check available capacity:

```bash
df -h /
```

Check inode availability:

```bash
df -i /
```

A filesystem can run out of inodes even when free storage capacity remains.

### 🖆 Protect Critical Root Directories

Important system directories should retain appropriate ownership and permissions.

Examples:

* `/etc` should remain protected against unauthorized modification.
* `/usr` should contain trusted system software.
* `/boot` should retain the files required for booting.
* `/var` should have sufficient capacity for logs and application data.
* `/root` should remain restricted to privileged access.

Avoid changing permissions recursively across system directories without understanding the consequences.

### 🖆 Avoid Unnecessary Files in `/`

The root directory should remain organized according to system conventions.

Avoid creating arbitrary application files directly under `/`.

Prefer appropriate locations:

| Requirement | Suitable location |
|---|---|
| System configuration | `/etc` |
| User documents | `/home` |
| Runtime data | `/run` |
| Temporary files | `/tmp` |
| Persistent application state | `/var/lib` |
| Application logs | `/var/log` |
| Optional application software | `/opt` |
| Local administrative scripts | `/usr/local/bin` |
| Service data | `/srv` |

### 🖆 Recovery Considerations

If the root filesystem becomes unavailable or corrupted, the operating system may fail to boot normally.

Recovery approaches can include:

* Booting into rescue mode.
* Using a live Linux environment.
* Inspecting storage devices with `lsblk`.
* Checking filesystem metadata and health.
* Mounting the root filesystem manually.
* Repairing filesystem errors using the appropriate filesystem tools.
* Restoring important files from backups.

Filesystem repair procedures depend on the filesystem type and should be performed with the filesystem in an appropriate state, commonly unmounted.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore `/`

Run:

```bash
cd /
pwd
ls -lah /
stat /
```

Record the root directory's owner, permissions, and major subdirectories.

### 🖆 Exercise: Compare `/` and `/root`

Run:

```bash
ls -ld /
sudo ls -ld /root
getent passwd root
```

Explain the difference between the filesystem root and the root user's home directory.

### 🖆 Exercise: Inspect Mount Points

Run:

```bash
findmnt /
findmnt -R /
lsblk -f
df -hT
```

Identify the device or filesystem backing `/` and determine whether `/home`, `/boot`, or other directories are separate mounts.

### 🖆 Exercise: Identify Large Directories

Run:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

Identify the largest directories and explain why their contents might grow.

### 🖆 Exercise: Inspect the Root Filesystem Configuration

Run:

```bash
cat /etc/fstab
sudo findmnt --verify
```

Identify the root filesystem entry and explain its mount options.

### 🖆 Exercise: Create a Root Filesystem Report

Create a script named `root-filesystem-report.sh`:

```bash
#!/usr/bin/env bash

echo "Linux Root Filesystem Report"
echo "============================"

echo
echo "Current directory:"
pwd

echo
echo "Root filesystem:"
findmnt /

echo
echo "Filesystem capacity:"
df -h /

echo
echo "Inode usage:"
df -i /

echo
echo "Root directory permissions:"
stat -c '%A %U:%G %n' /

echo
echo "Top-level directories:"
find / -maxdepth 1 -type d -print
```

Make it executable:

```bash
chmod +x root-filesystem-report.sh
```

Run it:

```bash
./root-filesystem-report.sh
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What does `/` represent in Linux?
2. Why do all absolute paths begin with `/`?
3. What is the difference between `/` and `/root`?
4. What is a mount point?
5. Can multiple filesystems exist under the same root directory?
6. What is the purpose of `/etc/fstab`?
7. What does `findmnt` display?
8. What is the purpose of initramfs?
9. What role does VFS play in Linux?
10. What is the difference between a persistent filesystem and a virtual filesystem?
11. How can you identify the filesystem backing `/`?
12. What is the difference between disk capacity and inode availability?
13. Why should the root filesystem have sufficient free space?
14. What does the `-xdev` option do when using `find`?
15. Why should arbitrary application files not be placed directly under `/`?

# 🗁 Key Takeaways

* `/` is the top-level directory of the Linux filesystem hierarchy.
* Every absolute filesystem path begins at `/`.
* `/root` is the home directory of the root user, not the filesystem root.
* Linux presents different storage devices through one unified directory tree.
* Mount points attach filesystems to directories.
* The root filesystem provides the base environment needed by Linux.
* Initramfs helps prepare and mount the actual root filesystem during boot.
* VFS provides a common interface to different filesystem implementations.
* `findmnt`, `lsblk`, `df`, `du`, and `stat` are useful tools for inspecting the root filesystem.
* Root filesystem capacity, permissions, and integrity are essential to system reliability.
