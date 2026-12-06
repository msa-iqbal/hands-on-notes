# IP Address Problem

An IP address problem occurs when a device has an invalid, incorrect, duplicated, or unsuitable IP configuration that prevents normal network communication.

An IP address identifies a device on an IP network. Correct IP configuration is essential for communication between devices, access to network services, and internet connectivity.

Common IP address problems include:

* Incorrect IPv4 address.
* Incorrect subnet mask or prefix length.
* Duplicate IP address.
* IP address conflict between static and DHCP assignments.
* Automatic Private IP Addressing (APIPA).
* Incorrect default gateway.
* Incorrect network or subnet configuration.
* Invalid static IP configuration.
* Incorrect DHCP reservation.
* Overlapping IP address ranges.
* IPv6 address configuration problems.
* Incorrect routing caused by an unsuitable IP configuration.

Symptoms may include:

* Device cannot access the internet.
* Device cannot communicate with local network devices.
* Windows displays an IP address conflict notification.
* Network connectivity works intermittently.
* Device can communicate with some network segments but not others.
* Device receives an unexpected IP address.
* Device cannot reach its default gateway.
* Network services become inaccessible after changing IP settings.

The objective is to identify the incorrect IP configuration, determine its source, correct the addressing problem, and verify end-to-end connectivity.

# 🗁 Understand IPv4 Addressing

IPv4 addresses use 32 bits and are commonly represented as four decimal octets.

Example:

```text
192.168.10.100
```

An IPv4 address contains a network portion and a host portion. The subnet mask or prefix length determines how these portions are interpreted.

Example:

```text
IP Address:   192.168.10.100
Subnet Mask:  255.255.255.0
CIDR Prefix:  /24
Network:      192.168.10.0
Broadcast:    192.168.10.255
```

Devices in the same subnet can generally communicate directly at Layer 2, provided the network is correctly configured.

Communication with another subnet normally requires a router or Layer 3 gateway.

# 🗁 Understand IPv4 Address Categories

| Address Range | Category | Purpose |
|---|---|---|
| `10.0.0.0/8` | Private | Internal networks |
| `172.16.0.0/12` | Private | Internal networks |
| `192.168.0.0/16` | Private | Home and office networks |
| `169.254.0.0/16` | Link-local | Automatic local IPv4 addressing |
| `127.0.0.0/8` | Loopback | Local host communication |
| `100.64.0.0/10` | Shared address space | Carrier-grade NAT environments |
| `224.0.0.0/4` | Multicast | Group communication |
| `0.0.0.0` | Unspecified | Unspecified IPv4 address |

Public IPv4 addresses are globally routable when properly allocated and announced. Private IPv4 addresses are not directly routed across the public internet.

# 🗁 Common IP Address Problems

| Problem | Description | Possible Cause |
|---|---|---|
| Duplicate IP | Multiple devices use the same address | Static assignment conflict |
| APIPA Address | Device receives `169.254.x.x` | DHCP assignment failure |
| Invalid Subnet Mask | Incorrect network boundary | Misconfigured subnet mask |
| Incorrect Gateway | Wrong default router | Incorrect static or DHCP configuration |
| Wrong Network | Device belongs to an unintended subnet | Incorrect IP assignment |
| Address Conflict | Address is already in use | Duplicate assignment |
| Overlapping Subnets | Different network segments use overlapping ranges | Poor IP planning |
| Incorrect Static IP | Manually configured address is unsuitable | Configuration error |
| DHCP Reservation Conflict | Reserved address conflicts with another assignment | Incorrect reservation |
| Incorrect IPv6 Address | Invalid or unsuitable IPv6 configuration | SLAAC or DHCPv6 issue |
| Incorrect Prefix Length | IPv6 or IPv4 subnet boundary is wrong | Prefix configuration error |
| Multiple Default Gateways | Competing default routes | Incorrect interface configuration |

# 🗁 Step 1: Inspect the Current IP Configuration

Begin by collecting the current network configuration from the affected device.

**Windows**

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
* Physical address (MAC address).

For detailed interface information:

```powershell
Get-NetIPConfiguration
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

Inspect network interface details:

```bash
ip link show
```

**macOS**

Inspect network interfaces:

```bash
ifconfig
```

Display the current Wi-Fi IPv4 address:

```bash
ipconfig getifaddr en0
```

Inspect network service configuration:

```bash
networksetup -listallnetworkservices
```

Compare the actual configuration with the expected network addressing plan.

# 🗁 Step 2: Identify Invalid or Unexpected IP Addresses

Check whether the assigned IP address belongs to the expected subnet.

Example of a valid configuration:

```text
IP Address:      192.168.10.100
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
```

Example of a potentially incorrect configuration:

```text
IP Address:      192.168.20.100
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
```

In the second example, the IP address belongs to `192.168.20.0/24`, while the gateway belongs to `192.168.10.0/24`.

Unless a specific network design supports this arrangement, the device will not be able to reach its gateway directly.

Check:

* Is the IP address in the expected range?
* Is the subnet mask correct?
* Does the gateway belong to the local subnet?
* Is the address assigned to the correct VLAN?
* Is the address reserved for another device?
* Does the IP address conflict with an existing assignment?

# 🗁 Step 3: Identify APIPA Addresses

APIPA (Automatic Private IP Addressing) allows a device to assign itself a local IPv4 address when DHCP configuration cannot be obtained.

The APIPA range is:

```text
169.254.0.0/16
```

Example:

```text
IPv4 Address: 169.254.25.110
Subnet Mask:  255.255.0.0
```

An APIPA address commonly indicates a DHCP problem rather than an ordinary static IP configuration issue.

Possible causes:

* DHCP server unavailable.
* DHCP requests blocked.
* Network cable disconnected.
* Wireless connectivity problem.
* Incorrect VLAN assignment.
* DHCP relay failure.
* DHCP address pool exhausted.
* DHCP client service malfunction.

**Windows**

```powershell
ipconfig /all
```

If the interface has an APIPA address, investigate DHCP connectivity and renew the lease:

```powershell
ipconfig /release
ipconfig /renew
```

**Linux**

Inspect the current address:

```bash
ip addr
```

If the interface is managed by NetworkManager, reconnect the active connection:

```bash
nmcli connection show --active
```

```bash
sudo nmcli connection up "Wired connection 1"
```

Replace the connection name with the actual configured name.

For complete DHCP troubleshooting, refer to `03-dhcp-failure.md`.

# 🗁 Step 4: Detect Duplicate IP Addresses

A duplicate IP address occurs when two or more devices use the same IPv4 address on a network where the addresses are expected to be unique.

Example:

```text
Device A: 192.168.10.50
Device B: 192.168.10.50
```

Possible causes:

* Two devices configured with the same static IP.
* Static IP overlaps with the DHCP pool.
* Incorrect DHCP reservation.
* Restored virtual machine using an existing address.
* Cloned virtual machine with duplicated network configuration.
* Manually configured address assigned to another device.
* Multiple DHCP servers distributing overlapping addresses.

Symptoms include:

* Intermittent connectivity.
* Duplicate IP notifications.
* Unexpected ARP responses.
* Network communication reaching the wrong device.
* Connectivity changing when one device disconnects.

**Windows**

Inspect the ARP cache:

```powershell
arp -a
```

Inspect the local interface configuration:

```powershell
ipconfig /all
```

**Linux**

Inspect the neighbor table:

```bash
ip neigh
```

**macOS**

```bash
arp -a
```

The ARP cache maps IPv4 addresses to MAC addresses. If the same IP appears associated with different MAC addresses over time, investigate a possible conflict.

However, an ARP entry alone does not prove that a duplicate IP exists. Proxy ARP, virtual IPs, and legitimate network redundancy can produce multiple or changing observations.

# 🗁 Step 5: Find the Device Using a Duplicate IP

Use ARP inspection and network monitoring to identify the conflicting device.

On Linux, check whether an address is already in use:

```bash
sudo arping -D -I eth0 192.168.10.50
```

Replace:

* `eth0` with the actual interface.
* `192.168.10.50` with the address being investigated.

The `-D` option performs duplicate-address detection. Interpret the output according to the installed `arping` implementation.

On a network switch, inspect the MAC address table to locate the switch port associated with a conflicting MAC address.

For Cisco IOS-style devices:

```text
show mac address-table address 0011.2233.4455
```

The command syntax may vary by switch model and software version.

For managed network environments, correlate:

* IP address.
* MAC address.
* Switch port.
* VLAN.
* DHCP lease.
* DHCP reservation.
* Device hostname.

After identifying the conflicting device, correct its IP assignment.

# 🗁 Step 6: Check the Subnet Mask

A subnet mask determines which part of an IPv4 address represents the network and which part represents the host.

Common subnet masks:

| CIDR | Subnet Mask | Total Addresses |
|---|---|---:|
| `/8` | `255.0.0.0` | 16,777,216 |
| `/16` | `255.255.0.0` | 65,536 |
| `/24` | `255.255.255.0` | 256 |
| `/25` | `255.255.255.128` | 128 |
| `/26` | `255.255.255.192` | 64 |
| `/27` | `255.255.255.224` | 32 |
| `/28` | `255.255.255.240` | 16 |
| `/29` | `255.255.255.248` | 8 |
| `/30` | `255.255.255.252` | 4 |

The total address count includes network and broadcast addresses where applicable.

Example:

```text
IP Address:  192.168.10.100
Subnet Mask: 255.255.255.0
```

This device belongs to:

```text
Network: 192.168.10.0/24
```

If the subnet mask is incorrectly configured as `255.255.0.0`, the device may incorrectly consider other `192.168.x.x` addresses to be local.

This can cause devices to attempt direct Layer 2 communication instead of forwarding traffic through the router.

Correct the subnet mask according to the network design.

# 🗁 Step 7: Verify the Default Gateway

The default gateway forwards traffic to destinations outside the local subnet.

Example:

```text
IP Address:      192.168.10.100
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
```

Check whether the gateway is reachable.

**Windows**

```powershell
ping 192.168.10.1
```

**Linux**

```bash
ping -c 4 192.168.10.1
```

**macOS**

```bash
ping -c 4 192.168.10.1
```

Inspect the routing table.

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

An incorrect gateway may result in:

* Local network communication working.
* Remote network communication failing.
* Internet connectivity unavailable.
* Traffic being routed through an unintended network device.

Confirm the correct gateway address with the network administrator or documented addressing plan.

A failed ping does not necessarily prove that the gateway is unavailable. ICMP traffic may be filtered.

# 🗁 Step 8: Check Static IP Configuration

Manually configured IP addresses can cause conflicts when they overlap with DHCP-managed addresses or belong to the wrong subnet.

Before configuring a static IP, identify:

* Network address.
* Subnet mask.
* Available host addresses.
* Default gateway.
* DNS servers.
* Reserved addresses.
* DHCP pool range.
* VLAN assignment.

Example network:

```text
Network:       192.168.10.0/24
Gateway:       192.168.10.1
DHCP Pool:     192.168.10.100 - 192.168.10.200
Static Range:  192.168.10.10 - 192.168.10.50
```

A device assigned `192.168.10.25` may be suitable if that address is available and documented.

Avoid choosing a static address merely because it does not currently respond to ping. A powered-off device may still have a reserved or configured address.

Prefer DHCP reservations for centrally managed devices when appropriate.

# 🗁 Step 9: Configure an IPv4 Address on Windows

Use PowerShell to inspect available network interfaces:

```powershell
Get-NetAdapter
```

Inspect IP configuration:

```powershell
Get-NetIPConfiguration
```

Configure a static IPv4 address:

```powershell
New-NetIPAddress `
  -InterfaceAlias "Ethernet" `
  -IPAddress 192.168.10.50 `
  -PrefixLength 24 `
  -DefaultGateway 192.168.10.1
