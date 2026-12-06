# Public, Private, and Hybrid Cloud

Cloud deployment models describe how cloud infrastructure is owned, managed, operated, and made available to users or organizations.

The three fundamental deployment models are:

* **Public Cloud:** Infrastructure and services are provided by a third-party cloud provider and shared among multiple customers.
* **Private Cloud:** Cloud infrastructure is dedicated to a single organization.
* **Hybrid Cloud:** A combination of public and private cloud environments connected to operate as a unified infrastructure.

Each model offers different levels of control, flexibility, scalability, security, and operational responsibility.

Understanding these models helps organizations select an infrastructure strategy that aligns with their technical requirements, business objectives, regulatory obligations, and budget.

# 🗁 Public Cloud

### 🖆 What Is Public Cloud?

A public cloud is a cloud computing environment operated by a third-party provider that delivers computing resources and services over the internet.

The provider owns and manages the underlying infrastructure, including physical servers, networking equipment, storage systems, and data centers.

Customers access resources through web consoles, command-line interfaces, APIs, or SDKs.

Common public cloud providers include:

* Amazon Web Services (AWS)
* Microsoft Azure
* Google Cloud Platform (GCP)
* Oracle Cloud Infrastructure (OCI)
* Alibaba Cloud

### 🖆 Public Cloud Architecture

Public cloud providers operate large-scale data centers containing physical infrastructure.

Resources are virtualized and distributed among customers through a multi-tenant architecture.

```mermaid
flowchart TB
    subgraph Provider["Public Cloud Provider"]
        DC["Cloud Data Centers"]
        VM["Virtual Machines"]
        ST["Cloud Storage"]
        DB["Managed Databases"]
        NET["Virtual Networking"]
        DC --> VM
        DC --> ST
        DC --> DB
        DC --> NET
    end

    U1["Customer A"] --> VM
    U2["Customer B"] --> ST
    U3["Customer C"] --> DB
    U4["Customer D"] --> NET
```

Multiple customers use the provider's infrastructure while logical isolation mechanisms keep their resources and data separated.

### 🖆 Multi-Tenancy

Multi-tenancy is an architecture in which multiple customers share underlying infrastructure while maintaining logically isolated environments.

For example:

* Customer A runs virtual machines.
* Customer B stores application files.
* Customer C operates managed databases.
* Customer D deploys containerized applications.

Although these customers share physical infrastructure, they have separate accounts, permissions, networks, and resource configurations.

### 🖆 Characteristics of Public Cloud

* Third-party infrastructure ownership.
* Internet-accessible services.
* Shared physical infrastructure.
* Logical isolation between customers.
* On-demand resource provisioning.
* Elastic scalability.
* Consumption-based pricing.
* Provider-managed physical infrastructure.
* Access through APIs, consoles, and CLI tools.

### 🖆 Advantages of Public Cloud

**Scalability**

Organizations can increase or decrease resources according to workload requirements without purchasing additional physical hardware.

**Cost Efficiency**

Customers generally pay for the resources they consume. They do not need to purchase and maintain their own data center infrastructure.

**Global Availability**

Major providers operate geographically distributed regions and availability zones, allowing applications to serve users across different locations.

**Rapid Deployment**

Infrastructure can be provisioned within minutes through consoles, APIs, automation tools, and infrastructure-as-code systems.

**Managed Services**

Providers offer managed databases, message queues, monitoring platforms, serverless computing, and other services.

**Reduced Infrastructure Maintenance**

The provider handles physical hardware maintenance, data center operations, and much of the underlying infrastructure management.

### 🖆 Disadvantages of Public Cloud

**Limited Physical Control**

Customers cannot directly control the provider's physical servers, networking hardware, or data center facilities.

**Security Responsibility**

Although providers secure their infrastructure, customers remain responsible for many configuration-level security controls.

**Vendor Dependency**

Applications built around provider-specific services may become difficult or expensive to migrate.

**Unpredictable Costs**

Poor resource management, excessive data transfer, unused resources, and unexpected workload growth can increase expenses.

**Compliance Requirements**

Organizations must ensure that their cloud configurations and data-processing practices satisfy applicable regulatory requirements.

**Internet Dependency**

Access to cloud services generally depends on reliable network connectivity.

### 🖆 Public Cloud Use Cases

* Web applications and websites.
* Development and testing environments.
* SaaS applications.
* Big data processing.
* Machine learning workloads.
* Container orchestration.
* Global application deployment.
* Variable or unpredictable workloads.
* Backup and disaster recovery.

