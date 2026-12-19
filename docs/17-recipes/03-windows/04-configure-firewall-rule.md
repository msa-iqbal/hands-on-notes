# Configure Windows Firewall Rules

Windows Defender Firewall is a host-based firewall that controls inbound and outbound network traffic according to configured security rules.

Firewall rules determine which applications, services, ports, protocols, IP addresses, and network profiles are allowed to communicate with a Windows computer.

This guide explains how to inspect, create, modify, enable, disable, and remove Windows Firewall rules using Windows Defender Firewall with Advanced Security and PowerShell.

# 🗁 Objectives

By completing this guide, you will be able to:

* Understand Windows Defender Firewall and its rule architecture.
* Inspect existing firewall profiles and rules.
* Create inbound and outbound firewall rules.
* Allow or block applications and network ports.
* Restrict connections by IP address and network profile.
* Configure firewall rules using PowerShell.
* Test firewall connectivity.
* Troubleshoot common firewall problems.

# 🗁 Requirements

* Windows 10, Windows 11, or Windows Server.
* An account with administrative privileges.
* Windows Defender Firewall enabled.
* PowerShell for command-line configuration.
* Basic knowledge of TCP/IP, ports, protocols, and IP addressing.

# 🗁 Understand Windows Defender Firewall

Windows Defender Firewall filters network traffic entering and leaving a computer.

It uses firewall rules to determine whether network connections should be allowed or blocked.

```mermaid
flowchart TD
    A["Network Traffic"] --> B["Windows Defender Firewall"]
    B --> C{"Matching Firewall Rule?"}
    C -->|Yes| D{"Rule Action"}
    C -->|No| E["Apply Default Profile Policy"]
    D -->|Allow| F["Permit Traffic"]
    D -->|Block| G["Block Traffic"]
    E --> H["Default Inbound/Outbound Action"]
```

Windows Firewall supports two primary rule directions:

| Direction | Purpose | Example |
|---|---|---|
| Inbound | Controls traffic entering the computer | Allow incoming HTTP connections |
| Outbound | Controls traffic leaving the computer | Block an application from accessing a remote server |

Firewall rules can match several properties:

* Application executable path.
* Service name.
* Protocol.
* Local port.
* Remote port.
* Local IP address.
* Remote IP address.
* Network profile.
* Interface type.
* Connection security requirements.

# 🗁 Understand Firewall Profiles

Windows Firewall provides three primary network profiles.

| Profile | Description | Typical Environment |
|---|---|---|
| Domain | Network connected to an authenticated domain environment | Corporate domain network |
| Private | Trusted network | Home or trusted office LAN |
| Public | Untrusted network | Public Wi-Fi or shared networks |

Each profile can have different firewall policies.

For example:

* Allow file sharing on Private networks.
* Restrict file sharing on Public networks.
* Allow administrative services only on Domain networks.

**Best practice:** Avoid enabling services on the Public profile unless there is a specific requirement.

# 🗁 Step 1: Open Windows Defender Firewall

Windows provides a graphical firewall management interface.

To open the basic firewall settings:

1. Open Start.
2. Search for **Windows Security**.
3. Select **Firewall and network protection**.

To open advanced firewall management:

1. Press `Win + R`.
2. Enter `wf.msc`.
3. Press Enter.

The advanced management console provides:

* Inbound Rules.
* Outbound Rules.
* Connection Security Rules.
* Monitoring.
* Firewall profile configuration.

You can also open the console using PowerShell:

```powershell
wf.msc
```

# 🗁 Step 2: Inspect Firewall Profiles

Open PowerShell as Administrator.

Display the current firewall profile configuration:

```powershell
Get-NetFirewallProfile
```

Display selected properties:

```powershell
Get-NetFirewallProfile |
    Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

Example output:

```text
Name    Enabled DefaultInboundAction DefaultOutboundAction
----    ------- -------------------- ---------------------
Domain     True        NotConfigured       NotConfigured
Private    True        NotConfigured       NotConfigured
Public     True        NotConfigured       NotConfigured
```

The effective default behavior depends on the active firewall policy and configured settings.

Inspect a specific profile:

```powershell
Get-NetFirewallProfile -Profile Private
```

# 🗁 Step 3: Enable Windows Firewall

Enable all firewall profiles:

```powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True
```

Enable only the Private profile:

```powershell
Set-NetFirewallProfile -Profile Private -Enabled True
```

Verify the configuration:

```powershell
Get-NetFirewallProfile |
    Select-Object Name, Enabled
