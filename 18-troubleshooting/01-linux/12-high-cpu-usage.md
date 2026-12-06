# High CPU Usage in Linux

High CPU usage occurs when one or more processes consume a significant portion of the processor's available computing capacity.

Temporary CPU spikes are normal during application startup, software compilation, package installation, data processing, and other intensive operations. However, consistently high CPU usage can cause system slowdowns, application unresponsiveness, overheating, increased power consumption, and reduced system performance.

This guide explains how to identify CPU-intensive processes, investigate abnormal processor usage, diagnose system bottlenecks, and optimize CPU performance in Linux.

# 🗁 Understanding CPU Usage

The Central Processing Unit (CPU) executes instructions and performs calculations required by the operating system and applications.

CPU usage represents the proportion of available processing capacity being consumed during a measurement interval.

Common causes of high CPU usage include:

* Applications performing intensive calculations.
* Infinite loops or inefficient algorithms.
* Background processes consuming excessive resources.
* Too many concurrent processes or threads.
* Database queries and transaction processing.
* Software compilation and compression.
* Browser tabs and extensions.
* Malware or unauthorized processes.
* Kernel activity and hardware interrupts.
* Virtual machines and container workloads.
* Misconfigured services or scheduled tasks.

# 🗁 Understanding CPU Cores and Threads

A CPU may contain multiple physical cores, and each core may support multiple logical processors through technologies such as simultaneous multithreading (SMT).

Inspect CPU architecture:

```bash
lscpu
```

Display the number of available processing units:

```bash
nproc
```

Display detailed processor information:

```bash
cat /proc/cpuinfo
```

Important CPU properties:

| Property | Description |
|---|---|
| Architecture | Processor instruction-set architecture |
| CPU(s) | Number of logical processors visible to Linux |
| Core(s) per socket | Physical cores per processor socket |
| Socket(s) | Number of processor sockets |
| Thread(s) per core | Logical threads per physical core |
| CPU MHz | Current or reported processor frequency |
| Model name | Processor model |
| L1/L2/L3 cache | Processor cache information |

A system with four logical processors can provide approximately four CPU units of processing capacity to ordinary processes when all processors are fully available.

# 🗁 Understand CPU Usage Percentages

Linux monitoring tools may report CPU usage differently.

For a process:

* Approximately 100% generally represents one fully utilized logical CPU.
* A multithreaded process can exceed 100% when it uses multiple logical CPUs.
* On a system with eight logical CPUs, a process may reach approximately 800% when all eight are fully utilized.

For overall CPU utilization, monitoring tools often normalize usage to a 0–100% range across available processing capacity.

The interpretation depends on the tool and its reporting mode.

# 🗁 Understand CPU Time Categories

Linux CPU monitoring tools commonly report several CPU time categories.

| Category | Meaning |
|---|---|
| `us` | Time spent executing user-space processes |
| `sy` | Time spent executing kernel code |
| `ni` | Time spent executing processes with modified nice priority |
| `id` | Idle CPU time |
| `wa` | Time spent waiting for I/O completion |
| `hi` | Time servicing hardware interrupts |
| `si` | Time servicing software interrupts |
| `st` | CPU time stolen by a hypervisor |

These values help identify the type of CPU workload.

For example:

* High `us` may indicate CPU-intensive applications.
* High `sy` may indicate excessive kernel activity.
* High `wa` suggests storage or I/O bottlenecks rather than direct CPU saturation.
* High `hi` or `si` may indicate interrupt-related overhead.
* High `st` may indicate CPU contention in a virtualized environment.

# 🗁 Monitor CPU Usage with top

The `top` command provides real-time information about CPU usage, memory consumption, processes, and system load.

Run:

```bash
top
```

Example output:

```text
top - 09:30:00 up 3 days,  2:15,  2 users
Tasks: 210 total,   2 running, 208 sleeping
%Cpu(s): 75.0 us, 15.0 sy,  0.0 ni,  8.0 id, 2.0 wa
MiB Mem :  16000 total,  4200 free,  8000 used
```

