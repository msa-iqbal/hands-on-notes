# GRUB Bootloader

GRUB (GRand Unified Bootloader) is a widely used bootloader for Linux systems. It loads the Linux kernel into memory, provides kernel boot parameters, and allows users to select an operating system or kernel version during startup.

GRUB is commonly used by Ubuntu, Debian, Fedora, and many other Linux distributions.

Its main responsibilities include:

* Loading the Linux kernel.
* Loading the initial RAM filesystem (initramfs).
* Passing boot parameters to the kernel.
* Providing a boot menu.
* Supporting multiple operating systems.
* Offering recovery and troubleshooting options.

# 🗁 Understand GRUB Architecture

### 🖆 GRUB Boot Sequence

A simplified GRUB boot sequence:

```text
BIOS / UEFI Firmware
        |
        v
GRUB Bootloader
        |
        v
GRUB Configuration
        |
        v
Display Boot Menu
        |
        v
Select Kernel
        |
        v
Load Kernel and Initramfs
        |
        v
Pass Kernel Parameters
        |
        v
Start Linux Kernel
```

### 🖆 GRUB Components

| Component | Responsibility |
|---|---|
| GRUB firmware code | Starts the bootloader |
| GRUB core image | Provides core bootloader functionality |
| GRUB modules | Provide filesystem, partition, and other features |
| GRUB configuration | Defines boot menu entries and settings |
| Kernel image | Linux operating-system kernel |
| Initramfs image | Temporary early-userspace filesystem |

### 🖆 GRUB Installation Locations

The installation location depends on the firmware boot mode.

**Legacy BIOS systems**

GRUB is commonly installed into the disk's boot area, with additional GRUB files stored under `/boot/grub/`.

**UEFI systems**

GRUB is commonly installed as an EFI executable inside the EFI System Partition.

Example Ubuntu paths:

```text
/boot/efi/EFI/ubuntu/
├── grubx64.efi
├── shimx64.efi
└── mmx64.efi
```

The exact files depend on the architecture, Secure Boot configuration, and distribution.

# 🗁 Inspect GRUB Configuration

### 🖆 Main GRUB Configuration Directory

On Ubuntu and Debian:

```bash
ls -lah /etc/default/grub
```

The primary user-managed configuration file is:

```text
/etc/default/grub
```

Generated GRUB configuration is normally stored at:

```text
/boot/grub/grub.cfg
```

### 🖆 Inspect the Main Configuration

```bash
sudo nano /etc/default/grub
```

A typical configuration may contain:

```bash
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=0
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
GRUB_CMDLINE_LINUX=""
```

The actual configuration varies by distribution and installation.

### 🖆 Understand Important GRUB Variables

| Variable | Purpose |
|---|---|
| `GRUB_DEFAULT` | Selects the default boot menu entry |
| `GRUB_TIMEOUT` | Controls how long GRUB waits |
| `GRUB_TIMEOUT_STYLE` | Controls boot menu visibility behavior |
| `GRUB_CMDLINE_LINUX_DEFAULT` | Adds kernel parameters to normal boot entries |
| `GRUB_CMDLINE_LINUX` | Adds kernel parameters to Linux entries |
| `GRUB_DISABLE_RECOVERY` | Controls recovery entry generation |
| `GRUB_DISABLE_SUBMENU` | Controls submenu generation |

### 🖆 Understand GRUB_DEFAULT

The default value is commonly:

```bash
GRUB_DEFAULT=0
```

This selects the first menu entry.

To select the second entry:

```bash
GRUB_DEFAULT=1
```

GRUB menu indexes start at zero.

You can also select an entry by its menu title or submenu path, depending on the generated configuration.

### 🖆 Understand GRUB_TIMEOUT

Set a five-second menu timeout:

```bash
GRUB_TIMEOUT=5
```

Hide the menu while retaining a timeout:

```bash
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=5
```

Display the menu:

```bash
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
```

A timeout of `0` can cause immediate boot, while `-1` can wait indefinitely for a selection.

# 🗁 Customize the GRUB Boot Menu

