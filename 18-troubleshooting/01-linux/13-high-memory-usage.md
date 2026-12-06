# Linux High Memory Usage Troubleshooting

High memory usage occurs when Linux processes, services, caches, or kernel components consume a large portion of available RAM.

Linux uses memory for applications, filesystem caches, buffers, and kernel operations. Therefore, high memory utilization does not automatically indicate a problem.

Troubleshooting should identify whether memory consumption is:

* Normal filesystem caching.
* Caused by one or more memory-intensive processes.
* Increasing continuously due to a memory leak.
* Related to insufficient physical RAM.
* Causing swap activity and performance degradation.
* Caused by containers, virtual machines, or system services.
* Associated with kernel memory or memory fragmentation.

This guide explains how to inspect memory utilization, identify memory-consuming processes, investigate swap usage, diagnose memory leaks, and restore normal system performance.

### 🖆 Symptoms of High Memory Usage

Common symptoms include:

* Applications becoming slow or unresponsive.
* Desktop environments freezing.
* Frequent disk activity caused by swapping.
* Slow application startup.
* SSH sessions becoming unresponsive.
* Services restarting unexpectedly.
* Database performance degradation.
* Containers being terminated because of memory limits.
* The Linux kernel invoking the Out-Of-Memory (OOM) killer.
* System instability under memory pressure.

### 🖆 Understand Linux Memory

Linux memory management involves several different memory categories.

| Memory Category | Description |
|---|---|
| Total memory | Physical RAM available to the operating system |
| Used memory | Memory currently in use, including caches and other allocations |
| Free memory | Completely unused physical memory |
| Available memory | Estimated memory available for new applications without swapping |
| Buffers | Memory used for block-device metadata and related operations |
| Page cache | Memory used to cache filesystem data |
| Swap | Disk-backed memory used when anonymous memory is moved out of RAM |
| Shared memory | Memory shared between processes |
| Slab | Kernel memory used for internal data structures |

### 🖆 Used Memory Versus Available Memory

A Linux system may report high memory usage while operating normally.

The kernel uses otherwise unused RAM for caching frequently accessed files and filesystem data.

Cached memory can generally be reclaimed when applications need more memory.

For this reason, the `available` value is usually more useful than the `free` value when evaluating memory pressure.

Display memory information:

```bash
free -h
```

Example:

```text
               total        used        free      shared  buff/cache   available
Mem:            15Gi        8.2Gi       1.1Gi       450Mi       5.7Gi       6.1Gi
Swap:          4.0Gi        256Mi       3.7Gi
```

Interpretation:

* Total RAM is 15 GiB.
* Applications and other consumers account for part of the used memory.
* Approximately 1.1 GiB is completely free.
* Approximately 5.7 GiB is used for buffers and cache.
* Approximately 6.1 GiB is estimated to be available for new workloads.
* Swap usage is relatively small in this example.

High cache usage alone is not evidence of a memory problem.

### 🖆 Linux Memory Metrics

Important memory metrics include:

| Metric | Meaning |
|---|---|
| `MemTotal` | Total usable physical memory |
| `MemFree` | Completely unused physical memory |
| `MemAvailable` | Estimated memory available for new workloads |
| `Buffers` | Memory used for buffer-related caching |
| `Cached` | Filesystem page cache |
| `SwapTotal` | Total configured swap capacity |
| `SwapFree` | Unused swap capacity |
| `Slab` | Kernel slab allocations |
| `SReclaimable` | Reclaimable portion of slab memory |
| `SUnreclaim` | Non-reclaimable portion of slab memory |
| `Dirty` | Memory containing modified data awaiting writeback |
| `Shmem` | Shared memory and tmpfs-related usage |

Inspect detailed kernel memory information:

```bash
cat /proc/meminfo
```

Inspect selected fields:

```bash
grep -E 'MemTotal|MemFree|MemAvailable|Buffers|Cached|SwapTotal|SwapFree|Slab|SReclaimable|SUnreclaim' /proc/meminfo
```

# 🗁 Monitor Memory Usage

### 🖆 Using the free Command

The `free` command displays physical and swap memory statistics.

```bash
free
```

Human-readable output:

```bash
free -h
```

Display memory values in megabytes:

```bash
free -m
```

Refresh memory statistics every second:

```bash
watch -n 1 free -h
```

Display memory statistics with repeated samples:

```bash
free -h -s 2
```

The `-s` option specifies the interval between reports.

### 🖆 Using the top Command

The `top` command provides real-time process and system monitoring.

