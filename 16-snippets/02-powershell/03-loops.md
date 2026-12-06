# PowerShell Loops

Loops allow PowerShell scripts to execute a block of code repeatedly while a condition is satisfied or while items remain in a collection.

They are essential for automating repetitive tasks such as processing files, managing services, iterating through users, checking system resources, and performing bulk administrative operations.

PowerShell provides several loop constructs:

* `for`
* `foreach`
* `foreach-object`
* `while`
* `do-while`
* `do-until`
* `break`
* `continue`

# 🗁 For Loop

The `for` loop executes a block of code a specified number of times.

**Syntax:**

```powershell
for (initialization; condition; increment) {
    # Code to execute
}
```

The loop has three main expressions:

* Initialization: Executes once before the loop starts.
* Condition: Evaluated before each iteration.
* Increment: Executes after each iteration.

**Basic example:**

```powershell
for ($i = 1; $i -le 5; $i++) {
    Write-Output $i
}
```

**Output:**

```text
1
2
3
4
5
```

**Count backward:**

```powershell
for ($i = 5; $i -ge 1; $i--) {
    Write-Output $i
}
```

**Increment by two:**

```powershell
for ($i = 0; $i -le 10; $i += 2) {
    Write-Output $i
}
```

**Display multiplication table:**

```powershell
$number = 5

for ($i = 1; $i -le 10; $i++) {
    $result = $number * $i

    Write-Output "$number x $i = $result"
}
```

**Calculate the sum of numbers:**

```powershell
$total = 0

for ($i = 1; $i -le 100; $i++) {
    $total += $i
}

Write-Output "Total: $total"
```

**Nested for loops:**

```powershell
for ($i = 1; $i -le 3; $i++) {
    for ($j = 1; $j -le 3; $j++) {
        Write-Output "i=$i, j=$j"
    }
}
```

Nested loops are useful for processing multidimensional data or generating combinations.

# 🗁 Foreach Loop

The `foreach` statement iterates through each item in a collection.

It is commonly used with arrays, lists, and other enumerable objects.

**Syntax:**

```powershell
foreach ($item in $collection) {
    # Process each item
}
```

**Basic example:**

```powershell
$fruits = @(
    "Apple"
    "Banana"
    "Orange"
)

foreach ($fruit in $fruits) {
    Write-Output $fruit
}
```

**Iterate through numbers:**

```powershell
$numbers = @(10, 20, 30, 40, 50)

foreach ($number in $numbers) {
    Write-Output $number
}
```

**Calculate the sum of array values:**

```powershell
$numbers = @(10, 20, 30, 40, 50)

$total = 0

foreach ($number in $numbers) {
    $total += $number
}

Write-Output "Total: $total"
```

**Process only matching values:**

```powershell
$numbers = @(5, 10, 15, 20, 25, 30)

foreach ($number in $numbers) {
    if ($number -gt 15) {
        Write-Output $number
    }
}
```

**Iterate through strings:**

```powershell
$names = @(
    "Alice"
    "Bob"
    "Charlie"
)

foreach ($name in $names) {
    Write-Output "Hello, $name!"
}
```

**Use an index with a foreach loop:**

```powershell
$servers = @(
    "WEB01"
    "WEB02"
    "DB01"
)

for ($i = 0; $i -lt $servers.Count; $i++) {
    Write-Output "Index: $i | Server: $($servers[$i])"
}
```

Use `foreach` when the index is not required. Use an indexed `for` loop when you need to access or modify elements by position.

# 🗁 Foreach-Object

`ForEach-Object` is a PowerShell cmdlet that processes objects received through the pipeline.

It is useful when working directly with command output.

**Basic example:**

```powershell
$names = @(
    "Alice"
    "Bob"
    "Charlie"
)

$names | ForEach-Object {
    Write-Output $_
}
```

The automatic variable `$_` represents the current pipeline object.

**Use a named variable with the process parameter:**

```powershell
Get-Process | ForEach-Object -Process {
    Write-Output $_.ProcessName
}
```

**Display process names and IDs:**

