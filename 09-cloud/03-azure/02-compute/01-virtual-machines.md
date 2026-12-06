# Azure Virtual Machines

Azure Virtual Machines (VMs) provide on-demand, scalable computing resources in Microsoft Azure. They allow organizations to run Windows, Linux, and custom operating systems without purchasing or maintaining physical servers.

Azure VMs are part of Azure's Infrastructure as a Service (IaaS) offering. You control the operating system, installed software, runtime, and application configuration, while Azure manages the underlying physical infrastructure.

# 🗁 What Is an Azure Virtual Machine?

An Azure Virtual Machine is a software-based computer hosted in an Azure data center. It provides virtualized CPU, memory, storage, and networking resources.

A VM can be used to:

* Host web applications and APIs.
* Run database servers.
* Deploy development and testing environments.
* Host enterprise applications.
* Run background workers and scheduled jobs.
* Support legacy applications that require specific operating systems.
* Build custom server infrastructure.

# 🗁 Azure VM Architecture

An Azure VM is composed of several interconnected resources.

```mermaid
flowchart TB
    User["Administrator or Application User"]
    Portal["Azure Portal / Azure CLI / ARM"]
    RG["Resource Group"]
    VM["Azure Virtual Machine"]
    Disk["Managed Disks"]
    NIC["Network Interface"]
    VNet["Virtual Network"]
    NSG["Network Security Group"]
    PIP["Public IP Address"]
    Image["VM Image"]

    User --> Portal
    Portal --> RG
    RG --> VM
    Image --> VM
    VM --> Disk
    VM --> NIC
    NIC --> VNet
    NSG --> NIC
    PIP --> NIC
```

Important components:

* **Virtual machine:** Provides compute resources.
* **VM image:** Defines the operating system and initial software configuration.
* **Managed disk:** Provides persistent storage for the operating system and data.
* **Network interface:** Connects the VM to an Azure virtual network.
* **Virtual network:** Provides private network connectivity.
* **Network security group:** Controls inbound and outbound network traffic.
* **Public IP:** Provides internet-facing connectivity when required.
* **Resource group:** Organizes the VM and related Azure resources.

# 🗁 Infrastructure as a Service

Azure VMs follow the IaaS responsibility model.

| Responsibility | Azure | Customer |
|---|---|---|
| Physical data center | Managed | No |
| Physical servers | Managed | No |
| Physical networking | Managed | No |
| Hypervisor | Managed | No |
| Guest operating system | Infrastructure support | Managed |
| OS updates and patches | Available tools | Responsible |
| Installed applications | Infrastructure support | Responsible |
| Application configuration | No | Responsible |
| Data and access management | Platform capabilities | Responsible |

The customer is responsible for securing the guest operating system, applications, identities, and data.

# 🗁 VM Sizes and Resources

Azure provides different VM sizes optimized for different workloads.

| VM family | Primary purpose |
|---|---|
| General purpose | Balanced CPU and memory |
| Compute optimized | CPU-intensive applications |
| Memory optimized | Memory-intensive workloads |
| Storage optimized | High-throughput storage workloads |
| GPU | Graphics processing and AI workloads |
| High-performance computing | Scientific and engineering workloads |

A VM size determines its available resources, such as:

* Number of virtual CPUs.
* Memory capacity.
* Temporary storage.
* Maximum data disks.
* Network bandwidth.
* IOPS and storage throughput limits.

Example VM size:

```text
Standard_D2s_v5
```

This is a general-purpose VM size. Its exact capabilities and availability should be checked in the Azure VM size documentation for the target region.

# 🗁 VM Images

An image is a template used to create a virtual machine.

Common image sources include:

* Azure Marketplace images.
* Microsoft-published Windows Server images.
* Linux distribution images.
* Custom images created by an organization.
* Shared images distributed through Azure Compute Gallery.

An image generally defines the operating system and initial configuration used during VM provisioning.

The image is different from a snapshot:

| Image | Snapshot |
|---|---|
| Template for creating VMs | Point-in-time disk state |
| Can contain OS configuration | Captures disk data |
| Used for provisioning | Used for backup or recovery workflows |
| Can include generalized OS configuration | Represents a specific disk state |

# 🗁 Managed Disks

Azure Managed Disks provide persistent block storage for virtual machines.

Common disk types include:

* Standard HDD.
* Standard SSD.
* Premium SSD.
* Premium SSD v2.
* Ultra Disk.

A VM commonly uses:

* **OS disk:** Contains the operating system.
* **Data disks:** Store application data, databases, and other files.
* **Temporary disk:** Provides non-persistent temporary storage when supported by the VM size.

Temporary disk data can be lost during certain VM operations or infrastructure events. Applications must not rely on it for persistent data.

# 🗁 VM Networking

Every Azure VM requires a network interface connected to a virtual network.

