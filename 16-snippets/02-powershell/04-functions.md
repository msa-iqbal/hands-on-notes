# PowerShell Functions

Functions are reusable blocks of PowerShell code designed to perform specific tasks. They help organize scripts, reduce duplicated code, improve maintainability, and simplify complex automation workflows.

Functions can accept input through parameters, process data, and return output to the caller.

They are commonly used for system administration, application deployment, file management, network diagnostics, user management, and reusable automation tasks.

# 🗁 Basic Function

Use the `function` keyword to define a function.

**Syntax:**

```powershell
function FunctionName {
    # Commands to execute
}
```

**Example:**

```powershell
function Say-Hello {
    Write-Output "Hello, PowerShell!"
}

Say-Hello
```

**Function with multiple commands:**

```powershell
function Show-SystemInfo {
    Write-Output "System Information"

    Write-Output "Computer: $env:COMPUTERNAME"
    Write-Output "User: $env:USERNAME"
}

Show-SystemInfo
```

A function does not execute when it is defined. It runs when called by its name.

# 🗁 Function Naming Conventions

PowerShell functions commonly use the `Verb-Noun` naming convention.

Examples:

```powershell
Get-User
Set-Configuration
New-Backup
Remove-TemporaryFiles
Test-NetworkConnection
Start-Application
Stop-Service
```

PowerShell provides approved verbs that can be inspected with:

```powershell
Get-Verb
```

Check whether a verb is approved:

```powershell
Get-Verb -Verb Get
```

Follow these naming principles:

* Use an approved PowerShell verb whenever possible.
* Use a descriptive noun that identifies the function's purpose.
* Use consistent naming conventions.
* Avoid vague names such as `DoTask` or `ProcessData`.
* Use `Get-` for retrieving information.
* Use `Set-` for modifying an existing resource.
* Use `New-` for creating resources.
* Use `Remove-` for deleting resources.
* Use `Test-` for checking a condition.

# 🗁 Function with Parameters

Parameters allow a function to receive input values.

**Basic syntax:**

```powershell
function FunctionName {
    param(
        $Parameter1,
        $Parameter2
    )

    # Function logic
}
```

**Example:**

```powershell
function Greet-User {
    param(
        $Name
    )

    Write-Output "Hello, $Name!"
}

Greet-User -Name "Muhammad"
```

**Multiple parameters:**

```powershell
function Add-Numbers {
    param(
        $A,
        $B
    )

    $result = $A + $B

    Write-Output $result
}

Add-Numbers -A 10 -B 20
```

**Positional parameters:**

```powershell
function Get-FullName {
    param(
        $FirstName,
        $LastName
    )

    Write-Output "$FirstName $LastName"
}

Get-FullName "Muhammad" "Iqbal"
```

Named arguments are generally clearer and reduce ambiguity when a function has several parameters.

# 🗁 Parameter Types

Specify parameter types to control the kind of values a function accepts.

**String parameter:**

```powershell
function Get-Username {
    param(
        [string]$Name
    )

    Write-Output "Username: $Name"
}

Get-Username -Name "Muhammad"
```

**Integer parameter:**

```powershell
function Add-Numbers {
    param(
        [int]$A,
        [int]$B
    )

    Write-Output ($A + $B)
}

Add-Numbers -A 10 -B 20
```

**Boolean parameter:**

```powershell
function Set-ApplicationStatus {
    param(
        [bool]$Enabled
    )

    if ($Enabled) {
        Write-Output "Application enabled."
    }
    else {
        Write-Output "Application disabled."
    }
}

Set-ApplicationStatus -Enabled $true
```

**Array parameter:**

```powershell
function Show-Users {
    param(
        [string[]]$Users
    )

    foreach ($user in $Users) {
        Write-Output $user
    }
}

Show-Users -Users @("Alice", "Bob", "Charlie")
```

**DateTime parameter:**

```powershell
function Show-Date {
    param(
        [datetime]$Date
    )

    Write-Output $Date.ToString("yyyy-MM-dd")
}

Show-Date -Date "2026-12-05"
```

