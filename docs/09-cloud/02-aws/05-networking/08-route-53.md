# Amazon Route 53

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service provided by AWS.

It translates human-readable domain names into IP addresses and helps route internet traffic to applications and infrastructure.

For example, when a user visits:

```text
www.example.com
```

DNS resolves the domain name to an IP address or another DNS target so the user's browser can connect to the appropriate server.

Amazon Route 53 provides several capabilities:

* Domain registration.
* DNS hosting and management.
* DNS record configuration.
* Health checks.
* DNS-based traffic routing.
* Failover routing.
* Private DNS resolution inside VPCs.
* Integration with AWS services such as CloudFront, Elastic Load Balancing, and S3.

Route 53 is designed to provide reliable DNS infrastructure for applications running on AWS and other environments.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What DNS is and how it works.
* What Amazon Route 53 provides.
* Hosted zones and DNS records.
* Public and private hosted zones.
* Common DNS record types.
* DNS routing policies.
* Health checks and failover.
* Domain registration and delegation.
* Route 53 configuration using AWS Console and CLI.
* Route 53 troubleshooting and best practices.

# 🗁 DNS Fundamentals

### 🖆 What Is DNS?

The Domain Name System (DNS) is a distributed naming system that translates domain names into information required to locate network resources.

Computers communicate using IP addresses, but people generally use domain names because they are easier to remember.

Example:

```text
Domain:
www.example.com

IPv4 Address:
203.0.113.10
```

DNS allows users to access services using domain names instead of remembering IP addresses.

### 🖆 How DNS Resolution Works

When a user enters a domain name into a browser, the operating system and browser attempt to resolve that name.

A simplified DNS resolution process:

```mermaid
flowchart TD
    A[User Enters Domain] --> B[Browser and OS DNS Cache]
    B -->|Cache Miss| C[Recursive DNS Resolver]
    C --> D[Root DNS Server]
    D --> E[Top-Level Domain Server]
    E --> F[Authoritative DNS Server]
    F --> G[DNS Record Response]
    G --> H[Client Receives IP Address]
    H --> I[Browser Connects to Server]
```

The resolver may cache DNS responses according to their Time to Live (TTL).

### 🖆 DNS Hierarchy

DNS uses a hierarchical structure.

Example:

```text
                    .
                 Root
                   |
                  com
                   |
                example
                   |
                  www
```

For the domain:

```text
www.example.com
```

* `.` is the DNS root.
* `com` is the top-level domain.
* `example` is the registered domain label.
* `www` is a subdomain or host label.

### 🖆 DNS Components

| Component | Description |
|---|---|
| DNS Resolver | Finds DNS information on behalf of clients |
| Root Server | Directs resolvers toward top-level domain servers |
| TLD Server | Provides information about domains under a top-level domain |
| Authoritative DNS Server | Provides authoritative records for a domain |
| DNS Cache | Stores previously resolved DNS information |
| DNS Record | Defines information associated with a domain name |

### 🖆 Recursive and Authoritative DNS

**Recursive DNS Resolver**

A recursive resolver searches for DNS information on behalf of a client.

Examples include public DNS resolvers and ISP-provided DNS resolvers.

**Authoritative DNS Server**

An authoritative DNS server stores and provides the actual DNS records for a domain.

Amazon Route 53 can host authoritative DNS records for domains through hosted zones.

# 🗁 Amazon Route 53 Fundamentals

### 🖆 What Is Amazon Route 53?

Amazon Route 53 is AWS's managed DNS service.

It provides authoritative DNS hosting and can direct users to infrastructure based on configured routing policies.

Example architecture:

```mermaid
flowchart TD
    A[User] --> B[DNS Resolver]
    B --> C[Amazon Route 53]
    C --> D[DNS Record]
    D --> E[Application Endpoint]
```

Route 53 can route users to:

* EC2 instances.
* Elastic Load Balancers.
* CloudFront distributions.
* S3 website endpoints.
* API Gateway endpoints.
* Other public or private infrastructure.

### 🖆 Why Is It Called Route 53?

The service is named after DNS port 53.

DNS commonly uses:

* UDP port 53 for standard queries.
* TCP port 53 for responses or operations requiring TCP, including zone transfers and larger DNS exchanges.

Route 53 provides DNS functionality and additional traffic-routing capabilities.

### 🖆 Route 53 Features

| Feature | Purpose |
|---|---|
| Domain Registration | Register domain names |
| DNS Hosting | Manage DNS records |
| Hosted Zones | Store DNS records for a domain |
| Routing Policies | Control how DNS queries are answered |
| Health Checks | Monitor endpoint availability |
| Failover Routing | Direct traffic away from unhealthy endpoints |
| Private DNS | Resolve names inside associated VPCs |
| Alias Records | Route domain names to supported AWS resources |

# 🗁 Hosted Zones

### 🖆 What Is a Hosted Zone?

A hosted zone is a container for DNS records associated with a domain name.

For example:

```text
example.com
```

A hosted zone can contain records such as:

