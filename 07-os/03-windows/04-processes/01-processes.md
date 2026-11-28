# Windows Processes

A process is an instance of a running program. When Windows executes an application or system component, it creates a process with its own virtual address space, execution context, resources, and security identity.

Windows uses processes to isolate applications, manage system resources, and coordinate execution between applications and operating system components.

# 🗁 Program vs Process

A program and a process are related but different concepts.

| Program | Process |
|---|---|
| A collection of executable instructions | An executing instance of a program |
| Exists as files on storage | Exists while executing in memory |
| Does not necessarily consume CPU time | Can consume CPU time |
| Can be launched multiple times | Each execution creates a process instance |

For example, opening the same application twice may create two separate processes, depending on how the application is designed.

# 🗁 Windows Process Architecture

A Windows process provides the resources and execution environment required by a running application.

Important components include:

* Virtual address space.
* Executable image.
* Process environment block (PEB).
* Process identifier (PID).
* Security access token.
* Handle table.
* Loaded modules and DLLs.
* One or more threads.
* Process-specific resource information.

A process acts as a container for threads and other execution-related resources.

# 🗁 Process and Thread

A process is a resource container, while a thread is an execution unit scheduled by the Windows operating system.

| Process | Thread |
|---|---|
| Represents a running program instance | Represents an execution path |
| Owns a virtual address space | Executes instructions within a process |
| Contains one or more threads | Belongs to a process |
| Has a process ID (PID) | Has a thread ID (TID) |
| Owns process-level resources | Shares process resources with other threads |

A process can contain multiple threads that execute concurrently.

# 🗁 Process Identifier (PID)

Windows assigns each process a unique process identifier while it exists.

The PID helps administrators and diagnostic tools identify running processes.

List processes with Command Prompt:

```cmd
tasklist
```

Display a process by its image name:

```cmd
tasklist /FI "IMAGENAME eq notepad.exe"
```

Display a process by PID:

```cmd
tasklist /FI "PID eq 1234"
```

List processes with PowerShell:

```powershell
Get-Process
```

Display a specific process:

```powershell
Get-Process -Name notepad
```

Display the PID:

```powershell
(Get-Process -Name notepad).Id
```

PIDs can be reused after a process terminates, so they should not be treated as permanent identifiers.

# 🗁 Process Lifecycle

A Windows process follows a lifecycle from creation to termination.

Typical stages include:

1. Process creation request.
2. Process object and execution environment initialization.
3. Executable image and required dependencies loading.
4. Initial thread creation.
5. Thread execution and resource allocation.
6. Process termination.
7. Resource cleanup and process object management.

Windows manages the process lifecycle through the kernel and user-mode system components.

# 🗁 Process Creation

Windows applications can create new processes using operating system APIs.

Common process creation functions include:

* `CreateProcessW`
* `CreateProcessAsUserW`
* `CreateProcessWithTokenW`
* `ShellExecuteExW`

The `CreateProcessW` API creates a new process and its primary thread.

Example using PowerShell:

```powershell
Start-Process notepad.exe
```

Start a process with a specific working directory:

```powershell
Start-Process `
    -FilePath "notepad.exe" `
    -WorkingDirectory "C:\Users\Public"
```

Start a process with an argument:

```powershell
Start-Process `
    -FilePath "notepad.exe" `
    -ArgumentList "C:\Users\Public\example.txt"
```

# 🗁 Process Termination

A process can terminate normally, encounter an error, or be terminated by another authorized process.

Common termination mechanisms include:

* Application-controlled exit.
* `ExitProcess` API.
* `TerminateProcess` API.
* Task Manager termination.
* Command-line process termination.
* Operating system shutdown.

Terminate a process by name:

```cmd
taskkill /IM notepad.exe
```

Terminate a process by PID:

```cmd
taskkill /PID 1234
```

Force termination:

```cmd
taskkill /F /PID 1234
```

Using PowerShell:

```powershell
Stop-Process -Name notepad
```

Terminate by PID:

```powershell
Stop-Process -Id 1234
```

Force termination:

```powershell
Stop-Process -Name notepad -Force
```

Forced termination does not give an application the opportunity to perform its normal cleanup operations.

# 🗁 Foreground and Background Processes

Windows applications and services execute in different contexts.

**Foreground Processes**

Foreground applications interact directly with the user through graphical interfaces or command-line sessions.

Examples:

* Notepad.
* Windows Terminal.
* File Explorer.
* Web browsers.

**Background Processes**

Background processes execute without requiring continuous user interaction.

Examples:

* Windows Update components.
* Antivirus services.
* Synchronization applications.
* Application background tasks.

A background process can still consume CPU, memory, storage, and network resources.

# 🗁 System Processes

Windows uses system processes to provide operating system functionality.

Common examples include:

| Process | Purpose |
|---|---|
| `System` | Represents important kernel-mode and driver execution activity |
| `System Idle Process` | Represents idle CPU time for each logical processor |
| `smss.exe` | Session Manager Subsystem |
| `csrss.exe` | Client/Server Runtime Subsystem |
| `wininit.exe` | Windows initialization process |
| `services.exe` | Service Control Manager process |
| `lsass.exe` | Local Security Authority Subsystem Service |
| `winlogon.exe` | Windows logon and secure attention handling |
| `explorer.exe` | Windows shell and File Explorer |
| `dwm.exe` | Desktop Window Manager |

The presence of a familiar process name does not guarantee that the executable is legitimate. Process identity should be verified through its executable path, digital signature, and other security information.

# 🗁 Process Memory

Each Windows process has its own virtual address space.

Virtual memory provides isolation between processes and allows Windows to manage physical memory efficiently.

Important memory regions include:

* Executable image sections.
* Loaded DLL sections.
* Heap allocations.
* Thread stacks.
* Memory-mapped files.
* Reserved and committed virtual memory.

Windows manages virtual memory through its memory manager.

Inspect process memory usage with PowerShell:

```powershell
Get-Process |
    Select-Object ProcessName, Id, WorkingSet64, PrivateMemorySize64
```

Display memory usage in megabytes:

```powershell
Get-Process |
    Select-Object ProcessName, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

# 🗁 Process Priority

Windows uses scheduling priorities to determine how threads compete for CPU time.

Processes have priority classes that influence the base priority of their threads.

Common priority classes include:

| Priority Class | Description |
|---|---|
| Idle | Very low scheduling priority |
| Below Normal | Lower than normal |
| Normal | Default priority |
| Above Normal | Higher than normal |
| High | High scheduling priority |
| Real Time | Highest priority class |

Inspect a process priority:

```powershell
Get-Process notepad |
    Select-Object ProcessName, PriorityClass
```

Change process priority:

```powershell
Get-Process notepad |
    ForEach-Object {
        $_.PriorityClass = "BelowNormal"
    }
```

Priority adjustments should be used carefully because they can affect system responsiveness and application performance.

# 🗁 Process Handles

A handle is a reference to an operating system object.

Processes use handles to access resources such as:

* Files.
* Registry keys.
* Events.
* Mutexes.
* Semaphores.
* Processes.
* Threads.
* Communication objects.

Windows maintains a handle table for each process.

A process can obtain handles through operating system APIs such as:

* `CreateFileW`
* `OpenProcess`
* `CreateEventW`
* `CreateMutexW`
* `RegOpenKeyExW`

Handles are generally closed when no longer needed to release associated resources.

# 🗁 Parent and Child Processes

A process can create another process.

The process that creates another process is commonly called the parent, while the newly created process is called the child.

Example:

```powershell
$process = Start-Process notepad.exe -PassThru

$process |
    Select-Object ProcessName, Id
```

Process creation relationships are useful for understanding application behavior, troubleshooting, and security investigations.

Windows does not enforce a permanent parent-child ownership relationship after process creation.

# 🗁 Inspect Process Details

PowerShell provides detailed process information.

Display selected properties:

```powershell
Get-Process |
    Select-Object ProcessName, Id, CPU, Handles, Threads
```

Display process start time:

```powershell
Get-Process |
    Select-Object ProcessName, Id, StartTime
```

Display executable path:

```powershell
Get-Process |
    Select-Object ProcessName, Id, Path
```

Some properties may be unavailable because of permissions, process state, or process type.

Get process information using CIM:

```powershell
Get-CimInstance Win32_Process |
    Select-Object Name, ProcessId, ParentProcessId, ExecutablePath
```

Display command-line arguments:

```powershell
Get-CimInstance Win32_Process |
    Select-Object Name, ProcessId, CommandLine
```

# 🗁 Process Troubleshooting

Process inspection is useful when applications become unresponsive, consume excessive resources, or behave unexpectedly.

**High CPU Usage**

Inspect processes by CPU time:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 ProcessName, Id, CPU
```

The CPU property represents accumulated processor time, not instantaneous CPU utilization.

**High Memory Usage**

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 ProcessName, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

**Unresponsive Application**

Identify the process:

```powershell
Get-Process -Name notepad
```

Attempt normal termination:

```powershell
Stop-Process -Name notepad
```

**Process Access Denied**

Possible causes include:

* Insufficient administrative privileges.
* Protected process restrictions.
* Security software restrictions.
* Process ownership or access-control limitations.

# 🗁 Summary

Windows processes provide isolated execution environments for applications and system components.

Understanding process identifiers, threads, memory, handles, scheduling priorities, and process lifecycle management is essential for Windows troubleshooting, performance analysis, and system administration.
