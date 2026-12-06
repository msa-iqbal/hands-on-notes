# Windows Environment

The Windows environment consists of environment variables, system configuration, user settings, executable search paths, PowerShell configuration, and process-level settings that determine how applications and commands operate.

Understanding Windows environment configuration is essential for software development, system administration, application deployment, and automation.

This document covers Windows environment variables, user and system configuration, PATH management, PowerShell, Command Prompt, Windows services, development tools, and troubleshooting.

# 🗁 Understanding the Windows Environment

Windows uses environment variables to provide configuration values to applications and processes.

Environment variables are represented as key-value pairs.

Example:

```text
APP_NAME=my-application
APP_ENV=development
APP_PORT=3000
```

Common Windows environment variables:

| Variable | Purpose | Example |
|---|---|---|
| `%USERPROFILE%` | Current user's profile directory | `C:\Users\Developer` |
| `%USERNAME%` | Current username | `Developer` |
| `%USERDOMAIN%` | User's domain or computer name context | `WORKGROUP` |
| `%HOMEDRIVE%` | Home drive | `C:` |
| `%HOMEPATH%` | Home directory path relative to the drive | `\Users\Developer` |
| `%SYSTEMROOT%` | Windows installation directory | `C:\Windows` |
| `%WINDIR%` | Windows directory | `C:\Windows` |
| `%SYSTEMDRIVE%` | System drive | `C:` |
| `%TEMP%` | Current user's temporary directory | `C:\Users\Developer\AppData\Local\Temp` |
| `%TMP%` | Temporary directory | `C:\Users\Developer\AppData\Local\Temp` |
| `%PATH%` | Executable search directories | `C:\Windows\System32;...` |
| `%COMSPEC%` | Command interpreter executable | `C:\Windows\System32\cmd.exe` |
| `%APPDATA%` | Roaming application data directory | `C:\Users\Developer\AppData\Roaming` |
| `%LOCALAPPDATA%` | Local application data directory | `C:\Users\Developer\AppData\Local` |
| `%PROGRAMFILES%` | Program Files directory | `C:\Program Files` |
| `%PROGRAMDATA%` | Shared application data directory | `C:\ProgramData` |

Actual paths depend on Windows edition, installation location, account configuration, and system architecture.

# 🗁 Viewing Environment Variables

Windows provides several ways to inspect environment variables.

**Command Prompt**

Display all environment variables:

```cmd
set
```

Display a specific variable:

```cmd
echo %USERPROFILE%
```

Display PATH:

```cmd
echo %PATH%
```

Display the Windows directory:

```cmd
echo %SYSTEMROOT%
```

Display selected variables:

```cmd
echo %USERNAME%
echo %COMPUTERNAME%
echo %TEMP%
echo %APPDATA%
```

**PowerShell**

Display all environment variables:

```powershell
Get-ChildItem Env:
```

Read a specific variable:

```powershell
$env:USERPROFILE
```

Display PATH:

```powershell
$env:PATH
```

Display selected variables:

```powershell
$env:USERNAME
$env:COMPUTERNAME
$env:TEMP
$env:APPDATA
```

Display environment variables in a table:

```powershell
Get-ChildItem Env: |
    Sort-Object Name |
    Format-Table Name, Value -AutoSize
```

# 🗁 Environment Variable Scope

Windows supports several environment variable scopes.

| Scope | Description | Example |
|---|---|---|
| Process | Available to a particular process | `$env:APP_ENV` |
| User | Configured for a specific user account | User-level PATH |
| Machine | Configured system-wide | System-level PATH |
| Service | Available to a Windows service process | Service configuration |
| Application | Defined by an application or its launcher | Application-specific settings |

User-level and machine-level variables are stored in persistent Windows configuration.

A newly created process generally receives environment variables from its parent process, with Windows providing the user and system environment during process initialization.

Changes to persistent settings do not automatically update the environment of already-running processes.

# 🗁 Creating Temporary Environment Variables

Temporary environment variables are useful for development, testing, and running applications with different configurations.

**Command Prompt**

Create a variable:

```cmd
set APP_ENV=development
set APP_PORT=3000
```

Read the variable:

```cmd
echo %APP_ENV%
```

Remove a variable:

```cmd
set APP_ENV=
```

Set a variable for a command:

```cmd
set APP_ENV=testing && npm test
```

The variable is available to commands executed in that Command Prompt process context.

**PowerShell**

Create variables:

```powershell
$env:APP_ENV = "development"
$env:APP_PORT = "3000"
```

Read variables:

```powershell
$env:APP_ENV
$env:APP_PORT
```

Remove a variable:

```powershell
Remove-Item Env:APP_ENV
```

Set a variable for a command:

```powershell
$env:APP_ENV = "testing"
npm test
```

Remove it afterward:

```powershell
Remove-Item Env:APP_ENV
```

# 🗁 Persistent User Environment Variables

Persistent user variables remain configured for a particular Windows user account.

**Using the Windows Environment Variables interface**

1. Open the Start menu.
2. Search for `Environment Variables`.
3. Select **Edit the system environment variables**.
4. Open the **Advanced** tab.
5. Select **Environment Variables**.
6. Locate the **User variables** section.
7. Select **New** to create a variable.
8. Enter the variable name and value.
9. Confirm the changes.

Example:

| Variable Name | Variable Value |
|---|---|
| `APP_ENV` | `development` |
| `APP_PORT` | `3000` |
| `JAVA_HOME` | `C:\Program Files\Java\jdk` |

Open a new terminal to verify the updated configuration.

**Using PowerShell**

Create a persistent user variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    "development",
    "User"
)
```

Read the persistent value:

```powershell
[Environment]::GetEnvironmentVariable(
    "APP_ENV",
    "User"
)
```

Remove the persistent variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    $null,
    "User"
)
```

# 🗁 Persistent System Environment Variables

Machine-level variables are available to processes running under different user accounts, subject to the normal process and service environment rules.

Administrative privileges are required to modify machine-level environment variables.

**Using PowerShell**

Create a machine-level variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    "production",
    "Machine"
)
```

Read the machine-level variable:

```powershell
[Environment]::GetEnvironmentVariable(
    "APP_ENV",
    "Machine"
)
```

Remove the machine-level variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    $null,
    "Machine"
)
```

Run PowerShell as Administrator when modifying machine-level configuration.

# 🗁 Managing PATH on Windows

`PATH` is an environment variable containing directories that Windows searches when resolving executable commands.

Windows uses semicolons (`;`) to separate directory entries.

Example:

```text
C:\Windows\System32;C:\Windows;C:\Program Files\nodejs\
```

Display PATH in Command Prompt:

```cmd
echo %PATH%
```

Display PATH in PowerShell:

```powershell
$env:PATH
```

Display individual entries:

```powershell
$env:PATH -split ';'
```

Find an executable:

```cmd
where git
where node
where python
```

PowerShell equivalent:

```powershell
Get-Command git
Get-Command node
Get-Command python
```

# 🗁 Adding Directories to PATH Temporarily

Temporary PATH changes affect only the current process and its child processes.

**Command Prompt**

Add a directory to the beginning:

```cmd
set PATH=C:\Tools;%PATH%
```

Add a directory to the end:

```cmd
set PATH=%PATH%;C:\Tools
```

**PowerShell**

Add a directory to the beginning:

```powershell
$env:PATH = "C:\Tools;$env:PATH"
```

Add a directory to the end:

```powershell
$env:PATH = "$env:PATH;C:\Tools"
```

Verify:

```powershell
$env:PATH -split ';'
```

# 🗁 Adding Directories to PATH Permanently

Use the Environment Variables interface for routine PATH modifications.

1. Open **Edit the system environment variables**.
2. Select **Environment Variables**.
3. Choose `Path` under User variables or System variables.
4. Select **Edit**.
5. Select **New**.
6. Enter the directory path.
7. Confirm all dialogs.
8. Open a new terminal.
9. Verify command resolution.

Example development tool directories:

| Tool | Common PATH Entry |
|---|---|
| Git | `C:\Program Files\Git\cmd` |
| Node.js | `C:\Program Files\nodejs` |
| Python | Python installation directory |
| Java | `%JAVA_HOME%\bin` |
| Composer | Composer installation directory |
| PHP | PHP installation directory |
| Go | Go binary installation directory |
| Visual Studio Build Tools | Tool-specific installation directories |

Installation paths vary depending on the software version and installation options.

**Using PowerShell**

Read the existing user PATH:

```powershell
$userPath = [Environment]::GetEnvironmentVariable(
    "Path",
    "User"
)
```

Add a directory without duplicating an existing entry:

```powershell
$newEntry = "C:\Tools"

$entries = @(
    $userPath -split ';' |
    Where-Object { $_ }
)

if ($entries -notcontains $newEntry) {
    $updatedPath = (@($entries) + $newEntry) -join ';'

    [Environment]::SetEnvironmentVariable(
        "Path",
        $updatedPath,
        "User"
    )
}
```

This modifies the persistent user PATH. Existing processes will not automatically receive the updated value.

# 🗁 Removing Directories from PATH

An incorrect PATH entry can cause command conflicts or unexpected executable selection.

**Using PowerShell**

Remove a directory from the current process PATH:

```powershell
$removeEntry = "C:\Tools\Old"

$env:PATH = (
    $env:PATH -split ';' |
    Where-Object { $_ -ne $removeEntry }
) -join ';'
```

For persistent removal, edit the appropriate User or System PATH entry through the Environment Variables interface.

Avoid replacing the entire PATH variable with a short custom value. Doing so can make Windows utilities and installed applications unavailable.

# 🗁 PATH Priority and Command Resolution

When multiple directories contain executables with the same name, search order can influence which executable is selected.

Inspect matching executables:

```cmd
where python
```

PowerShell:

```powershell
Get-Command python -All
```

Display the selected executable:

```powershell
(Get-Command python).Source
```

Inspect the PATH entries:

```powershell
$env:PATH -split ';'
```

Windows command resolution also considers command extensions and other rules. PowerShell additionally supports aliases, functions, and cmdlets that may take precedence over external executables.

# 🗁 Windows Registry Locations

Windows stores persistent environment variables in the Registry.

Common locations:

| Registry Path | Scope |
|---|---|
| `HKEY_CURRENT_USER\Environment` | User environment variables |
| `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` | Machine environment variables |

Inspect user variables:

```powershell
Get-ItemProperty `
    -Path "HKCU:\Environment"
```

Inspect machine variables:

```powershell
Get-ItemProperty `
    -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment"
```

The Registry is useful for administration and troubleshooting, but routine environment configuration is generally easier through Windows Settings or the Environment Variables interface.

Avoid directly replacing Registry values without preserving existing configuration.

# 🗁 PowerShell Profile Configuration

PowerShell profiles allow users to configure their interactive PowerShell sessions.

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
New-Item -ItemType Directory -Force `
    -Path (Split-Path $PROFILE)

New-Item -ItemType File -Force `
    -Path $PROFILE
```

Open the profile:

```powershell
notepad $PROFILE
```

Add environment configuration:

```powershell
$env:APP_ENV = "development"
$env:APP_PORT = "3000"

$env:EDITOR = "code"
```

Reload the profile:

```powershell
. $PROFILE
```

PowerShell profiles are scripts, not persistent operating-system environment variable storage. Their values are applied when the profile runs.

PowerShell supports different profiles for the current user, all users, and different host applications.

Display all profile locations:

```powershell
$PROFILE | Format-List *
```

# 🗁 Command Prompt AutoRun Configuration

Command Prompt supports an optional AutoRun mechanism that can execute configured commands when a new `cmd.exe` session starts.

AutoRun settings can be configured through Registry values under:

```text
HKEY_CURRENT_USER\Software\Microsoft\Command Processor
```

and:

```text
HKEY_LOCAL_MACHINE\Software\Microsoft\Command Processor
```

These settings are optional and are not the standard method for persistent Windows environment variables.

For ordinary configuration, use Windows Environment Variables settings or PowerShell's persistent environment APIs.

# 🗁 Windows Temporary Directories

Windows provides temporary directory variables commonly used by applications and installers.

Display the current temporary directory:

```cmd
echo %TEMP%
echo %TMP%
```

PowerShell:

```powershell
$env:TEMP
$env:TMP
```

Create a temporary directory:

```powershell
New-Item -ItemType Directory `
    -Path "$env:TEMP\my-application"
```

Use the .NET API to retrieve the temporary directory:

```powershell
[System.IO.Path]::GetTempPath()
```

Applications should use the supported temporary-directory APIs instead of assuming a fixed path.

# 🗁 Windows Application Data Directories

Windows uses several standard directories for application configuration and data.

| Variable | Typical Location | Purpose |
|---|---|---|
| `%APPDATA%` | `C:\Users\Developer\AppData\Roaming` | Roaming user application data |
| `%LOCALAPPDATA%` | `C:\Users\Developer\AppData\Local` | Local user application data |
| `%PROGRAMDATA%` | `C:\ProgramData` | Shared application data |
| `%PROGRAMFILES%` | `C:\Program Files` | Installed application files |
| `%PROGRAMFILES(X86)%` | `C:\Program Files (x86)` | 32-bit application files on 64-bit Windows |

