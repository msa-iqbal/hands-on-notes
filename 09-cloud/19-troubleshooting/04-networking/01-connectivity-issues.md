# Cloud Network Connectivity Troubleshooting

Cloud network connectivity troubleshooting is the process of identifying and resolving communication failures between cloud resources, applications, users, and external networks.

Cloud connectivity problems can affect virtual machines, containers, databases, APIs, load balancers, storage services, private endpoints, and hybrid infrastructure.

Effective troubleshooting requires understanding network architecture, IP addressing, routing, DNS, firewalls, security groups, network access controls, VPNs, and cloud networking services.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand common cloud connectivity failures.
* Diagnose connectivity between cloud resources.
* Troubleshoot public and private network access.
* Investigate security group and firewall problems.
* Diagnose subnet and routing issues.
* Troubleshoot load balancer connectivity.
* Investigate VPN and hybrid connectivity.
* Diagnose connectivity to managed cloud services.
* Use operating system and cloud CLI diagnostic tools.
* Develop systematic network troubleshooting procedures.

# 🗁 Cloud Network Connectivity Fundamentals

### 🖆 Cloud Network Components

A cloud network commonly contains:

| Component | Purpose |
|---|---|
| VPC or VNet | Isolated virtual network |
| Subnet | Logical IP address segment |
| Route table | Controls packet forwarding |
| Internet gateway | Provides internet connectivity |
| NAT gateway | Provides outbound connectivity for private resources |
| Security group | Controls resource-level traffic |
| Network ACL | Controls subnet-level traffic where supported |
| Load balancer | Distributes incoming connections |
| VPN gateway | Connects private networks |
| Private endpoint | Provides private access to managed services |
| DNS resolver | Resolves hostnames into IP addresses |

### 🖆 Basic Cloud Network Architecture

```mermaid
flowchart TD
    INTERNET[Internet]
    IGW[Internet Gateway]
    LB[Public Load Balancer]
    VPC[Cloud Virtual Network]
    PUBLIC[Public Subnet]
    PRIVATE[Private Subnet]
    APP[Application Server]
    DB[Database Server]
    NAT[NAT Gateway]

    INTERNET --> IGW
    IGW --> LB
    LB --> PUBLIC
    PUBLIC --> APP
    APP --> PRIVATE
    PRIVATE --> DB
    PRIVATE --> NAT
    NAT --> IGW
```

### 🖆 Common Connectivity Problems

| Symptom | Possible Cause |
|---|---|
| Host unreachable | Routing or network failure |
| Connection timed out | Firewall or packet filtering |
| Connection refused | Service not listening |
| DNS resolution failure | DNS configuration problem |
| Intermittent connectivity | Network instability or resource saturation |
| Public access unavailable | Missing public route or gateway |
| Private resource unreachable | Incorrect subnet or route |
| Database connection failure | Port or security rule restriction |
| Load balancer unhealthy | Backend health check failure |
| VPN disconnected | Tunnel or authentication failure |
| Asymmetric connectivity | Inconsistent forward and return routes |

### 🖆 Troubleshooting Layers

Use a layered approach to identify the failing component.

```mermaid
flowchart TD
    APP[Application Layer]
    TRANSPORT[Transport Layer]
    NETWORK[Network Layer]
    LINK[Network Interface and Link]
    CLOUD[Cloud Network Infrastructure]

    APP --> TRANSPORT
    TRANSPORT --> NETWORK
    NETWORK --> LINK
    LINK --> CLOUD
```

Investigate from the application outward, then validate the network path in both directions.

# 🗁 Initial Network Investigation

### 🖆 Collect Network Information

Before changing network configuration, collect:

* Source IP address.
* Destination IP address.
* Source and destination ports.
* Protocol, such as TCP, UDP, or ICMP.
* Source subnet.
* Destination subnet.
* Route table associations.
* Security group rules.
* Network ACL rules.
* Firewall policies.
* DNS configuration.
* VPN or peering configuration.
* Load balancer configuration.
* Time of failure.
* Recent infrastructure changes.

