# Private Links

Private Link is a cloud networking capability that allows consumers to access services through private network connectivity instead of relying on publicly reachable service endpoints.

It enables private communication between:

* Applications and managed cloud services.
* Services hosted in different virtual networks.
* Consumer networks and service-provider networks.
* Organizations and third-party service providers.
* Private infrastructure and platform services.

Private connectivity reduces exposure to the public internet and provides more controlled service access.

Different cloud providers implement this concept through different technologies:

| Cloud provider | Private connectivity technology |
|---|---|
| AWS | AWS PrivateLink |
| Microsoft Azure | Azure Private Link |
| Google Cloud | Private Service Connect (PSC) |

These technologies share a similar goal but have different architectures, configuration requirements, and capabilities.

# 🗁 Private Link Architecture

A typical Private Link architecture contains two primary roles:

* **Service provider:** Publishes a service for private consumption.
* **Service consumer:** Creates a private connection to access that service.

The consumer connects to a private endpoint in its own network. The cloud platform establishes the underlying connectivity to the provider's service.

```mermaid
flowchart LR
    subgraph Consumer["Consumer Network"]
        APP["Application"]
        PE["Private Endpoint"]
        APP --> PE
    end

    subgraph Provider["Service Provider Network"]
        SERVICE["Private Service"]
        BACKEND["Service Backend"]
        SERVICE --> BACKEND
    end

    PE -->|"Private Cloud Connection"| SERVICE
```

The application communicates with the private endpoint rather than directly connecting to the provider's public address.

# 🗁 How Private Links Work

The general connection lifecycle involves several steps:

1. The service provider publishes or enables a service for private consumption.
2. The consumer identifies the service and requests a private connection.
3. The consumer creates a private endpoint in its virtual network.
4. The cloud platform establishes the private service connection.
5. The consumer configures DNS to resolve the service hostname to the private endpoint.
6. Network and service-level authorization controls determine whether requests are permitted.
7. Applications communicate through the private connection.

The exact approval and provisioning workflow depends on the cloud provider and service type.

```mermaid
sequenceDiagram
    participant App as Consumer Application
    participant DNS as Private DNS
    participant PE as Private Endpoint
    participant Platform as Cloud Platform
    participant Service as Provider Service

    App->>DNS: Resolve service hostname
    DNS-->>App: Return private endpoint IP
    App->>PE: Connect to private IP
    PE->>Platform: Forward through private connection
    Platform->>Service: Deliver request
    Service-->>App: Return response
```

# 🗁 Private Link vs Public Connectivity

Private Link changes how a consumer reaches a service. It does not automatically replace service authentication, authorization, or application security.

| Characteristic | Public connectivity | Private Link |
|---|---|---|
| Access path | Public service endpoint | Private endpoint |
| Internet exposure | Public endpoint is reachable | Private access path |
| Network isolation | Depends on service controls | Uses private network connectivity |
| DNS resolution | Usually public DNS | Often private DNS integration |
| Access control | IAM, firewall, application controls | IAM, firewall, endpoint controls |
| Cross-network access | Public routing or other connectivity | Provider-supported private connection |

Private Link is especially useful when an organization wants to consume managed services without exposing application traffic through public service endpoints.

# 🗁 AWS PrivateLink

AWS PrivateLink provides private connectivity between VPCs and supported services without requiring the consumer to establish direct network connectivity to the service provider's VPC.

It uses endpoint network interfaces and AWS-managed networking infrastructure.

Common use cases include:

* Accessing AWS services privately.
* Consuming services published by other AWS accounts.
* Exposing internal applications to external consumers.
* Connecting applications across organizational boundaries.
* Building private service-oriented architectures.

# 🗁 AWS PrivateLink Components

**Interface VPC Endpoint**

An interface endpoint creates one or more elastic network interfaces (ENIs) in selected consumer subnets.

These interfaces receive private IP addresses and provide access to the endpoint service.

**Endpoint Service**

An endpoint service exposes a service hosted by a provider, commonly through a Network Load Balancer.

**Network Load Balancer**