```text
example.com
www.example.com
api.example.com
mail.example.com
```

Route 53 supports two main hosted-zone types:

* Public hosted zones.
* Private hosted zones.

### 🖆 Public Hosted Zone

A public hosted zone contains DNS records that are publicly resolvable through the internet's DNS infrastructure.

Example:

```text
Domain: example.com

Records:
www.example.com
api.example.com
mail.example.com
```

A public hosted zone is suitable for internet-facing applications.

### 🖆 Public Hosted Zone Architecture

```mermaid
flowchart TD
    A[Internet User] --> B[Public DNS Resolver]
    B --> C[Route 53 Public Hosted Zone]
    C --> D[Public DNS Record]
    D --> E[Public Application Endpoint]
```

### 🖆 Private Hosted Zone

A private hosted zone contains DNS records that can be resolved from associated VPCs.

It is commonly used for internal applications and private infrastructure.

Example:

```text
internal.example.com

Records:
api.internal.example.com
database.internal.example.com
cache.internal.example.com
```

These names are intended for internal resolution rather than public internet access.

### 🖆 Private Hosted Zone Architecture

```mermaid
flowchart TD
    A[AWS VPC] --> B[Amazon Route 53 Resolver]
    B --> C[Private Hosted Zone]
    C --> D[Internal DNS Record]
    D --> E[Private Application]
```

### 🖆 Public vs Private Hosted Zones

| Feature | Public Hosted Zone | Private Hosted Zone |
|---|---|---|
| DNS visibility | Public DNS | Associated VPCs |
| Typical purpose | Internet-facing services | Internal services |
| VPC association | Not required | Required |
| Example | `www.example.com` | `db.internal.example.com` |
| Public resolution | Yes | No, not through the public hosted zone |

### 🖆 Hosted Zone Names

A hosted zone is created for a domain or subdomain.

Examples:

```text
example.com
dev.example.com
internal.example.com
```

A separate hosted zone can be created for a subdomain when independent DNS administration is required.

# 🗁 DNS Records

### 🖆 What Is a DNS Record?

A DNS record defines information associated with a domain name.

It tells DNS resolvers how to handle queries for a particular name.

Example:

```text
Name: www.example.com
Type: A
Value: 203.0.113.10
TTL: 300
```

This record maps the domain name to an IPv4 address.

### 🖆 Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| CNAME | Maps a name to another DNS name |
| MX | Defines mail exchange servers |
| TXT | Stores text information |
| NS | Identifies authoritative name servers |
| SOA | Defines authoritative zone information |
| SRV | Specifies service location and port |
| PTR | Supports reverse DNS lookups |
| CAA | Specifies which certificate authorities may issue certificates for a domain |

### 🖆 A Record

An A record maps a domain name to an IPv4 address.

Example:

```text
Name: www.example.com
Type: A
Value: 203.0.113.10
TTL: 300
```

Use A records when a hostname needs to resolve directly to an IPv4 address.

### 🖆 AAAA Record

An AAAA record maps a domain name to an IPv6 address.

Example:

```text
Name: ipv6.example.com
Type: AAAA
Value: 2001:db8::10
TTL: 300
```

Use AAAA records when a service is accessible over IPv6.

### 🖆 CNAME Record

A CNAME record maps one DNS name to another DNS name.

Example:

```text
Name: www.example.com
Type: CNAME
Value: example.com
TTL: 300
```

The DNS resolver follows the target name to obtain its final resolution.

A CNAME cannot coexist with other record types at the same name in a conventional DNS zone. The zone apex also has special restrictions and cannot use a standard CNAME record.

### 🖆 MX Record

An MX record specifies which mail servers receive email for a domain.

Example:

```text
Name: example.com
Type: MX
Priority: 10
Value: mail.example.com
```

Lower numerical priority values are preferred.

A domain can have multiple MX records for mail-server preference and redundancy.

### 🖆 TXT Record

TXT records store text-based information associated with a domain.

Common uses include:

* SPF-related email configuration.
* Domain ownership verification.
* DKIM public-key information.
* DMARC policy information.
* Third-party service verification.

Example:

```text
Name: example.com
Type: TXT
Value: "v=spf1 include:example.net -all"
```

### 🖆 NS Record

NS records identify the authoritative name servers for a DNS zone.

When a public domain uses Route 53, the hosted zone contains a set of assigned Route 53 name servers.

The domain's registrar or parent DNS zone must delegate the domain to the appropriate name servers.

### 🖆 SOA Record

The Start of Authority record contains administrative information about a DNS zone.

It includes information such as:

* Primary authoritative server.
* Responsible party.
* Serial number.
* Refresh interval.
* Retry interval.
* Expiration interval.
* Negative caching information.

Route 53 creates and manages the SOA record for hosted zones.

### 🖆 CAA Record

A CAA record specifies which certificate authorities are authorized to issue certificates for a domain.

Example:

```text
example.com. IN CAA 0 issue "letsencrypt.org"
```

This allows the specified certificate authority to issue certificates, subject to its own validation requirements.

