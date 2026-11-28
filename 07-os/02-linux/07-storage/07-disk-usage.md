# Linux Disk Usage and Storage Analysis

Linux provides several command-line utilities for monitoring disk capacity, analyzing filesystem usage, identifying large files, and investigating storage consumption.

Understanding disk usage is essential for system administration because insufficient storage can affect applications, databases, logs, package management, and system stability.

This section covers the tools and techniques used to inspect and manage storage consumption in Linux.

# 🗁 Understanding Disk Usage

Disk usage refers to the amount of storage capacity consumed by files, directories, filesystems, and applications.

Linux provides different tools for examining storage at different levels.

| Tool | Purpose |
|---|---|
| `df` | Displays filesystem capacity and usage |
| `du` | Calculates file and directory usage |
| `lsblk` | Displays block devices and partitions |
| `find` | Locates files based on conditions |
| `ncdu` | Provides interactive disk usage analysis |
| `fdisk` | Displays and manages partition tables |
| `ls -lh` | Displays individual file sizes |

### 🖆 Disk Usage vs Filesystem Capacity

Disk usage and filesystem capacity are related but different concepts.

**Disk usage** describes how much storage is consumed by files and directories.

**Filesystem capacity** describes the total available space and usage within a mounted filesystem.

For example:

```text
Filesystem      Size  Used  Avail  Use%
/dev/sda2       100G   65G    35G   65%
```

This indicates:

* Total filesystem capacity: 100 GB.
* Used capacity: 65 GB.
* Available capacity: 35 GB.
* Percentage used: 65%.

### 🖆 Disk Usage vs Inode Usage

Linux filesystems also manage inodes.

An inode stores metadata about a filesystem object, including:

* File type.
* Permissions.
* Ownership.
* File size.
* Timestamps.
* References to data blocks.

A filesystem can run out of inodes even when it still has free disk space.

Inspect inode usage with:

```bash
df -i
```

This distinction is important when a system cannot create new files despite apparently having free storage.

# 🗁 Checking Filesystem Usage with df

The `df` command displays filesystem disk space usage.

### 🖆 Display Filesystem Usage

```bash
df
```

The output includes:

* Filesystem.
* Total size.
* Used space.
* Available space.
* Usage percentage.
* Mount point.

### 🖆 Display Human-Readable Sizes

```bash
df -h
```

Example:

```text
Filesystem      Size  Used  Avail  Use%  Mounted on
/dev/sda2       100G   65G    35G   65%   /
/dev/sda3       200G  120G    80G   60%   /home
tmpfs            4G   100M   3.9G    3%   /run
```

The `-h` option displays sizes using human-readable units such as:

* K — Kilobytes.
* M — Megabytes.
* G — Gigabytes.
* T — Terabytes.

### 🖆 Display Filesystem Types

```bash
df -T
```

Human-readable output with filesystem types:

```bash
df -Th
```

Example:

```text
Filesystem      Type  Size  Used  Avail  Use%  Mounted on
/dev/sda2       ext4  100G   65G    35G   65%   /
/dev/sda3       ext4  200G  120G    80G   60%   /home
```

### 🖆 Check a Specific Directory

```bash
df -h /
```

Check the filesystem containing the user's home directory:

```bash
df -h "$HOME"
```

Check a specific mount point:

```bash
df -h /var
```

This identifies the filesystem responsible for storing data in that location.

### 🖆 Display Inode Usage

```bash
df -i
```

Human-readable filesystem usage does not apply to inode counts, but this command shows:

* Total inodes.
* Used inodes.
* Free inodes.
* Inode usage percentage.

Check a particular filesystem:

```bash
df -i /
```

### 🖆 Exclude Temporary Filesystems

To focus on physical storage filesystems:

```bash
df -h -x tmpfs -x devtmpfs
```

This excludes common memory-backed and device filesystems from the output.

### 🖆 Display Filesystem Usage in POSIX Format

```bash
df -P
```

The `-P` option uses a standardized output format that is useful for scripts.

# 🗁 Checking Directory Usage with du

The `du` command estimates the amount of storage used by files and directories.

Unlike `df`, which reports filesystem-level usage, `du` examines directory trees.

### 🖆 Display Directory Usage

```bash
du /var
```

This displays usage for `/var` and its subdirectories.

### 🖆 Display Human-Readable Usage

```bash
du -h /var
```

### 🖆 Display Total Directory Size

Use `-s` to summarize a directory:

```bash
du -sh /var
```

