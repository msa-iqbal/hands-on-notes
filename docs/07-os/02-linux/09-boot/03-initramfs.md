# Initramfs

`initramfs` stands for *initial RAM filesystem*. It is a temporary root filesystem loaded into memory by the bootloader before the Linux kernel mounts the actual root filesystem.

It provides the tools, drivers, scripts, and utilities required to prepare the system for normal startup.

The kernel cannot always access the real root filesystem immediately. For example:

* The root filesystem may be stored on an LVM logical volume.
* The disk may be encrypted with LUKS.
* Storage drivers may need to be loaded first.
* The root filesystem may reside on RAID storage.
* The system may require special device initialization.

Initramfs provides an early userspace environment to handle these requirements.

# 🗁 Understand the Linux Boot Process

### 🖆 Where Initramfs Fits

A simplified Linux boot sequence:

```text
BIOS / UEFI
     |
     v
GRUB Bootloader
     |
     v
Load Linux Kernel
     |
     v
Load Initramfs into Memory
     |
     v
Kernel Initializes Hardware
     |
     v
Execute Initramfs /init
     |
     v
Discover and Prepare Root Filesystem
     |
     v
Switch to Real Root Filesystem
     |
     v
Start systemd
     |
     v
Normal Linux Startup
```

### 🖆 Why Initramfs Is Necessary

Consider a system whose root filesystem is stored inside an encrypted LVM volume.

The kernel needs several components before it can mount the root filesystem:

1. Storage controller drivers.
2. Disk device discovery.
3. Encryption tools.
4. LUKS volume unlocking.
5. LVM volume activation.
6. Root filesystem drivers.

These operations can be performed in the initramfs environment.

Without the required early-userspace components, the kernel may be unable to access the actual root filesystem.

### 🖆 Initramfs vs Initrd

Both initramfs and initrd provide an early boot environment, but their implementations differ.

| Feature | Initrd | Initramfs |
|---|---|---|
| Full name | Initial RAM Disk | Initial RAM Filesystem |
| Representation | Traditionally a filesystem image on a RAM block device | Archive extracted into kernel-managed rootfs |
| Filesystem mounting | Traditionally mounted as a RAM disk | Uses the kernel's rootfs mechanism |
| Current usage | Legacy mechanism | Standard approach on modern Linux systems |
| Early userspace | Supported | Supported |

Modern Linux distributions commonly use initramfs.

# 🗁 Understand Initramfs Architecture

### 🖆 Initramfs Contents

An initramfs image may contain:

```text
initramfs/
├── init
├── bin/
├── sbin/
├── usr/
├── lib/
│   └── modules/
├── etc/
├── scripts/
├── conf/
└── dev/
```

The actual structure depends on the distribution and initramfs implementation.

### 🖆 Important Components

| Component | Purpose |
|---|---|
| `/init` | Initial userspace entry point |
| Kernel modules | Drivers required during early boot |
| BusyBox | Provides lightweight command-line utilities in some implementations |
| udev utilities | Help discover and manage devices |
| Cryptsetup | Supports encrypted storage |
| LVM tools | Activate logical volumes |
| Filesystem utilities | Support root filesystem preparation |
| Boot scripts | Coordinate early initialization |

### 🖆 The /init Program

After initializing its early environment, the kernel executes the initramfs `/init` program as the first userspace process.

This program coordinates tasks such as:

* Mounting essential virtual filesystems.
* Loading required kernel modules.
* Discovering storage devices.
* Unlocking encrypted volumes.
* Activating LVM volumes.
* Locating the real root filesystem.
* Switching to the actual root filesystem.

The implementation differs between distributions.

### 🖆 Initramfs and PID 1

During early userspace, the initramfs `/init` process runs as PID 1.

After the system switches to the real root filesystem, the normal init system, commonly systemd, takes over as PID 1.

This transition allows the system to move from early boot preparation into normal operating-system initialization.

# 🗁 Inspect Initramfs Images

### 🖆 Locate Initramfs Files

On Ubuntu and Debian:

```bash
ls -lh /boot/initrd.img-*
```

Example:

```text
-rw-r--r-- 1 root root 85M initrd.img-6.x.x-generic
```

