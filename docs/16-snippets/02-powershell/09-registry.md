# PowerShell Registry

The Windows Registry is a hierarchical database that stores configuration settings for Windows, installed applications, hardware devices, user profiles, and system components.

PowerShell provides built-in commands for reading, creating, modifying, and deleting registry keys and values.

Registry administration is useful for:

* Managing Windows configuration.
* Automating application settings.
* Configuring user preferences.
* Managing system policies.
* Inspecting installed software.
* Troubleshooting Windows applications.
* Deploying standardized configurations.

PowerShell exposes the Registry through the Registry provider, allowing registry keys and values to be accessed using familiar filesystem-style commands.

# 🗁 Understanding the Windows Registry

The Registry organizes configuration data into keys, subkeys, and values.

* **Registry hive:** A top-level collection of registry keys.
* **Registry key:** A container that stores subkeys and values.
* **Registry subkey:** A key nested inside another key.
* **Registry value:** A named setting containing configuration data.
* **Value data:** The actual data stored in a registry value.

Example registry structure:

```text
HKEY_CURRENT_USER
└── Software
    └── ExampleApplication
        ├── Settings
        │   ├── Theme       REG_SZ       Dark
        │   └── FontSize    REG_DWORD    14
        └── Updates
            └── Enabled     REG_DWORD    1
```

# 🗁 Registry Hives

Windows provides several predefined registry hives.

| Hive | Description |
|---|---|
| `HKEY_CLASSES_ROOT` | File associations and COM registration information |
| `HKEY_CURRENT_USER` | Configuration for the current user |
| `HKEY_LOCAL_MACHINE` | System-wide hardware and software configuration |
| `HKEY_USERS` | Profiles for loaded user accounts |
| `HKEY_CURRENT_CONFIG` | Current hardware profile configuration |

PowerShell provides shorter names for accessing registry hives.

| PowerShell Drive | Registry Hive |
|---|---|
| `HKCR:` | `HKEY_CLASSES_ROOT` |
| `HKCU:` | `HKEY_CURRENT_USER` |
| `HKLM:` | `HKEY_LOCAL_MACHINE` |
| `HKU:` | `HKEY_USERS` |
| `HKCC:` | `HKEY_CURRENT_CONFIG` |

# 🗁 Registry Provider

PowerShell uses the Registry provider to expose registry keys as a navigable data hierarchy.

**List available providers:**

```powershell
Get-PSProvider
```

**Get the Registry provider:**

```powershell
Get-PSProvider Registry
```

**List Registry drives:**

```powershell
Get-PSDrive -PSProvider Registry
```

**Display all available PowerShell drives:**

```powershell
Get-PSDrive
```

# 🗁 Navigate Registry Locations

Use `Set-Location` to navigate registry paths.

**Navigate to the current user's software settings:**

```powershell
Set-Location HKCU:\Software
```

**Navigate to machine-wide software settings:**

```powershell
Set-Location HKLM:\SOFTWARE
```

**Display the current location:**

```powershell
Get-Location
```

**List registry keys in the current location:**

```powershell
Get-ChildItem
```

**Navigate to a specific application key:**

```powershell
Set-Location HKCU:\Software\Microsoft
```

**Return to the previous location:**

```powershell
Pop-Location
```

# 🗁 Read Registry Keys

Use `Get-Item` to retrieve a registry key.

**Get a registry key:**

```powershell
Get-Item HKCU:\Software
```

**Get a specific application key:**

```powershell
Get-Item HKCU:\Software\Microsoft
```

**Display registry key information:**

```powershell
Get-Item HKCU:\Software\Microsoft |
    Format-List *
```

**Check whether a registry key exists:**

```powershell
Test-Path HKCU:\Software\ExampleApplication
```

**Check multiple registry paths:**

```powershell
$paths = @(
    "HKCU:\Software"
    "HKLM:\SOFTWARE"
    "HKLM:\SYSTEM"
)

foreach ($path in $paths) {
    [PSCustomObject]@{
        Path = $path
        Exists = Test-Path $path
    }
}
```

# 🗁 List Registry Subkeys

Use `Get-ChildItem` to list subkeys.

**List immediate subkeys:**

```powershell
Get-ChildItem HKCU:\Software
```

**List subkeys with names:**

```powershell
Get-ChildItem HKCU:\Software |
    Select-Object PSChildName
```

**List all nested subkeys:**

