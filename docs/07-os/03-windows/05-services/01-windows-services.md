# Windows Services

Windows services are background processes that provide operating system functionality and application-related capabilities without requiring continuous user interaction.

Services can start automatically during system startup, run when requested, or execute under specific service accounts.

They are essential for networking, security, printing, updates, device management, and many other Windows features.

# 🗁 What Is a Windows Service?

A Windows service is an application component managed by the Service Control Manager (SCM).

Unlike ordinary desktop applications, services are designed to operate independently of interactive user sessions.

Examples include:

* Windows Update.
* Windows Defender Antivirus.
* Print Spooler.
* Windows Time.
* DHCP Client.
* DNS Client.
* Windows Event Log.
* Remote Procedure Call (RPC).

# 🗁 Windows Service Architecture

Windows uses the Service Control Manager to manage services.

The main components include:

* Service Control Manager (SCM).
* Service processes.
* Service configuration database.
* Service accounts.
* Service dependencies.
* Service control interfaces.

The Service Control Manager is implemented by `services.exe`.

It is responsible for:

* Starting services.
* Stopping services.
* Managing service states.
* Maintaining service configuration.
* Handling service dependencies.
* Processing service control requests.

# 🗁 Service vs Process

A service and a process are related but different concepts.

| Service | Process |
|---|---|
| Provides a managed background capability | Represents a running program instance |
| Managed by the Service Control Manager | Managed by the Windows process subsystem |
| Has a service name | Has a process ID |
| Has a service state | Has a process execution state |
| Can run inside a shared or dedicated process | Can host one or more execution threads |

A service usually runs inside a process, but multiple services can share a single service-host process.

# 🗁 Windows Service States

Windows services can have several states.

| State | Description |
|---|---|
| Stopped | Service is not running |
| Start Pending | Service is starting |
| Running | Service is active |
| Stop Pending | Service is stopping |
| Continue Pending | Service is resuming |
| Pause Pending | Service is preparing to pause |
| Paused | Service is temporarily suspended |

A service may transition between states depending on its implementation and configuration.

# 🗁 Service Startup Types

Windows supports several service startup configurations.

| Startup Type | Description |
|---|---|
| Automatic | Starts during system startup |
| Automatic (Delayed Start) | Starts automatically after other startup activities |
| Manual | Starts when requested |
| Disabled | Cannot be started until reconfigured |

Some services also support trigger-based starting, where Windows starts a service in response to a specific system event.

# 🗁 Open Services Management Console

The Services management console provides a graphical interface for managing Windows services.

Open it using:

```powershell
services.msc
```

Or:

```cmd
sc.exe
```

The Services console allows administrators to:

* Start services.
* Stop services.
* Restart services.
* Pause supported services.
* Resume paused services.
* Configure startup types.
* Inspect service properties.
* Configure service recovery options.
* Review dependencies.

# 🗁 List Windows Services

PowerShell provides the `Get-Service` cmdlet for service inspection.

List all services:

```powershell
Get-Service
```

Display running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running"
```

Display stopped services:

```powershell
Get-Service |
    Where-Object Status -eq "Stopped"
```

Find a service by name:

```powershell
Get-Service -Name "wuauserv"
```

Find services by display name:

```powershell
Get-Service |
    Where-Object DisplayName -Like "*Windows Update*"
```

Display selected service properties:

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status
```

# 🗁 Common Windows Services

| Service Name | Display Name | Purpose |
|---|---|---|
| `wuauserv` | Windows Update | Windows update management |
| `BITS` | Background Intelligent Transfer Service | Background file transfers |
| `Spooler` | Print Spooler | Printing management |
| `Dnscache` | DNS Client | DNS resolution and caching |
| `Dhcp` | DHCP Client | Automatic network configuration |
| `EventLog` | Windows Event Log | Event collection and logging |
| `WinDefend` | Microsoft Defender Antivirus Service | Antivirus protection |
| `W32Time` | Windows Time | Date and time synchronization |
| `LanmanServer` | Server | File and printer sharing |
| `LanmanWorkstation` | Workstation | Network client connections |
| `Themes` | Themes | Windows visual theme management |
| `Schedule` | Task Scheduler | Scheduled task execution |

Actual service availability and configuration depend on Windows edition and system configuration.

