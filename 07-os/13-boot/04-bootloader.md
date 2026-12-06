# Bootloader

A bootloader is a software component responsible for loading an operating system kernel and transferring execution to it.

It operates between system firmware and the operating system kernel. After firmware initializes hardware and selects a boot device, the bootloader prepares the operating system for startup.

Bootloaders are essential for operating system installation, multi-boot environments, recovery systems, and kernel management.

# 🗁 Bootloader Fundamentals

### 🖆 What Is a Bootloader?

A bootloader is a program that loads an operating system or another executable environment into memory and starts its execution.

Its main responsibilities include:

* Locating the operating system kernel.
* Loading the kernel into memory.
* Loading the initial RAM filesystem.
* Passing kernel command-line parameters.
* Providing operating system selection.
* Supporting recovery and alternative boot entries.
* Transferring control to the kernel.

### 🖆 Bootloader Position in the Boot Process

```mermaid
flowchart TD
    A["Power On"] --> B["BIOS or UEFI Firmware"]
    B --> C["Boot Device Selection"]
    C --> D["Bootloader"]
    D --> E["Load Kernel"]
    D --> F["Load Initramfs"]
    E --> G["Kernel Startup"]
    F --> G
    G --> H["System Initialization"]
    H --> I["Login Environment"]
```

### 🖆 Bootloader Responsibilities

| Responsibility | Description |
|---|---|
| Kernel loading | Loads the operating system kernel |
| Initramfs loading | Loads temporary early userspace |
| Boot selection | Provides operating system choices |
| Kernel parameters | Passes startup configuration |
| Recovery support | Starts recovery or maintenance environments |
| Multi-boot | Supports multiple operating systems |
| Boot management | Provides configurable boot entries |

# 🗁 Bootloader Architecture

### 🖆 Firmware and Bootloader Interaction

The bootloader is started by firmware.

In legacy BIOS systems, firmware commonly loads initial boot code from a selected disk.

In UEFI systems, firmware loads an EFI application from an EFI System Partition or another supported location.

The bootloader then locates the required operating system components.

### 🖆 BIOS Bootloader Architecture

A traditional BIOS boot sequence may involve multiple stages.

```mermaid
flowchart TD
    A["BIOS Firmware"] --> B["MBR Boot Code"]
    B --> C["Embedded Bootloader Code"]
    C --> D["Bootloader Modules"]
    D --> E["Bootloader Configuration"]
    E --> F["Kernel and Initramfs"]
    F --> G["Operating System"]
```

The exact number and structure of stages depend on the bootloader.

### 🖆 UEFI Bootloader Architecture

UEFI firmware executes an EFI application.

A typical Linux boot sequence:

```mermaid
flowchart TD
    A["UEFI Firmware"] --> B["UEFI Boot Manager"]
    B --> C["EFI System Partition"]
    C --> D["GRUB EFI Application"]
    D --> E["GRUB Configuration"]
    E --> F["Linux Kernel"]
    E --> G["Initramfs"]
    F --> H["Kernel Initialization"]
    G --> H
```

The bootloader can also be a simpler EFI application such as systemd-boot.

# 🗁 Types of Bootloaders

### 🖆 GRUB

GRUB stands for GRand Unified Bootloader.

It is a widely used bootloader in Linux distributions.

Features include:

* Support for BIOS and UEFI booting.
* Multiple operating system entries.
* Kernel selection.
* Kernel command-line configuration.
* Recovery options.
* Filesystem support.
* Modular architecture.

### 🖆 systemd-boot

systemd-boot is a lightweight UEFI boot manager.

It provides a simple interface for selecting EFI applications and operating system entries.

Characteristics include:

* UEFI-only operation.
* Simple configuration.
* EFI System Partition integration.
* Support for multiple boot entries.
* Support for Linux kernel and initramfs loading.

### 🖆 Windows Boot Manager

Windows Boot Manager is Microsoft's boot management component.

It is commonly used with Windows installations on UEFI systems.