```powershell
Get-ChildItem HKCU:\Software -Recurse
```

**Find a specific application key:**

```powershell
Get-ChildItem HKCU:\Software |
    Where-Object {
        $_.PSChildName -like "*Microsoft*"
    }
```

**Count subkeys:**

```powershell
(Get-ChildItem HKCU:\Software).Count
```

Recursive registry searches can take time on large branches. Restrict searches to the required location whenever possible.

# 🗁 Read Registry Values

Use `Get-ItemProperty` to retrieve registry values.

**Read all values from a key:**

```powershell
Get-ItemProperty HKCU:\Software\Microsoft
```

**Read a specific value:**

```powershell
Get-ItemPropertyValue `
    -Path HKCU:\Software\Microsoft `
    -Name "ExampleValue"
```

**Read multiple properties:**

```powershell
Get-ItemProperty HKCU:\Software\Microsoft |
    Select-Object ExampleValue, AnotherValue
```

**Read the default registry value:**

```powershell
Get-ItemPropertyValue `
    -Path HKCU:\Software\ExampleApplication `
    -Name "(default)"
```

The default value is represented internally by an empty value name. To retrieve it reliably, use the registry key's `.GetValue()` method:

```powershell
$key = Get-Item HKCU:\Software\ExampleApplication

$key.GetValue("")
```

**Display registry value names and data:**

```powershell
$key = Get-Item HKCU:\Software\ExampleApplication

$key.GetValueNames() |
    ForEach-Object {
        [PSCustomObject]@{
            Name = if ($_ -eq "") {
                "(Default)"
            }
            else {
                $_
            }
            Value = $key.GetValue($_)
        }
    }
```

# 🗁 Registry Value Types

Windows supports several registry data types.

| Registry Type | Description | Example |
|---|---|---|
| `REG_SZ` | String | `Hello` |
| `REG_EXPAND_SZ` | Expandable string | `%USERPROFILE%\Documents` |
| `REG_BINARY` | Binary data | `01 02 03` |
| `REG_DWORD` | 32-bit integer | `1` |
| `REG_QWORD` | 64-bit integer | `100000` |
| `REG_MULTI_SZ` | Multiple strings | `Item1`, `Item2` |

PowerShell uses the following enumeration values with registry operations:

* `String`
* `ExpandString`
* `Binary`
* `DWord`
* `QWord`
* `MultiString`

# 🗁 Create Registry Keys

Use `New-Item` to create a registry key.

**Create a key under the current user:**

```powershell
New-Item -Path HKCU:\Software -Name ExampleApplication
```

**Create a nested registry key:**

```powershell
New-Item `
    -Path HKCU:\Software\ExampleApplication `
    -Name Settings `
    -Force
```

**Create a key using a complete path:**

```powershell
New-Item `
    -Path HKCU:\Software\ExampleApplication\Settings `
    -Force
```

**Check whether the key exists:**

```powershell
Test-Path HKCU:\Software\ExampleApplication\Settings
```

The `-Force` parameter allows creation of missing parent keys where necessary and avoids an error when the target key already exists.

# 🗁 Create Registry Values

Use `New-ItemProperty` to create registry values.

**Create a string value:**

```powershell
New-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "ApplicationName" `
    -Value "My Application" `
    -PropertyType String
```

**Create a DWORD value:**

```powershell
New-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "Enabled" `
    -Value 1 `
    -PropertyType DWord
```

**Create a 64-bit integer value:**

```powershell
New-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "MaximumSize" `
    -Value 100000 `
    -PropertyType QWord
```

**Create an expandable string:**

```powershell
New-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "DataDirectory" `
    -Value "%USERPROFILE%\AppData\Local\ExampleApplication" `
    -PropertyType ExpandString
```

**Create a binary value:**

```powershell
New-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "BinaryData" `
    -Value ([byte[]](1, 2, 3, 4)) `
    -PropertyType Binary
```

**Create a multi-string value:**

```powershell
New-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "AllowedUsers" `
    -Value @("Alice", "Bob", "Charlie") `
    -PropertyType MultiString
```

**Create a value only if it does not already exist:**

```powershell
$path = "HKCU:\Software\ExampleApplication"

