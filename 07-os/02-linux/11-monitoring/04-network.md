# Linux Network Monitoring

Network monitoring is the process of observing network interfaces, traffic, bandwidth consumption, packet transmission, latency, errors, connections, and network availability.

Linux provides several command-line tools for monitoring network activity. These tools help administrators diagnose connectivity problems, identify bandwidth-heavy processes, investigate packet loss, detect interface errors, and troubleshoot network performance.

This guide covers practical Linux network monitoring techniques using built-in utilities and commonly used monitoring packages.

# 🗁 What Is Network Monitoring?

Network monitoring helps administrators understand how a Linux system communicates with other devices and networks.

Important monitoring areas include:

| Area | Description |
|---|---|
| Interface status | Whether a network interface is operational |
| IP configuration | IP addresses, prefixes, and network configuration |
| Bandwidth | Amount of data transmitted and received |
| Throughput | Actual data transfer rate |
| Packet statistics | Packets transmitted and received |
| Packet errors | Failed or corrupted packet transmissions |
| Packet drops | Packets discarded by the network stack or interface |
| Latency | Time required for network communication |
| Connections | Active TCP and UDP connections |
| DNS | Domain name resolution performance |
| Routing | Paths used to reach network destinations |
| Availability | Whether remote hosts and services are reachable |

Network monitoring is useful for:

* Detecting network outages.
* Identifying bandwidth-heavy applications.
* Investigating slow internet connections.
* Finding packet loss and transmission errors.
* Monitoring network interface activity.
* Diagnosing DNS and routing problems.
* Observing active connections and listening ports.
* Establishing network performance baselines.

# 🗁 Network Interfaces

A network interface is a hardware or software component through which a Linux system communicates with a network.

Common interface types include:

| Interface | Description |
|---|---|
| `eth0` | Traditional Ethernet interface name |
| `enp3s0` | Predictable Ethernet interface name |
| `wlan0` | Traditional wireless interface name |
| `wlp2s0` | Predictable wireless interface name |
| `lo` | Loopback interface |
| `docker0` | Docker bridge interface |
| `br0` | Linux bridge interface |
| `tun0` | TUN virtual network interface |
| `wg0` | WireGuard interface |

List network interfaces:

```bash
ip link
```

Display IP addresses:

```bash
ip addr
```

Display detailed interface information:

```bash
ip -s link
```

The `-s` option displays interface statistics, including transmitted and received packets, bytes, errors, and drops.

Show a specific interface:

```bash
ip -s link show enp3s0
```

Replace `enp3s0` with the actual interface name on your system.

# 🗁 Monitoring Interface Status

Use `ip link` to inspect whether an interface is administratively enabled and operational.

```bash
ip link show
```

Example:

```text
2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    state UP
    qlen 1000
```

Important indicators:

| Indicator | Meaning |
|---|---|
| `UP` | Interface is administratively enabled |
| `LOWER_UP` | Lower-layer connectivity is available |
| `state UP` | Operational state is up |
| `state DOWN` | Interface is not operational |
| `NO-CARRIER` | No carrier signal is detected |
| `mtu` | Maximum transmission unit |
| `qlen` | Transmit queue length |

Enable an interface:

```bash
sudo ip link set enp3s0 up
```

Disable an interface:

```bash
sudo ip link set enp3s0 down
```

These commands change the interface's runtime state. NetworkManager, systemd-networkd, or another network management service may later reapply its configured state.

# 🗁 Monitoring Network Statistics with ip

The `ip` command displays interface statistics maintained by the Linux networking stack.

```bash
ip -s link
```

Example:

```text
2: enp3s0:
    RX: bytes  packets  errors  dropped  missed  mcast
    125000000  1500000  0       12       0       5000

    TX: bytes  packets  errors  dropped  carrier collsns
    85000000   900000   0       0        0       0
```

Important statistics:

| Metric | Description |
|---|---|
| RX bytes | Total received bytes |
| RX packets | Total received packets |
| RX errors | Receive errors |
| RX dropped | Received packets dropped |
| TX bytes | Total transmitted bytes |
| TX packets | Total transmitted packets |
| TX errors | Transmission errors |
| TX dropped | Transmitted packets dropped |

Monitor an interface repeatedly:

```bash
watch -n 1 'ip -s link show enp3s0'
```

Counters generally accumulate over time. To understand current activity, compare counter values at different intervals rather than relying only on their total values.

# 🗁 Monitoring IP Configuration

Use the following command to inspect assigned IP addresses:

```bash
ip addr show
```

Display IPv4 addresses:

```bash
ip -4 addr
```

Display IPv6 addresses:

```bash
ip -6 addr
```

Inspect the routing table:

```bash
ip route
```

Inspect IPv6 routes:

```bash
ip -6 route
```

Check the default gateway:

```bash
ip route show default
```

Network configuration is important when investigating connectivity problems because incorrect addresses, prefixes, gateways, or routes can prevent communication.

# 🗁 Monitoring Bandwidth with sar

The `sar` command is part of the `sysstat` package and provides historical and real-time system activity statistics.

Install it on Ubuntu or Debian:

```bash
sudo apt install sysstat
```

Monitor network interface traffic:

```bash
sar -n DEV 1
```

Collect five reports at one-second intervals:

```bash
sar -n DEV 1 5
```

Example:

```text
IFACE   rxpck/s  txpck/s  rxkB/s  txkB/s
enp3s0     120      85      45.2    22.8
```

Important columns:

| Column | Description |
|---|---|
| `IFACE` | Network interface |
| `rxpck/s` | Received packets per second |
| `txpck/s` | Transmitted packets per second |
| `rxkB/s` | Received kilobytes per second |
| `txkB/s` | Transmitted kilobytes per second |
| `rxcmp/s` | Received compressed packets per second |
| `txcmp/s` | Transmitted compressed packets per second |
| `rxmcst/s` | Received multicast packets per second |

Monitor interface errors and drops:

```bash
sar -n EDEV 1
```

Monitor TCP activity:

```bash
sar -n TCP,ETCP 1
```

Monitor UDP activity:

```bash
sar -n UDP 1
```

Historical reports may be available through sysstat's activity data files when collection is enabled.

For example:

```bash
sar -n DEV -f /var/log/sysstat/sa27
```

The exact activity file depends on the system's sysstat configuration and collection date.

# 🗁 Monitoring Bandwidth with iftop

`iftop` displays network bandwidth usage by connection.

Install it:

```bash
sudo apt install iftop
```

Run it:

```bash
sudo iftop
```

Monitor a specific interface:

```bash
sudo iftop -i enp3s0
```

Show numeric IP addresses without DNS lookups:

```bash
sudo iftop -n
```

Show numeric service ports:

```bash
sudo iftop -N
```

Combine these options:

```bash
sudo iftop -nN -i enp3s0
```

Typical information includes:

* Source IP address.
* Destination IP address.
* Traffic direction.
* Current transfer rate.
* Recent average transfer rates.
* Total transferred data.

Useful keyboard controls:

| Key | Action |
|---|---|
| `n` | Toggle DNS name resolution |
| `N` | Toggle port resolution |
| `s` | Change source display |
| `d` | Change destination display |
| `t` | Change traffic display mode |
| `p` | Pause or resume display |
| `q` | Quit |

`iftop` is useful for identifying which remote hosts are consuming bandwidth.

It generally requires packet capture privileges and may need to be run with `sudo`.

# 🗁 Monitoring Bandwidth with nload

`nload` provides a simple real-time bandwidth visualization.

Install it:

```bash
sudo apt install nload
```

Start monitoring:

```bash
nload
```

Monitor a specific interface:

```bash
nload enp3s0
```

Display multiple interfaces:

```bash
nload enp3s0 wlp2s0
```

The interface display includes:

* Incoming traffic.
* Outgoing traffic.
* Current transfer rate.
* Average transfer rate.
* Minimum and maximum rates.
* Total transferred data.

`nload` is useful when you need a quick visual overview of network bandwidth consumption.

# 🗁 Monitoring Network Traffic with vnstat

`vnstat` tracks network traffic over time and maintains traffic statistics.

Install it:

```bash
sudo apt install vnstat
```

Enable and start its service:

```bash
sudo systemctl enable --now vnstat
```

Display traffic statistics:

```bash
vnstat
```

Display daily traffic:

```bash
vnstat -d
```

Display monthly traffic:

```bash
vnstat -m
```

Display hourly traffic:

```bash
vnstat -h
```

Display traffic for a specific interface:

```bash
vnstat -i enp3s0
```

Display a live traffic summary:

```bash
vnstat -l -i enp3s0
```

Example:

```text
enp3s0:

       rx      /      tx      /     total
today  2.50 GiB       1.20 GiB       3.70 GiB
month  45.0 GiB       18.0 GiB       63.0 GiB
```

`vnstat` is useful for:

* Tracking daily bandwidth consumption.
* Reviewing monthly network usage.
* Monitoring internet data limits.
* Comparing traffic between periods.
* Maintaining historical traffic records.

Historical data collection begins after the service is configured and running. It does not automatically reconstruct traffic from before installation.

# 🗁 Monitoring Connections with ss

The `ss` command displays socket information and active network connections.

Display all TCP connections:

```bash
ss -t
```

Display all UDP sockets:

```bash
ss -u
```

Display listening TCP and UDP sockets:

```bash
ss -tuln
```

Display all sockets:

```bash
ss -a
```

Display established TCP connections:

```bash
ss -t state established
```

Display processes associated with sockets:

```bash
sudo ss -tulpn
```

Display connection statistics:

```bash
ss -s
```

Important options:

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and ports |
| `-p` | Display process information |
| `-a` | Display all sockets |
| `-s` | Display socket statistics |

Example:

```text
State       Recv-Q  Send-Q  Local Address:Port
LISTEN      0       128     0.0.0.0:22
LISTEN      0       4096    127.0.0.1:5432
ESTAB       0       0       192.168.1.10:22
```

This helps administrators identify listening services, active connections, and potential network configuration problems.

# 🗁 Monitoring Network Connections with netstat

`netstat` is a traditional networking utility provided by the `net-tools` package.

Install it if required:

```bash
sudo apt install net-tools
```

Display listening TCP and UDP ports:

```bash
sudo netstat -tulnp
```

Display active connections:

```bash
netstat -ant
```

Display routing information:

```bash
netstat -rn
```

Display interface statistics:

```bash
netstat -i
```

Although `netstat` remains useful on older systems and in existing scripts, `ss` is generally preferred on modern Linux distributions.

# 🗁 Monitoring DNS Performance

DNS translates domain names into IP addresses.

DNS problems can make applications appear disconnected even when basic IP connectivity is working.

Inspect configured DNS information:

```bash
resolvectl status
```

Query a DNS server:

```bash
dig example.com
```

Display detailed DNS query information:

```bash
dig example.com +stats
```

Query a specific DNS server:

```bash
dig @1.1.1.1 example.com
```

Display only the query time:

```bash
dig example.com +noall +stats
```

The output can include:

* DNS server used.
* Query status.
* Response records.
* Query time.
* Response size.

Test name resolution through the system resolver:

```bash
getent hosts example.com
```

Compare DNS responses from different resolvers when investigating slow or inconsistent name resolution.

# 🗁 Monitoring Network Latency with ping

The `ping` command tests IP connectivity and measures round-trip time using ICMP Echo Request and Echo Reply messages.

Test a remote host:

```bash
ping example.com
```

Send five requests:

```bash
ping -c 5 example.com
```

Test a specific IP address:

```bash
ping -c 5 1.1.1.1
```

Use a custom interval:

```bash
ping -i 2 example.com
```

Set a packet size:

```bash
ping -s 1400 example.com
```

Example:

```text
64 bytes from 93.184.216.34:
icmp_seq=1 ttl=56 time=25.4 ms

--- example.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss
rtt min/avg/max/mdev = 24.1/25.3/27.0/1.0 ms
```

Important metrics:

| Metric | Meaning |
|---|---|
| Transmitted | Number of requests sent |
| Received | Number of replies received |
| Packet loss | Percentage of unanswered requests |
| Minimum RTT | Lowest round-trip time |
| Average RTT | Average round-trip time |
| Maximum RTT | Highest round-trip time |
| Jitter variation | Variation in measured round-trip times |

Some networks block or deprioritize ICMP traffic. Therefore, a failed ping does not always mean that the destination is unavailable.

# 🗁 Monitoring Network Paths with traceroute

`traceroute` identifies the network hops between a local system and a destination.

Install it:

```bash
sudo apt install traceroute
```

Trace a route:

```bash
traceroute example.com
```

Use ICMP probes:

```bash
traceroute -I example.com
```

Use TCP probes:

```bash
traceroute -T -p 443 example.com
```

The output displays intermediate routers and their response times.

Example:

```text
1  192.168.1.1       1.2 ms
2  10.10.0.1         8.5 ms
3  203.0.113.1      15.4 ms
4  93.184.216.34    25.1 ms
```

Asterisks indicate that a probe did not receive a response within the timeout. Routers may filter or rate-limit these probes.

# 🗁 Monitoring Network Paths with mtr

`mtr` combines continuous ping measurements with route tracing.

Install it:

```bash
sudo apt install mtr
```

Start an interactive network test:

```bash
mtr example.com
```

Run a report with ten cycles:

```bash
mtr -r -c 10 example.com
```

Use TCP probes:

```bash
mtr --tcp -P 443 example.com
```

Important report columns:

| Column | Meaning |
|---|---|
| Loss% | Percentage of probes without responses |
| Snt | Number of probes sent |
| Last | Most recent response time |
| Avg | Average response time |
| Best | Lowest response time |
| Wrst | Highest response time |
| StDev | Standard deviation of response times |

`mtr` is useful for investigating:

* Intermittent connectivity.
* Packet loss.
* Network path changes.
* Increased latency.
* Possible routing problems.

Packet loss reported at an intermediate router does not necessarily mean that the router is dropping forwarded traffic. If later hops show no corresponding loss, the intermediate router may simply be limiting responses to diagnostic probes.

# 🗁 Monitoring Network Packets with tcpdump

`tcpdump` captures and analyzes network packets.

Install it:

```bash
sudo apt install tcpdump
```

List available capture interfaces:

```bash
sudo tcpdump -D
```

Capture packets on a specific interface:

```bash
sudo tcpdump -i enp3s0
```

Capture only TCP traffic:

```bash
sudo tcpdump -i enp3s0 tcp
```

Capture only DNS traffic:

```bash
sudo tcpdump -i enp3s0 port 53
```

Capture traffic involving a specific host:

```bash
sudo tcpdump -i enp3s0 host 192.168.1.100
```

Capture traffic on a specific port:

```bash
sudo tcpdump -i enp3s0 port 443
```

Display packet contents in ASCII where possible:

```bash
sudo tcpdump -i enp3s0 -A
```

Display packet contents in hexadecimal and ASCII:

```bash
sudo tcpdump -i enp3s0 -X
```

Save captured packets to a file:

```bash
sudo tcpdump -i enp3s0 -w capture.pcap
```

Read a previously captured file:

```bash
tcpdump -r capture.pcap
```

Limit capture to 100 packets:

```bash
sudo tcpdump -i enp3s0 -c 100
```

