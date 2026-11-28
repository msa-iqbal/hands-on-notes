# Process Lifecycle

The process lifecycle describes the stages a process passes through from creation to termination. During its lifetime, a process moves between different execution states as the operating system schedules CPU time, handles events, manages resources, and responds to application requests.

Understanding the process lifecycle is essential for studying process scheduling, multitasking, concurrency, resource management, and operating-system troubleshooting.

# 🗁 Process Lifecycle Fundamentals

### 🖆 What Is a Process Lifecycle?

A process lifecycle is the sequence of states and transitions that describe a process's execution from creation until termination.

A typical lifecycle includes:

* Process creation.
* Process initialization.
* Waiting for CPU allocation.
* CPU execution.
* Waiting for an event or resource.
* Resuming execution.
* Process termination.

The exact lifecycle model depends on the operating system and its scheduling implementation.

### 🖆 Process Lifecycle Overview

```mermaid
flowchart TD
    A["Process Creation"] --> B["New"]
    B --> C["Ready"]
    C --> D["Running"]
    D --> E{"Execution Event"}
    E -->|"Time Slice Expires"| C
    E -->|"I/O or Event Wait"| F["Waiting"]
    F -->|"Event Completed"| C
    E -->|"Execution Finished"| G["Terminated"]
```

### 🖆 Why Process Lifecycles Matter

Process lifecycle management allows an operating system to:

* Coordinate multiple running applications.
* Allocate CPU resources.
* Handle blocking operations.
* Manage process execution.
* Respond to hardware and software events.
* Reclaim resources after termination.
* Maintain process relationships.
* Support multitasking and concurrency.

# 🗁 Process Creation

### 🖆 Process Creation Fundamentals

A process is created when an application, system service, or operating-system component requests a new execution environment.

Process creation generally involves:

1. Receiving an execution request.
2. Allocating process-management structures.
3. Assigning a process identifier.
4. Creating or preparing an address space.
5. Loading or preparing executable instructions.
6. Initializing execution context.
7. Establishing security credentials and resource references.
8. Registering the process with the scheduler.

The process eventually becomes eligible for CPU scheduling.

### 🖆 Process Creation in Linux

Linux provides several system calls related to process and task creation.

| System Call | Purpose |
|---|---|
| `fork()` | Creates a child process |
| `vfork()` | Creates a child with temporarily shared address-space behavior |
| `clone()` | Creates a task with configurable resource sharing |
| `execve()` | Replaces the current process image with a new program |

A basic `fork()` example:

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
        printf("Child PID: %d\n", getpid());
    } else {
        printf("Parent PID: %d\n", getpid());
        wait(NULL);
    }

    return 0;
}
```

The parent and child execute independently after a successful `fork()` call. The child receives a different PID, while both processes initially have logically similar memory contents.

### 🖆 Process Creation in Windows

Windows provides process-creation APIs, including:

* `CreateProcess()`.
* `CreateProcessAsUser()`.
* `CreateProcessWithTokenW()`.

PowerShell example:

```powershell
$process = Start-Process notepad.exe -PassThru

Write-Output "Process ID: $($process.Id)"
Write-Output "Process Name: $($process.ProcessName)"
```

### 🖆 Process Creation in Python

Python's `subprocess` module provides an interface for creating and managing child processes.

```python
import subprocess

process = subprocess.Popen(["python", "--version"])

print("Child PID:", process.pid)

return_code = process.wait()

print("Exit code:", return_code)
```

# 🗁 Process Initialization

### 🖆 Initialization Fundamentals

After creation, the operating system prepares the process for execution.

Initialization may include:

* Setting up the virtual address space.
* Loading executable code.
* Mapping shared libraries.
* Initializing runtime data.
* Creating the initial thread.
* Preparing the stack.
* Setting CPU registers.
* Establishing environment variables.
* Assigning security credentials.
* Preparing file and resource references.

The implementation differs across operating systems and executable formats.

### 🖆 Executable Loading

An executable loader prepares a program for execution.

Typical responsibilities include:

* Reading executable metadata.
* Validating executable format.
* Mapping executable sections into memory.
* Loading or mapping required libraries.
* Preparing relocation information.
* Establishing the initial execution environment.
* Transferring control to the program entry point.

Common executable formats include:

| Format | Operating System or Environment |
|---|---|
| ELF | Linux and other Unix-like systems |
| PE | Windows |
| Mach-O | macOS and iOS |
| WebAssembly | WebAssembly runtimes |

### 🖆 Initial Execution Context

The initial execution context contains the information needed to begin running the program.

Depending on the platform, this may include:

* Entry-point address.
* Initial stack.
* Command-line arguments.
* Environment variables.
* Runtime initialization information.
* Initial thread state.

# 🗁 Ready State

### 🖆 What Is the Ready State?

A process or runnable thread is in the ready state when it has the resources needed to execute but is waiting for CPU allocation.

It is not blocked by an external event. It simply has not yet been selected by the scheduler.

### 🖆 Ready Queue

The ready queue contains runnable processes or threads waiting for CPU execution.

The scheduler selects an eligible task according to the active scheduling policy.

```mermaid
flowchart TD
    A["New Process"] --> B["Ready Queue"]
    B --> C["CPU Scheduler"]
    C --> D["CPU"]
    D --> E["Running Task"]
