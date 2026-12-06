# Google Cloud Networking Troubleshooting

Google Cloud networking troubleshooting is the process of identifying and resolving connectivity, routing, firewall, DNS, load balancing, VPN, and network performance problems in Google Cloud environments.

Google Cloud networking is built around Virtual Private Cloud (VPC) networks, subnets, routes, firewall policies, network interfaces, Cloud NAT, Cloud DNS, and connectivity services.

A network problem can occur at several layers:

* IP addressing and subnet configuration.
* VPC routing.
* Firewall rules and policies.
* Network interfaces.
* DNS resolution.
* Internet connectivity.
* Load balancing.
* Cloud NAT.
* Cloud VPN and hybrid connectivity.
* Guest operating system networking.

Effective troubleshooting requires identifying where traffic stops and determining whether the failure originates in Google Cloud infrastructure, the guest operating system, or the destination service.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand common Google Cloud networking failures.
* Inspect VPC networks and subnet configurations.
* Troubleshoot IP addressing and routing.
* Diagnose firewall rule problems.
* Investigate connectivity between VM instances.
* Troubleshoot internet connectivity.
* Diagnose Cloud NAT problems.
* Investigate DNS resolution failures.
* Troubleshoot load balancer connectivity.
* Diagnose Cloud VPN and hybrid networking issues.
* Use Network Intelligence Center tools.
* Analyze network logs and monitoring metrics.
* Apply systematic networking troubleshooting techniques.

# 🗁 Google Cloud Networking Troubleshooting Architecture

A typical Google Cloud networking environment contains multiple components that work together to provide connectivity.

```mermaid
flowchart TD
    A["Client or Application"] --> B["DNS Resolution"]
    B --> C["IP Address and Subnet"]
    C --> D["VPC Network"]
    D --> E["Routes"]
    E --> F["Firewall Policies"]
    F --> G["Network Interface"]
    G --> H["VM or Application"]
    D --> I["Cloud NAT"]
    D --> J["Cloud VPN"]
    D --> K["Load Balancer"]
    D --> L["Cloud DNS"]
    M["Network Intelligence Center"] --> N["Troubleshooting"]
    H --> N
    I --> N
    J --> N
    K --> N
    L --> N
```

Traffic can fail at any stage. Troubleshooting should follow the actual traffic path instead of changing unrelated networking resources.

# 🗁 Initial Troubleshooting Checklist

Collect the following information before investigating a networking problem:

* Google Cloud project ID.
* VPC network name.
* Subnet name.
* Source IP address.
* Destination IP address.
* Source and destination ports.
* Protocol.
* VM instance names.
* Network interface configuration.
* Firewall rules.
* Routes.
* DNS records.
* Load balancer configuration.
* Cloud NAT configuration.
* VPN tunnel status.
* Relevant timestamps.
* Error messages and connection test results.

Determine the type of failure:

1. VM-to-VM connectivity.
2. VM-to-internet connectivity.
3. Internet-to-VM connectivity.
4. DNS resolution.
5. Load balancer access.
6. VPN connectivity.
7. Cross-project connectivity.
8. Hybrid network connectivity.
9. Application port connectivity.
10. Network performance.

# 🗁 Inspecting VPC Networks

List VPC networks:

```bash
gcloud compute networks list
```

Describe a VPC network:

```bash
gcloud compute networks describe NETWORK_NAME
```

Inspect network configuration:

```bash
gcloud compute networks describe NETWORK_NAME \
  --format=yaml
```

Verify:

* Network mode.
* Routing mode.
* Subnet associations.
* Dynamic routing configuration.
* Firewall policies.
* Network connectivity requirements.

Google Cloud VPC networks are global resources, while their subnets are regional resources.

# 🗁 Subnet Troubleshooting

A subnet defines an IP address range within a VPC network and a specific region.

List subnets:

```bash
gcloud compute networks subnets list
```

Inspect a subnet:

```bash
gcloud compute networks subnets describe SUBNET_NAME \
  --region=REGION
```

Verify:

* Primary IP range.
* Secondary IP ranges.
* Region.
* VPC association.
* Private Google Access.
* Private IPv6 configuration, if applicable.
* Flow log configuration.

Common subnet problems include:

* Incorrect subnet selection.
* Overlapping IP ranges.
* Insufficient available addresses.
* Incorrect region.
* Missing secondary ranges for supported workloads.
* Incorrect Private Google Access configuration.

# 🗁 IP Address Troubleshooting

IP addressing problems can prevent resources from communicating even when firewall rules are correct.

