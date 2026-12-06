# DNS Routing

DNS routing is the process of directing clients toward different application endpoints using DNS responses and routing policies.

Instead of returning the same IP address for every DNS query, a DNS service can select responses according to configured rules.

DNS routing can consider:

* Client geographic location.
* Client network characteristics.
* Endpoint health.
* Application availability.
* Traffic distribution policies.
* Latency measurements.
* Environment or application requirements.

DNS routing is commonly used in cloud architectures for global applications, multi-region deployments, disaster recovery, traffic distribution, and high availability.

# 🗁 What Is DNS Routing?

Traditional DNS resolution returns a configured record for a hostname.

Example:

```text
www.example.com → 203.0.113.10
```

With DNS routing policies, the DNS service can return different records depending on the query context.

Example:

```text
Client in Asia   → Asia Endpoint
Client in Europe → Europe Endpoint
Client in America → America Endpoint
```

```mermaid
flowchart TD
    C[DNS Clients] --> DNS[DNS Routing Service]
    DNS -->|Asia| ASIA[Asia Application Endpoint]
    DNS -->|Europe| EU[Europe Application Endpoint]
    DNS -->|America| US[America Application Endpoint]
```

DNS routing selects DNS answers. It does not directly forward application packets or guarantee that the selected endpoint is reachable.

After receiving a DNS answer, the client establishes a separate connection to the returned endpoint.

# 🗁 DNS Routing vs Network Routing

DNS routing and network routing solve different problems.

| Feature | DNS Routing | Network Routing |
|---|---|---|
| Primary purpose | Select DNS responses | Forward network packets |
| Operating layer | Application-level naming system | Network layer |
| Main information | DNS query and routing policy | Destination IP and routing tables |
| Output | DNS records | Next-hop or forwarding decision |
| Common use | Global application endpoint selection | Communication between networks |
| Example | Route users to a regional endpoint | Route packets through a gateway |

Example DNS routing:

```text
api.example.com → 198.51.100.20
```

Example network routing:

```text
198.51.100.20 → Next Hop: 10.0.0.1
```

DNS routing chooses the destination address. Network routing determines how packets travel toward that address.

# 🗁 DNS Routing Policies

Cloud DNS providers offer different routing policies. Their names and exact behavior vary by provider.

Common approaches include:

**Simple Routing**

Returns a straightforward DNS answer without advanced routing decisions.

Example:

```text
www.example.com → 203.0.113.10
```

Use cases:

* Small websites.
* Static application endpoints.
* Simple infrastructure.
* Applications with one primary endpoint.

**Weighted Routing**

Distributes DNS responses according to configured weights.

Example:

| Endpoint | Weight |
|---|---:|
| Region A | 70 |
| Region B | 30 |

Conceptually, approximately 70% of eligible routing decisions select Region A and 30% select Region B.

Actual traffic percentages can differ because of DNS caching, resolver behavior, client distribution, and TTL values.

```mermaid
flowchart TD
    C[DNS Queries] --> W[Weighted DNS Policy]
    W -->|70% Weight| A[Region A]
    W -->|30% Weight| B[Region B]
```

Common use cases:

* Canary deployments.
* Gradual migrations.
* Regional traffic distribution.
* Capacity-based endpoint selection.

**Latency-Based Routing**

Directs clients toward an endpoint associated with lower measured network latency.

Example:

```text
Client in Asia → Asia Region
Client in Europe → Europe Region
Client in North America → North America Region
```

Latency-based routing is useful for globally distributed applications.

However, DNS provider measurements are not necessarily identical to actual end-user application latency.

**Geolocation Routing**

Routes DNS queries according to the geographic location associated with the client or resolver.

Example:

| Geographic location | DNS destination |
|---|---|
| Asia | Asia endpoint |
| Europe | Europe endpoint |
| North America | North America endpoint |
| Other locations | Default endpoint |

Geolocation routing is useful for regional application delivery and jurisdiction-specific endpoint selection.

It should not be treated as a guarantee of regulatory compliance or data residency. Those requirements must also be enforced through infrastructure and application architecture.

