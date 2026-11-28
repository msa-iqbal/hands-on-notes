# Linux System Monitoring

System monitoring is the process of observing the overall health, resource utilization, performance, and operational status of a Linux system.

Unlike monitoring a single resource such as CPU, memory, disk, or network, system monitoring combines information from multiple subsystems to provide a broader understanding of system behavior.

Linux provides several command-line utilities, virtual filesystems, and monitoring services that help administrators investigate resource consumption, identify bottlenecks, detect failures, and maintain system stability.

This guide covers practical system-wide monitoring techniques and explains how to combine individual monitoring tools into an effective diagnostic workflow.

# 🗁 What Is System Monitoring?

System monitoring involves continuously or periodically collecting information about a computer's operating system and hardware resources.

Important monitoring areas include:

| Area | Description |
|---|---|
| CPU | Processor utilization, load, and scheduling |
| Memory | RAM, cache, swap, and memory pressure |
| Storage | Disk capacity, throughput, latency, and I/O |
| Network | Bandwidth, connections, latency, and packet errors |
| Processes | Running applications and resource consumption |
| Services | Service availability and operational state |
| System logs | Kernel messages, application events, and errors |
| Temperature | CPU, GPU, and other hardware temperatures |
| Uptime | System availability and operating duration |
| Performance | Overall system responsiveness and bottlenecks |

System monitoring helps administrators:

* Detect performance degradation.
* Identify resource-intensive processes.
* Investigate application failures.
* Monitor hardware and operating system health.
* Detect unusual resource consumption.
* Understand system load.
* Establish performance baselines.
* Plan hardware and infrastructure capacity.

# 🗁 Understanding System Load

System load represents the average number of tasks that are runnable or waiting in uninterruptible sleep.

On Linux, load average is reported over three time intervals:

* 1 minute.
* 5 minutes.
* 15 minutes.

Display load information:

```bash
uptime
```

Example:

```text
10:30:15 up 12 days,  4:25,  2 users,  load average: 0.85, 1.20, 1.45
```

Another way to inspect load average:

```bash
cat /proc/loadavg
```

Example:

```text
0.85 1.20 1.45 2/850 12345
```

The values represent:

| Field | Meaning |
|---|---|
| First value | 1-minute load average |
| Second value | 5-minute load average |
| Third value | 15-minute load average |
| `2/850` | Runnable or running tasks / total tasks |
| `12345` | PID of the most recently created process |

Interpretation depends on the number of available CPU cores.

For example:

| CPU Cores | Load Average | General Interpretation |
|---|---:|---|
| 1 | 0.50 | Below one runnable task on average |
| 1 | 1.00 | Approximately one task per CPU |
| 1 | 2.00 | Tasks may be waiting for CPU time |
| 4 | 2.00 | Average load below CPU capacity |
| 4 | 4.00 | Approximately one task per CPU |
| 4 | 8.00 | Significant scheduling demand may exist |

A load average above the number of CPU cores does not automatically indicate a problem. Linux load average also includes tasks in uninterruptible sleep, commonly associated with I/O waits.

Always compare load average with CPU utilization, process states, and storage activity.

Display CPU core information:

```bash
nproc
```

Display detailed processor information:

```bash
lscpu
```

# 🗁 Monitoring Overall System Activity with top

`top` is an interactive utility that displays real-time system and process information.

Start it:

```bash
top
```

The interface typically displays:

* System uptime.
* Number of users.
* Load average.
* Task counts.
* CPU utilization.
* Memory utilization.
* Swap utilization.
* Process information.

Example:

```text
top - 10:30:15 up 12 days, 4:25, 2 users, load average: 0.85, 1.20, 1.45

Tasks: 220 total, 2 running, 218 sleeping, 0 stopped, 0 zombie

%Cpu(s):  5.0 us, 2.0 sy, 0.0 ni, 90.0 id, 3.0 wa, 0.0 hi, 0.0 si, 0.0 st

MiB Mem :  16000 total,  2000 free,  8000 used,  6000 buff/cache

MiB Swap:  4096 total,  4096 free,     0 used
```

Important CPU metrics:

