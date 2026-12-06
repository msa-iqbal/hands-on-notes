# Virtualization Fundamentals

Virtualization is a technology that allows physical computing resources to be represented as logical or virtual resources.

It enables a single physical computer to run multiple isolated computing environments, each with its own allocated resources and operating environment.

For example, a Linux computer can host several virtual machines, including Windows, Ubuntu, and other Linux distributions, simultaneously.

Virtualization is a fundamental technology in modern data centers, cloud computing, software development, testing environments, and infrastructure management.

# 🗁 What Is Virtualization?

Virtualization abstracts physical hardware and creates virtual resources that software can use.

Instead of assigning an entire physical computer to one operating system, virtualization allows multiple virtual machines to share the same physical hardware.

A virtualization platform manages these resources and provides each virtual machine with a virtual hardware environment.

### 🖆 Physical Computing Without Virtualization

In a traditional physical computing environment:

* One physical computer generally runs one primary operating system.
* Applications share the operating system's resources.
* Hardware resources are managed directly by the operating system.
* Running another independent operating system usually requires another physical computer or a separate boot environment.

### 🖆 Computing With Virtualization

In a virtualized environment:

* One physical computer can host multiple virtual machines.
* Each virtual machine can run its own guest operating system.
* Virtual machines receive allocated virtual hardware resources.
* A hypervisor manages access to physical resources.
* Workloads can be isolated from one another.

# 🗁 How Virtualization Works

Virtualization introduces an abstraction layer between physical hardware and virtual computing environments.

This abstraction layer is commonly provided by a hypervisor.

The hypervisor manages virtual CPUs, memory, storage, networking, and access to physical devices.

```mermaid
flowchart TD
    A[Physical Computer]
    A --> B[CPU]
    A --> C[Physical Memory]
    A --> D[Physical Storage]
    A --> E[Physical Network]

    A --> F[Hypervisor]

    F --> G[Virtual Machine 1]
    F --> H[Virtual Machine 2]

    G --> I[Guest OS: Linux]
    H --> J[Guest OS: Windows]

    I --> K[Applications]
    J --> L[Applications]
```

Each virtual machine operates as an independent computing environment from the guest operating system's perspective.

However, the virtual machines ultimately depend on the same underlying physical hardware.

### 🖆 Virtual CPU

A virtual CPU, commonly called a vCPU, is a virtual processor presented to a virtual machine.

The hypervisor schedules virtual CPU execution on available physical CPU resources.

For example:

* Physical CPU: 8 logical processors.
* Virtual Machine 1: 2 vCPUs.
* Virtual Machine 2: 4 vCPUs.
* Virtual Machine 3: 2 vCPUs.

The total configured vCPU count does not necessarily need to equal the number of physical logical processors. Hypervisors can schedule more virtual CPUs than the host has logical processors, depending on workload and resource requirements.

This is called CPU overcommitment.

### 🖆 Virtual Memory

A virtual machine receives a configured amount of memory that its guest operating system sees as available RAM.

For example:

* Physical host memory: 32 GB.
* Virtual Machine 1: 8 GB.
* Virtual Machine 2: 8 GB.
* Virtual Machine 3: 4 GB.

The hypervisor manages the relationship between guest memory and physical memory.

Memory overcommitment may allow the total configured guest memory to exceed available physical memory, but performance can degrade when memory pressure becomes significant.

### 🖆 Virtual Storage

Virtual machines commonly use virtual disk files or logical storage volumes.

A virtual disk behaves like a physical disk from the guest operating system's perspective.

Common virtual disk formats include:

* QCOW2.
* VDI.
* VMDK.
* VHD.
* VHDX.
* RAW disk images.

For example, a virtual machine may receive a 100 GB virtual disk without requiring 100 GB of physical storage to be allocated immediately.

This depends on the disk's provisioning method.

### 🖆 Virtual Networking

Virtual networking allows virtual machines to communicate with:

* Other virtual machines.
* The physical host.
* Physical computers on the network.
* External networks and the internet.

A virtualization platform can provide virtual network adapters, virtual switches, bridges, NAT, and isolated virtual networks.

# 🗁 Core Components of Virtualization

### 🖆 Host Machine

