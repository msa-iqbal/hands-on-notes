# Filesystems

A filesystem is a data structure and set of rules used by an operating system to organize, store, retrieve, and manage data on storage devices.

It defines how files and directories are represented, how storage space is allocated, how metadata is maintained, and how access to stored information is controlled.

Filesystems are essential components of operating systems because they provide a consistent interface between applications and physical storage.

# 🗁 Filesystem Fundamentals

### 🖆 What Is a Filesystem?

A filesystem organizes raw storage into logical structures that an operating system can understand.

Without a filesystem, a storage device is simply a collection of addressable blocks. A filesystem provides structures for:

* Files and directories.
* File names and paths.
* File metadata.
* Storage allocation.
* Free-space management.
* Access permissions.
* Data retrieval.
* Filesystem consistency.

### 🖆 Filesystem Architecture

A simplified filesystem architecture:

```mermaid
flowchart TD
    A["Applications"] --> B["System Calls"]
    B --> C["Virtual Filesystem Layer"]
    C --> D["Filesystem Driver"]
    D --> E["Block I/O Layer"]
    E --> F["Storage Device"]
```

Each layer has a distinct responsibility:

| Layer | Responsibility |
|---|---|
| Applications | Request file operations |
| System calls | Provide kernel interfaces |
| Virtual filesystem | Provide a common filesystem abstraction |
| Filesystem driver | Implement filesystem-specific behavior |
| Block I/O layer | Manage block-device operations |
| Storage device | Persist data |

### 🖆 Filesystem vs Storage Device

A storage device and a filesystem are different concepts.

| Storage Device | Filesystem |
|---|---|
| Provides physical or virtual storage capacity | Organizes storage into files and directories |
| Examples: HDD, SSD, USB drive | Examples: ext4, NTFS, XFS |
| Contains addressable storage blocks | Defines how those blocks are used |
| May contain multiple partitions | Can be created within a partition or volume |

A single storage device can contain multiple filesystems through separate partitions or logical volumes.

### 🖆 Filesystem Components

Common filesystem components include:

| Component | Purpose |
|---|---|
| Superblock | Stores important filesystem metadata |
| Inodes | Store file metadata and data references in Unix-like filesystems |
| Directory entries | Associate names with filesystem objects |
| Data blocks | Store file contents |
| Allocation metadata | Tracks used and available storage |
| Journaling metadata | Supports recovery after interrupted operations in journaling filesystems |
| Checksums | Detect certain forms of data or metadata corruption |

Not every filesystem implements these components in the same way.

# 🗁 Files and Directories

### 🖆 Files

A file is a named filesystem object that stores data or represents another resource.

Examples:

```text
document.txt
image.png
application.exe
server.log
database.sql
```

A filesystem may store file contents in one or more storage blocks.

### 🖆 Directories

A directory organizes filesystem objects and provides a hierarchical naming structure.

Example:

```text
projects/
├── backend/
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── index.html
│   └── styles.css
└── README.md
```

Directories contain entries that associate names with filesystem objects.

### 🖆 File Metadata

Filesystem metadata describes properties of a file.

Common metadata includes:

* File size.
* File type.
* Permissions.
* Ownership.
* Timestamps.
* Storage references.
* Link count.

On Linux, inspect file metadata using:

```bash
stat document.txt
```

List file information:

```bash
ls -l document.txt
```

### 🖆 File Data and Metadata

File data and metadata serve different purposes.

| Data | Metadata |
|---|---|
| Actual file contents | Information describing the file |
| Text, images, binaries, and other content | Size, ownership, permissions, timestamps |
| Usually stored in data blocks | Stored in filesystem-specific metadata structures |

A filesystem can contain valid metadata even when the associated file contents are damaged, and vice versa.

# 🗁 Filesystem Structures

### 🖆 Superblock

A superblock contains essential information about a filesystem.

Depending on the filesystem, it may describe:

* Filesystem size.
* Block size.
* Total block count.
* Free block count.
* Inode information.
* Filesystem state.
* Filesystem features.
* Identifiers.

For ext-family filesystems, inspect filesystem metadata with:

```bash
sudo dumpe2fs /dev/sdb1
```

This command applies to ext2, ext3, and ext4 filesystems.