### 🖆 Public Cloud Example

An e-commerce company experiences significantly higher traffic during seasonal sales.

Instead of purchasing permanent hardware for peak demand, it deploys its application on public cloud infrastructure.

During normal operations:

* A small number of application instances handle traffic.
* Database resources operate at normal capacity.
* Storage usage remains relatively predictable.

During seasonal sales:

* Auto scaling increases application instances.
* Load balancing distributes incoming requests.
* Database capacity increases when necessary.
* Monitoring services track system performance.

After demand decreases, unnecessary resources can be scaled down.

This approach allows the company to handle temporary traffic increases without maintaining peak-capacity infrastructure throughout the year.

# 🗁 Private Cloud

### 🖆 What Is Private Cloud?

A private cloud is a cloud computing environment dedicated exclusively to a single organization.

Its infrastructure may be hosted:

* Inside the organization's own data center.
* At a third-party colocation facility.
* By a managed hosting provider.
* Through a dedicated private cloud service.

Unlike a public cloud, private cloud infrastructure is not shared with unrelated customers as a multi-tenant public environment.

An organization generally has greater control over infrastructure configuration, network architecture, security policies, and resource allocation.

### 🖆 Private Cloud Architecture

A private cloud typically includes dedicated compute, storage, networking, virtualization, and management components.

```mermaid
flowchart TB
    USERS["Organization Users"]
    PORTAL["Private Cloud Management Portal"]

    subgraph PRIVATE["Organization Private Cloud"]
        ORCH["Orchestration Platform"]
        HV["Hypervisor Layer"]
        VM1["Application VM"]
        VM2["Database VM"]
        VM3["Internal Services VM"]
        STORAGE["Dedicated Storage"]
        NETWORK["Private Network"]
        ORCH --> HV
        HV --> VM1
        HV --> VM2
        HV --> VM3
        VM1 --> STORAGE
        VM2 --> STORAGE
        VM3 --> STORAGE
        NETWORK --- VM1
        NETWORK --- VM2
        NETWORK --- VM3
    end

    USERS --> PORTAL
    PORTAL --> ORCH
```

### 🖆 Private Cloud Technologies

Private cloud environments can be implemented using different infrastructure platforms.

Common technologies include:

* **OpenStack:** An open-source platform for building and managing private and public cloud infrastructure.
* **VMware Cloud Foundation:** A software-defined infrastructure platform for private and hybrid cloud environments.
* **Microsoft Azure Local:** A platform for running Azure-connected infrastructure in customer-controlled locations.
* **Apache CloudStack:** An open-source platform for managing cloud infrastructure.
* **Proxmox VE:** A virtualization platform that can form part of a private infrastructure environment.

A virtualization environment alone does not automatically constitute a complete private cloud. Cloud capabilities such as self-service provisioning, resource pooling, automation, and metered usage may also be required.

### 🖆 Characteristics of Private Cloud

* Dedicated infrastructure for one organization.
* Greater control over infrastructure.
* Customizable security policies.
* Configurable network architecture.
* Organization-specific resource management.
* Potentially greater control over data location.
* Private access through internal or secured networks.
* Higher infrastructure management responsibility.

### 🖆 Advantages of Private Cloud

**Greater Control**

Organizations can customize infrastructure, operating systems, network policies, storage configurations, and security controls.

**Dedicated Resources**

The environment is reserved for one organization, reducing dependence on shared public infrastructure capacity.

**Customization**

Infrastructure can be designed around specialized hardware, legacy applications, or specific operational requirements.

**Data Governance**

Organizations can maintain greater control over data storage locations, access policies, and infrastructure operations.

**Compliance Support**

Private infrastructure can make certain regulatory and organizational control requirements easier to implement.

However, using private cloud infrastructure does not automatically guarantee compliance.

**Predictable Infrastructure Ownership**

Organizations can plan infrastructure capacity and operating expenses around their own workload requirements.

### 🖆 Disadvantages of Private Cloud

**High Initial Investment**

Organizations may need to purchase servers, storage systems, networking equipment, licenses, and data center facilities.

**Operational Complexity**

Infrastructure requires ongoing administration, monitoring, patching, security management, and capacity planning.

**Limited Elasticity**

Scaling may require purchasing and installing additional hardware.

**Maintenance Responsibility**

The organization or its contracted provider must maintain the infrastructure.

**Capacity Planning Challenges**

Over-provisioning wastes resources, while under-provisioning can reduce application performance and availability.

