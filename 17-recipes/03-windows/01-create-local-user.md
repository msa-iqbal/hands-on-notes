# Create a Local Windows User

A local Windows user account provides an individual identity for accessing a Windows computer. Each account can have its own profile, files, application settings, permissions, and security configuration.

Creating separate user accounts helps administrators control access, maintain accountability, and apply the principle of least privilege.

Windows supports several account types, including:

* Local user accounts.
* Microsoft accounts.
* Domain user accounts.
* Microsoft Entra ID accounts.

This guide focuses on creating and managing **local user accounts** using Windows Settings, Computer Management, Command Prompt, and PowerShell.

# 🗁 Objectives

By the end of this guide, you will be able to:

* Understand Windows local user accounts.
* Create a local user through Windows Settings.
* Create users using Computer Management.
* Create users using PowerShell.
* Create users using Command Prompt.
* Set and change account passwords.
* Add users to local groups.
* Inspect account properties.
* Disable, enable, and remove local accounts.
* Apply basic account security practices.

# 🗁 Understand Local Windows Accounts

A local account is stored and managed on the Windows computer where it is created.

Unlike a domain account, a local account does not require a domain controller for basic authentication.

Local accounts are commonly used for:

* Personal computers.
* Standalone office workstations.
* Local administrative access.
* Development and testing environments.
* Systems that are not joined to an Active Directory domain.

Each local account has a Security Identifier (SID), which Windows uses internally to identify the account and manage permissions.

The account name alone is not the security identity. Windows permissions and access-control entries reference the SID.

# 🗁 Understand Account Types

Windows local accounts commonly operate with different privilege levels.

| Account Type | Description |
|---|---|
| Standard User | Performs normal activities without unrestricted administrative privileges |
| Administrator | Can perform system-wide administrative operations |
| Guest | Historically intended for limited temporary access; generally disabled or unavailable for normal use |

A standard user should be used for everyday work. Administrator privileges should be granted only when required.

# 🗁 Understand Local Users and Groups

Windows maintains local security groups to simplify permission management.

Common built-in groups include:

| Group | Purpose |
|---|---|
| Administrators | Members can perform administrative operations |
| Users | Standard local users |
| Guests | Restricted guest access |
| Remote Desktop Users | Users permitted to connect through Remote Desktop when other requirements are met |
| Backup Operators | Members have specific backup and restore privileges |
| Remote Management Users | Members can access certain remote management interfaces |

Group membership determines which permissions and privileges a user receives.

A user can belong to multiple groups simultaneously.

# 🗁 Create a Local User Through Windows Settings

Windows 10 and Windows 11 provide a graphical interface for creating local accounts.

**Steps:**

1. Open **Settings**.
2. Navigate to **Accounts**.
3. Open **Other users** or **Family & other users**, depending on the Windows version.
4. Select **Add account**.
5. When prompted for an email address or phone number, select **I don't have this person's sign-in information**.
6. Select **Add a user without a Microsoft account**.
7. Enter the username.
8. Enter and confirm a password if required.
9. Configure security questions when prompted.
10. Select **Next**.

The new account should appear in the list of other users.

<text id="settings-note">The exact labels and navigation may differ slightly between Windows 10 and Windows 11 builds.</text>

# 🗁 Change an Account to Administrator Through Settings

A newly created account is generally a standard user.

To grant administrator privileges:

1. Open **Settings**.
2. Navigate to **Accounts**.
3. Select **Other users**.
4. Select the account.
5. Choose **Change account type**.
6. Select **Administrator**.
7. Confirm the change.

Use this option only when the user genuinely requires administrative access.

# 🗁 Create a Local User Using Computer Management

Computer Management provides a traditional administrative interface for managing local accounts.

**Steps:**

1. Press `Win + R`.
2. Enter:

```text
compmgmt.msc
```

1. Press Enter.
2. Expand **System Tools**.
3. Open **Local Users and Groups**.
4. Select **Users**.
5. Right-click the Users folder.
6. Select **New User**.
7. Enter the username.
8. Enter and confirm the password.
9. Configure the password options.
10. Select **Create**.

Example account configuration:

| Field | Example |
|---|---|
| User name | `developer01` |
| Full name | `Development User` |
| Description | `Local development account` |
| Password | A unique strong password |

The following options may be available:

* User must change password at next logon.
* User cannot change password.
* Password never expires.
* Account is disabled.

Choose these settings according to the organization's account policy.

**Important:** The Local Users and Groups management console is not available in every Windows edition. For example, some Windows Home installations do not include this management interface.