```bash
top
```

Important memory fields include:

* `MiB Mem`: Physical memory information.
* `MiB Swap`: Swap utilization.
* `RES`: Resident memory currently occupying physical RAM.
* `VIRT`: Total virtual address space associated with a process.
* `SHR`: Shared resident memory.
* `%MEM`: Percentage of physical memory represented by the process's resident memory.

Useful interactive commands inside `top`:

| Key | Function |
|---|---|
| `M` | Sort processes by memory usage |
| `P` | Sort processes by CPU usage |
| `1` | Display individual CPU information |
| `k` | Send a signal to a process |
| `r` | Change process priority |
| `q` | Quit |

Sort processes by memory consumption:

```bash
top -o %MEM
```

### 🖆 Using htop

`htop` provides an interactive process monitor with visual memory information.

Install it on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install htop
```

Run:

```bash
htop
```

Features include:

* Physical memory visualization.
* Swap utilization.
* Per-process memory usage.
* Process tree inspection.
* Process filtering and searching.
* Sorting by memory consumption.
* Process termination and priority management.

Sort processes by memory usage using the interface.

### 🖆 Using ps

The `ps` command helps identify processes consuming the most memory.

Display processes sorted by memory percentage:

```bash
ps aux --sort=-%mem
```

Display the top 10 memory-consuming processes:

```bash
ps aux --sort=-%mem | head -n 11
```

Display selected process fields:

```bash
ps -eo pid,ppid,user,%mem,%cpu,rss,vsz,comm --sort=-rss | head -n 15
```

Important fields:

| Field | Description |
|---|---|
| PID | Process identifier |
| PPID | Parent process identifier |
| USER | Process owner |
| `%MEM` | Percentage of physical memory represented by resident memory |
| `%CPU` | CPU utilization |
| RSS | Resident Set Size, generally measured in KiB |
| VSZ | Virtual memory size, generally measured in KiB |
| COMM | Command name |

RSS is useful for identifying large resident processes, but shared memory can make the sum of process RSS values exceed actual physical memory consumption.

### 🖆 Using vmstat

`vmstat` reports memory, swap, process, and system activity.

```bash
vmstat
```

Refresh every two seconds:

```bash
vmstat 2
```

Collect five samples:

```bash
vmstat 2 5
```

Important fields:

| Field | Description |
|---|---|
| `swpd` | Used virtual memory |
| `free` | Unused physical memory |
| `buff` | Buffer memory |
| `cache` | Cache memory |
| `si` | Memory swapped in per second |
| `so` | Memory swapped out per second |
| `r` | Runnable processes |
| `b` | Processes blocked waiting for resources |

Persistent nonzero `si` and `so` values can indicate active swapping.

Interpret these values alongside available memory and application performance.

### 🖆 Using sar

The `sar` command can collect and report historical memory statistics through the `sysstat` package.

Install:

```bash
sudo apt update
sudo apt install sysstat
```

Display memory statistics:

```bash
sar -r 1 5
```

Display swap statistics:

```bash
sar -S 1 5
```

Display paging activity:

```bash
sar -B 1 5
```

Historical reports can help identify memory pressure that occurs periodically rather than continuously.

# 🗁 Identify Memory-Consuming Processes

### 🖆 Find the Largest Processes

List processes in descending memory order:

```bash
ps aux --sort=-%mem | head -n 20
```

Another useful command:

```bash
ps -eo pid,comm,rss,%mem --sort=-rss | head -n 20
```

Identify whether memory consumption is associated with:

* Web browsers.
* Database servers.
* Development tools.
* Virtual machines.
* Docker containers.
* Background services.
* Application workers.
* Backup or indexing processes.

### 🖆 Inspect a Specific Process

Find a process ID:

```bash
pgrep -a firefox
```

Inspect its memory information:

```bash
ps -p 1234 -o pid,ppid,user,%mem,rss,vsz,stat,cmd
```

Replace `1234` with the actual process ID.

Inspect the process status:

```bash
cat /proc/1234/status
```

Important fields include:

```text
VmPeak
VmSize
VmRSS
RssAnon
RssFile
RssShmem
VmSwap
Threads
```

These values help distinguish resident memory, anonymous memory, file-backed memory, shared memory, and swap usage.

### 🖆 Inspect Process Memory Maps

The `pmap` command displays a process's memory mappings.

```bash
sudo pmap -x 1234
```

Display a summary:

```bash
sudo pmap -x 1234 | tail -n 1
```

This can help investigate applications with unexpectedly large virtual or resident memory mappings.

### 🖆 Inspect Proportional Set Size

RSS counts shared pages in each process that maps them. Adding RSS values across processes can therefore double-count shared memory.

Proportional Set Size (PSS) distributes the cost of shared pages among the processes using them.

Inspect detailed memory information:

```bash
sudo cat /proc/1234/smaps
```

Display the process memory summary:

```bash
sudo cat /proc/1234/smaps_rollup
```

Important fields include:

* `Rss`: Resident memory.
* `Pss`: Proportional resident memory.
* `Private_Clean`: Private clean pages.
* `Private_Dirty`: Private dirty pages.
* `Shared_Clean`: Shared clean pages.
* `Shared_Dirty`: Shared dirty pages.
* `Swap`: Process memory currently swapped out.

PSS is especially useful when analyzing applications that share large libraries or memory mappings.

# 🗁 Diagnose Swap Usage

### 🖆 What Is Swap?

Swap is disk-backed space used by Linux to store memory pages that are not currently resident in physical RAM.

Swap may be implemented as:

* A dedicated swap partition.
* A swap file.
* A combination of configured swap devices.

Swap can help the system handle temporary memory pressure, but it is considerably slower than RAM on typical storage devices.

### 🖆 Check Swap Configuration

Display active swap devices:

```bash
swapon --show
```

Display swap summary:

```bash
free -h
```

Inspect configured swap entries:

```bash
cat /proc/swaps
```

Check whether swap is configured through `/etc/fstab`:

```bash
grep -vE '^[[:space:]]*(#|$)' /etc/fstab
```

### 🖆 Monitor Swap Activity

Use:

```bash
vmstat 1
```

Observe:

* `si`: Swap-in activity.
* `so`: Swap-out activity.

High swap usage does not necessarily mean the system is currently under memory pressure. Some pages may have been swapped out earlier and remain there.

Continuous swapping combined with low available memory and poor application responsiveness is a stronger indication of memory pressure.

### 🖆 Inspect Process Swap Consumption

Inspect a process:

```bash
grep -E 'VmRSS|VmSwap' /proc/1234/status
```

Find processes with nonzero swap usage:

```bash
for file in /proc/[0-9]*/status; do
    awk '
        /^Name:/ { name=$2 }
        /^Pid:/ { pid=$2 }
        /^VmSwap:/ {
            if ($2 > 0) {
                printf "%10s KiB  PID=%-8s %s\n", $2, pid, name
            }
        }
    ' "$file" 2>/dev/null
