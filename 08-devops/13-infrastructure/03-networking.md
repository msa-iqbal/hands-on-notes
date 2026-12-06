# Infrastructure Networking

Infrastructure networking connects servers, applications, databases, storage systems, users, and external services so they can communicate reliably and securely.

It is a fundamental part of DevOps because application deployment, service discovery, distributed systems, cloud infrastructure, and production operations all depend on network connectivity.

Infrastructure networking involves IP addressing, routing, switching, DNS, firewalls, network segmentation, load balancing, VPNs, and network monitoring.

# 🗁 What Is Infrastructure Networking?

Infrastructure networking is the design, implementation, configuration, and management of networks that support IT systems.

It provides communication between:

* Physical servers.
* Virtual machines.
* Containers.
* Databases.
* Cloud resources.
* Network storage.
* Load balancers.
* Monitoring systems.
* End-user devices.
* External services.

A basic infrastructure network:

```text
                    Internet
                       |
                       v
                    Router
                       |
                       v
                    Firewall
                       |
                       v
                  Core Switch
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Web Tier    Application    Database
                    Tier           Tier
```

The network architecture determines how these components communicate and which communication paths are permitted.

# 🗁 Network Architecture Components

Infrastructure networks contain several important components.

| Component | Responsibility |
|---|---|
| Router | Connects different IP networks |
| Switch | Connects devices within a LAN |
| Firewall | Controls permitted network traffic |
| Gateway | Provides access to another network |
| DNS Server | Resolves domain names |
| DHCP Server | Assigns IP configuration dynamically |
| Load Balancer | Distributes incoming traffic |
| VPN Gateway | Provides secure network connectivity |
| Access Point | Connects wireless devices |
| Network Interface | Connects a device to a network |

Each component performs a specific function within the infrastructure.

# 🗁 Network Topologies

Network topology describes how devices and network connections are organized.

**Star Topology**

All devices connect to a central switch.

```text
             Device A
                |
                |
Device B ---- Switch ---- Device C
                |
                |
             Device D
```

Star topology is widely used in Ethernet LANs.

**Mesh Topology**

Devices or network nodes have multiple interconnected paths.

```text
        Router A -------- Router B
           |\              /|
           | \            / |
           |  \          /  |
           |   \        /   |
        Router C -------- Router D
```

Mesh networking provides alternative communication paths when a link fails.

**Hierarchical Topology**

Networks are organized into layers.

```text
             Core Layer
                  |
          +-------+-------+
          |               |
      Distribution    Distribution
          |               |
          v               v
       Access          Access
```

Hierarchical designs make large enterprise networks easier to manage and scale.

# 🗁 OSI and TCP/IP Models

Network communication is commonly explained using layered models.

The OSI model contains seven layers:

| Layer | Name | Examples |
|---:|---|---|
| 7 | Application | HTTP, DNS, SMTP |
| 6 | Presentation | Data encoding, encryption |
| 5 | Session | Session management |
| 4 | Transport | TCP, UDP |
| 3 | Network | IPv4, IPv6, routing |
| 2 | Data Link | Ethernet, MAC addresses |
| 1 | Physical | Cables, radio signals |

The TCP/IP model is commonly represented using four layers:

| Layer | Responsibility | Examples |
|---|---|---|
| Application | Application-level communication | HTTP, DNS, SSH |
| Transport | Process-to-process communication | TCP, UDP |
| Internet | IP addressing and routing | IPv4, IPv6 |
| Network Access | Local network transmission | Ethernet, Wi-Fi |

Understanding these layers helps troubleshoot connectivity problems systematically.

# 🗁 IPv4 Addressing

IPv4 uses 32-bit addresses represented as four decimal octets.

Example:

```text
192.168.10.25
```

Each octet contains eight bits and has a value between 0 and 255.

IPv4 addresses identify network interfaces and support communication across IP networks.

Common private IPv4 ranges include:

| Private Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private addresses are commonly used inside internal infrastructure networks.

# 🗁 IPv6 Addressing

IPv6 uses 128-bit addresses.

Example:

```text
2001:db8:10::25
```

IPv6 provides a significantly larger address space than IPv4.

Important IPv6 address categories include:

* Global unicast addresses.
* Link-local addresses.
* Unique local addresses.
* Multicast addresses.
* Loopback address.

The IPv6 loopback address is:

```text
::1
```

The IPv6 unspecified address is:

```text
::
```

IPv6 can reduce the need for address translation in networks with sufficient globally routable address space, although firewalls and other security controls remain essential.

# 🗁 Subnetting

Subnetting divides a larger IP network into smaller networks.

For example:

```text
Network: 192.168.10.0/24

Subnet A: 192.168.10.0/26
Subnet B: 192.168.10.64/26
Subnet C: 192.168.10.128/26
Subnet D: 192.168.10.192/26
```

Each `/26` subnet contains 64 total IPv4 addresses.

In a conventional IPv4 subnet, 62 addresses are usable for hosts because the network and broadcast addresses are reserved.

Subnetting helps:

* Organize infrastructure.
* Reduce broadcast domains.
* Separate application environments.
* Apply network security policies.
* Manage IP address allocation.
* Control routing boundaries.

# 🗁 CIDR Notation

Classless Inter-Domain Routing (CIDR) represents IP network prefixes using slash notation.

Examples:

| CIDR | Subnet Mask | Total IPv4 Addresses |
|---|---|---:|
| /8 | 255.0.0.0 | 16,777,216 |
| /16 | 255.255.0.0 | 65,536 |
| /24 | 255.255.255.0 | 256 |
| /25 | 255.255.255.128 | 128 |
| /26 | 255.255.255.192 | 64 |
| /27 | 255.255.255.224 | 32 |
| /28 | 255.255.255.240 | 16 |
| /30 | 255.255.255.252 | 4 |

CIDR is widely used in cloud networking, routing, firewall rules, and infrastructure definitions.

# 🗁 MAC Addresses and Ethernet

A Media Access Control (MAC) address identifies a network interface at the data-link layer.

Example:

```text
00:1A:2B:3C:4D:5E
```

Ethernet uses MAC addresses to deliver frames within a local network.

Important concepts include:

* Source MAC address.
* Destination MAC address.
* Ethernet frames.
* ARP.
* Switching.
* VLAN tagging.

A switch uses MAC address learning to determine where Ethernet frames should be forwarded.

# 🗁 Network Switching

Switching connects devices within a local network.

An Ethernet switch learns MAC addresses from incoming frames and maintains a MAC address table.

Basic operation:

```text
       Server A
          |
          v
       Switch
          |
          v
       Server B
```

Switches can support:

* VLANs.
* Trunk ports.
* Link aggregation.
* Spanning Tree Protocol.
* Port security.
* Traffic monitoring.

Managed switches provide configuration and monitoring capabilities that are useful in enterprise infrastructure.

# 🗁 VLANs

A Virtual Local Area Network (VLAN) logically separates devices into different Layer 2 broadcast domains.

Example:

```text
              Managed Switch
                    |
       +------------+------------+
       |            |            |
       v            v            v
    VLAN 10       VLAN 20       VLAN 30
      Web         Database      Management
```

VLANs can separate:

* Production servers.
* Development systems.
* Database infrastructure.
* Management interfaces.
* Guest devices.

Communication between different VLANs generally requires Layer 3 routing and may be controlled through firewall policies.

# 🗁 Network Routing

Routing forwards IP packets between different networks.

A router uses its routing table to determine the next hop or outgoing interface.

Example routing table:

```text
Destination       Gateway         Interface
192.168.1.0/24    Direct          eth0
10.0.0.0/8        192.168.1.1     eth0
0.0.0.0/0         192.168.1.254   eth0
```

The default route `0.0.0.0/0` is used when no more specific route matches an IPv4 destination.

Inspect Linux routes:

```bash
ip route
```

Display the route to a destination:

```bash
ip route get 8.8.8.8
```

Routing is essential for communication between subnets, data centers, and cloud networks.

# 🗁 Default Gateway

A default gateway is the router or Layer 3 device that forwards traffic toward destinations outside a local subnet when no more specific route is available.

Example:

```text
Server IP:       192.168.10.20
Subnet:          192.168.10.0/24
Default Gateway: 192.168.10.1
```

The server sends traffic destined for external networks to the default gateway.

