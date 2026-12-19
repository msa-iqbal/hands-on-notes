# 🗁 macOS Architecture

macOS is Apple's desktop operating system for Mac computers. It combines a Unix-based foundation with Apple's proprietary technologies, graphical frameworks, security mechanisms, and hardware integration.

Understanding macOS architecture helps developers and system administrators understand how applications interact with the operating system, how processes are managed, how hardware resources are accessed, and how system services operate.

macOS uses a layered architecture built around **Darwin**, Apple's open-source operating system foundation.

### 🖆 Key Architectural Components

* **Darwin:** The Unix-based core of macOS.
* **XNU Kernel:** Manages processes, memory, hardware, and system resources.
* **Mach:** Provides low-level kernel mechanisms such as scheduling, memory management, and inter-process communication.
* **BSD Layer:** Provides Unix interfaces, process management, networking, and permissions.
* **I/O Kit:** Provides the driver framework for hardware devices.
* **System Frameworks:** Provide APIs used by applications.
* **User Interface:** Provides Finder, Dock, System Settings, and other graphical components.

# 🗁 High-Level Architecture

macOS can be understood through several logical layers.

```text
+--------------------------------------------------+
|                  User Applications               |
|                                                  |
| Safari | Xcode | Finder | Terminal | Third-party |
+--------------------------------------------------+
|              Application Frameworks              |
|                                                  |
| AppKit | SwiftUI | Foundation | Core Data        |
| Core Graphics | AVFoundation | Metal             |
+--------------------------------------------------+
|                 System Services                  |
|                                                  |
| launchd | WindowServer | loginwindow | securityd |
| networking | printing | background services     |
+--------------------------------------------------+
|                 Darwin Layer                     |
|                                                  |
| BSD | Mach | I/O Kit | Core System Libraries     |
+--------------------------------------------------+
|                   XNU Kernel                     |
|                                                  |
| Process Scheduling | Memory | IPC | Drivers      |
+--------------------------------------------------+
|                    Hardware                      |
|                                                  |
| CPU | RAM | SSD | GPU | Network | Peripherals    |
+--------------------------------------------------+
```

This is a conceptual representation. Actual macOS components interact across multiple layers rather than following a strictly linear execution path.

# 🗁 Darwin

Darwin is the open-source core of macOS and several other Apple operating systems.

It provides fundamental operating-system functionality, including:

* Kernel services.
* Process and thread management.
* Memory management.
* File-system interfaces.
* Networking.
* Device-driver infrastructure.
* Security and access-control mechanisms.
* Unix command-line utilities.

Darwin is based on technologies derived from Mach and BSD, with Apple's own modifications and integration.

### 🖆 Darwin and macOS

Darwin is not the complete macOS product.

macOS adds proprietary and platform-specific technologies on top of Darwin, including:

* Graphical user interfaces.
* Apple application frameworks.
* System applications.
* Multimedia services.
* Developer frameworks.
* Additional security and platform services.

### 🖆 Darwin Source Code

Apple publishes portions of Darwin's source code through its open-source repositories.

Reference:

* [Apple Open Source](https://opensource.apple.com/)
* [Apple OSS Distributions](https://github.com/apple-oss-distributions)

# 🗁 XNU Kernel

XNU is the kernel used by macOS.

The name XNU is commonly expanded as **X is Not Unix**.

It combines Mach kernel technology, BSD functionality, and Apple's I/O Kit driver framework.

The kernel is responsible for managing the computer's fundamental resources.

### 🖆 Kernel Responsibilities

* CPU scheduling.
* Process and thread management.
* Virtual memory management.
* Inter-process communication.
* Hardware access.
* Device-driver management.
* System-call handling.
* Security enforcement.
* Interrupt handling.

### 🖆 XNU Components

```text
+---------------------------------------------+
|                  XNU Kernel                 |
+---------------------------------------------+
|                                             |
|  Mach                                      |
|  - Tasks and threads                       |
|  - Scheduling                              |
|  - Virtual memory                          |
|  - IPC                                     |
|                                             |
|  BSD                                       |
|  - Processes                               |
|  - POSIX interfaces                        |
|  - Networking                              |
|  - Permissions                             |
|  - File-system interfaces                  |
|                                             |
|  I/O Kit                                   |
|  - Device drivers                          |
|  - Hardware management                     |
|  - Driver communication                    |
|                                             |
+---------------------------------------------+
```

### 🖆 Kernel Space and User Space

macOS separates execution into two major protection domains.

**Kernel Space**

Kernel space has privileged access to hardware and system resources.

It contains:

* XNU kernel components.
* Kernel-level memory management.
* Device-driver components.
* Low-level networking and file-system functionality.

**User Space**

User space contains applications and most operating-system services.

Examples include:

* Finder.
* Terminal.
* Safari.
* System Settings.
* Background system daemons.
* Application frameworks.

This separation helps prevent ordinary application failures from directly compromising the entire operating system.

# 🗁 Mach

Mach is a microkernel-derived technology integrated into XNU.

It provides fundamental mechanisms used by the operating system.

### 🖆 Mach Responsibilities

* Task management.
* Thread management.
* CPU scheduling.
* Virtual memory management.
* Inter-process communication.
* Synchronization primitives.
* Exception handling.

### 🖆 Tasks and Threads

A Mach task represents a resource container for executing code.

It includes resources such as:

* Virtual address space.
* Port namespace.
* Memory-related information.
* Other execution resources.

A thread represents an execution stream within a task.

A process typically corresponds to a Mach task together with BSD process information.

### 🖆 Mach Ports

Mach ports are communication endpoints used for inter-process communication.

They allow processes and system components to exchange messages.

Common uses include:

* System service communication.
* Application-to-service communication.
* Notifications.
* Access to certain kernel-managed objects.

### 🖆 Virtual Memory

Mach provides the underlying virtual-memory mechanisms.

These mechanisms support:

* Address-space isolation.
* Memory allocation.
* Memory mapping.
* Memory protection.
* Shared memory.
* Demand paging.

# 🗁 BSD Layer

BSD functionality provides many of the traditional Unix interfaces and services used by macOS.

It gives applications access to familiar Unix and POSIX-style facilities.

### 🖆 BSD Responsibilities

* Process management.
* User and group identity.
* File-system interfaces.
* Unix permissions.
* Networking.
* Sockets.
* System calls.
* Signals.
* Process accounting.

### 🖆 Unix Compatibility

macOS supports many standard Unix commands and programming interfaces.

Examples include:

```bash
ls
pwd
cd
cp
mv
rm
mkdir
chmod
chown
ps
kill
top
grep
find
```

Developers can use these utilities through Terminal and shell scripts.

### 🖆 BSD Process Model

BSD process information complements Mach task and thread management.

It provides Unix-style process identifiers and interfaces.

Useful commands:

```bash
ps aux
```

Displays running processes.

```bash
ps -ef
```

Displays process information in a different format.

```bash
kill -l
```

Lists available signals.

```bash
uname -a
```

Displays system and kernel information.

# 🗁 I/O Kit

I/O Kit is Apple's object-oriented driver framework.

It provides infrastructure for communication between the operating system and hardware devices.

### 🖆 I/O Kit Responsibilities

* Hardware discovery.
* Device-driver management.
* Device matching.
* Power management.
* Hardware resource management.
* Driver communication.

### 🖆 Driver Architecture

I/O Kit uses an object-oriented architecture.

Its components represent devices, drivers, and other hardware-related objects.

Historically, many macOS device drivers were implemented as kernel extensions, commonly called KEXTs.

Modern macOS increasingly uses DriverKit and System Extensions to move supported driver functionality out of the kernel.

### 🖆 Driver Technologies

| Technology | Purpose |
|---|---|
| I/O Kit | Kernel-level driver framework |
| Kernel Extensions | Loadable kernel components |
| DriverKit | Framework for supported user-space drivers |
| System Extensions | User-space extensions for supported system functionality |

### 🖆 Inspecting Loaded Kernel Extensions

```bash
kmutil showloaded
```

Displays information about loaded kernel extensions.

Kernel extension availability and loading behavior depend on the macOS version, hardware, and security configuration.

# 🗁 System Libraries

System libraries provide reusable functionality to applications and system services.

They expose operating-system capabilities through programming interfaces.

### 🖆 Important Libraries and Components

| Component | Purpose |
|---|---|
| libSystem | Core system interfaces |
| libc | Standard C library interfaces |
| libpthread | Thread-related interfaces |
| libdispatch | Grand Central Dispatch functionality |
| CoreFoundation | Fundamental data types and services |
| Security framework | Security and cryptographic APIs |
| System frameworks | Higher-level operating-system capabilities |

### 🖆 System Call Interface

Applications use system libraries and APIs to access operating-system functionality.

For example, an application can request file access through standard library functions.

```c
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    int fd = open("example.txt", O_RDONLY);

    if (fd == -1) {
        return 1;
    }

    close(fd);

    return 0;
}
```

The library interfaces eventually interact with kernel services when privileged operations are required.

# 🗁 Application Frameworks

Apple provides frameworks that simplify application development.

These frameworks expose higher-level APIs for graphical interfaces, data management, multimedia, networking, and other capabilities.

### 🖆 Common macOS Frameworks

| Framework | Purpose |
|---|---|
| AppKit | Traditional macOS graphical applications |
| SwiftUI | Declarative user-interface development |
| Foundation | Basic data types and application services |
| Core Data | Object graph and persistence management |
| Core Graphics | Two-dimensional graphics |
| Core Animation | Animation infrastructure |
| AVFoundation | Audio and video functionality |
| Metal | Graphics and GPU computing |
| Network | Network communication APIs |
| Security | Authentication and cryptographic services |

### 🖆 AppKit

AppKit is a traditional framework for developing native macOS graphical applications.

It provides:

* Windows.
* Menus.
* Buttons.
* Text fields.
* Tables.
* Application event handling.

### 🖆 SwiftUI

SwiftUI is Apple's declarative user-interface framework.

It allows developers to describe interface structures using Swift.

Example:

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello, macOS!")
                .font(.title)

            Button("Click Me") {
                print("Button clicked")
            }
        }
        .padding()
    }
}
```

### 🖆 Foundation

Foundation provides fundamental application services such as:

* Strings.
* Collections.
* Dates.
* File management.
* URL handling.
* Data serialization.
* Process and notification utilities.

# 🗁 System Services and Daemons

macOS runs background services that provide functionality to applications and the operating system.

Many services execute as daemons.

A daemon is a background process that performs system or application-related tasks without requiring direct user interaction.

### 🖆 launchd

`launchd` is the primary service and process management system in macOS.

It is responsible for:

* Starting system services.
* Starting user services.
* Managing configured background jobs.
* Launching services on demand.
* Monitoring certain managed processes.

It is also the system's primary process manager and traditionally runs as PID 1.

### 🖆 Common System Services

| Service | Responsibility |
|---|---|
| launchd | Process and service management |
| WindowServer | Graphical window management |
| loginwindow | User login and session management |
| securityd | Security-related services |
| configd | System configuration management |
| mDNSResponder | Multicast DNS and related networking |
| powerd | Power management |

Specific service names and responsibilities may change between macOS releases.

### 🖆 Inspecting Running Services

```bash
launchctl list
```

Lists jobs managed by the current launchd context.

```bash
ps aux
```

Displays running processes.

```bash
sudo launchctl print system
```

Displays information about the system launchd domain.

### 🖆 Launch Daemons and Agents

macOS supports different types of launchd-managed jobs.

**Launch Daemons**

* Run as background services.
* Commonly operate at the system level.
* Can start independently of an interactive user session.

**Launch Agents**

* Commonly operate within a user session.
* Can provide background functionality for logged-in users.
* May interact with the user's graphical environment.

Common configuration locations include:

```text
/System/Library/LaunchDaemons/
/System/Library/LaunchAgents/
/Library/LaunchDaemons/
/Library/LaunchAgents/
~/Library/LaunchAgents/
```

# 🗁 Graphical System Architecture

macOS provides a graphical desktop environment built on several cooperating system components.

### 🖆 WindowServer

WindowServer manages the graphical windowing environment.

Its responsibilities include:

* Window management.
* Display composition.
* Application window coordination.
* Graphical display updates.
* Communication with the windowing subsystem.

### 🖆 Finder

Finder is the default file-management application.

It provides access to:

* Files and folders.
* Mounted volumes.
* Applications.
* Network locations.
* Desktop items.
* Trash.

### 🖆 Dock

Dock provides application launching and window navigation.

It can display:

* Pinned applications.
* Running applications.
* Recent applications.
* Minimized windows.
* Folders and stacks.

### 🖆 System Settings

System Settings provides a graphical interface for configuring operating-system behavior.

Examples include:

* Network settings.
* Display configuration.
* User accounts.
* Privacy and security.
* Sound.
* Bluetooth.
* Keyboard and trackpad settings.

# 🗁 Apple Silicon Architecture

Modern Mac computers use Apple-designed processors based on ARM architecture.

Apple silicon integrates multiple computing components into a system-on-chip design.

### 🖆 Major Components

* CPU cores.
* GPU cores.
* Neural Engine.
* Unified memory architecture.
* Media processing engines.
* Secure Enclave.
* Hardware security features.

### 🖆 Unified Memory Architecture

Apple silicon uses unified memory shared by supported processing components.

Instead of relying on completely separate CPU and GPU memory pools, the architecture allows supported components to access a shared memory system.

Potential benefits include:

* Efficient data sharing.
* Reduced unnecessary memory copying.
* Improved integration between CPU and GPU workloads.
* Power efficiency.

### 🖆 ARM64 Architecture

Apple silicon Macs use the ARM64 instruction-set architecture.

The architecture is commonly identified as `arm64`.

Check the current architecture:

```bash
uname -m
```

On Apple silicon, the result is typically:

```text
arm64
```

### 🖆 Rosetta 2

Rosetta 2 provides translation support for many applications built for Intel-based Macs.

It allows compatible x86_64 applications to run on Apple silicon.

Check whether the current shell is running under Rosetta:

```bash
sysctl -in sysctl.proc_translated
```

A result of `1` indicates a translated process when the relevant interface is available.

Inspect supported architecture slices of an executable:

```bash
file /usr/bin/uname
```

Universal binaries can contain multiple architecture slices, allowing one application binary to support both Apple silicon and Intel Macs.

# 🗁 Intel Mac Architecture

Older Mac computers used Intel processors based on the x86-64 architecture.

These systems used the same broad macOS architectural foundations, including:

* Darwin.
* XNU.
* BSD.
* Mach.
* I/O Kit.
* Apple application frameworks.

Important differences include:

* Intel x86-64 CPU architecture.
* Traditional Intel Mac boot mechanisms.
* Different hardware and firmware integration.
* Compatibility with Intel-specific applications and drivers.

Apple silicon and Intel Macs share many macOS user-space APIs, but their hardware architecture and boot processes differ.

# 🗁 Boot Architecture Overview

The boot process initializes hardware and loads the operating system.

The exact process depends on whether the Mac uses Intel hardware or Apple silicon.

### 🖆 Apple Silicon Boot Sequence

A simplified Apple silicon boot sequence is:

```text
+--------------------------+
| Power On                 |
+--------------------------+
             |
             v
