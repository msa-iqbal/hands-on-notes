# Windows Network Settings

Windows network settings control how a computer connects to local networks, the internet, and other devices. They include network adapters, IP configuration, DNS settings, gateways, routing, and connection profiles.

Windows provides graphical interfaces and PowerShell commands for configuring and troubleshooting network connectivity.

# 🗁 Network Configuration Overview

A typical Windows network configuration includes:

| Component | Purpose |
|---|---|
| Network Adapter | Connects the computer to a network |
| IP Address | Identifies the device on an IP network |
| Subnet Mask | Defines the network and host portions of an IPv4 address |
| Default Gateway | Provides access to other networks |
| DNS Server | Resolves domain names into IP addresses |
| DHCP Server | Automatically assigns network configuration |
| MAC Address | Identifies a network interface at the data-link layer |

Example configuration:

```text
Computer: DESKTOP01
IP Address: 192.168.1.100
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1
Preferred DNS: 8.8.8.8
Alternate DNS: 1.1.1.1
```

# 🗁 Network and Internet Settings

Windows provides a centralized interface for managing network connections.

Open Network and Internet settings:

```powershell
Start-Process "ms-settings:network"
```

Open Ethernet settings:

```powershell
Start-Process "ms-settings:network-ethernet"
```

Open Wi-Fi settings:

```powershell
Start-Process "ms-settings:network-wifi"
```

Common settings include:

* Ethernet configuration.
* Wi-Fi configuration.
* VPN connections.
* Proxy configuration.
* Advanced network settings.
* Network troubleshooting.

# 🗁 Network Adapters

A network adapter is a hardware or virtual interface that connects Windows to a network.

Common adapter types include:

* Ethernet adapters.
* Wireless adapters.
* Loopback adapters.
* Virtual network adapters.
* VPN adapters.

Open Network Connections:

```powershell
ncpa.cpl
```

List network adapters:

```powershell
Get-NetAdapter
```

Display detailed adapter information:

```powershell
Get-NetAdapter -Name "*" |
    Format-List *
```

Display only active adapters:

```powershell
Get-NetAdapter |
    Where-Object Status -eq "Up"
```

# 🗁 Enable and Disable Network Adapters

Enable an adapter:

```powershell
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

Disable an adapter:

```powershell
Disable-NetAdapter -Name "Ethernet" -Confirm:$false
```

Restart an adapter:

```powershell
Restart-NetAdapter -Name "Ethernet"
```

Display adapter status:

```powershell
Get-NetAdapter -Name "Ethernet" |
    Select-Object Name, Status, LinkSpeed, MacAddress
```

Administrative privileges may be required to change adapter state.

# 🗁 Network Interface Configuration

Windows stores IP configuration for individual network interfaces.

Display IP configuration:

```powershell
Get-NetIPConfiguration
```

Display all assigned IP addresses:

```powershell
Get-NetIPAddress
```

Display IPv4 addresses:

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

Display IPv6 addresses:

```powershell
Get-NetIPAddress -AddressFamily IPv6
```

Display interface information:

```powershell
Get-NetIPInterface
```

# 🗁 DHCP Configuration

Dynamic Host Configuration Protocol (DHCP) automatically provides network configuration to clients.

A DHCP server can assign:

* IP address.
* Subnet mask or prefix length.
* Default gateway.
* DNS servers.
* Lease duration.

Display DHCP configuration:

```powershell
Get-NetIPInterface |
    Select-Object InterfaceAlias, AddressFamily, Dhcp
```

Enable DHCP for IPv4:

```powershell
Set-NetIPInterface `
    -InterfaceAlias "Ethernet" `
    -AddressFamily IPv4 `
    -Dhcp Enabled
```

Enable automatic DNS configuration:

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ResetServerAddresses
```

# 🗁 Static IP Configuration

A static IP address is manually configured rather than automatically assigned by DHCP.

Static addressing is commonly used for servers, network devices, and infrastructure systems.

Configure an IPv4 address:

```powershell
New-NetIPAddress `
    -InterfaceAlias "Ethernet" `
    -IPAddress "192.168.1.100" `
    -PrefixLength 24 `
    -DefaultGateway "192.168.1.1"
```

Configure DNS servers:

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses @(
        "8.8.8.8",
        "1.1.1.1"
    )
```

Verify configuration:

```powershell
Get-NetIPConfiguration -InterfaceAlias "Ethernet"
```

Before assigning a static address, ensure it does not conflict with another device or the DHCP allocation range.

# 🗁 IPv4 and IPv6

Windows supports both IPv4 and IPv6.

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Notation | Decimal | Hexadecimal |
| Example | `192.168.1.100` | `2001:db8::100` |
| Address capacity | Approximately 4.3 billion | Extremely large |
| Loopback | `127.0.0.1` | `::1` |

Display IPv4 configuration:

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

Display IPv6 configuration:

```powershell
Get-NetIPAddress -AddressFamily IPv6
```

# 🗁 DNS Configuration

Domain Name System (DNS) translates domain names into IP addresses.

Display configured DNS servers:

```powershell
Get-DnsClientServerAddress
```

