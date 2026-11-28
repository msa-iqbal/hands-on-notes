# Linux Filesystem Mounting

Mounting is the process of making a filesystem accessible through a directory in the Linux directory hierarchy.

Linux does not normally assign drive letters to storage devices. Instead, it attaches filesystems to directories called **mount points**.

For example, a partition containing an ext4 filesystem can be mounted at `/data`:

```text
Physical Disk
    │
    └── /dev/sdb1
            │
            └── ext4 filesystem
                    │
                    └── Mounted at /data
```

Once mounted, users and applications can access its files through `/data`.

This topic covers mounting, unmounting, mount points, filesystem identification, temporary mounts, and troubleshooting.

# 🗁 Understand Mount Points

A mount point is an existing directory where a filesystem becomes accessible.

Common mount points include:

| Mount point | Typical purpose |
|---|---|
| `/` | Root filesystem |
| `/home` | User home directories |
| `/boot` | Boot-related files |
| `/boot/efi` | EFI System Partition |
| `/mnt` | Temporary or manually mounted filesystems |
| `/media` | Removable media |
| `/data` | Application or user data |
| `/srv` | Data served by system services |

A mount point must exist before mounting a filesystem to it.

Create a directory:

```bash
sudo mkdir -p /mnt/data
```

The `-p` option creates missing parent directories and does not report an error if the directory already exists.

# 🗁 Understand the Mount Command

The `mount` command attaches a filesystem to a directory.

General syntax:

```bash
mount [OPTIONS] DEVICE MOUNT_POINT
```

For example:

```bash
sudo mount /dev/sdb1 /mnt/data
```

This command mounts the filesystem on `/dev/sdb1` at `/mnt/data`.

Check the result:

```bash
findmnt /mnt/data
```

List mounted filesystems:

```bash
findmnt
```

You can also inspect mounted filesystems using:

```bash
mount
```

The `mount` command without arguments displays currently mounted filesystems.

# 🗁 Mount a Partition Temporarily

A manually mounted filesystem normally remains mounted until it is unmounted or the system shuts down.

First, identify the partition:

```bash
lsblk -f
```

Example:

```text
NAME   FSTYPE LABEL UUID
sdb
└─sdb1 ext4         12345678-abcd-1234-abcd-123456789abc
```

Create a mount point:

```bash
sudo mkdir -p /mnt/data
```

Mount the partition:

```bash
sudo mount /dev/sdb1 /mnt/data
```

Verify:

```bash
findmnt /mnt/data
```

Access its contents:

```bash
ls -la /mnt/data
```

Display filesystem capacity:

```bash
df -hT /mnt/data
```

Unmount it when finished:

```bash
sudo umount /mnt/data
```

A temporary mount is useful for inspecting external disks, accessing backup partitions, and performing maintenance.

# 🗁 Mount by Filesystem UUID

Device names such as `/dev/sdb1` can change depending on hardware detection order.

UUIDs provide a more persistent way to identify filesystems.

Display filesystem UUIDs:

```bash
sudo blkid
```

Example:

```text
/dev/sdb1: UUID="12345678-abcd-1234-abcd-123456789abc" TYPE="ext4"
```

Mount using the UUID:

```bash
sudo mount UUID=12345678-abcd-1234-abcd-123456789abc /mnt/data
```

Verify:

```bash
findmnt /mnt/data
```

Using UUIDs is particularly useful when configuring persistent mounts.

# 🗁 Mount by Filesystem Label

A filesystem can have a human-readable label.

Display labels:

```bash
lsblk -f
```

Mount a filesystem by label:

```bash
sudo mount LABEL=DATA /mnt/data
```

The label must already exist and be unique among the relevant filesystems.

Labels can be assigned using filesystem-specific tools.

For example, for an ext4 filesystem:

```bash
sudo e2label /dev/sdb1 DATA
```

Inspect the label:

```bash
sudo e2label /dev/sdb1
```

Changing a filesystem label modifies filesystem metadata. Do not confuse a filesystem label with a GPT partition name.

# 🗁 Understand Filesystem Types

Linux supports many filesystem types.

Common examples include:

| Filesystem | Typical use |
|---|---|
| ext4 | General-purpose Linux storage |
| XFS | High-performance Linux storage |
| Btrfs | Linux filesystem with advanced features |
| FAT32 | Removable media and EFI System Partitions |
| exFAT | Cross-platform removable storage |
| NTFS | Windows storage |
| ISO 9660 | Optical-disc filesystem |
| tmpfs | Memory-backed temporary filesystem |
| NFS | Network filesystem |
| CIFS/SMB | Windows-compatible network file sharing |

