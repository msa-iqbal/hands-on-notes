# Set Up a Windows Network Share

Windows network sharing allows users and computers on a network to access shared folders and files remotely.

Windows uses the Server Message Block (SMB) protocol to provide file and printer sharing services across a local network.

This guide explains how to create, configure, secure, access, and troubleshoot Windows network shares using File Explorer, Computer Management, and PowerShell.

# 🗁 Objectives

By completing this guide, you will be able to:

* Understand Windows file sharing and SMB.
* Configure network discovery and file sharing.
* Create a shared folder.
* Configure share permissions and NTFS permissions.
* Access shared folders from another computer.
* Create and manage shares using PowerShell.
* Restrict access to specific users and groups.
* Troubleshoot common network-sharing problems.

# 🗁 Requirements

* Windows 10, Windows 11, or Windows Server.
* Two or more computers connected to a network.
* An account with administrative privileges on the computer hosting the share.
* A local or domain user account for accessing the shared folder.
* Windows Defender Firewall configured to permit required file-sharing traffic.

# 🗁 Understand Windows Network Sharing

Windows network sharing allows a computer to expose a folder to other computers over a network.

The computer hosting the shared folder acts as the SMB server. Other computers connect to it as SMB clients.

```mermaid
flowchart TD
    A["Client Computer"] -->|"SMB Request"| B["Network"]
    B --> C["Windows File Server"]
    C --> D["SMB Share"]
    D --> E["Share Permissions"]
    E --> F["NTFS Permissions"]
    F --> G{"Access Allowed?"}
    G -->|Yes| H["Access Files and Folders"]
    G -->|No| I["Access Denied"]
```

Windows evaluates both share permissions and NTFS permissions when accessing a folder through a network share.

The effective access is the most restrictive combination of the two permission layers.

# 🗁 Understand SMB

Server Message Block (SMB) is a network protocol used for file sharing, printer sharing, and other network communication.

Common SMB characteristics:

| Property | Description |
|---|---|
| Protocol | Server Message Block |
| Default TCP port | 445 |
| Common usage | File and printer sharing |
| Network path | UNC path |
| Example | `\\SERVER01\SharedFiles` |
| Windows service | Server service (`LanmanServer`) |

Modern Windows environments should use SMB 2 or SMB 3.

Avoid enabling SMB 1 because it is an obsolete protocol with significant security weaknesses.

# 🗁 Understand Share Permissions and NTFS Permissions

Windows network shares use two separate permission systems.

**Share permissions**

Share permissions control access through the network share.

Common permission levels:

| Permission | Description |
|---|---|
| Read | View files and folders |
| Change | Read, create, modify, and delete files |
| Full Control | Includes Change permissions and permission management |

**NTFS permissions**

NTFS permissions control access to files and folders on the underlying filesystem.

Common NTFS permissions:

| Permission | Description |
|---|---|
| Read | View files and folder contents |
| Write | Create files and folders |
| Modify | Read, write, and delete |
| Read & Execute | Read files and execute permitted programs |
| Full Control | Includes permission management and ownership-related capabilities |

For example:

| Share Permission | NTFS Permission | Effective Access |
|---|---|---|
| Read | Read | Read |
| Full Control | Modify | Modify |
| Change | Read | Read |
| Read | Full Control | Read |
| Full Control | Full Control | Full Control |

**Important:** Full Control at the share level does not override restrictive NTFS permissions.

For predictable access management, configure both permission layers intentionally.

# 🗁 Step 1: Configure Network Discovery

Network discovery allows Windows computers to discover other devices on the local network.

On the computer hosting the shared folder:

1. Open Control Panel.
2. Select **Network and Sharing Center**.
3. Click **Change advanced sharing settings**.
4. Expand the applicable network profile.
5. Enable **Network discovery**.
6. Enable **File and printer sharing**.
7. Save the changes.

Use the Private profile for trusted local networks.

Avoid enabling network discovery on Public networks unless there is a specific requirement.

# 🗁 Step 2: Verify the Network Profile

