# Linux and Windows Dual Boot

**Dual boot** allows you to install and run two operating systems on the same computer. For example, you can install Ubuntu and Windows on one computer and choose which operating system to start whenever you turn it on.

A bootloader manages this selection. On many Linux systems, **GRUB (GRand Unified Bootloader)** provides a menu where you can select Ubuntu, Windows Boot Manager, or another installed operating system.

This guide covers dual-boot architecture, preparation, installation, GRUB configuration, shared storage, troubleshooting, and safely removing Linux from a dual-boot system.

# 🗁 Understand Dual-Boot Architecture

### 🖆 How Dual Boot Works

A typical Linux and Windows dual-boot system works as follows:

1. The computer firmware initializes the hardware.
2. BIOS or UEFI identifies an available bootloader.
3. GRUB displays the operating-system selection menu.
4. You select Windows or Linux.
5. GRUB loads the selected operating system's boot components.

```mermaid
flowchart TD
    A["Computer Power On"] --> B["BIOS / UEFI"]
    B --> C["Bootloader"]
    C --> D["GRUB Menu"]

    D --> E["Ubuntu"]
    D --> F["Windows"]

    E --> G["Linux Kernel"]
    G --> H["Linux System"]

    F --> I["Windows Boot Manager"]
    I --> J["Windows System"]
```

### 🖆 Typical Disk Layout

A UEFI-based dual-boot system commonly uses a GPT partition table.

Example:

| Partition | Filesystem | Purpose |
|---|---|---|
| EFI System Partition | FAT32 | Stores bootloader files |
| Microsoft Reserved | MSR | Windows partition management |
| Windows partition | NTFS | Windows operating system |
| Windows Recovery | NTFS | Windows recovery environment |
| Linux root | ext4 | Linux operating system |
| Linux home | ext4 | Linux user files |
| Swap | Swap | Optional Linux swap space |

The actual partition layout depends on the installation method and operating-system configuration.

### 🖆 Understand the EFI System Partition

The **EFI System Partition (ESP)** stores bootloader files used by UEFI firmware.

It is commonly formatted as FAT32 and mounted in Linux at:

```bash
/boot/efi
```

Inspect the partition layout:

```bash
lsblk -f
```

Check the mount point:

```bash
findmnt /boot/efi
```

A dual-boot installation normally reuses the existing EFI System Partition rather than creating another one.

Do not format the existing Windows EFI System Partition when installing Linux alongside Windows.

### 🖆 UEFI vs Legacy BIOS Dual Boot

| Feature | UEFI | Legacy BIOS |
|---|---|---|
| Partition table | Usually GPT | Commonly MBR |
| Boot method | EFI applications | Boot sector |
| Bootloader location | EFI System Partition | Disk boot area |
| Secure Boot | Supported | Not supported |
| Boot management | UEFI boot entries | BIOS boot order |

For modern computers, installing both operating systems in UEFI mode is generally preferable.

# 🗁 Prepare Windows for Dual Boot

### 🖆 Check Windows Boot Mode

Before installing Linux, identify whether Windows uses UEFI or Legacy BIOS mode.

1. Press `Win + R`.
2. Type:

```text
msinfo32
```

1. Press Enter.
2. Find **BIOS Mode**.

Possible values:

* `UEFI`: Windows uses UEFI boot mode.
* `Legacy`: Windows uses Legacy BIOS boot mode.

Install Linux using the same firmware mode to avoid bootloader compatibility problems.

### 🖆 Check the Windows Partition Layout

Open Disk Management:

```text
diskmgmt.msc
```

You can also inspect disks using PowerShell:

```powershell
Get-Disk
```

List partitions:

```powershell
Get-Partition
```

Identify:

* EFI System Partition
* Windows system partition
* Recovery partitions
* Available unallocated space

### 🖆 Back Up Important Data

Before changing partitions or installing another operating system, back up important files.

Recommended backup locations:

* External hard drive
* USB storage device
* Network storage
* Cloud storage

A backup is especially important before resizing partitions or modifying boot configuration.

### 🖆 Disable Windows Fast Startup

