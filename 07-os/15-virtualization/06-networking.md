# Virtual Machine Networking

Virtual machine networking enables virtual machines to communicate with each other, the host operating system, physical networks, and external systems.

A hypervisor provides virtual networking components that connect virtual network interfaces to virtual or physical network infrastructure.

Virtual networking is essential for server virtualization, development environments, cloud infrastructure, network laboratories, and distributed applications.

# 🗁 Virtual Networking Architecture

A virtual machine typically connects to a virtual network through a virtual network interface card (vNIC).

The hypervisor or host networking stack manages how traffic moves between virtual machines and external networks.

```mermaid
flowchart TD
    A[Physical Network Interface] --> B[Physical Network]
    C[Host Operating System] --> D[Virtual Network Switch]

    D --> E[Virtual Machine 1]
    D --> F[Virtual Machine 2]
    D --> G[Virtual Machine 3]

    E --> H[Virtual NIC]
    F --> I[Virtual NIC]
    G --> J[Virtual NIC]

    D --> K[External Network Connection]
    K --> A
```

# 🗁 Virtual Network Components

### 🖆 Virtual Network Interface Card

A virtual network interface card is a software-defined network adapter presented to a virtual machine.

The guest operating system detects it like a physical network adapter.

Common properties include:

* MAC address.
* IP address.
* Network interface state.
* Link speed.
* MTU.
* Virtual network connection.

### 🖆 Virtual Switch

A virtual switch connects virtual network interfaces and forwards network traffic between them.

It can also connect virtual machines to physical network interfaces.

Common virtual switch functions include:

* Layer 2 frame forwarding.
* MAC address learning.
* VLAN segmentation.
* Port isolation.
* Network filtering.
* Traffic monitoring.

### 🖆 Virtual Router

A virtual router provides Layer 3 routing between virtual networks.

It can perform functions such as:

* IP forwarding.
* Inter-subnet routing.
* Network Address Translation.
* DHCP relay.
* Firewall filtering.

### 🖆 Virtual Firewall

A virtual firewall controls traffic between virtual machines and network segments.

It can filter traffic based on:

* Source IP address.
* Destination IP address.
* Protocol.
* Source port.
* Destination port.
* Connection state.

### 🖆 Virtual Network Bridge

A network bridge connects multiple network interfaces at Layer 2.

It forwards Ethernet frames based on MAC addresses.

On Linux, bridges are commonly used to connect virtual machine interfaces to physical network interfaces.

# 🗁 Virtual Networking Modes

Hypervisors provide different networking modes depending on the required connectivity and isolation.

### 🖆 NAT Networking

Network Address Translation allows a virtual machine to access external networks through the host or hypervisor networking infrastructure.

```mermaid
flowchart TD
    A[Internet] --> B[Host Network]
    B --> C[NAT Service]
    C --> D[Virtual Network]
    D --> E[VM 1]
    D --> F[VM 2]
```

Characteristics:

* VMs commonly receive private IP addresses.
* Outbound connectivity is generally available.
* Multiple VMs can share the host's external connection.
* Incoming connections may require port forwarding.
* VMs are not necessarily directly accessible from the physical LAN.

Example:

A VM receives `10.0.2.15` and accesses the internet through a NAT service.

### 🖆 Bridged Networking

Bridged networking connects a VM to the same Layer 2 network as the host's physical network.

```mermaid
flowchart TD
    A[Physical Router] --> B[Physical Network]
    B --> C[Host Physical NIC]
    C --> D[Virtual Bridge]

    D --> E[Host]
    D --> F[VM 1]
    D --> G[VM 2]
```

Characteristics:

* The VM behaves like a separate network device.
* It can receive an IP address from the physical network's DHCP server.
* Other network devices can communicate with it when permitted.
* Suitable for testing network services and server applications.

Example:

* Host IP: `192.168.1.10`
* VM 1 IP: `192.168.1.20`
* VM 2 IP: `192.168.1.30`

All systems are connected to the same LAN.

### 🖆 Host-Only Networking

Host-only networking creates a private network between the host and connected virtual machines.