```powershell
Get-Process | ForEach-Object {
    Write-Output "Name: $($_.ProcessName), PID: $($_.Id)"
}
```

**Use the `-MemberName` parameter:**

```powershell
Get-Process | ForEach-Object -MemberName ProcessName
```

**Process files in a directory:**

```powershell
Get-ChildItem -Path "C:\Logs" -File |
    ForEach-Object {
        Write-Output "File: $($_.Name)"
        Write-Output "Size: $($_.Length) bytes"
    }
```

**Use `-Begin`, `-Process`, and `-End`:**

```powershell
1..5 | ForEach-Object -Begin {
    Write-Output "Starting processing."
    $total = 0
}
-Process {
    $total += $_
    Write-Output "Processing: $_"
}
-End {
    Write-Output "Total: $total"
}
```

The three script blocks have different responsibilities:

* `Begin`: Runs once before pipeline processing.
* `Process`: Runs for each incoming object.
* `End`: Runs once after pipeline processing.

# 🗁 Foreach vs ForEach-Object

Both constructs process collections, but they work differently.

| Feature | `foreach` statement | `ForEach-Object` cmdlet |
|---|---|---|
| Type | Language statement | Pipeline cmdlet |
| Input | Collection expression | Pipeline objects |
| Processing | Iterates over collection items | Processes incoming objects |
| Variable | Named iteration variable | Usually `$_` or `$PSItem` |
| Pipeline integration | Not directly pipeline-driven | Designed for pipelines |
| Typical use | Arrays and collections | Command output and streams |

**Using foreach:**

```powershell
$processes = Get-Process

foreach ($process in $processes) {
    Write-Output $process.ProcessName
}
```

**Using ForEach-Object:**

```powershell
Get-Process | ForEach-Object {
    Write-Output $_.ProcessName
}
```

Use the `foreach` statement for straightforward collection iteration. Use `ForEach-Object` when processing objects as they flow through a pipeline.

# 🗁 While Loop

The `while` loop executes a block repeatedly while its condition evaluates to `$true`.

**Syntax:**

```powershell
while (condition) {
    # Code to execute
}
```

**Basic example:**

```powershell
$count = 1

while ($count -le 5) {
    Write-Output $count

    $count++
}
```

**Count backward:**

```powershell
$count = 5

while ($count -ge 1) {
    Write-Output $count

    $count--
}
```

**Repeat until a condition changes:**

```powershell
$isRunning = $true
$count = 0

while ($isRunning) {
    Write-Output "Processing..."

    $count++

    if ($count -ge 3) {
        $isRunning = $false
    }
}
```

**Read user input repeatedly:**

```powershell
$inputValue = ""

while ($inputValue -ne "exit") {
    $inputValue = Read-Host "Enter a command (exit to quit)"

    Write-Output "You entered: $inputValue"
}
```

**Wait until a file exists:**

```powershell
$file = "C:\Logs\ready.txt"

while (-not (Test-Path $file)) {
    Write-Output "Waiting for file..."

    Start-Sleep -Seconds 2
}

Write-Output "File detected."
```

A `while` loop can execute zero times if its initial condition is false.

# 🗁 Do-While Loop

The `do-while` loop executes its block first and checks the condition afterward.

Therefore, its block always executes at least once.

**Syntax:**

```powershell
do {
    # Code to execute
}
while (condition)
```

**Basic example:**

```powershell
$count = 1

do {
    Write-Output $count

    $count++
}
while ($count -le 5)
```

**Read input at least once:**

```powershell
do {
    $username = Read-Host "Enter username"
}
while ([string]::IsNullOrWhiteSpace($username))

Write-Output "Username: $username"
```

**Repeat while a service is stopped:**

```powershell
do {
    $service = Get-Service -Name "Spooler"

    Write-Output "Service status: $($service.Status)"

    if ($service.Status -ne "Running") {
        Start-Sleep -Seconds 3
    }
}
while ($service.Status -ne "Running")
```

Use a timeout or retry limit when waiting for external conditions so the script cannot wait indefinitely.

# 🗁 Do-Until Loop

The `do-until` loop executes its block at least once and continues until its condition evaluates to `$true`.

