# Linux Process Priority and Scheduling

Linux uses process scheduling to determine which processes receive CPU time and when they execute.

When multiple processes compete for CPU resources, the Linux scheduler decides which runnable task should execute.

Process priority influences scheduling decisions. Linux provides tools such as `nice` and `renice` to adjust the scheduling priority of normal processes.

Understanding process priority is useful for:

* Managing CPU-intensive applications.
* Improving system responsiveness.
* Running background workloads with lower priority.
* Prioritizing interactive applications.
* Troubleshooting CPU contention.
* Managing server workloads.

# 🗁 Understand Process Scheduling

Process scheduling is the mechanism used by the operating system to allocate CPU execution time among runnable processes and threads.

A process does not continuously own the CPU. Instead, the scheduler selects runnable tasks and allows them to execute.

For example, a server may run:

* A database server.
* A web server.
* Background backup processes.
* Monitoring agents.
* Administrative commands.

The scheduler coordinates their execution so that the system can handle multiple workloads.

Linux uses the Completely Fair Scheduler (CFS) for traditional fair-scheduled tasks, alongside newer fair-scheduling implementations and scheduling classes. Real-time and deadline scheduling policies have separate behavior.

# 🗁 Understand Process Priority

Process priority influences how the scheduler treats a runnable task relative to other tasks.

For ordinary Linux processes, the commonly used priority adjustment mechanism is the **nice value**.

Nice values range from:

```text
-20 to 19
```

| Nice Value | Meaning |
|---:|---|
| -20 | Highest scheduling priority among normal nice levels |
| -10 | Higher priority |
| 0 | Default priority |
| 10 | Lower priority |
| 19 | Lowest priority |

A lower nice value generally gives a normal fair-scheduled task a larger share of CPU time relative to competing tasks.

A higher nice value makes it more cooperative toward other workloads.

Nice values do not represent fixed CPU percentages or guaranteed execution times.

# 🗁 Understand the Difference Between Priority and Nice Value

Linux exposes several scheduling-related concepts.

| Concept | Description |
|---|---|
| Nice value | User-adjustable scheduling parameter for normal fair-scheduled tasks |
| Kernel priority | Internal scheduler priority representation |
| Scheduling policy | Determines the scheduling class and behavior |
| Real-time priority | Priority used by real-time scheduling policies |
| CPU affinity | Restricts which CPUs a task may execute on |

For normal processes, the nice value is the most familiar priority control.

A real-time process uses a different priority model and should not be treated as an ordinary nice-value process.

# 🗁 Display Process Priority with ps

Use `ps` to inspect nice values and scheduling-related information.

```bash
ps -eo pid,ppid,ni,pri,stat,comm
```

Important columns:

| Column | Meaning |
|---|---|
| PID | Process ID |
| PPID | Parent process ID |
| NI | Nice value |
| PRI | Kernel-reported scheduling priority |
| STAT | Process state |
| COMM | Command name |

Example:

```text
PID   PPID  NI  PRI STAT COMMAND
1024  1000   0  19  S    bash
2048  1000  10  29  S    backup
3072  1000  -5  14  R    worker
```

The exact `PRI` values and their interpretation depend on scheduling policy and system implementation.

Inspect one process:

```bash
ps -p 2048 -o pid,ni,pri,policy,stat,comm
```

# 🗁 Display Nice Values with top

The `top` command provides a live view of process activity and scheduling information.

```bash
top
```

Look for these columns:

| Column | Meaning |
|---|---|
| PID | Process ID |
| PR | Scheduler priority representation |
| NI | Nice value |
| %CPU | CPU utilization |
| %MEM | Memory utilization |
| S | Process state |
| COMMAND | Command name |

Example:

```text
PID USER      PR  NI  %CPU  %MEM  S COMMAND
1024 admin    20   0   2.0   1.2  S bash
2048 admin    30  10  15.0   3.0  R backup
```

The `PR` field is not the same as the nice value.

Use `NI` to inspect the configured nice value.

# 🗁 Understand the nice Command

The `nice` command starts a program with a specified nice value.

Syntax:

```bash
nice -n VALUE COMMAND
```

Start a command with the default nice value:

```bash
nice -n 0 sleep 300
```

Start a command with a lower scheduling priority:

```bash
nice -n 10 ./backup.sh
```

Start a command with a very low scheduling priority:

```bash
nice -n 19 ./heavy-task.sh
```

Start a command with a higher scheduling priority:

```bash
sudo nice -n -10 ./important-task.sh
```

Increasing the nice value lowers the scheduling priority of a normal fair-scheduled task.

Decreasing the nice value raises its scheduling priority.

Ordinary users can generally increase nice values for their own processes. Decreasing nice values normally requires the appropriate privilege or resource limit.

# 🗁 Understand the Default Nice Value

When a process starts normally, its initial nice value is usually inherited from its parent.

A typical interactive shell starts with:

```text
NI = 0
```

Check the current shell:

```bash
ps -p $$ -o pid,ni,comm
```

Start a child process with a different nice value:

```bash
nice -n 10 sleep 300 &
```

Inspect:

```bash
ps -C sleep -o pid,ni,comm
```

The child process normally inherits the nice value established when it was launched.

# 🗁 Change Process Priority with renice

The `renice` command changes the nice value of an existing process.

Syntax:

```bash
renice NICE_VALUE -p PID
```

Example:

```bash
renice 10 -p 2450
```

Set a process to a lower scheduling priority:

```bash
renice 19 -p 2450
```

Increase scheduling priority:

```bash
sudo renice -5 -p 2450
```

Inspect the updated value:

```bash
ps -p 2450 -o pid,ni,pri,comm
```

The new nice value affects the target process without requiring it to restart.

# 🗁 Change Priority for Multiple Processes

You can specify multiple PIDs with `renice`.

```bash
renice 10 -p 2450 2451 2452
```

This changes the nice value of all specified processes.

You can also target process groups:

```bash
renice 10 -g 3000
```

Or users:

```bash
sudo renice 10 -u developer
```

The exact interpretation of identifiers depends on the selected `renice` option.

# 🗁 Understand Process Nice Value Inheritance

A child process generally inherits its parent's nice value.

For example:

```bash
nice -n 10 bash
```

Inside the new shell:

```bash
ps -p $$ -o pid,ni,comm
```

Start a child:

```bash
sleep 300 &
```

Inspect both:

```bash
ps -C bash -C sleep -o pid,ppid,ni,comm
```

The child normally inherits the parent's nice value unless its execution environment or program changes it.

# 🗁 Understand Scheduling Policies

Linux supports multiple scheduling policies.

Common policies include:

| Policy | Description |
|---|---|
| `SCHED_OTHER` | Normal fair scheduling |
| `SCHED_BATCH` | Scheduling for CPU-intensive batch workloads |
| `SCHED_IDLE` | Very low-priority scheduling |
| `SCHED_FIFO` | First-in, first-out real-time scheduling |
| `SCHED_RR` | Round-robin real-time scheduling |
| `SCHED_DEADLINE` | Deadline-based scheduling |

Most ordinary Linux processes use `SCHED_OTHER`.

The nice value primarily influences normal fair-scheduled tasks. It does not replace the priority mechanisms of real-time or deadline policies.

# 🗁 Inspect Scheduling Policy with chrt

The `chrt` command displays or changes a process's scheduling policy and priority.

Inspect a process:

```bash
chrt -p 2450
```

Example output:

```text
pid 2450's current scheduling policy: SCHED_OTHER
pid 2450's current scheduling priority: 0
```

Display supported scheduling policies:

```bash
chrt --help
```

Run a command with a real-time scheduling policy:

```bash
sudo chrt -f 50 ./realtime-task
```

This requests `SCHED_FIFO` with real-time priority 50.

Another example:

```bash
sudo chrt -r 20 ./realtime-task
```

This requests `SCHED_RR` with real-time priority 20.

Real-time scheduling requires careful resource management because a poorly designed real-time task can monopolize CPU time and make a system unresponsive.

# 🗁 Understand Real-Time Priorities