if (-not (Get-ItemProperty -Path $path -Name "Enabled" -ErrorAction SilentlyContinue)) {
    New-ItemProperty `
        -Path $path `
        -Name "Enabled" `
        -Value 1 `
        -PropertyType DWord
}
```

For reliable existence checks, inspect the value name explicitly:

```powershell
$path = "HKCU:\Software\ExampleApplication"
$valueName = "Enabled"

$key = Get-Item $path

if ($key.GetValueNames() -notcontains $valueName) {
    New-ItemProperty `
        -Path $path `
        -Name $valueName `
        -Value 1 `
        -PropertyType DWord
}
```

# 🗁 Modify Registry Values

Use `Set-ItemProperty` to update an existing registry value.

**Change a string value:**

```powershell
Set-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "ApplicationName" `
    -Value "Updated Application"
```

**Change a DWORD value:**

```powershell
Set-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "Enabled" `
    -Value 0
```

**Change an expandable string:**

```powershell
Set-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "DataDirectory" `
    -Value "%USERPROFILE%\Documents"
```

**Update multiple values:**

```powershell
$path = "HKCU:\Software\ExampleApplication"

Set-ItemProperty -Path $path -Name "Enabled" -Value 1
Set-ItemProperty -Path $path -Name "ApplicationName" -Value "Updated Application"
Set-ItemProperty -Path $path -Name "MaximumSize" -Value 200000
```

`Set-ItemProperty` can create a value when the specified property does not exist. Use `New-ItemProperty` when explicitly creating a value with a defined registry type.

# 🗁 Remove Registry Values

Use `Remove-ItemProperty` to delete a registry value without deleting its parent key.

**Remove a specific value:**

```powershell
Remove-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "Enabled"
```

**Remove multiple values:**

```powershell
$path = "HKCU:\Software\ExampleApplication"

Remove-ItemProperty `
    -Path $path `
    -Name "ApplicationName", "MaximumSize"
```

**Remove a value without confirmation:**

```powershell
Remove-ItemProperty `
    -Path HKCU:\Software\ExampleApplication `
    -Name "Enabled" `
    -Confirm:$false
```

**Check whether a value exists before removing it:**

```powershell
$path = "HKCU:\Software\ExampleApplication"
$valueName = "Enabled"

$key = Get-Item $path

if ($key.GetValueNames() -contains $valueName) {
    Remove-ItemProperty -Path $path -Name $valueName
}
```

# 🗁 Remove Registry Keys

Use `Remove-Item` to delete registry keys.

**Remove an empty key:**

```powershell
Remove-Item HKCU:\Software\ExampleApplication
```

**Remove a key and its contents:**

```powershell
Remove-Item `
    -Path HKCU:\Software\ExampleApplication `
    -Recurse
```

**Remove a key without confirmation:**

```powershell
Remove-Item `
    -Path HKCU:\Software\ExampleApplication `
    -Recurse `
    -Force `
    -Confirm:$false
```

**Remove a key only if it exists:**

```powershell
$path = "HKCU:\Software\ExampleApplication"

if (Test-Path $path) {
    Remove-Item -Path $path -Recurse
}
```

Deleting a registry key recursively removes its subkeys and values. Verify the target path before executing a deletion command.

# 🗁 Rename Registry Keys

Use `Rename-Item` to rename a registry key.

**Rename a key:**

```powershell
Rename-Item `
    -Path HKCU:\Software\ExampleApplication `
    -NewName "ExampleApplicationBackup"
```

**Rename a nested key:**

```powershell
Rename-Item `
    -Path HKCU:\Software\ExampleApplication\Settings `
    -NewName "OldSettings"
```

# 🗁 Copy Registry Keys

Use `Copy-Item` to copy registry keys.

**Copy an application configuration key:**

```powershell
Copy-Item `
    -Path HKCU:\Software\ExampleApplication `
    -Destination HKCU:\Software\ExampleApplicationBackup `
    -Recurse
```

**Copy a nested key:**

```powershell
Copy-Item `
    -Path HKCU:\Software\ExampleApplication\Settings `
    -Destination HKCU:\Software\ExampleApplication\SettingsBackup `
    -Recurse
```

**Verify the copied key:**

```powershell
Test-Path HKCU:\Software\ExampleApplicationBackup
```

# 🗁 Registry Backup and Restore

Backing up registry configuration helps recover settings after accidental changes.

PowerShell provides `reg.exe` for exporting and importing registry data.

**Export a user registry key:**

```powershell
reg export `
    "HKCU\Software\ExampleApplication" `
    ".\ExampleApplication.reg" `
    /y
```

