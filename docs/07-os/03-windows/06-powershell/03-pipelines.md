# PowerShell Pipelines

PowerShell pipelines allow commands to pass output directly to other commands for further processing.

The pipeline operator (`|`) connects commands, enabling administrators to retrieve, filter, transform, sort, group, and export data without creating intermediate files.

Unlike traditional text-based pipelines, PowerShell primarily passes structured .NET objects between commands.

# 🗁 What Is a PowerShell Pipeline?

A pipeline is a sequence of commands connected using the pipe operator.

Basic syntax:

```powershell
Command1 | Command2 | Command3
```

Each command receives input from the previous command and produces output for the next command.

Example:

```powershell
Get-Process | Where-Object CPU -gt 10
```

Execution flow:

1. `Get-Process` retrieves running processes.
2. `Where-Object` receives process objects.
3. The condition filters processes whose CPU property is greater than 10.
4. Matching process objects are returned.

# 🗁 Pipeline Operator

The pipe character (`|`) connects commands.

Retrieve services:

```powershell
Get-Service
```

Filter running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running"
```

Sort running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running" |
    Sort-Object Name
```

Select specific properties:

```powershell
Get-Service |
    Where-Object Status -eq "Running" |
    Sort-Object Name |
    Select-Object Name, DisplayName, Status
```

# 🗁 Object-Based Pipeline

PowerShell pipelines pass objects rather than simply passing formatted text.

For example:

```powershell
Get-Process
```

The command returns process objects containing properties and methods.

Inspect the object structure:

```powershell
Get-Process |
    Get-Member
```

Select individual properties:

```powershell
Get-Process |
    Select-Object Name, Id, WorkingSet64
```

The next command receives the original objects, not merely their displayed representation.

# 🗁 Pipeline Input Mechanisms

PowerShell cmdlets can accept pipeline input through different parameter binding mechanisms.

**ByValue**

The incoming object is bound to a parameter based on its object type.

Example:

```powershell
Get-Process |
    Stop-Process
```

`Stop-Process` accepts process objects through its `InputObject` parameter.

**ByPropertyName**

The incoming object's property names are matched with parameter names.

Example:

```powershell
Get-Process |
    Select-Object -First 1 |
    Select-Object -Property Name, Id
```

For practical inspection of pipeline binding, use:

```powershell
Get-Help Stop-Process -Full
```

Look for the `Value from pipeline` and `Value from pipeline by property name` descriptions in parameter documentation.

# 🗁 Where-Object Filtering

`Where-Object` filters pipeline objects using conditions.

Basic syntax:

```powershell
Command |
    Where-Object Property -Operator Value
```

Find running processes:

```powershell
Get-Process |
    Where-Object ProcessName -eq "explorer"
```

Find processes using more than 200 MB of memory:

```powershell
Get-Process |
    Where-Object WorkingSet64 -gt 200MB
```

Use a script block for multiple conditions:

```powershell
Get-Process |
    Where-Object {
        $_.WorkingSet64 -gt 100MB -and
        $_.CPU -gt 10
    }
```

The automatic variable `$_` represents the current pipeline object inside the script block.

# 🗁 Comparison Operators

PowerShell provides comparison operators for filtering objects.

| Operator | Meaning |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-ge` | Greater than or equal |
| `-lt` | Less than |
| `-le` | Less than or equal |
| `-like` | Wildcard comparison |
| `-notlike` | Negated wildcard comparison |
| `-match` | Regular expression match |
| `-notmatch` | Negated regular expression match |
| `-contains` | Collection contains a value |
| `-in` | Value exists in a collection |
| `-and` | Logical AND |
| `-or` | Logical OR |
| `-not` | Logical NOT |

Examples:

```powershell
Get-Service |
    Where-Object Status -eq "Running"
```

```powershell
Get-Process |
    Where-Object Name -like "chrome*"
```

```powershell
Get-Service |
    Where-Object {
        $_.Status -eq "Running" -or
        $_.Status -eq "Stopped"
    }
```

# 🗁 Select-Object in Pipelines

`Select-Object` extracts properties or limits the number of objects.

Select process information:

```powershell
Get-Process |
    Select-Object Name, Id, CPU
