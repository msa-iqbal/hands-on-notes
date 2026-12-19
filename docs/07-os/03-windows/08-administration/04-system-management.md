# Windows System Management

Windows System Management covers the administration, configuration, maintenance, and monitoring of a Windows computer.

System administrators use built-in Windows utilities, PowerShell, and management consoles to manage operating-system configuration, hardware, software, users, services, and system resources.

# 🗁 System Management Overview

Windows provides several tools for managing different system components.

| Tool | Purpose |
|---|---|
| Computer Management | Centralized administration console |
| System Configuration | Configure startup and boot options |
| System Information | Display detailed hardware and software information |
| Device Manager | Manage hardware devices and drivers |
| Disk Management | Manage disks, partitions, and volumes |
| Services Console | Manage Windows services |
| Task Manager | Monitor processes and resource usage |
| Windows Settings | Configure operating-system settings |
| PowerShell | Automate system administration |
| Windows Terminal | Access command-line environments |

# 🗁 Computer Management

Computer Management is a centralized Microsoft Management Console (MMC) snap-in that provides access to several administrative tools.

### 🖆 Open Computer Management

Press:

```text
Win + R
```

Enter:

```text
compmgmt.msc
```

Or use PowerShell:

```powershell
Start-Process compmgmt.msc
```

### 🖆 Computer Management Components

| Category | Tool | Purpose |
|---|---|---|
| System Tools | Task Scheduler | Manage scheduled tasks |
| System Tools | Event Viewer | Inspect system events |
| System Tools | Shared Folders | Manage shared resources |
| System Tools | Local Users and Groups | Manage local accounts and groups |
| System Tools | Device Manager | Manage hardware devices |
| Storage | Disk Management | Manage disks and partitions |
| Services and Applications | Services | Manage Windows services |

Some components, such as Local Users and Groups, are unavailable in certain Windows editions.

# 🗁 System Information

System Information displays detailed information about the computer's hardware, software, and operating-system environment.

### 🖆 Open System Information

Press:

```text
Win + R
```

Enter:

```text
msinfo32
```

Or:

```powershell
Start-Process msinfo32.exe
```

### 🖆 Information Categories

| Category | Information |
|---|---|
| System Summary | OS, processor, BIOS, and memory |
| Hardware Resources | IRQs, DMA, and hardware resources |
| Components | Display, storage, network, and devices |
| Software Environment | Drivers, services, environment variables, and startup programs |

### 🖆 Generate a System Information Report

Save system information to a text file:

```powershell
msinfo32 /report "C:\Reports\system-info.txt"
```

Save system information in NFO format:

```powershell
msinfo32 /nfo "C:\Reports\system-info.nfo"
```

# 🗁 System Configuration

System Configuration (`msconfig.exe`) provides tools for troubleshooting startup and boot configuration.

### 🖆 Open System Configuration

```powershell
Start-Process msconfig.exe
```

### 🖆 Main Configuration Tabs

| Tab | Purpose |
|---|---|
| General | Select startup configuration |
| Boot | Configure operating-system boot options |
| Services | View and manage service startup selections |
| Startup | Access startup application management through Task Manager |
| Tools | Open Windows administrative utilities |

### 🖆 General Startup Options

* Normal startup: Loads all configured drivers and services.
* Diagnostic startup: Loads basic devices and services.
* Selective startup: Allows selected startup components to be loaded.

### 🖆 Boot Configuration

The Boot tab provides access to options such as:

* Safe boot.
* Boot logging.
* Base video.
* OS boot information.
* Advanced boot options.

Use these options carefully because incorrect boot configuration can prevent Windows from starting normally.

# 🗁 Device Management

Device Manager manages hardware devices and their associated drivers.

### 🖆 Open Device Manager

```powershell
Start-Process devmgmt.msc
```

Or:

```cmd
devmgmt.msc
```

### 🖆 Common Device Categories

| Category | Examples |
|---|---|
| Display adapters | Graphics cards |
| Network adapters | Ethernet and Wi-Fi adapters |
| Disk drives | HDDs and SSDs |
| Sound, video and game controllers | Audio devices |
| Universal Serial Bus controllers | USB controllers |
| Processors | CPU entries |
| System devices | Chipset and platform devices |

### 🖆 Display Device Information

```powershell
Get-PnpDevice
```

Display present devices:

```powershell
Get-PnpDevice -PresentOnly
```

Display devices with problems:

```powershell
Get-PnpDevice |
    Where-Object Status -NE "OK"
```

### 🖆 Find a Device by Name

```powershell
Get-PnpDevice -FriendlyName "*Network*"
```

# 🗁 Hardware and System Information with PowerShell

PowerShell provides several commands for collecting system information.

### 🖆 Operating System Information

```powershell
Get-CimInstance Win32_OperatingSystem
```

Display selected properties:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture
```

### 🖆 Processor Information

```powershell
Get-CimInstance Win32_Processor
```

Display processor details:

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

### 🖆 Physical Memory Information

```powershell
Get-CimInstance Win32_PhysicalMemory
```

Display installed memory:

```powershell
Get-CimInstance Win32_PhysicalMemory |
    Select-Object Manufacturer, Capacity, Speed
```

Calculate total physical memory:

```powershell
$Memory = Get-CimInstance Win32_PhysicalMemory

$TotalGB = ($Memory | Measure-Object Capacity -Sum).Sum / 1GB

"Installed RAM: $([math]::Round($TotalGB, 2)) GB"
```

### 🖆 BIOS Information

```powershell
Get-CimInstance Win32_BIOS
```

### 🖆 Computer System Information

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model, Name, Domain, TotalPhysicalMemory
```

