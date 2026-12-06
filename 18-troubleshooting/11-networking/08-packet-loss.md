# Packet Loss

Packet loss occurs when one or more data packets fail to reach their intended destination across a network.

Networks transmit information by dividing data into packets. Each packet contains information required for delivery, including source and destination addresses, protocol information, and payload data.

When packets are lost, applications may experience:

* Slow internet connectivity.
* Interrupted video and audio calls.
* Online gaming lag.
* Slow file transfers.
* Unstable VPN connections.
* SSH session interruptions.
* Application timeouts.
* Poor VoIP call quality.
* Inconsistent website performance.
* Unreliable remote desktop sessions.

Packet loss can occur on a local network, across an internet connection, inside a data center, or along a remote service's network path.

For example:

```text
Client IP:       192.168.10.50
Gateway IP:      192.168.10.1
Server IP:       203.0.113.20
Protocol:        ICMP / TCP / UDP
Expected Traffic: Client to Server
```

If a client transmits 100 packets and the destination receives only 95, the observed packet loss is 5%.

Packet loss is not always caused by a faulty cable or network device. It may result from congestion, overloaded interfaces, wireless interference, routing problems, faulty hardware, software errors, or intentional traffic filtering.

The objective of troubleshooting is to identify where packets are lost, determine why they are being discarded, and correct the underlying problem.

# 🗁 Understand How Packet Loss Happens

When a device sends data, packets travel through multiple network components before reaching their destination.

A typical path may include:

```mermaid
flowchart LR
    A["Client"] --> B["Access Switch"]
    B --> C["Gateway Router"]
    C --> D["ISP Network"]
    D --> E["Internet Router"]
    E --> F["Destination Server"]
```

Every network component must receive, process, and forward packets correctly.

Packet loss may occur when:

* A network interface drops incoming packets.
* A switch experiences congestion.
* A router exceeds its forwarding capacity.
* A wireless signal becomes unstable.
* An ISP experiences congestion.
* A firewall discards packets.
* A network cable or transceiver is faulty.
* A routing path becomes unstable.
* A device has insufficient memory or processing capacity.

In TCP communication, lost packets can trigger retransmissions. TCP attempts to recover missing data, but retransmissions increase latency and reduce throughput.

UDP does not provide built-in retransmission or delivery guarantees. Applications using UDP must implement their own recovery mechanisms when required.

# 🗁 Packet Loss Calculation

Packet loss percentage measures the proportion of transmitted packets that do not arrive at the destination.

The formula is:

$$
\text{Packet Loss (\%)} =
\frac{\text{Packets Sent} - \text{Packets Received}}
{\text{Packets Sent}} \times 100
$$

Example:

```text
Packets Sent:       100
Packets Received:    95
Packets Lost:         5
```

Calculation:

$$
\frac{100-95}{100} \times 100 = 5\%
$$

The observed packet loss is 5%.

Another example:

```text
Packets Sent:       500
Packets Received:   500
Packets Lost:         0
```

The observed packet loss is 0%.

Packet loss measurements depend on the measurement method, test duration, protocol, and destination. A short test may not represent actual application performance.

# 🗁 Common Causes of Packet Loss

| Cause | Description |
|---|---|
| Network congestion | Traffic exceeds available bandwidth or forwarding capacity |
| Faulty Ethernet cable | Damaged cable causes transmission errors |
| Loose connectors | Unstable physical connections interrupt communication |
| Wireless interference | Radio interference corrupts or prevents frame delivery |
| Weak Wi-Fi signal | Poor signal quality causes retransmissions and failed frames |
| Duplex mismatch | Different duplex settings cause collisions or performance problems |
| Interface errors | CRC, frame, or input errors indicate possible physical or link problems |
| Router overload | Router cannot process packets at the required rate |
| Switch congestion | Switch queues overflow under heavy traffic |
| ISP problems | Packet loss occurs within the provider's network |
| Routing instability | Route changes or forwarding problems interrupt traffic |
| Firewall filtering | Security policies intentionally discard packets |
| MTU mismatch | Oversized packets cannot traverse the path correctly |
| Hardware failure | Network interface, switch, router, or transceiver is defective |
| Driver problems | Network driver defects affect packet processing |
| CPU or memory exhaustion | Device resources become insufficient |
| Buffer overflow | Packets are dropped when queues or buffers become full |
| Software defects | Operating system or application networking bugs cause loss |

