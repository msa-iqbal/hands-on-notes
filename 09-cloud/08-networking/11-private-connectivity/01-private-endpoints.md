# Private Endpoints

A Private Endpoint provides private network connectivity to a cloud service through an internal IP address instead of requiring clients to access the service through its public endpoint.

Private endpoints are an important component of cloud network security because they allow applications and workloads to communicate with managed cloud services over private network paths.

Organizations use private endpoints to connect securely to:

* Managed databases.
* Object storage services.
* Container registries.
* Secret management services.
* Platform APIs.
* Internal application services.
* Cloud-hosted data platforms.

For example, an application running inside a private subnet may need to access a managed database. A private endpoint allows the application to reach the database through private connectivity rather than relying on a publicly reachable database endpoint.

# 🗁 What Is a Private Endpoint?

A Private Endpoint is a network interface or service-specific private connectivity resource that maps a cloud service to a private IP address within a customer's virtual network.

The exact implementation differs between cloud providers.

A typical architecture looks like this:

```mermaid
flowchart LR
    subgraph VPC["Customer Virtual Network"]
        APP[Private Application]
        PE[Private Endpoint]
        APP --> PE
    end

    SERVICE[Managed Cloud Service]

    PE <-->|Private Connectivity| SERVICE
```

The application connects to the private IP address associated with the endpoint. The cloud provider then delivers the traffic to the target service through its private connectivity infrastructure.

A private endpoint does not automatically make every service private. DNS, routing, access policies, and public network access settings must also be configured appropriately.

# 🗁 Why Private Endpoints Are Important

Without private connectivity, applications may access cloud services through public service endpoints.

Even when those services require authentication and encryption, public endpoints increase the number of network paths that must be controlled.

Private endpoints help organizations:

* Reduce exposure to public networks.
* Avoid direct public IP access to managed services.
* Keep service traffic on private connectivity paths.
* Enforce network-level access restrictions.
* Simplify private application architectures.
* Support compliance and data protection requirements.
* Connect private workloads to managed cloud platforms.

Private connectivity complements application authentication and authorization. It does not replace them.

# 🗁 Private Endpoint Architecture

A private endpoint architecture typically includes the following components.

**Virtual Network**

The VPC or VNet containing the workloads that need private service access.

**Private Endpoint**

The private connectivity resource that provides an internal IP address for accessing a supported service.

**Target Service**

The managed cloud service receiving the private traffic.

**Private DNS Zone**

A DNS zone that resolves the service hostname to the private endpoint IP address.

**Network Security Controls**

Firewall rules, security groups, network security groups, and service access policies that control communication.

**Service Provider Infrastructure**

The cloud provider's internal infrastructure that connects the endpoint to the managed service.

```mermaid
flowchart TD
    A[Application] --> B[Private DNS Resolution]
    B --> C[Private Endpoint IP]
    C --> D[Private Endpoint]
    D --> E[Cloud Provider Private Network]
    E --> F[Managed Cloud Service]
    
    G[Network Security Policies] -.-> A
    G -.-> D
    H[Service Access Policies] -.-> F
```

# 🗁 Private Endpoint vs Public Endpoint

| Feature | Private Endpoint | Public Endpoint |
|---|---|---|
| Addressing | Private IP address | Publicly reachable service address |
| Connectivity | Private network path | Public service endpoint |
| Internet exposure | Can avoid public service access | Public endpoint is reachable over the internet |
| DNS | Often requires private DNS integration | Usually resolves through public DNS |
| Network control | Private network policies | Public network access policies and firewall controls |
| Typical use | Internal applications | Public clients and internet-facing integrations |

A public endpoint may still enforce authentication, TLS encryption, and firewall restrictions. Public reachability does not mean unrestricted access.

# 🗁 Private Endpoint vs Private Service Access

These terms describe different private connectivity models.

**Private Endpoint**

Provides private connectivity to a specific supported service or service instance.

Examples include:

* Azure Private Endpoint.
* AWS PrivateLink interface endpoints.
* Google Cloud Private Service Connect endpoints.

**Private Service Access**

In Google Cloud, Private Services Access is a private connectivity model for connecting VPC networks to supported services through allocated private IP ranges and VPC peering.

It is commonly used for certain managed services such as Cloud SQL and other services that support this integration.

Private Service Access and Private Service Connect are separate Google Cloud networking technologies.

# 🗁 DNS Resolution for Private Endpoints

DNS is essential to private endpoint connectivity.

Applications commonly use a service hostname instead of directly referencing an IP address.

For example:

```text
Database Hostname:
db.example.internal

Private Endpoint IP:
10.0.2.10
```

A private DNS configuration can resolve the service hostname to the private endpoint address.

```mermaid
sequenceDiagram
    participant A as Application
    participant D as Private DNS Resolver
    participant P as Private Endpoint
    participant S as Managed Service

    A->>D: Resolve database hostname
    D-->>A: Return private IP address
    A->>P: Connect to private IP
    P->>S: Forward traffic privately
    S-->>A: Return application response
```

Important DNS considerations:

* Configure the appropriate private DNS zone.
* Associate the zone with the correct VPC or VNet.
* Configure DNS forwarding where required.
* Validate service-specific DNS records.
* Ensure clients use the intended DNS resolver.
* Avoid conflicting public and private DNS records.
* Verify DNS resolution from the actual workload environment.

Private DNS resolution alone does not establish network connectivity. The endpoint, route, security policies, and service authorization must also be correct.

# 🗁 Private Endpoints in AWS

AWS provides private connectivity to supported services through several networking mechanisms.

The primary service for private access to AWS services and supported endpoint services is AWS PrivateLink.

AWS VPC endpoints are commonly categorized into two types.

**Interface Endpoints**

Interface endpoints use AWS PrivateLink and create endpoint network interfaces with private IP addresses in selected subnets.

They are used for services such as:

* AWS Systems Manager.
* AWS Secrets Manager.
* Amazon CloudWatch.
* Amazon Elastic Container Registry.
* Supported third-party services.

Interface endpoints can use endpoint security groups to control inbound traffic to the endpoint network interfaces.

**Gateway Endpoints**

Gateway endpoints provide private connectivity to supported services through route table entries.

They support:

* Amazon S3.
* Amazon DynamoDB.

Gateway endpoints do not create endpoint network interfaces or consume private IP addresses in subnets.

<text>Official documentation: <Link url="https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html" title="AWS PrivateLink and VPC endpoints"/></text>

# 🗁 AWS Interface Endpoint Architecture

```mermaid
flowchart TD
    subgraph VPC["AWS VPC"]
        APP[Private EC2 Instance]
        SG[Endpoint Security Group]
        ENI[Interface Endpoint ENI]
        APP --> SG
        SG --> ENI
    end

    PL[AWS PrivateLink]
    SERVICE[AWS Managed Service]

    ENI --> PL
    PL --> SERVICE
```

**Create an Interface Endpoint**

Example: create an interface endpoint for AWS Systems Manager.

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.us-east-1.ssm \
  --vpc-endpoint-type Interface \
  --subnet-ids subnet-12345678 subnet-87654321 \
  --security-group-ids sg-12345678 \
  --private-dns-enabled
```

Replace the example VPC, subnet, security group, and region-specific service name with the actual deployment values.

**Inspect VPC Endpoints**

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-12345678
```

**Create an S3 Gateway Endpoint**

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.us-east-1.s3 \
  --vpc-endpoint-type Gateway \
  --route-table-ids rtb-12345678
```

**AWS Private Endpoint Security**

* Restrict endpoint security groups to required sources.
* Use endpoint policies where supported.
* Apply IAM permissions to the target service.
* Use private DNS when appropriate.
* Review public network access settings on the service.
* Monitor endpoint usage.
* Use VPC Flow Logs for network visibility.

An endpoint policy controls access through the endpoint. It does not replace the service's own IAM authorization.

# 🗁 AWS Private DNS

AWS interface endpoints can support private DNS integration.

When enabled for a supported service, applications can use the standard service hostname while DNS resolves it to private endpoint network interfaces.

For example:

```text
Standard Service Hostname:
ssm.us-east-1.amazonaws.com

