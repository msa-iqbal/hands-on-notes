# AWS Networking Troubleshooting

AWS networking troubleshooting is the process of identifying and resolving connectivity, routing, DNS, firewall, and network security problems affecting resources hosted on Amazon Web Services.

AWS networking connects cloud resources through services and components such as Amazon VPC, subnets, route tables, Internet Gateways, NAT Gateways, VPC endpoints, security groups, network ACLs, Elastic IP addresses, and Route 53.

A structured troubleshooting approach helps isolate whether a connectivity problem originates from the application, operating system, network configuration, security controls, DNS, or AWS infrastructure.

# 🗁 AWS Networking Fundamentals

### 🖆 Common AWS Networking Components

| Component | Purpose |
|---|---|
| Amazon VPC | Provides an isolated virtual network |
| Subnet | Divides a VPC into network segments |
| Route Table | Controls network traffic routing |
| Internet Gateway | Enables internet connectivity for public subnets |
| NAT Gateway | Allows private subnet resources to initiate outbound internet connections |
| Security Group | Provides stateful instance and resource-level filtering |
| Network ACL | Provides stateless subnet-level traffic filtering |
| Elastic IP | Provides a static public IPv4 address |
| VPC Peering | Connects two VPCs privately |
| Transit Gateway | Connects multiple VPCs and networks |
| VPC Endpoint | Provides private connectivity to supported AWS services |
| Route 53 | Provides DNS and domain name management |
| Network Firewall | Provides managed network traffic inspection and filtering |
| VPN Gateway | Connects external networks to AWS through VPN |
| Direct Connect | Provides dedicated network connectivity to AWS |

### 🖆 AWS Network Troubleshooting Methodology

Use a layered troubleshooting approach instead of changing multiple network settings simultaneously.

```mermaid
flowchart TD
    A["Identify Connectivity Problem"]
    B["Identify Source and Destination"]
    C["Check DNS Resolution"]
    D["Check IP Address and Subnet"]
    E["Inspect Route Tables"]
    F["Inspect Security Groups"]
    G["Inspect Network ACLs"]
    H["Check Gateways and Endpoints"]
    I["Inspect Operating System Firewall"]
    J["Review VPC Flow Logs"]
    K["Identify Root Cause"]
    L["Apply Corrective Action"]
    M["Verify Connectivity"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L --> M
```

### 🖆 Collect Network Troubleshooting Information

Before troubleshooting, identify:

* AWS account ID.
* AWS Region.
* VPC ID.
* Subnet ID.
* Instance ID.
* Source IP address.
* Destination IP address or hostname.
* Source and destination ports.
* Network protocol.
* Route table associations.
* Security group rules.
* Network ACL rules.
* Internet Gateway or NAT Gateway configuration.
* VPC endpoint configuration.
* DNS resolver configuration.
* Relevant VPC Flow Logs.

# 🗁 VPC Connectivity Problems

Amazon VPC provides a logically isolated virtual network for AWS resources.

Connectivity problems can occur because of incorrect CIDR ranges, subnet configuration, route tables, network associations, or overlapping IP address ranges.

### 🖆 Inspect VPC Configuration

List VPCs:

```bash
aws ec2 describe-vpcs
```

Inspect a specific VPC:

```bash
aws ec2 describe-vpcs \
  --vpc-ids vpc-0123456789abcdef0
```

Display VPC CIDR information:

```bash
aws ec2 describe-vpcs \
  --vpc-ids vpc-0123456789abcdef0 \
  --query "Vpcs[].{VpcId:VpcId,Cidr:CidrBlock,State:State}"
```

### 🖆 Inspect Subnets

List subnets:

```bash
aws ec2 describe-subnets
```

Inspect subnets belonging to a VPC:

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

Display subnet information:

```bash
aws ec2 describe-subnets \
  --query "Subnets[].{SubnetId:SubnetId,VpcId:VpcId,Cidr:CidrBlock,AZ:AvailabilityZone,AvailableIPs:AvailableIpAddressCount}"
```

### 🖆 Common VPC Problems

| Problem | Possible Cause |
|---|---|
| Instance cannot communicate with another instance | Routing or security configuration |
| Subnet cannot access the internet | Missing route or gateway |
| Resource cannot communicate across VPCs | Missing peering or transit routing |
| IP address assignment fails | Subnet address exhaustion |
| VPC peering does not work | Missing routes or overlapping CIDRs |
| Private resource cannot access AWS services | Missing or incorrect VPC endpoint |

### 🖆 Check CIDR Overlapping

Overlapping CIDR ranges can prevent or complicate VPC connectivity.

Example:

```text
VPC A: 10.0.0.0/16
VPC B: 10.0.0.0/16
```

These VPCs have overlapping address ranges.

VPC peering does not support communication between VPCs with overlapping IPv4 or IPv6 CIDR blocks.

Plan network address ranges before creating VPCs, especially when designing multi-account or multi-region architectures.

# 🗁 Route Table and Routing Problems

Route tables determine where network traffic is directed.

An incorrect or missing route is a common reason that AWS resources cannot communicate with other networks.

### 🖆 Inspect Route Tables

List route tables:

```bash
aws ec2 describe-route-tables
```

Inspect a specific route table:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-0123456789abcdef0
```

Inspect routes:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-0123456789abcdef0 \
  --query "RouteTables[].Routes"
```

### 🖆 Understand Route Table Destinations

| Destination | Target | Purpose |
|---|---|---|
| VPC CIDR | local | Internal VPC communication |
| `0.0.0.0/0` | Internet Gateway | IPv4 internet routing |
| `0.0.0.0/0` | NAT Gateway | Outbound IPv4 internet access |
| Specific CIDR | Peering connection | VPC-to-VPC routing |
| Specific CIDR | Transit Gateway | Network routing through TGW |
| Specific prefix list | VPC endpoint | Private service access |

### 🖆 Troubleshoot Missing Routes

Check the route table associated with the source subnet.

Verify:

* The destination CIDR is correct.
* The route target exists.
* The route is active.
* The subnet uses the expected route table.
* Return traffic has a valid route.
* More-specific routes do not direct traffic elsewhere.

### 🖆 Inspect Subnet Route Table Associations

```bash
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=subnet-0123456789abcdef0
```

If no explicit association exists, the subnet uses the VPC's main route table.

