# Routing Problem

A routing problem occurs when network packets cannot reach their intended destinations because routers or hosts do not have a valid forwarding path, use an incorrect route, or fail to forward traffic correctly.

Routing is the process of selecting paths through interconnected networks. Routers examine destination IP addresses and consult their routing tables to determine the next hop or outgoing interface.

A routing problem can affect:

* Internet connectivity.
* Communication between VLANs.
* Communication between different subnets.
* Site-to-site VPN connections.
* Access to remote servers.
* Cloud network connectivity.
* Branch office connectivity.
* Application-to-application communication.
* Network failover and redundancy.
* Communication between containers and external networks.

For example, consider this network:

```text
Client A:       192.168.10.50/24
Gateway A:      192.168.10.1

Router A:
LAN:            192.168.10.1/24
WAN:            10.0.0.1/30

Router B:
WAN:            10.0.0.2/30
LAN:            192.168.20.1/24

Server B:       192.168.20.50/24
```

Client A needs to communicate with Server B.

The expected path is:

```mermaid
flowchart LR
    A["Client A<br/>192.168.10.50"] --> B["Router A<br/>192.168.10.1"]
    B --> C["Transit Network<br/>10.0.0.0/30"]
    C --> D["Router B<br/>10.0.0.2"]
    D --> E["Server B<br/>192.168.20.50"]
```

If Router A does not know how to reach `192.168.20.0/24`, it may send the packet to an incorrect next hop or discard it.

Even when the forward path works, communication can fail if Server B or Router B does not have a valid return route to `192.168.10.0/24`.

The objective of routing troubleshooting is to identify the incorrect or missing forwarding information, restore a valid bidirectional path, and verify that traffic reaches its destination.

# 🗁 Understand How Routing Works

A router forwards packets using its routing table.

A routing table contains information such as:

* Destination network.
* Prefix length or subnet mask.
* Next-hop address.
* Outgoing interface.
* Route metric.
* Route preference or administrative distance.
* Route source.
* Route status.

Example routing table:

```text
Destination       Gateway         Interface
192.168.10.0/24   Directly connected   eth0
10.0.0.0/30       Directly connected   eth1
192.168.20.0/24   10.0.0.2             eth1
0.0.0.0/0         10.0.0.2             eth1
```

When a router receives a packet, it generally performs the following operations:

1. Reads the destination IP address.
2. Looks up matching routes in the routing table.
3. Selects the most specific matching route.
4. Determines the next hop or directly connected destination.
5. Resolves the next-hop link-layer address when required.
6. Forwards the packet through the selected interface.
7. Decrements the IPv4 TTL or IPv6 Hop Limit.

If no usable route exists and no default route is available, the router normally discards the packet and may generate an ICMP destination-unreachable response.

# 🗁 Longest Prefix Match

Routers generally select the route with the longest matching network prefix.

This is known as Longest Prefix Match (LPM).

Consider these routes:

```text
192.168.0.0/16
192.168.10.0/24
192.168.10.50/32
0.0.0.0/0
```

For destination `192.168.10.50`, the `/32` route is the most specific match.

For destination `192.168.10.100`, the `/24` route is the most specific match.

For destination `192.168.20.10`, the `/16` route is the most specific match.

For destination `8.8.8.8`, the default route is used if no more specific route matches.

A common troubleshooting mistake is assuming that the route with the lowest metric always wins. Route selection first considers the longest matching prefix. Administrative distance, route preference, metric, and protocol-specific selection rules determine which route is installed or selected among competing candidates for the same destination prefix.

# 🗁 Common Routing Problems

| Problem | Description |
|---|---|
| Missing route | No route exists for the destination network |
| Incorrect default gateway | Host forwards traffic to the wrong router |
| Incorrect subnet mask | Host incorrectly determines whether a destination is local or remote |
| Incorrect static route | Route points to an invalid next hop or interface |
| Default route failure | Router has no usable path to external networks |
| Routing loop | Packets repeatedly circulate between routers |
| Asymmetric routing | Forward and return traffic use different paths |
| Incorrect route metric | An unintended path is selected |
| Dynamic routing failure | OSPF, BGP, or another routing protocol fails to install routes |
| Route redistribution problem | Routes are not correctly exchanged between routing protocols |
| Duplicate IP address | Conflicting addresses interfere with communication |
| Next-hop unreachable | Router cannot reach the next-hop address |
| VLAN routing failure | Inter-VLAN forwarding is incorrectly configured |
| NAT interaction | Address translation or return routing is incorrect |
| Firewall interaction | Forwarding or return traffic is blocked |
| MTU problem | Packets fail across a path with incompatible MTU settings |
| IPv6 routing problem | IPv6 routes, gateways, or advertisements are incorrect |
| Policy-based routing error | Traffic is forwarded according to an unintended policy |
| Route flapping | Routes repeatedly appear and disappear |
| Incorrect route advertisement | A router advertises an invalid or overly broad network |
| Missing return route | Destination cannot send traffic back to the source |

# 🗁 Step 1: Identify the Affected Network and Destination

Before changing routing configuration, identify the source and destination.

Collect:

* Source IP address.
* Source subnet mask or prefix length.
* Source default gateway.
* Destination IP address.
* Destination subnet.
* Expected next hop.
* Expected network path.
* Routing device models.
* VLAN information.
* Whether the problem affects one device or multiple devices.

Example:

```text
Source:
IP Address:       192.168.10.50
Subnet Mask:      255.255.255.0
Gateway:          192.168.10.1

Destination:
IP Address:       192.168.20.50
Subnet Mask:      255.255.255.0
Gateway:          192.168.20.1
```