**Export a machine-wide registry key:**

```powershell
reg export `
    "HKLM\SOFTWARE\ExampleApplication" `
    ".\ExampleApplication.reg" `
    /y
```

**Import a registry backup:**

```powershell
reg import ".\ExampleApplication.reg"
```

**Verify the exported backup file:**

```powershell
Test-Path ".\ExampleApplication.reg"
```

**Export registry configuration using PowerShell:**

```powershell
$path = "HKCU:\Software\ExampleApplication"

Get-ItemProperty -Path $path |
    Export-Clixml -Path ".\ExampleApplication.xml"
```

`Export-Clixml` exports PowerShell object data, not a native registry backup. It does not automatically preserve every registry value type or reconstruct the complete key hierarchy.

For full registry key backup and restoration, prefer `reg export` and `reg import`.

# 🗁 Registry Backup with reg.exe

The Windows `reg.exe` utility provides additional registry management capabilities.

**Query a registry key:**

```powershell
reg query "HKCU\Software\Microsoft"
```

**Query a specific value:**

```powershell
reg query `
    "HKCU\Software\Microsoft" `
    /v ExampleValue
```

**Query all subkeys recursively:**

```powershell
reg query "HKCU\Software\Microsoft" /s
```

**Add a string value:**

```powershell
reg add `
    "HKCU\Software\ExampleApplication" `
    /v ApplicationName `
    /t REG_SZ `
    /d "My Application" `
    /f
```

**Add a DWORD value:**

```powershell
reg add `
    "HKCU\Software\ExampleApplication" `
    /v Enabled `
    /t REG_DWORD `
    /d 1 `
    /f
```

**Delete a registry value:**

```powershell
reg delete `
    "HKCU\Software\ExampleApplication" `
    /v Enabled `
    /f
```

**Delete a registry key and its subkeys:**

```powershell
reg delete `
    "HKCU\Software\ExampleApplication" `
    /f
```

**Export a registry key:**

```powershell
reg export `
    "HKCU\Software\ExampleApplication" `
    ".\ExampleApplication.reg" `
    /y
```

**Import a registry file:**

```powershell
reg import ".\ExampleApplication.reg"
```

# 🗁 Registry Permissions

Registry keys use Windows security descriptors to control access.

Use `Get-Acl` to inspect registry permissions.

**Get permissions for a registry key:**

```powershell
Get-Acl HKCU:\Software\ExampleApplication
```

**Display the security descriptor:**

```powershell
Get-Acl HKCU:\Software\ExampleApplication |
    Format-List *
```

**Display access rules:**

```powershell
$acl = Get-Acl HKCU:\Software\ExampleApplication

$acl.Access |
    Select-Object IdentityReference, RegistryRights,
        AccessControlType, IsInherited
```

**Inspect permissions for a machine-wide key:**

```powershell
Get-Acl HKLM:\SOFTWARE\Microsoft
```

Changing registry permissions requires appropriate privileges and careful security review.

# 🗁 Registry Permissions Management

Use `Set-Acl` to apply a modified access control list.

**Create a registry access rule:**

```powershell
$path = "HKCU:\Software\ExampleApplication"

$acl = Get-Acl $path

$rule = New-Object System.Security.AccessControl.RegistryAccessRule(
    "BUILTIN\Users",
    "ReadKey",
    "Allow"
)

$acl.SetAccessRule($rule)

Set-Acl -Path $path -AclObject $acl
```

**Inspect the updated permissions:**

```powershell
(Get-Acl $path).Access |
    Format-Table IdentityReference, RegistryRights, AccessControlType
```

Registry permissions can affect application behavior and system security. Avoid granting broad write or full-control permissions unnecessarily.

# 🗁 Registry Search

Search registry keys and values for specific information.

**Search subkey names:**

```powershell
Get-ChildItem HKCU:\Software -Recurse |
    Where-Object {
        $_.PSChildName -like "*Example*"
    }
```

**Search value names:**

```powershell
Get-ChildItem HKCU:\Software -Recurse |
    ForEach-Object {
        $key = Get-Item $_.PSPath

        foreach ($name in $key.GetValueNames()) {
            if ($name -like "*Version*") {
                [PSCustomObject]@{
                    Path = $key.Name
                    ValueName = $name
                    Value = $key.GetValue($name)
                }
            }
        }
    }
