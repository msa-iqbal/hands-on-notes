# Network Monitoring

Network monitoring is the process of observing network interfaces, traffic, connectivity, bandwidth utilization, packet delivery, and network performance.

Operating systems provide several tools and interfaces for monitoring network activity. These tools help administrators identify connectivity problems, traffic bottlenecks, packet loss, interface errors, and abnormal network behavior.

# 🗁 Network Monitoring Fundamentals

### 🖆 What Is Network Monitoring?

Network monitoring collects and analyzes information about network communication and interface activity.

Common monitoring areas include:

* Network interface status.
* Incoming and outgoing traffic.
* Bandwidth utilization.
* Packet transmission and reception.
* Packet errors and drops.
* Network latency.
* Packet loss.
* Connection states.
* Socket activity.
* Routing information.
* DNS resolution.
* Network service availability.

### 🖆 Network Monitoring Layers

```mermaid
flowchart TD
    A[Applications] --> B[Transport Layer]
    B --> C[Network Layer]
    C --> D[Network Interface]
    D --> E[Network Driver]
    E --> F[Physical Network]
```

| Layer | Monitoring Focus |
|---|---|
| Application | Service availability and response time |
| Transport | TCP and UDP connections |
| Network | IP traffic and routing |
| Interface | Packets, bytes, errors, and drops |
| Driver | Interface and hardware statistics |
| Physical network | Link state and transmission quality |

# 🗁 Network Interface Monitoring

A network interface connects an operating system to a network.

Examples include:

* Ethernet interfaces.
* Wireless interfaces.
* Loopback interfaces.
* Virtual network interfaces.
* Bridge interfaces.
* Tunnel interfaces.

### 🖆 List Network Interfaces

Use `ip`:

```bash
ip link show
```

Display IP addresses:

```bash
ip address show
```

Display routing information:

```bash
ip route show
```

### 🖆 Inspect Interface Statistics

```bash
ip -s link
```

Example:

```text
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    RX: bytes packets errors dropped missed mcast
    104857600 120000 0 10 0 100

    TX: bytes packets errors dropped carrier collsns
    52428800 80000 0 0 0 0
```

Important fields:

| Field | Description |
|---|---|
| RX | Received traffic |
| TX | Transmitted traffic |
| bytes | Total transferred bytes |
| packets | Number of packets |
| errors | Transmission or reception errors |
| dropped | Packets discarded by the interface |
| missed | Packets missed by the device or driver |
| carrier | Transmission carrier errors |

### 🖆 Inspect Interface Link Status

```bash
ip link show eth0
```

Check whether the interface is operational:

```bash
cat /sys/class/net/eth0/operstate
```

Possible states include:

* `up`
* `down`
* `unknown`
* `dormant`
* `lowerlayerdown`

### 🖆 Inspect Interface Speed and Duplex

Install `ethtool`:

```bash
sudo apt install ethtool
```

Inspect Ethernet information:

```bash
sudo ethtool eth0
```

Important properties include:

* Speed.
* Duplex mode.
* Auto-negotiation.
* Link detected.

A mismatch in speed or duplex settings can cause network performance problems.

# 🗁 Bandwidth Monitoring

Bandwidth monitoring measures the amount of network data transferred over time.

Common units include:

* bit/s.
* Kbit/s.
* Mbit/s.
* Gbit/s.
* Byte/s.
* KiB/s.
* MiB/s.

### 🖆 Calculate Network Throughput

Network throughput can be calculated using:

```text
Throughput = Data transferred / Time elapsed
```

For example:

```text
Data transferred = 100 MB
Time elapsed = 10 seconds

Throughput = 100 MB / 10 seconds
Throughput = 10 MB/s
```

To convert bytes per second to bits per second:

```text
Bits per second = Bytes per second × 8
```

Therefore:

```text
10 MB/s = 80 Mbit/s
```

Use consistent decimal or binary units when comparing measurements.

### 🖆 Monitor Interface Traffic with ip

Inspect interface counters:

```bash
ip -s link show eth0
```

Run the command repeatedly and compare counter differences.

The counters are cumulative, so throughput requires measuring the change over a known time interval.

