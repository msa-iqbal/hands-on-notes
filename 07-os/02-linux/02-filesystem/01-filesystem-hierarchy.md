# Linux Filesystem Hierarchy

The Linux filesystem hierarchy defines how files, directories, devices, configuration, applications, and system resources are organized within a Linux operating system.

Linux follows a unified directory structure in which everything is accessible through a single directory tree beginning at the root directory (`/`).

Understanding this hierarchy is essential for system administration, software development, troubleshooting, package management, security, and server maintenance.

# 🗁 Filesystem Hierarchy Fundamentals

### 🖆 What Is a Filesystem Hierarchy?

A filesystem hierarchy is the standardized organization of directories and files within an operating system.

Linux uses a tree-like structure:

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
├── srv
├── sys
├── tmp
├── usr
└── var
```

Each directory has a specific purpose.

For example:

* `/etc` stores system configuration.
* `/home` contains ordinary users' home directories.
* `/var` stores variable application and system data.
* `/usr` contains most installed user-space applications and shared resources.
* `/dev` provides access to device files.
* `/proc` exposes process and kernel information.

The exact contents may vary between distributions and installations.

### 🖆 Root Directory (`/`)

The root directory is the top-level directory of the Linux filesystem.

Every absolute filesystem path begins with `/`.

Examples:

```text
/
/etc
/home
/var/log
/usr/bin
```

The root directory is different from the root user's home directory:

| Path | Meaning |
|---|---|
| `/` | Top-level filesystem directory |
| `/root` | Home directory of the root user |
| `/home` | Parent directory for ordinary user home directories |

### 🖆 Directory Tree Structure

Linux directories form a hierarchical tree.

For example:

```text
/
└── home
    ├── alice
    │   ├── Documents
    │   └── Downloads
    └── bob
        ├── Documents
        └── Projects
```

In this structure:

* `/` is the root directory.
* `/home` is a child of `/`.
* `/home/alice` is a child of `/home`.
* `/home/alice/Documents` is a child of `/home/alice`.

A directory can contain files and other directories.

### 🖆 Absolute Paths

An absolute path specifies a location starting from the root directory.

Examples:

```bash
/etc/hosts
/home/alice/Documents
/var/log/syslog
/usr/bin/python3
```

Absolute paths do not depend on the current working directory.

Inspect an absolute path:

```bash
ls -lah /etc
```

### 🖆 Relative Paths

A relative path identifies a location in relation to the current working directory.

Examples:

```bash
Documents
../Downloads
./Projects
```

Important path symbols:

| Symbol | Meaning |
|---|---|
| `/` | Root directory or path separator |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |

Example:

```bash
cd /home/alice
cd Documents
```

The second command resolves to:

```text
/home/alice/Documents
```

### 🖆 Filesystem Hierarchy Standard

The Filesystem Hierarchy Standard (FHS) defines conventions for organizing directories in Linux and other Unix-like systems.

Its goals include:

* Consistent filesystem organization.
* Predictable locations for system files.
* Separation of configuration and variable data.
* Improved software portability.
* Easier system administration.

Linux distributions generally follow FHS conventions, although implementation details and directory layouts can differ.

# 🗁 Important Linux Directories

### 🖆 `/bin` — Essential User Commands

Traditionally, `/bin` contains essential executable commands required for basic system operation.

Examples include:

```text
/bin/ls
/bin/cat
/bin/cp
/bin/mv
/bin/rm
/bin/sh
```

Inspect the directory:

```bash
ls -lah /bin
```

On many modern distributions, `/bin` is a symbolic link to `/usr/bin`.

Inspect it:

```bash
ls -ld /bin
```

### 🖆 `/sbin` — Essential System Administration Commands

Traditionally, `/sbin` contains essential system administration utilities.

Examples include:

```text
/sbin/fsck
/sbin/reboot
/sbin/mkfs
/sbin/ip
```

Inspect the directory:

```bash
ls -lah /sbin
```

On many modern distributions, `/sbin` is a symbolic link to `/usr/sbin`.

### 🖆 `/boot` — Boot Files

The `/boot` directory contains files needed during the operating system boot process.

Typical contents include:

```text
/boot
├── config-6.x.x
├── initrd.img-6.x.x
├── vmlinuz-6.x.x
└── grub
```

Important files:

| File or Directory | Purpose |
|---|---|
| `vmlinuz-*` | Linux kernel image |
| `initrd.img-*` | Initial RAM filesystem image |
| `config-*` | Kernel build configuration |
| `grub/` | GRUB bootloader configuration and related files |

Inspect boot files:

```bash
ls -lah /boot
```

The exact contents depend on the bootloader and distribution.

### 🖆 `/dev` — Device Files

The `/dev` directory contains device nodes and interfaces used to access hardware and virtual devices.

Examples:

| Device | Purpose |
|---|---|
| `/dev/sda` | Disk device |
| `/dev/sda1` | Disk partition |
| `/dev/tty` | Controlling terminal |
| `/dev/null` | Discards written data |
| `/dev/zero` | Produces zero bytes |
| `/dev/random` | Random data interface |
| `/dev/pts/` | Pseudo-terminal devices |

Inspect device entries:

```bash
ls -lah /dev
```

Modern Linux systems commonly use `udev` to manage device nodes dynamically.

### 🖆 `/etc` — System Configuration

The `/etc` directory stores system-wide configuration files.

Examples:

```text
/etc/hosts
/etc/hostname
/etc/fstab
/etc/passwd
/etc/group
/etc/shadow
/etc/ssh/
/etc/systemd/
```

Inspect configuration files:

```bash
ls -lah /etc
```

Display hostname configuration:

```bash
cat /etc/hostname
```

Display host mappings:

```bash
cat /etc/hosts
```

System configuration should be changed carefully because incorrect settings can affect the entire operating system.

### 🖆 `/home` — User Home Directories

The `/home` directory contains home directories for ordinary users.

Example:

```text
/home
├── alice
│   ├── Desktop
│   ├── Documents
│   ├── Downloads
│   └── Projects
└── bob
    ├── Documents
    └── Pictures