+--------------------------+
| Boot ROM                 |
+--------------------------+
             |
             v
+--------------------------+
| Low-Level Bootloader     |
+--------------------------+
             |
             v
+--------------------------+
| iBoot                    |
+--------------------------+
             |
             v
+--------------------------+
| Boot Policy Validation   |
+--------------------------+
             |
             v
+--------------------------+
| XNU Kernel               |
+--------------------------+
             |
             v
+--------------------------+
| launchd                  |
+--------------------------+
             |
             v
+--------------------------+
| System Services          |
+--------------------------+
             |
             v
+--------------------------+
| Login and Desktop        |
+--------------------------+
```

The boot chain uses hardware-backed security mechanisms and verifies software according to the configured startup security policy.

### 🖆 Intel Mac Boot Sequence

Intel Macs use firmware-based startup mechanisms.

A simplified sequence is:

```text
+--------------------------+
| Power On                 |
+--------------------------+
             |
             v
+--------------------------+
| Intel Firmware / UEFI    |
+--------------------------+
             |
             v
+--------------------------+
| Boot Manager             |
+--------------------------+
             |
             v
+--------------------------+
| macOS Bootloader         |
+--------------------------+
             |
             v
+--------------------------+
| XNU Kernel               |
+--------------------------+
             |
             v
