# Cloud Fundamentals

Cloud fundamentals introduce the core concepts, architecture, terminology, and operating principles behind cloud computing.

Cloud computing allows organizations and individuals to access computing resources—such as servers, storage, databases, networking, and software—over a network without having to own and maintain all the underlying physical infrastructure.

This section establishes the knowledge required to work with cloud platforms such as Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP).

The goal is to understand not only how cloud services work, but also how to select appropriate deployment models, manage cloud infrastructure, design resilient systems, and operate cloud environments efficiently.

# 🗁 Learning Objectives

By completing this section, you should be able to:

* Explain cloud computing and its fundamental characteristics.
* Understand different cloud deployment models.
* Distinguish between IaaS, PaaS, and SaaS.
* Compare public, private, and hybrid cloud environments.
* Understand multi-cloud architecture and its trade-offs.
* Explain regions, availability zones, and fault domains.
* Understand the shared responsibility model.
* Describe cloud-native architecture and development practices.
* Apply fundamental cloud architecture and operational best practices.

# 🗁 Topics Covered

| File | Topic | Description |
|---|---|---|
| `01-cloud-computing.md` | Cloud Computing | Definition, characteristics, benefits, and architecture |
| `02-cloud-models.md` | Cloud Models | Deployment and service delivery models |
| `03-service-models.md` | Service Models | IaaS, PaaS, and SaaS |
| `04-public-private-hybrid-cloud.md` | Public, Private, and Hybrid Cloud | Cloud deployment environments |
| `05-multi-cloud.md` | Multi-Cloud | Using multiple cloud providers |
| `06-regions-and-availability-zones.md` | Regions and Availability Zones | Geographic infrastructure and availability |
| `07-shared-responsibility.md` | Shared Responsibility | Security and operational responsibilities |
| `08-cloud-native.md` | Cloud Native | Applications and systems designed for cloud environments |
| `09-cloud-best-practices.md` | Cloud Best Practices | Security, reliability, performance, and cost optimization |

# 🗁 Cloud Computing Architecture

A simplified cloud computing architecture consists of users, network connectivity, cloud services, and the underlying infrastructure.

```mermaid
flowchart TD
    U["Users and Applications"] --> N["Internet or Private Network"]
    N --> C["Cloud Provider"]
    C --> S["Cloud Services"]

    S --> CMP["Compute"]
    S --> ST["Storage"]
    S --> DB["Databases"]
    S --> NW["Networking"]
    S --> SEC["Security and Identity"]

    CMP --> INF["Underlying Cloud Infrastructure"]
    ST --> INF
    DB --> INF
    NW --> INF
    SEC --> INF
```

Cloud providers abstract much of the physical infrastructure and expose services through web consoles, APIs, command-line interfaces, and SDKs.

# 🗁 Cloud Providers

The major cloud platforms covered in this curriculum are:

### 🖆 AWS

Amazon Web Services provides a broad collection of cloud services, including:

* EC2 for virtual machine computing.
* S3 for object storage.
* RDS for managed relational databases.
* Lambda for serverless computing.
* VPC for virtual networking.
* IAM for identity and access management.

### 🖆 Microsoft Azure

Microsoft Azure provides cloud services such as:

* Azure Virtual Machines.
* Azure Blob Storage.
* Azure SQL Database.
* Azure Functions.
* Azure Virtual Network.
* Microsoft Entra ID and Azure RBAC.

### 🖆 Google Cloud Platform

Google Cloud Platform provides services such as:

* Compute Engine.
* Cloud Storage.
* Cloud SQL.
* Cloud Run.
* Virtual Private Cloud.
* Cloud IAM.

# 🗁 Recommended Learning Sequence

Follow the files in their original order:

1. Understand cloud computing and its fundamental characteristics.
2. Study the different cloud models.
3. Learn the IaaS, PaaS, and SaaS service models.
4. Compare public, private, and hybrid cloud deployments.
5. Explore multi-cloud architectures.
6. Understand regions and availability zones.
7. Study the shared responsibility model.
8. Learn cloud-native architecture.
9. Apply cloud best practices.

# 🗁 Practical Learning Approach

While studying cloud fundamentals, connect theoretical concepts with practical examples.

Recommended activities:

* Compare the compute, storage, and networking services of AWS, Azure, and GCP.
* Draw a basic cloud architecture diagram.
* Identify which responsibilities belong to the cloud provider and which belong to the customer.
* Design a hypothetical application deployment using public and private network segments.
* Evaluate the trade-offs between a single-cloud and multi-cloud architecture.
* Identify possible availability and disaster recovery requirements for an application.

# 🗁 Prerequisites

A basic understanding of the following subjects is helpful:

* Computer networking.
* Operating systems.
* Virtualization.
* Web application architecture.
* Databases.
* Basic Linux command-line operations.
* Basic security concepts.

# 🗁 Expected Outcome

After completing this section, you should have a solid conceptual understanding of cloud computing and its underlying architecture.

You will be prepared to study individual cloud platforms and their services, followed by practical implementation of compute, storage, networking, database, security, and monitoring solutions.
