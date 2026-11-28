# Android Architecture

Android is a Linux-kernel-based operating system platform designed primarily for mobile devices, tablets, televisions, watches, automotive systems, and other embedded devices.

Its architecture consists of multiple layers that work together to provide hardware access, application execution, system services, security, networking, storage, and user interfaces.

Understanding Android architecture helps explain how applications interact with the operating system, how processes are managed, and how hardware resources are accessed.

# 🗁 Android Architecture Overview

Android uses a layered architecture.

```mermaid
flowchart TB
    A["Applications<br/><br/>System Apps: Settings | Phone | Camera<br/>Third-Party Apps: Browsers | Messaging | Games"]

    B["Java API Framework<br/><br/>Activity Manager | Window Manager<br/>Package Manager | Resource Manager<br/>Notification Manager | Location Manager<br/>Content Providers | Telephony Manager"]

    subgraph RUNTIME["Android Runtime and Native Libraries"]
        direction LR
        C["ART"]
        D["Core Libraries"]
        E["Media Framework"]
        F["Native C/C++ Libraries"]
        G["SQLite"]
        H["OpenGL ES"]
        I["SSL"]
        J["Web Rendering"]
    end

    subgraph HAL["Hardware Abstraction Layer"]
        direction LR
        K["Camera HAL"]
        L["Audio HAL"]
        M["Bluetooth HAL"]
        N["Sensors HAL"]
        O["Graphics HAL"]
        P["Wi-Fi HAL"]
    end

    Q["Linux Kernel<br/><br/>Process Management | Memory Management<br/>Device Drivers | Networking<br/>Security | Power Management"]

    subgraph HARDWARE["Hardware"]
        direction LR
        R["CPU"]
        S["RAM"]
        T["Storage"]
        U["GPU"]
        V["Camera"]
        W["Sensors"]
        X["Network"]
        Y["Display"]
    end

    A --> B
    B --> RUNTIME
    RUNTIME --> HAL
    HAL --> Q
    Q --> HARDWARE
```

Each layer provides services to the layer above it while depending on lower-level components.

# 🗁 Linux Kernel

The Linux kernel forms the foundation of Android.

It manages hardware resources and provides essential operating system functionality.

Major responsibilities include:

* Process and thread scheduling.
* Memory management.
* Device driver management.
* File system operations.
* Network communication.
* Power management.
* Security enforcement.
* Inter-process communication support.

Android uses Linux kernel features such as process isolation, user IDs, groups, capabilities, namespaces, and security modules.

The kernel also provides device drivers that allow Android to communicate with physical hardware.

Common hardware drivers include:

* Display drivers.
* Touchscreen drivers.
* Camera drivers.
* Audio drivers.
* USB drivers.
* Wi-Fi drivers.
* Bluetooth drivers.
* Storage drivers.
* Sensor drivers.

Inspect the kernel version through ADB:

```bash
adb shell uname -a
```

Display kernel information:

```bash
adb shell cat /proc/version
```

# 🗁 Hardware Abstraction Layer (HAL)

The Hardware Abstraction Layer provides standardized interfaces between Android framework services and hardware-specific implementations.

Different manufacturers use different hardware components. HAL interfaces allow Android system components to communicate with those components without requiring the framework to understand every hardware implementation.

Examples include:

| HAL | Responsibility |
|---|---|
| Camera HAL | Camera hardware operations |
| Audio HAL | Audio input and output |
| Bluetooth HAL | Bluetooth hardware integration |
| Graphics HAL | Graphics hardware integration |
| Sensors HAL | Accelerometer, gyroscope, and other sensors |
| Wi-Fi HAL | Wireless networking hardware |
| GPS/GNSS HAL | Satellite positioning hardware |

The general interaction looks like this:

```mermaid
flowchart TB
    A["Android Framework"] --> B["System Service"]
    B --> C["HAL Interface"]
    C --> D["Hardware Implementation"]
    D --> E["Linux Kernel Driver"]
    E --> F["Physical Hardware"]
```

Modern Android versions use Stable AIDL interfaces for many HAL implementations. Older implementations may use HIDL or legacy mechanisms, depending on the Android version and component.

