# Hypervisors

A hypervisor is a software or firmware layer that creates, runs, and manages virtual machines.

It allows multiple guest operating systems to share the physical resources of a computer while maintaining separate virtual hardware environments.

Hypervisors are fundamental to server virtualization, cloud infrastructure, development laboratories, and modern data centers.

# 🗁 What Is a Hypervisor?

A hypervisor is also called a Virtual Machine Monitor (VMM).

Its primary responsibility is to manage the execution of virtual machines and control how they access physical hardware resources.

A hypervisor provides virtualized resources such as:

* Virtual CPUs.
* Virtual memory.
* Virtual storage devices.
* Virtual network interfaces.
* Virtual input and output devices.
* Virtual firmware and hardware interfaces.

Each virtual machine interacts with these virtual resources as though it were running on a physical computer.

# 🗁 How a Hypervisor Works

A hypervisor sits between physical hardware and virtual machines, or operates through a host operating system depending on its architecture.

It manages resource allocation and mediates access to physical hardware.

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Hypervisor]

    B --> C[Virtual Machine 1]
    B --> D[Virtual Machine 2]
    B --> E[Virtual Machine 3]

    C --> F[Guest OS: Linux]
    D --> G[Guest OS: Windows]
    E --> H[Guest OS: Debian]

    F --> I[Applications]
    G --> J[Applications]
    H --> K[Applications]
```

### 🖆 CPU Management

The hypervisor schedules virtual CPU execution on physical CPU resources.

For example:

* A physical host has 8 logical processors.
* Virtual Machine 1 has 2 vCPUs.
* Virtual Machine 2 has 4 vCPUs.
* Virtual Machine 3 has 4 vCPUs.

The hypervisor determines when virtual CPUs execute on available physical processors.

Multiple virtual CPUs may share the same physical processing resources over time.

### 🖆 Memory Management

The hypervisor manages memory assigned to virtual machines.

It maintains the relationship between guest physical memory and actual host physical memory.

Memory management may involve:

* Memory allocation.
* Memory reclamation.
* Memory overcommitment.
* Memory ballooning.
* Memory swapping.
* Hardware-assisted address translation.

### 🖆 Storage Management

The hypervisor provides virtual storage devices to guest operating systems.

Virtual disks can be backed by:

* Disk image files.
* Logical volumes.
* Physical disks.
* Network storage.
* Storage pools.

### 🖆 Network Management

The hypervisor can provide virtual network interfaces and virtual switching capabilities.

These components allow virtual machines to communicate with other virtual machines, the host, and external networks.

# 🗁 Types of Hypervisors

Hypervisors are commonly classified into two categories:

* Type 1: Bare-metal hypervisors.
* Type 2: Hosted hypervisors.

The main difference is where the hypervisor operates in relation to the host operating system.

# 🗁 Type 1 Hypervisor

A Type 1 hypervisor runs directly on physical hardware without requiring a conventional host operating system beneath it.

It is commonly called a bare-metal hypervisor.

The hypervisor manages hardware resources and provides virtual machine environments.

### 🖆 Architecture

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Type 1 Hypervisor]

    B --> C[Virtual Machine 1]
    B --> D[Virtual Machine 2]
    B --> E[Virtual Machine 3]

    C --> F[Guest OS]
    D --> G[Guest OS]
    E --> H[Guest OS]

    F --> I[Applications]
    G --> J[Applications]
    H --> K[Applications]
```

### 🖆 Characteristics

* Runs directly on physical hardware.
* Manages virtual machine execution.
* Provides hardware resource allocation.
* Commonly used in server environments.
* Supports centralized infrastructure management.
* Can provide advanced networking and storage capabilities.

### 🖆 Examples

**VMware ESXi**

A bare-metal virtualization platform used in enterprise infrastructure.

**Microsoft Hyper-V**

Microsoft's hypervisor technology. On supported Windows Server deployments, Hyper-V runs using a Type 1 hypervisor architecture.

**Xen**

An open-source Type 1 hypervisor used in server and cloud environments.

**KVM**

Kernel-based Virtual Machine is a Linux kernel virtualization capability. It turns the Linux kernel into a hypervisor when the required hardware and software support is available.

KVM is commonly used with QEMU for virtual machine device emulation and management.

# 🗁 Type 2 Hypervisor

A Type 2 hypervisor runs as an application on top of an existing host operating system.

The host operating system manages physical hardware and provides services to the virtualization application.

### 🖆 Architecture

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Host Operating System]
    B --> C[Type 2 Hypervisor]

    C --> D[Virtual Machine 1]
    C --> E[Virtual Machine 2]

    D --> F[Guest OS: Linux]
    E --> G[Guest OS: Windows]

    F --> H[Applications]
    G --> I[Applications]
