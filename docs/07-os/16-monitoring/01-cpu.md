# CPU Monitoring

CPU monitoring is the process of measuring and analyzing processor activity to understand system performance, identify bottlenecks, and detect abnormal workloads.

The CPU executes operating system instructions, application code, system calls, and background tasks. Monitoring CPU behavior helps administrators determine whether a system has sufficient processing capacity and whether workloads are using available resources efficiently.

# 🗁 CPU Monitoring Fundamentals

### 🖆 What Is CPU Utilization?

CPU utilization represents the percentage of time a processor spends executing tasks during a measurement interval.

CPU time is commonly divided into several categories:

| CPU State | Description |
|---|---|
| User | Time spent executing user-space processes |
| System | Time spent executing kernel code |
| Idle | Time when the CPU is not executing tasks |
| I/O Wait | Time spent waiting for I/O operations |
| IRQ | Time spent handling hardware interrupts |
| SoftIRQ | Time spent handling software interrupts |
| Steal | Time taken by the hypervisor from a virtual CPU |

These categories help identify where processor time is being spent.

### 🖆 CPU Utilization Example

Consider a CPU measurement interval of one second:

```text
User Time:       40%
System Time:     20%
I/O Wait:        10%
Idle Time:       30%
---------------------
Total:          100%
```

This indicates that the CPU spent 60% of the interval executing user and kernel tasks, 10% waiting for I/O, and 30% idle.

### 🖆 CPU Utilization vs CPU Load

CPU utilization and load average are different metrics.

**CPU utilization** measures how much processor time is being consumed.

**Load average** represents the average number of tasks that are running or waiting for CPU resources, together with tasks in certain uninterruptible sleep states.

A high load average does not necessarily mean that CPU utilization is high.

For example, a system can have a high load average because many processes are waiting for disk I/O.

# 🗁 CPU Architecture and Monitoring

### 🖆 CPU Core

A CPU core is an independent processing unit capable of executing instructions.

A processor may contain multiple physical cores.

Example:

```text
CPU Socket: 1
Physical Cores: 8
Logical CPUs: 16
```

### 🖆 Logical CPU

A logical CPU is a processor execution context visible to the operating system.

Technologies such as Intel Hyper-Threading and AMD SMT allow one physical core to expose multiple logical CPUs.

Linux monitoring tools commonly report logical CPUs rather than only physical cores.

### 🖆 CPU Topology

CPU topology describes the relationship between sockets, cores, and logical CPUs.

Inspect CPU topology:

```bash
lscpu
```

Display processor information:

```bash
cat /proc/cpuinfo
```

Show available logical CPUs:

```bash
nproc
```

Display CPU topology with hardware details:

```bash
lscpu -e
```

# 🗁 Linux CPU Monitoring Tools

Linux provides several utilities for observing processor utilization and workload behavior.

### 🖆 top

The `top` command provides a real-time view of running processes and CPU utilization.

Run:

```bash
top
```

Important fields include:

| Field | Description |
|---|---|
| PID | Process identifier |
| USER | Process owner |
| PR | Scheduling priority |
| NI | Nice value |
| VIRT | Virtual memory size |
| RES | Resident memory |
| S | Process state |
| %CPU | CPU utilization |
| %MEM | Memory utilization |
| COMMAND | Process command |

The CPU summary may display:

```text
%Cpu(s): 35.0 us, 10.0 sy, 0.0 ni,
         50.0 id, 3.0 wa, 0.0 hi,
         2.0 si, 0.0 st
```

### 🖆 htop

`htop` provides an interactive process monitoring interface.

Install:

```bash
sudo apt install htop
```

Run:

```bash
htop
```

Features include:

* Per-CPU utilization bars.
* Process tree visualization.
* Process sorting.
* Interactive process management.
* Resource usage summaries.

### 🖆 mpstat

`mpstat` displays processor statistics.

Install the required package:

```bash
sudo apt install sysstat
```

Display aggregate CPU statistics:

```bash
mpstat
```

Display statistics for all logical CPUs:

```bash
mpstat -P ALL
```

Refresh statistics every second:

```bash
mpstat -P ALL 1
```

Display five measurements at one-second intervals:

```bash
mpstat -P ALL 1 5
```

### 🖆 vmstat

