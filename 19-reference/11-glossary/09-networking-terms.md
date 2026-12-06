# Networking Terms

A comprehensive glossary of networking concepts, protocols, devices, architectures, addressing mechanisms, and operational practices used in computer networks.

This reference is intended for software engineers, system administrators, network engineers, DevOps engineers, and IT professionals.

# 🗁 Networking Fundamentals

### 🖆 Computer Network

A collection of interconnected devices that communicate and exchange data through wired or wireless communication channels.

### 🖆 Network Node

Any device or endpoint connected to a network, such as a computer, server, router, switch, printer, or IoT device.

### 🖆 Network Host

A device connected to a network that can send or receive data. Hosts commonly include computers, servers, virtual machines, and network-enabled devices.

### 🖆 Client

A device or application that requests services or resources from another system.

### 🖆 Server

A device or application that provides services, resources, or data to clients over a network.

### 🖆 Peer-to-Peer (P2P)

A network architecture in which participating devices communicate directly and can act as both clients and servers.

### 🖆 Client-Server Architecture

A network architecture in which clients request services from centralized or distributed servers.

### 🖆 Network Topology

The physical or logical arrangement of devices and communication links in a network.

Common topologies include:

* **Bus:** Devices share a common communication backbone.
* **Star:** Devices connect through a central switch or hub.
* **Ring:** Devices form a circular connection.
* **Mesh:** Devices have multiple interconnected paths.
* **Tree:** Multiple star networks are arranged hierarchically.
* **Hybrid:** Combines multiple topology types.

### 🖆 Physical Topology

The physical arrangement of network devices, cables, connectors, and communication links.

### 🖆 Logical Topology

The way data flows between network devices, regardless of their physical arrangement.

### 🖆 Bandwidth

The maximum theoretical data-carrying capacity of a communication link, commonly measured in bits per second (bps).

### 🖆 Throughput

The actual amount of data successfully transferred over a network during a given period.

### 🖆 Goodput

The rate of useful application-level data delivered successfully, excluding protocol overhead and retransmitted data.

### 🖆 Latency

The time required for data to travel from a source to a destination or for a request to receive a response.

### 🖆 Round-Trip Time (RTT)

The total time required for a packet or request to travel to a destination and for a response to return.

### 🖆 Jitter

Variation in packet delay over time. High jitter can negatively affect real-time applications such as voice and video communication.

### 🖆 Packet Loss

The failure of packets to reach their intended destination.

Packet loss can result from congestion, faulty hardware, wireless interference, routing problems, or configuration errors.

### 🖆 Network Congestion

A condition in which network traffic exceeds the available capacity of a communication path or device.

### 🖆 Network Reliability

The ability of a network to operate consistently and deliver services without unexpected failures.

### 🖆 Network Availability

The percentage of time a network or network service remains operational and accessible.

### 🖆 Fault Tolerance

The ability of a network to continue operating when individual components fail.

### 🖆 Redundancy

The use of additional network components or communication paths to reduce the impact of failures.

### 🖆 Scalability

The ability of a network to support increasing numbers of devices, users, applications, and traffic without unacceptable performance degradation.

### 🖆 Network Segment

A logical or physical portion of a network separated from other portions by network boundaries or devices.

### 🖆 Broadcast Domain

A group of devices that receive broadcasts sent within the same Layer 2 broadcast domain.

Routers and Layer 3 boundaries normally separate broadcast domains.

### 🖆 Collision Domain

A network segment in which simultaneous transmissions can interfere with one another.

Traditional shared Ethernet hubs create a shared collision domain. Modern switched full-duplex Ethernet links generally eliminate Ethernet collisions.

### 🖆 Unicast

One-to-one communication between a sender and a specific receiver.

### 🖆 Broadcast

One-to-all communication within a broadcast domain.

### 🖆 Multicast

One-to-many communication in which data is delivered to a selected group of receivers.

### 🖆 Anycast

A communication method in which multiple devices advertise the same destination address and routing delivers traffic to one selected destination, typically based on routing preference.

# 🗁 Network Models and Architecture

### 🖆 OSI Model

The Open Systems Interconnection model is a conceptual framework that divides network communication into seven layers.

| Layer | Name | Primary Responsibility | Examples |
|---|---|---|---|
| 7 | Application | Network services for applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation and transformation | Encoding, encryption, serialization |
| 5 | Session | Session establishment and management | Session control |
| 4 | Transport | End-to-end transport and delivery | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP |
| 2 | Data Link | Local delivery and frame handling | Ethernet, Wi-Fi, VLAN |
| 1 | Physical | Transmission of raw bits | Cables, radio signals, fiber |

### 🖆 Application Layer

The OSI layer responsible for providing network services and interfaces used by applications.

Examples include HTTP, DNS, SMTP, and FTP.

### 🖆 Presentation Layer

The OSI layer responsible for representing, encoding, encrypting, and transforming data.

### 🖆 Session Layer

The OSI layer responsible for establishing, managing, and terminating communication sessions.

### 🖆 Transport Layer

The OSI layer responsible for end-to-end communication, segmentation, transport reliability, and port-based multiplexing.

### 🖆 Network Layer

The OSI layer responsible for logical addressing, packet forwarding, and routing between networks.

### 🖆 Data Link Layer

The OSI layer responsible for local network communication, framing, and MAC addressing.

### 🖆 Physical Layer

The OSI layer responsible for transmitting raw bits through physical or wireless communication media.

### 🖆 TCP/IP Model

A practical networking model describing the protocols used by the Internet.

It is commonly represented using four layers:

| Layer | Responsibility | Examples |
|---|---|---|
| Application | Application-level network communication | HTTP, DNS, SMTP |
| Transport | End-to-end transport | TCP, UDP |
| Internet | Logical addressing and routing | IPv4, IPv6, ICMP |
| Network Access | Local network delivery and physical transmission | Ethernet, Wi-Fi |

Some references divide the Network Access layer into separate Data Link and Physical layers, resulting in a five-layer teaching model.

### 🖆 Encapsulation

The process of adding protocol-specific headers and, where applicable, trailers as data moves down the networking stack.

### 🖆 Decapsulation

The process of removing protocol headers and trailers as received data moves up the networking stack.

### 🖆 Protocol

A defined set of rules governing communication between network devices or applications.

### 🖆 Protocol Stack

A collection of networking protocols organized into layers that work together to enable communication.

### 🖆 Payload

The actual data carried inside a network protocol unit, excluding the relevant protocol headers and trailers.

### 🖆 Header

Protocol metadata placed before the payload to describe information such as source, destination, sequence, or control fields.

### 🖆 Trailer

Protocol metadata placed after the payload, commonly used for error detection or frame validation.

### 🖆 Protocol Data Unit (PDU)

A unit of data exchanged at a particular networking layer.

Common terminology includes:

| Layer | Common PDU Name |
|---|---|
| Application | Data or message |
| Transport | Segment (TCP) or datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### 🖆 Multiplexing

The process of combining multiple communication streams over a shared communication channel or transport mechanism.

### 🖆 Demultiplexing

The process of directing received data to the appropriate application, protocol, or communication stream.

### 🖆 Port Number

A transport-layer identifier used to distinguish application services and communication endpoints on a host.

TCP and UDP maintain separate port namespaces.

### 🖆 Socket

A communication endpoint used by applications to exchange data over a network.

A TCP connection is commonly identified by its source IP, source port, destination IP, and destination port, together with the transport protocol.

### 🖆 Network Interface

A hardware or software component through which a device communicates with a network.

Examples include Ethernet adapters, wireless adapters, loopback interfaces, and virtual network interfaces.

### 🖆 Network Interface Card (NIC)

A hardware adapter that connects a computer or server to a network.

### 🖆 Network Interface Identifier

The name assigned to a network interface by an operating system, such as `eth0`, `ens33`, `enp3s0`, or `wlan0`.

### 🖆 Loopback Interface

A virtual network interface used by a device to communicate with itself.

The commonly used IPv4 loopback address is `127.0.0.1`, while IPv6 uses `::1`.

### 🖆 Default Route

The route used when no more specific route matches a destination address.

### 🖆 Default Gateway

The router or Layer 3 device to which a host sends traffic destined for networks outside its directly connected network.

### 🖆 Routing Table

A data structure containing network destinations and the forwarding information used to reach them.

### 🖆 Forwarding

The process of moving a packet from an incoming network interface to an appropriate outgoing interface.

### 🖆 Control Plane

The part of a network system responsible for making decisions about routing, topology, and network behavior.

### 🖆 Data Plane

The part of a network system responsible for forwarding packets according to established forwarding information.

### 🖆 Management Plane

The part of a network system used to configure, monitor, and administer network devices.

# 🗁 IP Addressing

### 🖆 Internet Protocol (IP)

A network-layer protocol that provides logical addressing and packet delivery across interconnected networks.

IP is connectionless and does not guarantee packet delivery, ordering, or duplicate protection.

### 🖆 IP Address

A logical numerical identifier assigned to a network interface for communication using the Internet Protocol.

The two major versions are IPv4 and IPv6.

### 🖆 IPv4

Internet Protocol version 4, which uses 32-bit addresses.

Example:

```text
192.168.1.10
```

An IPv4 address contains four octets separated by periods.

### 🖆 IPv6

Internet Protocol version 6, which uses 128-bit addresses.

Example:

```text
2001:db8:1234::10
```

IPv6 provides a significantly larger address space than IPv4.

### 🖆 IPv4 Address Class

A historical classification system that divides IPv4 addresses into Classes A, B, C, D, and E.

Classful addressing has largely been replaced by Classless Inter-Domain Routing (CIDR).

| Class | Historical First-Octet Range | Traditional Purpose |
|---|---|---|
| A | 1–126 | Large networks |
| B | 128–191 | Medium networks |
| C | 192–223 | Small networks |
| D | 224–239 | Multicast |
| E | 240–255 | Experimental and reserved |

The ranges above describe historical classful categories, not modern subnet allocation rules. Special-purpose ranges have additional restrictions.

### 🖆 Public IP Address

An IP address that is globally routable on the public Internet, subject to routing policies and special-purpose reservations.

### 🖆 Private IP Address

An IPv4 address reserved for private network use and not globally routable on the public Internet.

