# Linux Boot Failure Troubleshooting

Linux boot failure occurs when the system cannot complete one or more stages of its startup process. The cause may be related to firmware settings, bootloader configuration, kernel loading, initramfs, filesystem problems, or system services.

This guide provides a systematic approach to diagnosing and recovering Linux systems that fail to boot.

# 🗁 Common Boot Failure Symptoms

| Symptom | Possible Cause |
|---|---|
| No bootable device found | Incorrect boot order, missing disk, or damaged bootloader |
| GRUB rescue prompt | Missing or damaged GRUB configuration or files |
| GRUB menu appears, but Linux does not start | Kernel, initramfs, or root filesystem problem |
| Kernel panic | Kernel failure, incompatible driver, or hardware issue |
| Emergency mode | Filesystem or `/etc/fstab` problem |
| Initramfs shell appears | Root filesystem cannot be located or mounted |
| Stuck at manufacturer logo | Firmware, hardware, or early boot problem |
| Black screen after GRUB | Graphics driver or display initialization problem |
| Login screen never appears | Failed system service or graphical target |

# 🗁 Linux Boot Process

Understanding the boot sequence helps identify which component is failing.

```mermaid
flowchart TD
    A["Power On"] --> B["BIOS / UEFI Firmware"]
    B --> C["Boot Device Selection"]
    C --> D["Bootloader: GRUB"]
    D --> E["Linux Kernel Loading"]
    E --> F["Initramfs Initialization"]
    F --> G["Mount Root Filesystem"]
    G --> H["Start systemd"]
    H --> I["Start System Services"]
    I --> J["Login Target"]
    J --> K["System Ready"]
```

| Stage | Responsibility | Typical Failure |
|---|---|---|
| BIOS / UEFI | Hardware initialization and boot device selection | Firmware cannot find boot device |
| Bootloader | Loads the selected kernel and initramfs | GRUB error or missing configuration |
| Kernel | Initializes hardware and core subsystems | Kernel panic |
| Initramfs | Provides temporary environment to locate and mount root filesystem | Missing storage driver or root device |
| Root filesystem | Provides the actual Linux system files | Filesystem errors or incorrect UUID |
| systemd | Starts services and system targets | Emergency mode or failed services |
| Login target | Provides console or graphical login | Display manager failure |

# 🗁 Initial Diagnosis

Before changing boot configuration, identify the exact failure stage.

Check the following:

* Does the firmware detect the storage device?
* Does the GRUB menu appear?
* Can you select a kernel?
* Does the kernel begin loading?
* Does the system display an emergency or initramfs shell?
* Does the system reach a text login prompt?
* Does the graphical login screen fail to appear?

Record the complete error message or take a photograph of the screen. Exact error messages are often more useful than a general description such as "Linux is not starting."

# 🗁 Check BIOS and UEFI Settings

Firmware configuration determines how the computer discovers and starts the operating system.

Common firmware-related problems include:

* Incorrect boot priority.
* Storage device not detected.
* UEFI mode changed to Legacy BIOS mode or vice versa.
* Incorrect Secure Boot configuration.
* Storage controller mode changed.
* Firmware reset after a CMOS battery failure.

# 🗁 Verify Boot Device

Enter the BIOS or UEFI setup utility and inspect the available storage devices.

Confirm that:

* The system disk is detected.
* The expected boot entry exists.
* The correct disk or UEFI boot entry has priority.
* The storage controller configuration has not unexpectedly changed.

For UEFI installations, the boot entry may appear as `ubuntu`, `fedora`, or another distribution-specific name.

For Legacy BIOS installations, the system generally boots from a disk containing bootloader code.

Do not change AHCI, RAID, or other storage-controller settings without understanding the existing installation configuration. An unexpected change can make an otherwise healthy installation unbootable.

# 🗁 UEFI Boot and EFI System Partition

UEFI systems normally use an EFI System Partition (ESP), formatted as FAT32, containing bootloader files.

Inspect the partition layout from a working Linux environment or live USB:

```bash
lsblk -f
```

Identify the EFI System Partition. It is commonly mounted at:

```text
/boot/efi
```

Inspect its contents when mounted:

```bash
sudo find /boot/efi/EFI -maxdepth 3 -type f
```

Typical distribution directories include:

```text
EFI/
├── ubuntu/
│   ├── shimx64.efi
│   └── grubx64.efi
├── fedora/
│   └── shimx64.efi
└── BOOT/
    └── BOOTX64.EFI
```

The actual files depend on the distribution, architecture, and Secure Boot configuration.

Check firmware boot entries:

```bash
sudo efibootmgr -v
```

This command requires a system booted in UEFI mode and access to EFI variables.

If the EFI partition is missing, damaged, or incorrectly mounted, the firmware may not be able to start the Linux bootloader.

# 🗁 Diagnose GRUB Bootloader Problems

GRUB is a commonly used Linux bootloader. It displays available operating systems and loads the selected Linux kernel.

Common GRUB problems include:

* `grub rescue>` prompt.
* `error: no such partition`.
* `error: file not found`.
* `unknown filesystem`.
* Missing kernel entries.
* Incorrect root partition references.
* Damaged GRUB installation.

# 🗁 GRUB Rescue Prompt

A `grub rescue>` prompt indicates that GRUB cannot locate the files or configuration it needs to continue booting.

Start by listing available partitions:

```text
grub rescue> ls
```

Inspect individual partitions:

```text
grub rescue> ls (hd0,gpt1)/
grub rescue> ls (hd0,gpt2)/
```

The partition containing the GRUB directory may contain a path such as:

```text
/boot/grub
```

If the GRUB directory is found, temporarily configure the appropriate root and prefix.

Example:

```text
grub rescue> set root=(hd0,gpt2)
grub rescue> set prefix=(hd0,gpt2)/boot/grub
grub rescue> insmod normal
grub rescue> normal
```

These partition names are examples only. They must match the actual disk layout.

If `/boot` is a separate partition, the GRUB prefix may instead be:

```text
(hd0,gpt2)/grub
```

These commands are temporary recovery steps. They do not permanently reinstall GRUB.

After successfully booting, inspect the installation and repair the bootloader from the running operating system.

# 🗁 GRUB Menu Does Not Appear

If the machine boots directly into another operating system or skips the GRUB menu:

* Check the firmware boot order.
* Verify the correct Linux UEFI entry is selected.
* Check whether another bootloader has replaced the expected boot entry.
* Inspect the GRUB menu configuration.

On Ubuntu and Debian-based systems, regenerate the GRUB configuration with:

```bash
sudo update-grub
```

On Fedora and many RHEL-family systems, the configuration is commonly generated using:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

Some UEFI installations use a different configuration path. Verify the distribution's documented GRUB layout before writing to a bootloader configuration file.

Do not overwrite the UEFI vendor configuration file with a generated BIOS-style configuration.

# 🗁 Kernel and Initramfs Problems

The Linux kernel initializes the system hardware and provides the core operating-system functionality.

Initramfs is a temporary filesystem loaded into memory during early startup. It contains the tools and drivers needed to locate and mount the actual root filesystem.

Possible problems include:

* Missing kernel image.
* Missing or corrupted initramfs image.
* Incompatible kernel module.
* Missing storage controller driver.
* Incorrect kernel command-line parameters.
* Kernel update failure.

# 🗁 Boot Using an Older Kernel

If a recent kernel update caused the problem, try an older installed kernel.

1. Open the GRUB menu.
2. Select **Advanced options for Linux**.
3. Choose an older kernel version.
4. Boot the system.
5. Check the failed kernel and related update logs.

If the older kernel works, the problem may be specific to the newer kernel, its modules, or its initramfs.

Inspect installed kernel packages:

Ubuntu and Debian:

```bash
dpkg --list 'linux-image*'
```

Fedora:

```bash
rpm -qa 'kernel*'
```

Do not remove the working kernel until a replacement has been tested successfully.

# 🗁 Rebuild Initramfs

A damaged or incomplete initramfs can prevent the kernel from locating the root filesystem.

On Ubuntu and Debian-based systems:

```bash
sudo update-initramfs -u -k all
```

To rebuild the initramfs for a specific installed kernel:

```bash
sudo update-initramfs -u -k <kernel-version>
```

On Fedora and RHEL-family systems, use `dracut`:

```bash
sudo dracut --force --regenerate-all
```

To rebuild for a specific kernel:

```bash
sudo dracut --force --kver <kernel-version>
```

