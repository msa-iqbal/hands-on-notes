# Azure Regions

Azure Regions are geographical areas around the world where Microsoft operates Azure datacenters and infrastructure. Each region provides Azure services within a specific geographical location.

Regions allow organizations to deploy applications and infrastructure closer to their users, meet data residency requirements, improve application performance, and build resilient cloud architectures.

Choosing the right Azure region is an important architectural decision because it affects latency, availability, compliance, service availability, and operational costs.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Azure regions and their purpose.
* Distinguish between Azure regions, availability zones, and region pairs.
* Understand regional service availability.
* Select an appropriate Azure region for a workload.
* Understand data residency and compliance considerations.
* Explore Azure regions using Azure Portal and Azure CLI.
* Design applications for regional availability and disaster recovery.

# 🗁 What Is an Azure Region?

An Azure Region is a geographical area containing one or more datacenters connected through a dedicated, low-latency network.

Each region provides access to Azure infrastructure and services. Organizations can deploy resources in supported regions based on their application requirements.

Examples of Azure regions include:

| Region | Azure CLI Location Name |
|---|---|
| East US | `eastus` |
| West US | `westus` |
| West Europe | `westeurope` |
| North Europe | `northeurope` |
| Southeast Asia | `southeastasia` |
| East Asia | `eastasia` |
| Japan East | `japaneast` |
| Australia East | `australiaeast` |
| Central India | `centralindia` |

Region names and service availability can change as Azure expands its infrastructure.

# 🗁 Azure Global Infrastructure

Azure operates a global infrastructure designed to support geographically distributed workloads.

```mermaid
flowchart TD
    A["Microsoft Global Infrastructure"] --> B["Geographic Areas"]
    B --> C["Azure Region: East US"]
    B --> D["Azure Region: West Europe"]
    B --> E["Azure Region: Southeast Asia"]

    C --> F["Datacenters"]
    D --> G["Datacenters"]
    E --> H["Datacenters"]

    F --> I["Compute, Storage and Networking"]
    G --> J["Compute, Storage and Networking"]
    H --> K["Compute, Storage and Networking"]
```

A region provides the geographical foundation for deploying Azure resources. Individual services determine how resources are distributed and protected within that region.

# 🗁 Azure Region vs Datacenter

A datacenter is a physical facility containing computing, storage, networking, power, and cooling infrastructure.

An Azure region is a geographical deployment area containing one or more datacenters.

| Concept | Description |
|---|---|
| Datacenter | Physical facility containing IT infrastructure |
| Azure Region | Geographical area containing Azure datacenter infrastructure |
| Azure Geography | Geographical boundary containing one or more Azure regions |
| Availability Zone | Physically separate location within a supported Azure region |

An Azure region should not be treated as a single physical datacenter.

# 🗁 Azure Geography

An Azure Geography is a defined market or geographical boundary that can contain one or more Azure regions.

Geographies help Microsoft organize infrastructure and address requirements involving data residency and compliance.

Examples include:

* United States
* Europe
* Asia Pacific
* Japan
* India
* Australia

A geography may contain multiple Azure regions.

For example:

```mermaid
flowchart TD
    A["Azure Geography: Europe"] --> B["West Europe"]
    A --> C["North Europe"]
    A --> D["France Central"]
    A --> E["Germany West Central"]

    B --> F["Application Deployment"]
    C --> G["Disaster Recovery"]
```

The exact geography and regional relationships should be verified using Microsoft's current Azure infrastructure documentation.

# 🗁 Azure Regions and Availability Zones

Availability Zones are physically separate locations within a supported Azure region.

Each zone has independent infrastructure, including power, cooling, and networking. Zones are connected through a high-performance network with low latency.

Availability Zones help protect applications against failures affecting an individual datacenter or zone.

```mermaid
flowchart TD
    A["Azure Region"] --> B["Availability Zone 1"]
    A --> C["Availability Zone 2"]
    A --> D["Availability Zone 3"]

    B --> E["Datacenter Infrastructure"]
    C --> F["Datacenter Infrastructure"]
    D --> G["Datacenter Infrastructure"]

    E --> H["Application Instance 1"]
    F --> I["Application Instance 2"]
    G --> J["Application Instance 3"]
```

A zonal deployment places a resource in a specific availability zone. A zone-redundant deployment distributes supported resources across multiple zones.

Not every Azure service or region supports availability zones. Check the service's availability-zone capabilities before designing a zonal architecture.

# 🗁 Zonal and Zone-Redundant Services

Azure services can support different availability models.

**Zonal services**

A zonal resource is deployed into a specific availability zone.

Example:

```text
Virtual Machine
    Region: East US
    Availability Zone: 1
```

