# PowerShell Processes and Services

PowerShell provides commands for managing running processes and Windows services. These capabilities are essential for system administration, application monitoring, troubleshooting, automation, and infrastructure management.

A **process** is an executing instance of a program. It has its own process ID (PID), memory allocation, execution context, and resource usage.

A **service** is a background application or component managed by the operating system's service-control infrastructure. Services can start automatically, manually, or on demand, depending on their configuration.

PowerShell uses commands such as `Get-Process`, `Start-Process`, `Stop-Process`, `Get-Service`, `Start-Service`, and `Stop-Service` to manage these resources.

# 🗁 Understanding Processes

A process represents a running program.

Examples include:

* `explorer.exe` — Windows File Explorer.
* `chrome.exe` — Google Chrome.
* `notepad.exe` — Notepad.
* `powershell.exe` — Windows PowerShell 5.1.
* `pwsh.exe` — PowerShell 7 and later.

Each process has a unique process identifier (PID) while it exists.

**Basic process information:**

```powershell
Get-Process
```

**Get a specific process:**

```powershell
Get-Process -Name notepad
```

**Get a process by PID:**

```powershell
Get-Process -Id 1234
```

Replace `1234` with the actual process ID.

**Get multiple processes:**

```powershell
Get-Process -Name chrome, notepad, explorer
```

**Display selected process properties:**

```powershell
Get-Process |
    Select-Object Name, Id, CPU, WorkingSet64, StartTime
```

Some properties, such as `StartTime`, may be unavailable for protected or inaccessible processes.

# 🗁 Listing and Filtering Processes

Use `Get-Process` with filtering and sorting commands.

**List all process names:**

```powershell
Get-Process |
    Select-Object -ExpandProperty Name
```

**Find processes by name:**

```powershell
Get-Process |
    Where-Object {
        $_.Name -like "chrome*"
    }
```

**Find processes using more than 500 MB of memory:**

```powershell
Get-Process |
    Where-Object {
        $_.WorkingSet64 -gt 500MB
    }
```

**Find processes consuming CPU time:**

```powershell
Get-Process |
    Where-Object {
        $_.CPU -gt 10
    }
```

The `CPU` property represents accumulated processor time in seconds, not instantaneous CPU utilization.

**Sort processes by memory usage:**

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

**Sort processes by accumulated CPU time:**

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

**Count running processes:**

```powershell
(Get-Process).Count
```

# 🗁 Process Properties

`Get-Process` returns process objects containing useful properties.

| Property | Description |
|---|---|
| `Name` | Process name |
| `Id` | Process identifier |
| `CPU` | Accumulated CPU time in seconds |
| `WorkingSet64` | Current physical memory working set in bytes |
| `VirtualMemorySize64` | Virtual memory size in bytes |
| `PagedMemorySize64` | Paged memory size in bytes |
| `Handles` | Number of handles used |
| `Threads` | Process thread collection |
| `StartTime` | Process start time, when accessible |
| `Path` | Executable path, when accessible |
| `Responding` | Whether a GUI process is responding, when applicable |
| `PriorityClass` | Process scheduling priority class |

**Inspect all properties:**

```powershell
Get-Process -Name notepad |
    Format-List *
```

**Get the executable path:**

```powershell
Get-Process -Name notepad |
    Select-Object Name, Id, Path
```

**Get thread information:**

```powershell
$process = Get-Process -Name notepad -ErrorAction SilentlyContinue |
    Select-Object -First 1

if ($process) {
    $process.Threads |
        Select-Object Id, ThreadState, PriorityLevel
}
```

# 🗁 Starting Processes

Use `Start-Process` to launch applications and executable files.

**Start Notepad:**

```powershell
Start-Process notepad.exe
```

**Start Calculator:**

```powershell
Start-Process calc.exe
```

**Start an application using its full path:**

```powershell
Start-Process `
    -FilePath "C:\Windows\System32\notepad.exe"
```

**Open a document with its associated application:**

```powershell
Start-Process `
    -FilePath "C:\Projects\notes.txt"
```

**Open a website in the default browser:**

```powershell
Start-Process `
    -FilePath "https://www.microsoft.com"
```

**Start a process with arguments:**

```powershell
Start-Process `
    -FilePath "notepad.exe" `
    -ArgumentList "C:\Projects\notes.txt"
```

**Start a process in a specific working directory:**

```powershell
Start-Process `
    -FilePath "application.exe" `
    -WorkingDirectory "C:\Projects\MyApplication"
