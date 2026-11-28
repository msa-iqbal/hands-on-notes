# Memory Monitoring in Linux

Memory monitoring is the process of observing how Linux uses physical memory (RAM), swap space, caches, and buffers.

Memory is a critical system resource. Insufficient available memory can cause applications to slow down, trigger swap activity, and eventually activate the Linux Out-Of-Memory (OOM) killer.

Linux uses available RAM efficiently by caching frequently accessed files and filesystem data. Therefore, low `free` memory does not necessarily indicate a memory shortage.

This guide covers practical techniques for monitoring memory usage, identifying memory-intensive processes, analyzing swap activity, and troubleshooting memory-related performance problems.

# 🗁 Understanding Linux Memory Management

Linux manages several types of memory resources.

| Memory Type | Description |
|---|---|
| Physical Memory (RAM) | Hardware memory used by the operating system and applications |
| Virtual Memory | Address space presented to processes |
| Swap Space | Disk-backed memory used to support virtual memory |
| Page Cache | RAM used to cache filesystem data |
| Buffers | Memory used for buffering certain I/O operations and metadata |
| Anonymous Memory | Memory not directly backed by files, such as heap and stack allocations |
| Shared Memory | Memory accessible by multiple processes |
| Slab Memory | Kernel memory used for internal data structures |

### 🖆 Physical Memory

Physical memory is the actual RAM installed in a computer.

Check installed memory:

```bash
sudo dmidecode --type memory
```

A simpler way to inspect memory recognized by Linux:

```bash
free -h
```

### 🖆 Virtual Memory

Virtual memory provides each process with its own virtual address space.

The operating system maps virtual memory addresses to physical memory pages or, when necessary, backing storage.

Virtual memory enables:

* Process memory isolation.
* Memory protection.
* Shared libraries.
* Memory-mapped files.
* Demand paging.
* Swap-backed memory management.

### 🖆 Page Cache

Linux uses unused RAM to cache recently accessed file data.

This improves performance by reducing repeated disk reads.

Cached memory can generally be reclaimed when applications need additional RAM.

Consequently, a system showing substantial cache usage is not necessarily experiencing memory pressure.

### 🖆 Swap Memory

Swap is disk space used as backing storage for memory pages that are not currently resident in RAM.

Linux can use swap to manage memory pressure and retain inactive pages.

Swap may be provided through:

* A dedicated swap partition.
* A swap file.
* Other supported swap-backed mechanisms.

# 🗁 Monitor Memory Usage with free

The `free` command displays physical memory and swap statistics.

Run:

```bash
free
```

Display values in human-readable units:

```bash
free -h
```

Example:

```text
               total        used        free      shared  buff/cache   available
Mem:            16Gi        5Gi         3Gi       500Mi       8Gi         10Gi
Swap:            4Gi       256Mi        3.8Gi
```

### 🖆 Understand free Output

| Column | Description |
|---|---|
| `total` | Total recognized memory |
| `used` | Memory currently used, excluding reclaimable cache according to the command's calculation |
| `free` | Completely unused memory |
| `shared` | Memory primarily used by shared-memory mechanisms |
| `buff/cache` | Memory used by buffers and cache |
| `available` | Estimated memory available for new applications without swapping |

The `available` column is especially useful when evaluating whether the system has sufficient memory for additional workloads.

### 🖆 Display Memory in Different Units

```bash
free -b
free -k
free -m
free -g
free -h
```

These options display memory in bytes, kibibytes, mebibytes, gibibytes, or automatically selected human-readable units.

### 🖆 Monitor Memory Continuously

```bash
watch -n 2 free -h
```

This refreshes memory statistics every two seconds.

### 🖆 Display Memory Statistics Repeatedly

```bash
free -h -s 2
```

The `-s` option specifies the refresh interval in seconds.

# 🗁 Monitor Memory Through /proc/meminfo

Linux exposes detailed memory information through:

```bash
cat /proc/meminfo
```

This virtual file contains kernel memory statistics.

Display selected fields:

```bash
grep -E 'MemTotal|MemFree|MemAvailable|Buffers|Cached|SwapTotal|SwapFree' /proc/meminfo
```

Example:

```text
MemTotal:       16384000 kB
MemFree:         3145728 kB
MemAvailable:   10485760 kB
Buffers:          102400 kB
Cached:          6291456 kB
SwapTotal:       4194304 kB
SwapFree:        3932160 kB
```

### 🖆 Important /proc/meminfo Fields

| Field | Description |
|---|---|
| `MemTotal` | Total usable physical memory |
| `MemFree` | Completely unused physical memory |
| `MemAvailable` | Estimated memory available for new workloads |
| `Buffers` | Memory used for kernel buffers |
| `Cached` | Memory used for filesystem page cache and related caches |
| `SwapTotal` | Total configured swap space |
| `SwapFree` | Currently unused swap space |
| `Active` | Recently used memory that is less likely to be reclaimed |
| `Inactive` | Less recently used memory |
| `Dirty` | Memory containing data waiting to be written to storage |
| `Writeback` | Memory currently being written to storage |
| `Slab` | Memory used by kernel slab allocations |
| `SReclaimable` | Reclaimable portion of slab memory |
| `SUnreclaim` | Non-reclaimable portion of slab memory |
| `PageTables` | Memory used for page tables |
| `Committed_AS` | Total amount of memory committed to processes |
| `VmallocTotal` | Total virtual memory area available for vmalloc |
| `VmallocUsed` | Virtual memory currently used by vmalloc |

### 🖆 Monitor Memory Statistics

```bash
watch -n 2 'grep -E "MemTotal|MemFree|MemAvailable|SwapTotal|SwapFree" /proc/meminfo'
```

This is useful when monitoring memory changes over time.

# 🗁 Monitor Memory with top

The `top` command displays memory usage alongside CPU and process information.

Run:

```bash
top
```

Example memory summary:

```text
MiB Mem : 16384.0 total, 3072.0 free,
          5120.0 used, 8192.0 buff/cache

MiB Swap: 4096.0 total, 3840.0 free,
          256.0 used
```

### 🖆 Sort Processes by Memory Usage

While `top` is running, press:

```text
M
```

This sorts processes by resident memory usage.

### 🖆 Understand Process Memory Fields

| Field | Description |
|---|---|
| `VIRT` | Total virtual memory associated with a process |
| `RES` | Resident memory currently occupying physical RAM |
| `SHR` | Shared resident memory |
| `%MEM` | Percentage of physical memory represented by resident memory |
| `SWAP` | Swap usage attributed to the process where supported |

A process with a large `VIRT` value does not necessarily consume an equivalent amount of physical RAM.

For practical memory consumption analysis, examine `RES`, proportional memory, and other relevant process metrics.

# 🗁 Monitor Memory with htop

`htop` provides an interactive interface for monitoring system resources and processes.

Install it:

```bash
sudo apt update
sudo apt install htop
```

Start:

```bash
htop
```

The memory and swap bars provide a visual representation of memory consumption.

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

### 🖆 Sort by Memory Usage

Press:

```text
F6
```

Select the memory-related sorting field, such as `PERCENT_MEM`.

This helps identify applications consuming the largest proportion of system memory.

# 🗁 Identify Memory-Intensive Processes

Use `ps` to list processes sorted by memory usage.

### 🖆 Display Top Memory Consumers

```bash
ps aux --sort=-%mem | head
```

Display selected fields:

```bash
ps -eo pid,ppid,comm,%mem,rss,vsz --sort=-%mem | head
```

Example:

```text
PID    PPID   COMMAND       %MEM      RSS      VSZ
1520   1100   chrome        12.5   2048000  8000000
2040   1100   node           8.0   1310720  5000000
3200   1100   python         4.5    737280  3000000
```

### 🖆 Understand RSS and VSZ

| Field | Meaning |
|---|---|
| `RSS` | Resident Set Size: physical memory currently occupied by the process |
| `VSZ` | Virtual memory size: total virtual address space associated with the process |
| `%MEM` | Percentage of physical memory represented by the process's resident memory |

