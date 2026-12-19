# DHCP Failure

DHCP (Dynamic Host Configuration Protocol) automatically assigns network configuration to devices when they connect to a network.

A DHCP server provides clients with essential network settings, including:

* IP address.
* Subnet mask or prefix length.
* Default gateway.
* DNS server addresses.
* Lease duration.
* DHCP-specific options such as domain name, NTP server, and PXE boot configuration.

When DHCP fails, a device may not receive valid network configuration. As a result, it may be unable to communicate with other devices, access internal services, or connect to the internet.

Common symptoms include:

* Device receives an automatic private IP address such as `169.254.x.x`.
* Device displays `No Internet` or `Unidentified Network`.
* Network interface has no IPv4 address.
* Device cannot obtain an IP address automatically.
* Network connection repeatedly disconnects and reconnects.
* DHCP lease renewal fails.
* Some devices connect successfully while others cannot.
* Devices receive incorrect gateway or DNS addresses.
* New devices cannot join the network.
* Wireless clients connect to an access point but cannot access network resources.
* DHCP server reports address pool exhaustion.
* Duplicate IP address conflicts occur.

DHCP failures can originate from client configuration, DHCP server availability, exhausted address pools, relay configuration, VLAN problems, firewall restrictions, or incorrect network infrastructure.

The goal is to identify where the DHCP exchange fails, restore correct address assignment, and verify that clients receive valid network configuration.

# 🗁 Understand DHCP Operation

DHCP uses a client-server model.

A typical IPv4 DHCP process follows four main stages, commonly known as DORA:

* Discover
* Offer
* Request
* Acknowledge

```mermaid
sequenceDiagram
    participant C as DHCP Client
    participant S as DHCP Server

    C->>S: DHCPDISCOVER
    S-->>C: DHCPOFFER
    C->>S: DHCPREQUEST
    S-->>C: DHCPACK

    Note over C,S: Client receives an IP address and network configuration
```

**DHCP Discover**

The client broadcasts a request to locate available DHCP servers.

**DHCP Offer**

A DHCP server offers an available IP address and configuration options.

**DHCP Request**

The client requests the offered address.

**DHCP Acknowledge**

The server confirms the lease and provides the final network configuration.

If any stage fails, the client may not receive a usable IP configuration.

# 🗁 DHCP Ports and Protocols

DHCP for IPv4 uses UDP.

| Component | UDP Port | Purpose |
|---|---:|---|
| DHCP Client | 68 | Receives DHCP server responses |
| DHCP Server | 67 | Receives DHCP client requests |

DHCP for IPv6 uses different ports:

| Component | UDP Port | Purpose |
|---|---:|---|
| DHCPv6 Client | 546 | Client communication |
| DHCPv6 Server or Relay | 547 | Server and relay communication |

DHCPv4 clients commonly begin communication using broadcast packets because they may not yet have an assigned IP address.

DHCP relay agents forward requests between different IP networks when clients and DHCP servers are located on separate subnets.

# 🗁 Common DHCP Failure Types

| Failure | Description | Possible Cause |
|---|---|---|
| No DHCP Offer | Client broadcasts Discover but receives no Offer | Server unavailable, relay failure, or filtering |
| DHCP Request Timeout | Client does not receive an acknowledgment | Server issue or network interruption |
| APIPA Address | Windows assigns an address in `169.254.0.0/16` | DHCP assignment failure |
| Address Pool Exhaustion | No available addresses remain in the scope | Insufficient pool capacity or stale leases |
| Incorrect IP Assignment | Client receives an unsuitable address | Incorrect scope or reservation |
| Incorrect Gateway | Client receives an invalid default gateway | Incorrect DHCP option |
| Incorrect DNS Server | Client receives unsuitable DNS addresses | Incorrect DHCP option |
| Duplicate IP Address | Multiple devices use the same address | Static assignment conflict or DHCP configuration problem |
| Lease Renewal Failure | Client cannot renew its current lease | Server unavailable or network change |
| DHCP Relay Failure | Requests cannot reach a remote DHCP server | Incorrect relay configuration |
| VLAN-Specific Failure | Clients in one VLAN cannot obtain addresses | Missing scope or relay configuration |
| DHCP Server Conflict | Multiple unauthorized servers provide addresses | Rogue DHCP server |

