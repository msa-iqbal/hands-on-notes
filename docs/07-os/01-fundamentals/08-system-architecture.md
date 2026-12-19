# System Architecture

System architecture describes how an operating system organizes its components, manages hardware resources, and provides services to applications.

It defines the internal structure of the operating system, including:

* Kernel organization.
* Process and thread management.
* Memory management.
* Device management.
* Filesystem management.
* System call interfaces.
* Inter-process communication.
* Security and protection mechanisms.

Operating system architecture influences performance, reliability, scalability, maintainability, security, and portability.

Understanding these architectural models helps explain why Linux, Windows, macOS, Android, and other operating systems use different internal designs.

# 🗁 What Is Operating System Architecture?

Operating system architecture is the structural design of an operating system and the relationships between its components.

It determines how system services are implemented and how different parts of the operating system communicate.

A simplified operating system structure:

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|       User-Space Libraries       |
+----------------------------------+
                 |
                 v
+----------------------------------+
|          System Calls            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|              Kernel              |
|                                  |
|  +----------------------------+  |
|  | Process Management         |  |
|  +----------------------------+  |
|  | Memory Management          |  |
|  +----------------------------+  |
|  | Filesystem Management      |  |
|  +----------------------------+  |
|  | Device Drivers             |  |
|  +----------------------------+  |
|  | Networking                 |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

This diagram represents a conceptual organization. Actual operating systems may distribute services differently.

### 🖆 Architectural Goals

Operating system architects typically consider several goals.

| Goal | Description |
|---|---|
| Performance | Minimize unnecessary execution and communication overhead |
| Reliability | Prevent failures and maintain system stability |
| Security | Restrict unauthorized access and protect resources |
| Modularity | Organize functionality into manageable components |
| Scalability | Support increasing workloads and hardware resources |
| Portability | Adapt the operating system to different hardware platforms |
| Maintainability | Simplify debugging, modification, and development |
| Extensibility | Allow new functionality to be introduced |

These goals sometimes conflict. For example, stronger isolation can improve security but introduce additional communication overhead.

# 🗁 Monolithic Kernel Architecture

A monolithic kernel places most operating system services inside a single kernel address space.

Core functionality such as process management, memory management, filesystems, networking, and device drivers executes in kernel mode.

### 🖆 Architecture

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|          System Calls            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|          Monolithic Kernel       |
|                                  |
|  +----------------------------+  |
|  | Process Management         |  |
|  +----------------------------+  |
|  | Memory Management          |  |
|  +----------------------------+  |
|  | Filesystem Management      |  |
|  +----------------------------+  |
|  | Networking                 |  |
|  +----------------------------+  |
|  | Device Drivers             |  |
|  +----------------------------+  |
|  | IPC and Scheduling         |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

Kernel components can communicate through direct function calls and shared kernel data structures.

### 🖆 Characteristics

* Most core operating system services execute in kernel space.
* Components share the kernel's privileged execution environment.
* Internal communication can be efficient.
* Kernel functionality is closely integrated.
* A faulty kernel component can affect the entire system.

### 🖆 Advantages

**High performance**

Kernel components can communicate directly without requiring frequent transitions between separate protection domains.

**Efficient integration**

Core services can access common kernel facilities and data structures.

**Direct hardware management**

Drivers and other kernel components can use privileged interfaces.

**Mature implementation**

Monolithic designs have been widely used and extensively optimized.

### 🖆 Disadvantages

**Large trusted code base**

A significant amount of code executes with kernel privileges.

**Fault impact**

A serious driver or kernel subsystem error can crash the entire operating system.

**Complex maintenance**

Closely integrated components can create dependencies that complicate modifications.

**Security implications**

A vulnerability in a privileged component can potentially compromise the entire kernel.

### 🖆 Examples

* Traditional UNIX kernels.
* Linux kernel architecture.
* BSD kernel architecture.

Linux is often described as a modular monolithic kernel because it combines a monolithic kernel architecture with dynamically loadable modules.

# 🗁 Microkernel Architecture

A microkernel architecture keeps only essential operating system mechanisms inside the kernel.

Other services execute as separate user-space processes, commonly called servers.

The microkernel provides basic functionality such as:

* Low-level address-space management.
* Thread and scheduling mechanisms.
* Inter-process communication.
* Basic interrupt handling.

Filesystems, network services, and many device drivers can execute outside the kernel.

