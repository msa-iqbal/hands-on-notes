# top — Real-Time Process Monitoring

The `top` command provides a real-time, interactive view of Linux system processes and resource utilization.

Unlike `ps`, which normally displays a snapshot, `top` continuously refreshes its output.

System administrators and developers use `top` to:

* Monitor CPU utilization.
* Monitor memory and swap usage.
* Identify resource-intensive processes.
* Inspect process states.
* Observe system load averages.
* Monitor process activity over time.
* Change process priorities.
* Manage processes interactively.

# 🗁 Understand the top Command

The basic syntax is:

```bash
top [OPTIONS]
```

Start the monitoring interface:

```bash
top
```

Example output:

```text
top - 10:25:30 up 2 days,  3:15,  2 users,  load average: 0.42, 0.35, 0.28
Tasks: 180 total,   2 running, 178 sleeping,   0 stopped,   0 zombie
%Cpu(s):  8.2 us,  2.1 sy,  0.0 ni, 89.2 id,  0.3 wa,  0.0 hi,  0.2 si,  0.0 st
MiB Mem :  15884.0 total,   4200.0 free,   6500.0 used,   5184.0 buff/cache
MiB Swap:   2048.0 total,   2048.0 free,      0.0 used.   8500.0 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   1250 root      20   0  250000  45000  12000 S   2.0   0.3   0:12.50 nginx
   1842 dev       20   0  800000 120000  30000 S   5.0   0.7   1:25.30 node
   2195 dev       20   0   12000   5000   3000 R   1.0   0.0   0:00.20 top
```

The interface has two major areas:

1. System summary: CPU, memory, swap, uptime, load average, and task counts.
2. Process list: individual process information and resource usage.

# 🗁 Understand the System Summary

The system summary provides an overview of the machine.

**Uptime and load average**

Example:

```text
top - 10:25:30 up 2 days, 3:15, 2 users, load average: 0.42, 0.35, 0.28
```

| Field | Meaning |
|---|---|
| `10:25:30` | Current system time |
| `up 2 days, 3:15` | System uptime |
| `2 users` | Logged-in user sessions |
| `0.42` | Load average over 1 minute |
| `0.35` | Load average over 5 minutes |
| `0.28` | Load average over 15 minutes |

Load average represents the average number of tasks that are runnable or waiting in uninterruptible sleep.

It is not a direct CPU percentage.

Interpretation depends on the number of logical CPUs. For example, a load average of `4.0` has a different implication on a four-CPU system than on a sixteen-CPU system.

Check available logical CPUs:

```bash
nproc
```

Inspect CPU information:

```bash
lscpu
```

**Task summary**

Example:

```text
Tasks: 180 total, 2 running, 178 sleeping, 0 stopped, 0 zombie
```

| State | Meaning |
|---|---|
| Running | Currently executing or runnable |
| Sleeping | Waiting for an event |
| Stopped | Suspended or traced |
| Zombie | Terminated but not yet reaped by its parent |

A high number of sleeping processes is normal on many systems. Investigate unexpected increases in stopped or zombie processes.

# 🗁 Understand CPU Utilization

Example:

```text
%Cpu(s): 8.2 us, 2.1 sy, 0.0 ni, 89.2 id, 0.3 wa, 0.0 hi, 0.2 si, 0.0 st
```

Important CPU fields:

| Field | Meaning |
|---|---|
| `us` | Time executing user-space processes |
| `sy` | Time executing kernel code |
| `ni` | Time executing niced user-space processes |
| `id` | Idle CPU time |
| `wa` | Time waiting for I/O |
| `hi` | Hardware interrupt processing |
| `si` | Software interrupt processing |
| `st` | CPU time taken by the hypervisor from a virtual machine |

These values help identify different CPU bottlenecks.

Examples:

* High `us`: user applications are consuming CPU.
* High `sy`: kernel operations are consuming CPU.
* High `wa`: tasks are spending significant time waiting for I/O.
* High `st`: a virtual machine may be experiencing CPU contention from its host.
* High `id`: CPUs are mostly idle.

# 🗁 Understand Memory and Swap Usage

Example:

```text
MiB Mem : 15884.0 total, 4200.0 free, 6500.0 used, 5184.0 buff/cache
MiB Swap: 2048.0 total, 2048.0 free, 0.0 used
```

Important fields:

| Field | Meaning |
|---|---|
| `total` | Total physical memory |
| `free` | Completely unused memory |
| `used` | Memory currently categorized as used |
| `buff/cache` | Memory used for buffers and caches |
| Swap total | Total configured swap space |
| Swap free | Available swap space |
| Swap used | Currently occupied swap space |

