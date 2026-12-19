# Network Debugging

Network debugging is the systematic process of identifying, diagnosing, and resolving problems that affect network connectivity, communication, performance, and reliability.

Operating systems provide networking utilities, diagnostic interfaces, logs, and kernel-level information that help administrators investigate network problems.

This document covers common network troubleshooting methods, diagnostic commands, and practical debugging workflows in Linux and other operating systems.

# 🗁 Network Debugging Fundamentals

### 🖆 What Is Network Debugging?

Network debugging involves examining network configuration, interfaces, routes, name resolution, connections, packets, and services to identify the cause of communication failures.

Common network problems include:

* Network interfaces being disconnected or disabled.
* Incorrect IP address configuration.
* Invalid subnet masks or default gateways.
* Routing failures.
* DNS resolution problems.
* Firewall restrictions.
* TCP connection failures.
* Packet loss and high latency.
* Network congestion.
* Service availability problems.

### 🖆 Network Troubleshooting Layers

Network troubleshooting is more efficient when problems are investigated systematically.

| Layer | What to investigate | Common problem |
|---|---|---|
| Physical | Cables, Wi-Fi, link state | Disconnected cable |
| Data Link | Ethernet, MAC addresses | Link or VLAN problem |
| Network | IP addressing and routing | Incorrect gateway |
| Transport | TCP and UDP | Blocked or failed connection |
| Application | DNS and application protocols | Service unavailable |

### 🖆 A Systematic Debugging Process

A practical troubleshooting process:

1. Identify the symptoms.
2. Determine which devices and services are affected.
3. Check physical connectivity.
4. Inspect network interface configuration.
5. Verify IP addressing.
6. Check routing and gateway reachability.
7. Test DNS resolution.
8. Test transport-layer connectivity.
9. Inspect firewall rules.
10. Examine application and system logs.
11. Apply a corrective action.
12. Verify that connectivity has been restored.

# 🗁 Interface Diagnostics

### 🖆 Inspect Network Interfaces

The `ip` command provides information about network interfaces and their configuration.

List all interfaces:

```bash
ip link show
```

Display IP addresses:

```bash
ip address show
```

Display a specific interface:

```bash
ip address show dev eth0
```

Display interface statistics:

```bash
ip -s link show
```

The output can reveal:

* Whether an interface is enabled.
* Whether an interface has an IP address.
* Interface operational state.
* Received and transmitted packets.
* Dropped packets.
* Transmission errors.

### 🖆 Check Interface Connectivity

Inspect the interface state:

```bash
ip link show dev eth0
```

Bring an interface up:

```bash
sudo ip link set eth0 up
```

Bring an interface down:

```bash
sudo ip link set eth0 down
```

Check the carrier state:

```bash
cat /sys/class/net/eth0/carrier
```

Typical values:

| Value | Meaning |
|---|---|
| `1` | Physical or virtual link detected |
| `0` | No link detected |

The carrier information may not be available or meaningful for every virtual interface.

### 🖆 Inspect Interface Statistics

Use:

```bash
ip -s link show
```

Important counters include:

| Counter | Meaning |
|---|---|
| RX packets | Packets received |
| TX packets | Packets transmitted |
| RX errors | Receive errors |
| TX errors | Transmit errors |
| RX dropped | Packets dropped during reception |
| TX dropped | Packets dropped during transmission |

Increasing error or drop counters may indicate driver issues, hardware problems, congestion, or other network conditions.

# 🗁 IP Configuration Diagnostics

### 🖆 Verify IP Addresses

Display assigned addresses:

```bash
ip addr
```

Inspect a specific address:

```bash
ip -4 address show
```

Display IPv6 addresses:

```bash
ip -6 address show
```

Look for:

* Missing addresses.
* Incorrect address ranges.
* Unexpected duplicate addresses.
* Incorrect interface assignments.
* Unexpected IPv4 or IPv6 configuration.

### 🖆 Inspect the Default Gateway

Display the routing table:

```bash
ip route show
```

A typical default route:

```text
default via 192.168.1.1 dev eth0
```

