# Memory Monitoring

Memory monitoring is the process of observing how an operating system uses physical memory, virtual memory, swap space, and memory-related resources.

Memory is essential for running applications, maintaining processes, caching files, and supporting kernel operations.

Effective memory monitoring helps administrators identify memory pressure, excessive swapping, memory leaks, and insufficient system capacity.

# 🗁 Memory Monitoring Fundamentals

### 🖆 What Is Memory Utilization?

Memory utilization describes how physical memory is being used by the operating system and running applications.

Common memory categories include:

| Category | Description |
|---|---|
| Total | Total physical memory available to the operating system |
| Used | Memory currently in use |
| Free | Memory that is currently unused |
| Available | Estimated memory available for new workloads without swapping |
| Cached | Memory used for caching filesystem data |
| Buffers | Memory used for certain block-device buffering operations |
| Shared | Memory shared between processes |
| Swap | Disk-backed memory used to extend virtual memory |

### 🖆 Free Memory vs Available Memory

Free memory and available memory are not the same.

**Free memory** represents physical memory that is currently unused.

**Available memory** estimates how much memory can be allocated to new applications without significant swapping.

Linux uses otherwise unused memory for filesystem caches to improve performance.

Therefore, low free memory does not automatically indicate a memory shortage.

### 🖆 Memory Utilization Example

Consider a system with 16 GiB of physical memory:

```text
Total Memory:       16 GiB
Used Memory:         7 GiB
Free Memory:         1 GiB
Cached Memory:       6 GiB
Other Available:     2 GiB
```

The system may still have sufficient available memory because some cached memory can be reclaimed when applications need it.

# 🗁 Linux Memory Architecture

Linux manages physical memory through several kernel subsystems.

### 🖆 Physical Memory

Physical memory refers to the actual RAM installed in the computer.

The kernel manages physical memory pages and allocates them to processes, kernel components, and caches.

Inspect physical memory:

```bash
cat /proc/meminfo
```

### 🖆 Virtual Memory

Virtual memory provides each process with its own virtual address space.

The operating system and processor memory-management hardware translate virtual addresses into physical memory addresses.

Virtual memory provides:

* Process memory isolation.
* Address-space abstraction.
* Demand paging.
* Memory mapping.
* Shared memory.
* Memory protection.

### 🖆 Memory Pages

Linux manages memory using fixed-size units called pages.

The default page size depends on the processor architecture and kernel configuration.

Display the system page size:

```bash
getconf PAGE_SIZE
```

Example output:

```text
4096
```

This represents a page size of 4096 bytes, or 4 KiB.

### 🖆 Page Cache

The page cache stores filesystem data in RAM to reduce repeated storage access.

Benefits include:

* Faster file reads.
* Reduced disk I/O.
* Improved application performance.
* Efficient memory utilization.

Linux can reclaim much of the page cache when applications require additional memory.

# 🗁 Linux Memory Monitoring Tools

Linux provides several command-line utilities for inspecting memory usage.

### 🖆 free

The `free` command displays physical and swap memory information.

Run:

```bash
free
```

Human-readable output:

```bash
free -h
```

Refresh every second:

```bash
free -h -s 1
```

Example:

```text
               total        used        free
Mem:             16Gi        8Gi         1Gi
Swap:             4Gi        0B          4Gi
```

The exact columns vary by procps version. Pay particular attention to the `available` column when evaluating memory pressure.

### 🖆 /proc/meminfo

The `/proc/meminfo` file provides detailed kernel memory statistics.

Display all available fields:

```bash
cat /proc/meminfo
```

Display selected fields:

```bash
grep -E 'MemTotal|MemFree|MemAvailable|Buffers|Cached|SwapTotal|SwapFree' /proc/meminfo
```

Important fields:

| Field | Description |
|---|---|
| MemTotal | Total usable physical memory |
| MemFree | Completely unused physical memory |
| MemAvailable | Estimated memory available for new workloads |
| Buffers | Buffer memory |
| Cached | Filesystem cache |
| SwapTotal | Total configured swap space |
| SwapFree | Currently unused swap space |
| Dirty | Memory containing modified data awaiting writeback |
| Slab | Kernel memory used for caches |

### 🖆 top

The `top` command displays memory utilization and process memory consumption.

Run:

```bash
top
```

Memory-related fields include:

* VIRT: Virtual memory size.
* RES: Resident physical memory.
* SHR: Shared memory.
* %MEM: Percentage of physical memory used.

Press `M` to sort processes by memory usage.

### 🖆 htop

`htop` provides an interactive interface for monitoring memory and processes.

Run:

```bash
htop
```

It can display:

* Total memory.
* Used memory.
* Available memory.
* Swap utilization.
* Process memory consumption.
* Process hierarchy.

### 🖆 vmstat