It works with the Windows Boot Configuration Data (BCD) store to determine available boot options.

### 🖆 U-Boot

U-Boot stands for Universal Boot Loader.

It is widely used in embedded systems and development boards.

Its capabilities include:

* Hardware initialization support.
* Loading kernels from storage.
* Network booting.
* Device tree loading.
* Boot command execution.
* Embedded system startup.

# 🗁 GRUB Bootloader

### 🖆 What Is GRUB?

GRUB is a powerful bootloader commonly used by Linux distributions.

It can load Linux kernels, provide boot menus, support multiple operating systems, and pass configuration parameters to the kernel.

### 🖆 GRUB Architecture

GRUB has different components depending on the boot environment.

Common components include:

| Component | Purpose |
|---|---|
| Boot code | Starts the GRUB loading process |
| Core image | Provides essential GRUB functionality |
| Modules | Extend filesystem and device support |
| Configuration | Defines boot menu entries |
| Kernel loader | Loads the selected kernel |
| Initramfs loader | Loads the initial RAM filesystem |

### 🖆 GRUB Configuration Files

Common configuration locations include:

```text
/etc/default/grub
/etc/grub.d/
/boot/grub/grub.cfg
/boot/grub2/grub.cfg
```

The generated configuration path varies by distribution.

### 🖆 Inspect GRUB Configuration

Read the main configuration:

```bash
cat /etc/default/grub
```

Inspect configuration scripts:

```bash
ls -l /etc/grub.d/
```

Inspect the generated configuration:

```bash
less /boot/grub/grub.cfg
```

### 🖆 Update GRUB Configuration

On Debian and Ubuntu-based distributions:

```bash
sudo update-grub
```

On many Fedora, RHEL, and related systems:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

UEFI installations on some distributions use a different generated configuration path.

Always verify the distribution's bootloader configuration before regenerating files.

# 🗁 GRUB Menu Configuration

### 🖆 Default Boot Entry

The `GRUB_DEFAULT` setting controls which entry is selected by default.

Example:

```bash
GRUB_DEFAULT=0
```

The first menu entry is commonly represented by index `0`.

### 🖆 Boot Menu Timeout

The `GRUB_TIMEOUT` setting controls how long the boot menu waits before starting the default entry.

Example:

```bash
GRUB_TIMEOUT=5
```

### 🖆 Kernel Command-Line Parameters

The `GRUB_CMDLINE_LINUX` and `GRUB_CMDLINE_LINUX_DEFAULT` settings define kernel command-line parameters.

Example:

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

These parameters are passed to the kernel through the bootloader.

### 🖆 Regenerate the Configuration

After changing `/etc/default/grub`, regenerate the configuration using the distribution-specific command.

For Debian and Ubuntu-based systems:

```bash
sudo update-grub
```

# 🗁 Kernel and Initramfs Loading

### 🖆 Kernel Loading

The bootloader locates the selected kernel image and loads it into memory.

Common Linux kernel image paths include:

```text
/boot/vmlinuz
/boot/vmlinuz-<version>
```

The exact filenames depend on the distribution.

### 🖆 Initramfs Loading

The bootloader also loads an initial RAM filesystem when required.

Common filenames include:

```text
/boot/initrd.img-<version>
/boot/initramfs-<version>.img
```

The initramfs provides the early userspace environment needed to prepare the actual root filesystem.

### 🖆 Passing Kernel Parameters

The bootloader passes parameters to the kernel.

Example:

```text
root=UUID=<filesystem-uuid> ro quiet
```

These parameters can define the root filesystem, startup behavior, and debugging options.

### 🖆 Transfer of Control

After loading the required components and preparing the execution environment, the bootloader transfers control to the kernel entry point.

The kernel then begins its initialization process.

# 🗁 Multi-Boot Configuration

### 🖆 What Is Multi-Boot?

Multi-boot allows a computer to contain multiple operating systems or operating system installations.

