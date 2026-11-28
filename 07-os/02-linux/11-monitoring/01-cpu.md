# CPU Monitoring in Linux

CPU monitoring is the process of observing processor utilization, execution activity, load, frequency, temperature, and performance characteristics.

A Linux system may have multiple CPU cores, logical processors, and hardware threads. Monitoring these resources helps identify performance bottlenecks, overloaded processes, thermal throttling, and inefficient workloads.

This guide covers practical CPU monitoring techniques using built-in Linux tools and command-line utilities.

# 🗁 Understanding CPU Utilization

CPU utilization represents the amount of time the processor spends executing tasks rather than remaining idle.

Linux reports CPU time across several categories:

| CPU State | Description |
|---|---|
| `user` | Time spent executing user-space processes |
| `nice` | Time spent executing processes with adjusted priority |
| `system` | Time spent executing kernel code |
| `idle` | Time spent doing nothing |
| `iowait` | Time spent waiting for I/O operations |
| `irq` | Time spent handling hardware interrupts |
| `softirq` | Time spent handling software interrupts |
| `steal` | Time taken by another virtual machine on the same hypervisor |
| `guest` | Time spent executing virtual CPU workloads |

The total CPU utilization is approximately:

```text
CPU Utilization = 100% - Idle Percentage
```

For example:

```text
user      35%
system    10%
idle      55%
```

Total CPU utilization:

```text
100% - 55% = 45%
```

High CPU utilization does not always indicate a problem. A CPU-intensive task may legitimately use all available processing capacity.

# 🗁 Identify CPU Information

Linux exposes processor information through `/proc` and system utilities.

### 🖆 View CPU Architecture

```bash
lscpu
```

This command displays:

* CPU architecture
* CPU model
* CPU vendor
* Number of sockets
* Number of cores
* Number of logical CPUs
* CPU frequency information
* CPU virtualization capabilities
* Cache information

Example:

```text
Architecture:            x86_64
CPU(s):                  8
Thread(s) per core:      2
Core(s) per socket:      4
Socket(s):               1
Vendor ID:               GenuineIntel
Virtualization:          VT-x
```

### 🖆 View Processor Details

```bash
cat /proc/cpuinfo
```

Display selected information:

```bash
grep -E 'model name|processor|cpu MHz' /proc/cpuinfo
```

Count logical processors:

```bash
nproc
```

Display all processors available to the current process:

```bash
nproc --all
```

Check the processor model:

```bash
grep -m1 'model name' /proc/cpuinfo
```

### 🖆 Understand Physical and Logical CPUs

A physical CPU is an installed processor package.

A CPU core is an independent processing unit within a processor.

A logical CPU is a hardware execution context exposed to the operating system. Technologies such as Intel Hyper-Threading and AMD SMT allow one physical core to expose multiple logical CPUs.

For example:

```text
Physical CPUs:       1
Physical Cores:      4
Threads per Core:    2
Logical CPUs:        8
```

Linux schedules tasks across logical CPUs.

# 🗁 Monitor CPU Usage with top

`top` is an interactive command-line utility for monitoring system processes and CPU activity.

Start it:

```bash
top
```

Example CPU summary:

```text
%Cpu(s):  25.0 us, 10.0 sy,  0.0 ni,
          60.0 id,  3.0 wa,  0.0 hi,
           2.0 si,  0.0 st
```

Interpretation:

| Field | Meaning |
|---|---|
| `us` | User-space CPU usage |
| `sy` | Kernel CPU usage |
| `ni` | Nice process CPU usage |
| `id` | Idle CPU time |
| `wa` | I/O wait |
| `hi` | Hardware interrupt time |
| `si` | Software interrupt time |
| `st` | Virtualization steal time |

### 🖆 Useful top Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `P` | Sort by CPU utilization |
| `M` | Sort by memory utilization |
| `T` | Sort by accumulated CPU time |
| `1` | Show individual CPU utilization |
| `H` | Toggle thread display |
| `k` | Send a signal to a process |
| `r` | Change process priority |
| `u` | Filter by user |
| `c` | Toggle command-line display |
| `q` | Quit |