Determine whether the destination is:

* On the same subnet.
* On another local subnet.
* Behind another router.
* Across a VPN.
* Across the internet.
* Inside a cloud or container network.

This classification helps determine which routing devices and interfaces must be investigated.

# 🗁 Step 2: Check the Client IP Configuration

Incorrect IP configuration can make a routing problem appear to be a router failure.

**Windows**

```powershell
ipconfig /all
```

Inspect:

* IPv4 address.
* Subnet mask.
* Default gateway.
* DNS servers.
* DHCP configuration.

**Linux**

```bash
ip address
```

Inspect the default route:

```bash
ip route
```

Check interface configuration:

```bash
nmcli device show
```

**macOS**

```bash
ifconfig
```

Inspect the default route:

```bash
route -n get default
```

Verify that the client has the correct:

* IP address.
* Subnet mask.
* Default gateway.
* VLAN assignment.
* Network interface status.

Example of an incorrect configuration:

```text
Client IP:       192.168.10.50
Subnet Mask:     255.255.0.0
Gateway:         192.168.10.1
```

If the intended subnet is `192.168.10.0/24`, the configured `/16` prefix may cause the client to treat remote addresses as directly connected.

Correct the subnet mask or prefix length according to the network design.

# 🗁 Step 3: Check the Default Gateway

The default gateway is the router that a host uses when the destination is outside its directly connected networks.

**Windows**

```powershell
ipconfig
```

**Linux**

```bash
ip route show default
```

**macOS**

```bash
route -n get default
```

Example:

```text
default via 192.168.10.1 dev eth0
```

Test gateway connectivity:

**Windows**

```powershell
ping 192.168.10.1
```

**Linux and macOS**

```bash
ping -c 5 192.168.10.1
```

Check the gateway's ARP or neighbor resolution:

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

If the gateway is unreachable, investigate:

* Incorrect gateway configuration.
* Incorrect subnet mask.
* VLAN mismatch.
* Switch port configuration.
* Physical connectivity.
* Gateway interface status.
* Duplicate IP addresses.
* Firewall or ICMP filtering.

A failed ping does not conclusively prove that the gateway cannot forward traffic. Some devices filter or deprioritize ICMP responses. Confirm with other connectivity tests.

# 🗁 Step 4: Inspect the Routing Table

The routing table is one of the most important sources of information when troubleshooting routing problems.

**Windows**

```powershell
route print
```

Display IPv4 routes:

```powershell
Get-NetRoute -AddressFamily IPv4
```

Display the default route:

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

**Linux**

```bash
ip route
```

Display all routing tables:

```bash
ip route show table all
```

Display IPv4 routes:

```bash
ip -4 route
```

**macOS**

```bash
netstat -rn
```

Example Linux routing table:

```text
default via 192.168.10.1 dev eth0
192.168.10.0/24 dev eth0 proto kernel scope link src 192.168.10.50
192.168.20.0/24 via 192.168.10.254 dev eth0
```

Interpretation:

* `default` represents the default route.
* `via` identifies the next-hop router.
* `dev` identifies the outgoing interface.
* `proto kernel` indicates a route installed by the kernel.
* `scope link` indicates a directly connected route.

Check whether the destination network has a valid route.

If a route is missing, determine whether it should be provided by:

* A static route.
* A dynamic routing protocol.
* A default route.
* A connected interface.
* A VPN configuration.
* A policy-based routing rule.

Do not add a route until the intended network topology and next hop are verified.

# 🗁 Step 5: Check the Route Selected for a Destination

A routing table may contain multiple matching routes. Check which route the operating system actually selects.

**Linux**

```bash
ip route get 192.168.20.50
```

Example:

```text
192.168.20.50 via 192.168.10.254 dev eth0 src 192.168.10.50
```

This indicates:

* Destination: `192.168.20.50`
* Next hop: `192.168.10.254`
* Outgoing interface: `eth0`
* Source address: `192.168.10.50`

**Windows**

```powershell
Find-NetRoute -RemoteIPAddress 192.168.20.50
```

**macOS**

```bash
route -n get 192.168.20.50
```

Compare the selected route with the expected network design.

If the wrong interface, source address, or next hop is selected, investigate:

* Route specificity.
* Route metrics.
* Interface metrics.
* Policy routing.
* VPN routes.
* Multiple network adapters.
* Overlapping subnets.

# 🗁 Step 6: Check Static Routes

Static routes are manually configured routes that direct traffic toward a specific network.

Example topology:

```text
Network A:       192.168.10.0/24
Router A:        192.168.10.1

Transit Network: 10.0.0.0/30

Router B:        10.0.0.2
Network B:       192.168.20.0/24
```

Router A needs a route to Network B through Router B.

Router B needs a return route to Network A through Router A.

The intended routes are:

```text
Router A:
192.168.20.0/24 via 10.0.0.2

Router B:
192.168.10.0/24 via 10.0.0.1
```

**Linux**

Add a temporary route:

```bash
sudo ip route add 192.168.20.0/24 via 10.0.0.2
```

Replace an existing route:

```bash
sudo ip route replace 192.168.20.0/24 via 10.0.0.2
```

Delete a route:

```bash
sudo ip route del 192.168.20.0/24
```

Inspect the route:

```bash
ip route show 192.168.20.0/24
```

These commands modify the running routing table. Persistent configuration must be configured through the appropriate network manager or distribution configuration system.

**Windows**

Add a route:

```powershell
route add 192.168.20.0 mask 255.255.255.0 10.0.0.2
```

Add a persistent route:

```powershell
route -p add 192.168.20.0 mask 255.255.255.0 10.0.0.2
```

Delete a route:

```powershell
route delete 192.168.20.0
```

Inspect routes:

```powershell
route print
```

Before configuring a static route, verify:

* The next hop is reachable.
* The destination prefix is correct.
* The outgoing interface is correct.
* The route does not conflict with a more specific route.
* A return route exists.
* The route is appropriate for the intended traffic.

# 🗁 Step 7: Check Default Route Configuration

A default route is used when no more specific route matches the destination.

IPv4 default route:

```text
0.0.0.0/0
```

IPv6 default route:

```text
::/0
```

**Linux**

Add an IPv4 default route:

```bash
sudo ip route add default via 192.168.10.1
```

Replace the default route:

```bash
sudo ip route replace default via 192.168.10.1
```

Inspect:

```bash
ip route show default
```

**Windows**

Inspect the default route:

```powershell
Get-NetRoute -DestinationPrefix "0.0.0.0/0"
```

Add a default route using the `route` command:

```powershell
route add 0.0.0.0 mask 0.0.0.0 192.168.10.1
```

**Cisco IOS**

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.10.254
end
```

A missing or incorrect default route can prevent communication with networks outside the router's known routes.

In networks with multiple WAN connections, verify that the intended default route is selected and that failover policies work correctly.

# 🗁 Step 8: Check Next-Hop Reachability

A route can exist in the routing table but still be unusable if its next hop cannot be reached.

Example:

```text
Destination: 192.168.20.0/24
Next Hop:    10.0.0.2
```

Router A must have a working path to `10.0.0.2`.

Check:

* Next-hop IP address.
* Directly connected transit network.
* Interface status.
* ARP or neighbor resolution.
* VLAN configuration.
* Link state.
* Upstream routing.

**Linux**

```bash
ip route get 10.0.0.2
```

Check neighbors:

```bash
ip neigh show
```

Test connectivity:

```bash
ping -c 5 10.0.0.2
```

**Cisco IOS**

```text
show ip route 10.0.0.2
```

```text
show ip arp
```

```text
show ip interface brief
```

If the next hop is unreachable, repair the underlying connected network before changing the destination route.

# 🗁 Step 9: Verify Return Routing

Routing must work in both directions for normal bidirectional communication.

A packet may reach the destination successfully while the response cannot return to the source.

Example:

```mermaid
flowchart LR
    A["Client A<br/>192.168.10.50"] --> B["Router A"]
    B --> C["Router B"]
    C --> D["Server B<br/>192.168.20.50"]
    D -. "Missing return route" .-> C
```

Suppose Router A has a route to `192.168.20.0/24`, but Router B does not have a route to `192.168.10.0/24`.

The forward direction may work, but the response may be discarded or sent toward an incorrect gateway.

Check the destination's routing table and default gateway.

**Linux**

```bash
ip route get 192.168.10.50
```

**Windows**

```powershell
Find-NetRoute -RemoteIPAddress 192.168.10.50
```

**Cisco IOS**

```text
show ip route 192.168.10.0
```

Verify:

* Source subnet route.
* Return next hop.
* Default gateway.
* Firewall state.
* NAT configuration.
* Asymmetric routing policies.

Always test from both directions when possible.

# 🗁 Step 10: Detect Routing Loops

A routing loop occurs when routers repeatedly forward packets toward one another instead of delivering them to the destination.

Example:

```mermaid
flowchart LR
    A["Router A"] --> B["Router B"]
    B --> C["Router C"]
    C --> A
```

A packet may circulate until its TTL or Hop Limit reaches zero.

For IPv4, the router decrements the TTL value. For IPv6, it decrements the Hop Limit.

When the value reaches zero, the packet is discarded. An ICMP Time Exceeded message may be generated.

Common symptoms include:

* Destination unreachable.
* Intermittent connectivity.
* High latency.
* Traceroute showing repeated routers.
* ICMP Time Exceeded messages.
* Increased network traffic.
* Applications timing out.

Run traceroute:

**Windows**

```powershell
tracert 192.168.20.50
```

**Linux**

```bash
traceroute 192.168.20.50
```

**macOS**

```bash
traceroute 192.168.20.50
```

Inspect routing tables on the routers involved.

Check for:

* Incorrect static routes.
* Incorrect default routes.
* Incorrect route redistribution.
* Conflicting dynamic routing information.
* Missing route filtering.
* Incorrect next-hop configuration.

Correct the route that creates the forwarding cycle.

# 🗁 Step 11: Use Traceroute to Identify the Network Path

Traceroute helps identify the routers traversed by packets toward a destination.

**Windows**

```powershell
tracert 8.8.8.8
```

**Linux**

```bash
traceroute 8.8.8.8
```

**macOS**

```bash
traceroute 8.8.8.8
```

Example:

```text
Tracing route to 8.8.8.8

