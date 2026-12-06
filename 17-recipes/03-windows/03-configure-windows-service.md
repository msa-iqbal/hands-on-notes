# Configure a Windows Service

Windows services are background processes that perform system-level or application-specific tasks without requiring a user to remain logged in.

Services are commonly used for database servers, web servers, monitoring agents, scheduled background workers, and other infrastructure components.

This guide explains how to inspect, configure, start, stop, restart, and manage Windows services using both graphical tools and PowerShell.

# 🗁 Objectives

By completing this guide, you will be able to:

* Understand Windows service fundamentals.
* Identify installed services and their properties.
* Manage services through the Services console.
* Start, stop, restart, and configure services using PowerShell.
* Create a Windows service using built-in tools.
* Configure service startup behavior.
* Inspect service dependencies and recovery options.
* Troubleshoot common service problems.

# 🗁 Requirements

* Windows 10, Windows 11, or Windows Server.
* An account with administrative privileges for system-level service configuration.
* PowerShell.
* A Windows application or executable to run as a service when following the service creation section.

# 🗁 Understand Windows Services

A Windows service is a long-running process managed by the Service Control Manager (SCM).

The Service Control Manager is responsible for:

* Starting services during system startup.
* Starting and stopping services on demand.
* Managing service dependencies.
* Tracking service states.
* Handling service control requests.
* Applying configured recovery actions.

Services can operate without an interactive desktop session and commonly run under dedicated service accounts.

```mermaid
flowchart TD
    A["Windows Startup or Service Request"] --> B["Service Control Manager"]
    B --> C["Read Service Configuration"]
    C --> D{"Dependencies Available?"}
    D -->|No| E["Wait or Report Failure"]
    D -->|Yes| F["Start Service Process"]
    F --> G["Service Running"]
    G --> H["Handle Service Requests"]
    H --> I["Stop or Restart"]
    I --> B
```

# 🗁 Windows Service States

A service can have several operational states.

| State | Description |
|---|---|
| Running | The service is currently running |
| Stopped | The service is not running |
| Start Pending | The service is starting |
| Stop Pending | The service is stopping |
| Continue Pending | A paused service is resuming |
| Pause Pending | The service is being paused |
| Paused | The service is temporarily paused |

Not every service supports pausing or continuing.

# 🗁 Step 1: Open the Services Management Console

Windows provides a graphical interface for managing installed services.

1. Press `Win + R`.
2. Enter `services.msc`.
3. Press Enter.

Alternatively, search for **Services** from the Start menu.

The Services console displays information such as:

| Column | Description |
|---|---|
| Name | Internal service name |
| Description | Purpose of the service |
| Status | Current operational state |
| Startup Type | How the service starts |
| Log On As | Account used to run the service |

Double-click a service to open its properties.

From the properties window, you can configure:

* Startup type.
* Service status.
* Log On account.
* Recovery behavior.
* Other service-specific settings.

# 🗁 Step 2: Identify Installed Services

Open PowerShell.

List all services:

```powershell
Get-Service
```

Display selected properties:

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status
```

Filter running services:

```powershell
Get-Service |
    Where-Object { $_.Status -eq "Running" }
```

Filter stopped services:

```powershell
Get-Service |
    Where-Object { $_.Status -eq "Stopped" }
```

Search for a service by name:

```powershell
Get-Service -Name "Spooler"
```

Search by display name:

```powershell
Get-Service -DisplayName "*Print*"
```

Example output:

```text
Status   Name       DisplayName
------   ----       -----------
Running  Spooler    Print Spooler
Running  EventLog   Windows Event Log
Stopped  WSearch    Windows Search
```

# 🗁 Step 3: Inspect Service Configuration

The `Get-Service` cmdlet provides basic service information. Use `Get-CimInstance` to inspect additional configuration details.

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartMode, StartName, PathName
```

Inspect a specific service:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Format-List Name, DisplayName, State, StartMode, StartName, PathName
```

Important properties:

| Property | Description |
|---|---|
| Name | Internal service name |
| DisplayName | Human-readable service name |
| State | Current service state |
| StartMode | Automatic, Manual, or Disabled |
| StartName | Service account |
| PathName | Executable path and arguments |

To inspect a service's executable path:

```powershell
(Get-CimInstance Win32_Service -Filter "Name='Spooler'").PathName
```

The executable path is useful when troubleshooting missing files, incorrect paths, or application startup failures.

# 🗁 Step 4: Start a Windows Service

Use `Start-Service` to start a stopped service.

Example:

```powershell
Start-Service -Name "Spooler"
```

Check its status:

```powershell
Get-Service -Name "Spooler"
```

Start a service and wait for it to reach the running state:

```powershell
Start-Service -Name "Spooler"

