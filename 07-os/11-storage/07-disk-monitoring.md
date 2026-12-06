# Disk Monitoring

Disk monitoring is the process of observing storage devices, disk activity, capacity, performance, and health.

It helps system administrators identify storage bottlenecks, detect hardware problems, prevent capacity exhaustion, and maintain reliable system operation.

Disk monitoring is important for workstations, servers, databases, virtual machines, and enterprise storage infrastructure.

# 🗁 Disk Monitoring Fundamentals

### 🖆 What Is Disk Monitoring?

Disk monitoring involves collecting and analyzing information about storage devices and their behavior.

Typical monitoring activities include:

* Measuring disk utilization.
* Tracking read and write throughput.
* Measuring I/O latency.
* Monitoring queue depth.
* Checking available storage capacity.
* Detecting filesystem errors.
* Monitoring disk temperature.
* Checking SMART health information.
* Identifying failing storage devices.

### 🖆 Disk Monitoring Architecture

```mermaid
flowchart TD
    A["Storage Devices"] --> B["Kernel I/O Statistics"]
    A --> C["Hardware Health Information"]
    B --> D["Monitoring Tools"]
    C --> D
    D --> E["Metrics Collection"]
    E --> F["Analysis and Visualization"]
    F --> G["Alerts and Reports"]
    G --> H["Administrative Actions"]
```

### 🖆 Disk Monitoring Categories

| Category | What It Measures |
|---|---|
| Capacity | Used and available storage |
| Throughput | Data transferred per second |
| IOPS | Input/output operations per second |
| Latency | Time required to complete I/O |
| Utilization | Time the device spends processing I/O |
| Queue depth | Outstanding I/O requests |
| Health | Hardware condition and failure indicators |
| Temperature | Storage-device operating temperature |
| Errors | Hardware and filesystem-related failures |

### 🖆 Disk vs Filesystem Monitoring

Disk monitoring and filesystem monitoring are related but different.

| Disk Monitoring | Filesystem Monitoring |
|---|---|
| Focuses on block devices | Focuses on mounted filesystems |
| Measures device throughput | Measures filesystem capacity |
| Tracks I/O latency | Tracks used and available space |
| Monitors device health | Monitors filesystem state |
| Detects storage hardware problems | Detects capacity and filesystem problems |

A disk can have healthy hardware while its filesystem is nearly full.

Likewise, a filesystem may have sufficient free space while the underlying disk is experiencing performance problems.

# 🗁 Disk Identification

### 🖆 List Block Devices

The `lsblk` command displays block devices and their relationships.

```bash
lsblk
```

Display filesystem information:

```bash
lsblk -f
```

Display detailed device information:

