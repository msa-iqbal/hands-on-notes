# Linux Disk Monitoring

Disk monitoring is the process of observing storage capacity, utilization, I/O activity, latency, throughput, and device health.

A Linux system can experience performance problems even when CPU and memory usage appear normal. Slow disks, excessive I/O, filesystem capacity exhaustion, and hardware errors can affect applications, databases, services, and the entire operating system.

This guide covers practical tools and techniques for monitoring disk usage and storage performance on Linux.

# 🗁 What Is Disk Monitoring?

Disk monitoring helps administrators understand how storage devices and filesystems are being used.

Important monitoring areas include:

| Area | Description |
|---|---|
| Disk capacity | Total storage available on a device |
| Filesystem usage | Space consumed by files and directories |
| Inode usage | Number of filesystem objects consumed |
| I/O throughput | Amount of data read and written |
| IOPS | Number of read/write operations per second |
| I/O latency | Time required to complete storage operations |
| I/O utilization | Percentage of time a device is busy |
| Device health | Physical or virtual storage device condition |

Disk monitoring is useful for:

* Detecting low disk space.
* Identifying directories consuming excessive storage.
* Investigating slow applications.
* Finding processes generating heavy disk I/O.
* Detecting storage bottlenecks.
* Monitoring disk errors and hardware health.
* Planning storage expansion.

# 🗁 Disk Devices and Filesystems

Linux exposes storage devices through the device hierarchy, usually under `/dev`.

Examples:

| Device | Description |
|---|---|
| `/dev/sda` | First SATA or SCSI disk |
| `/dev/sdb` | Second SATA or SCSI disk |
| `/dev/nvme0n1` | First NVMe storage device |
| `/dev/sda1` | First partition on `/dev/sda` |
| `/dev/nvme0n1p1` | First partition on an NVMe device |
| `/dev/mapper/vg0-root` | Logical volume managed by device mapper |

A storage device may contain partitions, logical volumes, and filesystems.

A filesystem is generally mounted at a directory called a mount point.

For example:

```text
Physical Disk
    |
    v
Partition
    |
    v
Filesystem
    |
    v
Mount Point
    |
    v
Directories and Files
```

Linux monitoring must distinguish between device-level activity and filesystem-level capacity.

A filesystem can be full even when the physical disk contains other unused partitions.

# 🗁 Monitoring Filesystem Capacity with df

The `df` command displays filesystem space usage.

```bash
df
```

Display values in a human-readable format:

```bash
df -h
```

Example:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p2  100G   65G   30G  69% /
/dev/nvme0n1p3  400G  220G  160G  58% /home
tmpfs            16G  120M   16G   1% /run
```

Important columns:

| Column | Meaning |
|---|---|
| Filesystem | Device or filesystem identifier |
| Size | Total filesystem capacity |
| Used | Space currently used |
| Avail | Available space |
| Use% | Percentage of used space |
| Mounted on | Mount point |

Check a specific filesystem:

```bash
df -h /
```

Check the filesystem containing your home directory:

```bash
df -h "$HOME"
```

Display filesystem types:

```bash
df -Th
```

Display inode usage:

```bash
df -i
```

Inode usage is important because a filesystem can run out of inodes even when it still has free disk space.

For example, an application that creates millions of small files may exhaust available inodes.

# 🗁 Monitoring Directory Usage with du

The `du` command estimates how much disk space files and directories consume.

Display directory sizes:

```bash
du -h
```

Display the total size of a directory:

```bash
du -sh /var/log
```

Display the size of each immediate subdirectory:

```bash
du -h --max-depth=1 /var
```

Find the largest directories in a location:

```bash
du -h --max-depth=1 /var | sort -hr
```

Find the largest directories inside your home directory:

```bash
du -h --max-depth=1 "$HOME" | sort -hr
```

Find the 20 largest files under a directory:

```bash
find /var -type f -printf '%s %p\n' 2>/dev/null \
  | sort -nr \
  | head -20
