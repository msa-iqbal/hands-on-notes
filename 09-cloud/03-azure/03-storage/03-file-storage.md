# Azure Files

Azure Files is a fully managed cloud file-sharing service provided by Microsoft Azure.

It provides file shares that can be accessed through industry-standard protocols, including Server Message Block (SMB) and Network File System (NFS), depending on the selected storage configuration.

Azure Files is useful when applications and infrastructure require shared file storage that can be accessed by multiple clients.

Common use cases include:

* Shared application files.
* Enterprise file shares.
* User home directories.
* Shared configuration files.
* Application migration from on-premises file servers.
* Centralized document storage.
* Persistent shared storage for applications.
* Cloud-based file server replacement.

# 🗁 What Is Azure Files?

Azure Files provides managed file shares hosted in Azure Storage.

A file share behaves similarly to a traditional network file share. Applications and users can create directories, read files, modify content, and manage file permissions.

```mermaid id="t8k2pw"
flowchart TB
    Account["Azure Storage Account"]
    Share["Azure File Share"]
    Directory1["Documents"]
    Directory2["Applications"]
    File1["report.pdf"]
    File2["config.json"]
    Client1["Windows Client"]
    Client2["Linux Client"]

    Account --> Share
    Share --> Directory1
    Share --> Directory2
    Directory1 --> File1
    Directory2 --> File2
    Client1 --> Share
    Client2 --> Share
```

Unlike Blob Storage, which provides object storage, Azure Files provides a shared filesystem interface.

# 🗁 Azure Files Architecture

The main components of Azure Files include:

**Storage Account**

The storage account provides the Azure resource boundary for the file shares.

**File Share**

A file share is the primary storage container for files and directories.

**Directory**

Directories organize files into a hierarchical structure.

**File**

Files contain the actual stored data.

**File Share Protocol**

SMB or NFS provides the protocol used by clients to access the file share.

# 🗁 SMB Protocol

Server Message Block (SMB) is a network file-sharing protocol commonly used by Windows systems.

Azure Files supports SMB file shares.

Common SMB use cases include:

* Windows network drives.
* Shared office documents.
* Enterprise file servers.
* Windows application file storage.
* User profile storage.

Clients can mount an SMB share as a network drive.

Example UNC path:

```text
\\mystorageaccount.file.core.windows.net\sharedfiles
```

SMB authentication and authorization depend on the configured identity and storage security model.

# 🗁 NFS Protocol

Network File System (NFS) is a file-sharing protocol commonly used in Linux and Unix environments.

Azure Files supports NFS file shares under supported account and configuration requirements.

Common use cases include:

* Linux application storage.
* Shared directories.
* Container workloads.
* Linux-based development environments.
* Workloads requiring POSIX-style filesystem access.

NFS shares use network-based access controls and supported security configurations.

# 🗁 SMB vs NFS

| Feature | SMB | NFS |
|---|---|---|
| Common environment | Windows | Linux and Unix |
| Typical use | Windows network shares | Linux shared storage |
| Authentication | Supported SMB authentication models | Supported NFS security configuration |
| Access model | File and share permissions | POSIX-style permissions and ownership |
| Common use case | Enterprise file sharing | Linux application storage |

Select the protocol according to the operating system, application requirements, and supported Azure Files configuration.

# 🗁 Azure Files Storage Tiers

Azure Files provides different performance and cost options.

| Tier | Storage media | Typical workload |
|---|---|---|
| Transaction optimized | HDD-based | Transaction-heavy file workloads |
| Hot | HDD-based | Frequently accessed file shares |
| Cool | HDD-based | Infrequently accessed file shares |
| Premium | SSD-based | Performance-sensitive workloads |

Standard file shares use HDD-based storage, while Premium file shares use SSD-based storage.

Tier availability and supported features depend on the storage account type and selected configuration.

# 🗁 Creating an Azure File Share

Azure CLI can create and manage Azure file shares.

Set environment variables:

```bash id="p9k3va"
RESOURCE_GROUP="rg-storage-lab"
STORAGE_ACCOUNT="mystorageaccount12345"
SHARE_NAME="sharedfiles"
```

Create a file share:

```bash id="k5m2rx"
az storage share create \
  --name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

List file shares:

```bash id="w3n8hf"
az storage share list \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login \
  --output table