# 🗁 Step 1: Confirm and Measure Packet Loss

Start by measuring packet loss from the affected client.

**Windows**

```powershell
ping -n 100 192.168.10.1
```

**Linux**

```bash
ping -c 100 192.168.10.1
```

**macOS**

```bash
ping -c 100 192.168.10.1
```

Replace the example address with the actual destination.

Example Windows output:

```text
Packets: Sent = 100, Received = 95, Lost = 5 (5% loss)
```

Example Linux output:

```text
100 packets transmitted, 95 received, 5% packet loss
```

Record:

* Test source IP.
* Destination IP.
* Number of packets transmitted.
* Number of packets received.
* Packet loss percentage.
* Minimum latency.
* Average latency.
* Maximum latency.
* Test duration.
* Time of occurrence.

Repeat the test at different times.

If packet loss occurs only during peak usage, investigate congestion and bandwidth utilization.

If packet loss occurs continuously, inspect physical connectivity, interface errors, routing, and hardware.

# 🗁 Step 2: Test the Local Network Gateway

The first important test is communication between the client and its default gateway.

Find the gateway address.

**Windows**

```powershell
ipconfig
```

**Linux**

```bash
ip route
```

**macOS**

```bash
route -n get default
```

Suppose the gateway is:

```text
192.168.10.1
```

Run:

```bash
ping -c 100 192.168.10.1
```

On Windows:

```powershell
ping -n 100 192.168.10.1
```

Interpret the result:

| Result | Possible Meaning |
|---|---|
| 0% loss | No loss observed during this test |
| Intermittent loss | Possible congestion, interference, or physical problem |
| Continuous loss | Possible local connectivity problem or ICMP filtering |
| High latency | Possible congestion or device processing delay |

If packet loss occurs between the client and gateway, investigate the local network before troubleshooting the ISP or remote destination.

Check:

* Ethernet cable.
* Network adapter.
* Switch port.
* Wi-Fi signal.
* Access point.
* VLAN configuration.
* Gateway interface.
* Local network congestion.

A gateway may rate-limit or deprioritize ICMP responses. Confirm the result with application traffic or another suitable test before concluding that forwarding traffic is being lost.

# 🗁 Step 3: Compare Multiple Network Destinations

Test several destinations to determine whether packet loss is local, external, or destination-specific.

Example:

```bash
ping -c 100 192.168.10.1
```

```bash
ping -c 100 1.1.1.1
```

```bash
ping -c 100 8.8.8.8
```

You can also test a known internal server:

```bash
ping -c 100 192.168.10.20
```

Compare the results:

| Gateway | Internal Server | Internet | Possible Problem |
|---|---|---|---|
| Loss | Loss | Loss | Local network or gateway |
| No loss | Loss | No loss | Internal route, server, or ICMP policy |
| No loss | No loss | Loss | Upstream network or destination path |
| No loss | No loss | No loss | No loss observed in these tests |
| Intermittent loss | Intermittent loss | Intermittent loss | Shared network component or congestion |

These patterns are diagnostic clues, not definitive proof. Different destinations may use different routes and traffic policies.

# 🗁 Step 4: Check Ethernet Cable and Physical Connections

Faulty physical connections are common causes of packet loss.

Inspect:

* Ethernet cable condition.
* RJ45 connector condition.
* Patch panel connections.
* Wall network sockets.
* Switch port.
* Network adapter port.
* Cable category and length.
* Transceiver compatibility.
* Link stability.

Look for:

* Bent connector pins.
* Broken cable clips.
* Loose connectors.
* Damaged cable jackets.
* Poor cable termination.
* Corrosion.
* Unstable link indicators.

Perform a controlled cable replacement using a known-good Ethernet cable.

If the issue disappears after replacing the cable, the original cable or termination may be defective.

Also test another switch port where possible.

Avoid replacing multiple components simultaneously. Change one component at a time so the faulty part can be identified.

# 🗁 Step 5: Inspect Network Interface Errors

Network interfaces maintain counters that help identify physical and link-layer problems.

Common indicators include:

| Counter | Meaning |
|---|---|
| RX errors | Errors while receiving packets |
| TX errors | Errors while transmitting packets |
| CRC errors | Frames fail cyclic redundancy checks |
| Frame errors | Invalid frame structure or alignment |
| Dropped packets | Packets discarded by the interface or operating system |
| Carrier errors | Link signal or carrier-related problems |
| Overruns | Receive processing cannot keep up with incoming traffic |
| Collisions | Ethernet transmission collisions, relevant to older or half-duplex environments |

**Linux**

Inspect interface statistics:

```bash
ip -s link
```

Example:

```text
2: eth0:
    RX: bytes packets errors dropped overrun mcast
    100000 1000 12 8 0 20
    TX: bytes packets errors dropped carrier collsns
    90000  900  2  0  1  0
```

Inspect detailed statistics:

```bash
sudo ethtool -S eth0
```

Check interface information:

```bash
sudo ethtool eth0
```

**Windows**

Inspect adapter statistics:

```powershell
Get-NetAdapterStatistics
```

Inspect adapter status:

```powershell
Get-NetAdapter
```

**macOS**

Inspect interface counters:

```bash
netstat -ib
```

Inspect interface details:

```bash
ifconfig
```

Take measurements at two different times and compare the counters.

Counters that increase during the period of packet loss are more useful than counters containing old historical errors.

# 🗁 Step 6: Check Speed and Duplex Mismatch

Ethernet speed and duplex settings must be compatible between connected devices.

A duplex mismatch can cause:

* Collisions.
* Late collisions.
* CRC errors.
* Retransmissions.
* Reduced throughput.
* Intermittent packet loss.

Inspect Linux interface settings:

```bash
sudo ethtool eth0
```

Example:

```text
Speed: 1000Mb/s
Duplex: Full
Auto-negotiation: on
Link detected: yes
```

Check the switch port configuration through the switch management interface or CLI.

For a typical modern Ethernet connection, auto-negotiation should be configured consistently on both sides.

Do not force one side to a fixed speed or duplex while leaving the other side configured differently.

After correcting the configuration, verify:

* Negotiated speed.
* Duplex mode.
* Interface errors.
* Link stability.
* Packet loss.

# 🗁 Step 7: Check Switch Port Statistics

A switch may drop packets because of congestion, interface errors, or hardware problems.

Inspect:

* Input errors.
* Output errors.
* CRC errors.
* Discards.
* Queue drops.
* Interface utilization.
* Duplex status.
* Link flapping.
* Port security violations.

Example Cisco IOS commands:

```text
show interfaces
```

```text
show interfaces gigabitEthernet 0/1
```

```text
show interfaces counters errors
```

```text
show interfaces status
```

Example MikroTik RouterOS commands:

```text
/interface print
```

```text
/interface ethernet print stats
```

```text
/interface monitor-traffic ether1
```

The exact commands and available counters depend on the switch model and operating system.

If errors increase on one port:

1. Inspect the connected cable.
2. Check the connected device.
3. Test another switch port.
4. Verify speed and duplex.
5. Inspect transceiver compatibility.
6. Monitor counters again.

If packet loss follows a particular switch port, investigate that port and its physical connection.

If several devices connected to the same switch experience loss, investigate shared switch resources and upstream connectivity.

# 🗁 Step 8: Check Wireless Signal Quality

Wireless networks are particularly sensitive to interference, distance, obstacles, and radio congestion.

Common causes include:

* Weak signal strength.
* Channel interference.
* Overlapping channels.
* Excessive distance from the access point.
* Physical obstacles.
* Hidden-node problems.
* High client density.
* Poor access point placement.
* Faulty wireless adapters.
* Incompatible drivers.

**Windows**

Inspect wireless interface information:

```powershell
netsh wlan show interfaces
```

**Linux**

Inspect wireless devices:

```bash
iw dev
```

Check link quality:

```bash
iw dev wlan0 link
```

Scan available networks:

```bash
sudo iw dev wlan0 scan
```

**macOS**

Use the Wireless Diagnostics application to inspect wireless conditions.

You can also inspect the current Wi-Fi connection through the operating system's network settings.

Check:

* Signal strength.
* Signal-to-noise ratio when available.
* Channel utilization.
* Frequency band.
* Channel width.
* Access point distance.
* Roaming behavior.

Test packet loss close to the access point.

If loss improves significantly near the access point, investigate signal coverage, interference, and access point placement.

Where possible, compare Wi-Fi performance with a wired Ethernet connection.

If wired connectivity is stable but wireless connectivity experiences loss, focus on the wireless network.

