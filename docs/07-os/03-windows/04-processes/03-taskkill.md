# Windows Taskkill

`taskkill` is a built-in Windows command-line utility used to terminate running processes.

It allows administrators to stop applications and processes by process ID (PID), executable image name, or filtering criteria.

Taskkill is useful for troubleshooting unresponsive applications, managing background processes, and automating process termination.

# 🗁 Taskkill Syntax

The general syntax is:

```cmd
taskkill [/S system] [/U username [/P password]] [/FI filter] [/PID processid | /IM imagename] [/T] [/F]
```

Important parameters:

| Parameter | Description |
|---|---|
| `/S` | Specifies a remote system |
| `/U` | Specifies the user context |
| `/P` | Specifies the password |
| `/FI` | Applies a filter to select processes |
| `/PID` | Specifies a process ID |
| `/IM` | Specifies an executable image name |
| `/T` | Terminates the specified process and its child processes |
| `/F` | Forcefully terminates processes |

# 🗁 List Running Processes

Use `tasklist` to display currently running processes.

```cmd
tasklist
```

Display detailed process information:

```cmd
tasklist /V
```

Display executable names and process IDs:

```cmd
tasklist /FO TABLE
```

Display processes in CSV format:

```cmd
tasklist /FO CSV
```

Filter processes by image name:

```cmd
tasklist /FI "IMAGENAME eq notepad.exe"
```

Filter processes by PID:

```cmd
tasklist /FI "PID eq 1234"
```

# 🗁 Terminate a Process by PID

Every running process has a process identifier.

Terminate a process using its PID:

```cmd
taskkill /PID 1234
```

Forcefully terminate a process:

```cmd
taskkill /F /PID 1234
```

Replace `1234` with the actual process ID.

# 🗁 Terminate a Process by Image Name

Use `/IM` to terminate a process by its executable filename.

Terminate Notepad:

```cmd
taskkill /IM notepad.exe
```

Forcefully terminate Notepad:

```cmd
taskkill /F /IM notepad.exe
```

Terminate multiple applications:

```cmd
taskkill /F /IM notepad.exe /IM calc.exe
```

This can terminate multiple instances of the specified executable.

# 🗁 Terminate a Process Tree

Some applications create child processes to perform additional tasks.

Use `/T` to terminate the specified process and its child processes.

```cmd
taskkill /T /PID 1234
```

Forcefully terminate the process tree:

```cmd
taskkill /F /T /PID 1234
```

Terminate an application and its child processes by image name:

```cmd
taskkill /F /T /IM application.exe
```

# 🗁 Filter Processes

The `/FI` parameter allows processes to be selected using specific conditions.

Common filter fields include:

| Filter | Description |
|---|---|
| `IMAGENAME` | Executable image name |
| `PID` | Process identifier |
| `STATUS` | Process status |
| `USERNAME` | Process owner |
| `SESSION` | Session number |
| `CPUTIME` | CPU time consumed |
| `MEMUSAGE` | Memory usage |

Filter by image name:

```cmd
taskkill /FI "IMAGENAME eq notepad.exe"
```

Filter by username:

```cmd
taskkill /FI "USERNAME eq DESKTOP\developer"
```

Filter by status:

```cmd
taskkill /FI "STATUS eq NOT RESPONDING"
```

Filter by memory usage:

```cmd
taskkill /FI "MEMUSAGE gt 100000"
```

The memory filter value is expressed in kilobytes.

Combine filtering with image name:

```cmd
taskkill /F /FI "IMAGENAME eq notepad.exe"
```

# 🗁 Terminate Unresponsive Applications

An application may stop responding because of an internal error, resource exhaustion, or a blocked operation.

List unresponsive processes:

```cmd
tasklist /FI "STATUS eq NOT RESPONDING"
```

Terminate unresponsive processes:

```cmd
taskkill /F /FI "STATUS eq NOT RESPONDING"
```

This command can terminate multiple applications. Save important work before using it.

# 🗁 Terminate Processes on Remote Computers

Taskkill supports remote process termination when the required permissions and remote management configuration are available.

Terminate a process on a remote computer:

```cmd
taskkill /S COMPUTER01 /U DOMAIN\Administrator /IM notepad.exe
```