### 🖆 Display the GRUB Menu

Edit the configuration:

```bash
sudo nano /etc/default/grub
```

Set:

```bash
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
```

Save the file.

Regenerate the configuration:

```bash
sudo update-grub
```

Restart the system:

```bash
sudo reboot
```

### 🖆 Change the Default Boot Entry

Set the default entry:

```bash
GRUB_DEFAULT=0
```

Or select another menu entry by its index:

```bash
GRUB_DEFAULT=1
```

Apply the configuration:

```bash
sudo update-grub
```

### 🖆 Show Advanced Boot Options

GRUB commonly provides an advanced options submenu containing:

* Previously installed kernels.
* Recovery-mode entries.
* Additional boot configurations.

The submenu is generally generated automatically when multiple kernel versions or recovery entries are available.

### 🖆 Disable Recovery Menu Entries

On Ubuntu and Debian, edit:

```bash
sudo nano /etc/default/grub
```

Add or modify:

```bash
GRUB_DISABLE_RECOVERY=true
```

Regenerate the configuration:

```bash
sudo update-grub
```

This disables generated recovery entries. It does not replace proper recovery planning.

# 🗁 Understand Kernel Boot Parameters

### 🖆 What Are Kernel Parameters?

Kernel parameters are options passed by the bootloader to the Linux kernel during startup.

They influence how the kernel initializes hardware, mounts filesystems, and configures certain operating-system features.

### 🖆 Common Kernel Parameters

| Parameter | Description |
|---|---|
| `quiet` | Reduces boot messages |
| `splash` | Enables graphical boot presentation when supported |
| `ro` | Requests a read-only root mount initially |
| `rw` | Requests a read-write root mount |
| `root=` | Specifies the root filesystem |
| `nomodeset` | Disables kernel mode-setting for graphics |
| `systemd.unit=` | Selects a systemd target or unit |
| `init=` | Specifies an alternative initial userspace program |

### 🖆 Add a Kernel Parameter

Edit:

```bash
sudo nano /etc/default/grub
```

Find:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

