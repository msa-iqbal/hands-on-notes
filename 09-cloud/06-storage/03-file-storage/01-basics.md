# Cloud File Storage Basics

Cloud file storage provides shared storage through a hierarchical filesystem structure consisting of directories, subdirectories, and files.

Unlike block storage, which exposes virtual disks, file storage exposes files and directories through a filesystem interface.

Multiple clients can access the same shared filesystem, subject to its access controls and supported concurrency model.

Cloud file storage is commonly used for:

* Shared application files.
* User-uploaded documents.
* Shared media libraries.
* Content management systems.
* Enterprise file sharing.
* Application configuration files.
* Shared development environments.
* Containerized application storage.
* Home directories and user profiles.

For example, multiple application servers can access a shared directory containing uploaded documents without maintaining separate copies on each server.

# 🗁 What Is File Storage?

File storage organizes data into files and directories.

Each file has a name, content, metadata, and a location within the directory hierarchy.

Example:

```text
shared-storage/
    |
    ├── applications/
    │     ├── api/
    │     └── web/
    |
    ├── uploads/
    │     ├── images/
    │     ├── documents/
    │     └── videos/
    |
    ├── backups/
    |
    └── shared-config/
```

Applications access files using filesystem operations such as:

* Create.
* Read.
* Write.
* Rename.
* Delete.
* List directories.
* Change permissions.

The cloud provider manages the underlying storage infrastructure and makes the filesystem available through supported protocols or services.

# 🗁 File Storage Architecture

A typical cloud file storage architecture contains:

* **File share:** The logical shared storage resource.
* **Filesystem:** The structure that organizes files and directories.
* **Storage server:** The service responsible for handling filesystem operations.
* **Client:** A virtual machine, container, or application accessing the share.
* **Mount point:** The local directory where the shared filesystem is attached.
* **Access control:** Permissions that determine who can access files and directories.

```mermaid
flowchart TD
    A[Cloud File Storage Service] --> B[Shared Filesystem]
    B --> C[Directory Structure]
    C --> D[Files and Metadata]

    E[Application Server A] --> F[Filesystem Client]
    G[Application Server B] --> H[Filesystem Client]
    I[Application Server C] --> J[Filesystem Client]

    F --> B
    H --> B
    J --> B
```

Multiple clients can access the same shared filesystem, depending on the service's supported attachment and concurrency capabilities.

# 🗁 How File Storage Works

A client accesses a shared filesystem through a supported network protocol.

The client sends filesystem operations to the storage service, which processes the request and returns the result.

For example, an application may request:

```text
/open /shared/uploads/report.pdf
/read /shared/uploads/report.pdf
/write /shared/uploads/report.pdf
/close /shared/uploads/report.pdf
```

The actual operations are performed through filesystem interfaces and network protocols rather than these illustrative commands.

A simplified request flow:

```mermaid
sequenceDiagram
    participant A as Application
    participant C as Filesystem Client
    participant S as Cloud File Storage
    participant D as Stored Data

    A->>C: Open file
    C->>S: Send filesystem request
    S->>D: Read file data
    D-->>S: Return file data
    S-->>C: Return response
    C-->>A: Provide file content
```

The application generally interacts with a mounted filesystem instead of implementing the storage protocol itself.

# 🗁 File Storage vs Block Storage vs Object Storage

Cloud storage services commonly provide three major storage models.

| Characteristic | File Storage | Block Storage | Object Storage |
|---|---|---|---|
| Data organization | Files and directories | Blocks | Objects |
| Access model | Filesystem | Block device | API |
| Hierarchy | Directory-based | Not inherently hierarchical | Usually flat namespace with keys |
| Common protocols | NFS, SMB | iSCSI, NVMe, virtual disk interfaces | HTTP-based APIs |
| Typical access | Shared file operations | Operating-system disk operations | Object requests |
| Sharing | Designed for shared access | Provider and configuration dependent | API-based access |
| Common workloads | Shared files | Databases and virtual machine disks | Media and backups |

### 🖆 File Storage

File storage is appropriate when applications need a shared filesystem interface.

Example:

```text
/shared/uploads/user-101/profile.jpg
```

### 🖆 Block Storage

Block storage provides a virtual disk that the operating system can partition and format.

Example:

```text
/dev/sdb1
```

### 🖆 Object Storage

Object storage stores data as objects identified by keys within a bucket or container.

Example:

```text
bucket: application-assets
key: uploads/user-101/profile.jpg
```

Object keys may contain slash characters that resemble directory paths, but object storage does not necessarily provide traditional filesystem directory semantics.

# 🗁 Network File System

Network File System (NFS) is a protocol used to access files over a network.

It is commonly used in Linux and Unix-like environments.

NFS allows clients to mount a remote filesystem and access it through normal directory and file operations.

Example:

```text
NFS Server:
    10.0.1.20:/exports/shared

Client Mount Point:
    /mnt/shared
```

Common NFS versions include:

* NFSv3.
* NFSv4.
* NFSv4.1.
* NFSv4.2.

The supported versions depend on the storage service and client operating system.

### 🖆 NFS Characteristics

* Common in Linux and Unix environments.
* Supports remote filesystem access.
* Provides shared directory structures.
* Uses network communication between clients and servers.
* Supports different authentication and security configurations depending on the version and deployment.
* Can support multiple clients accessing shared files.

### 🖆 NFS Use Cases

* Linux application servers.
* Shared application directories.
* Web server content.
* Container persistent storage.
* Shared development environments.
* Enterprise Linux workloads.

# 🗁 Server Message Block

Server Message Block (SMB) is a network protocol commonly used for file and printer sharing.

It is widely used in Windows environments.

SMB allows clients to access remote files and directories through network shares.

Example:

```text
\\fileserver\shared
```

A client can connect to this share and access its contents using normal file operations.

### 🖆 SMB Characteristics

* Common in Windows environments.
* Supports network file sharing.
* Provides authentication and access control mechanisms.
* Supports file and directory operations.
* Supports file locking and sharing modes.
* Modern SMB versions provide security and performance improvements.

### 🖆 SMB Use Cases

* Windows file servers.
* Enterprise shared folders.
* Departmental document storage.
* User home directories.
* Shared application resources.
* Hybrid Windows environments.

# 🗁 NFS vs SMB

NFS and SMB are both network file-sharing protocols, but they are commonly used in different operating-system environments.

| Feature | NFS | SMB |
|---|---|---|
| Common environment | Linux and Unix | Windows |
| Access model | Network filesystem | Network file sharing |
| Typical path | `/mnt/shared` | `\\server\share` |
| Authentication | Depends on version and configuration | Commonly integrated with Windows authentication |
| File locking | Supported | Supported |
| Typical clients | Linux and Unix | Windows, Linux, macOS |
| Common use case | Shared Linux storage | Enterprise Windows file shares |

Both protocols can be used across different operating systems when supported by the server and client implementations.

The choice should be based on application requirements, identity integration, client compatibility, and operational constraints.

# 🗁 Shared File Systems

A shared file system allows multiple compute instances to access a common filesystem.

Example:

```text
                Shared File Storage
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Server A     Server B     Server C
          |            |            |
          +------------+------------+
                       |
                Shared Directories
```

A shared filesystem is useful when multiple application instances need access to the same files.

### 🖆 Example: Multiple Web Servers

Consider a web application running on three virtual machines.

Each server handles incoming requests, but all servers need access to user-uploaded files.

Without shared storage:

```text
Server A:
    /uploads/image.jpg

Server B:
    /uploads/image.jpg

Server C:
    /uploads/image.jpg
```

Each server may have a different copy of the file, creating synchronization problems.

With shared storage:

```text
             Shared File System
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
     Server A    Server B    Server C
        |           |           |
        +-----------+-----------+
                    |
              /uploads/
                    |
                image.jpg
```

All application servers access the same shared file.

This simplifies file distribution and supports horizontally scaled application architectures.

# 🗁 File Sharing and Concurrency

When multiple clients access the same filesystem, concurrent operations must be handled correctly.

Important concepts include:

### 🖆 File Locking