```

**Start a process minimized:**

```powershell
Start-Process `
    -FilePath "notepad.exe" `
    -WindowStyle Minimized
```

# 🗁 Running Processes as Administrator

Use `-Verb RunAs` to request an elevated process.

```powershell
Start-Process `
    -FilePath "powershell.exe" `
    -Verb RunAs
```

**Start PowerShell 7 as administrator:**

```powershell
Start-Process `
    -FilePath "pwsh.exe" `
    -Verb RunAs
```

**Run a command in an elevated PowerShell session:**

```powershell
Start-Process `
    -FilePath "powershell.exe" `
    -Verb RunAs `
    -ArgumentList "-NoProfile -Command Get-Service"
```

The operating system may display a User Account Control (UAC) confirmation prompt.

# 🗁 Waiting for Process Completion

By default, `Start-Process` starts a process without waiting for it to finish.

Use `-Wait` when subsequent commands depend on its completion.

```powershell
Start-Process `
    -FilePath "notepad.exe" `
    -Wait
```

The PowerShell script continues after the process exits.

**Wait for a specific process:**

```powershell
Wait-Process -Name notepad
```

**Wait for a process by ID:**

```powershell
Wait-Process -Id 1234
```

**Wait with a timeout:**

```powershell
Wait-Process `
    -Name notepad `
    -Timeout 60 `
    -ErrorAction SilentlyContinue
```

A timeout stops waiting; it does not automatically terminate the process.

# 🗁 Capturing Process Output and Exit Codes

Use `Start-Process` with `-PassThru` to retrieve the process object.

```powershell
$process = Start-Process `
    -FilePath "cmd.exe" `
    -ArgumentList "/c echo Hello PowerShell" `
    -PassThru `
    -Wait

$process.Id
$process.ExitCode
```

**Capture standard output and error output:**

```powershell
$stdout = "C:\Temp\command-output.txt"
$stderr = "C:\Temp\command-errors.txt"

$process = Start-Process `
    -FilePath "cmd.exe" `
    -ArgumentList "/c dir C:\" `
    -RedirectStandardOutput $stdout `
    -RedirectStandardError $stderr `
    -PassThru `
    -Wait

Write-Output "Exit code: $($process.ExitCode)"

Get-Content $stdout
```

**Capture output using the call operator:**

```powershell
$output = & cmd.exe /c "dir C:\"

$exitCode = $LASTEXITCODE

Write-Output $output
Write-Output "Exit code: $exitCode"
```

The call operator (`&`) executes a command and allows PowerShell to capture its output.

`$LASTEXITCODE` contains the exit code from the most recently executed native program.

# 🗁 Stopping Processes

Use `Stop-Process` to terminate a process.

**Stop Notepad:**

```powershell
Stop-Process -Name notepad
```

**Stop a process by PID:**

```powershell
Stop-Process -Id 1234
```

**Stop multiple processes:**

```powershell
Stop-Process -Name notepad, calc
```

**Stop a process using a process object:**

```powershell
$process = Get-Process -Name notepad -ErrorAction SilentlyContinue

if ($process) {
    $process | Stop-Process
}
```

**Forcefully terminate a process:**

```powershell
Stop-Process `
    -Name notepad `
    -Force
```

`-Force` requests termination without the normal confirmation behavior. It does not bypass security permissions.

**Stop processes matching a condition:**

```powershell
Get-Process |
    Where-Object {
        $_.WorkingSet64 -gt 1GB
    } |
    Stop-Process -WhatIf
```

Review the proposed actions before removing `-WhatIf`.

# 🗁 Restarting Processes

PowerShell does not provide a dedicated `Restart-Process` cmdlet.

A process can be stopped and started again.

```powershell
Stop-Process -Name notepad -ErrorAction SilentlyContinue

Start-Process notepad.exe
```

**Restart a specific application:**

```powershell
$processName = "notepad"

$processes = Get-Process -Name $processName -ErrorAction SilentlyContinue

if ($processes) {
    $processes | Stop-Process
}

Start-Process "$processName.exe"
```

This approach starts a new process instance. It does not restore unsaved application state or reopen previously loaded documents automatically.

# 🗁 Process Priority

Windows uses process priority classes to influence CPU scheduling.

Common priority classes include:

| Priority | Description |
|---|---|
| `Idle` | Lowest priority |
| `BelowNormal` | Below normal priority |
| `Normal` | Default priority |
| `AboveNormal` | Above normal priority |
| `High` | High priority |
| `RealTime` | Highest priority |

**Get process priority:**