**Syntax:**

```powershell
do {
    # Code to execute
}
until (condition)
```

**Basic example:**

```powershell
$count = 1

do {
    Write-Output $count

    $count++
}
until ($count -gt 5)
```

**Read input until valid:**

```powershell
do {
    $inputValue = Read-Host "Enter a number"

    $number = 0

    $isValid = [int]::TryParse(
        $inputValue,
        [ref]$number
    )
}
until ($isValid)

Write-Output "Valid number: $number"
```

**Wait until a file exists:**

```powershell
$file = "C:\Logs\ready.txt"

do {
    Write-Output "Checking file..."

    Start-Sleep -Seconds 2
}
until (Test-Path $file)

Write-Output "File detected."
```

# 🗁 While vs Do-While vs Do-Until

| Loop | Condition checked | Minimum executions | Continues when |
|---|---|---:|---|
| `while` | Before execution | 0 | Condition is true |
| `do-while` | After execution | 1 | Condition is true |
| `do-until` | After execution | 1 | Condition is false |

**Execution flow:**

```mermaid
flowchart TD
    A["Start"] --> B{"Loop Type?"}
    B -->|While| C{"Condition True?"}
    C -->|Yes| D["Execute Block"]
    C -->|No| E["Exit Loop"]
    D --> C
    B -->|Do-While| F["Execute Block"]
    F --> G{"Condition True?"}
    G -->|Yes| F
    G -->|No| E
    B -->|Do-Until| H["Execute Block"]
    H --> I{"Condition True?"}
    I -->|No| H
    I -->|Yes| E
```

# 🗁 Break Statement

The `break` statement immediately terminates the current loop.

**Basic example:**

```powershell
for ($i = 1; $i -le 10; $i++) {
    if ($i -eq 5) {
        break
    }

    Write-Output $i
}
```

**Find a value and stop searching:**

```powershell
$numbers = @(10, 20, 30, 40, 50)

foreach ($number in $numbers) {
    if ($number -eq 30) {
        Write-Output "Value found: $number"

        break
    }
}
```

**Stop a while loop:**

```powershell
$count = 1

while ($true) {
    Write-Output $count

    if ($count -ge 5) {
        break
    }

    $count++
}
```

**Break from a nested loop:**

```powershell
for ($i = 1; $i -le 3; $i++) {
    for ($j = 1; $j -le 3; $j++) {
        if ($j -eq 2) {
            break
        }

        Write-Output "i=$i, j=$j"
    }
}
```

In nested loops, an ordinary `break` exits the innermost loop.

**Use a loop label:**

```powershell
:outer for ($i = 1; $i -le 3; $i++) {
    for ($j = 1; $j -le 3; $j++) {
        if ($i -eq 2 -and $j -eq 2) {
            break outer
        }

        Write-Output "i=$i, j=$j"
    }
}
```

A labeled `break` can terminate the specified enclosing loop.

# 🗁 Continue Statement

The `continue` statement skips the remaining statements in the current iteration and moves to the next iteration.

**Basic example:**

```powershell
for ($i = 1; $i -le 5; $i++) {
    if ($i -eq 3) {
        continue
    }

    Write-Output $i
}
```

**Skip even numbers:**

```powershell
for ($i = 1; $i -le 10; $i++) {
    if ($i % 2 -eq 0) {
        continue
    }

    Write-Output $i
}
```

**Skip empty values:**

```powershell
$names = @(
    "Alice"
    ""
    "Bob"
    ""
    "Charlie"
)

foreach ($name in $names) {
    if ([string]::IsNullOrWhiteSpace($name)) {
        continue
    }

    Write-Output $name
}
```

**Skip files with a specific extension:**

```powershell
Get-ChildItem -Path "C:\Logs" -File |
    ForEach-Object {
        if ($_.Extension -eq ".tmp") {
            return
        }

        Write-Output $_.Name
    }
```

Inside a `ForEach-Object` script block, `return` exits the current script block invocation, allowing the pipeline to process the next object. The `continue` statement has special loop-flow behavior in PowerShell and should not be used as a substitute for this pattern inside pipeline script blocks.