### 🖆 Define the Connectivity Requirement

Write down the expected traffic flow.

Example:

| Source | Destination | Protocol | Port | Expected Result |
|---|---|---|---|---|
| Internet | Load balancer | TCP | 443 | Allowed |
| Load balancer | Application VM | TCP | 8080 | Allowed |
| Application VM | Database | TCP | 5432 | Allowed |
| Application VM | Internet | TCP | 443 | Allowed through NAT |
| Internet | Private database | TCP | 5432 | Denied |

This traffic matrix provides a clear reference for investigating firewall and routing problems.

# 🗁 IP Address and Interface Troubleshooting

### 🖆 Linux IP Configuration

Inspect network interfaces:

```bash
ip addr
```

Inspect IP addresses:

```bash
hostname -I
```

Inspect network routes:

```bash
ip route
```

Inspect interface status:

```bash
ip link
```

Inspect routing rules:

```bash
ip rule
```

### 🖆 Windows IP Configuration

Inspect network configuration:

```powershell
ipconfig /all
```

Inspect network interfaces:

```powershell
Get-NetAdapter
```

Inspect IP addresses:

```powershell
Get-NetIPAddress
```

Inspect routes:

```powershell
Get-NetRoute
```

### 🖆 Common IP Configuration Problems

* Incorrect IP address.
* Duplicate IP address.
* Incorrect subnet mask.
* Incorrect default gateway.
* Missing route.
* Disabled network interface.
* Incorrect DHCP configuration.
* Overlapping address ranges.
* Unexpected source IP after NAT.

### 🖆 Validate Subnet Membership

For example:

```text
Network: 10.10.1.0/24
Usable IPv4 range: 10.10.1.1 - 10.10.1.254
Broadcast: 10.10.1.255
```

A VM with address `10.10.2.15/24` is not inside the `10.10.1.0/24` subnet.

Incorrect subnet configuration can cause unexpected routing and connectivity behavior.

# 🗁 Basic Network Connectivity Tests

### 🖆 Ping

Ping tests IP-level reachability using ICMP Echo requests and replies.

Linux:

```bash
ping -c 4 10.10.1.20
```

Windows:

```powershell
ping 10.10.1.20
```

A failed ping does not necessarily mean the destination is unavailable. ICMP may be blocked by firewall rules or cloud security policies.

### 🖆 Traceroute

Traceroute helps identify the network path between a source and destination.

Linux:

```bash
traceroute 8.8.8.8
```

Windows:

```powershell
tracert 8.8.8.8
```

Some networks filter TTL-expired responses, so missing hops do not always indicate a routing failure.

### 🖆 MTR

MTR combines continuous probing with route analysis.

Linux:

```bash
mtr -rw 8.8.8.8
```

MTR can help investigate packet loss and latency across multiple network hops.

### 🖆 TCP Connectivity Testing

Test a TCP port:

```bash
nc -vz db.example.com 5432
```

Test HTTPS:

```bash
curl -I https://example.com
```

Inspect a TLS connection:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Windows:

```powershell
Test-NetConnection db.example.com -Port 5432
```

### 🖆 Interpret Connection Results

| Result | Meaning | Investigation |
|---|---|---|
| Success | TCP connection established | Continue application-level testing |
| Connection refused | Destination actively rejected connection | Check service and listener |
| Connection timed out | No response within timeout | Check route and filtering |
| No route to host | Routing or unreachable destination | Inspect routes and network state |
| Host not found | DNS resolution problem | Investigate DNS |
| TLS handshake failure | TLS negotiation problem | Inspect certificates and protocols |

# 🗁 Firewall and Security Group Troubleshooting

### 🖆 Security Group Problems

Security groups control traffic associated with supported cloud resources.

Common problems:

* Missing inbound rule.
* Missing outbound rule.
* Incorrect source CIDR.
* Incorrect destination port.
* Wrong protocol.
* Security group attached to the wrong resource.
* Incorrect security group reference.
* Overly restrictive application rules.

### 🖆 AWS Security Group Investigation

List security groups:

```bash
aws ec2 describe-security-groups \
  --filters Name=vpc-id,Values=vpc-12345678
```

Inspect a specific security group:

```bash
aws ec2 describe-security-groups \
  --group-ids sg-0123456789abcdef0
```

Inspect network interfaces and their attached security groups:

```bash
aws ec2 describe-network-interfaces \
  --filters Name=group-id,Values=sg-0123456789abcdef0
```

Verify:

* Inbound rules.
* Outbound rules.
* Resource association.
* Referenced security groups.
* Correct source and destination ports.

### 🖆 Azure Network Security Group Investigation

List NSGs:

```bash
az network nsg list \
  --resource-group my-resource-group \
  --output table
```

Inspect an NSG:

```bash
az network nsg show \
  --resource-group my-resource-group \
  --name my-nsg
```

Inspect security rules:

```bash
az network nsg rule list \
  --resource-group my-resource-group \
  --nsg-name my-nsg \
  --output table
```

Use Network Watcher IP flow verification where available to determine whether a particular flow is allowed or denied.

### 🖆 Google Cloud Firewall Investigation

List firewall rules:

```bash
gcloud compute firewall-rules list
```

Inspect a firewall rule:

```bash
gcloud compute firewall-rules describe RULE_NAME
```

Inspect VM network interfaces:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=asia-south1-a
```

Verify:

* Firewall direction.
* Source ranges.
* Destination ranges.
* Allowed protocols.
* Allowed ports.
* Target tags or service accounts.
* Network association.
* Rule priority.

### 🖆 Stateful and Stateless Filtering

Security groups are generally stateful: return traffic for an allowed connection is automatically permitted.

Network ACLs are generally stateless: inbound and outbound rules must both permit the relevant traffic.

Understanding this distinction is important when diagnosing connection failures involving ephemeral TCP ports.

# 🗁 Network ACL and Subnet Troubleshooting

### 🖆 Network ACL Problems

Network ACLs can block traffic even when the resource security group permits it.

Common causes:

* Missing inbound rule.
* Missing outbound rule.
* Incorrect rule priority.
* Incorrect source CIDR.
* Ephemeral port restrictions.
* Explicit deny rule.

For a TCP connection, examine both the initial destination port and the return traffic path.

### 🖆 AWS Network ACL Investigation

List network ACLs:

```bash
aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values=vpc-12345678
```

Inspect a specific ACL:

```bash
aws ec2 describe-network-acls \
  --network-acl-ids acl-0123456789abcdef0
```

Verify:

* Subnet association.
* Inbound entries.
* Outbound entries.
* Rule numbers.
* Allow and deny actions.

### 🖆 Subnet Connectivity Problems

A subnet problem can involve:

* Incorrect CIDR.
* Exhausted IP addresses.
* Missing route table association.
* Incorrect network ACL.
* Incorrect gateway configuration.
* Overlapping CIDR ranges.

Inspect subnet information using the cloud provider's networking tools.

For AWS:

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-12345678
```

# 🗁 Route Table and Gateway Troubleshooting

### 🖆 Routing Problems

Routing determines where network packets are forwarded.

Common failures include:

* Missing default route.
* Incorrect destination CIDR.
* Wrong next hop.
* Missing peering route.
* Incorrect VPN route.
* Route propagation failure.
* Conflicting routes.
* Asymmetric routing.

### 🖆 Linux Routing Investigation

Display routing table:

```bash
ip route
```

Inspect the route to a destination:

```bash
ip route get 10.20.1.15
```

Inspect routing rules:

```bash
ip rule show
```

### 🖆 AWS Route Table Investigation

