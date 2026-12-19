# PowerShell Variables

Variables are named storage locations used to hold data in PowerShell. They allow scripts to store, retrieve, modify, and pass information between commands.

PowerShell variables begin with the dollar sign (`$`). They can store strings, numbers, Boolean values, arrays, hashtables, objects, and other data types.

PowerShell uses automatic type inference by default, but variables can also be assigned explicit .NET types.

# 🗁 Declare Variables

Use the assignment operator (`=`) to create or update a variable.

**Declare a string variable:**

```powershell
$name = "Muhammad"
```

**Declare a numeric variable:**

```powershell
$age = 30
```

**Declare a Boolean variable:**

```powershell
$isActive = $true
```

**Declare an empty variable:**

```powershell
$result = $null
```

**Declare multiple variables:**

```powershell
$firstName = "Muhammad"
$lastName = "Iqbal"
$age = 30
$country = "Bangladesh"
```

PowerShell creates variables when they are assigned values. Variable names are generally case-insensitive.

# 🗁 Display Variable Values

Use `Write-Output` or simply reference a variable to display its value.

**Display a variable:**

```powershell
$name = "Muhammad"

Write-Output $name
```

**Display multiple variables:**

```powershell
$name = "Muhammad"
$age = 30

Write-Output $name
Write-Output $age
```

**Display using string interpolation:**

```powershell
$name = "Muhammad"
$age = 30

Write-Output "Name: $name"
Write-Output "Age: $age"
```

**Display using the format operator:**

```powershell
$name = "Muhammad"
$age = 30

Write-Output ("Name: {0}, Age: {1}" -f $name, $age)
```

**Display using `Write-Host`:**

```powershell
Write-Host "Hello, PowerShell!"
```

`Write-Output` writes objects to the success output stream. `Write-Host` is primarily intended for displaying information directly to the console.

# 🗁 Variable Naming Rules

PowerShell variable names can contain letters, numbers, and underscores. They can also include other characters when enclosed in braces.

**Valid variable names:**

```powershell
$name = "Alice"
$userName = "Bob"
$user_name = "Charlie"
$age2 = 25
$_status = "Active"
```

**Variable names containing special characters:**

```powershell
${user-name} = "Alice"
${project.name} = "Hands-on-Notes"

Write-Output ${user-name}
Write-Output ${project.name}
```

**Use descriptive names:**

```powershell
$serverName = "WEB-SERVER-01"
$databaseName = "ApplicationDB"
$backupDirectory = "C:\Backups"
```

Recommended naming conventions:

* Use descriptive names that communicate the variable's purpose.
* Prefer camelCase for ordinary script variables.
* Avoid unnecessary abbreviations.
* Use consistent naming throughout a script.
* Avoid variable names that conflict with automatic or reserved variables.
* Use `${variableName}` when adjacent characters could be interpreted as part of the variable name.

# 🗁 Variable Data Types

PowerShell automatically determines a variable's type from its assigned value.

**String:**

```powershell
$name = "PowerShell"
$name.GetType().FullName
```

**Integer:**

```powershell
$age = 30
$age.GetType().FullName
```

**Double:**

```powershell
$price = 19.99
$price.GetType().FullName
```

**Boolean:**

```powershell
$isEnabled = $true
$isEnabled.GetType().FullName
```

**DateTime:**

```powershell
$currentDate = Get-Date
$currentDate.GetType().FullName
```

**Array:**

```powershell
$numbers = @(10, 20, 30)
$numbers.GetType().FullName
```

**Hashtable:**

```powershell
$user = @{
    Name = "Alice"
    Age  = 30
}

$user.GetType().FullName
```

**Display a variable's type:**

```powershell
$value = 100

$value.GetType().Name
```

# 🗁 Explicit Type Declaration

Use PowerShell type constraints to specify the expected data type of a variable.

**Declare a string:**

```powershell
[string]$name = "Alice"
```

**Declare an integer:**

```powershell
[int]$age = 30
```

**Declare a decimal number:**

```powershell
[decimal]$price = 19.99
```

**Declare a Boolean:**

```powershell
[bool]$isActive = $true
```

**Declare a DateTime:**

```powershell
[datetime]$createdAt = Get-Date
```