# 🗁 Mandatory Parameters

Use the `[Parameter(Mandatory)]` attribute to require an input value.

```powershell
function Get-UserInfo {
    param(
        [Parameter(Mandatory)]
        [string]$Username
    )

    Write-Output "User: $Username"
}

Get-UserInfo -Username "Alice"
```

If the parameter is omitted, PowerShell prompts for its value during interactive execution.

**Multiple mandatory parameters:**

```powershell
function New-Employee {
    param(
        [Parameter(Mandatory)]
        [string]$Name,

        [Parameter(Mandatory)]
        [string]$Department
    )

    Write-Output "Name: $Name"
    Write-Output "Department: $Department"
}

New-Employee -Name "Alice" -Department "IT"
```

# 🗁 Default Parameter Values

Assign default values to parameters to make them optional.

```powershell
function Get-Greeting {
    param(
        [string]$Name = "Guest"
    )

    Write-Output "Hello, $Name!"
}

Get-Greeting
Get-Greeting -Name "Muhammad"
```

**Multiple default values:**

```powershell
function Get-ServerInfo {
    param(
        [string]$ComputerName = "localhost",
        [int]$Port = 443
    )

    Write-Output "Server: $ComputerName"
    Write-Output "Port: $Port"
}

Get-ServerInfo
Get-ServerInfo -ComputerName "example.com" -Port 8443
```

# 🗁 Parameter Validation

PowerShell provides parameter validation attributes to restrict acceptable input values.

**ValidateNotNull:**

```powershell
function Get-Username {
    param(
        [Parameter(Mandatory)]
        [ValidateNotNull()]
        [string]$Name
    )

    Write-Output $Name
}
```

**ValidateNotNullOrEmpty:**

```powershell
function Get-Username {
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Name
    )

    Write-Output "Username: $Name"
}
```

**ValidateLength:**

```powershell
function Set-Username {
    param(
        [ValidateLength(3, 20)]
        [string]$Name
    )

    Write-Output "Username accepted: $Name"
}

Set-Username -Name "Muhammad"
```

**ValidateRange:**

```powershell
function Set-Port {
    param(
        [ValidateRange(1, 65535)]
        [int]$Port
    )

    Write-Output "Port: $Port"
}

Set-Port -Port 8080
```

**ValidateSet:**

```powershell
function Set-Environment {
    param(
        [ValidateSet("Development", "Testing", "Production")]
        [string]$Environment
    )

    Write-Output "Environment: $Environment"
}

Set-Environment -Environment "Production"
```

**ValidatePattern:**

```powershell
function Set-Username {
    param(
        [ValidatePattern('^[a-zA-Z][a-zA-Z0-9_]{2,19}$')]
        [string]$Username
    )

    Write-Output "Valid username: $Username"
}

Set-Username -Username "muhammad_iqbal"
```

**ValidateScript:**

```powershell
function Set-BackupPath {
    param(
        [ValidateScript({
            Test-Path $_ -PathType Container
        })]
        [string]$Path
    )

    Write-Output "Backup directory: $Path"
}

Set-BackupPath -Path "C:\Backups"
```

Validation attributes help reject invalid input before the function body executes.

# 🗁 Parameter Aliases

Use `[Alias()]` to provide alternative names for parameters.

```powershell
function Get-UserInfo {
    param(
        [Alias("User", "Login")]
        [string]$Username
    )

    Write-Output "Username: $Username"
}

Get-UserInfo -Username "Alice"
Get-UserInfo -User "Alice"
Get-UserInfo -Login "Alice"
```

Aliases can make frequently used parameters shorter or maintain compatibility with existing scripts.

# 🗁 Switch Parameters

A switch parameter represents a Boolean-style option.

```powershell
function Show-Details {
    param(
        [switch]$Detailed
    )

    if ($Detailed) {
        Write-Output "Displaying detailed information."
    }
    else {
        Write-Output "Displaying basic information."
    }
}

Show-Details
Show-Details -Detailed
```

**Use multiple switches:**

