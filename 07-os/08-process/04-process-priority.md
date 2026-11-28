# Process Priority

Process priority determines how the operating system selects runnable processes or threads for CPU execution. It influences scheduling decisions, CPU allocation, system responsiveness, and workload management.

Operating systems use scheduling policies and priority values to balance competing tasks. High-priority tasks may receive preferential CPU access, while lower-priority tasks may wait longer when CPU resources are heavily utilized.

Understanding process priority is important for system administration, performance optimization, real-time applications, and troubleshooting CPU contention.

# 🗁 Process Priority Fundamentals

### 🖆 What Is Process Priority?

Process priority is a scheduling attribute that influences when and how frequently a runnable task receives CPU time.

Priority can affect:

* Scheduling order.
* CPU allocation.
* Task responsiveness.
* Background workload execution.
* Interactive application performance.
* Real-time task execution.

Modern operating systems generally schedule threads rather than treating every process as a single indivisible execution unit. Process-level priority settings may influence the scheduling priority of the process's threads.

### 🖆 Why Process Priority Matters

Process priority helps operating systems:

* Favor interactive workloads.
* Support time-sensitive operations.
* Manage background tasks.
* Balance CPU-intensive applications.
* Control workload responsiveness.
* Coordinate competing execution requests.

### 🖆 Priority vs CPU Usage

Priority and CPU usage are different concepts.

| Priority | CPU Usage |
|---|---|
| Influences scheduling decisions | Measures CPU consumption |
| Scheduling attribute | Resource utilization metric |
| Can affect execution opportunities | Reflects actual processor activity |
| Does not guarantee a fixed CPU percentage | Changes according to workload and scheduling |

A high-priority process does not necessarily consume more CPU. It must have runnable work to execute.

# 🗁 Priority Levels

### 🖆 Priority Classification

A simplified scheduling model groups tasks into priority levels.

| Priority Level | Typical Purpose |
|---|---|
| Critical | Essential system operations |
| High | Time-sensitive or important work |
| Normal | Standard application execution |
| Below Normal | Less urgent background work |
| Low | Deferred or noncritical tasks |

These labels are conceptual. Actual priority ranges and meanings differ across operating systems and scheduling classes.

### 🖆 High-Priority Tasks

High-priority tasks may receive preferential scheduling treatment.

Examples include:

* Time-sensitive system operations.
* Audio processing.
* Interactive application threads.
* Certain real-time workloads.
* Critical service operations.

### 🖆 Normal-Priority Tasks

Normal-priority tasks handle ordinary application execution.

Examples include:

* Text editors.
* Web browsers.
* Development tools.
* Standard desktop applications.
* General-purpose services.

### 🖆 Low-Priority Tasks

Low-priority tasks are suitable for work that can tolerate delays.

Examples include:

* Background indexing.
* Batch processing.
* Nonurgent file conversions.
* Maintenance operations.
* Large backup jobs.

# 🗁 CPU Scheduling and Priority

### 🖆 Priority-Based Scheduling

Priority-based scheduling selects runnable tasks according to their priority.

In a simplified preemptive priority scheduler, a higher-priority runnable task can interrupt a lower-priority running task.

```mermaid id="r3k8vp"
flowchart TD
    A["Runnable Tasks"] --> B["Priority Evaluation"]
    B --> C{"Highest Eligible Priority"}
    C --> D["Select Task"]
    D --> E["CPU Execution"]
    E --> F{"Execution Condition"}
    F -->|"Completed"| G["Terminate"]
    F -->|"Blocked"| H["Waiting"]
    F -->|"Preempted"| A
    H -->|"Event Completed"| A
```

### 🖆 Preemptive Scheduling

Preemptive scheduling allows the operating system to interrupt a running task and schedule another eligible task.

Reasons include:

* A higher-priority task becomes runnable.
* The current time slice expires.
* A scheduling policy requires a task switch.
* A system event changes scheduling eligibility.

### 🖆 Nonpreemptive Scheduling

In nonpreemptive scheduling, a task generally continues executing until it blocks, terminates, or voluntarily yields the CPU.

A newly runnable higher-priority task may have to wait until the current execution opportunity ends.

### 🖆 Priority Scheduling Example

Consider three runnable tasks:

| Task | Priority |
|---|---:|
| Task A | 10 |
| Task B | 5 |
| Task C | 1 |

If the scheduler interprets larger values as higher priority, Task A is selected first.

Priority direction is implementation-specific. Some systems use smaller numeric values to represent higher priority.

