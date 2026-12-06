# PowerShell Networking

PowerShell provides a comprehensive set of commands for inspecting network interfaces, configuring IP addresses, testing connectivity, resolving DNS names, managing network routes, inspecting ports, and troubleshooting network problems.

Networking automation is particularly useful for system administration, server management, infrastructure monitoring, and diagnosing connectivity issues.

PowerShell includes several networking technologies:

* **NetTCPIP:** IP addresses, network interfaces, routes, and TCP/IP configuration.
* **DnsClient:** DNS resolution and client configuration.
* **NetAdapter:** Network adapter management.
* **NetSecurity:** Windows Defender Firewall management.
* **NetConnection:** Network connectivity information.
* **Test-NetConnection:** Connectivity and port testing.
* **PowerShell Remoting:** Remote network administration.

# 🗁 Understanding PowerShell Networking Commands

PowerShell networking commands are implemented through modules.

**List available networking modules:**

```powershell
Get-Module -ListAvailable |
    Where-Object {
        $_.Name -match "NetTCPIP|DnsClient|NetAdapter|NetSecurity"
    }
```

**List available networking commands:**

```powershell
Get-Command -Module NetTCPIP
```

**Find commands related to networking:**

```powershell
Get-Command -Name "*Net*"
```

**Find a specific networking command:**

```powershell
Get-Command Test-NetConnection
```

# 🗁 Network Adapter Information

A network adapter provides connectivity through Ethernet, Wi-Fi, virtual networking, or other network technologies.

Use `Get-NetAdapter` to retrieve network adapter information.

**List all network adapters:**

```powershell
Get-NetAdapter
```

**Display selected properties:**

```powershell
Get-NetAdapter |
    Select-Object Name, InterfaceDescription, Status, MacAddress, LinkSpeed
```

**Get a specific adapter:**

```powershell
Get-NetAdapter -Name "Ethernet"
```

**Find connected adapters:**

```powershell
Get-NetAdapter |
    Where-Object {
        $_.Status -eq "Up"
    }
```

**Find disconnected adapters:**

```powershell
Get-NetAdapter |
    Where-Object {
        $_.Status -eq "Disconnected"
    }
```

**Get adapter by interface description:**

```powershell
Get-NetAdapter |
    Where-Object {
        $_.InterfaceDescription -like "*Intel*"
    }
```

**Get adapter hardware information:**

```powershell
Get-NetAdapter -Name "Ethernet" |
    Format-List *
```

# 🗁 Network Adapter Configuration

Use `Enable-NetAdapter` and `Disable-NetAdapter` to control network adapters.

**Enable an adapter:**

```powershell
Enable-NetAdapter -Name "Ethernet"
```

**Disable an adapter:**

```powershell
Disable-NetAdapter -Name "Ethernet"
```

**Restart an adapter:**

```powershell
Disable-NetAdapter -Name "Ethernet" -Confirm:$false

Start-Sleep -Seconds 3

Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

**Enable a Wi-Fi adapter:**

```powershell
Enable-NetAdapter -Name "Wi-Fi"
```

**Disable a Wi-Fi adapter:**

```powershell
Disable-NetAdapter -Name "Wi-Fi"
```

Adapter configuration changes may interrupt the current network connection. Run administrative commands from a session that does not depend on the adapter being modified.

# 🗁 Network Interface Information

Use `Get-NetIPInterface` to inspect IPv4 and IPv6 interface configuration.

**List network interfaces:**

```powershell
Get-NetIPInterface
```

**Get IPv4 interfaces:**

```powershell
Get-NetIPInterface -AddressFamily IPv4
```

**Get IPv6 interfaces:**

```powershell
Get-NetIPInterface -AddressFamily IPv6
```

**Display interface properties:**

```powershell
Get-NetIPInterface |
    Select-Object InterfaceAlias, AddressFamily,
        ConnectionState, Dhcp, InterfaceMetric
```

**Find interfaces with DHCP enabled:**

```powershell
Get-NetIPInterface |
    Where-Object {
        $_.Dhcp -eq "Enabled"
    }
```

**Find interfaces with DHCP disabled:**

```powershell
Get-NetIPInterface |
    Where-Object {
        $_.Dhcp -eq "Disabled"
    }
```

# 🗁 IP Address Information

Use `Get-NetIPAddress` to retrieve IP address configuration.

**List all IP addresses:**

```powershell
Get-NetIPAddress
```

**Get IPv4 addresses:**

```powershell
Get-NetIPAddress -AddressFamily IPv4
```

**Get IPv6 addresses:**

```powershell
Get-NetIPAddress -AddressFamily IPv6
```

**Display selected properties:**

```powershell
Get-NetIPAddress |
    Select-Object InterfaceAlias, IPAddress, PrefixLength,
        AddressFamily, AddressState