| Metric | Meaning |
|---|---|
| `us` | Time spent running user-space processes |
| `sy` | Time spent executing kernel code |
| `ni` | Time spent on niced user processes |
| `id` | Idle CPU time |
| `wa` | I/O wait time |
| `hi` | Hardware interrupt handling |
| `si` | Software interrupt handling |
| `st` | CPU time stolen by a hypervisor |

Useful keyboard shortcuts:

| Key | Action |
|---|---|
| `P` | Sort by CPU utilization |
| `M` | Sort by memory utilization |
| `T` | Sort by accumulated CPU time |
| `k` | Send a signal to a process |
| `r` | Change process priority |
| `1` | Toggle individual CPU core information |
| `c` | Toggle command display |
| `u` | Filter by user |
| `h` | Display help |
| `q` | Quit |

`top` is useful for quickly identifying processes consuming excessive resources.

# 🗁 Monitoring System Activity with htop

`htop` provides an interactive and more readable alternative to `top`.

Install it on Ubuntu or Debian:

```bash
sudo apt install htop
```

Start it:

```bash
htop
```

It displays:

* Individual CPU core utilization.
* Memory and swap usage.
* Process hierarchy.
* Process resource consumption.
* Running tasks.
* Load average.
* Uptime.

Useful keyboard shortcuts:

| Key | Action |
|---|---|
| `F1` | Help |
| `F2` | Setup |
| `F3` | Search |
| `F4` | Filter |
| `F5` | Tree view |
| `F6` | Sort |
| `F9` | Send signal |
| `F10` | Quit |

`htop` is especially useful for interactive troubleshooting on desktop and server systems.

# 🗁 Monitoring System Activity with atop

`atop` provides detailed system and process monitoring.

Install it:

```bash
sudo apt install atop
```

Start interactive monitoring:

```bash
sudo atop
```

It provides information about:

* CPU utilization.
* Memory consumption.
* Disk activity.
* Network activity.
* Process resource usage.
* Process scheduling.
* Resource pressure.

Depending on distribution configuration, `atop` can also collect historical system activity.

Historical monitoring is useful when a problem occurs periodically and cannot be observed during a live troubleshooting session.

# 🗁 Monitoring System Statistics with vmstat

`vmstat` displays system-wide statistics related to processes, memory, swap, I/O, and CPU utilization.

Run:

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

Important sections:

| Section | Description |
|---|---|
| `procs` | Runnable and blocked processes |
| `memory` | Memory usage statistics |
| `swap` | Swap activity |
| `io` | Block device input and output |
| `system` | Interrupts and context switches |
| `cpu` | CPU utilization |

Important metrics:

* `r`: Runnable processes.
* `b`: Blocked processes.
* `si`: Memory swapped in.
* `so`: Memory swapped out.
* `bi`: Blocks received from devices.
* `bo`: Blocks sent to devices.
* `in`: Interrupts per second.
* `cs`: Context switches per second.
* `wa`: CPU time waiting for I/O.

Use `vmstat` to understand whether a system is experiencing CPU scheduling pressure, memory pressure, or storage-related delays.

# 🗁 Monitoring System Activity with sar

`sar` is part of the `sysstat` package and provides historical and real-time system statistics.

Install it:

```bash
sudo apt install sysstat
```

Monitor CPU utilization:

```bash
sar -u 1
```

Monitor memory utilization:

```bash
sar -r 1
```

Monitor swap activity:

```bash
sar -S 1
```

Monitor disk activity:

```bash
sar -d 1
```

Monitor network activity:

```bash
sar -n DEV 1
```

Monitor system load:

```bash
sar -q 1
```

Collect five reports at one-second intervals:

```bash
sar -u 1 5
```

Historical reports can be inspected when system activity collection is enabled.

For example:

```bash
sar -u -f /var/log/sysstat/sa27
```

The actual filename and location depend on the distribution's sysstat configuration.

`sar` is useful when you need to compare system behavior across different periods rather than relying only on live monitoring.

# 🗁 Monitoring System Resource Usage with glances

`glances` is a system monitoring utility that provides a consolidated view of multiple resources.

Install it:

```bash
sudo apt install glances
```

Start monitoring:

```bash
glances
```

It can display:

* CPU utilization.
* Memory utilization.
* Swap usage.
* Network traffic.
* Disk I/O.
* Filesystem usage.
* Process activity.
* Sensor information when supported.
* System load and uptime.

Run in a non-interactive mode:

```bash
glances --stdout cpu,mem,load
```

The exact available output modules depend on the installed version.

`glances` is useful when you want to inspect several system resources from one interface.

# 🗁 Monitoring System Uptime

Uptime represents how long a system has been running since its most recent boot.

Display uptime:

```bash
uptime
```

Display uptime in a shorter format:

```bash
uptime -p
```

Display the last boot time:

```bash
uptime -s
```

Inspect boot time information:

```bash
who -b
```

Display recent login and reboot history:

```bash
last
```

Display reboot records:

```bash
last reboot
```

Uptime is useful for understanding system availability, unexpected restarts, and maintenance history.

# 🗁 Monitoring System Information with hostnamectl

`hostnamectl` displays and manages system identity information on systems using systemd.

Display system information:

```bash
hostnamectl
```

Example:

```text
Static hostname: linux-server
Operating System: Ubuntu 24.04 LTS
Kernel: Linux 6.x
Architecture: x86-64
```

It can provide information about:

* Hostname.
* Operating system.
* Kernel version.
* Hardware architecture.
* Virtualization environment.

Display kernel information:

```bash
uname -a
```

Display only the kernel release:

```bash
uname -r
```

Display the operating system release:

```bash
cat /etc/os-release
```

These commands help identify the software environment when investigating system compatibility or performance issues.

# 🗁 Monitoring Hardware Sensors

Linux can expose hardware temperature, voltage, fan speed, and other sensor readings.

Install `lm-sensors`:

```bash
sudo apt install lm-sensors
```

Detect supported sensors:

```bash
sudo sensors-detect
```

Display sensor information:

```bash
sensors
```

Refresh sensor information:

```bash
watch -n 2 sensors
```

Typical information includes:

| Metric | Description |
|---|---|
| CPU temperature | Processor temperature |
| Core temperature | Individual CPU core temperatures |
| Fan speed | Fan rotation speed |
| Voltage | Supported voltage readings |
| Thermal limits | Hardware-defined temperature thresholds |

Not every system exposes every sensor. Sensor detection and availability depend on hardware, firmware, kernel drivers, and permissions.

For NVIDIA GPUs, use:

```bash
nvidia-smi
```

This can display supported GPU information, including:

* GPU utilization.
* Memory usage.
* Temperature.
* Power consumption.
* Running GPU processes.

# 🗁 Monitoring System Logs with journalctl

System logs provide information about kernel events, services, applications, and system failures.

Display the system journal:

```bash
sudo journalctl
```

Display logs from the current boot:

```bash
sudo journalctl -b
```

Display recent log entries:

```bash
sudo journalctl -n 100
```

Follow logs in real time:

```bash
sudo journalctl -f
```

Display warning and error messages:

```bash
sudo journalctl -p warning
```

Display errors from the current boot:

```bash
sudo journalctl -p err -b
```

Display logs for a specific service:

```bash
sudo journalctl -u ssh
```

Display logs from the previous boot:

```bash
sudo journalctl -b -1
```

Logs are important because resource metrics show what is happening, while logs often help explain why it is happening.

# 🗁 Monitoring Services with systemctl

System monitoring also includes checking whether critical services are running.

List active services:

```bash
systemctl list-units --type=service --state=running
```

Display failed services:

```bash
systemctl --failed
```

Inspect a service:

```bash
systemctl status ssh
```

Check whether a service is enabled:

```bash
systemctl is-enabled ssh
```

Check whether a service is active:

```bash
systemctl is-active ssh
```

Display service dependencies:

```bash
systemctl list-dependencies ssh
```

A service can be active but still fail to perform its intended function. Combine service status with application logs, network checks, and application-specific health checks.

# 🗁 Monitoring Resource Pressure with PSI

Pressure Stall Information (PSI) measures how much time tasks are delayed because of resource contention.

Linux exposes PSI information through:

```bash
cat /proc/pressure/cpu
```

Inspect memory pressure:

```bash
cat /proc/pressure/memory
```

Inspect I/O pressure:

```bash
cat /proc/pressure/io
```

