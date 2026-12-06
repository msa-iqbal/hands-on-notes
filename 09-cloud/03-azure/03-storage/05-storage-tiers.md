# Azure Storage Tiers

Azure Storage tiers provide different cost and access models for storing data in Azure.

Choosing the appropriate storage tier helps optimize storage costs, access performance, and data lifecycle management.

Azure offers different storage access tiers for Blob Storage, as well as performance tiers for other storage services. This document focuses on Azure Blob Storage access tiers and the policies used to manage data lifecycle.

# 🗁 What Are Storage Tiers?

Storage tiers classify data according to how frequently it is accessed and how quickly it needs to be retrieved.

Not all data requires frequent access. For example:

* Application images may be accessed regularly.
* Historical reports may be accessed occasionally.
* Compliance archives may rarely be accessed.
* Long-term backups may need to be retained for years.

Storing all data in the same tier can increase costs unnecessarily.

Azure Blob Storage provides access tiers that help match storage costs to data access patterns.

# 🗁 Azure Blob Storage Access Tiers

Azure Blob Storage supports these primary access tiers:

| Tier | Access pattern | Storage cost | Access cost |
|---|---|---|---|
| Hot | Frequently accessed | Higher | Lower |
| Cool | Infrequently accessed | Lower | Higher |
| Cold | Rarely accessed | Lower | Higher |
| Archive | Rarely accessed, offline | Lowest | Retrieval and rehydration costs |

The exact pricing depends on region, redundancy configuration, storage account type, operations, and data retrieval.

# 🗁 Hot Tier

The Hot tier is designed for frequently accessed data.

Characteristics:

* Higher storage cost than cooler tiers.
* Lower access costs.
* Immediate online access.
* Suitable for active application workloads.

Common use cases:

* Website images and assets.
* Frequently downloaded documents.
* Active application data.
* Frequently accessed logs.
* Content delivery origin data.

Example:

```text
Application
    |
    v
Azure Blob Storage
    |
    v
Hot Tier
    |
    v
Frequently accessed files
```

Use the Hot tier when data is accessed regularly and retrieval costs should remain low.

# 🗁 Cool Tier

The Cool tier is designed for data that is stored for at least 30 days and accessed infrequently.

Characteristics:

* Lower storage cost than Hot.
* Higher access and transaction costs.
* Online access.
* Early deletion charges may apply when data is deleted, overwritten, or moved before the minimum retention period.

Common use cases:

* Monthly reports.
* Older application logs.
* Infrequently accessed documents.
* Operational backups.
* Historical datasets.

Example:

```text
Active Data
    |
    v
Hot Tier
    |
    | Access frequency decreases
    v
Cool Tier
    |
    v
Historical application data
```

Cool storage is useful when data must remain readily available but is not accessed frequently.

# 🗁 Cold Tier

The Cold tier is designed for data that is rarely accessed and stored for at least 90 days.

Characteristics:

* Lower storage cost than Cool.
* Higher access and transaction costs.
* Online access.
* Early deletion charges may apply before the minimum retention period.

Common use cases:

* Older business reports.
* Historical datasets.
* Infrequently accessed media.
* Long-term operational records.

Cold tier is useful when data needs to remain online but access is expected to be rare.

# 🗁 Archive Tier

The Archive tier is designed for long-term data retention.

Characteristics:

* Lowest storage cost among the primary Blob access tiers.
* Offline storage.
* Data must be rehydrated before normal access.
* Retrieval can take hours, depending on the rehydration priority and service conditions.
* Minimum retention period is 180 days.
* Early deletion charges may apply.

Common use cases:

* Regulatory archives.
* Long-term compliance records.
* Historical backups.
* Old media collections.
* Data retained for legal or auditing purposes.

Archive is not appropriate for data that must be immediately available.

# 🗁 Online and Offline Tiers

Hot, Cool, and Cold are online access tiers.

Archive is an offline tier.

```mermaid
flowchart TD
    Data["Azure Blob Data"]
    Online["Online Access"]
    Offline["Offline Access"]
    Hot["Hot"]
    Cool["Cool"]
    Cold["Cold"]
    Archive["Archive"]

    Data --> Online
    Data --> Offline

    Online --> Hot
    Online --> Cool
    Online --> Cold

    Offline --> Archive
```

Online tiers allow normal blob access without rehydration.

Archive blobs must be rehydrated into an online tier before they can be read normally.

# 🗁 Access Tier Selection

The correct tier depends on access frequency, retrieval urgency, retention requirements, and total cost.