# 🗁 Step 1: Confirm the DHCP Problem

First, determine whether the affected device is using DHCP or a manually configured IP address.

Check the network interface configuration.

**Windows**

```powershell
ipconfig /all
```

Inspect the following fields:

```text
DHCP Enabled
IPv4 Address
Subnet Mask
Default Gateway
DHCP Server
Lease Obtained
Lease Expires
DNS Servers
```

**Linux**

Inspect interface addresses:

```bash
ip addr
```

Inspect routing configuration:

```bash
ip route
```

Inspect NetworkManager connection details:

```bash
nmcli device show
```

**macOS**

Inspect network interfaces:

```bash
ifconfig
```

Display the DHCP configuration for Wi-Fi:

```bash
ipconfig getpacket en0
```

The interface name may differ depending on the device and network configuration.

Determine whether:

* DHCP is enabled.
* The device has a valid IP address.
* The address belongs to the expected subnet.
* The default gateway is correct.
* A DHCP server is identified.
* The lease is valid.
* The device is connected to the intended VLAN or wireless network.

# 🗁 Step 2: Identify APIPA Addresses

Automatic Private IP Addressing (APIPA) allows a device to assign itself an IPv4 address when DHCP configuration is unavailable.

The APIPA address range is:

```text
169.254.0.0/16
```

Example:

```text
IPv4 Address: 169.254.24.105
Subnet Mask: 255.255.0.0
```

A Windows device commonly assigns an APIPA address when it cannot obtain an IPv4 configuration from a DHCP server.

An APIPA address generally indicates that DHCP configuration was not obtained. It does not identify the exact cause.

Possible causes:

* DHCP server unavailable.
* DHCP requests blocked.
* Network cable disconnected.
* Wireless network connectivity problem.
* Incorrect VLAN assignment.
* DHCP relay failure.
* DHCP address pool exhausted.
* DHCP server not configured for the client subnet.

An APIPA address can support limited communication with other compatible devices on the same link, but it does not provide normal routed network connectivity.

# 🗁 Step 3: Check Physical and Network Connectivity

Before investigating DHCP server configuration, verify that the client can communicate with the local network.

Check:

* Ethernet cable connection.
* Network adapter status.
* Switch port status.
* Wi-Fi association.
* Access point connectivity.
* Correct VLAN assignment.
* Link speed and duplex status.
* Network interface driver status.

**Windows**

```powershell
Get-NetAdapter
```

Inspect IP interface status:

```powershell
Get-NetIPInterface
```

**Linux**

```bash
ip link show
```

Check NetworkManager device status:

```bash
nmcli device status
```

**macOS**

```bash
networksetup -listallhardwareports
```

If the interface is disconnected, resolve the physical or wireless connectivity problem before investigating DHCP server behavior.

# 🗁 Step 4: Renew the DHCP Lease on Windows

Windows provides `ipconfig` commands for releasing and renewing DHCP leases.

Display the current configuration:

```powershell
ipconfig /all
```

Release the current DHCP lease:

```powershell
ipconfig /release
```

Request a new lease:

```powershell
ipconfig /renew
```

Renew a specific interface:

```powershell
ipconfig /renew "Ethernet"
```

Flush the DNS cache if name resolution remains affected after obtaining a valid lease:

```powershell
ipconfig /flushdns
```

Verify the updated configuration:

```powershell
ipconfig /all
```

Confirm that:

* The device receives an address from the expected subnet.
* The DHCP server address is correct.
* The default gateway is correct.
* DNS server addresses are correct.
* The lease expiration time is reasonable.

If renewal fails, inspect the error message and continue with DHCP server and network diagnostics.

# 🗁 Step 5: Renew the DHCP Lease on Linux

Linux DHCP behavior depends on the network management service.

Identify the active network manager first.

**NetworkManager**

Display active connections:

```bash
nmcli connection show --active
```