Use the correct tool for the installed distribution. Rebuilding initramfs is normally performed after the system has booted or from a correctly prepared recovery environment.

# 🗁 Kernel Panic

A kernel panic occurs when the kernel encounters a condition from which it cannot safely continue.

A common message is:

```text
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(...)
```

Possible causes include:

* Incorrect root filesystem device.
* Missing storage drivers.
* Damaged initramfs.
* Filesystem corruption.
* Incompatible kernel modules.
* Hardware problems.
* Incorrect kernel parameters.

Useful diagnostic information includes:

* The complete panic message.
* Kernel version.
* The selected GRUB entry.
* Recent kernel or driver updates.
* Storage device and partition information.

If the kernel panic occurs after a recent update, test an older kernel before making broader changes.

# 🗁 Root Filesystem Not Found

The kernel must locate the root filesystem before it can start the normal Linux userspace.

Common error messages include:

```text
ALERT! UUID=... does not exist. Dropping to a shell!
```

or:

```text
VFS: Unable to mount root fs
```

Start by inspecting available storage devices from a live USB or recovery environment:

```bash
lsblk -f
```

Display filesystem UUIDs:

```bash
sudo blkid
```

Inspect the filesystem mount configuration:

```bash
cat /etc/fstab
```

Compare the UUID values in `/etc/fstab` with the actual UUID values reported by `blkid`.

A stale UUID can occur after:

* Replacing a disk.
* Reformatting a partition.
* Restoring a backup.
* Cloning a disk.
* Changing the partition layout.

Correct only the entries that are confirmed to be wrong.

# 🗁 Check `/etc/fstab`

An incorrect `/etc/fstab` entry can prevent the system from completing startup.

Example:

```fstab
UUID=1111-2222  /       ext4  defaults  0  1
UUID=3333-4444  /home   ext4  defaults  0  2
UUID=5555-6666  none    swap  sw        0  0
```

The UUID values above are illustrative.

Check the configuration:

```bash
sudo findmnt --verify
```

If the system is running and the configuration has been corrected, test mounts:

```bash
sudo mount -a
```

If a nonessential external disk or network mount is unavailable during boot, consider whether the mount should use appropriate options such as `nofail` or an automount configuration.

Do not apply `nofail` indiscriminately to critical filesystems such as the root filesystem.

# 🗁 Emergency Mode and Rescue Mode

systemd may enter emergency or rescue mode when it cannot complete the normal startup process.

**Emergency mode** provides a minimal environment for repairing critical system problems.

**Rescue mode** starts a more functional maintenance environment with a limited set of services.

Common causes include:

* Incorrect `/etc/fstab` entries.
* Filesystem mount failures.
* Failed critical system units.
* Missing required storage devices.
* Damaged system configuration.

# 🗁 Identify the Failed Unit

From the recovery shell, inspect failed systemd units:

```bash
systemctl --failed
```

Inspect the current boot log:

```bash
journalctl -xb
```

Check the system status:

```bash
systemctl status
```

Inspect a specific failed unit:

```bash
systemctl status <unit-name>
```

The journal may identify the exact filesystem, mount, or service that prevented normal startup.

# 🗁 Repair an `/etc/fstab` Failure

If a nonessential mount is preventing startup:

1. Identify the failed mount unit.
2. Confirm the associated device and UUID.
3. Inspect `/etc/fstab`.
4. Correct the invalid entry or temporarily comment it out.
5. Validate the configuration.
6. Attempt to continue startup.

Example:

```bash
mount -a
```

If the system is running in emergency mode with the root filesystem mounted read-only, remount it read-write before editing configuration:

```bash
mount -o remount,rw /
```

This should only be done after confirming that the filesystem is sufficiently healthy for writes.

# 🗁 Boot into a Specific systemd Target

You can request a different systemd target through GRUB.

At the GRUB menu:

1. Select the Linux boot entry.
2. Press `e` to edit it.
3. Locate the line beginning with `linux` or `linuxefi`.
4. Add the required kernel parameter.
5. Boot using the displayed key combination, commonly `Ctrl + X` or `F10`.

Useful parameters include:

| Parameter | Purpose |
|---|---|
| `systemd.unit=multi-user.target` | Boot into multi-user text mode |
| `systemd.unit=rescue.target` | Enter rescue mode |
| `systemd.unit=emergency.target` | Enter emergency mode |
| `nomodeset` | Avoid normal kernel graphics mode setting |
| `systemd.debug_shell` | Enable a systemd debug shell where supported |

These changes are temporary for that boot unless saved separately in the bootloader configuration.

Use debug shells only in controlled recovery situations because they can provide privileged access without normal authentication.

# 🗁 Journal and Previous Boot Logs

When Linux successfully reaches userspace, the systemd journal provides useful diagnostic information.

Display current boot logs:

```bash
sudo journalctl -b
```

Display the previous boot logs:

```bash
sudo journalctl -b -1
```

Show errors from the current boot:

```bash
sudo journalctl -b -p err
```

Follow live system logs:

```bash
sudo journalctl -f
```

List available boot records:

```bash
journalctl --list-boots
```

Display kernel messages:

```bash
sudo dmesg -T
```

Previous boot logs may not be available if persistent journal storage was not configured or the logs were not retained.

# 🗁 Black Screen After Kernel Loading

A black screen after selecting Linux in GRUB may indicate a graphics initialization problem.

Potential causes include:

* Incompatible graphics driver.
* NVIDIA driver or kernel module mismatch.
* Kernel mode-setting issue.
* Display manager failure.
* Incorrect display configuration.

Try booting temporarily with:

```text
nomodeset
```

If the system reaches the login screen, investigate the graphics driver.

Check installed graphics hardware:

```bash
lspci -nnk | grep -A3 -E 'VGA|3D|Display'
```

Check loaded graphics modules:

```bash
lsmod | grep -E 'nvidia|amdgpu|i915'
```

Inspect display manager status:

```bash
systemctl status display-manager
```

Review relevant logs:

```bash
journalctl -b -u display-manager
```

The `nomodeset` parameter is a diagnostic workaround, not a permanent graphics-driver repair.

# 🗁 Boot into Text Mode

If the graphical environment fails but the kernel and systemd are working, try booting into a text-based target.

Add this temporary kernel parameter in GRUB:

```text
systemd.unit=multi-user.target
```

After booting, inspect the display manager:

```bash
systemctl status display-manager
```

Check failed services:

```bash
systemctl --failed
```

Inspect the system journal:

```bash
journalctl -b -p err
```

This helps distinguish a graphical login failure from a broader operating-system boot failure.

# 🗁 Repair GRUB from a Live USB

If GRUB is damaged and the installed system cannot boot, use a live Linux USB to inspect and repair the installation.

The following example is for an Ubuntu or Debian-based installation. Device names and partition layouts must be identified before running the commands.

**Identify the partitions**

Boot the live USB and open a terminal:

```bash
sudo lsblk -f
```

Example layout:

```text
NAME        FSTYPE  MOUNTPOINTS
sda
├─sda1      vfat
├─sda2      ext4
└─sda3      swap
```

In this example:

* `/dev/sda1` is the EFI System Partition.
* `/dev/sda2` is the Linux root filesystem.
* `/dev/sda3` is swap.

These device names are examples, not universal values.

**Mount the installed system**

For the example layout:

```bash
sudo mount /dev/sda2 /mnt
```

For a UEFI installation, mount the EFI System Partition:

```bash
sudo mount /dev/sda1 /mnt/boot/efi
```

If `/boot` is a separate partition, mount it at `/mnt/boot` before mounting the EFI partition.

**Prepare the chroot environment**

```bash
for dir in /dev /dev/pts /proc /sys /run; do
    sudo mount --bind "$dir" "/mnt$dir"
done
```

Enter the installed system:

```bash
sudo chroot /mnt
```

**Reinstall GRUB for UEFI**

