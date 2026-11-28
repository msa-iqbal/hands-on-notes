# Linux Disk Management — Understanding and Managing Disks

Disk management is the process of identifying, inspecting, configuring, and maintaining storage devices connected to a Linux system.

Linux supports different types of storage devices, including:

* SATA hard disk drives (HDDs).
* SATA solid-state drives (SSDs).
* NVMe solid-state drives.
* USB flash drives.
* External hard drives.
* Virtual disks.
* Network-attached storage devices.

Disk management is an essential Linux administration skill. It helps administrators understand storage hardware, identify available capacity, prepare disks for partitions and filesystems, and troubleshoot storage problems.

# 🗁 Understand Linux Storage Devices

Linux represents storage devices as special device files under:

```text
/dev/
```

Common disk device names include:

| Device name | Description |
|---|---|
| `/dev/sda` | First SATA or SCSI-style disk |
| `/dev/sdb` | Second SATA or SCSI-style disk |
| `/dev/nvme0n1` | First NVMe namespace |
| `/dev/nvme1n1` | Second NVMe namespace |
| `/dev/vda` | First VirtIO block device |
| `/dev/vdb` | Second VirtIO block device |
| `/dev/mmcblk0` | First MMC or SD storage device |

Device names depend on the storage controller, driver, and hardware configuration.

A disk can contain multiple partitions.

For example:

```text
/dev/sda
├── /dev/sda1
├── /dev/sda2
└── /dev/sda3
```

For NVMe devices:

```text
/dev/nvme0n1
├── /dev/nvme0n1p1
├── /dev/nvme0n1p2
└── /dev/nvme0n1p3
```

The `p` separates the namespace name from the partition number.

# 🗁 Understand HDD, SSD, and NVMe

Different storage technologies provide different performance and hardware characteristics.

<text color="secondary" size="sm">Storage technology comparison</text>

| Technology | Characteristics |
|---|---|
| HDD | Mechanical platters, magnetic storage, relatively low cost per capacity |
| SATA SSD | Flash storage, faster access than HDDs, SATA interface |
| NVMe SSD | Flash storage using NVMe over PCIe, generally high throughput and low latency |
| USB flash drive | Portable flash-based storage |
| eMMC | Embedded flash storage commonly used in compact devices |

**Hard Disk Drive (HDD)**

An HDD stores data on rotating magnetic platters.

Advantages:

* Relatively inexpensive per gigabyte.
* Available in large capacities.
* Suitable for bulk storage and archival workloads.

Disadvantages:

* Mechanical components.
* Slower random access than SSDs.
* Sensitive to physical shock and vibration.

**Solid-State Drive (SSD)**

An SSD stores data in flash memory without moving mechanical components.

Advantages:

* Faster random access.
* Lower latency than HDDs.
* No mechanical platters.
* Generally better resistance to physical shock.

**NVMe SSD**

NVMe is a storage protocol designed for non-volatile memory devices, commonly connected through PCI Express.

Advantages:

* High throughput.
* Low latency.
* Efficient parallel command processing.
* Suitable for demanding workloads.

The actual performance of an SSD depends on its controller, NAND type, interface generation, thermal conditions, and workload.

# 🗁 List Available Disks

Use `lsblk` to display block devices.

```bash
lsblk
```

Example output:

```text
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0   500G  0 disk
├─sda1        8:1    0   512M  0 part /boot/efi
├─sda2        8:2    0     2G  0 part /boot
└─sda3        8:3    0 497.5G  0 part /
sdb           8:16   0     1T  0 disk
└─sdb1        8:17   0     1T  0 part /data
```

Important columns:

| Column | Meaning |
|---|---|
| `NAME` | Device name |
| `MAJ:MIN` | Major and minor device numbers |
| `RM` | Removable-device indicator |
| `SIZE` | Device or partition size |
| `RO` | Read-only indicator |
| `TYPE` | Device type |
| `MOUNTPOINTS` | Mounted filesystem locations |

Display additional filesystem information:

```bash
lsblk -f
```

Display filesystem labels and UUIDs:

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

Display a particular disk:

```bash
lsblk /dev/sda
```

`lsblk` is one of the most useful commands for understanding Linux storage layouts.

# 🗁 Understand Block Devices

A block device provides access to data in fixed-size blocks.

Examples include:

* Hard drives.
* SSDs.
* USB storage devices.
* Logical volumes.
* Loop devices.
* Virtual disks.

Display block devices:

```bash
lsblk
```

Display device information:

```bash
sudo blkid
```

Inspect a specific device:

```bash
sudo blkid /dev/sda1
```

Example:

```text
/dev/sda1: UUID="1234-ABCD" TYPE="vfat" PARTUUID="..."
```

Important properties:

| Property | Purpose |
|---|---|
| `UUID` | Filesystem identifier |
| `TYPE` | Filesystem type |
| `LABEL` | Filesystem label |
| `PARTUUID` | Partition identifier |

UUIDs are commonly used in `/etc/fstab` because device names can change between boots.

# 🗁 Display Disk Information with fdisk

The `fdisk` utility can inspect and manage partition tables.

Display partition information for all detected disks:

```bash
sudo fdisk -l
```

Inspect a particular disk:

```bash
sudo fdisk -l /dev/sda
```

Example output:

```text
Disk /dev/sda: 500 GiB
Disklabel type: gpt
Disk identifier: ...

Device       Start       End   Sectors   Size Type
/dev/sda1     2048   1050623   1048576   512M EFI System
/dev/sda2  1050624   5244927   4194304     2G Linux filesystem
```

This information helps identify:

* Total disk capacity.
* Partition table type.
* Partition boundaries.
* Partition sizes.
* Partition types.

Use `fdisk -l` for inspection. Interactive partition modification is covered in the partition-management topic.

# 🗁 Inspect Disk Hardware Information

Linux exposes hardware information through system utilities.

Display block-device information:

```bash
lsblk -o NAME,MODEL,SERIAL,SIZE,ROTA,TRAN
```

Display SCSI and SATA device details:

```bash
sudo lshw -class disk -class storage
```

Install `lshw` on Ubuntu if necessary:

```bash
sudo apt update
sudo apt install lshw
```

Display PCI storage controllers:

```bash
lspci | grep -i -E 'sata|nvme|storage'
```

Display USB storage devices:

```bash
lsusb
```

Inspect kernel messages related to storage:

```bash
sudo dmesg | grep -i -E 'ata|scsi|nvme|usb-storage'
```

These commands help identify storage hardware, controllers, and kernel detection problems.

# 🗁 Identify Disk Models and Serial Numbers

Disk model and serial information can help distinguish physical devices.

Display model names:

```bash
lsblk -d -o NAME,MODEL
```

Display model, serial, and capacity:

```bash
lsblk -d -o NAME,MODEL,SERIAL,SIZE
```

Inspect hardware information:

```bash
sudo smartctl -i /dev/sda
```

The `smartctl` command is provided by the `smartmontools` package.

Install it on Ubuntu:

```bash
sudo apt update
sudo apt install smartmontools
```

For NVMe devices, use:

```bash
sudo smartctl -i /dev/nvme0n1
```

Not every device exposes all hardware-identification fields.

# 🗁 Understand Disk Rotation and Transport

The `ROTA` field in `lsblk` indicates whether a device reports rotational behavior.

Display it:

```bash
lsblk -d -o NAME,ROTA,TRAN
```

Typical values:

| ROTA | Meaning |
|---|---|
| `1` | Rotational device |
| `0` | Non-rotational device |

The `TRAN` field may show the transport type, such as:

* `sata`
* `nvme`
* `usb`
* `sas`

Example:

```text
NAME      ROTA TRAN
sda          1 sata
sdb          0 sata
nvme0n1      0 nvme
```

This is useful for identifying the general storage technology, but the reported value does not reveal every performance characteristic.

# 🗁 Inspect Disk Capacity

Use `lsblk` to display disk sizes:

```bash
lsblk -o NAME,SIZE,TYPE
```

Display physical disks only:

```bash
lsblk -d -o NAME,SIZE,MODEL
```

Use `df` to inspect mounted filesystem capacity:

```bash
df -h
```

Use `df -T` to include filesystem types:

```bash
df -hT
```

Understand the difference:

* `lsblk` displays block devices and their storage relationships.
* `df` displays space usage on mounted filesystems.

An unpartitioned or unmounted disk may appear in `lsblk` but not in the ordinary `df -h` output.

# 🗁 Understand Disk Read-Only Status

Linux block devices can be marked read-only.

Display the read-only status:

```bash
lsblk -o NAME,RO,SIZE
```

Inspect a device:

```bash
sudo blockdev --getro /dev/sdb
```

A result of:

```text
1
```

means the device is read-only.

A result of:

```text
0
```

means the device is not marked read-only at the block-device level.

Set a device read-only:

```bash
sudo blockdev --setro /dev/sdb
```

Set it writable:

```bash
sudo blockdev --setrw /dev/sdb
```

These settings affect the kernel's block-device access mode and do not override hardware-level write protection or filesystem restrictions.

# 🗁 Understand Disk Mounting Status

A partition can exist without being mounted.

Display mount points:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

Display mounted filesystems:

```bash
findmnt
```

Display the root filesystem:

```bash
findmnt /
```

Inspect a particular mount point:

```bash
findmnt /data
```

