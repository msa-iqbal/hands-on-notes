# Shared File Systems

A shared file system allows multiple compute instances, containers, or applications to access the same file hierarchy over a network.

Unlike local file systems, where files are primarily available to the machine that owns the disk, a shared file system provides centralized storage that multiple clients can mount simultaneously.

Shared file systems are commonly used for:

* Applications running across multiple virtual machines.
* Kubernetes workloads requiring shared persistent storage.
* Centralized user home directories.
* Content management systems.
* Shared application uploads and media assets.
* Enterprise file services.
* Development environments and collaborative workloads.

The main objective is to make files available across multiple systems without manually copying data between them.

# 🗁 Shared File System Architecture

A typical shared file system consists of storage infrastructure, a network, and multiple clients.

### 🖆 Architecture Components

* **File server:** Provides file-system operations and manages access to shared data.
* **Storage backend:** Stores directories, files, metadata, and permissions.
* **Network:** Connects clients to the file service.
* **Client:** A virtual machine, container, or physical server that mounts the shared file system.
* **File protocol:** Defines how clients communicate with the file service.

### 🖆 Architecture Diagram

```mermaid
flowchart TB
    subgraph Clients["Compute Clients"]
        VM1["Virtual Machine 1"]
        VM2["Virtual Machine 2"]
        VM3["Virtual Machine 3"]
        K8S["Kubernetes Workload"]
    end

    Network["Private Network"]

    subgraph Service["Shared File Storage"]
        FS["Managed File System"]
        Metadata["File Metadata"]
        Data["File Data"]
    end

    VM1 --> Network
    VM2 --> Network
    VM3 --> Network
    K8S --> Network

    Network --> FS
    FS --> Metadata
    FS --> Data
```

All clients access the same logical file system through the network.

# 🗁 Shared File System Protocols

Network file systems use standardized protocols to provide remote file access.

### 🖆 NFS

Network File System (NFS) is commonly used in Linux and Unix environments.

NFS allows clients to mount remote directories and interact with them as if they were local directories.

Common characteristics:

* Widely supported on Linux and Unix.
* Suitable for shared application data.
* Supports file and directory operations.
* Supports multiple concurrent clients.
* Commonly uses TCP port `2049` for NFSv4.
* Supports different authentication and security configurations depending on the version and implementation.

NFS is frequently used with cloud-based Linux workloads.

### 🖆 SMB

Server Message Block (SMB) is commonly used in Windows environments.

It provides network-based file and printer sharing.

Common characteristics:

* Native integration with Windows.
* Supports shared folders and network drives.
* Supports authentication through Windows-compatible identity systems.
* Supports access control lists.
* Can be accessed from Linux and macOS clients.
* Commonly uses TCP port `445`.

SMB is particularly useful for enterprise file-sharing environments.

### 🖆 NFS vs SMB

| Feature | NFS | SMB |
|---|---|---|
| Common environments | Linux and Unix | Windows |
| Primary purpose | Network file access | File and resource sharing |
| Common port | TCP 2049 for NFSv4 | TCP 445 |
| Authentication | Depends on version and configuration | Supports Windows-oriented authentication |
| Permissions | Unix-style permissions and supported ACLs | Windows-style ACLs and permissions |
| Common use cases | Linux application workloads | Enterprise file shares |

The protocol should be selected according to client operating systems, identity requirements, application compatibility, and operational needs.

# 🗁 Concurrent File Access

One of the most important characteristics of shared file systems is concurrent access.

Multiple clients can read and write files within the same shared directory.

However, concurrent access introduces challenges.

### 🖆 Concurrent Reads

Multiple clients can generally read the same file simultaneously.

For example:

* Application server A reads `config.json`.
* Application server B reads `config.json`.
* Application server C reads `config.json`.

Read operations do not necessarily conflict when the file is not being modified.

### 🖆 Concurrent Writes

Concurrent writes require more careful handling.

Consider two application servers modifying the same file:

```mermaid
sequenceDiagram
    participant A as Client A
    participant FS as Shared File System
    participant B as Client B

    A->>FS: Read report.txt
    B->>FS: Read report.txt
    A->>A: Modify content
    B->>B: Modify content
    A->>FS: Write updated content
    B->>FS: Write updated content
```

Depending on the application, protocol, and locking behavior, the second write might overwrite changes made by the first client.

This is a lost-update problem.

Applications should use appropriate coordination mechanisms rather than assuming that shared storage automatically makes concurrent updates safe.

### 🖆 File Locking

File locking coordinates access to shared files.

Common locking approaches include:

* Shared locks for compatible concurrent reads.
* Exclusive locks for controlled writes.
* Advisory locks, where applications cooperate with locking rules.
* Mandatory locking, where supported and enforced by the operating system or file service.

Applications must understand the locking semantics of their chosen file system.

For example, a database should not be placed on a shared file system unless the database vendor explicitly supports that storage configuration and its locking semantics.

# 🗁 Distributed File System Considerations

A cloud shared file system is a distributed service. Its behavior can differ from a local disk.

### 🖆 Consistency

Consistency describes how file updates become visible to other clients.

Important considerations include:

* When another client observes a completed write.
* How clients cache file attributes and file contents.
* How concurrent operations are ordered.
* How metadata changes propagate.
* Whether the service guarantees particular visibility semantics.

Do not assume that every managed file service implements identical consistency behavior.

Review the provider's documentation and test application behavior under concurrent access.

### 🖆 Caching

Clients may cache file data and metadata to improve performance.

Caching can reduce network traffic and improve response times, but it can also affect how quickly updates become visible to other clients.

Applications should account for:

* Attribute caching.
* Data caching.
* Cache invalidation.
* File close and reopen behavior.
* Protocol-specific consistency behavior.

### 🖆 Availability

Shared file systems can become critical infrastructure because multiple applications depend on the same storage service.

Evaluate:

* Service availability guarantees.
* Redundancy across infrastructure components.
* Regional availability.
* Maintenance behavior.
* Recovery procedures.
* Client reconnection behavior.

A highly available file service does not automatically make the application highly available. Applications must also tolerate network interruptions and storage disconnections.

# 🗁 Managed Cloud File Storage Services

Major cloud providers offer managed file storage services.

### 🖆 AWS Elastic File System

Amazon Elastic File System (EFS) provides managed network file storage for Linux workloads.

Key characteristics:

* NFS-based access.
* Elastic storage capacity.
* Shared access from multiple compute instances.
* Integration with Amazon EC2.
* Integration with container platforms.
* Regional file system configurations with mount targets in supported Availability Zones.
* Lifecycle management for supported storage classes.

Common use cases:

* Shared application directories.
* Web server content.
* Containerized applications.
* Development environments.
* Shared machine-learning data.

Example: create an EFS file system using AWS CLI:

```bash
aws efs create-file-system \
  --creation-token app-shared-storage \
  --performance-mode generalPurpose \
  --encrypted
```

Inspect file systems:

```bash
aws efs describe-file-systems
```

Create a mount target in a subnet:

```bash
aws efs create-mount-target \
  --file-system-id fs-12345678 \
  --subnet-id subnet-12345678 \
  --security-groups sg-12345678
```

The security group must permit the required NFS traffic from authorized clients.

Example Linux mount:

```bash
sudo mkdir -p /mnt/shared

sudo mount -t nfs4 \
  -o nfsvers=4.1 \
  fs-12345678.efs.us-east-1.amazonaws.com:/ \
  /mnt/shared
```

The file system ID, region, DNS name, subnet, security group, and client configuration must match the actual deployment.

### 🖆 Azure Files

Azure Files provides fully managed file shares in Azure Storage accounts.

Key characteristics:

* SMB file shares.
* NFS support for supported configurations.
* Integration with Azure virtual machines.
* Support for Windows and Linux clients.
* Share-level configuration and access controls.
* Storage tiers and performance options.
* Integration with Azure backup and identity capabilities where supported.

Example: create a storage account:

```bash
az storage account create \
  --name mystorageaccount \
  --resource-group my-resource-group \
  --location eastus \
  --sku Standard_LRS \
  --kind StorageV2
```

Create an Azure file share:

```bash
az storage share create \
  --name sharedfiles \
  --account-name mystorageaccount
```

List shares:

```bash
az storage share list \
  --account-name mystorageaccount \
  --output table
```

Azure Files can be mounted by multiple clients, subject to protocol compatibility, networking, authentication, and permission configuration.

### 🖆 Google Cloud Filestore

Google Cloud Filestore provides managed NFS file storage.

Key characteristics:

* Managed NFS service.
* Shared access from Compute Engine instances.
* Support for Kubernetes workloads through compatible integrations.
* Configurable capacity and performance tiers.
* Network-based access through a VPC.
* Managed infrastructure and availability options.

Example: create a Filestore instance:

```bash
gcloud filestore instances create shared-files \
  --zone=us-central1-a \
  --tier=BASIC_HDD \
  --file-share=name="vol1",capacity=1TiB \
  --network=name="default"
```