# 🗁 Step 9: Check Network Congestion

Network congestion occurs when traffic demand exceeds available forwarding capacity.

When queues become full, network devices may drop packets.

Common causes include:

* Heavy downloads.
* Large file transfers.
* Cloud backups.
* Video streaming.
* Excessive concurrent connections.
* Insufficient WAN bandwidth.
* Oversubscribed switch uplinks.
* High traffic from a single device.

Check interface utilization.

Linux:

```bash
ip -s link
```

Monitor traffic:

```bash
sudo iftop -i eth0
```

Alternatively:

```bash
sudo nload eth0
```

Inspect interface statistics:

```bash
sudo ethtool -S eth0
```

Windows:

```powershell
Get-NetAdapterStatistics
```

Use Resource Monitor or Performance Monitor to inspect network utilization.

On managed switches and routers, inspect:

* Port utilization.
* Uplink utilization.
* Queue drops.
* Broadcast traffic.
* Multicast traffic.
* Traffic spikes.
* Interface discards.

If packet loss occurs only when bandwidth usage approaches the available capacity, investigate congestion.

Possible solutions:

* Upgrade insufficient bandwidth.
* Identify excessive traffic sources.
* Apply Quality of Service policies.
* Configure traffic shaping.
* Improve uplink capacity.
* Optimize backup schedules.
* Reduce unnecessary broadcast traffic.
* Distribute workloads across suitable links.

# 🗁 Step 10: Inspect Router Interface and CPU Utilization

Routers process packets using hardware and software forwarding mechanisms.

An overloaded router may drop packets when it cannot process traffic at the required rate.

Check:

* CPU utilization.
* Memory utilization.
* Interface errors.
* Queue drops.
* Packet processing capacity.
* Connection tracking usage.
* Routing table stability.
* Firewall processing overhead.

**Linux router**

```bash
top
```

```bash
free -h
```

```bash
ip -s link
```

**MikroTik RouterOS**

```text
/system resource print
```

```text
/interface print stats
```

```text
/tool profile
```

```text
/queue simple print stats
```

**Cisco IOS**

```text
show processes cpu
```

```text
show processes memory
```

```text
show interfaces
```

If CPU utilization remains unusually high during packet loss, identify the process or traffic pattern consuming resources.

Possible corrective actions:

* Optimize firewall rules.
* Remove unnecessary processing.
* Review traffic queues.
* Upgrade router hardware.
* Reduce unnecessary logging.
* Investigate abnormal traffic.
* Review connection tracking limits.

Do not assume that high CPU utilization is the only cause. Correlate it with interface drops and packet loss measurements.

# 🗁 Step 11: Check ISP and Upstream Network Connectivity

If the local network and gateway show no loss but external destinations experience packet loss, investigate the upstream path.

Perform tests to multiple external destinations:

```bash
ping -c 100 1.1.1.1
```

```bash
ping -c 100 8.8.8.8
```

Use traceroute:

```bash
traceroute 1.1.1.1
```

On Windows:

```powershell
tracert 1.1.1.1
```

Use MTR where available:

```bash
mtr -rw 1.1.1.1
```

For a longer test:

```bash
mtr -rw -c 100 1.1.1.1
```

Compare results from different destinations.

If the local gateway is stable but multiple external destinations show packet loss, investigate:

* ISP uplink.
* WAN interface errors.
* Optical signal quality.
* Modem or ONT status.
* Upstream router congestion.
* Provider routing.
* ISP maintenance or outages.

Contact the ISP with useful evidence:

* Public IP address.
* Test date and time.
* Destination addresses.
* Packet loss percentage.
* Latency measurements.
* Traceroute or MTR results.
* WAN interface statistics.

A loss percentage on an intermediate traceroute hop alone is not sufficient evidence of ISP packet loss. Some routers deprioritize diagnostic responses while forwarding normal traffic correctly.

Look for loss that continues through subsequent hops and reaches the final destination.

# 🗁 Step 12: Inspect Routing Problems

Incorrect or unstable routing can cause packets to be lost.

Inspect routing tables.

**Windows**

```powershell
route print
```

**Linux**

```bash
ip route
```

Check the route to a destination:

```bash
ip route get 203.0.113.20
```

**macOS**

```bash
netstat -rn
```

Inspect a route:

```bash
route -n get 203.0.113.20
```

Verify:

* Default gateway.
* Destination network route.
* Subnet mask.
* Static routes.
* Dynamic routing status.
* Route metrics.
* Next-hop availability.
* Return path.
* Policy-based routing rules.

A packet may leave through one gateway while its return traffic follows another path.

Asymmetric routing can cause problems with stateful firewalls and network devices that expect both directions of a connection to follow compatible paths.

If routing changes frequently, inspect dynamic routing protocols, route advertisements, link stability, and failover configuration.

# 🗁 Step 13: Check Firewall and Security Policies

Firewalls may intentionally discard packets based on security rules.

Inspect:

* Firewall DROP rules.
* Access control lists.
* Rate-limiting rules.
* Connection tracking limits.
* Intrusion prevention policies.
* Traffic inspection rules.
* Denial-of-service protection.
* Network segmentation policies.

**Linux UFW**

```bash
sudo ufw status verbose
```

**Linux nftables**

```bash
sudo nft list ruleset
```

**Linux iptables**

```bash
sudo iptables -L -n -v
```

Check packet counters to identify rules that are dropping traffic.

**Windows Defender Firewall**

```powershell
Get-NetFirewallProfile
```

Inspect enabled rules:

```powershell
Get-NetFirewallRule -Enabled True
```

Check firewall logging configuration:

```powershell
Get-NetFirewallProfile |
    Select-Object Name, LogBlocked, LogFileName
```

Do not disable the firewall as a routine troubleshooting method.

Instead:

1. Identify the relevant policy.
2. Inspect matching packet counters.
3. Review firewall logs.
4. Confirm the intended traffic.
5. Adjust only the required rule.
6. Repeat the test.

# 🗁 Step 14: Check MTU and Fragmentation Problems

Maximum Transmission Unit (MTU) defines the maximum packet size that can be transmitted over a particular network link without fragmentation at that layer.

An MTU mismatch or path MTU discovery problem can cause packet delivery failures.

Common symptoms include:

* Small packets succeed while large packets fail.
* Some websites load partially.
* VPN connections become unstable.
* Large file transfers stall.
* HTTPS sessions become unresponsive.
* Applications work on LAN but fail across a tunnel.

Check interface MTU.

**Linux**

```bash
ip link show
```

**Windows**

```powershell
netsh interface ipv4 show subinterfaces
```

**macOS**

```bash
ifconfig
```

Check path MTU on Linux:

```bash
tracepath 203.0.113.20
```

Test IPv4 packet size with DF enabled:

```bash
ping -M do -s 1472 203.0.113.20
```

On Windows:

```powershell
ping 203.0.113.20 -f -l 1472
```

For IPv4, the payload size must account for the IP and ICMP headers. The correct test size depends on the path MTU.

Investigate:

* Ethernet MTU.
* VPN overhead.
* Tunnel MTU.
* Router configuration.
* ICMP filtering.
* Path MTU Discovery behavior.

Do not reduce MTU arbitrarily. Identify the actual path limitation and configure the affected interface or tunnel appropriately.

# 🗁 Step 15: Inspect Network Drivers and Operating System

Network drivers control communication between the operating system and network hardware.

Driver problems can cause:

* Packet drops.
* Interface resets.
* Unstable link negotiation.
* High CPU utilization.
* Unexpected disconnections.
* Wireless instability.

**Windows**

Inspect adapter details:

```powershell
Get-NetAdapter
```

Inspect driver information:

```powershell
Get-NetAdapter |
    Format-List Name, InterfaceDescription, DriverInformation, Status
```

Use Device Manager to inspect driver status and available updates.

**Linux**

Inspect the active driver:

```bash
sudo ethtool -i eth0
```

Check kernel messages:

```bash
sudo dmesg | grep -iE 'eth|network|firmware|link'
```

Inspect system logs:

```bash
sudo journalctl -k -n 200 --no-pager
```

**macOS**

Inspect interface information:

```bash
ifconfig
```

Review system logs and available software updates.

Possible corrective actions:

* Install a compatible driver.
* Update the operating system.
* Roll back a recently introduced driver problem.
* Update network adapter firmware where supported.
* Replace defective hardware.
* Review power management settings.

Record the original driver version before making changes.

# 🗁 Step 16: Check Network Adapter Power Management

Some operating systems reduce power consumption by changing network adapter behavior.

This may cause intermittent disconnections or unstable connectivity.

