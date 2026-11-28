# Windows Architecture

Windows architecture describes how the operating system organizes hardware resources, kernel components, system services, user applications, and security boundaries.

Understanding this architecture helps developers and system administrators diagnose performance problems, troubleshoot application failures, manage system resources, and understand how Windows interacts with hardware.

Modern Windows desktop editions are based on the Windows NT architecture. Windows NT uses a hybrid kernel design that combines characteristics of monolithic and microkernel architectures.

# 🗁 Windows NT Architecture Overview

Windows NT separates operating-system functionality into two primary execution modes:

* **User Mode:** Runs applications, user-level services, and many system processes with restricted access to hardware and kernel memory.
* **Kernel Mode:** Runs core operating-system components with privileged access to system memory and hardware resources.

This separation provides process isolation, memory protection, and controlled access to privileged operations.

```mermaid
flowchart TB
    subgraph UM["User Mode"]
        APP["User Applications"]
        SUB["Windows Subsystem Processes"]
        SVC["Service Processes"]
    end

    subgraph KM["Kernel Mode"]
        NTDLL["System Call Interface"]
        EXEC["Executive"]
        KERNEL["Kernel"]
        DRIVERS["Device Drivers"]
        HAL["Hardware Abstraction Layer"]
    end

    HARDWARE["Hardware"]

    APP --> NTDLL
    SUB --> NTDLL
    SVC --> NTDLL
    NTDLL --> EXEC
    EXEC --> KERNEL
    EXEC --> DRIVERS
    KERNEL --> HAL
    DRIVERS --> HAL
    HAL --> HARDWARE
```

The diagram is a conceptual representation. Actual Windows execution paths and component boundaries are more complex.

# 🗁 User Mode

User Mode is the execution environment for applications and many system processes.

Applications running in User Mode do not have unrestricted access to physical hardware or protected kernel memory. They request operating-system services through documented APIs and system-call mechanisms.

Examples include:

* Web browsers.
* Code editors.
* Desktop applications.
* Development tools.
* Background application processes.
* Many Windows services.
* User-session processes.

Common User Mode processes include:

| Process | Purpose |
|---|---|
| `explorer.exe` | Windows desktop and File Explorer shell |
| `winlogon.exe` | Manages interactive logon and related session operations |
| `csrss.exe` | Client/Server Runtime Subsystem |
| `services.exe` | Service Control Manager process |
| `svchost.exe` | Hosts Windows services |
| `lsass.exe` | Local Security Authority Subsystem Service |
| `dwm.exe` | Desktop Window Manager |
| `taskhostw.exe` | Hosts certain Windows tasks |

The exact processes running on a computer depend on the Windows version, installed software, configuration, and active user sessions.

# 🗁 Kernel Mode

Kernel Mode is the privileged execution environment of Windows.

Code running in Kernel Mode has access to kernel memory and can interact with hardware through operating-system interfaces and device drivers.

Important Kernel Mode components include:

* Windows Executive.
* Windows Kernel.
* Device drivers.
* Hardware Abstraction Layer.
* Kernel-mode graphics and other specialized subsystems.

A serious failure in Kernel Mode can affect the entire operating system. Faulty kernel-mode drivers, for example, can cause system instability or a bug check commonly known as a Blue Screen of Death.

# 🗁 Windows Executive

The Windows Executive provides major operating-system services above the lower-level kernel.

It contains several managers responsible for coordinating system resources.

| Component | Responsibility |
|---|---|
| Object Manager | Creates, manages, and tracks kernel objects |
| Memory Manager | Manages virtual memory, physical memory, and paging |
| Process and Thread Manager | Manages processes and threads |
| I/O Manager | Coordinates input/output operations |
| Security Reference Monitor | Enforces access-control decisions |
| Cache Manager | Manages filesystem caching |
| Configuration Manager | Manages the Windows Registry |
| Plug and Play Manager | Coordinates device discovery and configuration |
| Power Manager | Coordinates system power states and transitions |

These components work together to provide consistent operating-system services.

# 🗁 Windows Kernel

