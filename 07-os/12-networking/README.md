# Operating System Networking

Operating system networking explains how an operating system communicates with other computers, networks, and network services.

The operating system provides networking capabilities through kernel components, network interfaces, protocol implementations, routing mechanisms, sockets, and security controls.

Understanding operating system networking is essential for system administration, server management, application development, cloud infrastructure, and network troubleshooting.

# 🗁 Networking Fundamentals

### 🖆 What Is Operating System Networking?

Operating system networking is the collection of mechanisms that allow a computer to exchange data with other systems.

The operating system manages:

* Network interfaces.
* MAC and IP addressing.
* Network protocols.
* Routing tables.
* DNS resolution.
* TCP and UDP communication.
* Socket interfaces.
* Firewall rules.
* Network traffic.
* Network configuration.

### 🖆 Why Networking Matters

Networking enables operating systems to:

* Access websites and remote services.
* Communicate with other computers.
* Host web applications and APIs.
* Share files and printers.
* Connect to databases.
* Provide remote administration.
* Participate in distributed systems.
* Communicate with cloud infrastructure.

### 🖆 Networking Architecture

```mermaid
flowchart TD
    A["Applications"] --> B["Socket API"]
    B --> C["Transport Layer: TCP / UDP"]
    C --> D["Network Layer: IP"]
    D --> E["Network Interface Layer"]
    E --> F["Network Driver"]
    F --> G["Network Hardware"]
    G --> H["External Network"]
```

Each layer provides services to the layer above it and uses services from the layer below it.

# 🗁 Networking Components

### 🖆 Network Interface

A network interface provides connectivity between an operating system and a network.

Examples:

* Ethernet interfaces.
* Wi-Fi interfaces.
* Loopback interfaces.
* Virtual network interfaces.
* VPN interfaces.

Linux interface examples:

```text
eth0
ens33
wlan0
lo
```

Windows interface examples:

```text
Ethernet
Wi-Fi
Loopback Pseudo-Interface
```

### 🖆 Network Driver

A network driver allows the operating system to communicate with a network adapter.

It handles device-specific operations such as:

* Transmitting packets.
* Receiving packets.
* Managing device queues.
* Processing interrupts.
* Reporting link status.
* Configuring hardware capabilities.

### 🖆 IP Address

An IP address identifies a network interface within an IP network.

Two major versions exist:

* IPv4.
* IPv6.

Examples:

```text
IPv4: 192.168.1.10
IPv6: 2001:db8::10
```

### 🖆 MAC Address

A MAC address is a link-layer identifier associated with a network interface.

Example:

```text
00:1A:2B:3C:4D:5E
```

MAC addresses are commonly used for communication within local network segments.

### 🖆 Network Protocols

Protocols define communication rules between networked systems.

Common protocols include:

| Protocol | Purpose |
|---|---|
| Ethernet | Local network communication |
| Wi-Fi | Wireless local networking |
| IPv4 | Network addressing and packet delivery |
| IPv6 | Next-generation IP addressing |
| TCP | Reliable, connection-oriented transport |
| UDP | Connectionless transport |
| ICMP | Network diagnostics and control messages |
| DNS | Name resolution |
| DHCP | Automatic network configuration |
| HTTP | Web communication |
| HTTPS | Encrypted web communication |

# 🗁 Network Configuration

### 🖆 Static Configuration

Static network configuration uses manually assigned network settings.

Typical settings include:

* IP address.
* Subnet mask or prefix length.
* Default gateway.
* DNS servers.

Example:

```text
IP Address:     192.168.1.100
Subnet Mask:    255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:     1.1.1.1
```

Static configuration is useful for servers and infrastructure devices that require predictable addressing.

### 🖆 Dynamic Configuration

Dynamic network configuration automatically obtains network settings from a service such as DHCP.

A DHCP server can provide:

* IP address.
* Subnet information.
* Default gateway.
* DNS servers.
* Lease duration.

Dynamic configuration simplifies network administration for clients and large environments.

### 🖆 Network Configuration Management

Operating systems provide different tools for managing network settings.

| Operating System | Common Tools |
|---|---|
| Linux | NetworkManager, systemd-networkd, Netplan, `ip` |
| Windows | Settings, PowerShell, `netsh` |
| macOS | System Settings, `networksetup`, `ifconfig` |

# 🗁 Network Troubleshooting

### 🖆 Basic Connectivity Testing

Connectivity testing helps determine whether a system can communicate with another network endpoint.

Common tools include:

```bash
ping 8.8.8.8
```

