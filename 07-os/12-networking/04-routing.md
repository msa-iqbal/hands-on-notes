# Routing

Routing is the process of selecting a path through which network packets travel from a source network to a destination network.

Routers use routing tables to determine where packets should be forwarded.

Routing is essential for communication between different IP networks, including communication across the Internet.

# 🗁 What Is Routing?

Routing determines the next hop or outgoing interface for a packet based on its destination IP address.

For example, consider two networks:

```text
Network A: 192.168.1.0/24
Network B: 192.168.2.0/24
```

A device in Network A wants to communicate with a device in Network B.

Because the destination belongs to a different network, the source device sends the packet to its default gateway.

The router examines the destination IP address and forwards the packet toward Network B.

# 🗁 Routing Components

Routing involves several important components.

| Component | Description |
|---|---|
| Router | Forwards packets between IP networks. |
| Routing table | Stores routes used to make forwarding decisions. |
| Destination network | Network where the packet must be delivered. |
| Next hop | The next router or gateway toward the destination. |
| Outgoing interface | Interface used to forward the packet. |
| Metric | Value used to compare route preferences within a routing protocol or routing process. |
| Default route | Route used when no more specific route matches. |

# 🗁 How Routing Works

A router processes an incoming IP packet and examines its destination address.

The router then performs a route lookup.

```mermaid
flowchart TD
    A["Packet Arrives"] --> B["Read Destination IP"]
    B --> C["Look Up Routing Table"]
    C --> D{"Matching Route Found?"}
    D -->|Yes| E["Select Best Route"]
    D -->|No| F["Check Default Route"]
    F --> G{"Default Route Exists?"}
    G -->|Yes| H["Forward to Default Next Hop"]
    G -->|No| I["Drop Packet"]
    E --> J["Determine Outgoing Interface"]
    H --> J
    J --> K["Forward Packet"]
```

The router generally performs these operations:

* Reads the destination IP address.
* Searches for matching routes.
* Selects the most specific matching route.
* Determines the next hop or outgoing interface.
* Resolves the next-hop link-layer address when necessary.
* Decreases the IPv4 TTL or IPv6 Hop Limit.
* Forwards the packet or drops it if forwarding is not possible.

# 🗁 Routing Table

A routing table contains information about reachable networks and how to reach them.

Example:

```text
Destination       Gateway          Interface
192.168.1.0/24    Directly connected eth0
192.168.2.0/24    192.168.1.1      eth0
10.0.0.0/8        192.168.1.254    eth0
0.0.0.0/0         192.168.1.1      eth0
```

Common routing table fields include:

| Field | Description |
|---|---|
| Destination | Destination network or host. |
| Gateway | Next-hop router address. |
| Interface | Outgoing network interface. |
| Metric | Route preference value. |
| Protocol | Source or origin of the route. |

A routing table may contain connected, static, dynamic, and default routes.

# 🗁 Types of Routes

Routes can be configured or learned in different ways.

**Connected Routes**

Connected routes are automatically created when an interface is configured with an IP address and becomes operational.

Example:

```text
192.168.1.0/24 dev eth0
```

The system can directly reach destinations within this network through `eth0`.

**Static Routes**

Static routes are manually configured by an administrator.

They are useful when network paths are predictable and do not require automatic route discovery.

Example:

```text
192.168.2.0/24 via 192.168.1.1
```

**Dynamic Routes**

Dynamic routes are learned through routing protocols.

Routers exchange routing information and update their routing tables as network topology changes.

Examples include:

* OSPF
* BGP
* RIP
* IS-IS

**Default Route**

A default route is used when no more specific route matches the destination.

For IPv4:

```text
0.0.0.0/0
```

For IPv6:

```text
::/0
```

# 🗁 Default Gateway

A default gateway is the router or next-hop device that a host uses to reach destinations outside its local network.

Example:

```text
IP Address:      192.168.1.100
Subnet Prefix:   /24
Default Gateway: 192.168.1.1
```

If the device communicates with `192.168.1.50`, the destination is on the local network.

If it communicates with `8.8.8.8`, the destination is outside the local network, so the device sends the packet to its default gateway.

The default gateway must be reachable through an appropriate local interface and network configuration.

# 🗁 Longest Prefix Match

Routers use longest prefix match to select the most specific route matching a destination address.

Consider this routing table:

| Destination | Next Hop |
|---|---|
| `10.0.0.0/8` | Router A |
| `10.1.0.0/16` | Router B |
| `10.1.2.0/24` | Router C |
| `0.0.0.0/0` | Router D |

Suppose the destination is:

```text
10.1.2.50
```

The address matches all four routes.

However, `10.1.2.0/24` is the most specific matching route, so Router C is selected.

The general rule is:

* A longer prefix represents a more specific network.
* A shorter prefix represents a broader network.
* The most specific matching route is preferred.

# 🗁 Routing Metrics

A routing metric helps determine which route should be preferred when multiple routes are available.

Different routing protocols use different metrics.

Examples include:

| Metric | Description |
|---|---|
| Hop count | Number of routers between networks. |
| Bandwidth | Link capacity or a bandwidth-related cost. |
| Delay | Expected packet transmission delay. |
| Cost | Administrative or protocol-defined route value. |
| Reliability | Link reliability or quality measurement. |

The meaning and calculation of a metric depend on the routing protocol.

A lower metric is preferred in many routing protocols, but this is not a universal rule.

# 🗁 Static Routing

Static routing uses manually configured routes.

An administrator specifies the destination network and the next hop or outgoing interface.

Example:

```text
Network A: 192.168.1.0/24
Network B: 192.168.2.0/24
Router A:  192.168.1.1
Router B:  192.168.2.1
```

A static route can direct traffic toward a remote network.

**Advantages**

* Simple to understand and configure.
* Predictable routing behavior.
* No routing protocol overhead.
* Useful for small or stable networks.
* Provides precise administrative control.

**Disadvantages**

* Requires manual maintenance.
* Does not automatically adapt to topology changes.
* Can become difficult to manage in large networks.
* Incorrect routes can cause connectivity problems.

# 🗁 Dynamic Routing

Dynamic routing allows routers to exchange network information using routing protocols.

Routers automatically learn routes and update their routing tables when network topology changes.

**Advantages**

* Automatically discovers remote networks.
* Adapts to topology changes.
* Reduces manual route configuration.
* Supports larger and more complex networks.

**Disadvantages**

* Requires additional configuration and administration.
* Uses CPU, memory, and network resources.
* Requires routing protocol knowledge.
* Incorrect advertisements can affect network reachability.

# 🗁 Interior and Exterior Routing Protocols

Routing protocols are commonly divided into two categories.

**Interior Gateway Protocols (IGPs)**

IGPs exchange routing information within an autonomous system.

Examples:

* OSPF
* RIP
* IS-IS
* EIGRP

**Exterior Gateway Protocols (EGPs)**

EGPs exchange routing information between autonomous systems.

The most widely used inter-domain routing protocol is BGP.

An autonomous system is a collection of networks and routers operated under a common routing policy.

# 🗁 Distance Vector Routing

Distance vector protocols share routing information with neighboring routers.

Routers use information such as distance and direction to determine routes.

A classic example is RIP.

Important characteristics:

* Routers exchange route information with neighbors.
* Routing decisions use a distance metric.
* RIP uses hop count as its metric.
* RIP supports a maximum of 15 hops for a reachable destination.
* A hop count of 16 represents an unreachable destination.

Distance vector routing can be simple to configure, but convergence and routing-loop prevention require careful handling.

# 🗁 Link State Routing

Link state protocols build a topology representation of the routing domain.

Routers exchange link-state information and calculate shortest paths using a topology database.

OSPF is a common link-state routing protocol.

Important characteristics:

* Routers discover neighboring routers.
* Routers exchange link-state advertisements.
* Routers maintain a link-state database.
* Routers calculate paths using the Shortest Path First algorithm.
* OSPF uses cost as its routing metric.

Link-state routing provides scalable topology-aware routing within an autonomous system.

# 🗁 Path Vector Routing

Path vector routing advertises network reachability along with path information.

BGP is the primary path vector routing protocol used between autonomous systems.

BGP advertisements can contain attributes such as:

* AS_PATH
* NEXT_HOP
* LOCAL_PREF
* MED
* ORIGIN

BGP uses routing policies and path attributes to select routes rather than relying only on the shortest physical path.

# 🗁 Routing Protocol Comparison

| Protocol | Category | Routing Approach | Common Use |
|---|---|---|---|
| RIP | IGP | Distance vector | Small networks and learning |
| OSPF | IGP | Link state | Enterprise networks |
| IS-IS | IGP | Link state | Large service-provider networks |
| EIGRP | IGP | Advanced distance vector | Networks using supported EIGRP implementations |
| BGP | EGP | Path vector | Inter-domain Internet routing |

# 🗁 Routing Loops

A routing loop occurs when packets are repeatedly forwarded between routers instead of reaching their destination.

Possible consequences include:

* Packet loss.
* Increased network traffic.
* High router resource utilization.
* Increased latency.
* Routing instability.

Routing protocols use different mechanisms to prevent or reduce routing loops.

Examples include:

* Split horizon.
* Route poisoning.
* Hold-down timers.
* Sequence numbers.
* Loop-free path calculations.
* AS_PATH loop detection in BGP.

The exact mechanisms depend on the routing protocol.

# 🗁 Route Convergence

Convergence is the process through which routers reach a consistent routing state after a topology or routing change.

For example:

1. A network link fails.
2. Routers detect the failure.
3. Routing information is updated.
4. Routers recalculate available paths.
5. Routing tables are updated.
6. Traffic uses the new available paths.

Fast convergence helps reduce the time during which network communication is disrupted.

# 🗁 Routing and Packet Forwarding

Routing and forwarding are related but different operations.

| Routing | Forwarding |
|---|---|
| Determines available network paths. | Moves packets toward their destinations. |
| Uses routing protocols and route configuration. | Uses forwarding information derived from routing decisions. |
| Updates routing information. | Performs packet-by-packet forwarding decisions. |
| Operates mainly in the control plane. | Operates mainly in the data plane. |

