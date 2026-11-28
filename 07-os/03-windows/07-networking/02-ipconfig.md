# IPCONFIG

`ipconfig` is a Windows command-line utility used to display and manage TCP/IP network configuration.

It provides information about IPv4 and IPv6 addresses, subnet masks, default gateways, DNS configuration, and DHCP settings.

It is commonly used for network troubleshooting and connectivity diagnostics.

# 🗁 Basic Syntax

```cmd
ipconfig
```

The basic command displays the IPv4 and IPv6 configuration of active network adapters.

Example output:

```text
Windows IP Configuration

Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : example.local
   Link-local IPv6 Address . . . . . : fe80::1234:5678:abcd:ef01%12
   IPv4 Address. . . . . . . . . . . : 192.168.1.100
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
```

# 🗁 Display Basic IP Configuration

```cmd
ipconfig
```

Displays the basic IP configuration for each network adapter.

Information includes:

* IPv4 address.
* IPv6 address.
* Subnet mask.
* Default gateway.
* DNS suffix.

# 🗁 Display Detailed IP Configuration

```cmd
ipconfig /all
```

Displays detailed TCP/IP configuration for all network adapters.

Important fields include:

| Field | Description |
|---|---|
| Host Name | Computer hostname |
| Physical Address | Network adapter MAC address |
| DHCP Enabled | Indicates whether DHCP is enabled |
| Autoconfiguration Enabled | Indicates automatic IP configuration |
| IPv4 Address | Assigned IPv4 address |
| Subnet Mask | IPv4 network mask |
| Default Gateway | Gateway used for external networks |
| DHCP Server | DHCP server address |
| DNS Servers | Configured DNS server addresses |
| Lease Obtained | Time the DHCP lease was obtained |
| Lease Expires | Time the DHCP lease expires |

This command is particularly useful when diagnosing incorrect IP configuration or DHCP problems.

# 🗁 Release DHCP Address

```cmd
ipconfig /release
```

Releases the current DHCP-assigned IPv4 configuration for applicable adapters.

The network interface may temporarily lose IPv4 connectivity.

Release the configuration for a specific adapter:

```cmd
ipconfig /release "Ethernet"
```

Release IPv6 configuration:

```cmd
ipconfig /release6
```

# 🗁 Renew DHCP Address

```cmd
ipconfig /renew
```

Requests new IPv4 configuration from the DHCP server.

This can resolve some problems involving expired or incorrect DHCP assignments.

Renew a specific adapter:

```cmd
ipconfig /renew "Ethernet"
```

Renew IPv6 configuration:

```cmd
ipconfig /renew6
```

# 🗁 Flush DNS Cache

Windows maintains a local DNS resolver cache containing recently resolved DNS records.

Display the DNS cache:

```cmd
ipconfig /displaydns
```

Clear the DNS resolver cache:

```cmd
ipconfig /flushdns
```

Successful execution displays a confirmation message indicating that the DNS resolver cache was flushed.

This is useful when:

* A domain resolves to an outdated IP address.
* DNS records have recently changed.
* A website resolves incorrectly.
* Troubleshooting local DNS resolution problems.

# 🗁 Register DNS Records

```cmd
ipconfig /registerdns
```

Initiates dynamic registration of the computer's DNS names and IP addresses.

This is particularly relevant in Windows environments using dynamic DNS updates.

It can help resolve registration problems when a computer's DNS records are missing or outdated.

# 🗁 Display DNS Cache Contents

```cmd
ipconfig /displaydns
```

Displays the contents of the local DNS resolver cache.

The output may include:

* DNS record names.
* Record types.
* Time-to-live values.
* Resolved IP addresses.
* Cached DNS information.

This helps administrators inspect locally cached DNS responses.

# 🗁 Display Adapter Information

```cmd
ipconfig /all
```

Use the output to inspect each network interface.

Common adapter types include:

* Ethernet.
* Wi-Fi.
* VPN.
* Virtual network interfaces.
* Loopback interfaces.

