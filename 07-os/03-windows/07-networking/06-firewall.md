# Windows Firewall

Windows Firewall is a host-based network security feature that controls incoming and outgoing network traffic according to configured firewall rules.

It helps protect a computer from unauthorized network access while allowing legitimate applications and services to communicate.

# 🗁 Windows Defender Firewall

Windows Defender Firewall is integrated into Windows Security and supports:

* Inbound traffic filtering.
* Outbound traffic filtering.
* Application-based rules.
* Port-based rules.
* Protocol-based rules.
* Network profile-based policies.
* Connection security rules.

### 🖆 Firewall Network Profiles

Windows uses three network profiles:

| Profile | Description |
|---|---|
| Domain | Used when connected to an authenticated Active Directory domain network |
| Private | Used for trusted networks, such as a home or office LAN |
| Public | Used for untrusted networks, such as public Wi-Fi |

Each profile can have its own firewall configuration.

# 🗁 Firewall Management

### 🖆 Open Windows Defender Firewall

Open the graphical firewall interface:

```powershell
control firewall.cpl
```

Open the advanced firewall management console:

```powershell
wf.msc
```

Open Windows Security:

```powershell
Start-Process "windowsdefender:"
```

### 🖆 Check Firewall Status

```powershell
Get-NetFirewallProfile
```

Display selected properties:

```powershell
Get-NetFirewallProfile |
  Format-Table Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

### 🖆 Enable Firewall

Enable all profiles:

```powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled True
```

Enable only the private profile:

```powershell
Set-NetFirewallProfile -Profile Private -Enabled True
```

### 🖆 Disable Firewall

Disable all profiles:

```powershell
Set-NetFirewallProfile -Profile Domain,Private,Public -Enabled False
```

# 🗁 Firewall Rules

Firewall rules determine which network connections are allowed or blocked.

Rules can control:

* Application executables.
* Local and remote ports.
* IP addresses.
* Network protocols.
* Network profiles.
* Connection direction.
* Connection security requirements.

### 🖆 Display Firewall Rules

```powershell
Get-NetFirewallRule
```

Display enabled rules:

```powershell
Get-NetFirewallRule -Enabled True
```

Display inbound rules:

```powershell
Get-NetFirewallRule -Direction Inbound
```

Display outbound rules:

```powershell
Get-NetFirewallRule -Direction Outbound
```

### 🖆 Create an Inbound Port Rule

Allow TCP port 8080:

```powershell
New-NetFirewallRule `
  -DisplayName "Allow TCP 8080" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 8080 `
  -Action Allow
```

### 🖆 Create an Outbound Port Rule

Allow outbound TCP connections to port 443:

```powershell
New-NetFirewallRule `
  -DisplayName "Allow HTTPS Outbound" `
  -Direction Outbound `
  -Protocol TCP `
  -RemotePort 443 `
  -Action Allow
```

### 🖆 Block an Inbound Port

Block inbound TCP traffic on port 23:

```powershell
New-NetFirewallRule `
  -DisplayName "Block Telnet" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 23 `
  -Action Block
```

### 🖆 Allow an Application

Allow an application through the firewall:

```powershell
New-NetFirewallRule `
  -DisplayName "Allow My Application" `
  -Direction Inbound `
  -Program "C:\Applications\MyApp\app.exe" `
  -Action Allow
```

### 🖆 Remove a Firewall Rule

```powershell
Remove-NetFirewallRule -DisplayName "Allow TCP 8080"
```

# 🗁 Firewall Rule Configuration

### 🖆 Modify an Existing Rule

Enable a rule:

```powershell
Enable-NetFirewallRule -DisplayName "Allow TCP 8080"
```

Disable a rule:

```powershell
Disable-NetFirewallRule -DisplayName "Allow TCP 8080"
```

Change its action:

```powershell
Set-NetFirewallRule `
  -DisplayName "Allow TCP 8080" `
  -Action Block
```

### 🖆 Filter Rules by Port

Display rules associated with local TCP port 80:

```powershell
Get-NetFirewallPortFilter |
  Where-Object LocalPort -EQ 80
```

To inspect the corresponding rules, retrieve the associated firewall rule objects through their filter relationships or use the Windows Firewall with Advanced Security console.