```

### 🖆 Ready State Characteristics

* The process is eligible for CPU execution.
* It is not waiting for an I/O operation to complete.
* It may be delayed by other runnable tasks.
* Its execution context is maintained by the operating system.
* The scheduler determines when it receives CPU time.

### 🖆 Ready vs Waiting

| Ready | Waiting |
|---|---|
| Waiting for CPU allocation | Waiting for an event or resource |
| Eligible for scheduling | Not currently eligible for normal CPU execution |
| Can be selected by the scheduler | Must first become runnable |
| Often caused by CPU contention | Often caused by I/O or synchronization |

# 🗁 Running State

### 🖆 What Is the Running State?

A process or thread is in the running state when it is currently executing instructions on a CPU.

On a multicore system, multiple threads can execute simultaneously on different CPU cores.

### 🖆 Running State Characteristics

* The CPU executes the task's instructions.
* The task can access its permitted resources.
* It may execute system calls.
* It may be interrupted.
* It may voluntarily yield CPU time.
* It may become blocked while waiting for an event.
* It may terminate after completing its work.

### 🖆 Running State Transitions

A running task can transition to several other states.

| Event | Result |
|---|---|
| Time slice expires | Returns to ready |
| Higher-priority task becomes runnable | May be preempted |
| I/O request blocks execution | Enters waiting |
| Synchronization event is unavailable | Enters waiting |
| Execution completes | Enters terminated |
| Voluntary yield | Returns to ready or another scheduling state |

# 🗁 Waiting State

### 🖆 What Is the Waiting State?

A process or thread enters a waiting or blocked state when it cannot continue execution until a required event occurs.

Common reasons include:

* Disk I/O completion.
* Network data arrival.
* User input.
* Lock availability.
* Timer expiration.
* Child-process termination.
* Interprocess communication events.

### 🖆 Waiting State Characteristics

* The task is not eligible for ordinary CPU execution.
* It remains registered with the operating system.
* Its execution context is preserved.
* It waits for a specific event or condition.
* It becomes runnable when the required condition is satisfied.

### 🖆 Blocking I/O Example

Consider an application reading data from a file.

```mermaid
sequenceDiagram
    participant A as Application
    participant K as Operating System
    participant D as Storage Device
    participant S as Scheduler

    A->>K: Request file read
    K->>D: Submit storage operation
    K->>S: Block calling thread
    S->>S: Schedule another runnable task
    D->>K: Data becomes available
    K->>S: Mark waiting thread runnable
    S->>A: Resume thread when scheduled
```

The operating system can schedule another runnable thread while the first thread waits for I/O.

### 🖆 Blocking vs Nonblocking Operations

| Blocking Operation | Nonblocking Operation |
|---|---|
| May suspend the calling thread | Returns without waiting for completion |
| Execution resumes after the operation becomes ready or completes | Application checks or receives completion through an appropriate mechanism |
| Simpler synchronous control flow | Often requires event handling or polling |
| Can reduce available execution concurrency | Can improve concurrency when designed correctly |

# 🗁 Suspended States

### 🖆 What Is a Suspended Process?

A suspended process or thread is one whose execution has been deliberately paused.

Suspension may be requested by a user, debugger, operating system, or application-management component.

Some operating-system lifecycle models distinguish between ready-suspended and blocked-suspended states.

### 🖆 Ready Suspended

A ready-suspended process is eligible to execute but has been suspended and cannot currently be scheduled.

It must be resumed before normal CPU scheduling can continue.

### 🖆 Blocked Suspended

A blocked-suspended process is both suspended and waiting for an event.

The process must be resumed and its required event condition must be satisfied before it can execute.

### 🖆 Suspended State Transitions

```mermaid
flowchart TD
    A["Ready"] --> B["Ready Suspended"]
    B --> A
    C["Waiting"] --> D["Blocked Suspended"]
    D --> C
    D --> E["Event Completed"]
    E --> B
```

Suspended-state terminology is a conceptual lifecycle model. Actual operating systems may represent suspension differently.

# 🗁 Process Termination

### 🖆 What Is Process Termination?

Process termination occurs when a process finishes execution or is stopped before completion.

The operating system performs cleanup and updates process-management information.

### 🖆 Normal Termination

Normal termination occurs when a program completes its intended execution.

Examples include:

* Returning from the program's main function.
* Calling an exit function.
* Completing a system service operation.

Linux example:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    printf("Program completed successfully\n");

    exit(0);
}
```