Example:

```text
2.4G    /var
```

This reports the total estimated disk usage of `/var`.

### 🖆 Display Usage of Immediate Subdirectories

```bash
du -h --max-depth=1 /var
```

Example:

```text
1.2G    /var/cache
800M    /var/log
300M    /var/lib
2.4G    /var
```

This is useful for identifying which directories consume the most storage.

### 🖆 Display Usage for Multiple Directories

```bash
du -sh /var /home /usr /opt
```

### 🖆 Exclude Specific Directories

Exclude cache directories:

```bash
du -h --exclude='cache' /var
```

Exclude a specific pattern:

```bash
du -h --exclude='*.tmp' /var
```

### 🖆 Follow Symbolic Links

By default, `du` generally accounts for symbolic links without recursively counting the target directories.

Use `-L` to follow symbolic links:

```bash
du -hL /var
```

Be careful when following symbolic links because they may lead outside the intended directory tree or into other mounted filesystems.

### 🖆 Display Apparent File Sizes

```bash
du -h --apparent-size /var
```

Apparent size represents the logical size of files rather than the filesystem blocks allocated to them.

This distinction matters for sparse files and filesystems with compression or special allocation behavior.

# 🗁 Understanding df and du Differences

Both commands analyze storage, but they measure different things.

| Feature | `df` | `du` |
|---|---|---|
| Scope | Entire filesystem | Files and directories |
| Measures | Filesystem allocation and capacity | Storage attributed to directory entries |
| Identifies mount capacity | Yes | No |
| Analyzes subdirectories | No | Yes |
| Finds large directories | No | Yes |
| Reports inode usage | Yes | No |

### 🖆 Why df and du May Show Different Results

It is possible for `df` to report more used storage than `du`.

Common reasons include:

**Deleted files still held open by processes**

A file can be deleted from its directory but remain allocated while a process still has it open.

**Filesystem metadata**

Filesystems reserve storage for metadata and internal structures.

**Reserved blocks**

Some filesystems reserve a portion of their capacity for privileged operations.

**Mounted filesystems**

A directory tree may contain mount points that change which files are visible during analysis.

**Sparse files and allocation behavior**

Logical file size and physically allocated storage can differ.

### 🖆 Investigate Deleted Open Files

Use:

```bash
sudo lsof +L1
```

This identifies open files with a link count below one, commonly deleted files still held open by processes.

Example:

```text
COMMAND   PID  USER  FD  TYPE DEVICE SIZE/OFF NLINK  NAME
service  1200 root  5w  REG  253,0     2G       0  /var/log/app.log (deleted)
```

The file is no longer visible in its original directory, but its allocated blocks remain until the process closes it.

Restarting or reloading the relevant service may release the storage, depending on the application's behavior.

# 🗁 Finding Large Files

The `find` command can locate files based on size, type, ownership, and other attributes.

### 🖆 Find Files Larger Than 100 MB

```bash
find /home -type f -size +100M
```

### 🖆 Find Files Larger Than 1 GB

```bash
find /home -type f -size +1G
```

### 🖆 Find Empty Files

```bash
find /home -type f -empty
```

### 🖆 Find Files Modified Within the Last Seven Days

```bash
find /home -type f -mtime -7
```

### 🖆 Find Files Older Than 30 Days

```bash
find /var/log -type f -mtime +30
```

### 🖆 Find Large Files and Display Their Sizes

```bash
find /home -type f -size +100M -exec ls -lh {} \;
```

### 🖆 Find Large Files Across a Filesystem

```bash
sudo find / -xdev -type f -size +500M -exec ls -lh {} \; 2>/dev/null
```

Options:

* `/`: Search from the filesystem root.
* `-xdev`: Do not cross filesystem boundaries.
* `-type f`: Select regular files.
* `-size +500M`: Find files larger than 500 MiB.
* `-exec`: Execute a command for each result.
* `2>/dev/null`: Suppress permission and access errors.

The `-xdev` option is useful when you want to avoid traversing other mounted filesystems.

### 🖆 Find the Largest Files Using sort

```bash
find /home -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -20
```

This displays the 20 files with the largest logical sizes.

The output contains:

* File size in bytes.
* File path.

# 🗁 Sorting Disk Usage Results

Sorting makes it easier to identify storage-heavy files and directories.

### 🖆 Sort Directory Usage by Size

```bash
du -h --max-depth=1 /var | sort -h
```

### 🖆 Display Largest Directories First