```

Configure DNS servers:

```powershell
Set-DnsClientServerAddress `
  -InterfaceAlias "Ethernet" `
  -ServerAddresses 192.168.10.10,192.168.10.11
```

Replace the interface name and addresses with values appropriate for the network.

If an existing IP configuration conflicts with the new configuration, inspect the current address and route before removing or replacing it.

To restore DHCP-based IPv4 addressing:

```powershell
Set-NetIPInterface `
  -InterfaceAlias "Ethernet" `
  -AddressFamily IPv4 `
  -Dhcp Enabled
```

Set DNS to automatic:

```powershell
Set-DnsClientServerAddress `
  -InterfaceAlias "Ethernet" `
  -ResetServerAddresses
```

Verify:

```powershell
ipconfig /all
```

# 🗁 Step 10: Configure an IPv4 Address on Linux

Linux IP configuration depends on the network management service.

For NetworkManager, identify the connection:

```bash
nmcli connection show
```

Configure a static IPv4 address:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.10.50/24 \
  ipv4.gateway 192.168.10.1 \
  ipv4.dns "192.168.10.10 192.168.10.11"
```

Apply the configuration:

```bash
sudo nmcli connection up "Wired connection 1"
```

Inspect the result:

```bash
ip addr
ip route
```

To restore DHCP:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method auto
```

