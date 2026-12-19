# Firewall

A firewall is a network security mechanism that monitors and controls incoming and outgoing network traffic according to predefined security rules.

Firewalls help protect computers, servers, and networks from unauthorized access and unwanted communication.

They can operate at different layers of the networking stack and may be implemented in hardware, software, or a combination of both.

# 🗁 What Is a Firewall?

A firewall examines network traffic and determines whether it should be allowed, rejected, or dropped.

For example, a server may allow incoming HTTPS connections while blocking unnecessary services.

```text
Incoming Traffic
       |
       v
   Firewall
       |
       v
  Rule Evaluation
       |
       v
  Allow or Block
```

A firewall can control traffic based on:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Transport protocol.
* Connection state.
* Network interface.
* Application or service.
* Traffic direction.

# 🗁 Why Firewalls Are Needed

Firewalls provide an important security boundary between trusted and untrusted networks.

Common purposes include:

* Preventing unauthorized network access.
* Restricting exposed services.
* Controlling inbound and outbound traffic.
* Limiting communication between network segments.
* Reducing attack surfaces.
* Enforcing network security policies.
* Logging suspicious or prohibited traffic.

For example, a web server may accept HTTP and HTTPS traffic while rejecting remote access to its database port.

# 🗁 How a Firewall Works

A firewall evaluates network packets or connections against configured rules.

A simplified process:

```mermaid
flowchart TD
    A["Network Packet Arrives"] --> B["Identify Packet Properties"]
    B --> C["Evaluate Firewall Rules"]
    C --> D{"Matching Rule Found?"}
    D -->|Yes| E["Apply Rule Action"]
    D -->|No| F["Apply Default Policy"]
    E --> G{"Allow, Reject, or Drop?"}
    G -->|Allow| H["Forward or Deliver Traffic"]
    G -->|Reject| I["Send Rejection Response"]
    G -->|Drop| J["Discard Packet"]
    F --> K["Apply Configured Default Action"]
    K --> H
    K --> J
```

The exact evaluation process depends on the firewall implementation and its configuration.

# 🗁 Firewall Types

Firewalls can be classified according to how they inspect traffic and where they operate.

**Packet Filtering Firewall**

A packet filtering firewall evaluates individual packets using fields such as:

* Source IP address.
* Destination IP address.
* Source port.
* Destination port.
* Protocol.

It makes decisions based on configured rules.

Packet filtering is generally efficient but does not necessarily understand application-level communication.

**Stateful Firewall**

A stateful firewall tracks the state of network connections.

It maintains connection information and uses that information when evaluating packets.

For example, when an internal client establishes an outbound TCP connection, the firewall can recognize packets belonging to the established connection.

Stateful inspection provides more context than basic stateless packet filtering.

**Application-Level Firewall**

An application-level firewall inspects application-layer traffic.

It can understand protocols and application requests rather than relying only on network and transport headers.

Examples include:

* HTTP request inspection.
* Application protocol filtering.
* URL-based access policies.
* Application-specific security rules.

**Next-Generation Firewall**

A next-generation firewall combines traditional firewall functionality with additional security capabilities.

Depending on the product, these capabilities may include:

* Deep packet inspection.
* Intrusion prevention.
* Application identification.
* User identity integration.
* Malware detection.
* Threat intelligence.
* TLS traffic inspection.

# 🗁 Network-Based and Host-Based Firewalls

Firewalls can also be classified by where they are deployed.

**Network-Based Firewall**

A network-based firewall protects an entire network or network segment.

It is commonly deployed between:

* Internal networks and the Internet.
* Different internal network segments.
* Data centers and external networks.
* Public and private infrastructure.

**Host-Based Firewall**

A host-based firewall runs on an individual computer or server.

It controls traffic entering and leaving that specific system.

Examples include:

* Windows Defender Firewall.
* Linux Netfilter-based firewall configurations.
* macOS Application Firewall.

A network-based firewall and a host-based firewall can work together to provide multiple layers of protection.

# 🗁 Firewall Actions

Firewall rules commonly define one of several actions.