# 🗁 Alias Records

### 🖆 What Is an Alias Record?

An Alias record is a Route 53-specific feature that allows a DNS name to point to supported AWS resources or another supported DNS target.

Alias records can be used at the zone apex, where standard CNAME records cannot be used.

Example:

```text
example.com
    |
    v
Application Load Balancer
    |
    v
Application Servers
```

Alias records can target supported resources such as:

* Application Load Balancers.
* Network Load Balancers.
* CloudFront distributions.
* S3 website endpoints.
* API Gateway endpoints.
* Other supported Route 53 records.

### 🖆 Alias vs CNAME

| Feature | Alias | CNAME |
|---|---|---|
| AWS-specific | Yes | No |
| Zone apex support | Yes, for supported targets | No |
| Points to AWS resources | Yes, for supported targets | Can point to DNS names |
| DNS query charge | Alias queries to selected AWS resources are generally free | Standard DNS query pricing applies |
| Target | Supported AWS resources or records | Another DNS name |

### 🖆 Alias Record Example

Suppose an application uses an Application Load Balancer.

```text
Domain:
example.com

Target:
my-app-alb.us-east-1.elb.amazonaws.com
```

A Route 53 Alias record can direct the domain to the load balancer.

The DNS client resolves the domain to the appropriate endpoint addresses.

# 🗁 Time to Live (TTL)

### 🖆 What Is TTL?

Time to Live (TTL) determines how long a DNS resolver may cache a DNS record.

It is measured in seconds.

Example:

```text
Name: www.example.com
Type: A
Value: 203.0.113.10
TTL: 300
```

A TTL of 300 means a resolver may cache the response for up to five minutes.

### 🖆 Low TTL

Advantages:

* Changes can propagate to caches more quickly after expiration.
* Useful for planned infrastructure changes.
* Suitable for records that change frequently.

Disadvantages:

* More DNS queries may reach authoritative DNS infrastructure.
* Increased query volume may affect costs for applicable records.
* Does not guarantee immediate global propagation.

### 🖆 High TTL

Advantages:

* Reduces repeated DNS queries.
* Improves cache efficiency.
* Useful for stable infrastructure.

Disadvantages:

* Changes may take longer to appear in resolver caches.
* Failover and migration changes may take longer to be observed by clients.

### 🖆 TTL Planning

| Use Case | Example TTL |
|---|---:|
| Frequently changing endpoint | 60 seconds |
| General application record | 300 seconds |
| Stable production endpoint | 3600 seconds |
| Rarely changing record | 86400 seconds |

These are example values, not mandatory settings.

# 🗁 Route 53 Routing Policies

### 🖆 What Are Routing Policies?

Routing policies determine how Route 53 responds to DNS queries when multiple endpoints or routing options are configured.

They help distribute traffic, direct users to appropriate endpoints, and support application availability.

Route 53 supports several routing policies:

* Simple routing.
* Weighted routing.
* Latency-based routing.
* Failover routing.
* Geolocation routing.
* Geoproximity routing.
* IP-based routing.
* Multivalue answer routing.

The routing policy determines the DNS response. It does not directly proxy application traffic.

### 🖆 Simple Routing Policy

Simple routing directs a DNS query to a single configured resource or returns configured values for the record.

Example:

```text
www.example.com
        |
        v
203.0.113.10
```

Use simple routing for straightforward DNS configurations.

A simple record can contain multiple values, but Route 53 does not provide the same endpoint health-based selection behavior as multivalue answer routing.

### 🖆 Weighted Routing Policy

Weighted routing distributes DNS responses according to configured weights.

Example:

```text
Endpoint A: Weight 80
Endpoint B: Weight 20
```

The approximate distribution is:

```text
Endpoint A: 80%
Endpoint B: 20%
```

Use weighted routing for:

* Gradual application deployments.
* A/B testing.
* Traffic distribution.
* Migration between environments.
* Canary releases.

Example:

```mermaid
flowchart TD
    A[DNS Query] --> B[Route 53 Weighted Routing]
    B -->|Weight 80| C[Application A]
    B -->|Weight 20| D[Application B]
```

Weighted routing controls DNS answer distribution, not exact request distribution. Resolver caching and client behavior can affect actual traffic proportions.

### 🖆 Latency-Based Routing Policy

Latency-based routing directs users to the AWS Region expected to provide the lowest network latency based on AWS latency measurements.

Example:

```text
User in Asia
    |
    v
Asia Region

User in Europe
    |
    v
Europe Region

User in North America
    |
    v
North America Region
```

Use latency-based routing for globally distributed applications where response time is important.

### 🖆 Latency-Based Routing Architecture

```mermaid
flowchart TD
    A[Global Users] --> B[Route 53]
    B --> C[Latency Evaluation]
    C --> D[Asia Region]
    C --> E[Europe Region]
    C --> F[North America Region]
```

### 🖆 Failover Routing Policy

Failover routing directs traffic to a primary resource under normal conditions and a secondary resource when the primary is considered unhealthy.

Example:

```text
                 Route 53
                    |
             Primary Health Check
                /        \
           Healthy      Unhealthy
              |             |
              v             v
        Primary Server  Secondary Server
```

Use failover routing for:

* Disaster recovery.
* High availability.
* Backup application environments.
* Regional service continuity.

Failover depends on the configured health-check and routing behavior. DNS caching can delay how quickly clients observe a changed answer.

### 🖆 Geolocation Routing Policy

Geolocation routing selects DNS responses based on the geographic location of the DNS query source.

Example:

```text
Users from Asia
       |
       v
Asia Application

Users from Europe
       |
       v
Europe Application

Users from North America
       |
       v
North America Application
```

Use geolocation routing when applications need location-specific behavior.

For example:

* Regional content delivery.
* Geographic compliance requirements.
* Language-specific endpoints.
* Region-specific application deployments.

Configure a default location response when appropriate for queries that do not match a configured geographic location.

### 🖆 Geoproximity Routing Policy

Geoproximity routing directs traffic based on the geographic location of users and resources.

It supports a bias value that can expand or shrink the geographic area from which traffic is directed to a particular resource.

Use geoproximity routing when you need more control over geographic traffic distribution than basic geolocation routing provides.

Route 53 Traffic Flow can be used to configure advanced routing policies.

### 🖆 IP-Based Routing Policy

IP-based routing selects responses based on the source IP address range of the DNS query.

Administrators define CIDR collections and associate them with specific endpoints.

Use cases include:

* Routing traffic from specific networks.
* Enterprise network segmentation.
* ISP-specific routing behavior.
* Network-based application policies.

### 🖆 Multivalue Answer Routing Policy

Multivalue answer routing allows Route 53 to return multiple healthy records in response to DNS queries.

Example:

```text
api.example.com

Server A
Server B
Server C
```

Route 53 can return multiple healthy values, with health-check integration where configured.

Use multivalue answer routing for simple DNS-level distribution across multiple endpoints.

It is not a replacement for a load balancer.

### 🖆 Routing Policy Comparison

| Policy | Main Purpose |
|---|---|
| Simple | Basic DNS resolution |
| Weighted | Distribute DNS responses by weight |
| Latency-based | Direct users toward lower-latency Regions |
| Failover | Switch between primary and secondary resources |
| Geolocation | Route based on geographic location |
| Geoproximity | Route based on geographic proximity and bias |
| IP-based | Route based on source IP ranges |
| Multivalue answer | Return multiple healthy DNS values |

# 🗁 Health Checks

### 🖆 What Is a Route 53 Health Check?

A Route 53 health check monitors the availability and responsiveness of an endpoint or other supported health-check target.

Health checks can be used with routing policies to influence which DNS records are returned.

Examples of monitored endpoints:

* Public web servers.
* Application endpoints.
* Network endpoints.
* Other supported health-check targets.

### 🖆 Health Check Types

Route 53 supports health-check configurations including:

**Endpoint Health Checks**

Monitor an endpoint using supported protocols such as:

* HTTP.
* HTTPS.
* TCP.

**Calculated Health Checks**

Combine the health status of multiple health checks using configured evaluation rules.

**CloudWatch Alarm-Based Health Checks**

Use the state of a CloudWatch alarm to determine health status.

### 🖆 Endpoint Health Check Example

Suppose an application runs on two endpoints:

```text
Primary:
203.0.113.10

Secondary:
198.51.100.20
```

Route 53 monitors the primary endpoint.

If the primary endpoint becomes unhealthy, a failover routing configuration can direct new DNS responses toward the secondary endpoint.

### 🖆 Health Check Architecture

```mermaid
flowchart TD
    A[Route 53 Health Checkers] --> B[Primary Endpoint]
    B --> C{Endpoint Healthy?}
    C -->|Yes| D[Primary DNS Response]
    C -->|No| E[Failover DNS Response]
    E --> F[Secondary Endpoint]
```

### 🖆 Health Check Considerations

* Ensure the endpoint is reachable by health checkers.
* Configure the correct protocol and port.
* Use an appropriate health-check path.
* Configure thresholds based on application requirements.
* Avoid treating a single application component as proof of overall system health.
* Review health-check status and failure reasons.
* Understand the effect of DNS caching on failover.

# 🗁 Domain Registration

### 🖆 What Is Domain Registration?

Domain registration is the process of obtaining the rights to use a domain name for a specified registration period.

Amazon Route 53 provides domain registration and management capabilities for supported top-level domains.

Example:

```text
example.com
```

After registration, you can configure its DNS records using a public hosted zone.

### 🖆 Register a Domain Using AWS Console

1. Open the AWS Management Console.
2. Navigate to Route 53.
3. Select Registered domains.
4. Choose Register domain.
5. Search for the desired domain.
6. Select an available domain.
7. Provide the required registrant contact information.
8. Review the registration details.
9. Complete the registration process.

Domain availability, supported extensions, pricing, and registration requirements vary.

### 🖆 Domain Registration vs DNS Hosting

These are separate functions.

