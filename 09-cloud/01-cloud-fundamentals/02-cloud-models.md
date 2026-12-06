# Cloud Models

Cloud models describe how cloud computing environments are deployed, organized, accessed, and consumed.

Understanding cloud models helps organizations choose an infrastructure approach that matches their technical requirements, security policies, operational capabilities, compliance obligations, and budget.

Cloud models are commonly discussed in two related categories:

* **Deployment models:** Describe where cloud infrastructure is hosted, who owns or operates it, and how access is provided.
* **Service models:** Describe the level of computing services provided by a cloud provider and the responsibilities retained by the customer.

This document focuses on the general classification and characteristics of cloud models. The individual service models, including IaaS, PaaS, and SaaS, are examined in detail in the next document.

# 🗁 Cloud Deployment Models

Cloud deployment models describe the environment in which cloud infrastructure is deployed and made available.

The commonly recognized deployment models are:

* Public cloud.
* Private cloud.
* Community cloud.
* Hybrid cloud.

Multi-cloud is also an important modern deployment strategy in which an organization uses services from multiple cloud providers.

### 🖆 Public Cloud

A public cloud is a cloud environment operated by a cloud service provider and made available to customers over a network.

The provider owns or controls the underlying infrastructure and is responsible for operating the cloud platform.

Customers provision and manage the resources they consume according to the provider's service agreements and security boundaries.

Examples of public cloud providers include:

* Amazon Web Services (AWS).
* Microsoft Azure.
* Google Cloud Platform (GCP).
* Oracle Cloud Infrastructure (OCI).

**Characteristics:**

* Infrastructure is operated by a cloud provider.
* Multiple customers share the provider's underlying infrastructure.
* Customers receive logically isolated environments.
* Resources can be provisioned on demand.
* Capacity can be scaled according to service limits.
* Pricing commonly includes usage-based and subscription-based options.
* Services are accessible through consoles, APIs, CLI tools, and SDKs.

**Advantages:**

* No requirement to purchase physical data center hardware.
* Access to a wide range of managed services.
* Rapid resource provisioning.
* Geographic deployment options.
* Flexible capacity management.
* Reduced responsibility for physical infrastructure maintenance.

**Disadvantages:**

* Dependence on the provider's services and availability.
* Potentially complex usage-based billing.
* Less direct control over physical infrastructure.
* Data residency and regulatory requirements must be evaluated.
* Provider-specific services can introduce vendor dependency.

**Typical use cases:**

* Web and mobile application hosting.
* Development and testing environments.
* Data analytics.
* Backup and disaster recovery.
* Content delivery.
* Scalable application infrastructure.

### 🖆 Private Cloud

A private cloud is a cloud environment dedicated to a single organization.

It may be hosted in the organization's own data center or operated by a third-party provider in a dedicated environment.

Unlike a public cloud's shared infrastructure model, private cloud resources are dedicated to one organization.

Private cloud platforms commonly use virtualization, software-defined networking, automation, and self-service provisioning.

Examples of technologies used to build private cloud environments include:

* OpenStack.
* VMware Cloud Foundation.
* Microsoft Azure Local.
* CloudStack.

**Characteristics:**

* Infrastructure is dedicated to one organization.
* Greater control over infrastructure configuration.
* Internal policies can govern resource allocation.
* Access can be restricted to organizational users and systems.
* Hardware and platform operations may be managed internally or by a service provider.
* Capacity depends on the infrastructure available to the organization.

**Advantages:**

* Greater control over infrastructure.
* Dedicated resource environments.
* Customizable security and network policies.
* Support for specialized workloads.
* Greater control over physical data location when self-hosted.

**Disadvantages:**

* Higher infrastructure acquisition costs when self-hosted.
* Requires skilled infrastructure administrators.
* Hardware capacity must be planned and maintained.
* Scaling may require additional infrastructure investment.
* The organization retains significant operational responsibilities.

**Typical use cases:**

* Organizations with strict infrastructure control requirements.
* Specialized enterprise workloads.
* Environments with specific regulatory or data governance requirements.
* Systems that depend on existing private infrastructure.
* Applications requiring dedicated infrastructure.

### 🖆 Community Cloud

A community cloud is a cloud environment shared by multiple organizations that have common requirements, such as security, compliance, operational policies, or mission objectives.

The environment may be owned, managed, or operated by one or more participating organizations, a third party, or a combination of them.

**Characteristics:**

* Infrastructure serves a defined community of organizations.
* Participants share common requirements.
* Access is limited to authorized community members.
* Costs and operational responsibilities may be shared.
* Governance is defined according to the community's needs.

**Advantages:**

* Shared infrastructure costs.
* Common security and compliance controls.
* Collaboration between participating organizations.
* More specialized governance than a general-purpose shared environment.

**Disadvantages:**

* Governance can become complex.
* Participants may disagree about operational priorities.
* Resource allocation requires coordination.
* Customization may be limited by shared requirements.
* Responsibility for management must be clearly defined.

