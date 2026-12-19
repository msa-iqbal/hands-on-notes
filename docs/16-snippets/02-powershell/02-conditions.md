# PowerShell Conditions

Conditional statements allow PowerShell scripts to make decisions based on whether expressions evaluate to true or false.

They are essential for controlling program flow, validating user input, checking system states, handling errors, and automating administrative tasks.

PowerShell provides several conditional constructs, including `if`, `elseif`, `else`, `switch`, and conditional operators.

# 🗁 Basic If Statement

The `if` statement executes a block of code when its condition evaluates to `$true`.

**Syntax:**

```powershell
if (condition) {
    # Execute when condition is true
}
```

**Example:**

```powershell
$age = 25

if ($age -ge 18) {
    Write-Output "You are an adult."
}
```

**Check a Boolean variable:**

```powershell
$isActive = $true

if ($isActive) {
    Write-Output "Application is active."
}
```

**Check whether a string is empty:**

```powershell
$name = "Muhammad"

if ($name) {
    Write-Output "Name is available."
}
```

PowerShell treats non-empty strings and most non-zero values as true in conditional expressions. Empty strings, `$null`, `$false`, numeric zero, and empty collections evaluate as false.

# 🗁 If-Else Statement

Use `else` to execute an alternative block when the condition is false.

**Syntax:**

```powershell
if (condition) {
    # Execute when true
}
else {
    # Execute when false
}
```

**Example:**

```powershell
$age = 16

if ($age -ge 18) {
    Write-Output "Access granted."
}
else {
    Write-Output "Access denied."
}
```

**Check application status:**

```powershell
$isRunning = $false

if ($isRunning) {
    Write-Output "Application is running."
}
else {
    Write-Output "Application is stopped."
}
```

# 🗁 If-ElseIf-Else Statement

Use `elseif` to evaluate multiple conditions sequentially.

**Syntax:**

```powershell
if (condition1) {
    # First condition
}
elseif (condition2) {
    # Second condition
}
else {
    # Default condition
}
```

**Example:**

```powershell
$marks = 85

if ($marks -ge 90) {
    Write-Output "Grade: A+"
}
elseif ($marks -ge 80) {
    Write-Output "Grade: A"
}
elseif ($marks -ge 70) {
    Write-Output "Grade: B"
}
elseif ($marks -ge 60) {
    Write-Output "Grade: C"
}
else {
    Write-Output "Grade: F"
}
```

PowerShell evaluates conditions from top to bottom and executes only the first matching branch.

# 🗁 Comparison Operators

PowerShell uses comparison operators to compare values.

| Operator | Description | Example |
|---|---|---|
| `-eq` | Equal | `$a -eq $b` |
| `-ne` | Not equal | `$a -ne $b` |
| `-gt` | Greater than | `$a -gt $b` |
| `-ge` | Greater than or equal | `$a -ge $b` |
| `-lt` | Less than | `$a -lt $b` |
| `-le` | Less than or equal | `$a -le $b` |
| `-like` | Wildcard pattern match | `$name -like "A*"` |
| `-notlike` | Does not match wildcard pattern | `$name -notlike "A*"` |
| `-match` | Regular expression match | `$name -match "^A"` |
| `-notmatch` | Does not match regular expression | `$name -notmatch "^A"` |
| `-contains` | Collection contains a value | `$items -contains "Apple"` |
| `-notcontains` | Collection does not contain a value | `$items -notcontains "Apple"` |
| `-in` | Value exists in a collection | `"Apple" -in $items` |
| `-notin` | Value does not exist in a collection | `"Apple" -notin $items` |

**Equality comparison:**

```powershell
$number = 10

if ($number -eq 10) {
    Write-Output "Number is 10."
}
```

**Not equal comparison:**

```powershell
$status = "Stopped"

if ($status -ne "Running") {
    Write-Output "Service is not running."
}
```

**Greater-than comparison:**

```powershell
$age = 25

if ($age -gt 18) {
    Write-Output "Age is greater than 18."
}
```

**Less-than comparison:**