```

To disable a profile:

```powershell
Set-NetFirewallProfile -Profile Private -Enabled False
```

Disabling a firewall profile removes its protection for traffic governed by that profile. Keep firewall protection enabled unless a controlled troubleshooting or administrative requirement justifies a temporary change.

# 🗁 Step 4: Configure Default Firewall Actions

Windows Firewall applies default inbound and outbound actions when no matching rule determines the connection behavior.

A common configuration is:

* Block unsolicited inbound connections.
* Allow outbound connections unless explicitly restricted.

Configure these defaults:

```powershell
Set-NetFirewallProfile `
    -Profile Domain,Private,Public `
    -DefaultInboundAction Block `
    -DefaultOutboundAction Allow
```

Inspect the resulting configuration:

```powershell
Get-NetFirewallProfile |
    Select-Object Name, DefaultInboundAction, DefaultOutboundAction
```

**Important:** Group Policy and other centrally managed firewall policies can control effective settings. Local configuration may not override organizational policy.

# 🗁 Step 5: Inspect Existing Firewall Rules

List all firewall rules:

```powershell
Get-NetFirewallRule
```

Display selected properties:

```powershell
Get-NetFirewallRule |
    Select-Object DisplayName, Enabled, Direction, Action, Profile
```

Find enabled inbound rules:

```powershell
Get-NetFirewallRule -Direction Inbound |
    Where-Object { $_.Enabled -eq "True" }
```

Find enabled outbound rules:

```powershell
Get-NetFirewallRule -Direction Outbound |
    Where-Object { $_.Enabled -eq "True" }
```

Search for a rule by display name:

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*"
```

Inspect a specific rule:

```powershell
Get-NetFirewallRule -DisplayName "Remote Desktop - User Mode (TCP-In)" |
    Format-List *
```

A firewall rule's port, address, application, and service conditions are stored in associated filter objects.

Inspect port filters:

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*" |
    Get-NetFirewallPortFilter
```

Inspect address filters:

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*" |
    Get-NetFirewallAddressFilter
```

Inspect application filters:

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*" |
    Get-NetFirewallApplicationFilter
```

# 🗁 Step 6: Create an Inbound Rule to Allow a TCP Port

An inbound rule allows incoming network traffic that matches its conditions.

For example, create a rule allowing TCP port `8080`.

```powershell
New-NetFirewallRule `
    -DisplayName "Allow Application TCP 8080" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 8080 `
    -Action Allow `
    -Profile Private
```

This rule allows matching inbound TCP traffic on local port `8080` when the Private profile applies.

Verify the rule:

```powershell
Get-NetFirewallRule -DisplayName "Allow Application TCP 8080"
```

Inspect its port configuration:

```powershell
Get-NetFirewallRule -DisplayName "Allow Application TCP 8080" |
    Get-NetFirewallPortFilter
```

# 🗁 Step 7: Create an Inbound Rule to Allow a UDP Port

Some applications use UDP instead of TCP.

For example, allow inbound UDP port `5000`:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow Application UDP 5000" `
    -Direction Inbound `
    -Protocol UDP `
    -LocalPort 5000 `
    -Action Allow `
    -Profile Private
```

Verify the rule:

```powershell
Get-NetFirewallRule -DisplayName "Allow Application UDP 5000"
```

TCP and UDP are separate protocols. Creating a TCP rule does not automatically allow UDP traffic on the same port.

# 🗁 Step 8: Create an Outbound Firewall Rule

Outbound rules control network connections initiated by applications or services on the local computer.

For example, block outbound TCP traffic to a specific remote port:

```powershell
New-NetFirewallRule `
    -DisplayName "Block Outbound TCP 9000" `
    -Direction Outbound `
    -Protocol TCP `
    -RemotePort 9000 `
    -Action Block `
    -Profile Domain,Private,Public
```

Inspect the rule:

```powershell
Get-NetFirewallRule -DisplayName "Block Outbound TCP 9000"
```

Outbound rules are useful when restricting application communication, preventing access to specific services, or enforcing organizational network policies.

# 🗁 Step 9: Allow a Specific Application

You can create firewall rules based on an executable path.

For example, allow an application located at:

```text
C:\Apps\MyApp\MyApp.exe
```

Create an inbound rule:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow MyApp Inbound" `
    -Direction Inbound `
    -Program "C:\Apps\MyApp\MyApp.exe" `
    -Action Allow `
    -Profile Private
```

Create an outbound rule:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow MyApp Outbound" `
    -Direction Outbound `
    -Program "C:\Apps\MyApp\MyApp.exe" `
    -Action Allow `
    -Profile Private
```