### 🖆 Monitor Individual CPU Cores

While `top` is running, press:

```text
1
```

This displays CPU utilization separately for each logical processor.

For example:

```text
%Cpu0:  80.0 us, 20.0 id
%Cpu1:  25.0 us, 75.0 id
%Cpu2:  10.0 us, 90.0 id
%Cpu3:  15.0 us, 85.0 id
```

This helps identify workloads that heavily utilize one processor while others remain mostly idle.

### 🖆 Run top with a Specific Refresh Interval

```bash
top -d 2
```

Refresh the display every two seconds.

Display a specific number of iterations:

```bash
top -b -n 5
```

The `-b` option runs `top` in batch mode, making it useful for scripts and log collection.

# 🗁 Monitor CPU Usage with htop

`htop` is an interactive process viewer with a more convenient interface than traditional `top`.

Install it on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install htop
```

Start monitoring:

```bash
htop
```

Features include:

* Per-core CPU usage bars
* Memory and swap usage
* Process tree visualization
* Process filtering and searching
* Process sorting
* Interactive process management
* Thread visibility
* Process termination

Useful keyboard shortcuts:

| Shortcut | Action |
|---|---|
| `F1` | Help |
| `F2` | Setup |
| `F3` | Search |
| `F4` | Filter |
| `F5` | Tree view |
| `F6` | Sort |
| `F9` | Kill process |
| `F10` | Quit |

`htop` is particularly useful when investigating which processes consume the most CPU resources.

# 🗁 Monitor CPU Usage with mpstat

`mpstat` is part of the `sysstat` package. It reports CPU utilization statistics, including individual processor information.

Install it:

```bash
sudo apt install sysstat
```

Display CPU statistics:

```bash
mpstat
```

Display statistics for all CPUs:

```bash
mpstat -P ALL
```

Collect CPU statistics every two seconds:

```bash
mpstat 2
```

Collect five reports at two-second intervals:

```bash
mpstat 2 5
```

Example:

```text
CPU    %usr   %sys   %iowait   %idle
all    20.00  10.00     5.00   65.00
0      30.00  10.00     0.00   60.00
1      10.00  10.00    10.00   70.00
```

Important columns:

* `%usr`: User-space CPU utilization.
* `%sys`: Kernel CPU utilization.
* `%iowait`: CPU time spent waiting for I/O.
* `%idle`: Idle CPU time.
* `%steal`: CPU time lost to other virtual machines.

`mpstat` is useful for identifying CPU imbalance and collecting periodic performance statistics.

# 🗁 Monitor CPU Load Average

Load average represents the average number of tasks that are either running or waiting for CPU time, along with tasks in certain uninterruptible sleep states.

It is commonly displayed over three periods:

* 1 minute
* 5 minutes
* 15 minutes

### 🖆 View Load Average

```bash
uptime
```

Example:

```text
10:30:00 up 5 days, 2 users,
load average: 1.20, 2.10, 3.50
```

Another method:

```bash
cat /proc/loadavg
```

### 🖆 Understand Load Average

Load average must be interpreted relative to the number of logical CPUs.

For a machine with four logical CPUs:

| Load Average | General Interpretation |
|---|---|
| 1.0 | Approximately one task in the load queue |
| 2.0 | Approximately half of the available CPU capacity represented by runnable load |
| 4.0 | Load roughly equal to four logical CPUs |
| 8.0 | Load exceeds the available CPU capacity |

These are approximate interpretations, not direct CPU utilization percentages. Load average also includes tasks waiting in uninterruptible states, commonly associated with I/O.

### 🖆 Compare Load Average with CPU Count

```bash
nproc
uptime
```

Example:

```text
Logical CPUs: 4
Load average: 6.00, 5.00, 4.00
```

A load average consistently above the logical CPU count may indicate CPU contention, I/O bottlenecks, or both.

# 🗁 Monitor CPU Frequency

CPU frequency indicates how fast a processor operates.

Modern processors dynamically adjust frequency according to workload, power policy, temperature, and hardware constraints.

### 🖆 View CPU Frequency

```bash
lscpu | grep -i mhz
```

Check available frequency information:

```bash
cat /proc/cpuinfo | grep 'cpu MHz'
```

On systems exposing CPU frequency information through sysfs:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

The value is usually expressed in kilohertz.

Convert it to megahertz by dividing by 1000.

### 🖆 Inspect CPU Frequency Limits

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_min_freq
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq
```