| Requirement | Recommended tier |
|---|---|
| Frequently accessed files | Hot |
| Occasionally accessed files | Cool |
| Rarely accessed but online data | Cold |
| Long-term offline archives | Archive |

A practical decision process:

```mermaid
flowchart TD
    Start["Evaluate Data"]
    Frequent{"Frequently accessed?"}
    Occasional{"Accessed occasionally?"}
    Rare{"Rarely accessed?"}
    Hot["Hot Tier"]
    Cool["Cool Tier"]
    Cold["Cold Tier"]
    Archive["Archive Tier"]

    Start --> Frequent
    Frequent -->|Yes| Hot
    Frequent -->|No| Occasional
    Occasional -->|Yes| Cool
    Occasional -->|No| Rare
    Rare -->|Yes, online access needed| Cold
    Rare -->|No immediate access required| Archive
```

# 🗁 Setting the Default Access Tier

A Blob Storage account can have a default access tier.

The default tier applies to blobs when an access tier is not explicitly specified, subject to supported account and blob configurations.

Create a storage account with a Hot default tier:

```bash
az storage account create \
  --name sttierlab001 \
  --resource-group rg-storage-lab \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2 \
  --access-tier Hot
```

Change the default access tier:

```bash
az storage account update \
  --name sttierlab001 \
  --resource-group rg-storage-lab \
  --access-tier Cool
```

Inspect the storage account:

```bash
az storage account show \
  --name sttierlab001 \
  --resource-group rg-storage-lab \
  --query accessTier \
  --output tsv
```

Storage account names must be globally unique and satisfy Azure naming requirements.

# 🗁 Setting a Blob Access Tier

Individual blobs can use an access tier different from the account's default tier.

Upload a blob:

```bash
az storage blob upload \
  --account-name sttierlab001 \
  --container-name documents \
  --name report.pdf \
  --file ./report.pdf \
  --auth-mode login \
  --tier Hot
```

Set an existing blob to Cool:

```bash
az storage blob set-tier \
  --account-name sttierlab001 \
  --container-name documents \
  --name report.pdf \
  --tier Cool \
  --auth-mode login
```

Set an existing blob to Cold:

```bash
az storage blob set-tier \
  --account-name sttierlab001 \
  --container-name documents \
  --name report.pdf \
  --tier Cold \
  --auth-mode login
```

Inspect the blob:

```bash
az storage blob show \
  --account-name sttierlab001 \
  --container-name documents \
  --name report.pdf \
  --auth-mode login \
  --query properties.blobTier
```

The authenticated identity requires appropriate data-plane permissions to perform these operations.

# 🗁 Rehydrating Archived Blobs

Archived blobs cannot be read normally until they are rehydrated.

Rehydration changes the blob from Archive to an online access tier.

Example:

```bash
az storage blob set-tier \
  --account-name sttierlab001 \
  --container-name documents \
  --name archived-report.pdf \
  --tier Hot \
  --rehydrate-priority Standard \
  --auth-mode login
```

You can also rehydrate to Cool or Cold where supported.

The rehydration process may take hours. The blob remains unavailable for normal reading until rehydration completes.

# 🗁 Rehydration Priority

Azure supports different rehydration priorities for eligible archived blobs.

| Priority | Characteristics |
|---|---|
| Standard | Lower-cost rehydration, generally slower |
| High | Faster rehydration, potentially higher cost |

High-priority rehydration is useful when archived data must be restored more quickly.

Actual completion time depends on blob size, workload, and service conditions.

# 🗁 Lifecycle Management

Azure Blob Storage lifecycle management automates data movement and deletion based on defined rules.

Lifecycle policies can:

* Move blobs from Hot to Cool.
* Move blobs from Cool to Cold.
* Move blobs from online tiers to Archive.
* Delete old blobs.
* Apply rules to blob versions.
* Manage snapshots and other supported blob data.

Example lifecycle:

```mermaid
flowchart LR
    Hot["Hot"]
    Cool["Cool"]
    Cold["Cold"]
    Archive["Archive"]
    Delete["Delete"]

    Hot -->|"After 30 days"| Cool
    Cool -->|"After 90 days"| Cold
    Cold -->|"After 180 days"| Archive
    Archive -->|"After retention period"| Delete
```

The durations are illustrative policy choices, not universal Azure defaults. Lifecycle policies must respect tier minimum retention requirements and account capabilities.

# 🗁 Creating a Lifecycle Management Policy

Lifecycle policies are defined using JSON.

