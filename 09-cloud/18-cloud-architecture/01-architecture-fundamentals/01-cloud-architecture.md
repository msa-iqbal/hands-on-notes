# Cloud Architecture Fundamentals

Cloud architecture fundamentals describe the foundational concepts, components, principles, and design decisions required to build and operate applications in cloud environments.

A cloud architect must understand how compute, networking, storage, databases, security, identity, and application services interact. These components must be organized to satisfy business requirements while maintaining scalability, availability, reliability, security, and cost efficiency.

This document explores the essential concepts behind cloud architecture and provides a foundation for designing production-ready cloud systems.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain the fundamental concepts of cloud architecture.
* Understand cloud service models and deployment models.
* Identify major cloud infrastructure components.
* Understand regions, availability zones, and edge locations.
* Explain resource provisioning and service orchestration.
* Understand cloud networking and workload placement.
* Identify important architectural quality attributes.
* Apply cloud architecture design principles.
* Understand shared responsibility and operational boundaries.
* Design a basic cloud architecture.

# 🗁 Cloud Computing Architecture

### 🖆 Cloud Computing Architecture Definition

Cloud computing architecture is the structural design of a cloud computing environment.

It describes how infrastructure, platforms, applications, data, and management services work together to provide computing capabilities over a network.

A typical cloud environment includes:

* Frontend interfaces.
* Application services.
* Compute infrastructure.
* Storage systems.
* Database services.
* Network infrastructure.
* Identity and access management.
* Security services.
* Monitoring and management systems.

### 🖆 Frontend and Backend

Cloud architecture can be understood through two broad areas.

**Frontend:**

The frontend is the interface through which users interact with cloud services.

Examples:

* Web applications.
* Mobile applications.
* Command-line interfaces.
* Cloud management consoles.
* APIs.

**Backend:**

The backend contains the infrastructure and services responsible for processing requests and managing resources.

Examples:

* Virtual machines.
* Containers.
* Databases.
* Storage.
* Networking.
* Authentication services.
* Application runtimes.

```mermaid
flowchart TD
    USER[User]
    CLIENT[Web or Mobile Client]
    INTERNET[Internet or Private Network]
    API[API or Application Gateway]
    SERVICES[Application Services]
    COMPUTE[Compute Resources]
    DATA[(Database and Storage)]
    CONTROL[Cloud Management and Control Plane]

    USER --> CLIENT
    CLIENT --> INTERNET
    INTERNET --> API
    API --> SERVICES
    SERVICES --> COMPUTE
    COMPUTE --> DATA
    CONTROL -. Manages .-> COMPUTE
    CONTROL -. Manages .-> DATA
```

### 🖆 Control Plane and Data Plane

Cloud infrastructure commonly separates management operations from workload traffic.

**Control plane:**

The control plane manages and configures cloud resources.

Typical operations:

* Create virtual machines.
* Configure networks.
* Provision databases.
* Assign permissions.
* Update infrastructure settings.
* Manage resource policies.

**Data plane:**

The data plane handles the actual workload operations.

Examples:

* Processing HTTP requests.
* Reading and writing database records.
* Transferring files.
* Sending messages.
* Executing application workloads.

| Control Plane | Data Plane |
|---|---|
| Manages infrastructure | Processes workload traffic |
| Creates resources | Uses resources |
| Configures policies | Enforces configured behavior |
| Handles management APIs | Handles application operations |

A control-plane outage does not necessarily mean that already-running workloads immediately stop functioning. The actual impact depends on the service and its architecture.

# 🗁 Cloud Service Models

### 🖆 Infrastructure as a Service

Infrastructure as a Service (IaaS) provides virtualized infrastructure resources.

The customer generally manages:

* Operating systems.
* Runtime environments.
* Applications.
* Application data.
* Guest-level security configuration.

The provider manages the underlying physical infrastructure and virtualization platform.

Examples:

* Amazon EC2.
* Azure Virtual Machines.
* Google Compute Engine.

### 🖆 Platform as a Service

Platform as a Service (PaaS) provides a managed platform for developing and running applications.

The provider manages more of the infrastructure and runtime environment.

The customer primarily manages:

* Application code.
* Application configuration.
* Data.
* Application-level security.

