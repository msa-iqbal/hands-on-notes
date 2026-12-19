# Linux Boot Process

The Linux boot process describes how a computer starts, initializes its hardware, loads the Linux kernel, and launches the services required to provide a usable operating system.

When you press the power button, several components work together:

1. Firmware initializes the computer hardware.
2. The firmware identifies a bootable device.
3. A bootloader loads the Linux kernel.
4. The kernel initializes hardware and essential subsystems.
5. The initial RAM filesystem provides temporary tools and drivers.
6. The kernel starts the initial userspace process.
7. The init system starts system services.
8. The system reaches its configured operating state.

Understanding the boot process is essential for Linux administration, troubleshooting, system recovery, and performance optimization.

# 🗁 Overview of the Linux Boot Process

### 🖆 Boot Sequence

A typical Linux boot sequence looks like this:

```text
Power On
   |
   v
BIOS / UEFI Firmware
   |
   v
Hardware Initialization
   |
   v
Boot Device Selection
   |
   v
Bootloader (GRUB)
   |
   v
Linux Kernel Loading
   |
   v
Initramfs Initialization
   |
   v
Root Filesystem Mount
   |
   v
Initial Process (systemd)
   |
   v
System Services
   |
   v
Login Screen / Terminal
   |
   v
Ready to Use
```

The exact sequence depends on the firmware, bootloader, Linux distribution, kernel configuration, and init system.

### 🖆 Main Boot Components

| Component | Responsibility |
|---|---|
| BIOS | Legacy firmware initialization |
| UEFI | Modern firmware initialization |
| Bootloader | Loads the kernel and initramfs |
| Linux kernel | Initializes hardware and operating-system subsystems |
| Initramfs | Provides temporary userspace during early boot |
| Root filesystem | Contains the actual operating-system files |
| systemd | Manages services and system initialization |
| Display manager | Provides a graphical login screen |
| Login shell | Provides a command-line environment |

### 🖆 Cold Boot vs Warm Boot

**Cold boot**

A cold boot starts the computer from a powered-off state.

Typical sequence:

```text
Power Off
   |
   v
Power On
   |
   v
Firmware Initialization
   |
   v
Bootloader
   |
   v
Operating System
```

**Warm boot**

A warm boot restarts the computer without completely removing power.

On Linux:

```bash
sudo reboot
```

Both cold and warm boots normally execute firmware and operating-system initialization stages, although hardware initialization details can differ.

# 🗁 Firmware Initialization

### 🖆 What Is Firmware?

Firmware is low-level software stored in non-volatile memory on hardware components.

System firmware initializes the computer and provides the mechanisms needed to locate and start an operating system.

The two major PC firmware approaches are:

* BIOS (Basic Input/Output System).
* UEFI (Unified Extensible Firmware Interface).

### 🖆 Hardware Initialization

During startup, firmware initializes and checks essential hardware components, such as:

* CPU.
* RAM.
* Motherboard components.
* Storage controllers.
* Graphics hardware.
* USB controllers.
* Input devices.

Firmware may perform a Power-On Self-Test (POST) to detect hardware problems.

### 🖆 Power-On Self-Test (POST)

POST is a firmware operation that checks whether essential hardware is functioning sufficiently for startup.

Possible problems include:

* Missing or faulty RAM.
* CPU initialization failure.
* Storage device detection problems.
* Graphics initialization errors.
* Motherboard hardware failures.

Some firmware implementations display error messages, diagnostic codes, or beep patterns.

### 🖆 Boot Device Detection

After initialization, firmware identifies available boot devices.

Examples include:

* Internal SSD.
* Internal HDD.
* USB flash drive.
* External USB drive.
* Network boot server.
* Optical disc.

The firmware uses its configured boot order or boot-selection menu to determine which device to start.

# 🗁 BIOS and UEFI Boot Modes

### 🖆 BIOS Boot Mode

Traditional BIOS firmware generally uses the Master Boot Record (MBR) boot mechanism.

A simplified BIOS boot sequence:

```text
BIOS
  |
  v
Select Boot Device
  |
  v
Read MBR
  |
  v
Execute Bootloader Code
  |
  v
Load Operating System
```

BIOS-based systems commonly use MBR partitioning, although the firmware boot mechanism and disk partitioning scheme are separate concepts.

### 🖆 UEFI Boot Mode

UEFI is the modern firmware interface used by most contemporary computers.

