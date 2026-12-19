# Process Monitoring

Process monitoring is the practice of observing running processes, their resource consumption, execution states, and system activity.

An operating system manages multiple processes simultaneously. Each process consumes resources such as CPU time, memory, file descriptors, and network connections.

Process monitoring helps administrators identify resource-intensive applications, detect abnormal behavior, investigate performance problems, and maintain system stability.

# 🗁 Process Monitoring Fundamentals

### 🖆 What Is Process Monitoring?

Process monitoring collects and analyzes information about running processes and their resource usage.

Common monitoring areas include:

* Process identification.
* Process state.
* CPU utilization.
* Memory consumption.
* Process priority.
* Thread activity.
* Parent-child relationships.
* Open file descriptors.
* Network connections.
* Process execution time.
* Resource limits.
* Process failures.

### 🖆 Process Monitoring Architecture

```mermaid
flowchart TD
    A[Operating System Kernel] --> B[Process Management]
    B --> C[Process Information]
    B --> D[Resource Accounting]
    C --> E[Monitoring Tools]
    D --> E
    E --> F[Metrics and Reports]
    F --> G[Alerts and Troubleshooting]
```

# 🗁 Process Identification

Every process has an identifier assigned by the operating system.

### 🖆 Process ID

A Process ID (PID) uniquely identifies a process while it exists.

Display running processes:

```bash
ps aux
```

Find a process by name:

```bash
pgrep nginx
```

Display process information:

```bash
ps -p 1234 -o pid,ppid,user,stat,comm
```

### 🖆 Parent Process ID

A Parent Process ID (PPID) identifies the process that created another process.

Display process hierarchy:

```bash
ps -ef --forest
```

Inspect a process:

```bash
ps -o pid,ppid,cmd -p 1234
```

### 🖆 Process User and Group

A process runs with user and group credentials that determine its access permissions.

Display process ownership:

```bash
ps -eo pid,user,group,comm
```

Inspect a specific process:

```bash
ps -p 1234 -o pid,euid,egid,user,group,cmd
```

# 🗁 Process Listing and Inspection

Linux provides several commands for inspecting running processes.

### 🖆 ps

The `ps` command displays process information.

Display all processes:

```bash
ps aux
```

Display processes in full format:

```bash
ps -ef
```

Display a process tree:

```bash
ps -ejH
```

Display selected columns:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,comm
```

Important columns:

| Column | Description |
|---|---|
| PID | Process identifier |
| PPID | Parent process identifier |
| USER | Process owner |
| %CPU | CPU utilization |
| %MEM | Memory utilization |
| STAT | Process state |
| COMMAND | Executed command |

### 🖆 pgrep

`pgrep` searches for processes by name or other attributes.

Find processes:

```bash
pgrep nginx
```

Display process names:

```bash
pgrep -a nginx
```

Search using a full command line:

```bash
pgrep -af node
```

### 🖆 pidof

`pidof` retrieves process IDs associated with a program name.

```bash
pidof nginx
```

### 🖆 pstree

`pstree` displays processes in a hierarchical tree.

Install:

```bash
sudo apt install psmisc
```

Display the process tree:

```bash
pstree
```

Display process IDs:

```bash
pstree -p
```

Display a specific user's processes:

```bash
pstree -u
```

# 🗁 CPU Monitoring

CPU monitoring measures how much processor time processes consume.

### 🖆 Process CPU Utilization

Display CPU usage by process:

```bash
ps -eo pid,comm,%cpu --sort=-%cpu | head
```

Display detailed process information:

```bash
top
```

The `%CPU` value represents processor utilization according to the reporting tool's conventions. On multicore systems, some tools can report values above 100% for processes using multiple CPU cores.

### 🖆 Find CPU-Intensive Processes

```bash
ps aux --sort=-%cpu | head -10
```

This lists processes with the highest reported CPU utilization.

### 🖆 Monitor CPU Usage with pidstat

Install:

```bash
sudo apt install sysstat
```

Display process CPU statistics:

```bash
pidstat -u 1
```

Monitor a specific process:

```bash
pidstat -u -p 1234 1
```

Important fields include:

* `%usr`: CPU time spent in user space.
* `%system`: CPU time spent in kernel space.
* `%CPU`: Total CPU utilization attributed to the process.
* `CPU`: Processor on which the task is running.

# 🗁 Memory Monitoring

Process memory monitoring identifies how much physical and virtual memory applications consume.

### 🖆 Process Memory Usage

Display memory usage by process:

```bash
ps -eo pid,comm,%mem,rss,vsz --sort=-%mem | head
```

Important fields:

| Field | Description |
|---|---|
| %MEM | Percentage of physical memory |
| RSS | Resident Set Size, memory currently resident in RAM |
| VSZ | Virtual memory size |
| PID | Process identifier |
| COMMAND | Process command |

### 🖆 Inspect Process Memory Details

Linux exposes process memory information through `/proc`.

Inspect a process:

```bash
cat /proc/1234/status
```

Important fields include:

```text
VmPeak
VmSize
VmRSS
VmData
VmStk
VmExe
VmLib
```

Inspect memory mappings:

```bash
cat /proc/1234/maps
```

A more detailed memory mapping report is available through:

```bash
cat /proc/1234/smaps
```

### 🖆 Monitor Memory with pidstat

```bash
pidstat -r 1
```

Monitor a specific process:

```bash
pidstat -r -p 1234 1
```

### 🖆 Understand RSS and VSZ

RSS represents the physical memory currently resident for a process.

VSZ represents the process's virtual address-space size.

These values are not equivalent to the amount of memory exclusively owned by a process. Shared memory mappings can contribute to reported RSS values across multiple processes.

# 🗁 Process State Monitoring

A process can exist in different execution states.

### 🖆 Inspect Process States

Display process states:

```bash
ps -eo pid,stat,comm
```

Important Linux process states:

| State | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep, commonly waiting for I/O |
| T | Stopped or traced |
| Z | Zombie |
| I | Idle kernel thread |

### 🖆 Find Zombie Processes

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/'
```