Private IPv4 ranges defined by RFC 1918:

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | `10.0.0.0/8` |
| 172.16.0.0 – 172.31.255.255 | `172.16.0.0/12` |
| 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` |

### 🖆 Loopback Address

An address used by a host to communicate with itself.

* IPv4: `127.0.0.0/8`
* Common IPv4 loopback: `127.0.0.1`
* IPv6: `::1/128`

### 🖆 Link-Local Address

An address used for communication within a local network segment without requiring a globally routable address.

Common ranges:

* IPv4: `169.254.0.0/16`
* IPv6: `fe80::/10`

### 🖆 APIPA

Automatic Private IP Addressing is a mechanism through which an IPv4 host may automatically assign itself an address from `169.254.0.0/16` when DHCP configuration is unavailable.

### 🖆 Unspecified Address

An address representing the absence of a specific address.

* IPv4: `0.0.0.0`
* IPv6: `::`

The meaning depends on context. For example, `0.0.0.0` is commonly used as a listening bind address to represent all available local IPv4 interfaces.

### 🖆 Network Address

The address identifying an IPv4 subnet rather than an individual host.

For example, in `192.168.1.0/24`, the network address is `192.168.1.0`.

### 🖆 Broadcast Address

An IPv4 address used to send packets to all hosts within a subnet.

For `192.168.1.0/24`, the directed broadcast address is `192.168.1.255`.

IPv6 does not use broadcast addressing.

### 🖆 Subnet Mask

A 32-bit value used with IPv4 to identify the network and host portions of an address.

Example:

```text
255.255.255.0
```

### 🖆 Subnetting

The process of dividing a larger IP network into smaller logical networks.

Subnetting improves address allocation, routing organization, security boundaries, and traffic management.

### 🖆 Subnet

A logically defined IP network created from an address block.

### 🖆 CIDR

Classless Inter-Domain Routing is an addressing and routing method that represents network prefixes using a slash followed by the number of network bits.

Example:

```text
192.168.1.0/24
```

The `/24` indicates that the first 24 bits identify the network prefix.

### 🖆 Prefix Length

The number of leading bits in an IP address that identify the network portion.

Examples:

* IPv4 `/24`
* IPv6 `/64`

### 🖆 Supernetting

The process of combining multiple contiguous network prefixes into a larger summarized prefix.

### 🖆 Route Aggregation

The process of advertising a summarized network prefix instead of multiple individual routes.

### 🖆 VLSM

Variable Length Subnet Masking allows different subnet sizes to be allocated within the same address block.

### 🖆 Network ID

The network portion of an IP address, identifying the subnet to which the address belongs.

### 🖆 Host ID

The host portion of an IPv4 address within a subnet.

### 🖆 Subnet Calculator

A tool that calculates network addresses, broadcast addresses, prefix lengths, usable host ranges, and subnet boundaries.

### 🖆 Usable Host Address

An IPv4 address available for assignment to a host under the applicable subnet rules.

For a conventional IPv4 subnet, the network and directed broadcast addresses are generally not assigned to ordinary hosts. Special-purpose and point-to-point configurations may follow different rules.

### 🖆 IPv4 Address Exhaustion

The shortage of available globally routable IPv4 addresses due to the limited 32-bit address space.

IPv6, NAT, and address allocation policies help address this limitation.

### 🖆 IPv6 Address Compression

A notation method that shortens IPv6 addresses by removing leading zeros within groups and replacing one consecutive sequence of zero groups with `::`.

Example:

```text
2001:0db8:0000:0000:0000:0000:0000:0001
```

Compressed:

```text
2001:db8::1
```

### 🖆 IPv6 Global Unicast Address

An IPv6 address intended for globally routable unicast communication.

The commonly allocated global unicast space is within `2000::/3`.

### 🖆 IPv6 Unique Local Address (ULA)

An IPv6 address intended for private communication within an organization or collection of networks.

The unique local address range is `fc00::/7`, with locally generated prefixes commonly using `fd00::/8`.

### 🖆 IPv6 Link-Local Address

An IPv6 address used for communication on the local network link.

It belongs to `fe80::/10` and is automatically configured on IPv6-enabled interfaces.

### 🖆 IPv6 SLAAC

Stateless Address Autoconfiguration is a mechanism through which IPv6 hosts generate addresses using information advertised by routers.

### 🖆 IPv6 NDP

Neighbor Discovery Protocol is an IPv6 mechanism used for discovering neighboring devices, resolving link-layer addresses, finding routers, and detecting address conflicts.

### 🖆 Dual Stack

A networking configuration in which IPv4 and IPv6 operate simultaneously on the same device or network.

### 🖆 NAT64

A transition mechanism that enables communication between IPv6-only clients and IPv4-only servers through address and protocol translation.

# 🗁 MAC Addressing and Ethernet

### 🖆 MAC Address

A link-layer address used to identify a network interface on a local network.

A commonly represented Ethernet MAC address contains 48 bits.

Example:

```text
00:1A:2B:3C:4D:5E
```

### 🖆 MAC Address Table

A switch data structure that maps learned MAC addresses to network interfaces or switch ports.

It is also called a forwarding database (FDB).

### 🖆 OUI

Organizationally Unique Identifier is a portion of a MAC address assigned to an organization by the IEEE.

### 🖆 Unicast MAC Address

A MAC address identifying a single network interface.

### 🖆 Multicast MAC Address

A MAC address identifying a group of network interfaces.

### 🖆 Broadcast MAC Address

The Ethernet broadcast address:

```text
FF:FF:FF:FF:FF:FF
```

Frames sent to this address are delivered throughout the local Layer 2 broadcast domain.

### 🖆 Ethernet

A family of wired networking technologies standardized primarily under IEEE 802.3.

Ethernet defines frame formats, physical signaling, and link-layer communication behavior.

### 🖆 Ethernet Frame

A Layer 2 data unit used for communication over Ethernet networks.

It commonly contains:

* Destination MAC address
* Source MAC address
* EtherType or length field
* Payload
* Frame Check Sequence (FCS)

### 🖆 MTU

Maximum Transmission Unit is the largest network-layer packet that can be carried in a link-layer payload without fragmentation at that link.

For standard Ethernet, the commonly used IP MTU is 1500 bytes.

### 🖆 Jumbo Frame

An Ethernet frame carrying a payload larger than the conventional 1500-byte Ethernet payload.

Jumbo frame support and maximum size depend on the network equipment and configuration.

### 🖆 VLAN

Virtual Local Area Network is a logical Layer 2 network that separates broadcast domains over shared switching infrastructure.

VLANs are commonly implemented using IEEE 802.1Q tagging.

### 🖆 VLAN Tagging

The process of adding VLAN identification information to Ethernet frames.

### 🖆 Access Port

A switch port configured to carry traffic for one VLAN, typically using untagged frames toward an endpoint.

### 🖆 Trunk Port

A switch port configured to carry traffic for multiple VLANs, commonly using IEEE 802.1Q tags.

### 🖆 Native VLAN

The VLAN associated with untagged traffic on an IEEE 802.1Q trunk, where the switch configuration supports a native VLAN.

### 🖆 VLAN ID

A numeric identifier used to identify a VLAN.

IEEE 802.1Q provides a 12-bit VLAN identifier field, with certain values reserved.

### 🖆 Ethernet Switching

The process of forwarding Ethernet frames between switch ports using MAC address learning and forwarding information.

### 🖆 MAC Learning

The process by which a switch learns source MAC addresses and associates them with incoming ports.

### 🖆 MAC Flooding

An attack that attempts to overwhelm a switch's MAC address table with many forged source addresses.

Depending on the device and configuration, this may cause unknown-unicast flooding and expose traffic to unintended ports.

### 🖆 ARP

Address Resolution Protocol maps an IPv4 address to a link-layer address on a local network.

### 🖆 ARP Request

A broadcast message asking which device owns a specified IPv4 address.

### 🖆 ARP Reply

A response providing the MAC address associated with an IPv4 address.

### 🖆 ARP Cache

A local table storing recently resolved IPv4-to-MAC address mappings.

### 🖆 Gratuitous ARP

An unsolicited ARP announcement or request used for purposes such as address conflict detection and updating neighboring ARP caches.

### 🖆 ARP Spoofing

An attack in which a device sends forged ARP messages to associate an attacker's MAC address with another device's IP address.

### 🖆 Proxy ARP

A mechanism in which a router responds to ARP requests on behalf of another device or network.

### 🖆 Spanning Tree Protocol (STP)

A Layer 2 protocol that prevents Ethernet switching loops by constructing a loop-free logical topology.

### 🖆 RSTP

Rapid Spanning Tree Protocol is an improved spanning-tree mechanism that provides faster topology convergence than traditional STP.

### 🖆 MSTP

Multiple Spanning Tree Protocol maps VLANs to multiple spanning-tree instances to support more efficient Layer 2 topology management.

### 🖆 Switching Loop

A condition in which Ethernet frames circulate repeatedly through redundant Layer 2 paths.

Switching loops can cause broadcast storms, duplicate frames, and network instability.

### 🖆 Broadcast Storm

An excessive volume of broadcast traffic that consumes network resources and can significantly degrade network performance.

### 🖆 Port Security

A switch feature that restricts which MAC addresses can communicate through a particular switch port.

### 🖆 Link Aggregation

The combination of multiple physical network links into one logical connection to improve aggregate bandwidth and provide link redundancy.

### 🖆 LACP

Link Aggregation Control Protocol is an IEEE 802.1AX protocol used to negotiate and manage link aggregation.

### 🖆 PoE

Power over Ethernet is a technology that delivers electrical power and network connectivity over Ethernet cabling.

### 🖆 PoE+

An enhanced PoE standard defined by IEEE 802.3at that supports higher power delivery than the original IEEE 802.3af standard.

### 🖆 PoE++

Commonly used terminology for higher-power PoE capabilities defined by IEEE 802.3bt.

# 🗁 Routing and Network Layer

### 🖆 Router

A Layer 3 networking device that forwards packets between different IP networks using routing information.

### 🖆 Routing

The process of determining paths through which packets travel between networks.

### 🖆 Static Routing

A routing method in which network routes are manually configured by an administrator.

### 🖆 Dynamic Routing

A routing method in which routers exchange routing information and automatically update their routing tables.

### 🖆 Routing Protocol

A protocol used by routers to exchange reachability information and determine routes.

Examples include OSPF, BGP, RIP, and IS-IS.

### 🖆 Administrative Distance

A vendor-specific measure used by some routing platforms to compare the trustworthiness of route sources when multiple sources provide a route to the same destination.

Lower values generally indicate more preferred sources on platforms using this convention.

### 🖆 Metric

A value used by a routing protocol or routing system to compare possible paths.

Depending on the protocol, metrics may consider hop count, bandwidth, delay, cost, or other attributes.

### 🖆 Next Hop

The next router or forwarding destination to which a packet should be sent on its way to the final destination.

### 🖆 Hop Count

The number of Layer 3 forwarding devices a packet traverses along a route.

### 🖆 TTL

Time to Live is an IPv4 header field that limits the lifetime of a packet by decreasing at each router hop.

### 🖆 Hop Limit

The IPv6 equivalent of IPv4 TTL. It is decreased by each forwarding router.

### 🖆 ICMP

Internet Control Message Protocol is used for network-layer control messages, error reporting, and diagnostics.

### 🖆 ICMP Echo Request

An ICMP message used by diagnostic tools to request a response from another device.

### 🖆 ICMP Echo Reply

An ICMP message returned in response to an Echo Request.

### 🖆 Ping

A network diagnostic utility that commonly uses ICMP Echo Request and Echo Reply messages to test reachability and measure round-trip time.

### 🖆 Traceroute

A diagnostic technique that identifies intermediate Layer 3 hops along a route to a destination.

Implementations may use UDP, ICMP, or TCP probes.

### 🖆 Tracert

The Windows command-line utility commonly used to perform traceroute diagnostics.

### 🖆 Path MTU Discovery (PMTUD)

A mechanism through which endpoints determine the maximum packet size that can travel along a path without requiring fragmentation.

### 🖆 ICMP Redirect

An ICMP message that can inform a host that a more appropriate next-hop router is available for a destination.

### 🖆 Routing Loop

A condition in which packets circulate between routers because of inconsistent or incorrect routing information.

### 🖆 Route Convergence

The process through which routers update their routing information and reach a consistent view of network paths after a topology change.

### 🖆 ECMP

Equal-Cost Multi-Path routing distributes traffic across multiple routes with equivalent routing cost.

### 🖆 Policy-Based Routing (PBR)

A routing mechanism that selects forwarding paths based on policies such as source address, destination, protocol, or other packet attributes.

### 🖆 OSPF

Open Shortest Path First is a link-state interior gateway routing protocol used to exchange routing information within an autonomous system.

### 🖆 OSPF Area

A logical division of an OSPF routing domain that helps organize topology information and control routing information exchange.

### 🖆 OSPF Backbone Area

The central OSPF area, identified as Area 0, to which other OSPF areas connect directly or through supported virtual links.

### 🖆 OSPF Neighbor

A router with which another OSPF router establishes a neighbor relationship.

### 🖆 OSPF Adjacency

A relationship between OSPF routers that exchange link-state database information.

Not every OSPF neighbor must become fully adjacent.

### 🖆 LSA

Link-State Advertisement is an OSPF data structure describing network topology and reachability information.

### 🖆 LSDB

Link-State Database is the collection of OSPF link-state advertisements maintained by routers within an area.

### 🖆 SPF Algorithm

Shortest Path First algorithm, commonly associated with Dijkstra's algorithm, used by link-state routing protocols to calculate shortest paths.

### 🖆 BGP

Border Gateway Protocol is the inter-domain routing protocol used to exchange network reachability information between autonomous systems.

### 🖆 AS

An Autonomous System is a collection of IP networks and routers administered under a common routing policy and identified by an Autonomous System Number.

### 🖆 ASN

Autonomous System Number is a numeric identifier used to identify an autonomous system in inter-domain routing.

### 🖆 eBGP

External Border Gateway Protocol is BGP communication between routers in different autonomous systems.

### 🖆 iBGP

Internal Border Gateway Protocol is BGP communication between routers within the same autonomous system.

### 🖆 AS Path

A BGP path attribute containing the sequence of autonomous systems through which a route has been advertised.

### 🖆 Prefix Advertisement

The announcement of an IP network prefix to routing peers.

### 🖆 Route Leak

The unintended or unauthorized propagation of routing information beyond its intended routing scope.

### 🖆 RPKI

Resource Public Key Infrastructure provides cryptographic authorization information that can help validate whether an autonomous system is authorized to originate an IP prefix.

### 🖆 ROA

Route Origin Authorization is an RPKI object specifying which autonomous system is authorized to originate a particular IP prefix.

### 🖆 RIP

Routing Information Protocol is a distance-vector routing protocol that uses hop count as its primary routing metric.

### 🖆 IS-IS

Intermediate System to Intermediate System is a link-state routing protocol used within large enterprise and service-provider networks.

### 🖆 MPLS

Multiprotocol Label Switching forwards traffic using labels rather than relying exclusively on traditional destination IP lookup at every forwarding step.

### 🖆 MPLS Label

A short identifier attached to a packet to guide forwarding through an MPLS network.

### 🖆 Label Switching Router (LSR)

An MPLS-enabled router that forwards packets based on labels.

### 🖆 Label Edge Router (LER)

An MPLS router positioned at the edge of an MPLS network that adds or removes labels.

### 🖆 VPN Routing and Forwarding (VRF)

A technology that maintains separate routing tables on the same router or Layer 3 device.

### 🖆 Route Reflector

A BGP component that reduces the number of required iBGP peer relationships by reflecting routes between clients.

### 🖆 Anycast Routing

A routing technique in which multiple network locations advertise the same IP address and routing directs clients to one selected location.

# 🗁 Transport Layer and Communication Protocols

### 🖆 TCP

Transmission Control Protocol is a connection-oriented transport protocol that provides reliable, ordered byte-stream delivery.

### 🖆 UDP

User Datagram Protocol is a connectionless transport protocol that provides datagram delivery without built-in reliability or ordering guarantees.

### 🖆 TCP Connection

A logical communication relationship established between two endpoints using TCP.

### 🖆 TCP Three-Way Handshake

The process used to establish a TCP connection.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: SYN
    Server->>Client: SYN-ACK
    Client->>Server: ACK

    Note over Client,Server: TCP connection established
```

