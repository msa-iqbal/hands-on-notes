# Filesystem Mounting

Filesystem mounting is the process of making a filesystem accessible through a directory in an operating system's directory hierarchy.

A storage device may contain a filesystem, but its files are not normally accessible through the standard directory tree until the filesystem is mounted.

Mounting is a fundamental storage-management operation in Linux and Unix-like operating systems. Windows and macOS also provide mechanisms for making storage volumes accessible.

# 🗁 Mounting Fundamentals

### 🖆 What Is Mounting?

Mounting connects a filesystem to a directory called a mount point.

After mounting, users and applications can access the filesystem's contents through that directory.

For example, a USB drive containing an ext4 filesystem can be mounted at:

```text
/mnt/usb
```

Its files then become accessible through:

```text
/mnt/usb/documents
/mnt/usb/photos
/mnt/usb/backups
```

### 🖆 What Is a Mount Point?

A mount point is an existing directory where a filesystem is attached.

Common Linux mount points include:

| Mount Point | Typical Purpose |
|---|---|
| `/` | Root filesystem |
| `/home` | User home directories |
| `/boot` | Boot-related files |
| `/boot/efi` | EFI System Partition |
| `/var` | Variable application data |
| `/tmp` | Temporary files |
| `/mnt` | Temporary manual mounts |
| `/media` | Removable media |

A mount point usually needs to exist before mounting a filesystem.

Create a mount point:

```bash
sudo mkdir -p /mnt/data
```

### 🖆 Mounting Architecture

```mermaid
flowchart TD
    A["Storage Device"] --> B["Partition or Volume"]
    B --> C["Filesystem"]
    C --> D["Mount Operation"]
    D --> E["Mount Point"]
    E --> F["Directory Tree"]
    F --> G["Applications and Users"]
```

### 🖆 Mounted vs Unmounted Filesystems

| State | Description |
|---|---|
| Mounted | Filesystem is attached to a directory and accessible |
| Unmounted | Filesystem is detached from its mount point |
| Busy | Filesystem is still being used by processes or references |
| Read-only | Filesystem is mounted without write access |

An unmounted filesystem can still contain data. Unmounting does not normally delete its contents.

# 🗁 Linux Mounting

### 🖆 Inspect Block Devices

Before mounting a device, identify its actual device name and filesystem.

List block devices:

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Display partition information:

```bash
sudo fdisk -l
```

Display filesystem UUIDs:

```bash
sudo blkid
```

Example:

```text
NAME        FSTYPE UUID                                 SIZE
sda
├─sda1      vfat   1234-ABCD                            512M
└─sda2      ext4   12345678-1234-1234-1234-123456789abc  100G
sdb
└─sdb1      ext4   abcdef12-3456-7890-abcd-ef1234567890  500G
```

The device `/dev/sdb1` is an example partition that could be mounted.

### 🖆 Basic Mount Command

The Linux `mount` command attaches a filesystem to a mount point.

Syntax:

```bash
mount [options] device mount_point
```

Example:

```bash
sudo mount /dev/sdb1 /mnt/data
```

The filesystem on `/dev/sdb1` becomes accessible through `/mnt/data`.

### 🖆 Mount Using a Filesystem Type

Specify the filesystem type with `-t`.

Example:

```bash
sudo mount -t ext4 /dev/sdb1 /mnt/data
```

Common filesystem types include:

* ext4
* XFS
* Btrfs
* VFAT
* exFAT
* NTFS

Modern Linux systems can often detect the filesystem type automatically.

### 🖆 Mount Read-Only

Mount a filesystem without allowing normal write operations:

```bash
sudo mount -o ro /dev/sdb1 /mnt/data
```

This is useful when inspecting a filesystem without intentionally modifying its contents.

Read-only mounting does not guarantee that every filesystem driver or underlying device operation is completely free of metadata changes.

### 🖆 Mount Read-Write

Mount a filesystem with read-write access:

```bash
sudo mount -o rw /dev/sdb1 /mnt/data
```

Read-write access is normally the default when supported by the filesystem and mount configuration.

### 🖆 Mount with Additional Options

Multiple mount options can be separated by commas.

Example:

```bash
sudo mount -o rw,noatime /dev/sdb1 /mnt/data
```

Common options:

| Option | Description |
|---|---|
| `ro` | Read-only |
| `rw` | Read-write |
| `noatime` | Avoid updating file access times |
| `relatime` | Update access times under defined conditions |
| `nosuid` | Ignore set-user-ID and set-group-ID bits |
| `nodev` | Do not interpret device files |
| `noexec` | Prevent direct execution of binaries |
| `sync` | Perform synchronous I/O |
| `async` | Allow asynchronous I/O |

Mount options must be selected according to the filesystem and workload.

### 🖆 Mount a USB Drive

Identify the USB device:

```bash
lsblk -f
```

Create a mount point:

```bash
sudo mkdir -p /mnt/usb
```

Mount the partition:

```bash
sudo mount /dev/sdb1 /mnt/usb
```

Inspect its contents:

```bash
ls -lah /mnt/usb
```

The device name may differ between systems. Always identify the correct partition before mounting.

### 🖆 Mount an ISO Image

Linux supports mounting ISO images through loop devices.

Create a mount point:

```bash
sudo mkdir -p /mnt/iso
```

Mount the ISO image:

```bash
sudo mount -o loop image.iso /mnt/iso
```

Inspect the contents:

```bash
ls -lah /mnt/iso
```

Unmount the ISO when finished:

```bash
sudo umount /mnt/iso
```

### 🖆 Mount a Disk Image

A disk image may contain a partition table and multiple partitions.

Associate the image with a loop device:

```bash
sudo losetup --find --show --partscan disk.img
```

Inspect the resulting devices:

```bash
lsblk
```

Mount the required partition using its loop-device partition path.

Detach the loop device after unmounting all associated filesystems:

```bash
sudo losetup -d /dev/loop0
```

# 🗁 Inspecting Mounted Filesystems

### 🖆 Display All Mounted Filesystems

Use `findmnt`:

```bash
findmnt
```

Display the mount tree:

```bash
findmnt --tree
```

Display a specific mount point:

```bash
findmnt /mnt/data
```

### 🖆 Display Filesystem Usage

Use `df`:

```bash
df -h
```

Display filesystem types:

```bash
df -Th
```

Display usage for a specific mount point:

```bash
df -h /mnt/data
```

### 🖆 Display Mount Information

The `mount` command without arguments displays currently mounted filesystems:

```bash
mount
```

Linux also exposes mount information through:

```bash
cat /proc/mounts
```

And:

```bash
cat /proc/self/mountinfo
```

`/proc/self/mountinfo` provides detailed information about the calling process's mount namespace.

### 🖆 Inspect a Mount Point

Determine which filesystem contains a directory:

```bash
findmnt -T /var/log
```

This is useful for understanding whether a directory belongs to the root filesystem or a separate mounted filesystem.

# 🗁 Unmounting Filesystems

### 🖆 What Is Unmounting?

Unmounting detaches a filesystem from its mount point.

After unmounting, the filesystem is no longer accessible through that directory.

Unmounting is important before:

* Removing removable storage.
* Disconnecting external disks.
* Performing filesystem maintenance.
* Changing storage configurations.
* Replacing storage devices.

### 🖆 Basic Unmount Command

Syntax:

```bash
umount mount_point
```

Example:

```bash
sudo umount /mnt/data
```

A device path can also be supplied:

```bash
sudo umount /dev/sdb1
```

### 🖆 Verify Unmounting

Check the mount point:

```bash
findmnt /mnt/data
```

Or inspect mounted filesystems:

```bash
findmnt
```

If the filesystem no longer appears in the mount information, it has been detached from that mount namespace.

### 🖆 Filesystem Busy Error

An unmount operation may fail with a message indicating that the target is busy.

Common causes include:

* A shell session using the mount point as its current directory.
* Applications accessing files on the filesystem.
* Open file descriptors.
* Running services.
* Processes using files on the mounted filesystem.

Identify processes using the mount point:

```bash
sudo fuser -vm /mnt/data
```

Alternatively:

```bash
sudo lsof +f -- /mnt/data
```

Close the relevant applications or move processes away from the mount point.

Then retry:

```bash
sudo umount /mnt/data
```

### 🖆 Lazy Unmount

A lazy unmount detaches the filesystem from the directory hierarchy immediately and completes cleanup when outstanding references are released.

```bash
sudo umount -l /mnt/data
```

This is useful in specific recovery and administrative situations.

It does not immediately terminate processes using the filesystem.

### 🖆 Force Unmount

A forced unmount can be requested where the filesystem driver supports it:

```bash
sudo umount -f /mnt/data
```

This is primarily relevant to certain network filesystems and should not be treated as a general solution for local filesystem problems.

# 🗁 Persistent Mounting with fstab

### 🖆 What Is fstab?

The `/etc/fstab` file defines filesystems and mount configurations that the system can mount automatically.

The file is commonly used to configure:

* Root and boot filesystems.
* Separate data partitions.
* Additional storage volumes.
* Swap devices.
* Network filesystems.

Location:

```text
/etc/fstab
```

### 🖆 fstab Structure

Each entry contains six fields:

```text
<source> <mount_point> <filesystem_type> <options> <dump> <pass>
```

| Field | Description |
|---|---|
| Source | Device, UUID, label, or other filesystem source |
| Mount point | Directory where the filesystem is mounted |
| Filesystem type | Filesystem driver or type |
| Options | Mount configuration options |
| Dump | Legacy backup utility setting |
| Pass | Filesystem check order |

### 🖆 Example fstab Entry

```text
UUID=12345678-1234-1234-1234-123456789abc /mnt/data ext4 defaults 0 2
```

This entry specifies:

* A filesystem identified by UUID.
* Mount point `/mnt/data`.
* Filesystem type `ext4`.
* Default mount options.
* No legacy dump backup.
* Filesystem check after the root filesystem.

### 🖆 Identify Filesystem UUIDs

Display UUIDs:

```bash
sudo blkid
```

Or:

```bash
lsblk -f
```

UUID-based mounting is generally more reliable than using device names such as `/dev/sdb1`, which may change between boots or hardware configurations.

### 🖆 Configure Automatic Mounting

Create the mount point:

```bash
sudo mkdir -p /mnt/data
```

Back up the existing configuration:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

Edit the file:

```bash
sudo nano /etc/fstab
```

Add an entry:

```text
UUID=12345678-1234-1234-1234-123456789abc /mnt/data ext4 defaults 0 2
```

Test the configuration:

```bash
sudo findmnt --verify
```

Mount filesystems defined in fstab:

```bash
sudo mount -a
```

Verify:

```bash
findmnt /mnt/data
```

Always test fstab entries before rebooting. An incorrect configuration can cause boot-time problems.

### 🖆 Common fstab Options

| Option | Purpose |
|---|---|
| `defaults` | Standard default mount options |
| `noauto` | Do not mount automatically |
| `nofail` | Do not make boot depend on successful mounting |
| `user` | Allow a regular user to mount the filesystem |
| `users` | Allow users to mount and unmount the filesystem |
| `ro` | Mount read-only |
| `rw` | Mount read-write |
| `noatime` | Avoid access-time updates |
| `noexec` | Disable direct binary execution |
| `nosuid` | Ignore set-user-ID and set-group-ID bits |
| `nodev` | Disable interpretation of device files |

### 🖆 Mount on Demand

The `noauto` option prevents a filesystem from being mounted automatically by the normal boot-time fstab mounting process.

Systemd can also manage on-demand mounts using generated mount and automount units.

For example, a suitable fstab entry can use:

```text
UUID=12345678-1234-1234-1234-123456789abc /mnt/data ext4 noauto,x-systemd.automount,nofail 0 2
```

This allows systemd to create an automount unit that mounts the filesystem when the mount point is accessed.

# 🗁 Mounting with Systemd

### 🖆 What Is a Systemd Mount Unit?

Systemd can manage filesystems using mount units.

A mount unit represents a mount point in the systemd service manager.

For example:

```text
/mnt/data
```

Corresponds to a mount unit named:

```text
mnt-data.mount
```

### 🖆 Inspect Mount Units

List active mount units:

```bash
systemctl list-units --type=mount
```

List automount units:

```bash
systemctl list-units --type=automount
```

Inspect a mount unit:

```bash
systemctl status mnt-data.mount
```

### 🖆 Mount Unit Configuration

A mount unit can be created under:

```text
/etc/systemd/system/mnt-data.mount
```

Example:

```ini
[Unit]
Description=Data Filesystem

[Mount]
What=/dev/disk/by-uuid/12345678-1234-1234-1234-123456789abc
Where=/mnt/data
Type=ext4
Options=defaults

[Install]
WantedBy=multi-user.target
```

Reload systemd configuration:

```bash
sudo systemctl daemon-reload
```

Start the mount unit:

```bash
sudo systemctl start mnt-data.mount
```