```

Inspect available home directories:

```bash
ls -lah /home
```

Display the current user's home directory:

```bash
echo "$HOME"
```

### 🖆 `/lib` — Essential Shared Libraries

Traditionally, `/lib` contains essential shared libraries required by programs in `/bin` and `/sbin`, along with certain kernel-related files.

Examples may include:

```text
/lib
├── modules
├── firmware
└── architecture-specific library directories
```

Inspect the directory:

```bash
ls -lah /lib
```

On many modern distributions, `/lib` is a symbolic link into `/usr/lib`.

### 🖆 `/media` — Removable Media Mount Points

The `/media` directory is commonly used for mounting removable storage devices.

Examples:

```text
/media
├── alice
│   ├── USB
│   └── ExternalDrive
```

A desktop environment or device management service may automatically mount removable devices here.

Inspect mounted filesystems:

```bash
findmnt
```

### 🖆 `/mnt` — Temporary Mount Points

The `/mnt` directory is conventionally used for temporary or manually managed filesystem mounts.

Example:

```bash
sudo mkdir -p /mnt/storage
sudo mount /dev/sdb1 /mnt/storage
```

Inspect the mounted filesystem:

```bash
findmnt /mnt/storage
```

The `/mnt` directory is not restricted to a particular device type.

### 🖆 `/opt` — Optional Application Software

The `/opt` directory is intended for optional or add-on application software.

Applications installed under `/opt` may use self-contained directory structures.

Example:

```text
/opt
├── google
│   └── chrome
├── vendor
│   └── application
└── custom-tools
```

Inspect installed optional applications:

```bash
ls -lah /opt
```

This directory is useful for software distributed outside the normal distribution package layout.

### 🖆 `/proc` — Process and Kernel Information

The `/proc` directory is a virtual filesystem that exposes process and kernel information.

Examples:

```text
/proc/cpuinfo
/proc/meminfo
/proc/version
/proc/uptime
/proc/loadavg
/proc/mounts
/proc/interrupts
```

Inspect CPU information:

```bash
cat /proc/cpuinfo
```

Inspect memory information:

```bash
cat /proc/meminfo
```

Inspect uptime:

```bash
cat /proc/uptime
```

The contents are generated dynamically by the kernel rather than stored as ordinary disk files.

### 🖆 `/root` — Root User Home Directory

The `/root` directory is the home directory of the root user.

It is separate from `/home` and usually has restricted access.

Inspect its metadata:

```bash
sudo ls -lah /root
```

Display the root user's home directory:

```bash
getent passwd root
```

### 🖆 `/run` — Runtime System Data

The `/run` directory stores runtime information about the current system session.

It commonly contains:

* Process identifiers.
* Service runtime files.
* Socket files.
* Lock files.
* Device management state.

Examples:

```text
/run
├── systemd
├── user
├── lock
└── udev
```

Inspect runtime data:

```bash
ls -lah /run
```

`/run` is generally backed by a temporary filesystem and is recreated during boot.

### 🖆 `/srv` — Service Data

The `/srv` directory is intended for data served by system services.

Examples include:

```text
/srv
├── www
├── ftp
└── git
```

Possible uses include:

* Website content.
* FTP data.
* Application service files.
* Repository data.

Actual service data locations depend on application configuration and distribution conventions.

### 🖆 `/sys` — Kernel and Device Information

The `/sys` directory is a virtual filesystem known as sysfs.

It exposes structured information about:

* Hardware devices.
* Device drivers.
* Kernel subsystems.
* Buses.
* Power management.
* CPU configuration.

Inspect available device information:

```bash
ls /sys/devices/
```

Inspect loaded kernel module information:

```bash
ls /sys/module/
```

### 🖆 `/tmp` — Temporary Files

The `/tmp` directory stores temporary files used by applications and users.

Examples:

```text
/tmp
├── application-cache
├── temporary-file
└── installer-data
```

Create a temporary file:

```bash
touch /tmp/example.txt
```

Inspect directory permissions:

```bash
ls -ld /tmp
```

A common permission mode is `1777`, which allows users to create files while the sticky bit restricts deletion of other users' files.

Temporary files may be removed automatically depending on distribution policy and system configuration.

### 🖆 `/usr` — User Applications and Resources

The `/usr` directory contains a large portion of the operating system's user-space software and shared resources.

Typical structure:

```text
/usr
├── bin
├── sbin
├── lib
├── include
├── share
├── local
└── src
```

Important subdirectories:

| Directory | Purpose |
|---|---|
| `/usr/bin` | User commands and applications |
| `/usr/sbin` | System administration programs |
| `/usr/lib` | Shared libraries and program support files |
| `/usr/include` | Development header files |
| `/usr/share` | Architecture-independent shared data |
| `/usr/local` | Locally installed software |
| `/usr/src` | Source code and build-related files |

Inspect installed applications:

```bash
ls /usr/bin | head
```

### 🖆 `/var` — Variable Data

The `/var` directory contains data that changes during system operation.

Examples include:

* System logs.
* Application caches.
* Package databases.
* Spool files.
* Service data.
* Temporary variable state.

Typical structure:

```text
/var
├── cache
├── lib
├── log
├── spool
├── tmp
└── www
```

Important subdirectories:

| Directory | Purpose |
|---|---|
| `/var/cache` | Application cache data |
| `/var/lib` | Persistent application state |
| `/var/log` | System and application logs |
| `/var/spool` | Queued or pending data |
| `/var/tmp` | Temporary files with a longer retention expectation than `/tmp` |
| `/var/www` | Common web server content location |

Inspect system logs:

```bash
ls -lah /var/log
```

# 🗁 Important Directory Comparisons

### 🖆 `/bin` vs `/usr/bin`

| `/bin` | `/usr/bin` |
|---|---|
| Traditionally contains essential commands | Contains general user commands |
| Historically available early in boot | Historically part of the `/usr` hierarchy |
| Often a symbolic link to `/usr/bin` on modern systems | Main location for many installed executables |

Modern distributions frequently merge these directories through symbolic links.

### 🖆 `/sbin` vs `/usr/sbin`

| `/sbin` | `/usr/sbin` |
|---|---|
| Traditionally contains essential administration commands | Contains additional administration utilities |
| Historically associated with early boot requirements | Part of the main `/usr` hierarchy |
| Often a symbolic link on modern systems | Contains many system administration programs |

The distinction is increasingly organizational rather than a strict security boundary.

### 🖆 `/tmp` vs `/var/tmp`

| `/tmp` | `/var/tmp` |
|---|---|
| Intended for temporary files | Intended for temporary files with longer retention expectations |
| May be cleared frequently | Generally retained across reboots |
| Often backed by temporary storage | Usually stored on persistent storage |

Actual cleanup policies depend on the distribution.

### 🖆 `/home` vs `/root`

| `/home` | `/root` |
|---|---|
| Contains ordinary user home directories | Contains the root user's home directory |
| Usually includes multiple user directories | Dedicated to the root account |
| User access follows normal permissions | Access is generally restricted |

### 🖆 `/etc` vs `/var`

| `/etc` | `/var` |
|---|---|
| System-wide configuration | Variable system and application data |
| Usually changes through administrative configuration | Changes continuously during system operation |
| Examples: `/etc/ssh/`, `/etc/fstab` | Examples: `/var/log/`, `/var/cache/` |

### 🖆 `/opt` vs `/usr/local`

Both directories can contain software installed outside the distribution's standard package layout.

| `/opt` | `/usr/local` |
|---|---|
| Intended for optional add-on application software | Intended for locally installed software |
| Applications may have self-contained directory trees | Commonly follows the `/usr` directory structure |
| Example: `/opt/vendor/application` | Example: `/usr/local/bin/custom-tool` |

# 🗁 Exploring the Filesystem Hierarchy

### 🖆 Display Directory Structure

Use `ls` to inspect directory contents:

```bash
ls -lah /
```

Display directories only:

```bash
find / -maxdepth 1 -type d
```

Display the hierarchy with `tree`:

```bash
tree -L 2 /
```

The `tree` utility may need to be installed separately.

### 🖆 Identify Directory Types

Use `file` to identify filesystem objects:

```bash
file /
file /etc
file /dev/null
```

Inspect symbolic links:

```bash
ls -ld /bin /sbin /lib /lib64
```

Follow a symbolic link to its target:

```bash
readlink -f /bin
```

### 🖆 Find Files by Location

Search for a particular file:

```bash
find /etc -name "hosts"
```

Find configuration files:

```bash
find /etc -type f
```

Find executable files:

```bash
find /usr/bin -type f -executable
```

Limit searches to avoid traversing unrelated mounted filesystems:

```bash
find / -xdev -name "*.conf"
```

### 🖆 Inspect Filesystem Mounts

Display mounted filesystems:

```bash
findmnt
```

Display filesystem capacity:

```bash
df -hT
```

Display mount configuration:

```bash
cat /etc/fstab
```

The directory hierarchy is logically unified, but different directories may reside on separate filesystems or storage devices.

# 🗁 Filesystem Hierarchy and Software Development

### 🖆 Application Configuration

System-wide application configuration commonly resides under `/etc`.

Example:

```text
/etc/nginx/
/etc/ssh/
/etc/mysql/
```

User-specific application configuration may reside in hidden directories under the user's home directory or in the XDG configuration directory:

```text
~/.config/
```

### 🖆 Application Executables

Distribution-managed applications commonly install executable files under:

```text
/usr/bin/
/usr/sbin/
```

Locally installed commands commonly reside under:

```text
/usr/local/bin/
/usr/local/sbin/
```

Inspect the executable path of a command:

```bash
command -v python3
command -v nginx
```

### 🖆 Application Libraries

Shared libraries and application support files commonly reside under:

```text
/usr/lib/
/usr/lib64/
/lib/
```

The exact layout depends on architecture and distribution conventions.

### 🖆 Application Logs

Applications may store logs under:

```text
/var/log/
```

For example:

```text
/var/log/nginx/
/var/log/mysql/
```

Applications using systemd may send logs to the systemd journal instead of maintaining individual log files.

### 🖆 Application Data

Persistent application state commonly resides under:

```text
/var/lib/
```

Examples:

```text
/var/lib/mysql/
/var/lib/docker/
/var/lib/systemd/
```

Application-specific configuration determines the actual data directory.

### 🖆 Web Application Deployment

A web server may serve content from locations such as:

```text
/var/www/
/srv/www/
/opt/application/
```

For example:

```text
/var/www/html/
```

The correct deployment directory depends on the web server configuration and application architecture.

# 🗁 Filesystem Hierarchy and Security

### 🖆 System-Wide Configuration Protection

Configuration under `/etc` is generally controlled by administrative permissions.

Inspect ownership and permissions:

```bash
ls -ld /etc
ls -l /etc/ssh/sshd_config
```

Administrative changes should be performed through controlled privileged access.

### 🖆 User Data Isolation

Ordinary users typically have separate home directories.

Inspect ownership:

```bash
ls -ld /home/*
```

This separation supports user-specific data management and access control.

### 🖆 Temporary Directory Permissions

Inspect `/tmp`:

```bash
ls -ld /tmp
```

A typical permission display is:

```text
drwxrwxrwt
```

The trailing `t` indicates the sticky bit.

### 🖆 Executable Search Paths

The `PATH` environment variable determines where the shell searches for executable commands.

Display the current path:

```bash
echo "$PATH"
```

Inspect a command's resolved location:

```bash
type -a python3
```

Adding untrusted directories to `PATH` can cause unintended executables to run.

### 🖆 Separate Filesystem Mounts

Linux administrators can place important directories on separate filesystems.

Common candidates include:

* `/home`
* `/var`
* `/tmp`
* `/boot`

Separate mounts can support capacity management, backup strategies, and security policies.

However, mounting configuration must account for boot dependencies and service requirements.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore the Root Directory

Run:

```bash
ls -lah /
```

Identify the major directories and describe the purpose of each.

Create a directory inventory:

```bash
for dir in /bin /boot /dev /etc /home /lib /media /mnt /opt /proc /root /run /sbin /srv /sys /tmp /usr /var
do
    if [[ -e "$dir" ]]; then
        printf "%-15s %s\n" "$dir" "$(file -b "$dir")"
    fi
done
```

### 🖆 Exercise: Inspect System Configuration

Run:

```bash
ls -lah /etc
cat /etc/hostname
cat /etc/hosts
cat /etc/os-release
```

Identify the files responsible for hostname configuration, local host mappings, and operating system identification.

### 🖆 Exercise: Explore User Directories

Run:

```bash
echo "$HOME"
ls -lah "$HOME"
ls -lah /home
```

Identify your home directory and compare its purpose with `/root`.

### 🖆 Exercise: Explore Virtual Filesystems

Run:

```bash
cat /proc/uptime
cat /proc/meminfo
ls /sys/devices/
ls /dev
```

Explain why `/proc` and `/sys` are different from ordinary persistent filesystems.

### 🖆 Exercise: Inspect Mount Points

Run:

```bash
findmnt
df -hT
cat /etc/fstab
```

Identify which directories are backed by separate filesystems.

### 🖆 Exercise: Build a Filesystem Inventory Script

Create a script that reports the existence, permissions, and ownership of important directories.

```bash
#!/usr/bin/env bash

DIRECTORIES=(
    /
    /boot
    /dev
    /etc
    /home
    /opt
    /proc
    /root
    /run
    /srv
    /sys
    /tmp
    /usr
    /var
)

for dir in "${DIRECTORIES[@]}"; do
    if [[ -e "$dir" ]]; then
        stat -c 'Path: %n | Owner: %U | Group: %G | Permissions: %A' "$dir"
    else
        echo "Missing: $dir"
    fi
done
```

Save it as:

```text
filesystem-inventory.sh
```

Make it executable:

```bash
chmod +x filesystem-inventory.sh
```

Run it:

```bash
./filesystem-inventory.sh
```

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the root directory in Linux?
2. What is the difference between `/` and `/root`?
3. Which directory stores system-wide configuration files?
4. Where are ordinary users' home directories located?
5. What is the purpose of `/var`?
6. Why is `/proc` considered a virtual filesystem?
7. What information is exposed through `/sys`?
8. What is the difference between `/media` and `/mnt`?
9. Where are boot-related kernel files commonly stored?
10. What is the purpose of `/usr/local`?
11. What is the difference between `/tmp` and `/var/tmp`?
12. Why is `/dev` important?
13. What is the purpose of the Filesystem Hierarchy Standard?
14. Why might `/bin` be a symbolic link to `/usr/bin`?
15. Why might an administrator place `/home` or `/var` on a separate filesystem?

# 🗁 Key Takeaways

* Linux uses a unified directory tree that starts at `/`.
* The Filesystem Hierarchy Standard defines conventions for organizing system files.
* `/etc` stores system-wide configuration.
* `/home` contains ordinary user home directories.
* `/root` is the root user's home directory.
* `/usr` contains most user-space applications, libraries, and shared resources.
* `/var` stores changing system and application data.
* `/boot` contains boot-related files.
* `/dev` exposes device interfaces.
* `/proc` and `/sys` provide virtual interfaces to kernel and system information.
* `/tmp` and `/var/tmp` serve different temporary storage purposes.
* Understanding directory responsibilities improves software deployment, troubleshooting, security, and system administration.