```

Display file sizes in a human-readable format:

```bash
find /var -type f -printf '%s %p\n' 2>/dev/null \
  | sort -nr \
  | head -20 \
  | numfmt --field=1 --to=iec
```

Note that `du` measures filesystem space consumption, while `ls -l` generally displays logical file sizes. Sparse files, hard links, compression, and filesystem features can cause differences.

# 🗁 Interactive Disk Usage Analysis with ncdu

`ncdu` is an interactive disk usage analyzer.

Install it on Ubuntu or Debian:

```bash
sudo apt install ncdu
```

Analyze the root filesystem:

```bash
sudo ncdu -x /
```

Analyze the home directory:

```bash
ncdu "$HOME"
```

The `-x` option keeps the scan on the same filesystem and avoids traversing other mounted filesystems.

Useful keyboard controls:

| Key | Action |
|---|---|
| Arrow Up / Down | Navigate entries |
| Enter | Open a directory |
| Left Arrow | Return to the parent directory |
| `g` | Show percentage information |
| `d` | Delete the selected entry |
| `q` | Quit |

Use deletion carefully. Removing application data or system files can break services and applications.

# 🗁 Monitoring Block Devices with lsblk

The `lsblk` command displays block devices and their relationships.

```bash
lsblk
```

Display additional filesystem information:

```bash
lsblk -f
```

Display selected columns:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
```

Example:

```text
NAME        SIZE TYPE FSTYPE MOUNTPOINTS MODEL
nvme0n1   512G  disk                   NVMe SSD
├─nvme0n1p1  1G  part vfat   /boot/efi
├─nvme0n1p2 80G  part ext4   /
└─nvme0n1p3 431G part ext4   /home
```

This helps identify:

* Physical disks.
* Partitions.
* Logical volumes.
* Filesystem types.
* Mount points.
* Storage device models.

For detailed partition information:

```bash
sudo fdisk -l
```

# 🗁 Monitoring Disk I/O with iostat

The `iostat` command reports CPU and device I/O statistics.

Install the required package on Ubuntu or Debian:

```bash
sudo apt install sysstat
```

Display disk statistics:

```bash
iostat
```

Display extended device statistics:

```bash
iostat -x
```

Refresh statistics every second:

```bash
iostat -x 1
```

Collect five reports at one-second intervals:

```bash
iostat -x 1 5
```

Example:

```text
Device       r/s    w/s   rMB/s   wMB/s  await  %util
nvme0n1     12.5   35.2    0.80    2.10   1.20   18.5
```

Important columns:

| Column | Meaning |
|---|---|
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rMB/s` | Read throughput in MB/s |
| `wMB/s` | Write throughput in MB/s |
| `await` | Average I/O request time in milliseconds |
| `%util` | Percentage of elapsed time during which the device had I/O requests outstanding |

Additional useful columns in extended reports include:

* `r_await`: Average read request time.
* `w_await`: Average write request time.
* `aqu-sz`: Average queue length.
* `rareq-sz`: Average read request size.
* `wareq-sz`: Average write request size.

Interpretation:

* High throughput indicates substantial data transfer.
* High IOPS indicates frequent storage operations.
* High `await` can indicate storage latency.
* A growing queue may indicate that requests are accumulating.
* High `%util` can indicate a heavily occupied device.

Do not interpret `%util` as a universal performance limit. Its meaning depends on the storage architecture. SSDs, NVMe devices, RAID arrays, virtual disks, and devices with parallel I/O capabilities behave differently.

Also remember that the first report can include statistics accumulated since boot. Use an interval report to observe current activity.

# 🗁 Monitoring Disk Activity with iotop

`iotop` identifies processes generating disk I/O.

Install it:

```bash
sudo apt install iotop
```

Run it with administrative privileges:

```bash
sudo iotop
```

Show only processes performing I/O:

```bash
sudo iotop -o
```

Display accumulated I/O information:

```bash
sudo iotop -a
```

Important columns include:

| Column | Meaning |
|---|---|
| TID | Thread identifier |
| USER | Process owner |
| DISK READ | Read throughput |
| DISK WRITE | Write throughput |
| IO | I/O waiting percentage |
| COMMAND | Process or command name |

This tool is useful when a server or desktop system experiences heavy disk activity.

For example, you may discover that:

* A database is performing frequent writes.
* A backup process is reading large amounts of data.
* A logging service is writing continuously.
* A package manager is updating files.
* A process is generating excessive temporary data.

Depending on the kernel and permissions, `iotop` may require task accounting support or may display limited information.

# 🗁 Monitoring Processes with pidstat

`pidstat` provides per-process resource statistics.

It is included in the `sysstat` package.

Monitor disk I/O by process:

```bash
pidstat -d
```

Refresh every second:

```bash
pidstat -d 1
```

Collect five reports:

```bash
pidstat -d 1 5
```

Important columns include:

| Column | Meaning |
|---|---|
| PID | Process identifier |
| kB_rd/s | Data read per second |
| kB_wr/s | Data written per second |
| kB_ccwr/s | Data written that may have been canceled or truncated |
| Command | Process name |

This is useful when you need to identify which process is responsible for disk activity without using an interactive interface.

# 🗁 Monitoring Disk Statistics with vmstat

The `vmstat` command reports system-wide virtual memory and I/O statistics.

```bash
vmstat
```

Refresh every second:

```bash
vmstat 1
```

Collect five reports:

```bash
vmstat 1 5
```

Example:

```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 1200000 50000 2500000  0    0    12    40  250  600  5  2 90  3  0
```

Important I/O columns:

| Column | Meaning |
|---|---|
| `bi` | Blocks received from a block device |
| `bo` | Blocks sent to a block device |

Other useful columns:

* `r`: Processes waiting for CPU time.
* `b`: Processes blocked.
* `si`: Memory swapped in.
* `so`: Memory swapped out.
* `wa`: CPU time spent waiting for I/O.

A consistently high `wa` value may indicate that processes are spending significant time waiting for storage or other I/O operations.

However, `wa` alone does not identify the responsible device. Combine it with `iostat` and process-level tools.

# 🗁 Monitoring Disk Activity Through /proc

Linux exposes kernel and device statistics through the `/proc` virtual filesystem.

Inspect block device statistics:

```bash
cat /proc/diskstats
```

The output contains counters for each block device.

These statistics include:

* Completed reads.
* Completed writes.
* Sectors read.
* Sectors written.
* Time spent performing I/O.
* I/O operations in progress.
* Time spent waiting for I/O.

Inspect the kernel's block device list:

```bash
cat /proc/partitions
```

Inspect mounted filesystems:

```bash
cat /proc/mounts
```

These interfaces are useful for system diagnostics and custom monitoring scripts.

# 🗁 Monitoring Disk Health with smartctl

`smartctl` reads SMART information from supported storage devices.

SMART stands for Self-Monitoring, Analysis and Reporting Technology.

Install the required package:

```bash
sudo apt install smartmontools
```

List available devices:

```bash
sudo smartctl --scan
```

Display device information:

```bash
sudo smartctl -i /dev/sda
```

Display SMART health status and attributes:

```bash
sudo smartctl -H -A /dev/sda
```

Display a complete SMART report:

```bash
sudo smartctl -a /dev/sda
```

For an NVMe device:

```bash
sudo smartctl -a /dev/nvme0
```

Some devices and controllers require additional options or vendor-specific support.

Important attributes on many SATA drives include:

| Attribute | Description |
|---|---|
| Reallocated Sector Count | Sectors remapped because of media problems |
| Current Pending Sector | Sectors waiting for possible remapping |
| Offline Uncorrectable | Uncorrectable errors detected during offline testing |
| Power-On Hours | Total operating time |
| Temperature | Drive temperature |
| UDMA CRC Error Count | Interface communication errors |

SMART attribute IDs, raw values, and vendor interpretations vary between devices. Do not rely on one attribute or a simple overall health status as a guarantee that a drive will not fail.

Run a short self-test:

```bash
sudo smartctl -t short /dev/sda
```

Run an extended self-test:

```bash
sudo smartctl -t long /dev/sda
```

Check the test results:

```bash
sudo smartctl -l selftest /dev/sda
```

Self-tests may take time and their availability depends on the device and interface.

For NVMe drives, health information may also be available through:

```bash
sudo nvme smart-log /dev/nvme0
```

Install the NVMe command-line tools if needed:

```bash
sudo apt install nvme-cli
```

# 🗁 Monitoring Disk Errors with dmesg

Kernel messages can reveal storage-related problems.

Display recent kernel messages:

```bash
sudo dmesg
```

Filter for storage-related errors:

```bash
sudo dmesg | grep -Ei 'error|fail|I/O|nvme|ata|scsi|ext4'
```

Display recent messages with human-readable timestamps:

```bash
sudo dmesg -T | tail -100
```

Common storage-related messages include:

* I/O errors.
* Filesystem errors.
* Device resets.
* NVMe controller timeouts.
* SATA link errors.
* Read or write failures.

For systems using systemd, inspect kernel logs through the journal:

```bash
sudo journalctl -k
```

Display kernel errors from the current boot:

```bash
sudo journalctl -k -p err -b
```

Repeated I/O errors should be investigated because they may indicate a failing device, controller problem, cable issue, or storage configuration problem.

# 🗁 Monitoring Disk Performance with ioping

`ioping` measures storage response time by performing I/O operations.

Install it:

```bash
sudo apt install ioping
```

Measure filesystem response time:

```bash
ioping .
```

Measure a mounted filesystem:

```bash
ioping /home
```

Run ten requests:

```bash
ioping -c 10 .
```

Example output:

```text
4 requests completed in 3.01 ms
min/avg/max/mdev = 0.42/0.75/1.10/0.25 ms
```

This can help compare storage response times between filesystems or devices.

The results depend on cache behavior, filesystem configuration, workload, and system activity. They should not be treated as a complete storage benchmark.

# 🗁 Monitoring Disk Performance with fio

`fio` is a flexible storage benchmarking and workload-generation tool.

Install it:

```bash
sudo apt install fio
```

Run a sequential read test against a temporary test file:

```bash
fio --name=sequential-read \
    --filename=/tmp/fio-test.bin \
    --size=1G \
    --rw=read \
    --bs=1M \
    --direct=1 \
    --ioengine=libaio \
    --iodepth=16 \
    --runtime=30 \
    --time_based \
    --group_reporting