Important interactive shortcuts:

| Key | Action |
|---|---|
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `T` | Sort by accumulated CPU time |
| `1` | Display individual CPU utilization |
| `k` | Send a signal to a process |
| `r` | Change process priority |
| `u` | Filter by user |
| `c` | Toggle command-line display |
| `H` | Toggle thread display |
| `q` | Quit |

Display processes sorted by CPU usage:

```bash
top -o %CPU
```

Monitor a particular process:

```bash
top -p 1234
```

Replace `1234` with the actual process ID.

# 🗁 Monitor CPU Usage with htop

`htop` provides an interactive process monitor with a more readable interface than traditional `top`.

Install it on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install htop
```

On Fedora:

```bash
sudo dnf install htop
```

On Arch Linux:

```bash
sudo pacman -S htop
```

Run:

```bash
htop
```

Useful features:

* Per-core CPU utilization.
* Process and thread monitoring.
* Interactive process sorting.
* Process filtering and searching.
* CPU and memory usage visualization.
* Process termination and priority adjustment.

Use the function keys or on-screen controls to navigate.

# 🗁 Identify CPU-Intensive Processes

The `ps` command can display processes sorted by CPU consumption.

List the most CPU-intensive processes:

```bash
ps aux --sort=-%cpu | head
```

Display selected process information:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,comm --sort=-%cpu | head -20
```

Important fields:

| Field | Description |
|---|---|
| `PID` | Process identifier |
| `PPID` | Parent process identifier |
| `USER` | Process owner |
| `%CPU` | CPU utilization |
| `%MEM` | Memory utilization |
| `STAT` | Process state |
| `COMM` | Command name |

Find a process by name:

```bash
pgrep -a firefox
```

Inspect a particular process:

```bash
ps -p 1234 -o pid,ppid,user,%cpu,%mem,stat,etime,cmd
```

This helps identify which application or background process is responsible for excessive CPU consumption.

# 🗁 Monitor CPU Usage Per Core

A system may have one overloaded CPU core while other cores remain mostly idle.

Use:

```bash
top
```

Press `1` to display individual CPU statistics.

Alternatively, install `sysstat`:

```bash
sudo apt install sysstat
```

Run:

```bash
mpstat -P ALL 1
```

This displays utilization for each logical processor at one-second intervals.

Example:

```text
CPU    %usr   %sys   %idle
all    65.00  15.00  20.00
0      95.00   5.00   0.00
1      40.00  10.00  50.00
2      35.00  10.00  55.00
3      90.00   5.00   5.00
```

This example indicates that some CPU cores are more heavily utilized than others.

Uneven utilization may result from:

* Single-threaded applications.
* CPU affinity restrictions.
* Workload distribution problems.
* Interrupt distribution.
* Application thread scheduling.

# 🗁 Understand System Load Average

Load average represents the average number of tasks that are runnable or waiting in uninterruptible sleep over different time intervals.

Display load average:

```bash
uptime
```

Or:

```bash
cat /proc/loadavg
```

Example:

```text
09:30:00 up 3 days, 2 users, load average: 2.50, 3.10, 2.80
```

The values represent:

* First value: One-minute load average.
* Second value: Five-minute load average.
* Third value: Fifteen-minute load average.

Load average must be interpreted relative to the number of logical CPUs.

For example:

| Logical CPUs | Load average | General interpretation |
|---:|---:|---|
| 2 | 1.0 | Moderate workload |
| 2 | 2.0 | Approximately full CPU scheduling demand |
| 2 | 4.0 | Significant scheduling pressure |
| 4 | 2.0 | Capacity remains available |
| 4 | 4.0 | Approximately full scheduling demand |
| 8 | 4.0 | Capacity remains available |

These are simplified interpretations. Load average also includes tasks in uninterruptible sleep, commonly associated with I/O operations. It is not a direct CPU utilization percentage.

# 🗁 Distinguish High CPU Usage from High Load Average

