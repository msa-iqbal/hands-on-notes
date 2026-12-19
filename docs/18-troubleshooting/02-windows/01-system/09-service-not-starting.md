# Windows Service Not Starting

Windows services are background processes that provide operating system functionality and support applications, hardware, networking, security, and other system components.

A Windows service may start automatically during system boot, start when requested, or run continuously in the background.

When a service fails to start, Windows features and applications that depend on it may stop working correctly.

Common symptoms include:

* A service remains in the **Stopped** state.
* A service starts and then stops unexpectedly.
* Windows displays an error when starting a service.
* An application reports that a required service is unavailable.
* Dependent services fail to start.
* A service repeatedly crashes or terminates.
* Windows displays errors such as:
  * Error 1053: The service did not respond to the start or control request in a timely fashion.
  * Error 1068: The dependency service or group failed to start.
  * Error 2: The system cannot find the file specified.
  * Error 5: Access is denied.
  * Error 1069: The service did not start due to a logon failure.

Service startup failures can result from incorrect configuration, missing dependencies, permission problems, corrupted application files, invalid service accounts, or system resource issues.

# 🗁 Understanding Windows Services

Windows services are managed by the Service Control Manager (SCM).

The Service Control Manager handles service installation, startup, shutdown, dependency management, and communication with running services.

A simplified service startup process:

```mermaid
flowchart TD
    A["Windows Starts or Application Requests Service"] --> B["Service Control Manager"]
    B --> C["Read Service Configuration"]
    C --> D["Check Dependencies"]
    D --> E{"Dependencies Available?"}
    E -->|No| F["Service Startup Failure"]
    E -->|Yes| G["Validate Service Account"]
    G --> H{"Account and Permissions Valid?"}
    H -->|No| F
    H -->|Yes| I["Load Service Executable"]
    I --> J{"Executable Starts Successfully?"}
    J -->|No| F
    J -->|Yes| K["Service Running"]
```

# 🗁 Common Windows Service Startup Types

Windows services can use different startup configurations.

| Startup Type | Description |
|---|---|
| Automatic | Starts automatically during Windows startup |
| Automatic (Delayed Start) | Starts automatically after other startup activities |
| Manual | Starts when requested by Windows or another application |
| Disabled | Cannot start until its startup configuration is changed |

Some services are triggered by specific system events rather than running continuously.

Changing a service's startup type without understanding its purpose can affect Windows functionality and application behavior.

# 🗁 Identify the Failed Service

Start by identifying the exact service that is failing.

### 🖆 Using Services Console

Open the Services management console:

```powershell
services.msc
```

Then:

1. Locate the affected service.
2. Check its Status column.
3. Review its Startup Type.
4. Double-click the service.
5. Inspect its General, Log On, Recovery, and Dependencies tabs.
6. Record the displayed error message.

Pay attention to the service's actual name and display name. These are not always identical.

### 🖆 Using PowerShell

List all services:

```powershell
Get-Service
```

Find a service by display name:

```powershell
Get-Service -DisplayName "*Print*"
```

Find a service by its service name:

```powershell
Get-Service -Name Spooler
```

Display services that are stopped:

```powershell
Get-Service | Where-Object Status -eq "Stopped"
```

A stopped service is not necessarily faulty. Some Windows services are designed to remain stopped until needed.

# 🗁 Check Service Status and Configuration

Inspect the current status:

```powershell
Get-Service -Name Spooler
```

Display detailed service configuration:

```powershell
sc.exe qc Spooler
```

Example output:

```text
[SC] QueryServiceConfig SUCCESS

SERVICE_NAME: Spooler
        TYPE               : 110 WIN32_OWN_PROCESS
        START_TYPE         : 2 AUTO_START
        ERROR_CONTROL      : 1 NORMAL
        BINARY_PATH_NAME   : C:\Windows\System32\spoolsv.exe
        LOAD_ORDER_GROUP   :
        TAG                : 0
        DISPLAY_NAME       : Print Spooler
        DEPENDENCIES       : RPCSS
        SERVICE_START_NAME : LocalSystem
```

Important configuration fields:

| Field | Purpose |
|---|---|
| SERVICE_NAME | Internal service identifier |
| TYPE | Service process type |
| START_TYPE | Startup configuration |
| ERROR_CONTROL | System response if startup fails |
| BINARY_PATH_NAME | Service executable path |
| DEPENDENCIES | Required services |
| SERVICE_START_NAME | Account used to run the service |