UEFI can load boot applications from an EFI System Partition (ESP).

A simplified UEFI boot sequence:

```text
UEFI Firmware
      |
      v
Initialize Hardware
      |
      v
Read UEFI Boot Entries
      |
      v
Locate EFI System Partition
      |
      v
Load EFI Boot Application
      |
      v
GRUB / Other Bootloader
      |
      v
Linux Kernel
```

### 🖆 BIOS vs UEFI

| Feature | BIOS | UEFI |
|---|---|---|
| Architecture | Legacy firmware interface | Modern firmware interface |
| Boot mechanism | Traditional boot sector | EFI boot applications |
| Typical partitioning | MBR | GPT commonly |
| Boot configuration | Firmware settings | UEFI boot variables |
| Secure Boot | Not natively supported | Supported |
| Boot management | Limited | More flexible |

### 🖆 Identify the Current Boot Mode

Check whether the EFI variables directory exists:

```bash
ls /sys/firmware/efi
```

If the directory exists, Linux was generally booted in UEFI mode.

A simple check:

```bash
if [ -d /sys/firmware/efi ]; then
    echo "UEFI boot mode"
else
    echo "Legacy BIOS boot mode"
fi
```

### 🖆 Inspect UEFI Boot Entries

On a UEFI-booted system, install `efibootmgr` if necessary:

```bash
sudo apt install efibootmgr
```

Display firmware boot entries:

```bash
sudo efibootmgr
```

Example:

```text
BootCurrent: 0001
BootOrder: 0001,0002,0003
Boot0001* ubuntu
Boot0002* UEFI USB Device
Boot0003* UEFI Network
```

The output shows configured boot entries and their order.

# 🗁 Boot Device and Partition Discovery

### 🖆 List Available Disks

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Example:

```text
NAME        FSTYPE   SIZE MOUNTPOINTS
nvme0n1              512G
├─nvme0n1p1 vfat     512M /boot/efi
├─nvme0n1p2 ext4       2G /boot
└─nvme0n1p3 ext4   509.5G /
```

The actual partition layout depends on the distribution and installation configuration.

### 🖆 Identify the EFI System Partition

```bash
lsblk -f
```

Look for a partition with:

* FAT32 or `vfat` filesystem.
* EFI System Partition type.
* Common mount point `/boot/efi`.

Inspect the mount:

```bash
findmnt /boot/efi
```

### 🖆 Inspect Mounted Filesystems

```bash
findmnt
```

Display the root filesystem:

```bash
findmnt /
```

Display boot-related mounts:

```bash
findmnt /boot
findmnt /boot/efi
```

Some systems do not have a separate `/boot` partition.

# 🗁 Bootloader

### 🖆 What Is a Bootloader?

A bootloader is a program that prepares and loads an operating-system kernel.

Its main responsibilities include:

* Locating the operating-system kernel.
* Loading the kernel into memory.
* Loading the initial RAM filesystem.
* Passing kernel command-line parameters.
* Providing boot-selection options.

Common Linux bootloaders include:

* GRUB.
* systemd-boot.
* U-Boot.
* SYSLINUX.

GRUB is widely used by Ubuntu and many other Linux distributions.

### 🖆 GRUB Boot Menu

GRUB can display a menu that allows users to choose between different boot entries.

Examples:

* Normal Linux boot.
* Previous kernel versions.
* Recovery mode.
* Other installed operating systems.

### 🖆 Kernel and Initramfs Selection

A GRUB configuration entry commonly references a Linux kernel and initramfs image.

Example:

```text
linux   /boot/vmlinuz-6.x root=UUID=xxxx ro quiet splash
initrd  /boot/initrd.img-6.x
```

The exact paths and parameters vary between distributions.

### 🖆 Kernel Boot Parameters

The bootloader passes parameters to the Linux kernel.

Common examples:

| Parameter | Purpose |
|---|---|
| `root=` | Identifies the root filesystem |
| `ro` | Initially mounts the root filesystem read-only |
| `rw` | Requests read-write mounting |
| `quiet` | Reduces boot messages |
| `splash` | Enables graphical boot presentation when supported |
| `systemd.unit=` | Selects a systemd unit target |
| `single` | Requests a single-user boot mode in compatible configurations |

Display the current kernel command line:

```bash
cat /proc/cmdline
```

### 🖆 Inspect GRUB Configuration

