# Virtual Machine Basics

A virtual machine (VM) is a software-based computer that runs an operating system and applications using virtualized hardware resources provided by a physical host.

Cloud providers make virtual machines available as on-demand compute resources. Instead of purchasing physical servers, users can provision instances with selected CPU, memory, storage, networking, and operating system configurations.

Virtual machines are widely used for web hosting, application servers, databases, development environments, enterprise workloads, and legacy application migration.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain virtual machines and virtualization.
* Understand hypervisors and virtual hardware.
* Identify the major components of a VM.
* Understand VM images and operating systems.
* Explain machine types and instance sizing.
* Understand VM provisioning and lifecycle.
* Distinguish persistent and ephemeral storage.
* Understand VM networking and access.
* Compare cloud virtual machines with physical servers.
* Apply basic VM security and management practices.

# 🗁 What Is a Virtual Machine?

A virtual machine is an isolated computing environment that behaves like a physical computer.

It receives virtualized resources from a physical host, including:

* Virtual CPUs.
* Virtual memory.
* Virtual disks.
* Virtual network interfaces.
* Firmware and boot devices.
* Virtual hardware controllers.

The VM runs its own guest operating system and applications.

For example, a cloud VM may run Ubuntu Linux with Nginx, PostgreSQL, and a Node.js application.

# 🗁 Virtualization Architecture

Virtualization allows multiple isolated virtual machines to share the resources of a physical server.

A hypervisor manages the allocation of physical resources to virtual machines.

```mermaid
flowchart TD
    A["Physical Server"] --> B["CPU, Memory, Storage, Network"]
    B --> C["Hypervisor"]
    C --> D["Virtual Machine 1"]
    C --> E["Virtual Machine 2"]
    C --> F["Virtual Machine 3"]
    D --> G["Guest OS"]
    E --> H["Guest OS"]
    F --> I["Guest OS"]
    G --> J["Applications"]
    H --> K["Applications"]
    I --> L["Applications"]
```

In a public cloud, the provider manages the physical infrastructure and virtualization layer. Customers generally manage the guest operating system and workloads when using infrastructure-as-a-service virtual machines.

# 🗁 Hypervisors

A hypervisor is software or firmware that creates and manages virtual machines.

There are two major hypervisor categories.

**Type 1: Bare-metal hypervisor**

Runs directly on physical hardware.

Examples include:

* VMware ESXi.
* Microsoft Hyper-V.
* Xen.
* KVM-based virtualization platforms.

**Type 2: Hosted hypervisor**

Runs as an application on top of a host operating system.

Examples include:

* Oracle VirtualBox.
* VMware Workstation.
* VMware Fusion.

# 🗁 Type 1 vs Type 2 Hypervisors

| Characteristic | Type 1 | Type 2 |
|---|---|---|
| Execution | Directly on hardware | On a host OS |
| Typical environment | Data centers and servers | Desktop and development |
| Resource management | Hypervisor-managed | Host OS participates |
| Common use | Production virtualization | Local testing and learning |
| Examples | ESXi, Hyper-V, Xen | VirtualBox, VMware Workstation |

Public cloud customers normally interact with virtual machine services rather than directly managing the provider's hypervisor.

# 🗁 Virtual Machine Components

A VM is composed of several virtualized hardware resources.

```mermaid
flowchart TD
    A["Virtual Machine"] --> B["vCPU"]
    A --> C["RAM"]
    A --> D["Virtual Disk"]
    A --> E["Network Interface"]
    A --> F["Firmware"]
    A --> G["Guest Operating System"]
    G --> H["System Services"]
    H --> I["Applications"]
```

**Virtual CPU (vCPU)**

Represents processing capacity allocated to the virtual machine.

**Memory (RAM)**

Provides temporary working memory for the guest operating system and applications.

**Virtual disk**

Provides block storage for the operating system, application files, and persistent data.

**Network interface**

Connects the VM to virtual networks and other systems.

**Firmware**

Provides the boot environment, commonly using BIOS or UEFI depending on the platform and configuration.

**Guest operating system**

The operating system installed inside the VM.

# 🗁 Virtual CPU

A virtual CPU represents a portion of the physical processing capacity allocated to a VM.

Cloud providers offer different combinations of virtual CPUs and memory.

Examples of CPU-related concepts include:

* vCPU count.
* CPU architecture.
* Processor generation.
* Clock frequency.
* CPU performance characteristics.
* Dedicated or shared CPU allocation.
* CPU utilization.

A VM with more vCPUs does not automatically provide better application performance. The workload must be able to use the additional processing capacity.

CPU-intensive workloads may benefit from compute-optimized machine types, while general-purpose workloads may use balanced configurations.

# 🗁 Virtual Memory

Virtual memory is the RAM allocated to a virtual machine.

The guest operating system uses memory for:

* Running processes.
* Application data.
* Filesystem caching.
* Operating system services.
* Database buffers.
* Runtime heaps.

Insufficient memory can cause:

* Application failures.
* Out-of-memory errors.
* Increased swapping.
* Performance degradation.
* Process termination.

Memory requirements should be estimated using actual workload behavior rather than CPU count alone.

# 🗁 Virtual Disk

A virtual disk provides block storage to the guest operating system.

The operating system typically recognizes it as a disk device.

Virtual disks may store:

* Boot files.
* Operating system files.
* Application binaries.
* Databases.
* Logs.
* User data.

Cloud providers offer different disk performance and durability characteristics.

Examples include:

* General-purpose SSD.
* High-performance SSD.
* Balanced persistent disk.
* Throughput-optimized HDD.
* Local ephemeral storage.

The available disk types and their capabilities vary by provider and region.

# 🗁 Virtual Network Interface

A virtual network interface connects a VM to a virtual network.

It provides network communication through:

* Private IP addresses.
* Optional public IP addresses.
* Subnet configuration.
* Routing.
* Firewall or security group rules.
* Network bandwidth limits.

A VM can communicate with other workloads through private networking without requiring a public IP address.

Network access should be explicitly configured according to application requirements.

# 🗁 Guest Operating System

The guest operating system runs inside the VM and manages its virtual hardware resources.

Common guest operating systems include:

| Operating System | Common Use |
|---|---|
| Ubuntu Server | Web applications and development |
| Debian | Stable server workloads |
| Red Hat Enterprise Linux | Enterprise applications |
| Rocky Linux | Enterprise-compatible Linux environments |
| SUSE Linux Enterprise | Enterprise infrastructure |
| Windows Server | Microsoft-based applications |
| FreeBSD | Specialized server workloads |

Before choosing an operating system, consider:

* Application compatibility.
* Software dependencies.
* Licensing.
* Security update availability.
* Support lifecycle.
* Administrative expertise.
* Required CPU architecture.

# 🗁 VM Images

A VM image is a template used to create virtual machines.

An image commonly contains an operating system and may include additional software or configuration.

Image categories include:

**Public images**

Provided by cloud vendors or approved image publishers.

**Custom images**

Created from an existing VM or prepared operating system image.

**Marketplace images**

Provided by third-party publishers, sometimes with additional software or licensing costs.

**Golden images**

Standardized organizational images containing approved configurations, security settings, and software.

A standardized image helps make deployments consistent and repeatable.

# 🗁 VM Image and Instance Relationship

An image provides the initial boot environment, while an instance is the running or provisioned virtual machine created from that image.

```mermaid
flowchart TD
    A["Base Operating System Image"] --> B["Configure Software and Security"]
    B --> C["Create Custom Image"]
    C --> D["Provision VM Instance"]
    D --> E["Attach Compute Resources"]
    E --> F["Boot Guest OS"]
    F --> G["Run Applications"]
```

A custom image can be reused to create multiple instances with a consistent baseline.

However, machine-specific settings, credentials, host keys, and application secrets should be handled carefully when creating reusable images.

# 🗁 Machine Types and Instance Sizing

A machine type defines the compute resources allocated to a virtual machine.

Typical characteristics include:

* Number of vCPUs.
* Memory capacity.
* CPU architecture.
* Network performance.
* Local storage options.
* Accelerator support.

Common machine categories include:

| Category | Optimization | Typical Workloads |
|---|---|---|
| General-purpose | Balanced CPU and memory | Web servers and business applications |
| Compute-optimized | High processing capacity | Batch processing and scientific workloads |
| Memory-optimized | Large memory capacity | In-memory databases and analytics |
| Storage-optimized | High storage throughput or capacity | Data-intensive workloads |
| GPU-accelerated | Specialized parallel processing | Machine learning and rendering |

The names, specifications, and availability of machine families differ between cloud providers.

# 🗁 VM Provisioning

Provisioning is the process of creating and configuring a virtual machine.

A typical provisioning process includes:

1. Select a cloud provider and region.
2. Select a machine image.
3. Choose a machine type.
4. Configure boot and data disks.
5. Select a virtual network and subnet.
6. Configure security rules.
7. Attach an appropriate identity.
8. Configure startup scripts or initialization.
9. Create the VM.
10. Verify connectivity and application health.

```mermaid
flowchart TD
    A["Start Provisioning"] --> B["Select Region"]
    B --> C["Choose Machine Image"]
    C --> D["Choose Machine Type"]
    D --> E["Configure Storage"]
    E --> F["Configure Networking"]
    F --> G["Configure Identity and Security"]
    G --> H["Create VM"]
    H --> I["Initialize Operating System"]
    I --> J["Verify Instance"]
```

Provisioning can be performed through a web console, CLI, API, or infrastructure-as-code tool.