List route tables:

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-12345678
```

Inspect a route table:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-0123456789abcdef0
```

Verify:

* Destination CIDR.
* Target gateway.
* Subnet association.
* Main route table.
* Route state.
* More-specific routes.

### 🖆 Azure Route Table Investigation

List route tables:

```bash
az network route-table list \
  --resource-group my-resource-group \
  --output table
```

Inspect a route table:

```bash
az network route-table show \
  --resource-group my-resource-group \
  --name my-route-table
```

Inspect effective routes for a VM NIC using Azure Network Watcher.

### 🖆 Google Cloud Route Investigation

List routes:

```bash
gcloud compute routes list
```

Inspect a route:

```bash
gcloud compute routes describe ROUTE_NAME
```

Verify:

* Destination range.
* Next hop.
* Priority.
* Network.
* Route type.
* Applicable tags.

### 🖆 Internet Gateway Problems

Public internet access usually requires:

* A public IP address or supported public frontend.
* A valid route to an internet gateway.
* Appropriate firewall rules.
* A working destination service.
* A valid return path.

For an AWS public subnet, a typical route is:

```text
0.0.0.0/0 → Internet Gateway
```

A subnet is not automatically internet-accessible simply because its name contains the word `public`.

### 🖆 NAT Gateway Problems

Private resources commonly use NAT for outbound internet access.

Investigate:

* NAT gateway state.
* Public subnet route.
* Internet gateway route.
* NAT subnet association.
* Private subnet default route.
* NAT capacity and connection behavior.
* Security and network ACL rules.

For a typical AWS architecture:

```text
Private subnet:
0.0.0.0/0 → NAT Gateway

Public subnet:
0.0.0.0/0 → Internet Gateway
```

### 🖆 Routing Troubleshooting Workflow

```mermaid
flowchart TD
    START[Network Connectivity Failure]
    SOURCE[Inspect Source Interface and IP]
    ROUTE[Inspect Source Route Table]
    NEXT[Validate Next Hop]
    FIREWALL[Check Security Rules]
    DESTINATION[Inspect Destination Route]
    RETURN[Validate Return Route]
    TEST[Repeat Connectivity Test]
    FIX[Correct Routing or Filtering]

    START --> SOURCE
    SOURCE --> ROUTE
    ROUTE --> NEXT
    NEXT --> FIREWALL
    FIREWALL --> DESTINATION
    DESTINATION --> RETURN
    RETURN --> TEST
    TEST --> FIX
```

# 🗁 Load Balancer Connectivity Problems

### 🖆 Common Load Balancer Problems

* Frontend unavailable.
* Backend targets unhealthy.
* Health check failure.
* Incorrect listener configuration.
* Incorrect backend port.
* TLS certificate problem.
* Security group restrictions.
* Incorrect backend protocol.
* Routing or DNS problems.
* Application not listening on the expected interface.

### 🖆 Backend Health Investigation

Check:

1. Load balancer listener.
2. Target group or backend pool.
3. Backend IP address.
4. Backend port.
5. Health check protocol.
6. Health check path.
7. Expected response code.
8. Security group or firewall rules.
9. Application process.
10. Backend logs.

### 🖆 AWS Load Balancer Investigation

Describe load balancers:

```bash
aws elbv2 describe-load-balancers
```

Inspect target groups:

```bash
aws elbv2 describe-target-groups
```

Inspect target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn TARGET_GROUP_ARN
```

Inspect listeners:

```bash
aws elbv2 describe-listeners \
  --load-balancer-arn LOAD_BALANCER_ARN
```

### 🖆 Azure Load Balancer Investigation

Inspect load balancers:

```bash
az network lb list \
  --resource-group my-resource-group \
  --output table