```powershell
$temperature = 15

if ($temperature -lt 20) {
    Write-Output "Temperature is below 20."
}
```

PowerShell comparison operators are generally case-insensitive by default. Case-sensitive variants include `-ceq`, `-cne`, `-cgt`, `-cge`, `-clt`, `-cle`, `-clike`, and `-cmatch`.

# 🗁 Logical Operators

Logical operators combine or reverse Boolean conditions.

| Operator | Description |
|---|---|
| `-and` | True when both conditions are true |
| `-or` | True when at least one condition is true |
| `-not` | Reverses a condition |
| `!` | Alternative syntax for `-not` |
| `-xor` | True when exactly one condition is true |

**AND operator:**

```powershell
$age = 25
$hasLicense = $true

if (($age -ge 18) -and $hasLicense) {
    Write-Output "Eligible to drive."
}
```

**OR operator:**

```powershell
$isAdmin = $false
$isManager = $true

if ($isAdmin -or $isManager) {
    Write-Output "Access granted."
}
```

**NOT operator:**

```powershell
$isActive = $false

if (-not $isActive) {
    Write-Output "Application is inactive."
}
```

**Alternative NOT syntax:**

```powershell
$isConnected = $false

if (!$isConnected) {
    Write-Output "Network disconnected."
}
```

**XOR operator:**

```powershell
$optionA = $true
$optionB = $false

if ($optionA -xor $optionB) {
    Write-Output "Exactly one option is selected."
}
```

Use parentheses to make complex logical expressions easier to read.

# 🗁 Combine Multiple Conditions

Combine comparison and logical operators to evaluate more complex rules.

**Check a numeric range:**

```powershell
$age = 25

if (($age -ge 18) -and ($age -le 60)) {
    Write-Output "Age is within the permitted range."
}
```

**Check multiple access conditions:**

```powershell
$username = "admin"
$isActive = $true
$hasPermission = $true

if (
    ($username -eq "admin") -and
    $isActive -and
    $hasPermission
) {
    Write-Output "Access granted."
}
else {
    Write-Output "Access denied."
}
```

**Check alternative conditions:**

```powershell
$role = "Developer"

if (
    ($role -eq "Administrator") -or
    ($role -eq "Developer")
) {
    Write-Output "Privileged role."
}
```

# 🗁 String Comparisons

Use comparison operators to evaluate string values.

**Compare strings:**

```powershell
$username = "Muhammad"

if ($username -eq "Muhammad") {
    Write-Output "Username matched."
}
```

**Case-insensitive comparison:**

```powershell
$name = "POWERSHELL"

if ($name -eq "PowerShell") {
    Write-Output "Names match."
}
```

**Case-sensitive comparison:**

```powershell
$name = "POWERSHELL"

if ($name -ceq "PowerShell") {
    Write-Output "Names match."
}
else {
    Write-Output "Names do not match exactly."
}
```

**Check whether a string contains text:**

```powershell
$message = "Welcome to PowerShell scripting."

if ($message -like "*PowerShell*") {
    Write-Output "PowerShell was found."
}
```

**Check whether a string starts with a specific pattern:**

```powershell
$filename = "backup-2026.zip"

if ($filename -like "backup-*") {
    Write-Output "Backup file detected."
}
```

# 🗁 Wildcard Matching

The `-like` operator supports wildcard patterns.

| Wildcard | Description | Example |
|---|---|---|
| `*` | Matches zero or more characters | `"Power*"` |
| `?` | Matches exactly one character | `"file?.txt"` |
| `[abc]` | Matches one character from a set | `"file[123].txt"` |
| `[a-z]` | Matches one character in a range | `"file[a-z].txt"` |

**Match a filename pattern:**

```powershell
$filename = "report-2026.txt"

if ($filename -like "report-*.txt") {
    Write-Output "Report file found."
}
```

**Match a single-character variation:**

```powershell
$filename = "file1.txt"

if ($filename -like "file?.txt") {
    Write-Output "Filename matches."
}
```

Wildcard matching is not the same as regular expression matching. Use `-match` when regular expressions are required.

