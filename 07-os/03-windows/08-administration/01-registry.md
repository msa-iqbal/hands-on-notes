# Windows Registry

The Windows Registry is a hierarchical database that stores configuration settings for the Windows operating system, hardware devices, installed applications, users, and system services.

Windows and applications use the Registry to retrieve and maintain configuration information.

# 🗁 Registry Architecture

The Registry organizes configuration data into keys, subkeys, and values.

```text
Registry
│
├── HKEY_LOCAL_MACHINE
│   ├── SOFTWARE
│   ├── SYSTEM
│   └── HARDWARE
│
├── HKEY_CURRENT_USER
│   ├── Control Panel
│   └── Software
│
├── HKEY_CLASSES_ROOT
│
├── HKEY_USERS
│
└── HKEY_CURRENT_CONFIG
```

### 🖆 Registry Components

| Component | Description |
|---|---|
| Registry Hive | A logical collection of registry keys and values |
| Key | A container that organizes configuration data |
| Subkey | A key nested inside another key |
| Value | A named configuration entry |
| Data Type | Defines the format of stored value data |

### 🖆 Registry Value Types

| Type | Description |
|---|---|
| REG_SZ | Null-terminated string |
| REG_EXPAND_SZ | Expandable string containing environment variables |
| REG_BINARY | Binary data |
| REG_DWORD | 32-bit integer |
| REG_QWORD | 64-bit integer |
| REG_MULTI_SZ | Multiple null-terminated strings |

# 🗁 Main Registry Hives

Windows exposes five commonly used predefined registry roots.

### 🖆 HKEY_LOCAL_MACHINE (HKLM)

Stores machine-wide configuration settings.

Common locations:

```text
HKEY_LOCAL_MACHINE\SOFTWARE
HKEY_LOCAL_MACHINE\SYSTEM
HKEY_LOCAL_MACHINE\HARDWARE
HKEY_LOCAL_MACHINE\SECURITY
```

Typical information:

* Installed application configuration.
* Windows services and drivers.
* Hardware and device configuration.
* System-wide settings.

### 🖆 HKEY_CURRENT_USER (HKCU)

Stores configuration settings for the currently logged-in user.

Common locations:

```text
HKEY_CURRENT_USER\Control Panel
HKEY_CURRENT_USER\Environment
HKEY_CURRENT_USER\Software
```

Typical information:

* Desktop preferences.
* User-specific application settings.
* Environment variables.
* Personalization settings.

### 🖆 HKEY_CLASSES_ROOT (HKCR)

Provides information about file associations, registered file types, and COM class registrations.

Example:

```text
HKEY_CLASSES_ROOT\.txt
HKEY_CLASSES_ROOT\Directory
```

It is primarily a merged view of relevant information from `HKLM\Software\Classes` and `HKCU\Software\Classes`.

### 🖆 HKEY_USERS (HKU)

Contains configuration profiles for loaded user accounts.

Each user profile is identified by a Security Identifier (SID).

Example:

```text
HKEY_USERS\.DEFAULT
HKEY_USERS\S-1-5-21-...
```

### 🖆 HKEY_CURRENT_CONFIG (HKCC)

Provides access to the current hardware profile configuration.

It is a view of configuration information stored under:

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Hardware Profiles\Current
```

# 🗁 Registry Editor

Registry Editor (`regedit.exe`) is the graphical tool for viewing and modifying Registry configuration.

### 🖆 Open Registry Editor

Press:

```text
Win + R
```

Enter:

```text
regedit
```

Or run:

```powershell
Start-Process regedit.exe
```

### 🖆 Registry Editor Interface

The Registry Editor contains two main sections:

* Left pane: Displays registry hives, keys, and subkeys.
* Right pane: Displays values and their associated data.

### 🖆 Navigate to a Registry Key

Example:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion
```

Expand the keys in the left pane to navigate through the hierarchy.

# 🗁 Registry Command-Line Tools

Windows provides several command-line tools for managing Registry data.

### 🖆 reg.exe

`reg.exe` is the built-in command-line utility for Registry operations.

Display help:

```powershell
reg /?
```

Display a key and its values:

```powershell
reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion"
```

Query a specific value:

```powershell
reg query "HKCU\Environment" /v PATH
```

Search recursively:

```powershell
reg query "HKLM\SOFTWARE\Microsoft" /s
```

### 🖆 Create a Registry Key

```powershell
reg add "HKCU\Software\MyApplication"
```

### 🖆 Create a String Value

```powershell
reg add "HKCU\Software\MyApplication" `
  /v ApplicationName `
  /t REG_SZ `
  /d "My Application" `
  /f
```

### 🖆 Create a DWORD Value

```powershell
reg add "HKCU\Software\MyApplication" `
  /v Enabled `
  /t REG_DWORD `
  /d 1 `
  /f
```

### 🖆 Modify a Registry Value

```powershell
reg add "HKCU\Software\MyApplication" `
  /v ApplicationName `
  /t REG_SZ `
  /d "Updated Application" `
  /f
```