```bash
lsblk -o NAME,MODEL,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### 🖆 Display Disk Partitions

Use `fdisk` to inspect partition tables:

```bash
sudo fdisk -l
```

Use `parted`:

```bash
sudo parted -l
```

These commands help identify disks, partitions, sizes, and partition layouts.

### 🖆 Identify Disk Models

Display device model information:

```bash
lsblk -d -o NAME,MODEL,SIZE,ROTA,TRAN
```

The `ROTA` column indicates whether the device is reported as rotational.

Common values:

* `1`: Rotational device.
* `0`: Non-rotational device.

This is useful for distinguishing traditional HDDs from SSDs, although it is not a complete classification of every storage technology.

### 🖆 Inspect Device Information

Display device metadata:

```bash
sudo udevadm info --query=all --name=/dev/sda
```

Inspect kernel device information:

```bash
cat /proc/partitions
```

### 🖆 Persistent Device Identification

Device names such as `/dev/sda` may change depending on device discovery order.

Inspect persistent identifiers:

```bash
ls -l /dev/disk/by-id/
```

Inspect UUID links:

```bash
ls -l /dev/disk/by-uuid/
```

Persistent identifiers are useful for storage configuration and monitoring.

# 🗁 Disk Capacity Monitoring

### 🖆 Display Filesystem Capacity

Use `df` to display filesystem usage.

```bash
df -h
```

The output typically includes:

| Column | Description |
|---|---|
| Filesystem | Mounted filesystem or device |
| Size | Total filesystem capacity |
| Used | Used space |
| Avail | Available space |
| Use% | Percentage of space used |
| Mounted on | Mount point |

Display filesystem types:

```bash
df -Th
```

### 🖆 Monitor a Specific Mount Point

```bash
df -h /var
```

This is useful for monitoring critical locations such as:

* `/`
* `/home`
* `/var`
* `/var/log`
* `/srv`
* Database storage directories.

### 🖆 Measure Directory Usage

Use `du` to measure directory space consumption.

```bash
du -sh /var/log
```

Inspect immediate subdirectories:

```bash
du -h --max-depth=1 /var
```

Find large directories:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

The `-x` option keeps the scan on the same filesystem.

### 🖆 Find Large Files

Find files larger than 1 GB:

```bash
sudo find / -xdev -type f -size +1G -print 2>/dev/null
```

Find files larger than 500 MB:

```bash
sudo find /var -type f -size +500M -print 2>/dev/null
```

This helps identify unexpected storage consumption.

### 🖆 Monitor Inode Usage

Filesystems may run out of inodes even when free storage capacity remains.

Display inode usage:

```bash
df -i
```

Inspect inode consumption by directories:

```bash
sudo find /var -xdev -printf '%h\n' 2>/dev/null | sort | uniq -c | sort -n
```

A filesystem with no free inodes may be unable to create additional files.

# 🗁 Disk I/O Monitoring

### 🖆 What Is Disk I/O?

Disk I/O refers to input and output operations performed by a storage device.

Input operations read data from storage.

Output operations write data to storage.

Disk I/O performance affects:

* Application responsiveness.
* Database queries.
* Virtual machine performance.
* File transfers.
* Operating-system startup.
* Logging operations.

### 🖆 Read and Write Throughput

Throughput measures how much data a device transfers over time.

Common units include:

* Bytes per second.
* Kilobytes per second.
* Megabytes per second.
* Gigabytes per second.

High throughput indicates substantial data transfer but does not necessarily mean the device is operating inefficiently.

### 🖆 IOPS

IOPS means Input/Output Operations Per Second.

It measures the number of read and write operations completed per second.

Different workloads have different IOPS requirements.

Examples:

* Sequential file transfers may require high throughput.
* Random database operations may require high IOPS.
* Virtual machine workloads may generate mixed random I/O.

### 🖆 Disk Latency

Latency is the time required to complete an I/O operation.

High latency can indicate:

* Storage-device limitations.
* Heavy I/O workloads.
* Queue congestion.
* Filesystem overhead.
* Network-storage delays.
* Hardware problems.

Latency should be evaluated against the workload and storage technology.

### 🖆 Queue Depth

Queue depth represents the number of I/O requests waiting or being processed by a storage device.

A high queue depth may indicate heavy demand or insufficient storage performance.

Its interpretation depends on the device, workload, and I/O scheduler.

# 🗁 Linux Disk Monitoring Tools

### 🖆 iostat

`iostat` is part of the `sysstat` package and provides CPU and storage I/O statistics.

Install it on Debian or Ubuntu:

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

Important columns include:

| Metric | Description |
|---|---|
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rkB/s` | Read throughput in kilobytes per second |
| `wkB/s` | Write throughput in kilobytes per second |
| `r_await` | Average read request time |
| `w_await` | Average write request time |
| `aqu-sz` | Average queue length |
| `%util` | Percentage of elapsed time with I/O in progress |

Interpretation requires considering the device type and workload.

A high `%util` value alone does not prove that a modern SSD or NVMe device has reached its performance limit.

### 🖆 iotop

`iotop` displays processes performing disk I/O.

Install it:

```bash
sudo apt install iotop
```

Run it:

```bash
sudo iotop
```

Display accumulated I/O:

```bash
sudo iotop -a
```

Show only processes performing I/O:

```bash
sudo iotop -o
```

This is useful when identifying applications responsible for heavy storage activity.

### 🖆 dstat and Alternatives

`dstat` can display system resource statistics, including disk activity.

Example:

```bash
dstat -d
```

A commonly available alternative is `sar`.

Display historical disk activity:

```bash
sar -d
```

