# UEFI (Unified Extensible Firmware Interface)

UEFI (Unified Extensible Firmware Interface) is a modern firmware interface that defines how platform firmware initializes hardware and starts operating systems.

It replaces many limitations of traditional BIOS by introducing a standardized boot manager, EFI executable applications, GPT partitioning support, firmware variables, and Secure Boot.

UEFI plays an important role in modern computers, operating system installation, disk management, and platform security.

# 🗁 UEFI Fundamentals

### 🖆 What Is UEFI?

UEFI is a specification that defines the interface between platform firmware and operating system boot software.

Its responsibilities include:

* Initializing platform hardware.
* Managing firmware boot entries.
* Loading EFI applications.
* Providing pre-boot services.
* Managing firmware configuration variables.
* Supporting Secure Boot.
* Transferring control to the operating system bootloader.

Unlike traditional BIOS booting, UEFI can execute standardized EFI applications stored on an EFI System Partition.

### 🖆 UEFI Architecture

Important UEFI components include:

| Component | Responsibility |
|---|---|
| UEFI firmware | Initializes hardware and implements the UEFI specification |
| UEFI Boot Manager | Selects an EFI boot application |
| EFI System Partition | Stores EFI boot applications |
| EFI application | Executable program running in the UEFI environment |
| UEFI variables | Store firmware configuration and boot information |
| UEFI services | Provide firmware interfaces to EFI applications |
| Secure Boot | Verifies trusted boot components |

### 🖆 UEFI Boot Process

```mermaid
flowchart TD
    A["Power On"] --> B["UEFI Firmware Initialization"]
    B --> C["Hardware Initialization"]
    C --> D["UEFI Boot Manager"]
    D --> E["Read Boot Entries"]
    E --> F["Locate EFI System Partition"]
    F --> G["Execute EFI Boot Application"]
    G --> H["Bootloader"]
    H --> I["Load Kernel and Initramfs"]
    I --> J["Kernel Initialization"]
    J --> K["Userspace Initialization"]
```

# 🗁 UEFI Firmware Architecture

### 🖆 UEFI Firmware Phases

The UEFI Platform Initialization (PI) architecture describes firmware initialization phases.

Common phases include:

| Phase | Purpose |
|---|---|
| SEC | Security and initial processor environment |
| PEI | Pre-EFI Initialization and memory discovery |
| DXE | Driver Execution Environment |
| BDS | Boot Device Selection |
| TSL | Transition to operating system loader |
| RT | Runtime services |
| AL | After-life phase |

These phases belong to the broader UEFI Platform Initialization architecture. Specific implementations and execution details depend on the platform.

### 🖆 SEC Phase

SEC stands for Security phase.

Its responsibilities include:

* Establishing the initial execution environment.
* Performing early processor initialization.
* Establishing temporary memory when necessary.
* Preparing the environment for the PEI phase.

### 🖆 PEI Phase

PEI stands for Pre-EFI Initialization.

Its responsibilities include:

* Initializing main memory.
* Discovering available memory resources.
* Performing early hardware initialization.
* Preparing information required by later firmware phases.

### 🖆 DXE Phase

DXE stands for Driver Execution Environment.

Its responsibilities include:

* Loading firmware drivers.
* Initializing additional hardware.
* Providing UEFI boot services.
* Preparing system tables.
* Making boot-device information available.

### 🖆 BDS Phase

BDS stands for Boot Device Selection.

It is responsible for selecting the boot option and initiating the corresponding EFI application.

The firmware may use configured boot entries, boot order, and fallback behavior.

# 🗁 EFI System Partition

### 🖆 What Is the EFI System Partition?

The EFI System Partition (ESP) is a dedicated partition used to store EFI boot applications and related boot files.

It is commonly formatted using FAT32.

A typical Linux EFI System Partition may contain:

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

The directory names and filenames depend on the operating system and bootloader.

### 🖆 EFI System Partition Characteristics

| Property | Description |
|---|---|
| Name | EFI System Partition |
| Common filesystem | FAT32 |
| Partition table | Commonly GPT |
| Purpose | Store EFI boot applications |
| Firmware access | UEFI firmware reads EFI files |
| Mount location | Commonly `/boot/efi` on Linux |

UEFI does not strictly require GPT in every configuration, but GPT is the standard partitioning approach for modern UEFI installations.

### 🖆 Mounting the EFI System Partition

Inspect block devices:

