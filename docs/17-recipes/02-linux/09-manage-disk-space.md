# Manage Disk Space on Linux

Disk space management is an essential Linux administration task. Monitoring filesystem capacity, identifying large files, locating unnecessary data, and cleaning package caches help prevent storage exhaustion and maintain system reliability.

This guide explains how to inspect disk usage, analyze directories, identify large files, manage partitions and filesystems, clean unnecessary data, monitor disk capacity, and troubleshoot storage-related problems.

# 🗁 Objectives

By the end of this guide, you will be able to:

* Inspect disks, partitions, and mounted filesystems.
* Monitor filesystem capacity.
* Analyze directory and file sizes.
* Identify large files and directories.
* Locate files consuming excessive storage.
* Clean package caches and temporary files.
* Manage system logs and journal storage.
* Identify deleted files still consuming disk space.
* Monitor inode usage.
* Configure disk usage alerts.
* Apply disk maintenance best practices.

# 🗁 Understand Linux Storage Architecture

Linux organizes storage devices through block devices, partitions, filesystems, and mount points.

```mermaid
flowchart TD
    A[Physical Storage Device] --> B[Partition Table]
    B --> C[Partition]
    C --> D[Filesystem]
    D --> E[Mount Point]
    E --> F[Directories and Files]
    F --> G[Applications and Users]
```

Important storage concepts:

| Component | Description |
|---|---|
| Disk | Physical or virtual storage device |
| Partition | Logical division of a storage device |
| Filesystem | Structure used to organize and store files |
| Mount point | Directory where a filesystem becomes accessible |
| Block | Basic unit used for filesystem data allocation |
| Inode | Metadata structure describing a filesystem object |
| Reserved blocks | Filesystem space reserved for privileged operations or filesystem management |

Common Linux filesystems include:

* ext4
* XFS
* Btrfs
* FAT32
* exFAT
* NTFS

# 🗁 Inspect Storage Devices

Use `lsblk` to list block devices:

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Show device sizes, filesystem types, UUIDs, and mount points:

```bash
lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS
```

Example output:

```text
NAME   SIZE FSTYPE UUID                                 MOUNTPOINTS
sda    100G
├─sda1   1G vfat   1234-ABCD                            /boot/efi
└─sda2  99G ext4   11111111-2222-3333-4444-555555555555 /
sdb    500G
└─sdb1 500G ext4   66666666-7777-8888-9999-000000000000 /data
```

The output depends on the actual storage configuration.

# 🗁 Display Mounted Filesystems

Use `df` to inspect filesystem capacity:

```bash
df -h
```

The `-h` option displays sizes in human-readable units.

Display filesystem types:

```bash
df -hT
```

Display information for a specific directory:

```bash
df -h /var
```

Example output:

```text
Filesystem      Type  Size  Used Avail Use% Mounted on
/dev/sda2       ext4   99G   65G   29G  70% /
/dev/sdb1       ext4  500G  120G  355G  26% /data
```

Important columns:

| Column | Description |
|---|---|
| Filesystem | Device or filesystem identifier |
| Type | Filesystem type |
| Size | Total filesystem capacity |
| Used | Used filesystem space |
| Avail | Available space |
| Use% | Percentage of used capacity |
| Mounted on | Filesystem mount point |

# 🗁 Understand Disk Usage Percentage

Filesystem usage can be calculated as:

$$
\text{Usage Percentage} =
\frac{\text{Used Space}}{\text{Total Space}} \times 100
$$

For example, if a filesystem has 80 GB used out of 100 GB:

$$
\frac{80}{100} \times 100 = 80\%
$$

High disk utilization can cause:

* Application failures.
* Database write errors.
* Failed updates.
* Log-writing failures.
* Inability to create temporary files.
* Service interruptions.

Monitoring available space is therefore important, even when applications appear to be working normally.

# 🗁 Analyze Directory Sizes with du

The `du` command estimates the disk space used by files and directories.