**Geoproximity Routing**

Routes traffic based on the geographic relationship between the client and available endpoints.

Some providers allow administrators to adjust routing preferences using a geographic bias.

A bias can influence the geographic area served by an endpoint.

**Failover Routing**

Directs clients toward a primary endpoint under normal conditions and uses a secondary endpoint when the primary is considered unhealthy.

```mermaid
flowchart TD
    C[DNS Clients] --> DNS[DNS Failover Policy]
    DNS --> H{Primary Healthy?}
    H -->|Yes| P[Primary Region]
    H -->|No| S[Secondary Region]
```

Common use cases:

* Disaster recovery.
* Multi-region availability.
* Backup application endpoints.
* Business continuity.

**Multi-Value Routing**

Returns multiple eligible endpoint addresses in a DNS response.

A client can select one of the returned addresses.

Some providers combine this behavior with health checks to exclude unhealthy endpoints.

**IP-Based Routing**

Selects DNS responses based on the source IP range associated with a query.

This can support network-specific endpoint selection, such as routing users from known corporate networks toward dedicated application endpoints.

Its effectiveness depends on how the DNS provider identifies the query source, including resolver behavior.

# 🗁 DNS Health Checks

DNS health checks help determine whether application endpoints should be included in DNS responses.

A health-check system can monitor:

* HTTP availability.
* HTTPS availability.
* TCP connectivity.
* Application response status.
* Endpoint response time.
* Configured health-check thresholds.

Example:

```mermaid
flowchart TD
    HC[Health Check System] --> P[Primary Endpoint]
    HC --> S[Secondary Endpoint]
    P --> STATUS{Primary Healthy?}
    STATUS -->|Yes| DNS[DNS Returns Primary]
    STATUS -->|No| DNS2[DNS Returns Secondary]
```

Health-check configuration commonly includes:

* Protocol.
* Port.
* Endpoint path.
* Check interval.
* Timeout.
* Failure threshold.
* Success threshold.

A basic HTTP health endpoint might return:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "status": "healthy"
}
```

A successful TCP connection does not necessarily mean the application is functioning correctly.

Application-aware health checks are preferable when the service requires dependency validation.

# 🗁 DNS Failover and Disaster Recovery

DNS failover provides an alternative endpoint when a primary application becomes unavailable.

Consider a multi-region application:

```mermaid
flowchart TD
    USERS[Global Users] --> DNS[DNS Service]
    DNS --> PRIMARY[Primary Region]
    DNS -.->|Failover| SECONDARY[Secondary Region]

    PRIMARY --> PDB[(Primary Database)]
    SECONDARY --> SDB[(Replicated Database)]