Reconnect a connection:

```bash
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

Replace the connection name with the actual configured connection.

Inspect the assigned IP address:

```bash
ip addr
```

Inspect routing:

```bash
ip route
```

**systemd-networkd**

Check service status:

```bash
systemctl status systemd-networkd
```

Inspect network configuration:

```bash
networkctl status
```

Restart the service only when appropriate:

```bash
sudo systemctl restart systemd-networkd
```

**dhclient**

If the system uses ISC DHCP client:

```bash
sudo dhclient -r
sudo dhclient
```

For a specific interface:

```bash
sudo dhclient -r eth0
sudo dhclient eth0
```

Replace `eth0` with the actual interface name.

Do not run multiple independent network managers against the same interface. Identify the active network management system before changing its configuration.

# 🗁 Step 6: Renew the DHCP Lease on macOS

macOS supports DHCP lease renewal through the network configuration interface.

Identify the network service:

```bash
networksetup -listallnetworkservices
```

Renew the DHCP lease for Wi-Fi:

```bash
sudo ipconfig set en0 DHCP
```

Inspect the assigned address:

```bash
ipconfig getifaddr en0
```

Inspect the DHCP packet:

```bash
ipconfig getpacket en0
```

The interface name may differ. Confirm the correct interface before executing commands.

# 🗁 Step 7: Verify DHCP Server Availability

If multiple clients cannot obtain IP addresses, investigate the DHCP server.

For a Linux-based DHCP server, identify the DHCP service in use.

**ISC DHCP Server**

On Ubuntu and Debian:

```bash
sudo systemctl status isc-dhcp-server
```

Inspect service logs:

```bash
sudo journalctl -u isc-dhcp-server -n 100 --no-pager
```

Validate the configuration:

```bash
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
```

**Kea DHCP Server**

Check service status:

```bash
sudo systemctl status kea-dhcp4-server
```

Inspect logs:

```bash
sudo journalctl -u kea-dhcp4-server -n 100 --no-pager
```

Validate the configuration using the appropriate Kea configuration-checking command for the installed version.

**Windows Server DHCP**

Check the DHCP Server service:

```powershell
Get-Service -Name DHCPServer
```

Inspect recent DHCP Server events:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-DHCP-Server/Operational" -MaxEvents 50
```

If the service is stopped or malfunctioning, investigate the service logs, configuration, server resources, and network connectivity before restarting it.

# 🗁 Step 8: Inspect the DHCP Scope

A DHCP scope defines the range of addresses that a server can lease to clients on a particular subnet.

Example:

```text
Network:       192.168.10.0/24
Subnet Mask:   255.255.255.0
Start Address: 192.168.10.100
End Address:   192.168.10.200
Gateway:       192.168.10.1
DNS Server:    192.168.10.10
```

Verify:

* Network address.
* Subnet mask.
* Starting and ending IP addresses.
* Excluded address ranges.
* Reserved addresses.
* Lease duration.
* Scope activation status.
* Scope utilization.
* Gateway configuration.
* DNS configuration.

A DHCP scope must match the subnet where the clients are connected.

For example, a client in `192.168.20.0/24` should not receive an address from an unrelated `192.168.10.0/24` scope unless the network design explicitly supports that configuration.

# 🗁 Step 9: Check DHCP Address Pool Exhaustion

DHCP address pool exhaustion occurs when all available addresses in a scope are leased or otherwise unavailable for assignment.

Example:

```text
Scope Range: 192.168.10.100 - 192.168.10.200
Available Addresses: 0
```

Symptoms include:

* Existing clients continue working.
* New devices cannot obtain IP addresses.
* DHCP server logs show no available addresses.
* Devices receive APIPA addresses.
* DHCP requests do not receive an offer.

Inspect scope utilization.

**Windows Server**

```powershell
Get-DhcpServerv4Scope
```

Inspect scope statistics:

```powershell
Get-DhcpServerv4ScopeStatistics
```

