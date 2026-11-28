# Linux Network Routing

Network routing is the process of determining how network packets travel from a source to a destination across one or more networks.

Linux uses a routing table to decide where outgoing IP packets should be sent.

A routing decision can involve:

* Destination IP address.
* Destination network prefix.
* Next-hop gateway.
* Outgoing network interface.
* Routing metric.
* Routing policy.

Linux can operate as both a network host and a router.

As a network host, Linux uses routes to communicate with local and remote systems.

As a router, Linux can forward packets between multiple network interfaces.

Understanding routing is essential for configuring servers, managing gateways, building network infrastructure, and troubleshooting connectivity.

# 🗁 Understand Routing Fundamentals

### 🖆 What Is a Route?

A route is an instruction that tells the operating system how to reach a destination network or IP address.

Example:

```text
Destination: 192.168.1.0/24
Gateway:     Directly connected
Interface:   enp3s0
```

This means that the local system can reach addresses in `192.168.1.0/24` through the `enp3s0` interface without using another router as a next hop.

### 🖆 What Is a Routing Table?

A routing table contains the routes available to the networking stack.

Linux consults routing information when deciding where to send an IP packet.

Display the IPv4 routing table:

```bash
ip route
```

Display the IPv6 routing table:

```bash
ip -6 route
```

### 🖆 Understand a Basic Routing Table

Example:

```text
default via 192.168.1.1 dev enp3s0
192.168.1.0/24 dev enp3s0 proto kernel scope link src 192.168.1.50
```

Interpretation:

| Entry | Meaning |
|---|---|
| `default` | Default route |
| `via 192.168.1.1` | Next-hop gateway |
| `dev enp3s0` | Outgoing interface |
| `192.168.1.0/24` | Directly connected network |
| `proto kernel` | Route installed by the kernel |
| `scope link` | Destination is reachable directly on the link |
| `src 192.168.1.50` | Preferred source address |

# 🗁 Understand Routing Decisions

Linux uses several routing rules when selecting a route.

### 🖆 Longest Prefix Match

When multiple routes match a destination, Linux generally selects the route with the most specific destination prefix.

For example:

```text
10.0.0.0/8 via 192.168.1.1
10.20.0.0/16 via 192.168.1.2
10.20.30.0/24 via 192.168.1.3
```

For destination `10.20.30.50`, all three routes match.

The `/24` route is selected because it is the most specific match.

This is called longest prefix match.

### 🖆 Routing Metrics

A routing metric represents the relative preference of a route within the applicable routing decision.

When otherwise comparable routes have different metrics, the lower metric is generally preferred.

Example:

```text
default via 192.168.1.1 dev enp3s0 metric 100
default via 192.168.2.1 dev enp4s0 metric 200
```

The route with metric `100` is preferred when the routes are otherwise equivalent.

Metrics can be used when multiple network connections are available.

### 🖆 Routing Tables and Policy Rules

Linux supports multiple routing tables.

Policy routing allows the system to select a routing table based on rules such as:

* Source IP address.
* Destination IP address.
* Incoming interface.
* Packet marks.
* Other routing selectors.

Inspect routing policy rules:

```bash
ip rule show
```

Inspect the main routing table:

```bash
ip route show table main
```

Inspect the local routing table:

```bash
ip route show table local
```

# 🗁 Inspect the Linux Routing Table

The `ip route` command is the primary tool for managing IPv4 routes.

### 🖆 Display All IPv4 Routes

```bash
ip route
```

### 🖆 Display the Main Routing Table

```bash
ip route show table main
```

### 🖆 Display the Default Route

```bash
ip route show default
```

### 🖆 Display IPv6 Routes

```bash
ip -6 route
```

### 🖆 Display Routes for a Specific Interface

```bash
ip route show dev enp3s0
```

### 🖆 Display Routes for a Specific Network

```bash
ip route show 192.168.1.0/24
```

### 🖆 Display Routing Information in More Detail

```bash
ip -details route show
```

### 🖆 Display Routing Policy Rules

```bash
ip rule show
```

