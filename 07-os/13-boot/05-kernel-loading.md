# Kernel Loading

Kernel loading is the stage of the boot process in which the bootloader loads the operating system kernel into memory and transfers execution to it.

The kernel is the central component of an operating system. It manages hardware resources, memory, processes, devices, and system calls.

Understanding kernel loading explains how a computer transitions from firmware-controlled startup to operating system execution.

# 🗁 Kernel Fundamentals

### 🖆 What Is a Kernel?

A kernel is the core component of an operating system that manages communication between software and hardware.

Its primary responsibilities include:

* Process and thread management.
* Memory management.
* Device management.
* File system management.
* Interrupt handling.
* System call handling.
* Resource scheduling.
* Network stack management.

### 🖆 Kernel Position in the Boot Process

```mermaid
flowchart TD
    A["Power On"] --> B["Firmware Initialization"]
    B --> C["Bootloader"]
    C --> D["Kernel Image Loading"]
    D --> E["Initramfs Loading"]
    E --> F["Kernel Decompression"]
    F --> G["Kernel Initialization"]
    G --> H["Root Filesystem Mount"]
    H --> I["Userspace Initialization"]
```

### 🖆 Kernel Space and User Space

Operating systems commonly separate execution into kernel space and user space.

| Environment | Responsibility |
|---|---|
| Kernel space | Executes privileged kernel code |
| User space | Executes applications and system services |

Kernel space has privileged access to hardware and system resources.

User-space applications access protected resources through system calls.

# 🗁 Kernel Image

### 🖆 What Is a Kernel Image?

A kernel image is a compiled executable representation of the operating system kernel.

It contains the machine code and data required to initialize and operate the kernel.

Linux kernel images commonly appear in the `/boot` directory.

Examples:

```text
/boot/vmlinuz
/boot/vmlinuz-6.x.x
```

The actual filename depends on the Linux distribution and installed kernel version.

### 🖆 Why Is the Kernel Compressed?

Linux kernel images are commonly compressed to reduce storage requirements and improve loading efficiency.

The kernel contains the necessary decompression support to expand the image during startup.

The compression format depends on the kernel build and architecture.

### 🖆 Kernel Image Components

A Linux kernel image may include:

* Executable kernel code.
* Kernel data structures.
* Architecture-specific startup code.
* Decompression code.
* Embedded configuration information.
* Other components required by the selected kernel build.

# 🗁 Kernel Loading Process

### 🖆 Locating the Kernel

The bootloader identifies the kernel image using its configuration.

Common locations include:

```text
/boot/vmlinuz
/boot/vmlinuz-<version>
```

The bootloader must be able to access the filesystem containing the kernel image.

### 🖆 Loading the Kernel into Memory

The bootloader reads the kernel image from storage and places it into appropriate memory regions.

The kernel image must be loaded according to the requirements of the processor architecture and kernel boot protocol.

### 🖆 Loading the Initramfs

The bootloader may also load an initramfs image into memory.

The initramfs provides an early userspace environment used to prepare the system for mounting its actual root filesystem.

Common filenames include:

```text
/boot/initrd.img-<version>
/boot/initramfs-<version>.img
```

### 🖆 Passing Kernel Parameters

The bootloader passes configuration parameters to the kernel.

Example:

```text
root=UUID=<filesystem-uuid> ro quiet
```

Common parameters include:

| Parameter | Purpose |
|---|---|
| `root=` | Identifies the root filesystem |
| `ro` | Requests read-only root mounting initially |
| `rw` | Requests read-write root mounting |
| `quiet` | Reduces startup messages |
| `debug` | Enables additional debugging output |
| `loglevel=` | Controls kernel message verbosity |
| `init=` | Specifies an alternative initial userspace program |

The exact behavior depends on the kernel version and configuration.

### 🖆 Transferring Control to the Kernel

After preparing the kernel image, initramfs, and boot parameters, the bootloader transfers execution to the kernel entry point.

The kernel begins architecture-specific startup and initialization.

# 🗁 Kernel Decompression

### 🖆 Why Decompression Is Required

Many Linux kernel images are stored in compressed form.

The compressed image is expanded into memory before normal kernel execution begins.

This reduces the size of the kernel image stored on disk.

### 🖆 Decompression Stages

A simplified sequence:

```mermaid
flowchart TD
    A["Compressed Kernel Image"] --> B["Architecture Startup Code"]
    B --> C["Decompression Routine"]
    C --> D["Expanded Kernel Image"]
    D --> E["Kernel Entry Point"]
    E --> F["Kernel Initialization"]
```

The exact implementation varies by architecture and kernel configuration.

### 🖆 Kernel Memory Placement

The kernel must be loaded into memory regions suitable for its architecture.

The boot process must account for:

* Physical memory availability.
* Kernel image size.
* Architecture-specific memory layout.
* Reserved memory regions.
* Initramfs location.
* Device tree or firmware information where required.

The bootloader and kernel cooperate through architecture-specific boot protocols.

# 🗁 Initial RAM Filesystem

### 🖆 What Is Initramfs?

Initramfs stands for initial RAM filesystem.

It is a temporary root filesystem loaded into memory during early kernel startup.

It contains the tools, scripts, modules, and configuration required to prepare the actual root filesystem.

### 🖆 Why Initramfs Is Needed

The real root filesystem may depend on components that are not yet available when the kernel starts.

Examples include:

* Storage controller drivers.
* NVMe drivers.
* RAID configuration.
* Logical Volume Manager.
* Encrypted disk support.
* Network storage initialization.
* Filesystem drivers.

Initramfs provides an environment in which these dependencies can be initialized.

### 🖆 Initramfs Architecture

```mermaid
flowchart TD
    A["Bootloader"] --> B["Kernel"]
    A --> C["Initramfs"]
    B --> D["Early Kernel Initialization"]
    C --> D
    D --> E["Temporary Root Filesystem"]
    E --> F["Load Required Drivers"]
    F --> G["Prepare Real Root Filesystem"]
    G --> H["Switch to Real Root"]
    H --> I["Start Init Process"]
```

### 🖆 Initramfs Contents

An initramfs image may contain:

```text
initramfs/
├── bin/
├── dev/
├── etc/
├── lib/
├── lib64/
├── proc/
├── root/
├── run/
├── sbin/
├── sys/
└── scripts/
```

The actual layout depends on the distribution and initramfs implementation.

### 🖆 Inspect Initramfs Files

On Debian and Ubuntu systems:

```bash
lsinitramfs /boot/initrd.img-$(uname -r)
```

On systems using dracut:

```bash
lsinitrd /boot/initramfs-$(uname -r).img
```

These commands inspect the contents of the initramfs image.

# 🗁 Kernel Initialization

### 🖆 Early Kernel Initialization

After decompression and architecture-specific startup, the kernel begins initializing its internal subsystems.

Typical activities include:

* Setting up memory management.
* Initializing interrupt handling.
* Initializing scheduler structures.
* Detecting available processors.
* Initializing device infrastructure.
* Preparing kernel subsystems.
* Establishing the initial execution environment.

### 🖆 Memory Management Initialization

The kernel initializes its memory management subsystem.

Important responsibilities include:

* Detecting available physical memory.
* Setting up memory regions.
* Initializing page allocation.
* Configuring virtual memory.
* Establishing kernel memory mappings.
* Preparing memory allocation mechanisms.

### 🖆 Interrupt Initialization

The kernel configures interrupt handling mechanisms.

Interrupts allow hardware and software events to request processor attention.

Examples include:

* Timer interrupts.
* Keyboard interrupts.
* Network device interrupts.
* Storage device interrupts.
* Inter-processor interrupts.

### 🖆 Scheduler Initialization

The kernel prepares its process scheduler.

The scheduler manages CPU execution among runnable processes and threads.

It establishes the structures needed to select tasks for execution.

# 🗁 Root Filesystem Preparation

### 🖆 Identifying the Root Filesystem

The kernel needs to identify the root filesystem before normal userspace operation can begin.

The bootloader commonly supplies this information through the `root=` kernel parameter.

Example:

```text
root=UUID=12345678-abcd-1234-abcd-123456789abc
```

A UUID identifies a filesystem independently of many device naming changes.

### 🖆 Root Filesystem Dependencies

The root filesystem may require additional initialization.

Examples include:

* Loading storage drivers.
* Unlocking encrypted volumes.
* Activating logical volumes.
* Assembling software RAID.
* Detecting storage devices.
* Preparing filesystem access.

These operations are commonly performed by initramfs tools and scripts.

### 🖆 Mounting the Real Root Filesystem

After the required storage and filesystem components are available, the system mounts the actual root filesystem.

The root filesystem becomes the foundation of the normal operating system environment.

### 🖆 Switching Root

The temporary initramfs environment is replaced by the actual root filesystem.

This transition is commonly called `switch_root`.

After the transition, the system starts its normal initialization program.

# 🗁 Kernel Parameters and Configuration

### 🖆 Inspect Current Kernel Parameters

The active kernel command line can be inspected through:

```bash
cat /proc/cmdline
```

Example output:

```text
BOOT_IMAGE=/boot/vmlinuz-6.x.x root=UUID=<filesystem-uuid> ro quiet splash
```

### 🖆 Inspect Kernel Version

```bash
uname -r
```

Display detailed system information:

```bash
uname -a
```

### 🖆 Inspect Kernel Configuration

If the kernel configuration is available:

```bash
zcat /proc/config.gz | less
```

Some distributions do not enable `/proc/config.gz`.

An alternative location may be:

```bash
/boot/config-$(uname -r)
```

Inspect selected configuration options:

```bash
grep CONFIG_MODULES /boot/config-$(uname -r)
```

### 🖆 Temporary Kernel Parameters

Many bootloaders allow users to edit kernel parameters for a single boot.

This is useful for:

* Troubleshooting startup failures.
* Enabling additional logging.
* Testing kernel options.
* Disabling problematic features temporarily.
* Booting into recovery modes.

Temporary changes do not necessarily modify the persistent bootloader configuration.

# 🗁 Kernel Modules

### 🖆 What Are Kernel Modules?

Kernel modules are components that can be loaded into or removed from a running kernel.

They extend kernel functionality without requiring every feature to be built directly into the kernel image.

Common examples include:

* Network drivers.
* Storage drivers.
* Filesystem support.
* USB device drivers.
* Hardware monitoring drivers.

### 🖆 Built-in Drivers and Loadable Modules

| Type | Description |
|---|---|
| Built-in driver | Compiled directly into the kernel |
| Loadable module | Loaded dynamically when needed |

Some drivers must be built into the kernel or included in the initramfs if they are required to access the root filesystem.

### 🖆 Inspect Loaded Modules

```bash
lsmod
```

Display information about a module:

```bash
modinfo ext4
```

### 🖆 Load and Remove Modules

Load a module:

```bash
sudo modprobe module_name
```

Remove a module:

```bash
sudo modprobe -r module_name
```

The module must be compatible with the running kernel and must not be required by active dependencies.

# 🗁 Kernel Loading Troubleshooting

### 🖆 Kernel Image Missing

Inspect available kernel images:

```bash
ls -lah /boot/vmlinuz*
```

Check installed kernel packages using the package manager appropriate to the distribution.

### 🖆 Initramfs Missing

Inspect available initramfs images:

```bash
ls -lah /boot/initrd*
ls -lah /boot/initramfs*
```

If the required image is missing, regenerate it using the distribution's initramfs management tool.

For Debian and Ubuntu:

```bash
sudo update-initramfs -u -k all
```

For systems using dracut:

```bash
sudo dracut --regenerate-all --force
```

### 🖆 Kernel Cannot Find Root Filesystem

Possible causes include:

* Incorrect `root=` parameter.
* Missing storage driver.
* Missing filesystem driver.
* Incorrect UUID.
* Encrypted volume not unlocked.
* Logical volume not activated.
* Storage device unavailable.

Inspect filesystem identifiers:

```bash
lsblk -f
```

Inspect UUID values:

```bash
sudo blkid
```

Compare the results with the active kernel parameters.

### 🖆 Kernel Panic

A kernel panic occurs when the kernel encounters a critical condition from which it cannot safely continue.

Possible causes include:

* Invalid root filesystem configuration.
* Missing required drivers.
* Corrupted kernel image.
* Incompatible kernel modules.
* Hardware problems.
* Critical kernel bugs.

Inspect available boot logs after a successful boot:

```bash
journalctl -k -b
```

Inspect the previous boot:

```bash
journalctl -k -b -1
```

The previous boot's logs are available only if they were retained.

# 🗁 Practical Kernel Investigation

### 🖆 Inspect the Running Kernel

```bash
uname -r
```

```bash
uname -m
```

```bash
cat /proc/cmdline
```

### 🖆 Inspect Kernel Messages

```bash
dmesg | less
```

Search for storage-related messages:

```bash
dmesg | grep -iE "disk|nvme|scsi|ata"
```

Search for driver-related messages:

```bash
dmesg | grep -iE "driver|module|firmware"
```

### 🖆 Inspect Kernel and Initramfs Files

```bash
ls -lah /boot/
```

```bash
file /boot/vmlinuz-$(uname -r)
```

The kernel filename and available tools may differ across distributions.

### 🖆 Inspect Loaded Kernel Modules

```bash
lsmod
```

```bash
find /lib/modules/$(uname -r) -type f
```

These commands help investigate kernel module availability and loading problems.

# 🗁 Summary

Kernel loading is the process of placing the operating system kernel into memory and transferring execution from the bootloader to the kernel.

The process includes:

* Locating the kernel image.
* Loading the kernel into memory.
* Loading initramfs.
* Decompressing the kernel.
* Passing kernel parameters.
* Initializing kernel subsystems.
* Preparing and mounting the root filesystem.
* Transitioning to normal userspace.

The kernel then takes responsibility for managing hardware, memory, processes, devices, and system resources.

# 🗁 Further Learning

* [Linux Kernel Documentation](https://docs.kernel.org/)
* [Linux Kernel Boot Protocol](https://docs.kernel.org/arch/x86/boot.html)
* [Linux Kernel Parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)
* [dracut Documentation](https://man7.org/linux/man-pages/man8/dracut.8.html)
* [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