The Windows Kernel provides low-level mechanisms required for operating-system execution.

Its responsibilities include:

* Thread scheduling and dispatching.
* Interrupt and exception handling.
* Synchronization primitives.
* Low-level processor management.
* Coordination with the Hardware Abstraction Layer.

The Kernel works closely with the Executive but is not the same thing as the entire Windows operating system.

# 🗁 Hardware Abstraction Layer

The Hardware Abstraction Layer (HAL) provides an abstraction between the Windows kernel and certain hardware-specific details.

It helps Windows interact with different hardware platforms without requiring every kernel component to understand the details of each platform.

Its responsibilities include hardware-related interfaces for interrupt handling, timers, and other platform operations.

The HAL is part of the Kernel Mode architecture.

# 🗁 Device Drivers

Device drivers allow Windows to communicate with hardware devices and certain virtual devices.

Examples include:

* Graphics drivers.
* Network adapter drivers.
* Audio drivers.
* Storage controller drivers.
* USB device drivers.
* Printer drivers.

Windows supports different driver execution models, including Kernel Mode and User Mode drivers.

A driver translates operating-system requests into operations understood by the corresponding device or subsystem.

For example, a network adapter driver enables Windows networking components to communicate with a physical network interface.

# 🗁 System Calls

Applications frequently need operating-system functionality that cannot be performed directly in User Mode.

Examples include:

* Creating processes.
* Allocating virtual memory.
* Opening files.
* Accessing protected objects.
* Communicating with devices.

Applications generally access these capabilities through Windows APIs. Lower-level system libraries eventually invoke system-call mechanisms when kernel services are required.

A simplified execution path looks like this:

```text
Application
    |
    v
Windows API
    |
    v
System Library (such as ntdll.dll)
    |
    v
System Call
    |
    v
Kernel Mode
    |
    v
Operating-System Service
```

The exact path depends on the API and operation. Not every Windows API call requires a transition into Kernel Mode.

# 🗁 Windows API Layers

Windows exposes several API layers that developers use to interact with the operating system.

| API or Component | Purpose |
|---|---|
| Win32 API | Core Windows application programming interface |
| COM | Component Object Model for component interoperability |
| .NET | Managed application development platform |
| Windows Runtime (WinRT) | API platform for modern Windows application capabilities |
| Native API | Lower-level interfaces used by Windows components and runtime libraries |

Most traditional Windows desktop applications use Win32 APIs directly or through frameworks built on top of them.

Developers using C#, for example, commonly work through .NET APIs, which may ultimately invoke Windows functionality.

# 🗁 Windows Subsystems

Windows supports different application environments through subsystem components and compatibility layers.

Important examples include:

* **Win32:** The primary environment for traditional Windows desktop applications.
* **Windows Subsystem for Linux (WSL):** Allows supported Linux environments to run on Windows.
* **Windows Subsystem for Android (WSA):** A discontinued Windows feature that provided Android application support.
* **WOW64:** Provides compatibility support for running many 32-bit Windows applications on 64-bit Windows.

Not every subsystem is available in every Windows edition or release.

# 🗁 Processes and Threads

Windows uses processes and threads to execute programs.

A **process** is an executing program instance with its own virtual address space and associated operating-system resources.

A **thread** is an execution unit scheduled by the operating system. A process can contain multiple threads that execute concurrently.

For example, a web browser may use multiple processes for browser functionality, tabs, rendering, extensions, and other components. Individual processes can contain multiple threads.

```mermaid
flowchart TD
    P["Browser Process"]
    P --> T1["Main Thread"]
    P --> T2["Worker Thread"]
    P --> T3["Network Thread"]
    P --> T4["Rendering Thread"]
```

Windows schedules threads rather than scheduling entire processes as indivisible execution units.

# 🗁 Virtual Memory

Windows provides each process with a virtual address space.

Virtual memory provides isolation between processes and allows applications to use memory independently of the physical memory layout.

The Memory Manager coordinates:

* Virtual address spaces.
* Physical memory pages.
* Page tables.
* Memory protection.
* Memory-mapped files.
* Paging operations.
* Working sets.

A process's virtual memory is not equivalent to the amount of physical RAM it currently consumes.

Windows can move memory pages between physical memory and backing storage when necessary. The paging file may participate in this process, depending on memory pressure and system configuration.

# 🗁 Windows Registry

The Windows Registry is a hierarchical configuration database used by Windows and applications.

It stores system-wide and per-user configuration information.

Important registry root keys include:

| Root Key | Purpose |
|---|---|
| `HKEY_LOCAL_MACHINE` | System-wide configuration |
| `HKEY_CURRENT_USER` | Configuration for the current user |
| `HKEY_CLASSES_ROOT` | File associations and COM-related registration information |
| `HKEY_USERS` | User profile registry information |
| `HKEY_CURRENT_CONFIG` | Current hardware profile information |

Common registry locations include:

```text
HKEY_LOCAL_MACHINE\SOFTWARE
HKEY_LOCAL_MACHINE\SYSTEM
HKEY_CURRENT_USER\Software
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows
```

The Registry Editor can be opened with:

```powershell
regedit
```

Registry changes should be deliberate. Incorrect modifications can affect applications, user profiles, security settings, or system startup.

# 🗁 Windows Boot Process

The Windows startup process involves firmware, a boot manager, the Windows loader, and operating-system initialization.

A simplified UEFI-based startup sequence is:

```mermaid
flowchart TD
    A["Power On"] --> B["UEFI Firmware Initialization"]
    B --> C["Windows Boot Manager"]
    C --> D["Windows OS Loader"]
    D --> E["Kernel and HAL Initialization"]
    E --> F["Boot-Start Drivers"]
    F --> G["Session Manager"]
    G --> H["Service Initialization"]
    H --> I["Logon Screen"]
    I --> J["User Session"]
```

Important components include:

* **UEFI:** Initializes platform hardware and selects a boot device.
* **Windows Boot Manager:** Starts the Windows boot process.
* **Windows OS Loader (`winload.efi`):** Loads the Windows kernel, HAL, and required boot components.
* **Kernel:** Initializes core operating-system functionality.
* **Session Manager (`smss.exe`):** Initializes sessions and starts important subsystem processes.
* **Service Control Manager:** Starts configured services.
* **Logon components:** Provide the interactive sign-in experience.

The precise startup sequence varies with the Windows release, boot configuration, and system environment.

# 🗁 Windows Security Architecture

Windows uses multiple security mechanisms to protect the operating system and user data.

Important concepts include:

* Security identifiers (SIDs).
* Access tokens.
* Access Control Lists (ACLs).
* Discretionary Access Control Lists (DACLs).
* System Access Control Lists (SACLs).
* User Account Control (UAC).
* Windows Defender and other security components.
* Secure Boot.
* BitLocker Drive Encryption.
* Credential protection mechanisms.

A Windows process normally operates using a security token that represents its security context.

When a process attempts to access a protected object, Windows evaluates the applicable security permissions.

These mechanisms are explored in greater detail in the users, permissions, and administration topics.

# 🗁 Useful Architecture Inspection Tools

Windows includes several tools that help inspect operating-system components.

| Tool | Command | Purpose |
|---|---|---|
| System Information | `msinfo32` | Displays hardware and software configuration |
| DirectX Diagnostic Tool | `dxdiag` | Inspects graphics and audio configuration |
| Task Manager | `taskmgr` | Displays processes and resource usage |
| Device Manager | `devmgmt.msc` | Inspects installed devices and drivers |
| System Configuration | `msconfig` | Provides selected startup and diagnostic options |
| Event Viewer | `eventvwr.msc` | Inspects operating-system and application events |
| Resource Monitor | `resmon` | Displays detailed resource usage |
| Registry Editor | `regedit` | Inspects and manages registry data |

# 🗁 Inspect System Information with PowerShell

PowerShell provides commands for examining Windows system information.