```

**Get IP addresses for Ethernet:**

```powershell
Get-NetIPAddress -InterfaceAlias "Ethernet"
```

**Get only non-loopback IPv4 addresses:**

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object {
        $_.IPAddress -ne "127.0.0.1" -and
        $_.IPAddress -notlike "169.254.*"
    }
```

**Find a specific IP address:**

```powershell
Get-NetIPAddress -IPAddress "192.168.1.100"
```

**Get the IP address of a computer:**

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object {
        $_.IPAddress -notlike "127.*" -and
        $_.IPAddress -notlike "169.254.*"
    } |
    Select-Object InterfaceAlias, IPAddress
```

# 🗁 IP Configuration with ipconfig

Windows includes the `ipconfig` utility for viewing and managing IP configuration.

**Display IP configuration:**

```powershell
ipconfig
```

**Display detailed configuration:**

```powershell
ipconfig /all
```

**Release DHCP-assigned IPv4 addresses:**

```powershell
ipconfig /release
```

**Renew DHCP-assigned IPv4 addresses:**

```powershell
ipconfig /renew
```

**Flush the DNS resolver cache:**

```powershell
ipconfig /flushdns
```

**Display the DNS resolver cache:**

```powershell
ipconfig /displaydns
```

**Register DNS records:**

```powershell
ipconfig /registerdns
```

`ipconfig` is an external Windows executable rather than a PowerShell cmdlet.

# 🗁 Configure Static IP Addresses

Use `New-NetIPAddress` to assign a static IP address.

**Assign an IPv4 address:**

```powershell
New-NetIPAddress `
    -InterfaceAlias "Ethernet" `
    -IPAddress "192.168.1.100" `
    -PrefixLength 24 `
    -DefaultGateway "192.168.1.1"
```

The prefix length `24` represents the subnet mask `255.255.255.0`.

**Assign an IPv4 address without a default gateway:**

```powershell
New-NetIPAddress `
    -InterfaceAlias "Ethernet" `
    -IPAddress "192.168.1.100" `
    -PrefixLength 24
```

**Inspect the assigned address:**

```powershell
Get-NetIPAddress -InterfaceAlias "Ethernet"
```

**Remove a specific IP address:**

```powershell
Remove-NetIPAddress `
    -InterfaceAlias "Ethernet" `
    -IPAddress "192.168.1.100" `
    -Confirm:$false
```

Before assigning a static address, ensure that it is valid for the subnet and does not conflict with another device.

# 🗁 Configure DHCP

Use `Set-NetIPInterface` to enable or disable DHCP.

**Enable DHCP for IPv4:**

```powershell
Set-NetIPInterface `
    -InterfaceAlias "Ethernet" `
    -AddressFamily IPv4 `
    -Dhcp Enabled
```

**Disable DHCP for IPv4:**

```powershell
Set-NetIPInterface `
    -InterfaceAlias "Ethernet" `
    -AddressFamily IPv4 `
    -Dhcp Disabled
```

**Enable DHCP for IPv6:**

```powershell
Set-NetIPInterface `
    -InterfaceAlias "Ethernet" `
    -AddressFamily IPv6 `
    -Dhcp Enabled
```

Enabling DHCP allows the interface to obtain configuration from a DHCP server. Disabling DHCP does not automatically assign a valid static address.

# 🗁 DNS Configuration

DNS translates domain names into IP addresses.

Use `Get-DnsClientServerAddress` to inspect DNS server configuration.

**List DNS servers:**

```powershell
Get-DnsClientServerAddress
```

**Get IPv4 DNS servers:**

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

**Get DNS servers for Ethernet:**

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
```

**Set Google Public DNS:**

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses "8.8.8.8", "8.8.4.4"
```

**Set Cloudflare DNS:**

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ServerAddresses "1.1.1.1", "1.0.0.1"
```

**Restore DNS configuration to DHCP-provided values:**

```powershell
Set-DnsClientServerAddress `
    -InterfaceAlias "Ethernet" `
    -ResetServerAddresses
```

**Flush DNS cache:**

```powershell
Clear-DnsClientCache
```

Alternatively:

```powershell
ipconfig /flushdns
```

# 🗁 DNS Name Resolution

Use `Resolve-DnsName` to query DNS records.

**Resolve a domain name:**

```powershell
Resolve-DnsName google.com
```

**Resolve an IPv4 address:**

```powershell
Resolve-DnsName google.com -Type A
```

**Resolve an IPv6 address:**

```powershell
Resolve-DnsName google.com -Type AAAA
```

**Query MX records:**

```powershell
Resolve-DnsName gmail.com -Type MX
```

**Query NS records:**

```powershell
Resolve-DnsName google.com -Type NS
```

**Query TXT records:**

```powershell
Resolve-DnsName google.com -Type TXT
```

**Query a specific DNS server:**

```powershell
Resolve-DnsName google.com -Server 8.8.8.8
```

**Resolve a hostname without DNS cache:**

```powershell
Resolve-DnsName google.com -DnsOnly -NoHostsFile
```

**Get the DNS response as selected properties:**

```powershell
Resolve-DnsName google.com |
    Select-Object Name, Type, NameHost, IPAddress
