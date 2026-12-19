# PowerShell Scripting

PowerShell scripting allows administrators and developers to automate repetitive tasks, manage Windows resources, process data, and build reusable administrative tools.

A PowerShell script is a text file containing PowerShell commands and programming constructs. Script files use the `.ps1` extension.

# 🗁 PowerShell Script Structure

A basic PowerShell script contains commands executed sequentially.

Example:

```powershell
# System information script

$computerName = $env:COMPUTERNAME
$currentUser = $env:USERNAME
$currentDate = Get-Date

Write-Output "Computer: $computerName"
Write-Output "User: $currentUser"
Write-Output "Date: $currentDate"
```

Save the script as:

```text
system-info.ps1
```

Execute it:

```powershell
.\system-info.ps1
```

# 🗁 Variables

Variables store data that can be reused throughout a script.

PowerShell variable names begin with `$`.

Create variables:

```powershell
$name = "Windows"
$version = 11
$isActive = $true
```

Display variable values:

```powershell
$name
$version
$isActive
```

Inspect variable types:

```powershell
$name.GetType()
$version.GetType()
$isActive.GetType()
```

Remove a variable:

```powershell
Remove-Variable name
```

# 🗁 Data Types

PowerShell supports several .NET data types.

| Type | Description | Example |
|---|---|---|
| String | Text | `"PowerShell"` |
| Integer | Whole number | `100` |
| Double | Floating-point number | `10.5` |
| Boolean | True or false | `$true` |
| Array | Collection of values | `@(1, 2, 3)` |
| Hashtable | Key-value collection | `@{Name="John"}` |
| DateTime | Date and time | `Get-Date` |
| Object | Structured data | `[PSCustomObject]@{}` |

Specify a variable type:

```powershell
[string]$username = "Administrator"

[int]$port = 443

[bool]$enabled = $true
```

Convert values:

```powershell
$number = [int]"100"

$text = [string]100
```

# 🗁 Arrays

Arrays store multiple values in a single variable.

Create an array:

```powershell
$operatingSystems = @(
    "Windows"
    "Linux"
    "macOS"
)
```

Access an element:

```powershell
$operatingSystems[0]
```

Access the last element:

```powershell
$operatingSystems[-1]
```

Display the array:

```powershell
$operatingSystems
```

Display array length:

```powershell
$operatingSystems.Count
```

Add an element:

```powershell
$operatingSystems += "FreeBSD"
```

Iterate through an array:

```powershell
foreach ($os in $operatingSystems) {
    Write-Output $os
}
```

# 🗁 Hashtables

Hashtables store key-value pairs.

Create a hashtable:

```powershell
$computer = @{
    Name = "SERVER01"
    OS = "Windows Server"
    RAM = "16GB"
    Environment = "Production"
}
```

Access values:

```powershell
$computer.Name

$computer["OS"]
```

Add a key:

```powershell
$computer["Location"] = "Data Center"
```

Update a value:

```powershell
$computer["RAM"] = "32GB"
```

Remove a key:

```powershell
$computer.Remove("Location")
```

Display all keys and values:

```powershell
$computer.GetEnumerator()
```

# 🗁 Conditional Statements

Conditional statements execute code based on specified conditions.

**If Statement**

```powershell
$number = 10

if ($number -gt 5) {
    Write-Output "Greater than five"
}
```

**If-Else Statement**

```powershell
$number = 3

if ($number -gt 5) {
    Write-Output "Greater than five"
}
else {
    Write-Output "Five or less"
}
```

**If-ElseIf-Else Statement**

```powershell
$score = 85

if ($score -ge 90) {
    Write-Output "Excellent"
}
elseif ($score -ge 70) {
    Write-Output "Good"
}
elseif ($score -ge 50) {
    Write-Output "Pass"
}
else {
    Write-Output "Fail"
}
```

# 🗁 Switch Statement

The `switch` statement evaluates a value against multiple conditions.

```powershell
$role = "Administrator"

switch ($role) {
    "Administrator" {
        Write-Output "Full administrative access"
    }

    "Operator" {
        Write-Output "Operational access"
    }

    "User" {
        Write-Output "Standard access"
    }

    default {
        Write-Output "Unknown role"
    }
}
```

