# Linux Disk Not Detected

A disk-not-detected problem occurs when Linux cannot identify or access a storage device that should be available to the system. The missing device may be an internal HDD, SSD, NVMe drive, external USB drive, SATA disk, virtual disk, or storage device connected through a controller.

The cause may be physical, electrical, firmware-related, controller-related, driver-related, or associated with partition and filesystem configuration.

This guide explains how to identify missing disks, inspect hardware and kernel detection, troubleshoot storage controllers, and recover access without damaging existing data.

# 🗁 Common Symptoms

Typical symptoms include:

* A newly installed HDD or SSD does not appear in Linux.
* An internal SATA drive is missing from `lsblk`.
* An NVMe SSD does not appear under `/dev/nvme*`.
* An external USB drive does not appear in the file manager.
* A disk appears in BIOS/UEFI but not in Linux.
* A disk appears in `dmesg` but has no usable block device.
* A previously available disk disappears after reboot.
* A virtual machine cannot see an attached virtual disk.
* A disk appears intermittently or disconnects during operation.
* The system reports I/O errors or controller resets.

Common device-related messages include:

```text
No such device
/dev/sdb: No such file or directory
I/O error
device not ready
failed to read from device
Buffer I/O error
nvme controller is down
USB disconnect
```

# 🗁 Understand Linux Storage Device Names

Linux exposes detected storage devices through the device files under `/dev`.

Common device naming conventions include:

| Device type | Typical device name |
|---|---|
| SATA HDD or SSD | `/dev/sda` |
| Additional SATA disk | `/dev/sdb` |
| NVMe SSD | `/dev/nvme0n1` |
| NVMe partition | `/dev/nvme0n1p1` |
| USB storage | `/dev/sdb` or another `/dev/sdX` |
| Virtual disk | `/dev/vda` |
| SCSI disk | `/dev/sda` or another `/dev/sdX` |
| MMC storage | `/dev/mmcblk0` |
| MMC partition | `/dev/mmcblk0p1` |

Device names can change between boots or when hardware is added or removed. Do not assume that a disk is always `/dev/sda`.

Use persistent identifiers such as UUIDs and filesystem labels when configuring mounts.

# 🗁 Initial Hardware Detection

Start by listing all detected block devices:

```bash
lsblk
```

Display additional filesystem and mount information:

```bash
lsblk -f
```

Show device model, serial number, size, and transport:

```bash
lsblk -o NAME,PATH,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
```

Display partition tables:

```bash
sudo fdisk -l
```

Show block devices known to the kernel:

```bash
cat /proc/partitions
```

Check persistent device links:

```bash
ls -l /dev/disk/by-id/
ls -l /dev/disk/by-uuid/
```

If the disk does not appear in `lsblk`, continue investigating hardware detection and kernel messages before attempting partition or filesystem repairs.

# 🗁 Check BIOS and UEFI Detection

Before troubleshooting Linux drivers, determine whether the system firmware can detect the disk.

Enter the BIOS/UEFI setup using the manufacturer's designated startup key.

Check:

* SATA drive information.
* NVMe storage information.
* Storage controller configuration.
* SATA controller mode, such as AHCI or RAID.
* Intel VMD or other storage remapping settings, where applicable.
* PCIe device detection.
* Firmware storage diagnostics.

If the disk is missing from BIOS/UEFI, Linux usually cannot detect it either.

Possible causes include:

* Loose SATA data cable.
* Disconnected power cable.
* Faulty USB connection.
* Failed storage device.
* Disabled storage controller.
* Incorrect firmware configuration.
* Unsupported or faulty adapter.
* Hardware incompatibility.

Do not change SATA, RAID, AHCI, or VMD settings casually on an installed operating system. Changing controller mode can make an existing installation unbootable.

# 🗁 Check Kernel Detection Messages

The Linux kernel records hardware detection events and storage errors.

Inspect the current boot's kernel messages:

```bash
sudo dmesg
```

Filter for common storage-related messages:

```bash
sudo dmesg | grep -Ei 'ata|sata|scsi|sd[a-z]|nvme|usb|block|I/O error'
```

Inspect kernel messages through systemd:

```bash
sudo journalctl -k -b
```

Show recent kernel messages:

```bash
sudo journalctl -k -b -n 100
```

Watch kernel messages while connecting an external drive:

```bash
sudo dmesg -w
```