```

### 🖆 Characteristics

* Runs as an application on a host operating system.
* Uses host operating system services.
* Usually straightforward to install.
* Suitable for development and testing.
* Can share host resources with normal desktop applications.
* Performance depends partly on the host operating system and virtualization implementation.

### 🖆 Examples

**Oracle VirtualBox**

A desktop virtualization application that supports multiple guest operating systems.

**VMware Workstation**

A desktop virtualization product for creating and running virtual machines on supported host operating systems.

**Parallels Desktop**

A desktop virtualization solution commonly used on macOS.

# 🗁 Type 1 vs Type 2 Hypervisors

| Characteristic | Type 1 | Type 2 |
|---|---|---|
| Architecture | Runs directly on hardware | Runs on a host OS |
| Host OS dependency | No conventional host OS beneath it | Requires a host OS |
| Resource management | Hypervisor manages hardware resources | Uses host OS services and resources |
| Typical environment | Servers and data centers | Desktop computers and development systems |
| Deployment | Usually infrastructure-focused | Usually application-based |
| Management | Often centralized | Often local desktop management |
| Performance | Generally efficient for server workloads | Includes additional host OS overhead |
| Examples | ESXi, Xen, Hyper-V Server architecture | VirtualBox, VMware Workstation |

A Type 1 hypervisor is not automatically faster in every workload. Performance depends on hardware, drivers, configuration, device virtualization, and workload characteristics.

# 🗁 Hypervisor Responsibilities

### 🖆 Virtual Machine Lifecycle Management

A hypervisor or its management layer handles virtual machine operations such as:

* Creation.
* Configuration.
* Startup.
* Shutdown.
* Restart.
* Suspension.
* Deletion.

### 🖆 CPU Scheduling

The hypervisor determines when each virtual CPU can execute on physical CPU resources.

It must balance resource allocation among competing virtual machines.

### 🖆 Memory Isolation

Each virtual machine receives an isolated memory environment.

The hypervisor and hardware virtualization mechanisms help prevent one guest from directly accessing another guest's memory.

### 🖆 Device Virtualization

The hypervisor provides virtual devices to guest operating systems.

Examples include:

* Virtual network cards.
* Virtual storage controllers.
* Virtual display adapters.
* Virtual input devices.
* Virtual serial ports.

Some devices are emulated in software, while others use paravirtualized drivers or direct hardware assignment.

### 🖆 Resource Monitoring

Hypervisor management systems can monitor:

* CPU utilization.
* Memory consumption.
* Storage usage.
* Network throughput.
* Virtual machine health.
* Host resource pressure.

### 🖆 Security and Isolation

The hypervisor provides an important isolation boundary between virtual machines.

Security also depends on correct configuration, host security, management access controls, updates, and the hypervisor's implementation.

# 🗁 Hardware Virtualization Support

Modern processors provide hardware features that help hypervisors run virtual machines efficiently.

### 🖆 Intel VT-x

Intel VT-x provides hardware-assisted CPU virtualization.

It allows a hypervisor to control guest execution using dedicated processor virtualization mechanisms.

### 🖆 AMD-V

AMD-V provides hardware-assisted virtualization support on AMD processors.

### 🖆 Extended Page Tables

Intel Extended Page Tables (EPT) help virtualize memory address translation.

### 🖆 Nested Page Tables

AMD Nested Page Tables (NPT) provide hardware-assisted memory virtualization.

### 🖆 IOMMU

An Input-Output Memory Management Unit helps control device access to memory.

It is important for securely assigning physical devices to virtual machines.

# 🗁 Hypervisor Management Tools

Different hypervisors use different management interfaces and tools.

| Platform | Management Tools |
|---|---|
| KVM/QEMU | virsh, virt-manager, libvirt |
| VMware ESXi | ESXi Host Client, vCenter |
| Microsoft Hyper-V | Hyper-V Manager, PowerShell |
| Xen | xl, Xen management tools |
| VirtualBox | VirtualBox GUI, VBoxManage |

### 🖆 KVM and QEMU

KVM provides hardware-assisted virtualization through the Linux kernel.

QEMU provides machine emulation and virtual device functionality and commonly works with KVM to accelerate guest execution.

### 🖆 libvirt

libvirt is a virtualization management toolkit.

It provides a consistent interface for managing supported virtualization technologies.

### 🖆 virsh

`virsh` is a command-line tool for managing virtual machines through libvirt.

Examples:

List virtual machines:

```bash
virsh list --all
```

Start a virtual machine:

```bash
virsh start ubuntu-server
```

Shut down a virtual machine:

```bash
virsh shutdown ubuntu-server
```

Display virtual machine information:

```bash
virsh dominfo ubuntu-server
```

These commands require a configured libvirt environment and a matching virtual machine name.

# 🗁 Nested Virtualization

Nested virtualization means running a hypervisor inside a virtual machine.

The outer virtual machine acts as a host for another virtualization layer.

### 🖆 Architecture

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Outer Hypervisor]
    B --> C[Outer Virtual Machine]
    C --> D[Guest Operating System]
    D --> E[Nested Hypervisor]
    E --> F[Nested Virtual Machine]
    F --> G[Nested Guest OS]
```

### 🖆 Use Cases

* Hypervisor development.
* Virtualization testing.
* Training laboratories.
* Cloud infrastructure testing.
* Testing container and virtual machine platforms.

