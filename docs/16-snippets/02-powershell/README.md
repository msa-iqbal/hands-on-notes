# PowerShell Snippets

PowerShell is a cross-platform command-line shell, scripting language, and automation framework designed for system administration, configuration management, and task automation.

Unlike traditional text-based shells, PowerShell works with .NET objects through the pipeline. This makes it possible to retrieve, filter, transform, and manage structured information directly.

PowerShell is available on Windows, Linux, and macOS through PowerShell 7 and later. Windows PowerShell 5.1 remains available on supported Windows systems.

This section provides practical PowerShell snippets covering variables, conditions, loops, functions, arrays, hashtables, filesystem operations, processes, services, networking, registry management, and system administration.

# 🗁 Learning Objectives

After completing this section, you will be able to:

* Declare and manage PowerShell variables.
* Use conditional statements and comparison operators.
* Automate repetitive operations with loops.
* Create reusable functions and advanced functions.
* Work with arrays and hashtables.
* Manage files, directories, and filesystem permissions.
* Inspect and control processes and Windows services.
* Perform common networking operations.
* Read and modify Windows Registry values.
* Automate common system administration tasks.
* Build reusable scripts with error handling and logging.
* Work with objects and pipelines effectively.

# 🗁 Folder Structure

```text
02-powershell/
├── README.md
├── 01-variables.md
├── 02-conditions.md
├── 03-loops.md
├── 04-functions.md
├── 05-arrays-and-hashtables.md
├── 06-files-and-directories.md
├── 07-processes-and-services.md
├── 08-networking.md
├── 09-registry.md
└── 10-system-administration.md
```

# 🗁 Documentation Roadmap

| File | Topic | Description |
|---|---|---|
| `01-variables.md` | Variables | Variable declaration, assignment, types, scope, and environment variables |
| `02-conditions.md` | Conditions | Conditional statements, comparison operators, and logical operators |
| `03-loops.md` | Loops | `for`, `foreach`, `while`, and `do` loops |
| `04-functions.md` | Functions | Function declaration, parameters, return values, and reusable commands |
| `05-arrays-and-hashtables.md` | Arrays and Hashtables | Collection creation, manipulation, filtering, and iteration |
| `06-files-and-directories.md` | Files and Directories | File creation, copying, moving, searching, and deletion |
| `07-processes-and-services.md` | Processes and Services | Process inspection, termination, and service management |
| `08-networking.md` | Networking | Connectivity checks, DNS queries, HTTP requests, and network diagnostics |
| `09-registry.md` | Registry | Registry navigation, reading, creating, modifying, and deleting values |
| `10-system-administration.md` | System Administration | System information, monitoring, maintenance, and automation |

# 🗁 PowerShell Installation

PowerShell 7 and later can be installed on Windows, Linux, and macOS.

**Check the installed PowerShell version:**

```powershell
$PSVersionTable
```

**Display the PowerShell version number:**

```powershell
$PSVersionTable.PSVersion
```

**Check the PowerShell executable location:**

```powershell
Get-Command pwsh
```

**Launch PowerShell 7 from a terminal:**

```bash
pwsh
```

**Launch Windows PowerShell 5.1:**

```powershell
powershell.exe
```

PowerShell 7 generally uses `pwsh` as its executable, while Windows PowerShell 5.1 uses `powershell.exe`.

# 🗁 PowerShell Execution Policy

On Windows, PowerShell execution policies help control the conditions under which scripts can run.

**Display execution policies:**

```powershell
Get-ExecutionPolicy -List
```

**Display the effective execution policy:**

```powershell
Get-ExecutionPolicy
```

**Set the policy for the current user:**

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Execution policies are a safety feature, not a security boundary. Their availability and behavior vary by platform and organizational configuration.

# 🗁 PowerShell Command Discovery

PowerShell provides built-in commands for discovering available commands and their documentation.

**Find a command by name:**

```powershell
Get-Command Get-Process
```

**Search for commands containing a keyword:**

```powershell
Get-Command *Service*
```

**Display command information:**

```powershell
Get-Help Get-Process
```

**Display examples for a command:**

```powershell
Get-Help Get-Process -Examples
```