Open PowerShell as Administrator.

Check the current network connection profile:

```powershell
Get-NetConnectionProfile
```

Example output:

```text
Name             : Network
InterfaceAlias   : Ethernet
NetworkCategory  : Private
IPv4Connectivity : Internet
IPv6Connectivity : NoTraffic
```

If the network is trusted and should be treated as Private, configure the profile:

```powershell
Set-NetConnectionProfile `
    -InterfaceAlias "Ethernet" `
    -NetworkCategory Private
```

Replace `Ethernet` with the actual network interface name.

Verify the change:

```powershell
Get-NetConnectionProfile
```

Only classify a network as Private when it is trusted.

# 🗁 Step 3: Verify the Server Service

The Windows Server service manages file and printer sharing.

Check its status:

```powershell
Get-Service -Name LanmanServer
```

Start the service if required:

```powershell
Start-Service -Name LanmanServer
```

Configure automatic startup:

```powershell
Set-Service -Name LanmanServer -StartupType Automatic
```

Verify the service:

```powershell
Get-Service -Name LanmanServer
```

The Server service must be running for the computer to host SMB shares.

# 🗁 Step 4: Create a Shared Folder

Create a folder that will be shared over the network.

For example:

```powershell
New-Item `
    -Path "C:\Shares\SharedFiles" `
    -ItemType Directory `
    -Force
```

Verify the folder:

```powershell
Get-Item "C:\Shares\SharedFiles"
```

The directory structure is:

```text
C:\
└── Shares\
    └── SharedFiles\
```

You can also create the folder manually:

1. Open File Explorer.
2. Navigate to the `C:\` drive.
3. Create a folder named `Shares`.
4. Open it.
5. Create another folder named `SharedFiles`.

# 🗁 Step 5: Configure NTFS Permissions

Before sharing the folder, configure its filesystem permissions.

Open PowerShell as Administrator.

Create a dedicated local group for users who need access:

```powershell
New-LocalGroup -Name "ShareUsers" `
    -Description "Users allowed to access the shared folder"
```

Create a local user:

```powershell
$Password = Read-Host "Enter password" -AsSecureString

New-LocalUser `
    -Name "shareuser" `
    -Password $Password `
    -FullName "Shared Folder User"
```

Add the user to the group:

```powershell
Add-LocalGroupMember `
    -Group "ShareUsers" `
    -Member "shareuser"
```

Grant the group Modify access to the shared folder:

```powershell
icacls "C:\Shares\SharedFiles" `
    /grant "ShareUsers:(OI)(CI)M"
```

Permission inheritance flags:

| Flag | Meaning |
|---|---|
| OI | Object Inherit: files inherit the permission |
| CI | Container Inherit: subfolders inherit the permission |
| M | Modify permission |

Inspect the configured permissions:

```powershell
icacls "C:\Shares\SharedFiles"
```

The group should have the required access without granting unnecessary permissions to unrelated users.

**Note:** Creating a local user on the file server does not automatically create that account on client computers. Users must authenticate with credentials recognized by the server.

# 🗁 Step 6: Create a Network Share Using PowerShell

Use `New-SmbShare` to publish the folder over the network.

Create the share:

```powershell
New-SmbShare `
    -Name "SharedFiles" `
    -Path "C:\Shares\SharedFiles" `
    -ChangeAccess "ShareUsers"
