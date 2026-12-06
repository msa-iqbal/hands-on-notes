# Google Cloud Platform (GCP)

Google Cloud Platform (GCP), commonly called Google Cloud, is a cloud computing platform operated by Google. It provides infrastructure, managed services, development platforms, networking, storage, databases, analytics, artificial intelligence, and security services.

Google Cloud enables organizations to build, deploy, operate, and scale applications without managing all underlying physical infrastructure.

Its services support a wide range of workloads, including:

* Web applications and APIs.
* Enterprise applications.
* Containerized applications.
* Data engineering and analytics.
* Machine learning and artificial intelligence.
* Serverless applications.
* Cloud-native microservices.
* Hybrid and multi-cloud infrastructure.

This section explores Google Cloud concepts, services, architecture, configuration, deployment, monitoring, and troubleshooting.

# 🗁 Google Cloud Architecture Overview

Google Cloud provides infrastructure and managed services across multiple geographic regions and zones.

```mermaid
flowchart TD
    A["Google Cloud Platform"] --> B["Global Infrastructure"]
    A --> C["Cloud Services"]

    B --> D["Regions"]
    D --> E["Zones"]

    C --> F["Compute"]
    C --> G["Storage"]
    C --> H["Databases"]
    C --> I["Networking"]
    C --> J["Serverless"]
    C --> K["Identity and Access"]
    C --> L["Monitoring"]

    F --> M["Compute Engine"]
    F --> N["Google Kubernetes Engine"]
    F --> O["Cloud Run"]

    G --> P["Cloud Storage"]
    G --> Q["Persistent Disk"]

    H --> R["Cloud SQL"]
    H --> S["Firestore"]
    H --> T["Bigtable"]
    H --> U["Spanner"]
```

Google Cloud services are organized around projects, organizations, folders, billing accounts, and resource hierarchies.

# 🗁 Google Cloud Core Concepts

| Concept | Description |
|---|---|
| Organization | Top-level resource representing an organization |
| Folder | Groups projects within an organization |
| Project | Fundamental resource container for Google Cloud services |
| Billing account | Manages payment and billing relationships |
| Region | Geographic area containing Google Cloud resources |
| Zone | Deployment area within a region |
| Resource | Individual Google Cloud service or infrastructure component |
| IAM | Controls identity-based access to resources |

# 🗁 Google Cloud Resource Hierarchy

Google Cloud uses a resource hierarchy to organize resources and manage access policies.

```mermaid
flowchart TD
    A["Organization"] --> B["Folder: Production"]
    A --> C["Folder: Development"]

    B --> D["Project: Production API"]
    B --> E["Project: Production Database"]

    C --> F["Project: Development API"]
    C --> G["Project: Testing"]

    D --> H["Compute Engine"]
    D --> I["Cloud Storage"]

    E --> J["Cloud SQL"]
    E --> K["BigQuery"]

    F --> L["Cloud Run"]
```

Policies and permissions can be inherited through the resource hierarchy, subject to the applicable IAM policy and service behavior.

# 🗁 Major Google Cloud Service Categories

| Category | Important services | Purpose |
|---|---|---|
| Compute | Compute Engine, GKE, Cloud Run | Run applications and workloads |
| Storage | Cloud Storage, Persistent Disk | Store files, objects, and block data |
| Database | Cloud SQL, Firestore, Bigtable, Spanner | Store and manage application data |
| Networking | VPC, Cloud NAT, Cloud Load Balancing | Connect and protect workloads |
| Serverless | Cloud Functions, Cloud Run, Workflows | Run event-driven and managed applications |
| Identity | Cloud IAM, Service Accounts | Manage authentication and authorization |
| Monitoring | Cloud Monitoring, Cloud Logging | Observe infrastructure and applications |
| Analytics | BigQuery, Dataflow, Pub/Sub | Process and analyze data |
| Security | Cloud KMS, Secret Manager, Security Command Center | Protect cloud resources and workloads |

# 🗁 Google Cloud Compared with AWS and Azure

Google Cloud, Amazon Web Services, and Microsoft Azure provide similar fundamental cloud capabilities, although their service architectures and terminology differ.

