# Network Security

Cloud network security is the practice of protecting cloud-based networks, workloads, services, and data from unauthorized access, misuse, interception, and disruption.

It combines network architecture, traffic filtering, identity management, encryption, monitoring, and security automation.

Cloud network security must protect communication between:

* Internet users and cloud applications.
* Applications and databases.
* Workloads across virtual networks.
* Cloud environments and on-premises infrastructure.
* Different cloud providers.
* Internal services and third-party integrations.

Unlike traditional data centers, cloud environments use software-defined networking and provider-managed infrastructure. Network security therefore depends on both cloud-native controls and application-level protections.

# 🗁 Network Security Objectives

The main objectives are:

**Confidentiality**

Prevent unauthorized parties from accessing sensitive information.

**Integrity**

Protect data and network configurations against unauthorized modification.

**Availability**

Keep network services accessible and resilient against failures and attacks.

**Authentication**

Verify the identity of users, workloads, and services.

**Authorization**

Determine which identities are permitted to access specific resources.

**Visibility**

Collect sufficient network and security telemetry to detect suspicious activity.

These objectives collectively support the confidentiality, integrity, and availability (CIA) security model.

# 🗁 Cloud Network Security Architecture

A secure cloud network typically uses multiple defensive layers.

```mermaid
flowchart TB
    INTERNET["Internet"]
    EDGE["Edge Protection"]
    WAF["Web Application Firewall"]
    FIREWALL["Network Firewall"]
    LOADBALANCER["Load Balancer"]
    
    subgraph VPC["Cloud Virtual Network"]
        subgraph PUBLIC["Public Subnet"]
            PROXY["Reverse Proxy"]
        end
        
        subgraph PRIVATE["Private Subnet"]
            APP["Application Servers"]
        end
        
        subgraph DATA["Data Subnet"]
            DB["Database"]
        end
    end

    MONITOR["Security Monitoring"]
    
    INTERNET --> EDGE
    EDGE --> WAF
    WAF --> FIREWALL
    FIREWALL --> LOADBALANCER
    LOADBALANCER --> PROXY
    PROXY --> APP
    APP --> DB
    
    EDGE -.-> MONITOR
    FIREWALL -.-> MONITOR
    APP -.-> MONITOR
    DB -.-> MONITOR
```

Each layer has a distinct responsibility:

| Layer | Security responsibility |
|---|---|
| Edge protection | Absorb or filter malicious traffic |
| WAF | Inspect HTTP and HTTPS application requests |
| Network firewall | Control network traffic |
| Load balancer | Distribute traffic and support secure termination |
| Subnet segmentation | Separate workloads by security requirements |
| Application security | Enforce application authentication and authorization |
| Database security | Restrict access to sensitive data |
| Monitoring | Detect suspicious activity and policy violations |

A layered architecture reduces dependence on any single security control.

# 🗁 Shared Responsibility Model

Cloud security responsibilities are divided between the cloud provider and the customer.

The provider generally secures the underlying cloud infrastructure, while customers remain responsible for configuring and securing their workloads and cloud resources.

| Responsibility | Cloud provider | Customer |
|---|---|---|
| Physical data centers | Primary | No direct responsibility |
| Physical network infrastructure | Primary | No direct responsibility |
| Hypervisor infrastructure | Primary | No direct responsibility |
| Virtual network configuration | Provides platform | Configures and secures |
| Firewall and security rules | Provides controls | Configures policies |
| Workload operating systems | Depends on service model | Often responsible |
| Application security | Platform protections | Primary responsibility |
| Identity and access configuration | Provides IAM platform | Configures permissions |
| Data classification | Platform capabilities | Primary responsibility |
| Security monitoring | Platform telemetry | Configures detection and response |

The exact division varies between IaaS, PaaS, and SaaS services.

# 🗁 Network Segmentation

Network segmentation divides a network into smaller security zones.