```

Run a sequential write test:

```bash
fio --name=sequential-write \
    --filename=/tmp/fio-test.bin \
    --size=1G \
    --rw=write \
    --bs=1M \
    --direct=1 \
    --ioengine=libaio \
    --iodepth=16 \
    --runtime=30 \
    --time_based \
    --group_reporting
```

Run a random read/write workload:

```bash
fio --name=random-rw \
    --filename=/tmp/fio-test.bin \
    --size=1G \
    --rw=randrw \
    --rwmixread=70 \
    --bs=4k \
    --direct=1 \
    --ioengine=libaio \
    --iodepth=16 \
    --runtime=30 \
    --time_based \
    --group_reporting
```

Important options:

| Option | Meaning |
|---|---|
| `--name` | Test name |
| `--filename` | Test file or target |
| `--size` | Test data size |
| `--rw` | Read/write access pattern |
| `--bs` | Block size |
| `--direct=1` | Use direct I/O where supported |
| `--ioengine` | I/O engine |
| `--iodepth` | Requested I/O queue depth |
| `--runtime` | Test duration |
| `--time_based` | Run for the specified duration |
| `--group_reporting` | Summarize results across jobs |

Important performance metrics:

* Bandwidth: Amount of data transferred per second.
* IOPS: Number of I/O operations per second.
* Latency: Time required to complete an operation.
* Percentile latency: Distribution of operation completion times.

**Important:** Benchmarking generates real disk I/O. Use a dedicated test file on a filesystem with sufficient free space. Never point a destructive benchmark at a production disk, partition, or device containing important data.

Benchmark results from a temporary file are not necessarily representative of all workloads or production conditions.

# 🗁 Monitoring Disk Usage with watch

The `watch` command repeatedly executes another command.

Monitor filesystem capacity:

```bash
watch -n 2 df -h
```

Monitor inode usage:

```bash
watch -n 2 df -i
```

Monitor device activity:

```bash
watch -n 2 'iostat -x'
```

Monitor a specific directory:

```bash
watch -n 5 'du -sh /var/log'
```

The `-n` option specifies the refresh interval in seconds.

Press `Ctrl + C` to stop monitoring.

# 🗁 Monitoring Disk Space and Inodes

Disk capacity and inode availability are separate resources.

A filesystem may have:

* Plenty of free space but no available inodes.
* Plenty of inodes but almost no free space.

Check both:

```bash
df -h
df -i
```

Find directories containing many files:

```bash
find /var -xdev -type f 2>/dev/null | wc -l
```

Find directories with large numbers of files at the first level:

```bash
find /var -xdev -mindepth 1 -maxdepth 1 -type d
```

To investigate inode exhaustion, inspect directories containing large numbers of small files, such as application caches, mail queues, temporary directories, and session storage.

# 🗁 Understanding Disk I/O Metrics

Disk performance cannot be evaluated using a single metric.

Consider the following metrics together:

| Metric | What it tells you |
|---|---|
| Capacity | How much storage is available |
| IOPS | How many operations the device handles |
| Throughput | How much data is transferred |
| Latency | How long requests take |
| Queue depth | How many requests are waiting or outstanding |
| Utilization | How busy the device is |

For example:

A database performing many small random reads may have high IOPS but relatively low throughput.

A backup process reading large sequential files may have high throughput but comparatively low IOPS.

A device can also show low throughput while experiencing high latency if requests are blocked or the storage system is unhealthy.

Always compare measurements against the expected workload and the device's baseline performance.

# 🗁 Common Disk Monitoring Problems

**Filesystem Almost Full**

Check:

```bash
df -h
```

Identify large directories:

```bash
sudo du -xhd1 / 2>/dev/null | sort -hr
```

Investigate logs, caches, backups, application data, and temporary files.

**Inodes Exhausted**

Check:

```bash
df -i
```

Find directories containing many files:

```bash
find /var -xdev -type f 2>/dev/null | wc -l
```

Investigate applications that generate excessive small files.

**High Disk I/O Wait**

Check:

```bash
iostat -xz 1
```

Identify processes:

```bash
sudo iotop -o
```

Check system activity:

```bash
vmstat 1
```

**Slow Storage Performance**

Inspect:

```bash
iostat -xz 1
```

Check device health:

```bash
sudo smartctl -a /dev/sda
```

Check kernel messages:

```bash
sudo journalctl -k -p warning -b
```

**Unexpected Disk Usage**

Compare filesystem usage and directory usage:

```bash
df -h
sudo du -xhd1 / 2>/dev/null | sort -hr
```

If `df` reports significantly more usage than `du`, investigate:

* Deleted files still held open by running processes.
* Filesystem metadata and reserved blocks.
* Snapshots and copy-on-write storage.
* Files hidden beneath mount points.
* Filesystem-specific allocation behavior.

Find deleted files still held open:

```bash
sudo lsof +L1
```

A process holding a deleted file open continues to occupy its storage blocks until the file descriptor is closed.

# 🗁 Practical Disk Monitoring Workflow

Use the following sequence when investigating storage problems.

**Step 1: Check Filesystem Capacity**

```bash
df -hT
```

**Step 2: Check Inode Availability**

```bash
df -i
```

**Step 3: Identify Large Directories**

```bash
sudo du -xhd1 / 2>/dev/null | sort -hr
```

**Step 4: Inspect Storage Devices**

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,MODEL
```