Private Endpoint:
10.0.1.20
```

The actual DNS records and endpoint behavior depend on the service and endpoint configuration.

For private connectivity to third-party services, additional private hosted zones and DNS records may be required.

# 🗁 Private Endpoints in Microsoft Azure

Azure Private Endpoint provides private connectivity to supported Azure services through an IP address from an Azure virtual network.

It uses Azure Private Link technology.

A private endpoint creates a network interface in a selected subnet and associates it with a supported target resource.

Supported services include:

* Azure Storage.
* Azure SQL Database.
* Azure Cosmos DB.
* Azure Key Vault.
* Azure Container Registry.
* Supported Azure platform services.

<text>Official documentation: <Link url="https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview" title="Azure Private Endpoint overview"/></text>

# 🗁 Azure Private Endpoint Architecture

```mermaid
flowchart TD
    subgraph VNET["Azure Virtual Network"]
        APP[Application VM]
        PE[Private Endpoint NIC]
        APP --> PE
    end

    PL[Azure Private Link]
    SERVICE[Azure Managed Service]

    PE --> PL
    PL --> SERVICE
```

**Create an Azure Private Endpoint**

Example: create a private endpoint for an Azure Storage account.

```bash
az network private-endpoint create \
  --resource-group myResourceGroup \
  --name storage-private-endpoint \
  --vnet-name myVNet \
  --subnet private-subnet \
  --private-connection-resource-id /subscriptions/SUBSCRIPTION_ID/resourceGroups/myResourceGroup/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --group-id blob \
  --connection-name storage-connection
```

The `group-id` identifies the supported subresource, such as `blob` for Azure Blob Storage. Other services may use different subresource names.

**Inspect the Private Endpoint**

```bash
az network private-endpoint show \
  --resource-group myResourceGroup \
  --name storage-private-endpoint
```

**Inspect the Network Interface**

```bash
az network private-endpoint show \
  --resource-group myResourceGroup \
  --name storage-private-endpoint \
  --query 'networkInterfaces'
```

# 🗁 Azure Private DNS Integration

Azure Private DNS zones provide name resolution for private endpoint connections.

For Azure Storage Blob, a commonly used private DNS zone is:

```text
privatelink.blob.core.windows.net
```

Example private DNS record:

```text
Storage Account:
mystorageaccount

Private Endpoint IP:
10.0.2.10
```

**Create a Private DNS Zone**

```bash
az network private-dns zone create \
  --resource-group myResourceGroup \
  --name privatelink.blob.core.windows.net
```

**Link the DNS Zone to a VNet**

```bash
az network private-dns link vnet create \
  --resource-group myResourceGroup \
  --zone-name privatelink.blob.core.windows.net \
  --name myVnetLink \
  --virtual-network myVNet \
  --registration-enabled false
```

**Create a DNS Zone Group**

A private DNS zone group can automatically manage the relevant DNS records for a private endpoint.

```bash
az network private-endpoint dns-zone-group create \
  --resource-group myResourceGroup \
  --endpoint-name storage-private-endpoint \
  --name default \
  --private-dns-zone privatelink.blob.core.windows.net \
  --zone-name blob