```mermaid
flowchart TD
    A[Host Operating System] --> B[Host-Only Virtual Network]
    B --> C[VM 1]
    B --> D[VM 2]
    B --> E[VM 3]
```

Characteristics:

* Host and VMs can communicate.
* VMs on the same virtual network can communicate.
* External connectivity is not provided by default.
* Useful for isolated development and testing.

### 🖆 Internal Networking

Internal networking connects virtual machines through an isolated virtual network.

The host is not automatically connected to this network.

```mermaid
flowchart TD
    A[Internal Virtual Network] --> B[VM 1]
    A --> C[VM 2]
    A --> D[VM 3]
```

Characteristics:

* VM-to-VM communication is possible.
* Host connectivity is not provided by default.
* External connectivity is not provided by default.
* Useful for isolated network laboratories.

### 🖆 Networking Mode Comparison

| Mode | Host Connectivity | VM-to-VM | External Network |
|---|---|---|---|
| NAT | Through NAT services | Depends on configuration | Outbound access |
| Bridged | Yes | Yes | Direct LAN connectivity |
| Host-only | Yes | Yes | Not by default |
| Internal | Not by default | Yes | Not by default |

# 🗁 Virtual Switches

A virtual switch operates similarly to a physical Ethernet switch.

It forwards traffic between connected virtual network interfaces and, when configured, physical network interfaces.

### 🖆 Standard Virtual Switch

A standard virtual switch is generally configured on an individual virtualization host.

It connects virtual machines and physical network adapters.

### 🖆 Distributed Virtual Switch

A distributed virtual switch provides centralized virtual networking configuration across multiple virtualization hosts.

It is commonly used in enterprise virtualization environments.

### 🖆 Linux Bridge

Linux Bridge is a software-based Layer 2 bridge.

It can connect virtual machine interfaces, containers, and physical network interfaces.

Inspect Linux bridges:

```bash
ip link show type bridge
```

Display bridge details:

```bash
bridge link
```

List bridge forwarding information:

```bash
bridge fdb show
```

# 🗁 VLANs in Virtual Networking

A Virtual Local Area Network (VLAN) divides a physical or virtual Layer 2 network into separate logical broadcast domains.

Virtual switches can support VLAN tagging and VLAN-aware forwarding.

### 🖆 VLAN Architecture

```mermaid
flowchart TD
    A[Physical Switch] --> B[Virtual Switch]

    B --> C[VLAN 10]
    B --> D[VLAN 20]

    C --> E[VM 1]
    C --> F[VM 2]

    D --> G[VM 3]
    D --> H[VM 4]
```

Example:

| Virtual Machine | VLAN | Network |
|---|---:|---|
| Web Server | 10 | 192.168.10.0/24 |
| Application Server | 10 | 192.168.10.0/24 |
| Database Server | 20 | 192.168.20.0/24 |
| Monitoring Server | 20 | 192.168.20.0/24 |

VLANs provide network segmentation, but communication between VLANs requires routing and appropriate security policies.

# 🗁 Virtual Network Addressing

Virtual machines require network addressing to communicate.

The same IP networking principles used by physical computers apply to virtual machines.

### 🖆 Static IP Addressing

A static IP address is manually configured inside the guest operating system or assigned through network management.

Example:

```text
IP Address:      192.168.10.20
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1
DNS Server:      1.1.1.1
```

### 🖆 DHCP Addressing

Dynamic Host Configuration Protocol automatically assigns network configuration to virtual machines.

DHCP can provide:

* IP address.
* Subnet mask.
* Default gateway.
* DNS servers.
* Lease duration.

A DHCP server may be provided by the physical network, hypervisor, or a dedicated virtual machine.

### 🖆 MAC Address Assignment

Every virtual network interface normally has a MAC address.

The hypervisor may generate a MAC address automatically or allow administrators to configure one.

MAC address uniqueness is important to prevent network conflicts.

# 🗁 Virtual Network Port Forwarding

Port forwarding maps traffic received on a host port to a service running inside a virtual machine.

Example:

```text
Host Address:       192.168.1.10
Host Port:          8080
Guest Address:      10.0.2.15
Guest Port:         80
```

The mapping allows clients to reach the guest web server through the host's port `8080`.