The host machine is the physical computer that provides hardware resources for virtualization.

Its resources include:

* CPU.
* RAM.
* Storage.
* Network interfaces.
* Graphics and other hardware devices.

### 🖆 Host Operating System

In hosted virtualization, the host operating system runs directly on physical hardware and provides the environment in which the virtualization platform operates.

Examples include:

* Windows running VirtualBox.
* Linux running QEMU with KVM.
* macOS running a desktop virtualization application.

Not every virtualization architecture requires a conventional host operating system.

### 🖆 Hypervisor

A hypervisor is the software or firmware layer responsible for creating and managing virtual machines.

Its responsibilities include:

* Virtual CPU scheduling.
* Memory management.
* Virtual device emulation.
* Hardware virtualization support.
* Virtual machine isolation.
* Resource allocation.
* Virtual machine lifecycle management.

### 🖆 Virtual Machine

A virtual machine is a software-defined computer that runs an operating system and applications using virtualized hardware.

A virtual machine typically contains:

* Virtual CPU configuration.
* Virtual memory allocation.
* Virtual disk devices.
* Virtual network adapters.
* Virtual firmware.
* Guest operating system.
* Installed applications.

### 🖆 Guest Operating System

The guest operating system is the operating system installed inside a virtual machine.

Examples include:

* Ubuntu.
* Debian.
* Fedora.
* Windows.
* FreeBSD.

The guest operating system interacts with virtual hardware provided by the hypervisor.

# 🗁 Virtualization Types

Virtualization can be implemented at different layers of a computing environment.

### 🖆 Hardware Virtualization

Hardware virtualization creates virtual computers on a physical machine.

Each virtual machine can run an independent guest operating system.

Common technologies include:

* KVM.
* VMware ESXi.
* Microsoft Hyper-V.
* Xen.
* Oracle VirtualBox.

### 🖆 Operating System-Level Virtualization

Operating system-level virtualization creates isolated user-space environments that share the host operating system kernel.

Containers are a common example.

Technologies include:

* Docker.
* Podman.
* LXC.
* OpenVZ.

### 🖆 Storage Virtualization

Storage virtualization abstracts physical storage devices into logical storage resources.

It can combine multiple physical storage devices into storage pools or provide logical volumes independently of the underlying physical layout.

Common technologies include:

* LVM.
* RAID.
* ZFS.
* Ceph.
* Storage area networks.

### 🖆 Network Virtualization

Network virtualization creates logical networking resources independently of their physical implementation.

Examples include:

* Virtual switches.
* Virtual bridges.
* VLANs.
* Virtual routers.
* Software-defined networking.
* Virtual network interfaces.

### 🖆 Desktop Virtualization

Desktop virtualization provides users with desktop environments hosted on centralized or remote infrastructure.

Examples include:

* Virtual Desktop Infrastructure (VDI).
* Remote desktop environments.
* Cloud-hosted desktops.

### 🖆 Application Virtualization

Application virtualization separates an application's execution environment from the traditional installation model.

It can package or isolate application dependencies and execution contexts.

Examples include:

* Application streaming.
* Sandboxed application environments.
* Application packaging systems.

# 🗁 Virtualization vs Emulation vs Simulation

These terms describe different approaches to representing computing systems.

| Technology | Main Purpose | How It Works |
|---|---|---|
| Virtualization | Run isolated environments using shared hardware | Provides virtual hardware and resource abstraction |
| Emulation | Reproduce another hardware or software architecture | Imitates the behavior of a different system |
| Simulation | Model the behavior of a system | Represents system behavior for analysis or experimentation |

### 🖆 Virtualization Example

A Linux host uses KVM to run a Windows virtual machine.

The virtual machine uses hardware virtualization features where supported.

### 🖆 Emulation Example

QEMU can emulate a different CPU architecture, allowing software built for one architecture to run on another through instruction emulation.

### 🖆 Simulation Example

A network simulator models routers, links, and traffic to study network behavior without requiring the corresponding physical infrastructure.

# 🗁 Hardware-Assisted Virtualization

Modern processors provide hardware features that help hypervisors execute virtual machines efficiently.

These features reduce the need for software-only virtualization techniques.

### 🖆 Intel VT-x

