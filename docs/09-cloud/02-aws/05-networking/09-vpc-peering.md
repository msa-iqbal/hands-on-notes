# AWS VPC Peering

Amazon VPC Peering is a networking connection that allows two Virtual Private Clouds (VPCs) to communicate with each other using private IPv4 or IPv6 addresses.

A VPC peering connection establishes a direct network connection between two VPCs without requiring traffic to pass through the public internet, a VPN connection, or a separate networking appliance.

VPC peering is commonly used when applications distributed across multiple VPCs need private communication.

For example:

```text
VPC A: 10.0.0.0/16
       |
       | VPC Peering
       |
VPC B: 10.1.0.0/16
```

Resources in these VPCs can communicate using private IP addresses when the appropriate routes and security rules are configured.

VPC peering can connect:

* VPCs in the same AWS account.
* VPCs in different AWS accounts.
* VPCs in the same AWS Region.
* VPCs in different AWS Regions, where supported.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What VPC peering is.
* How VPC peering connections work.
* VPC peering requirements and limitations.
* Same-account and cross-account peering.
* Inter-Region VPC peering.
* Route table configuration.
* Security Group and Network ACL integration.
* DNS resolution across peered VPCs.
* VPC peering configuration using AWS Console and CLI.
* VPC peering troubleshooting and best practices.

# 🗁 VPC Peering Fundamentals

### 🖆 What Is VPC Peering?

VPC peering creates a direct networking relationship between two VPCs.

After establishing a peering connection, resources in the participating VPCs can communicate through private IP addresses, provided that routing and security configurations allow the traffic.

Example:

```text
                 AWS Cloud
                     |
          +----------+----------+
          |                     |
          v                     v
      VPC A                  VPC B
    10.0.0.0/16           10.1.0.0/16
          |                     |
      EC2 Server             EC2 Server
      10.0.1.10              10.1.1.10
          |                     |
          +------ Peering ------+
```

The EC2 instances can communicate privately through the peering connection.

### 🖆 Why Use VPC Peering?

VPC peering is useful when separate network environments need direct private connectivity.

Common use cases include:

* Connecting application and shared-services VPCs.
* Connecting development and testing environments.
* Connecting production applications to centralized services.
* Sharing internal databases between VPCs.
* Connecting VPCs across AWS accounts.
* Connecting workloads across AWS Regions.

### 🖆 VPC Peering Characteristics

| Feature | Description |
|---|---|
| Connection type | Direct VPC-to-VPC connection |
| Traffic path | Private AWS network |
| Public internet required | No |
| Private IP communication | Supported |
| Cross-account connectivity | Supported |
| Inter-Region connectivity | Supported |
| Overlapping CIDRs | Not supported |
| Transitive routing | Not supported |
| Route table changes | Required |
| Security configuration | Required |

# 🗁 VPC Peering Architecture

### 🖆 Basic VPC Peering Architecture

Consider two VPCs:

```text
VPC A:
CIDR: 10.0.0.0/16

VPC B:
CIDR: 10.1.0.0/16
```

Each VPC contains an EC2 instance.

```mermaid
flowchart TD
    subgraph A["VPC A - 10.0.0.0/16"]
        EC2A["EC2 Instance<br/>10.0.1.10"]
        RTA["Route Table A"]
    end

    subgraph B["VPC B - 10.1.0.0/16"]
        EC2B["EC2 Instance<br/>10.1.1.10"]
        RTB["Route Table B"]
    end

    RTA <-->|"VPC Peering Connection"| RTB
    EC2A --> RTA
    RTB --> EC2B
```

### 🖆 Traffic Flow

Suppose an EC2 instance in VPC A sends traffic to an EC2 instance in VPC B.

```text
Source:
10.0.1.10

Destination:
10.1.1.10
```

The traffic follows this path:

1. The source instance generates a packet.
2. The source subnet's route table checks the destination.
3. A route directs the packet to the VPC peering connection.
4. AWS forwards the packet to the peer VPC.
5. The destination subnet's Network ACL and Security Group rules are evaluated.
6. The destination instance receives the packet if the applicable controls permit it.

Return traffic requires an appropriate route in the opposite direction and permission from the applicable security controls.

### 🖆 VPC Peering Connection States