Verify the application filter:

```powershell
Get-NetFirewallRule -DisplayName "Allow MyApp Inbound" |
    Get-NetFirewallApplicationFilter
```

Application rules are useful when the application uses dynamic ports or communicates with multiple remote services.

# 🗁 Step 10: Restrict Access to a Specific IP Address

Firewall rules can restrict traffic to trusted IP addresses.

For example, allow TCP port `8080` only from `192.168.1.50`.

```powershell
New-NetFirewallRule `
    -DisplayName "Allow TCP 8080 from Trusted Host" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 8080 `
    -RemoteAddress "192.168.1.50" `
    -Action Allow `
    -Profile Private
```

Allow traffic from an entire subnet:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow TCP 8080 from LAN" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 8080 `
    -RemoteAddress "192.168.1.0/24" `
    -Action Allow `
    -Profile Private
```

Multiple remote addresses can be specified:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow TCP 8080 from Trusted Hosts" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 8080 `
    -RemoteAddress "192.168.1.50","192.168.1.60" `
    -Action Allow `
    -Profile Private
```

You can also restrict access to a specific IP address range:

```powershell
New-NetFirewallRule `
    -DisplayName "Allow TCP 8080 from Address Range" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 8080 `
    -RemoteAddress "192.168.1.100-192.168.1.150" `
    -Action Allow `
    -Profile Private
```

Use carefully defined source ranges to avoid granting unnecessary network access.

# 🗁 Step 11: Create a Firewall Rule Using the GUI

The graphical interface is useful when configuring rules manually.

1. Open `wf.msc`.
2. Select **Inbound Rules**.
3. Click **New Rule**.
4. Select the rule type.
5. Configure the required properties.
6. Select **Allow the connection** or **Block the connection**.
7. Choose the applicable network profiles.
8. Enter a descriptive rule name.
9. Finish the wizard.

Available rule types include:

| Rule Type | Purpose |
|---|---|
| Program | Controls traffic for an executable |
| Port | Controls traffic by protocol and port |
| Predefined | Uses predefined Windows service or feature rules |
| Custom | Combines multiple advanced conditions |

To create an outbound rule, select **Outbound Rules** instead of **Inbound Rules**.

# 🗁 Step 12: Enable and Disable Firewall Rules

A firewall rule can be enabled or disabled without deleting it.

Enable a rule:

```powershell
Enable-NetFirewallRule -DisplayName "Allow Application TCP 8080"
```

Disable a rule:

```powershell
Disable-NetFirewallRule -DisplayName "Allow Application TCP 8080"
```

Verify its status:

```powershell
Get-NetFirewallRule -DisplayName "Allow Application TCP 8080" |
    Select-Object DisplayName, Enabled
```

Enable all rules matching a display-name pattern:

```powershell
Enable-NetFirewallRule -DisplayName "*Application*"
```

Disable matching rules:

```powershell
Disable-NetFirewallRule -DisplayName "*Application*"
```

Use specific names or carefully reviewed filters when managing multiple rules.

# 🗁 Step 13: Modify an Existing Firewall Rule

Use `Set-NetFirewallRule` to update properties of an existing rule.

Change the rule action:

```powershell
Set-NetFirewallRule `
    -DisplayName "Allow Application TCP 8080" `
    -Action Block
```

Change the rule profile:

```powershell
Set-NetFirewallRule `
    -DisplayName "Allow Application TCP 8080" `
    -Profile Domain,Private
```

Change the rule description:

```powershell
Set-NetFirewallRule `
    -DisplayName "Allow Application TCP 8080" `
    -Description "Allows application traffic on TCP port 8080."
```

Inspect the updated rule:

```powershell
Get-NetFirewallRule -DisplayName "Allow Application TCP 8080" |
    Format-List DisplayName, Enabled, Direction, Action, Profile, Description
```

To modify associated port or address conditions, use the relevant firewall filter cmdlets or recreate the rule with the required configuration.

# 🗁 Step 14: Remove a Firewall Rule

Delete a rule when it is no longer required.

```powershell
Remove-NetFirewallRule -DisplayName "Allow Application TCP 8080"
```

Remove multiple matching rules:

```powershell
Get-NetFirewallRule -DisplayName "*Temporary Application*" |
    Remove-NetFirewallRule
```

Verify removal:

```powershell
Get-NetFirewallRule -DisplayName "Allow Application TCP 8080" `
    -ErrorAction SilentlyContinue
```