```powershell
Get-Process -Name notepad |
    Select-Object Name, Id, PriorityClass
```

**Set process priority:**

```powershell
$process = Get-Process -Name notepad |
    Select-Object -First 1

$process.PriorityClass = "BelowNormal"
```

**Set a process to AboveNormal:**

```powershell
$process = Get-Process -Name notepad |
    Select-Object -First 1

$process.PriorityClass = "AboveNormal"
```

Use priority adjustments carefully. High and RealTime priorities can affect system responsiveness.

# 🗁 Process Affinity

Processor affinity controls which logical processors a process is allowed to use.

**Get process affinity:**

```powershell
$process = Get-Process -Name notepad |
    Select-Object -First 1

$process.ProcessorAffinity
```

**Set process affinity:**

```powershell
$process = Get-Process -Name notepad |
    Select-Object -First 1

$process.ProcessorAffinity = 3
```

The integer is a bitmask representing permitted logical processors. A value of `3` represents the first two logical processors.

Processor affinity is an advanced configuration. Validate the processor count and bitmask before applying changes.

# 🗁 Monitoring Running Processes

Use `Get-Process` repeatedly to monitor process information.

**Monitor a process continuously:**

```powershell
while ($true) {
    Clear-Host

    Get-Process -Name chrome -ErrorAction SilentlyContinue |
        Select-Object Name, Id, CPU, WorkingSet64

    Start-Sleep -Seconds 5
}
```

Press `Ctrl+C` to stop the loop.

**Monitor a specific process:**

```powershell
$processName = "notepad"

while ($true) {
    $process = Get-Process -Name $processName -ErrorAction SilentlyContinue

    if ($process) {
        Write-Output "$(Get-Date): Process is running."
    }
    else {
        Write-Output "$(Get-Date): Process is not running."
    }

    Start-Sleep -Seconds 10
}
```

**Monitor process memory:**

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

# 🗁 Understanding Windows Services

A Windows service is a background component that can start automatically, manually, or under other service-control conditions.

Examples include:

* Windows Update (`wuauserv`).
* Print Spooler (`Spooler`).
* Windows Defender Antivirus Service (`WinDefend`).
* Background Intelligent Transfer Service (`BITS`).
* Windows Time (`W32Time`).

Services can run without an interactive user session.

PowerShell provides service-management commands through the `Microsoft.PowerShell.Management` module.

# 🗁 Listing Services

Use `Get-Service` to retrieve installed services.

```powershell
Get-Service
```

**Find a specific service:**

```powershell
Get-Service -Name Spooler
```

**Find multiple services:**

```powershell
Get-Service -Name Spooler, BITS, W32Time
```

**List running services:**

```powershell
Get-Service |
    Where-Object {
        $_.Status -eq "Running"
    }
```

**List stopped services:**

```powershell
Get-Service |
    Where-Object {
        $_.Status -eq "Stopped"
    }
```

**List services by display name:**

```powershell
Get-Service -DisplayName "*Windows*"
```

**List services with selected properties:**

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status, StartType
```

The `StartType` property is available on supported PowerShell versions. Windows PowerShell 5.1 and PowerShell 7 generally expose it through the service object.

# 🗁 Service Properties

A service object contains useful information about its state and configuration.

| Property | Description |
|---|---|
| `Name` | Internal service name |
| `DisplayName` | Friendly service name |
| `Status` | Current service state |
| `StartType` | Configured startup type |
| `ServiceType` | Type of service |
| `CanStop` | Indicates whether the service can be stopped |
| `CanPauseAndContinue` | Indicates whether it supports pause and continue |
| `DependentServices` | Services that depend on this service |
| `ServicesDependedOn` | Services this service depends on |

**Inspect service details:**

```powershell
Get-Service -Name Spooler |
    Format-List *
```

**Get service dependencies:**

```powershell
$service = Get-Service -Name Spooler

$service.ServicesDependedOn
```

**Get dependent services:**

```powershell
$service = Get-Service -Name Spooler

$service.DependentServices
```

# 🗁 Starting Services

Use `Start-Service` to start a stopped service.

```powershell
Start-Service -Name Spooler
```

**Start multiple services:**

```powershell
Start-Service -Name Spooler, BITS
```

**Start a service conditionally:**

```powershell
$service = Get-Service -Name Spooler

if ($service.Status -ne "Running") {
    Start-Service -Name Spooler
}
```

**Start a service and verify its state:**

```powershell
Start-Service -Name Spooler