Terminate a remote process by PID:

```cmd
taskkill /S COMPUTER01 /U DOMAIN\Administrator /PID 1234
```

Force termination on a remote computer:

```cmd
taskkill /S COMPUTER01 /U DOMAIN\Administrator /F /PID 1234
```

When `/P` is omitted, the command prompts for the password.

Remote process management depends on Windows security configuration, network connectivity, firewall rules, and administrative permissions.

# 🗁 Taskkill with PowerShell

PowerShell provides `Stop-Process` as an alternative to `taskkill`.

Terminate by process name:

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

Terminate multiple processes:

```powershell
Stop-Process -Name notepad, calc -Force
```

Find a process before terminating it:

```powershell
Get-Process -Name notepad
```

Terminate only when the process exists:

```powershell
$process = Get-Process -Name notepad -ErrorAction SilentlyContinue

if ($process) {
    Stop-Process -InputObject $process -Force
}
```

# 🗁 Taskkill in Batch Scripts

Taskkill can be used in batch files to automate process management.

Example: terminate Notepad if it is running.

```bat
@echo off

tasklist /FI "IMAGENAME eq notepad.exe" | find /I "notepad.exe" >nul

if not errorlevel 1 (
    taskkill /F /IM notepad.exe
    echo Notepad terminated.
) else (
    echo Notepad is not running.
)

pause
```

Example: terminate a process tree.

```bat
@echo off

set PROCESS_NAME=application.exe

taskkill /F /T /IM "%PROCESS_NAME%"

if errorlevel 1 (
    echo Process termination failed.
) else (
    echo Process termination command completed.
)
```

A successful command does not necessarily mean that every intended process was terminated; inspect the command output and verify the process state.

# 🗁 Taskkill Exit Codes

Taskkill returns an exit code that can be checked in scripts.

In Command Prompt:

```cmd
taskkill /F /IM notepad.exe

if errorlevel 1 (
    echo Taskkill reported an error.
) else (
    echo Taskkill completed successfully.
)
```

Common reasons for failure include:

* The specified process does not exist.
* The process ID is invalid.
* Access is denied.
* The process is protected.
* The remote computer is unavailable.
* The user lacks sufficient privileges.

# 🗁 Taskkill vs Stop-Process

| Feature | Taskkill | Stop-Process |
|---|---|---|
| Interface | Command Prompt | PowerShell |
| Identify by PID | Yes | Yes |
| Identify by name | Yes | Yes |
| Force termination | `/F` | `-Force` |
| Terminate child processes | `/T` | Requires additional process handling |
| Process filtering | `/FI` | PowerShell object filtering |
| Scripting | Batch | PowerShell |
| Remote termination | Supported through `/S` | Requires remote PowerShell or another remote management method |

# 🗁 Troubleshooting Taskkill

**Access Is Denied**

Possible causes:

* The current terminal is not elevated.
* The process belongs to another user.
* The process is protected by Windows.
* Security restrictions prevent termination.

Open Command Prompt or PowerShell as administrator and retry when authorized.

**Process Not Found**

Check whether the process is running:

```cmd
tasklist /FI "IMAGENAME eq application.exe"
```

Verify the executable name and PID.

**Process Still Running**

Check whether another process instance exists:

```cmd
tasklist /FI "IMAGENAME eq application.exe"
```

The application may have restarted automatically through a service, scheduled task, or another process.

**Remote Termination Fails**

Check:

* Remote computer availability.
* Network connectivity.
* Account permissions.
* Remote management configuration.
* Firewall and security policies.

# 🗁 Best Practices

* Identify the correct process before terminating it.
* Prefer normal termination before using `/F`.
* Use `/T` when the child processes must also be terminated.
* Avoid terminating critical Windows processes.
* Use elevated privileges only when required.
* Verify the result after termination.
* Use PowerShell for more advanced process filtering and automation.
* Avoid exposing passwords in command-line arguments.
* Document automated process termination in administrative scripts.

# 🗁 Summary

`taskkill` is a practical Windows command-line utility for terminating processes by PID, executable name, or filter criteria.

Its `/F`, `/T`, and `/FI` parameters provide useful control over process termination, while PowerShell's `Stop-Process` offers an object-oriented alternative for administration and automation.