```mermaid
flowchart LR
    Internet["Internet"]
    PublicIP["Public IP"]
    NSG["Network Security Group"]
    NIC["Network Interface"]
    Subnet["Subnet"]
    VNet["Virtual Network"]
    VM["Virtual Machine"]

    Internet --> PublicIP
    PublicIP --> NIC
    NSG -. "Traffic filtering" .-> NIC
    NIC --> Subnet
    Subnet --> VNet
    NIC --> VM
```

Networking considerations include:

* Assigning a private IP address.
* Associating a public IP only when required.
* Configuring network security groups.
* Choosing the correct subnet.
* Configuring routing and DNS.
* Using VPN or ExpressRoute for private connectivity.

# 🗁 VM States

Azure VMs can have different power and provisioning states.

| State | Description |
|---|---|
| Running | VM is powered on |
| Stopped | VM is powered off from inside the guest OS |
| Stopped (deallocated) | VM compute resources have been released |
| Starting | VM is starting |
| Stopping | VM is stopping |
| Deallocating | Azure is releasing compute resources |

A stopped VM and a deallocated VM are not identical.

Deallocation releases the compute allocation. This generally stops VM compute charges, but attached storage and other associated resources can continue to incur charges.

# 🗁 Creating a Virtual Machine Using Azure CLI

First, authenticate:

```bash
az login
```

List available subscriptions:

```bash
az account list --output table
```

Select a subscription:

```bash
az account set --subscription "SUBSCRIPTION_ID"
```

Create a resource group:

```bash
az group create \
  --name rg-vm-lab \
  --location eastus
```

Create a Linux virtual machine:

```bash
az vm create \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --image Ubuntu2204 \
  --size Standard_D2s_v5 \
  --admin-username azureuser \
  --generate-ssh-keys
```

The command creates a VM and the supporting resources required by the selected configuration.

Inspect the VM:

```bash
az vm show \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --output table
```

Retrieve its public IP address:

```bash
az vm list-ip-addresses \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --output table
```

# 🗁 Connecting to a Linux VM

Use SSH to connect to a Linux VM.

```bash
ssh azureuser@PUBLIC_IP_ADDRESS
```

If a custom private key is required:

```bash
ssh -i ~/.ssh/azure_vm_key \
  azureuser@PUBLIC_IP_ADDRESS
```

The corresponding network security group must permit inbound SSH traffic on TCP port 22 from the intended source.

Avoid exposing SSH to the entire internet. Prefer restricted source IP ranges, Azure Bastion, or private connectivity.

# 🗁 Connecting to a Windows VM

Windows VMs commonly use Remote Desktop Protocol (RDP).

The standard RDP port is:

```text
TCP 3389
```

A typical connection workflow is:

1. Retrieve the VM's public IP address or private connectivity endpoint.
2. Open Remote Desktop Connection.
3. Enter the VM address.
4. Authenticate using the configured Windows account.
5. Verify that the NSG permits the connection from the intended source.

For production environments, prefer Azure Bastion or another controlled administrative access method instead of exposing RDP publicly.

# 🗁 Starting, Stopping, and Restarting VMs

Start a VM:

```bash
az vm start \
  --resource-group rg-vm-lab \
  --name vm-linux-01
```

Stop a VM:

```bash
az vm stop \
  --resource-group rg-vm-lab \
  --name vm-linux-01
```

Deallocate a VM:

```bash
az vm deallocate \
  --resource-group rg-vm-lab \
  --name vm-linux-01
```

Restart a VM:

```bash
az vm restart \
  --resource-group rg-vm-lab \
  --name vm-linux-01
```

Check the instance view:

```bash
az vm get-instance-view \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --output table
```

# 🗁 Resizing a Virtual Machine

A VM can be resized to use a different size when its workload requirements change.

List available sizes in the VM's region:

```bash
az vm list-vm-resize-options \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --output table
```

Resize the VM:

```bash
az vm resize \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --size Standard_D4s_v5
```

Check the VM after resizing:

```bash
az vm show \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --query "hardwareProfile.vmSize" \
  --output tsv
```

Resize availability depends on the region, hardware cluster, VM configuration, and current capacity. Some resize operations require a restart or deallocation.

# 🗁 Managing VM Disks

List disks associated with a resource group:

```bash
az disk list \
  --resource-group rg-vm-lab \
  --output table
```

Show VM disk configuration:

```bash
az vm show \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --query "storageProfile" \
  --output json
```

Create a managed data disk:

```bash
az disk create \
  --resource-group rg-vm-lab \
  --name vm-linux-data-01 \
  --size-gb 64 \
  --sku StandardSSD_LRS
```

Attach the disk:

```bash
az vm disk attach \
  --resource-group rg-vm-lab \
  --vm-name vm-linux-01 \
  --name vm-linux-data-01
```

The disk must also be partitioned, formatted, and mounted inside the guest operating system before applications can use it.

# 🗁 Managing VM Access

Azure supports several administrative access approaches:

* SSH for Linux.
* RDP for Windows.
* Azure Bastion for browser-based private access.
* Azure Run Command for executing supported commands through the Azure control plane.
* Serial Console for supported low-level troubleshooting.
* Azure Arc-enabled management for applicable hybrid environments.

