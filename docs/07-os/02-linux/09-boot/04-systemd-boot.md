# systemd-boot

`systemd-boot` is a lightweight UEFI boot manager used to select and launch operating systems and Linux kernels during startup.

It was previously known as `gummiboot` and is now maintained as part of the systemd project.

Unlike GRUB, which supports both legacy BIOS and UEFI systems, systemd-boot operates specifically with UEFI firmware.

Its main responsibilities include:

* Displaying available boot entries.
* Selecting an operating system or kernel.
* Loading Linux kernels and initramfs images.
* Passing kernel command-line parameters.
* Supporting multiple boot entries.
* Providing a simple UEFI boot menu.

systemd-boot is particularly suitable for systems using a straightforward UEFI boot configuration.

# 🗁 Understand systemd-boot Architecture

### 🖆 Boot Sequence

A simplified systemd-boot sequence:

```text
UEFI Firmware
      |
      v
EFI System Partition (ESP)
      |
      v
systemd-boot
      |
      v
Display Boot Menu
      |
      v
Select Boot Entry
      |
      v
Load Linux Kernel
      |
      v
Load Initramfs
      |
      v
Start Linux Kernel
      |
      v
Linux Operating System
```

### 🖆 systemd-boot Components

| Component | Responsibility |
|---|---|
| UEFI firmware | Initializes hardware and starts an EFI application |
| EFI System Partition | Stores EFI boot applications and boot files |
| systemd-boot | Displays and manages boot entries |
| Loader configuration | Defines boot manager settings |
| Boot entry | Defines a kernel or operating-system entry |
| Linux kernel | Provides the operating-system kernel |
| Initramfs | Provides the early userspace environment |

### 🖆 systemd-boot vs GRUB

| Feature | systemd-boot | GRUB |
|---|---|---|
| Firmware support | UEFI only | BIOS and UEFI |
| Architecture | Lightweight UEFI boot manager | Full-featured bootloader |
| Configuration | Simple text configuration | Generated configuration and scripts |
| Boot entries | Type #1 and Type #2 entries | GRUB menu entries |
| Filesystem support | Relies on firmware-accessible filesystems | Supports additional filesystems through GRUB modules |
| Customization | Relatively simple | Extensive |
| Legacy BIOS | Not supported | Supported |

### 🖆 Understand the EFI System Partition

The EFI System Partition (ESP) is a FAT-formatted partition used by UEFI firmware to store EFI applications.

A typical systemd-boot installation may use:

```text
/boot/efi/
└── EFI/
    └── systemd/
        └── systemd-bootx64.efi
```

Another common arrangement mounts the ESP directly at `/boot`:

```text
/boot/
├── EFI/
│   └── systemd/
│       └── systemd-bootx64.efi
├── loader/
│   ├── loader.conf
│   └── entries/
└── vmlinuz-linux
```

The actual layout depends on the distribution and mount configuration.

# 🗁 Check systemd-boot Availability

### 🖆 Check UEFI Boot Mode

systemd-boot requires UEFI firmware.

Check the current boot mode:

```bash
if [ -d /sys/firmware/efi ]; then
    echo "System booted in UEFI mode"
else
    echo "System booted in Legacy BIOS mode"
fi
```

If the directory does not exist, the currently running Linux system was not booted through UEFI.

### 🖆 Check systemd-boot Status

Run:

```bash
bootctl status
```

This displays information about:

* Firmware environment.
* Secure Boot state.
* Bootloader information.
* Current boot entry.
* Available boot entries.
* EFI System Partition details.

### 🖆 Check Installed systemd Version

```bash
systemctl --version
```

The output includes the systemd version.

### 🖆 Locate the EFI System Partition

Inspect mounted filesystems:

```bash
findmnt /boot
findmnt /boot/efi
```

Inspect block devices:

```bash
lsblk -f
```

Identify the partition mounted as the ESP.

# 🗁 Understand systemd-boot Directory Structure

### 🖆 Common Directory Layout

A typical systemd-boot layout:

```text
EFI/
├── BOOT/
│   └── BOOTX64.EFI
└── systemd/
    └── systemd-bootx64.efi

loader/
├── loader.conf
└── entries/
    ├── linux.conf
    └── linux-fallback.conf
```

Kernel and initramfs files may be stored in the root of the ESP or in another firmware-accessible filesystem location supported by the boot configuration.

### 🖆 Important Files