# 🗁 Priority Scheduling Problems

### 🖆 Starvation

Starvation occurs when a task waits indefinitely because other tasks continually receive preferential scheduling treatment.

A low-priority task may experience starvation if higher-priority tasks continuously consume available CPU time.

Possible solutions include:

* Aging.
* Priority adjustment.
* Fair scheduling.
* Workload isolation.
* Scheduling quotas.

### 🖆 Priority Inversion

Priority inversion occurs when a high-priority task is indirectly delayed by a lower-priority task holding a resource that the high-priority task needs.

A medium-priority task may make the situation worse by preventing the lower-priority task from running and releasing the resource.

Example:

1. A low-priority task acquires a mutex.
2. A high-priority task requests the same mutex and blocks.
3. A medium-priority task becomes runnable.
4. The medium-priority task executes ahead of the low-priority task.
5. The low-priority task cannot release the mutex.
6. The high-priority task remains blocked.

```mermaid id="m8s4jx"
sequenceDiagram
    participant L as Low Priority
    participant M as Medium Priority
    participant H as High Priority

    L->>L: Acquire shared mutex
    H->>L: Request same mutex
    Note over H: High-priority task blocks
    M->>M: Become runnable
    Note over L,M: Medium-priority task preempts low-priority task
    M->>M: Execute
    L->>L: Resume and release mutex
    H->>H: Acquire mutex and continue
```

### 🖆 Priority Inheritance

Priority inheritance temporarily raises the priority of a lower-priority task holding a resource needed by a higher-priority task.

This helps the resource owner execute sooner and release the resource.

### 🖆 Priority Ceiling

Priority ceiling is a synchronization protocol in which a resource is associated with a predefined priority ceiling.

When a task acquires the resource, scheduling priority may be adjusted according to the protocol.

It helps control priority inversion and certain deadlock conditions when implemented with the required rules.

# 🗁 Linux Process Priority

### 🖆 Linux Niceness

Linux uses a niceness value to influence the scheduling priority of normal scheduling tasks.

The traditional nice range is:

| Nice Value | Relative Scheduling Preference |
|---:|---|
| -20 | Highest preference |
| -10 | Higher preference |
| 0 | Default |
| 10 | Lower preference |
| 19 | Lowest preference |

A lower nice value generally means a greater scheduling preference.

Nice values do not directly represent CPU percentages or absolute execution guarantees.

### 🖆 Start a Process with Nice

Start a command with a lower scheduling preference:

```bash
nice -n 10 command
```

Start a command with a higher scheduling preference:

```bash
sudo nice -n -10 command
```

Increasing niceness is generally available to ordinary users. Decreasing niceness usually requires appropriate privileges.

### 🖆 Change an Existing Process Priority

Use `renice` to change the niceness of an existing process.

```bash
renice 10 -p 1234
```

Use elevated privileges when decreasing the nice value:

```bash
sudo renice -10 -p 1234
```

### 🖆 Inspect Process Niceness

```bash
ps -eo pid,ni,pri,comm
```

Inspect one process:

```bash
ps -p 1234 -o pid,ni,pri,comm
```

### 🖆 Nice and Priority Fields

Linux process inspection tools may display both `NI` and `PRI`.

| Field | Meaning |
|---|---|
| NI | Niceness value |
| PRI | Scheduler-reported priority value |

The displayed `PRI` is scheduler-dependent and should not be interpreted as a universal fixed mapping to the nice value.

# 🗁 Linux Scheduling Policies

### 🖆 Completely Fair Scheduler and Fair Scheduling

Linux uses fair-scheduling mechanisms for ordinary workloads.

The scheduler attempts to distribute CPU execution fairly among eligible tasks according to scheduling weight and other scheduling conditions.

Nice values influence the relative weight of tasks in the fair scheduling class.

The exact implementation evolves between Linux kernel versions. Modern Linux also includes the EEVDF scheduling algorithm in its fair scheduling subsystem.

### 🖆 Real-Time Scheduling Policies

Linux provides real-time scheduling policies, including:

* `SCHED_FIFO`.
* `SCHED_RR`.

These policies use real-time priority levels and follow scheduling rules different from ordinary fair scheduling.

Inspect scheduling information:

```bash
chrt -p 1234
```

Display scheduling policies:

```bash
chrt -m
```

### 🖆 Set Real-Time Scheduling Priority

Run a command using round-robin real-time scheduling:

```bash
sudo chrt -r 50 command
```

Run a command using first-in, first-out real-time scheduling:

```bash
sudo chrt -f 50 command
```

Real-time scheduling must be configured carefully because continuously runnable real-time tasks can prevent ordinary tasks from receiving CPU time.

### 🖆 CPU Affinity

CPU affinity determines which logical CPU processors a task is allowed to execute on.

It is related to scheduling but is not itself a priority value.

Run a process on selected CPU cores:

```bash
taskset -c 0,1 command
```

Inspect a process's CPU affinity:

```bash
taskset -cp 1234
```

# 🗁 Windows Process Priority

### 🖆 Windows Priority Classes

Windows provides process priority classes that influence thread scheduling.

Common priority classes include:

| Priority Class | Purpose |
|---|---|
| Real Time | Highest scheduling class |
| High | High scheduling preference |
| Above Normal | Above normal preference |
| Normal | Default scheduling class |
| Below Normal | Reduced scheduling preference |
| Idle | Lowest scheduling preference |

A process priority class influences the base priority of its threads. Thread-level priority adjustments also affect scheduling.

### 🖆 Inspect Process Priority

PowerShell example:

```powershell
Get-Process |
    Select-Object Id, ProcessName, PriorityClass
```

Inspect a specific process:

```powershell
Get-Process -Name notepad |
    Select-Object Id, ProcessName, PriorityClass
```

### 🖆 Change Process Priority

Set a process to Below Normal:

```powershell
(Get-Process -Name notepad).PriorityClass = "BelowNormal"
```

Set a process to Above Normal:

```powershell
(Get-Process -Name notepad).PriorityClass = "AboveNormal"
```

Set a process to High:

```powershell
(Get-Process -Name notepad).PriorityClass = "High"
```

### 🖆 Windows Task Manager

Task Manager provides a graphical interface for changing process priority.

Typical steps:

1. Open Task Manager.
2. Select the Details tab.
3. Locate the target process.
4. Right-click the process.
5. Select Set priority.
6. Choose an available priority class.

The available options depend on permissions and system restrictions.

### 🖆 Windows Priority Considerations

Windows uses dynamic priority adjustments for many ordinary threads.

The scheduler may adjust thread priorities according to scheduling conditions, responsiveness requirements, and system behavior.

Priority classes should not be confused with fixed CPU allocation guarantees.

# 🗁 macOS Process Priority

### 🖆 macOS Nice Values

macOS supports Unix-style niceness for process scheduling.

Inspect process niceness:

```bash
ps -axo pid,ni,pri,comm
```

Start a command with lower scheduling preference:

```bash
nice -n 10 command
```

Change an existing process:

```bash
renice 10 -p 1234
```

### 🖆 macOS Quality of Service

macOS provides Quality of Service (QoS) classes for managing the relative importance of work.

Common QoS classes include:

| QoS Class | Intended Workload |
|---|---|
| User Interactive | Work requiring immediate user interaction |
| User Initiated | Work directly initiated by the user |
| Utility | Longer-running work with visible progress |
| Background | Work that users do not directly observe |
| Default | Work without an explicit QoS classification |

QoS is primarily applied to threads and system-managed work, rather than being a simple process-wide priority number.

# 🗁 Android Process Priority

### 🖆 Android Process Importance

Android manages application processes according to their importance to the user and system.

Process importance can influence which applications are retained or terminated under memory pressure.

Common conceptual categories include:

* Foreground processes.
* Visible processes.
* Service processes.
* Cached processes.

These categories relate to Android application lifecycle and resource-management policies, not simply CPU scheduling priority.

### 🖆 Android Process Inspection

List processes:

```bash
adb shell ps -A
```

Inspect process information:

```bash
adb shell dumpsys activity processes
```

Monitor CPU activity:

```bash
adb shell top
```

### 🖆 Android Resource Management

Android uses system policies to balance application responsiveness and memory availability.

The system may terminate less important application processes when memory pressure increases.

Application developers should not assume that background processes will remain alive indefinitely.

# 🗁 Process Priority vs Scheduling Concepts

### 🖆 Priority vs Niceness

| Priority | Niceness |
|---|---|
| General scheduling preference | Unix scheduling attribute |
| Meaning varies by operating system | Conventionally ranges from -20 to 19 on Linux |
| May be dynamic | User-configurable scheduling input |
| Can be associated with threads or processes | Commonly influences fair-scheduling weight |

### 🖆 Priority vs CPU Affinity