A Network Load Balancer distributes traffic from the endpoint service to provider-side targets.

**Endpoint Connection**

The consumer creates an endpoint connection to the provider's endpoint service. The provider may need to approve the connection depending on its configuration.

```mermaid
flowchart TB
    subgraph Consumer["Consumer AWS Account"]
        APP["Application"]
        ENI["Interface VPC Endpoint"]
        APP --> ENI
    end

    subgraph Provider["Provider AWS Account"]
        NLB["Network Load Balancer"]
        TARGET["Service Targets"]
        NLB --> TARGET
    end

    ENI -->|"AWS PrivateLink"| NLB
```

# 🗁 Creating an AWS Interface Endpoint

The following example creates an interface endpoint for a supported AWS service.

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-0123456789abcdef0 \
  --vpc-endpoint-type Interface \
  --service-name com.amazonaws.us-east-1.sqs \
  --subnet-ids subnet-0123456789abcdef0 \
  --security-group-ids sg-0123456789abcdef0 \
  --private-dns-enabled
```

Important parameters:

| Parameter | Purpose |
|---|---|
| `--vpc-id` | Consumer VPC |
| `--vpc-endpoint-type` | Endpoint type |
| `--service-name` | Target AWS service |
| `--subnet-ids` | Subnets receiving endpoint ENIs |
| `--security-group-ids` | Security groups associated with endpoint ENIs |
| `--private-dns-enabled` | Enables supported private DNS integration |

The service must support the selected endpoint type, and the endpoint must be created in a compatible Region.

# 🗁 AWS Endpoint Service Provider

A service provider can publish an application through an endpoint service backed by a Network Load Balancer.

A simplified workflow is:

1. Deploy the application in provider subnets.
2. Configure a Network Load Balancer.
3. Create an endpoint service configuration.
4. Configure allowed principals.
5. Share the service name with consumers.
6. Approve connection requests when acceptance is required.

Example:

```bash
aws ec2 create-vpc-endpoint-service-configuration \
  --network-load-balancer-arns \
  arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/net/example/abc123
```

Inspect the service configuration:

```bash
aws ec2 describe-vpc-endpoint-service-configurations
```

Endpoint service permissions and acceptance settings should be configured deliberately to prevent unauthorized consumers from connecting.

# 🗁 AWS PrivateLink Security

Important security controls include:

* Restrict endpoint access using security groups.
* Limit endpoint service permissions to trusted AWS principals.
* Require connection acceptance where appropriate.
* Apply IAM policies to consumer identities.
* Configure resource policies on supported services.
* Monitor endpoint connections and application activity.
* Avoid exposing unnecessary service operations.

An endpoint policy can restrict access through an endpoint when supported by the service. It does not replace IAM identity policies or the resource policies of the target service.

# 🗁 Azure Private Link

Azure Private Link enables private connectivity to supported Azure services and customer-owned services.

It uses private endpoints that connect to a target service through a private IP address in a consumer's virtual network.

Common use cases include:

* Private access to Azure Storage.
* Private access to Azure SQL Database.
* Private access to Azure Key Vault.
* Private access to Azure Container Registry.
* Private connectivity to partner services.
* Private access to customer-owned services through Private Link Service.

# 🗁 Azure Private Link Components

**Private Endpoint**

A private endpoint is a network interface with a private IP address allocated from a subnet in a virtual network.

**Private Link Resource**

The target resource that exposes a supported service for private connectivity.

**Private Link Service**

A provider-side service that exposes a customer-owned application through Azure Private Link.

**Private DNS Zone**

A private DNS zone can map the service hostname to the private endpoint IP address.

```mermaid
flowchart TB
    subgraph Consumer["Consumer Azure Subscription"]
        APP["Application"]
        PE["Private Endpoint"]
        DNS["Private DNS Zone"]
        APP --> DNS
        DNS --> PE
    end

    subgraph Provider["Azure Service Provider"]
        PLS["Private Link Service"]
        LB["Internal Load Balancer"]
        APPBACKEND["Application Backend"]
        PLS --> LB
        LB --> APPBACKEND
    end

    PE -->|"Azure Private Link"| PLS
