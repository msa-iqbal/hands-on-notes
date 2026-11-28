# Filesystem Mounting

Filesystem mounting is the process of making a filesystem accessible through an operating system's directory hierarchy or filesystem namespace.

Storage devices, partitions, network shares, virtual filesystems, and other filesystem resources can be mounted so that applications and users can access their contents.

Mounting is a fundamental operating-system concept used in Linux, Unix-like systems, and other platforms.

# 🗁 Mounting Fundamentals

### 🖆 What Is Filesystem Mounting?

Mounting connects a filesystem to a location in the operating system's directory hierarchy.

That location is called a mount point.

For example, a separate storage partition can be mounted at:

```text
/data
```

After mounting, applications can access its contents through paths such as:

```text
/data/documents/report.txt
```

The storage device does not need to become a separate drive letter as it commonly does in Windows.

### 🖆 What Is a Mount Point?

A mount point is a directory where a filesystem becomes accessible.

Example:

```text
/
├── home
├── var
├── etc
└── data
```

If a separate filesystem is mounted at `/data`, accessing `/data` reaches the mounted filesystem rather than the underlying directory contents.

### 🖆 Why Mounting Is Required

Mounting allows an operating system to:

* Access storage partitions.
* Connect external storage devices.
* Attach network filesystems.
* Expose virtual filesystems.
* Organize multiple storage devices under one directory hierarchy.
* Apply filesystem-specific mount options.
* Control how storage resources are made available.

### 🖆 Mounting Architecture

A simplified mounting relationship:

```mermaid
flowchart TD
    A["Storage Device or Filesystem Source"] --> B["Filesystem Driver"]
    B --> C["Mount Operation"]
    C --> D["Mount Point"]
    D --> E["Directory Hierarchy"]
    E --> F["Applications and Users"]
```

The operating system's Virtual File System (VFS) provides a common interface through which applications interact with different filesystem implementations.

# 🗁 Linux Mounting Architecture

### 🖆 Virtual File System

The Virtual File System is a kernel abstraction that provides a common interface for filesystem operations.

Applications can use standard system calls without needing to understand every filesystem's internal implementation.

Examples of filesystem operations include:

* Opening files.
* Reading and writing data.
* Creating directories.
* Removing entries.
* Reading metadata.
* Resolving paths.

The VFS connects these operations to the appropriate filesystem implementation.

### 🖆 Filesystem Drivers

A filesystem driver implements the operations required to access a particular filesystem format or filesystem type.

Examples include:

* ext4
* XFS
* Btrfs
* FAT32
* exFAT
* NTFS
* NFS

A filesystem driver interprets the filesystem's structures and provides access through the kernel's filesystem interfaces.

### 🖆 Linux Mount Namespace

A mount namespace provides a process group with its own view of mounted filesystems.

Different processes can therefore see different mount arrangements.

Mount namespaces are important in:

* Containers.
* Application isolation.
* Sandboxed environments.
* Service management.
* Linux security architecture.

### 🖆 Linux Mount Hierarchy

Linux exposes mounted filesystems through a unified directory tree.

Example:

```text
/
├── boot
├── dev
├── etc
├── home
├── proc
├── run
├── sys
├── tmp
├── usr
└── var
```

Some directories commonly expose separate filesystems or special kernel interfaces.

The actual mount hierarchy depends on system configuration.

# 🗁 Mounting Storage Devices on Linux

### 🖆 Identifying Storage Devices

Before mounting a storage device, identify its device name and partition structure.

Use `lsblk`:

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Inspect block devices:

```bash
sudo fdisk -l
```

Display filesystem UUIDs:

```bash
sudo blkid
```

Example device names:

```text
/dev/sda
/dev/sda1
/dev/sda2
/dev/nvme0n1
/dev/nvme0n1p1
```

Device names depend on the storage hardware and kernel device enumeration.

### 🖆 Creating a Mount Point