# 🗁 Service Dependencies

Some Windows services depend on other services or system components.

A service may require another service to be running before it can start.

For example, network-related services may depend on RPC or other networking components.

Inspect dependencies:

```powershell
Get-Service -Name "Spooler" -RequiredServices
```

Inspect dependent services:

```powershell
Get-Service -Name "Spooler" -DependentServices
```

Display service dependencies using `sc.exe`:

```cmd
sc.exe qc Spooler
```

Dependency information is important when troubleshooting service startup and shutdown failures.

# 🗁 Service Accounts

Windows services execute under security identities called service accounts.

Common service identities include:

| Account | Description |
|---|---|
| LocalSystem | Highly privileged local system identity |
| LocalService | Local account with limited privileges |
| NetworkService | Limited local privileges with computer credentials for network authentication |
| Custom User Account | Dedicated account configured for a service |

Service accounts determine the resources and permissions available to services.

# 🗁 Service Host Processes

Windows uses service-host processes to execute services.

A common service-host executable is:

```text
C:\Windows\System32\svchost.exe
```

`svchost.exe` can host one or more services within a process.

Inspect service-host processes:

```powershell
Get-Process -Name svchost
```

Display services and their associated process IDs:

```cmd
tasklist /SVC
```

Display services hosted by a specific process ID:

```cmd
tasklist /SVC /FI "PID eq 1234"
```

Modern Windows versions may separate services into individual service-host processes depending on system configuration.

# 🗁 Service Configuration

A service configuration contains information about how Windows manages the service.

Important configuration properties include:

* Service name.
* Display name.
* Executable path.
* Startup type.
* Service account.
* Dependencies.
* Recovery actions.
* Description.

Inspect service configuration:

```cmd
sc.exe qc Spooler
```

Query the current service state:

```cmd
sc.exe query Spooler
```

Display detailed service information:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'"`
    | Format-List *
```

# 🗁 Service Security

Windows services operate with specific security permissions and identities.

Service security determines who can:

* Query service configuration.
* Start or stop a service.
* Change service configuration.
* Delete a service.
* Modify service permissions.

Inspect service security information:

```cmd
sc.exe sdshow Spooler
```

The output is a security descriptor expressed using SDDL.

Service permissions should follow the principle of least privilege.

# 🗁 Service Monitoring

Service monitoring helps identify failures and unexpected service state changes.

Check whether a service is running:

```powershell
$service = Get-Service -Name "Spooler"

if ($service.Status -eq "Running") {
    Write-Output "Print Spooler is running."
} else {
    Write-Output "Print Spooler is not running."
}
```

Monitor service state:

```powershell
while ($true) {
    Get-Service -Name "Spooler" |
        Select-Object Name, Status

    Start-Sleep -Seconds 5
}
```

Stop monitoring with `Ctrl + C`.

# 🗁 Service Management Best Practices

* Understand service dependencies before changing configuration.
* Use dedicated service accounts when appropriate.
* Avoid running unnecessary services.
* Keep essential security services enabled.
* Monitor service failures.
* Configure recovery actions for critical services.
* Use least-privilege permissions.
* Review service executable paths.
* Investigate unfamiliar services.
* Document service configuration changes.

# 🗁 Troubleshooting Windows Services

**Service Fails to Start**

Possible causes:

* Missing dependencies.
* Incorrect service account credentials.
* Missing executable files.
* Insufficient permissions.
* Invalid startup configuration.
* Application errors.

Inspect the service:

```cmd
sc.exe queryex Spooler
```

Inspect its configuration:

```cmd
sc.exe qc Spooler
```

**Service Is Stuck in a Pending State**

Check the associated process:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, State, ProcessId
```

Investigate service dependencies and related event logs.

**Service Stops Unexpectedly**

Review Windows Event Viewer:

```powershell
eventvwr.msc
```

Check the System log for Service Control Manager events.

**Access Is Denied**

Possible causes:

* Insufficient administrative privileges.
* Service security descriptor restrictions.
* Group Policy restrictions.
* Protected service configuration.

# 🗁 Summary

Windows services provide essential background functionality for the operating system and installed applications.

Understanding the Service Control Manager, service states, startup types, dependencies, service accounts, and service-host processes is fundamental to Windows system administration.