```

The zone must be configured for the correct service and resource type.

**Important Azure Considerations**

* Use the correct private endpoint subnet.
* Configure private DNS zones.
* Link private DNS zones to the appropriate VNets.
* Configure DNS forwarding for connected on-premises networks where needed.
* Review private endpoint network policies.
* Configure target service network access restrictions.
* Validate resource-level authorization.
* Review the endpoint connection approval status.

A private endpoint does not automatically disable the target service's public endpoint. Disable or restrict public network access separately when the security requirement demands it.

# 🗁 Private Endpoints in Google Cloud

Google Cloud provides Private Service Connect (PSC) for private connectivity to supported Google services, published services, and managed services.

Private Service Connect is a broader private connectivity framework rather than a direct one-to-one equivalent of every Azure or AWS endpoint type.

Common use cases include:

* Accessing supported Google APIs through private endpoints.
* Connecting to published services.
* Exposing services privately to other VPC networks.
* Connecting consumer networks to service producer networks.

<text>Official documentation: <Link url="https://cloud.google.com/vpc/docs/private-service-connect" title="Google Cloud Private Service Connect"/></text>

# 🗁 Private Service Connect Architecture

```mermaid
flowchart TD
    subgraph CONSUMER["Consumer VPC"]
        APP[Private Application]
        PSC[Private Service Connect Endpoint]
        APP --> PSC
    end

    PRODUCER[Service Producer]
    SERVICE[Managed Service]

    PSC --> PRODUCER
    PRODUCER --> SERVICE
```

**Private Service Connect Endpoint**

A consumer creates an endpoint that provides a private IP address for accessing a supported service.

The endpoint connects to the producer through Google Cloud's private service connectivity infrastructure.

**Create a Private Service Connect Endpoint for Google APIs**

Google Cloud supports PSC endpoints for Google APIs through an appropriate forwarding rule and service attachment configuration.

An illustrative configuration pattern is:

```bash
gcloud compute forwarding-rules create google-api-endpoint \
  --region=us-central1 \
  --network=production-vpc \
  --address=psc-endpoint-ip \
  --target-google-apis-bundle=all-apis
```

This command requires a suitable internal address resource and a supported VPC configuration. The API bundle can be selected according to the required Google API access model.

**Inspect Forwarding Rules**

```bash
gcloud compute forwarding-rules list \
  --regions=us-central1
```

**Google Cloud Private Connectivity Considerations**

* Select the correct PSC endpoint type.
* Configure the consumer VPC.
* Allocate appropriate internal IP addresses.
* Configure service attachments or supported Google API targets.
* Configure DNS records where required.
* Review producer and consumer permissions.
* Validate connectivity from the intended subnet.

# 🗁 Private Endpoint vs Private Service Connect

| Concept | Private Endpoint | Private Service Connect |
|---|---|---|
| Cloud provider terminology | Commonly Azure | Google Cloud |
| Primary purpose | Private access to supported services | Private service connectivity framework |
| Endpoint IP | Private IP in consumer network | Internal IP address |
| Connectivity model | Service-specific private endpoint | Consumer and producer service connectivity |
| DNS integration | Private DNS zones | Cloud DNS and endpoint-specific DNS |
| Service publishing | Provider-managed target resource | Supports published services and producers |

AWS PrivateLink, Azure Private Link, and Google Cloud Private Service Connect address similar private connectivity requirements but have different architectures and configuration models.

# 🗁 Private Endpoint Network Security

Private endpoints reduce public network exposure, but security still requires multiple layers.

**Network-Level Security**

* Restrict access to private endpoint IP addresses.
* Use security groups and network security groups.
* Control subnet-to-endpoint communication.
* Apply firewall policies.
* Restrict unnecessary east-west traffic.

**Service-Level Security**

* Require authentication.
* Enforce IAM or resource-based authorization.
* Use managed identities or service identities where supported.
* Restrict access to specific resources.
* Review service firewall and network access policies.

**DNS Security**

* Control private DNS zone associations.
* Prevent unauthorized DNS record modification.
* Use trusted DNS forwarding paths.
* Monitor unexpected DNS changes.

**Administrative Security**

* Restrict endpoint creation permissions.
* Audit endpoint modifications.
* Monitor private DNS changes.
* Review service connection approvals.
* Use infrastructure as code for consistent deployments.

# 🗁 Private Endpoint Routing

Private endpoints generally provide a private destination IP, but the exact routing behavior depends on the cloud provider and endpoint type.

Applications need a valid network path to the endpoint IP.

For example:

```text
Application Subnet:
10.0.1.0/24