CPU utilization and load average measure different aspects of system activity.

| Metric | What it measures |
|---|---|
| CPU utilization | How much processing capacity is being used |
| Load average | Number of runnable and uninterruptible tasks over time |

A system can have:

* High CPU utilization and high load average.
* High load average with relatively low CPU utilization because tasks are waiting for I/O.
* Low CPU utilization and low load average.
* Temporary load spikes caused by short-lived workloads.

Check both metrics:

```bash
uptime
top
```

For a more detailed investigation, inspect process states:

```bash
ps -eo pid,stat,%cpu,comm --sort=-%cpu | head -20
```

# 🗁 Inspect Process Threads

A multithreaded application may have one or more threads consuming excessive CPU.

Display threads:

```bash
ps -T -p 1234
```

Show threads sorted by CPU usage:

```bash
ps -L -p 1234 -o pid,tid,psr,%cpu,stat,comm --sort=-%cpu
```

Monitor threads with `top`:

```bash
top -H -p 1234
```

Inspect the process's thread count:

```bash
grep Threads /proc/1234/status
```

Replace `1234` with the actual process ID.

Thread-level monitoring is useful for:

* Java applications.
* Node.js applications using worker threads.
* Database servers.
* Web servers.
* Multithreaded desktop applications.
* Background processing services.

# 🗁 Check CPU Usage by User

Identify which users own CPU-intensive processes:

```bash
ps -eo user,%cpu,pid,comm --sort=-%cpu | head -20
```

Filter processes belonging to a particular user:

```bash
ps -u username -o pid,%cpu,%mem,stat,comm --sort=-%cpu
```

Use `top` and press `u` to filter processes by user.

This is useful on shared servers where multiple users or applications operate simultaneously.

# 🗁 Monitor CPU Usage with pidstat

`pidstat` provides detailed statistics for individual processes.

Install the `sysstat` package:

```bash
sudo apt install sysstat
```

Monitor CPU consumption:

```bash
pidstat 1
```

Monitor a particular process:

```bash
pidstat -p 1234 1
```

Monitor all processes:

```bash
pidstat -u -p ALL 1
```

Display thread statistics:

```bash
pidstat -t -p 1234 1
```

`pidstat` is particularly useful when CPU usage changes over time and a single snapshot does not reveal the problem.

# 🗁 Monitor CPU Usage with sar

The `sar` utility collects and reports historical system activity when its data collection service is configured.

Install:

```bash
sudo apt install sysstat
```

Check CPU usage:

```bash
sar -u 1 5
```

Display per-CPU statistics:

```bash
sar -P ALL 1 5
```

Display CPU statistics from a previous day when historical collection is available:

```bash
sar -u -f /var/log/sysstat/sa05
```

The file name depends on the collection date and distribution configuration.

Historical monitoring helps determine whether a CPU problem is:

* Continuous.
* Periodic.
* Related to a scheduled task.
* Triggered by a particular workload.
* Associated with a recent software change.

# 🗁 Investigate High Kernel CPU Usage

High system CPU time may indicate excessive kernel activity.

Possible causes include:

* Heavy network packet processing.
* Excessive filesystem operations.
* Device driver problems.
* Interrupt storms.
* Kernel bugs.
* High context-switching overhead.
* Intensive system calls.

Inspect CPU statistics:

```bash
mpstat -P ALL 1
```

Inspect kernel messages:

```bash
sudo journalctl -k -b
```

Inspect interrupt counts:

```bash
cat /proc/interrupts
```

Inspect context switches:

```bash
vmstat 1
```

Important `vmstat` columns:

| Column | Meaning |
|---|---|
| `r` | Runnable processes |
| `b` | Processes blocked waiting |
| `in` | Interrupts per second |
| `cs` | Context switches per second |
| `us` | User CPU time |
| `sy` | System CPU time |
| `id` | Idle CPU time |
| `wa` | I/O wait |

A high context-switching rate is not automatically a problem. Correlate it with CPU usage, application behavior, and system performance.

