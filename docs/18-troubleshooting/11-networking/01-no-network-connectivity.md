# No Network Connectivity

No network connectivity occurs when a computer, server, or other network-enabled device cannot communicate with other devices or networks.

The failure may affect the local network, a specific network segment, remote networks, or the internet. It can result from physical connection problems, incorrect IP configuration, DHCP failures, gateway issues, routing problems, DNS configuration, firewall restrictions, or network hardware failures.

Common symptoms include:

* No internet access.
* Network icon displays disconnected status.
* Ethernet connection shows an unidentified network.
* Wi-Fi is connected but websites cannot be accessed.
* Devices cannot communicate with other devices on the LAN.
* The computer cannot reach its default gateway.
* The computer receives an APIPA address such as `169.254.x.x`.
* Network requests fail or time out.
* Multiple users experience connectivity problems.
* Connectivity works after restarting the router or network adapter.
* Network connectivity frequently disconnects and reconnects.
* Some applications work while others cannot connect.

The objective is to identify where communication fails, determine the underlying cause, restore connectivity, and verify that the device can access the required network resources.

# 🗁 Understand Network Connectivity

A device needs several components to communicate successfully with other networks.

These typically include:

* A functioning network interface.
* A physical Ethernet or wireless connection.
* A valid IP address.
* A correct subnet configuration.
* A reachable default gateway when communicating outside the local subnet.
* Working DNS resolution when accessing hostnames.
* Appropriate routing and firewall permissions.
* An operational destination service.

A simplified communication path:

```mermaid
flowchart TD
    A["Client Device"] --> B["Network Interface"]
    B --> C["Ethernet or Wi-Fi"]
    C --> D["Switch or Access Point"]
    D --> E["Router / Default Gateway"]
    E --> F["Firewall"]
    F --> G["Remote Network"]
    G --> H["Destination Server"]
    H --> I["Application Service"]
```

A failure at any required stage can interrupt communication.

# 🗁 Step 1: Identify the Scope of the Problem

Before changing network settings, determine how widespread the problem is.

Check whether:

* Only one computer is affected.
* Multiple computers on the same switch are affected.
* All wireless devices are affected.
* Wired devices work but wireless devices do not.
* Only one VLAN or subnet is affected.
* The entire office network is unavailable.
* Local network resources work but internet access does not.
* Only one external website or application is inaccessible.

Use this comparison:

| Observation | Possible Problem Area |
|---|---|
| One device cannot connect | Local adapter, configuration, driver, or cable |
| Multiple devices on one switch cannot connect | Switch, uplink, VLAN, or power |
| Wi-Fi devices fail but Ethernet works | Wireless access point or WLAN configuration |
| Ethernet works but Wi-Fi fails | Wireless adapter, authentication, or access point |
| Local network works but internet fails | Gateway, firewall, ISP, or upstream routing |
| All network devices are disconnected | Router, switch, power, or ISP |
| Only one application fails | Application, destination service, proxy, or port filtering |

Do not restart shared network equipment immediately. First determine whether the problem is isolated to a device or affects the wider infrastructure.

# 🗁 Step 2: Check Physical Network Connectivity

For Ethernet connections, inspect:

* Ethernet cable condition.
* RJ45 connectors.
* Network interface link indicators.
* Switch port link indicators.
* Router or switch power.
* Cable connection at both ends.
* Wall socket and patch panel connections.
* Network adapter physical condition.

For Wi-Fi connections, inspect:

* Wireless adapter status.
* Wi-Fi enabled state.
* Access point availability.
* Wireless signal strength.
* SSID selection.
* Authentication status.
* Whether the device is connected to the correct wireless network.

On Windows, inspect network adapters:

```powershell
Get-NetAdapter
```

Check the interface status:

```powershell
Get-NetAdapter |
    Format-Table Name, InterfaceDescription, Status, LinkSpeed
```

On Linux:

```bash
ip link
```

Check interface statistics:

```bash
ip -s link
```

On macOS:

```bash
ifconfig
```

A disconnected Ethernet interface may indicate a cable, connector, switch port, adapter, or physical-layer problem.

For Wi-Fi, a connected wireless interface does not necessarily mean that the device has a valid IP address or internet connectivity.

# 🗁 Step 3: Check the Network Adapter

A disabled, malfunctioning, or incorrectly configured network adapter can prevent communication.

**Windows**

Display network adapters:

```powershell
Get-NetAdapter
```

Enable a disabled adapter:

```powershell
Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

Disable and re-enable an adapter when appropriate:

```powershell
Disable-NetAdapter -Name "Ethernet" -Confirm:$false

Enable-NetAdapter -Name "Ethernet" -Confirm:$false
```

Replace `Ethernet` with the actual adapter name.

**Linux**

Display interfaces:

```bash
ip link show
```

Enable an interface:

```bash
sudo ip link set enp3s0 up
```

Replace `enp3s0` with the actual interface name.

**macOS**

List network hardware:

```bash
networksetup -listallhardwareports
```

Inspect interface status:

```bash
ifconfig
```

If the adapter is missing or reports hardware errors, investigate its driver, device configuration, or physical condition.

# 🗁 Step 4: Verify IP Address Configuration

An incorrect IP address or subnet configuration can prevent communication.

**Windows**

Display complete IP configuration:

```powershell
ipconfig /all
```

Inspect:

* IPv4 address.
* Subnet mask.
* Default gateway.
* DHCP enabled status.
* DHCP server.
* DNS servers.
* Lease information.

**Linux**

Display IP addresses:

```bash
ip address
```

Display routing information:

```bash
ip route
```

**macOS**

Display IP configuration:

```bash
ifconfig
```

Inspect network service details:

```bash
networksetup -listallnetworkservices
```

Example of a valid private IPv4 configuration:

```text
IPv4 Address : 192.168.1.100
Subnet Mask  : 255.255.255.0
Gateway      : 192.168.1.1
DNS Server   : 192.168.1.1
```

The values above are illustrative. Actual network settings depend on the local subnet and network design.

Common configuration problems include:

* Missing IP address.
* Incorrect subnet mask.
* Incorrect default gateway.
* Duplicate IP address.
* Incorrect static IP configuration.
* Invalid DNS server.
* IP address from the wrong subnet.

# 🗁 Step 5: Identify APIPA Addresses

An IPv4 address in the `169.254.0.0/16` range is commonly assigned through Automatic Private IP Addressing (APIPA) when a Windows device cannot obtain an IPv4 address from DHCP.

Example:

```text
IPv4 Address: 169.254.25.10
Subnet Mask: 255.255.0.0
```

This usually indicates that DHCP address assignment failed.

Possible causes:

* DHCP server unavailable.
* DHCP scope exhausted.
* Network cable disconnected.
* Wireless authentication failure.
* Incorrect VLAN assignment.
* DHCP requests blocked by a firewall or relay configuration.
* Switch or access point problem.

Check the DHCP configuration:

```powershell
ipconfig /all
```

If DHCP is enabled, attempt to renew the address:

```powershell
ipconfig /release
ipconfig /renew
```

On Linux, inspect the active network manager:

```bash
systemctl status NetworkManager
```

If using NetworkManager, inspect connection status:

```bash
nmcli device status
```

An APIPA address is a useful diagnostic clue, but verify the DHCP server and network path before assuming the server itself is faulty.

# 🗁 Step 6: Check DHCP Availability

Dynamic Host Configuration Protocol (DHCP) automatically assigns network configuration to clients.

A DHCP server typically provides:

* IP address.
* Subnet mask.
* Default gateway.
* DNS server addresses.
* Lease duration.
* Other network-specific options.

The basic DHCP exchange is known as DORA:

1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

```mermaid
sequenceDiagram
    participant C as DHCP Client
    participant S as DHCP Server

    C->>S: DHCP Discover
    S-->>C: DHCP Offer
    C->>S: DHCP Request
    S-->>C: DHCP Acknowledgment
    Note over C: Client configures assigned IP address
