# Storage Monitoring

Storage monitoring is the process of observing disk capacity, filesystem usage, storage performance, I/O activity, and device health.

Storage is a critical operating system resource. Applications depend on storage for files, databases, logs, temporary data, and persistent system information.

Effective storage monitoring helps administrators identify capacity shortages, slow disk operations, hardware failures, and filesystem problems before they cause service interruptions.

# 🗁 Storage Monitoring Fundamentals

### 🖆 What Is Storage Monitoring?

Storage monitoring collects and analyzes information about storage devices and filesystems.

Common monitoring areas include:

* Disk capacity.
* Filesystem utilization.
* Read and write throughput.
* Input/output operations per second.
* Storage latency.
* Disk queue depth.
* Filesystem health.
* Disk errors.
* SMART health information.
* RAID and storage-array status.

### 🖆 Storage Monitoring Layers

Storage monitoring can be performed at different system layers.

```mermaid
flowchart TD
    A[Applications] --> B[Filesystem]
    B --> C[Logical Volumes]
    C --> D[Partitions]
    D --> E[Block Devices]
    E --> F[Physical Storage]
    F --> G[Hardware Health]
```

Each layer provides different information.

| Layer | Monitoring Focus |
|---|---|
| Application | Database and application storage usage |
| Filesystem | Capacity and inode utilization |
| Logical volume | Volume size and allocation |
| Partition | Partition capacity and layout |
| Block device | I/O performance and errors |
| Physical device | SMART health and hardware status |

# 🗁 Disk Capacity Monitoring

Disk capacity monitoring measures how much storage space is available and how much has been consumed.

### 🖆 Check Filesystem Usage

Use `df`:

```bash
df -h
```

Example:

```text
Filesystem      Size  Used Avail Use%
/dev/sda1        50G   30G   20G  60%
/dev/sdb1       100G   85G   15G  85%
```

Important columns:

| Column | Description |
|---|---|
| Filesystem | Mounted filesystem or storage source |
| Size | Total filesystem capacity |
| Used | Consumed filesystem space |
| Avail | Available space |
| Use% | Percentage of filesystem capacity used |
| Mounted on | Mount point |

### 🖆 Check Filesystem Types

```bash
df -Th
```

This displays filesystem types alongside capacity information.

### 🖆 Check Directory Usage

Use `du` to inspect directory sizes:

```bash
du -sh /var/log
```

Inspect immediate subdirectories:

```bash
sudo du -h --max-depth=1 /var
```

Find large files:

```bash
sudo find /var -type f -size +500M -exec ls -lh {} \;
```

These commands help identify directories and files consuming significant storage.

### 🖆 Monitor Disk Usage Continuously

```bash
watch -n 5 df -h
```

This refreshes filesystem usage every five seconds.

# 🗁 Inode Monitoring

Inodes store filesystem metadata such as ownership, permissions, timestamps, and references to file data blocks.

A filesystem can run out of inodes even when it still has available storage capacity.

### 🖆 Check Inode Usage

```bash
df -i
```

Example:

```text
Filesystem      Inodes   IUsed   IFree IUse%
/dev/sda1      3000000  900000 2100000   30%
```

### 🖆 Identify Inode-Heavy Directories

Directories containing large numbers of small files can consume many inodes.

Count files in a directory:

```bash
find /var -xdev -type f | wc -l
```

Find directories containing many entries:

```bash
sudo find /var -xdev -type d -print0 |
while IFS= read -r -d '' dir; do
    count=$(find "$dir" -mindepth 1 -maxdepth 1 -printf '.' | wc -c)
    printf '%8s %s\n' "$count" "$dir"
done | sort -nr | head
```

### 🖆 Why Inode Monitoring Matters

Common symptoms of inode exhaustion include:

* Applications cannot create new files.
* Temporary file creation fails.
* Package installations fail.
* Services report filesystem errors.
* Disk space appears available despite file creation failures.

# 🗁 Disk I/O Monitoring

Disk I/O monitoring measures read and write operations performed by storage devices.

It helps identify storage bottlenecks and understand how applications interact with disks.