Inspect VM network interfaces:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(networkInterfaces)"
```

Inspect addresses inside Linux:

```bash
ip addr
```

Inspect routes:

```bash
ip route
```

Inspect DNS resolver configuration:

```bash
cat /etc/resolv.conf
```

Common IP addressing problems include:

* Incorrect static IP assignment.
* Duplicate IP configuration inside the guest operating system.
* Overlapping network ranges.
* Incorrect subnet configuration.
* Incorrect source or destination address assumptions.
* Missing secondary IP ranges.

Google Cloud VPC subnets use regional IP ranges. Ensure connected networks do not have conflicting address ranges.

# 🗁 Internal IP Connectivity

VM instances within the same VPC network can generally communicate using internal IP addresses when routes and firewall policies permit the traffic.

Inspect VM internal IP addresses:

```bash
gcloud compute instances list \
  --format="table(name,zone,networkInterfaces[0].networkIP)"
```

Test connectivity from one VM:

```bash
ping -c 4 INTERNAL_IP_ADDRESS
```

Test a specific TCP port:

```bash
nc -vz INTERNAL_IP_ADDRESS 8080
```

Inspect the listening application:

```bash
sudo ss -tulnp
```

Verify:

* Both instances are connected to the expected networks.
* Routes exist.
* Firewall rules permit traffic.
* The destination application is listening.
* Guest operating system firewall rules permit traffic.
* The application binds to an address reachable from other machines.

A successful ping is not required for every valid application connection. ICMP may be blocked while TCP traffic is allowed.

# 🗁 VPC Firewall Troubleshooting

VPC firewall rules control ingress and egress traffic for applicable VM network interfaces.

List firewall rules:

```bash
gcloud compute firewall-rules list
```

Inspect a firewall rule:

```bash
gcloud compute firewall-rules describe RULE_NAME
```

Display important fields:

```bash
gcloud compute firewall-rules list \
  --format="table(name,network,direction,priority,disabled)"
```

Check:

* Direction.
* Action.
* Priority.
* Protocol.
* Port.
* Source ranges.
* Destination ranges.
* Target tags.
* Target service accounts.
* Network association.
* Disabled status.

Example ingress rule allowing application traffic:

```bash
gcloud compute firewall-rules create allow-app-8080 \
  --network=NETWORK_NAME \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=10.10.0.0/16 \
  --target-tags=application-server
```

Apply the target tag:

```bash
gcloud compute instances add-tags INSTANCE_NAME \
  --zone=ZONE \
  --tags=application-server
```

A firewall rule targeting a network tag does not automatically apply to every VM in the VPC.

# 🗁 Firewall Priority Problems

Google Cloud firewall rules use priorities to determine which applicable rule takes precedence.

A lower numeric priority represents a higher priority.

For example:

| Priority | Action | Protocol | Purpose |
|---|---|---|---|
| 1000 | Deny | TCP:8080 | Block application access |
| 1100 | Allow | TCP:8080 | Permit application access |

In this example, the deny rule takes precedence when both rules apply.

Troubleshooting steps:

1. Identify all applicable firewall rules.
2. Check their priorities.
3. Verify source and destination matching.
4. Check network tags or service account targets.
5. Inspect hierarchical firewall policies.
6. Review applicable network firewall policies.
7. Verify guest operating system firewall configuration.

Do not assume that adding another allow rule will override an existing higher-priority deny rule.

# 🗁 Hierarchical Firewall Policy Problems

Google Cloud supports hierarchical firewall policies that can apply across organizations and folders.

A VM may be affected by policies beyond its project-level VPC firewall rules.

Investigate:

* Organization-level firewall policies.
* Folder-level firewall policies.
* Network firewall policies.
* VPC firewall rules.
* Policy enforcement behavior.
* Applicable priorities and targets.

Use the Google Cloud Console and Network Intelligence Center to inspect effective firewall configuration where supported.

# 🗁 Egress Connectivity Problems

Egress traffic is traffic leaving a VM or network interface.

A VM may fail to connect to external services because of:

* Egress firewall restrictions.
* Missing routes.
* Missing Cloud NAT.
* Incorrect DNS configuration.
* Application proxy configuration.
* Guest operating system firewall rules.
* Destination service restrictions.

Inspect firewall rules:

```bash
gcloud compute firewall-rules list \
  --filter="direction=EGRESS"
