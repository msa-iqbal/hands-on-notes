# Azure Storage Troubleshooting

Azure Storage provides scalable storage services for application data, files, virtual machine disks, backups, and distributed workloads. Storage failures can originate from authentication, authorization, network restrictions, service configuration, resource availability, or performance limits.

Effective troubleshooting requires identifying the affected storage service, understanding the request path, examining the error response, and isolating the failing layer.

This guide covers troubleshooting for:

* Azure Storage accounts
* Azure Blob Storage
* Azure Files
* Azure Managed Disks
* Authentication and authorization
* Network connectivity
* Performance and throttling
* Availability and redundancy
* Monitoring and diagnostics

# 🗁 Storage Troubleshooting Architecture

A typical storage request passes through several layers before reaching stored data.

```mermaid
flowchart TD
    A["Client or Application"] --> B["DNS Resolution"]
    B --> C["Network Connectivity"]
    C --> D["Storage Account Endpoint"]
    D --> E["Authentication"]
    E --> F["Authorization"]
    F --> G["Storage Service"]
    G --> H["Data Operation"]
    H --> I["Response"]

    B --> J["DNS Failure"]
    C --> K["Firewall or Private Endpoint Failure"]
    E --> L["Authentication Failure"]
    F --> M["Permission Failure"]
    G --> N["Service or Availability Failure"]
    H --> O["Data or Performance Failure"]
```

Troubleshooting should follow this request path instead of changing unrelated settings.

# 🗁 Identify the Affected Storage Service

Start by identifying which storage service is experiencing the problem.

| Storage service | Typical problems |
|---|---|
| Blob Storage | Upload failures, missing blobs, access denied |
| Azure Files | SMB mount failures, authentication errors |
| Managed Disks | Attachment failures, I/O errors, latency |
| Queue Storage | Message access and authorization failures |
| Table Storage | Query failures and access restrictions |
| Storage Account | DNS, firewall, authentication, availability |

Determine whether the failure affects one object, one container, one share, one storage account, or multiple accounts.

This distinction helps identify whether the issue is related to an individual resource or a broader infrastructure configuration.

# 🗁 Initial Troubleshooting Checklist

Before making configuration changes, collect the following information:

* Storage account name and resource ID.
* Affected storage service and resource.
* Exact error message and error code.
* Request timestamp and approximate duration.
* Client application, SDK, CLI, or operating system.
* Authentication method.
* Network path and source IP address.
* Recent configuration or deployment changes.
* Whether the issue affects all clients or only specific clients.

Check the storage account resource:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --output json
```

Check the provisioning state:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --query "{name:name,location:location,state:provisioningState,kind:kind,sku:sku.name}" \
  --output table
```

A successful control-plane query does not necessarily mean data-plane operations are working. Storage account management and access to stored data use different authorization paths.

# 🗁 Authentication Troubleshooting

Authentication establishes the identity making a storage request.

Azure Storage supports several authentication approaches, depending on the storage service and operation.

Common authentication methods include:

* Microsoft Entra ID authentication.
* Shared Key authorization.
* Shared access signatures (SAS).
* Service-specific authentication mechanisms.

First identify which authentication method the client is using.

# 🗁 Microsoft Entra ID Authentication

When using Microsoft Entra ID, verify that the client has obtained a valid access token for the appropriate storage resource.

For Azure CLI:

```bash
az login
```

Check the active account:

```bash
az account show --output table
```

Check available subscriptions:

```bash
az account list --output table
```

For Blob Storage, test access using Entra ID authentication:

```bash
az storage container list \
  --account-name mystorageaccount \
  --auth-mode login \
  --output table
```

If the request fails, investigate:

* Whether the correct tenant is selected.
* Whether the correct subscription and identity are active.
* Whether the token is valid and has the required audience.
* Whether the identity has an appropriate data-plane role.
* Whether the role assignment scope includes the target resource.
* Whether a recent role assignment has propagated.

# 🗁 Storage Data-Plane Roles

A common mistake is assigning a management role when the application needs permission to read or modify stored data.

For example, the `Reader` role allows resource metadata to be viewed but does not grant permission to read Blob contents.

Common Blob Storage data roles include:

| Role | Purpose |
|---|---|
| Storage Blob Data Reader | Read Blob data |
| Storage Blob Data Contributor | Read, write, and delete Blob data |
| Storage Blob Data Owner | Full access to Blob data and applicable ownership operations |

Check role assignments:

```bash
az role assignment list \
  --assignee user@example.com \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-storage/providers/Microsoft.Storage/storageAccounts/mystorageaccount" \
  --output table
```

Assign a Blob data role when appropriate:

```bash
az role assignment create \
  --assignee user@example.com \
  --role "Storage Blob Data Contributor" \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-storage/providers/Microsoft.Storage/storageAccounts/mystorageaccount"
```

Use the least-privilege role and the narrowest practical scope.

A role assignment at the storage account scope can grant access to multiple containers. If the application only needs one container, consider assigning the role at the container scope.

# 🗁 Shared Key Authentication

Shared Key authorization uses the storage account access keys to sign requests.

Inspect the account key configuration:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --query "allowSharedKeyAccess" \
  --output tsv
```

A value of `false` means Shared Key authorization is disabled for the storage account.

List account keys when authorized:

```bash
az storage account keys list \
  --account-name mystorageaccount \
  --resource-group rg-storage \
  --output table
```

Check the following when Shared Key requests fail:

* Whether Shared Key authorization is enabled.
* Whether the application uses the correct account name.
* Whether the correct key is configured.
* Whether the key was recently rotated.
* Whether the request signature was generated correctly.
* Whether the client clock is significantly out of sync.

Avoid printing account keys in logs, terminal screenshots, or application diagnostics.

# 🗁 Shared Access Signature Troubleshooting

A SAS token grants delegated access according to its configured permissions and restrictions.

Inspect these properties:

| Property | Troubleshooting concern |
|---|---|
| `st` | Start time may not yet be valid |
| `se` | Expiration time may have passed |
| `sp` | Required permissions may be missing |
| `sr` | Resource type may not match |
| `sig` | Signature may be invalid |
| `sip` | Client IP may be outside the permitted range |
| `spr` | Request protocol may not satisfy restrictions |
| `sv` | Service version may be incompatible |

Common SAS problems include:

* Expired SAS tokens.
* Incorrect resource scope.
* Missing read or write permission.
* Incorrect signature.
* IP address restrictions.
* HTTPS-only restrictions.
* Clock differences affecting validity.

For example, a SAS token with read-only permissions cannot upload a new Blob.

Generate a new SAS token with the minimum required permissions and an appropriate expiration period when the existing token is invalid.

# 🗁 Authentication Error Classification

| Error or symptom | Likely cause | Investigation |
|---|---|---|
| `AuthenticationFailed` | Invalid credentials or signature | Check authentication method, key, SAS, and request signature |
| `InvalidAuthenticationInfo` | Invalid authentication information | Verify token or authorization header |
| `NoAuthenticationInformation` | Missing authentication information | Check client credential configuration |
| `KeyBasedAuthenticationNotPermitted` | Shared Key authorization disabled | Use an allowed authentication method |
| `ExpiredAuthenticationToken` | Expired token | Acquire a new token |

Authentication errors should be resolved before investigating data-plane role assignments.

# 🗁 Network Connectivity Troubleshooting

Storage account networking rules can prevent clients from reaching storage endpoints even when authentication and authorization are correct.

Common causes include:

* Storage firewall restrictions.
* Virtual network rules.
* Private endpoint configuration.
* DNS resolution failures.
* Incorrect routing.
* Network security group rules.
* Proxy or outbound firewall restrictions.

# 🗁 Storage Firewall Configuration

Inspect the storage account network configuration:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --query "networkRuleSet" \
  --output json
```

Review:

* Default network action.
* Allowed virtual networks.
* Allowed IP addresses.
* Resource instance rules.
* Trusted service exceptions, where applicable.

A storage account configured with a default network action of `Deny` rejects requests that do not satisfy its permitted network rules.

Check whether the client is accessing the account through an approved network path.

Do not disable the firewall simply to make a failing request succeed. Identify the actual source network and add the appropriate narrowly scoped rule.

# 🗁 Public Network Access

