# Manage Environment Variables in Windows

Environment variables are dynamic named values maintained by the operating system and user sessions. They provide configuration information to applications, scripts, and system processes without requiring values to be hardcoded into programs.

Windows uses environment variables for settings such as system directories, temporary file locations, executable search paths, user profiles, and application configuration.

This guide explains how to view, create, modify, persist, and remove environment variables using Windows Settings, Command Prompt, PowerShell, and the Windows Registry.

# 🗁 Objectives

By completing this guide, you will be able to:

* Understand Windows environment variables and their scopes.
* View environment variables.
* Create user-level and system-level variables.
* Modify and remove environment variables.
* Configure the `PATH` variable.
* Manage environment variables using Command Prompt.
* Manage environment variables using PowerShell.
* Persist environment variable changes.
* Troubleshoot common configuration problems.

# 🗁 Requirements

* Windows 10, Windows 11, or Windows Server.
* A standard user account for user-level changes.
* Administrator privileges for system-level changes.
* Basic familiarity with Windows Command Prompt and PowerShell.

# 🗁 Understand Environment Variables

An environment variable is a key-value pair available to processes running in a particular environment.

For example:

```text
JAVA_HOME=C:\Program Files\Java\jdk-21
```

Here:

* `JAVA_HOME` is the variable name.
* `C:\Program Files\Java\jdk-21` is its value.

Applications can read the variable instead of relying on a hardcoded installation path.

Windows includes predefined environment variables, such as:

| Variable | Purpose |
|---|---|
| `%SystemRoot%` | Windows installation directory |
| `%windir%` | Windows directory |
| `%TEMP%` | Current user's temporary directory |
| `%TMP%` | Temporary file directory |
| `%USERPROFILE%` | Current user's profile directory |
| `%USERNAME%` | Current user's account name |
| `%COMPUTERNAME%` | Computer name |
| `%ProgramFiles%` | Program Files directory |
| `%APPDATA%` | Roaming application data directory |
| `%LOCALAPPDATA%` | Local application data directory |
| `%PATH%` | Directories searched for executable commands |

# 🗁 Understand Environment Variable Scopes

Windows environment variables generally have two persistent scopes.

**User environment variables**

User variables belong to a specific Windows account.

They are available to processes started in that user's environment.

Examples:

```text
JAVA_HOME=C:\Users\Developer\Java\jdk-21
APP_MODE=development
```

**System environment variables**

System variables apply to the computer and are available to processes across user accounts, subject to normal process environment inheritance.

Examples:

```text
JAVA_HOME=C:\Program Files\Java\jdk-21
NODE_HOME=C:\Program Files\nodejs
```

System-level modifications generally require administrator privileges.

**Process environment variables**

Every process also has its own environment block. A process inherits environment variables from its parent when it starts, but it can modify its own environment without changing the persistent user or system configuration.

```mermaid
flowchart TD
    A["Windows Environment"] --> B["System Variables"]
    A --> C["User Variables"]
    B --> D["Process Environment"]
    C --> D
    D --> E["Application"]
    D --> F["Command Prompt"]
    D --> G["PowerShell"]
```

A child process normally inherits the environment of its parent process. Changes made in a newly opened terminal do not automatically update terminals or applications that were already running.

# 🗁 Step 1: View Environment Variables Using Windows Settings

Windows provides a graphical interface for managing persistent environment variables.

1. Open the Start menu.
2. Search for `Edit the system environment variables`.
3. Open the corresponding Control Panel result.
4. Select the **Advanced** tab if it is not already selected.
5. Click **Environment Variables**.

The dialog contains two sections:

* User variables for the current account.
* System variables for the computer.

Select a variable and click **Edit** to inspect its value.

You can also open the dialog using Run:

```text
SystemPropertiesAdvanced
```

Or from Command Prompt:

```cmd
sysdm.cpl
```

# 🗁 Step 2: View Environment Variables Using Command Prompt

Display all environment variables:

```cmd
set
```

Display a specific variable:

```cmd
echo %USERNAME%
```

Display the Windows directory:

```cmd
echo %SystemRoot%
```

Display the current user's profile:

```cmd
echo %USERPROFILE%
```

Display the `PATH` variable:

```cmd
echo %PATH%
```

Check whether a variable is defined:

```cmd
if defined JAVA_HOME (
    echo JAVA_HOME is configured.
) else (
    echo JAVA_HOME is not configured.
)
```