Add a parameter:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nomodeset"
```

Regenerate GRUB:

```bash
sudo update-grub
```

Restart:

```bash
sudo reboot
```

Only add parameters when you understand their purpose and have a specific troubleshooting or configuration requirement.

### 🖆 Temporarily Edit Kernel Parameters

You can test a parameter without permanently changing the GRUB configuration.

1. Open the GRUB menu during startup.
2. Select the desired Linux boot entry.
3. Press `e` to edit the entry.
4. Locate the line beginning with `linux`.
5. Add or modify the required parameter.
6. Press `Ctrl + X` or `F10` to boot.

The exact key behavior depends on the GRUB version and firmware environment.

Changes made this way generally apply only to that boot attempt.

### 🖆 Inspect Active Kernel Parameters

After Linux starts:

```bash
cat /proc/cmdline
```

This displays the parameters passed to the running kernel.

# 🗁 Update GRUB Configuration

### 🖆 Why Update GRUB?

When you modify `/etc/default/grub` or install another kernel, the generated boot menu may need to be updated.

On Ubuntu and Debian:

```bash
sudo update-grub
```

This command regenerates:

```text
/boot/grub/grub.cfg
```

### 🖆 Understand update-grub

`update-grub` is a distribution-provided wrapper around GRUB configuration generation.

It commonly performs tasks such as:

* Reading `/etc/default/grub`.
* Processing scripts under `/etc/grub.d/`.
* Detecting installed Linux kernels.
* Detecting supported operating systems.
* Generating boot menu entries.
* Writing the generated configuration.

### 🖆 Inspect Generated GRUB Configuration

```bash
sudo less /boot/grub/grub.cfg
```

Search for Linux menu entries:

```bash
grep -n "menuentry" /boot/grub/grub.cfg
```

Do not normally edit `grub.cfg` directly. Changes can be overwritten the next time the configuration is regenerated.

# 🗁 Understand GRUB Scripts

### 🖆 The /etc/grub.d Directory

GRUB configuration is assembled using scripts stored under:

```text
/etc/grub.d/
```

Inspect the directory:

```bash
ls -lah /etc/grub.d/
```

Common scripts include:

| Script | Purpose |
|---|---|
| `00_header` | Generates the GRUB configuration header |
| `05_debian_theme` | Configures the Debian or Ubuntu theme |
| `10_linux` | Generates Linux boot entries |
| `20_linux_xen` | Generates Xen-related entries when applicable |
| `30_os-prober` | Detects other operating systems when enabled |
| `40_custom` | Provides a location for custom boot entries |

The exact scripts depend on the distribution and installed packages.

### 🖆 Custom GRUB Entries

You can add custom menu entries through:

```bash
sudo nano /etc/grub.d/40_custom
```

Example structure:

```bash
menuentry "Custom Linux Entry" {
    echo "Custom boot entry selected"
}
```

This is only a demonstration of GRUB menu syntax, not a functional Linux boot entry. A real entry must specify the correct kernel, root filesystem, and initramfs paths.

After modifying the script:

```bash
sudo update-grub
```

# 🗁 Understand UEFI and GRUB

### 🖆 EFI System Partition

The EFI System Partition (ESP) stores UEFI boot applications.

It normally uses FAT32 and is mounted at:

```text
/boot/efi
```

Inspect it:

```bash
findmnt /boot/efi
```

Display its files:

```bash
sudo ls -lah /boot/efi/EFI/
```

### 🖆 Inspect UEFI Boot Entries

Install the required tool:

```bash
sudo apt install efibootmgr
```

Display boot entries:

```bash
sudo efibootmgr -v
```

Example:

```text
BootCurrent: 0001
BootOrder: 0001,0002
Boot0001* ubuntu
Boot0002* UEFI USB Device
```

### 🖆 Understand BootOrder

`BootOrder` defines the preferred order in which firmware attempts boot entries.

For example:

```text
BootOrder: 0001,0002,0003
```

The firmware tries entry `0001` first, followed by `0002` and `0003`, subject to firmware behavior and boot availability.

### 🖆 Change UEFI Boot Order

First inspect the current entries:

```bash
sudo efibootmgr
```

Suppose the entries are:

```text
Boot0001* ubuntu
Boot0002* UEFI USB Device
Boot0003* UEFI Network
```

Set the boot order:

```bash
sudo efibootmgr -o 0001,0002,0003
```

Use the actual boot identifiers from your machine.

Changing firmware boot entries is separate from changing the default GRUB menu entry.

# 🗁 Install and Repair GRUB

### 🖆 Identify the Boot Environment

Check firmware mode:

```bash
if [ -d /sys/firmware/efi ]; then
    echo "UEFI"
else
    echo "Legacy BIOS"
fi
```

Inspect disks and partitions:

```bash
lsblk -f
```

Identify the root partition and, for UEFI, the EFI System Partition.

### 🖆 Install GRUB on a BIOS System

For a typical BIOS installation, GRUB is installed to the boot disk.

Example:

```bash
sudo grub-install /dev/sda
```

Replace `/dev/sda` with the correct boot disk.

Do not substitute a partition such as `/dev/sda1` when the intended target is the whole disk.

### 🖆 Install GRUB on a UEFI System

For a typical x86-64 Ubuntu installation with the EFI System Partition mounted at `/boot/efi`:

```bash
sudo grub-install \
  --target=x86_64-efi \
  --efi-directory=/boot/efi \
  --bootloader-id=ubuntu
```

Regenerate the configuration:

```bash
sudo update-grub
```

The exact target and options depend on the CPU architecture, distribution, Secure Boot configuration, and firmware environment.

### 🖆 Reinstall GRUB from a Live USB

A Linux live environment can help repair a damaged GRUB installation.

First identify the installed system partitions:

```bash
lsblk -f
```

Example layout:

```text
/dev/sda1    vfat    EFI System Partition
/dev/sda2    ext4    Linux root filesystem
```

Mount the root filesystem:

```bash
sudo mount /dev/sda2 /mnt
```

For a UEFI installation, mount the EFI System Partition:

```bash
sudo mount /dev/sda1 /mnt/boot/efi
```

If the installed system has separate `/boot`, `/var`, or other required partitions, mount them at their corresponding locations under `/mnt` as well.

Prepare the chroot environment:

```bash
for dir in /dev /dev/pts /proc /sys /run; do
    sudo mount --bind "$dir" "/mnt$dir"