# 🗁 Regular Expression Matching

The `-match` operator checks whether a string matches a regular expression.

**Check whether a string contains digits:**

```powershell
$value = "Server123"

if ($value -match "\d+") {
    Write-Output "Digits found."
}
```

**Check an email-like pattern:**

```powershell
$email = "user@example.com"

if ($email -match '^[^@\s]+@[^@\s]+\.[^@\s]+$') {
    Write-Output "Email format looks valid."
}
else {
    Write-Output "Invalid email format."
}
```

**Check whether a string starts with a specific word:**

```powershell
$message = "PowerShell is powerful."

if ($message -match "^PowerShell") {
    Write-Output "Text starts with PowerShell."
}
```

**Check whether a string contains only numbers:**

```powershell
$value = "12345"

if ($value -match '^\d+$') {
    Write-Output "Numeric string."
}
```

A regular expression can validate a format, but it does not necessarily prove that a value is valid in the real world.

# 🗁 Check Whether a Value Is Null or Empty

PowerShell provides several ways to check for missing or empty values.

**Check for `$null`:**

```powershell
$value = $null

if ($null -eq $value) {
    Write-Output "Value is null."
}
```

Prefer placing `$null` on the left side of equality comparisons.

**Check for an empty string:**

```powershell
$name = ""

if ($name -eq "") {
    Write-Output "Name is empty."
}
```

**Check for null, empty, or whitespace-only strings:**

```powershell
$name = "   "

if ([string]::IsNullOrWhiteSpace($name)) {
    Write-Output "Name is missing."
}
```

**Check whether a collection is empty:**

```powershell
$items = @()

if ($items.Count -eq 0) {
    Write-Output "Collection is empty."
}
```

**Check whether a value is null or empty:**

```powershell
$value = ""

if ([string]::IsNullOrEmpty($value)) {
    Write-Output "Value is null or empty."
}
```

# 🗁 Contains and In Operators

Use `-contains` and `-in` to check collection membership.

**Check whether an array contains a value:**

```powershell
$fruits = @("Apple", "Banana", "Orange")

if ($fruits -contains "Apple") {
    Write-Output "Apple exists."
}
```

**Check whether a value exists in an array:**

```powershell
$fruits = @("Apple", "Banana", "Orange")

if ("Banana" -in $fruits) {
    Write-Output "Banana exists."
}
```

**Check whether a value is absent:**

```powershell
$roles = @("Developer", "Tester")

if ("Administrator" -notin $roles) {
    Write-Output "Administrator role is not assigned."
}
```

For ordinary PowerShell arrays, `-contains` and `-in` perform membership comparisons rather than substring searches.

# 🗁 Switch Statement

The `switch` statement compares a value against multiple conditions and executes matching blocks.

**Syntax:**

```powershell
switch ($value) {
    "Option1" {
        # Execute for Option1
    }

    "Option2" {
        # Execute for Option2
    }

    default {
        # Execute when no condition matches
    }
}
```

**Basic example:**

```powershell
$day = "Monday"

switch ($day) {
    "Monday" {
        Write-Output "Start of the work week."
    }

    "Friday" {
        Write-Output "End of the work week."
    }

    "Saturday" {
        Write-Output "Weekend."
    }

    "Sunday" {
        Write-Output "Weekend."
    }

    default {
        Write-Output "Regular working day."
    }
}
```

**Switch with numeric values:**

```powershell
$statusCode = 404

switch ($statusCode) {
    200 { Write-Output "OK" }
    301 { Write-Output "Moved Permanently" }
    400 { Write-Output "Bad Request" }
    401 { Write-Output "Unauthorized" }
    404 { Write-Output "Not Found" }
    500 { Write-Output "Internal Server Error" }

    default {
        Write-Output "Unknown status code."
    }
}
```

**Switch with wildcard patterns:**

```powershell
$filename = "backup-2026.zip"

switch -Wildcard ($filename) {
    "*.zip" {
        Write-Output "ZIP archive."
    }

    "*.log" {
        Write-Output "Log file."
    }

    "*.txt" {
        Write-Output "Text file."
    }

    default {
        Write-Output "Unknown file type."
    }
}
```