Inspect the route to a destination:

```bash
traceroute example.com
```

On Windows:

```powershell
tracert example.com
```

### 🖆 DNS Troubleshooting

DNS troubleshooting verifies whether domain names resolve to IP addresses.

Linux and macOS:

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

Windows:

```powershell
nslookup example.com
```

### 🖆 Interface Troubleshooting

Linux:

```bash
ip addr
ip link
ip route
```

Windows:

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-NetRoute
```

macOS:

```bash
ifconfig
netstat -rn
```

### 🖆 Network Diagnostics

A practical troubleshooting process should investigate:

1. Physical or wireless connectivity.
2. Network interface status.
3. IP configuration.
4. Default gateway reachability.
5. Routing.
6. DNS resolution.
7. Firewall rules.
8. Remote service availability.

# 🗁 Networking Curriculum

This section follows the original file order and covers operating system networking from its internal architecture to practical diagnostics.

### 🖆 Network Stack

File: `01-network-stack.md`

Topics:

* Networking stack architecture.
* OSI and TCP/IP relationships.
* Kernel networking components.
* Packet processing.
* Network encapsulation.

### 🖆 Network Interfaces

File: `02-network-interfaces.md`

Topics:

* Physical and virtual interfaces.
* Ethernet and Wi-Fi.
* Interface naming.
* Interface states.
* MAC addresses.
* Network drivers.

### 🖆 IP

File: `03-ip.md`

Topics:

* IPv4.
* IPv6.
* Subnetting fundamentals.
* IP configuration.
* Address assignment.
* Loopback and private addresses.

### 🖆 Routing

File: `04-routing.md`

Topics:

* Routing tables.
* Default gateways.
* Static routes.
* Dynamic routing concepts.
* Route selection.
* Packet forwarding.

### 🖆 DNS

File: `05-dns.md`

Topics:

* Domain name resolution.
* DNS clients and resolvers.
* DNS records.
* Caching.
* Name-resolution troubleshooting.

### 🖆 Sockets

File: `06-sockets.md`

Topics:

* Socket fundamentals.
* TCP and UDP sockets.
* Socket addresses.
* Ports.
* Listening and connecting.
* Socket inspection.

### 🖆 Firewall

File: `07-firewall.md`

Topics:

* Firewall fundamentals.
* Packet filtering.
* Stateful filtering.
* Linux firewall tools.
* Windows Firewall.
* Firewall rules and policies.

### 🖆 Network Debugging

File: `08-network-debugging.md`

Topics:

* Connectivity troubleshooting.
* Packet capture.
* Network diagnostics.
* Connection inspection.
* DNS debugging.
* Performance investigation.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain how operating systems implement networking.
* Understand the relationship between applications and the kernel networking stack.
* Identify and configure network interfaces.
* Understand IPv4 and IPv6 addressing.
* Inspect and interpret routing tables.
* Explain how DNS resolution works.
* Understand socket-based communication.
* Configure and inspect firewall rules.
* Diagnose common network connectivity problems.
* Investigate network behavior using operating-system tools.

# 🗁 Practical Environment

### 🖆 Linux Environment

Recommended tools:

```bash
ip
ping
ss
ip route
ip neigh
traceroute
tracepath
dig
nslookup
tcpdump
```

Install commonly used tools on Debian or Ubuntu:

```bash
sudo apt update
sudo apt install iproute2 iputils-ping dnsutils traceroute tcpdump
```

### 🖆 Windows Environment

Recommended PowerShell commands:

```powershell
Get-NetAdapter
Get-NetIPConfiguration
Get-NetRoute
Get-NetTCPConnection
Test-NetConnection
Resolve-DnsName
```

Additional diagnostic commands:

```powershell
ipconfig /all
ping
tracert
nslookup
netstat -ano
```

### 🖆 macOS Environment

Recommended commands:

```bash
ifconfig
networksetup
netstat
route
ping
traceroute
scutil
```

Additional tools can be installed through package managers when needed.

# 🗁 Key Takeaways

* Operating system networking enables communication between applications and remote systems.
* The kernel networking stack processes network traffic.
* Network interfaces connect systems to physical or virtual networks.
* IP addresses provide logical network addressing.
* Routing determines where packets are forwarded.
* DNS translates domain names into IP addresses.
* Sockets provide application interfaces for network communication.
* Firewalls control network traffic according to security policies.
* Operating systems provide tools for network configuration and troubleshooting.
* Understanding networking is essential for developing and operating reliable networked applications.