Enable it:

```bash
sudo systemctl enable mnt-data.mount
```

The unit name must correspond to the configured mount path.

### 🖆 Automount Units

An automount unit activates a mount when its mount point is accessed.

Example unit:

```ini
[Unit]
Description=Data Filesystem Automount

[Automount]
Where=/mnt/data

[Install]
WantedBy=multi-user.target
```

Save it as:

```text
/etc/systemd/system/mnt-data.automount
```

Enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mnt-data.automount
```

Accessing `/mnt/data` triggers the corresponding mount unit.

# 🗁 Network Filesystem Mounting

### 🖆 What Is a Network Filesystem?

A network filesystem allows a system to access files stored on another machine over a network.

Common network filesystem technologies include:

* NFS.
* SMB/CIFS.
* SSHFS.

Network mounts are useful for shared directories, centralized storage, and remote file access.

### 🖆 NFS Mounting

NFS (Network File System) is commonly used for sharing directories between Unix-like systems.

Example:

```bash
sudo mkdir -p /mnt/nfs
```

Mount an NFS export:

```bash
sudo mount -t nfs 192.168.1.10:/srv/shared /mnt/nfs
```

Inspect the mount:

```bash
findmnt /mnt/nfs
```

The server must export the directory and allow access from the client.

### 🖆 SMB/CIFS Mounting

SMB is commonly used for file sharing in Windows environments and is also supported by Linux.

Install the required client utilities on Debian or Ubuntu:

```bash
sudo apt install cifs-utils
```

Create a mount point:

```bash
sudo mkdir -p /mnt/share
```

Mount a network share:

```bash
sudo mount -t cifs //192.168.1.20/shared /mnt/share -o username=your_user
```

The mount command may prompt for the password.

For persistent credentials, use a protected credentials file rather than placing passwords directly in `/etc/fstab`.

Example credentials file:

```text
username=your_user
password=your_password
```

Restrict its permissions:

```bash
sudo chmod 600 /root/.smbcredentials
```

Example fstab entry:

```text
//192.168.1.20/shared /mnt/share cifs credentials=/root/.smbcredentials,_netdev,nofail 0 0
```

The `_netdev` option indicates that the mount depends on network availability.

### 🖆 SSHFS Mounting

SSHFS provides filesystem access over SSH using FUSE.

Install SSHFS on Debian or Ubuntu:

```bash
sudo apt install sshfs
```

Create a mount point:

```bash
mkdir -p ~/remote
```

Mount a remote directory:

```bash
sshfs user@192.168.1.30:/home/user ~/remote
```

Unmount it:

```bash
fusermount3 -u ~/remote
```

The exact unmount command may vary depending on the distribution and FUSE version.

# 🗁 Windows Volume Mounting

### 🖆 Drive Letters

Windows commonly makes volumes accessible through drive letters.

Examples:

```text
C:\
D:\
E:\
```

A drive letter provides a convenient path to a mounted volume.

### 🖆 Mount a Volume Using Disk Management

Windows Disk Management provides a graphical interface for managing volumes and mount paths.

Typical workflow:

1. Open Disk Management.
2. Locate the required volume.
3. Open its drive-letter and path settings.
4. Assign a drive letter or mount it in an empty NTFS folder.
5. Confirm the configuration.

### 🖆 Mount a Volume in an NTFS Folder

Windows can mount a volume inside an empty NTFS directory instead of assigning a drive letter.

For example:

```text
C:\Mount\Data
```

This allows the filesystem to be accessed through a directory path.

### 🖆 Inspect Windows Mount Points

List volumes:

```powershell
Get-Volume
```

Inspect partitions:

```powershell
Get-Partition
```

Display access paths:

```powershell
Get-Partition | Select-Object DiskNumber, PartitionNumber, AccessPaths
```

### 🖆 Assign a Drive Letter

Example:

```powershell
Set-Partition -DiskNumber 1 -PartitionNumber 2 -NewDriveLetter E
```

### 🖆 Remove a Drive Letter

Example:

```powershell
Remove-PartitionAccessPath -DiskNumber 1 -PartitionNumber 2 -AccessPath "E:\"
```

Removing a drive-letter assignment does not normally delete the volume's data.

# 🗁 macOS Volume Mounting

### 🖆 Automatic Volume Mounting

macOS automatically mounts many supported storage volumes when they become available.

Mounted volumes are commonly accessible through:

```text
/Volumes
```

### 🖆 List Mounted Volumes

```bash
mount
```

Inspect disk devices:

```bash
diskutil list
```

### 🖆 Mount a Volume

Mount a specific volume using its identifier:

```bash
diskutil mount diskXsY
```

Replace the example identifier with the actual volume identifier.

### 🖆 Unmount a Volume

```bash
diskutil unmount diskXsY
```

Unmount all volumes associated with a disk when appropriate:

```bash
diskutil unmountDisk diskX
```

### 🖆 Eject a Disk

```bash
diskutil eject diskX
```

Ejecting a disk is a separate operation from simply unmounting one filesystem.

# 🗁 Mount Namespaces and Isolation

### 🖆 What Is a Mount Namespace?

A mount namespace provides an isolated view of mounted filesystems.

Different processes or containers can have different mount configurations even when running on the same Linux kernel.

Mount namespaces are a key component of Linux container isolation.

### 🖆 Inspect Mount Namespace Information

Inspect the current process:

```bash
readlink /proc/self/ns/mnt
```

Inspect another process:

```bash
readlink /proc/1/ns/mnt
```

### 🖆 Create a New Mount Namespace

Use `unshare`:

```bash
sudo unshare --mount /bin/bash
```

Inspect mounts inside the new namespace:

```bash
findmnt
```

Changes to the mount namespace can be isolated from the host's mount view, depending on propagation settings.

### 🖆 Mount Propagation

Linux mount propagation controls how mount and unmount events are shared between related mount namespaces.

Important propagation types:

| Type | Description |
|---|---|
| Shared | Mount events propagate between peer groups |
| Private | Mount events do not propagate |
| Slave | Receives events from a master but does not propagate them back |
| Unbindable | Cannot be bind-mounted |

Inspect mount propagation information:

```bash
findmnt -o TARGET,PROPAGATION
```

### 🖆 Bind Mounting

A bind mount makes an existing directory or filesystem accessible at another location.

Example:

```bash
sudo mkdir -p /mnt/shared
sudo mount --bind /srv/shared /mnt/shared
```

The contents of `/srv/shared` become accessible through `/mnt/shared`.

Inspect the bind mount:

```bash
findmnt /mnt/shared
```

Unmount it:

```bash
sudo umount /mnt/shared
```

Bind mounts are widely used by containers and system administration tools.

# 🗁 Mount Security

### 🖆 Restrict Execution

The `noexec` option prevents direct execution of binaries from a mounted filesystem.

Example:

```bash
sudo mount -o noexec /dev/sdb1 /mnt/data
```

This can reduce risk for certain removable or untrusted storage locations.

### 🖆 Restrict Device Files

The `nodev` option prevents device files on the mounted filesystem from being interpreted as device nodes.

Example:

```bash
sudo mount -o nodev /dev/sdb1 /mnt/data
```

### 🖆 Restrict Privilege Escalation

The `nosuid` option prevents set-user-ID and set-group-ID bits from taking effect on the mounted filesystem.

Example:

```bash
sudo mount -o nosuid /dev/sdb1 /mnt/data
```

### 🖆 Combine Security Options

Example:

```bash
sudo mount -o rw,nosuid,nodev,noexec /dev/sdb1 /mnt/data
```

This combination can be appropriate for certain data-only filesystems.

It may be unsuitable for filesystems that need executable files, device nodes, or set-user-ID behavior.

# 🗁 Common Mounting Problems

### 🖆 Mount Point Does Not Exist

Error:

```text
mount: mount point does not exist
```

Create the directory:

```bash
sudo mkdir -p /mnt/data
```

Retry the mount operation.

### 🖆 Unknown Filesystem Type

Possible causes:

* Missing filesystem driver.
* Unsupported filesystem.
* Corrupted filesystem metadata.
* Incorrect filesystem type specified.

Inspect the filesystem:

```bash
sudo blkid /dev/sdb1
```

Check available filesystem support:

```bash
cat /proc/filesystems
```

Install the appropriate filesystem utilities or driver when required.

### 🖆 Wrong Filesystem Type

An incorrect filesystem type may prevent mounting.

Inspect the actual filesystem:

```bash
lsblk -f
```

Use the correct type or allow the system to detect it automatically.

### 🖆 Device Is Already Mounted

Inspect the mount table:

```bash
findmnt
```

Identify the existing mount point before attempting another mount operation.

### 🖆 Filesystem Is Busy

Identify processes using the filesystem:

```bash
sudo fuser -vm /mnt/data
```

Close applications or processes that are accessing it.

### 🖆 Read-Only Filesystem

A filesystem may become read-only because of:

* Explicit read-only mount options.
* Filesystem errors.
* Storage-device failures.
* Filesystem driver restrictions.

Inspect the mount options:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS /mnt/data
```

