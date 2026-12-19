# PowerShell System Administration

PowerShell is a powerful automation and administration environment for managing Windows operating systems, servers, workstations, users, services, processes, storage, security, and system configuration.

System administrators use PowerShell to automate repetitive tasks, collect system information, troubleshoot problems, enforce configuration standards, and manage multiple computers.

Common system administration tasks include:

* Retrieving operating system and hardware information.
* Managing local users and groups.
* Managing Windows services and processes.
* Monitoring CPU, memory, disk, and system performance.
* Managing Windows updates and installed software.
* Configuring scheduled tasks.
* Managing event logs.
* Inspecting system security and firewall settings.
* Managing storage and disks.
* Automating maintenance and reporting.

# 🗁 Administrative PowerShell Environment

Many system administration commands require an elevated PowerShell session.

**Check the current PowerShell version:**

```powershell
$PSVersionTable
```

**Display the PowerShell edition:**

```powershell
$PSVersionTable.PSEdition
```

**Display the current user:**

```powershell
whoami
```

**Check whether PowerShell is running with administrator privileges:**

```powershell
$currentIdentity = [Security.Principal.WindowsIdentity]::GetCurrent()

$principal = [Security.Principal.WindowsPrincipal]::new(
    $currentIdentity
)

$isAdministrator = $principal.IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator
)

if ($isAdministrator) {
    Write-Output "Running as Administrator."
}
else {
    Write-Output "Not running as Administrator."
}
```

**Display the current execution policy:**

```powershell
Get-ExecutionPolicy
```

**Display execution policies for all scopes:**

```powershell
Get-ExecutionPolicy -List
```

**List available administrative commands:**

```powershell
Get-Command -Name "*Computer*", "*Service*", "*Process*"
```

# 🗁 System Information

Use `Get-ComputerInfo` to retrieve detailed information about a Windows computer.

**Get complete system information:**

```powershell
Get-ComputerInfo
```

**Display selected operating system properties:**

```powershell
Get-ComputerInfo |
    Select-Object CsName, WindowsProductName,
        WindowsVersion, OsBuildNumber, OsArchitecture
```

**Get the computer hostname:**

```powershell
$env:COMPUTERNAME
```

Alternatively:

```powershell
hostname
```

**Get the current Windows version:**

```powershell
[System.Environment]::OSVersion
```

**Get the operating system architecture:**

```powershell
[System.Environment]::Is64BitOperatingSystem
```

**Get the PowerShell process architecture:**

```powershell
[System.Environment]::Is64BitProcess
```

**Get the computer manufacturer and model:**

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model, SystemType
```

**Get BIOS information:**

```powershell
Get-CimInstance Win32_BIOS |
    Select-Object Manufacturer, SMBIOSBIOSVersion,
        SerialNumber, ReleaseDate
```

**Get the operating system installation date:**

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, InstallDate, LastBootUpTime
```

# 🗁 Hardware Information

PowerShell can retrieve hardware details through CIM classes.

**Get processor information:**

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores,
        NumberOfLogicalProcessors, MaxClockSpeed
```

**Get physical memory information:**

```powershell
Get-CimInstance Win32_PhysicalMemory |
    Select-Object Manufacturer, Capacity,
        Speed, PartNumber
```

**Calculate total installed RAM:**

```powershell
$totalRAM = (
    Get-CimInstance Win32_PhysicalMemory |
        Measure-Object -Property Capacity -Sum
).Sum

"{0:N2} GB" -f ($totalRAM / 1GB)
```

**Get graphics adapter information:**

```powershell
Get-CimInstance Win32_VideoController |
    Select-Object Name, DriverVersion,
        VideoProcessor, AdapterRAM
```

**Get motherboard information:**

```powershell
Get-CimInstance Win32_BaseBoard |
    Select-Object Manufacturer, Product,
        SerialNumber, Version
```

**Get physical disk information:**

```powershell
Get-CimInstance Win32_DiskDrive |
    Select-Object Model, InterfaceType,
        MediaType, Size, Status
```

# 🗁 System Uptime

System uptime indicates how long a computer has been running since its last startup.

**Get the last boot time:**

```powershell
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

**Calculate system uptime:**

```powershell
$lastBoot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime

$uptime = (Get-Date) - $lastBoot

$uptime
```

**Display uptime in a readable format:**

```powershell
$lastBoot = (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
$uptime = (Get-Date) - $lastBoot

[PSCustomObject]@{
    LastBootTime = $lastBoot
    Days = $uptime.Days
    Hours = $uptime.Hours
    Minutes = $uptime.Minutes
}
```

**Get system uptime using PowerShell:**

```powershell
Get-Uptime
```

# 🗁 Computer Management

Use `Get-CimInstance Win32_ComputerSystem` to inspect computer configuration.

**Get computer information:**

```powershell
Get-CimInstance Win32_ComputerSystem
```

**Get the computer domain or workgroup:**

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain
```

**Get the current computer name:**

```powershell
(Get-CimInstance Win32_ComputerSystem).Name
```

**Rename the computer:**

```powershell
Rename-Computer -NewName "OFFICE-PC-01"
```

**Rename and restart the computer:**

```powershell
Rename-Computer `
    -NewName "OFFICE-PC-01" `
    -Restart
```

**Rename a remote computer:**

```powershell
Rename-Computer `
    -ComputerName "OLD-PC-01" `
    -NewName "NEW-PC-01" `
    -DomainCredential (Get-Credential) `
    -Restart