Create a directory for the filesystem:

```bash
sudo mkdir -p /mnt/data
```

The directory will act as the mount point.

### 🖆 Mounting a Filesystem

Use the `mount` command:

```bash
sudo mount /dev/sdb1 /mnt/data
```

This command attaches the filesystem on `/dev/sdb1` to `/mnt/data`.

The filesystem must be supported and valid for the selected driver.

### 🖆 Specifying a Filesystem Type

The filesystem type can be specified explicitly:

```bash
sudo mount -t ext4 /dev/sdb1 /mnt/data
```

Examples:

```bash
sudo mount -t xfs /dev/sdb1 /mnt/data
sudo mount -t vfat /dev/sdb1 /mnt/data
sudo mount -t exfat /dev/sdb1 /mnt/data
```

The appropriate filesystem driver and utilities must be available.

### 🖆 Verifying a Mount

Display mounted filesystems:

```bash
findmnt
```

Inspect a specific mount point:

```bash
findmnt /mnt/data
```

Display disk usage:

```bash
df -hT
```

Display the mount table:

```bash
cat /proc/mounts
```

### 🖆 Accessing Mounted Storage

After mounting, use ordinary filesystem paths:

```bash
cd /mnt/data
ls -lah
```

Create a file:

```bash
sudo touch /mnt/data/test.txt
```

Read it:

```bash
ls -l /mnt/data/test.txt
```

Access permissions depend on the filesystem, mount options, ownership, and security configuration.

# 🗁 Unmounting Filesystems

### 🖆 What Is Unmounting?

Unmounting detaches a mounted filesystem from its mount point.

After unmounting, the filesystem is no longer accessible through that mount point.

Unmounting does not normally delete the filesystem's contents.

### 🖆 Unmounting with umount

Use:

```bash
sudo umount /mnt/data
```

A device can also be specified:

```bash
sudo umount /dev/sdb1
```

Specifying the mount point is generally clearer when working with multiple mount relationships.

### 🖆 Verifying Unmounting

Run:

```bash
findmnt /mnt/data
```

If the filesystem is no longer mounted there, the command will not report that mount.

Check disk usage:

```bash
df -hT
```

### 🖆 Busy Filesystem

A filesystem may be reported as busy when processes are using it.

Common causes include:

* A shell currently working inside the mount point.
* Open files.
* Running applications.
* Processes accessing directories on the filesystem.
* Active memory mappings.

Identify processes:

```bash
sudo lsof +f -- /mnt/data
```

Another option:

```bash
sudo fuser -vm /mnt/data
```

Move out of the mount point:

```bash
cd /
```

Then retry:

```bash
sudo umount /mnt/data
```

### 🖆 Lazy Unmounting

Linux supports lazy unmounting:

```bash
sudo umount -l /mnt/data
```

A lazy unmount immediately detaches the filesystem from the visible mount hierarchy and completes cleanup when references are released.

It should not be treated as a substitute for properly stopping applications and safely unmounting storage.

### 🖆 Forced Unmounting

Some filesystem types and environments support forced unmounting:

```bash
sudo umount -f /mnt/data
```

Support and behavior vary by filesystem and operating system.

Forced unmounting can interrupt operations, so it should not be used as a routine solution.

# 🗁 Persistent Mounting

### 🖆 What Is Persistent Mounting?

A manually mounted filesystem may not automatically be mounted after a system restart.

Persistent mounting configures the operating system to mount a filesystem automatically during startup or through its filesystem-management mechanisms.

On Linux, `/etc/fstab` is a common configuration file for this purpose.

### 🖆 The /etc/fstab File

The `/etc/fstab` file defines filesystem mount configuration.

A typical entry contains six fields:

```text
<source> <mount-point> <filesystem-type> <options> <dump> <pass>
```

Field descriptions:

| Field | Purpose |
|---|---|
| Source | Device, UUID, label, or other filesystem source |
| Mount point | Directory where the filesystem is attached |
| Filesystem type | Filesystem implementation |
| Options | Mount behavior and access settings |
| Dump | Legacy backup utility field |
| Pass | Filesystem check order for supported checks |

### 🖆 Example fstab Entry

```text
UUID=1234-ABCD /data ext4 defaults 0 2
```

This entry configures the filesystem identified by the UUID to mount at `/data`.

The UUID shown is an example and must be replaced with the actual filesystem UUID.

### 🖆 Finding a Filesystem UUID

Use:

```bash
sudo blkid
```

Or:

```bash
lsblk -f
```

Example:

```text
/dev/sdb1: UUID="1234-ABCD" TYPE="ext4"
```

### 🖆 Editing /etc/fstab

Back up the configuration:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

Edit:

```bash
sudo nano /etc/fstab
```

Add the appropriate entry.

Validate the configuration by attempting to mount configured filesystems:

```bash
sudo mount -a
```

Inspect the result:

```bash
findmnt --verify
findmnt /data
```

Configuration syntax and available validation options vary across distributions and versions.

### 🖆 Mounting by UUID

Using UUIDs is generally more stable than relying on device names such as `/dev/sdb1`.

Device names can change depending on hardware detection and enumeration.

A UUID-based configuration identifies the filesystem itself rather than relying on its current device path.

# 🗁 Linux Mount Options

### 🖆 What Are Mount Options?

Mount options control how a filesystem is attached and accessed.

They can influence:

* Read and write behavior.
* Execution permissions.
* Device-file access.
* Security restrictions.
* Ownership handling.
* Performance.
* Error handling.

### 🖆 Common Mount Options

| Option | Description |
|---|---|
| `defaults` | Applies a standard set of default options |
| `ro` | Mount read-only |
| `rw` | Mount read-write |
| `noexec` | Prevent execution of binaries from the mount |
| `nosuid` | Ignore SUID and SGID effects |
| `nodev` | Do not interpret device-special files on the mount |
| `noatime` | Avoid updating access timestamps |
| `relatime` | Update access times under relative-time conditions |
| `sync` | Perform I/O synchronously |
| `async` | Allow asynchronous I/O |
| `user` | Allow an ordinary user to mount the filesystem under the applicable rules |
| `nouser` | Restrict mounting to privileged users |
| `nofail` | Avoid treating a missing device as a fatal boot-time mount failure in applicable configurations |

The exact behavior and availability of options depend on the filesystem and operating system.

### 🖆 Read-Only Mount

Mount a filesystem as read-only:

```bash
sudo mount -o ro /dev/sdb1 /mnt/data
```

This prevents ordinary write operations through that mount.

### 🖆 Read-Write Mount

Mount with read-write access:

```bash
sudo mount -o rw /dev/sdb1 /mnt/data
```

The filesystem must support writing and must not be restricted by other system conditions.

### 🖆 Security-Oriented Mount Options

A temporary directory used for untrusted data may be mounted with:

```bash
sudo mount -o noexec,nosuid,nodev /dev/sdb1 /mnt/untrusted
```

These options provide additional restrictions but do not replace application-level security or filesystem permissions.

### 🖆 Remounting a Filesystem

Change selected mount options without performing a complete detach and reattach:

```bash
sudo mount -o remount,ro /mnt/data
```

Return to read-write mode:

```bash
sudo mount -o remount,rw /mnt/data
```

Some changes depend on filesystem support and system state.

# 🗁 Mounting Special Filesystems

### 🖆 What Are Special Filesystems?

Linux provides filesystems that expose kernel information, runtime state, and virtual interfaces rather than ordinary persistent storage.

Common examples include:

* `proc`
* `sysfs`
* `tmpfs`
* `devtmpfs`
* `cgroup2`

### 🖆 proc Filesystem

The `proc` filesystem is commonly mounted at:

```text
/proc
```

It exposes process and kernel information.

