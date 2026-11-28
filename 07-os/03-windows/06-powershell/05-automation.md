# PowerShell Automation

PowerShell automation uses scripts, cmdlets, scheduled tasks, and modules to perform administrative operations with minimal manual intervention.

It helps administrators manage Windows systems consistently, reduce repetitive work, and execute tasks across multiple computers.

# 🗁 Automation Use Cases

Common PowerShell automation tasks include:

* Monitoring Windows services.
* Managing user accounts and groups.
* Collecting system information.
* Managing files and directories.
* Monitoring disk space.
* Managing network configuration.
* Creating backups and reports.
* Installing and updating software.
* Managing scheduled maintenance.
* Automating remote administration.

# 🗁 Automating File Management

PowerShell can automate file and directory operations.

Create a directory:

```powershell
New-Item -ItemType Directory -Path "C:\Backup" -Force
```

Copy files:

```powershell
Copy-Item -Path "C:\Data\*" -Destination "C:\Backup" -Recurse -Force
```

Move files:

```powershell
Move-Item -Path "C:\Temp\*.log" -Destination "C:\Logs"
```

Delete old temporary files:

```powershell
$folder = "C:\Temp"

Get-ChildItem -Path $folder -File |
    Where-Object LastWriteTime -lt (Get-Date).AddDays(-7) |
    Remove-Item -Force
```

# 🗁 Automating Service Management

PowerShell can monitor and control Windows services.

List running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running"
```

Check a specific service:

```powershell
Get-Service -Name Spooler
```

Start a service:

```powershell
Start-Service -Name Spooler
```

Stop a service:

```powershell
Stop-Service -Name Spooler
```

Restart a service:

```powershell
Restart-Service -Name Spooler
```

Automated service monitoring:

```powershell
$serviceName = "Spooler"

$service = Get-Service -Name $serviceName

if ($service.Status -ne "Running") {
    Start-Service -Name $serviceName

    Write-Output "$serviceName started"
}
else {
    Write-Output "$serviceName is already running"
}
```

# 🗁 Automating Disk Space Monitoring

PowerShell can collect storage information and identify low disk space.

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{
            Name = "TotalGB"
            Expression = {
                [math]::Round($_.Size / 1GB, 2)
            }
        },
        @{
            Name = "FreeGB"
            Expression = {
                [math]::Round($_.FreeSpace / 1GB, 2)
            }
        },
        @{
            Name = "FreePercentage"
            Expression = {
                [math]::Round(($_.FreeSpace / $_.Size) * 100, 2)
            }
        }
```

Generate a warning when free space falls below 15 percent:

```powershell
$threshold = 15

$disks = Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3"

foreach ($disk in $disks) {
    $freePercentage = ($disk.FreeSpace / $disk.Size) * 100

    if ($freePercentage -lt $threshold) {
        Write-Warning "$($disk.DeviceID) has low disk space"
    }
}
```

# 🗁 Automating User Management

PowerShell can manage local Windows user accounts.

List local users:

```powershell
Get-LocalUser
```

Create a local user:

```powershell
$password = Read-Host "Enter password" -AsSecureString

New-LocalUser `
    -Name "SupportUser" `
    -Password $password `
    -FullName "Support User" `
    -Description "Support account"
```

Disable a user:

```powershell
Disable-LocalUser -Name "SupportUser"
```

Enable a user:

```powershell
Enable-LocalUser -Name "SupportUser"
```

Remove a user:

```powershell
Remove-LocalUser -Name "SupportUser"
```

These commands generally require administrative privileges.

# 🗁 Automating System Information Collection

Collect system information automatically.

```powershell
$computer = Get-CimInstance Win32_ComputerSystem

$operatingSystem = Get-CimInstance Win32_OperatingSystem

$processor = Get-CimInstance Win32_Processor

$report = [PSCustomObject]@{
    ComputerName = $computer.Name
    Manufacturer = $computer.Manufacturer
    Model = $computer.Model
    OperatingSystem = $operatingSystem.Caption
    Version = $operatingSystem.Version
    Processor = $processor.Name
    TotalRAMGB = [math]::Round($computer.TotalPhysicalMemory / 1GB, 2)
}

$report | Format-List
```

Export the report:

```powershell
$report |
    Export-Csv "C:\Reports\system-info.csv" -NoTypeInformation
```