| Capability | Google Cloud | AWS | Azure |
|---|---|---|---|
| Virtual machines | Compute Engine | EC2 | Virtual Machines |
| Object storage | Cloud Storage | S3 | Blob Storage |
| Managed Kubernetes | GKE | EKS | AKS |
| Serverless containers | Cloud Run | App Runner / ECS Fargate | Container Apps |
| Managed relational database | Cloud SQL | RDS | Azure SQL / Azure Database services |
| NoSQL document database | Firestore | DynamoDB | Cosmos DB |
| Identity and access | Cloud IAM | IAM | Microsoft Entra ID / Azure RBAC |
| Virtual networking | VPC | VPC | Virtual Network |
| Monitoring | Cloud Monitoring | CloudWatch | Azure Monitor |
| DNS | Cloud DNS | Route 53 | Azure DNS |

Service comparisons are conceptual rather than exact feature-for-feature equivalences.

# 🗁 Google Cloud Development Workflow

A typical development workflow begins with a Google Cloud project and progresses through resource configuration, deployment, and monitoring.

```mermaid
flowchart TD
    A["Create Google Cloud Account"] --> B["Create Organization or Project"]
    B --> C["Configure Billing"]
    C --> D["Enable Required APIs"]
    D --> E["Configure IAM"]
    E --> F["Create Cloud Resources"]
    F --> G["Deploy Application"]
    G --> H["Configure Monitoring"]
    H --> I["Operate and Optimize"]
```

# 🗁 Google Cloud Tools

Google Cloud provides several tools for managing and developing cloud applications.

| Tool | Purpose |
|---|---|
| Google Cloud Console | Browser-based cloud management |
| Google Cloud CLI (`gcloud`) | Command-line resource management |
| Cloud Shell | Browser-based command-line environment |
| Cloud SDK | Development and management tooling |
| Client Libraries | Programmatic access to Google Cloud APIs |
| Terraform | Infrastructure as code |
| Cloud Build | Build and deployment automation |
| Cloud Deploy | Managed application delivery |

# 🗁 Google Cloud Learning Roadmap

This curriculum follows a structured learning sequence.

| Section | Topics |
|---|---|
| 01. Basics | Overview, projects, organizations, regions, console, and CLI |
| 02. Compute | Compute Engine, managed instance groups, Cloud Run, and load balancing |
| 03. Storage | Cloud Storage, storage classes, and persistent disks |
| 04. Database | Cloud SQL, Firestore, Bigtable, and Spanner |
| 05. Networking | VPC, subnets, firewall rules, NAT, DNS, and VPN |
| 06. Serverless | Cloud Functions, Cloud Run, and Workflows |
| 07. IAM | Users, service accounts, roles, and permissions |
| 08. Monitoring | Cloud Monitoring, Cloud Logging, and Error Reporting |
| 09. Troubleshooting | Compute, storage, networking, and IAM diagnostics |

# 🗁 Prerequisites

Before starting this section, familiarity with the following topics is helpful:

* Basic cloud computing concepts.
* Linux command-line operations.
* Networking fundamentals.
* Virtual machines.
* Databases and storage.
* Authentication and authorization.
* Git and application deployment.
* Basic scripting with Bash or Python.

# 🗁 Hands-on Practice

The Google Cloud curriculum emphasizes practical implementation.

Suggested activities include:

1. Explore Google Cloud Console.
2. Create a Google Cloud project.
3. Install and configure Google Cloud CLI.
4. Deploy a Compute Engine virtual machine.
5. Create a Cloud Storage bucket.
6. Configure a VPC network and subnet.
7. Deploy an application using Cloud Run.
8. Create and configure a Cloud SQL instance.
9. Assign IAM roles to users and service accounts.
10. Monitor application performance and diagnose failures.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain Google Cloud architecture and resource organization.
* Configure projects, organizations, and billing.
* Manage resources using Google Cloud Console and CLI.
* Deploy and operate virtual machines.
* Work with object and block storage.
* Configure managed database services.
* Design VPC networks and connectivity.
* Deploy serverless applications.
* Manage IAM permissions and service accounts.
* Monitor cloud infrastructure and applications.
* Troubleshoot common Google Cloud failures.
* Apply security, reliability, and operational best practices.

# 🗁 Official Documentation

* [Google Cloud Documentation](https://cloud.google.com/docs)
* [Google Cloud Architecture Center](https://cloud.google.com/architecture)
* [Google Cloud Console](https://console.cloud.google.com/)
* [Google Cloud CLI Documentation](https://cloud.google.com/sdk/gcloud)
* [Google Cloud Pricing](https://cloud.google.com/pricing)
* [Google Cloud Training](https://cloud.google.com/learn/training)