### 🖆 Architecture

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|       User-Space Servers         |
|                                  |
|  +----------------------------+  |
|  | Filesystem Server          |  |
|  +----------------------------+  |
|  | Network Server             |  |
|  +----------------------------+  |
|  | Device Driver Servers      |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|            Microkernel           |
|                                  |
|  +----------------------------+  |
|  | Scheduling                 |  |
|  +----------------------------+  |
|  | IPC                        |  |
|  +----------------------------+  |
|  | Basic Memory Management    |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

Applications and servers communicate using controlled IPC mechanisms.

### 🖆 Characteristics

* A relatively small kernel.
* Many services execute in user space.
* Communication commonly relies on message passing.
* Services can have separate address spaces.
* Hardware access is mediated through appropriate kernel interfaces.

### 🖆 Advantages

**Fault isolation**

A failure in a user-space server does not necessarily crash the entire kernel.

**Smaller trusted kernel**

Less functionality executes with the highest privileges.

**Modularity**

Services can be developed and replaced more independently.

**Security**

Separate address spaces can reduce the impact of certain vulnerabilities.

**Maintainability**

Well-defined service interfaces can simplify component development.

### 🖆 Disadvantages

**Communication overhead**

Message passing and protection-domain transitions can introduce additional costs.

**Complex coordination**

Multiple independent servers must cooperate to provide complete operating system services.

**Performance considerations**

Frequent communication between services can affect latency and throughput.

### 🖆 Examples

* MINIX 3.
* QNX Neutrino.
* seL4.
* L4-family systems.

# 🗁 Hybrid Kernel Architecture

A hybrid kernel combines architectural ideas from monolithic and microkernel designs.

It uses selected microkernel-inspired concepts while retaining many operating system services inside privileged kernel space for performance and integration.

### 🖆 Architecture

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|       User-Space Services        |
+----------------------------------+
                 |
                 v
+----------------------------------+
|            Hybrid Kernel         |
|                                  |
|  +----------------------------+  |
|  | Process Management         |  |
|  +----------------------------+  |
|  | Memory Management          |  |
|  +----------------------------+  |
|  | Filesystems                |  |
|  +----------------------------+  |
|  | Device Drivers             |  |
|  +----------------------------+  |
|  | IPC and Scheduling         |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

The exact component placement varies between implementations.

### 🖆 Characteristics

* Combines multiple architectural approaches.
* May use message-passing concepts.
* Retains substantial functionality in kernel space.
* Supports modular subsystem organization.
* Attempts to balance performance and architectural separation.

### 🖆 Advantages

* Flexible architecture.
* Good integration between core services.
* Potentially efficient kernel communication.
* Support for modular system components.
* Ability to combine different design approaches.

### 🖆 Disadvantages

* Architectural complexity.
* Large privileged code base in many implementations.
* Fault isolation may be weaker than in a strict microkernel.
* Component boundaries can become difficult to maintain.

### 🖆 Examples

* Windows NT architecture.
* Apple XNU kernel.

Windows NT and XNU are commonly described as hybrid designs, although their internal architectures differ substantially.

# 🗁 Modular Kernel Architecture

A modular kernel divides functionality into independently organized components.

Modules can extend kernel functionality without requiring every component to be permanently compiled into the core kernel image.

Linux is a prominent example.

### 🖆 Architecture

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Core Kernel          |
|                                  |
|  +----------------------------+  |
|  | Process Management         |  |
|  +----------------------------+  |
|  | Memory Management          |  |
|  +----------------------------+  |
|  | Core Kernel Services       |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|       Loadable Modules           |
|                                  |
|  +----------------------------+  |
|  | Storage Drivers            |  |
|  +----------------------------+  |
|  | Network Drivers            |  |
|  +----------------------------+  |
|  | Filesystem Modules         |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

Modules use kernel-provided interfaces to register functionality and interact with core subsystems.

### 🖆 Characteristics

* Kernel functionality is divided into components.
* Modules can be loaded dynamically.
* Dependencies can be managed by the module system.
* Components still commonly execute in kernel space.
* The kernel can support hardware without embedding every driver directly into its core image.

### 🖆 Advantages

**Extensibility**

New drivers and supported functionality can be introduced through modules.

**Flexible deployment**

Modules can be loaded when required.

**Reduced static kernel size**

Some functionality does not need to be built directly into the kernel image.

**Maintainability**

Modular boundaries can improve organization and development.