```

Domain-joined computer renaming may require appropriate domain permissions and connectivity to domain infrastructure.

# 🗁 Restart and Shutdown

PowerShell provides commands for controlling system power operations.

**Restart the computer:**

```powershell
Restart-Computer
```

**Restart without confirmation:**

```powershell
Restart-Computer -Force
```

**Shut down the computer:**

```powershell
Stop-Computer
```

**Shut down a remote computer:**

```powershell
Stop-Computer -ComputerName "OFFICE-PC-02"
```

**Restart a remote computer:**

```powershell
Restart-Computer -ComputerName "OFFICE-PC-02"
```

**Schedule a shutdown after 60 seconds:**

```powershell
shutdown.exe /s /t 60
```

**Cancel a scheduled shutdown:**

```powershell
shutdown.exe /a
```

**Restart with a delay:**

```powershell
shutdown.exe /r /t 60
```

**Force applications to close during shutdown:**

```powershell
shutdown.exe /s /f /t 0
```

Forced shutdown can cause unsaved application data to be lost.

# 🗁 Local User Management

The `Microsoft.PowerShell.LocalAccounts` module provides commands for managing local Windows accounts.

**List local users:**

```powershell
Get-LocalUser
```

**Get a specific local user:**

```powershell
Get-LocalUser -Name "Administrator"
```

**Display selected user properties:**

```powershell
Get-LocalUser |
    Select-Object Name, Enabled, LastLogon, PasswordRequired
```

**Create a local user:**

```powershell
$password = Read-Host "Enter Password" -AsSecureString

New-LocalUser `
    -Name "SupportUser" `
    -Password $password `
    -FullName "IT Support User" `
    -Description "Local IT support account"
```

**Enable a local user:**

```powershell
Enable-LocalUser -Name "SupportUser"
```

**Disable a local user:**

```powershell
Disable-LocalUser -Name "SupportUser"
```

**Set a new password:**

```powershell
$newPassword = Read-Host "Enter New Password" -AsSecureString

Set-LocalUser `
    -Name "SupportUser" `
    -Password $newPassword
```

**Remove a local user:**

```powershell
Remove-LocalUser -Name "SupportUser"
```

# 🗁 Local Group Management

Use `Get-LocalGroup` and related commands to manage local security groups.

**List local groups:**

```powershell
Get-LocalGroup
```

**Get a specific group:**

```powershell
Get-LocalGroup -Name "Administrators"
```

**List members of the Administrators group:**

```powershell
Get-LocalGroupMember -Group "Administrators"
```

**List members of the Users group:**

```powershell
Get-LocalGroupMember -Group "Users"
```

**Create a local group:**

```powershell
New-LocalGroup `
    -Name "ITSupport" `
    -Description "Local IT support team"
```

**Add a user to a group:**

```powershell
Add-LocalGroupMember `
    -Group "ITSupport" `
    -Member "SupportUser"
```

**Add a user to the local Administrators group:**

```powershell
Add-LocalGroupMember `
    -Group "Administrators" `
    -Member "SupportUser"
```

**Remove a user from a group:**

```powershell
Remove-LocalGroupMember `
    -Group "ITSupport" `
    -Member "SupportUser"
```

**Remove a local group:**

```powershell
Remove-LocalGroup -Name "ITSupport"
```

# 🗁 User Account Audit

Generate a report of local Windows accounts.

```powershell
$users = Get-LocalUser

$report = foreach ($user in $users) {
    [PSCustomObject]@{
        Username = $user.Name
        Enabled = $user.Enabled
        LastLogon = $user.LastLogon
        PasswordRequired = $user.PasswordRequired
        PasswordExpires = $user.PasswordExpires
        Description = $user.Description
    }
}

$report | Format-Table -AutoSize
```

**Export the account report:**

```powershell
$report |
    Export-Csv `
        -Path ".\local-users.csv" `
        -NoTypeInformation
```

# 🗁 Windows Services Management

Windows services are background processes that provide operating system and application functionality.

Use `Get-Service` to inspect services.

**List all services:**

```powershell
Get-Service
```

**Get a specific service:**

```powershell
Get-Service -Name "Spooler"
```

**Find running services:**

```powershell
Get-Service |
    Where-Object {
        $_.Status -eq "Running"
    }
```

**Find stopped services:**

```powershell
Get-Service |
    Where-Object {
        $_.Status -eq "Stopped"
    }
```

**Find services by name:**

```powershell
Get-Service -Name "*SQL*"
```

**Find services by display name:**

```powershell
Get-Service |
    Where-Object {
        $_.DisplayName -like "*Windows Update*"
    }
```

**Start a service:**

```powershell
Start-Service -Name "Spooler"
```

**Stop a service:**

```powershell
Stop-Service -Name "Spooler"
```

**Restart a service:**

```powershell
Restart-Service -Name "Spooler"
```

**Stop a service without confirmation:**

```powershell
Stop-Service -Name "Spooler" -Force
```

**Get detailed service configuration:**

```powershell
Get-CimInstance Win32_Service |
    Where-Object {
        $_.Name -eq "Spooler"
    } |
    Select-Object Name, DisplayName, State,
        StartMode, StartName, PathName
```

# 🗁 Service Startup Configuration

Windows services support several startup modes.

| Startup Type | Description |
|---|---|
| Automatic | Starts automatically during system startup |
| Automatic (Delayed Start) | Starts automatically after other startup services |
| Manual | Starts when requested or triggered |
| Disabled | Cannot be started until reconfigured |

**Set a service to automatic startup:**

```powershell
Set-Service -Name "Spooler" -StartupType Automatic
```

**Set a service to manual startup:**

```powershell
Set-Service -Name "Spooler" -StartupType Manual
```

**Disable a service:**

```powershell
Set-Service -Name "ExampleService" -StartupType Disabled
```

**Enable a previously disabled service:**

```powershell
Set-Service -Name "ExampleService" -StartupType Manual
```

**Set a service to automatic delayed start:**

```powershell
sc.exe config ExampleService start= delayed-auto
```

The `sc.exe` utility requires a space after `start=`.

# 🗁 Service Monitoring

Monitor service status and detect unexpected service failures.

**Check whether a service is running:**

```powershell
$service = Get-Service -Name "Spooler"