Look for messages indicating:

* Device discovery.
* Controller initialization.
* Link negotiation.
* USB connection and disconnection.
* Device reset.
* I/O errors.
* Unsupported hardware.
* Driver initialization failures.

A device that repeatedly disconnects or resets may have a hardware, power, cable, controller, or firmware problem.

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Disk not detected"] --> B["Check BIOS or UEFI"]
    B --> C{"Firmware detects disk?"}
    C -->|No| D["Inspect power, cables, ports and hardware"]
    C -->|Yes| E["Check lsblk and fdisk"]
    E --> F{"Linux sees block device?"}
    F -->|No| G["Inspect kernel logs and controller drivers"]
    F -->|Yes| H["Inspect partitions and filesystem"]
    G --> I{"Driver or controller issue?"}
    I -->|Yes| J["Resolve firmware, driver or controller configuration"]
    I -->|No| K["Investigate hardware, connection and compatibility"]
    D --> L["Retest hardware detection"]
    J --> L
    K --> L
    L --> E
    H --> M["Check device health and mount configuration"]
    M --> N["Verify access and document findings"]
```

# 🗁 Check SATA Device Detection

SATA disks are commonly exposed as `/dev/sdX`.

List detected SATA and SCSI devices:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
```

Inspect SATA controller messages:

```bash
sudo dmesg | grep -i sata
```

Inspect ATA messages:

```bash
sudo dmesg | grep -i ata
```

Check PCI storage controllers:

```bash
lspci -nnk | grep -A4 -Ei 'sata|raid|storage'
```

If the controller is detected but the disk is missing, inspect:

* SATA data cable.
* Power connector.
* Motherboard SATA port.
* Controller configuration.
* Disk compatibility.
* Kernel driver initialization.
* Disk health.

If possible, test the disk using a known-good cable and another compatible port.

# 🗁 Check NVMe SSD Detection

NVMe drives use PCI Express and are commonly exposed as `/dev/nvme0n1`.

List NVMe devices:

```bash
sudo nvme list
```

The `nvme` command is provided by the `nvme-cli` package.

Inspect NVMe device nodes:

```bash
ls -l /dev/nvme*
```

Inspect PCI devices:

```bash
lspci -nn | grep -i nvme
```

Inspect kernel messages:

```bash
sudo dmesg | grep -i nvme
```

Check loaded NVMe modules:

```bash
lsmod | grep nvme
```

If the NVMe controller is detected by PCI but no namespace appears, inspect controller initialization, firmware, kernel messages, and device health.

Check the NVMe controller information when available:

```bash
sudo nvme list-subsys
```

A missing `/dev/nvme0n1` does not always mean the physical SSD is absent. The controller may be detected while the namespace is unavailable.

# 🗁 Check USB External Storage

Connect the USB storage device and monitor kernel messages:

```bash
sudo dmesg -w
```

In another terminal, list USB devices:

```bash
lsusb
```

List block devices:

```bash
lsblk
```

Inspect USB device details:

```bash
sudo lsusb -t
```

Check USB-related kernel messages:

```bash
sudo journalctl -k -b | grep -i usb
```

If the USB device is detected by `lsusb` but does not appear in `lsblk`, investigate:

* USB mass-storage driver initialization.
* UAS compatibility or transport errors.
* USB bridge firmware.
* External enclosure compatibility.
* Power requirements.
* Partition and block-device discovery.

Try a different USB port, a known-good cable, and a powered hub if the device requires more power than the port can provide.

Avoid repeatedly reconnecting a disk that is making unusual mechanical noises or reporting serious I/O errors.

# 🗁 Check SCSI and Virtual Storage Devices

SCSI devices and many virtual disks appear as `/dev/sdX`.

Inspect SCSI device information:

```bash
cat /proc/scsi/scsi
```

List SCSI-related kernel messages:

```bash
sudo dmesg | grep -i scsi
```

Check virtual block devices:

```bash
lsblk -o NAME,SIZE,TYPE,MODEL,TRAN
```

In virtual machines, also verify:

* The virtual disk is attached to the VM.
* The correct virtual storage controller is configured.
* The disk is not detached or marked unavailable.
* The hypervisor has completed the disk attachment operation.
* The guest operating system supports the virtual controller.
* The virtual disk is not presented through an unsupported device type.