Use multiple matching conditions:

```powershell
$status = "Running"

switch ($status) {
    "Running" { "Service is active" }
    "Stopped" { "Service is inactive" }
    default { "Unknown status" }
}
```

# 🗁 For Loop

A `for` loop repeats a block of code while a condition remains true.

```powershell
for ($i = 1; $i -le 5; $i++) {
    Write-Output $i
}
```

Display even numbers:

```powershell
for ($i = 2; $i -le 20; $i += 2) {
    Write-Output $i
}
```

# 🗁 Foreach Loop

A `foreach` loop processes each item in a collection.

```powershell
$servers = @(
    "SERVER01"
    "SERVER02"
    "SERVER03"
)

foreach ($server in $servers) {
    Write-Output "Checking $server"
}
```

Process running services:

```powershell
$services = Get-Service |
    Where-Object Status -eq "Running"

foreach ($service in $services) {
    Write-Output $service.Name
}
```

# 🗁 While Loop

A `while` loop executes while a condition is true.

```powershell
$count = 1

while ($count -le 5) {
    Write-Output $count

    $count++
}
```

# 🗁 Do-While Loop

A `do-while` loop executes its block at least once and continues while the condition is true.

```powershell
$count = 1

do {
    Write-Output $count

    $count++
}
while ($count -le 5)
```

# 🗁 Do-Until Loop

A `do-until` loop continues until its condition becomes true.

```powershell
$count = 1

do {
    Write-Output $count

    $count++
}
until ($count -gt 5)
```

# 🗁 Loop Control

PowerShell provides statements for controlling loop execution.

**Break**

Terminates the current loop.

```powershell
for ($i = 1; $i -le 10; $i++) {
    if ($i -eq 5) {
        break
    }

    Write-Output $i
}
```

**Continue**

Skips the current iteration and proceeds to the next iteration.

```powershell
for ($i = 1; $i -le 10; $i++) {
    if ($i % 2 -eq 0) {
        continue
    }

    Write-Output $i
}
```

**Return**

Returns from the current function or script scope.

```powershell
function Get-Status {
    return "Running"
}

Get-Status
```

# 🗁 Functions

Functions organize reusable PowerShell commands.

Basic function:

```powershell
function Get-Greeting {
    Write-Output "Hello from PowerShell"
}

Get-Greeting
```

Function with parameters:

```powershell
function Get-Greeting {
    param(
        [string]$Name
    )

    Write-Output "Hello, $Name"
}

Get-Greeting -Name "Administrator"
```

Function with a return value:

```powershell
function Add-Numbers {
    param(
        [int]$A,
        [int]$B
    )

    return $A + $B
}

$result = Add-Numbers -A 10 -B 20

Write-Output $result
```

# 🗁 Parameter Validation

PowerShell supports parameter attributes for validating function input.

Required parameter:

```powershell
function Get-ComputerStatus {
    param(
        [Parameter(Mandatory)]
        [string]$ComputerName
    )

    Write-Output "Checking $ComputerName"
}
```

Validate a value against a set:

```powershell
function Set-Environment {
    param(
        [ValidateSet("Development", "Testing", "Production")]
        [string]$Environment
    )

    Write-Output "Environment: $Environment"
}
```

Validate numeric ranges:

```powershell
function Set-Timeout {
    param(
        [ValidateRange(1, 300)]
        [int]$Seconds
    )

    Write-Output "Timeout: $Seconds seconds"
}
```

# 🗁 Default Parameters

Parameters can have default values.

```powershell
function Get-ServerInfo {
    param(
        [string]$ComputerName = $env:COMPUTERNAME
    )

    Get-CimInstance Win32_OperatingSystem `
        -ComputerName $ComputerName
}