```

**Search string values for a keyword:**

```powershell
Get-ChildItem HKCU:\Software -Recurse |
    ForEach-Object {
        $key = Get-Item $_.PSPath

        foreach ($name in $key.GetValueNames()) {
            $value = $key.GetValue($name)

            if ($value -is [string] -and $value -like "*Example*") {
                [PSCustomObject]@{
                    Path = $key.Name
                    Name = $name
                    Value = $value
                }
            }
        }
    }
```

# 🗁 Registry Environment Variables

Windows stores environment configuration in the Registry.

**Read current user environment variables:**

```powershell
Get-ItemProperty "HKCU:\Environment"
```

**Read machine-wide environment variables:**

```powershell
Get-ItemProperty `
    "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment"
```

**Create a user environment variable:**

```powershell
New-ItemProperty `
    -Path "HKCU:\Environment" `
    -Name "MY_APP_HOME" `
    -Value "C:\Applications\MyApp" `
    -PropertyType ExpandString
```

**Modify a user environment variable:**

```powershell
Set-ItemProperty `
    -Path "HKCU:\Environment" `
    -Name "MY_APP_HOME" `
    -Value "D:\Applications\MyApp"
```

**Remove a user environment variable:**

```powershell
Remove-ItemProperty `
    -Path "HKCU:\Environment" `
    -Name "MY_APP_HOME"
```

Environment changes stored in the Registry may not immediately appear in already-running processes. New processes generally receive updated environment settings after the changes are propagated.

# 🗁 Registry Architecture: 32-bit and 64-bit

Windows supports different registry views for 32-bit and 64-bit applications.

On 64-bit Windows, some registry locations are redirected or separated between 32-bit and 64-bit application views.

For example:

```text
HKEY_LOCAL_MACHINE
└── SOFTWARE
    ├── Application64
    └── WOW6432Node
        └── Application32
```

The `WOW6432Node` path is commonly used for 32-bit application registry data on 64-bit Windows.

**Inspect the operating system architecture:**

```powershell
[Environment]::Is64BitOperatingSystem
```

**Inspect the current PowerShell process architecture:**

```powershell
[Environment]::Is64BitProcess
```

**Read the 64-bit registry view:**

```powershell
$registry = [Microsoft.Win32.RegistryKey]::OpenBaseKey(
    [Microsoft.Win32.RegistryHive]::LocalMachine,
    [Microsoft.Win32.RegistryView]::Registry64
)

$key = $registry.OpenSubKey("SOFTWARE\Microsoft")

if ($key) {
    $key.GetSubKeyNames()
    $key.Close()
}

$registry.Close()
```

**Read the 32-bit registry view:**

```powershell
$registry = [Microsoft.Win32.RegistryKey]::OpenBaseKey(
    [Microsoft.Win32.RegistryHive]::LocalMachine,
    [Microsoft.Win32.RegistryView]::Registry32
)

$key = $registry.OpenSubKey("SOFTWARE\Microsoft")

if ($key) {
    $key.GetSubKeyNames()
    $key.Close()
}

$registry.Close()
```

Using explicit registry views is useful when administering applications that use different architectures.

# 🗁 Common Windows Registry Locations

The following locations are frequently used in Windows administration.

| Registry Path | Purpose |
|---|---|
| `HKCU:\Software` | Current user application settings |
| `HKLM:\SOFTWARE` | Machine-wide application settings |
| `HKLM:\SYSTEM\CurrentControlSet\Services` | Windows services and drivers configuration |
| `HKLM:\SYSTEM\CurrentControlSet\Control` | System control configuration |
| `HKCU:\Environment` | Current user environment variables |
| `HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` | System environment variables |
| `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall` | Installed application information |
| `HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall` | 32-bit installed application information on 64-bit Windows |
| `HKCU:\Software\Microsoft\Windows\CurrentVersion\Run` | Current user startup entries |
| `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Machine-wide startup entries |

Registry locations and their contents can vary between Windows versions and installed applications.

# 🗁 Practical Example: List Installed Applications

Installed application information is commonly stored under the Windows Uninstall registry keys.

```powershell
$registryPaths = @(
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*"
    "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*"
    "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*"
)

$applications = foreach ($path in $registryPaths) {
    Get-ItemProperty -Path $path -ErrorAction SilentlyContinue |
        Where-Object {
            $_.DisplayName
        } |
        Select-Object DisplayName, DisplayVersion,
            Publisher, InstallDate, UninstallString
}

$applications |
    Sort-Object DisplayName -Unique |
    Format-Table -AutoSize
```