Reconnect:

```bash
sudo nmcli connection up "Wired connection 1"
```

For systems managed by systemd-networkd or Netplan, configure the appropriate network configuration files instead of applying NetworkManager commands.

# 🗁 Step 11: Configure an IPv4 Address on macOS

Identify available network services:

```bash
networksetup -listallnetworkservices
```

Configure a static IP address for Ethernet:

```bash
sudo networksetup -setmanual "Ethernet" \
  192.168.10.50 \
  255.255.255.0 \
  192.168.10.1
```

Configure DNS servers:

```bash
sudo networksetup -setdnsservers "Ethernet" \
  192.168.10.10 \
  192.168.10.11
```

Restore DHCP:

```bash
sudo networksetup -setdhcp "Ethernet"
```

Restore automatic DNS configuration:

```bash
sudo networksetup -setdnsservers "Ethernet" empty
```

Verify the configuration:

```bash
ifconfig
```

The service name may differ depending on the Mac's network configuration.

# 🗁 Step 12: Check DHCP and Static IP Conflicts

A common addressing problem occurs when the DHCP pool overlaps with manually configured static addresses.

Example:

```text
DHCP Pool:
192.168.10.50 - 192.168.10.200

Static Device:
192.168.10.100
```

In this configuration, the DHCP server may lease `192.168.10.100` to another device while the statically configured device is already using it.

Possible solutions:

* Move static addresses outside the DHCP pool.
* Configure DHCP exclusions.
* Create DHCP reservations.
* Maintain a centralized IP address management record.
* Review existing leases before assigning addresses.

A well-planned network should have clearly documented address ranges for infrastructure, servers, clients, printers, and other devices.

# 🗁 Step 13: Detect Overlapping Subnets

Overlapping subnets occur when different network segments use address ranges that conflict with one another.

Example:

```text
Network A: 192.168.10.0/24
Network B: 192.168.10.128/25
```

Network B is contained within Network A, so the two ranges overlap.

Overlapping subnets can cause:

* Incorrect routing decisions.
* VPN connectivity problems.
* Ambiguous route selection.
* Duplicate address assignments.
* Inaccessible remote network resources.
* Difficulties connecting multiple sites.

Inspect routing tables on routers and endpoints.

Windows:

```powershell
route print
```

Linux:

```bash
ip route show
```

macOS:

```bash
netstat -rn
```

Correct the IP addressing plan and update affected routes, DHCP scopes, VLAN interfaces, and VPN configurations.

# 🗁 Step 14: Inspect ARP and Neighbor Resolution

ARP (Address Resolution Protocol) maps IPv4 addresses to MAC addresses on a local network.

IPv6 uses Neighbor Discovery Protocol (NDP) instead of ARP.

Inspect the IPv4 ARP cache:

**Windows**

```powershell
arp -a
```

**Linux**

```bash
ip neigh
```

**macOS**

```bash
arp -a
```

Example:

```text
Internet Address      Physical Address
192.168.10.1          00-11-22-33-44-55
192.168.10.50         00-AA-BB-CC-DD-EE
```

If an address is associated with an unexpected MAC address, investigate:

* Duplicate IP assignments.
* Proxy ARP.
* Virtual IP addresses.
* Router or firewall configuration.
* Incorrect VLAN membership.
* Stale neighbor entries.

Flush a specific neighbor entry when necessary.

Windows:

```powershell
arp -d 192.168.10.50
```

Linux:

```bash
sudo ip neigh del 192.168.10.50 dev eth0
```

Use the actual interface name.

A new ARP or neighbor resolution attempt will populate the cache again.

# 🗁 Step 15: Check Multiple Network Interfaces

Devices may have multiple active network interfaces, such as:

* Ethernet.
* Wi-Fi.
* VPN.
* VirtualBox host-only adapter.
* VMware virtual adapter.
* Docker bridge.
* Hyper-V virtual switch.
* USB Ethernet adapter.

Multiple interfaces can introduce competing routes or unexpected source IP selection.

**Windows**

```powershell
Get-NetAdapter
```

```powershell
Get-NetIPConfiguration
```

Inspect route metrics:

```powershell
Get-NetRoute -AddressFamily IPv4
```

**Linux**

```bash
ip addr
```

```bash
ip route
```

Inspect interface routing metrics and policy routing:

```bash
ip rule
```

**macOS**

```bash
networksetup -listallhardwareports
```

Inspect routing:

```bash
netstat -rn
```

Investigate whether:

* Two interfaces use overlapping subnets.
* Multiple default gateways are configured.
* VPN routes override local routes.
* Virtual interfaces have conflicting address ranges.
* Traffic exits through an unintended interface.

Do not disable an interface without checking whether applications, VPN connections, or virtual machines depend on it.

# 🗁 Step 16: Investigate IPv6 Address Problems

IPv6 uses 128-bit addresses and supports several address types.

Common IPv6 address categories:

| Address Range | Category | Purpose |
|---|---|---|
| `2000::/3` | Global Unicast | Globally routable IPv6 addressing |
| `fc00::/7` | Unique Local | Private internal IPv6 addressing |
| `fe80::/10` | Link-Local | Communication within a local link |
| `::1/128` | Loopback | Local host communication |
| `::/128` | Unspecified | Unspecified IPv6 address |
| `ff00::/8` | Multicast | IPv6 multicast communication |

Inspect IPv6 addresses:

**Windows**

```powershell
ipconfig /all
```

**Linux**

```bash
ip -6 addr
```

**macOS**

```bash
ifconfig
```

Inspect IPv6 routing:

**Windows**

```powershell
Get-NetRoute -AddressFamily IPv6
```

**Linux**

```bash
ip -6 route
```

**macOS**

```bash
netstat -rn -f inet6
```

Investigate:

* Incorrect IPv6 prefix.
* Missing Router Advertisements.
* Incorrect DHCPv6 configuration.
* Duplicate IPv6 addresses.
* Missing default route.
* Incorrect DNS configuration.
* IPv6 firewall restrictions.

A link-local address beginning with `fe80::` is normal on an IPv6-enabled interface. It does not, by itself, indicate a fault.

# 🗁 Step 17: Detect Duplicate IPv6 Addresses

IPv6 uses Duplicate Address Detection (DAD) to check whether an address is already in use on the local link before normal use.

Potential causes of IPv6 address conflicts include:

* Incorrect manual IPv6 configuration.
* Cloned virtual machines.
* Incorrect static address assignments.
* Network configuration errors.
* Faulty or unusual address management.

Inspect IPv6 neighbor information:

```bash
ip -6 neigh
```

On Windows:

```powershell
Get-NetNeighbor -AddressFamily IPv6
```

Inspect interface addresses and their status.

If an address is marked duplicate or DAD fails, identify the conflicting device or configuration before assigning a replacement address.

# 🗁 Step 18: Test Local and Remote Connectivity

After correcting the IP configuration, test connectivity in stages.

**Test 1: Loopback**

```bash
ping 127.0.0.1
```

This tests the local IPv4 stack.

**Test 2: Assigned IP Address**

```bash
ping 192.168.10.100
```

This tests local IP processing, although successful self-ping does not prove physical network connectivity.

**Test 3: Default Gateway**

```bash
ping 192.168.10.1
```

This tests local network communication with the gateway.

**Test 4: Remote IP Address**

```bash
ping 1.1.1.1
```

This tests connectivity to a remote IPv4 destination when ICMP is permitted.

**Test 5: DNS Resolution**

```bash
nslookup example.com
```

This checks name resolution.

Interpret the results:

| Test Result | Possible Problem |
|---|---|
| Loopback fails | Local TCP/IP stack problem |
| Gateway unreachable | Local subnet, VLAN, ARP, or gateway problem |
| Gateway works but remote IP fails | Routing, NAT, firewall, or upstream problem |
| Remote IP works but DNS fails | DNS configuration or resolver problem |
| All tests work | Basic IPv4 connectivity is functioning |

A failed ping is not conclusive because some devices and networks intentionally block ICMP.