These values describe configured frequency limits when the relevant interface is available.

### 🖆 Inspect CPU Frequency Policy

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

Common governor names include:

| Governor | Description |
|---|---|
| `performance` | Favors higher CPU frequencies |
| `powersave` | Favors lower-power operation |
| `schedutil` | Uses scheduler utilization information to adjust frequency |
| `ondemand` | Dynamically adjusts frequency according to workload on systems supporting it |
| `conservative` | Adjusts frequency more gradually |

Available governors depend on the processor, kernel, and active CPU frequency driver.

# 🗁 Monitor CPU Temperature

CPU temperature monitoring helps detect thermal issues and cooling problems.

Install `lm-sensors`:

```bash
sudo apt install lm-sensors
```

Detect available sensors:

```bash
sudo sensors-detect
```

Display temperature readings:

```bash
sensors
```

Example:

```text
Package id 0:  +48.0°C
Core 0:        +45.0°C
Core 1:        +46.0°C
Core 2:        +47.0°C
Core 3:        +44.0°C
```

Available readings depend on hardware sensor support and kernel drivers.

### 🖆 Monitor Temperature Continuously

```bash
watch -n 2 sensors
```

This refreshes the sensor output every two seconds.

### 🖆 Identify Thermal Throttling

Thermal throttling occurs when a processor reduces its operating frequency or performance to remain within thermal limits.

Possible symptoms include:

* Unexpected performance degradation.
* CPU frequency dropping under sustained load.
* High processor temperature.
* Cooling fan operating continuously at high speed.

On supported Intel systems, thermal information may be available through:

```bash
grep . /sys/devices/system/cpu/cpu*/thermal_throttle/*
```

The exact files and availability depend on the processor and kernel.

# 🗁 Monitor CPU Statistics Through /proc/stat

Linux exposes cumulative CPU statistics through:

```bash
cat /proc/stat
```

Example:

```text
cpu  123456 100 45678 987654 1200 300 400 0 0 0
cpu0 30000 20 11000 240000 300 70 100 0 0 0
cpu1 31000 25 12000 245000 300 80 100 0 0 0
```

The first `cpu` line represents aggregate CPU statistics. Subsequent lines represent individual logical CPUs.

The values are cumulative time counters measured in kernel clock ticks.

### 🖆 Calculate CPU Utilization

CPU utilization can be calculated by taking two snapshots of `/proc/stat` and comparing the differences.

For a simplified calculation:

```text
Total CPU Time = user + nice + system + idle
```

Then:

```text
CPU Utilization =
((Total Delta - Idle Delta) / Total Delta) × 100
```

For more complete accounting, include the remaining CPU counters and treat `iowait` according to the monitoring metric being used.

Example using shell commands:

```bash
grep '^cpu ' /proc/stat
sleep 1
grep '^cpu ' /proc/stat
```

The difference between the two snapshots indicates CPU activity during that interval.

Monitoring tools such as `top`, `mpstat`, and `vmstat` perform this type of accounting automatically.

# 🗁 Monitor CPU Activity with vmstat

`vmstat` reports information about processes, memory, swap, I/O, system activity, and CPU utilization.

Run:

```bash
vmstat
```

Collect reports every two seconds:

```bash
vmstat 2
```

Collect five reports:

```bash
vmstat 2 5
```

Example:

```text
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2  0      0 500000  20000 900000    0    0    10    20  200  400 20 10 65  5  0
```

Important CPU columns:

| Column | Meaning |
|---|---|
| `us` | User CPU time |
| `sy` | System CPU time |
| `id` | Idle CPU time |
| `wa` | I/O wait time |
| `st` | Steal time |

Important process columns:

* `r`: Runnable processes.
* `b`: Processes blocked while waiting for resources.

`vmstat` provides a useful overview when investigating whether a performance issue is related to CPU, memory, or I/O.

# 🗁 Identify CPU-Intensive Processes

A process consuming a large percentage of CPU resources may be responsible for system slowdown.

### 🖆 Find CPU-Intensive Processes

```bash
ps aux --sort=-%cpu | head
```

Display selected process information:

```bash
ps -eo pid,ppid,comm,%cpu,%mem --sort=-%cpu | head
```

Example:

```text
PID    PPID   COMMAND       %CPU   %MEM
1520   1100   node          85.0    4.2
2040   1100   chrome        35.0    8.1
3200   1100   python        20.0    2.5
```

### 🖆 Monitor a Specific Process

```bash
top -p 1520
```

Replace `1520` with the actual process ID.

### 🖆 Monitor Threads

```bash
top -H -p 1520
```

This displays individual threads belonging to the selected process.

Thread-level monitoring is useful when a multithreaded application has one overloaded thread while other threads remain mostly idle.

### 🖆 Inspect Process Details

```bash
ps -p 1520 -o pid,ppid,stat,ni,pri,psr,pcpu,comm
```

This displays:

* Process ID
* Parent process ID
* Process state
* Nice value
* Priority
* CPU currently assigned to the process
* CPU utilization
* Command name

# 🗁 Monitor CPU Context Switches and Interrupts

The operating system frequently switches between processes and handles hardware and software interrupts.

These operations consume CPU time.

### 🖆 View Context Switches

```bash
grep ctxt /proc/stat
```

### 🖆 View Interrupt Statistics

```bash
cat /proc/interrupts
```

### 🖆 View Soft Interrupt Statistics

```bash
cat /proc/softirqs
```

A high interrupt rate may be normal for network-intensive or storage-intensive workloads.

Unexpectedly high interrupt activity can indicate driver issues, excessive packet processing, or hardware-related problems.

### 🖆 Monitor Interrupt Activity

```bash
watch -n 1 cat /proc/interrupts
```

Compare successive readings rather than interpreting cumulative counters in isolation.

# 🗁 CPU Monitoring with sar

`sar` is part of the `sysstat` package and supports historical system performance monitoring.

Install it:

```bash
sudo apt install sysstat
```

Collect CPU statistics every two seconds:

```bash
sar -u 2
```

Collect five reports:

```bash
sar -u 2 5
```

Display individual CPU statistics:

```bash
sar -P ALL 2 5
```

Display CPU utilization from an existing daily activity file:

```bash
sar -u -f /var/log/sysstat/sa27
```

The file name and location depend on the system's sysstat configuration.

### 🖆 Enable Periodic Data Collection

On Debian and Ubuntu systems, inspect the sysstat configuration:

```bash
sudo nano /etc/default/sysstat
```

Set:

```text
ENABLED="true"
```

Then enable the service:

```bash
sudo systemctl enable --now sysstat
```

The exact collection schedule depends on the distribution's timer or cron configuration.

Historical monitoring is particularly useful for investigating performance problems that occur intermittently rather than continuously.

# 🗁 CPU Affinity

CPU affinity controls which logical CPUs a process is allowed to execute on.

Linux normally schedules processes automatically, but CPU affinity can restrict execution to selected processors.

### 🖆 Display CPU Affinity

```bash
taskset -p 1520
```

Replace `1520` with the process ID.

### 🖆 Run a Command on a Specific CPU

```bash
taskset -c 0 stress-ng --cpu 1 --timeout 30s
```

This example restricts the command to logical CPU 0.

Install `stress-ng` if required:

```bash
sudo apt install stress-ng
```

### 🖆 Set Affinity for an Existing Process

```bash
taskset -pc 0,1 1520
```