```

Inspect routes:

```bash
gcloud compute routes list
```

Test outbound IP connectivity:

```bash
ping -c 4 8.8.8.8
```

Test HTTPS connectivity:

```bash
curl -I https://example.com
```

Test DNS resolution:

```bash
getent hosts example.com
```

A successful IP connection with failed hostname resolution often points toward DNS configuration.

# 🗁 Internet Connectivity Problems

A VM requires an appropriate network architecture to access the public internet.

Possible architectures include:

* External IP address with suitable routes and firewall configuration.
* Private VM using Cloud NAT.
* Controlled outbound proxy.
* Other supported network connectivity services.

A private VM without an external IP address generally needs an appropriate outbound connectivity mechanism to reach arbitrary public internet destinations.

Inspect VM network interfaces:

```bash
gcloud compute instances describe INSTANCE_NAME \
  --zone=ZONE \
  --format="yaml(networkInterfaces)"
```

Inspect default routes:

```bash
gcloud compute routes list \
  --filter="destRange=0.0.0.0/0"
```

Verify:

* Default route exists.
* Route next hop is appropriate.
* Egress traffic is permitted.
* External IP or Cloud NAT configuration is correct.
* DNS resolution works.
* Destination service is available.

# 🗁 Cloud NAT Troubleshooting

Cloud NAT provides outbound network address translation for supported Google Cloud resources.

It is commonly used by private VM instances that do not have external IP addresses.

Inspect Cloud Routers:

```bash
gcloud compute routers list
```

Inspect a Cloud Router:

```bash
gcloud compute routers describe ROUTER_NAME \
  --region=REGION
```

List configured NAT gateways:

```bash
gcloud compute routers nats list \
  --router=ROUTER_NAME \
  --region=REGION
```

Inspect a NAT configuration:

```bash
gcloud compute routers nats describe NAT_NAME \
  --router=ROUTER_NAME \
  --region=REGION
```

Common Cloud NAT problems include:

* NAT gateway not configured.
* Incorrect subnet selection.
* Missing secondary IP range coverage.
* Incorrect NAT IP allocation.
* Port exhaustion.
* Incorrect Cloud Router association.
* Egress firewall restrictions.
* Misunderstanding of NAT's outbound-only behavior.

Verify whether the affected VM's subnet and IP ranges are included in the NAT configuration.

Cloud NAT does not provide general unsolicited inbound connectivity to private VMs.

# 🗁 Cloud NAT Port Allocation Problems

Cloud NAT allocates source ports for translated connections.

Insufficient port availability can cause new connections to fail.

Symptoms include:

* Intermittent outbound connection failures.
* Increased connection errors.
* High connection concurrency.
* NAT allocation-related errors.

Investigate:

* Number of active connections.
* NAT IP allocation.
* Minimum ports per VM configuration.
* Endpoint-independent mapping settings where relevant.
* NAT metrics and logs.
* Application connection reuse.

Possible solutions:

* Increase NAT IP capacity where appropriate.
* Adjust port allocation configuration.
* Reuse application connections.
* Reduce unnecessary short-lived connections.
* Distribute workloads where appropriate.

# 🗁 Private Google Access Problems

Private Google Access allows eligible VM instances without external IP addresses to reach supported Google APIs and services using private connectivity.

Inspect subnet configuration:

```bash
gcloud compute networks subnets describe SUBNET_NAME \
  --region=REGION
```

Check whether Private Google Access is enabled.

Enable it:

```bash
gcloud compute networks subnets update SUBNET_NAME \
  --region=REGION \
  --enable-private-ip-google-access
```

Investigate:

* Subnet configuration.
* DNS resolution.
* Supported Google API endpoints.
* Routing.
* Firewall egress policies.
* VPC Service Controls.
* Service-specific access requirements.

Private Google Access does not provide general internet connectivity.

# 🗁 Cloud DNS Troubleshooting

Cloud DNS provides managed DNS services for public and private DNS zones.

DNS problems can prevent applications from finding services even when IP connectivity is working.

Common causes include:

* Incorrect DNS records.
* Missing DNS delegation.
* Incorrect private zone authorization.
* Incorrect record type.
* DNS forwarding errors.
* Stale resolver caches.
* Incorrect DNS server configuration.

Test DNS resolution:

```bash
dig example.com
```

Query a specific record type:

```bash
dig example.com A
```

Inspect nameservers:

```bash
dig example.com NS
```

Test using a specific resolver:

```bash
dig @8.8.8.8 example.com
```

Inspect Cloud DNS zones:

```bash
gcloud dns managed-zones list
```

Inspect a DNS zone:

```bash
gcloud dns managed-zones describe ZONE_NAME
```

# 🗁 Private DNS Zone Problems

Private DNS zones are accessible only to authorized VPC networks.

A private zone may fail to resolve when:

* The VPC network is not authorized.
* The VM uses an unexpected DNS configuration.
* DNS forwarding is incorrect.
* The requested record does not exist.
* The query originates outside the authorized network context.

Inspect the private zone configuration:

```bash
gcloud dns managed-zones describe ZONE_NAME
```

Verify:

* Visibility.
* Authorized networks.
* DNS records.
* Forwarding configuration.
* Network connectivity.

Cloud DNS peering enables DNS resolution across supported network relationships. It does not establish IP connectivity between VPC networks.

# 🗁 DNS Record Problems

Inspect record sets:

```bash
gcloud dns record-sets list \
  --zone=ZONE_NAME