Instead of allowing every workload to communicate with every other workload, communication is restricted according to application requirements.

Common segmentation boundaries include:

* Public and private subnets.
* Web, application, and database tiers.
* Development, testing, and production environments.
* Administrative and application networks.
* Sensitive workloads and general-purpose workloads.
* Different business units or customers.

Example:

```mermaid
flowchart TB
    INTERNET["Internet"]
    WAF["Web Application Firewall"]

    subgraph NETWORK["Cloud Network"]
        subgraph WEB["Web Tier"]
            WEB1["Web Server 1"]
            WEB2["Web Server 2"]
        end

        subgraph APP["Application Tier"]
            APP1["API Server"]
            APP2["Worker Service"]
        end

        subgraph DB["Database Tier"]
            DATABASE["Database"]
        end
    end

    INTERNET --> WAF
    WAF --> WEB1
    WAF --> WEB2
    WEB1 --> APP1
    WEB2 --> APP1
    APP1 --> APP2
    APP1 --> DATABASE
```

A segmented design limits lateral movement if one workload is compromised.

# 🗁 Security Groups and Network Firewalls

Security groups and network firewalls enforce traffic policies.

Common controls include:

* Source and destination IP addresses.
* Protocols such as TCP, UDP, and ICMP.
* Source and destination ports.
* Direction of traffic.
* Rule priorities.
* Stateful or stateless connection handling.
* Application-aware inspection where supported.

Example policy:

| Source | Destination | Protocol | Port | Action |
|---|---|---|---|---|
| Internet | Web Load Balancer | TCP | 443 | Allow |
| Web Tier | Application Tier | TCP | 8080 | Allow |
| Application Tier | Database | TCP | 5432 | Allow |
| Internet | Database | TCP | 5432 | Deny |
| Administrative Network | Management Host | TCP | 22 | Allow |

Security rules should permit only the communication required by the architecture.

# 🗁 Ingress and Egress Security

Ingress refers to traffic entering a resource or network boundary.

Egress refers to traffic leaving a resource or network boundary.

**Ingress security**

Controls incoming connections.

Examples:

* Allow HTTPS from approved clients.
* Allow administrative access only from trusted networks.
* Block direct Internet access to databases.
* Restrict API access to approved source networks.

**Egress security**

Controls outgoing connections.

Examples:

* Allow application servers to access required APIs.
* Restrict database outbound communication.
* Block unnecessary Internet destinations.
* Route outbound traffic through an inspection firewall.

Egress filtering is important because compromised workloads may attempt to communicate with command-and-control infrastructure or exfiltrate data.

# 🗁 Stateful and Stateless Filtering

**Stateful filtering**

A stateful firewall tracks connection state.

When an allowed connection is established, associated return traffic is generally permitted automatically.

**Stateless filtering**

A stateless firewall evaluates individual packets against rules without maintaining equivalent connection state.

| Characteristic | Stateful | Stateless |
|---|---|---|
| Connection tracking | Yes | No |
| Return traffic | Generally handled automatically | Often requires explicit rules |
| Rule complexity | Usually simpler for bidirectional sessions | Requires careful direction-specific rules |
| Processing model | Tracks connection state | Evaluates packet attributes |
| Typical use | Security groups and stateful firewalls | Network ACLs and packet filters |

The implementation differs across cloud providers. Always verify the behavior of the specific service.

# 🗁 Identity-Based Network Security

Traditional network security primarily evaluates network attributes such as IP addresses and ports.

Modern architectures also use identity to determine whether a workload or user should access a service.

Identity-based controls can include:

* IAM roles.
* Managed identities.
* Service accounts.
* Mutual TLS certificates.
* Workload identity federation.
* Application authentication tokens.
* Service mesh authorization policies.

For example, an API may accept requests only from workloads authenticated using approved service identities, even when those workloads share the same private network.

Network location should not automatically imply trust.

# 🗁 Zero Trust Network Security