```

# 🗁 Creating an Azure Private Endpoint

The following example creates a private endpoint for an Azure Storage account.

```bash
az network private-endpoint create \
  --name storage-private-endpoint \
  --resource-group my-resource-group \
  --vnet-name my-vnet \
  --subnet private-subnet \
  --private-connection-resource-id \
    /subscriptions/SUBSCRIPTION_ID/resourceGroups/my-resource-group/providers/Microsoft.Storage/storageAccounts/mystorageaccount \
  --group-id blob \
  --connection-name storage-private-connection
```

The `--group-id` identifies the supported subresource, such as `blob` for Azure Blob Storage.

Available subresources depend on the target service.

# 🗁 Azure Private DNS Integration

Private DNS is important because applications normally use service hostnames rather than manually configured private IP addresses.

For Azure Storage Blob, a commonly used private DNS zone is:

```text
privatelink.blob.core.windows.net
```

Create a private DNS zone:

```bash
az network private-dns zone create \
  --resource-group my-resource-group \
  --name privatelink.blob.core.windows.net
```

Link it to a virtual network:

```bash
az network private-dns link vnet create \
  --resource-group my-resource-group \
  --zone-name privatelink.blob.core.windows.net \
  --name storage-private-dns-link \
  --virtual-network my-vnet \
  --registration-enabled false
```

Private DNS zone names and record-management requirements vary by Azure service.

Azure private endpoint DNS zone groups can automate DNS record management for supported configurations.

# 🗁 Azure Private Link Service

Azure Private Link Service allows a service provider to expose its own application to consumers privately.

A typical architecture includes:

* An application backend.
* An internal Standard Load Balancer.
* A Private Link Service associated with the load balancer.
* Consumer-created private endpoints.
* Provider-side visibility and access controls.

The provider can configure which consumers are permitted to connect and whether connection approval is required.

# 🗁 Azure Private Link Security

Recommended controls include:

* Use dedicated subnets for private endpoints where appropriate.
* Restrict subnet and endpoint access using network security controls.
* Apply Azure RBAC to resource management operations.
* Use service-level authentication and authorization.
* Approve only trusted private endpoint connections.
* Disable public network access on the target resource when private-only access is required and supported.
* Monitor private endpoint connection state.
* Validate DNS resolution from every relevant network.

Creating a private endpoint does not necessarily disable the target service's public endpoint. Public network access must be managed separately.

# 🗁 Google Cloud Private Service Connect

Google Cloud Private Service Connect (PSC) provides private connectivity to supported Google APIs, published services, and supported managed services.

It allows consumers to access services through internal IP addresses in their VPC networks.

Common use cases include:

* Private access to Google APIs.
* Consuming services published by another organization.
* Publishing services for private consumption.
* Connecting services across VPC boundaries.
* Building private service-oriented architectures.

# 🗁 Private Service Connect Components

**Consumer Endpoint**

An endpoint provides access to a published service through an internal IP address.

**Service Attachment**

A service attachment exposes a provider-side service for Private Service Connect consumers.

**Producer Service**

The actual application or service that the provider makes available.

**Forwarding Rule**

A forwarding rule can represent the consumer endpoint and direct traffic to the appropriate Private Service Connect target.

```mermaid
flowchart TB
    subgraph Consumer["Consumer Google Cloud VPC"]
        APP["Consumer Application"]
        FR["Forwarding Rule"]
        APP --> FR
    end

    subgraph Producer["Producer Google Cloud VPC"]
        SA["Service Attachment"]
        LB["Load Balancer"]
        BACKEND["Service Backend"]
        SA --> LB
        LB --> BACKEND
    end

    FR -->|"Private Service Connect"| SA
```

# 🗁 Creating a Private Service Connect Endpoint

The following is a simplified example for connecting to a published service attachment.

First, reserve an internal address:

```bash
gcloud compute addresses create psc-endpoint-ip \
  --region=us-central1 \
  --subnet=consumer-subnet \
  --addresses=10.10.1.10