```

Select the first five processes:

```powershell
Get-Process |
    Select-Object -First 5
```

Select the five processes using the most memory:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 5
```

Create calculated properties:

```powershell
Get-Process |
    Select-Object Name, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

# 🗁 Sort-Object in Pipelines

`Sort-Object` arranges pipeline objects based on specified properties.

Sort services alphabetically:

```powershell
Get-Service |
    Sort-Object Name
```

Sort processes by CPU usage:

```powershell
Get-Process |
    Sort-Object CPU -Descending
```

Sort by multiple properties:

```powershell
Get-Service |
    Sort-Object Status, Name
```

Sort by calculated properties:

```powershell
Get-Process |
    Sort-Object {
        $_.WorkingSet64
    } -Descending
```

# 🗁 Group-Object in Pipelines

`Group-Object` organizes objects into groups based on property values.

Group services by status:

```powershell
Get-Service |
    Group-Object Status
```

Group processes by name:

```powershell
Get-Process |
    Group-Object ProcessName
```

Display group names and counts:

```powershell
Get-Process |
    Group-Object ProcessName |
    Select-Object Name, Count
```

Group objects using multiple properties:

```powershell
Get-Service |
    Group-Object Status, StartType
```

# 🗁 Measure-Object in Pipelines

`Measure-Object` calculates statistics for pipeline objects.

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

Calculate process memory statistics:

```powershell
Get-Process |
    Measure-Object WorkingSet64 -Average -Maximum -Minimum
```

Count running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running" |
    Measure-Object
```

# 🗁 ForEach-Object

`ForEach-Object` processes each object received through the pipeline.

Basic syntax:

```powershell
Command |
    ForEach-Object {
        # Process the current object
    }
```

Display process names:

```powershell
Get-Process |
    ForEach-Object {
        $_.Name
    }
```

Display process names and IDs:

```powershell
Get-Process |
    ForEach-Object {
        "$($_.Name) - $($_.Id)"
    }
```

Calculate process memory in megabytes:

```powershell
Get-Process |
    ForEach-Object {
        [PSCustomObject]@{
            Name = $_.Name
            MemoryMB = [math]::Round(
                $_.WorkingSet64 / 1MB, 2
            )
        }
    }
```

# 🗁 Invoke-Expression vs ForEach-Object

`ForEach-Object` is designed to process each object in a pipeline.

Example:

```powershell
Get-Process |
    Where-Object WorkingSet64 -gt 100MB |
    ForEach-Object {
        Write-Output $_.Name
    }
```

This approach preserves object-based processing and avoids dynamically executing command strings.

# 🗁 Tee-Object

`Tee-Object` sends pipeline output to a file or variable while continuing the pipeline.

Save service information and display it:

```powershell
Get-Service |
    Tee-Object -FilePath C:\Temp\services.txt
```

Store output in a variable:

```powershell
Get-Process |
    Tee-Object -Variable processes |
    Select-Object -First 5
```

Inspect the stored objects:

```powershell
$processes
```

# 🗁 Export-Csv in Pipelines

`Export-Csv` converts pipeline objects into CSV records.

Export process information:

```powershell
Get-Process |
    Select-Object Name, Id, CPU |
    Export-Csv C:\Temp\processes.csv -NoTypeInformation
```

Export running services:

```powershell
Get-Service |
    Where-Object Status -eq "Running" |
    Select-Object Name, DisplayName, Status |
    Export-Csv C:\Temp\running-services.csv -NoTypeInformation
```

# 🗁 ConvertTo-Json in Pipelines

`ConvertTo-Json` converts PowerShell objects into JSON text.

Convert process information:

```powershell
Get-Process |
    Select-Object Name, Id, CPU |
    ConvertTo-Json
```

Save JSON output:

```powershell
Get-Service |
    Select-Object Name, Status |
    ConvertTo-Json |
    Set-Content C:\Temp\services.json
```

Use `-Depth` when serializing nested objects:

```powershell
Get-CimInstance Win32_OperatingSystem |
    ConvertTo-Json -Depth 4
```

# 🗁 Format Commands in Pipelines

