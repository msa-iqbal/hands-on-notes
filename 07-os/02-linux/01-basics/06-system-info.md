# Linux System Information

Linux provides several utilities for inspecting hardware, kernel configuration, operating system details, resource availability, and system activity.

System information commands are essential for system administration, performance analysis, troubleshooting, infrastructure monitoring, and application deployment.

Understanding the system's configuration helps developers select compatible software, diagnose resource limitations, and investigate operating system behavior.

# 🗁 Operating System Information

### 🖆 `uname` — Kernel Information

The `uname` command displays information about the currently running kernel and system architecture.

Display the kernel name:

```bash
uname
```

Display all available system information:

```bash
uname -a
```

Display the kernel release:

```bash
uname -r
```

Display the kernel version:

```bash
uname -v
```

Display the machine architecture:

```bash
uname -m
```

Display the operating system name:

```bash
uname -o
```

Common options:

| Option | Information |
|---|---|
| `-a` | All available information |
| `-s` | Kernel name |
| `-n` | Network node hostname |
| `-r` | Kernel release |
| `-v` | Kernel version |
| `-m` | Machine hardware name |
| `-p` | Processor type, if available |
| `-i` | Hardware platform, if available |
| `-o` | Operating system name |

Example:

```bash
uname -a
```

Possible output:

```text
Linux workstation 6.8.0-generic #1 SMP x86_64 GNU/Linux
```

### 🖆 `/etc/os-release` — Distribution Information

The `/etc/os-release` file contains operating system identification information.

Display its contents:

```bash
cat /etc/os-release
```

Example:

```text
NAME="Ubuntu"
VERSION="24.04 LTS"
ID=ubuntu
ID_LIKE=debian
VERSION_ID="24.04"
PRETTY_NAME="Ubuntu 24.04 LTS"
```

Important fields:

| Field | Description |
|---|---|
| `NAME` | Distribution name |
| `ID` | Distribution identifier |
| `ID_LIKE` | Related distribution identifiers |
| `VERSION` | Human-readable version |
| `VERSION_ID` | Version identifier |
| `PRETTY_NAME` | Display-friendly operating system name |

This file is particularly useful in scripts that need to identify the Linux distribution.

### 🖆 `lsb_release` — Linux Standard Base Information

Displays distribution information when the utility is installed.

```bash
lsb_release -a
```

Display only the distribution description:

```bash
lsb_release -d
```

Display the release number:

```bash
lsb_release -r
```

The utility may need to be installed separately on some distributions.

### 🖆 `hostnamectl` — System Identity

Displays system identity information on systems using systemd.

```bash
hostnamectl
```

Typical information includes:

* Static hostname
* Transient hostname
* Operating system
* Kernel
* Hardware architecture
* Virtualization environment

Set the static hostname:

```bash
sudo hostnamectl set-hostname application-server
```

### 🖆 `uptime` — System Uptime

Displays how long the system has been running.

```bash
uptime
```

Example:

```text
10:30:45 up 12 days, 4:20, 2 users, load average: 0.35, 0.42, 0.39
```

The output includes:

| Field | Meaning |
|---|---|
| Current time | System clock time |
| Uptime | Time since the last boot |
| Users | Number of logged-in sessions |
| Load average | Average system load over 1, 5, and 15 minutes |

Display uptime in a more readable format:

```bash
uptime -p
```

Display the time of the last boot:

```bash
uptime -s
```

# 🗁 Kernel Information

### 🖆 Kernel Release and Version

The running kernel release identifies the installed kernel build.

```bash
uname -r
```

For additional kernel information:

```bash
cat /proc/version
```

The output includes kernel version details and compiler information.

### 🖆 Kernel Parameters

Linux exposes kernel parameters through the `/proc/sys` virtual filesystem.

Display all available kernel parameters:

```bash
sysctl -a
```

Read a particular parameter:

```bash
sysctl kernel.hostname
```

Read the hostname parameter directly:

```bash
cat /proc/sys/kernel/hostname
```

Change a parameter temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Persistent kernel parameter configuration is commonly stored in:

```text
/etc/sysctl.conf
/etc/sysctl.d/
```

### 🖆 Loaded Kernel Modules