### 🖆 Inodes

An inode is a filesystem data structure used by Unix-like filesystems to store metadata about a file.

An inode commonly contains:

* File type.
* Permission information.
* Owner and group identifiers.
* File size.
* Timestamps.
* Link count.
* References to data blocks.

An inode does not normally contain the filename itself.

Directory entries associate filenames with inode numbers.

Inspect inode information:

```bash
ls -i
```

Inspect detailed inode metadata:

```bash
stat file.txt
```

### 🖆 Directory Entries

Directory entries map filenames to filesystem objects.

A simplified example:

```text
projects
    ├── 1001 → backend
    ├── 1002 → frontend
    └── 1003 → documentation
```

In Unix-like filesystems, directory entries commonly reference inode numbers.

### 🖆 Data Blocks

A filesystem divides storage into manageable units called blocks or allocation units.

Blocks store file contents and, depending on the filesystem, may also contain metadata.

Block size affects storage efficiency and filesystem behavior.

For ext filesystems, inspect block information:

```bash
sudo tune2fs -l /dev/sdb1
```

### 🖆 Allocation Tables and Metadata

Filesystems need to track which storage regions are allocated and which are available.

Different filesystems use different allocation structures.

Examples include:

* Allocation bitmaps.
* Free-space trees.
* Extent trees.
* Allocation tables.
* Metadata indexes.

These structures allow the filesystem to allocate storage efficiently.

# 🗁 Filesystem Operations

### 🖆 Creating Files

Create a file:

```bash
touch example.txt
```

Write content:

```bash
echo "Filesystem example" > example.txt
```

### 🖆 Reading Files

Display file contents:

```bash
cat example.txt
```

Read large files incrementally:

```bash
less example.txt
```

### 🖆 Updating Files

Append content:

```bash
echo "Additional content" >> example.txt
```

Modify the file using a text editor:

```bash
nano example.txt
```

### 🖆 Deleting Files

Remove a file:

```bash
rm example.txt
```

Remove an empty directory:

```bash
rmdir empty-directory
```

Remove a directory and its contents:

```bash
rm -r directory
```

### 🖆 Renaming Files

Rename a file:

```bash
mv old-name.txt new-name.txt
```

Move a file:

```bash
mv new-name.txt /tmp/
```

### 🖆 Searching Files

Find a file by name:

```bash
find /home -name "document.txt"
```

Search by file type:

```bash
find /var/log -type f
```

Search by size:

```bash
find /home -type f -size +100M
```

# 🗁 Filesystem Types

### 🖆 What Is a Filesystem Type?

A filesystem type defines the format and implementation used to organize data on storage.

Different filesystems provide different capabilities, including:

* Maximum file sizes.
* Maximum volume sizes.
* Journaling.
* Checksums.
* Compression.
* Encryption.
* Snapshots.
* Copy-on-write.
* Access-control mechanisms.

The appropriate filesystem depends on the operating system, workload, storage device, and operational requirements.

### 🖆 Common Filesystem Types

| Filesystem | Common Environment | Main Characteristics |
|---|---|---|
| ext4 | Linux | Journaling, mature, general-purpose |
| XFS | Linux | High-performance, scalable |
| Btrfs | Linux | Copy-on-write, snapshots, checksums |
| ZFS | Unix-like systems | Storage pools, checksums, snapshots |
| FAT32 | Removable storage | Broad compatibility |
| exFAT | Removable storage | Large files and cross-platform support |
| NTFS | Windows | Journaling, permissions, metadata features |
| APFS | Apple platforms | Copy-on-write metadata, snapshots, encryption |
| HFS+ | Older Apple systems | Legacy macOS filesystem |
| ISO 9660 | Optical media | CD-ROM filesystem standard |
| UDF | Optical and removable media | Optical-disc and removable-media support |

### 🖆 Native and Interoperable Filesystems

Native filesystems are designed primarily for a particular operating-system ecosystem.

Examples:

* NTFS is commonly associated with Windows.
* APFS is commonly associated with Apple platforms.
* ext4 is widely used on Linux.

Interoperable filesystems are designed to work across different operating systems.

Examples:

* FAT32.
* exFAT.

Compatibility depends on the operating system, filesystem driver, and supported features.