| File or Directory | Purpose |
|---|---|
| `EFI/systemd/systemd-bootx64.efi` | systemd-boot EFI executable |
| `EFI/BOOT/BOOTX64.EFI` | Default removable-media bootloader path on x86-64 UEFI systems |
| `loader/loader.conf` | Global boot manager configuration |
| `loader/entries/` | Type #1 boot entry files |
| `EFI/Linux/` | Common location for unified kernel images |

Actual paths and filenames vary by architecture and distribution.

# 🗁 Configure systemd-boot

### 🖆 Understand loader.conf

The main configuration file is:

```text
loader/loader.conf
```

It controls global boot manager behavior.

Example:

```ini
default linux.conf
timeout 5
console-mode max
editor yes
```

### 🖆 Understand Configuration Options

| Option | Purpose |
|---|---|
| `default` | Selects the default boot entry |
| `timeout` | Controls how long the menu waits |
| `console-mode` | Configures the UEFI console display mode |
| `editor` | Enables or disables entry editing |
| `auto-entries` | Controls automatic firmware and recovery entries |
| `auto-firmware` | Controls the firmware setup entry |
| `beep` | Controls the boot menu beep behavior where supported |

### 🖆 Set the Default Boot Entry

Example:

```ini
default linux.conf
```

The value should match the entry filename or an appropriate entry-selection pattern.

### 🖆 Set the Menu Timeout

Display the menu for five seconds:

```ini
timeout 5
```

Wait indefinitely:

```ini
timeout menu-force
```

Hide the menu by default:

```ini
timeout 0
```

A hidden menu can still be accessed using the appropriate firmware or boot-manager interaction.

### 🖆 Enable or Disable Entry Editing

Allow editing:

```ini
editor yes
```

Disable editing:

```ini
editor no
```

Disabling the editor can help prevent interactive changes to kernel parameters at boot time.

### 🖆 Configure Automatic Entries

Example:

```ini
auto-entries yes
auto-firmware yes
```

Automatic entries can include detected Windows Boot Manager entries, firmware setup, and other boot options depending on the environment.

# 🗁 Understand Boot Entries

### 🖆 Type #1 Boot Entries

Type #1 entries are text configuration files stored under:

```text
loader/entries/
```

Example:

```text
loader/
└── entries/
    └── linux.conf
```

A typical Linux entry:

```ini
title   Linux
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx rw
```

The paths are examples. The kernel and initramfs must actually exist at the specified locations on a filesystem accessible to the firmware.

### 🖆 Understand Boot Entry Directives

| Directive | Purpose |
|---|---|
| `title` | Display name in the boot menu |
| `linux` | Kernel image path |
| `initrd` | Initramfs image path |
| `options` | Kernel command-line parameters |
| `efi` | EFI executable to launch for an EFI application entry |

### 🖆 Create a Custom Boot Entry

On a system that already uses systemd-boot, create a new entry:

```bash
sudo nano /boot/efi/loader/entries/custom-linux.conf
```

Example:

```ini
title   Custom Linux Entry
linux   /vmlinuz-linux
initrd  /initramfs-linux.img
options root=UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx rw
```

Use the correct ESP mount point and actual kernel, initramfs, and root filesystem paths.

The example UUID is a placeholder, not a real device identifier.

Find the root filesystem UUID:

```bash
sudo blkid
```

Check kernel and initramfs files:

```bash
ls -lh /boot/
```

After creating the entry, inspect the boot manager:

```bash
bootctl list
```

### 🖆 Understand Type #2 Boot Entries

Type #2 entries are Unified Kernel Images (UKIs).

A UKI combines boot components into a single EFI executable.

It may contain:

* Linux kernel.
* Initramfs.
* Kernel command-line parameters.
* OS release information.
* Additional boot metadata.

A common storage location is:

```text
EFI/Linux/
```

Example:

```text
EFI/
└── Linux/
    └── linux.efi
```

systemd-boot can discover supported UKIs automatically.

UKIs are useful for creating self-contained, signed boot images, particularly in Secure Boot environments.

# 🗁 Install systemd-boot

### 🖆 Requirements

Before installing systemd-boot, confirm:

* The system is booted in UEFI mode.
* The firmware supports UEFI boot applications.
* An EFI System Partition exists.
* The ESP is correctly mounted.
* The distribution supports systemd-boot.
* The kernel and initramfs can be made accessible to the boot manager.

### 🖆 Inspect the EFI System Partition

```bash
lsblk -f
```

Check the mount point:

```bash
findmnt /boot/efi
```

If the ESP is mounted elsewhere, use its actual mount point in subsequent commands.