**Windows**

Open:

```text
Device Manager
  → Network adapters
  → Select Network Adapter
  → Properties
  → Power Management
```

Review the option:

```text
Allow the computer to turn off this device to save power
```

Test whether disabling this setting improves stability.

Also inspect advanced adapter properties for supported options such as:

* Energy Efficient Ethernet.
* Green Ethernet.
* Power Saving Mode.
* Wake on LAN.

Change only relevant settings and test the result.

**Linux**

Inspect interface state:

```bash
ip link show
```

For supported Ethernet devices, inspect power-related settings:

```bash
sudo ethtool eth0
```

Some drivers provide additional power management controls through driver-specific settings.

Avoid changing unsupported adapter options.

# 🗁 Step 17: Check Buffer and Queue Drops

Network devices use queues and buffers to handle packets when traffic arrives faster than it can be processed.

If queues become full, packets may be discarded.

Common causes include:

* Traffic bursts.
* Oversubscribed links.
* Small queue limits.
* High-speed ingress to a slower egress link.
* Excessive multicast or broadcast traffic.
* Poor queue management.

Inspect Linux interface counters:

```bash
ip -s link
```

Inspect detailed driver statistics:

```bash
sudo ethtool -S eth0
```

Look for counters such as:

```text
rx_dropped
tx_dropped
rx_missed_errors
rx_no_buffer
tx_queue_dropped
```

Exact counter names vary by driver.

On managed switches, inspect:

* Egress queue drops.
* Ingress discards.
* Buffer utilization.
* QoS queue statistics.
* Interface congestion.

Possible solutions:

* Increase available link capacity.
* Apply appropriate QoS policies.
* Improve traffic shaping.
* Reduce traffic bursts.
* Upgrade overloaded interfaces.
* Review queue configuration.
* Investigate excessive multicast or broadcast traffic.

Do not increase buffer sizes without considering latency and queue management. Excessive buffering can create bufferbloat.

# 🗁 Step 18: Investigate TCP Retransmissions

TCP retransmissions occur when a sender does not receive the expected acknowledgment for transmitted data.

Packet loss is one possible cause, but retransmissions may also occur because of network delay, reordering, or acknowledgment loss.

Inspect TCP statistics on Linux:

```bash
nstat -az
```

View TCP connection information:

```bash
ss -ti
```

Useful Wireshark display filters:

```text
tcp.analysis.retransmission
```

```text
tcp.analysis.fast_retransmission
```

```text
tcp.analysis.duplicate_ack
```

```text
tcp.analysis.out_of_order
```

```text
tcp.analysis.lost_segment
```

Interpretation:

| Observation | Possible Meaning |
|---|---|
| Repeated retransmissions | Possible packet loss or excessive delay |
| Duplicate ACKs | Receiver may be missing segments |
| Out-of-order packets | Routing differences, reordering, or capture limitations |
| Fast retransmissions | TCP detects missing data before a timeout-based retransmission |
| Repeated retransmission timeouts | Communication is severely delayed or packets are not acknowledged |

TCP retransmissions provide useful evidence of transport-layer problems, but they do not identify the exact faulty device.

Combine packet captures with interface statistics and network path measurements.

# 🗁 Step 19: Use MTR for End-to-End Analysis

MTR combines traceroute and repeated probes to help identify network path problems.

Install MTR on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install mtr
```

Run a report:

```bash
mtr -rw 8.8.8.8
```

Specify a test count:

```bash
mtr -rw -c 100 8.8.8.8
```

Example output:

```text
HOST: workstation

Host                 Loss%   Snt   Last   Avg   Best   Wrst
192.168.10.1          0.0%   100    1.2   1.4    0.9    4.5
10.10.0.1             0.0%   100    8.2   8.5    7.9   12.1
203.0.113.1           2.0%   100   15.0  15.3   14.2   19.8
8.8.8.8               2.0%   100   25.0  25.4   24.1   31.0
```

Interpretation:

* `Loss%` shows the percentage of probes without responses from a hop.
* `Snt` indicates the number of probes sent.
* `Last` shows the most recent response time.
* `Avg` shows average response time.
* `Best` shows the minimum response time.
* `Wrst` shows the maximum response time.

If an intermediate hop reports loss but subsequent hops do not, that intermediate router may simply be limiting diagnostic responses.

If loss continues to the final destination, investigate the network path more closely.

Use TCP or UDP probe modes when ICMP results do not represent the application traffic being investigated.

# 🗁 Step 20: Perform a Controlled Throughput Test

A network may show packet loss only under heavy traffic.

A controlled throughput test helps identify congestion and capacity limitations.

Install iPerf3 on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install iperf3
```

