# Operating System Basics

An operating system (OS) is system software that manages computer hardware and provides an environment in which applications and users can execute tasks.

It acts as an intermediary between application software and physical hardware. Instead of requiring every application to communicate directly with processors, memory, storage devices, and peripherals, the operating system provides standardized interfaces and manages access to these resources.

Understanding operating system fundamentals is essential for software development, system administration, performance engineering, cybersecurity, and infrastructure management.

# 🗁 What Is an Operating System?

An operating system is a collection of software components responsible for managing hardware resources and providing common services to application programs.

Its primary responsibilities include:

* **Process management:** Creating, scheduling, executing, and terminating processes.
* **Memory management:** Allocating, tracking, protecting, and reclaiming memory.
* **File management:** Organizing files, directories, and storage operations.
* **Device management:** Controlling hardware devices through device drivers.
* **Security and protection:** Managing identities, permissions, isolation, and access control.
* **Networking:** Providing communication mechanisms and network protocol implementations.
* **User interaction:** Providing command-line interfaces and graphical environments.
* **Resource allocation:** Coordinating access to limited hardware resources.

An operating system makes hardware usable by providing abstractions that hide many hardware-specific implementation details.

# 🗁 Why Do We Need an Operating System?

Without an operating system, application developers would need to handle many low-level hardware operations themselves.

For example, an application that reads a file would potentially need to understand:

* The physical storage device.
* The storage controller.
* The filesystem format.
* Block allocation and addressing.
* Hardware communication protocols.
* Error handling and device-specific behavior.

An operating system centralizes these responsibilities and exposes higher-level interfaces.

### 🖆 Hardware Abstraction

Hardware abstraction provides a consistent interface for interacting with different hardware devices.

For example, an application can read a file through standard file operations without knowing whether the file is stored on:

* A SATA hard disk.
* An NVMe SSD.
* A USB storage device.
* A network filesystem.

The operating system and its underlying components handle the hardware-specific implementation.

### 🖆 Resource Sharing

Multiple applications can use the same hardware resources without directly coordinating with one another.

For example:

* Multiple processes share CPU execution time.
* Applications receive separate virtual memory spaces.
* Multiple programs access files through filesystem interfaces.
* Network applications share network interfaces.

The operating system coordinates resource allocation and access.

### 🖆 Security and Protection

The operating system enforces boundaries between users, applications, and hardware resources.

Examples include:

* User authentication.
* File and directory permissions.
* Process isolation.
* Memory protection.
* Privileged operations.
* Access restrictions on hardware devices.

These mechanisms reduce the possibility of one application interfering with another or accessing resources without authorization.

# 🗁 Core Components of an Operating System

An operating system consists of multiple cooperating components. Their organization differs between operating system architectures.

### 🖆 Kernel

The kernel is the central component responsible for managing hardware resources and providing essential operating system services.

Its responsibilities commonly include:

* CPU scheduling.
* Memory management.
* Process management.
* Device management.
* Interrupt handling.
* System call processing.

The kernel executes with elevated privileges and has access to protected hardware and memory resources.

### 🖆 System Libraries

System libraries provide reusable functions and APIs that applications use to access operating system services.

For example, a program may use a standard library function to open a file. That library can eventually invoke an operating system system call.

On Linux, the GNU C Library (glibc) is a common implementation of the C standard library and provides wrappers for many system calls.

### 🖆 System Utilities

System utilities are programs that help users and administrators manage the operating system.

Examples include:

* File management utilities.
* Process monitoring tools.
* Disk management tools.
* Network configuration tools.
* User administration commands.
* System diagnostic utilities.

Linux examples include `ls`, `ps`, `top`, `df`, and `ip`.

### 🖆 User Interface

The user interface provides mechanisms for interacting with the operating system.

Two common interface categories are:

**Command-Line Interface (CLI)**

Users interact with the operating system by entering text commands.

Examples:

* Bash.
* Zsh.
* PowerShell.
* Windows Command Prompt.

**Graphical User Interface (GUI)**

Users interact through graphical elements such as windows, menus, icons, buttons, and pointers.

Examples:

* GNOME.
* KDE Plasma.
* Windows desktop environment.
* macOS desktop environment.

### 🖆 Device Drivers

Device drivers allow the operating system to communicate with hardware devices.

A driver translates operating system requests into device-specific operations.

Examples include:

* Graphics drivers.
* Network interface drivers.
* Audio drivers.
* Storage controller drivers.
* USB device drivers.

Some operating systems execute many drivers inside the kernel, while others support additional driver execution models.

# 🗁 How an Operating System Works

An operating system coordinates interactions between applications, system software, and hardware.

A simplified execution flow looks like this:

```text
+-------------------------------+
|             User              |
+-------------------------------+
               |
               v
+-------------------------------+
|       Applications            |
|  Browser, Editor, Database    |
+-------------------------------+
               |
               v
+-------------------------------+
|     System Libraries / APIs   |
+-------------------------------+
               |
               v
+-------------------------------+
|         System Calls          |
+-------------------------------+
               |
               v
+-------------------------------+
|            Kernel             |
|                               |
| Process | Memory | Filesystem |
| Drivers | Network | Security  |
+-------------------------------+
               |
               v
+-------------------------------+
|           Hardware            |
| CPU | RAM | Disk | Network    |
+-------------------------------+
```

This diagram represents a simplified conceptual model. Actual operating systems may have additional layers, services, and communication mechanisms.

### 🖆 Example: Reading a File

Consider an application that needs to read a file.

A simplified sequence is:

1. The application requests access to a file.
2. A system library provides the relevant API.
3. The library invokes an operating system system call.
4. The kernel validates the request and checks permissions.
5. The filesystem resolves the file and determines where its data is stored.
6. The storage subsystem retrieves the required data, potentially through a device driver.
7. The kernel makes the data available to the application.
8. The application receives the result.

The application does not need to communicate directly with the storage hardware.

# 🗁 Major Functions of an Operating System

### 🖆 Process Management

A process is an executing instance of a program.

The operating system manages the lifecycle of processes, including:

* Process creation.
* Process scheduling.
* Process execution.
* Process synchronization.
* Inter-process communication.
* Process termination.

For example, when a user launches a browser, the operating system creates one or more processes to execute its functionality.

### 🖆 Memory Management

The operating system manages the allocation and protection of memory.

Important responsibilities include:

* Allocating memory to processes.
* Reclaiming unused memory.
* Maintaining virtual address spaces.
* Translating virtual addresses into physical addresses.
* Protecting memory between processes.
* Supporting virtual memory and paging.

Virtual memory allows processes to operate within their own address spaces rather than directly managing physical RAM.

### 🖆 File System Management

The operating system provides mechanisms for organizing and accessing stored data.

Common filesystem operations include:

* Creating files.
* Reading files.
* Writing files.
* Renaming files.
* Deleting files.
* Creating directories.
* Managing permissions.
* Mounting storage filesystems.

Different operating systems support different filesystem implementations.

Examples include:

* NTFS.
* FAT32.
* exFAT.
* ext4.
* XFS.
* Btrfs.
* APFS.

### 🖆 Device Management

The operating system coordinates hardware devices and provides interfaces for accessing them.

It handles device discovery, driver communication, I/O requests, and device resource allocation.

### 🖆 CPU Scheduling

A CPU can execute only a limited number of instruction streams simultaneously per processing core.

The operating system scheduler determines which eligible process or thread receives CPU execution time.

Scheduling helps provide:

* Responsiveness.
* Fairness.
* Efficient CPU utilization.
* Priority-based execution.
* Concurrency.

### 🖆 Security Management

Operating systems implement security mechanisms to control access to resources.

Examples include:

* User accounts.
* Authentication.
* Authorization.
* Privilege levels.
* File permissions.
* Process isolation.
* Security policies.

### 🖆 Networking

Operating systems provide networking capabilities that applications use to communicate.

Typical networking responsibilities include:

* Network interface management.
* IP configuration.
* Routing.
* Transport protocols.
* Socket interfaces.
* Firewall integration.
* Network diagnostics.

For example, a web browser uses operating system networking facilities to communicate with remote web servers.

# 🗁 Types of Operating Systems

Operating systems can be classified according to their design, workload, and intended environment.

### 🖆 Batch Operating Systems

A batch operating system processes groups of jobs without requiring continuous user interaction.

Jobs are submitted and executed according to predefined processing rules.

Characteristics:

* Jobs are collected into batches.
* Processing is often automated.
* User interaction during execution is limited.
* Suitable for repetitive workloads.

Examples of batch-oriented workloads include payroll processing and large-scale data processing.