if ($service.Status -eq "Running") {
    Write-Output "Print Spooler is running."
}
else {
    Write-Output "Print Spooler is not running."
}
```

**Start a service if it is stopped:**

```powershell
$service = Get-Service -Name "Spooler"

if ($service.Status -ne "Running") {
    Start-Service -Name "Spooler"
}
```

**Monitor multiple services:**

```powershell
$serviceNames = @(
    "Spooler"
    "W32Time"
    "EventLog"
)

$report = foreach ($name in $serviceNames) {
    $service = Get-Service -Name $name -ErrorAction SilentlyContinue

    [PSCustomObject]@{
        ServiceName = $name
        Status = if ($service) {
            $service.Status
        }
        else {
            "Not Found"
        }
    }
}

$report | Format-Table -AutoSize
```

# 🗁 Windows Process Management

Processes represent running programs and services.

Use `Get-Process` to inspect processes.

**List running processes:**

```powershell
Get-Process
```

**Get a specific process:**

```powershell
Get-Process -Name "notepad"
```

**Find processes by name:**

```powershell
Get-Process -Name "chrome", "firefox"
```

**Find processes using the most memory:**

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 10 Name, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

**Find processes using the most CPU time:**

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

**Stop a process by name:**

```powershell
Stop-Process -Name "notepad"
```

**Stop a process by ID:**

```powershell
Stop-Process -Id 1234
```

**Forcefully stop a process:**

```powershell
Stop-Process -Name "notepad" -Force
```

**Start a new process:**

```powershell
Start-Process -FilePath "notepad.exe"
```

**Start a process with administrator privileges:**

```powershell
Start-Process `
    -FilePath "powershell.exe" `
    -Verb RunAs
```

# 🗁 Process Monitoring

Create a report showing CPU and memory consumption.

```powershell
$report = Get-Process |
    Select-Object Name, Id,
        @{Name = "CPUSeconds"; Expression = {
            [math]::Round($_.CPU, 2)
        }},
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }} |
    Sort-Object MemoryMB -Descending

$report | Format-Table -AutoSize
```

**Export process information:**

```powershell
$report |
    Export-Csv `
        -Path ".\process-report.csv" `
        -NoTypeInformation
```

CPU time represents accumulated processor time, not instantaneous CPU utilization.

# 🗁 Disk and Storage Management

PowerShell provides storage-management commands for inspecting physical disks, partitions, and volumes.

**List physical disks:**

```powershell
Get-Disk
```

**Get disk details:**

```powershell
Get-Disk |
    Select-Object Number, FriendlyName,
        OperationalStatus, PartitionStyle, Size
```

**List partitions:**

```powershell
Get-Partition
```

**List volumes:**

```powershell
Get-Volume
```

**Get selected volume information:**

```powershell
Get-Volume |
    Select-Object DriveLetter, FileSystem,
        FileSystemLabel, HealthStatus, Size, SizeRemaining
```

**Get logical disk information using CIM:**

```powershell
Get-CimInstance Win32_LogicalDisk |
    Select-Object DeviceID, DriveType, FileSystem,
        Size, FreeSpace
```

**Calculate disk usage:**

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{Name = "TotalGB"; Expression = {
            [math]::Round($_.Size / 1GB, 2)
        }},
        @{Name = "FreeGB"; Expression = {
            [math]::Round($_.FreeSpace / 1GB, 2)
        }},
        @{Name = "UsedPercent"; Expression = {
            [math]::Round(
                (($_.Size - $_.FreeSpace) / $_.Size) * 100,
                2
            )
        }}
```

# 🗁 Disk Space Monitoring

Generate a disk usage report.

```powershell
$disks = Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3"

$report = foreach ($disk in $disks) {
    $usedSpace = $disk.Size - $disk.FreeSpace

    [PSCustomObject]@{
        Drive = $disk.DeviceID
        TotalGB = [math]::Round($disk.Size / 1GB, 2)
        UsedGB = [math]::Round($usedSpace / 1GB, 2)
        FreeGB = [math]::Round($disk.FreeSpace / 1GB, 2)
        UsedPercent = [math]::Round(
            ($usedSpace / $disk.Size) * 100,
            2
        )
    }
}

$report | Format-Table -AutoSize
```

**Identify drives with low free space:**

```powershell
$threshold = 15

Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Where-Object {
        ($_.FreeSpace / $_.Size) * 100 -lt $threshold
    } |
    Select-Object DeviceID,
        @{Name = "FreePercent"; Expression = {
            [math]::Round(($_.FreeSpace / $_.Size) * 100, 2)
        }}
```

# 🗁 Storage Operations

The Storage module supports disk and volume administration.

**Initialize a disk:**

```powershell
Initialize-Disk -Number 1 -PartitionStyle GPT
```

**Create a partition:**

```powershell
New-Partition `
    -DiskNumber 1 `
    -UseMaximumSize `
    -AssignDriveLetter
```

**Format a partition:**

```powershell
Format-Volume `
    -DriveLetter E `
    -FileSystem NTFS `
    -NewFileSystemLabel "Data"
```

**Resize a partition:**

```powershell
Resize-Partition `
    -DriveLetter E `
    -Size 100GB
```

**Get partition details:**

```powershell
Get-Partition -DriveLetter E
```

Disk initialization, partition creation, and formatting can destroy existing data. Verify the disk number and target partition before performing storage operations.

# 🗁 Windows Event Logs

Windows Event Logs record system, security, application, and service events.

Use `Get-WinEvent` to retrieve event log entries.

**List available event logs:**

```powershell
Get-WinEvent -ListLog *
```

**Get recent System events:**

```powershell
Get-WinEvent -LogName System -MaxEvents 20
```

**Get recent Application events:**

