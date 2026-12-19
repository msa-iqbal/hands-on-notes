# Performance Monitoring

Performance monitoring is the process of measuring, analyzing, and tracking operating system resource utilization and application behavior.

It helps administrators understand how efficiently a system operates, identify performance bottlenecks, detect resource exhaustion, and maintain predictable system performance.

Operating system performance depends on several interconnected resources, including CPU, memory, storage, network interfaces, processes, and kernel subsystems.

# 🗁 Performance Monitoring Fundamentals

### 🖆 What Is Performance Monitoring?

Performance monitoring collects system metrics and analyzes them to evaluate operating system performance.

Common monitoring areas include:

* CPU utilization.
* Memory utilization.
* Swap activity.
* Disk I/O performance.
* Network throughput.
* Process activity.
* System load.
* Context switching.
* Interrupt activity.
* System latency.
* Resource saturation.
* Application response time.

### 🖆 Performance Monitoring Architecture

```mermaid
flowchart TD
    A[Operating System] --> B[Resource Monitoring]
    B --> C[CPU Metrics]
    B --> D[Memory Metrics]
    B --> E[Storage Metrics]
    B --> F[Network Metrics]
    B --> G[Process Metrics]
    C --> H[Performance Analysis]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Dashboards and Reports]
    I --> J[Alerts and Optimization]
```

### 🖆 Performance Metrics

A performance metric is a measurable value representing a particular aspect of system behavior.

| Metric | Description |
|---|---|
| CPU utilization | Percentage of processor capacity being used |
| Load average | Average number of tasks running or waiting for CPU and uninterruptible resources |
| Memory utilization | Amount of physical memory consumed |
| Swap activity | Memory transferred between RAM and swap |
| Disk throughput | Amount of data transferred per second |
| Disk IOPS | Number of storage operations per second |
| Disk latency | Time required to complete storage operations |
| Network throughput | Amount of network data transferred per second |
| Packet loss | Percentage of packets that fail to reach their destination |
| Context switches | Changes between scheduled execution contexts |

# 🗁 CPU Performance Monitoring

CPU monitoring measures processor activity and helps identify CPU-related bottlenecks.

### 🖆 CPU Utilization

CPU utilization represents the percentage of processor time spent performing different activities.

Common CPU modes include:

| Mode | Description |
|---|---|
| user | Executing application code |
| system | Executing kernel code |
| nice | Executing lower-priority user processes |
| idle | CPU has no runnable work |
| iowait | CPU is idle while outstanding I/O operations exist |
| irq | Handling hardware interrupts |
| softirq | Handling software interrupts |
| steal | Time taken by the hypervisor from a virtual CPU |

### 🖆 Monitor CPU Usage with top

```bash
top
```

The CPU summary displays the distribution of processor time.

Press `1` to display individual CPU statistics.

### 🖆 Monitor CPU Usage with mpstat

Install:

```bash
sudo apt install sysstat
```

Display CPU statistics:

```bash
mpstat
```

Display individual processor statistics:

```bash
mpstat -P ALL 1
```

This helps identify whether a particular CPU is more heavily utilized than others.

### 🖆 Monitor CPU Usage with pidstat

```bash
pidstat -u 1
```

Display CPU usage for a specific process:

```bash
pidstat -u -p 1234 1
```

### 🖆 Monitor CPU Frequency

Inspect CPU frequency information:

```bash
lscpu
```

