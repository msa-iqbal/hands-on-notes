# Amazon Elastic File System (EFS)

**Amazon Elastic File System (Amazon EFS)** is a fully managed, elastic file storage service provided by AWS. It allows multiple EC2 instances and other supported compute resources to access shared files concurrently.

EFS uses the Network File System (NFS) protocol and is designed for workloads that require shared file storage without manually managing storage servers.

Unlike Amazon EBS, which provides block-level storage, EFS provides a shared file system that can be mounted by multiple clients.

# 🗁 What Is Amazon EFS?

Amazon EFS is a scalable file storage service that automatically grows and shrinks as files are added or removed.

It is commonly used for:

* Shared application files.
* Web server content.
* Content management systems.
* Enterprise applications.
* Container persistent storage.
* Machine learning workloads.
* Development environments.
* Shared home directories.

# 🗁 How EFS Works

An EFS file system is created within an AWS Region. Mount targets provide network access to the file system from supported resources in a VPC.

EC2 instances connect to EFS using NFS, typically over TCP port 2049.

```mermaid
flowchart TD
    A["AWS Region"] --> B["Amazon EFS File System"]
    B --> C["Mount Target - AZ A"]
    B --> D["Mount Target - AZ B"]
    B --> E["Mount Target - AZ C"]
    C --> F["EC2 Instance A"]
    D --> G["EC2 Instance B"]
    E --> H["EC2 Instance C"]
    F --> I["Shared Files"]
    G --> I
    H --> I
```

Multiple instances can access the same file system concurrently, subject to file-system permissions and application-level coordination.

# 🗁 EFS Architecture

Important EFS components include:

**File System**

The main storage resource that holds directories and files.

**Mount Target**

A network endpoint through which clients connect to an EFS file system.

**Availability Zone**

A distinct infrastructure location within an AWS Region. Regional EFS file systems can provide mount targets in multiple Availability Zones.

**Network Interface**

Each mount target uses a network interface in a selected subnet.

**NFS Client**

The client software used by Linux-based systems to mount and access the file system.

# 🗁 EFS Storage Classes

Amazon EFS provides storage classes designed for different access patterns.

**EFS Standard**

Designed for frequently accessed data and regional availability.

Use cases:

* Active application data.
* Frequently accessed web content.
* Shared application directories.

**EFS Standard-Infrequent Access (Standard-IA)**

Designed for data accessed less frequently, with lower storage costs and access charges.

Use cases:

* Older application files.
* Infrequently accessed content.
* Historical project data.

**EFS One Zone**

Stores file system data within a single Availability Zone.

Use cases:

* Development environments.
* Workloads that can tolerate Availability Zone-level storage dependency.
* Cost-sensitive applications.

**EFS One Zone-IA**

Provides a lower-cost storage option for infrequently accessed data stored in a single Availability Zone.

# 🗁 EFS Lifecycle Management

EFS lifecycle management automatically moves eligible files between storage classes based on access patterns.

For example:

```mermaid
flowchart TD
    A["File Created"] --> B["EFS Standard"]
    B --> C{"Access Pattern"}
    C -->|"Frequently Accessed"| B
    C -->|"Not Accessed During Policy Period"| D["EFS Infrequent Access"]
    D --> E{"Accessed Again?"}
    E -->|"Yes"| B
    E -->|"No"| D
```

Lifecycle policies help reduce storage costs without requiring applications to manually move files.

The available lifecycle policies and transition behavior depend on the EFS configuration.

# 🗁 EFS Performance Modes

EFS supports performance modes designed for different workload requirements.

**General Purpose**

General Purpose is suitable for most applications and provides low-latency file operations.

Use cases:

* Web applications.
* Content management systems.
* Development environments.
* Shared application directories.

**Max I/O**

Max I/O is intended for workloads requiring high levels of parallelism and aggregate throughput.

It can have higher per-operation latency than General Purpose.

Use cases include large-scale parallel processing and workloads with many concurrent clients.

For most new workloads, General Purpose is the recommended starting point.

# 🗁 EFS Throughput Modes

Throughput mode determines how file system throughput is provisioned or made available.

**Elastic Throughput**

Automatically scales throughput based on workload demand.

Suitable for workloads with unpredictable or changing throughput requirements.

**Provisioned Throughput**