This indicates that traffic without a more specific matching route is forwarded through gateway `192.168.1.1` using `eth0`.

Inspect the route selected for a destination:

```bash
ip route get 8.8.8.8
```

This helps identify the outgoing interface, gateway, and source address selected by the kernel.

### 🖆 Check DHCP Configuration

On systems using DHCP, inspect the assigned configuration and DHCP client logs.

For NetworkManager:

```bash
nmcli device show
```

Check connection status:

```bash
nmcli device status
```

Inspect DHCP-related logs:

```bash
journalctl -u NetworkManager
```

The exact DHCP client and service depend on the Linux distribution and network configuration.

# 🗁 Connectivity Testing

### 🖆 Using Ping

`ping` tests whether a destination responds to ICMP Echo Requests.

Test the local loopback interface:

```bash
ping -c 4 127.0.0.1
```

Test the local gateway:

```bash
ping -c 4 192.168.1.1
```

Test a public IP address:

```bash
ping -c 4 8.8.8.8
```

Test a hostname:

```bash
ping -c 4 example.com
```

Important output fields:

| Field | Meaning |
|---|---|
| `time` | Round-trip time |
| `ttl` | Time to Live value |
| `packet loss` | Percentage of unanswered packets |
| `min/avg/max` | Minimum, average, and maximum round-trip time |

A failed ping does not always mean a destination is unreachable. Firewalls and network policies may block ICMP traffic while allowing other protocols.

### 🖆 Test the Local TCP/IP Stack

The loopback interface allows applications to communicate with the local system.

Test IPv4 loopback:

```bash
ping -c 4 127.0.0.1
```

Test IPv6 loopback:

```bash
ping -c 4 ::1
```

Inspect the loopback interface:

```bash
ip address show dev lo
```

If loopback communication fails, investigate local network configuration and kernel networking components.

### 🖆 Test Network Reachability

Use different destinations to isolate the failure:

```bash
ping -c 4 127.0.0.1
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
ping -c 4 example.com
```

Interpretation:

| Result | Possible explanation |
|---|---|
| Loopback fails | Local networking problem |
| Gateway fails | Local link, address, or gateway problem |
| Public IP fails | Routing, upstream connectivity, or ICMP filtering |
| Public IP works but hostname fails | Possible DNS problem |

These results are diagnostic clues, not definitive proof of a particular failure.

# 🗁 DNS Diagnostics

### 🖆 Test DNS Resolution

DNS converts domain names into IP addresses.

Use `getent` to test name resolution through the system's configured name service:

```bash
getent hosts example.com
```

Use `dig` when available:

```bash
dig example.com
```

Request only the address records:

```bash
dig example.com A
```

Request IPv6 address records:

```bash
dig example.com AAAA
```

Inspect the DNS response for:

* Returned IP addresses.
* DNS response status.
* Query time.
* DNS server information.
* Answer records.

### 🖆 Inspect DNS Configuration

Inspect the resolver configuration:

```bash
cat /etc/resolv.conf
```

On systems using `systemd-resolved`:

```bash
resolvectl status
```

Inspect the DNS configuration for a particular interface:

```bash
resolvectl status eth0
```

The actual resolver configuration may be managed by NetworkManager, `systemd-resolved`, DHCP, or another network management service.

### 🖆 Test a Specific DNS Server

Query a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

Compare results from different DNS servers:

```bash
dig @1.1.1.1 example.com
dig @8.8.8.8 example.com
```

If one resolver works while another fails, investigate resolver availability, network policies, and DNS filtering.

### 🖆 Inspect the Hosts File

The hosts file provides static hostname-to-address mappings.

Inspect it:

```bash
cat /etc/hosts
```

A typical entry:

```text
127.0.0.1 localhost
192.168.1.10 server.local
```

A conflicting hosts-file entry can cause unexpected name-resolution results.

# 🗁 Routing Diagnostics

### 🖆 Inspect the Routing Table

Display IPv4 routes:

```bash
ip -4 route show
```

Display IPv6 routes:

```bash
ip -6 route show
```

Display routing rules:

```bash
ip rule show
```