The `vmstat` command reports memory, process, paging, and CPU statistics.

Run:

```bash
vmstat 1
```

Important memory fields:

| Field | Description |
|---|---|
| swpd | Virtual memory currently used |
| free | Idle physical memory |
| buff | Buffer memory |
| cache | Cache memory |
| si | Swap-in activity |
| so | Swap-out activity |

The first output row generally represents averages since boot. Subsequent rows show activity during the specified intervals.

# 🗁 Swap Memory Monitoring

Swap is disk-backed storage used as an extension of virtual memory.

When physical memory becomes constrained, Linux can move certain memory pages to swap space.

### 🖆 What Is Swap?

Swap provides additional virtual memory capacity beyond physical RAM.

Swap can be implemented as:

* A dedicated swap partition.
* A swap file.
* A supported swap-backed storage mechanism.

Swap is significantly slower than RAM when backed by conventional storage devices.

### 🖆 Check Swap Usage

Display swap information:

```bash
swapon --show
```

Display total and available swap:

```bash
free -h
```

Inspect swap configuration:

```bash
cat /proc/swaps
```

### 🖆 Monitor Swap Activity

Run:

```bash
vmstat 1
```

Observe:

* `si`: Memory transferred from swap into RAM.
* `so`: Memory transferred from RAM into swap.

Sustained swap activity can indicate memory pressure.

However, nonzero swap usage alone does not necessarily indicate a problem. Linux may retain infrequently used pages in swap even when sufficient RAM is available.

### 🖆 Swap Usage vs Swap Activity

| Metric | Meaning |
|---|---|
| Swap used | Amount of swap space currently occupied |
| Swap-in | Data being read from swap |
| Swap-out | Data being written to swap |
| Swap pressure | Frequent paging caused by memory constraints |

Monitoring actual swap activity is often more useful than examining swap usage alone.

# 🗁 Memory Pressure

Memory pressure occurs when applications and kernel components compete for limited available physical memory.

### 🖆 Symptoms of Memory Pressure

* Available memory remains very low.
* Sustained swap-in and swap-out activity.
* Applications experience increased latency.
* Processes are terminated by the OOM killer.
* Memory allocation failures occur.
* System responsiveness deteriorates.

### 🖆 Linux OOM Killer

The Out-of-Memory (OOM) killer is a Linux kernel mechanism that terminates selected processes when the system cannot satisfy memory requirements.

Inspect kernel logs:

```bash
dmesg | grep -i -E 'out of memory|oom|killed process'
```

Inspect system journal messages:

```bash
journalctl -k | grep -i -E 'oom|out of memory'
```

### 🖆 Memory Pressure Stall Information

Linux provides Pressure Stall Information (PSI) to measure time spent waiting for system resources.

Inspect memory pressure:

```bash
cat /proc/pressure/memory
```

Example:

```text
some avg10=0.50 avg60=0.30 avg300=0.10 total=123456
full avg10=0.10 avg60=0.05 avg300=0.02 total=45678
```

Important fields:

| Field | Description |
|---|---|
| some | Percentage of time at least some tasks were stalled |
| full | Percentage of time all non-idle tasks were simultaneously stalled |
| avg10 | Average pressure over 10 seconds |
| avg60 | Average pressure over 60 seconds |
| avg300 | Average pressure over 300 seconds |
| total | Cumulative stall time in microseconds |

PSI provides additional information about the impact of resource contention on workloads.

# 🗁 Process Memory Monitoring

Processes use memory for executable code, data, stacks, shared libraries, and mapped files.

Monitoring process-level memory helps identify memory-intensive applications.

### 🖆 Process Memory with ps

Display processes sorted by memory consumption:

```bash
ps aux --sort=-%mem | head -10
```

Display selected memory fields:

```bash
ps -eo pid,comm,vsz,rss,%mem --sort=-rss | head
```

Important fields:

| Field | Description |
|---|---|
| PID | Process identifier |
| VSZ | Virtual memory size |
| RSS | Resident physical memory |
| %MEM | Percentage of physical memory |
| COMMAND | Process command |

### 🖆 Process Memory with pmap

The `pmap` command displays a process's memory mappings.

Run:

```bash
pmap -x 1234
```

Replace `1234` with the target process ID.

It provides information about memory mappings and their sizes.

### 🖆 Process Memory with smaps

The `/proc` filesystem exposes detailed process memory information.

Example:

```bash
cat /proc/1234/smaps
```

A summarized view is available through:

```bash
cat /proc/1234/smaps_rollup
```

Important fields include:

* Rss.
* Pss.
* Shared_Clean.
* Shared_Dirty.
* Private_Clean.
* Private_Dirty.

PSS, or Proportional Set Size, accounts for shared memory by distributing its cost across processes.

It is often more useful than simply adding RSS values when analyzing shared memory usage.

