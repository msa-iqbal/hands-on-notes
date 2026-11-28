# Windows Service Management

Windows service management involves configuring, starting, stopping, restarting, monitoring, and troubleshooting background services.

Administrators use PowerShell, Command Prompt, Service Control Manager utilities, and the Services console to manage services throughout their lifecycle.

# 🗁 Service Management Tools

Windows provides several tools for service administration.

| Tool | Purpose |
|---|---|
| Services Console | Graphical service management |
| PowerShell | Advanced service administration and automation |
| `sc.exe` | Service Control command-line utility |
| `net.exe` | Basic service start and stop operations |
| CIM / WMI | Service configuration and monitoring |
| Task Manager | Basic service inspection and control |
| Group Policy | Centralized service configuration |

# 🗁 Open Services Console

The Services console provides a graphical interface for managing Windows services.

Open it using:

```powershell
services.msc
```

You can also use:

```cmd
start services.msc
```

The console allows administrators to:

* Start and stop services.
* Restart services.
* Configure startup types.
* Change service accounts.
* Configure recovery actions.
* Inspect service dependencies.
* View service descriptions.

# 🗁 List Services with PowerShell

Display all services:

```powershell
Get-Service
```

Display only running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running"
```

Display stopped services:

```powershell
Get-Service |
    Where-Object Status -eq "Stopped"
```

Search by service name:

```powershell
Get-Service -Name "Spooler"
```

Search by display name:

```powershell
Get-Service |
    Where-Object DisplayName -Like "*Windows Update*"
```

Display selected properties:

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status
```

Sort services by status:

```powershell
Get-Service |
    Sort-Object Status, Name
```

# 🗁 Start a Service

Use `Start-Service` to start a stopped service.

Start Print Spooler:

```powershell
Start-Service -Name "Spooler"
```

Start Windows Update:

```powershell
Start-Service -Name "wuauserv"
```

Start multiple services:

```powershell
Start-Service -Name "Spooler", "BITS"
```

Verify service status:

```powershell
Get-Service -Name "Spooler"
```

A service may fail to start if its dependencies, account credentials, permissions, or configuration are incorrect.

# 🗁 Stop a Service

Use `Stop-Service` to stop a running service.

Stop Print Spooler:

```powershell
Stop-Service -Name "Spooler"
```

Stop a service without confirmation prompts:

```powershell
Stop-Service -Name "Spooler" -Force
```

Stop multiple services:

```powershell
Stop-Service -Name "Spooler", "BITS"
```

The `-Force` parameter can stop dependent services when necessary. It should be used carefully.

# 🗁 Restart a Service

Use `Restart-Service` to stop and start a service.

Restart Print Spooler:

```powershell
Restart-Service -Name "Spooler"
```

Restart a service with dependent services:

```powershell
Restart-Service -Name "Spooler" -Force
```

Verify the result:

```powershell
Get-Service -Name "Spooler"
```

# 🗁 Set Service Startup Type

The startup type determines when Windows attempts to start a service.

PowerShell supports startup configuration through `Set-Service`.

Set a service to automatic startup:

```powershell
Set-Service -Name "Spooler" -StartupType Automatic
```

Set a service to manual startup:

```powershell
Set-Service -Name "Spooler" -StartupType Manual
```

Disable a service:

```powershell
Set-Service -Name "Spooler" -StartupType Disabled
```

Common startup types:

| Startup Type | Description |
|---|---|
| Automatic | Starts during system startup |
| Automatic (Delayed Start) | Starts automatically after normal startup services |
| Manual | Starts when requested |
| Disabled | Cannot start until reconfigured |

For delayed automatic startup, use `sc.exe`:

```cmd
sc.exe config Spooler start= delayed-auto
```

The space after `start=` is required.

# 🗁 Manage Services with SC.exe

`sc.exe` is the Service Control command-line utility.

Query a service:

```cmd
sc.exe query Spooler
```

Display extended service information:

```cmd
sc.exe queryex Spooler
```

Display service configuration:

```cmd
sc.exe qc Spooler
```

Start a service:

```cmd
sc.exe start Spooler
```

Stop a service:

```cmd
sc.exe stop Spooler
```

Configure automatic startup:

```cmd
sc.exe config Spooler start= auto
```

Configure manual startup:

```cmd
sc.exe config Spooler start= demand
```

Disable a service:

```cmd
sc.exe config Spooler start= disabled
```

Delete a service:

```cmd
sc.exe delete ExampleService
```

Deleting a service removes its service registration. It does not necessarily remove the associated application files.

# 🗁 Manage Services with NET.exe

The `net` command provides basic service management operations.

Start a service:

```cmd
net start Spooler
```

Stop a service:

```cmd
net stop Spooler
```

Display running services:

```cmd
net start
```

`net start` does not provide the same configuration capabilities as `sc.exe`.

# 🗁 Inspect Service Configuration with CIM

The `Win32_Service` CIM class exposes detailed service information.

List all services:

```powershell
Get-CimInstance Win32_Service
```

Display selected properties:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartMode, StartName
```

Inspect a specific service:

```powershell
Get-CimInstance Win32_Service `
    -Filter "Name='Spooler'"
```

Display executable path:

```powershell
Get-CimInstance Win32_Service `
    -Filter "Name='Spooler'" |
    Select-Object Name, PathName
```

Display service process IDs:

```powershell
Get-CimInstance Win32_Service |
    Where-Object ProcessId -ne 0 |
    Select-Object Name, ProcessId, State