# 🗁 Investigate Hardware Interrupts and Softirqs

Interrupt processing consumes CPU time.

Hardware interrupts are reported under `hi`, while software interrupts are reported under `si`.

Inspect interrupt statistics:

```bash
cat /proc/interrupts
```

Inspect software interrupts:

```bash
cat /proc/softirqs
```

Monitor interrupt activity:

```bash
watch -n 1 cat /proc/interrupts
```

Potential causes of excessive interrupt activity include:

* Faulty hardware.
* Device driver problems.
* High network packet rates.
* Storage device problems.
* Interrupt distribution issues.

Use hardware and kernel diagnostics to identify the affected device before changing interrupt configuration.

# 🗁 Investigate I/O Wait

High I/O wait can make a system appear overloaded even when the CPU is not fully utilized.

Check CPU statistics:

```bash
mpstat 1
```

Inspect disk activity:

```bash
iostat -xz 1
```

Inspect processes performing I/O:

```bash
sudo iotop
```

Install `iotop` on Ubuntu:

```bash
sudo apt install iotop
```

Important observations:

* High `%util` can indicate a busy storage device.
* High `await` indicates longer I/O completion times.
* High `wa` indicates CPU time spent waiting for I/O.

A storage bottleneck should not be treated as a CPU problem simply because the system feels slow.

# 🗁 Check CPU Frequency and Thermal Throttling

Modern processors dynamically adjust frequency based on workload, power limits, and temperature.

Inspect CPU frequency information:

```bash
lscpu | grep -i mhz
```

Inspect frequency information exposed by the kernel:

```bash
grep . /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

Inspect the available frequency range:

```bash
grep . /sys/devices/system/cpu/cpu0/cpufreq/scaling_min_freq
grep . /sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq
```

Check thermal information when supported:

```bash
sensors
```

Install sensor utilities:

```bash
sudo apt install lm-sensors
sudo sensors-detect
```

Display temperatures:

```bash
sensors
```

Inspect kernel thermal messages:

```bash
sudo journalctl -k | grep -i -E 'thermal|thrott'
```

Thermal throttling reduces processor frequency to manage excessive temperature.

Potential causes include:

* Dust accumulation.
* Poor ventilation.
* Failing cooling fans.
* Improper heatsink contact.
* High ambient temperature.
* Excessive power consumption.

# 🗁 Understand CPU Scheduling Priority

Linux schedules processes according to scheduling policies and priorities.

The `nice` value influences the scheduling priority of normal processes.

Its range is generally:

* `-20`: Highest normal scheduling priority.
* `0`: Default priority.
* `19`: Lowest normal scheduling priority.

Display process priorities:

```bash
ps -eo pid,ni,pri,%cpu,comm --sort=-%cpu
```

Start a process with lower scheduling priority:

```bash
nice -n 10 command
```

Change the priority of an existing process:

```bash
renice 10 -p 1234
```

A lower scheduling priority can reduce the impact of a background workload on other processes, but it does not reduce the actual computational work being performed.

Do not change the priority of critical system processes without understanding the consequences.

# 🗁 Limit CPU Usage with systemd

Systemd can apply CPU resource controls to services using cgroup-based resource management.

For example, configure a CPU quota through a service override:

```bash
sudo systemctl edit example.service
```

Add:

```ini
[Service]
CPUQuota=50%
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Restart the service:

```bash
sudo systemctl restart example.service
```

A quota of `50%` generally limits the service to half of one logical CPU's processing capacity over the configured accounting period.

A service can also be assigned a CPU weight:

```ini
[Service]
CPUWeight=50
```

CPU weight controls relative scheduling allocation among competing workloads within the relevant cgroup hierarchy. It is not an absolute CPU usage limit.

Inspect configured resource properties:

```bash
systemctl show example.service -p CPUQuotaPerSecUSec -p CPUWeight
```

Use resource limits when an application must not consume unlimited CPU capacity.