Private Endpoint:
10.0.2.10

Managed Service:
Private connectivity through provider infrastructure
```

The application sends traffic to `10.0.2.10`.

The cloud networking platform delivers that traffic to the associated service.

Important considerations:

* Verify the endpoint IP address.
* Check effective routes.
* Confirm subnet connectivity.
* Check security group and firewall rules.
* Verify return traffic behavior.
* Avoid conflicting routes.
* Check cross-VPC and hybrid connectivity requirements.

Not all private endpoint implementations require a customer-managed route to the service's underlying network.

# 🗁 Private Endpoint Availability and Scalability

Private endpoints should be designed for the availability requirements of the application.

Consider:

* Endpoint placement across appropriate subnets.
* Availability zone support.
* Regional service availability.
* Service endpoint quotas.
* DNS availability.
* Endpoint connection limits.
* Network interface capacity.
* High availability of connected workloads.

Private endpoint availability characteristics vary by provider and service. A private endpoint does not automatically make the target service highly available.

For critical applications, validate the target service's regional and zone-level availability model separately.

# 🗁 Private Endpoint Monitoring

Monitoring provides visibility into endpoint connectivity and service access.

Important operational signals include:

| Metric or Signal | Purpose |
|---|---|
| Endpoint connection status | Verify endpoint approval and availability |
| Network traffic | Identify traffic volume |
| Connection errors | Detect connectivity failures |
| DNS resolution | Verify private name resolution |
| Service response latency | Detect application performance issues |
| Rejected connections | Identify access-policy problems |
| Endpoint configuration changes | Track infrastructure modifications |
| Service health | Identify target service incidents |

Useful monitoring platforms include:

* AWS CloudWatch and VPC Flow Logs.
* Azure Monitor and Network Watcher.
* Google Cloud Monitoring and VPC Flow Logs.
* Centralized logging and SIEM platforms.

The specific metrics available depend on the endpoint type and target service.

# 🗁 Common Private Endpoint Problems

**Private DNS Resolves to a Public IP**

Possible causes:

* Private DNS zone is missing.
* DNS zone is not associated with the VPC or VNet.
* Incorrect DNS forwarding.
* Incorrect private DNS records.
* Application uses an external DNS resolver.

Troubleshooting:

```bash
nslookup service.example.com
```

Check the returned IP address and compare it with the endpoint's private IP.

**Private Endpoint Exists but Connection Fails**

Possible causes:

* Incorrect endpoint subnet.
* Security group restrictions.
* Network security group restrictions.
* Firewall restrictions.
* Incorrect service connection state.
* Missing authorization.
* Routing problems.

Test connectivity:

```bash
nc -vz 10.0.2.10 443
```

**Service Still Accepts Public Connections**

Possible causes:

* Public network access remains enabled.
* Service firewall allows public clients.
* Resource-level network restrictions are incomplete.
* A public DNS record is still used by some clients.

Review the target service's public network access configuration separately from the private endpoint.

**Connection Works from One VNet but Not Another**

Possible causes:

* Private DNS zone is not linked to the second VNet.
* DNS forwarding is incomplete.
* Network peering is missing.
* Private endpoint connectivity policies differ.
* The connected VNet lacks an appropriate route.

**Connection Works by IP but Not Hostname**

Possible causes:

* Incorrect DNS zone.
* Missing DNS record.
* Incorrect resolver configuration.
* DNS caching.
* Incorrect service-specific hostname.

**Endpoint Connection Is Pending**

Some services require approval by the service owner or resource administrator.

Check the endpoint connection status and complete the required approval process.

# 🗁 Practical Lab: Create a Private Endpoint for a Cloud Service

**Objective**

Deploy a private endpoint that allows a private application to access a managed cloud service without relying on its public service endpoint.

**Example Architecture**

```mermaid
flowchart TD
    subgraph VPC["Cloud VPC / VNet"]
        APP[Private Application VM]
        DNS[Private DNS]
        PE[Private Endpoint]
        APP --> DNS
        DNS --> PE
    end

    SERVICE[Managed Storage or Database Service]

    PE --> SERVICE