```powershell
function Get-Report {
    param(
        [switch]$Summary,
        [switch]$Detailed
    )

    if ($Summary) {
        Write-Output "Summary report."
    }

    if ($Detailed) {
        Write-Output "Detailed report."
    }
}

Get-Report -Summary
Get-Report -Detailed
Get-Report -Summary -Detailed
```

A switch parameter is false when omitted and true when supplied without an explicit value.

# 🗁 Return Values

PowerShell functions can produce output through the success output stream.

Use `return` to exit a function and optionally emit a value.

```powershell
function Add-Numbers {
    param(
        [int]$A,
        [int]$B
    )

    return ($A + $B)
}

$result = Add-Numbers -A 10 -B 20

Write-Output "Result: $result"
```

**Return a string:**

```powershell
function Get-FullName {
    param(
        [string]$FirstName,
        [string]$LastName
    )

    return "$FirstName $LastName"
}

$name = Get-FullName -FirstName "Muhammad" -LastName "Iqbal"

Write-Output $name
```

**Return multiple values:**

```powershell
function Get-Numbers {
    return 10, 20, 30
}

$numbers = Get-Numbers

Write-Output $numbers
```

PowerShell automatically writes uncaptured success-stream output to the caller. A function can therefore return multiple objects without explicitly using `return` for each object.

**Important:** `Write-Output` emits objects to the success output stream. `Write-Host` writes directly to the host interface and is generally intended for display messages rather than returning reusable data.

# 🗁 Return Structured Objects

Returning objects is usually better than returning formatted strings when other commands need to consume the function's output.

**Return a PSCustomObject:**

```powershell
function Get-Employee {
    param(
        [string]$Name,
        [string]$Department
    )

    [PSCustomObject]@{
        Name = $Name
        Department = $Department
        Active = $true
    }
}

$employee = Get-Employee `
    -Name "Alice" `
    -Department "IT"

$employee.Name
$employee.Department
$employee.Active
```

**Return multiple objects:**

```powershell
function Get-Employees {
    $employees = @(
        [PSCustomObject]@{
            Name = "Alice"
            Department = "IT"
        }

        [PSCustomObject]@{
            Name = "Bob"
            Department = "HR"
        }

        [PSCustomObject]@{
            Name = "Charlie"
            Department = "Finance"
        }
    )

    $employees
}

Get-Employees | Format-Table
```

Structured output supports filtering, sorting, exporting, and pipeline processing.

# 🗁 Function Scope

PowerShell uses scope rules to determine where variables and functions are accessible.

Common scopes include:

| Scope | Description |
|---|---|
| Local | Current scope |
| Script | Current script scope |
| Global | Global session scope |
| Private | Restricted to the scope where defined |
| 0 | Current scope level |
| 1 | Parent scope level |

**Local variable:**

```powershell
function Test-Scope {
    $message = "Local variable"

    Write-Output $message
}

Test-Scope
```

**Access a global variable:**

```powershell
$global:ApplicationName = "MyApplication"

function Show-Application {
    Write-Output $global:ApplicationName
}

Show-Application
```

**Modify a script-scoped variable:**

```powershell
$script:Counter = 0

function Increment-Counter {
    $script:Counter++
}

Increment-Counter

Write-Output $script:Counter
```

**Private scope:**

```powershell
$private:SecretValue = "Internal"

function Show-Secret {
    Write-Output $private:SecretValue
}

Show-Secret
```

Private scope controls visibility through PowerShell's scope rules. It is not a security mechanism for protecting passwords or other secrets.

Avoid unnecessary global variables because they create dependencies between unrelated functions and scripts.

# 🗁 Local Variables Inside Functions

Variables created inside a function normally belong to its local scope.

```powershell
$message = "Outside function"

function Show-Message {
    $message = "Inside function"

    Write-Output $message
}

Show-Message

Write-Output $message
```

The function's local variable does not replace the variable in the parent scope.

To modify a variable in another scope, use an explicit scope qualifier when appropriate.

# 🗁 Pipeline Input