| Function | Purpose |
|---|---|
| Domain Registration | Registers the domain name |
| DNS Hosting | Stores and serves DNS records |
| Domain Delegation | Directs DNS queries to authoritative name servers |

A domain can be registered with one registrar and use Route 53 for DNS hosting.

Likewise, a domain registered through Route 53 can use another DNS provider.

# 🗁 DNS Delegation and Name Servers

### 🖆 What Is DNS Delegation?

DNS delegation allows a parent DNS zone to direct queries for a domain or subdomain to another authoritative DNS zone.

For example:

```text
example.com
    |
    v
dev.example.com
```

The parent zone can delegate `dev.example.com` to a separate set of authoritative name servers.

### 🖆 Route 53 Name Servers

When a public hosted zone is created, Route 53 assigns a set of authoritative name servers.

Example:

```text
ns-100.awsdns-10.com
ns-200.awsdns-20.net
ns-300.awsdns-30.org
ns-400.awsdns-40.co.uk
```

These are illustrative names.

The actual assigned name servers must be taken from the hosted zone's NS record.

### 🖆 Configuring Domain Delegation

For a domain registered outside Route 53:

1. Create a public hosted zone in Route 53.
2. Copy the assigned name servers.
3. Open the domain registrar's DNS or nameserver settings.
4. Replace the existing authoritative name servers with the Route 53 name servers.
5. Save the changes.
6. Verify DNS resolution.

For a domain registered through Route 53, configure the domain's delegation using the appropriate hosted-zone and domain settings.

### 🖆 Subdomain Delegation

Suppose the main domain is:

```text
example.com
```

You want a separate team to manage:

```text
dev.example.com
```

A possible setup:

```text
Parent Hosted Zone:
example.com

Child Hosted Zone:
dev.example.com
```

The parent zone contains an NS record for the child zone that points to the child hosted zone's assigned name servers.

# 🗁 Route 53 Private DNS and VPC Integration

### 🖆 Private DNS Resolution

Route 53 private hosted zones allow internal applications to resolve domain names without exposing those names through public DNS.

Example:

```text
database.internal
api.internal
cache.internal
```

These names can resolve to private IP addresses within associated VPCs.

### 🖆 Associate a Private Hosted Zone with a VPC

A private hosted zone must be associated with one or more VPCs.

The VPC must have DNS resolution enabled for private hosted-zone resolution to work as expected.

The VPC's DNS hostnames setting is also relevant when using DNS names for supported AWS resources.

### 🖆 Private DNS Architecture

```mermaid
flowchart TD
    A[Application EC2] --> B[Amazon Route 53 Resolver]
    B --> C[Private Hosted Zone]
    C --> D[database.internal]
    D --> E[Private Database IP]
```

### 🖆 Cross-VPC DNS

Private hosted zones can be associated with multiple VPCs, subject to supported account, Region, and authorization requirements.

This allows applications in different VPCs to resolve shared internal DNS names.

For more complex network environments, Route 53 Resolver endpoints and forwarding rules can support DNS resolution between VPCs and external networks.

# 🗁 Route 53 Resolver

### 🖆 What Is Route 53 Resolver?

Amazon Route 53 Resolver provides DNS resolution for resources inside Amazon VPCs.

It supports DNS queries for:

* Public domain names.
* Private hosted zones.
* VPC-specific DNS names.
* DNS forwarding between AWS and external networks.

### 🖆 Inbound Resolver Endpoint

An inbound Resolver endpoint allows DNS queries from networks outside a VPC to enter the VPC's Route 53 Resolver.

Example:

```text
On-Premises Network
        |
        v
Inbound Resolver Endpoint
        |
        v
Route 53 Resolver
        |
        v
Private Hosted Zone
```

Use inbound endpoints when on-premises systems need to resolve private DNS names hosted in AWS.

### 🖆 Outbound Resolver Endpoint

An outbound Resolver endpoint allows DNS queries originating in a VPC to be forwarded to DNS servers outside the VPC.

Example:

```text
EC2 Instance
      |
      v
Route 53 Resolver
      |
      v
Outbound Resolver Endpoint
      |
      v
On-Premises DNS Server
```

Use outbound endpoints when AWS workloads need to resolve names managed by an external DNS infrastructure.

### 🖆 Resolver Forwarding Rules

Resolver rules define how DNS queries for particular domains should be forwarded.

Example:

```text
Domain:
corp.example.com

Forward to:
10.10.0.10
10.10.0.11
```

Queries for the configured domain can be forwarded to the specified DNS servers through an outbound Resolver endpoint.

### 🖆 Resolver Use Cases

* Hybrid cloud DNS.
* On-premises to AWS private DNS resolution.
* AWS to on-premises DNS forwarding.
* Centralized DNS management.
* Shared internal DNS infrastructure.

# 🗁 Configuring Route 53 Using AWS Console

### 🖆 Create a Public Hosted Zone

1. Open the AWS Management Console.
2. Navigate to Route 53.
3. Select Hosted zones.
4. Choose Create hosted zone.
5. Enter the domain name.
6. Select Public hosted zone.
7. Choose Create hosted zone.

