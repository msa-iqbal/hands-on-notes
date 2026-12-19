# Azure Storage Accounts

Azure Storage is Microsoft's cloud storage platform for storing large amounts of structured and unstructured data.

An Azure Storage Account provides a unique namespace for accessing Azure Storage services over HTTP or HTTPS. It acts as the primary management and configuration boundary for storage resources.

Azure Storage is commonly used for:

* Storing application files and documents.
* Hosting images, videos, and static content.
* Storing backups and archives.
* Sharing files between applications.
* Storing application logs and telemetry.
* Building data-processing and analytics solutions.
* Supporting disaster recovery and business continuity.

# 🗁 What Is an Azure Storage Account?

An Azure Storage Account is a top-level resource that provides access to storage services.

It defines important storage configuration properties, including:

* Storage account name.
* Subscription and resource group.
* Azure region.
* Performance tier.
* Redundancy configuration.
* Account kind.
* Security and networking settings.

```mermaid
flowchart TB
    Subscription["Azure Subscription"]
    ResourceGroup["Resource Group"]
    Account["Azure Storage Account"]

    Blob["Blob Storage"]
    Files["Azure Files"]
    Queue["Queue Storage"]
    Table["Table Storage"]

    Subscription --> ResourceGroup
    ResourceGroup --> Account
    Account --> Blob
    Account --> Files
    Account --> Queue
    Account --> Table
```

A storage account can contain multiple storage services and resources, depending on its account type and supported features.

# 🗁 Azure Storage Services

Azure Storage provides several core services.

| Service | Purpose | Example |
|---|---|---|
| Blob Storage | Object storage | Images, videos, backups |
| Azure Files | Managed file shares | Shared application files |
| Queue Storage | Message storage | Asynchronous processing |
| Table Storage | NoSQL key-value storage | Metadata and simple datasets |

Each service addresses different application and infrastructure requirements.

# 🗁 Storage Account Naming Rules

Storage account names must follow specific naming requirements.

Important rules include:

* Length must be between 3 and 24 characters.
* Only lowercase letters and numbers are permitted.
* The name must be globally unique across Azure.
* The name cannot contain spaces or special characters.

Example:

```text
mystorageaccount123
companyfiles2026
applicationassets01
```

The storage account name becomes part of its service endpoint.

For example:

```text
https://mystorageaccount123.blob.core.windows.net
```

# 🗁 Storage Account Types

Azure supports different storage account kinds.

| Account kind | Description |
|---|---|
| StorageV2 | General-purpose v2 storage account |
| BlockBlobStorage | Premium block blob storage |
| FileStorage | Premium Azure Files storage |
| BlobStorage | Legacy blob-only account type |

**StorageV2** is the recommended general-purpose account type for most new workloads because it supports a broad range of Azure Storage features.

The available services and capabilities depend on the account kind and configuration.

# 🗁 Performance Tiers

Azure Storage provides two primary performance tiers.

**Standard**

Standard storage generally uses magnetic disk-based infrastructure and is suitable for a wide range of general-purpose workloads.

Common use cases:

* Application documents.
* Images and media files.
* Backups.
* General-purpose object storage.

**Premium**

Premium storage uses solid-state storage infrastructure to support workloads requiring higher performance and lower latency.

Common use cases include:

* High-performance file shares.
* Transaction-intensive workloads.
* Low-latency storage requirements.

Premium capabilities depend on the selected storage service and account type.

# 🗁 Access Tiers

Azure Blob Storage supports different access tiers for managing storage costs and access frequency.

| Tier | Access pattern | Typical use |
|---|---|---|
| Hot | Frequent access | Active application data |
| Cool | Infrequent access | Backups and older files |
| Cold | Rare access | Long-term data retention |
| Archive | Offline data | Long-term archival |

The Hot, Cool, and Cold tiers provide online access. Archive data requires rehydration before it can be read.

Access-tier selection should consider:

* Data access frequency.
* Storage duration.
* Retrieval costs.
* Transaction costs.
* Minimum storage duration requirements.
* Rehydration requirements.

# 🗁 Storage Redundancy

Azure Storage provides redundancy options to protect data against infrastructure failures.

Redundancy determines how many copies of data Azure maintains and where those copies are stored.

```mermaid
flowchart TD
    Application["Application"]
    Storage["Azure Storage"]

    LRS["Locally Redundant Storage"]
    ZRS["Zone-Redundant Storage"]
    GRS["Geo-Redundant Storage"]
    GZRS["Geo-Zone-Redundant Storage"]

    Application --> Storage
    Storage --> LRS
    Storage --> ZRS
    Storage --> GRS
    Storage --> GZRS
```

# 🗁 Locally Redundant Storage

Locally Redundant Storage (LRS) maintains multiple copies of data within a single physical datacenter in the primary region.

Characteristics:

* Protects against certain hardware failures.
* Maintains copies within one datacenter.
* Provides lower-cost redundancy.
* Does not protect against the loss of the entire datacenter.

# 🗁 Zone-Redundant Storage