Display filesystem types:

```bash
lsblk -f
```

Inspect a particular filesystem:

```bash
sudo blkid /dev/sdb1
```

The Linux kernel or supporting userspace packages must provide the necessary filesystem support.

# 🗁 Specify a Filesystem Type

The `-t` option specifies the filesystem type.

General syntax:

```bash
sudo mount -t FILESYSTEM_TYPE DEVICE MOUNT_POINT
```

Example for ext4:

```bash
sudo mount -t ext4 /dev/sdb1 /mnt/data
```

Example for XFS:

```bash
sudo mount -t xfs /dev/sdb1 /mnt/data
```

Example for vfat:

```bash
sudo mount -t vfat /dev/sdb1 /mnt/usb
```

In many cases, Linux detects the filesystem type automatically.

Explicitly specifying the type can be useful for troubleshooting or when automatic detection is unsuitable.

# 🗁 Understand Mount Options

Mount options control how a filesystem is attached and accessed.

Common options include:

| Option | Purpose |
|---|---|
| `ro` | Mount read-only |
| `rw` | Mount read-write |
| `noexec` | Prevent execution of programs from the mount |
| `nosuid` | Ignore set-user-ID and set-group-ID bits |
| `nodev` | Ignore device files on the mount |
| `sync` | Perform filesystem operations synchronously |
| `async` | Allow asynchronous filesystem operations |
| `noatime` | Avoid updating access timestamps |
| `relatime` | Update access timestamps under certain conditions |
| `defaults` | Use the filesystem's default mount options |

Mount read-only:

```bash
sudo mount -o ro /dev/sdb1 /mnt/data
```

Mount read-write:

```bash
sudo mount -o rw /dev/sdb1 /mnt/data
```

Use multiple options:

```bash
sudo mount -o rw,noexec,nosuid,nodev /dev/sdb1 /mnt/data
```

These options can improve security for specific workloads, but they should be selected according to application requirements.

# 🗁 Mount a Filesystem Read-Only

A read-only mount prevents normal filesystem writes through that mount.

Example:

```bash
sudo mount -o ro /dev/sdb1 /mnt/recovery
```

