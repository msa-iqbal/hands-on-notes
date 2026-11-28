# macOS Processes

A process is an instance of a running program. When an application or command executes in macOS, the operating system creates a process to manage its execution and resources.

macOS uses the XNU hybrid kernel, which combines Mach and BSD components to manage processes, threads, scheduling, memory, and system resources.

Processes are fundamental to multitasking. Multiple applications and background services can execute concurrently while the operating system coordinates CPU time, memory, and access to hardware resources.

Understanding processes is essential for:

* Monitoring application activity.
* Diagnosing unresponsive applications.
* Investigating high CPU or memory usage.
* Managing background tasks.
* Troubleshooting system performance.
* Understanding application and service lifecycles.

# 🗁 Program vs Process

A program and a process are related but different concepts.

| Program | Process |
|---|---|
| A stored executable or application | An executing instance of a program |
| Passive collection of instructions and resources | Active execution context |
| Exists as files on storage | Exists while execution is active |
| Does not independently consume CPU time | Uses CPU time when scheduled |
| Can be executed multiple times | Each execution creates a separate process |

For example, Safari is an application stored on disk. When launched, macOS creates processes to execute its application components.

Multiple processes can belong to the same application.

# 🗁 Process Creation

macOS uses Unix process-creation mechanisms, including `fork()`, `exec()`, and `posix_spawn()`.

A simplified process-creation sequence is:

```text
Parent Process
      |
      v
Create Child Process
      |
      v
Initialize Process Context
      |
      v
Load or Replace Program Image
      |
      v
Execute Program
      |
      v
Process Runs
      |
      v
Exit
```

Important system calls include:

| System Call | Purpose |
|---|---|
| `fork()` | Creates a child process from the calling process |
| `exec()` family | Replaces the current process image with another program |
| `posix_spawn()` | Creates a process and starts a specified program |
| `wait()` | Waits for a child process to change state |
| `exit()` | Terminates the calling process |

Modern macOS applications and system components may use different process-creation mechanisms depending on their requirements.

# 🗁 Process Identifier (PID)

Every running process has a unique process identifier called a PID.

The PID allows the operating system and administrative tools to identify a process.

Display the current shell's PID:

```zsh
echo $$
```

Display the PID of a command:

```zsh
sleep 300 &
```

The `&` runs the command in the background.

Display its PID:

```zsh
echo $!
```

Find a process by name:

```zsh
pgrep -fl Safari
```

Display detailed information about a process:

```zsh
ps -p 1234 -o pid,ppid,user,stat,%cpu,%mem,command
```

The PID is temporary. It may be reused after a process terminates.

# 🗁 Parent Process and Child Process

A process can create other processes.

The process that creates another process is called the parent process. The newly created process is called the child process.

Each process has:

* PID — Process Identifier.
* PPID — Parent Process Identifier.

Display process relationships:

```zsh
ps -axo pid,ppid,stat,command
```

Display the parent process ID of the current shell:

```zsh
ps -o pid,ppid,command -p $$
```

A simplified process hierarchy:

```text
launchd
   |
   +-- Application Process
   |      |
   |      +-- Helper Process
   |      |
   |      +-- Worker Process
   |
   +-- Terminal Application
          |
          +-- Zsh
                 |
                 +-- Git
                 |
                 +-- Node.js
```

This diagram illustrates a simplified process relationship. Actual macOS process trees vary by application and system version.

# 🗁 Process States

A process moves through different states during its lifecycle.

Common process states include:

| State | Description |
|---|---|
| New | Process is being created |
| Ready | Process is eligible for CPU scheduling |
| Running | Process is currently executing |
| Waiting | Process is waiting for an event or resource |
| Stopped | Process execution has been suspended |
| Zombie | Process has terminated but its parent has not collected its exit status |

The exact state representation depends on the operating system and monitoring tool.

On macOS, `ps` displays process state information in its `STAT` column.

Example:

```zsh
ps -axo pid,stat,command
```

Common state indicators include:

* `R` — Running or runnable.
* `S` — Sleeping.
* `T` — Stopped or traced.
* `Z` — Zombie.
* `I` — Idle kernel thread.

