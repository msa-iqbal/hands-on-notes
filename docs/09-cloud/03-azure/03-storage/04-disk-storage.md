# Azure Disk Storage

Azure Disk Storage provides persistent block-level storage volumes for Azure Virtual Machines and other supported compute workloads.

It allows virtual machines to store operating systems, application files, databases, and other data independently of the physical host running the virtual machine.

Azure Managed Disks simplify disk management by handling the underlying storage infrastructure, availability, and management operations.

Common use cases include:

* Operating system disks for virtual machines.
* Persistent application data.
* Database storage.
* Transaction-intensive workloads.
* Development and testing environments.
* Enterprise application storage.
* High-performance computing workloads.

# 🗁 What Is Azure Disk Storage?

Azure Disk Storage provides block storage that virtual machines access as disks.

Unlike Blob Storage, which stores objects, disk storage provides block devices that operating systems can partition, format, and mount using their native filesystem tools.

```mermaid
flowchart TB
    VM["Azure Virtual Machine"]
    OS["Operating System Disk"]
    Data["Data Disk"]
    Temp["Temporary Disk"]
    Storage["Azure Managed Disks"]

    VM --> OS
    VM --> Data
    VM --> Temp
    OS --> Storage
    Data --> Storage
```

Azure Managed Disks are independent Azure resources that can be attached to supported virtual machines.

# 🗁 What Are Managed Disks?

Managed Disks are Azure-managed block storage resources.

Azure handles the underlying storage infrastructure, reducing the need to manage storage accounts and individual storage infrastructure components for each virtual machine disk.

Important characteristics include:

* Independent disk resources.
* Integration with Azure Virtual Machines.
* Configurable capacity.
* Performance tiers.
* Encryption support.
* Snapshots.
* Disk backups.
* Disk resizing.
* Availability and redundancy options.

Managed Disks are the recommended disk management model for most Azure VM workloads.

# 🗁 Disk Types

Azure Managed Disks offer several disk types designed for different performance requirements.

| Disk type | Storage media | Typical workload |
|---|---|---|
| Standard HDD | HDD | Development and backup workloads |
| Standard SSD | SSD | General-purpose workloads |
| Premium SSD | SSD | Production workloads requiring low latency |
| Premium SSD v2 | SSD | Configurable high-performance workloads |
| Ultra Disk | SSD | Very high-performance workloads |

The availability of disk types depends on the VM size, region, and supported configuration.

# 🗁 Standard HDD

Standard HDD disks provide economical storage for workloads that do not require high performance.

Common use cases:

* Development environments.
* Testing workloads.
* Infrequently accessed data.
* Non-critical application workloads.

They generally have higher latency and lower performance than SSD-based disk types.

# 🗁 Standard SSD

Standard SSD disks provide solid-state storage with more consistent performance than Standard HDD.

Common use cases:

* Web servers.
* Development and testing environments.
* Lightweight application servers.
* General-purpose workloads.

They offer a balance between cost and performance.

# 🗁 Premium SSD

Premium SSD disks provide high-performance storage for production workloads.

Common use cases:

* Enterprise applications.
* Production databases.
* Transaction-intensive systems.
* Application servers requiring low latency.

Premium SSD disks offer different performance sizes based on provisioned disk capacity.

# 🗁 Premium SSD v2

Premium SSD v2 provides configurable performance independently of disk capacity within supported limits.

It allows workloads to provision storage capacity, IOPS, and throughput according to their performance requirements.

Common use cases:

* High-performance databases.
* Transaction-heavy applications.
* Workloads with changing performance requirements.
* Applications requiring more granular disk performance configuration.

Feature availability and restrictions differ from traditional Premium SSD disks.

# 🗁 Ultra Disk

Ultra Disk is designed for workloads requiring very high IOPS and throughput with low latency.

Common use cases include:

* Large transactional databases.
* High-performance enterprise applications.
* Intensive data-processing systems.
* Workloads with demanding storage requirements.

Ultra Disk supports configurable performance characteristics and has specific VM, region, and attachment requirements.