**Declare an array of strings:**

```powershell
[string[]]$servers = @(
    "WEB01"
    "WEB02"
    "DB01"
)
```

**Declare an array of integers:**

```powershell
[int[]]$numbers = @(10, 20, 30)
```

Explicit type constraints help enforce expected data types when assigning values.

# 🗁 Change Variable Values

Variables can be reassigned after declaration.

```powershell
$name = "Alice"

Write-Output $name

$name = "Bob"

Write-Output $name
```

**Update a numeric variable:**

```powershell
$count = 10

$count = 20

Write-Output $count
```

**Update a variable using its previous value:**

```powershell
$count = 10

$count = $count + 5

Write-Output $count
```

**Use compound assignment operators:**

```powershell
$count = 10

$count += 5
$count -= 2
$count *= 3
$count /= 2
```

**Increment and decrement:**

```powershell
$count = 10

$count++
$count--

Write-Output $count
```

# 🗁 String Interpolation

PowerShell supports variable expansion inside double-quoted strings.

**Basic interpolation:**

```powershell
$name = "Alice"

$message = "Hello, $name!"

Write-Output $message
```

**Interpolate multiple variables:**

```powershell
$name = "Alice"
$role = "Developer"

$message = "$name works as a $role."

Write-Output $message
```

**Use braces around variable names:**

```powershell
$name = "Alice"

Write-Output "Welcome, ${name}!"
```

**Use subexpressions for calculations:**

```powershell
$price = 100
$quantity = 3

Write-Output "Total: $($price * $quantity)"
```

**Use a command inside a string:**

```powershell
Write-Output "Current date: $(Get-Date -Format 'yyyy-MM-dd')"
```

Single-quoted strings do not expand variables.

```powershell
$name = "Alice"

Write-Output 'Hello, $name'
Write-Output "Hello, $name"
```

The first statement displays the literal text `$name`, while the second expands the variable.

# 🗁 Here-Strings

Here-strings allow multiline string values.

**Double-quoted here-string:**

```powershell
$name = "Alice"

$message = @"
Hello, $name!

Welcome to PowerShell.
This is a multiline string.
"@

Write-Output $message
```

**Single-quoted here-string:**

```powershell
$message = @'
Hello, PowerShell!

Variables such as $name are not expanded.
'@

Write-Output $message
```

The opening and closing here-string delimiters must begin at the start of their respective lines in Windows PowerShell 5.1 and conventional PowerShell here-string syntax.

# 🗁 Environment Variables

Environment variables provide configuration values to processes and applications.

PowerShell exposes environment variables through the `Env:` provider.

**Display all environment variables:**

```powershell
Get-ChildItem Env:
```

**Display a specific environment variable:**

```powershell
$env:PATH
```

**Display the username:**

```powershell
$env:USERNAME
```

**Display the computer name:**

```powershell
$env:COMPUTERNAME
```

**Display the user profile directory:**

```powershell
$env:USERPROFILE
```

**Display the temporary directory:**

```powershell
$env:TEMP
```

**Create an environment variable for the current process:**

```powershell
$env:APP_MODE = "Development"
```

**Read the environment variable:**

```powershell
Write-Output $env:APP_MODE
```

**Remove an environment variable from the current process:**

```powershell
Remove-Item Env:APP_MODE
```

Changes made through `$env:` affect the current PowerShell process and its child processes. They do not automatically create persistent user or machine environment variables.

# 🗁 Persistent Environment Variables on Windows

Use .NET environment APIs to manage environment variables at different scopes.

**Set a variable for the current user:**

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "Production",
    "User"
)
```

**Set a machine-wide variable:**

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "Production",
    "Machine"
)
```

Machine-wide changes generally require administrative privileges.

**Read a user-level variable:**

```powershell
[Environment]::GetEnvironmentVariable(
    "APP_MODE",
    "User"
)
```