Nested virtualization requires compatible hardware, hypervisor support, and appropriate configuration.

# 🗁 Hypervisor Resource Overcommitment

Resource overcommitment occurs when the total resources configured for virtual machines exceed the physical resources available on the host.

### 🖆 CPU Overcommitment

A host with 8 logical processors may run multiple virtual machines with a combined configuration of 16 or more vCPUs.

This is possible because virtual CPUs are scheduled onto physical processors.

However, workloads that demand CPU time simultaneously may experience contention.

### 🖆 Memory Overcommitment

The total configured guest memory may exceed physical host memory when supported memory management mechanisms are used.

Possible mechanisms include:

* Memory ballooning.
* Memory compression.
* Host swapping.
* Memory reclamation.

Overcommitment should be monitored carefully because severe memory pressure can reduce performance significantly.

### 🖆 Storage Overcommitment

Thin-provisioned virtual disks can have a combined logical capacity greater than the physical storage currently allocated.

Administrators must monitor actual physical storage consumption to prevent storage exhaustion.

# 🗁 Hypervisor Security Considerations

Hypervisors are critical infrastructure components.

A vulnerability or misconfiguration can affect multiple virtual machines.

Important security practices include:

* Keep hypervisor software updated.
* Restrict management interface access.
* Use strong authentication.
* Apply role-based access control.
* Separate management networks from guest networks.
* Monitor administrative activity.
* Disable unnecessary services.
* Protect virtual machine images and snapshots.
* Secure backup repositories.
* Review device passthrough configurations.

### 🖆 Hypervisor Escape

Hypervisor escape is a security vulnerability that allows code running inside a guest environment to break out of its intended isolation boundary and interact with the host or other protected resources.

It is a serious virtualization security concern.

# 🗁 Practical Laboratory

### 🖆 Lab: Identify Virtualization Support

On Linux, inspect CPU information:

```bash
lscpu
```

Check virtualization flags:

```bash
grep -E -m1 'vmx|svm' /proc/cpuinfo
```

Check whether KVM device nodes are available:

```bash
ls -l /dev/kvm
```

Check KVM-related kernel modules:

```bash
lsmod | grep kvm
```

The output may include:

* `kvm_intel` for Intel processors.
* `kvm_amd` for AMD processors.

### 🖆 Lab: Inspect KVM and libvirt

Check whether QEMU is installed:

```bash
qemu-system-x86_64 --version
```

Check whether libvirt is installed:

```bash
virsh --version
```

List virtual machines:

```bash
virsh list --all
```

If the environment is configured, inspect a virtual machine:

```bash
virsh dominfo ubuntu-server
```

### 🖆 Lab: Compare Hypervisor Platforms

Research the following platforms:

1. KVM/QEMU.
2. VMware ESXi.
3. Microsoft Hyper-V.
4. Oracle VirtualBox.
5. Xen.

Create a comparison table containing:

* Hypervisor type.
* Architecture.
* Supported host environments.
* Management tools.
* Networking features.
* Storage capabilities.
* Hardware passthrough support.
* Common deployment scenarios.

# 🗁 Troubleshooting

### 🖆 Hardware Virtualization Is Unavailable

Possible causes:

* CPU does not support virtualization extensions.
* Virtualization is disabled in BIOS or UEFI.
* The host environment does not expose virtualization extensions.
* Another virtualization layer restricts nested virtualization.

### 🖆 KVM Cannot Access `/dev/kvm`

Investigate:

* Whether KVM kernel modules are loaded.
* Whether the CPU supports virtualization.
* Whether firmware virtualization is enabled.
* Whether the current user has permission to access the device.
* Whether the host environment permits KVM access.

### 🖆 Virtual Machine Performance Is Poor

Investigate:

* CPU scheduling contention.
* Insufficient guest memory.
* Host swapping.
* Storage I/O latency.
* Virtual network performance.
* Guest drivers and configuration.

### 🖆 Virtual Machine Cannot Start

Check:

* Available host memory.
* Available storage capacity.
* Virtual machine configuration.
* Hypervisor service status.
* Hardware compatibility.
* Virtual disk accessibility.
* Relevant hypervisor logs.

# 🗁 Best Practices

* Select a hypervisor based on workload and infrastructure requirements.
* Verify hardware virtualization support before deployment.
* Allocate CPU and memory according to workload needs.
* Monitor resource contention.
* Use appropriate virtual device drivers.
* Restrict access to hypervisor management interfaces.
* Keep hypervisors and management tools updated.
* Maintain independent backups.
* Document host and virtual machine configurations.
* Test recovery and migration procedures.

# 🗁 Completion Criteria

You should be able to:

* Define a hypervisor and explain its responsibilities.
* Explain Type 1 and Type 2 hypervisor architectures.
* Compare common hypervisor platforms.
* Describe CPU scheduling and memory management.
* Explain hardware-assisted virtualization.
* Understand nested virtualization.
* Explain resource overcommitment.
* Identify common hypervisor security concerns.
* Use basic KVM and libvirt management commands.
* Troubleshoot common hypervisor problems.