Example:

```text
some avg10=0.20 avg60=0.15 avg300=0.10 total=123456
full avg10=0.00 avg60=0.00 avg300=0.00 total=1234
```

Important fields:

| Field | Description |
|---|---|
| `some` | At least some tasks were stalled |
| `full` | All non-idle tasks in the monitored group were stalled |
| `avg10` | Average pressure over 10 seconds |
| `avg60` | Average pressure over 60 seconds |
| `avg300` | Average pressure over 300 seconds |
| `total` | Cumulative stall time in microseconds |

PSI helps identify resource contention that may not be obvious from simple utilization percentages.

For example, a system can show moderate CPU utilization while applications still experience scheduling delays or resource pressure.

Availability and behavior depend on kernel support and configuration.

# 🗁 Monitoring System Activity with /proc

The `/proc` filesystem exposes kernel and process information through virtual files.

Useful files include:

| File | Information |
|---|---|
| `/proc/cpuinfo` | CPU information |
| `/proc/meminfo` | Memory statistics |
| `/proc/loadavg` | Load averages |
| `/proc/uptime` | System uptime |
| `/proc/stat` | CPU and system-wide statistics |
| `/proc/diskstats` | Block device statistics |
| `/proc/net/dev` | Network interface statistics |
| `/proc/interrupts` | Hardware interrupt counts |
| `/proc/softirqs` | Software interrupt statistics |
| `/proc/pressure/` | Resource pressure information |

Inspect CPU information:

```bash
cat /proc/cpuinfo
```

Inspect memory information:

```bash
cat /proc/meminfo
```

Inspect system statistics:

```bash
cat /proc/stat
```

Inspect interrupt activity:

```bash
cat /proc/interrupts
```

These interfaces are useful for system diagnostics, custom monitoring scripts, and understanding Linux kernel behavior.

# 🗁 Monitoring System Activity with dstat and its Alternatives

`dstat` historically provided a combined view of CPU, disk, network, memory, and other system statistics.

On older systems where it is available:

```bash
dstat
```

A combined resource view may be requested with:

```bash
dstat -cdngy
```

However, `dstat` is no longer maintained as an actively developed upstream project, and package availability varies.

For modern Linux systems, prefer actively maintained tools such as:

* `sysstat` utilities.
* `htop`.
* `atop`.
* `glances`.
* `vmstat`.

# 🗁 Monitoring System Activity with watch

The `watch` command repeatedly runs another command at a specified interval.

Monitor uptime:

```bash
watch -n 2 uptime
```

Monitor memory:

```bash
watch -n 2 free -h
```

Monitor filesystem usage:

```bash
watch -n 5 df -h
```

Monitor failed services:

```bash
watch -n 5 'systemctl --failed'
```

Monitor system load:

```bash
watch -n 2 'cat /proc/loadavg'
```

Press `Ctrl + C` to stop monitoring.

# 🗁 Understanding System Performance Metrics

System performance must be evaluated by considering multiple resource metrics together.

| Metric | What it indicates |
|---|---|
| CPU utilization | How much processor time is being used |
| Load average | Runnable and uninterruptible task demand |
| Memory utilization | RAM consumption |
| Swap activity | Movement of memory pages between RAM and swap |
| Disk throughput | Data transferred to and from storage |
| Disk latency | Time required for storage operations |
| Network throughput | Data transferred through network interfaces |
| Packet loss | Network packets not successfully delivered |
| Context switches | Switching between scheduled tasks |
| Interrupts | Events requiring processor attention |
| PSI | Time tasks spend stalled by resource contention |
| Uptime | Duration since the last boot |

A system performance issue may involve multiple resources.

For example:

* High CPU utilization may result from a compute-intensive application.
* High memory pressure may trigger reclaim and swapping.
* High disk latency may delay database operations.
* Network packet loss may cause slow application responses.
* Excessive context switching may reduce useful CPU work.
* Resource pressure may affect application responsiveness even when utilization appears moderate.

The objective is to identify the actual bottleneck rather than assuming that the highest utilization metric is always the cause.

# 🗁 Establishing a System Performance Baseline

A performance baseline represents normal system behavior under expected workloads.

Collect measurements during normal operation and compare them with measurements taken during performance problems.