# 🗁 Android Runtime (ART)

Android Runtime is the execution environment used by Android applications.

ART executes Android application bytecode and provides runtime services.

Its responsibilities include:

* Application code execution.
* Garbage collection.
* Memory management.
* Runtime verification.
* Thread management.
* Just-in-time compilation.
* Ahead-of-time compilation.
* Runtime optimization.

Android applications are commonly written in Java or Kotlin and compiled into DEX bytecode.

ART executes this bytecode using a combination of interpretation and compilation techniques.

The general process:

```mermaid
flowchart TB
    A["Java / Kotlin Source Code"]
    B["Compiler"]
    C["JVM Bytecode"]
    D["DEX Conversion"]
    E["DEX Files"]
    F["Android Runtime (ART)"]
    G["Native Execution"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The exact build and optimization pipeline depends on the Android development toolchain and runtime version.

ART replaced Dalvik as the Android application runtime beginning with Android 5.0.

# 🗁 Core Libraries

Android provides a collection of core libraries that applications and framework components use.

These libraries provide functionality such as:

* Collections and data structures.
* File and stream operations.
* Networking.
* Threading and concurrency.
* Data processing.
* Cryptography.
* Date and time operations.
* Input and output operations.

Applications use these APIs through the Android SDK and runtime environment.

# 🗁 Native C and C++ Libraries

Android includes native libraries that provide low-level and performance-oriented functionality.

Many Android system components use native code written in C or C++.

Examples include:

| Library or Component | Purpose |
|---|---|
| Bionic libc | Android's C standard library |
| SQLite | Embedded relational database |
| OpenGL ES | Graphics rendering |
| Vulkan | Modern graphics and compute API |
| Media components | Audio and video processing |
| SSL/TLS libraries | Secure communication |
| SurfaceFlinger | Display composition |
| Skia | 2D graphics rendering |

Applications can access native functionality through framework APIs or the Android Native Development Kit (NDK).

# 🗁 Java API Framework

The Android framework provides high-level APIs used by applications.

It hides many low-level implementation details and provides reusable system functionality.

Important framework components include:

| Component | Responsibility |
|---|---|
| Activity Manager | Application activity and lifecycle management |
| Window Manager | Window and display management |
| Package Manager | Application package information and management |
| Resource Manager | Application resources |
| Notification Manager | System notifications |
| Location Manager | Location services |
| Content Providers | Structured data sharing |
| Sensor Manager | Sensor access |
| Connectivity Manager | Network connectivity |
| Power Manager | Power-related system controls |
| Telephony Manager | Telephony-related functionality |

Applications usually interact with these services through framework APIs rather than communicating directly with kernel drivers.

# 🗁 Applications Layer

The application layer contains system applications and third-party applications.

Examples include:

* Settings.
* Phone.
* Camera.
* Contacts.
* Messages.
* Browser.
* Maps.
* Email.
* Games.
* Productivity applications.

Each Android application normally runs inside its own Linux process with a distinct application identity and sandbox.

Applications request access to protected resources through permissions and system APIs.

# 🗁 Android Application Execution Flow

When a user launches an application, Android performs several operations.

A simplified execution flow:

```mermaid
flowchart TB
    A["User Taps Application Icon"]
    B["Launcher Requests Application Launch"]
    C["Activity Manager"]
    D["Process Availability Check"]
    E["Create or Reuse Application Process"]
    F["Application Runtime Initialization"]
    G["Create Application Components"]
    H["Activity Lifecycle Begins"]
    I["Application UI Appears"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

The system may reuse an existing application process or create a new one.

The application process executes under its assigned Linux UID and is subject to Android security and resource-management policies.

# 🗁 Android Binder IPC

Binder is Android's primary inter-process communication mechanism for many framework and system-service interactions.

It allows processes to communicate through structured requests and responses.

For example:

```mermaid
flowchart TB
    A[Application Process] --> B[Framework API]
    B --> C[Binder Proxy]
    C --> D[Binder Driver]
    D --> E[Binder Service]
    E --> F[System Service Process]
```

Binder supports communication between:

* Applications and system services.
* Framework components.
* System processes.
* Native services.

It provides mechanisms for identifying remote services, transferring data, and coordinating process-to-process requests.

Inspect Binder-related kernel information where available:

```bash
adb shell ls /dev/binder*
```

# 🗁 Android Security Architecture

Android uses multiple security mechanisms to isolate applications and protect system resources.

Important security components include:

**Application sandboxing**

Each application normally runs under a unique Linux UID.

This prevents applications from freely accessing another application's private data.

**Linux permissions**

Linux ownership and permission mechanisms control access to files and resources.

**SELinux**

Security-Enhanced Linux provides mandatory access control.

Android uses SELinux policies to restrict what processes can access, even when traditional Linux permissions would otherwise allow access.

**Application permissions**

Applications must request specific permissions to access protected resources such as the camera, microphone, contacts, and location.

**Verified Boot**

Verified Boot helps ensure that the device starts using trusted system software.

**Encryption**

Android supports file-based encryption and other cryptographic protections to protect user data.

The security model combines these mechanisms rather than depending on a single security boundary.

# 🗁 Android Boot Architecture

Android booting involves multiple stages.

A simplified boot sequence:

```mermaid
flowchart TB
    A[Power On] --> B[Boot ROM]
    B --> C[Bootloader]
    C --> D[Linux Kernel]
    D --> E[init Process]
    E --> F[Native System Services]
    F --> G[Zygote]
    G --> H[System Server]
    H --> I[System UI and Launcher]
    I --> J[Ready for User Interaction]
```

**Boot ROM**

The initial code executed by the device's processor.

**Bootloader**

Initializes hardware and loads the operating system kernel.

**Linux Kernel**

Initializes kernel subsystems, device drivers, and memory management.

**init**

The first userspace process, responsible for initializing system services and other processes.

**Zygote**

A specialized process that preloads common runtime classes and resources. Application processes are commonly created from Zygote through process forking.

**System Server**

Hosts many core Android framework services.

**System UI and Launcher**

Provide the user-facing system interface and application-launching experience.

# 🗁 Android Architecture and AOSP

AOSP, or Android Open Source Project, contains the open-source platform implementation of Android.

It includes major operating system components such as:

* Linux kernel integration.
* Android framework.
* Android Runtime.
* Native libraries.
* System services.
* Build infrastructure.
* Core system applications.

Device manufacturers can customize AOSP for their hardware and product requirements.

Commercial Android devices may also include proprietary components and services that are not part of the AOSP source tree.

# 🗁 Inspecting Android Architecture Using ADB

ADB provides access to Android shell commands and system information.

Check Android version:

```bash
adb shell getprop ro.build.version.release
```

Check SDK version:

```bash
adb shell getprop ro.build.version.sdk
```

Inspect the device model:

```bash
adb shell getprop ro.product.model
```

Inspect the kernel:

```bash
adb shell uname -a
```

List running processes:

```bash
adb shell ps -A
```

Inspect memory:

```bash
adb shell cat /proc/meminfo
```

Inspect mounted file systems:

```bash
adb shell mount
```

List system services:

```bash
adb shell service list
```

Display Android system properties:

```bash
adb shell getprop
```

# 🗁 Important Architecture Concepts

| Concept | Meaning |
|---|---|
| Kernel | Core operating system layer |
| HAL | Interface between Android and hardware implementations |
| ART | Android application runtime |
| DEX | Dalvik Executable bytecode format |
| Framework | High-level APIs and system functionality |
| System Service | Background component providing system functionality |
| Binder | Inter-process communication mechanism |
| Zygote | Parent process used to create application processes |
| System Server | Process hosting core framework services |
| SELinux | Mandatory access control security mechanism |
| AOSP | Android Open Source Project |

# 🗁 Summary

Android uses a layered architecture built around the Linux kernel.

The Linux kernel manages hardware and core operating system resources. HAL interfaces connect Android services to hardware implementations. ART executes application bytecode, native libraries provide low-level functionality, and the Android framework exposes high-level APIs.

Applications run in isolated processes and communicate with system services through mechanisms such as Binder IPC.

Understanding these layers provides the foundation for studying AOSP, Android Runtime, application components, storage, permissions, and process management.