Route 53 creates the hosted zone and assigns authoritative name servers.

### 🖆 Create an A Record

1. Open the hosted zone.
2. Choose Create record.
3. Enter the record name.
4. Select A as the record type.
5. Enter the IPv4 address.
6. Configure the TTL.
7. Choose Create records.

Example:

```text
Record name: www
Record type: A
Value: 203.0.113.10
TTL: 300
```

### 🖆 Create an Alias Record

1. Open the hosted zone.
2. Choose Create record.
3. Enter the record name.
4. Select the appropriate record type.
5. Enable Alias.
6. Select the supported AWS resource.
7. Choose the target resource.
8. Create the record.

### 🖆 Create a Private Hosted Zone

1. Open Route 53.
2. Select Hosted zones.
3. Choose Create hosted zone.
4. Enter an internal domain name.
5. Select Private hosted zone.
6. Choose the VPC to associate.
7. Create the hosted zone.

### 🖆 Create a Health Check

1. Open Route 53.
2. Select Health checks.
3. Choose Create health check.
4. Select the health-check type.
5. Configure the endpoint or monitoring target.
6. Set the protocol, port, and path where applicable.
7. Configure the monitoring options.
8. Create the health check.

# 🗁 Route 53 Using AWS CLI

### 🖆 List Hosted Zones

```bash
aws route53 list-hosted-zones
```

### 🖆 Get Hosted Zone Details

```bash
aws route53 get-hosted-zone \
  --id Z123456789EXAMPLE
```

The response includes hosted-zone information and its associated VPCs, if applicable.

### 🖆 List DNS Records

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE
```

### 🖆 Create a Public Hosted Zone

```bash
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference example-com-001
```

The caller reference must be unique for the relevant hosted-zone creation request.

### 🖆 Create an A Record

Route 53 uses a change batch to create or update records.

Create a file named `record.json`:

```json
{
  "Comment": "Create an A record",
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "203.0.113.10"
          }
        ]
      }
    }
  ]
}
```

Apply the change:

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE \
  --change-batch file://record.json
```

### 🖆 Update an Existing A Record

Use `UPSERT` to create a record if it does not exist or update it if it does.

```json
{
  "Comment": "Update an A record",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "198.51.100.20"
          }
        ]
      }
    }
  ]
}
```

Apply it:

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE \
  --change-batch file://record.json
```

### 🖆 Delete a DNS Record

To delete a record, provide the same record definition currently stored in the hosted zone and use the `DELETE` action.

```json
{
  "Comment": "Delete an A record",
  "Changes": [
    {
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "203.0.113.10"
          }
        ]
      }
    }
  ]
}
```

Apply the change:

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE \
  --change-batch file://record.json
```

### 🖆 Create a Private Hosted Zone

```bash
aws route53 create-hosted-zone \
  --name internal.example.com \
  --caller-reference internal-example-001 \
  --hosted-zone-config PrivateZone=true \
  --vpc VPCRegion=us-east-1,VPCId=vpc-0123456789abcdef0
```

### 🖆 Associate Another VPC with a Private Hosted Zone

```bash
aws route53 associate-vpc-with-hosted-zone \
  --hosted-zone-id Z123456789EXAMPLE \
  --vpc VPCRegion=us-west-2,VPCId=vpc-0123456789abcdef1
```

The VPC must meet the service's association requirements. Cross-account associations require the appropriate authorization process.

### 🖆 List Health Checks

```bash
aws route53 list-health-checks
```

### 🖆 Get Health Check Status

```bash
aws route53 get-health-check-status \
  --health-check-id 12345678-1234-1234-1234-123456789012
```

### 🖆 Delete a Health Check

```bash
aws route53 delete-health-check \
  --health-check-id 12345678-1234-1234-1234-123456789012
```

A health check cannot be deleted while it is associated with a DNS record that still references it.

### 🖆 Delete a Hosted Zone

```bash
aws route53 delete-hosted-zone \
  --id Z123456789EXAMPLE
```

A hosted zone must not contain records other than the required SOA and NS records before it can be deleted.

Deleting a hosted zone does not cancel domain registration.

# 🗁 DNS Testing and Troubleshooting

### 🖆 Using nslookup

`nslookup` is a command-line tool for querying DNS servers.

Query a domain:

```bash
nslookup example.com
```

Query a specific record:

```bash
nslookup -type=A example.com
```

Query an MX record:

```bash
nslookup -type=MX example.com
```

Query a specific DNS resolver:

```bash
nslookup example.com 8.8.8.8
```

### 🖆 Using dig

`dig` is a DNS diagnostic tool commonly available on Linux and Unix-like systems.

Query a domain:

```bash
dig example.com
```

Query an A record:

```bash
dig example.com A
```

Query an AAAA record:

```bash
dig example.com AAAA
```

Query an MX record:

```bash
dig example.com MX
```

Query a specific resolver:

```bash
dig @8.8.8.8 example.com
```

