# Windows Directories

Windows uses a hierarchical directory structure to organize operating-system files, applications, user data, configuration files, temporary files, and shared resources.

Understanding standard Windows directories is important for system administration, software development, troubleshooting, security management, and application deployment.

Windows directories are generally located on the system volume, commonly `C:`, but their actual locations can vary depending on installation settings, Windows editions, and system configuration.

# 🗁 Windows Directory Structure

A typical Windows installation contains directories such as:

```text
C:\
|
+-- Windows\
|   |
|   +-- System32\
|   +-- SysWOW64\
|   +-- WinSxS\
|   +-- Temp\
|   +-- Logs\
|
+-- Program Files\
|
+-- Program Files (x86)\
|
+-- ProgramData\
|
+-- Users\
|   |
|   +-- Administrator\
|   |   |
|   |   +-- Desktop\
|   |   +-- Documents\
|   |   +-- Downloads\
|   |   +-- Pictures\
|   |   +-- AppData\
|   |
|   +-- Public\
|
+-- PerfLogs\
```

This is a simplified representation. Some directories may be hidden, protected, redirected, or absent depending on the Windows installation.

# 🗁 Windows System Directory

The Windows system directory contains files required by the operating system.

Its default location is:

```text
C:\Windows
```

It contains important system components, configuration files, libraries, drivers, and supporting resources.

Common subdirectories include:

| Directory | Purpose |
|---|---|
| `C:\Windows\System32` | Core Windows system files, utilities, and libraries |
| `C:\Windows\SysWOW64` | 32-bit system components on 64-bit Windows |
| `C:\Windows\WinSxS` | Windows component store |
| `C:\Windows\Temp` | Temporary files used by system components and applications |
| `C:\Windows\Logs` | Windows diagnostic and operational logs |
| `C:\Windows\Fonts` | Installed system fonts |
| `C:\Windows\System32\drivers` | Many system driver files |
| `C:\Windows\System32\config` | Registry hive files |

The Windows directory should be managed carefully because removing or modifying critical files can damage the operating system.

# 🗁 System32 Directory

The `System32` directory contains important Windows system executables, dynamic-link libraries (DLLs), drivers, and administrative utilities.

Default location:

```text
C:\Windows\System32
```

Examples of tools commonly found there include:

| File | Purpose |
|---|---|
| `cmd.exe` | Command Prompt |
| `WindowsPowerShell\v1.0\powershell.exe` | Windows PowerShell executable |
| `regedit.exe` | Registry Editor |
| `taskmgr.exe` | Task Manager |
| `services.msc` | Services management console |
| `eventvwr.msc` | Event Viewer |
| `diskmgmt.msc` | Disk Management |
| `ipconfig.exe` | Network configuration utility |
| `ping.exe` | Network connectivity utility |
| `sfc.exe` | System File Checker |

Inspect the directory:

```powershell
Get-ChildItem "$env:WINDIR\System32"
```

Display selected system executables:

```powershell
Get-ChildItem "$env:WINDIR\System32" -Filter "*.exe" |
    Select-Object -First 20 Name
```

# 🗁 SysWOW64 Directory

On 64-bit Windows, `SysWOW64` contains many 32-bit system components.

Default location:

```text
C:\Windows\SysWOW64
```

The name can be confusing:

* `System32` generally contains 64-bit system components on 64-bit Windows.
* `SysWOW64` generally contains 32-bit system components on 64-bit Windows.

WOW64 means Windows 32-bit on Windows 64-bit. It provides compatibility support that allows many 32-bit applications to run on 64-bit Windows.

Windows also performs filesystem redirection for certain 32-bit processes. For example, a 32-bit application accessing `C:\Windows\System32` may be redirected to the 32-bit system directory.

# 🗁 WinSxS Directory

The WinSxS directory is the Windows component store.

Default location:

```text
C:\Windows\WinSxS
```

It contains Windows components and supporting files used for:

* Windows updates.
* Optional Windows features.
* Component servicing.
* System maintenance.
* Operating-system repair.

The component store is an important part of Windows servicing.

Its size can appear larger than the actual amount of unique storage consumed because Windows uses hard links for certain component files.

Inspect component-store information:

```cmd
DISM /Online /Cleanup-Image /AnalyzeComponentStore
```

Clean up superseded components when appropriate:

```cmd
DISM /Online /Cleanup-Image /StartComponentCleanup
```

Do not manually delete files from `WinSxS`. Use supported Windows servicing tools to manage the component store.

# 🗁 Program Files Directory

The Program Files directory contains installed application files.

Default location:

```text
C:\Program Files
```

On 64-bit Windows, this directory is generally used for 64-bit applications.

Example structure:

```text
C:\Program Files
|
+-- Google
|
+-- Microsoft Office
|
+-- Mozilla Firefox
|
+-- Windows Defender
```

Applications commonly store:

* Executable files.
* Dynamic-link libraries.
* Application resources.
* Supporting configuration files.
* Application-specific components.

Inspect installed application directories:

```powershell
Get-ChildItem "$env:ProgramFiles"
```

# 🗁 Program Files (x86) Directory

On 64-bit Windows, the Program Files (x86) directory generally contains 32-bit applications.

Default location:

```text
C:\Program Files (x86)
```

Windows maintains separate conventional locations for 64-bit and 32-bit applications to support compatibility and filesystem redirection.

Typical structure:

```text
C:\
|
+-- Program Files\
|   |
|   +-- 64-bit applications
|
+-- Program Files (x86)\
    |
    +-- 32-bit applications
```

The `(x86)` designation refers to the 32-bit x86 architecture family.

This directory is generally absent on 32-bit Windows installations.

# 🗁 ProgramData Directory

ProgramData stores application data shared across users on the computer.

Default location:

```text
C:\ProgramData
```

It is commonly hidden in File Explorer.

Applications may use this directory for:

* Shared application configuration.
* Machine-wide application data.
* Shared databases.
* Application caches.
* Installer resources.
* Service-related data.

Example:

```text
C:\ProgramData\Microsoft
```

Access the directory using PowerShell:

```powershell
Get-ChildItem "$env:ProgramData" -Force
```

ProgramData differs from AppData because it is intended for machine-wide application data rather than user-specific data.

# 🗁 Users Directory

The Users directory contains individual user profiles and shared user resources.

Default location:

```text
C:\Users
```

Example:

```text
C:\Users
|
+-- Administrator\
|
+-- Developer\
|
+-- Public\
|
+-- Default\
```

Each user profile generally contains directories such as:

| Directory | Purpose |
|---|---|
| `Desktop` | User desktop files |
| `Documents` | User documents |
| `Downloads` | Downloaded files |
| `Pictures` | User images |
| `Music` | Audio files |
| `Videos` | Video files |
| `AppData` | Application-specific user data |
| `Contacts` | User contact data |
| `Saved Games` | Saved game data |
| `Links` | User navigation links |

The exact set of directories depends on the Windows version and user configuration.

# 🗁 User Profile Directory

A user profile stores personal settings, application data, and user-specific configuration.

Example:

```text
C:\Users\Developer
```

Windows provides environment variables to access profile locations without hardcoding usernames.

Display the current user profile:

```powershell
$env:USERPROFILE
```

Display the current username:

```powershell
$env:USERNAME
```

Inspect the profile directory:

```powershell
Get-ChildItem $env:USERPROFILE -Force
```

Applications should use supported Windows APIs or known-folder mechanisms when locating user directories because profiles can be redirected or moved.

# 🗁 AppData Directory

AppData stores application-specific data associated with an individual user.

Default location:

```text
C:\Users\<Username>\AppData
```

It contains three important subdirectories:

| Directory | Environment Variable | Purpose |
|---|---|---|
| Roaming | `%APPDATA%` | User settings that can follow the user in supported roaming-profile environments |
| Local | `%LOCALAPPDATA%` | Machine-specific application data |
| LocalLow | No standard dedicated environment variable | Application data written with lower integrity requirements |

Typical structure:

```text
C:\Users\Developer\AppData
|
+-- Roaming\
|
+-- Local\
|
+-- LocalLow\
```

Examples:

```text
%APPDATA%\Microsoft
%LOCALAPPDATA%\Google
%LOCALAPPDATA%\Temp
```

Inspect AppData:

```powershell
Get-ChildItem "$env:APPDATA"
Get-ChildItem "$env:LOCALAPPDATA"
Get-ChildItem "$env:USERPROFILE\AppData\LocalLow"
```

AppData is frequently used by desktop applications, development tools, browsers, and user-specific services.

# 🗁 Public Directory

The Public directory provides a shared profile location intended for files accessible to multiple users on the same computer.

Default location:

```text
C:\Users\Public
```

Common subdirectories include:

```text
C:\Users\Public
|
+-- Desktop\
|
+-- Documents\
|
+-- Downloads\
|
+-- Music\
|
+-- Pictures\
|
+-- Videos\
```

Files placed in Public directories may be accessible to other local users depending on the configured permissions.

Inspect the directory:

```powershell
Get-ChildItem "$env:PUBLIC" -Force
```

# 🗁 Default User Profile

Windows uses a default user profile as a template when creating new local user profiles.

The default profile is commonly stored at:

```text
C:\Users\Default
```

It provides initial profile settings and directory structures for newly created users.

It should not be confused with the built-in `DefaultAccount` system-managed account.

Inspect the directory:

```powershell
Get-ChildItem "C:\Users\Default" -Force
```

Administrators can customize supported aspects of the default profile for deployment scenarios.

# 🗁 PerfLogs Directory

PerfLogs is a directory used for storing performance-related diagnostic data.

Default location:

```text
C:\PerfLogs
```

It may contain output generated by Windows Performance Monitor and related diagnostic tools.

Typical uses include:

* Performance monitoring.
* Diagnostic data collection.
* System troubleshooting.
* Performance analysis.

The directory may be empty on systems where no performance logs have been collected.

# 🗁 Temporary Directories

Windows and applications use temporary directories to store short-lived files.

Common temporary locations include:

```text
C:\Windows\Temp
```

and:

```text
C:\Users\<Username>\AppData\Local\Temp
```

Important environment variables:

| Variable | Purpose |
|---|---|
| `%TEMP%` | User or process temporary directory |
| `%TMP%` | Temporary directory |
| `%WINDIR%\Temp` | Windows system temporary directory |

Inspect the current user's temporary directory:

```powershell
$env:TEMP
```

List temporary files:

```powershell
Get-ChildItem $env:TEMP -Force
```

Temporary files may be used by:

* Application installers.
* Software updates.
* Browser operations.
* Build tools.
* Development environments.
* Windows services.

Applications should manage their own temporary files and avoid assuming that every file in a temporary directory is safe to remove while the system is running.

# 🗁 Windows Logs Directory

Windows stores many system and application diagnostic logs in dedicated directories.

Common locations include:

```text
C:\Windows\Logs
```

and:

```text
C:\Windows\System32\winevt\Logs
```

The Event Viewer log files commonly use the `.evtx` extension.

Examples:

```text
C:\Windows\System32\winevt\Logs\Application.evtx
C:\Windows\System32\winevt\Logs\System.evtx
C:\Windows\System32\winevt\Logs\Security.evtx
```

These logs help administrators investigate:

* Application failures.
* System startup problems.
* Security events.
* Service failures.
* Driver errors.
* System warnings.

Open Event Viewer:

```cmd
eventvwr.msc
```

List available event logs:

```powershell
Get-WinEvent -ListLog *
```

# 🗁 Windows Registry Directory

Windows stores registry hive files in the system configuration directory.

Default location:

```text
C:\Windows\System32\config
```

Important hive files include:

| File | Registry Hive |
|---|---|
| `SYSTEM` | HKEY_LOCAL_MACHINE\SYSTEM |
| `SOFTWARE` | HKEY_LOCAL_MACHINE\SOFTWARE |
| `SAM` | HKEY_LOCAL_MACHINE\SAM |
| `SECURITY` | HKEY_LOCAL_MACHINE\SECURITY |
| `DEFAULT` | HKEY_USERS\.DEFAULT |

User-specific registry data is commonly stored in files named `NTUSER.DAT` inside user profile directories.

Example:

```text
C:\Users\Developer\NTUSER.DAT
```

Registry hive files are managed by Windows. They should not be modified directly while the operating system is using them.