```

Check:

* Record name.
* Record type.
* Record data.
* TTL.
* Record-set existence.
* DNS delegation.
* DNSSEC configuration where applicable.

Common DNS record types:

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Canonical name |
| MX | Mail exchange |
| TXT | Text information |
| NS | Nameserver |
| SRV | Service location |
| PTR | Reverse DNS |

DNSSEC authenticates DNS data. It does not encrypt DNS queries.

# 🗁 Load Balancer Troubleshooting

Google Cloud load balancers distribute traffic across configured backends.

A load balancer can fail even when its frontend address is reachable.

Common causes include:

* Unhealthy backend instances.
* Incorrect backend service configuration.
* Firewall restrictions.
* Health-check failures.
* Incorrect forwarding rule.
* URL map problems.
* Backend capacity issues.
* TLS certificate problems.
* Incorrect application port.

Inspect forwarding rules:

```bash
gcloud compute forwarding-rules list
```

Inspect backend services:

```bash
gcloud compute backend-services list
```

Inspect backend service configuration:

```bash
gcloud compute backend-services describe BACKEND_SERVICE \
  --global
```

For a regional backend service, use the appropriate regional command and location.

Inspect health status:

```bash
gcloud compute backend-services get-health BACKEND_SERVICE \
  --global
```

The command scope must match the backend service configuration.

# 🗁 Unhealthy Backend Problems

A backend can be unhealthy because:

* The application is not running.
* The configured port is incorrect.
* The health-check path is incorrect.
* Firewall rules block health-check probes.
* The application returns an unexpected response.
* The VM is overloaded.
* Startup scripts failed.
* Backend configuration is incorrect.

Inspect application ports:

```bash
sudo ss -tulnp
```

Test the health endpoint locally:

```bash
curl -I http://localhost:8080/health
```

Inspect application logs:

```bash
sudo journalctl -u APPLICATION_SERVICE
```

Check the health-check protocol, port, request path, and expected response.

Do not assume that every Google Cloud load balancer uses the same health-check firewall source ranges. Verify the requirements for the specific load balancer architecture.

# 🗁 Load Balancer Routing Problems

Application Load Balancers use components such as:

* Forwarding rules.
* Target proxies.
* URL maps.
* Backend services.
* Backend instance groups or other supported backends.
* Health checks.

Troubleshoot the request path:

1. Verify the frontend IP and port.
2. Check the forwarding rule.
3. Verify the target proxy.
4. Inspect the URL map.
5. Verify the backend service.
6. Inspect backend health.
7. Test the application directly.
8. Review firewall and routing configuration.

A valid frontend connection does not guarantee that the URL map or backend configuration is correct.

# 🗁 TLS and HTTPS Problems

HTTPS connectivity can fail because of:

* Expired certificates.
* Incorrect certificate configuration.
* Domain mismatch.
* Incomplete certificate chain.
* Incorrect target HTTPS proxy.
* DNS pointing to an unexpected endpoint.
* TLS protocol or cipher incompatibility.

Inspect a certificate from a client:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Inspect certificate details:

```bash
echo | openssl s_client \
  -connect example.com:443 \
  -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates -subject -issuer
```

Verify:

* Certificate validity period.
* Subject alternative names.
* Certificate attachment.
* DNS configuration.
* Frontend port configuration.
* Certificate provisioning status.

# 🗁 Cloud VPN Troubleshooting

Cloud VPN provides IPsec-based connectivity between Google Cloud and external networks.

Common problems include:

* VPN tunnel down.
* Incorrect shared secret.
* IKE negotiation failures.
* Routing problems.
* BGP session failures.
* Overlapping IP ranges.
* Firewall restrictions.
* Incorrect remote gateway configuration.

List VPN tunnels:

```bash
gcloud compute vpn-tunnels list
```

Inspect a VPN tunnel:

```bash
gcloud compute vpn-tunnels describe TUNNEL_NAME \
  --region=REGION