Inspect the public network access setting:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --query "publicNetworkAccess" \
  --output tsv
```

If public network access is disabled, clients must use an approved private connectivity path.

Verify that the client is not attempting to access the public endpoint when the architecture requires private connectivity.

# 🗁 Private Endpoint Troubleshooting

A private endpoint provides private IP connectivity to a supported storage service through an Azure virtual network.

Common failures include:

* Private endpoint connection not approved.
* Incorrect private DNS zone configuration.
* Missing virtual network DNS links.
* Incorrect custom DNS forwarding.
* DNS resolving to the public endpoint.
* Network routing or security restrictions.

Inspect private endpoint connections:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --query "privateEndpointConnections[].{name:name,status:privateLinkServiceConnectionState.status}" \
  --output table
```

Inspect private DNS zones:

```bash
az network private-dns zone list \
  --resource-group rg-network \
  --output table
```

Inspect virtual network links:

```bash
az network private-dns link vnet list \
  --resource-group rg-network \
  --zone-name privatelink.blob.core.windows.net \
  --output table
```

The exact private DNS zone depends on the storage service and endpoint subresource.

Examples:

| Storage service | Private DNS zone |
|---|---|
| Blob | `privatelink.blob.core.windows.net` |
| File | `privatelink.file.core.windows.net` |
| Queue | `privatelink.queue.core.windows.net` |
| Table | `privatelink.table.core.windows.net` |
| Azure Data Lake Storage Gen2 DFS | `privatelink.dfs.core.windows.net` |

For Data Lake Storage Gen2, applications may need connectivity to both Blob and DFS endpoints, depending on the operations they perform.

# 🗁 DNS Troubleshooting

Resolve the storage account hostname from the affected client.

Linux:

```bash
nslookup mystorageaccount.blob.core.windows.net
```

Or:

```bash
dig mystorageaccount.blob.core.windows.net
```

Windows:

```powershell
Resolve-DnsName mystorageaccount.blob.core.windows.net
```

For a correctly configured private endpoint, DNS should resolve the service hostname through the appropriate private DNS chain to the private endpoint IP address.

Inspect the returned IP address and compare it with the private endpoint's network interface configuration.

If DNS resolves to an unexpected address, investigate:

* Private DNS zone records.
* Virtual network links.
* DNS forwarding rules.
* Custom DNS servers.
* Client DNS cache.
* Split-horizon DNS configuration.

Test HTTPS connectivity:

```bash
curl -I https://mystorageaccount.blob.core.windows.net
```

A successful DNS lookup or TCP connection does not prove that the storage operation is authorized. Continue with authentication and service-level testing.

# 🗁 Blob Storage Troubleshooting

Blob Storage failures commonly involve container access, Blob operations, object naming, authorization, and storage account networking.

List containers:

```bash
az storage container list \
  --account-name mystorageaccount \
  --auth-mode login \
  --output table
```

List Blobs:

```bash
az storage blob list \
  --account-name mystorageaccount \
  --container-name documents \
  --auth-mode login \
  --output table
```

Upload a test file:

```bash
az storage blob upload \
  --account-name mystorageaccount \
  --container-name documents \
  --name test.txt \
  --file ./test.txt \
  --auth-mode login
```

Download a Blob:

```bash
az storage blob download \
  --account-name mystorageaccount \
  --container-name documents \
  --name test.txt \
  --file ./downloaded-test.txt \
  --auth-mode login
```

If these operations fail, isolate the problem by testing a different container, identity, client, or network path.

# 🗁 Blob Error Classification

| Error | Possible explanation | Recommended investigation |
|---|---|---|
| `BlobNotFound` | Blob does not exist at the requested path | Verify container and Blob name |
| `ContainerNotFound` | Container does not exist or name is incorrect | Verify container name |
| `AuthorizationPermissionMismatch` | Identity lacks permission for the operation | Check data-plane roles or SAS permissions |
| `AuthorizationFailure` | Request is not authorized | Check authorization and account restrictions |
| `AuthenticationFailed` | Authentication information is invalid | Verify token, key, or SAS |
| `NetworkAclsDenied` | Network rules reject the request | Check firewall and network path |
| `ContainerBeingDeleted` | Container deletion is in progress | Wait for the operation to finish |
| `ConditionNotMet` | Request condition was not satisfied | Inspect ETag and conditional headers |