**Remove a user-level variable:**

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    $null,
    "User"
)
```

Persistent environment changes may not appear in already-running processes. Open a new terminal or application process to obtain the updated environment.

# 🗁 Automatic Variables

PowerShell provides automatic variables that contain useful information about the current session and execution context.

| Variable | Description |
|---|---|
| `$PSVersionTable` | PowerShell version and environment information |
| `$PSHOME` | PowerShell installation directory |
| `$HOME` | Current user's home directory |
| `$PWD` | Current working directory |
| `$PSCommandPath` | Path of the currently executing script |
| `$PSScriptRoot` | Directory containing the currently executing script |
| `$PID` | Current PowerShell process ID |
| `$Host` | Current PowerShell host information |
| `$null` | Represents an empty or null value |
| `$true` | Boolean true value |
| `$false` | Boolean false value |
| `$_` | Current pipeline object in many pipeline script blocks |
| `$PSItem` | Current pipeline object |
| `$?` | Indicates whether the previous command succeeded |
| `$LASTEXITCODE` | Exit code of the last native program executed |
| `$Error` | Collection of recent PowerShell error records |
| `$args` | Unnamed arguments passed to a script or function |

**Display PowerShell version information:**

```powershell
$PSVersionTable
```

**Display the current process ID:**

```powershell
$PID
```

**Display the current directory:**

```powershell
$PWD
```

**Display the current script directory:**

```powershell
$PSScriptRoot
```

**Display the last command's success status:**

```powershell
Get-Process

$?
```

**Display the last native command's exit code:**

```powershell
cmd.exe /c exit 5

$LASTEXITCODE
```

Automatic variables are managed by PowerShell. Avoid assigning values to variables that are intended to be controlled by the runtime.

# 🗁 Preference Variables

Preference variables configure PowerShell's behavior, including output, error handling, and confirmation prompts.

| Variable | Purpose |
|---|---|
| `$ErrorActionPreference` | Controls how non-terminating errors are handled |
| `$WarningPreference` | Controls warning message behavior |
| `$VerbosePreference` | Controls verbose message behavior |
| `$DebugPreference` | Controls debug message behavior |
| `$InformationPreference` | Controls information message behavior |
| `$ProgressPreference` | Controls progress message behavior |
| `$ConfirmPreference` | Controls automatic confirmation behavior |
| `$WhatIfPreference` | Controls WhatIf behavior |
| `$PSDefaultParameterValues` | Defines default parameter values for commands |

**Stop execution on non-terminating errors:**

```powershell
$ErrorActionPreference = "Stop"
```

**Suppress warning messages:**

```powershell
$WarningPreference = "SilentlyContinue"
```

**Enable verbose messages:**

```powershell
$VerbosePreference = "Continue"
```

**Display information messages:**

```powershell
$InformationPreference = "Continue"
```

**Configure default parameter values:**

```powershell
$PSDefaultParameterValues["Get-ChildItem:Force"] = $true
```

Preference variables can affect an entire script or session. Use command-level parameters such as `-ErrorAction` when a local behavior is more appropriate.

# 🗁 Variable Scope

Variable scope determines where a variable can be accessed and modified.

PowerShell supports several scopes:

| Scope | Description |
|---|---|
| `Global` | Available in the global session scope |
| `Script` | Available within the current script scope |
| `Local` | Current scope |
| `Private` | Available only in the current scope |
| Numeric scope | Refers to a scope by its relative position |

**Create a global variable:**

```powershell
$global:appName = "MyApplication"
```

**Create a script-scoped variable:**

```powershell
$script:environment = "Production"
```

**Create a local variable:**

```powershell
$local:message = "Local message"
```

**Create a private variable:**

```powershell
$private:secretValue = "Internal"
```

**Use a variable inside a function:**

```powershell
$message = "Global message"

function Show-Message {
    $localMessage = "Local message"

    Write-Output $message
    Write-Output $localMessage
}

Show-Message
```

Variables created in a function's local scope are generally unavailable outside that function.

Use scope modifiers deliberately. Excessive global variables make scripts harder to maintain and test.

# 🗁 Remove Variables

Use `Remove-Variable` to delete variables from their respective scopes.

**Remove a variable:**

```powershell
$name = "Alice"

Remove-Variable name
```

**Remove multiple variables:**

```powershell
$firstName = "Alice"
$lastName = "Smith"