PowerShell functions can accept objects through the pipeline.

Use the `process` block to process each incoming object.

```powershell
function Get-Uppercase {
    param(
        [Parameter(ValueFromPipeline)]
        [string]$Text
    )

    process {
        $Text.ToUpper()
    }
}

"hello", "world", "powershell" | Get-Uppercase
```

**Pipeline input with objects:**

```powershell
function Get-ProcessInfo {
    param(
        [Parameter(ValueFromPipeline)]
        [System.Diagnostics.Process]$Process
    )

    process {
        [PSCustomObject]@{
            Name = $Process.ProcessName
            Id = $Process.Id
            MemoryMB = [math]::Round(
                $Process.WorkingSet64 / 1MB,
                2
            )
        }
    }
}

Get-Process | Get-ProcessInfo
```

**Accept pipeline input by property name:**

```powershell
function Get-UserInfo {
    param(
        [Parameter(ValueFromPipelineByPropertyName)]
        [string]$Name
    )

    process {
        Write-Output "User: $Name"
    }
}

[PSCustomObject]@{ Name = "Alice" },
[PSCustomObject]@{ Name = "Bob" } |
    Get-UserInfo
```

The `ValueFromPipeline` attribute binds an incoming object to a parameter. `ValueFromPipelineByPropertyName` binds a matching property from the incoming object.

# 🗁 Begin, Process, and End Blocks

Advanced functions can use three processing blocks.

* `begin`: Runs once before pipeline input processing.
* `process`: Runs for each incoming pipeline object.
* `end`: Runs once after all pipeline objects have been processed.

**Example:**

```powershell
function Measure-Values {
    param(
        [Parameter(ValueFromPipeline)]
        [int]$Number
    )

    begin {
        $total = 0
        $count = 0
    }

    process {
        $total += $Number
        $count++
    }

    end {
        [PSCustomObject]@{
            Count = $count
            Total = $total
            Average = if ($count -gt 0) {
                $total / $count
            }
            else {
                0
            }
        }
    }
}

1, 2, 3, 4, 5 | Measure-Values
```

These blocks are particularly useful for functions designed to consume pipeline data.

# 🗁 Advanced Functions

An advanced function uses `[CmdletBinding()]` to provide cmdlet-like behavior.

```powershell
function Get-ApplicationInfo {
    [CmdletBinding()]
    param(
        [string]$Name
    )

    Write-Output "Application: $Name"
}

Get-ApplicationInfo -Name "PowerShell"
```

Advanced functions support common PowerShell parameters and features, including:

* `-Verbose`
* `-Debug`
* `-ErrorAction`
* `-WarningAction`
* `-InformationAction`
* `-WhatIf` and `-Confirm` when appropriate support is added.

**Use Verbose output:**

```powershell
function Get-ServerInfo {
    [CmdletBinding()]
    param(
        [string]$ComputerName = "localhost"
    )

    Write-Verbose "Checking server: $ComputerName"

    Write-Output "Server: $ComputerName"
}

Get-ServerInfo -ComputerName "WEB01" -Verbose
```

**Use Debug output:**

```powershell
function Test-Application {
    [CmdletBinding()]
    param(
        [string]$Name
    )

    Write-Debug "Testing application: $Name"

    Write-Output "Application test completed."
}

Test-Application -Name "MyApp" -Debug
```

# 🗁 WhatIf and Confirm Support

Use `SupportsShouldProcess` to allow advanced functions to support `-WhatIf` and `-Confirm`.

This is especially important for functions that create, modify, or delete resources.

**Example:**

```powershell
function Remove-TemporaryFile {
    [CmdletBinding(SupportsShouldProcess, ConfirmImpact = "Medium")]
    param(
        [Parameter(Mandatory)]
        [string]$Path
    )

    if (Test-Path $Path -PathType Leaf) {
        if ($PSCmdlet.ShouldProcess($Path, "Remove file")) {
            Remove-Item -Path $Path -ErrorAction Stop
        }
    }
    else {
        Write-Warning "File not found: $Path"
    }
}
```

