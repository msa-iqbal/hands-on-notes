# Windows

Windows administration involves configuring users, remote access, services, firewall rules, network shares, environment variables, and scheduled tasks.

This section provides practical, step-by-step recipes for performing common Windows administration tasks using graphical tools, PowerShell, and built-in Windows utilities.

The examples primarily target Windows 10, Windows 11, and Windows Server. Some commands and features may vary depending on the Windows edition and installed components.

# 🗁 Objectives

By completing this section, you will learn how to:

* Create and manage local Windows user accounts.
* Configure Remote Desktop access.
* Create and manage Windows services.
* Configure Windows Defender Firewall rules.
* Create and manage network shares.
* Map network drives.
* Manage system and user environment variables.
* Automate tasks using Task Scheduler.
* Troubleshoot common Windows administration problems.
* Apply security and operational best practices.

# 🗁 Prerequisites

Before starting, ensure that you have:

* A Windows 10, Windows 11, or Windows Server system.
* Administrator access where required.
* Basic knowledge of Windows Settings and Control Panel.
* Familiarity with PowerShell.
* Basic understanding of Windows networking.
* Access to the systems or network resources used in the examples.

Open PowerShell with administrator privileges when a recipe requires elevated permissions.

To open an elevated PowerShell session:

1. Open the Start menu.
2. Search for `PowerShell`.
3. Right-click Windows PowerShell or Terminal.
4. Select **Run as administrator**.

Verify the current identity:

```powershell
whoami
```

Check whether the current PowerShell session has administrative privileges:

```powershell
$currentPrincipal = New-Object Security.Principal.WindowsPrincipal(
    [Security.Principal.WindowsIdentity]::GetCurrent()
)

$currentPrincipal.IsInRole(
    [Security.Principal.WindowsBuiltInRole]::Administrator
)
```

A result of `True` indicates that the current session is elevated.

# 🗁 Windows Administration Tools

Windows provides several built-in tools for managing operating system configuration.

| Tool | Purpose |
|---|---|
| Settings | Configure common Windows settings |
| Control Panel | Manage traditional system configuration |
| Computer Management | Manage users, groups, disks, and services |
| PowerShell | Automate administration and configuration |
| Windows Terminal | Run command-line environments |
| Services | Manage background services |
| Task Scheduler | Schedule automated tasks |
| Event Viewer | Inspect system and application logs |
| Windows Defender Firewall | Manage network access rules |
| Local Security Policy | Configure local security policies |
| Registry Editor | Manage Windows registry settings |

# 🗁 Understand the Windows Administration Workflow

Most administration tasks follow a similar process:

```mermaid
flowchart TD
    A[Identify Administration Requirement] --> B[Check System Configuration]
    B --> C[Choose Appropriate Windows Tool]
    C --> D[Apply Configuration]
    D --> E[Verify Configuration]
    E --> F{Working Correctly?}
    F -->|Yes| G[Document the Change]
    F -->|No| H[Troubleshoot]
    H --> C
```

Always verify configuration changes after applying them. A command completing without an error does not necessarily mean the intended behavior is working correctly.

# 🗁 PowerShell Fundamentals

PowerShell is a command-line shell and scripting language designed for Windows administration and automation.

Check the PowerShell version:

```powershell
$PSVersionTable
```

Display the computer name:

```powershell
$env:COMPUTERNAME
```

Display the current user:

```powershell
$env:USERNAME
```

Display operating system information:

```powershell
Get-ComputerInfo
```

List available commands:

```powershell
Get-Command
```

Find commands related to services:

```powershell
Get-Command *Service*
```

Get help for a command:

```powershell
Get-Help Get-Service -Full
```

Update available help content:

```powershell
Update-Help
```

# 🗁 Windows Administration Recipes

The following recipes are organized in the exact order of the documentation tree.

| File | Topic | Description |
|---|---|---|
| `01-create-local-user.md` | Local Users | Create and manage local user accounts |
| `02-configure-remote-desktop.md` | Remote Desktop | Enable and configure remote access |
| `03-configure-windows-service.md` | Windows Services | Create and configure Windows services |
| `04-configure-firewall-rule.md` | Firewall | Configure inbound and outbound firewall rules |
| `05-setup-network-share.md` | Network Sharing | Share folders over a local network |
| `06-map-network-drive.md` | Network Drives | Map and manage shared network locations |
| `07-manage-environment-variables.md` | Environment Variables | Configure user and system variables |
| `08-create-scheduled-task.md` | Task Scheduler | Automate recurring Windows tasks |

# 🗁 Recommended Practices

Follow these practices when administering Windows systems:

* Use a standard user account for routine activities.
* Elevate privileges only when necessary.
* Apply the principle of least privilege.
* Use strong authentication and appropriate account policies.
* Restrict Remote Desktop access to authorized users and networks.
* Avoid exposing administrative services directly to untrusted networks.
* Configure firewall rules with the narrowest practical scope.
* Use PowerShell scripts for repeatable administrative tasks.
* Validate commands before executing them on production systems.
* Review Windows Event Viewer logs when troubleshooting.
* Document configuration changes.
* Maintain regular system backups.
* Keep Windows and installed software updated.
* Avoid unnecessary changes to the Windows registry.
* Test administrative procedures in a non-production environment when possible.

# 🗁 Troubleshooting Resources

The following commands are useful for diagnosing common Windows issues.

Check IP configuration:

```powershell
ipconfig /all
```

Test network connectivity:

```powershell
Test-Connection 8.8.8.8 -Count 4
```

Test whether a TCP port is reachable:

```powershell
Test-NetConnection example.com -Port 443
```

Display active network connections:

```powershell
Get-NetTCPConnection
```

List running services:

```powershell
Get-Service | Where-Object Status -eq 'Running'
```

Inspect recent system events:

```powershell
Get-WinEvent -LogName System -MaxEvents 20
```

Display firewall profiles:

```powershell
Get-NetFirewallProfile
```

Display local user accounts:

```powershell
Get-LocalUser
```

# 🗁 Completion Checklist

* [ ] Local user accounts can be created and managed.
* [ ] Remote Desktop can be configured securely.
* [ ] Windows services can be created and managed.
* [ ] Firewall rules can be configured and verified.
* [ ] Network folders can be shared with appropriate permissions.
* [ ] Network drives can be mapped and disconnected.
* [ ] Environment variables can be managed.
* [ ] Scheduled tasks can be created and tested.
* [ ] PowerShell commands can be used for routine administration.
* [ ] Administrative changes can be verified and documented.

# 🗁 Summary

Windows administration combines graphical management tools, PowerShell commands, system services, networking features, and automation capabilities.

The recipes in this section focus on practical administrative operations that are commonly required when managing personal computers, office workstations, and Windows Server environments.

Complete the recipes sequentially to build a reusable collection of Windows administration procedures.

> Build a practical Windows recipe knowledge base that makes common system administration, remote access, service management, networking, configuration, permissions, and automation procedures easy to follow, verify, troubleshoot, and reproduce.