For an Ubuntu or Debian-based UEFI installation:

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
```

Regenerate the GRUB menu:

```bash
update-grub
```

The bootloader ID may differ by distribution or installation.

**Reinstall GRUB for Legacy BIOS**

For a Legacy BIOS installation, install GRUB to the appropriate whole disk:

```bash
grub-install /dev/sda
update-grub
```

Use the actual boot disk, not a partition such as `/dev/sda2`.

**Finish recovery**

Exit the chroot:

```bash
exit
```

Unmount the mounted filesystems:

```bash
sudo umount -R /mnt
```

Restart the machine:

```bash
sudo reboot
```

Remove the live USB when appropriate and verify that the installed operating system starts.

Do not mix UEFI and Legacy BIOS repair procedures. Confirm the firmware boot mode and installed system layout first.

# 🗁 Fedora and RHEL-Family Recovery Notes

Fedora and RHEL-family distributions commonly use `dracut` for initramfs generation and `grub2-mkconfig` for GRUB configuration.

Inspect installed kernels:

```bash
rpm -qa 'kernel*'
```

Rebuild initramfs for a specific kernel:

```bash
sudo dracut --force --kver <kernel-version>
```

Regenerate GRUB configuration where appropriate:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

UEFI installations may use a different GRUB configuration layout. Follow the distribution's documented recovery procedure rather than assuming that every installation uses the same path.

# 🗁 Secure Boot Problems

Secure Boot verifies boot components using trusted signatures.

A boot failure may occur after:

* Enabling Secure Boot on an installation that does not support the active configuration.
* Installing an unsigned kernel module.
* Changing firmware keys.
* Modifying the bootloader.
* Installing or updating third-party graphics drivers.

Inspect Secure Boot state from a running Linux environment:

```bash
mokutil --sb-state
```

If a third-party kernel module is blocked, inspect its signing and enrollment requirements.

Ubuntu and Fedora commonly use signed shim and GRUB components to support Secure Boot.

Do not disable Secure Boot as the first troubleshooting step. Identify the component that failed verification and determine whether the installation supports the current firmware policy.

# 🗁 Filesystem Errors During Boot

Filesystem corruption can prevent the root filesystem or another required partition from mounting.

Typical symptoms include:

* Filesystem check failures.
* Read-only root filesystem.
* I/O errors.
* Repeated mount failures.
* Emergency mode during startup.

Identify the filesystem type:

```bash
lsblk -f
```

Inspect kernel messages:

```bash
dmesg -T | grep -iE 'error|fail|I/O'
```

**Important filesystem repair principle:** Do not run filesystem repair utilities against a mounted read-write filesystem.

For an ext4 filesystem, an offline check can be performed from a live USB or recovery environment:

```bash
sudo e2fsck -f /dev/<partition>
```

For XFS, use its filesystem-specific repair utility on an unmounted filesystem:

```bash
sudo xfs_repair /dev/<partition>
```

Filesystem repair procedures differ by filesystem type. Identify the filesystem and consult its documentation before applying repair options.

# 🗁 Hardware-Related Boot Failures

Not all boot failures are software problems.

Potential hardware causes include:

* Failing HDD or SSD.
* Loose storage connections.
* Defective RAM.
* Power supply instability.
* Overheating.
* Motherboard or controller failure.

Check whether the firmware detects the disk.

When Linux can boot from a live USB, inspect storage devices:

```bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS
```

Inspect disk health where supported:

```bash
sudo smartctl -a /dev/sda
```

Install the `smartmontools` package if necessary.

Check memory using a bootable memory diagnostic tool such as Memtest86+ where available.

Repeated I/O errors, disappearing disks, or abnormal SMART indicators should be investigated before attempting extensive filesystem repairs.

# 🗁 Troubleshooting Decision Flow

Use this decision flow to narrow down the failing component.

```mermaid
flowchart TD
    A["Linux Does Not Boot"] --> B{"Firmware Detects Disk?"}
    B -->|No| C["Check Disk, Connections and Firmware"]
    B -->|Yes| D{"GRUB Appears?"}
    D -->|No| E["Inspect Boot Order and Bootloader"]
    D -->|Yes| F{"Kernel Starts?"}
    F -->|No| G["Check Kernel, Initramfs and GRUB Entry"]
    F -->|Yes| H{"Root Filesystem Mounts?"}
    H -->|No| I["Check UUID, Storage Drivers and Filesystem"]
    H -->|Yes| J{"systemd Reaches Normal Target?"}
    J -->|No| K["Inspect Failed Units and Journal"]
    J -->|Yes| L{"Graphical Login Works?"}
    L -->|No| M["Inspect Display Manager and Graphics Driver"]
    L -->|Yes| N["Boot Successful"]