Example policy:

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "archive-old-reports",
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": [
            "blockBlob"
          ],
          "prefixMatch": [
            "documents/reports/"
          ]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "tierToCold": {
              "daysAfterModificationGreaterThan": 90
            },
            "tierToArchive": {
              "daysAfterModificationGreaterThan": 180
            },
            "delete": {
              "daysAfterModificationGreaterThan": 730
            }
          }
        }
      }
    }
  ]
}
```

Save the policy as `lifecycle-policy.json`.

Apply it:

```bash
az storage account management-policy create \
  --account-name sttierlab001 \
  --resource-group rg-storage-lab \
  --policy @lifecycle-policy.json
```

Inspect the policy:

```bash
az storage account management-policy show \
  --account-name sttierlab001 \
  --resource-group rg-storage-lab
```

Lifecycle policies are evaluated periodically rather than executing at an exact scheduled instant.

# 🗁 Lifecycle Policy Filters

Filters determine which blobs a lifecycle rule affects.

Common filtering options include:

**Blob type**

Rules can target supported blob types, such as block blobs.

**Prefix match**

Rules can target blobs under specific container and virtual directory prefixes.

Example:

```json
{
  "blobTypes": [
    "blockBlob"
  ],
  "prefixMatch": [
    "documents/",
    "logs/"
  ]
}
```

**Blob index tags**

Supported lifecycle configurations can use blob index tags to target matching data.

Filters help prevent policies from unintentionally affecting unrelated application data.

# 🗁 Lifecycle Actions

Lifecycle management supports several actions depending on the configured rule and supported blob features.

| Action | Purpose |
|---|---|
| Tier to Cool | Move eligible blobs to Cool |
| Tier to Cold | Move eligible blobs to Cold |
| Tier to Archive | Move eligible blobs to Archive |
| Delete | Remove eligible blobs |
| Version management | Apply supported actions to previous versions |
| Snapshot management | Apply supported actions to snapshots |

Lifecycle rules should be tested carefully, especially when they include deletion actions.

# 🗁 Minimum Retention Periods

Cool, Cold, and Archive tiers have minimum retention periods.

| Tier | Minimum retention period |
|---|---:|
| Hot | No minimum tier retention |
| Cool | 30 days |
| Cold | 90 days |
| Archive | 180 days |

Deleting, overwriting, or moving data out of a tier before its minimum retention period can result in early deletion charges.

When designing lifecycle policies, consider both the age of the data and the time it spends in each tier.

# 🗁 Storage Tier Cost Considerations

Storage costs are only one part of the total cost of storing data.

Other possible charges include:

* Read and write operations.
* Data retrieval.
* Data transfer.
* Early deletion.
* Archive rehydration.
* Replication.
* Metadata operations.

A useful cost model is:

```text
Total Storage Cost =
    Capacity Cost
  + Transaction Cost
  + Retrieval Cost
  + Data Transfer Cost
  + Early Deletion Charges
  + Other Applicable Charges
```

For example, moving frequently accessed data into Archive may reduce capacity costs but increase retrieval costs and make the data temporarily unavailable.

Always evaluate the complete access pattern rather than selecting a tier based only on its storage price.

# 🗁 Blob Versioning and Lifecycle Management

Blob versioning preserves previous versions of a blob when supported and enabled.

Versioning can be useful for:

* Recovering accidentally overwritten data.
* Application rollback.
* Historical document retention.
* Data protection.

Lifecycle policies can manage previous versions separately from current blobs.

Example lifecycle action:

```json
{
  "version": {
    "delete": {
      "daysAfterCreationGreaterThan": 365
    }
  }
}
```

A version retention policy should match business and compliance requirements.

# 🗁 Storage Tiering Strategy

A practical tiering strategy separates data according to its lifecycle.

Example:

| Data category | Initial tier | Later tier |
|---|---|---|
| Active application files | Hot | Cool |
| Recent reports | Hot | Cool |
| Historical reports | Cool | Cold |
| Long-term archives | Archive | Retained or deleted |
| Temporary application data | Hot | Deleted when no longer needed |

The strategy should be based on measurable access patterns and retention requirements.

# 🗁 Monitoring Storage Tier Usage

Azure provides storage metrics and monitoring capabilities that help track usage and performance.

Useful monitoring areas include:

* Capacity by storage account.
* Blob count.
* Transactions.
* Data ingress and egress.
* Availability.
* Latency.
* Success rates.
* Tier distribution where available through supported inventory and reporting capabilities.

Azure Storage Inventory can help generate reports about blob properties and metadata.

Use monitoring data to review whether the current tiering policy still matches actual usage.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Blob cannot be downloaded | Blob is in Archive | Check its access tier and rehydrate |
| Tier change fails | Unsupported account or blob configuration | Verify account and blob capabilities |
| Lifecycle rule does not run | Filter or condition mismatch | Inspect policy JSON and blob properties |
| Unexpected storage charges | Retrieval or early deletion costs | Review billing and access patterns |
| Blob remains in Hot | Lifecycle condition has not been met | Check modification time and policy evaluation |
| Rehydration takes longer than expected | Standard priority or workload conditions | Inspect blob rehydration status |
| Policy affects unintended files | Prefix filter is too broad | Review filters and test with sample data |

Inspect a blob's properties:

```bash
az storage blob show \
  --account-name sttierlab001 \
  --container-name documents \
  --name report.pdf \
  --auth-mode login \
  --output json