Linux uses otherwise available memory for filesystem caching.

Therefore, low free memory does not automatically indicate memory exhaustion.

Available memory is often a more useful indicator. Inspect it with:

```bash
free -h
```

You can also inspect:

```bash
cat /proc/meminfo
```

# 🗁 Understand Process Columns

The process list contains detailed information about individual processes.

| Column | Meaning |
|---|---|
| `PID` | Process identifier |
| `USER` | Process owner |
| `PR` | Scheduling priority representation |
| `NI` | Nice value |
| `VIRT` | Virtual memory size |
| `RES` | Resident physical memory |
| `SHR` | Shared memory estimate |
| `S` | Process state |
| `%CPU` | CPU utilization |
| `%MEM` | Physical memory utilization |
| `TIME+` | Accumulated CPU time |
| `COMMAND` | Command name |

# 🗁 Understand Process States

The `S` column represents the current process state.

Common values:

| Character | Meaning |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep |
| `T` | Stopped or traced |
| `Z` | Zombie |
| `I` | Idle kernel thread |

A process in `D` state is usually waiting for an operation that cannot be interrupted by ordinary signals.

A process in `Z` state has terminated but has not yet been collected by its parent.

Use `ps` for additional process inspection:

```bash
ps -eo pid,ppid,stat,comm
```

# 🗁 Refresh Interval

By default, `top` refreshes periodically.

Start with a custom refresh interval:

```bash
top -d 2
```

This refreshes approximately every two seconds.

Use a shorter interval:

```bash
top -d 1
```

Use a longer interval:

```bash
top -d 5
```

The `-d` option controls the delay between screen updates.

A very short interval can increase monitoring overhead, particularly on busy systems.

# 🗁 Monitor a Specific Process

Use `-p` to monitor one or more PIDs.

Example:

```bash
top -p 1842
```

Monitor multiple processes:

```bash
top -p 1842,2195,2450
```

You can identify a PID with:

```bash
pgrep -a node
```

Then monitor the selected process:

```bash
top -p 1842
```

This is useful when investigating a particular application.

# 🗁 Monitor Processes Owned by a User

Use `-u` to filter by username.

Example:

```bash
top -u developer
```

Monitor root-owned processes:

```bash
top -u root
```

This is useful on multi-user systems where you need to inspect resource consumption by a particular account.

# 🗁 Display Processes by CPU Usage

The default process list is commonly sorted by CPU usage.

To explicitly select CPU sorting, press:

```text
P
```

To start with CPU sorting:

```bash
top -o %CPU
```

The highest CPU-consuming processes appear near the top.

For example, this helps identify:

* An application stuck in a busy loop.
* A resource-intensive build process.
* A CPU-heavy Node.js application.
* A database query consuming excessive CPU.

# 🗁 Display Processes by Memory Usage

Press:

```text
M
```

This sorts processes by memory usage.

Start `top` with memory sorting:

```bash
top -o %MEM
```

This is useful when investigating:

* Memory leaks.
* Large application processes.
* Database memory consumption.
* Excessive memory use by background services.

Remember that `%MEM` is based on resident memory, not the complete virtual address space.

# 🗁 Change the Process Display

`top` supports interactive commands for controlling the display.

Common keyboard shortcuts:

| Key | Action |
|---|---|
| `P` | Sort by CPU usage |
| `M` | Sort by memory usage |
| `N` | Sort by PID |
| `T` | Sort by accumulated CPU time |
| `1` | Toggle individual CPU statistics |
| `t` | Toggle CPU summary display |
| `m` | Change memory summary display |
| `c` | Toggle command name and full command line |
| `u` | Filter by user |
| `k` | Send a signal to a process |
| `r` | Change process nice value |
| `f` | Manage displayed fields |
| `o` | Manage sort and filter criteria |
| `h` | Display help |
| `q` | Quit |

Keyboard shortcuts are case-sensitive. For example, uppercase `M` sorts by memory, while lowercase `m` changes the memory summary display.

# 🗁 Display Individual CPU Statistics

On systems with multiple logical CPUs, `top` can display CPU utilization separately.

Press:

```text
1
```

This toggles between a combined CPU summary and individual CPU statistics.

You may see output similar to:

```text
%Cpu0 : 10.0 us, 2.0 sy, 88.0 id
%Cpu1 :  5.0 us, 1.0 sy, 94.0 id
%Cpu2 : 20.0 us, 3.0 sy, 77.0 id
%Cpu3 :  2.0 us, 1.0 sy, 97.0 id
```