Useful baseline metrics include:

* Average CPU utilization.
* CPU load averages.
* Available memory.
* Swap activity.
* Disk throughput and latency.
* Network traffic.
* Process counts.
* Service availability.
* System temperature.
* PSI pressure values.

For example, record a basic system snapshot:

```bash
date
uptime
free -h
df -h
iostat -xz 1 3
sar -n DEV 1 3
```

Save command output to a file:

```bash
{
    date
    uptime
    free -h
    df -h
    vmstat 1 3
} > system-baseline.txt
```

Repeat the process during normal and abnormal workloads.

Comparing these measurements helps identify deviations from expected behavior.

# 🗁 Common System Monitoring Problems

**High System Load**

Inspect:

```bash
uptime
```

Identify CPU-intensive processes:

```bash
top
```

Inspect CPU statistics:

```bash
mpstat -P ALL 1
```

Inspect blocked processes:

```bash
vmstat 1
```

Investigate CPU saturation, I/O waits, and blocked tasks before deciding what to optimize.

**High Memory Pressure**

Inspect:

```bash
free -h
```

Inspect memory pressure:

```bash
cat /proc/pressure/memory
```

Identify memory-intensive processes:

```bash
ps aux --sort=-%mem | head -15
```

Inspect swap activity:

```bash
vmstat 1
```

Investigate memory leaks, application memory requirements, caches, and excessive process counts.

**Unexpected System Restart**

Inspect previous boot information:

```bash
last reboot
```

Inspect the previous boot's logs:

```bash
sudo journalctl -b -1
```

Inspect critical messages:

```bash
sudo journalctl -b -1 -p warning
```

Investigate kernel failures, power interruptions, hardware problems, and system maintenance events.

**Service Failure**

Display failed services:

```bash
systemctl --failed
```

Inspect the affected service:

```bash
systemctl status SERVICE_NAME
```

Inspect its logs:

```bash
sudo journalctl -u SERVICE_NAME -b
```

Identify the failure reason before restarting the service.

**High System Temperature**

Inspect available sensors:

```bash
sensors
```

Monitor CPU utilization:

```bash
top
```

Inspect GPU utilization where supported:

```bash
nvidia-smi
```

Investigate cooling, airflow, fan operation, CPU load, and hardware-specific thermal limits.

**Poor Overall Performance**

Collect system statistics:

```bash
uptime
free -h
vmstat 1
iostat -xz 1
```

Inspect active processes:

```bash
top
```

Inspect resource pressure:

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

Correlate the results to identify whether CPU scheduling, memory, storage, or another subsystem is responsible.

# 🗁 Practical System Monitoring Workflow

Use the following workflow when investigating an overall system performance problem.

**Step 1: Inspect System Uptime and Load**

```bash
uptime
```

**Step 2: Inspect CPU and Process Activity**

```bash
top
```

**Step 3: Inspect Memory and Swap**

```bash
free -h
swapon --show
```

**Step 4: Inspect Storage Capacity**

```bash
df -hT
```

**Step 5: Inspect Disk I/O**

```bash
iostat -xz 1
```

**Step 6: Inspect Network Activity**

```bash
sar -n DEV 1
```

**Step 7: Inspect Running Services**

```bash
systemctl --failed
```

**Step 8: Inspect System Logs**

```bash
sudo journalctl -p warning -b
```

**Step 9: Inspect Hardware Sensors**

```bash
sensors
```

**Step 10: Inspect Resource Pressure**

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

This workflow provides a structured overview of system health and helps narrow down the source of performance problems.

# 🗁 Example: Investigating a Slow Linux Server

Assume users report that a Linux server responds slowly.

Start with:

```bash
uptime
```

Example:

```text
load average: 8.50, 7.80, 6.90
```

The server has four CPU cores, so the load warrants further investigation.

Inspect running processes:

```bash
top
```

Suppose CPU utilization is moderate, but the system shows significant I/O wait.

Inspect storage activity:

```bash
iostat -xz 1
```

Suppose one device shows increased latency and a growing I/O queue.

Identify processes generating disk activity:

```bash
sudo iotop -o
```

Suppose a database process is performing substantial disk writes.