**Display complete command documentation:**

```powershell
Get-Help Get-Process -Full
```

**Update local help documentation:**

```powershell
Update-Help
```

Some help content may require an internet connection or administrative permissions to update.

# 🗁 PowerShell Object Pipeline

PowerShell passes .NET objects through the pipeline instead of relying exclusively on plain text.

**Display running processes:**

```powershell
Get-Process
```

**Filter processes by name:**

```powershell
Get-Process | Where-Object { $_.ProcessName -like "*chrome*" }
```

**Select specific properties:**

```powershell
Get-Process | Select-Object ProcessName, Id, CPU
```

**Sort processes by CPU usage:**

```powershell
Get-Process | Sort-Object CPU -Descending
```

**Display the five highest CPU-consuming processes:**

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 5 ProcessName, Id, CPU
```

The pipeline allows commands to process structured objects while preserving their properties and data types.

# 🗁 Common PowerShell Commands

| Command | Purpose |
|---|---|
| `Get-Command` | Discover available commands |
| `Get-Help` | Display command documentation |
| `Get-Location` | Display the current location |
| `Set-Location` | Change the current location |
| `Get-ChildItem` | List files and directories |
| `New-Item` | Create files and directories |
| `Copy-Item` | Copy files and directories |
| `Move-Item` | Move files and directories |
| `Remove-Item` | Remove files and directories |
| `Get-Content` | Read file contents |
| `Set-Content` | Replace file contents |
| `Add-Content` | Append file contents |
| `Get-Process` | Display processes |
| `Stop-Process` | Stop processes |
| `Get-Service` | Display services |
| `Start-Service` | Start services |
| `Stop-Service` | Stop services |
| `Restart-Service` | Restart services |
| `Test-Connection` | Test network connectivity |
| `Resolve-DnsName` | Resolve DNS records |
| `Invoke-WebRequest` | Make HTTP requests |
| `Invoke-RestMethod` | Work with REST APIs |
| `Get-ChildItem Env:` | Display environment variables |
| `Get-Date` | Display the current date and time |

# 🗁 Recommended Learning Sequence

Follow the files in their original order:

```mermaid
flowchart TD
    A["Variables"] --> B["Conditions"]
    B --> C["Loops"]
    C --> D["Functions"]
    D --> E["Arrays and Hashtables"]
    E --> F["Files and Directories"]
    F --> G["Processes and Services"]
    G --> H["Networking"]
    H --> I["Registry"]
    I --> J["System Administration"]
```

Start with variables and control flow, then learn reusable functions and data structures. Continue with filesystem operations, process management, networking, Registry operations, and system administration.

# 🗁 Practical Usage

PowerShell snippets are particularly useful for:

* Automating Windows administration tasks.
* Managing files and directories.
* Collecting system information.
* Managing Windows services and processes.
* Monitoring system resources.
* Managing users and groups.
* Automating application deployment.
* Interacting with REST APIs.
* Managing Windows Registry configuration.
* Performing repetitive maintenance operations.

# 🗁 Best Practices

* Use meaningful variable and function names.
* Prefer PowerShell cmdlets over external commands when suitable.
* Use the standard `Verb-Noun` naming convention for functions.
* Use `Get-Help` and `Get-Command` to understand unfamiliar commands.
* Prefer object properties over parsing formatted console output.
* Use `Where-Object` for filtering and `Select-Object` for selecting properties.
* Use `try`, `catch`, and `finally` for structured error handling.
* Validate user input before performing administrative operations.
* Use `-WhatIf` and `-Confirm` when supported for potentially destructive operations.
* Avoid hardcoding credentials and sensitive information.
* Use explicit paths when scripts operate on important files.
* Test scripts in a controlled environment before production deployment.
* Keep scripts modular and reusable.
* Document dependencies, required permissions, and expected behavior.
* Use PowerShell 7 for new cross-platform automation when compatible with the target environment.

# 🗁 Related Sections

* [Bash Snippets](../01-bash/README.md)
* [Code Editor Snippets](../03-code-editor/README.md)
* [JavaScript Snippets](../04-javascript/README.md)
* [TypeScript Snippets](../05-typescript/README.md)