**Export installed application information:**

```powershell
$applications |
    Export-Csv `
        -Path ".\installed-applications.csv" `
        -NoTypeInformation
```

This method reads registered uninstall information. It may not include portable applications or software that does not register an uninstall entry.

# 🗁 Practical Example: Manage Startup Applications

Windows stores some startup entries in the Registry.

**List current user startup entries:**

```powershell
Get-ItemProperty `
    "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

**List machine-wide startup entries:**

```powershell
Get-ItemProperty `
    "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
```

**Create a current user startup entry:**

```powershell
New-ItemProperty `
    -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
    -Name "ExampleApplication" `
    -Value '"C:\Applications\ExampleApplication.exe"' `
    -PropertyType String
```

**Remove a current user startup entry:**

```powershell
Remove-ItemProperty `
    -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run" `
    -Name "ExampleApplication"
```

Startup entries should reference valid executable paths and be reviewed before modification.

# 🗁 Practical Example: Create Application Configuration

Create a structured application configuration in the Registry.

```powershell
$registryPath = "HKCU:\Software\ExampleApplication"

New-Item -Path $registryPath -Force

New-ItemProperty `
    -Path $registryPath `
    -Name "ApplicationName" `
    -Value "Example Application" `
    -PropertyType String `
    -Force

New-ItemProperty `
    -Path $registryPath `
    -Name "Version" `
    -Value "1.0.0" `
    -PropertyType String `
    -Force

New-ItemProperty `
    -Path $registryPath `
    -Name "Enabled" `
    -Value 1 `
    -PropertyType DWord `
    -Force

New-ItemProperty `
    -Path $registryPath `
    -Name "MaximumUsers" `
    -Value 100 `
    -PropertyType DWord `
    -Force

Get-ItemProperty -Path $registryPath
```

# 🗁 Practical Example: Export and Restore Application Settings

Back up an application registry key before modifying its configuration.

```powershell
$registryPath = "HKCU\Software\ExampleApplication"
$backupFile = ".\ExampleApplication-backup.reg"

reg export $registryPath $backupFile /y

if ($LASTEXITCODE -eq 0) {
    Write-Output "Registry backup created successfully."
}
else {
    throw "Registry backup failed."
}
```

Restore the backup when needed:

```powershell
$backupFile = ".\ExampleApplication-backup.reg"

if (Test-Path $backupFile) {
    reg import $backupFile

    if ($LASTEXITCODE -eq 0) {
        Write-Output "Registry backup restored successfully."
    }
    else {
        throw "Registry restoration failed."
    }
}
else {
    Write-Output "Backup file not found."
}
```

# 🗁 Practical Example: Registry Configuration Audit

Create a report showing selected registry values.

```powershell
$registryPath = "HKCU:\Software\ExampleApplication"

if (Test-Path $registryPath) {
    $key = Get-Item $registryPath

    $report = foreach ($name in $key.GetValueNames()) {
        [PSCustomObject]@{
            RegistryPath = $key.Name
            ValueName = if ($name -eq "") {
                "(Default)"
            }
            else {
                $name
            }
            Value = $key.GetValue($name)
            ValueType = $key.GetValueKind($name)
        }
    }

    $report | Format-Table -AutoSize

    $report |
        Export-Csv `
            -Path ".\registry-audit.csv" `
            -NoTypeInformation
}
else {
    Write-Output "Registry key does not exist."
}
```

# 🗁 Registry Troubleshooting

Common Registry-related problems include:

* Registry key does not exist.
* Registry value is missing.
* Access is denied.
* Incorrect registry data type.
* Application configuration is not updated.
* A 32-bit application reads a different registry view.
* Registry changes are not reflected in an already-running application.

**Check whether a key exists:**

```powershell
$path = "HKCU:\Software\ExampleApplication"

if (Test-Path $path) {
    Write-Output "Registry key exists."
}
else {
    Write-Output "Registry key does not exist."
}
```

**Read a value safely:**

```powershell
$path = "HKCU:\Software\ExampleApplication"
$valueName = "Enabled"