# 🗁 Windows Driver Directories

Windows stores many driver-related files in system directories.

Common locations include:

```text
C:\Windows\System32\drivers
```

and:

```text
C:\Windows\System32\DriverStore\FileRepository
```

The `drivers` directory contains many kernel-mode driver files, commonly using the `.sys` extension.

The Driver Store maintains staged driver packages used by Windows for device installation and driver management.

Inspect driver files:

```powershell
Get-ChildItem "$env:WINDIR\System32\drivers" -Filter "*.sys"
```

Inspect installed third-party driver packages:

```cmd
pnputil /enum-drivers
```

The Driver Store should be managed through supported driver-management tools rather than by manually deleting package directories.

# 🗁 Windows Fonts Directory

Windows stores installed system fonts in:

```text
C:\Windows\Fonts
```

Fonts are used by:

* Windows user interfaces.
* Desktop applications.
* Office applications.
* Web browsers.
* Document rendering systems.

Inspect installed font files:

```powershell
Get-ChildItem "$env:WINDIR\Fonts"
```

User-installed fonts may also be stored in user-specific locations depending on the installation method.

# 🗁 Windows Directory Environment Variables

Environment variables provide reusable references to common Windows directories.

| Variable | Typical Location |
|---|---|
| `%WINDIR%` | `C:\Windows` |
| `%SYSTEMROOT%` | `C:\Windows` |
| `%SYSTEMDRIVE%` | `C:` |
| `%PROGRAMFILES%` | `C:\Program Files` |
| `%PROGRAMFILES(X86)%` | `C:\Program Files (x86)` on 64-bit Windows |
| `%PROGRAMDATA%` | `C:\ProgramData` |
| `%USERPROFILE%` | `C:\Users\<Username>` |
| `%APPDATA%` | User roaming application data |
| `%LOCALAPPDATA%` | User local application data |
| `%PUBLIC%` | `C:\Users\Public` |
| `%TEMP%` | User or process temporary directory |
| `%TMP%` | Temporary directory |

Display environment variables using PowerShell:

```powershell
Get-ChildItem Env:
```

Display selected directories:

```powershell
[PSCustomObject]@{
    Windows      = $env:WINDIR
    SystemDrive  = $env:SYSTEMDRIVE
    ProgramFiles = $env:ProgramFiles
    ProgramData  = $env:ProgramData
    UserProfile  = $env:USERPROFILE
    AppData      = $env:APPDATA
    LocalAppData = $env:LOCALAPPDATA
    Temp         = $env:TEMP
    Public       = $env:PUBLIC
}
```

Using environment variables makes scripts more portable across systems with different usernames and installation paths.

# 🗁 Inspect Windows Directories with PowerShell

PowerShell provides commands for listing and inspecting directories.

List the root of the Windows installation:

```powershell
Get-ChildItem $env:WINDIR -Force
```

List the user profile:

```powershell
Get-ChildItem $env:USERPROFILE -Force
```

List application directories:

```powershell
Get-ChildItem $env:ProgramFiles -Force
```

Inspect directory properties:

```powershell
Get-Item "$env:WINDIR\System32" |
    Format-List FullName, Attributes, CreationTime, LastWriteTime
```

Display hidden and system items:

```powershell
Get-ChildItem "$env:WINDIR" -Force
```

Find a specific file recursively:

```powershell
Get-ChildItem "$env:WINDIR" -Filter "notepad.exe" -Recurse -ErrorAction SilentlyContinue
```

Recursive searches across large protected system directories can take considerable time.

# 🗁 Directory Permissions and Security

Windows directories are protected through NTFS permissions and other operating-system security mechanisms.

Different directories have different security requirements.

Examples:

| Directory | Typical Security Consideration |
|---|---|
| `C:\Windows` | Protected operating-system files |
| `C:\Program Files` | Application installation and modification restrictions |
| `C:\ProgramData` | Shared application data with application-specific permissions |
| `C:\Users` | User profile isolation |
| `C:\Users\Public` | Shared access controlled by permissions |
| `C:\Windows\System32\config` | Sensitive registry hive files |

Inspect directory permissions:

```powershell
Get-Acl "$env:WINDIR\System32"
```