Get-Service -Name Spooler
```

Starting or controlling certain services requires an elevated PowerShell session.

# 🗁 Stopping Services

Use `Stop-Service` to stop a running service.

```powershell
Stop-Service -Name Spooler
```

**Stop multiple services:**

```powershell
Stop-Service -Name Spooler, BITS
```

**Stop a service conditionally:**

```powershell
$service = Get-Service -Name Spooler

if ($service.Status -eq "Running") {
    Stop-Service -Name Spooler
}
```

**Force-stop a service and dependent services:**

```powershell
Stop-Service `
    -Name Spooler `
    -Force
```

Stopping a service may affect applications or other services that depend on it. Check dependencies before stopping production services.

# 🗁 Restarting Services

Use `Restart-Service` to restart a service.

```powershell
Restart-Service -Name Spooler
```

**Restart multiple services:**

```powershell
Restart-Service -Name Spooler, BITS
```

**Restart a service conditionally:**

```powershell
$service = Get-Service -Name Spooler

if ($service.Status -eq "Running") {
    Restart-Service -Name Spooler
}
else {
    Start-Service -Name Spooler
}
```

**Restart and verify:**

```powershell
Restart-Service -Name Spooler

Get-Service -Name Spooler
```

# 🗁 Pausing and Resuming Services

Some services support pause and continue operations.

**Pause a service:**

```powershell
Suspend-Service -Name Spooler
```

**Resume a service:**

```powershell
Resume-Service -Name Spooler
```

**Check whether a service supports pausing:**

```powershell
Get-Service -Name Spooler |
    Select-Object Name, CanPauseAndContinue
```

Not all services support pause and resume operations.

# 🗁 Service Startup Types

A service startup type controls how and when Windows starts a service.

| Startup type | Description |
|---|---|
| `Automatic` | Starts automatically during system startup |
| `AutomaticDelayedStart` | Starts automatically after other automatic services |
| `Manual` | Can be started when requested |
| `Disabled` | Cannot be started until reconfigured |

**Get startup type:**

```powershell
Get-Service -Name Spooler |
    Select-Object Name, StartType
```

**Set startup type to Automatic:**

```powershell
Set-Service `
    -Name Spooler `
    -StartupType Automatic
```

**Set startup type to Manual:**

```powershell
Set-Service `
    -Name Spooler `
    -StartupType Manual
```

**Disable a service:**

```powershell
Set-Service `
    -Name Spooler `
    -StartupType Disabled
```

**Set delayed automatic startup:**

```powershell
Set-Service `
    -Name Spooler `
    -StartupType Automatic
```

`Set-Service` does not expose a separate `AutomaticDelayedStart` value consistently across supported PowerShell versions. Use `sc.exe` when delayed automatic startup must be configured explicitly:

```powershell
sc.exe config Spooler start= delayed-auto
```

The space after `start=` is required by `sc.exe`.

# 🗁 Configuring Services with Set-Service

Use `Set-Service` to modify service properties.

**Change the display name:**

```powershell
Set-Service `
    -Name Spooler `
    -DisplayName "Windows Print Spooler"
```

**Change the service description:**

```powershell
Set-Service `
    -Name Spooler `
    -Description "Manages print jobs and printer communication."
```

**Change startup type and service status:**

```powershell
Set-Service `
    -Name Spooler `
    -StartupType Automatic `
    -Status Running
```

Changing service configuration may require administrator privileges.

# 🗁 Querying Services with CIM

`Get-Service` is convenient for basic service management. CIM provides additional service configuration and process information.

Use `Get-CimInstance` with the `Win32_Service` class.

**List services:**

```powershell
Get-CimInstance -ClassName Win32_Service
```

**Display service properties:**

```powershell
Get-CimInstance -ClassName Win32_Service |
    Select-Object Name, DisplayName, State, StartMode, StartName
```

**Find a specific service:**

```powershell
Get-CimInstance `
    -ClassName Win32_Service `
    -Filter "Name = 'Spooler'"
```

**Find automatic services:**

```powershell
Get-CimInstance -ClassName Win32_Service |
    Where-Object {
        $_.StartMode -eq "Auto"
    }
```

**Find disabled services:**

```powershell
Get-CimInstance -ClassName Win32_Service |
    Where-Object {
        $_.StartMode -eq "Disabled"
    }
```

**Find services running under a specific account:**

```powershell
Get-CimInstance -ClassName Win32_Service |
    Where-Object {
        $_.StartName -eq "LocalSystem"
    } |
    Select-Object Name, DisplayName, State, StartName
```