Examples:

* Azure App Service.
* Google App Engine.
* AWS Elastic Beanstalk.

### 🖆 Software as a Service

Software as a Service (SaaS) provides complete applications over a network.

The provider manages the application infrastructure and platform.

Customers generally manage:

* User accounts.
* Application settings.
* Access permissions.
* Their data.
* Organization-specific configuration.

Examples:

* Microsoft 365.
* Google Workspace.
* Salesforce.

### 🖆 Service Model Comparison

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical infrastructure | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Operating system | Customer | Provider | Provider |
| Runtime | Customer | Provider | Provider |
| Application | Customer | Customer | Provider |
| Application data | Customer | Customer | Shared responsibility |
| User access configuration | Customer | Customer | Customer |

Exact responsibility boundaries vary by provider and service.

# 🗁 Cloud Deployment Models

### 🖆 Public Cloud

Public cloud services are delivered through infrastructure operated by a cloud provider.

Characteristics:

* Shared physical infrastructure.
* Logical workload isolation.
* On-demand provisioning.
* Elastic capacity.
* Provider-managed facilities.
* Usage-based pricing.

### 🖆 Private Cloud

Private cloud infrastructure is dedicated to a single organization.

It may be operated internally or by a third-party provider.

Characteristics:

* Dedicated environment.
* Organization-specific controls.
* Custom architecture.
* Greater infrastructure control.
* Additional operational responsibility.

### 🖆 Hybrid Cloud

Hybrid cloud connects private infrastructure with public cloud services.

It supports workloads distributed across different environments.

Common use cases:

* Gradual cloud migration.
* Regulatory restrictions.
* Data center extension.
* Disaster recovery.
* Legacy system integration.

### 🖆 Multi-Cloud

Multi-cloud uses services from multiple cloud providers.

Organizations may select providers based on:

* Service capabilities.
* Geographic coverage.
* Pricing.
* Regulatory requirements.
* Existing technology investments.
* Specialized workloads.

### 🖆 Deployment Model Comparison

| Model | Infrastructure | Main Advantage | Main Challenge |
|---|---|---|---|
| Public | Provider-operated | Elasticity and managed services | Provider dependency |
| Private | Dedicated | Greater infrastructure control | Operational responsibility |
| Hybrid | Private and public | Workload flexibility | Integration complexity |
| Multi-cloud | Multiple providers | Provider flexibility | Cross-platform management |

# 🗁 Cloud Infrastructure Components

### 🖆 Compute

Compute provides processing resources for applications and workloads.

Common compute services:

* Virtual machines.
* Containers.
* Kubernetes clusters.
* Serverless functions.
* Batch processing.
* Managed application platforms.

Compute selection depends on:

* CPU requirements.
* Memory requirements.
* Operating system.
* Runtime.
* Workload duration.
* Scaling behavior.
* Licensing.
* Performance requirements.

### 🖆 Storage

Cloud storage provides persistent data storage.

Major storage types:

| Storage Type | Purpose | Example Use |
|---|---|---|
| Object storage | Stores objects and files | Images and backups |
| Block storage | Provides disk volumes | VM operating systems |
| File storage | Provides shared file systems | Shared application files |
| Archive storage | Stores infrequently accessed data | Long-term retention |

Storage selection should consider capacity, throughput, latency, durability, availability, access patterns, and cost.

### 🖆 Database

Cloud databases provide structured and unstructured data management.

Common categories:

* Relational databases.
* Document databases.
* Key-value databases.
* Wide-column databases.
* Graph databases.
* Time-series databases.
* In-memory databases.

Database selection depends on data structure, query patterns, consistency requirements, transaction behavior, and scalability.

### 🖆 Networking

Cloud networking connects users, applications, infrastructure, and external services.

Important components:

* Virtual networks.
* Subnets.
* Routing tables.
* Internet gateways.
* NAT gateways.
* Firewalls.
* Load balancers.
* VPN gateways.
* Private endpoints.
* DNS services.

### 🖆 Identity and Access Management

IAM controls who can access cloud resources and what actions they can perform.

Important concepts:

* Users.
* Groups.
* Roles.
* Policies.
* Service identities.
* Federation.
* Authentication.
* Authorization.
* Least privilege.