### 🖆 Delete a Registry Value

```powershell
reg delete "HKCU\Software\MyApplication" /v Enabled /f
```

### 🖆 Delete a Registry Key

```powershell
reg delete "HKCU\Software\MyApplication" /f
```

# 🗁 PowerShell Registry Management

PowerShell provides Registry access through the Registry provider.

The Registry provider exposes Registry keys as a hierarchical PowerShell drive.

### 🖆 Registry Drives

Display available Registry drives:

```powershell
Get-PSDrive -PSProvider Registry
```

Common drives:

| Drive | Registry Hive |
|---|---|
| HKLM: | HKEY_LOCAL_MACHINE |
| HKCU: | HKEY_CURRENT_USER |

### 🖆 Navigate Registry Keys

```powershell
Set-Location HKCU:\Software
```

Display the current location:

```powershell
Get-Location
```

List Registry subkeys:

```powershell
Get-ChildItem HKLM:\SOFTWARE
```

### 🖆 Read Registry Values

```powershell
Get-ItemProperty "HKCU:\Environment"
```

Read a specific value:

```powershell
Get-ItemPropertyValue `
  -Path "HKCU:\Environment" `
  -Name "TEMP"
```

### 🖆 Create Registry Keys

```powershell
New-Item -Path "HKCU:\Software\MyApplication"
```

### 🖆 Create Registry Values

```powershell
New-ItemProperty `
  -Path "HKCU:\Software\MyApplication" `
  -Name "Version" `
  -Value "1.0" `
  -PropertyType String
```

Create a DWORD value:

```powershell
New-ItemProperty `
  -Path "HKCU:\Software\MyApplication" `
  -Name "Enabled" `
  -Value 1 `
  -PropertyType DWord
```

### 🖆 Modify Registry Values

```powershell
Set-ItemProperty `
  -Path "HKCU:\Software\MyApplication" `
  -Name "Version" `
  -Value "2.0"
```

### 🖆 Remove Registry Values

```powershell
Remove-ItemProperty `
  -Path "HKCU:\Software\MyApplication" `
  -Name "Enabled"
```

### 🖆 Remove Registry Keys

```powershell
Remove-Item "HKCU:\Software\MyApplication" -Recurse
```

# 🗁 Registry Backup and Restore

Backing up Registry keys allows configuration data to be restored when necessary.

### 🖆 Export a Registry Key

Using Registry Editor:

1. Open `regedit`.
2. Navigate to the required Registry key.
3. Right-click the key.
4. Select **Export**.
5. Choose a destination and filename.

Using `reg.exe`:

```powershell
reg export "HKCU\Software\MyApplication" `
  "C:\Backup\MyApplication.reg" /y
```

### 🖆 Import a Registry File

```powershell
reg import "C:\Backup\MyApplication.reg"
```

### 🖆 Save a Registry Hive

```powershell
reg save HKLM\SOFTWARE "C:\Backup\SOFTWARE.hiv" /y
```

### 🖆 Restore a Registry Hive

```powershell
reg restore HKLM\SOFTWARE "C:\Backup\SOFTWARE.hiv"
```

Hive restoration has restrictions, including requirements related to the target hive and its state. It is not a general-purpose replacement for importing a `.reg` file.

# 🗁 Registry File Format

A `.reg` file contains Registry configuration data that can be imported into Windows.

Example:

```reg
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Software\MyApplication]
"ApplicationName"="My Application"
"Version"="1.0"
"Enabled"=dword:00000001
```

### 🖆 Registry File Structure

| Element | Purpose |
|---|---|
| Header | Identifies the Registry file format |
| Key path | Specifies the destination Registry key |
| Value name | Identifies the configuration entry |
| Value data | Contains the stored configuration |
| Value type | Determines how the data is represented |

# 🗁 Registry Troubleshooting

### 🖆 Check a Registry Value

```powershell
Get-ItemPropertyValue `
  -Path "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion" `
  -Name "ProductName"
```

### 🖆 Find Installed Application Information

```powershell
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall"
```

Check the 32-bit application registration view on 64-bit Windows:

```powershell
Get-ChildItem "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall"
```

### 🖆 Check Windows Version Information

```powershell
Get-ItemProperty `
  "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion"
```

### 🖆 Check Startup Configuration

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Machine-wide startup entries can also be stored under:

```text
HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

### 🖆 Check Environment Variables

```powershell
Get-ItemProperty "HKCU:\Environment"
```

# 🗁 Registry Best Practices

* Export important Registry keys before modifying them.
* Avoid modifying unknown Registry values.
* Use administrative privileges only when required.
* Prefer supported Windows settings and administrative tools over direct Registry modifications.
* Document Registry changes in production environments.
* Avoid deleting entire Registry branches without understanding their dependencies.
* Use PowerShell scripts for repeatable Registry administration.
* Remember that Registry changes can affect system stability, application behavior, and user profiles.
