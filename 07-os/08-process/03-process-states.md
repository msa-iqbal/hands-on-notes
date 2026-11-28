# Process States

Process states describe the current execution condition of a process or thread within an operating system. They help the scheduler determine which tasks can execute, which tasks must wait, and which tasks have completed execution.

Understanding process states is essential for learning CPU scheduling, multitasking, synchronization, resource management, and operating-system troubleshooting.

# 🗁 Process State Fundamentals

### 🖆 What Is a Process State?

A process state represents the current condition of a process during its lifecycle.

The operating system maintains process-state information to manage execution and resource allocation.

A process may:

* Be created but not yet ready for execution.
* Wait for CPU allocation.
* Execute instructions.
* Wait for an event or resource.
* Be suspended.
* Finish execution.

### 🖆 Why Process States Matter

Process states help the operating system:

* Manage runnable processes.
* Schedule CPU execution.
* Handle blocking operations.
* Coordinate concurrent tasks.
* Manage process suspension.
* Track process termination.
* Diagnose execution problems.

# 🗁 Basic Process States

### 🖆 New State

The new state represents a process that is being created.

The operating system performs initialization tasks before allowing the process to execute.

Typical activities include:

* Allocating process-management structures.
* Assigning a process identifier.
* Preparing the address space.
* Loading executable instructions.
* Initializing execution context.
* Establishing resource references.

After initialization, the process can become ready for scheduling.

### 🖆 Ready State

A process is in the ready state when it is prepared to execute but is waiting for CPU allocation.

Characteristics:

* The process is eligible for scheduling.
* It is not waiting for an external event.
* Its execution context is maintained.
* It may wait behind other runnable tasks.
* The scheduler determines when it receives CPU time.

### 🖆 Running State

A process or thread is in the running state when it is currently executing instructions on a CPU.

Characteristics:

* CPU instructions are being executed.
* The task can perform computations.
* It can request operating-system services.
* It may be interrupted or preempted.
* It may block while waiting for an event.
* It may terminate after completing execution.

On a multicore system, multiple threads can run simultaneously on different CPU cores.

### 🖆 Waiting State

A process enters the waiting state when it cannot continue execution until an event or resource becomes available.

Common causes include:

* Disk I/O.
* Network operations.
* User input.
* Lock availability.
* Timer expiration.
* Child-process completion.
* IPC events.

Once the required event occurs, the process becomes eligible for scheduling again.

### 🖆 Terminated State

The terminated state represents a process that has finished execution or has been stopped.

The operating system performs termination-related cleanup.

Typical activities include:

* Recording the exit status.
* Releasing memory.
* Closing resources.
* Updating process-management structures.
* Notifying the parent process.
* Making termination information available for collection.

# 🗁 Process State Transition Diagram

### 🖆 Five-State Process Model

The five-state model is a simplified representation commonly used to explain process scheduling.

```mermaid id="r8k2wp"
stateDiagram-v2
    [*] --> New
    New --> Ready: Admitted
    Ready --> Running: Dispatch
    Running --> Ready: Preemption
    Running --> Waiting: Event Wait
    Waiting --> Ready: Event Completed
    Running --> Terminated: Exit
    Terminated --> [*]
```

### 🖆 State Transition Events

| Current State | Event | Next State |
|---|---|---|
| New | Process initialization completes | Ready |
| Ready | Scheduler dispatches task | Running |
| Running | Time slice expires | Ready |
| Running | Task waits for I/O or an event | Waiting |
| Waiting | Required event completes | Ready |
| Running | Process finishes execution | Terminated |

### 🖆 State Transition Explanation

**New to Ready**

The operating system finishes the required initialization and makes the process eligible for scheduling.

**Ready to Running**

The scheduler selects the process or thread for CPU execution.

**Running to Ready**

The running task is preempted, yields execution, or exhausts its allocated time slice.

**Running to Waiting**

The task requests an operation that cannot complete immediately or waits for a synchronization condition.

**Waiting to Ready**

The required event occurs, making the task runnable.

**Running to Terminated**

The process completes execution or exits because of an error or termination request.

# 🗁 Extended Process State Model

### 🖆 Why Extended States Are Needed

The five-state model does not describe every operating-system execution condition.

Some operating systems and scheduling models distinguish additional states to represent suspension and other lifecycle conditions.

### 🖆 Ready Suspended

A ready-suspended process is ready to execute but has been suspended.

It cannot be scheduled until the suspension is removed.

### 🖆 Blocked Suspended

A blocked-suspended process is suspended while waiting for an event.

After resumption, it still needs the required event to complete before becoming runnable.

### 🖆 Extended State Diagram