(Get-Service -Name "Spooler").WaitForStatus(
    "Running",
    [TimeSpan]::FromSeconds(30)
)
```

If the service fails to start, inspect its dependencies, account permissions, executable path, and event logs.

# 🗁 Step 5: Stop a Windows Service

Use `Stop-Service` to stop a running service.

```powershell
Stop-Service -Name "Spooler"
```

Check the service state:

```powershell
Get-Service -Name "Spooler"
```

Wait for the service to stop:

```powershell
Stop-Service -Name "Spooler"

(Get-Service -Name "Spooler").WaitForStatus(
    "Stopped",
    [TimeSpan]::FromSeconds(30)
)
```

Some services cannot be stopped while dependent services are running.

Inspect dependencies before attempting to stop a critical service.

```powershell
Get-Service -Name "Spooler" -DependentServices
```

# 🗁 Step 6: Restart a Windows Service

Use `Restart-Service` to stop and start a service.

```powershell
Restart-Service -Name "Spooler"
```

Restart with detailed output:

```powershell
Restart-Service -Name "Spooler" -Verbose
```

Wait until the service is running:

```powershell
Restart-Service -Name "Spooler"

(Get-Service -Name "Spooler").WaitForStatus(
    "Running",
    [TimeSpan]::FromSeconds(30)
)
```

Restarting a service can interrupt applications that depend on it. Confirm the operational impact before restarting production services.

# 🗁 Step 7: Configure Service Startup Type

Windows services support different startup configurations.

| Startup Type | Description |
|---|---|
| Automatic | Starts during system startup |
| Automatic (Delayed Start) | Starts after other automatic services have started |
| Manual | Starts when requested or triggered |
| Disabled | Cannot be started until re-enabled |

Use `Set-Service` to configure startup behavior.

Set a service to automatic:

```powershell
Set-Service -Name "Spooler" -StartupType Automatic
```

Set a service to manual:

```powershell
Set-Service -Name "Spooler" -StartupType Manual
```

Disable a service:

```powershell
Set-Service -Name "Spooler" -StartupType Disabled
```

Re-enable a disabled service:

```powershell
Set-Service -Name "Spooler" -StartupType Manual
```

Verify the startup configuration:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, State, StartMode
```

For delayed automatic startup, use `sc.exe`:

```powershell
sc.exe config Spooler start= delayed-auto
```

For ordinary automatic startup:

```powershell
sc.exe config Spooler start= auto
```

For manual startup:

```powershell
sc.exe config Spooler start= demand
```

For disabled startup:

```powershell
sc.exe config Spooler start= disabled
```

Notice that `sc.exe` requires a space after `start=`.

**Best practice:** Do not disable Windows services simply because their purpose is unfamiliar. Some services are required by the operating system or other applications.

# 🗁 Step 8: Inspect Service Dependencies

Some Windows services depend on other services.

For example, a service may require a networking or authentication service before it can start.

Inspect services that a service depends on:

```powershell
Get-Service -Name "Spooler" -RequiredServices
```

Inspect services that depend on it:

```powershell
Get-Service -Name "Spooler" -DependentServices
```

Inspect dependency configuration using `sc.exe`:

```powershell
sc.exe qc Spooler
```

The output includes a `DEPENDENCIES` section.

A dependency relationship can be represented as:

```mermaid
flowchart TD
    A["Dependency Service"] --> B["Application Service"]
    B --> C["Application Feature"]
```

A dependent service may fail to start if a required dependency is unavailable.

# 🗁 Step 9: Configure the Service Log On Account

Windows services can run under different security identities.

Common service accounts include:

| Account | Description |
|---|---|
| Local System | Highly privileged local system account |
| Local Service | Limited local privileges |
| Network Service | Limited local privileges with network identity behavior |
| Custom User | Dedicated local or domain account |