### 🖆 Management and Observability

Cloud management and observability services provide operational visibility and control.

Common capabilities:

* Metrics.
* Logs.
* Distributed traces.
* Alerts.
* Dashboards.
* Configuration management.
* Resource inventory.
* Cost monitoring.
* Audit records.

# 🗁 Cloud Global Infrastructure

### 🖆 Regions

A cloud region is a geographic area containing a provider's cloud infrastructure.

Organizations choose regions based on:

* User proximity.
* Latency.
* Service availability.
* Data residency.
* Compliance.
* Pricing.
* Disaster recovery requirements.

A region is not necessarily a single physical data center.

### 🖆 Availability Zones

An availability zone is an isolated infrastructure location within a cloud region.

Availability zones are designed to reduce the impact of certain infrastructure failures.

A region may contain multiple availability zones.

### 🖆 Edge Locations

Edge locations provide services closer to end users.

Common uses:

* Content delivery.
* DNS resolution.
* Edge computing.
* Traffic acceleration.
* Request filtering.
* Caching.

### 🖆 Region and Availability Zone Architecture

```mermaid
flowchart TD
    GLOBAL[Cloud Global Infrastructure]
    REGION[Cloud Region]
    AZ1[Availability Zone A]
    AZ2[Availability Zone B]
    AZ3[Availability Zone C]
    EDGE[Edge Locations]
    USERS[Global Users]

    GLOBAL --> REGION
    REGION --> AZ1
    REGION --> AZ2
    REGION --> AZ3
    GLOBAL --> EDGE
    USERS --> EDGE
    EDGE --> REGION
```

### 🖆 Selecting a Cloud Region

Before selecting a region, evaluate:

* Required cloud services.
* Geographic location.
* Regulatory restrictions.
* Latency requirements.
* Availability zone design.
* Regional service quotas.
* Pricing.
* Cross-region connectivity.

Do not assume every service is available in every region.

# 🗁 Cloud Resource Provisioning

### 🖆 What Is Resource Provisioning?

Resource provisioning is the process of creating and configuring cloud resources.

Examples:

* Creating virtual machines.
* Creating storage buckets.
* Deploying databases.
* Creating virtual networks.
* Configuring IAM roles.
* Provisioning Kubernetes clusters.

### 🖆 Manual Provisioning

Manual provisioning uses management consoles or command-line interfaces to create resources individually.

Advantages:

* Useful for learning.
* Easy for simple experiments.
* Allows direct inspection.

Limitations:

* Difficult to reproduce consistently.
* Prone to human error.
* Harder to manage at scale.
* May cause configuration drift.

### 🖆 Automated Provisioning

Automated provisioning uses scripts, templates, and Infrastructure as Code.

Common tools:

* Terraform.
* OpenTofu.
* AWS CloudFormation.
* Azure Bicep.
* Ansible.
* Pulumi.

### 🖆 Infrastructure as Code Workflow

```mermaid
flowchart TD
    CODE[Infrastructure Code]
    REVIEW[Code Review]
    PLAN[Generate Execution Plan]
    APPROVE[Approval]
    APPLY[Provision Resources]
    VALIDATE[Validate Infrastructure]
    MONITOR[Monitor Drift]

    CODE --> REVIEW
    REVIEW --> PLAN
    PLAN --> APPROVE
    APPROVE --> APPLY
    APPLY --> VALIDATE
    VALIDATE --> MONITOR
    MONITOR -->|Changes Required| CODE
```

### 🖆 Example Terraform Configuration

The following example provisions a small AWS virtual machine. It assumes that the AWS provider, credentials, networking, and required permissions are configured.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = {
    Name        = "cloud-web-server"
    Environment = "development"
  }
}