```powershell
Get-WinEvent -LogName Application -MaxEvents 20
```

**Get recent Security events:**

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
```

Access to some logs, particularly Security, may require administrative permissions.

**Display selected event properties:**

```powershell
Get-WinEvent -LogName System -MaxEvents 20 |
    Select-Object TimeCreated, Id, LevelDisplayName,
        ProviderName, Message
```

# 🗁 Filter Event Logs

Use `Get-WinEvent` with filtering parameters to retrieve specific events.

**Get error events:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "System"
    Level = 2
} -MaxEvents 20
```

**Get warning events:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "System"
    Level = 3
} -MaxEvents 20
```

**Get events from the last 24 hours:**

```powershell
$startTime = (Get-Date).AddHours(-24)

Get-WinEvent -FilterHashtable @{
    LogName = "System"
    StartTime = $startTime
}
```

**Find events from a specific provider:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "System"
    ProviderName = "Service Control Manager"
} -MaxEvents 30
```

**Find events by event ID:**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "System"
    Id = 7036
} -MaxEvents 20
```

**Export event information:**

```powershell
Get-WinEvent -LogName System -MaxEvents 100 |
    Select-Object TimeCreated, Id, LevelDisplayName,
        ProviderName, Message |
    Export-Csv ".\system-events.csv" -NoTypeInformation
```

# 🗁 Event Log Management

Use `Get-WinEvent` and `wevtutil.exe` to manage event logs.

**Get event log configuration:**

```powershell
Get-WinEvent -ListLog System |
    Select-Object LogName, IsEnabled, RecordCount,
        MaximumSizeInBytes
```

**Clear the System event log:**

```powershell
wevtutil.exe cl System
```

**Clear the Application event log:**

```powershell
wevtutil.exe cl Application
```

Clearing event logs removes diagnostic history. Preserve required logs before clearing them and follow organizational retention policies.

# 🗁 Windows Updates

Windows update management can be performed through Windows Update services, supported management interfaces, and PowerShell modules.

**Check the Windows Update service:**

```powershell
Get-Service -Name "wuauserv"
```

**Check the Background Intelligent Transfer Service:**

```powershell
Get-Service -Name "BITS"
```

**Inspect installed hotfixes:**

```powershell
Get-HotFix
```

**Get recent hotfixes:**

```powershell
Get-HotFix |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 10
```

**Get a specific hotfix:**

```powershell
Get-HotFix -Id "KB5034123"
```

**Install the PSWindowsUpdate module from PowerShell Gallery:**

```powershell
Install-Module PSWindowsUpdate -Scope CurrentUser
```

**Import the module:**

```powershell
Import-Module PSWindowsUpdate
```

**List available updates:**

```powershell
Get-WindowsUpdate
```

**Install available updates:**

```powershell
Install-WindowsUpdate -AcceptAll
```

**Install updates and automatically accept reboot requirements:**

```powershell
Install-WindowsUpdate -AcceptAll -AutoReboot
```

The `PSWindowsUpdate` module is a third-party PowerShell module. Its availability and supported operations depend on the Windows version and update infrastructure.

# 🗁 Installed Software Management

Windows application information can be collected through the Registry and CIM.

**List installed software from the Registry:**

```powershell
$paths = @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*"
    "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
)

Get-ItemProperty $paths -ErrorAction SilentlyContinue |
    Where-Object {
        $_.DisplayName
    } |
    Select-Object DisplayName, DisplayVersion, Publisher
```

**Get installed software using CIM:**

```powershell
Get-CimInstance Win32_Product |
    Select-Object Name, Version, Vendor
```

`Win32_Product` can trigger Windows Installer consistency checks and repairs. Avoid using it for routine software inventory. Registry-based inventory is generally preferable.

**Find a specific application:**

```powershell
$application = "Google Chrome"

Get-ItemProperty `
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" `
    -ErrorAction SilentlyContinue |
    Where-Object {
        $_.DisplayName -like "*$application*"
    }
```

**List installed applications using winget:**

```powershell
winget list
```

**Search for an application:**

```powershell
winget search "Visual Studio Code"
```

**Upgrade an application:**

```powershell
winget upgrade --id Microsoft.VisualStudioCode
```

**Upgrade all supported applications:**

```powershell
winget upgrade --all
```

# 🗁 Scheduled Tasks

Windows Task Scheduler runs programs and scripts automatically based on configured triggers.

Use the ScheduledTasks module to manage scheduled tasks.

**List scheduled tasks:**

```powershell
Get-ScheduledTask
```

**Get a specific task:**

```powershell
Get-ScheduledTask -TaskName "ExampleTask"
```

**Get scheduled task information:**

```powershell
Get-ScheduledTask |
    Select-Object TaskName, TaskPath, State
```

**Get task execution history information:**

```powershell
Get-ScheduledTaskInfo -TaskName "ExampleTask"
```

**Enable a scheduled task:**

```powershell
Enable-ScheduledTask -TaskName "ExampleTask"
```

**Disable a scheduled task:**

```powershell
Disable-ScheduledTask -TaskName "ExampleTask"
```

**Start a scheduled task:**

```powershell
Start-ScheduledTask -TaskName "ExampleTask"
```

**Stop a running task:**

```powershell
Stop-ScheduledTask -TaskName "ExampleTask"
```

**Unregister a scheduled task:**

```powershell
Unregister-ScheduledTask `
    -TaskName "ExampleTask" `
    -Confirm:$false
```

# 🗁 Create Scheduled Tasks

Use `New-ScheduledTaskAction`, `New-ScheduledTaskTrigger`, and `Register-ScheduledTask` to create scheduled tasks.

**Create a task that runs a PowerShell script daily:**

```powershell
$action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\Backup.ps1"'

$trigger = New-ScheduledTaskTrigger -Daily -At 2:00AM