```

Check whether the client is configured to use DHCP.

Windows:

```powershell
Get-NetIPConfiguration
```

Linux:

```bash
nmcli connection show --active
```

Inspect DHCP server availability and lease allocation from the router or DHCP server administration interface.

If multiple clients cannot obtain addresses, investigate:

* DHCP service status.
* DHCP scope utilization.
* Address pool exhaustion.
* VLAN configuration.
* DHCP relay configuration.
* Firewall rules.
* Network connectivity between clients and the DHCP server.

Avoid configuring arbitrary static IP addresses as a permanent workaround. A static address must be valid for the subnet and must not conflict with an existing lease or reserved address.

# 🗁 Step 7: Test the Loopback Interface

The loopback interface verifies that the local TCP/IP stack can communicate with itself.

Run:

```bash
ping 127.0.0.1
```

On Windows:

```powershell
ping 127.0.0.1
```

On macOS:

```bash
ping -c 4 127.0.0.1
```

Expected behavior is successful replies.

If loopback connectivity fails, investigate:

* Operating system network configuration.
* TCP/IP stack problems.
* Network-related system services.
* Local security software.
* System-level configuration corruption.

A successful loopback test only verifies local networking. It does not prove that the physical network adapter or external network is working.

# 🗁 Step 8: Test the Local IP Address

Identify the device's assigned IP address.

For example:

```text
192.168.1.100
```

Test the address:

```bash
ping -c 4 192.168.1.100
```

On Windows:

```powershell
ping 192.168.1.100
```

A successful test indicates that the local IP stack responds to the address.

If the test fails, check:

* Whether the address is assigned to the expected interface.
* Whether the interface is enabled.
* Whether local firewall rules affect ICMP.
* Whether the IP configuration is valid.

Some operating systems may not respond to ping under certain configurations. A failed local ping alone is not sufficient to establish a network adapter failure.

# 🗁 Step 9: Test Default Gateway Connectivity

The default gateway provides a route to networks outside the local subnet.

Identify the gateway:

Windows:

```powershell
ipconfig
```

Linux:

```bash
ip route
```

Example:

```text
default via 192.168.1.1 dev enp3s0
```

Test the gateway:

```bash
ping -c 4 192.168.1.1
```

On Windows:

```powershell
ping 192.168.1.1
```

If the gateway is unreachable, investigate:

* Incorrect gateway address.
* Incorrect subnet mask.
* Disconnected cable.
* Wireless access point problems.
* Switch port configuration.
* VLAN mismatch.
* Router interface status.
* Local firewall or security policies.

Check the ARP or neighbor table:

```bash
ip neigh
```

Windows:

```powershell
arp -a
```

An incomplete or failed neighbor entry can indicate that the device cannot resolve the gateway's link-layer address. However, proxy ARP, VLAN design, and other network configurations can affect this behavior.

# 🗁 Step 10: Test External IP Connectivity

If the local gateway responds, test an external IP address.

For example:

```bash
ping -c 4 8.8.8.8
```

On Windows:

```powershell
ping 8.8.8.8
```

If the test succeeds but websites cannot be accessed, investigate DNS resolution and application connectivity.

If it fails, investigate:

* Default route configuration.
* Router internet connectivity.
* Firewall rules.
* NAT configuration.
* ISP connectivity.
* Upstream routing.
* ICMP filtering.

Do not conclude that internet connectivity is unavailable solely because an external ping fails. Some networks block ICMP.

Test an application-layer connection:

```bash
curl -I --connect-timeout 10 https://example.com
```

This provides a more useful indication of HTTPS connectivity.

# 🗁 Step 11: Check DNS Resolution

DNS translates domain names into IP addresses.

Test a hostname:

```bash
nslookup example.com
```

Linux and macOS:

```bash
dig example.com
```

On Windows, inspect DNS configuration:

```powershell
ipconfig /all
```

A useful diagnostic comparison is:

* External IP connectivity works.
* Hostname resolution fails.
* Applications cannot access websites by domain name.

This pattern suggests a DNS-related problem.

Inspect DNS configuration and test the configured resolver.

For example:

```bash
dig @8.8.8.8 example.com
```

On Windows:

```powershell
nslookup example.com 8.8.8.8
```

Only use an alternative DNS resolver when permitted by the network's security and administration policies.

If DNS resolution fails, investigate:

* Incorrect DNS server.
* DNS server unavailable.
* DNS service failure.
* Firewall restrictions.
* VPN DNS configuration.
* Incorrect search domains.
* DNS forwarding or conditional forwarding problems.

# 🗁 Step 12: Inspect the Routing Table

Routing determines how packets travel toward their destinations.

Windows:

```powershell
route print
```

Linux:

```bash
ip route
```

macOS:

```bash
netstat -rn
```

A typical Linux routing table may contain:

```text
default via 192.168.1.1 dev enp3s0
192.168.1.0/24 dev enp3s0 proto kernel scope link
```

Inspect:

* Default route.
* Destination network.
* Gateway.
* Interface.
* Route metric.
* Multiple competing routes.

Test the route selected for a destination:

```bash
ip route get 8.8.8.8
```

On Windows:

```powershell
Find-NetRoute -RemoteIPAddress 8.8.8.8
```

Incorrect or missing routes can prevent a device from reaching remote networks even when its local interface is operational.

# 🗁 Step 13: Check Firewall Rules

Firewalls control network traffic according to configured security policies.

A firewall may block:

* ICMP traffic.
* DNS requests.
* TCP connections.
* UDP traffic.
* Specific destination addresses.
* Specific network interfaces.
* Application traffic.

On Windows, inspect firewall profiles:

```powershell
Get-NetFirewallProfile
```

Display firewall rules:

```powershell
Get-NetFirewallRule -Enabled True
```

On Ubuntu using UFW:

```bash
sudo ufw status verbose
```

Inspect nftables rules:

```bash
sudo nft list ruleset
```

Inspect iptables rules where applicable:

```bash
sudo iptables -L -n -v
```

Check firewall logs and network security policies when a connection is blocked.

Do not disable the firewall as a routine troubleshooting step. Identify the blocked traffic and apply a narrowly scoped rule when authorization is available.

# 🗁 Step 14: Inspect Network Manager Services

Network management services are responsible for configuring and maintaining network interfaces.

**Ubuntu and other NetworkManager-based Linux systems**

Check service status:

```bash
systemctl status NetworkManager
```

Restart the service if a service failure has been identified:

```bash
sudo systemctl restart NetworkManager
```

Inspect device status:

```bash
nmcli device status
```

Inspect active connections:

```bash
nmcli connection show --active
```

**Windows**

Check network-related services:

```powershell
Get-Service |
    Where-Object {
        $_.Name -match "Dhcp|Dnscache|NlaSvc"
    }
