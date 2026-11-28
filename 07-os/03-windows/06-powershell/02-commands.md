# PowerShell Commands

PowerShell commands provide a consistent interface for managing Windows operating system components, applications, files, processes, services, networking, and administrative tasks.

PowerShell uses cmdlets, functions, aliases, scripts, and external executables to perform operations.

# 🗁 Command Types

PowerShell supports several command types.

| Command Type | Description |
|---|---|
| Cmdlet | Built-in or module-provided PowerShell command |
| Function | PowerShell code packaged as a reusable command |
| Alias | Alternative name for another command |
| Script | Commands executed from a script file |
| Application | External executable program |

Identify a command type:

```powershell
Get-Command Get-Process
```

Display all available command types:

```powershell
Get-Command -CommandType All
```

Filter by command type:

```powershell
Get-Command -CommandType Cmdlet
```

# 🗁 Get-Command

`Get-Command` discovers available commands and retrieves their metadata.

List all commands:

```powershell
Get-Command
```

Search commands by name:

```powershell
Get-Command *Process*
```

Search commands by verb:

```powershell
Get-Command -Verb Get
```

Search commands by noun:

```powershell
Get-Command -Noun Service
```

Find commands from a module:

```powershell
Get-Command -Module Microsoft.PowerShell.Management
```

Display command details:

```powershell
Get-Command Get-Service | Format-List *
```

# 🗁 Get-Help

`Get-Help` displays documentation for PowerShell commands.

Display basic help:

```powershell
Get-Help Get-Process
```

Display detailed documentation:

```powershell
Get-Help Get-Process -Detailed
```

Display complete documentation:

```powershell
Get-Help Get-Process -Full
```

Display examples:

```powershell
Get-Help Get-Process -Examples
```

Display online documentation:

```powershell
Get-Help Get-Process -Online
```

Search help topics:

```powershell
Get-Help *Service*
```

Update local help content:

```powershell
Update-Help
```

# 🗁 Get-Member

`Get-Member` inspects the properties and methods of PowerShell objects.

Inspect a process object:

```powershell
Get-Process | Get-Member
```

Inspect service properties:

```powershell
Get-Service | Get-Member
```

Display only properties:

```powershell
Get-Process | Get-Member -MemberType Properties
```

Display only methods:

```powershell
Get-Process | Get-Member -MemberType Methods
```

This command is particularly useful when learning the structure of objects returned by cmdlets.

# 🗁 Get-Location and Set-Location

`Get-Location` displays the current working location.

```powershell
Get-Location
```

`Set-Location` changes the current location.

```powershell
Set-Location C:\Windows
```

Move to the parent directory:

```powershell
Set-Location ..
```

Return to the user home directory:

```powershell
Set-Location $HOME
```

Common aliases:

```powershell
pwd
cd C:\Windows
```

# 🗁 Get-ChildItem

`Get-ChildItem` retrieves files, directories, and other provider items.

List current directory contents:

```powershell
Get-ChildItem
```

List a specific directory:

```powershell
Get-ChildItem C:\Windows
```

Display hidden items:

```powershell
Get-ChildItem -Force
```

List files recursively:

```powershell
Get-ChildItem C:\Windows -Recurse -File
```

Find files by extension:

```powershell
Get-ChildItem C:\Logs -Filter *.log -Recurse
```

Display only directories:

```powershell
Get-ChildItem -Directory
```

Display only files:

```powershell
Get-ChildItem -File
```

# 🗁 New-Item

`New-Item` creates files, directories, and other provider items.

Create a directory:

```powershell
New-Item -Path C:\Temp\Reports -ItemType Directory
```

Create a file:

```powershell
New-Item -Path C:\Temp\report.txt -ItemType File
```

Create a registry key:

```powershell
New-Item -Path HKCU:\Software\Example -Force
```

Create a file with initial content:

```powershell
New-Item -Path C:\Temp\example.txt -ItemType File -Value "Hello PowerShell"
```