Display current disk statistics every second:

```bash
sar -d 1 5
```

Availability of historical reports depends on `sysstat` collection configuration.

### 🖆 vmstat

`vmstat` provides information about processes, memory, swap, and I/O.

```bash
vmstat 1
```

Important I/O-related columns:

| Column | Description |
|---|---|
| `bi` | Blocks received from block devices |
| `bo` | Blocks sent to block devices |
| `wa` | CPU time spent waiting for I/O |

High I/O wait can indicate storage-related delays, but it should be analyzed alongside device-level metrics.

### 🖆 pidstat

`pidstat` can report per-process I/O activity.

```bash
pidstat -d 1
```

This helps identify processes responsible for high disk read and write rates.

### 🖆 blktrace

`blktrace` provides detailed tracing of block-layer I/O events.

It is useful for advanced storage-performance investigation.

Example:

```bash
sudo blktrace -d /dev/sda
```

Detailed analysis can be performed using the associated `blkparse` utility.

Because block tracing can generate substantial data, it is generally used for targeted diagnostic sessions.

# 🗁 SMART Disk Health Monitoring

### 🖆 What Is SMART?

SMART stands for Self-Monitoring, Analysis and Reporting Technology.

It is a monitoring and reporting system supported by many HDDs and SSDs.

SMART information can help identify potential storage-device problems before complete failure.

SMART is not a guarantee that a device will remain healthy or that every failure will be predicted.

### 🖆 Install smartmontools

On Debian or Ubuntu:

```bash
sudo apt install smartmontools
```

The package provides:

* `smartctl`
* `smartd`

### 🖆 Identify SMART Support

Inspect a device:

```bash
sudo smartctl -i /dev/sda
```

Display supported SMART capabilities and device information.

### 🖆 Display SMART Health

```bash
sudo smartctl -H /dev/sda
```

This displays the device's reported SMART health assessment when supported.

### 🖆 Display SMART Attributes

```bash
sudo smartctl -A /dev/sda
```

Common attributes include:

| Attribute | Meaning |
|---|---|
| Reallocated Sector Count | Sectors remapped because of media problems |
| Current Pending Sector | Sectors waiting for reallocation decisions |
| Offline Uncorrectable | Uncorrectable errors detected during offline testing |
| Power-On Hours | Accumulated operating time |
| Power Cycle Count | Number of power cycles |
| Temperature | Reported device temperature |
| Wear Leveling Count | SSD-specific wear information on supported models |

Attribute names, raw values, and interpretation vary by manufacturer.

### 🖆 Run SMART Short Test

```bash
sudo smartctl -t short /dev/sda
```

The device reports the expected test duration.

Inspect the test results:

```bash
sudo smartctl -l selftest /dev/sda
```

### 🖆 Run SMART Long Test

```bash
sudo smartctl -t long /dev/sda
```

A long test can take considerably longer than a short test.

Inspect its results:

```bash
sudo smartctl -l selftest /dev/sda
```

### 🖆 SMART Monitoring Service

`smartd` can monitor supported storage devices and report certain health changes.

Inspect its service:

```bash
systemctl status smartd
```

Enable the service where available:

```bash
sudo systemctl enable --now smartmontools
```

Service names differ between distributions. Some systems use `smartd.service`.

### 🖆 SMART Limitations

SMART monitoring has several limitations:

* Not every failure produces an early SMART warning.
* Some devices expose limited health information.
* USB storage bridges may restrict SMART access.
* Attribute interpretation can be manufacturer-specific.
* A passing health assessment does not guarantee reliability.

SMART information should be combined with filesystem monitoring, error logs, backups, and operational observations.

# 🗁 Disk Temperature Monitoring

### 🖆 Why Temperature Matters

Storage devices operate within manufacturer-defined temperature ranges.

Excessive temperature may affect reliability and performance.

Temperature monitoring is especially relevant for:

* High-density servers.
* NVMe SSDs.
* Storage arrays.
* Enclosed systems.
* Workstations with limited airflow.

### 🖆 Display SMART Temperature

For supported devices:

```bash
sudo smartctl -A /dev/sda
```

Some drives expose temperature through SMART attributes.