### 🖆 SYN

A TCP control flag used to initiate a connection and synchronize sequence numbers.

### 🖆 ACK

A TCP control flag indicating acknowledgment of received data or connection-control information.

### 🖆 FIN

A TCP control flag used to indicate that a sender has finished transmitting data in one direction.

### 🖆 RST

A TCP control flag used to reset a connection or reject certain connection attempts.

### 🖆 TCP Sequence Number

A number used to identify the position of data within a TCP byte stream.

### 🖆 TCP Acknowledgment Number

A number indicating the next sequence number expected by the receiving TCP endpoint.

### 🖆 TCP Window

A value used for flow control that indicates how much additional data a receiver is prepared to accept.

### 🖆 Sliding Window

A mechanism that allows multiple bytes or segments to be transmitted before all previous data has been acknowledged.

### 🖆 Flow Control

A mechanism that prevents a sender from overwhelming a receiver with more data than it can handle.

### 🖆 Congestion Control

A mechanism that adjusts transmission behavior to reduce network congestion and improve transport performance.

### 🖆 TCP Retransmission

The process of sending TCP data again when the sender determines that previously transmitted data has not been successfully acknowledged.

### 🖆 TCP Timeout

A period after which TCP may retransmit data or take another recovery action if the expected acknowledgment is not received.

### 🖆 MSS

Maximum Segment Size is the maximum amount of TCP application data carried in a single TCP segment, excluding TCP and IP headers.

### 🖆 TCP Fast Open

A TCP extension that can allow application data to be exchanged during connection establishment under supported conditions.

### 🖆 Connectionless Communication

A communication model in which data is sent without first establishing a persistent transport connection.

UDP is a common example.

### 🖆 Connection-Oriented Communication

A communication model in which endpoints establish a logical connection before exchanging application data.

TCP is a common example.

### 🖆 QUIC

A secure transport protocol built over UDP that integrates connection establishment, encryption, multiplexed streams, and transport features.

QUIC is used by HTTP/3.

### 🖆 SCTP

Stream Control Transmission Protocol is a transport protocol that supports reliable message-oriented communication, multiple streams, and multihoming.

### 🖆 Port Range

The range of transport-layer port numbers from 0 through 65535.

The conventional categories are:

| Range | Category |
|---|---|
| 0–1023 | System or well-known ports |
| 1024–49151 | User or registered ports |
| 49152–65535 | Dynamic or private ports |

Operating systems and applications may use different local ephemeral-port allocation ranges.

### 🖆 Well-Known Port

A port number from 0 through 1023, assigned or reserved for commonly recognized services.

### 🖆 Registered Port

A port number from 1024 through 49151, registered for particular services or applications.

### 🖆 Ephemeral Port

A temporary source port selected by a client or operating system for outgoing communication.

### 🖆 Listening Port

A port on which a service or application waits for incoming network connections or datagrams.

### 🖆 Port Binding

The process through which an application associates a socket with a local IP address and port.

### 🖆 Port Forwarding

A configuration that directs incoming traffic arriving at one address and port to another destination address and port.

### 🖆 Port Mapping

The association between an external or published port and an internal service port.

### 🖆 TCP Reset

A connection-reset signal used to terminate or reject a TCP connection.

### 🖆 Keepalive

A mechanism used to detect whether an otherwise idle communication connection is still reachable.

TCP keepalive behavior is configurable and is not a substitute for application-level health checks.

# 🗁 Common Network Protocols and Services

### 🖆 HTTP

Hypertext Transfer Protocol is an application-layer protocol used for communication between web clients and servers.

### 🖆 HTTPS

HTTP Secure is HTTP carried over a secure transport, commonly TLS.

### 🖆 HTTP/1.1

An HTTP version that supports persistent connections, request methods, headers, and message framing.

### 🖆 HTTP/2

An HTTP version that introduces binary framing, multiplexed streams, header compression, and other performance improvements.

### 🖆 HTTP/3

An HTTP version that uses QUIC over UDP instead of TCP as its transport foundation.

### 🖆 WebSocket

A protocol that provides a persistent, bidirectional communication channel between a client and server.

### 🖆 WebSocket Handshake

The process through which a client requests an upgrade from HTTP to the WebSocket protocol.

### 🖆 TLS

Transport Layer Security is a cryptographic protocol that provides confidentiality, integrity, and authentication for network communication.

### 🖆 SSL

Secure Sockets Layer is an obsolete predecessor to TLS. The term SSL is still commonly used informally when referring to TLS certificates and configuration.

### 🖆 TLS Handshake

The process through which TLS peers negotiate cryptographic parameters, authenticate identities where required, and establish shared session keys.

### 🖆 Certificate

A digitally signed document that binds an identity to a public key.

### 🖆 Digital Certificate

A certificate issued under a trust model, commonly X.509, used to establish identity in secure communication.

### 🖆 X.509

A standard defining the format of public key certificates and related certificate structures.

### 🖆 Certificate Authority (CA)

An organization or service trusted to issue and sign digital certificates.

### 🖆 Certificate Chain

A sequence of certificates linking an end-entity certificate to a trusted root certificate through intermediate certificates.

### 🖆 Root Certificate

A self-signed certificate representing a trust anchor in a certificate validation system.

### 🖆 Intermediate Certificate

A certificate issued by a root or another intermediate CA and used to sign additional certificates.

### 🖆 Certificate Revocation

The process of invalidating a certificate before its expiration date.

### 🖆 OCSP

Online Certificate Status Protocol is a protocol used to check the revocation status of digital certificates.

### 🖆 OCSP Stapling

A TLS feature through which a server provides a signed certificate-status response during the TLS handshake.

### 🖆 SNI

Server Name Indication is a TLS extension that allows a client to indicate the hostname it wants to connect to during the TLS handshake.

### 🖆 ALPN

Application-Layer Protocol Negotiation is a TLS extension that allows peers to negotiate an application protocol, such as HTTP/2 or HTTP/1.1.

### 🖆 DNS

Domain Name System is a distributed naming system that translates domain names into records such as IP addresses and service information.

### 🖆 DNS Resolver

A service that processes DNS queries and retrieves the requested DNS information.

### 🖆 Recursive DNS Resolver

A DNS resolver that obtains the requested answer on behalf of a client by querying other DNS servers when necessary.

### 🖆 Authoritative DNS Server

A DNS server that provides definitive answers for the DNS zones it serves.

### 🖆 Root DNS Server

A DNS server that directs DNS resolvers toward the appropriate top-level domain servers.

### 🖆 TLD

Top-Level Domain is the final domain-name component, such as `.com`, `.org`, or `.bd`.

### 🖆 DNS Zone

An administrative portion of the DNS namespace managed through a collection of DNS records.

### 🖆 DNS Zone File

A text-based representation of DNS records for a zone, commonly used by authoritative DNS software.

### 🖆 DNS Record

An entry in DNS that provides information about a domain or service.

Common record types:

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Defines an alias for another hostname |
| MX | Specifies mail-exchange servers |
| TXT | Stores text-based information |
| NS | Identifies authoritative name servers |
| PTR | Supports reverse DNS lookups |
| SRV | Identifies service locations and ports |
| SOA | Defines zone authority and administrative metadata |
| CAA | Specifies authorized certificate authorities |

### 🖆 DNS A Record

A DNS record that maps a hostname to an IPv4 address.

### 🖆 DNS AAAA Record

A DNS record that maps a hostname to an IPv6 address.

### 🖆 DNS CNAME Record

A DNS record that defines an alias pointing to another canonical hostname.

### 🖆 DNS MX Record

A DNS record that identifies mail servers responsible for receiving email for a domain.

### 🖆 DNS TXT Record

A DNS record containing text data commonly used for domain verification, email authentication, and other configuration purposes.

### 🖆 DNS NS Record

A DNS record identifying the authoritative name servers for a domain or delegated zone.

### 🖆 DNS PTR Record

A DNS record used for reverse DNS resolution, mapping an IP address to a hostname.

### 🖆 DNS SRV Record

A DNS record that identifies the hostname and port for a particular service.

### 🖆 DNS SOA Record

Start of Authority record containing administrative information about a DNS zone.

### 🖆 DNS CAA Record

A DNS record specifying which certificate authorities are authorized to issue certificates for a domain.

### 🖆 Reverse DNS

The process of resolving an IP address to a hostname, commonly using PTR records.

### 🖆 DNS Propagation

An informal term describing the time required for DNS changes to become visible across different resolvers and caches.

### 🖆 DNS TTL

Time to Live is a value that indicates how long a DNS record may be cached before it should be refreshed.

### 🖆 DNS Cache

A temporary store of DNS query results maintained by operating systems, browsers, applications, or DNS resolvers.

### 🖆 DNS Cache Poisoning

An attack that attempts to insert forged DNS information into a resolver's cache.

### 🖆 DNSSEC

Domain Name System Security Extensions provide cryptographic authentication of DNS data.

DNSSEC supports data integrity and origin authentication but does not encrypt DNS queries.

### 🖆 DoH

DNS over HTTPS transports DNS queries and responses through HTTPS connections.

### 🖆 DoT

DNS over TLS transports DNS queries and responses through TLS-protected connections.

### 🖆 DHCP

Dynamic Host Configuration Protocol automatically provides network configuration information to clients.

Typical configuration includes:

* IP address
* Subnet mask or prefix
* Default gateway
* DNS servers
* Lease duration

### 🖆 DHCP Server

A service that assigns IP addresses and provides network configuration to DHCP clients.

### 🖆 DHCP Client

A device or interface that requests network configuration from a DHCP server.

### 🖆 DHCP Lease

A temporary allocation of an IP address and related configuration to a DHCP client.

### 🖆 DHCP Reservation

A configuration that consistently assigns a specific IP address to a client, commonly based on its MAC address or another client identifier.

### 🖆 DHCP Scope

A defined range of IP addresses and configuration options available for allocation by a DHCP server.

### 🖆 DHCP DORA

The four main stages of the conventional DHCPv4 address-allocation process.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>Server: Discover
    Server->>Client: Offer
    Client->>Server: Request
    Server->>Client: Acknowledge

    Note over Client,Server: Client receives network configuration