```

Inspect Cloud Routers:

```bash
gcloud compute routers list
```

Verify:

* Tunnel status.
* Gateway configuration.
* Shared secret.
* IKE configuration.
* Remote peer address.
* Traffic selectors where applicable.
* BGP configuration.
* Route advertisements.
* Firewall rules.

# 🗁 HA VPN Troubleshooting

HA VPN provides highly available IPsec connectivity.

A typical HA VPN deployment uses:

* An HA VPN gateway.
* Two interfaces.
* Two VPN tunnels.
* A Cloud Router.
* BGP sessions.
* A compatible peer gateway configuration.

Inspect the HA VPN gateway:

```bash
gcloud compute vpn-gateways list \
  --region=REGION
```

Inspect tunnel status:

```bash
gcloud compute vpn-tunnels list \
  --filter="region:REGION"
```

Inspect BGP sessions:

```bash
gcloud compute routers get-status ROUTER_NAME \
  --region=REGION
```

Investigate:

* Both tunnel states.
* BGP peer status.
* Advertised routes.
* Learned routes.
* Peer gateway configuration.
* Remote firewall policies.
* Address-range overlap.

A VPN tunnel being established does not guarantee that application traffic can pass. Routing and firewall policies must also permit the traffic.

# 🗁 Cloud Interconnect Troubleshooting

Cloud Interconnect provides dedicated or partner connectivity between an external network and Google Cloud.

Common problems include:

* VLAN attachment issues.
* BGP session failures.
* Incorrect peer configuration.
* Route advertisement problems.
* Capacity limitations.
* Physical connectivity problems.
* MTU mismatch.

Inspect VLAN attachments:

```bash
gcloud compute interconnects attachments list
```

Inspect an attachment:

```bash
gcloud compute interconnects attachments describe ATTACHMENT_NAME \
  --region=REGION
```

Inspect Cloud Router status:

```bash
gcloud compute routers get-status ROUTER_NAME \
  --region=REGION
```

Verify:

* Attachment state.
* VLAN ID.
* BGP peer configuration.
* Peer ASN.
* Advertised prefixes.
* Learned prefixes.
* MTU.
* Remote network routing.

# 🗁 VPC Peering Troubleshooting

VPC Network Peering connects supported VPC networks using internal IP connectivity.

Common problems include:

* Peering not established.
* Overlapping IP ranges.
* Missing imported routes.
* Missing exported routes.
* Firewall restrictions.
* Incorrect route exchange configuration.

List peerings:

```bash
gcloud compute networks peerings list \
  --network=NETWORK_NAME
