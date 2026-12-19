# Process Monitoring

Process monitoring is the practice of observing, inspecting, and analyzing running processes to understand their behavior, resource consumption, performance, and operational status.

Operating systems provide process-monitoring tools that help administrators and developers identify resource bottlenecks, detect abnormal behavior, troubleshoot application failures, and maintain system stability.

# 🗁 Process Monitoring Fundamentals

### 🖆 What Is Process Monitoring?

Process monitoring involves collecting and examining information about processes during execution.

Common monitoring information includes:

* Process ID (PID).
* Parent Process ID (PPID).
* Process owner.
* Process state.
* CPU utilization.
* Memory consumption.
* Thread count.
* Open file descriptors.
* Network connections.
* Execution time.
* Process priority.

### 🖆 Why Process Monitoring Matters

Process monitoring helps administrators and developers:

* Identify CPU-intensive processes.
* Detect memory leaks.
* Investigate unresponsive applications.
* Find abnormal process termination.
* Monitor background services.
* Identify excessive process creation.
* Analyze resource contention.
* Diagnose performance problems.
* Maintain system availability.

### 🖆 Process Monitoring Workflow

```mermaid
flowchart TD
    A["Collect Process Information"] --> B["Inspect Process State"]
    B --> C["Measure Resource Usage"]
    C --> D["Analyze Process Behavior"]
    D --> E{"Abnormal Condition?"}
    E -->|"Yes"| F["Investigate and Troubleshoot"]
    E -->|"No"| G["Continue Monitoring"]
    F --> G
```

# 🗁 Process Identification

### 🖆 Process ID

A Process ID (PID) is a numeric identifier assigned to a process by the operating system.

Linux example:

```bash
ps -p 1234
```

Find the current shell PID:

```bash
echo $$
```

Find the PID of a running application:

```bash
pgrep nginx
```

### 🖆 Parent Process ID

The Parent Process ID (PPID) identifies the process that created another process.

Inspect PID and PPID:

```bash
ps -eo pid,ppid,comm
```

Inspect a particular process:

```bash
ps -p 1234 -o pid,ppid,comm
```

### 🖆 Process Owner

The process owner identifies the user account under which a process runs.

```bash
ps -eo pid,user,group,comm
```

Inspect a particular process:

```bash
ps -p 1234 -o pid,user,group,comm
```

# 🗁 Linux Process Monitoring

### 🖆 The ps Command

The `ps` command displays a snapshot of process information.

Show processes associated with the current terminal:

```bash
ps
```

Display all processes:

```bash
ps -ef
```

Display detailed process information:

```bash
ps aux
```

Display selected fields:

```bash
ps -eo pid,ppid,user,%cpu,%mem,stat,comm
```

Inspect one process:

```bash
ps -p 1234 -f
```

### 🖆 Process Filtering

Find processes by name:

```bash
pgrep nginx
```

Display matching process names:

```bash
pgrep -a nginx
```

Find processes using `ps` and `grep`:

```bash
ps aux | grep nginx
```

Find processes owned by a user:

```bash
pgrep -u www-data
```

### 🖆 Process Hierarchy

The `pstree` command displays processes in a tree structure.

```bash
pstree
```

Show process IDs:

```bash
pstree -p
```

Inspect a particular process hierarchy:

```bash
pstree -p 1234
```

The process tree helps identify parent-child relationships and process creation patterns.

# 🗁 Real-Time Process Monitoring

### 🖆 The top Command

`top` provides a continuously updated view of running processes and system resource usage.

```bash
top
```

Common interactive controls:

| Key | Action |
|---|---|
| `P` | Sort by CPU utilization |
| `M` | Sort by memory utilization |
| `N` | Sort by PID |
| `T` | Sort by accumulated CPU time |
| `k` | Send a signal to a process |
| `r` | Change process priority |
| `1` | Show individual CPU usage |
| `q` | Quit |

### 🖆 Understanding top Output

Common process columns include:

| Column | Meaning |
|---|---|
| PID | Process identifier |
| USER | Process owner |
| PR | Scheduling priority |
| NI | Nice value |
| VIRT | Virtual memory size |
| RES | Resident memory |
| SHR | Shared memory |
| S | Process state |
| %CPU | CPU utilization |
| %MEM | Memory utilization |
| TIME+ | Accumulated CPU time |
| COMMAND | Process command |