# 🗁 Remove-Item

`Remove-Item` removes files, directories, and other provider items.

Remove a file:

```powershell
Remove-Item C:\Temp\example.txt
```

Remove an empty directory:

```powershell
Remove-Item C:\Temp\Reports
```

Remove a directory recursively:

```powershell
Remove-Item C:\Temp\Reports -Recurse
```

Force removal:

```powershell
Remove-Item C:\Temp\example.txt -Force
```

Preview matching items before deletion:

```powershell
Remove-Item C:\Temp\*.log -WhatIf
```

# 🗁 Copy-Item and Move-Item

`Copy-Item` copies files and directories.

Copy a file:

```powershell
Copy-Item C:\Temp\report.txt C:\Backup\
```

Copy a directory recursively:

```powershell
Copy-Item C:\Projects C:\Backup\Projects -Recurse
```

`Move-Item` moves or renames items.

Move a file:

```powershell
Move-Item C:\Temp\report.txt C:\Backup\
```

Rename a file:

```powershell
Move-Item C:\Temp\report.txt C:\Temp\system-report.txt
```

# 🗁 Get-Content and Set-Content

`Get-Content` reads file content.

```powershell
Get-Content C:\Logs\system.log
```

Read only the first lines:

```powershell
Get-Content C:\Logs\system.log -TotalCount 10
```

Read the last lines:

```powershell
Get-Content C:\Logs\system.log -Tail 20
```

Continuously monitor a growing log file:

```powershell
Get-Content C:\Logs\system.log -Wait
```

`Set-Content` replaces existing file content.

```powershell
Set-Content C:\Temp\example.txt "New content"
```

`Add-Content` appends content:

```powershell
Add-Content C:\Temp\example.txt "Additional information"
```

# 🗁 Select-Object

`Select-Object` selects specific properties or a limited number of objects.

Select process properties:

```powershell
Get-Process |
    Select-Object Name, Id, CPU
```

Display the first five processes:

```powershell
Get-Process |
    Select-Object -First 5
```

Display the last five processes:

```powershell
Get-Process |
    Select-Object -Last 5
```

Skip the first five processes:

```powershell
Get-Process |
    Select-Object -Skip 5
```

Create a calculated property:

```powershell
Get-Process |
    Select-Object Name, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

# 🗁 Where-Object

`Where-Object` filters objects based on conditions.

Find running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running"
```

Find stopped services:

```powershell
Get-Service |
    Where-Object Status -eq "Stopped"
```

Find processes using more than 100 MB of memory:

```powershell
Get-Process |
    Where-Object WorkingSet64 -gt 100MB
```

Use multiple conditions:

```powershell
Get-Process |
    Where-Object {
        $_.CPU -gt 10 -and $_.WorkingSet64 -gt 100MB
    }
```

# 🗁 Sort-Object

`Sort-Object` sorts objects using one or more properties.

Sort processes by name:

```powershell
Get-Process |
    Sort-Object Name
```

Sort processes by memory usage:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending
```

Sort services by status:

```powershell
Get-Service |
    Sort-Object Status, Name
```

# 🗁 Group-Object

`Group-Object` groups objects according to a property.

Group services by status:

```powershell
Get-Service |
    Group-Object Status
```

Group processes by process name:

```powershell
Get-Process |
    Group-Object ProcessName
```

Display the number of processes in each group:

```powershell
Get-Process |
    Group-Object ProcessName |
    Select-Object Name, Count
```

# 🗁 Measure-Object

`Measure-Object` calculates statistics for objects and numeric properties.

Count files:

```powershell
Get-ChildItem C:\Windows -File |
    Measure-Object
```

Calculate total file size:

```powershell
Get-ChildItem C:\Windows -File |
    Measure-Object Length -Sum
```

Calculate average process memory:

```powershell
Get-Process |
    Measure-Object WorkingSet64 -Average -Sum -Maximum -Minimum
```

Count the number of running services:

```powershell
(Get-Service |
    Where-Object Status -eq "Running").Count