```

Inspect the network:

```bash
gcloud compute networks describe NETWORK_NAME
```

Verify:

* Both sides have configured peering.
* Peering status is active.
* IP ranges do not overlap.
* Required custom routes are exported and imported.
* Firewall policies permit the traffic.

VPC Network Peering is not transitive. A VM in one peered VPC cannot automatically use another VPC as a transit network to reach a third network.

# 🗁 Shared VPC Troubleshooting

Shared VPC allows service projects to use networking resources from a host project.

Common problems include:

* Service project not associated correctly.
* Missing Shared VPC permissions.
* Incorrect subnet access.
* IAM restrictions.
* Network resource ownership confusion.

Verify:

* Host project configuration.
* Service project association.
* Shared VPC administrator permissions.
* Subnet-level permissions.
* VM network interface configuration.
* Firewall rules in the host project.

Shared VPC networking resources are managed from the host project, while workloads can run in service projects.

# 🗁 MTU and Fragmentation Problems

Maximum Transmission Unit (MTU) defines the maximum packet size supported by a network path without fragmentation.

MTU problems can cause:

* Intermittent application failures.
* Slow large transfers.
* VPN connectivity problems.
* TLS handshake issues.
* Failed connections involving large packets.

Inspect interface MTU:

```bash
ip link show
```

Test path MTU using a suitable packet size:

```bash
ping -M do -s 1400 -c 4 DESTINATION_IP
```

The supported command options can vary by operating system.

Possible solutions:

* Verify VPC and guest interface MTU configuration.
* Check VPN and hybrid network MTU requirements.
* Investigate packet fragmentation.
* Adjust application or network settings when necessary.

# 🗁 Packet Loss and Latency Problems

Network performance problems can originate from:

* Congested applications.
* High VM CPU utilization.
* Network path issues.
* Packet drops.
* Incorrect MTU.
* Overloaded backend services.
* External network conditions.
* Geographic distance.

Test latency:

```bash
ping -c 10 DESTINATION_IP
```

Inspect route path:

```bash
traceroute DESTINATION_IP
```

For TCP-specific connectivity:

```bash
nc -vz DESTINATION_IP 443
```

For deeper packet analysis:

```bash
sudo tcpdump -ni any host DESTINATION_IP
```

Investigate:

* Round-trip time.
* Packet loss.
* Retransmissions.
* Connection resets.
* TCP handshake failures.
* Application response time.

A missing response to ICMP does not necessarily indicate that TCP connectivity is unavailable.

# 🗁 Network Intelligence Center

Network Intelligence Center provides tools for analyzing and monitoring Google Cloud networking.

Useful capabilities include:

* Connectivity Tests.
* Network Analyzer.
* Performance Dashboard.
* Firewall Insights.
* Network topology visualization.

These tools help identify configuration problems, connectivity failures, and network performance issues.

# 🗁 Connectivity Tests

Connectivity Tests can analyze network reachability between supported Google Cloud endpoints and other supported destinations.

It helps investigate:

* Firewall blocks.
* Route problems.
* Incorrect network configuration.
* Unsupported connectivity paths.
* Reachability between resources.

Open:

<https://console.cloud.google.com/net-intelligence/connectivity/tests>

A test can analyze a configured network path and identify potential blocking configurations.

The result is a diagnostic analysis, not a guarantee that an application is healthy or that every dynamic runtime condition is represented.

# 🗁 Network Analyzer

Network Analyzer examines network configuration and identifies potential issues.

It can help identify:

* Network connectivity problems.
* Incorrect routing.
* Firewall configuration issues.
* Load balancing problems.
* Subnet configuration problems.
* Hybrid connectivity issues.

Open:

<https://console.cloud.google.com/net-intelligence/analyzer>

Use its findings to identify configuration problems and prioritize corrective actions.

# 🗁 VPC Flow Logs

VPC Flow Logs provide visibility into network traffic associated with supported VPC resources.

They can help investigate:

* Traffic patterns.
* Source and destination addresses.
* Protocols.
* Ports.
* Traffic volume.
* Network communication behavior.

Enable flow logs on a subnet:

```bash
gcloud compute networks subnets update SUBNET_NAME \
  --region=REGION \
  --enable-flow-logs
```

Inspect subnet configuration:

```bash
gcloud compute networks subnets describe SUBNET_NAME \
  --region=REGION
```

VPC Flow Logs are sampled and aggregated telemetry. They are not a complete packet capture and should not be treated as a definitive record of every individual packet.

# 🗁 VPC Flow Logs Querying

Open Cloud Logging:

<https://console.cloud.google.com/logs>

Example query:

```text
log_id("compute.googleapis.com/vpc_flows")
```

Filter by source IP:

```text
log_id("compute.googleapis.com/vpc_flows")
jsonPayload.connection.src_ip = "10.10.0.5"
```

Filter by destination IP:

```text
log_id("compute.googleapis.com/vpc_flows")
jsonPayload.connection.dest_ip = "10.20.0.5"
```

Filter by destination port:

```text
log_id("compute.googleapis.com/vpc_flows")
jsonPayload.connection.dest_port = 443
```

The exact available fields depend on the log entry format and configuration.

# 🗁 Firewall Rules Logging

Firewall Rules Logging can provide information about traffic matching configured firewall rules.

It helps investigate:

* Whether traffic matched a logged firewall rule.
* Source and destination information.
* Protocol and port.
* Allowed or denied traffic.
* Connection patterns.

Enable logging on an existing rule:

```bash
gcloud compute firewall-rules update RULE_NAME \
  --enable-logging