PowerShell provides formatting cmdlets for displaying output.

**Format-Table**

```powershell
Get-Process |
    Select-Object Name, Id, CPU |
    Format-Table -AutoSize
```

**Format-List**

```powershell
Get-Service -Name Spooler |
    Format-List *
```

**Format-Wide**

```powershell
Get-Process |
    Format-Wide Name -Column 4
```

Formatting cmdlets are intended for presentation. Avoid using their formatted output as input for further object processing.

# 🗁 Out-File in Pipelines

`Out-File` writes pipeline output to a text file.

```powershell
Get-Service |
    Out-File C:\Temp\services.txt
```

Append output:

```powershell
Get-Date |
    Out-File C:\Temp\services.txt -Append
```

For structured data exchange, prefer `Export-Csv` or `ConvertTo-Json`.

# 🗁 Pipeline Error Handling

Pipeline commands can generate errors during execution.

Use `-ErrorAction` to control how many non-terminating errors are handled.

Continue after an error:

```powershell
Get-Item C:\MissingFile.txt -ErrorAction Continue
```

Suppress error messages:

```powershell
Get-Item C:\MissingFile.txt -ErrorAction SilentlyContinue
```

Stop on an error:

```powershell
Get-Item C:\MissingFile.txt -ErrorAction Stop
```

Use `try` and `catch` for terminating errors:

```powershell
try {
    Get-Item C:\MissingFile.txt -ErrorAction Stop
}
catch {
    Write-Output "File could not be found."
}
```

# 🗁 Pipeline Execution and Performance

PowerShell pipelines can process objects as they become available rather than requiring every command to create a complete output collection first.

However, pipeline performance depends on:

* Number of objects.
* Object complexity.
* Number of pipeline stages.
* Command implementation.
* Filtering and transformation operations.
* External application execution.

Use early filtering to reduce unnecessary processing.

Less efficient approach:

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Where-Object WorkingSet64 -gt 100MB
```

More efficient approach:

```powershell
Get-Process |
    Where-Object WorkingSet64 -gt 100MB |
    Sort-Object WorkingSet64 -Descending
```

The second example filters objects before sorting them.

# 🗁 Practical Pipeline Examples

**Find the Five Largest Processes**

```powershell
Get-Process |
    Sort-Object WorkingSet64 -Descending |
    Select-Object -First 5 Name, Id,
        @{Name = "MemoryMB"; Expression = {
            [math]::Round($_.WorkingSet64 / 1MB, 2)
        }}
```

**Find Stopped Automatic Services**

```powershell
Get-CimInstance Win32_Service |
    Where-Object {
        $_.State -eq "Stopped" -and
        $_.StartMode -eq "Auto"
    } |
    Select-Object Name, DisplayName, State, StartMode
```

**Find Large Log Files**

```powershell
Get-ChildItem C:\Windows\Logs -File -Recurse |
    Where-Object Length -gt 10MB |
    Sort-Object Length -Descending |
    Select-Object FullName, Length
```

**Export Failed System Events**

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "System"
    Level = 1, 2
} -MaxEvents 100 |
    Select-Object TimeCreated, Id, ProviderName, Message |
    Export-Csv C:\Temp\system-errors.csv -NoTypeInformation
```

**Count Services by Status**

```powershell
Get-Service |
    Group-Object Status |
    Select-Object Name, Count
```

# 🗁 Pipeline Best Practices

* Filter objects as early as practical.
* Use structured objects instead of parsing console text.
* Select only the properties required by later commands.
* Use `Get-Member` to inspect unfamiliar objects.
* Use `ForEach-Object` for per-object processing.
* Use formatting cmdlets only at the presentation stage.
* Use `Tee-Object` when output must be inspected and saved.
* Handle errors explicitly in administrative pipelines.
* Avoid unnecessary pipeline stages.
* Test destructive operations before execution.

# 🗁 Summary

PowerShell pipelines connect commands through the `|` operator and pass structured objects between processing stages.

Filtering, sorting, selecting, grouping, measuring, transforming, and exporting objects are fundamental pipeline operations.

Mastering pipelines enables concise administrative commands and provides a foundation for reusable PowerShell scripts and automation.