### 🖆 IOPS

IOPS stands for Input/Output Operations Per Second.

It measures the number of read and write operations completed by a storage device per second.

High IOPS requirements are common in:

* Databases.
* Virtualization platforms.
* Transaction-processing systems.
* High-concurrency applications.

### 🖆 Throughput

Throughput measures the amount of data transferred over a period of time.

Common units include:

* KiB/s.
* MiB/s.
* GiB/s.
* MB/s.

Sequential workloads generally emphasize throughput, while random workloads often emphasize IOPS and latency.

### 🖆 Storage Latency

Storage latency measures the time required to complete an I/O operation.

High latency can negatively affect:

* Database queries.
* Application response times.
* Virtual machine performance.
* File operations.
* Transaction processing.

### 🖆 Queue Depth

Queue depth represents the number of outstanding storage operations waiting for or being processed by a device.

High queue depth can indicate heavy storage demand, but its significance depends on the device, workload, and performance characteristics.

# 🗁 Linux Storage Monitoring Tools

### 🖆 iostat

The `iostat` utility reports CPU and storage I/O statistics.

Install:

```bash
sudo apt install sysstat
```

Display storage statistics:

```bash
iostat
```

Extended statistics:

```bash
iostat -x
```

Refresh every second:

```bash
iostat -xz 1
```

Important fields:

| Field | Description |
|---|---|
| r/s | Read operations per second |
| w/s | Write operations per second |
| rkB/s | Read throughput in KiB/s |
| wkB/s | Write throughput in KiB/s |
| await | Average I/O request completion time, including queueing |
| aqu-sz | Average queue size |
| %util | Time the device had I/O requests in progress |

The interpretation of `%util` depends on the device architecture. It should not be treated as a universal measure of performance saturation, particularly for parallel devices such as modern SSDs and RAID arrays.

### 🖆 iotop

`iotop` identifies processes performing disk I/O.

Install:

```bash
sudo apt install iotop
```

Run:

```bash
sudo iotop
```

Display accumulated I/O:

```bash
sudo iotop -a
```

It helps identify applications generating excessive disk activity.

### 🖆 pidstat

`pidstat` can display process-level storage I/O statistics.

Run:

```bash
pidstat -d 1
```

Important fields include:

* kB_rd/s: Data read per second.
* kB_wr/s: Data written per second.
* kB_ccwr/s: Data canceled from write operations.

### 🖆 vmstat

`vmstat` reports system-wide virtual memory and I/O activity.

Run:

```bash
vmstat 1
```

Important fields:

| Field | Description |
|---|---|
| bi | Blocks received from a block device |
| bo | Blocks sent to a block device |
| wa | CPU time spent waiting for I/O |

These fields provide useful context but do not replace detailed per-device I/O monitoring.

# 🗁 Block Device Monitoring

Block devices represent storage devices that expose data in addressable blocks.

Examples include:

* HDDs.
* SSDs.
* NVMe devices.
* RAID devices.
* Device-mapper volumes.
* Virtual disks.

### 🖆 List Block Devices

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Display device sizes:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### 🖆 Inspect Device Information

```bash
sudo fdisk -l
```

Display device statistics:

```bash
cat /proc/diskstats
```

The `/proc/diskstats` interface provides detailed kernel-maintained block-device statistics.

### 🖆 Monitor Device Activity

```bash
watch -n 1 'cat /proc/diskstats'
```

For more readable statistics, prefer:

```bash
iostat -xz 1
```

# 🗁 SMART Disk Health Monitoring

SMART stands for Self-Monitoring, Analysis and Reporting Technology.

It is a monitoring capability supported by many storage devices.

SMART information can help identify potential device failures and abnormal operating conditions.

### 🖆 Install SMART Monitoring Tools

On Debian-based systems:

```bash
sudo apt install smartmontools
```

### 🖆 Identify Storage Devices

```bash
lsblk
```

Example device:

```text
/dev/sda
```

### 🖆 Display SMART Information

```bash
sudo smartctl -a /dev/sda
```

Display overall health information:

```bash
sudo smartctl -H /dev/sda
```