After changing virtual hardware configuration, rescan the relevant controller or reboot the guest when required by the platform.

# 🗁 Check PCI Storage Controllers and Drivers

Linux may detect a storage controller without successfully initializing its driver.

List PCI devices:

```bash
lspci -nn
```

Show storage controllers and their drivers:

```bash
lspci -nnk | grep -A4 -Ei 'sata|raid|nvme|storage'
```

Inspect loaded kernel modules:

```bash
lsmod
```

Search for relevant modules:

```bash
lsmod | grep -Ei 'ahci|nvme|usb_storage|uas|vmd'
```

Inspect module information:

```bash
modinfo ahci
modinfo nvme
```

Some modules may not be present or may use different names depending on the kernel and hardware.

If a required driver is missing, identify the exact controller model and supported Linux driver before making changes.

Do not unload or blacklist storage-controller modules on a running system without understanding their role. Doing so can disconnect the root filesystem or other critical storage.

# 🗁 Intel VMD and RAID Controller Issues

Some systems use Intel Volume Management Device (VMD) or firmware RAID configurations to manage NVMe and SATA storage.

A disk may appear in BIOS/UEFI but remain unavailable to Linux when the required controller driver is missing or the firmware configuration is incompatible.

Inspect PCI devices:

```bash
lspci -nn | grep -Ei 'vmd|raid|storage|non-volatile'
```

Check whether the VMD driver is loaded:

```bash
lsmod | grep vmd
```

Inspect kernel messages:

```bash
sudo dmesg | grep -Ei 'vmd|raid|nvme'
```

Depending on the hardware, the Linux `vmd` driver may be required.

Do not switch firmware RAID/VMD settings to AHCI without preparing the operating system for the change. Existing installations may depend on the original storage configuration, and changing it can prevent booting or make data inaccessible.

# 🗁 Rescan the SCSI Bus

A newly attached SCSI or SATA device may not immediately appear in Linux.

Inspect available SCSI hosts:

```bash
ls /sys/class/scsi_host/
```

Rescan an individual host:

```bash
echo "- - -" | sudo tee /sys/class/scsi_host/host0/scan
```

Replace `host0` with the appropriate host identifier.

Rescan all available SCSI hosts:

```bash
for host in /sys/class/scsi_host/host*; do
    echo "- - -" | sudo tee "$host/scan"
done
```

Check whether the device appears:

```bash
lsblk
```

A SCSI rescan is useful for supported hot-plug and virtual storage configurations. It does not repair a disconnected cable, failed device, or unsupported controller.

# 🗁 Trigger a Block Device Rescan

The kernel exposes block-device information through sysfs.

Inspect available block devices:

```bash
ls /sys/block/
```

For an already detected SCSI disk, request a device rescan where supported:

```bash
echo 1 | sudo tee /sys/class/block/sdb/device/rescan
```

Replace `sdb` with the correct device.

Refresh the device list:

```bash
lsblk
```

This operation is not a universal hardware detection mechanism. Use it only when the relevant device and rescan interface already exist.

# 🗁 Check Whether the Disk Is Present but Has No Partitions

A disk may appear in `lsblk` without any partitions.