```

Inspect backend health using Azure Load Balancer diagnostics and health monitoring features.

Verify:

* Frontend IP.
* Backend pool.
* Health probe.
* Load balancing rule.
* NSG rules.
* Backend VM availability.

### 🖆 Google Cloud Load Balancer Investigation

List forwarding rules:

```bash
gcloud compute forwarding-rules list
```

List backend services:

```bash
gcloud compute backend-services list
```

Inspect backend health:

```bash
gcloud compute backend-services get-health BACKEND_SERVICE \
  --global
```

Use the appropriate regional or global command according to the load balancer configuration.

### 🖆 Load Balancer Request Flow

```mermaid
flowchart TD
    CLIENT[Client]
    DNS[Load Balancer DNS]
    FRONTEND[Frontend Listener]
    RULE[Routing Rule]
    BACKEND[Backend Pool]
    HEALTH[Health Check]
    APP[Application Server]

    CLIENT --> DNS
    DNS --> FRONTEND
    FRONTEND --> RULE
    RULE --> BACKEND
    BACKEND --> APP
    HEALTH --> APP
    HEALTH --> BACKEND
```

# 🗁 VPN and Hybrid Network Connectivity

### 🖆 VPN Connectivity Problems

VPN failures can result from:

* Incorrect pre-shared key.
* Certificate expiration.
* IKE configuration mismatch.
* IPsec proposal mismatch.
* Incorrect local or remote network ranges.
* Firewall restrictions.
* NAT traversal problems.
* Tunnel routing errors.
* Dead peer detection failures.

### 🖆 VPN Investigation Checklist

Inspect:

* VPN gateway state.
* Tunnel state.
* IKE security association.
* IPsec security association.
* Encryption and integrity algorithms.
* Authentication settings.
* Local and remote CIDRs.
* Route propagation.
* Firewall rules.
* Tunnel logs.

### 🖆 Site-to-Site VPN Architecture

```mermaid
flowchart LR
    OFFICE[Office Network]
    ONPREM[On-Premises VPN Gateway]
    INTERNET[Public Internet]
    CLOUDVPN[Cloud VPN Gateway]
    VPC[Cloud Virtual Network]
    VM[Cloud Application VM]

    OFFICE --> ONPREM
    ONPREM <--> INTERNET
    INTERNET <--> CLOUDVPN
    CLOUDVPN <--> VPC
    VPC --> VM
```

### 🖆 Hybrid Connectivity Problems

Hybrid environments connect cloud networks with on-premises infrastructure.

Investigate:

* IP address overlap.
* Route advertisements.
* BGP session status.
* VPN tunnel status.
* ExpressRoute or Direct Connect state.
* Firewall rules on both sides.
* DNS forwarding.
* Asymmetric routing.
* MTU differences.

### 🖆 BGP Troubleshooting

For network devices running FRRouting, inspect BGP neighbors:

```bash
vtysh -c "show ip bgp summary"
```

Inspect advertised routes:

```bash
vtysh -c "show ip bgp"
```

Inspect the routing table:

```bash
vtysh -c "show ip route"
```

A healthy tunnel does not guarantee that the required routes are being advertised or installed.

# 🗁 Private Endpoint Connectivity Problems

### 🖆 Private Endpoint Architecture

Private endpoints provide private network connectivity to supported managed services.

Common problems include:

* Private endpoint not approved.
* Incorrect private DNS zone.
* Missing DNS zone association.
* Incorrect route.
* Network policy restrictions.
* Service firewall restrictions.
* Endpoint connected to the wrong subnet.

### 🖆 Diagnose Private Endpoint Connectivity

Verify:

1. Endpoint provisioning state.
2. Endpoint approval state.
3. Private IP address.
4. DNS resolution.
5. Subnet configuration.
6. Network security rules.
7. Service-side access restrictions.
8. Client routing.

### 🖆 AWS VPC Endpoint Investigation

List VPC endpoints:

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-12345678
```

Inspect endpoint configuration:

```bash
aws ec2 describe-vpc-endpoints \
  --vpc-endpoint-ids vpce-0123456789abcdef0
```