Examples:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/uptime
```

It is a virtual interface rather than a conventional disk-backed filesystem.

### 🖆 sysfs

The `sysfs` filesystem is commonly mounted at:

```text
/sys
```

It exposes information about devices, drivers, buses, and kernel objects.

Examples:

```bash
ls /sys/class
ls /sys/block
ls /sys/devices
```

### 🖆 tmpfs

`tmpfs` is a temporary filesystem that uses virtual memory resources.

It commonly stores temporary data in memory and may use swap according to system configuration.

Create a mount point:

```bash
sudo mkdir -p /mnt/temporary
```

Mount a temporary filesystem:

```bash
sudo mount -t tmpfs -o size=256M tmpfs /mnt/temporary
```

Inspect:

```bash
df -hT /mnt/temporary
```

Unmount:

```bash
sudo umount /mnt/temporary
```

### 🖆 devtmpfs

`devtmpfs` provides device-node management through a kernel-managed filesystem interface.

It is commonly mounted at:

```text
/dev
```

It provides device entries such as:

```text
/dev/null
/dev/zero
/dev/tty
```

### 🖆 cgroup2

The unified control-group filesystem is commonly mounted at:

```text
/sys/fs/cgroup
```

It exposes control-group interfaces used to organize processes and manage resource controls such as CPU and memory limits.

# 🗁 Mounting Network Filesystems

### 🖆 What Is a Network Filesystem?

A network filesystem allows a system to access files stored on another computer over a network.

Instead of accessing a local storage device, applications interact with a remote filesystem through a network protocol.

Common network filesystem technologies include:

* NFS.
* SMB/CIFS.
* SSHFS.
* Distributed filesystem implementations.

### 🖆 NFS Mounting

Network File System (NFS) allows Unix-like systems to share files over a network.

Example server export:

```text
192.168.1.10:/exports/shared
```

Create a mount point:

```bash
sudo mkdir -p /mnt/nfs
```

Mount an NFS share:

```bash
sudo mount -t nfs 192.168.1.10:/exports/shared /mnt/nfs
```

Inspect:

```bash
findmnt /mnt/nfs
```

Unmount:

```bash
sudo umount /mnt/nfs
```

The NFS client utilities, server export configuration, network connectivity, and access permissions must be configured.

### 🖆 SMB/CIFS Mounting

SMB is commonly used for network file sharing in Windows environments.

Linux systems can access SMB shares through the CIFS filesystem implementation.

Example:

```bash
sudo mkdir -p /mnt/shared
sudo mount -t cifs //192.168.1.20/shared /mnt/shared
```

Authentication can be supplied through secure credential mechanisms or a protected credentials file.

Avoid placing passwords directly in shell command arguments because they may be exposed through process listings or shell history.

### 🖆 Network Filesystem Considerations

Network filesystem access depends on:

* Network availability.
* Server availability.
* Authentication.
* Network protocol compatibility.
* Firewall configuration.
* Remote permissions.
* Client and server performance.

Network mounts can become unavailable when a remote server or network connection fails.

# 🗁 Mounting in Windows

### 🖆 Windows Mounting Model

Windows commonly exposes storage volumes using drive letters.

Examples:

```text
C:\
D:\
E:\
```

A volume can also be mounted into an empty NTFS directory instead of receiving a drive letter.

This provides a directory-based mounting approach similar to Linux.

### 🖆 Viewing Disks and Volumes

PowerShell:

```powershell
Get-Disk
Get-Partition
Get-Volume
```

Display mounted filesystem information:

```powershell
Get-PSDrive -PSProvider FileSystem
```

### 🖆 Mounting a Volume with a Drive Letter

Assign a drive letter to a partition:

```powershell
Get-Partition -DiskNumber 1 -PartitionNumber 1 |
    Set-Partition -NewDriveLetter E