Kernel modules extend kernel functionality without requiring the entire kernel to be rebuilt.

List loaded modules:

```bash
lsmod
```

Display information about a module:

```bash
modinfo ext4
```

Display module dependencies:

```bash
modprobe --show-depends ext4
```

The availability of a module depends on the running kernel and installed modules.

### 🖆 Kernel Messages

The kernel records messages related to hardware, drivers, initialization, and system events.

Display kernel messages:

```bash
dmesg
```

Display messages with human-readable timestamps:

```bash
dmesg -T
```

Show the latest messages:

```bash
dmesg | tail -n 30
```

Filter messages containing errors:

```bash
dmesg --level=err
```

Access to kernel messages may be restricted by system security configuration.

# 🗁 CPU Information

### 🖆 `lscpu` — CPU Architecture and Details

Displays CPU architecture and processor information.

```bash
lscpu
```

Typical information includes:

* CPU architecture
* CPU model
* Number of CPUs
* Number of cores
* Threads per core
* CPU sockets
* CPU frequency
* CPU virtualization support

Example output:

```text
Architecture:             x86_64
CPU(s):                   8
Thread(s) per core:       2
Core(s) per socket:       4
Socket(s):                1
```

### 🖆 `/proc/cpuinfo` — Detailed CPU Information

The `/proc/cpuinfo` virtual file exposes processor information.

```bash
cat /proc/cpuinfo
```

Display processor model names:

```bash
grep "model name" /proc/cpuinfo
```

Count logical processors:

```bash
grep -c '^processor' /proc/cpuinfo
```

The number of logical processors may differ from the number of physical CPU cores.

### 🖆 CPU Frequency Information

Inspect CPU frequency information where exposed by the kernel:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

Display available CPU frequency policies:

```bash
ls /sys/devices/system/cpu/cpufreq/
```

These paths depend on the CPU driver and hardware configuration.

### 🖆 CPU Virtualization Support

Check CPU virtualization capabilities:

```bash
lscpu | grep -i virtualization
```

On x86 systems, virtualization extensions commonly include:

* Intel VT-x
* AMD-V

The presence of these extensions does not necessarily mean virtualization is enabled in firmware or available to the current operating system.

# 🗁 Memory Information

### 🖆 `free` — Memory Usage

Displays physical memory and swap usage.

```bash
free
```

Human-readable output:

```bash
free -h
```

Example:

```text
               total        used        free      shared  buff/cache   available
Mem:            15Gi        4Gi         3Gi       300Mi       8Gi         10Gi
Swap:          2.0Gi        0B         2.0Gi
```

Important columns:

| Column | Description |
|---|---|
| `total` | Total memory available to the system |
| `used` | Memory currently in use according to the utility's accounting |
| `free` | Completely unused memory |
| `shared` | Memory used mainly by shared memory mechanisms |
| `buff/cache` | Memory used for buffers and caches |
| `available` | Estimated memory available for new applications without swapping |

The `available` value is generally more useful than `free` when evaluating memory pressure.

### 🖆 `/proc/meminfo` — Detailed Memory Statistics

Provides detailed memory statistics maintained by the kernel.

```bash
cat /proc/meminfo
```

Inspect selected values:

```bash
grep -E 'MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree' /proc/meminfo
```

Important fields include:

* `MemTotal`
* `MemFree`
* `MemAvailable`
* `Buffers`
* `Cached`
* `SwapTotal`
* `SwapFree`
* `Dirty`
* `Slab`

### 🖆 `vmstat` — Virtual Memory Statistics

Displays memory, process, CPU, and system statistics.

```bash
vmstat
```

Refresh every two seconds:

```bash
vmstat 2
```

Collect five samples:

```bash
vmstat 2 5
```

Important fields include:

| Field | Description |
|---|---|
| `r` | Processes waiting for CPU time |
| `b` | Processes blocked waiting for resources |
| `swpd` | Virtual memory used |
| `free` | Unused memory |
| `si` | Memory swapped in |
| `so` | Memory swapped out |
| `us` | CPU time spent in user space |
| `sy` | CPU time spent in kernel space |
| `id` | Idle CPU time |
| `wa` | CPU time waiting for I/O |