### 🖆 Monitor a Specific Process

```bash
top -p 1234
```

Refresh every two seconds:

```bash
top -d 2
```

Run in batch mode:

```bash
top -b -n 5
```

### 🖆 The htop Command

`htop` provides an interactive process-monitoring interface with features such as:

* Process-tree visualization.
* Interactive process selection.
* CPU and memory usage indicators.
* Process filtering.
* Process sorting.
* Signal management.

Launch:

```bash
htop
```

Install on Debian or Ubuntu:

```bash
sudo apt install htop
```

# 🗁 CPU Monitoring

### 🖆 Process CPU Utilization

CPU utilization indicates how much processor time a process consumes.

Inspect CPU usage:

```bash
ps -eo pid,comm,%cpu --sort=-%cpu
```

Display the most CPU-intensive processes:

```bash
ps aux --sort=-%cpu | head
```

### 🖆 CPU Usage in top

```bash
top
```

The CPU summary provides information about:

* User-space CPU time.
* Kernel-space CPU time.
* Idle CPU time.
* I/O wait.
* Hardware interrupts.
* Software interrupts.
* Virtualization-related CPU time.

### 🖆 Per-Process CPU Monitoring

Use `pidstat` to monitor CPU usage over time.

```bash
pidstat -u 2
```

Monitor a specific PID:

```bash
pidstat -u -p 1234 2
```

Install the tool on Debian or Ubuntu:

```bash
sudo apt install sysstat
```

### 🖆 CPU Time vs CPU Utilization

CPU time represents the accumulated processor time consumed by a process.

CPU utilization represents the proportion of available processor capacity used during a measurement interval.

These values are related but not interchangeable.

# 🗁 Memory Monitoring

### 🖆 Process Memory Usage

Inspect process memory:

```bash
ps -p 1234 -o pid,rss,vsz,%mem,comm
```

Important memory fields:

| Field | Meaning |
|---|---|
| VSZ | Virtual memory size |
| RSS | Resident Set Size |
| %MEM | Percentage of physical memory |
| SHR | Shared memory estimate |

### 🖆 Inspect Memory Through proc

Linux exposes process information through the `/proc` filesystem.

Inspect memory details:

```bash
cat /proc/1234/status
```

Find memory-related fields:

```bash
grep -E 'VmSize|VmRSS|VmData|VmSwap|Threads' /proc/1234/status
```

### 🖆 Monitor Memory Over Time

```bash
pidstat -r 2
```

Monitor one process:

```bash
pidstat -r -p 1234 2
```

### 🖆 Detect Memory Growth

A process that continuously increases its memory consumption may indicate:

* Memory leaks.
* Unbounded caching.
* Growing application workloads.
* Unexpected data retention.
* Fragmentation or allocator behavior.

Memory growth alone does not prove a memory leak. It should be analyzed alongside application workload, allocation behavior, and memory-release patterns.

# 🗁 Thread Monitoring

### 🖆 Process Threads

A process may contain multiple execution threads that share its address space and many process resources.

Inspect thread count:

```bash
ps -p 1234 -o pid,nlwp,comm
```

Display threads:

```bash
ps -T -p 1234
```

### 🖆 Thread Information in top

```bash
top -H -p 1234
```

This displays individual threads belonging to the selected process.

### 🖆 Thread Monitoring with pidstat

```bash
pidstat -t -p 1234 2
```

Thread monitoring is useful when investigating CPU contention, synchronization problems, and application concurrency.

# 🗁 Process I/O Monitoring

### 🖆 Process I/O Statistics

Linux exposes process I/O information through `/proc`.

Inspect a process:

```bash
cat /proc/1234/io
```

Common fields include:

| Field | Description |
|---|---|
| rchar | Bytes read through read-related system calls |
| wchar | Bytes written through write-related system calls |
| syscr | Read-related system-call count |
| syscw | Write-related system-call count |
| read_bytes | Bytes fetched from storage |
| write_bytes | Bytes sent to storage |

These values measure different aspects of I/O activity and should not be treated as identical to physical disk throughput.

### 🖆 Monitor I/O with pidstat