done
```

Enter the installed system:

```bash
sudo chroot /mnt
```

For UEFI:

```bash
grub-install \
  --target=x86_64-efi \
  --efi-directory=/boot/efi \
  --bootloader-id=ubuntu
```

For BIOS, use the actual boot disk:

```bash
grub-install /dev/sda
```

Regenerate the configuration:

```bash
update-grub
```

Exit the chroot:

```bash
exit
```

Unmount the filesystems:

```bash
sudo umount -R /mnt
```

Restart:

```bash
sudo reboot
```

This procedure must match the installed system's actual partition layout and boot mode. For encrypted or LVM-based installations, activate and mount the required storage volumes before entering the chroot.

# 🗁 Understand Secure Boot

### 🖆 What Is Secure Boot?

Secure Boot is a UEFI security feature that verifies boot applications against trusted cryptographic signatures.

Its purpose is to prevent unauthorized or untrusted boot components from executing during startup.

### 🖆 Secure Boot and Linux

Linux distributions may support Secure Boot through signed boot components.

A typical Ubuntu Secure Boot chain may involve:

```text
UEFI Firmware
     |
     v
Microsoft-signed shim
     |
     v
Distribution-signed GRUB
     |
     v
Signed Linux Kernel
     |
     v
Linux Operating System
```

The exact chain depends on the distribution and configuration.

### 🖆 Check Secure Boot Status

Install `mokutil` if necessary:

```bash
sudo apt install mokutil
```

Check Secure Boot:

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

### 🖆 Machine Owner Key

Machine Owner Keys (MOKs) allow administrators to enroll trusted certificates for certain Secure Boot workflows.

Display enrolled keys:

```bash
mokutil --list-enrolled
```

The key enrollment process normally involves firmware-level confirmation during a subsequent restart.

# 🗁 GRUB Troubleshooting

### 🖆 Problem: GRUB Rescue Prompt

A damaged or incomplete GRUB installation may display:

```text
grub rescue>
```

Possible causes:

* Missing GRUB modules.
* Incorrect boot partition.
* Changed partition layout.
* Damaged filesystem.
* Incorrect GRUB installation.

Inspect available partitions from the GRUB prompt:

```text
ls
```

Inspect a partition:

```text
ls (hd0,gpt1)/
```

GRUB device names and partition identifiers may differ from Linux device names.

For a complete repair, boot from a suitable live USB and reinstall GRUB after identifying the correct partitions.

### 🖆 Problem: GRUB Menu Does Not Appear

Possible causes:

* Hidden menu configuration.
* Zero-second timeout.
* Firmware booting another bootloader.
* Incorrect UEFI boot entry.
* GRUB configuration problems.

Edit:

```bash
sudo nano /etc/default/grub
```

Set:

```bash
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
```

Regenerate:

```bash
sudo update-grub
```

### 🖆 Problem: GRUB Does Not Detect Windows

On Ubuntu and Debian, `os-prober` may be needed to detect other installed operating systems.

Install it:

```bash
sudo apt install os-prober
```

Check whether it detects another operating system:

```bash
sudo os-prober
```

If detection is disabled, inspect:

```bash
sudo nano /etc/default/grub
```

Set:

```bash
GRUB_DISABLE_OS_PROBER=false
```

Regenerate the configuration:

```bash
sudo update-grub
```

For reliable dual-boot detection, both operating systems should normally be installed in compatible firmware boot modes.

### 🖆 Problem: GRUB Configuration Does Not Update

Run:

```bash
sudo update-grub
```

Inspect generated menu entries:

```bash
grep -n "menuentry" /boot/grub/grub.cfg
```

Check available kernel images:

```bash
ls -lh /boot/vmlinuz-*
```

Inspect GRUB-related errors:

```bash
sudo journalctl -b | grep -i grub
```

### 🖆 Problem: System Boots into the Wrong Kernel

Inspect installed kernels:

```bash
ls -lh /boot/vmlinuz-*
```

Inspect GRUB menu entries:

```bash
grep -n "menuentry" /boot/grub/grub.cfg
```

Change the default entry through `/etc/default/grub`, or select the desired kernel from the GRUB menu.

Regenerate the configuration after changing persistent settings.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect GRUB Configuration

Run:

```bash
cat /etc/default/grub
```

Identify:

* Default boot entry.
* Menu timeout.
* Kernel command-line parameters.
* Recovery entry configuration.

### 🖆 Exercise: Display GRUB Menu Entries

Run:

```bash
grep -n "menuentry" /boot/grub/grub.cfg
```

Identify the normal Linux entry and any recovery entries.

### 🖆 Exercise: Change the Boot Menu Timeout

Edit:

```bash
sudo nano /etc/default/grub
```

Set:

```bash
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
```

Apply:

```bash
sudo update-grub
```

Restart and observe the boot menu.

### 🖆 Exercise: Inspect Kernel Parameters

Run:

```bash
cat /proc/cmdline
```

Identify the parameters passed to the running kernel.

### 🖆 Exercise: Inspect UEFI Boot Entries

Run:

```bash
sudo efibootmgr -v
```

Record the current boot entry and boot order.

This exercise applies only to UEFI-booted systems.

### 🖆 Exercise: Inspect Secure Boot

Run:

```bash
mokutil --sb-state
```

Record whether Secure Boot is enabled or disabled.

### 🖆 Exercise: Explore GRUB Recovery

Using a disposable virtual machine:

1. Open the GRUB menu.
2. Select Advanced options.
3. Inspect available kernel versions.
4. Identify the recovery-mode entry.
5. Return to the normal boot entry.

Do not modify the production bootloader as part of this exercise.

# 🗁 Knowledge Check

1. What is GRUB?
2. What are the main responsibilities of a bootloader?
3. Where is the main GRUB configuration file on Ubuntu?
4. What is the purpose of `/boot/grub/grub.cfg`?
5. Why should `grub.cfg` generally not be edited directly?
6. What does `GRUB_DEFAULT=0` mean?
7. How do you display the GRUB menu during startup?
8. What is the purpose of `GRUB_TIMEOUT`?
9. What are kernel boot parameters?
10. What does `update-grub` do?
11. What is the purpose of `/etc/grub.d/`?
12. Where are UEFI boot applications stored?
13. How can you inspect UEFI boot entries?
14. What is Secure Boot?
15. What is the purpose of a Machine Owner Key?
16. What can cause the `grub rescue>` prompt?
17. How can GRUB be reinstalled from a live USB?

# 🗁 Key Takeaways

* GRUB is a bootloader commonly used by Linux distributions.
* It loads the Linux kernel and initramfs.
* `/etc/default/grub` contains user-managed GRUB settings on Ubuntu and Debian.
* `/etc/grub.d/` contains scripts used to generate the boot configuration.
* `/boot/grub/grub.cfg` is the generated GRUB configuration.
* `update-grub` regenerates the boot menu.
* Kernel parameters influence Linux startup behavior.
* UEFI systems store boot applications on the EFI System Partition.
* `efibootmgr` manages UEFI firmware boot entries.
* Secure Boot verifies trusted boot components.
* A live USB can provide an environment for repairing a damaged GRUB installation.

# 🗁 Further Reading

* [GNU GRUB Manual](https://www.gnu.org/software/grub/manual/)
* [Ubuntu GRUB Documentation](https://help.ubuntu.com/community/Grub2)
* [UEFI Specifications](https://uefi.org/specifications)
* [Linux Kernel Parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)
* [efibootmgr Manual](https://manpages.ubuntu.com/manpages/latest/en/man8/efibootmgr.8.html)
* [Secure Boot Documentation](https://wiki.ubuntu.com/UEFI/SecureBoot)