Routing rules can influence which routing table the kernel uses.

### 🖆 Trace a Network Path

`traceroute` identifies intermediate network hops between the local system and a destination.

Example:

```bash
traceroute example.com
```

If available, use `tracepath`:

```bash
tracepath example.com
```

On Windows:

```powershell
tracert example.com
```

A route trace can help identify where responses stop appearing, but routers may intentionally filter or rate-limit diagnostic probes.

### 🖆 Use MTR for Continuous Route Analysis

`mtr` combines continuous probing with route information.

Run:

```bash
mtr example.com
```

Use a report:

```bash
mtr -rw example.com
```

Important metrics include:

* Loss: Percentage of unanswered probes.
* Snt: Number of probes sent.
* Last: Most recent round-trip time.
* Avg: Average round-trip time.
* Best: Lowest observed round-trip time.
* Wrst: Highest observed round-trip time.

Packet loss at an intermediate hop does not necessarily indicate forwarding loss. Some routers deprioritize diagnostic responses while continuing to forward normal traffic.

# 🗁 TCP and UDP Diagnostics

### 🖆 Inspect Listening Ports

Use `ss` to inspect socket information.

Display listening TCP sockets:

```bash
ss -ltn
```

Display listening UDP sockets:

```bash
ss -lun
```

Display all TCP connections:

```bash
ss -tan
```

Display all sockets:

```bash
ss -a
```

Display processes associated with sockets:

```bash
sudo ss -tulpn
```

Important TCP states include:

| State | Meaning |
|---|---|
| LISTEN | Waiting for incoming connections |
| ESTABLISHED | Connection is active |
| SYN-SENT | Connection request sent |
| SYN-RECV | Connection request received |
| TIME-WAIT | Waiting for delayed packets to expire |
| CLOSE-WAIT | Remote side closed; local application has not completed closure |
| FIN-WAIT-1 | Local endpoint is waiting for connection termination |
| FIN-WAIT-2 | Waiting for the remote endpoint to finish closing |

### 🖆 Test a TCP Port

Use Netcat:

```bash
nc -vz example.com 443
```

Test a local service:

```bash
nc -vz 127.0.0.1 8080
```

A successful connection generally indicates that a TCP connection could be established.

A failed connection may result from:

* No service listening.
* Firewall filtering.
* Routing problems.
* Incorrect destination address.
* Service binding to another interface.

### 🖆 Inspect HTTP and HTTPS Connectivity

Use `curl` to inspect HTTP responses:

```bash
curl -I https://example.com
```

Display detailed connection information:

```bash
curl -v https://example.com
```

Test a specific server IP while preserving the hostname:

```bash
curl -v --resolve example.com:443:93.184.216.34 https://example.com
```

This is useful for separating DNS resolution problems from application connectivity problems.

# 🗁 Packet Capture and Analysis

### 🖆 What Is Packet Capture?

Packet capture records network packets for inspection.

It helps diagnose:

* TCP connection failures.
* DNS query problems.
* Retransmissions.
* Unexpected traffic.
* Packet loss.
* Protocol behavior.
* Firewall-related communication problems.

Common packet analysis tools include:

* `tcpdump`
* Wireshark
* TShark

### 🖆 Capture Packets with tcpdump

Capture packets on a specific interface:

```bash
sudo tcpdump -i eth0
```

Capture a limited number of packets:

```bash
sudo tcpdump -i eth0 -c 100
```

Capture DNS traffic:

```bash
sudo tcpdump -i eth0 port 53
```

Capture TCP traffic:

```bash
sudo tcpdump -i eth0 tcp
```

Capture traffic involving a specific host:

```bash
sudo tcpdump -i eth0 host 192.168.1.10
```

Capture traffic on a specific port:

```bash
sudo tcpdump -i eth0 port 443
```

### 🖆 Save Packet Captures

Save captured packets to a file:

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

Read an existing capture:

```bash
tcpdump -r capture.pcap
```

Save only a limited number of packets:

```bash
sudo tcpdump -i eth0 -c 500 -w capture.pcap
```

### 🖆 Analyze Packets with Wireshark