An exit status of `0` conventionally indicates success. Nonzero values commonly indicate an error or other result.

### 🖆 Abnormal Termination

Abnormal termination occurs when a process cannot continue normally.

Possible causes include:

* Unhandled exceptions.
* Invalid memory access.
* Illegal instructions.
* Fatal signals.
* Resource exhaustion.
* External termination requests.
* Application failures.

### 🖆 Process Cleanup

Termination can involve:

1. Recording the exit status.
2. Closing or releasing resources.
3. Releasing the process address space.
4. Removing scheduling eligibility.
5. Updating process-management structures.
6. Notifying the parent process.
7. Making termination information available for collection.

Some resources may be shared or reference-counted and are not necessarily destroyed immediately when one process exits.

### 🖆 Exit Status

An exit status communicates the result of a process's execution to its parent or calling environment.

Linux shell example:

```bash
bash -c 'exit 0'
echo $?

bash -c 'exit 1'
echo $?
```

PowerShell example:

```powershell
$process = Start-Process cmd.exe `
    -ArgumentList "/c exit 5" `
    -Wait `
    -PassThru

$process.ExitCode
```

# 🗁 Parent and Child Process Lifecycle

### 🖆 Parent Process

A parent process is a process that creates another process.

The newly created process is called a child process.

Parent-child relationships support:

* Application launching.
* Service management.
* Task coordination.
* Child-process supervision.
* Exit-status collection.

### 🖆 Child Process Execution

A parent may:

* Continue executing concurrently.
* Wait for the child to finish.
* Communicate with the child.
* Send signals or termination requests.
* Collect the child's exit status.

### 🖆 Parent-Child Lifecycle

```mermaid
sequenceDiagram
    participant P as Parent Process
    participant K as Operating System
    participant C as Child Process

    P->>K: Request child creation
    K->>C: Create child process
    C->>C: Execute program
    P->>P: Continue or wait
    C->>K: Terminate with exit status
    K->>P: Notify parent
    P->>K: Collect child status
    K->>P: Return exit information
```

### 🖆 Orphan Process

An orphan process is a child process whose parent terminates before the child.

On Unix-like systems, orphan processes are generally adopted by an appropriate system reaper process. This is commonly PID 1, although subreaper mechanisms can change the adoption behavior.

### 🖆 Zombie Process

A zombie process has terminated, but its parent has not yet collected its termination status.

The kernel retains a minimal process-table entry so the parent can retrieve the exit information.

Linux process inspection:

```bash
ps -eo pid,ppid,state,comm | awk '$3 == "Z"'
```

A zombie process is not actively executing instructions and normally does not consume CPU time.

# 🗁 Process Lifecycle Across Operating Systems

### 🖆 Linux

Linux uses kernel task structures and scheduler mechanisms to manage processes and threads.

Useful commands:

```bash
ps -eo pid,ppid,state,comm
top
pstree -p
```

Important interfaces include:

* `fork()`.
* `clone()`.
* `execve()`.
* `wait()`.
* `exit()`.

Linux task-state reporting uses kernel-specific state codes. These do not map one-to-one to every state in a simplified textbook lifecycle.

### 🖆 Windows

Windows manages processes and threads using kernel objects and scheduling mechanisms.

Useful PowerShell commands:

```powershell
Get-Process

Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name
```

Important APIs include:

* `CreateProcess()`.
* `WaitForSingleObject()`.
* `TerminateProcess()`.
* `ExitProcess()`.

Windows also provides process and thread suspension mechanisms, including debugger and native API facilities.

### 🖆 macOS

macOS uses XNU kernel process and thread management.

Useful commands:

```bash
ps aux
top
pgrep -fl process-name
```

Important concepts include:

* BSD process management.
* Mach tasks and threads.
* Signals.
* Process scheduling.
* Launch services.

### 🖆 Android

Android uses Linux kernel process management together with application lifecycle and resource-management policies.

Important concepts include:

* Application process creation.
* Zygote.
* Activity Manager.
* Application process importance.
* Background execution restrictions.
* Memory pressure management.

Useful commands:

```bash
adb shell ps -A
adb shell top
adb shell dumpsys activity processes
```

Android may terminate application processes to reclaim resources. Applications must not assume that their process will remain alive indefinitely.

### 🖆 iOS

iOS uses XNU process and thread management with strict application lifecycle and sandboxing policies.

Important concepts include:

* Application launch.
* Foreground execution.
* Background execution.
* Suspension.
* System resource management.
* Application termination.

Applications should preserve important state because the operating system may suspend or terminate them under platform-specific conditions.

# 🗁 Process Lifecycle Monitoring

### 🖆 Inspect Process States in Linux

```bash
ps -eo pid,ppid,state,stat,comm
```

Common Linux process-state indicators include:

| State | Meaning |
|---|---|
| `R` | Running or runnable |
| `S` | Interruptible sleep |
| `D` | Uninterruptible sleep, commonly waiting for I/O |
| `T` | Stopped or traced |
| `Z` | Zombie |
| `I` | Idle kernel thread |

The `STAT` column may include additional modifiers beyond the primary state.

### 🖆 Inspect Process Information in Windows

```powershell
Get-Process |
    Select-Object Id, ProcessName, CPU, WorkingSet64