```

### 🖆 DHCP Relay Agent

A device that forwards DHCP messages between clients and DHCP servers located on different IP networks.

### 🖆 DHCP Snooping

A switch security feature that monitors DHCP messages and can prevent unauthorized DHCP servers from providing network configuration.

### 🖆 NTP

Network Time Protocol synchronizes system clocks over IP networks.

### 🖆 SNTP

Simple Network Time Protocol is a simplified approach to network time synchronization that uses the NTP protocol framework.

### 🖆 SMTP

Simple Mail Transfer Protocol is used to send and relay email messages between mail servers and clients.

### 🖆 POP3

Post Office Protocol version 3 is an email retrieval protocol that commonly downloads messages from a mail server.

### 🖆 IMAP

Internet Message Access Protocol allows clients to access and manage email stored on a mail server.

### 🖆 FTP

File Transfer Protocol is a network protocol used to transfer files between clients and servers.

### 🖆 FTPS

FTP Secure is FTP protected using TLS.

### 🖆 SFTP

SSH File Transfer Protocol is a file-transfer protocol operating over SSH.

SFTP is not the same protocol as FTPS.

### 🖆 TFTP

Trivial File Transfer Protocol is a simple file-transfer protocol commonly used in network booting and device configuration environments.

### 🖆 SSH

Secure Shell is a cryptographic protocol used for secure remote login, command execution, tunneling, and file transfer.

### 🖆 Telnet

A legacy remote-terminal protocol that transmits communication without built-in encryption.

It should generally be replaced with SSH for remote administration.

### 🖆 SNMP

Simple Network Management Protocol is used to monitor and manage network devices.

### 🖆 SNMP Manager

A management system that collects information from and sends management requests to SNMP agents.

### 🖆 SNMP Agent

Software running on a managed device that exposes management information through SNMP.

### 🖆 MIB

Management Information Base is a structured collection of managed-object definitions used by SNMP.

### 🖆 OID

Object Identifier is a hierarchical identifier used to uniquely identify an object in an SNMP management information structure.

### 🖆 SNMP Trap

An unsolicited notification sent by an SNMP agent to a management system when a specified event occurs.

### 🖆 Syslog

A standard mechanism for sending and recording system log messages, commonly used by network devices and servers.

### 🖆 LDAP

Lightweight Directory Access Protocol is used to access and manage directory information services.

### 🖆 LDAPS

LDAP communication protected using TLS, commonly through a dedicated secure connection.

### 🖆 RDP

Remote Desktop Protocol is Microsoft's protocol for remote graphical desktop access.

### 🖆 SMB

Server Message Block is a network protocol used for file sharing, printer sharing, and other network services.

### 🖆 NFS

Network File System is a protocol used to access remote filesystems over a network.

### 🖆 RPC

Remote Procedure Call is a communication mechanism through which one program invokes procedures or operations on another system.

### 🖆 MQTT

Message Queuing Telemetry Transport is a lightweight publish-subscribe messaging protocol commonly used in IoT and constrained environments.

### 🖆 AMQP

Advanced Message Queuing Protocol is a messaging protocol that supports reliable message exchange between distributed applications.

### 🖆 CoAP

Constrained Application Protocol is a lightweight web-transfer protocol designed for constrained devices and networks.

### 🖆 SIP

Session Initiation Protocol is used to establish, modify, and terminate multimedia communication sessions.

### 🖆 RTP

Real-time Transport Protocol carries real-time audio and video data over IP networks.

### 🖆 RTCP

Real-time Transport Control Protocol provides monitoring and control information for RTP sessions.

### 🖆 SRTP

Secure Real-time Transport Protocol protects RTP traffic using encryption, authentication, and integrity mechanisms.

### 🖆 WebRTC

Web Real-Time Communication is a collection of browser and application technologies enabling real-time audio, video, and data communication.

### 🖆 STUN

Session Traversal Utilities for NAT helps endpoints discover their public-facing address and port mappings.

### 🖆 TURN

Traversal Using Relays around NAT provides relay services when direct peer-to-peer communication is not possible.

### 🖆 ICE

Interactive Connectivity Establishment is a framework that uses candidate gathering and connectivity checks to establish communication paths through NATs and firewalls.

# 🗁 Network Devices and Infrastructure

### 🖆 Hub

A basic Layer 1 networking device that repeats incoming electrical signals to all other ports.

Hubs do not perform MAC-based frame forwarding.

### 🖆 Switch

A networking device that forwards frames using MAC addresses and connects devices within a local network.

### 🖆 Layer 2 Switch

A switch that primarily forwards Ethernet frames using MAC address information.

### 🖆 Layer 3 Switch

A switch that supports routing functions in addition to Layer 2 switching.

### 🖆 Router

A device that connects different IP networks and forwards packets using routing information.

### 🖆 Gateway

A device or service that connects networks or systems using different addressing, routing, or communication mechanisms.

The term can also refer to a default gateway used by hosts to reach external networks.

### 🖆 Firewall

A security system that controls network traffic according to configured rules and policies.

### 🖆 Hardware Firewall

A dedicated physical appliance designed to inspect and control network traffic.

### 🖆 Software Firewall

A firewall implemented through software on an operating system, server, or virtual machine.

### 🖆 Wireless Access Point (WAP)

A device that provides wireless network connectivity and bridges wireless clients to a wired network.

### 🖆 Wireless LAN Controller (WLC)

A centralized system used to configure, manage, and monitor multiple wireless access points.

### 🖆 Modem

A device that modulates and demodulates signals to enable communication over a particular transmission medium or service.

### 🖆 ONT

Optical Network Terminal converts optical signals from a fiber access network into interfaces usable by customer equipment.

### 🖆 OLT

Optical Line Terminal is the provider-side equipment used to manage and terminate connections in a passive optical network.

### 🖆 Repeater

A device that regenerates or retransmits signals to extend communication distance.

### 🖆 Bridge

A Layer 2 device or function that connects network segments and forwards frames based on MAC addresses.

### 🖆 Network Interface Controller

Hardware or software responsible for implementing network-interface functionality.

### 🖆 Transceiver

A device that combines transmitter and receiver functionality for network communication.

### 🖆 SFP

Small Form-factor Pluggable is a modular transceiver form factor commonly used in Ethernet and fiber networking.

### 🖆 SFP+

An enhanced SFP form factor commonly used for 10 Gigabit Ethernet connections.

### 🖆 QSFP

Quad Small Form-factor Pluggable is a family of high-density transceiver form factors supporting multiple communication lanes.

### 🖆 Network Rack

A physical enclosure used to organize servers, switches, routers, patch panels, and related equipment.

### 🖆 Patch Panel

A structured cabling component that provides organized termination and interconnection points for network cables.

### 🖆 Patch Cable

A short cable used to connect network devices, patch panels, and wall outlets.

### 🖆 Structured Cabling

A standardized building-wide cabling infrastructure that supports network and telecommunications services.

### 🖆 Ethernet Cable

A cable used for wired Ethernet communication, commonly using twisted-pair copper conductors.

### 🖆 UTP

Unshielded Twisted Pair is a copper cable construction in which pairs of wires are twisted together without an overall metallic shield.

### 🖆 STP

Shielded Twisted Pair is a broad term for twisted-pair cabling that includes shielding to reduce electromagnetic interference.

### 🖆 Fiber Optic Cable

A cable that transmits data as light through optical fibers.

### 🖆 Single-Mode Fiber (SMF)

Optical fiber designed to carry light primarily through a single propagation mode, commonly used for long-distance communication.

### 🖆 Multi-Mode Fiber (MMF)

Optical fiber that supports multiple light propagation modes, commonly used for shorter-distance connections.

### 🖆 Fiber Connector

A physical connector used to join optical fiber cables or connect them to optical equipment.

Common types include LC, SC, ST, and FC.

### 🖆 LC Connector

A compact fiber-optic connector commonly used in modern data-center and enterprise networking.

### 🖆 SC Connector

A fiber-optic connector with a push-pull coupling mechanism.

### 🖆 RJ45

A common name for the 8-position modular connector interface used with Ethernet twisted-pair cabling.

### 🖆 T568A

An Ethernet cable termination wiring standard defining the pin arrangement for twisted-pair connectors.

### 🖆 T568B

Another Ethernet cable termination wiring standard with a different green/orange pair arrangement from T568A.

### 🖆 Straight-Through Cable

An Ethernet cable with matching wiring standards on both ends, commonly T568A-to-T568A or T568B-to-T568B.

### 🖆 Crossover Cable

An Ethernet cable with different transmit and receive pair arrangements on its ends, historically used to connect similar devices directly.

Modern interfaces commonly support Auto MDI-X, reducing the need for crossover cables.

### 🖆 Auto MDI-X

A feature that automatically detects and adjusts Ethernet transmit and receive pair configuration.

### 🖆 NIC Teaming

The combination of multiple network interfaces into a logical interface to provide redundancy, load distribution, or increased throughput, depending on the operating system and configuration.

### 🖆 Out-of-Band Management (OOB)

A management approach that provides a separate access path for administering network devices independently of the primary production network.

### 🖆 Console Port

A dedicated interface used for direct local or remote console-based device administration.

### 🖆 Serial Console

A console connection that uses serial communication, commonly through RS-232 or a USB-to-serial adapter.

# 🗁 Wireless Networking

### 🖆 WLAN

Wireless Local Area Network is a local network that uses wireless communication, commonly based on IEEE 802.11.

### 🖆 Wi-Fi

A family of wireless networking technologies based on IEEE 802.11 standards and certified interoperability programs.

### 🖆 IEEE 802.11

A family of standards defining wireless local area network communication.

### 🖆 Wi-Fi 4

The common marketing name for IEEE 802.11n.

### 🖆 Wi-Fi 5

The common marketing name for IEEE 802.11ac.

### 🖆 Wi-Fi 6

The common marketing name for IEEE 802.11ax.

### 🖆 Wi-Fi 6E

An extension of Wi-Fi 6 that allows compatible devices to operate in the 6 GHz band where regulations permit.

### 🖆 Wi-Fi 7

The common marketing name for IEEE 802.11be, introducing improvements such as wider channels and Multi-Link Operation.

### 🖆 SSID

Service Set Identifier is the name used to identify a wireless network.

### 🖆 BSSID

Basic Service Set Identifier identifies a specific wireless basic service set, commonly represented by an access point radio's MAC address.

### 🖆 Wireless Channel

A defined portion of radio-frequency spectrum used for wireless communication.

### 🖆 Frequency Band

A range of radio frequencies used for wireless communication.

Common Wi-Fi bands include:

* 2.4 GHz
* 5 GHz
* 6 GHz

Availability depends on regulatory requirements and supported equipment.

### 🖆 Channel Width

The amount of radio-frequency spectrum occupied by a wireless channel.

Common widths include 20 MHz, 40 MHz, 80 MHz, and 160 MHz, with additional capabilities in newer Wi-Fi standards.

### 🖆 Channel Interference

Disruption caused by overlapping or competing wireless transmissions.

### 🖆 Co-Channel Interference

Interference or contention caused by multiple wireless networks operating on the same channel.

### 🖆 Adjacent-Channel Interference

Interference caused by wireless transmissions on overlapping or nearby channels.

### 🖆 RSSI

Received Signal Strength Indicator is a measurement representing the strength of a received wireless signal.

### 🖆 SNR

Signal-to-Noise Ratio compares the strength of a desired signal with background noise.

A higher SNR generally supports more reliable wireless communication.

### 🖆 dBm

Decibel-milliwatts is a logarithmic unit used to express absolute signal power.

### 🖆 MIMO

Multiple-Input Multiple-Output uses multiple antennas to improve wireless communication capacity, reliability, or performance.

### 🖆 MU-MIMO

Multi-User Multiple-Input Multiple-Output allows compatible wireless equipment to communicate with multiple clients using multiple spatial streams.

### 🖆 OFDMA

Orthogonal Frequency-Division Multiple Access divides a channel into smaller resource units that can be allocated to multiple users.

### 🖆 Beamforming

A wireless transmission technique that directs radio energy toward a receiver to improve signal quality or performance.

### 🖆 Roaming

The process through which a wireless client moves between access points while maintaining network connectivity.

### 🖆 Fast Roaming

Wireless roaming enhancements designed to reduce authentication and reassociation delays when moving between access points.

### 🖆 WPA

Wi-Fi Protected Access is a family of wireless security mechanisms designed to protect Wi-Fi networks.

### 🖆 WPA2

A Wi-Fi security standard commonly using AES-based CCMP encryption.

### 🖆 WPA3

A newer Wi-Fi security generation that introduces stronger security mechanisms, including Simultaneous Authentication of Equals for personal networks.

### 🖆 WPA3-Personal

A WPA3 mode designed for personal wireless networks, using SAE authentication.

### 🖆 WPA3-Enterprise

A WPA3 mode intended for enterprise environments with stronger security requirements and enterprise authentication mechanisms.

### 🖆 WEP

Wired Equivalent Privacy is an obsolete and insecure wireless encryption protocol.

### 🖆 PSK

Pre-Shared Key is a secret value shared by wireless clients and an access point for authentication.

### 🖆 SAE

Simultaneous Authentication of Equals is a password-based authentication mechanism used by WPA3-Personal.

### 🖆 802.1X

An IEEE standard for port-based network access control, commonly used with enterprise Wi-Fi authentication.

### 🖆 EAP

Extensible Authentication Protocol is a framework supporting multiple authentication methods, commonly used with 802.1X.

### 🖆 RADIUS

Remote Authentication Dial-In User Service is a protocol for centralized authentication, authorization, and accounting.

### 🖆 Captive Portal

A web-based access-control mechanism that requires users to complete an authentication or acceptance process before receiving normal network access.

### 🖆 Bluetooth

A short-range wireless communication technology used for connecting peripherals and exchanging data.

### 🖆 Bluetooth Low Energy (BLE)

A Bluetooth technology designed for low-power communication, commonly used by sensors, wearables, and IoT devices.

### 🖆 NFC

Near Field Communication is a short-range wireless technology used for contactless communication and transactions.

### 🖆 Zigbee

A low-power wireless communication technology commonly used in home automation and IoT networks.

### 🖆 LoRaWAN

A low-power wide-area networking protocol designed for long-range communication with battery-powered IoT devices.

# 🗁 Network Security

### 🖆 Network Security

The policies, technologies, and practices used to protect network infrastructure, traffic, devices, and services from unauthorized access and attacks.

### 🖆 Firewall Rule

A policy specifying which network traffic should be allowed, denied, or otherwise processed.

### 🖆 Packet Filtering

A security mechanism that allows or blocks network packets based on attributes such as IP addresses, protocols, and port numbers.

### 🖆 Stateful Firewall

A firewall that tracks the state of network connections and evaluates traffic in the context of those connections.

### 🖆 Stateless Firewall

A firewall that evaluates packets independently without maintaining connection-state information.

### 🖆 Next-Generation Firewall (NGFW)

An advanced firewall that may combine stateful inspection with application awareness, intrusion prevention, identity-based policies, and other security capabilities.

### 🖆 ACL

Access Control List is a set of rules controlling which traffic or users may access a network resource.

### 🖆 Network Access Control (NAC)

A security approach that controls network access based on identity, device posture, authentication, and policy requirements.

### 🖆 IDS

Intrusion Detection System monitors activity to identify suspicious behavior or potential security violations.

### 🖆 IPS

Intrusion Prevention System detects and can actively block malicious or policy-violating network activity.

### 🖆 NIDS

Network Intrusion Detection System monitors network traffic for suspicious patterns and attacks.

### 🖆 NIPS

Network Intrusion Prevention System inspects network traffic and takes preventive actions against detected threats.

### 🖆 DPI

Deep Packet Inspection analyzes packet contents beyond basic header information, subject to encryption and inspection capabilities.

### 🖆 Network Segmentation

The division of a network into separate security or operational zones to limit unauthorized access and reduce the impact of incidents.

### 🖆 Microsegmentation

A security approach that creates fine-grained network access policies between workloads, applications, or individual services.

### 🖆 DMZ

Demilitarized Zone is a network segment used to host externally accessible services while separating them from internal trusted networks.

### 🖆 Zero Trust Network Access (ZTNA)

A security model that grants access to specific applications or resources based on verified identity, device context, and policy rather than assuming trust based on network location.

### 🖆 Zero Trust

A security principle based on continuously evaluating access rather than automatically trusting users or devices because they are inside a network boundary.

### 🖆 VPN

Virtual Private Network creates an encrypted or otherwise protected communication path across an underlying network.

### 🖆 Remote Access VPN

A VPN configuration that enables individual users or devices to connect securely to an organization's network or resources.

### 🖆 Site-to-Site VPN

A VPN connection that securely links two or more networks, commonly between offices or data centers.

### 🖆 IPsec

Internet Protocol Security is a suite of protocols used to protect IP communication through authentication, integrity, and encryption.

### 🖆 IKE

Internet Key Exchange negotiates security associations and cryptographic parameters for IPsec communication.

### 🖆 WireGuard

A modern VPN protocol designed around a relatively small cryptographic and implementation surface.

### 🖆 OpenVPN

An open-source VPN technology that uses TLS-based mechanisms to establish secure tunnels.

### 🖆 GRE

Generic Routing Encapsulation is a tunneling protocol that encapsulates one network protocol inside another.

GRE alone does not provide encryption or authentication.

### 🖆 Tunneling

The encapsulation of one protocol within another to transport traffic through an intermediate network.

### 🖆 Split Tunneling

A VPN configuration in which only selected traffic travels through the VPN while other traffic uses the local network connection.

### 🖆 Full Tunneling

A VPN configuration in which all or nearly all client network traffic is routed through the VPN.

### 🖆 NAT

Network Address Translation modifies IP address information in packet headers as traffic passes through a network device.

### 🖆 SNAT

Source Network Address Translation changes the source address of packets.

### 🖆 DNAT

Destination Network Address Translation changes the destination address of packets.

### 🖆 PAT

Port Address Translation allows multiple internal devices to share an external IP address by using different transport-layer port mappings.

### 🖆 NAT Overload

A common term for PAT, where multiple private hosts share a public IP address using translated port numbers.

### 🖆 CGNAT

Carrier-Grade Network Address Translation is a technique used by Internet service providers to share public IPv4 addresses among multiple subscribers.

### 🖆 Double NAT

A network configuration in which traffic passes through two separate NAT devices.

### 🖆 Proxy Server

An intermediary that receives requests from clients and forwards them to other services.

### 🖆 Forward Proxy

A proxy that acts on behalf of clients when they access external servers.

### 🖆 Reverse Proxy

A proxy that receives requests from clients and forwards them to backend servers.

### 🖆 Transparent Proxy

A proxy that intercepts or handles network traffic without requiring explicit proxy configuration on the client, depending on the network implementation.

### 🖆 SOCKS Proxy

A proxy protocol that relays network traffic between clients and destinations, commonly operating at a lower level than application-specific proxies.

### 🖆 WAF

Web Application Firewall protects web applications by inspecting HTTP traffic and applying rules to detect or block application-layer attacks.

### 🖆 DDoS

Distributed Denial of Service is an attack in which multiple systems generate excessive traffic or requests to overwhelm a target service or network.

### 🖆 DoS

Denial of Service is an attack intended to make a system or service unavailable to legitimate users.

### 🖆 SYN Flood

A denial-of-service attack that sends excessive TCP SYN requests to exhaust connection-handling resources.

### 🖆 DNS Amplification

A reflection-based denial-of-service technique that abuses DNS servers to generate larger responses toward a victim.

### 🖆 IP Spoofing

The act of forging the source IP address in network packets.

### 🖆 MAC Spoofing

Changing or impersonating the MAC address used by a network interface.

### 🖆 Man-in-the-Middle (MITM)

An attack in which an attacker positions themselves between communicating parties to intercept or manipulate traffic.

### 🖆 ARP Poisoning

An attack that corrupts ARP mappings to redirect local IPv4 traffic through an attacker-controlled device.

### 🖆 DNS Hijacking

An attack or unauthorized configuration change that redirects DNS queries to unintended resolvers or destinations.

### 🖆 DNS Tunneling

A technique that encodes data within DNS queries and responses to transport information through DNS infrastructure.

### 🖆 Port Scanning

The process of examining a target system to identify accessible network ports and services.

### 🖆 Network Reconnaissance

The collection of information about network devices, addressing, services, and infrastructure.

### 🖆 Packet Sniffing

Capturing and inspecting network packets for troubleshooting, monitoring, or security analysis.

### 🖆 Promiscuous Mode

A network-interface mode that allows an interface to receive frames beyond those addressed specifically to it, subject to the capabilities of the network and adapter.

### 🖆 SPAN

Switched Port Analyzer is a switch feature that mirrors selected traffic to a monitoring port.

### 🖆 Port Mirroring

The copying of network traffic from selected switch ports or VLANs to another port for monitoring or analysis.

### 🖆 TAP

A network TAP is a device that provides a copy of network traffic for monitoring and analysis.

### 🖆 MAC Filtering

A network access-control technique that allows or blocks devices based on MAC addresses.

MAC filtering is not strong authentication because MAC addresses can be spoofed.

### 🖆 Honeypot

A deliberately exposed system or service designed to attract, detect, and study unauthorized activity.

### 🖆 Honeynet

A network of honeypots designed to observe and analyze malicious activity.

# 🗁 Network Address Translation and Connectivity

### 🖆 Internet Service Provider (ISP)

An organization that provides Internet connectivity and related networking services.

### 🖆 Bandwidth Throttling

The intentional limitation of network transfer rates by a service provider, network administrator, or application.

### 🖆 Peering

An arrangement in which two networks exchange traffic directly, typically without paying transit fees for that exchanged traffic.

### 🖆 Transit Provider

A network provider that offers access to other networks and the broader Internet.

### 🖆 Internet Exchange Point (IXP)

A physical infrastructure where multiple networks interconnect to exchange Internet traffic.

### 🖆 Last Mile

The final portion of a telecommunications network connecting an ISP's infrastructure to a customer location.

### 🖆 Fiber-to-the-Home (FTTH)

A broadband access technology that delivers optical fiber connectivity directly to a residence.

### 🖆 Fiber-to-the-Building (FTTB)

A broadband access architecture in which fiber reaches a building, with another medium used for the remaining connection to individual units.

### 🖆 Broadband

High-capacity Internet access that supports relatively high data transmission rates.

### 🖆 Leased Line

A dedicated telecommunications connection provided to an organization, typically with defined service characteristics.

### 🖆 Dedicated Internet Access (DIA)

An Internet service offering dedicated bandwidth and service-level commitments, depending on the provider contract.

### 🖆 Public IP Assignment

The allocation of a public IP address to a customer or network.

It may be static or dynamic.

### 🖆 Static IP Address

An IP address configured to remain consistent rather than being dynamically assigned from a changing pool.

### 🖆 Dynamic IP Address

An IP address assigned automatically and potentially changed over time.

### 🖆 Dynamic DNS (DDNS)

A service that automatically updates DNS records when the public IP address associated with a hostname changes.

### 🖆 CGNAT Address Space

The shared IPv4 address range `100.64.0.0/10`, reserved for carrier-grade NAT deployments.

It is not part of the RFC 1918 private address ranges.

### 🖆 Hairpin NAT

A NAT behavior that allows an internal client to access an internal service using the service's external or public address.

It is also known as NAT loopback.

### 🖆 NAT Traversal

Techniques that help communication endpoints establish connectivity through NAT devices.

### 🖆 STUN Server

A server that helps a client discover its public-facing IP address and port mapping.

### 🖆 TURN Server

A relay server that forwards traffic between endpoints when direct communication through NAT or firewall boundaries is unavailable.

# 🗁 Network Virtualization and Cloud Networking

### 🖆 Network Virtualization

The creation of logical network resources independent of the underlying physical networking hardware.

### 🖆 Virtual Network

A logically isolated network implemented through software-defined networking or cloud infrastructure.

### 🖆 Virtual Switch

A software-based switch that connects virtual machines, containers, or virtual network interfaces.

### 🖆 Virtual Router

A software-based router that performs routing functions within a virtualized environment.

### 🖆 vNIC

A virtual Network Interface Card presented to a virtual machine or workload.

### 🖆 vLAN Interface (SVI)

A Switch Virtual Interface is a Layer 3 logical interface associated with a VLAN on a multilayer switch.

### 🖆 Overlay Network

A logical network built on top of an existing physical or underlay network.

### 🖆 Underlay Network

The underlying physical or foundational network that carries traffic for an overlay network.

### 🖆 VXLAN

Virtual Extensible LAN is an overlay networking technology that encapsulates Layer 2 Ethernet frames within UDP packets to extend Layer 2 connectivity across Layer 3 networks.

### 🖆 VNI

VXLAN Network Identifier is a 24-bit identifier used to distinguish VXLAN segments.

### 🖆 SDN

Software-Defined Networking separates network control decisions from packet-forwarding functions to enable centralized or programmable network management.

### 🖆 SDN Controller

A software component that manages network behavior and communicates policies or forwarding information to network devices.

### 🖆 SD-WAN

Software-Defined Wide Area Network uses software-based policy and centralized management to control connectivity across geographically distributed networks.

### 🖆 WAN

Wide Area Network connects networks across large geographic areas.

### 🖆 LAN

Local Area Network connects devices within a limited geographic area, such as an office, home, or building.

### 🖆 MAN

Metropolitan Area Network connects multiple local networks across a city or metropolitan region.

### 🖆 PAN

Personal Area Network connects devices within a small area around an individual, commonly using Bluetooth or similar technologies.

### 🖆 CAN

Campus Area Network connects multiple local networks across a campus or organizational site.

### 🖆 VPN Gateway

A network device or service that terminates and manages VPN connections.

### 🖆 VPC

Virtual Private Cloud is an isolated virtual network environment provided by a cloud platform.

### 🖆 VNet

Virtual Network is a logically isolated network resource, commonly used in Microsoft Azure.

### 🖆 Subnet in Cloud Networking

A logical subdivision of a cloud virtual network used to organize resources, addressing, routing, and security policies.

### 🖆 Internet Gateway

A cloud networking component that provides a path between a virtual network and the public Internet.

### 🖆 NAT Gateway

A managed networking component that allows resources in private subnets to initiate outbound connections without requiring direct public IP addresses.

### 🖆 Route Table in Cloud Networking

A set of routing rules that determines where network traffic is directed within a cloud virtual network.

### 🖆 Security Group

A virtual firewall associated with cloud resources or network interfaces that controls allowed inbound and outbound traffic.

### 🖆 Network ACL

A network access-control mechanism that applies allow or deny rules at a subnet boundary in supported cloud environments.

### 🖆 Private Subnet

A subnet configured without a direct route for inbound Internet-initiated connectivity.

It may still have outbound Internet access through a NAT gateway or another controlled path.

### 🖆 Public Subnet

A subnet with a route to an Internet gateway or equivalent Internet connectivity component.

A public subnet does not automatically make every resource publicly reachable; addressing and security policies also matter.

### 🖆 Private Endpoint

A network interface or private connectivity mechanism that allows access to a service through private network addressing.

### 🖆 VPC Peering

A connection that allows communication between two virtual private cloud networks, subject to platform routing and policy limitations.

### 🖆 Transit Gateway

A centralized cloud networking component that connects multiple virtual networks and external network environments.

### 🖆 Direct Connect

A dedicated network connection between an organization and a cloud provider, using provider-specific connectivity services.

### 🖆 ExpressRoute

Microsoft Azure's private connectivity service for connecting on-premises infrastructure to Azure.

### 🖆 Cloud Interconnect

A family of dedicated connectivity services for connecting private networks to cloud infrastructure.

### 🖆 Private Link

A cloud networking capability that enables private connectivity to supported services without exposing traffic through public Internet endpoints.

### 🖆 Service Mesh

An infrastructure layer that manages service-to-service communication in distributed applications.

Common capabilities include traffic management, service identity, encryption, retries, and telemetry.

### 🖆 Sidecar Proxy

A proxy deployed alongside an application workload to handle or manage network communication.

### 🖆 East-West Traffic

Network traffic exchanged between services or workloads within the same data center, cluster, or cloud environment.

### 🖆 North-South Traffic

Network traffic entering or leaving a data center, cluster, or cloud environment.

### 🖆 Container Network

The networking environment that allows containers to communicate with one another, the host, and external systems.

### 🖆 CNI

Container Network Interface is a specification and plugin ecosystem for configuring network connectivity for containers.

### 🖆 Container Network Interface Plugin

A component that implements container networking functions such as interface creation, IP assignment, and network connectivity.

### 🖆 Pod Network

The network environment through which Kubernetes pods communicate.

### 🖆 ClusterIP

A Kubernetes Service type that exposes an application through an internal cluster IP address.

### 🖆 NodePort

A Kubernetes Service type that exposes a service on a port on each cluster node.

### 🖆 LoadBalancer Service

A Kubernetes Service type that provisions or integrates with an external load balancer when supported by the environment.

### 🖆 Ingress

A Kubernetes API resource that defines HTTP and HTTPS routing rules for external access to services.

### 🖆 Ingress Controller

A component that implements Kubernetes Ingress rules and manages incoming application traffic.

### 🖆 Network Policy

A Kubernetes resource that controls permitted network communication between selected pods and, depending on implementation, other network endpoints.

### 🖆 Overlay CNI

A container networking implementation that creates an overlay network across cluster nodes.

### 🖆 eBPF

Extended Berkeley Packet Filter is a Linux kernel technology that allows verified programs to run in kernel contexts for purposes including networking, observability, and security.

### 🖆 Cilium

A networking, observability, and security solution that uses eBPF for Kubernetes and other Linux networking environments.

### 🖆 Calico

A networking and network-policy solution commonly used in Kubernetes environments.

# 🗁 Network Load Balancing and High Availability

### 🖆 Load Balancer

A component that distributes incoming network or application traffic across multiple backend servers or services.

### 🖆 Layer 4 Load Balancing

Load balancing based on transport-layer information such as IP addresses and TCP or UDP ports.

### 🖆 Layer 7 Load Balancing

Load balancing based on application-layer information such as HTTP hostnames, paths, headers, or cookies.

### 🖆 Reverse Proxy Load Balancer

A reverse proxy that distributes incoming client requests across backend application servers.

### 🖆 Hardware Load Balancer

A dedicated physical appliance designed to distribute network or application traffic.

### 🖆 Software Load Balancer

A software-based service or application that distributes traffic among backend systems.

### 🖆 DNS Load Balancing

A technique that returns different DNS responses to distribute clients across multiple service endpoints.

### 🖆 Round Robin

A scheduling method that distributes requests sequentially across available backend servers.

### 🖆 Weighted Round Robin

A scheduling method that distributes requests according to configured weights assigned to backend servers.

### 🖆 Least Connections

A load-balancing algorithm that directs new connections to the backend with the fewest active connections, subject to the implementation.

### 🖆 IP Hash

A load-balancing method that uses client IP information to select a backend server.

### 🖆 Sticky Session

A configuration that attempts to direct requests from the same client or session to the same backend server.

### 🖆 Session Persistence

A load-balancing capability that maintains client-to-backend affinity across multiple requests.

### 🖆 Health Check

A test performed to determine whether a service or backend is operational and eligible to receive traffic.

### 🖆 Active Health Check

A health check in which a monitoring component actively sends requests or probes to a service.

### 🖆 Passive Health Check

A health check that evaluates backend health based on observed traffic, connection failures, or response behavior.

### 🖆 Failover

The process of switching to a standby component or alternative path when the primary component fails.

### 🖆 High Availability (HA)

An architecture designed to minimize service interruption through redundancy, monitoring, and automated or controlled failover.

### 🖆 Active-Active

An architecture in which multiple systems operate simultaneously and share production traffic.

### 🖆 Active-Passive

An architecture in which one system handles production traffic while another remains available as a standby.

### 🖆 VRRP

Virtual Router Redundancy Protocol provides a virtual default-gateway address that can move between routers to support gateway availability.

### 🖆 HSRP

Hot Standby Router Protocol is a Cisco-developed gateway redundancy protocol.

### 🖆 Gateway Redundancy

The use of multiple routers or Layer 3 devices to provide continued default-gateway service when one device becomes unavailable.

### 🖆 Anycast Load Distribution

A traffic-distribution method that uses the same IP address across multiple network locations and relies on routing decisions to select a destination.

# 🗁 Network Monitoring and Troubleshooting

### 🖆 Network Monitoring

The continuous observation of network devices, services, links, and traffic to identify performance problems and failures.

### 🖆 Network Observability

The ability to understand network behavior using telemetry such as metrics, logs, traces, packet data, and flow records.

### 🖆 Network Telemetry

The collection and transmission of operational data from network devices and services.

### 🖆 SNMP Monitoring

The collection of device information through SNMP, commonly including interface status, traffic counters, and hardware health.

### 🖆 Flow Monitoring

The analysis of network traffic metadata to understand communication patterns, volume, and traffic distribution.

### 🖆 NetFlow

A network flow export technology originally developed by Cisco and widely used for traffic analysis.

### 🖆 IPFIX

Internet Protocol Flow Information Export is a standard for exporting network flow information.

### 🖆 sFlow

A sampling-based technology for monitoring network traffic and device counters.

### 🖆 Packet Capture

The process of recording network packets for analysis and troubleshooting.

### 🖆 PCAP

Packet Capture is a commonly used file format and library ecosystem for storing and processing captured network packets.

### 🖆 Wireshark

A network protocol analyzer used to capture and inspect network traffic.

### 🖆 tcpdump

A command-line packet capture and analysis utility commonly used on Unix-like systems.

### 🖆 Network Baseline

A documented representation of normal network behavior, performance, and traffic patterns.

### 🖆 Interface Utilization

The proportion of an interface's available bandwidth being used during a measurement period.

### 🖆 Interface Error

A counter or condition indicating transmission or reception problems on a network interface.

### 🖆 CRC Error

A frame validation error caused by a mismatch in the calculated and received Cyclic Redundancy Check value.

### 🖆 Duplex Mismatch

A condition in which two connected Ethernet interfaces operate with incompatible duplex settings.

### 🖆 Full Duplex

A communication mode that allows simultaneous transmission and reception.

### 🖆 Half Duplex

A communication mode in which transmission and reception cannot occur simultaneously.

### 🖆 Auto-Negotiation

An Ethernet mechanism through which connected interfaces negotiate supported link capabilities such as speed and duplex.

### 🖆 Link Speed

The negotiated or configured data rate of a network interface.

### 🖆 Link Status

The operational state of a network connection, such as up or down.

### 🖆 Packet Analyzer

A tool that captures, decodes, and inspects network packets.

### 🖆 Network Scanner

A tool that discovers hosts, open ports, and services on a network.

### 🖆 Nmap

A network discovery and security auditing utility used to identify hosts, services, and network characteristics.

### 🖆 MTR

My Traceroute combines aspects of ping and traceroute to provide ongoing path and packet-loss observations.

### 🖆 Path Analysis

The examination of the route and network conditions between a source and destination.

### 🖆 DNS Lookup

A query that retrieves DNS information for a hostname or IP address.

### 🖆 Connection Timeout

A condition in which a connection attempt or network operation does not complete within the configured time limit.

### 🖆 Connection Refused

A condition in which a connection attempt is actively rejected, commonly because no service is listening or a device explicitly rejects the request.

### 🖆 Connection Reset

A condition in which an established or attempted connection is terminated using a reset signal or equivalent mechanism.

### 🖆 Network Unreachable

An error indicating that the destination network cannot currently be reached through the available routing configuration.

### 🖆 Host Unreachable

An error indicating that a particular destination host cannot be reached.

### 🖆 Name Resolution Failure

A failure to translate a hostname into the required address or DNS information.

### 🖆 Asymmetric Routing

A routing condition in which forward and return traffic use different network paths.

### 🖆 Blackhole Routing

A routing technique that intentionally discards traffic destined for a particular route or address.

### 🖆 Null Route

A route that directs matching traffic to a discard destination.

### 🖆 Sinkhole

A network destination used to redirect suspicious or malicious traffic for monitoring, containment, or analysis.

### 🖆 MTU Black Hole

A connectivity problem in which packets larger than the supported path MTU are silently dropped because required error signaling is blocked or unavailable.

### 🖆 Intermittent Connectivity

A condition in which network communication works inconsistently, with repeated periods of success and failure.

### 🖆 Flapping

Repeated changes in the operational state of a network interface, route, or connection.

### 🖆 Link Flapping

A network link repeatedly transitioning between up and down states.

### 🖆 Packet Duplication

A condition in which the same packet is delivered more than once.

### 🖆 Out-of-Order Delivery

A condition in which packets arrive in a different order from the order in which they were transmitted.

### 🖆 Retransmission

The repeated transmission of data because the original transmission was lost, delayed, or not acknowledged as expected.

### 🖆 Service-Level Agreement (SLA)

A formal agreement defining expected service availability, performance, support, and other operational commitments.

### 🖆 Service-Level Objective (SLO)

A measurable reliability or performance target for a service.

### 🖆 Service-Level Indicator (SLI)

A metric used to measure a service's actual performance against an SLO.

### 🖆 Mean Time to Repair (MTTR)

A metric representing the average time required to restore a failed system or service.

### 🖆 Mean Time Between Failures (MTBF)

A reliability metric representing the average operating time between failures of a repairable system.

# 🗁 Network Performance and Traffic Engineering

### 🖆 Quality of Service (QoS)

A collection of techniques used to classify, prioritize, shape, or manage network traffic according to service requirements.

### 🖆 Quality of Experience (QoE)

A measure of the perceived quality of a service from the user's perspective.

### 🖆 Traffic Classification

The process of identifying traffic categories based on attributes such as addresses, ports, protocols, or application information.

### 🖆 Traffic Prioritization

The assignment of different forwarding priorities to traffic classes.

### 🖆 Traffic Shaping

A traffic-management technique that controls the transmission rate by buffering and scheduling packets.

### 🖆 Traffic Policing

A mechanism that enforces traffic-rate limits by dropping or remarking traffic that exceeds configured thresholds.

### 🖆 Rate Limiting

The restriction of the number or volume of requests or packets allowed during a defined period.

### 🖆 Congestion Avoidance

Techniques designed to detect or anticipate congestion and reduce the probability of queue overflow.

### 🖆 Queue Management

The management of packets waiting for transmission through a network interface or forwarding device.

### 🖆 Bufferbloat

Excessive latency caused by oversized or poorly managed network buffers that remain heavily queued during congestion.

### 🖆 RED

Random Early Detection is a queue-management technique that probabilistically drops or marks packets before a queue becomes full.

### 🖆 CoDel

Controlled Delay is an active queue-management algorithm designed to control excessive queueing delay.

### 🖆 AQM

Active Queue Management refers to techniques that proactively manage packet queues to reduce latency and congestion.

### 🖆 ECN

Explicit Congestion Notification allows network devices to indicate congestion through packet markings rather than relying exclusively on packet drops.

### 🖆 DiffServ

Differentiated Services is a framework for classifying and handling IP traffic according to service classes.

### 🖆 DSCP

Differentiated Services Code Point is a field in the IP header used to classify packets for differentiated service handling.

### 🖆 CoS

Class of Service is a classification mechanism commonly associated with Layer 2 traffic prioritization.

### 🖆 Traffic Engineering

The practice of optimizing network traffic paths and resource utilization according to performance, capacity, and policy requirements.

### 🖆 MPLS Traffic Engineering

A set of techniques that uses MPLS capabilities to establish traffic paths according to bandwidth, topology, and policy requirements.

### 🖆 Bandwidth Reservation

The allocation of network capacity for a particular traffic flow or service.

### 🖆 Oversubscription

A design condition in which the total potential demand exceeds the available shared network capacity.

### 🖆 Contention Ratio

A ratio describing how many users or services share a common network resource.

### 🖆 Packet Scheduling

The process of determining which queued packets are transmitted next.

### 🖆 Fair Queuing

A scheduling approach that distributes network resources fairly among traffic flows.

# 🗁 Network Architecture and Design

### 🖆 Three-Tier Network Architecture

A hierarchical network design consisting of three main layers:

* **Core:** Provides high-speed backbone connectivity.
* **Distribution:** Aggregates access-layer connections and applies routing or policy.
* **Access:** Connects end-user devices and local systems.

### 🖆 Core Layer

The central network layer responsible for high-speed connectivity between distribution components and major network segments.

### 🖆 Distribution Layer

The network layer that aggregates access switches and commonly applies routing, policy, and traffic-control functions.

### 🖆 Access Layer

The network layer that connects endpoint devices, such as computers, printers, wireless access points, and IP phones.

### 🖆 Collapsed Core

A network design that combines core and distribution functions into a single layer.

### 🖆 Spine-Leaf Architecture

A data-center network topology in which every leaf switch connects to every spine switch, providing predictable paths and scalable connectivity.

### 🖆 Leaf Switch

A switch in a spine-leaf architecture that connects servers, endpoints, and other edge devices.

### 🖆 Spine Switch

A switch in a spine-leaf architecture that interconnects leaf switches.

### 🖆 East-West Network Design

An architecture optimized for communication between workloads and services within the same infrastructure environment.

### 🖆 North-South Network Design

An architecture focused on communication entering or leaving an infrastructure environment.

### 🖆 Flat Network

A network design with limited internal segmentation or hierarchical separation.

### 🖆 Hierarchical Network

A network design that organizes devices and functions into structured layers.

### 🖆 Campus Network

An enterprise network that connects buildings, departments, users, and shared services across a campus.

### 🖆 Data Center Network

A network infrastructure designed to connect servers, storage, security appliances, and other systems within a data center.

### 🖆 Edge Network

Network infrastructure positioned close to end users, devices, or data sources to reduce latency and support distributed services.

### 🖆 Edge Computing

A computing architecture that processes data closer to its source or destination rather than relying entirely on centralized cloud or data-center infrastructure.

### 🖆 Network Convergence

The integration of multiple services, such as data, voice, and video, over a shared network infrastructure.

### 🖆 Converged Network

A network that carries multiple types of communication traffic over a common infrastructure.

### 🖆 Multihoming

Connecting a device or network to multiple independent network paths or providers for redundancy, resilience, or traffic management.

### 🖆 Network Isolation

The separation of network traffic or resources to prevent unintended communication between systems.

### 🖆 Network Boundary

A logical or physical point separating one network, security zone, or administrative domain from another.

### 🖆 Network Perimeter

The boundary between an organization's internal network and external networks.

### 🖆 Perimeter Security

Security controls applied at network boundaries to protect internal resources from external threats.

### 🖆 Defense in Depth

A security strategy that uses multiple layers of controls so that the failure of one control does not expose the entire environment.

# 🗁 Common Networking Abbreviations

| Abbreviation | Full Form |
|---|---|
| ACL | Access Control List |
| AP | Access Point |
| APIPA | Automatic Private IP Addressing |
| ARP | Address Resolution Protocol |
| AS | Autonomous System |
| ASN | Autonomous System Number |
| BGP | Border Gateway Protocol |
| BLE | Bluetooth Low Energy |
| BSSID | Basic Service Set Identifier |
| CA | Certificate Authority |
| CAN | Campus Area Network |
| CNI | Container Network Interface |
| CoS | Class of Service |
| CIDR | Classless Inter-Domain Routing |
| DHCP | Dynamic Host Configuration Protocol |
| DIA | Dedicated Internet Access |
| DMZ | Demilitarized Zone |
| DNS | Domain Name System |
| DoH | DNS over HTTPS |
| DoS | Denial of Service |
| DoT | DNS over TLS |
| DDoS | Distributed Denial of Service |
| DSCP | Differentiated Services Code Point |
| DSL | Digital Subscriber Line |
| ECMP | Equal-Cost Multi-Path |
| EAP | Extensible Authentication Protocol |
| ECN | Explicit Congestion Notification |
| FTTH | Fiber-to-the-Home |
| FTP | File Transfer Protocol |
| FTPS | FTP Secure |
| GRE | Generic Routing Encapsulation |
| HA | High Availability |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| ICMP | Internet Control Message Protocol |
| IDS | Intrusion Detection System |
| IEEE | Institute of Electrical and Electronics Engineers |
| IKE | Internet Key Exchange |
| IMAP | Internet Message Access Protocol |
| IP | Internet Protocol |
| IPFIX | IP Flow Information Export |
| IPS | Intrusion Prevention System |
| IPsec | Internet Protocol Security |
| ISP | Internet Service Provider |
| IXP | Internet Exchange Point |
| LAN | Local Area Network |
| LACP | Link Aggregation Control Protocol |
| LDAP | Lightweight Directory Access Protocol |
| LDAPS | LDAP over TLS |
| LSA | Link-State Advertisement |
| LSDB | Link-State Database |
| MAC | Media Access Control |
| MAN | Metropolitan Area Network |
| MIB | Management Information Base |
| MITM | Man-in-the-Middle |
| MPLS | Multiprotocol Label Switching |
| MSS | Maximum Segment Size |
| MTU | Maximum Transmission Unit |
| NAT | Network Address Translation |
| NAC | Network Access Control |
| NDP | Neighbor Discovery Protocol |
| NGFW | Next-Generation Firewall |
| NIC | Network Interface Card |
| NIDS | Network Intrusion Detection System |
| NIPS | Network Intrusion Prevention System |
| NTP | Network Time Protocol |
| OID | Object Identifier |
| OLT | Optical Line Terminal |
| ONT | Optical Network Terminal |
| OOB | Out-of-Band |
| OSPF | Open Shortest Path First |
| PAN | Personal Area Network |
| PAT | Port Address Translation |
| PCAP | Packet Capture |
| PBR | Policy-Based Routing |
| PoE | Power over Ethernet |
| POP3 | Post Office Protocol version 3 |
| QoS | Quality of Service |
| QoE | Quality of Experience |
| QUIC | Quick UDP Internet Connections |
| RADIUS | Remote Authentication Dial-In User Service |
| RDP | Remote Desktop Protocol |
| RIP | Routing Information Protocol |
| RPC | Remote Procedure Call |
| RSTP | Rapid Spanning Tree Protocol |
| RTP | Real-time Transport Protocol |
| RTCP | Real-time Transport Control Protocol |
| RTT | Round-Trip Time |
| SFP | Small Form-factor Pluggable |
| SFP+ | Enhanced Small Form-factor Pluggable |
| SIP | Session Initiation Protocol |
| SLA | Service-Level Agreement |
| SLI | Service-Level Indicator |
| SLO | Service-Level Objective |
| SMB | Server Message Block |
| SMTP | Simple Mail Transfer Protocol |
| SNAT | Source Network Address Translation |
| SNMP | Simple Network Management Protocol |
| SNR | Signal-to-Noise Ratio |
| SSH | Secure Shell |
| SSID | Service Set Identifier |
| STP | Spanning Tree Protocol |
| SFTP | SSH File Transfer Protocol |
| TFTP | Trivial File Transfer Protocol |
| TLS | Transport Layer Security |
| TTL | Time to Live |
| UDP | User Datagram Protocol |
| ULA | Unique Local Address |
| UTP | Unshielded Twisted Pair |
| VLAN | Virtual Local Area Network |
| VLSM | Variable Length Subnet Masking |
| VPN | Virtual Private Network |
| VRF | Virtual Routing and Forwarding |
| VRRP | Virtual Router Redundancy Protocol |
| WAN | Wide Area Network |
| WAF | Web Application Firewall |
| WAP | Wireless Access Point |
| WEP | Wired Equivalent Privacy |
| WLC | Wireless LAN Controller |
| WLAN | Wireless Local Area Network |
| WPA | Wi-Fi Protected Access |
| X.509 | Public Key Certificate Standard |
| ZTNA | Zero Trust Network Access |

# 🗁 Networking Troubleshooting Terminology

### 🖆 Physical Layer Problem

A connectivity issue caused by physical components such as cables, connectors, network adapters, transceivers, or power.

### 🖆 Layer 2 Problem

A connectivity issue involving Ethernet frames, MAC addresses, VLANs, switching, or spanning-tree behavior.

### 🖆 Layer 3 Problem

A connectivity issue involving IP addressing, subnet masks, gateways, routing, or packet forwarding.

### 🖆 Layer 4 Problem

A connectivity issue involving TCP, UDP, ports, connection establishment, or transport-layer filtering.

### 🖆 Application Layer Problem

A problem involving application protocols, service configuration, authentication, application dependencies, or request processing.

### 🖆 Cable Fault

A physical cabling problem caused by damage, incorrect termination, poor connections, or unsuitable cable characteristics.

### 🖆 Link Negotiation Failure

A failure to establish compatible link settings between connected network interfaces.

### 🖆 Duplicate IP Address

A condition in which two or more devices use the same IP address within the same network scope, potentially causing communication problems.

### 🖆 IP Conflict

Another term for an IP address duplication condition.

### 🖆 Incorrect Subnet Mask

A configuration error that causes a host to incorrectly determine whether a destination is local or remote.

### 🖆 Incorrect Default Gateway

A configuration error that prevents a host from reaching destinations outside its local subnet.

### 🖆 DNS Misconfiguration

An incorrect DNS server, search domain, record, or resolver configuration that causes name-resolution failures.

### 🖆 DHCP Failure

A condition in which a client cannot obtain or renew its expected DHCP configuration.

### 🖆 Routing Misconfiguration

An incorrect route, routing policy, or next-hop configuration that causes traffic to follow an unintended path or become unreachable.

### 🖆 Firewall Blocking

A condition in which firewall policies prevent required traffic from reaching its destination.

### 🖆 Asymmetric Firewall Routing

A condition in which forward and return traffic traverse different firewall paths, potentially causing stateful inspection to reject otherwise valid traffic.

### 🖆 MTU Mismatch

A condition in which connected network segments or devices support incompatible packet sizes.

### 🖆 Wireless Dead Zone

An area with insufficient wireless coverage for reliable communication.

### 🖆 Signal Attenuation

The reduction in signal strength as it travels through a communication medium.

### 🖆 Electromagnetic Interference (EMI)

Disruption caused by electromagnetic energy from nearby equipment or communication systems.

### 🖆 Crosstalk

Unwanted signal coupling between adjacent communication channels or cable pairs.

### 🖆 DNS Resolution Delay

A delay caused by slow or unsuccessful DNS query processing.

### 🖆 High Latency

A condition in which network communication experiences excessive delay.

### 🖆 High Jitter

A condition in which packet delay varies significantly, potentially degrading real-time communication.

### 🖆 High Packet Loss

A condition in which an excessive proportion of transmitted packets fail to reach their destination.

### 🖆 Bandwidth Saturation

A condition in which network traffic consumes most or all available link capacity.

### 🖆 Intermittent Packet Loss

A condition in which packets are dropped irregularly rather than continuously.

### 🖆 Route Flapping

Repeated changes in route availability or preference that can destabilize network traffic.

### 🖆 DNS NXDOMAIN

A DNS response code indicating that the requested domain name does not exist.

### 🖆 DNS SERVFAIL

A DNS response code indicating that the DNS server failed to complete the query successfully.

### 🖆 DNS REFUSED

A DNS response code indicating that the DNS server refused to process the query.

### 🖆 TCP Connection Timeout

A condition in which a TCP connection attempt does not complete within the configured timeout.

### 🖆 TCP Connection Refused

A condition in which a connection attempt receives an explicit rejection, commonly through a TCP reset.

### 🖆 Packet Fragmentation

The division of an IP packet into smaller fragments when required by the network's packet-size constraints.

IPv4 and IPv6 handle fragmentation differently. IPv6 routers do not fragment packets in transit.

### 🖆 Fragment Reassembly

The process of reconstructing an original IP packet from its fragments at the receiving endpoint.

### 🖆 ICMP Filtering

A network policy that blocks or limits ICMP messages.

Blocking all ICMP traffic indiscriminately can interfere with diagnostics and Path MTU Discovery.

### 🖆 Connection Tracking

A firewall or network-device function that maintains information about active connections and their states.

### 🖆 Session Exhaustion

A condition in which a device reaches its maximum supported number of tracked or active sessions.

### 🖆 Resource Exhaustion

A condition in which a network device runs out of an essential resource, such as memory, CPU capacity, connection slots, or buffer space.

# 🗁 Practical Networking Commands

### 🖆 `ip`

A Linux command for inspecting and configuring network interfaces, addresses, routes, and neighboring devices.

```bash
# Show network interfaces
ip link show