Before deleting rules, verify that they are not required by applications, services, or organizational policies.

# 🗁 Step 15: Configure Common Application Firewall Rules

The following examples demonstrate practical firewall configurations.

**Allow HTTP traffic**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow HTTP Inbound" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 80 `
    -Action Allow `
    -Profile Domain,Private
```

**Allow HTTPS traffic**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow HTTPS Inbound" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 443 `
    -Action Allow `
    -Profile Domain,Private
```

**Allow SSH traffic**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow SSH Inbound" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 22 `
    -Action Allow `
    -Profile Private
```

**Allow Remote Desktop**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow RDP from LAN" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 3389 `
    -RemoteAddress "192.168.1.0/24" `
    -Action Allow `
    -Profile Private
```

**Allow a development server**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow Node Development Server" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 3000 `
    -Action Allow `
    -Profile Private
```

These examples create firewall rules. They do not install or start the corresponding application or service. The application must also be listening on the configured port.

# 🗁 Step 16: Test Firewall Connectivity

Use PowerShell's `Test-NetConnection` cmdlet to test TCP connectivity.

From a client computer:

```powershell
Test-NetConnection 192.168.1.100 -Port 8080
```

Example output:

```text
ComputerName     : 192.168.1.100
RemoteAddress    : 192.168.1.100
RemotePort       : 8080
InterfaceAlias   : Ethernet
TcpTestSucceeded : True
```

Interpret the result:

| Result | Meaning |
|---|---|
| `True` | TCP connection succeeded |
| `False` | TCP connection could not be established |

A failed test does not prove that Windows Firewall is the cause. The application may not be listening, the route may be unavailable, or another firewall may be blocking the traffic.

Check whether the local computer is listening on the expected port:

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
```

Alternatively:

```powershell
netstat -ano | findstr :8080
```

Identify the process listening on the port:

```powershell
$Connection = Get-NetTCPConnection -LocalPort 8080 -State Listen

Get-Process -Id $Connection.OwningProcess
```

# 🗁 Step 17: Enable Firewall Logging

Firewall logging helps investigate allowed and blocked network traffic.

Inspect the current logging configuration:

```powershell
Get-NetFirewallProfile |
    Select-Object Name, LogAllowed, LogBlocked, LogFileName, LogMaxSizeKilobytes
```

Enable blocked-connection logging:

```powershell
Set-NetFirewallProfile `
    -Profile Domain,Private,Public `
    -LogBlocked True
```

Enable successful-connection logging:

```powershell
Set-NetFirewallProfile `
    -Profile Domain,Private,Public `
    -LogAllowed True
```

Configure the log file location:

```powershell
Set-NetFirewallProfile `
    -Profile Domain,Private,Public `
    -LogFileName "%systemroot%\system32\LogFiles\Firewall\pfirewall.log"
```

Set the maximum log size:

```powershell
Set-NetFirewallProfile `
    -Profile Domain,Private,Public `
    -LogMaxSizeKilobytes 16384
```

Read the log file:

```powershell
Get-Content "$env:windir\System32\LogFiles\Firewall\pfirewall.log" -Tail 50
```

Firewall logging can help identify blocked connections and unexpected network activity.

# 🗁 Step 18: Configure Firewall Rules Through a PowerShell Script

A reusable script can simplify firewall rule creation.

Save the following as:

```text
create-firewall-rule.ps1
```

Script:

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string]$RuleName,

    [Parameter(Mandatory = $true)]
    [ValidateSet("Inbound", "Outbound")]
    [string]$Direction,

    [Parameter(Mandatory = $true)]
    [ValidateSet("TCP", "UDP")]
    [string]$Protocol,

    [Parameter(Mandatory = $true)]
    [ValidateRange(1, 65535)]
    [int]$Port,

    [ValidateSet("Allow", "Block")]
    [string]$Action = "Allow",

    [ValidateSet("Domain", "Private", "Public")]
    [string[]]$Profile = @("Private"),

    [string[]]$RemoteAddress = @("Any")
)

$ErrorActionPreference = "Stop"

try {
    $ExistingRule = Get-NetFirewallRule `
        -DisplayName $RuleName `
        -ErrorAction SilentlyContinue

    if ($ExistingRule) {
        throw "A firewall rule with this display name already exists."
    }

    New-NetFirewallRule `
        -DisplayName $RuleName `
        -Direction $Direction `
        -Protocol $Protocol `
        -LocalPort $Port `
        -RemoteAddress $RemoteAddress `
        -Action $Action `
        -Profile $Profile

    Write-Host "Firewall rule created successfully: $RuleName"
}
catch {
    Write-Error "Firewall rule creation failed: $($_.Exception.Message)"
    exit 1
}
```

Run the script to allow inbound TCP port `8080`:

```powershell
.\create-firewall-rule.ps1 `
    -RuleName "Allow Application TCP 8080" `
    -Direction Inbound `
    -Protocol TCP `
    -Port 8080 `
    -Action Allow `
    -Profile Private