```

# 🗁 Common Boot Failure Messages

| Error Message | Likely Cause | Investigation |
|---|---|---|
| `No bootable device` | Firmware cannot find a usable boot entry | Check disk detection and boot order |
| `grub rescue>` | GRUB cannot find required files | Inspect partitions and GRUB prefix |
| `unknown filesystem` | Unsupported or damaged filesystem, or wrong partition | Verify partition and filesystem |
| `no such partition` | Invalid partition reference | Check disk layout and GRUB configuration |
| `VFS: Unable to mount root fs` | Root filesystem unavailable | Inspect kernel parameters and initramfs |
| `UUID does not exist` | Stale or incorrect UUID | Compare `blkid` with `/etc/fstab` |
| `Entering emergency mode` | Critical mount or system startup failure | Inspect `journalctl -xb` |
| `Kernel panic` | Kernel cannot safely continue | Test older kernel and inspect panic output |
| Black screen after GRUB | Graphics initialization or display manager failure | Test `nomodeset` and text target |

# 🗁 Preventive Maintenance

Reduce the likelihood of boot failures through regular maintenance.

* Keep a known-working kernel available.
* Avoid interrupting kernel or bootloader updates.
* Maintain sufficient free space in `/boot` and the root filesystem.
* Review `/etc/fstab` before and after storage changes.
* Keep a current backup of important data.
* Maintain a bootable Linux recovery USB.
* Record disk UUIDs and partition layouts.
* Avoid unnecessary firmware boot-mode changes.
* Verify Secure Boot compatibility before installing third-party kernel modules.
* Review storage health indicators.
* Document changes to GRUB, initramfs, and kernel parameters.

# 🗁 Post-Recovery Verification

After restoring normal boot, verify the operating system and boot configuration.

Check the current kernel:

```bash
uname -r
```

Check the system state:

```bash
systemctl is-system-running
```

Inspect failed units:

```bash
systemctl --failed
```

Check filesystem mounts:

```bash
findmnt
```

Verify the root filesystem:

```bash
findmnt /
```

Review errors from the current boot:

```bash
journalctl -b -p err
```

Check the bootloader configuration and confirm that the expected operating systems and kernels appear in the GRUB menu.

Restart the system again to confirm that the recovery was persistent rather than a temporary workaround.

# 🗁 Troubleshooting Checklist

Use this checklist when diagnosing a Linux boot failure.

* [ ] Record the exact error message and observed boot stage.
* [ ] Confirm that BIOS or UEFI detects the storage device.
* [ ] Verify the firmware boot order and boot mode.
* [ ] Check whether the GRUB menu appears.
* [ ] Test an older kernel if a recent kernel update caused the problem.
* [ ] Inspect initramfs and kernel loading errors.
* [ ] Verify root filesystem UUIDs with `blkid`.
* [ ] Inspect `/etc/fstab` and validate mount entries.
* [ ] Review systemd failed units and journal logs.
* [ ] Check filesystem health using filesystem-specific tools.
* [ ] Inspect storage health and hardware connections.
* [ ] Repair GRUB only after identifying the correct installation mode and partition layout.
* [ ] Verify normal startup after recovery.
* [ ] Record the root cause and corrective action.

# 🗁 Example Incident Record

| Field | Example |
|---|---|
| Issue | Linux enters emergency mode during startup |
| System | Ubuntu Linux |
| Observed Error | Failed to mount `/home` |
| Root Cause | Incorrect filesystem UUID in `/etc/fstab` |
| Investigation | Compared `blkid` output with `/etc/fstab` |
| Corrective Action | Updated the incorrect UUID |
| Validation | `mount -a` completed successfully |
| Final Status | System boots normally |
| Prevention | Verify UUIDs after disk replacement or partition changes |

# 🗁 Key Takeaways

* Linux boot failures should be diagnosed by identifying the stage where startup stops.
* Firmware, GRUB, kernel, initramfs, filesystem, and systemd failures require different recovery procedures.
* `lsblk`, `blkid`, `journalctl`, and `systemctl` are essential diagnostic tools.
* An incorrect `/etc/fstab` entry is a common cause of emergency mode.
* An older kernel can help isolate failures introduced by a recent kernel update.
* UEFI and Legacy BIOS installations require different bootloader repair procedures.
* Filesystem repair tools must be selected according to filesystem type and used with the filesystem in an appropriate unmounted state.
* Always verify the system after recovery and document the actual root cause.