Start the server on one machine:

```bash
iperf3 -s
```

Run a client test from another machine:

```bash
iperf3 -c 192.168.10.20
```

Run a reverse-direction test:

```bash
iperf3 -c 192.168.10.20 -R
```

Run a UDP test with a specified target bitrate:

```bash
iperf3 -c 192.168.10.20 -u -b 50M -t 30
```

Run a bidirectional test where supported:

```bash
iperf3 -c 192.168.10.20 --bidir
```

Observe:

* Throughput.
* UDP packet loss.
* Jitter.
* Retransmissions.
* Interface utilization.
* CPU utilization.

Use a target bitrate appropriate for the link capacity. A test rate that exceeds the available bandwidth can intentionally create congestion and packet loss.

Run tests between controlled endpoints on the same network first, then compare with tests across WAN or VPN links.

# 🗁 Step 21: Capture and Analyze Packets

Packet capture helps identify whether packets are transmitted, received, retransmitted, or discarded.

On Linux:

```bash
sudo tcpdump -i any -nn host 192.168.10.20
```

Capture traffic on a specific interface:

```bash
sudo tcpdump -i eth0 -nn
```

Capture TCP traffic:

```bash
sudo tcpdump -i eth0 -nn tcp
```

Capture traffic for a specific host and port:

```bash
sudo tcpdump -i eth0 -nn host 192.168.10.20 and port 443
```

Save packets to a file:

```bash
sudo tcpdump -i eth0 -w packet-loss.pcap
```

Useful Wireshark filters:

```text
ip.addr == 192.168.10.20
```

```text
tcp.analysis.retransmission
```

```text
tcp.analysis.lost_segment
```

```text
tcp.analysis.duplicate_ack
```

```text
icmp
```

```text
udp
```

Compare captures from both ends of the communication path.

For example:

```mermaid
sequenceDiagram
    participant C as Client Capture
    participant N as Network
    participant S as Server Capture
    C->>N: Packet 1
    N->>S: Packet 1
    C->>N: Packet 2
    Note over N: Packet 2 lost
    C->>N: Packet 3
    N->>S: Packet 3
    C->>N: Retransmission of Packet 2
    N->>S: Retransmission of Packet 2
```

If a packet appears in the client capture but not in the server capture, investigate the path between the two capture points.

If a packet reaches the server but is not processed or acknowledged, investigate the server interface, operating system, and application.

A packet capture on one endpoint cannot always identify the exact network device responsible for the loss. Capture at additional points when necessary.

# 🗁 Step 22: Follow a Structured Troubleshooting Workflow

Use this workflow to isolate packet loss systematically.

```mermaid
flowchart TD
    A["Start Troubleshooting"] --> B["Measure Packet Loss"]
    B --> C["Test Default Gateway"]
    C --> D{"Loss to Gateway?"}
    D -->|Yes| E["Inspect Local Cable, Wi-Fi, Adapter, and Switch"]
    D -->|No| F["Test Internal and External Destinations"]
    E --> G["Check Interface Errors"]
    G --> H["Correct Local Network Problem"]
    H --> B
    F --> I{"External Loss Observed?"}
    I -->|No| J["Investigate Destination-Specific Path"]
    I -->|Yes| K["Run Traceroute or MTR"]
    K --> L["Inspect Router, WAN, and ISP"]
    J --> M["Capture Packets"]
    L --> M
    M --> N["Identify Where Packets Disappear"]
    N --> O["Apply Targeted Correction"]
    O --> P["Repeat Tests"]
    P --> Q["Verify Stable Connectivity"]
    Q --> R["Document Root Cause"]
```

# 🗁 Common Packet Loss Problems and Solutions

