# Filesystem Performance

Filesystem performance describes how efficiently an operating system stores, retrieves, updates, and manages files and directories.

It affects application responsiveness, database throughput, server capacity, boot time, and overall system performance.

Filesystem performance depends on several factors, including storage hardware, filesystem architecture, I/O patterns, caching, allocation strategies, mount options, and system workload.

# 🗁 Filesystem Performance Fundamentals

### 🖆 What Is Filesystem Performance?

Filesystem performance measures the efficiency of filesystem operations.

Common operations include:

* Creating files.
* Opening and closing files.
* Reading and writing data.
* Creating and removing directories.
* Searching directory entries.
* Updating metadata.
* Allocating and releasing storage blocks.
* Synchronizing data to persistent storage.

### 🖆 Performance Metrics

Several metrics are used to evaluate filesystem and storage performance.

| Metric | Description | Typical unit |
|---|---|---|
| Throughput | Amount of data transferred per second | MB/s, GB/s |
| IOPS | Number of I/O operations completed per second | Operations/second |
| Latency | Time required to complete an operation | µs, ms |
| Queue depth | Number of outstanding I/O requests | Requests |
| CPU utilization | Processor time consumed by filesystem and I/O operations | Percentage |
| Metadata performance | Efficiency of directory and metadata operations | Operations/second |

### 🖆 Throughput

Throughput measures how much data a filesystem transfers during a given period.

It is especially important for:

* Large file transfers.
* Video processing.
* Backup operations.
* Database sequential scans.
* Media streaming.
* Scientific computing.

Example:

A storage device transferring 500 MB in one second provides approximately 500 MB/s of throughput.

### 🖆 IOPS

Input/Output Operations Per Second measures how many storage operations can be completed per second.

It is particularly important for workloads involving many small operations.

Examples:

* Database transactions.
* Virtual machine workloads.
* Application metadata access.
* Random file access.
* Mail servers.

### 🖆 Latency

Latency measures the time between an I/O request and its completion.

Low latency improves responsiveness.

For example, an application that repeatedly reads small files may benefit more from low latency than from high sequential throughput.

### 🖆 Queue Depth

Queue depth represents the number of outstanding I/O requests waiting for or being processed by a storage device.

Higher queue depth can improve parallelism when a device supports multiple concurrent operations.

However, increasing queue depth does not always improve performance. It can increase waiting time when the device is already saturated.

### 🖆 Sequential and Random I/O

Sequential I/O accesses data in a mostly continuous sequence.

Random I/O accesses data at less predictable locations.

```mermaid
flowchart TD
    A["Filesystem I/O"] --> B["Sequential I/O"]
    A --> C["Random I/O"]
    B --> D["Large Continuous Transfers"]
    C --> E["Small Independent Requests"]
    D --> F["Throughput Sensitive"]
    E --> G["IOPS and Latency Sensitive"]
```

# 🗁 Filesystem Performance Factors

### 🖆 Storage Hardware

Storage hardware has a significant influence on filesystem performance.

Important hardware characteristics include:

* Storage technology.
* Interface bandwidth.
* Controller performance.
* Flash-memory characteristics.
* Mechanical seek time.
* Device cache.
* Firmware.
* Endurance and thermal behavior.

An NVMe SSD generally provides lower latency and greater parallel I/O capability than a conventional HDD.

### 🖆 Filesystem Architecture

Filesystem implementations use different internal structures and allocation strategies.

Examples:

* ext4 uses extents and journaling.
* XFS uses allocation groups and extent-based allocation.
* Btrfs uses copy-on-write structures.
* ZFS uses copy-on-write and integrated storage management.
* NTFS uses Master File Table records and journaling.

The best choice depends on the workload and required features.

### 🖆 Block Size

Block size determines the unit used by a filesystem for allocating data.

Larger allocation units can reduce metadata overhead for large files but may increase wasted space for small files.

Smaller allocation units can improve space efficiency for certain workloads but may increase metadata and management overhead.

### 🖆 Metadata Operations

Filesystem metadata describes files and directories.

Metadata operations include:

* Looking up filenames.
* Reading file attributes.
* Updating timestamps.
* Changing permissions.
* Creating directory entries.
* Allocating inodes or equivalent structures.

Workloads containing many small files can become metadata-intensive.

### 🖆 Directory Structure

Directory organization can influence lookup and traversal performance.

Deep directory hierarchies, large directories, and repeated metadata lookups can affect application performance.

Filesystem implementations use different directory indexing structures and caching mechanisms.

### 🖆 Fragmentation

Fragmentation occurs when file data is stored in multiple non-contiguous storage regions.

It can increase the number of storage operations required to access data.

Fragmentation is generally more significant for HDDs because of mechanical seek time.

SSDs are not affected by mechanical seek time, but fragmented allocation can still influence metadata overhead and I/O efficiency.

### 🖆 Filesystem Caching

Operating systems cache filesystem data and metadata to reduce repeated storage access.

Caching can improve:

* File reads.
* Directory lookups.
* Metadata operations.
* Application startup.
* Repeated access to frequently used files.

Performance measurements must account for whether data is already cached.

# 🗁 Linux Filesystem Performance

### 🖆 Linux Virtual File System

The Linux Virtual File System (VFS) provides a common interface between applications and filesystem implementations.

It allows applications to use standard file operations without needing to know the internal structure of each filesystem.

VFS-related caching and lookup mechanisms include:

* Dentry cache.
* Inode cache.
* Page cache.

### 🖆 Page Cache

The page cache stores file data in memory to reduce physical storage reads.

When an application reads a file, Linux may satisfy the request from cached pages rather than accessing the storage device.

Benefits include:

* Faster repeated reads.
* Reduced storage I/O.
* Improved application responsiveness.
* Better utilization of available memory.

Inspect memory information:

```bash
free -h
```

Inspect system memory statistics:

```bash
cat /proc/meminfo
```

### 🖆 Dentry Cache

The directory-entry cache stores information used during pathname lookup.

It helps the kernel resolve file and directory names more efficiently.

This is particularly useful when applications repeatedly access files through the same directory hierarchy.

### 🖆 Inode Cache

The inode cache stores information about filesystem objects.

It reduces repeated metadata retrieval from storage.

Cached inode information can include attributes such as:

* File type.
* Permissions.
* Ownership.
* Timestamps.
* Storage block references.

### 🖆 Writeback Caching

Linux can temporarily retain modified file data in memory before writing it to storage.

The kernel periodically writes dirty pages to the underlying filesystem.

This behavior can improve write performance by combining and scheduling storage operations.

Inspect dirty-page configuration:

```bash
sysctl vm.dirty_background_ratio
sysctl vm.dirty_ratio
```

Inspect writeback-related kernel settings:

```bash
sysctl -a | grep '^vm.dirty'
```

### 🖆 Synchronization

Applications can request that modified data be synchronized with storage.

Common system calls include:

* `fsync()`
* `fdatasync()`
* `sync()`

Linux provides the `sync` command:

```bash
sync
```

Synchronization behavior depends on the filesystem, device, storage controller, and hardware cache configuration.

# 🗁 Filesystem I/O Scheduling

### 🖆 What Is I/O Scheduling?

I/O scheduling determines how storage requests are organized and submitted to block devices.

Schedulers can influence:

* Request ordering.
* Throughput.
* Latency.
* Fairness.
* Queue utilization.

The best scheduler depends on the device and workload.

### 🖆 Linux I/O Schedulers

Common Linux block I/O schedulers include:

| Scheduler | Description |
|---|---|
| `none` | Minimal scheduling, commonly used with devices that perform their own command management |
| `mq-deadline` | Uses deadline-oriented scheduling for requests |
| `bfq` | Budget Fair Queueing, designed to provide fairness and responsiveness |

Scheduler availability depends on the kernel, device, and block-layer configuration.

### 🖆 Inspect the Active Scheduler

For a SATA or SCSI-style block device:

```bash
cat /sys/block/sda/queue/scheduler
```

For an NVMe device:

```bash
cat /sys/block/nvme0n1/queue/scheduler
```

The active scheduler is commonly shown in square brackets.

### 🖆 Change the Scheduler Temporarily

Example:

```bash
echo mq-deadline | sudo tee /sys/block/sda/queue/scheduler
```

Verify:

```bash
cat /sys/block/sda/queue/scheduler
```

The selected scheduler must be available for the device.

Changes made through sysfs are generally runtime configuration and may not persist after reboot.

### 🖆 Scheduler Selection Considerations

Consider:

* Device type.
* Workload characteristics.
* Latency requirements.
* Throughput requirements.
* Kernel defaults.
* Application behavior.

Modern SSDs and NVMe devices often use different scheduling strategies from traditional rotational disks.

# 🗁 Filesystem Mount Optimization

### 🖆 Mount Options

Mount options control filesystem behavior and can influence performance.

Examples include:

* `noatime`
* `relatime`
* `lazytime`
* `commit`
* `barrier` where supported
* Filesystem-specific allocation options

The availability and effect of options vary by filesystem and kernel version.

### 🖆 Access Time Updates

Filesystem access timestamps can generate metadata updates.

Common mount options include:

| Option | Behavior |
|---|---|
| `atime` | Updates access timestamps according to filesystem behavior |
| `relatime` | Updates access time under relative-time conditions |
| `noatime` | Avoids access-time updates |
| `lazytime` | Defers some timestamp updates in memory until later writeback conditions |

### 🖆 Using noatime

Example:

```bash
sudo mount -o remount,noatime /data
```

This can reduce access-time metadata updates for workloads that do not require them.

### 🖆 Using relatime

Example:

```bash
sudo mount -o remount,relatime /data
```

`relatime` is commonly used as a practical compromise between timestamp updates and reduced metadata activity.

### 🖆 Journaling Configuration

Journaling provides filesystem consistency mechanisms.

Different journaling modes can have different performance and data-protection characteristics.

For ext4, commonly documented data modes include:

* `data=ordered`
* `data=writeback`
* `data=journal`

The default mode is generally `data=ordered`.

Changing journaling behavior can affect data integrity and recovery characteristics. It should be done only when the trade-offs are understood.

# 🗁 Filesystem-Specific Performance

### 🖆 ext4 Performance

ext4 uses features such as:

* Extents.
* Delayed allocation.
* Multiblock allocation.
* Directory indexing.
* Journaling.

These features support general-purpose workloads.

Inspect filesystem information:

```bash
sudo tune2fs -l /dev/sda1
```

### 🖆 XFS Performance

XFS is designed for scalable storage and parallel workloads.

Important characteristics include:

* Allocation groups.
* Extent-based allocation.
* Efficient large-file handling.
* Metadata journaling.
* Parallel allocation operations.

Inspect XFS information:

```bash
sudo xfs_info /data
```

### 🖆 Btrfs Performance

Btrfs uses copy-on-write structures and integrated storage features.

Performance can be influenced by:

* Data checksumming.
* Compression.
* Snapshots.
* Copy-on-write behavior.
* Fragmentation.
* Metadata allocation.

Inspect usage:

```bash
sudo btrfs filesystem usage /data
```

Inspect fragmentation:

```bash
sudo btrfs filesystem defragment -r -v /data
```

Defragmentation can increase storage usage for files with shared extents or snapshots. Evaluate the consequences before running it.

### 🖆 ZFS Performance

ZFS uses an advanced storage architecture with several performance-related features.

Important components include:

* Adaptive Replacement Cache (ARC).
* Transaction Groups.
* ZFS Intent Log (ZIL).
* Separate Log Devices (SLOG).
* Compression.
* Storage pools.
* Copy-on-write.

Inspect pool status:

```bash
sudo zpool status
```

Display pool I/O statistics:

```bash
sudo zpool iostat -v
```

Inspect datasets:

```bash
sudo zfs list
```

# 🗁 Storage Performance Monitoring

### 🖆 iostat

`iostat` reports CPU and storage I/O statistics.

Run:

```bash
iostat -xz 1
```

Important fields include:

| Field | Description |
|---|---|
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rMB/s` | Read throughput |
| `wMB/s` | Write throughput |
| `await` | Average I/O request completion time |
| `aqu-sz` | Average queue size |
| `%util` | Device utilization indicator |

Interpret these metrics together. A high utilization value alone does not prove that a device is the application bottleneck.

### 🖆 iotop

`iotop` provides process-level I/O activity information.

Run:

```bash
sudo iotop
```

It can help identify processes generating significant read and write traffic.

### 🖆 pidstat

`pidstat` can report process-level I/O statistics.

Run:

```bash
pidstat -d 1
```

It is useful for correlating storage activity with individual processes.

### 🖆 vmstat

`vmstat` reports system-level memory, process, and I/O statistics.

Run:

```bash
vmstat 1
```

Important fields include:

* `si`: Swap in.
* `so`: Swap out.
* `bi`: Blocks received from a block device.
* `bo`: Blocks sent to a block device.
* `wa`: CPU time waiting for I/O.

### 🖆 sar

The System Activity Reporter can collect historical performance statistics.

Display I/O statistics:

```bash
sar -d 1
```

Display memory statistics:

```bash
sar -r 1
```

Availability depends on the installed system-activity monitoring package and its collection configuration.

### 🖆 blktrace

`blktrace` provides detailed tracing of block-layer I/O events.

It can help investigate:

* Request submission.
* Queueing behavior.
* Dispatch.
* Completion.
* I/O latency.

Example:

```bash
sudo blktrace -d /dev/sda -o - | blkparse -i -
```

Detailed block tracing can generate substantial output and should be used selectively.

# 🗁 Filesystem Benchmarking

### 🖆 Why Benchmark Filesystems?

Benchmarking measures filesystem behavior under controlled workloads.

It helps compare configurations and identify performance bottlenecks.

Benchmark results depend on:

* Hardware.
* Filesystem.
* Kernel version.
* Mount options.
* Cache state.
* Workload.
* Benchmark parameters.

### 🖆 fio

`fio` is a flexible I/O benchmarking tool.

It supports:

* Sequential reads.
* Sequential writes.
* Random reads.
* Random writes.
* Mixed workloads.
* Multiple I/O engines.
* Configurable block sizes.
* Configurable queue depths.

Example sequential read test:

```bash
fio --name=sequential-read \
    --filename=/mnt/test/testfile.img \
    --size=1G \
    --rw=read \
    --bs=1M \
    --direct=1 \
    --iodepth=16
```

Example random read test:

```bash
fio --name=random-read \
    --filename=/mnt/test/testfile.img \
    --size=1G \
    --rw=randread \
    --bs=4k \
    --direct=1 \
    --iodepth=32