Check:

* Endpoint type.
* Endpoint state.
* Subnet associations.
* Security groups for interface endpoints.
* Route table associations for gateway endpoints.
* Endpoint policy.

### 🖆 Azure Private Endpoint Investigation

List private endpoints:

```bash
az network private-endpoint list \
  --resource-group my-resource-group \
  --output table
```

Inspect an endpoint:

```bash
az network private-endpoint show \
  --resource-group my-resource-group \
  --name my-private-endpoint
```

Inspect private DNS zones:

```bash
az network private-dns zone list \
  --resource-group my-resource-group \
  --output table
```

### 🖆 Google Cloud Private Service Connectivity

Investigate:

* Private Service Connect endpoint state.
* Forwarding rule.
* Target service attachment.
* Network association.
* DNS configuration.
* Firewall policies.
* Producer and consumer connectivity.

# 🗁 Packet Capture and Network Diagnostics

### 🖆 TCP Connection Investigation

Inspect active TCP connections:

```bash
ss -tan
```

Inspect listening sockets:

```bash
ss -tulnp
```

Inspect a specific port:

```bash
ss -ltnp | grep ':8080'
```

Inspect socket statistics:

```bash
ss -s
```

### 🖆 Packet Capture with tcpdump

Capture traffic on a specific interface:

```bash
sudo tcpdump -i eth0
```

Capture traffic for a host:

```bash
sudo tcpdump -i eth0 host 10.10.1.20
```

Capture traffic on a TCP port:

```bash
sudo tcpdump -i eth0 tcp port 443
```

Capture traffic to a file:

```bash
sudo tcpdump -i eth0 -w network-capture.pcap
```

Read a capture file:

```bash
tcpdump -r network-capture.pcap
```

### 🖆 Analyze TCP Connection Symptoms

| Observation | Possible Explanation |
|---|---|
| SYN retransmissions | Destination unreachable or packets filtered |
| RST received | Destination or intermediary rejected connection |
| Repeated retransmissions | Packet loss or missing acknowledgments |
| No response | Routing, filtering, or unavailable destination |
| TLS alert | TLS configuration or certificate issue |
| TCP established but application fails | Application protocol or authentication issue |

### 🖆 Network Troubleshooting with Wireshark

Wireshark can help investigate:

* TCP handshakes.
* Retransmissions.
* Duplicate acknowledgments.
* DNS queries.
* TLS negotiation.
* Connection resets.
* Packet fragmentation.

Useful display filters:

```text
tcp
```

```text
dns
```

```text
tcp.flags.syn == 1
```

```text
tcp.analysis.retransmission
```

```text
tls.handshake
```

# 🗁 MTU and Packet Fragmentation Problems

### 🖆 Maximum Transmission Unit

MTU defines the maximum packet size supported by a network link.

MTU mismatches can cause:

* Intermittent connectivity.
* Large transfers failing.
* VPN connection instability.
* TLS handshake problems.
* Packet fragmentation.
* Reduced network throughput.

### 🖆 Linux MTU Investigation

Inspect interface MTU:

```bash
ip link show
```

Inspect route information:

```bash
ip route
```

Test packet size:

```bash
ping -M do -s 1472 8.8.8.8
```

The appropriate payload size depends on the IP version and network MTU.

### 🖆 MTU Troubleshooting

Investigate:

* Source interface MTU.
* Destination interface MTU.
* VPN tunnel overhead.
* Encapsulation overhead.
* Path MTU discovery.
* ICMP fragmentation-needed messages.
* Firewall filtering of required ICMP messages.

# 🗁 Cloud Network Monitoring

### 🖆 Connectivity Metrics

Monitor:

* Network bytes in.
* Network bytes out.
* Packet count.
* Packet drops.
* Connection count.
* Connection errors.
* Load balancer healthy hosts.
* Load balancer unhealthy hosts.
* VPN tunnel state.
* Network throughput.
* Latency.
* Packet loss.