# 🗁 Return Statement

The `return` statement exits the current scope, such as a function or script block.

It is commonly used to stop processing and return a value.

**Example:**

```powershell
function Get-Status {
    $isActive = $true

    if ($isActive) {
        return "Active"
    }

    return "Inactive"
}

$status = Get-Status

Write-Output $status
```

**Return from a function early:**

```powershell
function Get-User {
    param(
        [string]$Username
    )

    if ([string]::IsNullOrWhiteSpace($Username)) {
        return $null
    }

    return "User: $Username"
}

Get-User -Username "Alice"
```

Unlike some programming languages, PowerShell functions can emit multiple objects through the success output stream. `return` does not mean that only one value can ever be emitted by a function.

# 🗁 Nested Loops

A nested loop is a loop placed inside another loop.

**Basic nested loops:**

```powershell
for ($i = 1; $i -le 3; $i++) {
    for ($j = 1; $j -le 3; $j++) {
        Write-Output "Row: $i, Column: $j"
    }
}
```

**Generate a multiplication grid:**

```powershell
for ($i = 1; $i -le 5; $i++) {
    for ($j = 1; $j -le 5; $j++) {
        $result = $i * $j

        Write-Output "$i x $j = $result"
    }
}
```

**Iterate through departments and employees:**

```powershell
$departments = @{
    IT = @("Alice", "Bob")
    HR = @("Charlie", "David")
    Finance = @("Eve", "Frank")
}

foreach ($department in $departments.Keys) {
    Write-Output "Department: $department"

    foreach ($employee in $departments[$department]) {
        Write-Output "Employee: $employee"
    }
}
```

Nested loops can increase execution time because the inner loop executes for every iteration of the outer loop.

# 🗁 Iterate Through Hashtables

Use a `foreach` loop to process key-value pairs in a hashtable.

**Basic example:**

```powershell
$user = @{
    Name = "Alice"
    Role = "Developer"
    Department = "IT"
}

foreach ($key in $user.Keys) {
    Write-Output "$key : $($user[$key])"
}
```

**Iterate through key-value entries:**

```powershell
$configuration = @{
    Environment = "Production"
    Port = 8080
    Debug = $false
}

foreach ($entry in $configuration.GetEnumerator()) {
    Write-Output "$($entry.Key) = $($entry.Value)"
}
```

**Filter hashtable entries:**

```powershell
$settings = @{
    Development = "localhost"
    Testing = "test.example.com"
    Production = "app.example.com"
}

foreach ($entry in $settings.GetEnumerator()) {
    if ($entry.Key -ne "Development") {
        Write-Output "$($entry.Key): $($entry.Value)"
    }
}
```

# 🗁 Iterate Through Files and Directories

PowerShell loops are useful for processing filesystem objects.

**List files in a directory:**

```powershell
$files = Get-ChildItem -Path "C:\Logs" -File

foreach ($file in $files) {
    Write-Output $file.Name
}
```

**Display file sizes:**

```powershell
$files = Get-ChildItem -Path "C:\Logs" -File

foreach ($file in $files) {
    $sizeMB = [math]::Round($file.Length / 1MB, 2)

    Write-Output "$($file.Name): $sizeMB MB"
}
```

**Find large files:**

```powershell
$files = Get-ChildItem -Path "C:\Logs" -File -Recurse

foreach ($file in $files) {
    if ($file.Length -gt 100MB) {
        Write-Output "Large file: $($file.FullName)"
    }
}
```

**Process only text files:**

```powershell
Get-ChildItem -Path "C:\Logs" -File -Filter "*.txt" |
    ForEach-Object {
        Write-Output "Processing: $($_.FullName)"
    }
```

**Rename files with a prefix:**

```powershell
$files = Get-ChildItem -Path "C:\Temp" -File

foreach ($file in $files) {
    $newName = "backup-$($file.Name)"

    Rename-Item -Path $file.FullName -NewName $newName -WhatIf
}
```

The `-WhatIf` parameter previews the operation without performing the rename. Remove it only after verifying the proposed changes.