Inspect active leases:

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.10.0
```

**Linux ISC DHCP**

Inspect the lease database:

```bash
sudo cat /var/lib/dhcp/dhcpd.leases
```

The exact lease-file location depends on the distribution and server configuration.

Possible solutions:

* Expand the address pool if the subnet has unused addresses.
* Reduce unnecessarily long lease durations where operationally appropriate.
* Remove obsolete reservations.
* Investigate devices holding multiple leases.
* Identify unauthorized static IP assignments.
* Correct abandoned or stale lease records through supported server administration procedures.
* Add another subnet or DHCP scope when network design permits.

Do not manually delete active lease records as a routine fix. Preserve lease database consistency.

# 🗁 Step 10: Inspect DHCP Reservations and Exclusions

DHCP reservations assign specific addresses to known clients based on identifiers such as MAC addresses or DHCP client identifiers.

Exclusions prevent DHCP from leasing particular addresses.

Verify:

* Reservation address.
* Client MAC address.
* Client identifier.
* Correct scope association.
* Excluded address ranges.
* Reservation conflicts.
* Static addresses outside the DHCP pool.

A reservation tied to an incorrect client identifier may prevent the intended device from receiving its expected address.

Example reservation:

```text
Client MAC: 00-11-22-33-44-55
Reserved IP: 192.168.10.150
Scope: 192.168.10.0/24
```

On Windows Server, inspect reservations:

```powershell
Get-DhcpServerv4Reservation -ScopeId 192.168.10.0
```

Inspect exclusions:

```powershell
Get-DhcpServerv4ExclusionRange -ScopeId 192.168.10.0
```

Correct the reservation or exclusion through the DHCP management interface or supported administrative commands.

# 🗁 Step 11: Verify DHCP Server Options

DHCP options provide additional network configuration to clients.

Common IPv4 DHCP options include:

| Option | Name | Purpose |
|---|---|---|
| 1 | Subnet Mask | Defines the client subnet |
| 3 | Router | Specifies the default gateway |
| 6 | DNS Servers | Specifies DNS resolver addresses |
| 15 | DNS Domain Name | Provides the DNS domain suffix |
| 42 | NTP Servers | Provides time synchronization servers |
| 51 | IP Address Lease Time | Defines lease duration |
| 54 | DHCP Server Identifier | Identifies the DHCP server |
| 66 | TFTP Server Name | Provides a TFTP server name |
| 67 | Bootfile Name | Specifies a network boot file |
| 119 | Domain Search | Provides DNS search domains |

Incorrect options can result in clients receiving an IP address but still being unable to communicate correctly.

For example:

```text
IP Address:     192.168.10.120
Subnet Mask:    255.255.255.0
Default Gateway: 192.168.20.1
DNS Server:     192.168.20.10
```

The gateway and DNS server may be incorrect for the client's subnet.

Inspect the effective options at:

* Server level.
* Scope level.
* Reservation level.
* Policy level, if supported.

Correct the option at the appropriate configuration level.

# 🗁 Step 12: Inspect DHCP Relay Configuration

A DHCP server may be located on a different subnet from its clients.

Routers and Layer 3 switches use DHCP relay agents to forward DHCP messages between these networks.

Without a correctly configured relay, broadcast DHCP requests may never reach the remote DHCP server.

Example:

```mermaid
flowchart TD
    A["Client VLAN 20"] --> B["Layer 3 Switch"]
    B --> C["DHCP Relay Agent"]
    C --> D["DHCP Server"]
    D --> C
    C --> B
    B --> A
```

Inspect:

* DHCP relay configuration.
* Relay destination address.
* Client VLAN interface.
* DHCP server reachability.
* Routing between relay and server.
* Firewall rules.
* Return routing.
* DHCP scope corresponding to the client subnet.

On Cisco IOS-style network devices, a relay configuration may use:

```text
interface vlan 20
 ip helper-address 192.168.10.10