```bash
pidstat -d 2
```

Monitor a particular process:

```bash
pidstat -d -p 1234 2
```

### 🖆 Inspect Open Files

The `lsof` command displays open files and associated resources.

```bash
lsof -p 1234
```

Count open file descriptors:

```bash
ls /proc/1234/fd | wc -l
```

Inspect file descriptors:

```bash
ls -l /proc/1234/fd
```

# 🗁 Process Network Monitoring

### 🖆 Inspect Process Network Connections

Use `ss` to inspect network sockets.

```bash
ss -tulpn
```

Display established TCP connections:

```bash
ss -tnp
```

The process information shown by `ss` depends on available permissions.

### 🖆 Inspect Process Connections with lsof

```bash
lsof -i -a -p 1234
```

Display TCP connections:

```bash
lsof -iTCP -a -p 1234
```

### 🖆 Network Monitoring Considerations

When monitoring process network activity, examine:

* Listening ports.
* Established connections.
* Remote endpoints.
* Connection states.
* Socket ownership.
* Unexpected network traffic.
* Connection growth over time.

# 🗁 Process States and Monitoring

### 🖆 Inspect Process State

Linux process states can be inspected through the `STAT` field.

```bash
ps -eo pid,stat,comm
```

Common process-state indicators include:

| State | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep |
| T | Stopped or traced |
| Z | Zombie |
| I | Idle kernel thread |

Additional characters may appear in the `STAT` field to describe process properties.

### 🖆 Monitor Zombie Processes

A zombie process has terminated but still has an entry in the process table because its parent has not collected its exit status.

Find zombie processes:

```bash
ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/'
```

Investigate the parent process:

```bash
ps -p PARENT_PID -o pid,ppid,stat,comm
```

A zombie cannot be terminated again because it has already exited. The parent must collect its exit status, usually through `wait()` or a related operation.

### 🖆 Monitor Uninterruptible Sleep

Processes in state `D` are waiting in an uninterruptible kernel sleep.

Inspect them:

```bash
ps -eo pid,stat,wchan:32,comm | awk '$2 ~ /^D/'
```

Investigate possible causes such as:

* Storage-device delays.
* Filesystem problems.
* Network filesystem interruptions.
* Kernel-driver issues.
* Hardware-related I/O problems.

# 🗁 Linux proc Filesystem

### 🖆 What Is proc?

`/proc` is a virtual filesystem that exposes kernel and process information.

It provides structured information about:

* Running processes.
* CPU and memory statistics.
* Kernel configuration.
* Device information.
* System activity.
* Runtime kernel parameters.

### 🖆 Process-Specific Directories

Each process generally has a directory named after its PID.

Example:

```bash
ls /proc/1234
```

Important entries include:

| Path | Description |
|---|---|
| `/proc/1234/status` | Human-readable process status |
| `/proc/1234/stat` | Process statistics |
| `/proc/1234/cmdline` | Process command-line arguments |
| `/proc/1234/environ` | Process environment |
| `/proc/1234/fd/` | Open file descriptors |
| `/proc/1234/task/` | Thread information |
| `/proc/1234/maps` | Memory mappings |
| `/proc/1234/io` | Process I/O statistics |

Access to some information is restricted by permissions and system security settings.

### 🖆 Inspect Process Command Line

```bash
tr '\0' ' ' < /proc/1234/cmdline
```

### 🖆 Inspect Process Memory Maps

```bash
cat /proc/1234/maps
```

This displays memory regions mapped into the process address space.

# 🗁 Process Monitoring Tools

### 🖆 Common Linux Monitoring Tools

| Tool | Primary Purpose |
|---|---|
| `ps` | Process information snapshot |
| `top` | Real-time process monitoring |
| `htop` | Interactive process monitoring |
| `pgrep` | Search processes |
| `pstree` | Process hierarchy |
| `pidstat` | Per-process resource statistics |
| `lsof` | Open files and sockets |
| `strace` | System-call tracing |
| `perf` | Performance analysis |
| `smem` | Memory usage analysis |
| `systemd-cgtop` | Control-group resource monitoring |
| `atop` | System and process activity monitoring |

### 🖆 strace

`strace` traces system calls and signals made by a process.

Attach to a running process:

```bash
strace -p 1234
```