A zombie process has terminated, but its parent has not yet collected its exit status.

### 🖆 Find Processes in Uninterruptible Sleep

```bash
ps -eo pid,stat,wchan:32,comm | awk '$2 ~ /^D/'
```

Processes in state `D` commonly wait for kernel operations such as storage I/O.

Persistent occurrences may indicate storage, filesystem, driver, or network storage problems.

### 🖆 Count Processes by State

```bash
ps -eo stat= | awk '{state=substr($1,1,1); count[state]++} END {for (state in count) print state, count[state]}'
```

This provides a quick overview of process-state distribution.

# 🗁 Real-Time Process Monitoring

Real-time monitoring continuously updates process information.

### 🖆 top

`top` displays system and process activity.

Run:

```bash
top
```

Important information includes:

* System uptime.
* Load average.
* Total processes.
* CPU utilization.
* Memory utilization.
* Swap utilization.
* Process CPU usage.
* Process memory usage.

Useful interactive keys:

| Key | Action |
|---|---|
| P | Sort by CPU usage |
| M | Sort by memory usage |
| T | Sort by accumulated CPU time |
| k | Send a signal to a process |
| r | Change process priority |
| 1 | Toggle individual CPU statistics |
| q | Quit |

### 🖆 htop

`htop` provides an interactive process-monitoring interface.

Install:

```bash
sudo apt install htop
```

Run:

```bash
htop
```

Features include:

* Interactive process selection.
* CPU and memory visualization.
* Process-tree display.
* Sorting and filtering.
* Process termination.
* Priority adjustment.

### 🖆 btop

`btop` provides an interactive resource-monitoring interface.

Install:

```bash
sudo apt install btop
```

Run:

```bash
btop
```

It displays process information alongside CPU, memory, disk, and network activity.

# 🗁 Thread Monitoring

A thread is an execution unit within a process.

A process can contain multiple threads that share its address space and many other process resources.

### 🖆 Display Process Threads

```bash
ps -T -p 1234
```

Display thread information:

```bash
ps -eLf
```

### 🖆 Monitor Threads with top

Run:

```bash
top -H
```

Display threads belonging to a specific process:

```bash
top -H -p 1234
```

### 🖆 Inspect Thread Information in proc

```bash
ls /proc/1234/task/
```

Each directory represents a thread ID associated with the process.

### 🖆 Count Process Threads

```bash
grep Threads /proc/1234/status
```

Thread monitoring helps identify excessive thread creation, concurrency problems, and resource consumption.

# 🗁 Process I/O Monitoring

Process I/O monitoring identifies applications reading from or writing to storage.

### 🖆 Monitor Process Disk I/O

```bash
pidstat -d 1
```

Monitor a specific process:

```bash
pidstat -d -p 1234 1
```

