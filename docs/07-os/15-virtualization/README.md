# Operating System Virtualization

Virtualization is the process of creating software-based representations of computing resources, such as hardware platforms, operating systems, storage devices, and networks.

It allows multiple isolated environments to share the physical resources of a computer while operating independently.

This section explores virtualization concepts, hypervisors, virtual machines, containers, virtual networking, virtual storage, and device passthrough.

# 🗁 Learning Objectives

By completing this section, you will understand:

* What virtualization is and why it is used.
* How hardware virtualization works.
* The role of hypervisors.
* Differences between Type 1 and Type 2 hypervisors.
* Virtual machine architecture and lifecycle.
* How containers differ from virtual machines.
* Virtual networking and storage.
* How physical devices can be assigned to virtual machines.
* Common virtualization use cases and operational considerations.

# 🗁 Curriculum Structure

| File | Topic |
|---|---|
| `01-virtualization-basics.md` | Virtualization fundamentals, benefits, architecture, and use cases |
| `02-hypervisors.md` | Hypervisor architecture, responsibilities, and implementations |
| `03-type-1-vs-type-2.md` | Comparison of bare-metal and hosted hypervisors |
| `04-vm.md` | Virtual machine architecture, configuration, and lifecycle |
| `05-containers.md` | Container architecture, isolation, images, and runtimes |
| `06-networking.md` | Virtual switches, bridges, adapters, and network modes |
| `07-storage.md` | Virtual disks, storage formats, snapshots, and provisioning |
| `08-device-passthrough.md` | Direct device assignment and hardware passthrough |

# 🗁 Virtualization Architecture

Virtualization introduces an abstraction layer between physical hardware and the operating environments that use it.

A typical virtual machine architecture looks like this:

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Hypervisor]
    B --> C[Virtual Machine 1]
    B --> D[Virtual Machine 2]
    B --> E[Virtual Machine 3]

    C --> F[Guest Operating System]
    D --> G[Guest Operating System]
    E --> H[Guest Operating System]

    F --> I[Applications]
    G --> J[Applications]
    H --> K[Applications]
```

The hypervisor manages access to physical resources and provides virtual hardware to each virtual machine.

# 🗁 Virtualization Technologies

### 🖆 Hardware Virtualization

Hardware virtualization allows a physical computer to host multiple virtual machines.

Each virtual machine receives virtualized resources such as:

* Virtual CPUs.
* Virtual memory.
* Virtual disks.
* Virtual network interfaces.
* Virtual firmware and hardware devices.

### 🖆 Operating System-Level Virtualization

Operating system-level virtualization isolates applications and their dependencies using containers.

Containers share the host operating system kernel while maintaining separate execution environments.

### 🖆 Application Virtualization

Application virtualization provides an isolated or abstracted environment for running applications without requiring traditional installation directly into the host operating system.

### 🖆 Storage Virtualization

Storage virtualization combines or abstracts physical storage resources into logical storage resources.

### 🖆 Network Virtualization

Network virtualization creates logical networks, switches, routers, and interfaces using software.

# 🗁 Virtualization vs Containers

| Characteristic | Virtual Machines | Containers |
|---|---|---|
| Isolation | Virtual hardware and guest OS | OS-level isolation |
| Kernel | Separate guest kernel | Shared host kernel |
| Resource overhead | Generally higher | Generally lower |
| Startup time | Usually slower | Usually faster |
| Operating system | Can run a different guest OS | Must be compatible with host kernel |
| Common use | Full OS environments | Application deployment |

Both technologies solve different problems and can be used together.

# 🗁 Popular Virtualization Platforms

Some widely used virtualization technologies include:

* KVM and QEMU.
* VMware ESXi.
* Microsoft Hyper-V.
* Oracle VirtualBox.
* Proxmox VE.
* Xen.
* Docker.
* LXC.

Each platform has different architecture, management capabilities, performance characteristics, and deployment requirements.

# 🗁 Practical Learning Environment

You can practice virtualization using:

* A Linux host with KVM and QEMU.
* Oracle VirtualBox.
* VMware Workstation.
* Microsoft Hyper-V on supported Windows editions.
* Proxmox VE on suitable hardware.
* Docker or Podman for container-based environments.

Before creating virtual machines, understand your physical system's CPU virtualization support, memory capacity, storage capacity, and network configuration.

# 🗁 Practical Exercises

1. Identify whether hardware virtualization is supported by your CPU.
2. Check whether virtualization extensions are enabled in firmware.
3. Install a desktop or server virtualization platform.
4. Create a virtual machine.
5. Install a guest operating system.
6. Configure virtual CPU, memory, and storage resources.
7. Test virtual networking.
8. Create and restore a virtual machine snapshot.
9. Compare virtual machines with containers.
10. Monitor host resource usage while running multiple virtual machines.

# 🗁 Prerequisites

A basic understanding of the following topics will help:

* CPU architecture.
* Memory management.
* Storage devices and filesystems.
* Operating system processes.
* Network interfaces and IP addressing.
* Linux or Windows administration.

# 🗁 Completion Criteria

You are ready to move forward when you can:

* Explain how virtualization abstracts physical hardware.
* Describe the responsibilities of a hypervisor.
* Distinguish Type 1 and Type 2 hypervisors.
* Create and manage a virtual machine.
* Explain the architectural differences between VMs and containers.
* Configure basic virtual networking and storage.
* Describe how device passthrough works.