Inspect these directories:

```powershell
$env:APPDATA
$env:LOCALAPPDATA
$env:PROGRAMDATA
$env:PROGRAMFILES
$env:ProgramFiles
```

Applications should use these variables or appropriate Windows APIs instead of hardcoding installation and profile paths.

# 🗁 Environment Variables for Development Tools

Development environments commonly require variables such as `JAVA_HOME`, `ANDROID_HOME`, and tool-specific PATH entries.

**Java**

Configure Java for the current PowerShell session:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk"
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
```

Verify:

```powershell
java -version
javac -version
echo $env:JAVA_HOME
```

**Node.js**

Verify Node.js:

```powershell
node --version
npm --version
```

Locate Node.js:

```powershell
Get-Command node
```

**Python**

Verify Python:

```powershell
python --version
py --version
```

Locate Python:

```powershell
Get-Command python
```

List installed Python versions through the Python launcher:

```powershell
py --list
```

**Go**

Verify Go:

```powershell
go version
go env
```

A common Go executable directory is:

```text
%USERPROFILE%\go\bin
```

Add it to PATH when required.

**PHP**

Verify PHP:

```powershell
php --version
```

Locate PHP:

```powershell
Get-Command php
```

**Composer**

Verify Composer:

```powershell
composer --version
```

Locate Composer:

```powershell
Get-Command composer
```

# 🗁 Environment Variables in Windows Services

Windows services run independently of interactive user terminals.

A service may not receive the same environment variables as a PowerShell or Command Prompt session.

Inspect services:

```powershell
Get-Service
```

Inspect a service's configuration:

```cmd
sc.exe qc ServiceName
```

Replace `ServiceName` with the actual service name.

Applications running as Windows services should receive required configuration through supported service configuration, application configuration files, or a service-specific environment mechanism.

Changing the environment of an interactive user does not guarantee that an already-running service receives the new values.

A service restart is commonly required after changing its effective configuration.

# 🗁 Environment Variables in Windows Task Scheduler

Scheduled tasks may run under a different account or security context from the interactive user.

This can affect:

* User profile paths.
* PATH values.
* Temporary directories.
* Network access.
* Application configuration.
* Credential availability.

Inspect a scheduled task:

```powershell
Get-ScheduledTask -TaskName "MyTask"
```

View task information:

```powershell
Get-ScheduledTaskInfo -TaskName "MyTask"
```

For reliable automation, explicitly configure required application paths and settings rather than assuming the scheduled task inherits the current terminal environment.

# 🗁 Environment Variables in Windows Subsystem for Linux

Windows Subsystem for Linux provides a Linux environment alongside Windows.

Inside WSL, inspect Linux variables:

```bash
printenv
echo "$HOME"
echo "$PATH"
```

WSL can expose Windows executable locations through its PATH configuration, depending on WSL settings.

Inspect the PATH:

```bash
printf '%s\n' "$PATH" | tr ':' '\n'
```

Windows environment variables can be accessed through Windows processes, while Linux processes use their own Linux environment.

WSL configuration can be managed through `/etc/wsl.conf` and the Windows-side `.wslconfig` file, depending on the required setting.

Do not assume that Windows and WSL share identical PATH semantics. Windows uses semicolon-separated entries, while Linux uses colon-separated entries.

# 🗁 Environment Variables in Docker on Windows

Docker containers have their own environment configuration.

Set a variable when creating a container:

```powershell
docker run `
    -e APP_ENV=production `
    -e APP_PORT=3000 `
    nginx
```

Load variables from a file:

```powershell
docker run --env-file .env nginx
```

Define variables in Docker Compose:

```yaml
services:
  app:
    image: example-app:latest
    environment:
      APP_ENV: production
      APP_PORT: "3000"
```

Inspect container variables:

```powershell
docker exec container_name printenv
```

Container variables are separate from the Windows host environment unless explicitly passed into the container.

# 🗁 Environment Variables in CI/CD

Windows-based CI/CD runners use environment variables to configure build and deployment processes.

Example GitHub Actions workflow:

```yaml
name: Windows Build

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: windows-latest

    env:
      APP_ENV: production

    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```

GitHub Actions provides environment variables through workflow, job, and step configuration.

Sensitive values should be stored using the platform's secret-management facilities.

