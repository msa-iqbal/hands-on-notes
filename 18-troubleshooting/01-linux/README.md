# Linux Troubleshooting

Linux troubleshooting is the systematic diagnosis and resolution of problems affecting Linux operating systems, services, applications, storage, networking, permissions, and system resources.

Linux systems are used in desktops, servers, cloud platforms, containers, embedded devices, and enterprise infrastructure. Problems can originate from hardware, kernel behavior, system configuration, package dependencies, filesystem conditions, service failures, or application-level defects.

This section provides practical procedures for diagnosing common Linux problems using standard command-line utilities, system logs, service-management tools, and resource-monitoring commands.

The topics covered include:

* Boot failures and startup problems.
* Package installation and dependency failures.
* Permission and ownership problems.
* Disk space exhaustion.
* Disks that are not detected.
* Mount failures.
* Filesystem errors.
* Network connectivity problems.
* DNS resolution failures.
* Services that fail to start.
* systemd service failures.
* High CPU usage.
* High memory usage.
* Application crashes.

# 🗁 Linux Troubleshooting Workflow

Use a structured diagnostic process to avoid making unnecessary system changes.

```mermaid
flowchart TD
    A["Linux Problem Reported"] --> B["Identify Symptoms"]
    B --> C["Collect System Information"]
    C --> D["Inspect Logs and System State"]
    D --> E["Identify Possible Cause"]
    E --> F["Run Diagnostic Commands"]
    F --> G{"Root Cause Identified?"}
    G -->|No| H["Collect Additional Evidence"]
    H --> E
    G -->|Yes| I["Apply Controlled Correction"]
    I --> J["Verify System Behavior"]
    J --> K{"Problem Resolved?"}
    K -->|No| E
    K -->|Yes| L["Document Resolution"]
    L --> M["Monitor System"]
```

### 🖆 Identify the Linux Environment

Before troubleshooting, identify the operating system, kernel, architecture, and environment.

Display distribution information:

```bash
cat /etc/os-release
```

Display kernel information:

```bash
uname -a
```

Display the kernel version:

```bash
uname -r
```

Display system architecture:

```bash
uname -m
```

Display hostname:

```bash
hostnamectl
```

Check the current system uptime:

```bash
uptime
```

These details help determine which commands, package managers, configuration paths, and recovery procedures are appropriate.

### 🖆 Inspect System Resources

Collect a basic overview of CPU, memory, storage, and running processes.

Check CPU and process activity:

```bash
top
```

If installed, use:

```bash
htop
```

Check memory:

```bash
free -h
```

Check filesystem capacity:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Check block devices:

```bash
lsblk
```

Check running processes:

```bash
ps aux
```

Resource inspection helps identify whether a problem is related to CPU saturation, memory pressure, disk exhaustion, or a specific process.

### 🖆 Inspect System Logs

Linux logs provide evidence about kernel events, services, applications, authentication, and hardware.

Display recent system journal entries:

```bash
sudo journalctl -n 100
```

Display logs from the current boot:

```bash
sudo journalctl -b
```

Display errors from the current boot:

```bash
sudo journalctl -b -p err
```

Follow logs in real time:

```bash
sudo journalctl -f
```

Inspect kernel messages:

```bash
sudo dmesg -T
```

On systems using traditional log files, inspect available logs:

```bash
sudo ls -lah /var/log/
```

Common log locations include:

| Log file | Purpose |
|---|---|
| `/var/log/syslog` | General system messages on Debian-based systems |
| `/var/log/messages` | General system messages on some distributions |
| `/var/log/auth.log` | Authentication and authorization events on Debian-based systems |
| `/var/log/secure` | Authentication events on some Red Hat-based systems |
| `/var/log/kern.log` | Kernel messages on systems that maintain this file |
| `/var/log/dpkg.log` | Package operations on Debian-based systems |

The exact log files depend on the distribution and logging configuration. Many modern Linux systems rely primarily on the systemd journal.

# 🗁 Essential Linux Diagnostic Commands

The following commands are useful across multiple troubleshooting scenarios.

### 🖆 System Information

```bash
uname -a
hostnamectl
cat /etc/os-release
uptime
timedatectl
```

### 🖆 Process and Resource Inspection

```bash
top
ps aux
free -h
vmstat 1
```

For process-specific inspection:

```bash
ps -p <PID> -o pid,ppid,user,%cpu,%mem,stat,cmd
```

### 🖆 Storage Inspection

```bash
lsblk -f
df -hT
df -i
du -sh /var/*
```

For filesystem and mount information:

```bash
findmnt
mount
```

### 🖆 Network Inspection