# 🗁 Journaling Filesystems

### 🖆 What Is Journaling?

Journaling is a filesystem technique that records certain pending changes in a journal before applying them to their final filesystem locations.

If a system crashes or loses power during an update, the journal can help the filesystem recover to a consistent state.

Journaling does not guarantee that every recent file-content write is preserved.

### 🖆 Journaling Workflow

```mermaid
flowchart TD
    A["Filesystem Operation"] --> B["Write Journal Record"]
    B --> C["Commit Journal Transaction"]
    C --> D["Apply Changes to Filesystem"]
    D --> E["Complete Transaction"]
    E --> F["Update Journal State"]
```

The exact transaction and recovery process varies by filesystem and journaling mode.

### 🖆 Journaling Modes

Ext4 supports several journaling modes.

| Mode | Description |
|---|---|
| `data=journal` | Journals file data and metadata |
| `data=ordered` | Writes file data before committing related metadata |
| `data=writeback` | Journals metadata without the same data-ordering guarantee |

The default mode on many Linux distributions is `data=ordered`.

### 🖆 Advantages of Journaling

* Faster recovery after certain crashes.
* Reduced need for extensive filesystem consistency scans.
* Improved metadata consistency.
* Better handling of interrupted metadata operations.

### 🖆 Limitations of Journaling

* Additional write operations.
* Potential performance overhead.
* Does not replace backups.
* Does not guarantee protection against hardware failure.
* Does not necessarily preserve every recent application write.

# 🗁 Copy-on-Write Filesystems

### 🖆 What Is Copy-on-Write?

Copy-on-write (CoW) is a storage-management technique in which existing data blocks are not overwritten immediately.

Instead, modified data is written to new locations, and metadata is updated to reference the new data.

This technique enables features such as snapshots and efficient cloning.

### 🖆 Copy-on-Write Workflow

```mermaid
flowchart TD
    A["Existing Data Block"] --> B["Modification Requested"]
    B --> C["Write New Data Block"]
    C --> D["Update Metadata References"]
    D --> E["New Filesystem State"]
    A --> F["Previous Data Remains Available"]
```

### 🖆 CoW Filesystem Examples

Common CoW filesystems include:

* Btrfs.
* ZFS.
* APFS.

These filesystems implement their own storage and metadata-management mechanisms.

### 🖆 Benefits of Copy-on-Write

* Snapshot support.
* Efficient cloning.
* Preservation of previous data blocks while referenced.
* Improved consistency through metadata updates.
* Support for advanced storage-management operations.

### 🖆 CoW Considerations

Copy-on-write can introduce:

* Write amplification.
* Fragmentation under certain workloads.
* Additional metadata operations.
* Different performance characteristics for random writes.

Filesystem tuning should consider the actual workload.

# 🗁 Filesystem Integrity

### 🖆 What Is Filesystem Integrity?

Filesystem integrity refers to the correctness and consistency of filesystem structures and metadata.

Filesystem damage can result from:

* Unexpected power loss.
* Kernel crashes.
* Storage-device failures.
* Faulty memory.
* Controller problems.
* Software bugs.
* Interrupted storage operations.

### 🖆 Filesystem Checking

Filesystem checking tools inspect filesystem structures and identify inconsistencies.

Common Linux tools:

| Filesystem | Checking Tool |
|---|---|
| ext2/ext3/ext4 | `e2fsck` |
| XFS | `xfs_repair` |
| Btrfs | `btrfs check` |
| FAT | `fsck.fat` |
| NTFS | `ntfsfix` and Windows `chkdsk` |

The appropriate repair procedure depends on the filesystem.

### 🖆 Check an ext4 Filesystem

Inspect filesystem information:

```bash
sudo dumpe2fs /dev/sdb1
```

Check an unmounted filesystem:

```bash
sudo e2fsck -f /dev/sdb1
```

The filesystem should be unmounted before performing a normal offline check or repair.

Do not run repair operations against a mounted read-write filesystem.

### 🖆 Check an XFS Filesystem

Perform a non-modifying consistency check:

```bash
sudo xfs_repair -n /dev/sdb1
```

Perform repair when appropriate:

```bash
sudo xfs_repair /dev/sdb1
```

The filesystem must be unmounted for normal `xfs_repair` operations.