### 🖆 Install systemd-boot

On a compatible system:

```bash
sudo bootctl install
```

This installs systemd-boot into the EFI System Partition and may create or update the UEFI firmware boot entry.

The command may also install a fallback bootloader path where supported.

### 🖆 Verify Installation

Run:

```bash
bootctl status
```

List available boot entries:

```bash
bootctl list
```

Inspect installed EFI files:

```bash
sudo find /boot/efi/EFI -maxdepth 3 -type f
```

Replace `/boot/efi` with the actual ESP mount point if necessary.

### 🖆 Update systemd-boot

On supported versions:

```bash
sudo bootctl update
```

This updates the installed systemd-boot executable when an update is available.

It does not automatically guarantee that every custom boot entry or kernel image is correctly maintained.

# 🗁 Manage systemd-boot

### 🖆 List Boot Entries

```bash
bootctl list
```

This displays discovered boot entries and their identifiers.

### 🖆 Inspect the Current Boot Entry

```bash
bootctl status
```

The output identifies the current boot entry when the firmware and boot manager expose the relevant information.

### 🖆 Select a Boot Entry for the Next Restart

Use:

```bash
sudo bootctl set-oneshot linux.conf
```

This requests a one-time boot into the selected entry.

The entry identifier must match an available boot entry.

### 🖆 Change the Default Boot Entry

Use:

```bash
sudo bootctl set-default linux.conf
```

This changes the persistent default boot entry.

Check the result:

```bash
bootctl status
```

### 🖆 Remove a Custom Boot Entry

If you created a custom entry and no longer need it:

```bash
sudo rm /boot/efi/loader/entries/custom-linux.conf
```

Use the actual ESP mount point.

Do not remove entries supplied by the distribution unless you understand their purpose and have another working boot option.

# 🗁 Understand Secure Boot with systemd-boot

### 🖆 Secure Boot Overview

Secure Boot is a UEFI feature that verifies signatures on boot applications before executing them.

systemd-boot can participate in Secure Boot workflows when the bootloader and subsequent boot components are appropriately signed and trusted.

### 🖆 Understand the Boot Chain

A simplified signed boot chain:

```text
UEFI Firmware
      |
      v
Trusted systemd-boot EFI Application
      |
      v
Signed Unified Kernel Image
      |
      v
Linux Kernel
      |
      v
Operating System
```

The exact verification process depends on firmware policy, enrolled keys, and the boot components used.

### 🖆 Check Secure Boot Status

Install `mokutil` if required:

```bash
sudo apt install mokutil
```

Check:

```bash
mokutil --sb-state
```

Possible output:

```text
SecureBoot enabled
```

or:

```text
SecureBoot disabled
```

### 🖆 Understand Unified Kernel Images

A UKI combines the kernel and related boot components into one EFI executable.

This can simplify Secure Boot configuration because the boot image can be signed as a single artifact.

UKIs are commonly generated using tools such as `ukify` or distribution-specific kernel packaging workflows.

# 🗁 Troubleshoot systemd-boot

### 🖆 Problem: systemd-boot Is Not Detected

Possible causes:

* The system was installed in Legacy BIOS mode.
* The EFI System Partition is not mounted.
* The bootloader was not installed correctly.
* The firmware boot entry is missing.
* The ESP has an incorrect filesystem or partition type.

Inspect the boot environment:

```bash
bootctl status
```

Inspect partitions:

```bash
lsblk -f
```

Check UEFI mode:

```bash
test -d /sys/firmware/efi && echo UEFI || echo Legacy
```

### 🖆 Problem: Boot Menu Has No Linux Entry

Check discovered entries:

```bash
bootctl list
```

Inspect the entries directory:

```bash
sudo ls -lah /boot/efi/loader/entries/
```

Inspect kernel and initramfs files:

```bash
sudo ls -lah /boot/
```

Confirm that the entry references valid files and the correct root filesystem UUID.

### 🖆 Problem: Kernel Cannot Find Root Filesystem

A boot failure may report that the root filesystem cannot be found.

Inspect the root filesystem UUID:

```bash
sudo blkid
```

Check the boot entry:

```bash
sudo cat /boot/efi/loader/entries/linux.conf
```

Verify the `options` line:

```ini
options root=UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx rw
```

Replace the placeholder with the actual UUID.

### 🖆 Problem: systemd-boot Does Not Load the Kernel

Possible causes:

* Incorrect kernel path.
* Missing kernel image.
* Incorrect ESP mount point.
* Unsupported filesystem arrangement.
* Invalid boot entry syntax.