### 🖆 Inspect Process I/O Statistics

```bash
cat /proc/1234/io
```

Important fields include:

| Field | Description |
|---|---|
| rchar | Bytes returned by read-related system calls |
| wchar | Bytes returned by write-related system calls |
| syscr | Number of read-related system calls |
| syscw | Number of write-related system calls |
| read_bytes | Bytes fetched from storage |
| write_bytes | Bytes sent to storage |
| cancelled_write_bytes | Bytes whose previously accounted write activity was canceled |

These counters have different meanings. For example, `rchar` includes data read through cached files, while `read_bytes` tracks storage-level read activity attributed to the process.

# 🗁 Open File Monitoring

Processes use file descriptors to access files, sockets, pipes, and other resources.

### 🖆 List Open Files

Install `lsof`:

```bash
sudo apt install lsof
```

Display all open files:

```bash
sudo lsof
```

Display files opened by a process:

```bash
sudo lsof -p 1234
```

Display files opened by a user:

```bash
sudo lsof -u username
```

### 🖆 Inspect Process File Descriptors

```bash
ls -l /proc/1234/fd/
```

Each entry represents an open file descriptor.

### 🖆 Find Processes Using a File

```bash
sudo lsof /var/log/syslog
```

### 🖆 Monitor File Descriptor Usage

Inspect a process's descriptor limit and usage:

```bash
grep -i 'open files' /proc/1234/limits
```

Count open descriptors:

```bash
ls /proc/1234/fd/ | wc -l
```

Excessive file descriptor usage can cause applications to fail when they reach their configured limits.

# 🗁 Process Network Monitoring

Network monitoring at the process level identifies which applications use network connections.

### 🖆 Inspect Process Network Connections

```bash
sudo lsof -i -n -P
```

Display network sockets:

```bash
sudo ss -tunap
```

Inspect a specific process:

```bash
sudo lsof -Pan -p 1234 -i
```

### 🖆 Monitor Network Usage by Process

Install:

```bash
sudo apt install nethogs
```

Run:

```bash
sudo nethogs
```

This displays network traffic associated with processes.

# 🗁 Process Priority Monitoring

Linux schedules processes according to scheduling policies and priorities.

### 🖆 Inspect Process Priority

```bash
ps -eo pid,ni,pri,cls,comm
```

Important fields:

| Field | Description |
|---|---|
| NI | Nice value |
| PRI | Scheduler priority |
| CLS | Scheduling class |
| PID | Process identifier |

### 🖆 Monitor Nice Values

Display a process's nice value:

```bash
ps -p 1234 -o pid,ni,pri,comm
```

A lower nice value generally gives a normal scheduling process a higher scheduling preference.

### 🖆 Inspect Scheduling Policy

```bash
chrt -p 1234
```

Linux supports scheduling classes such as:

* `SCHED_OTHER`
* `SCHED_BATCH`
* `SCHED_IDLE`
* `SCHED_FIFO`
* `SCHED_RR`
* `SCHED_DEADLINE`

Real-time scheduling policies have different scheduling behavior and should be monitored separately from normal time-sharing processes.

# 🗁 Process Resource Limits

Linux supports resource limits that restrict resource consumption by processes.

These limits are commonly managed through `ulimit`, shell settings, PAM configuration, and service-manager configuration.

### 🖆 Display Current Resource Limits

```bash
ulimit -a
```

Display the open file limit:

```bash
ulimit -n
```

Display the maximum number of processes available to the current user:

```bash
ulimit -u
```

### 🖆 Inspect Process Limits

```bash
cat /proc/1234/limits
```

Important limits include:

* Maximum open files.
* Maximum processes.
* Maximum stack size.
* Maximum address space.
* Maximum file size.
* Maximum locked memory.

### 🖆 Inspect systemd Service Limits

```bash
systemctl show nginx -p LimitNOFILE -p TasksMax
```

These settings help identify whether an application is constrained by operating system resource limits.

# 🗁 Process Monitoring with systemd

`systemd` manages services and provides resource information for service units.

### 🖆 Inspect Service Processes

```bash
systemctl status nginx
```

Display service properties:

```bash
systemctl show nginx
```

Display the process tree for a service:

```bash
systemd-cgls
```

### 🖆 Monitor Service Resource Usage

```bash
systemd-cgtop
```

This displays resource consumption by systemd control groups.