### 🖆 Flow Logs

Cloud flow logs provide network traffic metadata.

They can help identify:

* Source and destination IPs.
* Source and destination ports.
* Protocol.
* Allowed or denied traffic.
* Network interface.
* Traffic volume.
* Connection direction.

Flow logs generally do not contain the full application payload.

### 🖆 AWS VPC Flow Logs

Create flow logs using the AWS CLI:

```bash
aws ec2 create-flow-logs \
  --resource-type VPC \
  --resource-ids vpc-12345678 \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs \
  --deliver-logs-permission-arn IAM_ROLE_ARN
```

Inspect flow logs to identify rejected traffic and verify whether the observed flow matches the expected network path.

### 🖆 Azure Network Monitoring

Useful tools include:

* Network Watcher.
* Connection troubleshoot.
* IP flow verify.
* Effective security rules.
* Effective routes.
* NSG flow logs where supported by the configured environment.
* Connection Monitor.

### 🖆 Google Cloud Network Monitoring

Useful tools include:

* VPC Flow Logs.
* Connectivity Tests.
* Network Intelligence Center.
* Firewall Rules Logging.
* Cloud Monitoring.
* Network topology visualization.

# 🗁 Systematic Network Troubleshooting Workflow

### 🖆 End-to-End Connectivity Investigation

```mermaid
flowchart TD
    START[Connectivity Incident]
    DEFINE[Define Source Destination and Port]
    IP[Verify IP Configuration]
    DNS[Check DNS Resolution]
    ROUTE[Inspect Routing]
    SECURITY[Inspect Firewall and Security Policies]
    TCP[Test Transport Connectivity]
    APP[Validate Application Service]
    CAPTURE[Capture Packets if Needed]
    CAUSE[Identify Root Cause]
    FIX[Apply Corrective Action]
    VERIFY[Verify End-to-End Connectivity]
    DOCUMENT[Document Incident]

    START --> DEFINE
    DEFINE --> IP
    IP --> DNS
    DNS --> ROUTE
    ROUTE --> SECURITY
    SECURITY --> TCP
    TCP --> APP
    APP --> CAPTURE
    CAPTURE --> CAUSE
    CAUSE --> FIX
    FIX --> VERIFY
    VERIFY --> DOCUMENT
```

### 🖆 Troubleshooting Decision Table

| Symptom | First Investigation |
|---|---|
| DNS hostname fails | DNS resolution |
| IP works but hostname fails | DNS configuration |
| Ping fails | ICMP filtering and routing |
| TCP timeout | Routing and firewall rules |
| TCP refused | Destination listener |
| Internal VM communication fails | Security groups and subnet routing |
| Internet access fails | Public route, NAT, or gateway |
| Database port unavailable | Database listener and network policy |
| Load balancer target unhealthy | Health checks and backend access |
| VPN tunnel down | IKE, IPsec, and peer configuration |
| Private endpoint unavailable | DNS, endpoint state, and service policy |

# 🗁 Practical Labs

### 🖆 Lab: Diagnose VM-to-VM Connectivity

Tasks:

* Deploy two cloud VMs in the same VPC or VNet.
* Assign private IP addresses.
* Test ICMP connectivity.
* Test TCP connectivity.
* Configure a temporary restrictive security rule.
* Investigate the connection failure.
* Inspect routing and firewall configuration.
* Correct the problem.
* Verify communication.

Deliverables:

* Network diagram.
* IP configuration.
* Security rules.
* Diagnostic outputs.
* Root cause.
* Corrective action.

### 🖆 Lab: Troubleshoot Public and Private Subnets

Tasks:

* Create one public subnet.
* Create one private subnet.
* Deploy an application VM in each subnet.
* Configure an internet gateway.
* Configure NAT where required.
* Test inbound and outbound connectivity.
* Inspect route tables.
* Correct an intentional route error.
* Verify expected traffic flows.