```

Normal operation:

```text
api.example.com → Primary Region
```

After primary failure:

```text
api.example.com → Secondary Region
```

A DNS failover architecture must account for:

* Health-check detection time.
* DNS TTL.
* Recursive resolver caching.
* Client-side DNS caching.
* Database replication.
* Application state synchronization.
* Regional capacity.
* Failback procedures.

DNS failover is not instantaneous.

Even after the DNS provider changes the answer, clients and recursive resolvers may continue using previously cached records until their caches expire.

# 🗁 DNS Routing in AWS Route 53

Amazon Route 53 supports multiple routing policies for public hosted zones.

<text>Official documentation: <Link url="https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html" title="Route 53 routing policies"/></text>

Common policies include:

* Simple routing.
* Weighted routing.
* Latency-based routing.
* Failover routing.
* Geolocation routing.
* Geoproximity routing.
* IP-based routing.
* Multivalue answer routing.

**Weighted Routing Example**

Create a weighted record for Region A:

```json
{
  "Comment": "Weighted routing - Region A",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "SetIdentifier": "region-a",
        "Weight": 70,
        "TTL": 60,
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

Create a second weighted record for Region B:

```json
{
  "Comment": "Weighted routing - Region B",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "SetIdentifier": "region-b",
        "Weight": 30,
        "TTL": 60,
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

Apply each record set using:

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456789EXAMPLE \
  --change-batch file://region-a.json
```

Use the corresponding file for Region B.

The records must share the same name and type, but each routing record requires its own unique set identifier.

**Failover Routing**

Route 53 failover routing uses primary and secondary records.

The primary record is associated with a health check or supported resource health evaluation.

When the primary is unhealthy, Route 53 can return the secondary record.

Example conceptual configuration:

```text
api.example.com

Primary:
  Endpoint: 203.0.113.10
  Health: Checked

Secondary:
  Endpoint: 198.51.100.20
  Role: Failover
```

**Latency-Based Routing**

Latency-based records associate endpoints with AWS Regions.

Route 53 uses its latency information to select a suitable regional endpoint.

# 🗁 DNS Routing in Microsoft Azure

Azure DNS provides authoritative DNS hosting and record management. Advanced global application traffic distribution is commonly implemented using Azure Traffic Manager or Azure Front Door, depending on the architecture.

<text>Official documentation: <Link url="https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-overview" title="Azure Traffic Manager overview"/></text>

**Azure Traffic Manager**

Traffic Manager is a DNS-based traffic load balancer.

It returns DNS responses based on configured routing methods.

Common routing methods include:

* Priority.
* Weighted.
* Performance.
* Geographic.
* MultiValue.
* Subnet.

Architecture:

```mermaid
flowchart TD
    C[Global Clients] --> TM[Azure Traffic Manager]
    TM -->|Priority / Performance / Geographic| A[Azure Region A]
    TM -->|Alternative Endpoint| B[Azure Region B]
    TM -->|Alternative Endpoint| C2[External Endpoint]
```

**Create a Traffic Manager Profile**

```bash
az network traffic-manager profile create \
  --name myTrafficManager \
  --resource-group myResourceGroup \
  --routing-method Weighted \
  --unique-dns-name myapp-routing \
  --protocol HTTPS \
  --port 443 \
  --path /
```

**Add an Endpoint**

```bash
az network traffic-manager endpoint create \
  --name region-a \
  --resource-group myResourceGroup \
  --profile-name myTrafficManager \
  --type externalEndpoints \
  --target example-region-a.azurewebsites.net \
  --endpoint-status Enabled \
  --weight 70
```

Create another endpoint with a different target and weight.

The profile's routing method and endpoint configuration must be compatible with the intended deployment.

**Azure Traffic Manager vs Azure Front Door**

| Feature | Traffic Manager | Azure Front Door |
|---|---|---|
| Primary mechanism | DNS-based routing | Global application delivery proxy |
| Traffic forwarding | Client connects to returned endpoint | Front Door proxies client requests |
| Routing decisions | DNS query time | Application request time |
| HTTP path routing | Not its primary function | Supported |
| Global failover | DNS-based | Request-level service behavior |
| Caching and acceleration | No built-in CDN equivalent | Integrated application delivery capabilities |

Traffic Manager and Front Door solve related but different traffic-management problems.

# 🗁 DNS Routing in Google Cloud

Google Cloud Cloud DNS provides authoritative DNS hosting.

Google Cloud also offers global application load balancing and related services for advanced traffic distribution.

<text>Official documentation: <Link url="https://cloud.google.com/dns/docs/overview" title="Cloud DNS overview"/></text>

Cloud DNS should not be confused with a complete application traffic-routing proxy.

For global application delivery, Google Cloud Application Load Balancers and related products provide capabilities such as:

* Global frontend addresses.
* Regional backend services.
* Health-aware backend selection.
* Application-aware routing.
* Multi-region application delivery.

A simplified architecture:

```mermaid
flowchart TD
    C[Global Clients] --> DNS[Cloud DNS]
    DNS --> GLB[Global Application Load Balancer]
    GLB --> A[Region A Backend]
    GLB --> B[Region B Backend]
    GLB --> C2[Region C Backend]
```

In this design, Cloud DNS resolves the application hostname to the load balancer frontend. The load balancer then distributes application requests across eligible backends.

This is different from DNS routing directly returning a different regional backend address for every DNS query.

**Create a Cloud DNS Record**

```bash
gcloud dns record-sets transaction start \
  --zone=example-zone
```

Add the global load balancer frontend address:

```bash
gcloud dns record-sets transaction add 203.0.113.10 \
  --name="api.example.com." \
  --ttl=300 \
  --type=A \
  --zone=example-zone
```

Execute the transaction:

```bash
gcloud dns record-sets transaction execute \
  --zone=example-zone
```

Replace the example address with the actual frontend IP assigned to the application load balancer.

# 🗁 DNS-Based Traffic Distribution vs Load Balancing

DNS routing and application load balancing can both distribute traffic, but they operate differently.

| Feature | DNS Routing | Application Load Balancer |
|---|---|---|
| Decision point | DNS resolution | Application request |
| Primary mechanism | DNS response selection | Request forwarding |
| Routing frequency | During DNS lookups | For incoming requests |
| TTL influence | Yes | No DNS TTL dependency for each request |
| HTTP path routing | Generally no | Yes |
| Backend health awareness | Provider-dependent DNS health checks | Backend health checks |
| Client caching impact | Significant | Does not determine each request's backend |
| Connection handling | Client connects to returned endpoint | Load balancer manages backend forwarding |

**DNS Routing Example**

```text
api.example.com → Region A IP
```

The client connects directly to Region A.

**Application Load Balancing Example**

```text
api.example.com → Global Load Balancer
```

The global load balancer selects a healthy backend for the application request.

# 🗁 Global Traffic Management Architecture

Large cloud applications commonly combine DNS routing, global load balancing, regional load balancing, and application-level services.

```mermaid
flowchart TD
    USERS[Global Users] --> DNS[Public DNS]
    DNS --> GLOBAL[Global Load Balancer]

    GLOBAL --> R1[Region A Load Balancer]
    GLOBAL --> R2[Region B Load Balancer]
    GLOBAL --> R3[Region C Load Balancer]

    R1 --> A1[Application Instances]
    R2 --> A2[Application Instances]
    R3 --> A3[Application Instances]

    A1 --> DB1[(Regional Data)]
    A2 --> DB2[(Regional Data)]
    A3 --> DB3[(Regional Data)]
```

Responsibilities can be separated as follows:

**DNS Layer**

* Domain resolution.
* Public endpoint discovery.
* Initial endpoint selection.
* Domain-based failover.

**Global Traffic Layer**

* Global request distribution.
* Regional backend selection.
* Health-aware traffic management.
* Global application entry points.

**Regional Load Balancing Layer**

* Regional backend distribution.
* Instance health monitoring.
* Local traffic management.

**Application Layer**

* Request processing.
* Authentication.
* Business logic.
* Data access.

# 🗁 DNS Caching and Routing Accuracy

DNS routing decisions are affected by caching.

Consider a weighted routing policy:

```text
Region A: 70%
Region B: 30%
```

A DNS resolver may cache the response and reuse it for many users.

Consequently, a 70/30 DNS response distribution does not guarantee that 70% of application requests reach Region A.

Important factors include:

* TTL configuration.
* Recursive resolver caching.
* ISP DNS resolver behavior.
* Client operating system caching.
* Browser DNS caching.
* Shared resolver infrastructure.
* Connection reuse.

When exact request-level traffic distribution is required, an application load balancer is generally more appropriate.

# 🗁 DNS Routing and Geographic Considerations

Geographic DNS routing can improve user experience by selecting nearby endpoints.

However, geographic routing has limitations.

**Resolver Location vs Client Location**

The DNS resolver's IP address may differ from the actual client's IP address.

Some providers use resolver information or EDNS Client Subnet to improve geographic decisions.

**Network Latency vs Geographic Distance**

The geographically closest region is not necessarily the region with the lowest network latency.

Internet routing, congestion, peering, and provider connectivity affect actual performance.

**Regional Capacity**

A geographically appropriate endpoint may be overloaded.

Traffic policies should consider backend capacity and service health.

**Data Residency**

Geographic routing alone does not guarantee that application data remains within a particular country or region.

Data storage, replication, backups, and processing must also satisfy the required residency architecture.

# 🗁 DNS Routing Security

DNS routing infrastructure is part of the application's public attack surface.

Important security controls include:

**Protect DNS Administration**

* Use least-privilege IAM permissions.
* Enable strong authentication.
* Audit DNS record changes.
* Protect API credentials.

**Use DNSSEC**

Sign supported public DNS zones and configure delegation correctly.

**Monitor DNS Changes**

Detect unexpected record modifications and unauthorized endpoint changes.

**Protect Authoritative DNS**

Use provider-managed authoritative DNS infrastructure and appropriate access controls.

**Prevent Subdomain Takeover**

Remove obsolete DNS records when the associated cloud resource is deleted.

**Validate Health Checks**

Protect health-check endpoints and avoid exposing sensitive application information.

**Plan for DNS Abuse**

Monitor unusual query volumes, unexpected record changes, and suspicious resolution patterns.

# 🗁 Monitoring DNS Routing

Monitoring provides visibility into DNS resolution, routing decisions, and endpoint availability.

Important metrics include:

| Metric | Description |
|---|---|
| Query volume | Number of DNS queries |
| Query latency | DNS response time |
| NXDOMAIN responses | Queries for nonexistent names |
| SERVFAIL responses | DNS server or resolution failures |
| Endpoint health | Health of configured destinations |
| Failover events | Changes from primary to backup |
| Regional traffic | Distribution across regions |
| DNS record changes | Changes to DNS configuration |
| TTL behavior | Configured and observed caching duration |

Useful tools include:

* Amazon CloudWatch.
* Azure Monitor.
* Google Cloud Monitoring.
* DNS query logs.
* `dig`.
* `nslookup`.
* `traceroute`.
* Synthetic monitoring platforms.

Monitor both DNS availability and the availability of the actual application endpoints.

# 🗁 Common Problems and Troubleshooting

**Clients Are Routed to the Wrong Region**

Possible causes:

* Incorrect geographic routing configuration.
* Resolver location differs from client location.
* Stale DNS cache.
* Incorrect endpoint mapping.
* Misconfigured routing weights.

Troubleshooting:

```bash
dig api.example.com

dig api.example.com @8.8.8.8

dig api.example.com @1.1.1.1
```

Compare responses from different recursive resolvers.

**Failover Does Not Occur**

Possible causes:

* Health check is not configured.
* Health-check path is incorrect.
* Health-check threshold has not been reached.
* Secondary endpoint is not eligible.
* DNS caches still contain the primary address.

Check:

* Health-check status.
* Primary endpoint connectivity.
* Secondary endpoint configuration.
* TTL settings.
* DNS provider failover logs.

**Traffic Distribution Does Not Match Configured Weights**

Possible causes:

* Resolver caching.
* Uneven client distribution.
* Different TTL behavior.
* Long-lived client connections.
* Multiple requests sharing cached DNS answers.

Use request-level load balancing when precise traffic distribution is required.

**DNS Resolves but Application Is Unavailable**

Possible causes:

* Backend application failure.
* Incorrect firewall rules.
* Routing problems.
* Expired TLS certificate.
* Application overload.

Test DNS and connectivity independently:

```bash
dig api.example.com

curl -v https://api.example.com/

nc -vz api.example.com 443
```

**DNS Changes Are Not Visible**

Possible causes:

* Existing cached responses.
* High TTL.
* Incorrect authoritative DNS server.
* Incorrect domain delegation.

Check authoritative answers:

```bash
dig example.com NS

dig @AUTHORITATIVE_NS api.example.com
```

# 🗁 Practical Lab: Configure Weighted DNS Routing

**Objective**

Create a DNS routing policy that distributes eligible DNS responses between two application endpoints.

**Architecture**

```mermaid
flowchart TD
    C[Clients] --> DNS[Weighted DNS Routing]
    DNS -->|70%| A[Region A Endpoint]
    DNS -->|30%| B[Region B Endpoint]
```

**Step 1: Prepare Two Endpoints**

For this lab, use two reachable web servers.

Example:

```text
Region A: 203.0.113.10
Region B: 198.51.100.20
```

Replace these documentation addresses with actual endpoint addresses before deployment.

**Step 2: Create a DNS Hosted Zone**

Create a public hosted zone for a domain you control.

**Step 3: Configure Weighted Records**

Create two records for the same hostname:

```text
api.example.com

Region A:
  Address: REGION_A_IP
  Weight: 70

Region B:
  Address: REGION_B_IP
  Weight: 30
```

Use the appropriate routing policy for your cloud provider.

**Step 4: Set TTL**

Use a relatively short TTL during the lab:

```text
TTL = 60 seconds
```

This reduces the time that compliant caches retain the answers, although it does not guarantee immediate changes.

**Step 5: Verify DNS Responses**

Run:

```bash
dig api.example.com

dig api.example.com @8.8.8.8

dig api.example.com @1.1.1.1
```

Repeat queries and observe the returned records.

**Step 6: Test Application Endpoints**

```bash
curl -v https://api.example.com/
```

Inspect application logs on both endpoints to identify where requests actually arrive.

**Step 7: Test Failover**

If the selected DNS provider supports health-aware failover, configure a primary endpoint and a secondary endpoint.

Simulate primary endpoint failure in a controlled environment.

Verify:

* Health-check status.
* DNS response changes.
* Resolver caching behavior.
* Secondary endpoint availability.

**Step 8: Record Results**

Document:

* Routing policy.
* DNS records.
* Configured weights.
* TTL.
* Endpoint health.
* Observed DNS responses.
* Actual application traffic distribution.
* Failover detection time.

# 🗁 Best Practices

* Select DNS routing policies according to application requirements.
* Use health checks for critical endpoints.
* Configure appropriate TTL values.
* Maintain a tested disaster recovery endpoint.
* Monitor regional endpoint health.
* Use global load balancing when request-level routing is required.
* Avoid assuming DNS weights equal exact application traffic percentages.
* Account for recursive resolver caching.
* Test failover and failback procedures.
* Keep regional application capacity sufficient.
* Use consistent naming conventions for regional endpoints.
* Automate DNS records and routing policies with infrastructure as code.
* Protect DNS administration with least-privilege permissions.
* Monitor DNS changes and routing behavior.
* Consider data residency and regulatory requirements separately from geographic DNS routing.

# 🗁 Knowledge Check

1. What is DNS routing?
2. How does DNS routing differ from network routing?
3. What is weighted DNS routing?
4. What is latency-based routing?
5. What is geolocation routing?
6. What is failover routing?
7. What is the purpose of DNS health checks?
8. Why is DNS failover not instantaneous?
9. How does TTL affect DNS routing?
10. What is the difference between DNS routing and application load balancing?
11. Which routing policies does Amazon Route 53 support?
12. What is Azure Traffic Manager?
13. How does Azure Front Door differ from Traffic Manager?
14. What role does Cloud DNS play in a Google Cloud global application architecture?
15. Why might geographic routing select a region with higher actual latency?
16. Why do DNS routing weights not guarantee exact request percentages?
17. What is the purpose of a secondary endpoint?
18. How would you troubleshoot a failed DNS failover?
19. Why should DNS and application health be monitored separately?
20. How would you design DNS routing for a multi-region application?

# 🗁 Summary

DNS routing selects DNS responses according to configured policies and query context.

Common policies include:

* Simple routing.
* Weighted routing.
* Latency-based routing.
* Geolocation routing.
* Geoproximity routing.
* Failover routing.
* Multi-value routing.
* IP-based routing.

AWS Route 53 and Azure Traffic Manager provide DNS-based traffic-routing capabilities. Google Cloud architectures commonly combine Cloud DNS with global or regional application load balancing.

DNS routing is useful for global endpoint selection and disaster recovery, but caching and client behavior influence actual traffic distribution. For request-level traffic control, application load balancing is often the better solution.