Linux real-time scheduling policies use a priority range commonly from:

```text
1 to 99
```

A higher real-time priority generally takes precedence over a lower one within the applicable real-time scheduling class.

For example:

* Priority 10 has lower precedence than priority 50.
* Priority 50 has lower precedence than priority 90.

Normal fair-scheduled tasks do not use this same real-time priority scale.

Inspect the available real-time priority range:

```bash
chrt -m
```

Real-time scheduling should be used only when an application has a genuine latency or deadline requirement.

# 🗁 Understand CPU Affinity

CPU affinity determines which CPU cores a process is allowed to execute on.

It is different from process priority.

A process can have a high scheduling priority but still be restricted to a small set of CPU cores.

Inspect CPU affinity:

```bash
taskset -p 2450
```

Run a command on CPU 0:

```bash
taskset -c 0 ./worker
```

Run a command on CPUs 0 and 1:

```bash
taskset -c 0,1 ./worker
```

Change the affinity of an existing process:

```bash
taskset -cp 0,1 2450
```

Inspect available CPUs:

```bash
lscpu
```

CPU affinity is useful for workload isolation, performance testing, and specialized server applications.

# 🗁 Understand Process Priority and CPU Usage

A process's nice value does not directly determine its CPU utilization.

CPU usage depends on factors such as:

* Number of runnable processes.
* CPU availability.
* Scheduling policy.
* CPU affinity.
* I/O waiting.
* Workload behavior.
* System load.

For example, a process with nice value 19 may still consume substantial CPU time if the system has little competing work.

Similarly, a process with nice value 0 may receive less CPU time when competing with higher-priority workloads.

Use monitoring tools to understand actual resource consumption.

# 🗁 Monitor CPU Scheduling Activity

Use `top`:

```bash
top
```

Use `htop` if installed:

```bash
htop
```

Inspect process details:

```bash
ps -eo pid,ni,pri,psr,stat,%cpu,comm
```

Important additional fields:

| Field | Meaning |
|---|---|
| PSR | CPU on which the process last executed |
| %CPU | CPU utilization |
| NI | Nice value |
| PRI | Reported scheduler priority |
| STAT | Process state |

Inspect CPU statistics:

```bash
mpstat -P ALL 1
```

The `mpstat` command is provided by the `sysstat` package on many distributions.

# 🗁 Understand Load Average and Scheduling

Load average indicates the average number of tasks that are runnable or waiting in uninterruptible sleep over different time intervals.

Inspect it:

```bash
uptime
```

Or:

```bash
cat /proc/loadavg
```

Example:

```text
1.25 0.98 0.75 2/180 2450
```

The first three values represent average load over:

* 1 minute.
* 5 minutes.
* 15 minutes.

Load average is not the same as CPU utilization.

A high load average may result from CPU contention or tasks waiting on certain I/O operations.

Process priority can influence CPU scheduling but does not directly resolve storage or network bottlenecks.

# 🗁 Understand cgroups and CPU Weight

Linux control groups (cgroups) provide resource management for groups of processes.

They can control CPU allocation, memory usage, and other resources.

On cgroup v2 systems, CPU weight is commonly configured through:

```text
/sys/fs/cgroup/cpu.weight
```

A service-specific cgroup can have its own CPU weight.

For systemd-managed services, CPU scheduling resources can be configured using properties such as:

```ini
CPUWeight=200
```

A higher CPU weight generally provides a larger relative share of CPU time under contention.

CPU weight is a group-level resource control mechanism, while nice values normally apply to individual tasks.

# 🗁 Understand systemd CPU Scheduling Controls

Systemd supports scheduling-related service properties.

For example:

```ini
[Service]
ExecStart=/usr/local/bin/worker
Nice=10
CPUWeight=200
```

Important properties include:

| Property | Purpose |
|---|---|
| `Nice=` | Sets the service's nice value |
| `CPUWeight=` | Configures relative CPU weight |
| `CPUSchedulingPolicy=` | Configures scheduling policy |
| `CPUSchedulingPriority=` | Configures real-time scheduling priority |
| `AllowedCPUs=` | Restricts allowed CPU cores when supported |