# Show IP addresses
ip addr show

# Show routing table
ip route show

# Show neighbor table
ip neigh show

# Display interface statistics
ip -s link show
```

### 🖆 `ifconfig`

A legacy Unix-like command for displaying or configuring network interfaces.

```bash
ifconfig
```

Modern Linux systems generally prefer the `ip` command.

### 🖆 `ping`

Tests network reachability and reports round-trip timing where responses are received.

```bash
ping 192.168.1.1
ping example.com
```

### 🖆 `traceroute`

Displays intermediate network hops toward a destination.

```bash
traceroute example.com
```

### 🖆 `tracert`

The Windows utility for tracing the route to a destination.

```powershell
tracert example.com
```

### 🖆 `mtr`

Combines continuous ping and route tracing.

```bash
mtr example.com
```

### 🖆 `nslookup`

Queries DNS servers for domain information.

```bash
nslookup example.com
nslookup example.com 1.1.1.1
```

### 🖆 `dig`

A flexible DNS lookup utility.

```bash
dig example.com
dig example.com A
dig example.com MX
dig example.com NS
dig -x 192.0.2.10
```

### 🖆 `host`

A command-line utility for performing DNS lookups.

```bash
host example.com
host 192.0.2.10
```

### 🖆 `curl`

Transfers data using supported protocols and is commonly used to test HTTP services.

```bash
curl -I https://example.com
curl -v https://example.com
curl -4 https://example.com
curl -6 https://example.com
```

### 🖆 `wget`

A command-line utility for retrieving content over supported network protocols.

```bash
wget https://example.com
```

### 🖆 `ss`

Displays socket statistics and active network connections on Linux.

```bash
ss -tuln
ss -tunap
ss -s
```

### 🖆 `netstat`

A legacy utility for displaying network connections, routing tables, and interface statistics.

```bash
netstat -tuln
netstat -rn
```

### 🖆 `ipconfig`

A Windows command for displaying and managing IP configuration.

```powershell
ipconfig
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns
```

### 🖆 `Get-NetIPConfiguration`

A PowerShell command for inspecting Windows IP configuration.

```powershell
Get-NetIPConfiguration
```

### 🖆 `Get-NetAdapter`

A PowerShell command for displaying network adapters.

```powershell
Get-NetAdapter
```

### 🖆 `Get-NetRoute`

A PowerShell command for displaying network routes.

```powershell
Get-NetRoute
```

### 🖆 `Test-NetConnection`

A PowerShell utility for testing connectivity to a remote host and TCP port.

```powershell
Test-NetConnection example.com
Test-NetConnection example.com -Port 443
```

### 🖆 `arp`

A legacy command for displaying and managing the IPv4 ARP cache on supported systems.

```bash
arp -a
```

### 🖆 `ip neigh`

Displays and manages neighbor information on Linux, including IPv4 ARP and IPv6 Neighbor Discovery entries.

```bash
ip neigh show
```

### 🖆 `route`

A legacy command for inspecting or configuring IP routing tables.

```bash
route -n
```

Modern Linux systems generally prefer `ip route`.

### 🖆 `tcpdump`

Captures and filters network packets.

```bash
# Capture packets on an interface
sudo tcpdump -i eth0