Allows throughput to be configured independently of the amount of data stored, subject to service limits.

Suitable for workloads that need predictable throughput.

**Bursting Throughput**

Provides baseline throughput based on the amount of data stored and allows higher throughput through burst credits.

Suitable for workloads with varying access patterns.

Choose a throughput mode based on workload behavior, performance requirements, and cost.

# 🗁 Creating an EFS File System

You can create an EFS file system using the AWS Management Console or AWS CLI.

**Using AWS Management Console**

1. Open the AWS Management Console.
2. Navigate to Amazon EFS.
3. Select **Create file system**.
4. Choose the target VPC.
5. Configure availability and storage options.
6. Configure encryption.
7. Review network access settings.
8. Create the file system.

After creation, configure mount targets and security group access.

**Using AWS CLI**

Create a file system:

```bash
aws efs create-file-system \
  --creation-token application-efs \
  --performance-mode generalPurpose \
  --throughput-mode elastic \
  --encrypted
```

The creation token helps make the request idempotent.

Retrieve file system details:

```bash
aws efs describe-file-systems
```

# 🗁 Configuring EFS Mount Targets

Mount targets provide network access to an EFS file system.

A Regional EFS file system can have mount targets in multiple Availability Zones.

Create a mount target:

```bash
aws efs create-mount-target \
  --file-system-id fs-0123456789abcdef0 \
  --subnet-id subnet-0123456789abcdef0 \
  --security-groups sg-0123456789abcdef0
```

List mount targets:

```bash
aws efs describe-mount-targets \
  --file-system-id fs-0123456789abcdef0
```

Each mount target must be configured in a suitable subnet within the file system's VPC.

# 🗁 EFS Security Groups

EFS uses security groups associated with its mount targets to control network access.

For NFS access, the security group must allow inbound TCP port 2049 from authorized client security groups or network ranges.

Example:

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 2049 | EC2 client security group |

The EC2 instance's security group must also allow the required outbound traffic.

Use security group references rather than broad network ranges whenever possible.

# 🗁 Installing the EFS Client

Linux EC2 instances need an NFS client to mount EFS.

On Amazon Linux:

```bash
sudo dnf install -y amazon-efs-utils
```

On distributions using the `yum` package manager:

```bash
sudo yum install -y amazon-efs-utils
```

On Ubuntu, the package may be available through the distribution's repositories:

```bash
sudo apt update
sudo apt install -y nfs-common
```

The Amazon EFS mount helper provides additional functionality such as TLS support and integration with EFS mount options.

# 🗁 Mounting EFS on Linux

Create a mount directory:

```bash
sudo mkdir -p /mnt/efs
```

Mount the file system using the EFS mount helper:

```bash
sudo mount -t efs \
  -o tls \
  fs-0123456789abcdef0:/ \
  /mnt/efs
```

Verify the mount:

```bash
df -h
```

Check mounted file systems:

```bash
mount | grep efs
```

The `-o tls` option enables encryption in transit through the EFS mount helper.

# 🗁 Mounting EFS With NFS

You can also mount EFS using the NFS client directly.

Example:

```bash
sudo mount -t nfs4 \
  -o nfsvers=4.1 \
  fs-0123456789abcdef0.efs.ap-southeast-1.amazonaws.com:/ \
  /mnt/efs
```

This approach requires suitable DNS resolution, network connectivity, and NFS configuration.

The EFS mount helper is generally more convenient for AWS-specific mounting features.

# 🗁 Automatic EFS Mounting

To mount EFS automatically after reboot, configure `/etc/fstab`.

Example:

```text
fs-0123456789abcdef0:/ /mnt/efs efs _netdev,tls 0 0
```

The `_netdev` option indicates that the file system depends on network connectivity.

Test the configuration:

```bash
sudo mount -a
```

Verify the mount:

```bash
df -h
```

# 🗁 Shared File Access

One of the most important EFS capabilities is concurrent access from multiple instances.

For example, multiple web servers can use the same directory to serve uploaded files.

```mermaid
flowchart TD
    A["Load Balancer"] --> B["EC2 Web Server A"]
    A --> C["EC2 Web Server B"]
    A --> D["EC2 Web Server C"]
    B --> E["Shared EFS"]
    C --> E
    D --> E
    E --> F["Application Uploads"]
```