```

**Step 1: Plan the Address Space**

Example:

```text
VPC:
10.0.0.0/16

Application Subnet:
10.0.1.0/24

Private Endpoint Subnet:
10.0.2.0/24

Application VM:
10.0.1.10

Private Endpoint:
10.0.2.10
```

**Step 2: Deploy a Private Application**

Create a virtual machine in the application subnet.

Ensure it has the required permissions and can reach the private endpoint subnet.

**Step 3: Create a Managed Service**

Create a supported storage or database resource.

Record its service identifier and endpoint information.

**Step 4: Create a Private Endpoint**

Use the cloud provider's private connectivity service to create an endpoint for the managed resource.

Select the correct VPC or VNet, subnet, and service subresource.

**Step 5: Configure Private DNS**

Create or associate the appropriate private DNS zone.

Configure DNS records so the service hostname resolves to the private endpoint IP.

**Step 6: Configure Security Policies**

Allow the application to reach the endpoint using only the required protocols and ports.

Configure service authorization separately.

**Step 7: Test DNS Resolution**

From the application VM:

```bash
nslookup service.example.com
```

Confirm that the result is the intended private IP address.

**Step 8: Test Network Connectivity**

```bash
nc -vz 10.0.2.10 443
```

**Step 9: Test Application Access**

Use the service's supported client or SDK.

Verify that the application can access the resource using its normal service hostname.

**Step 10: Review Public Access**

Check whether the managed service still allows public network access.

Disable or restrict public access if the architecture requires private-only connectivity.

**Step 11: Test from an Unauthorized Network**

Attempt to connect from an environment that is not authorized to access the private endpoint.

Verify that network and service policies prevent unauthorized access.

**Step 12: Document the Deployment**

Record:

* VPC or VNet CIDR.
* Application subnet.
* Private endpoint subnet.
* Endpoint IP address.
* Target service.
* Private DNS zone.
* Security rules.
* Service authorization.
* Public access configuration.
* Monitoring configuration.
* Troubleshooting results.

# 🗁 Knowledge Check

1. What is a private endpoint?
2. Why are private endpoints important in cloud networking?
3. What is the difference between private and public endpoints?
4. How does a private endpoint obtain a private IP address?
5. What is the role of private DNS?
6. Why does private DNS resolution not guarantee connectivity?
7. What is AWS PrivateLink?
8. What is the difference between AWS interface endpoints and gateway endpoints?
9. Which AWS services support gateway endpoints?
10. What is an Azure Private Endpoint?
11. What is Azure Private Link?
12. What is the purpose of an Azure private DNS zone?
13. What is Google Cloud Private Service Connect?
14. How does Private Service Access differ from Private Service Connect?
15. Why should public network access sometimes be disabled separately?
16. What is an endpoint security group?
17. How do endpoint policies differ from service IAM policies?
18. How can overlapping private IP ranges affect endpoint connectivity?
19. What should be checked when an endpoint resolves to a public IP?
20. How would you troubleshoot an endpoint that exists but cannot be reached?
21. What is the relationship between private endpoints and network segmentation?
22. How would you provide private service access across multiple VNets or VPCs?
23. How would you monitor private endpoint availability?
24. How would you design a private connectivity architecture for a multi-tier cloud application?

# 🗁 Summary

Private endpoints provide private network connectivity to supported cloud services through internal IP addresses.

Important concepts include:

* Private endpoint architecture.
* Private and public service access.
* Private DNS integration.
* AWS interface and gateway endpoints.
* AWS PrivateLink.
* Azure Private Endpoint and Private Link.
* Google Cloud Private Service Connect.
* Network routing and security.
* Endpoint monitoring and troubleshooting.

Private endpoints reduce dependence on public service connectivity, but they must be combined with correct DNS configuration, network security policies, service authorization, and appropriate public access restrictions.