| Action | Description |
|---|---|
| ACCEPT | Allow matching traffic |
| DROP | Silently discard matching traffic |
| REJECT | Discard traffic and send a rejection response |
| LOG | Record matching traffic |
| RETURN | Return control to the calling chain in supported rule systems |

The exact action names depend on the firewall implementation.

**Accept**

Allows traffic to continue through the relevant network processing path.

**Drop**

Discards traffic without sending a response.

**Reject**

Discards traffic and actively informs the sender that communication was rejected.

**Log**

Records information about matching traffic for monitoring and investigation.

Logging may be combined with another action, such as logging and then dropping a packet.

# 🗁 Firewall Rules

Firewall rules define which traffic is permitted or blocked.

A rule commonly includes:

| Field | Description |
|---|---|
| Source | Originating IP address or network |
| Destination | Target IP address or network |
| Protocol | TCP, UDP, ICMP, or another protocol |
| Source Port | Originating transport-layer port |
| Destination Port | Target transport-layer port |
| Interface | Network interface associated with traffic |
| Direction | Incoming, outgoing, or forwarded traffic |
| Action | Allow, drop, reject, or log |

Example security policy:

| Source | Destination | Protocol | Port | Action |
|---|---|---|---:|---|
| Any | Web Server | TCP | 443 | Allow |
| Any | Web Server | TCP | 80 | Allow |
| Internal Network | Database Server | TCP | 5432 | Allow |
| Any | Database Server | Any | Any | Drop |

The policy allows public web access while restricting database access to the internal network.

# 🗁 Inbound and Outbound Traffic

Firewalls can apply different policies based on traffic direction.

**Inbound Traffic**

Inbound traffic enters a system or network from another location.

Examples:

* A client connecting to a web server.
* An administrator connecting through SSH.
* An external system sending an API request.

**Outbound Traffic**

Outbound traffic leaves a system or network.

Examples:

* A server downloading software updates.
* An application connecting to an external API.
* A client accessing a website.

Restricting outbound traffic can help prevent compromised systems from communicating with unauthorized external services.

# 🗁 Traffic Forwarding

A firewall may also control packets passing through a system between different network interfaces.

This is called forwarded traffic.

For example:

```text
Internal Network
       |
       v
  Firewall Router
       |
       v
    Internet
```

The firewall evaluates forwarded packets separately from traffic intended for the firewall host itself.

This distinction is important when configuring Linux routers and network gateways.

# 🗁 Firewall Chains and Hooks

Linux Netfilter provides packet-processing hooks where firewall rules can inspect and control traffic.

Common Netfilter hooks include:

| Hook | Purpose |
|---|---|
| PREROUTING | Processes packets before the routing decision |
| INPUT | Processes packets destined for the local system |
| FORWARD | Processes packets routed through the system |
| OUTPUT | Processes packets generated by the local system |
| POSTROUTING | Processes packets after the routing decision, before transmission |

A simplified packet-processing flow:

```mermaid
flowchart TD
    A["Incoming Packet"] --> B["PREROUTING"]
    B --> C["Routing Decision"]
    C --> D{"Destination?"}
    D -->|Local System| E["INPUT"]
    D -->|Another Network| F["FORWARD"]
    E --> G["Local Application"]
    F --> H["POSTROUTING"]
    H --> I["Outgoing Interface"]
    J["Local Application"] --> K["OUTPUT"]
    K --> H
```

The actual packet path depends on whether traffic is locally generated, locally destined, or forwarded.

# 🗁 Linux Firewall Architecture

Linux provides firewall functionality through Netfilter, a framework integrated into the kernel networking stack.

Common components include:

* Netfilter: Kernel packet-processing framework.
* iptables: Traditional userspace firewall administration tool.
* nftables: Modern packet filtering and classification framework.
* firewalld: Dynamic firewall management service.
* UFW: Simplified firewall management interface for Linux.

These tools provide different interfaces for configuring Linux firewall behavior.

# 🗁 Netfilter

Netfilter is the Linux kernel framework responsible for packet filtering, network address translation, and related packet-processing operations.

It provides hooks that allow the kernel to inspect and modify packets during network processing.