# 🗁 Inspect CPU Affinity

CPU affinity determines which logical processors a process is allowed to execute on.

Inspect the affinity of a process:

```bash
taskset -pc 1234
```

Display available CPU IDs:

```bash
nproc --all
```

Run a command on selected CPUs:

```bash
taskset -c 0,1 command
```

Set the affinity of an existing process:

```bash
sudo taskset -cp 0,1 1234
```

CPU affinity can be useful for workload isolation, performance testing, and specialized server tuning.

However, unnecessarily restricting CPU affinity may reduce performance and create uneven CPU utilization.

# 🗁 Investigate Background Services

A background service may consume CPU continuously because of an application bug, excessive workload, or incorrect configuration.

List active services:

```bash
systemctl list-units --type=service --state=running
```

Identify CPU-intensive processes:

```bash
ps aux --sort=-%cpu | head -20
```

Inspect a suspicious service:

```bash
systemctl status example.service
```

Inspect its logs:

```bash
sudo journalctl -u example.service -n 100
```

If a service is unnecessary, determine its purpose and dependencies before stopping or disabling it.

Stop a service:

```bash
sudo systemctl stop example.service
```

Disable automatic startup when appropriate:

```bash
sudo systemctl disable example.service
```

Never disable essential system services simply because they appear in a CPU usage report.

# 🗁 Investigate Browser CPU Usage

Web browsers can consume significant CPU resources because of:

* Complex websites.
* JavaScript execution.
* Video playback.
* Browser extensions.
* Background tabs.
* Web applications with inefficient rendering.
* Hardware acceleration problems.

Identify browser processes:

```bash
ps aux --sort=-%cpu | grep -E 'firefox|chrome|chromium'
```

Inspect browser processes using `top` or `htop`.

Possible troubleshooting actions:

* Close unnecessary tabs.
* Disable problematic extensions.
* Update the browser.
* Check browser task managers.
* Test with a clean browser profile.
* Compare behavior with hardware acceleration enabled and disabled.

For Chromium-based browsers, the built-in task manager can be opened using:

```text
Shift + Esc
```

For Firefox, use its built-in process and performance diagnostics.

# 🗁 Investigate Database CPU Usage

Database servers can consume substantial CPU during query execution, indexing, sorting, aggregation, and background maintenance.

Identify the database process:

```bash
ps aux --sort=-%cpu | grep -E 'postgres|mysql|mariadb'
```

Inspect its service status:

```bash
systemctl status postgresql.service
```

For MySQL:

```bash
systemctl status mysql.service
```

Investigate active queries using database-specific monitoring tools.

For PostgreSQL:

```sql
SELECT
    pid,
    usename,
    state,
    query_start,
    query
FROM pg_stat_activity
WHERE state = 'active';
```

For MySQL:

```sql
SHOW FULL PROCESSLIST;
```

Potential solutions include:

* Optimizing expensive queries.
* Adding appropriate indexes.
* Reviewing execution plans.
* Reducing unnecessary concurrent workloads.
* Tuning connection pools.
* Investigating background maintenance.
* Updating inefficient application queries.

Avoid terminating database processes without understanding their active transactions and recovery implications.

# 🗁 Investigate Docker Container CPU Usage

A container can consume excessive CPU and affect the host system.

List running containers:

```bash
docker ps
```

Monitor container resource usage:

```bash
docker stats
```

Inspect a particular container:

```bash
docker stats container_name
```

Inspect container configuration:

```bash
docker inspect container_name
```

Set a CPU limit when starting a container:

```bash
docker run --cpus="1.5" nginx
```

For an existing container, update its CPU limit:

```bash
docker update --cpus="1.5" container_name
```

Inspect Docker resource constraints and application logs before changing limits.

# 🗁 Investigate Virtual Machine CPU Usage

Virtual machines may experience CPU performance problems because of host contention, insufficient vCPU allocation, or inefficient guest workloads.

Inspect CPU virtualization support:

```bash
lscpu | grep -i virtualization
```