### 🖆 Disadvantages

* Modules share kernel privileges.
* A faulty module can crash the kernel.
* Dependency management can become complicated.
* Module compatibility and signing requirements must be considered.

### 🖆 Linux Kernel Modules

Useful commands:

```bash
# List loaded modules
lsmod

# Inspect module information
modinfo e1000e

# Load a module
sudo modprobe module_name

# Remove a module
sudo modprobe -r module_name

# Inspect module dependencies
modprobe --show-depends module_name
```

# 🗁 Layered Operating System Architecture

A layered architecture organizes operating system functionality into hierarchical levels.

Each layer provides services to the layer above it and uses services from the layer below it.

### 🖆 Architecture

```text
+----------------------------------+
|          User Applications       |
+----------------------------------+
                 |
                 v
+----------------------------------+
|        User Interface Layer       |
+----------------------------------+
                 |
                 v
+----------------------------------+
|        System Service Layer       |
+----------------------------------+
                 |
                 v
+----------------------------------+
|       Process and Memory Layer    |
+----------------------------------+
                 |
                 v
+----------------------------------+
|          Device Layer             |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Hardware              |
+----------------------------------+
```

The exact number and responsibilities of layers depend on the operating system design.

### 🖆 Characteristics

* Components are organized into logical levels.
* Each layer has defined responsibilities.
* Higher layers depend on lower layers.
* Interfaces separate implementation details.
* Dependencies can be easier to understand.

### 🖆 Advantages

* Clear separation of responsibilities.
* Easier architectural reasoning.
* Better organization.
* Simplified testing of individual layers.
* Potentially easier maintenance.

### 🖆 Disadvantages

* Strict layering can introduce unnecessary overhead.
* Some operations may require traversing multiple layers.
* Real operating systems often need exceptions to strict layer boundaries.
* Designing appropriate interfaces can be difficult.

### 🖆 Examples

The layered approach appears in educational operating system designs and in various real-world operating system subsystems.

Modern operating systems frequently use layered organization within broader architectures rather than following one strict global layering model.

# 🗁 Exokernel Architecture

An exokernel is an operating system architecture that attempts to minimize abstraction imposed by the kernel.

Instead of providing a large collection of high-level abstractions, the kernel securely allocates and protects hardware resources.

Applications or library operating systems can implement higher-level abstractions according to their requirements.

### 🖆 Architecture

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
                 |
                 v
+----------------------------------+
|       Library Operating Systems  |
|                                  |
|  +----------------------------+  |
|  | Filesystem Abstractions    |  |
|  +----------------------------+  |
|  | Memory Abstractions        |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Exokernel            |
|                                  |
|  +----------------------------+  |
|  | Resource Protection        |  |
|  +----------------------------+  |
|  | Resource Allocation        |  |
|  +----------------------------+  |
|  | Secure Hardware Access     |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

### 🖆 Characteristics

* Minimal kernel abstraction.
* Explicit resource management.
* Application-specific library operating systems.
* Strong emphasis on secure resource allocation.
* Greater flexibility for specialized applications.

### 🖆 Advantages

* High flexibility.
* Potentially reduced abstraction overhead.
* Application-specific resource management.
* Greater control over hardware resources.

### 🖆 Disadvantages

* More responsibility for application developers.
* Increased implementation complexity.
* Less convenient general-purpose application development.
* Limited adoption compared with conventional kernel designs.

### 🖆 Example

MIT's Exokernel research project is a prominent example of this architectural approach.

# 🗁 Client-Server Operating System Architecture

Client-server architecture organizes operating system functionality into clients and servers.

A client requests services, while a server performs the requested operations.

In microkernel-based systems, operating system services may be implemented as independent server processes.

### 🖆 Architecture

```text
+-------------------+
|   Application A   |
+-------------------+
          |
          | Request
          v
+-------------------+
|   File Server     |
+-------------------+
          |
          | Response
          v
+-------------------+
|   Application A   |
+-------------------+
```

Multiple clients can communicate with shared service processes.

### 🖆 Characteristics

* Services are exposed through defined interfaces.
* Clients request operations from servers.
* IPC enables communication.
* Services can be separated into independent components.
* Service availability and failure handling become important.

### 🖆 Advantages

* Service modularity.
* Controlled communication.
* Potential fault isolation.
* Independent service development.
* Reusable service components.

### 🖆 Disadvantages