```bash
ip addr
ip route
ip link
ss -tulpn
```

Test connectivity:

```bash
ping -c 4 1.1.1.1
```

Inspect DNS resolution:

```bash
getent hosts example.com
```

### 🖆 Service Inspection

```bash
systemctl status <service-name>
systemctl list-units --type=service --state=failed
```

Inspect service logs:

```bash
sudo journalctl -u <service-name> -n 100 --no-pager
```

### 🖆 Package Management

Debian and Ubuntu:

```bash
sudo apt update
apt list --installed
```

Fedora and RHEL-compatible systems:

```bash
sudo dnf check
dnf list installed
```

Package-management commands vary by distribution. Identify the distribution before applying package-specific repair procedures.

# 🗁 Troubleshooting Categories

### 🖆 Boot and Startup Problems

Boot problems can prevent Linux from reaching the login screen or completing system initialization.

Common causes include:

* Incorrect GRUB configuration.
* Missing or damaged boot files.
* Kernel or initramfs problems.
* Filesystem errors.
* Incorrect root filesystem configuration.
* Failed systemd units.
* Hardware or storage failures.

The boot troubleshooting guide covers boot diagnostics, recovery environments, GRUB, initramfs, and system startup investigation.

### 🖆 Package Installation Failures

Package installation problems can occur because of dependency conflicts, repository configuration, interrupted package operations, network failures, or package database inconsistencies.

Common symptoms include:

* Unmet dependencies.
* Package not found.
* Repository metadata errors.
* Package manager lock errors.
* Interrupted installation or configuration.
* Conflicting package versions.

The package troubleshooting guide covers package-manager diagnostics and recovery procedures.

### 🖆 Permission Denied

Permission errors occur when a user or process lacks the required access to a file, directory, device, or system resource.

Common causes include:

* Incorrect file ownership.
* Missing read, write, or execute permissions.
* Parent directory traversal restrictions.
* ACL restrictions.
* Insufficient privileges.
* Security policy restrictions.

The permission troubleshooting guide covers ownership, standard permissions, ACLs, and access verification.

### 🖆 Disk Space Full

A full filesystem can prevent applications from writing files, services from creating logs, databases from operating normally, and package managers from completing operations.

Common causes include:

* Large application logs.
* Accumulated temporary files.
* Database growth.
* Container images and volumes.
* Backup accumulation.
* Deleted files still held open by processes.
* Inode exhaustion.

The disk-space troubleshooting guide covers capacity analysis, inode inspection, file identification, and safe cleanup.

### 🖆 Disk Not Detected

A disk may not appear in Linux because of hardware connection problems, controller configuration, kernel driver issues, device failure, or virtualization settings.

Common diagnostic tools include:

```bash
lsblk
sudo fdisk -l
sudo dmesg -T
lspci
```

The disk detection guide covers device discovery and hardware-level investigation.

### 🖆 Mount Failure

Mount failures prevent Linux from attaching a filesystem to a directory.

Common causes include:

* Incorrect device identifiers.
* Unsupported filesystem types.
* Missing filesystem drivers.
* Incorrect mount options.
* Filesystem damage.
* Invalid `/etc/fstab` entries.
* Device availability problems.

The mount troubleshooting guide covers manual mounting, mount diagnostics, filesystem identification, and persistent mount configuration.

### 🖆 Filesystem Errors

Filesystem errors can cause read-only remounts, inaccessible files, metadata inconsistencies, and system instability.

Common causes include:

* Unexpected power loss.
* Storage hardware problems.
* Filesystem corruption.
* Unclean shutdowns.
* Device I/O errors.

Filesystem repair must be performed using the appropriate filesystem-specific tools and recovery procedures.

### 🖆 Network Not Working

Network failures can prevent a Linux system from communicating with local devices, gateways, servers, and external networks.

Common causes include:

* Network interface down.
* Incorrect IP configuration.
* DHCP failure.
* Missing default route.
* NetworkManager problems.
* Firewall restrictions.
* Physical connection issues.

The network troubleshooting guide covers interface inspection, IP configuration, routing, and connectivity testing.

### 🖆 DNS Not Working

DNS problems prevent applications from resolving domain names into IP addresses.

Common causes include:

* Incorrect DNS server configuration.
* Resolver service failure.
* Invalid `/etc/resolv.conf`.
* Network connectivity problems.
* DNS filtering or firewall rules.
* Upstream DNS server failure.

The DNS troubleshooting guide covers resolver inspection, DNS queries, and name-resolution diagnostics.

### 🖆 Service Not Starting

A Linux service may fail to start because of configuration errors, missing dependencies, permission problems, unavailable ports, or application failures.