Display the total size of a directory:

```bash
du -sh /var
```

Display the size of each immediate subdirectory:

```bash
du -h --max-depth=1 /var
```

Sort directory sizes:

```bash
du -h --max-depth=1 /var | sort -h
```

Display the largest directories first:

```bash
du -h --max-depth=1 /var | sort -hr
```

Analyze a user's home directory:

```bash
du -sh /home/*
```

Analyze application data:

```bash
sudo du -h --max-depth=1 /var/lib
```

The `-s` option displays a summary, while `-h` uses human-readable units.

`du` measures allocated filesystem usage by default. Its results may differ from apparent file sizes and from `df` because of filesystem metadata, reserved blocks, sparse files, hard links, and deleted-but-open files.

# 🗁 Find the Largest Files

Use `find` to locate large files.

Find files larger than 100 MB:

```bash
sudo find / -type f -size +100M 2>/dev/null
```

Find files larger than 1 GB:

```bash
sudo find / -type f -size +1G 2>/dev/null
```

Find files larger than 500 MB in `/var`:

```bash
sudo find /var -type f -size +500M 2>/dev/null
```

Display file sizes with paths:

```bash
sudo find /var -type f -size +100M -exec du -h {} + 2>/dev/null
```

Sort results by size:

```bash
sudo find /var -type f -size +100M -exec du -b {} + 2>/dev/null | sort -nr
```

The `2>/dev/null` redirection hides permission-related errors. Use it when you need cleaner output, but remove it when diagnosing access problems.

# 🗁 Find the Largest Directories

Identify large directories under the root filesystem:

```bash
sudo du -xhd1 / 2>/dev/null | sort -hr
```

The `-x` option prevents crossing filesystem boundaries.

Inspect common storage locations:

```bash
sudo du -sh /var/*
sudo du -sh /home/*
sudo du -sh /opt/*
```

Find the largest directories under `/var`:

```bash
sudo du -xhd1 /var 2>/dev/null | sort -hr
```

Common directories that may consume significant storage include:

| Directory | Typical contents |
|---|---|
| `/var/log` | System and application logs |
| `/var/cache` | Cached application and package data |
| `/var/lib` | Persistent application and service data |
| `/var/tmp` | Temporary files retained across reboots |
| `/home` | User files and application data |
| `/opt` | Optional third-party applications |
| `/tmp` | Temporary files |

Do not assume that every large directory is safe to delete. For example, `/var/lib` may contain database files, container volumes, and other essential application data.

# 🗁 Use Interactive Disk Usage Tools

`ncdu` provides an interactive interface for analyzing directory sizes.

Install it:

```bash
sudo apt update
sudo apt install ncdu
```

Analyze the root filesystem:

```bash
sudo ncdu -x /
```

Analyze a specific directory:

```bash
ncdu /var
```

Common controls:

| Key | Action |
|---|---|
| Arrow keys | Navigate directories |
| Enter | Open a directory |
| Backspace | Go to the parent directory |
| `d` | Delete the selected item after confirmation |
| `g` | Change display mode |
| `?` | Show help |
| `q` | Quit |

Use deletion controls carefully. Confirm the selected path before removing anything.

# 🗁 Clean APT Package Cache

On Ubuntu and Debian systems, APT stores downloaded package files in its cache.

Check cache size:

```bash
du -sh /var/cache/apt/archives
```

Remove downloaded package files that are no longer needed:

```bash
sudo apt clean
```

Remove obsolete package files:

```bash
sudo apt autoclean
```

Remove packages installed as dependencies that are no longer required:

```bash
sudo apt autoremove
```

Review the proposed package removals before confirming.

Update the package index:

```bash
sudo apt update
```

These operations help reclaim space without manually deleting package-manager files.

# 🗁 Remove Unnecessary Packages

List installed packages:

```bash
apt list --installed
```

Find package information:

```bash
apt show package-name
```

Remove an unnecessary package:

```bash
sudo apt remove package-name
```

Remove a package and its system-wide configuration files:

```bash
sudo apt purge package-name
```

Remove unused dependencies:

```bash
sudo apt autoremove
```

Package removal should be based on actual usage. Avoid removing packages that are required by applications or system services.

# 🗁 Manage System Logs

System logs can grow over time, particularly on servers with frequently running applications.

Check log directory usage:

```bash
sudo du -sh /var/log
```

Inspect log files:

```bash
sudo ls -lh /var/log
```

Display the largest log files:

```bash
sudo find /var/log -type f -exec du -h {} + 2>/dev/null | sort -hr | head -20
```

View recent system logs:

```bash
sudo journalctl -n 100
```

View logs from the current boot:

```bash
sudo journalctl -b
```

# 🗁 Manage systemd Journal Storage

Systemd journal files are commonly stored under:

```text
/var/log/journal/
/run/log/journal/
```

Check journal disk usage:

```bash
sudo journalctl --disk-usage
```

Remove archived journal entries older than 14 days:

```bash
sudo journalctl --vacuum-time=14d
```

Limit journal storage to 500 MB:

```bash
sudo journalctl --vacuum-size=500M
```

Limit archived journal files by count:

```bash
sudo journalctl --vacuum-files=5
```

These commands remove archived journal files according to the specified limits. They do not replace proper log retention and rotation policies.

# 🗁 Configure Persistent Journal Limits

Open the journald configuration:

```bash
sudo nano /etc/systemd/journald.conf
```

Configure:

```ini
[Journal]
SystemMaxUse=500M
SystemKeepFree=1G
MaxRetentionSec=14day
```

These settings define storage and retention limits for the system journal.

Apply the configuration:

```bash
sudo systemctl restart systemd-journald
```

Check the resulting usage:

```bash
sudo journalctl --disk-usage
```

The configured values are limits, not guaranteed exact usage targets. Journal storage also depends on available filesystem space and other journald settings.

# 🗁 Configure Log Rotation

Linux commonly uses `logrotate` to manage log files.

Check whether it is installed:

```bash
logrotate --version
```

Install it if necessary:

```bash
sudo apt install logrotate
```

Inspect the global configuration:

```bash
sudo nano /etc/logrotate.conf
```

Inspect application-specific configurations:

```bash
ls -la /etc/logrotate.d/
```

Example application configuration:

```text
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

Configuration details:

| Directive | Purpose |
|---|---|
| `daily` | Rotate logs daily |
| `rotate 14` | Retain 14 rotated files |
| `compress` | Compress rotated logs |
| `delaycompress` | Delay compression until the next rotation |
| `missingok` | Do not report an error if the log is missing |
| `notifempty` | Do not rotate empty files |
| `copytruncate` | Copy the log and truncate the original |

Test a configuration:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Force rotation:

```bash
sudo logrotate -f /etc/logrotate.conf
```

The `copytruncate` option has a small interval in which log data can be lost. Prefer an application's supported log-reopen mechanism when available.

# 🗁 Clean Temporary Files

Temporary data may accumulate under:

```text
/tmp/
/var/tmp/
```

Inspect their sizes:

```bash
sudo du -sh /tmp /var/tmp
```

Find temporary files older than seven days:

```bash
sudo find /tmp -type f -mtime +7 -print
```

Review the list before removing files.

Remove selected old files:

```bash
sudo find /tmp -type f -mtime +7 -delete
```

Inspect old files under `/var/tmp`:

```bash
sudo find /var/tmp -type f -mtime +30 -print
```

Remove files older than 30 days only when they are no longer needed:

```bash
sudo find /var/tmp -type f -mtime +30 -delete
```

Temporary files can be used by running applications. Avoid blindly deleting all contents of these directories while services are active.

# 🗁 Identify Deleted Files Still Using Disk Space

A common storage problem occurs when a process keeps a deleted file open.

Deleting a file removes its directory entry, but the filesystem does not reclaim its blocks until the last process closes the file.

Find deleted files still held open:

```bash
sudo lsof +L1
```

Inspect a specific process:

```bash
sudo lsof -p PID
```

Identify the responsible service or process.

After confirming the impact, restart the affected service or arrange for the application to close the file descriptor.

For example:

```bash
sudo systemctl restart application.service
```

Check filesystem capacity again:

```bash
df -h
```

Do not terminate processes blindly. Restarting a service may interrupt active workloads.

# 🗁 Understand Inode Usage

Linux filesystems use inodes to store file metadata.

A filesystem can run out of inodes even when it still has free disk space. This commonly happens when applications create extremely large numbers of small files.

Check inode usage:

```bash
df -i
```

Example:

```text
Filesystem      Inodes  IUsed   IFree IUse% Mounted on
/dev/sda2      6553600 850000 5703600   13% /
```

Inspect directories containing large numbers of files:

```bash
sudo find /var -xdev -type f | wc -l
```

Count files in a specific directory:

```bash
find /var/cache -type f | wc -l
```

Find directories with many immediate entries:

```bash
find /var -xdev -type d -exec sh -c 'printf "%s " "$1"; find "$1" -mindepth 1 -maxdepth 1 | wc -l' _ {} \; 2>/dev/null | sort -k2,2nr | head -20
```

If inode usage is high, investigate applications generating excessive small files, caches, temporary data, or mail queues.

# 🗁 Inspect Disk I/O and Storage Performance

Disk capacity and disk performance are different concerns. A filesystem may have sufficient free space but still experience high I/O latency.

Install monitoring utilities:

```bash
sudo apt install sysstat
```

Display disk I/O statistics:

```bash
iostat -xz 1
```

Show process-level I/O activity:

```bash
sudo iotop
```

Display block device information:

```bash
lsblk -o NAME,SIZE,ROTA,TYPE,MOUNTPOINTS
```

Useful metrics include:

| Metric | Meaning |
|---|---|
| Read throughput | Data read from storage per second |
| Write throughput | Data written to storage per second |
| IOPS | Input/output operations per second |
| Await | Average I/O request completion time |
| Utilization | Time the device is busy processing I/O |

High utilization or latency may indicate storage contention, hardware limitations, or inefficient application workloads.

# 🗁 Find Filesystem Mount Information

Display mounted filesystems:

```bash
findmnt
```

Inspect a particular mount point:

```bash
findmnt /var
```

Display mount configuration:

```bash
cat /etc/fstab
```

Show filesystem UUIDs:

```bash
sudo blkid
```

These commands help identify which storage device backs a particular directory.

# 🗁 Monitor Disk Space with a Shell Script

Create a monitoring script:

```bash
sudo nano /usr/local/bin/disk-usage-check.sh
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

THRESHOLD=80

df -P -x tmpfs -x devtmpfs | awk -v threshold="$THRESHOLD" '
    NR > 1 {
        usage = $5
        gsub(/%/, "", usage)

        if (usage >= threshold) {
            printf "WARNING: %s is %s%% full (mounted on %s)\n", $1, usage, $6
        }
    }
