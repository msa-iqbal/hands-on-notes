# Network Interfaces

A network interface is a connection point through which an operating system communicates with other devices over a network.

Network interfaces can represent physical hardware, such as Ethernet and Wi-Fi adapters, or virtual networking components created by software.

They provide the connection between the operating system's network stack and the underlying network.

# 🗁 What Is a Network Interface?

A network interface allows a computer to send and receive network traffic.

Each interface can have its own configuration, including:

* Interface name.
* MAC address.
* IPv4 address.
* IPv6 address.
* Network prefix.
* MTU (Maximum Transmission Unit).
* Operational state.
* Transmission and reception statistics.

Examples of network interfaces include:

| Interface | Description |
|---|---|
| Ethernet | Wired network connection. |
| Wi-Fi | Wireless network connection. |
| Loopback | Internal communication within the same system. |
| Bridge | Connects multiple network interfaces at Layer 2. |
| VLAN | Represents a logical network segment. |
| Tunnel | Carries traffic through another network. |
| Virtual Ethernet | Connects virtual network environments. |

# 🗁 Physical and Virtual Interfaces

Network interfaces can be classified into two major categories.

**Physical Network Interfaces**

Physical interfaces are associated with actual network hardware.

Examples:

* Ethernet network adapters.
* Wireless network adapters.
* Fiber-optic network adapters.
* USB Ethernet adapters.

**Virtual Network Interfaces**

Virtual interfaces are created and managed by the operating system or networking software.

Examples:

* Loopback interfaces.
* Software bridges.
* VLAN interfaces.
* Tunnel interfaces.
* Virtual machine network adapters.
* Container network interfaces.

# 🗁 Network Interface Architecture

A simplified network interface architecture:

```mermaid
flowchart TB
    A["Applications"]
    B["Socket API"]
    C["Operating System Network Stack"]
    D["Network Interface Driver"]
    E["Network Interface"]
    F["Physical or Virtual Network"]

    A --> B --> C --> D --> E --> F
```

The network stack communicates with the interface through its driver and kernel networking mechanisms.

For virtual interfaces, communication may continue through another software networking component rather than physical hardware.

# 🗁 Network Interface Naming

Operating systems use names to identify network interfaces.

Common Linux interface names include:

| Interface Name | Description |
|---|---|
| `lo` | Loopback interface. |
| `eth0` | Traditional Ethernet interface name. |
| `enp0s3` | Ethernet interface using predictable naming. |
| `ens33` | Ethernet interface using predictable naming. |
| `wlan0` | Traditional wireless interface name. |
| `wlp2s0` | Wireless interface using predictable naming. |
| `docker0` | Common Docker bridge interface. |
| `br0` | Common bridge interface name. |
| `tun0` | Common TUN tunnel interface name. |
| `tap0` | Common TAP tunnel interface name. |

Linux interface names depend on the distribution, hardware, configuration, and naming policy.

# 🗁 Inspect Network Interfaces in Linux

The `ip` command is the standard tool for inspecting and managing Linux network interfaces.

Display all interfaces:

```bash
ip link
```

Display interface information with IP addresses:

```bash
ip address
```

Display a specific interface:

```bash
ip link show eth0
```

Display detailed interface information:

```bash
ip -details link show
```

Display statistics:

```bash
ip -s link
```

The `ip` command is part of the `iproute2` package.

# 🗁 Understanding Interface States

Network interfaces have operational states that describe their current condition.

Common states include:

| State | Description |
|---|---|
| `UP` | Interface is administratively enabled. |
| `DOWN` | Interface is administratively disabled. |
| `UNKNOWN` | Operational state cannot be determined reliably. |
| `LOWER_UP` | Lower-layer connectivity is reported as available. |
| `NO-CARRIER` | Interface does not detect a carrier signal. |

Administrative state and operational state are different.

An interface can be administratively enabled but still lack a working physical connection.

# 🗁 Enable a Network Interface