done | sort -nr | head -n 20
```

This script identifies processes with swapped memory, subject to process permissions and the availability of their status files.

### 🖆 Understand Swappiness

Swappiness influences the kernel's tendency to reclaim anonymous memory through swapping compared with reclaiming other memory.

Check the current value:

```bash
cat /proc/sys/vm/swappiness
```

Temporarily change it:

```bash
sudo sysctl vm.swappiness=10
```

Persist the setting:

```bash
sudo nano /etc/sysctl.d/99-memory-tuning.conf
```

Add:

```ini
vm.swappiness=10
```

Apply:

```bash
sudo sysctl --system
```

The appropriate value depends on the workload, available RAM, swap configuration, and kernel behavior. A lower value does not eliminate memory pressure or guarantee that swapping will not occur.

### 🖆 Inspect and Configure Swap

Create a 4 GiB swap file when appropriate:

```bash
sudo fallocate -l 4G /swapfile
```

Set restrictive permissions:

```bash
sudo chmod 600 /swapfile
```

Format it as swap:

```bash
sudo mkswap /swapfile
```

Enable it:

```bash
sudo swapon /swapfile
```

Verify:

```bash
swapon --show
free -h
```

To enable it after reboot, add the following entry to `/etc/fstab`:

```text
/swapfile none swap sw 0 0
```

Before adding the entry, verify that it does not already exist.

A swap file is not a substitute for sufficient physical RAM when a workload consistently exceeds available memory.

# 🗁 Investigate Memory Leaks

### 🖆 What Is a Memory Leak?

A memory leak occurs when an application retains memory that it no longer needs and fails to release it.

Over time, memory consumption may increase even when the application's workload remains relatively stable.

Common causes include:

* Unreleased object references.
* Incorrect memory ownership.
* Missing cleanup operations.
* Unbounded caches.
* Growing queues.
* Background workers retaining data.
* Native library allocation errors.
* Incorrect resource lifecycle management.

### 🖆 Identify Continuous Memory Growth

Monitor a process repeatedly:

```bash
watch -n 2 'ps -p 1234 -o pid,%mem,rss,vsz,cmd'
```

Replace `1234` with the process ID.

Observe whether RSS increases continuously.

Compare measurements under similar workloads.

Memory growth alone does not prove a leak. Applications may legitimately increase memory because of caching, workload growth, or runtime heap expansion.

### 🖆 Investigate Application Memory

For applications developed with different runtimes, use their corresponding profiling tools.

Examples:

| Runtime | Useful Tools |
|---|---|
| C and C++ | Valgrind, AddressSanitizer, heap profilers |
| Java | Java Flight Recorder, VisualVM, Eclipse MAT |
| Python | `tracemalloc`, `memory_profiler`, Memray |
| Node.js | Chrome DevTools heap snapshots, Node.js inspector |
| Go | `pprof` |
| .NET | `dotnet-counters`, `dotnet-dump` |

For Python, inspect allocation statistics with `tracemalloc`:

```python
import tracemalloc