A bootloader can provide a menu that allows users to select which system to start.

Examples include:

* Linux and Windows.
* Multiple Linux distributions.
* Different Linux kernel versions.
* Recovery environments.

### 🖆 GRUB Multi-Boot Menu

A simplified GRUB menu configuration may look like:

```text
menuentry "Linux" {
    linux /vmlinuz root=UUID=<filesystem-uuid> ro
    initrd /initrd.img
}

menuentry "Recovery Environment" {
    linux /vmlinuz root=UUID=<filesystem-uuid> single
    initrd /initrd.img
}
```

This is an illustrative configuration. Real entries must use valid paths, identifiers, and kernel parameters.

### 🖆 Inspect Available Boot Entries

Display the generated GRUB configuration:

```bash
grep -E "^menuentry " /boot/grub/grub.cfg
```

The configuration path may differ on some distributions.

# 🗁 UEFI Bootloader Management

### 🖆 EFI Bootloader Files

UEFI bootloaders are commonly stored in the EFI System Partition.

Example:

```text
EFI/
├── BOOT/
│   └── BOOTX64.EFI
├── ubuntu/
│   ├── shimx64.efi
│   └── grubx64.efi
└── fedora/
    └── grubx64.efi
```

The exact directory structure depends on the operating system and bootloader installation.

### 🖆 Inspect UEFI Boot Entries

Use `efibootmgr`:

```bash
sudo efibootmgr -v
```

This displays:

* Boot entry identifiers.
* Boot descriptions.
* EFI executable paths.
* Boot order.
* Current boot entry.

### 🖆 Change UEFI Boot Order

Example:

```bash
sudo efibootmgr -o 0001,0002,0003
```

This updates the firmware boot order using existing entry identifiers.

### 🖆 Configure One-Time Boot

Example:

```bash
sudo efibootmgr -n 0002
```

This requests that the firmware use a particular entry on the next boot.

# 🗁 Bootloader Recovery

### 🖆 Common Bootloader Problems

Common problems include:

* Missing bootloader files.
* Corrupted boot configuration.
* Incorrect boot entry.
* Missing EFI System Partition.
* Incorrect disk references.
* Failed bootloader installation.
* Invalid kernel or initramfs paths.

### 🖆 Inspect Boot Partitions

Display storage devices:

```bash
lsblk -f
```

Display mounted filesystems:

```bash
findmnt
```

Inspect the EFI System Partition:

```bash
findmnt /boot/efi
```

Inspect boot files:

```bash
ls -lah /boot
```

### 🖆 Restore GRUB on BIOS Systems

A common recovery procedure from a Linux live environment involves:

1. Identify the installed Linux root partition.
2. Mount the installed root filesystem.
3. Mount required separate filesystems.
4. Prepare the recovery environment.
5. Install GRUB to the appropriate disk.
6. Regenerate the GRUB configuration.

A simplified example for an MBR-based installation:

```bash
sudo mount /dev/sda2 /mnt
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt
grub-install /dev/sda
update-grub
```

The partition and disk identifiers are examples. Systems with separate boot partitions or different storage layouts require additional mounting steps.

### 🖆 Restore GRUB on UEFI Systems

A typical UEFI recovery procedure involves:

1. Identify the root filesystem.
2. Identify the EFI System Partition.
3. Mount the installed system.
4. Mount the EFI System Partition at its correct mount point.
5. Enter the installed environment.
6. Reinstall the appropriate EFI bootloader files.
7. Regenerate the GRUB configuration.
8. Verify firmware boot entries.

A simplified Debian or Ubuntu-style example:

```bash
sudo mount /dev/sda2 /mnt
sudo mount /dev/sda1 /mnt/boot/efi
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo chroot /mnt
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
update-grub
```

The partition identifiers, EFI directory, architecture, and bootloader ID must match the installed system.

# 🗁 Bootloader Security

### 🖆 Secure Boot Integration

UEFI Secure Boot verifies the digital signatures of EFI applications before executing them.