```

Restrict the rule to a trusted source:

```powershell
.\create-firewall-rule.ps1 `
    -RuleName "Allow Application TCP 8080 from LAN" `
    -Direction Inbound `
    -Protocol TCP `
    -Port 8080 `
    -Action Allow `
    -Profile Private `
    -RemoteAddress "192.168.1.0/24"
```

Run PowerShell as Administrator when creating or modifying firewall rules.

# 🗁 Troubleshoot Common Firewall Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Application is unreachable | Missing inbound rule | Create an appropriate inbound rule |
| Firewall rule exists but connection fails | Application is not listening | Check the application and listening port |
| Connection works on Private but not Public | Rule profile excludes Public | Review the active profile and rule scope |
| Port test fails | Firewall or network device blocks traffic | Inspect host and network firewall policies |
| Rule cannot be created | Insufficient permissions | Run PowerShell as Administrator |
| Rule is disabled | Firewall rule is disabled | Enable the rule if authorized |
| Rule does not behave as expected | Another matching rule or policy affects traffic | Inspect applicable rules and effective policy |
| Configuration changes do not persist | Group Policy manages firewall settings | Review domain firewall policy |
| Application traffic is blocked | Incorrect protocol or port | Verify the application's actual network requirements |

Inspect the active network profile:

```powershell
Get-NetConnectionProfile
```

Inspect firewall profile status:

```powershell
Get-NetFirewallProfile |
    Select-Object Name, Enabled
```

Inspect matching rules:

```powershell
Get-NetFirewallRule |
    Where-Object {
        $_.Enabled -eq "True" -and
        $_.Direction -eq "Inbound"
    } |
    Select-Object DisplayName, Action, Profile
```

Review firewall event logs where available:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall" -MaxEvents 20
```

The availability of specific event records depends on the configured audit and logging policies.

# 🗁 Security Best Practices

**1. Follow the principle of least privilege**

Allow only the ports, applications, protocols, and source addresses required by the business application.

**2. Prefer restricted source addresses**

For administrative services, allow access only from trusted management systems or approved network ranges.

**3. Use the correct network profile**

Avoid exposing internal services through the Public profile.

**4. Keep default inbound traffic blocked**

Allow inbound connections through explicit, documented rules.

**5. Avoid unnecessary outbound restrictions**

Outbound blocking can disrupt Windows components and applications. Apply restrictions with a clear operational requirement.

**6. Use descriptive rule names**

Names such as `Allow-RDP-From-Management-LAN` are more useful than generic names such as `Rule1`.

**7. Review rules periodically**

Remove obsolete rules and investigate unexpected configuration changes.

**8. Enable appropriate logging**

Use firewall logging to support troubleshooting and security investigations.

**9. Consider centralized policy management**

Use Group Policy or an appropriate endpoint management solution to enforce consistent firewall configurations across organizational computers.

**10. Document firewall changes**

Record the purpose, direction, protocol, ports, source addresses, profiles, owner, and approval for each important rule.

# 🗁 Final Verification Checklist

* [ ] Confirm Windows Defender Firewall is enabled.
* [ ] Inspect Domain, Private, and Public profiles.
* [ ] Verify default inbound and outbound actions.
* [ ] Inspect existing firewall rules.
* [ ] Create the required inbound or outbound rule.
* [ ] Select the correct protocol and port.
* [ ] Restrict access to trusted addresses where appropriate.
* [ ] Apply the correct network profile.
* [ ] Enable the rule and verify its configuration.
* [ ] Confirm the application is listening on the expected port.
* [ ] Test connectivity from a client computer.
* [ ] Review firewall logs when troubleshooting.
* [ ] Document the final firewall configuration.

# 🗁 Conclusion

Windows Defender Firewall provides host-level network traffic control for Windows computers and servers.

Using the graphical management console or PowerShell, administrators can configure precise rules for applications, ports, protocols, network profiles, and remote addresses.

A secure firewall configuration should follow least privilege, maintain restrictive inbound defaults, use appropriate network profiles, and be reviewed regularly.