```

Use dedicated test files or disposable storage devices. Do not run destructive write tests against valuable data.

### 🖆 bonnie++

`bonnie++` is a filesystem and storage benchmarking utility.

It can evaluate:

* Sequential reads.
* Sequential writes.
* File creation.
* File deletion.
* Metadata operations.

Example:

```bash
bonnie++ -d /mnt/test -s 1G -r 512M
```

The workload parameters should be adjusted to the available memory and storage capacity.

### 🖆 filebench

Filebench is a flexible filesystem benchmarking framework.

It supports workload models that simulate application behavior.

Examples of workloads include:

* File servers.
* Web servers.
* Mail servers.
* Database-like activity.

### 🖆 Benchmark Interpretation

A useful benchmark report should include:

* Test environment.
* Storage model.
* Filesystem type.
* Mount options.
* Workload type.
* Block size.
* Queue depth.
* Read/write ratio.
* Throughput.
* IOPS.
* Latency distribution.

A single benchmark result is insufficient to characterize all filesystem workloads.

# 🗁 Filesystem Fragmentation and Optimization

### 🖆 What Is Fragmentation?

Fragmentation occurs when file data is distributed across multiple non-contiguous storage locations.

It can increase the number of I/O operations required to access a file.

### 🖆 Types of Fragmentation

Common categories include:

* File fragmentation.
* Free-space fragmentation.
* Metadata fragmentation.

Fragmentation behavior varies by filesystem architecture and storage technology.

### 🖆 HDD Fragmentation

On HDDs, fragmented files may require additional mechanical head movement.

This can increase access latency.

### 🖆 SSD Fragmentation

SSDs do not have mechanical seek time.

However, fragmented file layouts can still affect metadata access and I/O behavior.

Routine defragmentation is not generally required for SSDs in the same way it historically was for HDDs.

### 🖆 ext4 Defragmentation

ext4 provides an online defragmentation utility for supported files and conditions.

Inspect fragmentation:

```bash
sudo e4defrag -c /data
```

Run defragmentation where appropriate:

```bash
sudo e4defrag /data
```

Defragmentation is not guaranteed to improve performance and should be based on measured conditions.

### 🖆 XFS Defragmentation

XFS provides:

```bash
sudo xfs_fsr /data
```

The utility reorganizes eligible files to improve extent layout.

### 🖆 Btrfs Defragmentation

Btrfs supports:

```bash
sudo btrfs filesystem defragment -r /data
```

Defragmentation may affect copy-on-write behavior and shared extents.

Evaluate snapshot and storage-usage implications before using it.

# 🗁 Storage Capacity and Space Optimization

### 🖆 Monitoring Filesystem Capacity

Monitor filesystem capacity with:

```bash
df -hT
```

This displays:

* Filesystem.
* Total size.
* Used space.
* Available space.
* Usage percentage.
* Mount point.

### 🖆 Finding Large Directories

Use:

```bash
sudo du -h --max-depth=1 /var
```

Find large files:

```bash
sudo find /var -type f -size +100M -print
```

Identify storage usage by directory:

```bash
sudo du -sh /var/log /var/cache /var/tmp
```

### 🖆 Finding Inode Usage

A filesystem can run out of available inodes even when free storage capacity remains.

Inspect inode usage:

```bash
df -i
```

A high inode usage percentage can indicate a workload containing many small files.

### 🖆 Reducing Unnecessary Data

Potential storage cleanup tasks include:

* Removing obsolete temporary files.
* Rotating application logs.
* Cleaning package caches.
* Removing unused application data.
* Archiving old files.
* Applying retention policies.

Cleanup should follow application and system requirements rather than deleting files indiscriminately.

# 🗁 Performance Troubleshooting

### 🖆 Identifying a Storage Bottleneck

A storage bottleneck occurs when storage performance limits application or system operations.

Symptoms can include:

* Slow application startup.
* High I/O wait.
* Slow database queries.
* Delayed file operations.
* Long boot times.
* High storage latency.
* Unresponsive applications during heavy I/O.

### 🖆 Diagnose Storage Activity

Inspect block devices:

```bash
lsblk
```

Monitor I/O:

```bash
iostat -xz 1
```

Identify active processes:

```bash
sudo iotop
```

Inspect process-level I/O:

```bash
pidstat -d 1
```

### 🖆 Diagnose High I/O Wait

Inspect CPU and I/O statistics:

```bash
vmstat 1
```

Check the `wa` column.

High I/O wait can indicate processes waiting for storage operations, but it should be interpreted alongside application latency and device statistics.

### 🖆 Diagnose High Disk Utilization

Run:

```bash
iostat -xz 1
```

Inspect:

* Throughput.
* IOPS.
* Average latency.
* Queue size.
* Device utilization.

Determine whether the workload is limited by bandwidth, random IOPS, latency, or queue contention.

### 🖆 Diagnose Slow Metadata Operations

Investigate:

* Large directory structures.
* Excessive file creation.
* Repeated path lookups.
* Inode exhaustion.
* Directory indexing.
* Metadata-heavy application behavior.

Use application profiling and filesystem tracing where necessary.

### 🖆 Diagnose Filesystem Errors

Inspect kernel messages:

```bash
sudo dmesg -T | grep -iE 'error|fail|filesystem|I/O'
```

Inspect recent kernel logs:

```bash
journalctl -k -p warning
```

Filesystem errors may indicate device problems, filesystem corruption, driver issues, or hardware communication failures.

# 🗁 Filesystem Performance Best Practices

### 🖆 Choose the Right Filesystem

Select a filesystem according to:

* Workload.
* Operating-system support.
* Storage technology.
* Required integrity features.
* Snapshot requirements.
* Administrative complexity.

### 🖆 Monitor Before Optimizing

Collect performance data before changing system configuration.

Establish a baseline using:

* `iostat`.
* `vmstat`.
* `pidstat`.
* `fio`.
* Filesystem-specific monitoring tools.

### 🖆 Optimize the Actual Workload

Different applications have different I/O characteristics.

Examples:

| Workload | Important characteristics |
|---|---|
| Database | Latency, random IOPS, synchronization |
| Media server | Sequential throughput |
| Web server | Metadata access and concurrent reads |
| Virtualization | Mixed random and sequential I/O |
| Backup server | Sustained write throughput |
| Development environment | Small-file and metadata operations |

### 🖆 Avoid Unnecessary Mount Changes

Mount options can affect performance, security, and data integrity.

Use documented options and verify their effects under the actual workload.

### 🖆 Maintain Storage Health

Regularly monitor:

* Device health.
* Filesystem capacity.
* Inode utilization.
* Storage latency.
* I/O errors.
* Temperature.
* Backup status.

### 🖆 Test Changes

Apply performance changes in a controlled environment when possible.

Compare measurements before and after the change.

Document configuration changes and retain a rollback procedure.

# 🗁 Practical Exercises

### 🖆 Exercise: Measure Sequential Throughput

Create a dedicated test directory:

```bash
mkdir -p ~/filesystem-benchmark
```

Run a sequential read benchmark using `fio` after creating a suitable test file.

Record:

* Read throughput.
* Average latency.
* IOPS.
* Queue depth.

### 🖆 Exercise: Measure Random I/O

Run:

```bash
fio --name=random-read \
    --filename=~/filesystem-benchmark/test.img \
    --size=512M \
    --rw=randread \
    --bs=4k \
    --direct=1 \
    --iodepth=16