```

# 🗁 DNS Troubleshooting

DNS problems can prevent applications from accessing services even when basic network connectivity works.

**Check whether a hostname resolves:**

```powershell
try {
    Resolve-DnsName google.com -ErrorAction Stop |
        Select-Object Name, Type, IPAddress

    Write-Output "DNS resolution successful."
}
catch {
    Write-Output "DNS resolution failed."
    Write-Output $_.Exception.Message
}
```

**Compare DNS servers:**

```powershell
Resolve-DnsName google.com -Server 8.8.8.8

Resolve-DnsName google.com -Server 1.1.1.1
```

**Inspect DNS client configuration:**

```powershell
Get-DnsClientServerAddress |
    Format-Table InterfaceAlias, AddressFamily, ServerAddresses -AutoSize
```

**Clear the DNS cache and retry resolution:**

```powershell
Clear-DnsClientCache

Resolve-DnsName google.com
```

# 🗁 Network Connectivity Testing

Use `Test-Connection` to test network reachability.

**Ping a hostname:**

```powershell
Test-Connection google.com
```

**Ping an IP address:**

```powershell
Test-Connection 8.8.8.8
```

**Send a limited number of requests:**

```powershell
Test-Connection `
    -TargetName google.com `
    -Count 4
```

**Test connectivity with a short timeout:**

```powershell
Test-Connection `
    -TargetName 192.168.1.1 `
    -Count 2 `
    -TimeoutSeconds 2
```

**Test connectivity and return a Boolean result:**

```powershell
Test-Connection `
    -TargetName 192.168.1.1 `
    -Quiet
```

**Test multiple hosts:**

```powershell
$hosts = @(
    "192.168.1.1"
    "8.8.8.8"
    "google.com"
)

foreach ($hostName in $hosts) {
    $result = Test-Connection `
        -TargetName $hostName `
        -Count 2 `
        -Quiet

    [PSCustomObject]@{
        Host = $hostName
        Reachable = $result
    }
}
```

Some networks block ICMP traffic. A failed ping does not necessarily mean that a host or service is unavailable.

# 🗁 Test-NetConnection

`Test-NetConnection` provides detailed network connectivity diagnostics.

**Test basic connectivity:**

```powershell
Test-NetConnection google.com
```

**Test a specific TCP port:**

```powershell
Test-NetConnection `
    -ComputerName google.com `
    -Port 443
```

**Test HTTP port:**

```powershell
Test-NetConnection `
    -ComputerName example.com `
    -Port 80
```

**Test SSH port:**

```powershell
Test-NetConnection `
    -ComputerName 192.168.1.10 `
    -Port 22
```

**Test Remote Desktop port:**

```powershell
Test-NetConnection `
    -ComputerName 192.168.1.20 `
    -Port 3389
```

**Return detailed diagnostics:**

```powershell
Test-NetConnection `
    -ComputerName google.com `
    -InformationLevel Detailed
```

**Return only selected properties:**

```powershell
Test-NetConnection google.com -Port 443 |
    Select-Object ComputerName, RemoteAddress,
        RemotePort, TcpTestSucceeded
```

The `TcpTestSucceeded` property indicates whether the TCP connection to the specified port succeeded.

# 🗁 Checking Network Ports

Use `Get-NetTCPConnection` to inspect TCP connections.

**List all TCP connections:**

```powershell
Get-NetTCPConnection
```

**List established connections:**

```powershell
Get-NetTCPConnection |
    Where-Object {
        $_.State -eq "Established"
    }
```

**List listening TCP ports:**

```powershell
Get-NetTCPConnection -State Listen
```

**Display selected properties:**

```powershell
Get-NetTCPConnection |
    Select-Object LocalAddress, LocalPort,
        RemoteAddress, RemotePort, State, OwningProcess
```

**Find connections using port 443:**

```powershell
Get-NetTCPConnection |
    Where-Object {
        $_.LocalPort -eq 443 -or
        $_.RemotePort -eq 443
    }
```

**Find a specific listening port:**

```powershell
Get-NetTCPConnection -State Listen |
    Where-Object {
        $_.LocalPort -eq 8080
    }
```

# 🗁 Find the Process Using a Port

The `OwningProcess` property contains the process ID associated with a TCP connection.

**Find the process using port 8080:**

```powershell
$connection = Get-NetTCPConnection -LocalPort 8080