### 🖆 Example with VirtualBox

Configure NAT port forwarding:

```bash
VBoxManage modifyvm "Ubuntu-Server" \
  --nat-pf1 "web,tcp,,8080,,80"
```

The exact interface and command options depend on the VirtualBox version and VM configuration.

# 🗁 Virtual Network Performance

Virtual networking performance depends on several factors.

### 🖆 Virtual Network Adapter Type

Different virtual NIC models provide different performance and compatibility characteristics.

Examples include:

* Intel E1000.
* VirtIO network adapter.
* VMware VMXNET3.
* Hyper-V synthetic network adapter.

Paravirtualized network adapters can reduce overhead by allowing optimized communication between the guest and hypervisor.

### 🖆 MTU

Maximum Transmission Unit defines the maximum packet size supported by a network interface without fragmentation at that network layer.

A common Ethernet MTU is 1500 bytes.

Jumbo frames may use larger MTUs when all relevant network components support the configuration.

### 🖆 Network Throughput

Network throughput is the amount of data transferred over a period of time.

It can be affected by:

* Physical NIC speed.
* Virtual switch configuration.
* CPU availability.
* Packet processing overhead.
* Network congestion.
* Storage and application performance.

### 🖆 Network Latency

Latency measures the time required for data to travel between endpoints.

Additional virtualization processing can affect latency, depending on the workload and architecture.

# 🗁 Virtual Network Security

Virtual networks require security controls similar to physical networks.

### 🖆 Network Segmentation

Separate workloads into appropriate network segments.

For example:

* Management network.
* Production network.
* Development network.
* Database network.
* Backup network.

### 🖆 Firewall Rules

Apply firewall rules to restrict unnecessary traffic between virtual machines and network segments.

### 🖆 Management Network Protection

Keep hypervisor management interfaces separate from ordinary guest networks where possible.

### 🖆 MAC Address Security

Use appropriate controls to prevent unauthorized MAC address changes, spoofing, and network identity conflicts.

### 🖆 VLAN Isolation

Use VLANs and additional access controls to separate network traffic.

VLAN configuration alone should not be treated as a complete security boundary.

### 🖆 Traffic Monitoring

Monitor virtual network traffic for:

* Unusual connections.
* Unexpected traffic volume.
* Unauthorized access attempts.
* Suspicious inter-VM communication.
* Network configuration changes.

# 🗁 KVM Virtual Networking

KVM commonly uses Linux networking components to connect virtual machines.

Important components include:

* Linux Bridge.
* TAP interfaces.
* Virtual NICs.
* libvirt virtual networks.
* NAT.
* VLAN interfaces.

### 🖆 Default libvirt Network

A common libvirt installation provides a default virtual network named `default`.

It usually uses NAT networking.

List virtual networks:

```bash
virsh net-list --all
```

Display network details:

```bash
virsh net-info default
```

Start the default network:

```bash
virsh net-start default
```

Enable automatic startup:

```bash
virsh net-autostart default
```

Display network configuration:

```bash
virsh net-dumpxml default
```

### 🖆 Inspect Virtual Network Interfaces

Display network interfaces:

```bash
ip -br link
```

Display IP addresses:

```bash
ip -br addr
```

Display bridge interfaces:

```bash
ip link show type bridge
```

Display bridge membership:

```bash
bridge link
```

# 🗁 VirtualBox Networking

VirtualBox provides several networking modes.

Common modes include:

* NAT.
* NAT Network.
* Bridged Adapter.
* Internal Network.
* Host-Only Adapter.
* Generic Driver.

### 🖆 Inspect VM Network Configuration

```bash
VBoxManage showvminfo "Ubuntu-Server"
```

### 🖆 Configure NAT Networking

```bash
VBoxManage modifyvm "Ubuntu-Server" \
  --nic1 nat
```

### 🖆 Configure Bridged Networking

```bash
VBoxManage modifyvm "Ubuntu-Server" \
  --nic1 bridged \
  --bridge-adapter1 eth0
```

Replace `eth0` with the actual host interface name.

### 🖆 Configure Host-Only Networking

```bash
VBoxManage modifyvm "Ubuntu-Server" \
  --nic1 hostonly
```