Inspect CPU usage in the guest operating system:

```bash
top
```

Inspect hypervisor-related CPU statistics:

```bash
mpstat 1
```

Pay attention to the `st` column, which reports stolen CPU time in virtualized environments.

High steal time may indicate that the guest virtual machine is waiting for physical CPU resources from the host.

Possible solutions include:

* Reducing unnecessary guest workloads.
* Adjusting vCPU allocation.
* Investigating host CPU contention.
* Reviewing hypervisor scheduling.
* Optimizing applications inside the guest.

# 🗁 Investigate CPU Usage with perf

The Linux `perf` utility provides performance profiling capabilities.

Install it on Ubuntu:

```bash
sudo apt install linux-tools-common linux-tools-generic
```

Depending on the running kernel, the matching kernel-specific tools package may also be required.

Record system-wide CPU activity:

```bash
sudo perf record -a -g -- sleep 10
```

Inspect the recorded report:

```bash
sudo perf report
```

Profile a particular process:

```bash
sudo perf record -p 1234 -g -- sleep 10
```

Inspect performance counters:

```bash
sudo perf stat -p 1234 sleep 10
```

`perf` can help identify:

* Functions consuming excessive CPU time.
* Expensive application code paths.
* Cache-related performance problems.
* Excessive context switching.
* Instruction and cycle counts.

Some profiling operations require elevated permissions or kernel configuration support.

# 🗁 Investigate CPU Usage with strace

The `strace` utility traces system calls and signals made by a process.

Attach to an existing process:

```bash
sudo strace -p 1234
```

Display system-call durations:

```bash
sudo strace -T -p 1234
```

Summarize system-call activity:

```bash
sudo strace -c -p 1234
```

Trace a command from startup:

```bash
strace -c command
```

`strace` is useful when investigating processes that repeatedly perform system calls or behave unexpectedly.

It introduces overhead, so avoid using it continuously on performance-sensitive production workloads.

# 🗁 Investigate Processes in Uninterruptible Sleep

Processes in the `D` state are in uninterruptible sleep, commonly while waiting for kernel operations such as storage I/O.

Inspect process states:

```bash
ps -eo pid,stat,%cpu,comm | grep ' D'
```

Inspect blocked tasks:

```bash
ps -eo pid,stat,wchan:32,comm | grep ' D'
```

Inspect storage-related kernel messages:

```bash
sudo journalctl -k -b
```

A large number of blocked tasks may increase load average without causing equivalent CPU utilization.

Investigate the storage device, filesystem, network filesystem, or kernel operation involved.

# 🗁 Handle a CPU-Intensive Process Safely

When a process is consuming excessive CPU, investigate it before terminating it.

Identify the process:

```bash
ps aux --sort=-%cpu | head
```

Inspect its command and owner:

```bash
ps -p 1234 -o pid,ppid,user,stat,etime,cmd
```

Inspect its parent process:

```bash
pstree -sp 1234
```

If the process is safe to stop, send a normal termination signal:

```bash
kill -TERM 1234
```

Check whether it has exited:

```bash
ps -p 1234
```

Use forced termination only when normal termination fails and the consequences are understood:

```bash
kill -KILL 1234
```

Important signal differences:

| Signal | Purpose |
|---|---|
| `SIGTERM` | Requests graceful termination |
| `SIGINT` | Requests interruption |
| `SIGQUIT` | Requests termination and may produce a core dump |
| `SIGKILL` | Immediately terminates a process |

For systemd-managed services, prefer:

```bash
sudo systemctl stop example.service
```

This allows systemd to manage the service shutdown process.

# 🗁 Investigate Scheduled Tasks

Scheduled jobs can create periodic CPU spikes.

Inspect the current user's cron jobs:

```bash
crontab -l
```

Inspect system-wide cron configuration:

```bash
ls -lah /etc/cron.d/
```

Inspect systemd timers:

```bash
systemctl list-timers --all
```

Check relevant logs:

```bash
sudo journalctl -u cron.service
```