Trace file-related system calls:

```bash
strace -e trace=file -p 1234
```

Trace network-related system calls:

```bash
strace -e trace=network -p 1234
```

Trace a new command:

```bash
strace -o trace.log ls -la
```

`strace` is useful for identifying blocking operations, unexpected system calls, file-access problems, and application-level interactions with the kernel.

### 🖆 perf

`perf` provides Linux performance analysis capabilities.

Record performance data:

```bash
sudo perf record -p 1234
```

Display the report:

```bash
sudo perf report
```

Monitor process-related performance counters:

```bash
sudo perf stat -p 1234
```

`perf` is useful for CPU profiling, performance-counter analysis, and investigating execution bottlenecks.

# 🗁 Windows Process Monitoring

### 🖆 Task Manager

Windows Task Manager provides a graphical interface for inspecting running processes.

Common information includes:

* CPU usage.
* Memory usage.
* Disk activity.
* Network activity.
* Process identifiers.
* Application status.

Open Task Manager:

```powershell
taskmgr
```

### 🖆 PowerShell Process Monitoring

List running processes:

```powershell
Get-Process
```

Inspect a specific process:

```powershell
Get-Process -Id 1234
```

Find processes by name:

```powershell
Get-Process -Name notepad
```

Sort processes by CPU time:

```powershell
Get-Process | Sort-Object CPU -Descending
```

Display selected properties:

```powershell
Get-Process |
    Select-Object Id, ProcessName, CPU, WorkingSet64
```

### 🖆 Monitor Process Resources

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 ProcessName, Id, WorkingSet64
```

This displays the ten processes with the largest working sets.

### 🖆 Windows Performance Monitor

Performance Monitor provides detailed system and process performance counters.

Launch:

```powershell
perfmon
```

Useful counters include:

* `Process(*)\% Processor Time`
* `Process(*)\Private Bytes`
* `Process(*)\Working Set`
* `Process(*)\Thread Count`
* `Process(*)\Handle Count`

Performance Monitor supports real-time monitoring, data collection, and historical performance analysis.

# 🗁 macOS Process Monitoring

### 🖆 Activity Monitor

Activity Monitor provides a graphical interface for inspecting macOS processes.

Open it:

```bash
open -a "Activity Monitor"
```

Common monitoring categories include:

* CPU.
* Memory.
* Energy.
* Disk.
* Network.

### 🖆 Monitor Processes with ps

```bash
ps aux
```

Sort by CPU usage:

```bash
ps aux -r | head
```

Sort by memory usage:

```bash
ps aux -m | head
```

### 🖆 Monitor Processes with top

```bash
top
```

Monitor a specific process:

```bash
top -pid 1234
```

### 🖆 Inspect Open Files

```bash
lsof -p 1234
```

This helps identify files, sockets, and other resources held by a process.

# 🗁 Process Monitoring Automation

### 🖆 Shell-Based Process Monitoring

A shell script can periodically inspect a process and report whether it is running.

```bash
#!/usr/bin/env bash

PROCESS_NAME="nginx"

if pgrep -x "$PROCESS_NAME" > /dev/null; then
    echo "$PROCESS_NAME is running"
else
    echo "$PROCESS_NAME is not running"
fi
```

### 🖆 Monitor CPU-Intensive Processes

```bash
#!/usr/bin/env bash

ps -eo pid,user,%cpu,%mem,comm \
    --sort=-%cpu |
    head -n 11
```

This displays the header and ten processes with the highest reported CPU utilization.

### 🖆 Monitor Process Memory

```bash
#!/usr/bin/env bash

PID="$1"

if [[ -z "$PID" ]]; then
    echo "Usage: $0 PID"
    exit 1
fi

if [[ ! -r "/proc/$PID/status" ]]; then
    echo "Process not found or inaccessible: $PID"
    exit 1
fi

grep -E 'Name|State|VmSize|VmRSS|VmSwap|Threads' \
    "/proc/$PID/status"