```

The actual syntax depends on the network platform.

The DHCP server uses relay information, including the gateway address field, to identify the client's subnet and select the appropriate scope.

If the relay address is incorrect, the server may select the wrong scope or fail to provide a suitable address.

# 🗁 Step 13: Check VLAN Configuration

DHCP requests are broadcast within the client's Layer 2 broadcast domain.

A VLAN mismatch can prevent DHCP communication.

Inspect:

* Switch access VLAN.
* Trunk VLAN allowance.
* Native VLAN configuration.
* Wireless SSID-to-VLAN mapping.
* Layer 3 VLAN interface.
* DHCP relay configuration.
* DHCP scope for the VLAN subnet.

Example:

```text
VLAN 10: 192.168.10.0/24
VLAN 20: 192.168.20.0/24
VLAN 30: 192.168.30.0/24
```

Each routed client subnet generally requires an appropriate DHCP scope or an explicitly designed shared-scope arrangement.

If clients in VLAN 10 receive addresses correctly but clients in VLAN 20 do not, investigate VLAN 20's Layer 3 interface, relay configuration, and corresponding DHCP scope.

# 🗁 Step 14: Check for Rogue DHCP Servers

A rogue DHCP server is an unauthorized server that provides network configuration to clients.

It may distribute:

* Incorrect IP addresses.
* Invalid default gateways.
* Unauthorized DNS servers.
* Incorrect domain information.
* Unexpected network boot configuration.

A rogue server can cause intermittent connectivity because clients may receive offers from different servers.

Inspect the DHCP Server field:

**Windows**

```powershell
ipconfig /all
```

**Linux**

Inspect DHCP client logs and packet captures.

Use packet capture to identify the source of DHCP Offer messages.

Example:

```bash
sudo tcpdump -i any -nn -vvv 'udp port 67 or udp port 68'
```

Look for multiple DHCP servers responding to the same client.

On managed switches, enable DHCP snooping where supported.

DHCP snooping can distinguish trusted DHCP server-facing ports from untrusted client-facing ports.

Verify the switch configuration carefully before enabling enforcement, because incorrect trusted-port configuration can block legitimate DHCP responses.

# 🗁 Step 15: Investigate DHCP Lease Renewal Problems

DHCP clients do not obtain a new address every time they communicate.

They normally renew an existing lease according to DHCP lease timers.

For DHCPv4, common timers are:

* T1: Renewal time, commonly 50% of the lease duration.
* T2: Rebinding time, commonly 87.5% of the lease duration.
* Lease expiration: The point when the client can no longer use the leased address without renewal.

```mermaid
flowchart TD
    A["Client Receives DHCP Lease"] --> B["T1 Renewal Time"]
    B --> C{"Original DHCP Server Responds?"}
    C -->|Yes| D["Lease Renewed"]
    C -->|No| E["T2 Rebinding Time"]
    E --> F{"Any DHCP Server Responds?"}
    F -->|Yes| D
    F -->|No| G["Lease Expires"]
    G --> H["Client Must Obtain Valid Configuration"]
```

Investigate:

* DHCP server availability.
* Network interruptions.
* Client movement between VLANs.
* VPN or wireless roaming behavior.
* DHCP server failover state.
* Lease duration.
* Firewall restrictions.
* Relay configuration.

A client moving to a different subnet may need a new lease appropriate for that subnet.

# 🗁 Step 16: Check DHCP Failover and High Availability

Enterprise environments may use DHCP failover to maintain address assignment when one DHCP server becomes unavailable.

Common designs include:

* Load balancing.
* Hot standby.
* Server redundancy using vendor-specific mechanisms.

Investigate:

* Failover partner availability.
* Failover relationship state.
* Replication status.
* Shared scope configuration.
* Lease synchronization.
* Communication between DHCP servers.
* Network reachability.

On Windows Server, inspect failover relationships:

```powershell
Get-DhcpServerv4Failover
```

Inspect the failover relationship:

```powershell
Get-DhcpServerv4Failover -Name "DHCP-Failover"
```

Use the actual relationship name.

Do not assume that installing two DHCP servers automatically provides safe redundancy. Their scope and failover configuration must be designed to avoid conflicting address assignments.

# 🗁 Step 17: Inspect DHCP Server Logs

Logs provide evidence about DHCP requests, leases, server failures, and address allocation.

**Windows Server**

Inspect DHCP Server operational events:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-DHCP-Server/Operational" -MaxEvents 100
```