### 🖆 Time-Sharing Operating Systems

A time-sharing operating system allows multiple users or processes to share computing resources.

The CPU scheduler allocates execution time to different tasks, creating the appearance that multiple programs are running simultaneously.

Characteristics:

* Interactive operation.
* CPU time allocation.
* Multiple concurrent users or processes.
* Emphasis on responsiveness.

UNIX systems are historically important examples of time-sharing operating systems.

### 🖆 Multiprogramming Operating Systems

Multiprogramming allows multiple programs to remain in memory so the CPU can execute another program when the current one is waiting for an event, such as I/O completion.

The objective is to improve CPU utilization.

### 🖆 Multitasking Operating Systems

Multitasking allows multiple tasks to make progress during overlapping periods.

On a single-core processor, tasks generally share CPU time through scheduling. On a multicore processor, multiple tasks may execute simultaneously.

Examples include:

* Windows.
* Linux.
* macOS.

### 🖆 Multiprocessing Operating Systems

Multiprocessing operating systems support systems with multiple processing units or CPU cores.

They distribute execution across available processors to improve throughput and performance.

### 🖆 Real-Time Operating Systems

A real-time operating system (RTOS) is designed to provide predictable responses within specified timing constraints.

Real-time correctness depends not only on producing the correct result but also on producing it within the required deadline.

Two common categories are:

**Hard Real-Time Systems**

Missing a deadline can result in system failure or unacceptable consequences.

Examples include certain:

* Aircraft control systems.
* Industrial safety systems.
* Critical medical control systems.

**Soft Real-Time Systems**

Missing a deadline reduces quality or performance but does not necessarily cause complete system failure.

Examples include:

* Multimedia playback.
* Audio processing.
* Video streaming.

Examples of RTOS implementations include FreeRTOS, Zephyr, and QNX.

### 🖆 Distributed Operating Systems

A distributed operating system coordinates resources across multiple interconnected computers.

Its goal may include providing a unified environment for distributed computation and resource management.

Distributed systems should not automatically be considered distributed operating systems. Many distributed applications run on ordinary networked operating systems.

### 🖆 Embedded Operating Systems

Embedded operating systems are designed for devices with specific functions and resource constraints.

Examples include:

* Routers.
* Smart appliances.
* Industrial controllers.
* Automotive systems.
* IoT devices.

Some embedded devices use full operating systems, while others use an RTOS or run directly on firmware.

### 🖆 Mobile Operating Systems

Mobile operating systems are designed for smartphones, tablets, and related mobile devices.

They typically provide:

* Touch-oriented interfaces.
* Application lifecycle management.
* Power management.
* Wireless connectivity.
* Application sandboxing.
* Mobile hardware integration.

Examples include Android and iOS.

# 🗁 Kernel Mode and User Mode

Modern general-purpose operating systems commonly use CPU privilege levels to separate privileged operating system operations from ordinary application execution.

Two important execution modes are kernel mode and user mode.

### 🖆 Kernel Mode

Kernel mode is a privileged execution mode in which the kernel can perform protected operations and access resources unavailable to ordinary applications.

Typical kernel-mode responsibilities include:

* Managing hardware.
* Handling interrupts.
* Managing page tables.
* Executing privileged instructions.
* Managing kernel memory.
* Controlling low-level system resources.

A kernel defect can affect the stability of the entire operating system.

### 🖆 User Mode

User mode is a restricted execution mode in which ordinary applications execute.

Applications cannot directly perform arbitrary privileged operations.

Instead, they request operating system services through controlled interfaces such as system calls.

Benefits include:

* Process isolation.
* Improved system stability.
* Restricted hardware access.
* Better security boundaries.

### 🖆 User Mode vs Kernel Mode

| Feature | User Mode | Kernel Mode |
|---|---|---|
| Privilege level | Restricted | Privileged |
| Typical execution | Applications | Kernel |
| Direct hardware control | Restricted | Available |
| Access to kernel memory | Restricted | Available |
| Privileged instructions | Not permitted | Permitted |
| Failure impact | Usually process-level | Potentially system-wide |

### 🖆 Mode Switching

When an application requests a privileged operating system service, execution may transition from user mode to kernel mode.

For example:

```text
Application
    |
    | System call
    v
Kernel Mode
    |
    | Perform requested operation
    v
Return to User Mode
    |
    v
Application continues
```