```

# 🗁 Configure Service Recovery Actions

Windows can attempt recovery actions when a service fails.

Recovery actions can include:

* Restart the service.
* Run a program.
* Restart the computer.
* Take no action.

Open the Services console:

```powershell
services.msc
```

Then:

1. Select the required service.
2. Open **Properties**.
3. Select the **Recovery** tab.
4. Configure the first failure action.
5. Configure the second failure action.
6. Configure subsequent failure actions.
7. Apply the changes.

Recovery actions can also be configured using `sc.exe`.

Example:

```cmd
sc.exe failure ExampleService reset= 86400 actions= restart/60000/restart/60000/none/0
```

This example configures:

* Reset failure count after 86,400 seconds.
* Restart after the first failure after 60,000 milliseconds.
* Restart after the second failure after 60,000 milliseconds.
* Take no action after subsequent failures.

Replace `ExampleService` with the actual service name.

# 🗁 Configure Service Dependencies

A service may require other services to run first.

Inspect required services:

```powershell
Get-Service -Name "Spooler" -RequiredServices
```

Inspect dependent services:

```powershell
Get-Service -Name "Spooler" -DependentServices
```

Display dependency configuration:

```cmd
sc.exe qc Spooler
```

Service dependencies should be reviewed before stopping or disabling services.

# 🗁 Configure Service Logon Accounts

Windows services can run under different security identities.

Common service accounts include:

* LocalSystem.
* NT AUTHORITY\LocalService.
* NT AUTHORITY\NetworkService.
* Dedicated user accounts.
* Group Managed Service Accounts (gMSA), where supported.

Inspect the configured service account:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName
```

Change a service account through the Services console:

1. Open `services.msc`.
2. Select the service.
3. Open **Properties**.
4. Select the **Log On** tab.
5. Choose the required account.
6. Configure credentials if required.
7. Apply the changes.

Service account changes must account for required permissions, privileges, and dependencies.

# 🗁 Monitor Service Status

Check a specific service:

```powershell
Get-Service -Name "Spooler" |
    Select-Object Name, Status
```

Check multiple services:

```powershell
Get-Service -Name "Spooler", "BITS", "wuauserv"
```

Create a service status report:

```powershell
Get-Service |
    Select-Object Name, DisplayName, Status |
    Export-Csv "C:\service-report.csv" -NoTypeInformation
```

# 🗁 Automate Service Monitoring

The following script checks whether selected services are running.

```powershell
$serviceNames = @(
    "Spooler",
    "BITS",
    "wuauserv"
)

foreach ($name in $serviceNames) {
    $service = Get-Service -Name $name -ErrorAction SilentlyContinue

    if ($null -eq $service) {
        Write-Output "$name : Not Found"
    }
    elseif ($service.Status -eq "Running") {
        Write-Output "$name : Running"
    }
    else {
        Write-Output "$name : $($service.Status)"
    }
}
```

Example of attempting to start a stopped service:

```powershell
$serviceName = "Spooler"

$service = Get-Service -Name $serviceName

if ($service.Status -ne "Running") {
    Start-Service -Name $serviceName
}

Get-Service -Name $serviceName
```

# 🗁 Remote Service Management

Windows supports remote service administration through several management technologies.

PowerShell remoting can execute service commands on a remote computer when remoting is configured and access is authorized.

```powershell
Invoke-Command -ComputerName COMPUTER01 -ScriptBlock {
    Get-Service -Name "Spooler"
}
```

Start a remote service:

```powershell
Invoke-Command -ComputerName COMPUTER01 -ScriptBlock {
    Start-Service -Name "Spooler"
}
```

Stop a remote service:

```powershell
Invoke-Command -ComputerName COMPUTER01 -ScriptBlock {
    Stop-Service -Name "Spooler"
}
```

The Service Control utility also supports remote service queries:

```cmd
sc.exe \\COMPUTER01 query Spooler
```

Remote operations depend on network connectivity, authentication, firewall configuration, and administrative permissions.

# 🗁 Service Management Best Practices

* Verify service dependencies before making changes.
* Keep essential Windows services enabled.
* Avoid disabling unfamiliar services.
* Use dedicated service accounts when appropriate.
* Apply least-privilege permissions.
* Configure recovery actions for critical services.
* Monitor unexpected service failures.
* Record service configuration changes.
* Test changes before deploying them across multiple systems.
* Use PowerShell for repeatable administration tasks.

# 🗁 Troubleshooting Service Management

**Service Fails to Start**

Inspect service configuration:

```cmd
sc.exe qc Spooler
```

Inspect current status:

```cmd
sc.exe queryex Spooler
```

Check dependencies and service account permissions.

**Service Cannot Be Stopped**

Possible causes include:

* Dependent services are running.
* The service is protected.
* The current account lacks permissions.
* The service is handling an active operation.

Inspect dependent services:

```powershell
Get-Service -Name "Spooler" -DependentServices
```

**Startup Type Does Not Change**

Possible causes:

* Insufficient privileges.
* Group Policy restrictions.
* Service protection.
* Incorrect service name.
* Configuration management tools enforcing a different setting.

**Service Repeatedly Stops**

Inspect recovery settings and review Service Control Manager events in Event Viewer.

# 🗁 Summary

Windows service management provides the tools required to control background services, configure startup behavior, manage dependencies, and monitor service health.

PowerShell, `sc.exe`, `net.exe`, CIM, and the Services console are complementary tools for administering Windows services.
