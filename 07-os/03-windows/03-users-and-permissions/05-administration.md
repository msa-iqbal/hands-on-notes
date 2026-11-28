# Windows User Administration

Windows user administration involves managing user accounts, groups, credentials, account policies, and access to system resources.

Effective user administration helps maintain system security, enforce access control, and ensure that users have the permissions required to perform their responsibilities.

# 🗁 User Account Management

Windows supports several ways to manage local and organizational user accounts.

Common account types include:

* Local user accounts.
* Microsoft accounts.
* Domain accounts.
* Microsoft Entra ID accounts.
* Built-in system accounts.

Local accounts are managed on an individual Windows computer, while domain and cloud-based accounts can be centrally managed through organizational identity services.

# 🗁 Manage Users Through Settings

Windows provides a graphical interface for managing user accounts.

Navigate to:

```text
Settings
└── Accounts
    ├── Your info
    ├── Sign-in options
    ├── Other users
    └── Access work or school
```

Available options depend on the Windows edition and account configuration.

# 🗁 Manage Users Through Computer Management

Computer Management provides administrative tools for managing local users and groups.

Open it using:

```powershell
compmgmt.msc
```

Navigate to:

```text
Computer Management
└── System Tools
    └── Local Users and Groups
        ├── Users
        └── Groups
```

From this interface, administrators can:

* Create local user accounts.
* Rename accounts.
* Disable or enable accounts.
* Reset passwords.
* Configure account properties.
* Add users to groups.
* Remove users from groups.

Local Users and Groups is not available in every Windows edition, including standard Windows Home installations.

# 🗁 Manage Users with PowerShell

PowerShell provides commands for managing local user accounts.

List local users:

```powershell
Get-LocalUser
```

Display a specific account:

```powershell
Get-LocalUser -Name "Administrator"
```

Create a new local user:

```powershell
$password = Read-Host "Enter password" -AsSecureString

New-LocalUser `
    -Name "developer" `
    -Password $password `
    -FullName "Developer Account" `
    -Description "Local development account"
```

Disable a user:

```powershell
Disable-LocalUser -Name "developer"
```

Enable a user:

```powershell
Enable-LocalUser -Name "developer"
```

Rename a user:

```powershell
Rename-LocalUser `
    -Name "developer" `
    -NewName "devuser"
```

Remove a user:

```powershell
Remove-LocalUser -Name "devuser"
```

These commands manage local accounts and generally require an elevated PowerShell session.

# 🗁 Manage Local Groups

Local groups simplify permission management by allowing administrators to assign permissions to multiple users through group membership.

List local groups:

```powershell
Get-LocalGroup
```

Display group members:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Create a group:

```powershell
New-LocalGroup `
    -Name "Developers" `
    -Description "Local software development team"
```

Add a user to a group:

```powershell
Add-LocalGroupMember `
    -Group "Developers" `
    -Member "developer"
```

Remove a user from a group:

```powershell
Remove-LocalGroupMember `
    -Group "Developers" `
    -Member "developer"
```

Remove a group:

```powershell
Remove-LocalGroup -Name "Developers"
```

# 🗁 Manage Users with Command Prompt

Windows also provides traditional command-line utilities for local account administration.

List local users:

```cmd
net user
```

Display account details:

```cmd
net user developer
```

Create a user:

```cmd
net user developer * /add
```

The asterisk prompts for a password rather than exposing it directly in the command.

Disable an account:

```cmd
net user developer /active:no
```

Enable an account:

```cmd
net user developer /active:yes
```

Delete an account:

```cmd
net user developer /delete
```

Display local groups:

```cmd
net localgroup
```

Display members of the Administrators group:

```cmd
net localgroup Administrators
```

Add a user to a group:

```cmd
net localgroup Administrators developer /add
```

Remove a user from a group:

```cmd
net localgroup Administrators developer /delete
```

# 🗁 Password Management

Password management is an important part of account administration.

Administrators can reset local account passwords when necessary.

Using PowerShell:

```powershell
$newPassword = Read-Host "Enter new password" -AsSecureString

Set-LocalUser `
    -Name "developer" `
    -Password $newPassword
```

Using Command Prompt:

```cmd
net user developer *
```

The command prompts for a new password.

Password policies can enforce:

* Minimum password length.
* Password complexity requirements.
* Password history.
* Maximum password age.
* Minimum password age.
* Account lockout thresholds.

# 🗁 Account Lockout Policy

Account lockout policies help protect accounts against repeated failed sign-in attempts.

Open the Local Security Policy editor:

```powershell
secpol.msc
```

Navigate to:

```text
Security Settings
└── Account Policies
    └── Account Lockout Policy
```