# 🗁 Understand the Default Gateway

A default gateway is the next-hop router used when a destination does not match a more specific route.

For a typical home or office network, the default gateway is usually the LAN router.

Example:

```text
192.168.1.1
```

### 🖆 Inspect the Default Gateway

```bash
ip route show default
```

Example:

```text
default via 192.168.1.1 dev enp3s0
```

### 🖆 Understand the Default Route

```text
default via 192.168.1.1 dev enp3s0
```

* `default` — destination is not covered by a more specific route.
* `via` — specifies the next-hop gateway.
* `192.168.1.1` — gateway address.
* `dev` — outgoing interface.
* `enp3s0` — selected network interface.

### 🖆 Test Gateway Connectivity

```bash
ping -c 4 192.168.1.1
```

Replace the example address with your actual gateway.

A successful response confirms that the gateway is reachable through the tested path, subject to the network's ICMP policy.

# 🗁 Add and Remove Static Routes

Linux allows administrators to add routes manually using the `ip route` command.

These routes are generally temporary and are not automatically preserved across restarts.

### 🖆 Add a Directly Connected Network Route

```bash
sudo ip route add 192.168.2.0/24 dev enp3s0
```

This adds a route to `192.168.2.0/24` through `enp3s0` without specifying a gateway.

Use this form only when the destination network is actually reachable directly through that interface.

### 🖆 Add a Route Through a Gateway

```bash
sudo ip route add 10.10.0.0/16 via 192.168.1.254 dev enp3s0
```

This tells Linux to send traffic for `10.10.0.0/16` through gateway `192.168.1.254`.

The gateway must be reachable through the specified interface.

### 🖆 Add a Host Route

A host route identifies one destination address.

```bash
sudo ip route add 203.0.113.10/32 via 192.168.1.1 dev enp3s0
```

The `/32` prefix represents one IPv4 address.

The `203.0.113.0/24` range is reserved for documentation examples.

### 🖆 Replace an Existing Route

```bash
sudo ip route replace 10.10.0.0/16 via 192.168.1.253 dev enp3s0
```

The `replace` operation adds the route if it does not exist or updates the matching route.

### 🖆 Remove a Route

```bash
sudo ip route del 10.10.0.0/16
```

Remove a route through a specific gateway:

```bash
sudo ip route del 10.10.0.0/16 via 192.168.1.254
```

### 🖆 Verify Route Configuration

```bash
ip route
```

### 🖆 Understand Route Persistence

Routes created with `ip route add` are normally temporary.

For persistent routes, configure the network management system responsible for the interface.

Common configuration methods include:

* NetworkManager connection profiles.
* Netplan on Ubuntu.
* systemd-networkd configuration files.

# 🗁 Configure Static Routes with NetworkManager

NetworkManager supports persistent routing configuration through connection profiles.

### 🖆 Identify the Connection Profile

```bash
nmcli connection show
```

Inspect a connection:

```bash
nmcli connection show "Wired connection 1"
```

### 🖆 Add a Persistent IPv4 Route

```bash
sudo nmcli connection modify "Wired connection 1" \
  +ipv4.routes "10.10.0.0/16 192.168.1.254"
```

This configures a route to `10.10.0.0/16` through `192.168.1.254`.

### 🖆 Apply the Connection Configuration

```bash
sudo nmcli connection up "Wired connection 1"
```

### 🖆 Verify the Route

```bash
ip route
```

Inspect the connection profile:

```bash
nmcli connection show "Wired connection 1"
```

### 🖆 Remove the Persistent Route

```bash
sudo nmcli connection modify "Wired connection 1" \
  -ipv4.routes "10.10.0.0/16 192.168.1.254"
```

Reactivate the profile if necessary:

```bash
sudo nmcli connection up "Wired connection 1"
```

The route must match the configured destination and next-hop values.

# 🗁 Configure Static Routes with Netplan

Ubuntu systems using Netplan can define persistent routes in YAML configuration files.

### 🖆 Understand the Network Topology

Assume:

```text
Interface:      enp3s0
Local Address:  192.168.1.50/24
Gateway:        192.168.1.1
Remote Network: 10.10.0.0/16
Next Hop:       192.168.1.254
```

These are example addresses for an illustrative network.

### 🖆 Configure a Static Route

Example Netplan configuration:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      addresses:
        - 192.168.1.50/24
      routes:
        - to: default
          via: 192.168.1.1
        - to: 10.10.0.0/16
          via: 192.168.1.254
```

The configuration defines:

* A static IPv4 address.
* A default gateway.
* A route to the remote network.

### 🖆 Validate Netplan

```bash
sudo netplan generate
```

### 🖆 Test the Configuration

```bash
sudo netplan try
```

Confirm the configuration if the network continues to work.

### 🖆 Apply the Configuration

```bash
sudo netplan apply
```

### 🖆 Verify Routes

```bash
ip route
```

For production servers, make sure the next-hop gateway is reachable and the route is consistent with the actual network topology.

# 🗁 Configure Routing with systemd-networkd

`systemd-networkd` supports persistent route configuration through `.network` files.

### 🖆 Locate Network Configuration Files

```bash
ls /etc/systemd/network/
```

### 🖆 Configure a Static Route

Example file:

```text
/etc/systemd/network/10-ethernet.network
```

Configuration:

```ini
[Match]
Name=enp3s0

[Network]
Address=192.168.1.50/24
Gateway=192.168.1.1

[Route]
Destination=10.10.0.0/16
Gateway=192.168.1.254
```

### 🖆 Apply the Configuration

```bash
sudo systemctl restart systemd-networkd
```

### 🖆 Verify the Route

```bash
ip route
```

Inspect service logs:

```bash
journalctl -u systemd-networkd
```

Use this approach only when systemd-networkd manages the interface.

# 🗁 Understand IPv6 Routing

Linux maintains IPv6 routing information separately from IPv4 routing information.

### 🖆 Display IPv6 Routes

```bash
ip -6 route
```

### 🖆 Display the IPv6 Default Route

```bash
ip -6 route show default
```

Example:

```text
default via fe80::1 dev enp3s0
```

IPv6 routers commonly use link-local addresses as next-hop gateways.

### 🖆 Add an IPv6 Route

```bash
sudo ip -6 route add 2001:db8:1234:2::/64 \
  via fe80::1 dev enp3s0
```

This is a documentation example. Use an actual reachable IPv6 next hop in a real network.

### 🖆 Remove an IPv6 Route

```bash
sudo ip -6 route del 2001:db8:1234:2::/64
```

### 🖆 Inspect IPv6 Routing Rules

```bash
ip -6 rule show
```

IPv6 routing follows similar principles to IPv4, but uses 128-bit addresses and IPv6-specific address and neighbor-discovery mechanisms.

# 🗁 Understand Linux IP Forwarding

IP forwarding allows a Linux system to receive packets on one interface and forward them through another interface.

Without forwarding enabled, a normal Linux host does not route packets between interfaces by default.

Forwarding is required when Linux acts as:

* A router.
* A gateway.
* A firewall appliance.
* A VPN gateway.
* A network virtualization host.

### 🖆 Check IPv4 Forwarding

```bash
sysctl net.ipv4.ip_forward
```

Typical output:

```text
net.ipv4.ip_forward = 0
```

A value of `0` means IPv4 forwarding is disabled.

A value of `1` means IPv4 forwarding is enabled.

### 🖆 Enable IPv4 Forwarding Temporarily

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

This setting normally does not survive a reboot.

### 🖆 Enable IPv4 Forwarding Persistently

Create a configuration file:

```bash
sudo nano /etc/sysctl.d/99-ip-forwarding.conf
```

Add:

```ini
net.ipv4.ip_forward = 1
```

Apply the configuration:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

### 🖆 Check IPv6 Forwarding

```bash
sysctl net.ipv6.conf.all.forwarding
```

Enable IPv6 forwarding temporarily:

```bash
sudo sysctl -w net.ipv6.conf.all.forwarding=1
```

For persistent configuration, add:

```ini
net.ipv6.conf.all.forwarding = 1
```

to an appropriate file under `/etc/sysctl.d/`, then apply it using:

```bash
sudo sysctl --system
```

IPv6 router-advertisement behavior may require additional configuration when forwarding is enabled.

# 🗁 Build a Simple Linux Router

A Linux system can route traffic between two networks when it has multiple network interfaces, suitable routes, forwarding enabled, and appropriate firewall rules.

### 🖆 Example Network Topology

```text
Network A
192.168.10.0/24
      |
      |
   enp3s0
      |