### 🖆 Disk Information

```powershell
Get-CimInstance Win32_DiskDrive |
    Select-Object Model, Size, InterfaceType, MediaType
```

# 🗁 Windows Management Instrumentation

Windows Management Instrumentation (WMI) provides an infrastructure for accessing management information about Windows systems.

Common management tasks include:

* Hardware inventory.
* Operating-system information.
* Process inspection.
* Service management.
* System configuration.
* Remote system administration.

### 🖆 WMI and CIM

CIM (Common Information Model) is the modern management interface commonly used through PowerShell.

| Command | Purpose |
|---|---|
| Get-WmiObject | Legacy WMI query command |
| Get-CimInstance | Retrieve CIM instances |
| Get-CimClass | Retrieve CIM class definitions |
| Get-CimSession | Display CIM sessions |
| New-CimSession | Create a CIM session |

### 🖆 Query Installed Operating System

```powershell
Get-CimInstance Win32_OperatingSystem
```

### 🖆 Query Running Processes

```powershell
Get-CimInstance Win32_Process |
    Select-Object ProcessId, Name, ExecutablePath
```

### 🖆 Query Windows Services

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartMode
```

# 🗁 System Environment Variables

Environment variables store configuration values used by Windows and applications.

### 🖆 Display Environment Variables

```powershell
Get-ChildItem Env:
```

Display a specific variable:

```powershell
$env:PATH
```

### 🖆 Set a Temporary Environment Variable

```powershell
$env:APP_MODE = "Development"
```

This variable is available only in the current PowerShell process and its child processes.

### 🖆 Set a Persistent User Environment Variable

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "Production",
    "User"
)
```

### 🖆 Set a Persistent System Environment Variable

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "Production",
    "Machine"
)
```

System-level changes require administrative privileges.

# 🗁 System Restore and Recovery

System Restore allows Windows to return certain system configuration files, Registry settings, installed programs, and drivers to an earlier restore point.

### 🖆 Open System Protection

```powershell
SystemPropertiesProtection.exe
```

### 🖆 Open Recovery Options

```powershell
Start-Process "ms-settings:recovery"
```

### 🖆 Check Restore Points

```powershell
Get-ComputerRestorePoint
```

### 🖆 Enable System Restore

```powershell
Enable-ComputerRestore -Drive "C:\"
```

### 🖆 Create a Restore Point

```powershell
Checkpoint-Computer `
    -Description "Before System Changes" `
    -RestorePointType MODIFY_SETTINGS
```

System Restore availability and restore-point creation behavior depend on Windows configuration and system protection settings.

# 🗁 Windows System Maintenance

Regular maintenance helps preserve system reliability, security, and performance.

### 🖆 Check System File Integrity

System File Checker scans protected Windows system files.

```powershell
sfc /scannow
```

### 🖆 Repair Windows Component Store

Use DISM to inspect and repair the Windows component store.

Check its health:

```powershell
DISM /Online /Cleanup-Image /CheckHealth
```

Scan for component store corruption:

```powershell
DISM /Online /Cleanup-Image /ScanHealth
```

Repair the component store:

```powershell
DISM /Online /Cleanup-Image /RestoreHealth
```

### 🖆 Check Disk Health

```powershell
Get-PhysicalDisk |
    Select-Object FriendlyName, MediaType, HealthStatus, OperationalStatus
```

### 🖆 Check Volume Information

```powershell
Get-Volume
```

### 🖆 Check Free Disk Space

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
    Select-Object DeviceID,
        @{Name="SizeGB";Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name="FreeGB";Expression={[math]::Round($_.FreeSpace / 1GB, 2)}}
```

# 🗁 Remote System Management

Windows provides several methods for administering remote computers.

Common technologies include:

* PowerShell Remoting.
* Windows Management Instrumentation.
* Remote Desktop.
* Windows Admin Center.
* Remote Server Administration Tools.

### 🖆 Check PowerShell Remoting

```powershell
Get-Service WinRM
```

### 🖆 Enable PowerShell Remoting

```powershell
Enable-PSRemoting -Force
```

### 🖆 Connect to a Remote Computer

```powershell
Enter-PSSession -ComputerName SERVER01
```

### 🖆 Execute a Remote Command

```powershell
Invoke-Command `
    -ComputerName SERVER01 `
    -ScriptBlock {
        Get-CimInstance Win32_OperatingSystem
    }
```

Remote administration requires appropriate network configuration, permissions, and authentication.

# 🗁 System Management Troubleshooting

### 🖆 Check Windows Version

```powershell
Get-ComputerInfo |
    Select-Object WindowsProductName, WindowsVersion, OsBuildNumber
```

### 🖆 Check System Uptime

```powershell
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

### 🖆 Check Running Services

```powershell
Get-Service |
    Where-Object Status -EQ "Running"
```

### 🖆 Check High CPU Processes

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, CPU, Id
```

### 🖆 Check Startup Applications

```powershell
Get-CimInstance Win32_StartupCommand |
    Select-Object Name, Command, Location, User
```

### 🖆 Generate a Complete Computer Report

```powershell
Get-ComputerInfo |
    Out-File "C:\Reports\ComputerInfo.txt"
```

# 🗁 Best Practices

* Maintain an accurate hardware and software inventory.
* Monitor system health and resource utilization.
* Keep Windows and device drivers updated.
* Use administrative privileges only when necessary.
* Create recovery points before significant system changes.
* Back up important data and configuration files.
* Review startup applications and unnecessary services.
* Use PowerShell to automate repetitive administrative tasks.
* Monitor Event Logs for recurring system errors.
* Document configuration changes and maintenance activities.