Zone-Redundant Storage (ZRS) synchronously replicates data across multiple availability zones in the primary region.

Characteristics:

* Protects against individual availability-zone failures.
* Maintains copies across separate zones.
* Supports continued data availability during certain zonal outages.
* Requires regional and service support.

# 🗁 Geo-Redundant Storage

Geo-Redundant Storage (GRS) replicates data to a secondary region.

It provides additional protection against regional disasters.

Characteristics:

* Maintains copies in the primary region.
* Asynchronously replicates data to a secondary region.
* Supports disaster-recovery scenarios.
* Secondary-region access is not normally available for reading unless the account is failed over or the applicable read-access option is enabled.

# 🗁 Geo-Zone-Redundant Storage

Geo-Zone-Redundant Storage (GZRS) combines zone redundancy in the primary region with geographic replication to a secondary region.

It provides protection against both availability-zone failures and regional disasters.

# 🗁 Read-Access Geo-Redundant Storage

Read-Access Geo-Redundant Storage (RA-GRS) provides read access to the secondary region while maintaining geo-replicated data.

Read-Access Geo-Zone-Redundant Storage (RA-GZRS) provides similar secondary-region read access with zone redundancy in the primary region.

# 🗁 Creating a Storage Account

Azure CLI can be used to create and manage storage accounts.

Authenticate:

```bash
az login
```

Create a resource group:

```bash
az group create \
  --name rg-storage-lab \
  --location eastus
```

Create a StorageV2 account:

```bash
az storage account create \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2
```

The account name must be globally unique.

# 🗁 Inspecting a Storage Account

Display storage account information:

```bash
az storage account show \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --output json
```

Display selected properties:

```bash
az storage account show \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --query "{name:name,location:location,sku:sku.name,kind:kind}" \
  --output table
```

List storage accounts in a resource group:

```bash
az storage account list \
  --resource-group rg-storage-lab \
  --output table
```

# 🗁 Storage Account Endpoints

Azure Storage provides service-specific endpoints.

A standard storage account commonly uses these endpoint formats:

| Service | Endpoint |
|---|---|
| Blob | `https://ACCOUNT.blob.core.windows.net` |
| File | `https://ACCOUNT.file.core.windows.net` |
| Queue | `https://ACCOUNT.queue.core.windows.net` |
| Table | `https://ACCOUNT.table.core.windows.net` |

The actual endpoints can be retrieved using Azure CLI:

```bash
az storage account show \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --query primaryEndpoints \
  --output json
```

# 🗁 Storage Authentication

Azure Storage supports multiple authentication and authorization mechanisms.

Common options include:

**Microsoft Entra ID**

Applications and users authenticate using Microsoft Entra identities. Azure role-based access control determines their permissions.

**Managed Identity**

Azure resources can use managed identities to authenticate to storage without storing account credentials in application code.

**Shared Key Authorization**

Storage account access keys can authorize requests using account-level credentials.

**Shared Access Signatures**

A SAS provides delegated access to specific storage resources with defined permissions and validity periods.

For production applications, Microsoft Entra ID and managed identities are generally preferred when supported.

# 🗁 Storage Account Access Keys

Storage accounts can have two access keys.

These keys provide broad access to the storage account and should be treated as sensitive credentials.

List storage account keys:

```bash
az storage account keys list \
  --account-name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --output table
```

Regenerate a key:

```bash
az storage account keys renew \
  --account-name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --key primary
```

Key rotation should be planned carefully because applications using the regenerated key must be updated.

Avoid exposing access keys in source code, logs, or public repositories.

# 🗁 Configuring Secure Transfer

Azure Storage supports secure transfer requirements.

Enable secure transfer:

```bash
az storage account update \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --https-only true
```

Inspect the configuration:

```bash
az storage account show \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --query enableHttpsTrafficOnly
```

Applications should use HTTPS endpoints for storage communication.

# 🗁 Disabling Anonymous Blob Access

Anonymous access allows certain Blob Storage resources to be accessed without authentication when explicitly enabled and configured.

Disable account-level anonymous blob access:

```bash
az storage account update \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --allow-blob-public-access false
```

This setting prevents containers from being configured for anonymous public access through the account.

# 🗁 Network Access Configuration

Azure Storage supports network-level access restrictions.

Common options include:

* Public network access.
* Storage firewall rules.
* Virtual network service endpoints.
* Private endpoints.
* Trusted service exceptions.

A private endpoint allows a storage service to be accessed through a private IP address in an Azure Virtual Network.

```mermaid
flowchart TB
    VNet["Azure Virtual Network"]
    Subnet["Private Endpoint Subnet"]
    PrivateEndpoint["Storage Private Endpoint"]
    Storage["Azure Storage Account"]
    Public["Public Network"]

    VNet --> Subnet
    Subnet --> PrivateEndpoint
    PrivateEndpoint --> Storage
    Public -. Restricted or Disabled .-> Storage
```

Private endpoints help reduce exposure to public networks. Correct DNS configuration is also required for private connectivity.

# 🗁 Storage Lifecycle Management