1    1 ms    1 ms    1 ms    192.168.10.1
2    8 ms    8 ms    9 ms    10.0.0.1
3   15 ms   16 ms   15 ms    203.0.113.1
4   25 ms   24 ms   26 ms    8.8.8.8
```

Interpretation:

* Each numbered line represents a hop.
* Response times indicate the time taken for probes to receive responses.
* An asterisk means a probe did not receive a response within the timeout.
* Repeated addresses may indicate a loop or repeated path behavior, but require further investigation.

Some routers do not respond to traceroute probes or rate-limit diagnostic traffic. An asterisk does not automatically indicate packet forwarding failure.

Compare traceroute results from:

* The affected client.
* Another client in the same subnet.
* The destination network, where access is available.
* Both directions of the communication path.

# 🗁 Step 12: Check Routing Protocol Status

Dynamic routing protocols automatically exchange network reachability information.

Common protocols include:

* OSPF.
* BGP.
* RIP.
* IS-IS.
* EIGRP.

If a routing protocol fails, routes may disappear, become inactive, or be replaced by an unintended path.

Check:

* Neighbor relationships.
* Adjacency state.
* Route advertisements.
* Route filtering.
* Authentication.
* Timers.
* Interface status.
* Area or autonomous system configuration.
* Routing protocol logs.

**Cisco IOS: OSPF**

```text
show ip ospf neighbor
```

```text
show ip ospf interface brief
```

```text
show ip route ospf
```

```text
show ip protocols
```

**Cisco IOS: BGP**

```text
show ip bgp summary
```

```text
show ip bgp
```

```text
show ip route bgp
```

```text
show ip bgp neighbors
```

**MikroTik RouterOS**

```text
/routing ospf neighbor print
```

```text
/routing route print
```

```text
/routing bgp session print
```

Exact commands depend on the device model and software version.

If a neighbor relationship is down, investigate the underlying IP connectivity before changing protocol configuration.

# 🗁 Step 13: Troubleshoot OSPF Routing Problems

Open Shortest Path First (OSPF) is a link-state interior gateway routing protocol.

OSPF routers exchange link-state information and calculate routes using the shortest-path-first algorithm.

Common OSPF problems include:

* Neighbor adjacency failure.
* Area mismatch.
* Hello or dead timer mismatch.
* Authentication mismatch.
* Incorrect network statements.
* Passive interface configuration.
* MTU mismatch.
* Duplicate router ID.
* Interface failure.
* Incorrect route filtering.

Check OSPF neighbors:

```text
show ip ospf neighbor
```

Check OSPF interfaces:

```text
show ip ospf interface
```

Check OSPF routes:

```text
show ip route ospf
```

Common neighbor states include:

| State | Meaning |
|---|---|
| Down | No valid Hello packets received |
| Init | Hello received, but bidirectional communication is not established |
| 2-Way | Bidirectional Hello communication established |
| ExStart | Database exchange negotiation begins |
| Exchange | Database description packets are exchanged |
| Loading | Link-state requests are processed |
| Full | Adjacency is fully established |

Investigate the specific neighbor state before changing configuration.

For example, an MTU mismatch can prevent database exchange from completing.

Verify that both routers have compatible OSPF configuration and working IP connectivity.

# 🗁 Step 14: Troubleshoot BGP Routing Problems

Border Gateway Protocol (BGP) exchanges routing information between autonomous systems and is commonly used for internet and large enterprise routing.

Common BGP problems include:

* Peer session failure.
* Incorrect remote autonomous system number.
* Incorrect neighbor IP address.
* TCP port 179 connectivity failure.
* Authentication mismatch.
* Missing route advertisements.
* Prefix filtering.
* Incorrect route maps.
* Maximum-prefix limits.
* Next-hop reachability problems.
* Incorrect local preference or AS path policies.

Check BGP summary:

```text
show ip bgp summary
```

Inspect a neighbor:

```text
show ip bgp neighbors 203.0.113.2
```

Inspect received or advertised routes using platform-supported commands and permissions.

Common BGP session states:

| State | Meaning |
|---|---|
| Idle | BGP is not actively establishing the session |
| Connect | Waiting for the TCP connection |
| Active | Attempting to establish TCP connectivity |
| OpenSent | OPEN message has been sent |
| OpenConfirm | Waiting for a KEEPALIVE or notification |
| Established | BGP session is operational |

A BGP session in Established state does not guarantee that the expected routes are being exchanged.

Verify:

* Prefix advertisements.
* Import and export policies.
* Next-hop resolution.
* Routing table installation.
* Route selection attributes.

# 🗁 Step 15: Check Inter-VLAN Routing

Inter-VLAN routing allows devices in different VLANs to communicate through a Layer 3 device.

Example:

```text
VLAN 10: 192.168.10.0/24
VLAN 20: 192.168.20.0/24

VLAN 10 Gateway: 192.168.10.1
VLAN 20 Gateway: 192.168.20.1
```

A typical inter-VLAN architecture:

```mermaid
flowchart TD
    A["Client VLAN 10"] --> B["Access Switch"]
    C["Client VLAN 20"] --> B
    B --> D["Layer 3 Switch"]
    D --> E["SVI VLAN 10<br/>192.168.10.1"]
    D --> F["SVI VLAN 20<br/>192.168.20.1"]
    D --> G["Upstream Router"]
```

Check:

* VLAN existence.
* Access port assignment.
* Trunk configuration.
* Allowed VLAN list.
* SVI status.
* IP addressing.
* Layer 3 routing configuration.
* Default gateway on clients.
* ACLs between VLANs.

**Cisco IOS**

```text
show vlan brief
```

```text
show interfaces trunk
```

```text
show ip interface brief
```

```text
show ip route connected
```

```text
show running-config
```

Enable Layer 3 routing on a supported multilayer switch:

```text
configure terminal
ip routing
end
```

Inspect the VLAN interfaces:

```text
show interfaces vlan 10
show interfaces vlan 20
```

An SVI may remain down if the VLAN is not active or no eligible Layer 2 port is operational, depending on the platform and configuration.

# 🗁 Step 16: Check NAT and Routing Interaction

Network Address Translation (NAT) modifies IP addresses and sometimes transport-layer port numbers.

Routing and NAT must work together for communication between private and external networks.

Common NAT-related routing problems include:

* Missing return routes.
* Incorrect source NAT rules.
* Incorrect destination NAT rules.
* Wrong outgoing interface.
* Overlapping private address ranges.
* Incorrect NAT order.
* Firewall connection tracking problems.

Example:

```mermaid
flowchart LR
    A["Private Client<br/>192.168.10.50"] --> B["NAT Router"]
    B --> C["Public Network<br/>203.0.113.10"]
    C --> D["Remote Server"]