# Capture traffic for a specific host
sudo tcpdump -i eth0 host 192.168.1.10

# Capture traffic on TCP port 443
sudo tcpdump -i eth0 tcp port 443

# Write capture to a file
sudo tcpdump -i eth0 -w capture.pcap
```

### 🖆 `nmap`

Scans hosts and ports to discover network services.

```bash
# Scan a host
nmap 192.168.1.10

# Scan a specific port
nmap -p 443 192.168.1.10

# Discover active hosts in a subnet
nmap -sn 192.168.1.0/24
```

Only scan systems and networks for which you have authorization.

### 🖆 `ethtool`

Displays and configures Ethernet interface parameters on Linux.

```bash
# Display interface information
sudo ethtool eth0

# Display negotiated speed and duplex
sudo ethtool eth0

# Display driver information
sudo ethtool -i eth0
```

### 🖆 `nmcli`

A command-line interface for managing NetworkManager connections and network devices.

```bash
# Show device status
nmcli device status

# Show active connections
nmcli connection show --active

# Display network information
nmcli device show
```

### 🖆 `iw`

A Linux utility for inspecting and managing wireless devices and configuration.

```bash
iw dev
iw dev wlan0 link
iw list
```

### 🖆 `resolvectl`

A command-line utility for inspecting and managing systemd-resolved DNS configuration.

```bash
resolvectl status
resolvectl query example.com
```

### 🖆 `openssl s_client`

A diagnostic utility for inspecting TLS connections and certificates.

```bash
openssl s_client -connect example.com:443 -servername example.com
```

### 🖆 `nc`

Netcat is a networking utility commonly used to test TCP or UDP connectivity and transfer data.

```bash
# Test a TCP connection
nc -vz example.com 443