```

Record IOPS and latency.

Compare the result with a sequential workload.

### 🖆 Exercise: Monitor Filesystem Activity

Run:

```bash
iostat -xz 1
```

In another terminal, generate controlled file activity:

```bash
dd if=/dev/zero of=~/filesystem-benchmark/write-test.img \
    bs=1M count=256 conv=fdatasync status=progress
```

Observe changes in throughput and device utilization.

### 🖆 Exercise: Inspect Cache Behavior

Read a large test file multiple times:

```bash
cat ~/filesystem-benchmark/write-test.img > /dev/null
```

Repeat the operation and compare the observed behavior.

Consider the effects of page caching and the limits of simple timing measurements.

### 🖆 Exercise: Investigate Inode Usage

Run:

```bash
df -i
```

Identify filesystems with high inode utilization.

Explain why a filesystem may have free disk space but still fail to create new files.

### 🖆 Exercise: Compare Filesystem Types

Compare ext4, XFS, and Btrfs using a disposable test environment.

Evaluate:

* Sequential throughput.
* Random IOPS.
* Metadata operations.
* Space consumption.
* Snapshot behavior.
* Administrative complexity.

### 🖆 Exercise: Create a Performance Report

Prepare a report containing:

* System hardware.
* Storage device model.
* Operating-system version.
* Kernel version.
* Filesystem type.
* Mount options.
* Benchmark configuration.
* Throughput.
* IOPS.
* Latency.
* Bottleneck analysis.
* Optimization recommendations.

# 🗁 Key Takeaways

* Filesystem performance depends on hardware, architecture, caching, metadata, and workload.
* Throughput measures transferred data per second.
* IOPS measures completed I/O operations per second.
* Latency measures the time required to complete operations.
* Queue depth affects storage parallelism and waiting time.
* Linux uses page, dentry, and inode caches to reduce repeated storage access.
* I/O schedulers organize block-device requests.
* Mount options can influence filesystem behavior and performance.
* ext4, XFS, Btrfs, and ZFS use different performance-related mechanisms.
* `iostat`, `iotop`, `pidstat`, and `vmstat` help monitor storage activity.
* `fio` supports controlled filesystem and storage benchmarking.
* Fragmentation affects HDDs more directly than SSDs.
* Capacity and inode exhaustion are separate storage problems.
* Performance optimization should be based on measurements rather than assumptions.
* Reliable storage management requires continuous monitoring, integrity checks, and tested backups.