**Step 5: Observe Disk I/O**

```bash
iostat -xz 1
```

**Step 6: Identify Processes Generating I/O**

```bash
sudo iotop -o
```

**Step 7: Check Device Health**

```bash
sudo smartctl -a /dev/sda
```

**Step 8: Inspect Kernel Errors**

```bash
sudo journalctl -k -p warning -b
```

This workflow provides a structured approach to identifying storage capacity problems, performance bottlenecks, and possible hardware failures.

# 🗁 Example: Investigating a Full Root Filesystem

Assume the root filesystem reports:

```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        50G   48G  500M  99% /
```

First, identify the largest directories:

```bash
sudo du -xhd1 / 2>/dev/null | sort -hr
```

Example:

```text
22G /var
12G /usr
8G  /home
3G  /opt
```

Investigate `/var`:

```bash
sudo du -xhd1 /var | sort -hr
```

Example:

```text
18G /var/log
2G  /var/cache
1G  /var/lib
```

Investigate log files:

```bash
sudo du -ah /var/log | sort -hr | head -20
```

Inspect open deleted files:

```bash
sudo lsof +L1
```

After identifying the cause, use the appropriate application or system maintenance procedure to reclaim space. Avoid blindly deleting files from system directories.

# 🗁 Practical Exercises

**Exercise 1: Inspect Filesystem Capacity**