# 🗁 VM Lifecycle

A VM has a lifecycle that includes creation, execution, maintenance, and removal.

```mermaid
stateDiagram-v2
    [*] --> Provisioning
    Provisioning --> Running
    Running --> Stopped
    Stopped --> Running
    Running --> Restarting
    Restarting --> Running
    Running --> Terminated
    Stopped --> Terminated
    Terminated --> [*]
```

The exact state names and transitions vary between cloud providers.

Common lifecycle operations include:

* Create.
* Start.
* Stop.
* Restart.
* Reset.
* Suspend.
* Resume.
* Resize.
* Snapshot.
* Delete.

Stopping a VM does not necessarily remove attached disks, reserved IP addresses, or other billable resources.

# 🗁 Persistent and Ephemeral Storage

VM storage can be persistent or ephemeral.

**Persistent storage**

Remains available independently of the VM's runtime lifecycle, subject to the storage service's configuration and deletion policies.

Examples:

* Cloud block volumes.
* Persistent disks.
* Managed network-attached disks.

**Ephemeral storage**

Designed for temporary data and may be lost when the VM stops, terminates, or is moved, depending on the implementation.

Examples:

* Temporary local disks.
* Instance store volumes.
* Temporary operating system storage.

Use persistent storage for important application data and databases unless the application has a separate durable data strategy.

# 🗁 VM Networking Basics

A VM typically connects to a virtual network through a network interface.

Important networking concepts include:

* Virtual private cloud.
* Subnet.
* Private IP address.
* Public IP address.
* Route table.
* Firewall rules.
* Security groups.
* Network gateways.
* DNS resolution.

A typical VM network design:

```mermaid
flowchart TD
    A["Internet"] --> B["Public Load Balancer"]
    B --> C["Virtual Network"]
    C --> D["Public Subnet"]
    C --> E["Private Subnet"]
    D --> F["Bastion or Gateway"]
    E --> G["Application VM"]
    E --> H["Database VM"]
    G --> H
```

In production environments, application and database instances are commonly placed in private subnets and accessed through controlled network paths.

# 🗁 VM Access Methods

Administrators use remote access methods to manage virtual machines.

Common methods include:

**SSH**

Used to administer Linux and Unix-like systems.

```bash
ssh USERNAME@PUBLIC_IP
```

**RDP**

Used for remote administration of Windows systems.

```text
mstsc
```

**Cloud-managed access**

Cloud providers may offer browser-based SSH, session management, serial console access, or identity-aware access mechanisms.

Prefer secure, identity-based access mechanisms and avoid exposing administrative ports to unrestricted internet traffic.

# 🗁 VM Security Fundamentals

Virtual machine security requires protection at several layers.

| Layer | Security Measures |
|---|---|
| Identity | Least-privilege IAM and managed identities |
| Network | Restrictive firewall rules and private subnets |
| Operating System | Security updates and hardening |
| Storage | Encryption and controlled disk access |
| Application | Secure configuration and dependency updates |
| Secrets | Managed secret storage |
| Monitoring | Logs, metrics, and security alerts |
| Backup | Tested backup and recovery procedures |

A secure VM should be built from a trusted image, configured consistently, monitored continuously, and maintained throughout its lifecycle.

# 🗁 VM Performance Fundamentals

VM performance depends on the interaction of CPU, memory, storage, networking, and application behavior.

Common performance indicators:

* CPU utilization.
* Memory usage.
* Disk latency.
* Disk IOPS.
* Disk throughput.
* Network throughput.
* Network latency.
* Application response time.

A CPU bottleneck may require a different machine type, while a storage bottleneck may require a faster disk configuration.

Increasing CPU and memory without identifying the bottleneck can increase cost without improving performance.

# 🗁 VM vs Physical Server

| Characteristic | Virtual Machine | Physical Server |
|---|---|---|
| Hardware | Virtualized | Dedicated physical hardware |
| Provisioning | Usually faster | Requires hardware deployment |
| Resource allocation | Configurable through platform | Limited by installed hardware |
| Isolation | Hypervisor or platform isolation | Physical separation |
| Scaling | Often easier to resize or replicate | Usually requires hardware changes |
| Portability | Can be moved or recreated using images and disks | Depends on hardware and migration process |
| Maintenance | Provider manages physical infrastructure in public cloud | Organization manages hardware |
| Cost model | Often usage-based | Hardware purchase and maintenance |

Virtual machines provide flexibility, but physical servers can still be appropriate for specialized hardware, regulatory requirements, predictable workloads, or performance-sensitive systems.

# 🗁 Practical Lab: Create a Local Virtual Machine

This lab uses VirtualBox to demonstrate VM fundamentals in a local environment.

**Requirements**

* A computer with hardware virtualization support.
* Oracle VirtualBox.
* A supported Linux installation ISO.
* Sufficient disk space and memory.