Do not assume every HTTP 403 response is a role-assignment problem. A 403 can also result from network restrictions, account configuration, or authentication policy.

# 🗁 Blob Name and Path Issues

Blob Storage uses a flat namespace by default. Directory-like paths are represented through Blob names and delimiters.

For example:

```text
documents/
    reports/
        annual-report.pdf
```

The Blob name may be:

```text
reports/annual-report.pdf
```

Check:

* Exact capitalization.
* URL encoding.
* Special characters.
* Container name.
* Prefix and delimiter handling.
* Whether the expected object was deleted or renamed.

In accounts with hierarchical namespace enabled, directory semantics and ACLs introduce additional authorization considerations.

For Data Lake Storage Gen2, investigate both Azure RBAC data roles and POSIX-style access control lists where applicable.

# 🗁 Azure Files Troubleshooting

Azure Files provides managed file shares accessible through protocols such as SMB and NFS, depending on the storage account configuration and supported features.

Common failures include:

* SMB connection failures.
* NFS mount failures.
* Authentication errors.
* Port 445 connectivity problems.
* Incorrect share names.
* DNS or private endpoint problems.
* Insufficient share permissions.
* Storage account networking restrictions.

First identify whether the client uses SMB or NFS. Their authentication and connectivity requirements are not interchangeable.

# 🗁 SMB Connectivity Troubleshooting

SMB access commonly uses TCP port 445.

Test connectivity from a Windows client:

```powershell
Test-NetConnection mystorageaccount.file.core.windows.net -Port 445
```

On Linux:

```bash
nc -vz mystorageaccount.file.core.windows.net 445
```

If connectivity fails, investigate:

* Outbound firewall restrictions.
* Network security group rules.
* Corporate network restrictions.
* VPN routing.
* Private endpoint configuration.
* DNS resolution.

Some networks block outbound TCP port 445. In that case, the client may require an alternative approved network path.

# 🗁 SMB Mount Troubleshooting on Linux

Install the CIFS utilities package.

Ubuntu or Debian:

```bash
sudo apt update
sudo apt install cifs-utils
```

Create a mount directory:

```bash
sudo mkdir -p /mnt/azure-files
```

Mount an SMB share using an appropriate credentials file:

```bash
sudo mount -t cifs \
  //mystorageaccount.file.core.windows.net/documents \
  /mnt/azure-files \
  -o credentials=/etc/smbcredentials/mystorageaccount.cred,serverino,nosharesock,actimeo=30
```

The credentials file should be protected:

```bash
sudo chmod 600 /etc/smbcredentials/mystorageaccount.cred
```

Investigate the following when mounting fails:

* Storage account name.
* File share name.
* DNS resolution.
* TCP port 445 connectivity.
* Credentials.
* SMB protocol compatibility.
* Required encryption and security settings.
* Identity-based authentication configuration, if used.

Do not place account keys directly in shell history or scripts.

# 🗁 NFS Mount Troubleshooting

Azure Files NFS support has different requirements from SMB.

Check:

* Whether the share uses a supported NFS configuration.
* Whether the storage account and share meet NFS prerequisites.
* Whether the client uses the correct NFS version.
* Whether the client is in an approved network.
* Whether required network ports and routing are available.
* Whether the client has suitable mount options.
* Whether UID, GID, and permissions are configured correctly.

Install NFS utilities on Ubuntu or Debian:

```bash
sudo apt update
sudo apt install nfs-common
```

An illustrative NFS mount command is:

```bash
sudo mount -t nfs \
  -o vers=4,minorversion=1,sec=sys \
  mystorageaccount.file.core.windows.net:/mystorageaccount/documents \
  /mnt/azure-files
```

Confirm the supported endpoint and mount syntax for the selected Azure Files configuration before using the command.

NFS access is not authenticated through Azure Files SMB identity-based authentication. Do not apply SMB troubleshooting assumptions to an NFS share.

# 🗁 Azure Files Share and Permission Issues

Inspect file shares:

```bash
az storage share list \
  --account-name mystorageaccount \
  --auth-mode login \
  --output table
```

Inspect share properties:

```bash
az storage share show \
  --account-name mystorageaccount \
  --name documents \
  --auth-mode login \
  --output json
```

Investigate:

* Whether the share exists.
* Whether the share is provisioned.
* Whether the account and share networking requirements are satisfied.
* Whether the selected authentication method is supported.
* Whether the user has the appropriate share-level and file/directory permissions.

For identity-based SMB access, share-level authorization and directory/file permissions must both permit the requested operation.

# 🗁 Managed Disk Troubleshooting

Azure Managed Disks are block storage resources attached to virtual machines.

Common failures include:

* Disk attachment failures.
* Disk provisioning errors.
* Incorrect disk state.
* Read/write errors.
* Filesystem corruption.
* Disk performance limitations.
* Incorrect caching configuration.
* Operating system device detection problems.

Inspect disks:

```bash
az disk list \
  --resource-group rg-compute \
  --output table
```

Inspect an individual disk:

```bash
az disk show \
  --resource-group rg-compute \
  --name data-disk-01 \
  --output json
```

Inspect a virtual machine's attached disks:

```bash
az vm show \
  --resource-group rg-compute \
  --name vm-app-01 \
  --query "storageProfile.dataDisks" \
  --output json
```

Check:

* Disk provisioning state.
* Disk attachment state.
* VM power and allocation state.
* Disk SKU and supported capabilities.
* Disk size and performance configuration.
* Availability zone compatibility.
* Whether the disk is already attached elsewhere.
* Whether the operating system recognizes the device.

# 🗁 Disk Device Detection

On Linux, inspect block devices:

```bash
lsblk
```

Inspect mounted filesystems:

```bash
df -h
```

Inspect recent kernel messages:

```bash
sudo dmesg | tail -n 50
```

On Windows, inspect disks:

```powershell
Get-Disk
```

Inspect volumes:

```powershell
Get-Volume
```

A newly attached disk may be visible to Azure but not yet initialized or mounted inside the guest operating system.

Before initializing or formatting a disk, verify its identity and confirm that it does not contain existing data.

# 🗁 Disk Performance Troubleshooting

Disk latency and throughput problems can affect application response time and overall VM performance.

Investigate:

* Disk IOPS limits.
* Disk throughput limits.
* VM-level storage limits.
* Read and write latency.
* Queue depth.
* Disk bursting behavior.
* Workload access patterns.
* Caching configuration.
* Concurrent workloads.

Inspect Azure Monitor metrics for the managed disk and virtual machine.

Useful metrics include:

* Disk Read Operations/Sec.
* Disk Write Operations/Sec.
* Disk Read Bytes/Sec.
* Disk Write Bytes/Sec.
* Data Disk Read Latency.
* Data Disk Write Latency.
* OS Disk Read Latency.
* OS Disk Write Latency.

Compare observed performance against the limits of the selected disk and VM configuration.

Increasing disk performance without checking VM-level limits may not resolve the bottleneck.

# 🗁 Storage Throttling Troubleshooting

Storage throttling occurs when a workload exceeds applicable service or account performance limits.

Symptoms include:

* Increased request latency.
* Intermittent request failures.
* HTTP 503 responses.
* HTTP 500 responses.
* Retry activity.
* Reduced throughput.

For Blob Storage, investigate transaction volume, request patterns, account performance characteristics, and partition distribution.

Review metrics such as:

* Transactions.
* Success E2E Latency.
* Success Server Latency.
* Availability.
* Ingress.
* Egress.
* Throttling-related response counts.

Use Azure Monitor to determine whether the problem is concentrated in one operation, one time window, or a broader workload.

# 🗁 Retry and Backoff Strategy

Applications should handle transient storage failures with bounded retries and exponential backoff.

A typical retry schedule increases the delay after each failed attempt.

```mermaid
flowchart TD
    A["Send Storage Request"] --> B{"Request Successful?"}
    B -->|Yes| C["Continue Application"]
    B -->|No| D{"Transient Failure?"}
    D -->|No| E["Return Permanent Error"]
    D -->|Yes| F{"Retry Limit Reached?"}
    F -->|Yes| E
    F -->|No| G["Wait with Exponential Backoff and Jitter"]
    G --> A
```