These settings are useful for controlling resource consumption across system services.

# 🗁 Understand the Difference Between nice and renice

| Feature | `nice` | `renice` |
|---|---|---|
| Main purpose | Start a command with a nice value | Change an existing process's nice value |
| Requires an existing PID | No | Yes, for PID targeting |
| Changes priority at startup | Yes | No |
| Changes a running process | No | Yes |
| Common use | Lower priority for a backup command | Reduce priority of an existing workload |

Examples:

Start a lower-priority process:

```bash
nice -n 15 ./backup.sh
```

Change an existing process:

```bash
renice 15 -p 2450
```

# 🗁 Practical Exercises

**Exercise: Inspect the current shell priority**

```bash
ps -p $$ -o pid,ni,pri,comm
```

**Exercise: Start a low-priority process**

```bash
nice -n 10 sleep 300 &
PID=$!

ps -p "$PID" -o pid,ni,pri,comm
```

**Exercise: Change its nice value**

```bash
renice 15 -p "$PID"
```

Verify:

```bash
ps -p "$PID" -o pid,ni,pri,comm
```

**Exercise: Start multiple processes with different nice values**

```bash
nice -n 0 sleep 300 &
nice -n 10 sleep 300 &
nice -n 19 sleep 300 &
```

Inspect:

```bash
ps -C sleep -o pid,ni,pri,stat,comm
```

**Exercise: Change priority of multiple processes**

```bash
renice 12 -p PID1 PID2
```

Replace `PID1` and `PID2` with actual process IDs.

**Exercise: Inspect scheduling policy**

```bash
chrt -p $$
```

**Exercise: Inspect CPU affinity**

```bash
taskset -p $$
```

**Exercise: Run a command on a specific CPU**

```bash
taskset -c 0 sleep 300
```

**Exercise: Monitor CPU usage**

```bash
top
```

**Exercise: Inspect load average**

```bash
uptime
cat /proc/loadavg
```

**Exercise: Compare normal and background workload priority**

Start a CPU-intensive command with a low scheduling priority:

```bash
nice -n 19 sha256sum /dev/zero > /dev/null &
PID=$!
```

Inspect:

```bash
ps -p "$PID" -o pid,ni,pri,%cpu,comm
```

Stop the test process:

```bash
kill -TERM "$PID"
```

# 🗁 Knowledge Check

1. What is process scheduling?
2. What does a nice value represent?
3. What is the valid nice-value range on Linux?
4. Which nice value represents the highest normal nice-level priority?
5. What is the purpose of the `nice` command?
6. What is the purpose of the `renice` command?
7. What is the difference between `NI` and `PRI` in `ps` output?
8. Does a lower nice value guarantee a fixed CPU percentage?
9. What happens when a child process is created by a process with a non-default nice value?
10. What is `SCHED_OTHER`?
11. What is the difference between `SCHED_FIFO` and `SCHED_RR`?
12. What is a real-time scheduling priority?
13. What does the `chrt` command do?
14. What is CPU affinity?
15. How does CPU affinity differ from process priority?
16. What does the `PSR` field represent in `ps`?
17. What is load average?
18. What are Linux cgroups?
19. What is the purpose of `CPUWeight=` in systemd?
20. When should real-time scheduling be used?

# 🗁 Key Takeaways

* Linux scheduling determines which runnable tasks receive CPU time.
* Nice values influence the relative scheduling behavior of normal fair-scheduled tasks.
* Linux nice values range from -20 to 19.
* A lower nice value represents a higher normal scheduling priority.
* `nice` starts a command with a selected nice value.
* `renice` changes the nice value of an existing process.
* `ps` and `top` display scheduling-related information.
* Real-time scheduling policies use a separate priority mechanism.
* `chrt` manages scheduling policies and real-time priorities.
* CPU affinity restricts the CPU cores on which a task may execute.
* Load average measures runnable and certain waiting tasks, not CPU utilization alone.
* Cgroups provide group-level resource management.
* Systemd exposes scheduling and CPU resource controls for services.