### 🖆 Run SMART Tests

Start a short self-test:

```bash
sudo smartctl -t short /dev/sda
```

Start an extended self-test:

```bash
sudo smartctl -t long /dev/sda
```

Check test results:

```bash
sudo smartctl -l selftest /dev/sda
```

The device may require time to complete an extended test.

### 🖆 Important SMART Attributes

| Attribute | Description |
|---|---|
| Reallocated Sector Count | Sectors replaced because of detected problems |
| Current Pending Sector | Sectors awaiting successful read or reallocation |
| Offline Uncorrectable | Uncorrectable errors detected during offline scanning |
| Power-On Hours | Total operating hours |
| Temperature | Reported device temperature |
| Wear Level | Wear-related information on supported SSDs |
| Media Errors | Reported media-related errors on supported devices |

SMART attributes vary by manufacturer and device type. Their raw values should be interpreted using device-specific documentation.

### 🖆 SMART Limitations

SMART monitoring is useful but cannot guarantee that a drive will not fail.

A device can fail suddenly without producing a clear advance warning.

Always maintain independent backups and monitor storage health alongside actual device behavior.

# 🗁 NVMe Monitoring

NVMe is a storage protocol designed for non-volatile memory devices, commonly connected through PCIe.

NVMe devices provide device-specific health and performance information.

### 🖆 Install NVMe Tools

```bash
sudo apt install nvme-cli
```

### 🖆 List NVMe Devices

```bash
sudo nvme list
```

### 🖆 Inspect NVMe Device Information

```bash
sudo nvme id-ctrl /dev/nvme0
```

### 🖆 Display NVMe Health Information

```bash
sudo nvme smart-log /dev/nvme0
```

Important health information includes:

* Critical warnings.
* Temperature.
* Available spare capacity.
* Percentage used.
* Data units read.
* Data units written.
* Media and data integrity errors.
* Power-on hours.

The exact fields depend on the device and NVMe implementation.

# 🗁 Filesystem Monitoring

Filesystem monitoring tracks filesystem capacity, health, mount status, and metadata usage.

### 🖆 Check Mounted Filesystems

```bash
findmnt
```

Display mounted filesystem types:

```bash
findmnt -t ext4,xfs,btrfs
```

### 🖆 Check Filesystem Usage

```bash
df -hT
```

Check inode utilization:

```bash
df -i
```

### 🖆 Filesystem Errors

Inspect kernel messages:

```bash
dmesg | grep -i -E 'filesystem|ext4|xfs|btrfs|I/O error'
```

Inspect system journal messages:

```bash
journalctl -k | grep -i -E 'filesystem|I/O error'
```

### 🖆 Filesystem Consistency

Different filesystems provide different checking utilities.

Examples:

For ext4, use `e2fsck` on an appropriately unmounted filesystem:

```bash
sudo e2fsck -f /dev/sda1
```

For XFS, inspect a filesystem with:

```bash
sudo xfs_repair -n /dev/sda1
```

The `-n` option performs a no-modify inspection.

Filesystem repair procedures depend on the filesystem type and its state. Do not run repair commands on a mounted filesystem unless the utility explicitly supports that operation.

# 🗁 RAID Monitoring

RAID combines multiple storage devices into a logical storage arrangement.

Monitoring RAID helps detect degraded arrays, failed drives, rebuilding operations, and performance problems.

### 🖆 Software RAID Monitoring

Linux software RAID is commonly managed using `mdadm`.

Install:

```bash
sudo apt install mdadm
```

Inspect RAID status:

```bash
cat /proc/mdstat
```

Display detailed array information:

```bash
sudo mdadm --detail /dev/md0
```

### 🖆 RAID Health Indicators

| Indicator | Meaning |
|---|---|
| Active | Array is operating |
| Degraded | One or more expected devices are unavailable |
| Rebuilding | Array is reconstructing redundancy |
| Resyncing | Array synchronization is in progress |
| Failed | Device or array has failed |

### 🖆 RAID Monitoring Best Practices