```bash
du -h --max-depth=1 /var | sort -hr
```

### 🖆 Display the Top 10 Largest Directories

```bash
du -h --max-depth=1 /home | sort -hr | head -10
```

### 🖆 Display the Top 20 Largest Files

```bash
find /home -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -20
```

### 🖆 Display File Sizes in Human-Readable Format

```bash
find /home -type f -printf '%s %p\n' 2>/dev/null |
sort -nr |
head -20 |
numfmt --field=1 --to=iec
```

This converts the first column from bytes into human-readable units.

# 🗁 Interactive Disk Usage Analysis with ncdu

`ncdu` stands for NCurses Disk Usage.

It is an interactive terminal-based utility for analyzing storage consumption.

It makes navigating large directory trees easier than reading long `du` outputs.

### 🖆 Install ncdu

Ubuntu and Debian:

```bash
sudo apt update
sudo apt install ncdu
```

Fedora:

```bash
sudo dnf install ncdu
```

Arch Linux:

```bash
sudo pacman -S ncdu
```

### 🖆 Analyze the Root Directory

```bash
sudo ncdu /
```

### 🖆 Analyze the Home Directory

```bash
ncdu "$HOME"
```

### 🖆 Analyze a Specific Directory

```bash
sudo ncdu /var
```

### 🖆 Analyze Without Crossing Filesystem Boundaries

```bash
sudo ncdu -x /
```

This keeps the analysis within the filesystem containing the selected directory.

### 🖆 Navigate ncdu

Common keyboard controls include:

| Key | Action |
|---|---|
| Up / Down | Move through entries |
| Right / Enter | Open a directory |
| Left | Return to the parent directory |
| `g` | Sort by disk usage |
| `n` | Sort by name |
| `d` | Delete selected entry |
| `q` | Quit |

The `d` action is destructive. Inspect the selected entry carefully before using it.

### 🖆 Export Disk Usage Results

You can export analysis data:

```bash
ncdu -o disk-usage.json /home
```

Read the exported data later:

```bash
ncdu -f disk-usage.json
```

This is useful for comparing storage usage across different analysis sessions.

# 🗁 Checking Storage Devices and Partitions

Disk usage analysis should be combined with block-device inspection.

### 🖆 Display All Block Devices

```bash
lsblk
```

### 🖆 Display Filesystem Information

```bash
lsblk -f
```

### 🖆 Display Device Capacity and Mount Points

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### 🖆 Display Partition Tables

```bash
sudo fdisk -l
```

This lists partition information for detected disks.

### 🖆 Display Filesystem UUIDs

```bash
sudo blkid
```

### 🖆 Display Mounted Filesystems

```bash
findmnt
```

Display only physical disk filesystems where appropriate:

```bash
findmnt -t ext4,xfs,btrfs,ntfs,exfat
```

### 🖆 Display Storage Device Details

```bash
sudo smartctl -a /dev/sda
```

The `smartctl` command belongs to the `smartmontools` package and displays available device health information.

Install it on Ubuntu or Debian:

```bash
sudo apt install smartmontools
```

Not all USB adapters or storage devices expose complete SMART information.

# 🗁 Checking Disk Usage in Important Linux Directories

Certain Linux directories commonly consume significant storage.

Understanding their purposes helps identify where storage is being used.

### 🖆 Root Directory `/`

The root filesystem contains the operating system's directory hierarchy.

Check its usage:

```bash
df -h /
```

Analyze its immediate directories:

```bash
sudo du -xhd1 /
```

The `-x` option prevents traversal into other mounted filesystems.

### 🖆 Home Directory `/home`

User files, downloads, documents, development projects, and application data are commonly stored under `/home`.

Check usage:

```bash
du -sh /home
```

Analyze individual user directories:

```bash
sudo du -h --max-depth=1 /home
```

### 🖆 Variable Data `/var`

The `/var` directory contains variable system data, including logs, caches, package information, and application state.

Check usage:

```bash
sudo du -h --max-depth=1 /var
```

Common storage-heavy directories include:

```text
/var/log
/var/cache
/var/lib
/var/tmp
```

### 🖆 System Software `/usr`

The `/usr` directory contains many installed programs, libraries, and shared resources.

Check usage:

```bash
sudo du -sh /usr
```

Analyze its subdirectories:

```bash
sudo du -h --max-depth=1 /usr
```

### 🖆 Optional Software `/opt`

Third-party and manually installed applications may store files under `/opt`.

Check usage:

```bash
sudo du -sh /opt
```

### 🖆 Temporary Files `/tmp`

Temporary files may be created by applications and system processes.

Check usage:

```bash
sudo du -sh /tmp
```

Temporary-file cleanup policies depend on the distribution and system configuration.

# 🗁 Managing APT Package Cache

Ubuntu and Debian systems use APT for package management.

Downloaded package archives are commonly stored under:

```text
/var/cache/apt/archives/
```

### 🖆 Check APT Cache Usage

```bash
sudo du -sh /var/cache/apt
```

### 🖆 Clean Downloaded Package Archives

```bash
sudo apt clean
```

This removes downloaded package archives from the local cache.

### 🖆 Remove Unneeded Package Archives

```bash
sudo apt autoclean
```

This removes package archives that can no longer be downloaded.

### 🖆 Remove Automatically Installed Unused Packages

```bash
sudo apt autoremove
```

Review the proposed package removals before confirming.

### 🖆 Check Disk Usage Again

```bash
df -h /
```

Compare the results before and after cleanup.

# 🗁 Managing System Logs

System logs can consume significant storage over time.

On systems using systemd, the journal is commonly managed by `journald`.

### 🖆 Check Journal Disk Usage

```bash
journalctl --disk-usage
```

Example:

```text
Archived and active journals take up 850.0M in the file system.
```

### 🖆 View Recent Logs

```bash
journalctl -n 100
```

### 🖆 View Logs Since Yesterday

```bash
journalctl --since yesterday
```

### 🖆 Vacuum Old Journal Files

Remove archived journal files older than 14 days:

```bash
sudo journalctl --vacuum-time=14d
```

### 🖆 Limit Journal Storage Size

Reduce archived journal storage to approximately 500 MiB:

```bash
sudo journalctl --vacuum-size=500M
```

Vacuum operations remove archived journal files. Active journal files may remain until they are rotated.

### 🖆 Configure Persistent Journal Limits

Edit the journald configuration:

```bash
sudo nano /etc/systemd/journald.conf
```

Example settings:

```ini
[Journal]
SystemMaxUse=500M
SystemKeepFree=1G
MaxRetentionSec=30day
```

Apply the configuration:

```bash
sudo systemctl restart systemd-journald
```

Choose limits according to the system's storage capacity and log-retention requirements.

# 🗁 Monitoring Storage Usage with watch

The `watch` command repeatedly executes a command and displays its output.

It is useful for observing storage changes during large file transfers or maintenance operations.

### 🖆 Monitor Filesystem Usage

```bash
watch -n 5 df -h
```

This refreshes the output every five seconds.

### 🖆 Monitor a Specific Filesystem

```bash
watch -n 3 'df -h /'
```

### 🖆 Monitor a Directory's Usage

```bash
watch -n 5 'du -sh /var'
```

### 🖆 Highlight Changes

```bash
watch -d -n 2 df -h
```

The `-d` option highlights differences between updates.

Press `Ctrl + C` to stop monitoring.

# 🗁 Investigating Low Disk Space

When a Linux filesystem approaches full capacity, applications may fail to write data.

This can affect:

* Database operations.
* Application logs.
* Package installation.
* Temporary file creation.
* User uploads.
* System updates.
* Application performance.

### 🖆 Step 1: Check Filesystem Capacity

```bash
df -h
```

Identify filesystems with high usage percentages.

### 🖆 Step 2: Check Inode Usage

```bash
df -i
```

Determine whether the problem is exhausted storage blocks or inodes.

### 🖆 Step 3: Identify Large Directories

For the root filesystem:

```bash
sudo du -xhd1 / | sort -hr
```

Inspect the largest directories individually.

For example:

```bash
sudo du -xhd1 /var | sort -hr
```

### 🖆 Step 4: Identify Large Files

```bash
sudo find /var -xdev -type f -size +100M -exec ls -lh {} \;
```

### 🖆 Step 5: Check Deleted Open Files

```bash
sudo lsof +L1
```

Look for processes holding large deleted files open.

### 🖆 Step 6: Check Application and System Logs

```bash
sudo journalctl --disk-usage
```

Inspect log directory usage:

```bash
sudo du -sh /var/log
```

### 🖆 Step 7: Review Cleanup Opportunities

Potential cleanup areas include:

* Package download caches.
* Old journal archives.
* Application-generated temporary files.
* Unused backups.
* Old build artifacts.
* Unnecessary container images and volumes.

Inspect files before deleting them.