```

Inspect the rule:

```bash
gcloud compute firewall-rules describe RULE_NAME
```

Example Cloud Logging query:

```text
log_id("compute.googleapis.com/firewall")
```

Firewall logging must be enabled for the applicable rule. It does not provide a complete packet capture.

# 🗁 Troubleshooting with Google Cloud CLI

Useful networking commands:

| Command | Purpose |
|---|---|
| `gcloud compute networks list` | Lists VPC networks |
| `gcloud compute networks describe` | Inspects VPC configuration |
| `gcloud compute networks subnets list` | Lists subnets |
| `gcloud compute routes list` | Lists routes |
| `gcloud compute firewall-rules list` | Lists VPC firewall rules |
| `gcloud compute routers list` | Lists Cloud Routers |
| `gcloud compute routers nats list` | Lists Cloud NAT configurations |
| `gcloud compute vpn-tunnels list` | Lists VPN tunnels |
| `gcloud compute forwarding-rules list` | Lists forwarding rules |
| `gcloud compute backend-services list` | Lists backend services |
| `gcloud dns managed-zones list` | Lists Cloud DNS zones |
| `gcloud compute networks peerings list` | Lists VPC peerings |

For detailed command help:

```bash
gcloud compute --help
```

For networking commands:

```bash
gcloud compute networks --help
```

# 🗁 Systematic Networking Troubleshooting Workflow

Follow the traffic path from source to destination.

```mermaid
flowchart TD
    A["Connectivity Failure"] --> B["Identify Source and Destination"]
    B --> C["Check IP Addressing"]
    C --> D["Check DNS Resolution"]
    D --> E["Inspect Routes"]
    E --> F["Inspect Firewall Policies"]
    F --> G["Check Network Connectivity"]
    G --> H{"Can Destination Be Reached?"}
    H -->|No| I["Inspect NAT, VPN or Peering"]
    H -->|Yes| J["Check Destination Port"]
    I --> K["Inspect Flow Logs and Connectivity Tests"]
    J --> L{"Is Application Responding?"}
    L -->|No| M["Inspect Service and Guest Firewall"]
    L -->|Yes| N["Inspect Application Performance"]
    K --> O["Apply Corrective Action"]
    M --> O
    N --> O
    O --> P["Verify Connectivity"]
    P --> Q["Document Root Cause"]
```

# 🗁 Practical Lab: Troubleshoot VPC Connectivity

**Requirements**

* Google Cloud project.
* Google Cloud CLI.
* Compute Engine API enabled.
* Permission to create networks, subnets, firewall rules, and VM instances.

**Step 1: Configure the project**

```bash
gcloud config set project PROJECT_ID
```

**Step 2: Create a VPC network**

```bash
gcloud compute networks create troubleshooting-vpc \
  --subnet-mode=custom
```

**Step 3: Create a subnet**

```bash
gcloud compute networks subnets create troubleshooting-subnet \
  --network=troubleshooting-vpc \
  --region=us-central1 \
  --range=10.10.0.0/24
```

**Step 4: Create an SSH firewall rule**

```bash
gcloud compute firewall-rules create allow-ssh-lab \
  --network=troubleshooting-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=YOUR_PUBLIC_IP/32
```

Replace `YOUR_PUBLIC_IP` with your trusted public IP address.

**Step 5: Create an internal application firewall rule**

```bash
gcloud compute firewall-rules create allow-internal-app \
  --network=troubleshooting-vpc \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:8080,icmp \
  --source-ranges=10.10.0.0/24 \
  --target-tags=app-server
```

**Step 6: Create two VM instances**

```bash
gcloud compute instances create vm-server-1 vm-server-2 \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --subnet=troubleshooting-subnet \
  --no-address \
  --tags=app-server \
  --image-family=debian-12 \
  --image-project=debian-cloud
```

**Step 7: Inspect network interfaces**

```bash
gcloud compute instances list \
  --format="table(name,networkInterfaces[0].networkIP)"
```

**Step 8: Connect using IAP**

```bash
gcloud compute ssh vm-server-1 \
  --zone=us-central1-a \
  --tunnel-through-iap
```

For this step, configure the required IAP IAM permissions and an appropriate firewall rule permitting TCP port 22 from the IAP TCP forwarding range.

**Step 9: Test internal connectivity**

From the first VM:

```bash
ping -c 4 INTERNAL_IP_OF_VM_2
```

**Step 10: Test application connectivity**

On the second VM, start a temporary HTTP server:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

From the first VM:

```bash
curl http://INTERNAL_IP_OF_VM_2:8080
```

**Step 11: Introduce a firewall failure**

Create a higher-priority deny rule:

```bash
gcloud compute firewall-rules create deny-app-lab \
  --network=troubleshooting-vpc \
  --direction=INGRESS \
  --priority=900 \
  --action=DENY \
  --rules=tcp:8080 \
  --source-ranges=10.10.0.0/24 \
  --target-tags=app-server
```

Repeat the application connectivity test.

The connection should now be blocked by the higher-priority deny rule.

**Step 12: Diagnose the problem**

Inspect firewall rules:

```bash
gcloud compute firewall-rules list \
  --filter="network:troubleshooting-vpc"
```

Review priorities, actions, source ranges, and target tags.

**Step 13: Remove the test deny rule**

```bash
gcloud compute firewall-rules delete deny-app-lab
```

**Step 14: Verify recovery**

Repeat:

```bash
curl http://INTERNAL_IP_OF_VM_2:8080
```

**Step 15: Clean up**

Delete the VMs:

```bash
gcloud compute instances delete vm-server-1 vm-server-2 \
  --zone=us-central1-a