### 🖆 Monitor Interface Traffic with sar

The `sar` utility can collect network interface statistics.

Install:

```bash
sudo apt install sysstat
```

Display interface traffic:

```bash
sar -n DEV 1
```

Display interface errors:

```bash
sar -n EDEV 1
```

Display TCP statistics:

```bash
sar -n TCP,ETCP 1
```

These reports help identify traffic patterns and network errors.

# 🗁 Linux Network Monitoring Tools

### 🖆 ss

The `ss` command displays socket information.

List listening TCP and UDP sockets:

```bash
ss -tuln
```

Display all TCP connections:

```bash
ss -tan
```

Display all UDP sockets:

```bash
ss -uan
```

Display process information:

```bash
sudo ss -tulpn
```

Display established TCP connections:

```bash
ss -tan state established
```

Important socket states include:

| State | Description |
|---|---|
| LISTEN | Waiting for incoming connections |
| ESTABLISHED | Active TCP connection |
| TIME-WAIT | Waiting before connection resources are fully released |
| CLOSE-WAIT | Waiting for the local application to close its socket |
| SYN-SENT | Connection request sent |
| SYN-RECV | Connection request received |
| FIN-WAIT-1 | Waiting for connection termination acknowledgment |
| FIN-WAIT-2 | Waiting for the peer to close its side |
| LAST-ACK | Waiting for final acknowledgment |

### 🖆 tcpdump

`tcpdump` captures and analyzes network packets.

Install:

```bash
sudo apt install tcpdump
```

Capture packets on an interface:

```bash
sudo tcpdump -i eth0
```

Capture a limited number of packets:

```bash
sudo tcpdump -i eth0 -c 20
```

Capture TCP traffic:

```bash
sudo tcpdump -i eth0 tcp
```

Capture traffic on a specific port:

```bash
sudo tcpdump -i eth0 port 443
```

Capture traffic involving a host:

```bash
sudo tcpdump -i eth0 host 192.168.1.10
```

Save captured packets:

```bash
sudo tcpdump -i eth0 -w capture.pcap
```

Read a capture file:

```bash
tcpdump -r capture.pcap
```

### 🖆 nload

`nload` provides a real-time traffic visualization for network interfaces.

Install:

```bash
sudo apt install nload
```

Run:

```bash
nload
```

Select a specific interface:

```bash
nload eth0
```

It displays incoming and outgoing traffic rates.

### 🖆 iftop

`iftop` displays bandwidth usage by network connections.

Install:

```bash
sudo apt install iftop
```

Run:

```bash
sudo iftop -i eth0
```

It helps identify which remote hosts are consuming bandwidth.

### 🖆 nethogs

`nethogs` displays network bandwidth usage by process.

Install:

```bash
sudo apt install nethogs
```

Run:

```bash
sudo nethogs
```

Select an interface:

```bash
sudo nethogs eth0
```

This is useful when an application generates unexpected network traffic.

### 🖆 vnstat

`vnstat` maintains network traffic statistics over time.

Install:

```bash
sudo apt install vnstat
```

Enable its service:

```bash
sudo systemctl enable --now vnstat
```

Display traffic statistics:

```bash
vnstat
```

Display daily usage:

```bash
vnstat -d
```

Display monthly usage:

```bash
vnstat -m
```

Display hourly usage:

```bash
vnstat -h
```

Display interface-specific statistics:

```bash
vnstat -i eth0
```

Unlike temporary traffic viewers, `vnstat` maintains historical traffic records.

# 🗁 Network Connectivity Monitoring

Connectivity monitoring verifies whether a system can communicate with other network devices and services.

### 🖆 ping

`ping` checks reachability using ICMP Echo Request and Echo Reply messages.

Test a destination:

```bash
ping 8.8.8.8
```

Send a limited number of packets:

```bash
ping -c 5 8.8.8.8
```

Set the packet interval:

```bash
ping -i 2 8.8.8.8
```

Important output information:

* Packet transmission count.
* Packet reception count.
* Packet loss percentage.
* Round-trip time.
* Minimum, average, and maximum latency.

A failed ping does not always indicate that a destination is unavailable. Firewalls and network policies may block ICMP traffic.