Register-ScheduledTask `
    -TaskName "DailyBackup" `
    -Action $action `
    -Trigger $trigger `
    -Description "Daily backup task"
```

**Create a task that runs at system startup:**

```powershell
$action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\Startup.ps1"'

$trigger = New-ScheduledTaskTrigger -AtStartup

Register-ScheduledTask `
    -TaskName "StartupMaintenance" `
    -Action $action `
    -Trigger $trigger `
    -Description "Startup maintenance task"
```

**Create a task that runs every hour:**

```powershell
$action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument '-NoProfile -File "C:\Scripts\Monitor.ps1"'

$trigger = New-ScheduledTaskTrigger `
    -Once `
    -At (Get-Date).Date.AddHours(1) `
    -RepetitionInterval (New-TimeSpan -Hours 1) `
    -RepetitionDuration (New-TimeSpan -Days 1)

Register-ScheduledTask `
    -TaskName "HourlyMonitoring" `
    -Action $action `
    -Trigger $trigger `
    -Description "Hourly system monitoring"
```

# 🗁 Windows Firewall Administration

Windows Defender Firewall controls network traffic according to firewall profiles and rules.

**Get firewall profiles:**

```powershell
Get-NetFirewallProfile
```

**Check firewall status:**

```powershell
Get-NetFirewallProfile |
    Select-Object Name, Enabled
```

**Enable all firewall profiles:**

```powershell
Set-NetFirewallProfile `
    -Profile Domain, Private, Public `
    -Enabled True
```

**Get enabled firewall rules:**

```powershell
Get-NetFirewallRule |
    Where-Object {
        $_.Enabled -eq "True"
    }
```

**Find rules for Remote Desktop:**

```powershell
Get-NetFirewallRule -DisplayGroup "Remote Desktop"
```

**Enable Remote Desktop firewall rules:**

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

**Disable a specific firewall rule:**

```powershell
Disable-NetFirewallRule -DisplayName "Example Rule"
```

# 🗁 Network Configuration

Network administration includes inspecting adapters, IP addresses, DNS servers, gateways, and connectivity.

**Get complete network configuration:**

```powershell
Get-NetIPConfiguration
```

**Get network adapters:**

```powershell
Get-NetAdapter
```

**Get IPv4 addresses:**

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

**Get DNS configuration:**

```powershell
Get-DnsClientServerAddress
```

**Test internet connectivity:**

```powershell
Test-NetConnection google.com -Port 443
```

**Get routing information:**

```powershell
Get-NetRoute -AddressFamily IPv4
```

**Get TCP connections:**

```powershell
Get-NetTCPConnection
```

For detailed networking commands, see [PowerShell Networking](08-networking.md).

# 🗁 Remote Computer Administration

PowerShell can administer remote Windows computers through CIM and PowerShell Remoting.

**Get remote computer information using CIM:**

```powershell
Get-CimInstance `
    -ClassName Win32_OperatingSystem `
    -ComputerName "OFFICE-PC-01"
```

**Get remote computer processor information:**

```powershell
Get-CimInstance `
    -ClassName Win32_Processor `
    -ComputerName "OFFICE-PC-01"
```

**Get remote services:**

```powershell
Get-Service -ComputerName "OFFICE-PC-01"
```

**Get remote processes using CIM:**

```powershell
Get-CimInstance `
    -ClassName Win32_Process `
    -ComputerName "OFFICE-PC-01" |
    Select-Object Name, ProcessId
```

Some legacy commands, including `Get-Service -ComputerName`, are available in Windows PowerShell 5.1 but not in the same form in PowerShell 7. CIM-based administration and PowerShell Remoting are suitable alternatives.

# 🗁 PowerShell Remoting

PowerShell Remoting allows administrators to execute commands on remote Windows computers.

**Check whether remoting is enabled:**

```powershell
Test-WSMan -ComputerName "OFFICE-PC-01"
```

**Enable PowerShell Remoting on a computer:**

```powershell
Enable-PSRemoting -Force
```

**Create a remote session:**

```powershell
$session = New-PSSession -ComputerName "OFFICE-PC-01"
```

**Execute a remote command:**

```powershell
Invoke-Command `
    -ComputerName "OFFICE-PC-01" `
    -ScriptBlock {
        Get-ComputerInfo |
            Select-Object CsName, WindowsProductName
    }
```

**Execute a command using an existing session:**

```powershell
Invoke-Command `
    -Session $session `
    -ScriptBlock {
        Get-Service
    }
```

**Enter an interactive remote session:**

```powershell
Enter-PSSession -Session $session
```

**Exit an interactive session:**

```powershell
Exit-PSSession
```

**Remove a remote session:**

```powershell
Remove-PSSession -Session $session
```

# 🗁 Remote Administration with Credentials

Use `Get-Credential` to securely request credentials.

**Create a credential object:**

```powershell
$credential = Get-Credential
```

**Execute a remote command with credentials:**

```powershell
Invoke-Command `
    -ComputerName "OFFICE-PC-01" `
    -Credential $credential `
    -ScriptBlock {
        Get-Service
    }
```

**Create a remote session with credentials:**

```powershell
$session = New-PSSession `
    -ComputerName "OFFICE-PC-01" `
    -Credential $credential
```

Avoid storing passwords as plaintext strings in scripts. Use appropriate credential-management and authentication mechanisms.

# 🗁 Remote Computer Inventory

Collect hardware and operating system information from multiple computers.