To inspect the current service account:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, StartName
```

To change the service account, open:

1. `services.msc`.
2. The target service's properties.
3. The **Log On** tab.
4. Select **This account**.
5. Enter the account credentials.
6. Apply the changes.

For a domain account, use:

```text
DOMAIN\ServiceAccount
```

For a local account, use:

```text
.\ServiceAccount
```

When using a custom account, ensure that it has the required permissions and the **Log on as a service** user right.

Avoid using a personal administrator account for application services. A dedicated service account with minimum required privileges is generally preferable.

# 🗁 Step 10: Create a Windows Service Using an Existing Executable

Windows includes `sc.exe`, which can register an executable as a Windows service if that executable implements the Windows Service Control interface.

For this example, assume an application provides a service-compatible executable:

```text
C:\Apps\MyWorker\MyWorker.exe
```

Open Command Prompt or PowerShell as Administrator.

Create the service:

```powershell
sc.exe create MyWorker `
    binPath= "C:\Apps\MyWorker\MyWorker.exe" `
    DisplayName= "My Background Worker" `
    start= auto
```

Configure its description:

```powershell
sc.exe description MyWorker "Background worker for application processing."
```

Start the service:

```powershell
Start-Service -Name "MyWorker"
```

Verify the service:

```powershell
Get-Service -Name "MyWorker"
```

Inspect its configuration:

```powershell
sc.exe qc MyWorker
```

**Important:** Registering an ordinary console application does not automatically make it a Windows service. The executable must implement the Windows Service interface or use a suitable service-hosting mechanism.

# 🗁 Step 11: Remove a Windows Service

Before removing a service, stop it if it is running.

```powershell
Stop-Service -Name "MyWorker" -ErrorAction SilentlyContinue
```

Delete the service registration:

```powershell
sc.exe delete MyWorker
```

Verify that it has been removed:

```powershell
Get-Service -Name "MyWorker" -ErrorAction SilentlyContinue
```

Service deletion removes its registration from Windows. It does not necessarily delete the application's executable files, configuration files, or data directories.

Remove application files separately when they are no longer needed.

# 🗁 Step 12: Configure Service Recovery Actions

Windows can perform recovery actions when a service fails.

Typical recovery actions include:

* Restarting the service.
* Running a recovery program.
* Restarting the computer.

Open the Services console:

1. Run `services.msc`.
2. Open the service properties.
3. Select the **Recovery** tab.
4. Configure the first failure action.
5. Configure the second failure action.
6. Configure subsequent failure behavior.
7. Apply the changes.

Example: Configure a service to restart after failure.

```powershell
sc.exe failure MyWorker reset= 86400 actions= restart/60000/restart/60000/none/0
```

This configuration specifies:

| Setting | Value |
|---|---|
| Failure reset period | 86400 seconds |
| First failure | Restart after 60000 milliseconds |
| Second failure | Restart after 60000 milliseconds |
| Subsequent failures | No action |

The `sc.exe failure` command configures recovery behavior for service failures. It does not guarantee recovery from every application-level error.

Inspect the configured failure actions:

```powershell
sc.exe qfailure MyWorker
```

For production services, configure recovery actions based on application behavior and operational requirements.

# 🗁 Step 13: Monitor Service Status

Monitoring service availability helps identify unexpected failures.

Check one service:

```powershell
Get-Service -Name "MyWorker"
```

Check multiple services:

```powershell
$Services = @(
    "Spooler",
    "EventLog",
    "MyWorker"
)

Get-Service -Name $Services |
    Select-Object Name, Status
```

Identify stopped services:

```powershell
Get-Service |
    Where-Object { $_.Status -eq "Stopped" } |
    Select-Object Name, DisplayName
```

For a more detailed monitoring report:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartMode, StartName |
    Sort-Object State, Name
```

Not every stopped service indicates a problem. Some services are configured for manual or trigger-based startup.

Monitoring should account for the expected operational state of each service.

# 🗁 Step 14: Troubleshoot Common Service Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Service fails to start | Missing executable or incorrect path | Verify the executable path |
| Access is denied | Insufficient administrative privileges | Run PowerShell as Administrator |
| Service starts and immediately stops | Application error or missing configuration | Inspect application logs and Event Viewer |
| Dependency service is unavailable | Required service is stopped or disabled | Check and start dependencies |
| Logon failure | Invalid service account credentials | Verify credentials and account permissions |
| Service cannot be stopped | Service does not support stopping or is busy | Review service behavior and dependencies |
| Service is disabled | Startup type is disabled | Change startup type before starting |
| Recovery action does not work | Failure action is not configured or failure was not detected by SCM | Inspect recovery configuration and application logs |
| Service reports timeout | Application takes too long to respond | Investigate startup performance and service initialization |

Inspect the Service Control Manager event log:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "System"
    ProviderName = "Service Control Manager"
} -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message
```

