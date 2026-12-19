# Windows User Accounts

Windows user accounts provide identity and access management for people, applications, and system processes interacting with a Windows computer.

Each account represents a security identity that Windows uses to authenticate users, assign permissions, manage user profiles, and control access to system resources.

Understanding Windows user accounts is essential for system administration, access control, security management, domain environments, and troubleshooting login problems.

# 🗁 What Is a Windows User Account?

A Windows user account is an identity used to access a computer or network resource.

An account typically contains:

* A username.
* A security identifier (SID).
* Authentication information.
* Group memberships.
* Security privileges.
* A user profile.
* Access permissions.

Windows uses accounts to determine who is attempting to access a resource and what that identity is allowed to do.

For example:

```text
Computer
|
+-- Administrator
|
+-- Developer
|
+-- StandardUser
|
+-- Guest
```

Each account has its own security identity and may have different permissions.

# 🗁 Windows Account Types

Windows supports different account types depending on the environment and authentication configuration.

Common account categories include:

| Account Type | Description | Typical Usage |
|---|---|---|
| Local Account | Exists on an individual Windows computer | Personal computers and standalone systems |
| Microsoft Account | Consumer identity associated with Microsoft services | Personal Windows devices |
| Domain Account | Managed by Active Directory Domain Services | Organizational environments |
| Microsoft Entra ID Account | Organizational identity managed through Microsoft Entra ID | Cloud-connected business environments |
| Built-in Administrator | Predefined local administrative account | System administration and recovery |
| Guest Account | Limited-access account concept | Restricted or temporary access scenarios |
| Service Account | Identity used by services or applications | Background processes and automation |

The exact account types and sign-in options available depend on Windows edition, configuration, and organizational policies.

# 🗁 Local User Accounts

A local account is stored and managed on an individual Windows computer.

It can authenticate users without requiring an internet connection or centralized identity provider.

Example:

```text
Computer: WORKSTATION-01
Username: Developer
```

The local account is identified using a computer-qualified name:

```text
WORKSTATION-01\Developer
```

Local accounts are useful for:

* Personal computers.
* Standalone workstations.
* Local testing environments.
* Offline administration.
* Isolated systems.

Create a local account using PowerShell:

```powershell
$Password = Read-Host "Enter password" -AsSecureString

New-LocalUser `
    -Name "Developer" `
    -Password $Password `
    -FullName "Development User" `
    -Description "Local development account"
```

List local user accounts:

```powershell
Get-LocalUser
```

Inspect a specific account:

```powershell
Get-LocalUser -Name "Developer"
```

# 🗁 Microsoft Accounts

A Microsoft account is a consumer identity used to access Microsoft services and supported Windows sign-in experiences.

It can be associated with services such as:

* Microsoft Store.
* OneDrive.
* Microsoft 365.
* Outlook.com.
* Windows device synchronization.
* Other Microsoft consumer services.

A Microsoft account is different from a local account because its identity is managed through Microsoft's online identity infrastructure.

Windows can also maintain a local user profile for a person signing in with a Microsoft account.

A Microsoft account does not automatically grant local administrator privileges. Account privileges and group membership still determine local access rights.

# 🗁 Domain User Accounts

A domain account is managed through Active Directory Domain Services (AD DS).

Organizations use domain accounts to centralize identity management and authentication across multiple computers and network resources.

Example:

```text
Domain: COMPANY.LOCAL
Username: iqbal
```

The domain-qualified username is:

```text
COMPANY\iqbal
```

Domain accounts support centralized administration of:

* User identities.
* Password policies.
* Group memberships.
* Authentication.
* Network resource access.
* Group Policy.
* Organizational access control.

A domain controller provides directory and authentication services for the domain.

Domain accounts are commonly used in enterprise environments.

# 🗁 Microsoft Entra ID Accounts

Microsoft Entra ID is Microsoft's cloud-based identity and access management service.

It provides organizational identity management for cloud applications and supported Windows sign-in scenarios.

Common capabilities include:

* Cloud-based authentication.
* Single sign-on.
* Multi-factor authentication.
* Conditional Access.
* Application identity management.
* Device identity and management integration.