Persistent swap activity may indicate memory pressure, although it must be interpreted alongside workload behavior.

### 🖆 Swap Information

Display swap usage:

```bash
swapon --show
```

Alternative:

```bash
cat /proc/swaps
```

Display swap-related kernel configuration:

```bash
sysctl vm.swappiness
```

# 🗁 Storage and Disk Information

### 🖆 `lsblk` — Block Device Information

Lists block devices such as disks, partitions, and logical volumes.

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Display device paths and sizes:

```bash
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS
```

Example:

```text
NAME   SIZE TYPE MOUNTPOINTS
sda    100G disk
├─sda1   1G part /boot
└─sda2  99G part /
sdb    500G disk
└─sdb1 500G part /data
```

### 🖆 `df` — Filesystem Usage

Displays available and used space on mounted filesystems.

```bash
df -h
```

Display filesystem types:

```bash
df -hT
```

Display inode usage:

```bash
df -i
```

A filesystem can run out of inodes even when it still has free disk capacity.

### 🖆 `du` — Directory Usage

Displays disk space consumed by files and directories.

```bash
du -sh /var/log
```

Inspect immediate subdirectories:

```bash
du -h --max-depth=1 /var
```

Find large directories in a home directory:

```bash
du -h --max-depth=1 /home | sort -h
```

### 🖆 `blkid` — Filesystem Identification

Displays block device attributes, including UUIDs and filesystem types.

```bash
sudo blkid
```

Inspect a specific device:

```bash
sudo blkid /dev/sda1
```

### 🖆 `findmnt` — Mounted Filesystem Information

Displays mounted filesystem information.

```bash
findmnt
```

Inspect a specific mount point:

```bash
findmnt /
```

Display filesystem types:

```bash
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
```

### 🖆 `fdisk` — Partition Information

Displays partition tables and can manage disk partitions.

List available disks and partitions:

```bash
sudo fdisk -l
```

Interactive partition management:

```bash
sudo fdisk /dev/sdb
```

Partition modification commands can affect stored data, so identify the target device carefully before making changes.

# 🗁 Hardware Information

### 🖆 `lshw` — Hardware Inventory

Displays detailed hardware information.

```bash
sudo lshw
```

Display a summarized hardware report:

```bash
sudo lshw -short
```

Inspect CPU information:

```bash
sudo lshw -class processor
```

Inspect network hardware:

```bash
sudo lshw -class network
```

### 🖆 `lspci` — PCI Devices

Lists devices connected through the PCI and PCI Express buses.

```bash
lspci
```

Display detailed information:

```bash
lspci -v
```

Display kernel drivers associated with devices:

```bash
lspci -k
```

Common devices include:

* Graphics adapters
* Ethernet controllers
* Wi-Fi adapters
* Storage controllers
* USB controllers

### 🖆 `lsusb` — USB Devices

Lists connected USB devices.

```bash
lsusb
```

Display detailed device information:

```bash
lsusb -v
```

Display a USB device tree:

```bash
lsusb -t
```

### 🖆 `dmidecode` — BIOS and Hardware Data

Reads hardware information exposed through DMI or SMBIOS tables.

```bash
sudo dmidecode
```

Display BIOS information:

```bash
sudo dmidecode -t bios
```

Display system information:

```bash
sudo dmidecode -t system
```

Display memory module information:

```bash
sudo dmidecode -t memory
```

The quality and availability of the information depend on firmware support.

### 🖆 `inxi` — Human-Readable System Summary

Provides a concise system information report.

```bash
inxi -F
```

Display CPU information:

```bash
inxi -C
```

Display memory information:

```bash
inxi -m
```

Display network information:

```bash
inxi -N
```

The utility may need to be installed separately.

# 🗁 Network System Information

### 🖆 `ip addr` — Network Interface Addresses

Displays network interfaces and their assigned addresses.

```bash
ip addr
```

Display a specific interface:

```bash
ip addr show eth0
```

### 🖆 `ip link` — Network Interface Status

Displays network interface states and link-layer information.

```bash
ip link
```

Display detailed interface information:

```bash
ip -s link
```

The `-s` option includes interface statistics such as transmitted and received packets.

### 🖆 `ip route` — Routing Information

