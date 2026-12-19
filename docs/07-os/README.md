# Operating Systems

Practical, structured notes for understanding, using, managing, securing, troubleshooting, and monitoring **operating systems and system-level technologies**.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Fundamentals|Operating system basics, kernel, user space, system calls, processes, threads, interrupts, drivers, and system architecture|
|02|Linux|Linux fundamentals, filesystem, users, permissions, processes, services, storage, networking, boot, packages, and monitoring|
|03|Windows|Windows architecture, filesystem, users, permissions, processes, services, PowerShell, networking, and administration|
|04|macOS|macOS architecture, filesystem, terminal, processes, services, networking, and development environment|
|05|Android|Android architecture, filesystem, ADB, application components, permissions, processes, lifecycle, and debugging|
|06|iOS|iOS architecture, filesystem and sandboxing, development, application lifecycle, permissions, privacy, and debugging|
|07|Filesystem|Files, directories, paths, file types, permissions, links, mounting, filesystem types, storage, and performance|
|08|Process|Process fundamentals, lifecycle, states, priority, signals, IPC, monitoring, and debugging|
|09|Services|Services, daemons, service lifecycle, discovery, startup, dependencies, and monitoring|
|10|Permissions|Access control, users, groups, file permissions, ACLs, privileges, and least-privilege principles|
|11|Storage|Storage devices, disks, partitions, volumes, mounting, filesystems, and disk monitoring|
|12|Networking|Network stack, interfaces, IP, routing, DNS, sockets, firewalls, and network debugging|
|13|Boot|Boot process, BIOS, UEFI, bootloaders, kernel loading, and system initialization|
|14|Security|Security models, access control, sandboxing, isolation, encryption, Secure Boot, and system hardening|
|15|Virtualization|Virtualization, hypervisors, virtual machines, containers, virtual networking, storage, and device passthrough|
|16|Monitoring|CPU, memory, storage, network, processes, system logs, and performance monitoring|

# 🗁 Structure

The notes begin with **operating system fundamentals**, followed by platform-specific knowledge for **Linux, Windows, macOS, Android, and iOS**.

The platform-independent sections then cover the major operating system subsystems: **filesystems, processes, services, permissions, storage, networking, boot, security, virtualization, and monitoring**.

This separation keeps operating-system-specific commands and implementation details inside their respective platform directories while keeping common concepts in reusable cross-platform sections.

Each topic is separated into focused notes for easier learning, reference, troubleshooting, and expansion.

# 🗁 Operating Systems

Operating systems are the foundation of modern computing. They manage hardware resources, execute applications, organize files, control processes, provide security boundaries, and enable communication between software and hardware.

This curriculum provides a practical and structured path to understanding operating systems, from fundamental concepts to system administration, security, virtualization, and performance monitoring.

The goal is not simply to learn how to use an operating system. It is to understand how operating systems work internally and how to administer, troubleshoot, secure, and optimize them.

# 🗁 Learning Objectives

By completing this curriculum, you should be able to:

* Explain operating system architecture and fundamental concepts.
* Understand the relationship between the kernel, user space, and hardware.
* Work confidently with Linux, Windows, macOS, Android, and iOS.
* Navigate filesystems, manage storage, and understand file permissions.
* Understand processes, threads, services, and their lifecycles.
* Configure networking and troubleshoot connectivity problems.
* Understand system startup, bootloaders, firmware, and initialization.
* Apply operating system security principles and access controls.
* Understand virtualization, hypervisors, virtual machines, and containers.
* Monitor system resources and investigate performance problems.

# 🗁 Curriculum Structure

The curriculum is organized into the following sections.