# 🗁 Windows Firewall with Advanced Security

The advanced firewall console provides detailed configuration options.

Open it:

```powershell
wf.msc
```

Important sections:

| Section | Purpose |
|---|---|
| Inbound Rules | Controls incoming network connections |
| Outbound Rules | Controls outgoing network connections |
| Connection Security Rules | Configures IPsec connection security |
| Monitoring | Displays active firewall rules and security associations |

### 🖆 Inbound Rules

Inbound rules control connections initiated from other computers toward the local system.

Examples:

* Allow Remote Desktop connections.
* Allow web server traffic.
* Block unauthorized remote access.
* Allow specific application ports.

### 🖆 Outbound Rules

Outbound rules control connections initiated by applications on the local system.

Examples:

* Allow HTTPS traffic.
* Block an application from accessing the internet.
* Restrict communication with specific remote addresses.

# 🗁 Firewall Logging

Windows Firewall can log dropped packets and successful connections.

### 🖆 Configure Firewall Logging

Enable logging for the private profile:

```powershell
Set-NetFirewallProfile `
  -Profile Private `
  -LogBlocked True `
  -LogAllowed True
```

### 🖆 View Logging Configuration

```powershell
Get-NetFirewallProfile |
  Select-Object Name, LogFileName, LogMaxSizeKilobytes, LogAllowed, LogBlocked
```

### 🖆 Default Log Location

```text
C:\Windows\System32\LogFiles\Firewall\pfirewall.log
```

### 🖆 Read Firewall Logs

```powershell
Get-Content "C:\Windows\System32\LogFiles\Firewall\pfirewall.log" -Tail 50
```

# 🗁 Network Profile Management

### 🖆 Display Network Profiles

```powershell
Get-NetConnectionProfile
```

### 🖆 Change Network Profile

Set the active network connection to Private:

```powershell
Set-NetConnectionProfile `
  -InterfaceAlias "Ethernet" `
  -NetworkCategory Private
```

Set it to Public:

```powershell
Set-NetConnectionProfile `
  -InterfaceAlias "Ethernet" `
  -NetworkCategory Public
```

The interface alias must match an existing network adapter. Domain-authenticated networks use the Domain profile automatically.

# 🗁 Firewall Troubleshooting

### 🖆 Check Firewall Status

```powershell
Get-NetFirewallProfile
```

### 🖆 Check Listening Ports

```powershell
Get-NetTCPConnection -State Listen
```

### 🖆 Test a Remote Port

```powershell
Test-NetConnection example.com -Port 443
```

### 🖆 Find Rules by Display Name

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*"
```

### 🖆 Inspect a Specific Rule

```powershell
Get-NetFirewallRule -DisplayName "Allow TCP 8080" |
  Format-List *
```

### 🖆 Inspect Firewall Event Logs

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Windows Firewall With Advanced Security/Firewall"
```

# 🗁 Practical Examples

### 🖆 Allow a Local Development Server

Allow inbound TCP traffic on port 3000:

```powershell
New-NetFirewallRule `
  -DisplayName "Node.js Development Server" `
  -Direction Inbound `
  -Protocol TCP `
  -LocalPort 3000 `
  -Action Allow `
  -Profile Private
```

### 🖆 Allow Remote Desktop

Enable the built-in Remote Desktop firewall rule group:

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

### 🖆 Block an Application

```powershell
New-NetFirewallRule `
  -DisplayName "Block Application Internet Access" `
  -Direction Outbound `
  -Program "C:\Applications\MyApp\app.exe" `
  -Action Block
```

### 🖆 Remove a Custom Rule

```powershell
Remove-NetFirewallRule -DisplayName "Node.js Development Server"
```

# 🗁 Best Practices

* Keep Windows Firewall enabled across all network profiles.
* Use the Public profile on untrusted networks.
* Apply the principle of least privilege when creating firewall rules.
* Restrict inbound access to required ports and applications.
* Avoid creating unrestricted rules for all network profiles.
* Review firewall rules periodically.
* Enable logging when investigating network security issues.
* Prefer narrowly scoped rules using specific programs, ports, addresses, and profiles.
* Use Group Policy or centralized management for organizational environments.
