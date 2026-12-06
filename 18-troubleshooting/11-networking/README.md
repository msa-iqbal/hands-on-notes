# Networking Troubleshooting

Networking troubleshooting is the systematic process of identifying, isolating, diagnosing, and resolving problems that prevent devices, applications, and services from communicating correctly.

Network problems can occur at different layers of the communication stack, including the physical connection, data link, IP addressing, routing, DNS, transport protocols, firewalls, proxies, and VPN services.

Common networking symptoms include:

* No internet connectivity.
* Devices cannot communicate with each other.
* Websites cannot be accessed.
* DNS names cannot be resolved.
* Devices receive incorrect IP addresses.
* Network services are unreachable.
* Connections are refused.
* Requests time out.
* High latency.
* Packet loss.
* Incorrect routing.
* Firewall rules block legitimate traffic.
* Proxy configuration problems.
* VPN connections fail.
* Applications work on one network but not another.

The objective of networking troubleshooting is to identify the failing component, determine the root cause, apply the smallest appropriate correction, and verify end-to-end connectivity.

# 🗁 Networking Troubleshooting Scope

This section covers common network problems across workstations, servers, routers, switches, firewalls, and application environments.

| File | Topic |
|---|---|
| `01-no-network-connectivity.md` | Diagnosing complete or partial network connectivity failure |
| `02-dns-resolution-failure.md` | Troubleshooting DNS lookup and name resolution |
| `03-dhcp-failure.md` | Diagnosing DHCP address assignment problems |
| `04-ip-address-problem.md` | Troubleshooting incorrect or conflicting IP configuration |
| `05-port-not-reachable.md` | Diagnosing inaccessible network ports |
| `06-connection-refused.md` | Understanding and resolving refused connections |
| `07-connection-timeout.md` | Diagnosing network connection timeouts |
| `08-packet-loss.md` | Identifying and resolving packet loss |
| `09-routing-problem.md` | Troubleshooting routing and gateway problems |
| `10-firewall-blocking.md` | Diagnosing firewall-related connectivity failures |
| `11-proxy-problem.md` | Troubleshooting proxy configuration and connectivity |
| `12-vpn-connection-problem.md` | Diagnosing VPN connection and traffic problems |

# 🗁 Understand the Network Communication Path

A network request typically passes through multiple components before reaching its destination.

```mermaid
flowchart TD
    A["Client Application"] --> B["Operating System Network Stack"]
    B --> C["Network Interface"]
    C --> D["Switch or Wireless Access Point"]
    D --> E["Router or Default Gateway"]
    E --> F["Firewall or Security Gateway"]
    F --> G["DNS Resolution"]
    G --> H["Destination Network"]
    H --> I["Destination Server"]
    I --> J["Application Service"]
```

A failure at any stage may prevent successful communication.

For example:

* A disconnected cable prevents physical communication.
* An incorrect IP address prevents proper network participation.
* A missing default gateway prevents communication with remote networks.
* A DNS failure prevents hostname resolution.
* A firewall rule may block a destination port.
* A stopped application service may refuse incoming connections.

Troubleshooting should isolate these components instead of changing multiple configurations simultaneously.

# 🗁 Network Troubleshooting Methodology

Use a structured approach to diagnose network problems.

```mermaid
flowchart TD
    A["Network Problem Reported"] --> B["Identify Scope"]
    B --> C["Check Physical Connectivity"]
    C --> D["Inspect IP Configuration"]
    D --> E["Test Local Network"]
    E --> F["Test Default Gateway"]
    F --> G["Test Remote IP Connectivity"]
    G --> H["Check DNS Resolution"]
    H --> I["Test Destination Port"]
    I --> J["Inspect Firewall and Routing"]
    J --> K["Identify Root Cause"]
    K --> L["Apply Corrective Action"]
    L --> M["Verify Connectivity"]
    M --> N["Document Findings"]
```

Follow these stages:

**1. Identify the scope**

Determine whether the problem affects:

* One device.
* Multiple devices.
* One application.
* One network segment.
* One remote destination.
* An entire office or network.

**2. Inspect physical connectivity**

Check cables, network interfaces, wireless association, switch ports, and link indicators.

**3. Inspect network configuration**

Verify IP address, subnet mask, default gateway, DNS servers, and routing information.

**4. Test connectivity progressively**

Test local communication before testing remote destinations.

**5. Inspect name resolution**

Determine whether the destination hostname resolves to the expected IP address.

**6. Test application connectivity**

Check whether the destination service is listening and whether the required port is reachable.

**7. Inspect security controls**

Review firewall rules, access control lists, proxy configuration, and VPN policies.

**8. Verify the correction**

Repeat the original failing test and confirm that the intended service is accessible.

# 🗁 Essential Network Diagnostic Commands

The following commands are useful across common networking environments.

# 🗁 Windows Commands

Display IP configuration:

```powershell
ipconfig /all
```

Display network interfaces:

```powershell
Get-NetAdapter
```

Display routing table:

```powershell
route print
```

Test connectivity:

```powershell
ping 8.8.8.8
```

Trace the network path:

```powershell
tracert example.com
```

Resolve a hostname:

```powershell
nslookup example.com
```

Inspect DNS configuration:

```powershell
Get-DnsClientServerAddress
```

Test a TCP port:

```powershell
Test-NetConnection example.com -Port 443
```

Inspect listening TCP connections:

```powershell
Get-NetTCPConnection -State Listen
```

Display the ARP cache:

```powershell
arp -a
```

# 🗁 Linux Commands

Display network interfaces:

```bash
ip address
```

Display network links:

```bash
ip link
```

Display routing information:

```bash
ip route
```

Display DNS configuration:

```bash
resolvectl status
```

Test connectivity:

```bash
ping -c 4 8.8.8.8
```

Trace the network path:

```bash
traceroute example.com
```

Resolve a hostname:

```bash
dig example.com
```

Inspect listening ports:

```bash
sudo ss -tulpen
```

Test a TCP connection:

```bash
nc -vz example.com 443
```

Display the ARP or neighbor table:

```bash
ip neigh
```

Inspect network interfaces and traffic statistics:

```bash
ip -s link
```

# 🗁 macOS Commands

Display network interfaces:

```bash
ifconfig
```

Display routing information:

```bash
netstat -rn
```

Display DNS configuration:

```bash
scutil --dns
```

Test connectivity:

```bash
ping -c 4 8.8.8.8
```

Trace the network path:

```bash
traceroute example.com
```

Resolve a hostname:

```bash
dig example.com
```

Inspect listening ports:

```bash
lsof -i -P -n
```

Display the ARP cache:

```bash
arp -a
```

# 🗁 Cross-Platform Diagnostic Tools

| Tool | Purpose |
|---|---|
| `ping` | Test IP reachability and measure round-trip time |
| `traceroute` / `tracert` | Identify network hops toward a destination |
| `mtr` | Combine continuous ping and route analysis |
| `nslookup` | Perform DNS queries |
| `dig` | Inspect detailed DNS responses |
| `ip` | Inspect and configure Linux network interfaces and routes |
| `ipconfig` | Inspect Windows IP configuration |
| `netstat` | Display network connections and statistics |
| `ss` | Inspect Linux sockets |
| `nc` | Test TCP or UDP connectivity |
| `curl` | Test HTTP, HTTPS, and other supported protocols |
| `tcpdump` | Capture and inspect network packets |
| `Wireshark` | Analyze network traffic graphically |
| `nmap` | Discover hosts and inspect network services |
| `iperf3` | Measure network throughput |

# 🗁 Layer-Based Troubleshooting

The OSI model provides a useful framework for isolating network problems.

| OSI Layer | Layer Name | Common Problems |
|---|---|---|
| Layer 7 | Application | HTTP errors, application protocol failures |
| Layer 6 | Presentation | Encryption and data-format compatibility |
| Layer 5 | Session | Session establishment and maintenance |
| Layer 4 | Transport | TCP/UDP port and connection problems |
| Layer 3 | Network | IP addressing, routing, and gateway problems |
| Layer 2 | Data Link | VLAN, MAC address, and switching problems |
| Layer 1 | Physical | Cable, connector, radio, and interface problems |

A simplified troubleshooting relationship:

```mermaid
flowchart TD
    A["Application Layer"] --> B["Transport Layer"]
    B --> C["Network Layer"]
    C --> D["Data Link Layer"]
    D --> E["Physical Layer"]

    E --> F["Cable, Signal, Link"]
    D --> G["Switching, VLAN, MAC"]
    C --> H["IP, Gateway, Routing"]
    B --> I["TCP, UDP, Ports"]
    A --> J["DNS-dependent Applications, HTTP, HTTPS"]
```

When a problem is reported, start with the most relevant layer and verify the lower-layer dependencies required for communication.

# 🗁 Understand Common Connectivity Tests

Different tests verify different aspects of network communication.

| Test | What It Verifies | What It Does Not Guarantee |
|---|---|---|
| Link status | Physical or logical interface link | Internet connectivity |
| IP configuration | Local addressing and gateway settings | Correct remote routing |
| Ping | ICMP reachability | Application availability |
| DNS lookup | Name resolution | Destination service availability |
| TCP port test | TCP connection establishment | Application correctness |
| HTTP request | Application-layer response | Overall network health |
| Traceroute | Observable path toward a destination | Exact forward and return paths |

A successful ping does not prove that a web application is working.

Similarly, a failed ping does not always indicate that a destination is unavailable. Firewalls and network policies may block ICMP while allowing application traffic.

Use multiple tests to build an accurate diagnosis.

# 🗁 Example: Progressive Connectivity Testing