* Communication overhead.
* More complicated service coordination.
* Dependency on server availability.
* Additional failure-handling requirements.

# 🗁 Real-Time Operating System Architecture

A Real-Time Operating System (RTOS) is designed to provide predictable response times and meet timing constraints.

The primary concern is not simply maximum throughput, but whether important operations complete within their required deadlines.

### 🖆 Architecture

```text
+----------------------------------+
|       Real-Time Applications      |
+----------------------------------+
                 |
                 v
+----------------------------------+
|        RTOS API and Services      |
+----------------------------------+
                 |
                 v
+----------------------------------+
|           RTOS Kernel             |
|                                  |
|  +----------------------------+  |
|  | Real-Time Scheduler        |  |
|  +----------------------------+  |
|  | Interrupt Management       |  |
|  +----------------------------+  |
|  | Synchronization            |  |
|  +----------------------------+  |
|  | Timer Management           |  |
|  +----------------------------+  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|       Embedded Hardware           |
+----------------------------------+
```

### 🖆 Characteristics

* Predictable scheduling behavior.
* Priority-based execution.
* Low and controlled interrupt latency.
* Deterministic synchronization mechanisms.
* Deadline-aware application design.

### 🖆 Hard Real-Time Systems

Hard real-time systems have strict deadlines.

Missing a deadline may result in system failure or unacceptable consequences.

Examples:

* Certain aircraft control systems.
* Industrial protection systems.
* Critical embedded control applications.

### 🖆 Soft Real-Time Systems

Soft real-time systems tolerate occasional deadline misses, although performance or quality may degrade.

Examples:

* Multimedia playback.
* Video conferencing.
* Interactive audio applications.

### 🖆 RTOS Examples

* FreeRTOS.
* Zephyr.
* QNX.
* VxWorks.
* RTEMS.

# 🗁 Architecture Comparison

Different architectural models optimize different properties.

### 🖆 Comparison Table

| Architecture | Kernel Organization | Main Strength | Main Trade-off |
|---|---|---|---|
| Monolithic | Most services in kernel space | Efficient internal communication | Large privileged code base |
| Microkernel | Minimal kernel with user-space servers | Isolation and modularity | IPC overhead |
| Hybrid | Combines kernel and microkernel concepts | Flexibility and integration | Architectural complexity |
| Modular | Core kernel with loadable components | Extensibility | Modules retain kernel privileges |
| Layered | Hierarchical organization | Separation of responsibilities | Layering overhead |
| Exokernel | Minimal resource-protection kernel | Application flexibility | Greater developer responsibility |
| Client-server | Services exposed through server interfaces | Service separation | Communication and coordination costs |
| Real-time | Designed around predictable execution | Deadline-oriented behavior | Design constraints and complexity |

These categories are not mutually exclusive in every implementation. A real operating system may combine several architectural ideas.

# 🗁 Operating System Architecture Examples

Understanding real operating systems helps connect theoretical models to practical implementations.

### 🖆 Linux

Linux uses a modular monolithic kernel architecture.

Its major components include:

* Process scheduler.
* Virtual memory subsystem.
* Virtual filesystem.
* Networking stack.
* Device drivers.
* Loadable kernel modules.
* System call interface.

Explore Linux kernel directories:

```bash
ls /usr/src/
```

When kernel source is installed, important directories include:

```text
arch/
block/
drivers/
fs/
include/
init/
kernel/
mm/
net/
security/
```

Each directory contains code associated with a particular kernel subsystem or architecture.

### 🖆 Windows

Windows uses the Windows NT architecture, commonly characterized as a hybrid kernel design.

Important components include:

* Hardware Abstraction Layer.
* Executive services.
* Kernel.
* Device drivers.
* User-mode subsystems.
* System service interfaces.

Windows separates user-mode and kernel-mode execution.

This separation supports process isolation and controlled access to privileged operations.

### 🖆 macOS

macOS uses the XNU kernel.

XNU combines:

* Mach components.
* BSD components.
* I/O Kit infrastructure.

It is commonly described as a hybrid kernel.

Its architecture integrates process management, virtual memory, networking, and hardware management.

### 🖆 Android

Android uses the Linux kernel as its kernel foundation.

Its broader architecture includes:

* Linux kernel.
* Hardware Abstraction Layer.
* Native libraries.
* Android Runtime.
* Java API framework.
* System applications.