```

For additional process and parent-process information:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, CreationDate
```

### 🖆 Inspect Process Information in macOS

```bash
ps -axo pid,ppid,state,stat,comm
```

Activity Monitor also provides a graphical interface for inspecting running applications, processes, and resource usage.

# 🗁 Process Lifecycle Troubleshooting

### 🖆 Process Stuck in Waiting State

Possible causes:

* Slow storage operations.
* Unavailable network resources.
* Deadlocked synchronization.
* Unresponsive external services.
* Long-running blocking operations.

Investigation:

```bash
ps -eo pid,ppid,state,wchan:32,comm
```

The `wchan` field can provide information about a kernel wait location when supported and permitted.

### 🖆 High CPU Usage

Possible causes:

* Infinite loops.
* Excessive computation.
* Busy waiting.
* Inefficient algorithms.
* Excessive thread activity.

Investigation:

```bash
top
ps -eo pid,ppid,%cpu,%mem,comm --sort=-%cpu
```

### 🖆 Zombie Processes

Possible causes:

* Parent process does not call `wait()` or an equivalent mechanism.
* Child-process supervision is incorrectly implemented.
* Parent process is blocked or malfunctioning.

Investigation:

```bash
ps -eo pid,ppid,state,comm | awk '$3 == "Z"'
```

The usual correction is to fix the parent process so that it collects child termination statuses.

### 🖆 Orphan Processes

Possible causes:

* Parent exits before child completion.
* Application launches background tasks without supervision.
* Service-management design does not track child processes.

Investigation:

```bash
ps -eo pid,ppid,comm
```

Review the parent PID and determine which process or system reaper has adopted the child.

# 🗁 Best Practices

### 🖆 Process Lifecycle Management

* Handle process-creation failures.
* Collect child-process exit statuses.
* Avoid unnecessary process creation.
* Release resources after process termination.
* Handle signals and termination requests appropriately.
* Prevent zombie processes through correct child supervision.
* Use timeouts for operations that may block indefinitely.
* Monitor long-running processes.
* Implement graceful shutdown procedures.
* Preserve application state when operating-system lifecycle policies require it.
* Distinguish between process termination and thread termination.

# 🗁 Practical Exercises

### 🖆 Exercise: Observe Process Creation

1. Open a terminal.
2. Start a long-running command.
3. Identify its PID.
4. Inspect its parent PID.
5. Observe its process state.
6. Terminate the process.

Linux example:

```bash
sleep 300 &
PID=$!

ps -p "$PID" -o pid,ppid,state,comm

kill "$PID"
wait "$PID"
```

### 🖆 Exercise: Observe Process States

1. Start a process that performs a long-running computation.
2. Observe its state using `ps`.
3. Start a process that waits for input.
4. Observe its state.
5. Compare runnable and waiting behavior.

### 🖆 Exercise: Create Parent and Child Processes

1. Write a C program using `fork()`.
2. Print the parent and child PIDs.
3. Make the parent wait for the child.
4. Return a nonzero exit status from the child.
5. Retrieve and inspect the exit status using `waitpid()`.

### 🖆 Exercise: Investigate a Zombie Process

1. Create a test program that forks a child.
2. Allow the child to terminate.
3. Temporarily delay the parent before collecting the child's exit status.
4. Inspect the process table.
5. Observe the zombie state.
6. Allow the parent to call `wait()` and inspect the result.

Use an isolated test environment and ensure the parent eventually reaps the child.

# 🗁 Key Takeaways

* A process lifecycle describes the stages from creation to termination.
* Process creation involves allocating and initializing operating-system-managed resources.
* The ready state means a task is eligible for CPU execution.
* The running state means a task is currently executing on a CPU.
* The waiting state means a task is blocked until an event or resource becomes available.
* Suspended states represent execution that has been deliberately paused.
* Process termination includes cleanup and exit-status handling.
* Parent processes can create, supervise, and collect information from child processes.
* Orphan and zombie processes represent different process-management conditions.
* Process monitoring tools help identify lifecycle and execution problems.
