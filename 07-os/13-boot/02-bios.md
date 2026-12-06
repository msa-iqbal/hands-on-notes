# BIOS (Basic Input/Output System)

BIOS (Basic Input/Output System) is traditional motherboard firmware responsible for initializing hardware and starting the boot process.

When a computer is powered on, the processor begins executing firmware instructions. BIOS performs initial hardware checks, configures essential devices, identifies bootable storage, and transfers execution to the boot code on the selected device.

BIOS is an important part of legacy PC architecture and provides the foundation for understanding how modern UEFI firmware evolved.

# 🗁 BIOS Fundamentals

### 🖆 What Is BIOS?

BIOS is firmware stored in non-volatile memory on a computer's motherboard.

Its primary responsibilities include:

* Initializing essential hardware.
* Performing Power-On Self-Test (POST).
* Detecting storage devices.
* Providing basic firmware configuration.
* Selecting a boot device.
* Loading initial boot code.
* Transferring execution to a bootloader.

BIOS operates before the operating system kernel is loaded.

### 🖆 BIOS Architecture

A traditional BIOS environment includes several components:

| Component | Responsibility |
|---|---|
| Firmware code | Implements startup routines |
| CMOS/RTC configuration | Stores firmware settings and clock information |
| POST | Performs startup hardware checks |
| BIOS setup utility | Allows configuration of firmware settings |
| Boot manager | Selects a boot device |
| BIOS interrupt services | Provides legacy firmware services |

Modern motherboards generally use flash memory to store firmware. The term CMOS settings remains common even though configuration storage technologies have evolved.

### 🖆 BIOS Boot Sequence

```mermaid
flowchart TD
    A["Power On"] --> B["CPU Reset"]
    B --> C["BIOS Firmware Execution"]
    C --> D["POST"]
    D --> E["Hardware Initialization"]
    E --> F["Boot Device Selection"]
    F --> G["Read Boot Sector"]
    G --> H["Execute Boot Code"]
    H --> I["Bootloader"]
    I --> J["Operating System Kernel"]
```

# 🗁 BIOS Initialization

### 🖆 CPU Initialization

When power is applied, the CPU starts executing instructions from its architecture-defined reset location.

On traditional x86 systems, this location is associated with the system firmware.

The BIOS begins executing initialization code to prepare the platform for further operations.

### 🖆 Power-On Self-Test (POST)

POST is a sequence of diagnostic checks performed during startup.

Typical checks include:

* CPU initialization.
* Memory detection.
* Memory testing.
* Keyboard controller initialization.
* Graphics initialization.
* Storage controller detection.
* Peripheral device checks.

If a critical error occurs, BIOS may display an error message or generate beep codes.

### 🖆 Memory Initialization

BIOS initializes system memory so that firmware and later boot components can execute.

Memory initialization may involve:

* Detecting installed RAM.
* Configuring memory controllers.
* Establishing memory timing.
* Testing memory availability.
* Identifying usable memory regions.

### 🖆 Hardware Detection

BIOS detects and initializes supported hardware devices.

Examples include:

* SATA storage controllers.
* USB controllers.
* Graphics adapters.
* PCI and PCI Express devices.
* Keyboard and mouse controllers.

The firmware may also expose device information through legacy interfaces.

# 🗁 BIOS Setup Utility

### 🖆 What Is BIOS Setup?

The BIOS setup utility allows users and administrators to configure motherboard firmware settings.

It is commonly accessed during startup by pressing a designated key.

Common keys include:

* Delete
* F2
* F10
* F12
* Esc

The correct key depends on the motherboard or computer manufacturer.

### 🖆 Common BIOS Settings

| Setting | Purpose |
|---|---|
| System date and time | Configure the firmware clock |
| Boot priority | Select boot-device order |
| SATA mode | Configure storage controller operation |
| Virtualization | Enable CPU virtualization features |
| Secure Boot | Platform security feature, generally associated with UEFI |
| Hardware monitoring | Display temperatures and voltages |
| Power management | Configure hardware power behavior |