**Specialized Skills**

Operating private cloud platforms requires expertise in virtualization, networking, storage, automation, and infrastructure security.

### 🖆 Private Cloud Use Cases

* Financial institutions.
* Government infrastructure.
* Healthcare information systems.
* Highly regulated workloads.
* Legacy enterprise applications.
* Internal business systems.
* Specialized computing environments.
* Applications requiring dedicated infrastructure.
* Workloads with specific data residency requirements.

### 🖆 Private Cloud Example

A financial institution operates sensitive internal banking applications.

It builds a private cloud environment inside its controlled data center.

The infrastructure includes:

* Dedicated virtualization hosts.
* Private networking.
* Encrypted storage.
* Centralized identity management.
* Internal monitoring systems.
* Automated virtual machine provisioning.

The institution manages access policies and infrastructure configurations according to its internal security and operational requirements.

# 🗁 Hybrid Cloud

### 🖆 What Is Hybrid Cloud?

A hybrid cloud combines private cloud infrastructure with public cloud services, allowing workloads and data to operate across both environments.

The environments are connected through networking, identity, security, and management mechanisms.

Organizations use hybrid cloud architectures when they need the control of private infrastructure alongside the scalability and service availability of public cloud platforms.

A hybrid cloud is more than simply having a private server and a public cloud account. Meaningful integration and coordinated operations are essential.

### 🖆 Hybrid Cloud Architecture

A hybrid cloud connects private infrastructure with public cloud services.

```mermaid
flowchart TB
    USERS["Users and Applications"]

    subgraph PRIVATE["Private Cloud"]
        PAPP["Internal Applications"]
        PDB["Private Database"]
        PST["Private Storage"]
        PAPP --> PDB
        PDB --> PST
    end

    subgraph PUBLIC["Public Cloud"]
        WEB["Public Web Application"]
        API["Cloud APIs"]
        OBJ["Object Storage"]
        WEB --> API
        API --> OBJ
    end

    USERS --> WEB
    USERS --> PAPP

    PRIVATE <-->|"VPN / Dedicated Connection"| PUBLIC
```

### 🖆 Hybrid Cloud Connectivity

Private and public cloud environments need secure and reliable communication.

Common connectivity methods include:

**Site-to-Site VPN**

An encrypted tunnel connects private infrastructure with a public cloud network over the internet.

**Dedicated Network Connections**

Organizations can use dedicated connectivity services to establish private network connections to cloud providers.

Examples include:

* AWS Direct Connect.
* Azure ExpressRoute.
* Google Cloud Interconnect.

**Private Networking**

Virtual private networks, routing policies, private endpoints, and firewall rules help control communication between environments.

### 🖆 Characteristics of Hybrid Cloud

* Combines private and public cloud infrastructure.
* Supports workload distribution across environments.
* Requires secure connectivity.
* Enables flexible infrastructure placement.
* Supports gradual cloud migration.
* Can integrate existing enterprise systems.
* Requires coordinated identity and security management.
* Can distribute backup and disaster recovery workloads.

### 🖆 Advantages of Hybrid Cloud

**Flexible Workload Placement**

Organizations can select where applications and data should operate based on security, performance, cost, and compliance requirements.

**Gradual Cloud Migration**

Existing applications can remain on private infrastructure while new services are deployed in the public cloud.

**Public Cloud Scalability**

Organizations can use public cloud resources when private infrastructure reaches its capacity limits.

**Disaster Recovery**

Public cloud infrastructure can provide backup storage, recovery environments, and additional infrastructure during failures.

**Data Control**

Sensitive workloads can remain within private infrastructure while less sensitive or externally accessible services use public cloud resources.

**Legacy System Integration**

Organizations can modernize selected application components without immediately replacing their entire infrastructure.

### 🖆 Disadvantages of Hybrid Cloud

**Architectural Complexity**

Operating multiple environments introduces additional networking, security, identity, and management challenges.

**Connectivity Dependency**

Applications that depend on communication between environments may experience problems when network connections become unavailable.

**Data Transfer Costs**

Moving large volumes of data between private and public infrastructure can introduce additional costs.

**Security Coordination**

Security policies, access controls, encryption, and monitoring must remain consistent across environments.

**Operational Complexity**

Teams need expertise in both private infrastructure and public cloud platforms.

**Troubleshooting Difficulty**

Failures can involve several interconnected components, making root-cause analysis more difficult.

### 🖆 Hybrid Cloud Use Cases