Assume a workstation cannot access an external website.

Start by inspecting the local configuration.

Windows:

```powershell
ipconfig /all
```

Linux:

```bash
ip address
ip route
```

Test the loopback interface:

```bash
ping 127.0.0.1
```

Test the local IP address:

```bash
ping 192.168.1.100
```

Test the default gateway:

```bash
ping 192.168.1.1
```

Test an external IP address:

```bash
ping 8.8.8.8
```

Test DNS resolution:

```bash
nslookup example.com
```

Test HTTPS connectivity:

```bash
curl -I https://example.com
```

Interpret the results:

| Test Result | Possible Area to Investigate |
|---|---|
| Loopback test fails | Local network stack or operating system |
| Local IP test fails | Interface configuration or local stack |
| Gateway test fails | Physical link, VLAN, local addressing, or gateway |
| External IP test fails | Routing, gateway, firewall, or upstream connectivity |
| External IP works but DNS fails | DNS configuration or resolver |
| DNS works but HTTPS fails | TCP port, firewall, TLS, proxy, or application |
| HTTPS works but browser fails | Browser, proxy, certificate, or application-specific settings |

These are diagnostic indicators, not definitive root-cause conclusions.

# 🗁 Important Networking Concepts

**IP address**

An IP address identifies a network interface within an IP network.

Example:

```text
192.168.1.100
```

**Subnet mask**

A subnet mask determines which portion of an IPv4 address identifies the network and which portion identifies the host.

Example:

```text
255.255.255.0
```

**Default gateway**

A default gateway forwards traffic destined for networks that are not directly reachable through the local subnet.

Example:

```text
192.168.1.1
```

**DNS server**

A DNS resolver translates domain names into resource records, including IP addresses.

Example:

```text
8.8.8.8
```

**MAC address**

A MAC address identifies a network interface at the data-link layer.

Example:

```text
00:1A:2B:3C:4D:5E
```

**TCP port**

A TCP port identifies a communication endpoint associated with a service.

Common examples:

| Port | Service |
|---:|---|
| 22 | SSH |
| 25 | SMTP |
| 53 | DNS over TCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 6379 | Redis |
| 8080 | Common alternative HTTP application port |

Port numbers alone do not prove which application is running on a service endpoint.

# 🗁 Network Troubleshooting Best Practices

**Collect evidence before changing configuration**

Record the current IP address, gateway, DNS servers, routing table, and relevant interface settings.

**Change one variable at a time**

Changing multiple network settings simultaneously makes it difficult to determine which change resolved the problem.

**Compare working and failing devices**

Compare network configuration, VLAN assignment, DNS settings, routes, and firewall policies.

**Check both directions of communication**

Some network problems are caused by asymmetric routing or return-path filtering.

**Consider security policies**

Firewalls, endpoint protection, network access control, and security gateways can block traffic intentionally.

**Avoid assuming that ICMP represents all connectivity**

Some environments block ping requests while allowing TCP or application traffic.

**Preserve the original configuration**

Record existing settings before applying corrective changes.

**Verify the complete application path**

A successful network connection is not sufficient if the destination application still cannot process requests.

# 🗁 Network Troubleshooting Checklist

Use this checklist when diagnosing a network issue.

* [ ] Identify the affected device, service, or network segment.
* [ ] Determine whether the issue affects one device or multiple devices.
* [ ] Check physical cables and wireless connectivity.
* [ ] Verify network interface status.
* [ ] Inspect IP address and subnet mask.
* [ ] Verify the default gateway.
* [ ] Check DNS server configuration.
* [ ] Inspect the routing table.
* [ ] Test loopback connectivity.
* [ ] Test local network connectivity.
* [ ] Test default gateway connectivity.
* [ ] Test remote IP connectivity.
* [ ] Verify DNS resolution.
* [ ] Test the destination TCP port.
* [ ] Inspect firewall and access control rules.
* [ ] Check proxy configuration.
* [ ] Inspect VPN routing and connectivity if applicable.
* [ ] Capture packets when necessary.
* [ ] Identify the root cause.
* [ ] Apply the corrective action.
* [ ] Repeat the original failing test.
* [ ] Verify application-level connectivity.
* [ ] Document the findings and resolution.

# 🗁 Summary

Networking troubleshooting requires a systematic approach to identifying failures across physical connections, network interfaces, IP configuration, routing, DNS, transport protocols, firewalls, proxies, and VPN services.

Begin by identifying the scope of the problem and verifying basic connectivity. Progressively test local communication, the default gateway, remote IP connectivity, DNS resolution, and application ports.

Use operating-system diagnostic commands and packet analysis tools to collect evidence. Apply targeted corrections, verify end-to-end communication, and document the root cause.

A structured troubleshooting process reduces unnecessary configuration changes and makes network incidents easier to diagnose, resolve, and prevent.