# 🗁 Understanding Service States

Windows services can have different states.

| State | Meaning |
|---|---|
| `Stopped` | Service is not running |
| `Start Pending` | Service is starting |
| `Stop Pending` | Service is stopping |
| `Running` | Service is running |
| `Continue Pending` | Service is resuming |
| `Pause Pending` | Service is pausing |
| `Paused` | Service is paused |

**Check a service state:**

```powershell
$service = Get-Service -Name Spooler

$service.Status
```

**Wait until a service reaches Running:**

```powershell
$service = Get-Service -Name Spooler

$service.WaitForStatus(
    [System.ServiceProcess.ServiceControllerStatus]::Running,
    [TimeSpan]::FromSeconds(30)
)
```

**Wait until a service stops:**

```powershell
$service = Get-Service -Name Spooler

$service.WaitForStatus(
    [System.ServiceProcess.ServiceControllerStatus]::Stopped,
    [TimeSpan]::FromSeconds(30)
)
```

A timeout exception occurs if the requested state is not reached within the specified interval.

# 🗁 Service Dependencies

Services may depend on other services.

A service cannot always start or stop independently of its dependencies.

**Find services required by another service:**

```powershell
Get-Service -Name Spooler |
    Select-Object -ExpandProperty ServicesDependedOn
```

**Find services that depend on another service:**

```powershell
Get-Service -Name Spooler |
    Select-Object -ExpandProperty DependentServices
```

**Display dependency information:**

```powershell
$service = Get-Service -Name Spooler

Write-Output "Service: $($service.DisplayName)"

Write-Output "Dependencies:"

$service.ServicesDependedOn |
    Select-Object Name, Status

Write-Output "Dependent services:"

$service.DependentServices |
    Select-Object Name, Status
```

**Stop a service with dependent services:**

```powershell
Stop-Service -Name Spooler -Force
```

Use `-Force` only when the impact on dependent services is understood.

# 🗁 Service Process Identification

The `Win32_Service` class exposes the process ID associated with a service.

**Get a service process ID:**

```powershell
$service = Get-CimInstance `
    -ClassName Win32_Service `
    -Filter "Name = 'Spooler'"

$service.ProcessId
```

**Get the process associated with a service:**

```powershell
$service = Get-CimInstance `
    -ClassName Win32_Service `
    -Filter "Name = 'Spooler'"

Get-Process -Id $service.ProcessId
```

A service may share a process with other services. Terminating that process can affect every service hosted inside it.

# 🗁 Managing Services with sc.exe

Windows includes the Service Control utility `sc.exe`.

It can inspect and configure services at a lower level.

**Query a service:**

```powershell
sc.exe query Spooler
```

**Display service configuration:**

```powershell
sc.exe qc Spooler
```

**Start a service:**

```powershell
sc.exe start Spooler
```

**Stop a service:**

```powershell
sc.exe stop Spooler
```

**Configure automatic startup:**

```powershell
sc.exe config Spooler start= auto
```

**Configure manual startup:**

```powershell
sc.exe config Spooler start= demand
```

**Disable a service:**

```powershell
sc.exe config Spooler start= disabled
```

**Query all services:**

```powershell
sc.exe query state= all
```

The space after `state=` is required by `sc.exe`.

Use `sc.exe` rather than `sc` in scripts when you need the Windows Service Control executable. In PowerShell, `sc` may resolve to an alias for `Set-Content`.

# 🗁 Remote Process Management

PowerShell can manage processes on remote computers through PowerShell Remoting or CIM.

**Get processes from a remote computer:**

```powershell
Invoke-Command `
    -ComputerName "SERVER01" `
    -ScriptBlock {
        Get-Process
    }
```

**Get a specific remote process:**

```powershell
Invoke-Command `
    -ComputerName "SERVER01" `
    -ScriptBlock {
        Get-Process -Name notepad
    }
```

**Stop a remote process:**

```powershell
Invoke-Command `
    -ComputerName "SERVER01" `
    -ScriptBlock {
        Stop-Process -Name notepad
    }
```

Remote PowerShell management requires appropriate permissions and a configured remoting environment.

# 🗁 Remote Service Management

Use `Invoke-Command` to manage services on remote computers.

**Get remote services:**

```powershell
Invoke-Command `
    -ComputerName "SERVER01" `
    -ScriptBlock {
        Get-Service
    }
```

**Start a remote service:**

```powershell
Invoke-Command `
    -ComputerName "SERVER01" `
    -ScriptBlock {
        Start-Service -Name Spooler
    }
```