This helps identify uneven CPU utilization.

For example, one CPU may be heavily utilized while other CPUs remain mostly idle.

# 🗁 Display the Full Command Line

By default, the `COMMAND` column may show only the executable name.

Press:

```text
c
```

This toggles between the command name and the full command line.

You can also start `top` with:

```bash
top -c
```

Example:

```text
COMMAND
/usr/bin/node /opt/application/server.js --port 3000
```

This helps distinguish multiple instances of the same executable.

# 🗁 Filter Processes Interactively

Press:

```text
o
```

This opens the filter configuration in supported `top` versions.

You can define criteria using process fields.

For example, filtering by a username or CPU threshold can help narrow a large process list.

The exact interactive filter interface depends on the installed `procps` version.

For straightforward filtering, command-line tools such as `ps`, `pgrep`, and `grep` may be easier to use.

# 🗁 Change the Process Nice Value

The `r` shortcut allows you to change a process's nice value.

Steps:

1. Start `top`.
2. Press `r`.
3. Enter the target PID.
4. Enter the new nice value.

Nice values generally range from:

```text
-20 to 19
```

Interpretation:

* `-20`: highest scheduling preference.
* `0`: default nice value.
* `19`: lowest scheduling preference.

Changing a process to a more favorable priority generally requires elevated privileges.

You can also use the `renice` command:

```bash
sudo renice -n 10 -p 1842
```

Verify:

```bash
ps -p 1842 -o pid,ni,comm
```

Nice values influence scheduling preference for normal scheduling policies; they are not absolute CPU reservations.

# 🗁 Send a Signal to a Process

Press:

```text
k
```

The interface asks for a PID and signal number.

For example, sending `15` requests normal termination using `SIGTERM`.

You can also use:

```bash
kill -TERM 1842
```

Or:

```bash
kill -15 1842
```

The process may handle or ignore `SIGTERM`.

For more information about signals and process termination, see the dedicated `kill` and `signals` topics.

# 🗁 Run top in Batch Mode

Batch mode produces output without the interactive interface.

Example:

```bash
top -b
```

Capture a limited number of updates:

```bash
top -b -n 3
```

Set a refresh interval:

```bash
top -b -d 2 -n 5
```

Save the output:

```bash
top -b -n 5 > top-report.txt
```

Batch mode is useful for:

* Shell scripts.
* Automated monitoring.
* Logging.
* Diagnostic reports.
* Scheduled system checks.

# 🗁 Display Only the Top CPU Consumers

Use batch mode with sorting:

```bash
top -b -n 1 -o %CPU | head -20
```

Display the highest memory consumers:

```bash
top -b -n 1 -o %MEM | head -20
```

These commands capture one monitoring snapshot and limit the output.

The exact number of displayed header and process lines depends on the terminal and `top` configuration.

# 🗁 Save and Restore top Configuration

`top` can save user-specific display preferences.

While running `top`, press:

```text
W
```

This writes the current configuration to the user's configuration file.

The configuration is commonly stored at:

```text
~/.config/procps/toprc
```

The exact location can vary with the installed version and configuration.

To inspect the available options:

```bash
top -h
```

To view the manual:

```bash
man top
```

# 🗁 Understand top and htop

`top` and `htop` are process-monitoring tools.

`top` is commonly available on Linux systems through the `procps` package.

`htop` provides an enhanced interactive interface.

| Feature | top | htop |
|---|---|---|
| Real-time monitoring | Yes | Yes |
| CPU and memory summary | Yes | Yes |
| Process sorting | Yes | Yes |
| Process filtering | Yes | Yes |
| Interactive process management | Yes | Yes |
| Tree view | Supported | Supported |
| Mouse interaction | Limited | Supported |
| Visual interface | Terminal-based | Enhanced terminal interface |
| Default availability | Commonly installed | May require installation |

Install `htop` on Ubuntu:

```bash
sudo apt update
sudo apt install htop
```

Start it:

```bash
htop
```

Both tools are useful. Learning `top` is particularly important because it is commonly available on servers where installing additional utilities may not be possible.

# 🗁 Understand top and ps

Both commands inspect processes, but they serve different purposes.

| Feature | ps | top |
|---|---|---|
| Output | Snapshot | Continuously refreshed |
| Interactive interface | No | Yes |
| Process inspection | Yes | Yes |
| CPU monitoring | Snapshot estimate | Repeated updates |
| Memory monitoring | Snapshot | Repeated updates |
| Process sorting | Yes | Yes |
| Scripting | Excellent | Batch mode |
| Process management | No direct interactive management | Interactive signal and priority controls |