`vmstat` displays system-wide processor, memory, and process statistics.

Run:

```bash
vmstat 1
```

Important CPU fields:

| Field | Description |
|---|---|
| us | User CPU time |
| sy | System CPU time |
| id | Idle CPU time |
| wa | I/O wait time |
| st | CPU steal time |

The first output line generally represents averages since boot. Subsequent lines represent activity during the specified interval.

### 🖆 sar

`sar` collects and reports historical system activity when its data collection service is configured.

Display CPU statistics:

```bash
sar -u
```

Display CPU statistics every second:

```bash
sar -u 1
```

Display per-CPU statistics:

```bash
sar -P ALL 1
```

Display historical CPU statistics:

```bash
sar -u -f /var/log/sysstat/sa29
```

The example filename depends on the system's collection configuration and date.

# 🗁 CPU Load Average

Load average is an important Linux performance metric.

It represents the average number of tasks that are:

* Running or waiting for CPU time.
* In uninterruptible sleep, commonly while waiting for I/O.

Linux reports load averages over three time windows:

* One minute.
* Five minutes.
* Fifteen minutes.

### 🖆 View Load Average

Use:

```bash
uptime
```

Example:

```text
10:30:00 up 12 days, 4:20,
2 users, load average: 2.50, 3.00, 2.80
```

The three values represent the one-minute, five-minute, and fifteen-minute load averages.

Another method:

```bash
cat /proc/loadavg
```

### 🖆 Interpret Load Average

Consider a system with four logical CPUs.

| Load Average | General Interpretation |
|---|---|
| 1.00 | Approximately one task on average |
| 2.00 | Approximately two tasks on average |
| 4.00 | Approximately four tasks on average |
| 8.00 | Approximately eight tasks on average |

A load average near the logical CPU count can indicate that CPU capacity is heavily utilized.

However, load average also includes certain tasks waiting for I/O, so it must be interpreted alongside CPU utilization and other metrics.

### 🖆 Compare Load Average with CPU Count

Display logical CPU count:

```bash
nproc
```

Example:

```text
8
```

Suppose the load averages are:

```text
1 minute:  4.00
5 minutes: 3.50
15 minutes: 2.00
```

This suggests that system load has increased recently.

It does not independently prove CPU saturation. Inspect per-CPU utilization and task states to understand the cause.

# 🗁 CPU Performance Metrics

### 🖆 CPU Utilization

CPU utilization indicates the proportion of processor time spent executing work.

Sustained high utilization can indicate:

* CPU-intensive applications.
* Excessive background tasks.
* Inefficient algorithms.
* Increased user traffic.
* Resource contention.

### 🖆 Context Switching

A context switch occurs when the operating system changes the CPU from executing one task to another.

Context switches are necessary for multitasking.

However, excessive context switching can increase scheduling overhead.

Inspect context-switch statistics:

```bash
vmstat 1
```

The `cs` column represents context switches per second.

### 🖆 Interrupts

Interrupts allow hardware and software events to request processor attention.

Display interrupt statistics:

```bash
cat /proc/interrupts
```

Display soft interrupt statistics:

```bash
cat /proc/softirqs
```

High interrupt activity may be associated with network traffic, storage activity, or device behavior.

### 🖆 CPU Frequency

CPU frequency describes the operating frequency of a processor.

Modern processors dynamically adjust frequency based on workload, temperature, and power-management policies.

Inspect CPU frequency information:

```bash
lscpu | grep -i mhz
```

Inspect available frequency information when exposed by the kernel:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

The availability of these files depends on the processor and CPU frequency driver.

### 🖆 CPU Temperature

CPU temperature monitoring helps identify thermal problems.

Install sensor utilities:

```bash
sudo apt install lm-sensors
```

Detect available sensors:

```bash
sudo sensors-detect
```

Display temperatures:

```bash
sensors
```

Thermal limits depend on the CPU model and hardware configuration.

# 🗁 CPU Bottleneck Analysis

A CPU bottleneck occurs when processor capacity limits the performance of an application or system.

### 🖆 Common CPU Bottleneck Symptoms

* Sustained high CPU utilization.
* Increased application response times.
* High run queue length.
* Slow task processing.
* Increased scheduling delays.
* High CPU usage from a specific process.

