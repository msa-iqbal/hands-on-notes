# Process Basics

A process is an executing instance of a program. It is one of the fundamental abstractions provided by an operating system to manage application execution, CPU scheduling, memory allocation, and system resources.

Every running application depends on processes and threads to perform work. Understanding process fundamentals helps explain how operating systems execute programs, isolate applications, manage resources, and support concurrent workloads.

# 🗁 Program and Process

### 🖆 What Is a Program?

A program is a collection of instructions and associated data stored in an executable file or another executable format.

A program is passive until an execution request causes the operating system to load or interpret it.

Examples:

* A compiled C executable.
* A Java application packaged as a JAR file.
* A Python script.
* A Windows executable file.
* An application installed on a mobile device.

### 🖆 What Is a Process?

A process is an instance of a program that is being executed.

The operating system provides the process with an execution environment containing:

* A virtual address space.
* Execution context.
* One or more threads.
* Open files and other resource references.
* Security credentials.
* Scheduling information.
* Process identification information.

### 🖆 Program vs Process

| Characteristic | Program | Process |
|---|---|---|
| Nature | Passive | Active |
| Location | Storage | Managed execution environment |
| Execution | Not executing | Executing or waiting |
| Memory | File contents | Virtual address space |
| Resources | Does not independently own runtime resources | Uses operating-system resources |
| Identity | File or executable identity | Process identifier |
| Lifetime | Exists as a stored artifact | Exists during its execution lifecycle |

### 🖆 Multiple Processes from One Program

The same executable can be launched multiple times, creating separate processes.

```mermaid
flowchart TD
    A["Application Executable"] --> B["Process A"]
    A --> C["Process B"]
    A --> D["Process C"]

    B --> E["Independent Execution State"]
    C --> F["Independent Execution State"]
    D --> G["Independent Execution State"]
```

Each process generally has its own virtual address space and execution context. Processes may still share resources through explicit operating-system mechanisms.

# 🗁 Process Components

### 🖆 Process Identifier

A Process Identifier (PID) is a numeric identifier assigned to a process by the operating system.

The PID is used to identify and manage a process.

Linux example:

```bash
ps -p 1 -o pid,ppid,comm
```

PowerShell example:

```powershell
Get-Process | Select-Object Id, ProcessName
```

The identifier is not necessarily permanent. Operating systems can reuse process identifiers after a process terminates.

### 🖆 Process Control Block

The Process Control Block (PCB) is a kernel-managed structure containing information required to manage a process.

Common information includes:

* PID and parent process ID.
* Process state.
* CPU execution context.
* Scheduling parameters.
* Memory-management information.
* Resource references.
* Security credentials.
* Accounting information.

The exact implementation differs between operating systems.

### 🖆 Process Address Space

A process typically receives a virtual address space that provides an isolated view of memory.

Its logical regions commonly include:

| Region | Purpose |
|---|---|
| Text | Executable instructions |
| Data | Initialized global and static variables |
| BSS | Zero-initialized or uninitialized static storage |
| Heap | Dynamically allocated memory |
| Stack | Function calls and local variables |
| Memory mappings | Shared libraries, mapped files, and other regions |

A simplified representation:

```text
High Addresses
+--------------------------+
|          Stack           |
|     Function Frames      |
+--------------------------+
|                          |
|       Free Address       |
|          Space           |
|                          |
+--------------------------+
|           Heap           |
|   Dynamic Allocations    |
+--------------------------+
|           BSS            |
|    Zero-initialized      |
|    Static Variables      |
+--------------------------+
|           Data           |
|    Initialized Static    |
|        Variables         |
+--------------------------+
|           Text           |
|     Program Instructions |
+--------------------------+
Low Addresses
```

This is a conceptual layout. Actual memory mappings depend on the executable format, architecture, runtime, and operating system.

### 🖆 Process Resources

A process can use several operating-system-managed resources:

* CPU time.
* Physical memory.
* Virtual memory.
* Open files.
* Network connections.
* Devices.
* IPC objects.
* Security credentials.

The operating system tracks and controls access to these resources.

# 🗁 Process Execution

### 🖆 Process Creation Overview

A process begins when an operating system receives a request to execute a program or create a new process.

A simplified execution sequence:

```mermaid
flowchart TD
    A["Execution Request"] --> B["Create Process Structures"]
    B --> C["Assign Process Identifier"]
    C --> D["Initialize Address Space"]
    D --> E["Load or Prepare Program"]
    E --> F["Initialize Execution Context"]
    F --> G["Make Process Runnable"]
    G --> H["Scheduler Selects Process"]
    H --> I["Execute Instructions"]
```

### 🖆 Process Creation in Linux

Linux provides system calls for process creation and program execution.

Important interfaces include:

* `fork()` — creates a child process.
* `clone()` — creates a task with configurable resource-sharing behavior.
* `execve()` — replaces the current process image with a new program.
* `wait()` and related system calls — allow a parent to collect child-process termination status.

A simplified example:

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void) {
    pid_t pid = fork();

    if (pid < 0) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {
        printf("Child process: %d\n", getpid());
    } else {
        printf("Parent process: %d\n", getpid());
        wait(NULL);
    }

    return 0;
}
```

The `fork()` call creates a child process. Both parent and child continue execution from the point immediately following the call, with different return values.

### 🖆 Process Creation in Windows

Windows provides process-creation APIs such as:

* `CreateProcess()`.
* `CreateProcessAsUser()`.
* `CreateProcessWithTokenW()`.

A process created through `CreateProcess()` receives a process handle and process identifier.

PowerShell example:

```powershell
$process = Start-Process notepad.exe -PassThru

$process.Id
$process.ProcessName
```

### 🖆 Process Creation in Python

Python provides the `subprocess` module for launching external programs.

```python
import subprocess

process = subprocess.Popen(["python", "--version"])

return_code = process.wait()

print("Exit code:", return_code)
```

`Popen()` starts a child process and returns a process object that can be used to interact with it.

# 🗁 Process and Thread

### 🖆 What Is a Thread?

A thread is an execution unit within a process.

A process may contain one or multiple threads that execute concurrently.

Threads belonging to the same process generally share:

* Virtual address space.
* Heap memory.
* Global variables.
* Open file descriptors or handles.
* Process-level resources.

Each thread has its own:

* Program counter.
* CPU registers.
* Stack.
* Thread identifier.
* Scheduling state.

### 🖆 Process vs Thread

| Characteristic | Process | Thread |
|---|---|---|
| Execution environment | Independent process environment | Execution unit within a process |
| Address space | Normally separate | Shared with threads in the same process |
| Resource ownership | Process-level resources | Uses process resources |
| Stack | Has thread stacks | Has its own stack |
| Communication | Often requires IPC | Can communicate through shared memory |
| Creation overhead | Generally higher | Generally lower |
| Failure isolation | Greater isolation between processes | A thread failure can affect the entire process |

### 🖆 Process and Thread Relationship

```mermaid
flowchart TD
    A["Operating System"] --> B["Process A"]
    A --> C["Process B"]

    B --> D["Thread A1"]
    B --> E["Thread A2"]
    B --> F["Thread A3"]

    C --> G["Thread B1"]
    C --> H["Thread B2"]
```

A process provides the resource and protection environment, while its threads execute instructions within that environment.

# 🗁 Process Hierarchy

### 🖆 Parent and Child Processes

A parent process can create one or more child processes.

The relationship forms a process hierarchy.

In Unix-like systems, the parent process identifier is commonly available through `getppid()`.

Linux inspection:

```bash
ps -o pid,ppid,comm -p $$
```

PowerShell inspection:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name
```

### 🖆 Process Tree

A process tree represents parent-child relationships.

```mermaid
flowchart TD
    A["System Initialization"] --> B["Service Manager"]
    A --> C["System Service"]

    B --> D["Web Server"]
    B --> E["Database Server"]

    D --> F["Worker Process"]
    D --> G["Helper Process"]

    E --> H["Maintenance Process"]
```

The actual hierarchy depends on the operating system and the applications running on it.

### 🖆 Orphan Processes

An orphan process is a child process whose original parent has terminated.

On Unix-like systems, orphan processes are typically adopted by an appropriate system reaper process, often PID 1 or a configured subreaper.

### 🖆 Zombie Processes

A zombie process is a terminated child process whose parent has not yet collected its termination status.

The process has finished execution, but a small amount of process-table information remains until it is reaped.

On Linux, a process in zombie state is commonly displayed as `Z`.

```bash
ps -eo pid,ppid,state,comm | awk '$3 == "Z"'
```

# 🗁 Process Execution Context

### 🖆 CPU Context

A process's execution context includes the information needed to resume its execution.

Important components include:

* Program counter.
* General-purpose registers.
* Stack pointer.
* Processor status information.
* Memory-management context.
* Architecture-specific state.

In practice, scheduling occurs at the thread level on many modern operating systems. The kernel saves and restores thread execution context while maintaining process-level resource information.

### 🖆 Context Switching

A context switch occurs when the CPU stops executing one thread and begins executing another.

It may happen because:

* A time slice expires.
* A thread blocks for I/O.
* A higher-priority thread becomes runnable.
* A scheduling event occurs.
* The running thread yields execution.

Context switching has overhead because the operating system must preserve and restore execution state and may incur cache or translation-lookaside-buffer effects.

### 🖆 User Mode and Kernel Mode

Operating systems commonly distinguish between user mode and kernel mode.

| Mode | Description |
|---|---|
| User mode | Restricted execution mode used by applications |
| Kernel mode | Privileged execution mode used by the operating-system kernel |

Applications request privileged operations through system calls.

```mermaid
flowchart TD
    A["Application Thread"] --> B["User Mode"]
    B --> C["System Call"]
    C --> D["Kernel Mode"]
    D --> E["Kernel Operation"]
    E --> F["Return from System Call"]
    F --> B
```

# 🗁 Process Identification and Inspection

### 🖆 Linux Process Information

List processes:

```bash
ps aux
```

Inspect a process:

```bash
ps -p 1 -o pid,ppid,user,state,comm
```

Display process hierarchy:

```bash
pstree -p
```

Inspect kernel-exposed process information:

```bash
cat /proc/1/status
```

Display the current process identifier:

```bash
echo $$
```

### 🖆 Windows Process Information

List processes:

```powershell
Get-Process
```

Inspect a process:

```powershell
Get-Process -Id 1234
```

Display process hierarchy information:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name
```

### 🖆 macOS Process Information

List processes:

```bash
ps aux
```

Inspect a specific process:

```bash
ps -p 1 -o pid,ppid,state,comm
```

Display process hierarchy:

```bash
ps -axo pid,ppid,stat,comm
```

# 🗁 Practical Examples

### 🖆 Inspect a Running Process

Linux:

```bash
sleep 300 &
PID=$!

ps -p "$PID" -o pid,ppid,state,comm

kill "$PID"
```

This example starts a background process, retrieves its PID, inspects it, and terminates it.

### 🖆 Launch and Inspect a Windows Process

```powershell
$process = Start-Process notepad.exe -PassThru

Get-Process -Id $process.Id |
    Select-Object Id, ProcessName, StartTime

Stop-Process -Id $process.Id
```

### 🖆 Inspect Process Parentage with Python

```python
import os

print("Process ID:", os.getpid())
print("Parent Process ID:", os.getppid())
```

This example displays the current Python process identifier and its parent process identifier.

# 🗁 Process Basics Best Practices

### 🖆 Process Management Practices

* Identify processes using their PID and executable name.
* Inspect parent-child relationships before terminating processes.
* Monitor CPU and memory consumption.
* Avoid terminating critical system processes without understanding their role.
* Use process-specific tools to diagnose application failures.
* Understand the difference between process and thread resources.
* Use appropriate synchronization when sharing resources.
* Collect exit statuses when managing child processes.
* Apply resource limits to prevent uncontrolled resource consumption.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Running Processes

1. List all running processes on your operating system.
2. Identify the PID and parent PID of several processes.
3. Find the process associated with your terminal.
4. Inspect its execution state.
5. Display the process hierarchy.

### 🖆 Exercise: Create a Child Process

1. Write a small C program using `fork()`.
2. Print the PID of the parent.
3. Print the PID of the child.
4. Print the parent PID from the child.
5. Use `wait()` to collect the child's termination status.

### 🖆 Exercise: Inspect Process Resources

1. Start a long-running process.
2. Inspect its memory usage.
3. Observe its CPU utilization.
4. Identify its open resources.
5. Terminate it and verify that it has exited.

# 🗁 Key Takeaways

* A program is a passive executable, while a process is an active execution instance.
* Every process has an operating-system-managed execution environment.
* Process identifiers provide a way to identify running processes.
* The Process Control Block stores information needed for process management.
* Processes have virtual address spaces and use operating-system resources.
* A process may contain multiple threads.
* Parent and child processes form process hierarchies.
* Zombie and orphan processes represent different lifecycle conditions.
* Context switching allows the CPU to execute different threads.
* Process inspection tools help administrators and developers understand application behavior.