Azure Blob Storage lifecycle management automates data movement between access tiers and supports deletion policies.

For example:

```text
After 30 days:
    Move blobs to Cool tier

After 90 days:
    Move blobs to Cold tier

After 365 days:
    Delete eligible blobs
```

Lifecycle policies help control storage costs and enforce data-retention practices.

Policies should account for minimum storage duration, retrieval costs, and business retention requirements.

# 🗁 Monitoring Storage Accounts

Azure Storage integrates with Azure Monitor.

Useful monitoring metrics include:

* Availability.
* Transactions.
* Ingress.
* Egress.
* Success server latency.
* Success end-to-end latency.
* Capacity.

Monitoring helps identify storage performance problems, unexpected traffic, and capacity growth.

Diagnostic settings can also route supported storage resource logs and metrics to Log Analytics workspaces, storage accounts, or Event Hubs.

# 🗁 Storage Account Best Practices

* Use StorageV2 for general-purpose workloads.
* Select redundancy based on recovery requirements.
* Choose access tiers based on actual access patterns.
* Enforce HTTPS.
* Disable anonymous blob access unless explicitly required.
* Prefer managed identities and Microsoft Entra authentication.
* Avoid exposing storage account keys.
* Use private endpoints for private connectivity requirements.
* Apply storage firewall rules.
* Configure lifecycle management policies.
* Enable monitoring and diagnostic logging.
* Review data retention and recovery requirements.
* Separate workloads when isolation or performance requirements justify separate accounts.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Storage account creation fails | Invalid or unavailable account name | Check naming rules and availability |
| Authorization failure | Missing RBAC permissions | Review identity and role assignments |
| Blob access denied | Incorrect SAS or container permissions | Validate authorization settings |
| Connection timeout | Firewall or network restriction | Review networking configuration |
| Application cannot resolve storage endpoint | DNS configuration problem | Inspect DNS and private endpoint settings |
| Unexpected storage costs | Incorrect access tier or data retention | Review usage and lifecycle policies |
| Replication delay | Asynchronous geo-replication | Inspect replication status and metrics |

Inspect storage account properties:

```bash
az storage account show \
  --name mystorageaccount12345 \
  --resource-group rg-storage-lab \
  --output json
```

Check account availability:

```bash
az storage account check-name \
  --name mystorageaccount12345
```

# 🗁 Practical Lab

**Objective:** Create a Storage Account, inspect its configuration, and apply basic security settings.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-storage-practice \
  --location eastus
```

**Step 2: Create a Storage Account**

Replace the example name with a globally unique lowercase name.

```bash
az storage account create \
  --name storagepractice12345 \
  --resource-group rg-storage-practice \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2
```

**Step 3: Inspect storage account properties**

```bash
az storage account show \
  --name storagepractice12345 \
  --resource-group rg-storage-practice \
  --output table
```

**Step 4: Retrieve service endpoints**

```bash
az storage account show \
  --name storagepractice12345 \
  --resource-group rg-storage-practice \
  --query primaryEndpoints \
  --output json
```

**Step 5: Enforce HTTPS**

```bash
az storage account update \
  --name storagepractice12345 \
  --resource-group rg-storage-practice \
  --https-only true
```

**Step 6: Disable anonymous blob access**

```bash
az storage account update \
  --name storagepractice12345 \
  --resource-group rg-storage-practice \
  --allow-blob-public-access false
```

**Step 7: Verify security settings**

```bash
az storage account show \
  --name storagepractice12345 \
  --resource-group rg-storage-practice \
  --query "{httpsOnly:enableHttpsTrafficOnly,publicBlobAccess:allowBlobPublicAccess}" \
  --output json
```

**Step 8: Delete lab resources**

```bash
az group delete \
  --name rg-storage-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is an Azure Storage Account?
2. What are the four core Azure Storage services?
3. What is the difference between Standard and Premium storage?
4. What is the purpose of StorageV2?
5. What is the difference between LRS and ZRS?
6. How does GRS protect against regional failures?
7. What is the difference between Cool, Cold, and Archive tiers?
8. Why should storage account keys be protected?
9. What is the purpose of a private endpoint?
10. How does lifecycle management reduce storage costs?

# 🗁 Official Documentation

* [Introduction to Azure Storage](https://learn.microsoft.com/azure/storage/common/storage-introduction)
* [Create a Storage Account](https://learn.microsoft.com/azure/storage/common/storage-account-create)
* [Storage Account Overview](https://learn.microsoft.com/azure/storage/common/storage-account-overview)
* [Storage Redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)
* [Blob Access Tiers](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview)
* [Authorize Access to Azure Storage](https://learn.microsoft.com/azure/storage/common/authorize-data-access)
* [Azure Storage Security](https://learn.microsoft.com/azure/storage/common/storage-security-guide)
* [Azure Storage Networking](https://learn.microsoft.com/azure/storage/common/storage-network-security)
* [Azure Blob Lifecycle Management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
* [Monitor Azure Storage](https://learn.microsoft.com/azure/storage/common/monitor-storage)