# 🗁 Environment Variable Expansion

Windows shells use different syntax for variable expansion.

**Command Prompt**

```cmd
set APP_NAME=my-application
set APP_HOME=%USERPROFILE%\Projects\%APP_NAME%

echo %APP_HOME%
```

**PowerShell**

```powershell
$env:APP_NAME = "my-application"
$env:APP_HOME = "$env:USERPROFILE\Projects\$env:APP_NAME"

Write-Output $env:APP_HOME
```

Expansion syntax depends on the shell. A command written for Command Prompt may not work in PowerShell without modification.

# 🗁 Refreshing Environment Variables

When persistent environment variables change, existing processes may continue using their previous environment values.

To use updated values:

* Close and reopen Command Prompt.
* Close and reopen PowerShell.
* Restart the affected application.
* Restart affected services when necessary.
* Sign out and sign in again if the login environment needs refreshing.

Inspect the current process value:

```powershell
$env:APP_ENV
```

Inspect the persistent user value:

```powershell
[Environment]::GetEnvironmentVariable(
    "APP_ENV",
    "User"
)
```

Inspect the persistent machine value:

```powershell
[Environment]::GetEnvironmentVariable(
    "APP_ENV",
    "Machine"
)
```

These values may differ because the current process environment is independent of later changes to persistent configuration.

# 🗁 Troubleshooting Windows Environment Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Command not recognized | Executable directory missing from PATH | Add the correct directory |
| Old variable value appears | Existing process has an outdated environment | Open a new terminal |
| Application uses wrong executable | Multiple installations exist | Inspect `where` or `Get-Command` |
| Java command unavailable | `JAVA_HOME` or PATH is incorrect | Verify Java installation and PATH |
| Python command unavailable | Python is not installed or PATH is incorrect | Check Python installation and launcher |
| User variable works but service cannot access it | Service runs under another account or context | Configure the service environment |
| PATH becomes too long | Too many or duplicated entries | Review and clean PATH |
| PowerShell profile does not load | Profile path or execution policy issue | Inspect `$PROFILE` and execution policy |
| Scheduled task cannot find a program | Different working directory or environment | Configure explicit executable paths |
| WSL command behaves differently | Windows and Linux environments differ | Inspect both environments independently |
| Persistent value is missing | Variable was stored at another scope | Inspect User and Machine values |

# 🗁 Windows Environment Security

Environment configuration can expose sensitive application information if handled incorrectly.

Recommended practices:

* Never store production passwords in source code.
* Avoid committing secret `.env` files.
* Use dedicated secret-management systems.
* Restrict access to machine-level configuration.
* Avoid storing sensitive values in shared user profiles.
* Do not print all environment variables in production logs.
* Use separate credentials for development and production.
* Protect service configuration files.
* Review PATH entries for untrusted directories.
* Avoid running executables from writable shared directories.
* Use the principle of least privilege.
* Rotate credentials when they are compromised.

# 🗁 Windows Environment Best Practices

* Use User variables for personal development configuration.
* Use System variables only when system-wide availability is necessary.
* Prefer PowerShell for repeatable environment configuration.
* Use the Environment Variables interface for routine PATH management.
* Preserve existing PATH entries.
* Avoid unnecessary duplicate PATH entries.
* Keep development and production settings separate.
* Use application-specific configuration instead of hardcoding machine paths.
* Restart processes after persistent configuration changes.
* Configure Windows services and scheduled tasks explicitly.
* Document required environment variables for development projects.
* Use secure secret-management facilities for credentials.

# 🗁 Quick Reference

| Task | Command Prompt | PowerShell |
|---|---|---|
| Display all variables | `set` | `Get-ChildItem Env:` |
| Read a variable | `echo %APP_ENV%` | `$env:APP_ENV` |
| Create temporary variable | `set APP_ENV=dev` | `$env:APP_ENV = "dev"` |
| Remove temporary variable | `set APP_ENV=` | `Remove-Item Env:APP_ENV` |
| Display PATH | `echo %PATH%` | `$env:PATH` |
| Find executable | `where git` | `Get-Command git` |
| List PATH entries | `echo %PATH%` | `$env:PATH -split ';'` |
| Read user variable | Not directly supported by a dedicated built-in command | `[Environment]::GetEnvironmentVariable("APP_ENV","User")` |
| Read machine variable | Not directly supported by a dedicated built-in command | `[Environment]::GetEnvironmentVariable("APP_ENV","Machine")` |