A missing or incorrect default gateway can prevent external connectivity even when local network communication works.

# 🗁 DNS Infrastructure

Domain Name System (DNS) translates domain names into IP addresses and provides other service-discovery information.

Example:

```text
application.example.com
          |
          v
       DNS Server
          |
          v
      203.0.113.10
```

Important DNS record types include:

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Creates an alias |
| MX | Defines mail servers |
| TXT | Stores text information |
| NS | Identifies authoritative name servers |
| PTR | Supports reverse DNS lookup |
| SRV | Identifies service endpoints |

DNS is important for application routing, service discovery, email delivery, and cloud infrastructure.

# 🗁 DHCP Infrastructure

Dynamic Host Configuration Protocol (DHCP) automatically assigns IP configuration to network clients.

A DHCP server can provide:

* IP addresses.
* Subnet masks.
* Default gateways.
* DNS servers.
* Lease durations.
* Additional network options.

The standard DHCPv4 process is commonly called DORA:

```text
Client              DHCP Server
  |                       |
  |------ Discover ------>|
  |                       |
  |<------- Offer --------|
  |                       |
  |------ Request ------->|
  |                       |
  |<------- ACK ----------|
```

DHCP simplifies network administration by reducing manual IP configuration.

Production servers may use static addressing or DHCP reservations to maintain predictable network identities.

# 🗁 NAT and Port Forwarding

Network Address Translation (NAT) modifies IP address information as traffic passes through a network device.

Common NAT types include:

* Source NAT (SNAT).
* Destination NAT (DNAT).
* Port Address Translation (PAT).

Example:

```text
Private Server
192.168.1.10
       |
       v
     Router
       |
       v
Public IP
203.0.113.10
       |
       v
    Internet
```

Port forwarding maps traffic arriving at a public IP and port to an internal destination.

For example:

```text
203.0.113.10:443
          |
          v
192.168.1.10:443
```

NAT is commonly used in IPv4 networks, but it should not be treated as a replacement for firewall security.

# 🗁 Firewalls and Network Security

A firewall controls network traffic according to configured security policies.

Firewall rules may inspect:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Transport protocol.
* Connection state.
* Network interface.

Example UFW rules:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

sudo ufw deny 3306/tcp
sudo ufw status verbose
```

These commands illustrate basic host-firewall rules. Production policies should account for trusted source networks and application dependencies.

Network security practices include:

* Restrict unnecessary ports.
* Use network segmentation.
* Protect management interfaces.
* Apply least-privilege access.
* Monitor firewall events.
* Secure remote administration.
* Use encrypted communication.
* Review firewall rules regularly.

# 🗁 Network Segmentation

Network segmentation divides infrastructure into separate security and operational zones.

Example:

```text
                  Internet
                     |
                     v
                Edge Firewall
                     |
                     v
                   DMZ
                     |
              Internal Firewall
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Web       Application  Database
        Zone         Zone       Zone
```

A segmented architecture limits unnecessary communication between components.

For example:

* Internet users can access public web services.
* Web servers can communicate with approved application services.
* Application servers can access approved database ports.
* Database servers are not directly accessible from the public internet.
* Administrative access uses a restricted management network.

# 🗁 Load Balancing

A load balancer distributes incoming network or application traffic across multiple backend servers.

Example:

```text
              Users
                |
                v
           Load Balancer
                |
       +--------+--------+
       |        |        |
       v        v        v
    Server A Server B Server C
