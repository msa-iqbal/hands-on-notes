# macOS Network Tools

macOS includes command-line networking utilities for inspecting interfaces, testing connectivity, diagnosing routing problems, examining network connections, and troubleshooting network services.

These tools are useful for:

* Diagnosing internet connectivity problems.
* Inspecting network interfaces and IP addresses.
* Testing local and remote hosts.
* Examining routing tables.
* Monitoring active network connections.
* Investigating DNS resolution.
* Identifying listening ports.
* Troubleshooting TCP and UDP communication.
* Capturing and analyzing network packets.

Most networking tools are available directly in Terminal. Some advanced operations require administrator privileges.

# 🗁 Network Tool Categories

| Category | Tools | Purpose |
|---|---|---|
| Interface inspection | `ifconfig`, `networksetup` | Inspect network interfaces |
| IP configuration | `ipconfig` | Inspect DHCP and IP information |
| Connectivity | `ping`, `traceroute` | Test reachability and paths |
| Routing | `route`, `netstat` | Inspect routes |
| DNS | `dig`, `nslookup`, `host` | Resolve domain names |
| Connections | `lsof`, `netstat` | Inspect sockets and connections |
| Port testing | `nc` | Test TCP and UDP services |
| Packet capture | `tcpdump` | Capture network traffic |
| Configuration | `scutil` | Inspect system network configuration |

# 🗁 Opening Terminal

Open Terminal using:

* Applications → Utilities → Terminal.
* Spotlight Search → Terminal.
* Launchpad → Other → Terminal.

Check the macOS version:

```zsh
sw_vers
```

Display the current shell:

```zsh
echo "$SHELL"
```

Most examples in this document use the default macOS shell, Zsh.

# 🗁 Inspecting Network Interfaces with ifconfig

The `ifconfig` command displays and configures network interfaces.

Display all interfaces:

```zsh
ifconfig
```

Display a specific interface:

```zsh
ifconfig en0
```

Display only active interfaces:

```zsh
ifconfig -a
```

Typical interface names include:

| Interface | Purpose |
|---|---|
| `en0` | Commonly Wi-Fi or Ethernet |
| `en1` | Additional network interface |
| `lo0` | Loopback |
| `bridge0` | Network bridge |
| `utun0` | Tunnel interface |

Interface names vary by Mac model, hardware, and network configuration.

Important fields:

| Field | Meaning |
|---|---|
| `inet` | IPv4 address |
| `inet6` | IPv6 address |
| `ether` | MAC address |
| `netmask` | Network mask |
| `broadcast` | IPv4 broadcast address |
| `status` | Interface status |

Example:

```text
en0:
    inet 192.168.1.100
    netmask 0xffffff00
    broadcast 192.168.1.255
    ether aa:bb:cc:dd:ee:ff
    status: active
```

The hexadecimal netmask `0xffffff00` corresponds to `255.255.255.0`.

# 🗁 Inspecting IP Configuration with ipconfig

The macOS `ipconfig` utility provides information about IP configuration and DHCP.

Get an interface's IPv4 address:

```zsh
ipconfig getifaddr en0
```

Get its DHCP configuration packet:

```zsh
ipconfig getpacket en0
```

Inspect IPv6 information:

```zsh
ipconfig getiflist
```

Display interface-related information:

```zsh
ipconfig
```

The `ipconfig` command on macOS is different from the Windows `ipconfig` command and the Linux `ip` utility.

# 🗁 Identifying Network Services with networksetup

The `networksetup` utility manages macOS network services.

List network services:

```zsh
networksetup -listallnetworkservices
```

List hardware ports:

```zsh
networksetup -listallhardwareports
```

Display information about a network service:

```zsh
networksetup -getinfo "Wi-Fi"
```

Display the currently connected Wi-Fi network:

```zsh
networksetup -getairportnetwork en0
```

Display DNS servers configured for a service:

```zsh
networksetup -getdnsservers "Wi-Fi"
```

Use the exact service name returned by `-listallnetworkservices`.

# 🗁 Testing Connectivity with ping