'
```

Make the script executable:

```bash
sudo chmod 750 /usr/local/bin/disk-usage-check.sh
```

Run it:

```bash
sudo /usr/local/bin/disk-usage-check.sh
```

Example output:

```text
WARNING: /dev/sda2 is 85% full (mounted on /)
```

The script checks mounted filesystems and reports those meeting or exceeding the configured threshold.

# 🗁 Schedule Disk Monitoring with Cron

Edit the root user's crontab:

```bash
sudo crontab -e
```

Add:

```cron
*/15 * * * * /usr/local/bin/disk-usage-check.sh >> /var/log/disk-usage-check.log 2>&1
```

This executes the disk usage check every 15 minutes.

Check the log:

```bash
sudo tail -n 50 /var/log/disk-usage-check.log
```

For production monitoring, send alerts to a monitoring system rather than relying only on a local log file.

# 🗁 Clean Docker Storage

Docker images, containers, build cache, and volumes can consume substantial disk space.

Inspect Docker disk usage:

```bash
docker system df
```

Display detailed usage:

```bash
docker system df -v
```

Remove stopped containers, unused networks, dangling images, and unused build cache:

```bash
docker system prune
```

Remove unused images as well:

```bash
docker system prune -a
```

Remove unused build cache:

```bash
docker builder prune
```

Inspect volumes:

```bash
docker volume ls
```

Remove unused volumes only after confirming that they do not contain required data:

```bash
docker volume prune
```

Avoid using `--volumes` or pruning volumes without reviewing their contents. A volume may contain important database or application data even when it is not currently attached to a running container.

# 🗁 Clean Application Cache

Application caches can grow significantly.

Inspect cache directories:

```bash
du -sh ~/.cache
```

Inspect a specific application cache:

```bash
du -sh ~/.cache/*
```

For example, remove a known disposable cache directory:

```bash
rm -rf ~/.cache/example-application
```

Only remove cache directories when the application is stopped or when its documentation confirms that the cache can safely be regenerated.

For system-wide cache locations, inspect ownership and application requirements before cleanup.

# 🗁 Understand Filesystem Reserved Space

Some filesystems, such as ext4, reserve a percentage of blocks for privileged processes.

Inspect ext4 filesystem details:

```bash
sudo tune2fs -l /dev/sda2
```

Find reserved block information:

```bash
sudo tune2fs -l /dev/sda2 | grep -E 'Block count|Reserved block count|Block size|Reserved block percentage'
```

For a non-root data filesystem, an administrator may reduce reserved space after considering operational requirements.

Example:

```bash
sudo tune2fs -m 1 /dev/sdb1
```

This sets the reserved-block percentage to 1%.

Only use `tune2fs` on supported ext2, ext3, or ext4 filesystems, and identify the correct device before making changes.

Reserved blocks provide additional protection against complete filesystem exhaustion. Reducing them on a root filesystem can negatively affect system recovery and operation.

# 🗁 Understand When Not to Delete Files

Some storage locations contain critical application or operating-system data.

Avoid deleting files manually from these locations without understanding their purpose:

| Directory | Why caution is required |
|---|---|
| `/var/lib/mysql` | MySQL database files |
| `/var/lib/postgresql` | PostgreSQL database files |
| `/var/lib/docker` | Docker images, containers, and internal data |
| `/var/lib/containerd` | Container runtime data |
| `/var/lib/systemd` | System-managed persistent state |
| `/boot` | Kernel and bootloader files |
| `/usr` | Installed system software |
| `/etc` | System and application configuration |
| `/var/spool` | Queued jobs, mail, and other spool data |

Use application-specific cleanup tools and retention policies rather than deleting database, container, or system files directly.

# 🗁 Troubleshoot Disk Space Problems

**Filesystem is full**

Check filesystem capacity:

```bash
df -h
```

Identify large directories:

```bash
sudo du -xhd1 / 2>/dev/null | sort -hr
```

Find large files:

```bash
sudo find / -xdev -type f -size +500M 2>/dev/null
```

Clean verified unnecessary data using the appropriate application tools.

**Disk is full but du reports less usage**

Possible causes include:

* Deleted files still held open by processes.
* Filesystem metadata and reserved blocks.
* Files hidden beneath mount points.
* Storage used by another mounted filesystem.

Check open deleted files:

```bash
sudo lsof +L1
```

Compare filesystem usage:

```bash
df -h
```

Compare directory usage:

```bash
sudo du -xsh /
```

**Inodes are exhausted**

Check inode usage:

```bash
df -i
```

Find directories containing excessive numbers of files and investigate the application creating them.

**Cannot write to a directory**

Check available space:

```bash
df -h /path/to/directory
```

Check inode availability:

```bash
df -i /path/to/directory
```

Inspect permissions:

```bash
ls -ld /path/to/directory
```

Check filesystem mount options:

```bash
findmnt /path/to/directory
```

A filesystem may also be mounted read-only after an error.

**Unexpectedly large log files**

Inspect log usage:

```bash
sudo du -sh /var/log
```

Review log rotation:

```bash
sudo cat /etc/logrotate.conf
```

Check application-specific rotation settings:

```bash
sudo ls -la /etc/logrotate.d/
```

Use log rotation and application-supported log management instead of deleting active log files blindly.

**Disk usage increases continuously**

Investigate:

* Application log growth.
* Database transaction logs.
* Container images and build cache.
* Temporary file accumulation.
* Application-generated uploads.
* Backup retention.
* Deleted files still held open.

Identify the responsible process or service and correct the source of growth.

# 🗁 Useful Disk Management Command Reference

| Command | Description |
|---|---|
| `lsblk` | List block devices |
| `lsblk -f` | Display filesystem information |
| `df -h` | Display filesystem capacity |
| `df -hT` | Display capacity and filesystem type |
| `df -i` | Display inode usage |
| `du -sh DIRECTORY` | Display directory size |
| `du -h --max-depth=1 DIRECTORY` | Display immediate subdirectory sizes |
| `find / -type f -size +100M` | Find files larger than 100 MB |
| `findmnt` | Display mounted filesystems |
| `sudo blkid` | Display filesystem identifiers |
| `ncdu /` | Interactive disk usage analysis |
| `sudo apt clean` | Clean APT package cache |
| `sudo apt autoremove` | Remove unused dependencies |
| `sudo journalctl --disk-usage` | Display journal disk usage |
| `sudo journalctl --vacuum-size=500M` | Limit archived journal storage |
| `sudo lsof +L1` | Find deleted files still open |
| `docker system df` | Display Docker storage usage |
| `iostat -xz 1` | Monitor disk I/O statistics |

# 🗁 Security and Maintenance Best Practices

* Monitor filesystem usage regularly.
* Set alerts before filesystems reach critical capacity.
* Monitor inode utilization as well as disk space.
* Investigate unexpected storage growth.
* Use package-manager commands for package cleanup.
* Configure log rotation and journal retention.
* Apply appropriate backup retention policies.
* Avoid manually deleting database or container storage.
* Review large files before removing them.
* Identify processes holding deleted files open.
* Keep sufficient free space for system updates and application operations.
* Monitor disk I/O performance separately from capacity.
* Use filesystem-specific tools only on supported filesystems.
* Maintain backups before performing destructive storage operations.
* Document storage devices, mount points, and capacity thresholds.

# 🗁 Final Checklist

* [ ] Storage devices and partitions have been identified.
* [ ] Mounted filesystem capacity has been checked.
* [ ] Directory usage has been analyzed.
* [ ] Large files and directories have been identified.
* [ ] Package caches have been reviewed.
* [ ] System logs and journal storage have been checked.
* [ ] Temporary files have been reviewed.
* [ ] Deleted-but-open files have been investigated.
* [ ] Inode utilization has been checked.
* [ ] Docker storage has been reviewed where applicable.
* [ ] Disk usage monitoring has been configured.
* [ ] Critical storage directories have been protected.
* [ ] Cleanup operations have been performed safely.
* [ ] Backup and retention policies have been reviewed.

# 🗁 Summary

Effective Linux disk space management requires continuous monitoring and careful investigation. Commands such as `df`, `du`, `lsblk`, and `find` help administrators understand storage capacity and identify large files and directories.

Package cleanup, log rotation, journal retention, temporary-file management, and container cleanup can reclaim unnecessary space. However, deleting files without understanding their purpose can cause data loss or service failures.

A reliable storage management strategy combines monitoring, alerting, controlled cleanup, backup retention, and regular capacity reviews.