Remove-Variable firstName, lastName
```

**Remove a variable only if it exists:**

```powershell
if (Test-Path Variable:name) {
    Remove-Variable name
}
```

**Remove a global variable:**

```powershell
Remove-Variable appName -Scope Global
```

**Remove variables matching a pattern:**

```powershell
Get-Variable temp* | Remove-Variable
```

Use variable removal carefully when scripts share a session with other commands or modules.

# 🗁 Check Whether a Variable Exists

Use `Get-Variable` to inspect variable existence.

**Check a variable:**

```powershell
if (Get-Variable -Name "username" -ErrorAction SilentlyContinue) {
    Write-Output "Variable exists"
}
else {
    Write-Output "Variable does not exist"
}
```

**Check a variable using `Test-Path`:**

```powershell
if (Test-Path Variable:username) {
    Write-Output "Variable exists"
}
```

**Get variable information:**

```powershell
Get-Variable username
```

**List all variables:**

```powershell
Get-Variable
```

# 🗁 Read User Input into Variables

Use `Read-Host` to collect input interactively.

**Read a username:**

```powershell
$name = Read-Host "Enter your name"

Write-Output "Hello, $name"
```

**Read a number:**

```powershell
$age = [int](Read-Host "Enter your age")

Write-Output "Your age is $age"
```

**Read a password securely:**

```powershell
$password = Read-Host "Enter password" -AsSecureString
```

**Read and validate input:**

```powershell
do {
    $ageInput = Read-Host "Enter your age"

    $age = 0
    $valid = [int]::TryParse($ageInput, [ref]$age)

    if (-not $valid -or $age -lt 0) {
        Write-Output "Enter a valid non-negative integer."
    }
} while (-not $valid -or $age -lt 0)

Write-Output "Age: $age"
```

Use input validation whenever a variable will influence file operations, administrative commands, or application behavior.

# 🗁 Convert Variable Data Types

Use PowerShell type casting and conversion methods to change values between compatible data types.

**Convert a string to an integer:**

```powershell
$value = "100"

$number = [int]$value

Write-Output $number
```

**Convert an integer to a string:**

```powershell
$number = 100

$text = [string]$number
```

**Convert a string to a Boolean:**

```powershell
$value = "true"

$result = [bool]::Parse($value)

Write-Output $result
```

**Convert a string to a DateTime:**

```powershell
$dateText = "2026-12-05"

$date = [datetime]::Parse($dateText)

Write-Output $date
```

**Use TryParse for safer numeric conversion:**

```powershell
$inputValue = "250"

$number = 0

if ([int]::TryParse($inputValue, [ref]$number)) {
    Write-Output "Valid integer: $number"
}
else {
    Write-Output "Invalid integer"
}
```

Type conversion can fail when input values are invalid or incompatible. Use `TryParse` when handling untrusted or user-provided data.

# 🗁 Variable Formatting

PowerShell supports several methods for formatting values.

**Use the format operator:**

```powershell
$name = "Alice"
$age = 30

$message = "Name: {0}, Age: {1}" -f $name, $age

Write-Output $message
```

**Format currency:**

```powershell
$price = 1250.50

"{0:C}" -f $price
```

**Format a number:**

```powershell
$number = 1234567.89

"{0:N2}" -f $number
```

**Format a date:**

```powershell
$currentDate = Get-Date

$currentDate.ToString("yyyy-MM-dd")
```

**Use composite formatting:**

```powershell
$server = "WEB01"
$status = "Online"
$load = 45.5

"Server: {0} | Status: {1} | CPU: {2:N1}%" -f $server, $status, $load
```

Formatting behavior can depend on the current culture, especially for dates and currency.

# 🗁 Store Command Output in Variables

Assign command output to variables for reuse.

**Store process information:**

```powershell
$processes = Get-Process

$processes
```

**Store service information:**

```powershell
$services = Get-Service

$services
```

**Store the current date:**

```powershell
$currentDate = Get-Date
```

**Store command output as a single string:**

```powershell
$systemInfo = systeminfo.exe | Out-String

Write-Output $systemInfo
```

**Store filtered process information:**

```powershell
$highCpuProcesses = Get-Process |
    Where-Object { $_.CPU -gt 100 }