Inspect the device:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,PARTLABEL,PARTUUID
```

Inspect its partition table:

```bash
sudo fdisk -l /dev/sdb
```

Inspect filesystem signatures:

```bash
sudo wipefs -n /dev/sdb
```

The `-n` option displays signatures without erasing them.

A disk with no partitions may be:

* A newly installed blank disk.
* A disk using an unrecognized partition layout.
* A disk containing damaged partition metadata.
* A whole-disk filesystem.
* A disk that has not completed initialization.

Do not create a new partition table merely because no partitions appear. Existing data may still be recoverable.

# 🗁 Check Device Health

If a disk appears intermittently or reports I/O errors, inspect its health before attempting repairs.

For SATA and compatible drives:

```bash
sudo smartctl -a /dev/sda
```

For NVMe devices:

```bash
sudo nvme smart-log /dev/nvme0
```

The `smartctl` command is provided by the `smartmontools` package.

Inspect kernel messages for storage errors:

```bash
sudo journalctl -k -b | grep -Ei 'I/O error|medium error|reset|timeout|failed'
```

Check for:

* Reallocated sectors.
* Pending sectors.
* Uncorrectable errors.
* NVMe critical warnings.
* Media and data integrity errors.
* Repeated controller resets.
* Abnormal temperatures.

SMART data is not a guarantee that a disk is healthy. Some failures occur without advance SMART warnings.

If a disk contains important data and appears to be failing, prioritize a suitable recovery or imaging procedure rather than repeatedly testing or repairing it.

# 🗁 Check Device Power and Connection Stability

Insufficient power or an unstable connection can cause intermittent detection.

For SATA drives, inspect:

* Power connector seating.
* SATA data cable.
* Motherboard port.
* Power supply capacity.
* Drive enclosure or adapter.

For USB drives, inspect:

* USB cable condition.
* Port condition.
* Hub power supply.
* Enclosure power requirements.
* USB controller stability.

For NVMe drives, inspect:

* Physical seating.
* M.2 slot compatibility.
* PCIe lane configuration.
* Thermal conditions.
* Firmware support.

For a desktop computer, power down and disconnect the system from its power source before reseating internal storage hardware. Follow the device manufacturer's service procedures.

# 🗁 Check Kernel and Driver Compatibility

Older kernels may not support some newer storage controllers or devices correctly.

Check the running kernel:

```bash
uname -r
```

Check distribution information:

```bash
cat /etc/os-release
```

Inspect installed kernel packages:

```bash
dpkg -l 'linux-image*' 2>/dev/null
rpm -qa 'kernel*' 2>/dev/null
```

The package commands are distribution-specific.

Review available kernel updates through the distribution's supported package manager.

If a recent kernel update caused a regression, test a previously installed kernel from the bootloader, when available. Compare detection messages between kernel versions.

Do not remove the currently working recovery kernel before confirming that the replacement kernel detects the storage hardware.

# 🗁 Check Device Permissions and Device Nodes

A disk may be detected by the kernel but inaccessible to a user because of permissions or device-management rules.

Inspect the device node:

```bash
ls -l /dev/sdb
```

Inspect device information:

```bash
udevadm info --query=all --name=/dev/sdb
```

Check block-device details:

```bash
lsblk -o NAME,OWNER,GROUP,MODE,TYPE
```

If the device exists but access is denied, investigate udev rules, group membership, desktop automount configuration, and application permissions.

Do not change block-device permissions to broad values such as `777`. Device access should follow the system's security policy.

# 🗁 Check udev Device Events

udev manages device events and creates device nodes and symbolic links.

Inspect udev status for a device:

```bash
udevadm info --query=all --name=/dev/sdb
```

Monitor device events:

```bash
sudo udevadm monitor --kernel --udev
```

Trigger a udev event for an already detected device:

```bash
sudo udevadm trigger --subsystem-match=block
```

Reload udev rules:

```bash
sudo udevadm control --reload-rules
```

These commands help investigate device-management problems. They cannot make an electrically disconnected or kernel-undetected disk appear.

# 🗁 Check Multipath Storage

Enterprise Linux systems may use device-mapper multipath to access storage through multiple paths.

Inspect multipath devices:

```bash
sudo multipath -ll
```

Check multipath service status:

```bash
sudo systemctl status multipathd
```

Inspect device mapper entries:

```bash
ls -l /dev/mapper/
```

Check kernel messages:

```bash
sudo journalctl -k -b | grep -Ei 'multipath|device-mapper|scsi'
```

If a multipath device is missing, investigate:

* Storage network connectivity.
* Fibre Channel or iSCSI sessions.
* Path availability.
* Multipath configuration.
* Storage-array presentation.
* Device-mapper status.

Do not remove or recreate multipath mappings without understanding the storage topology and application dependencies.

# 🗁 Check iSCSI Storage

An iSCSI disk may be missing because the network session is disconnected or the target is unavailable.

Inspect active sessions:

```bash
sudo iscsiadm -m session
```

List discovered targets:

```bash
sudo iscsiadm -m node
```

Check the iSCSI service:

```bash
sudo systemctl status iscsid
```

Inspect relevant kernel messages:

```bash
sudo journalctl -k -b | grep -Ei 'iscsi|scsi'
```

Check:

* Network connectivity to the storage target.
* iSCSI target availability.
* Initiator configuration.
* Authentication credentials.
* Firewall rules.
* Storage LUN presentation.
* Multipath configuration, if used.

Do not log out of an active production iSCSI session without checking application dependencies and storage procedures.

# 🗁 Check Disk Detection Inside a Virtual Machine

A virtual disk may be correctly configured in the hypervisor but unavailable inside the guest operating system.

Inside Linux, inspect:

```bash
lsblk
lspci -nnk
sudo dmesg | grep -Ei 'virtio|scsi|ata|nvme|block'
```

Check the virtual machine configuration for:

* Disk attachment state.
* Virtual controller type.
* Disk image availability.
* Correct guest driver support.
* Storage backend availability.
* Hot-plug support.
* Snapshot or storage migration state.

For KVM/QEMU environments, a disk may be presented through VirtIO, SCSI, SATA, or NVMe emulation.

Use the hypervisor's supported configuration and management tools to inspect and attach virtual disks.

# 🗁 Check for a Device That Disappears After Reboot

If a disk appears temporarily but disappears after reboot, investigate persistence and hardware initialization.

Check current devices:

```bash
lsblk -f
```

Inspect boot messages:

```bash
sudo journalctl -k -b
```

Check firmware storage configuration.

Inspect persistent disk identifiers:

```bash
ls -l /dev/disk/by-id/
```

Review:

* BIOS/UEFI storage settings.
* Controller initialization order.
* External storage power.
* USB autosuspend behavior.
* Kernel driver availability.
* Hardware connection stability.
* Virtual machine disk attachment.
* Device-specific firmware issues.

Do not configure `/etc/fstab` using unstable device names such as `/dev/sdb1` when a persistent UUID or another stable identifier is available.

# 🗁 Recovering Data from a Disk That Is Not Detected

If the disk contains important data, protect the original device before attempting recovery.

Recommended approach:

* Stop unnecessary write operations.
* Avoid formatting or repartitioning the disk.
* Do not run filesystem repair against an unidentified or unstable device.
* Check hardware connections and compatible adapters.
* Inspect kernel messages and device health.
* Use a suitable recovery environment if the installed system cannot detect the disk.
* Consider creating a sector-level image with an appropriate recovery tool when the disk is accessible but failing.
* Work from a copy of the image whenever possible.

For a failing disk, repeated scans and intensive tests can increase stress on the device. Recovery procedures should be selected according to the device condition and importance of the data.

# 🗁 Common Mistakes

**Creating a new partition table immediately**

This may overwrite metadata needed to recover existing partitions.

**Running `mkfs` on an unidentified disk**

Formatting destroys existing filesystem structures.

**Changing AHCI, RAID, or VMD settings without preparation**

The operating system may no longer boot or may lose access to existing storage.

**Assuming `/dev/sda` always identifies the same disk**

Device naming can change when hardware is added, removed, or reordered.

**Repeatedly reconnecting an unstable disk**

Intermittent connection failures may indicate hardware or power problems.

**Unloading storage drivers on a running system**

This can disconnect active storage, including the root filesystem.

**Ignoring I/O errors**

Repeated I/O errors may indicate a failing disk, controller, cable, or storage path.

**Running repair commands before identifying the device**

A command aimed at the wrong disk can cause data loss.

# 🗁 Practical Example: NVMe SSD Missing

Assume an NVMe SSD appears in BIOS/UEFI but is missing from `lsblk`.

Start with:

```bash
lsblk
lspci -nn | grep -i nvme
sudo dmesg | grep -i nvme
```

If the PCI controller appears, inspect driver information:

```bash
lspci -nnk | grep -A4 -i nvme
lsmod | grep nvme
```

Check available NVMe devices:

```bash
sudo nvme list
```

If the controller is visible but no namespace is listed, inspect controller messages, firmware configuration, and device health.

If the controller is not visible in PCI output, inspect BIOS/UEFI settings, physical seating, M.2 slot compatibility, and hardware condition.

After resolving the underlying issue, verify:

```bash
lsblk -f
sudo nvme list
sudo journalctl -k -b -n 100
```

Do not create partitions or format the device until you have confirmed whether it contains existing data.

# 🗁 Practical Example: USB HDD Not Detected

Assume an external USB HDD does not appear in the file manager.

Monitor device events:

```bash
sudo dmesg -w
```

Connect the HDD and inspect USB detection:

```bash
lsusb
sudo lsusb -t
```

Check block devices:

```bash
lsblk
```

If the USB device is visible but no block device appears, inspect USB transport messages:

```bash
sudo journalctl -k -b | grep -Ei 'usb|uas|storage|scsi'
```

Try a known-good USB cable and another port. If the enclosure requires external power, verify its power supply.

If the block device appears, inspect its partition and filesystem information:

```bash
sudo fdisk -l
lsblk -f
```

Do not format the drive just because the file manager does not display it. The device may be detected but unmounted or contain an unsupported filesystem.

# 🗁 Diagnostic Command Reference

| Purpose | Command |
|---|---|
| List block devices | `lsblk` |
| Show filesystem details | `lsblk -f` |
| List partition tables | `sudo fdisk -l` |
| Show kernel partitions | `cat /proc/partitions` |
| Inspect kernel messages | `sudo dmesg` |
| Inspect boot kernel logs | `sudo journalctl -k -b` |
| List PCI devices | `lspci -nn` |
| Inspect USB devices | `lsusb` |
| Inspect USB topology | `sudo lsusb -t` |
| List NVMe devices | `sudo nvme list` |
| Inspect SCSI devices | `cat /proc/scsi/scsi` |
| Inspect persistent disk IDs | `ls -l /dev/disk/by-id/` |
| Inspect udev information | `udevadm info --query=all --name=/dev/sdb` |
| Inspect SMART data | `sudo smartctl -a /dev/sda` |

Replace example device names with the actual devices identified on the system.

# 🗁 Prevention and Best Practices

* Use reliable SATA and USB cables.
* Ensure storage devices receive adequate power.
* Monitor disk health and SMART information.
* Keep BIOS/UEFI firmware and Linux kernels maintained.
* Verify controller and driver compatibility before installing storage hardware.
* Document RAID, AHCI, VMD, and other controller settings.
* Use persistent UUIDs or stable device identifiers in mount configuration.
* Monitor kernel logs for repeated storage errors.
* Avoid disconnecting mounted external storage without safely unmounting it.
* Maintain tested backups of important data.
* Document virtual disk and network-storage configurations.
* Investigate intermittent detection instead of treating it as a temporary inconvenience.

# 🗁 Troubleshooting Checklist

* [ ] Confirm whether BIOS/UEFI detects the disk.
* [ ] Check physical connections, power, and cables.
* [ ] Identify the disk type: SATA, NVMe, USB, SCSI, or virtual.
* [ ] Run `lsblk` and `sudo fdisk -l`.
* [ ] Inspect `/proc/partitions`.
* [ ] Review kernel messages with `dmesg` and `journalctl`.
* [ ] Check PCI and USB device detection.
* [ ] Verify the required controller driver.
* [ ] Inspect NVMe, SATA, SCSI, or USB-specific messages.
* [ ] Check device health when the disk is accessible.
* [ ] Investigate udev, permissions, and multipath where relevant.
* [ ] Avoid formatting or repartitioning an unidentified disk.
* [ ] Verify detection after corrective action.
* [ ] Document the root cause and recovery steps.

# 🗁 Final Verification

After resolving the detection problem, verify the device:

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
```