# 🗁 Iterate Through Services

Use loops to inspect multiple Windows services.

**Display service statuses:**

```powershell
$serviceNames = @(
    "Spooler"
    "wuauserv"
    "BITS"
)

foreach ($name in $serviceNames) {
    $service = Get-Service -Name $name -ErrorAction SilentlyContinue

    if ($null -ne $service) {
        Write-Output "$($service.Name): $($service.Status)"
    }
    else {
        Write-Output "$name : Not found"
    }
}
```

**Find stopped services:**

```powershell
$services = Get-Service

foreach ($service in $services) {
    if ($service.Status -eq "Stopped") {
        Write-Output "Stopped service: $($service.Name)"
    }
}
```

**Start selected services:**

```powershell
$serviceNames = @(
    "Spooler"
    "BITS"
)

foreach ($name in $serviceNames) {
    $service = Get-Service -Name $name -ErrorAction SilentlyContinue

    if ($null -ne $service -and $service.Status -ne "Running") {
        Start-Service -Name $name

        Write-Output "Start requested: $name"
    }
}
```

Starting services may require administrative privileges. Some services also have dependencies or startup restrictions.

# 🗁 Iterate Through Processes

Use loops to inspect running processes.

**Display process names:**

```powershell
$processes = Get-Process

foreach ($process in $processes) {
    Write-Output $process.ProcessName
}
```

**Find processes using high memory:**

```powershell
$processes = Get-Process

foreach ($process in $processes) {
    $memoryMB = [math]::Round(
        $process.WorkingSet64 / 1MB,
        2
    )

    if ($memoryMB -gt 500) {
        Write-Output "$($process.ProcessName): $memoryMB MB"
    }
}
```

**Find processes using high CPU time:**

```powershell
$processes = Get-Process

foreach ($process in $processes) {
    if ($null -ne $process.CPU -and $process.CPU -gt 100) {
        Write-Output "$($process.ProcessName): $($process.CPU) seconds"
    }
}
```

The `CPU` property represents accumulated processor time in seconds, not instantaneous CPU utilization.

# 🗁 Retry Loops

Retry loops repeat an operation when it fails or when a required condition is not satisfied.

**Basic retry pattern:**

```powershell
$maxRetries = 3
$attempt = 0
$success = $false

while (($attempt -lt $maxRetries) -and (-not $success)) {
    $attempt++

    Write-Output "Attempt $attempt"

    try {
        $response = Invoke-WebRequest `
            -Uri "https://example.com" `
            -TimeoutSec 10 `
            -ErrorAction Stop

        $success = $true
    }
    catch {
        Write-Output "Request failed: $($_.Exception.Message)"

        if ($attempt -lt $maxRetries) {
            Start-Sleep -Seconds 2
        }
    }
}

if ($success) {
    Write-Output "Request completed successfully."
}
else {
    Write-Output "All retry attempts failed."
}
```

**Retry with increasing delay:**

```powershell
$maxRetries = 4

for ($attempt = 1; $attempt -le $maxRetries; $attempt++) {
    try {
        Write-Output "Attempt $attempt"

        # Replace with the operation to retry.
        $result = Get-Service -Name "Spooler" -ErrorAction Stop

        Write-Output "Operation successful."
        break
    }
    catch {
        if ($attempt -eq $maxRetries) {
            throw
        }

        $delay = [math]::Pow(2, $attempt)

        Write-Output "Retrying in $delay seconds."

        Start-Sleep -Seconds $delay
    }
}
```

Retry only operations that are safe to repeat. For operations that modify external systems, consider idempotency and partial execution before retrying.

# 🗁 Loop Control Flow

The following diagram illustrates a typical loop execution cycle.

```mermaid
flowchart TD
    A["Initialize"] --> B{"Condition True?"}
    B -->|Yes| C["Execute Loop Body"]
    C --> D{"Break Requested?"}
    D -->|Yes| F["Exit Loop"]
    D -->|No| E{"Continue Requested?"}
    E -->|Yes| G["Next Iteration"]
    E -->|No| H["Update Loop State"]
    H --> B
    G --> B
    B -->|No| F
    F --> I["Continue Script"]