```bash
lsblk -f
```

Inspect mounted filesystems:

```bash
findmnt
```

Inspect the common EFI mount point:

```bash
findmnt /boot/efi
```

Display EFI partition contents:

```bash
ls -R /boot/efi/EFI
```

The mount point varies between Linux distributions and installations.

# 🗁 UEFI Boot Manager

### 🖆 What Is the UEFI Boot Manager?

The UEFI Boot Manager is a firmware component responsible for selecting and launching EFI applications.

It uses firmware variables to maintain boot configuration.

Important variables include:

| Variable | Purpose |
|---|---|
| `BootOrder` | Defines the preferred boot-entry order |
| `BootNext` | Selects a one-time boot entry |
| `BootCurrent` | Identifies the boot entry currently used |
| `Boot####` | Stores an individual boot entry |

The `####` portion represents a hexadecimal boot-entry number.

### 🖆 Boot Entry Structure

A UEFI boot entry can contain:

* Boot entry identifier.
* Human-readable description.
* Device path.
* EFI application path.
* Optional application parameters.

Example description:

```text
Boot0001* Ubuntu
Boot0002* Windows Boot Manager
Boot0003* UEFI USB Device
```

Actual entries depend on firmware configuration.

### 🖆 Inspect UEFI Boot Entries

Linux provides `efibootmgr` for inspecting and managing UEFI boot entries.

Display current boot configuration:

```bash
sudo efibootmgr
```

Display verbose information:

```bash
sudo efibootmgr -v
```

Display the boot order:

```bash
sudo efibootmgr | grep BootOrder
```

### 🖆 Change Boot Order

An example command for setting boot order:

```bash
sudo efibootmgr -o 0001,0002,0003
```

This sets the order of existing entries.

The entry identifiers must correspond to valid boot entries on the system.

### 🖆 Configure One-Time Boot

Set a one-time boot entry:

```bash
sudo efibootmgr -n 0002
```

The firmware uses the selected entry for the next boot when supported.

# 🗁 EFI Executables

### 🖆 What Is an EFI Application?

An EFI application is an executable program designed to run in the UEFI environment.

It uses the UEFI application interface and firmware-provided services.

Common examples include:

* GRUB EFI.
* Windows Boot Manager.
* UEFI shell.
* Firmware diagnostic applications.
* EFI utilities.

EFI executable files commonly use the `.efi` extension.

### 🖆 EFI Application Execution

The firmware loads an EFI application into memory and transfers execution to its entry point.

The application can use UEFI boot services to:

* Access filesystems.
* Locate devices.
* Allocate memory.
* Access device protocols.
* Load additional applications.

### 🖆 Default EFI Boot Path

UEFI defines fallback boot filenames for removable media and architecture-specific cases.

For x86-64 systems, a commonly used fallback path is:

```text
EFI/BOOT/BOOTX64.EFI
```

This is particularly useful when booting removable media or systems without a usable vendor-specific boot entry.

# 🗁 UEFI Services

### 🖆 Boot Services

UEFI Boot Services are available while the firmware boot environment is active.

They provide interfaces for:

* Memory allocation.
* Event management.
* Protocol discovery.
* Device access.
* File operations.
* Loading and executing EFI applications.

Boot Services are terminated when the operating system loader successfully calls `ExitBootServices()`.

### 🖆 Runtime Services

UEFI Runtime Services remain available after the operating system takes control, subject to platform and operating system support.

Examples include:

* Reading firmware variables.
* Updating firmware variables.
* Accessing the firmware clock.
* Resetting the system.

Linux exposes firmware variables through interfaces such as:

```bash
ls /sys/firmware/efi/efivars
```

Access to these variables may require elevated privileges.

### 🖆 UEFI System Table

The UEFI System Table provides access to important firmware interfaces.

It contains references to:

* Firmware vendor information.
* Firmware revision.
* Console input and output.
* Runtime Services.
* Boot Services.
* Configuration tables.

EFI applications use this table to interact with the firmware environment.

# 🗁 Secure Boot

### 🖆 What Is Secure Boot?

Secure Boot is a UEFI security mechanism that verifies the digital signatures of EFI applications before allowing them to execute.

Its purpose is to prevent unauthorized or untrusted boot software from running during the early boot process.

### 🖆 Secure Boot Architecture

Secure Boot uses several firmware databases and keys.