+------------------+
|    Linux Router  |
|                  |
|   enp3s0         |
|   192.168.10.1   |
|                  |
|   enp4s0         |
|   192.168.20.1   |
+------------------+
      |
      |
   enp4s0
      |
      |
Network B
192.168.20.0/24
```

The Linux router has two interfaces:

| Interface | Address | Network |
|---|---|---|
| `enp3s0` | `192.168.10.1/24` | Network A |
| `enp4s0` | `192.168.20.1/24` | Network B |

### 🖆 Assign Interface Addresses

In an isolated virtual lab, configure the interfaces:

```bash
sudo ip address add 192.168.10.1/24 dev enp3s0
sudo ip address add 192.168.20.1/24 dev enp4s0
```

Enable the interfaces:

```bash
sudo ip link set enp3s0 up
sudo ip link set enp4s0 up
```

### 🖆 Enable IPv4 Forwarding

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

### 🖆 Inspect the Routing Table

```bash
ip route
```

The connected networks should appear automatically after their addresses are configured.

Example:

```text
192.168.10.0/24 dev enp3s0
192.168.20.0/24 dev enp4s0
```

### 🖆 Configure Client Default Gateways

Network A clients should use:

```text
192.168.10.1
```

Network B clients should use:

```text
192.168.20.1
```

### 🖆 Configure Return Routing

For communication to work in both directions, each network must have a valid return route.

If the router is the default gateway for both networks, the clients can use their respective router interface addresses as their default gateways.

### 🖆 Verify Connectivity

From a Network A client, test:

```bash
ping -c 4 192.168.20.1
```

Then test a host in Network B.

The router must also permit forwarding through its firewall.

# 🗁 Understand Policy-Based Routing

Policy-based routing allows administrators to select routes based on more than the destination address.

For example, traffic from different source networks can use different routing tables.

### 🖆 Inspect Routing Policy Rules

```bash
ip rule show
```

A typical output includes:

```text
0:      from all lookup local
32766:  from all lookup main
32767:  from all lookup default
```

The built-in rules commonly provide:

* Local routing table lookup.
* Main routing table lookup.
* Default routing table lookup.

### 🖆 Inspect Routing Table Names

```bash
cat /etc/iproute2/rt_tables
```

This file maps numeric routing table identifiers to readable names.

### 🖆 Define a Custom Routing Table

For example, add:

```text
100 isp2
```

to:

```text
/etc/iproute2/rt_tables
```

### 🖆 Add a Route to the Custom Table

```bash
sudo ip route add default via 192.168.2.1 dev enp4s0 table isp2
```

### 🖆 Add a Policy Rule

```bash
sudo ip rule add from 192.168.2.0/24 table isp2
```

This directs traffic with a source address in `192.168.2.0/24` to the custom routing table.

### 🖆 Verify Policy Routing

```bash
ip rule show
ip route show table isp2
```

### 🖆 Test a Routing Decision

```bash
ip route get 1.1.1.1 from 192.168.2.10
```

The command displays the route Linux would select for the specified source and destination, subject to the current routing rules and configuration.

### 🖆 Remove a Policy Rule

```bash
sudo ip rule del from 192.168.2.0/24 table isp2
```

Remove the custom default route:

```bash
sudo ip route del default via 192.168.2.1 dev enp4s0 table isp2
```

These examples configure temporary routing state. Persistent policy routing requires configuration through the appropriate network management system.

# 🗁 Understand Routing Diagnostics

Linux provides several commands for determining how packets travel through a network.

### 🖆 Use ip route get

The `ip route get` command performs a routing lookup for a destination.

```bash
ip route get 8.8.8.8
```

Example:

```text
8.8.8.8 via 192.168.1.1 dev enp3s0 src 192.168.1.50
```

This identifies:

* Destination.
* Next-hop gateway.
* Outgoing interface.
* Selected source address.

### 🖆 Use traceroute

`traceroute` attempts to identify the intermediate routers between a source and destination.

Install on Ubuntu:

```bash
sudo apt install traceroute
```

Run:

```bash
traceroute example.com
```

For IPv4:

```bash
traceroute -4 example.com
```

For IPv6:

```bash
traceroute -6 example.com
```

Some routers do not respond to traceroute probes. Asterisks do not necessarily mean that normal traffic is blocked.

### 🖆 Use tracepath

`tracepath` is another route-diagnostic utility.

```bash
tracepath example.com
```

It can help investigate the network path and Path MTU Discovery.

### 🖆 Use mtr

`mtr` combines aspects of traceroute and ping to provide ongoing path diagnostics.

Install:

```bash
sudo apt install mtr
```

Run:

```bash
mtr example.com
```

Report mode:

```bash
mtr --report --report-cycles 10 example.com
```

This collects a fixed number of diagnostic cycles and produces a summary.

# 🗁 Troubleshoot Routing Problems

### 🖆 Problem: No Default Route

Inspect:

```bash
ip route show default
```

If no default route exists, check the active network configuration.

With NetworkManager:

```bash
nmcli connection show --active
```

With Netplan:

```bash
sudo cat /etc/netplan/*.yaml
```

With systemd-networkd:

```bash
networkctl status
```

A missing default route can prevent communication with destinations outside directly connected networks.

### 🖆 Problem: Gateway Is Unreachable

Inspect:

```bash
ip route
ip address
ip link
```

Test the gateway:

```bash
ping -c 4 192.168.1.1
```

Investigate:

* Interface state.
* IP address and subnet.
* Physical link.
* VLAN configuration.
* Gateway availability.
* Neighbor resolution.

Inspect the neighbor table:

```bash
ip neigh
```

### 🖆 Problem: Wrong Interface Is Selected

Check the routing decision:

```bash
ip route get 8.8.8.8
```

Inspect route metrics:

```bash
ip route
```

Review competing default routes and routing policy rules.

### 🖆 Problem: Packets Reach the Gateway but Not the Destination

Check:

```bash
ip route
```

Use:

```bash
traceroute 8.8.8.8
```

Investigate:

* Upstream router configuration.
* Firewall rules.
* NAT configuration.
* Return routes.
* Routing loops.
* Network access policies.

### 🖆 Problem: Linux Router Does Not Forward Packets

Check forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Inspect interfaces:

```bash
ip address
```

Inspect firewall rules:

```bash
sudo nft list ruleset
```

Verify:

* Forwarding is enabled.
* Both interfaces are operational.
* Connected and remote routes are correct.
* Firewall forwarding rules permit the traffic.
* Return routes exist on remote networks.

### 🖆 Problem: Asymmetric Routing

Asymmetric routing occurs when outgoing and return traffic use different paths.

This can happen in:

* Multi-WAN environments.
* Policy-based routing.
* VPN networks.
* Redundant router configurations.
* Networks with multiple default gateways.

Inspect routing decisions in both directions:

```bash
ip route get 203.0.113.10 from 192.168.1.50
```

Check routing policy:

```bash
ip rule show
```

Also inspect firewall connection tracking and upstream routing behavior.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Your Routing Table

Run:

```bash
ip route
ip -6 route
ip rule show
```

Identify:

1. Connected networks.
2. Default gateway.
3. Outgoing interfaces.
4. Routing table names.
5. IPv6 routes, if available.

### 🖆 Exercise: Test Routing Decisions

Run:

```bash
ip route get 1.1.1.1
ip route get 8.8.8.8
```

Record:

* Selected interface.
* Gateway.
* Source IP address.

Explain why Linux selected those routes.

### 🖆 Exercise: Add a Temporary Static Route

Use an isolated virtual lab.

Add a documentation-prefix route through a reachable lab gateway:

```bash
sudo ip route add 198.51.100.0/24 via 192.168.1.254 dev enp3s0
```

Inspect:

```bash
ip route
```

Remove the route:

```bash
sudo ip route del 198.51.100.0/24
```

The documentation range `198.51.100.0/24` is not intended for public Internet routing.

### 🖆 Exercise: Compare Routing Metrics

In a virtual lab with two available gateways, inspect the routes:

```bash
ip route
```

Configure two comparable default routes with different metrics, using gateways that are actually reachable through their respective interfaces.

Observe which route Linux prefers.

### 🖆 Exercise: Build a Two-Network Linux Router

Create a virtual machine with two network interfaces.

Configure:

```text
Interface 1: 192.168.10.1/24
Interface 2: 192.168.20.1/24
```

Then:

1. Enable both interfaces.
2. Assign the addresses.
3. Enable IPv4 forwarding.
4. Configure clients in both networks.
5. Set the correct default gateways.
6. Configure firewall forwarding rules.
7. Test communication in both directions.

### 🖆 Exercise: Trace a Network Path

Install `traceroute` and `mtr`.

Run:

```bash
traceroute example.com
mtr --report --report-cycles 10 example.com
```

Compare the results and identify the intermediate hops that respond.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is network routing?
2. What is a routing table?
3. What is a default route?
4. What does `via` mean in a routing entry?
5. What is the longest prefix match?
6. What is a routing metric?
7. Which command displays the IPv4 routing table?
8. Which command displays IPv6 routes?
9. How do you add a temporary static route?
10. How do you remove a route?
11. What is IP forwarding?
12. Which sysctl parameter enables IPv4 forwarding?
13. What is policy-based routing?
14. What is the purpose of `ip rule show`?
15. What does `ip route get` display?
16. What is asymmetric routing?
17. Why does a Linux router need return routes?
18. What is the difference between a connected route and a default route?

### 🖆 Practical Challenge

You have a Linux server with two network interfaces:

```text
enp3s0: 192.168.10.1/24
enp4s0: 192.168.20.1/24
```

The server must route traffic between both networks.

Develop a configuration and diagnostic procedure that:

1. Assigns the correct addresses.
2. Enables both interfaces.
3. Enables IPv4 forwarding.
4. Verifies the connected routes.
5. Checks firewall forwarding rules.
6. Configures client gateways.
7. Tests communication between the networks.
8. Verifies the return path.
9. Diagnoses failures using `ip route get` and `traceroute`.

# 🗁 Key Takeaways

* Routing determines how packets reach their destinations.
* Linux maintains separate IPv4 and IPv6 routing information.
* The routing table contains destination networks, gateways, and interfaces.
* Longest prefix match selects the most specific matching route.
* Route metrics help determine preference among comparable routes.
* `ip route` is the primary IPv4 route management command.
* `ip -6 route` manages IPv6 routes.
* `ip rule` supports policy-based routing.
* `ip route get` reveals the selected route for a destination.
* IP forwarding allows Linux to operate as a router.
* Persistent routes must be configured through the active network management system.
* Successful routing requires valid forward and return paths.

# 🗁 Further Reading

* Linux `ip-route` manual — `man ip-route`
* Linux `ip-rule` manual — `man ip-rule`
* Linux `sysctl` manual — `man sysctl`
* Linux kernel IP sysctl documentation — <https://docs.kernel.org/networking/ip-sysctl.html>
* Netplan documentation — <https://netplan.readthedocs.io/>
* NetworkManager documentation — <https://networkmanager.dev/>
* systemd-networkd documentation — <https://www.freedesktop.org/software/systemd/man/latest/systemd-networkd.html>
* RFC 4632 — Classless Inter-domain Routing: <https://www.rfc-editor.org/rfc/rfc4632>
* RFC 4291 — IPv6 Addressing Architecture: <https://www.rfc-editor.org/rfc/rfc4291>