| Priority | CPU Affinity |
|---|---|
| Influences scheduling preference | Restricts eligible CPU processors |
| Affects relative execution opportunities | Affects processor placement |
| Does not specify a CPU core | Specifies allowed CPU cores |

### 🖆 Priority vs Scheduling Policy

A scheduling policy defines the rules used to select runnable tasks.

Priority is one possible input to those rules.

For example:

* Round Robin uses time slices.
* FIFO scheduling uses arrival and runnable ordering within a scheduling priority.
* Priority scheduling favors higher-priority tasks.
* Fair scheduling distributes CPU time according to scheduling weight.

# 🗁 Priority Monitoring and Troubleshooting

### 🖆 High CPU Consumption

A process may consume substantial CPU time regardless of its configured priority.

Inspect Linux processes:

```bash
top
ps -eo pid,ni,pri,%cpu,%mem,comm --sort=-%cpu
```

Inspect Windows processes:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Id, ProcessName, CPU, PriorityClass
```

### 🖆 Low-Priority Task Delays

Possible causes include:

* Heavy CPU contention.
* Many higher-priority runnable tasks.
* CPU affinity restrictions.
* Scheduling policy configuration.
* Resource contention.

Investigation should include CPU utilization, scheduling policy, process niceness, and thread-level activity.

### 🖆 Starvation Investigation

Inspect runnable tasks and scheduling attributes:

```bash
ps -eo pid,ppid,ni,pri,state,%cpu,comm
```

Look for persistent delays affecting lower-priority workloads.

### 🖆 Priority Inversion Investigation

Investigate:

* Mutex ownership.
* Thread scheduling priority.
* Lock contention.
* Resource access patterns.
* Priority inheritance support.

Use application tracing and operating-system profiling tools when necessary.

# 🗁 Best Practices

### 🖆 Process Priority Management

* Keep ordinary applications at default scheduling priority unless there is a clear reason to change it.
* Use lower priority for CPU-intensive background jobs.
* Avoid unnecessarily increasing application priority.
* Understand operating-system-specific priority semantics.
* Distinguish process priority from thread priority.
* Monitor actual CPU utilization rather than assuming priority guarantees performance.
* Use real-time scheduling only for workloads with appropriate timing requirements.
* Avoid configurations that can starve system tasks.
* Use priority inheritance where appropriate for real-time synchronization.
* Consider CPU affinity separately from scheduling priority.
* Document priority changes in production environments.

# 🗁 Practical Exercises

### 🖆 Exercise: Linux Nice Values

1. Start a long-running CPU-intensive command.
2. Start another instance using a higher nice value.
3. Inspect both processes using `ps`.
4. Compare their CPU utilization.
5. Change one process's nice value using `renice`.
6. Observe the scheduling behavior.

Example:

```bash
nice -n 10 yes > /dev/null &
PID=$!

ps -p "$PID" -o pid,ni,pri,%cpu,comm

renice 15 -p "$PID"

kill "$PID"
```

### 🖆 Exercise: Windows Priority Classes

1. Open Task Manager.
2. Start a test application.
3. Inspect its priority class.
4. Change its priority to Below Normal.
5. Observe application responsiveness.
6. Restore its original priority.

### 🖆 Exercise: Compare Scheduling Policies

1. Inspect the current scheduling policy of a Linux process.
2. Start a normal scheduling task.
3. Start a background task with a higher nice value.
4. Compare their scheduling attributes.
5. Inspect CPU utilization.
6. Document the observed differences.

### 🖆 Exercise: Understand Priority Inversion

1. Create a multithreaded test application.
2. Use a shared mutex.
3. Assign different scheduling priorities to test threads where supported.
4. Make a low-priority thread acquire the mutex.
5. Make a high-priority thread request the same mutex.
6. Observe the effect of medium-priority workload activity.
7. Investigate priority inheritance mechanisms.

# 🗁 Key Takeaways

* Process priority influences scheduling decisions and CPU execution opportunities.
* Priority is different from CPU utilization.
* Operating systems use different priority models and scheduling policies.
* Linux niceness influences the scheduling weight of ordinary fair-scheduling tasks.
* Linux also provides real-time scheduling policies such as FIFO and Round Robin.
* Windows uses process priority classes and thread priorities.
* macOS supports niceness and Quality of Service classes.
* Android manages application importance through lifecycle and resource policies.
* Starvation occurs when a task cannot obtain sufficient execution opportunities.
* Priority inversion occurs when a high-priority task is delayed by a lower-priority task holding a required resource.
* Appropriate priority management can improve responsiveness and workload behavior.
