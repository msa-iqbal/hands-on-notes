# Linux Logical Volume Manager (LVM)

Logical Volume Manager (LVM) is a Linux storage management system that provides a flexible abstraction layer between physical storage devices and filesystems.

Instead of creating filesystems directly on fixed disk partitions, LVM allows you to combine storage devices into storage pools and allocate logical volumes from those pools.

This makes it easier to expand storage, reorganize capacity, create snapshots, and manage storage without being restricted to the size of an individual partition.

# 🗁 What Is LVM?

LVM stands for **Logical Volume Manager**.

It manages storage through a logical layer between physical disks and filesystems.

Without LVM, a typical storage layout looks like this:

```text
Physical Disk
    |
    v
Partition
    |
    v
Filesystem
    |
    v
Mount Point
```

With LVM, the layout becomes:

```text
Physical Disk
    |
    v
Partition (optional)
    |
    v
Physical Volume (PV)
    |
    v
Volume Group (VG)
    |
    v
Logical Volume (LV)
    |
    v
Filesystem
    |
    v
Mount Point
```

LVM allows multiple physical storage devices to contribute capacity to a shared volume group.

You can then create logical volumes from that shared capacity.

### 🖆 Why Use LVM?

Traditional partitions have fixed boundaries. Expanding or reorganizing them can require partition-table changes and additional filesystem operations.

LVM provides more flexible storage management.

Common benefits include:

* Combine multiple disks into one storage pool.
* Create multiple logical volumes from a shared pool.
* Extend logical volumes when more storage is required.
* Move physical data between storage devices.
* Create snapshots for supported backup and recovery workflows.
* Use thin provisioning to allocate storage more flexibly.
* Manage storage independently from the physical disk layout.

### 🖆 LVM Use Cases

| Use case | Description |
|---|---|
| Server storage | Allocate storage for applications, databases, and logs |
| Storage expansion | Add another disk to an existing volume group |
| Flexible allocation | Resize logical volumes as requirements change |
| Snapshots | Capture a point-in-time logical volume state |
| Virtualization | Manage storage pools for virtual machines |
| Data migration | Move allocated extents between physical volumes |

### 🖆 LVM Limitations and Tradeoffs

LVM adds flexibility, but also introduces another storage-management layer.

Consider these tradeoffs:

* More configuration and administration than ordinary partitions.
* Additional complexity during boot and recovery.
* LVM metadata must be protected.
* Storage operations require careful planning.
* LVM does not automatically provide redundancy or replace RAID.
* A logical volume can become unavailable if its required physical storage is unavailable.

# 🗁 LVM Architecture

LVM uses three fundamental storage objects:

* Physical Volume (PV)
* Volume Group (VG)
* Logical Volume (LV)

### 🖆 Physical Volume (PV)

A Physical Volume is a block device prepared for use by LVM.

A PV can be:

* An entire physical disk.
* A disk partition.
* A suitable virtual block device.

Examples:

```text
/dev/sdb
/dev/sdc
/dev/sdb1
/dev/nvme1n1p1
```

An LVM physical volume contains metadata that identifies it as an LVM-managed device.

Create a PV using:

```bash
sudo pvcreate /dev/sdb
```

Inspect physical volumes:

```bash
sudo pvs
```

Detailed information:

```bash
sudo pvdisplay
```

### 🖆 Volume Group (VG)

A Volume Group combines one or more physical volumes into a storage pool.

Logical volumes are allocated from the available capacity of this pool.

Example:

```text
/dev/sdb ──┐
           ├── Volume Group: vg_data
/dev/sdc ──┘
```

Create a volume group:

```bash
sudo vgcreate vg_data /dev/sdb /dev/sdc
```

Inspect volume groups:

```bash
sudo vgs
```

Detailed information:

```bash
sudo vgdisplay
```

### 🖆 Logical Volume (LV)

A Logical Volume is a virtual block device created from a volume group's available capacity.

It behaves like a block device and can contain a filesystem.

Example:

```text
Volume Group: vg_data
    |
    ├── Logical Volume: lv_documents
    ├── Logical Volume: lv_backups
    └── Logical Volume: lv_database
```

Create a logical volume:

```bash
sudo lvcreate -L 20G -n lv_documents vg_data
```

Inspect logical volumes:

```bash
sudo lvs
```

Detailed information:

```bash
sudo lvdisplay
```

### 🖆 LVM Storage Hierarchy

```text
Physical Storage
    |
    +-- /dev/sdb
    |      |
    |      +-- Physical Volume
    |
    +-- /dev/sdc
           |
           +-- Physical Volume
                  |
                  v
             Volume Group
                vg_data
                  |
          +-------+-------+
          |       |       |
          v       v       v
        LV 1    LV 2    LV 3
          |       |       |
          v       v       v
      Filesystem Filesystem Filesystem
          |       |       |
          v       v       v
       /data   /backup  /database
```

# 🗁 LVM Components and Terminology

### 🖆 Physical Extents (PE)

LVM divides physical volume capacity into fixed-size allocation units called **Physical Extents**.

A Physical Extent is the smallest unit of storage that LVM allocates from a physical volume.

For example, if the extent size is 4 MiB:

```text
1 Physical Extent = 4 MiB

100 Physical Extents = 400 MiB
```

### 🖆 Logical Extents (LE)

A Logical Volume is also divided into allocation units called **Logical Extents**.

Each Logical Extent maps to a Physical Extent or, depending on the LVM layout, to an allocated extent arrangement.

In a standard linear logical volume:

```text
Logical Extent 1  -> Physical Extent 1
Logical Extent 2  -> Physical Extent 2
Logical Extent 3  -> Physical Extent 3
```

The physical extents may be located on different physical volumes within the same volume group.

### 🖆 Extent Size

The extent size determines the allocation granularity of a volume group.

Inspect it using:

```bash
sudo vgdisplay vg_data
```

Look for:

```text
PE Size
```

You can specify an extent size when creating a volume group:

```bash
sudo vgcreate -s 4M vg_data /dev/sdb
```

Choose the extent size carefully when designing a new volume group. Changing the extent size of an existing volume group is not a routine resizing operation.

### 🖆 Device Mapper

LVM uses the Linux Device Mapper subsystem to create logical block devices.

Logical volumes commonly appear through two paths:

```text
/dev/vg_data/lv_documents
```

And:

```text
/dev/mapper/vg_data-lv_documents
```

These paths normally refer to the same logical volume device.

Inspect device mapper information:

```bash
ls -l /dev/mapper/
```

Display block-device relationships:

```bash
lsblk
```

### 🖆 LVM Metadata

LVM stores metadata describing:

* Physical volumes.
* Volume groups.
* Logical volumes.
* Extent allocation.
* Snapshot and thin-pool information.

Metadata is essential for reconstructing the LVM storage layout.

Important metadata locations include:

```text
/etc/lvm/backup/
/etc/lvm/archive/
```

LVM also maintains metadata on physical volumes.

# 🗁 Installing LVM Tools

The primary LVM administration tools are provided by the `lvm2` package.

### 🖆 Ubuntu and Debian

Update package information:

```bash
sudo apt update
```

Install LVM:

```bash
sudo apt install lvm2
```

Check the installed version:

```bash
lvm version
```

### 🖆 Fedora

```bash
sudo dnf install lvm2
```

### 🖆 Arch Linux

```bash
sudo pacman -S lvm2
```

### 🖆 Verify LVM Commands

Check command availability:

```bash
command -v pvcreate
command -v vgcreate
command -v lvcreate
command -v pvs
command -v vgs
command -v lvs
```

# 🗁 Inspecting LVM Storage

Before modifying LVM storage, inspect the existing devices and their relationships.

### 🖆 List Block Devices

```bash
lsblk
```

Show filesystem information:

```bash
lsblk -f
```

Display device types and sizes:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### 🖆 Inspect Physical Volumes

```bash
sudo pvs
```

Show additional details:

```bash
sudo pvs -o pv_name,pv_size,pv_free,vg_name
```

Detailed physical volume information:

```bash
sudo pvdisplay
```

### 🖆 Inspect Volume Groups

```bash
sudo vgs
```

Show capacity and free space:

```bash
sudo vgs -o vg_name,vg_size,vg_free
```

Detailed information:

```bash
sudo vgdisplay
```

### 🖆 Inspect Logical Volumes

```bash
sudo lvs
```

Show logical volume sizes and volume groups:

```bash
sudo lvs -o lv_name,vg_name,lv_size,lv_attr
```

Detailed information:

```bash
sudo lvdisplay
```

### 🖆 Display LVM Relationships

```bash
sudo lvs -a -o +devices
```

This command displays logical volumes and their underlying devices.

Use it when investigating where logical volume extents are allocated.

# 🗁 Creating an LVM Storage Environment

This practical exercise creates an isolated LVM environment using loopback-backed virtual disks.

Use disposable lab files. Do not select your operating system disk, an existing data disk, or a device containing important information.

The following commands create two 2 GiB virtual disk files under `/tmp`.

### 🖆 Create Virtual Disk Files

```bash
sudo truncate -s 2G /tmp/lvm-disk1.img
sudo truncate -s 2G /tmp/lvm-disk2.img
```

Associate the files with loop devices:

```bash
sudo losetup --find --show /tmp/lvm-disk1.img
sudo losetup --find --show /tmp/lvm-disk2.img
```

The commands return loop device names, for example:

```text
/dev/loop0
/dev/loop1
```

Use the actual device names returned by your system in the following commands.

### 🖆 Inspect Loop Devices

```bash
sudo losetup -a
```

Display the devices:

```bash
lsblk
```

### 🖆 Prepare Physical Volumes

Initialize both loop devices as LVM physical volumes:

```bash
sudo pvcreate /dev/loop0 /dev/loop1
```

Verify:

```bash
sudo pvs
```

### 🖆 Create a Volume Group

Combine both physical volumes:

```bash
sudo vgcreate vg_lab /dev/loop0 /dev/loop1
```

Inspect:

```bash
sudo vgs
```

The volume group now provides a shared storage pool.

### 🖆 Create a Logical Volume

Create a 1 GiB logical volume:

```bash
sudo lvcreate -L 1G -n lv_data vg_lab
```

Verify:

```bash
sudo lvs
```

Inspect the resulting block device:

```bash
lsblk
```

### 🖆 Create a Filesystem

Format the logical volume with an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/vg_lab/lv_data
```

Inspect its filesystem information:

```bash
sudo blkid /dev/vg_lab/lv_data
```

### 🖆 Mount the Logical Volume

Create a mount point:

```bash
sudo mkdir -p /mnt/lvm-data
```

Mount the filesystem:

```bash
sudo mount /dev/vg_lab/lv_data /mnt/lvm-data
```

Verify:

```bash
findmnt /mnt/lvm-data
```

Check available space:

```bash
df -h /mnt/lvm-data
```

### 🖆 Test File Storage

Create a test file:

```bash
echo "LVM storage test" | sudo tee /mnt/lvm-data/test.txt
```

Read it:

```bash
cat /mnt/lvm-data/test.txt
```

Inspect the mounted filesystem:

```bash
ls -lah /mnt/lvm-data
```

# 🗁 Extending LVM Storage

One of LVM's major advantages is the ability to increase storage capacity by adding physical storage and extending logical volumes.

There are two separate operations:

* Extend the logical volume.
* Grow the filesystem.

Increasing the logical volume does not automatically guarantee that the filesystem will use the additional capacity.

### 🖆 Add a Physical Volume to an Existing Volume Group

Initialize another available block device:

```bash
sudo pvcreate /dev/sdd
```

Add it to the existing volume group:

```bash
sudo vgextend vg_data /dev/sdd
```

Verify:

```bash
sudo pvs
sudo vgs
```

The volume group now includes the capacity of the additional physical volume.

### 🖆 Extend a Logical Volume

Extend a logical volume by 10 GiB:

```bash
sudo lvextend -L +10G /dev/vg_data/lv_documents
```

Alternatively, use a percentage of the remaining free space:

```bash
sudo lvextend -l +100%FREE /dev/vg_data/lv_documents
```

The `-L` option specifies a size.

The `-l` option specifies a number of logical extents or an extent-based percentage.

Inspect the new logical volume size:

```bash
sudo lvs
```

### 🖆 Extend an ext4 Filesystem

If the logical volume contains ext4, grow the filesystem:

```bash
sudo resize2fs /dev/vg_data/lv_documents
```

For a mounted ext4 filesystem, online growth is supported.

Verify:

```bash
df -h
```

### 🖆 Extend an XFS Filesystem

XFS supports online filesystem growth.

First, identify the mount point:

```bash
findmnt
```

Grow the filesystem using its mount point:

```bash
sudo xfs_growfs /data
```

Replace `/data` with the actual mount point.

XFS must be mounted when using `xfs_growfs`.

### 🖆 Extend the Logical Volume and Filesystem Together

The `-r` option requests filesystem resizing after extending the logical volume:

```bash
sudo lvextend -r -L +10G /dev/vg_data/lv_documents
```

This is convenient because LVM attempts to resize the supported filesystem as part of the operation.

Verify both layers:

```bash
sudo lvs
df -h
```

For critical systems, inspect the command output and verify that the filesystem resize completed successfully.

# 🗁 Reducing LVM Storage

Reducing a logical volume is more complicated than extending one.

The filesystem must first be reduced so that its data fits within the smaller logical volume.

**Never reduce a logical volume before ensuring that its filesystem has been safely reduced.** Doing so can destroy data.

### 🖆 Shrinking an ext4 Logical Volume

For an ext4 filesystem, the general procedure is:

1. Back up important data.
2. Unmount the filesystem.
3. Check the filesystem.
4. Shrink the filesystem.
5. Reduce the logical volume.
6. Check the filesystem again.
7. Mount and verify the result.

Example:

```bash
sudo umount /mnt/lvm-data
```

Check the filesystem:

```bash
sudo e2fsck -f /dev/vg_data/lv_documents
```

Shrink the filesystem to 8 GiB:

```bash
sudo resize2fs /dev/vg_data/lv_documents 8G
```

Only after the filesystem has been successfully reduced, reduce the logical volume:

```bash
sudo lvreduce -L 8G /dev/vg_data/lv_documents
```

Check the filesystem again:

```bash
sudo e2fsck -f /dev/vg_data/lv_documents
```

Mount and verify:

```bash
sudo mount /dev/vg_data/lv_documents /mnt/lvm-data
df -h /mnt/lvm-data
```

The example assumes the filesystem's actual data and metadata can fit within the target size. Filesystem resizing tools enforce their own minimum-size constraints.

### 🖆 XFS Shrinking Limitation

XFS does not support shrinking an existing filesystem.

You cannot safely use `lvreduce` to shrink an LV containing XFS while preserving that filesystem.

A common migration approach is:

1. Create a smaller logical volume.
2. Format it with a filesystem.
3. Copy the data.
4. Verify the copied data.
5. Update the mount configuration.
6. Remove the old volume only after successful migration.

# 🗁 LVM Snapshots

An LVM snapshot records a point-in-time view of a logical volume.

Snapshots can be useful for backup workflows, testing, and temporarily preserving a consistent state while making changes.

A snapshot is not automatically a complete backup.

### 🖆 Create an LVM Snapshot

Create a snapshot of a logical volume:

```bash
sudo lvcreate -L 2G -s -n lv_documents_snapshot /dev/vg_data/lv_documents
```

Options:

* `-L 2G`: Allocate 2 GiB for snapshot copy-on-write storage.
* `-s`: Create a snapshot.
* `-n`: Specify the snapshot name.

Inspect snapshots:

```bash
sudo lvs
```

### 🖆 How Classic LVM Snapshots Work

A classic LVM snapshot uses copy-on-write behavior.

When data in the original logical volume changes, the original data blocks that existed at snapshot creation time are preserved in the snapshot's storage area.

This allows the snapshot to retain its point-in-time view.

If the snapshot's allocated storage becomes full, the snapshot can become invalid.

Monitor snapshot usage:

```bash
sudo lvs -o lv_name,origin,lv_size,data_percent
```

### 🖆 Mount a Snapshot

For a filesystem that supports the required snapshot access pattern, activate and mount the snapshot using an appropriate read-only workflow.

For an ext4 example:

```bash
sudo mkdir -p /mnt/lvm-snapshot
sudo mount -o ro /dev/vg_data/lv_documents_snapshot /mnt/lvm-snapshot
```

Inspect the snapshot:

```bash
findmnt /mnt/lvm-snapshot
```

The snapshot should be treated as a separate point-in-time view, not as an independent backup copy.

### 🖆 Remove an LVM Snapshot

Unmount it first if mounted:

```bash
sudo umount /mnt/lvm-snapshot
```

Remove the snapshot:

```bash
sudo lvremove /dev/vg_data/lv_documents_snapshot
```

Confirm the correct snapshot before approving the removal.

# 🗁 LVM Thin Provisioning

Thin provisioning allows logical volumes to be created with a virtual size larger than the physical storage currently allocated to their data.

Instead of reserving all the requested space immediately, LVM allocates physical data blocks as they are written.

### 🖆 Thin Pool

A thin pool is a special logical volume that manages:

* Data storage.
* Metadata describing block allocation.
* Space allocation for thin logical volumes.

Conceptual structure:

```text
Volume Group: vg_data
    |
    +-- Thin Pool: thin_pool
           |
           +-- Data Area
           |
           +-- Metadata Area
                  |
                  +-- Thin LV: lv_vm01
                  |
                  +-- Thin LV: lv_vm02
                  |
                  +-- Thin LV: lv_vm03