### 🖆 Step 8: Verify Available Space

After cleanup:

```bash
df -h
df -i
```

Confirm that the expected capacity has been recovered.

# 🗁 Storage Monitoring with Shell Scripts

Shell scripts can automate routine disk-usage checks.

### 🖆 Basic Disk Usage Report

Create a script:

```bash
nano disk-usage.sh
```

Add:

```bash
#!/usr/bin/env bash

echo "Disk Usage Report"
echo "================="

df -h
```

Make it executable:

```bash
chmod +x disk-usage.sh
```

Run it:

```bash
./disk-usage.sh
```

### 🖆 Monitor Root Filesystem Usage

Create:

```bash
nano disk-alert.sh
```

Add:

```bash
#!/usr/bin/env bash

THRESHOLD=80

USAGE=$(df -P / | awk 'NR==2 {gsub(/%/, "", $5); print $5}')

echo "Root filesystem usage: ${USAGE}%"

if [ "$USAGE" -ge "$THRESHOLD" ]; then
    echo "WARNING: Root filesystem usage is above ${THRESHOLD}%"
else
    echo "Root filesystem usage is normal."
fi
```

Make it executable:

```bash
chmod +x disk-alert.sh
```

Run:

```bash
./disk-alert.sh
```

This script checks the percentage of filesystem space used by `/`.

### 🖆 Monitor Multiple Filesystems

```bash
#!/usr/bin/env bash

THRESHOLD=80

df -P -x tmpfs -x devtmpfs |
awk -v threshold="$THRESHOLD" '
NR > 1 {
    usage = $5
    gsub(/%/, "", usage)

    if (usage >= threshold) {
        printf "WARNING: %s is %s%% full\n", $6, usage
    } else {
        printf "OK: %s is %s%% full\n", $6, usage
    }
}'
```

This script checks mounted filesystems while excluding common temporary filesystems.

# 🗁 Understanding Sparse Files

A sparse file is a file whose logical size is larger than the amount of physical storage allocated to it.

Sparse files are useful for virtual machine disks, databases, and other applications that work with large files containing unused regions.

### 🖆 Create a Sparse File

Create a 1 GiB sparse file:

```bash
truncate -s 1G sparse-file.img
```

### 🖆 Inspect Its Logical Size

```bash
ls -lh sparse-file.img
```

The file may appear to have a size of 1 GiB.

### 🖆 Inspect Allocated Storage

```bash
du -h sparse-file.img
```

The reported allocated space may be much smaller than its logical size.

### 🖆 Compare Apparent Size

```bash
du -h --apparent-size sparse-file.img
```

This reports the apparent logical size rather than the allocated filesystem blocks.

### 🖆 Allocate Storage to the File

Write data into the sparse file:

```bash
dd if=/dev/zero of=sparse-file.img bs=1M count=100 conv=notrunc
```

Inspect the allocated storage again:

```bash
du -h sparse-file.img
```

The allocated size may increase because additional blocks have been written.

# 🗁 Storage Usage Best Practices

### 🖆 Monitor Filesystem Capacity Regularly

Use:

```bash
df -h
```

Monitor critical filesystems, especially:

* `/`
* `/home`
* `/var`
* Application data volumes.
* Database storage volumes.

### 🖆 Monitor Inodes

Use:

```bash
df -i
```

A large number of small files can exhaust inode capacity.

### 🖆 Analyze Large Directories

Use:

```bash
sudo du -xhd1 / | sort -hr
```

This provides a useful overview of storage distribution.

### 🖆 Keep Logs Under Control

Use journald retention settings and appropriate application log rotation.

### 🖆 Avoid Blind Cleanup

Do not delete unfamiliar files from system directories simply because they are large.

Identify their purpose and the application that owns them.

### 🖆 Use Dedicated Storage for Large Data

Where appropriate, separate large application, database, backup, and user-data directories onto dedicated filesystems or logical volumes.

### 🖆 Maintain Storage Capacity Alerts

Configure monitoring systems to alert administrators before filesystems become full.

A common operational approach is to investigate at 80% usage and apply more urgent remediation as capacity approaches exhaustion.

# 🗁 Practical Exercises

### 🖆 Exercise: Analyze Filesystem Capacity

1. Run `df -h`.
2. Identify all mounted filesystems.
3. Inspect filesystem types using `df -Th`.
4. Check inode usage using `df -i`.
5. Record the filesystem with the highest utilization.

### 🖆 Exercise: Find Large Directories

