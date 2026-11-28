# Windows Process Management

Windows process management involves monitoring, starting, stopping, prioritizing, and controlling running processes.

Administrators use process management tools to troubleshoot application failures, optimize resource utilization, investigate performance problems, and maintain system stability.

# 🗁 Process Management Tools

Windows provides several tools for managing processes.

| Tool | Purpose |
|---|---|
| Task Manager | Graphical process monitoring and management |
| Process Explorer | Advanced process inspection |
| Resource Monitor | Detailed resource utilization monitoring |
| Performance Monitor | Performance counters and diagnostics |
| Command Prompt | Process management through command-line utilities |
| PowerShell | Scriptable process administration |
| Windows Management Instrumentation (WMI) | Management and monitoring interfaces |
| Windows Management Infrastructure (CIM) | Structured system management through PowerShell |

# 🗁 List Running Processes

Use PowerShell to list running processes:

```powershell
Get-Process
```

Display selected properties:

```powershell
Get-Process |
    Select-Object ProcessName, Id, CPU, WorkingSet64
```

Display processes in a formatted table:

```powershell
Get-Process |
    Format-Table ProcessName, Id, CPU, WorkingSet64 -AutoSize
```

List processes through Command Prompt:

```cmd
tasklist
```

Display detailed information:

```cmd
tasklist /V
```

# 🗁 Start Processes

PowerShell provides `Start-Process` for launching applications.

Start Notepad:

```powershell
Start-Process notepad.exe
```

Start an application with arguments:

```powershell
Start-Process notepad.exe -ArgumentList "C:\Users\Public\notes.txt"
```

Start a process in a specific directory:

```powershell
Start-Process `
    -FilePath "notepad.exe" `
    -WorkingDirectory "C:\Users\Public"
```

Start a process and return its process object:

```powershell
$process = Start-Process notepad.exe -PassThru

$process |
    Select-Object ProcessName, Id
```

# 🗁 Run Processes with Elevated Privileges

Use `-Verb RunAs` to request administrative elevation.

Open PowerShell as administrator:

```powershell
Start-Process powershell.exe -Verb RunAs
```

Run Command Prompt as administrator:

```powershell
Start-Process cmd.exe -Verb RunAs
```

Run an application with elevation:

```powershell
Start-Process notepad.exe -Verb RunAs
```

The user must approve the elevation request or provide administrator credentials, depending on the account configuration.

# 🗁 Stop Processes

Use `Stop-Process` to terminate running processes.

Terminate by name:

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

Terminate multiple process names:

```powershell
Stop-Process -Name notepad, calc -Force
```

For Command Prompt, use:

```cmd
taskkill /IM notepad.exe
```

Force termination:

```cmd
taskkill /F /IM notepad.exe
```

# 🗁 Monitor CPU Usage

Process CPU consumption can help identify applications causing performance problems.

Display processes sorted by accumulated CPU time:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 ProcessName, Id, CPU
```

The `CPU` property represents accumulated processor time in seconds, not instantaneous CPU utilization.

For instantaneous processor utilization, use performance counters:

```powershell
Get-Counter '\Processor(_Total)\% Processor Time'
```

# 🗁 Monitor Memory Usage

The `WorkingSet64` property represents the amount of physical memory currently resident in a process's working set.

Display the top memory-consuming processes:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 ProcessName, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

Display private memory:

```powershell
Get-Process |
    Select-Object ProcessName, Id, PrivateMemorySize64
```

Important memory properties:

| Property | Description |
|---|---|
| `WorkingSet64` | Physical memory currently in the process working set |
| `PrivateMemorySize64` | Private committed memory associated with the process |
| `VirtualMemorySize64` | Virtual address space size |
| `PagedMemorySize64` | Paged memory associated with the process |
| `PeakWorkingSet64` | Maximum recorded working-set size |

These metrics represent different aspects of memory usage and should not be treated as interchangeable.

# 🗁 Monitor Process Threads

A process can contain multiple threads that execute independently.

Inspect process threads:

```powershell
Get-Process notepad |
    Select-Object ProcessName, Id, Threads
```

Display thread details:

```powershell
Get-Process notepad |
    ForEach-Object {
        $_.Threads |
            Select-Object Id, ThreadState, PriorityLevel
    }
```

Thread inspection can help diagnose applications experiencing high CPU usage, deadlocks, or unresponsive behavior.

# 🗁 Change Process Priority

Windows assigns scheduling priorities to threads.

The process priority class influences the base priority of its threads.

Inspect a process priority:

```powershell
Get-Process notepad |
    Select-Object ProcessName, Id, PriorityClass
```

Change priority:

```powershell
(Get-Process notepad).PriorityClass = "BelowNormal"
```

Available priority classes include:

* Idle.
* BelowNormal.
* Normal.
* AboveNormal.
* High.
* RealTime.

Real-time priority should be used with extreme care because it can interfere with normal system scheduling.

# 🗁 Set Processor Affinity

Processor affinity determines which logical processors a process can execute on.

Inspect processor affinity:

```powershell
(Get-Process notepad).ProcessorAffinity
```

Set affinity to the first logical processor:

```powershell
(Get-Process notepad).ProcessorAffinity = 1
```

The affinity mask is a bitmask representing the permitted logical processors.

For example:

| Mask | Logical Processors |
|---|---|
| `1` | CPU 0 |
| `2` | CPU 1 |
| `3` | CPU 0 and CPU 1 |
| `7` | CPU 0, CPU 1, and CPU 2 |
| `15` | CPU 0 through CPU 3 |

The valid mask depends on the processors available to the system and process architecture.

# 🗁 Inspect Process Information with CIM

CIM provides access to structured Windows management information.

List processes:

```powershell
Get-CimInstance Win32_Process
```

Display process identifiers and parent identifiers:

```powershell
Get-CimInstance Win32_Process |
    Select-Object Name, ProcessId, ParentProcessId