Zero Trust is a security approach based on the principle of never automatically trusting a user, device, or workload because of its network location.

Every access request should be evaluated using relevant context.

Important principles include:

* Verify explicitly.
* Apply least-privilege access.
* Assume breach.
* Continuously evaluate access.
* Monitor and record activity.
* Authenticate workloads as well as users.

```mermaid
flowchart TD
    REQUEST["Access Request"]
    IDENTITY["Verify Identity"]
    DEVICE["Evaluate Device"]
    CONTEXT["Evaluate Context"]
    POLICY{"Policy Decision"}
    ALLOW["Allow Limited Access"]
    DENY["Deny Access"]
    MONITOR["Monitor Session"]

    REQUEST --> IDENTITY
    IDENTITY --> DEVICE
    DEVICE --> CONTEXT
    CONTEXT --> POLICY
    POLICY -->|Approved| ALLOW
    POLICY -->|Rejected| DENY
    ALLOW --> MONITOR
```

Zero Trust is not a single product. It is an architecture and operating model implemented through identity, network, device, application, and monitoring controls.

# 🗁 Encryption in Transit

Encryption in transit protects data while it travels across networks.

Common technologies include:

* TLS.
* HTTPS.
* IPsec.
* WireGuard.
* SSH.
* Mutual TLS.

For web applications, HTTPS should be used instead of unencrypted HTTP.

Example Nginx configuration:

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;

    ssl_certificate /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/private.key;

    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://application_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Security considerations:

* Use valid certificates.
* Disable obsolete TLS versions.
* Protect private keys.
* Automate certificate renewal.
* Validate certificate chains.
* Use mutual TLS for services that require client authentication.

Encryption in transit does not replace application authorization or endpoint security.

# 🗁 Encryption at Rest and Network Security

Encryption at rest protects stored data rather than network traffic.

It is still an important component of a complete cloud security architecture.

Examples include:

* Encrypted block storage volumes.
* Encrypted object storage.
* Database encryption.
* Managed encryption keys.
* Customer-managed keys.

Network and storage encryption address different threats and should be implemented together where appropriate.

# 🗁 Web Application Firewall

A Web Application Firewall (WAF) protects web applications by inspecting HTTP and HTTPS requests.

It can help detect or block common web attacks, including:

* SQL injection.
* Cross-site scripting (XSS).
* Path traversal.
* Malicious request patterns.
* Automated bot traffic.
* Protocol anomalies.
* Excessive request rates.

A WAF typically operates at the application layer rather than replacing network firewalls.

```mermaid
flowchart LR
    CLIENT["Internet Client"]
    WAF["Web Application Firewall"]
    LB["Application Load Balancer"]
    APP["Web Application"]

    CLIENT --> WAF
    WAF --> LB
    LB --> APP
```

Cloud examples:

| Provider | Service |
|---|---|
| AWS | AWS WAF |
| Azure | Azure Web Application Firewall |
| Google Cloud | Cloud Armor |

A WAF requires appropriate rules, tuning, monitoring, and testing. It cannot guarantee protection against every application vulnerability.

# 🗁 DDoS Protection

Distributed Denial of Service (DDoS) attacks attempt to overwhelm services using large volumes of malicious traffic or resource-exhaustion requests.

Common attack categories include:

**Volumetric attacks**

Attempt to consume network bandwidth.

**Protocol attacks**

Exploit weaknesses or resource limitations in network protocols.

**Application-layer attacks**

Generate expensive or excessive application requests.

Defensive measures include:

* Provider edge protection.
* Rate limiting.
* Traffic filtering.
* CDN distribution.
* Load balancing.
* WAF rules.
* Autoscaling.
* Connection and request limits.
* Monitoring and incident response.

Cloud examples:

| Provider | DDoS protection |
|---|---|
| AWS | AWS Shield |
| Azure | Azure DDoS Protection |
| Google Cloud | Cloud Armor and associated edge protections |