**Switch with regular expressions:**

```powershell
$filename = "report-2026.csv"

switch -Regex ($filename) {
    "\.csv$" {
        Write-Output "CSV file."
    }

    "\.json$" {
        Write-Output "JSON file."
    }

    "\.xml$" {
        Write-Output "XML file."
    }

    default {
        Write-Output "Unknown file type."
    }
}
```

**Switch with multiple matching conditions:**

```powershell
$number = 10

switch ($number) {
    { $_ -gt 0 } {
        Write-Output "Positive number."
    }

    { $_ -gt 5 } {
        Write-Output "Greater than five."
    }

    { $_ -eq 10 } {
        Write-Output "Exactly ten."
    }
}
```

By default, `switch` can execute multiple matching clauses. Use `break` when only the first matching branch should execute.

**Stop after the first matching condition:**

```powershell
$number = 10

switch ($number) {
    { $_ -gt 0 } {
        Write-Output "Positive number."
        break
    }

    { $_ -gt 5 } {
        Write-Output "Greater than five."
    }
}
```

# 🗁 Ternary Conditional Operator

PowerShell 7 and later support the ternary operator (`? :`).

It provides a compact alternative to a simple `if-else` statement.

**Syntax:**

```powershell
$condition ? $valueIfTrue : $valueIfFalse
```

**Example:**

```powershell
$age = 25

$result = $age -ge 18 ? "Adult" : "Minor"

Write-Output $result
```

**Check service status:**

```powershell
$isRunning = $true

$status = $isRunning ? "Running" : "Stopped"

Write-Output $status
```

**Display a conditional message:**

```powershell
$diskUsage = 85

$message = $diskUsage -ge 80 ? "Disk usage is high." : "Disk usage is normal."

Write-Output $message
```

The ternary operator is available in PowerShell 7 and later, not Windows PowerShell 5.1.

# 🗁 Null-Coalescing Operator

PowerShell 7 and later support the null-coalescing operator (`??`).

It returns the left-hand value when it is not `$null`; otherwise, it returns the right-hand value.

**Example:**

```powershell
$username = $null

$displayName = $username ?? "Guest"

Write-Output $displayName
```

**Use a default configuration value:**

```powershell
$port = $null

$applicationPort = $port ?? 8080

Write-Output $applicationPort
```

**Assign a default value only when null:**

```powershell
$username = $null

$username ??= "Anonymous"

Write-Output $username
```

The null-coalescing assignment operator (`??=`) also requires PowerShell 7 or later.

# 🗁 Null-Conditional Operator

PowerShell 7 and later support the null-conditional operator (`?.`).

It allows property access without attempting to access a property when the object is `$null`.

**Example:**

```powershell
$user = $null

$name = $user?.Name

Write-Output $name
```

**Access a nested property safely:**

```powershell
$server = [PSCustomObject]@{
    Name = "WEB01"
    Owner = $null
}

$ownerName = $server.Owner?.Name

Write-Output $ownerName
```

The null-conditional operator prevents a null-reference property access in these situations. It does not guarantee that every property or method exists.

# 🗁 Check File and Directory Conditions

PowerShell provides `Test-Path` to check whether a filesystem path exists.

**Check whether a file exists:**

```powershell
$file = "C:\Logs\application.log"

if (Test-Path $file) {
    Write-Output "File exists."
}
else {
    Write-Output "File not found."
}
```

**Check whether a directory exists:**

```powershell
$directory = "C:\Backups"

if (Test-Path $directory -PathType Container) {
    Write-Output "Directory exists."
}
```

**Check whether a path is a file:**

```powershell
$path = "C:\Logs\application.log"

if (Test-Path $path -PathType Leaf) {
    Write-Output "File exists."
}
```

**Create a directory if it does not exist:**

```powershell
$directory = "C:\Backups"

if (-not (Test-Path $directory)) {
    New-Item -Path $directory -ItemType Directory | Out-Null

    Write-Output "Directory created."
}
else {
    Write-Output "Directory already exists."
}
```