**Preview an operation:**

```powershell
Remove-TemporaryFile -Path "C:\Temp\old.log" -WhatIf
```

**Request confirmation:**

```powershell
Remove-TemporaryFile -Path "C:\Temp\old.log" -Confirm
```

`ShouldProcess()` ensures that the function respects the user's requested action preference. Always apply this pattern to the actual operation being performed.

# 🗁 Error Handling Inside Functions

Use `try-catch` to handle errors that occur during function execution.

```powershell
function Get-FileContent {
    param(
        [Parameter(Mandatory)]
        [string]$Path
    )

    try {
        Get-Content -Path $Path -ErrorAction Stop
    }
    catch {
        Write-Error "Unable to read file: $($_.Exception.Message)"
    }
}

Get-FileContent -Path "C:\Logs\application.log"
```

**Handle missing files:**

```powershell
function Get-FileInfo {
    param(
        [string]$Path
    )

    if (-not (Test-Path $Path -PathType Leaf)) {
        throw "File does not exist: $Path"
    }

    Get-Item -Path $Path
}

try {
    Get-FileInfo -Path "C:\Logs\application.log"
}
catch {
    Write-Output $_.Exception.Message
}
```

**Use terminating errors:**

```powershell
function Get-ServiceStatus {
    param(
        [string]$Name
    )

    try {
        $service = Get-Service -Name $Name -ErrorAction Stop

        Write-Output $service.Status
    }
    catch {
        throw "Unable to retrieve service '$Name': $($_.Exception.Message)"
    }
}
```

`-ErrorAction Stop` converts applicable non-terminating errors into terminating errors so they can be caught by `catch`.

# 🗁 Function with Multiple Parameters and Validation

Combine parameter types, validation attributes, and mandatory parameters.

```powershell
function New-ServerConfiguration {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$Name,

        [Parameter(Mandatory)]
        [ValidateRange(1, 65535)]
        [int]$Port,

        [Parameter(Mandatory)]
        [ValidateSet("Development", "Testing", "Production")]
        [string]$Environment,

        [switch]$Enabled
    )

    [PSCustomObject]@{
        Name = $Name
        Port = $Port
        Environment = $Environment
        Enabled = $Enabled.IsPresent
    }
}

$config = New-ServerConfiguration `
    -Name "WEB01" `
    -Port 443 `
    -Environment "Production" `
    -Enabled

$config | Format-List
```

# 🗁 Script-Level Functions

Functions can be defined in a `.ps1` file and executed from another script or PowerShell session.

**Create a file named `Functions.ps1`:**

```powershell
function Get-Greeting {
    param(
        [string]$Name
    )

    Write-Output "Hello, $Name!"
}

function Add-Numbers {
    param(
        [int]$A,
        [int]$B
    )

    return ($A + $B)
}
```

**Load the functions:**

```powershell
. .\Functions.ps1
```

The dot-source operator loads the functions into the current scope.

**Call the functions:**

```powershell
Get-Greeting -Name "Muhammad"

$result = Add-Numbers -A 10 -B 20

Write-Output $result
```

Dot-sourcing is useful when several scripts need to share common functions.

# 🗁 Function Libraries and Modules

A PowerShell module is a reusable package that can contain functions, cmdlets, variables, and other resources.

A simple module can be created using a `.psm1` file.

**Directory structure:**

```text
MyTools/
├── MyTools.psm1
└── MyTools.psd1
```

**MyTools.psm1:**

```powershell
function Get-Greeting {
    param(
        [string]$Name
    )

    Write-Output "Hello, $Name!"
}

function Add-Numbers {
    param(
        [int]$A,
        [int]$B
    )

    $A + $B
}

Export-ModuleMember -Function Get-Greeting, Add-Numbers
```

**Import the module:**

```powershell
Import-Module .\MyTools.psm1
```

**List exported commands:**

```powershell
Get-Command -Module MyTools
```

**Call module functions:**

```powershell
Get-Greeting -Name "Muhammad"

Add-Numbers -A 10 -B 20
```