| Component | Purpose |
|---|---|
| PK | Platform Key; establishes platform ownership |
| KEK | Key Exchange Key; authorizes updates to signature databases |
| db | Allowed signatures and trusted certificates |
| dbx | Revoked signatures and certificates |

These databases determine which EFI applications are trusted or rejected.

### 🖆 Secure Boot Process

```mermaid
flowchart TD
    A["UEFI Firmware"] --> B["Secure Boot Verification"]
    B --> C{"EFI Application Trusted?"}
    C -->|Yes| D["Execute EFI Application"]
    C -->|No| E["Reject Application"]
    D --> F["Bootloader Verification"]
    F --> G["Kernel Loading"]
    G --> H["Operating System Startup"]
```

The verification chain depends on the configured trust databases and the boot components used by the operating system.

### 🖆 Inspect Secure Boot Status

On Linux systems with `mokutil` installed:

```bash
mokutil --sb-state
```

Inspect UEFI Secure Boot variables:

```bash
ls /sys/firmware/efi/efivars | grep SecureBoot
```

Secure Boot configuration and status reporting depend on firmware implementation and operating system support.

# 🗁 UEFI and GPT Partitioning

### 🖆 What Is GPT?

GPT stands for GUID Partition Table.

It is a modern disk partitioning format commonly used with UEFI systems.

GPT provides:

* Support for large storage devices.
* Many partition entries.
* Globally unique partition identifiers.
* Primary and backup partition tables.
* Partition integrity checks using CRC.

### 🖆 GPT Partition Structure

A GPT-partitioned disk generally contains:

1. Protective MBR.
2. Primary GPT header.
3. Primary partition entry array.
4. Usable partition area.
5. Backup partition entry array.
6. Backup GPT header.

The backup GPT structures help recover partition information when primary metadata is damaged.

### 🖆 Common UEFI Partition Layout

Example:

```text
Disk
├── EFI System Partition
├── Microsoft Reserved Partition
├── Windows Partition
└── Recovery Partition
```

A Linux installation may use:

```text
Disk
├── EFI System Partition
├── Linux Root Partition
└── Linux Swap Partition
```

Actual partition layouts depend on the operating system and installation requirements.

### 🖆 Inspect GPT Information

Use `parted`:

```bash
sudo parted -l
```

Use `gdisk`:

```bash
sudo gdisk -l /dev/nvme0n1
```

Use `lsblk`:

```bash
lsblk -o NAME,SIZE,FSTYPE,PARTTYPE,PARTLABEL,MOUNTPOINTS
```

# 🗁 UEFI and Linux Integration

### 🖆 Linux UEFI Support

Linux systems can interact with UEFI firmware through kernel interfaces.

Important paths include:

```text
/sys/firmware/efi/
/sys/firmware/efi/efivars/
/boot/efi/
```

The actual EFI mount location depends on the distribution.

### 🖆 Check UEFI Boot Mode

Run:

```bash
if [ -d /sys/firmware/efi ]; then
    echo "Booted in UEFI mode"
else
    echo "Booted in legacy BIOS mode"
fi
```

This checks the firmware environment used for the current boot session.

### 🖆 Inspect EFI Variables

Display EFI variables:

```bash
sudo efibootmgr -v
```

Inspect the kernel EFI interface:

```bash
ls /sys/firmware/efi
```

Check mounted EFI filesystems:

```bash
findmnt -t vfat
```

### 🖆 Linux Bootloader Files

A Linux UEFI installation may contain files such as:

```text
/boot/efi/EFI/
/boot/efi/EFI/ubuntu/
/boot/efi/EFI/fedora/
```

GRUB EFI applications may be stored in distribution-specific directories.

# 🗁 UEFI Troubleshooting

### 🖆 Boot Entry Missing

Possible causes:

* EFI boot entry was deleted.
* EFI System Partition is unavailable.
* Bootloader installation failed.
* Firmware settings were reset.
* Operating system files were moved or removed.

Inspect entries:

```bash
sudo efibootmgr -v
```

Inspect EFI files:

```bash
ls -R /boot/efi/EFI
```

Verify that the expected bootloader application exists.

### 🖆 EFI System Partition Not Found

Possible causes:

* Partition was deleted.
* Partition table is damaged.
* EFI partition filesystem is corrupted.
* Incorrect disk selection.
* Storage device is unavailable.

Inspect partitions:

```bash
lsblk -f
sudo parted -l
```

### 🖆 Secure Boot Violation

Possible causes:

* Unsigned EFI application.
* Revoked bootloader signature.
* Untrusted signing certificate.
* Invalid or modified bootloader.
* Secure Boot configuration mismatch.

Check Secure Boot status:

```bash
mokutil --sb-state
```

Verify that the operating system boot components are compatible with the configured Secure Boot trust chain.

### 🖆 System Boots into the Wrong Operating System

Possible causes:

* Incorrect `BootOrder`.
* Unexpected `BootNext` entry.
* Multiple bootloaders.
* Firmware boot configuration changes.

Inspect boot configuration:

```bash
sudo efibootmgr -v
```

Review the existing entries before changing their order.

# 🗁 UEFI Diagnostic Commands

### 🖆 Common Linux Commands

| Command | Purpose |
|---|---|
| `efibootmgr` | Inspect and manage UEFI boot entries |
| `mokutil` | Inspect Secure Boot and MOK information |
| `lsblk` | Inspect storage devices and partitions |
| `parted` | Inspect GPT partition tables |
| `gdisk` | Inspect and manage GPT disks |
| `findmnt` | Inspect mounted filesystems |
| `dmidecode` | Display firmware information |
| `journalctl` | Inspect system and boot logs |

### 🖆 Inspect Firmware Information

```bash
sudo dmidecode -t bios
```

### 🖆 Inspect EFI Variables

```bash
sudo efibootmgr -v
```

### 🖆 Inspect Boot Logs

```bash
journalctl -b
```

### 🖆 Inspect Kernel Messages

```bash
journalctl -k -b
```

# 🗁 BIOS vs UEFI Comparison

### 🖆 Boot Architecture Comparison

| Feature | Legacy BIOS | UEFI |
|---|---|---|
| Firmware architecture | Traditional | Extensible firmware interface |
| Boot mechanism | Boot-sector execution | EFI application execution |
| Common partition scheme | MBR | GPT |
| Boot configuration | Firmware device order | Boot variables and entries |
| Bootloader location | Boot sector and embedded areas | EFI System Partition |
| Secure Boot | Not native | Supported |
| Runtime services | Legacy BIOS interfaces | UEFI Runtime Services |
| Disk capacity | Traditional MBR limitations | Large GPT disk support |

### 🖆 Why UEFI Is Important

UEFI provides a standardized and extensible firmware environment for modern computers.

Its support for EFI applications, GPT partitioning, boot variables, and Secure Boot makes it suitable for modern operating systems and large storage devices.

Understanding UEFI is essential for:

* Installing modern operating systems.
* Configuring dual-boot systems.
* Managing EFI boot entries.
* Troubleshooting boot failures.
* Understanding Secure Boot.
* Maintaining Linux and Windows systems.

# 🗁 Practical UEFI Investigation

### 🖆 Identify UEFI Boot Mode

```bash
test -d /sys/firmware/efi && echo "UEFI" || echo "Legacy BIOS"
```

### 🖆 Inspect Boot Entries

```bash
sudo efibootmgr -v
```

### 🖆 Inspect the EFI System Partition

```bash
lsblk -f
findmnt /boot/efi
```

### 🖆 Inspect EFI Applications

```bash
ls -R /boot/efi/EFI
```

### 🖆 Inspect Secure Boot

```bash
mokutil --sb-state
```

### 🖆 Inspect GPT Layout

```bash
sudo parted -l
```

These commands provide a practical starting point for understanding how the firmware, bootloader, and operating system interact.

# 🗁 Summary

UEFI is a modern firmware specification that provides the interface between platform firmware and operating system boot software.

Its major components include:

* UEFI firmware.
* Platform initialization phases.
* UEFI Boot Manager.
* EFI System Partition.
* EFI applications.
* Boot Services and Runtime Services.
* Firmware boot variables.
* Secure Boot.
* GPT partitioning support.

UEFI replaces many limitations of traditional BIOS and provides a flexible foundation for modern operating system startup and platform security.

# 🗁 Further Learning

* [UEFI Forum Specifications](https://uefi.org/specifications)
* [UEFI Specification](https://uefi.org/specifications)
* [GNU GRUB Manual](https://www.gnu.org/software/grub/manual/)
* [Linux Kernel Documentation](https://docs.kernel.org/)
* [efibootmgr Documentation](https://github.com/rhboot/efibootmgr)
* [OSDev Wiki - UEFI](https://wiki.osdev.org/UEFI)
