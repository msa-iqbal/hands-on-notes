# Windows PowerShell Basics

Windows PowerShell is a command-line shell and scripting language designed for system administration, automation, and configuration management.

PowerShell provides access to Windows services, processes, filesystems, networking, registry settings, event logs, and other operating system components.

Modern PowerShell is built on .NET and is available across Windows, Linux, and macOS.

# 🗁 What Is PowerShell?

PowerShell combines two major capabilities:

* **Command-line shell:** Executes commands and administrative operations.
* **Scripting language:** Automates tasks using variables, conditions, loops, functions, and modules.

Unlike traditional command-line environments that primarily exchange text, PowerShell commands exchange structured .NET objects through the pipeline.

# 🗁 Windows PowerShell vs PowerShell

There are two commonly encountered PowerShell implementations.

| Feature | Windows PowerShell | PowerShell |
|---|---|---|
| Original release | Windows PowerShell 1.0 | PowerShell Core 6.0 |
| Runtime | .NET Framework | Modern .NET |
| Platform | Windows | Windows, Linux, macOS |
| Executable | `powershell.exe` | `pwsh.exe` |
| Current development | Legacy maintenance | Actively developed |
| Typical use | Windows administration and legacy scripts | Cross-platform automation |

Windows PowerShell 5.1 is included with supported Windows installations.

PowerShell 7 and later versions are installed separately and can coexist with Windows PowerShell 5.1.

# 🗁 Open PowerShell

PowerShell can be opened through several methods.

**Start Menu**

1. Open Start.
2. Search for PowerShell.
3. Select Windows PowerShell or PowerShell.

**Run Dialog**

Open Windows PowerShell:

```text
powershell
```

Open PowerShell 7:

```text
pwsh
```

**Command Prompt**

```cmd
powershell
```

Or:

```cmd
pwsh
```

**Windows Terminal**

Windows Terminal supports multiple command-line profiles, including PowerShell, Command Prompt, and other shells.

# 🗁 Run PowerShell as Administrator

Administrative tasks may require elevated privileges.

To open an elevated PowerShell session:

1. Open Start.
2. Search for PowerShell.
3. Right-click the application.
4. Select **Run as administrator**.
5. Approve the User Account Control prompt.

Check whether the current PowerShell session is elevated:

```powershell
$currentIdentity = [Security.Principal.WindowsIdentity]::GetCurrent()

$principal = [Security.Principal.WindowsPrincipal]::new($currentIdentity)

$principal.IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator
)
```

The result is `True` when the current process has an elevated administrator token.

# 🗁 PowerShell Command Structure

PowerShell commands are commonly called cmdlets.

Cmdlets generally follow a consistent naming convention:

```text
Verb-Noun
```

Examples:

| Cmdlet | Purpose |
|---|---|
| `Get-Process` | Retrieve running processes |
| `Get-Service` | Retrieve services |
| `Get-Location` | Display current location |
| `Set-Location` | Change current location |
| `New-Item` | Create an item |
| `Remove-Item` | Remove an item |
| `Copy-Item` | Copy an item |
| `Move-Item` | Move an item |
| `Get-Command` | Discover commands |
| `Get-Help` | Display command documentation |

Cmdlet names are generally case-insensitive.

These commands perform the same operation:

```powershell
Get-Process
get-process
GET-PROCESS
```

# 🗁 Discover Available Commands

Use `Get-Command` to discover commands available in the current session.

List all available commands:

```powershell
Get-Command
```

Find commands related to services:

```powershell
Get-Command *Service*
```

Find commands related to networking:

```powershell
Get-Command *Net*
```

Find commands with a specific verb:

```powershell
Get-Command -Verb Get
```

Find commands with a specific noun:

```powershell
Get-Command -Noun Process
```

Inspect a command:

```powershell
Get-Command Get-Process
```

# 🗁 Get Help and Documentation

PowerShell provides the `Get-Help` cmdlet for command documentation.

Display basic help:

```powershell
Get-Help Get-Process
```

Display detailed help:

```powershell
Get-Help Get-Process -Detailed
```

Display complete help:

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

Update locally installed help files from an elevated or appropriately configured session:

```powershell
Update-Help
```

Some help content may require an internet connection or additional permissions.

# 🗁 PowerShell Aliases