A practical policy should include:

* A maximum retry count.
* Exponential backoff.
* Randomized jitter.
* Request timeouts.
* Cancellation support.
* Idempotency considerations.

Avoid retrying permanent failures such as invalid credentials or missing resources indefinitely.

For operations that are not naturally idempotent, use appropriate request identifiers, conditional operations, or application-level safeguards to prevent duplicate effects.

# 🗁 Storage Availability Troubleshooting

Storage availability can be affected by service incidents, regional failures, network issues, and account-level configuration.

Check Azure Service Health:

1. Open the Azure portal.
2. Navigate to Service Health.
3. Review active service issues.
4. Check planned maintenance.
5. Review health history for the affected region.

Check the resource health information for the affected storage account when available.

Also investigate:

* Storage account provisioning state.
* Regional service availability.
* Redundancy configuration.
* Recent platform events.
* Client-side timeout patterns.
* Application retry behavior.

# 🗁 Storage Redundancy and Data Availability

Azure Storage supports multiple redundancy configurations.

| Redundancy | Replication behavior |
|---|---|
| LRS | Replicates data within a single physical datacenter in the primary region |
| ZRS | Replicates data across availability zones in the primary region |
| GRS | Replicates data to a secondary region |
| GZRS | Uses zone redundancy in the primary region and geo-replication to a secondary region |
| RA-GRS | GRS with read access to the secondary region |
| RA-GZRS | GZRS with read access to the secondary region |

Inspect the account SKU:

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --query "sku.name" \
  --output tsv
```

Important considerations:

* Geo-replication is asynchronous.
* Secondary-region data may lag behind primary-region writes.
* Read access to a secondary region is available only with the appropriate redundancy configuration.
* Not every storage service supports every redundancy option.
* Redundancy does not replace backup, retention, or recovery planning.

When investigating missing or delayed data, determine whether the application is reading from the primary or secondary endpoint.

# 🗁 Monitoring Storage Metrics

Azure Monitor provides metrics for storage accounts and supported storage services.

Useful metrics include:

| Metric | Purpose |
|---|---|
| Transactions | Request volume |
| Availability | Successful request availability measurement |
| Ingress | Incoming data volume |
| Egress | Outgoing data volume |
| Success E2E Latency | End-to-end latency for successful requests |
| Success Server Latency | Storage service processing latency |
| Used Capacity | Storage capacity consumption |

Compare server latency with end-to-end latency.

If end-to-end latency is high while server latency remains relatively low, investigate client networking, DNS, routing, and application behavior.

# 🗁 Diagnostic Settings

Storage resource logs are not automatically available in every monitoring destination. Configure diagnostic settings for the relevant storage resource.

For example, inspect diagnostic settings on a Blob service resource:

```bash
az monitor diagnostic-settings list \
  --resource "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-storage/providers/Microsoft.Storage/storageAccounts/mystorageaccount/blobServices/default" \
  --output json
```

Diagnostic settings can route supported logs and metrics to:

* Log Analytics workspaces.
* Storage accounts.
* Event Hubs.

Choose the appropriate destination based on retention, analysis, and operational requirements.

For Blob Storage, review supported resource log categories and request information such as operation name, status, authentication type, caller details where available, and request identifiers.

# 🗁 Log Analytics Queries

Storage logs can be analyzed in Log Analytics when the relevant diagnostic categories are configured and sent to the workspace.

The exact table depends on the selected diagnostic mode and destination configuration.

For resource-specific mode, Blob resource logs may be available in `StorageBlobLogs`.

Inspect recent Blob requests:

```kusto
StorageBlobLogs
| where TimeGenerated > ago(1h)
| project
    TimeGenerated,
    OperationName,
    StatusCode,
    StatusText,
    AuthenticationType,
    Uri,
    ClientIpAddress,
    DurationMs,
    RequestIdHeader
| order by TimeGenerated desc
```

Find failed requests:

```kusto
StorageBlobLogs
| where TimeGenerated > ago(24h)
| where toint(StatusCode) >= 400
| summarize
    FailedRequests = count()
    by StatusCode, StatusText, OperationName