```

### 🖆 Create a Thin Pool

Create a thin pool with 20 GiB of data capacity:

```bash
sudo lvcreate --type thin-pool \
  -L 20G \
  -n thin_pool \
  vg_data
```

Inspect it:

```bash
sudo lvs -a
```

### 🖆 Create a Thin Logical Volume

Create a thin logical volume with a virtual size of 50 GiB:

```bash
sudo lvcreate --type thin \
  -V 50G \
  -T vg_data/thin_pool \
  -n lv_vm01
```

The logical volume has a virtual size of 50 GiB, while the thin pool initially reserves less physical data capacity for its contents.

### 🖆 Monitor Thin Pool Usage

```bash
sudo lvs -a -o lv_name,lv_size,data_percent,metadata_percent
```

Monitor both data and metadata utilization.

If a thin pool runs out of data or metadata capacity, writes to thin volumes can fail.

Thin provisioning therefore requires active capacity monitoring and a plan for extending the pool.

### 🖆 Thin Provisioning Considerations

* Virtual capacity can exceed currently allocated physical capacity.
* Multiple thin volumes share the same pool.
* Pool exhaustion can affect multiple logical volumes.
* Metadata capacity is important as well as data capacity.
* Thin provisioning does not create additional physical storage.
* Snapshots of thin volumes have different allocation behavior from classic snapshots.

# 🗁 Moving Data Between Physical Volumes

LVM can move allocated physical extents from one physical volume to another within the same volume group.

The `pvmove` command is useful when replacing a disk or removing a physical volume from a volume group.

### 🖆 Inspect Physical Volume Allocation

```bash
sudo pvs
```

Display which devices hold logical volume extents:

```bash
sudo lvs -a -o +devices
```

### 🖆 Move Allocated Extents

Move allocated extents from `/dev/sdb` to `/dev/sdc`:

```bash
sudo pvmove /dev/sdb /dev/sdc
```

The destination must have enough free capacity for the extents being moved.

Monitor the physical volumes:

```bash
sudo pvs
```

### 🖆 Remove a Physical Volume from a Volume Group

After successfully moving all allocated extents away from the source physical volume:

```bash
sudo vgreduce vg_data /dev/sdb
```

Verify:

```bash
sudo pvs
sudo vgs
```

Only remove or repurpose the old physical device after confirming that it no longer contains required LVM data.

# 🗁 Activating and Deactivating LVM

LVM logical volumes may need to be activated before they can be used.

### 🖆 Scan for LVM Devices

```bash
sudo pvscan
```

Scan for volume groups:

```bash
sudo vgscan
```

Scan for logical volumes:

```bash
sudo lvscan
```

### 🖆 Activate a Volume Group

Activate all logical volumes in a volume group:

```bash
sudo vgchange -ay vg_data
```

Activate all available volume groups:

```bash
sudo vgchange -ay
```

### 🖆 Deactivate a Volume Group

First, ensure that filesystems are unmounted and that no dependent applications are using the volumes.

Then deactivate the volume group:

```bash
sudo vgchange -an vg_data
```

### 🖆 Activate a Logical Volume

```bash
sudo lvchange -ay /dev/vg_data/lv_documents
```

Deactivate a logical volume:

```bash
sudo lvchange -an /dev/vg_data/lv_documents
```

Do not deactivate an active volume that is still required by a mounted filesystem or running application.

# 🗁 Persistent Mounting of LVM Logical Volumes

A logical volume can be mounted automatically during system startup.

The most reliable approach is to identify the filesystem using its UUID and configure `/etc/fstab`.

### 🖆 Find the Filesystem UUID

```bash
sudo blkid /dev/vg_data/lv_documents
```

Example output:

```text
/dev/mapper/vg_data-lv_documents:
UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
TYPE="ext4"
```

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /data/documents
```

### 🖆 Configure `/etc/fstab`

Add an entry using the actual filesystem UUID:

```fstab
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /data/documents ext4 defaults 0 2
```

Replace the example UUID with the real value.

### 🖆 Validate the Configuration

Check the configuration:

```bash
sudo findmnt --verify
```

Test mounting:

```bash
sudo mount -a
```

Verify:

```bash
findmnt /data/documents
```

Ensure that the relevant LVM volumes are available during boot before relying on the mount configuration.

# 🗁 Removing LVM Storage

Removing LVM objects is destructive. Always identify the correct device and logical volume before executing removal commands.

Back up important data and confirm that no mounted filesystem, application, or other dependency still uses the volume.

The normal removal order is:

```text
Filesystem
    |
    v
Logical Volume
    |
    v
Volume Group
    |
    v
Physical Volume
```

### 🖆 Remove a Logical Volume

Unmount its filesystem:

```bash
sudo umount /mnt/lvm-data
```

Remove the logical volume:

```bash
sudo lvremove /dev/vg_lab/lv_data
```

Verify:

```bash
sudo lvs
```

### 🖆 Remove a Volume Group

A volume group can only be removed after its logical volumes have been removed or otherwise safely dealt with.

Remove the volume group:

```bash
sudo vgremove vg_lab
```

Verify:

```bash
sudo vgs
```

### 🖆 Remove Physical Volume Metadata

After the volume group no longer uses the physical volume:

```bash
sudo pvremove /dev/loop0
sudo pvremove /dev/loop1
```

Verify:

```bash
sudo pvs
```

### 🖆 Detach Loop Devices

Detach the loop devices:

```bash
sudo losetup -d /dev/loop0
sudo losetup -d /dev/loop1
```

Remove the lab files:

```bash
sudo rm /tmp/lvm-disk1.img
sudo rm /tmp/lvm-disk2.img
```

Confirm that the loop devices correspond to your lab files before detaching them.

# 🗁 LVM Metadata Backup and Recovery

LVM metadata describes the relationship between physical volumes, volume groups, and logical volumes.

Losing or corrupting this metadata can make storage difficult to recover.

### 🖆 Automatic Metadata Backups

LVM commonly maintains metadata backups in:

```text
/etc/lvm/backup/
/etc/lvm/archive/
```

Inspect the backup directory:

```bash
sudo ls -lah /etc/lvm/backup/
```

Inspect archived metadata:

```bash
sudo ls -lah /etc/lvm/archive/
```

These files are useful for recovering LVM configuration, but they do not contain a backup of the actual filesystem data.

### 🖆 Create a Manual Metadata Backup

Back up a volume group's metadata:

```bash
sudo vgcfgbackup vg_data
```

The command writes a metadata backup using the configured LVM backup location.

### 🖆 Restore LVM Metadata

The `vgcfgrestore` command can restore volume group metadata from a backup.

Example:

```bash
sudo vgcfgrestore -f /path/to/metadata-backup vg_data
```

Metadata restoration must be performed with great care.

The backup must match the actual physical volumes and intended storage layout. Restoring outdated metadata can make valid data inaccessible or overwrite current allocation information.

Before recovery:

1. Identify the affected physical volumes.
2. Preserve the current state where possible.
3. Locate a suitable metadata backup.
4. Verify the backup's device and volume group information.
5. Understand the expected physical extent layout.
6. Restore only when the recovery plan is clear.

Never treat `vgcfgrestore` as a general-purpose filesystem recovery command.

# 🗁 LVM Troubleshooting

### 🖆 Physical Volume Not Detected

Inspect block devices:

```bash
lsblk
```

Scan for physical volumes:

```bash
sudo pvscan
```

Scan for volume groups:

```bash
sudo vgscan
```

Inspect available PVs:

```bash
sudo pvs
```

Check whether the physical device is connected and visible to the operating system.

### 🖆 Volume Group Is Not Active

Inspect volume groups:

```bash
sudo vgs
```

Activate the required group:

```bash
sudo vgchange -ay vg_data
```

Inspect logical volumes:

```bash
sudo lvs
```

### 🖆 Logical Volume Is Not Available

Check logical volume status:

```bash
sudo lvscan
```

Activate the logical volume:

```bash
sudo lvchange -ay /dev/vg_data/lv_documents
```

Verify:

```bash
ls -l /dev/vg_data/
```

### 🖆 Volume Group Has No Free Space

Inspect available capacity:

```bash
sudo vgs
```

Check physical volume capacity:

```bash
sudo pvs
```

Possible solutions include:

* Add another physical volume.
* Extend the volume group.
* Reorganize existing logical volumes.
* Remove unused logical volumes after verifying their contents.
* Move allocated extents to other physical volumes when necessary.

To add another physical volume:

```bash
sudo pvcreate /dev/sdd
sudo vgextend vg_data /dev/sdd
```

### 🖆 Logical Volume Is Full

Inspect logical volume sizes:

```bash
sudo lvs
```

Check filesystem usage:

```bash
df -h
```

If the volume group has available space, extend the logical volume and filesystem:

```bash
sudo lvextend -r -L +5G /dev/vg_data/lv_documents
```

### 🖆 Filesystem Does Not Show the New Capacity

Inspect the logical volume:

```bash
sudo lvs
```

Check the filesystem:

```bash
df -h
```

If the logical volume is larger than the filesystem, grow the filesystem using the correct filesystem-specific command.

For ext4:

```bash
sudo resize2fs /dev/vg_data/lv_documents
```

For XFS:

```bash
sudo xfs_growfs /data
```

### 🖆 Snapshot Is Full

Inspect snapshot usage:

```bash
sudo lvs -o lv_name,origin,lv_size,data_percent
```

If a classic snapshot is full, it may become invalid.

Review the snapshot's purpose and available volume group capacity. Depending on the situation, extend the snapshot or recreate it with sufficient capacity.

Do not assume a full snapshot still provides a valid point-in-time view.

### 🖆 Thin Pool Is Running Out of Space

Inspect thin pool utilization:

```bash
sudo lvs -a -o lv_name,lv_size,data_percent,metadata_percent
```

If the pool is running low, plan to extend its data or metadata capacity as appropriate.

For example, extending a thin pool's data capacity:

```bash
sudo lvextend -L +10G vg_data/thin_pool
```

The volume group must have sufficient free capacity. Monitor metadata separately because extending only the data area does not solve metadata exhaustion.

# 🗁 LVM Best Practices

### 🖆 Plan Storage Before Creating Volumes

Determine:

* Expected storage requirements.
* Number and size of physical devices.
* Volume group layout.
* Logical volume allocation.
* Filesystem selection.
* Snapshot requirements.
* Backup and recovery procedures.

### 🖆 Use Descriptive Names

Prefer names that communicate the purpose of each storage object.

Example:

```text
vg_server
vg_database
vg_virtual_machines

lv_application
lv_database
lv_backups
lv_logs
```

### 🖆 Monitor Free Capacity

Regularly inspect:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Monitor both physical capacity and thin-pool or snapshot utilization where applicable.

### 🖆 Back Up Important Data

LVM snapshots are not a replacement for independent backups.

Maintain backups on separate storage or an appropriate remote backup system.

### 🖆 Protect LVM Metadata

Preserve:

```text
/etc/lvm/backup/
/etc/lvm/archive/
```

Include these metadata files in your system configuration backup strategy.

### 🖆 Understand Filesystem Resizing Rules

Remember:

* ext4 supports online growth and offline shrinking.
* XFS supports online growth but cannot shrink.
* LVM logical volume resizing and filesystem resizing are separate operations unless a tool successfully performs both.

### 🖆 Do Not Confuse LVM with RAID

LVM provides logical storage management.

RAID provides storage redundancy and/or performance characteristics depending on its configuration.

They solve different problems and can be used together, but LVM alone does not guarantee disk-failure protection.

# 🗁 Practical Exercises

### 🖆 Exercise: Create an LVM Storage Pool

Using two disposable virtual disks:

1. Create two loopback-backed disk files.
2. Attach them to loop devices.
3. Initialize both as physical volumes.
4. Create a volume group.
5. Create a logical volume.
6. Format it with ext4.
7. Mount it.
8. Create a test file.
9. Verify the filesystem and storage layout.

### 🖆 Exercise: Extend a Logical Volume

1. Inspect the current volume group capacity.
2. Add another disposable physical volume.
3. Extend the volume group.
4. Increase the logical volume size.
5. Grow the filesystem.
6. Verify the new available capacity.

### 🖆 Exercise: Create and Inspect a Snapshot

1. Create a logical volume containing test data.
2. Create a classic LVM snapshot.
3. Modify files on the original volume.
4. Mount the snapshot read-only.
5. Compare the original and snapshot contents.
6. Remove the snapshot after testing.

### 🖆 Exercise: Practice Storage Recovery

In a disposable lab:

1. Create a volume group and logical volume.
2. Create a metadata backup using `vgcfgbackup`.
3. Inspect the generated backup.
4. Identify the physical volumes and logical volumes described in it.
5. Document a recovery procedure without deliberately corrupting production metadata.

# 🗁 Knowledge Check

### 🖆 Questions

1. What does LVM stand for?
2. What is a Physical Volume?
3. What is a Volume Group?
4. What is a Logical Volume?
5. What is the relationship between Physical Extents and Logical Extents?
6. What is the purpose of the Linux Device Mapper?
7. Which command creates a physical volume?
8. Which command creates a volume group?
9. Which command creates a logical volume?
10. How can you inspect available volume group capacity?
11. What is the difference between `lvextend` and `resize2fs`?
12. How can you extend an ext4 logical volume and filesystem together?
13. Why must a filesystem be reduced before its logical volume?
14. Can an XFS filesystem be shrunk?
15. What is the purpose of an LVM snapshot?
16. What happens when a classic snapshot's copy-on-write storage becomes full?
17. What is thin provisioning?
18. What is the purpose of `pvmove`?
19. Where does LVM store metadata backup files?
20. Does LVM automatically provide RAID-style redundancy?

### 🖆 Answers

1. Logical Volume Manager.
2. A block device initialized for LVM management.
3. A storage pool combining one or more physical volumes.
4. A virtual block device allocated from a volume group.
5. Physical extents represent allocation units on PVs; logical extents represent allocation units within LVs.
6. It provides the kernel infrastructure used to create mapped block devices, including LVM logical volumes.
7. `pvcreate`.
8. `vgcreate`.
9. `lvcreate`.
10. `vgs` or `vgdisplay`.
11. `lvextend` increases the logical volume; `resize2fs` grows an ext4 filesystem.
12. Use `lvextend -r`.
13. To prevent filesystem data from extending beyond the smaller logical volume.
14. No.
15. To preserve a point-in-time view of a logical volume.
16. The classic snapshot can become invalid.
17. Allocating physical storage as data is written rather than reserving all virtual capacity immediately.
18. It moves allocated physical extents between physical volumes.
19. Commonly under `/etc/lvm/backup/` and `/etc/lvm/archive/`.
20. No. LVM and RAID have different purposes.

# 🗁 Key Takeaways

* LVM provides flexible logical storage management in Linux.
* A Physical Volume is the foundation of LVM storage.
* A Volume Group combines physical volumes into a shared storage pool.
* A Logical Volume provides a virtual block device for filesystems and applications.
* Physical and logical extents are the fundamental allocation units.
* Logical volumes can be extended when sufficient volume group capacity is available.
* Filesystem growth is a separate operation unless successfully performed through `lvextend -r`.
* ext4 supports shrinking when the correct offline procedure is followed; XFS does not support shrinking.
* Snapshots and thin provisioning provide additional storage-management capabilities.
* `pvmove` can help migrate allocated extents between physical volumes.
* LVM metadata backups are important for recovery.
* LVM does not replace independent backups or RAID redundancy.

# 🗁 Further Reading