```

# 🗁 Performance Considerations

The choice of loop construct can affect script performance and memory consumption.

**Avoid repeatedly querying the same collection:**

```powershell
# Less efficient
for ($i = 0; $i -lt (Get-ChildItem -Path "C:\Logs").Count; $i++) {
    Write-Output $i
}
```

Store the collection first:

```powershell
# Better
$files = Get-ChildItem -Path "C:\Logs"

for ($i = 0; $i -lt $files.Count; $i++) {
    Write-Output $files[$i].Name
}
```

**Prefer pipeline processing for large command outputs when appropriate:**

```powershell
Get-ChildItem -Path "C:\Logs" -File -Recurse |
    ForEach-Object {
        Write-Output $_.FullName
    }
```

**Avoid unnecessary output inside performance-sensitive loops:**

```powershell
$results = [System.Collections.Generic.List[int]]::new()

for ($i = 1; $i -le 10000; $i++) {
    $results.Add($i)
}

Write-Output $results
```

Using a generic list can be more efficient than repeatedly expanding an array when adding many elements.

**Avoid unnecessary nested loops:**

```powershell
$users = @("Alice", "Bob", "Charlie")
$roles = @("Admin", "Developer", "Tester")

foreach ($user in $users) {
    foreach ($role in $roles) {
        Write-Output "$user - $role"
    }
}
```

The example generates every possible user-role combination. If only corresponding pairs are needed, use an indexed loop or structured objects instead.

# 🗁 Common Loop Mistakes

**Forgetting to update the counter:**

```powershell
# Incorrect: the condition never changes
$count = 1

while ($count -le 5) {
    Write-Output $count
}
```

Correct:

```powershell
$count = 1

while ($count -le 5) {
    Write-Output $count

    $count++
}
```

**Incorrect loop boundary:**

```powershell
# Executes only four times
for ($i = 1; $i -lt 5; $i++) {
    Write-Output $i
}
```

To include five:

```powershell
for ($i = 1; $i -le 5; $i++) {
    Write-Output $i
}
```

**Using the wrong condition in do-until:**

```powershell
$count = 1

do {
    Write-Output $count

    $count++
}
until ($count -le 5)
```

The condition is already true after the first increment, so the loop exits immediately.

Correct:

```powershell
$count = 1

do {
    Write-Output $count

    $count++
}
until ($count -gt 5)
```

**Modifying a collection while iterating over it:**

Avoid removing elements directly from a collection while iterating through that same collection. Iterate over a separate snapshot or construct a filtered result.

```powershell
$numbers = @(1, 2, 3, 4, 5)

$filteredNumbers = @(
    foreach ($number in $numbers) {
        if ($number -ne 3) {
            $number
        }
    }
)

$filteredNumbers
```

**Confusing `continue` inside pipeline script blocks:**

Inside a `ForEach-Object` script block, use `return` to skip the current invocation when appropriate.

```powershell
1..5 | ForEach-Object {
    if ($_ -eq 3) {
        return
    }

    Write-Output $_
}
```

# 🗁 Best Practices

* Choose the loop construct that matches the problem.
* Use `for` when an index or a specific iteration count is required.
* Use `foreach` for straightforward collection processing.
* Use `ForEach-Object` when processing pipeline objects.
* Use `while` when a condition must be checked before each iteration.
* Use `do-while` or `do-until` when the loop body must execute at least once.
* Always ensure loop conditions eventually become false unless an intentional infinite loop is required.
* Use `break` to terminate a loop and `continue` to skip an iteration.
* Use labeled loop control only when necessary in nested loops.
* Use retry limits and timeouts for operations that depend on external resources.
* Avoid unnecessary nested loops for large datasets.
* Store expensive command output in variables when it must be reused.
* Avoid modifying collections while directly iterating over them.
* Use pipeline processing when it improves readability and object flow.
* Consider memory consumption when processing large collections.
* Use `try-catch` for operations that can fail during loop execution.
* Keep loop bodies focused and move reusable logic into functions.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell Files and Directories](./06-files-and-directories.md)