Additional characters can indicate properties such as session leadership or foreground process-group membership.

# 🗁 Process Lifecycle

A process generally follows a lifecycle from creation to termination.

```text
             Create
               |
               v
             Ready
               |
               v
            Running
               |
        +------+------+
        |             |
        v             v
      Waiting       Ready
        |             ^
        |             |
        +-------------+
               |
               v
          Terminated
```

The operating system scheduler determines when a runnable process receives CPU time.

A running process may become blocked while waiting for:

* Disk input or output.
* Network communication.
* User input.
* Locks or synchronization events.
* Other processes or system resources.

When the required event occurs, the process can become runnable again.

# 🗁 Process vs Thread

A process is an independent execution environment, while a thread is an execution path within a process.

A process can contain multiple threads.

| Process | Thread |
|---|---|
| Has its own process identity | Belongs to a process |
| Has a separate virtual address space | Shares process address space |
| Owns process-level resources | Uses resources belonging to its process |
| Has one or more threads | Represents an execution unit |
| Inter-process communication may require explicit mechanisms | Threads can communicate through shared memory |

Example:

```text
Application Process
        |
        +-- Main Thread
        |
        +-- Rendering Thread
        |
        +-- Network Thread
        |
        +-- Background Worker Thread
```

Threads allow applications to perform multiple tasks concurrently within one process.

# 🗁 macOS Kernel and Process Management

macOS uses the XNU kernel, which combines several major architectural components.

**Mach**

Mach provides fundamental mechanisms such as:

* Task and thread management.
* Scheduling.
* Virtual memory.
* Inter-process communication primitives.

**BSD**

The BSD component provides traditional Unix process and system interfaces, including:

* Process identifiers.
* Unix process management.
* User and group credentials.
* Signals.
* File descriptors.
* POSIX-compatible system calls.

**I/O Kit**

I/O Kit provides an object-oriented framework for device drivers and hardware interaction.

Together, these components support macOS process execution and resource management.

# 🗁 Process Scheduling

Process scheduling determines which runnable thread receives CPU time.

macOS uses priority-based scheduling mechanisms with support for different workload characteristics.

Scheduling considerations include:

* Thread priority.
* Interactive responsiveness.
* CPU availability.
* System workload.
* Real-time requirements.
* Resource constraints.

The kernel scheduler manages threads rather than simply assigning CPU time to an entire application as one indivisible unit.

Inspect process scheduling information:

```zsh
ps -axo pid,pri,ni,stat,command
```

Display thread information:

```zsh
ps -M -p 1234
```

The exact scheduling details available through command-line tools depend on the macOS version.

# 🗁 Foreground and Background Processes

A foreground process is associated with the terminal's current foreground process group.

A background process executes without controlling the terminal's foreground interaction.

Run a command in the foreground:

```zsh
sleep 60
```

Run a command in the background:

```zsh
sleep 300 &
```

Display shell jobs:

```zsh
jobs
```

Bring a background job into the foreground:

```zsh
fg %1
```

Suspend a foreground process using:

```text
Ctrl + Z
```

Resume it in the background:

```zsh
bg %1
```

Terminate a shell job:

```zsh
kill %1
```

Shell job control applies to processes managed by the current shell session. It is different from system-wide process management.

# 🗁 Process Signals

Signals are software notifications used to communicate events to processes.

Signals can request termination, suspension, continuation, or other behavior.

Common Unix signals include:

| Signal | Number | Description |
|---|---:|---|
| `SIGHUP` | 1 | Hangup |
| `SIGINT` | 2 | Interrupt |
| `SIGQUIT` | 3 | Quit |
| `SIGKILL` | 9 | Force termination |
| `SIGTERM` | 15 | Termination request |
| `SIGSTOP` | 17 or 19 | Stop process; number is platform-dependent |
| `SIGCONT` | 19 or 18 | Continue a stopped process; number is platform-dependent |

Signal numbers can vary across Unix platforms. Prefer signal names when writing portable commands.

Send a termination request:

```zsh
kill -TERM 1234
```

Send an interrupt:

```zsh
kill -INT 1234
```

Stop a process:

```zsh
kill -STOP 1234
```

Continue a stopped process:

```zsh
kill -CONT 1234
```

Force termination:

```zsh
kill -KILL 1234
```

`SIGKILL` cannot be caught or ignored by the target process. It should be used only when normal termination does not work.

# 🗁 Process Termination

A process normally terminates when:

* Its program completes successfully.
* It encounters an unrecoverable error.
* It receives a termination signal.
* The operating system terminates it under certain conditions.

Request graceful termination:

```zsh
kill -TERM 1234
```

Check whether it is still running:

```zsh
ps -p 1234
```

Terminate a process by name:

```zsh
pkill -TERM application-name
```

Forcefully terminate a process:

```zsh
kill -9 1234
```

When an application is unresponsive, prefer normal application termination or `SIGTERM` before using `SIGKILL`.

# 🗁 Zombie Processes

A zombie process is a process that has terminated but still has an entry in the process table because its parent has not collected its exit status.

A zombie process:

* Has completed execution.
* Does not continue executing instructions.
* Retains a process-table entry.
* Usually consumes very little system resources.

Find zombie processes:

```zsh
ps -axo pid,ppid,stat,command | awk '$3 ~ /Z/'
```

A zombie normally disappears after its parent calls an appropriate waiting function or terminates and its child is adopted by a system process that collects its exit status.

Sending `SIGKILL` to a zombie does not solve the underlying issue because the process has already terminated.

# 🗁 Daemon Processes

A daemon is a background process that provides a system or application service.

Examples include:

* Network services.
* Scheduling services.
* Logging services.
* Background synchronization.
* System monitoring.

macOS uses `launchd` as its primary service and process-management framework.

Examples of system daemon locations include:

```text
/System/Library/LaunchDaemons/
/Library/LaunchDaemons/
```

User-level agents commonly use:

```text
/System/Library/LaunchAgents/
/Library/LaunchAgents/
~/Library/LaunchAgents/
```

A daemon generally operates independently of a user's interactive terminal session.

Service configuration and management are covered in the macOS services section.

# 🗁 Process Memory

Each process has a virtual address space.

The operating system maps virtual memory to physical memory and manages memory protection between processes.

Common memory regions include:

| Region | Purpose |
|---|---|
| Text | Executable instructions |
| Data | Initialized global and static variables |
| BSS | Uninitialized global and static variables |
| Heap | Dynamically allocated memory |
| Stack | Function calls and local variables |
| Shared mappings | Shared libraries and mapped resources |

A simplified process memory layout:

```text
High Addresses
      |
      v
+-------------------+
|       Stack       |
|        |          |
|        v          |
|                   |
|    Free Space     |
|                   |
|        ^          |
|        |          |
|       Heap        |
+-------------------+
|        BSS        |
+-------------------+
|       Data        |
+-------------------+
|       Text        |
+-------------------+
Low Addresses
```

This is a conceptual layout. Actual memory organization depends on architecture, executable format, memory mappings, and operating system implementation.

Inspect memory information for a process:

```zsh
ps -p 1234 -o pid,rss,vsz,command
```

The `RSS` value represents resident memory, while `VSZ` represents virtual memory size. Their exact units and interpretation should be checked against the relevant macOS manual page.

# 🗁 Process CPU and Resource Usage

Processes consume resources while executing.

Important metrics include:

* CPU utilization.
* Resident memory.
* Virtual memory.
* Thread count.
* File descriptors.
* Disk input/output.
* Network activity.

Display CPU and memory usage:

```zsh
ps -axo pid,ppid,%cpu,%mem,command
```

Sort processes by CPU usage:

```zsh
ps -axo pid,%cpu,%mem,command | sort -nr -k2 | head -n 10
```

Display processes sorted by memory usage:

```zsh
ps -axo pid,%mem,%cpu,command | sort -nr -k2 | head -n 10
```

Monitor open files and resources:

```zsh
lsof -p 1234
```

Display the number of open file descriptors:

```zsh
lsof -p 1234 | wc -l
```

These commands help identify applications that consume unusually high system resources.

# 🗁 Inter-Process Communication

Inter-process communication (IPC) allows separate processes to exchange information and coordinate work.