```

Inspect Linux NAT configuration:

```bash
sudo nft list ruleset
```

For iptables-based systems:

```bash
sudo iptables -t nat -L -n -v
```

Check forwarding configuration:

```bash
sysctl net.ipv4.ip_forward
```

Expected result for an IPv4 router:

```text
net.ipv4.ip_forward = 1
```

Inspect the route selected for the external destination:

```bash
ip route get 203.0.113.10
```

For MikroTik RouterOS:

```text
/ip firewall nat print
```

```text
/ip route print
```

Verify that:

* The correct outgoing interface is used.
* NAT rules match the intended source network.
* Return traffic can reach the translated address.
* Forwarding is enabled where required.
* Firewall policies permit the traffic.

# 🗁 Step 17: Check Policy-Based Routing

Policy-Based Routing (PBR) selects forwarding paths based on policies rather than destination prefix alone.

Policies may consider:

* Source IP address.
* Destination IP address.
* Incoming interface.
* Protocol.
* Source or destination port.
* Routing marks.
* Application classification.

Example:

```text
Normal traffic:
192.168.10.0/24 → ISP 1

Selected traffic:
192.168.20.0/24 → ISP 2
```

If a policy is incorrect, traffic may use an unintended WAN connection.

**Linux**

Inspect routing rules:

```bash
ip rule show
```

Inspect all routing tables:

```bash
ip route show table all
```

Check a route using a specific source:

```bash
ip route get 8.8.8.8 from 192.168.10.50
```

Inspect firewall marks where applicable:

```bash
sudo nft list ruleset
```

**Cisco IOS**

Inspect policy routing configuration:

```text
show route-map
```

```text
show ip policy
```

```text
show ip local policy
```

Check whether the policy is applied to the intended interface and direction.

# 🗁 Step 18: Check IPv6 Routing Problems

IPv6 uses a separate routing table and forwarding process from IPv4.

A device can have working IPv4 connectivity while IPv6 communication fails.

Common IPv6 problems include:

* Missing IPv6 default route.
* Incorrect IPv6 prefix.
* Incorrect router advertisements.
* Neighbor Discovery failure.
* Incorrect static routes.
* IPv6 forwarding disabled.
* Firewall blocking ICMPv6.
* Incorrect prefix delegation.
* Missing return routes.

**Linux**

Inspect IPv6 addresses:

```bash
ip -6 address
```

Inspect IPv6 routes:

```bash
ip -6 route
```

Check the IPv6 default route:

```bash
ip -6 route show default
```

Check neighbor information:

```bash
ip -6 neigh
```

Test connectivity:

```bash
ping -6 -c 5 2606:4700:4700::1111
```

Check IPv6 forwarding:

```bash
sysctl net.ipv6.conf.all.forwarding
```

**Windows**

```powershell
Get-NetIPConfiguration
```

```powershell
Get-NetRoute -AddressFamily IPv6
```

Test connectivity:

```powershell
ping -6 2606:4700:4700::1111
```

Check IPv6 routing independently from IPv4.

Do not disable IPv6 as a general troubleshooting shortcut. Identify the incorrect address, route, advertisement, or firewall policy.

# 🗁 Step 19: Check VPN Routing Problems

VPN connections create virtual network paths between clients, offices, or remote networks.

Routing problems can prevent traffic from entering or leaving a VPN tunnel correctly.

Common causes include:

* Missing VPN routes.
* Incorrect tunnel subnets.
* Overlapping local and remote networks.
* Incorrect split-tunnel configuration.
* Missing return routes.
* Incorrect route metrics.
* Incorrect tunnel interface configuration.
* Firewall rules blocking tunneled traffic.
* MTU or MSS problems.
* Incorrect policy-based VPN selectors.

Example:

```text
Local Network:  192.168.10.0/24
Remote Network: 192.168.20.0/24

VPN Tunnel:
Local Peer:     203.0.113.10
Remote Peer:    198.51.100.20
```

Check the route to the remote network:

```bash
ip route get 192.168.20.50
```

Inspect tunnel interfaces:

```bash
ip address
```

Inspect VPN-related routes:

```bash
ip route
```

For WireGuard:

```bash
sudo wg show
```

For OpenVPN, inspect the connection logs and route configuration.

For IPsec, use the platform's supported commands to inspect tunnel status, security associations, traffic selectors, and route-based or policy-based configuration.

Verify:

* Tunnel status.
* Local and remote network definitions.
* Route installation.
* Traffic selectors.
* Return routing.
* Firewall policies.
* NAT exemption rules where required.
* MTU and MSS settings.

# 🗁 Step 20: Check Docker Container Routing

Docker creates virtual networks and routing paths between containers, the host, and external networks.

Common Docker routing problems include:

* Incorrect container network.
* Missing default route.
* Incorrect bridge configuration.
* IP forwarding disabled.
* Firewall rules blocking forwarding.
* Overlapping Docker subnets.
* Incorrect NAT or masquerading.
* Host routing conflicts.

Inspect Docker networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect bridge
```

Inspect container IP configuration:

```bash
docker inspect CONTAINER_NAME
```

Check host routes:

```bash
ip route
```