Available host-only interfaces depend on the VirtualBox host configuration.

# 🗁 Practical Laboratory

### 🖆 Lab: Build a Virtual Network

Create two Linux virtual machines:

| Component | VM 1 | VM 2 |
|---|---|---|
| Name | Server-01 | Server-02 |
| OS | Ubuntu Server | Ubuntu Server |
| CPU | 2 vCPU | 2 vCPU |
| RAM | 2 GB | 2 GB |
| Network | Host-only | Host-only |

Assign static addresses:

```text
Server-01: 192.168.56.10/24
Server-02: 192.168.56.11/24
```

Verify network configuration:

```bash
ip -br addr
```

Test connectivity:

```bash
ping 192.168.56.11
```

Test the reverse direction from Server-02:

```bash
ping 192.168.56.10
```

### 🖆 Lab: Configure a Web Server

On Server-01, install Nginx:

```bash
sudo apt update
sudo apt install nginx
```

Check service status:

```bash
systemctl status nginx
```

From Server-02, test HTTP connectivity:

```bash
curl http://192.168.56.10
```

### 🖆 Lab: Inspect Network Traffic

Install tcpdump:

```bash
sudo apt install tcpdump
```

Identify network interfaces:

```bash
ip -br link
```

Capture ICMP traffic:

```bash
sudo tcpdump -i any icmp
```

Generate traffic from the second VM:

```bash
ping 192.168.56.10
```

Observe the ICMP request and reply packets.

### 🖆 Lab: Test NAT Connectivity

Configure a VM with NAT networking.

Inspect its IP configuration:

```bash
ip -br addr
```

Test external IP connectivity:

```bash
ping -c 4 1.1.1.1
```

Test DNS resolution:

```bash
getent hosts example.com
```

Compare the NAT configuration with the host-only network.

# 🗁 Troubleshooting

### 🖆 VM Cannot Access the Internet

Investigate:

* NAT network status.
* Guest IP configuration.
* Default gateway.
* DNS configuration.
* Host internet connectivity.
* Firewall rules.
* Hypervisor network service.

### 🖆 VM Cannot Communicate with Another VM

Investigate:

* Whether both VMs use the same virtual network.
* IP address configuration.
* Subnet masks.
* VLAN assignments.
* Guest firewall rules.
* Virtual switch configuration.
* Network interface state.

### 🖆 Bridged Networking Does Not Work

Investigate:

* Host physical network adapter.
* Wireless bridge limitations.
* DHCP availability.
* Hypervisor bridge configuration.
* Network access control policies.
* VLAN configuration.

### 🖆 Port Forwarding Does Not Work

Investigate:

* Host port availability.
* Forwarding rule configuration.
* Guest service status.
* Guest firewall.
* NAT network configuration.
* Correct guest IP and port.

### 🖆 Poor Virtual Network Performance

Investigate:

* Physical NIC utilization.
* Virtual NIC model.
* CPU resource contention.
* MTU mismatch.
* Virtual switch configuration.
* Packet loss.
* Network congestion.

# 🗁 Best Practices

* Design virtual networks before deploying workloads.
* Separate management and production traffic.
* Use VLANs where appropriate.
* Assign predictable IP addresses to infrastructure services.
* Monitor network throughput and latency.
* Use optimized virtual NIC drivers.
* Restrict unnecessary inter-VM communication.
* Configure firewall rules.
* Avoid exposing management interfaces publicly.
* Document virtual switches and network mappings.
* Test network connectivity after configuration changes.

# 🗁 Completion Criteria

You should be able to:

* Explain virtual machine networking architecture.
* Identify virtual NICs, switches, bridges, routers, and firewalls.
* Compare NAT, bridged, host-only, and internal networking.
* Understand VLANs in virtual environments.
* Configure IP addressing for virtual machines.
* Explain port forwarding.
* Understand virtual network performance factors.
* Inspect Linux bridges and interfaces.
* Manage libvirt virtual networks.
* Configure VirtualBox networking.
* Build a network between multiple virtual machines.
* Capture virtual network traffic.
* Troubleshoot common virtual networking problems.