RSS is measured in kilobytes by `ps`.

VSZ can include memory that is reserved, mapped, shared, or not currently resident in RAM.

### 🖆 Inspect a Specific Process

```bash
ps -p 1520 -o pid,comm,%mem,rss,vsz
```

Replace `1520` with the actual process ID.

### 🖆 Inspect Process Memory Details

```bash
cat /proc/1520/status
```

Display selected memory information:

```bash
grep -E 'VmPeak|VmSize|VmRSS|VmData|VmSwap|RssAnon|RssFile|RssShmem' /proc/1520/status
```

These fields provide more detail about the process's memory consumption.

# 🗁 Inspect Process Memory with pmap

`pmap` displays the memory mappings of a process.

Run:

```bash
pmap 1520
```

Display extended information:

```bash
pmap -x 1520
```

Example:

```text
Address           Kbytes     RSS   Dirty Mode  Mapping
0000555555554000     512     512       0 r-x-- application
0000555555753000     128     128     128 rw--- application
00007ffff7c00000    2048    1024       0 r-x-- libc.so.6
```

Important columns:

* `Kbytes`: Size of the memory mapping.
* `RSS`: Resident memory for the mapping.
* `Dirty`: Modified pages.
* `Mode`: Memory mapping permissions.
* `Mapping`: Executable, library, or anonymous mapping name.

`pmap` is useful for investigating processes with unexpectedly high memory usage.

# 🗁 Monitor Swap Usage

Swap provides additional virtual memory backing when physical memory is insufficient or when the kernel moves inactive pages out of RAM.

### 🖆 Display Swap Summary

```bash
free -h
```

### 🖆 Display Active Swap Areas

```bash
swapon --show
```

Example:

```text
NAME       TYPE      SIZE  USED  PRIO
/swapfile  file        4G  256M    -2
```

### 🖆 Display Swap Devices

```bash
cat /proc/swaps
```

### 🖆 Monitor Swap Activity

Install `sysstat`:

```bash
sudo apt install sysstat
```

Run:

```bash
sar -W 2
```

This displays swap-in and swap-out activity at regular intervals.

Another option:

```bash
vmstat 2
```

Important `vmstat` columns:

| Column | Description |
|---|---|
| `si` | Memory swapped in from disk per second |
| `so` | Memory swapped out to disk per second |
| `swpd` | Amount of swap space currently used |

Sustained swap activity combined with low available RAM may indicate memory pressure.

However, nonzero swap usage alone does not prove that the system is experiencing a performance problem.

# 🗁 Monitor Memory with vmstat