Enable an interface:

```bash
sudo ip link set eth0 up
```

Check its state:

```bash
ip link show eth0
```

This enables the interface at the operating-system level. It does not automatically guarantee that the interface has an IP address or Internet connectivity.

# 🗁 Disable a Network Interface

Disable an interface:

```bash
sudo ip link set eth0 down
```

Verify its state:

```bash
ip link show eth0
```

Disabling an interface interrupts network communication through that interface.

# 🗁 MAC Addresses

A MAC address is a link-layer address used to identify a network interface within a local network technology.

An Ethernet MAC address is commonly represented as six hexadecimal octets.

Example:

```text
00:1A:2B:3C:4D:5E
```

Inspect MAC addresses:

```bash
ip link
```

Display the address of a specific interface:

```bash
cat /sys/class/net/eth0/address
```

MAC addresses are commonly used by Ethernet switching and local network communication.

# 🗁 Change a MAC Address

A Linux interface may support changing its configured MAC address.

First, disable the interface:

```bash
sudo ip link set eth0 down
```

Set a new address:

```bash
sudo ip link set eth0 address 02:11:22:33:44:55
```

Enable the interface:

```bash
sudo ip link set eth0 up
```

Verify the configured address:

```bash
ip link show eth0
```

This change may be temporary and can be overwritten by network management services or a system restart.

# 🗁 MTU (Maximum Transmission Unit)

MTU defines the maximum size of a network-layer packet that can be carried in a link-layer payload without fragmentation at that link.

For standard Ethernet, the commonly used IPv4/IPv6 MTU is 1500 bytes.

Inspect the MTU:

```bash
ip link show eth0
```

Change the MTU:

```bash
sudo ip link set eth0 mtu 1400
```

Verify the configuration:

```bash
ip link show eth0
```

MTU configuration is important when working with:

* VPN connections.
* Tunnels.
* Virtual networks.
* Container networking.
* Network paths with smaller packet-size limits.

Incorrect MTU settings can cause connectivity and performance problems.

# 🗁 IPv4 Configuration on an Interface

Assign an IPv4 address:

```bash
sudo ip address add 192.168.1.100/24 dev eth0
```

Display the configured address:

```bash
ip address show eth0
```

Remove an IPv4 address:

```bash
sudo ip address del 192.168.1.100/24 dev eth0
```

These commands modify runtime configuration. Persistent configuration is normally managed through a network management service or distribution-specific configuration system.

# 🗁 IPv6 Configuration on an Interface

Assign an IPv6 address:

```bash
sudo ip -6 address add 2001:db8:1::100/64 dev eth0
```

Display IPv6 addresses:

```bash
ip -6 address show eth0
```

Remove an IPv6 address:

```bash
sudo ip -6 address del 2001:db8:1::100/64 dev eth0
```

IPv6 interfaces can also receive addresses through automatic configuration mechanisms such as SLAAC or DHCPv6.

# 🗁 Loopback Interface

The loopback interface allows a system to communicate with itself through the networking stack.

The conventional IPv4 loopback address is:

```text
127.0.0.1
```

The IPv6 loopback address is:

```text
::1
```

The interface is commonly named `lo` on Linux.

Inspect it:

```bash
ip link show lo
```

Display its addresses:

```bash
ip address show lo
```

Test local connectivity:

```bash
ping -c 4 127.0.0.1
```

Loopback is useful for:

* Local application testing.
* Database connections.
* Development servers.
* Internal service communication.
* Network stack diagnostics.

# 🗁 Ethernet Interfaces

An Ethernet interface provides wired network connectivity through an Ethernet adapter.

It commonly connects to:

* Network switches.
* Routers.
* Modems.
* Other Ethernet devices.

Inspect Ethernet interface information:

```bash
ip link show
```

Check Ethernet link information with `ethtool`:

```bash
sudo ethtool eth0
```

Install `ethtool` on Debian or Ubuntu:

```bash
sudo apt install ethtool
```