Major capabilities include:

* Packet filtering.
* Stateful connection tracking.
* Network address translation.
* Packet mangling.
* Connection management.

Netfilter provides the underlying functionality used by tools such as iptables and nftables.

# 🗁 iptables

`iptables` is a userspace command-line tool used to configure IPv4 packet filtering and related Netfilter functionality.

Its rules are organized into tables and chains.

Common tables include:

| Table | Purpose |
|---|---|
| filter | Packet filtering |
| nat | Network address translation |
| mangle | Packet modification |
| raw | Connection-tracking configuration |
| security | Security-related packet processing |

Common chains include:

| Chain | Purpose |
|---|---|
| INPUT | Traffic destined for the local system |
| OUTPUT | Traffic generated by the local system |
| FORWARD | Traffic routed through the system |
| PREROUTING | Processing before the routing decision |
| POSTROUTING | Processing after the routing decision |

# 🗁 Inspect iptables Rules

Display the filter table:

```bash
sudo iptables -L
```

Display rules with numeric addresses and ports:

```bash
sudo iptables -L -n
```

Display rules with packet and byte counters:

```bash
sudo iptables -L -v -n
```

Display rules with line numbers:

```bash
sudo iptables -L -n --line-numbers
```

Display NAT rules:

```bash
sudo iptables -t nat -L -n -v
```

# 🗁 Configure iptables Rules

Allow incoming SSH connections:

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

Allow incoming HTTPS connections:

```bash
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

Allow loopback traffic:

```bash
sudo iptables -A INPUT -i lo -j ACCEPT
```

Allow established and related connections:

```bash
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

Drop incoming traffic by default:

```bash
sudo iptables -P INPUT DROP
```

A default-drop policy should be applied only after the required access rules are configured and verified. Otherwise, it can block legitimate administration and application traffic.

# 🗁 Delete iptables Rules

Display rules with line numbers:

```bash
sudo iptables -L INPUT -n --line-numbers
```

Delete a rule by its line number:

```bash
sudo iptables -D INPUT 3
```

Delete a rule by specifying its contents:

```bash
sudo iptables -D INPUT -p tcp --dport 443 -j ACCEPT
```

Remove all rules from the INPUT chain:

```bash
sudo iptables -F INPUT
```

Flushing a chain removes its rules. It does not automatically change the chain's default policy.

# 🗁 nftables

`nftables` is the modern Linux packet filtering framework and successor to the traditional iptables rule-management interface.

It provides a unified configuration system for:

* IPv4.
* IPv6.
* ARP.
* Bridge filtering.
* Network address translation.

Its main components include:

* Tables.
* Chains.
* Rules.
* Sets.
* Maps.

# 🗁 Inspect nftables Rules

Display the current ruleset:

```bash
sudo nft list ruleset
```

Display available tables:

```bash
sudo nft list tables
```

Display chains in a table:

```bash
sudo nft list chains
```

Display a specific table:

```bash
sudo nft list table inet filter
```

# 🗁 Configure nftables Rules

Create an Internet Protocol family table:

```bash
sudo nft add table inet filter
```

Create an input chain:

```bash
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
```

Allow loopback traffic:

```bash
sudo nft add rule inet filter input iifname "lo" accept
```

Allow established and related connections:

```bash
sudo nft add rule inet filter input ct state established,related accept
```

Allow SSH connections:

```bash
sudo nft add rule inet filter input tcp dport 22 accept
```

Allow HTTPS connections:

```bash
sudo nft add rule inet filter input tcp dport 443 accept
```

Display the configured rules:

```bash
sudo nft list ruleset
```

These commands demonstrate a basic ruleset. Production configurations should also account for required ICMP and ICMPv6 traffic, service requirements, and administrative access.

# 🗁 UFW

UFW (Uncomplicated Firewall) provides a simplified interface for managing Linux firewall rules.

It is commonly used on Ubuntu systems.

Check firewall status:

```bash
sudo ufw status
```

Display detailed status:

```bash
sudo ufw status verbose
```

Allow SSH:

```bash
sudo ufw allow 22/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Allow a specific application profile:

```bash
sudo ufw allow "OpenSSH"
```

Deny a port:

```bash
sudo ufw deny 8080/tcp
```

Enable the firewall:

```bash
sudo ufw enable
```

Disable the firewall:

```bash
sudo ufw disable
```

Delete a rule:

```bash
sudo ufw delete allow 443/tcp
```

UFW provides a simpler administration experience while using the Linux firewall infrastructure underneath.

# 🗁 firewalld

`firewalld` is a dynamic firewall management service used by several Linux distributions.

It organizes network interfaces and sources into zones.

Common zones include:

| Zone | Typical Purpose |
|---|---|
| trusted | Trusts all network traffic |
| home | Home network environments |
| internal | Internal network environments |
| work | Work network environments |
| public | Public network environments |
| external | External network environments, commonly with NAT |
| dmz | Demilitarized network segments |
| block | Rejects incoming traffic |
| drop | Drops incoming traffic |

Check firewalld status:

```bash
sudo firewall-cmd --state
```

Display the active zone:

```bash
sudo firewall-cmd --get-active-zones
```

Display the default zone:

```bash
sudo firewall-cmd --get-default-zone
```

List available services:

```bash
sudo firewall-cmd --get-services
```

Allow HTTPS permanently:

```bash
sudo firewall-cmd --permanent --add-service=https
```

Reload the configuration:

```bash
sudo firewall-cmd --reload
```

Display allowed services:

```bash
sudo firewall-cmd --list-services
```

The `--permanent` option stores configuration for future reloads. Runtime changes and permanent changes are managed separately.

# 🗁 Stateful Connection Tracking

Stateful firewalls track connections using connection-tracking information.

Linux Netfilter provides connection tracking through `conntrack`.

Common connection states include:

| State | Description |
|---|---|
| NEW | A connection is starting |
| ESTABLISHED | Packets belong to an established connection |
| RELATED | Traffic is associated with an existing connection |
| INVALID | Packet does not match a valid tracked connection |
| UNTRACKED | Packet is not tracked by connection tracking |

For example, a firewall can allow outgoing connections and permit their returning traffic without creating a separate inbound rule for every response packet.

Connection tracking is especially important for stateful filtering and NAT.

# 🗁 Network Address Translation and Firewalls

Network Address Translation (NAT) modifies IP address information in packets.

NAT is commonly used to allow private network devices to access external networks through a shared public IP address.

Common NAT types include:

* SNAT: Changes the source IP address.
* DNAT: Changes the destination IP address.
* Masquerading: Dynamically translates source addresses using an outgoing interface address.

NAT and firewall filtering are separate functions, although they are often configured together.

NAT does not automatically provide complete network security. Appropriate filtering rules are still required.

# 🗁 Firewall and Network Segmentation

Network segmentation divides a network into separate security zones or subnets.

Firewalls control communication between these segments.

Example:

```mermaid
flowchart TD
    A["Internet"] --> B["Perimeter Firewall"]
    B --> C["DMZ Network"]
    B --> D["Internal Firewall"]
    D --> E["Application Network"]
    D --> F["Database Network"]
    D --> G["Management Network"]