```

Inspect a file share:

```bash id="a7q4jm"
az storage share show \
  --name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

# 🗁 Creating Directories

Azure Files supports hierarchical directories.

Create a directory:

```bash id="v2x9kc"
az storage directory create \
  --name documents \
  --share-name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

Create a nested directory:

```bash id="m6p1tz"
az storage directory create \
  --name reports/2026 \
  --share-name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

Directory structure:

```text id="s7f4qp"
sharedfiles/
└── documents/
    └── reports/
        └── 2026/
```

# 🗁 Uploading Files

Upload a local file:

```bash id="y8n2wb"
az storage file upload \
  --share-name "$SHARE_NAME" \
  --source ./report.pdf \
  --path report.pdf \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

Upload a file into a directory:

```bash id="h3q7mv"
az storage file upload \
  --share-name "$SHARE_NAME" \
  --source ./report.pdf \
  --path documents/report.pdf \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

The destination path identifies the location inside the file share.

# 🗁 Downloading Files

Download a file:

```bash id="r4t9kx"
az storage file download \
  --share-name "$SHARE_NAME" \
  --path report.pdf \
  --dest ./downloaded-report.pdf \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

Download a file from a directory:

```bash id="q1w6bn"
az storage file download \
  --share-name "$SHARE_NAME" \
  --path documents/report.pdf \
  --dest ./downloaded-report.pdf \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

# 🗁 Listing Files and Directories

List the root directory:

```bash id="e8m3cp"
az storage file list \
  --share-name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login \
  --output table
```

List a specific directory:

```bash id="z5k2vd"
az storage file list \
  --share-name "$SHARE_NAME" \
  --path documents \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login \
  --output table
```

# 🗁 Deleting Files and Directories

Delete a file:

```bash id="j7x4mw"
az storage file delete \
  --share-name "$SHARE_NAME" \
  --path report.pdf \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

Delete a directory:

```bash id="c9v2qa"
az storage directory delete \
  --name documents \
  --share-name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

A directory must be empty before it can be deleted using the normal directory deletion operation.

# 🗁 Mounting Azure Files on Windows

Windows clients can mount an SMB file share as a network drive.

Example PowerShell command:

```powershell id="t3m8pk"
$connectTestResult = Test-NetConnection `
    -ComputerName mystorageaccount.file.core.windows.net `
    -Port 445

if ($connectTestResult.TcpTestSucceeded) {
    New-PSDrive `
        -Name Z `
        -PSProvider FileSystem `
        -Root "\\mystorageaccount.file.core.windows.net\sharedfiles" `
        -Persist
}
```

This example assumes the client has the required network connectivity and authentication configuration.

Port 445 must be reachable for direct SMB connectivity.

# 🗁 Mounting Azure Files on Linux

Linux clients can mount SMB shares using CIFS utilities.

Install the required package on Ubuntu:

```bash id="b5n9qx"
sudo apt update
sudo apt install cifs-utils
```

Create a mount directory:

```bash id="x2k7mv"
sudo mkdir -p /mnt/azurefiles
```

Mount the SMB share:

```bash id="p8v3ct"
sudo mount -t cifs \
  //mystorageaccount.file.core.windows.net/sharedfiles \
  /mnt/azurefiles \
  -o vers=3.1.1,username=mystorageaccount,password='<STORAGE_KEY>',serverino
```

For production systems, avoid exposing storage keys in shell history or process arguments. Use a protected credentials file or an appropriate identity-based authentication configuration.

# 🗁 Azure Files Authentication

Azure Files supports multiple authentication approaches.

**Storage Account Key**

A storage account key can authorize access to an SMB share.

This method provides broad account-level access and requires careful credential management.

**Microsoft Entra Kerberos**

Supported SMB configurations can use Microsoft Entra-based Kerberos authentication.

**Active Directory Domain Services**

Azure Files supports identity-based SMB authentication using supported Active Directory configurations.

**Microsoft Entra Domain Services**

Supported Azure Files deployments can integrate with Microsoft Entra Domain Services for identity-based SMB authentication.

The available authentication options depend on the protocol, account configuration, and deployment environment.

# 🗁 Azure Files Permissions

Azure Files uses multiple permission layers.

**Share-level permissions**

Control which identities can access the file share.

**Directory and file permissions**

Control access to specific files and directories.