```

Create a forwarding rule:

```bash
gcloud compute forwarding-rules create psc-consumer-endpoint \
  --region=us-central1 \
  --network=consumer-vpc \
  --address=psc-endpoint-ip \
  --target-service-attachment=projects/PRODUCER_PROJECT/regions/us-central1/serviceAttachments/example-service
```

The actual command requirements depend on the service attachment type and the producer's configuration.

Inspect the forwarding rule:

```bash
gcloud compute forwarding-rules describe psc-consumer-endpoint \
  --region=us-central1
```

# 🗁 Google Cloud Service Attachments

A provider can publish a supported service using a service attachment.

The general provider workflow is:

1. Deploy the application backend.
2. Configure a supported load balancer.
3. Create a service attachment.
4. Configure consumer acceptance and connection limits.
5. Share the service attachment URI.
6. Monitor connection status and service traffic.

The service attachment is the provider-side resource that consumers reference when creating their Private Service Connect connections.

# 🗁 Private Link and Private Service Access

Private Service Connect and Private Service Access are separate Google Cloud networking capabilities.

| Characteristic | Private Service Connect | Private Service Access |
|---|---|---|
| Architecture | Private endpoint or published service connection | Private services access through VPC peering |
| Connectivity | Consumer endpoint to supported service | Consumer VPC to service producer network |
| Service exposure | Individual supported services or service groups | Supported managed services |
| Addressing | Consumer-side endpoint IP for applicable configurations | Allocated address ranges for service networking |
| Typical use | Private service consumption and publication | Private connectivity to supported managed services |

Choose the technology based on the target service's supported connectivity model.

# 🗁 Private DNS and Name Resolution

Private connectivity depends heavily on correct DNS configuration.

Applications commonly connect using a service hostname:

```text
database.example.internal
```

The hostname must resolve to the correct private endpoint address from the consumer's network.

A simplified resolution path:

```mermaid
flowchart TD
    APP["Application"]
    DNS["DNS Resolver"]
    PRIVATE["Private DNS Zone"]
    IP["Private Endpoint IP"]
    CONNECT["Private Service Connection"]
    SERVICE["Target Service"]

    APP --> DNS
    DNS --> PRIVATE
    PRIVATE --> IP
    APP --> CONNECT
    IP --> CONNECT
    CONNECT --> SERVICE
```

Important DNS considerations:

* Use the provider-recommended private DNS zone names.
* Ensure private zones are linked or authorized for the consumer network.
* Configure DNS forwarding where centralized DNS infrastructure is used.
* Avoid conflicting public and private DNS records.
* Validate DNS from the actual application environment.
* Understand how DNS caching affects endpoint changes.
* Ensure hybrid DNS resolvers can reach the appropriate private DNS infrastructure.

Private DNS resolution alone does not establish network connectivity. Routes, endpoint state, firewall rules, and service authorization must also be correct.

# 🗁 Cross-Account and Cross-Organization Connectivity

Private Link is useful when services are operated by different cloud accounts, subscriptions, or organizations.

For example:

* A SaaS provider exposes an application privately.
* A customer creates a private endpoint.
* The provider approves the connection.
* The customer's application accesses the service through its private network.

This model reduces the need for direct VPC or VNet peering between organizations.

```mermaid
flowchart LR
    subgraph OrganizationA["Customer Organization"]
        APP["Customer Application"]
        PE["Private Endpoint"]
        APP --> PE
    end

    subgraph OrganizationB["Service Provider Organization"]
        SERVICE["Published Service"]
        BACKEND["Provider Backend"]
        SERVICE --> BACKEND
    end

    PE -->|"Private Service Connection"| SERVICE