Review kernel messages:

```bash
sudo dmesg | tail -n 50
```

Determine the underlying cause before attempting to remount it read-write.

### 🖆 fstab Boot Failure

Incorrect fstab entries can cause boot-time mount failures.

Inspect the file:

```bash
cat /etc/fstab
```

Validate entries:

```bash
sudo findmnt --verify
```

Inspect systemd mount failures:

```bash
systemctl --failed
```

Review relevant boot logs:

```bash
journalctl -b -p err
```

Correct the configuration and test it before rebooting.

# 🗁 Mounting Best Practices

### 🖆 Identify Devices Before Mounting

Always inspect device names, UUIDs, filesystem types, and partition layouts.

Do not assume that a device name will remain the same after rebooting.

### 🖆 Prefer UUID-Based Mounting

Use filesystem UUIDs in persistent configuration when appropriate.

This reduces dependency on changing device names.

### 🖆 Use Dedicated Mount Points

Organize mount points according to their operational purpose.

Examples:

```text
/mnt/data
/mnt/backup
/mnt/archive
/srv/storage
```

### 🖆 Configure Appropriate Mount Options

Use security and performance options according to the filesystem's purpose.

Avoid blindly applying the same options to every filesystem.

### 🖆 Unmount Before Disconnecting Storage

Unmount removable storage and external disks before physically disconnecting them.