Command Prompt uses percent signs around variable names.

# 🗁 Step 3: View Environment Variables Using PowerShell

PowerShell exposes environment variables through the `Env:` provider.

Display all environment variables:

```powershell
Get-ChildItem Env:
```

Display a specific variable:

```powershell
$env:USERNAME
```

Display the Windows directory:

```powershell
$env:SystemRoot
```

Display the current user's profile:

```powershell
$env:USERPROFILE
```

Display the `PATH` variable:

```powershell
$env:Path
```

Check whether a variable exists:

```powershell
if ($env:JAVA_HOME) {
    Write-Host "JAVA_HOME is configured."
}
else {
    Write-Host "JAVA_HOME is not configured."
}
```

Retrieve a variable by name:

```powershell
[Environment]::GetEnvironmentVariable(
    "JAVA_HOME",
    "User"
)
```

The second argument specifies the scope.

# 🗁 Step 4: Create a User Environment Variable Using Windows Settings

Example: Create a user variable named `JAVA_HOME`.

1. Open **Environment Variables**.
2. Locate the **User variables** section.
3. Click **New**.
4. Enter the variable name:

```text
JAVA_HOME
```

1. Enter the variable value:

```text
C:\Users\Developer\Java\jdk-21
```

1. Click **OK**.
2. Close the remaining dialogs using **OK**.

The variable is now stored in the current user's persistent environment configuration.

Open a new terminal to verify it:

```cmd
echo %JAVA_HOME%
```

Or:

```powershell
$env:JAVA_HOME
```

Replace the example directory with the actual installation path.

# 🗁 Step 5: Create a System Environment Variable Using Windows Settings

System variables are useful when a configuration should be available across multiple user accounts.

1. Open **Environment Variables**.
2. Locate the **System variables** section.
3. Click **New**.
4. Enter a variable name:

```text
NODE_HOME
```

1. Enter its value:

```text
C:\Program Files\nodejs
```

1. Click **OK**.
2. Approve administrative access if prompted.
3. Close the remaining dialogs.

System-level changes require administrator privileges.

Verify the variable in a newly opened terminal:

```powershell
[Environment]::GetEnvironmentVariable(
    "NODE_HOME",
    "Machine"
)
```

# 🗁 Step 6: Create Environment Variables Using Command Prompt

The `set` command creates or modifies a variable in the current Command Prompt process.

Example:

```cmd
set APP_MODE=development
```

Verify:

```cmd
echo %APP_MODE%
```

This change is temporary. It affects the current Command Prompt and child processes started from it.

To create a persistent user-level variable:

```cmd
setx APP_MODE "development"
```

To create a persistent system-level variable, run an elevated Command Prompt:

```cmd
setx APP_MODE "production" /M
```

The `/M` option writes the variable to the machine-level environment configuration and requires administrator privileges.

**Important:** `setx` changes persistent environment configuration but does not update the current Command Prompt environment. Open a new terminal to read the updated value.

Also, `setx` expands variable references when processing values and has limitations when handling long values. Avoid using it to modify `PATH` casually because it can unintentionally alter or truncate existing content on some Windows versions.

# 🗁 Step 7: Create Environment Variables Using PowerShell

PowerShell provides multiple methods for managing environment variables.

Create a temporary process-level variable:

```powershell
$env:APP_MODE = "development"
```

Verify:

```powershell
$env:APP_MODE
```

Create a persistent user-level variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "development",
    "User"
)
```

Create a persistent system-level variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "production",
    "Machine"
)
```

The system-level operation requires an elevated PowerShell session.

The supported scopes are:

| Scope | Description |
|---|---|
| `Process` | Current process only |
| `User` | Persistent current-user configuration |
| `Machine` | Persistent computer-wide configuration |

# 🗁 Step 8: Modify Existing Environment Variables

You can modify an environment variable through Windows Settings, Command Prompt, or PowerShell.

Using Windows Settings:

1. Open **Environment Variables**.
2. Select the variable.
3. Click **Edit**.
4. Update the value.
5. Save the changes.

Using PowerShell to modify a user variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "testing",
    "User"
)
```

Modify a system variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    "production",
    "Machine"
)
```

Changes to persistent configuration do not automatically update existing process environments.

Start a new terminal or application to receive the updated values.

# 🗁 Step 9: Configure the PATH Environment Variable

