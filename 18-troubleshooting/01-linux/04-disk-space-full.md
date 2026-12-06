# Linux Disk Space Full

A Linux system may become unstable or stop working correctly when a filesystem runs out of available storage space. Applications may fail to start, package installations may stop, databases may become unavailable, logs may stop recording events, and users may be unable to create or modify files.

A disk-space problem can involve exhausted filesystem capacity, insufficient inodes, excessive log growth, application data, temporary files, container storage, or an incorrectly sized partition.

This guide explains how to identify the affected filesystem, locate storage consumers, safely reclaim space, and prevent recurring disk-space problems.

# 🗁 Common Disk Space Errors

Typical symptoms include:

```text
No space left on device
ENOSPC: no space left on device
write error: No space left on device
Cannot create temporary file
Unable to write log file
Database disk is full
```

Other symptoms may include:

* Applications fail to save files.
* Package managers cannot install or update software.
* Services fail to start because they cannot write temporary or runtime files.
* Databases stop accepting writes.
* SSH sessions or desktop applications behave unexpectedly.
* System logs report storage errors.
* Backups fail because the destination filesystem is full.

# 🗁 Understanding Disk Space and Inodes

Linux filesystems track both storage capacity and inodes.

**Disk space** represents the available data blocks used to store file contents.

**Inodes** represent filesystem objects and store metadata such as ownership, permissions, timestamps, and references to file data.

A filesystem can have free disk space but no available inodes. In that situation, creating new files may fail even though `df -h` shows available capacity.

Check both resources:

```bash
df -h
df -i
```

Example disk-space output:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        50G   48G  1.0G  98% /
/dev/sda3       200G  120G   80G  60% /home
```

Example inode output:

```text
Filesystem      Inodes  IUsed  IFree IUse% Mounted on
/dev/sda2      3276800 3276700   100  100% /
```

In the second example, the root filesystem has exhausted its inodes. Removing unnecessary small files may be more effective than deleting a few large files.

# 🗁 Initial Disk Space Diagnosis

Start by checking filesystem capacity:

```bash
df -h
```

Display filesystem types:

```bash
df -Th
```

Check inode availability:

```bash
df -i
```

Identify the filesystem containing a specific path:

```bash
findmnt -T /var
```

Check the size of mounted filesystems:

```bash
lsblk -f
```

Inspect block devices and their mount points:

```bash
lsblk -o NAME,SIZE,FSTYPE,FSAVAIL,FSUSE%,MOUNTPOINTS
```

These commands help determine whether the problem affects the root filesystem, home directory, application data, a separate partition, or another mounted filesystem.

# 🗁 Troubleshooting Workflow

```mermaid
flowchart TD
    A["Disk space error"] --> B["Check filesystem capacity with df -h"]
    B --> C["Check inode availability with df -i"]
    C --> D{"Capacity or inodes exhausted?"}
    D -->|Neither| E["Inspect quotas, permissions, deleted-open files and mount state"]
    D -->|Capacity| F["Identify large directories and files"]
    D -->|Inodes| G["Find directories containing excessive small files"]
    F --> H["Identify safe cleanup candidates"]
    G --> H
    E --> H
    H --> I["Check application and backup requirements"]
    I --> J["Remove or archive approved data"]
    J --> K["Recheck df -h and df -i"]
    K --> L{"Sufficient space available?"}
    L -->|No| F
    L -->|Yes| M["Verify affected applications and services"]
    M --> N["Document root cause and prevention"]