This transition is controlled by processor architecture and operating system mechanisms.

A system call is not the same thing as a context switch. A system call can change execution privilege without necessarily switching to another process or thread.

# 🗁 Operating System Interfaces

Applications and users interact with operating systems through different interfaces.

### 🖆 Application Programming Interface (API)

An API defines functions, data structures, and conventions that software uses to interact with a service or platform.

Operating systems expose APIs for:

* File operations.
* Process creation.
* Memory allocation.
* Networking.
* Synchronization.
* User interface functionality.

Examples include:

* Win32 API.
* POSIX API.
* Linux system call interface.
* macOS frameworks.

### 🖆 System Call Interface

A system call is a controlled entry point through which a user-space program requests a service from the kernel.

Common categories include:

| Category | Example operations |
|---|---|
| Process management | Create and terminate processes |
| File management | Open, read, write, close |
| Memory management | Map and unmap memory |
| Networking | Socket creation and communication |
| Device management | Device-specific operations |
| Synchronization | Wait and coordination operations |

On Linux, examples of system calls include:

* `openat()`
* `read()`
* `write()`
* `close()`
* `fork()`
* `execve()`
* `mmap()`

### 🖆 Command-Line Interface

A CLI allows users to execute commands through a shell.

Example:

```bash
# Display the current directory
pwd

# List files
ls -la

# Display running processes
ps aux

# Display filesystem usage
df -h

# Display memory information
free -h
```

### 🖆 Graphical User Interface

A GUI provides graphical controls for interacting with applications and operating system features.

Common elements include:

* Windows.
* Menus.
* Buttons.
* Icons.
* Dialog boxes.
* Desktop panels.
* File managers.

# 🗁 Operating System vs Kernel vs Shell

These terms are related but represent different concepts.

### 🖆 Operating System

The operating system is the complete software environment responsible for managing hardware and providing services to applications and users.

Depending on the platform, it includes the kernel, system libraries, utilities, services, and user interfaces.

### 🖆 Kernel

The kernel is the privileged core responsible for fundamental resource management and hardware interaction.

It is one of the most important components of an operating system, but it is not necessarily the entire operating system.

### 🖆 Shell

A shell is a user interface that interprets commands and provides a way to interact with the operating system.

Examples include:

* Bash.
* Zsh.
* Fish.
* PowerShell.
* Windows Command Prompt.

A shell does not have to be a kernel component. It generally executes in user space.

### 🖆 Comparison

| Component | Primary responsibility | Example |
|---|---|---|
| Operating system | Complete system environment | Linux distribution |
| Kernel | Core resource and hardware management | Linux kernel |
| Shell | Command interpretation and interaction | Bash |
| System library | Reusable application interfaces | glibc |
| System utility | Administrative operations | `systemctl` |

# 🗁 Practical Examples

### 🖆 Inspecting the Operating System on Linux

```bash
# Display operating system information
cat /etc/os-release

# Display kernel name and version
uname -a

# Display kernel release
uname -r

# Display system architecture
uname -m

# Display hostname
hostnamectl

# Display system uptime
uptime
```

### 🖆 Inspecting Processes

```bash
# Display running processes
ps aux

# Interactive process monitoring
top

# Display process tree
pstree

# Display the current shell process
echo $$
```

### 🖆 Inspecting Memory

```bash
# Display memory usage
free -h

# Display detailed memory information
cat /proc/meminfo
```

### 🖆 Inspecting Storage

```bash
# Display mounted filesystems
df -h

# Display block devices
lsblk

# Display filesystem types and mount points
findmnt
```

### 🖆 Inspecting Hardware

```bash
# Display CPU information
lscpu

# Display PCI devices
lspci

# Display USB devices
lsusb

# Display kernel hardware messages
dmesg
```

These commands are commonly available on Linux distributions, although some may require additional packages or elevated privileges.

# 🗁 Operating System Design Considerations

Operating system developers must balance several competing requirements.

### 🖆 Performance

The operating system should use CPU, memory, storage, and network resources efficiently.

Important performance considerations include:

* Scheduling overhead.
* Memory allocation efficiency.
* I/O throughput.
* Context-switch overhead.
* Cache utilization.
* System call overhead.

### 🖆 Reliability

The operating system should continue functioning correctly under normal workloads and recover gracefully from failures where possible.