This architecture avoids maintaining separate copies of application files on every web server.

Applications must still handle concurrent file modifications correctly.

# 🗁 EFS Access Points

EFS Access Points provide application-specific entry points into an EFS file system.

They can enforce:

* A specific root directory.
* A POSIX user and group identity.
* File and directory ownership behavior.
* Application-specific access boundaries.

Example:

```bash
aws efs create-access-point \
  --file-system-id fs-0123456789abcdef0 \
  --posix-user Uid=1001,Gid=1001 \
  --root-directory 'Path=/applications/app1,CreationInfo={OwnerUid=1001,OwnerGid=1001,Permissions=750}'
```

Access Points are useful when multiple applications share one file system but need separate directory access and identity settings.

# 🗁 EFS File System Policies

EFS file system policies control which principals can access a file system and which actions they can perform.

They can be used to:

* Require encrypted connections.
* Restrict access to selected IAM principals.
* Restrict access through specific access points.
* Control permitted EFS client operations.

Example policy concept:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/EFSClientRole"
      },
      "Action": [
        "elasticfilesystem:ClientMount",
        "elasticfilesystem:ClientWrite"
      ],
      "Resource": "*",
      "Condition": {
        "Bool": {
          "elasticfilesystem:AccessedViaMountTarget": "true"
        }
      }
    }
  ]
}
```

This is an illustrative policy. In production, scope the resource and conditions to the intended file system and access model.

# 🗁 EFS Encryption

EFS supports encryption at rest and encryption in transit.

**Encryption at Rest**

Data stored in an encrypted EFS file system is protected using AWS KMS.

Encryption is configured when the file system is created.

**Encryption in Transit**

Data moving between clients and EFS can be encrypted using TLS.

The EFS mount helper supports TLS-based mounting.

Example:

```bash
sudo mount -t efs \
  -o tls \
  fs-0123456789abcdef0:/ \
  /mnt/efs