On some distributions, the service may be named `crond.service`.

Look for recurring patterns involving:

* Backup scripts.
* Database maintenance.
* Log rotation.
* Data synchronization.
* Automated reports.
* Scheduled application jobs.

If CPU spikes occur at predictable times, correlate them with scheduled tasks.

# 🗁 Check CPU Frequency Governor

The CPU frequency governor influences how processor frequency changes according to system demand.

Inspect available governors:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
```

Inspect the active governor:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

Common governor names include:

| Governor | General behavior |
|---|---|
| `performance` | Favors higher CPU frequency |
| `powersave` | Favors lower power consumption |
| `schedutil` | Uses scheduler utilization information |
| `ondemand` | Dynamically adjusts frequency based on demand where supported |
| `conservative` | Adjusts frequency more gradually where supported |

Available governors depend on the CPU driver, kernel, and hardware.

Do not assume that a lower frequency governor will fix high CPU utilization. Frequency scaling changes processing speed, not the amount of work an application requests.

# 🗁 Check Power and Thermal Management

Laptop and desktop systems may use power-management profiles that influence processor performance.

On systems using power-profiles-daemon:

```bash
powerprofilesctl get
```

List available profiles:

```bash
powerprofilesctl list
```

Available profiles commonly include:

* `power-saver`
* `balanced`
* `performance`

Set a profile when supported and appropriate:

```bash
powerprofilesctl set balanced
```

Check whether the system is thermally constrained:

```bash
sensors
```

Review thermal-related kernel messages:

```bash
sudo journalctl -k | grep -i thermal
```

Power profiles and thermal management influence performance and power consumption, but they do not replace investigation of a process consuming excessive CPU.

# 🗁 Practical Example: Diagnose High CPU Usage

Suppose a Linux workstation becomes slow and applications respond slowly.

Start with:

```bash
uptime
```

The output shows:

```text
load average: 6.20, 5.80, 4.90
```

Inspect CPU usage:

```bash
top
```

The CPU summary indicates high user-space utilization.

Identify the busiest processes:

```bash
ps aux --sort=-%cpu | head -10
```

Suppose a browser process is consuming substantial CPU.

Inspect its process details:

```bash
ps -p 2450 -o pid,ppid,user,%cpu,%mem,stat,etime,cmd
```

Inspect its threads:

```bash
top -H -p 2450
```

The investigation identifies one browser process associated with a problematic tab.

Close the problematic tab or terminate the browser gracefully if necessary.

Recheck the system:

```bash
uptime
top
```

Confirm that CPU usage and responsiveness have improved.

This workflow identifies the actual workload instead of blindly changing system settings.

# 🗁 General High CPU Troubleshooting Workflow

```mermaid
flowchart TD
    A["System is slow or CPU usage is high"] --> B["Check uptime and load average"]
    B --> C["Monitor CPU with top or htop"]
    C --> D["Identify CPU-intensive processes"]
    D --> E["Inspect process and thread activity"]
    E --> F{"Application workload identified?"}
    F -->|Yes| G["Investigate application behavior"]
    F -->|No| H["Inspect kernel, interrupts and I/O"]
    G --> I["Optimize or safely stop the workload"]
    H --> J["Investigate hardware and system bottlenecks"]
    I --> K["Monitor CPU again"]
    J --> K
    K --> L{"Performance improved?"}
    L -->|Yes| M["Verify system stability"]
    L -->|No| N["Continue profiling and investigation"]
    N --> C