Common settings include:

| Policy | Purpose |
|---|---|
| Account lockout duration | Defines how long an account remains locked |
| Account lockout threshold | Defines the number of failed sign-in attempts before lockout |
| Reset account lockout counter after | Defines when the failed-attempt counter resets |

The available policy settings depend on Windows edition and organizational policy.

# 🗁 Password Policy Configuration

Navigate to:

```text
Security Settings
└── Account Policies
    └── Password Policy
```

Important settings include:

* Enforce password history.
* Maximum password age.
* Minimum password age.
* Minimum password length.
* Password must meet complexity requirements.
* Store passwords using reversible encryption.

Inspect local password and lockout policy settings:

```cmd
net accounts
```

Configure minimum password length:

```cmd
net accounts /minpwlen:12
```

Configure maximum password age:

```cmd
net accounts /maxpwage:90
```

Configure minimum password age:

```cmd
net accounts /minpwage:1
```

These commands configure local account policy where supported. Domain account policies may be controlled centrally.

# 🗁 User Account Information

Windows provides several utilities for inspecting the current account and its security context.

Display the current username:

```cmd
whoami
```

Display the current user's security identifier:

```cmd
whoami /user
```

Display group memberships:

```cmd
whoami /groups
```

Display account privileges:

```cmd
whoami /priv
```

Display detailed user and group information:

```cmd
whoami /all
```

Display environment variables associated with the current user:

```cmd
set
```

# 🗁 Built-in Windows Accounts

Windows creates several built-in accounts for system administration and service execution.

| Account | Purpose |
|---|---|
| Administrator | Built-in administrative account |
| Guest | Limited account traditionally intended for guest access |
| SYSTEM | Highly privileged operating system account |
| LOCAL SERVICE | Service account with limited local privileges |
| NETWORK SERVICE | Service account with limited local privileges and network identity |
| DefaultAccount | System-managed account used for certain Windows scenarios |

The built-in Administrator and Guest accounts are local security principals. Their availability and default state depend on Windows configuration.

# 🗁 User Profile Management

A Windows user profile stores user-specific configuration and data.

Common profile locations:

```text
C:\Users\
```

Example:

```text
C:\Users\developer\
├── Desktop\
├── Documents\
├── Downloads\
├── Pictures\
├── Music\
├── Videos\
├── AppData\
│   ├── Local\
│   ├── LocalLow\
│   └── Roaming\
└── NTUSER.DAT
```

Important profile components:

| Component | Purpose |
|---|---|
| Desktop | User desktop files and shortcuts |
| Documents | User documents |
| Downloads | Downloaded files |
| AppData\Local | Machine-specific application data |
| AppData\LocalLow | Lower-integrity application data |
| AppData\Roaming | User application settings that may roam in supported environments |
| NTUSER.DAT | User-specific Registry hive |

Display the current profile path:

```powershell
$env:USERPROFILE
```

Display the application data directories:

```powershell
$env:APPDATA
$env:LOCALAPPDATA
```

# 🗁 User Administration Best Practices

* Follow the principle of least privilege.
* Avoid using administrator accounts for everyday activities.
* Assign permissions through groups rather than individual accounts where practical.
* Disable unused accounts.
* Remove unnecessary group memberships.
* Enforce appropriate password and account lockout policies.
* Use multi-factor authentication where supported.
* Review account activity and security events.
* Keep user profiles and important data protected.
* Document account creation, modification, and removal procedures.
* Use centralized identity management for organizational environments.

# 🗁 Troubleshooting User Accounts

**User Cannot Sign In**

Check:

* Whether the account is enabled.
* Whether the password is correct.
* Whether the account is locked.
* Whether the account has expired.
* Whether domain or identity services are available.

Inspect account details:

```cmd
net user developer
```

**User Cannot Access a Folder**

Inspect permissions:

```cmd
icacls "C:\Shared"
```

Verify the user's group memberships:

```cmd
whoami /groups
```

**User Is Missing Administrative Privileges**

Check Administrators group membership:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

Add the account if administrative access is authorized:

```powershell
Add-LocalGroupMember `
    -Group "Administrators" `
    -Member "developer"
```

**User Profile Is Not Loading**

Investigate:

* User profile service errors.
* Profile directory permissions.
* Disk space availability.
* Corrupted profile data.
* Relevant Windows event logs.

Review the Application log in Event Viewer for User Profile Service events.

# 🗁 Summary

Windows user administration covers account lifecycle management, group membership, password policies, account lockout, and user profile management.

PowerShell, Command Prompt, Computer Management, and Local Security Policy provide complementary tools for managing local Windows accounts and enforcing access policies.