# 🗁 Check Service Conditions

Use `Get-Service` to inspect service states.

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

**Check whether a service exists:**

```powershell
$service = Get-Service -Name "Spooler" -ErrorAction SilentlyContinue

if ($null -ne $service) {
    Write-Output "Service exists."
}
else {
    Write-Output "Service not found."
}
```

**Start a service only when stopped:**

```powershell
$service = Get-Service -Name "Spooler"

if ($service.Status -ne "Running") {
    Start-Service -Name "Spooler"

    Write-Output "Service start requested."
}
else {
    Write-Output "Service is already running."
}
```

# 🗁 Check Process Conditions

Use `Get-Process` to determine whether an application is running.

**Check whether Notepad is running:**

```powershell
$process = Get-Process -Name "notepad" -ErrorAction SilentlyContinue

if ($process) {
    Write-Output "Notepad is running."
}
else {
    Write-Output "Notepad is not running."
}
```

**Start an application if it is not running:**

```powershell
$process = Get-Process -Name "notepad" -ErrorAction SilentlyContinue

if (-not $process) {
    Start-Process notepad.exe

    Write-Output "Notepad started."
}
else {
    Write-Output "Notepad is already running."
}
```

# 🗁 Check Administrative Privileges

On Windows, use the current Windows identity and its security principal to check whether the current process is elevated.

```powershell
$currentIdentity = [Security.Principal.WindowsIdentity]::GetCurrent()

$principal = [Security.Principal.WindowsPrincipal]::new($currentIdentity)

$isAdministrator = $principal.IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator
)

if ($isAdministrator) {
    Write-Output "Running with administrator privileges."
}
else {
    Write-Output "Administrator privileges are required."
}
```

This example uses Windows-specific security APIs and is intended for Windows PowerShell and PowerShell on Windows.

# 🗁 Check Operating System Conditions

Use environment variables or .NET runtime information to determine the operating system.

**Check whether the system is Windows:**

```powershell
if ($env:OS -eq "Windows_NT") {
    Write-Output "Running on Windows."
}
```

**Use the platform API:**

```powershell
if ([OperatingSystem]::IsWindows()) {
    Write-Output "Windows detected."
}
elseif ([OperatingSystem]::IsLinux()) {
    Write-Output "Linux detected."
}
elseif ([OperatingSystem]::IsMacOS()) {
    Write-Output "macOS detected."
}
```

The `OperatingSystem` platform-checking methods are available in modern .NET-based PowerShell versions. Use environment or runtime checks appropriate to the target PowerShell version.

# 🗁 Check Network Connectivity

Use `Test-Connection` to check whether a remote host responds to connectivity tests.

**Check connectivity:**

```powershell
if (Test-Connection -ComputerName "google.com" -Count 2 -Quiet) {
    Write-Output "Host is reachable."
}
else {
    Write-Output "Host is unreachable."
}
```

**Check whether a TCP port is available:**

```powershell
$result = Test-NetConnection -ComputerName "example.com" -Port 443

if ($result.TcpTestSucceeded) {
    Write-Output "TCP port 443 is reachable."
}
else {
    Write-Output "TCP port 443 is unavailable."
}
```

These commands are useful for network diagnostics. ICMP connectivity tests may fail even when the destination's TCP services are available.

# 🗁 Validate User Input

Conditional statements are useful for validating input before processing it.

**Validate a username:**

```powershell
$username = Read-Host "Enter username"

if ([string]::IsNullOrWhiteSpace($username)) {
    Write-Output "Username cannot be empty."
}
elseif ($username.Length -lt 3) {
    Write-Output "Username must contain at least 3 characters."
}
else {
    Write-Output "Username accepted."
}
```

**Validate a numeric input:**

```powershell
$inputValue = Read-Host "Enter a number"

$number = 0

if ([int]::TryParse($inputValue, [ref]$number)) {
    Write-Output "Valid number: $number"
}
else {
    Write-Output "Invalid numeric input."
}
```

**Validate a port number:**