Check whether a device is mounted:

```bash
findmnt --source /dev/sdb1
```

Mounting connects a filesystem to a directory in the Linux directory hierarchy.

Detailed mounting operations are covered in the dedicated mounting topic.

# 🗁 Inspect Disk I/O Statistics

Linux provides device-level I/O statistics through `/proc/diskstats`.

Display disk statistics:

```bash
cat /proc/diskstats
```

For a more readable overview, use `iostat`.

Install the required package:

```bash
sudo apt update
sudo apt install sysstat
```

Display disk I/O statistics:

```bash
iostat
```

Display extended device statistics:

```bash
iostat -x
```

Refresh statistics every second:

```bash
iostat -x 1
```

Important fields include:

| Field | Meaning |
|---|---|
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rkB/s` | Read throughput in kilobytes per second |
| `wkB/s` | Write throughput in kilobytes per second |
| `await` | Average I/O request wait time |
| `%util` | Time the device had I/O activity |

Interpretation depends on the storage device and workload. A high `%util` value alone does not prove that a modern SSD is saturated.

# 🗁 Monitor Disk Activity with iotop

The `iotop` utility displays processes responsible for disk I/O.

Install it:

```bash
sudo apt update
sudo apt install iotop
```

Run it:

```bash
sudo iotop
```

Display accumulated I/O:

```bash
sudo iotop -a
```

Display only processes performing I/O:

```bash
sudo iotop -o
```

This is useful when investigating which processes are generating heavy disk activity.

# 🗁 Understand SMART Disk Monitoring

SMART stands for Self-Monitoring, Analysis and Reporting Technology.

It provides health and diagnostic information exposed by supported storage devices.

Install SMART tools:

```bash
sudo apt update
sudo apt install smartmontools
```

Display SMART information:

```bash
sudo smartctl -a /dev/sda
```

Display the SMART health result:

```bash
sudo smartctl -H /dev/sda
```

Display device information:

```bash
sudo smartctl -i /dev/sda
```

Run a short self-test:

```bash
sudo smartctl -t short /dev/sda
```

Run an extended self-test:

```bash
sudo smartctl -t long /dev/sda
```

Inspect self-test results:

```bash
sudo smartctl -l selftest /dev/sda
```

Some devices require an appropriate device-type option or controller-specific access method.

A SMART health result is useful but does not guarantee that a disk will not fail. Not all failures are predicted by SMART.

# 🗁 Monitor NVMe Devices

NVMe devices provide their own management and health information.

Install NVMe utilities:

```bash
sudo apt update
sudo apt install nvme-cli
```

List NVMe devices:

```bash
sudo nvme list
```

Inspect NVMe controller information:

```bash
sudo nvme id-ctrl /dev/nvme0
```

Inspect NVMe namespace information:

```bash
sudo nvme id-ns /dev/nvme0n1
```

Display the NVMe SMART log:

```bash
sudo nvme smart-log /dev/nvme0
```

Display NVMe error information:

```bash
sudo nvme error-log /dev/nvme0
```

Important health indicators include:

* Critical warning.
* Temperature.
* Available spare capacity.
* Percentage used.
* Data units read.
* Data units written.
* Media and data integrity errors.
* Power-on hours.

NVMe health commands should target the appropriate controller or namespace as required by the utility.

# 🗁 Understand Disk Naming and Persistent Identification

Device names such as `/dev/sda` can change depending on hardware discovery order.

Linux provides persistent identifiers through:

```text
/dev/disk/
```

Important directories include:

```text
/dev/disk/by-id/
/dev/disk/by-uuid/
/dev/disk/by-label/
/dev/disk/by-partuuid/
```

List persistent device identifiers:

```bash
ls -l /dev/disk/by-id/
```

List filesystem UUID links:

```bash
ls -l /dev/disk/by-uuid/
```

List filesystem label links:

```bash
ls -l /dev/disk/by-label/
```

These identifiers are useful when configuring persistent mounts and storage automation.

For example:

```text
/dev/disk/by-uuid/1234-abcd
```

can identify a filesystem independently of its temporary device name.

# 🗁 Understand Disk Health Warning Signs

Storage problems can appear through several indicators.

| Symptom | Possible explanation |
|---|---|
| Increasing read errors | Media or communication problems |
| Frequent I/O errors | Device, controller, cable, or filesystem issues |
| SMART critical warning | Reported hardware health concern |
| NVMe media errors | Media or data integrity problems |
| High I/O wait | Processes waiting for storage operations |
| Unexpected device disappearance | Connection, power, controller, or hardware problem |
| Unusual HDD noises | Possible mechanical failure |
| Increasing bad sectors | Possible media degradation |

Inspect kernel messages:

```bash
sudo journalctl -k -p warning
```

Search for disk-related messages:

```bash
sudo journalctl -k | grep -i -E 'error|fail|ata|nvme|i/o'
```

Investigate hardware, kernel, and filesystem information together rather than relying on one health indicator.

# 🗁 Troubleshoot Disk Detection Problems

If a disk does not appear in `lsblk`, investigate the hardware and kernel.

List block devices:

```bash
lsblk
```

Inspect PCI storage controllers:

```bash
lspci | grep -i -E 'sata|nvme|storage'
```

Inspect USB devices:

```bash
lsusb
```

Inspect recent kernel messages:

```bash
sudo dmesg | tail -n 100
```

Inspect storage-related journal messages:

```bash
sudo journalctl -k | grep -i -E 'ata|scsi|nvme|usb'
```

Possible causes include:

* Loose or damaged storage cables.
* Insufficient power.
* Disabled storage controller.
* Missing or malfunctioning device drivers.
* Hardware failure.
* Unsupported device configuration.
* Virtual machine storage configuration problems.

For removable devices, reconnecting the device and checking kernel messages can help identify detection issues.

# 🗁 Understand Disk Management Safety

Disk management commands can affect entire storage devices.

Before performing storage operations:

1. Identify the correct disk.
2. Verify its model and capacity.
3. Inspect existing partitions.
4. Identify mounted filesystems.
5. Confirm whether the disk contains important data.
6. Back up important information.
7. Verify the target device before making changes.

Use:

```bash
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,MOUNTPOINTS
```

to inspect device identity and layout.

Never assume `/dev/sda` is always the same physical disk across boots or hardware changes.

# 🗁 Practical Exercises

**Exercise: Identify storage devices**

```bash
lsblk
```

List every detected disk and identify its partitions.

**Exercise: Inspect filesystem information**

```bash
lsblk -f
```

Record filesystem types, labels, UUIDs, and mount points.

**Exercise: Identify disk hardware**

```bash
lsblk -d -o NAME,MODEL,SERIAL,SIZE,ROTA,TRAN
```

Identify whether your storage devices are rotational or non-rotational.

**Exercise: Inspect partition tables**

```bash
sudo fdisk -l
```

Identify the partition table type and partition sizes for each disk.

**Exercise: Inspect disk capacity**

```bash
df -hT
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS
```

Compare the information displayed by both commands.

**Exercise: Inspect SMART information**

```bash
sudo smartctl -a /dev/sda
```

Identify the device model, health information, and available attributes.

**Exercise: Monitor disk activity**

```bash
iostat -x 1
```

Observe disk activity while opening applications or copying files.

**Exercise: Inspect NVMe health**

If an NVMe device is available:

```bash
sudo nvme list
sudo nvme smart-log /dev/nvme0
```

Identify its temperature, percentage used, and error indicators.

**Exercise: Find persistent device identifiers**

```bash
ls -l /dev/disk/by-id/
ls -l /dev/disk/by-uuid/
```

Compare persistent identifiers with ordinary device names.

# 🗁 Knowledge Check

1. What is a block device?
2. Where does Linux represent storage devices?
3. What is the difference between `/dev/sda` and `/dev/nvme0n1`?
4. What does `lsblk` display?
5. What is the purpose of `blkid`?
6. How can you inspect a disk's partition table?
7. What is the difference between an HDD and an SSD?
8. What is NVMe?
9. What does the `ROTA` field indicate?
10. What is the difference between `lsblk` and `df`?
11. What is SMART?
12. Which package provides the `smartctl` utility?
13. How can you inspect NVMe health information?
14. What does `iostat` monitor?
15. What is the purpose of `iotop`?
16. Why can `/dev/sda` change between boots?
17. What is the purpose of `/dev/disk/by-uuid/`?
18. What are common signs of disk failure?
19. How can you investigate storage detection problems?
20. Why should disk identity be verified before performing storage operations?

# 🗁 Key Takeaways

* Linux represents storage devices as block-device files under `/dev/`.
* HDDs, SATA SSDs, NVMe SSDs, USB drives, and virtual disks are common storage devices.
* `lsblk` displays disks, partitions, and mount points.
* `blkid` identifies filesystem types, labels, and UUIDs.
* `fdisk -l` displays partition-table information.
* `df` displays mounted filesystem capacity.
* `iostat` monitors storage I/O performance.
* `iotop` helps identify processes generating disk activity.
* SMART provides storage-device health information.
* `smartctl` is commonly used for SMART monitoring.
* `nvme-cli` provides NVMe-specific management tools.
* Persistent identifiers help avoid relying on changing device names.
* Kernel messages help diagnose storage detection and I/O problems.
* Always verify the target disk before performing destructive operations.