```

Inspect the lifecycle policy:

```bash
az storage account management-policy show \
  --account-name sttierlab001 \
  --resource-group rg-storage-lab \
  --output json
```

# 🗁 Practical Lab

**Objective:** Create a storage account, upload blobs, change their access tiers, and configure lifecycle management.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-storage-tier-lab \
  --location eastus
```

**Step 2: Create a storage account**

Choose a globally unique storage account name.

```bash
az storage account create \
  --name sttierpractice001 \
  --resource-group rg-storage-tier-lab \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2 \
  --access-tier Hot
```

**Step 3: Create a container**

```bash
az storage container create \
  --account-name sttierpractice001 \
  --name documents \
  --auth-mode login
```

**Step 4: Create a sample file**

```bash
echo "Azure Storage Tier Practice" > report.txt
```

**Step 5: Upload the file to Hot**

```bash
az storage blob upload \
  --account-name sttierpractice001 \
  --container-name documents \
  --name report.txt \
  --file report.txt \
  --tier Hot \
  --auth-mode login
```

**Step 6: Change the blob to Cool**

```bash
az storage blob set-tier \
  --account-name sttierpractice001 \
  --container-name documents \
  --name report.txt \
  --tier Cool \
  --auth-mode login
```

**Step 7: Inspect the blob tier**

```bash
az storage blob show \
  --account-name sttierpractice001 \
  --container-name documents \
  --name report.txt \
  --auth-mode login \
  --query properties.blobTier
```

**Step 8: Create a lifecycle policy**

Create `lifecycle-policy.json`:

```json
{
  "rules": [
    {
      "enabled": true,
      "name": "manage-document-lifecycle",
      "type": "Lifecycle",
      "definition": {
        "filters": {
          "blobTypes": [
            "blockBlob"
          ],
          "prefixMatch": [
            "documents/"
          ]
        },
        "actions": {
          "baseBlob": {
            "tierToCool": {
              "daysAfterModificationGreaterThan": 30
            },
            "delete": {
              "daysAfterModificationGreaterThan": 365
            }
          }
        }
      }
    }
  ]
}
```

**Step 9: Apply the lifecycle policy**

```bash
az storage account management-policy create \
  --account-name sttierpractice001 \
  --resource-group rg-storage-tier-lab \
  --policy @lifecycle-policy.json
```

**Step 10: Verify the policy**

```bash
az storage account management-policy show \
  --account-name sttierpractice001 \
  --resource-group rg-storage-tier-lab \
  --output json
```

**Step 11: Clean up**

```bash
az group delete \
  --name rg-storage-tier-lab \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is the purpose of Azure Storage access tiers?
2. What is the difference between Hot, Cool, Cold, and Archive?
3. Which access tiers provide online access?
4. Why does Archive require rehydration?
5. What is the minimum retention period for Cool?
6. What is the minimum retention period for Cold?
7. What is the minimum retention period for Archive?
8. What is Azure Blob Storage lifecycle management?
9. How can a lifecycle policy move blobs between tiers?
10. What is the purpose of lifecycle policy filters?
11. What is blob rehydration priority?
12. Why can moving a blob between tiers generate additional costs?
13. How can blob versioning support data recovery?
14. What factors should influence a storage tier selection?
15. Why should storage costs be evaluated using the complete access pattern?

# 🗁 Official Documentation

* [Azure Blob Storage Access Tiers](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview)
* [Set Blob Tier](https://learn.microsoft.com/azure/storage/blobs/access-tiers-online-manage)
* [Archive Blob Data](https://learn.microsoft.com/azure/storage/blobs/archive-blob)
* [Blob Lifecycle Management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
* [Lifecycle Management Policy Structure](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-policy-structure)
* [Blob Versioning](https://learn.microsoft.com/azure/storage/blobs/versioning-overview)
* [Azure Storage Pricing](https://azure.microsoft.com/pricing/details/storage/)