Inspect instances:

```bash
gcloud filestore instances list \
  --location=us-central1
```

Mount the file share on a Linux client:

```bash
sudo mkdir -p /mnt/shared

sudo mount -t nfs \
  -o vers=3 \
  10.0.0.10:/vol1 \
  /mnt/shared
```

Use the actual Filestore IP address, export path, supported protocol version, and network configuration.

# 🗁 Shared File Systems in Kubernetes

Kubernetes applications sometimes need multiple pods to access the same persistent files.

Shared file storage can provide this capability.

### 🖆 Persistent Volumes

A PersistentVolume (PV) represents storage available to the Kubernetes cluster.

A PersistentVolumeClaim (PVC) requests storage for a workload.

A storage driver connects Kubernetes to the underlying storage service.

### 🖆 ReadWriteMany

The `ReadWriteMany` access mode allows a volume to be mounted as read-write by multiple nodes, when supported by the storage implementation.

It is commonly required for shared file storage.

Example PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-files
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: shared-file-storage
  resources:
    requests:
      storage: 100Gi
```

The `shared-file-storage` StorageClass must exist and use a compatible storage driver that supports the requested access mode.

Example Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: file-consumers
spec:
  replicas: 3
  selector:
    matchLabels:
      app: file-consumers
  template:
    metadata:
      labels:
        app: file-consumers
    spec:
      containers:
        - name: application
          image: nginx:stable
          volumeMounts:
            - name: shared-data
              mountPath: /usr/share/nginx/html/shared
      volumes:
        - name: shared-data
          persistentVolumeClaim:
            claimName: shared-files
```

This example demonstrates mounting a shared claim into multiple replicas. The actual StorageClass and CSI driver must support the required topology and multi-node access.

### 🖆 Kubernetes Access Modes

| Access mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Read-write mounting from one node at a time |
| ReadOnlyMany (ROX) | Read-only mounting from multiple nodes |
| ReadWriteMany (RWX) | Read-write mounting from multiple nodes |
| ReadWriteOncePod (RWOP) | Read-write mounting by one pod, subject to CSI support |

Access modes describe Kubernetes volume mounting capabilities. They do not independently guarantee application-level locking or safe concurrent writes.

# 🗁 Security for Shared File Systems

Shared storage creates a common access point for multiple workloads. Incorrect permissions can expose data across applications.

### 🖆 Network Security

Restrict access to trusted networks and authorized clients.

Recommended practices:

* Use private network connectivity.
* Avoid unnecessary public exposure.
* Restrict NFS and SMB ports.
* Apply security groups, firewalls, and network policies where appropriate.
* Limit access to approved subnets and workloads.
* Monitor unusual connection patterns.

### 🖆 Identity and Permissions

Use appropriate identity and permission controls.

For Linux NFS environments, understand:

* User IDs (UIDs).
* Group IDs (GIDs).
* File ownership.
* POSIX permissions.
* Root squashing.
* NFS security flavors.

For SMB environments, understand:

* User authentication.
* Share permissions.
* File-system ACLs.
* Directory-level permissions.
* Identity integration.

Avoid granting broad access to all clients simply because they share the same network.

### 🖆 Encryption

Protect data both in transit and at rest.

* Use provider-supported encryption at rest.
* Use secure protocol configurations.
* Enable encryption in transit where supported.
* Protect credentials and access keys.
* Review encryption and key-management requirements.

### 🖆 Isolation

Separate data belonging to different applications or security boundaries.

Possible approaches include:

* Separate file systems.
* Separate shares or exports.
* Dedicated directories with restrictive permissions.
* Separate network segments.
* Application-specific identities.

# 🗁 Performance Considerations

Shared file system performance depends on the storage service, network, protocol, workload, and client configuration.

### 🖆 Throughput

Throughput measures how much data can be transferred per unit of time.

A workload that transfers large files may be throughput-sensitive.

### 🖆 IOPS

Input/output operations per second measure the number of storage operations performed each second.

Workloads with many small file operations may be IOPS-sensitive.

### 🖆 Latency

Latency measures the time required for an operation to complete.

Network file storage introduces network communication that local storage does not require.

Applications with latency-sensitive workloads should be tested under realistic conditions.

### 🖆 Metadata Operations

File systems perform operations beyond reading and writing file contents.

Examples include:

* Creating files.
* Opening files.
* Closing files.
* Listing directories.
* Checking permissions.
* Reading attributes.
* Renaming files.
* Deleting files.

Applications that create or inspect very large numbers of small files may become limited by metadata operation performance.