**Stop a remote service:**

```powershell
Invoke-Command `
    -ComputerName "SERVER01" `
    -ScriptBlock {
        Stop-Service -Name Spooler
    }
```

**Restart a remote service:**

```powershell
Invoke-Command `
    -ComputerName "SERVER01" `
    -ScriptBlock {
        Restart-Service -Name Spooler
    }
```

# 🗁 Managing Multiple Computers

Use arrays and loops to manage processes or services across multiple computers.

**Define computer names:**

```powershell
$computers = @(
    "SERVER01"
    "SERVER02"
    "SERVER03"
)
```

**Check a service on multiple computers:**

```powershell
foreach ($computer in $computers) {
    Invoke-Command `
        -ComputerName $computer `
        -ScriptBlock {
            Get-Service -Name Spooler |
                Select-Object Name, Status
        }
}
```

**Create a service status report:**

```powershell
$computers = @(
    "SERVER01"
    "SERVER02"
    "SERVER03"
)

$report = foreach ($computer in $computers) {
    try {
        Invoke-Command `
            -ComputerName $computer `
            -ScriptBlock {
                Get-Service -Name Spooler |
                    Select-Object Name, Status
            } `
            -ErrorAction Stop |
            ForEach-Object {
                [PSCustomObject]@{
                    ComputerName = $computer
                    ServiceName = $_.Name
                    Status = $_.Status
                    Result = "Success"
                }
            }
    }
    catch {
        [PSCustomObject]@{
            ComputerName = $computer
            ServiceName = "Spooler"
            Status = "Unknown"
            Result = $_.Exception.Message
        }
    }
}

$report | Format-Table -AutoSize
```

**Export the report:**

```powershell
$report |
    Export-Csv `
        -Path ".\service-status-report.csv" `
        -NoTypeInformation
```

# 🗁 Managing Services with CIM

CIM can be used to inspect and invoke methods on remote Windows services.

**Get remote service information:**

```powershell
Get-CimInstance `
    -ClassName Win32_Service `
    -ComputerName "SERVER01" |
    Select-Object Name, State, StartMode
```

**Start a remote service through CIM:**

```powershell
$service = Get-CimInstance `
    -ClassName Win32_Service `
    -ComputerName "SERVER01" `
    -Filter "Name = 'Spooler'"

Invoke-CimMethod `
    -InputObject $service `
    -MethodName StartService
```

**Stop a remote service through CIM:**

```powershell
$service = Get-CimInstance `
    -ClassName Win32_Service `
    -ComputerName "SERVER01" `
    -Filter "Name = 'Spooler'"

Invoke-CimMethod `
    -InputObject $service `
    -MethodName StopService
```

CIM method calls return result codes. Check those codes to determine whether the operation succeeded.

# 🗁 Managing Processes with CIM

Use `Win32_Process` to retrieve detailed process information.

**List processes:**

```powershell
Get-CimInstance -ClassName Win32_Process
```

**Get process details:**

```powershell
Get-CimInstance `
    -ClassName Win32_Process `
    -Filter "Name = 'notepad.exe'" |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
```

**Find a process by PID:**

```powershell
Get-CimInstance `
    -ClassName Win32_Process `
    -Filter "ProcessId = 1234"
```

**Find child processes:**

```powershell
$parentId = 1234

Get-CimInstance -ClassName Win32_Process |
    Where-Object {
        $_.ParentProcessId -eq $parentId
    } |
    Select-Object ProcessId, ParentProcessId, Name
```

**Start a process through CIM:**

```powershell
Invoke-CimMethod `
    -ClassName Win32_Process `
    -MethodName Create `
    -Arguments @{
        CommandLine = "notepad.exe"
    }
```

**Terminate a process through CIM:**

```powershell
$process = Get-CimInstance `
    -ClassName Win32_Process `
    -Filter "Name = 'notepad.exe'"

Invoke-CimMethod `
    -InputObject $process `
    -MethodName Terminate
```

Use `Stop-Process` for ordinary local process termination. CIM is particularly useful when additional process metadata or remote management is required.

# 🗁 Process and Service Event Logs

Windows records many process-related and service-related events.

Use `Get-WinEvent` to inspect event logs.

**List available event logs:**

```powershell
Get-WinEvent -ListLog *
```

**Read recent System log entries:**

```powershell
Get-WinEvent `
    -LogName System `
    -MaxEvents 20
```

**Find Service Control Manager events:**