Check IP forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Inspect firewall rules:

```bash
sudo nft list ruleset
```

For iptables-based systems:

```bash
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
```

Check:

* Container IP address.
* Container default gateway.
* Docker bridge subnet.
* Host forwarding.
* NAT configuration.
* Firewall forwarding policies.
* Overlapping subnets.

Do not manually remove Docker-managed firewall rules without understanding the networking configuration.

# 🗁 Step 21: Check Kubernetes Pod and Service Routing

Kubernetes networking depends on the cluster's CNI plugin, node routing, service implementation, and network policies.

Common routing-related problems include:

* Pod CIDR overlap.
* Missing node routes.
* CNI plugin failure.
* Incorrect encapsulation.
* Incorrect tunnel configuration.
* NetworkPolicy restrictions.
* Service routing problems.
* Incorrect kube-proxy or replacement implementation.
* Node interface problems.

Inspect nodes:

```bash
kubectl get nodes -o wide
```

Inspect pods:

```bash
kubectl get pods -A -o wide
```

Inspect services:

```bash
kubectl get services -A
```

Inspect network policies:

```bash
kubectl get networkpolicies -A
```

Inspect CNI-related pods:

```bash
kubectl get pods -n kube-system
```

On a Linux node, inspect routes:

```bash
ip route
```

Inspect interfaces:

```bash
ip address
```

Inspect neighbor entries:

```bash
ip neigh
```

For CNI-specific troubleshooting, inspect the documentation and diagnostic commands for the installed plugin.

Verify:

* Pod CIDR allocation.
* Node-to-node connectivity.
* Pod-to-pod connectivity.
* Service routing.
* CNI health.
* Network policy rules.
* Encapsulation and MTU settings.
* Host firewall rules.

# 🗁 Step 22: Check Linux IP Forwarding

A Linux machine configured as a router must have packet forwarding enabled.

Check IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Expected output for a forwarding router:

```text
net.ipv4.ip_forward = 1
```

Enable temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Enable persistently:

```bash
sudo nano /etc/sysctl.conf
```

Add or update:

```text
net.ipv4.ip_forward=1
```

Apply:

```bash
sudo sysctl -p
```

For IPv6 forwarding:

```bash
sysctl net.ipv6.conf.all.forwarding
```

Enable temporarily:

```bash
sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

Persistent configuration:

```text
net.ipv6.conf.all.forwarding=1
```

Apply the appropriate configuration and verify the result.

Forwarding alone does not guarantee connectivity. Firewall policies, routing tables, NAT, and return paths must also be correct.

# 🗁 Step 23: Inspect Routing and Interface Logs

Logs can reveal interface failures, route changes, neighbor problems, and routing protocol errors.

**Linux**

Inspect kernel messages:

```bash
sudo journalctl -k -n 200 --no-pager
```

Inspect network service logs:

```bash
sudo journalctl -u NetworkManager -n 100 --no-pager
```

Inspect system logs:

```bash
sudo journalctl -p warning..alert --since "1 hour ago"
```

Search for routing-related events:

```bash
sudo journalctl --since "1 hour ago" |
    grep -iE 'route|routing|gateway|neighbor|link|ospf|bgp'
```

**Windows**

Inspect network-related events using Event Viewer:

```text
Event Viewer
  → Windows Logs
  → System
```

Filter by relevant network adapter, TCP/IP, DHCP, or routing-related providers.

**Cisco IOS**

```text
show logging
```

```text
show interfaces
```

```text
show ip route
```

Look for:

* Interface up/down events.
* Neighbor changes.
* Routing adjacency failures.
* Route withdrawals.
* Route flapping.
* Authentication failures.
* Next-hop resolution errors.
* Hardware errors.

Correlate log timestamps with the time the connectivity problem occurred.

# 🗁 Step 24: Capture Packets to Identify Routing Failures

Packet capture helps determine whether packets are leaving the source, reaching the router, and being forwarded toward the destination.

On Linux:

```bash
sudo tcpdump -i any -nn host 192.168.20.50
```

Capture ICMP traffic:

```bash
sudo tcpdump -i any -nn icmp
```

Capture traffic on a specific interface:

```bash
sudo tcpdump -i eth0 -nn
```

Save a capture:

```bash
sudo tcpdump -i any -w routing-problem.pcap
```

Useful Wireshark display filters:

```text
ip.addr == 192.168.20.50
```

```text
icmp
```

```text
icmp.type == 3
```

```text
icmp.type == 11
```

```text
arp
```

```text
ipv6
```

Important ICMP messages include:

| ICMP Message | Meaning |
|---|---|
| Destination Network Unreachable | Network is unreachable |
| Destination Host Unreachable | Host cannot be reached |
| Destination Port Unreachable | Destination port is unavailable |
| Time Exceeded | TTL or Hop Limit expired |
| Fragmentation Needed | IPv4 packet requires fragmentation or a smaller path MTU |
| Packet Too Big | IPv6 packet exceeds the path MTU |

Capture traffic at multiple points when possible.

For example:

```mermaid
flowchart LR
    A["Client Capture"] --> B["Router A Capture"]
    B --> C["Transit Link Capture"]
    C --> D["Router B Capture"]
    D --> E["Server Capture"]