Microsoft Entra ID accounts are different from traditional Active Directory domain accounts.

Organizations can also configure hybrid identity environments that integrate on-premises Active Directory with Microsoft Entra ID.

# 🗁 Built-in Windows Accounts

Windows includes predefined accounts used for administration and system operations.

Important examples include:

| Account | Purpose |
|---|---|
| Administrator | Built-in local administrative account |
| Guest | Built-in account intended for limited guest access |
| DefaultAccount | System-managed account used for certain system scenarios |
| WDAGUtilityAccount | System-managed account associated with Windows Defender Application Guard on supported systems |

The built-in Administrator account has a well-known security identifier relative to the local machine and is commonly disabled by default on client installations.

Inspect built-in accounts:

```powershell
Get-LocalUser |
    Select-Object Name, Enabled, Description, SID
```

The existence and enabled state of predefined accounts can vary by Windows installation and configuration.

# 🗁 Administrator Account

The Administrator account has extensive privileges on a Windows computer.

It can perform administrative tasks such as:

* Installing and removing software.
* Managing local user accounts.
* Changing system configuration.
* Managing services.
* Modifying protected system files.
* Configuring security settings.
* Managing storage and devices.

Windows User Account Control (UAC) helps protect administrative operations by requiring appropriate elevation.

Inspect the built-in Administrator account:

```powershell
Get-LocalUser -Name "Administrator"
```

Enable the account:

```powershell
Enable-LocalUser -Name "Administrator"
```

Disable the account:

```powershell
Disable-LocalUser -Name "Administrator"
```

The account's actual name may be changed, localized, or managed by organizational policy. Use its SID or enumerate local accounts when necessary.

# 🗁 Standard User Accounts

A standard user account provides access to ordinary desktop and application functionality without unrestricted administrative privileges.

Standard users can generally:

* Run installed applications.
* Create and manage personal files.
* Change permitted user-specific settings.
* Access resources for which they have permissions.
* Use approved system features.

They generally cannot perform protected administrative operations without elevation or an authorized administrator's credentials.

Standard accounts are recommended for routine daily activities because they reduce the impact of accidental or malicious administrative operations.

# 🗁 Service Accounts

A service account is an identity used by a Windows service or application to perform background operations.

Examples include:

* Database services.
* Web server services.
* Backup services.
* Monitoring agents.
* Application workers.

Windows supports built-in service identities such as:

| Account | Description |
|---|---|
| LocalSystem | Highly privileged local system identity |
| LocalService | Local service identity with limited local privileges |
| NetworkService | Limited local identity that can use computer credentials for network authentication |

Services can also run under dedicated local or domain user accounts.