# 🗁 Step 19: Capture IP Address and ARP Traffic

Packet capture can reveal address conflicts and incorrect network behavior.

**Linux**

Capture ARP traffic:

```bash
sudo tcpdump -i eth0 -nn arp
```

Capture IPv4 traffic:

```bash
sudo tcpdump -i eth0 -nn ip
```

Capture traffic for a specific IP address:

```bash
sudo tcpdump -i eth0 -nn host 192.168.10.50
```

Save a packet capture:

```bash
sudo tcpdump -i eth0 -w ip-address-capture.pcap
```

Useful Wireshark display filters:

```text
arp
```

```text
ip.addr == 192.168.10.50
```

```text
ip.src == 192.168.10.50
```

```text
ip.dst == 192.168.10.50
```

Inspect:

* Duplicate ARP announcements.
* ARP requests without replies.
* Unexpected source IP addresses.
* Incorrect subnet communication.
* Gratuitous ARP messages.
* Repeated address resolution.
* Unexpected gateway MAC addresses.

Gratuitous ARP can be used legitimately by systems to announce or validate address ownership, so interpret packet captures in the context of the network design.

# 🗁 Step 20: Check IP Address Problems in Virtual Machines

Virtual machines may receive incorrect or conflicting IP addresses because of hypervisor network configuration.

Common virtual network modes include:

| Mode | Description |
|---|---|
| Bridged | VM connects to the physical network |
| NAT | VM accesses external networks through host translation |
| Host-only | VM communicates with the host and selected virtual devices |
| Internal Network | VM communicates with devices on an isolated virtual network |

Investigate:

* Virtual NIC connection state.
* Bridged network adapter selection.
* Virtual switch configuration.
* DHCP service on virtual networks.
* Static IP conflicts.
* Overlapping virtual subnets.
* Cloned VM configuration.
* Duplicate MAC addresses.

Example VirtualBox inspection:

```bash
VBoxManage list hostonlyifs
```

Inspect virtual machines:

```bash
VBoxManage list vms
```

A VM using a host-only network cannot normally reach the internet unless additional routing or NAT is configured.

# 🗁 Step 21: Check IP Address Problems in Docker

Docker networks maintain their own IP address allocation.

Inspect Docker networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect bridge
```

Inspect a container:

```bash
docker inspect my-container
```

Check the container's assigned IP address:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-container
```

Investigate:

* Overlapping Docker address pools.
* Incorrect bridge network configuration.
* Duplicate custom network ranges.
* Host network conflicts.
* Incorrect container network attachment.
* VPN subnet overlap.
* Routing conflicts between Docker and physical networks.

Example:

```text
Physical Network: 192.168.10.0/24
Docker Network:   192.168.10.0/24
```

This overlap can create routing ambiguity.

Use a non-overlapping private subnet for Docker networks where possible.

# 🗁 Step 22: Understand IP Address Troubleshooting Flow

The following workflow helps isolate common IP configuration problems.

```mermaid
flowchart TD
    A["Start IP Address Troubleshooting"] --> B["Inspect Interface Configuration"]
    B --> C{"Valid IP Address?"}
    C -->|No| D{"APIPA Address?"}
    D -->|Yes| E["Investigate DHCP"]
    D -->|No| F["Correct IP Configuration"]
    C -->|Yes| G["Check Subnet Mask and Prefix"]
    G --> H{"Configuration Correct?"}
    H -->|No| F
    H -->|Yes| I["Check Duplicate Address"]
    I --> J{"Conflict Detected?"}
    J -->|Yes| K["Identify Conflicting Device"]
    K --> L["Correct Address Assignment"]
    J -->|No| M["Test Default Gateway"]
    F --> M
    L --> M
    M --> N{"Gateway Reachable?"}
    N -->|No| O["Inspect VLAN, ARP, and Gateway"]
    N -->|Yes| P["Test Remote Connectivity"]
    O --> P
    P --> Q{"Remote Connectivity Works?"}
    Q -->|No| R["Inspect Routing, NAT, and Firewall"]
    Q -->|Yes| S["Verify DNS and Applications"]
    R --> S
    S --> T["Document Root Cause and Resolution"]
```