tracemalloc.start()

# Execute the application workload here.

snapshot = tracemalloc.take_snapshot()

for statistic in snapshot.statistics("lineno")[:10]:
    print(statistic)
```

This example must be integrated into the application at an appropriate point. It reports tracked Python allocations, not every native allocation made by external libraries.

### 🖆 Check Application Logs

Inspect application logs:

```bash
journalctl -u application.service -n 200 --no-pager
```

Follow new log entries:

```bash
journalctl -u application.service -f
```

Look for:

* Repeated allocation failures.
* Cache growth.
* Worker creation without termination.
* Unbounded request queues.
* Repeated application initialization.
* Resource exhaustion.
* Unexpected restarts.

### 🖆 Restart a Leaking Service

If an application has a confirmed memory leak and a safe restart procedure exists, restart its service:

```bash
sudo systemctl restart application.service
```

Check the service:

```bash
sudo systemctl status application.service
```

Monitor memory after the restart:

```bash
systemctl show application.service -p MemoryCurrent
```

A restart may temporarily restore memory availability, but it does not correct the underlying application defect.

# 🗁 Diagnose Out-Of-Memory Events

### 🖆 What Is the OOM Killer?

When Linux cannot satisfy memory allocation demands through available memory and reclaim mechanisms, the kernel may invoke the Out-Of-Memory killer.

The OOM killer selects one or more processes to terminate so that the system can recover memory.

This may result in:

* Application termination.
* Database process termination.
* Container termination.
* Service interruptions.
* Unexpected process restarts.

### 🖆 Inspect Kernel OOM Messages

Search kernel logs:

```bash
sudo journalctl -k | grep -iE 'out of memory|oom|killed process'
```

Inspect recent kernel messages:

```bash
sudo dmesg -T | grep -iE 'out of memory|oom|killed process'
```

Look for messages containing:

* `Out of memory`
* `oom-kill`
* `Killed process`
* `Memory cgroup out of memory`

These messages help identify which process was terminated and the circumstances surrounding the event.

### 🖆 Understand OOM Scores

Linux assigns processes an OOM score that influences their likelihood of being selected by the OOM killer.

Inspect a process's score:

```bash
cat /proc/1234/oom_score
```

Inspect its adjustment:

```bash
cat /proc/1234/oom_score_adj
```

The adjustment range is generally `-1000` to `1000`.

A higher adjustment makes a process more likely to be selected. A value of `-1000` disables normal OOM victim selection for that process, although relying on this can endanger system stability.

Avoid changing OOM scores without understanding the service's memory requirements and recovery behavior.

# 🗁 Investigate Kernel Memory Usage

### 🖆 Inspect Slab Memory

The kernel uses slab allocation to manage memory for internal objects and data structures.

Inspect slab usage:

```bash
sudo slabtop
```

Display a snapshot:

```bash
sudo slabtop -o
```

Inspect slab information:

```bash
cat /proc/slabinfo
```

Large slab usage is not automatically abnormal. Some slab allocations are reclaimable, while others are not.

Inspect relevant memory counters:

```bash
grep -E 'Slab|SReclaimable|SUnreclaim|KernelStack' /proc/meminfo
```

### 🖆 Investigate Kernel Memory Growth

Monitor kernel memory counters:

```bash
watch -n 2 "grep -E 'Slab|SReclaimable|SUnreclaim|KernelStack|PageTables' /proc/meminfo"
```

Unexpected growth may be associated with:

* Kernel bugs.
* Device-driver problems.
* Excessive network buffers.
* Large numbers of kernel objects.
* Filesystem activity.
* High numbers of processes or threads.

Compare measurements over time and correlate them with workload changes.

### 🖆 Inspect Huge Pages

Huge pages allow the kernel to manage memory using larger page sizes.

Inspect huge-page information:

```bash
grep -i huge /proc/meminfo
```

Inspect Transparent Huge Pages configuration:

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
```