Each installed kernel version may have its own initramfs image.

### 🖆 Identify the Running Kernel

```bash
uname -r
```

Example:

```text
6.x.x-generic
```

The corresponding initramfs is normally:

```text
/boot/initrd.img-$(uname -r)
```

Inspect it:

```bash
ls -lh "/boot/initrd.img-$(uname -r)"
```

### 🖆 Inspect Initramfs Metadata

On Debian-based systems, use:

```bash
lsinitramfs "/boot/initrd.img-$(uname -r)"
```

Display the first entries:

```bash
lsinitramfs "/boot/initrd.img-$(uname -r)" | head -n 30
```

Search for a specific component:

```bash
lsinitramfs "/boot/initrd.img-$(uname -r)" | grep crypt
```

Search for storage-related components:

```bash
lsinitramfs "/boot/initrd.img-$(uname -r)" | grep -E 'lvm|raid|nvme'
```

### 🖆 Inspect Initramfs Scripts

To inspect the generated image contents in more detail:

```bash
mkdir -p ~/initramfs-inspect
```

Extract the image:

```bash
sudo unmkinitramfs \
  "/boot/initrd.img-$(uname -r)" \
  ~/initramfs-inspect
```

Inspect the extracted files:

```bash
find ~/initramfs-inspect -maxdepth 3 -type f | head -n 50
```

The extracted structure may contain multiple directories depending on the image format.

Clean up after inspection:

```bash
rm -rf ~/initramfs-inspect
```

# 🗁 Understand Initramfs Tools

### 🖆 initramfs-tools

Ubuntu and Debian commonly use `initramfs-tools` to generate initramfs images.

Install it if required:

```bash
sudo apt install initramfs-tools
```

Inspect its configuration directory:

```bash
ls -lah /etc/initramfs-tools/
```

Common paths:

| Path | Purpose |
|---|---|
| `/etc/initramfs-tools/initramfs.conf` | Main configuration |
| `/etc/initramfs-tools/modules` | Additional kernel modules |
| `/etc/initramfs-tools/hooks/` | Scripts that add files or components |
| `/etc/initramfs-tools/scripts/` | Early boot scripts |
| `/etc/initramfs-tools/conf.d/` | Additional configuration files |

### 🖆 Inspect initramfs Configuration

```bash
sudo nano /etc/initramfs-tools/initramfs.conf
```

A configuration file may contain settings such as:

```bash
MODULES=most
BUSYBOX=y
COMPRESS=zstd
```

The actual defaults depend on the installed version.

| Setting | Purpose |
|---|---|
| `MODULES` | Controls which kernel modules are included |
| `BUSYBOX` | Controls BusyBox inclusion |
| `COMPRESS` | Selects the initramfs compression format |

Do not change these values without understanding the effect on your boot environment.

### 🖆 Add Kernel Modules to Initramfs

If a specific module must be included in initramfs, edit:

```bash
sudo nano /etc/initramfs-tools/modules
```

Example:

```text
nvme
```

This is only an example. Add a module only when it is required by the system.

Identify available modules:

```bash
find /lib/modules/"$(uname -r)" -type f -name '*.ko*' | head
```

Check whether a module is loaded:

```bash
lsmod | grep nvme
```

### 🖆 Rebuild Initramfs

Regenerate the image for the currently running kernel:

```bash
sudo update-initramfs -u
```

Regenerate it for a specific installed kernel:

```bash
sudo update-initramfs -u -k 6.x.x-generic
```

Replace the example kernel version with an installed version.

Create an initramfs image if one does not exist:

```bash
sudo update-initramfs -c -k 6.x.x-generic
```

Remove an old initramfs image:

```bash
sudo update-initramfs -d -k 6.x.x-generic
```

Use the deletion command only when you have confirmed that the corresponding kernel image is no longer needed.

### 🖆 Rebuild Initramfs for All Installed Kernels

```bash
sudo update-initramfs -u -k all
```

This updates initramfs images for all applicable installed kernels.

Inspect the generated images afterward:

```bash
ls -lh /boot/initrd.img-*
```

# 🗁 Understand Dracut

### 🖆 What Is Dracut?