```

# 🗁 Finding Large Directories

Use `du` to identify directories consuming significant storage.

Check the root directory:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

The options mean:

* `-x`: Stay on the same filesystem.
* `-h`: Display human-readable sizes.
* `-d1`: Show one directory level.
* `sort -h`: Sort sizes correctly.

Inspect common storage locations:

```bash
sudo du -sh /var
sudo du -sh /home
sudo du -sh /opt
sudo du -sh /usr
sudo du -sh /tmp
```

Find large directories under `/var`:

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

Inspect application data:

```bash
sudo du -xhd1 /var/lib 2>/dev/null | sort -h
```

Inspect user directories:

```bash
sudo du -xhd1 /home 2>/dev/null | sort -h
```

Use these results to identify which storage area is responsible for the problem.

# 🗁 Finding Large Files

Find files larger than 500 MB on the root filesystem:

```bash
sudo find / -xdev -type f -size +500M -printf '%s %p\n' 2>/dev/null
```

Display file sizes in a readable format:

```bash
sudo find / -xdev -type f -size +500M -exec du -h {} + 2>/dev/null
```

Find files larger than 1 GB:

```bash
sudo find / -xdev -type f -size +1G -print 2>/dev/null
```

Find recently modified large files:

```bash
sudo find /var -xdev -type f -size +100M -mtime -7 -print 2>/dev/null
```

Before deleting a large file, identify:

* Which application owns it.
* Whether it contains logs, database data, backups, or user documents.
* Whether the file is actively being written.
* Whether the file is required for recovery or auditing.
* Whether a retention policy applies.

A large file is not automatically an unnecessary file.

# 🗁 Understanding Filesystem Usage

The `df` command reports filesystem-level usage, while `du` calculates the size of files and directories it can access.

Their results may differ because of:

* Deleted files still held open by running processes.
* Filesystem metadata and reserved blocks.
* Snapshots and copy-on-write storage.
* Files hidden beneath mount points.
* Files excluded by permissions or filesystem boundaries.
* Filesystem-specific allocation and accounting.

For example:

```bash
df -h /
sudo du -xhd1 / 2>/dev/null | sort -h
```

If `df` reports substantially more usage than `du`, investigate deleted-open files, snapshots, reserved space, and filesystem-specific storage.

# 🗁 Cleaning APT Package Cache

Debian and Ubuntu systems store downloaded package files in:

```text
/var/cache/apt/archives
```

Inspect cache usage:

```bash
sudo du -sh /var/cache/apt
```

Remove downloaded package files:

```bash
sudo apt clean
```

Remove obsolete package archives:

```bash
sudo apt autoclean
```

Remove unused dependencies:

```bash
sudo apt autoremove
```

Review the proposed removals before confirming the operation. Check whether any package is required by an application or system role.

# 🗁 Cleaning DNF Package Cache

Fedora and other DNF-based systems store package metadata and cached packages.

Inspect cache usage:

```bash
sudo du -sh /var/cache/dnf
```

Clean cached data:

```bash
sudo dnf clean all
```

Remove packages no longer needed as dependencies:

```bash
sudo dnf autoremove
```

Review the package removal list before confirming.

# 🗁 Cleaning Pacman Package Cache

Arch Linux uses Pacman to manage package archives.

Inspect cache usage:

```bash
sudo du -sh /var/cache/pacman/pkg
```

Remove unused cached package versions while retaining the currently installed package versions:

```bash
sudo paccache -r
```

Retain only the latest two cached versions:

```bash
sudo paccache -rk2
```

Remove all cached package archives:

```bash
sudo pacman -Scc
```

Use `pacman -Scc` cautiously. Removing every cached package can make downgrades and offline package recovery more difficult.

The `paccache` utility is provided by the `pacman-contrib` package on Arch Linux.

# 🗁 Cleaning Zypper Package Cache

openSUSE uses Zypper for package management.

Clean cached package data:

```bash
sudo zypper clean --all
```

Inspect repository and package-management configuration before removing additional data.

# 🗁 Managing Systemd Journal Logs

Systemd journal logs may consume significant storage.

Check journal usage:

```bash
journalctl --disk-usage
```

Inspect persistent journal storage:

```bash
sudo du -sh /var/log/journal
```

Remove archived journal entries older than 14 days:

```bash
sudo journalctl --vacuum-time=14d
```

Limit journal storage to approximately 500 MB:

```bash
sudo journalctl --vacuum-size=500M
```

These vacuum operations remove archived journal files. Active journal files may remain until they are rotated.

Configure persistent journal limits in:

```text
/etc/systemd/journald.conf
```

Example configuration:

```ini
[Journal]
SystemMaxUse=500M
SystemKeepFree=1G
MaxRetentionSec=14day
```

Apply the configuration:

```bash
sudo systemctl restart systemd-journald
```

Choose limits based on available storage, operational requirements, and log-retention policies. Do not remove logs that must be retained for auditing or incident investigation.

# 🗁 Cleaning Traditional Log Files

Inspect log directory usage:

```bash
sudo du -sh /var/log
sudo du -xhd1 /var/log 2>/dev/null | sort -h
```

Find large log files:

```bash
sudo find /var/log -type f -size +100M -exec ls -lh {} \;
```

Inspect recent system messages:

```bash
sudo journalctl -p warning -b
```

For a log file managed by an application, use its supported log rotation and retention mechanisms.

Do not blindly delete active log files. The application may continue writing to an open file descriptor even after the directory entry is removed.

If a log must be reduced immediately, coordinate with the application owner and use an appropriate rotation or truncation procedure.

For a specific regular log file that has been confirmed safe to truncate:

```bash
sudo truncate -s 0 /var/log/example.log
```

This permanently removes the current contents of that file. Preserve required logs before truncating them.

# 🗁 Understanding Logrotate

Logrotate manages log rotation, compression, retention, and application notification.

Inspect its main configuration:

```bash
sudo less /etc/logrotate.conf
```

Inspect application-specific configurations:

```bash
ls -l /etc/logrotate.d/
```

Test the configuration without making changes:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Force rotation when operationally appropriate:

```bash
sudo logrotate -f /etc/logrotate.conf
```

Forced rotation can affect multiple configured logs. Review the configuration and application requirements before using it.

A typical application log configuration might look like:

```text
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 myapp myapp
}
```

The exact owner, group, permissions, and rotation frequency should match the application and operational policy.

# 🗁 Cleaning Temporary Files

Temporary files may accumulate under:

```text
/tmp
/var/tmp
```

Inspect their usage:

```bash
sudo du -sh /tmp /var/tmp
```

Find old files:

```bash
sudo find /tmp -xdev -type f -mtime +7 -print
```

Review the results before removing anything.

Remove approved old files:

```bash
sudo find /tmp -xdev -type f -mtime +7 -delete
```

Temporary files may be actively used by applications, installers, sessions, or services. Age alone does not prove that a file is safe to delete.

For system-managed temporary cleanup, inspect the systemd temporary-file policy:

```bash
systemctl status systemd-tmpfiles-clean.timer
```

Review cleanup configuration:

```bash
sudo less /usr/lib/tmpfiles.d/tmp.conf
```

Local overrides generally belong under:

```text
/etc/tmpfiles.d/
```

Use systemd-tmpfiles configuration carefully to avoid deleting application data.

# 🗁 Finding and Removing Unnecessary Old Kernels

Old kernel packages may occupy space under `/boot` and `/usr`.

Inspect installed kernels:

```bash
uname -r
```

On Debian and Ubuntu:

```bash
dpkg -l 'linux-image*'
```

On Fedora:

```bash
rpm -q kernel-core
```

On Arch Linux:

```bash
pacman -Q linux linux-lts
```

Keep the currently running kernel and at least one known-good recovery kernel when the distribution's kernel-management model supports it.

Use the distribution's package manager to remove obsolete kernels. Do not manually delete kernel files from `/boot` without understanding the bootloader and package-management configuration.

# 🗁 Cleaning Docker Storage

Docker images, stopped containers, build cache, and unused volumes can consume substantial disk space.

Check Docker storage usage:

```bash
docker system df
```

Show detailed usage:

```bash
docker system df -v
```

List containers:

```bash
docker ps -a
```

List images:

```bash
docker images
```

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused build cache:

```bash
docker builder prune
```

Remove unused networks:

```bash
docker network prune
```

Remove all unused images, not only dangling images:

```bash
docker image prune -a
```

A broader cleanup operation is:

```bash
docker system prune
```

Add `--volumes` only when you have explicitly reviewed which unused volumes can be removed:

```bash
docker system prune --volumes
```

Docker volumes may contain databases, uploaded files, and other persistent application data. Never assume an unused volume is disposable merely because no current container references it.

Inspect volume names and details:

```bash
docker volume ls
docker volume inspect volume_name
```

Avoid manually deleting files under Docker's internal storage directories. Use Docker commands to manage its storage.

# 🗁 Cleaning Snap Package Revisions

Snap retains old revisions of installed packages. These can consume storage under:

```text
/var/lib/snapd/snaps
```

Inspect Snap usage:

```bash
sudo du -sh /var/lib/snapd
snap list --all
```

Check the configured retention count:

```bash
snap get system refresh.retain
```

Set a retention limit of two revisions:

```bash
sudo snap set system refresh.retain=2
```

Snap normally manages the removal of disabled revisions according to its retention policy. Do not manually remove active Snap package files.

# 🗁 Cleaning Flatpak Storage

Flatpak applications and runtimes may occupy significant space.

Inspect installed applications:

```bash
flatpak list --app
```

Inspect installed runtimes:

```bash
flatpak list --runtime
```

Remove unused runtimes and dependencies:

```bash
flatpak uninstall --unused
```

Review the proposed removals before confirming.

Inspect Flatpak storage:

```bash
du -sh ~/.local/share/flatpak 2>/dev/null
sudo du -sh /var/lib/flatpak 2>/dev/null
```

# 🗁 Finding Excessive Small Files

When inodes are exhausted, locate directories containing large numbers of files.

Check inode usage:

```bash
df -i
```

Count files in a directory:

```bash
find /var/cache -xdev -type f | wc -l
```

Inspect directories under `/var`:

```bash
sudo find /var -xdev -type d -print
```

Find directories with many immediate entries:

```bash
sudo find /var -xdev -mindepth 1 -maxdepth 1 -type d
```

For more detailed investigation, use filesystem-specific tools or a script to count entries per directory.

Common sources of inode exhaustion include:

* Application caches containing many small files.
* Session directories.
* Mail queues.
* Temporary upload directories.
* Container overlay filesystems.
* Application-generated thumbnails or extracted files.
* Large numbers of tiny log or spool files.

Identify the application responsible before removing files. Deleting a few large files will not necessarily solve inode exhaustion.

# 🗁 Checking Deleted Files Still Held Open

A process may continue using a file after its directory entry has been deleted.

In this situation:

* `du` may not include the deleted file.
* `df` may still report the allocated blocks as used.
* The space is released only when the last process closes the file descriptor.

Find deleted-open files:

```bash
sudo lsof +L1
```

Inspect the process holding the file:

```bash
sudo lsof +L1 | less
```

Identify the process ID and service:

```bash
ps -fp PID
```

Restart the affected service during an appropriate maintenance window:

```bash
sudo systemctl restart example.service
```

Replace `example.service` with the actual service name.

Restarting a process releases its open file descriptors when it exits. Do not terminate an unknown process simply to reclaim storage.

# 🗁 Checking Reserved Filesystem Blocks

Some Linux filesystems reserve a percentage of blocks for privileged processes.

This is common with ext2, ext3, and ext4 filesystems.

Inspect ext filesystem information:

```bash
sudo tune2fs -l /dev/sda2
```

Look for:

```text
Reserved block count
Block count
Reserved blocks uid
Reserved blocks gid
```

Reserved blocks can help preserve administrative access when a filesystem becomes nearly full.

Changing reserved block settings should be based on filesystem type, capacity, and system role. Do not assume reserved blocks are wasted storage.

For a large data filesystem, an administrator may decide to reduce the reserved percentage:

```bash
sudo tune2fs -m 1 /dev/sda2
```

This example applies only to a compatible ext filesystem and should not be used blindly on the root filesystem or other filesystems without considering recovery requirements.

# 🗁 Checking User and Group Disk Quotas

A user may receive a disk-space error even when the filesystem has free capacity because the user's quota has been exhausted.

Check quota status:

```bash
quota -s
```

Check a specific user:

```bash
sudo quota -u alice
```

Check a group quota:

```bash
sudo quota -g developers
```

Display quota information for mounted filesystems:

```bash
sudo repquota -a
```

The exact commands and availability depend on the filesystem and quota configuration.

If a quota is exceeded, identify the affected user or group and review the storage allocation. Do not increase quotas without checking capacity and organizational policy.

# 🗁 Checking Read-Only Filesystems

A filesystem may become read-only because of filesystem errors, storage failures, or explicit mount configuration.

Inspect mount status:

```bash
findmnt -T /
```

Check kernel messages:

```bash
sudo journalctl -k -b | grep -Ei 'I/O error|filesystem|read-only|ext4|xfs'
```

Inspect block devices:

```bash
lsblk -f
```

A filesystem that has switched to read-only mode should not be treated as an ordinary disk-space problem.

Investigate the underlying storage and filesystem condition before attempting to remount it as read-write. Filesystem repair may require unmounting the filesystem or using a recovery environment.

# 🗁 Expanding a Linux Filesystem

If cleanup is insufficient, the filesystem may need additional capacity.

First inspect the disk and partition layout:

```bash
lsblk
df -hT
sudo fdisk -l
```

Check whether the underlying virtual disk or physical disk has additional capacity.

For a virtual machine, the hypervisor may need to expand the virtual disk first.

After the device has been expanded, partition and filesystem operations depend on the partition layout and filesystem type.

For an ext4 filesystem on a supported device:

```bash
sudo resize2fs /dev/sda2
```

For an XFS filesystem, grow the mounted filesystem:

```bash
sudo xfs_growfs /
```

The XFS command uses the mount point, not a block-device path.

For an LVM-based system, inspect the logical volume layout:

```bash
sudo pvs
sudo vgs
sudo lvs
```

After increasing the available physical volume or volume group capacity, extend a logical volume and its filesystem using an appropriate LVM workflow.

Example for a logical volume with a supported filesystem:

```bash
sudo lvextend -r -L +20G /dev/vg0/root
```

The `-r` option requests filesystem resizing along with the logical volume extension when supported.

Do not copy these device names directly into a production environment. Confirm the correct disk, partition, volume group, logical volume, and filesystem before changing storage configuration.

# 🗁 Understanding LVM Storage Expansion

Logical Volume Manager provides flexible storage allocation.

A typical LVM structure is:

```mermaid
flowchart TD
    A["Physical Disk"] --> B["Partition or Physical Volume"]
    B --> C["Volume Group"]
    C --> D["Logical Volume"]
    D --> E["Filesystem"]
    E --> F["Mounted Directory"]