Inspect services and their configured accounts:

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State
```

For production systems, use appropriately restricted service identities and grant only the permissions required by the application.

# 🗁 Security Identifier (SID)

A Security Identifier (SID) is a unique identifier assigned to a security principal.

Windows uses SIDs to identify users, groups, and other security principals.

A SID generally follows this structure:

```text
S-1-5-21-<Identifier>-<Identifier>-<Identifier>-<RID>
```

Example:

```text
S-1-5-21-123456789-987654321-123456789-1001
```

The final component is commonly called the Relative Identifier (RID).

Important characteristics:

* SIDs identify security principals.
* Windows uses SIDs in access-control decisions.
* Renaming an account does not normally change its SID.
* File and registry permissions reference SIDs rather than relying only on account names.
* Deleted account SIDs may remain in access-control entries as unresolved identities.

Display the current user's SID:

```powershell
[System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
```

Inspect local users and their SIDs:

```powershell
Get-LocalUser |
    Select-Object Name, SID
```

# 🗁 Windows User Profiles

A user profile stores settings and user-specific data associated with an account.

The default profile location is:

```text
C:\Users\<Username>
```

Example:

```text
C:\Users\Developer
```

A typical profile contains:

```text
C:\Users\Developer
|
+-- Desktop
|
+-- Documents
|
+-- Downloads
|
+-- Pictures
|
+-- Music
|
+-- Videos
|
+-- AppData
```

User profiles provide separation between different users on the same computer.

Windows can create a profile automatically when a user signs in for the first time.

Inspect the current user profile:

```powershell
$env:USERPROFILE
```

List local profile information:

```powershell
Get-CimInstance Win32_UserProfile |
    Select-Object LocalPath, Loaded, Special
```

# 🗁 User Account Control (UAC)

User Account Control is a Windows security feature that helps prevent unauthorized administrative changes.

It uses elevation mechanisms to ensure that administrative operations run with appropriate privileges.

Important UAC concepts include:

* Standard user tokens.
* Administrator approval mode.
* Elevation prompts.
* Secure desktop prompts.
* Application manifests.
* Administrative consent.

For administrators running with UAC enabled, Windows commonly uses separate standard and elevated access tokens.

When an application requires administrative privileges, Windows can request approval or administrator credentials.

Examples of operations that may require elevation:

* Installing system-wide software.
* Modifying protected system directories.
* Changing security policies.
* Installing device drivers.
* Managing certain Windows services.

UAC is not a replacement for account permissions or a complete security boundary. It is an additional protection mechanism within Windows security architecture.

# 🗁 Create Local User Accounts

Windows provides graphical and command-line methods for creating local accounts.

Using PowerShell:

```powershell
$Password = Read-Host "Enter password" -AsSecureString

New-LocalUser `
    -Name "TestUser" `
    -Password $Password `
    -FullName "Test User" `
    -Description "Temporary testing account"
```

Verify the account:

```powershell
Get-LocalUser -Name "TestUser"
```

Using Command Prompt:

```cmd
net user TestUser * /add
```

The asterisk prompts for a password rather than placing it directly in the command.

List local users:

```cmd
net user
```

# 🗁 Change User Passwords

Administrators can reset passwords for local accounts.

Using PowerShell:

```powershell
$Password = Read-Host "Enter new password" -AsSecureString

Set-LocalUser -Name "TestUser" -Password $Password
```

Using Command Prompt:

```cmd
net user TestUser *
```

The command prompts for the new password.

A standard user can also change their own password through supported Windows sign-in and account-management interfaces.

# 🗁 Rename Local User Accounts

A local user account can be renamed without creating a new account.

Using PowerShell:

```powershell
Rename-LocalUser `
    -Name "TestUser" `
    -NewName "Developer"
```

Verify the updated account name:

```powershell
Get-LocalUser -Name "Developer"
```

Renaming an account does not automatically rename its existing user profile directory.

For example, the profile may remain:

```text
C:\Users\TestUser
```

even after the account is renamed to `Developer`.

Changing a profile directory requires a separate, carefully planned procedure.

# 🗁 Enable and Disable User Accounts

Administrators can enable or disable local accounts.

Enable an account:

```powershell
Enable-LocalUser -Name "TestUser"
```

Disable an account:

```powershell
Disable-LocalUser -Name "TestUser"
```

Inspect account status:

```powershell
Get-LocalUser |
    Select-Object Name, Enabled
```

Using Command Prompt:

```cmd
net user TestUser /active:yes
```

Disable the account:

```cmd
net user TestUser /active:no
```

Disabling an account prevents normal sign-in through that account but does not delete its profile or personal files.

# 🗁 Delete Local User Accounts

Administrators can remove local accounts that are no longer required.

Using PowerShell:

```powershell
Remove-LocalUser -Name "TestUser"
```

Using Command Prompt:

```cmd
net user TestUser /delete
```

Deleting a local account removes the account identity but should not be assumed to remove its existing user profile directory or all associated data.

Before deleting an account, review:

* User-owned files.
* Application data.
* Scheduled tasks.
* Services using the account.
* File and folder permissions.
* Scripts and automation dependencies.

# 🗁 Inspect Logged-In Users

Windows provides several methods for identifying users currently signed in to a computer.

Display the current username:

```powershell
whoami
```

Display the complete security identity:

```powershell
whoami /all
```

List local sessions:

```cmd
query user
```

Display the current logon session information:

```cmd
whoami /user
```

These commands are useful when troubleshooting account and session-related problems.

# 🗁 Local Users and Groups Management

Windows provides a graphical administrative console for managing local users and groups.

Open the console:

```cmd
lusrmgr.msc
```

Common management tasks include:

* Creating local accounts.
* Renaming accounts.
* Disabling accounts.
* Resetting passwords.
* Adding users to groups.
* Configuring account properties.

The Local Users and Groups console is not available in every Windows edition, particularly some Home editions.

PowerShell and Command Prompt provide alternative management methods where supported.

# 🗁 Account Security Best Practices

Follow these practices when managing Windows accounts:

* Use standard user accounts for routine daily activities.
* Reserve administrative accounts for privileged operations.
* Use strong, unique authentication credentials.
* Enable multi-factor authentication where supported.
* Disable unused accounts.
* Remove accounts that are no longer required.
* Avoid sharing user credentials.
* Use dedicated identities for services and automation.
* Grant accounts only the permissions they require.
* Monitor administrative account activity.
* Review local administrators regularly.
* Apply appropriate password and account-lockout policies.

# 🗁 Practical Lab: Manage Windows User Accounts

Complete these exercises on a test Windows machine or virtual machine.

**Exercise 1: List local user accounts**

```powershell
Get-LocalUser |
    Format-Table Name, Enabled, LastLogon, SID
```

Identify enabled and disabled accounts.

**Exercise 2: Create a local user**

```powershell
$Password = Read-Host "Enter password" -AsSecureString

New-LocalUser `
    -Name "LabUser" `
    -Password $Password `
    -Description "Windows account management lab"
```

Verify the account:

```powershell
Get-LocalUser -Name "LabUser"
```

**Exercise 3: Inspect account identity**

```powershell
Get-LocalUser -Name "LabUser" |
    Select-Object Name, SID, Enabled
```

Compare the account name with its SID.

**Exercise 4: Disable and enable an account**

```powershell
Disable-LocalUser -Name "LabUser"
```

Verify its status:

```powershell
Get-LocalUser -Name "LabUser"
```

Enable it again:

```powershell
Enable-LocalUser -Name "LabUser"
```

**Exercise 5: Inspect user profiles**

```powershell
Get-CimInstance Win32_UserProfile |
    Select-Object LocalPath, Loaded, Special
```

Identify the profiles currently loaded and their directory locations.

**Exercise 6: Inspect service identities**

```powershell
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State
```

Identify services running under built-in service identities and dedicated accounts.

**Exercise 7: Remove the lab account**

```powershell
Remove-LocalUser -Name "LabUser"
```

Verify that the account no longer appears:

```powershell
Get-LocalUser
```

# 🗁 Knowledge Check

1. What is a Windows user account?
2. What is the difference between a local account and a domain account?
3. What is Microsoft Entra ID?
4. What is the purpose of the built-in Administrator account?
5. Why are standard user accounts recommended for daily activities?
6. What is a service account?
7. What is a Security Identifier (SID)?
8. What is the purpose of a Windows user profile?
9. What is User Account Control?
10. What is the difference between disabling and deleting an account?
11. Which PowerShell command creates a local user?
12. Which PowerShell command lists local user accounts?
13. Does renaming an account automatically rename its profile directory?
14. Why should service accounts have restricted permissions?

# 🗁 Key Takeaways

* Windows user accounts represent security identities.
* Local, Microsoft, domain, and Microsoft Entra ID accounts serve different identity-management scenarios.
* Administrator and standard user accounts have different privilege levels.
* Service accounts provide identities for background services and applications.
* SIDs uniquely identify users and other security principals.
* User profiles store user-specific settings and data.
* UAC helps protect administrative operations through elevation controls.
* PowerShell and Command Prompt support local account administration.
* Disabling an account is different from deleting it.
* Least privilege, strong authentication, and regular account reviews improve security.

# 🗁 Further Reading

* [Local Accounts](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/local-accounts)
* [New-LocalUser PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/new-localuser)
* [Get-LocalUser PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser)
* [Windows User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/)
* [Security Identifiers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)
* [Windows User Profiles](https://learn.microsoft.com/en-us/windows/client-management/user-profiles)
* [Windows Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-service-accounts)