Not all settings are available on every motherboard.

### 🖆 Boot Priority Configuration

BIOS can use a configured boot order to determine which device should be attempted first.

Example:

```text
Boot Priority:
1. SATA SSD
2. USB Storage
3. DVD Drive
4. Network Boot
```

If the first device does not provide valid boot code, firmware may attempt another configured device.

### 🖆 BIOS Configuration Storage

Firmware configuration can be retained across power cycles.

Traditional systems commonly used battery-backed CMOS RAM for configuration storage.

Modern systems may use flash-backed or other non-volatile storage technologies.

The motherboard's RTC battery generally helps maintain the real-time clock and battery-backed configuration on systems that use it.

# 🗁 BIOS Boot Architecture

### 🖆 Legacy BIOS Booting

In legacy BIOS boot mode, firmware selects a boot device and loads its initial boot code into memory.

For a conventional disk boot using an MBR partition table, BIOS reads the first sector of the selected disk.

The boot code then continues the bootloader process.

### 🖆 Master Boot Record (MBR)

The Master Boot Record is the first 512-byte sector of a traditional MBR-partitioned disk.

Its conventional layout is:

| Region | Size | Purpose |
|---|---:|---|
| Bootstrap code | 446 bytes | Initial boot code |
| Partition table | 64 bytes | Four primary partition entries |
| Boot signature | 2 bytes | Identifies a valid MBR signature |
| Total | 512 bytes | Complete MBR sector |

The traditional MBR partition table supports four primary partition entries. An extended partition can be used to organize additional logical partitions.

### 🖆 BIOS Boot Code Execution

A simplified legacy boot sequence:

1. BIOS selects a bootable disk.
2. BIOS reads the disk's first sector.
3. The sector is loaded into memory.
4. BIOS transfers execution to the loaded boot code.
5. The initial boot code locates or loads the next bootloader stage.
6. The bootloader loads the operating system kernel.

The exact bootloader stages depend on the bootloader implementation.

### 🖆 BIOS Memory and Interrupt Services

Traditional BIOS provides firmware services through software interrupts.

These services allow boot code to interact with hardware before the operating system has fully initialized its own drivers.

Common examples include:

* Disk access services.
* Video services.
* Keyboard services.
* System clock services.
* Memory information services.

Once the operating system takes control, it generally uses its own drivers rather than relying on BIOS services for normal hardware operation.

# 🗁 BIOS Interrupt Services

### 🖆 INT 10h - Video Services

INT 10h is a traditional BIOS interrupt used for video operations.

Common capabilities include:

* Setting display modes.
* Writing characters.
* Managing cursor position.
* Reading display information.

### 🖆 INT 13h - Disk Services

INT 13h provides traditional BIOS disk access services.

It supports operations such as:

* Reading disk sectors.
* Writing disk sectors.
* Retrieving disk information.

Legacy CHS-based disk access and later extended disk services are part of this interface.

### 🖆 INT 16h - Keyboard Services

INT 16h provides keyboard input services.

Common operations include:

* Reading keyboard input.
* Checking keyboard buffer status.
* Retrieving key information.

### 🖆 INT 19h - Bootstrap Loader

INT 19h is traditionally associated with bootstrap loading.

It attempts to initiate the boot process by loading boot code from an available boot device.

These interrupt interfaces are primarily relevant to legacy x86 boot environments.

# 🗁 BIOS and Disk Partitioning

### 🖆 MBR Partitioning

Legacy BIOS systems commonly use MBR-partitioned disks.

Important characteristics:

* Partition table is stored in the first disk sector.
* Supports four primary partition entries.
* Supports extended partitions.
* Uses 32-bit sector addressing in the traditional MBR structure.
* Has practical disk-size limitations with standard 512-byte sectors.

The conventional MBR addressing limit is approximately 2 TiB when using 512-byte logical sectors.

### 🖆 BIOS Boot Partition