Aliases provide shorter names for commonly used commands.

List aliases:

```powershell
Get-Alias
```

Examples:

| Alias | Actual Cmdlet |
|---|---|
| `ls` | `Get-ChildItem` |
| `dir` | `Get-ChildItem` |
| `cd` | `Set-Location` |
| `pwd` | `Get-Location` |
| `cat` | `Get-Content` |
| `type` | `Get-Content` |
| `cp` | `Copy-Item` |
| `mv` | `Move-Item` |
| `rm` | `Remove-Item` |
| `cls` | `Clear-Host` |

Inspect an alias:

```powershell
Get-Alias ls
```

Create a temporary alias:

```powershell
Set-Alias ll Get-ChildItem
```

Remove an alias:

```powershell
Remove-Item Alias:ll
```

Aliases created interactively are generally limited to the current session unless configured in a PowerShell profile.

# 🗁 PowerShell Execution Environment

PowerShell maintains an execution environment containing variables, functions, aliases, modules, and other session information.

Display the current PowerShell version:

```powershell
$PSVersionTable
```

Display the PowerShell edition:

```powershell
$PSVersionTable.PSEdition
```

Display the current host:

```powershell
$Host
```

Display the current computer name:

```powershell
$env:COMPUTERNAME
```

Display the current username:

```powershell
$env:USERNAME
```

Display the current user profile directory:

```powershell
$env:USERPROFILE
```

# 🗁 Working with the Filesystem

PowerShell provides commands for navigating and managing files and directories.

Display the current directory:

```powershell
Get-Location
```

List files and directories:

```powershell
Get-ChildItem
```

Change directory:

```powershell
Set-Location C:\Windows
```

Move to the parent directory:

```powershell
Set-Location ..
```

Return to the home directory:

```powershell
Set-Location $HOME
```

Create a directory:

```powershell
New-Item -Path C:\Temp\Reports -ItemType Directory
```

Create a file:

```powershell
New-Item -Path C:\Temp\example.txt -ItemType File
```

Read file content:

```powershell
Get-Content C:\Temp\example.txt
```

Copy a file:

```powershell
Copy-Item C:\Temp\example.txt C:\Temp\example-copy.txt
```

Move a file:

```powershell
Move-Item C:\Temp\example-copy.txt C:\Temp\Reports\
```

Remove a file:

```powershell
Remove-Item C:\Temp\example.txt
```

# 🗁 Working with Environment Variables

Environment variables provide configuration values to applications and processes.

Display all environment variables:

```powershell
Get-ChildItem Env:
```

Read an environment variable:

```powershell
$env:PATH
```

Read the temporary directory:

```powershell
$env:TEMP
```

Create a process-level environment variable:

```powershell
$env:APP_MODE = "Development"
```

Remove a process-level environment variable:

```powershell
Remove-Item Env:APP_MODE
```

Changes made this way normally affect only the current process and its child processes.

# 🗁 PowerShell Providers

PowerShell providers expose different data stores through a filesystem-like interface.

List available providers:

```powershell
Get-PSProvider
```

Common providers include:

| Provider | Purpose |
|---|---|
| FileSystem | Files and directories |
| Registry | Windows Registry |
| Environment | Environment variables |
| Alias | PowerShell aliases |
| Function | PowerShell functions |
| Variable | PowerShell variables |
| Certificate | Certificate stores |

List available drives:

```powershell
Get-PSDrive
```

Inspect the Registry provider:

```powershell
Get-ChildItem HKLM:\
```

Inspect environment variables through the provider:

```powershell
Get-ChildItem Env:
```

# 🗁 PowerShell Variables

Variables store values for later use.

PowerShell variables begin with the `$` character.

Create a string variable:

```powershell
$name = "Windows"
```

Create an integer variable:

```powershell
$version = 11
```

Create an array:

```powershell
$services = @(
    "Spooler",
    "BITS",
    "wuauserv"
)
```

Display a variable:

```powershell
$name
```

Display variable information:

```powershell
Get-Variable
```

Remove a variable:

```powershell
Remove-Variable name
```

# 🗁 PowerShell Comments

Comments explain commands and document scripts.

Single-line comment:

```powershell
# Display running processes
Get-Process
```

Multiline comment:

```powershell
<#
This script retrieves
Windows service information.
#>

Get-Service
```