### 🖆 traceroute

`traceroute` identifies intermediate network hops between a source and destination.

Install:

```bash
sudo apt install traceroute
```

Run:

```bash
traceroute example.com
```

It helps identify routing paths and possible network delays.

### 🖆 tracepath

`tracepath` traces a network route without requiring the same privileges as many traditional traceroute configurations.

Run:

```bash
tracepath example.com
```

It can also provide information about the path MTU.

### 🖆 mtr

`mtr` combines continuous ping and route tracing.

Install:

```bash
sudo apt install mtr
```

Run:

```bash
mtr example.com
```

Generate a report:

```bash
mtr -r -c 20 example.com
```

Important information includes:

* Loss percentage.
* Sent packets.
* Received packets.
* Average latency.
* Best latency.
* Worst latency.
* Standard deviation.

Packet loss shown at an intermediate router does not necessarily indicate end-to-end packet loss. Some routers limit or deprioritize diagnostic responses.

# 🗁 DNS Monitoring

DNS monitoring checks whether domain names resolve correctly.

### 🖆 Check DNS Resolution

Use `getent`:

```bash
getent hosts example.com
```

Use `nslookup`:

```bash
nslookup example.com
```

Use `dig`:

```bash
dig example.com
```

Check a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

### 🖆 Inspect DNS Response Time

```bash
dig example.com
```

Inspect the query time in the output:

```text
;; Query time: 25 msec
```

Repeated measurements can help identify DNS resolution delays.

### 🖆 Check Reverse DNS

```bash
dig -x 8.8.8.8
```

Reverse DNS maps an IP address to a hostname when a corresponding PTR record exists.

# 🗁 TCP and UDP Monitoring

TCP and UDP are transport-layer protocols with different communication characteristics.

### 🖆 Monitor TCP Connections

```bash
ss -tan
```

Display TCP connection statistics:

```bash
ss -s
```

Inspect TCP kernel statistics:

```bash
nstat
```

Display selected TCP statistics:

```bash
nstat -az | grep -E 'TcpRetransSegs|TcpInErrs|TcpOutRsts'
```

Important indicators include:

* TCP retransmissions.
* Failed connection attempts.
* Connection resets.
* Segment errors.
* Active connections.

### 🖆 Monitor UDP Activity

```bash
ss -uan
```

Display UDP statistics:

```bash
nstat -az | grep -E 'UdpInDatagrams|UdpOutDatagrams|UdpInErrors|UdpRcvbufErrors'
```

UDP does not provide TCP-style delivery acknowledgments or retransmission mechanisms. Applications using UDP may need their own reliability and performance monitoring.

# 🗁 Network Interface Errors

Interface errors can indicate hardware, driver, configuration, or network problems.

### 🖆 Inspect Interface Counters

```bash
ip -s link
```

For additional driver statistics:

```bash
sudo ethtool -S eth0
```

Common indicators include:

| Indicator | Possible Meaning |
|---|---|
| RX errors | Problems receiving packets |
| TX errors | Problems transmitting packets |
| RX dropped | Received packets discarded |
| TX dropped | Transmitted packets discarded |
| CRC errors | Frame integrity problems |
| Carrier errors | Physical link or signaling problems |
| Collisions | Shared-medium or duplex-related issues |

The exact counters depend on the network driver and hardware.

### 🖆 Inspect Kernel Network Messages

```bash
dmesg | grep -i -E 'network|eth|link|nic'
```

Inspect network-related journal messages:

```bash
journalctl -k | grep -i -E 'network|eth|link|nic'
```

These commands can reveal interface resets, link failures, driver errors, and device initialization problems.

# 🗁 Network Monitoring with Prometheus

Prometheus can monitor Linux network interfaces through Node Exporter.

### 🖆 Important Network Metrics

| Metric | Description |
|---|---|
| `node_network_receive_bytes_total` | Total received bytes |
| `node_network_transmit_bytes_total` | Total transmitted bytes |
| `node_network_receive_packets_total` | Total received packets |
| `node_network_transmit_packets_total` | Total transmitted packets |
| `node_network_receive_errs_total` | Receive errors |
| `node_network_transmit_errs_total` | Transmit errors |
| `node_network_receive_drop_total` | Received packets dropped |
| `node_network_transmit_drop_total` | Transmitted packets dropped |
| `node_network_up` | Interface operational state |