Linux distributions may use signed shim and GRUB components to participate in the Secure Boot chain.

The bootloader must be compatible with the platform's configured trust databases.

### 🖆 Bootloader Password Protection

GRUB supports password protection for selected bootloader operations.

This can help prevent unauthorized users from modifying boot entries or accessing certain bootloader features.

A protected bootloader does not replace operating system authentication or disk encryption.

### 🖆 Bootloader Security Best Practices

* Protect physical access to the computer.
* Use Secure Boot when appropriate.
* Protect firmware configuration.
* Restrict unauthorized boot-device changes.
* Use full-disk encryption where required.
* Keep bootloader components updated.
* Protect recovery media.
* Avoid exposing sensitive kernel parameters.

# 🗁 Bootloader Troubleshooting

### 🖆 GRUB Rescue Prompt

A GRUB rescue prompt may appear when GRUB cannot locate required modules or configuration files.

Possible causes:

* Incorrect partition references.
* Missing bootloader modules.
* Damaged filesystem.
* Changed partition layout.
* Missing boot partition.

Investigation should begin by identifying the correct disk and partition layout.

### 🖆 Kernel Not Found

Possible causes:

* Kernel image was deleted.
* Incorrect boot partition.
* Invalid GRUB configuration.
* Kernel update failed.
* Filesystem mounting problem.

Inspect kernel images:

```bash
ls -lah /boot/vmlinuz*
```

Inspect initramfs images:

```bash
ls -lah /boot/initrd*
ls -lah /boot/initramfs*
```

### 🖆 Operating System Missing from GRUB Menu

Possible causes:

* Bootloader configuration is outdated.
* Another operating system was installed.
* OS detection is disabled.
* Required filesystem support is unavailable.

Regenerate the configuration using the appropriate distribution command.

### 🖆 UEFI Boot Entry Missing

Inspect entries:

```bash
sudo efibootmgr -v
```

Inspect EFI applications:

```bash
ls -R /boot/efi/EFI
```

Verify that the expected EFI executable exists and that the firmware can access the EFI System Partition.

# 🗁 Practical Bootloader Investigation

### 🖆 Inspect the Current Boot Environment

Check the kernel version:

```bash
uname -r
```

Inspect kernel parameters:

```bash
cat /proc/cmdline
```

Identify the firmware boot mode:

```bash
if [ -d /sys/firmware/efi ]; then
    echo "UEFI"
else
    echo "Legacy BIOS"
fi
```

### 🖆 Inspect GRUB Configuration

```bash
cat /etc/default/grub
```

```bash
ls -lah /etc/grub.d/
```

```bash
grep -E "^menuentry " /boot/grub/grub.cfg
```

### 🖆 Inspect UEFI Configuration

```bash
sudo efibootmgr -v
```

```bash
findmnt /boot/efi
```

```bash
ls -R /boot/efi/EFI
```

### 🖆 Inspect Boot Logs

```bash
journalctl -b
```

```bash
journalctl -k -b
```

These commands help identify bootloader configuration problems, missing kernel files, and early startup failures.

# 🗁 Summary

A bootloader is the software component that connects firmware initialization with operating system kernel startup.

Its main responsibilities include:

* Loading the kernel.
* Loading initramfs.
* Passing kernel parameters.
* Providing boot selection.
* Supporting multi-boot configurations.
* Supporting recovery environments.
* Transferring control to the operating system.

Common bootloaders include GRUB, systemd-boot, Windows Boot Manager, and U-Boot.

Understanding bootloader architecture is essential for operating system installation, boot recovery, kernel management, and system administration.

# 🗁 Further Learning

* [GNU GRUB Manual](https://www.gnu.org/software/grub/manual/)
* [systemd-boot Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-boot.html)
* [UEFI Specifications](https://uefi.org/specifications)
* [Linux Kernel Documentation](https://docs.kernel.org/)
* [U-Boot Documentation](https://docs.u-boot.org/)