Display the generated GRUB configuration:

```bash
sudo less /boot/grub/grub.cfg
```

The generated configuration should normally be managed through the distribution's GRUB configuration tools rather than edited directly.

# 🗁 Linux Kernel Initialization

### 🖆 What Happens When the Kernel Loads?

After the bootloader loads the kernel, execution transfers to the Linux kernel.

The kernel begins initializing the operating system.

Its responsibilities include:

* Initializing CPU-specific functionality.
* Setting up memory management.
* Initializing interrupt handling.
* Detecting hardware.
* Loading built-in drivers.
* Initializing kernel subsystems.
* Preparing process scheduling.
* Mounting the initial RAM filesystem.

### 🖆 Kernel Hardware Detection

The kernel discovers and initializes available hardware.

Examples:

* Storage controllers.
* USB devices.
* Network interfaces.
* Graphics devices.
* Audio devices.
* Input devices.

Hardware drivers may be built into the kernel or loaded as kernel modules.

### 🖆 Inspect Kernel Messages

Display kernel messages:

```bash
dmesg
```

Display recent kernel messages:

```bash
dmesg | tail -n 50
```

Display messages with timestamps:

```bash
dmesg -T
```

On systems where kernel messages require elevated privileges:

```bash
sudo dmesg
```

### 🖆 Inspect Kernel Version

```bash
uname -r
```

Display complete kernel information:

```bash
uname -a
```

### 🖆 Inspect Loaded Kernel Modules

```bash
lsmod
```

Display information about a module:

```bash
modinfo module_name
```

Replace `module_name` with the actual kernel module name.

# 🗁 Initial RAM Filesystem

### 🖆 What Is Initramfs?

Initramfs (initial RAM filesystem) is a temporary root filesystem loaded into memory during early Linux startup.

It provides the tools, scripts, and drivers needed to prepare the actual root filesystem.

The bootloader usually loads both:

* Linux kernel image.
* Initramfs image.

### 🖆 Why Initramfs Is Needed

Some systems cannot mount their actual root filesystem immediately after the kernel starts.

For example, the root filesystem may depend on:

* Storage controller drivers.
* NVMe drivers.
* RAID configuration.
* LVM volumes.
* Encrypted disk unlocking.
* Filesystem modules.

Initramfs provides the environment needed to initialize these dependencies.

### 🖆 Initramfs Boot Sequence

```text
Bootloader
    |
    v
Load Linux Kernel
    |
    v
Load Initramfs into Memory
    |
    v
Kernel Executes Early Userspace
    |
    v
Load Required Drivers
    |
    v
Discover Root Filesystem
    |
    v
Unlock / Activate Storage
    |
    v
Mount Actual Root Filesystem
    |
    v
Switch to Real Root
    |
    v
Start Init System
```

### 🖆 Inspect Initramfs Images

On Ubuntu and Debian:

```bash
ls -lh /boot/initrd.img-*
```

The initramfs filename normally includes the kernel version.

### 🖆 Inspect Initramfs Contents

Install `initramfs-tools` if required:

```bash
sudo apt install initramfs-tools
```

List image contents:

```bash
lsinitramfs /boot/initrd.img-$(uname -r)
```

This helps identify included drivers, scripts, and configuration files.

### 🖆 Rebuild Initramfs

On Ubuntu and Debian:

```bash
sudo update-initramfs -u
```

Update the initramfs for all installed kernel versions:

```bash
sudo update-initramfs -u -k all
```

Generate an initramfs for a specific installed kernel:

```bash
sudo update-initramfs -c -k VERSION
```

Replace `VERSION` with the exact installed kernel version.

# 🗁 Mount the Root Filesystem

### 🖆 What Is the Root Filesystem?

The root filesystem is the primary filesystem mounted at `/`.

It contains the operating-system directory hierarchy, including:

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── sys
├── tmp
├── usr
└── var
```

### 🖆 Initial Root Mount

During early startup, the kernel and initramfs environment locate and prepare the actual root filesystem.

The root filesystem may reside on:

* A physical disk partition.
* An LVM logical volume.
* An encrypted volume.
* A software RAID device.
* A network-based storage system.

### 🖆 Read-Only Root Mount

Linux commonly mounts the root filesystem read-only during early boot.

After essential initialization and filesystem checks, the root filesystem can be remounted read-write.

This helps support filesystem consistency during startup.

### 🖆 Verify the Root Filesystem

```bash
findmnt /
```

Display filesystem usage:

```bash
df -h /
```

Display the root device:

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
```