```

The disk and partition identifiers must match the intended volume.

### 🖆 Mounting a Volume into a Directory

Create an empty directory:

```powershell
New-Item C:\Data\External -ItemType Directory
```

Assign a volume mount point using DiskPart or the appropriate Windows storage-management interfaces.

DiskPart example:

```cmd
diskpart
```

Then:

```text
select volume 3
assign mount=C:\Data\External
exit
```

The selected volume must be the intended one, and the mount directory must satisfy Windows volume-mount requirements.

### 🖆 Managing Volumes with Disk Management

Windows Disk Management provides a graphical interface for:

* Viewing disks.
* Viewing partitions.
* Assigning drive letters.
* Removing drive letters.
* Mounting volumes into NTFS folders.
* Managing supported volume configurations.

Open it using:

```text
diskmgmt.msc
```

### 🖆 Safely Removing External Storage

Before removing external storage:

* Close applications using the volume.
* Stop file transfers.
* Flush pending writes.
* Use the operating system's safe-removal mechanism.
* Confirm that the device is no longer in use.

# 🗁 Mount Namespaces and Containers

### 🖆 What Is a Mount Namespace?

A mount namespace provides an isolated view of mounted filesystems.

Processes in different mount namespaces can see different mount arrangements even when they run on the same Linux kernel.

### 🖆 Mount Namespace Benefits

* Container filesystem isolation.
* Independent mount configurations.
* Application sandboxing.
* Restricted filesystem visibility.
* Controlled access to host directories.

### 🖆 Inspecting Mount Namespaces

Display mount namespace information:

```bash
lsns -t mnt
```

Inspect a process's mount information:

```bash
cat /proc/self/mountinfo
```

For another process:

```bash
cat /proc/<PID>/mountinfo
```

Replace `<PID>` with the process identifier.

### 🖆 Creating a Mount Namespace

Linux provides `unshare` for creating a new namespace.

Example:

```bash
sudo unshare --mount --propagation private bash
```

Inside the new shell, inspect mounts:

```bash
findmnt
```

Create a temporary mount point:

```bash
mkdir -p /mnt/namespace-test
mount -t tmpfs tmpfs /mnt/namespace-test
```

Inspect the mount:

```bash
findmnt /mnt/namespace-test
```

Exit the shell:

```bash
exit
```

The namespace and its mount view are released when the relevant processes terminate.

# 🗁 Mount Propagation

### 🖆 What Is Mount Propagation?

Mount propagation controls whether mount and unmount events are shared between related mount namespaces.

Linux supports several propagation types:

| Type | Description |
|---|---|
| Shared | Mount events propagate between peer groups |
| Private | Mount events do not propagate |
| Slave | Receives events from a master but does not propagate events back |
| Unbindable | Cannot be bind-mounted and does not propagate events |

### 🖆 Shared Mounts

A shared mount propagates mount events to peer mounts.

This is useful when multiple namespaces must observe related mount changes.

### 🖆 Private Mounts

A private mount does not propagate mount events to or from other mounts.

Example:

```bash
mount --make-private /mnt/data
```

### 🖆 Slave Mounts

A slave mount receives propagation events from its master but does not send events back.

Example:

```bash
mount --make-slave /mnt/data
```

### 🖆 Unbindable Mounts

An unbindable mount cannot be bind-mounted into another location.

Example:

```bash
mount --make-unbindable /mnt/data
```

Propagation settings are particularly important when designing container runtimes and isolated mount environments.

# 🗁 Bind Mounts

### 🖆 What Is a Bind Mount?

A bind mount makes an existing file or directory tree accessible through another location in the filesystem hierarchy.

Unlike a symbolic link, a bind mount attaches an existing filesystem object or subtree to another mount point.

### 🖆 Creating a Bind Mount

Create directories:

```bash
mkdir -p /srv/application
sudo mkdir -p /mnt/application
```

Bind the directory:

```bash
sudo mount --bind /srv/application /mnt/application
```

Access the same directory contents through either path.

### 🖆 Recursive Bind Mount

A recursive bind mount also includes eligible submounts beneath the source directory.

```bash
sudo mount --rbind /srv/application /mnt/application
```

This differs from an ordinary bind mount, which does not automatically include every nested mount.

### 🖆 Read-Only Bind Mount

A bind mount can be remounted read-only:

```bash
sudo mount --bind /srv/application /mnt/application
sudo mount -o remount,bind,ro /mnt/application
```

The exact behavior can depend on kernel and mount configuration.

### 🖆 Unmounting a Bind Mount

```bash
sudo umount /mnt/application
```

The source directory remains available at its original location.

### 🖆 Bind Mount vs Symbolic Link

| Feature | Bind mount | Symbolic link |
|---|---|---|
| Mechanism | Mount-system operation | Filesystem link object |
| Appears in mount table | Yes | No |
| Target resolution | Mount namespace and VFS | Path resolution |
| Directory support | Yes | Yes |
| Can expose nested mounts | With recursive bind | Follows path components |
| Useful for container isolation | Yes | Limited by itself |

# 🗁 Mount Monitoring and Troubleshooting

### 🖆 Display Mounted Filesystems

Use:

```bash
findmnt
```

Display filesystem type and usage:

```bash
df -hT
```

Display mount options:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

### 🖆 Inspect the Kernel Mount Table

Linux exposes mount information through:

```bash
cat /proc/mounts
```

More detailed mount information is available through:

```bash
cat /proc/self/mountinfo
```

### 🖆 Mount Command Errors

Common errors include:

| Error | Possible cause |
|---|---|
| Mount point does not exist | Missing target directory |
| Wrong filesystem type | Incorrect type or unavailable driver |
| Bad superblock | Filesystem corruption or incompatible filesystem |
| Device busy | Active use of the device or mount |
| Permission denied | Insufficient privileges or access restrictions |
| Special device does not exist | Incorrect device identifier |
| Unknown filesystem type | Missing filesystem support |

### 🖆 Diagnosing Mount Problems

Identify the device:

```bash
lsblk -f
```

Inspect filesystem metadata:

```bash
sudo blkid
```

Inspect kernel messages:

```bash
sudo dmesg | tail -50
```

Inspect system logs:

```bash
journalctl -k -n 50
```

Inspect mount status:

```bash
findmnt
```

### 🖆 Filesystem Check Considerations

Filesystem checking tools can detect and sometimes repair filesystem inconsistencies.

For supported Linux filesystems, examples include:

```bash
sudo fsck -N /dev/sdb1
```

The `-N` option displays the command that would be executed without performing the check.

Filesystem repair operations should be performed using the appropriate tool and procedures for the filesystem type. Repairing a mounted, actively used filesystem can cause data corruption.

# 🗁 Mounting Security and Best Practices

### 🖆 Verify Storage Sources

Before mounting a device:

* Identify the correct device.
* Verify its filesystem type.
* Inspect its UUID and labels.
* Confirm the intended mount point.
* Avoid assuming device names remain stable.

### 🖆 Use Restrictive Mount Options

For storage containing untrusted data, consider appropriate options such as:

```text
nosuid,nodev,noexec
```

These restrictions can reduce certain attack opportunities.

### 🖆 Protect Mount Configuration

The `/etc/fstab` file influences filesystem behavior during system startup.

Best practices include:

* Maintain a backup before editing.
* Verify UUIDs and mount points.
* Test entries before rebooting.
* Use appropriate failure-handling options.
* Avoid exposing sensitive filesystems unnecessarily.

### 🖆 Avoid Unsafe Unmounting

Before unmounting:

* Stop applications accessing the filesystem.
* Close open files.
* Exit shells operating inside the mount point.
* Wait for pending writes.
* Verify the correct mount point.

### 🖆 Monitor Storage Availability

Monitor:

* Mounted filesystem status.
* Available capacity.
* Read-only transitions.
* I/O errors.
* Network filesystem availability.
* Mount failures during startup.

Useful commands:

```bash
findmnt
df -hT
lsblk
journalctl -k
```

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Mounted Filesystems

Run:

```bash
findmnt
df -hT
lsblk -f
```

Identify:

* The root filesystem.
* The boot filesystem, if separate.
* Temporary filesystems.
* Virtual filesystems.
* External storage mounts.

### 🖆 Exercise: Mount a Loopback Filesystem

Create a disk-image file:

```bash
dd if=/dev/zero of=filesystem.img bs=1M count=128
```

Create an ext4 filesystem inside the image:

```bash
mkfs.ext4 filesystem.img
```

Create a mount point:

```bash
sudo mkdir -p /mnt/filesystem-lab
```

Mount the image using a loop device:

```bash
sudo mount -o loop filesystem.img /mnt/filesystem-lab
```

Inspect:

```bash
findmnt /mnt/filesystem-lab
df -hT /mnt/filesystem-lab
```

Create a file:

```bash
sudo touch /mnt/filesystem-lab/test.txt
```

Unmount:

```bash
sudo umount /mnt/filesystem-lab
```

### 🖆 Exercise: Configure Persistent Mounting

Find the image file's UUID:

```bash
sudo blkid filesystem.img
```

For a loop-device-based persistent mount, configure an appropriate `/etc/fstab` entry using the image file as the source and the loop mount option.

Back up `/etc/fstab` before editing.

Validate the entry:

```bash
sudo mount -a
findmnt /mnt/filesystem-lab
```

### 🖆 Exercise: Create a tmpfs Mount

Create a mount point:

```bash
sudo mkdir -p /mnt/tmpfs-lab
```

Mount tmpfs:

```bash
sudo mount -t tmpfs -o size=64M tmpfs /mnt/tmpfs-lab
```

Create a file:

```bash
sudo touch /mnt/tmpfs-lab/example.txt
```

Inspect:

```bash
df -hT /mnt/tmpfs-lab
```

Unmount:

```bash
sudo umount /mnt/tmpfs-lab
```

### 🖆 Exercise: Practice Bind Mounting

Create source and destination directories:

```bash
mkdir -p ~/mount-lab/source
sudo mkdir -p /mnt/mount-lab
```

Create a test file:

```bash
echo "Bind mount demonstration" > ~/mount-lab/source/example.txt
```

Create the bind mount:

```bash
sudo mount --bind ~/mount-lab/source /mnt/mount-lab
```

Read the file through the mount:

```bash
cat /mnt/mount-lab/example.txt
```

Unmount:

```bash
sudo umount /mnt/mount-lab
```

### 🖆 Exercise: Inspect Mount Namespaces

Display mount namespaces:

```bash
lsns -t mnt
```

Create an isolated mount namespace:

```bash
sudo unshare --mount --propagation private bash
```

Inside the namespace:

```bash
findmnt
mkdir -p /mnt/isolated
mount -t tmpfs tmpfs /mnt/isolated
findmnt /mnt/isolated
```

Exit:

```bash
exit
```

Explain how the mount view differs between namespaces.

# 🗁 Key Takeaways

* Mounting makes a filesystem accessible through a mount point.
* Linux provides a unified directory hierarchy for mounted filesystems.
* The Virtual File System provides a common interface to filesystem implementations.
* `mount` attaches a filesystem, while `umount` detaches it.
* `/etc/fstab` provides persistent filesystem mount configuration.
* UUID-based configuration is generally more stable than relying on device names.
* Mount options control access, execution, device handling, and other behavior.
* Linux exposes virtual filesystems such as proc, sysfs, and tmpfs.
* NFS and SMB/CIFS provide network filesystem access.
* Mount namespaces provide isolated views of mounted filesystems.
* Bind mounts expose an existing directory tree through another mount point.
* Correct mount management is essential for storage reliability and system security.
