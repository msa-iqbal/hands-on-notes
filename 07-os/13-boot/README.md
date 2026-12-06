# Boot Process and System Startup

The boot process is the sequence of operations an operating system performs to initialize a computer and make it ready for use.

When a computer is powered on or restarted, firmware initializes hardware, identifies a bootable device, loads a bootloader, and transfers control to the operating system kernel.

The kernel then initializes system resources and starts the processes and services required for normal operation.

This section explains the complete boot process, BIOS, UEFI, bootloaders, kernel loading, and system initialization.

# 🗁 Boot Process Overview

### 🖆 What Is the Boot Process?

The boot process describes how a computer transitions from a powered-off or restarted state into a functioning operating system.

Major stages include:

1. Power-on and hardware initialization.
2. Firmware execution.
3. Hardware and boot-device detection.
4. Bootloader execution.
5. Kernel loading.
6. Kernel initialization.
7. Initial user-space process startup.
8. Service initialization.
9. Login or graphical session availability.

### 🖆 Boot Process Architecture

```mermaid
flowchart TD
    A["Power On"] --> B["Firmware Initialization"]
    B --> C["Hardware Detection"]
    C --> D["Boot Device Selection"]
    D --> E["Bootloader Execution"]
    E --> F["Kernel Loading"]
    F --> G["Kernel Initialization"]
    G --> H["Initramfs or Initrd"]
    H --> I["Root Filesystem Mount"]
    I --> J["Init System Startup"]
    J --> K["System Services"]
    K --> L["Login or Graphical Environment"]
```

### 🖆 Boot Process Responsibilities

| Component | Responsibility |
|---|---|
| Firmware | Initializes hardware and selects a boot device |
| BIOS or UEFI | Provides the platform firmware interface |
| Bootloader | Loads the operating system kernel |
| Kernel | Manages hardware and system resources |
| Initramfs | Provides temporary early userspace |
| Init system | Starts and manages system services |
| Login manager | Provides user authentication and sessions |

# 🗁 Firmware and Boot Modes

### 🖆 BIOS Boot Mode

BIOS is a traditional firmware interface used to initialize hardware and begin the boot process.

Its common characteristics include:

* Legacy firmware architecture.
* Master Boot Record-based booting.
* Boot code located in the first sector of a boot device.
* Limited native support for modern large disks.
* Legacy hardware initialization interfaces.

### 🖆 UEFI Boot Mode

UEFI is a modern firmware interface that replaces many limitations of traditional BIOS.

Its features include:

* GPT partitioning support.
* EFI System Partition.
* EFI executable boot applications.
* Secure Boot support.
* Firmware boot entries.
* More flexible boot-device management.

### 🖆 BIOS and UEFI Comparison

| Feature | BIOS | UEFI |
|---|---|---|
| Boot architecture | Legacy | Modern |
| Typical partition scheme | MBR | GPT |
| Boot mechanism | Boot sector | EFI executable |
| Boot management | Firmware boot order | Boot entries and boot manager |
| Secure Boot | Not native | Supported |
| Disk capacity support | Commonly limited by MBR | Supports large GPT disks |

# 🗁 Bootloader

### 🖆 What Is a Bootloader?

A bootloader is a program responsible for loading an operating system kernel into memory and transferring control to it.

Common bootloaders include:

* GRUB.
* systemd-boot.
* Windows Boot Manager.
* U-Boot.

### 🖆 GRUB

GRUB is a widely used bootloader in Linux systems.

Its responsibilities include:

* Selecting an operating system.
* Loading the kernel.
* Loading an initial RAM filesystem.
* Passing kernel parameters.
* Supporting multiple operating systems.

### 🖆 Bootloader Configuration

Common GRUB configuration locations include:

```text
/etc/default/grub
/etc/grub.d/
/boot/grub/
/boot/grub2/
```

The generated configuration file is commonly located at:

```text
/boot/grub/grub.cfg
```

On some distributions, the location differs.

# 🗁 Kernel Loading

### 🖆 Kernel Image

The bootloader loads the operating system kernel into memory.

For Linux, common kernel image filenames include:

```text
/boot/vmlinuz
/boot/vmlinuz-<version>
```

The exact filename depends on the distribution and kernel version.

### 🖆 Initramfs

Initramfs is a temporary root filesystem loaded into memory during early kernel initialization.

It provides the drivers, tools, and scripts needed to locate and mount the actual root filesystem.

### 🖆 Kernel Parameters

Bootloaders can pass parameters to the kernel.

Examples include:

```text
quiet
ro
root=/dev/sda2
loglevel=3
```

Kernel parameters influence initialization behavior, root filesystem selection, logging, and other kernel features.

# 🗁 System Initialization

### 🖆 What Is System Initialization?

After the kernel initializes its core components, it starts the first userspace process.

On many modern Linux distributions, this process is `systemd`.

The init system is responsible for:

* Starting system services.
* Managing dependencies.
* Mounting filesystems.
* Configuring devices.
* Managing system targets.
* Providing service supervision.
* Preparing the login environment.

### 🖆 systemd Boot Targets

Common systemd targets include:

| Target | Purpose |
|---|---|
| `poweroff.target` | Shut down the system |
| `rescue.target` | Single-user rescue environment |
| `multi-user.target` | Multi-user command-line environment |
| `graphical.target` | Graphical user environment |
| `reboot.target` | Restart the system |

Inspect the default target:

```bash
systemctl get-default
```

Inspect the current system state:

```bash
systemctl list-units --type=target
```

# 🗁 Boot Troubleshooting

### 🖆 Common Boot Problems

Common boot failures include:

* Firmware cannot detect a boot device.
* Invalid bootloader configuration.
* Missing or corrupted kernel image.
* Missing initramfs.
* Incorrect root filesystem configuration.
* Filesystem corruption.
* Failed system services.
* Kernel panic.

### 🖆 Boot Diagnostics

Useful Linux commands include:

```bash
journalctl -b
```

```bash
journalctl -b -1
```

```bash
systemctl --failed
```

```bash
dmesg
```

These commands help inspect current boot logs, previous boot logs, failed services, and kernel messages.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain the complete operating system boot sequence.
* Understand the responsibilities of system firmware.
* Compare BIOS and UEFI boot architectures.
* Explain the role of a bootloader.
* Understand how the kernel is loaded.
* Describe the purpose of initramfs.
* Explain early kernel and userspace initialization.
* Understand how systemd starts services and targets.
* Diagnose common operating system boot failures.

# 🗁 Section Roadmap

| File | Topic |
|---|---|
| `01-boot-process.md` | Complete boot sequence |
| `02-bios.md` | Legacy BIOS architecture |
| `03-uefi.md` | UEFI firmware architecture |
| `04-bootloader.md` | Bootloader operation and configuration |
| `05-kernel-loading.md` | Kernel loading and initialization |
| `06-system-initialization.md` | Init systems and userspace startup |