Display access rules:

```powershell
(Get-Acl "$env:WINDIR\System32").Access |
    Format-Table IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

Administrators should avoid granting broad write access to protected system directories because it can compromise system integrity and security.

# 🗁 Practical Lab: Explore Windows Directories

Complete these exercises using PowerShell.

**Exercise 1: Inspect the Windows directory**

```powershell
Get-ChildItem $env:WINDIR -Force
```

Identify important subdirectories such as `System32`, `WinSxS`, and `Logs`.

**Exercise 2: Explore the user profile**

```powershell
Get-ChildItem $env:USERPROFILE -Force
```

Identify Desktop, Documents, Downloads, and AppData.

**Exercise 3: Compare Program Files directories**

```powershell
Get-ChildItem $env:ProgramFiles
```

On 64-bit Windows, inspect the 32-bit application directory:

```powershell
Get-ChildItem "${env:ProgramFiles(x86)}"
```

Compare the installed application directories.

**Exercise 4: Inspect application data**

```powershell
Get-ChildItem $env:ProgramData -Force
```

Then inspect user-specific application data:

```powershell
Get-ChildItem $env:APPDATA -Force
Get-ChildItem $env:LOCALAPPDATA -Force
```

Explain the difference between machine-wide and user-specific application data.

**Exercise 5: Inspect temporary directories**

```powershell
Get-ChildItem $env:TEMP -Force
```

Identify temporary files and determine which applications may have created them.

**Exercise 6: Inspect Windows logs**

```powershell
Get-ChildItem "$env:WINDIR\System32\winevt\Logs"
```

Identify the Application, System, and Security event log files.

**Exercise 7: Create a directory inventory**

Create a simple inventory of important Windows directories:

```powershell
$directories = @(
    $env:WINDIR,
    $env:ProgramFiles,
    $env:ProgramData,
    $env:USERPROFILE,
    $env:APPDATA,
    $env:LOCALAPPDATA,
    $env:TEMP,
    $env:PUBLIC
)

foreach ($directory in $directories) {
    [PSCustomObject]@{
        Path   = $directory
        Exists = Test-Path $directory
    }
}
```

Record the results and identify any differences between systems.

# 🗁 Knowledge Check

1. What is the default Windows installation directory?
2. What is the purpose of `System32`?
3. Why does 64-bit Windows have a `SysWOW64` directory?
4. What is the purpose of the WinSxS component store?
5. What is the difference between Program Files and Program Files (x86)?
6. What kind of data is stored in ProgramData?
7. What is the difference between AppData Roaming and AppData Local?
8. What is the purpose of the Public user profile?
9. Where are many Windows event log files stored?
10. Where are registry hive files commonly located?
11. What is the purpose of the Windows Driver Store?
12. Why should protected system directories not be modified manually?
13. Which environment variable identifies the current user's profile directory?
14. Which PowerShell parameter displays hidden and system items?

# 🗁 Key Takeaways

* Windows uses a hierarchical directory structure to organize system files, applications, user data, and configuration.
* `C:\Windows` contains core operating-system components.
* `System32` contains important Windows utilities, libraries, and system components.
* `SysWOW64` supports 32-bit application compatibility on 64-bit Windows.
* WinSxS maintains the Windows component store.
* Program Files contains installed applications, while ProgramData stores shared application data.
* User profiles contain personal files and application-specific configuration.
* AppData separates roaming, local, and lower-integrity application data.
* Windows logs, registry hives, drivers, and fonts are stored in dedicated system locations.
* Environment variables provide portable references to important directories.
* NTFS permissions and Windows security mechanisms protect critical directories.

# 🗁 Further Reading

* [Windows File System Documentation](https://learn.microsoft.com/en-us/windows/win32/fileio/file-systems)
* [Windows Component Store and WinSxS](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/manage-the-component-store)
* [User Profiles](https://learn.microsoft.com/en-us/windows/client-management/user-profiles)
* [Environment Variables](https://learn.microsoft.com/en-us/windows/deployment/usmt/usmt-recognized-environment-variables)
* [Windows Driver Store](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-store)
* [Get-ChildItem PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-childitem)
* [Get-Acl PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl)