```

Relevant services include:

* DHCP Client.
* DNS Client.
* Network Location Awareness.

**macOS**

Inspect network service configuration:

```bash
networksetup -listallnetworkservices
```

Restarting network services can temporarily interrupt active connections. Perform this action only when appropriate and with awareness of the affected services.

# 🗁 Step 15: Check Network Adapter Drivers

Incorrect, missing, or outdated network drivers can cause connectivity problems.

Common symptoms include:

* Adapter not detected.
* Random disconnections.
* Link speed problems.
* Wireless networks not appearing.
* Device errors after an operating system update.
* Connectivity failure after a driver update.

**Windows**

Open Device Manager:

```powershell
devmgmt.msc
```

Expand Network adapters.

Inspect:

* Device status.
* Driver version.
* Driver provider.
* Device error codes.
* Hardware changes.

PowerShell:

```powershell
Get-NetAdapter |
    Format-List Name, InterfaceDescription, Status, DriverInformation
```

Update or reinstall the driver using the device manufacturer's supported package.

**Linux**

Identify the network hardware:

```bash
lspci -nnk | grep -A3 -i network
```

For USB network adapters:

```bash
lsusb
```

Inspect kernel messages:

```bash
sudo dmesg | grep -iE 'network|ethernet|wifi|firmware'
```

**macOS**

Check system information for network hardware and driver-related issues:

```bash
system_profiler SPNetworkDataType
```

For supported Apple hardware, install operating system updates and manufacturer-provided firmware or software updates where applicable.

# 🗁 Step 16: Inspect Ethernet Cable and Switch Port

A damaged Ethernet cable or faulty switch port may interrupt connectivity.

Check:

* Cable category and condition.
* Connector pins.
* Cable seating.
* Switch port status.
* Negotiated link speed.
* Duplex configuration.
* Port errors.
* VLAN assignment.

On Linux:

```bash
sudo ethtool enp3s0
```

Inspect interface counters:

```bash
ip -s link show enp3s0
```

On Windows:

```powershell
Get-NetAdapter |
    Format-Table Name, Status, LinkSpeed