```

# 🗁 Format-Table

`Format-Table` displays objects in a tabular format.

```powershell
Get-Process |
    Format-Table Name, Id, CPU
```

Automatically adjust column widths:

```powershell
Get-Process |
    Format-Table Name, Id, CPU -AutoSize
```

Display selected properties:

```powershell
Get-Service |
    Format-Table Name, Status, StartType
```

# 🗁 Format-List

`Format-List` displays objects as property-value lists.

```powershell
Get-Process |
    Select-Object -First 1 |
    Format-List *
```

Display selected service properties:

```powershell
Get-Service -Name Spooler |
    Format-List Name, DisplayName, Status, StartType
```

# 🗁 Format-Wide

`Format-Wide` displays a single property in multiple columns.

```powershell
Get-Process |
    Format-Wide Name
```

Specify the number of columns:

```powershell
Get-Process |
    Format-Wide Name -Column 4
```

# 🗁 Get-Service and Service Management

`Get-Service` retrieves Windows service information.

List services:

```powershell
Get-Service
```

Retrieve a specific service:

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

Configure startup type:

```powershell
Set-Service -Name Spooler -StartupType Automatic
```

# 🗁 Get-Process and Process Management

`Get-Process` retrieves information about running processes.

List processes:

```powershell
Get-Process
```

Find a process:

```powershell
Get-Process -Name explorer
```

Start an application:

```powershell
Start-Process notepad.exe
```

Start an application with arguments:

```powershell
Start-Process notepad.exe -ArgumentList "C:\Temp\notes.txt"
```

Stop a process:

```powershell
Stop-Process -Name notepad
```

Stop a process by ID:

```powershell
Stop-Process -Id 1234
```

# 🗁 Get-Date

`Get-Date` retrieves the current date and time.

```powershell
Get-Date
```

Display only the date:

```powershell
Get-Date -Format "yyyy-MM-dd"
```

Display a formatted timestamp:

```powershell
Get-Date -Format "yyyy-MM-dd HH:mm:ss"
```

Calculate a future date:

```powershell
(Get-Date).AddDays(7)
```

Calculate a previous date:

```powershell
(Get-Date).AddDays(-7)
```

# 🗁 Test-Path

`Test-Path` checks whether a path or provider item exists.

Check a file:

```powershell
Test-Path C:\Windows\notepad.exe
```

Check a directory:

```powershell
Test-Path C:\Windows
```

Check a registry key:

```powershell
Test-Path HKLM:\SOFTWARE
```

Use the result in a condition:

```powershell
if (Test-Path C:\Temp\report.txt) {
    Write-Output "File exists"
}
else {
    Write-Output "File does not exist"
}
```

# 🗁 Compare-Object

`Compare-Object` compares two sets of objects.

Compare two arrays:

```powershell
$first = @("Windows", "Linux", "macOS")
$second = @("Windows", "Linux", "Android")

Compare-Object $first $second
```

The `SideIndicator` property identifies which input contains an unmatched value:

| Indicator | Meaning |
|---|---|
| `<=` | Value exists only in the first input |
| `=>` | Value exists only in the second input |
| `==` | Value exists in both inputs when `-IncludeEqual` is used |

Compare file content:

```powershell
Compare-Object `
    (Get-Content C:\Temp\file1.txt) `
    (Get-Content C:\Temp\file2.txt)
```

# 🗁 Export-Csv and Import-Csv

`Export-Csv` exports objects to CSV files.

```powershell
Get-Process |
    Select-Object Name, Id, CPU |
    Export-Csv C:\Temp\processes.csv -NoTypeInformation
```

`Import-Csv` reads CSV files as objects.

```powershell
Import-Csv C:\Temp\processes.csv
```

Filter imported data:

```powershell
Import-Csv C:\Temp\processes.csv |
    Where-Object Name -Like "*chrome*"