```

Compare the captures to identify where the packet stops progressing.

# 🗁 Step 25: Check Firewall Rules and Access Control Lists

Routing may be correct while a firewall or access control list blocks packet forwarding.

Inspect:

* Router ACLs.
* Host firewalls.
* VLAN access policies.
* Inter-zone firewall rules.
* VPN security policies.
* NAT rules.
* Connection tracking.
* Forwarding policies.

**Linux UFW**

```bash
sudo ufw status verbose
```

**Linux nftables**

```bash
sudo nft list ruleset
```

**Linux iptables**

```bash
sudo iptables -L -n -v
```

**Cisco IOS**

```text
show access-lists
```

```text
show ip interface
```

```text
show running-config
```

Check whether the ACL is applied to the correct interface and direction.

Inspect counters to determine whether the expected traffic matches a deny rule.

Do not disable firewall protection indiscriminately. Identify the exact traffic and adjust only the policy required by the network design.

# 🗁 Step 26: Check Route Metrics and Multiple Gateways

Systems with multiple network interfaces may have several possible routes to the same destination.

Examples include:

* Ethernet and Wi-Fi active simultaneously.
* Multiple WAN connections.
* VPN and physical network interfaces.
* Multiple default gateways.
* Virtual machine adapters.

An unintended route may be selected because of prefix specificity, route preference, or metric.

**Windows**

Inspect route metrics:

```powershell
Get-NetRoute -AddressFamily IPv4 |
    Sort-Object RouteMetric
```

Inspect interface metrics:

```powershell
Get-NetIPInterface -AddressFamily IPv4
```

**Linux**

```bash
ip route
```

```bash
ip rule show
```

**macOS**

```bash
netstat -rn
```

Verify which interface is used for the destination:

```bash
ip route get 8.8.8.8
```

Correct the route or interface preference according to the intended design.

Avoid assigning arbitrary metrics without checking the full routing configuration.

# 🗁 Step 27: Troubleshoot Asymmetric Routing

Asymmetric routing occurs when packets travel through different network paths in opposite directions.

Example:

```mermaid
flowchart LR
    A["Client Network"] --> B["Router A"]
    B --> C["Router C"]
    C --> D["Server Network"]
    D --> E["Router D"]
    E --> A
```

The forward path uses Router A and Router C, while the return path uses Router D.

Asymmetric routing is not inherently invalid. However, it can cause problems when intermediate devices expect both directions of a connection to pass through the same stateful firewall or NAT device.

Symptoms include:

* TCP connections that establish inconsistently.
* Firewall state mismatches.
* Dropped return packets.
* VPN connectivity failures.
* Intermittent application timeouts.

Investigate:

* Forward and reverse routes.
* Stateful firewall placement.
* NAT translation.
* Policy-based routing.
* ECMP paths.
* Connection tracking.
* VPN tunnel selection.

Capture traffic on both sides of the relevant firewall and compare the forward and return paths.

Correct the routing design or configure the security infrastructure to support the intended traffic path.

# 🗁 Step 28: Verify MTU and Path MTU Discovery

A routing path may support small packets but fail with larger packets because of MTU limitations.

Common symptoms include:

* Small pings succeed.
* Large pings fail.
* SSH connects but file transfers stall.
* VPN traffic becomes unreliable.
* Some websites load incompletely.
* TCP sessions experience repeated retransmissions.

Inspect interface MTU:

**Linux**

```bash
ip link show
```

**Windows**

```powershell
netsh interface ipv4 show subinterfaces
```

**macOS**

```bash
ifconfig
```

Inspect path MTU on Linux:

```bash
tracepath 192.168.20.50
```

Test IPv4 packet size with Don't Fragment enabled:

```bash
ping -M do -s 1472 192.168.20.50
```

On Windows:

```powershell
ping 192.168.20.50 -f -l 1472
```

Check:

* Physical interface MTU.
* Tunnel interface MTU.
* VPN overhead.
* ICMP filtering.
* Path MTU Discovery.
* Firewall handling of fragmentation-related messages.

Correct the MTU or MSS configuration based on the actual path limitation.

# 🗁 Step 29: Verify the Correction

After correcting the routing problem, repeat the original connectivity tests.

Check:

1. Source IP configuration.
2. Default gateway.
3. Routing table.
4. Selected route.
5. Next-hop reachability.
6. Destination reachability.
7. Return routing.
8. Traceroute results.
9. Application connectivity.
10. Routing protocol stability.

Example tests:

```bash
ping -c 10 192.168.20.50
```

```bash
traceroute 192.168.20.50
```

```bash
ip route get 192.168.20.50
```

On Windows:

```powershell
ping 192.168.20.50
```

```powershell
tracert 192.168.20.50
```

Verify the actual application, not only ICMP connectivity.

For example:

```bash
curl -v http://192.168.20.50:8080/
```

For an SSH service:

```bash
ssh user@192.168.20.50
```

Confirm that the intended route remains active after a reboot or routing protocol reconvergence.

# 🗁 Structured Routing Troubleshooting Workflow

Use the following process to isolate routing problems.

```mermaid
flowchart TD
    A["Start Routing Troubleshooting"] --> B["Identify Source and Destination"]
    B --> C["Check Client IP Configuration"]
    C --> D["Test Default Gateway"]
    D --> E{"Gateway Reachable?"}
    E -->|No| F["Investigate Local Network and Gateway"]
    E -->|Yes| G["Inspect Routing Table"]
    G --> H["Check Selected Route and Next Hop"]
    H --> I{"Valid Route?"}
    I -->|No| J["Correct Missing or Incorrect Route"]
    I -->|Yes| K["Run Traceroute"]
    K --> L["Inspect Intermediate Routers"]
    L --> M["Check Return Path"]
    M --> N["Inspect Firewall, NAT, and Routing Protocols"]
    N --> O["Capture Packets if Necessary"]
    F --> P["Apply Correction"]
    J --> P
    O --> P
    P --> Q["Repeat Connectivity Tests"]
    Q --> R{"Communication Restored?"}
    R -->|No| G
    R -->|Yes| S["Document Root Cause and Resolution"]