Wireshark provides a graphical interface for packet analysis.

Common display filters:

```text
dns
```

```text
tcp
```

```text
udp
```

```text
icmp
```

```text
ip.addr == 192.168.1.10
```

```text
tcp.port == 443
```

```text
tcp.flags.syn == 1
```

Capture filters and display filters use different syntaxes. Capture filters determine which packets are recorded; display filters determine which captured packets are shown.

# 🗁 Firewall Diagnostics

### 🖆 Inspect Firewall Rules

For systems using UFW:

```bash
sudo ufw status verbose
```

For systems using firewalld:

```bash
sudo firewall-cmd --state
```

Display active firewalld rules:

```bash
sudo firewall-cmd --list-all
```

For systems using nftables:

```bash
sudo nft list ruleset
```

For systems using iptables:

```bash
sudo iptables -L -n -v
```

### 🖆 Identify Firewall-Related Failures

Investigate:

* Whether the service port is allowed.
* Whether inbound traffic is permitted.
* Whether outbound traffic is permitted.
* Whether a rule matches the source address.
* Whether the correct network interface or zone is used.
* Whether connection tracking affects the traffic.

A service can be listening locally while remaining inaccessible remotely because of firewall rules.

### 🖆 Check Service Binding

A service may listen only on the loopback interface.

Inspect listening sockets:

```bash
sudo ss -ltnp
```

Example:

```text
127.0.0.1:8080
```

This service accepts local connections only.

A service listening on:

```text
0.0.0.0:8080
```

accepts IPv4 connections on all local IPv4 interfaces, subject to firewall and other network restrictions.

# 🗁 System Logs and Network Monitoring

### 🖆 Inspect Network-Related Logs

Use `journalctl` to inspect system logs:

```bash
journalctl -b
```

Inspect NetworkManager logs:

```bash
journalctl -u NetworkManager
```

Inspect kernel messages:

```bash
dmesg
```

Filter kernel messages for network-related information:

```bash
dmesg | grep -i network
```

Search for interface-related events:

```bash
journalctl -b | grep -i eth0
```

### 🖆 Monitor Network Traffic

Use `ip -s link` to inspect interface counters:

```bash
ip -s link
```

Use `iftop` to monitor bandwidth by connection:

```bash
sudo iftop -i eth0
```

Use `nload` to monitor incoming and outgoing bandwidth:

```bash
nload eth0
```

Use `nethogs` to inspect network usage by process:

```bash
sudo nethogs eth0
```

These monitoring utilities may require separate installation.

### 🖆 Inspect Network Performance

Useful measurements include:

| Metric | Description |
|---|---|
| Latency | Time required for a packet to travel to a destination and back |
| Packet loss | Percentage of packets that do not reach their destination |
| Throughput | Actual amount of data transferred per unit of time |
| Bandwidth | Maximum theoretical or configured data-transfer capacity |
| Jitter | Variation in packet delay |
| Retransmissions | Packets sent again because delivery was not acknowledged |

Use `iperf3` to measure throughput between two systems.

Start a server:

```bash
iperf3 -s
```

Run a client:

```bash
iperf3 -c 192.168.1.20
```

Test in the reverse direction:

```bash
iperf3 -c 192.168.1.20 -R
```

# 🗁 Common Network Problems

### 🖆 No Network Connectivity

Possible causes:

* Interface is down.
* Ethernet cable is disconnected.
* Wi-Fi is disconnected.
* DHCP did not assign an address.
* Default gateway is missing.
* Network hardware is unavailable.

Diagnostic commands:

```bash
ip link show
ip address show
ip route show
ping -c 4 127.0.0.1
```

### 🖆 IP Address Conflict

An IP address conflict occurs when multiple devices use the same address on a network.

Possible symptoms:

* Intermittent connectivity.
* Unpredictable communication failures.
* Duplicate address detection messages.
* Unexpected changes in ARP mappings.

Inspect the neighbor table:

```bash
ip neigh show
```

Inspect the address assignment and DHCP configuration on affected systems.

### 🖆 DNS Resolution Failure

Possible causes:

* DNS server is unavailable.
* Incorrect resolver configuration.
* DNS traffic is blocked.
* Invalid DNS records.
* Local hosts-file conflicts.

Diagnostic commands:

```bash
getent hosts example.com
dig example.com
cat /etc/resolv.conf
resolvectl status
```

### 🖆 High Latency

Possible causes:

* Network congestion.
* Long physical distance.
* Wireless interference.
* Routing inefficiencies.
* Overloaded network devices.
* Excessive retransmissions.

Diagnostic commands:

```bash
ping -c 20 8.8.8.8
mtr -rw example.com
```

Compare measurements at different destinations to isolate the affected network segment.

### 🖆 Packet Loss

Possible causes:

* Congested network links.
* Faulty cables.
* Wireless interference.
* Hardware errors.
* Overloaded devices.
* Network policy restrictions.

Inspect interface statistics:

```bash
ip -s link
```

Use route analysis:

```bash
mtr -rw example.com
```

Use packet capture to investigate retransmissions and communication behavior.

### 🖆 Application Port Unreachable

Possible causes:

* Application is not running.
* Application listens on the wrong address.
* Port is incorrect.
* Firewall blocks the connection.
* Service is bound to loopback only.

Diagnostic commands:

```bash
ss -ltnp
nc -vz 127.0.0.1 8080
curl -v http://127.0.0.1:8080
```

# 🗁 Practical Debugging Workflow

### 🖆 Scenario: Cannot Access the Internet

Assume a Linux system cannot access external websites.

Start by checking the interface:

```bash
ip link show
```

Check the assigned IP address:

```bash
ip address show
```

Check the default route:

```bash
ip route show
```

Test the local networking stack:

```bash
ping -c 4 127.0.0.1
```

Test the default gateway:

```bash
ping -c 4 192.168.1.1
```

Test an external IP address:

```bash
ping -c 4 8.8.8.8
```

Test DNS resolution:

```bash
getent hosts example.com
```

Test HTTPS connectivity:

```bash
curl -I https://example.com
```

Each test narrows the possible failure area.

### 🖆 Scenario: Server Is Not Reachable on Port 8080

Check whether the application is running:

```bash
ps aux | grep application
```

Check whether the port is listening:

```bash
sudo ss -ltnp | grep 8080
```

Test the local service:

```bash
curl -v http://127.0.0.1:8080
```

Check firewall rules:

```bash
sudo ufw status verbose
```

Test connectivity from another system:

```bash
nc -vz 192.168.1.10 8080
```

If local access succeeds but remote access fails, investigate service binding, firewall rules, routing, and network access controls.

### 🖆 Network Debugging Decision Flow

```mermaid
flowchart TD
    A["Network problem reported"] --> B["Check physical or virtual interface"]
    B --> C{"Interface operational?"}
    C -->|No| D["Investigate link, driver, or interface state"]
    C -->|Yes| E["Check IP configuration"]
    E --> F{"Valid IP address?"}
    F -->|No| G["Investigate DHCP or static configuration"]
    F -->|Yes| H["Check default route"]
    H --> I{"Valid route?"}
    I -->|No| J["Correct routing configuration"]
    I -->|Yes| K["Test gateway connectivity"]
    K --> L{"Gateway reachable?"}
    L -->|No| M["Investigate local network or gateway"]
    L -->|Yes| N["Test external IP connectivity"]
    N --> O{"External IP reachable?"}
    O -->|No| P["Investigate upstream routing or filtering"]
    O -->|Yes| Q["Test DNS resolution"]
    Q --> R{"DNS working?"}
    R -->|No| S["Investigate resolver configuration"]
    R -->|Yes| T["Test application port"]
    T --> U{"Application reachable?"}
    U -->|No| V["Inspect service, firewall, and sockets"]
    U -->|Yes| W["Inspect application behavior"]
```

# 🗁 Cross-Platform Network Diagnostics

### 🖆 Linux

Common diagnostic commands:

| Command | Purpose |
|---|---|
| `ip` | Interface and routing configuration |
| `ping` | Connectivity testing |
| `ss` | Socket inspection |
| `dig` | DNS diagnostics |
| `traceroute` | Route tracing |
| `tcpdump` | Packet capture |
| `mtr` | Continuous route analysis |
| `curl` | Application connectivity |
| `nc` | TCP and UDP testing |
| `journalctl` | System and service logs |

### 🖆 Windows

Common diagnostic commands:

| Command | Purpose |
|---|---|
| `ipconfig /all` | IP configuration |
| `ping` | Connectivity testing |
| `tracert` | Route tracing |
| `nslookup` | DNS diagnostics |
| `netstat -ano` | Connection and port inspection |
| `Get-NetAdapter` | Network adapter information |
| `Get-NetRoute` | Routing information |
| `Test-NetConnection` | Connection testing |

Examples:

```powershell
ipconfig /all
```

```powershell
Test-NetConnection example.com -Port 443
```

```powershell
Get-NetAdapter
```

```powershell
Get-NetRoute
```

### 🖆 macOS

Common diagnostic commands:

| Command | Purpose |
|---|---|
| `ifconfig` | Interface configuration |
| `networksetup` | Network service configuration |
| `ping` | Connectivity testing |
| `traceroute` | Route tracing |
| `scutil --dns` | DNS configuration |
| `netstat` | Network statistics and connections |
| `lsof -i` | Network socket inspection |
| `tcpdump` | Packet capture |

Examples:

```bash
ifconfig
```

```bash
scutil --dns
```

```bash
netstat -rn
```

# 🗁 Network Debugging Best Practices

### 🖆 Troubleshooting Guidelines

* Change one variable at a time.
* Record the original network configuration before modifying it.
* Test local connectivity before external connectivity.
* Compare successful and unsuccessful destinations.
* Use packet captures when command output is insufficient.
* Check both IPv4 and IPv6 when relevant.
* Distinguish DNS failures from IP connectivity failures.
* Inspect firewall rules before changing them.
* Check system logs for interface and driver events.
* Verify the result after applying a correction.

### 🖆 Evidence Collection

A useful network troubleshooting record includes:

| Information | Example |
|---|---|
| Hostname | `web-server-01` |
| Interface | `eth0` |
| IP address | `192.168.1.10` |
| Default gateway | `192.168.1.1` |
| DNS server | `192.168.1.1` |
| Destination | `example.com` |
| Destination port | `443` |
| Observed problem | Connection timeout |
| Diagnostic evidence | Ping, route, socket, and packet capture output |
| Corrective action | Firewall rule corrected |

### 🖆 Security Considerations

* Protect packet captures because they may contain sensitive information.
* Avoid exposing authentication credentials during debugging.
* Limit privileged diagnostic commands to authorized administrators.
* Do not disable firewalls as a general troubleshooting shortcut.
* Remove temporary diagnostic rules after testing.
* Restrict remote packet capture and monitoring access.
* Sanitize sensitive information before sharing logs or captures.

# 🗁 Summary

Network debugging is a structured process for identifying and resolving communication problems across network interfaces, IP configuration, routing, DNS, transport protocols, firewalls, and applications.

Important tools include:

* `ip` for interface and route inspection.
* `ping` for basic connectivity testing.
* `ss` for socket and port inspection.
* `dig` and `getent` for DNS diagnostics.
* `traceroute` and `mtr` for route analysis.
* `tcpdump` and Wireshark for packet analysis.
* `curl` and `nc` for application and port testing.
* `journalctl` for system and service logs.

A reliable troubleshooting process moves from local connectivity toward external services, using measurable evidence to isolate the actual failure.

# 🗁 Further Learning

* Linux manual pages: `man ip`, `man ping`, `man ss`, `man tcpdump`
* [Wireshark Documentation](https://www.wireshark.org/docs/)
* [tcpdump Documentation](https://www.tcpdump.org/manpages/tcpdump.1.html)
* [MTR Project](https://www.bitwizard.nl/mtr/)
* [iperf3 Documentation](https://iperf.fr/iperf-doc.php)
* [Linux Networking Documentation](https://docs.kernel.org/networking/)