DDoS protection should be designed around the application's exposure, traffic patterns, and availability requirements.

# 🗁 Network Access Control

Network Access Control (NAC) determines which devices or identities may connect to a network.

Traditional enterprise NAC can evaluate:

* Device identity.
* Device compliance.
* Authentication status.
* Endpoint security posture.
* Network location.
* Access policy.

Cloud-native environments may implement similar objectives through identity-aware proxies, workload identities, endpoint security, and policy enforcement.

Do not confuse network access control with cloud network ACLs. A network ACL is a packet-filtering mechanism, whereas NAC commonly refers to admission and access policy for devices or users.

# 🗁 DNS Security

DNS is an essential part of network security because applications rely on name resolution to locate services.

Potential DNS threats include:

* DNS spoofing.
* DNS cache poisoning.
* DNS tunneling.
* Malicious domain resolution.
* DNS amplification.
* Unauthorized DNS changes.

Defensive measures include:

* DNSSEC for DNS data authenticity where supported.
* Trusted DNS resolvers.
* DNS filtering.
* Private DNS zones.
* Query logging.
* Restricted DNS administration.
* Monitoring unusual DNS traffic.

DNSSEC authenticates DNS data but does not encrypt DNS queries. DNS over HTTPS and DNS over TLS encrypt client-to-resolver communication when correctly configured.

# 🗁 Network Security Across Cloud Providers

Cloud providers offer native services for implementing network security controls.

**AWS Network Security**

| Service | Purpose |
|---|---|
| Security Groups | Stateful resource-level traffic filtering |
| Network ACLs | Stateless subnet-level traffic filtering |
| AWS Network Firewall | Managed network firewall |
| AWS WAF | Web application protection |
| AWS Shield | DDoS protection |
| VPC Flow Logs | Network traffic metadata |
| GuardDuty | Threat detection |
| Route 53 Resolver DNS Firewall | DNS query filtering |

**Azure Network Security**

| Service | Purpose |
|---|---|
| Network Security Groups | Network traffic filtering |
| Azure Firewall | Managed network firewall |
| Azure Application Gateway WAF | Web application protection |
| Azure DDoS Protection | DDoS mitigation |
| Network Watcher | Network diagnostics and monitoring |
| Private Link | Private service connectivity |
| Microsoft Defender for Cloud | Security posture and threat protection capabilities |

**Google Cloud Network Security**

| Service | Purpose |
|---|---|
| VPC Firewall Rules | Network traffic filtering |
| Hierarchical Firewall Policies | Organization and folder-level firewall controls |
| Cloud NGFW | Advanced network firewall capabilities |
| Cloud Armor | Application and edge protection |
| VPC Flow Logs | Network traffic metadata |
| Cloud IDS | Network threat detection |
| Cloud DNS policies | DNS-related network controls |

Service availability, features, and pricing depend on region, configuration, and product edition.

# 🗁 Network Security Monitoring

Monitoring provides visibility into network activity and helps detect security incidents.

Important telemetry sources include:

* VPC or VNet flow logs.
* Firewall logs.
* WAF logs.
* Load balancer access logs.
* DNS query logs.
* VPN connection logs.
* Identity and authentication logs.
* Network intrusion detection alerts.
* Application access logs.

Useful monitoring indicators include:

| Indicator | Potential significance |
|---|---|
| Unusual outbound traffic | Possible data exfiltration |
| Repeated connection failures | Scanning or misconfiguration |
| Unexpected administrative access | Possible unauthorized access |
| Large DNS query volumes | Possible DNS abuse |
| Repeated blocked firewall traffic | Suspicious activity or incorrect policy |
| Unexpected cross-network traffic | Possible segmentation violation |
| Sudden traffic spikes | DDoS or application traffic anomaly |

Centralize security telemetry in a suitable logging and monitoring platform.

# 🗁 Intrusion Detection and Prevention

Intrusion Detection Systems (IDS) identify suspicious or malicious activity.