# 🗁 Automating Software Management

PowerShell can automate software installation and package management.

Check available package providers:

```powershell
Get-PackageProvider
```

List installed packages:

```powershell
Get-Package
```

Install software using Windows Package Manager:

```powershell
winget install --id Mozilla.Firefox --exact
```

Upgrade a package:

```powershell
winget upgrade --id Mozilla.Firefox --exact
```

Upgrade all eligible packages:

```powershell
winget upgrade --all
```

Package availability and installation behavior depend on the package source and system configuration.

# 🗁 Automating Windows Updates

Windows Update can be managed through Windows administration tools and supported PowerShell modules.

Inspect available Windows Update-related modules:

```powershell
Get-Module -ListAvailable *WindowsUpdate*
```

Install the PSWindowsUpdate module when its repository and installation policy permit:

```powershell
Install-Module -Name PSWindowsUpdate -Scope AllUsers
```

Import the module:

```powershell
Import-Module PSWindowsUpdate
```

List available updates:

```powershell
Get-WindowsUpdate
```

Install available updates:

```powershell
Install-WindowsUpdate -AcceptAll
```

Update installation may require a restart and should be coordinated with maintenance windows.

# 🗁 Automating Network Configuration

PowerShell can collect network configuration information.

List network adapters:

```powershell
Get-NetAdapter
```

Display IP configuration:

```powershell
Get-NetIPConfiguration
```

Display IP addresses:

```powershell
Get-NetIPAddress
```

Test network connectivity:

```powershell
Test-Connection -ComputerName 8.8.8.8 -Count 4
```

Check a TCP port:

```powershell
Test-NetConnection -ComputerName example.com -Port 443
```

# 🗁 Automating Remote Administration

PowerShell Remoting allows administrators to execute commands on remote Windows computers.

Check remoting availability:

```powershell
Test-WSMan -ComputerName SERVER01
```

Create a remote session:

```powershell
$session = New-PSSession -ComputerName SERVER01
```

Execute a remote command:

```powershell
Invoke-Command -Session $session -ScriptBlock {
    Get-Service
}
```

Execute commands on multiple computers:

```powershell
$servers = @(
    "SERVER01",
    "SERVER02",
    "SERVER03"
)

Invoke-Command -ComputerName $servers -ScriptBlock {
    Get-CimInstance Win32_OperatingSystem |
        Select-Object CSName, Caption, Version
}
```

Close a remote session:

```powershell
Remove-PSSession -Session $session
```

Remote administration requires appropriate permissions, network connectivity, and configured remoting endpoints.

# 🗁 Scheduled Automation

Windows Task Scheduler can execute PowerShell scripts automatically.

Create a scheduled task action:

```powershell
$action = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument "-NoProfile -File C:\Scripts\backup.ps1"
```

Create a daily trigger:

```powershell
$trigger = New-ScheduledTaskTrigger -Daily -At 2:00AM
```

Register the scheduled task:

```powershell
Register-ScheduledTask `
    -TaskName "DailyBackup" `
    -Action $action `
    -Trigger $trigger `
    -Description "Runs the daily backup script"
```

Inspect the task:

```powershell
Get-ScheduledTask -TaskName "DailyBackup"
```

Run the task manually:

```powershell
Start-ScheduledTask -TaskName "DailyBackup"
```

Remove the task:

```powershell
Unregister-ScheduledTask -TaskName "DailyBackup" -Confirm:$false
```

# 🗁 Scheduled Task Execution with Task Scheduler

The `Register-ScheduledTask` cmdlet supports additional configuration.

Run a task at system startup:

```powershell
$trigger = New-ScheduledTaskTrigger -AtStartup
```

Run a task when a user logs on:

```powershell
$trigger = New-ScheduledTaskTrigger -AtLogOn
```

Configure the task to run with elevated privileges:

```powershell
$principal = New-ScheduledTaskPrincipal `
    -UserId "SYSTEM" `
    -LogonType ServiceAccount `
    -RunLevel Highest
```

Register with the principal:

```powershell
Register-ScheduledTask `
    -TaskName "SystemMaintenance" `
    -Action $action `
    -Trigger $trigger `
    -Principal $principal
```

# 🗁 Automation Logging

Logging provides an audit trail of automated operations.

Create a reusable logging function:

```powershell
$logPath = "C:\Logs\automation.log"