```

Save the script and execute it:

```bash
chmod +x monitor-process.sh
./monitor-process.sh 1234
```

### 🖆 Continuous Process Monitoring

```bash
watch -n 2 'ps -eo pid,%cpu,%mem,stat,comm --sort=-%cpu | head -n 15'
```

This refreshes the process list every two seconds.

# 🗁 Process Performance Analysis

### 🖆 CPU Bottlenecks

A CPU bottleneck occurs when a process requires more processor capacity than is available.

Investigate:

* CPU utilization.
* Number of runnable threads.
* CPU scheduling behavior.
* Lock contention.
* Excessive computation.
* Inefficient algorithms.

### 🖆 Memory Bottlenecks

Memory pressure occurs when available memory is insufficient for the workload.

Investigate:

* Resident memory usage.
* Swap activity.
* Memory allocation patterns.
* Page faults.
* Memory growth over time.
* Application caching behavior.

### 🖆 I/O Bottlenecks

I/O bottlenecks occur when processes spend significant time waiting for input or output operations.

Investigate:

* Disk latency.
* Storage throughput.
* I/O wait.
* Filesystem performance.
* Network filesystem delays.
* Excessive small I/O operations.

### 🖆 Process Contention

Process contention occurs when multiple processes compete for limited resources.

Potentially affected resources include:

* CPU cores.
* Physical memory.
* Storage devices.
* File descriptors.
* Locks.
* Network bandwidth.

# 🗁 Process Monitoring Best Practices

### 🖆 Monitoring Strategy

* Establish baseline resource usage.
* Monitor important processes continuously.
* Track CPU and memory trends.
* Inspect process states.
* Monitor file descriptors and connections.
* Identify unexpected process creation.
* Use historical metrics when investigating intermittent problems.
* Correlate process metrics with system-wide metrics.
* Set meaningful resource thresholds.
* Automate repetitive monitoring tasks.

### 🖆 Troubleshooting Strategy

Follow a structured investigation:

1. Identify the affected process.
2. Confirm its PID and ownership.
3. Inspect its current state.
4. Measure CPU and memory consumption.
5. Examine I/O and network activity.
6. Inspect open files and threads.
7. Review application logs.
8. Trace system calls when necessary.
9. Identify the underlying cause.
10. Apply and verify the corrective action.

# 🗁 Practical Exercises

### 🖆 Exercise: Process Inspection

1. Open a terminal.
2. Run `ps aux`.
3. Identify a running application.
4. Record its PID and PPID.
5. Inspect its process state.
6. Display its process hierarchy using `pstree`.

### 🖆 Exercise: CPU Monitoring

1. Start a CPU-intensive test process.
2. Open `top`.
3. Identify the process.
4. Observe CPU utilization.
5. Sort processes by CPU usage.
6. Compare the measurements with `pidstat`.

### 🖆 Exercise: Memory Monitoring

1. Start a memory-intensive application.
2. Inspect its RSS and VSZ.
3. Examine `/proc/PID/status`.
4. Monitor memory usage over time.
5. Compare the process memory with system memory availability.

### 🖆 Exercise: Thread Monitoring

1. Start a multithreaded application.
2. Inspect its thread count.
3. Display its individual threads.
4. Monitor thread CPU utilization.
5. Investigate unusually active or blocked threads.

### 🖆 Exercise: Process I/O Monitoring

1. Start an application that reads and writes files.
2. Inspect `/proc/PID/io`.
3. Monitor it using `pidstat -d`.
4. Inspect open files using `lsof`.
5. Compare application activity with observed I/O statistics.

### 🖆 Exercise: Process Monitoring Script

1. Write a shell script that accepts a PID.
2. Check whether the process exists.
3. Display its state.
4. Display CPU and memory usage.
5. Display its thread count.
6. Report when the process is unavailable.

# 🗁 Key Takeaways

* Process monitoring provides visibility into running applications and operating-system activity.
* `ps` provides process snapshots, while `top` and `htop` provide interactive monitoring.
* CPU, memory, I/O, threads, and network connections are important monitoring dimensions.
* Linux exposes detailed process information through `/proc`.
* `pidstat` supports interval-based process resource monitoring.
* `strace` and `perf` help investigate application behavior and performance.
* Windows provides Task Manager, PowerShell, and Performance Monitor.
* macOS provides Activity Monitor and command-line monitoring tools.
* Historical metrics and resource baselines help identify abnormal behavior.
* Effective process monitoring improves troubleshooting, performance analysis, and system reliability.