```

This creates a share named `SharedFiles` and grants the `ShareUsers` group Change access at the share level.

The network path becomes:

```text
\\SERVER01\SharedFiles
```

Replace `SERVER01` with the actual computer name.

Verify the share:

```powershell
Get-SmbShare -Name "SharedFiles"
```

Inspect share permissions:

```powershell
Get-SmbShareAccess -Name "SharedFiles"
```

# 🗁 Step 7: Create a Network Share Using File Explorer

You can also create a share through the graphical interface.

1. Open File Explorer.
2. Navigate to `C:\Shares`.
3. Right-click the `SharedFiles` folder.
4. Select **Properties**.
5. Open the **Sharing** tab.
6. Click **Advanced Sharing**.
7. Enable **Share this folder**.
8. Enter `SharedFiles` as the share name.
9. Click **Permissions**.
10. Add the required user or group.
11. Configure the appropriate permissions.
12. Click **Apply** and **OK**.

The folder is now available through the configured network share.

# 🗁 Step 8: Configure Share Permissions

To manage share permissions through PowerShell, use `Grant-SmbShareAccess`.

Grant Change permission:

```powershell
Grant-SmbShareAccess `
    -Name "SharedFiles" `
    -AccountName "ShareUsers" `
    -AccessRight Change `
    -Force
```

Grant Read permission:

```powershell
Grant-SmbShareAccess `
    -Name "SharedFiles" `
    -AccountName "ShareUsers" `
    -AccessRight Read `
    -Force
```

Grant Full Control:

```powershell
Grant-SmbShareAccess `
    -Name "SharedFiles" `
    -AccountName "ShareUsers" `
    -AccessRight Full `
    -Force
```

Inspect permissions:

```powershell
Get-SmbShareAccess -Name "SharedFiles"
```

Remove a permission entry:

```powershell
Revoke-SmbShareAccess `
    -Name "SharedFiles" `
    -AccountName "ShareUsers" `
    -Force
```

Granting or removing share permissions does not change the underlying NTFS permissions.

# 🗁 Step 9: Access the Shared Folder from Another Computer

On a client computer:

1. Open File Explorer.
2. Click the address bar.
3. Enter the network path:

```text
\\SERVER01\SharedFiles
```

1. Press Enter.
2. Enter the server's authorized username and password if prompted.

You can also open the share using the Run dialog:

1. Press `Win + R`.
2. Enter:

```text
\\SERVER01\SharedFiles
```

1. Press Enter.

To connect using an IP address:

```text
\\192.168.1.100\SharedFiles
```

Replace the example hostname or IP address with the actual file server address.

# 🗁 Step 10: Connect to a Share Using Windows Credentials

When the client and server use different local accounts, provide credentials recognized by the server.

Open Command Prompt:

```cmd
net use \\SERVER01\SharedFiles /user:SERVER01\shareuser *
```

The asterisk prompts for the password rather than placing it directly in the command.

To establish a connection with a drive letter:

```cmd
net use Z: \\SERVER01\SharedFiles /user:SERVER01\shareuser *
```

To view existing network connections:

```cmd
net use
```

To disconnect the mapped connection:

```cmd
net use Z: /delete
```

Windows generally does not allow multiple simultaneous connections to the same server using different credentials within the same logon session. Disconnect existing connections if credential conflicts occur.

# 🗁 Step 11: Create a Share with Read-Only Access

Some shared folders should allow users to view files without modifying them.

Create a dedicated read-only group:

```powershell
New-LocalGroup -Name "ShareReaders"
```

Grant NTFS Read and Execute access:

```powershell
icacls "C:\Shares\SharedFiles" `
    /grant "ShareReaders:(OI)(CI)RX"
```

Create a separate read-only share:

```powershell
New-SmbShare `
    -Name "SharedReadOnly" `
    -Path "C:\Shares\SharedFiles" `
    -ReadAccess "ShareReaders"
```

The share can be accessed using:

```text
\\SERVER01\SharedReadOnly
```

The effective access remains limited by both share permissions and NTFS permissions.

# 🗁 Step 12: Inspect Existing Network Shares

List all SMB shares:

```powershell
Get-SmbShare
```

Display selected properties:

```powershell
Get-SmbShare |
    Select-Object Name, Path, Description, Special
```

Inspect a specific share:

```powershell
Get-SmbShare -Name "SharedFiles" |
    Format-List *
```

Display share access:

```powershell
Get-SmbShareAccess -Name "SharedFiles"
```

Inspect active SMB sessions:

```powershell
Get-SmbSession
```

Inspect open files:

```powershell
Get-SmbOpenFile
```