* Monitor array state regularly.
* Detect failed devices promptly.
* Track rebuild progress.
* Monitor storage latency during rebuilds.
* Verify redundancy after replacement.
* Maintain independent backups.

RAID improves availability or performance depending on its configuration, but it is not a substitute for backups.

# 🗁 Storage Monitoring with Prometheus

Prometheus can collect storage metrics through Node Exporter.

Node Exporter exposes metrics for filesystems, block devices, and other operating system resources.

### 🖆 Filesystem Metrics

Important metrics include:

| Metric | Description |
|---|---|
| `node_filesystem_size_bytes` | Filesystem capacity |
| `node_filesystem_avail_bytes` | Available filesystem space |
| `node_filesystem_free_bytes` | Free filesystem space |
| `node_filesystem_files` | Total inode count |
| `node_filesystem_files_free` | Available inode count |
| `node_filesystem_readonly` | Read-only filesystem indicator |

### 🖆 Calculate Filesystem Usage

PromQL:

```promql
100 * (
  1 -
  node_filesystem_avail_bytes
  /
  node_filesystem_size_bytes
)
```

Exclude temporary and virtual filesystems where appropriate:

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{
    fstype!~"tmpfs|devtmpfs|overlay"
  }
  /
  node_filesystem_size_bytes{
    fstype!~"tmpfs|devtmpfs|overlay"
  }
)
```

### 🖆 Monitor Disk Read Throughput

```promql
rate(node_disk_read_bytes_total[5m])
```

### 🖆 Monitor Disk Write Throughput

```promql
rate(node_disk_written_bytes_total[5m])
```

### 🖆 Monitor Disk I/O Time

```promql
rate(node_disk_io_time_seconds_total[5m])
```

### 🖆 Monitor Disk Operations

Read operations:

```promql
rate(node_disk_reads_completed_total[5m])
```

Write operations:

```promql
rate(node_disk_writes_completed_total[5m])
```

These metrics can be visualized in Grafana dashboards.

# 🗁 Storage Alerting

Storage alerts notify administrators when capacity or performance conditions become abnormal.

### 🖆 Capacity Alerts

Example conditions:

| Condition | Example Threshold |
|---|---|
| Filesystem usage | Above 80% |
| Critical filesystem usage | Above 95% |
| Inode usage | Above 85% |
| Available space | Below a defined minimum |

Thresholds should reflect filesystem size, growth rate, workload, and operational requirements.

### 🖆 Performance Alerts

Monitor:

* Sustained high I/O latency.
* Unusual IOPS changes.
* Excessive queue depth.
* Unexpected read or write errors.
* High storage utilization.
* Unusual disk throughput.

### 🖆 Hardware Health Alerts

Alert on:

* SMART health warnings.
* Increasing media errors.
* NVMe critical warnings.
* RAID degradation.
* Disk temperature anomalies.
* Device disappearance.

# 🗁 Storage Troubleshooting

### 🖆 Disk Space Exhaustion

Check filesystem usage:

```bash
df -h
```

Identify large directories:

```bash
sudo du -xhd1 /var
```

Find large files:

```bash
sudo find / -xdev -type f -size +1G -ls
```

Possible causes:

* Application logs.
* Large temporary files.
* Database growth.
* Backup files.
* Unused containers or virtual machine images.

### 🖆 Inode Exhaustion

Check inode usage:

```bash
df -i
```

Identify directories with many files:

```bash
find /var -xdev -type f | wc -l
```

Investigate applications generating excessive small files.

### 🖆 High Disk I/O Latency

Run:

```bash
iostat -xz 1
```

Identify processes generating disk I/O:

```bash
sudo iotop
```

Investigate:

* Storage device performance.
* Database activity.
* Backup operations.
* Excessive logging.
* RAID rebuild activity.
* Network storage latency.

### 🖆 Disk I/O Errors

Inspect kernel messages:

```bash
dmesg | grep -i -E 'I/O error|medium error|reset|timeout'
```

Inspect system logs:

```bash
journalctl -k -p warning
```

Possible causes:

* Failing storage devices.
* Loose or damaged connections.
* Controller problems.
* Storage network failures.
* Filesystem corruption.

### 🖆 Filesystem Becomes Read-Only

Inspect mount information:

```bash
findmnt
```

Inspect kernel messages:

```bash
dmesg | tail -100
```

Possible causes:

* Filesystem errors.
* Storage device failures.
* Underlying I/O errors.
* Filesystem protection behavior.

Investigate the underlying problem before attempting filesystem repair or remounting.

# 🗁 Storage Monitoring Best Practices

* Monitor filesystem capacity and inode usage.
* Track storage throughput, IOPS, and latency.
* Monitor physical disk health.
* Use SMART and NVMe health information where supported.
* Monitor RAID arrays and rebuild operations.
* Establish storage performance baselines.
* Configure capacity and hardware health alerts.
* Monitor disk usage growth over time.
* Identify processes generating excessive I/O.
* Monitor virtual disks and shared storage separately where necessary.
* Maintain independent backups.
* Test recovery procedures regularly.

# 🗁 Practical Labs

### 🖆 Lab: Inspect Storage Capacity

Objective: Understand filesystem capacity and utilization.

Run:

```bash
df -hT
```

Inspect mounted devices:

```bash
lsblk -f
```

Inspect directory usage:

```bash
sudo du -h --max-depth=1 /var
```

Tasks:

* Identify mounted filesystems.
* Record filesystem capacities.
* Identify the most heavily utilized filesystem.
* Find large directories.
* Document available space.

### 🖆 Lab: Monitor Disk I/O

Objective: Observe disk performance.

Install monitoring tools:

```bash
sudo apt install sysstat iotop
```

Run:

```bash
iostat -xz 1
```

In another terminal:

```bash
sudo iotop
```

Tasks:

* Observe read operations.
* Observe write operations.
* Record throughput.
* Inspect average I/O latency.
* Identify processes generating disk activity.

### 🖆 Lab: Inspect Inode Usage

Objective: Identify filesystem inode utilization.

Run:

```bash
df -i
```

Count files:

```bash
find /var -xdev -type f | wc -l
```

Tasks:

* Identify the filesystem with the highest inode usage.
* Inspect directories containing many files.
* Explain the relationship between inodes and storage capacity.

### 🖆 Lab: Inspect Disk Health

Objective: Read device health information.

Install SMART utilities:

```bash
sudo apt install smartmontools
```

Identify storage devices:

```bash
lsblk
```

Inspect SMART health:

```bash
sudo smartctl -H /dev/sda
```

Inspect detailed attributes:

```bash
sudo smartctl -a /dev/sda
```

Tasks:

* Identify the storage device.
* Record its reported health status.
* Inspect temperature information.
* Review available error and self-test records.

### 🖆 Lab: Inspect NVMe Health

Objective: Monitor NVMe device health.

Install:

```bash
sudo apt install nvme-cli
```

List devices:

```bash
sudo nvme list
```

Inspect health information:

```bash
sudo nvme smart-log /dev/nvme0
```

Tasks:

* Record NVMe temperature.
* Inspect percentage used.
* Review available spare capacity.
* Check media error counts.
* Document device health information.

### 🖆 Lab: Inspect RAID Status

Objective: Understand Linux software RAID monitoring.

Run:

```bash
cat /proc/mdstat
```

If an mdadm array exists:

```bash
sudo mdadm --detail /dev/md0
```

Tasks:

* Identify RAID level.
* Inspect array state.
* Identify member devices.
* Check for degraded status.
* Record synchronization or rebuild activity.

# 🗁 Summary

Storage monitoring provides visibility into disk capacity, filesystem utilization, I/O performance, device health, and storage reliability.

Important concepts include:

* Disk and filesystem capacity.
* Inode utilization.
* IOPS, throughput, latency, and queue depth.
* Linux storage monitoring tools.
* SMART and NVMe health monitoring.
* Filesystem and RAID monitoring.
* Prometheus storage metrics.
* Storage alerting and troubleshooting.

Effective storage monitoring helps prevent capacity exhaustion, identify performance bottlenecks, detect hardware problems, and maintain reliable data storage.