**NTFS permissions**

For supported SMB identity configurations, Windows-style access control lists can control permissions at the filesystem level.

A typical authorization evaluation involves both share-level authorization and file or directory permissions.

# 🗁 Azure File Sync

Azure File Sync connects on-premises Windows Server file servers with Azure Files.

It allows organizations to centralize file storage in Azure while maintaining local file server access.

Important capabilities include:

* Centralized cloud file storage.
* Multi-server synchronization.
* Cloud tiering.
* Local caching.
* Integration with existing Windows file servers.

```mermaid id="g6w2pq"
flowchart TB
    Azure["Azure File Share"]
    Sync["Azure File Sync"]
    Server1["Windows Server 1"]
    Server2["Windows Server 2"]
    Client1["Office Client 1"]
    Client2["Office Client 2"]

    Azure <--> Sync
    Sync <--> Server1
    Sync <--> Server2
    Client1 --> Server1
    Client2 --> Server2
```

Cloud tiering allows frequently accessed files to remain locally cached while less frequently accessed file content is retained in Azure.

# 🗁 Azure Files Snapshots

Azure Files supports share snapshots.

A snapshot captures the state of a file share at a particular point in time.

Snapshots can help recover accidentally modified or deleted files.

Create a snapshot:

```bash id="m4x9bv"
az storage share snapshot \
  --name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

List snapshots:

```bash id="k8q2pw"
az storage share list \
  --account-name "$STORAGE_ACCOUNT" \
  --include-snapshot \
  --auth-mode login \
  --output table
```

Snapshot availability, retention, and recovery behavior depend on the storage configuration and enabled data protection features.

# 🗁 Azure Files Backup

Azure Backup can protect Azure file shares using Recovery Services vaults.

Backup capabilities include:

* Scheduled backups.
* Retention policies.
* File-level recovery.
* Share-level recovery.
* Recovery from accidental deletion or modification.

Backup requirements should be designed around recovery point objectives and recovery time objectives.

# 🗁 Networking and Connectivity

Azure Files access depends on the selected protocol and networking configuration.

Common connectivity options include:

* Public storage endpoints.
* Storage firewall rules.
* Virtual network service endpoints where supported.
* Private endpoints.
* VPN connectivity.
* ExpressRoute connectivity.

SMB commonly uses TCP port 445.

NFS uses network ports and firewall configurations appropriate to the supported NFS deployment.

A private endpoint allows supported clients to access the file share through a private IP address.

```mermaid id="p3z8vc"
flowchart TB
    Client["Application or Client"]
    Network["Azure Virtual Network"]
    PrivateEndpoint["Private Endpoint"]
    Storage["Azure Storage Account"]
    Share["Azure File Share"]

    Client --> Network
    Network --> PrivateEndpoint
    PrivateEndpoint --> Storage
    Storage --> Share
```

Private DNS configuration is important when using private endpoints.

# 🗁 Monitoring Azure Files

Azure Files integrates with Azure Monitor.

Useful monitoring metrics include:

* Availability.
* Transactions.
* Ingress.
* Egress.
* File share capacity.
* Success server latency.
* Success end-to-end latency.
* Share usage.

Monitoring helps identify:

* Capacity growth.
* Increased file access latency.
* Network connectivity issues.
* Authentication failures.
* Unusual storage activity.
* Performance bottlenecks.

# 🗁 Azure Files vs Blob Storage

Azure Files and Blob Storage serve different storage requirements.

| Feature | Azure Files | Blob Storage |
|---|---|---|
| Storage model | File storage | Object storage |
| Organization | Files and directories | Containers and blobs |
| Access | SMB and NFS | HTTP and HTTPS APIs |
| Common use | Shared filesystem | Unstructured object storage |
| Network drive mounting | Supported | Not directly as a native file share |
| Typical workload | Shared documents and application files | Images, videos, backups |
| Filesystem semantics | File-share semantics | Object operations |

Choose Azure Files when applications need a shared filesystem. Choose Blob Storage when applications primarily need scalable object storage.

# 🗁 Security Best Practices

* Prefer identity-based authentication when supported.
* Protect storage account keys.
* Use private endpoints when private access is required.
* Configure storage firewall rules.
* Apply least-privilege share permissions.
* Configure directory and file permissions appropriately.
* Use encrypted network connections.
* Enable backup and recovery protection.
* Monitor access and performance metrics.
* Avoid embedding credentials in scripts.
* Review share-level access regularly.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| SMB mount fails | TCP port 445 blocked | Test network connectivity |
| Authentication fails | Incorrect key or identity configuration | Verify authentication settings |
| Access denied | Missing share or file permissions | Review authorization |
| File upload fails | Share capacity or permission issue | Inspect quota and access |
| Linux mount fails | Incorrect CIFS options | Review mount configuration |
| NFS access fails | Network or security configuration | Inspect NFS connectivity |
| Slow file operations | Network latency or performance tier | Review metrics and workload |
| File recovery fails | Snapshot or backup retention issue | Inspect recovery configuration |

Test SMB connectivity from Windows:

```powershell id="v9m4ct"
Test-NetConnection `
    -ComputerName mystorageaccount.file.core.windows.net `
    -Port 445