variable "ami_id" {
  description = "A compatible AMI ID for the selected region"
  type        = string
}
```

Common commands:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Use appropriate networking, security groups, SSH access controls, and identity permissions before deploying a production workload.

# 🗁 Cloud Networking Fundamentals

### 🖆 Virtual Private Cloud

A Virtual Private Cloud (VPC) or equivalent virtual network provides an isolated logical network for cloud resources.

It defines:

* IP address ranges.
* Subnets.
* Routing.
* Network security.
* Connectivity.
* Resource segmentation.

### 🖆 Public and Private Subnets

A public subnet typically has a route to an internet gateway.

A private subnet does not provide direct inbound internet routing to its resources.

Private resources may use controlled outbound connectivity through NAT or private service endpoints.

### 🖆 Example Network Architecture

```mermaid
flowchart TD
    INTERNET[Internet]
    IGW[Internet Gateway]
    VPC[Virtual Private Cloud]
    PUBLIC[Public Subnet]
    PRIVATE[Private Subnet]
    DB[Database Subnet]
    LB[Load Balancer]
    APP[Application Servers]
    DATABASE[(Database)]

    INTERNET --> IGW
    IGW --> VPC
    VPC --> PUBLIC
    VPC --> PRIVATE
    VPC --> DB

    PUBLIC --> LB
    LB --> APP
    APP --> DATABASE
```

### 🖆 Network Segmentation

Network segmentation divides infrastructure into separate security and operational zones.

Benefits:

* Limits unnecessary communication.
* Reduces attack surface.
* Controls traffic flow.
* Separates public and private workloads.
* Helps enforce security policies.

### 🖆 Load Balancing

A load balancer distributes incoming requests across multiple backend resources.

Common benefits:

* Improved availability.
* Traffic distribution.
* Horizontal scalability.
* Health-based routing.
* Reduced pressure on individual servers.

# 🗁 Cloud Architecture Quality Attributes

### 🖆 Scalability

Scalability is the ability to adjust resource capacity according to workload demand.

Two primary approaches:

* Vertical scaling: Increase or decrease the resources of an existing instance.
* Horizontal scaling: Add or remove instances.

### 🖆 Availability

Availability measures how often a service is operational and accessible.

\[
Availability =
\frac{Uptime}{Total\ Time}
\times 100
\]

A system with redundancy, health checks, and failover mechanisms can reduce the impact of infrastructure failures.

### 🖆 Reliability

Reliability is the ability of a system to perform its required functions consistently.

Reliability techniques include:

* Redundancy.
* Replication.
* Automated recovery.
* Fault isolation.
* Backup and restore.
* Monitoring.
* Tested recovery procedures.

### 🖆 Performance

Performance describes how efficiently the system processes requests.

Important metrics:

* Response time.
* Latency.
* Throughput.
* CPU utilization.
* Memory utilization.
* Database query duration.
* Network throughput.

### 🖆 Security

Security protects cloud resources and information against unauthorized access, modification, disclosure, and disruption.

Core practices:

* Least privilege.
* Encryption.
* Identity federation.
* Network segmentation.
* Secret management.
* Vulnerability management.
* Audit logging.
* Security monitoring.

### 🖆 Cost Optimization

Cloud architecture should use resources efficiently.

Common techniques:

* Right-sizing.
* Autoscaling.
* Storage lifecycle policies.
* Scheduling non-production resources.
* Monitoring data transfer costs.
* Eliminating unused resources.
* Using appropriate pricing models.

# 🗁 Shared Responsibility Model

### 🖆 What Is Shared Responsibility?

The shared responsibility model divides security and operational responsibilities between the cloud provider and the customer.

The provider is responsible for security of the cloud, while the customer is responsible for security in the cloud according to the selected service model.

### 🖆 Provider Responsibilities

Common provider responsibilities include:

* Physical data center security.
* Physical hardware.
* Core networking infrastructure.
* Virtualization infrastructure.
* Underlying managed service infrastructure.

### 🖆 Customer Responsibilities

Customer responsibilities may include:

* User access management.
* Application security.
* Data classification.
* Data protection.
* Workload configuration.
* Network access policies.
* Operating system security for IaaS.
* Application-level monitoring.

### 🖆 Responsibility by Service Model

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical security | Provider | Provider | Provider |
| Hardware | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Operating system | Customer | Provider | Provider |
| Runtime | Customer | Provider | Provider |
| Application | Customer | Customer | Provider |
| Data governance | Customer | Customer | Customer |
| User access configuration | Customer | Customer | Customer |

Exact responsibilities vary by service and provider. Customers should review the relevant service documentation and contracts.

# 🗁 Cloud Architecture Security Fundamentals

### 🖆 Defense in Depth

Defense in depth uses multiple independent security controls.

For example:

1. Identity verification.
2. Network security.
3. Application security.
4. Data encryption.
5. Monitoring and alerting.
6. Incident response.

```mermaid
flowchart TD
    USER[User]
    IAM[Identity Security]
    NETWORK[Network Security]
    APP[Application Security]
    DATA[Data Protection]
    MONITOR[Security Monitoring]

    USER --> IAM
    IAM --> NETWORK
    NETWORK --> APP
    APP --> DATA
    DATA --> MONITOR