Android therefore combines a Linux-based kernel with specialized operating system services and application frameworks.

### 🖆 iOS

iOS uses Apple's XNU kernel foundation.

Its operating system architecture includes:

* Kernel and hardware-management facilities.
* Core operating system services.
* Media frameworks.
* Application frameworks.
* User-facing application services.

It applies strong application sandboxing and platform security mechanisms.

# 🗁 User Mode and Kernel Mode Architecture

Modern operating systems commonly separate execution into user mode and kernel mode.

This separation provides protection between applications and privileged operating system operations.

### 🖆 User Mode

Applications and many system services execute in user mode.

User-mode programs have restricted access to hardware and kernel memory.

They request privileged operations through system calls and other controlled interfaces.

Examples:

* Web browsers.
* Text editors.
* Command-line applications.
* Ordinary user-space services.

### 🖆 Kernel Mode

The kernel executes in a privileged processor mode.

It can manage hardware resources and perform operations unavailable to ordinary applications.

Examples:

* Memory management.
* Process scheduling.
* Interrupt handling.
* Device management.
* Kernel networking.

### 🖆 Mode Transition

```text
+-----------------------------+
|          User Mode          |
|                             |
|        Application          |
+-----------------------------+
              |
              | System Call
              v
+-----------------------------+
|         Kernel Mode         |
|                             |
|        Kernel Service       |
+-----------------------------+
              |
              | Return
              v
+-----------------------------+
|          User Mode          |
|                             |
|        Application          |
+-----------------------------+
```

Mode transitions provide controlled access to privileged services.

# 🗁 System Architecture and Performance

Architecture affects how operating systems use CPU, memory, storage, and communication resources.

### 🖆 Kernel Communication Overhead

A monolithic kernel can use direct function calls between kernel subsystems.

A microkernel may use IPC between separate servers.

The latter can introduce additional communication and scheduling overhead, although modern implementations can optimize these paths.

### 🖆 Memory Overhead

Separate address spaces and independent service processes require memory-management resources.

A monolithic architecture may share more internal kernel data structures, while microkernel-based architectures can provide stronger memory isolation.

### 🖆 Context Switching

Communication between user-space servers may require additional context switches.

However, the actual performance difference depends on implementation, hardware, scheduling, and workload.

### 🖆 Fault Isolation

Moving services into separate protection domains can prevent certain failures from propagating.

This can improve system reliability, but it also requires mechanisms to recover failed services and maintain consistency.

### 🖆 Scalability

An architecture must support increasing numbers of:

* CPU cores.
* Processes and threads.
* Hardware devices.
* Network connections.
* Concurrent operations.

Scalability depends on synchronization design, resource management, subsystem organization, and hardware support.

# 🗁 Choosing an Operating System Architecture

There is no universally optimal architecture.

The appropriate design depends on the system's requirements.

### 🖆 General-Purpose Operating Systems

General-purpose operating systems commonly balance:

* Performance.
* Hardware compatibility.
* Application support.
* Security.
* Resource management.
* Maintainability.

Linux, Windows, and macOS use different approaches to achieve these goals.

### 🖆 Embedded Systems

Embedded operating systems may prioritize:

* Predictable timing.
* Small memory footprint.
* Hardware-specific integration.
* Low power consumption.
* Reliability.

### 🖆 Safety-Critical Systems

Safety-critical systems may prioritize:

* Strong isolation.
* Predictable behavior.
* Verification.
* Controlled failure modes.
* Minimal trusted computing base.

### 🖆 Research and Specialized Systems

Research operating systems may experiment with:

* Exokernel designs.
* Capability-based security.
* Distributed kernel services.
* Unusual scheduling architectures.
* Application-specific resource management.

# 🗁 Practical Exercises

### 🖆 Exercise: Explore Linux Kernel Organization

Inspect:

```bash
ls /usr/src/
```

If kernel source is available, investigate:

```text
kernel/
mm/
fs/
drivers/
net/
arch/
```

Write down the purpose of each subsystem.

### 🖆 Exercise: Inspect Kernel Configuration

Inspect the running kernel:

```bash
uname -a
```

Check the kernel configuration when available:

```bash
zcat /proc/config.gz
```

Some distributions provide configuration files at:

```bash
/boot/config-$(uname -r)
```

Investigate options related to:

* Loadable modules.
* Process scheduling.
* Memory management.
* Filesystems.
* Networking.
* Device drivers.