Deliverables:

* Subnet configuration.
* Route tables.
* Gateway configuration.
* Connectivity test results.
* Network traffic matrix.

### 🖆 Lab: Diagnose Load Balancer Connectivity

Tasks:

* Deploy two backend application VMs.
* Configure a cloud load balancer.
* Configure a listener.
* Configure backend health checks.
* Restrict a required backend port.
* Observe backend health failure.
* Investigate security rules and application listeners.
* Correct the configuration.
* Verify traffic distribution.

Deliverables:

* Load balancer configuration.
* Backend health information.
* Health check settings.
* Root cause.
* Recovery verification.

### 🖆 Lab: Investigate VPN Connectivity

Tasks:

* Deploy a cloud VPN gateway or use a supported VPN lab environment.
* Configure a simulated or real site-to-site connection.
* Define local and remote address ranges.
* Establish a tunnel.
* Inspect tunnel status.
* Test private network connectivity.
* Investigate a routing or authentication problem.
* Verify the recovered connection.

Deliverables:

* VPN architecture.
* Tunnel configuration.
* Routing information.
* Diagnostic evidence.
* Corrective action.

### 🖆 Lab: Perform Packet Capture Analysis

Tasks:

* Deploy a test Linux VM.
* Generate HTTP and HTTPS requests.
* Capture packets using tcpdump.
* Open the capture in Wireshark.
* Inspect DNS resolution.
* Identify TCP handshake packets.
* Inspect retransmissions.
* Compare successful and unsuccessful connections.

Deliverables:

* Packet capture.
* Wireshark filters.
* TCP handshake analysis.
* DNS analysis.
* Findings and recommendations.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is a VPC or VNet?
2. What is the difference between a subnet and a route table?
3. What is the role of an internet gateway?
4. How does a NAT gateway differ from an internet gateway?
5. What is the difference between a security group and a network ACL?
6. Why can ping fail while TCP connectivity succeeds?
7. What does a connection timeout indicate?
8. What is the difference between connection refused and connection timed out?
9. How can you investigate a missing route on Linux?
10. Why must return traffic be considered during connectivity troubleshooting?
11. What causes a load balancer backend to become unhealthy?
12. What is asymmetric routing?
13. What is the purpose of a VPN gateway?
14. What is the role of BGP in hybrid connectivity?
15. What is a private endpoint?
16. How can private DNS affect cloud service connectivity?
17. What information can cloud flow logs provide?
18. What is MTU?
19. How can packet capture help identify network problems?
20. Why should network connectivity be tested in both directions?

### 🖆 Practical Assignment

Create a cloud network connectivity troubleshooting runbook for a production environment.

Include:

* Network inventory.
* Source and destination mapping.
* IP configuration diagnostics.
* DNS troubleshooting.
* Routing investigation.
* Security group analysis.
* Firewall and network ACL checks.
* Public and private subnet troubleshooting.
* Internet and NAT gateway investigation.
* Load balancer diagnostics.
* VPN and hybrid connectivity.
* Private endpoint troubleshooting.
* Packet capture procedures.
* Network flow log analysis.
* Incident documentation.

For every troubleshooting scenario, document:

* Source and destination.
* Expected protocol and port.
* Observed symptoms.
* Diagnostic commands.
* Network configuration.
* Root cause.
* Corrective action.
* Verification results.
* Preventive measures.

# 🗁 Summary

Cloud network connectivity troubleshooting requires a structured investigation of IP configuration, DNS, routing, firewalls, security groups, network ACLs, gateways, load balancers, VPNs, and private endpoints.

Start by defining the expected traffic flow. Verify addressing and name resolution, inspect the forward and return routes, examine security policies, test transport connectivity, and finally validate application behavior.

Combine operating system diagnostics, packet captures, cloud network tools, and flow logs to identify the failing network component. Apply targeted changes and verify the complete end-to-end connection.