Get-Process -Id $connection.OwningProcess
```

**Display port and process information:**

```powershell
Get-NetTCPConnection -State Listen |
    ForEach-Object {
        $process = Get-Process `
            -Id $_.OwningProcess `
            -ErrorAction SilentlyContinue

        [PSCustomObject]@{
            LocalAddress = $_.LocalAddress
            LocalPort = $_.LocalPort
            ProcessId = $_.OwningProcess
            ProcessName = $process.ProcessName
        }
    } |
    Format-Table -AutoSize
```

**Find all processes listening on port 443:**

```powershell
Get-NetTCPConnection -State Listen -LocalPort 443 |
    ForEach-Object {
        Get-Process -Id $_.OwningProcess
    }
```

# 🗁 UDP Port Information

Use `Get-NetUDPEndpoint` to inspect local UDP endpoints.

**List UDP endpoints:**

```powershell
Get-NetUDPEndpoint
```

**Display selected properties:**

```powershell
Get-NetUDPEndpoint |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

**Find UDP endpoints using port 53:**

```powershell
Get-NetUDPEndpoint -LocalPort 53
```

**Find the process using a UDP port:**

```powershell
$endpoint = Get-NetUDPEndpoint -LocalPort 53

Get-Process -Id $endpoint.OwningProcess
```

Unlike TCP, UDP does not establish a connection with the same connection-state model.

# 🗁 Network Routes

A routing table determines how network traffic is forwarded to destinations.

Use `Get-NetRoute` to inspect routes.

**List all routes:**

```powershell
Get-NetRoute
```

**List IPv4 routes:**

```powershell
Get-NetRoute -AddressFamily IPv4
```

**List IPv6 routes:**

```powershell
Get-NetRoute -AddressFamily IPv6
```

**Display the default route:**

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

**Display selected route properties:**

```powershell
Get-NetRoute |
    Select-Object DestinationPrefix, NextHop,
        InterfaceAlias, RouteMetric
```

**Find routes through a specific gateway:**

```powershell
Get-NetRoute |
    Where-Object {
        $_.NextHop -eq "192.168.1.1"
    }
```

# 🗁 Managing Network Routes

Use `New-NetRoute` to add a route.

**Add a route to a private network:**

```powershell
New-NetRoute `
    -DestinationPrefix "10.10.0.0/16" `
    -InterfaceAlias "Ethernet" `
    -NextHop "192.168.1.1"
```

**Add a route with a metric:**

```powershell
New-NetRoute `
    -DestinationPrefix "10.20.0.0/16" `
    -InterfaceAlias "Ethernet" `
    -NextHop "192.168.1.1" `
    -RouteMetric 20
```

**Remove a route:**

```powershell
Remove-NetRoute `
    -DestinationPrefix "10.10.0.0/16" `
    -InterfaceAlias "Ethernet" `
    -Confirm:$false
```

**Display the routing table using route.exe:**

```powershell
route print
```

**Add a persistent route using route.exe:**

```powershell
route -p add 10.10.0.0 mask 255.255.0.0 192.168.1.1
```

**Delete a route using route.exe:**

```powershell
route delete 10.10.0.0
```

Route changes can redirect traffic or interrupt connectivity. Validate the destination network, gateway, and interface before applying them.

# 🗁 Network Interface Metrics

Interface metrics influence route selection.

Lower metrics generally indicate a more preferred route when other routing conditions are equal.

**Get interface metrics:**

```powershell
Get-NetIPInterface |
    Select-Object InterfaceAlias, AddressFamily, InterfaceMetric
```

**Set a manual IPv4 interface metric:**

```powershell
Set-NetIPInterface `
    -InterfaceAlias "Ethernet" `
    -AddressFamily IPv4 `
    -AutomaticMetric Disabled `
    -InterfaceMetric 10
```

**Enable automatic metrics:**

```powershell
Set-NetIPInterface `
    -InterfaceAlias "Ethernet" `
    -AddressFamily IPv4 `
    -AutomaticMetric Enabled
```

# 🗁 MAC Address Information

A MAC address identifies a network interface at the data-link layer.

**Get MAC addresses:**

```powershell
Get-NetAdapter |
    Select-Object Name, MacAddress, Status
```

**Find an adapter by MAC address:**

```powershell
Get-NetAdapter |
    Where-Object {
        $_.MacAddress -eq "00-11-22-33-44-55"
    }