**Zone-redundant services**

A zone-redundant service distributes or replicates its infrastructure across multiple availability zones.

Example:

```text
Application Service
    Region: East US
    Zone Redundancy: Enabled
```

**Non-zonal services**

Some services operate at regional scope without exposing a customer-selectable availability zone.

The availability model depends on the Azure service and its configuration.

# 🗁 Azure Region Pairs

Some Azure regions are paired with another region within the same geography.

Region pairs support Microsoft's regional disaster recovery strategy and can provide advantages for certain platform-managed updates and recovery scenarios.

For example, the traditional pairing relationships include:

| Primary Region | Paired Region |
|---|---|
| East US | West US |
| North Europe | West Europe |
| Southeast Asia | East Asia |
| Australia East | Australia Southeast |

Region pairing relationships and capabilities should be verified against current Microsoft documentation.

A region pair does not automatically replicate every application or resource. Disaster recovery must be configured according to the requirements of each service.

```mermaid
flowchart TD
    A["Azure Geography"] --> B["Primary Region"]
    A --> C["Paired Region"]

    B --> D["Production Workload"]
    C --> E["Recovery Workload"]

    D --> F["Replication or Backup"]
    F --> E

    E --> G["Recovery During Regional Failure"]
```

# 🗁 Availability Zones vs Region Pairs

These concepts address different failure scenarios.

| Feature | Availability Zones | Region Pairs |
|---|---|---|
| Scope | Within one region | Across two regions |
| Primary purpose | Protect against zone-level failures | Support regional resilience |
| Physical separation | Separate locations within a region | Separate geographical regions |
| Typical use | High availability | Disaster recovery |
| Replication | Depends on the service | Must be configured where required |

Availability Zones and region pairs can be combined in a resilient architecture.

# 🗁 Selecting an Azure Region

Selecting a region requires evaluating several technical and business factors.

**Latency**

Choose a region close to the majority of application users or dependent systems.

Lower geographical distance often helps reduce network latency, although actual performance also depends on routing, network conditions, and application architecture.

**Service availability**

Not every Azure service is available in every region.

Check whether the required services, features, virtual machine sizes, and deployment models are supported.

**Data residency**

Some workloads must keep data within a particular geographical or legal boundary.

Review applicable regulatory requirements and Azure service data-location documentation.

**Availability requirements**

Determine whether the workload requires availability zones, regional redundancy, or a multi-region deployment.

**Cost**

Azure prices can differ by region. Compare the relevant compute, storage, networking, and managed-service costs before selecting a deployment location.

**Capacity**

Some regions may have limited capacity for particular virtual machine families, service tiers, or specialized resources.

# 🗁 Region Selection Decision Process

```mermaid
flowchart TD
    A["Define Workload Requirements"] --> B["Identify User Locations"]
    B --> C["Evaluate Data Residency"]
    C --> D["Check Required Service Availability"]
    D --> E["Evaluate Availability Requirements"]
    E --> F["Compare Pricing and Capacity"]
    F --> G["Select Azure Region"]
    G --> H["Validate Deployment"]
```

A good region selection balances application performance, compliance, availability, service support, and cost.

# 🗁 Exploring Azure Regions Using Azure Portal

To explore available Azure regions:

1. Sign in to the [Azure Portal](https://portal.azure.com/).
2. Open the service you want to deploy, such as Virtual Machines.
3. Start the resource creation workflow.
4. Select the subscription.
5. Open the **Region** dropdown.
6. Review the available regions.
7. Check the selected service's supported features and deployment options.

The available regions may differ depending on the resource type, subscription, and service configuration.

# 🗁 Exploring Azure Regions Using Azure CLI

Azure CLI provides commands for discovering Azure locations.

List available regions:

```bash
az account list-locations \
  --output table
```

Display location names only:

```bash
az account list-locations \
  --query "[].name" \
  --output table
```

Search for a particular region:

```bash
az account list-locations \
  --query "[?name=='eastus']" \
  --output json
```

Display region metadata:

```bash
az account list-locations \
  --query "[?name=='southeastasia'].{Name:name,DisplayName:displayName,RegionType:metadata.regionType}" \
  --output table
```

The location list describes locations available to the subscription context. It does not guarantee that every Azure service is available in every listed region.

# 🗁 Checking Resource Provider Availability

Azure resource providers expose resource types and operations for Azure services.

Before deploying a service, check whether the relevant resource provider is registered.

List registered providers:

```bash
az provider list \
  --query "[?registrationState=='Registered'].namespace" \
  --output table
```

Show the Microsoft.Compute provider:

```bash
az provider show \
  --namespace Microsoft.Compute \
  --output json
```

Inspect supported virtual machine resource locations:

```bash
az provider show \
  --namespace Microsoft.Compute \
  --query "resourceTypes[?resourceType=='virtualMachines'].locations[]" \
  --output table
```

Register a resource provider when required:

```bash
az provider register \
  --namespace Microsoft.Compute
```

Check registration status:

```bash
az provider show \
  --namespace Microsoft.Compute \
  --query registrationState \
  --output tsv
```

Provider registration does not guarantee that every service feature or SKU is available in every region.

# 🗁 Understanding Regional Service Availability

Azure services have different regional availability characteristics.

For example:

* Virtual Machines may support different machine families across regions.
* Storage services may offer different redundancy options.
* Managed databases may have different availability-zone capabilities.
* Some specialized AI services may only be available in selected regions.
* Certain service features may be restricted by subscription or capacity.

Before deployment, verify:

1. The Azure service is available in the target region.
2. The required service tier is supported.
3. The selected SKU is available.
4. Availability-zone support meets the architecture requirements.
5. Subscription quotas are sufficient.
6. Required networking and security features are supported.

# 🗁 Multi-Region Architecture

A multi-region architecture deploys application infrastructure across multiple Azure regions.

It can improve global performance and support recovery from regional failures.

A basic architecture may include:

* A primary region hosting the production application.
* A secondary region hosting recovery infrastructure.
* Data replication between regions.
* Traffic management to direct users to healthy endpoints.
* Monitoring and failover procedures.

```mermaid
flowchart TD
    A["Global Users"] --> B["Azure Traffic Manager or Front Door"]
    B --> C["Primary Region"]
    B --> D["Secondary Region"]

    C --> E["Application Instances"]
    C --> F["Primary Database"]

    D --> G["Recovery Application Instances"]
    D --> H["Replicated Database"]

    F --> I["Data Replication"]
    I --> H
```

The appropriate traffic-management and replication services depend on the application's requirements.

# 🗁 Active-Active vs Active-Passive Architecture

**Active-active**

Both regions serve production traffic simultaneously.

Characteristics:

* Workloads run in multiple regions.
* Traffic is distributed across healthy deployments.
* Regional capacity is available during normal operation.
* Data consistency and conflict handling require careful design.

```mermaid
flowchart TD
    A["Users"] --> B["Global Traffic Management"]
    B --> C["Region A"]
    B --> D["Region B"]

    C --> E["Application Instance A"]
    D --> F["Application Instance B"]

    E --> G["Shared or Replicated Data Architecture"]
    F --> G
```

**Active-passive**

One region serves production traffic while another remains available for recovery.

Characteristics:

* Primary region handles normal production traffic.
* Secondary region is prepared for failover.
* Recovery infrastructure may be partially or fully provisioned.
* Failover procedures must be tested.

```mermaid
flowchart TD
    A["Users"] --> B["Traffic Management"]
    B --> C["Primary Region"]
    B -. "Failover" .-> D["Secondary Region"]

    C --> E["Active Application"]
    D --> F["Standby Application"]

    E --> G["Primary Data"]
    G --> H["Data Replication"]
    H --> I["Recovery Data"]
```

The choice depends on availability targets, budget, workload characteristics, and data consistency requirements.

# 🗁 Regional Resilience and Disaster Recovery

A regional disaster can affect application availability, networking, storage, and other infrastructure.

A disaster recovery strategy should define:

**Recovery Time Objective (RTO)**

The maximum acceptable time required to restore a service after a disruption.

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

For example:

| Metric | Example Target |
|---|---|
| RTO | 2 hours |
| RPO | 15 minutes |

These values represent example business requirements, not guaranteed Azure service recovery times.

A disaster recovery plan should include:

* Backup and replication configuration.
* Recovery infrastructure preparation.
* Traffic failover procedures.
* DNS and endpoint considerations.
* Identity and access dependencies.
* Recovery testing.
* Documented operational responsibilities.

# 🗁 Azure Region and Data Residency

Data residency describes where data is stored and processed.

Organizations may need to select regions according to:

* National regulations.
* Industry-specific compliance requirements.
* Customer contractual obligations.
* Organizational data governance policies.
* Data protection and privacy requirements.

Selecting a region alone does not guarantee that every form of data processing remains within that region.

Review the specific Azure service's data residency documentation, replication behavior, support operations, and contractual terms.

# 🗁 Common Regional Deployment Problems

**Region is unavailable during deployment**

Possible causes:

* The selected service is not available in the region.
* The requested SKU is not supported.
* Subscription restrictions apply.
* Regional capacity is temporarily constrained.

Check available locations:

```bash
az account list-locations \
  --output table
```

**Virtual machine SKU is unavailable**

List VM sizes in a region:

```bash
az vm list-sizes \
  --location eastus \
  --output table
```

Search for a particular VM size:

```bash
az vm list-sizes \
  --location eastus \
  --query "[?name=='Standard_D2s_v5']" \
  --output table
```

**Deployment fails because of quota limits**

Inspect usage and quotas where supported:

```bash
az vm list-usage \
  --location eastus \
  --output table
```

A quota increase may be required before deploying additional resources.

**Availability Zone selection fails**

Possible causes:

* The region does not support zones for the selected service.
* The selected SKU does not support zonal deployment.
* The resource type has different zone capabilities.
* Subscription or capacity restrictions apply.

Always validate zone support for the specific resource type and SKU.

# 🗁 Best Practices

* Choose regions based on user latency and business requirements.
* Verify service and SKU availability before deployment.
* Consider data residency and compliance requirements.
* Use Availability Zones for supported workloads requiring zone-level resilience.
* Use multi-region architecture when regional disaster recovery is required.
* Define RTO and RPO before selecting a recovery architecture.
* Test disaster recovery and failover procedures regularly.
* Monitor regional service health and Azure Service Health notifications.
* Evaluate regional pricing and capacity.
* Avoid assuming that region pairing automatically replicates application data.
* Document regional dependencies and recovery procedures.
* Validate regional capabilities before making long-term architectural decisions.

# 🗁 Practical Lab: Explore Azure Regions

In this lab, you will use Azure CLI to inspect available regions and investigate regional deployment capabilities.

**Step 1: Authenticate**

```bash
az login
```

**Step 2: Check the active subscription**

```bash
az account show \
  --output table
```

**Step 3: List Azure regions**

```bash
az account list-locations \
  --output table
```

**Step 4: Inspect Southeast Asia**

```bash
az account list-locations \
  --query "[?name=='southeastasia']" \
  --output json
```

**Step 5: Check VM sizes in Southeast Asia**

```bash
az vm list-sizes \
  --location southeastasia \
  --output table
```

**Step 6: Inspect available VM resource locations**

```bash
az provider show \
  --namespace Microsoft.Compute \
  --query "resourceTypes[?resourceType=='virtualMachines'].locations[]" \
  --output table
```

**Step 7: Compare two regions**

```bash
az vm list-sizes \
  --location southeastasia \
  --query "[].name" \
  --output tsv
```

```bash
az vm list-sizes \
  --location eastasia \
  --query "[].name" \
  --output tsv
```

Compare the results and identify VM sizes available in both regions.

**Step 8: Research availability and architecture**

Using Microsoft Learn, investigate:

* Which of your selected regions support Availability Zones?
* Which regions are paired?
* Which Azure services support zone redundancy?
* What disaster recovery architecture would suit a production web application?

Document your findings before designing a deployment.

# 🗁 Knowledge Check

1. What is an Azure Region?
2. What is the difference between an Azure region and a datacenter?
3. What is an Azure Geography?
4. What are Availability Zones?
5. How do Availability Zones differ from region pairs?
6. Does Azure automatically replicate every resource to a paired region?
7. What factors should influence region selection?
8. What is data residency?
9. What is the difference between active-active and active-passive architecture?
10. What does RTO represent?
11. What does RPO represent?
12. Which Azure CLI command lists available regions?
13. How can you inspect virtual machine sizes available in a region?
14. Why should service availability be verified before deployment?
15. How can multi-region architecture improve application resilience?

# 🗁 Summary

Azure Regions provide the geographical foundation for deploying cloud infrastructure.

Understanding regions, geographies, Availability Zones, and region pairs helps architects design applications for performance, availability, compliance, and disaster recovery.

Region selection should consider user location, service availability, data residency, capacity, cost, and business continuity requirements.

A well-designed Azure architecture uses regional capabilities deliberately rather than assuming that geographical distribution automatically provides resilience.

# 🗁 Official Documentation

* [Azure Global Infrastructure](https://azure.microsoft.com/en-us/explore/global-infrastructure/)
* [Azure Regions](https://learn.microsoft.com/en-us/azure/reliability/regions-overview)
* [Azure Availability Zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview)
* [Azure Region Pairs](https://learn.microsoft.com/en-us/azure/reliability/regions-paired)
* [Azure CLI Account Commands](https://learn.microsoft.com/en-us/cli/azure/account)
* [Azure CLI Virtual Machine Commands](https://learn.microsoft.com/en-us/cli/azure/vm)
* [Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/overview)
* [Azure Business Continuity and Disaster Recovery](https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview)