Access should follow the principle of least privilege.

Use Microsoft Entra ID, Azure role-based access control (RBAC), managed identities, and operating-system-level permissions as appropriate.

# 🗁 VM Availability and Reliability

Virtual machines can be deployed using different availability configurations.

**Availability Sets**

Availability Sets distribute VMs across fault domains and update domains within a data center environment.

**Availability Zones**

Availability Zones place resources in physically separate locations within an Azure region where supported.

**Virtual Machine Scale Sets**

Scale Sets manage groups of similar VMs and support scaling and instance management.

These mechanisms address different availability and scaling requirements. They are not interchangeable.

# 🗁 VM Monitoring

Azure provides several monitoring capabilities:

* Azure Monitor metrics.
* VM Insights.
* Boot diagnostics.
* Activity Log.
* Guest-level monitoring through supported agents.
* Log Analytics workspaces.

Common metrics include:

* CPU utilization.
* Network input and output.
* Disk read and write operations.
* Disk latency.
* Memory utilization when guest-level monitoring is configured.

Azure platform metrics do not automatically provide every guest operating system metric. Additional configuration may be necessary.

# 🗁 VM Security Best Practices

* Apply operating system security updates regularly.
* Use SSH keys instead of password-based SSH where practical.
* Restrict administrative ports using NSGs.
* Avoid unnecessary public IP addresses.
* Use Azure Bastion for controlled remote administration.
* Apply least-privilege RBAC assignments.
* Use managed identities instead of storing application credentials.
* Enable disk encryption according to security requirements.
* Configure backups for critical workloads.
* Enable monitoring and security alerts.
* Use Microsoft Defender for Cloud recommendations where applicable.
* Store secrets in Azure Key Vault.
* Separate production and non-production environments.

# 🗁 Common VM Troubleshooting

| Problem | Possible cause | Investigation |
|---|---|---|
| VM fails to start | Capacity or configuration issue | Check Activity Log and deployment errors |
| SSH connection fails | NSG, routing, or SSH configuration | Verify TCP 22 and guest service |
| RDP connection fails | NSG or Windows configuration | Verify TCP 3389 and guest service |
| VM has no internet access | DNS, route, or outbound connectivity | Inspect VNet and routing |
| Disk is full | Insufficient disk capacity | Inspect filesystem usage |
| VM performance is poor | CPU, memory, or disk bottleneck | Review Azure Monitor metrics |
| Resize operation fails | Target size unavailable | Check resize options and region capacity |

Inspect the VM's provisioning state:

```bash
az vm get-instance-view \
  --resource-group rg-vm-lab \
  --name vm-linux-01 \
  --query "instanceView.statuses" \
  --output table
```

Review recent resource group activity:

```bash
az monitor activity-log list \
  --resource-group rg-vm-lab \
  --max-events 20 \
  --output table
```

# 🗁 Practical Lab

**Objective:** Deploy, connect to, inspect, and remove a Linux VM.

**Step 1: Create a resource group**

```bash
az group create \
  --name rg-vm-practice \
  --location eastus
```

**Step 2: Create a VM**

```bash
az vm create \
  --resource-group rg-vm-practice \
  --name vm-practice-01 \
  --image Ubuntu2204 \
  --size Standard_D2s_v5 \
  --admin-username labuser \
  --generate-ssh-keys
```

**Step 3: Retrieve the IP address**

```bash
az vm list-ip-addresses \
  --resource-group rg-vm-practice \
  --name vm-practice-01 \
  --output table
```

**Step 4: Connect through SSH**

```bash
ssh labuser@PUBLIC_IP_ADDRESS
```

**Step 5: Inspect the operating system**

```bash
uname -a
```

Check disk usage:

```bash
df -h
```

Check memory:

```bash
free -h
```

**Step 6: Stop and deallocate the VM**

```bash
az vm deallocate \
  --resource-group rg-vm-practice \
  --name vm-practice-01
```

**Step 7: Remove the lab resources**

```bash
az group delete \
  --name rg-vm-practice \
  --yes \
  --no-wait
```

# 🗁 Knowledge Check

1. What is the difference between Azure IaaS and PaaS?
2. What determines the CPU and memory resources available to a VM?
3. What is the purpose of an OS disk?
4. How does a managed disk differ from a temporary disk?
5. What is the difference between stopping and deallocating a VM?
6. Why should SSH and RDP access be restricted?
7. What is the purpose of an Azure Network Security Group?
8. How can a VM be resized using Azure CLI?
9. What is the difference between an Availability Set and an Availability Zone?
10. Which Azure services can be used to monitor VM performance?

# 🗁 Official Documentation

* [Azure Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/)
* [Linux Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/linux/)
* [Windows Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/windows/)
* [Azure VM Sizes](https://learn.microsoft.com/azure/virtual-machines/sizes/overview)
* [Managed Disks](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)
* [Azure VM Availability](https://learn.microsoft.com/azure/virtual-machines/availability)
* [Azure CLI VM Commands](https://learn.microsoft.com/cli/azure/vm)