```

**Get MAC addresses using ipconfig:**

```powershell
ipconfig /all
```

**Display ARP neighbor information:**

```powershell
Get-NetNeighbor
```

**Get neighbor information for IPv4:**

```powershell
Get-NetNeighbor -AddressFamily IPv4
```

**Inspect a specific neighbor:**

```powershell
Get-NetNeighbor -IPAddress "192.168.1.1"
```

**Display the ARP table using arp.exe:**

```powershell
arp -a
```

# 🗁 Network Profiles

Windows uses network profiles to classify network connections.

Common categories include:

* `Public`
* `Private`
* `DomainAuthenticated`

Use `Get-NetConnectionProfile` to inspect active network profiles.

**List network profiles:**

```powershell
Get-NetConnectionProfile
```

**Get a specific interface profile:**

```powershell
Get-NetConnectionProfile -InterfaceAlias "Ethernet"
```

**Change a network profile to Private:**

```powershell
Set-NetConnectionProfile `
    -InterfaceAlias "Ethernet" `
    -NetworkCategory Private
```

**Change a network profile to Public:**

```powershell
Set-NetConnectionProfile `
    -InterfaceAlias "Ethernet" `
    -NetworkCategory Public
```

**Display selected properties:**

```powershell
Get-NetConnectionProfile |
    Select-Object InterfaceAlias, NetworkCategory,
        IPv4Connectivity, IPv6Connectivity
```

Network profiles influence firewall behavior. Use a profile that accurately reflects the trust level of the connected network.

# 🗁 Windows Defender Firewall

Windows Defender Firewall controls inbound and outbound network traffic.

Use the `NetSecurity` module to inspect and manage firewall rules.

**Get firewall profiles:**

```powershell
Get-NetFirewallProfile
```

**Get firewall rules:**

```powershell
Get-NetFirewallRule
```

**Find enabled firewall rules:**

```powershell
Get-NetFirewallRule |
    Where-Object {
        $_.Enabled -eq "True"
    }
```

**Find disabled firewall rules:**

```powershell
Get-NetFirewallRule |
    Where-Object {
        $_.Enabled -eq "False"
    }
```

**Get firewall rules by display name:**

```powershell
Get-NetFirewallRule -DisplayName "*Remote Desktop*"
```

**Inspect firewall profile settings:**

```powershell
Get-NetFirewallProfile |
    Select-Object Name, Enabled, DefaultInboundAction,
        DefaultOutboundAction
```

# 🗁 Firewall Rule Management

Use `New-NetFirewallRule` to create a firewall rule.

**Allow inbound TCP traffic on port 8080:**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow TCP 8080" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 8080 `
    -Action Allow
```

**Allow inbound HTTP traffic:**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow HTTP" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 80 `
    -Action Allow
```

**Allow inbound HTTPS traffic:**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow HTTPS" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 443 `
    -Action Allow
```

**Allow traffic for a specific program:**

```powershell
New-NetFirewallRule `
    -DisplayName "Allow MyApplication" `
    -Direction Inbound `
    -Program "C:\Applications\MyApplication.exe" `
    -Action Allow
```

**Disable a firewall rule:**

```powershell
Disable-NetFirewallRule -DisplayName "Allow TCP 8080"
```

**Enable a firewall rule:**

```powershell
Enable-NetFirewallRule -DisplayName "Allow TCP 8080"
```

**Remove a firewall rule:**

```powershell
Remove-NetFirewallRule -DisplayName "Allow TCP 8080"
```

**Inspect a rule's associated port filters:**

```powershell
Get-NetFirewallRule -DisplayName "Allow TCP 8080" |
    Get-NetFirewallPortFilter
```

**Inspect a rule's address filters:**

```powershell
Get-NetFirewallRule -DisplayName "Allow TCP 8080" |
    Get-NetFirewallAddressFilter
```

# 🗁 Firewall Profile Configuration

Firewall profiles include Domain, Private, and Public.

**Enable all firewall profiles:**

```powershell
Set-NetFirewallProfile `
    -Profile Domain, Private, Public `
    -Enabled True
```

**Enable the Public firewall profile:**

```powershell
Set-NetFirewallProfile `
    -Profile Public `
    -Enabled True
```

**Check firewall status:**

```powershell
Get-NetFirewallProfile |
    Select-Object Name, Enabled
```

# 🗁 Network Statistics

Use `Get-NetTCPConnection` and `Get-NetUDPEndpoint` to inspect active network endpoints.

**Get TCP connection statistics:**

```powershell
Get-NetTCPConnection |
    Group-Object State |
    Select-Object Name, Count
```

**Count connections by remote address:**

```powershell
Get-NetTCPConnection |
    Where-Object {
        $_.State -eq "Established"
    } |
    Group-Object RemoteAddress |
    Sort-Object Count -Descending |
    Select-Object -First 10 Name, Count
```

**Get network adapter statistics:**

```powershell
Get-NetAdapterStatistics
```

**Get statistics for Ethernet:**

```powershell
Get-NetAdapterStatistics -Name "Ethernet"
```

**Display selected counters:**

```powershell
Get-NetAdapterStatistics |
    Select-Object Name, ReceivedBytes, SentBytes,
        ReceivedUnicastPackets, SentUnicastPackets,
        ReceivedPacketErrors, OutboundPacketErrors