```powershell
$inputValue = Read-Host "Enter port number"

$port = 0

if (
    [int]::TryParse($inputValue, [ref]$port) -and
    $port -ge 1 -and
    $port -le 65535
) {
    Write-Output "Valid TCP/UDP port number."
}
else {
    Write-Output "Invalid port number."
}
```

# 🗁 Nested If Statements

An `if` statement can contain another `if` statement.

**Example:**

```powershell
$age = 25
$hasLicense = $true

if ($age -ge 18) {
    if ($hasLicense) {
        Write-Output "You are eligible to drive."
    }
    else {
        Write-Output "A driving license is required."
    }
}
else {
    Write-Output "You must be at least 18."
}
```

**Check multiple application conditions:**

```powershell
$serviceRunning = $true
$databaseAvailable = $true
$configurationValid = $true

if ($serviceRunning) {
    if ($databaseAvailable) {
        if ($configurationValid) {
            Write-Output "Application is ready."
        }
        else {
            Write-Output "Invalid configuration."
        }
    }
    else {
        Write-Output "Database unavailable."
    }
}
else {
    Write-Output "Application service is stopped."
}
```

For complex logic, consider combining conditions or extracting validation into functions to improve readability.

# 🗁 Conditional Assignment

Use conditional expressions to assign values based on conditions.

**Using if-else:**

```powershell
$age = 20

if ($age -ge 18) {
    $category = "Adult"
}
else {
    $category = "Minor"
}

Write-Output $category
```

**Using the ternary operator in PowerShell 7+:**

```powershell
$age = 20

$category = $age -ge 18 ? "Adult" : "Minor"

Write-Output $category
```

**Assign a default value when null:**

```powershell
$environment = $null

if ($null -eq $environment) {
    $environment = "Development"
}
```

**Using null-coalescing assignment in PowerShell 7+:**

```powershell
$environment = $null

$environment ??= "Development"
```

# 🗁 Common Conditional Patterns

**Check whether a number is even or odd:**

```powershell
$number = 15

if ($number % 2 -eq 0) {
    Write-Output "Even number."
}
else {
    Write-Output "Odd number."
}
```

**Check whether a number is positive, negative, or zero:**

```powershell
$number = -5

if ($number -gt 0) {
    Write-Output "Positive."
}
elseif ($number -lt 0) {
    Write-Output "Negative."
}
else {
    Write-Output "Zero."
}
```

**Check whether a year is a leap year:**

```powershell
$year = 2024

if (
    ($year % 400 -eq 0) -or
    (($year % 4 -eq 0) -and ($year % 100 -ne 0))
) {
    Write-Output "$year is a leap year."
}
else {
    Write-Output "$year is not a leap year."
}
```

**Check whether a file is larger than 10 MB:**

```powershell
$file = "C:\Logs\application.log"

if (Test-Path $file -PathType Leaf) {
    $fileInfo = Get-Item $file

    if ($fileInfo.Length -gt 10MB) {
        Write-Output "File is larger than 10 MB."
    }
    else {
        Write-Output "File size is within the limit."
    }
}
else {
    Write-Output "File not found."
}
```

**Check whether a disk has sufficient free space:**

```powershell
$disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"

if ($disk) {
    $freeSpaceGB = [math]::Round($disk.FreeSpace / 1GB, 2)

    if ($freeSpaceGB -ge 20) {
        Write-Output "Sufficient free space: $freeSpaceGB GB"
    }
    else {
        Write-Output "Low disk space: $freeSpaceGB GB"
    }
}
else {
    Write-Output "Disk not found."
}
```

# 🗁 Conditional Execution Flow

The following diagram illustrates how an `if-elseif-else` structure evaluates conditions.

```mermaid
flowchart TD
    A["Start"] --> B["Evaluate Condition 1"]
    B --> C{"Condition 1 True?"}
    C -->|Yes| D["Execute Block 1"]
    C -->|No| E["Evaluate Condition 2"]
    E --> F{"Condition 2 True?"}
    F -->|Yes| G["Execute Block 2"]
    F -->|No| H["Execute Else Block"]
    D --> I["Continue Execution"]
    G --> I
    H --> I
```