| order by FailedRequests desc
```

Investigate latency:

```kusto
StorageBlobLogs
| where TimeGenerated > ago(1h)
| summarize
    AverageLatency = avg(DurationMs),
    MaximumLatency = max(DurationMs),
    RequestCount = count()
    by OperationName
| order by AverageLatency desc
```

Investigate requests from a specific client IP:

```kusto
StorageBlobLogs
| where TimeGenerated > ago(24h)
| where ClientIpAddress startswith "10.0.1."
| project TimeGenerated, OperationName, StatusCode, Uri, ClientIpAddress
| order by TimeGenerated desc
```

Adjust queries to the actual schema and diagnostic mode configured in the workspace. Table availability and field names can differ between legacy and resource-specific logging configurations.

# 🗁 Azure Storage Explorer Troubleshooting

Azure Storage Explorer provides a graphical interface for managing Azure Storage resources.

Common problems include:

* Sign-in failures.
* Subscription discovery failures.
* Missing storage accounts.
* Access denied errors.
* Connection failures.
* Proxy configuration issues.
* Expired credentials.

Troubleshooting steps:

1. Confirm the user can sign in.
2. Verify the correct tenant and subscription.
3. Confirm the user has appropriate data-plane permissions.
4. Check storage firewall and private endpoint access.
5. Refresh the account and resource list.
6. Review the application's connection and diagnostic information.

Storage Explorer does not bypass storage account networking or authorization policies.

A storage account visible in the Azure portal may still be inaccessible through Storage Explorer because management-plane access and data-plane access are different.

# 🗁 Troubleshooting Workflow

Use a consistent process to reduce unnecessary configuration changes.

```mermaid
flowchart TD
    A["Storage Operation Fails"] --> B["Identify Storage Service"]
    B --> C["Capture Error Code and Timestamp"]
    C --> D["Check Storage Account State"]
    D --> E["Test DNS and Connectivity"]
    E --> F["Verify Authentication"]
    F --> G["Verify Authorization"]
    G --> H["Inspect Service Configuration"]
    H --> I["Review Metrics and Diagnostic Logs"]
    I --> J{"Root Cause Identified?"}
    J -->|No| K["Compare with a Known-Good Client or Resource"]
    K --> E
    J -->|Yes| L["Apply Minimal Corrective Change"]
    L --> M["Retest the Original Operation"]
    M --> N["Document Root Cause and Resolution"]
```

Recommended investigation order:

1. Identify the affected storage service.
2. Capture the exact error and request timestamp.
3. Verify the storage account and resource state.
4. Test DNS resolution and network connectivity.
5. Confirm the authentication method.
6. Verify data-plane authorization.
7. Inspect service-specific configuration.
8. Review metrics and diagnostic logs.
9. Apply the smallest appropriate correction.
10. Retest and document the outcome.

# 🗁 Practical Troubleshooting Lab

**Scenario:** An application running on an Azure virtual machine cannot upload files to a Blob container.

The application receives an authorization error.

The objective is to identify whether the problem is caused by authentication, authorization, or networking.

**Step 1: Verify the storage account**

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --output table
```

**Step 2: Verify network configuration**

```bash
az storage account show \
  --name mystorageaccount \
  --resource-group rg-storage \
  --query "networkRuleSet" \
  --output json
```

Confirm that the VM's network path is permitted.

**Step 3: Verify the application identity**

For a VM using managed identity, inspect its identity configuration:

```bash
az vm show \
  --resource-group rg-compute \
  --name vm-app-01 \
  --query "identity" \
  --output json
```

Confirm that the expected managed identity is enabled.

**Step 4: Verify data-plane role assignments**

```bash
az role assignment list \
  --scope "/subscriptions/SUBSCRIPTION_ID/resourceGroups/rg-storage/providers/Microsoft.Storage/storageAccounts/mystorageaccount" \
  --output table
```

Check whether the VM's managed identity has an appropriate Blob data role.

**Step 5: Test Blob access**

From an authenticated environment using the intended identity:

```bash
az storage container list \
  --account-name mystorageaccount \
  --auth-mode login \
  --output table
```