Dracut is another initramfs generation framework used by several Linux distributions.

It builds an early-userspace image using modular components called dracut modules.

It is commonly found on distributions such as Fedora, RHEL, Rocky Linux, and AlmaLinux.

### 🖆 Inspect Dracut

Check whether it is installed:

```bash
dracut --version
```

Inspect its configuration:

```bash
ls -lah /etc/dracut.conf.d/
```

### 🖆 Generate an Initramfs with Dracut

A common command is:

```bash
sudo dracut --force
```

Generate an image for a specific kernel version:

```bash
sudo dracut --force \
  /boot/initramfs-6.x.x.img \
  6.x.x
```

The exact output path and kernel version must match the distribution's boot configuration.

### 🖆 initramfs-tools vs Dracut

| Feature | initramfs-tools | Dracut |
|---|---|---|
| Common distributions | Ubuntu, Debian | Fedora, RHEL family |
| Configuration | `/etc/initramfs-tools/` | `/etc/dracut.conf.d/` |
| Rebuild command | `update-initramfs` | `dracut` |
| Architecture | Script-based framework | Modular framework |
| Customization | Hooks and scripts | Dracut modules |

Use the initramfs framework provided by your distribution.

# 🗁 Understand Root Filesystem Handoff

### 🖆 What Is the Real Root Filesystem?

The real root filesystem is the filesystem containing the installed operating system.

It normally provides directories such as:

```text
/
├── bin/
├── boot/
├── dev/
├── etc/
├── home/
├── lib/
├── proc/
├── root/
├── run/
├── sys/
├── tmp/
├── usr/
└── var/
```

The initramfs environment is temporary. The system must eventually transition to this real root filesystem.

### 🖆 Switch Root

The transition from initramfs to the real root filesystem is commonly called a root filesystem switch or `switch_root`.

The process generally involves:

1. Locate the real root device.
2. Prepare the root filesystem.
3. Mount it at the appropriate location.
4. Move or prepare required virtual filesystems.
5. Transfer execution to the real root filesystem's init process.

The normal init system then continues booting the operating system.

### 🖆 Inspect Root Filesystem Information

Inspect the root mount:

```bash
findmnt /
```

Display the root filesystem source:

```bash
findmnt -no SOURCE /
```

Inspect the root device and filesystem:

```bash
lsblk -f
```

Inspect kernel command-line parameters:

```bash
cat /proc/cmdline
```

The `root=` parameter can identify the intended root filesystem, although some systems use additional mechanisms such as UUIDs, LVM, or encrypted volumes.

# 🗁 Initramfs Troubleshooting

### 🖆 Problem: Unable to Find Root Filesystem

A boot failure may display messages such as:

```text
ALERT! UUID=... does not exist.
Unable to find root filesystem.
```

Possible causes:

* Incorrect root UUID.
* Missing storage driver.
* Damaged initramfs.
* Disk not detected.
* Incorrect storage configuration.
* Missing LVM or encryption support.

Inspect available devices:

```bash
lsblk -f
```

Check the root filesystem UUID:

```bash
sudo blkid
```

Inspect the running system's mount configuration:

```bash
cat /etc/fstab
```

If the installed system is inaccessible, use a live USB to inspect its filesystems.

### 🖆 Problem: Initramfs Emergency Shell

A system may enter an early boot shell instead of continuing startup.

You may see:

```text
(initramfs)
```

This shell provides a limited environment for investigating boot failures.

Useful commands include:

```bash
cat /proc/cmdline
```

```bash
cat /proc/partitions
```

```bash
blkid
```

```bash
ls /dev/
```

```bash
dmesg | tail -n 50
```

These commands help identify missing devices, incorrect UUIDs, and storage initialization problems.

### 🖆 Problem: Missing Storage Driver

If the kernel cannot detect the storage device, identify the hardware and required driver.

After booting into a working system or live environment:

```bash
lspci -k
```

Inspect loaded modules:

```bash
lsmod
```

Inspect available modules:

```bash
find /lib/modules/"$(uname -r)" -type f -name '*.ko*'
```

If the required module is missing from initramfs, configure the appropriate module inclusion and regenerate the image.