```powershell
$computers = @(
    "OFFICE-PC-01"
    "OFFICE-PC-02"
    "OFFICE-PC-03"
)

$report = foreach ($computer in $computers) {
    try {
        $system = Get-CimInstance `
            -ClassName Win32_ComputerSystem `
            -ComputerName $computer `
            -ErrorAction Stop

        $os = Get-CimInstance `
            -ClassName Win32_OperatingSystem `
            -ComputerName $computer `
            -ErrorAction Stop

        [PSCustomObject]@{
            ComputerName = $computer
            Manufacturer = $system.Manufacturer
            Model = $system.Model
            OperatingSystem = $os.Caption
            Version = $os.Version
            Status = "Success"
        }
    }
    catch {
        [PSCustomObject]@{
            ComputerName = $computer
            Manufacturer = $null
            Model = $null
            OperatingSystem = $null
            Version = $null
            Status = "Failed: $($_.Exception.Message)"
        }
    }
}

$report | Format-Table -AutoSize
```

**Export the inventory report:**

```powershell
$report |
    Export-Csv `
        -Path ".\computer-inventory.csv" `
        -NoTypeInformation
```

# 🗁 System Performance Monitoring

Windows exposes performance information through CIM, performance counters, and PowerShell commands.

**Get processor information:**

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, LoadPercentage
```

**Get memory information:**

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object TotalVisibleMemorySize, FreePhysicalMemory
```

**Calculate memory usage:**

```powershell
$os = Get-CimInstance Win32_OperatingSystem

$totalMemory = $os.TotalVisibleMemorySize
$freeMemory = $os.FreePhysicalMemory
$usedMemory = $totalMemory - $freeMemory

[PSCustomObject]@{
    TotalGB = [math]::Round($totalMemory / 1MB, 2)
    UsedGB = [math]::Round($usedMemory / 1MB, 2)
    FreeGB = [math]::Round($freeMemory / 1MB, 2)
    UsedPercent = [math]::Round(
        ($usedMemory / $totalMemory) * 100,
        2
    )
}
```

**Get performance counter information:**

```powershell
Get-Counter '\Processor(_Total)\% Processor Time'
```

**Get memory performance counters:**

```powershell
Get-Counter '\Memory\Available MBytes'
```

**Collect performance samples:**

```powershell
Get-Counter `
    -Counter '\Processor(_Total)\% Processor Time' `
    -SampleInterval 2 `
    -MaxSamples 5
```

Performance counter names can vary by Windows language and configuration.

# 🗁 System Health Report

Generate a basic health report containing operating system, uptime, memory, and disk information.

```powershell
$computer = Get-CimInstance Win32_ComputerSystem
$os = Get-CimInstance Win32_OperatingSystem

$uptime = (Get-Date) - $os.LastBootUpTime

$totalMemory = $os.TotalVisibleMemorySize
$freeMemory = $os.FreePhysicalMemory
$usedMemory = $totalMemory - $freeMemory

$diskInformation = Get-CimInstance Win32_LogicalDisk `
    -Filter "DriveType=3"

$diskReport = foreach ($disk in $diskInformation) {
    [PSCustomObject]@{
        Drive = $disk.DeviceID
        TotalGB = [math]::Round($disk.Size / 1GB, 2)
        FreeGB = [math]::Round($disk.FreeSpace / 1GB, 2)
        FreePercent = [math]::Round(
            ($disk.FreeSpace / $disk.Size) * 100,
            2
        )
    }
}

$healthReport = [PSCustomObject]@{
    ComputerName = $computer.Name
    OperatingSystem = $os.Caption
    LastBootTime = $os.LastBootUpTime
    UptimeDays = $uptime.Days
    TotalMemoryGB = [math]::Round($totalMemory / 1MB, 2)
    UsedMemoryGB = [math]::Round($usedMemory / 1MB, 2)
    FreeMemoryGB = [math]::Round($freeMemory / 1MB, 2)
}

$healthReport | Format-List

Write-Output "Disk Information:"
$diskReport | Format-Table -AutoSize
```

# 🗁 System Maintenance

PowerShell can automate common maintenance operations.

**Check Windows system file integrity:**

```powershell
sfc.exe /verifyonly
```

**Repair Windows system files:**

```powershell
sfc.exe /scannow
```

**Check the Windows component store:**

```powershell
DISM.exe /Online /Cleanup-Image /CheckHealth
```

**Scan the component store:**

```powershell
DISM.exe /Online /Cleanup-Image /ScanHealth
```

**Repair the component store:**

```powershell
DISM.exe /Online /Cleanup-Image /RestoreHealth
```

**Check a disk volume:**

```powershell
chkdsk.exe C:
```

**Scan a volume for filesystem errors:**

```powershell
Repair-Volume -DriveLetter C -Scan
```

**Perform an online filesystem scan:**

```powershell
Repair-Volume -DriveLetter C -Scan -SpotFix
```

Filesystem repair operations may require a maintenance window or restart, depending on the volume state and operation.

# 🗁 Temporary File Cleanup

Temporary files can accumulate over time and consume disk space.

**Get the current user's temporary directory:**

```powershell
$env:TEMP
```

**List temporary files:**

```powershell
Get-ChildItem $env:TEMP -Force
```

**Calculate temporary directory size:**

```powershell
$size = (
    Get-ChildItem $env:TEMP -File -Recurse -Force `
        -ErrorAction SilentlyContinue |
        Measure-Object -Property Length -Sum
).Sum

"{0:N2} MB" -f ($size / 1MB)
```

**Remove old temporary files:**

```powershell
$cutoffDate = (Get-Date).AddDays(-7)

Get-ChildItem $env:TEMP -File -Recurse -Force |
    Where-Object {
        $_.LastWriteTime -lt $cutoffDate
    } |
    Remove-Item -Force -ErrorAction SilentlyContinue
```

**Remove empty temporary directories:**

```powershell
Get-ChildItem $env:TEMP -Directory -Recurse -Force |
    Sort-Object FullName -Descending |
    Where-Object {
        -not (Get-ChildItem $_.FullName -Force)
    } |
    Remove-Item -Force -ErrorAction SilentlyContinue