```

A segmented environment can apply different access policies to each network.

For example:

* Public users can access web servers in the DMZ.
* Application servers can access database servers.
* Public users cannot directly access the database network.
* Administrative access is restricted to the management network.

# 🗁 Firewall Logging

Firewall logging records information about matching network traffic.

Logs can help administrators:

* Identify blocked connection attempts.
* Investigate suspicious traffic.
* Diagnose connectivity problems.
* Verify firewall policies.
* Monitor unexpected service access.

Linux kernel firewall messages may be available through system logging facilities.

Inspect kernel messages:

```bash
sudo journalctl -k
```

Search for firewall-related messages:

```bash
sudo journalctl -k | grep -i firewall
```

Firewall logging should be configured carefully because excessive logging can consume storage and system resources.

# 🗁 Firewall Best Practices

A well-designed firewall policy should follow established security principles.

**Default Deny**

Block traffic by default and explicitly allow required communication.

**Least Privilege**

Allow only the protocols, ports, networks, and services required for normal operation.

**Minimize Exposed Services**

Avoid exposing unnecessary services to untrusted networks.

**Restrict Administrative Access**

Limit management services such as SSH and remote administration to trusted networks.

**Segment Networks**

Separate public-facing systems, application servers, databases, and administrative infrastructure.

**Log Important Events**

Record relevant denied traffic and security events without generating excessive logs.

**Review Rules Regularly**

Remove outdated, duplicated, or unnecessary firewall rules.

**Protect Outbound Traffic**

Restrict outbound communication when application and infrastructure requirements permit it.

**Maintain Configuration Backups**

Keep recoverable copies of firewall policies before making significant changes.

# 🗁 Firewall Troubleshooting

Firewall misconfiguration can prevent legitimate network communication.

Common problems include:

| Problem | Possible Cause |
|---|---|
| SSH connection fails | Port 22 blocked |
| Website unavailable | HTTP or HTTPS blocked |
| Application cannot reach database | Database port blocked |
| DNS resolution fails | DNS traffic blocked |
| Ping fails | ICMP traffic filtered |
| Service works locally but not remotely | Incorrect inbound policy or listening interface |
| Outbound connection fails | Outbound filtering rule |
| NAT clients cannot access Internet | Incorrect forwarding or NAT configuration |

A systematic troubleshooting process:

1. Confirm that the service is running.
2. Verify the application is listening on the expected address and port.
3. Inspect the routing table.
4. Check firewall rules.
5. Verify the direction of traffic.
6. Inspect connection-tracking state.
7. Check NAT configuration if applicable.
8. Review firewall logs.
9. Test connectivity from the client.
10. Verify that return traffic is permitted.

Useful commands:

```bash
sudo ss -lntup
sudo iptables -L -n -v
sudo nft list ruleset
sudo ufw status verbose
sudo firewall-cmd --list-all
sudo journalctl -k
```

Not every command is available or relevant on every Linux distribution. Use the firewall management system configured on the host.

# 🗁 Practical Exercises

**Exercise: Inspect Firewall Configuration**

1. Identify which firewall management tool is installed.
2. Inspect its current rules.
3. Identify the default policies.
4. Record allowed services and ports.
5. Identify rules that permit administrative access.

**Exercise: Configure a Basic Host Firewall**

In a controlled Linux environment:

1. Identify the SSH port.
2. Allow required administrative access.
3. Allow HTTPS traffic.
4. Configure an appropriate default inbound policy.
5. Verify the active rules.
6. Test access from another system.

**Exercise: Compare Firewall Tools**

Inspect the firewall configuration using:

```bash
sudo iptables -L -n -v
sudo nft list ruleset
sudo ufw status verbose
```

Determine which tools are installed and which are actively managing the firewall.

**Exercise: Investigate a Blocked Port**

1. Start a local test service.
2. Identify its listening port using `ss`.
3. Attempt to connect from another machine.
4. Inspect firewall rules.
5. Allow the required traffic.
6. Test the connection again.
7. Remove the temporary rule.

**Exercise: Design a Segmented Network Policy**

Design a firewall policy for these network segments:

```text
Public Network
DMZ
Application Network
Database Network
Management Network
```

Define which segments can communicate and explain why each connection is required.

# 🗁 Key Takeaways

* A firewall monitors and controls network traffic according to security rules.
* Firewalls can be hardware-based, software-based, network-based, or host-based.
* Packet filtering, stateful inspection, and application-level inspection provide different levels of traffic control.
* Firewall rules define traffic conditions and actions.
* Inbound, outbound, and forwarded traffic may require separate policies.
* Linux Netfilter provides the underlying packet-processing framework.
* iptables and nftables provide interfaces for configuring Linux firewall rules.
* UFW and firewalld simplify firewall administration.
* Stateful connection tracking helps firewalls recognize established communication.
* NAT modifies packet addressing but does not replace firewall filtering.
* Network segmentation limits communication between security zones.
* Logging and regular rule reviews support effective firewall administration.