```

# 🗁 Network Troubleshooting Commands

Windows includes several command-line utilities that can be executed directly from PowerShell.

**Display IP configuration:**

```powershell
ipconfig /all
```

**Test network reachability:**

```powershell
ping google.com
```

**Trace the network path:**

```powershell
tracert google.com
```

**Display routing information:**

```powershell
route print
```

**Display ARP entries:**

```powershell
arp -a
```

**Display DNS lookup information:**

```powershell
nslookup google.com
```

**Display active connections:**

```powershell
netstat -ano
```

**Display listening ports:**

```powershell
netstat -ano | findstr LISTENING
```

**Display detailed network configuration:**

```powershell
Get-NetIPConfiguration
```

# 🗁 Network Diagnostics Workflow

A systematic troubleshooting process helps isolate network problems.

```mermaid
flowchart TD
    A["Start Network Troubleshooting"] --> B["Check Network Adapter"]
    B --> C{"Adapter Connected?"}
    C -->|No| D["Check Cable, Wi-Fi, or Adapter"]
    D --> B
    C -->|Yes| E["Inspect IP Configuration"]
    E --> F{"Valid IP Address?"}
    F -->|No| G["Check DHCP or Static IP"]
    G --> E
    F -->|Yes| H["Test Default Gateway"]
    H --> I{"Gateway Reachable?"}
    I -->|No| J["Check Local Network and Routing"]
    J --> H
    I -->|Yes| K["Test External IP Address"]
    K --> L{"External IP Reachable?"}
    L -->|No| M["Check Router and Internet Connection"]
    M --> K
    L -->|Yes| N["Test DNS Resolution"]
    N --> O{"DNS Working?"}
    O -->|No| P["Inspect DNS Configuration"]
    P --> N
    O -->|Yes| Q["Test Required Application Port"]
    Q --> R["Analyze Firewall and Application"]
    R --> S["Troubleshooting Complete"]
```

**Step 1: Check the network adapter.**

```powershell
Get-NetAdapter
```

**Step 2: Inspect IP configuration.**

```powershell
Get-NetIPConfiguration
```

**Step 3: Test the default gateway.**

```powershell
$gateway = Get-NetRoute `
    -DestinationPrefix "0.0.0.0/0" |
    Sort-Object RouteMetric |
    Select-Object -First 1

Test-Connection -TargetName $gateway.NextHop -Count 2
```

**Step 4: Test external connectivity.**

```powershell
Test-Connection -TargetName "8.8.8.8" -Count 2
```

**Step 5: Test DNS resolution.**

```powershell
Resolve-DnsName google.com
```

**Step 6: Test an application port.**

```powershell
Test-NetConnection google.com -Port 443
```

**Step 7: Inspect firewall configuration.**

```powershell
Get-NetFirewallProfile
```

This workflow distinguishes local adapter problems, IP configuration problems, gateway issues, internet connectivity problems, DNS failures, and application-specific port restrictions.

# 🗁 Practical Example: Network Information Report

Create a report containing network adapter and IP configuration information.

```powershell
$report = foreach ($adapter in Get-NetAdapter) {
    $ipAddresses = Get-NetIPAddress `
        -InterfaceIndex $adapter.InterfaceIndex `
        -AddressFamily IPv4 `
        -ErrorAction SilentlyContinue |
        Where-Object {
            $_.IPAddress -notlike "127.*"
        }

    $ipConfiguration = Get-NetIPConfiguration `
        -InterfaceIndex $adapter.InterfaceIndex `
        -ErrorAction SilentlyContinue

    foreach ($ip in $ipAddresses) {
        [PSCustomObject]@{
            AdapterName = $adapter.Name
            Description = $adapter.InterfaceDescription
            Status = $adapter.Status
            MacAddress = $adapter.MacAddress
            IPAddress = $ip.IPAddress
            PrefixLength = $ip.PrefixLength
            Gateway = ($ipConfiguration.IPv4DefaultGateway.NextHop -join ", ")
        }
    }
}

$report | Format-Table -AutoSize
```

**Export the report:**

```powershell
$report |
    Export-Csv `
        -Path ".\network-information.csv" `
        -NoTypeInformation
```

# 🗁 Practical Example: Connectivity Monitoring

Check connectivity to multiple network destinations.

```powershell
$targets = @(
    "192.168.1.1"
    "8.8.8.8"
    "1.1.1.1"
    "google.com"
)