The `ping` command tests whether a destination responds to ICMP Echo Requests.

Test a public IP address:

```zsh
ping 1.1.1.1
```

Send four packets:

```zsh
ping -c 4 1.1.1.1
```

Test a domain name:

```zsh
ping -c 4 example.com
```

Test a local gateway:

```zsh
ping -c 4 192.168.1.1
```

Example output:

```text
PING 1.1.1.1: 56 data bytes
64 bytes from 1.1.1.1: icmp_seq=0 ttl=58 time=12.4 ms
64 bytes from 1.1.1.1: icmp_seq=1 ttl=58 time=11.8 ms

--- 1.1.1.1 ping statistics ---
4 packets transmitted, 4 packets received
0.0% packet loss
```

Important metrics:

* Packet loss indicates packets that did not receive replies.
* Round-trip time measures request-and-response latency.
* TTL indicates the remaining packet lifetime in the IP network.

A failed ping does not necessarily mean a host is unavailable. Firewalls and network policies may block ICMP.

# 🗁 Testing Network Paths with traceroute

The `traceroute` command identifies intermediate routers between the Mac and a destination.

Run:

```zsh
traceroute example.com
```

Specify a maximum number of hops:

```zsh
traceroute -m 20 example.com
```

Example output:

```text
traceroute to example.com

1  192.168.1.1       2.1 ms
2  10.10.0.1         8.4 ms
3  203.0.113.1      15.2 ms
4  destination      21.5 ms
```

Each hop represents an intermediate router that responded to the probe.

An asterisk (`*`) indicates that a probe did not receive a response within the timeout period.

This does not automatically indicate a routing failure. Some routers filter or deprioritize traceroute traffic.

# 🗁 Testing Paths with traceroute Options

Use a different probe method when troubleshooting:

```zsh
traceroute -I example.com
```

This uses ICMP Echo probes.

Set the maximum number of hops:

```zsh
traceroute -m 15 example.com
```

Set the wait time for a response:

```zsh
traceroute -w 3 example.com
```

Traceroute behavior depends on the probe method and network filtering.

# 🗁 Inspecting Routes with route

The `route` command displays and manages the routing table.

Display the routing table:

```zsh
netstat -rn
```

Inspect the route to a destination:

```zsh
route -n get 8.8.8.8
```

Inspect the default route:

```zsh
route -n get default
```

Example:

```text
route to: default
destination: default
gateway: 192.168.1.1
interface: en0
```

This indicates that the default route uses gateway `192.168.1.1` through interface `en0`.

Route modification requires care because incorrect routes can interrupt network connectivity.

# 🗁 Inspecting Network Statistics with netstat

The `netstat` utility displays network statistics, routing information, and connection information.

Display the routing table:

```zsh
netstat -rn
```

Display active connections:

```zsh
netstat -an
```

Display TCP connections:

```zsh
netstat -an -p tcp
```

Display UDP endpoints:

```zsh
netstat -an -p udp
```

Display network statistics:

```zsh
netstat -s
```

Important TCP states include:

| State | Meaning |
|---|---|
| `LISTEN` | Waiting for incoming connections |
| `ESTABLISHED` | Connection is active |
| `SYN_SENT` | Connection request sent |
| `SYN_RECEIVED` | Connection request received |
| `TIME_WAIT` | Waiting before connection cleanup |
| `CLOSE_WAIT` | Remote side closed the connection |

# 🗁 Inspecting Connections with lsof

The `lsof` utility lists open files, including network sockets.

List network connections:

```zsh
lsof -i
```

Show TCP connections:

```zsh
lsof -iTCP
```

Show UDP sockets:

```zsh
lsof -iUDP
```

Inspect a specific port:

```zsh
lsof -i :8080
```

Inspect listening network sockets:

```zsh
lsof -nP -iTCP -sTCP:LISTEN
```

Example:

```text
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node     1234 user   21u  IPv4  ...    0t0      TCP *:8080 (LISTEN)
```

This identifies a Node.js process listening on TCP port `8080`.

The `-nP` options prevent hostname and port-name resolution, making output faster and easier to read.