For a graphical adapter view:

```cmd
ncpa.cpl
```

# 🗁 Common IPCONFIG Options

| Command | Description |
|---|---|
| `ipconfig` | Displays basic IP configuration |
| `ipconfig /all` | Displays detailed configuration |
| `ipconfig /release` | Releases DHCP IPv4 configuration |
| `ipconfig /renew` | Renews DHCP IPv4 configuration |
| `ipconfig /release6` | Releases DHCP IPv6 configuration |
| `ipconfig /renew6` | Renews DHCP IPv6 configuration |
| `ipconfig /flushdns` | Clears DNS resolver cache |
| `ipconfig /displaydns` | Displays DNS resolver cache |
| `ipconfig /registerdns` | Initiates dynamic DNS registration |
| `ipconfig /?` | Displays command help |

# 🗁 IPCONFIG with PowerShell

PowerShell provides additional commands for inspecting network configuration.

Display network configuration:

```powershell
Get-NetIPConfiguration
```

Display IPv4 addresses:

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

Display DNS server configuration:

```powershell
Get-DnsClientServerAddress
```

Display DHCP configuration:

```powershell
Get-NetIPInterface |
    Select-Object InterfaceAlias, AddressFamily, Dhcp
```

Flush DNS cache:

```powershell
Clear-DnsClientCache
```

Renew a DHCP lease:

```powershell
ipconfig /renew
```

# 🗁 Common Network Troubleshooting Scenarios

**Scenario: APIPA Address**

If a Windows computer receives an address in the `169.254.0.0/16` range, it may indicate that DHCP configuration was unsuccessful and automatic private IP addressing was used.

Inspect configuration:

```cmd
ipconfig /all
```

Try renewing the DHCP lease:

```cmd
ipconfig /release
ipconfig /renew
```

**Scenario: Incorrect DNS Resolution**

Clear the local DNS cache:

```cmd
ipconfig /flushdns
```

Inspect DNS cache entries:

```cmd
ipconfig /displaydns
```

Test name resolution:

```cmd
nslookup example.com
```

**Scenario: Missing Default Gateway**

Inspect the current configuration:

```cmd
ipconfig /all
```

Check the default gateway configuration and verify DHCP or static network settings.

**Scenario: DHCP Lease Problems**

Inspect DHCP information:

```cmd
ipconfig /all
```

Renew the configuration:

```cmd
ipconfig /renew
```

# 🗁 Practical Troubleshooting Workflow

The following sequence provides a basic network diagnostic workflow.

```cmd
ipconfig /all
```

Inspect the assigned IP address, subnet mask, gateway, DHCP server, and DNS servers.

```cmd
ipconfig /release
```

Release the current DHCP configuration when appropriate.

```cmd
ipconfig /renew
```

Request a new DHCP configuration.

```cmd
ipconfig /flushdns
```

Clear cached DNS records when investigating name-resolution problems.

```cmd
ipconfig /displaydns
```

Inspect the local DNS cache.

```cmd
nslookup example.com
```

Test DNS resolution.

```cmd
ping 8.8.8.8
```

Test connectivity to an external IP address.

# 🗁 Best Practices

* Use `/all` when performing detailed network diagnostics.
* Verify DHCP configuration before changing network settings.
* Understand the difference between DHCP and static addressing.
* Use `/flushdns` when investigating stale DNS cache entries.
* Check DNS server addresses when domain resolution fails.
* Avoid releasing a DHCP address during remote administration if it may disconnect the session.
* Record the original configuration before making changes.
* Use PowerShell networking cmdlets for more detailed administration.

# 🗁 Summary

`ipconfig` is an essential Windows networking utility for inspecting and managing TCP/IP configuration.

Its most frequently used options include `/all`, `/release`, `/renew`, `/flushdns`, and `/displaydns`.

Understanding these commands helps administrators troubleshoot DHCP, IP addressing, and DNS-related network problems.
