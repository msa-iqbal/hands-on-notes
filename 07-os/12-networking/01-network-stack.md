# Network Stack

The network stack is the collection of hardware, kernel components, protocols, and software services that allow an operating system to communicate with other devices over a network.

It handles the process of sending, receiving, processing, and delivering network data between applications and remote systems.

For example, when a browser opens a website, the network stack helps resolve the domain name, establish a connection, transmit HTTP requests, receive responses, and deliver the received data to the browser.

# 🗁 What Is a Network Stack?

A network stack is an implementation of networking protocols and related components within an operating system.

It provides communication services to applications without requiring every application to implement low-level networking operations independently.

The network stack typically includes:

* Network interface drivers.
* Network interface configuration.
* Link-layer protocols.
* IP addressing and packet handling.
* Routing.
* Transport-layer protocols.
* Socket interfaces.
* Firewall and packet-filtering mechanisms.
* Network diagnostics and monitoring.

# 🗁 Network Stack Architecture

A simplified network communication architecture:

```mermaid
flowchart TB
    A["Application Layer<br/>Browser, Email, SSH"]
    B["Socket API<br/>Application Communication Interface"]
    C["Transport Layer<br/>TCP, UDP"]
    D["Network Layer<br/>IPv4, IPv6, Routing"]
    E["Link Layer<br/>Ethernet, Wi-Fi"]
    F["Network Interface Driver"]
    G["Network Hardware<br/>NIC, Wireless Adapter"]

    A --> B --> C --> D --> E --> F --> G
```

Each layer performs specific responsibilities and provides services to the layer above it.

# 🗁 Network Stack Responsibilities

| Responsibility | Description |
|---|---|
| Application communication | Provides network communication interfaces to applications. |
| Data encapsulation | Adds protocol headers and other required information to data. |
| Addressing | Uses IP and hardware addresses to identify communication endpoints. |
| Routing | Determines where packets should be forwarded. |
| Transport | Provides TCP or UDP communication services. |
| Error handling | Handles communication errors and protocol-specific recovery. |
| Packet filtering | Applies firewall and security rules. |
| Interface management | Manages network interfaces and their configuration. |
| Data delivery | Delivers received data to the appropriate application. |

# 🗁 Network Communication Models

Two common models help explain network stack organization.

**OSI Model**

The Open Systems Interconnection model describes networking through seven conceptual layers.

| Layer | Name | Main Responsibility |
|---|---|---|
| 7 | Application | Network services for applications. |
| 6 | Presentation | Data representation, encoding, and transformation. |
| 5 | Session | Session establishment and management. |
| 4 | Transport | End-to-end data transport. |
| 3 | Network | Logical addressing and routing. |
| 2 | Data Link | Local network communication and framing. |
| 1 | Physical | Transmission of raw bits over a medium. |

**TCP/IP Model**

The TCP/IP model describes the architecture used by the Internet protocol suite.

| Layer | Main Responsibility | Examples |
|---|---|---|
| Application | Application-level communication | HTTP, DNS, SSH, SMTP |
| Transport | Process-to-process communication | TCP, UDP |
| Internet | Logical addressing and routing | IPv4, IPv6, ICMP |
| Network Access | Local network delivery | Ethernet, Wi-Fi |

The TCP/IP model is commonly used to understand real-world Internet communication.

# 🗁 Encapsulation and Decapsulation

When an application sends data, each network layer adds information required for communication. This process is called encapsulation.

When the receiving system processes the data, the corresponding headers are examined and removed. This process is called decapsulation.

```mermaid
flowchart TD
    A["Application Data"]
    B["TCP Header + Application Data<br/>TCP Segment"]
    C["IP Header + TCP Segment<br/>IP Packet"]
    D["Ethernet Header + IP Packet + Trailer<br/>Ethernet Frame"]
    E["Physical Transmission"]

    A --> B --> C --> D --> E
```

The receiving system processes the data in the reverse direction.

Common protocol data unit names include:

| Layer | Protocol Data Unit |
|---|---|
| Application | Data |
| Transport | TCP segment or UDP datagram |
| Network | IP packet |
| Data Link | Frame |
| Physical | Bits |

These names describe common protocol data units; exact terminology can vary by protocol.

# 🗁 Example: Opening a Website

Suppose a user opens:

```text
https://example.com
```

The operating system and network stack participate in several operations:

1. The browser requests the IP address associated with `example.com`.
2. DNS resolution provides an address.
3. The application requests a connection to the destination.
4. TCP establishes a connection when TCP is used.
5. TLS establishes secure communication for HTTPS.
6. The browser sends an HTTP request.
7. The network stack encapsulates and transmits the data.
8. The remote server processes the request and sends a response.
9. The receiving network stack processes the incoming packets.
10. The response is delivered to the browser.

For HTTP/3, the transport is QUIC over UDP rather than TCP.

# 🗁 Kernel and User Space Networking

Operating systems commonly divide networking responsibilities between user space and kernel space.

**Kernel Space**

The kernel generally handles performance-sensitive networking operations, including:

* Packet processing.
* TCP and UDP protocol handling.
* IP routing.
* Network interface interaction.
* Packet filtering.
* Socket buffer management.

**User Space**

User-space applications and services provide higher-level networking functionality, including:

* Web browsers.
* DNS resolver services.
* SSH clients and servers.
* Network configuration tools.
* Monitoring utilities.
* Application-level protocols.

The exact division of responsibilities depends on the operating system and its networking architecture.

# 🗁 Network Stack in Linux

Linux implements its network stack primarily within the kernel.

Important components include:

| Component | Responsibility |
|---|---|
| Network interfaces | Represent available network connections. |
| Device drivers | Communicate with network hardware. |
| Socket layer | Provides communication interfaces to applications. |
| TCP/IP implementation | Handles transport and Internet protocols. |
| Routing subsystem | Determines packet forwarding paths. |
| Netfilter | Provides packet filtering and network address translation facilities. |
| Traffic control | Supports traffic scheduling and shaping. |
| Network namespaces | Provide isolated network environments. |

Useful commands for inspecting Linux networking:

Display network interfaces:

```bash
ip link
```

Display IP addresses:

```bash
ip address
```

Display routing information:

```bash
ip route
```

Display socket information:

```bash
ss -tuln
```

Display network interface statistics:

```bash
ip -s link
```

Display kernel network-related messages:

```bash
dmesg | grep -i network
```

# 🗁 Network Stack in Windows

Windows provides networking functionality through its networking architecture and kernel components.

Important concepts include:

* Winsock: Application programming interface for network communication.
* TCP/IP stack: Implements Internet networking protocols.
* Network drivers: Communicate with network adapters.
* Windows Filtering Platform: Provides packet and connection filtering capabilities.
* Network interfaces: Represent physical and virtual network connections.

Useful PowerShell commands:

Display network adapters:

```powershell
Get-NetAdapter
```

Display IP configuration:

```powershell
Get-NetIPConfiguration
```

Display routing information:

```powershell
Get-NetRoute
```

Display active network connections:

```powershell
Get-NetTCPConnection
```

# 🗁 Network Stack in macOS

macOS provides networking through its Darwin-based operating system architecture.

Its networking functionality includes:

* BSD-derived socket interfaces.
* TCP/IP protocol implementation.
* Network interface management.
* Routing.
* Packet filtering.
* Network configuration services.

Useful commands:

Display network interfaces:

```bash
ifconfig
```

Display routing information:

```bash
netstat -rn
```

Display listening network sockets:

```bash
lsof -i -P -n
```

Display network configuration:

```bash
networksetup -listallnetworkservices
```

# 🗁 Network Stack and Virtualization

Modern operating systems can create virtual network environments.

Examples include:

* Virtual network interfaces.
* Virtual Ethernet pairs.
* Network bridges.
* Virtual routers.
* Container networking.
* Network namespaces.
* Software-defined networking.

These technologies allow multiple isolated environments to communicate through physical or virtual network infrastructure.

# 🗁 Network Stack Troubleshooting

Network problems can occur at different layers.

A systematic troubleshooting process helps identify the affected component.

| Symptom | Possible Area to Investigate |
|---|---|
| No network adapter detected | Hardware or device driver |
| Interface is down | Interface configuration |
| No IP address | DHCP or IP configuration |
| Cannot reach local gateway | Link layer or local network |
| Cannot reach remote IP | Routing or firewall |
| IP works but domain names fail | DNS resolution |
| Connection refused | Destination service or listening socket |
| Connection times out | Routing, filtering, or remote availability |
| Slow network communication | Latency, congestion, or packet loss |

Useful diagnostic commands:

Check interface status:

```bash
ip link
```

Check IP configuration:

```bash
ip address
```

Check the routing table:

```bash
ip route
```

Test connectivity to a local gateway:

```bash
ping -c 4 192.168.1.1
```

Test connectivity to a remote IP:

```bash
ping -c 4 1.1.1.1
```

Test DNS resolution:

```bash
getent hosts example.com
```

Inspect the route to a destination:

```bash
traceroute example.com
```

The `traceroute` utility may need to be installed separately.

# 🗁 Practical Exercises

**Exercise: Inspect the Network Stack**

1. Display all network interfaces using `ip link`.
2. Identify physical and virtual interfaces.
3. Display assigned IP addresses.
4. Inspect the routing table.
5. Display listening TCP and UDP sockets.
6. Inspect interface statistics.
7. Record the default gateway.

**Exercise: Trace Network Communication**

1. Select a remote destination.
2. Resolve its domain name.
3. Identify the destination IP address.
4. Inspect the local routing table.
5. Trace the route to the destination.
6. Test connectivity.
7. Record the results.

**Exercise: Compare Operating Systems**

1. Inspect networking on Linux.
2. Inspect networking on Windows.
3. Inspect networking on macOS, if available.
4. Compare interface-management commands.
5. Compare routing-table commands.
6. Compare socket-inspection tools.
7. Document the similarities and differences.

# 🗁 Key Takeaways

* A network stack enables communication between applications and remote systems.
* It contains networking protocols, kernel components, drivers, and interfaces.
* The OSI and TCP/IP models explain networking responsibilities at different layers.
* Encapsulation adds protocol information before transmission.
* Decapsulation processes received data in reverse order.
* Kernel space handles many core networking operations.
* User-space applications use networking interfaces to communicate.
* Linux, Windows, and macOS implement networking through different architectures and tools.
* Virtual networking provides isolated and flexible communication environments.
* Layer-by-layer troubleshooting helps identify networking problems.