**Step 6: Test upload**

```bash
az storage blob upload \
  --account-name mystorageaccount \
  --container-name documents \
  --name diagnostic-test.txt \
  --file ./diagnostic-test.txt \
  --auth-mode login
```

For a managed identity running inside the VM, ensure the test actually uses that identity rather than an unrelated interactive user session.

**Step 7: Review diagnostic information**

Inspect the failed request in the relevant storage logs and correlate it using the timestamp and request ID.

**Expected investigation result**

If DNS and connectivity work, authentication succeeds, and the identity lacks the required Blob data role, the likely root cause is a missing or incorrectly scoped data-plane role assignment.

Assign the appropriate least-privilege role and repeat the upload test.

# 🗁 Best Practices

* Use Microsoft Entra ID authentication where supported and appropriate.
* Prefer managed identities for Azure-hosted applications.
* Assign data-plane roles at the narrowest practical scope.
* Keep Shared Key authorization disabled when the architecture does not require it.
* Use short-lived SAS tokens with minimal permissions.
* Protect storage account keys and credentials.
* Use private endpoints when private connectivity is required.
* Configure private DNS correctly.
* Keep storage firewall rules restrictive.
* Enable diagnostic settings for important storage services.
* Monitor request failures, latency, capacity, and throttling.
* Implement bounded retries with exponential backoff and jitter.
* Test disaster recovery and data restoration procedures.
* Document storage account dependencies and access paths.
* Avoid destructive disk operations until the target device is positively identified.

# 🗁 Common Troubleshooting Commands

| Purpose | Command |
|---|---|
| Show storage account | `az storage account show` |
| List storage keys | `az storage account keys list` |
| Show network rules | `az storage account show --query networkRuleSet` |
| List Blob containers | `az storage container list` |
| List Blobs | `az storage blob list` |
| Upload Blob | `az storage blob upload` |
| Download Blob | `az storage blob download` |
| List file shares | `az storage share list` |
| Show file share | `az storage share show` |
| List managed disks | `az disk list` |
| Show managed disk | `az disk show` |
| List role assignments | `az role assignment list` |
| Inspect private DNS zones | `az network private-dns zone list` |

For data-plane Azure CLI commands, explicitly use `--auth-mode login` when testing Microsoft Entra ID authentication.

# 🗁 Knowledge Check

1. What is the difference between control-plane permissions and data-plane permissions?
2. Why can a user with the Azure `Reader` role still be unable to download a Blob?
3. What does the `AuthorizationPermissionMismatch` error indicate?
4. How can a private DNS misconfiguration affect a storage account?
5. Which network port is commonly required for SMB access to Azure Files?
6. Why should SMB and NFS troubleshooting be treated separately?
7. What is the difference between server latency and end-to-end latency?
8. Why should storage applications implement exponential backoff?
9. Does geo-replication guarantee that secondary-region data is immediately current?
10. Which diagnostic information helps correlate a failed storage request?

# 🗁 Summary

Azure Storage troubleshooting requires examining the complete request path, from DNS and network connectivity through authentication, authorization, service configuration, and data operations.

The most effective approach is to capture the exact error, isolate the failing layer, inspect Azure Monitor telemetry, and apply a minimal corrective change.

Understanding the differences between Blob Storage, Azure Files, and Managed Disks is essential because each service has distinct access models, protocols, performance characteristics, and troubleshooting procedures.

# 🗁 Official Documentation

* [Azure Storage documentation](https://learn.microsoft.com/azure/storage/)
* [Authorize access to data in Azure Storage](https://learn.microsoft.com/azure/storage/common/authorize-data-access)
* [Azure Storage firewall and virtual network configuration](https://learn.microsoft.com/azure/storage/common/storage-network-security)
* [Azure Private Endpoint for Storage](https://learn.microsoft.com/azure/storage/common/storage-private-endpoints)
* [Monitor Azure Storage](https://learn.microsoft.com/azure/storage/common/monitor-storage)
* [Troubleshoot Azure Files](https://learn.microsoft.com/troubleshoot/azure/azure-storage/files/)
* [Azure Managed Disks documentation](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)