$highCpuProcesses
```

PowerShell commands can return one object, multiple objects, or no objects. Assignments collect their output into variables, which may contain a scalar value or an array depending on the result.

# 🗁 Special Variable Expansion and Subexpressions

Use `$()` when an expression or command must be evaluated inside a string.

**Perform arithmetic:**

```powershell
$a = 10
$b = 20

Write-Output "Total: $($a + $b)"
```

**Call a command:**

```powershell
Write-Output "Current directory: $(Get-Location)"
```

**Access an object property:**

```powershell
$user = [PSCustomObject]@{
    Name = "Alice"
    Role = "Developer"
}

Write-Output "User: $($user.Name)"
```

**Evaluate a method:**

```powershell
$name = "powershell"

Write-Output "Uppercase: $($name.ToUpper())"
```

Subexpressions are especially useful when combining variables, calculations, and command output in strings.

# 🗁 Common Variable Operators

| Operator | Purpose | Example |
|---|---|---|
| `=` | Assign a value | `$x = 10` |
| `+=` | Add or append | `$x += 5` |
| `-=` | Subtract or remove | `$x -= 2` |
| `*=` | Multiply | `$x *= 3` |
| `/=` | Divide | `$x /= 2` |
| `%=` | Assign remainder | `$x %= 3` |
| `++` | Increment | `$x++` |
| `--` | Decrement | `$x--` |
| `-as` | Attempt type conversion | `$x -as [int]` |
| `-is` | Test object type | `$x -is [string]` |
| `-isnot` | Test that object is not a type | `$x -isnot [string]` |

**Check a variable's type:**

```powershell
$value = 100

if ($value -is [int]) {
    Write-Output "The value is an integer"
}
```

**Attempt a type conversion:**

```powershell
$value = "100"

$number = $value -as [int]

Write-Output $number
```

The `-as` operator returns `$null` when a conversion cannot be performed.

# 🗁 Practical Example: Application Configuration Variables

Use variables to store application configuration settings.

```powershell
$configuration = @{
    ApplicationName = "MyApplication"
    Environment     = "Production"
    Port            = 8080
    LogDirectory    = "C:\Logs\MyApplication"
    DebugMode       = $false
}

Write-Output "Application: $($configuration.ApplicationName)"
Write-Output "Environment: $($configuration.Environment)"
Write-Output "Port: $($configuration.Port)"
Write-Output "Log Directory: $($configuration.LogDirectory)"
Write-Output "Debug Mode: $($configuration.DebugMode)"
```

This example uses a hashtable to group related configuration values. Hashtables are covered in detail in `05-arrays-and-hashtables.md`.

# 🗁 Practical Example: System Information Variables

Collect common system information into variables.

```powershell
$computerName = $env:COMPUTERNAME
$userName = $env:USERNAME
$osVersion = (Get-CimInstance Win32_OperatingSystem).Caption
$processor = (Get-CimInstance Win32_Processor).Name
$totalMemory = (Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory
$uptime = (Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime

Write-Output "Computer: $computerName"
Write-Output "User: $userName"
Write-Output "Operating System: $osVersion"
Write-Output "Processor: $processor"
Write-Output "Memory: $([math]::Round($totalMemory / 1GB, 2)) GB"
Write-Output "Uptime: $($uptime.Days) days, $($uptime.Hours) hours"
```

This example uses Windows CIM classes. The availability of specific classes and properties depends on the operating system and environment.

# 🗁 Best Practices

* Use descriptive variable names that clearly communicate their purpose.
* Follow consistent naming conventions such as camelCase.
* Use explicit types when data consistency is important.
* Validate external and user-provided values before using them.
* Use `$null` for representing missing or empty values.
* Use `$()` for expressions inside expandable strings.
* Prefer environment variables for process-level configuration.
* Use persistent environment-variable APIs when configuration must survive process termination.
* Avoid unnecessary global variables.
* Use `Remove-Variable` when temporary variables are no longer required.
* Avoid overwriting automatic and preference variables unless there is a specific reason.
* Use `TryParse` when converting potentially invalid numeric input.
* Use PowerShell objects instead of converting structured data into strings unnecessarily.
* Avoid storing credentials as ordinary plaintext strings.
* Keep configuration values separate from application logic.

# 🗁 Related Topics

* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell System Administration](./10-system-administration.md)