Depending on the system and available accounting configuration, it can show CPU, memory, and I/O information.

### 🖆 Inspect Service Control Group

```bash
systemctl show nginx -p ControlGroup
```

Control groups provide a mechanism for grouping processes and applying resource accounting and limits.

# 🗁 Process Monitoring with Prometheus

Prometheus can collect process-related information through Node Exporter and specialized exporters.

Node Exporter primarily exposes system-wide metrics rather than detailed metrics for every individual process.

For application-specific process monitoring, use suitable process exporters or application instrumentation.

### 🖆 Monitor System Process Count

Node Exporter exposes:

```promql
node_procs_running
```

This reports the number of processes in runnable states.

Display blocked processes:

```promql
node_procs_blocked
```

This reports the number of processes blocked on I/O.

### 🖆 Monitor CPU Utilization by Mode

```promql
rate(node_cpu_seconds_total[5m])
```

This provides CPU time rates grouped by CPU and mode.

### 🖆 Monitor Memory Usage

```promql
node_memory_MemAvailable_bytes
```

This reports estimated memory available for starting new applications without swapping.

### 🖆 Monitor Application Processes

A process exporter can expose application-level metrics such as:

* Process count.
* Process CPU usage.
* Process memory usage.
* Process start time.

Example query for a compatible process exporter:

```promql
namedprocess_namegroup_cpu_seconds_total
```

The exact metric names depend on the exporter and its configuration.

# 🗁 Process Alerting

Process alerts help detect abnormal resource consumption and service failures.

### 🖆 CPU Alerts

Monitor:

* Sustained high process CPU usage.
* Unexpected CPU spikes.
* Excessive CPU time.
* Unresponsive applications.

### 🖆 Memory Alerts

Monitor:

* High process memory consumption.
* Increasing memory usage over time.
* Memory pressure.
* Out-of-memory events.

### 🖆 Process State Alerts

Monitor:

* Unexpected zombie processes.
* Excessive blocked processes.
* Unexpected process termination.
* Repeated process restarts.

### 🖆 Resource Limit Alerts

Monitor:

* File descriptor exhaustion.
* Process count limits.
* Thread count growth.
* Resource limit violations.

### 🖆 Service Availability Alerts

Monitor:

* Critical process disappearance.
* Failed service units.
* Repeated service restarts.
* Application health-check failures.

# 🗁 Process Troubleshooting

### 🖆 High CPU Usage

Identify CPU-intensive processes:

```bash
ps aux --sort=-%cpu | head -10
```

Monitor CPU activity:

```bash
top
```

Inspect per-process CPU statistics:

```bash
pidstat -u 1
```

Possible causes:

* Infinite loops.
* Excessive computation.
* High request volume.
* Background processing.
* Inefficient application code.
* Excessive thread activity.

### 🖆 High Memory Usage

Identify memory-intensive processes:

```bash
ps aux --sort=-%mem | head -10
```

Inspect memory information:

```bash
cat /proc/1234/status
```

Monitor memory continuously:

```bash
top
```

Possible causes:

* Memory leaks.
* Large in-memory datasets.
* Excessive caching.
* Memory-intensive workloads.
* Unbounded application queues.

### 🖆 Zombie Processes