This helps ensure that pending writes are completed and filesystem metadata is properly handled.

### 🖆 Monitor Persistent Mounts

Regularly inspect:

* Mounted filesystem status.
* Available capacity.
* Filesystem errors.
* Network mount availability.
* Mount configuration.
* Boot-time mount failures.

# 🗁 Practical Exercises

### 🖆 Exercise: Mount a Local Partition

Using a disposable virtual disk:

1. Identify the disk and partition.
2. Inspect its filesystem type.
3. Create a mount point.
4. Mount the partition.
5. Verify the mount.
6. Create a test file.
7. Unmount the filesystem.
8. Mount it again and verify the file.

### 🖆 Exercise: Configure Persistent Mounting

1. Identify a test filesystem UUID.
2. Create a dedicated mount point.
3. Back up `/etc/fstab`.
4. Add a UUID-based entry.
5. Validate the configuration.
6. Run `mount -a`.
7. Verify the mounted filesystem.
8. Test the configuration after a controlled reboot.

### 🖆 Exercise: Investigate a Busy Filesystem

1. Mount a test filesystem.
2. Open a shell inside its mount point.
3. Attempt to unmount it from another terminal.
4. Observe the busy error.
5. Identify the process using the mount.
6. Exit the shell.
7. Retry unmounting.

### 🖆 Exercise: Create a Bind Mount

1. Create `/srv/source`.
2. Create `/mnt/target`.
3. Add a test file to the source directory.
4. Create a bind mount.
5. Verify that the file is visible through both paths.
6. Unmount the bind mount.

### 🖆 Exercise: Mount a Network Share

Using a test NFS or SMB server:

1. Install the required client utilities.
2. Create a mount point.
3. Mount the network share.
4. Verify remote file access.
5. Configure persistent mounting if required.
6. Test behavior when the network becomes unavailable.

# 🗁 Key Takeaways

* Mounting attaches a filesystem to a directory in the operating system's directory hierarchy.
* A mount point is the directory through which filesystem contents become accessible.
* Linux uses `mount`, `umount`, `findmnt`, and `/etc/fstab` for filesystem management.
* UUID-based persistent mounting is generally more reliable than device-name-based configuration.
* Systemd supports mount units and automount units.
* Network filesystems such as NFS and SMB provide remote storage access.
* Windows commonly uses drive letters and directory mount points.
* macOS commonly exposes mounted volumes through `/Volumes`.
* Mount namespaces provide isolated filesystem views.
* Bind mounts are important for containers and directory sharing.
* Correct unmounting helps protect filesystem consistency.
* Mount options can improve security and control filesystem behavior.