**Typical use cases:**

* Government departments with shared requirements.
* Healthcare organizations.
* Research institutions.
* Educational institutions.
* Industry groups with common compliance requirements.

### 🖆 Hybrid Cloud

A hybrid cloud combines two or more distinct infrastructure environments, such as private cloud and public cloud, connected in a way that allows data and applications to operate across them.

For example, an organization may run sensitive databases in a private environment while hosting its public-facing application services in a public cloud.

Hybrid cloud architecture requires appropriate connectivity, identity integration, security controls, and operational coordination.

**Characteristics:**

* Combines multiple infrastructure environments.
* Workloads can be distributed across environments.
* Connectivity links the environments.
* Data and application integration is required.
* Security and governance must be coordinated.
* Organizations can retain existing infrastructure while adopting public cloud services.

**Advantages:**

* Flexibility in workload placement.
* Gradual migration from on-premises infrastructure.
* Ability to retain selected systems in private environments.
* Access to public cloud scalability.
* Support for different data governance requirements.

**Disadvantages:**

* More complex architecture.
* Network connectivity becomes important.
* Identity and access management must work across environments.
* Monitoring and troubleshooting can be more difficult.
* Data transfer and integration can introduce additional costs.

**Typical use cases:**

* Enterprise application modernization.
* Gradual cloud migration.
* Disaster recovery.
* Data processing across private and public environments.
* Applications with different security and data placement requirements.

# 🗁 Comparison of Deployment Models

| Characteristic | Public Cloud | Private Cloud | Community Cloud | Hybrid Cloud |
|---|---|---|---|---|
| Intended users | Multiple customers | One organization | Defined group of organizations | Users across connected environments |
| Infrastructure | Provider-operated shared infrastructure | Dedicated to one organization | Shared by a defined community | Combination of environments |
| Ownership | Usually provider-owned | Organization or provider | One or more participating organizations or a provider | Varies by environment |
| Customization | Provider service boundaries | Generally high | Based on community requirements | Varies by environment |
| Scalability | Provider capacity and service limits | Limited by available dedicated capacity | Depends on shared capacity | Depends on connected environments |
| Management | Provider and customer responsibilities | Organization or contracted provider | Shared or contracted management | Multiple management domains |
| Cost structure | Usage-based or subscription-based | Infrastructure and operational costs | Shared costs | Combination of cost models |
| Complexity | Often lower to start | Requires platform operations | Requires community governance | Usually higher integration complexity |

# 🗁 Multi-Cloud Model

Multi-cloud is an approach in which an organization uses cloud services from two or more cloud providers.

For example, an organization might use:

* AWS for application hosting.
* Azure for Microsoft enterprise integration.
* GCP for analytics and data processing.

Multi-cloud is different from hybrid cloud.

A hybrid cloud focuses on integrating distinct environments, such as private infrastructure and public cloud. A multi-cloud strategy focuses on using multiple cloud providers. An organization can use both strategies simultaneously.

**Characteristics:**

* Uses services from multiple cloud providers.
* Allows workloads to be distributed between providers.
* May reduce dependence on a single provider.
* Requires consistent identity, security, and governance practices.
* Can involve different APIs, service configurations, and operational tools.

**Advantages:**

* Access to specialized provider services.
* Greater flexibility in technology selection.
* Potential reduction of provider concentration risk.
* Geographic and service availability options.
* Ability to support different business or technical requirements.

**Disadvantages:**

* Increased operational complexity.
* Different provider APIs and management interfaces.
* More difficult cost monitoring and optimization.
* Skills are required across multiple platforms.
* Data movement and integration can be expensive or difficult.

# 🗁 Cloud Deployment Model Relationships

The following diagram illustrates common deployment environments and a multi-cloud approach.

```mermaid
flowchart TD
    ORG["Organization"]

    ORG --> PUB["Public Cloud"]
    ORG --> PRI["Private Cloud"]
    ORG --> COM["Community Cloud"]
    ORG --> HYB["Hybrid Cloud"]
    ORG --> MC["Multi-Cloud"]

    PUB --> AWS["Public Cloud Provider"]
    PRI --> DED["Dedicated Infrastructure"]
    COM --> SHARE["Shared Community Environment"]

    HYB --> ONPREM["On-Premises or Private Environment"]
    HYB --> PUBLIC["Public Cloud Environment"]

    MC --> P1["Cloud Provider A"]
    MC --> P2["Cloud Provider B"]
    MC --> P3["Cloud Provider C"]
```

These categories describe different architectural choices. They are not mutually exclusive in every real-world environment.

# 🗁 Choosing a Cloud Deployment Model

Selecting a deployment model requires evaluating organizational and technical requirements.

Important decision factors include:

### 🖆 Security Requirements

Determine the level of control required over infrastructure, network access, encryption, identity, and data protection.

### 🖆 Compliance and Data Residency

Identify applicable regulatory requirements, contractual obligations, data residency rules, and audit requirements.