A VPC peering connection can have different states during its lifecycle.

| State | Description |
|---|---|
| Initiating-request | Peering request is being created |
| Pending-acceptance | The peer VPC owner must accept the request |
| Provisioning | AWS is establishing the connection |
| Active | The connection is available for routing |
| Rejected | The peer owner rejected the request |
| Failed | The connection could not be established |
| Expired | The request expired before acceptance |
| Deleting | The connection is being deleted |
| Deleted | The connection has been removed |

A peering connection must be in the `active` state before it can carry traffic.

# 🗁 VPC Peering Requirements

### 🖆 Non-Overlapping CIDR Blocks

The two VPCs must have non-overlapping IPv4 CIDR blocks.

Example of valid VPCs:

```text
VPC A:
10.0.0.0/16

VPC B:
10.1.0.0/16
```

These CIDR ranges do not overlap.

Example of invalid VPCs:

```text
VPC A:
10.0.0.0/16

VPC B:
10.0.1.0/24
```

The second CIDR is contained within the first CIDR, so the ranges overlap.

VPC peering cannot be established between VPCs with overlapping IPv4 CIDR ranges.

For IPv6 connectivity, configure compatible IPv6 addressing and the required IPv6 routes and security rules.

### 🖆 VPC Ownership and Permissions

The VPC owners must have the required permissions to create and accept peering requests.

For cross-account peering:

* The requester creates the peering request.
* The accepter receives the request.
* The accepter approves the request.
* Both VPC owners configure their route tables.

### 🖆 Region Compatibility

VPC peering supports connections within the same Region and across different AWS Regions where supported.

Inter-Region peering has additional considerations:

* Both VPCs must be in supported Regions.
* The request must identify the correct peer Region.
* Cross-Region peering requires acceptance by the peer VPC owner.
* Route tables must be updated in both Regions.
* Security rules must permit the required traffic.

### 🖆 Route Table Configuration

Creating a peering connection does not automatically configure every subnet's route table.

You must add routes directing traffic for the peer VPC's CIDR block through the peering connection.

### 🖆 Security Configuration

Network connectivity also depends on:

* Security Group rules.
* Network ACL rules.
* Instance-level firewalls.
* Application listening ports.
* Operating system network configuration.

An active peering connection alone does not guarantee application connectivity.

# 🗁 Creating a VPC Peering Connection

### 🖆 Architecture Requirements

Create two VPCs with non-overlapping CIDR ranges.

| Resource | VPC A | VPC B |
|---|---|---|
| VPC CIDR | 10.0.0.0/16 | 10.1.0.0/16 |
| Subnet CIDR | 10.0.1.0/24 | 10.1.1.0/24 |
| Example EC2 IP | 10.0.1.10 | 10.1.1.10 |
| Route table | Route Table A | Route Table B |

The example uses VPCs in the same AWS Region and account.

### 🖆 Create VPCs

Create the first VPC:

```bash
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16
```

Create the second VPC:

```bash
aws ec2 create-vpc \
  --cidr-block 10.1.0.0/16
```

Record the VPC IDs returned by AWS.

Example placeholders:

```text
VPC A:
vpc-aaaaaaaaaaaaaaaaa

VPC B:
vpc-bbbbbbbbbbbbbbbbb
```

### 🖆 Create Subnets

Create a subnet in VPC A:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-aaaaaaaaaaaaaaaaa \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a
```

Create a subnet in VPC B:

```bash
aws ec2 create-subnet \
  --vpc-id vpc-bbbbbbbbbbbbbbbbb \
  --cidr-block 10.1.1.0/24 \
  --availability-zone us-east-1a
```

These commands assume both VPCs are in `us-east-1`.

### 🖆 Create a Peering Connection Using AWS Console

1. Open the AWS Management Console.
2. Navigate to Amazon VPC.
3. Select Peering connections.
4. Choose Create peering connection.
5. Enter a name tag.
6. Select the requester VPC.
7. Select the accepter VPC.
8. Choose the appropriate account and Region settings.
9. Create the peering connection.
10. If the VPCs belong to different accounts, sign in to the accepter account.
11. Open the pending peering request.
12. Choose Actions.
13. Select Accept request.

After acceptance and provisioning, the connection should become active.

### 🖆 Create a Peering Connection Using AWS CLI

```bash
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-aaaaaaaaaaaaaaaaa \
  --peer-vpc-id vpc-bbbbbbbbbbbbbbbbb