```

Display executable paths:

```powershell
Get-CimInstance Win32_Process |
    Select-Object Name, ProcessId, ExecutablePath
```

Display process command lines:

```powershell
Get-CimInstance Win32_Process |
    Select-Object Name, ProcessId, CommandLine
```

Find a process by name:

```powershell
Get-CimInstance Win32_Process `
    -Filter "Name = 'notepad.exe'"
```

# 🗁 Parent and Child Process Management

Windows processes can create additional processes.

The `ParentProcessId` property identifies the process ID recorded as the parent when a process was created.

Inspect process relationships:

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name
```

Find child processes of a specific PID:

```powershell
$parentId = 1234

Get-CimInstance Win32_Process |
    Where-Object ParentProcessId -eq $parentId |
    Select-Object Name, ProcessId, ParentProcessId
```

A parent process may terminate while its child processes continue running. Therefore, parent-child relationships should not be treated as permanent ownership relationships.

# 🗁 Process Resource Monitoring

Resource Monitor provides more detailed information about system resource utilization.

Open Resource Monitor:

```powershell
resmon.exe
```

It provides several monitoring categories:

**CPU**

* Processes using CPU resources.
* Services associated with processes.
* CPU utilization.
* Handle and module information.

**Memory**

* Physical memory usage.
* Hard faults.
* Memory allocation.
* Process working sets.

**Disk**

* Processes performing disk operations.
* File activity.
* Read and write throughput.
* Disk response time.

**Network**

* Processes using network connections.
* TCP connections.
* Listening ports.
* Network activity.

# 🗁 Advanced Process Inspection with Process Explorer

Process Explorer is an advanced process management utility from Microsoft Sysinternals.

It provides detailed information about:

* Running processes.
* Parent-child process relationships.
* Loaded DLLs.
* Open handles.
* Process security tokens.
* Executable paths.
* Digital signatures.
* CPU and memory utilization.

Official documentation:

<https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer>

Process Explorer is particularly useful for investigating unknown processes, handle leaks, DLL loading problems, and application resource consumption.

# 🗁 Process Monitoring with Performance Counters

Windows Performance Counters provide detailed metrics for system and process monitoring.

List available process counters:

```powershell
Get-Counter -ListSet Process
```

Monitor total processor utilization:

```powershell
Get-Counter '\Processor(_Total)\% Processor Time'
```

Monitor process working-set memory:

```powershell
Get-Counter '\Process(*)\Working Set - Private'
```

Monitor process thread counts:

```powershell
Get-Counter '\Process(*)\Thread Count'
```

Counter names can vary with Windows language and system configuration.

# 🗁 Automate Process Monitoring

PowerShell can periodically inspect processes and display resource information.

Example:

```powershell
while ($true) {
    Clear-Host

    Get-Process |
        Sort-Object WorkingSet64 -Descending |
        Select-Object -First 10 ProcessName, Id,
            @{Name = "MemoryMB"; Expression = {
                [math]::Round($_.WorkingSet64 / 1MB, 2)
            }}

    Start-Sleep -Seconds 5
}
```

Stop the monitoring loop using:

```text
Ctrl + C
```

# 🗁 Process Management Best Practices

* Identify processes using their PID and executable path.
* Investigate resource consumption before terminating applications.
* Prefer normal application shutdown when possible.
* Use force termination only when necessary.
* Avoid changing priority classes without a clear reason.
* Avoid restricting processor affinity without performance requirements.
* Monitor parent-child process relationships.
* Investigate unknown processes using digital signatures and executable paths.
* Use Process Explorer for advanced troubleshooting.
* Automate repetitive administrative tasks with PowerShell.
* Avoid terminating critical Windows processes.

# 🗁 Troubleshooting Common Process Problems

**Application Is Not Responding**

1. Open Task Manager.
2. Locate the unresponsive application.
3. Check its CPU and memory usage.
4. Attempt normal application closure.
5. Terminate it if necessary.

**High CPU Consumption**

1. Identify processes consuming the most CPU.
2. Inspect their executable paths.
3. Check whether the activity is expected.
4. Review application logs and system events.
5. Investigate persistent CPU consumption.

**High Memory Consumption**

1. Sort processes by memory usage.
2. Identify applications consuming excessive RAM.
3. Inspect private memory and working-set usage.
4. Investigate possible memory leaks.
5. Restart the affected application if appropriate.

**Process Cannot Be Terminated**

Possible causes include:

* Insufficient privileges.
* Protected process restrictions.
* Security software interference.
* Critical operating system process protection.
* Process termination restrictions.

# 🗁 Summary

Windows process management combines graphical tools, command-line utilities, PowerShell, CIM, and performance counters.

Understanding process execution, resource consumption, priority, affinity, and process relationships is essential for troubleshooting Windows applications and maintaining system performance.