Configure DNS servers:

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses "8.8.8.8", "1.1.1.1"
```

Resolve a domain name:

```powershell
Resolve-DnsName example.com
```

Clear the DNS resolver cache:

```powershell
Clear-DnsClientCache
```

# 🗁 Default Gateway

A default gateway forwards traffic destined for networks outside the local subnet.

Display default routes:

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

Display the IPv6 default route:

```powershell
Get-NetRoute -DestinationPrefix "::/0"
```

Display gateway information:

```powershell
Get-NetIPConfiguration |
    Select-Object InterfaceAlias, IPv4DefaultGateway, IPv6DefaultGateway
```

# 🗁 Network Profiles

Windows classifies networks into connection profiles.

| Profile | Description |
|---|---|
| DomainAuthenticated | Network authenticated through a domain controller |
| Private | Trusted network, such as a home or office network |
| Public | Untrusted network, such as public Wi-Fi |

Display network profiles:

```powershell
Get-NetConnectionProfile
```

Change a network profile:

```powershell
Set-NetConnectionProfile `
    -InterfaceAlias "Ethernet" `
    -NetworkCategory Private
```

Set a network to Public:

```powershell
Set-NetConnectionProfile `
    -InterfaceAlias "Ethernet" `
    -NetworkCategory Public
```

The selected profile influences Windows Firewall behavior and network discovery.

# 🗁 Network Discovery

Network discovery allows Windows computers to identify other devices and services on a network.

Open advanced sharing settings:

```powershell
Start-Process "ms-settings:network-advancedsettings"
```

Inspect the Function Discovery Provider Host service:

```powershell
Get-Service -Name fdPHost
```

Inspect the Function Discovery Resource Publication service:

```powershell
Get-Service -Name FDResPub
```

These services support network discovery in applicable Windows configurations.

# 🗁 Proxy Settings

A proxy server acts as an intermediary between a client and external services.

Open proxy settings:

```powershell
Start-Process "ms-settings:network-proxy"
```

Inspect WinHTTP proxy configuration:

```powershell
netsh winhttp show proxy
```

Configure a WinHTTP proxy:

```powershell
netsh winhttp set proxy proxy-server="proxy.example.com:8080"
```

Reset WinHTTP proxy configuration:

```powershell
netsh winhttp reset proxy
```

WinHTTP proxy settings and user-level browser proxy settings are separate configuration mechanisms.

# 🗁 VPN Settings

A Virtual Private Network (VPN) creates a logical connection to a remote network.

Open VPN settings:

```powershell
Start-Process "ms-settings:network-vpn"
```

List configured VPN connections:

```powershell
Get-VpnConnection
```

List VPN connections for all users:

```powershell
Get-VpnConnection -AllUserConnection
```

Connect to a VPN:

```powershell
Connect-VpnConnection -Name "OfficeVPN"
```

Disconnect from a VPN:

```powershell
Disconnect-VpnConnection -Name "OfficeVPN"
```

VPN availability and connection behavior depend on the configured VPN provider and authentication method.

# 🗁 Windows Network Commands

Windows includes several built-in commands for network administration.

| Command | Purpose |
|---|---|
| `ipconfig` | Displays IP configuration |
| `ping` | Tests IP connectivity |
| `tracert` | Displays the route to a destination |
| `pathping` | Analyzes route and packet loss |
| `nslookup` | Queries DNS servers |
| `netstat` | Displays network connections and listening ports |
| `arp` | Displays and manages the ARP cache |
| `route` | Displays and manages the IP routing table |
| `hostname` | Displays the computer name |
| `getmac` | Displays MAC addresses |
| `netsh` | Configures various Windows networking components |

# 🗁 Network Configuration Troubleshooting

Use a systematic troubleshooting process.

**Check adapter status:**

```powershell
Get-NetAdapter
```

**Check IP configuration:**

```powershell
Get-NetIPConfiguration
```

**Check the default gateway:**

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

**Test local TCP/IP connectivity:**

```powershell
Test-Connection 127.0.0.1 -Count 4
```

**Test gateway connectivity:**

```powershell
Test-Connection 192.168.1.1 -Count 4
```

**Test internet connectivity:**

```powershell
Test-Connection 8.8.8.8 -Count 4
```

**Test DNS resolution:**

```powershell
Resolve-DnsName example.com
```

**Test HTTPS connectivity:**

```powershell
Test-NetConnection example.com -Port 443
```

These checks help isolate adapter, addressing, routing, DNS, and application connectivity problems.

# 🗁 Network Configuration Best Practices

* Use DHCP for ordinary client devices when appropriate.
* Assign static addresses carefully to infrastructure systems.
* Document IP address allocations.
* Avoid duplicate IP addresses.
* Configure reliable DNS servers.
* Use appropriate Public and Private network profiles.
* Keep network adapter drivers updated.
* Restrict unnecessary network discovery.
* Use VPN connections for authorized remote access.
* Review proxy and firewall configurations.
* Monitor network connectivity and adapter health.

# 🗁 Summary

Windows network settings manage adapters, IP addressing, DHCP, DNS, gateways, network profiles, proxies, and VPN connections.

PowerShell provides administrative control over these components, while built-in Windows utilities offer additional configuration and troubleshooting capabilities.

Understanding these settings establishes the foundation for diagnosing and managing Windows network connectivity.