Intrusion Prevention Systems (IPS) can additionally block or reject traffic based on configured detection and enforcement policies.

| Characteristic | IDS | IPS |
|---|---|---|
| Primary function | Detect threats | Detect and prevent threats |
| Enforcement | Usually alerting | Inline or active blocking |
| Deployment | Monitoring or traffic inspection | Inline or service-integrated |
| Operational concern | Alert accuracy | False positives can disrupt traffic |

Cloud-native threat detection may combine network telemetry, workload signals, threat intelligence, and identity activity.

Detection systems should be tuned to reduce false positives while maintaining meaningful security coverage.

# 🗁 Security Automation

Security automation reduces manual configuration errors and improves response consistency.

Common automation tasks include:

* Creating approved firewall rules.
* Removing unused security policies.
* Detecting public exposure.
* Rotating certificates.
* Updating threat intelligence rules.
* Alerting on unauthorized configuration changes.
* Isolating compromised workloads.
* Generating compliance reports.

Infrastructure as Code tools such as Terraform can manage network security resources consistently.

Example Terraform security group:

```hcl
resource "aws_security_group" "web" {
  name        = "web-security-group"
  description = "Allow HTTPS traffic"
  vpc_id      = var.vpc_id

  ingress {
    description = "HTTPS"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "Application outbound traffic"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "web-security-group"
  }
}
```

The example intentionally permits unrestricted outbound traffic. Production environments should restrict egress to the destinations and protocols actually required.

# 🗁 Common Network Security Threats

| Threat | Description | Typical mitigation |
|---|---|---|
| Port scanning | Discovery of exposed services | Restrict exposure and monitor connection attempts |
| IP spoofing | Forged source IP addresses | Provider anti-spoofing controls and validation |
| Man-in-the-middle | Interception or modification of traffic | TLS, certificate validation, mutual authentication |
| DDoS | Resource exhaustion through malicious traffic | DDoS protection, filtering, rate limiting |
| Lateral movement | Movement between compromised systems | Segmentation and identity-based controls |
| Data exfiltration | Unauthorized transfer of sensitive data | Egress filtering, DLP, monitoring |
| DNS tunneling | Abuse of DNS for covert communication | DNS inspection and anomaly detection |
| Credential theft | Unauthorized use of identities | Strong authentication and least privilege |
| Misconfiguration | Incorrect network or firewall policies | IaC, policy validation, configuration monitoring |

# 🗁 Network Security Troubleshooting

When investigating a security-related connectivity problem, follow a structured process.

**Step 1: Identify the communication path**

Document:

* Source workload.
* Destination workload.
* Source and destination IP addresses.
* Protocol and destination port.
* Expected route.
* Relevant network boundaries.

**Step 2: Check DNS resolution**

```bash
dig service.example.com
```

Verify that the hostname resolves to the expected address.

**Step 3: Test basic connectivity**

```bash
nc -vz 10.10.2.20 443
```

**Step 4: Inspect network security rules**

Review:

* Security groups.
* Network ACLs.
* Firewall rules.
* Route tables.
* Network policies.
* Endpoint policies.

**Step 5: Inspect workload controls**

Check:

* Host firewall.
* Listening ports.
* Application configuration.
* TLS certificates.
* Authentication and authorization.

**Step 6: Review logs**

Correlate firewall, flow, DNS, identity, and application logs.

**Step 7: Validate the correction**

Retest the original communication path and confirm that unrelated traffic remains restricted.

# 🗁 Security Best Practices

* Apply least privilege to identities and network rules.
* Use private subnets for internal workloads.
* Avoid exposing databases and management interfaces directly to the Internet.
* Restrict ingress to required sources and ports.
* Apply egress filtering to sensitive workloads.
* Use encryption in transit.
* Implement network segmentation.
* Use identity-based service authentication.
* Adopt Zero Trust principles.
* Deploy WAF and DDoS protection for exposed applications.
* Centralize network and security logs.
* Monitor configuration changes.
* Automate policy deployment and validation.
* Review firewall rules regularly.
* Maintain documented incident response procedures.
* Test security controls through authorized security assessments.