```mermaid id="s5zv5x"
stateDiagram-v2
    [*] --> New
    New --> Ready: Initialization
    Ready --> Running: Dispatch
    Running --> Ready: Preemption
    Running --> Blocked: Wait for Event
    Blocked --> Ready: Event Completed
    Ready --> ReadySuspended: Suspend
    ReadySuspended --> Ready: Resume
    Blocked --> BlockedSuspended: Suspend
    BlockedSuspended --> Blocked: Resume
    BlockedSuspended --> ReadySuspended: Event Completed
    Running --> Terminated: Exit
    Terminated --> [*]
```

The extended model is conceptual. Actual operating systems may use different state representations and transition rules.

# 🗁 Process States and CPU Scheduling

### 🖆 Ready Queue

The ready queue contains runnable processes or threads waiting for CPU allocation.

The scheduler selects tasks according to scheduling policies and priorities.

Common scheduling approaches include:

* First-Come, First-Served.
* Shortest Job First.
* Priority Scheduling.
* Round Robin.
* Multilevel Queue Scheduling.
* Multilevel Feedback Queue Scheduling.

### 🖆 Waiting Queues

Waiting queues contain tasks blocked on particular events or resources.

Examples include:

* Disk I/O completion queues.
* Network event queues.
* Timer queues.
* Synchronization wait queues.
* Device-related wait queues.

A task leaves the relevant waiting condition when the required event occurs.

### 🖆 Scheduler and Dispatcher

The scheduler determines which runnable task should execute.

The dispatcher performs the work required to transfer CPU execution to the selected task.

```mermaid id="m5sgb8"
flowchart TD
    A["Runnable Tasks"] --> B["Ready Queue"]
    B --> C["CPU Scheduler"]
    C --> D["Selected Task"]
    D --> E["Dispatcher"]
    E --> F["CPU Execution"]
    F --> G{"Task Condition"}
    G -->|"Preempted"| B
    G -->|"Blocked"| H["Waiting Queue"]
    H -->|"Event Completed"| B
    G -->|"Finished"| I["Terminated"]
```

# 🗁 Process State vs Thread State

### 🖆 Process-Level State

A process represents a resource and protection environment.

It has process-level information such as:

* Process identifier.
* Address space.
* Security credentials.
* Resource references.
* Process relationships.

### 🖆 Thread-Level State

A thread represents an execution path within a process.

Thread execution state includes:

* Program counter.
* CPU registers.
* Stack.
* Scheduling information.
* Thread-specific execution status.

Modern operating systems commonly schedule threads rather than treating an entire multithreaded process as one indivisible execution unit.

### 🖆 Process and Thread Comparison

| Process Concept | Thread Concept |
|---|---|
| Process creation | Thread creation |
| Process address space | Shared process address space |
| Process-level resources | Thread-specific execution context |
| Process termination | Thread termination |
| Process management | Thread scheduling and synchronization |

# 🗁 Linux Process States

### 🖆 Linux Task State Fundamentals

Linux represents processes and threads using kernel task structures.

The `ps` command displays state information through the `STAT` column.

Common primary state indicators include:

| State | Meaning |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep |
| `T` | Stopped or traced |
| `Z` | Zombie |
| `I` | Idle kernel thread |

These states describe Linux task conditions and do not map exactly to every state in the simplified five-state model.

### 🖆 Running or Runnable State

`R` indicates that a task is executing or eligible to execute.

Inspect runnable tasks:

```bash
ps -eo pid,ppid,state,stat,comm
```

### 🖆 Interruptible Sleep

`S` represents interruptible sleep.

The task is waiting for an event and can generally be awakened by an appropriate signal or event.

### 🖆 Uninterruptible Sleep

`D` commonly represents a task waiting for certain kernel operations, often involving I/O.

Inspect tasks in this state:

```bash
ps -eo pid,state,wchan:32,comm | awk '$2 == "D"'
```

A task in uninterruptible sleep is not necessarily experiencing a failure. Persistent occurrences may indicate an underlying resource or device problem.

### 🖆 Stopped or Traced State

`T` represents a stopped or traced task.

A task may enter this state because of job-control signals or debugger activity.

### 🖆 Zombie State

`Z` represents a terminated child process whose exit status has not yet been collected by its parent.

Inspect zombie processes:

```bash
ps -eo pid,ppid,state,comm | awk '$3 == "Z"'
```

### 🖆 Idle Kernel Thread

`I` represents an idle kernel thread.

This state is associated with kernel-thread management rather than ordinary user application execution.

# 🗁 Windows Process and Thread States

### 🖆 Windows Execution States

Windows manages process and thread objects separately.

A process is primarily a container for resources and an address space, while threads represent schedulable execution units.

Windows thread scheduling uses states such as:

* Initialized.
* Ready.
* Running.
* Standby.
* Waiting.
* Transition.
* Terminated.