For larger projects, use a module manifest (`.psd1`) to define module metadata, dependencies, version information, and exported members.

# 🗁 Function Documentation with Comment-Based Help

PowerShell supports comment-based help for documenting functions.

```powershell
function Get-Greeting {
    <#
    .SYNOPSIS
    Displays a greeting.

    .DESCRIPTION
    Returns a personalized greeting for a specified user.

    .PARAMETER Name
    Specifies the user's name.

    .EXAMPLE
    Get-Greeting -Name "Muhammad"

    .OUTPUTS
    System.String
    #>

    param(
        [Parameter(Mandatory)]
        [string]$Name
    )

    "Hello, $Name!"
}
```

**Display function help:**

```powershell
Get-Help Get-Greeting
```

**Display detailed help:**

```powershell
Get-Help Get-Greeting -Detailed
```

**Display examples:**

```powershell
Get-Help Get-Greeting -Examples
```

Comment-based help improves discoverability and makes reusable functions easier to maintain.

# 🗁 Practical Example: File Backup Function

Create a reusable function that copies a file to a backup directory.

```powershell
function New-FileBackup {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)]
        [ValidateScript({
            Test-Path $_ -PathType Leaf
        })]
        [string]$Source,

        [Parameter(Mandatory)]
        [string]$Destination
    )

    $backupDirectory = Split-Path -Path $Destination -Parent

    if (-not (Test-Path $backupDirectory)) {
        New-Item `
            -Path $backupDirectory `
            -ItemType Directory `
            -Force |
            Out-Null
    }

    if ($PSCmdlet.ShouldProcess($Destination, "Copy backup file")) {
        Copy-Item `
            -Path $Source `
            -Destination $Destination `
            -Force `
            -ErrorAction Stop

        Write-Output "Backup created: $Destination"
    }
}
```

**Execute the function:**

```powershell
New-FileBackup `
    -Source "C:\Logs\application.log" `
    -Destination "C:\Backups\application.log"
```

**Preview the operation:**

```powershell
New-FileBackup `
    -Source "C:\Logs\application.log" `
    -Destination "C:\Backups\application.log" `
    -WhatIf
```

# 🗁 Practical Example: Network Connectivity Function

Create a function to test whether a remote host is reachable.

```powershell
function Test-NetworkConnection {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [ValidateNotNullOrEmpty()]
        [string]$ComputerName,

        [ValidateRange(1, 10)]
        [int]$Count = 2
    )

    $reachable = Test-Connection `
        -ComputerName $ComputerName `
        -Count $Count `
        -Quiet `
        -ErrorAction SilentlyContinue

    [PSCustomObject]@{
        ComputerName = $ComputerName
        Reachable = [bool]$reachable
        CheckedAt = Get-Date
    }
}

Test-NetworkConnection -ComputerName "google.com"
```

**Test multiple hosts:**

```powershell
$servers = @(
    "google.com"
    "microsoft.com"
    "example.com"
)

foreach ($server in $servers) {
    Test-NetworkConnection -ComputerName $server
}
```

# 🗁 Practical Example: Service Management Function

Create a reusable function to check and optionally start a Windows service.

```powershell
function Set-ServiceRunning {
    [CmdletBinding(SupportsShouldProcess)]
    param(
        [Parameter(Mandatory)]
        [string]$Name
    )

    try {
        $service = Get-Service -Name $Name -ErrorAction Stop

        if ($service.Status -eq "Running") {
            Write-Output "Service is already running: $Name"
            return
        }

        if ($PSCmdlet.ShouldProcess($Name, "Start service")) {
            Start-Service -Name $Name -ErrorAction Stop

            Write-Output "Start requested: $Name"
        }
    }
    catch {
        Write-Error "Service operation failed: $($_.Exception.Message)"
    }
}
```

**Execute:**

```powershell
Set-ServiceRunning -Name "Spooler"
```

**Preview:**

```powershell
Set-ServiceRunning -Name "Spooler" -WhatIf
```

# 🗁 Practical Example: User Report Function