```

Benefits include:

* Reduced network coupling.
* Independent IP address management.
* Better organizational isolation.
* Centralized provider-side service management.
* More controlled consumer onboarding.
* Reduced need for broad network peering.

Cross-organization connectivity still requires service-level authentication and authorization.

# 🗁 Private Link vs VPC Peering

Private Link and VPC peering solve different networking problems.

| Characteristic | Private Link | VPC Peering |
|---|---|---|
| Primary purpose | Private service consumption | Private network-to-network connectivity |
| Network exposure | Specific supported services | Routes between peer networks |
| IP overlap | Often avoids direct address-space dependency | Overlapping CIDRs generally prevent peering |
| Consumer access | Published service endpoint | Reachable peer-network addresses |
| Transitive routing | Not general-purpose transitive routing | Generally non-transitive |
| Isolation | Service-oriented isolation | Network-level connectivity |

Use Private Link when consumers need access to specific services.

Use peering when workloads require broader private IP connectivity between networks.

# 🗁 Private Link vs VPN

| Characteristic | Private Link | VPN |
|---|---|---|
| Primary purpose | Private access to supported services | Encrypted network connectivity |
| Connectivity scope | Specific services | Network prefixes or routed traffic |
| Encryption | Depends on the service and platform implementation | IPsec or another VPN protocol |
| Routing | Platform-managed service path | VPN tunnel routing |
| Typical use | Managed services and published applications | Hybrid networks and remote access |

Private Link and VPN can complement each other. For example, an on-premises network may use a VPN to reach a cloud VPC that contains a private endpoint.

# 🗁 Network and Security Considerations

Private connectivity should be designed as part of a complete security architecture.

**Network controls**

* Place private endpoints in appropriate subnets.
* Restrict which workloads can connect to endpoint addresses.
* Review routing and network segmentation.
* Avoid unnecessary broad network access.
* Validate cross-region and hybrid connectivity support.

**Identity controls**

* Use IAM roles, managed identities, or service accounts.
* Apply least-privilege permissions.
* Separate endpoint creation permissions from application access permissions.
* Review provider-side consumer authorization.

**Service controls**

* Require application authentication.
* Apply resource-level authorization.
* Restrict public access where private-only access is required.
* Monitor service requests and authentication failures.

**Operational controls**

* Track endpoint connection states.
* Monitor endpoint and backend health.
* Document DNS dependencies.
* Maintain endpoint ownership and lifecycle records.
* Review unused endpoints and stale connections.

# 🗁 Monitoring and Troubleshooting

Private connectivity problems commonly originate from DNS, endpoint configuration, authorization, routing, or provider-side service health.

| Problem | Possible cause | Investigation |
|---|---|---|
| DNS returns public IP | Private DNS not configured or linked | Inspect DNS records and resolver configuration |
| DNS returns incorrect private IP | Stale or conflicting DNS records | Validate zone records and caches |
| Connection timeout | Endpoint unavailable or network controls blocking traffic | Inspect endpoint status, security rules, and routes |
| Connection rejected | Provider has not approved the connection | Inspect endpoint connection status |
| Authentication failure | Missing identity or resource permissions | Review IAM and application authorization |
| Service unavailable | Provider backend or load balancer failure | Inspect provider-side health checks |
| Connection works in one subnet only | DNS or network policy differs between subnets | Compare effective network configuration |
| Public access still works | Public endpoint remains enabled | Review target service public network access settings |

**AWS investigation**

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-0123456789abcdef0
```

```bash
aws ec2 describe-vpc-endpoint-connections
```

**Azure investigation**

```bash
az network private-endpoint list \
  --resource-group my-resource-group \
  --output table
```

```bash
az network private-endpoint-connection list \
  --id RESOURCE_ID \
  --output table
```

**Google Cloud investigation**

```bash
gcloud compute forwarding-rules list \
  --filter="region:(us-central1)"
```

```bash
gcloud compute service-attachments list \
  --region=us-central1
```

**DNS investigation**

Linux:

```bash
dig service.example.com
```

```bash
nslookup service.example.com
```

Windows:

```powershell
Resolve-DnsName service.example.com
```

**Connectivity investigation**

Linux:

```bash
nc -vz PRIVATE_ENDPOINT_IP 443
```

```bash
curl -v https://service.example.com
```

Windows:

```powershell
Test-NetConnection service.example.com -Port 443
```

A successful TCP connection confirms transport-layer reachability, not successful application authentication or authorization.

# 🗁 Best Practices