Verify the mount options:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS /mnt/recovery
```

Example output:

```text
TARGET         SOURCE    FSTYPE OPTIONS
/mnt/recovery  /dev/sdb1 ext4   ro,relatime
```

A read-only mount is useful when inspecting files, accessing recovery data, or reducing the risk of accidental modifications.

It does not provide a forensic guarantee that the underlying device has not been modified by other mechanisms.

# 🗁 Remount a Filesystem

The `remount` option changes mount settings without performing a normal unmount-and-mount sequence.

Change a mounted filesystem to read-only:

```bash
sudo mount -o remount,ro /mnt/data
```

Change it back to read-write:

```bash
sudo mount -o remount,rw /mnt/data
```

Verify:

```bash
findmnt -o TARGET,OPTIONS /mnt/data
```

Remounting may fail if the filesystem or its current state does not support the requested change.

# 🗁 Understand the umount Command

The `umount` command detaches a mounted filesystem from its mount point.

General syntax:

```bash
sudo umount MOUNT_POINT
```

Example:

```bash
sudo umount /mnt/data
```

You can also unmount using the device:

```bash
sudo umount /dev/sdb1
```

Verify that it is no longer mounted:

```bash
findmnt /mnt/data
```

If no mount information is returned, the filesystem is not mounted at that location.

The command is spelled `umount`, not `unmount`.

# 🗁 Understand Busy Mount Points

A filesystem cannot normally be unmounted while processes are actively using it.

For example, a terminal whose current working directory is `/mnt/data` may prevent unmounting.

You might see:

```text
umount: /mnt/data: target is busy.
```

Identify processes using the mount:

```bash
sudo fuser -vm /mnt/data
```

Alternatively:

```bash
sudo lsof +f -- /mnt/data
```

Common causes include:

* A terminal opened inside the mount point.
* An application accessing files.
* A background service using the filesystem.
* An open file handle.
* A process with its current directory inside the mounted filesystem.

Close the applications or move the terminal elsewhere:

```bash
cd /
```

Then try again:

```bash
sudo umount /mnt/data
```

# 🗁 Understand Lazy and Forced Unmounting

Linux provides additional unmount options.

Lazy unmount:

```bash
sudo umount -l /mnt/data
```

A lazy unmount detaches the filesystem from the visible directory hierarchy immediately and completes cleanup when references to it are released.

It does not immediately terminate processes or guarantee that all outstanding activity has stopped.

Forced unmount:

```bash
sudo umount -f /mnt/data
```

Forced unmounting is primarily relevant to certain network filesystems and filesystem-specific situations.

Do not use these options as routine solutions to busy local filesystems. Investigate active processes first.

# 🗁 Understand Mount Propagation

Mount propagation determines how mount and unmount events are shared between mount namespaces.

Important propagation modes include:

| Mode | Behavior |
|---|---|
| Shared | Mount events can propagate between peer groups |
| Private | Mount events do not propagate |
| Slave | Receives propagation from a master but does not send events back |
| Unbindable | Cannot be bind-mounted |

Inspect mount propagation information:

```bash
findmnt -o TARGET,PROPAGATION
```

These concepts are important for containers, system services, and isolated environments.

# 🗁 Understand Bind Mounts

A bind mount makes an existing directory or file accessible through another path.

General syntax:

```bash
sudo mount --bind SOURCE TARGET
```

Example:

```bash
sudo mkdir -p /mnt/shared
sudo mount --bind /home/shared /mnt/shared
```

Now both paths provide access to the same underlying directory contents.

Inspect:

```bash
findmnt /mnt/shared
```

Unmount the bind mount:

```bash
sudo umount /mnt/shared
```

A bind mount does not create a new filesystem or duplicate the underlying data.

Bind mounts are widely used in container environments and application deployments.

# 🗁 Understand Recursive Bind Mounts

A normal bind mount does not automatically include all nested submounts.

Use a recursive bind mount when nested mounts should also be included:

```bash
sudo mount --rbind /home/shared /mnt/shared
```

This is useful when a directory tree contains additional mounted filesystems.

Unmount the resulting mount hierarchy carefully:

```bash
sudo umount -R /mnt/shared
```

The `-R` option recursively unmounts mount points beneath the specified target.

Inspect the hierarchy before performing recursive unmount operations:

```bash
findmnt -R /mnt/shared
```

# 🗁 Understand Network Filesystem Mounting

Linux can mount filesystems hosted by other machines.

Common network filesystem protocols include:

* NFS.
* SMB/CIFS.

NFS example:

```bash
sudo mount -t nfs SERVER:/export/data /mnt/network
```

SMB/CIFS example:

```bash
sudo mount -t cifs //SERVER/share /mnt/network -o username=USERNAME
```

These examples require the appropriate client utilities and a reachable network server.

For CIFS, avoid placing passwords directly in shell commands because they can be exposed through shell history or process inspection. Use a protected credentials file or an appropriate credential-management mechanism.

Network filesystem configuration is covered in greater detail in the networking section.

# 🗁 Understand Mount Namespaces

A mount namespace provides an isolated view of mounted filesystems.

Different processes can have different mount hierarchies even when running on the same Linux kernel.

Inspect the current shell's mount namespace:

```bash
readlink /proc/self/ns/mnt
```

Inspect a process's mount namespace:

```bash
sudo readlink /proc/PROCESS_ID/ns/mnt
```

Create a new mount namespace for a command:

```bash
sudo unshare --mount bash
```

Inside the new namespace, mount operations can be isolated from the host's mount namespace, depending on propagation configuration.

Mount namespaces are important for:

* Containers.
* Sandboxed applications.
* Service isolation.
* System administration.
* Runtime environments.

# 🗁 Inspect Mounted Filesystems

Linux provides several commands for understanding the current mount hierarchy.

Display all mounts:

```bash
findmnt
```

Display mounts in a tree:

```bash
findmnt --tree
```

Display a specific mount:

```bash
findmnt /home
```

Display mount source, filesystem type, and options:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

Display filesystem capacity:

```bash
df -hT
```

Display block-device relationships:

```bash
lsblk -f
```

Each command provides a different view of the system's storage configuration.

# 🗁 Understand the Difference Between findmnt, mount, and df

| Command | Main purpose |
|---|---|
| `findmnt` | Inspect mount relationships and options |
| `mount` | Mount filesystems and display mount information |
| `umount` | Unmount filesystems |
| `df` | Display filesystem space usage |
| `lsblk` | Display block devices and their relationships |
| `blkid` | Identify filesystem types, UUIDs, and labels |

For example:

```bash
findmnt
```

Shows where filesystems are mounted.

```bash
df -hT
```

Shows how much space is used and available.

```bash
lsblk -f
```

Shows the relationship between disks, partitions, filesystems, and mount points.

# 🗁 Understand /proc/self/mountinfo

Linux exposes mount information through the proc filesystem.

Inspect the current process's mount information:

```bash
cat /proc/self/mountinfo
```

This file contains detailed information about:

* Mount IDs.
* Parent mount IDs.
* Major and minor device numbers.
* Filesystem roots.
* Mount points.
* Mount options.
* Optional propagation information.
* Filesystem types.
* Mount sources.
* Superblock options.

It is especially useful for advanced troubleshooting and container-related mount analysis.

# 🗁 Understand Common Mounting Errors

| Error | Possible reason | Investigation |
|---|---|---|
| `mount point does not exist` | Target directory is missing | Create the directory |
| `wrong fs type` | Incorrect type or missing filesystem support | Inspect with `blkid` |
| `special device does not exist` | Incorrect device name | Inspect with `lsblk` |
| `permission denied` | Insufficient privileges or access restrictions | Check permissions and privileges |
| `already mounted` | Filesystem is already mounted | Inspect with `findmnt` |
| `target is busy` | Active processes are using the mount | Use `fuser` or `lsof` |
| `read-only filesystem` | Filesystem or mount is read-only | Inspect mount options and kernel logs |
| `unknown filesystem type` | Missing driver or unsupported filesystem | Check installed filesystem support |

Useful diagnostic commands:

```bash
lsblk -f
```

```bash
sudo blkid
```

```bash
findmnt
```

```bash
df -hT
```

```bash
sudo journalctl -k -n 100
```

# 🗁 Practical Exercises

**Exercise: Inspect existing mounts**

```bash
findmnt
```

Identify the root filesystem, home filesystem, and removable storage mounts.

**Exercise: Inspect mount options**

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

Identify which filesystems are mounted read-only and read-write.

**Exercise: Create a temporary mount point**

```bash
sudo mkdir -p /mnt/lab
```

Use a dedicated test partition and mount it:

```bash
sudo mount /dev/sdb1 /mnt/lab
```

Verify:

```bash
findmnt /mnt/lab
```

**Exercise: Mount by UUID**

Find the UUID:

```bash
sudo blkid /dev/sdb1
```

Mount using the UUID:

```bash
sudo mount UUID=YOUR-FILESYSTEM-UUID /mnt/lab
```

**Exercise: Test a read-only mount**

Unmount the test filesystem:

```bash
sudo umount /mnt/lab
```

Mount it read-only:

```bash
sudo mount -o ro /dev/sdb1 /mnt/lab
```

Inspect its options:

```bash
findmnt -o TARGET,OPTIONS /mnt/lab
```

**Exercise: Practice bind mounting**

Create two directories:

```bash
sudo mkdir -p /mnt/source
sudo mkdir -p /mnt/bind
```

Create a test file:

```bash
sudo touch /mnt/source/example.txt
```

Create the bind mount:

```bash
sudo mount --bind /mnt/source /mnt/bind
```

Verify access:

```bash
ls -la /mnt/bind
```

Unmount:

```bash
sudo umount /mnt/bind
```

**Exercise: Investigate a busy mount**

Open a terminal inside a mounted test filesystem:

```bash
cd /mnt/lab
```

From another terminal, inspect its active users:

```bash
sudo fuser -vm /mnt/lab
```

Return to the first terminal, move outside the mount, and unmount it.

# 🗁 Knowledge Check

1. What is filesystem mounting?
2. What is a mount point?
3. Why does Linux use mount points instead of drive letters?
4. Which command mounts a filesystem?
5. Which command unmounts a filesystem?
6. What is the difference between a temporary mount and a persistent mount?
7. Why are UUIDs useful when mounting filesystems?
8. What is the purpose of the `-t` option?
9. What does the `ro` option do?
10. What is the difference between `rw` and `ro`?
11. What does `noexec` do?
12. What is a bind mount?
13. What is the difference between a normal bind mount and a recursive bind mount?
14. Why can a mount point become busy?
15. How can you identify processes using a mount point?
16. What is the purpose of a lazy unmount?
17. What is a mount namespace?
18. Which command displays filesystem capacity?
19. What information does `/proc/self/mountinfo` provide?
20. Why should active filesystems be unmounted carefully?

# 🗁 Key Takeaways

* Mounting makes a filesystem accessible through a directory.
* A mount point is the directory where the filesystem is attached.
* `mount` attaches filesystems, while `umount` detaches them.
* UUIDs and labels provide alternative filesystem identifiers.
* Mount options control access behavior and filesystem characteristics.
* Read-only mounts are useful for controlled inspection.
* Bind mounts expose existing files or directories through additional paths.
* Mount namespaces provide isolated mount hierarchies.
* `findmnt`, `lsblk`, `blkid`, and `df` are essential storage-inspection tools.
* Busy mount points usually indicate active processes or open references.
* Persistent mounting is configured separately through `/etc/fstab`.