### 🖆 NVMe Temperature

Install the NVMe command-line utility where available:

```bash
sudo apt install nvme-cli
```

Inspect an NVMe device:

```bash
sudo nvme smart-log /dev/nvme0
```

The output may include:

* Composite temperature.
* Available spare capacity.
* Percentage used.
* Data units read.
* Data units written.
* Critical warnings.
* Power-on hours.

### 🖆 Inspect NVMe Devices

```bash
sudo nvme list
```

Display detailed device information:

```bash
sudo nvme id-ctrl /dev/nvme0
```

Actual device names and supported commands depend on the hardware and installed utility version.

# 🗁 Disk Error Monitoring

### 🖆 Kernel Messages

Linux kernel messages often contain information about storage errors.

Display recent kernel messages:

```bash
sudo dmesg | tail -n 100
```

Filter for common storage-related terms:

```bash
sudo dmesg | grep -Ei 'error|fail|I/O|ata|nvme|scsi'
```

### 🖆 System Journal

Inspect kernel logs:

```bash
sudo journalctl -k
```

Show recent kernel errors:

```bash
sudo journalctl -k -p err
```

Inspect messages from the current boot:

```bash
sudo journalctl -b
```

### 🖆 Common Storage Error Messages

| Message | Possible Meaning |
|---|---|
| `I/O error` | Failed storage read or write operation |
| `Buffer I/O error` | Problem accessing a block buffer |
| `UNC error` | Uncorrectable storage read error |
| `resetting link` | Device or controller communication recovery |
| `medium error` | Storage media problem |
| `filesystem error` | Filesystem detected an inconsistency |
| `device offline` | Storage device is unavailable |

These messages require investigation. A single message does not always establish that a disk has permanently failed.

### 🖆 Monitor Device Disconnections

Inspect kernel messages for connection changes:

```bash
sudo dmesg | grep -Ei 'disconnect|attached|removed|reset'
```

Repeated device resets or disconnections may indicate:

* Loose cables.
* Power problems.
* Controller faults.
* Device firmware issues.
* Hardware failure.

# 🗁 Disk Monitoring on Windows

### 🖆 Task Manager

Windows Task Manager provides basic disk activity information.

Open Task Manager and select the Performance section.

It can display:

* Active time.
* Read speed.
* Write speed.
* Disk capacity.
* Disk type on supported systems.

### 🖆 Resource Monitor

Open Resource Monitor:

```powershell
resmon
```

Select the Disk tab to inspect:

* Processes performing disk activity.
* Read and write rates.
* Disk queue length.
* File-level disk activity.

### 🖆 PowerShell Disk Information

List physical disks:

```powershell
Get-Disk
```

Display disk health information:

```powershell
Get-PhysicalDisk
```

Display storage reliability counters where supported:

```powershell
Get-PhysicalDisk | Get-StorageReliabilityCounter
```

### 🖆 Monitor Volume Capacity

```powershell
Get-Volume
```

Display filesystem and capacity information:

```powershell
Get-Volume | Select-Object DriveLetter, FileSystem, Size, SizeRemaining
```

Calculate usage percentage:

```powershell
Get-Volume |
Where-Object { $_.Size -gt 0 } |
Select-Object DriveLetter,
    @{Name="UsedPercent";Expression={
        [math]::Round((1 - ($_.SizeRemaining / $_.Size)) * 100, 2)
    }}
```

### 🖆 Windows Performance Monitor

Windows Performance Monitor provides detailed storage metrics.

Open it:

```powershell
perfmon
```

Useful performance counters include:

* PhysicalDisk\Disk Reads/sec
* PhysicalDisk\Disk Writes/sec
* PhysicalDisk\Disk Read Bytes/sec
* PhysicalDisk\Disk Write Bytes/sec
* PhysicalDisk\Avg. Disk sec/Read
* PhysicalDisk\Avg. Disk sec/Write
* PhysicalDisk\Current Disk Queue Length

These counters support long-term performance analysis and alert configuration.

# 🗁 Disk Monitoring on macOS

### 🖆 Disk Utilization

Use the built-in `iostat` utility:

```bash
iostat -d
```

Refresh every second:

```bash
iostat -d 1
```

### 🖆 Disk Information

Display available disks:

```bash
diskutil list
```

Inspect a specific disk:

```bash
diskutil info disk0
```

### 🖆 Storage Capacity

Display filesystem usage:

```bash
df -h
```

Measure directory usage:

```bash
du -sh ~/Documents
```

### 🖆 Activity Monitor

Activity Monitor provides a graphical interface for inspecting system resource usage.

Select the Disk section to view disk reads, writes, and related activity.

# 🗁 Storage Monitoring Metrics

### 🖆 Capacity Utilization

Capacity utilization measures the percentage of storage currently used.

Formula:

$$
\text{Usage Percentage} =
\frac{\text{Used Capacity}}{\text{Total Capacity}}
\times 100
$$

Example:

A 1 TB filesystem with 750 GB used:

$$
\frac{750}{1000}\times100=75\%
$$

Monitoring capacity helps prevent applications from failing because storage is exhausted.

### 🖆 Throughput

Throughput measures the volume of data transferred over time.

$$
\text{Throughput} =
\frac{\text{Transferred Data}}{\text{Elapsed Time}}
$$

Example:

If a device transfers 500 MB in 5 seconds:

$$
\frac{500}{5}=100\text{ MB/s}
$$

### 🖆 IOPS

IOPS measures the number of completed I/O operations per second.

$$
\text{IOPS} =
\frac{\text{Completed I/O Operations}}{\text{Elapsed Time}}
$$

Example:

If a device completes 12,000 operations in 10 seconds:

$$
\frac{12000}{10}=1200\text{ IOPS}
$$

### 🖆 Average I/O Latency

Average latency can be calculated as:

$$
\text{Average Latency} =
\frac{\text{Total I/O Completion Time}}{\text{Completed Operations}}
$$

The calculation and reporting method depend on the measurement source and whether operations are counted individually or in aggregate.

### 🖆 Disk Utilization

Disk utilization indicates how much time a device spends processing I/O.

For rotational disks, high utilization can be a useful saturation indicator.

For modern SSDs and NVMe devices, utilization should be interpreted together with latency, queue depth, throughput, and workload behavior.

# 🗁 Monitoring and Alerting

### 🖆 Why Disk Alerts Matter

Disk alerts help administrators identify problems before they cause service disruption.

Common alert conditions include:

* Filesystem usage exceeding a defined threshold.
* Inode usage approaching exhaustion.
* Disk latency increasing unexpectedly.
* High I/O wait.
* Repeated I/O errors.
* SMART health warnings.
* Excessive temperature.
* Storage device disconnections.

### 🖆 Example Capacity Alert

A simple shell script can check filesystem usage.

```bash
#!/usr/bin/env bash

THRESHOLD=85

USAGE=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')

if [ "$USAGE" -ge "$THRESHOLD" ]; then
    echo "WARNING: Root filesystem usage is ${USAGE}%"
else
    echo "OK: Root filesystem usage is ${USAGE}%"
fi
```

Save the script:

```bash
nano disk-usage-check.sh
```

Make it executable:

```bash
chmod +x disk-usage-check.sh
```

Run it:

```bash
./disk-usage-check.sh
```

This example checks only the root filesystem. Production monitoring should handle multiple filesystems, missing metrics, command failures, and notification delivery.

### 🖆 Monitoring Frequency

Monitoring frequency should reflect the operational importance of the storage system.

| Monitoring Type | Example Frequency |
|---|---|
| Capacity checks | Every 5–15 minutes |
| I/O performance | Every 10–60 seconds |
| Temperature | Every 1–5 minutes |
| SMART health | Daily or according to policy |
| Filesystem error review | Continuous log collection |
| Capacity trend analysis | Daily or weekly |

These are example intervals, not universal requirements.

### 🖆 Alert Severity

A practical severity model:

| Severity | Example Condition |
|---|---|
| Informational | Normal capacity and performance |
| Warning | Capacity above 80% |
| Critical | Capacity above 95% |
| Warning | Increasing I/O latency |
| Critical | Repeated uncorrectable I/O errors |
| Critical | SMART failure assessment |

