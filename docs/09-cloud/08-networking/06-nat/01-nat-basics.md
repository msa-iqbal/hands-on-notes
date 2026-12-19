# NAT Basics

Network Address Translation (NAT) is a networking technique that modifies IP address information in packet headers as traffic passes through a network device or service.

NAT is commonly used to allow private network resources to communicate with external networks, conserve public IPv4 addresses, and control how traffic moves between network boundaries.

In cloud environments, NAT is especially important for private virtual machines, application servers, container workloads, and other resources that need outbound internet access without requiring individual public IP addresses.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Network Address Translation.
* Explain why NAT is necessary.
* Differentiate SNAT, DNAT, and PAT.
* Understand NAT traffic flows.
* Explain private-to-public address translation.
* Understand NAT tables and connection tracking.
* Compare static and dynamic NAT.
* Understand NAT limitations and security implications.
* Identify NAT implementations across cloud providers.
* Troubleshoot common NAT problems.

# 🗁 What Is Network Address Translation?

Network Address Translation is a process that changes source or destination IP addresses as packets pass through a network device.

A typical example is a private virtual machine accessing the internet through a NAT gateway.

Without NAT:

```text
Private VM
10.0.1.10
    |
    v
Internet
```

The private IPv4 address is not globally routable on the public internet.

With NAT:

```text
Private VM
10.0.1.10
    |
    v
NAT Gateway
203.0.113.10
    |
    v
Internet
```

The NAT gateway translates the private source address into a public source address for outbound communication.

The external destination sees the translated public address rather than the original private source address.

# 🗁 Why NAT Is Used

NAT solves several networking problems.

**Public IPv4 address conservation**

Organizations can use private IPv4 addresses internally and share a smaller number of public IPv4 addresses for external communication.

**Private network connectivity**

Private workloads can access external services without assigning each workload a public IP address.

**Address-space flexibility**

Different private networks can use overlapping address ranges internally, although overlapping ranges still create connectivity problems when those networks need to communicate directly.

**Controlled network boundaries**

NAT can provide a centralized point for outbound address translation and network policy enforcement when combined with suitable firewall controls.

**Legacy network compatibility**

NAT can help connect systems that require address translation between different network environments.

NAT is not a replacement for firewall rules, authentication, encryption, or application-level authorization.

# 🗁 Private and Public IP Addresses

Understanding IP addressing is necessary before learning NAT.

Private IPv4 addresses are reserved for internal networks and are not globally routable on the public internet.

The RFC 1918 private IPv4 ranges are:

| Private range | CIDR | Address count |
|---|---|---:|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 | 16,777,216 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 | 1,048,576 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 | 65,536 |

Example:

```text
Private IP:
10.0.1.10

Public IP:
203.0.113.10
```

The addresses in the examples use documentation-only IPv4 ranges and are not intended as real public endpoints.

NAT can translate between private and public addresses, depending on its configuration and supported address families.

# 🗁 How NAT Works

Consider a private virtual machine accessing an external web server.

The virtual machine sends a packet:

```text
Source IP:      10.0.1.10
Source Port:    51500

Destination IP: 198.51.100.20
Destination:    443
Protocol:       TCP
```

The NAT gateway changes the source address and may also change the source port:

```text
Source IP:      203.0.113.10
Source Port:    62001

Destination IP: 198.51.100.20
Destination:    443
Protocol:       TCP
```

The external server responds to the translated address and port.

The NAT gateway uses its connection-tracking information to map the response back to the original private workload.

```mermaid
sequenceDiagram
    participant VM as Private VM
    participant NAT as NAT Gateway
    participant API as External Server

    VM->>NAT: 10.0.1.10:51500 → API:443
    Note over NAT: Translate source to 203.0.113.10:62001
    NAT->>API: 203.0.113.10:62001 → API:443
    API-->>NAT: Response to 203.0.113.10:62001
    Note over NAT: Find matching translation entry
    NAT-->>VM: Restore destination to 10.0.1.10:51500
```

This process allows multiple private resources to communicate externally through shared public addressing.

# 🗁 NAT Translation Table

A NAT device maintains translation information for active connections.

A simplified translation table might look like this:

| Internal address | Translated address | Destination |
|---|---|---|
| 10.0.1.10:51500 | 203.0.113.10:62001 | 198.51.100.20:443 |
| 10.0.1.11:51501 | 203.0.113.10:62002 | 198.51.100.30:443 |
| 10.0.1.12:51502 | 203.0.113.10:62003 | 198.51.100.40:443 |

The translation entries allow the NAT device to associate returning packets with the correct internal connections.

Connection-tracking behavior and timeout values depend on the NAT implementation and protocol.

# 🗁 Types of NAT

Several NAT techniques are used in networking.

The most common types include:

* Static NAT.
* Dynamic NAT.
* Port Address Translation.
* Source NAT.
* Destination NAT.

These terms describe related but different aspects of address translation.

# 🗁 Static NAT

Static NAT creates a fixed mapping between an internal IP address and an external IP address.

Example:

```text
Internal IP:  10.0.1.10
External IP:  203.0.113.10
```

The mapping remains consistent while the configuration exists.

```mermaid
flowchart LR
    Private["10.0.1.10"]
    NAT["Static NAT Mapping"]
    Public["203.0.113.10"]

    Private --> NAT
    NAT --> Public
```

Characteristics:

* Fixed address mapping.
* Usually one-to-one.
* Predictable external addressing.
* Can support inbound publishing when combined with appropriate routing and firewall rules.
* Requires sufficient external address allocation.

Static NAT does not automatically make an internal service accessible from the internet. Routing, firewall policy, and service configuration must also permit the connection.

# 🗁 Dynamic NAT

Dynamic NAT maps private addresses to public addresses selected from a configured pool.

Example:

```text
Private Address Pool:
10.0.1.0/24

Public Address Pool:
203.0.113.10 - 203.0.113.20
```

A translation address is allocated when an eligible connection or mapping is established.

```mermaid
flowchart TD
    VM1["Private VM A"]
    VM2["Private VM B"]
    VM3["Private VM C"]

    NAT["Dynamic NAT"]
    Pool["Public Address Pool"]

    VM1 --> NAT
    VM2 --> NAT
    VM3 --> NAT
    NAT --> Pool
```

Characteristics:

* Uses a public address pool.
* Address assignment is dynamic.
* Public addresses can be reused after mappings expire.
* Simultaneous mappings are limited by pool capacity and implementation behavior.

Dynamic NAT can run out of available public addresses when demand exceeds the configured pool.

# 🗁 Port Address Translation (PAT)

Port Address Translation allows multiple private devices to share a public IPv4 address by using different source ports.

PAT is also commonly called NAT overload.

Example:

| Private source | Translated source |
|---|---|
| 10.0.1.10:5000 | 203.0.113.10:61001 |
| 10.0.1.11:5000 | 203.0.113.10:61002 |
| 10.0.1.12:5000 | 203.0.113.10:61003 |

The public IP address is shared, while transport-layer ports distinguish active connections.

```mermaid
flowchart TD
    VM1["VM A: 10.0.1.10"]
    VM2["VM B: 10.0.1.11"]
    VM3["VM C: 10.0.1.12"]

    PAT["PAT Gateway"]
    Public["Public IP: 203.0.113.10"]

    VM1 --> PAT
    VM2 --> PAT
    VM3 --> PAT
    PAT --> Public
```

PAT is widely used in home routers, enterprise networks, and cloud NAT services.

# 🗁 Source NAT (SNAT)

Source NAT modifies the source address of outgoing packets.

It is commonly used when private workloads access external networks.

Example:

```text
Before SNAT:
10.0.1.10 → 198.51.100.20

After SNAT:
203.0.113.10 → 198.51.100.20
```

SNAT may also modify source ports.

Common use cases:

* Private VM internet access.
* Outbound application communication.
* Centralized internet gateways.
* Egress address standardization.
* Network routing between overlapping address spaces.

# 🗁 Destination NAT (DNAT)

Destination NAT modifies the destination address of incoming packets.

It is commonly used to forward traffic from an external address to an internal resource.

Example:

```text
Before DNAT:
198.51.100.50 → 203.0.113.10:443

After DNAT:
198.51.100.50 → 10.0.1.10:443
```

```mermaid
flowchart LR
    Client["External Client"]
    Public["Public IP: 203.0.113.10"]
    NAT["DNAT Gateway"]
    Server["Private Server: 10.0.1.10"]

    Client --> Public
    Public --> NAT
    NAT --> Server
```

Common use cases:

* Publishing internal services.
* Port forwarding.
* Redirecting traffic to internal application servers.
* Exposing services through controlled network boundaries.

DNAT must be combined with suitable routing and firewall rules.

# 🗁 SNAT vs DNAT

| Feature | SNAT | DNAT |
|---|---|---|
| Modified field | Source address | Destination address |
| Typical direction | Outbound | Inbound |
| Common purpose | Private-to-external connectivity | External-to-internal forwarding |
| Common use case | Internet egress | Port forwarding |
| Example | 10.0.1.10 becomes 203.0.113.10 | 203.0.113.10 becomes 10.0.1.10 |

A NAT device can perform both source and destination translation when the architecture requires it.

# 🗁 NAT and Port Translation

NAT often works with TCP and UDP ports.

An IPv4 address identifies a network interface, while a transport-layer port identifies a particular service or communication endpoint.

For example:

```text
10.0.1.10:50000
203.0.113.10:62001
198.51.100.20:443
```

The NAT device can translate the source port to avoid conflicts between multiple connections sharing one public address.

Important concepts:

* TCP connection tracking.
* UDP mapping behavior.
* Source port allocation.
* Port exhaustion.
* Idle connection timeouts.
* Protocol-specific translation behavior.

Not all protocols work identically through NAT. Some embed address information in application payloads or require additional NAT traversal mechanisms.

# 🗁 NAT and Cloud Networking

Cloud platforms provide managed NAT capabilities so users do not need to maintain their own NAT appliances for common outbound connectivity requirements.

Examples include:

| Provider | Service | Primary purpose |
|---|---|---|
| AWS | NAT Gateway | Managed outbound connectivity for private IPv4 resources |
| Azure | NAT Gateway | Outbound internet connectivity for supported subnet resources |
| Google Cloud | Cloud NAT | Managed outbound NAT for supported VPC resources |

Managed NAT services simplify infrastructure operations, but routing, firewall policies, address allocation, and service-specific limitations still need to be configured correctly.

# 🗁 NAT Limitations

NAT is useful, but it introduces architectural considerations.

**Connection tracking**

Stateful NAT maintains mappings for active flows. Resource limits and timeout behavior can affect high-volume applications.

**Port exhaustion**

Many simultaneous connections sharing a limited public address pool can exhaust available translated ports.

**Inbound connectivity**

Outbound NAT does not automatically provide unsolicited inbound access to private resources.

**Troubleshooting complexity**

Address translation can make packet captures and connection logs harder to interpret because internal and external addresses differ.

**Protocol compatibility**

Some protocols require special handling when address or port information is embedded in payloads.

**End-to-end connectivity**

NAT can complicate peer-to-peer communication, IPsec configurations, and protocols that expect direct address visibility.

**Overlapping address ranges**

NAT may help in specific overlapping-network designs, but translation introduces complexity and does not remove the need for a clear addressing strategy.

# 🗁 NAT and Security

NAT is not a security boundary by itself.

Private addresses are not directly routable over the public internet, but the protection of a workload depends on the complete network architecture.

Security should include:

* Stateful or stateless firewall controls.
* Least-privilege ingress and egress rules.
* Private subnet architecture.
* Restricted administrative access.
* Network segmentation.
* Traffic monitoring.
* Secure application protocols.
* Regular review of NAT and routing policies.

An outbound NAT gateway typically permits return traffic for established outbound flows. It does not mean that all inbound traffic is automatically permitted.

# 🗁 NAT Troubleshooting

Common NAT problems include:

| Problem | Possible cause | Investigation |
|---|---|---|
| Private VM cannot access internet | Missing NAT or default route | Inspect route table |
| Connections fail intermittently | Port exhaustion or resource limits | Review NAT metrics |
| External server sees unexpected source IP | NAT address differs from expected address | Inspect NAT configuration |
| Inbound service is unreachable | Missing DNAT or firewall policy | Inspect translation and security rules |
| Some applications fail through NAT | Protocol compatibility or timeout behavior | Inspect application and flow logs |
| Return traffic does not reach workload | Incorrect routing or connection tracking | Trace both directions |

Useful Linux commands:

Check interface addresses:

```bash
ip addr
```

Inspect routes:

```bash
ip route
```

Inspect active connections:

```bash
ss -tunap
```

Trace a network path:

```bash
traceroute 198.51.100.20
```

