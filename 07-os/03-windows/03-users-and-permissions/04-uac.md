# User Account Control (UAC)

User Account Control (UAC) is a Windows security feature that helps prevent unauthorized changes to the operating system. It prompts users for approval or administrator credentials when an operation requires elevated privileges.

UAC reduces the risk of malware and accidental changes by ensuring that administrative operations require explicit authorization.

# 🗁 Why UAC Exists

Without UAC, applications running under an administrator account could perform system-wide changes without requesting additional approval.

UAC introduces an elevation mechanism that helps protect:

* System files and directories.
* Windows Registry configuration.
* Device drivers and system services.
* Security settings.
* User account and permission configurations.
* Applications that require administrative privileges.

# 🗁 How UAC Works

Windows normally launches applications using a standard user security context, even when the signed-in account belongs to the Administrators group.

When an application requests administrative privileges, Windows evaluates the request and may display a UAC prompt.

The user must approve the elevation or provide administrator credentials, depending on the account type and system configuration.

The general process is:

1. A user launches an application or performs an administrative operation.
2. Windows checks whether the operation requires elevated privileges.
3. If elevation is required, Windows requests approval or administrator credentials.
4. The user approves or denies the request.
5. If approved, the operation runs with the required elevated privileges.

# 🗁 Standard User vs Administrator

Windows distinguishes between standard user privileges and administrative privileges.

| Account Type | Behavior |
|---|---|
| Standard User | Performs ordinary tasks without administrative privileges |
| Administrator | Can approve elevation and perform administrative operations |
| Built-in Administrator | Has a special administrator account with different default UAC behavior |

An administrator account does not mean every application automatically runs with full administrative privileges.

# 🗁 UAC Prompt Types

UAC can display different prompts depending on the operation and security configuration.

**Consent Prompt**

Requests approval from an administrator before allowing an application to run with elevated privileges.

**Credential Prompt**

Requests an administrator username and password when a standard user attempts an administrative operation.

**Secure Desktop Prompt**

Displays the UAC prompt on a protected desktop to reduce the possibility of other processes interfering with the prompt.

# 🗁 UAC Notification Levels

Windows provides several UAC notification settings.

| Setting | Behavior |
|---|---|
| Always notify | Prompts when applications attempt to install software or make system changes, and when users change Windows settings |
| Notify when apps try to make changes | Notifies users when applications request system changes |
| Notify without dimming the desktop | Displays prompts without switching to the secure desktop |
| Never notify | Disables normal UAC notifications and weakens the protection provided by UAC |

The available options can vary depending on Windows edition, policy configuration, and system version.

# 🗁 Configure UAC Through Control Panel

1. Open the Start menu.
2. Search for `Change User Account Control settings`.
3. Open the result.
4. Move the slider to the required notification level.
5. Select **OK**.
6. Approve the UAC prompt if requested.

# 🗁 Configure UAC Through Command Line

The UAC notification behavior is controlled by Windows security policy and Registry settings.

Open Command Prompt or PowerShell as an administrator to inspect the relevant Registry values.

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
```

Important values include:

| Registry Value | Purpose |
|---|---|
| `EnableLUA` | Enables or disables UAC behavior |
| `ConsentPromptBehaviorAdmin` | Controls administrator elevation prompt behavior |
| `ConsentPromptBehaviorUser` | Controls how standard users are prompted for elevation |
| `PromptOnSecureDesktop` | Controls whether elevation prompts use the secure desktop |
| `EnableInstallerDetection` | Controls installer detection for applications requiring elevation |

# 🗁 Modify UAC Registry Settings

The following command enables UAC:

```powershell
Set-ItemProperty `
    -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
    -Name EnableLUA `
    -Value 1
```

Enable the secure desktop for elevation prompts:

```powershell
Set-ItemProperty `
    -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
    -Name PromptOnSecureDesktop `
    -Value 1