```

The response contains a peering connection ID.

Example:

```text
pcx-0123456789abcdef0
```

### 🖆 Accept a Peering Connection

For a peering connection requiring acceptance:

```bash
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id pcx-0123456789abcdef0
```

For same-account peering, the same AWS credentials can generally be used to accept the request.

### 🖆 Verify the Connection

```bash
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids pcx-0123456789abcdef0
```

Check that the connection status is:

```text
active
```

# 🗁 Configuring Route Tables

### 🖆 Why Route Tables Are Required

A peering connection provides the network path between VPCs, but route tables determine which traffic uses that path.

Both VPCs need appropriate routes.

For example:

```text
VPC A:
10.0.0.0/16

VPC B:
10.1.0.0/16

Peering:
pcx-0123456789abcdef0
```

VPC A needs a route for `10.1.0.0/16`.

VPC B needs a route for `10.0.0.0/16`.

### 🖆 Route Table A

Add the following route:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 10.1.0.0/16 | VPC peering connection |

AWS CLI:

```bash
aws ec2 create-route \
  --route-table-id rtb-aaaaaaaaaaaaaaaaa \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id pcx-0123456789abcdef0
```

### 🖆 Route Table B

Add the reverse route:

| Destination | Target |
|---|---|
| 10.1.0.0/16 | local |
| 10.0.0.0/16 | VPC peering connection |

AWS CLI:

```bash
aws ec2 create-route \
  --route-table-id rtb-bbbbbbbbbbbbbbbbb \
  --destination-cidr-block 10.0.0.0/16 \
  --vpc-peering-connection-id pcx-0123456789abcdef0
```

### 🖆 Route Table Architecture

```mermaid
flowchart LR
    A["VPC A Route Table<br/>10.1.0.0/16"] --> P["Peering Connection"]
    P --> B["VPC B Route Table<br/>10.0.0.0/16"]
```

### 🖆 Route Table Verification

Inspect VPC A's route table:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-aaaaaaaaaaaaaaaaa
```

Inspect VPC B's route table:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-bbbbbbbbbbbbbbbbb
```

Verify that:

* The destination CIDR is correct.
* The peering connection ID is correct.
* The route state is active.
* The route tables are associated with the relevant subnets.

# 🗁 Security Groups and Network ACLs

### 🖆 Security Group Configuration

Security Groups control traffic at the network-interface level.

Suppose VPC A contains a web server that needs to communicate with an application server in VPC B.

The Security Group attached to the destination instance must permit the required inbound traffic from the source VPC or source resource.

Example inbound rule:

```text
Type: Custom TCP
Protocol: TCP
Port: 8080
Source: 10.0.0.0/16
Action: Allow
```

The source instance's Security Group must also permit the relevant outbound traffic.

Security Groups are stateful, so response traffic for an allowed tracked connection is automatically permitted.

### 🖆 Security Group References Across Peering

AWS supports referencing Security Groups across certain VPC peering configurations.

This can allow rules to refer to a Security Group in the peer VPC instead of specifying an entire CIDR range.

Important considerations:

* The peering connection must be active.
* The referenced Security Group must be in the peer VPC.
* Supported account and Region conditions apply.
* Inter-Region peering does not support Security Group referencing in the same way as supported same-Region peering.
* Security Group references do not replace route table configuration.

Where Security Group referencing is unavailable, use appropriate CIDR-based rules.

### 🖆 Network ACL Configuration

Network ACLs operate at the subnet level and are stateless.

If a connection uses TCP port 8080, the source and destination subnet Network ACLs must permit the required traffic in both directions.

For example:

```text
Request:
VPC A -> VPC B
TCP 8080

Response:
VPC B -> VPC A
TCP Ephemeral Port
```

The relevant inbound and outbound rules must allow both flows.

### 🖆 Combined Security Architecture

```mermaid
flowchart TD
    A["EC2 in VPC A"] --> B["VPC A Security Group"]
    B --> C["VPC A Network ACL"]
    C --> D["VPC A Route Table"]
    D --> E["VPC Peering"]
    E --> F["VPC B Route Table"]
    F --> G["VPC B Network ACL"]
    G --> H["VPC B Security Group"]
    H --> I["EC2 in VPC B"]