### 🖆 Exercise: Compare Kernel Architectures

Research Linux, MINIX 3, QNX, and Windows NT.

Compare:

* Kernel responsibilities.
* Driver execution environment.
* IPC mechanisms.
* Fault isolation.
* Modularity.

### 🖆 Exercise: Explore Linux Kernel Modules

Execute:

```bash
lsmod
modinfo module_name
```

Identify which functionality is implemented through loadable modules.

### 🖆 Exercise: Explore User and Kernel Interfaces

Use:

```bash
strace ls /
```

Observe the system calls used by a user-space program to interact with the kernel.

### 🖆 Exercise: Draw an Operating System Architecture

Create diagrams representing:

* Monolithic architecture.
* Microkernel architecture.
* Hybrid architecture.
* Modular architecture.
* Layered architecture.

Identify where process management, memory management, filesystems, and device drivers execute.

# 🗁 Common Misconceptions

### 🖆 Linux Is a Microkernel

Incorrect. Linux is generally classified as a monolithic kernel with modular capabilities.

### 🖆 A Modular Kernel Is Automatically a Microkernel

Incorrect. Modularity describes component organization, while microkernel architecture concerns which services remain in the privileged kernel.

### 🖆 Hybrid Kernels Have No Kernel-Space Drivers

Incorrect. Hybrid architectures may retain substantial driver functionality inside kernel space.

### 🖆 Microkernels Are Always Slower

Incorrect. Microkernel performance depends on implementation, IPC design, scheduling, hardware, and workload.

### 🖆 Every Operating System Uses One Pure Architecture

Incorrect. Modern operating systems often combine ideas from multiple architectural approaches.

### 🖆 Kernel Architecture and Operating System Distribution Are the Same

Incorrect. Kernel architecture describes the internal organization of the kernel, while a distribution packages the kernel with system utilities, libraries, services, and applications.

# 🗁 Knowledge Check

1. What is operating system architecture?
2. What factors influence architectural design?
3. What is a monolithic kernel?
4. Why is Linux classified as a modular monolithic kernel?
5. What is a microkernel?
6. Why do microkernels move services into user space?
7. What are the advantages and disadvantages of microkernel architecture?
8. What is a hybrid kernel?
9. How does modular kernel architecture work?
10. What is the purpose of a layered operating system?
11. What is an exokernel?
12. How does client-server architecture organize services?
13. What makes a real-time operating system different?
14. What is the difference between hard and soft real-time systems?
15. How does Windows NT organize its kernel components?
16. What is the XNU kernel?
17. What is the relationship between Android and Linux?
18. Why are user mode and kernel mode separated?
19. How can kernel architecture influence performance?
20. Why is fault isolation important?
21. Are operating system architectural models mutually exclusive?
22. How can you inspect the Linux kernel source organization?

# 🗁 Key Takeaways

* Operating system architecture defines the internal organization of system components.
* Monolithic kernels place most core services inside kernel space.
* Microkernels keep essential mechanisms in the kernel and move many services into user space.
* Hybrid kernels combine ideas from different architectural approaches.
* Modular kernels support independently organized and loadable components.
* Layered architecture organizes functionality into hierarchical levels.
* Exokernels minimize kernel abstractions and expose protected hardware resources.
* Client-server architecture organizes functionality around service requests.
* Real-time operating systems prioritize predictable execution and deadline requirements.
* Linux is a modular monolithic kernel.
* Windows NT and Apple's XNU are commonly described as hybrid architectures.
* User mode and kernel mode provide separate execution privilege levels.
* Architectural choices influence performance, security, reliability, scalability, and maintainability.

# 🗁 Further Reading

* [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
* [Linux Kernel Documentation](https://docs.kernel.org/)
* [Linux Kernel Source Code](https://github.com/torvalds/linux)
* [MINIX 3](https://www.minix3.org/)
* [seL4 Documentation](https://docs.sel4.systems/)
* [QNX Documentation](https://www.qnx.com/developers/docs/)
* [Microsoft: Windows Architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/)
* [Apple: XNU Kernel Source](https://github.com/apple-oss-distributions/xnu)
* [Android Platform Architecture](https://source.android.com/docs/core/architecture)
* [FreeRTOS Documentation](https://www.freertos.org/Documentation/RTOS_book.html)
* [MIT Exokernel Project](https://pdos.csail.mit.edu/6.828/2000/projects/exo/)