### 🖆 Monitor Incoming Throughput

```promql
rate(node_network_receive_bytes_total[5m]) * 8
```

This calculates incoming throughput in bits per second.

### 🖆 Monitor Outgoing Throughput

```promql
rate(node_network_transmit_bytes_total[5m]) * 8
```

### 🖆 Monitor Received Packet Rate

```promql
rate(node_network_receive_packets_total[5m])
```

### 🖆 Monitor Transmitted Packet Rate

```promql
rate(node_network_transmit_packets_total[5m])
```

### 🖆 Monitor Receive Errors

```promql
rate(node_network_receive_errs_total[5m])
```

### 🖆 Monitor Interface Drops

```promql
rate(node_network_receive_drop_total[5m])
```

### 🖆 Monitor Interface Status

```promql
node_network_up
```

A value of `1` indicates an operational interface, while `0` indicates that it is not operational.

# 🗁 Network Alerting

Network alerts help administrators identify connectivity and performance problems.

### 🖆 Bandwidth Alerts

Monitor:

* Sustained high bandwidth utilization.
* Unexpected traffic spikes.
* Unusual incoming traffic.
* Unusual outgoing traffic.
* Long-running high-bandwidth connections.

### 🖆 Interface Alerts

Monitor:

* Interface unavailable.
* Link state changes.
* Increasing receive errors.
* Increasing transmit errors.
* Increasing packet drops.

### 🖆 Connectivity Alerts

Monitor:

* Gateway reachability.
* DNS resolution failures.
* External endpoint availability.
* Packet loss.
* High round-trip latency.

### 🖆 Service Alerts

Monitor:

* TCP service availability.
* Unexpected listening ports.
* Connection failures.
* Abnormal connection counts.
* Application response time.

Alert thresholds should account for normal traffic patterns and expected network behavior.

# 🗁 Network Troubleshooting

### 🖆 Network Interface Is Down

Inspect interfaces:

```bash
ip link show
```

Inspect IP configuration:

```bash
ip address show
```

Inspect link state:

```bash
sudo ethtool eth0
```

Check kernel messages:

```bash
dmesg | tail -100
```

Possible causes:

* Disabled interface.
* Cable disconnection.
* Switch port failure.
* Driver problems.
* Hardware failure.

### 🖆 High Network Latency

Measure latency:

```bash
ping -c 10 8.8.8.8
```

Trace the route:

```bash
mtr -r -c 20 8.8.8.8
```

Inspect interface traffic:

```bash
sar -n DEV 1
```

Possible causes:

* Network congestion.
* Routing problems.
* Wireless interference.
* High system load.
* Slow remote services.

### 🖆 Packet Loss

Inspect connectivity:

```bash
ping -c 100 8.8.8.8
```

Inspect route behavior:

```bash
mtr -r -c 100 8.8.8.8
```

Inspect interface errors:

```bash
ip -s link
```

Possible causes:

* Physical link problems.
* Network congestion.
* Faulty hardware.
* Wireless interference.
* Router or firewall behavior.

### 🖆 High Network Bandwidth Usage

Identify active connections:

```bash
sudo ss -tunap
```

Inspect interface bandwidth:

```bash
sudo iftop -i eth0
```

Identify processes:

```bash
sudo nethogs eth0
```

Inspect historical usage:

```bash
vnstat -d
```

Possible causes:

* Large file transfers.
* Backup synchronization.
* Software updates.
* Video streaming.
* Excessive application requests.
* Unexpected background processes.

### 🖆 DNS Resolution Failure

Inspect configured DNS information:

```bash
cat /etc/resolv.conf
```

Test resolution:

```bash
getent hosts example.com
```

Query a DNS server:

```bash
dig @8.8.8.8 example.com
```

Possible causes:

* Incorrect DNS configuration.
* Unavailable DNS servers.
* Network connectivity problems.
* Firewall restrictions.
* DNS record problems.

### 🖆 Application Port Is Not Listening