# 🗁 Create a Local User Using PowerShell

PowerShell provides a convenient way to create and manage local accounts.

Open PowerShell as Administrator.

Create a secure password:

```powershell
$Password = Read-Host "Enter password" -AsSecureString
```

Create the account:

```powershell
New-LocalUser `
    -Name "developer01" `
    -Password $Password `
    -FullName "Development User" `
    -Description "Local development account"
```

The `New-LocalUser` cmdlet creates a local user account.

Verify the account:

```powershell
Get-LocalUser -Name "developer01"
```

Display all local accounts:

```powershell
Get-LocalUser
```

Display detailed account information:

```powershell
Get-LocalUser -Name "developer01" | Format-List *
```

The `Microsoft.PowerShell.LocalAccounts` module provides these cmdlets on supported Windows systems. Some commands may not be available in 32-bit PowerShell running on a 64-bit Windows system.

# 🗁 Create a Local Administrator Using PowerShell

Create the account first:

```powershell
$Password = Read-Host "Enter password" -AsSecureString

New-LocalUser `
    -Name "adminuser" `
    -Password $Password `
    -FullName "Local Administrator" `
    -Description "Administrative account"
```

Add the account to the local Administrators group:

```powershell
Add-LocalGroupMember `
    -Group "Administrators" `
    -Member "adminuser"
```

Verify group membership:

```powershell
Get-LocalGroupMember -Group "Administrators"
```

A local account should receive administrator membership only when the required administrative responsibilities justify it.

# 🗁 Create a Local User Using Command Prompt

Windows provides the `net user` command for local account management.

Open Command Prompt as Administrator.

Create a user:

```cmd
net user developer01 * /add
```

The `*` prompts for the password rather than exposing it directly in the command.

Create a user with a full name and description:

```cmd
net user developer01 * /add /fullname:"Development User" /comment:"Local development account"
```

Verify the account:

```cmd
net user developer01
```

Display all local users:

```cmd
net user
```

Add a user to the Administrators group:

```cmd
net localgroup Administrators developer01 /add
```

Verify the group membership:

```cmd
net localgroup Administrators
```

The `net user` and `net localgroup` commands are useful for administrative scripts and troubleshooting.

# 🗁 Understand User Profile Directories

When a local user signs in for the first time, Windows creates a user profile.

A typical profile directory is:

```text
C:\Users\developer01
```

It can contain:

| Directory | Purpose |
|---|---|
| Desktop | User desktop files |
| Documents | User documents |
| Downloads | Downloaded files |
| Pictures | User pictures |
| Videos | User videos |
| AppData | Application-specific user data |
| Contacts | Contact-related user data, where used |

The profile path is not necessarily identical to the username. Windows may adjust the folder name when conflicts or existing profiles are present.

Display the current user's profile directory:

```powershell
$env:USERPROFILE
```

Display the current user:

```powershell
whoami
```

Inspect user profiles:

```powershell
Get-CimInstance Win32_UserProfile |
    Select-Object LocalPath, SID, Loaded
```

Do not manually delete a profile directory while its user is signed in. Profile removal should be performed through appropriate Windows profile-management procedures.

# 🗁 Set and Change a Local User Password

PowerShell can change a local account password.

Create a secure password value:

```powershell
$NewPassword = Read-Host "Enter new password" -AsSecureString
```

Set the password:

```powershell
Set-LocalUser `
    -Name "developer01" `
    -Password $NewPassword
```

Using Command Prompt:

```cmd
net user developer01 *
```

This prompts for a new password.

A password should be unique, sufficiently long, and protected from disclosure.

Avoid putting plaintext passwords directly into scripts, command-line arguments, or shared configuration files.

# 🗁 Configure Password Expiration Settings

Inspect password-related account properties:

```powershell
Get-LocalUser -Name "developer01" |
    Select-Object Name, PasswordRequired, PasswordLastSet, PasswordExpires
```

To require a password:

```powershell
Set-LocalUser `
    -Name "developer01" `
    -PasswordNeverExpires $false
```

To configure an account so its password does not expire:

```powershell
Set-LocalUser `
    -Name "developer01" `
    -PasswordNeverExpires $true
```

Avoid setting passwords to never expire unless there is a documented requirement and compensating security controls.

Password expiration behavior can also be affected by local security policies and organizational policies.

# 🗁 Add a User to a Local Group

Group membership provides access to specific resources and privileges.

Add a user to the Users group:

```powershell
Add-LocalGroupMember `
    -Group "Users" `
    -Member "developer01"
```

Add a user to Remote Desktop Users:

```powershell
Add-LocalGroupMember `
    -Group "Remote Desktop Users" `
    -Member "developer01"
```

Inspect group members:

```powershell
Get-LocalGroupMember -Group "Remote Desktop Users"
```

List local groups:

```powershell
Get-LocalGroup
```

Remove a user from a group:

```powershell
Remove-LocalGroupMember `
    -Group "Remote Desktop Users" `
    -Member "developer01"
```

A group membership change does not automatically enable the associated Windows feature. For example, Remote Desktop must also be enabled and correctly configured.

# 🗁 Enable and Disable a Local User

Disable an account when it should no longer be permitted to sign in.

Using PowerShell:

```powershell
Disable-LocalUser -Name "developer01"
```

Enable the account:

```powershell
Enable-LocalUser -Name "developer01"
```

Verify the account status:

```powershell
Get-LocalUser -Name "developer01" |
    Select-Object Name, Enabled
```

Using Command Prompt:

```cmd
net user developer01 /active:no
```

Enable the account:

```cmd
net user developer01 /active:yes
```

Disabling an account is generally preferable to immediately deleting it when access must be suspended but the account's identity and associated files may still be needed.

# 🗁 Rename a Local User

PowerShell can rename a local account.

```powershell
Rename-LocalUser `
    -Name "developer01" `
    -NewName "developer02"
```

Verify the change:

```powershell
Get-LocalUser
```

Renaming an account does not automatically rename its existing profile directory under `C:\Users`.

Applications and scripts that depend on the old account name may also require updates.

# 🗁 Remove a Local User

Remove an account when it is no longer required.

Using PowerShell:

```powershell
Remove-LocalUser -Name "developer01"
```

Using Command Prompt:

```cmd
net user developer01 /delete
```

Verify removal:

```powershell
Get-LocalUser -Name "developer01"
```

Removing a user account does not necessarily delete its existing user profile directory or all files owned by the account.

Before removing an account:

* Confirm that the account is no longer required.
* Identify files owned by the user.
* Back up required user data.
* Review scheduled tasks and services using the account.
* Check application dependencies.
* Confirm whether the account owns any shared resources.

# 🗁 Create Multiple Local Users with PowerShell

PowerShell can automate account creation for several users.

Example:

```powershell
$Users = @(
    "developer01",
    "developer02",
    "tester01"
)

foreach ($User in $Users) {

    if (Get-LocalUser -Name $User -ErrorAction SilentlyContinue) {
        Write-Host "User already exists: $User"
        continue
    }

    $Password = Read-Host "Enter password for $User" -AsSecureString

    New-LocalUser `
        -Name $User `
        -Password $Password `
        -Description "Created through PowerShell automation"

    Write-Host "Created user: $User"
}
```

This example prompts for each password individually.

For larger environments, use an approved identity-management process rather than embedding credentials in scripts.

# 🗁 Create a Reusable User Creation Script

The following script creates a local user and optionally adds the account to the local Administrators group.

Create a PowerShell script:

```powershell
New-Item -ItemType Directory -Path C:\Scripts -Force
notepad C:\Scripts\Create-LocalUser.ps1
```

Add:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$Username,

    [Parameter(Mandatory = $true)]
    [string]$FullName,

    [string]$Description = "Local user account",

    [switch]$Administrator
)

# Check administrative privileges

$currentPrincipal = New-Object Security.Principal.WindowsPrincipal(
    [Security.Principal.WindowsIdentity]::GetCurrent()
)

$isAdmin = $currentPrincipal.IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator
)

if (-not $isAdmin) {
    throw "Run this script as Administrator."
}

# Check whether the account already exists

$ExistingUser = Get-LocalUser `
    -Name $Username `
    -ErrorAction SilentlyContinue

if ($ExistingUser) {
    throw "User already exists: $Username"
}

# Collect password securely

$Password = Read-Host `
    "Enter password for $Username" `
    -AsSecureString

# Create the local user

New-LocalUser `
    -Name $Username `
    -Password $Password `
    -FullName $FullName `
    -Description $Description

Write-Host "User created successfully: $Username"

# Optional administrator membership

if ($Administrator) {

    Add-LocalGroupMember `
        -Group "Administrators" `
        -Member $Username

    Write-Host "User added to Administrators group."
}
```

Run the script for a standard user:

```powershell
.\Create-LocalUser.ps1 `
    -Username "developer01" `
    -FullName "Development User" `
    -Description "Local development account"