```

### 🖆 Zero Trust

Zero Trust is a security approach that avoids automatically trusting users or systems based on their network location.

Important principles:

* Verify explicitly.
* Use least privilege.
* Assume breach.
* Continuously evaluate access.
* Monitor activity.
* Enforce contextual access policies.

### 🖆 Encryption

Encryption protects data from unauthorized disclosure.

Two important categories:

**Encryption at rest**

Protects stored information.

Examples:

* Database encryption.
* Encrypted disks.
* Encrypted object storage.

**Encryption in transit**

Protects data moving between systems.

Examples:

* HTTPS.
* TLS.
* Secure VPN tunnels.

### 🖆 Identity-Based Access

Access should be assigned to identities through roles and policies.

Avoid using broad permissions or permanent credentials when more restricted alternatives are available.

# 🗁 Cloud Operations Fundamentals

### 🖆 Infrastructure Monitoring

Infrastructure monitoring tracks resource health and utilization.

Important metrics:

* CPU.
* Memory.
* Disk usage.
* Network throughput.
* Instance health.
* Storage capacity.

### 🖆 Application Monitoring

Application monitoring evaluates application behavior.

Examples:

* Request rate.
* Error rate.
* Response time.
* Transaction success.
* API availability.
* Database connection failures.

### 🖆 Centralized Logging

Centralized logging collects logs from distributed workloads.

Benefits:

* Easier troubleshooting.
* Security investigation.
* Operational visibility.
* Audit support.
* Incident analysis.

### 🖆 Backup and Recovery

Cloud architecture should define:

* Backup frequency.
* Retention.
* Encryption.
* Recovery objectives.
* Geographic protection.
* Restore testing.
* Access restrictions.

A backup is not sufficient evidence of recoverability until restoration has been tested.

# 🗁 Cloud Architecture Example

### 🖆 Online Shopping Platform

Consider an online shopping platform with the following requirements:

* Customer registration.
* Product browsing.
* Shopping carts.
* Order processing.
* Payment integration.
* Inventory management.
* Email notifications.

A possible architecture:

```mermaid
flowchart TD
    CUSTOMER[Customer]
    DNS[DNS and CDN]
    WAF[Web Application Firewall]
    LB[Load Balancer]
    WEB[Web Application]
    API[Backend API]
    AUTH[Identity Service]
    ORDER[Order Service]
    PRODUCT[Product Service]
    PAYMENT[Payment Integration]
    INVENTORY[Inventory Service]
    QUEUE[Message Queue]
    DB[(Managed Database)]
    CACHE[(Redis Cache)]
    STORAGE[(Object Storage)]
    EMAIL[Email Service]
    MONITOR[Centralized Monitoring]

    CUSTOMER --> DNS
    DNS --> WAF
    WAF --> LB
    LB --> WEB
    WEB --> API

    API --> AUTH
    API --> ORDER
    API --> PRODUCT

    ORDER --> PAYMENT
    ORDER --> INVENTORY
    ORDER --> QUEUE

    PRODUCT --> DB
    ORDER --> DB
    INVENTORY --> DB

    PRODUCT --> CACHE
    WEB --> STORAGE
    QUEUE --> EMAIL

    MONITOR -. Observes .-> API
    MONITOR -. Observes .-> ORDER
    MONITOR -. Observes .-> DB