Check the DHCP audit log directory:

```text
C:\Windows\System32\dhcp\
```

Common audit log filenames include:

```text
DhcpSrvLog-Mon.log
DhcpSrvLog-Tue.log
DhcpSrvLog-Wed.log
```

The actual filenames depend on the day and server configuration.

**Linux ISC DHCP**

Inspect service logs:

```bash
sudo journalctl -u isc-dhcp-server -n 100 --no-pager
```

Inspect system logs:

```bash
sudo journalctl -n 200 --no-pager
```

Look for messages indicating:

* DHCPDISCOVER received.
* DHCPOFFER sent.
* DHCPREQUEST received.
* DHCPACK sent.
* DHCPNAK sent.
* No free leases.
* Address conflict.
* Interface unavailable.
* Configuration error.

Correlate log timestamps with the affected client's connection attempts.

# 🗁 Step 18: Analyze DHCP Traffic with tcpdump

Packet capture helps identify which stage of the DHCP exchange is failing.

Capture DHCPv4 traffic:

```bash
sudo tcpdump -i any -nn -vvv 'udp port 67 or udp port 68'
```

Save the capture:

```bash
sudo tcpdump -i any -w dhcp-capture.pcap 'udp port 67 or udp port 68'
```

Inspect the capture using Wireshark.

Useful display filters:

```text
dhcp
```

Or:

```text
bootp
```

Depending on the Wireshark version, DHCP traffic may be identified under the BOOTP protocol display.

Inspect:

* Client MAC address.
* Transaction ID.
* DHCP message type.
* Requested IP address.
* Offered IP address.
* DHCP server identifier.
* Relay agent information.
* Lease time.
* Network configuration options.

Common packet observations:

| Packet Observation | Possible Cause |
|---|---|
| No DHCPDISCOVER | Client interface or DHCP client problem |
| Discover exists but no Offer | Server unavailable, relay issue, filtering, or exhausted pool |
| Offer exists but no Request | Client rejection, competing server, or client-side problem |
| Request exists but no ACK | Server policy, scope, reservation, or server failure |
| DHCPNAK received | Server rejects the requested configuration |
| Multiple Offers received | Multiple DHCP servers responding |
| Offer comes from unexpected server | Rogue or incorrectly configured DHCP server |
| DHCP exchange succeeds but connectivity fails | Incorrect gateway, DNS, routing, or VLAN configuration |

Packet capture should be performed at suitable points, such as the client interface, relay interface, and DHCP server interface, to identify where messages disappear.

# 🗁 Step 19: Check DHCP Firewall Rules

DHCP traffic may be blocked by host firewalls, network firewalls, ACLs, or security appliances.

For DHCPv4, verify that the required UDP traffic is permitted:

* Client to server: UDP destination port 67.
* Server to client: UDP destination port 68.
* Relay to server: UDP destination port 67.
* Server responses must be able to reach the relay or client through the appropriate network path.

Inspect:

* Host firewall rules.
* Switch ACLs.
* Router ACLs.
* Network security policies.
* DHCP relay filtering.
* DHCP snooping policies.
* Wireless client isolation.
* Security appliance policies.

A DHCP client without an address may initially use broadcast communication, so firewall policies must account for the DHCP bootstrap process.

Do not disable the firewall as a general troubleshooting method. Identify and correct the specific blocked traffic.

# 🗁 Step 20: Troubleshoot DHCP on Wireless Networks

Wireless clients can associate with an access point successfully while DHCP assignment fails.

This usually indicates that wireless association and IP configuration are functioning as separate stages, and the problem occurs after association.

Investigate:

* SSID configuration.
* SSID-to-VLAN mapping.
* Wireless client isolation.
* VLAN trunking to access points.
* DHCP relay configuration.
* DHCP scope availability.
* Access point uplink configuration.
* Captive portal behavior.
* Wireless controller policies.

Compare a working wireless client with an affected one.

Check whether both clients are assigned to the same SSID, VLAN, subnet, and DHCP scope.