### 🖆 Performance Optimization

* Choose a suitable service tier.
* Use the appropriate protocol version.
* Place compute clients near the storage service.
* Avoid unnecessary metadata operations.
* Reuse connections where appropriate.
* Tune application concurrency.
* Monitor throughput, latency, and operation rates.
* Benchmark with representative workloads.

# 🗁 Shared File System vs Object Storage vs Block Storage

These storage models solve different problems.

| Feature | Shared File Storage | Object Storage | Block Storage |
|---|---|---|---|
| Data organization | Files and directories | Objects and buckets | Blocks |
| Access model | Network file protocols | HTTP APIs and SDKs | Attached block devices |
| Shared access | Designed for multiple clients | Multiple clients through APIs | Depends on attachment and filesystem support |
| Typical use | Shared application files | Media, backups, documents | Databases and VM disks |
| Filesystem interface | Yes | No native POSIX file-system interface | Requires a file system or application-level block access |
| Common protocols | NFS, SMB | HTTPS | Block-device protocols |

Choose shared file storage when multiple systems need a common file hierarchy and file-based access semantics.

Choose object storage for durable, scalable object-based data access.

Choose block storage for workloads requiring a block device, such as supported databases and virtual machine disks.

# 🗁 Common Use Cases

### 🖆 Shared Web Application Uploads

Multiple web servers need access to uploaded files.

A shared file system allows each server to read the same content without synchronizing separate local directories.

### 🖆 Containerized Applications

Multiple Kubernetes pods need access to shared files.

A compatible CSI storage driver can provide a shared persistent volume.

### 🖆 Enterprise File Sharing

Employees and applications need centralized access to shared directories.

SMB-based services are often suitable for Windows-oriented environments.

### 🖆 Content Management Systems

Applications store uploaded documents, images, and other files in a shared location.

A shared file system can simplify access across application instances, although object storage may be more suitable for some architectures.

### 🖆 Machine Learning Workloads

Multiple compute nodes may need access to common datasets, model files, or checkpoints.

The storage service must be selected according to throughput, metadata performance, access patterns, and workload compatibility.

# 🗁 Common Problems and Troubleshooting

### 🖆 Mount Failure

Possible causes:

* Incorrect server address.
* Incorrect export or share path.
* Network connectivity problems.
* Firewall restrictions.
* Missing NFS or SMB client packages.
* Incorrect authentication.
* Unsupported protocol version.

Useful Linux commands:

```bash
showmount -e 10.0.0.10
```

```bash
mount -v -t nfs 10.0.0.10:/data /mnt/shared
```

```bash
dmesg | tail -50
```

`showmount` is not supported or useful for every NFS server configuration, particularly some NFSv4-only environments.

### 🖆 Permission Denied

Check:

* File ownership.
* UID and GID mappings.
* Directory permissions.
* Export policies.
* SMB share permissions.
* File ACLs.
* Authentication configuration.

Useful commands:

```bash
id
```

```bash
ls -ln /mnt/shared
```

```bash
namei -l /mnt/shared
```

### 🖆 Slow File Operations

Investigate:

* Network latency.
* Storage service performance limits.
* Client-side caching.
* Metadata operation volume.
* Concurrent workload activity.
* Protocol configuration.
* Network throughput.

### 🖆 Stale File Handles

A stale file handle can occur when a client references a file-system object that is no longer valid from the server's perspective.

Possible causes include:

* File-system changes.
* Export changes.
* Server-side file operations.
* Storage service events.

Investigate the client and server logs before attempting to remount or restart services.

### 🖆 Application Data Conflicts

Multiple clients may modify the same file.

Possible solutions:

* Implement application-level locking.
* Use atomic file replacement patterns.
* Avoid shared mutable files.
* Use a database for transactional records.
* Use a message queue or coordination service when appropriate.

# 🗁 Best Practices

* Select NFS or SMB according to application and operating system requirements.
* Confirm that the managed service supports the required access pattern.
* Use private networking.
* Restrict access through network and identity controls.
* Apply least-privilege file permissions.
* Understand locking and consistency semantics.
* Avoid using shared file storage as a substitute for a transactional database.
* Monitor throughput, latency, and metadata operations.
* Test concurrent access before production deployment.
* Design applications to handle temporary network interruptions.
* Use backups and recovery procedures appropriate to the data.
* Separate workloads with different security and performance requirements.
* Validate Kubernetes CSI driver capabilities before using RWX volumes.

# 🗁 Practical Lab: Build and Test an NFS Shared File System

This lab creates a basic NFS server and connects two Linux clients.