Check DNS resolution:

```bash
dig example.com
```

Inspect packet traffic:

```bash
sudo tcpdump -ni any host 198.51.100.20
```

Inspect connection tracking when the relevant Linux utility and kernel support are available:

```bash
sudo conntrack -L
```

# 🗁 Practical Lab: Understand NAT with Linux

**Scenario**

Create a small lab with two Linux systems:

* Internal Linux machine.
* NAT-enabled Linux gateway.
* External test endpoint or a second network segment.

The internal machine should access the external network through the gateway.

**Step 1: Enable IPv4 forwarding on the gateway**

Temporarily enable forwarding:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

For persistent configuration, create a configuration file:

```bash
sudo tee /etc/sysctl.d/99-ip-forward.conf <<'EOF'
net.ipv4.ip_forward = 1
EOF
```

Apply the configuration:

```bash
sudo sysctl --system
```

**Step 2: Configure an outbound NAT rule**

Using iptables, configure masquerading on the gateway's external interface:

```bash
sudo iptables -t nat -A POSTROUTING \
  -o eth0 \
  -j MASQUERADE
```

Replace `eth0` with the actual external interface name.

**Step 3: Permit forwarding**

A basic illustrative forwarding policy:

```bash
sudo iptables -A FORWARD \
  -i eth1 -o eth0 \
  -j ACCEPT

sudo iptables -A FORWARD \
  -i eth0 -o eth1 \
  -m conntrack \
  --ctstate ESTABLISHED,RELATED \
  -j ACCEPT
```

Replace `eth1` with the actual internal interface.

The rules should be integrated with the host's existing firewall policy. Do not assume that these commands alone provide a complete production firewall configuration.

**Step 4: Configure the internal machine**

Set the gateway's internal IP address as the default gateway.

Inspect the routing table:

```bash
ip route
```

**Step 5: Test connectivity**

From the internal machine:

```bash
ping -c 4 1.1.1.1
```

Test DNS:

```bash
dig example.com
```

Test HTTPS:

```bash
curl -I https://example.com
```

**Step 6: Inspect NAT traffic**

On the gateway:

```bash
sudo iptables -t nat -L -n -v
```

Inspect active connections:

```bash
sudo conntrack -L
```

**Step 7: Understand the traffic flow**

```mermaid
flowchart TD
    Internal["Internal Linux VM"]
    Gateway["Linux NAT Gateway"]
    External["External Network"]

    Internal -->|"Private source IP"| Gateway
    Gateway -->|"Translated source IP"| External
    External -->|"Response"| Gateway
    Gateway -->|"Original destination restored"| Internal
```

**Expected Result**

The internal machine should be able to access the external endpoint through the gateway without requiring its own public IPv4 address.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is Network Address Translation?
2. Why is NAT widely used with IPv4?
3. What is the difference between private and public IP addresses?
4. How does a NAT translation table work?
5. What is static NAT?
6. What is dynamic NAT?
7. What is Port Address Translation?
8. How does SNAT differ from DNAT?
9. Why does a NAT gateway track connections?
10. Does outbound NAT automatically permit unsolicited inbound traffic?
11. What is port exhaustion?
12. Why is NAT not a replacement for firewall security?
13. How can NAT complicate network troubleshooting?
14. What is the purpose of IP forwarding in a Linux NAT gateway?

**Practical Exercises**

1. Identify private IPv4 addresses on a Linux system.
2. Inspect the system's routing table.
3. Configure IPv4 forwarding.
4. Configure a basic Linux masquerading rule.
5. Inspect NAT translation and connection-tracking information.
6. Compare static NAT, dynamic NAT, and PAT.
7. Draw an SNAT traffic-flow diagram.
8. Draw a DNAT port-forwarding diagram.
9. Design a cloud network with private workloads and outbound NAT.
10. Investigate a simulated NAT connectivity failure.

# 🗁 Summary

Network Address Translation modifies packet address information to support communication between different network address spaces.

Static NAT provides fixed address mappings, dynamic NAT allocates addresses from a pool, and PAT allows multiple private resources to share public addresses through port translation.

SNAT commonly supports outbound connectivity, while DNAT is commonly used for inbound forwarding.

Cloud NAT services simplify outbound connectivity for private workloads, but routing, firewall policies, connection tracking, and monitoring remain essential parts of a reliable network design.