Common capture filters:

| Filter | Purpose |
|---|---|
| `host 192.168.1.10` | Traffic involving an IP address |
| `src host 192.168.1.10` | Traffic originating from an IP address |
| `dst host 192.168.1.10` | Traffic destined for an IP address |
| `port 80` | Traffic using port 80 |
| `tcp` | TCP traffic |
| `udp` | UDP traffic |
| `icmp` | ICMP traffic |
| `net 192.168.1.0/24` | Traffic involving a network |

Packet captures can contain sensitive information. Store and share capture files carefully.

# 🗁 Monitoring Network Interface Errors

Interface errors and dropped packets can indicate physical, driver, congestion, or configuration problems.

Display interface statistics:

```bash
ip -s link
```

Monitor error statistics:

```bash
sar -n EDEV 1
```

Inspect detailed hardware interface statistics:

```bash
sudo ethtool -S enp3s0
```

Display interface configuration:

```bash
sudo ethtool enp3s0
```

Important indicators may include:

* Receive errors.
* Transmit errors.
* Dropped packets.
* CRC errors.
* Carrier errors.
* FIFO errors.
* Link speed.
* Duplex mode.

On Ethernet interfaces, increasing CRC errors may indicate cabling, connector, transceiver, or hardware problems.

Use `ethtool` only where supported. Wireless and virtual interfaces may expose different statistics.

# 🗁 Monitoring Network Traffic with nethogs

`nethogs` groups bandwidth usage by process.

Install it:

```bash
sudo apt install nethogs
```

Start monitoring:

```bash
sudo nethogs
```

Monitor a specific interface:

```bash
sudo nethogs enp3s0
```

Display traffic rates in a numeric format where supported:

```bash
sudo nethogs -t
```

Typical information includes:

* Process identifier.
* Process name.
* User.
* Sent traffic rate.
* Received traffic rate.

`nethogs` is useful when you need to identify which application is consuming network bandwidth.

Its process attribution depends on the operating system, network configuration, and available packet information.

# 🗁 Monitoring Network Traffic with bmon

`bmon` provides a real-time bandwidth monitoring interface.

Install it:

```bash
sudo apt install bmon
```

Start monitoring:

```bash
bmon
```

Select a network interface to inspect its traffic.

The interface displays:

* Incoming bandwidth.
* Outgoing bandwidth.
* Transfer rates.
* Traffic statistics.

`bmon` is useful for quickly observing network utilization across multiple interfaces.

# 🗁 Monitoring Wireless Interfaces

Wireless interfaces require additional monitoring because signal quality, connection speed, frequency, and access point conditions affect performance.

Display wireless information:

```bash
iw dev
```

Display wireless link information:

```bash
iw dev wlp2s0 link
```

Display wireless device statistics:

```bash
iw dev wlp2s0 station dump
```

Display wireless interface information:

```bash
iwconfig
```

The `iwconfig` command belongs to the older wireless-tools package. Modern systems generally prefer `iw`.

Useful wireless metrics include:

| Metric | Description |
|---|---|
| SSID | Wireless network name |
| Signal | Received signal strength |
| Frequency | Wireless operating frequency |
| Bitrate | Current reported link bitrate |
| TX retries | Retransmitted wireless frames |
| TX failed | Failed transmission attempts |
| RX/TX bytes | Transmitted and received data |

A high reported Wi-Fi link bitrate does not guarantee equivalent application throughput. Interference, contention, distance, channel width, and protocol overhead all affect real-world performance.

# 🗁 Monitoring Network Routes

Routing determines where network packets are sent.

Display the IPv4 routing table:

```bash
ip route
```

Display the IPv6 routing table:

```bash
ip -6 route
```

Display the route selected for a destination:

```bash
ip route get 8.8.8.8
```

Display the default gateway:

```bash
ip route show default
```

Monitor routing-related changes through system logs:

```bash
journalctl -k -b | grep -Ei 'route|link|network'
```

An incorrect default route, missing route, or conflicting routing rule can cause connectivity problems even when the network interface is operational.

# 🗁 Monitoring Network Performance with iperf3

`iperf3` measures network throughput between two systems.

Install it on both systems:

```bash
sudo apt install iperf3
```

Start the server on the first system:

```bash
iperf3 -s
```

Run the client on the second system:

```bash
iperf3 -c 192.168.1.100
```

Replace `192.168.1.100` with the server's actual IP address.

Test in the reverse direction:

```bash
iperf3 -c 192.168.1.100 -R
```

Run a test for 30 seconds:

```bash
iperf3 -c 192.168.1.100 -t 30
```

Use multiple parallel streams:

```bash
iperf3 -c 192.168.1.100 -P 4
```

Test UDP performance:

```bash
iperf3 -c 192.168.1.100 -u -b 100M
```

Important options:

| Option | Meaning |
|---|---|
| `-s` | Run in server mode |
| `-c` | Run in client mode |
| `-R` | Reverse traffic direction |
| `-t` | Set test duration |
| `-P` | Number of parallel streams |
| `-u` | Use UDP |
| `-b` | Target UDP bandwidth |

`iperf3` is useful for comparing network throughput between:

* Two computers on a LAN.
* A server and a workstation.
* Two virtual machines.
* Systems connected through a VPN.
* Different network links.

The default server port is TCP 5201. Ensure that the required port is reachable between the test systems.

# 🗁 Monitoring Network Activity Through /proc

Linux exposes network statistics through the `/proc` virtual filesystem.

Inspect interface counters:

```bash
cat /proc/net/dev
```

Example:

```text
Inter-| Receive                                      | Transmit
 face |bytes    packets errs drop fifo frame compressed|bytes packets errs drop fifo colls carrier compressed
enp3s0: 12500000 150000  0    2    0    0     0          8500000 90000   0    0    0    0     0       0
```

The counters include:

* Received bytes.
* Received packets.
* Receive errors.
* Receive drops.
* Transmitted bytes.
* Transmitted packets.
* Transmit errors.
* Transmit drops.

Inspect TCP statistics:

```bash
cat /proc/net/snmp
```

Inspect socket information:

```bash
cat /proc/net/sockstat
```

These interfaces are useful for custom monitoring scripts and system-level diagnostics.

# 🗁 Monitoring Network Activity with watch

The `watch` command repeatedly executes another command.

Monitor interface statistics:

```bash
watch -n 1 'ip -s link'
```

Monitor active connections:

```bash
watch -n 2 'ss -s'
```

Monitor listening ports:

```bash
watch -n 2 'ss -tuln'
```

Monitor routing information:

```bash
watch -n 5 'ip route'
```

Monitor network interface traffic:

```bash
watch -n 1 'cat /proc/net/dev'
```

Press `Ctrl + C` to stop monitoring.

# 🗁 Understanding Network Monitoring Metrics

Network performance must be evaluated using several metrics together.

| Metric | What it tells you |
|---|---|
| Bandwidth | Maximum potential data transfer capacity |
| Throughput | Actual data transferred per unit of time |
| Latency | Time required for data to travel and return |
| Jitter | Variation in packet delay |
| Packet loss | Packets that fail to reach their destination |
| IOPS | Not generally a network interface metric; used primarily for storage operations |
| Packet rate | Number of packets transmitted or received per second |
| Errors | Packets or transmissions affected by errors |
| Drops | Packets discarded by an interface or network component |

For example:

A video call may experience poor quality because of high latency, jitter, or packet loss even when available bandwidth is sufficient.

A file transfer may be slow because of low throughput, TCP congestion, packet retransmissions, or a bottleneck elsewhere in the network path.

A server may have high network traffic but still operate normally if the traffic is expected and the interface is not overloaded.