# Listen on a TCP port
nc -l 8080
```

### 🖆 `telnet`

A command-line client that can be used to test basic TCP connectivity when available.

```bash
telnet example.com 443
```

Telnet does not provide TLS encryption. A successful connection only establishes that the TCP connection was accepted; it does not validate the application protocol.

# 🗁 Networking Best Practices

### 🖆 Use Structured IP Addressing

Design an organized IP addressing scheme that separates infrastructure, servers, users, wireless devices, and other network resources.

### 🖆 Implement Network Segmentation

Use VLANs, routing boundaries, firewalls, and access-control policies to isolate systems according to security and operational requirements.

### 🖆 Document Network Infrastructure

Maintain accurate documentation of:

* IP address allocations
* Subnet definitions
* VLAN assignments
* Network diagrams
* Routing configurations
* Firewall rules
* Device inventories
* Internet connectivity
* DNS and DHCP services

### 🖆 Secure Network Devices

Change default credentials, restrict management access, use secure protocols, and maintain supported firmware versions.

### 🖆 Prefer Encrypted Protocols

Use HTTPS, SSH, SFTP, SNMPv3, and other secure alternatives instead of unencrypted protocols where practical.

### 🖆 Apply Least Privilege

Allow only the network communication required by users, devices, services, and applications.

### 🖆 Monitor Network Performance

Track latency, packet loss, bandwidth utilization, interface errors, and service availability.

### 🖆 Maintain Redundancy

Use redundant links, gateways, power supplies, and network devices where availability requirements justify the additional complexity.

### 🖆 Back Up Network Configurations

Keep secure and version-controlled backups of router, switch, firewall, and other infrastructure configurations.

### 🖆 Establish Network Baselines

Record normal traffic patterns, performance levels, and device resource utilization to identify abnormal behavior.

### 🖆 Control DHCP Services

Prevent unauthorized DHCP servers and document reservations, address scopes, exclusions, and lease policies.

### 🖆 Manage DNS Carefully

Maintain accurate DNS records, secure administrative access, and use appropriate caching and TTL policies.

### 🖆 Avoid Unnecessary Open Ports

Expose only the services and ports required for legitimate business operations.

### 🖆 Use Centralized Logging

Collect relevant network-device and security logs in a centralized logging system to support troubleshooting and incident investigation.

### 🖆 Perform Regular Network Audits

Review network topology, IP assignments, access policies, firmware versions, and device configurations periodically.

### 🖆 Test Disaster Recovery

Verify that backup connectivity, redundant equipment, configuration restoration, and failover mechanisms work as expected.

### 🖆 Keep Network Documentation Updated

Update network diagrams and configuration records whenever infrastructure changes are implemented.

# 🗁 Networking Standards and References

| Standard or RFC | Subject |
|---|---|
| IEEE 802.3 | Ethernet |
| IEEE 802.1Q | VLAN tagging |
| IEEE 802.1D | Bridging and Spanning Tree Protocol |
| IEEE 802.1w | Rapid Spanning Tree Protocol |
| IEEE 802.1X | Port-based network access control |
| IEEE 802.1AX | Link aggregation |
| IEEE 802.11 | Wireless LAN |
| IEEE 802.3af | Power over Ethernet |
| IEEE 802.3at | Higher-power PoE |
| IEEE 802.3bt | Higher-power four-pair PoE |
| RFC 791 | IPv4 |
| RFC 792 | ICMPv4 |
| RFC 826 | ARP |
| RFC 1034 | DNS concepts and facilities |
| RFC 1035 | DNS implementation and specification |
| RFC 1918 | Private IPv4 address allocation |
| RFC 2131 | DHCPv4 |
| RFC 2328 | OSPF Version 2 |
| RFC 2663 | IP Network Address Translator terminology and considerations |
| RFC 3022 | Traditional IP Network Address Translator |
| RFC 3411 | SNMP architecture |
| RFC 4271 | BGP-4 |
| RFC 4291 | IPv6 addressing architecture |
| RFC 4443 | ICMPv6 |
| RFC 4861 | IPv6 Neighbor Discovery |
| RFC 4862 | IPv6 Stateless Address Autoconfiguration |
| RFC 8200 | IPv6 specification |
| RFC 8446 | TLS 1.3 |
| RFC 9000 | QUIC transport |
| RFC 9110 | HTTP semantics |
| RFC 9113 | HTTP/2 |
| RFC 9114 | HTTP/3 |
| RFC 4632 | Classless Inter-Domain Routing |
| RFC 6762 | Multicast DNS |
| RFC 6763 | DNS-Based Service Discovery |
| RFC 7858 | DNS over TLS |
| RFC 8484 | DNS over HTTPS |
| RFC 8981 | Temporary IPv6 addresses |
| RFC 9293 | Transmission Control Protocol |
| RFC 950 | Internet standard subnetting procedure |

For authoritative specifications and current standards, consult:

* [IETF RFC Editor](https://www.rfc-editor.org/)
* [Internet Engineering Task Force (IETF)](https://www.ietf.org/)
* [IEEE Standards Association](https://standards.ieee.org/)
* [Internet Assigned Numbers Authority (IANA)](https://www.iana.org/)
* [ICANN](https://www.icann.org/)

# 🗁 Quick Reference

### 🖆 OSI Model

```mermaid
flowchart TB
    A["7. Application"] --> B["6. Presentation"]
    B --> C["5. Session"]
    C --> D["4. Transport"]
    D --> E["3. Network"]
    E --> F["2. Data Link"]
    F --> G["1. Physical"]