Display a concise response:

```bash
dig +short example.com
```

### 🖆 Check Authoritative Name Servers

```bash
dig example.com NS
```

This helps verify which name servers are published for the domain.

### 🖆 Query an Authoritative Name Server

```bash
dig @ns-100.awsdns-10.com example.com A
```

Replace the example name server with one of the actual name servers assigned to the hosted zone.

### 🖆 Using host

```bash
host example.com
```

Query an MX record:

```bash
host -t MX example.com
```

### 🖆 Common DNS Problems

**Domain Does Not Resolve**

Possible causes:

* Incorrect DNS record.
* Incorrect name-server delegation.
* Missing hosted zone.
* Domain registration or delegation issue.
* Resolver cache contains an older response.

Solution:

1. Inspect the hosted zone.
2. Check the required DNS record.
3. Verify the assigned name servers.
4. Verify registrar delegation.
5. Query an authoritative name server.
6. Compare authoritative and recursive responses.

**DNS Resolves to the Wrong IP Address**

Possible causes:

* Incorrect A or AAAA record.
* Multiple records with unexpected values.
* Cached DNS response.
* Incorrect routing policy configuration.

Solution:

1. Query the authoritative name server.
2. Inspect the record values.
3. Check TTL.
4. Verify routing-policy configuration.
5. Query another resolver to compare responses.

**Subdomain Does Not Resolve**

Possible causes:

* Missing record in the parent zone.
* Incorrect child-zone delegation.
* Incorrect NS records.
* Missing record in the child hosted zone.

Solution:

1. Check the parent hosted zone.
2. Verify the delegation records.
3. Check the child hosted zone.
4. Query the child zone's authoritative name servers.

**Private Hosted Zone Does Not Resolve**

Possible causes:

* The VPC is not associated with the hosted zone.
* VPC DNS resolution is disabled.
* The DNS record does not exist.
* Resolver configuration is incorrect.
* A conflicting private hosted zone or Resolver rule affects resolution.

Solution:

1. Verify the VPC association.
2. Check VPC DNS attributes.
3. Verify the record.
4. Inspect Resolver rules.
5. Test resolution from an associated VPC.

**Failover Does Not Occur**

Possible causes:

* Health check is not associated with the record.
* Health check is incorrectly configured.
* The primary endpoint remains healthy according to the check.
* The secondary record is misconfigured.
* DNS caching delays observation of the change.

Solution:

1. Inspect health-check status.
2. Verify endpoint reachability.
3. Check the failover record configuration.
4. Verify the secondary endpoint.
5. Test using authoritative DNS queries.
6. Account for resolver caching.

# 🗁 Route 53 Security and Best Practices

### 🖆 DNS Security

* Use IAM policies to control Route 53 access.
* Restrict who can create, modify, or delete DNS records.
* Protect domain registrar accounts.
* Enable appropriate multi-factor authentication.
* Monitor DNS configuration changes through CloudTrail.
* Review public records for unintended information disclosure.
* Use DNSSEC where supported and appropriate for the domain configuration.

### 🖆 DNS Availability

* Use health checks for important public endpoints.
* Configure failover for critical applications.
* Deploy redundant application endpoints.
* Avoid depending on a single application server.
* Choose TTL values according to operational requirements.
* Test failover behavior before relying on it in production.

### 🖆 DNS Record Management

* Use meaningful record names.
* Keep records organized.
* Remove obsolete records.
* Document record ownership.
* Avoid unnecessary duplicate records.
* Use Alias records for supported AWS resources when appropriate.
* Validate records before production changes.

### 🖆 Routing Policy Selection

Choose the routing policy based on the actual requirement.

| Requirement | Suitable Policy |
|---|---|
| Basic domain resolution | Simple |
| Gradual traffic distribution | Weighted |
| Regional latency optimization | Latency-based |
| Primary and backup endpoints | Failover |
| Geographic content delivery | Geolocation |
| Geographic proximity and bias | Geoproximity |
| Network-based DNS decisions | IP-based |
| Multiple healthy DNS answers | Multivalue answer |

### 🖆 Operational Best Practices

* Use infrastructure as code for repeatable DNS configuration.
* Maintain a record inventory.
* Keep DNS changes under version control.
* Use staged DNS migrations.
* Lower TTL before planned endpoint changes when appropriate.
* Monitor health checks.
* Test DNS resolution from multiple networks and geographic locations.
* Understand the difference between DNS failover and application failover.

# 🗁 Practical Exercises

### 🖆 Exercise: Host a Public Domain

**Objective:** Configure a public domain using Route 53.

Tasks:

1. Register a domain or use a domain you already own.
2. Create a public hosted zone.
3. Copy its assigned name servers.
4. Configure domain delegation.
5. Create an A record.
6. Create a `www` record.
7. Test DNS resolution using `dig` or `nslookup`.

**Expected Result:** The domain resolves to the configured endpoint.

### 🖆 Exercise: Configure an Alias Record

**Objective:** Point a domain to an Application Load Balancer.