```

Common load-balancing algorithms include:

* Round Robin.
* Weighted Round Robin.
* Least Connections.
* IP Hash.
* Least Response Time.

Load balancers may operate at different network layers.

**Layer 4 Load Balancing**

Uses transport-layer information such as IP addresses and TCP or UDP ports.

**Layer 7 Load Balancing**

Uses application-layer information such as HTTP hostnames, paths, and headers.

Load balancers can also perform health checks and stop routing traffic to unhealthy backend servers.

# 🗁 Reverse Proxies

A reverse proxy receives requests from clients and forwards them to backend servers.

Common reverse-proxy technologies include:

* Nginx.
* HAProxy.
* Traefik.
* Envoy.

Typical responsibilities include:

* Request forwarding.
* TLS termination.
* Load balancing.
* HTTP routing.
* Response caching.
* Access control.
* Request filtering.

A reverse proxy can provide a centralized entry point for multiple application services.

# 🗁 VPN Infrastructure

A Virtual Private Network (VPN) creates an encrypted communication tunnel between networks or devices.

Common VPN technologies include:

* WireGuard.
* OpenVPN.
* IPsec.
* IKEv2.

VPNs are used for:

* Remote employee access.
* Secure administration.
* Site-to-site connectivity.
* Private cloud connectivity.
* Protected access to internal services.

Example architecture:

```text
Remote Administrator
         |
         v
      VPN Client
         |
         | Encrypted Tunnel
         |
         v
      VPN Gateway
         |
         v
   Internal Network
         |
         v
      Servers
```

VPN access should use strong authentication, controlled routing, and appropriate access policies.

# 🗁 Cloud Networking

Cloud networking provides virtual network infrastructure for cloud-hosted workloads.

Major concepts include:

* Virtual Private Cloud (VPC).
* Virtual Network (VNet).
* Subnets.
* Route tables.
* Internet gateways.
* NAT gateways.
* Security groups.
* Network ACLs.
* Private endpoints.
* Peering connections.

Example cloud network:

```text
                Internet
                    |
                    v
             Internet Gateway
                    |
                    v
                Public Subnet
                    |
              Load Balancer
                    |
          +---------+---------+
          |                   |
          v                   v
      Private Subnet      Private Subnet
       Application          Database
```

Public and private subnets are commonly used to separate externally accessible resources from internal workloads.

Cloud networking terminology and implementation differ between providers.

# 🗁 Container Networking

Container networking enables containers to communicate with each other, host systems, and external networks.

Docker supports several network drivers.

| Driver | Description |
|---|---|
| Bridge | Connects containers through a virtual bridge |
| Host | Uses the host network namespace |
| None | Disables normal container networking |
| Overlay | Connects containers across multiple Docker hosts |
| Macvlan | Assigns containers MAC-level network identities |

Example Docker network:

```bash
docker network create application-network
```

Run a container on the network:

```bash
docker run -d \
  --name web \
  --network application-network \
  nginx
```

Inspect the network:

```bash
docker network inspect application-network
```

Containers attached to the same user-defined bridge network can generally communicate using container names through Docker's embedded DNS.

# 🗁 Kubernetes Networking

Kubernetes networking enables communication between Pods, Services, and external clients.

Important networking concepts include:

* Pod IP addresses.
* Cluster networking.
* Services.
* ClusterIP.
* NodePort.
* LoadBalancer.
* Ingress.
* Network Policies.
* Cluster DNS.
* Container Network Interface (CNI).

A simplified Kubernetes networking architecture:

```text
                 External Users
                       |
                       v
                  Ingress
                       |
                       v
                    Service
                       |
             +---------+---------+
             |                   |
             v                   v
           Pod A               Pod B
             |                   |
             +---------+---------+
                       |
                  Cluster Network
```

Kubernetes relies on a networking implementation, typically provided through a CNI plugin, to establish Pod networking.

Examples include:

* Cilium.
* Calico.
* Flannel.
* AWS VPC CNI.

# 🗁 Network Protocols and Ports

Network protocols define communication rules between systems.

Common protocols used in infrastructure include:

| Protocol | Default Port | Purpose |
|---|---:|---|
| HTTP | 80 | Web communication |
| HTTPS | 443 | Encrypted web communication |
| SSH | 22 | Secure remote administration |
| DNS | 53 | Domain name resolution |
| DHCPv4 | 67/68 UDP | Dynamic IPv4 configuration |
| SMTP | 25 | Email transfer |
| SMTP Submission | 587 | Email submission |
| IMAP | 143 | Email retrieval |
| IMAPS | 993 | Encrypted email retrieval |
| FTP | 20/21 | File transfer |
| SFTP | 22 | File transfer over SSH |
| RDP | 3389 | Remote desktop |
| PostgreSQL | 5432 | Database connections |
| MySQL | 3306 | Database connections |
| Redis | 6379 | In-memory data service |

A service's actual listening port may differ from its conventional default.

# 🗁 Network Monitoring

Network monitoring provides visibility into connectivity, traffic, performance, and network health.

Important network metrics include:

| Metric | Description |
|---|---|
| Bandwidth | Maximum data transfer capacity |
| Throughput | Actual data transfer rate |
| Latency | Time required for data to travel |
| Jitter | Variation in packet delay |
| Packet Loss | Percentage of packets lost |
| Interface Utilization | Network interface usage |
| Connection Count | Number of active connections |
| Error Rate | Network transmission errors |

Common network monitoring tools include:

* Prometheus.
* Grafana.
* Zabbix.
* Nagios.
* LibreNMS.
* PRTG.
* Wireshark.
* tcpdump.

Monitoring helps identify congestion, failed interfaces, routing problems, and unusual traffic patterns.

# 🗁 Network Troubleshooting

Network troubleshooting identifies and resolves connectivity problems.

A useful troubleshooting sequence is:

```text
Check Physical Connectivity
           |
           v