```

Inspect file shares:

```bash id="c5x8kw"
az storage share list \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login \
  --output table
```

# 🗁 Practical Lab

**Objective:** Create an Azure File Share, create directories, upload and download files, and inspect the share.

**Step 1: Configure variables**

```bash id="x6p2mq"
RESOURCE_GROUP="rg-storage-lab"
STORAGE_ACCOUNT="mystorageaccount12345"
SHARE_NAME="practicefiles"
```

**Step 2: Create a file share**

```bash id="b3v8kn"
az storage share create \
  --name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

**Step 3: Create a local test file**

```bash id="k7m1qd"
echo "Azure Files Practice" > sample.txt
```

**Step 4: Upload the file**

```bash id="p5x9wr"
az storage file upload \
  --share-name "$SHARE_NAME" \
  --source ./sample.txt \
  --path sample.txt \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

**Step 5: Create a directory**

```bash id="t2q6mv"
az storage directory create \
  --name documents \
  --share-name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

**Step 6: List files**

```bash id="h8w4cz"
az storage file list \
  --share-name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login \
  --output table
```

**Step 7: Download the file**

```bash id="r1n7kp"
az storage file download \
  --share-name "$SHARE_NAME" \
  --path sample.txt \
  --dest ./downloaded-sample.txt \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

**Step 8: Create a share snapshot**

```bash id="m9c3vx"
az storage share snapshot \
  --name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

**Step 9: Clean up the lab share**

```bash id="w4q8jd"
az storage share delete \
  --name "$SHARE_NAME" \
  --account-name "$STORAGE_ACCOUNT" \
  --auth-mode login
```

# 🗁 Knowledge Check

1. What is Azure Files?
2. What is the difference between SMB and NFS?
3. How does Azure Files differ from Blob Storage?
4. What is a file share?
5. How can a Windows client mount an Azure file share?
6. What is the purpose of Azure File Sync?
7. How does cloud tiering work?
8. What is the purpose of an Azure Files snapshot?
9. Why is TCP port 445 important for SMB connectivity?
10. How do share-level permissions differ from file-level permissions?
11. What is the purpose of a private endpoint?
12. When should Azure Files be selected instead of Blob Storage?

# 🗁 Official Documentation

* [Introduction to Azure Files](https://learn.microsoft.com/azure/storage/files/storage-files-introduction)
* [Create an Azure File Share](https://learn.microsoft.com/azure/storage/files/storage-how-to-create-file-share)
* [Mount Azure Files on Windows](https://learn.microsoft.com/azure/storage/files/storage-how-to-use-files-windows)
* [Mount Azure Files on Linux](https://learn.microsoft.com/azure/storage/files/storage-how-to-use-files-linux)
* [Azure Files Identity-Based Authentication](https://learn.microsoft.com/azure/storage/files/storage-files-active-directory-overview)
* [Azure File Sync](https://learn.microsoft.com/azure/storage/file-sync/file-sync-introduction)
* [Azure Files Snapshots](https://learn.microsoft.com/azure/storage/files/storage-snapshots-files)
* [Backup Azure File Shares](https://learn.microsoft.com/azure/backup/azure-file-share-backup-overview)
* [Azure Files Networking](https://learn.microsoft.com/azure/storage/files/storage-files-networking-overview)
* [Monitor Azure Files](https://learn.microsoft.com/azure/storage/files/storage-files-monitoring)