Thresholds should be adjusted to storage capacity, workload, growth rate, and recovery requirements.

# 🗁 Disk Monitoring Best Practices

### 🖆 Establish a Baseline

Measure normal disk behavior before defining performance alerts.

Record:

* Average throughput.
* Peak throughput.
* Normal IOPS.
* Typical latency.
* Normal queue depth.
* Capacity growth rate.
* Operating temperature.

A baseline helps distinguish normal workload variation from abnormal behavior.

### 🖆 Monitor Capacity and Inodes

Monitor both filesystem capacity and inode availability.

A filesystem may have free storage blocks but no available inodes.

### 🖆 Monitor Hardware Health

Use SMART information and manufacturer-supported diagnostic utilities.

Track health changes over time instead of relying only on a single health assessment.

### 🖆 Correlate Disk Metrics

Do not analyze one metric in isolation.

For example, high latency combined with high queue depth and sustained utilization may indicate storage saturation.

Correlate disk metrics with:

* CPU utilization.
* Memory pressure.
* Application response time.
* Database activity.
* Network storage performance.

### 🖆 Maintain Storage Backups

Monitoring detects problems but does not replace data protection.

Maintain regular backups and test restoration procedures.

### 🖆 Document Storage Devices

Maintain an inventory containing:

* Device identifier.
* Model and serial number.
* Capacity.
* Interface type.
* Filesystem type.
* Mount point.
* Installation date.
* Health status.
* Backup policy.

### 🖆 Review Historical Trends

Historical measurements help identify:

* Gradual capacity growth.
* Performance degradation.
* Repeated error patterns.
* Increasing temperatures.
* Changes in application workload.

Trend analysis improves storage planning and capacity forecasting.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Storage Devices

1. Run `lsblk`.
2. Identify all physical disks.
3. Identify their partitions.
4. Record filesystem types.
5. Identify mount points.
6. Inspect device models.
7. Record disk capacities.

### 🖆 Exercise: Monitor Disk Capacity

1. Run `df -h`.
2. Identify the filesystem with the highest utilization.
3. Inspect its largest directories using `du`.
4. Find files larger than 500 MB.
5. Inspect inode usage using `df -i`.
6. Prepare a capacity report.

### 🖆 Exercise: Monitor Disk I/O

1. Install `sysstat`.
2. Run `iostat -x 1`.
3. Generate file I/O using a disposable test file.
4. Observe read and write throughput.
5. Record average latency.
6. Observe queue depth.
7. Compare idle and active device behavior.

### 🖆 Exercise: Inspect SMART Health

1. Install `smartmontools`.
2. Identify a supported test device.
3. Inspect its SMART information.
4. Review available attributes.
5. Run a short self-test.
6. Inspect the test log.
7. Record the device's reported health information.

### 🖆 Exercise: Investigate Storage Errors

1. Inspect kernel messages using `dmesg`.
2. Review kernel logs using `journalctl`.
3. Identify storage-related warnings.
4. Inspect the relevant device.
5. Compare kernel messages with SMART information.
6. Document findings and recommended actions.

### 🖆 Exercise: Build a Capacity Alert

1. Create a shell script to inspect filesystem usage.
2. Define a warning threshold.
3. Define a critical threshold.
4. Generate a warning when the threshold is exceeded.
5. Test the script.
6. Extend it to inspect multiple filesystems.
7. Schedule periodic execution using an appropriate system scheduler.

# 🗁 Key Takeaways

* Disk monitoring tracks storage capacity, performance, and hardware health.
* Disk and filesystem monitoring provide different but complementary information.
* `lsblk`, `df`, and `du` help inspect storage devices and capacity.
* `iostat`, `iotop`, `pidstat`, and `vmstat` help analyze disk I/O activity.
* SMART provides device health information and diagnostic capabilities.
* NVMe devices expose additional health and reliability metrics through `nvme-cli`.
* Kernel logs help identify storage errors and device failures.
* Windows and macOS provide native disk monitoring utilities.
* Capacity, IOPS, throughput, latency, and queue depth should be analyzed together.
* Alerting and historical trend analysis help prevent storage-related outages.
* Backups and tested recovery procedures remain essential for storage reliability.