# 🗁 Testing Ports with nc

The `nc` command, also called Netcat, can test TCP and UDP communication.

Test whether a TCP port is reachable:

```zsh
nc -vz example.com 443
```

Test a local service:

```zsh
nc -vz localhost 8080
```

Start a TCP listener:

```zsh
nc -l 9000
```

Connect to the listener from another terminal:

```zsh
nc localhost 9000
```

Text entered in one terminal can be sent to the other.

Check a UDP port:

```zsh
nc -vzu example.com 53
```

UDP has no connection handshake equivalent to TCP, so a successful-looking UDP test does not guarantee that the remote application is responding.

# 🗁 Inspecting DNS with dig

The `dig` command queries DNS servers.

Look up a domain:

```zsh
dig example.com
```

Query an A record:

```zsh
dig example.com A
```

Query an AAAA record:

```zsh
dig example.com AAAA
```

Query MX records:

```zsh
dig example.com MX
```

Query NS records:

```zsh
dig example.com NS
```

Display a concise answer:

```zsh
dig +short example.com
```

Query a specific DNS server:

```zsh
dig @1.1.1.1 example.com
```

Display the complete response:

```zsh
dig example.com +noall +answer
```

The `dig` utility is especially useful for diagnosing DNS resolution and comparing different resolvers.

# 🗁 Inspecting DNS with nslookup and host

The `nslookup` command performs DNS queries.

```zsh
nslookup example.com
```

Query a specific DNS server:

```zsh
nslookup example.com 1.1.1.1
```

The `host` command provides another concise DNS lookup interface.

```zsh
host example.com
```

Query a specific record type:

```zsh
host -t MX example.com
```

These tools are useful for quick DNS checks, while `dig` provides more detailed DNS response information.

# 🗁 Inspecting System Network Configuration with scutil

The `scutil` utility provides access to macOS system configuration information.

Display DNS configuration:

```zsh
scutil --dns
```

Display proxy configuration:

```zsh
scutil --proxy
```

Inspect global IPv4 configuration interactively:

```zsh
scutil
```

At the prompt:

```text
show State:/Network/Global/IPv4
```

Exit the interactive session:

```text
quit
```

This utility is particularly useful when investigating system-managed DNS, proxy, and network configuration.

# 🗁 Capturing Packets with tcpdump

The `tcpdump` utility captures and analyzes network packets.

Capture traffic on an interface:

```zsh
sudo tcpdump -i en0
```

Capture a limited number of packets:

```zsh
sudo tcpdump -i en0 -c 20
```

Capture TCP traffic:

```zsh
sudo tcpdump -i en0 tcp
```

Capture DNS traffic:

```zsh
sudo tcpdump -i en0 port 53
```

Capture traffic to or from a host:

```zsh
sudo tcpdump -i en0 host 192.168.1.10
```

Display packet contents in ASCII:

```zsh
sudo tcpdump -i en0 -A
```

Capture traffic and save it to a file:

```zsh
sudo tcpdump -i en0 -w capture.pcap
```

Read a saved capture:

```zsh
tcpdump -r capture.pcap
```

Packet captures can contain sensitive information. Handle capture files carefully and limit collection to traffic you are authorized to inspect.

# 🗁 Checking Listening Ports

A listening port indicates that an application is waiting for incoming connections.

List TCP listening sockets:

```zsh
lsof -nP -iTCP -sTCP:LISTEN
```

Inspect a specific port:

```zsh
lsof -nP -i :3000
```

Example:

```text
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node    4321 user   20u  IPv4  ...    0t0      TCP 127.0.0.1:3000 (LISTEN)
```

This indicates that a Node.js application is listening on port `3000` on the IPv4 loopback address.

A service bound to `127.0.0.1` is normally accessible only from the local machine, unlike a service bound to a network interface or wildcard address.

# 🗁 Checking Network Reachability

A reliable connectivity investigation should test different layers.

**Test local interface configuration:**

```zsh
ifconfig
```

**Test the default gateway:**

```zsh
ping -c 4 192.168.1.1
```

**Test an external IP address:**