```powershell
Get-WinEvent `
    -FilterHashtable @{
        LogName = "System"
        ProviderName = "Service Control Manager"
    } `
    -MaxEvents 20
```

**Find recent service-related errors:**

```powershell
Get-WinEvent `
    -FilterHashtable @{
        LogName = "System"
        ProviderName = "Service Control Manager"
        Level = 2
    } `
    -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message
```

Event IDs and available event details vary depending on the service and Windows version.

# 🗁 Error Handling for Processes

Process operations may fail because a process does not exist, permissions are insufficient, or the process exits before the command completes.

**Handle a missing process:**

```powershell
try {
    $process = Get-Process `
        -Name notepad `
        -ErrorAction Stop

    Write-Output "Process found."
}
catch {
    Write-Error "Process not found: $($_.Exception.Message)"
}
```

**Handle process termination:**

```powershell
try {
    Stop-Process `
        -Name notepad `
        -ErrorAction Stop

    Write-Output "Process stopped."
}
catch {
    Write-Error "Unable to stop process: $($_.Exception.Message)"
}
```

**Check process existence before stopping:**

```powershell
$process = Get-Process `
    -Name notepad `
    -ErrorAction SilentlyContinue

if ($process) {
    $process | Stop-Process
}
else {
    Write-Output "Notepad is not running."
}
```

# 🗁 Error Handling for Services

Service operations may fail because the service is missing, dependencies are unavailable, or permissions are insufficient.

**Handle service startup errors:**

```powershell
try {
    Start-Service `
        -Name Spooler `
        -ErrorAction Stop

    Write-Output "Service started successfully."
}
catch {
    Write-Error "Unable to start service: $($_.Exception.Message)"
}
```

**Handle service stop errors:**

```powershell
try {
    Stop-Service `
        -Name Spooler `
        -ErrorAction Stop

    Write-Output "Service stopped successfully."
}
catch {
    Write-Error "Unable to stop service: $($_.Exception.Message)"
}
```

**Check service existence:**

```powershell
$service = Get-Service `
    -Name Spooler `
    -ErrorAction SilentlyContinue

if ($service) {
    Write-Output "Service exists."
}
else {
    Write-Output "Service not found."
}
```

# 🗁 Practical Example: Process Monitoring Script

Monitor whether an application is running and start it when it is missing.

```powershell
$processName = "notepad"
$applicationPath = "C:\Windows\System32\notepad.exe"

$process = Get-Process `
    -Name $processName `
    -ErrorAction SilentlyContinue

if ($process) {
    Write-Output "$processName is running."
}
else {
    Write-Output "$processName is not running."

    if (Test-Path -LiteralPath $applicationPath) {
        Start-Process -FilePath $applicationPath

        Write-Output "Application started."
    }
    else {
        Write-Error "Application executable not found."
    }
}
```

# 🗁 Practical Example: Service Health Check

Check whether a required service is running and start it when necessary.

```powershell
$serviceName = "Spooler"

try {
    $service = Get-Service `
        -Name $serviceName `
        -ErrorAction Stop

    if ($service.Status -ne "Running") {
        Start-Service `
            -Name $serviceName `
            -ErrorAction Stop
    }

    $service = Get-Service -Name $serviceName

    [PSCustomObject]@{
        ServiceName = $service.Name
        DisplayName = $service.DisplayName
        Status = $service.Status
        CheckedAt = Get-Date
    }
}
catch {
    Write-Error "Service health check failed: $($_.Exception.Message)"
}
```

# 🗁 Practical Example: Application Deployment

Stop an application process, copy updated files, and start the application again.

```powershell
$processName = "MyApplication"
$sourcePath = "C:\Deployment\MyApplication"
$destinationPath = "C:\Applications\MyApplication"
$executable = Join-Path $destinationPath "MyApplication.exe"

try {
    if (-not (Test-Path -LiteralPath $sourcePath -PathType Container)) {
        throw "Deployment source directory does not exist."
    }

    if (-not (Test-Path -LiteralPath $destinationPath -PathType Container)) {
        New-Item `
            -Path $destinationPath `
            -ItemType Directory `
            -Force |
            Out-Null
    }

    $processes = Get-Process `
        -Name $processName `
        -ErrorAction SilentlyContinue

    if ($processes) {
        $processes | Stop-Process -ErrorAction Stop
    }

    Copy-Item `
        -Path (Join-Path $sourcePath "*") `
        -Destination $destinationPath `
        -Recurse `
        -Force `
        -ErrorAction Stop

    if (Test-Path -LiteralPath $executable -PathType Leaf) {
        Start-Process -FilePath $executable

        Write-Output "Deployment completed."
    }
    else {
        throw "Application executable not found after deployment."
    }
}
catch {
    Write-Error "Deployment failed: $($_.Exception.Message)"
}
```