Transparent Huge Pages can improve performance for some workloads, but their behavior and memory impact depend on the application and kernel configuration.

Do not change huge-page settings simply because memory utilization is high.

# 🗁 Troubleshoot Containers and Virtual Machines

### 🖆 Docker Memory Usage

Docker containers share the host kernel but can have individual memory limits.

Display running containers:

```bash
docker ps
```

Monitor container resource usage:

```bash
docker stats
```

Display one container's statistics:

```bash
docker stats container_name
```

Inspect the container configuration:

```bash
docker inspect container_name
```

Inspect memory limits:

```bash
docker inspect -f '{{.HostConfig.Memory}}' container_name
```

A value of `0` generally means no explicit memory limit is configured through that setting.

### 🖆 Docker Memory Limits

A container can be started with a memory limit:

```bash
docker run -d \
    --name web-app \
    --memory=1g \
    --memory-swap=2g \
    nginx
```

This example configures a memory limit and a memory-plus-swap limit, subject to host kernel and Docker configuration.

Use limits appropriate for the application's workload.

### 🖆 Inspect Container Memory Events

Inspect the container's cgroup configuration and memory statistics when necessary.

On cgroup v2 systems, locate the container's cgroup:

```bash
docker inspect -f '{{.State.Pid}}' container_name
```

Inspect the process cgroup:

```bash
cat /proc/CONTAINER_PID/cgroup
```

Replace `CONTAINER_PID` with the actual process ID.

Depending on the cgroup hierarchy, inspect files such as:

```text
memory.current
memory.max
memory.events
memory.stat
```

These files provide information about memory consumption, limits, and memory-pressure events.

### 🖆 Virtual Machine Memory Usage

Virtual machines reserve or consume memory according to their hypervisor configuration.

Investigate:

* Allocated guest memory.
* Actual host memory consumption.
* Guest operating-system memory pressure.
* Memory ballooning.
* Hypervisor overhead.
* Number of running virtual machines.

For KVM-based systems, useful commands include:

```bash
virsh list --all
```

Inspect a virtual machine:

```bash
virsh dominfo VM_NAME
```

Monitor host memory while the virtual machine is running:

```bash
free -h
```

High guest memory allocation does not necessarily equal the same amount of host physical memory consumption, depending on the hypervisor and memory-management configuration.

# 🗁 Common High Memory Usage Causes and Solutions

### 🖆 Browser Memory Consumption

Modern browsers use multiple processes for tabs, extensions, rendering, and background tasks.

Possible solutions:

* Close unnecessary tabs.
* Disable unused extensions.
* Inspect the browser's built-in task manager.
* Update the browser.
* Investigate problematic websites.
* Avoid running multiple browser instances unnecessarily.

### 🖆 Database Memory Consumption

Database servers often allocate memory for caches, buffers, connections, and query execution.

Investigate:

* Buffer pool configuration.
* Shared memory allocation.
* Connection limits.
* Per-connection memory.
* Query execution memory.
* Cache growth.
* Background workers.

Do not reduce database memory settings without considering workload requirements and performance implications.

### 🖆 Too Many Background Services

List running services:

```bash
systemctl --type=service --state=running
```

Inspect a service:

```bash
systemctl status service-name
```

Inspect its memory consumption:

```bash
systemctl show service-name -p MemoryCurrent
```

Disable a service only when it is unnecessary and its dependencies are understood.

### 🖆 Excessive Application Workers

Applications that create too many worker processes or threads can consume substantial memory.

Inspect process counts:

```bash
ps -e --no-headers | wc -l
```

Inspect thread counts:

```bash
ps -eLf | wc -l
```

Inspect a particular process's threads:

```bash
ps -T -p 1234
```

Review application worker settings, concurrency, queue sizes, and request limits.

# 🗁 Recover from High Memory Usage

### 🖆 Stop Unnecessary Applications

Identify the process consuming excessive memory:

```bash
ps aux --sort=-%mem | head -n 15
```

Stop applications through their normal interface or service manager.

For a service:

```bash
sudo systemctl stop application.service
```

Avoid terminating critical system processes without understanding their purpose.

### 🖆 Restart an Application