```zsh
ping -c 4 1.1.1.1
```

**Test DNS resolution:**

```zsh
dig example.com
```

**Test an application port:**

```zsh
nc -vz example.com 443
```

**Inspect the route:**

```zsh
traceroute example.com
```

These checks help isolate whether a problem involves interface configuration, local connectivity, routing, DNS, or an application service.

# 🗁 Filtering Command Output

macOS networking tools can be combined with standard shell utilities.

Find a particular interface:

```zsh
ifconfig | grep -A 5 "en0:"
```

Find listening ports:

```zsh
lsof -nP -iTCP -sTCP:LISTEN
```

Find a specific process:

```zsh
lsof -i | grep node
```

Find a specific IP address in the routing table:

```zsh
netstat -rn | grep 192.168
```

Display only DNS answer records:

```zsh
dig example.com +noall +answer
```

# 🗁 Installing Additional Network Tools

Some specialized networking utilities are not included in a standard macOS installation.

Homebrew can install additional tools.

Update Homebrew metadata:

```zsh
brew update
```

Install `nmap`:

```zsh
brew install nmap
```

Install `mtr`:

```zsh
brew install mtr
```

Install Wireshark:

```zsh
brew install --cask wireshark
```

Verify installations:

```zsh
nmap --version
mtr --version
```

`nmap` is used for network discovery and port scanning. `mtr` combines traceroute-style path analysis with repeated latency and packet-loss measurements. Wireshark provides graphical packet analysis.

Only scan networks and systems for which you have authorization.

# 🗁 Common Troubleshooting Scenarios

| Symptom | Useful Tools | Investigation |
|---|---|---|
| No network connection | `ifconfig`, `ipconfig` | Check interface and IP configuration |
| Cannot reach gateway | `ping`, `route` | Inspect local addressing and gateway |
| Cannot reach external IP | `ping`, `traceroute` | Investigate routing and upstream connectivity |
| Domain names fail | `dig`, `scutil` | Inspect DNS resolution |
| Application unavailable | `lsof`, `nc` | Check listening ports and connectivity |
| Unexpected open port | `lsof`, `netstat` | Identify the process and socket |
| Slow network | `ping`, `traceroute`, `mtr` | Compare latency and packet loss |
| Unexpected proxy behavior | `scutil` | Inspect proxy configuration |

# 🗁 Practical Exercises

1. List all network interfaces using `ifconfig`.
2. Identify the active Wi-Fi or Ethernet interface.
3. Find its IPv4 and IPv6 addresses.
4. Display all network services using `networksetup`.
5. Inspect DHCP information using `ipconfig`.
6. Test connectivity to the local gateway using `ping`.
7. Test connectivity to a public IP address.
8. Trace the route to a public domain.
9. Display the default route.
10. Inspect active TCP connections.
11. Find all TCP listening ports.
12. Identify which process owns port `8080`.
13. Test whether TCP port `443` is reachable on a remote server.
14. Query A, AAAA, MX, and NS DNS records.
15. Compare DNS responses from two public resolvers.
16. Inspect system DNS configuration using `scutil`.
17. Capture DNS traffic using `tcpdump`.
18. Save a packet capture and read it again.
19. Install `nmap` through Homebrew.
20. Create a troubleshooting report containing interface, gateway, DNS, route, and connectivity information.

# 🗁 Summary

macOS provides a comprehensive set of command-line networking tools.

| Tool | Main Purpose |
|---|---|
| `ifconfig` | Interface inspection |
| `ipconfig` | IP and DHCP information |
| `networksetup` | Network service management |
| `ping` | Connectivity testing |
| `traceroute` | Network path discovery |
| `route` | Route inspection and management |
| `netstat` | Network statistics and connections |
| `lsof` | Open files and network sockets |
| `nc` | TCP and UDP testing |
| `dig` | DNS queries |
| `nslookup` | DNS lookup |
| `host` | DNS lookup |
| `scutil` | System network configuration |
| `tcpdump` | Packet capture |

Mastering these utilities makes it easier to diagnose network problems, inspect application connectivity, and understand how macOS communicates with other systems.