**Step 1: Install VirtualBox**

Download VirtualBox:

<https://www.virtualbox.org/wiki/Downloads>

Install the package appropriate for your operating system.

**Step 2: Obtain a Linux ISO**

Download an Ubuntu Server ISO:

<https://ubuntu.com/download/server>

**Step 3: Create a virtual machine**

Open VirtualBox and create a new VM.

Example configuration:

| Setting | Example |
|---|---|
| Name | Ubuntu-Lab |
| Type | Linux |
| Version | Ubuntu 64-bit |
| Memory | 4096 MB |
| CPU | 2 vCPUs |
| Disk | 30 GB |
| Firmware | UEFI where supported |

The actual resource allocation should match the host computer's available capacity.

**Step 4: Attach the installation ISO**

Open the VM storage configuration and attach the downloaded Ubuntu Server ISO as an optical disk.

**Step 5: Start the VM**

Start the virtual machine and follow the Ubuntu Server installation process.

**Step 6: Verify the guest operating system**

After installation, log in and run:

```bash
uname -a
```

Check CPU information:

```bash
lscpu
```

Check memory:

```bash
free -h
```

Check disk capacity:

```bash
lsblk
```

Check network interfaces:

```bash
ip addr
```

**Step 7: Install a web server**

Update package metadata:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Check the service:

```bash
systemctl status nginx
```

**Step 8: Test the web server**

Inside the VM:

```bash
curl http://localhost
```

**Step 9: Shut down the VM**

```bash
sudo shutdown -h now
```

**Step 10: Review VM configuration**

Inspect the VM's CPU, memory, storage, network adapter, and attached ISO settings in VirtualBox.

This exercise demonstrates how virtualized hardware resources are presented to a guest operating system.

# 🗁 Common VM Problems

| Problem | Possible Cause | Investigation |
|---|---|---|
| VM fails to boot | Incorrect image or boot configuration | Inspect boot settings |
| Operating system installation fails | Corrupt ISO or insufficient resources | Verify ISO and VM allocation |
| SSH connection fails | Network or firewall configuration | Check routing and port access |
| VM runs slowly | CPU, memory, or disk bottleneck | Inspect resource utilization |
| Disk is full | Insufficient storage capacity | Check `df -h` |
| Application cannot reach another VM | Routing or firewall restriction | Inspect network configuration |
| VM loses data after shutdown | Data stored on ephemeral disk | Verify disk persistence |
| VM cannot access the internet | Missing route, gateway, or NAT | Inspect network path |
| VM consumes unexpected cost | Attached resources remain allocated | Review instance and disk lifecycle |

# 🗁 Best Practices

* Choose VM sizes based on measured workload requirements.
* Use trusted and maintained operating system images.
* Standardize configurations with reusable images.
* Separate operating system and application data where appropriate.
* Use persistent disks for important data.
* Apply security updates regularly.
* Restrict administrative access.
* Use identity-based authentication.
* Monitor CPU, memory, disk, and network performance.
* Automate provisioning and configuration.
* Back up important data.
* Test recovery procedures.
* Document VM dependencies and network access.
* Delete unused resources.
* Review resource utilization and cost regularly.

# 🗁 Knowledge Check

1. What is a virtual machine?
2. What is virtualization?
3. What is the role of a hypervisor?
4. How do Type 1 and Type 2 hypervisors differ?
5. What are the main components of a VM?
6. What is a guest operating system?
7. What is a VM image?
8. How does a custom image differ from a public image?
9. What is a machine type?
10. What is the purpose of a virtual CPU?
11. Why is memory capacity important?
12. What is the difference between persistent and ephemeral storage?
13. What is VM provisioning?
14. What are common VM lifecycle operations?
15. How does a VM connect to a virtual network?
16. What is the difference between SSH and RDP?
17. Why should administrative ports not be exposed publicly without restrictions?
18. What metrics are useful for diagnosing VM performance?
19. How does a VM differ from a physical server?
20. Why is a standardized image useful?
21. What happens to attached storage when a VM is stopped or deleted?
22. Why should VM sizing be based on workload measurements?
23. How can virtual machines improve application availability?
24. What are common causes of VM boot failures?
25. Why should VM provisioning be automated?

# 🗁 Official Documentation

* [Oracle VirtualBox Documentation](https://www.virtualbox.org/manual/)
* [VMware vSphere Documentation](https://docs.vmware.com/en/VMware-vSphere/)
* [Microsoft Hyper-V Documentation](https://learn.microsoft.com/windows-server/virtualization/hyper-v/)
* [KVM Documentation](https://www.linux-kvm.org/)
* [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
* [Azure Virtual Machines Documentation](https://learn.microsoft.com/azure/virtual-machines/)
* [Google Compute Engine Documentation](https://cloud.google.com/compute/docs)
* [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