This is a simplified deployment workflow. Production deployments should include backups, version checks, rollback procedures, application-specific shutdown handling, and deployment logs.

# 🗁 Practical Example: Service Inventory Report

Generate a report of installed Windows services.

```powershell
$services = Get-CimInstance -ClassName Win32_Service |
    Select-Object `
        Name,
        DisplayName,
        State,
        StartMode,
        StartName,
        ProcessId,
        PathName

$services |
    Sort-Object Name |
    Format-Table -AutoSize
```

**Export the inventory:**

```powershell
$services |
    Export-Csv `
        -Path ".\service-inventory.csv" `
        -NoTypeInformation
```

**Find disabled services:**

```powershell
$services |
    Where-Object {
        $_.StartMode -eq "Disabled"
    } |
    Select-Object Name, DisplayName, State
```

# 🗁 Practical Example: Process Resource Report

Create a report of processes and their resource consumption.

```powershell
$processReport = Get-Process |
    Select-Object `
        Name,
        Id,
        CPU,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }},
        @{Name = "VirtualMemoryMB"; Expression = {
            [math]::Round($_.VirtualMemorySize64 / 1MB, 2)
        }}

$processReport |
    Sort-Object MemoryMB -Descending |
    Format-Table -AutoSize
```

**Export the report:**

```powershell
$processReport |
    Export-Csv `
        -Path ".\process-resource-report.csv" `
        -NoTypeInformation
```

# 🗁 Process and Service Command Reference

| Command | Purpose |
|---|---|
| `Get-Process` | Retrieves running processes |
| `Start-Process` | Starts an application |
| `Stop-Process` | Terminates a process |
| `Wait-Process` | Waits for a process to exit |
| `Debug-Process` | Attaches a debugger to a process |
| `Get-Service` | Retrieves Windows services |
| `Start-Service` | Starts a service |
| `Stop-Service` | Stops a service |
| `Restart-Service` | Restarts a service |
| `Suspend-Service` | Pauses a supported service |
| `Resume-Service` | Resumes a paused service |
| `Set-Service` | Changes service properties |
| `Get-CimInstance` | Retrieves CIM instances |
| `Invoke-CimMethod` | Invokes CIM methods |
| `Invoke-Command` | Executes commands remotely |
| `Get-WinEvent` | Reads Windows event logs |

# 🗁 Common Aliases

| Alias | Command |
|---|---|
| `gps` | `Get-Process` |
| `ps` | `Get-Process` |
| `spps` | `Stop-Process` |
| `gsv` | `Get-Service` |
| `sasv` | `Start-Service` |
| `spsv` | `Stop-Service` |
| `rsv` | `Restart-Service` |

**View command aliases:**

```powershell
Get-Alias gps, ps, spps, gsv, sasv, spsv, rsv
```

For readable scripts, prefer full command names over aliases.

# 🗁 Best Practices

* Use process names or process IDs carefully when identifying applications.
* Verify the target process before terminating it.
* Prefer graceful application shutdown when supported.
* Use `-WhatIf` to preview potentially disruptive operations.
* Avoid terminating critical Windows processes.
* Do not assume that a process's accumulated CPU time represents current CPU utilization.
* Use `WorkingSet64` to inspect physical memory usage.
* Use `Start-Process -PassThru` when process metadata is required.
* Use `-Wait` when subsequent operations depend on process completion.
* Check exit codes when executing external programs.
* Use `Get-Service` to inspect service state before changing it.
* Review service dependencies before stopping or disabling services.
* Avoid disabling Windows services without understanding their purpose.
* Use `Set-Service` for supported service configuration changes.
* Use CIM when additional service or process metadata is needed.
* Use PowerShell Remoting or CIM for remote administration.
* Apply least-privilege access when managing processes and services.
* Use `try`, `catch`, and `-ErrorAction Stop` for reliable error handling.
* Log administrative actions in automation scripts.
* Validate remote computer connectivity and permissions before running remote operations.
* Test management scripts in a non-production environment before deploying them.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell Files and Directories](./06-files-and-directories.md)
* [PowerShell Networking](./08-networking.md)
* [PowerShell Registry](./09-registry.md)
* [PowerShell System Administration](./10-system-administration.md)