```

# 🗁 Common Routing Problems and Solutions

| Problem | Likely Cause | Solution |
|---|---|---|
| Cannot access another subnet | Missing route | Add or advertise the correct route |
| Cannot access the internet | Incorrect default route | Verify the default gateway and WAN route |
| Gateway unreachable | Local network or gateway problem | Inspect VLAN, interface, cable, and IP configuration |
| One direction works only | Missing return route | Configure the reverse path |
| Traffic reaches wrong router | Incorrect route or PBR | Inspect route selection and policy rules |
| Traceroute repeats routers | Routing loop | Correct the forwarding configuration |
| OSPF neighbors do not establish | Area, timer, authentication, or interface mismatch | Inspect OSPF adjacency parameters |
| BGP session remains down | TCP reachability or peer configuration problem | Verify peer IP, AS number, and TCP connectivity |
| BGP established but route missing | Filtering or advertisement problem | Inspect route policies and prefixes |
| Inter-VLAN communication fails | VLAN or Layer 3 configuration issue | Verify SVIs, trunks, gateways, and routing |
| VPN connects but remote network is unreachable | Missing tunnel route or return route | Verify tunnel routing and traffic selectors |
| Docker container cannot reach external network | Forwarding or NAT issue | Inspect bridge, routes, forwarding, and firewall |
| Kubernetes pods cannot communicate | CNI or node routing problem | Inspect CNI health, routes, and policies |
| Small packets work but large packets fail | MTU or path MTU issue | Verify interface and tunnel MTU |
| Multiple gateways cause instability | Incorrect route preference | Inspect route metrics and interface selection |
| Intermittent connectivity | Route flapping or unstable links | Inspect routing protocol and interface logs |
| IPv4 works but IPv6 fails | IPv6 route or advertisement problem | Inspect IPv6 routing independently |
| Router receives packets but does not forward them | Forwarding disabled or firewall policy | Verify forwarding and firewall rules |

# 🗁 Prevention and Best Practices

**Routing design**

* Maintain an accurate network topology.
* Use consistent IP addressing and subnet allocation.
* Avoid overlapping network prefixes.
* Document static routes.
* Use dynamic routing where appropriate.
* Design redundant paths carefully.
* Plan route summarization.
* Avoid unnecessary default routes.

**Routing configuration**

* Validate next-hop reachability.
* Configure correct route metrics.
* Use appropriate route filtering.
* Maintain consistent routing protocol settings.
* Review route redistribution.
* Document policy-based routing.
* Verify return paths.
* Avoid unintended asymmetric paths through stateful devices.

**Network infrastructure**

* Monitor router interfaces.
* Monitor link state and errors.
* Maintain sufficient hardware capacity.
* Keep firmware and operating systems supported.
* Monitor CPU and memory utilization.
* Use reliable WAN connectivity.
* Maintain redundant power and network links where required.

**Security**

* Apply firewall policies deliberately.
* Filter routing protocol advertisements.
* Use authentication where supported.
* Restrict management access.
* Protect routing infrastructure.
* Monitor unexpected route changes.

**Monitoring**

* Monitor route availability.
* Track routing neighbor status.
* Alert on route withdrawals.
* Detect route flapping.
* Monitor latency and packet loss.
* Maintain routing configuration backups.
* Review network changes regularly.

# 🗁 Troubleshooting Checklist

* [ ] Identify the source and destination IP addresses.
* [ ] Confirm subnet masks and prefix lengths.
* [ ] Verify the client default gateway.
* [ ] Test gateway reachability.
* [ ] Inspect the client routing table.
* [ ] Check the selected route for the destination.
* [ ] Verify the next-hop address.
* [ ] Confirm the outgoing interface.
* [ ] Check static route configuration.
* [ ] Verify the default route.
* [ ] Check next-hop reachability.
* [ ] Verify return routing.
* [ ] Run traceroute.
* [ ] Check for routing loops.
* [ ] Inspect routing protocol neighbors.
* [ ] Verify OSPF or BGP route exchange where applicable.
* [ ] Check route metrics and administrative preference.
* [ ] Inspect policy-based routing.
* [ ] Verify inter-VLAN routing.
* [ ] Check NAT and firewall interactions.
* [ ] Inspect IPv6 routes when applicable.
* [ ] Verify VPN routes and tunnel configuration.
* [ ] Check Docker or Kubernetes routing when applicable.
* [ ] Confirm IP forwarding is enabled where required.
* [ ] Review router and network interface logs.
* [ ] Capture packets if the forwarding path remains unclear.
* [ ] Check MTU and path MTU behavior.
* [ ] Correct the identified routing problem.
* [ ] Repeat tests in both communication directions.
* [ ] Verify application-level connectivity.
* [ ] Confirm routing stability after reconnection or reboot.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Routing problems occur when network devices cannot identify or use a valid forwarding path to a destination.

Common causes include missing routes, incorrect default gateways, unreachable next hops, routing loops, incorrect route metrics, dynamic routing failures, asymmetric paths, VLAN configuration errors, and missing return routes.

Start by verifying the source IP configuration and default gateway. Inspect the routing table and determine which route is selected for the destination. Use traceroute to understand the path and verify that the return route is available.

For more complex environments, inspect OSPF, BGP, policy-based routing, NAT, VPN, firewall rules, and packet captures.

A reliable resolution requires correcting the actual forwarding problem and verifying bidirectional connectivity at both the network and application layers.