Get the operating-system details:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture
```

Inspect the computer system:

```powershell
Get-CimInstance Win32_ComputerSystem |
    Select-Object Manufacturer, Model, TotalPhysicalMemory
```

List processors:

```powershell
Get-CimInstance Win32_Processor |
    Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

List physical memory modules:

```powershell
Get-CimInstance Win32_PhysicalMemory |
    Select-Object Manufacturer, Capacity, Speed
```

Inspect Windows services:

```powershell
Get-Service |
    Select-Object Name, Status, StartType
```

List running processes:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 10 Name, Id, CPU
```

# 🗁 Practical Lab: Explore Windows Architecture

Perform the following exercises on a Windows computer or virtual machine.

**Exercise 1: Identify the Windows version**

Run:

```powershell
Get-CimInstance Win32_OperatingSystem |
    Format-List Caption, Version, BuildNumber, OSArchitecture
```

Record the Windows edition, version, build number, and architecture.

**Exercise 2: Inspect system hardware**

Run:

```powershell
Get-CimInstance Win32_ComputerSystem
```

Identify the manufacturer, model, installed memory, and system type.

**Exercise 3: Inspect running processes**

Run:

```powershell
Get-Process |
    Sort-Object CPU -Descending |
    Select-Object -First 15 Name, Id, CPU
```

Identify several processes and compare the results with Task Manager.

**Exercise 4: Inspect Windows services**

Run:

```powershell
Get-Service |
    Where-Object Status -eq "Running" |
    Select-Object -First 20 Name, DisplayName, Status
```

Identify services that support networking, security, or user sessions.

**Exercise 5: Explore system information**

Open:

```powershell
msinfo32
```

Inspect the following categories:

* System Summary.
* Hardware Resources.
* Components.
* Software Environment.

# 🗁 Troubleshooting and Diagnostic Considerations

Understanding Windows architecture helps narrow down the source of system problems.

| Symptom | Possible Area to Investigate |
|---|---|
| Blue Screen of Death | Kernel, device drivers, or hardware |
| Application crash | Application code, dependencies, or memory |
| High memory usage | Processes, working sets, or memory leaks |
| Device not recognized | Device drivers, Plug and Play, or hardware |
| Service fails to start | Service configuration, dependencies, or permissions |
| Slow startup | Boot configuration, drivers, services, or startup applications |
| File access denied | Security tokens, ACLs, or ownership |
| Network connectivity failure | Network drivers, TCP/IP stack, DNS, or firewall |

Use Event Viewer, Reliability Monitor, Task Manager, and PowerShell to gather evidence before changing system configuration.

# 🗁 Knowledge Check

1. What are the two primary execution modes in Windows NT?
2. What is the primary responsibility of the Windows Executive?
3. What role does the Hardware Abstraction Layer perform?
4. What is the difference between a process and a thread?
5. Why does Windows use virtual memory?
6. What is the purpose of a device driver?
7. What does the Windows Registry store?
8. Which component loads the Windows kernel during startup?
9. What is the purpose of a process security token?
10. Which Windows tools can be used to inspect operating-system configuration?

# 🗁 Key Takeaways

* Modern Windows desktop operating systems are based on the Windows NT architecture.
* Windows separates User Mode and Kernel Mode to provide isolation and controlled access to privileged resources.
* The Windows Executive manages major operating-system services.
* The Kernel handles low-level scheduling, synchronization, interrupts, and exceptions.
* Device drivers provide communication between Windows and hardware or virtual devices.
* System calls allow applications to request privileged operating-system services.
* Processes have virtual address spaces, while threads are the units scheduled for execution.
* The Registry stores hierarchical system and application configuration.
* Windows startup involves firmware, the boot manager, the OS loader, kernel initialization, services, and user logon.
* PowerShell and built-in diagnostic utilities provide practical ways to inspect Windows architecture.

# 🗁 Further Reading

* [Windows Architecture Documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/overview-of-windows-components)
* [Windows Internals Documentation](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals)
* [Windows API Documentation](https://learn.microsoft.com/en-us/windows/win32/)
* [Windows Driver Documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/)
* [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/)