Check Interface Status
           |
           v
Verify IP Configuration
           |
           v
Check Local Gateway
           |
           v
Test Routing
           |
           v
Test DNS Resolution
           |
           v
Test Service Port
           |
           v
Inspect Firewall Rules
```

Useful Linux commands:

**Inspect Interfaces**

```bash
ip addr
```

**Inspect Routes**

```bash
ip route
```

**Test Gateway Connectivity**

```bash
ping -c 4 192.168.1.1
```

**Trace Network Path**

```bash
traceroute example.com
```

**Check DNS Resolution**

```bash
dig example.com
```

**Inspect Listening Ports**

```bash
ss -tulpn
```

**Test TCP Connectivity**

```bash
nc -vz example.com 443
```

**Capture Network Traffic**

```bash
sudo tcpdump -i eth0
```

**Inspect Network Statistics**

```bash
ip -s link
```

Troubleshooting should isolate whether the problem exists at the physical, data-link, network, transport, or application layer.

# 🗁 Infrastructure Networking Best Practices

* Design networks using clear IP addressing plans.
* Use CIDR and subnetting appropriately.
* Separate production, development, and management networks.
* Use VLANs and network segmentation.
* Restrict unnecessary inbound and outbound traffic.
* Secure administrative access through VPNs or restricted management networks.
* Use DNS for stable service discovery.
* Implement redundant network paths for critical systems.
* Monitor latency, packet loss, throughput, and interface errors.
* Document routing, addressing, and firewall policies.
* Use private networking for internal services.
* Secure cloud and container networking.
* Review firewall rules regularly.
* Test network failover and recovery procedures.

# 🗁 Practical Infrastructure Networking Checklist

**Network Design**

* [ ] Network topology is documented.
* [ ] IP address allocation is documented.
* [ ] Subnets are properly planned.
* [ ] VLANs are configured where required.
* [ ] Routing policies are documented.

**Connectivity**

* [ ] Default gateways are configured.
* [ ] DNS resolution works correctly.
* [ ] Required services are reachable.
* [ ] Network interfaces are healthy.
* [ ] Redundant links are tested.

**Security**

* [ ] Firewall rules follow least privilege.
* [ ] Management interfaces are restricted.
* [ ] Internal services are not unnecessarily exposed.
* [ ] Remote access is authenticated and encrypted.
* [ ] Network segmentation is enforced.

**Monitoring and Operations**

* [ ] Network metrics are collected.
* [ ] Network events are logged.
* [ ] Connectivity alerts are configured.
* [ ] Troubleshooting procedures are documented.
* [ ] Configuration changes are tracked.

# 🗁 Key Takeaways

* Infrastructure networking connects servers, applications, databases, and external services.
* Routers, switches, firewalls, gateways, and load balancers perform different network functions.
* IP addressing and subnetting organize network communication.
* VLANs and segmentation improve network isolation.
* Routing enables communication between different networks.
* DNS and DHCP provide essential network services.
* NAT and VPNs support common connectivity requirements.
* Cloud, Docker, and Kubernetes each introduce specific networking concepts.
* Network monitoring provides visibility into traffic and performance.
* Layered troubleshooting helps identify connectivity failures systematically.