```

Do not indiscriminately delete files from active application directories or shared system locations. Some temporary files may be in use.

# 🗁 Security Information

PowerShell can retrieve useful information about Windows security configuration.

**Get the current user identity:**

```powershell
[Security.Principal.WindowsIdentity]::GetCurrent()
```

**Get group membership information:**

```powershell
whoami.exe /groups
```

**Get Windows Defender status:**

```powershell
Get-MpComputerStatus
```

**Get Windows Defender preferences:**

```powershell
Get-MpPreference
```

**Start a quick antivirus scan:**

```powershell
Start-MpScan -ScanType QuickScan
```

**Start a full antivirus scan:**

```powershell
Start-MpScan -ScanType FullScan
```

**Update Windows Defender security intelligence:**

```powershell
Update-MpSignature
```

The Microsoft Defender cmdlets require the appropriate Windows security components and permissions.

# 🗁 Windows System Configuration

The `Get-CimInstance` cmdlet provides access to many Windows configuration classes.

**Get installed operating system information:**

```powershell
Get-CimInstance Win32_OperatingSystem
```

**Get system startup configuration:**

```powershell
Get-CimInstance Win32_StartupCommand |
    Select-Object Name, Command, Location, User
```

**Get BIOS information:**

```powershell
Get-CimInstance Win32_BIOS
```

**Get Windows services configuration:**

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode, StartName
```

**Get Windows shares:**

```powershell
Get-SmbShare
```

**Get mapped network drives:**

```powershell
Get-SmbMapping
```

**Get local printers:**

```powershell
Get-Printer
```

# 🗁 Practical Example: Complete System Inventory

Collect operating system, processor, memory, disk, and network information.

```powershell
$computer = Get-CimInstance Win32_ComputerSystem
$os = Get-CimInstance Win32_OperatingSystem
$processor = Get-CimInstance Win32_Processor

$totalRAM = (
    Get-CimInstance Win32_PhysicalMemory |
        Measure-Object Capacity -Sum
).Sum

$diskReport = Get-CimInstance Win32_LogicalDisk `
    -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{Name = "TotalGB"; Expression = {
            [math]::Round($_.Size / 1GB, 2)
        }},
        @{Name = "FreeGB"; Expression = {
            [math]::Round($_.FreeSpace / 1GB, 2)
        }}

$networkReport = Get-NetAdapter |
    Select-Object Name, Status, MacAddress, LinkSpeed

$inventory = [PSCustomObject]@{
    ComputerName = $computer.Name
    Manufacturer = $computer.Manufacturer
    Model = $computer.Model
    OperatingSystem = $os.Caption
    Version = $os.Version
    Architecture = $os.OSArchitecture
    Processor = $processor.Name -join ", "
    ProcessorCores = (
        $processor |
            Measure-Object NumberOfCores -Sum
    ).Sum
    TotalRAMGB = [math]::Round($totalRAM / 1GB, 2)
    LastBootTime = $os.LastBootUpTime
}

$inventory | Format-List

Write-Output "Disk Information:"
$diskReport | Format-Table -AutoSize

Write-Output "Network Adapters:"
$networkReport | Format-Table -AutoSize
```

# 🗁 Practical Example: Automated Service Health Check

Check important Windows services and generate a status report.

```powershell
$requiredServices = @(
    "EventLog"
    "Spooler"
    "W32Time"
    "BITS"
)

$report = foreach ($serviceName in $requiredServices) {
    $service = Get-Service `
        -Name $serviceName `
        -ErrorAction SilentlyContinue

    if ($service) {
        [PSCustomObject]@{
            ServiceName = $serviceName
            DisplayName = $service.DisplayName
            Status = $service.Status
            Result = if ($service.Status -eq "Running") {
                "Healthy"
            }
            else {
                "Requires Attention"
            }
        }
    }
    else {
        [PSCustomObject]@{
            ServiceName = $serviceName
            DisplayName = "Unknown"
            Status = "Not Found"
            Result = "Requires Attention"
        }
    }
}

$report | Format-Table -AutoSize

$report |
    Export-Csv `
        -Path ".\service-health-report.csv" `
        -NoTypeInformation
```

# 🗁 Practical Example: Automated Disk Monitoring

Monitor free disk space and identify volumes requiring attention.

```powershell
$minimumFreePercent = 15