### 🖆 Problem: Corrupted Initramfs

If the initramfs image is damaged, rebuild it from a working environment.

On Ubuntu and Debian:

```bash
sudo update-initramfs -u -k all
```

If the system cannot boot, use a live USB and enter the installed system through a chroot.

The installed system's kernel modules and initramfs tools must be available inside that environment.

### 🖆 Problem: Insufficient /boot Space

Initramfs images can be large, particularly when multiple kernels are installed.

Inspect available space:

```bash
df -h /boot
```

Inspect installed kernel packages on Ubuntu and Debian:

```bash
dpkg -l 'linux-image*'
```

Inspect image sizes:

```bash
ls -lh /boot/
```

Remove obsolete kernels using the distribution's package manager after confirming that the currently running and required recovery kernels will remain available.

Do not manually delete files from `/boot` without understanding their package ownership and boot configuration.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify the Running Kernel

Run:

```bash
uname -r
```

Record the kernel version.

### 🖆 Exercise: Locate Initramfs Images

Run:

```bash
ls -lh /boot/initrd.img-*
```

Identify the image corresponding to the running kernel.

### 🖆 Exercise: Inspect Initramfs Contents

Run:

```bash
lsinitramfs "/boot/initrd.img-$(uname -r)" | head -n 50
```

Identify:

* The initial userspace entry point.
* Kernel modules.
* Boot scripts.
* Storage-related utilities.

### 🖆 Exercise: Inspect Initramfs Configuration

Run:

```bash
cat /etc/initramfs-tools/initramfs.conf
```

Inspect:

* Module selection.
* Compression format.
* BusyBox configuration.

### 🖆 Exercise: Rebuild Initramfs

On an Ubuntu or Debian test system:

```bash
sudo update-initramfs -u
```

Check the command output and inspect the updated image:

```bash
ls -lh "/boot/initrd.img-$(uname -r)"
```

### 🖆 Exercise: Explore the Early Boot Environment

Using a disposable virtual machine:

1. Open the GRUB menu.
2. Select a normal Linux boot entry.
3. Temporarily inspect kernel parameters.
4. Boot the system.
5. Inspect `/proc/cmdline`.
6. Review the kernel boot messages.

Do not intentionally damage the initramfs on a production machine.

# 🗁 Knowledge Check

1. What does initramfs stand for?
2. Why does Linux need an initial RAM filesystem?
3. Where does initramfs fit in the Linux boot sequence?
4. What is the purpose of the `/init` program?
5. What is the difference between initrd and initramfs?
6. Which storage operations may require initramfs?
7. What is the purpose of `initramfs-tools`?
8. Where is the main initramfs-tools configuration directory?
9. What does `update-initramfs -u` do?
10. What is the purpose of `lsinitramfs`?
11. What is Dracut?
12. What is the purpose of `switch_root`?
13. What does the `(initramfs)` prompt indicate?
14. How can you inspect the root filesystem UUID?
15. What can cause an initramfs boot failure?

# 🗁 Key Takeaways

* Initramfs is a temporary early-userspace environment loaded into memory.
* It helps the kernel prepare and access the real root filesystem.
* Its contents may include drivers, utilities, scripts, and storage tools.
* The kernel executes the initramfs `/init` program during early userspace.
* Ubuntu and Debian commonly use `initramfs-tools`.
* Fedora and RHEL-family distributions commonly use Dracut.
* `lsinitramfs` helps inspect generated initramfs images.
* `update-initramfs` manages initramfs images on Debian-based systems.
* `switch_root` transfers execution to the real root filesystem.
* An initramfs emergency shell can help diagnose early boot failures.

# 🗁 Further Reading

* [Linux Kernel Documentation](https://docs.kernel.org/)
* [initramfs-tools Manual](https://manpages.ubuntu.com/manpages/latest/en/man8/update-initramfs.8.html)
* [initramfs-tools Documentation](https://salsa.debian.org/kernel-team/initramfs-tools)
* [Dracut Documentation](https://man7.org/linux/man-pages/man8/dracut.8.html)
* [Linux Kernel Boot Process](https://docs.kernel.org/admin-guide/initrd.html)