Intel VT-x provides hardware-assisted CPU virtualization.

It introduces processor execution modes that allow a hypervisor to manage guest operating systems.

### 🖆 AMD-V

AMD-V is AMD's hardware virtualization technology.

It provides processor support for running virtual machines.

### 🖆 Intel VT-d and AMD-Vi

Intel VT-d and AMD-Vi provide I/O virtualization capabilities.

They support controlled assignment of hardware devices to virtual machines through IOMMU mechanisms.

These technologies are especially relevant to device passthrough.

### 🖆 Check CPU Virtualization Support on Linux

```bash
lscpu
```

Look for virtualization information such as:

```text
Virtualization: VT-x
```

or:

```text
Virtualization: AMD-V
```

The exact output depends on the CPU and Linux distribution.

You can also inspect CPU flags:

```bash
grep -E -m1 'vmx|svm' /proc/cpuinfo
```

Common indicators:

* `vmx`: Intel virtualization support.
* `svm`: AMD virtualization support.

The presence of these flags indicates processor support exposed to the operating system. Firmware settings and the current execution environment can affect whether virtualization is available.

# 🗁 Resource Allocation and Overcommitment

Virtualization allows multiple workloads to share physical resources.

The hypervisor must manage resource allocation to prevent excessive contention.

### 🖆 CPU Allocation

Virtual CPUs are scheduled onto physical CPU execution resources.

A virtual machine configured with four vCPUs does not permanently own four physical CPU cores.

### 🖆 Memory Allocation

Memory is assigned to virtual machines according to their configuration and the hypervisor's memory management capabilities.

Memory pressure can lead to:

* Memory reclamation.
* Ballooning.
* Swapping.
* Host-level memory pressure.
* Reduced virtual machine performance.

### 🖆 Storage Allocation

Virtual disks can use different provisioning strategies.

**Thin provisioning:**

Physical storage is consumed as data is written, subject to the virtual disk's configured maximum size.

**Thick provisioning:**

Physical storage is allocated in advance according to the provisioning method.

### 🖆 Resource Contention

Resource contention occurs when multiple workloads compete for limited physical resources.

Examples include:

* Several virtual machines heavily using the same CPU resources.
* Insufficient physical RAM.
* Storage devices handling too many simultaneous I/O operations.
* Network interfaces reaching their throughput limits.

Effective capacity planning helps reduce resource contention.

# 🗁 Benefits of Virtualization

### 🖆 Hardware Consolidation

Multiple workloads can run on fewer physical servers.

This reduces the need to maintain separate hardware for every workload.

### 🖆 Isolation

Virtual machines provide separate operating system environments.

A problem inside one virtual machine does not automatically affect other virtual machines, although they still share the host's underlying resources and security boundary.

### 🖆 Development and Testing

Developers can create disposable environments for:

* Operating system testing.
* Application compatibility testing.
* Database experiments.
* Network configuration.
* Software deployment testing.

### 🖆 Infrastructure Flexibility

Virtual machines can often be created, cloned, resized, migrated, or removed through management interfaces and automation.

### 🖆 Disaster Recovery

Virtual machine backups, replication, and snapshots can support recovery strategies.

A snapshot is not a replacement for an independent backup.

### 🖆 Cost Efficiency

Hardware consolidation can reduce:

* Physical server requirements.
* Electricity consumption.
* Cooling requirements.
* Data center space.
* Hardware maintenance costs.

# 🗁 Limitations of Virtualization

Virtualization also introduces operational complexity and resource overhead.

Important limitations include:

* Performance overhead in some workloads.
* CPU, memory, storage, and network contention.
* Increased infrastructure management complexity.
* Shared host failure affecting multiple virtual machines.
* Additional security considerations.
* Licensing and infrastructure costs.
* Hardware compatibility limitations.
* Storage capacity requirements.

Virtualization does not automatically guarantee high availability or fault tolerance.

Those capabilities require additional infrastructure and appropriate configuration.

# 🗁 Common Virtualization Use Cases

### 🖆 Software Development

Developers use virtual machines to maintain separate development environments.

For example, a developer can run:

* Ubuntu for backend development.
* Windows for application compatibility testing.
* Debian for server configuration testing.