```

### 🖆 Architecture Component Responsibilities

| Component | Responsibility |
|---|---|
| DNS | Resolves application domain names |
| CDN | Caches static content near users |
| WAF | Filters malicious web traffic |
| Load balancer | Distributes incoming requests |
| Web application | Provides user interface |
| Backend API | Coordinates application operations |
| Identity service | Handles authentication |
| Order service | Manages customer orders |
| Product service | Manages product information |
| Payment integration | Communicates with payment provider |
| Inventory service | Tracks product availability |
| Message queue | Supports asynchronous processing |
| Database | Stores application records |
| Redis | Provides caching |
| Object storage | Stores product images and files |
| Monitoring | Collects operational telemetry |

### 🖆 Architecture Considerations

A production design should additionally address:

* Database high availability.
* Transaction consistency.
* Payment idempotency.
* Queue retry policies.
* Dead-letter queues.
* Rate limiting.
* API authentication.
* Data encryption.
* Backup and restore.
* Disaster recovery.
* Autoscaling.
* Cost monitoring.

# 🗁 Practical Labs

### 🖆 Lab: Identify Cloud Architecture Components

Create a list of cloud resources required for a basic web application.

Include:

* Compute.
* Storage.
* Database.
* Networking.
* Security.
* Identity.
* Monitoring.
* Backup.

Explain the responsibility of each resource.

### 🖆 Lab: Compare Cloud Service Models

Choose one application and describe how it could be deployed using:

* IaaS.
* PaaS.
* SaaS.

Identify which responsibilities move to the cloud provider in each model.

### 🖆 Lab: Design a Cloud Network

Create a virtual network with:

* One public subnet.
* Two private application subnets.
* One database subnet.
* Internet gateway.
* NAT gateway.
* Load balancer.
* Security groups or equivalent controls.

Create a Mermaid architecture diagram.

### 🖆 Lab: Provision Infrastructure with Terraform

Create Terraform configuration for:

* A virtual network.
* A subnet.
* A security group.
* A virtual machine.

Run formatting, validation, and planning commands. Review the plan before applying changes.

### 🖆 Lab: Design for Availability

Design a web application across two availability zones.

Include:

* Load balancer.
* Multiple application instances.
* Database replication or managed high availability.
* Health checks.
* Monitoring.
* Backup.

Explain what happens if one availability zone becomes unavailable.

# 🗁 Best Practices

* Design architecture around explicit business requirements.
* Choose cloud services based on workload characteristics.
* Use multiple availability zones for workloads requiring higher availability.
* Separate public and private resources.
* Apply least-privilege access.
* Prefer managed services when they satisfy operational and business requirements.
* Automate infrastructure provisioning.
* Use centralized logging and monitoring.
* Design for failure and recovery.
* Protect data with encryption.
* Test backup restoration.
* Document architectural decisions.
* Monitor costs continuously.
* Review architecture as requirements change.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is cloud computing architecture?
2. What is the difference between frontend and backend?
3. Explain the control plane and data plane.
4. What are IaaS, PaaS, and SaaS?
5. What is the difference between a public cloud and a private cloud?
6. Explain regions, availability zones, and edge locations.
7. What are the major cloud infrastructure components?
8. What is Infrastructure as Code?
9. What is the difference between public and private subnets?
10. What is the purpose of a load balancer?
11. Explain the shared responsibility model.
12. What is defense in depth?
13. What is Zero Trust?
14. Why should cloud architectures include backup and recovery?
15. What is the difference between scalability and availability?

### 🖆 Practical Assignment

Design a cloud architecture for a company that operates an online business application.

The architecture must include:

* Public-facing web application.
* Backend API.
* Managed database.
* Object storage.
* Private application network.
* Load balancing.
* Identity and access management.
* Security controls.
* Centralized monitoring.
* Backup and recovery.

Provide:

* Architecture diagram.
* Component inventory.
* Network design.
* Security design.
* Deployment model.
* Service model.
* Availability strategy.
* Cost considerations.
* Shared responsibility analysis.

Use Mermaid for all diagrams.

# 🗁 Summary

Cloud architecture fundamentals explain how infrastructure, applications, networks, storage, databases, security, and operational services combine to form a cloud environment.

Understanding service models, deployment models, global infrastructure, resource provisioning, networking, and shared responsibility is essential for making sound architectural decisions.

A strong foundation enables cloud architects and engineers to design systems that are secure, scalable, reliable, maintainable, and aligned with business requirements.