PowerShell evaluates each condition in order. Once a matching branch is executed, the remaining branches in that conditional structure are skipped.

# 🗁 Practical Example: User Access Validation

Create a simple access-validation script.

```powershell
$username = Read-Host "Enter username"
$password = Read-Host "Enter password" -AsSecureString

if ([string]::IsNullOrWhiteSpace($username)) {
    Write-Output "Username is required."
}
elseif ($username -ne "admin") {
    Write-Output "Unknown username."
}
elseif ($password.Length -eq 0) {
    Write-Output "Password is required."
}
else {
    Write-Output "Input received. Authentication must be performed by a trusted authentication system."
}
```

This example validates basic input only. It does not authenticate the password or provide a secure authentication mechanism.

# 🗁 Practical Example: Application Environment Selection

Use conditional statements to select configuration values for different environments.

```powershell
$environment = "Production"

if ($environment -eq "Development") {
    $server = "localhost"
    $port = 3000
}
elseif ($environment -eq "Testing") {
    $server = "test.example.com"
    $port = 8080
}
elseif ($environment -eq "Production") {
    $server = "app.example.com"
    $port = 443
}
else {
    throw "Unknown environment: $environment"
}

Write-Output "Environment: $environment"
Write-Output "Server: $server"
Write-Output "Port: $port"
```

This pattern is useful for scripts that deploy applications or connect to different environments.

# 🗁 Common Conditional Mistakes

**Using assignment instead of comparison:**

```powershell
# Incorrect: assignment is not a comparison
$active = $true

# Correct
if ($active -eq $true) {
    Write-Output "Active."
}
```

A Boolean variable can also be tested directly:

```powershell
if ($active) {
    Write-Output "Active."
}
```

**Incorrect null comparison:**

```powershell
# Avoid placing a potentially collection-valued expression on the left
if ($value -eq $null) {
    Write-Output "Null."
}
```

Prefer:

```powershell
if ($null -eq $value) {
    Write-Output "Null."
}
```

**Incorrect string emptiness check:**

```powershell
if ($name -eq $null) {
    Write-Output "Name is missing."
}
```

This does not detect an empty string or whitespace-only string. Use:

```powershell
if ([string]::IsNullOrWhiteSpace($name)) {
    Write-Output "Name is missing."
}
```

**Incorrect collection membership assumption:**

```powershell
$items = @("Apple", "Banana")

if ($items -like "*Apple*") {
    Write-Output "Found."
}
```

Use `-contains` for collection membership:

```powershell
if ($items -contains "Apple") {
    Write-Output "Found."
}
```

**Using unsupported syntax in Windows PowerShell 5.1:**

```powershell
# Requires PowerShell 7+
$result = $true ? "Yes" : "No"
```

For Windows PowerShell 5.1, use:

```powershell
if ($true) {
    $result = "Yes"
}
else {
    $result = "No"
}
```

# 🗁 Best Practices

* Use `if`, `elseif`, and `else` for clear conditional branching.
* Use `switch` when comparing one value against several alternatives.
* Use comparison operators such as `-eq`, `-ne`, `-gt`, and `-lt` instead of confusing symbolic alternatives.
* Use parentheses to clarify complex Boolean expressions.
* Use `-and`, `-or`, and `-not` to combine conditions.
* Use `-contains` and `-in` for collection membership checks.
* Use `-like` for wildcard matching and `-match` for regular expressions.
* Use `[string]::IsNullOrWhiteSpace()` when validating text input.
* Place `$null` on the left side of equality comparisons.
* Validate user input before executing commands or modifying system resources.
* Use `Test-Path` to check files and directories before accessing them.
* Use `-ErrorAction Stop` when a command's non-terminating errors must be handled by `try-catch`.
* Use the ternary and null-coalescing operators only when the target environment supports PowerShell 7 or later.
* Avoid deeply nested conditional statements when simpler logic is possible.
* Keep conditional blocks readable and focused on one responsibility.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell System Administration](./10-system-administration.md)