If wired clients work but wireless clients do not, investigate the wireless network path rather than immediately changing the DHCP server.

# 🗁 Step 21: Troubleshoot DHCP in Docker and Virtual Machines

Virtual environments may have their own DHCP services or depend on external network infrastructure.

**Docker**

Docker bridge networks commonly provide container IP configuration through Docker's embedded networking mechanisms.

Inspect networks:

```bash
docker network ls
```

Inspect a specific network:

```bash
docker network inspect bridge
```

Inspect container network configuration:

```bash
docker inspect my-container
```

Investigate:

* Docker network configuration.
* Address pool conflicts.
* Host firewall rules.
* Bridge interfaces.
* Custom network settings.
* External network connectivity.

A container's inability to reach a service is not automatically a DHCP problem. Docker may assign addresses through its own networking system rather than an external DHCP server.

**Virtual Machines**

Inspect:

* Virtual switch configuration.
* Bridged versus NAT networking.
* Port group VLAN assignment.
* Hypervisor DHCP services.
* Virtual NIC connection state.
* External DHCP server reachability.

For bridged networking, the virtual machine generally depends on the physical network's DHCP service.

For NAT networking, the hypervisor may provide DHCP internally.

# 🗁 Step 22: Understand DHCPv6 Differences

DHCPv6 is used to provide IPv6 configuration.

Unlike DHCPv4, DHCPv6 does not provide the default gateway through a standard DHCPv6 option. IPv6 default gateway information is normally learned through Router Advertisements.

DHCPv6 can operate in two common modes:

**Stateful DHCPv6**

The DHCPv6 server assigns IPv6 addresses and can provide additional configuration.

**Stateless DHCPv6**

The client obtains its IPv6 address through Stateless Address Autoconfiguration (SLAAC), while DHCPv6 provides additional information such as DNS configuration.

Important Router Advertisement flags include:

* M flag: Indicates managed address configuration.
* O flag: Indicates other configuration information is available through DHCPv6.

Inspect IPv6 addresses:

```bash
ip -6 addr
```

Inspect IPv6 routes:

```bash
ip -6 route
```

Inspect DHCPv6 traffic:

```bash
sudo tcpdump -i any -nn 'udp port 546 or udp port 547'
```

When troubleshooting IPv6 configuration, investigate Router Advertisements, SLAAC, DHCPv6 server availability, relay configuration, and IPv6 firewall policies separately.

# 🗁 Step 23: Verify DHCP Configuration After Correction

After correcting the issue, obtain a fresh DHCP lease and inspect the resulting configuration.

**Windows**

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

Test gateway connectivity:

```powershell
ping 192.168.10.1
```

Inspect the route:

```powershell
route print
```

**Linux**

Reconnect using the active network manager:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect interface configuration:

```bash
ip addr
```

Inspect routing:

```bash
ip route
```

**macOS**

Renew DHCP:

```bash
sudo ipconfig set en0 DHCP
```

Inspect the assigned configuration:

```bash
ipconfig getpacket en0
```

Verify:

* DHCP lease is obtained.
* IP address belongs to the correct subnet.
* Subnet mask or prefix length is correct.
* Default gateway is correct.
* DNS server addresses are correct.
* Lease duration is appropriate.
* No duplicate IP address exists.
* Local gateway is reachable.
* DNS resolution works.
* Required internal and external services are accessible.

# 🗁 Common DHCP Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| Client receives APIPA address | DHCP server or network path unavailable | Inspect DHCP exchange and connectivity |
| DHCP server does not respond | Service stopped or requests blocked | Check service status, firewall, and routing |
| DHCP pool exhausted | All available addresses leased | Expand scope or investigate lease utilization |
| Incorrect gateway assigned | DHCP option 3 is incorrect | Correct router option |
| Incorrect DNS assigned | DHCP option 6 is incorrect | Correct DNS server option |
| Duplicate IP address | Static address conflicts or incorrect reservation | Correct address allocation |
| One VLAN cannot obtain addresses | Missing relay or scope | Inspect VLAN interface and relay |
| Wireless clients cannot obtain addresses | SSID VLAN or wireless network issue | Verify wireless-to-VLAN mapping |
| Lease renewal fails | Server unreachable or network changed | Inspect T1/T2 behavior and server logs |
| Multiple DHCP Offers | Rogue or unintended DHCP server | Identify and control unauthorized servers |
| DHCP server reports no free leases | Scope capacity exhausted | Review scope range and exclusions |
| Reservation does not work | Incorrect client identifier or MAC address | Correct reservation configuration |
| DHCP server works locally but not remotely | Relay or routing failure | Verify relay destination and return path |
| DHCP failover problem | Partner communication or synchronization issue | Inspect failover relationship |
| DHCPv6 configuration fails | Router Advertisement or DHCPv6 issue | Inspect IPv6 configuration and relay |