Reliability mechanisms include:

* Error handling.
* Memory protection.
* Process isolation.
* Filesystem consistency mechanisms.
* Redundant services.
* Recovery procedures.

### 🖆 Security

The operating system must prevent unauthorized access and limit the impact of software vulnerabilities.

Security mechanisms include:

* Authentication.
* Authorization.
* Access control.
* Privilege separation.
* Secure boot.
* Sandboxing.
* Security updates.

### 🖆 Portability

An operating system may need to support multiple processor architectures and hardware platforms.

Hardware abstraction layers, portable kernel code, and architecture-specific implementations help achieve portability.

### 🖆 Scalability

The operating system should support increasing workloads and hardware resources.

Examples include:

* More CPU cores.
* Larger memory capacities.
* More processes.
* Additional storage devices.
* Higher network throughput.

# 🗁 Common Misconceptions

### 🖆 The Operating System Is Just a Graphical Interface

Incorrect. A GUI is only one possible way to interact with an operating system. Operating systems can operate without graphical environments.

### 🖆 The Kernel and Operating System Are Identical

Incorrect. The kernel is the core component of an operating system. The complete operating system may include many additional components.

### 🖆 Every Operating System Uses the Same Kernel Architecture

Incorrect. Operating systems differ in kernel architecture, implementation, execution models, and system interfaces.

### 🖆 Multitasking Always Means Simultaneous Execution

Incorrect. A single CPU core can switch between tasks to provide concurrent progress. True parallel execution requires multiple execution units.

### 🖆 Applications Directly Control All Hardware

Incorrect. General-purpose operating systems normally mediate hardware access through kernel services, drivers, and controlled interfaces.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Your Operating System

On a Linux machine, execute:

```bash
cat /etc/os-release
uname -a
hostnamectl
```

Identify:

* Operating system distribution.
* Distribution version.
* Kernel version.
* CPU architecture.
* Hostname.

### 🖆 Exercise: Explore Operating System Resources

Execute:

```bash
lscpu
free -h
df -h
lsblk
ps aux
```

Record:

* Number of logical CPUs.
* Total available memory.
* Memory currently used.
* Available filesystem capacity.
* Number of detected block devices.
* Number of currently running processes.

### 🖆 Exercise: Explore the User and Kernel Boundary

Run:

```bash
# Display current user
whoami

# Display user identity and group membership
id

# Inspect process information
ps -p $$ -o pid,ppid,comm

# Display kernel information
uname -r

# Display system uptime
uptime
```

Explain which operations are performed by user-space utilities and which information is provided through kernel interfaces.

### 🖆 Exercise: Compare Operating Systems

Compare Linux, Windows, and macOS based on:

* Kernel architecture.
* Filesystem support.
* User interface.
* Process management.
* Package management.
* Security mechanisms.
* System administration tools.

# 🗁 Knowledge Check

1. What is an operating system?
2. Why is hardware abstraction important?
3. What are the primary responsibilities of a kernel?
4. What is the difference between a kernel and a shell?
5. What is the purpose of user mode?
6. Why do applications use system calls?
7. What is the difference between multitasking and multiprocessing?
8. What distinguishes a hard real-time system from a soft real-time system?
9. How does an operating system manage memory?
10. Why is process isolation important?
11. What role do device drivers play?
12. Why is a system call not necessarily a context switch?

# 🗁 Key Takeaways

* An operating system manages hardware resources and provides services to applications.
* The kernel is the privileged core of an operating system.
* Hardware abstraction hides device-specific implementation details.
* Process, memory, filesystem, device, and security management are fundamental OS responsibilities.
* User mode and kernel mode establish privilege boundaries.
* Applications access privileged operating system functionality through controlled interfaces.
* System calls provide an interface between user-space programs and kernel services.
* Operating systems support different workload models, including batch processing, multitasking, multiprocessing, and real-time execution.
* CLI and GUI are different ways to interact with an operating system.
* Understanding OS fundamentals provides the foundation for studying kernels, processes, memory, filesystems, networking, and system security.

# 🗁 Further Reading

* [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
* [Linux Kernel Documentation](https://docs.kernel.org/)
* [The Open Group Base Specifications (POSIX)](https://pubs.opengroup.org/onlinepubs/9799919799/)
* [Microsoft Learn: Windows Architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/architecture)
* [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