# 🗁 Operating System Disk

An operating system disk contains the operating system installed on an Azure Virtual Machine.

Examples include:

* Windows Server.
* Ubuntu Server.
* Debian.
* Red Hat Enterprise Linux.
* SUSE Linux Enterprise Server.

Each VM has one operating system disk.

The operating system disk is normally retained as a managed disk resource when the VM is deleted, depending on the configured delete option.

# 🗁 Data Disks

Data disks provide additional storage for applications and user data.

A VM can attach multiple data disks, subject to its size and platform limits.

Common uses include:

* Database files.
* Application data.
* Shared application resources.
* File storage.
* Backup staging.
* Data-processing workloads.

```mermaid
flowchart TD
    VM["Azure Virtual Machine"]
    OS["OS Disk"]
    D1["Data Disk 1"]
    D2["Data Disk 2"]
    D3["Data Disk 3"]

    VM --> OS
    VM --> D1
    VM --> D2
    VM --> D3
```

Separating application data from the operating system can simplify backup, recovery, capacity management, and migration.

# 🗁 Temporary Disks

Temporary disks provide short-term storage associated with the VM.

They are intended for data that can be recreated.

Common uses include:

* Temporary files.
* Application caches.
* Page files.
* Scratch data.
* Intermediate processing files.

Temporary disk contents can be lost during certain VM lifecycle operations, maintenance events, or redeployments.

Do not store critical application data exclusively on temporary disks.

# 🗁 Disk Architecture

Azure VM disk architecture separates compute resources from persistent storage resources.

```mermaid
flowchart TB
    Azure["Azure"]
    VM["Virtual Machine"]
    Managed["Managed Disk Resources"]
    OS["Operating System Disk"]
    Data["Application Data Disk"]
    Snapshot["Disk Snapshot"]
    Backup["Azure Backup"]

    Azure --> VM
    Azure --> Managed
    VM --> OS
    VM --> Data
    Managed --> Snapshot
    Managed --> Backup
```

This separation allows disks to be managed independently of the virtual machine.

# 🗁 Creating a Managed Disk

Azure CLI can create managed disks independently.

Create a resource group:

```bash
az group create \
  --name rg-disk-lab \
  --location eastus
```

Create a Standard SSD managed disk:

```bash
az disk create \
  --resource-group rg-disk-lab \
  --name data-disk-01 \
  --size-gb 128 \
  --sku StandardSSD_LRS \
  --location eastus
```

Inspect the disk:

```bash
az disk show \
  --resource-group rg-disk-lab \
  --name data-disk-01 \
  --output table
```

List managed disks:

```bash
az disk list \
  --resource-group rg-disk-lab \
  --output table
```

# 🗁 Creating a Virtual Machine with a Data Disk

A managed disk can be attached during VM creation.

Example:

```bash
az vm create \
  --resource-group rg-disk-lab \
  --name vm-disk-lab \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --data-disk-sizes-gb 128 \
  --location eastus
```

The VM creation command provisions an operating system disk and an additional data disk.

The image, VM size, and disk configuration must be supported in the selected region.

# 🗁 Attaching an Existing Disk

An independently created managed disk can be attached to an existing VM.

```bash
az vm disk attach \
  --resource-group rg-disk-lab \
  --vm-name vm-disk-lab \
  --name data-disk-01
```

Inspect attached disks:

```bash
az vm show \
  --resource-group rg-disk-lab \
  --name vm-disk-lab \
  --query storageProfile.dataDisks \
  --output json
```

A disk must be in a compatible state and meet the selected VM's attachment requirements.

# 🗁 Detaching a Data Disk

Detach a data disk from a virtual machine:

```bash
az vm disk detach \
  --resource-group rg-disk-lab \
  --vm-name vm-disk-lab \
  --name data-disk-01
```

Detaching a disk does not automatically delete the managed disk resource.

Before detaching a disk, stop application processes using it and unmount it from the guest operating system where appropriate.

# 🗁 Initializing a Disk in Linux

After attaching a new disk, Linux must detect, partition, format, and mount it.