Windows Fast Startup uses a form of hibernation. It can leave NTFS volumes in a hibernated state, which may prevent Linux from safely accessing them.

Open Control Panel:

1. Select **Power Options**.
2. Select **Choose what the power buttons do**.
3. Select **Change settings that are currently unavailable**.
4. Disable **Turn on fast startup**.
5. Save the changes.

You can also disable hibernation using an elevated Command Prompt:

```powershell
powercfg /h off
```

This disables hibernation and Fast Startup.

### 🖆 Understand BitLocker

BitLocker protects Windows data through disk encryption.

Check its status using an elevated Command Prompt:

```powershell
manage-bde -status
```

If BitLocker is enabled:

* Keep your recovery key somewhere safe.
* Understand that firmware or boot configuration changes may trigger recovery-key verification.
* Follow your organization's encryption policy if the device is managed.

# 🗁 Create Space for Linux

### 🖆 Open Disk Management

Press:

```text
Win + R
```

Enter:

```text
diskmgmt.msc
```

Disk Management displays the existing partitions and available disk space.

### 🖆 Shrink the Windows Partition

1. Right-click the Windows system partition, usually `C:`.
2. Select **Shrink Volume**.
3. Enter the amount of space to shrink.
4. Select **Shrink**.

Windows will create unallocated space.

Do not create a new Windows volume in this space if you intend to use it for Linux.

### 🖆 Understand Unallocated Space

Unallocated space is disk space that does not currently belong to a partition.

The Linux installer can use this space to create Linux partitions without formatting the existing Windows partition.

### 🖆 Recommended Linux Space

The following is an example layout, not a mandatory partition scheme.

| Partition | Suggested Size | Purpose |
|---|---:|---|
| EFI System Partition | Existing ESP | Shared UEFI boot files |
| Root `/` | 40–60 GB or more | Linux system and applications |
| Home `/home` | Remaining space, optional | User files |
| Swap | Optional | Swap space or hibernation support |

For a simple installation, a single Linux root partition is sufficient. A separate home partition is optional.

# 🗁 Install Linux Alongside Windows

### 🖆 Create a Linux Installation USB

Download an Ubuntu ISO image:

[Ubuntu Official Website](https://ubuntu.com/download)

Create a bootable USB using a suitable tool, such as:

* Rufus
* balenaEtcher
* Ventoy

### 🖆 Boot from the USB

1. Connect the bootable USB.
2. Restart the computer.
3. Open the firmware boot menu.
4. Select the USB device's UEFI entry.
5. Start the Linux installer.

Use the same firmware mode that Windows uses.

### 🖆 Choose the Installation Type

Some Linux installers provide an option similar to:

**Install Ubuntu alongside Windows Boot Manager**

If available, this option can automatically configure the partitions and bootloader.

Review the proposed disk changes before confirming installation.

### 🖆 Manual Partitioning

If you choose manual partitioning, identify the unallocated space and create the Linux partitions.

A typical configuration includes:

| Mount Point | Filesystem | Purpose |
|---|---|---|
| `/` | ext4 | Linux root filesystem |
| `/home` | ext4 | Optional user data partition |
| Swap | swap | Optional swap space |
| `/boot/efi` | Existing FAT32 ESP | UEFI boot files |

Select the existing EFI System Partition and assign it to `/boot/efi`.

**Do not select the format option for the existing EFI System Partition.**

Do not format the Windows partitions.

### 🖆 Install the Bootloader

For a UEFI installation, the installer normally places the Linux bootloader files in the EFI System Partition and creates a UEFI boot entry.

Allow the installer to configure the bootloader.

### 🖆 Complete Installation

1. Review the installation summary.
2. Confirm the partition changes.
3. Complete the installation.
4. Restart the computer.
5. Remove the installation USB when prompted.

If GRUB is configured correctly, its menu should provide access to the installed operating systems.

# 🗁 Configure the GRUB Dual-Boot Menu

### 🖆 Check Windows Detection

GRUB may use `os-prober` to identify other installed operating systems.

Check whether it is installed:

```bash
dpkg -l os-prober
```

Install it if necessary:

```bash
sudo apt update
sudo apt install os-prober
```

### 🖆 Enable Operating-System Detection

Open the GRUB configuration file:

```bash
sudo nano /etc/default/grub
```

Find or add:

```bash
GRUB_DISABLE_OS_PROBER=false
```

Save the file and regenerate the GRUB configuration:

```bash
sudo update-grub
```

If Windows is detected, the output should contain a message similar to:

```text
Found Windows Boot Manager
```

Windows detection depends on the installed `os-prober` package, GRUB configuration, and the system's partition layout.

### 🖆 Inspect GRUB Menu Entries

You can inspect generated menu entries using:

```bash
grep -n "menuentry" /boot/grub/grub.cfg
```

This command displays menu-entry definitions and their line numbers.

For a more detailed view of the generated menu:

```bash
grep -E "menuentry |submenu " /boot/grub/grub.cfg
```

GRUB menu entries can contain nested submenus. The displayed line number is not the same as the menu-entry index.

### 🖆 Display the GRUB Menu

Open the configuration file:

```bash
sudo nano /etc/default/grub
```

Set the following values:

```bash
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=5
```

This configures GRUB to display its menu for five seconds.

Apply the changes:

```bash
sudo update-grub
```

### 🖆 Set the Default Operating System

GRUB can select the default operating system using a numeric menu index or a menu-entry title.

For example:

```bash
GRUB_DEFAULT=0
```

This selects the first top-level menu entry.

You can also use a menu-entry title, such as:

```bash
GRUB_DEFAULT="Windows Boot Manager (on /dev/nvme0n1p1)"
```

The title must match the actual generated menu entry.

### 🖆 Dual-Boot Configuration

When Linux and Windows are installed on the same computer, **GRUB** allows you to choose which operating system starts by default.

### 🖆 Find the OS Menu Entry Number

Restart your computer and look at the **GRUB boot menu**.

Identify the operating system you want to start automatically and note its position in the menu.

![Dual-Boot Configuration](https://res.cloudinary.com/p2s6wtaa/image/upload/v1788516898/dual-boot-configuration-1.png)

> **Note:** GRUB menu entries are numbered starting from **`0`**, not `1`.

For example:

```text
0 → Ubuntu
1 → Advanced options for Ubuntu
2 → Windows Recovery
3 → Another OS
4 → Windows OS
```

If **Windows OS** is entry `4`, you can set it as the default boot option.

The example assumes these are the actual top-level entries in your generated GRUB menu. Submenu entries and changes in detected operating systems can affect the menu structure.

### 🖆 Edit the GRUB Configuration

Open the GRUB configuration file:

```bash
sudo nano /etc/default/grub
```

Find:

```text
GRUB_DEFAULT=0
```

Change it to:

```text
GRUB_DEFAULT=4
```

![GRUB_DEFAULT Configuration](https://res.cloudinary.com/p2s6wtaa/image/upload/v1788517850/system-dual-boot-configuration-2.png)

Save and exit **nano**:

```text
Ctrl + X
Y
Enter
```

### 🖆 Apply the GRUB Configuration

Run:

```bash
sudo update-grub
```

This regenerates the GRUB configuration.

If `os-prober` is installed and enabled and Windows is detected, you should see GRUB reporting the Windows Boot Manager entry.

### 🖆 Restart the Computer

```bash
sudo systemctl reboot -i
```

After restarting, GRUB will automatically select the configured default entry.

The `-i` option tells systemd to ignore inhibitor locks. For a normal restart, you can simply use:

```bash
sudo reboot
```

> **Important:** The menu position can change after adding, removing, or updating operating systems. If the default entry stops pointing to the intended OS, check the GRUB menu again and update `GRUB_DEFAULT`.

### 🖆 Use a Menu Title Instead of a Number

Numeric menu indexes can become unreliable when the menu structure changes.

An alternative is to use the exact menu-entry title:

```bash
GRUB_DEFAULT="Windows Boot Manager (on /dev/nvme0n1p1)"
```

For a submenu entry, GRUB supports a submenu path separated by `>`:

```bash
GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 6.x.x"
```

Use the actual titles from your generated GRUB configuration rather than copying these examples literally.

After changing the value, regenerate the configuration:

```bash
sudo update-grub
```

# 🗁 Manage UEFI Boot Entries

### 🖆 Inspect UEFI Boot Entries

Use `efibootmgr` to inspect firmware boot entries:

```bash
sudo efibootmgr -v
```

Example output:

```text
BootCurrent: 0001
BootOrder: 0001,0000
Boot0000* Windows Boot Manager
Boot0001* ubuntu
```

### 🖆 Understand BootOrder

`BootOrder` determines the order in which UEFI firmware attempts available boot entries.

For example:

```text
BootOrder: 0001,0000
```

This means the firmware tries entry `0001` before entry `0000`.

### 🖆 Change UEFI Boot Order

You can change the firmware boot order with:

```bash
sudo efibootmgr -o 0001,0000
```

Replace the values with the actual boot-entry identifiers from your system.

### 🖆 Understand UEFI Boot Manager vs GRUB

These are separate boot-management layers:

* **UEFI Boot Manager:** Firmware-level selection of EFI applications.
* **GRUB:** Linux bootloader that can provide a menu for selecting Linux kernels and other operating systems.

Changing the UEFI boot order does not necessarily change the default operating system selected inside GRUB.

# 🗁 Access Windows Partitions from Linux

### 🖆 Identify Windows Partitions

Use:

```bash
lsblk -f
```

Look for NTFS partitions.

Example:

```text
NAME        FSTYPE LABEL
nvme0n1
├─nvme0n1p1 vfat   EFI
├─nvme0n1p2
├─nvme0n1p3 ntfs   Windows
└─nvme0n1p4 ntfs   Recovery
```

### 🖆 Mount a Windows Partition

Create a mount directory:

```bash
sudo mkdir -p /mnt/windows
```

Mount the partition:

```bash
sudo mount -t ntfs3 /dev/nvme0n1p3 /mnt/windows
```

Replace `/dev/nvme0n1p3` with the actual NTFS partition.

### 🖆 Inspect Windows Files

```bash
ls -la /mnt/windows
```

You may see directories such as:

```text
Windows
Users
Program Files
Program Files (x86)
```

### 🖆 Unmount the Windows Partition

Before shutting down or removing the mounted filesystem:

```bash
sudo umount /mnt/windows
```

### 🖆 Understand NTFS Hibernation Problems

If Windows was hibernated or Fast Startup was used, Linux may refuse to mount its NTFS partition read-write.

The preferred solution is to boot into Windows, disable Fast Startup and hibernation, and perform a full Windows shutdown.

Do not force a read-write mount of a hibernated Windows partition because it can cause filesystem inconsistency or data loss.

# 🗁 Understand Shared Data Partitions

### 🖆 Why Use a Shared Partition?

A shared data partition allows Windows and Linux to access common files without storing them separately in each operating system.

Common uses include:

* Documents
* Images
* Videos
* Project files
* Backups
* General data

### 🖆 Create a Shared Data Partition

You can create a separate NTFS partition using Windows Disk Management or a Linux partitioning tool.

If created from Windows:

1. Open Disk Management.
2. Select available unallocated space.
3. Create a new volume.
4. Format it as NTFS.
5. Assign a drive letter.

Linux can access the partition through the NTFS filesystem driver.

### 🖆 Choose a Filesystem

| Filesystem | Windows Support | Linux Support | Typical Use |
|---|---|---|---|
| NTFS | Native | Read/write | Shared Windows and Linux data |
| FAT32 | Native | Native | Small removable storage |
| exFAT | Native | Native | External drives and shared storage |
| ext4 | Not native | Native | Linux system and data |

NTFS is a practical choice for a shared internal data partition between Windows and Linux.

### 🖆 Understand File Permissions

NTFS permissions and Linux ownership do not map directly in the same way as native Linux filesystems.

Mount options can influence how Linux presents ownership and permissions.

For example:

```bash
sudo mount -t ntfs3 -o uid=1000,gid=1000 /dev/nvme0n1p5 /mnt/shared
```

Replace the device and user/group IDs with the correct values for your system.

# 🗁 Understand Secure Boot in Dual Boot

### 🖆 Secure Boot Overview

Secure Boot is a UEFI security feature that verifies boot components before allowing them to execute.

It helps protect the boot process from unauthorized or modified bootloaders.

### 🖆 Ubuntu Secure Boot

Ubuntu supports Secure Boot through its signed boot components.

A typical boot chain includes:

1. UEFI firmware.
2. Microsoft-signed shim.
3. Signed GRUB.
4. Linux kernel.

The exact boot chain depends on the distribution and configuration.

### 🖆 Check Secure Boot Status

Install the required utility if necessary:

```bash
sudo apt install mokutil
```

Check the status:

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

### 🖆 Secure Boot and BitLocker

Changes to firmware settings, Secure Boot state, or boot components may cause Windows BitLocker recovery to request the recovery key.

Keep the recovery key accessible before changing Secure Boot or boot configuration.

# 🗁 Troubleshoot Dual Boot

### 🖆 GRUB Does Not Show Windows

Possible causes:

* `os-prober` is not installed.
* OS detection is disabled.
* Windows is hibernated.
* The Windows EFI boot files are missing or inaccessible.

Check the detection configuration:

```bash
grep GRUB_DISABLE_OS_PROBER /etc/default/grub
```

Enable detection:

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

### 🖆 Computer Boots Directly into Windows

The firmware may be selecting Windows Boot Manager before the Linux bootloader.

Inspect the UEFI entries:

```bash
sudo efibootmgr -v
```

Check the boot order and select the Linux boot entry from the firmware boot menu if necessary.

### 🖆 Computer Boots Directly into Linux

GRUB may be configured with a hidden menu or a short timeout.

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

### 🖆 Windows Boot Manager Is Missing

Check whether the EFI System Partition contains Windows boot files.

Identify the ESP:

```bash
lsblk -f
```

Inspect UEFI entries:

```bash
sudo efibootmgr -v
```

If Windows boot files or entries are missing, use Windows recovery tools to repair the Windows boot environment.

### 🖆 Windows Partition Does Not Mount

Check the filesystem:

```bash
lsblk -f
```

If the partition is hibernated, boot into Windows and perform a full shutdown.

Also verify that the correct partition has been selected.

### 🖆 Windows Time Is Incorrect

Windows and Linux may use different assumptions about the hardware clock.

Linux commonly uses UTC, while Windows configurations may use local time.

One approach is to configure Windows to use UTC, but this requires changing Windows registry settings. Alternatively, configure Linux to use local time if that better fits the system.

### 🖆 BitLocker Recovery Appears

If Windows requests a BitLocker recovery key after boot changes:

1. Retrieve the recovery key from its secure backup location.
2. Enter the recovery key.
3. Boot into Windows.
4. Review recent firmware and boot configuration changes.

# 🗁 Remove Linux from a Dual-Boot System

### 🖆 Understand the Removal Process

Removing Linux from a dual-boot system involves more than deleting Linux partitions.

You should first restore Windows Boot Manager as the primary boot option, then remove Linux partitions and clean up obsolete UEFI entries.

### 🖆 Boot Windows Boot Manager First

Open the UEFI firmware settings.

Set **Windows Boot Manager** as the first boot option.

Save the settings and boot into Windows.

### 🖆 Delete Linux Partitions

Open Disk Management:

```text
diskmgmt.msc
```

Identify Linux partitions carefully.

Linux partitions may not have recognizable Windows drive letters.

Delete only the partitions that belong to Linux.

Do not delete:

* Windows system partition
* EFI System Partition
* Microsoft Reserved partition
* Windows Recovery partition

### 🖆 Reclaim Unallocated Space

After deleting Linux partitions, the space becomes unallocated.

You can extend the Windows partition if the unallocated space is adjacent and the Windows partitioning layout allows it.

### 🖆 Clean Up UEFI Entries

After confirming that Windows boots independently, inspect the remaining firmware entries:

```bash
sudo efibootmgr -v
```

If Linux is no longer installed, its obsolete UEFI entry can be removed using its actual boot-entry number:

```bash
sudo efibootmgr -b 0001 -B
```

Replace `0001` with the correct Linux boot-entry identifier.

Do not remove the Windows Boot Manager entry.

# 🗁 Practical Exercises

### 🖆 Exercise 1: Inspect Windows Boot Mode

In Windows:

1. Open `msinfo32`.
2. Find BIOS Mode.
3. Record whether it uses UEFI or Legacy BIOS.

### 🖆 Exercise 2: Inspect Disk Partitions

In Linux, run:

```bash
lsblk -f
```

Identify:

* EFI System Partition
* Windows NTFS partition
* Linux root partition
* Swap partition, if present

### 🖆 Exercise 3: Inspect UEFI Boot Entries

Run:

```bash
sudo efibootmgr -v
```

Identify Windows Boot Manager and the Linux bootloader entries.

### 🖆 Exercise 4: Inspect GRUB Configuration

Run:

```bash
grep -E "menuentry |submenu " /boot/grub/grub.cfg
```

Identify the operating-system menu entries.

### 🖆 Exercise 5: Check Windows Detection

Run:

```bash
sudo update-grub
```

Check whether Windows Boot Manager is detected.

### 🖆 Exercise 6: Mount a Windows Data Partition

Identify an NTFS partition, create a mount point, and mount it read-only for inspection:

```bash
sudo mkdir -p /mnt/windows
sudo mount -o ro -t ntfs3 /dev/nvme0n1p3 /mnt/windows
ls -la /mnt/windows
```

Replace the partition with the correct device.

Unmount it:

```bash
sudo umount /mnt/windows
```

### 🖆 Exercise 7: Practice in a Virtual Machine

Create a virtual machine and practice:

1. Installing Windows.
2. Installing Linux alongside Windows.
3. Inspecting GRUB.
4. Changing the default boot entry.
5. Inspecting UEFI boot entries.

A virtual machine provides a convenient environment for learning boot configuration without modifying a physical computer.

# 🗁 Knowledge Check

1. What is dual boot?
2. What is the purpose of GRUB?
3. What is an EFI System Partition?
4. Why should Windows and Linux use the same firmware boot mode?
5. What does `os-prober` do?
6. What is the purpose of `GRUB_DEFAULT`?
7. Why do GRUB numeric menu indexes sometimes change?
8. What is the difference between UEFI BootOrder and the GRUB default entry?
9. Why should Windows Fast Startup be disabled when sharing NTFS partitions?
10. Why should the existing EFI System Partition not be formatted during a typical Linux installation?
11. What is the purpose of BitLocker?
12. What should you check before removing Linux partitions?

# 🗁 Key Takeaways

* Dual boot allows multiple operating systems to run on the same computer.
* GRUB provides an operating-system selection menu.
* UEFI systems commonly use a shared EFI System Partition.
* Windows and Linux should generally be installed using the same firmware boot mode.
* Windows partitions should be preserved during Linux installation.
* `os-prober` can help GRUB detect other installed operating systems.
* `GRUB_DEFAULT` controls the default GRUB menu entry.
* Numeric GRUB menu indexes start at `0`.
* UEFI BootOrder and the GRUB default entry control different boot stages.
* NTFS is useful for sharing data between Windows and Linux.
* BitLocker recovery keys should be available before changing boot configuration.
* Linux partitions should only be removed after confirming that Windows can boot independently.

# 🗁 Further Reading

* [Ubuntu Installation Guide](https://ubuntu.com/tutorials/install-ubuntu-desktop)
* [GNU GRUB Manual](https://www.gnu.org/software/grub/manual/grub/)
* [Ubuntu Community Help Wiki](https://help.ubuntu.com/)
* [Microsoft BitLocker Documentation](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/)
* [Microsoft Disk Management Documentation](https://learn.microsoft.com/en-us/windows-server/storage/disk-management/overview-of-disk-management)
* [UEFI Specifications](https://uefi.org/specifications)
* [efibootmgr Manual](https://manpages.ubuntu.com/manpages/)