```

For sensitive workloads, enable encryption at rest and enforce encrypted client connections.

# 🗁 EFS Backup

Amazon EFS integrates with AWS Backup to support centralized backup management.

Backup capabilities include:

* Scheduled backups.
* Backup retention policies.
* Backup lifecycle management.
* Recovery workflows.
* Centralized backup administration.

AWS Backup can be configured to create recovery points according to an organization’s backup policy.

# 🗁 EFS Replication

EFS replication can maintain a replica of a source file system in another AWS Region or Availability Zone, depending on supported configurations.

It is useful for:

* Disaster recovery.
* Regional resilience.
* Business continuity.
* Data migration scenarios.

Replication is asynchronous, so changes may not appear immediately on the destination file system.

For recovery planning, define recovery point objectives and recovery time objectives.

# 🗁 EFS Monitoring With CloudWatch

Amazon CloudWatch provides metrics for monitoring EFS performance and storage usage.

Important metrics include:

* DataReadIOBytes.
* DataWriteIOBytes.
* MetadataIOBytes.
* ClientConnections.
* PercentIOLimit.
* BurstCreditBalance.
* StorageBytes.

Monitoring helps identify:

* Increased file access.
* Throughput consumption.
* Client connection changes.
* Performance limits.
* Storage growth.

Use CloudWatch alarms for important workload thresholds.

# 🗁 EFS Cost Optimization

EFS pricing depends on several factors:

* Storage class.
* Amount of stored data.
* Throughput mode and usage.
* Data access patterns.
* Backup storage.
* Replication and data transfer.

Cost optimization techniques include:

* Use lifecycle management to move infrequently accessed files.
* Select an appropriate storage class.
* Choose a suitable throughput mode.
* Remove unnecessary files.
* Monitor storage growth.
* Review backup retention policies.
* Evaluate One Zone storage when its availability characteristics meet workload requirements.

# 🗁 EFS vs EBS vs S3

These three AWS services provide different storage models.

| Feature | EFS | EBS | S3 |
|---|---|---|---|
| Storage model | File | Block | Object |
| Typical access | Shared NFS | Attached block device | API or HTTP |
| Multiple clients | Yes | Limited, with Multi-Attach support | Yes |
| Common use | Shared application files | Databases and boot disks | Backups and objects |
| Scaling | Elastic file storage | Configured volume capacity | Elastic object storage |
| File system | Managed by EFS | Managed by the operating system | Not a traditional file system |

Choose the storage service according to application access patterns rather than treating them as interchangeable.

# 🗁 Common EFS Problems

**Mount Operation Fails**

Possible causes:

* Incorrect file system ID.
* Missing mount target.
* Security group blocks TCP port 2049.
* Incorrect VPC or subnet configuration.
* NFS client is not installed.
* DNS resolution problems.

Useful commands:

```bash
mount | grep efs
getent hosts fs-0123456789abcdef0.efs.ap-southeast-1.amazonaws.com
nc -zv fs-0123456789abcdef0.efs.ap-southeast-1.amazonaws.com 2049
```

**Permission Denied**

Possible causes:

* Incorrect POSIX permissions.
* Incorrect user or group ownership.
* Access Point configuration.
* EFS file system policy.
* IAM authorization configuration.

Inspect permissions:

```bash
ls -ld /mnt/efs
id
```

**Slow File Operations**

Possible causes:

* Workload access patterns.
* Throughput constraints.
* Metadata-intensive operations.
* Network limitations.
* High client concurrency.

Review CloudWatch metrics and the file system's performance configuration.

**Automatic Mount Fails After Reboot**

Possible causes:

* Missing `_netdev` option.
* Incorrect `/etc/fstab` entry.
* Network connectivity not ready.
* Missing EFS mount helper.

Inspect system logs:

```bash
sudo journalctl -b
```

# 🗁 Practical Exercises

**Exercise: Create an EFS File System**

1. Open Amazon EFS.
2. Create a Regional file system.
3. Enable encryption.
4. Configure mount targets in suitable subnets.
5. Configure security groups.
6. Record the file system ID.

**Exercise: Mount EFS on One EC2 Instance**

1. Launch a Linux EC2 instance in the same VPC.
2. Install the required NFS or EFS client.
3. Allow TCP port 2049.
4. Create a mount directory.
5. Mount the EFS file system.
6. Create test files.

**Exercise: Share Files Between EC2 Instances**

1. Launch a second EC2 instance.
2. Configure network access.
3. Mount the same EFS file system.
4. Create a file from the first instance.
5. Read the file from the second instance.
6. Verify shared access.

**Exercise: Configure an EFS Access Point**

1. Create an access point.
2. Configure a POSIX identity.
3. Specify an application root directory.
4. Mount the file system through the access point.
5. Verify access permissions.

**Exercise: Configure Automatic Mounting**

1. Configure an EFS mount.
2. Add the appropriate `/etc/fstab` entry.
3. Test the entry.
4. Restart the EC2 instance.
5. Verify that EFS mounts automatically.

**Exercise: Monitor EFS**

1. Open CloudWatch.
2. Inspect EFS storage metrics.
3. Review client connections.
4. Examine throughput-related metrics.
5. Configure a monitoring alarm.

# 🗁 Knowledge Check

* What is Amazon EFS?
* What is the difference between file storage and block storage?
* Which protocol does EFS use?
* What is an EFS mount target?
* Why is TCP port 2049 important?
* What are EFS Standard and EFS One Zone?
* What is EFS lifecycle management?
* What is the difference between General Purpose and Max I/O performance modes?
* What are Elastic, Provisioned, and Bursting Throughput modes?
* How do you create an EFS file system using AWS CLI?
* How do you mount EFS on a Linux EC2 instance?
* Why is `_netdev` useful in `/etc/fstab`?
* What is an EFS Access Point?
* How does EFS encryption work?
* How can AWS Backup protect EFS data?
* What is EFS replication?
* Which CloudWatch metrics are useful for EFS monitoring?
* What is the difference between EFS, EBS, and S3?

# 🗁 Summary

Amazon EFS is a managed, elastic file storage service designed for shared access across multiple clients.

Important concepts include:

* EFS architecture.
* File systems and mount targets.
* Regional and One Zone storage.
* Storage classes and lifecycle management.
* Performance and throughput modes.
* File system creation.
* Mounting EFS on Linux.
* Automatic mounting.
* Shared file access.
* Access Points.
* File system policies.
* Encryption.
* Backup and replication.
* CloudWatch monitoring.
* Cost optimization.
* Security and troubleshooting.

EFS is particularly useful for distributed applications that require multiple compute resources to access the same shared file system.