```

### 🖆 Basic Network Communication

```mermaid
flowchart LR
    A["Client"] --> B["Switch"]
    B --> C["Router"]
    C --> D["Internet"]
    D --> E["Server"]
```

### 🖆 DNS Resolution Process

```mermaid
flowchart TD
    A["Client requests example.com"] --> B["Recursive DNS Resolver"]
    B --> C["Root DNS Server"]
    C --> D["TLD DNS Server"]
    D --> E["Authoritative DNS Server"]
    E --> F["DNS Record Response"]
    F --> B
    B --> G["Client receives DNS answer"]
```

### 🖆 DHCP Address Allocation

```mermaid
flowchart TD
    A["DHCP Client"] --> B["Discover"]
    B --> C["DHCP Server"]
    C --> D["Offer"]
    D --> E["Request"]
    E --> C
    C --> F["Acknowledge"]
    F --> G["Client configures IP address"]
```

### 🖆 TCP Connection Establishment

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: Connection established
    C->>S: Application data
    S->>C: Response data
```

### 🖆 Common Protocol Ports

| Port | Protocol | Service |
|---|---|---|
| 20 | TCP | FTP Data |
| 21 | TCP | FTP Control |
| 22 | TCP | SSH / SFTP |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | TCP/UDP | DNS |
| 67 | UDP | DHCP Server |
| 68 | UDP | DHCP Client |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 143 | TCP | IMAP |
| 161 | UDP | SNMP |
| 162 | UDP | SNMP Trap |
| 389 | TCP/UDP | LDAP |
| 443 | TCP | HTTPS |
| 443 | UDP | HTTP/3 over QUIC |
| 445 | TCP | SMB |
| 465 | TCP | SMTP over TLS |
| 514 | UDP | Syslog |
| 587 | TCP | SMTP Submission |
| 636 | TCP | LDAP over TLS |
| 993 | TCP | IMAPS |
| 995 | TCP | POP3S |
| 1433 | TCP | Microsoft SQL Server |
| 1521 | TCP | Oracle Database |
| 3306 | TCP | MySQL |
| 3389 | TCP/UDP | RDP |
| 5432 | TCP | PostgreSQL |
| 6379 | TCP | Redis |
| 8080 | TCP | Common HTTP Alternative |
| 8443 | TCP | Common HTTPS Alternative |

Port assignments describe common service conventions. Actual service ports may vary by configuration.

### 🖆 Common Private IPv4 Ranges

| CIDR | Address Range |
|---|---|
| `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` |

### 🖆 Common Network Diagnostic Commands

| Task | Linux | Windows |
|---|---|---|
| View IP configuration | `ip addr` | `ipconfig /all` |
| View routing table | `ip route` | `route print` |
| Test connectivity | `ping` | `ping` |
| Trace network route | `traceroute` | `tracert` |
| Query DNS | `dig`, `nslookup` | `nslookup` |
| View connections | `ss` | `netstat` |
| View neighbor cache | `ip neigh` | `arp -a` |
| Test TCP port | `nc -vz` | `Test-NetConnection` |
| Capture packets | `tcpdump` | Wireshark |
| Inspect interfaces | `ip link` | `Get-NetAdapter` |

### 🖆 Essential Networking Concepts

| Concept | Meaning |
|---|---|
| IP Address | Logical network identifier |
| MAC Address | Link-layer interface identifier |
| Subnet Mask | Defines IPv4 network and host portions |
| CIDR | Prefix-based network addressing |
| Gateway | Device or service connecting networks |
| DNS | Resolves domain names into records |
| DHCP | Automatically provides network configuration |
| NAT | Translates network addresses |
| VLAN | Separates Layer 2 broadcast domains |
| VPN | Creates a protected virtual network connection |
| Firewall | Controls network traffic |
| Router | Forwards packets between networks |
| Switch | Forwards Ethernet frames |
| TCP | Reliable, ordered byte-stream transport |
| UDP | Connectionless datagram transport |
| TLS | Protects communication cryptographically |
| HTTP | Application protocol for web communication |
| BGP | Inter-domain routing protocol |
| OSPF | Interior link-state routing protocol |
| QoS | Manages traffic treatment and priority |
| MTU | Maximum link-layer payload size for an IP packet |
| RTT | Round-trip communication time |
| Latency | Communication delay |
| Jitter | Variation in packet delay |
| Throughput | Actual data-transfer rate |
| Packet Loss | Failure of packets to reach their destination |

# 🗁 Summary

Networking combines physical infrastructure, logical addressing, communication protocols, routing, security, and monitoring to enable reliable communication between systems.

Understanding the OSI and TCP/IP models provides a foundation for analyzing network behavior. IP addressing, subnetting, switching, and routing explain how devices communicate across local and remote networks. Transport and application protocols provide the mechanisms used by software and services to exchange data.

Modern infrastructure extends these fundamentals through wireless networks, cloud networking, container networking, software-defined networking, load balancing, and service meshes.

A strong understanding of networking is essential for system administration, backend development, DevOps engineering, cloud infrastructure, cybersecurity, and distributed systems.