* Enterprise application modernization.
* Gradual migration to public cloud.
* Disaster recovery.
* Cloud bursting.
* Hybrid data processing.
* Regulated enterprise workloads.
* Legacy application integration.
* Distributed development environments.

### 🖆 Hybrid Cloud Example

A company operates an enterprise application using a private database and internal business services.

It wants to make its customer-facing application globally accessible without moving all sensitive data to public cloud infrastructure.

The company implements a hybrid architecture:

* Customer-facing web services run in the public cloud.
* Sensitive business data remains in the private environment.
* Secure VPN or dedicated connectivity links the environments.
* Identity management controls access across both environments.
* Monitoring systems track application performance and connectivity.

This architecture combines public cloud scalability with private infrastructure control.

# 🗁 Public vs Private vs Hybrid Cloud

### 🖆 Comparison Table

| Feature | Public Cloud | Private Cloud | Hybrid Cloud |
|---|---|---|---|
| Infrastructure | Provider-owned shared infrastructure | Dedicated to one organization | Combination of both |
| Ownership | Cloud provider | Organization or contracted provider | Multiple ownership models |
| Resource Sharing | Multi-tenant | Single-organization environment | Depends on each environment |
| Control | Provider-managed infrastructure | Greater organizational control | Distributed control |
| Scalability | Highly elastic | Depends on available capacity | Combines private capacity and public elasticity |
| Initial Investment | Generally low | Generally high | Variable |
| Maintenance | Provider manages physical infrastructure | Organization or provider manages dedicated infrastructure | Shared responsibilities |
| Customization | Depends on provider services | Extensive | Varies by environment |
| Connectivity | Usually internet-based or private access | Internal or secured access | Private and public connectivity |
| Complexity | Relatively lower infrastructure management | Higher infrastructure management | High integration complexity |
| Typical Use | General-purpose cloud workloads | Dedicated enterprise workloads | Mixed enterprise workloads |

### 🖆 Deployment Model Decision Flow

```mermaid
flowchart TD
    START["Start: Choose a Cloud Deployment Model"]
    CONTROL{"Is dedicated infrastructure<br/>and extensive control required?"}
    SCALE{"Is rapid public cloud<br/>scalability important?"}
    INTEGRATION{"Must existing private<br/>infrastructure be retained?"}

    PRIVATE["Private Cloud"]
    PUBLIC["Public Cloud"]
    HYBRID["Hybrid Cloud"]

    START --> CONTROL
    CONTROL -->|Yes| INTEGRATION
    CONTROL -->|No| SCALE
    SCALE -->|Yes| PUBLIC
    SCALE -->|No| INTEGRATION
    INTEGRATION -->|Yes| HYBRID
    INTEGRATION -->|No| PRIVATE
```

This decision flow provides a simplified starting point. Actual deployment decisions should also consider security, compliance, application dependencies, operational maturity, and total cost of ownership.

# 🗁 Cloud Bursting

### 🖆 What Is Cloud Bursting?

Cloud bursting is a hybrid cloud deployment strategy in which an application normally runs on private infrastructure but temporarily uses public cloud resources when demand exceeds available private capacity.

It allows organizations to handle workload spikes without maintaining permanent peak-capacity infrastructure.

### 🖆 Cloud Bursting Architecture

```mermaid
flowchart TB
    USERS["Incoming Requests"]
    LB["Load Balancer"]
    PRIVATE["Private Cloud Resources"]
    MONITOR["Capacity Monitoring"]
    PUBLIC["Public Cloud Resources"]

    USERS --> LB
    LB --> PRIVATE
    MONITOR -->|Capacity Threshold Exceeded| PUBLIC
    LB --> PUBLIC
```

### 🖆 How Cloud Bursting Works

1. An application normally operates on private cloud infrastructure.
2. Monitoring systems track CPU, memory, network, and application demand.
3. When resource utilization reaches a predefined threshold, additional resources are provisioned in the public cloud.
4. Load balancing distributes incoming requests across available resources.
5. When demand decreases, unnecessary public cloud resources are released.

### 🖆 Cloud Bursting Example

An online ticketing platform normally processes requests using its private infrastructure.

During a major ticket sale, incoming traffic increases dramatically.

The platform provisions additional public cloud application instances and distributes traffic across private and public resources.

After the event, public cloud instances are removed.

### 🖆 Cloud Bursting Considerations

* Application architecture must support horizontal scaling.
* Network connectivity must handle additional traffic.
* Data synchronization must be reliable.
* Security policies must work across both environments.
* Public cloud capacity must be available when required.
* Data transfer and temporary resource costs must be considered.