# 🗁 Common IP Address Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| Device receives `169.254.x.x` | DHCP failure | Investigate DHCP server and network path |
| Duplicate IP notification | Another device uses the same address | Identify and correct conflicting assignment |
| Local network works but internet fails | Incorrect gateway | Verify default gateway |
| Gateway cannot be reached | Wrong subnet or VLAN | Correct addressing and VLAN configuration |
| Static IP does not work | Incorrect address or prefix | Verify the network addressing plan |
| DHCP address conflicts with static IP | Overlapping address ranges | Configure exclusions or reservations |
| Device communicates with wrong host | Duplicate IP or ARP issue | Inspect ARP mappings |
| Remote VPN network inaccessible | Overlapping subnets | Redesign address ranges or routing |
| IPv6 connectivity fails | Incorrect IPv6 route or prefix | Inspect Router Advertisements and IPv6 configuration |
| Multiple gateways cause unexpected traffic | Competing default routes | Correct route metrics and gateway settings |
| Docker container cannot reach external services | Overlapping container subnet | Configure a non-overlapping Docker network |
| VM cannot communicate with physical LAN | Incorrect virtual network mode | Verify bridged or NAT configuration |
| Network works intermittently | Duplicate address or unstable link | Inspect address ownership and interface behavior |

# 🗁 Prevention and Best Practices

**IP address management**

* Maintain a centralized IP address inventory.
* Document network ranges and subnet boundaries.
* Assign static addresses from reserved ranges.
* Avoid overlapping DHCP and static address assignments.
* Use DHCP reservations where appropriate.
* Document gateways, DNS servers, and VLAN associations.
* Review address allocation before adding new network segments.

**Network design**

* Use a consistent subnetting strategy.
* Avoid overlapping subnets across sites.
* Separate infrastructure and client address ranges where appropriate.
* Maintain clear VLAN-to-subnet mappings.
* Document default gateway addresses.
* Plan IPv6 addressing independently and consistently.

**Monitoring and security**

* Monitor duplicate IP notifications.
* Inspect DHCP lease utilization.
* Use IP address management tools.
* Monitor ARP and neighbor-table anomalies.
* Maintain switch MAC address records.
* Use DHCP snooping where supported.
* Restrict unauthorized static network configuration where operationally appropriate.
* Audit address and routing changes.

**Configuration management**

* Back up router and DHCP configurations.
* Maintain documented network baselines.
* Review changes before deployment.
* Verify IP assignments after network changes.
* Use consistent configuration templates.
* Record the root cause of recurring addressing problems.

# 🗁 Troubleshooting Checklist

Use this checklist when a device has an IP address problem.

* [ ] Inspect the current IP configuration.
* [ ] Confirm the correct network interface.
* [ ] Verify the assigned IPv4 address.
* [ ] Check for APIPA addresses.
* [ ] Verify the subnet mask or prefix length.
* [ ] Confirm the default gateway.
* [ ] Check whether the address belongs to the expected subnet.
* [ ] Inspect DHCP or static IP configuration.
* [ ] Investigate duplicate IP assignments.
* [ ] Inspect ARP and neighbor tables.
* [ ] Check DHCP reservations and exclusions.
* [ ] Verify the DHCP pool does not overlap with static addresses.
* [ ] Check VLAN assignment.
* [ ] Inspect routing tables.
* [ ] Investigate multiple active network interfaces.
* [ ] Check for overlapping subnets.
* [ ] Verify IPv6 address and route configuration.
* [ ] Investigate virtual machine or Docker network conflicts.
* [ ] Test gateway connectivity.
* [ ] Test remote IP connectivity.
* [ ] Test DNS resolution.
* [ ] Capture network traffic when necessary.
* [ ] Verify the corrected configuration.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

IP address problems can result from incorrect addressing, duplicate IP assignments, subnet mask errors, unsuitable gateways, DHCP conflicts, overlapping subnets, or IPv6 configuration failures.

Begin by inspecting the affected device's IP configuration. Verify the assigned address, subnet mask, gateway, and network interface. Investigate APIPA addresses and duplicate IP conflicts before changing network settings.

For enterprise networks, correlate IP addresses with DHCP leases, reservations, ARP tables, switch MAC address tables, VLANs, and routing configurations.

After correcting the problem, test local gateway connectivity, remote IP communication, and DNS resolution. Confirm that the device can access the intended network resources and document the final configuration.