Inspect additional service properties:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Format-List Name, DisplayName, State, StartMode, StartName, PathName, ExitCode
```

Replace `Spooler` with the affected service name.

# 🗁 Start a Windows Service

If the service is configured correctly and its dependencies are available, attempt to start it.

### 🖆 Using Services Console

1. Open `services.msc`.
2. Locate the affected service.
3. Right-click it.
4. Select **Start**.

### 🖆 Using PowerShell

Run PowerShell as Administrator:

```powershell
Start-Service -Name Spooler
```

Check the result:

```powershell
Get-Service -Name Spooler
```

### 🖆 Using Command Prompt

```cmd
sc.exe start Spooler
```

If the service fails again, record the complete error message and investigate its underlying cause.

Do not repeatedly attempt to start a service without diagnosing the failure.

# 🗁 Check Service Dependencies

Some Windows services require other services to be running before they can start.

For example, a service may depend on Remote Procedure Call (RPC) or another Windows component.

Inspect dependencies:

```powershell
Get-Service -Name Spooler -RequiredServices
```

Inspect services that depend on the selected service:

```powershell
Get-Service -Name Spooler -DependentServices
```

Using Service Control:

```cmd
sc.exe enumdepend Spooler
```

Inspect the service configuration:

```cmd
sc.exe qc Spooler
```

If a required dependency is stopped, investigate that dependency first.

Do not start or modify unrelated services simply because they appear in the dependency list.

# 🗁 Configure Service Startup Type

An incorrectly configured startup type can prevent a service from starting automatically.

### 🖆 Using Services Console

1. Open `services.msc`.
2. Double-click the affected service.
3. Open the General tab.
4. Locate Startup type.
5. Select the appropriate startup configuration.
6. Click Apply.

### 🖆 Using PowerShell

Set a service to Automatic:

```powershell
Set-Service -Name Spooler -StartupType Automatic
```

Set a service to Manual:

```powershell
Set-Service -Name Spooler -StartupType Manual
```

Set a service to Disabled:

```powershell
Set-Service -Name Spooler -StartupType Disabled
```

Only use the startup type required by the service's documentation or organizational configuration.

Some services support additional startup modes, such as Automatic (Delayed Start), which can be configured through the appropriate service management interface or service configuration tools.

# 🗁 Check Service Account and Logon Permissions

Windows services can run under built-in service accounts or dedicated user accounts.

Common service accounts include:

| Account | Description |
|---|---|
| Local System | Highly privileged local system account |
| Local Service | Limited local privileges |
| Network Service | Limited local privileges with network identity |
| Custom Account | Specific local or domain account |

An incorrect service account password or missing logon permission can prevent a service from starting.

### 🖆 Inspect the Service Account

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, StartName
```

### 🖆 Check the Log On Configuration

1. Open `services.msc`.
2. Double-click the affected service.
3. Select the **Log On** tab.
4. Review the configured account.
5. Verify that the account is valid and authorized.
6. Correct the configuration only when the intended account is known.

For services using custom accounts, verify:

* Account existence.
* Password validity.
* Password expiration status.
* Account lockout status.
* Required file and registry permissions.
* The **Log on as a service** user right.
* Domain connectivity, when applicable.

The user right can be inspected through Local Security Policy:

```powershell
secpol.msc
```

Navigate to:

**Local Policies → User Rights Assignment → Log on as a service**

Do not grant broad administrative privileges to a service account as a workaround.

# 🗁 Investigate Service Error Codes

Windows service failures often return specific error codes.

| Error Code | Meaning | Possible Investigation |
|---|---|---|
| 2 | System cannot find the file specified | Verify executable path and required files |
| 5 | Access is denied | Check account permissions and security policies |
| 1053 | Service did not respond in time | Investigate application startup and service initialization |
| 1058 | Service is disabled | Review startup configuration |
| 1068 | Dependency service failed | Investigate required services |
| 1069 | Logon failure | Check service account credentials |
| 1079 | Account specified differs from other services in the same process | Review service account configuration |
| 1083 | Executable is not configured to run the service | Verify service registration and executable configuration |
| 7000 | Service failed to start | Inspect System event log for details |
| 7001 | Dependency service failed | Check the dependency chain |
| 7009 | Service connection timeout | Investigate startup duration and system load |
| 7011 | Service control request timeout | Investigate service responsiveness |
| 7023 | Service terminated with an error | Inspect the reported service-specific error |
| 7024 | Service terminated with a service-specific error | Investigate application logs and service documentation |

The exact cause should be determined from the full event message, service configuration, and application logs.

# 🗁 Check Service Executable Path

A service may fail if its executable is missing, moved, corrupted, or incorrectly referenced.

Inspect the executable path:

```cmd
sc.exe qc Spooler
```