New-Item -ItemType Directory `
    -Path (Split-Path $logPath) `
    -Force |
    Out-Null

function Write-AutomationLog {
    param(
        [string]$Message,

        [string]$Level = "INFO"
    )

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    "[$timestamp] [$Level] $Message" |
        Add-Content -Path $logPath
}
```

Use the logging function:

```powershell
Write-AutomationLog -Message "Automation started"

Write-AutomationLog `
    -Message "Disk space is below threshold" `
    -Level "WARNING"

Write-AutomationLog -Message "Automation completed"
```

# 🗁 Automation Error Handling

Automated scripts should handle failures explicitly.

```powershell
try {
    $service = Get-Service -Name "Spooler" -ErrorAction Stop

    if ($service.Status -ne "Running") {
        Start-Service -Name "Spooler" -ErrorAction Stop
    }

    Write-Output "Service check completed"
}
catch {
    Write-Error "Service operation failed: $($_.Exception.Message)"
}
```

Use `-ErrorAction Stop` when a non-terminating error must be caught by the `catch` block.

# 🗁 Complete Automation Example

The following script collects system information, checks disk space, monitors a Windows service, and writes a report.

```powershell
param(
    [string]$OutputDirectory = "C:\Reports",

    [int]$DiskThreshold = 15
)

$ErrorActionPreference = "Stop"

$logPath = Join-Path $OutputDirectory "system-monitor.log"

$reportPath = Join-Path $OutputDirectory "system-monitor.csv"

New-Item -ItemType Directory `
    -Path $OutputDirectory `
    -Force |
    Out-Null

function Write-Log {
    param(
        [string]$Message,

        [string]$Level = "INFO"
    )

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    "[$timestamp] [$Level] $Message" |
        Add-Content -Path $logPath
}

try {
    Write-Log "System monitoring started"

    $computer = Get-CimInstance Win32_ComputerSystem

    $operatingSystem = Get-CimInstance Win32_OperatingSystem

    $diskInformation = Get-CimInstance Win32_LogicalDisk `
        -Filter "DriveType=3"

    $service = Get-Service -Name "Spooler"

    $results = foreach ($disk in $diskInformation) {
        $freePercentage = [math]::Round(
            ($disk.FreeSpace / $disk.Size) * 100,
            2
        )

        if ($freePercentage -lt $DiskThreshold) {
            Write-Log `
                -Message "Low disk space on $($disk.DeviceID)" `
                -Level "WARNING"
        }

        [PSCustomObject]@{
            ComputerName = $computer.Name
            OperatingSystem = $operatingSystem.Caption
            Drive = $disk.DeviceID
            FreeSpaceGB = [math]::Round($disk.FreeSpace / 1GB, 2)
            FreePercentage = $freePercentage
            SpoolerStatus = $service.Status
            CheckedAt = Get-Date
        }
    }

    $results |
        Export-Csv -Path $reportPath -NoTypeInformation

    Write-Log "System report generated successfully"
}
catch {
    Write-Log `
        -Message $_.Exception.Message `
        -Level "ERROR"

    throw
}
finally {
    Write-Log "System monitoring finished"
}
```

Execute:

```powershell
.\system-monitor.ps1
```

Specify a custom report directory:

```powershell
.\system-monitor.ps1 `
    -OutputDirectory "D:\Monitoring\Reports" `
    -DiskThreshold 20
```

# 🗁 Automation Best Practices

* Use dedicated service accounts for scheduled automation.
* Apply least-privilege permissions.
* Validate script parameters and external input.
* Use structured output such as CSV, JSON, and PowerShell objects.
* Implement logging and error handling.
* Use predictable exit codes when integrating with external schedulers.
* Avoid storing passwords in plaintext.
* Use secure credential storage and managed identities where supported.
* Test automation in a non-production environment.
* Make scripts safe to run repeatedly where possible.
* Monitor scheduled task execution and failures.
* Document dependencies and required permissions.
* Use source control to track script changes.

# 🗁 Summary

PowerShell automation provides a practical way to manage Windows infrastructure through repeatable scripts and scheduled operations.

It supports file management, service monitoring, user administration, system reporting, software management, remote execution, and scheduled maintenance.

These capabilities make PowerShell an important tool for Windows system administration and infrastructure automation.