Check persistent identifiers:

```bash
ls -l /dev/disk/by-id/
ls -l /dev/disk/by-uuid/
```

Inspect recent kernel messages:

```bash
sudo journalctl -k -b -n 100
```

If appropriate, inspect device health:

```bash
sudo smartctl -a /dev/sdX
```

Confirm that:

* The correct physical or virtual disk is detected.
* The device capacity and model are correct.
* Existing partitions and filesystems remain intact.
* The disk does not repeatedly disconnect.
* Kernel logs do not show recurring storage errors.
* Required mount points and applications can access the storage.
* Important data remains protected by a valid backup.

# 🗁 Root Cause Documentation

Record the incident and corrective actions.

| Field | Example |
|---|---|
| Issue | NVMe SSD not detected by Linux |
| Affected device | NVMe storage device |
| Initial observation | Disk visible in firmware but missing from `lsblk` |
| Diagnostic commands | `lsblk`, `lspci`, `dmesg`, `nvme list` |
| Root cause | Controller driver or firmware configuration issue |
| Corrective action | Resolved controller configuration and verified driver initialization |
| Verification | Confirmed device and namespace detection |
| Preventive action | Documented firmware configuration and added storage-health monitoring |
| Status | Resolved |

A structured hardware-detection process helps distinguish physical failures from kernel, driver, controller, and configuration problems while reducing the risk of accidental data loss.