Tasks:

1. Create an Application Load Balancer.
2. Create a public hosted zone.
3. Create an Alias record for the domain apex.
4. Select the load balancer as the target.
5. Test DNS resolution.
6. Access the application through the domain.

**Expected Result:** The domain resolves to the load balancer endpoint.

### 🖆 Exercise: Configure Weighted Routing

**Objective:** Distribute DNS responses between two application endpoints.

Tasks:

1. Prepare two application endpoints.
2. Create a weighted record for endpoint A.
3. Assign it a weight of 80.
4. Create a weighted record for endpoint B.
5. Assign it a weight of 20.
6. Query the DNS record repeatedly.
7. Observe the returned endpoints.

**Expected Result:** DNS responses reflect the configured weights over an appropriate sample, subject to resolver caching and query behavior.

### 🖆 Exercise: Configure Failover Routing

**Objective:** Configure primary and secondary DNS endpoints.

Tasks:

1. Prepare a primary endpoint.
2. Prepare a secondary endpoint.
3. Create a health check for the primary.
4. Create a primary failover record.
5. Create a secondary failover record.
6. Verify normal DNS resolution.
7. Simulate a primary endpoint failure.
8. Observe health-check status and DNS responses.

**Expected Result:** Route 53 directs new DNS responses toward the secondary endpoint when the primary is considered unhealthy.

### 🖆 Exercise: Configure Private DNS

**Objective:** Resolve internal application names inside a VPC.

Tasks:

1. Create a private hosted zone.
2. Associate it with a VPC.
3. Create an A record for an internal service.
4. Launch or use an EC2 instance in the associated VPC.
5. Query the internal domain.
6. Verify that it resolves to the private IP address.
7. Test resolution from a VPC that is not associated with the hosted zone.

**Expected Result:** The internal record resolves from the associated VPC and is not publicly available through the public DNS hierarchy.

### 🖆 Exercise: Configure DNS Delegation

**Objective:** Delegate a subdomain to a separate hosted zone.

Tasks:

1. Create a parent public hosted zone.
2. Create a child hosted zone.
3. Copy the child zone's name servers.
4. Add an NS record for the child domain in the parent zone.
5. Create a DNS record in the child zone.
6. Query the child domain.
7. Verify the delegation chain.

**Expected Result:** DNS queries for the subdomain reach the child hosted zone.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is DNS?
2. What is Amazon Route 53?
3. Why is Route 53 associated with port 53?
4. What is a hosted zone?
5. What is the difference between public and private hosted zones?
6. What is an A record?
7. What is an AAAA record?
8. What is a CNAME record?
9. Why can a standard CNAME not be used at the zone apex?
10. What is an Alias record?
11. What is the difference between an Alias record and a CNAME record?
12. What is an MX record?
13. What is a TXT record?
14. What is an NS record?
15. What is a TTL?
16. How does weighted routing work?
17. What is latency-based routing?
18. How does failover routing work?
19. What is the difference between geolocation and geoproximity routing?
20. What is a Route 53 health check?
21. What is DNS delegation?
22. Why must domain name servers be configured correctly?
23. What is Route 53 Resolver?
24. What is the purpose of an inbound Resolver endpoint?
25. What is the purpose of an outbound Resolver endpoint?
26. How can `dig` help troubleshoot DNS problems?
27. How can VPC association affect private hosted-zone resolution?
28. Why does DNS caching affect failover behavior?

### 🖆 Practical Knowledge Check

Design a DNS architecture for a globally accessible application.

Requirements:

```text
Domain:
example.com

Application Regions:
us-east-1
eu-west-1
ap-southeast-1

Requirements:
- Public domain resolution
- Regional application endpoints
- Latency-based routing
- Health checks
- Failover capability
- Internal application DNS
- DNS administration through Route 53
```

Document:

* Public hosted-zone configuration.
* Private hosted-zone configuration.
* Required DNS records.
* Routing policies.
* Health-check configuration.
* Domain delegation.
* TTL strategy.
* DNS testing commands.
* Operational and security considerations.

# 🗁 Summary

Amazon Route 53 is AWS's managed DNS service for domain registration, authoritative DNS hosting, DNS routing, and health monitoring.

Key concepts:

* DNS translates domain names into network information.
* Hosted zones contain DNS records.
* Public hosted zones provide publicly resolvable DNS records.
* Private hosted zones provide DNS resolution within associated VPCs.
* A records map names to IPv4 addresses.
* AAAA records map names to IPv6 addresses.
* CNAME records map one DNS name to another.
* Alias records can target supported AWS resources and work at the zone apex.
* TTL controls how long DNS responses can be cached.
* Routing policies control how Route 53 answers DNS queries.
* Health checks monitor endpoint availability.
* Failover routing supports DNS-based endpoint failover.
* Route 53 Resolver supports DNS resolution and forwarding for VPC environments.
* DNS delegation connects domains to their authoritative name servers.

Route 53 is an important component of AWS application architecture because it connects users and internal services to the correct application endpoints through DNS.