Get-ServerInfo
```

Override the default:

```powershell
Get-ServerInfo -ComputerName "SERVER01"
```

# 🗁 Advanced Functions

Advanced functions support cmdlet-like behavior through the `CmdletBinding` attribute.

```powershell
function Get-SystemInformation {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$ComputerName
    )

    process {
        Get-CimInstance Win32_OperatingSystem `
            -ComputerName $ComputerName
    }
}
```

Advanced functions can support common cmdlet features such as common parameters, pipeline binding, and parameter sets.

# 🗁 Pipeline Input in Functions

Functions can accept objects from the pipeline.

```powershell
function Get-ServiceStatus {
    [CmdletBinding()]
    param(
        [Parameter(ValueFromPipeline)]
        [string]$Name
    )

    process {
        Get-Service -Name $Name
    }
}
```

Use the function:

```powershell
"Spooler", "BITS" |
    Get-ServiceStatus
```

Accept objects through pipeline property names:

```powershell
function Get-ServiceStatus {
    [CmdletBinding()]
    param(
        [Parameter(ValueFromPipelineByPropertyName)]
        [string]$Name
    )

    process {
        Get-Service -Name $Name
    }
}
```

# 🗁 Script Scope and Variables

PowerShell supports different variable scopes.

| Scope | Description |
|---|---|
| Global | Available in the global session scope |
| Script | Available within the current script |
| Local | Available in the current scope |
| Private | Restricted to the current scope |

Example:

```powershell
$global:ApplicationName = "SystemMonitor"

$script:Version = "1.0"

$localValue = "Local data"

Write-Output $global:ApplicationName
```

Use explicit scope only when necessary to avoid unintended changes to shared session state.

# 🗁 Error Handling

Error handling allows scripts to respond to unexpected conditions.

**Try and Catch**

```powershell
try {
    Get-Item C:\MissingFile.txt -ErrorAction Stop
}
catch {
    Write-Output "An error occurred."
}
```

**Try, Catch, and Finally**

```powershell
try {
    Write-Output "Starting operation"

    Get-Item C:\MissingFile.txt -ErrorAction Stop
}
catch {
    Write-Output "Operation failed"
}
finally {
    Write-Output "Operation completed"
}
```

**Throw**

Generate a terminating error:

```powershell
throw "Invalid configuration"
```

**Error Variable**

Store an error in a variable:

```powershell
Get-Item C:\MissingFile.txt `
    -ErrorAction SilentlyContinue `
    -ErrorVariable operationError

$operationError
```

# 🗁 ErrorActionPreference

`$ErrorActionPreference` controls how PowerShell handles non-terminating errors.

Common values:

| Value | Behavior |
|---|---|
| Continue | Displays the error and continues |
| Stop | Converts non-terminating errors into terminating errors |
| SilentlyContinue | Suppresses error messages and continues |
| Ignore | Ignores errors without adding them to `$Error` |

Example:

```powershell
$ErrorActionPreference = "Stop"

try {
    Get-Item C:\MissingFile.txt
}
catch {
    Write-Output $_.Exception.Message
}
```

The preference can be restored after a script operation when necessary.

# 🗁 Logging

Logging records script activity for troubleshooting and auditing.

Write information to a log:

```powershell
$logPath = "C:\Logs\script.log"

New-Item -ItemType Directory `
    -Path C:\Logs `
    -Force

"Script started: $(Get-Date)" |
    Add-Content $logPath

"Script completed: $(Get-Date)" |
    Add-Content $logPath
```

Create a reusable logging function:

```powershell
function Write-Log {
    param(
        [string]$Message,

        [string]$Path = "C:\Logs\script.log"
    )

    $timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    "[$timestamp] $Message" |
        Add-Content -Path $Path
}

Write-Log -Message "Application started"
```

# 🗁 PowerShell Output Streams

PowerShell provides multiple output streams.

| Stream | Number | Purpose |
|---|---:|---|
| Success | 1 | Standard command output |
| Error | 2 | Error messages |
| Warning | 3 | Warning messages |
| Verbose | 4 | Detailed operational information |
| Debug | 5 | Debugging information |
| Information | 6 | Informational messages |

Examples:

```powershell
Write-Output "Normal output"

Write-Error "An error occurred"

Write-Warning "Check the configuration"

Write-Verbose "Detailed information"

Write-Debug "Debug information"

Write-Information "Operation started"
```

Verbose output can be enabled for a command or script:

```powershell
Write-Verbose "Processing files" -Verbose
```

# 🗁 Script Parameters

Scripts can accept parameters when executed.

Example script:

```powershell
param(
    [string]$ComputerName = $env:COMPUTERNAME,

    [string]$OutputPath = "C:\Temp\system-info.txt"
)

$information = Get-CimInstance Win32_OperatingSystem `
    -ComputerName $ComputerName

$information |
    Select-Object CSName, Caption, Version |
    Out-File $OutputPath
```

Execute the script:

```powershell
.\system-info.ps1 `
    -ComputerName "SERVER01" `
    -OutputPath "C:\Reports\server-info.txt"
```

# 🗁 Script Execution Policy

Execution policy controls the conditions under which PowerShell scripts are loaded and executed.

Inspect the current policy:

```powershell
Get-ExecutionPolicy -List
```

Set the current user's policy:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Set a temporary policy for the current process:

```powershell
Set-ExecutionPolicy Bypass -Scope Process
```

Execution policy can be controlled through Group Policy and does not replace application control or other security mechanisms.

# 🗁 Dot Sourcing

Dot sourcing executes a script in the current PowerShell scope rather than a separate script scope.

Syntax:

```powershell
. .\configuration.ps1
```

Example configuration file:

```powershell
$ApplicationName = "SystemMonitor"

function Get-ApplicationName {
    $ApplicationName
}
```

Load the configuration:

```powershell
. .\configuration.ps1

Get-ApplicationName
```

Variables and functions defined by the dot-sourced script remain available in the current scope.

# 🗁 PowerShell Classes

PowerShell supports class definitions for object-oriented scripting.

Example:

```powershell
class Computer {
    [string]$Name

    [string]$OperatingSystem

    Computer(
        [string]$Name,
        [string]$OperatingSystem
    ) {
        $this.Name = $Name
        $this.OperatingSystem = $OperatingSystem
    }

    [string]GetInformation() {
        return "$($this.Name) - $($this.OperatingSystem)"
    }
}
```

Create an instance:

```powershell
$computer = [Computer]::new(
    "SERVER01",
    "Windows Server"
)

$computer.GetInformation()
```

# 🗁 Custom Objects

`PSCustomObject` creates structured objects with custom properties.

```powershell
$server = [PSCustomObject]@{
    Name = "SERVER01"
    IPAddress = "192.168.1.10"
    OperatingSystem = "Windows Server"
    Status = "Online"
}
```

Access properties:

```powershell
$server.Name

$server.IPAddress
```

Create multiple objects:

```powershell
$servers = @(
    [PSCustomObject]@{
        Name = "SERVER01"
        Status = "Online"
    }

    [PSCustomObject]@{
        Name = "SERVER02"
        Status = "Offline"
    }
)
```

Filter objects:

```powershell
$servers |
    Where-Object Status -eq "Online"
```

# 🗁 Script Organization

A maintainable PowerShell project can separate scripts, configuration, logs, and documentation.

Example structure:

```text
SystemMonitor/
|
+-- Scripts/
|   |
|   +-- main.ps1
|   +-- system-info.ps1
|   +-- service-monitor.ps1
|
+-- Modules/
|   |
|   +-- SystemMonitor/
|       |
|       +-- SystemMonitor.psm1
|       +-- SystemMonitor.psd1
|
+-- Config/
|   |
|   +-- settings.json
|
+-- Logs/
|
+-- Tests/
|
+-- README.md
```

Organizing scripts this way improves maintainability, reuse, and testing.

# 🗁 Script Best Practices

* Use meaningful variable and function names.
* Declare parameters explicitly.
* Validate external input.
* Use structured objects for output.
* Handle errors with `try` and `catch`.
* Use logging for important operations.
* Avoid unnecessary global variables.
* Separate configuration from implementation.
* Avoid hardcoding credentials and secrets.
* Use least-privilege permissions.
* Test scripts before production deployment.
* Document dependencies and execution requirements.

# 🗁 Summary

PowerShell scripting combines variables, data types, arrays, hashtables, conditions, loops, functions, error handling, and object-oriented features.

These capabilities allow administrators to create reusable scripts for Windows management, monitoring, troubleshooting, and automation.

A solid understanding of scripting fundamentals prepares you to build reliable PowerShell automation workflows.