Display supported link modes:

```bash
sudo ethtool eth0
```

Useful information includes:

* Link detected status.
* Supported speeds.
* Advertised speeds.
* Duplex mode.
* Auto-negotiation status.

# 🗁 Wireless Interfaces

Wireless interfaces provide connectivity through Wi-Fi networks.

Linux wireless interface names commonly include:

* `wlan0`
* `wlp2s0`

Display wireless devices:

```bash
iw dev
```

Display wireless interface information:

```bash
iw dev wlan0 info
```

Show wireless link information:

```bash
iw dev wlan0 link
```

Display wireless statistics:

```bash
iw dev wlan0 station dump
```

The `iw` utility provides access to Linux wireless configuration and monitoring functionality.

# 🗁 Network Interface Statistics

Network interface statistics help administrators understand traffic and identify communication problems.

Display interface statistics:

```bash
ip -s link
```

Typical statistics include:

| Metric | Description |
|---|---|
| RX bytes | Total received data. |
| RX packets | Number of received packets. |
| RX errors | Number of received packets with errors. |
| RX dropped | Number of received packets dropped. |
| TX bytes | Total transmitted data. |
| TX packets | Number of transmitted packets. |
| TX errors | Number of transmitted packets with errors. |
| TX dropped | Number of transmitted packets dropped. |

A large number of errors or dropped packets may indicate hardware, driver, configuration, congestion, or network problems.

# 🗁 Monitor Interface Statistics Continuously

The `watch` command can refresh interface statistics periodically.

```bash
watch -n 2 ip -s link
```

This refreshes the output every two seconds.

For detailed monitoring, additional tools such as `sar`, `ethtool`, and system monitoring platforms can be used.

# 🗁 Network Interface Counters

Linux exposes network interface statistics through the `/sys/class/net` filesystem.

Display available interfaces:

```bash
ls /sys/class/net/
```

Inspect received bytes:

```bash
cat /sys/class/net/eth0/statistics/rx_bytes
```

Inspect transmitted bytes:

```bash
cat /sys/class/net/eth0/statistics/tx_bytes
```

Inspect received packets:

```bash
cat /sys/class/net/eth0/statistics/rx_packets
```

Inspect transmitted packets:

```bash
cat /sys/class/net/eth0/statistics/tx_packets
```

These counters are useful for scripts and monitoring systems.

# 🗁 Network Interface Management Tools

Linux provides several tools for configuring and managing interfaces.

| Tool | Purpose |
|---|---|
| `ip` | Configure interfaces, addresses, and routes. |
| `ifconfig` | Legacy interface configuration and inspection. |
| `ethtool` | Inspect and configure Ethernet device properties. |
| `iw` | Configure and inspect wireless devices. |
| `nmcli` | Manage NetworkManager connections. |
| `nmtui` | Text-based NetworkManager interface. |
| `networkctl` | Inspect systemd-networkd-managed links. |
| `udevadm` | Inspect device information and events. |

The `ip` command is preferred over the older `ifconfig` utility for modern Linux networking administration.

# 🗁 NetworkManager Interface Management

NetworkManager manages network devices and connection profiles on many Linux distributions.

Display devices:

```bash
nmcli device status
```

Display connection profiles:

```bash
nmcli connection show
```

Bring an interface up through NetworkManager:

```bash
nmcli device connect eth0
```

Disconnect an interface:

```bash
nmcli device disconnect eth0
```

Display detailed device information:

```bash
nmcli device show eth0
```

NetworkManager manages connection profiles and can restore their configuration automatically.

# 🗁 systemd-networkd Interface Management

`systemd-networkd` is a system service that manages network configuration.

Display network links:

```bash
networkctl list
```

Inspect a specific interface:

```bash
networkctl status eth0
```

Check the service:

```bash
systemctl status systemd-networkd
```

NetworkManager and systemd-networkd are alternative network management approaches. A system's configuration determines which service manages its interfaces.