# 🗁 Init System and Userspace Startup

### 🖆 What Is an Init System?

After the actual root filesystem is prepared, the kernel starts the initial userspace process.

This process has PID 1.

The init system is responsible for starting and managing the userspace environment.

Common Linux init systems include:

* systemd.
* SysVinit.
* OpenRC.
* runit.

Modern Ubuntu and many other Linux distributions use systemd.

### 🖆 Understand PID 1

PID 1 is the first userspace process started by the kernel.

On a system using systemd:

```bash
ps -p 1 -o pid,comm,args
```

Example:

```text
PID  COMMAND  COMMAND
1    systemd  /sbin/init
```

The executable path and displayed command may differ depending on the distribution.

### 🖆 systemd Initialization

systemd manages system startup through units and targets.

It can start:

* Device-management services.
* Filesystem mounts.
* Network services.
* Logging services.
* System daemons.
* Graphical login services.

### 🖆 Display the Current System Target

```bash
systemctl get-default
```

Common targets include:

| Target | Purpose |
|---|---|
| `poweroff.target` | Shut down the system |
| `rescue.target` | Minimal rescue environment |
| `multi-user.target` | Multi-user command-line environment |
| `graphical.target` | Graphical multi-user environment |
| `reboot.target` | Restart the system |

### 🖆 Inspect the Boot Target

```bash
systemctl list-units --type=target
```

Display the dependency tree of the default target:

```bash
systemctl list-dependencies default.target
```

# 🗁 Start System Services

### 🖆 What Are System Services?

System services are background processes that provide operating-system functionality.

Examples include:

* SSH server.
* NetworkManager.
* Cron.
* Logging services.
* Display manager.
* Database services.
* Web servers.

### 🖆 Inspect Running Services

```bash
systemctl list-units --type=service
```

Display enabled services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

### 🖆 Check a Specific Service

For example:

```bash
systemctl status NetworkManager
```

Check SSH:

```bash
systemctl status ssh
```

### 🖆 Inspect Startup Time

Display overall boot duration:

```bash
systemd-analyze
```

Display service startup times:

```bash
systemd-analyze blame
```

Display the boot critical chain:

```bash
systemd-analyze critical-chain
```

These commands help identify services and dependencies that contribute to boot time.

# 🗁 Graphical Login and Desktop Startup

### 🖆 What Is a Display Manager?

A display manager provides the graphical login screen.

Common display managers include:

| Display Manager | Description |
|---|---|
| GDM | GNOME Display Manager |
| SDDM | Simple Desktop Display Manager |
| LightDM | Lightweight Display Manager |

### 🖆 Check the Display Manager

```bash
systemctl status display-manager
```

Inspect the display manager service:

```bash
systemctl show display-manager
```

### 🖆 Graphical Target

On systems configured for graphical startup, systemd generally activates:

```text
graphical.target
```

This target brings up the graphical login environment and its required services.

### 🖆 Switch Between Graphical and Command-Line Targets

Set graphical startup as the default:

```bash
sudo systemctl set-default graphical.target
```

Set command-line multi-user startup as the default:

```bash
sudo systemctl set-default multi-user.target
```

Change the target for the current session:

```bash
sudo systemctl isolate multi-user.target
```

Return to graphical mode:

```bash
sudo systemctl isolate graphical.target
```

The availability and behavior of targets depend on the installed system components.

# 🗁 Inspect the Complete Boot Process

### 🖆 Display Boot Time

```bash
systemd-analyze
```

Example:

```text
Startup finished in 3.2s (kernel) + 8.5s (userspace) = 11.7s
graphical.target reached after 8.4s in userspace.
```

The values are illustrative and vary by hardware and configuration.

### 🖆 Display Service Startup Times

```bash
systemd-analyze blame
```

This lists services according to their recorded startup time.

A service with a long startup duration is not necessarily responsible for delaying the overall boot process.

### 🖆 Display the Critical Boot Chain

```bash
systemd-analyze critical-chain
```

This shows important unit dependencies and timing relationships.

### 🖆 Display Current Boot Logs

```bash
journalctl -b
```

Display only warnings and errors:

```bash
journalctl -b -p warning
```

Display kernel messages from the current boot:

```bash
journalctl -b -k
```