The `PATH` variable contains directories that Windows searches when resolving executable commands.

For example:

```text
C:\Windows\System32;C:\Windows;C:\Program Files\nodejs
```

When a user executes:

```cmd
node --version
```

Windows searches the directories listed in `PATH` to locate `node.exe`.

**Add a directory through Windows Settings**

1. Open **Environment Variables**.
2. Select `Path` under User variables or System variables.
3. Click **Edit**.
4. Click **New**.
5. Add the required directory:

```text
C:\Program Files\nodejs
```

1. Save the changes.

Use the User `Path` when the directory is needed only by the current account. Use the System `Path` when it should be available across user accounts.

**Add a directory using PowerShell**

The following example safely adds a directory to the persistent user `PATH` if it is not already present:

```powershell
$NewPath = "C:\Tools\bin"

$CurrentPath = [Environment]::GetEnvironmentVariable(
    "Path",
    "User"
)

$PathEntries = @(
    $CurrentPath -split ';' |
    Where-Object { $_ }
)

if ($PathEntries -notcontains $NewPath) {
    $UpdatedPath = @($PathEntries) + $NewPath

    [Environment]::SetEnvironmentVariable(
        "Path",
        ($UpdatedPath -join ';'),
        "User"
    )

    Write-Host "Directory added to user PATH."
}
else {
    Write-Host "Directory already exists in user PATH."
}
```

This updates persistent user configuration. Open a new terminal to use the updated `PATH`.

**Verify PATH**

Command Prompt:

```cmd
echo %PATH%
```

PowerShell:

```powershell
$env:Path -split ';'
```

Check whether a command can be located:

```powershell
Get-Command node
```

Or:

```cmd
where.exe node
```

# 🗁 Step 10: Remove an Environment Variable

Using Windows Settings:

1. Open **Environment Variables**.
2. Select the variable.
3. Click **Delete**.
4. Confirm the change.

Using PowerShell, remove a persistent user variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    $null,
    "User"
)
```

Remove a persistent system variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_MODE",
    $null,
    "Machine"
)
```

Remove a variable from the current PowerShell process:

```powershell
Remove-Item Env:APP_MODE
```

Using Command Prompt, remove a variable from the current process:

```cmd
set APP_MODE=
```

This does not remove a persistent variable created through the user or machine configuration.

# 🗁 Step 11: Use Environment Variables in Scripts

Environment variables make scripts reusable across different computers and environments.

PowerShell example:

```powershell
$ProjectDirectory = $env:USERPROFILE + "\Projects"

Write-Host "Project directory: $ProjectDirectory"
```

Use a configured variable:

```powershell
if (-not $env:JAVA_HOME) {
    throw "JAVA_HOME is not configured."
}

$JavaExecutable = Join-Path $env:JAVA_HOME "bin\java.exe"

if (Test-Path $JavaExecutable) {
    & $JavaExecutable -version
}
else {
    throw "Java executable was not found: $JavaExecutable"
}
```

Command Prompt example:

```cmd
@echo off

if not defined JAVA_HOME (
    echo JAVA_HOME is not configured.
    exit /b 1
)

echo Java installation: %JAVA_HOME%

"%JAVA_HOME%\bin\java.exe" -version
```

These scripts avoid hardcoding the installation directory in every command.

# 🗁 Step 12: Understand Variable Expansion

Windows and PowerShell use different syntax for accessing environment variables.

Command Prompt:

```cmd
echo %JAVA_HOME%
```

PowerShell:

```powershell
$env:JAVA_HOME
```

Inside a PowerShell string:

```powershell
Write-Host "Java installation: $env:JAVA_HOME"
```

Inside a Command Prompt batch file:

```cmd
echo Java installation: %JAVA_HOME%
```

When using a variable in a path, construct the path carefully.

PowerShell:

```powershell
$JavaExecutable = Join-Path $env:JAVA_HOME "bin\java.exe"
```

Command Prompt:

```cmd
"%JAVA_HOME%\bin\java.exe" -version
```

# 🗁 Step 13: Understand Environment Variable Inheritance

Environment variables are copied into a process when it starts.

For example:

```mermaid
flowchart TD
    A["Windows Session"] --> B["Process A: Explorer"]
    B --> C["Process B: PowerShell"]
    C --> D["Process C: Application"]
    E["Persistent Environment Configuration"] --> A
```

If a persistent environment variable changes after PowerShell has started, that existing PowerShell process usually continues using its previous environment value.