```

Inspect the current LVM configuration:

```bash
sudo pvs
sudo vgs
sudo lvs
```

Check the filesystem:

```bash
df -hT
```

When expanding storage, verify that the volume group has sufficient free extents before extending a logical volume.

For a new physical disk, the workflow generally involves:

* Detecting the disk.
* Creating an appropriate partition or physical volume.
* Adding the physical volume to the intended volume group.
* Extending the logical volume.
* Growing the filesystem.

The exact procedure depends on whether the system uses partitions, whole-disk physical volumes, encryption, and the filesystem type.

# 🗁 Investigating Storage Used by Databases

Databases may consume substantial disk space through data files, transaction logs, write-ahead logs, binary logs, temporary files, and backups.

Inspect common database directories:

```bash
sudo du -xhd1 /var/lib 2>/dev/null | sort -h
```

For PostgreSQL:

```bash
sudo du -sh /var/lib/postgresql
```

For MySQL or MariaDB:

```bash
sudo du -sh /var/lib/mysql
```

Inspect database service status:

```bash
sudo systemctl status postgresql
sudo systemctl status mysql
```

Use the service name appropriate to the installed database.

Database storage must be managed through database-aware procedures.

Do not manually delete:

* PostgreSQL WAL files.
* MySQL or MariaDB binary logs.
* Database table files.
* Active transaction logs.
* Database backup files that are part of a recovery plan.

Use database retention, checkpointing, archiving, backup, and log-purge procedures appropriate to the database engine.

# 🗁 Investigating Backup Storage

Backups can silently consume large amounts of disk space.

Inspect backup locations:

```bash
sudo du -xhd1 /backup 2>/dev/null | sort -h
sudo du -xhd1 /var/backups 2>/dev/null | sort -h
```

Find large backup files:

```bash
sudo find /backup -type f -size +1G -exec ls -lh {} \;
```

Review:

* Backup schedules.
* Retention policies.
* Full and incremental backup relationships.
* Backup integrity.
* Off-site copies.
* Recovery requirements.

Do not remove a backup simply because it is old or large. Verify that retention requirements are satisfied and that a usable recovery copy remains.

# 🗁 Investigating Application Data Growth

Applications may generate caches, uploads, reports, temporary exports, and other data.

Inspect common locations:

```bash
sudo du -xhd1 /var/lib 2>/dev/null | sort -h
sudo du -xhd1 /var/cache 2>/dev/null | sort -h
sudo du -xhd1 /opt 2>/dev/null | sort -h
```

Identify the responsible application and inspect its configuration for:

* Cache limits.
* Log retention.
* Upload retention.
* Temporary-file cleanup.
* Export and report retention.
* Backup schedules.
* Data archival policies.

Prefer application-supported cleanup commands over manually removing internal application files.

# 🗁 Monitoring Disk Usage

Regularly monitor filesystem capacity:

```bash
df -h
df -i
```

Monitor a specific filesystem:

```bash
watch -n 10 'df -h /'
```

Check directory growth:

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

A monitoring system can alert administrators before a filesystem becomes critically full.

Example alert thresholds:

| Usage | Status | Suggested response |
|---|---|---|
| Below 70% | Normal | Continue routine monitoring |
| 70–79% | Watch | Review growth trends |
| 80–89% | Warning | Identify large storage consumers |
| 90–94% | Critical | Plan cleanup or expansion |
| 95% or above | Emergency | Prioritize recovery and service stability |

These are example thresholds. Production thresholds should account for filesystem size, growth rate, workload, and operational requirements.

# 🗁 Preventing Disk Space Problems

Use the following practices:

* Monitor filesystem capacity and inode usage.
* Configure log rotation and retention.
* Set journal storage limits.
* Remove obsolete package caches periodically.
* Establish backup retention policies.
* Monitor Docker images, containers, and build cache.
* Review Snap and Flatpak storage.
* Configure application cache limits.
* Archive old reports and uploads.
* Monitor database transaction logs and backups.
* Alert administrators before storage reaches critical levels.
* Maintain adequate free space for package updates and system recovery.
* Review storage growth trends rather than relying only on current usage.

# 🗁 Common Mistakes and Unsafe Cleanup Practices

**Deleting files from `/var/lib` without identifying their owner**

This directory may contain databases, package-management state, container storage, and application data. Deleting files manually can corrupt services.

**Deleting everything inside `/var/log`**

Logs may be required for auditing, troubleshooting, and incident investigation. Use log rotation and retention policies.

**Removing Docker volumes indiscriminately**

Volumes may contain persistent databases and application uploads. Inspect volume usage and ownership before removal.

**Deleting active files**

A process may continue holding a deleted file open. Use `lsof +L1` to identify these cases.

**Cleaning all package caches without considering offline recovery**

Package caches may be useful for downgrades, reinstallations, and systems with limited connectivity.

**Using `rm -rf` without verifying the path**

A mistaken path can cause irreversible data loss.

**Expanding a partition without checking its layout**

Partition changes can make a system unbootable or destroy data when performed incorrectly.

# 🗁 Practical Example: Root Filesystem Nearly Full

Assume a Linux server reports:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        50G   48G  1.0G  98% /
```