### 🖆 Display Previous Boot Logs

```bash
journalctl -b -1
```

This requires persistent journal data to be available for the previous boot.

### 🖆 Display Boot Messages in Reverse Order

```bash
journalctl -b -r
```

This is useful when inspecting recent startup or runtime messages.

# 🗁 Troubleshoot Linux Boot Problems

### 🖆 Problem: Computer Does Not Detect a Bootable Device

Possible causes:

* Incorrect boot order.
* Missing bootloader.
* Damaged EFI System Partition.
* Incorrect firmware boot mode.
* Disconnected storage device.
* Damaged storage hardware.

Useful checks:

```bash
lsblk -f
sudo efibootmgr
```

The `efibootmgr` command applies to UEFI systems.

### 🖆 Problem: GRUB Does Not Appear

Possible causes:

* Firmware boot entry is missing.
* GRUB installation is damaged.
* Incorrect boot device selected.
* Another operating system changed the boot order.
* Firmware configuration changed between UEFI and legacy modes.

Investigate the boot mode and available EFI boot entries before modifying the bootloader.

### 🖆 Problem: Kernel Panic

A kernel panic occurs when the kernel encounters a condition from which it cannot safely continue.

Possible causes:

* Kernel bugs.
* Faulty hardware.
* Incompatible kernel modules.
* Corrupted root filesystem.
* Missing required drivers.
* Incorrect kernel boot parameters.

Useful diagnostic sources include:

* Kernel panic messages on the screen.
* Previous boot logs.
* Recovery mode.
* An older installed kernel.

### 🖆 Problem: Unable to Mount Root Filesystem

Possible causes:

* Incorrect root device identifier.
* Missing storage driver.
* Corrupted filesystem.
* Incorrect initramfs.
* Encrypted volume not unlocked.
* LVM volume not activated.

Inspect block devices:

```bash
lsblk -f
```

Inspect kernel messages:

```bash
dmesg | grep -iE 'mount|root|filesystem|error'
```

Check the current kernel command line:

```bash
cat /proc/cmdline
```

### 🖆 Problem: Initramfs Emergency Shell

If Linux cannot locate or mount the actual root filesystem, startup may stop in an initramfs emergency shell.

Typical messages may include:

```text
ALERT! UUID=xxxx does not exist.
BusyBox built-in shell
(initramfs)
```

Investigate available devices:

```bash
blkid
```

Display block devices:

```bash
ls /dev
```

Check whether the expected root partition is detected.

If the device exists but its filesystem or storage configuration is unavailable, investigate the relevant drivers, encryption, RAID, or LVM setup.

### 🖆 Problem: System Boots into Emergency Mode

A system may enter emergency mode because of:

* Invalid `/etc/fstab` entries.
* Missing required mount devices.
* Filesystem errors.
* Failed critical services.
* Incorrect mount dependencies.

Inspect failed units:

```bash
systemctl --failed
```

Inspect boot errors:

```bash
journalctl -b -p err
```

Inspect filesystem configuration:

```bash
cat /etc/fstab
```

Check filesystem mounts:

```bash
findmnt --verify
```

Correct the underlying configuration before restarting.

### 🖆 Problem: Graphical Login Screen Does Not Appear

Check the default target:

```bash
systemctl get-default
```

Check the display manager:

```bash
systemctl status display-manager
```

Inspect failed units:

```bash
systemctl --failed
```

Inspect display manager logs:

```bash
journalctl -b -u display-manager
```

The actual display manager may be GDM, SDDM, LightDM, or another implementation.

# 🗁 Recovery and Maintenance

### 🖆 Boot an Older Kernel

If a newly installed kernel causes startup problems, GRUB may provide an option to boot an older installed kernel.

General procedure:

1. Restart the computer.
2. Open the GRUB menu.
3. Select the advanced options entry.
4. Choose an older installed kernel.
5. Allow Linux to start.
6. Investigate the new kernel and its associated drivers.

Menu labels vary by distribution and GRUB configuration.

### 🖆 Boot into Recovery Mode

Ubuntu commonly provides a recovery-mode entry through GRUB's advanced options.

Recovery environments may provide:

* Filesystem checks.
* Package repair.
* Root shell access.
* Bootloader repair.
* Network configuration.

The available recovery tools depend on the distribution and installation.

### 🖆 Rebuild GRUB Configuration

On Ubuntu and Debian:

```bash
sudo update-grub
```

This regenerates the GRUB menu configuration using the installed kernels and detected operating systems.

### 🖆 Rebuild Initramfs

On Ubuntu and Debian:

```bash
sudo update-initramfs -u -k all
```

Rebuilding initramfs may help after changes to storage drivers, encryption configuration, or other early-boot dependencies.

### 🖆 Inspect Filesystem Configuration

```bash
sudo nano /etc/fstab
```

Validate mount configuration:

```bash
findmnt --verify
```

Test configured mounts:

```bash
sudo mount -a
```

Check the output for errors before restarting the system.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Your Boot Mode

Run:

```bash
if [ -d /sys/firmware/efi ]; then
    echo "UEFI"
else
    echo "Legacy BIOS"
fi
```

Record the result.

### 🖆 Exercise: Inspect Boot Devices

Run:

```bash
lsblk -f
findmnt /
findmnt /boot
findmnt /boot/efi
```

Identify:

* Your root partition.
* Your boot partition, if present.
* Your EFI System Partition, if present.
* The filesystem types.

### 🖆 Exercise: Inspect GRUB and Kernel Information

Run:

```bash
uname -r
cat /proc/cmdline
ls -lh /boot/
```

Identify the running kernel version and available kernel and initramfs images.

### 🖆 Exercise: Inspect Initramfs

Run:

```bash
lsinitramfs /boot/initrd.img-$(uname -r) | head -n 50
```

Identify some of the drivers and scripts included in the image.

### 🖆 Exercise: Analyze Boot Performance

Run:

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

Record:

* Kernel startup duration.
* Userspace startup duration.
* Total startup duration.
* Services with the longest recorded startup times.
* Units appearing in the critical boot chain.

### 🖆 Exercise: Inspect Boot Logs

Run:

```bash
journalctl -b
journalctl -b -p warning
journalctl -b -k
```

Identify warnings and errors from the current boot.

### 🖆 Exercise: Inspect Failed Services

Run:

```bash
systemctl --failed
```

Choose a failed service, inspect its status, and examine its journal logs.

### 🖆 Exercise: Explore Boot Recovery

Using a disposable virtual machine:

1. Open the GRUB menu.
2. Inspect the advanced boot options.
3. Identify available kernel versions.
4. Explore the recovery-mode entry.
5. Return to normal startup.

Do not intentionally corrupt the bootloader or filesystem on a production system.

# 🗁 Knowledge Check

1. What happens when a computer is powered on?
2. What is the purpose of firmware?
3. What is POST?
4. What is the difference between BIOS and UEFI?
5. What is the role of a bootloader?
6. What is GRUB?
7. What does the Linux kernel initialize during startup?
8. Why does Linux use initramfs?
9. What is the root filesystem?
10. What is PID 1?
11. What is systemd responsible for?
12. What is the difference between `multi-user.target` and `graphical.target`?
13. Which command displays the current kernel command line?
14. Which command displays boot performance information?
15. How can you inspect logs from the previous boot?
16. What can cause an initramfs emergency shell?
17. Why might Linux enter emergency mode?
18. How can you inspect failed systemd services?

# 🗁 Key Takeaways

* The Linux boot process begins with firmware initialization.
* BIOS and UEFI provide different firmware boot mechanisms.
* The bootloader loads the Linux kernel and initramfs.
* The kernel initializes hardware, memory management, and operating-system subsystems.
* Initramfs prepares the environment needed to access the actual root filesystem.
* PID 1 starts the userspace initialization process.
* systemd manages services and system targets on modern Ubuntu installations.
* Display managers provide graphical login functionality.
* `systemd-analyze` helps investigate boot performance.
* `journalctl` and kernel messages provide essential diagnostic information.
* Understanding boot stages makes it easier to diagnose bootloader, kernel, filesystem, and service failures.

# 🗁 Further Reading

* [Linux Kernel Documentation](https://docs.kernel.org/)
* [GNU GRUB Manual](https://www.gnu.org/software/grub/manual/)
* [UEFI Specifications](https://uefi.org/specifications)
* [systemd Documentation](https://systemd.io/)
* [systemd-analyze Manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html)
* [initramfs-tools Documentation](https://manpages.ubuntu.com/manpages/latest/en/man8/update-initramfs.8.html)
* [Linux Boot Process Documentation](https://docs.kernel.org/admin-guide/)