```

Delete the firewall rules:

```bash
gcloud compute firewall-rules delete \
  allow-ssh-lab \
  allow-internal-app
```

Delete the subnet:

```bash
gcloud compute networks subnets delete troubleshooting-subnet \
  --region=us-central1
```

Delete the VPC:

```bash
gcloud compute networks delete troubleshooting-vpc
```

# 🗁 Networking Troubleshooting Best Practices

* Identify the exact source and destination before changing network resources.
* Follow the traffic path systematically.
* Verify IP addressing and subnet configuration.
* Inspect routes before modifying firewall rules.
* Review all applicable firewall policies.
* Use least-privilege firewall rules.
* Avoid opening unnecessary ports to the internet.
* Use Cloud NAT for appropriate private outbound connectivity.
* Prefer private connectivity where practical.
* Validate DNS independently from IP connectivity.
* Inspect backend health when troubleshooting load balancers.
* Verify BGP routes and tunnel status for hybrid connectivity.
* Use Connectivity Tests and Network Analyzer.
* Enable VPC Flow Logs where operationally useful.
* Enable firewall logging for relevant security investigations.
* Monitor network latency, packet loss, and traffic patterns.
* Test application ports instead of relying only on ping.
* Document network changes and root causes.
* Use infrastructure as code for repeatable network configurations.

# 🗁 Knowledge Check

1. What is the difference between a global VPC network and a regional subnet?
2. How can you inspect VPC network configuration?
3. What causes overlapping IP range problems?
4. How can you test connectivity between two VM instances?
5. What is the difference between ingress and egress firewall rules?
6. How does firewall priority affect traffic evaluation?
7. What are hierarchical firewall policies?
8. Why can a VM fail to access the internet without an external IP address?
9. What is the purpose of Cloud NAT?
10. How can Cloud NAT port exhaustion affect applications?
11. What is Private Google Access?
12. How can you troubleshoot DNS resolution failures?
13. What is the difference between public and private Cloud DNS zones?
14. Why does Cloud DNS peering not provide IP connectivity?
15. What causes unhealthy load balancer backends?
16. How can you inspect backend health?
17. What is the purpose of a Cloud VPN tunnel?
18. What is the role of Cloud Router and BGP?
19. Why does an established VPN tunnel not guarantee application connectivity?
20. What is the purpose of VPC Network Peering?
21. Why is VPC Network Peering not transitive?
22. What is Shared VPC?
23. How can MTU problems affect network traffic?
24. What is the purpose of VPC Flow Logs?
25. How does Connectivity Tests help diagnose networking problems?
26. What is Network Analyzer?
27. How can firewall logging help investigate blocked traffic?
28. Why should packet-level and application-level diagnostics be used together?

# 🗁 Official Documentation

* [Google Cloud Networking](https://cloud.google.com/vpc/docs)
* [VPC Networks](https://cloud.google.com/vpc/docs/vpc)
* [VPC Subnets](https://cloud.google.com/vpc/docs/subnets)
* [VPC Firewall Rules](https://cloud.google.com/firewall/docs/firewalls)
* [Hierarchical Firewall Policies](https://cloud.google.com/firewall/docs/firewall-policies)
* [VPC Routes](https://cloud.google.com/vpc/docs/routes)
* [Cloud NAT](https://cloud.google.com/nat/docs/overview)
* [Private Google Access](https://cloud.google.com/vpc/docs/private-google-access)
* [Cloud DNS](https://cloud.google.com/dns/docs)
* [Cloud Load Balancing](https://cloud.google.com/load-balancing/docs)
* [Cloud VPN](https://cloud.google.com/network-connectivity/docs/vpn)
* [Cloud Interconnect](https://cloud.google.com/network-connectivity/docs/interconnect)
* [VPC Network Peering](https://cloud.google.com/vpc/docs/vpc-peering)
* [Shared VPC](https://cloud.google.com/vpc/docs/shared-vpc)
* [VPC Flow Logs](https://cloud.google.com/vpc/docs/flow-logs)
* [Connectivity Tests](https://cloud.google.com/network-intelligence-center/docs/connectivity-tests)
* [Network Analyzer](https://cloud.google.com/network-intelligence-center/docs/network-analyzer)
* [Firewall Rules Logging](https://cloud.google.com/firewall/docs/vpc-firewall-rules-logging)