First, inspect the root filesystem:

```bash
df -h /
df -i /
```

Find the largest directories:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

Assume `/var` is the largest directory.

Inspect its subdirectories:

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

Assume package cache and journal logs are consuming significant storage.

Inspect package cache:

```bash
sudo du -sh /var/cache/apt
```

Clean the APT cache:

```bash
sudo apt clean
```

Inspect journal usage:

```bash
journalctl --disk-usage
```

Reduce archived journal storage according to the retention policy:

```bash
sudo journalctl --vacuum-size=500M
```

Check whether deleted files remain open:

```bash
sudo lsof +L1
```

Recheck available storage:

```bash
df -h /
df -i /
```

Finally, verify the affected applications and services.

```bash
sudo systemctl --failed
sudo journalctl -p warning -b
```

Record the root cause and corrective actions. If storage continues growing, identify the responsible application instead of repeating cleanup without investigating the underlying issue.

# 🗁 Safe Disk Space Recovery Checklist

* [ ] Identify the affected filesystem with `df -h`.
* [ ] Check inode usage with `df -i`.
* [ ] Identify the mount point with `findmnt`.
* [ ] Locate large directories with `du`.
* [ ] Locate large files with `find`.
* [ ] Check deleted-open files with `lsof +L1`.
* [ ] Inspect package caches and application logs.
* [ ] Review Docker, Snap, and Flatpak storage where applicable.
* [ ] Check database, backup, and application data retention.
* [ ] Verify ownership and application dependencies before cleanup.
* [ ] Remove only approved, unnecessary data.
* [ ] Recheck filesystem and inode availability.
* [ ] Verify affected services and applications.
* [ ] Document the root cause and preventive action.

# 🗁 Final Verification

After cleanup or storage expansion, verify filesystem capacity:

```bash
df -hT
df -i
lsblk -f
```

Inspect the previously affected path:

```bash
findmnt -T /path/to/application
```

Check system service status:

```bash
systemctl --failed
```

Review recent system errors:

```bash
sudo journalctl -p err -b
```

Confirm that:

* The affected filesystem has sufficient free capacity.
* Inode availability is healthy.
* Applications can create and modify required files.
* Databases and services are operational.
* Logs and backups remain consistent with retention requirements.
* Storage growth is monitored.

# 🗁 Root Cause Documentation

Record the incident for future troubleshooting.

| Field | Example |
|---|---|
| Issue | Root filesystem reached 98% usage |
| Affected filesystem | `/dev/sda2` mounted at `/` |
| Root cause | Excessive package cache and journal growth |
| Diagnostic commands | `df -h`, `df -i`, `du`, `journalctl --disk-usage` |
| Corrective action | Cleaned package cache and reduced archived journal storage |
| Verification | Confirmed sufficient free space and healthy services |
| Preventive action | Configured journal limits and storage monitoring |
| Status | Resolved |

A structured storage-management process helps prevent unexpected service interruptions and makes Linux systems easier to maintain.