File locking coordinates access to files when multiple processes or clients may modify the same data.

Common locking models include:

* Shared locks.
* Exclusive locks.
* Advisory locks.
* Mandatory locks, where supported.

The exact behavior depends on the filesystem, protocol, and client implementation.

### 🖆 Concurrent Writes

Concurrent writes can cause conflicts when multiple clients modify the same file.

For example:

```text
Client A:
    Read report.txt
    Modify report.txt

Client B:
    Read report.txt
    Modify report.txt
```

If both clients write without coordination, one client's changes may overwrite the other's changes.

Applications should use suitable locking, atomic update patterns, or application-level coordination.

### 🖆 Consistency

Filesystem consistency describes how clients observe changes made by other clients.

The visibility of changes may depend on:

* Protocol version.
* Client caching.
* Server behavior.
* Filesystem implementation.
* Application access patterns.

Do not assume that every shared filesystem provides identical consistency semantics.

# 🗁 File Storage Performance

File storage performance depends on multiple factors.

Important metrics include:

### 🖆 Throughput

Throughput measures the amount of data transferred per second.

It is important for large file transfers and sequential workloads.

### 🖆 IOPS

IOPS measures the number of input/output operations completed per second.

It is important for workloads that perform many small file operations.

### 🖆 Latency

Latency measures the time required to complete a storage operation.

It affects application responsiveness.

### 🖆 Metadata Operations

Filesystem workloads frequently perform operations that do not transfer large amounts of file content.

Examples:

* Opening files.
* Listing directories.
* Checking permissions.
* Looking up file attributes.
* Renaming files.
* Creating directories.

A workload can experience poor performance due to metadata operation limits even when data throughput appears sufficient.

### 🖆 Network Performance

Because cloud file storage is accessed over a network, performance also depends on:

* Network bandwidth.
* Network latency.
* Client configuration.
* Storage service limits.
* Number of concurrent clients.
* File size and access pattern.
* Regional placement.

# 🗁 File Storage Use Cases

### 🖆 Shared Application Storage

Multiple application servers can access common application files.

Examples:

* User uploads.
* Shared documents.
* Application-generated reports.
* Common configuration files.

### 🖆 Content Management Systems

Content management platforms often need shared access to:

* Images.
* Documents.
* Media files.
* Theme assets.
* Generated content.

### 🖆 Enterprise File Sharing

Organizations use shared filesystems for:

* Department documents.
* Project folders.
* User home directories.
* Shared business resources.

### 🖆 Containerized Applications

Containers can use shared filesystems through supported container storage integrations.

Examples:

* Kubernetes persistent volumes.
* Shared application uploads.
* Shared content directories.
* Application-generated reports.

### 🖆 Development Environments

Development teams may use shared filesystems for:

* Shared build artifacts.
* Development resources.
* Team collaboration.
* Test data.

### 🖆 Data Processing

Some data processing systems need multiple workers to access the same directory structure.

File storage can provide a common filesystem for these workloads when its performance and concurrency characteristics are appropriate.

# 🗁 Cloud File Storage Services

Major cloud providers offer managed file storage services.

### 🖆 Amazon Web Services

Amazon Elastic File System (EFS) provides managed shared file storage for supported workloads.

Common characteristics:

* NFS-based access.
* Shared filesystem access.
* Elastic storage capacity.
* Integration with Amazon EC2.
* Integration with supported container platforms.
* Encryption options.
* Performance and lifecycle configurations.

Example mount command using the EFS mount helper:

```bash
sudo mount -t efs fs-12345678:/ /mnt/efs
```

The EFS mount helper must be installed and configured.

The filesystem, network access, mount targets, and security group rules must also be configured correctly.

Official documentation:

<https://docs.aws.amazon.com/efs/>

### 🖆 Microsoft Azure

Azure Files provides managed file shares accessible through supported protocols.

Common characteristics:

* SMB file shares.
* NFS file shares for supported configurations.
* Windows and Linux client support.
* Integration with Azure virtual machines.
* Storage account-based management.
* Identity and access control options.

Example SMB share path:

```text
\\storageaccount.file.core.windows.net\shared
```