# 🗁 Virtual Network Interfaces

Virtual interfaces allow software components to communicate through logical network connections.

Common examples include:

| Interface Type | Purpose |
|---|---|
| Bridge | Connects multiple interfaces at Layer 2. |
| VLAN | Separates traffic into logical Layer 2 networks. |
| Veth | Connects network namespaces or virtual environments. |
| TUN | Provides a virtual Layer 3 network device. |
| TAP | Provides a virtual Layer 2 network device. |
| Dummy | Provides a virtual interface without physical hardware. |
| Bond | Combines multiple physical interfaces. |

Virtual interfaces are widely used in virtualization, containers, VPNs, and software-defined networking.

# 🗁 Create a Dummy Interface

A dummy interface is a virtual network interface that does not transmit packets through physical hardware.

Create one:

```bash
sudo ip link add dummy0 type dummy
```

Enable it:

```bash
sudo ip link set dummy0 up
```

Assign an IP address:

```bash
sudo ip address add 192.0.2.10/24 dev dummy0
```

Inspect it:

```bash
ip address show dummy0
```

Delete it:

```bash
sudo ip link delete dummy0
```

Dummy interfaces are useful for testing and specialized networking configurations.

# 🗁 Network Interface Troubleshooting

Interface-related problems can affect the entire network connection.

Common symptoms include:

| Symptom | Possible Cause |
|---|---|
| Interface missing | Driver or hardware problem. |
| Interface is down | Administrative configuration. |
| No carrier | Cable, switch port, or physical link problem. |
| No IP address | DHCP or address configuration problem. |
| High RX errors | Hardware, driver, or link problem. |
| High TX errors | Transmission or hardware problem. |
| Frequent disconnections | Driver, power, or physical connection issue. |
| Low link speed | Negotiation, cable, or hardware limitation. |

A practical troubleshooting sequence:

1. Identify available interfaces.
2. Check the interface administrative state.
3. Check operational state and carrier status.
4. Inspect MAC and IP addresses.
5. Review interface statistics.
6. Inspect driver and hardware information.
7. Verify cable or wireless connectivity.
8. Check the network management service.
9. Test communication with the local gateway.

# 🗁 Practical Exercises

**Exercise: Identify Network Interfaces**

1. Run `ip link`.
2. Identify all available interfaces.
3. Classify physical and virtual interfaces.
4. Record interface names.
5. Record MAC addresses.
6. Inspect MTU values.
7. Identify operational states.

**Exercise: Configure an Interface**

1. Select a test network interface.
2. Inspect its current configuration.
3. Bring the interface down.
4. Assign an IPv4 address.
5. Configure an appropriate prefix.
6. Bring the interface up.
7. Verify the address.
8. Remove the temporary address.

**Exercise: Inspect Interface Statistics**

1. Run `ip -s link`.
2. Record received bytes and packets.
3. Record transmitted bytes and packets.
4. Generate network traffic.
5. Run the command again.
6. Compare the counters.
7. Investigate any increasing error counters.

**Exercise: Create a Virtual Interface**

1. Create a dummy interface.
2. Assign an IPv4 address.
3. Enable the interface.
4. Inspect its configuration.
5. Test its local address.
6. Delete the interface.

# 🗁 Key Takeaways

* A network interface connects an operating system to a network.
* Interfaces can be physical or virtual.
* Linux uses interface names such as `eth0`, `enp0s3`, `wlan0`, and `lo`.
* The `ip` command is the primary modern Linux interface management tool.
* MAC addresses identify interfaces at the link layer.
* MTU controls the maximum network-layer packet size carried by a link.
* Interfaces can be configured with IPv4 and IPv6 addresses.
* Interface statistics help identify traffic and transmission problems.
* NetworkManager and systemd-networkd provide network configuration management.
* Virtual interfaces support bridges, VLANs, containers, tunnels, and virtualization.
* Interface troubleshooting should begin with device state, addressing, and link information.