This restricts process `1520` to logical CPUs 0 and 1.

CPU affinity is useful for:

* Performance testing.
* Isolating workloads.
* Reproducing CPU-specific issues.
* Testing application behavior across processors.

It should not be applied arbitrarily because restricting CPU availability can reduce performance.

# 🗁 CPU Stress Testing

Stress testing creates controlled CPU workloads to evaluate processor behavior, cooling performance, and system stability.

Install `stress-ng`:

```bash
sudo apt install stress-ng
```

### 🖆 Stress All Available CPU Cores

```bash
stress-ng --cpu 0 --timeout 60s
```

The value `0` requests workers based on the available CPU count.

### 🖆 Stress a Specific Number of CPU Workers

```bash
stress-ng --cpu 4 --timeout 60s
```

### 🖆 Generate a CPU Stress Test with Metrics

```bash
stress-ng --cpu 4 --timeout 60s --metrics-brief
```

### 🖆 Monitor CPU During Stress Testing

Open another terminal:

```bash
htop
```

Monitor temperature:

```bash
watch -n 2 sensors
```

Monitor frequency:

```bash
watch -n 2 'grep -m1 "cpu MHz" /proc/cpuinfo'
```

A stress test can reveal:

* Thermal throttling.
* Cooling system problems.
* CPU frequency limitations.
* Unexpected performance degradation.
* System instability under sustained load.

# 🗁 Common CPU Monitoring Problems

### 🖆 High CPU Utilization

Identify processes consuming CPU:

```bash
ps aux --sort=-%cpu | head
```

Investigate the process:

```bash
top -p PID
```

Check whether the workload is expected and whether the application is behaving correctly.

### 🖆 High Load Average but Low CPU Utilization

Possible causes include:

* Storage devices responding slowly.
* Network filesystem delays.
* Processes blocked in uninterruptible sleep.
* Hardware or driver problems.

Check process states:

```bash
ps -eo pid,stat,comm,wchan:32 --sort=stat
```

Check disk activity:

```bash
sudo apt install sysstat
iostat -xz 2
```

### 🖆 One CPU Core Is Fully Utilized

Inspect individual CPU usage:

```bash
mpstat -P ALL 2
```

Inspect process threads:

```bash
top -H
```

A single-threaded application may saturate one core while other cores remain idle.

### 🖆 High I/O Wait

Inspect CPU statistics:

```bash
mpstat 2
```

Inspect disk activity:

```bash
iostat -xz 2
```

High I/O wait suggests that processes may be waiting for storage operations rather than executing CPU instructions.

### 🖆 High CPU Temperature

Inspect temperature:

```bash
sensors
```

Check whether the cooling fan is functioning and whether airflow is obstructed.

Also inspect CPU frequency and thermal throttling information when available.

### 🖆 Missing Sensor Information

If `sensors` does not display CPU temperature:

```bash
sudo sensors-detect
```

Check whether the required hardware monitoring drivers are available and loaded.

Some processors and virtual machines do not expose temperature sensors to the operating system.

# 🗁 Practical CPU Monitoring Workflow

Use the following sequence when investigating a slow Linux system.

### 🖆 Step 1: Identify CPU Hardware

```bash
lscpu
```

Determine the number of logical CPUs, architecture, and processor model.

### 🖆 Step 2: Check Overall System Load

```bash
uptime
```

Compare load average with the number of logical CPUs.

### 🖆 Step 3: Inspect CPU Utilization

```bash
top
```

Press `1` to view individual CPU usage.

### 🖆 Step 4: Identify Resource-Intensive Processes

```bash
ps aux --sort=-%cpu | head
```

### 🖆 Step 5: Check CPU Frequency

```bash
grep -m1 'cpu MHz' /proc/cpuinfo
```

### 🖆 Step 6: Check CPU Temperature

```bash
sensors
```

### 🖆 Step 7: Investigate I/O Wait

```bash
iostat -xz 2
```

### 🖆 Step 8: Review Historical Performance