| Problem | Possible Cause | Solution |
|---|---|---|
| Packet loss on all devices | Shared switch, gateway, or uplink problem | Inspect shared infrastructure |
| Packet loss on one computer | Adapter, cable, driver, or local configuration | Test another cable, port, and adapter |
| Packet loss only on Wi-Fi | Interference or weak signal | Improve coverage and channel planning |
| Packet loss during large downloads | Network congestion | Investigate bandwidth and QoS |
| Packet loss during peak hours | ISP or local network congestion | Compare utilization and contact provider |
| Packet loss to gateway | Local network issue | Inspect Ethernet, switch, wireless, and gateway |
| Gateway stable but internet loss | Upstream path problem | Investigate WAN and ISP connectivity |
| CRC errors increasing | Physical cable or link problem | Replace cable or inspect transceiver |
| High switch port discards | Queue congestion or oversubscription | Review traffic and interface capacity |
| TCP retransmissions increasing | Loss, delay, or reordering | Capture packets and inspect network path |
| Large packets fail | MTU or path MTU issue | Verify MTU and ICMP behavior |
| Loss after VPN connection | Tunnel congestion or route problem | Inspect VPN path, MTU, and routing |
| Loss under throughput testing | Link or device capacity exceeded | Adjust test rate and investigate bottlenecks |
| Loss reported on one traceroute hop only | ICMP rate limiting | Verify whether loss continues to destination |

# 🗁 Prevention and Best Practices

**Physical infrastructure**

* Use appropriate Ethernet cable categories.
* Inspect connectors and patch panels.
* Avoid damaged or excessively long cables.
* Use compatible transceivers.
* Monitor link status and interface errors.
* Replace defective network hardware.

**Network design**

* Avoid oversubscribed uplinks.
* Maintain sufficient WAN bandwidth.
* Design redundant paths where required.
* Use appropriate VLAN segmentation.
* Monitor routing stability.
* Configure QoS for latency-sensitive applications.

**Wireless infrastructure**

* Plan access point placement.
* Use appropriate Wi-Fi channels.
* Minimize interference.
* Maintain sufficient wireless coverage.
* Monitor client density.
* Use suitable frequency bands and channel widths.

**Device management**

* Monitor router and switch CPU utilization.
* Track memory and buffer usage.
* Update network drivers.
* Monitor interface counters.
* Maintain stable firmware versions.
* Replace unreliable hardware.

**Monitoring**

* Monitor packet loss to critical destinations.
* Track latency and jitter.
* Record interface errors and discards.
* Monitor WAN utilization.
* Use SNMP or network telemetry.
* Configure alerts for persistent packet loss.
* Maintain historical performance records.

# 🗁 Troubleshooting Checklist

* [ ] Confirm the affected client and destination.
* [ ] Measure packet loss over an adequate test period.
* [ ] Record latency and packet loss percentage.
* [ ] Test the default gateway.
* [ ] Test an internal server.
* [ ] Test multiple external destinations.
* [ ] Compare results across different clients.
* [ ] Inspect Ethernet cables and connectors.
* [ ] Check network adapter status.
* [ ] Inspect interface errors and dropped packet counters.
* [ ] Verify speed and duplex settings.
* [ ] Inspect switch port statistics.
* [ ] Check wireless signal quality and interference.
* [ ] Monitor network bandwidth utilization.
* [ ] Inspect router CPU and memory utilization.
* [ ] Check ISP and WAN connectivity.
* [ ] Verify routing and return paths.
* [ ] Inspect firewall policies and drop counters.
* [ ] Check MTU and path MTU behavior.
* [ ] Inspect network drivers and power management.
* [ ] Check buffer and queue drops.
* [ ] Investigate TCP retransmissions.
* [ ] Run MTR or traceroute.
* [ ] Perform controlled throughput testing.
* [ ] Capture packets when the loss location is unclear.
* [ ] Apply a targeted correction.
* [ ] Repeat the tests under comparable conditions.
* [ ] Verify stable application connectivity.
* [ ] Document the root cause and corrective action.

# 🗁 Summary

Packet loss occurs when transmitted packets fail to reach their intended destination. It can result from physical faults, wireless interference, congestion, routing problems, overloaded network devices, firewall policies, MTU issues, or hardware and driver defects.

Begin by measuring packet loss and testing the default gateway. Compare internal and external destinations to determine whether the problem is local or upstream.

Inspect physical connections, interface counters, switch statistics, wireless signal quality, router utilization, and ISP connectivity. Use MTR, iPerf3, and packet capture to gather additional evidence.

A successful troubleshooting process identifies the point where packets are lost, corrects the underlying cause, and verifies connectivity under normal operating conditions.