Example Linux CIFS mount:

```bash
sudo mount -t cifs \
  //storageaccount.file.core.windows.net/shared \
  /mnt/azure-files \
  -o vers=3.1.1,username=storageaccount
```

Authentication options and required mount parameters depend on the Azure Files configuration.

Do not place storage account keys directly into scripts or shell history in production environments.

Official documentation:

<https://learn.microsoft.com/azure/storage/files/>

### 🖆 Google Cloud Platform

Google Cloud Filestore provides managed file storage for workloads requiring shared filesystem access.

Common characteristics:

* NFS-based access.
* Managed filesystem infrastructure.
* Integration with Compute Engine.
* Support for appropriate container and Kubernetes workloads.
* Performance tiers and capacity options.

Example Linux mount:

```bash
sudo mount -t nfs \
  -o vers=3 \
  10.0.0.10:/vol1 \
  /mnt/filestore
```

The IP address and export path must match the actual Filestore instance configuration.

Network connectivity and firewall rules must permit the required NFS traffic.

Official documentation:

<https://cloud.google.com/filestore/docs>

# 🗁 File Storage Security

Shared filesystems can contain sensitive business and application data.

Security controls should protect both network access and stored content.

### 🖆 Authentication

Authentication determines which users, systems, or workloads can connect to the filesystem.

Depending on the service, authentication may use:

* Operating-system identities.
* Active Directory integration.
* Kerberos.
* Cloud IAM.
* Service-specific credentials.
* Network-based access restrictions.

### 🖆 Authorization

Authorization determines which operations an authenticated client can perform.

Common permissions include:

* Read.
* Write.
* Execute.
* Create files.
* Delete files.
* Modify attributes.
* Change permissions.

### 🖆 Network Security

Restrict filesystem access to trusted networks and authorized clients.

Use:

* Private network connectivity.
* Security groups or firewall rules.
* Network segmentation.
* Private endpoints where supported.
* Appropriate protocol ports.
* Encryption in transit where supported.

### 🖆 Encryption at Rest

Encryption at rest protects stored data.

Cloud file storage services commonly support provider-managed encryption and may offer customer-managed encryption keys.

### 🖆 Encryption in Transit

Encryption in transit protects data exchanged between clients and the storage service.

Use supported secure protocol configurations and avoid exposing file-sharing services unnecessarily.

# 🗁 File Storage Limitations

File storage is useful for shared filesystem workloads, but it is not ideal for every application.

### 🖆 Network Dependency

Accessing remote files requires network connectivity.

Network problems can affect application availability and performance.

### 🖆 Latency

Remote filesystem operations may have higher latency than local disk operations.

Applications performing many small synchronous operations may be especially sensitive.

### 🖆 Concurrency Challenges

Multiple clients modifying the same files can create conflicts.

Applications must use suitable coordination mechanisms.

### 🖆 Service Limits

Managed file services may impose limits on:

* Maximum capacity.
* Throughput.
* IOPS.
* Number of clients.
* File size.
* File count.
* Metadata operations.
* Network connections.

Check the selected service's current limits before designing a production architecture.

### 🖆 Cost

Cloud file storage costs may include:

* Provisioned capacity.
* Stored data.
* Performance configuration.
* Network transfer.
* Backup and snapshot storage.
* Additional service features.

# 🗁 File Storage Design Best Practices

* Select NFS or SMB according to client and application requirements.
* Use private network connectivity.
* Apply least-privilege access controls.
* Enable encryption at rest and in transit where supported.
* Monitor throughput, IOPS, latency, and metadata operations.
* Understand filesystem consistency and locking behavior.
* Avoid uncontrolled concurrent writes.
* Design for network interruptions.
* Keep applications resilient to temporary storage unavailability.
* Separate workloads when isolation is necessary.
* Use snapshots and backups for important data.
* Test restoration procedures.
* Review service limits and pricing.
* Document mount points, exports, shares, and access permissions.

# 🗁 Practical Lab: Mount a Shared NFS Filesystem

### 🖆 Lab Objective

Understand how a Linux client connects to a remote NFS filesystem and accesses shared files.