```bash
sar -u
```

Use these observations together to determine whether the bottleneck is caused by CPU computation, memory pressure, storage latency, thermal constraints, or virtualization.

# 🗁 Useful CPU Monitoring Commands

| Command | Purpose |
|---|---|
| `lscpu` | Display CPU hardware information |
| `nproc` | Display available processing units |
| `cat /proc/cpuinfo` | Display processor details |
| `top` | Interactive CPU and process monitoring |
| `htop` | Advanced interactive process monitoring |
| `mpstat` | Detailed CPU utilization statistics |
| `uptime` | Display system load average |
| `cat /proc/loadavg` | Read load average values |
| `vmstat` | Display system performance statistics |
| `sar -u` | Collect and display CPU statistics |
| `sensors` | Display hardware sensor readings |
| `iostat` | Monitor storage I/O activity |
| `taskset` | Display or configure CPU affinity |
| `stress-ng` | Generate controlled system workloads |
| `cat /proc/stat` | Read cumulative CPU statistics |
| `cat /proc/interrupts` | Display hardware interrupt statistics |

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect CPU Hardware

1. Run `lscpu`.
2. Identify the processor architecture.
3. Count physical cores.
4. Count logical CPUs.
5. Identify the CPU model.

### 🖆 Exercise: Monitor CPU Utilization

1. Start `htop`.
2. Observe per-core utilization.
3. Identify the process consuming the most CPU.
4. Open `top`.
5. Compare the CPU statistics.

### 🖆 Exercise: Analyze Load Average

1. Run `uptime`.
2. Run `nproc`.
3. Compare the load average with the logical CPU count.
4. Observe how the values change while applications are running.

### 🖆 Exercise: Generate CPU Workload

1. Install `stress-ng`.
2. Open `htop` in one terminal.
3. Run:

```bash
stress-ng --cpu 2 --timeout 30s
```

1. Observe CPU utilization.
2. Check processor temperature using `sensors`.
3. Observe the system after the workload finishes.

### 🖆 Exercise: Monitor Individual CPU Statistics

Run:

```bash
mpstat -P ALL 1 10
```

Identify the busiest logical processor and compare its utilization with the others.

# 🗁 Knowledge Check

1. What is the difference between a physical CPU core and a logical CPU?
2. Which Linux command displays processor architecture and core information?
3. What does the `idle` field represent in CPU statistics?
4. What is the difference between CPU utilization and load average?
5. Which command displays CPU usage for individual processors?
6. What does high I/O wait indicate?
7. Why might one CPU core reach 100% while others remain idle?
8. What is CPU thermal throttling?
9. Which utility can collect historical CPU performance statistics?
10. What is the purpose of CPU affinity?

# 🗁 Key Takeaways

* CPU monitoring helps identify processing bottlenecks and system performance issues.
* `lscpu` and `/proc/cpuinfo` provide processor hardware information.
* `top` and `htop` provide interactive CPU and process monitoring.
* `mpstat` provides detailed utilization statistics for individual CPUs.
* Load average must be interpreted relative to the number of logical CPUs and the system's I/O activity.
* CPU frequency and temperature help identify power and thermal constraints.
* `sar` supports historical performance analysis.
* CPU affinity controls which logical processors can execute a process.
* `stress-ng` generates controlled workloads for performance testing.
* Combining CPU, memory, and storage monitoring produces a more accurate diagnosis than examining CPU utilization alone.

# 🗁 Further Reading

* [Linux proc filesystem documentation](https://docs.kernel.org/filesystems/proc.html)
* [Linux CPU frequency scaling documentation](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
* [Linux kernel CPU thermal framework](https://docs.kernel.org/driver-api/thermal/)
* [sysstat documentation](https://sysstat.github.io/)
* [htop documentation](https://htop.dev/)
* [stress-ng manual](https://manpages.ubuntu.com/manpages/jammy/man1/stress-ng.1.html)
* [Linux taskset manual](https://man7.org/linux/man-pages/man1/taskset.1.html)