Inspect listening sockets:

```bash
sudo ss -tulpn
```

Inspect a specific port:

```bash
sudo ss -tulpn | grep ':8080'
```

Check the associated service:

```bash
sudo systemctl status nginx
```

Possible causes:

* Service stopped.
* Incorrect port configuration.
* Application startup failure.
* Port conflict.
* Binding to an unexpected IP address.

# 🗁 Network Monitoring Best Practices

* Monitor network interfaces continuously.
* Track incoming and outgoing bandwidth.
* Monitor packet errors and drops.
* Establish normal latency and packet-loss baselines.
* Monitor TCP connection states.
* Monitor DNS resolution performance.
* Track gateway and service availability.
* Identify high-bandwidth processes.
* Monitor interface speed and duplex settings.
* Collect historical network statistics.
* Configure alerts for abnormal traffic and connectivity.
* Correlate network metrics with CPU, memory, and storage metrics.

# 🗁 Practical Labs

### 🖆 Lab: Inspect Network Interfaces

Objective: Understand interface configuration and operational state.

Run:

```bash
ip link show
```

Display addresses:

```bash
ip address show
```

Inspect statistics:

```bash
ip -s link
```

Tasks:

* Identify available network interfaces.
* Record interface names.
* Identify operational interfaces.
* Record IP addresses.
* Inspect received and transmitted packet counters.

### 🖆 Lab: Monitor Network Bandwidth

Objective: Observe real-time network traffic.

Install:

```bash
sudo apt install nload iftop vnstat
```

Run:

```bash
nload
```

Inspect connections:

```bash
sudo iftop
```

Display historical usage:

```bash
vnstat -d
```

Tasks:

* Observe incoming traffic.
* Observe outgoing traffic.
* Identify active remote connections.
* Compare current traffic with historical usage.

### 🖆 Lab: Monitor TCP Connections

Objective: Inspect active and listening sockets.

Run:

```bash
ss -tuln
```

Display established connections:

```bash
ss -tan state established
```

Display process information:

```bash
sudo ss -tulpn
```

Tasks:

* Identify listening ports.
* Record established connections.
* Identify processes associated with listening sockets.
* Inspect TCP connection states.

### 🖆 Lab: Test Network Connectivity

Objective: Diagnose basic connectivity and routing.

Test an IP address:

```bash
ping -c 5 8.8.8.8
```

Test DNS resolution:

```bash
getent hosts example.com
```

Trace the route:

```bash
traceroute example.com
```

Tasks:

* Record average round-trip time.
* Identify packet loss.
* Verify DNS resolution.
* Inspect intermediate network hops.

### 🖆 Lab: Capture Network Packets

Objective: Understand packet capture and filtering.

Install:

```bash
sudo apt install tcpdump
```

Capture packets:

```bash
sudo tcpdump -i any -c 50
```

Capture DNS traffic:

```bash
sudo tcpdump -i any port 53
```

Save packets:

```bash
sudo tcpdump -i any -w network-lab.pcap
```

Tasks:

* Identify source and destination addresses.
* Identify communication protocols.
* Inspect DNS requests.
* Save a packet capture for further analysis.

### 🖆 Lab: Inspect Network Errors

Objective: Identify interface and transport-layer problems.

Run:

```bash
ip -s link
```

Inspect driver statistics:

```bash
sudo ethtool -S eth0
```

Inspect TCP statistics:

```bash
nstat
```

Tasks:

* Record interface errors.
* Record packet drops.
* Inspect TCP retransmission counters.
* Explain why counters should be monitored over time rather than interpreted from a single snapshot.

# 🗁 Summary

Network monitoring provides visibility into network interfaces, traffic, bandwidth, connectivity, sockets, packet delivery, and network performance.

Important concepts include:

* Network interface statistics.
* Bandwidth and throughput.
* Latency and packet loss.
* TCP and UDP monitoring.
* DNS and connectivity monitoring.
* Linux network monitoring tools.
* Prometheus network metrics.
* Network alerting and troubleshooting.

Effective network monitoring helps identify communication failures, performance bottlenecks, abnormal traffic, and connectivity problems before they significantly affect applications and services.