$report = foreach ($disk in Get-CimInstance Win32_LogicalDisk `
    -Filter "DriveType=3") {

    $freePercent = ($disk.FreeSpace / $disk.Size) * 100

    [PSCustomObject]@{
        Drive = $disk.DeviceID
        TotalGB = [math]::Round($disk.Size / 1GB, 2)
        FreeGB = [math]::Round($disk.FreeSpace / 1GB, 2)
        FreePercent = [math]::Round($freePercent, 2)
        Status = if ($freePercent -lt $minimumFreePercent) {
            "Low Disk Space"
        }
        else {
            "Healthy"
        }
    }
}

$report | Format-Table -AutoSize

$report |
    Where-Object {
        $_.Status -eq "Low Disk Space"
    }
```

# 🗁 Practical Example: Automated Maintenance Report

Combine service, disk, and uptime information into a single report.

```powershell
$computerName = $env:COMPUTERNAME

$os = Get-CimInstance Win32_OperatingSystem

$uptime = (Get-Date) - $os.LastBootUpTime

$services = @(
    "EventLog"
    "Spooler"
    "W32Time"
)

$serviceReport = foreach ($name in $services) {
    $service = Get-Service -Name $name -ErrorAction SilentlyContinue

    [PSCustomObject]@{
        Service = $name
        Status = if ($service) {
            $service.Status
        }
        else {
            "Not Found"
        }
    }
}

$diskReport = Get-CimInstance Win32_LogicalDisk `
    -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{Name = "FreeGB"; Expression = {
            [math]::Round($_.FreeSpace / 1GB, 2)
        }},
        @{Name = "FreePercent"; Expression = {
            [math]::Round(
                ($_.FreeSpace / $_.Size) * 100,
                2
            )
        }}

$maintenanceReport = [PSCustomObject]@{
    ComputerName = $computerName
    ReportDate = Get-Date
    OperatingSystem = $os.Caption
    LastBootTime = $os.LastBootUpTime
    UptimeDays = $uptime.Days
    ServiceCount = $serviceReport.Count
    RunningServices = (
        $serviceReport |
            Where-Object Status -eq "Running"
    ).Count
    StoppedServices = (
        $serviceReport |
            Where-Object Status -eq "Stopped"
    ).Count
}

$maintenanceReport | Format-List

Write-Output "Service Status:"
$serviceReport | Format-Table -AutoSize

Write-Output "Disk Status:"
$diskReport | Format-Table -AutoSize

$maintenanceReport |
    Export-Csv ".\maintenance-summary.csv" -NoTypeInformation

$serviceReport |
    Export-Csv ".\maintenance-services.csv" -NoTypeInformation

$diskReport |
    Export-Csv ".\maintenance-disks.csv" -NoTypeInformation
```

# 🗁 System Administration Workflow

A consistent administration workflow helps maintain reliable and secure Windows systems.

```mermaid
flowchart TD
    A["Start System Administration"] --> B["Collect System Information"]
    B --> C["Inspect Hardware and Storage"]
    C --> D["Check Services and Processes"]
    D --> E["Review Event Logs"]
    E --> F["Inspect Network and Security"]
    F --> G["Identify Issues"]
    G --> H{"Issues Found?"}
    H -->|Yes| I["Apply Corrective Actions"]
    I --> J["Verify System Status"]
    H -->|No| K["Generate Health Report"]
    J --> K
    K --> L["Record Maintenance Results"]
    L --> M["End"]
```

Recommended administration sequence:

1. Collect operating system and hardware information.
2. Check system uptime and resource utilization.
3. Inspect storage capacity and filesystem health.
4. Review critical services and processes.
5. Examine system and application event logs.
6. Check network connectivity and configuration.
7. Review firewall and endpoint security status.
8. Identify required updates and maintenance.
9. Apply approved corrective actions.
10. Verify the resulting system state.
11. Generate and retain an administration report.

# 🗁 System Administration Command Reference

| Command | Purpose |
|---|---|
| `Get-ComputerInfo` | Retrieves detailed computer information |
| `Get-CimInstance` | Retrieves CIM/WMI information |
| `Rename-Computer` | Changes the computer name |
| `Restart-Computer` | Restarts a computer |
| `Stop-Computer` | Shuts down a computer |
| `Get-LocalUser` | Lists local user accounts |
| `New-LocalUser` | Creates a local user |
| `Set-LocalUser` | Modifies a local user |
| `Enable-LocalUser` | Enables a local user |
| `Disable-LocalUser` | Disables a local user |
| `Remove-LocalUser` | Removes a local user |
| `Get-LocalGroup` | Lists local groups |
| `Get-LocalGroupMember` | Lists group members |
| `Add-LocalGroupMember` | Adds a group member |
| `Remove-LocalGroupMember` | Removes a group member |
| `Get-Service` | Retrieves Windows services |
| `Start-Service` | Starts a service |
| `Stop-Service` | Stops a service |
| `Restart-Service` | Restarts a service |
| `Set-Service` | Changes service configuration |
| `Get-Process` | Lists running processes |
| `Start-Process` | Starts a process |
| `Stop-Process` | Stops a process |
| `Get-Disk` | Lists physical disks |
| `Get-Partition` | Lists disk partitions |
| `Get-Volume` | Lists storage volumes |
| `Get-WinEvent` | Retrieves Windows event logs |
| `Get-HotFix` | Lists installed hotfixes |
| `Get-ScheduledTask` | Lists scheduled tasks |
| `Register-ScheduledTask` | Registers a scheduled task |
| `Get-NetAdapter` | Lists network adapters |
| `Get-NetIPConfiguration` | Retrieves network configuration |
| `Get-NetFirewallProfile` | Retrieves firewall profiles |
| `Get-MpComputerStatus` | Retrieves Microsoft Defender status |
| `Get-PSSession` | Lists PowerShell sessions |
| `New-PSSession` | Creates a remote PowerShell session |
| `Invoke-Command` | Executes commands remotely |
| `Test-WSMan` | Tests WinRM connectivity |

# 🗁 Best Practices

* Use elevated PowerShell sessions only when administrative privileges are required.
* Use CIM cmdlets instead of deprecated WMI cmdlets.
* Prefer `Get-CimInstance` over legacy `Get-WmiObject`.
* Use structured objects rather than parsing formatted console output.
* Validate system configuration before modifying it.
* Use `-WhatIf` and `-Confirm` when supported for potentially destructive operations.
* Handle errors with `try`, `catch`, and appropriate error-action settings.
* Avoid hardcoding passwords or sensitive credentials.
* Use least-privilege access for administrative accounts.
* Monitor system resources, disk space, and service health regularly.
* Preserve event logs and maintenance records according to organizational policies.
* Back up important configuration before changing system settings.
* Test scripts in a controlled environment before production deployment.
* Use PowerShell Remoting for repeatable remote administration.
* Avoid unnecessary forced process termination or service shutdowns.
* Document configuration changes and corrective actions.
* Use version control to maintain administrative scripts.
* Export reports in structured formats such as CSV or JSON.
* Verify that scheduled tasks and automated scripts execute successfully.
* Review security settings and installed updates regularly.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell Files and Directories](./06-files-and-directories.md)
* [PowerShell Processes and Services](./07-processes-and-services.md)
* [PowerShell Networking](./08-networking.md)
* [PowerShell Registry](./09-registry.md)