Inspect the service using PowerShell:

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, PathName
```

Verify that the referenced executable exists.

Example:

```powershell
Test-Path "C:\Windows\System32\spoolsv.exe"
```

For third-party services, check the application's installation directory and installation integrity.

Also investigate:

* Incorrect executable paths.
* Missing DLL dependencies.
* Invalid command-line arguments.
* Incorrect quotation marks around paths containing spaces.
* Antivirus or endpoint protection interference.
* File permission restrictions.

Do not replace Windows service executables with files downloaded from unofficial sources.

# 🗁 Check Service Permissions

Services require appropriate permissions to access their executable files, directories, registry keys, and other resources.

Inspect file permissions:

```powershell
icacls "C:\Windows\System32\spoolsv.exe"
```

Inspect the service registry configuration:

```powershell
reg query "HKLM\SYSTEM\CurrentControlSet\Services\Spooler"
```

A service may fail when its account cannot access required resources.

Investigate the minimum permissions required by the affected service.

Avoid granting Full Control to Everyone or broadly changing permissions on Windows system directories.

# 🗁 Check Service Recovery Settings

Windows provides recovery actions for services that terminate unexpectedly.

These actions can include:

* Restart the service.
* Run a recovery program.
* Restart the computer.
* Take no action.

### 🖆 Using Services Console

1. Open `services.msc`.
2. Double-click the affected service.
3. Select the Recovery tab.
4. Review First failure, Second failure, and Subsequent failures.
5. Inspect the configured recovery actions.

Recovery settings can help restore service availability, but they do not correct the underlying problem.

Avoid configuring repeated automatic restarts for a service that is crashing because of corrupted files or invalid configuration.

# 🗁 Review Service Event Logs

Event Viewer provides detailed information about service startup failures.

Open Event Viewer:

```powershell
eventvwr.msc
```

Navigate to:

**Windows Logs → System**

Look for events from:

* Service Control Manager.
* Application-specific service providers.
* Windows system components.

Common Service Control Manager event IDs include:

| Event ID | Description |
|---|---|
| 7000 | Service failed to start |
| 7001 | Service dependency failure |
| 7009 | Service connection timeout |
| 7011 | Service control request timeout |
| 7023 | Service terminated with an error |
| 7024 | Service terminated with a service-specific error |
| 7031 | Service terminated unexpectedly |
| 7034 | Service terminated unexpectedly without taking recovery action |
| 7040 | Service startup type changed |

Filter System events using PowerShell:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    ProviderName = 'Service Control Manager'
    StartTime = (Get-Date).AddHours(-24)
} |
    Select-Object TimeCreated, Id, LevelDisplayName, Message |
    Format-List
```

Replace the 24-hour time window when investigating older incidents.

Use the event timestamp to correlate the failure with software installations, Windows updates, configuration changes, or system restarts.

# 🗁 Troubleshoot Application Services

Third-party applications commonly install Windows services to provide background functionality.

Examples include:

* Database servers.
* Web servers.
* Backup agents.
* Antivirus and endpoint protection software.
* Remote management agents.
* Synchronization applications.
* Monitoring agents.

When an application service fails:

1. Identify the associated application.
2. Inspect the service executable path.
3. Check the application installation directory.
4. Review application-specific log files.
5. Verify required ports and network connectivity.
6. Check service account permissions.
7. Inspect application dependencies.
8. Repair or reinstall the application when appropriate.

For example, check whether a service is listening on its expected TCP port:

```powershell
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

Identify the process using a specific port:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

If a process ID is returned, identify the process:

```powershell
Get-Process -Id <PID>
```

Replace `<PID>` with the actual process ID.

A service can be running while its application functionality remains unavailable. Verify both service status and application behavior.

# 🗁 Repair Windows System Files

If a built-in Windows service fails because of corrupted system files, use Windows repair utilities.

Run Command Prompt or PowerShell as Administrator.

### 🖆 System File Checker

```cmd
sfc /scannow
```

System File Checker scans protected Windows system files and attempts to repair corrupted files.

### 🖆 DISM Component Store Repair

If SFC cannot repair the problem, run:

```cmd
DISM /Online /Cleanup-Image /CheckHealth
```

Perform a deeper scan:

```cmd
DISM /Online /Cleanup-Image /ScanHealth
```

Repair the Windows component store:

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```

After DISM completes, run SFC again:

```cmd
sfc /scannow
```

Restart Windows if required and verify the affected service.

# 🗁 Investigate Windows Updates and Software Changes

A service may stop working after a Windows update, driver installation, application update, or configuration change.

Review:

* Recently installed Windows updates.
* Application version changes.
* Service configuration modifications.
* Security policy updates.
* Antivirus or endpoint protection changes.
* Driver and system component updates.

Open Windows Update history:

**Settings → Windows Update → Update history**

For application-related failures, inspect the application's update and installation logs.

If the failure started immediately after a known change, investigate that change before attempting broader system repairs.

# 🗁 Service Troubleshooting Decision Flow

```mermaid
flowchart TD
    A["Service Fails to Start"] --> B["Identify Service Name"]
    B --> C["Inspect Status and Configuration"]
    C --> D{"Service Disabled?"}
    D -->|Yes| E["Verify Intended Startup Type"]
    D -->|No| F["Check Dependencies"]
    E --> F
    F --> G{"Dependencies Available?"}
    G -->|No| H["Troubleshoot Dependency"]
    G -->|Yes| I["Check Service Account"]
    H --> I
    I --> J{"Account and Permissions Valid?"}
    J -->|No| K["Correct Account or Permissions"]
    J -->|Yes| L["Verify Executable and Files"]
    K --> L
    L --> M{"Required Files Available?"}
    M -->|No| N["Repair Application or Windows Files"]
    M -->|Yes| O["Inspect Event Viewer"]
    N --> O
    O --> P["Apply Corrective Action"]
    P --> Q["Start Service and Validate"]
```

# 🗁 Practical Troubleshooting Workflow

Use the following sequence when a Windows service fails to start.

**Step 1: Identify the Service**

```powershell
Get-Service -Name Spooler
```

**Step 2: Inspect Its Configuration**

```cmd
sc.exe qc Spooler
```

**Step 3: Check Dependencies**

```powershell
Get-Service -Name Spooler -RequiredServices
```

**Step 4: Check the Service Account**

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, StartName
```

**Step 5: Verify the Executable Path**

```powershell
Get-CimInstance Win32_Service -Filter "Name='Spooler'" |
    Select-Object Name, PathName
```

**Step 6: Review Event Viewer**

Inspect Service Control Manager events in the System log.

**Step 7: Apply the Corrective Action**

Resolve the actual cause, such as a dependency failure, invalid account, missing executable, or incorrect startup configuration.

**Step 8: Start the Service**

```powershell
Start-Service -Name Spooler
```

**Step 9: Verify Service Status**

```powershell
Get-Service -Name Spooler
```

**Step 10: Test the Dependent Application**

Confirm that the Windows feature or application relying on the service works correctly.

# 🗁 Common Mistakes to Avoid

* Starting a service repeatedly without investigating its error.
* Assuming every stopped service is faulty.
* Changing startup types without checking service requirements.
* Disabling dependency services to work around startup problems.
* Using an incorrect service account.
* Granting excessive permissions to service accounts.
* Replacing system executables with unofficial downloads.
* Disabling security software without identifying a specific conflict.
* Deleting service registry keys without a verified recovery plan.
* Reinstalling Windows before investigating service configuration and logs.
* Ignoring application-specific logs.
* Treating a running service as proof that the application is functioning correctly.

# 🗁 Best Practices

* Document service names, startup types, accounts, and dependencies.
* Maintain a record of critical application services.
* Monitor important services and their availability.
* Review Service Control Manager events regularly.
* Use least-privilege service accounts.
* Keep service executables and application components updated.
* Validate service recovery settings.
* Record configuration changes before modifying services.
* Test application functionality after service recovery.
* Follow vendor documentation for third-party services.
* Maintain a recovery plan for business-critical services.

# 🗁 Quick Troubleshooting Checklist

* [ ] Identify the exact failed service.
* [ ] Check its current status.
* [ ] Inspect its startup type.
* [ ] Review service configuration using `sc.exe qc`.
* [ ] Check required dependencies.
* [ ] Verify the service account.
* [ ] Check account credentials and logon permissions.
* [ ] Verify the service executable path.
* [ ] Inspect executable and directory permissions.
* [ ] Review Service Control Manager events.
* [ ] Check application-specific logs.
* [ ] Investigate recent Windows or application updates.
* [ ] Repair corrupted system files when appropriate.
* [ ] Apply the appropriate corrective action.
* [ ] Start the service.
* [ ] Verify service status and dependent application functionality.
* [ ] Document the root cause and resolution.

# 🗁 Conclusion

Windows service startup failures can originate from service configuration, dependency problems, account permissions, missing files, application errors, or corrupted system components.

A reliable troubleshooting process starts by identifying the affected service, inspecting its configuration, checking dependencies and service accounts, and reviewing event logs.

Correct the underlying cause, then verify both the service status and the functionality that depends on it.