Restart a specific service when appropriate:

```bash
sudo systemctl restart application.service
```

Verify:

```bash
sudo systemctl status application.service
```

### 🖆 Clear Filesystem Caches

Linux normally reclaims filesystem caches automatically when applications require memory.

Manually clearing caches is generally unnecessary and may reduce performance by forcing subsequent reads from storage.

For controlled diagnostics, Linux provides:

```bash
sudo sync
sudo sh -c 'echo 3 > /proc/sys/vm/drop_caches'
```

The values have different meanings:

| Value | Effect |
|---|---|
| `1` | Drop page cache |
| `2` | Drop reclaimable dentries and inodes |
| `3` | Drop both page cache and reclaimable dentries and inodes |

This operation does not free application-owned anonymous memory or fix memory leaks.

Use it only for controlled testing or specific diagnostic purposes, not as a routine memory optimization.

### 🖆 Reboot the System

If the system is severely degraded and normal recovery is unavailable, a controlled reboot may restore service.

Before rebooting:

* Save available application data.
* Stop critical services cleanly when possible.
* Confirm that databases can recover safely.
* Notify affected users.
* Record relevant logs and diagnostic information.

Reboot:

```bash
sudo reboot
```

A reboot is a recovery action, not a permanent solution to an underlying memory leak or resource misconfiguration.

# 🗁 Memory Monitoring and Alerting

### 🖆 Create a Memory Monitoring Script

The following script reports physical memory availability and swap usage.

```bash
#!/usr/bin/env bash

set -euo pipefail

read -r total available < <(
    awk '
        /^MemTotal:/ { total = $2 }
        /^MemAvailable:/ { available = $2 }
        END { print total, available }
    ' /proc/meminfo
)

read -r swap_total swap_free < <(
    awk '
        /^SwapTotal:/ { total = $2 }
        /^SwapFree:/ { free = $2 }
        END { print total, free }
    ' /proc/meminfo
)

if (( total <= 0 )); then
    echo "Unable to determine total memory."
    exit 1
fi

used=$((total - available))
usage_percent=$((used * 100 / total))

echo "Memory Usage: ${usage_percent}%"
echo "Total RAM: $((total / 1024)) MiB"
echo "Available RAM: $((available / 1024)) MiB"

if (( swap_total > 0 )); then
    swap_used=$((swap_total - swap_free))
    swap_percent=$((swap_used * 100 / swap_total))

    echo "Swap Usage: ${swap_percent}%"
    echo "Swap Used: $((swap_used / 1024)) MiB"
else
    echo "Swap: Not configured"
fi

if (( usage_percent >= 90 )); then
    echo "CRITICAL: Memory usage is high."
elif (( usage_percent >= 80 )); then
    echo "WARNING: Memory usage is elevated."
else
    echo "OK: Memory usage is within the configured threshold."
fi
```

Save the script:

```bash
nano memory-monitor.sh
```

Make it executable:

```bash
chmod +x memory-monitor.sh
```

Run:

```bash
./memory-monitor.sh
```

The thresholds are illustrative. Production monitoring should evaluate `MemAvailable`, swap activity, workload baselines, and sustained memory pressure rather than relying on one percentage alone.

### 🖆 Schedule Periodic Monitoring

Use cron to run the script periodically.

Edit the current user's crontab:

```bash
crontab -e
```

Example entry:

```cron
*/5 * * * * /home/user/scripts/memory-monitor.sh >> /home/user/logs/memory-monitor.log 2>&1
```

Replace the example paths with actual locations.

Ensure that the log directory exists and that the user running the job has the required permissions.

For production systems, use a monitoring platform with historical metrics, alert delivery, retention policies, and service-level visibility.

### 🖆 Recommended Monitoring Metrics

| Metric | What to Monitor |
|---|---|
| Available memory | Remaining memory estimated by the kernel |
| Memory utilization | Memory consumption relative to total RAM |
| Swap utilization | Configured swap space in use |
| Swap-in and swap-out | Active swapping behavior |
| Process RSS | Resident memory by process |
| Process PSS | Proportional share of resident memory |
| Slab memory | Kernel object allocations |
| OOM events | Memory-related process termination |
| Container memory | Container consumption and limits |
| Memory growth | Long-term allocation trends |

# 🗁 Troubleshooting Workflow

### 🖆 Diagnostic Flowchart