### 🖆 Understand Longest Prefix Matching

AWS routing uses longest prefix matching when multiple routes match a destination.

For example:

```text
10.0.0.0/16
10.0.1.0/24
0.0.0.0/0
```

Traffic destined for `10.0.1.25` uses the `/24` route when that route is applicable.

### 🖆 Route Table Troubleshooting Flow

```mermaid
flowchart TD
    A["Connectivity Failure"]
    B["Inspect Source Subnet"]
    C["Identify Associated Route Table"]
    D["Check Destination Route"]
    E["Verify Route Target"]
    F["Check Return Route"]
    G["Correct Route Configuration"]
    H["Retest Connectivity"]

    A --> B --> C --> D --> E --> F --> G --> H
```

# 🗁 Internet Gateway Problems

An Internet Gateway enables communication between a VPC and the public internet when the relevant routing and resource configurations are correct.

Attaching an Internet Gateway to a VPC alone does not make every subnet public.

### 🖆 Inspect Internet Gateways

List Internet Gateways:

```bash
aws ec2 describe-internet-gateways
```

Inspect a specific Internet Gateway:

```bash
aws ec2 describe-internet-gateways \
  --internet-gateway-ids igw-0123456789abcdef0
```

### 🖆 Common Internet Gateway Problems

* Internet Gateway is not attached to the VPC.
* Public subnet lacks a default route.
* Instance does not have a public IPv4 address or Elastic IP.
* Security group blocks the required traffic.
* Network ACL blocks traffic.
* Operating system firewall blocks traffic.
* DNS resolution is incorrect.

### 🖆 Verify Internet Gateway Attachment

The Internet Gateway must be attached to the correct VPC.

Example attachment:

```bash
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-0123456789abcdef0 \
  --vpc-id vpc-0123456789abcdef0
```

Only execute attachment commands when the gateway is not already attached.

### 🖆 Verify Public Subnet Routing

A typical public subnet route table contains:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-0123456789abcdef0
```

For IPv6 internet routing, a route to `::/0` through the Internet Gateway may also be required.

### 🖆 Public Subnet Connectivity Architecture

```mermaid
flowchart TD
    I["Internet"]
    IGW["Internet Gateway"]
    RT["Public Route Table"]
    S["Public Subnet"]
    EC2["EC2 Instance with Public IP"]

    I <--> IGW
    IGW <--> RT
    RT <--> S
    S <--> EC2
```

### 🖆 Test Internet Connectivity from EC2

Check the public IP:

```bash
curl -4 https://checkip.amazonaws.com
```

Test DNS resolution:

```bash
nslookup example.com
```

Test HTTPS connectivity:

```bash
curl -I https://example.com
```

A successful public IP check does not independently verify inbound connectivity. Test the specific application port separately.

# 🗁 NAT Gateway Problems

A NAT Gateway allows resources in private subnets to initiate outbound connections to external IPv4 destinations without accepting unsolicited inbound internet connections.

### 🖆 Common NAT Gateway Problems

* NAT Gateway is not available.
* NAT Gateway is deployed in the wrong subnet.
* NAT Gateway subnet lacks an Internet Gateway route.
* Private route table lacks a NAT Gateway route.
* NAT Gateway has no Elastic IP.
* Network ACL blocks traffic.
* DNS resolution fails.
* NAT Gateway is experiencing port allocation or connection-capacity issues.

### 🖆 Inspect NAT Gateways

```bash
aws ec2 describe-nat-gateways
```

Inspect a specific NAT Gateway:

```bash
aws ec2 describe-nat-gateways \
  --nat-gateway-ids nat-0123456789abcdef0
```

Check its state and addresses:

```bash
aws ec2 describe-nat-gateways \
  --nat-gateway-ids nat-0123456789abcdef0 \
  --query "NatGateways[].{State:State,Subnet:SubnetId,Addresses:NatGatewayAddresses}"
```

### 🖆 Verify Private Subnet Route

A private subnet typically has:

```text
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         nat-0123456789abcdef0
```

The NAT Gateway must be placed in a subnet that can reach the internet through an Internet Gateway.

### 🖆 NAT Gateway Architecture

```mermaid
flowchart TD
    EC2["Private EC2 Instance"]
    PRIVATE["Private Subnet"]
    PRT["Private Route Table"]
    NAT["NAT Gateway"]
    PUBLIC["Public Subnet"]
    PUBRT["Public Route Table"]
    IGW["Internet Gateway"]
    INTERNET["Internet"]

    EC2 --> PRIVATE
    PRIVATE --> PRT
    PRT --> NAT
    NAT --> PUBLIC
    PUBLIC --> PUBRT
    PUBRT --> IGW
    IGW --> INTERNET
```

### 🖆 NAT Gateway Troubleshooting Checklist

* Confirm the NAT Gateway state is `available`.
* Verify the NAT Gateway subnet.
* Confirm the NAT Gateway has an Elastic IP for public NAT.
* Verify the public subnet route table.
* Verify the private subnet route table.
* Check security groups and network ACLs.
* Inspect VPC Flow Logs.
* Check NAT Gateway CloudWatch metrics.

### 🖆 NAT Gateway Metrics

Useful CloudWatch metrics include:

* `ActiveConnectionCount`
* `ConnectionAttemptCount`
* `ConnectionEstablishedCount`
* `ErrorPortAllocation`
* `PacketsDropCount`
* `BytesOutToDestination`
* `BytesInFromDestination`

A high `ErrorPortAllocation` value can indicate that the NAT Gateway cannot allocate source ports for additional connections.

# 🗁 Security Group Problems

Security groups act as stateful virtual firewalls for supported AWS resources.

They control inbound and outbound traffic through allow rules.

### 🖆 Common Security Group Problems

* Required inbound port is not allowed.
* Required outbound traffic is blocked.
* Source security group reference is incorrect.
* Source CIDR is incorrect.
* Wrong protocol is configured.
* Instance is associated with an unexpected security group.

### 🖆 Inspect Security Groups

```bash
aws ec2 describe-security-groups
```

Inspect a specific security group:

```bash
aws ec2 describe-security-groups \
  --group-ids sg-0123456789abcdef0
```

Display inbound and outbound rules:

```bash
aws ec2 describe-security-groups \
  --group-ids sg-0123456789abcdef0 \
  --query "SecurityGroups[].{Inbound:IpPermissions,Outbound:IpPermissionsEgress}"