These states describe Windows thread scheduling rather than the simplified process-state model.

### 🖆 Inspect Windows Processes

```powershell
Get-Process |
    Select-Object Id, ProcessName, CPU, WorkingSet64
```

Inspect process and parent identifiers:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name
```

### 🖆 Windows Process Monitoring Tools

* Task Manager.
* Resource Monitor.
* Process Explorer.
* Performance Monitor.
* Windows Performance Analyzer.

These tools help investigate process activity, thread behavior, resource consumption, and scheduling problems.

# 🗁 Process State Monitoring

### 🖆 Linux Monitoring

Display process states:

```bash
ps -eo pid,ppid,state,stat,comm
```

Display a process tree:

```bash
pstree -p
```

Monitor processes interactively:

```bash
top
```

Inspect a specific process:

```bash
cat /proc/<PID>/status
```

### 🖆 macOS Monitoring

Display process information:

```bash
ps -axo pid,ppid,state,stat,comm
```

Monitor processes:

```bash
top
```

Use Activity Monitor for graphical inspection.

### 🖆 Android Monitoring

List application processes:

```bash
adb shell ps -A
```

Monitor system processes:

```bash
adb shell top
```

Inspect Android application process information:

```bash
adb shell dumpsys activity processes
```

# 🗁 Process State Troubleshooting

### 🖆 Process Stuck in Runnable State

Possible causes:

* CPU contention.
* Excessive runnable threads.
* High-priority workloads.
* CPU-intensive application logic.

Investigation:

```bash
top
ps -eo pid,ppid,state,%cpu,comm --sort=-%cpu
```

### 🖆 Process Stuck in Waiting State

Possible causes:

* Slow storage.
* Network delays.
* Unavailable resources.
* Deadlocks.
* Unresponsive external services.

Investigation:

```bash
ps -eo pid,ppid,state,wchan:32,comm
```

### 🖆 Process Stuck in Uninterruptible Sleep

Possible causes:

* Storage device problems.
* Filesystem errors.
* Network filesystem delays.
* Kernel-level resource waits.

Investigation:

```bash
dmesg --level=err,warn
ps -eo pid,state,wchan:32,comm
```

### 🖆 Zombie Processes

Possible causes:

* Parent process does not collect child exit statuses.
* Incorrect child-process supervision.
* Parent process is blocked or malfunctioning.

Investigation:

```bash
ps -eo pid,ppid,state,comm | awk '$3 == "Z"'
```

Correct the parent process so it properly collects child termination information.

# 🗁 Best Practices

### 🖆 Process State Management

* Understand the difference between runnable and blocked tasks.
* Monitor long-running processes.
* Investigate persistent uninterruptible sleep.
* Use appropriate scheduling policies.
* Avoid unnecessary busy waiting.
* Handle synchronization correctly.
* Collect child-process exit statuses.
* Monitor zombie processes.
* Use operating-system-specific tools to inspect task states.
* Distinguish conceptual process states from actual kernel state representations.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Linux Process States

1. Open a Linux terminal.
2. Start a long-running process.
3. Display its process state.
4. Start a process that waits for input.
5. Compare the state of both processes.
6. Observe their states using `ps` and `top`.

### 🖆 Exercise: Observe a Stopped Process

Start a foreground process:

```bash
sleep 300
```

Press `Ctrl+Z` to suspend it through terminal job control.

Inspect the process:

```bash
ps -o pid,state,stat,comm -p <PID>
```

Resume it in the background:

```bash
bg
```

Terminate it when finished:

```bash
kill <PID>
```

### 🖆 Exercise: Identify Zombie Processes

1. Create a parent-child test program.
2. Allow the child to terminate.
3. Delay the parent's call to `wait()`.
4. Inspect the process table.
5. Identify the zombie state.
6. Allow the parent to collect the child's exit status.

### 🖆 Exercise: Compare Operating Systems

1. Inspect process information on Linux.
2. Inspect processes using Windows Task Manager.
3. Inspect processes using macOS Activity Monitor.
4. Compare the available state and scheduling information.
5. Document the differences between operating-system representations.

# 🗁 Key Takeaways

* Process states describe the execution condition of a process or thread.
* The basic five-state model includes new, ready, running, waiting, and terminated.
* Extended models may include ready-suspended and blocked-suspended states.
* State transitions occur because of scheduling decisions, events, and termination.
* Ready tasks are eligible for CPU allocation.
* Waiting tasks require an event or resource before becoming runnable.
* Modern operating systems commonly schedule threads.
* Linux exposes task-state information through commands and the `/proc` filesystem.
* Windows maintains detailed thread scheduling states.
* Process-state monitoring helps diagnose CPU contention, blocked operations, and lifecycle problems.