$report = foreach ($target in $targets) {
    $result = Test-Connection `
        -TargetName $target `
        -Count 2 `
        -Quiet

    [PSCustomObject]@{
        Target = $target
        Status = if ($result) {
            "Reachable"
        }
        else {
            "Unreachable"
        }
        CheckedAt = Get-Date
    }
}

$report | Format-Table -AutoSize
```

# 🗁 Practical Example: TCP Port Monitoring

Check whether required application ports are reachable.

```powershell
$tests = @(
    [PSCustomObject]@{
        Server = "192.168.1.10"
        Port = 80
        Service = "HTTP"
    }
    [PSCustomObject]@{
        Server = "192.168.1.10"
        Port = 443
        Service = "HTTPS"
    }
    [PSCustomObject]@{
        Server = "192.168.1.20"
        Port = 3389
        Service = "RDP"
    }
)

$report = foreach ($test in $tests) {
    $result = Test-NetConnection `
        -ComputerName $test.Server `
        -Port $test.Port `
        -InformationLevel Quiet

    [PSCustomObject]@{
        Server = $test.Server
        Port = $test.Port
        Service = $test.Service
        Status = if ($result) {
            "Open"
        }
        else {
            "Unavailable"
        }
    }
}

$report | Format-Table -AutoSize
```

A successful TCP connection confirms that the remote endpoint accepted the connection. It does not prove that the application is functioning correctly.

# 🗁 Practical Example: Network Adapter Health Check

Check the status of network adapters.

```powershell
$adapters = Get-NetAdapter

$report = foreach ($adapter in $adapters) {
    [PSCustomObject]@{
        Name = $adapter.Name
        Description = $adapter.InterfaceDescription
        Status = $adapter.Status
        LinkSpeed = $adapter.LinkSpeed
        MacAddress = $adapter.MacAddress
        Health = if ($adapter.Status -eq "Up") {
            "Connected"
        }
        else {
            "Check Adapter"
        }
    }
}

$report | Format-Table -AutoSize
```

# 🗁 Practical Example: DNS Configuration Backup

Export current DNS server configuration before changing it.

```powershell
$dnsBackup = Get-DnsClientServerAddress |
    Select-Object InterfaceAlias, InterfaceIndex,
        AddressFamily, ServerAddresses

$dnsBackup |
    Export-Clixml -Path ".\dns-backup.xml"
```

**Restore DNS server configuration:**

```powershell
$dnsBackup = Import-Clixml -Path ".\dns-backup.xml"

foreach ($entry in $dnsBackup) {
    if ($entry.ServerAddresses.Count -gt 0) {
        Set-DnsClientServerAddress `
            -InterfaceIndex $entry.InterfaceIndex `
            -AddressFamily $entry.AddressFamily `
            -ServerAddresses $entry.ServerAddresses
    }
    else {
        Set-DnsClientServerAddress `
            -InterfaceIndex $entry.InterfaceIndex `
            -AddressFamily $entry.AddressFamily `
            -ResetServerAddresses
    }
}
```

This example restores DNS server addresses. It does not restore every DNS client setting.

# 🗁 Practical Example: Find Listening Ports

Generate a report showing local listening TCP ports and their associated processes.

```powershell
$report = foreach ($connection in Get-NetTCPConnection -State Listen) {
    $process = Get-Process `
        -Id $connection.OwningProcess `
        -ErrorAction SilentlyContinue

    [PSCustomObject]@{
        LocalAddress = $connection.LocalAddress
        LocalPort = $connection.LocalPort
        ProcessId = $connection.OwningProcess
        ProcessName = $process.ProcessName
    }
}

$report |
    Sort-Object LocalPort |
    Format-Table -AutoSize
```

# 🗁 Practical Example: Network Troubleshooting Script

Combine adapter, IP, gateway, DNS, and internet connectivity checks.

```powershell
$adapterName = "Ethernet"
$gatewayAddress = "192.168.1.1"
$externalAddress = "8.8.8.8"
$domainName = "google.com"

Write-Output "Network Troubleshooting Report"
Write-Output "=============================="

$adapter = Get-NetAdapter `
    -Name $adapterName `
    -ErrorAction SilentlyContinue

if (-not $adapter) {
    Write-Output "Adapter: Not found"
}
else {
    Write-Output "Adapter: $($adapter.Status)"
}

$ipConfiguration = Get-NetIPConfiguration `
    -InterfaceAlias $adapterName `
    -ErrorAction SilentlyContinue

if ($ipConfiguration.IPv4Address) {
    Write-Output "IP Address: $($ipConfiguration.IPv4Address.IPAddress -join ', ')"
}
else {
    Write-Output "IP Address: Not configured"
}

$gatewayTest = Test-Connection `
    -TargetName $gatewayAddress `
    -Count 2 `
    -Quiet

Write-Output "Gateway Connectivity: $gatewayTest"

$internetTest = Test-Connection `
    -TargetName $externalAddress `
    -Count 2 `
    -Quiet

Write-Output "External Connectivity: $internetTest"