Some GRUB installations on BIOS systems using GPT disks require a dedicated BIOS Boot Partition.

This partition provides space for GRUB's embedded core image.

It is not the same as an EFI System Partition and does not contain UEFI boot applications.

### 🖆 Inspect Disk Partition Information

Use `fdisk` to inspect partition tables:

```bash
sudo fdisk -l
```

Use `parted`:

```bash
sudo parted -l
```

Inspect a specific disk:

```bash
sudo fdisk -l /dev/sda
```

# 🗁 BIOS Bootloader Integration

### 🖆 GRUB with BIOS

GRUB supports legacy BIOS booting.

On an MBR-partitioned disk, GRUB commonly uses the MBR boot code and additional embedded bootloader components.

On a GPT-partitioned disk, GRUB generally needs a BIOS Boot Partition for its embedded core image.

### 🖆 BIOS Bootloader Stages

A simplified GRUB BIOS boot sequence:

```mermaid
flowchart TD
    A["BIOS Firmware"] --> B["Boot Sector"]
    B --> C["GRUB Initial Code"]
    C --> D["Embedded GRUB Core"]
    D --> E["GRUB Configuration"]
    E --> F["Kernel and Initramfs"]
    F --> G["Linux Kernel"]
```

The actual GRUB boot process can involve several stages and depends on the disk layout and installation configuration.

### 🖆 Inspect GRUB Configuration

Common configuration locations include:

```text
/etc/default/grub
/etc/grub.d/
/boot/grub/grub.cfg
/boot/grub2/grub.cfg
```

The generated configuration location varies by distribution.

On Debian and Ubuntu-based systems, configuration is commonly regenerated with:

```bash
sudo update-grub
```

On many Fedora, RHEL, and related systems, `grub2-mkconfig` is used with the appropriate output path.

# 🗁 BIOS Limitations

### 🖆 Legacy Architecture Limitations

Traditional BIOS has several limitations compared with modern UEFI firmware.

These include:

* Limited firmware boot architecture.
* Reliance on legacy boot-sector mechanisms.
* Traditional MBR partitioning constraints.
* Limited native support for modern boot applications.
* Legacy hardware service interfaces.
* Less flexible boot management.

### 🖆 Large Disk Limitations

The traditional MBR partitioning format uses 32-bit sector addressing.

With 512-byte sectors, its conventional addressable capacity is approximately 2 TiB.

GPT was introduced to overcome many MBR partitioning limitations.

### 🖆 Security Limitations

Traditional BIOS does not provide the native Secure Boot architecture associated with UEFI.

This makes it more difficult to establish a standardized firmware-level chain of trust for boot components.

Operating system and hardware vendors may provide other security mechanisms, but they are separate from traditional BIOS capabilities.

# 🗁 BIOS Troubleshooting

### 🖆 Boot Device Not Found

Possible causes:

* Storage device is disconnected.
* Disk has failed.
* Incorrect boot priority.
* Missing bootloader code.
* Invalid MBR boot information.

Troubleshooting steps:

1. Enter BIOS setup.
2. Verify that the storage device is detected.
3. Check boot priority.
4. Inspect the disk partition table.
5. Verify the bootloader installation.

### 🖆 POST Failure

Possible causes:

* Faulty RAM.
* CPU initialization failure.
* Graphics hardware problem.
* Motherboard failure.
* Power supply problem.

Troubleshooting steps:

1. Record the error message or beep code.
2. Check hardware connections.
3. Verify memory modules.
4. Inspect power connections.
5. Consult motherboard diagnostic documentation.

### 🖆 Incorrect Boot Mode

An operating system installed in legacy BIOS mode may not boot correctly if firmware settings are changed to an incompatible UEFI-only configuration.

Likewise, an installation configured for UEFI may fail to boot when firmware is forced into legacy mode.

Check:

* Firmware boot mode.
* Partition table type.
* Bootloader installation mode.
* Availability of the required boot partition.

### 🖆 BIOS Configuration Reset

Possible causes:

* Weak or failed RTC battery.
* Firmware reset.
* Incorrect firmware update.
* Hardware configuration changes.

Check system date, boot priority, and storage controller settings after a configuration reset.

# 🗁 BIOS Diagnostic Commands in Linux

### 🖆 Check Firmware Information

Use `dmidecode` to inspect firmware information:

```bash
sudo dmidecode -t bios
```

This may display:

* BIOS vendor.
* BIOS version.
* Firmware release date.
* ROM information.

### 🖆 Check BIOS Boot Mode

Inspect the EFI variables directory:

```bash
ls /sys/firmware/efi
```

If the directory exists and is accessible, the current Linux session was generally booted using UEFI.

If it does not exist, the system may have been booted using legacy BIOS mode.

### 🖆 Inspect Boot Messages

Display kernel boot messages:

```bash
dmesg
```

Display messages from the current boot:

```bash
journalctl -b
```

Inspect firmware-related messages:

```bash
journalctl -b | grep -i firmware
```

These commands provide information about firmware interaction, device initialization, and startup problems.

# 🗁 BIOS vs UEFI

### 🖆 Architectural Comparison

| Feature | BIOS | UEFI |
|---|---|---|
| Firmware interface | Legacy | Modern |
| Common disk layout | MBR | GPT |
| Boot entry | Boot-sector code | EFI boot application |
| Boot management | Device-oriented | Firmware boot entries |
| Bootloader location | Boot sector and embedded areas | EFI System Partition |
| Native Secure Boot | No | Yes |
| Firmware drivers | Legacy interfaces | UEFI driver model |
| Large disk support | Limited with MBR | Supported through GPT |

### 🖆 Transition from BIOS to UEFI

UEFI was designed to provide a more flexible and extensible firmware environment.

It introduces:

* Standardized EFI boot applications.
* GPT partitioning support.
* Firmware boot variables.
* UEFI driver services.
* Secure Boot.
* More flexible pre-boot applications.

Understanding legacy BIOS remains useful when managing older computers, repairing legacy installations, and troubleshooting mixed boot environments.

# 🗁 Practical BIOS Investigation

### 🖆 Identify the Firmware Mode

On a Linux system:

```bash
if [ -d /sys/firmware/efi ]; then
    echo "System booted in UEFI mode"
else
    echo "System booted in legacy BIOS mode"
fi
```

### 🖆 Inspect the Disk Partition Table

```bash
sudo fdisk -l
```

Look for the disk label type:

```text
Disklabel type: dos
```

A `dos` disk label represents an MBR partition table.

A GPT disk generally reports:

```text
Disklabel type: gpt
```

### 🖆 Inspect Firmware Details

```bash
sudo dmidecode -t bios
```

Review the reported vendor, version, and release date.

### 🖆 Inspect the Bootloader

For a GRUB-based system, inspect the generated configuration:

```bash
sudo less /boot/grub/grub.cfg
```

The path may differ depending on the distribution and boot mode.

# 🗁 Summary

BIOS is traditional motherboard firmware that initializes hardware and starts the operating system boot process.

Its major responsibilities include:

* CPU and hardware initialization.
* Power-On Self-Test.
* Memory and device detection.
* Boot-device selection.
* Boot-sector loading.
* Legacy BIOS interrupt services.

Traditional BIOS systems commonly use MBR partitioning and boot-sector-based bootloader execution.

Although UEFI has replaced BIOS on most modern platforms, BIOS remains important for understanding legacy PC architecture, bootloader installation, disk partitioning, and operating system recovery.

# 🗁 Further Learning

* [UEFI Forum Specifications](https://uefi.org/specifications)
* [GNU GRUB Manual](https://www.gnu.org/software/grub/manual/)
* [Linux Kernel Documentation](https://docs.kernel.org/)
* [OSDev Wiki - BIOS](https://wiki.osdev.org/BIOS)
* [OSDev Wiki - Boot Sequence](https://wiki.osdev.org/Boot_Sequence)