The commands assume Debian or Ubuntu-based Linux systems and require appropriate administrative privileges.

### 🖆 Lab Architecture

```mermaid
flowchart LR
    Client1["Linux Client 1"]
    Client2["Linux Client 2"]
    Network["Private Network"]
    Server["NFS Server"]
    Storage["/srv/shared"]

    Client1 --> Network
    Client2 --> Network
    Network --> Server
    Server --> Storage
```

### 🖆 Step 1: Install NFS Server

On the server:

```bash
sudo apt update

sudo apt install nfs-kernel-server -y
```

Create a shared directory:

```bash
sudo mkdir -p /srv/shared
```

Set initial permissions for this basic lab:

```bash
sudo chown nobody:nogroup /srv/shared

sudo chmod 0775 /srv/shared
```

### 🖆 Step 2: Configure the NFS Export

Edit the export configuration:

```bash
sudo nano /etc/exports
```

Add an entry for the trusted client subnet:

```text
/srv/shared 192.168.1.0/24(rw,sync,no_subtree_check)
```

Replace `192.168.1.0/24` with the actual trusted client network.

Apply the export configuration:

```bash
sudo exportfs -ra
```

Inspect active exports:

```bash
sudo exportfs -v
```

### 🖆 Step 3: Start the NFS Service

```bash
sudo systemctl enable --now nfs-kernel-server
```

Check service status:

```bash
sudo systemctl status nfs-kernel-server
```

### 🖆 Step 4: Install NFS Client Packages

On each client:

```bash
sudo apt update

sudo apt install nfs-common -y
```

### 🖆 Step 5: Mount the Shared Directory

Create a mount point:

```bash
sudo mkdir -p /mnt/shared
```

Mount the export:

```bash
sudo mount -t nfs \
  192.168.1.10:/srv/shared \
  /mnt/shared
```

Replace `192.168.1.10` with the actual NFS server address.

Verify the mount:

```bash
findmnt /mnt/shared
```

### 🖆 Step 6: Test Shared File Access

On client 1:

```bash
echo "Created by client 1" | \
  sudo tee /mnt/shared/client1.txt
```

On client 2:

```bash
cat /mnt/shared/client1.txt
```

Expected output:

```text
Created by client 1
```

Create another file from client 2:

```bash
echo "Created by client 2" | \
  sudo tee /mnt/shared/client2.txt
```

List the shared directory from either client:

```bash
ls -l /mnt/shared
```

Both clients should see the files through the same shared directory.

### 🖆 Step 7: Configure Persistent Mounting

To mount the share automatically after a reboot, edit `/etc/fstab` on each client:

```bash
sudo nano /etc/fstab
```

Add:

```text
192.168.1.10:/srv/shared /mnt/shared nfs defaults,_netdev,nofail 0 0
```

Test the configuration:

```bash
sudo umount /mnt/shared

sudo mount -a

findmnt /mnt/shared
```

For production systems, consider systemd automount options, mount timeouts, and recovery behavior appropriate to the workload.

### 🖆 Step 8: Troubleshoot Connectivity

Check server reachability:

```bash
ping 192.168.1.10
```

Check the NFS port:

```bash
nc -zv 192.168.1.10 2049
```

Inspect server exports:

```bash
sudo exportfs -v
```

Inspect client mount information:

```bash
findmnt -t nfs,nfs4
```

### 🖆 Step 9: Clean Up

On clients:

```bash
sudo umount /mnt/shared
```

On the server, remove the export entry from `/etc/exports`, then reload exports:

```bash
sudo exportfs -ra
```

Remove the lab directory only after confirming that its contents are no longer needed:

```bash
sudo rm -rf /srv/shared
```

# 🗁 Knowledge Check

1. What is a shared file system?
2. What is the difference between NFS and SMB?
3. Why is file locking important when multiple clients write to the same file?
4. What does `ReadWriteMany` mean in Kubernetes?
5. Why does a shared file system introduce network latency?
6. What is the difference between file storage and object storage?
7. Which TCP port is commonly used by NFSv4?
8. Which TCP port is commonly used by SMB?
9. Why should UID and GID mappings be considered in NFS environments?
10. Why should applications not assume that shared storage provides transactional consistency?

# 🗁 Summary

Shared file systems provide centralized file access to multiple compute systems through network protocols such as NFS and SMB.

They are useful for distributed application deployments, container workloads, enterprise file sharing, and workloads that require a common directory structure.

Successful implementations require careful consideration of concurrent access, file locking, consistency, network security, permissions, performance, and recovery.