# 🗁 Practical Lab: Secure a Three-Tier Cloud Network

**Objective**

Build a secure cloud architecture containing web, application, and database tiers.

**Architecture**

```mermaid
flowchart TB
    INTERNET["Internet"]
    WAF["WAF"]
    LB["Public Load Balancer"]

    subgraph CLOUD["Cloud Virtual Network"]
        subgraph WEB["Web Subnet"]
            WEB1["Web Server"]
        end

        subgraph APP["Application Subnet"]
            API["API Server"]
        end

        subgraph DB["Database Subnet"]
            DATABASE["Database Server"]
        end

        FIREWALL["Network Firewall"]
    end

    MONITOR["Centralized Security Monitoring"]

    INTERNET --> WAF
    WAF --> LB
    LB --> WEB1
    WEB1 --> FIREWALL
    FIREWALL --> API
    API --> DATABASE

    FIREWALL -.-> MONITOR
    WEB1 -.-> MONITOR
    API -.-> MONITOR
    DATABASE -.-> MONITOR
```

**Step 1: Create network segments**

Create separate subnets for:

* Web workloads.
* Application workloads.
* Database workloads.

Use private addressing for internal tiers.

**Step 2: Configure ingress rules**

Allow only:

| Source | Destination | Port |
|---|---|---|
| Internet | WAF or public load balancer | TCP 443 |
| Load balancer | Web server | Application listener |
| Web server | API server | TCP 8080 |
| API server | Database | TCP 5432 |

Do not allow direct Internet access to the database.

**Step 3: Configure egress rules**

Restrict outbound communication to:

* Required package repositories.
* Approved external APIs.
* DNS resolvers.
* Monitoring and logging endpoints.
* Necessary internal services.

**Step 4: Enable encryption**

Configure HTTPS between clients and the web entry point.

Use TLS or mutual TLS for internal communication where appropriate.

**Step 5: Configure identity controls**

Use workload identities or cloud IAM roles for service-to-service access.

Ensure the API can access only the database resources it requires.

**Step 6: Enable monitoring**

Collect:

* Flow logs.
* Firewall logs.
* WAF logs.
* DNS logs.
* Application logs.

Create alerts for unexpected inbound and outbound traffic.

**Step 7: Test security boundaries**

Perform authorized tests:

```bash
nc -vz WEB_SERVER_IP 443
```

```bash
nc -vz API_SERVER_IP 8080
```

```bash
nc -vz DATABASE_IP 5432
```

Verify that only the intended communication paths succeed.

**Step 8: Document the security architecture**

Record network ranges, security rules, identities, exposed services, logging sources, and incident response procedures.

# 🗁 Knowledge Check

1. What are the main objectives of cloud network security?
2. How does the shared responsibility model affect network security?
3. Why is network segmentation important?
4. What is the difference between ingress and egress filtering?
5. How do stateful and stateless firewalls differ?
6. What does Zero Trust mean?
7. What is the purpose of a Web Application Firewall?
8. How does DDoS protection improve service availability?
9. Why should sensitive workloads use egress filtering?
10. What information can VPC or VNet flow logs provide?
11. What is the difference between IDS and IPS?
12. Why should private network access not automatically be trusted?

# 🗁 Summary

Cloud network security protects communication paths, workloads, services, and data through layered controls.

Its core practices include:

* Network segmentation.
* Firewall and security group policies.
* Ingress and egress filtering.
* Identity-based access.
* Zero Trust architecture.
* Encryption in transit.
* WAF and DDoS protection.
* DNS security.
* Threat detection and monitoring.
* Security automation.

A secure cloud network is not created by a single firewall. It requires coordinated controls across network infrastructure, identities, applications, data, and operational processes.