Find zombie processes:

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/'
```

Identify the parent process:

```bash
ps -o pid,ppid,stat,cmd -p 1234
```

Investigate the parent application and its child-process handling.

A zombie has already terminated. Sending it a termination signal will not remove it. The parent must collect its exit status, or the process must be reparented and reaped by the system.

### 🖆 Unresponsive Processes

Inspect process state:

```bash
ps -p 1234 -o pid,stat,wchan,cmd
```

Inspect open files:

```bash
sudo lsof -p 1234
```

Inspect system calls when appropriate:

```bash
sudo strace -p 1234
```

Possible causes:

* Storage I/O delays.
* Network communication delays.
* Deadlocks.
* Resource exhaustion.
* Kernel-level waits.

### 🖆 Too Many Open Files

Inspect descriptor usage:

```bash
ls /proc/1234/fd/ | wc -l
```

Inspect limits:

```bash
cat /proc/1234/limits
```

Identify open files:

```bash
sudo lsof -p 1234
```

Possible causes:

* File descriptor leaks.
* Unclosed sockets.
* Excessive concurrent connections.
* Incorrect application resource management.

### 🖆 Process Keeps Restarting

Inspect service status:

```bash
systemctl status nginx
```

Inspect service logs:

```bash
journalctl -u nginx -n 100
```

Inspect recent restart events:

```bash
journalctl -u nginx --since "1 hour ago"
```

Possible causes:

* Application crashes.
* Invalid configuration.
* Missing dependencies.
* Resource exhaustion.
* Failed health checks.

# 🗁 Process Monitoring Best Practices

* Monitor CPU and memory consumption.
* Track process state changes.
* Identify abnormal process growth.
* Monitor thread counts.
* Inspect file descriptor usage.
* Monitor application network connections.
* Track process I/O activity.
* Monitor service restart frequency.
* Review process resource limits.
* Establish normal resource-consumption baselines.
* Use control groups for resource accounting and isolation.
* Correlate process metrics with system-wide performance metrics.
* Investigate abnormal processes before terminating them.

# 🗁 Practical Labs

### 🖆 Lab: Inspect Running Processes

Objective: Understand process identification and hierarchy.

Run:

```bash
ps aux
```

Display process hierarchy:

```bash
ps -ef --forest
```

Find a process:

```bash
pgrep -af ssh
```

Tasks:

* Identify process IDs.
* Identify parent process IDs.
* Record process owners.
* Inspect process states.
* Examine parent-child relationships.

### 🖆 Lab: Monitor CPU Usage

Objective: Identify CPU-intensive processes.

Run:

```bash
top
```

In another terminal:

```bash
pidstat -u 1
```

List CPU-intensive processes:

```bash
ps -eo pid,comm,%cpu --sort=-%cpu | head
```

Tasks:

* Identify high CPU consumers.
* Record CPU utilization.
* Observe changes over time.
* Compare system-wide and per-process statistics.

### 🖆 Lab: Monitor Process Memory

Objective: Inspect process memory consumption.

Run:

```bash
ps -eo pid,comm,%mem,rss,vsz --sort=-%mem | head
```

Inspect a process:

```bash
cat /proc/1234/status
```

Monitor memory:

```bash
pidstat -r 1
```

Tasks:

* Identify memory-intensive processes.
* Compare RSS and VSZ.
* Inspect process memory details.
* Explain why RSS is not necessarily exclusive memory usage.

### 🖆 Lab: Inspect Process Threads

Objective: Understand thread activity.

Run:

```bash
ps -T -p 1234
```

Count threads:

```bash
grep Threads /proc/1234/status
```

Inspect thread directories:

```bash
ls /proc/1234/task/
```

Tasks:

* Identify the process's threads.
* Record the thread count.
* Compare process and thread identifiers.
* Explain how threads share process resources.

### 🖆 Lab: Inspect Open File Descriptors

Objective: Monitor process file usage.

Install:

```bash
sudo apt install lsof
```

Inspect open files:

```bash
sudo lsof -p 1234
```

Count file descriptors:

```bash
ls /proc/1234/fd/ | wc -l
```

Inspect resource limits:

```bash
cat /proc/1234/limits
```

Tasks:

* Identify open files.
* Inspect open sockets.
* Record descriptor usage.
* Compare current usage with the configured limit.

### 🖆 Lab: Inspect Process I/O

Objective: Understand process-level storage activity.

Run:

```bash
pidstat -d 1
```

Inspect process I/O counters:

```bash
cat /proc/1234/io
```

Tasks:

* Record read and write activity.
* Compare process I/O counters.
* Identify processes generating storage activity.
* Explain the difference between logical read activity and storage-level reads.

### 🖆 Lab: Monitor systemd Services

Objective: Inspect service processes and resource consumption.

Run:

```bash
systemctl status nginx
```

Display service processes:

```bash
systemd-cgls
```

Monitor control groups:

```bash
systemd-cgtop
```

Tasks:

* Identify service processes.
* Inspect service control groups.
* Observe resource consumption.
* Review service status and restart history.

# 🗁 Summary

Process monitoring provides visibility into running applications, process states, CPU usage, memory consumption, threads, file descriptors, storage activity, and network connections.

Important concepts include:

* Process identification and hierarchy.
* CPU and memory monitoring.
* Process states and threads.
* File descriptor monitoring.
* Process I/O and network activity.
* Resource limits and scheduling priority.
* systemd and control-group monitoring.
* Prometheus process and system metrics.
* Process troubleshooting and alerting.

Effective process monitoring helps identify resource-intensive applications, diagnose application failures, detect abnormal behavior, and maintain operating system performance.