Common diagnostic commands include:

```bash
systemctl status <service-name>
```

```bash
sudo journalctl -u <service-name> -b
```

The service troubleshooting guide covers service status, startup failures, dependencies, and log analysis.

### 🖆 systemd Service Failure

systemd manages system initialization and service lifecycle operations on many Linux distributions.

A service can fail because of invalid unit configuration, incorrect execution paths, missing environment variables, dependency failures, or process exit errors.

The systemd troubleshooting guide focuses on unit files, service states, dependencies, restart behavior, and journal diagnostics.

### 🖆 High CPU Usage

High CPU usage can make a Linux system slow or unresponsive.

Common causes include:

* CPU-intensive application processes.
* Infinite loops.
* Excessive concurrent workloads.
* Background jobs.
* Kernel activity.
* Unoptimized application code.

The CPU troubleshooting guide covers process identification, CPU utilization analysis, and performance investigation.

### 🖆 High Memory Usage

High memory usage can lead to swapping, application termination, and out-of-memory events.

Common causes include:

* Memory leaks.
* Large application workloads.
* Excessive processes.
* Cache and buffer usage.
* Insufficient available memory.
* Container memory pressure.

The memory troubleshooting guide covers memory analysis, process inspection, swap activity, and out-of-memory investigation.

### 🖆 Application Crash

An application crash occurs when a process terminates unexpectedly or becomes unusable.

Common causes include:

* Software defects.
* Missing shared libraries.
* Invalid configuration.
* Permission errors.
* Memory exhaustion.
* Segmentation faults.
* Dependency incompatibility.

The application crash guide covers process exit codes, core dumps, logs, library dependencies, and crash analysis.

# 🗁 Recommended Diagnostic Tools

| Tool | Purpose |
|---|---|
| `journalctl` | Inspect systemd journal logs |
| `systemctl` | Inspect and manage systemd units |
| `dmesg` | Inspect kernel ring-buffer messages |
| `top` | Monitor processes and resource usage |
| `htop` | Interactive process and resource monitoring |
| `free` | Display memory and swap usage |
| `vmstat` | Monitor system performance statistics |
| `df` | Inspect filesystem capacity |
| `du` | Identify directory disk usage |
| `lsblk` | Display block devices |
| `findmnt` | Inspect mounted filesystems |
| `mount` | Inspect or manage filesystem mounts |
| `ip` | Inspect network interfaces and routes |
| `ss` | Inspect sockets and listening ports |
| `dig` | Perform DNS queries |
| `curl` | Test HTTP and other supported network requests |
| `strace` | Trace system calls and signals |
| `lsof` | Identify open files and processes |
| `iostat` | Inspect CPU and storage I/O statistics |
| `smartctl` | Inspect supported storage-device health information |

Some tools require installation through the distribution's package manager.

# 🗁 Best Practices

* Identify the Linux distribution and version before applying fixes.
* Collect system information before changing configurations.
* Inspect logs and error messages rather than relying only on symptoms.
* Use the least disruptive diagnostic method first.
* Understand command options before running administrative commands.
* Back up important configuration files before editing them.
* Avoid using recursive permission changes as a generic fix.
* Avoid formatting or repairing a mounted filesystem.
* Confirm the target device before performing storage operations.
* Check both filesystem capacity and inode availability.
* Verify service dependencies before restarting services.
* Monitor CPU, memory, disk, and network usage during investigation.
* Use distribution-specific package-management procedures.
* Validate every corrective action with an appropriate test.
* Record the root cause and the final resolution.

# 🗁 Linux Troubleshooting File Index

The following documents are maintained in the exact order defined by the authoritative directory tree.

| Order | File | Topic |
|---|---|---|
| 1 | `01-boot-failure.md` | Linux boot failure |
| 2 | `02-package-installation-failure.md` | Package installation failure |
| 3 | `03-permission-denied.md` | Permission denied |
| 4 | `04-disk-space-full.md` | Disk space full |
| 5 | `05-disk-not-detected.md` | Disk not detected |
| 6 | `06-mount-failure.md` | Mount failure |
| 7 | `07-filesystem-errors.md` | Filesystem errors |
| 8 | `08-network-not-working.md` | Network not working |
| 9 | `09-dns-not-working.md` | DNS not working |
| 10 | `10-service-not-starting.md` | Service not starting |
| 11 | `11-systemd-service-failure.md` | systemd service failure |
| 12 | `12-high-cpu-usage.md` | High CPU usage |
| 13 | `13-high-memory-usage.md` | High memory usage |
| 14 | `14-application-crash.md` | Application crash |