```

If available, test with:

* A known-good Ethernet cable.
* Another switch port.
* Another network adapter.
* A different wall outlet.

If changing the cable or switch port resolves the issue, inspect the original component for physical damage or configuration problems.

For a damaged built-in Ethernet port, a compatible USB-to-Ethernet adapter can provide an alternative network interface. Verify operating system and driver compatibility before deployment.

# 🗁 Step 17: Inspect Wi-Fi Connectivity

For wireless devices, verify that the client is connected to the correct access point and wireless network.

Check:

* Wi-Fi is enabled.
* Correct SSID is selected.
* Authentication succeeds.
* Signal strength is sufficient.
* Wireless adapter is operational.
* Access point is online.
* DHCP assignment succeeds.
* Wireless client isolation is not preventing required communication.

**Windows**

Display available wireless networks:

```powershell
netsh wlan show networks
```

Inspect the current wireless connection:

```powershell
netsh wlan show interfaces
```

Display saved wireless profiles:

```powershell
netsh wlan show profiles
```

**Linux**

Display wireless devices:

```bash
nmcli device status
```

Inspect available wireless networks:

```bash
nmcli device wifi list
```

Inspect active connections:

```bash
nmcli connection show --active
```

**macOS**

Display available wireless networks:

```bash
networksetup -listallhardwareports
```

Inspect wireless diagnostics through the Wireless Diagnostics application when necessary.

If Wi-Fi is connected but internet access is unavailable, continue testing IP configuration, gateway connectivity, DNS, and application access.

# 🗁 Step 18: Check Router and Switch Status

Network infrastructure devices can cause connectivity failures when they are offline, misconfigured, overloaded, or experiencing hardware problems.

Inspect router and switch status:

* Power and hardware indicators.
* Interface status.
* Uplink connectivity.
* VLAN configuration.
* DHCP services.
* Routing configuration.
* NAT configuration.
* Firewall policies.
* Interface errors.
* CPU and memory utilization.
* System logs.

For managed switches, inspect:

* Port state.
* Port security.
* VLAN membership.
* Trunk configuration.
* Spanning Tree Protocol status.
* MAC address table.
* Interface error counters.

For routers, inspect:

* WAN interface status.
* Default route.
* ISP connection.
* NAT rules.
* DHCP service.
* Firewall policies.
* Routing table.

If multiple devices lose connectivity simultaneously, investigate shared network infrastructure before changing individual client configurations.

# 🗁 Step 19: Check Internet Service Provider Connectivity

If local network connectivity works but external access fails, investigate the upstream internet connection.

Check:

* Router WAN interface.
* Modem or ONT status.
* ISP authentication.
* Optical signal or DSL synchronization where applicable.
* WAN IP assignment.
* ISP gateway reachability.
* Upstream DNS configuration.
* ISP outage notifications.

Inspect the router's WAN status page.

If the WAN interface has no valid address or the modem/ONT reports a connection failure, contact the ISP with the collected diagnostic information.

Do not reset the router to factory defaults without preserving the required ISP credentials and network configuration.

# 🗁 Step 20: Capture Network Traffic

When ordinary diagnostics do not identify the problem, packet capture can reveal where communication is failing.

**Linux**

Capture traffic on an interface:

```bash
sudo tcpdump -i enp3s0
```

Capture ICMP traffic:

```bash
sudo tcpdump -i enp3s0 icmp
```

Capture DHCP traffic:

```bash
sudo tcpdump -i enp3s0 'udp port 67 or udp port 68'
```

Capture DNS traffic:

```bash
sudo tcpdump -i enp3s0 port 53
```

Capture traffic to or from a specific host:

```bash
sudo tcpdump -i enp3s0 host 192.168.1.1
```

Save packets to a file:

```bash
sudo tcpdump -i enp3s0 -w network-capture.pcap
```

Open the capture file in Wireshark.

Look for:

* Missing DHCP responses.
* ARP resolution failures.
* Repeated TCP retransmissions.
* ICMP unreachable messages.
* DNS query failures.
* TCP connection resets.
* Unexpected packet drops.

Packet captures can contain sensitive information. Store and share them according to organizational security policies.

# 🗁 Step 21: Reset Network Configuration When Necessary

If the configuration is corrupted or incorrect, reset the relevant network settings after recording the existing configuration.

**Windows**

Reset Winsock:

```powershell
netsh winsock reset
```

Reset TCP/IP:

```powershell
netsh int ip reset
```

Flush the DNS resolver cache:

```powershell
ipconfig /flushdns
```

Renew DHCP configuration:

```powershell
ipconfig /release
ipconfig /renew
```

A restart may be required after resetting Winsock or TCP/IP.

**Ubuntu**

Restart NetworkManager:

```bash
sudo systemctl restart NetworkManager
```

Reconnect a specific NetworkManager connection:

```bash
nmcli connection down "Wired connection 1"
nmcli connection up "Wired connection 1"
```

Replace the connection name with the actual configured profile.

**macOS**

Renew the DHCP lease:

```bash
sudo ipconfig set en0 DHCP
```

Replace `en0` with the correct interface.

Network resets can remove or change custom configurations. Preserve static IP addresses, DNS settings, VPN profiles, and other required configuration before applying them.

# 🗁 Step 22: Verify Network Connectivity

After applying the correction, repeat the original diagnostic tests.

Check:

1. Network interface status.
2. IP address assignment.
3. Subnet mask.
4. Default gateway.
5. Local network connectivity.
6. External IP connectivity.
7. DNS resolution.
8. Required TCP ports.
9. Application access.

Example:

```bash
ip address
ip route
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
dig example.com
curl -I --connect-timeout 10 https://example.com
```

On Windows:

```powershell
ipconfig /all
ping 192.168.1.1
ping 8.8.8.8
nslookup example.com
Test-NetConnection example.com -Port 443
```

Confirm that the affected device can access the network resources required for normal operation.

# 🗁 Common Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| Network cable disconnected | Loose or damaged cable | Reconnect or replace the cable |
| Wi-Fi disconnected | Adapter disabled or authentication failure | Enable adapter and reconnect |
| APIPA address assigned | DHCP failure | Inspect DHCP server and network path |
| Incorrect IP address | Invalid static configuration | Correct the IP settings |
| Duplicate IP address | Address conflict | Assign a unique valid address |
| Gateway unreachable | Incorrect gateway, VLAN, or physical connection | Inspect local network and gateway configuration |
| External IP unreachable | Routing or upstream failure | Inspect router, firewall, and ISP |
| Websites inaccessible | DNS failure | Inspect resolver configuration |
| Adapter missing | Driver or hardware problem | Inspect Device Manager or hardware |
| Random disconnections | Cable, port, signal, or driver problem | Inspect physical connection and adapter logs |
| Only one network segment fails | VLAN or routing problem | Inspect switch and router configuration |
| All devices lose connectivity | Shared infrastructure failure | Inspect router, switches, and ISP |
| Internet works but application fails | Application or port restriction | Test destination port and service |
| Connectivity returns after restart | Temporary service or hardware issue | Inspect logs and identify recurring cause |

# 🗁 Prevention and Best Practices

**Network infrastructure**

* Maintain reliable routers and switches.
* Monitor WAN and LAN interface status.
* Keep firmware updated.
* Maintain correct VLAN and routing configuration.
* Monitor DHCP scope utilization.
* Document IP address allocations.
* Maintain network configuration backups.

**Client devices**

* Use supported network drivers.
* Inspect Ethernet cables and connectors regularly.
* Avoid unnecessary static IP configuration.
* Keep network settings documented.
* Monitor adapter disconnections.
* Replace damaged network interfaces.

**Monitoring**

* Monitor gateway reachability.
* Track packet loss and latency.
* Monitor DHCP availability.
* Monitor DNS resolver health.
* Track WAN connectivity.
* Maintain network device logs.
* Configure appropriate alerts.

**Troubleshooting practices**

* Determine the scope before making changes.
* Test from the client toward the destination.
* Change one variable at a time.
* Record original network settings.
* Avoid unnecessary factory resets.
* Verify connectivity after every corrective action.
* Document recurring problems and their root causes.

# 🗁 Troubleshooting Checklist

Use this checklist when a device cannot access the network.

* [ ] Identify affected devices and network scope.
* [ ] Check Ethernet cable or Wi-Fi connection.
* [ ] Verify network interface status.
* [ ] Check adapter hardware and driver.
* [ ] Inspect IP address configuration.
* [ ] Check for APIPA addresses.
* [ ] Verify DHCP availability.
* [ ] Test loopback connectivity.
* [ ] Test local IP connectivity.
* [ ] Test default gateway connectivity.
* [ ] Inspect ARP or neighbor entries.
* [ ] Test external IP connectivity.
* [ ] Check DNS resolution.
* [ ] Inspect routing table.
* [ ] Review firewall rules.
* [ ] Check network management services.
* [ ] Inspect switch and router status.
* [ ] Check Wi-Fi signal and authentication.
* [ ] Inspect ISP connectivity.
* [ ] Capture network traffic if necessary.
* [ ] Apply the appropriate corrective action.
* [ ] Repeat all relevant connectivity tests.
* [ ] Verify access to required applications.
* [ ] Document the root cause and resolution.

# 🗁 Summary

No network connectivity can result from physical connection failures, adapter problems, DHCP issues, incorrect IP configuration, gateway failures, routing problems, DNS errors, firewall restrictions, or upstream service outages.

Start by identifying the scope of the incident and checking the physical connection. Then inspect the network adapter, IP configuration, DHCP assignment, gateway, routing table, and DNS resolution.

Use progressive connectivity tests to isolate the failing component. When necessary, inspect router and switch configurations or capture network traffic for deeper analysis.

After applying the correction, verify both network-layer connectivity and application access. Document the root cause and corrective action to make future incidents easier to diagnose.