### 🖆 Identify CPU-Intensive Processes

Run:

```bash
top
```

Sort processes by CPU utilization:

```text
Press Shift + P
```

Use `ps` to identify high CPU consumers:

```bash
ps aux --sort=-%cpu | head
```

Display process CPU usage:

```bash
pidstat -u 1
```

Display CPU usage for a specific process:

```bash
pidstat -u -p 1234 1
```

Replace `1234` with the actual process ID.

### 🖆 Identify CPU Saturation

Inspect:

```bash
mpstat -P ALL 1
```

```bash
vmstat 1
```

```bash
uptime
```

Look for a combination of:

* Low CPU idle time.
* Sustained high run queue activity.
* High CPU utilization.
* Increasing application latency.

A single metric is rarely sufficient to diagnose CPU saturation.

### 🖆 CPU vs I/O Bottlenecks

| Observation | Possible Explanation |
|---|---|
| High CPU usage, low I/O wait | CPU-intensive workload |
| Low CPU usage, high I/O wait | Storage bottleneck |
| High load, low CPU usage | Tasks waiting for I/O or other resources |
| High system CPU usage | Kernel operations or excessive system calls |
| High steal time | Hypervisor CPU contention |

# 🗁 CPU Scheduling and Monitoring

CPU scheduling determines which process or thread receives processor time.

Monitoring scheduling behavior helps identify contention and execution delays.

### 🖆 Process Priority

Linux uses scheduling policies and priority values to determine task execution behavior.

Inspect process scheduling information:

```bash
ps -eo pid,ni,pri,cls,comm
```

Important fields:

| Field | Description |
|---|---|
| PID | Process identifier |
| NI | Nice value |
| PRI | Scheduling priority |
| CLS | Scheduling class |
| COMMAND | Process name |

### 🖆 Nice Values

Nice values influence the relative scheduling priority of normal scheduling tasks.

The usual nice-value range is:

```text
-20 = Higher priority
  0 = Default priority
 19 = Lower priority
```

Run a command with a lower priority:

```bash
nice -n 10 command
```

Change the priority of an existing process:

```bash
renice 10 -p 1234
```

Changing a process to a higher priority generally requires elevated privileges.

### 🖆 CPU Affinity

CPU affinity controls which logical CPUs a process is allowed to execute on.

Inspect a process's allowed CPUs:

```bash
taskset -cp 1234
```

Start a process on selected CPUs:

```bash
taskset -c 0,1 command
```

CPU affinity is useful for performance analysis and workload isolation, but restricting CPU placement without understanding the workload can reduce performance.

# 🗁 CPU Monitoring in Virtual Machines

Virtual machines use virtual CPUs, commonly called vCPUs.

A hypervisor schedules vCPUs onto available physical CPU resources.

### 🖆 vCPU Utilization

Guest operating systems report CPU utilization based on their visible virtual processors.

However, guest CPU utilization does not always represent the complete physical CPU resource situation.

The hypervisor may experience contention even when a guest does not report full utilization.

### 🖆 CPU Steal Time

CPU steal time represents time when a virtual CPU is ready to execute but the hypervisor schedules other work instead.

High steal time can indicate CPU contention on the host.

In Linux, inspect steal time using:

```bash
mpstat -P ALL 1
```

or:

```bash
top
```

### 🖆 Host and Guest Monitoring

Effective virtual machine monitoring should include both host and guest metrics.

| Host Metric | Guest Metric |
|---|---|
| Physical CPU utilization | Guest CPU utilization |
| vCPU scheduling contention | CPU steal time |
| Host load average | Guest load average |
| CPU frequency | Visible guest CPU information |
| Host temperature | Guest-visible thermal information, when supported |

A virtual machine may perform poorly because of host-level resource contention rather than a problem inside the guest operating system.

# 🗁 CPU Monitoring with Prometheus

Prometheus can collect CPU metrics through Node Exporter.

### 🖆 Node Exporter

Node Exporter exposes Linux system metrics in a format that Prometheus can scrape.

It provides metrics for:

* CPU.
* Memory.
* Filesystems.
* Network interfaces.
* Disk activity.
* System information.

A commonly used CPU metric is:

```text
node_cpu_seconds_total
```