# 🗁 Common Network Monitoring Problems

**No Network Connectivity**

Check interface status:

```bash
ip link
```

Check IP addresses:

```bash
ip addr
```

Check routing:

```bash
ip route
```

Test the local gateway:

```bash
ping -c 4 192.168.1.1
```

Test an external IP address:

```bash
ping -c 4 1.1.1.1
```

Test DNS:

```bash
getent hosts example.com
```

This sequence helps separate interface, local network, routing, and DNS problems.

**Slow Internet Connection**

Inspect bandwidth:

```bash
sar -n DEV 1
```

Identify bandwidth-heavy connections:

```bash
sudo iftop -nN
```

Check latency:

```bash
ping -c 10 1.1.1.1
```

Inspect the network path:

```bash
mtr -r -c 10 example.com
```

**High Packet Loss**

Inspect interface counters:

```bash
ip -s link
```

Inspect network errors:

```bash
sar -n EDEV 1
```

Check the network path:

```bash
mtr -r -c 20 example.com
```

Investigate cabling, wireless signal quality, interface errors, congestion, and routing.

**DNS Resolution Failure**

Inspect resolver configuration:

```bash
resolvectl status
```

Test DNS:

```bash
dig example.com
```

Query a specific resolver:

```bash
dig @1.1.1.1 example.com
```

Compare the results to determine whether the issue is related to the local resolver or upstream DNS service.

**Unexpected Bandwidth Consumption**

Identify active connections:

```bash
sudo ss -tunap
```

Monitor bandwidth by connection:

```bash
sudo iftop -nN
```

Identify traffic by process:

```bash
sudo nethogs
```

Investigate unexpected applications, background downloads, backups, synchronization services, and suspicious processes.

**Network Interface Errors**

Inspect:

```bash
ip -s link
```

Check hardware statistics:

```bash
sudo ethtool -S enp3s0
```

Review kernel messages:

```bash
sudo journalctl -k -b | grep -Ei 'network|ethernet|link|firmware'
```

Investigate physical connections, drivers, transceivers, and interface hardware.

# 🗁 Practical Network Monitoring Workflow

Use this sequence when investigating a network performance or connectivity problem.

**Step 1: Identify Network Interfaces**

```bash
ip link
```

**Step 2: Inspect IP Configuration**

```bash
ip addr
```

**Step 3: Check the Routing Table**

```bash
ip route
```

**Step 4: Check Interface Statistics**

```bash
ip -s link
```

**Step 5: Test Basic Connectivity**

```bash
ping -c 4 1.1.1.1
```

**Step 6: Test DNS Resolution**

```bash
dig example.com
```

**Step 7: Monitor Bandwidth**

```bash
sar -n DEV 1
```

**Step 8: Identify Active Connections**

```bash
sudo ss -tunap
```

**Step 9: Investigate the Network Path**

```bash
mtr -r -c 10 example.com
```

**Step 10: Capture Packets if Necessary**

```bash
sudo tcpdump -i enp3s0 -c 100
```

This workflow moves from basic network configuration to detailed traffic and packet-level investigation.

# 🗁 Example: Investigating Slow Network Performance

Assume a Linux server is experiencing slow file transfers.

Start by checking interface statistics:

```bash
ip -s link show enp3s0
```

Look for increasing errors and dropped packets.

Next, monitor bandwidth:

```bash
sar -n DEV 1
```

Check whether the interface is transmitting or receiving at an unexpectedly low or high rate.

Identify active connections:

```bash
sudo ss -tunap
```

Monitor individual connections:

```bash
sudo iftop -nN -i enp3s0
```

Check latency and packet loss:

```bash
ping -c 10 192.168.1.1
```

Investigate the path to the remote system:

```bash
mtr -r -c 20 192.168.1.100
```

Finally, test actual throughput between the systems:

```bash
iperf3 -c 192.168.1.100
```

Use the results to determine whether the problem is associated with:

* Local interface errors.
* Network congestion.
* Routing or latency.
* Packet loss.
* Remote system performance.
* Application-level limitations.

# 🗁 Practical Exercises

**Exercise 1: Inspect Network Interfaces**

Run:

```bash
ip link
ip addr
```

Identify your Ethernet, wireless, and loopback interfaces.

**Exercise 2: Inspect Interface Statistics**

Run:

```bash
ip -s link
```

Record received bytes, transmitted bytes, packet counts, errors, and drops.

**Exercise 3: Monitor Bandwidth**

Install and run:

```bash
sudo apt install nload
nload
```

Observe incoming and outgoing traffic.

**Exercise 4: Monitor Active Connections**

Run:

```bash
ss -tuln
ss -s
```

Identify listening ports and connection statistics.

**Exercise 5: Test Network Latency**

Run:

```bash
ping -c 10 1.1.1.1
```

Record the average latency and packet loss.

**Exercise 6: Inspect a Network Path**

Install and run:

```bash
sudo apt install mtr
mtr -r -c 10 example.com
```

Observe the intermediate hops and response times.

**Exercise 7: Capture DNS Traffic**

Run:

```bash
sudo tcpdump -i any -c 20 port 53
```

In another terminal, execute:

```bash
dig example.com
```

Observe the DNS packets.

**Exercise 8: Measure Network Throughput**

Set up `iperf3` between two systems.

Run the server:

```bash
iperf3 -s
```

Run the client:

```bash
iperf3 -c SERVER_IP
```

Record the measured throughput.

**Exercise 9: Track Historical Traffic**

Install and configure `vnstat`:

```bash
sudo apt install vnstat
sudo systemctl enable --now vnstat
vnstat
```

Inspect daily and monthly traffic reports.

# 🗁 Knowledge Check

1. Which command displays Linux network interfaces?
2. How can you inspect received and transmitted packet counters?
3. What is the purpose of `sar -n DEV`?
4. Which utility identifies bandwidth consumption by remote connections?
5. Which utility identifies network bandwidth usage by process?
6. What is the difference between `ss` and `netstat`?
7. How can you test network latency and packet loss?
8. What is the purpose of `mtr`?
9. Which utility captures and analyzes network packets?
10. How can you measure throughput between two Linux systems?
11. What is the difference between bandwidth and throughput?
12. Why does a failed ping not always indicate that a remote service is unavailable?

# 🗁 Key Takeaways

* `ip` displays and manages network interfaces, addresses, and routes.
* `ip -s link` monitors interface traffic counters, errors, and drops.
* `sar` provides real-time and historical network statistics.
* `iftop` monitors bandwidth by network connection.
* `nload` provides a visual representation of incoming and outgoing traffic.
* `vnstat` maintains historical network traffic statistics.
* `ss` displays active connections and listening sockets.
* `dig` and `resolvectl` help investigate DNS problems.
* `ping` measures connectivity and round-trip time.
* `traceroute` and `mtr` help investigate network paths.
* `tcpdump` captures network packets for detailed analysis.
* `nethogs` identifies network usage by process.
* `iperf3` measures network throughput between systems.
* Network performance requires analyzing latency, jitter, packet loss, throughput, and errors together.

# 🗁 Further Reading

* Linux IP utility documentation: <https://man7.org/linux/man-pages/man8/ip.8.html>
* Linux `ss` manual: <https://man7.org/linux/man-pages/man8/ss.8.html>
* Linux `sar` manual: <https://man7.org/linux/man-pages/man1/sar.1.html>
* tcpdump documentation: <https://www.tcpdump.org/manpages/tcpdump.1.html>
* Wireshark documentation: <https://www.wireshark.org/docs/>
* iperf3 documentation: <https://iperf.fr/iperf-doc.php>
* MTR project: <https://github.com/traviscross/mtr>
* vnStat project: <https://humdi.net/vnstat/>