```mermaid
flowchart TD
    A["High Memory Usage Reported"] --> B["Run free -h"]
    B --> C{"Is MemAvailable Low?"}
    C -->|No| D["Inspect Cache and Buffers"]
    D --> E["Check Application Performance"]
    E --> F["Memory May Be Normal"]

    C -->|Yes| G["Inspect Processes with top or ps"]
    G --> H{"Large Process Identified?"}

    H -->|Yes| I["Inspect Process RSS, PSS and Logs"]
    I --> J{"Memory Growth Continues?"}
    J -->|Yes| K["Investigate Memory Leak or Workload"]
    J -->|No| L["Review Application Configuration"]

    H -->|No| M["Inspect Kernel and Container Memory"]
    M --> N["Check Slab, cgroups and Virtual Machines"]

    K --> O["Apply Corrective Action"]
    L --> O
    N --> O

    O --> P["Monitor Memory and Swap"]
    P --> Q{"Pressure Resolved?"}
    Q -->|Yes| R["Document Findings"]
    Q -->|No| S["Continue Investigation"]
    S --> G
```

### 🖆 Step-by-Step Diagnostic Procedure

**Step 1: Check overall memory**

```bash
free -h
```

Record total, available, cache, and swap usage.

**Step 2: Identify memory-intensive processes**

```bash
ps aux --sort=-%mem | head -n 15
```

Identify unusually large processes.

**Step 3: Inspect process memory**

```bash
cat /proc/PID/status
```

Replace `PID` with the actual process ID.

**Step 4: Check swap activity**

```bash
vmstat 1 5
```

Look for sustained swap-in and swap-out activity.

**Step 5: Inspect kernel memory**

```bash
sudo slabtop
```

Review slab allocations if application memory does not explain the pressure.

**Step 6: Inspect OOM events**

```bash
sudo journalctl -k | grep -iE 'oom|out of memory|killed process'
```

**Step 7: Investigate containers and virtual machines**

```bash
docker stats
```

For virtual machines, inspect the hypervisor's memory allocation and host consumption.

**Step 8: Apply corrective action**

Depending on the findings:

* Stop unnecessary applications.
* Correct application memory leaks.
* Reduce excessive worker counts.
* Adjust container memory limits.
* Review database memory configuration.
* Add RAM when workload requirements justify it.
* Configure suitable swap capacity.

**Step 9: Verify recovery**

```bash
free -h
vmstat 1 5
```

Confirm that memory availability and system responsiveness have improved.

# 🗁 Common Troubleshooting Mistakes

### 🖆 Treating Cache as a Memory Leak

High cached memory is often normal Linux behavior.

Use `MemAvailable` and memory pressure indicators before deciding that RAM is exhausted.

### 🖆 Killing Processes Without Investigation

Terminating a process may interrupt databases, user sessions, or critical services.

Identify the process owner, service dependency, and workload before stopping it.

### 🖆 Assuming Swap Usage Always Indicates a Problem

Some inactive memory pages may remain in swap even after memory pressure disappears.

Check current swap activity and available memory.

### 🖆 Adding Swap Instead of Fixing a Memory Leak

Additional swap can delay failure but does not resolve uncontrolled memory growth.

Investigate the application responsible for the growth.

### 🖆 Summing Process RSS Values

Shared pages may be counted in multiple processes.

Use PSS when an accurate comparison of shared memory consumption is important.

### 🖆 Disabling the OOM Killer

Preventing the kernel from recovering from memory exhaustion can destabilize the entire system.

Investigate memory limits and workload requirements instead of blindly disabling OOM protection.

### 🖆 Clearing Caches Regularly

Routine cache clearing can reduce performance and does not solve application memory consumption.

Allow the kernel to reclaim caches when needed.

# 🗁 Linux High Memory Usage Best Practices

### 🖆 Establish a Memory Baseline

Record normal memory usage during:

* System startup.
* Typical application workloads.
* Peak traffic.
* Scheduled background jobs.
* Database maintenance.
* Backup operations.

A baseline helps identify abnormal memory growth.

### 🖆 Monitor Memory Trends

Track memory usage over time instead of relying on a single snapshot.

Look for:

* Gradual memory growth.
* Sudden memory spikes.
* Repeated swap activity.
* Increasing container memory consumption.
* Repeated OOM events.

### 🖆 Configure Application Limits

Use appropriate resource limits for applications and services.

For systemd services, inspect available memory controls:

```bash
systemctl show application.service -p MemoryCurrent -p MemoryMax -p MemoryHigh
```

Example service override:

```bash
sudo systemctl edit application.service
```

Add:

```ini
[Service]
MemoryHigh=2G
MemoryMax=3G
```