# 🗁 Memory Leaks

A memory leak occurs when an application retains memory that it no longer needs and fails to release it.

Over time, leaked memory can increase application memory consumption and contribute to system memory pressure.

### 🖆 Common Causes

* Missing memory deallocation.
* Unreleased object references.
* Incorrect resource lifecycle management.
* Unbounded caches.
* Circular references in systems without effective cycle collection.
* Memory retained by long-running processes.

### 🖆 Identify Memory Growth

Monitor process memory:

```bash
watch -n 2 'ps -eo pid,comm,rss,%mem --sort=-rss | head'
```

Inspect a process:

```bash
cat /proc/1234/status
```

Look for:

```text
VmSize
VmRSS
VmData
VmSwap
```

A continuously increasing RSS value may indicate a memory leak, but it should be investigated alongside workload changes, cache behavior, and normal memory allocation patterns.

### 🖆 Memory Leak Investigation Tools

| Tool | Purpose |
|---|---|
| Valgrind | Detect memory errors and leaks |
| AddressSanitizer | Detect memory safety problems |
| Heaptrack | Analyze heap allocation behavior |
| Massif | Profile heap memory usage |
| pmap | Inspect process memory mappings |

Example with Valgrind:

```bash
valgrind --leak-check=full ./application
```

Use the appropriate debugging tool for the programming language and application runtime.

# 🗁 Kernel Memory Monitoring

The Linux kernel also consumes memory for internal operations.

Kernel memory is used for:

* Slab allocation.
* Kernel stacks.
* Page tables.
* Network buffers.
* Device drivers.
* Filesystem metadata.

### 🖆 Slab Memory

Slab allocation provides efficient memory management for frequently used kernel objects.

Inspect slab memory:

```bash
cat /proc/slabinfo
```

Use `slabtop`:

```bash
sudo slabtop
```

### 🖆 Kernel Memory Statistics

Inspect selected kernel memory fields:

```bash
grep -E 'Slab|SReclaimable|SUnreclaim|KernelStack|PageTables' /proc/meminfo
```

Important fields:

| Field | Description |
|---|---|
| Slab | Total slab memory |
| SReclaimable | Reclaimable slab memory |
| SUnreclaim | Non-reclaimable slab memory |
| KernelStack | Memory used by kernel stacks |
| PageTables | Memory used for page tables |

Unexpected kernel memory growth may indicate workload changes, excessive caching, or a kernel or driver issue.

# 🗁 Huge Pages Monitoring

Huge pages are memory pages larger than the default base page size.

They can reduce page-table overhead and Translation Lookaside Buffer (TLB) pressure for certain workloads.

Huge pages are commonly used in:

* Databases.
* Virtualization.
* High-performance computing.
* Memory-intensive applications.

### 🖆 Inspect Huge Page Information

Run:

```bash
grep -i huge /proc/meminfo
```

Important fields:

| Field | Description |
|---|---|
| HugePages_Total | Configured huge pages |
| HugePages_Free | Unallocated huge pages |
| HugePages_Rsvd | Reserved huge pages |
| HugePages_Surp | Surplus huge pages |
| Hugepagesize | Huge page size |

### 🖆 Transparent Huge Pages

Transparent Huge Pages (THP) allow the Linux kernel to manage larger memory pages automatically when appropriate.

Inspect THP configuration:

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
```

Inspect THP statistics:

```bash
grep -i thp /proc/vmstat
```

THP behavior should be evaluated according to workload characteristics, particularly for databases and latency-sensitive applications.

# 🗁 Memory Monitoring in Virtual Machines

Virtual machines have guest-visible memory that is managed by both the guest operating system and the hypervisor.

### 🖆 Guest Memory

The guest operating system sees a configured amount of RAM.

For example:

```text
Virtual Machine Memory: 8 GiB

Guest OS:
  Total Memory: 8 GiB
  Used Memory: 5 GiB
  Available Memory: 3 GiB