# 🗁 Prevention and Best Practices

**DHCP server management**

* Maintain reliable DHCP servers.
* Use DHCP failover or suitable redundancy.
* Monitor DHCP service availability.
* Monitor scope utilization.
* Maintain accurate scope definitions.
* Back up DHCP configuration and lease information.
* Validate configuration changes before deployment.

**Address management**

* Plan address pools carefully.
* Maintain documented reservations.
* Avoid overlapping address ranges.
* Use appropriate exclusions for infrastructure devices.
* Coordinate static IP assignments with DHCP administration.
* Monitor duplicate IP conflicts.
* Review lease duration according to network requirements.

**Network infrastructure**

* Configure DHCP relay correctly.
* Verify VLAN-to-scope mapping.
* Maintain correct Layer 3 interfaces.
* Monitor switch port and trunk configuration.
* Apply DHCP snooping where appropriate.
* Maintain correct firewall and ACL policies.
* Document authorized DHCP servers.

**Monitoring and security**

* Monitor DHCP logs.
* Alert on address pool exhaustion.
* Detect unauthorized DHCP servers.
* Monitor repeated DHCP request failures.
* Review DHCP failover status.
* Protect DHCP administration interfaces.
* Audit configuration changes.

# 🗁 Troubleshooting Checklist

Use this checklist when a client cannot obtain a valid IP address automatically.

* [ ] Confirm that DHCP is enabled on the client.
* [ ] Check physical or wireless connectivity.
* [ ] Inspect the client's current IP configuration.
* [ ] Identify APIPA or invalid IP addresses.
* [ ] Verify the correct network interface.
* [ ] Renew the DHCP lease.
* [ ] Confirm DHCP server availability.
* [ ] Inspect the DHCP scope.
* [ ] Check available address capacity.
* [ ] Verify reservations and exclusions.
* [ ] Validate gateway and DNS options.
* [ ] Check DHCP relay configuration.
* [ ] Verify VLAN assignment.
* [ ] Investigate unauthorized DHCP servers.
* [ ] Check lease renewal and expiration.
* [ ] Inspect DHCP failover status.
* [ ] Review DHCP server logs.
* [ ] Capture DHCP traffic when necessary.
* [ ] Check firewall and ACL policies.
* [ ] Verify wireless network configuration.
* [ ] Inspect Docker or virtual machine networking when applicable.
* [ ] Check DHCPv6 and Router Advertisement configuration when applicable.
* [ ] Obtain a fresh DHCP lease.
* [ ] Verify IP address, gateway, DNS, and connectivity.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

DHCP failure prevents clients from receiving valid network configuration automatically.

The most common causes include unavailable DHCP servers, exhausted address pools, incorrect scope options, VLAN mismatches, relay failures, firewall restrictions, and unauthorized DHCP servers.

Begin by inspecting the client's IP configuration and identifying whether it has received an APIPA address or another invalid configuration. Renew the lease, verify DHCP server availability, and inspect the relevant scope and network infrastructure.

For enterprise environments, investigate DHCP relay agents, VLANs, failover relationships, DHCP snooping, and server logs. Use packet captures to identify whether DHCP Discover, Offer, Request, and Acknowledgment messages are successfully exchanged.

After applying the corrective action, obtain a fresh lease and verify that the client receives the correct IP address, subnet, gateway, DNS servers, and lease information.