+--------------------------+
| launchd                  |
+--------------------------+
             |
             v
+--------------------------+
| System Services          |
+--------------------------+
             |
             v
+--------------------------+
| Login and Desktop        |
+--------------------------+
```

The exact boot components depend on the Intel Mac model and macOS version.

# 🗁 macOS Security Architecture

macOS integrates security mechanisms throughout its architecture.

### 🖆 System Integrity Protection

System Integrity Protection (SIP) restricts modifications to protected parts of macOS.

It helps prevent unauthorized changes to critical system files and directories, even by processes running with elevated privileges.

Check SIP status:

```bash
csrutil status
```

### 🖆 Gatekeeper

Gatekeeper helps control which applications can be opened.

It evaluates application signing, notarization, and other security requirements according to system policy.

### 🖆 App Sandbox

App Sandbox restricts an application's access to system resources.

Sandboxed applications operate with explicitly granted capabilities and permissions.

### 🖆 TCC

Transparency, Consent, and Control (TCC) manages user privacy permissions.

Examples include access to:

* Camera.
* Microphone.
* Location.
* Contacts.
* Photos.
* Accessibility features.
* Screen recording.

### 🖆 Secure Enclave

Supported Apple hardware includes a Secure Enclave, a dedicated security subsystem.

It helps protect sensitive cryptographic operations and security-related information.

# 🗁 File-System Integration

macOS uses Apple File System (APFS) as its modern default file system.

APFS provides capabilities such as:

* Copy-on-write metadata.
* Snapshots.
* Cloning.
* Space sharing.
* Encryption.
* Crash protection.

macOS also uses a volume-group architecture on modern installations.

A typical startup volume group includes:

* System volume.
* Data volume.

The system volume contains the operating-system content, while the data volume stores writable user and system data.

The System volume is protected by Signed System Volume mechanisms on supported macOS releases.

Detailed APFS and volume management are covered in the macOS filesystem section.

# 🗁 Inspecting macOS Architecture

The following commands help inspect the operating system and its architecture.

### 🖆 Operating System Version

```bash
sw_vers
```

Displays the macOS product version and build information.

### 🖆 Kernel Information

```bash
uname -a
```

Displays kernel and system information.

### 🖆 Machine Architecture

```bash
uname -m
```

Displays the current machine architecture.

### 🖆 Hardware Information

```bash
system_profiler SPHardwareDataType
```

Displays hardware information.

### 🖆 Kernel Boot Arguments

```bash
sysctl kern.bootargs
```

Displays kernel boot arguments.

### 🖆 Kernel Version

```bash
sysctl kern.osrelease
```

Displays the Darwin kernel release version.

### 🖆 CPU Information

```bash
sysctl -a | grep machdep.cpu
```

Displays available CPU-related system parameters. The returned fields vary between Intel and Apple silicon systems.

### 🖆 Running Processes

```bash
ps aux
```

Displays running processes.

### 🖆 System Resource Usage

```bash
top
```

Displays live process and resource information.

# 🗁 Practical Exercises

### 🖆 Exercise: Identify Your macOS Environment

Run:

```bash
sw_vers
uname -a
uname -m
```

Record:

* macOS product version.
* Build version.
* Darwin kernel version.
* Machine architecture.

### 🖆 Exercise: Inspect Hardware

Run:

```bash
system_profiler SPHardwareDataType
```

Identify:

* Mac model.
* Processor or chip.
* Memory.
* Hardware model identifier.

### 🖆 Exercise: Inspect Running Services

Run:

```bash
launchctl list
```

Identify several services and investigate their responsibilities.

### 🖆 Exercise: Inspect the Kernel

Run:

```bash
sysctl kern.osrelease
sysctl kern.bootargs
```

Compare the output with the information returned by `uname -a`.

### 🖆 Exercise: Inspect System Security

Run:

```bash
csrutil status
```

Determine whether System Integrity Protection is enabled.

# 🗁 Key Takeaways

* macOS is built on Darwin, Apple's Unix-based operating-system foundation.
* XNU is the macOS kernel.
* XNU combines Mach, BSD, and I/O Kit technologies.
* Mach provides low-level kernel mechanisms, including scheduling, virtual memory, and IPC.
* BSD provides Unix interfaces, process management, networking, and permissions.
* I/O Kit provides the traditional hardware-driver framework.
* Modern macOS uses DriverKit and System Extensions for supported user-space extensions.
* Application frameworks provide higher-level development APIs.
* `launchd` manages system services and background jobs.
* Apple silicon uses ARM64 architecture and supports Rosetta 2 for compatible Intel applications.
* macOS integrates hardware-backed security, application sandboxing, and system integrity protections.

# 🗁 Further Reading

* [Apple Open Source](https://opensource.apple.com/)
* [Apple OSS Distributions on GitHub](https://github.com/apple-oss-distributions)
* [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
* [Apple Developer Documentation](https://developer.apple.com/documentation/)
* [Darwin and XNU Source Code](https://github.com/apple-oss-distributions/xnu)