* Prefer private connectivity for sensitive internal service integrations.
* Use provider-supported endpoint architectures.
* Keep endpoint permissions limited to trusted consumers.
* Use private DNS instead of hardcoding endpoint IP addresses.
* Verify private DNS resolution from every application network.
* Disable public service access when the architecture requires private-only access and the service supports it.
* Apply service-level authentication independently of network isolation.
* Monitor endpoint status and provider backend health.
* Document cross-account and cross-organization dependencies.
* Avoid unnecessary endpoint duplication.
* Design for availability across supported zones and regions.
* Review cloud-provider service limitations before implementation.
* Automate endpoint provisioning and policy configuration with infrastructure as code.
* Test both successful and denied access paths.

# 🗁 Practical Lab: Build a Private Service Connection

**Objective**

Create a private service connection between two independently managed cloud networks.

The lab uses a provider-consumer architecture and can be implemented with AWS PrivateLink, Azure Private Link, or Google Cloud Private Service Connect.

**Architecture**

```mermaid
flowchart TB
    subgraph Consumer["Consumer Environment"]
        CLIENT["Client VM"]
        ENDPOINT["Private Endpoint"]
        CLIENT --> ENDPOINT
    end

    subgraph Provider["Provider Environment"]
        SERVICE["Published Service"]
        APP["Backend Application"]
        SERVICE --> APP
    end

    ENDPOINT -->|"Private Connection"| SERVICE
```

**Step 1: Prepare the provider environment**

* Create a provider network.
* Deploy a test application.
* Expose the application through the cloud-provider-supported load-balancing architecture.
* Verify that the backend is healthy.

**Step 2: Publish the service**

* Configure the provider-side endpoint service, Private Link Service, or service attachment.
* Define permitted consumers.
* Configure connection approval where supported.
* Record the service identifier.

**Step 3: Prepare the consumer environment**

* Create a separate consumer network.
* Deploy a client VM or application.
* Reserve an appropriate private IP address if required.
* Configure the necessary endpoint subnet and security controls.

**Step 4: Create the private endpoint**

* Reference the provider's published service.
* Create the consumer-side endpoint.
* Complete provider approval if required.
* Verify that the endpoint reaches an available state.

**Step 5: Configure DNS**

* Create or associate the required private DNS zone.
* Configure the service hostname.
* Verify that the hostname resolves to the private endpoint address.

**Step 6: Test connectivity**

```bash
nslookup service.example.com
```

```bash
nc -vz service.example.com 443
```

```bash
curl -v https://service.example.com
```

**Step 7: Validate isolation**

* Test access from the authorized consumer network.
* Test access from an unauthorized network.
* Verify that service-level authentication is enforced.
* Review provider-side connection and application logs.

**Step 8: Document the implementation**

Record:

* Provider and consumer network identifiers.
* Published service identifier.
* Private endpoint identifier and IP address.
* DNS zone and hostname.
* Connection approval status.
* Security policies.
* Monitoring and troubleshooting procedures.

# 🗁 Knowledge Check

1. What problem does Private Link solve?
2. What are the roles of a service provider and service consumer?
3. How does AWS PrivateLink use interface endpoints?
4. What is the purpose of an Azure Private Endpoint?
5. What is a Google Cloud service attachment?
6. Why is private DNS important for Private Link?
7. Does creating a private endpoint automatically disable public access?
8. How does Private Link differ from VPC peering?
9. Why does private connectivity not eliminate the need for IAM?
10. What should be checked when a private endpoint resolves correctly but connections time out?

# 🗁 Summary

Private Link provides private service-to-service connectivity without requiring consumers to expose their traffic through publicly reachable service endpoints.

The major implementations are:

* AWS PrivateLink.
* Azure Private Link.
* Google Cloud Private Service Connect.

Although their implementation details differ, they share several architectural principles:

* Service-provider and service-consumer separation.
* Private endpoint-based connectivity.
* Controlled service exposure.
* Private DNS integration.
* Independent identity and authorization controls.

A successful Private Link implementation requires more than creating an endpoint. DNS, network policies, service permissions, provider health, and operational monitoring must work together.