```

Every applicable network control must permit the traffic.

# 🗁 Cross-Account VPC Peering

### 🖆 What Is Cross-Account Peering?

Cross-account VPC peering connects VPCs owned by different AWS accounts.

Example:

```text
AWS Account A
    |
    +---- VPC A
           |
           |
       VPC Peering
           |
           |
    +---- VPC B
    |
AWS Account B
```

This is useful when different teams or organizations maintain separate AWS accounts but need private network connectivity.

### 🖆 Cross-Account Peering Requirements

You need:

* The requester VPC ID.
* The accepter VPC ID.
* The accepter AWS account ID.
* The accepter Region.
* Permission to create the peering request.
* Permission to accept the request in the peer account.

The VPC CIDR ranges must not overlap.

### 🖆 Create a Cross-Account Peering Request

Run the command using credentials for the requester account:

```bash
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-aaaaaaaaaaaaaaaaa \
  --peer-vpc-id vpc-bbbbbbbbbbbbbbbbb \
  --peer-owner-id 123456789012 \
  --peer-region us-east-1
```

Replace the example account ID, VPC IDs, and Region with the actual values.

### 🖆 Accept the Request

Using credentials for the accepter account:

```bash
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id pcx-0123456789abcdef0
```

### 🖆 Configure Both Accounts

After acceptance:

1. Configure routes in the requester VPC.
2. Configure routes in the accepter VPC.
3. Update Security Groups.
4. Review Network ACL rules.
5. Test connectivity.

The two account owners must coordinate their routing and security configurations.

# 🗁 Inter-Region VPC Peering

### 🖆 What Is Inter-Region Peering?

Inter-Region VPC peering connects VPCs located in different AWS Regions.

Example:

```text
AWS Region: us-east-1
       |
       v
     VPC A
       |
       |
   VPC Peering
       |
       |
     VPC B
       |
       v
AWS Region: eu-west-1
```

It enables private communication between workloads deployed in separate geographic Regions.

### 🖆 Inter-Region Use Cases

* Connecting applications deployed across Regions.
* Sharing private services between Regions.
* Supporting distributed application architectures.
* Enabling cross-Region database or service communication.
* Supporting certain disaster-recovery architectures.

### 🖆 Create Inter-Region Peering

```bash
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-aaaaaaaaaaaaaaaaa \
  --peer-vpc-id vpc-bbbbbbbbbbbbbbbbb \
  --peer-owner-id 123456789012 \
  --peer-region eu-west-1
```

The request must be accepted by the owner of the peer VPC in the peer Region.

### 🖆 Configure Inter-Region Routes

After the connection becomes active, add the peer CIDR route to the appropriate route tables in both Regions.

The routing configuration follows the same general principle as same-Region peering.

### 🖆 Inter-Region Considerations

* Inter-Region peering is subject to AWS Region and service availability.
* Data transfer charges may apply.
* Network latency depends on the geographic locations.
* Security Group referencing has additional limitations.
* DNS resolution settings may need configuration.
* CIDR ranges must not overlap.

# 🗁 VPC Peering Limitations

### 🖆 No Transitive Routing

VPC peering does not support transitive routing.

Consider three VPCs:

```text
VPC A
  |
  |
VPC B
  |
  |
VPC C
```

Suppose VPC A is peered with VPC B, and VPC B is peered with VPC C.

VPC A cannot automatically communicate with VPC C through VPC B.

A separate peering connection between VPC A and VPC C is required.

```mermaid
flowchart TD
    A["VPC A"] <-->|"Peering 1"| B["VPC B"]
    B <-->|"Peering 2"| C["VPC C"]
    A -. "No transitive route" .- C