macOS supports several IPC mechanisms.

**Mach messages**

Mach messaging allows communication through Mach ports.

**Pipes**

Pipes pass data between processes.

```zsh
ls | grep ".txt"
```

**Unix domain sockets**

Unix domain sockets allow local processes to communicate through socket endpoints.

**Shared memory**

Processes can access shared memory regions when appropriately configured.

**Signals**

Signals notify processes about events or state changes.

**XPC**

XPC is Apple's inter-process communication technology used by macOS applications and system components.

IPC allows applications to separate responsibilities into independent processes while still coordinating their activities.

# 🗁 Process Isolation and Security

macOS uses multiple security mechanisms to restrict process access to system resources.

Important mechanisms include:

* Virtual memory protection.
* User and group permissions.
* System Integrity Protection.
* App Sandbox.
* Hardened Runtime.
* Code signing.
* Transparency, Consent, and Control (TCC).
* Mandatory access controls and sandbox policies.

These mechanisms help prevent processes from accessing resources without appropriate authorization.

For example, an application may require permission before accessing:

* Camera.
* Microphone.
* Location services.
* Contacts.
* Photos.
* Desktop and Documents folders.

Process isolation is an important part of macOS application security.

# 🗁 Process Inspection Commands

The following commands are useful for everyday process administration.

| Command | Purpose |
|---|---|
| `ps` | Display process information |
| `top` | Monitor running processes |
| `pgrep` | Find processes by name or attributes |
| `pkill` | Send signals to matching processes |
| `kill` | Send a signal to a process |
| `jobs` | Display shell-managed jobs |
| `lsof` | List open files and network connections |
| `nice` | Start a process with a scheduling priority adjustment |
| `renice` | Modify the priority adjustment of a running process |
| `launchctl` | Manage launchd jobs and services |

Examples:

```zsh
ps aux
```

```zsh
pgrep -fl Safari
```

```zsh
lsof -p 1234
```

```zsh
nice -n 10 command-name
```

```zsh
renice 10 -p 1234
```

The `nice` and `renice` utilities adjust scheduling priority values. Their effect depends on system permissions and scheduler behavior.

# 🗁 Practical Process Investigation

Consider an application that is consuming excessive CPU resources.

A basic investigation workflow:

**Step 1: Identify high CPU processes**

```zsh
ps -axo pid,%cpu,%mem,command | sort -nr -k2 | head -n 10
```

**Step 2: Inspect the selected process**

```zsh
ps -p 1234 -o pid,ppid,user,stat,%cpu,%mem,command
```

**Step 3: Inspect its open files**

```zsh
lsof -p 1234
```

**Step 4: Check its child processes**

```zsh
pgrep -P 1234
```

**Step 5: Request graceful termination if necessary**

```zsh
kill -TERM 1234
```

**Step 6: Verify termination**

```zsh
ps -p 1234
```

This workflow provides a structured approach to investigating resource-intensive applications.

# 🗁 Practical Exercises

1. Display the PID of the current shell.
2. Start a background process using `sleep`.
3. Display its PID and inspect its parent process.
4. List all running processes using `ps`.
5. Find Safari processes using `pgrep`.
6. Inspect CPU and memory usage.
7. Suspend and resume a shell-managed background job.
8. Send `SIGTERM` to a test process.
9. Compare `SIGTERM` and `SIGKILL`.
10. Inspect open files using `lsof`.
11. Find zombie processes using `ps` and `awk`.
12. Explore process memory statistics.
13. Identify the relationship between an application and its helper processes.
14. Investigate a high-CPU process using the command-line workflow.

# 🗁 Summary

Processes are the fundamental units through which macOS executes programs and manages application activity.

Important concepts include:

* Program and process differences.
* Process creation and termination.
* PID and PPID.
* Process states and lifecycle.
* Parent and child relationships.
* Process scheduling and threads.
* Foreground and background execution.
* Signals and process termination.
* Daemons and background services.
* Process memory and resource utilization.
* Inter-process communication.
* Process isolation and security.

Understanding process management provides the foundation for monitoring applications, diagnosing performance issues, and administering macOS systems.