| Section | Topic | Main Focus |
|---|---|---|
| 01 | Fundamentals | OS concepts, kernel, system calls, processes, and architecture |
| 02 | Linux | Linux administration, filesystem, shell, services, and desktop environments |
| 03 | Windows | Windows architecture, administration, PowerShell, and system management |
| 04 | macOS | macOS architecture, filesystem, terminal, and development |
| 05 | Android | Android architecture, ADB, application components, and debugging |
| 06 | iOS | iOS architecture, development, application lifecycle, and security |
| 07 | Filesystem | Files, directories, paths, permissions, links, and storage |
| 08 | Process | Process lifecycle, states, priority, communication, and debugging |
| 09 | Services | Daemons, service lifecycle, discovery, startup, and monitoring |
| 10 | Permissions | Access control, users, groups, ACLs, and least privilege |
| 11 | Storage | Disks, partitions, volumes, mounting, and filesystems |
| 12 | Networking | Network stack, interfaces, IP, routing, DNS, sockets, and firewalls |
| 13 | Boot | BIOS, UEFI, bootloaders, kernel loading, and initialization |
| 14 | Security | Security models, sandboxing, isolation, encryption, and hardening |
| 15 | Virtualization | Hypervisors, virtual machines, containers, and virtual hardware |
| 16 | Monitoring | CPU, memory, storage, network, processes, logs, and performance |

# 🗁 Recommended Learning Sequence

Follow the numbered sections in their original order.

**Foundation**

Start with operating system fundamentals. Understand the responsibilities of an operating system, how the kernel interacts with hardware, and how applications request system resources.

**Platform Knowledge**

Study Linux, Windows, macOS, Android, and iOS. Compare their architectures, administration tools, filesystems, security models, and development environments.

**Core Operating System Concepts**

Explore filesystems, processes, services, permissions, storage, and networking. These concepts appear across different operating systems, although their implementations and tools vary.

**System Internals and Infrastructure**

Study boot processes, security mechanisms, virtualization, and system monitoring. These topics help connect the individual operating system components into a complete technical picture.

# 🗁 Practical Learning Approach

Use a combination of theory, terminal commands, graphical administration tools, and hands-on experiments.

Recommended practice environments:

* **Linux:** A physical Linux installation or virtual machine.
* **Windows:** Windows 10 or Windows 11, with PowerShell.
* **macOS:** A Mac environment for platform-specific exercises.
* **Android:** A physical Android device or Android Emulator with ADB.
* **iOS:** An Apple development environment with Xcode and an iOS Simulator.
* **Virtualization:** VirtualBox, VMware, KVM, or another suitable hypervisor.

For each topic:

* Understand the underlying concept.
* Identify the operating system components involved.
* Practice with relevant commands or graphical tools.
* Inspect system information and configuration.
* Perform a controlled experiment.
* Troubleshoot a realistic problem.
* Document what you learned.

# 🗁 Suggested Practical Projects

As you progress, build small projects that demonstrate your understanding.

| Project | Skills Practiced |
|---|---|
| Linux system inventory | Hardware and OS information gathering |
| User and permission management | Accounts, groups, ownership, and access control |
| System service configuration | Service creation, startup, and monitoring |
| Storage administration | Partitioning, formatting, and mounting |
| Network troubleshooting toolkit | IP configuration, DNS, routing, and connectivity |
| Automated system maintenance | Shell scripting and PowerShell |
| Virtual machine laboratory | Hypervisors, networking, and virtual storage |
| System monitoring dashboard | Resource usage, processes, logs, and performance |

# 🗁 Prerequisites

Basic computer literacy is sufficient to begin.

The following knowledge will make the learning process easier:

* Computer hardware fundamentals.
* Basic command-line usage.
* Basic networking concepts.
* Familiarity with files, folders, and applications.
* Basic programming knowledge for automation exercises.

You do not need to master all these topics before starting. Learn additional concepts as they become relevant.

# 🗁 Completion Criteria

You should consider this curriculum complete when you can:

* Explain the major components of an operating system.
* Describe how an application interacts with the kernel.
* Administer common operating system environments.
* Manage users, permissions, processes, services, and storage.
* Diagnose common boot, filesystem, networking, and performance issues.
* Explain operating system security and isolation mechanisms.
* Create and manage virtual machines and containers.
* Use system monitoring tools to identify resource bottlenecks.
* Perform practical system administration tasks independently.

# 🗁 Final Perspective

Operating systems connect computer hardware with the software that runs on it.

A strong understanding of operating systems improves your ability to work with application development, backend infrastructure, databases, networking, cybersecurity, cloud computing, DevOps, and system architecture.

Treat this curriculum as a practical engineering reference. Focus on understanding how things work internally rather than memorizing commands.