```

Run it for an administrator:

```powershell
.\Create-LocalUser.ps1 `
    -Username "adminuser" `
    -FullName "Local Administrator" `
    -Administrator
```

The administrator option should be used only when required.

# 🗁 Verify Local User Configuration

After creating an account, verify its configuration.

Check the account:

```powershell
Get-LocalUser -Name "developer01" |
    Format-List Name, FullName, Description, Enabled, SID
```

Check group membership:

```powershell
Get-LocalGroup |
    ForEach-Object {
        $GroupName = $_.Name

        Get-LocalGroupMember -Group $GroupName -ErrorAction SilentlyContinue |
            Where-Object Name -Match "developer01" |
            Select-Object @{Name="Group";Expression={$GroupName}}, Name, SID
    }
```

Check the account using Command Prompt:

```cmd
net user developer01
```

Sign out and test authentication with the new account when appropriate.

# 🗁 Common Problems and Troubleshooting

**Access is denied**

Possible causes:

* PowerShell is not running as Administrator.
* The current account lacks the required privileges.
* Local security policies restrict the operation.

Check the current user:

```powershell
whoami
```

Open an elevated PowerShell session and retry.

**The user already exists**

Check the account:

```powershell
Get-LocalUser -Name "developer01"
```

Choose a different username or manage the existing account.

**New-LocalUser is not recognized**

Check the available command:

```powershell
Get-Command New-LocalUser
```

Inspect the LocalAccounts module:

```powershell
Get-Module -ListAvailable Microsoft.PowerShell.LocalAccounts
```

Use a supported Windows PowerShell environment if the required module is unavailable.

**Local Users and Groups is unavailable**

Some Windows editions do not include the Local Users and Groups management console.

Use PowerShell or Command Prompt instead.

**The account cannot access a shared folder**

Check:

* Local group membership.
* Share permissions.
* NTFS permissions.
* Account authentication context.
* Network connectivity.
* Whether the account is enabled.

Both share permissions and NTFS permissions affect access to a network share.

**The account cannot sign in**

Check the account status:

```powershell
Get-LocalUser -Name "developer01" |
    Select-Object Name, Enabled, PasswordRequired, PasswordExpires
```

Also inspect relevant Windows security events and local account policies.

# 🗁 Security Best Practices

* Create individual accounts instead of sharing one account among multiple people.
* Use standard accounts for routine work.
* Grant administrator membership only when necessary.
* Use strong, unique passwords.
* Avoid storing plaintext passwords in scripts.
* Disable unused accounts.
* Remove accounts only after checking ownership and dependencies.
* Review local group membership periodically.
* Apply appropriate account lockout and password policies.
* Use Windows security auditing where appropriate.
* Keep administrative accounts separate from everyday accounts.
* Document account creation, modification, and removal.
* Use centralized identity management for domain-managed environments.

# 🗁 Useful Command Reference

| Command | Description |
|---|---|
| `Get-LocalUser` | List local user accounts |
| `Get-LocalUser -Name USER` | Inspect a local account |
| `New-LocalUser` | Create a local account |
| `Set-LocalUser` | Modify account properties |
| `Rename-LocalUser` | Rename an account |
| `Enable-LocalUser` | Enable an account |
| `Disable-LocalUser` | Disable an account |
| `Remove-LocalUser` | Remove an account |
| `Get-LocalGroup` | List local groups |
| `Get-LocalGroupMember` | List group members |
| `Add-LocalGroupMember` | Add a user to a group |
| `Remove-LocalGroupMember` | Remove a user from a group |
| `net user` | Manage local user accounts |
| `net localgroup` | Manage local groups |
| `whoami` | Display current identity |

# 🗁 Final Checklist

* [ ] A local user account has been created.
* [ ] The username and account description are correct.
* [ ] A secure password has been configured.
* [ ] The account type is appropriate.
* [ ] Required local group membership has been configured.
* [ ] Administrator privileges have not been granted unnecessarily.
* [ ] The account status has been verified.
* [ ] User profile creation has been checked.
* [ ] Authentication has been tested.
* [ ] Account details have been documented.

# 🗁 Summary

Local Windows user accounts provide separate identities and security boundaries for people and administrative tasks.

Windows Settings, Computer Management, PowerShell, and Command Prompt all provide ways to create and manage local users.

PowerShell is especially useful for repeatable administration and automation, while graphical tools are convenient for individual account-management tasks.

Always verify account configuration, control group membership carefully, and follow the principle of least privilege.