This counter records accumulated CPU time by CPU and execution mode.

### 🖆 Calculate CPU Utilization

PromQL can calculate CPU utilization from idle time.

Example:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

This calculates the average non-idle CPU percentage across logical CPUs for each instance.

For a more detailed CPU breakdown:

```promql
rate(node_cpu_seconds_total[5m])
```

### 🖆 Monitor CPU Usage by Mode

User CPU time:

```promql
rate(node_cpu_seconds_total{mode="user"}[5m])
```

System CPU time:

```promql
rate(node_cpu_seconds_total{mode="system"}[5m])
```

I/O wait time:

```promql
rate(node_cpu_seconds_total{mode="iowait"}[5m])
```

Steal time:

```promql
rate(node_cpu_seconds_total{mode="steal"}[5m])
```

These metrics can be visualized in Grafana dashboards.

# 🗁 CPU Monitoring Best Practices

* Monitor CPU utilization across all logical processors.
* Track load average alongside utilization.
* Monitor CPU steal time in virtualized environments.
* Identify processes consuming excessive CPU resources.
* Monitor CPU temperature and frequency when relevant.
* Establish normal performance baselines.
* Investigate sustained utilization rather than isolated spikes.
* Correlate CPU metrics with memory, disk, and network metrics.
* Track application latency alongside infrastructure metrics.
* Configure alerts based on workload-specific thresholds.
* Avoid assuming that high load average always means CPU saturation.
* Monitor both host and guest CPU resources in virtual environments.

# 🗁 Practical Labs

### 🖆 Lab: Inspect CPU Information

Objective: Identify processor topology and available logical CPUs.

Commands:

```bash
lscpu
```

```bash
nproc
```

```bash
cat /proc/cpuinfo
```

Tasks:

* Identify the CPU architecture.
* Record the processor model.
* Identify physical cores.
* Identify logical CPUs.
* Inspect CPU virtualization support.

### 🖆 Lab: Monitor CPU Utilization

Objective: Observe CPU utilization over time.

Install monitoring tools:

```bash
sudo apt install sysstat htop
```

Run:

```bash
mpstat -P ALL 1
```

In another terminal:

```bash
htop
```

Tasks:

* Observe per-CPU utilization.
* Identify user and system CPU time.
* Observe idle time.
* Compare CPU usage across logical CPUs.

### 🖆 Lab: Generate CPU Workload

Objective: Observe processor behavior under a controlled workload.

Install stress-ng:

```bash
sudo apt install stress-ng
```

Generate CPU load using two workers:

```bash
stress-ng --cpu 2 --timeout 60s
```

Monitor activity:

```bash
top
```

```bash
mpstat -P ALL 1
```

Tasks:

* Observe CPU utilization before the test.
* Start the workload.
* Identify which CPUs are active.
* Observe the change in load average.
* Monitor the system after the workload ends.

### 🖆 Lab: Identify CPU-Intensive Processes

Objective: Find processes consuming the most processor time.

Run:

```bash
ps aux --sort=-%cpu | head -10
```

Monitor process activity:

```bash
pidstat -u 1
```

Tasks:

* Identify the highest CPU-consuming process.
* Record its PID.
* Observe CPU usage over time.
* Investigate the process command.
* Determine whether its CPU usage is expected.

### 🖆 Lab: Analyze Load Average

Objective: Understand system load behavior.

Run:

```bash
uptime
```

```bash
cat /proc/loadavg
```

```bash
nproc
```

Tasks:

* Record the one-minute load average.
* Record the five-minute load average.
* Record the fifteen-minute load average.
* Compare load average with logical CPU count.
* Explain why load average alone cannot prove CPU saturation.

# 🗁 Summary

CPU monitoring helps administrators understand processor utilization, scheduling behavior, workload distribution, and performance limitations.

Important concepts include:

* CPU utilization and execution modes.
* Physical cores and logical CPUs.
* Load average.
* CPU frequency and temperature.
* Context switching and interrupts.
* CPU bottleneck analysis.
* Scheduling priority and CPU affinity.
* Virtual CPU and steal-time monitoring.
* Prometheus CPU metrics.

Effective CPU monitoring combines multiple measurements to identify the actual source of performance problems rather than relying on a single utilization percentage.