Inspect available frequency information through sysfs:

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq
```

The availability of these files depends on the CPU driver and power-management configuration.

### 🖆 CPU Saturation

CPU saturation occurs when runnable tasks compete for available processor time.

Possible indicators include:

* Sustained high CPU utilization.
* Increasing run queue length.
* Elevated load average.
* Increased application response time.
* CPU scheduling delays.

High CPU utilization alone does not necessarily indicate a performance problem. It must be evaluated against workload requirements and response-time expectations.

# 🗁 Load Average Monitoring

Load average represents the average number of tasks that are running or waiting in uninterruptible sleep.

It is commonly displayed over three time intervals:

* 1 minute.
* 5 minutes.
* 15 minutes.

### 🖆 Check Load Average

```bash
uptime
```

Another method:

```bash
cat /proc/loadavg
```

Example:

```text
2.15 1.80 1.45 3/250 18420
```

Interpretation:

| Value | Description |
|---|---|
| 2.15 | 1-minute load average |
| 1.80 | 5-minute load average |
| 1.45 | 15-minute load average |
| 3 | Currently runnable or running tasks |
| 250 | Total tasks represented in the process count |
| 18420 | Most recently allocated process ID |

### 🖆 Understand Load Average

Load average is not a direct measurement of CPU utilization.

It includes tasks that are:

* Running.
* Ready to run.
* Waiting in uninterruptible sleep, commonly for I/O.

For a system with multiple CPU cores, load average should be interpreted relative to available processing capacity.

For example:

```text
Load average: 4.0
Available CPU cores: 4
```

A load average of 4 does not automatically mean the system is fully saturated. Additional CPU, I/O, and scheduler metrics are needed to understand the workload.

### 🖆 Inspect CPU Count

```bash
nproc
```

Display detailed processor information:

```bash
lscpu
```

# 🗁 Memory Performance Monitoring

Memory monitoring evaluates physical memory usage, available memory, caching, swapping, and memory pressure.

### 🖆 Monitor Memory Usage

```bash
free -h
```

Display detailed memory information:

```bash
cat /proc/meminfo
```

Important fields include:

* MemTotal.
* MemFree.
* MemAvailable.
* Buffers.
* Cached.
* SwapTotal.
* SwapFree.

### 🖆 Monitor Swap Activity

```bash
swapon --show
```

Display swap statistics:

```bash
vmstat 1
```

Important fields:

| Field | Description |
|---|---|
| si | Memory swapped in per second |
| so | Memory swapped out per second |
| swpd | Current amount of used swap |
| free | Available free memory |
| buff | Buffer memory |
| cache | Cache memory |

Sustained swap activity combined with low available memory can indicate memory pressure.

### 🖆 Monitor Memory Pressure

Linux provides Pressure Stall Information (PSI) for measuring resource contention.

Inspect memory pressure:

```bash
cat /proc/pressure/memory
```

Inspect CPU pressure:

```bash
cat /proc/pressure/cpu
```

Inspect I/O pressure:

```bash
cat /proc/pressure/io
```

PSI reports how much time tasks spend stalled because of resource contention.

The `some` metric represents time during which at least some tasks were stalled.

The `full` metric represents time during which all non-idle tasks were stalled simultaneously. Its availability and interpretation depend on the resource and kernel configuration.

# 🗁 Storage Performance Monitoring

Storage performance monitoring evaluates disk throughput, IOPS, latency, and queue behavior.

### 🖆 Monitor Disk I/O

```bash
iostat -xz 1
```

Important metrics include:

* Read operations per second.
* Write operations per second.
* Read throughput.
* Write throughput.
* Average request latency.
* Average queue size.
* Device utilization.

### 🖆 Monitor Disk Latency

Inspect the `await` field in:

```bash
iostat -xz 1
```

It represents average time spent completing I/O requests, including time spent waiting in the queue.

### 🖆 Monitor Disk Activity by Process

```bash
sudo iotop
```

Display accumulated I/O:

```bash
sudo iotop -a
```

### 🖆 Monitor Disk Throughput

```bash
sar -d 1
```

For more detailed device statistics:

```bash
iostat -dx 1
```

Storage performance should be evaluated against workload characteristics. Sequential transfers, random I/O, and small synchronous writes have different performance requirements.

# 🗁 Network Performance Monitoring

Network performance monitoring measures bandwidth, latency, packet loss, interface errors, and connection behavior.

### 🖆 Monitor Network Traffic

```bash
sar -n DEV 1
```

Display interface statistics:

```bash
ip -s link
```

### 🖆 Monitor Network Connections

```bash
ss -s
```

Display TCP connections:

```bash
ss -tan
```

### 🖆 Measure Network Latency

```bash
ping -c 10 8.8.8.8
```

### 🖆 Analyze Network Routes

```bash
mtr -r -c 20 example.com
```

### 🖆 Identify Bandwidth Consumers

```bash
sudo iftop
```

Identify processes using network bandwidth:

```bash
sudo nethogs
```

# 🗁 Process Performance Monitoring

Process monitoring identifies which applications consume system resources.

### 🖆 Identify CPU-Intensive Processes

```bash
ps aux --sort=-%cpu | head -10
```

### 🖆 Identify Memory-Intensive Processes

```bash
ps aux --sort=-%mem | head -10
```

### 🖆 Monitor Process Activity

```bash
pidstat 1
```

Display process CPU statistics:

```bash
pidstat -u 1
```

Display process memory statistics:

```bash
pidstat -r 1
```

Display process I/O statistics:

```bash
pidstat -d 1
```

### 🖆 Inspect Process Scheduling

```bash
ps -eo pid,ni,pri,stat,comm
```

Inspect a process scheduling policy:

```bash
chrt -p 1234
```

# 🗁 System Performance Monitoring Tools

Linux provides several tools for observing system performance.

### 🖆 top

```bash
top
```

Provides real-time information about:

* CPU utilization.
* Memory utilization.
* Load average.
* Running processes.
* Process priorities.
* System task counts.

### 🖆 htop

```bash
htop
```

Provides an interactive interface for inspecting processes and system resources.

### 🖆 vmstat

```bash
vmstat 1
```

Provides information about:

* Processes.
* Memory.
* Swap.
* Block I/O.
* CPU utilization.

### 🖆 iostat

```bash
iostat -xz 1
```

Provides detailed storage performance statistics.

### 🖆 mpstat

```bash
mpstat -P ALL 1
```

Provides per-CPU utilization statistics.

### 🖆 pidstat

```bash
pidstat 1
```

Provides per-process resource statistics.

### 🖆 sar

```bash
sar -u 1
```

Provides CPU activity reports.

Display memory statistics:

```bash
sar -r 1
```

Display storage statistics:

```bash
sar -d 1
```

Display network statistics:

```bash
sar -n DEV 1
```

### 🖆 perf

`perf` is a Linux performance-analysis tool that uses kernel performance events.

Install:

```bash
sudo apt install linux-perf
```

Display available events:

```bash
perf list
```

Record system-wide performance activity:

```bash
sudo perf record -a -- sleep 10
```

Display a performance report:

```bash
sudo perf report
```

Profile a specific process:

```bash
sudo perf record -p 1234 -- sleep 10
```

`perf` can help investigate CPU hotspots, cache behavior, scheduling, and hardware performance events.

Available events depend on the processor, kernel, permissions, and performance monitoring configuration.

### 🖆 strace

`strace` traces system calls made by a process.

Install:

```bash
sudo apt install strace
```

Trace a command:

```bash
strace ls
```

Attach to an existing process:

```bash
sudo strace -p 1234
```

Measure system call execution time:

```bash
sudo strace -T -p 1234
```

This can reveal excessive system calls, slow system interactions, and unexpected application behavior.

# 🗁 Context Switching and Interrupt Monitoring

Context switching and interrupts are important aspects of operating system performance.

### 🖆 Context Switching

A context switch occurs when the CPU stops executing one task and switches to another.

Context switches are necessary for multitasking, but excessive switching can introduce overhead.

Display context-switch statistics:

```bash
vmstat 1
```

The `cs` field reports context switches per second.

Inspect cumulative system statistics:

```bash
grep ctxt /proc/stat
```

### 🖆 Interrupt Monitoring

Interrupts notify the CPU that an event requires attention.

Examples include:

* Network packet reception.
* Storage device operations.
* Hardware timer events.
* Device controller activity.

Inspect interrupt counts:

```bash
cat /proc/interrupts
```

Inspect soft interrupt statistics:

```bash
cat /proc/softirqs
```

Monitor interrupt statistics:

```bash
watch -n 1 cat /proc/interrupts
```

High interrupt activity can be normal for busy systems. It should be correlated with workload and CPU usage.

# 🗁 Performance Bottleneck Analysis

A performance bottleneck occurs when a resource limits overall system or application performance.

### 🖆 CPU Bottleneck

Possible indicators:

* Sustained high CPU utilization.
* High runnable task count.
* CPU scheduling delays.
* Increased application response time.

Useful tools:

```bash
top
mpstat -P ALL 1
pidstat -u 1
```

### 🖆 Memory Bottleneck

Possible indicators:

* Low available memory.
* Sustained swap activity.
* High memory pressure.
* Out-of-memory events.
* Application allocation failures.

Useful tools:

```bash
free -h
vmstat 1
cat /proc/pressure/memory
```

### 🖆 Storage Bottleneck

Possible indicators:

* High storage latency.
* Sustained I/O queue growth.
* Storage throughput limitations.
* Repeated device errors.
* High I/O pressure.

Useful tools:

```bash
iostat -xz 1
iotop
cat /proc/pressure/io
```

### 🖆 Network Bottleneck

Possible indicators:

* High network latency.
* Packet loss.
* Interface errors.
* Bandwidth saturation.
* Connection retransmissions.

Useful tools:

```bash
sar -n DEV 1
ss -s
mtr -r -c 20 example.com
```

### 🖆 Application Bottleneck

Possible indicators:

* Slow response times.
* Excessive system calls.
* Thread contention.
* Resource leaks.
* Repeated service restarts.

Useful tools:

```bash
pidstat 1
strace -p 1234
lsof -p 1234
```

# 🗁 Performance Monitoring with Prometheus

Prometheus collects time-series metrics that can be analyzed and visualized through monitoring dashboards.

Node Exporter exposes Linux system metrics.

### 🖆 CPU Utilization

Calculate overall non-idle CPU utilization:

```promql
100 * (
  1 -
  avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

### 🖆 Memory Utilization

Calculate memory utilization using available memory:

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

### 🖆 Swap Usage

```promql
node_memory_SwapTotal_bytes - node_memory_SwapFree_bytes
```

### 🖆 Load Average

Display the 1-minute load average:

```promql
node_load1
```

Display the 5-minute load average:

```promql
node_load5
```

Display the 15-minute load average:

```promql
node_load15
```

### 🖆 Disk Read Throughput

```promql
rate(node_disk_read_bytes_total[5m])
```

### 🖆 Disk Write Throughput

```promql
rate(node_disk_written_bytes_total[5m])
```

### 🖆 Network Receive Throughput

```promql
rate(node_network_receive_bytes_total[5m]) * 8
```

### 🖆 Network Transmit Throughput

```promql
rate(node_network_transmit_bytes_total[5m]) * 8
```

### 🖆 Context Switching

```promql
rate(node_context_switches_total[5m])
```

### 🖆 Interrupt Activity

```promql
rate(node_intr_total[5m])
```

These metrics can be used to build dashboards that correlate CPU, memory, storage, and network performance.

# 🗁 Performance Monitoring with Grafana

Grafana visualizes metrics collected from monitoring systems such as Prometheus.

### 🖆 Dashboard Components

A system performance dashboard commonly includes:

* CPU utilization.
* CPU load average.
* Memory usage.
* Swap activity.
* Disk throughput.
* Disk latency.
* Network bandwidth.
* Network packet errors.
* Process activity.
* System uptime.

### 🖆 Dashboard Design

A useful dashboard should:

* Display important metrics prominently.
* Include appropriate time ranges.
* Show historical trends.
* Use consistent measurement units.
* Distinguish normal and abnormal behavior.
* Provide enough context for investigation.
* Avoid unnecessary or redundant panels.

### 🖆 Performance Correlation

Performance metrics should be analyzed together.

For example:

```mermaid
flowchart TD
    A[Application Response Time Increases] --> B[Inspect CPU]
    B --> C[Inspect Memory]
    C --> D[Inspect Storage I/O]
    D --> E[Inspect Network]
    E --> F[Identify Limiting Resource]
    F --> G[Investigate Root Cause]
```

A high CPU value may be related to increased application traffic, while high storage latency may cause processes to wait and increase application response time.

Correlating metrics provides better diagnostic evidence than examining individual values in isolation.

# 🗁 Performance Alerting

Performance alerting identifies abnormal resource behavior and notifies administrators.

### 🖆 CPU Alerts

Monitor:

* Sustained high CPU utilization.
* Abnormal load average.
* High CPU pressure.
* Unexpected CPU spikes.

### 🖆 Memory Alerts

Monitor:

* Low available memory.
* Sustained swap activity.
* High memory pressure.
* Out-of-memory events.

### 🖆 Storage Alerts

Monitor:

* High I/O latency.
* High storage pressure.
* Low filesystem capacity.
* Increasing disk errors.

### 🖆 Network Alerts

Monitor:

* High bandwidth utilization.
* Packet loss.
* Interface errors.
* Increased latency.
* Unexpected connection growth.

### 🖆 Service Alerts

Monitor:

* Application response time.
* Service availability.
* Repeated restarts.
* Resource consumption.
* Failed health checks.

Alert thresholds should be based on workload characteristics, historical baselines, and service-level objectives.

# 🗁 Performance Baselines

A performance baseline represents normal system behavior under expected workload conditions.

Baselines provide a reference for identifying abnormal performance.

### 🖆 Why Baselines Matter

Without a baseline, it can be difficult to determine whether a metric represents normal activity or a performance problem.

For example, 80% CPU utilization might be normal for a batch-processing server but problematic for an interactive application server.

### 🖆 Establishing a Baseline

Collect metrics during:

* Normal operating hours.
* Peak traffic periods.
* Background maintenance.
* Scheduled backups.
* Application deployments.
* Expected workload spikes.

### 🖆 Important Baseline Metrics

| Category | Metrics |
|---|---|
| CPU | Utilization, load average, run queue |
| Memory | Available memory, swap activity, pressure |
| Storage | Throughput, IOPS, latency, queue depth |
| Network | Bandwidth, latency, packet loss |
| Processes | CPU, memory, threads, process count |
| Services | Response time, availability, restart frequency |

# 🗁 Performance Troubleshooting Methodology

A structured troubleshooting process reduces unnecessary changes and helps identify root causes.

### 🖆 Step: Define the Problem

Determine:

* Which application is affected?
* When did the problem begin?
* Is the issue continuous or intermittent?
* Which users or services are affected?
* What changed before the problem appeared?

### 🖆 Step: Collect System Metrics

Inspect CPU:

```bash
mpstat -P ALL 1
```

Inspect memory:

```bash
free -h
```

Inspect storage:

```bash
iostat -xz 1
```

Inspect network:

```bash
sar -n DEV 1
```

Inspect processes:

```bash
top
```

### 🖆 Step: Identify the Bottleneck

Compare collected metrics against established baselines.

Determine whether the problem is related to:

* CPU saturation.
* Memory pressure.
* Storage latency.
* Network congestion.
* Application behavior.
* Resource limits.

### 🖆 Step: Investigate the Root Cause

Inspect the relevant process, service, logs, configuration, and resource activity.

Avoid making changes before collecting enough evidence.

### 🖆 Step: Apply a Correction

Examples include:

* Optimizing application code.
* Reducing unnecessary background processes.
* Increasing available resources.
* Correcting storage configuration.
* Resolving network problems.
* Adjusting service resource limits.

### 🖆 Step: Verify the Result

Repeat the same measurements and compare the results with the original baseline.

Confirm that the change improves performance without introducing additional problems.

# 🗁 Performance Monitoring Best Practices

* Establish system performance baselines.
* Monitor CPU, memory, storage, and network together.
* Track performance trends over time.
* Monitor resource pressure and saturation.
* Identify resource-intensive processes.
* Correlate application response time with system metrics.
* Configure meaningful performance alerts.
* Collect metrics during normal and peak workloads.
* Monitor virtual machine resource contention.
* Review kernel and application logs.
* Measure before and after optimization.
* Document performance incidents and corrective actions.

# 🗁 Practical Labs

### 🖆 Lab: Monitor Overall System Performance

Objective: Understand system-wide resource utilization.

Run:

```bash
top
```

Inspect system load:

```bash
uptime
```

Inspect CPU information:

```bash
mpstat -P ALL 1
```

Tasks:

* Record CPU utilization.
* Record load average.
* Identify running processes.
* Compare CPU usage across available processors.

### 🖆 Lab: Analyze Memory Pressure

Objective: Understand memory utilization and swapping.

Run:

```bash
free -h
```

Monitor virtual memory:

```bash
vmstat 1
```

Inspect memory pressure:

```bash
cat /proc/pressure/memory
```

Tasks:

* Record available memory.
* Inspect swap usage.
* Observe swap activity.
* Explain how memory pressure affects application performance.

### 🖆 Lab: Analyze Storage Performance

Objective: Monitor storage latency and throughput.

Run:

```bash
iostat -xz 1
```

Inspect process I/O:

```bash
pidstat -d 1
```

Inspect I/O pressure:

```bash
cat /proc/pressure/io
```

Tasks:

* Record read and write throughput.
* Inspect average I/O latency.
* Observe queue size.
* Identify processes generating storage activity.

### 🖆 Lab: Analyze Network Performance

Objective: Monitor bandwidth and connectivity.

Run:

```bash
sar -n DEV 1
```

Inspect interface statistics:

```bash
ip -s link
```

Test connectivity:

```bash
ping -c 10 8.8.8.8
```

Tasks:

* Record incoming and outgoing traffic.
* Inspect interface errors.
* Measure round-trip latency.
* Identify possible packet loss.

### 🖆 Lab: Profile CPU Activity

Objective: Explore Linux performance profiling.

Install:

```bash
sudo apt install linux-perf
```

Inspect available events:

```bash
perf list
```

Record system activity:

```bash
sudo perf record -a -- sleep 10
```

Generate a report:

```bash
sudo perf report
```

Tasks:

* Inspect recorded performance events.
* Identify CPU hotspots when symbols are available.
* Explain the purpose of performance profiling.
* Compare profiling with basic CPU utilization monitoring.

### 🖆 Lab: Inspect System Calls

Objective: Understand application interactions with the kernel.

Install:

```bash
sudo apt install strace
```

Trace a command:

```bash
strace ls
```

Trace an existing process:

```bash
sudo strace -p 1234
```

Tasks:

* Observe system calls.
* Identify file-related operations.
* Inspect system call execution time.
* Explain how system call tracing helps diagnose performance problems.

### 🖆 Lab: Build a Performance Monitoring Dashboard

Objective: Understand centralized system performance monitoring.

Set up the following components:

* Prometheus.
* Node Exporter.
* Grafana.

Collect metrics for:

* CPU utilization.
* Load average.
* Available memory.
* Swap activity.
* Disk throughput.
* Network throughput.
* Context switches.

Tasks:

* Configure Prometheus scraping.
* Connect Grafana to Prometheus.
* Create CPU and memory panels.
* Create storage and network panels.
* Observe metrics over time.
* Define suitable alert conditions.

# 🗁 Summary

Performance monitoring provides a comprehensive view of operating system resource utilization and application behavior.

Important concepts include:

* CPU utilization and load average.
* Memory pressure and swap activity.
* Storage throughput, IOPS, and latency.
* Network throughput and packet loss.
* Process resource consumption.
* Context switching and interrupt activity.
* Linux performance monitoring tools.
* Performance bottleneck analysis.
* Prometheus and Grafana monitoring.
* Performance baselines and alerting.
* Structured performance troubleshooting.

Effective performance monitoring helps administrators identify bottlenecks, understand system behavior, optimize resource utilization, and maintain reliable operating system performance.