Displays the system routing table.

```bash
ip route
```

Display the default route:

```bash
ip route show default
```

### 🖆 `ss` — Socket Statistics

Displays network sockets and connection information.

Show listening TCP and UDP sockets:

```bash
ss -tuln
```

Display established TCP connections:

```bash
ss -tn state established
```

Include associated processes where permitted:

```bash
sudo ss -tulpn
```

### 🖆 `resolvectl` — DNS Resolver Information

On systems using systemd-resolved, displays DNS resolver information.

```bash
resolvectl status
```

Inspect DNS information for a domain:

```bash
resolvectl query example.com
```

### 🖆 `ip neigh` — Neighbor Table

Displays neighboring network devices and their address-resolution information.

```bash
ip neigh
```

The neighbor table commonly contains IP-to-link-layer address mappings for directly reachable network neighbors.

# 🗁 System Activity and Performance

### 🖆 `top` — Real-Time System Monitoring

Displays active processes and resource usage.

```bash
top
```

The summary area includes:

* System uptime
* Load averages
* Task counts
* CPU utilization
* Memory usage
* Swap usage

The process list includes information such as process ID, CPU usage, memory usage, and process state.

### 🖆 `htop` — Interactive Process Monitoring

Provides an interactive process monitor with a more visual interface.

```bash
htop
```

Common capabilities include:

* Process filtering
* Process tree display
* CPU and memory monitoring
* Process termination
* Sorting by resource usage

Install it on Ubuntu:

```bash
sudo apt install htop
```

### 🖆 `iostat` — CPU and Disk I/O Statistics

Displays CPU utilization and storage device statistics.

```bash
iostat
```

Display extended device statistics:

```bash
iostat -xz 2
```

This is useful when investigating disk performance and I/O bottlenecks.

The utility is commonly provided by the `sysstat` package.

### 🖆 `sar` — System Activity Reporting

Collects and reports historical system activity when data collection is configured.

Display CPU utilization:

```bash
sar -u
```

Display memory statistics:

```bash
sar -r
```

Display network interface statistics:

```bash
sar -n DEV
```

Display disk activity:

```bash
sar -d
```

### 🖆 `mpstat` — Processor Statistics

Displays CPU utilization statistics.

```bash
mpstat
```

Display individual processor statistics:

```bash
mpstat -P ALL
```

Refresh every two seconds:

```bash
mpstat 2
```

### 🖆 `pidstat` — Per-Process Statistics

Displays resource usage statistics for individual processes.

```bash
pidstat
```

Display CPU usage:

```bash
pidstat -u
```

Display memory usage:

```bash
pidstat -r
```

Display disk I/O:

```bash
pidstat -d
```

# 🗁 Boot and System Logs

### 🖆 `who` — Logged-In Users

Displays users currently logged in.

```bash
who
```

### 🖆 `w` — User Sessions and Activity

Displays logged-in users and their current activity.

```bash
w
```

The output can include:

* Username
* Terminal
* Login time
* Idle time
* Current command
* System load averages

### 🖆 `last` — Login History

Displays recent login sessions from the system's login accounting database.

```bash
last
```

Display a limited number of entries:

```bash
last -n 10
```

### 🖆 `journalctl` — Systemd Journal

Displays logs collected by the systemd journal.

Show recent logs:

```bash
journalctl -n 50
```

Display logs from the current boot:

```bash
journalctl -b
```

Display kernel messages:

```bash
journalctl -k
```

Follow new log entries:

```bash
journalctl -f
```

Display logs from a particular service:

```bash
journalctl -u nginx
```

Display errors and higher-priority messages:

```bash
journalctl -p err
```

### 🖆 `systemctl` — Systemd System Information

Displays information about the systemd service manager.

Show system state:

```bash
systemctl status
```

List running services:

```bash
systemctl list-units --type=service --state=running
```

Display failed units:

```bash
systemctl --failed
```

Inspect a service:

```bash
systemctl status ssh
```

# 🗁 Virtual System Information Filesystems

### 🖆 `/proc` — Process and Kernel Information

`/proc` is a virtual filesystem that exposes kernel and process information.

Important files include:

| Path | Information |
|---|---|
| `/proc/cpuinfo` | CPU details |
| `/proc/meminfo` | Memory statistics |
| `/proc/version` | Kernel version |
| `/proc/uptime` | System uptime |
| `/proc/loadavg` | Load averages |
| `/proc/mounts` | Mounted filesystems |
| `/proc/interrupts` | Hardware interrupt statistics |
| `/proc/cmdline` | Kernel boot parameters |
| `/proc/swaps` | Swap devices and files |

Inspect system uptime:

```bash
cat /proc/uptime
```

Inspect load averages:

```bash
cat /proc/loadavg
```

### 🖆 `/sys` — Kernel and Device Information

`/sys` is a virtual filesystem known as sysfs.

It exposes information about:

* Devices
* Device drivers
* Kernel subsystems
* Hardware buses
* Power management
* CPU configuration

Inspect CPU device entries:

```bash
ls /sys/devices/system/cpu/
```

Inspect block device entries:

```bash
ls /sys/block/
```

Unlike ordinary filesystems, sysfs provides a structured interface to kernel device and subsystem information.

### 🖆 `/dev` — Device Files

The `/dev` directory contains device nodes used to access hardware and virtual devices.

Examples:

| Device | Purpose |
|---|---|
| `/dev/sda` | Disk device |
| `/dev/null` | Discards written data |
| `/dev/zero` | Produces zero bytes |
| `/dev/random` | Random data interface |
| `/dev/tty` | Controlling terminal |
| `/dev/pts/` | Pseudo-terminal devices |

Inspect device entries:

```bash
ls -l /dev
```

# 🗁 Generating System Reports

### 🖆 Collect Basic System Information

Combine common commands to generate a basic report:

```bash
#!/usr/bin/env bash

echo "===== SYSTEM INFORMATION ====="
hostnamectl

echo
echo "===== KERNEL ====="
uname -a

echo
echo "===== UPTIME ====="
uptime

echo
echo "===== CPU ====="
lscpu

echo
echo "===== MEMORY ====="
free -h

echo
echo "===== STORAGE ====="
df -h

echo
echo "===== BLOCK DEVICES ====="
lsblk
```

Save the script as:

```text
system-report.sh
```

Make it executable:

```bash
chmod +x system-report.sh
```

Run it:

```bash
./system-report.sh
```

### 🖆 Save a System Report to a File

Redirect the report into a file:

```bash
./system-report.sh > system-report.txt
```

Append another report:

```bash
./system-report.sh >> system-report.txt
```

Capture both standard output and standard error:

```bash
./system-report.sh > system-report.txt 2>&1
```

### 🖆 Generate a Timestamped Report

```bash
#!/usr/bin/env bash

REPORT="system-report-$(date +%Y%m%d-%H%M%S).txt"

{
    echo "SYSTEM REPORT"
    echo "Generated: $(date)"
    echo

    echo "OPERATING SYSTEM"
    cat /etc/os-release
    echo

    echo "KERNEL"
    uname -a
    echo

    echo "CPU"
    lscpu
    echo

    echo "MEMORY"
    free -h
    echo

    echo "FILESYSTEMS"
    df -h
    echo

    echo "BLOCK DEVICES"
    lsblk
} > "$REPORT"

echo "Report created: $REPORT"
```

This script provides a reusable foundation for basic Linux inventory collection.

# 🗁 Troubleshooting With System Information

### 🖆 High CPU Usage

Inspect CPU utilization:

```bash
top
```

Identify processes consuming the most CPU:

```bash
ps aux --sort=-%cpu | head -n 10
```

Inspect CPU statistics:

```bash
mpstat -P ALL 1
```

### 🖆 High Memory Usage

Inspect memory:

```bash
free -h
```

Identify processes using the most memory:

```bash
ps aux --sort=-%mem | head -n 10
```

Inspect detailed memory statistics:

```bash
cat /proc/meminfo
```

### 🖆 Disk Space Problems

Inspect filesystem capacity:

```bash
df -h
```

Inspect inode usage:

```bash
df -i
```

Find large directories:

```bash
sudo du -xhd1 /var | sort -h
```

The `-x` option keeps the search on the same filesystem.

### 🖆 Disk I/O Problems

Inspect disk activity:

```bash
iostat -xz 1
```

Inspect processes performing disk I/O:

```bash
sudo iotop
```

`iotop` may need to be installed separately and may require elevated privileges.

### 🖆 Network Problems

Inspect interfaces:

```bash
ip addr
```

Inspect routes:

```bash
ip route
```

Test network reachability:

```bash
ping -c 4 1.1.1.1
```

Test DNS resolution:

```bash
getent hosts example.com
```

Inspect listening ports:

```bash
sudo ss -tulpn
```

### 🖆 Boot Problems

Inspect boot-related kernel messages:

```bash
journalctl -b -k
```

Inspect the previous boot:

```bash
journalctl -b -1
```

Inspect failed systemd units:

```bash
systemctl --failed
```

These commands help identify hardware initialization errors, service failures, and kernel-related problems.

# 🗁 Practical Exercises

### 🖆 Exercise: Operating System Identification

Run:

```bash
uname -a
cat /etc/os-release
hostnamectl
lsb_release -a
```

Record:

1. Distribution name.
2. Distribution version.
3. Kernel release.
4. Kernel architecture.
5. Hostname.
6. Virtualization environment, if detected.

### 🖆 Exercise: CPU and Memory Inventory

Run:

```bash
lscpu
grep "model name" /proc/cpuinfo
free -h
cat /proc/meminfo
vmstat 2 5
```

Determine:

1. CPU model.
2. Number of logical processors.
3. Number of cores.
4. Total physical memory.
5. Available memory.
6. Total swap.
7. Whether the system shows active swap usage.

### 🖆 Exercise: Storage Inventory

Run:

```bash
lsblk -f
df -hT
df -i
sudo blkid
findmnt
```

Determine:

1. Number of block devices.
2. Filesystem types.
3. Mounted partitions.
4. Available disk capacity.
5. Inode utilization.
6. UUIDs of mounted filesystems.

### 🖆 Exercise: Hardware Discovery

Run:

```bash
lspci
lsusb
sudo lshw -short
sudo dmidecode -t bios
```

Identify the major hardware components and their reported details.

### 🖆 Exercise: Performance Monitoring

Run:

```bash
top
vmstat 2 5
iostat -xz 2
mpstat -P ALL 2
```

Observe how CPU, memory, and storage statistics change while applications are running.

### 🖆 Exercise: Generate a System Report

Create a Bash script that collects:

* Operating system information.
* Kernel version.
* CPU details.
* Memory usage.
* Disk usage.
* Block devices.
* Network interfaces.
* IP addresses.
* System uptime.

Save the report with a timestamp in its filename.

# 🗁 Knowledge Check

### 🖆 Questions

1. Which file contains Linux distribution identification information?
2. What is the difference between `uname -r` and `uname -v`?
3. Which command displays CPU architecture and core information?
4. What does `/proc/meminfo` contain?
5. Why is `MemAvailable` often more useful than `MemFree`?
6. Which command displays block devices and partitions?
7. What is the difference between `df` and `du`?
8. What does `lspci` display?
9. Which command displays USB devices?
10. What information is available through `/proc`?
11. What is the purpose of `/sys`?
12. Which command displays kernel messages?
13. How can you inspect logs from the current boot?
14. Which command displays listening network sockets?
15. How can you identify processes consuming the most memory?

# 🗁 Key Takeaways

* Linux provides commands and virtual filesystems for inspecting operating system information.
* `/etc/os-release` identifies the Linux distribution and version.
* `uname` displays kernel and architecture information.
* `lscpu` and `/proc/cpuinfo` provide processor details.
* `free`, `/proc/meminfo`, and `vmstat` help analyze memory usage.
* `lsblk`, `df`, and `du` provide complementary storage information.
* `lspci`, `lsusb`, and `lshw` help identify hardware components.
* `ip`, `ss`, and `resolvectl` expose network configuration and connectivity information.
* `top`, `iostat`, `sar`, and `mpstat` help investigate system performance.
* `/proc`, `/sys`, and `/dev` expose kernel, device, and process interfaces.
* `journalctl` and `dmesg` provide valuable diagnostic information.
* Automated system reports make infrastructure inventory and troubleshooting more consistent.