* [LVM Administrator's Guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
* [Linux Manual: pvcreate](https://man7.org/linux/man-pages/man8/pvcreate.8.html)
* [Linux Manual: vgcreate](https://man7.org/linux/man-pages/man8/vgcreate.8.html)
* [Linux Manual: lvcreate](https://man7.org/linux/man-pages/man8/lvcreate.8.html)
* [Linux Manual: lvextend](https://man7.org/linux/man-pages/man8/lvextend.8.html)
* [Linux Manual: pvmove](https://man7.org/linux/man-pages/man8/pvmove.8.html)

# 🗁 Linux Logical Volume Manager (LVM)

Logical Volume Manager (LVM) is a Linux storage management system that provides a flexible abstraction layer between physical storage devices and filesystems.

Instead of creating filesystems directly on fixed disk partitions, LVM allows you to combine storage devices into storage pools and allocate logical volumes from those pools.

This makes it easier to expand storage, reorganize capacity, create snapshots, and manage storage without being restricted to the size of an individual partition.

# 🗁 What Is LVM?

LVM stands for **Logical Volume Manager**.

It manages storage through a logical layer between physical disks and filesystems.

Without LVM, a typical storage layout looks like this:

```text
Physical Disk
    |
    v
Partition
    |
    v
Filesystem
    |
    v
Mount Point
```

With LVM, the layout becomes:

```text
Physical Disk
    |
    v
Partition (optional)
    |
    v
Physical Volume (PV)
    |
    v
Volume Group (VG)
    |
    v
Logical Volume (LV)
    |
    v
Filesystem
    |
    v
Mount Point
```

LVM allows multiple physical storage devices to contribute capacity to a shared volume group.

You can then create logical volumes from that shared capacity.

### 🖆 Why Use LVM?

Traditional partitions have fixed boundaries. Expanding or reorganizing them can require partition-table changes and additional filesystem operations.

LVM provides more flexible storage management.

Common benefits include:

* Combine multiple disks into one storage pool.
* Create multiple logical volumes from a shared pool.
* Extend logical volumes when more storage is required.
* Move physical data between storage devices.
* Create snapshots for supported backup and recovery workflows.
* Use thin provisioning to allocate storage more flexibly.
* Manage storage independently from the physical disk layout.

### 🖆 LVM Use Cases

| Use case | Description |
|---|---|
| Server storage | Allocate storage for applications, databases, and logs |
| Storage expansion | Add another disk to an existing volume group |
| Flexible allocation | Resize logical volumes as requirements change |
| Snapshots | Capture a point-in-time logical volume state |
| Virtualization | Manage storage pools for virtual machines |
| Data migration | Move allocated extents between physical volumes |

### 🖆 LVM Limitations and Tradeoffs

LVM adds flexibility, but also introduces another storage-management layer.

Consider these tradeoffs:

* More configuration and administration than ordinary partitions.
* Additional complexity during boot and recovery.
* LVM metadata must be protected.
* Storage operations require careful planning.
* LVM does not automatically provide redundancy or replace RAID.
* A logical volume can become unavailable if its required physical storage is unavailable.

# 🗁 LVM Architecture

LVM uses three fundamental storage objects:

* Physical Volume (PV)
* Volume Group (VG)
* Logical Volume (LV)

### 🖆 Physical Volume (PV)

A Physical Volume is a block device prepared for use by LVM.

A PV can be:

* An entire physical disk.
* A disk partition.
* A suitable virtual block device.

Examples:

```text
/dev/sdb
/dev/sdc
/dev/sdb1
/dev/nvme1n1p1
```

An LVM physical volume contains metadata that identifies it as an LVM-managed device.

Create a PV using:

```bash
sudo pvcreate /dev/sdb
```

Inspect physical volumes:

```bash
sudo pvs
```

Detailed information:

```bash
sudo pvdisplay
```

### 🖆 Volume Group (VG)

A Volume Group combines one or more physical volumes into a storage pool.

Logical volumes are allocated from the available capacity of this pool.

Example:

```text
/dev/sdb ──┐
           ├── Volume Group: vg_data
/dev/sdc ──┘
```

Create a volume group:

```bash
sudo vgcreate vg_data /dev/sdb /dev/sdc
```

Inspect volume groups:

```bash
sudo vgs
```

Detailed information:

```bash
sudo vgdisplay
```

### 🖆 Logical Volume (LV)

A Logical Volume is a virtual block device created from a volume group's available capacity.

It behaves like a block device and can contain a filesystem.

Example:

```text
Volume Group: vg_data
    |
    ├── Logical Volume: lv_documents
    ├── Logical Volume: lv_backups
    └── Logical Volume: lv_database
```

Create a logical volume:

```bash
sudo lvcreate -L 20G -n lv_documents vg_data
```

Inspect logical volumes:

```bash
sudo lvs
```

Detailed information:

```bash
sudo lvdisplay
```

### 🖆 LVM Storage Hierarchy

```text
Physical Storage
    |
    +-- /dev/sdb
    |      |
    |      +-- Physical Volume
    |
    +-- /dev/sdc
           |
           +-- Physical Volume
                  |
                  v
             Volume Group
                vg_data
                  |
          +-------+-------+
          |       |       |
          v       v       v
        LV 1    LV 2    LV 3
          |       |       |
          v       v       v
      Filesystem Filesystem Filesystem
          |       |       |
          v       v       v
       /data   /backup  /database
```

# 🗁 LVM Components and Terminology

### 🖆 Physical Extents (PE)

LVM divides physical volume capacity into fixed-size allocation units called **Physical Extents**.

A Physical Extent is the smallest unit of storage that LVM allocates from a physical volume.

For example, if the extent size is 4 MiB:

```text
1 Physical Extent = 4 MiB

100 Physical Extents = 400 MiB
```

### 🖆 Logical Extents (LE)

A Logical Volume is also divided into allocation units called **Logical Extents**.

Each Logical Extent maps to a Physical Extent or, depending on the LVM layout, to an allocated extent arrangement.

In a standard linear logical volume:

```text
Logical Extent 1  -> Physical Extent 1
Logical Extent 2  -> Physical Extent 2
Logical Extent 3  -> Physical Extent 3
```

The physical extents may be located on different physical volumes within the same volume group.

### 🖆 Extent Size

The extent size determines the allocation granularity of a volume group.

Inspect it using:

```bash
sudo vgdisplay vg_data
```

Look for:

```text
PE Size
```

You can specify an extent size when creating a volume group:

```bash
sudo vgcreate -s 4M vg_data /dev/sdb
```

Choose the extent size carefully when designing a new volume group. Changing the extent size of an existing volume group is not a routine resizing operation.

### 🖆 Device Mapper

LVM uses the Linux Device Mapper subsystem to create logical block devices.

Logical volumes commonly appear through two paths:

```text
/dev/vg_data/lv_documents
```

And:

```text
/dev/mapper/vg_data-lv_documents
```

These paths normally refer to the same logical volume device.

Inspect device mapper information:

```bash
ls -l /dev/mapper/
```

Display block-device relationships:

```bash
lsblk
```

### 🖆 LVM Metadata

LVM stores metadata describing:

* Physical volumes.
* Volume groups.
* Logical volumes.
* Extent allocation.
* Snapshot and thin-pool information.

Metadata is essential for reconstructing the LVM storage layout.

Important metadata locations include:

```text
/etc/lvm/backup/
/etc/lvm/archive/
```

LVM also maintains metadata on physical volumes.

# 🗁 Installing LVM Tools

The primary LVM administration tools are provided by the `lvm2` package.

### 🖆 Ubuntu and Debian

Update package information:

```bash
sudo apt update
```

Install LVM:

```bash
sudo apt install lvm2
```

Check the installed version:

```bash
lvm version
```

### 🖆 Fedora

```bash
sudo dnf install lvm2
```

### 🖆 Arch Linux

```bash
sudo pacman -S lvm2
```

### 🖆 Verify LVM Commands

Check command availability:

```bash
command -v pvcreate
command -v vgcreate
command -v lvcreate
command -v pvs
command -v vgs
command -v lvs
```

# 🗁 Inspecting LVM Storage

Before modifying LVM storage, inspect the existing devices and their relationships.

### 🖆 List Block Devices

```bash
lsblk
```

Show filesystem information:

```bash
lsblk -f
```

Display device types and sizes:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### 🖆 Inspect Physical Volumes

```bash
sudo pvs
```

Show additional details:

```bash
sudo pvs -o pv_name,pv_size,pv_free,vg_name
```

Detailed physical volume information:

```bash
sudo pvdisplay
```

### 🖆 Inspect Volume Groups

```bash
sudo vgs
```

Show capacity and free space:

```bash
sudo vgs -o vg_name,vg_size,vg_free
```

Detailed information:

```bash
sudo vgdisplay
```

### 🖆 Inspect Logical Volumes

```bash
sudo lvs
```

Show logical volume sizes and volume groups:

```bash
sudo lvs -o lv_name,vg_name,lv_size,lv_attr
```

Detailed information:

```bash
sudo lvdisplay
```

### 🖆 Display LVM Relationships

```bash
sudo lvs -a -o +devices
```

This command displays logical volumes and their underlying devices.

Use it when investigating where logical volume extents are allocated.

# 🗁 Creating an LVM Storage Environment

This practical exercise creates an isolated LVM environment using loopback-backed virtual disks.

Use disposable lab files. Do not select your operating system disk, an existing data disk, or a device containing important information.

The following commands create two 2 GiB virtual disk files under `/tmp`.

### 🖆 Create Virtual Disk Files

```bash
sudo truncate -s 2G /tmp/lvm-disk1.img
sudo truncate -s 2G /tmp/lvm-disk2.img
```

Associate the files with loop devices:

```bash
sudo losetup --find --show /tmp/lvm-disk1.img
sudo losetup --find --show /tmp/lvm-disk2.img
```

The commands return loop device names, for example:

```text
/dev/loop0
/dev/loop1
```

Use the actual device names returned by your system in the following commands.

### 🖆 Inspect Loop Devices

```bash
sudo losetup -a
```

Display the devices:

```bash
lsblk
```

### 🖆 Prepare Physical Volumes

Initialize both loop devices as LVM physical volumes:

```bash
sudo pvcreate /dev/loop0 /dev/loop1
```

Verify:

```bash
sudo pvs
```

### 🖆 Create a Volume Group

Combine both physical volumes:

```bash
sudo vgcreate vg_lab /dev/loop0 /dev/loop1
```

Inspect:

```bash
sudo vgs
```

The volume group now provides a shared storage pool.

### 🖆 Create a Logical Volume

Create a 1 GiB logical volume:

```bash
sudo lvcreate -L 1G -n lv_data vg_lab
```

Verify:

```bash
sudo lvs
```

Inspect the resulting block device:

```bash
lsblk
```

### 🖆 Create a Filesystem

Format the logical volume with an ext4 filesystem:

```bash
sudo mkfs.ext4 /dev/vg_lab/lv_data
```

Inspect its filesystem information:

```bash
sudo blkid /dev/vg_lab/lv_data
```

### 🖆 Mount the Logical Volume

Create a mount point:

```bash
sudo mkdir -p /mnt/lvm-data
```

Mount the filesystem:

```bash
sudo mount /dev/vg_lab/lv_data /mnt/lvm-data
```

Verify:

```bash
findmnt /mnt/lvm-data
```

Check available space:

```bash
df -h /mnt/lvm-data
```

### 🖆 Test File Storage

Create a test file:

```bash
echo "LVM storage test" | sudo tee /mnt/lvm-data/test.txt
```

Read it:

```bash
cat /mnt/lvm-data/test.txt
```

Inspect the mounted filesystem:

```bash
ls -lah /mnt/lvm-data
```

# 🗁 Extending LVM Storage

One of LVM's major advantages is the ability to increase storage capacity by adding physical storage and extending logical volumes.

There are two separate operations:

* Extend the logical volume.
* Grow the filesystem.

Increasing the logical volume does not automatically guarantee that the filesystem will use the additional capacity.

### 🖆 Add a Physical Volume to an Existing Volume Group

Initialize another available block device:

```bash
sudo pvcreate /dev/sdd
```

Add it to the existing volume group:

```bash
sudo vgextend vg_data /dev/sdd
```

Verify:

```bash
sudo pvs
sudo vgs
```

The volume group now includes the capacity of the additional physical volume.

### 🖆 Extend a Logical Volume

Extend a logical volume by 10 GiB:

```bash
sudo lvextend -L +10G /dev/vg_data/lv_documents
```

Alternatively, use a percentage of the remaining free space:

```bash
sudo lvextend -l +100%FREE /dev/vg_data/lv_documents
```

The `-L` option specifies a size.

The `-l` option specifies a number of logical extents or an extent-based percentage.

Inspect the new logical volume size:

```bash
sudo lvs
```

### 🖆 Extend an ext4 Filesystem

If the logical volume contains ext4, grow the filesystem:

```bash
sudo resize2fs /dev/vg_data/lv_documents
```

For a mounted ext4 filesystem, online growth is supported.

Verify:

```bash
df -h
```

### 🖆 Extend an XFS Filesystem

XFS supports online filesystem growth.

First, identify the mount point:

```bash
findmnt
```

Grow the filesystem using its mount point:

```bash
sudo xfs_growfs /data
```

Replace `/data` with the actual mount point.

XFS must be mounted when using `xfs_growfs`.

### 🖆 Extend the Logical Volume and Filesystem Together

The `-r` option requests filesystem resizing after extending the logical volume:

```bash
sudo lvextend -r -L +10G /dev/vg_data/lv_documents
```

This is convenient because LVM attempts to resize the supported filesystem as part of the operation.

Verify both layers:

```bash
sudo lvs
df -h
```

For critical systems, inspect the command output and verify that the filesystem resize completed successfully.

# 🗁 Reducing LVM Storage

Reducing a logical volume is more complicated than extending one.

The filesystem must first be reduced so that its data fits within the smaller logical volume.

**Never reduce a logical volume before ensuring that its filesystem has been safely reduced.** Doing so can destroy data.

### 🖆 Shrinking an ext4 Logical Volume

For an ext4 filesystem, the general procedure is:

1. Back up important data.
2. Unmount the filesystem.
3. Check the filesystem.
4. Shrink the filesystem.
5. Reduce the logical volume.
6. Check the filesystem again.
7. Mount and verify the result.

Example:

```bash
sudo umount /mnt/lvm-data
```

Check the filesystem:

```bash
sudo e2fsck -f /dev/vg_data/lv_documents
```

Shrink the filesystem to 8 GiB:

```bash
sudo resize2fs /dev/vg_data/lv_documents 8G
```

Only after the filesystem has been successfully reduced, reduce the logical volume:

```bash
sudo lvreduce -L 8G /dev/vg_data/lv_documents
```

Check the filesystem again:

```bash
sudo e2fsck -f /dev/vg_data/lv_documents
```

Mount and verify:

```bash
sudo mount /dev/vg_data/lv_documents /mnt/lvm-data
df -h /mnt/lvm-data
```

The example assumes the filesystem's actual data and metadata can fit within the target size. Filesystem resizing tools enforce their own minimum-size constraints.

### 🖆 XFS Shrinking Limitation

XFS does not support shrinking an existing filesystem.

You cannot safely use `lvreduce` to shrink an LV containing XFS while preserving that filesystem.

A common migration approach is:

1. Create a smaller logical volume.
2. Format it with a filesystem.
3. Copy the data.
4. Verify the copied data.
5. Update the mount configuration.
6. Remove the old volume only after successful migration.

# 🗁 LVM Snapshots

An LVM snapshot records a point-in-time view of a logical volume.

Snapshots can be useful for backup workflows, testing, and temporarily preserving a consistent state while making changes.

A snapshot is not automatically a complete backup.

### 🖆 Create an LVM Snapshot

Create a snapshot of a logical volume:

```bash
sudo lvcreate -L 2G -s -n lv_documents_snapshot /dev/vg_data/lv_documents
```

Options:

* `-L 2G`: Allocate 2 GiB for snapshot copy-on-write storage.
* `-s`: Create a snapshot.
* `-n`: Specify the snapshot name.

Inspect snapshots:

```bash
sudo lvs
```

### 🖆 How Classic LVM Snapshots Work

A classic LVM snapshot uses copy-on-write behavior.

When data in the original logical volume changes, the original data blocks that existed at snapshot creation time are preserved in the snapshot's storage area.

This allows the snapshot to retain its point-in-time view.

If the snapshot's allocated storage becomes full, the snapshot can become invalid.

Monitor snapshot usage:

```bash
sudo lvs -o lv_name,origin,lv_size,data_percent
```

### 🖆 Mount a Snapshot

For a filesystem that supports the required snapshot access pattern, activate and mount the snapshot using an appropriate read-only workflow.

For an ext4 example:

```bash
sudo mkdir -p /mnt/lvm-snapshot
sudo mount -o ro /dev/vg_data/lv_documents_snapshot /mnt/lvm-snapshot
```

Inspect the snapshot:

```bash
findmnt /mnt/lvm-snapshot
```

The snapshot should be treated as a separate point-in-time view, not as an independent backup copy.

### 🖆 Remove an LVM Snapshot

Unmount it first if mounted:

```bash
sudo umount /mnt/lvm-snapshot
```

Remove the snapshot:

```bash
sudo lvremove /dev/vg_data/lv_documents_snapshot
```

Confirm the correct snapshot before approving the removal.

# 🗁 LVM Thin Provisioning

Thin provisioning allows logical volumes to be created with a virtual size larger than the physical storage currently allocated to their data.

Instead of reserving all the requested space immediately, LVM allocates physical data blocks as they are written.

### 🖆 Thin Pool

A thin pool is a special logical volume that manages:

* Data storage.
* Metadata describing block allocation.
* Space allocation for thin logical volumes.

Conceptual structure:

```text
Volume Group: vg_data
    |
    +-- Thin Pool: thin_pool
           |
           +-- Data Area
           |
           +-- Metadata Area
                  |
                  +-- Thin LV: lv_vm01
                  |
                  +-- Thin LV: lv_vm02
                  |
                  +-- Thin LV: lv_vm03
```

### 🖆 Create a Thin Pool

Create a thin pool with 20 GiB of data capacity:

```bash
sudo lvcreate --type thin-pool \
  -L 20G \
  -n thin_pool \
  vg_data
```

Inspect it:

```bash
sudo lvs -a
```

### 🖆 Create a Thin Logical Volume

Create a thin logical volume with a virtual size of 50 GiB:

```bash
sudo lvcreate --type thin \
  -V 50G \
  -T vg_data/thin_pool \
  -n lv_vm01
```

The logical volume has a virtual size of 50 GiB, while the thin pool initially reserves less physical data capacity for its contents.

### 🖆 Monitor Thin Pool Usage

```bash
sudo lvs -a -o lv_name,lv_size,data_percent,metadata_percent
```

Monitor both data and metadata utilization.

If a thin pool runs out of data or metadata capacity, writes to thin volumes can fail.

Thin provisioning therefore requires active capacity monitoring and a plan for extending the pool.

### 🖆 Thin Provisioning Considerations

* Virtual capacity can exceed currently allocated physical capacity.
* Multiple thin volumes share the same pool.
* Pool exhaustion can affect multiple logical volumes.
* Metadata capacity is important as well as data capacity.
* Thin provisioning does not create additional physical storage.
* Snapshots of thin volumes have different allocation behavior from classic snapshots.

# 🗁 Moving Data Between Physical Volumes

LVM can move allocated physical extents from one physical volume to another within the same volume group.

The `pvmove` command is useful when replacing a disk or removing a physical volume from a volume group.

### 🖆 Inspect Physical Volume Allocation

```bash
sudo pvs
```

Display which devices hold logical volume extents:

```bash
sudo lvs -a -o +devices
```

### 🖆 Move Allocated Extents

Move allocated extents from `/dev/sdb` to `/dev/sdc`:

```bash
sudo pvmove /dev/sdb /dev/sdc
```

The destination must have enough free capacity for the extents being moved.

Monitor the physical volumes:

```bash
sudo pvs
```

### 🖆 Remove a Physical Volume from a Volume Group

After successfully moving all allocated extents away from the source physical volume:

```bash
sudo vgreduce vg_data /dev/sdb
```

Verify:

```bash
sudo pvs
sudo vgs
```

Only remove or repurpose the old physical device after confirming that it no longer contains required LVM data.

# 🗁 Activating and Deactivating LVM

LVM logical volumes may need to be activated before they can be used.

### 🖆 Scan for LVM Devices

```bash
sudo pvscan
```

Scan for volume groups:

```bash
sudo vgscan
```

Scan for logical volumes:

```bash
sudo lvscan
```

### 🖆 Activate a Volume Group

Activate all logical volumes in a volume group:

```bash
sudo vgchange -ay vg_data
```

Activate all available volume groups:

```bash
sudo vgchange -ay
```

### 🖆 Deactivate a Volume Group

First, ensure that filesystems are unmounted and that no dependent applications are using the volumes.

Then deactivate the volume group:

```bash
sudo vgchange -an vg_data
```

### 🖆 Activate a Logical Volume

```bash
sudo lvchange -ay /dev/vg_data/lv_documents
```

Deactivate a logical volume:

```bash
sudo lvchange -an /dev/vg_data/lv_documents
```

Do not deactivate an active volume that is still required by a mounted filesystem or running application.

# 🗁 Persistent Mounting of LVM Logical Volumes

A logical volume can be mounted automatically during system startup.

The most reliable approach is to identify the filesystem using its UUID and configure `/etc/fstab`.

### 🖆 Find the Filesystem UUID

```bash
sudo blkid /dev/vg_data/lv_documents
```

Example output:

```text
/dev/mapper/vg_data-lv_documents:
UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
TYPE="ext4"
```

### 🖆 Create a Mount Point

```bash
sudo mkdir -p /data/documents
```

### 🖆 Configure `/etc/fstab`

Add an entry using the actual filesystem UUID:

```fstab
UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /data/documents ext4 defaults 0 2
```

Replace the example UUID with the real value.

### 🖆 Validate the Configuration

Check the configuration:

```bash
sudo findmnt --verify
```

Test mounting:

```bash
sudo mount -a
```

Verify:

```bash
findmnt /data/documents
```

Ensure that the relevant LVM volumes are available during boot before relying on the mount configuration.

# 🗁 Removing LVM Storage

Removing LVM objects is destructive. Always identify the correct device and logical volume before executing removal commands.

Back up important data and confirm that no mounted filesystem, application, or other dependency still uses the volume.

The normal removal order is:

```text
Filesystem
    |
    v
Logical Volume
    |
    v
Volume Group
    |
    v
Physical Volume
```

### 🖆 Remove a Logical Volume

Unmount its filesystem:

```bash
sudo umount /mnt/lvm-data
```

Remove the logical volume:

```bash
sudo lvremove /dev/vg_lab/lv_data
```

Verify:

```bash
sudo lvs
```

### 🖆 Remove a Volume Group

A volume group can only be removed after its logical volumes have been removed or otherwise safely dealt with.

Remove the volume group:

```bash
sudo vgremove vg_lab
```

Verify:

```bash
sudo vgs
```

### 🖆 Remove Physical Volume Metadata

After the volume group no longer uses the physical volume:

```bash
sudo pvremove /dev/loop0
sudo pvremove /dev/loop1
```

Verify:

```bash
sudo pvs
```

### 🖆 Detach Loop Devices

Detach the loop devices:

```bash
sudo losetup -d /dev/loop0
sudo losetup -d /dev/loop1
```

Remove the lab files:

```bash
sudo rm /tmp/lvm-disk1.img
sudo rm /tmp/lvm-disk2.img
```

Confirm that the loop devices correspond to your lab files before detaching them.

# 🗁 LVM Metadata Backup and Recovery

LVM metadata describes the relationship between physical volumes, volume groups, and logical volumes.

Losing or corrupting this metadata can make storage difficult to recover.

### 🖆 Automatic Metadata Backups

LVM commonly maintains metadata backups in:

```text
/etc/lvm/backup/
/etc/lvm/archive/
```

Inspect the backup directory:

```bash
sudo ls -lah /etc/lvm/backup/
```

Inspect archived metadata:

```bash
sudo ls -lah /etc/lvm/archive/
```

These files are useful for recovering LVM configuration, but they do not contain a backup of the actual filesystem data.

### 🖆 Create a Manual Metadata Backup

Back up a volume group's metadata:

```bash
sudo vgcfgbackup vg_data
```

The command writes a metadata backup using the configured LVM backup location.

### 🖆 Restore LVM Metadata

The `vgcfgrestore` command can restore volume group metadata from a backup.

Example:

```bash
sudo vgcfgrestore -f /path/to/metadata-backup vg_data
```

Metadata restoration must be performed with great care.

The backup must match the actual physical volumes and intended storage layout. Restoring outdated metadata can make valid data inaccessible or overwrite current allocation information.

Before recovery:

1. Identify the affected physical volumes.
2. Preserve the current state where possible.
3. Locate a suitable metadata backup.
4. Verify the backup's device and volume group information.
5. Understand the expected physical extent layout.
6. Restore only when the recovery plan is clear.

Never treat `vgcfgrestore` as a general-purpose filesystem recovery command.

# 🗁 LVM Troubleshooting

### 🖆 Physical Volume Not Detected

Inspect block devices:

```bash
lsblk
```

Scan for physical volumes:

```bash
sudo pvscan
```

Scan for volume groups:

```bash
sudo vgscan
```

Inspect available PVs:

```bash
sudo pvs
```

Check whether the physical device is connected and visible to the operating system.

### 🖆 Volume Group Is Not Active

Inspect volume groups:

```bash
sudo vgs
```

Activate the required group:

```bash
sudo vgchange -ay vg_data
```

Inspect logical volumes:

```bash
sudo lvs
```

### 🖆 Logical Volume Is Not Available

Check logical volume status:

```bash
sudo lvscan
```

Activate the logical volume:

```bash
sudo lvchange -ay /dev/vg_data/lv_documents
```

Verify:

```bash
ls -l /dev/vg_data/
```

### 🖆 Volume Group Has No Free Space

Inspect available capacity:

```bash
sudo vgs
```

Check physical volume capacity:

```bash
sudo pvs
```

Possible solutions include:

* Add another physical volume.
* Extend the volume group.
* Reorganize existing logical volumes.
* Remove unused logical volumes after verifying their contents.
* Move allocated extents to other physical volumes when necessary.

To add another physical volume:

```bash
sudo pvcreate /dev/sdd
sudo vgextend vg_data /dev/sdd
```

### 🖆 Logical Volume Is Full

Inspect logical volume sizes:

```bash
sudo lvs
```

Check filesystem usage:

```bash
df -h
```

If the volume group has available space, extend the logical volume and filesystem:

```bash
sudo lvextend -r -L +5G /dev/vg_data/lv_documents
```

### 🖆 Filesystem Does Not Show the New Capacity

Inspect the logical volume:

```bash
sudo lvs
```

Check the filesystem:

```bash
df -h
```

If the logical volume is larger than the filesystem, grow the filesystem using the correct filesystem-specific command.

For ext4:

```bash
sudo resize2fs /dev/vg_data/lv_documents
```

For XFS:

```bash
sudo xfs_growfs /data
```

### 🖆 Snapshot Is Full

Inspect snapshot usage:

```bash
sudo lvs -o lv_name,origin,lv_size,data_percent
```

If a classic snapshot is full, it may become invalid.

Review the snapshot's purpose and available volume group capacity. Depending on the situation, extend the snapshot or recreate it with sufficient capacity.

Do not assume a full snapshot still provides a valid point-in-time view.

### 🖆 Thin Pool Is Running Out of Space

Inspect thin pool utilization:

```bash
sudo lvs -a -o lv_name,lv_size,data_percent,metadata_percent
```

If the pool is running low, plan to extend its data or metadata capacity as appropriate.

For example, extending a thin pool's data capacity:

```bash
sudo lvextend -L +10G vg_data/thin_pool
```

The volume group must have sufficient free capacity. Monitor metadata separately because extending only the data area does not solve metadata exhaustion.

# 🗁 LVM Best Practices

### 🖆 Plan Storage Before Creating Volumes

Determine:

* Expected storage requirements.
* Number and size of physical devices.
* Volume group layout.
* Logical volume allocation.
* Filesystem selection.
* Snapshot requirements.
* Backup and recovery procedures.

### 🖆 Use Descriptive Names

Prefer names that communicate the purpose of each storage object.

Example:

```text
vg_server
vg_database
vg_virtual_machines

lv_application
lv_database
lv_backups
lv_logs
```

### 🖆 Monitor Free Capacity

Regularly inspect:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Monitor both physical capacity and thin-pool or snapshot utilization where applicable.

### 🖆 Back Up Important Data

LVM snapshots are not a replacement for independent backups.

Maintain backups on separate storage or an appropriate remote backup system.

### 🖆 Protect LVM Metadata

Preserve:

```text
/etc/lvm/backup/
/etc/lvm/archive/
```

Include these metadata files in your system configuration backup strategy.

### 🖆 Understand Filesystem Resizing Rules

Remember:

* ext4 supports online growth and offline shrinking.
* XFS supports online growth but cannot shrink.
* LVM logical volume resizing and filesystem resizing are separate operations unless a tool successfully performs both.

### 🖆 Do Not Confuse LVM with RAID

LVM provides logical storage management.

RAID provides storage redundancy and/or performance characteristics depending on its configuration.

They solve different problems and can be used together, but LVM alone does not guarantee disk-failure protection.

# 🗁 Practical Exercises

### 🖆 Exercise: Create an LVM Storage Pool

Using two disposable virtual disks:

1. Create two loopback-backed disk files.
2. Attach them to loop devices.
3. Initialize both as physical volumes.
4. Create a volume group.
5. Create a logical volume.
6. Format it with ext4.
7. Mount it.
8. Create a test file.
9. Verify the filesystem and storage layout.

### 🖆 Exercise: Extend a Logical Volume

1. Inspect the current volume group capacity.
2. Add another disposable physical volume.
3. Extend the volume group.
4. Increase the logical volume size.
5. Grow the filesystem.
6. Verify the new available capacity.

### 🖆 Exercise: Create and Inspect a Snapshot

1. Create a logical volume containing test data.
2. Create a classic LVM snapshot.
3. Modify files on the original volume.
4. Mount the snapshot read-only.
5. Compare the original and snapshot contents.
6. Remove the snapshot after testing.

### 🖆 Exercise: Practice Storage Recovery

In a disposable lab:

1. Create a volume group and logical volume.
2. Create a metadata backup using `vgcfgbackup`.
3. Inspect the generated backup.
4. Identify the physical volumes and logical volumes described in it.
5. Document a recovery procedure without deliberately corrupting production metadata.

# 🗁 Knowledge Check

### 🖆 Questions

1. What does LVM stand for?
2. What is a Physical Volume?
3. What is a Volume Group?
4. What is a Logical Volume?
5. What is the relationship between Physical Extents and Logical Extents?
6. What is the purpose of the Linux Device Mapper?
7. Which command creates a physical volume?
8. Which command creates a volume group?
9. Which command creates a logical volume?
10. How can you inspect available volume group capacity?
11. What is the difference between `lvextend` and `resize2fs`?
12. How can you extend an ext4 logical volume and filesystem together?
13. Why must a filesystem be reduced before its logical volume?
14. Can an XFS filesystem be shrunk?
15. What is the purpose of an LVM snapshot?
16. What happens when a classic snapshot's copy-on-write storage becomes full?
17. What is thin provisioning?
18. What is the purpose of `pvmove`?
19. Where does LVM store metadata backup files?
20. Does LVM automatically provide RAID-style redundancy?

### 🖆 Answers

1. Logical Volume Manager.
2. A block device initialized for LVM management.
3. A storage pool combining one or more physical volumes.
4. A virtual block device allocated from a volume group.
5. Physical extents represent allocation units on PVs; logical extents represent allocation units within LVs.
6. It provides the kernel infrastructure used to create mapped block devices, including LVM logical volumes.
7. `pvcreate`.
8. `vgcreate`.
9. `lvcreate`.
10. `vgs` or `vgdisplay`.
11. `lvextend` increases the logical volume; `resize2fs` grows an ext4 filesystem.
12. Use `lvextend -r`.
13. To prevent filesystem data from extending beyond the smaller logical volume.
14. No.
15. To preserve a point-in-time view of a logical volume.
16. The classic snapshot can become invalid.
17. Allocating physical storage as data is written rather than reserving all virtual capacity immediately.
18. It moves allocated physical extents between physical volumes.
19. Commonly under `/etc/lvm/backup/` and `/etc/lvm/archive/`.
20. No. LVM and RAID have different purposes.

# 🗁 Key Takeaways

* LVM provides flexible logical storage management in Linux.
* A Physical Volume is the foundation of LVM storage.
* A Volume Group combines physical volumes into a shared storage pool.
* A Logical Volume provides a virtual block device for filesystems and applications.
* Physical and logical extents are the fundamental allocation units.
* Logical volumes can be extended when sufficient volume group capacity is available.
* Filesystem growth is a separate operation unless successfully performed through `lvextend -r`.
* ext4 supports shrinking when the correct offline procedure is followed; XFS does not support shrinking.
* Snapshots and thin provisioning provide additional storage-management capabilities.
* `pvmove` can help migrate allocated extents between physical volumes.
* LVM metadata backups are important for recovery.
* LVM does not replace independent backups or RAID redundancy.

# 🗁 Further Reading

* [LVM Administrator's Guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
* [Linux Manual: pvcreate](https://man7.org/linux/man-pages/man8/pvcreate.8.html)
* [Linux Manual: vgcreate](https://man7.org/linux/man-pages/man8/vgcreate.8.html)
* [Linux Manual: lvcreate](https://man7.org/linux/man-pages/man8/lvcreate.8.html)
* [Linux Manual: lvextend](https://man7.org/linux/man-pages/man8/lvextend.8.html)
* [Linux Manual: pvmove](https://man7.org/linux/man-pages/man8/pvmove.8.html)