Comments are ignored during script execution.

# 🗁 Command History

PowerShell maintains a history of commands entered during an interactive session.

Display command history:

```powershell
Get-History
```

Display the last five commands:

```powershell
Get-History -Count 5
```

Execute a previous history entry:

```powershell
Invoke-History -Id 3
```

Clear session history:

```powershell
Clear-History
```

PowerShell also supports persistent history through PSReadLine in commonly used interactive environments.

# 🗁 Clear the Console

Clear the current console display:

```powershell
Clear-Host
```

Equivalent alias:

```powershell
cls
```

This clears the visible console but does not erase the command history.

# 🗁 PowerShell Script Files

PowerShell scripts use the `.ps1` file extension.

Create a script file:

```powershell
New-Item -Path C:\Scripts\system-info.ps1 -ItemType File
```

Example script:

```powershell
$computer = $env:COMPUTERNAME
$user = $env:USERNAME
$date = Get-Date

Write-Output "Computer: $computer"
Write-Output "User: $user"
Write-Output "Date: $date"
```

Save the content as:

```text
C:\Scripts\system-info.ps1
```

Execute the script from PowerShell:

```powershell
C:\Scripts\system-info.ps1
```

You can also use the call operator:

```powershell
& "C:\Scripts\system-info.ps1"
```

# 🗁 Execution Policy Basics

PowerShell execution policy controls the conditions under which PowerShell loads configuration files and runs scripts.

Display the current execution policy:

```powershell
Get-ExecutionPolicy
```

Display policies at all scopes:

```powershell
Get-ExecutionPolicy -List
```

Common execution policies:

| Policy | Description |
|---|---|
| Restricted | Prevents script execution |
| AllSigned | Requires scripts and configuration files to be signed by a trusted publisher |
| RemoteSigned | Requires downloaded scripts to be signed by a trusted publisher |
| Unrestricted | Allows scripts to run, with prompts for some downloaded content |
| Bypass | Does not block scripts or display policy warnings |
| Undefined | No policy is configured at the specified scope |

Set the policy for the current user:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

Set the policy for the current process:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
```

Group Policy can override execution policy settings. Execution policy is a safety feature, not a security boundary.

# 🗁 PowerShell Modules

Modules extend PowerShell with additional commands, providers, and functionality.

List available modules:

```powershell
Get-Module -ListAvailable
```

Display currently loaded modules:

```powershell
Get-Module
```

Import a module:

```powershell
Import-Module Microsoft.PowerShell.Management
```

Remove a loaded module:

```powershell
Remove-Module Microsoft.PowerShell.Management
```

Discover module commands:

```powershell
Get-Command -Module Microsoft.PowerShell.Management
```

# 🗁 PowerShell Profiles

A PowerShell profile is a script that runs automatically when a PowerShell session starts.

Display the current user's profile path:

```powershell
$PROFILE
```

Check whether the profile exists:

```powershell
Test-Path $PROFILE
```

Create the profile directory and file if necessary:

```powershell
New-Item -ItemType File -Path $PROFILE -Force
```

Open the profile in Notepad:

```powershell
notepad $PROFILE
```

Example profile configuration:

```powershell
Set-Alias ll Get-ChildItem

function Get-ComputerInfoSummary {
    Get-CimInstance Win32_OperatingSystem |
        Select-Object Caption, Version, OSArchitecture
}
```

Reload the profile:

```powershell
. $PROFILE
```

Profiles are useful for configuring aliases, functions, environment settings, and interactive preferences.

# 🗁 PowerShell Best Practices

* Use descriptive variable and function names.
* Prefer cmdlets over external commands when practical.
* Use `Get-Help` before using unfamiliar commands.
* Use `Get-Command` to discover available functionality.
* Test administrative scripts in a safe environment.
* Avoid unnecessary use of administrator privileges.
* Handle errors explicitly in automation.
* Use structured objects instead of parsing formatted console text.
* Keep reusable scripts organized.
* Document scripts with meaningful comments.

# 🗁 Summary

PowerShell is a powerful shell and scripting environment for Windows administration and cross-platform automation.

Its command discovery, help system, aliases, providers, variables, modules, and script files provide the foundation for advanced administration.

Understanding these basics makes it easier to manage Windows systems and build reliable automation workflows.