These commands help administrators understand which clients are connected and which files are currently being accessed.

# 🗁 Step 13: Configure SMB Firewall Access

Windows Defender Firewall must allow SMB traffic for remote clients to connect.

Inspect the predefined file-sharing firewall rules:

```powershell
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing"
```

Enable the relevant predefined rules for the Private profile:

```powershell
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing" |
    Where-Object { $_.Direction -eq "Inbound" } |
    Enable-NetFirewallRule
```

Review the rules after enabling them:

```powershell
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing" |
    Select-Object DisplayName, Enabled, Profile
```

For a controlled environment, you can create a specific inbound TCP 445 rule restricted to your LAN:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow SMB from LAN" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 445 `
    -RemoteAddress "192.168.1.0/24" `
    -Action Allow `
    -Profile Private
```

Replace the example subnet with the actual trusted network range.

Do not expose SMB directly to the public internet. Restrict SMB access to trusted internal networks or an appropriately secured private connection.

# 🗁 Step 14: Test SMB Connectivity

From a client computer, test whether the server is reachable on TCP port 445:

```powershell
Test-NetConnection SERVER01 -Port 445
```

Using an IP address:

```powershell
Test-NetConnection 192.168.1.100 -Port 445
```

Example output:

```text
ComputerName     : SERVER01
RemoteAddress    : 192.168.1.100
RemotePort       : 445
TcpTestSucceeded : True
```

A successful TCP test confirms that a connection to the SMB port can be established. It does not prove that the share permissions or user credentials are valid.

Test the actual share:

```powershell
Get-ChildItem "\\SERVER01\SharedFiles"
```

If access is denied, inspect the share and NTFS permissions.

# 🗁 Step 15: Manage Shares Using PowerShell

Update a share description:

```powershell
Set-SmbShare `
    -Name "SharedFiles" `
    -Description "Department shared documents"
```

Inspect the updated share:

```powershell
Get-SmbShare -Name "SharedFiles"
```

Remove a share:

```powershell
Remove-SmbShare -Name "SharedFiles" -Force
```

Removing a share removes network access through that share but does not delete the underlying folder or its files.

Verify removal:

```powershell
Get-SmbShare -Name "SharedFiles" -ErrorAction SilentlyContinue
```

# 🗁 Step 16: Create a Reusable Network Share Script

A reusable PowerShell script can automate the creation of a network share.

Save the following as:

```text
create-network-share.ps1
```

Script:

```powershell
param(
    [string]$ShareName = "SharedFiles",

    [string]$FolderPath = "C:\Shares\SharedFiles",

    [string]$AccessGroup = "ShareUsers"
)

$ErrorActionPreference = "Stop"