try {
    Resolve-DnsName $domainName -ErrorAction Stop |
        Out-Null

    Write-Output "DNS Resolution: Successful"
}
catch {
    Write-Output "DNS Resolution: Failed"
}

$httpsTest = Test-NetConnection `
    -ComputerName $domainName `
    -Port 443 `
    -InformationLevel Quiet

Write-Output "HTTPS Connectivity: $httpsTest"
```

Replace the adapter and gateway values with the actual network configuration before running the script.

# 🗁 Network Command Reference

| Command | Purpose |
|---|---|
| `Get-NetAdapter` | Lists network adapters |
| `Enable-NetAdapter` | Enables an adapter |
| `Disable-NetAdapter` | Disables an adapter |
| `Get-NetIPConfiguration` | Retrieves IP configuration |
| `Get-NetIPInterface` | Retrieves interface configuration |
| `Get-NetIPAddress` | Retrieves IP addresses |
| `New-NetIPAddress` | Creates an IP address |
| `Remove-NetIPAddress` | Removes an IP address |
| `Set-NetIPInterface` | Changes IP interface settings |
| `Get-DnsClientServerAddress` | Retrieves DNS server configuration |
| `Set-DnsClientServerAddress` | Configures DNS servers |
| `Clear-DnsClientCache` | Clears the DNS resolver cache |
| `Resolve-DnsName` | Resolves DNS records |
| `Test-Connection` | Tests ICMP connectivity |
| `Test-NetConnection` | Tests network and TCP connectivity |
| `Get-NetTCPConnection` | Retrieves TCP connections |
| `Get-NetUDPEndpoint` | Retrieves UDP endpoints |
| `Get-NetRoute` | Retrieves routing information |
| `New-NetRoute` | Creates a network route |
| `Remove-NetRoute` | Removes a network route |
| `Get-NetNeighbor` | Retrieves neighbor information |
| `Get-NetAdapterStatistics` | Retrieves adapter statistics |
| `Get-NetConnectionProfile` | Retrieves network profiles |
| `Set-NetConnectionProfile` | Changes network profiles |
| `Get-NetFirewallProfile` | Retrieves firewall profiles |
| `Get-NetFirewallRule` | Retrieves firewall rules |
| `New-NetFirewallRule` | Creates a firewall rule |
| `Enable-NetFirewallRule` | Enables a firewall rule |
| `Disable-NetFirewallRule` | Disables a firewall rule |
| `Remove-NetFirewallRule` | Removes a firewall rule |

# 🗁 Common Networking Utilities

| Utility | Purpose |
|---|---|
| `ipconfig` | Displays and manages IP configuration |
| `ping` | Tests ICMP connectivity |
| `tracert` | Traces the network path |
| `pathping` | Combines route tracing and packet-loss analysis |
| `nslookup` | Queries DNS servers |
| `netstat` | Displays network connections and listening ports |
| `route` | Displays and modifies routing tables |
| `arp` | Displays and manages IPv4 neighbor entries |
| `hostname` | Displays the computer hostname |
| `getmac` | Displays MAC addresses |
| `netsh` | Configures various Windows networking features |

# 🗁 Best Practices

* Inspect network adapters before changing their configuration.
* Use `Get-NetIPConfiguration` to understand the current IP configuration.
* Verify subnet masks, gateways, and IP address conflicts before assigning static addresses.
* Prefer DHCP when network infrastructure is designed to provide automatic addressing.
* Document static IP assignments and DNS configuration.
* Use `Resolve-DnsName` for detailed DNS troubleshooting.
* Use `Test-NetConnection` to test specific TCP ports.
* Remember that ICMP connectivity tests can fail even when TCP services are available.
* Inspect TCP and UDP endpoints before troubleshooting port conflicts.
* Identify the process associated with a port before terminating it.
* Review routing information before changing routes or interface metrics.
* Use appropriate firewall profiles for the network trust level.
* Create narrowly scoped firewall rules rather than allowing unnecessary traffic.
* Back up configuration before making significant network changes.
* Use elevated privileges only when required.
* Avoid modifying the network adapter currently used by a remote administration session.
* Test scripts on non-production systems before deploying them.
* Handle errors and unavailable network resources gracefully.
* Record connectivity test results with timestamps for monitoring and auditing.

# 🗁 Related Topics

* [PowerShell Variables](./01-variables.md)
* [PowerShell Conditions](./02-conditions.md)
* [PowerShell Loops](./03-loops.md)
* [PowerShell Functions](./04-functions.md)
* [PowerShell Arrays and Hashtables](./05-arrays-and-hashtables.md)
* [PowerShell Files and Directories](./06-files-and-directories.md)
* [PowerShell Processes and Services](./07-processes-and-services.md)
* [PowerShell Registry](./09-registry.md)
* [PowerShell System Administration](./10-system-administration.md)