```

### 🖆 Common Security Group Ports

| Service | Protocol | Port |
|---|---|---|
| SSH | TCP | 22 |
| HTTP | TCP | 80 |
| HTTPS | TCP | 443 |
| RDP | TCP | 3389 |
| DNS | TCP/UDP | 53 |
| PostgreSQL | TCP | 5432 |
| MySQL | TCP | 3306 |
| Redis | TCP | 6379 |
| MongoDB | TCP | 27017 |

### 🖆 Example Security Group Rules

Example inbound rules for a web server:

```text
Type       Protocol    Port    Source
HTTP       TCP         80      0.0.0.0/0
HTTPS      TCP         443     0.0.0.0/0
SSH        TCP         22      Administrator CIDR
```

Avoid exposing administrative ports to unrestricted internet sources.

### 🖆 Understand Stateful Behavior

Security groups are stateful.

If an inbound connection is allowed, response traffic for that connection is automatically allowed, even if there is no corresponding outbound rule specifically allowing the response.

The same principle applies to outbound-initiated connections and their response traffic.

### 🖆 Security Group Troubleshooting Flow

```mermaid
flowchart TD
    A["Connection Failure"]
    B["Identify Resource Security Groups"]
    C["Inspect Inbound Rules"]
    D["Inspect Outbound Rules"]
    E["Verify Protocol and Port"]
    F["Verify Source or Destination"]
    G["Check Security Group References"]
    H["Correct Rules"]
    I["Retest Connection"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

# 🗁 Network ACL Problems

Network Access Control Lists provide stateless traffic filtering at the subnet level.

Unlike security groups, network ACLs require appropriate rules for both directions of communication.

### 🖆 Common Network ACL Problems

* Inbound traffic is denied.
* Outbound response traffic is denied.
* Ephemeral ports are not allowed.
* Rule ordering causes unexpected behavior.
* Wrong subnet is associated with the ACL.
* Custom ACL lacks required allow rules.

### 🖆 Inspect Network ACLs

```bash
aws ec2 describe-network-acls
```

Inspect ACLs associated with a subnet:

```bash
aws ec2 describe-network-acls \
  --filters Name=association.subnet-id,Values=subnet-0123456789abcdef0
```

### 🖆 Understand Network ACL Rules

Network ACL rules are evaluated in ascending rule-number order.

The first matching rule determines the result.

Example:

```text
Rule    Type       Protocol    Port Range    Source        Action
100     HTTP       TCP         80            0.0.0.0/0     ALLOW
110     HTTPS      TCP         443           0.0.0.0/0     ALLOW
120     SSH        TCP         22            Admin CIDR    ALLOW
*       ALL        ALL         ALL           0.0.0.0/0     DENY
```

### 🖆 Understand Ephemeral Ports

When an instance initiates a connection, the operating system selects a temporary source port.

A stateless network ACL must allow the corresponding return traffic.

For example, an outbound HTTPS request uses destination TCP port 443, while its response returns to the client's ephemeral source port.

The appropriate ephemeral port range depends on the client operating system and network behavior. A commonly used range for modern Linux systems is `32768-60999`; other operating systems may use different ranges.

### 🖆 Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Scope | Resource or network interface | Subnet |
| State | Stateful | Stateless |
| Rules | Allow rules | Allow and deny rules |
| Evaluation | All applicable rules | Lowest numbered matching rule |
| Return traffic | Automatically allowed for tracked connections | Must be explicitly allowed |
| Default behavior | Deny inbound, allow outbound by default | Default ACL allows traffic |

### 🖆 Network ACL Troubleshooting Flow

```mermaid
flowchart TD
    A["Traffic Blocked"]
    B["Identify Subnet ACL"]
    C["Inspect Inbound Rules"]
    D["Inspect Outbound Rules"]
    E["Check Rule Number Ordering"]
    F["Verify Ephemeral Port Rules"]
    G["Correct ACL Configuration"]
    H["Retest Connectivity"]

    A --> B --> C --> D --> E --> F --> G --> H
```

# 🗁 DNS Resolution Problems

DNS translates hostnames into IP addresses.

AWS networking can use Amazon Route 53, Amazon-provided VPC DNS, Route 53 Resolver, and custom DNS servers.

### 🖆 Common DNS Problems

* DNS hostname resolution is disabled in the VPC.
* DNS resolution is disabled in the VPC configuration.
* Incorrect DNS records.
* Missing private hosted zone association.
* Incorrect Route 53 Resolver rules.
* Custom DNS server is unreachable.
* DNS security controls block requests.
* Cached DNS records contain outdated information.

### 🖆 Check VPC DNS Attributes

Inspect VPC DNS settings:

```bash
aws ec2 describe-vpc-attribute \
  --vpc-id vpc-0123456789abcdef0 \
  --attribute enableDnsSupport
```

Check DNS hostnames:

```bash
aws ec2 describe-vpc-attribute \
  --vpc-id vpc-0123456789abcdef0 \
  --attribute enableDnsHostnames
```

The `enableDnsSupport` attribute controls DNS resolution through Amazon-provided DNS.

The `enableDnsHostnames` attribute controls whether instances with public IPv4 addresses receive public DNS hostnames, subject to VPC configuration requirements.

### 🖆 Test DNS Resolution

Linux:

```bash
nslookup example.com
```

Using `dig`:

```bash
dig example.com
```

Query a specific DNS server:

```bash
dig @8.8.8.8 example.com
```

Windows:

```powershell
nslookup example.com
```

### 🖆 Inspect DNS Configuration on Linux

```bash
cat /etc/resolv.conf
```

Check DNS resolution:

```bash
getent hosts example.com
```

### 🖆 Inspect Route 53 Hosted Zones

```bash
aws route53 list-hosted-zones
```

Inspect records:

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE
```

### 🖆 Private Hosted Zone Troubleshooting

Verify:

* The private hosted zone exists.
* The correct VPC is associated with the zone.
* VPC DNS support is enabled.
* VPC DNS hostnames are configured where required.
* The record name and record type are correct.
* No conflicting Resolver rules override the expected lookup path.

### 🖆 DNS Resolution Architecture

```mermaid
flowchart TD
    A["Application Requests Hostname"]
    B["VPC DNS Resolver"]
    C{"Matching DNS Record?"}
    D["Route 53 Private Hosted Zone"]
    E["Route 53 Public DNS"]
    F["Return IP Address"]
    G["Application Connects to Destination"]

    A --> B --> C
    C -->|Private Record| D
    C -->|Public Record| E
    D --> F
    E --> F
    F --> G
```

# 🗁 Elastic IP and Public IP Problems

An Elastic IP address is a static public IPv4 address that can be associated with supported AWS resources.

Public IP problems commonly occur when addresses are missing, incorrectly associated, or used with an unsuitable routing configuration.

### 🖆 Inspect Elastic IP Addresses

```bash
aws ec2 describe-addresses
```

Inspect a specific allocation:

```bash
aws ec2 describe-addresses \
  --allocation-ids eipalloc-0123456789abcdef0
```

### 🖆 Common Public IP Problems

* Instance does not have a public IPv4 address.
* Elastic IP is not associated with the expected resource.
* Elastic IP is associated with another network interface.
* Subnet routing is incorrect.
* Security group blocks inbound traffic.
* Network ACL blocks traffic.
* Application is not listening on the expected port.

### 🖆 Inspect EC2 Network Interfaces

```bash
aws ec2 describe-network-interfaces \
  --filters Name=attachment.instance-id,Values=i-0123456789abcdef0
```

Inspect private and public IP addresses:

```bash
aws ec2 describe-network-interfaces \
  --filters Name=attachment.instance-id,Values=i-0123456789abcdef0 \
  --query "NetworkInterfaces[].{PrivateIPs:PrivateIpAddresses,PublicIP:Association.PublicIp,Subnet:SubnetId,Groups:Groups}"
```

### 🖆 Verify Public IP Connectivity

From the instance:

```bash
curl -4 https://checkip.amazonaws.com
```

From an external machine, test the intended service:

```bash
nc -vz PUBLIC_IP 443
```

A failed connection can indicate routing, security, operating system firewall, or application-listener problems.

# 🗁 VPC Peering Problems

VPC Peering allows private communication between two VPCs using private IP addresses.

A peering connection does not automatically configure routing or provide transitive routing.

### 🖆 Common VPC Peering Problems

* VPC CIDR blocks overlap.
* Peering connection is not active.
* Routes are missing from one or both VPCs.
* Security groups block the traffic.
* Network ACLs block traffic.
* DNS resolution settings are incorrect.
* Peering connection is established in the wrong account or Region.
* Transitive routing is incorrectly expected.

### 🖆 Inspect VPC Peering Connections

```bash
aws ec2 describe-vpc-peering-connections
```

Inspect a specific connection:

```bash
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids pcx-0123456789abcdef0
```

### 🖆 Verify Peering Connection State

A peering connection must reach the `active` state before it can carry traffic.

Check:

* Requester VPC.
* Accepter VPC.
* Requester account.
* Accepter account.
* Region.
* Connection status.

### 🖆 Configure Peering Routes

Both VPCs require routes to the other VPC's CIDR range.

Example route from VPC A:

```bash
aws ec2 create-route \
  --route-table-id rtb-aaaaaaaaaaaaaaaaa \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id pcx-0123456789abcdef0
```

Example route from VPC B:

```bash
aws ec2 create-route \
  --route-table-id rtb-bbbbbbbbbbbbbbbbb \
  --destination-cidr-block 10.0.0.0/16 \
  --vpc-peering-connection-id pcx-0123456789abcdef0
```

Replace the example IDs and CIDR ranges with the actual network configuration.

### 🖆 VPC Peering Architecture

```mermaid
flowchart LR
    subgraph A["VPC A - 10.0.0.0/16"]
        EC2A["EC2 A"]
        RTA["Route Table A"]
        EC2A --> RTA
    end

    PCX["VPC Peering Connection"]

    subgraph B["VPC B - 10.1.0.0/16"]
        EC2B["EC2 B"]
        RTB["Route Table B"]
        EC2B --> RTB
    end

    RTA <--> PCX
    PCX <--> RTB
```

### 🖆 Understand Non-Transitive Routing

Consider three VPCs:

```text
VPC A <--> VPC B <--> VPC C
```

VPC A cannot automatically communicate with VPC C through VPC B using ordinary VPC peering.

Use Transit Gateway or another supported network architecture when transitive connectivity is required.

# 🗁 Transit Gateway Problems

AWS Transit Gateway acts as a central network hub connecting multiple VPCs and external networks.

It simplifies large-scale network connectivity.

### 🖆 Common Transit Gateway Problems

* Attachment is not available.
* VPC attachment is associated with the wrong route table.
* Transit Gateway route is missing.
* Route propagation is disabled.
* Route table association is incorrect.
* VPC subnet routes are missing.
* Security groups or network ACLs block traffic.
* CIDR ranges overlap in ways that prevent intended routing.

### 🖆 Inspect Transit Gateways

```bash
aws ec2 describe-transit-gateways
```

Inspect attachments:

```bash
aws ec2 describe-transit-gateway-attachments
```

Inspect Transit Gateway route tables:

```bash
aws ec2 describe-transit-gateway-route-tables
```

### 🖆 Inspect Transit Gateway Routes

```bash
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-0123456789abcdef0 \
  --filters Name=state,Values=active
```

### 🖆 Transit Gateway Troubleshooting Checklist

* Verify the Transit Gateway exists.
* Confirm attachment state.
* Check attachment subnet selection.
* Inspect route table association.
* Inspect route propagation.
* Verify destination routes.
* Check VPC route tables.
* Check return routes.
* Inspect security groups and network ACLs.

### 🖆 Transit Gateway Architecture

```mermaid
flowchart TD
    A["VPC A"]
    B["VPC B"]
    C["VPC C"]
    D["Transit Gateway"]
    E["On-Premises Network"]

    A <--> D
    B <--> D
    C <--> D
    E <--> D
```

# 🗁 VPC Endpoint Problems

VPC endpoints provide private connectivity between a VPC and supported AWS services without requiring traffic to traverse the public internet.

### 🖆 Common VPC Endpoint Problems

* Endpoint is not associated with the expected route table.
* Interface endpoint security group blocks traffic.
* Endpoint policy denies access.
* Private DNS is disabled or incorrectly configured.
* DNS resolution points to an unexpected address.
* Service is unavailable in the selected Region.
* IAM or resource policy denies the request.

### 🖆 Inspect VPC Endpoints

```bash
aws ec2 describe-vpc-endpoints
```

Inspect a specific endpoint:

```bash
aws ec2 describe-vpc-endpoints \
  --vpc-endpoint-ids vpce-0123456789abcdef0
```

### 🖆 Gateway Endpoint Troubleshooting

Gateway endpoints are configured through route tables.

Check:

* Endpoint state.
* Associated route tables.
* Endpoint policy.
* Destination service.
* IAM permissions.
* Resource policies.

### 🖆 Interface Endpoint Troubleshooting

Interface endpoints use Elastic Network Interfaces in selected subnets.

Check:

* Endpoint state.
* Subnet availability.
* Endpoint security groups.
* Private DNS configuration.
* DNS resolution.
* Network ACLs.
* Service-specific policies.

### 🖆 Gateway vs Interface Endpoint

| Feature | Gateway Endpoint | Interface Endpoint |
|---|---|---|
| Architecture | Route table | Private network interfaces |
| Uses AWS PrivateLink | No | Yes |
| Security group | Not attached to endpoint | Attached to endpoint ENIs |
| Common services | S3, DynamoDB | Many AWS services |
| DNS configuration | Route-based | DNS-based |
| Pricing | No additional endpoint charge | Endpoint charges apply |

### 🖆 VPC Endpoint Architecture

```mermaid
flowchart TD
    A["Private EC2 Instance"]
    B["Private Subnet"]
    C["VPC Endpoint"]
    D["AWS Service"]

    A --> B --> C --> D
```

# 🗁 Load Balancer Connectivity Problems

Elastic Load Balancing distributes incoming traffic across registered targets.

Connectivity problems can occur because of listener configuration, target health, security groups, health checks, or routing.

### 🖆 Common Load Balancer Problems

* Load balancer is not reachable.
* Target groups have unhealthy targets.
* Listener rules are incorrect.
* Health check path is incorrect.
* Backend application is not listening.
* Security group rules are missing.
* Network ACLs block traffic.
* TLS certificate or protocol configuration is incorrect.
* DNS records point to the wrong load balancer.

### 🖆 Inspect Load Balancers

```bash
aws elbv2 describe-load-balancers
```

Inspect listeners:

```bash
aws elbv2 describe-listeners \
  --load-balancer-arn LOAD_BALANCER_ARN
```

Inspect target groups:

```bash
aws elbv2 describe-target-groups \
  --load-balancer-arn LOAD_BALANCER_ARN
```

### 🖆 Inspect Target Health

```bash
aws elbv2 describe-target-health \
  --target-group-arn TARGET_GROUP_ARN
```

Common target health states include:

* `healthy`
* `initial`
* `unhealthy`
* `unused`
* `draining`
* `unavailable`

### 🖆 Common Health Check Problems

| Problem | Possible Cause |
|---|---|
| Health check timeout | Application response is too slow |
| Connection refused | Application is not listening on the configured port |
| HTTP 404 | Incorrect health check path |
| HTTP 403 | Application or authentication configuration |
| Target unhealthy | Security group or network ACL restriction |
| Target unused | Target is not registered or listener configuration does not use the target group |

### 🖆 Load Balancer Security Group Configuration

For an Application Load Balancer:

* Allow inbound traffic on the listener port.
* Allow outbound traffic to the target port.
* Allow target security groups to accept traffic from the load balancer security group.

The target security group should generally reference the load balancer security group rather than expose application ports broadly.

### 🖆 Load Balancer Architecture

```mermaid
flowchart TD
    U["Client"]
    ALB["Application Load Balancer"]
    TG["Target Group"]
    A["EC2 Application A"]
    B["EC2 Application B"]

    U --> ALB
    ALB --> TG
    TG --> A
    TG --> B
```

# 🗁 VPN Connectivity Problems

AWS Site-to-Site VPN connects an on-premises network to a VPC through encrypted VPN tunnels.

Client VPN provides remote users with secure access to AWS resources and other configured networks.

### 🖆 Common Site-to-Site VPN Problems

* VPN tunnel is down.
* Incorrect pre-shared key.
* Incorrect customer gateway configuration.
* Incorrect routing.
* BGP session failure.
* Firewall blocks VPN traffic.
* Network CIDR overlap.
* Incorrect route propagation.

### 🖆 Inspect VPN Connections

```bash
aws ec2 describe-vpn-connections
```

Inspect VPN tunnel information:

```bash
aws ec2 describe-vpn-connections \
  --vpn-connection-ids vpn-0123456789abcdef0
```

### 🖆 VPN Troubleshooting Checklist

* Verify customer gateway public IP.
* Verify VPN tunnel configuration.
* Check pre-shared keys.
* Inspect tunnel status.
* Check IKE and IPsec settings.
* Verify BGP configuration when using dynamic routing.
* Inspect route propagation.
* Verify on-premises firewall rules.
* Check return routes.

### 🖆 Site-to-Site VPN Architecture

```mermaid
flowchart LR
    A["On-Premises Network"]
    B["Customer Gateway"]
    C["Encrypted VPN Tunnels"]
    D["AWS VPN Gateway"]
    E["Amazon VPC"]

    A --> B --> C --> D --> E
```

# 🗁 Direct Connect Problems

AWS Direct Connect provides dedicated network connectivity between an on-premises environment and AWS.

It is commonly used for hybrid cloud architectures that require predictable network connectivity.

### 🖆 Common Direct Connect Problems

* Physical connection is down.
* Virtual interface is not available.
* BGP session is down.
* Incorrect VLAN configuration.
* Incorrect BGP ASN.
* Incorrect route advertisement.
* Incorrect prefix filters.
* Routing configuration is inconsistent.

### 🖆 Inspect Direct Connect Connections

```bash
aws directconnect describe-connections
```

Inspect virtual interfaces:

```bash
aws directconnect describe-virtual-interfaces
```

### 🖆 Direct Connect Troubleshooting Checklist

* Check physical connection state.
* Verify the virtual interface state.
* Inspect VLAN configuration.
* Verify BGP peer information.
* Check advertised routes.
* Check received routes.
* Inspect route filters.
* Confirm the intended gateway association.
* Verify the return path.

### 🖆 Direct Connect Architecture

```mermaid
flowchart LR
    A["On-Premises Data Center"]
    B["Customer Router"]
    C["Direct Connect Location"]
    D["AWS Direct Connect"]
    E["Virtual Interface"]
    F["Direct Connect Gateway or Virtual Private Gateway"]
    G["AWS VPC"]

    A --> B --> C --> D --> E --> F --> G
```

# 🗁 IPv4 and IPv6 Connectivity Problems

AWS VPC supports IPv4 and IPv6 networking.

Dual-stack environments can experience problems when applications, routes, security rules, or DNS records are configured for only one protocol.

### 🖆 Common IPv4 Problems

* Incorrect private IP configuration.
* Missing public IPv4 address.
* Incorrect CIDR range.
* IP address exhaustion.
* Missing IPv4 route.
* Incorrect NAT Gateway configuration.

### 🖆 Common IPv6 Problems

* IPv6 CIDR block is not associated with the VPC.
* Subnet does not have an IPv6 CIDR.
* Missing IPv6 route.
* Security group does not allow IPv6 traffic.
* Network ACL blocks IPv6 traffic.
* Application listens only on IPv4.
* DNS AAAA record is incorrect.

### 🖆 Inspect VPC IPv6 Configuration

```bash
aws ec2 describe-vpcs \
  --vpc-ids vpc-0123456789abcdef0 \
  --query "Vpcs[].Ipv6CidrBlockAssociationSet"
```

Inspect subnet IPv6 configuration:

```bash
aws ec2 describe-subnets \
  --subnet-ids subnet-0123456789abcdef0 \
  --query "Subnets[].Ipv6CidrBlockAssociationSet"
```

### 🖆 Test IPv4 and IPv6 Connectivity

IPv4:

```bash
ping -4 example.com
```

IPv6:

```bash
ping -6 example.com
```

Test HTTPS:

```bash
curl -4 -I https://example.com
```

```bash
curl -6 -I https://example.com
```

### 🖆 Understand IPv6 Internet Routing

IPv6 internet connectivity commonly uses a route to `::/0` through an Internet Gateway for bidirectional public connectivity.

IPv6-only outbound connectivity designs may use an egress-only Internet Gateway to allow outbound-initiated connections while preventing unsolicited inbound internet connections.

### 🖆 IPv6 Egress-Only Internet Gateway

```mermaid
flowchart TD
    A["Private IPv6 Workload"]
    B["Private Subnet"]
    C["Route Table"]
    D["Egress-Only Internet Gateway"]
    E["Internet"]

    A --> B --> C --> D --> E
```

# 🗁 EC2 Network Connectivity Problems

EC2 instances rely on VPC networking, network interfaces, security groups, subnet routes, and operating system network configuration.

### 🖆 Common EC2 Connectivity Problems

* Instance cannot be reached through SSH.
* Instance cannot be reached through RDP.
* Application port is unavailable.
* Incorrect private or public IP.
* Network interface is misconfigured.
* Operating system firewall blocks traffic.
* Incorrect default gateway.
* Application is not listening.
* Instance is in an unexpected subnet.

### 🖆 Inspect EC2 Network Configuration

```bash
aws ec2 describe-instances \
  --instance-ids i-0123456789abcdef0
```

Display network information:

```bash
aws ec2 describe-instances \
  --instance-ids i-0123456789abcdef0 \
  --query "Reservations[].Instances[].{PrivateIP:PrivateIpAddress,PublicIP:PublicIpAddress,Subnet:SubnetId,VPC:VpcId,SecurityGroups:SecurityGroups,State:State.Name}"
```

### 🖆 Inspect Network Interfaces

```bash
aws ec2 describe-network-interfaces \
  --filters Name=attachment.instance-id,Values=i-0123456789abcdef0
```

### 🖆 Check Linux Network Configuration

Display IP addresses:

```bash
ip addr
```

Display routing table:

```bash
ip route
```

Display listening ports:

```bash
ss -tulpen
```

Test a destination:

```bash
ping -c 4 10.0.1.20
```

Test a TCP port:

```bash
nc -vz 10.0.1.20 5432
```

### 🖆 Check Windows Network Configuration

Display network interfaces:

```powershell
ipconfig /all
```

Display routing table:

```powershell
route print
```

Test connectivity:

```powershell
Test-NetConnection 10.0.1.20 -Port 3389
```

### 🖆 Check Linux Firewall

For systems using UFW:

```bash
sudo ufw status verbose
```

For systems using firewalld:

```bash
sudo firewall-cmd --list-all
```

For systems using nftables:

```bash
sudo nft list ruleset
```

### 🖆 Verify Application Listening Port

```bash
sudo ss -tulpen
```

Check whether the application listens on the intended interface.

For example, an application listening only on `127.0.0.1` will not accept direct connections through its private network interface.

# 🗁 VPC Flow Logs Troubleshooting

VPC Flow Logs capture information about IP traffic going to and from network interfaces in a VPC, subnet, or network interface.

They are useful for identifying traffic that is accepted or rejected by network controls.

### 🖆 Common Flow Log Problems

* Flow Logs are not enabled.
* Incorrect destination configuration.
* Missing IAM permissions for log delivery.
* Incorrect log group or S3 bucket.
* Traffic is not appearing in the expected log destination.
* Flow log records are difficult to interpret.

### 🖆 Inspect Flow Logs

```bash
aws ec2 describe-flow-logs
```

Inspect a specific flow log:

```bash
aws ec2 describe-flow-logs \
  --flow-log-ids fl-0123456789abcdef0
```

### 🖆 Understand Flow Log Fields

A typical flow log record contains fields such as:

| Field | Description |
|---|---|
| version | Flow log format version |
| account-id | AWS account ID |
| interface-id | Network interface ID |
| srcaddr | Source IP address |
| dstaddr | Destination IP address |
| srcport | Source port |
| dstport | Destination port |
| protocol | IANA protocol number |
| packets | Number of packets |
| bytes | Number of bytes |
| start | Start time of the aggregation interval |
| end | End time of the aggregation interval |
| action | ACCEPT or REJECT |
| log-status | Logging status |

### 🖆 Interpret ACCEPT and REJECT

`ACCEPT` means the traffic was permitted by the applicable network controls represented in the flow record.

`REJECT` means the traffic was rejected by an applicable network control.

A rejected record does not always identify the exact configuration rule responsible. Correlate the record with security groups, network ACLs, routing, and other relevant controls.

### 🖆 Example Flow Log Investigation

Suppose an application server cannot connect to a database server on TCP port 5432.

Search for traffic involving the database port:

```text
srcaddr = 10.0.1.20
dstaddr = 10.0.2.30
dstport = 5432
protocol = 6
```

If the matching record has a `REJECT` action, inspect the network controls and traffic path.

If traffic is accepted, investigate the destination operating system firewall, application listener, and application-level configuration.

### 🖆 Flow Log Troubleshooting Architecture

```mermaid
flowchart TD
    A["Application Connectivity Failure"]
    B["Inspect VPC Flow Logs"]
    C{"Traffic Record Found?"}
    D["Check Flow Log Configuration"]
    E{"Action"}
    F["Inspect Security Groups and Network ACLs"]
    G["Inspect Application and OS Firewall"]
    H["Identify Root Cause"]
    I["Correct Configuration"]
    J["Retest Connection"]

    A --> B --> C
    C -->|No| D
    C -->|Yes| E
    E -->|REJECT| F
    E -->|ACCEPT| G
    D --> H
    F --> H
    G --> H
    H --> I --> J
```

# 🗁 AWS Network Troubleshooting Tools

### 🖆 AWS Reachability Analyzer

Reachability Analyzer analyzes network configurations and determines whether a path between supported source and destination resources is reachable.

It helps identify configuration issues involving:

* Security groups.
* Network ACLs.
* Route tables.
* Internet Gateways.
* NAT Gateways.
* Transit Gateway.
* VPC Peering.
* Network interfaces.
* Other supported network components.

Reachability Analyzer is a configuration analysis tool. It does not send actual network packets or verify application availability.

### 🖆 Create a Network Insights Path

Example:

```bash
aws ec2 create-network-insights-path \
  --source eni-0123456789abcdef0 \
  --destination eni-0123456789abcdef1 \
  --protocol tcp \
  --destination-port 443
```

The source and destination must be supported network resources.

### 🖆 Start a Reachability Analysis

```bash
aws ec2 start-network-insights-analysis \
  --network-insights-path-id nip-0123456789abcdef0
```

Inspect the analysis:

```bash
aws ec2 describe-network-insights-analyses \
  --network-insights-analysis-ids nia-0123456789abcdef0
```

### 🖆 AWS Systems Manager Session Manager

Session Manager provides managed access to supported EC2 instances without requiring inbound SSH or RDP access.

It can be useful when traditional remote access is unavailable.

Start a session:

```bash
aws ssm start-session \
  --target i-0123456789abcdef0
```

Requirements include:

* SSM Agent availability and correct configuration.
* An appropriate IAM instance profile.
* Appropriate Session Manager permissions.
* Network connectivity to the required Systems Manager endpoints.

### 🖆 AWS Network Manager

AWS Network Manager provides centralized visibility and monitoring for supported global networks built around Transit Gateway and related network resources.

It can help with:

* Global network topology.
* Network health monitoring.
* Connectivity visualization.
* Network event monitoring.
* Operational troubleshooting.

### 🖆 Common Diagnostic Commands

| Tool | Purpose |
|---|---|
| `ping` | Tests ICMP reachability |
| `traceroute` | Displays the network path |
| `mtr` | Combines path discovery and packet-loss analysis |
| `curl` | Tests HTTP and HTTPS requests |
| `nc` | Tests TCP or UDP connectivity |
| `nslookup` | Tests DNS resolution |
| `dig` | Performs detailed DNS queries |
| `ip addr` | Displays Linux interface addresses |
| `ip route` | Displays Linux routing information |
| `ss` | Displays socket and listening-port information |
| `tcpdump` | Captures network packets |
| `Test-NetConnection` | Tests Windows network connectivity |

# 🗁 Practical AWS Networking Troubleshooting Scenarios

### 🖆 Scenario: EC2 Instance Cannot Access the Internet

**Problem**

An EC2 instance in a public subnet cannot access external websites.

**Investigation**

1. Verify the instance has a public IPv4 address or Elastic IP.
2. Check whether the subnet is associated with the expected route table.
3. Verify the default route points to an attached Internet Gateway.
4. Inspect security group outbound rules.
5. Inspect network ACL inbound and outbound rules.
6. Check the operating system firewall.
7. Test DNS resolution.
8. Test HTTPS connectivity.

**Possible Resolution**

Correct the missing route, public IP configuration, security rules, or DNS configuration.

### 🖆 Scenario: Private EC2 Instance Cannot Access the Internet

**Problem**

An EC2 instance in a private subnet cannot download software packages.

**Investigation**

1. Inspect the private subnet route table.
2. Verify the default route points to a NAT Gateway.
3. Check the NAT Gateway state.
4. Verify the NAT Gateway has an appropriate Elastic IP.
5. Inspect the NAT Gateway's public subnet route table.
6. Verify the public subnet has a route to the Internet Gateway.
7. Check network ACLs.
8. Test DNS and HTTPS connectivity.

**Possible Resolution**

Correct the NAT Gateway placement, route table configuration, or relevant network controls.

### 🖆 Scenario: EC2 Cannot Connect to RDS

**Problem**

An application running on EC2 cannot connect to an Amazon RDS database.

**Investigation**

1. Verify the database endpoint hostname.
2. Resolve the database endpoint using DNS.
3. Verify the database port.
4. Inspect the EC2 security group.
5. Inspect the RDS security group.
6. Check the RDS subnet group and network placement.
7. Inspect network ACLs.
8. Check database availability and application connection settings.

**Possible Resolution**

Allow the database security group to accept the required database port from the application security group and correct any routing or DNS problems.

### 🖆 Scenario: VPC Peering Connection Is Active but Traffic Fails

**Problem**

Two VPCs have an active peering connection, but EC2 instances cannot communicate.

**Investigation**

1. Verify the VPC CIDR ranges do not overlap.
2. Confirm the peering connection is active.
3. Inspect route tables in both VPCs.
4. Add routes to the remote VPC CIDR.
5. Inspect security groups.
6. Inspect network ACLs.
7. Verify return routing.
8. Test communication using private IP addresses.

**Possible Resolution**

Correct missing routes or security rules on both sides of the connection.

### 🖆 Scenario: Application Load Balancer Reports Unhealthy Targets

**Problem**

An Application Load Balancer returns HTTP 503 responses.

**Investigation**

1. Inspect target group health.
2. Verify the target instances are running.
3. Confirm the application is listening on the expected port.
4. Verify the health check path.
5. Inspect the load balancer security group.
6. Inspect target instance security groups.
7. Check network ACLs.
8. Review application logs.

**Possible Resolution**

Correct the health check configuration, application listener, or security group rules.

### 🖆 Scenario: DNS Resolves but Application Is Unreachable

**Problem**

A hostname resolves to the expected IP address, but the application connection fails.

**Investigation**

1. Verify the resolved IP address.
2. Test the application port.
3. Inspect the destination security group.
4. Check network ACLs.
5. Verify route tables.
6. Inspect the operating system firewall.
7. Confirm the application is listening.
8. Inspect VPC Flow Logs.

**Possible Resolution**

Correct the blocked traffic path or application listener configuration.

# 🗁 Hands-on Labs

### 🖆 Lab: Build and Troubleshoot a Public Subnet

**Objective**

Configure an EC2 instance with internet connectivity through an Internet Gateway.

**Tasks**

1. Create a VPC.
2. Create a public subnet.
3. Create and attach an Internet Gateway.
4. Create a route table.
5. Add a default route to the Internet Gateway.
6. Associate the route table with the subnet.
7. Launch an EC2 instance with a public IPv4 address.
8. Configure appropriate security group rules.
9. Test outbound internet connectivity.
10. Remove the default route and observe the connectivity failure.
11. Restore the route and verify connectivity.

**Expected Outcome**

Understand public subnet routing and Internet Gateway configuration.

### 🖆 Lab: Build a Private Subnet with NAT Gateway

**Objective**

Allow a private EC2 instance to access the internet without assigning it a public IPv4 address.

**Tasks**

1. Create a VPC.
2. Create a public subnet.
3. Create a private subnet.
4. Attach an Internet Gateway.
5. Create a public route table.
6. Deploy a NAT Gateway in the public subnet.
7. Allocate and associate an Elastic IP with the NAT Gateway.
8. Create a private route table.
9. Add a default route through the NAT Gateway.
10. Launch an EC2 instance in the private subnet.
11. Test outbound internet access.

**Expected Outcome**

Understand private subnet routing and NAT Gateway functionality.

### 🖆 Lab: Troubleshoot Security Group and Network ACL Rules

**Objective**

Identify the differences between stateful and stateless network filtering.

**Tasks**

1. Launch two EC2 instances in a VPC.
2. Configure security groups for application communication.
3. Test connectivity.
4. Remove a required inbound security group rule.
5. Observe the connection failure.
6. Restore the rule.
7. Configure a custom network ACL.
8. Block the required response traffic.
9. Observe the connection failure.
10. Correct the ACL rules, including applicable ephemeral ports.
11. Verify communication.

**Expected Outcome**

Understand security group statefulness and network ACL statelessness.

### 🖆 Lab: Troubleshoot VPC Peering

**Objective**

Connect two VPCs through a peering connection.

**Tasks**

1. Create two VPCs with non-overlapping CIDR ranges.
2. Launch one EC2 instance in each VPC.
3. Create a VPC peering connection.
4. Accept the peering request.
5. Configure routes in both VPCs.
6. Configure security groups.
7. Test private IP connectivity.
8. Remove one route and observe the failure.
9. Restore the route and verify connectivity.

**Expected Outcome**

Understand VPC peering, routing, and security requirements.

### 🖆 Lab: Analyze Network Traffic Using VPC Flow Logs

**Objective**

Identify rejected network traffic through VPC Flow Logs.

**Tasks**

1. Create or select a test VPC.
2. Enable VPC Flow Logs.
3. Configure delivery to CloudWatch Logs or Amazon S3.
4. Generate test network traffic.
5. Introduce a controlled security group restriction.
6. Generate traffic again.
7. Inspect flow log records.
8. Identify rejected traffic.
9. Correct the security configuration.
10. Verify successful communication.

**Expected Outcome**

Understand how flow logs support network troubleshooting.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What is an Amazon VPC?
2. What makes a subnet public or private?
3. What is the difference between an Internet Gateway and a NAT Gateway?
4. What is the purpose of a route table?
5. How does longest prefix matching work?
6. What is the difference between a security group and a network ACL?
7. Why must network ACLs account for ephemeral ports?
8. What is VPC Peering?
9. Why is VPC Peering non-transitive?
10. What is the purpose of AWS Transit Gateway?
11. What is the difference between gateway and interface VPC endpoints?
12. What are VPC Flow Logs?
13. What does the `REJECT` action indicate in a flow log?
14. What is AWS Reachability Analyzer?
15. What is the difference between IPv4 and IPv6 internet routing?

### 🖆 Practical Questions

1. How would you troubleshoot an EC2 instance that cannot access the internet?
2. How would you troubleshoot a private EC2 instance that cannot download software packages?
3. How would you identify a missing route in a VPC?
4. How would you investigate an SSH connection failure?
5. How would you troubleshoot an EC2-to-RDS connectivity problem?
6. How would you identify whether a security group or network ACL is blocking traffic?
7. How would you investigate a DNS resolution failure?
8. How would you troubleshoot an active VPC peering connection that cannot pass traffic?
9. How would you diagnose unhealthy load balancer targets?
10. How would you use VPC Flow Logs to investigate rejected traffic?

# 🗁 Summary

AWS networking troubleshooting requires a solid understanding of VPC architecture, subnet design, routing, security controls, gateways, endpoints, DNS, and network monitoring.

Important troubleshooting areas include:

* VPC and subnet configuration.
* CIDR planning and IP address management.
* Route tables and longest prefix matching.
* Internet Gateway connectivity.
* NAT Gateway connectivity.
* Security groups and network ACLs.
* DNS and Route 53.
* Elastic IP and public IP configuration.
* VPC Peering and Transit Gateway.
* Gateway and interface VPC endpoints.
* Load balancer connectivity.
* Site-to-Site VPN and Direct Connect.
* IPv4 and IPv6 routing.
* EC2 network configuration.
* VPC Flow Logs.
* AWS Reachability Analyzer.
* Systems Manager Session Manager.

A reliable troubleshooting process follows the traffic path from source to destination, validates forward and return routing, checks every applicable network control, and confirms the application is actually listening on the expected port.