if (Test-Path $path) {
    $key = Get-Item $path

    if ($key.GetValueNames() -contains $valueName) {
        $key.GetValue($valueName)
    }
    else {
        Write-Output "Registry value not found."
    }
}
else {
    Write-Output "Registry key not found."
}
```

**Handle access errors:**

```powershell
try {
    Get-ItemProperty `
        -Path "HKLM:\SOFTWARE\Microsoft" `
        -ErrorAction Stop
}
catch {
    Write-Output "Unable to read registry configuration."
    Write-Output $_.Exception.Message
}
```

**Check a registry value's data type:**

```powershell
$key = Get-Item HKCU:\Software\ExampleApplication

$key.GetValueKind("Enabled")
```

# 🗁 Registry Management Workflow

A controlled registry management process reduces configuration errors.

```mermaid
flowchart TD
    A["Start Registry Management"] --> B["Identify Registry Hive and Path"]
    B --> C["Check Whether Key Exists"]
    C --> D{"Key Exists?"}
    D -->|No| E["Create Key if Required"]
    D -->|Yes| F["Inspect Existing Values"]
    E --> F
    F --> G["Export Backup"]
    G --> H["Apply Registry Changes"]
    H --> I["Verify Updated Values"]
    I --> J{"Configuration Correct?"}
    J -->|Yes| K["Complete"]
    J -->|No| L["Restore Backup"]
    L --> M["Investigate the Problem"]
```

Recommended sequence:

1. Identify the correct registry hive and key.
2. Confirm the target path and value names.
3. Inspect existing configuration.
4. Export a backup of the relevant key.
5. Apply the required changes.
6. Verify the resulting registry values and types.
7. Test the affected application or Windows component.
8. Restore the backup if the change causes unexpected behavior.

# 🗁 Registry Command Reference

| Command | Purpose |
|---|---|
| `Get-PSProvider` | Lists PowerShell providers |
| `Get-PSDrive` | Lists PowerShell drives |
| `Get-Item` | Retrieves a registry key |
| `Get-ChildItem` | Lists registry subkeys |
| `Get-ItemProperty` | Retrieves registry values |
| `Get-ItemPropertyValue` | Retrieves a specific registry value |
| `New-Item` | Creates a registry key |
| `New-ItemProperty` | Creates a registry value |
| `Set-ItemProperty` | Modifies a registry value |
| `Remove-ItemProperty` | Removes a registry value |
| `Remove-Item` | Removes a registry key |
| `Rename-Item` | Renames a registry key |
| `Copy-Item` | Copies registry keys |
| `Test-Path` | Checks whether a registry path exists |
| `Get-Acl` | Retrieves registry permissions |
| `Set-Acl` | Changes registry permissions |
| `Export-Clixml` | Exports PowerShell object data |
| `Import-Clixml` | Imports PowerShell object data |

# 🗁 Registry Utility Reference

| Command | Purpose |
|---|---|
| `reg query` | Queries registry keys and values |
| `reg add` | Creates or modifies registry values |
| `reg delete` | Deletes registry keys or values |
| `reg export` | Exports registry keys |
| `reg import` | Imports registry files |
| `reg copy` | Copies registry keys |
| `reg compare` | Compares registry keys |
| `reg save` | Saves a registry key to a hive file |
| `reg restore` | Restores a saved registry hive |
| `reg load` | Loads a hive file |
| `reg unload` | Unloads a previously loaded hive |

# 🗁 Best Practices

* Back up registry keys before making changes.
* Verify registry paths and value names before modifying them.
* Prefer the current user's hive when configuring user-specific settings.
* Use machine-wide registry locations only when system-wide configuration is required.
* Use the correct registry value type.
* Avoid deleting unknown registry keys or values.
* Avoid modifying Windows system keys without understanding their purpose.
* Use explicit registry views when working with 32-bit and 64-bit applications.
* Inspect registry permissions before troubleshooting access problems.
* Use `-WhatIf` where supported to preview potentially destructive PowerShell operations.
* Use `-Confirm` when additional confirmation is appropriate.
* Run administrative PowerShell sessions only when elevated privileges are necessary.
* Keep backups outside the registry location being modified.
* Test registry automation in a controlled environment.
* Document configuration changes for auditing and recovery.
* Prefer supported Windows configuration tools and documented application settings over undocumented registry modifications.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell Files and Directories](./06-files-and-directories.md)
* [PowerShell Processes and Services](./07-processes-and-services.md)
* [PowerShell Networking](./08-networking.md)
* [PowerShell System Administration](./10-system-administration.md)