### 🖆 Server Consolidation

Organizations can consolidate multiple physical server workloads into a smaller number of virtualization hosts.

### 🖆 Training Laboratories

Students can create isolated environments for practicing:

* Linux administration.
* Windows Server administration.
* Networking.
* Security.
* Database management.

### 🖆 Cloud Computing

Cloud providers use virtualization and related resource abstraction technologies to deliver computing resources on demand.

Virtual machines are commonly offered as infrastructure services.

### 🖆 Legacy Application Support

Virtual machines can run older operating systems required by legacy applications, provided the underlying hardware and software remain compatible.

# 🗁 Practical Laboratory

### 🖆 Lab: Inspect Hardware Virtualization Support

Run the following commands on a Linux host.

Check CPU information:

```bash
lscpu
```

Check virtualization flags:

```bash
grep -E -m1 'vmx|svm' /proc/cpuinfo
```

Check available memory:

```bash
free -h
```

Check available storage:

```bash
df -h
```

Check block devices:

```bash
lsblk
```

Record the following information:

| Resource | Information to Record |
|---|---|
| CPU | Model and logical processor count |
| Virtualization | Intel VT-x or AMD-V availability |
| RAM | Total and available memory |
| Storage | Available disk capacity |
| Network | Available network interfaces |

### 🖆 Lab: Plan a Virtual Machine

Assume a physical host has:

* 16 logical CPU processors.
* 32 GB RAM.
* 500 GB available storage.

Plan three virtual machines:

| Virtual Machine | vCPU | RAM | Virtual Disk |
|---|---:|---:|---:|
| Linux Server | 2 | 4 GB | 40 GB |
| Windows Test | 4 | 8 GB | 80 GB |
| Database Server | 4 | 8 GB | 100 GB |

Calculate the total configured resources:

* Total vCPUs: 10.
* Total configured RAM: 20 GB.
* Total virtual disk capacity: 220 GB.

These are configured virtual resources, not a guarantee that the host can sustain every workload simultaneously.

### 🖆 Lab: Research Virtualization Platforms

Compare at least three platforms:

* KVM and QEMU.
* Oracle VirtualBox.
* VMware ESXi.

Compare their:

* Architecture.
* Host requirements.
* Management interfaces.
* Guest operating system support.
* Networking capabilities.
* Storage capabilities.
* Hardware passthrough support.

# 🗁 Troubleshooting Fundamentals

### 🖆 Virtualization Is Disabled

Possible causes:

* CPU does not support the required virtualization technology.
* Virtualization is disabled in BIOS or UEFI firmware.
* The current environment does not expose virtualization extensions.

### 🖆 Virtual Machine Is Slow

Investigate:

* CPU contention.
* Insufficient RAM.
* Host swapping.
* Storage I/O bottlenecks.
* Network throughput.
* Guest operating system configuration.

### 🖆 Virtual Machine Cannot Access the Network

Check:

* Virtual network adapter state.
* Virtual switch or bridge configuration.
* NAT configuration.
* DHCP availability.
* Guest IP configuration.
* Host firewall rules.

### 🖆 Insufficient Storage

Check:

* Physical disk capacity.
* Virtual disk provisioning.
* Snapshot growth.
* Unused virtual disks.
* Host filesystem capacity.

# 🗁 Best Practices

* Monitor host CPU, memory, storage, and network utilization.
* Allocate resources according to actual workload requirements.
* Avoid excessive overcommitment.
* Keep hypervisors and guest operating systems updated.
* Use appropriate virtual machine isolation.
* Maintain independent backups.
* Test recovery procedures.
* Document virtual machine configurations.
* Monitor storage capacity and snapshot growth.
* Apply access control to virtualization management interfaces.

# 🗁 Completion Criteria

You should be able to:

* Define virtualization and explain its purpose.
* Describe the role of a hypervisor.
* Identify the main components of a virtualized environment.
* Explain hardware-assisted virtualization.
* Distinguish virtualization, emulation, and simulation.
* Describe different virtualization types.
* Explain resource allocation and overcommitment.
* Identify virtualization benefits and limitations.
* Inspect hardware virtualization support on Linux.
* Plan resource allocation for multiple virtual machines.