Inspect database-related logs:

```bash
sudo journalctl -u postgresql -n 100
```

Check resource pressure:

```bash
cat /proc/pressure/io
```

The investigation now points toward storage contention rather than simply CPU saturation.

The next steps would involve examining database workload, query behavior, storage performance, and application configuration.

This example demonstrates why system monitoring should combine several measurements instead of relying on one metric.

# 🗁 Practical Exercises

**Exercise 1: Inspect System Uptime**

Run:

```bash
uptime
uptime -p
uptime -s
```

Record the system uptime and load averages.

**Exercise 2: Inspect Overall Resource Usage**

Install and run:

```bash
sudo apt install htop
htop
```

Identify CPU utilization, memory usage, swap usage, and the most resource-intensive processes.

**Exercise 3: Monitor System Statistics**

Run:

```bash
vmstat 1 5
```

Observe process activity, memory, swap, I/O, interrupts, context switches, and CPU utilization.

**Exercise 4: Inspect Historical CPU Activity**

Install and configure sysstat:

```bash
sudo apt install sysstat
sar -u 1 5
```

Observe CPU utilization over several intervals.

**Exercise 5: Inspect Hardware Sensors**

Install and run:

```bash
sudo apt install lm-sensors
sensors
```

Identify available temperature and fan readings.

**Exercise 6: Inspect System Logs**

Run:

```bash
sudo journalctl -p warning -b
```

Identify warnings and errors from the current boot.

**Exercise 7: Inspect Failed Services**

Run:

```bash
systemctl --failed
```

Identify any failed services and inspect their status.

**Exercise 8: Inspect Resource Pressure**

Run:

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

Compare CPU, memory, and I/O pressure.

**Exercise 9: Create a System Baseline**

Run:

```bash
{
    date
    uptime
    free -h
    df -h
    vmstat 1 3
} > system-baseline.txt
```

Inspect the generated file and explain which metrics could help diagnose a future performance problem.

# 🗁 Knowledge Check

1. What does Linux load average represent?
2. Why must load average be interpreted relative to CPU core count?
3. Which command provides an interactive overview of system resources?
4. What is the purpose of `vmstat`?
5. Which package provides `sar`?
6. How can you inspect historical system activity?
7. What is the purpose of `atop`?
8. Which command displays hardware sensor information?
9. How can you inspect failed systemd services?
10. What is Pressure Stall Information?
11. Which files under `/proc` provide CPU and memory statistics?
12. Why is a performance baseline useful?
13. Why should CPU, memory, disk, and network metrics be analyzed together?
14. What is the difference between system utilization and resource pressure?

# 🗁 Key Takeaways

* System monitoring provides an overall view of Linux operating system health.
* `uptime` displays system uptime and load averages.
* `top` and `htop` provide interactive resource monitoring.
* `atop` supports detailed system and process monitoring.
* `vmstat` displays process, memory, swap, I/O, and CPU statistics.
* `sar` provides real-time and historical performance data.
* `glances` consolidates multiple system metrics into one interface.
* `sensors` displays supported hardware sensor readings.
* `journalctl` helps investigate system and service events.
* `systemctl` helps identify failed and inactive services.
* PSI helps measure delays caused by resource contention.
* `/proc` exposes kernel and system statistics.
* Performance baselines help identify unusual system behavior.
* Effective troubleshooting requires correlating multiple resource metrics.

# 🗁 Further Reading

* Linux `top` manual: <https://man7.org/linux/man-pages/man1/top.1.html>
* Linux `uptime` manual: <https://man7.org/linux/man-pages/man1/uptime.1.html>
* Linux `vmstat` manual: <https://man7.org/linux/man-pages/man8/vmstat.8.html>
* Linux `sar` manual: <https://man7.org/linux/man-pages/man1/sar.1.html>
* htop project: <https://htop.dev/>
* atop project: <https://www.atoptool.nl/>
* Glances documentation: <https://glances.readthedocs.io/>
* Linux kernel PSI documentation: <https://docs.kernel.org/accounting/psi.html>
* Linux kernel `/proc` documentation: <https://docs.kernel.org/filesystems/proc.html>
* systemd documentation: <https://www.freedesktop.org/software/systemd/man/>