### 🖆 Cost and Budget

Evaluate:

* Initial infrastructure investment.
* Ongoing operational costs.
* Cloud service charges.
* Network connectivity costs.
* Maintenance and staffing costs.
* Migration and integration expenses.

### 🖆 Scalability Requirements

Determine whether workloads need rapid capacity expansion, predictable capacity, or specialized infrastructure.

### 🖆 Operational Capabilities

Consider whether the organization has the expertise and resources to operate its own infrastructure or would benefit from provider-managed services.

### 🖆 Existing Infrastructure

Evaluate current data centers, legacy applications, network architecture, and integration requirements.

### 🖆 Availability and Disaster Recovery

Define availability objectives, recovery time objectives (RTO), recovery point objectives (RPO), and geographic recovery requirements.

# 🗁 Cloud Model Selection Example

Consider an organization with the following requirements:

* A public website must handle changing traffic.
* Sensitive business data must remain in a controlled private environment.
* Existing internal applications must continue operating.
* The organization wants to use managed public cloud services.

A hybrid cloud model may be appropriate.

```mermaid
flowchart TD
    USER["External Users"] --> DNS["Public DNS"]
    DNS --> LB["Public Cloud Load Balancer"]
    LB --> APP["Public Cloud Application"]

    APP --> PRIVATE["Secure Private Connection"]
    PRIVATE --> DB["Private Database Environment"]

    INTERNAL["Internal Users"] --> VPN["Private Network or VPN"]
    VPN --> DB

    APP --> MON["Centralized Monitoring"]
    DB --> MON
```

The organization can expose the website through public cloud infrastructure while keeping selected data services in its private environment.

The design must also account for network latency, secure connectivity, identity integration, data synchronization, and failure handling.

# 🗁 Cloud Deployment Model Best Practices

* Select the deployment model according to actual business and technical requirements.
* Classify data before deciding where it should be stored or processed.
* Define clear ownership and operational responsibilities.
* Apply least-privilege access controls.
* Encrypt sensitive data in transit and at rest.
* Monitor network connectivity between environments.
* Establish consistent logging and monitoring practices.
* Define backup and disaster recovery strategies.
* Track infrastructure and network costs.
* Document architecture, dependencies, and security boundaries.
* Review deployment decisions as organizational requirements change.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Deployment Models

For each scenario, identify the most suitable deployment model and explain why.

**Scenario A:** A startup wants to host a web application without purchasing physical servers.

**Scenario B:** A financial organization requires dedicated infrastructure with strict internal control.

**Scenario C:** Several healthcare organizations want to share a cloud environment with common governance requirements.

**Scenario D:** An enterprise wants to keep selected databases in its private environment while hosting application services in a public cloud.

**Scenario E:** A software company uses AWS for application hosting and GCP for analytics.

### 🖆 Exercise: Compare Cloud Providers

Choose two cloud providers and compare their:

* Compute services.
* Storage services.
* Database services.
* Networking services.
* Identity and access management.
* Monitoring capabilities.
* Pricing approaches.
* Geographic infrastructure availability.

### 🖆 Exercise: Design a Hybrid Environment

Create an architecture for an organization that has:

* An existing on-premises database.
* A public-facing web application.
* A private application API.
* Remote employees.
* Centralized monitoring.

Identify the required network connections, security controls, and deployment locations.

# 🗁 Key Terminology

| Term | Meaning |
|---|---|
| Deployment Model | Describes how cloud infrastructure is deployed and accessed |
| Public Cloud | Provider-operated cloud infrastructure available to multiple customers |
| Private Cloud | Cloud environment dedicated to one organization |
| Community Cloud | Cloud environment shared by organizations with common requirements |
| Hybrid Cloud | Integrated combination of distinct infrastructure environments |
| Multi-Cloud | Use of services from multiple cloud providers |
| Dedicated Infrastructure | Infrastructure reserved for a particular organization or customer |
| Cloud Governance | Policies and processes controlling cloud usage |
| Data Residency | Geographic location where data is stored or processed |
| Workload Placement | Decision about where an application or workload should run |
| Cloud Integration | Connecting services, applications, and infrastructure across environments |
| Vendor Dependency | Reliance on a provider's technology, services, or interfaces |

# 🗁 Summary

Cloud deployment models describe how cloud infrastructure is organized, operated, and made available.

The main deployment models are:

* **Public cloud:** Provider-operated infrastructure available to multiple customers.
* **Private cloud:** Dedicated cloud infrastructure for one organization.
* **Community cloud:** Shared cloud infrastructure for organizations with common requirements.
* **Hybrid cloud:** Integration of distinct environments, such as private infrastructure and public cloud.
* **Multi-cloud:** Use of services from multiple cloud providers.

Each model has different characteristics involving ownership, control, scalability, security, cost, and operational complexity.

The correct choice depends on business requirements, workload characteristics, data governance, compliance, budget, and available operational expertise.