```

# 🗁 Common High CPU Symptoms and Solutions

| Symptom | Possible cause | Investigation |
|---|---|---|
| One process uses nearly 100% CPU | CPU-intensive application | `top`, `ps` |
| Multiple processes consume high CPU | Heavy system workload | `htop`, `mpstat` |
| One core is fully utilized | Single-threaded workload or affinity restriction | `top`, `taskset` |
| High system CPU time | Kernel activity or interrupts | `mpstat`, `/proc/interrupts` |
| High load with low CPU usage | I/O-blocked processes | `vmstat`, `iostat` |
| Periodic CPU spikes | Scheduled tasks | `crontab`, `systemctl list-timers` |
| Browser causes CPU spikes | Problematic tabs or extensions | Browser task manager |
| Container consumes CPU | Container workload | `docker stats` |
| High CPU steal time | Virtualization host contention | `mpstat` |
| CPU frequency drops under load | Thermal or power throttling | `sensors`, kernel logs |
| Database consumes high CPU | Expensive queries or maintenance | Database activity views |
| Repeated application CPU spikes | Inefficient code or background loop | `perf`, `pidstat` |

# 🗁 Useful CPU Monitoring Commands

| Command | Purpose |
|---|---|
| `top` | Real-time process and CPU monitoring |
| `htop` | Interactive resource monitoring |
| `uptime` | Display system load average |
| `lscpu` | Display CPU architecture |
| `nproc` | Display available processing units |
| `mpstat -P ALL 1` | Monitor CPU utilization per processor |
| `pidstat 1` | Monitor process CPU usage |
| `sar -u 1 5` | Report CPU utilization |
| `ps aux --sort=-%cpu` | List CPU-intensive processes |
| `vmstat 1` | Monitor system and CPU activity |
| `iostat -xz 1` | Monitor storage performance |
| `iotop` | Monitor process I/O activity |
| `taskset -pc PID` | Inspect process CPU affinity |
| `perf stat` | Collect performance statistics |
| `strace -c` | Summarize system-call activity |
| `sensors` | Inspect hardware temperatures |
| `systemctl list-timers --all` | Inspect scheduled systemd tasks |
| `docker stats` | Monitor container resources |

# 🗁 Best Practices

* Establish normal CPU utilization levels for the system.
* Monitor CPU usage over time rather than relying on one snapshot.
* Identify the responsible process before taking corrective action.
* Distinguish user CPU time, system CPU time, I/O wait, and steal time.
* Compare load average with the number of logical processors.
* Investigate thread-level utilization for multithreaded applications.
* Review application logs when CPU spikes occur repeatedly.
* Optimize inefficient application code and database queries.
* Review scheduled jobs that create recurring CPU spikes.
* Keep the kernel, drivers, and applications updated.
* Maintain adequate cooling and airflow.
* Apply CPU resource limits to workloads when necessary.
* Avoid indiscriminate process termination.
* Use performance profiling tools for complex issues.
* Record the root cause and corrective actions for recurring problems.

# 🗁 Troubleshooting Checklist

* [ ] Confirm that CPU usage is consistently abnormal.
* [ ] Check system load average.
* [ ] Identify the number of logical processors.
* [ ] Monitor overall CPU utilization.
* [ ] Inspect per-core CPU usage.
* [ ] Identify CPU-intensive processes.
* [ ] Inspect process threads.
* [ ] Check CPU usage by user.
* [ ] Investigate kernel CPU activity.
* [ ] Inspect hardware and software interrupts.
* [ ] Check I/O wait and storage performance.
* [ ] Review CPU frequency and thermal conditions.
* [ ] Investigate background services and scheduled tasks.
* [ ] Check containers and virtual machines.
* [ ] Profile suspicious applications when necessary.
* [ ] Apply an appropriate corrective action.
* [ ] Monitor CPU usage after the change.
* [ ] Verify system responsiveness and stability.
* [ ] Document the root cause and resolution.

# 🗁 Key Takeaways

High CPU usage is a symptom, not necessarily the root cause of a performance problem.

Start by examining load average and CPU utilization, then identify the processes and threads consuming the most processing capacity.

Use tools such as `top`, `htop`, `ps`, `mpstat`, `pidstat`, and `perf` to investigate the workload.

Distinguish CPU saturation from I/O wait, interrupt overhead, virtualization contention, and thermal throttling.

Apply targeted corrective actions, monitor the system afterward, and verify that the original performance problem has been resolved.