To receive the updated configuration:

1. Close the existing terminal.
2. Open a new terminal.
3. Inspect the variable again.

For some applications, a complete restart may be required.

A process can also have environment variables explicitly modified by its parent or by the application itself.

# 🗁 Step 14: Inspect Persistent Environment Variables in the Registry

Windows stores persistent environment variables in the Registry.

User-level variables:

```text
HKEY_CURRENT_USER\Environment
```

Machine-level variables:

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment
```

You can inspect user variables using PowerShell:

```powershell
Get-ItemProperty "HKCU:\Environment"
```

Inspect machine variables:

```powershell
Get-ItemProperty `
    "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment"
```

You can also inspect them using Command Prompt:

```cmd
reg query HKCU\Environment
```

```cmd
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment"
```

Prefer Windows Settings or the PowerShell environment APIs for routine management.

Direct Registry modifications should be performed carefully. Incorrect changes to system variables can affect Windows applications and system operations.

# 🗁 Step 15: Troubleshoot Environment Variable Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Variable returns empty | Variable is not defined in the current process | Check its persistent scope and open a new terminal |
| Command is not recognized | Executable directory is missing from `PATH` | Add the correct directory |
| Updated value is not visible | Existing process has an older environment | Restart the terminal or application |
| Access denied | System variable modification lacks permissions | Use an elevated session |
| Application uses an old directory | Application has not been restarted | Restart the application |
| Duplicate PATH entries | Directory was added repeatedly | Remove duplicate entries |
| Wrong executable is executed | Another directory appears earlier in `PATH` | Inspect command resolution and PATH order |
| Script cannot locate a tool | Incorrect variable name or path | Verify the variable and executable location |

Useful diagnostic commands:

Display all variables in Command Prompt:

```cmd
set
```

Display all variables in PowerShell:

```powershell
Get-ChildItem Env:
```

Inspect the persistent user variable:

```powershell
[Environment]::GetEnvironmentVariable(
    "JAVA_HOME",
    "User"
)
```

Inspect the persistent system variable:

```powershell
[Environment]::GetEnvironmentVariable(
    "JAVA_HOME",
    "Machine"
)
```

Inspect the current process value:

```powershell
$env:JAVA_HOME
```

Find a command:

```powershell
Get-Command java -All
```

Inspect executable locations:

```cmd
where.exe java
```

# 🗁 Step 16: Best Practices

**1. Use meaningful variable names**

Prefer descriptive names such as `JAVA_HOME`, `NODE_HOME`, and `APP_ENV`.

**2. Choose the correct scope**

Use user variables for account-specific configuration and system variables for computer-wide configuration.

**3. Avoid unnecessary system-level changes**

Do not modify machine-wide settings when a user-level variable is sufficient.

**4. Preserve existing PATH entries**

When adding a directory to `PATH`, append or insert the new entry without overwriting the existing value.

**5. Avoid duplicate entries**

Check whether a directory already exists before adding it.

**6. Restart affected processes**

Remember that existing processes do not automatically receive changes to persistent environment variables.

**7. Avoid storing secrets in environment variables**

Environment variables are not a dedicated secret-management system. Use an appropriate secret store for credentials, tokens, and sensitive configuration.

**8. Use consistent naming conventions**

Use uppercase names with underscores for custom variables when appropriate.

**9. Document application requirements**

Record required variables, expected values, and their intended scope in project documentation.

**10. Validate configuration in scripts**

Check whether required variables exist and whether their paths are valid before executing dependent commands.

# 🗁 Final Verification Checklist

* [ ] Identify the required environment variable and its purpose.
* [ ] Choose the appropriate scope.
* [ ] Create or update the variable.
* [ ] Verify its persistent configuration.
* [ ] Open a new terminal or application.
* [ ] Confirm the process receives the expected value.
* [ ] Verify executable directories in `PATH`.
* [ ] Check for duplicate or incorrect entries.
* [ ] Test dependent applications and scripts.
* [ ] Document the variable name, value requirements, and scope.

# 🗁 Conclusion

Environment variables provide a centralized way to configure Windows applications, scripts, and system processes.

Windows Settings is convenient for manual management, while Command Prompt and PowerShell provide command-line control and automation.

Understanding variable scopes, process inheritance, and `PATH` configuration helps prevent common configuration problems and makes Windows development and administration more reliable.