Inspect recent application events:

```powershell
Get-WinEvent -LogName "Application" -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message
```

Check a service's executable path:

```powershell
Get-CimInstance Win32_Service -Filter "Name='MyWorker'" |
    Select-Object Name, PathName
```

Check service account configuration:

```powershell
Get-CimInstance Win32_Service -Filter "Name='MyWorker'" |
    Select-Object Name, StartName
```

# 🗁 Step 15: Create a PowerShell Service Management Script

The following script provides a reusable way to check and manage a specific Windows service.

Save the file as:

```text
manage-service.ps1
```

Script:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$ServiceName,

    [Parameter(Mandatory = $true)]
    [ValidateSet("Status", "Start", "Stop", "Restart")]
    [string]$Action
)

$ErrorActionPreference = "Stop"

try {
    $Service = Get-Service -Name $ServiceName

    switch ($Action) {
        "Status" {
            $Service |
                Select-Object Name, DisplayName, Status
        }

        "Start" {
            if ($Service.Status -ne "Running") {
                Start-Service -Name $ServiceName
                $Service.WaitForStatus(
                    "Running",
                    [TimeSpan]::FromSeconds(30)
                )
            }

            Write-Host "Service started successfully: $ServiceName"
        }

        "Stop" {
            if ($Service.Status -ne "Stopped") {
                Stop-Service -Name $ServiceName
                $Service.WaitForStatus(
                    "Stopped",
                    [TimeSpan]::FromSeconds(30)
                )
            }

            Write-Host "Service stopped successfully: $ServiceName"
        }

        "Restart" {
            Restart-Service -Name $ServiceName

            (Get-Service -Name $ServiceName).WaitForStatus(
                "Running",
                [TimeSpan]::FromSeconds(30)
            )

            Write-Host "Service restarted successfully: $ServiceName"
        }
    }
}
catch {
    Write-Error "Service operation failed: $($_.Exception.Message)"
    exit 1
}
```

Run the script to check service status:

```powershell
.\manage-service.ps1 -ServiceName "Spooler" -Action Status
```

Start a service:

```powershell
.\manage-service.ps1 -ServiceName "Spooler" -Action Start
```

Stop a service:

```powershell
.\manage-service.ps1 -ServiceName "Spooler" -Action Stop
```

Restart a service:

```powershell
.\manage-service.ps1 -ServiceName "Spooler" -Action Restart
```

The script requires appropriate permissions for operations that modify service state.

# 🗁 Best Practices

**1. Use dedicated service accounts**

Avoid running application services under personal administrator accounts.

**2. Apply least privilege**

Grant services only the filesystem, network, and system permissions they require.

**3. Configure recovery actions**

Use appropriate recovery behavior for critical application services.

**4. Monitor service availability**

Track expected service states and investigate unexpected transitions.

**5. Review service dependencies**

Understand dependencies before stopping, disabling, or removing services.

**6. Keep application files protected**

Restrict write permissions on service executable directories to trusted administrators and deployment processes.

**7. Avoid unnecessary service modifications**

Changing built-in Windows services can affect operating system functionality.

**8. Document configuration changes**

Record service names, startup types, accounts, dependencies, recovery settings, and application ownership.

# 🗁 Final Verification Checklist

* [ ] Open the Windows Services management console.
* [ ] Identify the target service and its internal name.
* [ ] Inspect its current state and startup type.
* [ ] Verify the executable path and service account.
* [ ] Inspect service dependencies.
* [ ] Start, stop, or restart the service as required.
* [ ] Configure the appropriate startup behavior.
* [ ] Configure recovery actions when necessary.
* [ ] Review Service Control Manager events.
* [ ] Confirm the application works as expected.
* [ ] Document the final service configuration.

# 🗁 Conclusion

Windows services are essential components of Windows infrastructure. They allow applications and system components to operate in the background and provide functionality independently of interactive user sessions.

PowerShell and `sc.exe` make service management repeatable and suitable for administration and automation. For reliable operation, combine correct startup configuration, service account permissions, dependency management, recovery actions, and monitoring.