The routing process determines which routes should be available.

The forwarding process uses the resulting forwarding information to handle packets.

# 🗁 Configure Static Routes in Linux

Linux provides the `ip route` command for IPv4 routing.

Display the routing table:

```bash
ip route
```

Add a static route:

```bash
sudo ip route add 192.168.2.0/24 via 192.168.1.1
```

Display the route:

```bash
ip route show 192.168.2.0/24
```

Delete the route:

```bash
sudo ip route del 192.168.2.0/24
```

Add a default route:

```bash
sudo ip route add default via 192.168.1.1
```

Replace the default route:

```bash
sudo ip route replace default via 192.168.1.254
```

These commands modify runtime routing configuration. Persistent configuration depends on the Linux distribution and network management system.

# 🗁 Configure IPv6 Routes in Linux

Display IPv6 routes:

```bash
ip -6 route
```

Add an IPv6 route:

```bash
sudo ip -6 route add 2001:db8:2::/64 via 2001:db8:1::1
```

Add an IPv6 default route:

```bash
sudo ip -6 route add default via fe80::1 dev eth0
```

Delete an IPv6 route:

```bash
sudo ip -6 route del 2001:db8:2::/64
```

A link-local IPv6 next hop generally requires specifying the outgoing interface.

# 🗁 Inspect Route Selection

Linux can show which route it would use for a destination.

Example:

```bash
ip route get 8.8.8.8
```

This command reports routing information such as:

* Selected destination route.
* Next-hop gateway.
* Outgoing interface.
* Preferred source address.

For IPv6:

```bash
ip -6 route get 2606:4700:4700::1111
```

This is useful when troubleshooting unexpected routing behavior.

# 🗁 Trace a Network Route

Route tracing helps identify the routers between a source and destination.

Linux commonly provides `traceroute` and `tracepath`.

Using traceroute:

```bash
traceroute 8.8.8.8
```

Using tracepath:

```bash
tracepath 8.8.8.8
```

The `traceroute` utility can also use ICMP or TCP probes depending on its options.

A route trace may not show every router because some devices filter or rate-limit probe traffic.

# 🗁 Routing Troubleshooting

Common routing problems include:

| Problem | Possible Cause |
|---|---|
| Cannot reach remote network | Missing route |
| Cannot access the Internet | Incorrect default gateway |
| Packets use the wrong interface | Incorrect route selection |
| Intermittent connectivity | Unstable link or routing changes |
| Packets repeatedly circulate | Routing loop |
| IPv6 traffic fails | Missing IPv6 route or gateway |
| One-way communication | Asymmetric routing or filtering |
| Route exists but traffic fails | Firewall, forwarding, or next-hop problem |

Useful troubleshooting commands:

```bash
ip route
ip -6 route
ip route get 8.8.8.8
ip neigh
ping -c 4 192.168.1.1
traceroute 8.8.8.8
```

For a systematic investigation:

1. Verify the interface is operational.
2. Check the local IP address and subnet prefix.
3. Verify the default gateway.
4. Inspect the routing table.
5. Check next-hop reachability.
6. Trace the path to the destination.
7. Inspect firewall and packet-forwarding rules.
8. Check whether the return path is available.

# 🗁 Practical Exercises

**Exercise: Inspect the Routing Table**

1. Run `ip route`.
2. Identify connected routes.
3. Identify the default route.
4. Record the gateway address.
5. Identify the outgoing interface.
6. Run `ip -6 route` and inspect IPv6 routing information.

**Exercise: Add a Static Route**

In a controlled test environment:

1. Identify two reachable test networks.
2. Determine the correct next-hop address.
3. Add a static route.
4. Verify the route using `ip route`.
5. Test connectivity to the destination network.
6. Remove the route after testing.

**Exercise: Understand Longest Prefix Match**

Given these routes:

```text
10.0.0.0/8
10.10.0.0/16
10.10.20.0/24
0.0.0.0/0
```

Determine which route is selected for:

```text
10.10.20.50
10.10.30.50
10.20.30.40
8.8.8.8
```

**Exercise: Trace a Network Path**

1. Select a reachable public IP address.
2. Run `traceroute`.
3. Record the responding hops.
4. Identify where response times increase.
5. Compare the results with a second destination.
6. Investigate hops that do not respond.

# 🗁 Key Takeaways

* Routing determines how packets travel between networks.
* Routers use routing tables to make forwarding decisions.
* Routes can be connected, static, dynamic, or default.
* The default gateway provides access to destinations outside the local network.
* Longest prefix match selects the most specific matching route.
* Routing metrics help compare routes.
* Static routing requires manual configuration.
* Dynamic routing uses protocols to exchange network information.
* IGPs operate within autonomous systems, while BGP supports routing between autonomous systems.
* Routing protocols use different algorithms and loop-prevention mechanisms.
* Convergence describes how routers adapt to network changes.
* Linux provides `ip route` and `ip -6 route` for route management.
* `traceroute` and `tracepath` help investigate network paths.