Inspect available disks:

```bash
lsblk
```

Inspect disk information:

```bash
sudo fdisk -l
```

Assume the new disk is `/dev/sdc`.

Create a partition:

```bash
sudo fdisk /dev/sdc
```

Format the partition:

```bash
sudo mkfs.ext4 /dev/sdc1
```

Create a mount directory:

```bash
sudo mkdir -p /data
```

Mount the disk:

```bash
sudo mount /dev/sdc1 /data
```

Verify:

```bash
df -h
```

For persistent mounting after reboot, configure `/etc/fstab` using the filesystem UUID.

Retrieve the UUID:

```bash
sudo blkid /dev/sdc1
```

Example `/etc/fstab` entry:

```text
UUID=<FILESYSTEM_UUID> /data ext4 defaults,nofail 0 2
```

Validate the configuration:

```bash
sudo mount -a
```

Use the actual device and filesystem UUID from the VM. Never format a disk until its identity and contents have been verified.

# 🗁 Initializing a Disk in Windows

After attaching a new data disk, initialize it using Windows Disk Management or PowerShell.

List disks:

```powershell
Get-Disk
```

Initialize a disk:

```powershell
Initialize-Disk -Number 2 -PartitionStyle GPT
```

Create a partition:

```powershell
New-Partition `
    -DiskNumber 2 `
    -UseMaximumSize `
    -DriveLetter F
```

Format the volume:

```powershell
Format-Volume `
    -DriveLetter F `
    -FileSystem NTFS `
    -NewFileSystemLabel "DataDisk"
```

Inspect the volume:

```powershell
Get-Volume
```

The disk number is illustrative. Confirm the correct disk before initializing or formatting it.

# 🗁 Disk Performance

Disk performance is influenced by several factors.

**IOPS**

Input/Output Operations Per Second measures how many read and write operations a disk can process.

**Throughput**

Throughput measures the amount of data transferred per second, commonly expressed in MB/s.

**Latency**

Latency measures the time required to complete an I/O operation.

**Queue depth**

Queue depth represents the number of outstanding I/O operations waiting to be processed.

```mermaid
flowchart TD
    Workload["Application Workload"]
    IO["Disk I/O Requests"]
    Performance["Disk Performance"]
    IOPS["IOPS"]
    Throughput["Throughput"]
    Latency["Latency"]

    Workload --> IO
    IO --> Performance
    Performance --> IOPS
    Performance --> Throughput
    Performance --> Latency
```

Disk performance should be evaluated against the application's actual workload rather than capacity alone.

# 🗁 Disk Resizing

Azure Managed Disks support capacity changes within platform restrictions.

Inspect the disk:

```bash
az disk show \
  --resource-group rg-disk-lab \
  --name data-disk-01 \
  --query diskSizeGb
```

Resize the disk:

```bash
az disk update \
  --resource-group rg-disk-lab \
  --name data-disk-01 \
  --size-gb 256
```

After increasing the managed disk capacity, the guest operating system may also need partition and filesystem expansion.

Linux example:

```bash
lsblk
```

For an ext4 filesystem on a partition:

```bash
sudo growpart /dev/sdc 1
sudo resize2fs /dev/sdc1
```

The actual device, partition, and filesystem tools depend on the VM configuration.

# 🗁 Disk Snapshots

A disk snapshot is a point-in-time copy of a managed disk.

Snapshots can be used for:

* Recovery.
* Disk cloning.
* Migration.
* Testing.
* Backup workflows.
* Creating new managed disks.

Create a snapshot:

```bash
az snapshot create \
  --resource-group rg-disk-lab \
  --name data-disk-snapshot \
  --source data-disk-01 \
  --location eastus
```

Inspect the snapshot:

```bash
az snapshot show \
  --resource-group rg-disk-lab \
  --name data-disk-snapshot \
  --output table
```

A snapshot can be used as the source for a new managed disk.

# 🗁 Creating a Disk from a Snapshot

Create a new disk from an existing snapshot:

```bash
az disk create \
  --resource-group rg-disk-lab \
  --name restored-data-disk \
  --source data-disk-snapshot \
  --location eastus
```

This creates another managed disk based on the snapshot.

Snapshot and disk configurations must satisfy the applicable region, encryption, and compatibility requirements.

# 🗁 Disk Encryption

Azure Managed Disks support encryption at rest.

Common encryption options include:

**Platform-managed keys**

Azure manages the encryption keys and associated infrastructure.

**Customer-managed keys**

Organizations manage encryption keys through supported Azure Key Vault configurations.

**Encryption at host**

Supported VM configurations can provide encryption for data stored in the VM host cache and temporary disk.

Encryption should be selected according to regulatory, security, and operational requirements.

# 🗁 Azure Disk Backup

Azure Backup supports protection of Azure VM workloads and their managed disks through supported backup configurations.

Backup strategies should consider:

* Recovery point objectives.
* Recovery time objectives.
* Backup retention.
* Application consistency.
* Disk selection.
* Regional recovery requirements.

A disk snapshot is not automatically equivalent to a complete application-consistent backup.

For database workloads, coordinate disk-level recovery with the database's own backup and consistency mechanisms.

# 🗁 Disk Caching

Azure VM data disks support configurable host caching options for supported disk types.

Common caching modes include:

| Mode | Description |
|---|---|
| None | No host caching |
| ReadOnly | Read caching |
| ReadWrite | Read and write caching |

Caching can improve performance for workloads with suitable I/O patterns.

However, caching configuration must match the application's consistency and durability requirements.

# 🗁 Availability and Redundancy

Managed disks provide different redundancy and availability configurations depending on disk type and supported region.

Options and capabilities vary across:

* Locally redundant managed disks.
* Zone-redundant managed disks, where supported.
* Zonal placement.
* Disk replication and recovery features.

Disk redundancy should be selected based on workload availability and disaster recovery requirements.

# 🗁 Shared Disks

Azure Managed Disks support shared disk capabilities for supported disk types and VM configurations.

Shared disks allow multiple virtual machines to attach to the same disk.

Common use cases include:

* Clustered applications.
* Shared-storage database architectures.
* Windows Server Failover Clustering.
* Supported Linux cluster workloads.

Shared disks require cluster-aware application and filesystem configurations.

Attaching a disk to multiple VMs does not automatically make a conventional filesystem safe for concurrent writes.

# 🗁 Ephemeral OS Disks

Ephemeral OS disks store operating system data on local VM storage rather than a regular remote managed OS disk.

They are designed for workloads where the operating system can be recreated from an image.

Common use cases include:

* Stateless application servers.
* Scale-out compute workloads.
* Container-oriented VM workloads.
* Rapid VM provisioning.

Ephemeral OS disks have placement, capacity, and VM-size requirements.

They are not appropriate when operating system disk persistence is required.

# 🗁 Disk Monitoring

Azure Monitor provides metrics for supported managed disk configurations.

Useful metrics include:

* Read operations.
* Write operations.
* Read bytes.
* Write bytes.
* IOPS consumption.
* Throughput consumption.
* Queue depth.
* Latency.

Monitoring helps identify disk bottlenecks and capacity issues.

A disk can have sufficient free capacity but still become a performance bottleneck because of IOPS or throughput limits.

# 🗁 Common Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| Disk attachment fails | Incompatible VM or disk configuration | Inspect disk and VM properties |
| Linux cannot see the disk | Device discovery issue | Check `lsblk` and system logs |
| Windows cannot see the disk | Disk not initialized or offline | Inspect Disk Management |
| Filesystem reports errors | Filesystem corruption | Use appropriate filesystem checks |
| Disk performance is low | IOPS or throughput limits | Review disk metrics |
| Disk resizing does not increase usable space | Guest partition not expanded | Inspect partition and filesystem |
| Disk cannot be detached | Disk is in use | Stop dependent processes and unmount |
| VM fails to boot | OS disk or boot configuration problem | Inspect boot diagnostics |

Inspect VM disk configuration:

```bash
az vm show \
  --resource-group rg-disk-lab \
  --name vm-disk-lab \
  --query storageProfile \
  --output json
```

Inspect managed disk properties:

```bash
az disk show \
  --resource-group rg-disk-lab \
  --name data-disk-01 \
  --output json
```

# 🗁 Practical Lab

**Objective:** Create a managed disk, attach it to a virtual machine, initialize it, and inspect its properties.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-disk-practice \
  --location eastus
```

**Step 2: Create a virtual machine**

```bash
az vm create \
  --resource-group rg-disk-practice \
  --name vm-storage-practice \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --location eastus
```

**Step 3: Create a managed data disk**

```bash
az disk create \
  --resource-group rg-disk-practice \
  --name practice-data-disk \
  --size-gb 64 \
  --sku StandardSSD_LRS \
  --location eastus
```

**Step 4: Attach the disk**

```bash
az vm disk attach \
  --resource-group rg-disk-practice \
  --vm-name vm-storage-practice \
  --name practice-data-disk
```

**Step 5: Connect to the VM**

```bash
az vm show \
  --resource-group rg-disk-practice \
  --name vm-storage-practice \
  --show-details \
  --query publicIps \
  --output tsv
```

Connect using SSH:

```bash
ssh azureuser@<PUBLIC_IP>
```

**Step 6: Identify the new disk**

```bash
lsblk
```

Identify the newly attached disk before proceeding.

**Step 7: Create a partition and filesystem**

The following example assumes the new disk is `/dev/sdc` and has no existing data.

```bash
sudo fdisk /dev/sdc
```

Create an ext4 filesystem on the new partition:

```bash
sudo mkfs.ext4 /dev/sdc1
```

**Step 8: Mount the disk**

```bash
sudo mkdir -p /data
sudo mount /dev/sdc1 /data
```

Verify:

```bash
df -h
```

**Step 9: Create a test file**

```bash
echo "Azure Managed Disk Practice" | sudo tee /data/test.txt
```

**Step 10: Create a disk snapshot**

From another terminal:

```bash
az snapshot create \
  --resource-group rg-disk-practice \
  --name practice-disk-snapshot \
  --source practice-data-disk \
  --location eastus
```

**Step 11: Clean up lab resources**

```bash
az group delete \
  --name rg-disk-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is Azure Disk Storage?
2. What is the difference between block storage and object storage?
3. What are Azure Managed Disks?
4. What is the difference between Standard HDD and Premium SSD?
5. What is the purpose of an operating system disk?
6. Why should application data be stored separately from the OS disk?
7. What is a temporary disk?
8. What do IOPS, throughput, and latency measure?
9. How does a disk snapshot help with recovery?
10. What is the difference between a managed disk and a disk snapshot?
11. Why must a Linux disk be partitioned and formatted before normal filesystem use?
12. What is the purpose of disk caching?
13. When are shared disks useful?
14. What is an ephemeral OS disk?
15. Why does increasing managed disk capacity sometimes require guest OS configuration changes?

# 🗁 Official Documentation

* [Azure Managed Disks Overview](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)
* [Select a Disk Type](https://learn.microsoft.com/azure/virtual-machines/disks-types)
* [Create and Attach a Data Disk](https://learn.microsoft.com/azure/virtual-machines/linux/attach-disk-portal)
* [Expand Managed Disks](https://learn.microsoft.com/azure/virtual-machines/linux/expand-disks)
* [Disk Snapshots](https://learn.microsoft.com/azure/virtual-machines/snapshot-copy-managed-disk)
* [Managed Disk Encryption](https://learn.microsoft.com/azure/virtual-machines/disk-encryption)
* [Shared Disks](https://learn.microsoft.com/azure/virtual-machines/disks-shared)
* [Ephemeral OS Disks](https://learn.microsoft.com/azure/virtual-machines/ephemeral-os-disks)
* [Azure Disk Backup](https://learn.microsoft.com/azure/backup/disk-backup-overview)
* [Monitor Managed Disks](https://learn.microsoft.com/azure/virtual-machines/disks-metrics)