Run:

```bash
df -hT
```

Identify:

* Your root filesystem.
* Its total capacity.
* Used storage.
* Available storage.
* Filesystem type.

**Exercise 2: Inspect Directory Usage**

Run:

```bash
du -h --max-depth=1 "$HOME" | sort -hr
```

Identify the three largest directories in your home directory.

**Exercise 3: Inspect Disk Devices**

Run:

```bash
lsblk -f
```

Identify your physical storage devices, partitions, filesystems, and mount points.

**Exercise 4: Monitor Disk I/O**

Run:

```bash
iostat -xz 1 5
```

Observe read operations, write operations, throughput, latency, and utilization.

**Exercise 5: Identify I/O-Heavy Processes**

Run:

```bash
sudo iotop -o
```

Identify processes generating disk activity.

**Exercise 6: Inspect SMART Information**

Run:

```bash
sudo smartctl --scan
```

Select a supported device and inspect its health information.

**Exercise 7: Compare Filesystem and Directory Usage**

Run:

```bash
df -h /
sudo du -xhd1 / 2>/dev/null | sort -hr
```

Compare the results and explain why filesystem usage and directory usage may differ.

# 🗁 Knowledge Check

1. What is the difference between `df` and `du`?
2. Which command displays filesystem inode usage?
3. What is the purpose of `lsblk`?
4. Which package provides the `iostat` command?
5. What does the `await` metric represent?
6. How can you identify processes generating heavy disk I/O?
7. What is the difference between IOPS and throughput?
8. What is SMART, and why is it useful?
9. Why can a filesystem run out of inodes while still having free storage?
10. How can deleted files continue consuming disk space?

# 🗁 Key Takeaways

* `df` monitors filesystem capacity and available space.
* `du` identifies storage consumption by files and directories.
* `df -i` monitors inode availability.
* `lsblk` displays block devices and their relationships.
* `iostat` monitors device-level I/O performance.
* `iotop` identifies processes generating disk activity.
* `pidstat` reports per-process I/O statistics.
* `vmstat` provides system-wide I/O and CPU information.
* `smartctl` inspects supported storage device health information.
* `dmesg` and `journalctl` help identify storage-related kernel errors.
* `fio` performs configurable storage benchmarks.
* Disk capacity, throughput, IOPS, latency, and utilization must be analyzed together.

# 🗁 Further Reading

* Linux `df` manual: <https://man7.org/linux/man-pages/man1/df.1.html>
* Linux `du` manual: <https://man7.org/linux/man-pages/man1/du.1.html>
* Linux `iostat` manual: <https://man7.org/linux/man-pages/man1/iostat.1.html>
* Linux `iotop` project: <https://github.com/Tomas-M/iotop>
* smartmontools: <https://www.smartmontools.org/>
* fio documentation: <https://fio.readthedocs.io/>
* Linux kernel block I/O documentation: <https://docs.kernel.org/block/>