Not every application can use cloud bursting effectively. Applications with tightly coupled state, strict latency requirements, or difficult data dependencies may require architectural changes.

# 🗁 Choosing the Right Deployment Model

### 🖆 Factors to Consider

**Security Requirements**

Evaluate the sensitivity of application data, access requirements, encryption policies, and threat model.

**Regulatory Compliance**

Identify requirements related to data residency, retention, auditability, and infrastructure controls.

**Scalability**

Determine whether workloads have predictable demand or experience significant traffic variations.

**Budget**

Compare initial infrastructure investment, operational expenses, licensing, support, and cloud consumption costs.

**Operational Skills**

Assess whether the organization can operate private infrastructure or prefers provider-managed services.

**Application Architecture**

Consider application dependencies, state management, latency requirements, and integration complexity.

**Availability Requirements**

Determine the necessary availability targets, redundancy mechanisms, and disaster recovery objectives.

### 🖆 Total Cost of Ownership

The cheapest deployment model is not necessarily the one with the lowest initial cost.

A complete cost analysis should consider:

* Infrastructure acquisition.
* Hardware maintenance.
* Software licensing.
* Data center operations.
* Network connectivity.
* Cloud service consumption.
* Data transfer.
* Backup and disaster recovery.
* Security operations.
* Engineering and administrative labor.

Total Cost of Ownership (TCO) provides a broader view of the financial impact of operating an infrastructure environment.

# 🗁 Common Misconceptions

### 🖆 Public Cloud Is Not Automatically Less Secure

Public cloud providers operate sophisticated infrastructure security programs.

However, customers must correctly configure identities, networks, storage permissions, encryption, and application security.

### 🖆 Private Cloud Does Not Automatically Mean On-Premises

Private cloud infrastructure can be hosted in an organization's own data center or by an external provider.

The defining characteristic is dedicated use by a single organization, not necessarily physical location.

### 🖆 Hybrid Cloud Is Not Simply Multi-Cloud

Hybrid cloud combines private infrastructure with public cloud environments.

Multi-cloud means using services from multiple cloud providers. An organization can use multiple public cloud providers without operating a private cloud.

### 🖆 Cloud Deployment Does Not Eliminate Infrastructure Management

Cloud providers manage different infrastructure layers depending on the service model.

Organizations still need to manage their applications, configurations, data, access controls, and operational processes.

# 🗁 Practical Exercises

### 🖆 Exercise: Compare Deployment Models

Choose an organization such as a bank, e-commerce company, university, or software development agency.

Evaluate which deployment model would be appropriate for its workloads.

Document:

* Security requirements.
* Scalability requirements.
* Data storage requirements.
* Operational responsibilities.
* Infrastructure costs.
* Availability requirements.

### 🖆 Exercise: Design a Hybrid Cloud Architecture

Design an architecture containing:

* A public-facing web application.
* A private database.
* Secure connectivity between environments.
* Centralized identity management.
* Monitoring and logging.
* Backup and disaster recovery.

Draw the architecture using Mermaid.

### 🖆 Exercise: Evaluate Cloud Bursting

Assume a private application normally handles 1,000 requests per second but occasionally receives 10,000 requests per second.

Determine:

* The private infrastructure capacity.
* The threshold for provisioning public resources.
* The required scaling strategy.
* The load balancing approach.
* The method for handling shared application state.
* The conditions for scaling down.

# 🗁 Key Takeaways

* Public cloud provides services through third-party shared infrastructure.
* Private cloud provides a dedicated cloud environment for one organization.
* Hybrid cloud integrates private and public cloud environments.
* Multi-tenancy allows multiple customers to share physical infrastructure with logical isolation.
* Private cloud provides greater infrastructure control but requires more operational responsibility.
* Public cloud offers elastic scalability and managed services.
* Hybrid cloud supports workload distribution and gradual cloud migration.
* Cloud bursting temporarily extends private infrastructure using public cloud resources.
* Deployment decisions should consider security, compliance, scalability, cost, and operational complexity.

# 🗁 Further Learning

* [NIST SP 800-145: The NIST Definition of Cloud Computing](https://csrc.nist.gov/pubs/sp/800/145/final)
* [AWS Cloud Computing](https://aws.amazon.com/what-is-cloud-computing/)
* [Microsoft Azure Cloud Concepts](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/)
* [Google Cloud Architecture Framework](https://cloud.google.com/architecture/framework)