1. Analyze `/home` using `du -h --max-depth=1`.
2. Sort the output using `sort -hr`.
3. Identify the largest directory.
4. Investigate its subdirectories.
5. Record the three largest storage consumers.

### 🖆 Exercise: Find Large Files

1. Search `/home` for files larger than 100 MiB.
2. Display their sizes.
3. Sort the results.
4. Identify the five largest files.
5. Inspect their purpose without deleting them.

### 🖆 Exercise: Use ncdu

1. Install `ncdu`.
2. Analyze your home directory.
3. Navigate through the largest directories.
4. Compare its findings with `du`.
5. Export the analysis to a JSON file.

### 🖆 Exercise: Investigate Deleted Open Files

1. Create a disposable test log file.
2. Open it in a process.
3. Delete its directory entry while keeping the process open.
4. Run `lsof +L1`.
5. Observe that storage remains allocated.
6. Close the process.
7. Check filesystem usage again.

### 🖆 Exercise: Create a Disk Usage Alert

1. Create a Bash monitoring script.
2. Set a configurable usage threshold.
3. Read filesystem usage using `df`.
4. Compare the usage against the threshold.
5. Display a warning when the threshold is reached.
6. Test the script against different threshold values.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the purpose of the `df` command?
2. What is the purpose of the `du` command?
3. What is the difference between filesystem usage and directory usage?
4. What does the `-h` option do?
5. What does `du -sh` display?
6. How can you inspect inode usage?
7. Why can a filesystem run out of inodes while still having free disk space?
8. What is the difference between apparent file size and allocated storage?
9. How can you find files larger than 1 GiB?
10. What is the purpose of `sort -hr`?
11. What is `ncdu`?
12. How can you inspect the storage consumed by `/var`?
13. Why might `df` report more used storage than `du`?
14. What is a deleted open file?
15. Which command can identify deleted files still held open by processes?
16. Where are APT package archives commonly stored?
17. Which command removes downloaded APT package archives?
18. How can you inspect systemd journal disk usage?
19. What does the `-x` option do in `du`?
20. Why should administrators monitor disk usage regularly?

### 🖆 Answers

1. It reports filesystem capacity and usage.
2. It estimates file and directory storage usage.
3. Filesystem usage reports capacity at the mounted filesystem level; directory usage analyzes storage attributed to directory entries.
4. It displays sizes in human-readable units.
5. The summarized total usage of a directory.
6. `df -i`.
7. Every filesystem object requiring an inode needs an available inode, regardless of remaining data-block capacity.
8. Apparent size is the logical file length; allocated storage is the space actually allocated by the filesystem.
9. `find /path -type f -size +1G`.
10. It sorts human-readable values in reverse order.
11. An interactive terminal-based disk usage analyzer.
12. `sudo du -sh /var` or `sudo du -h --max-depth=1 /var`.
13. Deleted open files, filesystem metadata, reserved blocks, and other allocation differences.
14. A file whose directory entry has been removed but whose storage remains allocated because a process still has it open.
15. `sudo lsof +L1`.
16. `/var/cache/apt/archives/`.
17. `sudo apt clean`.
18. `journalctl --disk-usage`.
19. It prevents crossing filesystem boundaries.
20. To detect storage problems before they disrupt applications and system operations.

# 🗁 Key Takeaways

* `df` reports filesystem capacity and usage.
* `du` analyzes file and directory storage consumption.
* `df -i` checks inode utilization.
* `find` locates files based on size, age, and other attributes.
* `ncdu` provides interactive disk usage analysis.
* `sort` helps identify the largest storage consumers.
* Deleted files held open by processes can consume storage invisibly.
* APT caches and system journals are common cleanup targets.
* Sparse files can have a large logical size but use relatively little physical storage.
* Regular monitoring and capacity alerts help prevent filesystem exhaustion.

# 🗁 Further Reading

* [GNU Coreutils: df](https://www.gnu.org/software/coreutils/manual/html_node/df-invocation.html)
* [GNU Coreutils: du](https://www.gnu.org/software/coreutils/manual/html_node/du-invocation.html)
* [GNU Findutils Manual](https://www.gnu.org/software/findutils/manual/)
* [ncdu Project](https://dev.yorhel.nl/ncdu)
* [Linux Manual: lsof](https://man7.org/linux/man-pages/man8/lsof.8.html)
* [Linux Manual: find](https://man7.org/linux/man-pages/man1/find.1.html)
* [systemd Journal Documentation](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