```

### 🖆 No Overlapping CIDR Blocks

VPCs with overlapping IPv4 CIDR ranges cannot be peered.

Plan VPC IP address ranges carefully before creating network environments.

### 🖆 No Edge-to-Edge Routing

VPC peering does not support using a peer VPC as a transit point to reach certain other networking connections or gateways.

For example, a VPC cannot use its peer's:

* Internet Gateway.
* NAT Gateway.
* Virtual Private Gateway.
* AWS Direct Connect connection.
* Site-to-Site VPN connection.

A peering connection is not a general-purpose transit network.

### 🖆 No Automatic Route Propagation

VPC peering does not automatically add the necessary routes to route tables.

Administrators must configure the routes explicitly.

### 🖆 Peering Is Not a VPN

VPC peering is an AWS-managed private network connection between VPCs.

It is not an IPsec VPN tunnel between customer networks.

### 🖆 Scaling Considerations

A VPC peering architecture can become difficult to manage as the number of VPCs increases.

For example, a full mesh with ten VPCs requires 45 individual peering connections.

As environments grow, AWS Transit Gateway may be a more suitable architecture.

# 🗁 VPC Peering vs Transit Gateway

### 🖆 What Is AWS Transit Gateway?

AWS Transit Gateway is a network transit hub that connects multiple VPCs and on-premises networks through a centralized architecture.

Unlike VPC peering, Transit Gateway supports transitive routing.

Example:

```text
            Transit Gateway
             /     |     \
            /      |      \
         VPC A   VPC B   VPC C
```

Traffic can be routed between attached networks according to Transit Gateway route-table configuration.

### 🖆 Comparison

| Feature | VPC Peering | Transit Gateway |
|---|---|---|
| Architecture | Direct connection | Centralized hub |
| Transitive routing | No | Yes |
| Connection management | Individual peer connections | Centralized attachments |
| Suitable for | Smaller or specific VPC connections | Larger network environments |
| Cross-account support | Yes | Yes |
| Inter-Region connectivity | Supported | Supported through inter-Region peering |
| Routing | VPC route tables | VPC and Transit Gateway route tables |
| Cost model | Peering and applicable data transfer charges | Attachment, data processing, and applicable transfer charges |

### 🖆 Choosing the Right Solution

Use VPC peering when:

* A small number of VPCs need direct connectivity.
* The VPCs have non-overlapping CIDRs.
* Transitive routing is unnecessary.
* A direct connection is sufficient.

Use Transit Gateway when:

* Many VPCs require connectivity.
* Centralized routing is needed.
* Transitive communication is required.
* Hybrid connectivity must be managed centrally.
* Network architecture needs to scale across many environments.

# 🗁 Managing VPC Peering Using AWS CLI

### 🖆 Describe Peering Connections

List all peering connections:

```bash
aws ec2 describe-vpc-peering-connections
```

Inspect a specific connection:

```bash
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids pcx-0123456789abcdef0
```

### 🖆 Modify Peering Connection Options

VPC peering supports DNS-resolution options that can be configured for the requester and accepter sides.

Example:

```bash
aws ec2 modify-vpc-peering-connection-options \
  --vpc-peering-connection-id pcx-0123456789abcdef0 \
  --requester-peering-connection-options AllowDnsResolutionFromRemoteVpc=true \
  --accepter-peering-connection-options AllowDnsResolutionFromRemoteVpc=true
```

These options can allow supported DNS queries for public DNS hostnames of EC2 instances in the peer VPC to resolve to their private IP addresses.

The exact behavior depends on the DNS settings of both VPCs and the applicable peering configuration.

### 🖆 Inspect VPC Details

```bash
aws ec2 describe-vpcs \
  --vpc-ids vpc-aaaaaaaaaaaaaaaaa vpc-bbbbbbbbbbbbbbbbb
```

Review:

* VPC IDs.
* IPv4 CIDR blocks.
* IPv6 CIDR blocks.
* DNS support.
* DNS hostnames.

### 🖆 Inspect Route Tables

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-aaaaaaaaaaaaaaaaa
```

Repeat for the peer VPC.

### 🖆 Delete a VPC Peering Connection

```bash
aws ec2 delete-vpc-peering-connection \
  --vpc-peering-connection-id pcx-0123456789abcdef0
```

Deleting the peering connection removes the connection between the VPCs.

Review and remove obsolete routes from both VPCs after deletion.

# 🗁 VPC Peering Troubleshooting

### 🖆 Peering Connection Is Not Active

Possible causes:

* The request is still pending acceptance.
* The accepter rejected the request.
* The request expired.
* The VPC IDs or account details are incorrect.
* The connection failed.

Solution:

1. Describe the peering connection.
2. Inspect its status.
3. Verify the accepter account and Region.
4. Accept the pending request if appropriate.
5. Create a new request if the previous one expired or was rejected.

### 🖆 EC2 Instances Cannot Communicate

Possible causes:

* Missing route in the source route table.
* Missing reverse route.
* Incorrect destination CIDR.
* Security Group blocks traffic.
* Network ACL blocks traffic.
* Host firewall blocks traffic.
* Application is not listening on the expected port.

Solution:

1. Confirm the peering connection is active.
2. Inspect both route tables.
3. Verify the destination CIDR routes.
4. Inspect Security Groups.
5. Inspect Network ACLs.
6. Check operating system firewall rules.
7. Verify the destination service is listening.

### 🖆 Route Is Blackholed

A blackhole route indicates that its target is unavailable or invalid for forwarding.

Possible causes:

* The peering connection was deleted.
* The route points to an invalid or unavailable target.
* The peering connection is not active.

Solution:

1. Inspect the route table.
2. Verify the peering connection state.
3. Replace or remove the invalid route.
4. Retest connectivity.

### 🖆 Overlapping CIDR Error

Possible cause:

The VPC CIDR ranges overlap.

Solution:

1. Inspect both VPC CIDR ranges.
2. Plan non-overlapping address spaces.
3. Use a different VPC CIDR design when creating new VPCs.
4. If existing address spaces cannot be changed appropriately, evaluate another network architecture.

### 🖆 DNS Resolution Fails Across Peered VPCs

Possible causes:

* VPC DNS resolution is disabled.
* VPC DNS hostnames settings are incorrect.
* Peering DNS-resolution options are not configured.
* The application uses a hostname that is not publicly resolvable.
* Private hosted-zone association or Resolver configuration is missing.

Solution:

1. Inspect both VPC DNS attributes.
2. Review peering DNS-resolution options.
3. Verify the DNS record.
4. Check private hosted-zone associations.
5. Test resolution using `dig` or `nslookup`.

### 🖆 Useful Diagnostic Commands

Inspect the peering connection:

```bash
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids pcx-0123456789abcdef0
```

Inspect the source route table:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-aaaaaaaaaaaaaaaaa
```

Inspect the destination route table:

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-bbbbbbbbbbbbbbbbb
```

Inspect Security Groups:

```bash
aws ec2 describe-security-groups \
  --filters Name=vpc-id,Values=vpc-aaaaaaaaaaaaaaaaa
```

Inspect Network ACLs:

```bash
aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values=vpc-aaaaaaaaaaaaaaaaa
```

# 🗁 VPC Peering Best Practices

### 🖆 Network Planning

* Plan non-overlapping CIDR ranges before creating VPCs.
* Document VPC ownership and network boundaries.
* Maintain an inventory of peering connections.
* Use clear naming conventions.
* Design route tables carefully.
* Avoid unnecessary peering connections.

### 🖆 Security

* Apply least-privilege Security Group rules.
* Restrict access to required CIDR ranges and ports.
* Configure Network ACLs where subnet-level filtering is required.
* Avoid unrestricted access between environments.
* Review cross-account permissions.
* Monitor configuration changes.

### 🖆 Availability

* Verify both directions of routing.
* Test connectivity before production deployment.
* Monitor application and network health.
* Maintain a documented recovery process.
* Avoid relying on a single endpoint when application availability requires redundancy.

### 🖆 Architecture

* Use VPC peering for direct connectivity between a limited number of VPCs.
* Consider Transit Gateway for larger network environments.
* Avoid using VPC peering as a transit-routing solution.
* Consider inter-Region latency and data transfer costs.
* Document DNS-resolution requirements.
* Review AWS service quotas before large-scale deployment.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Basic VPC Peering Connection

**Objective:** Connect two VPCs through a private network path.

Requirements:

```text
VPC A:
10.0.0.0/16

VPC B:
10.1.0.0/16
```

Tasks:

1. Create both VPCs.
2. Create one subnet in each VPC.
3. Launch one EC2 instance in each subnet.
4. Create a VPC peering connection.
5. Accept the peering request.
6. Configure the route table in VPC A.
7. Configure the route table in VPC B.
8. Configure Security Groups.
9. Test private IP connectivity.

**Expected Result:** The EC2 instances can communicate through private IP addresses.

### 🖆 Exercise: Configure Cross-Account Peering

**Objective:** Connect two VPCs owned by different AWS accounts.

Tasks:

1. Prepare one VPC in each account.
2. Confirm that the CIDR ranges do not overlap.
3. Create a peering request from the requester account.
4. Accept the request from the accepter account.
5. Configure route tables in both accounts.
6. Update Security Groups.
7. Test communication.

**Expected Result:** Resources in both accounts can communicate through the peering connection.

### 🖆 Exercise: Test Peering Limitations

**Objective:** Understand non-transitive routing.

Tasks:

1. Create three VPCs.
2. Peer VPC A with VPC B.
3. Peer VPC B with VPC C.
4. Configure the required routes for both connections.
5. Attempt communication from VPC A to VPC C through VPC B.
6. Observe the result.
7. Evaluate the architecture required for transitive communication.

**Expected Result:** VPC peering does not provide transitive routing between VPC A and VPC C.

### 🖆 Exercise: Configure Inter-Region Peering

**Objective:** Connect VPCs in two AWS Regions.

Tasks:

1. Create a VPC in the first Region.
2. Create a VPC in the second Region.
3. Confirm non-overlapping CIDR ranges.
4. Create an inter-Region peering request.
5. Accept the request.
6. Configure route tables in both Regions.
7. Configure security rules.
8. Test private connectivity.

**Expected Result:** Resources in both Regions communicate through the inter-Region peering connection.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is Amazon VPC peering?
2. What is the purpose of a peering connection?
3. Can VPC peering connect VPCs in different AWS accounts?
4. Can VPC peering connect VPCs in different AWS Regions?
5. Why must VPC CIDR ranges not overlap?
6. Why are route table updates necessary?
7. Why must both VPCs have appropriate routes?
8. What is a VPC peering connection's `active` state?
9. What is transitive routing?
10. Why does VPC peering not support transitive routing?
11. Can a VPC use a peer VPC's Internet Gateway?
12. What is the difference between VPC peering and Transit Gateway?
13. How do Security Groups affect peered VPC communication?
14. Why must Network ACL rules account for return traffic?
15. What is cross-account VPC peering?
16. What is inter-Region VPC peering?
17. What does a blackhole route indicate?
18. How can DNS resolution work across peered VPCs?
19. What are common reasons EC2 instances cannot communicate across a peering connection?
20. When should Transit Gateway be considered instead of VPC peering?

### 🖆 Practical Knowledge Check

Design a network architecture for three VPCs.

Requirements:

```text
VPC A:
10.0.0.0/16

VPC B:
10.1.0.0/16

VPC C:
10.2.0.0/16
```

Business requirements:

* VPC A hosts public-facing application services.
* VPC B hosts internal application services.
* VPC C hosts database services.
* Private communication is required between approved services.
* Database access must be restricted to the application tier.
* The architecture must account for the lack of transitive routing.

Document:

* VPC peering connections.
* Route table entries.
* Security Group rules.
* Network ACL rules.
* DNS configuration.
* Network security boundaries.
* Whether direct peering or Transit Gateway is the better design.

# 🗁 Summary

Amazon VPC peering establishes private network connectivity between two VPCs.

Key concepts:

* VPC peering connects two VPCs directly.
* It supports same-account and cross-account connectivity.
* It supports same-Region and inter-Region connectivity where available.
* VPC CIDR ranges must not overlap.
* Both VPCs need appropriate route table entries.
* Security Groups and Network ACLs must permit required traffic.
* VPC peering does not support transitive routing.
* A peer VPC cannot act as a general-purpose transit network.
* DNS-resolution options can support private DNS-related use cases.
* VPC peering is suitable for direct connectivity between a limited number of VPCs.
* Transit Gateway is generally more suitable for centralized connectivity across many VPCs.

VPC peering is a fundamental AWS networking feature for connecting separate cloud network environments while keeping communication on private network paths.