```

# 🗁 ConvertTo-Json and ConvertFrom-Json

`ConvertTo-Json` converts PowerShell objects into JSON.

```powershell
$computer = [PSCustomObject]@{
    Name = $env:COMPUTERNAME
    User = $env:USERNAME
    OS = "Windows"
}

$computer | ConvertTo-Json
```

Convert an object into JSON and save it:

```powershell
$computer |
    ConvertTo-Json |
    Set-Content C:\Temp\computer.json
```

`ConvertFrom-Json` converts JSON text into PowerShell objects.

```powershell
$json = Get-Content C:\Temp\computer.json -Raw

$computerInfo = $json | ConvertFrom-Json

$computerInfo.Name
```

# 🗁 Invoke-Command

`Invoke-Command` executes commands locally or on remote computers.

Execute a local command:

```powershell
Invoke-Command -ScriptBlock {
    Get-Date
}
```

Execute a command remotely:

```powershell
Invoke-Command -ComputerName COMPUTER01 -ScriptBlock {
    Get-Service
}
```

Remote execution requires appropriate authentication, permissions, network access, and PowerShell remoting configuration.

# 🗁 Invoke-Expression

`Invoke-Expression` evaluates a string as PowerShell code.

```powershell
$command = "Get-Date"

Invoke-Expression $command
```

It can be useful in limited dynamic execution scenarios, but should generally be avoided when safer alternatives are available.

Prefer direct command invocation and the call operator when executing programs or scripts.

# 🗁 Out-File and Tee-Object

`Out-File` writes command output to a text file.

```powershell
Get-Service |
    Out-File C:\Temp\services.txt
```

Append output:

```powershell
Get-Date |
    Out-File C:\Temp\services.txt -Append
```

`Tee-Object` writes output to a file while continuing to pass objects through the pipeline.

```powershell
Get-Service |
    Tee-Object -FilePath C:\Temp\services.txt
```

# 🗁 Common Administrative Commands

| Task | Command |
|---|---|
| Display computer information | `Get-ComputerInfo` |
| Display operating system | `Get-CimInstance Win32_OperatingSystem` |
| Display IP configuration | `Get-NetIPConfiguration` |
| Display network adapters | `Get-NetAdapter` |
| Display network connections | `Get-NetTCPConnection` |
| Display firewall profiles | `Get-NetFirewallProfile` |
| Display disk information | `Get-Disk` |
| Display partitions | `Get-Partition` |
| Display volumes | `Get-Volume` |
| Display installed hotfixes | `Get-HotFix` |
| Display event logs | `Get-WinEvent -ListLog *` |
| Display scheduled tasks | `Get-ScheduledTask` |
| Display local users | `Get-LocalUser` |
| Display local groups | `Get-LocalGroup` |

Some commands depend on Windows editions, installed modules, and administrative permissions.

# 🗁 Command Safety and Best Practices

PowerShell includes parameters that help administrators inspect the effects of commands before execution.

Preview a supported operation:

```powershell
Remove-Item C:\Temp\*.log -WhatIf
```

Request confirmation:

```powershell
Remove-Item C:\Temp\example.txt -Confirm
```

Inspect command parameters:

```powershell
Get-Help Remove-Item -Parameter *
```

Recommended practices:

* Use `Get-Help` to understand command behavior.
* Inspect objects with `Get-Member`.
* Prefer structured output over formatted text.
* Use `-WhatIf` where supported for potentially destructive operations.
* Avoid executing untrusted command strings.
* Use explicit paths in administrative scripts.
* Validate input before modifying system configuration.
* Use least-privilege permissions.
* Handle errors and unexpected results.
* Test commands before applying them to production systems.

# 🗁 Summary

PowerShell provides a comprehensive command ecosystem for Windows administration.

Commands such as `Get-Command`, `Get-Help`, `Where-Object`, `Select-Object`, `Sort-Object`, and `Get-Process` form the foundation of daily PowerShell operations.

Understanding command discovery, object inspection, filtering, formatting, and administrative cmdlets prepares you for PowerShell pipelines and scripting.