### 🖆 Requirements

* Two Linux virtual machines or a Linux VM and a compatible NFS server.
* Private network connectivity.
* Administrative access.
* An NFS server with an exported directory.

### 🖆 Step 1: Prepare the NFS Server

Install the NFS server package on a Debian or Ubuntu server:

```bash
sudo apt update
sudo apt install nfs-kernel-server
```

Create a shared directory:

```bash
sudo mkdir -p /srv/nfs/shared
```

Create a test file:

```bash
echo "Shared cloud file storage" | \
  sudo tee /srv/nfs/shared/hello.txt
```

### 🖆 Step 2: Configure the NFS Export

Edit the exports configuration:

```bash
sudo nano /etc/exports
```

Add an export entry using the actual private subnet:

```text
/srv/nfs/shared 10.0.1.0/24(rw,sync,no_subtree_check)
```

This example allows clients from the specified subnet to access the export with read-write permissions.

Restrict the subnet to the smallest trusted network range required.

Apply the export configuration:

```bash
sudo exportfs -ra
```

Verify exported directories:

```bash
sudo exportfs -v
```

### 🖆 Step 3: Configure Network Access

Allow the required NFS traffic between the client and server.

For NFSv4, TCP port 2049 is commonly used.

Configure cloud firewall rules or security groups to allow access only from authorized clients.

### 🖆 Step 4: Install the NFS Client

On the client machine:

```bash
sudo apt update
sudo apt install nfs-common
```

### 🖆 Step 5: Create a Mount Point

```bash
sudo mkdir -p /mnt/shared
```

### 🖆 Step 6: Mount the Shared Filesystem

Replace the example server IP address with the actual NFS server address.

```bash
sudo mount -t nfs \
  10.0.1.20:/srv/nfs/shared \
  /mnt/shared
```

### 🖆 Step 7: Verify the Mount

```bash
findmnt /mnt/shared
```

```bash
df -h /mnt/shared
```

### 🖆 Step 8: Read the Shared File

```bash
cat /mnt/shared/hello.txt
```

Expected output:

```text
Shared cloud file storage
```

### 🖆 Step 9: Create a File from the Client

```bash
echo "Created from NFS client" | \
  sudo tee /mnt/shared/client-file.txt
```

Verify the file on the NFS server:

```bash
cat /srv/nfs/shared/client-file.txt
```

The file should be visible through the server's shared directory.

### 🖆 Step 10: Configure Persistent Mounting

On the client, edit `/etc/fstab`:

```bash
sudo nano /etc/fstab
```

Add:

```text
10.0.1.20:/srv/nfs/shared /mnt/shared nfs defaults,_netdev,nofail 0 0
```

Validate the configuration:

```bash
sudo mount -a
```

### 🖆 Step 11: Clean Up

Unmount the shared filesystem:

```bash
sudo umount /mnt/shared
```

Remove the persistent mount entry if the lab is no longer required.

On the server, remove the export configuration and stop the NFS service if appropriate.

# 🗁 Knowledge Check

1. What is cloud file storage?
2. How does file storage differ from block storage?
3. How does file storage differ from object storage?
4. What is the purpose of a shared filesystem?
5. What is NFS commonly used for?
6. What is SMB commonly used for?
7. Why can multiple clients accessing the same file create concurrency problems?
8. What is file locking?
9. Which performance metrics are important for shared file storage?
10. Why should file storage usually be accessed through private network connectivity?
11. What is the difference between authentication and authorization?
12. Why should a production application have a recovery strategy for shared file storage?

# 🗁 Summary

Cloud file storage provides shared filesystem access through network-based storage services.

Important concepts include:

* Files, directories, and filesystem architecture.
* Network filesystem access.
* NFS and SMB protocols.
* Shared filesystem architecture.
* File locking and concurrent access.
* Throughput, IOPS, latency, and metadata performance.
* AWS EFS, Azure Files, and Google Cloud Filestore.
* Authentication, authorization, and encryption.
* Backup, recovery, and operational design.

File storage is especially useful when multiple applications or compute instances need access to the same files through a familiar filesystem interface.