```

Guest memory statistics describe memory from the guest operating system's perspective.

### 🖆 Host Memory

The hypervisor consumes physical memory to support virtual machines and its own operations.

The host may use techniques such as:

* Memory overcommitment.
* Ballooning.
* Memory sharing.
* Hypervisor-level swapping.

These features depend on the virtualization platform.

### 🖆 Memory Ballooning

Memory ballooning allows a hypervisor to reclaim memory from a guest through a guest driver.

The guest operating system sees memory pressure and may release memory pages.

The hypervisor can then use the reclaimed physical memory elsewhere.

### 🖆 Monitor Host and Guest Memory

Monitor memory inside the guest:

```bash
free -h
```

Monitor host memory:

```bash
free -h
```

The commands are the same, but the results describe different operating system environments.

Use hypervisor monitoring tools to inspect:

* Configured VM memory.
* Actual host memory consumption.
* Ballooned memory.
* Host swapping.
* Memory overcommitment.

# 🗁 Memory Monitoring with Prometheus

Prometheus can collect Linux memory metrics through Node Exporter.

### 🖆 Important Memory Metrics

| Metric | Description |
|---|---|
| `node_memory_MemTotal_bytes` | Total memory |
| `node_memory_MemFree_bytes` | Free memory |
| `node_memory_MemAvailable_bytes` | Available memory |
| `node_memory_Buffers_bytes` | Buffer memory |
| `node_memory_Cached_bytes` | Cached memory |
| `node_memory_SwapTotal_bytes` | Total swap |
| `node_memory_SwapFree_bytes` | Free swap |

### 🖆 Calculate Memory Utilization

PromQL query:

```promql
100 * (
  1 -
  node_memory_MemAvailable_bytes
  /
  node_memory_MemTotal_bytes
)
```

This calculates the percentage of memory not estimated to be available for new allocations.

### 🖆 Monitor Swap Utilization

```promql
100 * (
  1 -
  node_memory_SwapFree_bytes
  /
  node_memory_SwapTotal_bytes
)
```

This query requires nonzero configured swap space.

### 🖆 Monitor Memory Availability

```promql
node_memory_MemAvailable_bytes
```

Visualize the metric in Grafana to observe memory availability over time.

# 🗁 Memory Monitoring Best Practices

* Monitor available memory instead of relying only on free memory.
* Track swap-in and swap-out activity.
* Identify processes with unusually high memory consumption.
* Monitor OOM killer events.
* Track memory pressure using PSI.
* Establish memory usage baselines.
* Investigate sustained memory growth.
* Monitor kernel memory and slab usage.
* Consider cache behavior when interpreting memory utilization.
* Monitor both host and guest memory in virtualized environments.
* Configure alerts based on workload requirements.
* Maintain sufficient memory capacity for peak workloads.

# 🗁 Practical Labs

### 🖆 Lab: Inspect Physical Memory

Objective: Understand physical memory utilization.

Run:

```bash
free -h
```

Inspect detailed information:

```bash
cat /proc/meminfo
```

Tasks:

* Identify total physical memory.
* Record free memory.
* Record available memory.
* Inspect cached memory.
* Identify total and free swap.

### 🖆 Lab: Monitor Memory Activity

Objective: Observe memory changes over time.

Run:

```bash
vmstat 1
```

In another terminal:

```bash
watch -n 1 free -h
```

Tasks:

* Observe available memory.
* Inspect swap-in and swap-out activity.
* Monitor buffer and cache changes.
* Identify memory pressure indicators.

### 🖆 Lab: Identify Memory-Intensive Processes

Objective: Find processes consuming the most memory.

Run:

```bash
ps aux --sort=-%mem | head -10
```

Inspect process memory:

```bash
ps -eo pid,comm,vsz,rss,%mem --sort=-rss | head
```

Tasks:

* Identify the largest memory consumer.
* Record its PID.
* Compare VSZ and RSS.
* Investigate whether its memory usage is expected.

### 🖆 Lab: Monitor Swap Activity

Objective: Understand swap utilization and activity.

Run:

```bash
swapon --show
```

```bash
vmstat 1
```

Tasks:

* Identify configured swap devices.
* Record swap capacity.
* Observe swap-in activity.
* Observe swap-out activity.
* Explain why swap usage alone does not prove memory pressure.

### 🖆 Lab: Inspect Memory Pressure

Objective: Understand Linux Pressure Stall Information.

Run:

```bash
cat /proc/pressure/memory
```

Tasks:

* Inspect `some` pressure.
* Inspect `full` pressure.
* Compare the 10-second and 60-second averages.
* Observe how pressure changes during workload activity.

### 🖆 Lab: Inspect Kernel Memory

Objective: Understand kernel memory allocation.

Run:

```bash
grep -E 'Slab|SReclaimable|SUnreclaim|KernelStack|PageTables' /proc/meminfo
```

Inspect slab information:

```bash
sudo slabtop
```

Tasks:

* Record slab memory.
* Compare reclaimable and unreclaimable memory.
* Identify major slab consumers.
* Explain why kernel memory is part of total memory consumption.

# 🗁 Summary

Memory monitoring provides visibility into physical memory, virtual memory, swap usage, process allocations, and kernel memory behavior.

Important concepts include:

* Physical and virtual memory.
* Free memory and available memory.
* Page cache.
* Swap monitoring.
* Memory pressure and OOM events.
* Process memory analysis.
* Memory leak detection.
* Kernel memory and huge pages.
* Virtual machine memory management.
* Prometheus memory metrics.

Effective memory monitoring helps prevent memory exhaustion, diagnose performance problems, and maintain stable operating system workloads.