```

Some UAC policy changes require Windows to be restarted before they take effect.

# 🗁 Run Applications as Administrator

There are several ways to launch an application with elevated privileges.

**Start Menu**

1. Search for the application.
2. Right-click the application.
3. Select **Run as administrator**.
4. Approve the UAC prompt.

**File Explorer**

1. Locate the executable file.
2. Right-click it.
3. Select **Run as administrator**.

**PowerShell**

```powershell
Start-Process powershell -Verb RunAs
```

Run Command Prompt as administrator:

```powershell
Start-Process cmd -Verb RunAs
```

Run a specific executable with elevation:

```powershell
Start-Process "C:\Windows\System32\notepad.exe" -Verb RunAs
```

# 🗁 Check Administrator Privileges

Check the current Windows identity:

```powershell
whoami
```

Display the current user's group memberships:

```powershell
whoami /groups
```

Check whether the current PowerShell session is elevated:

```powershell
$isAdmin = ([Security.Principal.WindowsPrincipal] `
    [Security.Principal.WindowsIdentity]::GetCurrent()
).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)

$isAdmin
```

A result of `True` indicates that the current process has an elevated administrator token.

# 🗁 UAC and User Account Types

UAC behaves differently depending on the account type.

**Administrator Account**

* Uses a filtered access token for normal application execution.
* Can approve elevation requests.
* Can perform administrative operations after elevation.

**Standard User Account**

* Uses standard user privileges.
* Cannot independently approve administrator elevation.
* Must provide credentials for an administrator account when required.

**Built-in Administrator Account**

* Has special UAC behavior.
* May run applications with elevated privileges without the standard consent prompt, depending on system configuration.
* Should not be used as the normal everyday account.

# 🗁 UAC and Group Policy

Organizations can centrally manage UAC behavior through Group Policy.

Open the Local Group Policy Editor:

```powershell
gpedit.msc
```

Navigate to:

```text
Computer Configuration
└── Windows Settings
    └── Security Settings
        └── Local Policies
            └── Security Options
```

Relevant policies include:

* User Account Control: Run all administrators in Admin Approval Mode.
* User Account Control: Behavior of the elevation prompt for administrators.
* User Account Control: Behavior of the elevation prompt for standard users.
* User Account Control: Switch to the secure desktop when prompting for elevation.
* User Account Control: Detect application installations and prompt for elevation.

Policy availability depends on the Windows edition and administrative configuration.

# 🗁 UAC Virtualization

UAC virtualization is a compatibility mechanism for certain legacy applications that attempt to write to protected system locations.

Instead of allowing an ordinary application to modify protected locations directly, Windows can redirect some write operations to per-user virtualized locations.

For example, an application attempting to write to a protected location may have its data redirected under the user's profile.

UAC virtualization:

* Supports certain legacy applications.
* Does not replace proper application permissions.
* Does not apply to all applications.
* Is generally unavailable to applications running with elevated privileges.
* Is not a substitute for correctly designing application storage locations.

Modern applications should store user-specific data in appropriate locations such as `%APPDATA%` or `%LOCALAPPDATA%`.

# 🗁 UAC Security Best Practices

* Keep UAC enabled.
* Use a standard account for routine activities when practical.
* Approve elevation requests only when the operation is expected.
* Verify the publisher and purpose of applications requesting elevation.
* Avoid setting UAC to Never notify.
* Keep Windows and installed applications updated.
* Use Group Policy to enforce consistent UAC settings in managed environments.
* Avoid using the built-in Administrator account for everyday work.
* Do not disable security controls simply to avoid elevation prompts.

# 🗁 Troubleshooting UAC

**UAC Prompt Does Not Appear**

Possible causes:

* UAC is disabled.
* Group Policy controls the notification behavior.
* The application does not require elevation.
* The application is configured to run with different compatibility settings.

Inspect the UAC Registry configuration:

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
```

**Access Is Denied**

Possible causes:

* The current process is not elevated.
* The account is not a member of the Administrators group.
* NTFS permissions prevent the requested operation.
* Group Policy restricts the operation.

Check the current security context:

```powershell
whoami /groups
```

**Application Always Requests Administrator Privileges**

Check the executable's compatibility settings:

1. Right-click the executable.
2. Select **Properties**.
3. Open the **Compatibility** tab.
4. Review **Run this program as an administrator**.

Also inspect application manifests and shortcuts that may request elevation.

**UAC Settings Are Managed by an Organization**

If notification settings are unavailable or revert after modification, inspect the applicable Group Policy or domain policy configuration.

# 🗁 Summary

User Account Control provides an additional security boundary between ordinary application execution and administrative operations.

Understanding UAC is important for Windows administration, application troubleshooting, privilege management, and endpoint security.