Inspect the entry:

```bash
sudo cat /boot/efi/loader/entries/linux.conf
```

Check whether the referenced files exist.

### 🖆 Problem: Firmware Does Not Show systemd-boot

Inspect UEFI boot entries:

```bash
sudo efibootmgr -v
```

Check whether a systemd-boot entry exists.

Inspect the EFI System Partition:

```bash
sudo find /boot/efi/EFI -maxdepth 3 -type f
```

If necessary, reinstall systemd-boot from a correctly booted UEFI environment:

```bash
sudo bootctl install
```

### 🖆 Problem: Secure Boot Rejects a Boot Component

Possible causes:

* Unsigned bootloader.
* Untrusted signing key.
* Unsigned kernel or UKI.
* Firmware Secure Boot policy mismatch.

Inspect Secure Boot state:

```bash
mokutil --sb-state
```

Review the distribution's Secure Boot documentation and signing workflow before changing firmware settings.

# 🗁 Practical Exercises

### 🖆 Exercise: Check UEFI Boot Mode

Run:

```bash
test -d /sys/firmware/efi && echo UEFI || echo Legacy
```

Record the result.

### 🖆 Exercise: Inspect systemd-boot

Run:

```bash
bootctl status
```

Identify:

* Firmware information.
* Bootloader information.
* Current boot entry.
* EFI System Partition.

### 🖆 Exercise: List Boot Entries

Run:

```bash
bootctl list
```

Identify the available Linux and other operating-system entries.

### 🖆 Exercise: Inspect loader.conf

On a system using systemd-boot, inspect:

```bash
sudo cat /boot/efi/loader/loader.conf
```

Identify the default entry and timeout.

### 🖆 Exercise: Inspect Boot Entry Files

Run:

```bash
sudo find /boot/efi/loader/entries -type f
```

Inspect an entry:

```bash
sudo cat /boot/efi/loader/entries/linux.conf
```

Identify the kernel, initramfs, and root filesystem parameters.

### 🖆 Exercise: Test a One-Time Boot Entry

On a test system with multiple valid entries:

```bash
sudo bootctl set-oneshot linux.conf
```

Restart and observe the selected entry.

Use an existing valid entry identifier rather than the example if your system uses a different name.

### 🖆 Exercise: Compare GRUB and systemd-boot

Document the differences between:

* Firmware compatibility.
* Boot entry configuration.
* Kernel loading.
* Filesystem support.
* Secure Boot integration.
* Customization.

Perform installation experiments only in a disposable UEFI virtual machine.

# 🗁 Knowledge Check

1. What is systemd-boot?
2. What was systemd-boot previously called?
3. Does systemd-boot support legacy BIOS?
4. What is the purpose of the EFI System Partition?
5. Where is `loader.conf` stored?
6. What is the purpose of the `entries` directory?
7. What is a Type #1 boot entry?
8. What is a Unified Kernel Image?
9. What does `bootctl status` display?
10. How do you list available boot entries?
11. How do you change the default boot entry?
12. What does `bootctl set-oneshot` do?
13. How do you install systemd-boot?
14. How does systemd-boot differ from GRUB?
15. How can Secure Boot be used with systemd-boot?
16. What can cause Linux entries to disappear from the boot menu?
17. Why must kernel and initramfs paths be accessible to the boot manager?

# 🗁 Key Takeaways

* systemd-boot is a lightweight UEFI boot manager.
* It does not support legacy BIOS booting.
* It uses the EFI System Partition to store bootloader files and configuration.
* `loader.conf` controls global boot menu behavior.
* Type #1 entries are text configuration files.
* Type #2 entries are Unified Kernel Images.
* `bootctl status` displays boot manager information.
* `bootctl list` displays available boot entries.
* `bootctl set-default` changes the persistent default entry.
* `bootctl set-oneshot` selects an entry for the next boot.
* `bootctl install` installs systemd-boot.
* Secure Boot requires appropriately signed and trusted boot components.

# 🗁 Further Reading

* [systemd-boot Manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-boot.html)
* [bootctl Manual](https://www.freedesktop.org/software/systemd/man/latest/bootctl.html)
* [Loader Specification](https://uapi-group.org/specifications/specs/boot_loader_specification/)
* [Boot Loader Interface](https://uapi-group.org/specifications/specs/boot_loader_interface/)
* [Unified Kernel Image Specification](https://uapi-group.org/specifications/specs/unified_kernel_image/)
* [UEFI Specifications](https://uefi.org/specifications)