try {
    if (-not (Test-Path -LiteralPath $FolderPath)) {
        New-Item `
            -Path $FolderPath `
            -ItemType Directory `
            -Force | Out-Null
    }

    $Group = Get-LocalGroup `
        -Name $AccessGroup `
        -ErrorAction SilentlyContinue

    if (-not $Group) {
        throw "The local access group '$AccessGroup' does not exist."
    }

    $ExistingShare = Get-SmbShare `
        -Name $ShareName `
        -ErrorAction SilentlyContinue

    if ($ExistingShare) {
        throw "The share '$ShareName' already exists."
    }

    icacls $FolderPath `
        /grant "${AccessGroup}:(OI)(CI)M"

    if ($LASTEXITCODE -ne 0) {
        throw "Failed to configure NTFS permissions."
    }

    New-SmbShare `
        -Name $ShareName `
        -Path $FolderPath `
        -ChangeAccess $AccessGroup `
        -Description "Managed network share"

    Write-Host "Network share created successfully."
    Write-Host "Share path: \\$env:COMPUTERNAME\$ShareName"
}
catch {
    Write-Error "Network share setup failed: $($_.Exception.Message)"
    exit 1
}
```

Run the script from an elevated PowerShell session:

```powershell
.\create-network-share.ps1
```

For a custom share:

```powershell
.\create-network-share.ps1 `
    -ShareName "DepartmentFiles" `
    -FolderPath "C:\Shares\DepartmentFiles" `
    -AccessGroup "ShareUsers"
```

The script expects the specified local group to exist. Create the group and add authorized users before running it.

# 🗁 Troubleshoot Common Network Sharing Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Network path not found | Incorrect hostname or share name | Verify the UNC path |
| Access denied | Incorrect share or NTFS permissions | Review both permission layers |
| Credentials are rejected | Invalid or unrecognized account | Use credentials valid on the server |
| Server is unreachable | Network connectivity problem | Check IP configuration and connectivity |
| Port 445 is blocked | Firewall or network filtering | Inspect SMB firewall rules |
| Computer is not discoverable | Network discovery is disabled | Enable discovery on the trusted profile |
| Share cannot be created | Server service is stopped | Check `LanmanServer` |
| Files can be read but not modified | Read-only permissions | Review share and NTFS access |
| Existing connection uses different credentials | Multiple SMB sessions with conflicting credentials | Disconnect existing connections |
| Share works by IP but not hostname | Name resolution problem | Check DNS and computer-name resolution |

Useful diagnostic commands:

Check the server address:

```powershell
ipconfig /all
```

Test network connectivity:

```powershell
Test-Connection SERVER01 -Count 4
```

Test SMB port availability:

```powershell
Test-NetConnection SERVER01 -Port 445
```

Inspect the Server service:

```powershell
Get-Service -Name LanmanServer
```

Inspect SMB shares:

```powershell
Get-SmbShare
```

Inspect share permissions:

```powershell
Get-SmbShareAccess -Name "SharedFiles"
```

Inspect current SMB sessions:

```powershell
Get-SmbSession
```

Inspect SMB client configuration:

```powershell
Get-SmbClientConfiguration
```

# 🗁 Security Best Practices

**1. Use dedicated user groups**

Create groups for shared-folder access instead of assigning permissions individually to many users.

**2. Apply least privilege**

Grant Read or Change permissions according to the actual business requirement.

**3. Configure NTFS and share permissions together**

Do not assume that share permissions alone provide complete access control.

**4. Restrict SMB to trusted networks**

Permit TCP port 445 only on appropriate internal network interfaces and trusted address ranges.

**5. Avoid anonymous access**

Require authenticated users and avoid unrestricted guest access.

**6. Use strong authentication**

Use unique credentials, organizational accounts, and appropriate password policies.

**7. Prefer modern SMB versions**

Use SMB 2 and SMB 3. Avoid SMB 1.

**8. Review share permissions regularly**

Remove obsolete users and groups and investigate unexpected access.

**9. Monitor active sessions**

Use SMB session and open-file information when investigating suspicious or unexpected access.

**10. Back up shared data**

A network share is not a backup solution. Maintain independent backups of important files.

# 🗁 Final Verification Checklist

* [ ] Confirm the server and client computers are connected to the network.
* [ ] Verify the host computer uses the correct network profile.
* [ ] Enable network discovery and file sharing where required.
* [ ] Confirm the Server service is running.
* [ ] Create the shared folder.
* [ ] Create or identify the authorized user group.
* [ ] Configure NTFS permissions.
* [ ] Create the SMB share.
* [ ] Configure share permissions.
* [ ] Verify the firewall permits authorized SMB traffic.
* [ ] Test TCP port 445 from a client.
* [ ] Access the share using its UNC path.
* [ ] Verify user authentication and effective permissions.
* [ ] Confirm unauthorized users cannot access the folder.
* [ ] Document the share path, owners, and access policy.

# 🗁 Conclusion

Windows network sharing provides a practical way to centralize file access across computers on a local network.

By configuring SMB shares, NTFS permissions, share permissions, authentication, and firewall rules correctly, administrators can provide controlled access to shared resources.

For production environments, use dedicated access groups, least-privilege permissions, modern SMB protocols, restricted network exposure, and regular access reviews.