### 🖆 Check a Btrfs Filesystem

Run a non-modifying check:

```bash
sudo btrfs check --readonly /dev/sdb1
```

A read-only check is useful for diagnosis.

Repair operations require careful consideration of filesystem state and available recovery options.

### 🖆 Filesystem Consistency vs Data Integrity

These concepts are related but different.

| Concept | Meaning |
|---|---|
| Filesystem consistency | Filesystem structures and metadata are internally valid |
| Data integrity | Stored content has not been unintentionally modified or corrupted |
| Availability | Data and services can be accessed when needed |
| Durability | Committed data survives failures according to system guarantees |

A filesystem may be structurally consistent while containing corrupted application data.

# 🗁 Virtual Filesystems

### 🖆 What Is a Virtual Filesystem?

A virtual filesystem provides filesystem-like access to information that may not be stored as ordinary files on a disk.

Linux uses virtual filesystems extensively to expose kernel information and system resources.

### 🖆 procfs

`procfs` exposes process and kernel information.

Common location:

```text
/proc
```

Examples:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/uptime
```

Process-specific information is available through directories such as:

```text
/proc/1
/proc/1234
```

### 🖆 sysfs

`sysfs` exposes kernel device and subsystem information.

Common location:

```text
/sys
```

Inspect block devices:

```bash
ls /sys/block
```

Inspect device information:

```bash
ls /sys/class
```

### 🖆 tmpfs

`tmpfs` is a memory-backed filesystem that uses virtual memory.

It can use RAM and may use swap space.

Common uses include:

* Temporary files.
* Runtime data.
* Temporary application storage.
* Shared memory.

Inspect tmpfs mounts:

```bash
findmnt -t tmpfs
```

Create a temporary tmpfs mount:

```bash
sudo mkdir -p /mnt/temporary
sudo mount -t tmpfs -o size=512M tmpfs /mnt/temporary
```

Unmount it:

```bash
sudo umount /mnt/temporary
```

Data stored in tmpfs is not persistent across system shutdown.

### 🖆 devtmpfs

`devtmpfs` is a Linux kernel-managed filesystem used to provide device nodes under:

```text
/dev
```

Examples include:

```text
/dev/sda
/dev/null
/dev/zero
/dev/tty
```

Inspect it:

```bash
findmnt /dev
```

# 🗁 Filesystem Caching and Performance

### 🖆 Page Cache

The Linux kernel uses the page cache to cache file contents in memory.

When an application reads a file, the kernel may serve subsequent reads from memory instead of accessing the storage device again.

This can significantly improve read performance.

### 🖆 Buffering

Buffering allows data to be accumulated or organized before being transferred to storage.

It can improve I/O efficiency by reducing unnecessary operations.

### 🖆 Writeback

Writeback is the process of writing modified cached data to persistent storage.

Linux manages dirty pages and writes them back according to kernel policies and application requests.

Inspect memory information:

```bash
free -h
```

Inspect dirty-page settings:

```bash
sysctl vm.dirty_ratio
sysctl vm.dirty_background_ratio
```

### 🖆 Direct I/O

Direct I/O allows certain applications to perform file I/O without using the normal page-cache path.

It is commonly used in specialized database and storage workloads.

Applications must handle alignment and I/O requirements correctly.

### 🖆 Synchronous and Asynchronous I/O

| I/O Model | Description |
|---|---|
| Synchronous I/O | The calling operation waits for completion |
| Asynchronous I/O | The application can continue while I/O is handled separately |

The actual behavior depends on the application, kernel interface, and storage stack.

### 🖆 Filesystem Performance Monitoring

Inspect filesystem capacity:

```bash
df -h
```

Inspect directory usage:

```bash
du -sh /var/log
```

Inspect block-device activity:

```bash
iostat -xz 1
```

Inspect open files:

```bash
lsof
```

Inspect mounted filesystem details:

```bash
findmnt
```

# 🗁 Filesystem Security

### 🖆 Access Permissions

Filesystems commonly support access-control mechanisms.

Linux permissions include:

* Read.
* Write.
* Execute.

Example:

```bash
chmod 640 document.txt
```

Ownership can be changed using:

```bash
sudo chown user:group document.txt
```

### 🖆 Access Control Lists

Access Control Lists (ACLs) provide more granular permissions than traditional owner-group-other permissions.

Inspect ACLs:

```bash
getfacl document.txt
```

Set an ACL:

```bash
setfacl -m u:alice:r document.txt
```

### 🖆 Filesystem Encryption

Filesystem or block-device encryption protects stored data from unauthorized access when the underlying storage is not otherwise accessible.

Linux commonly uses LUKS with `dm-crypt` for block-device encryption.

Inspect encrypted-device mappings:

```bash
lsblk
```

Inspect device-mapper devices:

```bash
sudo dmsetup ls
```

### 🖆 Filesystem Mount Security

Mount options can restrict certain operations.

Examples include:

* `noexec`.
* `nosuid`.
* `nodev`.
* `ro`.

These options are useful for reducing the attack surface of specific mount points.

# 🗁 Filesystem Backup and Recovery

### 🖆 Why Filesystem Backups Matter

Filesystem consistency mechanisms cannot replace backups.

Backups protect data against:

* Accidental deletion.
* Filesystem corruption.
* Hardware failure.
* Malware.
* Unauthorized modifications.
* Storage-device loss.

### 🖆 File-Level Backup

Use `rsync` to copy directory contents:

```bash
rsync -avh /home/user/ /mnt/backup/user/
```

For remote backup:

```bash
rsync -avh /home/user/ backup-server:/backups/user/
```

### 🖆 Filesystem Images

A filesystem or block-device image can be created using appropriate imaging tools.

Example:

```bash
sudo dd if=/dev/sdb1 of=partition.img bs=4M status=progress
```

Block-level imaging should be performed with a clear understanding of source and destination devices.

### 🖆 Recovery Planning

A recovery plan should define:

* Backup frequency.
* Backup location.
* Retention policy.
* Recovery procedures.
* Recovery testing.
* Recovery time objectives.
* Recovery point objectives.

Regular recovery testing is essential because an untested backup may not be usable when needed.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Filesystem Metadata

1. Identify an existing test partition.
2. Inspect its filesystem type.
3. Display its UUID.
4. Inspect filesystem capacity.
5. Display its mount point.
6. Examine file metadata using `stat`.
7. Identify the filesystem's supported features where applicable.

### 🖆 Exercise: Compare Filesystem Types

Using disposable virtual disks:

1. Create one ext4 filesystem.
2. Create one XFS filesystem.
3. Create one Btrfs filesystem.
4. Mount each filesystem.
5. Create identical test files.
6. Compare filesystem information.
7. Inspect available tools for each filesystem.
8. Record operational differences.

### 🖆 Exercise: Investigate Filesystem Integrity

1. Create a disposable virtual disk.
2. Create an ext4 filesystem.
3. Unmount it.
4. Run an offline filesystem check.
5. Review the output.
6. Mount the filesystem again.
7. Verify that the data is accessible.

### 🖆 Exercise: Explore Virtual Filesystems

1. Inspect `/proc`.
2. Read `/proc/meminfo`.
3. Inspect `/sys/block`.
4. Identify the filesystem mounted at `/dev`.
5. Create a temporary tmpfs mount.
6. Write a test file.
7. Unmount tmpfs.
8. Confirm that its temporary contents are no longer available.

### 🖆 Exercise: Analyze Filesystem Performance

1. Inspect available filesystem capacity.
2. Measure directory usage.
3. Monitor disk activity.
4. Create a large test file.
5. Observe I/O activity.
6. Compare repeated reads.
7. Record the effect of caching.

# 🗁 Key Takeaways

* A filesystem organizes storage into files, directories, and metadata structures.
* Filesystems provide abstraction between applications and physical storage.
* Superblocks, inodes, directory entries, and data blocks are important filesystem structures.
* Different filesystem types provide different capabilities and trade-offs.
* Journaling helps recover filesystem consistency after certain failures.
* Copy-on-write enables snapshots and efficient cloning.
* Filesystem checking tools detect and repair certain forms of structural damage.
* Virtual filesystems expose kernel and runtime information.
* Page caching and writeback improve I/O performance.
* Permissions, ACLs, and encryption help protect stored data.
* Backups remain essential for reliable data recovery.