Examples:

Use `ps` for a process snapshot:

```bash
ps aux
```

Use `top` for live monitoring:

```bash
top
```

Use `ps` in scripts when structured process inspection is required.

Use `top` when you need to observe changing system activity.

# 🗁 Troubleshoot Common top Problems

**CPU usage is unexpectedly high**

Sort by CPU:

```bash
top -o %CPU
```

Inspect the process:

```bash
ps -p PID -o pid,ppid,user,%cpu,%mem,etime,args
```

**Memory usage is unexpectedly high**

Sort by memory:

```bash
top -o %MEM
```

Inspect memory:

```bash
free -h
```

**Load average is high**

Check CPU count:

```bash
nproc
```

Inspect processes:

```bash
ps -eo pid,stat,%cpu,%mem,comm --sort=-%cpu | head
```

A high load average can indicate CPU contention or tasks waiting in uninterruptible sleep, so investigate both CPU and I/O activity.

**A process is in D state**

Inspect its state:

```bash
ps -p PID -o pid,stat,wchan:32,comm
```

Investigate storage and device activity.

A process in uninterruptible sleep may be waiting for an I/O operation to complete.

**A process is in Z state**

Inspect its parent:

```bash
ps -p PID -o pid,ppid,stat,comm
```

A zombie has already terminated. Its parent must collect its exit status.

**top is not installed**

On Ubuntu, install the `procps` package:

```bash
sudo apt update
sudo apt install procps
```

Check the version:

```bash
top -v
```

# 🗁 Practical Exercises

**Exercise: Start top**

```bash
top
```

Observe the system summary and process list.

**Exercise: Change the refresh interval**

```bash
top -d 2
```

Observe the output refresh every two seconds.

**Exercise: Sort by CPU**

Start `top` and press:

```text
P
```

Identify the highest CPU-consuming process.

**Exercise: Sort by memory**

Press:

```text
M
```

Identify the highest memory-consuming process.

**Exercise: Display individual CPUs**

Press:

```text
1
```

Observe CPU utilization across logical processors.

**Exercise: Display full command lines**

Press:

```text
c
```

Compare executable names with full command lines.

**Exercise: Monitor a specific process**

Find a process:

```bash
pgrep -a bash
```

Use its PID:

```bash
top -p PID
```

**Exercise: Monitor a specific user**

```bash
top -u "$USER"
```

**Exercise: Capture a batch report**

```bash
top -b -d 1 -n 3 > top-report.txt
```

Inspect the report:

```bash
less top-report.txt
```

**Exercise: Create a test workload**

Start a background process:

```bash
sleep 300 &
```

Capture its PID:

```bash
PID=$!
```

Monitor it:

```bash
top -p "$PID"
```

Stop the monitoring interface with `q`.

Terminate the test process:

```bash
kill "$PID"
```

# 🗁 Knowledge Check

1. What is the primary purpose of the `top` command?
2. How does `top` differ from `ps`?
3. What information appears in the system summary?
4. What does load average represent?
5. What is the difference between `us` and `sy`?
6. What does `wa` indicate?
7. What does `st` represent in a virtual machine?
8. What is the difference between `VIRT` and `RES`?
9. What does the `S` column represent?
10. How can you sort processes by CPU usage?
11. How can you sort processes by memory usage?
12. How can you monitor a specific PID?
13. How can you monitor processes owned by a particular user?
14. What does the `1` keyboard shortcut do?
15. What does the `c` keyboard shortcut do?
16. How can you change a process's nice value?
17. How can you send a signal to a process from `top`?
18. What is batch mode?
19. How can you capture three monitoring updates in a file?
20. Why is `top` useful when troubleshooting performance problems?

# 🗁 Key Takeaways

* `top` provides continuously refreshed process and system information.
* The system summary displays uptime, load average, task counts, CPU usage, memory, and swap.
* The process list displays PID, user, priority, memory, CPU usage, state, and command.
* `P` sorts by CPU usage.
* `M` sorts by memory usage.
* `1` displays individual CPU statistics.
* `c` toggles full command-line display.
* `-p` monitors selected process IDs.
* `-u` filters processes by username.
* `-d` controls the refresh interval.
* `-b` enables batch mode.
* `-n` controls the number of batch updates.
* `top` can send signals and change process nice values interactively.
* `htop` provides an enhanced alternative.
* `top` is an essential tool for real-time Linux performance monitoring.