Apply the configuration:

```bash
sudo systemctl daemon-reload
sudo systemctl restart application.service
```

These limits are examples. `MemoryHigh` provides a pressure threshold, while `MemoryMax` imposes a hard memory limit. If the workload exceeds its limit, the service may experience reclaim pressure or OOM termination.

Choose limits based on measured workload requirements.

### 🖆 Maintain Sufficient Physical Memory

Evaluate RAM requirements using:

* Application workload.
* Concurrent users.
* Database size.
* Virtual machine requirements.
* Container workloads.
* Peak memory consumption.
* Operating-system overhead.

Adding RAM is appropriate when normal workload requirements consistently exceed available physical memory.

### 🖆 Review Kernel and Application Updates

Keep the operating system, kernel, device drivers, and applications updated according to maintenance policy.

Updates may correct memory-management defects and application memory leaks.

### 🖆 Maintain Diagnostic Records

For recurring memory incidents, record:

* Incident date and time.
* Total physical memory.
* Available memory.
* Swap utilization.
* Top memory-consuming processes.
* Relevant kernel messages.
* OOM events.
* Application logs.
* Corrective actions.
* Post-recovery measurements.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect System Memory

1. Run `free -h`.
2. Record total physical memory.
3. Record available memory.
4. Identify cache and buffer usage.
5. Inspect swap configuration.
6. Review `/proc/meminfo`.
7. Explain why used memory can be high while the system remains healthy.

### 🖆 Exercise: Find Memory-Consuming Processes

1. Run `top`.
2. Sort processes by memory usage.
3. Run `ps aux --sort=-%mem`.
4. Identify the largest processes.
5. Inspect one process using `/proc/PID/status`.
6. Compare RSS and VSZ.
7. Explain why VSZ does not represent physical RAM consumption.

### 🖆 Exercise: Monitor Swap Activity

1. Run `swapon --show`.
2. Run `free -h`.
3. Run `vmstat 1 10`.
4. Observe the `si` and `so` columns.
5. Record swap usage.
6. Explain the difference between swap allocation and active swapping.

### 🖆 Exercise: Inspect Kernel Memory

1. Run `sudo slabtop`.
2. Inspect `/proc/slabinfo`.
3. Review `Slab`, `SReclaimable`, and `SUnreclaim`.
4. Observe memory statistics over time.
5. Identify whether kernel memory growth is sustained.

### 🖆 Exercise: Investigate an Application Memory Leak

1. Select a non-critical test application.
2. Record its initial RSS.
3. Run a repeatable workload.
4. Monitor RSS over time.
5. Compare memory usage after the workload ends.
6. Use the appropriate runtime profiling tool.
7. Identify potential allocation or retention problems.

### 🖆 Exercise: Investigate OOM Events

1. Inspect kernel logs.
2. Search for OOM messages.
3. Identify any terminated processes.
4. Inspect the affected service logs.
5. Record memory availability and swap usage.
6. Recommend a corrective action.

### 🖆 Exercise: Monitor Docker Memory

1. Start a test container.
2. Run `docker stats`.
3. Inspect the container memory configuration.
4. Configure a suitable memory limit.
5. Observe memory consumption.
6. Inspect container logs and exit status.
7. Explain the difference between host memory and container memory limits.

### 🖆 Exercise: Create a Memory Monitoring Script

1. Create `memory-monitor.sh`.
2. Read `MemTotal` and `MemAvailable`.
3. Calculate memory utilization.
4. Inspect swap availability.
5. Define warning and critical thresholds.
6. Execute the script.
7. Schedule periodic monitoring.
8. Review the generated log.

# 🗁 Key Takeaways

* High memory utilization does not automatically indicate a problem because Linux uses RAM for caching.
* `MemAvailable` is generally more useful than `MemFree` when evaluating memory pressure.
* `free`, `top`, `htop`, `ps`, `vmstat`, and `sar` help monitor memory usage.
* RSS measures resident memory, while PSS accounts proportionally for shared pages.
* Continuous swap activity combined with low available memory can indicate memory pressure.
* Memory leaks can cause gradual and persistent memory growth.
* Kernel logs help identify OOM events and terminated processes.
* `slabtop` and `/proc/meminfo` help investigate kernel memory consumption.
* Docker and virtual machines require separate memory-limit and allocation analysis.
* Application profiling is essential when investigating memory leaks.
* Monitoring trends and applying appropriate resource limits help prevent recurring incidents.
* Increasing physical RAM is appropriate when normal workload requirements exceed available capacity.