Create a function that returns structured user information.

```powershell
function Get-UserReport {
    param(
        [Parameter(Mandatory)]
        [string[]]$Usernames
    )

    foreach ($username in $Usernames) {
        [PSCustomObject]@{
            Username = $username
            Length = $username.Length
            IsAdmin = ($username -eq "admin")
            CheckedAt = Get-Date
        }
    }
}

$users = @(
    "admin"
    "alice"
    "bob"
)

Get-UserReport -Usernames $users |
    Format-Table
```

# 🗁 Practical Example: Function Execution Flow

A typical function receives parameters, validates input, processes data, handles errors, and produces output.

```mermaid
flowchart TD
    A["Call Function"] --> B["Receive Parameters"]
    B --> C["Validate Input"]
    C --> D{"Input Valid?"}
    D -->|No| E["Report Validation Error"]
    D -->|Yes| F["Execute Function Logic"]
    F --> G{"Operation Successful?"}
    G -->|No| H["Handle Error"]
    G -->|Yes| I["Return Output"]
    E --> J["End"]
    H --> J
    I --> J
```

# 🗁 Common Function Mistakes

**Forgetting to call a function:**

```powershell
function Say-Hello {
    Write-Output "Hello!"
}
```

Defining a function does not execute it.

Correct:

```powershell
Say-Hello
```

**Using an undefined variable:**

```powershell
function Get-User {
    param(
        [string]$Username
    )

    Write-Output $Name
}
```

Correct:

```powershell
function Get-User {
    param(
        [string]$Username
    )

    Write-Output $Username
}
```

**Returning formatted text instead of objects:**

```powershell
function Get-User {
    "Alice - IT"
}
```

For reusable output, prefer structured objects:

```powershell
function Get-User {
    [PSCustomObject]@{
        Name = "Alice"
        Department = "IT"
    }
}
```

**Using global variables unnecessarily:**

```powershell
$global:Result = 0

function Add-Numbers {
    $global:Result = 10 + 20
}
```

Prefer returning a value:

```powershell
function Add-Numbers {
    return (10 + 20)
}

$result = Add-Numbers
```

**Confusing Write-Host with function output:**

```powershell
function Get-Message {
    Write-Host "Hello"
}

$result = Get-Message
```

The displayed message is not returned through the success output stream.

Prefer:

```powershell
function Get-Message {
    Write-Output "Hello"
}

$result = Get-Message
```

**Ignoring errors inside functions:**

```powershell
function Get-File {
    Get-Content "C:\missing.txt"
}
```

Prefer explicit error handling:

```powershell
function Get-File {
    try {
        Get-Content "C:\missing.txt" -ErrorAction Stop
    }
    catch {
        Write-Error $_.Exception.Message
    }
}
```

# 🗁 Best Practices

* Use descriptive `Verb-Noun` function names.
* Prefer approved PowerShell verbs.
* Keep each function focused on one responsibility.
* Use parameters instead of hardcoded values.
* Specify parameter types where appropriate.
* Use mandatory parameters for required input.
* Assign sensible default values to optional parameters.
* Validate parameters with validation attributes.
* Use switch parameters for optional Boolean-style behavior.
* Return structured objects when downstream processing is expected.
* Use pipeline input for functions that process collections of objects.
* Use `[CmdletBinding()]` for advanced function behavior.
* Use `Write-Verbose` for optional diagnostic information.
* Use `Write-Warning` for warnings and `Write-Error` for errors.
* Use `try-catch` for operations that can fail.
* Use `SupportsShouldProcess` for functions that modify or remove resources.
* Avoid unnecessary global variables.
* Document reusable functions with comment-based help.
* Organize related functions into PowerShell modules.
* Test functions with valid, invalid, empty, and boundary inputs.
* Avoid unnecessary output from functions because it becomes part of the success output stream.
* Keep destructive operations explicit and support `-WhatIf` where appropriate.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell Files and Directories](./06-files-and-directories.md)
* [PowerShell System Administration](./10-system-administration.md)