`vmstat` provides a combined view of memory, processes, swap, I/O, and CPU activity.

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
procs -----------memory---------- ---swap-- -----io---- --system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0 262144 3000000 100000 5000000  0    0    10    20  200  400 20 10 65  5  0
```

Important memory columns:

* `swpd`: Used swap memory.
* `free`: Unused physical memory.
* `buff`: Buffer memory.
* `cache`: Cache memory.
* `si`: Swap-in activity.
* `so`: Swap-out activity.

The first report may include averages since system startup. Subsequent reports represent activity over the requested interval.

# 🗁 Understand Linux Memory Pressure

Memory pressure occurs when the system cannot easily satisfy memory allocation requests using available and reclaimable memory.

Possible symptoms include:

* Applications becoming unresponsive.
* Increased swap activity.
* High memory reclaim activity.
* Slower application response times.
* Processes being terminated by the OOM killer.

### 🖆 Check Memory Availability

```bash
free -h
```

Focus on:

* `available` memory.
* Swap usage.
* Changes in memory consumption over time.

### 🖆 Inspect Memory Pressure Information

Modern Linux kernels expose memory pressure statistics through:

```bash
cat /proc/pressure/memory
```

Example:

```text
some avg10=0.25 avg60=0.10 avg300=0.05 total=123456
full avg10=0.00 avg60=0.00 avg300=0.00 total=1234
```

The pressure stall information (PSI) interface reports how much time tasks spend stalled because of memory resource pressure.

* `some`: At least some tasks are stalled.
* `full`: All non-idle tasks in the monitored group are stalled simultaneously.

The `avg10`, `avg60`, and `avg300` values represent average stall percentages over different time windows.

PSI is particularly useful for diagnosing performance problems that are not obvious from memory usage alone.

# 🗁 Monitor Kernel Memory and Slab Usage

The Linux kernel allocates memory for internal objects such as filesystem metadata, networking structures, and other kernel data.

This memory is commonly managed through slab allocators.

### 🖆 Display Slab Statistics

```bash
cat /proc/slabinfo
```

A more readable summary can be obtained with:

```bash
slabtop
```

Install the required package if necessary:

```bash
sudo apt install procps
```

Start:

```bash
sudo slabtop
```

Useful fields include:

* Cache name.
* Active objects.
* Total objects.
* Object size.
* Cache size.
* Memory usage.

### 🖆 Inspect Slab Memory

```bash
grep -E 'Slab|SReclaimable|SUnreclaim' /proc/meminfo
```

A growing slab allocation may be normal under heavy kernel activity. Unexpected growth over time can justify further investigation.

# 🗁 Monitor Memory with sar

`sar` is part of the `sysstat` package and can collect historical memory statistics.

Install:

```bash
sudo apt install sysstat
```

Display memory utilization:

```bash
sar -r
```

Collect memory statistics every two seconds:

```bash
sar -r 2
```

Collect five reports:

```bash
sar -r 2 5
```

Display swap statistics:

```bash
sar -S 2
```

Display paging statistics:

```bash
sar -B 2
```

These reports help investigate memory consumption, swap usage, and page activity over time.

Historical records are particularly useful when an application gradually consumes memory or when a performance issue occurs intermittently.

# 🗁 Monitor Out-Of-Memory Events

The Linux Out-Of-Memory (OOM) killer is a kernel mechanism that terminates selected processes when the system cannot recover enough memory to satisfy allocation requirements.

### 🖆 Search Kernel Logs for OOM Events

```bash
sudo journalctl -k | grep -i -E 'out of memory|oom|killed process'
```

Alternatively:

```bash
dmesg -T | grep -i -E 'out of memory|oom|killed process'
```

Example:

```text
Out of memory: Killed process 1520 (node)
total-vm:5000000kB, anon-rss:2000000kB
```

### 🖆 Inspect Recent Kernel Messages

```bash
sudo journalctl -k -n 100
```

### 🖆 Inspect OOM Score

Linux assigns processes an OOM score used by the kernel when selecting a process to terminate.

Display the score for a process:

```bash
cat /proc/1520/oom_score
```

Display the OOM adjustment:

```bash
cat /proc/1520/oom_score_adj
```

The adjustment value influences the process's relative likelihood of being selected.

OOM behavior can also be affected by memory cgroups, system configuration, and allocation constraints.

# 🗁 Monitor Memory in Containers

Containers often have memory limits that differ from the host's total physical RAM.

A container can run out of memory even when the host still has available memory.

### 🖆 Monitor Docker Container Memory

```bash
docker stats
```

Display a single snapshot:

```bash
docker stats --no-stream
```

Example:

```text
CONTAINER ID   NAME       CPU %   MEM USAGE / LIMIT
a1b2c3d4       app        15.0%   512MiB / 1GiB
```

### 🖆 Inspect Container Memory Limits

```bash
docker inspect CONTAINER_NAME
```

Display the configured memory limit:

```bash
docker inspect -f '{{.HostConfig.Memory}}' CONTAINER_NAME
```

A value of `0` generally indicates no explicit memory limit configured through that Docker setting.

### 🖆 Inspect cgroup Memory Information

On systems using cgroup v2:

```bash
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.events
```

For a container, the relevant cgroup files may be located under its own cgroup directory rather than the root cgroup.

Important files:

| File | Purpose |
|---|---|
| `memory.current` | Current memory usage |
| `memory.max` | Maximum permitted memory |
| `memory.events` | Memory limit and OOM event counters |
| `memory.stat` | Detailed memory statistics |
| `memory.swap.current` | Current swap usage |

Container memory accounting depends on the active cgroup version and runtime configuration.

# 🗁 Memory Monitoring with watch

The `watch` command repeatedly executes another command and refreshes its output.

### 🖆 Monitor General Memory Usage

```bash
watch -n 2 free -h
```

### 🖆 Monitor Swap Usage

```bash
watch -n 2 swapon --show
```

### 🖆 Monitor Available Memory

```bash
watch -n 2 'grep -E "MemAvailable|MemFree|SwapFree" /proc/meminfo'
```

### 🖆 Monitor a Specific Process

```bash
watch -n 2 'ps -p 1520 -o pid,comm,%mem,rss,vsz'
```

Replace the process ID with the actual PID.

# 🗁 Common Memory Monitoring Problems

### 🖆 Low Free Memory

Low `MemFree` does not necessarily mean that RAM is exhausted.

Linux uses unused memory for filesystem caches and buffers.

Check:

```bash
free -h
```

Focus on `MemAvailable` rather than `MemFree` alone.

### 🖆 High Swap Usage

Inspect swap:

```bash
free -h
swapon --show
```

Monitor active swap operations:

```bash
vmstat 2
```

Sustained swap-in and swap-out activity can indicate memory pressure.

Investigate memory-intensive processes:

```bash
ps aux --sort=-%mem | head
```

### 🖆 Application Memory Usage Keeps Increasing

Inspect the process:

```bash
ps -p 1520 -o pid,comm,%mem,rss,vsz
```

Monitor its memory over time:

```bash
watch -n 2 'grep -E "VmRSS|VmSize|VmSwap" /proc/1520/status'
```

A continuously increasing RSS may indicate growing application memory usage. Confirm the cause using application-level profiling before concluding that a memory leak exists.

### 🖆 Application Is Killed Unexpectedly

Search kernel logs:

```bash
sudo journalctl -k | grep -i -E 'oom|killed process'
```

Inspect memory availability and swap activity around the event.

For containerized workloads, also inspect the container's memory limit and cgroup event counters.

### 🖆 High Kernel Memory Usage

Inspect slab allocations:

```bash
sudo slabtop
```

Check:

```bash
grep -E 'Slab|SReclaimable|SUnreclaim' /proc/meminfo
```

Investigate kernel objects and workloads if memory usage grows unexpectedly.

# 🗁 Practical Memory Monitoring Workflow

Follow this sequence when investigating a Linux system experiencing memory-related performance problems.

### 🖆 Step 1: Check Overall Memory Usage

```bash
free -h
```

Inspect total, used, available, and swap memory.

### 🖆 Step 2: Inspect Detailed Memory Statistics

```bash
cat /proc/meminfo
```

Identify cache, buffers, slab, and available memory.

### 🖆 Step 3: Identify Memory-Intensive Processes

```bash
ps aux --sort=-%mem | head
```

### 🖆 Step 4: Inspect the Process

```bash
cat /proc/PID/status
```

Replace `PID` with the process ID.

### 🖆 Step 5: Check Swap Activity

```bash
vmstat 2
```

### 🖆 Step 6: Inspect Memory Pressure

```bash
cat /proc/pressure/memory
```

### 🖆 Step 7: Check Kernel OOM Events

```bash
sudo journalctl -k | grep -i -E 'oom|killed process'
```

### 🖆 Step 8: Review Historical Memory Statistics

```bash
sar -r
sar -S
sar -B
```

Use the results together to determine whether the issue is caused by application memory consumption, memory pressure, swap activity, kernel allocations, or container limits.

# 🗁 Useful Memory Monitoring Commands

| Command | Purpose |
|---|---|
| `free -h` | Display RAM and swap usage |
| `cat /proc/meminfo` | Display detailed memory statistics |
| `top` | Monitor process memory usage |
| `htop` | Interactive memory monitoring |
| `ps aux --sort=-%mem` | Find memory-intensive processes |
| `cat /proc/PID/status` | Inspect process memory information |
| `pmap -x PID` | Inspect process memory mappings |
| `swapon --show` | Display active swap areas |
| `vmstat 2` | Monitor memory and swap activity |
| `sar -r` | Display memory utilization statistics |
| `sar -S` | Display swap statistics |
| `sar -B` | Display paging statistics |
| `slabtop` | Monitor kernel slab allocations |
| `cat /proc/pressure/memory` | Display memory pressure statistics |
| `docker stats` | Monitor container resource usage |
| `journalctl -k` | Inspect kernel messages and OOM events |
| `watch` | Repeatedly execute monitoring commands |

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Physical Memory

1. Run `free -h`.
2. Identify total RAM.
3. Compare free memory with available memory.
4. Identify the amount of memory used for buffers and cache.
5. Check configured swap space.

### 🖆 Exercise: Inspect Detailed Memory Statistics

1. Run `cat /proc/meminfo`.
2. Identify `MemTotal`.
3. Identify `MemAvailable`.
4. Check `Cached` and `Buffers`.
5. Identify `SwapTotal` and `SwapFree`.

### 🖆 Exercise: Identify Memory-Intensive Processes

1. Run:

```bash
ps aux --sort=-%mem | head
```

1. Identify the process using the most RAM.
2. Inspect its PID.
3. Run:

```bash
cat /proc/PID/status
```

1. Compare RSS and virtual memory usage.

### 🖆 Exercise: Monitor Swap Activity

1. Run:

```bash
swapon --show
```

1. Open another terminal.
2. Run:

```bash
vmstat 2
```

1. Observe `si` and `so`.
2. Determine whether swap activity is occurring.

### 🖆 Exercise: Inspect Memory Pressure

Run:

```bash
cat /proc/pressure/memory
```

Identify the `some` and `full` statistics.

Observe how memory pressure changes during normal application workloads.

### 🖆 Exercise: Monitor a Docker Container

1. Start a container running an application.
2. Run:

```bash
docker stats
```

1. Identify its memory usage and limit.
2. Compare container memory consumption with host memory availability.
3. Inspect its configured memory limit.

# 🗁 Knowledge Check

1. What is the difference between physical memory and virtual memory?
2. Why does Linux use unused RAM for filesystem caching?
3. What does `MemAvailable` represent?
4. Which command displays detailed memory statistics?
5. What is the difference between RSS and VSZ?
6. What is swap memory?
7. Which `vmstat` columns indicate swap-in and swap-out activity?
8. What is the purpose of the Linux OOM killer?
9. What information does `/proc/PID/status` provide?
10. Why can a Docker container experience an OOM event while the host still has available RAM?
11. What does `/proc/pressure/memory` report?
12. Which command is useful for investigating kernel slab allocations?

# 🗁 Key Takeaways

* Linux uses RAM for applications, kernel operations, buffers, and filesystem caching.
* Low free memory does not necessarily indicate a memory shortage.
* `free -h` provides a quick overview of physical memory and swap.
* `/proc/meminfo` exposes detailed system memory statistics.
* `top`, `htop`, and `ps` help identify memory-intensive processes.
* RSS represents resident physical memory, while VSZ represents virtual address space.
* Swap supports virtual memory management, but sustained swap activity may indicate memory pressure.
* `vmstat` and `sar` help investigate memory and paging activity.
* PSI provides information about time lost to memory pressure.
* The OOM killer terminates selected processes when memory cannot be recovered sufficiently.
* Container memory limits must be monitored separately from host memory availability.
* Combining process, kernel, swap, and pressure statistics provides a more accurate memory diagnosis.

# 🗁 Further Reading

* [Linux proc filesystem documentation](https://docs.kernel.org/filesystems/proc.html)
* [Linux memory management documentation](https://docs.kernel.org/admin-guide/mm/)
* [Linux pressure stall information documentation](https://docs.kernel.org/accounting/psi.html)
* [Linux cgroup v2 documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html)
* [procps-ng documentation](https://gitlab.com/procps-ng/procps)
* [sysstat documentation](https://sysstat.github.io/)
* [Docker resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
